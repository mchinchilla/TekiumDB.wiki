[English](Reference) · **Español**

# Referencia

- [`DbOptions`](#dboptions)
- [`TekiumDb`](#tekiumdb)
- [Cadena de conexión](#cadena-de-conexión)
- [Atributos](#atributos)
- [Tipos de columna](#tipos-de-columna)
- [Nombres de tipo en SQL](#nombres-de-tipo-en-sql)
- [Excepciones](#excepciones)
- [Diagnósticos del compilador](#diagnósticos-del-compilador)
- [Límites de tamaño](#límites-de-tamaño)

## `DbOptions`

| Propiedad | Por defecto | Significado |
| --- | --- | --- |
| `Path` | — | Ruta del archivo de la base. Se crea si no existe |
| `InMemory` | `false` | La base vive en memoria y desaparece al liberarla. Todo lo demás se comporta como con un archivo |
| `Password` | vacía | Vacía significa sin cifrado. Se usa para derivar la clave y no se guarda: con un `char[]` se puede borrar después |
| `PageSize` | `8192` | 4096, 8192, 16384 o 32768, para una base nueva. Un archivo existente conserva el suyo |
| `Compression` | `false` | Una base nueva comprime sus páginas con Zstandard. Reduce los bytes escritos, no el tamaño del archivo |
| `CompressionLevel` | `3` | Nivel de Zstandard: más alto es más chico y más lento |
| `CacheSizeMb` | `256` | Memoria que puede usar la caché de páginas, en MiB |
| `ChangeRetention` | `0` | Commits pasados que siguen siendo legibles, para el [change feed y el viaje en el tiempo](Change-feed-y-viaje-en-el-tiempo). Cero no conserva ninguno |
| `Diagnostics` | `false` | Publica [contadores](Operacion#métricas) por el meter `Tekium.Embedded` |
| `DiagnosticsName` | la ruta o `memory` | El valor de la etiqueta `tekium.db` en cada contador |
| `AllowStoredProcedures` | `false` | Permite crear y correr [procedimientos almacenados](Rutinas-y-procedimientos-almacenados#procedimientos-almacenados-pltk) |
| `ProcedureInstructionLimit` | `10_000_000` | Instrucciones que puede ejecutar una llamada, contando los procedimientos que llama |
| `ProcedureCallDepth` | `32` | Cuánto pueden llamarse unos procedimientos a otros (como máximo `MaxProcedureCallDepth`, 256) |

## `TekiumDb`

| Miembro | |
| --- | --- |
| `OpenAsync(options)` | Abre o crea una base |
| `Table<T>()` | La tabla de un tipo `[TkTable]`. No cuesta nada |
| `BeginWriteAsync()` | La transacción de escritura (espera al escritor anterior) |
| `BeginRead()` | Una transacción de lectura sobre el snapshot actual. Nunca espera |
| `AsOfAsync(transactionId)` | Una transacción de lectura sobre un commit pasado |
| `WatchAsync<T>(sinceTransaction)` | El change feed de una tabla |
| `BackupAsync(path, options?)` | Backup en caliente |
| `VerifyAsync()` | Comprueba cada página en uso, leyendo el disco |
| `ChangePasswordAsync(newPassword)` | Reescribe la cabecera con una contraseña nueva |
| `LastTransactionId` | El id del último commit |
| `IsEncrypted`, `IsCompressed` | Cómo se creó el archivo |
| `IsOpen`, `AcceptsWrites` | Estado, sin E/S |
| `MeterName` | `"Tekium.Embedded"` |
| `DisposeAsync()` | Cierra el archivo |

Métodos de extensión de otros paquetes: `VectorIndex<TKey>(name, options)` (Vectors), `UseRoutines(routines)` (Sql).

## Cadena de conexión

Para `TkConnection` y `UseTekium(…)`. Las claves no distinguen mayúsculas de minúsculas.

| Clave | Equivalente en `DbOptions` | Por defecto |
| --- | --- | --- |
| `Data Source` | `Path`, o `:memory:` para `InMemory` | obligatoria |
| `Password` | `Password` | vacía |
| `Cache Size` | `CacheSizeMb` | `256` |
| `Change Retention` | `ChangeRetention` | `0` |
| `Stored Procedures` | `AllowStoredProcedures` (`true`/`false`) | `false` |

Las demás opciones (tamaño de página, compresión, diagnósticos) sólo están disponibles abriendo un `TekiumDb` desde código y pasándolo a `new TkConnection(db)` o a `UseTekium(db)`.

## Atributos

| Atributo | Sobre | Propiedades |
| --- | --- | --- |
| `[TkTable("name")]` | clase | Nombre (por defecto, el de la clase; renombrar la clase después no lo cambia) |
| `[TkKey]` | propiedad | — |
| `[TkColumn("name")]` | propiedad | El nombre guardado |
| `[TkIgnore]` | propiedad | — |
| `[TkIndex]` | propiedad, o clase con nombres de columnas | `Name`, `Where`, `Unique` |
| `[TkZoneMap]` | propiedad de fecha | `BucketMinutes` (60) |
| `[TkCheck]` | propiedad `bool` calculada | `Name` |
| `[TkForeignKey(typeof(T))]` | propiedad | `Name` |
| `[TkJsonText]` | propiedad `TkJson` | — |
| `[TkJsonIndex("$.path")]` | propiedad `TkJson` | `Type` (`Text` o `F64`), `Name`, `Unique` |
| `[TkFunction("name")]` | método estático | `Deterministic`, `Vectorized` |
| `[TkProcedure("name")]` | método estático | — |

## Tipos de columna

Los valores de `TkColumnType` son formato de archivo y nunca cambian.

| Valor | Nombre | C# |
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
| 22 | `Json` | `TkJson` con `[TkJsonText]` |
| 23 | `Jsonb` | `TkJson` |

Los enums se guardan como su tipo entero subyacente.

## Nombres de tipo en SQL

| SQL | Tipo |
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

## Excepciones

| Excepción | Cuándo |
| --- | --- |
| `TkDuplicateKeyException` | Ya hay en la tabla una fila con la misma clave |
| `TkConstraintException` | Una escritura rompería un `CHECK`, un `UNIQUE` o una `FOREIGN KEY`. Tiene `Constraint`, `Table`, `Key`. La transacción se aborta |
| `TkIndexKeyTooLargeException` | Una entrada de índice de la fila pasaría de 1/16 de página |
| `TkRowTooLargeException` | Una fila es más grande de lo que el motor puede guardar (256 MiB) |
| `TkSchemaException` | El tipo de una fila no puede leer ni escribir la tabla tal como está guardada |
| `TkChangeFeedException` | El consumidor del change feed se atrasó más que `ChangeRetention`, o pidió cambios de antes de que se conservaran |
| `TkStateUnavailableException` | `AsOfAsync` pidió un estado más viejo que el horizonte |
| `TkSqlException` | (Sql, un `DbException`) No se pudo entender o correr una sentencia |
| `CryptographicException` | Contraseña equivocada o datos de clave dañados; contraseña dada para un archivo sin cifrar, o que falta para uno cifrado |
| `NotSupportedException` | Un método síncrono de ADO.NET / EF Core / `IDistributedCache`; un predicado de LINQ que el motor no puede correr; una operación de EF Core que el motor no tiene |

## Diagnósticos del compilador

Los informa el generador de código. Todos son errores.

| Id | Significado |
| --- | --- |
| `TK0001` | Un tipo de tabla debe ser `partial` |
| `TK0002` | Una tabla necesita una clave |
| `TK0003` | Una tabla tiene una sola clave |
| `TK0004` | Una propiedad tiene un tipo que no se puede guardar |
| `TK0005` | Una propiedad tiene un tipo que no puede ser clave |
| `TK0006` | Un tipo de tabla necesita un constructor sin parámetros |
| `TK0007` | Este tipo de tipo no puede ser una tabla |
| `TK0008` | Dos propiedades se guardan con el mismo nombre |
| `TK0009` | Una tabla necesita columnas |
| `TK0010` | Un índice nombra una propiedad que no se puede indexar |
| `TK0011` | Dos índices tienen el mismo nombre |
| `TK0012` | No se puede entender la condición de un índice parcial |
| `TK0013` | Un índice declarado sobre la clase debe nombrar sus propiedades |
| `TK0014` | Un tipo de tabla no puede tener un miembro llamado `Fields` |
| `TK0015` | Una restricción `CHECK` debe ser una propiedad `bool` con cuerpo |
| `TK0016` | Una `FOREIGN KEY` debe ser una columna del tipo de la clave a la que se refiere |
| `TK0017` | Dos restricciones tienen el mismo nombre |
| `TK0018` | Un zone map debe ir sobre una columna de fecha |
| `TK0019` | Una rutina de SQL debe ser un método estático que el código generado pueda llamar |
| `TK0020` | Una función de SQL usa un tipo para el que SQL no tiene valor |
| `TK0021` | Una función vectorizada recibe spans y devuelve un span |
| `TK0022` | Un procedimiento recibe primero un `TkContext` y devuelve una tarea |
| `TK0023` | Dos rutinas de SQL tienen el mismo nombre |
| `TK0024` | Un documento JSON no se indexa entero |
| `TK0025` | `[TkJsonText]` va sobre una propiedad `TkJson` |
| `TK0026` | `[TkJsonIndex]` indexa un valor TEXT o DOUBLE en una ruta de una propiedad `TkJson` |

## Límites de tamaño

| Qué | Límite |
| --- | --- |
| Fila | 256 MiB |
| Valor guardado dentro de una hoja | 1/4 de página; los valores más grandes van a páginas de overflow sin que se note |
| Entrada de índice (valores indexados + clave) | 1/16 de página (512 bytes con páginas de 8 KiB) |
| Versiones de esquema por tabla | 255 |
| Filas por llamada a una función vectorizada | 1 024 |
| Profundidad de llamadas entre procedimientos almacenados | 256 |
| Procesos por archivo | 1 |
| Escritores concurrentes | 1 |
