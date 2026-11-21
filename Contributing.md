**English** · [Español](Contribuir)

# Contributing

TekiumDB is a database engine: a bug can lose data silently. The rules below exist for that reason. The authoritative, detailed version is [`CLAUDE.md`](https://github.com/mchinchilla/TekiumDB/blob/main/CLAUDE.md) in the repository (in Spanish); this page summarizes it.

## Building and testing

Requirements: the .NET 11 SDK; for Native AOT, the platform's native toolchain.

```bash
dotnet build -c Release                                   # warnings are errors
dotnet test -c Release                                    # every test
dotnet test --filter-class "*BTreePropertyTests"          # one class
dotnet test --filter-method "*Some_test_name*"            # one test

# Native AOT smoke test
dotnet publish tests/TekiumDB.AotSmoke -c Release -o artifacts/aot
./artifacts/aot/TekiumDB.AotSmoke

# Build, tests and AOT on Linux, inside a container (requires Docker)
scripts/test-linux.sh

# Long tests, not run by default
dotnet test -c Release --filter-method "*One_million*" --explicit only            # 4 GiB
dotnet test -c Release --filter-method "*for_several_minutes*" --explicit only    # long concurrency
```

Tests use **xUnit v3 on Microsoft.Testing.Platform**, not VSTest: filters are `--filter-class`, `--filter-method`, etc., not `--filter`.

Every push to `main` runs [`publish.yml`](https://github.com/mchinchilla/TekiumDB/blob/main/.github/workflows/publish.yml): build, tests and the AOT smoke test on Linux, and if they pass, every package goes to nuget.org as `0.1.<run number>`. A published version cannot be deleted, only unlisted. [`ci.yml`](https://github.com/mchinchilla/TekiumDB/blob/main/.github/workflows/ci.yml) runs Windows, macOS and Linux on pull requests. Before closing a phase, changes are also verified locally: `dotnet test -c Release` and the AOT smoke test, and `scripts/test-linux.sh` for Linux.

## Repository layout

```
src/
  TekiumDB.Core/          Engine and public API
  TekiumDB.Generators/    Source generator: tables, indexes, constraints and routines
  TekiumDB.Sql/           SQL, ADO.NET provider, C# routines and stored procedures
  TekiumDB.Linq/          Queries with C# predicates
  TekiumDB.Vectors/       HNSW vector search
  TekiumDB.EntityFrameworkCore/ Entity Framework Core provider
  TekiumDB.Caching/       IDistributedCache
  TekiumDB.DataProtection/ Data Protection key repository
  TekiumDB.HealthChecks/  Health check
  TekiumDB.Cli/           tkdb
tests/
  TekiumDB.Core.Tests/    Unit, property, crash and integration tests
  TekiumDB.Vectors.Tests/
  TekiumDB.CrashChild/    Child process killed at every point of the commit
  TekiumDB.AotSmoke/      Program published with Native AOT
  TekiumDB.Benchmarks/    BenchmarkDotNet and workload modes
docs/benchmarks/                 Measurements, with their conditions
```

## How work is done

- **Phases, one at a time.** The project is built in strictly sequential phases (below). Nothing from a future phase is scaffolded early. A phase ends when its exit criterion is met and every test is green.
- **Fixed decisions are not renegotiated** — the copy-on-write B+Tree with MVCC, single process, AES-256-GCM per page with Argon2id, the typed core with SQL as a separate package, AOT-compatible. Triggers, materialized views, multi-process access and compatibility with other database formats are rejected. If a change seems to require revisiting one, open an issue first.
- **Test first.** Write the test, watch it fail, write the minimum code that passes it, then refactor. No production code enters without a test that asked for it. For the B+Tree and MVCC, the test is a **property test against a model** (a `SortedDictionary`), not examples.
- **No optimization without a benchmark.** Every optimization comes with BenchmarkDotNet numbers before and after (`MemoryDiagnoser` on, SQLite as the comparison where it applies). Without a measurement, it is reverted. Several "obvious" improvements were measured and rejected; their reports are in `docs/benchmarks/`.

## Code rules

Many are enforced by the build (`BannedSymbols.txt`, `src/BannedSymbols.Engine.txt`, `.editorconfig`, warnings as errors). They are not silenced with `#pragma` or `NoWarn`.

**Async**

- All I/O is async end to end; no synchronous methods except `Dispose`.
- `ValueTask` for what usually hits the cache; `Task` only on public surface awaited more than once.
- `ConfigureAwait(false)` everywhere in `src/`.
- Never `lock`/`Monitor` in async code (use `SemaphoreSlim`); never `.Result`, `.Wait()` or `GetAwaiter().GetResult()` — not even in tests.
- I/O with `RandomAccess` on a `SafeFileHandle`, not `FileStream`.
- A synchronous fast path when the page is cached.
- Every operation takes a `CancellationToken`; scans are `IAsyncEnumerable<T>` with `[EnumeratorCancellation]`; transactions are `IAsyncDisposable`.

**Allocations**

- Zero allocations on the hot read path. `ArrayPool<byte>.Shared` for temporary buffers, returned in `finally`.
- Cached pages are `Memory<byte>` over rented buffers.
- Keys are compared as `ReadOnlySpan<byte>` with `SequenceCompareTo`; no `string` inside the engine.
- `stackalloc` for small keys with a fixed threshold and a pool fallback; never inside a loop.
- Domain concepts (`PageSize`, `PageNumber`, `TransactionId`…) are `readonly struct` value objects with no representable invalid state (including `default`). No per-page or per-row entity classes.

**Format and types**

- Explicit little-endian with `BinaryPrimitives`; never `MemoryMarshal.Read<T>` on structs.
- `Guid.CreateVersion7()` and the `bigEndian: true` overloads of `ToByteArray`/`TryWriteBytes`, always.
- No `object`, `dynamic`, run-time reflection or `Expression.Compile()` in the core (`Expression.Compile` is banned in all of `src/`).
- Cryptography only from the BCL, except Argon2id and BLAKE2b in `Security/`, validated against reference vectors and not touched without them.
- The nonce construction (`page ‖ txid`) and the transaction id reservation in `Pager.BeginWriteAsync` are not changed without review.

**Compilation**

- Native AOT compatible always (`IsAotCompatible` in `src/`, except the EF Core provider). Any AOT/trimming warning is an error.
- `unsafe` is allowed in the core, justified case by case in a comment.
- Code, identifiers and XML docs in English. Every `.cs` file carries the license header (enforced by `IDE0073`). Every dependency must be MIT-compatible.

## Which tests guard what

When you touch an area, its tests must pass — and most areas have a test designed to break it.

| Area | Must pass |
| --- | --- |
| Pager, storage devices | Tests deriving from `DeviceBackedTests` (run on file **and** memory); a new device derives from `StorageDeviceContractTests`. Use `TestDevice` to inject faults and damage bytes — never a hand-written double |
| B+Tree (`Indexing/`) | `BTreePropertyTests` (random sequences with CsCheck, a million operations against a `SortedDictionary`, structure checked with `BTreeVerifier`, no lost pages) and `BTreeUuidTests` (occupancy above 90 %). A CsCheck failure prints its seed: reproduce with `CsCheck_Seed=<seed>` |
| Overflow values | `BTreeOverflowTests`; every path that removes or replaces an entry frees its chain |
| Commit, free list, write/flush order | `PowerLossTests` (power cut before every I/O, unflushed data lost in pieces) and `ProcessCrashTests` (child process killed at every point) |
| Concurrent readers | `ConcurrencyTests` |
| Row format, schema | `RoundTripTests`, `RowFormatTests`, `SchemaEvolutionTests` |
| Key encoding | `TkKeyWriterTests` (order of all 21 types against `CompareTo`) |
| Table writes, indexes | `IndexTests` (every query against a model, entries counted) |
| Planner | `KeyRangeTests` |
| Constraints | `ConstraintTests` |
| Change feed | `BTreeDiffTests`, `ChangeFeedTests` |
| Time travel | `TimeTravelTests`, `ChangeFeedTests` |
| Spilling, bulk load | `SpillTests`, `BTreeBuilderTests`, `RunSorterTests`, `BulkInsertTests` |
| Zone maps | `ZoneMapTests` |
| Vector index | `HnswIndexTests`; graph-quality changes measured with the `vector` benchmark before and after |
| Tools | `InspectorTests` (damages every page, one by one), `CopyTests`, `CliTests` |
| Backup / verify | `BackupTests` / `VerifyTests` |
| Diagnostics | `DiagnosticsTests`; read-path changes measured with `PointReadBenchmarks` |
| LINQ | `LinqTests` (every predicate against LINQ-to-Objects, plus fragments that must not compile) |
| SQL | `SqlTests` (against LINQ-to-Objects), `DapperTests`, `SqlTableTests`, `SqlSchemaTests` |
| C# routines | `RoutineTests`, `RoutineGeneratorTests`, AOT smoke |
| Stored procedures | `ProcedureTests` (damages every byte of a stored program), AOT smoke |
| Adapters | `CacheTests`, `DataProtectionTests`, `HealthCheckTests`, AOT smoke |
| EF Core | `EfCoreTests`, `EfMigrationTests`, `EfSchemaChangeTests` (each against SQLite) |
| JSON | `TkJsonTests`, `JsonIndexTests`, `JsonLinqTests`, `SqlJsonTests`, `EfJsonTests` |
| `EnsureAsync` | `EnsureTests` |
| Source generator | `TableGeneratorTests`; a new diagnostic also goes in `AnalyzerReleases.Unshipped.md` |

Defects are also introduced by hand into the engine (mutation runs) to check that some test fails.

## Adding a column type

A new type touches: `TkColumnType` (new number, never renumber), the row reader and writer, `TkKeyWriter` (`Write` and `WriteValue`, or the explicit rejection if it has no order, as JSON), `TableParser.Map` in the generator, every `switch` in `SqlValues`, the EF Core type mapping, and `Everything` (the test type that has them all). Remember it is a [file format](File-Format#compatibility-rules) change.

## Benchmarks

```bash
dotnet run -c Release --project tests/TekiumDB.Benchmarks -- --filter '*'     # BenchmarkDotNet
dotnet run -c Release --project tests/TekiumDB.Benchmarks -- range 10000000   # a workload mode
```

Modes: `space`, `feed`, `vector`, `backup`, `uuid`, `range`, `routines`, `procedures`, `rewrite`, `json`, `bulk`. When measuring workloads that fill and empty the database, alternate variants with a warm-up round: the first to run comes out twice as slow. Results go in `docs/benchmarks/` with their conditions.

## Phases

| # | Phase |
| --- | --- |
| 0 | Solution skeleton, analyzers, BenchmarkDotNet |
| 0.5 | Validation spike against SQLite |
| 1 / 1.5 | I/O and pager; in-memory device |
| 2 | Page encryption and key derivation |
| 3 | Copy-on-write B+Tree |
| 4 | MVCC, transactions, atomic commit |
| 5 / 5.5 | Catalog, typed rows, source generator; page compression |
| 6 / 6.5 / 6.7 / 6.8 | Secondary, expression and partial indexes; constraints; change feed; bulk load |
| 7 / 8 | Zone maps; UUID v7 |
| 9 | HNSW vectors |
| 10 / 10.2 / 10.4 / 10.6 | Tools; hot backup; verification and metrics; time travel |
| 11 / 12 | LINQ; SQL and ADO.NET |
| 13 / 14 | C# routines; PL/Tk stored procedures |
| 15 | ASP.NET Core adapters |
| 16 / 17 / 18 | EF Core provider; SQL foreign keys and migrations; column-changing migrations |
| 19 | `json` and `jsonb` |
| 20 | `Table<T>.EnsureAsync` |

Phases 0–20 are complete. Each phase's exit criterion and its measurements are in [`TekiumDB-plan.md`](https://github.com/mchinchilla/TekiumDB/blob/main/TekiumDB-plan.md) and [`docs/benchmarks/`](https://github.com/mchinchilla/TekiumDB/tree/main/docs/benchmarks) (in Spanish).

## License

[MIT](https://github.com/mchinchilla/TekiumDB/blob/main/LICENSE). By contributing you agree that your contribution is licensed under it.
