[English](ASP.NET-Core-Adapters) · **Español**

# Adaptadores para ASP.NET Core

Tres paquetes pequeños, cada uno sólo con la dependencia a la que se adapta. El núcleo no gana ninguna. Cada uno usa sólo la API pública del núcleo.

```csharp
await using var db = await TekiumDb.OpenAsync(new DbOptions { Path = "app.tkdb", Password = password.AsMemory() });
var keys = await TkXmlRepository.CreateAsync(db);                       // Tekium.Embedded.DataProtection

builder.Services.AddTekiumDistributedCache(_ => db);                    // Tekium.Embedded.Caching
builder.Services.AddDataProtection().PersistKeysToTekiumDb(keys);
builder.Services.AddHealthChecks().AddTekiumDb(_ => db);                // Tekium.Embedded.HealthChecks
```

La base se abre **una vez** y se comparte: varios adaptadores y las tablas propias de la aplicación pueden vivir en el mismo archivo.

## Caché distribuida: `Tekium.Embedded.Caching`

`TkDistributedCache` es un `IDistributedCache` que sobrevive a los reinicios, sin servidor. Vencimiento absoluto y deslizante.

```csharp
builder.Services.AddTekiumDistributedCache(_ => db, options =>
{
    options.ExpiredItemsDeletionInterval = TimeSpan.FromMinutes(30);
    options.SlidingRenewalThreshold = 0.1;
});
```

| `TkCacheOptions` | Por defecto | Significado |
| --- | --- | --- |
| `ExpiredItemsDeletionInterval` | 30 min | Cada cuánto se borran las entradas vencidas. No hay hilo en segundo plano: el borrado ocurre dentro de un `SetAsync` cuando pasó ese tiempo desde el último |
| `SlidingRenewalThreshold` | 0.1 | Qué parte de una ventana deslizante tiene que haber pasado para que una lectura la renueve. Renovar es un commit durable; con 0, cada lectura de una entrada deslizante es uno. Con 0.1 una entrada vive entre el 90 % y el 100 % de su ventana después de su última lectura |
| `TimeProvider` | `TimeProvider.System` | De dónde sale la hora (útil en pruebas) |

Conviene saber:

- Sólo funcionan los métodos `…Async`; los síncronos lanzan `NotSupportedException`, porque TekiumDB no hace E/S síncrona.
- Cada `SetAsync` es un commit durable.
- Una entrada vencida nunca se devuelve, se haya borrado ya o no.

## Claves de Data Protection: `Tekium.Embedded.DataProtection`

`TkXmlRepository` guarda el anillo de claves de Data Protection de ASP.NET Core en la base: cifrado en reposo si la base lo está.

```csharp
var keys = await TkXmlRepository.CreateAsync(db);
builder.Services.AddDataProtection().PersistKeysToTekiumDb(keys);

// Al apagar, o en una prueba, para asegurarse de que la última clave llegó al archivo:
await keys.FlushAsync();
```

La interfaz `IXmlRepository` de Data Protection es síncrona. En vez de bloquear un hilo en E/S, el repositorio lee todas las claves una vez en `CreateAsync` y las sirve desde memoria, y escribe una clave nueva al archivo justo después de guardarse, encadenando cada escritura a la anterior.

> [!WARNING]
> Si el proceso muere en los milisegundos que pasan entre que se crea una clave nueva y que se escribe, esa clave se pierde (Data Protection crea otra). Esa ventana fue una decisión de diseño explícita. `FlushAsync` espera las escrituras pendientes e informa si alguna falló.

## Health checks: `Tekium.Embedded.HealthChecks`

```csharp
builder.Services.AddHealthChecks()
    .AddTekiumDb(_ => db);                                         // rápido: sin E/S

builder.Services.AddHealthChecks()
    .AddTekiumDb(_ => db, name: "tekiumdb-verify", configure: o => o.Verify = true);   // a fondo
```

| | |
| --- | --- |
| Por defecto | Sano cuando la base está abierta y acepta escrituras (`IsOpen`, `AcceptsWrites`). Sin E/S |
| `Verify = true` | Además corre [`VerifyAsync`](Operacion#verificar-una-base-abierta): el daño es *Unhealthy*, las advertencias *Degraded*. Su costo crece con el archivo, así que es para correrlo de vez en cuando, no cada pocos segundos |
| `MaxReportedFindings` | Cuántos hallazgos entran en el informe (5 por defecto) |

`AcceptsWrites` pasa a falso después de un commit cuyo resultado es incierto (un error de disco al escribir el registro del commit); hay que reabrir la base. Es la situación que el chequeo rápido existe para detectar.
