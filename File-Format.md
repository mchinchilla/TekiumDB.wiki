**English** · [Español](Formato-de-archivo)

# File Format

> [!WARNING]
> The format is **not stable** yet: it may still change between `0.1.x` versions. This page describes format version **2**. All integers are **little-endian**, written with `BinaryPrimitives`; UUIDs are big-endian.

A `.tkdb` file is a sequence of fixed-size pages (4, 8, 16 or 32 KiB, chosen at creation). Page `n` starts at byte `n × pageSize`.

## Meta pages (pages 0 and 1)

The first two pages are the header. They are **never encrypted**: the key derivation parameters must be readable before there is a key. Both start with the same fixed fields; records that change are written alternately to one and the other, so a torn write cannot reach the copy the database would fall back to. Only the first 512 bytes of each hold fields; the rest are reserved zeros.

| Offset | Size | Field |
| ---: | ---: | --- |
| 0 | 8 | Magic |
| 8 | 2 | Format version (`u16`); a build reads only its own version and refuses any other |
| 10 | 2 | Page size (`u16`) |
| 12 | 4 | Flags (`u32`): bit 0 encrypted, bit 1 compressed. Unknown bits are refused |
| 16 | 16 | Key derivation salt |
| 32 | 12 | Argon2id memory in KiB, iterations, lanes (`u32` each) |
| 44 | 2 | Root slot count (2) |
| 46 | 18 | Reserved (zeros) |
| 64 | 48 | The root slot stored in this page |
| 112 | 16 | Reserved (zeros) |
| 128 | 60 | Wrapped file key: nonce 12, ciphertext 32, tag 16 |
| 188 | 12 | Reserved (zeros) |
| 200 | 24 | Transaction id reservation: highest id that may have been used (`u64`), check 16 |
| 224 | 288 | Reserved (zeros) |

The wrapped key is AES-256-GCM with the first 48 bytes of the header (format, page size, flags, salt, derivation parameters) as associated data: altering any of them makes the password fail.

### Root slot (48 bytes)

| Offset | Size | Field |
| ---: | ---: | --- |
| 0 | 4 | Root page of the catalog (`u32`) |
| 4 | 4 | Page count of the file (`u32`) |
| 8 | 8 | Transaction id (`u64`) |
| 16 | 4 | Free-list head (`u32`) |
| 20 | 12 | Reserved |
| 32 | 16 | Check |

Slot 0 lives in page 0, slot 1 in page 1. A commit writes the slot that is not current. On open, the newest slot that passes its check wins. The check of a slot or of the id reservation is an XxHash3 without encryption, and a keyed MAC with it.

## Every other page

| Offset | Size | Field |
| ---: | ---: | --- |
| 0 | 1 | Page type |
| 4 | 4 | Page number (`u32`): a page read from the wrong position is detected |
| 8 | 8 | Id of the transaction that wrote it (`u64`) |
| 16 | … | Payload |
| −16 | 16 | Trailer |

The 16-byte header is always in the clear. The trailer depends on the mode:

| Mode | Payload | Trailer |
| --- | --- | --- |
| Unencrypted | As is | XxHash3 (8 bytes) of everything before the trailer, then 8 reserved |
| Encrypted | AES-256-GCM ciphertext | The 16-byte GCM tag. The header is the associated data; the nonce is bytes 4–15 of the header (page number ‖ transaction id) |
| Compressed | Zstandard-compressed before being protected | As above. In memory a page is identical whether or not it was compressed |

### Page types

| Value | Type |
| ---: | --- |
| 1 | B+Tree leaf |
| 2 | B+Tree internal node |
| 3 | Free-list trunk |
| 4 | Free-list directory |
| 5 | Overflow (part of a large value) |
| 6 | Sort run: scratch space of a transaction sorting more than fits in memory. Never reachable from a committed state |

There is no page type for the catalog, indexes, zone maps or vectors: they are all B+Trees.

## The catalog

The catalog is a B+Tree whose root is in the root slot. Its keys begin with a one-byte prefix:

| Prefix | Entry |
| ---: | --- |
| 1 | Table (its tree) |
| 2 | Schema versions of a table |
| 3 | Index definition (`IndexDefinition.Encoded`) and its tree |
| 4 | Constraints of a table (`ConstraintSet`: `CHECK` and `FOREIGN KEY`) |
| 5 | Referrers: which tables refer to this one |
| 6 | History of commits (change feed and time travel) |
| 7 | Vector index header (`HnswHeader`: roots of its four trees) |
| 8 | View (the text of its query) |
| 9 | Stored procedure (its compiled `PlProgram`) |

`UNIQUE` is not a catalog entry: it is a byte of its index's definition.

## Rows

A row value is: the **schema version** (one byte), a **null map**, then the **values** of the columns of that version. Column types are the [`TkColumnType`](Reference#column-types) numbers, which are never renumbered. A value too large for a quarter of a page lives in an overflow chain, and the leaf stores an 8-byte reference (length and first page) with an overflow mark.

`json` columns store the UTF-8 text; `jsonb` stores the binary form of `JsonBinary` (sorted unique keys, one exact form per number, offsets to read a path without parsing), which `JsonBinary.Verify` checks entirely before use.

## Key encoding

`TkKeyWriter` encodes each value so that:

1. **comparing the bytes compares the values** (for all 21 orderable types, tested against `CompareTo`), and
2. **no encoded value is a prefix of another**, so several columns in a row sort as the tuple.

Index entries are `encoded indexed values ‖ encoded primary key`, and the entry's value records where the key starts. JSON documents have no order and are never encoded as keys (a value at a path is).

## Compatibility rules

These are format, and changing any of them requires a new format version:

- the header and page layouts above;
- the `PageType` and `TkColumnType` numbers;
- the row layout (version, null map, values) and the catalog keys;
- the key encoding;
- the index definition bytes, the constraint set, the HNSW header and records;
- the `PlProgram` layout and `PlOp` numbers.

The `json`/`jsonb` types were added without raising the version: a build from before them treats a table with JSON as damaged.
