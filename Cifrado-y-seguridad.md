[English](Encryption-and-Security) · **Español**

# Cifrado y seguridad

## Activarlo

```csharp
char[] password = ReadPassword();
await using var db = await TekiumDb.OpenAsync(new DbOptions
{
    Path = "app.tkdb",
    Password = password,          // ReadOnlyMemory<char>
});
Array.Clear(password);            // el motor no la guarda
```

- El cifrado se decide al **crear** el archivo: una base creada con contraseña está cifrada, una creada sin ella no.
- Abrir un archivo cifrado sin contraseña, o uno sin cifrar con contraseña, falla con una `CryptographicException` que dice cuál de los dos casos es.
- La contraseña se usa para derivar una clave y no se guarda. Conviene pasar un `char[]` para poder borrarlo después.
- Una contraseña equivocada falla limpiamente al abrir (`CryptographicException`). Una contraseña equivocada y un sobre de clave dañado no se distinguen, a propósito.
- `db.IsEncrypted` dice qué clase de archivo se abrió.

## Cambiar la contraseña

```csharp
await db.ChangePasswordAsync(newPassword.AsMemory());     // con la base abierta
```

O, con el archivo cerrado: `tkdb passwd app.tkdb --password-env OLD --new-password-env NEW`. En los dos casos sólo se reescribe la cabecera: es instantáneo, sea cual sea el tamaño del archivo.

Para dar a una copia otra contraseña, o ninguna, o una clave de archivo nueva, están `tkdb compact` / `tkdb repair` (ver [CLI tkdb](CLI-tkdb)) o `BackupAsync` con `TkBackupOptions.Password`.

## Cómo funciona

```
contraseña ──Argon2id(salt, 64 MiB, 3 pasadas, 4 carriles)──► clave maestra
clave maestra ──AES-256-GCM──► desenvuelve la clave de archivo aleatoria de 32 bytes guardada en la cabecera
clave de archivo ──AES-256-GCM, nonce = número de página ‖ id de transacción──► cada página
```

| Pieza | Detalle |
| --- | --- |
| Cifrado de página | AES-256-GCM por página, con `AesGcm` de .NET (AES por hardware donde lo hay). La etiqueta de 16 bytes ocupa el pie de la página |
| Integridad | La etiqueta GCM **es** la suma de verificación: leer una página la verifica en la misma operación que la descifra. Se detectan tanto la corrupción como la manipulación |
| Cabecera de página | 16 bytes en claro pero autenticados (son los datos asociados) |
| Nonce | El número de página seguido del id de la transacción que escribió la página. Copy-on-write nunca escribe el mismo número de página dos veces en una transacción, y los ids de transacción nunca se reutilizan (se reservan de forma durable antes de usarlos), así que un nonce nunca se repite bajo una misma clave |
| Derivación de clave | Argon2id, implementado en C# y validado contra los vectores de prueba de RFC 9106. Costo por defecto: 64 MiB, 3 iteraciones, 4 carriles |
| Envoltura de la clave | La contraseña nunca cifra datos: deriva una clave maestra que envuelve una clave de archivo aleatoria. La envoltura autentica los primeros campos de la cabecera (formato, tamaño de página, banderas, sal, parámetros de derivación): alterar cualquiera de ellos invalida la contraseña |
| Clave en memoria | No la expone ninguna propiedad pública ni se registra en logs. Las copias intermedias (bytes de la contraseña, clave maestra, clave de archivo desenvuelta) se borran con `CryptographicOperations.ZeroMemory` en cuanto se usan |
| Archivos sin cifrar | Cada página lleva igualmente una suma de verificación XxHash3: la corrupción siempre se detecta al leer |

Toda la criptografía es la de .NET (`AesGcm`, `HKDF`, `HMACSHA256`), salvo Argon2id y BLAKE2b, que .NET no trae. Esos viven en `Security/` y se prueban contra vectores de referencia.

## Lo que queda en claro

Conviene saber qué puede ver un atacante que tenga el archivo:

- Las dos **páginas meta** del principio del archivo: versión de formato, tamaño de página, banderas (cifrado, comprimido), la sal y los parámetros de Argon2id, la clave envuelta, y los registros de raíz (autenticados con un MAC con clave, pero legibles).
- La **cabecera de 16 bytes de cada página**: su tipo (hoja, interna, overflow, free-list…), su número y el id de la transacción que la escribió.
- El **tamaño del archivo** y, con él, aproximadamente el tamaño de la base.

El contenido de las filas, las claves, los nombres de tablas y columnas, y las entradas de los índices están todos cifrados.

## Contra qué no protege

- **Devolver una página a una versión anterior.** Reemplazar una página por una *versión más vieja de la misma página* tomada de una copia anterior del archivo no lo detecta la página misma. Los respaldos del archivo se protegen en consecuencia.
- **Un proceso comprometido.** Mientras la base está abierta, la clave está en la memoria del proceso.
- **Análisis de tráfico.** Qué páginas cambian y con qué frecuencia lo ve quien pueda observar el archivo a lo largo del tiempo.

## Backups de bases cifradas

Una base cifrada **nunca se respalda sin cifrar por omisión**:

```csharp
await db.BackupAsync("backup.tkdb", new TkBackupOptions { Password = backupPassword });   // obligatorio si está cifrada
await db.BackupAsync("plain.tkdb", new TkBackupOptions { Unencrypted = true });          // sólo si se pide
```

Respaldar una base cifrada sin `Password` y sin `Unencrypted = true` es un error.

## Procedimientos almacenados

Un archivo de base puede contener código (procedimientos PL/Tk). Nada de eso corre si la aplicación no abre la base con `AllowStoredProcedures = true`, así que abrir un archivo de origen no confiable no ejecuta nada. Ver [Rutinas y procedimientos almacenados](Rutinas-y-procedimientos-almacenados#seguridad).
