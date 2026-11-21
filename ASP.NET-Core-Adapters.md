**English** · [Español](Adaptadores-ASP.NET-Core)

# ASP.NET Core Adapters

Three small packages, each with only the dependency it adapts to. The core gains none. Each one uses the core's public API only.

```csharp
await using var db = await TekiumDb.OpenAsync(new DbOptions { Path = "app.tkdb", Password = password.AsMemory() });
var keys = await TkXmlRepository.CreateAsync(db);                       // Tekium.Embedded.DataProtection

builder.Services.AddTekiumDistributedCache(_ => db);                    // Tekium.Embedded.Caching
builder.Services.AddDataProtection().PersistKeysToTekiumDb(keys);
builder.Services.AddHealthChecks().AddTekiumDb(_ => db);                // Tekium.Embedded.HealthChecks
```

Open the database **once** and share it: several adapters and the application's own tables can live in the same file.

## Distributed cache — `Tekium.Embedded.Caching`

`TkDistributedCache` is an `IDistributedCache` that survives restarts, with no server. Absolute and sliding expiration.

```csharp
builder.Services.AddTekiumDistributedCache(_ => db, options =>
{
    options.ExpiredItemsDeletionInterval = TimeSpan.FromMinutes(30);
    options.SlidingRenewalThreshold = 0.1;
});
```

| `TkCacheOptions` | Default | Meaning |
| --- | --- | --- |
| `ExpiredItemsDeletionInterval` | 30 min | How often expired entries are deleted. There is no background thread: deletion happens inside a `SetAsync` once this long has passed since the last one |
| `SlidingRenewalThreshold` | 0.1 | How much of a sliding window must have passed before a read renews it. Renewing is a durable commit; with 0, every read of a sliding entry is one. With 0.1 an entry lives between 90 % and 100 % of its window after its last read |
| `TimeProvider` | `TimeProvider.System` | Where the time comes from (useful in tests) |

Worth knowing:

- Only the `…Async` methods work; the synchronous ones throw `NotSupportedException`, because TekiumDB does no synchronous I/O.
- Every `SetAsync` is a durable commit.
- An expired entry is never returned, whether or not it has been deleted yet.

## Data Protection keys — `Tekium.Embedded.DataProtection`

`TkXmlRepository` keeps the ASP.NET Core Data Protection key ring in the database: encrypted at rest if the database is.

```csharp
var keys = await TkXmlRepository.CreateAsync(db);
builder.Services.AddDataProtection().PersistKeysToTekiumDb(keys);

// At shutdown, or in a test, to be sure the last key reached the file:
await keys.FlushAsync();
```

Data Protection's `IXmlRepository` interface is synchronous. Instead of blocking a thread on I/O, the repository reads all keys once in `CreateAsync` and serves them from memory, and writes a new key to the file right after it is stored, chaining each write to the previous one.

> [!WARNING]
> If the process dies in the milliseconds between a new key being created and being written, that key is lost (Data Protection creates another). This window was an explicit design decision. `FlushAsync` waits for pending writes and reports one that failed.

## Health checks — `Tekium.Embedded.HealthChecks`

```csharp
builder.Services.AddHealthChecks()
    .AddTekiumDb(_ => db);                                         // fast: no I/O

builder.Services.AddHealthChecks()
    .AddTekiumDb(_ => db, name: "tekiumdb-verify", configure: o => o.Verify = true);   // thorough
```

| | |
| --- | --- |
| By default | Healthy when the database is open and accepts writes (`IsOpen`, `AcceptsWrites`). No I/O |
| `Verify = true` | Also runs [`VerifyAsync`](Operations#verifying-an-open-database): damage is *Unhealthy*, warnings are *Degraded*. Its cost grows with the file, so run it now and then, not every few seconds |
| `MaxReportedFindings` | How many findings go into the report (5 by default) |

`AcceptsWrites` turns false after a commit whose outcome is uncertain (a disk error while writing the commit record); the database must be reopened. That is the situation the fast check exists to catch.
