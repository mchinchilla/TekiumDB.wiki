**English** · [Español](CLI-tkdb)

# tkdb CLI

`tkdb` is a command-line tool for **closed** `.tkdb` files. It reads without trusting the file — a damaged header copy, a bad root record or an unreadable page is reported, not thrown — and none of its commands changes the file it is given, except `passwd`.

It is a .NET tool, [`TekiumDB.Tool`](https://www.nuget.org/packages/TekiumDB.Tool):

```bash
dotnet tool install -g TekiumDB.Tool
tkdb check app.tkdb
```

From the repository: `dotnet run --project src/TekiumDB.Cli -- check app.tkdb`.

## Commands

As `tkdb --help` prints them:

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

| Command | What it does |
| --- | --- |
| `info` | Prints the header: format version, page size, encryption, compression, both root records. Never asks for a password |
| `check` | Checks both copies of the header, both root records, every page in use (its checksum or its encryption tag, and that each tree is well formed) and the free-page list. Names every damaged page and the table or index it belongs to. Reads files the engine refuses to open |
| `compact` | Rebuilds every tree with full pages in a new file. Refuses if the file is damaged |
| `repair` | Like `compact`, but copies what can be read and says what it left out (below) |
| `passwd` | Rewrites only the header of an encrypted file with a new password |

## Passwords

Never on the command line itself, where they would end up in the shell history and the process list:

| Option | Source |
| --- | --- |
| `--password-env <VARIABLE>` | An environment variable |
| `--password-file <path>` | The first line of a file |
| `--password-stdin` | The first line of standard input |
| `--new-password-env <VARIABLE>`, `--new-password-file <path>` | The new password, for `compact`, `repair` and `passwd` |
| `--no-password` | `compact` and `repair` only: the copy is not encrypted |

`compact` and `repair` always give the copy a **new file key**, even with the same password.

```bash
export TKDB_PASSWORD='…'
tkdb check app.tkdb --password-env TKDB_PASSWORD
tkdb compact app.tkdb -o compact.tkdb --password-env TKDB_PASSWORD
tkdb passwd app.tkdb --password-env OLD --new-password-env NEW
```

## Exit codes

| Code | Meaning |
| --- | --- |
| `0` | Nothing wrong |
| `1` | The file has problems |
| `2` | The command could not run (bad arguments, wrong password, I/O error) |

## A real example

A test file in which one byte of page 57 was changed:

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

## What `repair` leaves out

`repair` only copies what it can guarantee:

- **Rows** in damaged pages are lost; the rest of the table is copied.
- A **damaged index**, or any index of a table that lost rows, is not copied. The engine notices the missing index and the first write to that table builds it again.
- A **vector index** with any damage is left out entirely: rebuild it from your rows.
- The **change feed history** is not copied (neither by `compact`).

Every left-out item is listed in the output.

## The same from code

```csharp
TkInspection inspection = await TkInspector.InspectAsync("app.tkdb", password);
TkCopyReport compacted = await TkMaintenance.CompactAsync("app.tkdb", "compact.tkdb", options);
TkCopyReport repaired  = await TkMaintenance.RepairAsync("damaged.tkdb", "recovered.tkdb", options);
```

For a database that is **open**, use `db.VerifyAsync()` and `db.BackupAsync()` instead (see [Operations](Operations)). [Measurements and details](https://github.com/mchinchilla/TekiumDB/blob/main/docs/benchmarks/fase-10.md) (in Spanish).
