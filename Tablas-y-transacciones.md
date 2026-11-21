[English](Tables-and-Transactions) · **Español**

# Tablas y transacciones

## Declarar una tabla

Una tabla es una clase `partial` marcada con `[TkTable]`. Un generador de código escribe su serializador al compilar e implementa `ITkRow<T>` para ella; nada se descubre por reflexión en tiempo de ejecución.

```csharp
[TkTable("customers")]                     // sin nombre, se usa el de la clase
public sealed partial class Customer
{
    [TkKey] public Guid Id { get; set; }   // exactamente una clave

    public string Name { get; set; } = "";

    [TkColumn("mail")]                     // se guarda con otro nombre
    public string? Email { get; set; }

    [TkIgnore]                             // no se guarda
    public string DisplayName => $"{Name} <{Email}>";
}
```

La clase necesita un constructor sin parámetros, al menos una columna y exactamente un `[TkKey]`. Los errores son errores de compilación, no sorpresas en tiempo de ejecución: ver [diagnósticos del compilador](Referencia#diagnósticos-del-compilador).

También se genera `Customer.Fields`: un campo tipado por columna, con el que se arman los filtros (ver [Índices y consultas](Indices-y-consultas)). Por eso un tipo de tabla no puede tener un miembro propio llamado `Fields` (`TK0014`).

## Tipos de columna

| Tipo de C# | Se guarda como | Puede ser la clave |
| --- | --- | :---: |
| `bool` | Booleano | |
| `byte`, `sbyte`, `short`, `ushort` | Enteros de 8/16 bits | |
| `int`, `uint`, `long`, `ulong` | Enteros de 32/64 bits | ✓ |
| `float`, `double` | IEEE 754 | |
| `decimal` | Numérico | |
| `char` | Carácter | |
| `string` | Texto (UTF-8) | ✓ |
| `byte[]` | Bytes | |
| `Guid` | UUID (big-endian, así un UUID v7 ordena por tiempo) | ✓ |
| `DateTime`, `DateTimeOffset` | Instante (el desfase se guarda aparte: el mismo momento en dos zonas es la misma clave) | |
| `TimeSpan` | Duración | |
| `DateOnly` | Fecha | |
| `TimeOnly` | Hora del día | |
| Enumeraciones | Su entero subyacente | |
| `TkJson` | `jsonb` (o `json` con `[TkJsonText]`) — ver [Documentos JSON](Documentos-JSON) | |

Todos los tipos pueden ser también anulables (`int?`, `string?`…). Una clave no.

**El orden del texto** es por punto de código Unicode, sin cultura. Una fila sin valor en una columna no cumple ninguna comparación sobre ella salvo `IsNull`.

## Operaciones

```csharp
var customers = db.Table<Customer>();     // no cuesta nada; la tabla se crea en su primera escritura

await using var tx = await db.BeginWriteAsync();
await customers.InsertAsync(tx, row);            // TkDuplicateKeyException si la clave existe
bool updated = await customers.UpdateAsync(tx, row);   // false si la clave no existe
await customers.UpsertAsync(tx, row);            // inserta o reemplaza
bool deleted = await customers.DeleteAsync(tx, id);
await tx.CommitAsync();

Customer? c = await customers.GetAsync(id);              // el último estado confirmado
await foreach (var row in customers.ScanAsync()) { }     // la tabla entera, en orden de clave
await foreach (var row in customers.QueryAsync(filter)) { }
TkPlan plan = await customers.ExplainAsync(filter);
```

Cada método de lectura tiene una sobrecarga que recibe primero una transacción (`GetAsync(tx, id)`, `ScanAsync(tx)`, `QueryAsync(tx, filter)`): con una transacción de escritura ve sus propias escrituras sin confirmar; con una de lectura ve el snapshot de esa transacción.

| Método | Notas |
| --- | --- |
| `InsertAsync` | Falla con `TkDuplicateKeyException` si la clave está ocupada |
| `UpdateAsync` | Reemplaza la fila con la misma clave; devuelve `false` si no hay ninguna |
| `UpsertAsync` | Inserta o reemplaza |
| `DeleteAsync` | Devuelve `false` si no había nada que borrar |
| `GetAsync`, `ScanAsync`, `QueryAsync` | Lecturas; fuera de una transacción leen el último estado confirmado |
| `ExplainAsync` | El plan que usaría una consulta, sin correrla |
| `BulkInsertAsync` | Ver [Carga masiva](Carga-masiva) |
| `EnsureAsync` | Crea o actualiza la tabla, sus índices y sus restricciones sin escribir ninguna fila (abajo) |

## Transacciones

| | Escritura: `BeginWriteAsync` | Lectura: `BeginRead` |
| --- | --- | --- |
| Cuántas | Una a la vez; la siguiente espera su turno | Cualquier número, nunca esperan |
| Qué ve | El último commit, más sus propias escrituras | El snapshot del momento en que empezó |
| Fin | `CommitAsync`, o cerrarla sin commit para hacer rollback | Cerrarla (siempre: retiene páginas) |
| Id | `TransactionId` | `TransactionId` de su snapshot |

El aislamiento es **por snapshot**. Un lector nunca ve un estado confirmado a medias, y el commit es atómico: después de una caída o un corte de energía la base abre en el último commit completo, sin fase de recuperación.

Una transacción de escritura queda **inutilizable** (sólo puede deshacerse) cuando:

- se viola una restricción (`TkConstraintException`);
- una operación falló después de empezar a cambiar árboles: la fila y sus índices son varios árboles y podrían no coincidir.

Los errores que se pueden detectar de antemano —una clave repetida, una clave de índice demasiado larga— se lanzan antes de tocar nada.

Si falla la escritura del propio registro del commit (un error de disco al final de todo), el resultado de ese commit es incierto, así que la base deja de aceptar escrituras hasta que se reabre. `db.AcceptsWrites` dice cuándo pasó.

## Evolución del esquema

Las tablas tipadas no tienen migraciones. Se pueden agregar, quitar o reordenar propiedades y las filas ya escritas no se tocan: cada fila empieza con la versión del esquema con que se escribió, el catálogo guarda todas las versiones, y una fila vieja se lee con su propia versión. Una columna que no existía se lee como `null` (o como el valor por defecto de un tipo no anulable).

- La primera escritura con el tipo cambiado registra la nueva versión del esquema.
- Una tabla puede tener hasta **255** versiones del esquema.
- Para registrar la nueva versión sin escribir una fila —por ejemplo, para que [SQL](SQL-y-ADO.NET) vea las columnas nuevas— se llama a `EnsureAsync`.

## Preparar una tabla: `EnsureAsync`

```csharp
await using var tx = await db.BeginWriteAsync();
await db.Table<Customer>().EnsureAsync(tx);
await tx.CommitAsync();
```

Es exactamente la primera escritura sin la fila: crea la tabla si hace falta, registra otra versión del esquema si el tipo cambió, y construye, reconstruye o elimina sus índices, zone maps y restricciones (comprobando las restricciones nuevas contra las filas que ya hay). Cuando la tabla ya está como la declara el tipo, no escribe nada. Es la única forma de que SQL vea una tabla que la aplicación todavía no escribió, porque leer no registra nada.

## Filas grandes

Una fila puede tener hasta **256 MiB**. Un valor que no cabe en un cuarto de página se guarda en una cadena de páginas de overflow y la hoja guarda una referencia de 8 bytes; quien llama no lo nota. Pasado el límite, `TkRowTooLargeException`.
