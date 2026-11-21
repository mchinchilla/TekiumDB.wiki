[English](tkdb-CLI) · **Español**

# CLI tkdb

`tkdb` es una herramienta de línea de comandos para archivos `.tkdb` **cerrados**. Lee sin confiar en el archivo (una copia de la cabecera dañada, un registro de raíz malo o una página ilegible se informan, no lanzan) y ninguno de sus comandos cambia el archivo que recibe, salvo `passwd`.

Es una herramienta de .NET, [`TekiumDB.Tool`](https://www.nuget.org/packages/TekiumDB.Tool):

```bash
dotnet tool install -g TekiumDB.Tool
tkdb check app.tkdb
```

Desde el repositorio: `dotnet run --project src/TekiumDB.Cli -- check app.tkdb`.

## Comandos

Tal como los imprime `tkdb --help`:

```
tkdb info    <file>                    What the header says. Needs no password.
tkdb check   <file> [password]         Reads every page and reports what is wrong, without opening the database.
tkdb compact <file> -o <new file> [password] [new password]
                                       Writes a copy without the space past changes left behind.
tkdb repair  <file> -o <new file> [password] [new password]
                                       Writes a copy with everything that can still be read.
tkdb passwd  <file> [password] <new password>
                                       Changes the password of an encrypted file, in place.
```

| Comando | Qué hace |
| --- | --- |
| `info` | Muestra la cabecera: versión de formato, tamaño de página, cifrado, compresión, los dos registros de raíz. Nunca pide contraseña |
| `check` | Revisa las dos copias de la cabecera, los dos registros de raíz, cada página en uso (su suma de verificación o su etiqueta de cifrado, y que cada árbol esté bien formado) y la lista de páginas libres. Nombra cada página dañada y la tabla o el índice al que pertenece. Lee archivos que el motor se niega a abrir |
| `compact` | Reconstruye cada árbol con sus páginas llenas en un archivo nuevo. Se niega si el archivo está dañado |
| `repair` | Como `compact`, pero copia lo que se puede leer y dice qué dejó fuera (ver abajo) |
| `passwd` | Reescribe sólo la cabecera de un archivo cifrado con una contraseña nueva |

## Contraseñas

Nunca en la propia línea de comandos, donde acabarían en el historial del shell y en la lista de procesos:

| Opción | De dónde sale |
| --- | --- |
| `--password-env <VARIABLE>` | Una variable de entorno |
| `--password-file <path>` | La primera línea de un archivo |
| `--password-stdin` | La primera línea de la entrada estándar |
| `--new-password-env <VARIABLE>`, `--new-password-file <path>` | La contraseña nueva, para `compact`, `repair` y `passwd` |
| `--no-password` | Sólo `compact` y `repair`: la copia no se cifra |

`compact` y `repair` siempre le dan a la copia una **clave de archivo nueva**, aun con la misma contraseña.

```bash
export TKDB_PASSWORD='…'
tkdb check app.tkdb --password-env TKDB_PASSWORD
tkdb compact app.tkdb -o compact.tkdb --password-env TKDB_PASSWORD
tkdb passwd app.tkdb --password-env OLD --new-password-env NEW
```

## Códigos de salida

| Código | Significado |
| --- | --- |
| `0` | Nada mal |
| `1` | El archivo tiene problemas |
| `2` | El comando no pudo correr (argumentos inválidos, contraseña equivocada, error de E/S) |

## Un ejemplo real

Un archivo de prueba al que se le cambió un byte de la página 57:

```
$ tkdb check app.tkdb
app.tkdb: 4194304 bytes
Format version 2, pages of 8192 bytes, not encrypted
Root slot 0: transaction 2, 318 pages, root page 315
Root slot 1 (current): transaction 3, 443 pages, root page 440

Pages in use: 191; free: 247
  catalog: 7 entries in 1 pages
  table tickets: 5000 entries in 81 pages
  index tickets.Due: 5000 entries in 12 pages
  index tickets.Owner: 4717 entries in 24 pages, 1 DAMAGED
  index tickets.Owner_Priority: 5000 entries in 26 pages
  index tickets.TitleLower: 5000 entries in 32 pages
  index tickets.open: 5000 entries in 14 pages

ERROR: Page 57 of index tickets.Owner cannot be read: Page 57 failed its checksum: the file is corrupt.

The file has problems.

$ tkdb repair app.tkdb -o recovered.tkdb
25000 entries copied to recovered.tkdb
4194304 bytes became 1359872
Left out: index tickets.Owner

ERROR: Page 57 of index tickets.Owner cannot be read: Page 57 failed its checksum: the file is corrupt.
```

## Lo que `repair` deja fuera

`repair` sólo copia lo que puede garantizar:

- Las **filas** de las páginas dañadas se pierden; el resto de la tabla se copia.
- Un **índice dañado**, o cualquier índice de una tabla que perdió filas, no se copia. El motor nota que falta el índice y la primera escritura en esa tabla lo vuelve a construir.
- Un **índice vectorial** con cualquier daño se deja fuera entero: se reconstruye a partir de las filas.
- El **historial del change feed** no se copia (tampoco con `compact`).

Cada cosa que se deja fuera aparece en la salida.

## Lo mismo desde código

```csharp
TkInspection inspection = await TkInspector.InspectAsync("app.tkdb", password);
TkCopyReport compacted = await TkMaintenance.CompactAsync("app.tkdb", "compact.tkdb", options);
TkCopyReport repaired  = await TkMaintenance.RepairAsync("damaged.tkdb", "recovered.tkdb", options);
```

Para una base **abierta**, en cambio, `db.VerifyAsync()` y `db.BackupAsync()` (ver [Operación](Operacion)). [Mediciones y detalle](https://github.com/mchinchilla/TekiumDB/blob/main/docs/benchmarks/fase-10.md).
