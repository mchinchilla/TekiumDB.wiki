[English](LINQ) · **Español**

# LINQ

Paquete: `Tekium.Embedded.Linq`.

Se lee el árbol de expresión del predicado y se convierte en el mismo `TkFilter` que se escribiría a mano con `T.Fields` (ver [Índices y consultas](Indices-y-consultas)). No se compila nada en tiempo de ejecución (`Expression.Compile` está prohibido en todo el código) y a los campos se llega por código generado, así que funciona bajo Native AOT.

```csharp
using Tekium.Embedded.Linq;

var recent = await orders
    .Where(o => o.Customer == customer && o.CreatedAt >= since && !o.Deleted)
    .Take(50)
    .ToListAsync();

await foreach (var order in orders.Where(o => o.Total > 1000m))
    Process(order);

var first = await orders.Where(o => o.Customer == customer).FirstOrDefaultAsync();
```

## Operadores

| Sobre `TkQuery<T>` | |
| --- | --- |
| `Where` | Se puede encadenar; las condiciones se unen con `And` |
| `Skip`, `Take` | Sobre las filas en el orden en que las lee el motor: no hay `OrderBy` |
| `Select(row => …)` | Una proyección que se aplica a cada fila que sale. Recibe un `Func`, no una expresión: no se traduce, sólo se ejecuta |
| `ToListAsync`, `FirstOrDefaultAsync`, `AnyAsync`, `CountAsync` | Corren la consulta |
| `ExplainAsync` | El plan, como en la API tipada |
| `AsAsyncEnumerable` | Las filas como un `IAsyncEnumerable<T>`, para seguir en memoria |

## La regla: traducir o rechazar

La capa LINQ **nunca filtra en memoria sin avisar**. O el motor puede correr el predicado, o se recibe un error que dice qué parte no puede.

| | |
| --- | --- |
| Se puede | Comparar una propiedad guardada con un valor (`==`, `<`, `<=`, `>`, `>=`), unir con `&&`, preguntar por nulos (`x.P == null`, `x.P != null`), banderas `bool` (`o.Paid`, `!o.Paid`), enumeraciones. El valor puede ser cualquier cosa que no dependa de la fila (una variable local, un campo, una llamada a un método), y se calcula una vez |
| Rutas JSON | `TextAt("$.path")` y `NumberAt("$.path")` sobre una propiedad `TkJson`, sólo para una ruta declarada con `[TkJsonIndex]` (ver [Documentos JSON](Documentos-JSON)) |
| Se rechaza al construir la consulta | `||`, `!=` entre valores, métodos sobre una propiedad, comparar dos propiedades: `NotSupportedException`, diciendo qué parte y por qué |
| No compila | Ordenar, agrupar, unir |

`TkQuery<T>` no implementa a propósito ni `IQueryable<T>` ni `IAsyncEnumerable<T>`. Si lo hiciera, un operador no admitido caería sin avisar en LINQ to Objects. Así, el compilador rechaza lo que el motor no hace.

Para hacer el resto en memoria hay que pedirlo explícitamente:

```csharp
var sorted = orders.Where(o => o.Customer == id)
    .AsAsyncEnumerable()          // de aquí en adelante, LINQ asíncrono común sobre las filas
    .OrderBy(o => o.Total);
```

## Usar un índice

El filtro traducido pasa por el mismo planificador que uno escrito a mano: una igualdad sobre una propiedad indexada, o un rango sobre una fecha con zone map, usa ese índice. Cada fila devuelta se vuelve a comprobar contra el predicado completo.

[Mediciones y detalle](https://github.com/mchinchilla/TekiumDB/blob/main/docs/benchmarks/fase-11.md).
