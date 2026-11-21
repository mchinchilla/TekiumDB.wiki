**English** · [Español](Operacion)

# Operations

Running TekiumDB in production: backups, integrity, metrics, memory and disk.

## Hot backup

With the database open and in use:

```csharp
var report = await db.BackupAsync("backup.tkdb");
Console.WriteLine($"Backed up to transaction {report.TransactionId}: {report.EntriesCopied} entries, {report.Bytes} bytes");

// An encrypted database needs a password for the copy (or Unencrypted = true, said explicitly):
await db.BackupAsync("backup.tkdb", new TkBackupOptions { Password = backupPassword });
```

- The copy holds **exactly** what the last commit left when the backup started: what is written meanwhile does not go in, and nothing goes in halfway.
- It pins a snapshot and copies from its root, rebuilding every tree with full pages: the copy is also compacted.
- It reads directly from the file, checking every page, without going through the cache, so it does not evict what the application is using. It does not block the writer.
- While it runs, the pages of the state being copied are not reused: a database under heavy writing can grow during a long backup.

Measured over one million rows with backups running one after another: the median durable commit does not change (13.0 ms against 13.1 ms), p95 rises from 16 to 19 ms because they share the disk, and each backup takes 0.35 s ([measurements](https://github.com/mchinchilla/TekiumDB/blob/main/docs/benchmarks/fase-10.2.md)).

## Verifying an open database

```csharp
var verification = await db.VerifyAsync();
if (!verification.IsHealthy)
    foreach (var finding in verification.Findings)
        log.Error(finding.Message);
```

`VerifyAsync` pins a snapshot and reads every page in use **from the file** — not from the cache — checking its checksum (or authentication tag), that every tree is well formed, and that the free-page list does not offer a page in use. It finds a damaged page even if the application holds a good copy in memory, and it does not block the writer. Its cost grows with the file: run it now and then.

For a closed file, use [`tkdb check`](tkdb-CLI) or `TkInspector.InspectAsync`.

## Metrics

With `Diagnostics = true`, the database publishes counters through a `Meter` named `Tekium.Embedded` (`TekiumDb.MeterName`), readable by OpenTelemetry, `dotnet-counters` or any `MeterListener`:

| Instrument | What it says |
| --- | --- |
| `tekium.cache.hits`, `tekium.cache.misses` | Pages found in the cache, and read from the file |
| `tekium.commit.pages`, `tekium.commit.duration` | Pages written and time of each commit |
| `tekium.snapshots.live`, `tekium.snapshots.oldest_age` | Readers holding a state, and the age of the oldest: what prevents space from being reused |
| `tekium.tree.depth` | Levels of each table and index |

Every measurement carries a `tekium.db` tag: the path of the file, `memory`, or `DiagnosticsName` if you set it, to tell several databases apart.

```bash
dotnet-counters monitor --process-id <pid> --counters Tekium.Embedded
```

Without the option no `Meter` is created and nothing is counted or timed: measured, a point read takes the same time ([measurements](https://github.com/mchinchilla/TekiumDB/blob/main/docs/benchmarks/fase-10.4.md)).

## Health checks

`db.IsOpen` and `db.AcceptsWrites` cost nothing. `AcceptsWrites` turns false if a commit's outcome became uncertain (a disk error while writing the commit record): the database then refuses writes until it is reopened. The [health check adapter](ASP.NET-Core-Adapters) reports both, and optionally runs `VerifyAsync`.

## File growth

Copy-on-write never modifies a committed page: a write produces new pages and the old ones go to the free list **once no reader needs them**. Things that keep old pages alive, and so make the file grow:

| Cause | What to do |
| --- | --- |
| A read transaction left open | Dispose every `BeginRead()` / `AsOfAsync()` promptly. Watch `tekium.snapshots.oldest_age` |
| `ChangeRetention` | Past commits are kept on purpose: the file is larger in proportion to the horizon |
| A long backup under heavy writing | Temporary |

In one measured workload (100,000 rows after 100,000 random updates), the file was 1.16× the data — against 1.22× for SQLite — but **84×** with a reader held open the whole time ([measurements](https://github.com/mchinchilla/TekiumDB/blob/main/docs/benchmarks/fase-4.md)).

The file **does not shrink by itself**. To get the space back, compact it while closed: `tkdb compact app.tkdb -o compact.tkdb` (or `TkMaintenance.CompactAsync`), then swap the files.

The file grows in chunks, not page by page: doubling up to 64 MiB, then 64 MiB at a time.

## Cache

`CacheSizeMb` (default 256) bounds the page cache. Cached pages are pooled buffers; a point read that hits the cache does not allocate. Watch `tekium.cache.misses` to size it.

## Page size

`PageSize` — 4096, 8192 (default), 16384 or 32768 — is fixed when the file is created. Larger pages give shallower trees and allow longer index keys (1/16 of a page) and inline values (1/4 of a page); smaller pages write fewer bytes per commit. 8 KiB is a good default.

## Compression

`Compression = true` (Zstandard, `CompressionLevel` 3 by default) is decided when the file is created. It compresses each page before protecting it, and reduces the bytes written and encrypted 3.3× — but **not the size of the file**, because every page keeps its slot. That is why it is off by default ([measurements](https://github.com/mchinchilla/TekiumDB/blob/main/docs/benchmarks/fase-5.5.md)).

## Durability and crashes

A commit writes the new pages, flushes, writes the alternate root record and flushes again. After a crash or a power cut the database opens at the last complete commit, with no recovery step and no WAL to replay. A large transaction can write finished pages to the file before the commit; if it never commits, that space is simply reused.
