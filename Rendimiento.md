[English](Performance) · **Español**

# Rendimiento

Medido con BenchmarkDotNet en una sola máquina (Apple M2 Max, macOS, arm64, SSD interno), contra `Microsoft.Data.Sqlite` con comandos preparados. Son órdenes de magnitud de una máquina, no promesas; cada enlace lleva a las condiciones exactas y a sus advertencias.

## Lecturas

| Carga | SQLite | TekiumDB | |
| --- | ---: | ---: | --- |
| Leer una fila por su clave y construir el objeto (100 000 filas) | 2 016 ns, 670 B | 336 ns, 326 B | 6× más rápido ([detalle](https://github.com/mchinchilla/TekiumDB/blob/main/docs/benchmarks/fase-5.md)) |
| Lectura puntual cruda (un millón de filas) | 2 177 ns | 397 ns | 5,5× más rápido ([detalle](https://github.com/mchinchilla/TekiumDB/blob/main/docs/benchmarks/fase-2.md)) |
| Por índice secundario: las ~100 facturas de un cliente | 124 µs | 69 µs | 1,8× más rápido ([detalle](https://github.com/mchinchilla/TekiumDB/blob/main/docs/benchmarks/fase-6.md)) |
| Por índice secundario: las ~270 facturas de un día | 309 µs | 149 µs | 2,1× más rápido |
| Rango de fechas sobre 10 millones de filas: una hora (3 601 filas) | 2,91 ms | 0,75 ms | 3,9× más rápido, con zone map ([detalle](https://github.com/mchinchilla/TekiumDB/blob/main/docs/benchmarks/fase-7.md)) |
| Rango de fechas: un día (86 401 filas) | 69,4 ms | 10,7 ms | 6,5× más rápido |
| Rango de fechas: treinta días (2,6 millones de filas) | 2 102 ms | 310 ms | 6,8× más rápido |

## Escrituras

| Carga | SQLite | TekiumDB | |
| --- | ---: | ---: | --- |
| 100 000 filas en una transacción | 122 ms | 29,5 ms | 4,1× más rápido ([detalle](https://github.com/mchinchilla/TekiumDB/blob/main/docs/benchmarks/fase-2.md)) |
| 100 000 filas en 100 transacciones durables | 749 ms | 957 ms | **1,28× más lento**: cada commit copia el camino hasta la raíz |
| 10 000 filas con tres índices, un commit | 31,6 ms | 22,9 ms | 1,4× más rápido ([detalle](https://github.com/mchinchilla/TekiumDB/blob/main/docs/benchmarks/fase-6.md)) |
| Cargar 10 millones de filas en orden | 14,0 s | 1,85 s (carga masiva) | 7,6× más rápido, con 100 MiB de memoria ([detalle](https://github.com/mchinchilla/TekiumDB/blob/main/docs/benchmarks/fase-6.8.md)) |

## Espacio

| | TekiumDB | SQLite |
| --- | ---: | ---: |
| 100 000 filas tras 100 000 actualizaciones al azar, sobre el tamaño de los datos | 1,16× | 1,22× |

Copy-on-write tiene un costo conocido: una transacción de lectura que se deja abierta impide reutilizar páginas y el archivo crece mientras viva (84× en esa misma carga con un lector retenido todo el tiempo). El contador `tekium.snapshots.oldest_age` existe para vigilarlo ([detalle](https://github.com/mchinchilla/TekiumDB/blob/main/docs/benchmarks/fase-4.md)).

## Otras mediciones

| Qué | Resultado |
| --- | --- |
| Búsqueda vectorial, un millón de vectores de 128 dimensiones | Recall@10 de 0,98 en 0,75 ms por consulta ([detalle](https://github.com/mchinchilla/TekiumDB/blob/main/docs/benchmarks/fase-9.md)) |
| Ocupación de las hojas con claves UUID v7 | 96–99 % ([detalle](https://github.com/mchinchilla/TekiumDB/blob/main/docs/benchmarks/fase-8.md)) |
| Backup en caliente de un millón de filas | 0,35 s; la mediana del commit del escritor no cambia ([detalle](https://github.com/mchinchilla/TekiumDB/blob/main/docs/benchmarks/fase-10.2.md)) |
| Contadores de diagnóstico apagados | Sin costo medible en la lectura puntual ([detalle](https://github.com/mchinchilla/TekiumDB/blob/main/docs/benchmarks/fase-10.4.md)) |
| Función de C# llamada desde SQL | Unos 30 ns por fila, lo mismo que la expresión escrita en SQL ([detalle](https://github.com/mchinchilla/TekiumDB/blob/main/docs/benchmarks/fase-13.md)) |
| Procedimiento almacenado: una vuelta de un bucle vacío | Unos 100 ns; archivar 10 000 filas tarda entre 2 y 9 % más que las mismas sentencias desde C# ([detalle](https://github.com/mchinchilla/TekiumDB/blob/main/docs/benchmarks/fase-14.md)) |
| Reescribir una tabla de un millón de filas (`ALTER COLUMN`) | Aproximadamente de 1 a 1,7 s, con dos índices ([detalle](https://github.com/mchinchilla/TekiumDB/blob/main/docs/benchmarks/fase-18.md)) |
| Leer un `jsonb` por ruta | Unos 50–110 ns, contra 0,3–3 µs del texto `json` ([detalle](https://github.com/mchinchilla/TekiumDB/blob/main/docs/benchmarks/fase-19.md)) |
| Compresión por página | Reduce 3,3× los bytes escritos, pero no el tamaño del archivo: apagada por defecto ([detalle](https://github.com/mchinchilla/TekiumDB/blob/main/docs/benchmarks/fase-5.5.md)) |
| Tomar un snapshot y fijar una página en caché | 15,9 ns, sin asignaciones |

Todas las mediciones: [`docs/benchmarks/`](https://github.com/mchinchilla/TekiumDB/tree/main/docs/benchmarks).

## Cómo sacarle el máximo

- **Agrupar las escrituras.** Cada commit durable vacía al disco dos veces y copia el camino hasta la raíz; muchas transacciones diminutas son donde gana SQLite con WAL. Conviene juntar las filas en una transacción cuando se pueda.
- **Usar UUID v7 o claves crecientes.** `Guid.CreateVersion7()` deja las hojas llenas en un 96–99 %; UUID v4 las deja llenas en un ~69 % e inserta seis veces más lento.
- **Usar `BulkInsertAsync` para importar.** Escribe cada página una sola vez.
- **Usar un zone map para series de tiempo**, y un índice para búsquedas exactas.
- **Cerrar pronto las transacciones de lectura**, o el archivo crece.
- **Dimensionar la caché** con `CacheSizeMb`, vigilando `tekium.cache.misses`.

## Reproducir

```bash
dotnet run -c Release --project tests/Tekium.Embedded.Benchmarks -- --filter '*'
```

Cada carga tiene su propio modo: `space`, `feed`, `vector 1000000 128`, `backup 1000000`, `uuid 1000000`, `range 10000000`, `routines 1000000`, `procedures 10000`, `rewrite 1000000`, `json 100000`, `bulk bulk 10000000`; por ejemplo `dotnet run -c Release --project tests/Tekium.Embedded.Benchmarks -- range 10000000`.
