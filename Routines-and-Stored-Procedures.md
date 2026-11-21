**English** · [Español](Rutinas-y-procedimientos-almacenados)

# Routines and Stored Procedures

SQL can call code in two ways:

| | C# routines | Stored procedures (PL/Tk) |
| --- | --- | --- |
| Where the code lives | In the application | In the database file |
| Written in | C# | PL/Tk, a small subset of PL/pgSQL |
| Functions (in expressions) | ✓ scalar and vectorized | |
| Procedures (`CALL`) | ✓ | ✓ |
| Enabled | When the application registers them | Only with `AllowStoredProcedures = true` |
| Deploy a change | Redeploy the application | `DROP` / `CREATE PROCEDURE` |

## C# functions and procedures

Static methods of the application, marked with attributes. A source generator writes, at compile time, the code that passes them their arguments: no reflection, and it works under Native AOT.

```csharp
public static class Routines
{
    [TkFunction("slugify", Deterministic = true)]
    public static string Slugify(ReadOnlySpan<char> text) { … }

    [TkFunction("abs_delta", Vectorized = true)]          // one block of rows per call
    public static void AbsDelta(ReadOnlySpan<double> a, ReadOnlySpan<double> b, Span<double> result) { … }

    [TkProcedure("archive_orders")]
    public static async ValueTask<int> ArchiveOrders(TkContext context, DateTimeOffset before, CancellationToken ct) =>
        await context.ExecuteAsync("DELETE FROM orders WHERE placed < @before",
            new Dictionary<string, object?> { ["before"] = before }, ct);
}

database.UseRoutines(TkRoutines.All);                     // TkRoutines is written by the generator

await connection.QueryAsync("SELECT slugify(name), abs_delta(price, cost) FROM products");
await connection.ExecuteAsync("CALL archive_orders(@before)", new { before });
```

| | |
| --- | --- |
| Scalar function | Takes and returns `bool`, `int`, `long`, `double`, `decimal`, `string`, `Guid`, `DateTime`, `DateTimeOffset` or `byte[]`. Given NULL for a parameter that cannot be null, it is not called and the result is NULL |
| `Deterministic` | With constant arguments it is computed once per statement; with arguments from the row the result is reused while the arguments repeat |
| `Vectorized` | Receives blocks of up to 1,024 rows as `ReadOnlySpan<T>` (`double`, `float`, `long`, `int`), in the select list and in aggregates; elsewhere it is called row by row. Today it is **not faster** than the scalar form, because the SQL executor works row by row ([measured](https://github.com/mchinchilla/TekiumDB/blob/main/docs/benchmarks/fase-13.md)) |
| Procedure | Takes a `TkContext` first and returns a task. Runs with `CALL`, inside the transaction of the statement: what it writes (with the typed API or with SQL) commits or rolls back with it |
| Resolution | A query or view that names a function the application did not register fails when it is prepared, before reading a row |
| Compile errors | What cannot be a routine (a type SQL has no value for, a private method, two with the same name) is an error `TK0019`–`TK0023` |

A C# function called from SQL costs about 30 ns per row — the same as the equivalent expression written in SQL ([measured](https://github.com/mchinchilla/TekiumDB/blob/main/docs/benchmarks/fase-13.md)).

## Stored procedures (PL/Tk)

A procedure can also live in the file. It is compiled when created and kept in the catalog as a program for a small virtual machine. It travels with the file: a backup or a compacted copy carries it.

```sql
CREATE PROCEDURE archive_orders(p_before TIMESTAMPTZ) RETURNS INT AS $$
DECLARE n INT := 0;
BEGIN
    FOR r IN SELECT id, total FROM orders WHERE placed < p_before LOOP
        INSERT INTO orders_archive (id, total) VALUES (r.id, r.total);
        DELETE FROM orders WHERE id = r.id;
        n := n + 1;
    END LOOP;
    RETURN n;
END $$
```

```csharp
await using var db = await TekiumDb.OpenAsync(new DbOptions { Path = "app.tkdb", AllowStoredProcedures = true });
await using var connection = new TkConnection(db);
var archived = await connection.ExecuteScalarAsync<int>("CALL archive_orders(@before)", new { before });
```

### The language

`DECLARE`, assignment (`:=`), `IF`/`ELSIF`/`ELSE`, `WHILE`, `FOR row IN SELECT … LOOP`, `RETURN`, `RAISE`, `CALL … INTO`, and `SELECT … INTO`, `INSERT`, `UPDATE`, `DELETE`.

Not in the language: dynamic SQL, exception handlers, composite types, DDL.

Variables used inside a SQL statement become parameters. A variable with the same name as a column of a table its statement uses is rejected when the procedure is created (so `WHERE id = id` can never mean two things); the convention is a prefix, as `p_before` above.

### Safety

A stored procedure is program inside a data file, and is treated that way.

| | |
| --- | --- |
| Off by default | Nothing in the file runs, and none can be created, unless the database is opened with `AllowStoredProcedures = true` (`Stored Procedures=true` in a connection string). Opening a file someone sent you never runs its code |
| What it can do | Compute, run `SELECT`/`INSERT`/`UPDATE`/`DELETE` in the transaction it was called in, and call other procedures (stored ones, or C# ones the application registered). No I/O, no network, no way to reach other code |
| Limits | `ProcedureInstructionLimit` (10 million by default, shared by the whole call) stops a loop that never ends; `ProcedureCallDepth` (32, at most 256) stops endless recursion. Both raise an error |
| When one fails | The transaction it ran in can only be rolled back: a procedure stopped halfway never leaves half its work to be committed |
| Checked when created | Unknown variables and functions, a `RETURN` with a value in a procedure that returns nothing, a variable named like a column |
| A damaged program | Is verified before it runs (operands in range, jumps to the start of an instruction, constants of the right kind): it is either refused, saying why, or runs within the same limits. It cannot make the engine read outside its own registers and code |

### C# or stored?

Work over data costs about the same either way (2–9 % more when stored): the time goes to the data, not to the interpreter. One turn of an empty loop is about 100 ns ([measured](https://github.com/mchinchilla/TekiumDB/blob/main/docs/benchmarks/fase-14.md)).

- **Stored**: no redeploy, visible to every application that opens the file, travels with backups.
- **C#**: faster at pure computation, can use any library, and is under your normal code review and tests.
