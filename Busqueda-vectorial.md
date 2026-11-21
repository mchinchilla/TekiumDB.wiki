[English](Vector-Search) · **Español**

# Búsqueda vectorial

Paquete: `Tekium.Embedded.Vectors`. Un índice vectorial guarda vectores bajo una clave y encuentra los más cercanos a una consulta con un grafo **HNSW**. El grafo vive en el mismo archivo y cambia en la misma transacción que las filas.

```csharp
using Tekium.Embedded.Vectors;

var embeddings = db.VectorIndex<Guid>("doc_embeddings", new VectorIndexOptions { Dimensions = 384 });

await using (var tx = await db.BeginWriteAsync())
{
    await docs.InsertAsync(tx, doc);
    await embeddings.UpsertAsync(tx, doc.Id, vector);     // la fila y su vector, o ninguno de los dos
    await tx.CommitAsync();
}

var hits = await embeddings.SearchAsync(queryVector, topK: 10, efSearch: 64);
foreach (var hit in hits)                                   // del más cercano al más lejano
    Show(await docs.GetAsync(hit.Key), hit.Distance);
```

El índice no está atado a una tabla: quien escribe la fila escribe también su vector, en la misma transacción.

## Opciones

| Qué | Cómo |
| --- | --- |
| Claves | `Guid`, `int`, `long` o `string`: normalmente la clave de la fila a la que pertenece el vector |
| `Dimensions` | Obligatoria. El número de componentes de cada vector |
| `Metric` | `VectorMetric.Cosine` (por defecto; normaliza al guardar), `Euclidean`, `InnerProduct` |
| `M` | Vecinos que guarda un vector en las capas superiores (16 por defecto); el doble en la más baja |
| `EfConstruction` | Candidatos que se sopesan al enlazar un vector en el grafo (200 por defecto): más alto da un grafo mejor, que se construye más despacio. La única opción que puede cambiar cuando el índice ya tiene vectores |
| `Quantize` | Guarda cada componente del grafo en un byte en vez de cuatro; los vectores originales se guardan aparte y los candidatos finales se reordenan con ellos, así que la distancia devuelta es exacta |
| `QuantizationMin`, `QuantizationMax` | El rango que distingue un grafo cuantizado (de −1 a 1 por defecto); los valores de fuera cuentan como el límite |
| `efSearch` (por consulta) | Cuántos candidatos considera cada búsqueda: más alto encuentra más de los verdaderos vecinos y tarda más |

Todo salvo `EfConstruction` queda fijo cuando el índice ya tiene vectores. Otros métodos: `RemoveAsync`, `DropAsync`, `CountAsync`, y sobrecargas de `SearchAsync` que reciben una transacción (para buscar en un snapshot, o en los vectores propios de una transacción de escritura).

## Comportamiento

| | |
| --- | --- |
| Transacciones | Lo que una transacción escribe lo encuentra ella misma antes de confirmar, y nadie más hasta después. Un lector sigue viendo el grafo de su snapshot |
| Borrar | `RemoveAsync` deja de devolver el vector, pero su nodo sigue en el grafo (marcado, todavía se atraviesa) hasta `DropAsync`, que elimina el índice entero y libera sus páginas |
| Cifrado | El grafo son páginas como las demás: cifradas si la base lo está |
| Caídas | El grafo son cuatro B+Trees del mismo archivo, así que hereda el commit atómico: tras una caída queda como lo dejó el último commit |
| SQL | No disponible desde SQL |
| Reparación | `tkdb repair` deja fuera un índice vectorial con cualquier daño; se reconstruye a partir de las filas |

## Recall y latencia

Sobre un millón de vectores de 128 dimensiones agrupados como los embeddings, con los parámetros por defecto ([mediciones](https://github.com/mchinchilla/TekiumDB/blob/main/docs/benchmarks/fase-9.md)):

| `efSearch` | Recall@10 contra fuerza bruta | Latencia media |
| ---: | ---: | ---: |
| 16 | 0,79 | 0,39 ms |
| 64 (por defecto) | 0,98 | 0,75 ms |
| 256 | 0,999 | 1,19 ms |

El recall depende de los datos: con vectores sin ninguna estructura es mucho más bajo, y hay que subir `efSearch` y `M`. Construir el índice va a unos mil vectores por segundo.

## Ajuste

1. Empezar con los valores por defecto y medir el recall contra fuerza bruta sobre una muestra de los datos propios.
2. Si el recall no alcanza, subir primero `efSearch`: no cuesta nada cambiarlo y se aplica por consulta.
3. Si no basta, crear el índice otra vez con un `M` más alto (un grafo más grande y más lento de construir).
4. Si el límite es la memoria, `Quantize = true`.

Las distancias usan `System.Numerics.Tensors.TensorPrimitives` (SIMD), la única dependencia en tiempo de ejecución de este paquete.
