[English](Architecture) · **Español**

# Arquitectura

## Paquetes y capas

Paquetes opcionales sobre un núcleo en capas. Las flechas son dependencias: el núcleo no referencia a ninguno de los paquetes de arriba, y no tiene dependencias NuGet en tiempo de ejecución.

```
Tekium.Embedded.Sql          Tekium.Embedded.Linq        Tekium.Embedded.Vectors
(SQL, ADO.NET, procedimientos) (predicados de C#)        (HNSW + cuantización)
         |                            |                            |
         v                            v                            v
+-------------------------------------------------------------------------+
| Tekium.Embedded.Core — sin dependencias nativas, compatible con AOT     |
|  API pública         TekiumDb, Table<T>, transacciones, IAsyncEnumerable|
|  Catálogo y tablas   esquemas, filas tipadas, planificador, restricciones|
|  Índices             B+Tree, secundarios, zone maps, carga masiva       |
|  MVCC                snapshots, commit atómico, historial de estados    |
|  Pager               caché de páginas, free-list, copy-on-write         |
|  Cifrado             AES-256-GCM por página, Argon2id                   |
|  E/S                 RandomAccess asíncrono, sin P/Invoke               |
+-------------------------------------------------------------------------+
```

`Tekium.Embedded.EntityFrameworkCore` se apoya en la API pública de ADO.NET de `Tekium.Embedded.Sql`; `Caching`, `DataProtection` y `HealthChecks`, en la API pública del núcleo. `Tekium.Embedded.Generators` (netstandard2.0) es el generador de código que carga el compilador.

Dentro del núcleo, cada capa es un namespace con su propio vocabulario y un contrato interno, y ninguna conoce a la de arriba: el pager no sabe que hay un B+Tree; el B+Tree no sabe que sus páginas están cifradas.

| Namespace | Contiene |
| --- | --- |
| `Tekium.Embedded.Storage` | Dispositivos (archivo, memoria), el pager, la caché de páginas, la free-list, la protección de páginas |
| `Tekium.Embedded.Security` | El protector de páginas AES-GCM, Argon2id, BLAKE2b, el sobre de la clave |
| `Tekium.Embedded.Transactions` | Transacciones de lectura MVCC |
| `Tekium.Embedded.Indexing` | B+Tree, constructor de árboles, ordenación externa, ventanas de los zone maps, rangos de claves |
| `Tekium.Embedded.Catalog` | Tablas, esquemas, definiciones de índices, restricciones, historial |
| `Tekium.Embedded` | La API pública |

## Decisiones clave

| Decisión | Consecuencia |
| --- | --- |
| Copy-on-write: una página confirmada nunca se modifica | Los lectores no bloquean; un snapshot, un backup o un estado pasado son sólo una raíz que se conserva |
| Commit = escribir páginas nuevas, vaciar, y cambiar un registro de raíz | No hay WAL que reproducir ni checkpoint; tras un corte la base abre en el último commit completo |
| Todo son B+Trees del mismo archivo | Índices, catálogo, zone maps y el grafo vectorial heredan transacciones, cifrado y commit atómico |
| El nonce de cada página cifrada es `página ‖ transacción` | Una página nunca se cifra dos veces con el mismo nonce |
| Generador de código en vez de reflexión | Funciona bajo Native AOT; los errores de modelo son errores de compilación (`TK0001`…) |
| Un proceso, un escritor | Sin bloqueos entre procesos; MVCC y el cifrado siguen siendo simples |
| Asíncrono de punta a punta | `RandomAccess.ReadAsync`/`WriteAsync` sobre un `SafeFileHandle`; sync-over-async en ningún lado |

## El camino de escritura

1. `BeginWriteAsync` toma el único lugar de escritor (un `SemaphoreSlim` asíncrono, nunca un `lock`) y reserva un id de transacción. Los ids se reservan de forma durable en la cabecera para que ninguno se emita dos veces, ni siquiera tras una caída: el nonce del cifrado depende de eso.
2. Cada página que la transacción cambia se **copia** a una página nueva, tomada de la free-list o del final del archivo. Cambiar una hoja significa escribir una hoja nueva, un padre nuevo, y así hasta la raíz.
3. En el commit, todas las páginas nuevas se escriben y se vacían al disco.
4. Se escribe el registro de raíz **alternado** (hay dos, en páginas meta distintas) con la raíz nueva, el número de páginas, el id de transacción y la cabeza de la free-list, y se vacía otra vez. Ese segundo vaciado es el punto de durabilidad.
5. Las páginas del estado viejo van a la free-list, y sólo se reutilizan cuando ningún lector, estado pasado retenido ni horizonte del change feed las necesita.

Si el proceso muere en cualquier punto antes de que termine el paso 4, el otro registro de raíz está intacto y la base abre en el estado anterior. Si lo que falla es escribir el registro de raíz *mismo*, el resultado del commit es incierto: el pager rechaza más escrituras hasta que se reabra la base, y a partir de ese punto el commit ya no observa la cancelación.

