**English** · [Español](Entity-Framework-Core-es)

# Entity Framework Core

Package: `Tekium.Embedded.EntityFrameworkCore`. An existing model works without rewriting the application, as long as it uses the **asynchronous** API. It talks to the database through the public API of the [ADO.NET provider](SQL-and-ADO.NET).

```csharp
public sealed class Shop(DbContextOptions<Shop> options) : DbContext(options)
{
    public DbSet<Blog> Blogs => Set<Blog>();
    public DbSet<Post> Posts => Set<Post>();
}

var options = new DbContextOptionsBuilder<Shop>()
    .UseTekium("Data Source=app.tkdb;Password=…")          // or UseTekium(db), sharing an open TekiumDb
    .Options;

await using var shop = new Shop(options);
await shop.Database.EnsureCreatedAsync();

shop.Add(new Blog { Name = "Engine notes", Posts = { new Post { Title = "Copy-on-write" } } });
await shop.SaveChangesAsync();

var busy = await shop.Blogs
    .Where(b => b.Posts.Any(p => p.Likes > 10))
    .Include(b => b.Posts)
    .OrderBy(b => b.Name)
    .Take(20)
    .ToListAsync();
```

## Checked against SQLite

Every operation in the provider's tests runs on TekiumDB and on EF Core's SQLite provider with the same model (and the same chain of migrations), and must give the same result. What SQLite cannot do (dates with an offset) is compared with LINQ over objects.

## What works

| | |
| --- | --- |
| Database | `EnsureCreatedAsync`, `EnsureDeletedAsync`, `MigrateAsync` |
| Saving | `SaveChangesAsync` with inserts, updates and deletes, and its concurrency check; `ExecuteUpdateAsync`, `ExecuteDeleteAsync`; transactions |
| Queries | `Where`, `OrderBy`, `Skip`/`Take`, `Include`/`ThenInclude` (single and split), `Any`, `All`, `Count`, `First`, `Single`, `Find`, `Min`, `Max`, `Sum`, `Average`, `GroupBy`, `Distinct`, `Join`, `SelectMany`, `Contains`, projections, `FromSqlRaw` |
| Types | `bool`, `byte`, `short`, `int`, `long`, `float`, `double`, `decimal`, `string`, `Guid`, `DateTime`, `DateTimeOffset`, `DateOnly`, `TimeOnly`, `TimeSpan`, `byte[]`, enums, `TkJson`, `JsonElement`, and their nullable forms. Dates with an offset compare and sort as instants, which SQLite cannot do |
| Text | `StartsWith`, `EndsWith` and `Contains` compare characters, as in .NET: case matters |
| JSON | A `TkJson` or `JsonElement` property maps to `jsonb`; a `string` one to `json` or `jsonb` with `HasColumnType`; `EF.Functions.JsonValue` and `JsonExists` |

## Keys and relationships

- **Keys** have one column. An `int` or `long` key is assigned by the database; a `Guid` one by EF Core.
- **Foreign keys** are created in the database and checked by it: a reference to a missing row is not saved. They only refuse: whatever `OnDelete` says, the database deletes nothing in cascade. EF Core still deletes the dependents it has loaded; with dependents it has not loaded, the delete fails where SQLite would cascade. One column, referring to a primary key.

## Migrations

`MigrateAsync`, with its history table, each migration in one transaction:

- create, rename and drop tables;
- add, rename, change and drop columns;
- create, rename and drop indexes;
- add and drop foreign keys;
- seed data.

The operations EF Core's model differ writes for a renamed column or table, a changed type or nullability and a removed property are checked against SQLite. A change the rows do not fit fails before anything is written, and the migration is not recorded.

Operations the engine does not have — changing the primary key, `CHECK`, sequences, schemas — throw `NotSupportedException` saying which.

> [!WARNING]
> `dotnet ef database update` does not work, because it is synchronous. Apply migrations from the application with `await context.Database.MigrateAsync()`. The other `dotnet ef` commands have not been tried against this provider.

## Async only

`ToList()`, `SaveChanges()`, `EnsureCreated()` and the other synchronous methods throw `NotSupportedException`: TekiumDB does no synchronous I/O, and the provider does not fake it by blocking a thread.

## Not there

- keys of several columns;
- cascading deletes in the database;
- column defaults kept by the database (`HasDefaultValue`);
- changing the primary key;
- idempotent scripts;
- savepoints;
- `Union`.

What EF Core cannot translate fails saying so.

## Native AOT

This is the one TekiumDB package that is **not** AOT compatible: EF Core builds its queries with reflection and code generated at run time. If you need AOT, use the typed API, [LINQ](LINQ) or [SQL](SQL-and-ADO.NET).
