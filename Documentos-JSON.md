[English](JSON-Documents) · **Español**

# Documentos JSON

Dos tipos de columna para un documento, como en PostgreSQL:

| | `json` | `jsonb` |
| --- | --- | --- |
| Guarda | El texto tal como se escribió, comprobado como JSON estricto | Una forma binaria: claves ordenadas y sin repetir, cada número una sola vez y exacto |
| Una clave repetida | Lee el primer valor (como SQLite) | Guarda el último (como PostgreSQL) |
| Leer una ruta | Analiza el texto: unos 0,3 a 3 µs | Sigue desplazamientos sin analizar: unos 50 a 110 ns |
| Tamaño | El del texto | Más o menos el doble que el texto compacto |
| En C# | `TkJson` con `[TkJsonText]` | `TkJson` (lo normal) |

Dos documentos `jsonb` que dicen lo mismo tienen los mismos bytes. Un documento inválido se rechaza al escribirlo. [Mediciones](https://github.com/mchinchilla/TekiumDB/blob/main/docs/benchmarks/fase-19.md).

## En la API tipada

`TkJson` es un valor inmutable. `default(TkJson)` es el documento JSON `null`, que no es lo mismo que una columna sin valor (para eso, `TkJson?`).

```csharp
[TkTable("products")]
public sealed partial record Product
{
    [TkKey] public int Id { get; set; }

    [TkJsonIndex("$.sku", Unique = true)]
    [TkJsonIndex("$.price", Type = TkColumnType.F64)]
    public TkJson Attributes { get; set; }                       // jsonb

    [TkJsonText] public TkJson Raw { get; set; }                 // json: el texto tal como llegó
}

await products.InsertAsync(tx, new Product { Id = 1, Attributes = TkJson.Parse("""{"sku":"a-1","price":12.5}""") });
```

Los valores de la aplicación entran y salen con un `JsonTypeInfo<T>` de un contexto de `System.Text.Json` generado en compilación, así que esto funciona bajo Native AOT:

```csharp
TkJson doc = TkJson.Serialize(settings, AppJson.Default.Settings);
Settings? back = doc.Deserialize(AppJson.Default.Settings);

string? sku = doc.TextAt("$.sku");        // leer un valor en una ruta
double? price = doc.NumberAt("$.price");
```

Con [LINQ](LINQ-es) se puede consultar una ruta declarada con `[TkJsonIndex]`:

```csharp
var one = await products.Where(p => p.Attributes.TextAt("$.sku") == "a-1").FirstOrDefaultAsync();   // por su índice
var cheap = await products.Where(p => p.Attributes.NumberAt("$.price") < 20).ToListAsync();
```

Una ruta que ningún `[TkJsonIndex]` declara se rechaza, como LINQ rechaza todo lo que no puede correr en el motor.

## En SQL

```sql
CREATE TABLE products (id INT PRIMARY KEY, attributes JSONB NOT NULL);
CREATE UNIQUE INDEX by_sku ON products (JSON_VALUE(attributes, '$.sku'));
CREATE INDEX by_price ON products (JSON_VALUE(attributes, '$.price') AS DOUBLE);

SELECT id, attributes ->> 'sku', attributes -> 'size'
FROM products
WHERE JSON_VALUE(attributes, '$.price') < 20;
```

| Función | Da |
| --- | --- |
| `JSON_EXTRACT(doc, path)`, `doc ->> path` | El valor de SQL en una ruta |
| `doc -> path` | El valor como documento |
| `JSON_VALUE(doc, path)` | Sólo escalares |
| `JSON_QUERY(doc, path)` | Sólo arreglos y objetos |
| `JSON_EXISTS(doc, path)` | Si la ruta existe |
| `JSON_TYPE(doc, path)` | El tipo JSON en la ruta |

Cada una se prueba contra `json_extract`, `->` y `->>` de SQLite sobre los mismos documentos.

**Rutas:** `$`, `.nombre`, `."cualquier nombre"`, `[2]`, `[#-1]` para el último elemento. Después de `->` y `->>`, un nombre o una posición sola es una ruta, como en SQLite.

## Índices sobre una ruta

`[TkJsonIndex]` y `CREATE INDEX … (JSON_VALUE(columna, 'ruta') [AS DOUBLE])` son el mismo índice, byte por byte, y tanto SQL como la API tipada lo mantienen al día.

- Un índice **TEXT** guarda textos (y el texto de arreglos y objetos); uno **DOUBLE** guarda números.
- El planificador lo usa sólo para la misma columna y la misma ruta.
- Un DOUBLE redondea, así que sus límites se hacen inclusivos y el `WHERE` decide en cada fila.
- `Unique = true` / `CREATE UNIQUE INDEX` lo hacen una [restricción](Restricciones).

## Reglas

- Un documento **nunca es clave** y **nunca se indexa entero** (`TK0024`): se indexa un valor en una ruta.
- Dos documentos enteros son iguales cuando dicen lo mismo, en cualquier forma. Se ordenan por su texto canónico: un orden fijo, no uno con sentido.
- Con [EF Core](Entity-Framework-Core-es): una propiedad `TkJson` o `JsonElement` va a `jsonb`; una `string` a `json` o `jsonb` con `HasColumnType`; `EF.Functions.JsonValue` y `JsonExists`.

> [!NOTE]
> La versión de formato de archivo no cambió al agregar estos tipos: un build de TekiumDB anterior al soporte de JSON da por dañada una tabla con una columna JSON.
