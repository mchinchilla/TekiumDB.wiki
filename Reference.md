**English** · [Español](Referencia)

# Reference

- [`DbOptions`](#dboptions)
- [`TekiumDb`](#tekiumdb)
- [Connection string](#connection-string)
- [Attributes](#attributes)
- [Column types](#column-types)
- [SQL type names](#sql-type-names)
- [Exceptions](#exceptions)
- [Compiler diagnostics](#compiler-diagnostics)
- [Size limits](#size-limits)

## `DbOptions`

| Property | Default | Meaning |
| --- | --- | --- |
| `Path` | — | Path of the database file. Created if it does not exist |
| `InMemory` | `false` | The database lives in memory and disappears when disposed. Everything else behaves as with a file |
| `Password` | empty | Empty means no encryption. Used to derive the key and not kept: pass a `char[]` to be able to wipe it |
| `PageSize` | `8192` | 4096, 8192, 16384 or 32768, for a new database. An existing file keeps its own |
| `Compression` | `false` | A new database compresses its pages with Zstandard. Reduces bytes written, not file size |
| `CompressionLevel` | `3` | Zstandard level: higher is smaller and slower |
| `CacheSizeMb` | `256` | Memory the page cache may use, in MiB |
| `ChangeRetention` | `0` | Past commits that stay readable, for the [change feed and time travel](Change-Feed-and-Time-Travel). Zero keeps none |
| `Diagnostics` | `false` | Publish [counters](Operations#metrics) through the `Tekium.Embedded` meter |
| `DiagnosticsName` | path or `memory` | The value of the `tekium.db` tag on every counter |
| `AllowStoredProcedures` | `false` | Allow creating and running [stored procedures](Routines-and-Stored-Procedures#stored-procedures-pltk) |
| `ProcedureInstructionLimit` | `10_000_000` | Instructions one call may execute, counting the procedures it calls |
| `ProcedureCallDepth` | `32` | How deep procedures may call one another (at most `MaxProcedureCallDepth`, 256) |

## `TekiumDb`

| Member | |
| --- | --- |
| `OpenAsync(options)` | Opens or creates a database |
| `Table<T>()` | The table of a `[TkTable]` type. Costs nothing |
| `BeginWriteAsync()` | The write transaction (waits for the previous writer) |
| `BeginRead()` | A read transaction over the current snapshot. Never waits |
| `AsOfAsync(transactionId)` | A read transaction over a past commit |
| `WatchAsync<T>(sinceTransaction)` | The change feed of a table |
| `BackupAsync(path, options?)` | Hot backup |
| `VerifyAsync()` | Checks every page in use, reading the disk |
| `ChangePasswordAsync(newPassword)` | Rewrites the header with a new password |
| `LastTransactionId` | The id of the last commit |
| `IsEncrypted`, `IsCompressed` | How the file was created |
| `IsOpen`, `AcceptsWrites` | Health, with no I/O |
| `MeterName` | `"Tekium.Embedded"` |
| `DisposeAsync()` | Closes the file |

Extension methods from other packages: `VectorIndex<TKey>(name, options)` (Vectors), `UseRoutines(routines)` (Sql).

## Connection string

For `TkConnection` and `UseTekium(…)`. Keys are case-insensitive.

| Key | `DbOptions` equivalent | Default |
| --- | --- | --- |
| `Data Source` | `Path`, or `:memory:` for `InMemory` | required |
| `Password` | `Password` | empty |
| `Cache Size` | `CacheSizeMb` | `256` |
| `Change Retention` | `ChangeRetention` | `0` |
| `Stored Procedures` | `AllowStoredProcedures` (`true`/`false`) | `false` |

Other options (page size, compression, diagnostics) are only available by opening a `TekiumDb` yourself and passing it to `new TkConnection(db)` or `UseTekium(db)`.

## Attributes

| Attribute | On | Properties |
| --- | --- | --- |
| `[TkTable("name")]` | class | Name (defaults to the class name; renaming the class later does not change it) |
| `[TkKey]` | property | — |
| `[TkColumn("name")]` | property | The stored name |
| `[TkIgnore]` | property | — |
| `[TkIndex]` | property, or class with column names | `Name`, `Where`, `Unique` |
| `[TkZoneMap]` | date property | `BucketMinutes` (60) |
| `[TkCheck]` | computed `bool` property | `Name` |
| `[TkForeignKey(typeof(T))]` | property | `Name` |
| `[TkJsonText]` | `TkJson` property | — |
| `[TkJsonIndex("$.path")]` | `TkJson` property | `Type` (`Text` or `F64`), `Name`, `Unique` |
| `[TkFunction("name")]` | static method | `Deterministic`, `Vectorized` |
| `[TkProcedure("name")]` | static method | — |

## Column types

`TkColumnType` values are file format and never change.

| Value | Name | C# |
| ---: | --- | --- |
| 1 | `Boolean` | `bool` |
| 2 | `U8` | `byte` |
| 3 | `I8` | `sbyte` |
| 4 | `I16` | `short` |
| 5 | `U16` | `ushort` |
| 6 | `I32` | `int` |
| 7 | `U32` | `uint` |
| 8 | `I64` | `long` |
| 9 | `U64` | `ulong` |
| 10 | `F32` | `float` |
| 11 | `F64` | `double` |
| 12 | `Numeric` | `decimal` |
| 13 | `Character` | `char` |
| 14 | `Uuid` | `Guid` |
| 15 | `DateTime` | `DateTime` |
| 16 | `DateTimeOffset` | `DateTimeOffset` |
| 17 | `TimeSpan` | `TimeSpan` |
| 18 | `DateOnly` | `DateOnly` |
| 19 | `TimeOnly` | `TimeOnly` |
| 20 | `Text` | `string` |
| 21 | `Bytes` | `byte[]` |
| 22 | `Json` | `TkJson` with `[TkJsonText]` |
| 23 | `Jsonb` | `TkJson` |

Enums are stored as their underlying integer type.

## SQL type names

| SQL | Type |
| --- | --- |
| `BOOLEAN`, `BOOL`, `BIT` | `Boolean` |
| `TINYINT` | `U8` |
| `SMALLINT` | `I16` |
| `INT`, `INTEGER` | `I32` |
| `BIGINT` | `I64` |
| `REAL` | `F32` |
| `DOUBLE`, `DOUBLE PRECISION`, `FLOAT` | `F64` |
| `DECIMAL`, `NUMERIC`, `MONEY` | `Numeric` |
| `TEXT`, `VARCHAR`, `NVARCHAR`, `CHAR`, `NCHAR`, `STRING` | `Text` |
| `UUID`, `GUID`, `UNIQUEIDENTIFIER` | `Uuid` |
| `TIMESTAMP`, `TIMESTAMPTZ`, `DATETIMEOFFSET` | `DateTimeOffset` |
| `DATETIME` | `DateTime` |
| `DATE` | `DateOnly` |
| `TIME` | `TimeOnly` |
| `INTERVAL` | `TimeSpan` |
| `BLOB`, `BYTEA`, `VARBINARY`, `BINARY` | `Bytes` |
| `JSON` | `Json` |
| `JSONB` | `Jsonb` |

## Exceptions

| Exception | When |
| --- | --- |
| `TkDuplicateKeyException` | A row with the same key is already in the table |
| `TkConstraintException` | A write would break a `CHECK`, `UNIQUE` or `FOREIGN KEY`. Has `Constraint`, `Table`, `Key`. The transaction is aborted |
| `TkIndexKeyTooLargeException` | An index entry of the row would be longer than 1/16 of a page |
| `TkRowTooLargeException` | A row is larger than the engine can store (256 MiB) |
| `TkSchemaException` | The type of a row cannot read or write the table as it is stored |
| `TkChangeFeedException` | The change feed consumer fell further behind than `ChangeRetention`, or asked for changes from before they were kept |
| `TkStateUnavailableException` | `AsOfAsync` asked for a state older than the horizon |
| `TkSqlException` | (Sql, a `DbException`) A statement could not be understood or run |
| `CryptographicException` | Wrong password or damaged key data; password given for an unencrypted file or missing for an encrypted one |
| `NotSupportedException` | A synchronous ADO.NET / EF Core / `IDistributedCache` method; a LINQ predicate the engine cannot run; an EF Core operation the engine does not have |

## Compiler diagnostics

Reported by the source generator. All are errors.

| Id | Meaning |
| --- | --- |
| `TK0001` | A table type must be `partial` |
| `TK0002` | A table needs a key |
| `TK0003` | A table has one key |
| `TK0004` | A property has a type that cannot be stored |
| `TK0005` | A property has a type that cannot be a key |
| `TK0006` | A table type needs a parameterless constructor |
| `TK0007` | This kind of type cannot be a table |
| `TK0008` | Two properties are stored under the same name |
| `TK0009` | A table needs columns |
| `TK0010` | An index names a property that cannot be indexed |
| `TK0011` | Two indexes have the same name |
| `TK0012` | The condition of a partial index cannot be understood |
| `TK0013` | An index declared on the class must name its properties |
| `TK0014` | A table type cannot have a member named `Fields` |
| `TK0015` | A `CHECK` constraint must be a `bool` property with a body |
| `TK0016` | A `FOREIGN KEY` must be a column of the type of the key it refers to |
| `TK0017` | Two constraints have the same name |
| `TK0018` | A zone map must be on a date column |
| `TK0019` | A SQL routine must be a static method generated code can call |
| `TK0020` | A SQL function uses a type SQL has no value for |
| `TK0021` | A vectorized function takes spans in and a span out |
| `TK0022` | A procedure takes a `TkContext` first and returns a task |
| `TK0023` | Two SQL routines have the same name |
| `TK0024` | A JSON document is not indexed whole |
| `TK0025` | `[TkJsonText]` goes on a `TkJson` property |
| `TK0026` | `[TkJsonIndex]` indexes a TEXT or DOUBLE value at a path of a `TkJson` property |

## Size limits

| What | Limit |
| --- | --- |
| Row | 256 MiB |
| Value stored inline in a leaf | 1/4 of a page; larger values go to overflow pages transparently |
| Index entry (indexed values + key) | 1/16 of a page (512 bytes with 8 KiB pages) |
| Schema versions per table | 255 |
| Rows per vectorized function call | 1,024 |
| Stored procedure call depth | 256 |
| Processes per file | 1 |
| Concurrent writers | 1 |
