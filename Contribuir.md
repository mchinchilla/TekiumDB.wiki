[English](Contributing) · **Español**

# Contribuir

TekiumDB es un motor de base de datos: un error puede perder datos sin avisar. Las reglas de abajo existen por eso. La versión de referencia, con todo el detalle, es [`CLAUDE.md`](https://github.com/mchinchilla/TekiumDB/blob/main/CLAUDE.md) en el repositorio; esta página la resume.

## Compilar y probar

Requisitos: el SDK de .NET 11; para Native AOT, la cadena de herramientas nativa de la plataforma.

```bash
dotnet build -c Release                                   # los warnings son errores
dotnet test -c Release                                    # todas las pruebas
dotnet test --filter-class "*BTreePropertyTests"          # una clase
dotnet test --filter-method "*Some_test_name*"            # una prueba

# Prueba de humo de Native AOT
dotnet publish tests/TekiumDB.AotSmoke -c Release -o artifacts/aot
./artifacts/aot/TekiumDB.AotSmoke

# Build, pruebas y AOT en Linux, dentro de un contenedor (requiere Docker)
scripts/test-linux.sh

# Pruebas largas, no corren por defecto
dotnet test -c Release --filter-method "*One_million*" --explicit only            # 4 GiB
dotnet test -c Release --filter-method "*for_several_minutes*" --explicit only    # concurrencia larga
```

Las pruebas usan **xUnit v3 sobre Microsoft.Testing.Platform**, no VSTest: los filtros son `--filter-class`, `--filter-method`, etc., no `--filter`.

Cada push a `main` corre [`publish.yml`](https://github.com/mchinchilla/TekiumDB/blob/main/.github/workflows/publish.yml): build, pruebas y prueba de humo de AOT en Linux, y si pasan, todos los paquetes van a nuget.org como `0.1.<número de ejecución>`. Una versión publicada no se puede borrar, sólo ocultar. [`ci.yml`](https://github.com/mchinchilla/TekiumDB/blob/main/.github/workflows/ci.yml) corre Windows, macOS y Linux en los pull requests. Antes de cerrar una fase, los cambios también se verifican en local: `dotnet test -c Release` y la prueba de humo de AOT, y `scripts/test-linux.sh` para Linux.

## Organización del repositorio

```
src/
  TekiumDB.Core/          Motor y API pública
  TekiumDB.Generators/    Generador de código: tablas, índices, restricciones y rutinas
  TekiumDB.Sql/           SQL, proveedor ADO.NET, rutinas de C# y procedimientos almacenados
  TekiumDB.Linq/          Consultas con predicados de C#
  TekiumDB.Vectors/       Búsqueda vectorial HNSW
  TekiumDB.EntityFrameworkCore/ Proveedor de Entity Framework Core
  TekiumDB.Caching/       IDistributedCache
  TekiumDB.DataProtection/ Almacén de claves de Data Protection
  TekiumDB.HealthChecks/  Health check
  TekiumDB.Cli/           tkdb
tests/
  TekiumDB.Core.Tests/    Pruebas unitarias, de propiedades, de caídas y de integración
  TekiumDB.Vectors.Tests/
  TekiumDB.CrashChild/    Proceso hijo que se mata en cada punto del commit
  TekiumDB.AotSmoke/      Programa publicado con Native AOT
  TekiumDB.Benchmarks/    BenchmarkDotNet y modos de carga
docs/benchmarks/                 Mediciones, con sus condiciones
```

## Cómo se trabaja

- **Fases, una a la vez.** El proyecto se construye en fases estrictamente secuenciales (abajo). No se andamia antes nada de una fase futura. Una fase termina cuando se cumple su criterio de salida y todas las pruebas están en verde.
- **Las decisiones fijadas no se renegocian**: el B+Tree copy-on-write con MVCC, un solo proceso, AES-256-GCM por página con Argon2id, el núcleo tipado con SQL como paquete aparte, compatible con AOT. Se rechazan los triggers, las vistas materializadas, el acceso desde varios procesos y la compatibilidad con formatos de otras bases de datos. Si un cambio parece exigir revisar alguna, primero se abre un issue.
- **Primero la prueba.** Se escribe la prueba, se la ve fallar, se escribe el mínimo código que la pasa y después se refactoriza. No entra código de producción sin una prueba que lo haya pedido. Para el B+Tree y MVCC, la prueba es una **prueba de propiedades contra un modelo** (un `SortedDictionary`), no de ejemplos.
- **No se optimiza sin benchmark.** Toda optimización viene con los números de BenchmarkDotNet antes y después (`MemoryDiagnoser` activo, y SQLite como punto de comparación cuando aplique). Sin medición, se revierte. Varias mejoras "obvias" se midieron y se rechazaron; sus informes están en `docs/benchmarks/`.

## Reglas del código

Muchas las impone el build (`BannedSymbols.txt`, `src/BannedSymbols.Engine.txt`, `.editorconfig`, warnings como errores). No se silencian con `#pragma` ni `NoWarn`.

**Asincronía**

- Toda la E/S es asíncrona de punta a punta; no hay métodos síncronos salvo `Dispose`.
- `ValueTask` para lo que normalmente acierta en la caché; `Task` sólo en superficie pública que se espere más de una vez.
- `ConfigureAwait(false)` en todo `src/`.
- Nunca `lock`/`Monitor` en código asíncrono (se usa `SemaphoreSlim`); nunca `.Result`, `.Wait()` ni `GetAwaiter().GetResult()`, ni siquiera en las pruebas.
- E/S con `RandomAccess` sobre un `SafeFileHandle`, no `FileStream`.
- Un camino rápido síncrono cuando la página está en caché.
- Toda operación acepta un `CancellationToken`; los recorridos son `IAsyncEnumerable<T>` con `[EnumeratorCancellation]`; las transacciones son `IAsyncDisposable`.

**Asignaciones**

- Cero asignaciones en el camino de lectura caliente. `ArrayPool<byte>.Shared` para los buffers temporales, devueltos en `finally`.
- Las páginas en caché son `Memory<byte>` sobre buffers alquilados.
- Las claves se comparan como `ReadOnlySpan<byte>` con `SequenceCompareTo`; nada de `string` dentro del motor.
- `stackalloc` para claves pequeñas con un umbral fijo y el pool como alternativa; nunca dentro de un bucle.
- Los conceptos del dominio (`PageSize`, `PageNumber`, `TransactionId`…) son objetos de valor `readonly struct` sin estado inválido representable (incluido `default`). Nada de clases-entidad por página ni por fila.

**Formato y tipos**

- Little-endian explícito con `BinaryPrimitives`; nunca `MemoryMarshal.Read<T>` sobre structs.
- `Guid.CreateVersion7()` y las sobrecargas `bigEndian: true` de `ToByteArray`/`TryWriteBytes`, siempre.
- Nada de `object`, `dynamic`, reflexión en tiempo de ejecución ni `Expression.Compile()` en el núcleo (`Expression.Compile` está prohibido en todo `src/`).
- Criptografía sólo del BCL, salvo Argon2id y BLAKE2b en `Security/`, validados contra vectores de referencia y que no se tocan sin ellos.
- La construcción del nonce (`página ‖ txid`) y la reserva de ids de transacción en `Pager.BeginWriteAsync` no se cambian sin revisión.

**Compilación**

- Compatible con Native AOT siempre (`IsAotCompatible` en `src/`, salvo el proveedor de EF Core). Cualquier warning de AOT o de trimming es un error.
- `unsafe` está permitido en el núcleo, justificado caso por caso en un comentario.
- Código, identificadores y XML docs en inglés. Cada archivo `.cs` lleva la cabecera de licencia (la exige `IDE0073`). Toda dependencia debe ser compatible con MIT.

## Qué pruebas protegen qué

Al tocar un área, sus pruebas tienen que pasar, y la mayoría de las áreas tiene una prueba pensada para romperla.

| Área | Debe pasar |
| --- | --- |
| Pager, dispositivos de almacenamiento | Las pruebas que heredan de `DeviceBackedTests` (corren sobre archivo **y** sobre memoria); un dispositivo nuevo hereda de `StorageDeviceContractTests`. Se usa `TestDevice` para inyectar fallos y dañar bytes, nunca un doble escrito aparte |
| B+Tree (`Indexing/`) | `BTreePropertyTests` (secuencias aleatorias con CsCheck, un millón de operaciones contra un `SortedDictionary`, la estructura comprobada con `BTreeVerifier`, sin páginas perdidas) y `BTreeUuidTests` (ocupación por encima del 90 %). Si CsCheck falla imprime su semilla: se reproduce con `CsCheck_Seed=<semilla>` |
| Valores en overflow | `BTreeOverflowTests`; todo camino que quite o reemplace una entrada libera su cadena |
| Commit, free-list, orden de escrituras y vaciados | `PowerLossTests` (corte de energía antes de cada E/S, con lo no vaciado perdido a pedazos) y `ProcessCrashTests` (un proceso hijo que se mata en cada punto) |
| Lectores concurrentes | `ConcurrencyTests` |
| Formato de fila, esquema | `RoundTripTests`, `RowFormatTests`, `SchemaEvolutionTests` |
| Codificación de claves | `TkKeyWriterTests` (orden de los 21 tipos contra `CompareTo`) |
| Escrituras en tablas, índices | `IndexTests` (cada consulta contra un modelo, contando las entradas) |
| Planificador | `KeyRangeTests` |
| Restricciones | `ConstraintTests` |
| Change feed | `BTreeDiffTests`, `ChangeFeedTests` |
| Viaje en el tiempo | `TimeTravelTests`, `ChangeFeedTests` |
| Volcado, carga masiva | `SpillTests`, `BTreeBuilderTests`, `RunSorterTests`, `BulkInsertTests` |
| Zone maps | `ZoneMapTests` |
| Índice vectorial | `HnswIndexTests`; los cambios en la calidad del grafo se miden con el benchmark `vector` antes y después |
| Herramientas | `InspectorTests` (daña cada página, una por una), `CopyTests`, `CliTests` |
| Backup / verificación | `BackupTests` / `VerifyTests` |
| Diagnóstico | `DiagnosticsTests`; los cambios en el camino de lectura se miden con `PointReadBenchmarks` |
| LINQ | `LinqTests` (cada predicado contra LINQ sobre objetos, más fragmentos que no deben compilar) |
| SQL | `SqlTests` (contra LINQ sobre objetos), `DapperTests`, `SqlTableTests`, `SqlSchemaTests` |
| Rutinas de C# | `RoutineTests`, `RoutineGeneratorTests`, prueba de humo de AOT |
| Procedimientos almacenados | `ProcedureTests` (daña cada byte de un programa guardado), prueba de humo de AOT |
| Adaptadores | `CacheTests`, `DataProtectionTests`, `HealthCheckTests`, prueba de humo de AOT |
| EF Core | `EfCoreTests`, `EfMigrationTests`, `EfSchemaChangeTests` (cada una contra SQLite) |
| JSON | `TkJsonTests`, `JsonIndexTests`, `JsonLinqTests`, `SqlJsonTests`, `EfJsonTests` |
| `EnsureAsync` | `EnsureTests` |
| Generador de código | `TableGeneratorTests`; un diagnóstico nuevo va también en `AnalyzerReleases.Unshipped.md` |

También se introducen defectos a mano en el motor (corridas de mutación) para comprobar que alguna prueba falle.

## Agregar un tipo de columna

Un tipo nuevo toca: `TkColumnType` (número nuevo, nunca renumerar), el lector y el escritor de filas, `TkKeyWriter` (`Write` y `WriteValue`, o el rechazo explícito si no tiene orden, como JSON), `TableParser.Map` en el generador, cada `switch` de `SqlValues`, el mapeo de tipos de EF Core y `Everything` (el tipo de prueba que los tiene todos). Hay que recordar que es un cambio de [formato de archivo](Formato-de-archivo#reglas-de-compatibilidad).

## Benchmarks

```bash
dotnet run -c Release --project tests/TekiumDB.Benchmarks -- --filter '*'     # BenchmarkDotNet
dotnet run -c Release --project tests/TekiumDB.Benchmarks -- range 10000000   # un modo de carga
```

Modos: `space`, `feed`, `vector`, `backup`, `uuid`, `range`, `routines`, `procedures`, `rewrite`, `json`, `bulk`. Al medir cargas que llenan y vacían la base, conviene alternar las variantes con una vuelta de calentamiento: la primera en correr sale el doble de lenta. Los resultados van en `docs/benchmarks/` con sus condiciones.

## Fases

| # | Fase |
| --- | --- |
| 0 | Esqueleto de la solución, analizadores, BenchmarkDotNet |
| 0.5 | Prueba de validación contra SQLite |
| 1 / 1.5 | E/S y pager; dispositivo en memoria |
| 2 | Cifrado de páginas y derivación de clave |
| 3 | B+Tree copy-on-write |
| 4 | MVCC, transacciones, commit atómico |
| 5 / 5.5 | Catálogo, filas tipadas, generador de código; compresión de páginas |
| 6 / 6.5 / 6.7 / 6.8 | Índices secundarios, sobre expresiones y parciales; restricciones; change feed; carga masiva |
| 7 / 8 | Zone maps; UUID v7 |
| 9 | Vectores HNSW |
| 10 / 10.2 / 10.4 / 10.6 | Herramientas; backup en caliente; verificación y métricas; viaje en el tiempo |
| 11 / 12 | LINQ; SQL y ADO.NET |
| 13 / 14 | Rutinas de C#; procedimientos almacenados PL/Tk |
| 15 | Adaptadores para ASP.NET Core |
| 16 / 17 / 18 | Proveedor de EF Core; claves foráneas y migraciones en SQL; migraciones que cambian columnas |
| 19 | `json` y `jsonb` |
| 20 | `Table<T>.EnsureAsync` |

Las fases 0 a 20 están terminadas. El criterio de salida de cada fase y sus mediciones están en [`TekiumDB-plan.md`](https://github.com/mchinchilla/TekiumDB/blob/main/TekiumDB-plan.md) y en [`docs/benchmarks/`](https://github.com/mchinchilla/TekiumDB/tree/main/docs/benchmarks).

## Licencia

[MIT](https://github.com/mchinchilla/TekiumDB/blob/main/LICENSE). Al contribuir se acepta que la contribución quede bajo esa licencia.
