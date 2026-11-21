[English](Entity-Framework-Core) · **Español**

# Entity Framework Core

Paquete: `Tekium.Embedded.EntityFrameworkCore`. Un modelo existente funciona sin reescribir la aplicación, siempre que use la API **asíncrona**. Habla con la base por la API pública del [proveedor ADO.NET](SQL-y-ADO.NET).

```csharp
public sealed class Shop(DbContextOptions<Shop> options) : DbContext(options)
{
    public DbSet<Blog> Blogs => Set<Blog>();
    public DbSet<Post> Posts => Set<Post>();
}

var options = new DbContextOptionsBuilder<Shop>()
    .UseTekium("Data Source=app.tkdb;Password=…")          // o UseTekium(db), compartiendo un TekiumDb abierto
    .Options;

await using var shop = new Shop(options);
await shop.Database.EnsureCreatedAsync();

shop.Add(new Blog { Name = "Engine notes", Posts = { new Post { Title = "Copy-on-write" } } });
await shop.SaveChangesAsync();

var busy = await shop.Blogs
    .Where(b => b.Posts.Any(p => p.Likes > 10))
    .Include(b => b.Posts)
    .OrderBy(b => b.Name)
    .Take(20)
    .ToListAsync();
```

## Comprobado contra SQLite

Cada operación de las pruebas del proveedor corre sobre TekiumDB y sobre el proveedor de SQLite de EF Core con el mismo modelo (y la misma cadena de migraciones), y tiene que dar el mismo resultado. Lo que SQLite no sabe hacer (fechas con zona) se compara con LINQ sobre objetos.

## Lo que funciona

| | |
| --- | --- |
| Base | `EnsureCreatedAsync`, `EnsureDeletedAsync`, `MigrateAsync` |
| Guardar | `SaveChangesAsync` con altas, cambios y bajas, y su comprobación de concurrencia; `ExecuteUpdateAsync`, `ExecuteDeleteAsync`; transacciones |
| Consultas | `Where`, `OrderBy`, `Skip`/`Take`, `Include`/`ThenInclude` (en una consulta o divididas), `Any`, `All`, `Count`, `First`, `Single`, `Find`, `Min`, `Max`, `Sum`, `Average`, `GroupBy`, `Distinct`, `Join`, `SelectMany`, `Contains`, proyecciones, `FromSqlRaw` |
| Tipos | `bool`, `byte`, `short`, `int`, `long`, `float`, `double`, `decimal`, `string`, `Guid`, `DateTime`, `DateTimeOffset`, `DateOnly`, `TimeOnly`, `TimeSpan`, `byte[]`, enumeraciones, `TkJson`, `JsonElement`, y sus formas anulables. Las fechas con zona se comparan y ordenan como instantes, cosa que SQLite no sabe hacer |
| Texto | `StartsWith`, `EndsWith` y `Contains` comparan caracteres, como en .NET: las mayúsculas cuentan |
| JSON | Una propiedad `TkJson` o `JsonElement` va a `jsonb`; una `string`, a `json` o `jsonb` con `HasColumnType`; `EF.Functions.JsonValue` y `JsonExists` |

## Claves y relaciones

- **Las claves** son de una columna. Una clave `int` o `long` la asigna la base; una `Guid`, EF Core.
- **Las claves foráneas** se crean en la base y la base las comprueba: una referencia a una fila que no existe no se guarda. Sólo impiden: diga lo que diga `OnDelete`, la base no borra nada en cascada. EF Core sigue borrando los dependientes que tiene cargados; con dependientes sin cargar, el borrado falla donde SQLite borraría en cascada. De una columna, referida a una clave primaria.

## Migraciones

`MigrateAsync`, con su tabla de historial, cada migración en una transacción:

- crear, renombrar y borrar tablas;
- agregar, renombrar, cambiar y quitar columnas;
- crear, renombrar y borrar índices;
- agregar y quitar claves foráneas;
- datos sembrados.

Las operaciones que el comparador de modelos de EF Core escribe para una columna o tabla renombrada, un cambio de tipo o de nulabilidad y una propiedad quitada están comprobadas contra SQLite. Un cambio que no cabe en las filas falla antes de escribir nada, y la migración no queda anotada.

Las operaciones que el motor no tiene —cambiar la clave primaria, `CHECK`, secuencias, esquemas— lanzan `NotSupportedException` diciendo cuál.

> [!WARNING]
> `dotnet ef database update` no funciona, porque es síncrono. Las migraciones se aplican desde la aplicación con `await context.Database.MigrateAsync()`. Los demás comandos de `dotnet ef` no se han probado contra este proveedor.

## Sólo asíncrono

`ToList()`, `SaveChanges()`, `EnsureCreated()` y los demás métodos síncronos lanzan `NotSupportedException`: TekiumDB no hace E/S síncrona, y el proveedor no la aparenta bloqueando un hilo.

## Lo que no hay

- claves de varias columnas;
- borrado en cascada en la base;
- valores por omisión guardados por la base (`HasDefaultValue`);
- cambiar la clave primaria;
- scripts idempotentes;
- puntos de guardado;
- `Union`.

Lo que EF Core no sabe traducir falla diciéndolo.

## Native AOT

Es el único paquete de TekiumDB que **no** es compatible con AOT: EF Core arma sus consultas con reflexión y código generado en tiempo de ejecución. Si hace falta AOT, se usa la API tipada, [LINQ](LINQ-es) o [SQL](SQL-y-ADO.NET).
