[English](Routines-and-Stored-Procedures) · **Español**

# Rutinas y procedimientos almacenados

SQL puede llamar a código de dos formas:

| | Rutinas de C# | Procedimientos almacenados (PL/Tk) |
| --- | --- | --- |
| Dónde vive el código | En la aplicación | En el archivo de la base |
| Escrito en | C# | PL/Tk, un subconjunto pequeño de PL/pgSQL |
| Funciones (en expresiones) | ✓ escalares y vectorizadas | |
| Procedimientos (`CALL`) | ✓ | ✓ |
| Activos | Cuando la aplicación los registra | Sólo con `AllowStoredProcedures = true` |
| Desplegar un cambio | Volver a desplegar la aplicación | `DROP` / `CREATE PROCEDURE` |

## Funciones y procedimientos en C#

Métodos estáticos de la aplicación, marcados con atributos. Un generador de código escribe, al compilar, el código que les pasa los argumentos: no hay reflexión, y funciona bajo Native AOT.

```csharp
public static class Routines
{
    [TkFunction("slugify", Deterministic = true)]
    public static string Slugify(ReadOnlySpan<char> text) { … }

    [TkFunction("abs_delta", Vectorized = true)]          // un bloque de filas por llamada
    public static void AbsDelta(ReadOnlySpan<double> a, ReadOnlySpan<double> b, Span<double> result) { … }

    [TkProcedure("archive_orders")]
    public static async ValueTask<int> ArchiveOrders(TkContext context, DateTimeOffset before, CancellationToken ct) =>
        await context.ExecuteAsync("DELETE FROM orders WHERE placed < @before",
            new Dictionary<string, object?> { ["before"] = before }, ct);
}

database.UseRoutines(TkRoutines.All);                     // TkRoutines lo escribe el generador

await connection.QueryAsync("SELECT slugify(name), abs_delta(price, cost) FROM products");
await connection.ExecuteAsync("CALL archive_orders(@before)", new { before });
```

| | |
| --- | --- |
| Función escalar | Toma y devuelve `bool`, `int`, `long`, `double`, `decimal`, `string`, `Guid`, `DateTime`, `DateTimeOffset` o `byte[]`. Con NULL en un parámetro que no lo admite no se la llama y el resultado es NULL |
| `Deterministic` | Con argumentos constantes se calcula una vez por sentencia; con argumentos de la fila se reutiliza el resultado mientras los argumentos se repitan |
| `Vectorized` | Recibe bloques de hasta 1 024 filas en `ReadOnlySpan<T>` (`double`, `float`, `long`, `int`), en la lista de columnas y en los agregados; en otro lugar se la llama fila por fila. Hoy **no es más rápida** que la escalar, porque el ejecutor de SQL trabaja fila por fila ([medido](https://github.com/mchinchilla/TekiumDB/blob/main/docs/benchmarks/fase-13.md)) |
| Procedimiento | Recibe primero un `TkContext` y devuelve una tarea. Corre con `CALL`, dentro de la transacción de la sentencia: lo que escribe (con la API tipada o con SQL) se confirma o se deshace con ella |
| Resolución | Una consulta o una vista que nombra una función que la aplicación no registró falla al prepararse, antes de leer una fila |
| Errores de compilación | Lo que no puede ser una rutina (un tipo que SQL no tiene, un método privado, dos con el mismo nombre) es un error `TK0019`–`TK0023` |

Una función de C# llamada desde SQL cuesta unos 30 ns por fila: lo mismo que la expresión equivalente escrita en SQL ([medido](https://github.com/mchinchilla/TekiumDB/blob/main/docs/benchmarks/fase-13.md)).

## Procedimientos almacenados (PL/Tk)

Un procedimiento también puede vivir en el archivo. Se compila al crearlo y se guarda en el catálogo como programa para una máquina virtual pequeña. Viaja con el archivo: un backup o una copia compactada lo llevan.

```sql
CREATE PROCEDURE archive_orders(p_before TIMESTAMPTZ) RETURNS INT AS $$
DECLARE n INT := 0;
BEGIN
    FOR r IN SELECT id, total FROM orders WHERE placed < p_before LOOP
        INSERT INTO orders_archive (id, total) VALUES (r.id, r.total);
        DELETE FROM orders WHERE id = r.id;
        n := n + 1;
    END LOOP;
    RETURN n;
END $$
```

```csharp
await using var db = await TekiumDb.OpenAsync(new DbOptions { Path = "app.tkdb", AllowStoredProcedures = true });
await using var connection = new TkConnection(db);
var archived = await connection.ExecuteScalarAsync<int>("CALL archive_orders(@before)", new { before });
```

### El lenguaje

`DECLARE`, asignación (`:=`), `IF`/`ELSIF`/`ELSE`, `WHILE`, `FOR fila IN SELECT … LOOP`, `RETURN`, `RAISE`, `CALL … INTO`, y `SELECT … INTO`, `INSERT`, `UPDATE`, `DELETE`.

Lo que no está en el lenguaje: SQL dinámico, manejo de excepciones, tipos compuestos, DDL.

Las variables que se usan dentro de una sentencia SQL se vuelven parámetros. Una variable que se llame igual que una columna de una tabla que su sentencia usa se rechaza al crear el procedimiento (así `WHERE id = id` nunca puede querer decir dos cosas); la convención es un prefijo, como `p_before` arriba.

### Seguridad

Un procedimiento almacenado es programa dentro de un archivo de datos, y se trata así.

| | |
| --- | --- |
| Apagados por defecto | Nada del archivo corre, ni se puede crear ninguno, si la base no se abre con `AllowStoredProcedures = true` (`Stored Procedures=true` en una cadena de conexión). Abrir un archivo que otro envió nunca corre su código |
| Lo que puede hacer | Calcular, correr `SELECT`/`INSERT`/`UPDATE`/`DELETE` en la transacción en que lo llamaron, y llamar a otros procedimientos (almacenados, o de C# que la aplicación registró). No tiene E/S, ni red, ni forma de alcanzar otro código |
| Límites | `ProcedureInstructionLimit` (10 millones por defecto, compartido por toda la llamada) corta un bucle que no termina; `ProcedureCallDepth` (32, a lo sumo 256) corta la recursión sin fin. Los dos lanzan un error |
| Cuando uno falla | La transacción en que corría sólo puede deshacerse: un procedimiento cortado a medias nunca deja la mitad de su trabajo lista para confirmarse |
| Se comprueba al crearlo | Variables y funciones desconocidas, un `RETURN` con valor en un procedimiento que no devuelve nada, una variable que se llama como una columna |
| Un programa dañado | Se verifica antes de correr (operandos dentro de rango, saltos al inicio de una instrucción, constantes de la clase correcta): o se rechaza diciendo por qué, o corre dentro de los mismos límites. No puede hacer que el motor lea fuera de sus propios registros y código |

### ¿C# o almacenado?

El trabajo sobre datos cuesta casi lo mismo de las dos formas (entre 2 y 9 % más el almacenado): el tiempo se va en los datos, no en el intérprete. Una vuelta de un bucle vacío cuesta unos 100 ns ([medido](https://github.com/mchinchilla/TekiumDB/blob/main/docs/benchmarks/fase-14.md)).

- **Almacenado**: no pide volver a desplegar, lo ve toda aplicación que abra el archivo, viaja con los backups.
- **C#**: más rápido en cálculo puro, puede usar cualquier biblioteca, y pasa por la revisión de código y las pruebas de siempre.