Una transacción grande (carga masiva) puede **volcar** páginas terminadas al archivo antes del commit, en puntos seguros. Nada las alcanza hasta que cambia la raíz, así que un rollback o una caída las deja como espacio sin usar.

## Lectores y snapshots

Un lector fija la raíz actual al empezar y lee ese árbol, que es inmutable por construcción. Se lleva la cuenta de los lectores para que la free-list nunca entregue una página que algún snapshot vivo todavía pueda alcanzar. Por eso una transacción de lectura olvidada es una fuga de espacio.

Además:

- **Piso de retención.** Con `ChangeRetention`, cada commit anota en su catálogo dónde estaba el estado anterior (`HistoryStore`), y el pager no reutiliza las páginas de los estados desde el piso en adelante. El piso se repone al abrir, antes de la primera escritura.
- **Estados fijados.** `AsOfAsync` y los backups retienen un estado cada uno por separado, para que el escritor pueda recortar el historial sin llevarse sus páginas.

## El B+Tree

- Las claves son cadenas de bytes comparadas con `SequenceCompareTo`; el árbol no sabe nada de tipos. Cada clave tipada la codifica `TkKeyWriter` de modo que el orden de los bytes sea el orden de los valores (ver [Formato de archivo](Formato-de-archivo#codificación-de-claves)).
- **Borde derecho.** Las claves que crecen con desorden local (UUID v7 de un mismo milisegundo) caen en las dos últimas hojas: la última hoja se parte donde cae la clave (100/0 cuando cae al final), y una penúltima hoja llena le pasa sus entradas más altas a la última en vez de partirse. En el resto, las hojas se parten de la forma normal: está medido que repartir entradas sueltas no sube la ocupación.
- **Overflow.** Un valor que no cabe en un cuarto de página va a una cadena de páginas de overflow, y la hoja guarda una referencia de 8 bytes (longitud y primera página). Una cadena nunca se modifica: se escribe entera y se libera entera.
- **Diferencias.** `BTree.DiffAsync` compara dos versiones de un árbol saltándose cada subárbol que comparten: eso es el change feed.
- **Construcción masiva.** `BTreeBuilder` construye un árbol de abajo hacia arriba desde entradas en orden; `RunSorter` ordena más de lo que cabe en memoria usando páginas temporales del mismo archivo.

## Tablas, índices y el catálogo

- El **catálogo** es también un B+Tree, con claves formadas por un prefijo de un byte y un nombre (tablas, versiones de esquema, definiciones de índices, restricciones, referencias, historial, índices vectoriales, vistas, procedimientos almacenados).
- Una **fila** empieza por su versión de esquema; las filas viejas se leen con el lector de su propia versión.
- Un **índice secundario** es otro árbol cuyas entradas son `valores indexados ‖ clave primaria`, mantenido en la misma transacción que la fila. Un índice cuya definición guardada difiere de la declarada no se lee nunca, y la siguiente escritura lo reconstruye o lo elimina.
- Un **zone map** es un árbol chico con una entrada por ventana de tiempo: la clave más baja y la más alta de las filas que caen en ella. Lo que una transacción aprende se acumula en memoria y se escribe al confirmar.
- Las **restricciones** se comprueban antes de tocar nada; una violación envenena la transacción.
- El **planificador** elige por reglas; cada fila que entrega se vuelve a comprobar contra el filtro completo.

## El índice vectorial

HNSW vive en `Tekium.Embedded.Vectors` y no tiene un tipo de página propio: los nodos, las listas de vecinos, las claves y (si está cuantizado) los vectores originales son cuatro B+Trees cuyas raíces van en una entrada del catálogo. Así hereda copy-on-write, snapshots, cifrado y el commit atómico sin código propio. El núcleo sólo sabe que hay *participantes del commit* (`ITkCommitParticipant`): el índice lleva su cabecera en memoria durante la transacción y la escribe al confirmar.

## Herramientas

`OpenedFile` lee la cabecera como puede (la segunda copia si la primera está dañada, el registro de raíz que pase su comprobación), y `TreeWalker` recorre los árboles anotando hallazgos en vez de lanzar. El inspector, `tkdb check`, `VerifyAsync`, compactar, reparar y el backup están construidos sobre ese recorrido; compactar, reparar y el backup escriben un archivo nuevo, reconstruyendo cada árbol con `BTreeBuilder`.

## Para seguir leyendo

- [Formato de archivo](Formato-de-archivo): los bytes.
- [Contribuir](Contribuir): las reglas que sigue todo cambio, y qué pruebas protegen cada parte.
- [`TekiumDB-plan.md`](https://github.com/mchinchilla/TekiumDB/blob/main/TekiumDB-plan.md): el documento de diseño original. Algunos detalles cambiaron durante la implementación; donde no coincide con el código, manda el código.
