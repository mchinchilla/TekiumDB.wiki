**English** · [Español](Restricciones)

# Constraints

TekiumDB has no triggers. What triggers are usually for is covered by declarative constraints, [expression indexes](Indexes-and-Queries#secondary-indexes) and the [change feed](Change-Feed-and-Time-Travel).

Constraints are declared with attributes and checked by the engine on every write. A violation throws `TkConstraintException`, which names the constraint, the table and the row, and **aborts the transaction**: it can only be rolled back.

```csharp
[TkTable("customers")]
public sealed partial class Customer
{
    [TkKey] public Guid Id { get; set; }

    [TkIndex(Unique = true)] public string Email { get; set; } = "";     // UNIQUE
}

[TkTable("invoices")]
public sealed partial class Invoice
{
    [TkKey] public long Id { get; set; }

    [TkForeignKey(typeof(Customer))] public Guid Customer { get; set; }  // FOREIGN KEY

    public decimal Total { get; set; }

    [TkCheck] public bool TotalIsNotNegative => Total >= 0;              // CHECK
}

try
{
    await invoices.InsertAsync(tx, new Invoice { Id = 1, Customer = unknown, Total = 10 });
}
catch (TkConstraintException violation)
{
    // violation.Constraint == "fk_Customer", violation.Table == "invoices", violation.Key == "1"
}
```

| Constraint | How |
| --- | --- |
| `CHECK` | `[TkCheck]` on a `bool` property computed from the columns of the row (`TK0015` otherwise). It must be deterministic. `Name` overrides the default name |
| `UNIQUE` | `Unique = true` on a `[TkIndex]` (or a `[TkJsonIndex]`), over one or several columns, partial too. Rows with no value in any of its columns are exempt. The planner knows a lookup with all its columns fixed gives at most one row (`UniqueLookup`) |
| `FOREIGN KEY` | `[TkForeignKey(typeof(Other))]` on a column of the type of the other table's key (`TK0016` otherwise). The referred row must exist (or the column have no value), and it cannot be deleted while something refers to it. It comes with its own index |

## When they are checked

- **Before anything is touched**, on every operation: `CHECK`, then `FOREIGN KEY`, then `UNIQUE`, on the row about to be written; and, before a delete, that no row refers to it.
- **Not at commit.** Two rows that refer to each other are inserted with the reference empty and completed afterwards.
- **Adding a constraint later** is fine: the first write with the type that declares it (or [`EnsureAsync`](Tables-and-Transactions#preparing-a-table-ensureasync)) checks it against the rows already there, and if one does not comply, rejects it by name.

## No cascades

There is no `ON DELETE CASCADE` or `SET NULL`, in the typed API, in SQL or in the database behind EF Core. A foreign key only refuses. Delete the dependents first, in the same transaction.

## Constraints from SQL

`REFERENCES` and `FOREIGN KEY … REFERENCES` in SQL write the very same constraint, in the same bytes, as `[TkForeignKey]`; see [SQL and ADO.NET](SQL-and-ADO.NET#foreign-keys). A table with `CHECK` constraints is read-only for SQL, which cannot evaluate C#.
