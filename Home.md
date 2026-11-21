**English** · [Español](Inicio)

# TekiumDB

**An embedded database for .NET: a single file, encrypted, async end to end, and with no native binaries.**

TekiumDB keeps everything in one `.tkdb` file and is 100 % managed code. Its engine is a copy-on-write B+Tree with MVCC: readers never block or wait, and a commit is atomic with no WAL and no journal. On top of it there are typed tables without reflection, secondary indexes, constraints, SQL with an ADO.NET provider, LINQ, an Entity Framework Core provider, vector search, JSON documents, a change feed, time travel, hot backup, and tools to inspect and repair files.

> [!NOTE]
> **Pre-alpha.** The packages are on [nuget.org](https://www.nuget.org/packages/TekiumDB) as `0.1.x`, and the file format may still change between versions. Verified on macOS and Linux (arm64); Windows has not been verified.

## Where to start

| If you want to… | Read |
| --- | --- |
| Try it in five minutes | [Getting Started](Getting-Started) |
| Model your data with C# classes | [Tables and Transactions](Tables-and-Transactions) |
| Make queries fast | [Indexes and Queries](Indexes-and-Queries) |
| Use SQL, Dapper or EF Core | [SQL and ADO.NET](SQL-and-ADO.NET) · [Entity Framework Core](Entity-Framework-Core) |
| Know every option and error | [Reference](Reference) |
| Decide whether it fits your project | [Limits and FAQ](Limits-and-FAQ) · [Performance](Performance) |
| Understand how it works inside | [Architecture](Architecture) · [File Format](File-Format) |
| Contribute | [Contributing](Contributing) |

## User guide

- [Getting Started](Getting-Started) — packages, first database, the rules of the API
- [Tables and Transactions](Tables-and-Transactions) — typed tables, column types, schema evolution, readers and the writer
- [Indexes and Queries](Indexes-and-Queries) — secondary, partial, unique and expression indexes, zone maps, UUID v7 keys, `EXPLAIN`
- [LINQ](LINQ) — C# predicates translated to the engine's filters
- [SQL and ADO.NET](SQL-and-ADO.NET) — the SQL subset, Dapper, schema changes, views, `EXPLAIN`
- [Entity Framework Core](Entity-Framework-Core) — the async-only EF Core provider and its migrations
- [Routines and Stored Procedures](Routines-and-Stored-Procedures) — C# functions called from SQL, and PL/Tk
- [JSON Documents](JSON-Documents) — `json` and `jsonb` columns, paths, indexes on a path
- [Constraints](Constraints) — `CHECK`, `UNIQUE`, `FOREIGN KEY`
- [Change Feed and Time Travel](Change-Feed-and-Time-Travel) — what each commit changed, and reading the past
- [Bulk Load](Bulk-Load) — importing millions of rows with bounded memory
- [Vector Search](Vector-Search) — HNSW in the same file and transaction
- [Encryption and Security](Encryption-and-Security) — AES-256-GCM per page, Argon2id, what stays in the clear
- [Operations](Operations) — backup, verification, metrics, cache, compression, file growth
- [ASP.NET Core Adapters](ASP.NET-Core-Adapters) — distributed cache, Data Protection keys, health checks
- [tkdb CLI](tkdb-CLI) — inspect, check, compact, repair, change the password

## Reference

- [Reference](Reference) — `DbOptions`, connection string, exceptions, compiler diagnostics, column types
- [Performance](Performance) — measurements against SQLite
- [Limits and FAQ](Limits-and-FAQ)

## Internals and contributing

- [Architecture](Architecture) — the layers, copy-on-write, MVCC and the commit
- [File Format](File-Format) — header, pages, catalog, rows and keys
- [Contributing](Contributing) — how the project is built, the testing rules, the phases

## License

[MIT](https://github.com/mchinchilla/TekiumDB/blob/main/LICENSE). Copyright (c) 2026 Tekium.
