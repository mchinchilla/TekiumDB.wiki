[English](Indexes-and-Queries) · **Español**

# Índices y consultas

## Filtros

El generador declara un campo por columna en `T.Fields`. Las condiciones se unen con `And`:

```csharp
var recent = Order.Fields.Customer.EqualTo("ana")
    .And(Order.Fields.CreatedAt.Between(from, to));

await foreach (var order in orders.QueryAsync(recent))
    Process(order);
```

| Condición | Significado |
| --- | --- |
| `EqualTo(v)` | `= v` |
| `LessThan(v)`, `AtMost(v)` | `<`, `<=` |
| `GreaterThan(v)`, `AtLeast(v)` | `>`, `>=` |
| `Between(a, b)` | `a <= x <= b` |
| `IsNull()`, `IsNotNull()` | Si la columna tiene valor |
| `CreatedBetween`, `CreatedSince`, `CreatedBefore` | En columnas `Guid`: por el momento de creación que lleva un UUID v7 ([abajo](#claves-uuid-v7)) |

Se puede filtrar por cualquier columna. Si ningún índice sirve, se recorre la tabla. Sea cual sea el plan elegido, **cada fila que sale se vuelve a comprobar contra el filtro entero**: el plan sólo acota lo que se lee.

Para usar lambdas de C# en vez de `Fields`, ver [LINQ](LINQ-es); el resultado es el mismo filtro.

## Índices secundarios

```csharp
[TkTable("orders")]
[TkIndex(nameof(Customer), nameof(CreatedAt))]                       // de varias columnas
[TkIndex(nameof(CreatedAt), Name = "open", Where = nameof(IsOpen))]  // parcial: sólo las filas abiertas
public sealed partial class Order
{
    [TkKey] public Guid Id { get; set; }

    [TkIndex] public string Customer { get; set; } = "";             // de una columna

    public DateTimeOffset CreatedAt { get; set; }
    public decimal Total { get; set; }
    public bool Deleted { get; set; }

    [TkIndex] public int Month => (CreatedAt.Year * 12) + CreatedAt.Month;   // sobre una expresión

    public bool IsOpen => !Deleted && Total > 0;                     // la condición del índice parcial
}
```

Un índice se mantiene en cada escritura, **en la misma transacción que la fila**. Su nombre por defecto une los nombres de las columnas con `_` (`Customer_CreatedAt`); `Name` lo reemplaza.

| Clase | Cómo | Reglas |
| --- | --- | --- |
| Una columna | `[TkIndex]` sobre la propiedad | |
| Varias columnas | `[TkIndex(nameof(A), nameof(B))]` sobre la clase | Ordena como la tupla `(A, B)`; una consulta puede usar un prefijo |
| Expresión | `[TkIndex]` sobre una propiedad calculada (sin `set`) | Debe ser determinista y depender sólo de las columnas de su fila. Si su código cambia, el índice se reconstruye solo |
| Parcial | `Where = nameof(SomeBoolProperty)` | El cuerpo de la propiedad compara columnas con constantes unidas por `&&`. El índice sólo se usa cuando se puede probar que la consulta implica esa condición; si no, se ignora |
| Único | `Unique = true` | Una [restricción](Restricciones); las filas sin valor en alguna de sus columnas quedan exentas |

**Cambiar los índices no requiere migración.** Declarar uno nuevo, cambiarlo o quitarlo tiene efecto en la primera escritura con el tipo nuevo (o en [`EnsureAsync`](Tablas-y-transacciones#preparar-una-tabla-ensureasync)): el índice se construye, se reconstruye o se elimina. Un índice cuya definición guardada no coincide con la declarada no se lee nunca; hasta que se reconstruye, las consultas recorren la tabla.

**Límite.** Los valores indexados de una fila más su clave no pueden pasar de 1/16 de página (512 bytes con páginas de 8 KiB). Una fila que lo exceda se rechaza con `TkIndexKeyTooLargeException`, antes de escribir nada.

## Planes y `EXPLAIN`

```csharp
TkPlan plan = await orders.ExplainAsync(recent);   // TkPlan(IndexScan, "Customer_CreatedAt")
```

| `TkAccess` | Lo que hace el motor |
| --- | --- |
| `KeyLookup` | Lee la única fila con la clave pedida |
| `KeyRange` | Lee las filas cuya clave está en un rango |
| `UniqueLookup` | Lee la única entrada de un índice único: a lo sumo una fila |
| `IndexScan` | Lee un rango de un índice secundario, y desde él las filas |
| `ZoneScan` | Lee los tramos de la tabla que señala un zone map |
| `TableScan` | Lee todas las filas y se queda con las que cumplen |
| `Nothing` | Las condiciones se contradicen: no lee nada |

El planificador elige por reglas, no adivinando costos. Un índice parcial sólo entra si cada una de sus condiciones cubre el rango que la consulta impone al mismo campo.

## Fechas y series de tiempo: zone maps

Un índice sobre una fecha ordena por instante y, si las fechas sólo crecen, sus hojas quedan llenas. Para tablas grandes escritas más o menos en orden de tiempo hay además un **zone map**: por cada ventana de tiempo, la tabla recuerda la clave más baja y la más alta de las filas cuya fecha cae en ella, y una consulta por rango de fechas lee sólo ese tramo.

```csharp
[TkTable("readings")]
public sealed partial class Reading
{
    [TkKey] public Guid Id { get; set; }                       // UUID v7: crece con el tiempo

    [TkZoneMap] public DateTimeOffset At { get; set; }         // ventanas de una hora

    public double Value { get; set; }
}

var lastDay = Reading.Fields.At.Between(now.AddDays(-1), now);
await foreach (var reading in readings.QueryAsync(lastDay))    // ZoneScan, "zone_At"
    Process(reading);
```

| | Zone map | Índice secundario |
| --- | --- | --- |
| Lo que guarda | Una entrada por ventana de tiempo | Una entrada por fila |
| Costo al escribir | Casi nada: se anota en memoria y se escribe al confirmar | Un árbol más que mantener en cada escritura |
| Rango de fechas | Lee de corrido el tramo de la tabla | Va a la tabla una vez por fila encontrada |
| Cuándo sirve | Filas escritas más o menos en orden de fecha bajo claves que crecen | Siempre |
| Precisión | Ventanas enteras: lee algunas filas de más y las descarta | Exacta |

- `BucketMinutes` (60 por defecto) fija el tamaño de la ventana.
- Las ventanas sólo se ensanchan: borrar filas no las achica. Una consulta puede leer de más, nunca de menos.
- Se pueden declarar los dos sobre la misma columna: el planificador usa el zone map para rangos de varias ventanas y el índice para una fecha exacta o un rango corto.
- Un zone map tiene que estar sobre una columna de fecha (`TK0018`).

[Mediciones](https://github.com/mchinchilla/TekiumDB/blob/main/docs/benchmarks/fase-7.md): un rango de un día sobre 10 millones de filas tarda 10,7 ms contra 69,4 ms en SQLite.

## Claves UUID v7

Un UUID v7 empieza por el milisegundo en que se creó. Con `Guid.CreateVersion7()` como clave, las filas se guardan en orden de creación y "todo lo creado entre X e Y" es un rango de la clave: no hace falta una columna de fecha ni un índice:

```csharp
var lastHour = Order.Fields.Id.CreatedBetween(now.AddHours(-1), now);   // KeyRange
await foreach (var order in orders.QueryAsync(lastHour))
    Process(order);

Order.Fields.Id.CreatedSince(monday);      // desde un momento
Order.Fields.Id.CreatedBefore(monday);     // antes de un momento
```

Los momentos se cortan al milisegundo, igual que el UUID. Las mismas condiciones sirven sobre cualquier columna `Guid` (por su índice, si lo tiene); en una columna que no guarde UUID v7 comparan los mismos bytes, que no dicen nada de la fecha.

El árbol trata de forma especial su borde derecho, para que las claves que crecen dejen las hojas llenas:

| Cómo llegan las claves | Ocupación de las hojas |
| --- | ---: |
| UUID v7, hasta unas decenas por milisegundo (lo normal: uno por operación) | 96–99 % |
| UUID v7 creados en un bucle cerrado, cientos por milisegundo | 68 %, como al azar: dentro de un milisegundo no tienen orden |
| UUID v4 | 69 %, y seis veces más lento de insertar |

Para cargar muchas filas de una vez, la [carga masiva](Carga-masiva) ordena las claves y deja las hojas llenas vengan como vengan. [Mediciones](https://github.com/mchinchilla/TekiumDB/blob/main/docs/benchmarks/fase-8.md).

> [!TIP]
> Si se quiere orden por tiempo, nunca se generan los UUID a mano ni con `Guid.NewGuid()`. `Guid.CreateVersion7()` viene en .NET.
