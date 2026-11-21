[English](Getting-Started) · **Español**

# Primeros pasos

## Requisitos

- El **SDK de .NET 11**.
- Para publicar con Native AOT, las herramientas nativas de la plataforma (Xcode en macOS, `clang` en Linux, las herramientas de C++ de Visual Studio en Windows).

## Paquetes

Los paquetes están en [nuget.org](https://www.nuget.org/packages/TekiumDB). Cada push a `main` publica una `0.1.N` nueva de todos.

```bash
dotnet add package TekiumDB              # el motor y la API tipada
dotnet add package TekiumDB.Sql          # y los demás que hagan falta
dotnet tool install -g TekiumDB.Tool     # tkdb
```

Cualquiera de ellos trae el motor y su generador de código: instalar sólo `TekiumDB.Sql`, por ejemplo, alcanza para declarar tipos con `[TkTable]`.

| Paquete | Para qué |
| --- | --- |
| `TekiumDB` | El motor y la API tipada. Incluye el generador de código. Su única dependencia es `System.IO.Hashing` |
| `TekiumDB.Sql` | SQL y el proveedor ADO.NET |
| `TekiumDB.Linq` | Consultas con predicados de C# |
| `TekiumDB.Vectors` | Búsqueda vectorial (depende de `System.Numerics.Tensors`) |
| `TekiumDB.EntityFrameworkCore` | Proveedor de Entity Framework Core, sólo asíncrono. El único paquete que no es compatible con Native AOT, porque EF Core no lo es |
| `TekiumDB.Caching` | `IDistributedCache` en un archivo local |
| `TekiumDB.DataProtection` | Las claves de Data Protection de ASP.NET Core en la base |
| `TekiumDB.HealthChecks` | El estado de la base en los health checks de la aplicación |
| `TekiumDB.Tool` | `tkdb`, la herramienta de línea de comandos: `dotnet tool install -g TekiumDB.Tool` |

El núcleo no referencia a ninguno de los otros paquetes: sólo se paga por lo que se agrega.

### Desde el código fuente

Para trabajar contra el código fuente, se referencian desde la solución los proyectos de [`src/`](https://github.com/mchinchilla/TekiumDB/tree/main/src), junto con el generador:

```xml
<ItemGroup>
  <ProjectReference Include="../TekiumDB/src/TekiumDB.Core/TekiumDB.Core.csproj" />
  <!-- El generador de código: los paquetes lo llevan dentro; una referencia de proyecto no. -->
  <ProjectReference Include="../TekiumDB/src/TekiumDB.Generators/TekiumDB.Generators.csproj"
                    OutputItemType="Analyzer" ReferenceOutputAssembly="false" />
</ItemGroup>
```

Así lo referencia [`tests/TekiumDB.AotSmoke`](https://github.com/mchinchilla/TekiumDB/blob/main/tests/TekiumDB.AotSmoke/TekiumDB.AotSmoke.csproj).

> [!IMPORTANT]
> Con referencias de proyecto, la referencia al generador es obligatoria: sin ella una clase marcada con `[TkTable]` no recibe serializador y `db.Table<T>()` no compila para ella. En cualquier caso, una clase de tabla tiene que ser `partial` (error `TK0001`).

## La primera base

```csharp
using TekiumDB;

[TkTable("documents")]
public sealed partial class Document
{
    [TkKey]
    public Guid Id { get; set; }

    public string Title { get; set; } = "";

    public string? Summary { get; set; }      // anulable: puede no tener valor

    public DateTimeOffset CreatedAt { get; set; }
}

await using var db = await TekiumDb.OpenAsync(new DbOptions
{
    Path = "app.tkdb",                        // o InMemory = true, para pruebas
    Password = password.AsMemory(),           // opcional: sin contraseña no se cifra
});

var docs = db.Table<Document>();

await using (var tx = await db.BeginWriteAsync())
{
    await docs.InsertAsync(tx, new Document { Id = Guid.CreateVersion7(), Title = "Hello", CreatedAt = DateTimeOffset.UtcNow });
    await tx.CommitAsync();                   // sin commit, salir del scope hace rollback
}

var one = await docs.GetAsync(id);            // null si no existe

await foreach (var doc in docs.ScanAsync())   // en orden de clave
    Process(doc);

await using (var read = db.BeginRead())       // una vista que no cambia aunque otros escriban
{
    var before = await docs.GetAsync(read, id);
}
```

Lo que pasó:

1. El generador de código escribió, al compilar, el serializador de `Document` y una clase `Document.Fields` con un campo por columna. No hay reflexión en tiempo de ejecución, y por eso funciona con Native AOT.
2. `OpenAsync` creó `app.tkdb` (páginas de 8 KiB por defecto). Con contraseña, cada página se cifra con AES-256-GCM.
3. La tabla `documents` no existía: la creó la primera escritura.
4. `CommitAsync` hizo la escritura durable y atómica. Salir del bloque `await using` sin commit la habría deshecho.

## Las reglas de toda la API

- **Asíncrona en todas partes.** Toda operación de E/S devuelve `ValueTask` o `IAsyncEnumerable<T>` y acepta un `CancellationToken`. No hay métodos síncronos salvo `Dispose`. Los métodos síncronos de ADO.NET y de EF Core lanzan en vez de bloquear un hilo.
- **Las transacciones son `IAsyncDisposable`.** Salir del scope sin commit hace rollback. Las transacciones de lectura se cierran siempre: una que queda abierta impide reutilizar sus páginas y el archivo crece (ver [Operación](Operacion#crecimiento-del-archivo)).
- **Un escritor, muchos lectores.** `BeginWriteAsync` espera su turno; los lectores (`BeginRead`) nunca esperan y ven un snapshot inmutable.
- **Un proceso por archivo.** No hay bloqueo entre procesos. La base se abre una vez y se comparte la instancia de `TekiumDb` (se puede usar desde muchos hilos).
- **Una escritura fallida envenena la transacción.** Si una operación falla después de empezar a tocar árboles (o viola una restricción), la transacción sólo puede deshacerse.

## Bases en memoria para pruebas

```csharp
await using var db = await TekiumDb.OpenAsync(new DbOptions { InMemory = true });
```

Todo se comporta igual que con un archivo —cifrado, transacciones, índices— y los datos desaparecen al cerrar la base. Con SQL se usa `Data Source=:memory:`.

## Siguientes pasos

- [Tablas y transacciones](Tablas-y-transacciones) — cada tipo de columna y cómo evolucionan los esquemas.
- [Índices y consultas](Indices-y-consultas) — filtros, índices y planes.
- [SQL y ADO.NET](SQL-y-ADO.NET) — para quien prefiere SQL o ya usa Dapper.
