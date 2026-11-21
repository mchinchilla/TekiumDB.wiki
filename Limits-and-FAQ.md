**English** · [Español](Limites-y-preguntas-frecuentes)

# Limits and FAQ

## Limits

What is worth knowing before adopting it:

- **Pre-alpha.** The packages are `0.1.x`, and **the file format is not stable**: it may still change between versions.
- **One process per file.** There is no concurrent access from several processes.
- **One writer at a time.** Writes are serialized; many small durable commits are slower than in SQLite with WAL.
- **Long-lived readers make the file grow**, and the file does not shrink by itself: compact it with `tkdb compact`.
- **SQL is a subset:** no `UNION`, right or full joins; changing a column writes the whole table again and holds it in memory; a subquery runs once per row of the outer query.
- **LINQ translates or refuses:** no `||`, `!=`, ordering or grouping.
- **No triggers, materialized views, replication or cascading deletes.** Instead: declarative constraints, expression indexes and the change feed.
- **The vector index** does not recover the space of deleted vectors until it is dropped, and cannot be queried from SQL.
- **The Entity Framework Core provider is async only.** Its foreign keys refuse but never cascade; keys have one column.
- **Platforms:** verified on macOS (arm64) and Linux (arm64). Windows has not been verified.

See also [size limits](Reference#size-limits).

## Things that are out of scope on purpose

| Not built | Why, and what to use instead |
| --- | --- |
| Triggers | Hidden code that runs inside the writer. Use [constraints](Constraints) for rules, [expression indexes](Indexes-and-Queries#secondary-indexes) for derived values, the [change feed](Change-Feed-and-Time-Travel) for reactions |
| Materialized views | Keeping them in sync is a trigger in disguise. Use views (stored queries) or an expression index |
| Multi-process access | It would need file locking and would complicate MVCC and encryption. Put one process in front of the file |
| Replication / sync | Out of scope; the change feed is the building block if you need your own |
| `ON DELETE CASCADE` | Foreign keys only refuse. Delete dependents explicitly in the same transaction |

## FAQ

**Why not just use SQLite?**
If you need complex SQL, cost-based optimization, multi-process access or a stable, battle-tested format today, use SQLite. TekiumDB is for .NET applications that want no native binaries (Native AOT, single-file, mobile), real async I/O, built-in encryption, vectors in the same transaction, and typed C# tables without reflection.

| | SQLite on .NET | TekiumDB |
| --- | --- | --- |
| Native binaries | A `.so` / `.dll` / `.dylib` per platform | None: managed code, compatible with Native AOT, single-file and mobile |
| Async | The async API is synchronous underneath | Asynchronous I/O end to end |
| Encryption | Commercial SEE, or SQLCipher | Authenticated AES-256-GCM, built in |
| Vector search | A separate native extension | HNSW in the same file and the same transaction |
| UUID v7 and dates | A `BLOB` with an index on top | First-class types, with ranges by creation time and zone maps |
| Data model | SQL over untyped rows | C# classes with serializers generated at compile time; optional SQL and LINQ over the same tables |

**Does it work with Native AOT?**
Yes — every package except the EF Core provider. A smoke program published with AOT exercises the engine, typed tables, vectors, the tools, LINQ and SQL on every verification.

**Why are there no synchronous methods?**
Because every I/O operation is asynchronous all the way down. A synchronous method would have to block a thread on async work (sync-over-async), which causes thread-pool starvation and deadlocks. Synchronous ADO.NET, EF Core and `IDistributedCache` methods throw `NotSupportedException` instead.

**Can I open the same file from two processes?**
No. Open it once per process and share the `TekiumDb` instance.

**Can I use SQL and the typed API on the same tables?**
Yes. They write the same bytes. A table with expression indexes, zone maps or `CHECK` constraints is read-only for SQL. Use `Table<T>.EnsureAsync` to make a type's table visible to SQL before writing rows.

**What happens on a power cut in the middle of a commit?**
The database opens at the previous commit. There is no WAL and no recovery step: the commit only becomes visible when the alternate root record is written and flushed. This is tested by cutting power before every I/O operation and by killing a child process at every point of the commit.

**My file keeps growing. Why?**
Most likely a read transaction that is never disposed, or a large `ChangeRetention`. See [file growth](Operations#file-growth). Then `tkdb compact` to recover the space.

**How do I migrate a typed table?**
You don't: change the class. Each row remembers its schema version; new columns read as `null`/default. See [schema evolution](Tables-and-Transactions#schema-evolution).

**Is a forgotten password recoverable?**
No. The key is derived from the password with Argon2id; there is no back door.

**Can I encrypt an existing unencrypted database?**
Copy it with a password: `BackupAsync` with `TkBackupOptions.Password`, or open a new encrypted database and copy the data. `tkdb passwd` only changes the password of an already encrypted file.

**Is there a GUI?**
No. There is the [`tkdb` CLI](tkdb-CLI) and SQL through any tool that can use an ADO.NET provider from code.
