**English** · [Español](Indices-y-consultas)

# Indexes and Queries

## Filters

The generator declares one field per column in `T.Fields`. Conditions are joined with `And`:

```csharp
var recent = Order.Fields.Customer.EqualTo("ana")
    .And(Order.Fields.CreatedAt.Between(from, to));

await foreach (var order in orders.QueryAsync(recent))
    Process(order);
```

| Condition | Meaning |
| --- | --- |
| `EqualTo(v)` | `= v` |
| `LessThan(v)`, `AtMost(v)` | `<`, `<=` |
| `GreaterThan(v)`, `AtLeast(v)` | `>`, `>=` |
| `Between(a, b)` | `a <= x <= b` |
| `IsNull()`, `IsNotNull()` | Whether the column has a value |
| `CreatedBetween`, `CreatedSince`, `CreatedBefore` | On `Guid` columns: by the creation time inside a UUID v7 ([below](#uuid-v7-keys)) |

Any column can be filtered on. If no index helps, the table is scanned. Whatever plan is chosen, **every row that comes out is checked again against the whole filter**: the plan only narrows what is read.

For C# lambdas instead of `Fields`, see [LINQ](LINQ); the result is the same filter.

## Secondary indexes

```csharp
[TkTable("orders")]
[TkIndex(nameof(Customer), nameof(CreatedAt))]                       // over several columns
[TkIndex(nameof(CreatedAt), Name = "open", Where = nameof(IsOpen))]  // partial: only open rows
public sealed partial class Order
{
    [TkKey] public Guid Id { get; set; }

    [TkIndex] public string Customer { get; set; } = "";             // over one column

    public DateTimeOffset CreatedAt { get; set; }
    public decimal Total { get; set; }
    public bool Deleted { get; set; }

    [TkIndex] public int Month => (CreatedAt.Year * 12) + CreatedAt.Month;   // over an expression

    public bool IsOpen => !Deleted && Total > 0;                     // the condition of the partial index
}
```

An index is maintained on every write, **in the same transaction as the row**. Its default name joins the column names with `_` (`Customer_CreatedAt`); `Name` overrides it.

| Kind | How | Rules |
| --- | --- | --- |
| One column | `[TkIndex]` on the property | |
| Several columns | `[TkIndex(nameof(A), nameof(B))]` on the class | Sorts like the tuple `(A, B)`; a query can use a prefix of it |
| Expression | `[TkIndex]` on a computed property (no `set`) | Must be deterministic and depend only on the row's columns. If its code changes, the index rebuilds itself |
| Partial | `Where = nameof(SomeBoolProperty)` | The property's body compares columns with constants joined by `&&`. The index is used only when the query provably implies that condition; otherwise it is ignored |
| Unique | `Unique = true` | A [constraint](Constraints); rows with no value in any of its columns are exempt |

**Changing indexes needs no migration.** Declaring a new one, changing it or removing it takes effect on the first write with the new type (or on [`EnsureAsync`](Tables-and-Transactions#preparing-a-table-ensureasync)): the index is built, rebuilt or dropped. An index whose stored definition does not match the declared one is never read; until it is rebuilt, queries scan.

**Limit.** The indexed values of a row plus its key cannot exceed 1/16 of a page (512 bytes with 8 KiB pages). A row beyond that is rejected with `TkIndexKeyTooLargeException`, before anything is written.

## Plans and `EXPLAIN`

```csharp
TkPlan plan = await orders.ExplainAsync(recent);   // TkPlan(IndexScan, "Customer_CreatedAt")
```

| `TkAccess` | What the engine does |
| --- | --- |
| `KeyLookup` | Reads the one row with the requested key |
| `KeyRange` | Reads the rows whose key is in a range |
| `UniqueLookup` | Reads the one entry of a unique index: at most one row |
| `IndexScan` | Reads a range of a secondary index, and from it the rows |
| `ZoneScan` | Reads the stretches of the table a zone map points to |
| `TableScan` | Reads every row and keeps those that match |
| `Nothing` | The conditions contradict each other: reads nothing |

The planner chooses by rules, not by cost guesses. A partial index enters only if each of its conditions covers the range the query imposes on the same field.

## Dates and time series: zone maps

An index on a date orders by instant and, if dates only grow, its leaves end up full. For large tables written roughly in time order there is also a **zone map**: for each window of time, the table remembers the lowest and highest key of the rows whose date falls in it, and a date-range query reads only that stretch.

```csharp
[TkTable("readings")]
public sealed partial class Reading
{
    [TkKey] public Guid Id { get; set; }                       // UUID v7: grows with time

    [TkZoneMap] public DateTimeOffset At { get; set; }         // one-hour windows

    public double Value { get; set; }
}

var lastDay = Reading.Fields.At.Between(now.AddDays(-1), now);
await foreach (var reading in readings.QueryAsync(lastDay))    // ZoneScan, "zone_At"
    Process(reading);
```

| | Zone map | Secondary index |
| --- | --- | --- |
| What it stores | One entry per window of time | One entry per row |
| Cost on write | Almost none: noted in memory and written at commit | One more tree to maintain on every write |
| Date range | Reads the stretch of the table sequentially | Goes to the table once per row found |
| When it helps | Rows written roughly in date order under keys that grow | Always |
| Precision | Whole windows: reads a few extra rows and discards them | Exact |

- `BucketMinutes` (default 60) sets the window size.
- Windows only widen: deleting rows does not shrink them. A query may read more than needed, never less.
- Both can be declared on the same column: the planner uses the zone map for ranges of several windows and the index for an exact date or a short range.
- A zone map must be on a date column (`TK0018`).

[Measurements](https://github.com/mchinchilla/TekiumDB/blob/main/docs/benchmarks/fase-7.md): a one-day range over 10 million rows takes 10.7 ms against 69.4 ms in SQLite.

## UUID v7 keys

A UUID v7 starts with the millisecond it was created in. With `Guid.CreateVersion7()` as the key, rows are stored in creation order and "everything created between X and Y" is a range of the key — no date column or index needed:

```csharp
var lastHour = Order.Fields.Id.CreatedBetween(now.AddHours(-1), now);   // KeyRange
await foreach (var order in orders.QueryAsync(lastHour))
    Process(order);

Order.Fields.Id.CreatedSince(monday);      // from a moment on
Order.Fields.Id.CreatedBefore(monday);     // before a moment
```

Moments are cut to the millisecond, like the UUID itself. The same conditions work on any `Guid` column (through its index, if it has one); on a column that does not hold UUID v7 they compare the same bytes, which say nothing about the date.

The tree treats its right edge specially, so that keys that grow leave full leaves:

| How keys arrive | Leaf occupancy |
| --- | ---: |
| UUID v7, up to a few dozen per millisecond (the usual: one per operation) | 96–99 % |
| UUID v7 created in a tight loop, hundreds per millisecond | 68 %, like random: within a millisecond they have no order |
| UUID v4 | 69 %, and six times slower to insert |

To load many rows at once, [Bulk Load](Bulk-Load) sorts the keys and leaves the leaves full however they arrive. [Measurements](https://github.com/mchinchilla/TekiumDB/blob/main/docs/benchmarks/fase-8.md).

> [!TIP]
> Never generate UUIDs by hand or with `Guid.NewGuid()` if you want time order. `Guid.CreateVersion7()` is in .NET.
