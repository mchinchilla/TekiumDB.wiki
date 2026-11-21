**English** · [Español](Rendimiento)

# Performance

Measured with BenchmarkDotNet on a single machine (Apple M2 Max, macOS, arm64, internal SSD), against `Microsoft.Data.Sqlite` with prepared commands. They are orders of magnitude from one machine, not promises; each link leads to the exact conditions and their caveats (the measurement documents are in Spanish).

## Reads

| Workload | SQLite | TekiumDB | |
| --- | ---: | ---: | --- |
| Read a row by its key and build the object (100,000 rows) | 2,016 ns, 670 B | 336 ns, 326 B | 6× faster ([details](https://github.com/mchinchilla/TekiumDB/blob/main/docs/benchmarks/fase-5.md)) |
| Raw point read (one million rows) | 2,177 ns | 397 ns | 5.5× faster ([details](https://github.com/mchinchilla/TekiumDB/blob/main/docs/benchmarks/fase-2.md)) |
| By secondary index: the ~100 invoices of a customer | 124 µs | 69 µs | 1.8× faster ([details](https://github.com/mchinchilla/TekiumDB/blob/main/docs/benchmarks/fase-6.md)) |
| By secondary index: the ~270 invoices of a day | 309 µs | 149 µs | 2.1× faster |
| Date range over 10 million rows: one hour (3,601 rows) | 2.91 ms | 0.75 ms | 3.9× faster, with a zone map ([details](https://github.com/mchinchilla/TekiumDB/blob/main/docs/benchmarks/fase-7.md)) |
| Date range: one day (86,401 rows) | 69.4 ms | 10.7 ms | 6.5× faster |
| Date range: thirty days (2.6 million rows) | 2,102 ms | 310 ms | 6.8× faster |

## Writes

| Workload | SQLite | TekiumDB | |
| --- | ---: | ---: | --- |
| 100,000 rows in one transaction | 122 ms | 29.5 ms | 4.1× faster ([details](https://github.com/mchinchilla/TekiumDB/blob/main/docs/benchmarks/fase-2.md)) |
| 100,000 rows in 100 durable transactions | 749 ms | 957 ms | **1.28× slower**: every commit copies the path up to the root |
| 10,000 rows with three indexes, one commit | 31.6 ms | 22.9 ms | 1.4× faster ([details](https://github.com/mchinchilla/TekiumDB/blob/main/docs/benchmarks/fase-6.md)) |
| Load 10 million rows in order | 14.0 s | 1.85 s (bulk load) | 7.6× faster, with 100 MiB of memory ([details](https://github.com/mchinchilla/TekiumDB/blob/main/docs/benchmarks/fase-6.8.md)) |

## Space

| | TekiumDB | SQLite |
| --- | ---: | ---: |
| 100,000 rows after 100,000 random updates, relative to the size of the data | 1.16× | 1.22× |

Copy-on-write has a known cost: a read transaction left open prevents pages from being reused and the file grows for as long as it lives (84× in that same workload with a reader held the whole time). The counter `tekium.snapshots.oldest_age` exists to watch for it ([details](https://github.com/mchinchilla/TekiumDB/blob/main/docs/benchmarks/fase-4.md)).

## Other measurements

| What | Result |
| --- | --- |
| Vector search, one million vectors of 128 dimensions | Recall@10 of 0.98 at 0.75 ms per query ([details](https://github.com/mchinchilla/TekiumDB/blob/main/docs/benchmarks/fase-9.md)) |
| Leaf occupancy with UUID v7 keys | 96–99 % ([details](https://github.com/mchinchilla/TekiumDB/blob/main/docs/benchmarks/fase-8.md)) |
| Hot backup of one million rows | 0.35 s; the writer's median commit does not change ([details](https://github.com/mchinchilla/TekiumDB/blob/main/docs/benchmarks/fase-10.2.md)) |
| Diagnostic counters turned off | No measurable cost on a point read ([details](https://github.com/mchinchilla/TekiumDB/blob/main/docs/benchmarks/fase-10.4.md)) |
| C# function called from SQL | About 30 ns per row, the same as the expression written in SQL ([details](https://github.com/mchinchilla/TekiumDB/blob/main/docs/benchmarks/fase-13.md)) |
| Stored procedure: one turn of an empty loop | About 100 ns; archiving 10,000 rows takes 2–9 % longer than the same statements from C# ([details](https://github.com/mchinchilla/TekiumDB/blob/main/docs/benchmarks/fase-14.md)) |
| Rewriting a table of one million rows (`ALTER COLUMN`) | About 1 to 1.7 s with two indexes ([details](https://github.com/mchinchilla/TekiumDB/blob/main/docs/benchmarks/fase-18.md)) |
| `jsonb` read at a path | About 50–110 ns, against 0.3–3 µs for `json` text ([details](https://github.com/mchinchilla/TekiumDB/blob/main/docs/benchmarks/fase-19.md)) |
| Per-page compression | Reduces the bytes written 3.3×, but not the size of the file: off by default ([details](https://github.com/mchinchilla/TekiumDB/blob/main/docs/benchmarks/fase-5.5.md)) |
| Taking a snapshot and pinning a cached page | 15.9 ns, no allocations |

All measurement documents: [`docs/benchmarks/`](https://github.com/mchinchilla/TekiumDB/tree/main/docs/benchmarks).

## Getting the most out of it

- **Group writes.** Each durable commit flushes twice and copies the path to the root; many tiny transactions are where SQLite with WAL wins. Batch rows into one transaction when you can.
- **Use UUID v7 or growing keys.** `Guid.CreateVersion7()` keeps leaves 96–99 % full; UUID v4 leaves them ~69 % full and inserts six times slower.
- **Use `BulkInsertAsync` for imports.** It writes each page once.
- **Use a zone map for time series**, and an index for exact lookups.
- **Dispose read transactions promptly**, or the file grows.
- **Size the cache** with `CacheSizeMb`, watching `tekium.cache.misses`.

## Reproducing

```bash
dotnet run -c Release --project tests/Tekium.Embedded.Benchmarks -- --filter '*'
```

Individual workloads have their own modes: `space`, `feed`, `vector 1000000 128`, `backup 1000000`, `uuid 1000000`, `range 10000000`, `routines 1000000`, `procedures 10000`, `rewrite 1000000`, `json 100000`, `bulk bulk 10000000` — for example `dotnet run -c Release --project tests/Tekium.Embedded.Benchmarks -- range 10000000`.
