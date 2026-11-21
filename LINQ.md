**English** · [Español](LINQ-es)

# LINQ

Package: `Tekium.Embedded.Linq`.

The predicate's expression tree is read and turned into the same `TkFilter` you would write by hand with `T.Fields` (see [Indexes and Queries](Indexes-and-Queries)). Nothing is compiled at run time (`Expression.Compile` is banned in the whole codebase) and fields are reached through generated code, so it works under Native AOT.

```csharp
using Tekium.Embedded.Linq;

var recent = await orders
    .Where(o => o.Customer == customer && o.CreatedAt >= since && !o.Deleted)
    .Take(50)
    .ToListAsync();

await foreach (var order in orders.Where(o => o.Total > 1000m))
    Process(order);

var first = await orders.Where(o => o.Customer == customer).FirstOrDefaultAsync();
```

## Operators

| On `TkQuery<T>` | |
| --- | --- |
| `Where` | Can be chained; the conditions are joined with `And` |
| `Skip`, `Take` | Over the rows in the order the engine reads them: there is no `OrderBy` |
| `Select(row => …)` | A projection applied to each row that comes out. It takes a `Func`, not an expression: it is not translated, it just runs |
| `ToListAsync`, `FirstOrDefaultAsync`, `AnyAsync`, `CountAsync` | Run the query |
| `ExplainAsync` | The plan, as in the typed API |
| `AsAsyncEnumerable` | The rows as an `IAsyncEnumerable<T>`, to continue in memory |

## The rule: translate or refuse

The LINQ layer **never filters in memory behind your back**. Either the engine can run the predicate, or you get an error that says which part it cannot.

| | |
| --- | --- |
| Supported | Comparing a stored property with a value (`==`, `<`, `<=`, `>`, `>=`), joining with `&&`, asking about nulls (`x.P == null`, `x.P != null`), `bool` flags (`o.Paid`, `!o.Paid`), enums. The value can be anything that does not depend on the row (a local, a field, a method call), and is computed once |
| JSON paths | `TextAt("$.path")` and `NumberAt("$.path")` on a `TkJson` property, only for a path declared with `[TkJsonIndex]` (see [JSON Documents](JSON-Documents)) |
| Refused when the query is built | `||`, `!=` between values, methods on a property, comparing two properties: `NotSupportedException`, saying which part and why |
| Does not compile | Ordering, grouping, joining |

`TkQuery<T>` deliberately implements neither `IQueryable<T>` nor `IAsyncEnumerable<T>`. If it did, an unsupported operator would silently fall back to LINQ-to-Objects. As it is, the compiler rejects what the engine does not do.

To do the rest in memory you have to ask for it explicitly:

```csharp
var sorted = orders.Where(o => o.Customer == id)
    .AsAsyncEnumerable()          // from here on, plain async LINQ over the rows
    .OrderBy(o => o.Total);
```

## Using an index

The translated filter goes through the same planner as a hand-written one: an equality on an indexed property, or a range on a zone-mapped date, uses that index. Every returned row is checked against the full predicate again.

[Measurements and details](https://github.com/mchinchilla/TekiumDB/blob/main/docs/benchmarks/fase-11.md) (in Spanish).
