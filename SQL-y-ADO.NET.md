[English](SQL-and-ADO.NET) · **Español**

# SQL y ADO.NET

Paquete: `Tekium.Embedded.Sql`. Un proveedor ADO.NET (`TkConnection`, `TkCommand`, `TkDataReader`, `TkParameter`, `TkDbTransaction`) que Dapper usa sin adaptador.

```csharp
using Dapper;
using Tekium.Embedded.Sql;

await using var connection = new TkConnection("Data Source=app.tkdb;Password=…");
await connection.OpenAsync();

await connection.ExecuteAsync("CREATE TABLE orders (id BIGINT PRIMARY KEY, customer UUID NOT NULL, total DECIMAL NOT NULL)");
await connection.ExecuteAsync("INSERT INTO orders (id, customer, total) VALUES (@Id, @Customer, @Total)", orders);
var big = await connection.QueryAsync<Order>(
    "SELECT * FROM orders WHERE customer = @c AND total > @t ORDER BY total DESC LIMIT 20", new { c, t });
```

## Conectarse

Una conexión abre su propia base a partir de una cadena de conexión, o comparte una que la aplicación ya abrió:

```csharp
await using var connection = new TkConnection(db);   // comparte un TekiumDb abierto
```

Claves de la cadena de conexión (sin distinguir mayúsculas):

| Clave | Significado | Por defecto |
| --- | --- | --- |
| `Data Source` | Ruta del archivo, o `:memory:` | obligatoria |
| `Password` | Contraseña de cifrado; vacía quiere decir sin cifrar | vacía |
| `Cache Size` | Caché de páginas, en MiB | `256` |
| `Change Retention` | Commits pasados que se conservan para el change feed y el viaje en el tiempo | `0` |
| `Stored Procedures` | `true` para permitir crear y correr procedimientos almacenados | `false` |

> [!WARNING]
> Un archivo de base debe abrirse **una vez por proceso**. Si la aplicación también usa la API tipada, se abre el `TekiumDb` una vez y se pasa a `new TkConnection(db)` en vez de abrir dos veces el mismo archivo.

## Sólo asíncrono

`OpenAsync`, `ExecuteReaderAsync`, `ExecuteNonQueryAsync`, `ExecuteScalarAsync`, `BeginTransactionAsync`, `ReadAsync`… Los métodos síncronos de ADO.NET lanzan: TekiumDB no hace E/S síncrona. Con Dapper se usan `QueryAsync`, `ExecuteAsync`, `ExecuteScalarAsync`.

Los errores en una sentencia (sintaxis, tabla o columna desconocida, tipo equivocado) son `TkSqlException`, un `DbException`.

## Lo que cubre el SQL

| | |
| --- | --- |
| Consultas | `SELECT` con `INNER JOIN` y `LEFT JOIN`, `WHERE`, `GROUP BY`, `HAVING`, `ORDER BY`, `LIMIT` |
| Escrituras | `INSERT`, `UPDATE`, `DELETE`, cada uno con `RETURNING` |
| Esquema | `CREATE TABLE`, `CREATE INDEX`, `CREATE VIEW`, `CREATE PROCEDURE` y sus `DROP`; `ALTER TABLE` para agregar, quitar, renombrar o cambiar una columna, agregar y quitar una clave foránea, o renombrar la tabla; `ALTER INDEX … RENAME TO` |
| Otras | `CALL`, `EXPLAIN` |
| Subconsultas | `EXISTS (…)`, `x IN (…)`, una consulta como valor, una consulta en el `FROM`. Pueden leer la fila de la consulta de afuera y se corren una vez por fila (una sola vez en total si no leen nada de afuera) |
| Expresiones | `CASE`, `CAST`, `LIKE`, `BETWEEN`, `IN`, aritmética, `||`, `COALESCE`, `LOWER`, `UPPER`, `LENGTH`, `ABS`, `STARTSWITH`, `ENDSWITH`, `CONTAINS` |
| JSON | `->`, `->>`, `JSON_EXTRACT`, `JSON_VALUE`, `JSON_QUERY`, `JSON_EXISTS`, `JSON_TYPE` — ver [Documentos JSON](Documentos-JSON) |
| Lo que no hay | `UNION`, joins derechos y completos, cambiar la clave primaria, subconsultas en consultas con `GROUP BY` o en `UPDATE`/`DELETE`, búsqueda vectorial desde SQL |

