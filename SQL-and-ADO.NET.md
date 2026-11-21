**English** · [Español](SQL-y-ADO.NET)

# SQL and ADO.NET

Package: `Tekium.Embedded.Sql`. An ADO.NET provider (`TkConnection`, `TkCommand`, `TkDataReader`, `TkParameter`, `TkDbTransaction`) that Dapper uses with no adapter.

```csharp
using Dapper;
using Tekium.Embedded.Sql;

await using var connection = new TkConnection("Data Source=app.tkdb;Password=…");
await connection.OpenAsync();

await connection.ExecuteAsync("CREATE TABLE orders (id BIGINT PRIMARY KEY, customer UUID NOT NULL, total DECIMAL NOT NULL)");
await connection.ExecuteAsync("INSERT INTO orders (id, customer, total) VALUES (@Id, @Customer, @Total)", orders);
var big = await connection.QueryAsync<Order>(
    "SELECT * FROM orders WHERE customer = @c AND total > @t ORDER BY total DESC LIMIT 20", new { c, t });
```

## Connecting

A connection either opens its own database from a connection string, or shares one the application already opened:

```csharp
await using var connection = new TkConnection(db);   // shares an open TekiumDb
```

Connection string keys (case-insensitive):

| Key | Meaning | Default |
| --- | --- | --- |
| `Data Source` | Path of the file, or `:memory:` | required |
| `Password` | Encryption password; empty means not encrypted | empty |
| `Cache Size` | Page cache, in MiB | `256` |
| `Change Retention` | Past commits kept for the change feed and time travel | `0` |
| `Stored Procedures` | `true` to allow creating and running stored procedures | `false` |

> [!WARNING]
> A database file must be open **once per process**. If the application also uses the typed API, open the `TekiumDb` once and pass it to `new TkConnection(db)` instead of opening the same file twice.

## Async only

`OpenAsync`, `ExecuteReaderAsync`, `ExecuteNonQueryAsync`, `ExecuteScalarAsync`, `BeginTransactionAsync`, `ReadAsync`… ADO.NET's synchronous methods throw: TekiumDB does no synchronous I/O. With Dapper, use `QueryAsync`, `ExecuteAsync`, `ExecuteScalarAsync`.

Errors in a statement (syntax, unknown table or column, wrong type) are `TkSqlException`, a `DbException`.

## What the SQL covers

| | |
| --- | --- |
| Queries | `SELECT` with `INNER JOIN` and `LEFT JOIN`, `WHERE`, `GROUP BY`, `HAVING`, `ORDER BY`, `LIMIT` |
| Writes | `INSERT`, `UPDATE`, `DELETE`, each with `RETURNING` |
| Schema | `CREATE TABLE`, `CREATE INDEX`, `CREATE VIEW`, `CREATE PROCEDURE` and their `DROP`; `ALTER TABLE` to add, drop, rename or change a column, add and drop a foreign key, or rename the table; `ALTER INDEX … RENAME TO` |
| Other | `CALL`, `EXPLAIN` |
| Subqueries | `EXISTS (…)`, `x IN (…)`, a query as a value, a query in `FROM`. They can read the row of the outer query and run once per row (once in total if they read nothing from outside) |
| Expressions | `CASE`, `CAST`, `LIKE`, `BETWEEN`, `IN`, arithmetic, `||`, `COALESCE`, `LOWER`, `UPPER`, `LENGTH`, `ABS`, `STARTSWITH`, `ENDSWITH`, `CONTAINS` |
| JSON | `->`, `->>`, `JSON_EXTRACT`, `JSON_VALUE`, `JSON_QUERY`, `JSON_EXISTS`, `JSON_TYPE` — see [JSON Documents](JSON-Documents) |
| Not available | `UNION`, right and full joins, changing the primary key, subqueries in `GROUP BY` queries or in `UPDATE`/`DELETE`, vector search from SQL |

`NULL` follows SQL's three-valued logic. Column type names are listed in [Reference](Reference#sql-type-names).

