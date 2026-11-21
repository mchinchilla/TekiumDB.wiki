**English** · [Español](Primeros-pasos)

# Getting Started

## Requirements

- The **.NET 11 SDK**.
- For Native AOT publishing, the platform's native toolchain (Xcode on macOS, `clang` on Linux, the Visual Studio C++ tools on Windows).

## Packages

The packages are on [nuget.org](https://www.nuget.org/packages/TekiumDB). Every push to `main` publishes a new `0.1.N` of all of them.

```bash
dotnet add package TekiumDB              # the engine and the typed API
dotnet add package TekiumDB.Sql          # and whichever others you need
dotnet tool install -g TekiumDB.Tool     # tkdb
```

Any of them brings the engine and its source generator: installing only `TekiumDB.Sql`, for example, is enough to declare `[TkTable]` types.

| Package | What for |
| --- | --- |
| `TekiumDB` | The engine and the typed API. Includes the source generator. Its only dependency is `System.IO.Hashing` |
| `TekiumDB.Sql` | SQL and the ADO.NET provider |
| `TekiumDB.Linq` | Queries with C# predicates |
| `TekiumDB.Vectors` | Vector search (depends on `System.Numerics.Tensors`) |
| `TekiumDB.EntityFrameworkCore` | Entity Framework Core provider, async only. The one package that is not Native AOT compatible, because EF Core is not |
| `TekiumDB.Caching` | `IDistributedCache` in a local file |
| `TekiumDB.DataProtection` | ASP.NET Core Data Protection keys in the database |
| `TekiumDB.HealthChecks` | The state of the database in the application's health checks |
| `TekiumDB.Tool` | `tkdb`, the command-line tool: `dotnet tool install -g TekiumDB.Tool` |

The core references none of the other packages: you pay only for what you add.

### From source

To work against the source instead, reference the projects under [`src/`](https://github.com/mchinchilla/TekiumDB/tree/main/src) from your solution, together with the generator:

```xml
<ItemGroup>
  <ProjectReference Include="../TekiumDB/src/TekiumDB.Core/TekiumDB.Core.csproj" />
  <!-- The source generator: the packages carry it inside; a project reference does not. -->
  <ProjectReference Include="../TekiumDB/src/TekiumDB.Generators/TekiumDB.Generators.csproj"
                    OutputItemType="Analyzer" ReferenceOutputAssembly="false" />
</ItemGroup>
```

This is how [`tests/TekiumDB.AotSmoke`](https://github.com/mchinchilla/TekiumDB/blob/main/tests/TekiumDB.AotSmoke/TekiumDB.AotSmoke.csproj) references it.

> [!IMPORTANT]
> With project references, the generator reference is required: without it a class marked `[TkTable]` gets no serializer and `db.Table<T>()` does not compile for it. Either way, a table class must be `partial` (error `TK0001`).

## Your first database

```csharp
using TekiumDB;

[TkTable("documents")]
public sealed partial class Document
{
    [TkKey]
    public Guid Id { get; set; }

    public string Title { get; set; } = "";

    public string? Summary { get; set; }      // nullable: it may have no value

    public DateTimeOffset CreatedAt { get; set; }
}

await using var db = await TekiumDb.OpenAsync(new DbOptions
{
    Path = "app.tkdb",                        // or InMemory = true, for tests
    Password = password.AsMemory(),           // optional: without a password nothing is encrypted
});

var docs = db.Table<Document>();

await using (var tx = await db.BeginWriteAsync())
{
    await docs.InsertAsync(tx, new Document { Id = Guid.CreateVersion7(), Title = "Hello", CreatedAt = DateTimeOffset.UtcNow });
    await tx.CommitAsync();                   // without a commit, leaving the scope rolls back
}

var one = await docs.GetAsync(id);            // null if it does not exist

await foreach (var doc in docs.ScanAsync())   // in key order
    Process(doc);

await using (var read = db.BeginRead())       // a view that does not change while others write
{
    var before = await docs.GetAsync(read, id);
}
```

What happened:

1. The source generator wrote, at compile time, the serializer of `Document` and a `Document.Fields` class with one field per column. There is no reflection at run time, which is why it works under Native AOT.
2. `OpenAsync` created `app.tkdb` (8 KiB pages by default). With a password, every page is encrypted with AES-256-GCM.
3. The table `documents` did not exist: the first write created it.
4. `CommitAsync` made the write durable and atomic. Leaving the `await using` block without committing would have rolled it back.

## The rules of the whole API

- **Async everywhere.** Every I/O operation returns `ValueTask` or `IAsyncEnumerable<T>` and accepts a `CancellationToken`. There are no synchronous methods other than `Dispose`. Synchronous ADO.NET and EF Core methods throw instead of blocking a thread.
- **Transactions are `IAsyncDisposable`.** Leaving the scope without a commit rolls back. Always dispose read transactions: one left open keeps its pages from being reused and the file grows (see [Operations](Operations#file-growth)).
- **One writer, many readers.** `BeginWriteAsync` waits its turn; readers (`BeginRead`) never wait and see an immutable snapshot.
- **One process per file.** There is no locking between processes. Open the database once and share the `TekiumDb` instance (it is safe to use from many threads).
- **A failed write poisons the transaction.** If an operation fails after it started touching trees (or violates a constraint), the transaction can only be rolled back.

## In-memory databases for tests

```csharp
await using var db = await TekiumDb.OpenAsync(new DbOptions { InMemory = true });
```

Everything behaves as with a file — encryption, transactions, indexes — and the data disappears when the database is disposed. With SQL, use `Data Source=:memory:`.

## Next steps

- [Tables and Transactions](Tables-and-Transactions) — every column type and how schemas evolve.
- [Indexes and Queries](Indexes-and-Queries) — filters, indexes and plans.
- [SQL and ADO.NET](SQL-and-ADO.NET) — if you prefer SQL or already use Dapper.
