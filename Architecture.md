**English** · [Español](Arquitectura)

# Architecture

## Packages and layers

Optional packages over a layered core. Arrows are dependencies: the core references none of the packages above it, and has no run-time NuGet dependencies.

```
Tekium.Embedded.Sql          Tekium.Embedded.Linq        Tekium.Embedded.Vectors
(SQL, ADO.NET, procedures)   (C# predicates)             (HNSW + quantization)
         |                            |                            |
         v                            v                            v
+-------------------------------------------------------------------------+
| Tekium.Embedded.Core — no native dependencies, AOT compatible           |
|  Public API          TekiumDb, Table<T>, transactions, IAsyncEnumerable |
|  Catalog and tables  schemas, typed rows, planner, constraints          |
|  Indexes             B+Tree, secondary, zone maps, bulk load            |
|  MVCC                snapshots, atomic commit, history of states        |
|  Pager               page cache, free list, copy-on-write               |
|  Encryption          AES-256-GCM per page, Argon2id                     |
|  I/O                 asynchronous RandomAccess, no P/Invoke             |
+-------------------------------------------------------------------------+
```

`Tekium.Embedded.EntityFrameworkCore` sits on `Tekium.Embedded.Sql`'s public ADO.NET API; `Caching`, `DataProtection` and `HealthChecks` on the core's public API. `Tekium.Embedded.Generators` (netstandard2.0) is the source generator loaded by the compiler.

Inside the core, each layer is a namespace with its own vocabulary and an internal contract, and none knows about the one above it: the pager does not know there is a B+Tree; the B+Tree does not know its pages are encrypted.

| Namespace | Holds |
| --- | --- |
| `Tekium.Embedded.Storage` | Devices (file, memory), the pager, page cache, free list, page protection |
| `Tekium.Embedded.Security` | AES-GCM page protector, Argon2id, BLAKE2b, the key envelope |
| `Tekium.Embedded.Transactions` | MVCC read transactions |
| `Tekium.Embedded.Indexing` | B+Tree, tree builder, external sort, zone windows, key ranges |
| `Tekium.Embedded.Catalog` | Tables, schemas, index definitions, constraints, history |
| `Tekium.Embedded` | The public API |

## Key decisions

| Decision | Consequence |
| --- | --- |
| Copy-on-write: a committed page is never modified | Readers do not block; a snapshot, a backup or a past state is just a root that is kept |
| Commit = write new pages, flush, and switch a root record | There is no WAL to replay and no checkpoint; after a power cut the database opens at the last complete commit |
| Everything is B+Trees of the same file | Indexes, catalog, zone maps and the vector graph inherit transactions, encryption and atomic commit |
| The nonce of each encrypted page is `page ‖ transaction` | A page is never encrypted twice with the same nonce |
| A source generator instead of reflection | It works under Native AOT; modelling mistakes are compile errors (`TK0001`…) |
| One process, one writer | No inter-process locking; MVCC and encryption stay simple |
| Async end to end | `RandomAccess.ReadAsync`/`WriteAsync` on a `SafeFileHandle`; no sync-over-async anywhere |

## The write path

1. `BeginWriteAsync` takes the single writer slot (an async `SemaphoreSlim`, never a `lock`) and reserves a transaction id. Ids are reserved durably in the header so that one is never issued twice, even after a crash — the encryption nonce depends on it.
2. Every page the transaction changes is **copied** to a new page, taken from the free list or the end of the file. Changing a leaf means writing a new leaf, a new parent, and so on up to the root.
3. At commit, all new pages are written and flushed.
4. The **alternate** root record (there are two, in different meta pages) is written with the new root, page count, transaction id and free-list head, and flushed again. That second flush is the durability point.
5. Pages of the old state go to the free list, to be reused only when no reader, retained past state or change-feed horizon needs them.

If the process dies anywhere before step 4 completes, the other root record is intact and the database opens in the previous state. If writing the root record *itself* fails, the commit's outcome is uncertain: the pager refuses further writes until the database is reopened, and from that point on the commit no longer observes cancellation.

A large transaction (bulk load) may **spill** finished pages to the file before the commit, at safe points. Nothing reaches them until the root switches, so a rollback or crash leaves them as unused space.

## Readers and snapshots

A reader pins the current root when it begins and reads that tree, which is immutable by construction. Readers are tracked so that the free list never hands out a page some live snapshot can still reach. That is why a forgotten read transaction is a space leak.

On top of that:

- **Retention floor.** With `ChangeRetention`, each commit records in its catalog where the previous state was (`HistoryStore`), and the pager does not reuse pages of states from the floor onwards. The floor is restored on open, before the first write.
- **Pinned states.** `AsOfAsync` and backups retain one state individually, so the writer can trim the history without taking its pages.

## The B+Tree

- Keys are byte strings compared with `SequenceCompareTo`; the tree knows nothing about types. Every typed key is encoded by `TkKeyWriter` so that byte order is value order (see [File Format](File-Format#key-encoding)).
- **Right edge.** Keys that grow with local disorder (UUID v7 from the same millisecond) land in the last two leaves: the last leaf splits where the key falls (100/0 when it falls at the end), and a full second-to-last leaf spills its highest entries into the last instead of splitting. Elsewhere, leaves split normally: measured, redistributing loose entries does not raise occupancy.
- **Overflow.** A value that does not fit in a quarter of a page goes to a chain of overflow pages, and the leaf keeps an 8-byte reference (length and first page). A chain is never modified: it is written whole and freed whole.
- **Diff.** `BTree.DiffAsync` compares two versions of a tree, skipping every subtree they share — that is the change feed.
- **Bulk build.** `BTreeBuilder` builds a tree bottom-up from sorted entries; `RunSorter` sorts more than fits in memory using temporary pages of the same file.

## Tables, indexes and the catalog

- The **catalog** is itself a B+Tree, keyed by a one-byte prefix and a name (tables, schema versions, index definitions, constraints, referrers, history, vector indexes, views, stored procedures).
- A **row** starts with its schema version; old rows are read with their own version's reader.
- A **secondary index** is another tree whose entries are `indexed values ‖ primary key`, maintained in the same transaction as the row. An index whose stored definition differs from the declared one is never read, and the next write rebuilds or drops it.
- A **zone map** is a small tree with one entry per time window: the lowest and highest key of the rows in it. What a transaction learns accumulates in memory and is written at commit.
- **Constraints** are checked before anything is touched; a violation poisons the transaction.
- The **planner** chooses by rules; every row it yields is re-checked against the full filter.

## The vector index

HNSW lives in `Tekium.Embedded.Vectors` and has no page type of its own: nodes, neighbour lists, keys and (if quantized) original vectors are four B+Trees whose roots live in one catalog entry. So it inherits copy-on-write, snapshots, encryption and the atomic commit with no code of its own. The core only knows that there are *commit participants* (`ITkCommitParticipant`): the index keeps its header in memory during the transaction and writes it at commit.

## Tools

`OpenedFile` reads the header as best it can (second copy if the first is damaged, whichever root record passes its check), and `TreeWalker` walks the trees noting findings instead of throwing. The inspector, `tkdb check`, `VerifyAsync`, compaction, repair and backup are all built on that walk; compact, repair and backup write a new file, rebuilding every tree with `BTreeBuilder`.

## Further reading

- [File Format](File-Format) — the bytes.
- [Contributing](Contributing) — the rules every change follows, and which tests guard each part.
- [`TekiumDB-plan.md`](https://github.com/mchinchilla/TekiumDB/blob/main/TekiumDB-plan.md) — the original design document, in Spanish. Some details changed during implementation; where it disagrees with the code, the code wins.