**Keys.** A whole-number primary key left out of an `INSERT` is the one after the highest in the table (this is what EF Core uses together with `RETURNING`).

## The same tables as the typed API

SQL and `[TkTable]` types share tables. SQL reads the tables declared by types, and what it writes is byte for byte what the typed API would write — rows and index entries.

- A table with **expression indexes**, **zone maps** or **`CHECK` constraints** can be read with SQL but not written: SQL cannot compute those, so the table is read-only for it.
- SQL knows a table as its type last wrote it. To make a new table, or new columns of a type, visible to SQL before the application writes a row, call [`Table<T>.EnsureAsync`](Tables-and-Transactions#preparing-a-table-ensureasync).

## Foreign keys

`REFERENCES other` on a column, or `FOREIGN KEY (column) REFERENCES other`, in `CREATE TABLE` or `ALTER TABLE … ADD CONSTRAINT`. One column that refers to the primary key of a table.

- The referred row must exist, and cannot be deleted while something refers to it. Checked row by row, not at the end of the statement.
- `ON DELETE CASCADE` and `SET NULL` are rejected when declared.
- A violation aborts the transaction.
- It uses an index that starts with the column (creating one named after the constraint if there is none). It is the same constraint `[TkForeignKey]` declares, in the same bytes.
- You cannot drop the index a foreign key uses, or a table another one refers to.

## Changing a schema

| Statement | What it does |
| --- | --- |
| `ALTER TABLE t ADD COLUMN c TYPE [NOT NULL] [DEFAULT v]` | Rewrites no row: existing rows read the column as `NULL`, or as the zero of its type if it cannot be `NULL`. Only a `DEFAULT` that is something else writes them again. The default is for the existing rows; it is not kept for later inserts |
| `DROP COLUMN c` | Writes every row again without it (otherwise a new column with the same name would recover the old value) |
| `RENAME COLUMN a TO b` | Writes every row again; indexes over it keep their entries with the new names |
| `ALTER COLUMN c TYPE [NOT NULL \| NULL] [DEFAULT v]` | Converts every row. A value is converted only if nothing of it is lost (5000000000 does not become an `INT`, 2.5 does not become 2, `'1.0'` does not become 1.0). Rows with `NULL` in a column that becomes `NOT NULL` take the `DEFAULT`, or the change is refused. Indexes whose column changes type or nullability are rebuilt |
| `ALTER TABLE t RENAME TO u` | Moves no row: moves the catalog entries and renames the table in the foreign keys on both sides |
| `ALTER INDEX i RENAME TO j` | Renames the index |

Rules for the rewriting statements:

- **Everything is checked before anything is written**: conversions, `NOT NULL`, unique indexes being rebuilt.
- Not allowed: the primary key, dropping a column an index uses, changing the type of a foreign-key column, and changing anything a view or stored procedure names.
- Each change uses one of the table's **255 schema versions**.
- A rewrite holds the table in memory. A million rows with two indexes takes about 1 to 1.7 s ([measurements](https://github.com/mchinchilla/TekiumDB/blob/main/docs/benchmarks/fase-18.md)).

## Views

```sql
CREATE VIEW big_orders AS SELECT * FROM orders WHERE total > 1000;
SELECT customer, COUNT(*) FROM big_orders GROUP BY customer;
```

Stored queries, read-only, kept as text in the catalog. They can use other views; one that would end up using itself is rejected when created.

## `EXPLAIN`

```sql
EXPLAIN SELECT * FROM orders WHERE customer = @c
```

Shows the chosen path — key, range, index or scan — with the estimated rows (from the shape of each index's tree) and the rows that actually came out. The plan only narrows what is read: the `WHERE` and every `ON` are evaluated in full on each row.

## Calling C# and stored procedures

`SELECT slugify(name) FROM products` and `CALL archive_orders(@before)`: see [Routines and Stored Procedures](Routines-and-Stored-Procedures).

[Measurements and details](https://github.com/mchinchilla/TekiumDB/blob/main/docs/benchmarks/fase-12.md) (in Spanish).
