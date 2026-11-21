**English** · [Español](Tablas-y-transacciones)

# Tables and Transactions

## Declaring a table

A table is a `partial` class marked with `[TkTable]`. A source generator writes its serializer at compile time and implements `ITkRow<T>` for it; nothing is discovered by reflection at run time.

```csharp
[TkTable("customers")]                     // without a name, the class name is used
public sealed partial class Customer
{
    [TkKey] public Guid Id { get; set; }   // exactly one key

    public string Name { get; set; } = "";

    [TkColumn("mail")]                     // stored under another name
    public string? Email { get; set; }

    [TkIgnore]                             // not stored
    public string DisplayName => $"{Name} <{Email}>";
}
```

The class needs a parameterless constructor, at least one column and exactly one `[TkKey]`. Mistakes are compile errors, not run-time surprises: see [compiler diagnostics](Reference#compiler-diagnostics).

`Customer.Fields` is generated too: one typed field per column, used to build filters (see [Indexes and Queries](Indexes-and-Queries)). That is why a table type cannot have its own member named `Fields` (`TK0014`).

## Column types

| C# type | Stored as | Can be the key |
| --- | --- | :---: |
| `bool` | Boolean | |
| `byte`, `sbyte`, `short`, `ushort` | 8/16-bit integers | |
| `int`, `uint`, `long`, `ulong` | 32/64-bit integers | ✓ |
| `float`, `double` | IEEE 754 | |
| `decimal` | Numeric | |
| `char` | Character | |
| `string` | Text (UTF-8) | ✓ |
| `byte[]` | Bytes | |
| `Guid` | UUID (big-endian, so UUID v7 sorts by time) | ✓ |
| `DateTime`, `DateTimeOffset` | Instant (an offset is kept apart: the same moment in two zones is the same key) | |
| `TimeSpan` | Duration | |
| `DateOnly` | Date | |
| `TimeOnly` | Time of day | |
| Enums | Their underlying integer | |
| `TkJson` | `jsonb` (or `json` with `[TkJsonText]`) — see [JSON Documents](JSON-Documents) | |

Every type can also be nullable (`int?`, `string?`…). A key cannot.

**Text order** is by Unicode code point, with no culture. A row with no value in a column satisfies no comparison on it other than `IsNull`.

## Operations

```csharp
var customers = db.Table<Customer>();     // costs nothing; the table is created on its first write

await using var tx = await db.BeginWriteAsync();
await customers.InsertAsync(tx, row);            // TkDuplicateKeyException if the key exists
bool updated = await customers.UpdateAsync(tx, row);   // false if the key does not exist
await customers.UpsertAsync(tx, row);            // insert or replace
bool deleted = await customers.DeleteAsync(tx, id);
await tx.CommitAsync();

Customer? c = await customers.GetAsync(id);              // latest committed state
await foreach (var row in customers.ScanAsync()) { }     // whole table, in key order
await foreach (var row in customers.QueryAsync(filter)) { }
TkPlan plan = await customers.ExplainAsync(filter);
```

Every read method has an overload that takes a transaction first (`GetAsync(tx, id)`, `ScanAsync(tx)`, `QueryAsync(tx, filter)`): with a write transaction it sees its own uncommitted writes; with a read transaction it sees that transaction's snapshot.

| Method | Notes |
| --- | --- |
| `InsertAsync` | Fails with `TkDuplicateKeyException` if the key is taken |
| `UpdateAsync` | Replaces the row with the same key; returns `false` if there is none |
| `UpsertAsync` | Insert or replace |
| `DeleteAsync` | Returns `false` if there was nothing to delete |
| `GetAsync`, `ScanAsync`, `QueryAsync` | Reads; outside a transaction they read the latest committed state |
| `ExplainAsync` | The plan a query would use, without running it |
| `BulkInsertAsync` | See [Bulk Load](Bulk-Load) |
| `EnsureAsync` | Creates or updates the table, its indexes and constraints without writing a row (below) |

## Transactions

| | Write: `BeginWriteAsync` | Read: `BeginRead` |
| --- | --- | --- |
| How many | One at a time; the next waits its turn | Any number, never wait |
| What it sees | The last commit, plus its own writes | The snapshot of the moment it began |
| End | `CommitAsync`, or dispose without committing to roll back | Dispose (always: it holds pages) |
| Id | `TransactionId` | `TransactionId` of its snapshot |

Isolation is **snapshot isolation**. A reader never sees a half-committed state, and a commit is atomic: after a crash or a power cut the database opens at the last complete commit, with no recovery step.

A write transaction becomes **unusable** (it can only be rolled back) when:

- a constraint is violated (`TkConstraintException`);
- an operation failed after it had started changing trees: the row and its indexes are several trees and might disagree.

Errors that can be detected up front — a duplicate key, an index key that is too long — are raised before anything is touched.

If writing the commit record itself fails (a disk error at the very end), the outcome of that commit is uncertain, so the database stops accepting writes until it is reopened. `db.AcceptsWrites` tells you when that happened.

## Schema evolution

There are no migrations for typed tables. Add, remove or reorder properties and the rows already written are not touched: each row starts with the version of the schema it was written with, the catalog keeps every version, and an old row is read with its own version. A column that did not exist reads as `null` (or the default of a non-nullable type).

- The first write with the changed type registers the new schema version.
- A table can have up to **255** schema versions.
- To register the new version without writing a row — for example so that [SQL](SQL-and-ADO.NET) sees the new columns — call `EnsureAsync`.

## Preparing a table: `EnsureAsync`

```csharp
await using var tx = await db.BeginWriteAsync();
await db.Table<Customer>().EnsureAsync(tx);
await tx.CommitAsync();
```

It is exactly the first write without the row: it creates the table if needed, registers a new schema version if the type changed, and builds, rebuilds or drops its indexes, zone maps and constraints (checking new constraints against the rows already there). When the table is already as the type declares it, it writes nothing. It is the only way for SQL to see a table the application has not written yet, because reading registers nothing.

## Large rows

A row can be up to **256 MiB**. A value that does not fit in a quarter of a page is stored in a chain of overflow pages and the leaf keeps an 8-byte reference; this is invisible to the caller. Beyond the limit, `TkRowTooLargeException`.
