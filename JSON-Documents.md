**English** · [Español](Documentos-JSON)

# JSON Documents

Two column types for a document, as in PostgreSQL:

| | `json` | `jsonb` |
| --- | --- | --- |
| Stores | The text exactly as written, checked to be strict JSON | A binary form: keys sorted and not repeated, each number once and exactly |
| A repeated key | Reads the first value (as SQLite) | Keeps the last (as PostgreSQL) |
| Reading a path | Parses the text: about 0.3–3 µs | Follows offsets without parsing: about 50–110 ns |
| Size | The text | About twice the compact text |
| In C# | `TkJson` with `[TkJsonText]` | `TkJson` (the default) |

Two `jsonb` documents that say the same have the same bytes. An invalid document is rejected when it is written. [Measurements](https://github.com/mchinchilla/TekiumDB/blob/main/docs/benchmarks/fase-19.md).

## In the typed API

`TkJson` is an immutable value. `default(TkJson)` is the JSON document `null`, which is not the same as a column with no value (use `TkJson?` for that).

```csharp
[TkTable("products")]
public sealed partial record Product
{
    [TkKey] public int Id { get; set; }

    [TkJsonIndex("$.sku", Unique = true)]
    [TkJsonIndex("$.price", Type = TkColumnType.F64)]
    public TkJson Attributes { get; set; }                       // jsonb

    [TkJsonText] public TkJson Raw { get; set; }                 // json: the text as it came
}

await products.InsertAsync(tx, new Product { Id = 1, Attributes = TkJson.Parse("""{"sku":"a-1","price":12.5}""") });
```

Values of the application go in and out with a `JsonTypeInfo<T>` from a `System.Text.Json` source-generated context, so this works under Native AOT:

```csharp
TkJson doc = TkJson.Serialize(settings, AppJson.Default.Settings);
Settings? back = doc.Deserialize(AppJson.Default.Settings);

string? sku = doc.TextAt("$.sku");        // read one value at a path
double? price = doc.NumberAt("$.price");
```

With [LINQ](LINQ), a path declared with `[TkJsonIndex]` can be queried:

```csharp
var one = await products.Where(p => p.Attributes.TextAt("$.sku") == "a-1").FirstOrDefaultAsync();   // by its index
var cheap = await products.Where(p => p.Attributes.NumberAt("$.price") < 20).ToListAsync();
```

A path that no `[TkJsonIndex]` declares is refused, as LINQ refuses anything it cannot run in the engine.

## In SQL

```sql
CREATE TABLE products (id INT PRIMARY KEY, attributes JSONB NOT NULL);
CREATE UNIQUE INDEX by_sku ON products (JSON_VALUE(attributes, '$.sku'));
CREATE INDEX by_price ON products (JSON_VALUE(attributes, '$.price') AS DOUBLE);

SELECT id, attributes ->> 'sku', attributes -> 'size'
FROM products
WHERE JSON_VALUE(attributes, '$.price') < 20;
```

| Function | Gives |
| --- | --- |
| `JSON_EXTRACT(doc, path)`, `doc ->> path` | The SQL value at a path |
| `doc -> path` | The value as a document |
| `JSON_VALUE(doc, path)` | Only scalars |
| `JSON_QUERY(doc, path)` | Only arrays and objects |
| `JSON_EXISTS(doc, path)` | Whether the path exists |
| `JSON_TYPE(doc, path)` | The JSON type at the path |

Every one is tested against SQLite's `json_extract`, `->` and `->>` on the same documents.

**Paths:** `$`, `.name`, `."any name"`, `[2]`, `[#-1]` for the last element. After `->` and `->>`, a name or a position alone is a path, as in SQLite.

## Indexes on a path

`[TkJsonIndex]` and `CREATE INDEX … (JSON_VALUE(column, 'path') [AS DOUBLE])` are the same index, byte for byte, and both SQL and the typed API keep it up to date.

- A **TEXT** index holds strings (and the text of arrays and objects); a **DOUBLE** one holds numbers.
- The planner uses it only for the same column and the same path.
- A DOUBLE rounds, so its bounds are made inclusive and the `WHERE` decides on every row.
- `Unique = true` / `CREATE UNIQUE INDEX` make it a [constraint](Constraints).

## Rules

- A document is **never a key** and is **never indexed whole** (`TK0024`): index a value at a path.
- Whole documents compare equal when they say the same, in any form. They sort by their canonical text: a fixed order, not a meaningful one.
- With [EF Core](Entity-Framework-Core): a `TkJson` or `JsonElement` property maps to `jsonb`; a `string` to `json` or `jsonb` with `HasColumnType`; `EF.Functions.JsonValue` and `JsonExists`.

> [!NOTE]
> The file format version did not change when these types were added: a build of TekiumDB from before JSON support treats a table with a JSON column as damaged.