`NULL` sigue la lógica de tres valores de SQL. Los nombres de los tipos de columna están en [Referencia](Referencia#nombres-de-tipo-en-sql).

**Claves.** Una clave primaria entera que no se da en un `INSERT` es la siguiente a la más alta de la tabla (es lo que EF Core usa junto con `RETURNING`).

## Las mismas tablas que la API tipada

SQL y los tipos `[TkTable]` comparten tablas. SQL lee las tablas que declaran los tipos, y lo que escribe es, byte por byte, lo que escribiría la API tipada: filas y entradas de índice.

- Una tabla con **índices sobre expresiones**, **zone maps** o **restricciones `CHECK`** se puede leer con SQL pero no escribir: SQL no sabe calcular esas cosas, así que para él la tabla es de sólo lectura.
- SQL conoce una tabla como la escribió su tipo por última vez. Para que SQL vea una tabla nueva, o las columnas nuevas de un tipo, antes de que la aplicación escriba una fila, se llama a [`Table<T>.EnsureAsync`](Tablas-y-transacciones#preparar-una-tabla-ensureasync).

## Claves foráneas

`REFERENCES otra` en una columna, o `FOREIGN KEY (columna) REFERENCES otra`, en `CREATE TABLE` o en `ALTER TABLE … ADD CONSTRAINT`. Una columna que se refiere a la clave primaria de una tabla.

- La fila referida tiene que existir, y no se puede borrar mientras algo se refiera a ella. Se comprueba fila por fila, no al final de la sentencia.
- `ON DELETE CASCADE` y `SET NULL` se rechazan al declararlos.
- Una violación aborta la transacción.
- Usa un índice que empiece por la columna (si no hay ninguno, crea uno con el nombre de la restricción). Es la misma restricción que declara `[TkForeignKey]`, con los mismos bytes.
- No se puede borrar el índice que usa una clave foránea, ni una tabla a la que otra se refiere.

## Cambiar un esquema

| Sentencia | Lo que hace |
| --- | --- |
| `ALTER TABLE t ADD COLUMN c TYPE [NOT NULL] [DEFAULT v]` | No reescribe ninguna fila: las que había leen la columna como `NULL`, o como el cero de su tipo si no puede ser `NULL`. Sólo un `DEFAULT` distinto de eso las escribe otra vez. El valor por omisión es para las filas que había; no se guarda para las que se inserten después |
| `DROP COLUMN c` | Escribe otra vez cada fila sin ella (si no, una columna nueva con el mismo nombre recuperaría el valor viejo) |
| `RENAME COLUMN a TO b` | Escribe otra vez cada fila; los índices sobre ella conservan sus entradas con los nombres nuevos |
| `ALTER COLUMN c TYPE [NOT NULL \| NULL] [DEFAULT v]` | Convierte cada fila. Un valor se convierte sólo si no pierde nada (5000000000 no se vuelve `INT`, 2.5 no se vuelve 2, `'1.0'` no se vuelve 1.0). Las filas con `NULL` en una columna que pasa a `NOT NULL` toman el `DEFAULT`, o el cambio se rechaza. Los índices cuya columna cambia de tipo o de nulabilidad se reconstruyen |
| `ALTER TABLE t RENAME TO u` | No mueve filas: mueve las entradas del catálogo y cambia el nombre de la tabla en las claves foráneas de los dos lados |
| `ALTER INDEX i RENAME TO j` | Cambia el nombre del índice |

Reglas de las sentencias que reescriben:

- **Todo se comprueba antes de escribir nada**: las conversiones, `NOT NULL`, los índices únicos que se reconstruyen.
- No se puede: la clave primaria, quitar una columna que usa un índice, cambiar el tipo de una columna con clave foránea, ni cambiar nada que nombre una vista o un procedimiento almacenado.
- Cada cambio gasta una de las **255 versiones del esquema** de la tabla.
- Una reescritura tiene la tabla en memoria. Un millón de filas con dos índices tarda de 1 a 1,7 s ([mediciones](https://github.com/mchinchilla/TekiumDB/blob/main/docs/benchmarks/fase-18.md)).

## Vistas

```sql
CREATE VIEW big_orders AS SELECT * FROM orders WHERE total > 1000;
SELECT customer, COUNT(*) FROM big_orders GROUP BY customer;
```

Consultas guardadas, de lectura, que se guardan como texto en el catálogo. Pueden usar otras vistas; una que acabaría usándose a sí misma se rechaza al crearla.

## `EXPLAIN`

```sql
EXPLAIN SELECT * FROM orders WHERE customer = @c
```

Muestra el camino elegido —clave, rango, índice o recorrido— con las filas estimadas (desde la forma del árbol de cada índice) y las que salieron de verdad. El plan sólo acota lo que se lee: el `WHERE` y cada `ON` se evalúan enteros sobre cada fila.

## Llamar a C# y a procedimientos almacenados

`SELECT slugify(name) FROM products` y `CALL archive_orders(@before)`: ver [Rutinas y procedimientos almacenados](Rutinas-y-procedimientos-almacenados).

[Mediciones y detalle](https://github.com/mchinchilla/TekiumDB/blob/main/docs/benchmarks/fase-12.md).
