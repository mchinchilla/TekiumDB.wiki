[English](File-Format) · **Español**

# Formato de archivo

> [!WARNING]
> El formato **no es estable** todavía: puede cambiar entre versiones `0.1.x`. Esta página describe la versión de formato **2**. Todos los enteros son **little-endian**, escritos con `BinaryPrimitives`; los UUID son big-endian.

Un archivo `.tkdb` es una secuencia de páginas de tamaño fijo (4, 8, 16 o 32 KiB, elegido al crearlo). La página `n` empieza en el byte `n × pageSize`.

## Páginas meta (páginas 0 y 1)

Las dos primeras páginas son la cabecera. **Nunca se cifran**: los parámetros de derivación de la clave tienen que poder leerse antes de que haya clave. Las dos empiezan con los mismos campos fijos; los registros que cambian se escriben alternando entre una y otra, así que una escritura a medias no puede alcanzar la copia a la que la base volvería. Sólo los primeros 512 bytes de cada una tienen campos; el resto son ceros reservados.

| Desplazamiento | Tamaño | Campo |
| ---: | ---: | --- |
| 0 | 8 | Número mágico |
| 8 | 2 | Versión de formato (`u16`); un build lee sólo su propia versión y rechaza cualquier otra |
| 10 | 2 | Tamaño de página (`u16`) |
| 12 | 4 | Banderas (`u32`): bit 0 cifrado, bit 1 comprimido. Los bits desconocidos se rechazan |
| 16 | 16 | Sal de la derivación de clave |
| 32 | 12 | Argon2id: memoria en KiB, iteraciones, carriles (`u32` cada uno) |
| 44 | 2 | Número de slots de raíz (2) |
| 46 | 18 | Reservado (ceros) |
| 64 | 48 | El slot de raíz guardado en esta página |
| 112 | 16 | Reservado (ceros) |
| 128 | 60 | Clave del archivo envuelta: nonce 12, texto cifrado 32, etiqueta 16 |
| 188 | 12 | Reservado (ceros) |
| 200 | 24 | Reserva de ids de transacción: el id más alto que puede haberse usado (`u64`), comprobación 16 |
| 224 | 288 | Reservado (ceros) |

La clave envuelta es AES-256-GCM con los primeros 48 bytes de la cabecera (formato, tamaño de página, banderas, sal, parámetros de derivación) como datos asociados: alterar cualquiera de ellos hace fallar la contraseña.

### Slot de raíz (48 bytes)

| Desplazamiento | Tamaño | Campo |
| ---: | ---: | --- |
| 0 | 4 | Página raíz del catálogo (`u32`) |
| 4 | 4 | Número de páginas del archivo (`u32`) |
| 8 | 8 | Id de transacción (`u64`) |
| 16 | 4 | Cabeza de la free-list (`u32`) |
| 20 | 12 | Reservado |
| 32 | 16 | Comprobación |

El slot 0 vive en la página 0 y el slot 1 en la página 1. Un commit escribe el slot que no es el actual. Al abrir, gana el slot más nuevo que pase su comprobación. La comprobación de un slot o de la reserva de ids es un XxHash3 si la base no está cifrada, y un MAC con clave si lo está.

## Todas las demás páginas

| Desplazamiento | Tamaño | Campo |
| ---: | ---: | --- |
| 0 | 1 | Tipo de página |
| 4 | 4 | Número de página (`u32`): se detecta una página leída desde la posición equivocada |
| 8 | 8 | Id de la transacción que la escribió (`u64`) |
| 16 | … | Contenido |
| −16 | 16 | Cola |

La cabecera de 16 bytes va siempre en claro. La cola depende del modo:

| Modo | Contenido | Cola |
| --- | --- | --- |
| Sin cifrar | Tal cual | XxHash3 (8 bytes) de todo lo anterior a la cola, y después 8 reservados |
| Cifrado | Texto cifrado con AES-256-GCM | La etiqueta GCM de 16 bytes. La cabecera son los datos asociados; el nonce son los bytes 4–15 de la cabecera (número de página ‖ id de transacción) |
| Comprimido | Comprimido con Zstandard antes de protegerlo | Como arriba. En memoria una página es idéntica haya estado comprimida o no |

### Tipos de página

| Valor | Tipo |
| ---: | --- |
| 1 | Hoja del B+Tree |
| 2 | Nodo interno del B+Tree |
| 3 | Tronco de la free-list |
| 4 | Directorio de la free-list |
| 5 | Overflow (parte de un valor grande) |
| 6 | Tanda de ordenación: espacio temporal de una transacción que ordena más de lo que cabe en memoria. Nunca se alcanza desde un estado confirmado |

No hay tipo de página para el catálogo, los índices, los zone maps ni los vectores: todos son B+Trees.

## El catálogo

El catálogo es un B+Tree cuya raíz está en el slot de raíz. Sus claves empiezan con un prefijo de un byte:

| Prefijo | Entrada |
| ---: | --- |
| 1 | Tabla (su árbol) |
| 2 | Versiones de esquema de una tabla |
| 3 | Definición de índice (`IndexDefinition.Encoded`) y su árbol |
| 4 | Restricciones de una tabla (`ConstraintSet`: `CHECK` y `FOREIGN KEY`) |
| 5 | Referencias: qué tablas se refieren a esta |
| 6 | Historial de commits (change feed y viaje en el tiempo) |
| 7 | Cabecera de un índice vectorial (`HnswHeader`: las raíces de sus cuatro árboles) |
| 8 | Vista (el texto de su consulta) |
| 9 | Procedimiento almacenado (su `PlProgram` compilado) |

`UNIQUE` no es una entrada del catálogo: es un byte de la definición de su índice.

## Filas

El valor de una fila es: la **versión de esquema** (un byte), un **mapa de nulos** y después los **valores** de las columnas de esa versión. Los tipos de columna son los números de [`TkColumnType`](Referencia#tipos-de-columna), que nunca se renumeran. Un valor demasiado grande para un cuarto de página vive en una cadena de overflow, y la hoja guarda una referencia de 8 bytes (longitud y primera página) con una marca de overflow.

Las columnas `json` guardan el texto UTF-8; `jsonb` guarda la forma binaria de `JsonBinary` (claves ordenadas y sin repetir, una sola forma exacta por número, desplazamientos para leer una ruta sin analizar el documento), que `JsonBinary.Verify` comprueba entera antes de usarla.

## Codificación de claves

`TkKeyWriter` codifica cada valor de modo que:

1. **comparar los bytes es comparar los valores** (para los 21 tipos con orden, probado contra `CompareTo`), y
2. **ningún valor codificado es prefijo de otro**, así que varias columnas seguidas ordenan como la tupla.

Las entradas de índice son `valores indexados codificados ‖ clave primaria codificada`, y el valor de la entrada anota dónde empieza la clave. Los documentos JSON no tienen orden y nunca se codifican como claves (un valor en una ruta, sí).

## Reglas de compatibilidad

Esto es formato, y cambiar cualquiera de estas cosas exige una versión de formato nueva:

- las disposiciones de la cabecera y de las páginas descritas arriba;
- los números de `PageType` y de `TkColumnType`;
- la disposición de la fila (versión, mapa de nulos, valores) y las claves del catálogo;
- la codificación de claves;
- los bytes de la definición de índice, el conjunto de restricciones, la cabecera y los registros de HNSW;
- la disposición de `PlProgram` y los números de `PlOp`.

Los tipos `json`/`jsonb` se agregaron sin subir la versión: un build anterior a ellos da por dañada una tabla con JSON.
