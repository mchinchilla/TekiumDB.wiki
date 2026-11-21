[English](Bulk-Load) · **Español**

# Carga masiva

Para importar una tabla o restaurar datos. `BulkInsertAsync` construye la tabla y sus índices **de abajo hacia arriba**, escribiendo cada página una sola vez, y nunca tiene todas las filas en memoria.

```csharp
await using var tx = await db.BeginWriteAsync();
long loaded = await orders.BulkInsertAsync(tx, ReadOrdersFromCsv(path));   // IEnumerable<T> o IAsyncEnumerable<T>
await tx.CommitAsync();
```

| Qué | Cómo |
| --- | --- |
| Orden de las filas | Cualquiera. Las filas que llegan en orden de clave van directo al árbol, que es lo más rápido; las demás se ordenan antes, en páginas temporales del propio archivo (cifradas si la base lo está) |
| Memoria | Acotada; no crece con el número de filas. Las páginas terminadas se escriben al archivo durante la carga y pasan a ser parte de la base al confirmar |
| Índices | Se construyen ordenando sus entradas, y después se mezclan con lo que el índice ya tenía |
| Restricciones | `CHECK`, `UNIQUE` y `FOREIGN KEY` se comprueban para cada fila |
| Tabla con filas | Se reescribe entera, mezclada con las nuevas: pensado para cargar, no para agregar unas pocas filas a una tabla grande |
| Si algo falla | Una clave repetida, una restricción violada o cualquier error deja la transacción sin poder confirmarse: entran todas las filas o ninguna |
| Lo que no admite | Una tabla con `FOREIGN KEY` a sí misma |

Si la carga se corta (por una caída del proceso o un corte de energía), las páginas escritas hasta ese momento nunca fueron alcanzables desde un estado confirmado: la base abre como estaba antes de la carga, y ese espacio vuelve a usarse.

## Qué tan rápido

Cargar 10 millones de filas en orden de clave: **1,85 s** con 100 MiB de memoria, contra 14,0 s en SQLite y mucho más insertándolas una por una ([mediciones](https://github.com/mchinchilla/TekiumDB/blob/main/docs/benchmarks/fase-6.8.md)). Las hojas quedan llenas vengan como vengan las claves, así que también es la mejor forma de llenar una tabla con claves al azar (UUID v4).

## Cuándo usarla

| Situación | Qué usar |
| --- | --- |
| Importar un conjunto de datos en una tabla vacía | `BulkInsertAsync` |
| Restaurar desde una exportación | `BulkInsertAsync` |
| Agregar unos miles de filas a una tabla de millones | `InsertAsync` en una transacción |
| Un flujo constante de escrituras | `InsertAsync`; si se puede, agrupar varias en una transacción |
| Copiar una base entera | [`BackupAsync`](Operacion#backup-en-caliente) o [`tkdb compact`](CLI-tkdb) |
