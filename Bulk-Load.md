**English** · [Español](Carga-masiva)

# Bulk Load

For importing a table or restoring data. `BulkInsertAsync` builds the table and its indexes **bottom-up**, writing each page once, and never holds all the rows in memory.

```csharp
await using var tx = await db.BeginWriteAsync();
long loaded = await orders.BulkInsertAsync(tx, ReadOrdersFromCsv(path));   // IEnumerable<T> or IAsyncEnumerable<T>
await tx.CommitAsync();
```

| What | How |
| --- | --- |
| Row order | Any. Rows that arrive in key order go straight into the tree, which is fastest; the rest are sorted first, in temporary pages of the file itself (encrypted if the database is) |
| Memory | Bounded; it does not grow with the number of rows. Finished pages are written to the file during the load and become part of the database at commit |
| Indexes | Built by sorting their entries, then merged with what the index already had |
| Constraints | `CHECK`, `UNIQUE` and `FOREIGN KEY` are checked for every row |
| A table with rows | It is rewritten entirely, merged with the new ones: meant for loading, not for adding a few rows to a large table |
| If something fails | A repeated key, a violated constraint or any error leaves the transaction unable to commit: all the rows go in, or none |
| Not supported | A table with a `FOREIGN KEY` to itself |

If the load is cut off — by a crash or a power loss — the pages written so far were never reachable from a committed state: the database opens as it was before the load, and that space is reused.

## How fast

Loading 10 million rows in key order: **1.85 s** with 100 MiB of memory, against 14.0 s in SQLite and much longer inserting them one by one ([measurements](https://github.com/mchinchilla/TekiumDB/blob/main/docs/benchmarks/fase-6.8.md)). Leaves come out full however the keys arrive, so it is also the best way to fill a table with random keys (UUID v4).

## When to use it

| Situation | Use |
| --- | --- |
| Importing a dataset into an empty table | `BulkInsertAsync` |
| Restoring from an export | `BulkInsertAsync` |
| Adding a few thousand rows to a table of millions | `InsertAsync` in one transaction |
| A steady stream of writes | `InsertAsync`; group several in one transaction if you can |
| Copying a whole database | [`BackupAsync`](Operations#hot-backup) or [`tkdb compact`](tkdb-CLI) |
