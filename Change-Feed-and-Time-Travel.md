**English** · [Español](Change-feed-y-viaje-en-el-tiempo)

# Change Feed and Time Travel

Both features read past states of the database, and both are governed by one option:

```csharp
await using var db = await TekiumDb.OpenAsync(new DbOptions
{
    Path = "app.tkdb",
    ChangeRetention = 1000,      // how many past commits stay readable; 0 (the default) turns both off
});
```

Because a committed page is never modified, a past state is just an old root whose pages have not been reused yet. `ChangeRetention` tells the engine how many past commits to keep that way, also across closing and reopening. The cost is space: the file is larger, in proportion to the horizon, and stays that size.

## Change feed

What each commit did to the rows of a table, read **after** the commit and outside the writer. It replaces triggers for auditing, invalidating caches or feeding your own replication.

```csharp
await foreach (var change in db.WatchAsync<Order>(lastSeen, ct))
{
    // change.Kind: Insert | Update | Delete
    // change.Before, change.After, change.TransactionId
    await HandleAsync(change);
    lastSeen = change.TransactionId;           // save it after each transaction to resume
}
```

| What | How |
| --- | --- |
| What it reports | One change per row and commit, with the row before and after: the net effect of the transaction, not every step. In commit order and, within a commit, in key order |
| From where | From the id of the last transaction seen. `0` is the creation of the database; `db.LastTransactionId` is "from now on". It also holds after closing and reopening |
| When it ends | On cancellation. When it catches up with the writer, it waits for the next commit |
| What it costs | Kept commits do not release their pages. The writer never waits for the consumer |
| If the consumer falls behind | After `ChangeRetention` commits it gets `TkChangeFeedException` instead of skipping changes: read the table again and continue from there |

**How it works.** There is no separate log. Each commit records in its catalog where the previous state was, and the feed compares the table's tree before and after each commit, skipping every page the two share (a shared page says the same in both, because it is never rewritten). So the cost of reading a commit is proportional to what it changed, not to the size of the table.

[Measurements](https://github.com/mchinchilla/TekiumDB/blob/main/docs/benchmarks/fase-6.7.md) (in Spanish).

### Patterns

- **Durable consumer:** persist `lastSeen` (in the same database, in its own table, inside the transaction that applies the effect) so that a restart resumes exactly where it stopped.
- **Cache invalidation:** start from `db.LastTransactionId` at startup and evict on every change.
- **Audit log:** write `Before`/`After` to another store; the feed gives net effects, so a row inserted and deleted in the same transaction produces nothing.

## Time travel

Reading the database as it was when a past transaction committed, as far back as `ChangeRetention` reaches:

```csharp
await using var past = await db.AsOfAsync(transactionId);
var before = await orders.GetAsync(past, id);                // the row as it was then
await foreach (var order in orders.QueryAsync(past, filter)) // queries and indexes too
    Compare(order);
```

- `past` is an ordinary `TkReadTransaction`: everything that reads accepts it, including indexes.
- Transaction ids come from `TkWriteTransaction.TransactionId`, `db.LastTransactionId` and the changes of the change feed. `AsOfAsync` finds the last commit at or before the id asked for.
- Further back than the horizon, `TkStateUnavailableException`.
- While `past` lives, its state is held separately: the writer can trim the history without taking its pages. When it is disposed, its space is reused.

[Measurements](https://github.com/mchinchilla/TekiumDB/blob/main/docs/benchmarks/fase-10.6.md) (in Spanish).

> [!NOTE]
> `tkdb compact`, `tkdb repair` and their APIs do not copy the history: a compacted file starts with no past.
