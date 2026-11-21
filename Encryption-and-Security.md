**English** · [Español](Cifrado-y-seguridad)

# Encryption and Security

## Turning it on

```csharp
char[] password = ReadPassword();
await using var db = await TekiumDb.OpenAsync(new DbOptions
{
    Path = "app.tkdb",
    Password = password,          // ReadOnlyMemory<char>
});
Array.Clear(password);            // the engine does not keep it
```

- Encryption is decided when the file is **created**: a database created with a password is encrypted, one created without is not.
- Opening an encrypted file without a password, or an unencrypted one with a password, fails with a `CryptographicException` that says which.
- The password is used to derive a key and is not kept. Pass a `char[]` so that you can wipe it afterwards.
- A wrong password fails cleanly when opening (`CryptographicException`). A wrong password and a damaged key envelope are indistinguishable, by design.
- `db.IsEncrypted` tells you which kind of file you opened.

## Changing the password

```csharp
await db.ChangePasswordAsync(newPassword.AsMemory());     // with the database open
```

Or, with the file closed: `tkdb passwd app.tkdb --password-env OLD --new-password-env NEW`. Either way only the header is rewritten: it is instant, whatever the size of the file.

To give a copy a different password, or none, or a fresh file key, use `tkdb compact` / `tkdb repair` (see [tkdb CLI](tkdb-CLI)) or `BackupAsync` with `TkBackupOptions.Password`.

## How it works

```
password ──Argon2id(salt, 64 MiB, 3 passes, 4 lanes)──► master key
master key ──AES-256-GCM──► unwraps the random 32-byte file key stored in the header
file key ──AES-256-GCM, nonce = page number ‖ transaction id──► every page
```

| Piece | Detail |
| --- | --- |
| Page cipher | AES-256-GCM per page, with .NET's `AesGcm` (hardware AES where available). The 16-byte tag fills the page trailer |
| Integrity | The GCM tag **is** the checksum: reading a page verifies it in the same operation that decrypts it. Corruption and tampering are both detected |
| Page header | 16 bytes in the clear but authenticated (it is the associated data) |
| Nonce | The page number followed by the id of the transaction that wrote the page. Copy-on-write never writes the same page number twice in one transaction, and transaction ids are never reused (they are reserved durably before use), so a nonce never repeats under one key |
| Key derivation | Argon2id, implemented in C# and validated against the RFC 9106 test vectors. Default cost: 64 MiB, 3 iterations, 4 lanes |
| Key wrap | The password never encrypts data: it derives a master key that wraps a random file key. The wrap authenticates the leading header fields (format, page size, flags, salt, derivation parameters): altering any of them invalidates the password |
| Key in memory | Not exposed by any public property, not logged. Intermediate copies (password bytes, master key, unwrapped file key) are wiped with `CryptographicOperations.ZeroMemory` as soon as they are used |
| Unencrypted files | Every page still carries an XxHash3 checksum: corruption is always detected on read |

All cryptography is .NET's own (`AesGcm`, `HKDF`, `HMACSHA256`), except Argon2id and BLAKE2b, which .NET does not ship. Those live in `Security/` and are tested against reference vectors.

## What stays in the clear

Be aware of what an attacker with the file can see:

- The two **meta pages** at the start of the file: format version, page size, flags (encrypted, compressed), the salt and Argon2id parameters, the wrapped key, and the root records (authenticated with a keyed MAC, but readable).
- The **16-byte header of every page**: its type (leaf, internal, overflow, free list…), its number and the id of the transaction that wrote it.
- The **size of the file**, and therefore roughly the size of the database.

Row contents, keys, table and column names, and index entries are all encrypted.

## What it does not protect against

- **Rolling a page back.** Replacing a page with an *older version of the same page* from an earlier copy of the file is not detected by the page itself. Protect backups of the file accordingly.
- **A compromised process.** While the database is open, the key is in the process's memory.
- **Traffic analysis.** Which pages change and how often is visible to someone who can watch the file over time.

## Backups of encrypted databases

An encrypted database is **never backed up unencrypted by default**:

```csharp
await db.BackupAsync("backup.tkdb", new TkBackupOptions { Password = backupPassword });   // required if encrypted
await db.BackupAsync("plain.tkdb", new TkBackupOptions { Unencrypted = true });          // only if you say so
```

Backing up an encrypted database with no `Password` and without `Unencrypted = true` is an error.

## Stored procedures

A database file can contain code (PL/Tk procedures). None of it runs unless the application opens the database with `AllowStoredProcedures = true`, so opening a file from an untrusted source does not execute anything. See [Routines and Stored Procedures](Routines-and-Stored-Procedures#safety).
