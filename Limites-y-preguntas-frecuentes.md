[English](Limits-and-FAQ) · **Español**

# Límites y preguntas frecuentes

## Límites

Lo que conviene saber antes de adoptarla:

- **Pre-alpha.** Todavía no hay paquete publicado; **el formato de archivo no es estable** hasta la primera versión publicada.
- **Un proceso por archivo.** No hay acceso concurrente desde varios procesos.
- **Un escritor a la vez.** Las escrituras se serializan; muchos commits pequeños y durables son más lentos que en SQLite con WAL.
- **Los lectores largos hacen crecer el archivo**, y el archivo no se achica solo: se compacta con `tkdb compact`.
- **SQL es un subconjunto:** sin `UNION` ni joins derechos o completos; cambiar una columna escribe la tabla entera otra vez y la tiene en memoria; una subconsulta se corre una vez por fila de la consulta de afuera.
- **LINQ traduce o rechaza:** sin `||`, `!=`, ordenar ni agrupar.
- **Sin triggers, vistas materializadas, replicación ni borrado en cascada.** En su lugar: restricciones declarativas, índices sobre expresiones y el change feed.
- **El índice vectorial** no recupera el espacio de los vectores borrados hasta eliminarlo, y no se consulta desde SQL.
- **El proveedor de Entity Framework Core es sólo asíncrono.** Sus claves foráneas impiden pero nunca borran en cascada; las claves son de una columna.
- **Plataformas:** verificado en macOS (arm64) y Linux (arm64). Windows no se ha verificado.

Ver también los [límites de tamaño](Referencia#límites-de-tamaño).

## Lo que queda fuera a propósito

| No se hace | Por qué, y qué usar en su lugar |
| --- | --- |
| Triggers | Código oculto que corre dentro del escritor. Para reglas, [restricciones](Restricciones); para valores derivados, [índices sobre expresiones](Indices-y-consultas#índices-secundarios); para reaccionar, el [change feed](Change-feed-y-viaje-en-el-tiempo) |
| Vistas materializadas | Mantenerlas al día es un trigger disfrazado. Se usan vistas (consultas guardadas) o un índice sobre una expresión |
| Acceso desde varios procesos | Necesitaría bloqueo de archivos y complicaría MVCC y el cifrado. Se pone un solo proceso delante del archivo |
| Replicación / sincronización | Fuera del alcance; el change feed es la pieza para construir una propia si hace falta |
| `ON DELETE CASCADE` | Las claves foráneas sólo impiden. Los dependientes se borran explícitamente en la misma transacción |

## Preguntas frecuentes

**¿Por qué no usar SQLite, sin más?**
Si hace falta SQL complejo, optimización por costos, acceso desde varios procesos o un formato estable y probado en batalla hoy, conviene SQLite. TekiumDB es para aplicaciones .NET que no quieren binarios nativos (Native AOT, single-file, móvil), y quieren E/S asíncrona de verdad, cifrado incluido, vectores en la misma transacción y tablas de C# tipadas sin reflexión.

| | SQLite en .NET | TekiumDB |
| --- | --- | --- |
| Binarios nativos | Un `.so` / `.dll` / `.dylib` por plataforma | Ninguno: código administrado, compatible con Native AOT, single-file y móvil |
| Async | La API asíncrona es síncrona por debajo | E/S asíncrona de punta a punta |
| Cifrado | SEE comercial o SQLCipher | AES-256-GCM autenticado, incluido |
| Búsqueda vectorial | Extensión nativa aparte | HNSW en el mismo archivo y en la misma transacción |
| UUID v7 y fechas | `BLOB` con un índice encima | Tipos de primera clase, con rangos por fecha de creación y zone maps |
| Modelo de datos | SQL sobre filas sin tipo | Clases de C# con serializadores generados en compilación; SQL y LINQ opcionales sobre las mismas tablas |

**¿Funciona con Native AOT?**
Sí, todos los paquetes salvo el proveedor de EF Core. Un programa de prueba publicado con AOT ejercita el motor, las tablas tipadas, los vectores, las herramientas, LINQ y SQL en cada verificación.

**¿Por qué no hay métodos síncronos?**
Porque toda operación de E/S es asíncrona hasta el fondo. Un método síncrono tendría que bloquear un hilo esperando trabajo asíncrono (sync-over-async), lo que agota el pool de hilos y provoca bloqueos mutuos. Los métodos síncronos de ADO.NET, EF Core e `IDistributedCache` lanzan `NotSupportedException` en su lugar.

**¿Se puede abrir el mismo archivo desde dos procesos?**
No. Se abre una vez por proceso y se comparte la instancia de `TekiumDb`.

**¿Se pueden usar SQL y la API tipada sobre las mismas tablas?**
Sí. Escriben los mismos bytes. Una tabla con índices sobre expresiones, zone maps o restricciones `CHECK` es de sólo lectura para SQL. `Table<T>.EnsureAsync` hace visible a SQL la tabla de un tipo antes de escribir filas.

**¿Qué pasa con un corte de energía en medio de un commit?**
La base abre en el commit anterior. No hay WAL ni paso de recuperación: el commit sólo se vuelve visible cuando se escribe y se vacía al disco el registro de raíz alternado. Se prueba cortando la energía antes de cada operación de E/S y matando un proceso hijo en cada punto del commit.

**El archivo no para de crecer. ¿Por qué?**
Lo más probable es una transacción de lectura que nunca se cierra, o un `ChangeRetention` grande. Ver [crecimiento del archivo](Operacion#crecimiento-del-archivo). Después, `tkdb compact` recupera el espacio.

**¿Cómo se migra una tabla tipada?**
No se migra: se cambia la clase. Cada fila recuerda su versión del esquema; las columnas nuevas se leen como `null` o el valor por defecto. Ver [evolución del esquema](Tablas-y-transacciones#evolución-del-esquema).

**¿Se puede recuperar una contraseña olvidada?**
No. La clave se deriva de la contraseña con Argon2id; no hay puerta trasera.

**¿Se puede cifrar una base existente sin cifrar?**
Copiándola con contraseña: `BackupAsync` con `TkBackupOptions.Password`, o abriendo una base nueva cifrada y copiando los datos. `tkdb passwd` sólo cambia la contraseña de un archivo que ya está cifrado.

**¿Hay interfaz gráfica?**
No. Está la [CLI `tkdb`](CLI-tkdb), y SQL desde cualquier herramienta que pueda usar un proveedor ADO.NET desde código.
