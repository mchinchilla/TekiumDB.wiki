[English](Operations) · **Español**

# Operación

TekiumDB en producción: backups, integridad, métricas, memoria y disco.

## Backup en caliente

Con la base abierta y en uso:

```csharp
var report = await db.BackupAsync("backup.tkdb");
Console.WriteLine($"Backed up to transaction {report.TransactionId}: {report.EntriesCopied} entries, {report.Bytes} bytes");

// Una base cifrada necesita una contraseña para la copia (o Unencrypted = true, dicho de forma explícita):
await db.BackupAsync("backup.tkdb", new TkBackupOptions { Password = backupPassword });
```

- La copia tiene **exactamente** lo que dejó el último commit al empezar el backup: lo que se escriba mientras tanto no entra, y nada entra a medias.
- Fija un snapshot y copia desde su raíz, reconstruyendo cada árbol con páginas llenas: la copia sale además compactada.
- Lee directamente del archivo, comprobando cada página, sin pasar por la caché, así que no desaloja lo que la aplicación está usando. No bloquea al escritor.
- Mientras corre, las páginas del estado que se copia no se reutilizan: una base con mucha escritura puede crecer durante un backup largo.

Medido sobre un millón de filas con backups corriendo uno tras otro: la mediana del commit durable no cambia (13,0 ms contra 13,1 ms), el p95 sube de 16 a 19 ms porque comparten el disco, y cada backup tarda 0,35 s ([mediciones](https://github.com/mchinchilla/TekiumDB/blob/main/docs/benchmarks/fase-10.2.md)).

## Verificar una base abierta

```csharp
var verification = await db.VerifyAsync();
if (!verification.IsHealthy)
    foreach (var finding in verification.Findings)
        log.Error(finding.Message);
```

`VerifyAsync` fija un snapshot y lee cada página en uso **del archivo** (no de la caché), comprobando su suma de verificación (o su etiqueta de autenticación), que cada árbol esté bien formado y que la lista de páginas libres no ofrezca una página en uso. Encuentra una página dañada aunque la aplicación tenga una copia buena en memoria, y no bloquea al escritor. Su costo crece con el archivo: para correrlo de vez en cuando.

Para un archivo cerrado, [`tkdb check`](CLI-tkdb) o `TkInspector.InspectAsync`.

## Métricas

Con `Diagnostics = true`, la base publica contadores por un `Meter` llamado `Tekium.Embedded` (`TekiumDb.MeterName`), que lee OpenTelemetry, `dotnet-counters` o cualquier `MeterListener`:

| Instrumento | Qué dice |
| --- | --- |
| `tekium.cache.hits`, `tekium.cache.misses` | Páginas encontradas en la caché, y leídas del archivo |
| `tekium.commit.pages`, `tekium.commit.duration` | Páginas escritas y tiempo de cada commit |
| `tekium.snapshots.live`, `tekium.snapshots.oldest_age` | Lectores con un estado retenido, y la edad del más viejo: lo que impide reutilizar espacio |
| `tekium.tree.depth` | Niveles de cada tabla e índice |

Cada medición lleva una etiqueta `tekium.db`: la ruta del archivo, `memory`, o `DiagnosticsName` si se define, para distinguir varias bases.

```bash
dotnet-counters monitor --process-id <pid> --counters Tekium.Embedded
```

Sin la opción no se crea ningún `Meter` y no se cuenta ni se mide el tiempo de nada: medido, una lectura puntual tarda lo mismo ([mediciones](https://github.com/mchinchilla/TekiumDB/blob/main/docs/benchmarks/fase-10.4.md)).

## Health checks

`db.IsOpen` y `db.AcceptsWrites` no cuestan nada. `AcceptsWrites` pasa a falso si el resultado de un commit quedó incierto (un error de disco al escribir el registro del commit): la base rechaza entonces las escrituras hasta que se reabre. El [adaptador de health check](Adaptadores-ASP.NET-Core) informa las dos cosas, y opcionalmente corre `VerifyAsync`.

## Crecimiento del archivo

Copy-on-write nunca modifica una página confirmada: una escritura produce páginas nuevas y las viejas van a la free-list **cuando ningún lector las necesita**. Lo que mantiene vivas las páginas viejas, y por eso hace crecer el archivo:

| Causa | Qué hacer |
| --- | --- |
| Una transacción de lectura que se deja abierta | Cerrar pronto cada `BeginRead()` / `AsOfAsync()`. Vigilar `tekium.snapshots.oldest_age` |
| `ChangeRetention` | Los commits pasados se conservan a propósito: el archivo es más grande en proporción al horizonte |
| Un backup largo con mucha escritura | Pasajero |

En una carga medida (100 000 filas tras 100 000 actualizaciones al azar), el archivo ocupaba 1,16× los datos (contra 1,22× de SQLite), pero **84×** con un lector abierto todo el tiempo ([mediciones](https://github.com/mchinchilla/TekiumDB/blob/main/docs/benchmarks/fase-4.md)).

El archivo **no se achica solo**. Para recuperar el espacio, se compacta con la base cerrada: `tkdb compact app.tkdb -o compact.tkdb` (o `TkMaintenance.CompactAsync`), y después se intercambian los archivos.

El archivo crece por tramos, no página por página: duplicándose hasta 64 MiB, y después de 64 MiB en 64 MiB.

## Caché

`CacheSizeMb` (256 por defecto) acota la caché de páginas. Las páginas en caché son buffers del pool; una lectura puntual que acierta en la caché no asigna memoria. `tekium.cache.misses` sirve para dimensionarla.

## Tamaño de página

`PageSize` (4096, 8192 por defecto, 16384 o 32768) se fija al crear el archivo. Las páginas más grandes dan árboles menos profundos y admiten claves de índice más largas (1/16 de página) y valores en línea más largos (1/4 de página); las más pequeñas escriben menos bytes por commit. 8 KiB es un buen valor por defecto.

## Compresión

`Compression = true` (Zstandard, `CompressionLevel` 3 por defecto) se decide al crear el archivo. Comprime cada página antes de protegerla, y reduce 3,3× los bytes escritos y cifrados, pero **no el tamaño del archivo**, porque cada página conserva su casilla. Por eso está apagada por defecto ([mediciones](https://github.com/mchinchilla/TekiumDB/blob/main/docs/benchmarks/fase-5.5.md)).

## Durabilidad y caídas

Un commit escribe las páginas nuevas, vacía, escribe el registro de raíz alterno y vacía otra vez. Tras una caída o un corte de energía, la base abre en el último commit completo, sin fase de recuperación ni WAL que reproducir. Una transacción grande puede escribir páginas terminadas al archivo antes del commit; si nunca confirma, ese espacio simplemente vuelve a usarse.
