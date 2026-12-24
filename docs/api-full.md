
# Documentation

Namespaces: [main](#main)

---

# main

## Enums for 'main'

```js
// Compression algorithm used when writing ZIP entries with `Options.compress` enabled.
+ enum Compression { deflate, zstd }
// What an archive entry is.
+ enum EntryKind { file, directory, symlink, hardlink, fifo, other }
// Archive container format.
+ enum Format { zip, tar, tar_gz, tar_zst }
// What extraction does when a destination file already exists.
+ enum Overwrite { replace, skip, error }
```

### Compression

Compression algorithm used when writing ZIP entries with `Options.compress` enabled.

### EntryKind

What an archive entry is.

### Format

Archive container format.

### Overwrite

What extraction does when a destination file already exists.

## Functions for 'main'

```js
// Creates an archive at `path` with everything below the directory `dir`, named relative to it (optionally after `prefix`).
+ fn create(path: String, dir: String, options: Options (Options{}), filter: ?local fn(String)(bool) (null), prefix: String ("")) void !Error
// Detects the archive format from `data` by magic bytes, TAR header checksum, or trailing ZIP EOCD record (for self-extracting / prefixed ZIP archives).
+ fn detect(data: local &[u8]) ?Format
// Detects the archive format of the file at `path` by inspecting its leading bytes (and trailing bytes for self-extracting / prefixed ZIP archives).
+ fn detect_file(path: String) ?Format !Error
// Extracts the ZIP or TAR archive at `path` into the directory `dir`, which is created when missing.
+ fn extract(path: String, dir: String, options: ExtractOptions (ExtractOptions{})) void !Error
// Extracts an in-memory ZIP or TAR archive into the directory `dir`, which is created when missing. Format is recognized by its contents, matching `extract`.
+ fn extract_bytes(data: &[u8], dir: String, options: ExtractOptions (ExtractOptions{})) void !Error
// Detects the archive format from a file path's extension (`.zip`, `.tar`, `.tar.gz`, `.tgz`, `.tar.zst`, `.tzst`), case-insensitively. Returns `null` for other extensions.
+ fn format_from_path(path: local &[u8]) ?Format
// Returns whether an archive path matches `pattern` (using `/` separators).
+ fn glob_match(pattern: local &[u8], path: local &[u8]) bool
// Lists all entries in the ZIP or TAR archive at `path`.
+ fn list(path: String) Array[Entry] !Error
// Lists all entries in an in-memory ZIP or TAR archive. Format is recognized by its contents, matching `list`.
+ fn list_bytes(data: &[u8]) Array[Entry] !Error
```

### create

Creates an archive at `path` with everything below the directory `dir`, named relative to
it (optionally after `prefix`).

The format follows the extension: `.zip`, `.tar`, `.tar.gz` / `.tgz` for a gzip-compressed
TAR, or `.tar.zst` / `.tzst` for a Zstandard-compressed TAR. Throws `unsupported` for any
other extension. Optional `options`, `filter`, and `prefix` are forwarded to `Writer.add_tree`.

### detect

Detects the archive format from `data` by magic bytes, TAR header checksum, or trailing
ZIP EOCD record (for self-extracting / prefixed ZIP archives).

Returns `null` when the bytes do not match a supported format.

### detect_file

Detects the archive format of the file at `path` by inspecting its leading bytes (and
trailing bytes for self-extracting / prefixed ZIP archives).

Returns `null` when the file does not match a supported format.

### extract

Extracts the ZIP or TAR archive at `path` into the directory `dir`, which is created when
missing.

The format is recognized by its contents (including self-extracting / prefixed ZIP
archives, TAR, `.tar.gz`, and `.tar.zst`). Throws `unsafe_path` for an entry that would
end up outside `dir`: an absolute name, a `..` component, a symlink or hard link that
points out of `dir`, or a path through a symlink. A ZIP archive is checked before anything
is written; a TAR archive is read as a stream, so the entries before an unsafe one are
already written.

Files get their mode without setuid, setgid, sticky and group or other write bits, and
always owner read and write. See `ExtractOptions` for limits, `preserve_permissions`,
`preserve_mtime`, `strip_components`, `overwrite`, link policies, globs, and filtering.

### extract_bytes

Extracts an in-memory ZIP or TAR archive into the directory `dir`, which is created when
missing. Format is recognized by its contents, matching `extract`.

### format_from_path

Detects the archive format from a file path's extension (`.zip`, `.tar`, `.tar.gz`,
`.tgz`, `.tar.zst`, `.tzst`), case-insensitively. Returns `null` for other extensions.

### glob_match

Returns whether an archive path matches `pattern` (using `/` separators).

Supports `*` (any characters within one path segment), `**` (zero or more path segments),
`?` (one character within a segment), and character classes `[abc]`, `[a-z]`, `[!a]`/`[^a]`.

### list

Lists all entries in the ZIP or TAR archive at `path`.

The format is recognized by its contents, matching `extract`.

### list_bytes

Lists all entries in an in-memory ZIP or TAR archive. Format is recognized by its
contents, matching `list`.

## Classes for 'main'

```js
// One file, directory or link in an archive.
+ class Entry {
    // ZIP: the entry comment; empty for TAR entries or when unset.
    + comment: String
    // ZIP: the size of the stored data, compressed or not. TAR: the same as `size`.
    + compressed_size: uint
    // ZIP: the CRC-32 checksum of the uncompressed data; 0 for TAR entries.
    + crc: u32
    // ZIP: raw central directory extra field bytes; empty for TAR entries or when unset.
    + extra: &[u8]
    // Numeric group ID of the owner (TAR headers/PAX, or ZIP `0x7875` extra field); 0 when unset.
    + gid: uint
    // TAR: owner group name; empty for ZIP entries or when unset.
    + gname: String
    // What the entry is: a file, a directory, a link or something else.
    + kind: EntryKind
    // The target of a symlink or hard link; empty otherwise.
    + link: String
    // ZIP: the compression method (0 = stored, 8 = deflate, 93 = zstd); 0 for TAR entries.
    + method: uint
    // The permission bits, such as `0c644`.
    + mode: u32
    // The modification time in seconds since the Unix epoch.
    + mtime: int
    // Sub-second modification time in nanoseconds (`0..999_999_999`), from TAR PAX or ZIP NTFS timestamps.
    + mtime_nsec: u32
    // The path inside the archive, with `/` between components and no trailing `/`.
    + name: String
    // TAR: merged PAX extended attributes for this entry, or `null` when none were present.
    + pax: ?Map[String]
    // The size of the contents in bytes; 0 for directories and links.
    + size: uint
    // Numeric user ID of the owner (TAR headers/PAX, or ZIP `0x7875` extra field); 0 when unset.
    + uid: uint
    // TAR: owner user name; empty for ZIP entries or when unset.
    + uname: String

    // Looks up a ZIP extra field payload by 16-bit header `id`, returning `null` if absent.
    + fn extra_field(id: u16) ?&[u8]
    // Whether this is a directory.
    + fn is_dir() bool
    // Whether this is a TAR named pipe (FIFO).
    + fn is_fifo() bool
    // Whether this is a regular file.
    + fn is_file() bool
    // Whether this is a TAR hard link.
    + fn is_hardlink() bool
    // Whether this is a symbolic link.
    + fn is_symlink() bool
    // Looks up a TAR PAX attribute by `key`, returning `null` if absent.
    + fn pax_attr(key: String) ?String
}
```

### Entry

One file, directory or link in an archive.

#### comment

ZIP: the entry comment; empty for TAR entries or when unset.

#### compressed_size

ZIP: the size of the stored data, compressed or not. TAR: the same as `size`.

#### crc

ZIP: the CRC-32 checksum of the uncompressed data; 0 for TAR entries.

#### extra

ZIP: raw central directory extra field bytes; empty for TAR entries or when unset.

#### gid

Numeric group ID of the owner (TAR headers/PAX, or ZIP `0x7875` extra field); 0 when unset.

#### gname

TAR: owner group name; empty for ZIP entries or when unset.

#### kind

What the entry is: a file, a directory, a link or something else.

#### link

The target of a symlink or hard link; empty otherwise.

#### method

ZIP: the compression method (0 = stored, 8 = deflate, 93 = zstd); 0 for TAR entries.

#### mode

The permission bits, such as `0c644`.

#### mtime

The modification time in seconds since the Unix epoch.

#### mtime_nsec

Sub-second modification time in nanoseconds (`0..999_999_999`), from TAR PAX or ZIP NTFS timestamps.

#### name

The path inside the archive, with `/` between components and no trailing `/`.

#### pax

TAR: merged PAX extended attributes for this entry, or `null` when none were present.

#### size

The size of the contents in bytes; 0 for directories and links.

#### uid

Numeric user ID of the owner (TAR headers/PAX, or ZIP `0x7875` extra field); 0 when unset.

#### uname

TAR: owner user name; empty for ZIP entries or when unset.

#### extra_field

Looks up a ZIP extra field payload by 16-bit header `id`, returning `null` if absent.

#### is_dir

Whether this is a directory.

#### is_fifo

Whether this is a TAR named pipe (FIFO).

#### is_file

Whether this is a regular file.

#### is_hardlink

Whether this is a TAR hard link.

#### is_symlink

Whether this is a symbolic link.

#### pax_attr

Looks up a TAR PAX attribute by `key`, returning `null` if absent.

```js
// Thrown when an archive cannot be read, written or extracted.
+ union Error {
    format(String)
    checksum(String)
    unsupported(String)
    unsafe_path(String)
    missing(String)
    io(String)

    + get message: String
    + fn to_string() String
}
```

### Error

Thrown when an archive cannot be read, written or extracted.

- `format(message)`: the data is not a valid ZIP or TAR archive, or ends too early.
- `checksum(message)`: an entry's CRC-32, a TAR header checksum, or a Zstandard checksum does
  not match.
- `unsupported(message)`: a feature this package does not read, such as encryption,
  multi-disk archives, or an unsupported compression method.
- `unsafe_path(message)`: an entry would be written outside the destination directory: an
  absolute name, a `..` component, or a symlink that leads out of it.
- `missing(message)`: no entry has the name that was asked for.
- `io(message)`: reading the source or writing the destination failed.

```js
// Controls how an archive is extracted. Every field has a default:
+ struct ExtractOptions {
    // Whether TAR hard links may be extracted; when `false`, hard links throw `unsafe_path`.
    + allow_hardlinks: bool
    // Whether symbolic links may be extracted; when `false`, symlinks throw `unsafe_path`.
    + allow_symlinks: bool
    // Optional glob patterns; matching entries are skipped.
    + exclude: ?Array[String]
    // Optional predicate; only entries for which it returns `true` are extracted.
    + filter: ?fn(Entry)(bool)
    // Optional glob patterns (`*`, `**`, `?`, `[a-z]`); when non-empty, only matching entries are extracted.
    + include: ?Array[String]
    // Maximum number of entries to process; 0 means unlimited. Defaults to 100,000.
    + max_entries: uint
    // Maximum uncompressed bytes for a single file; 0 means unlimited.
    + max_file_size: uint
    // Maximum uncompressed-to-compressed ratio (e.g. `100` for 100:1) to guard against decompression bombs; 0 means unlimited.
    + max_ratio: uint
    // Maximum total uncompressed bytes to write across all entries; 0 means unlimited. Defaults to 1 GiB.
    + max_total_size: uint
    // What to do when a destination file already exists (`replace` by default).
    + overwrite: Overwrite
    // Restore each extracted file's modification time from the archive when positive.
    + preserve_mtime: bool
    // Restore sanitized permission bits on extracted files and directories (`true` by default).
    + preserve_permissions: bool
    // Drop this many leading path components from each entry name; entries with no remaining components are skipped.
    + strip_components: uint
}
```

### ExtractOptions

Controls how an archive is extracted. Every field has a default:

```valk
archive.extract("release.tar.gz", "out", archive.ExtractOptions {
    strip_components: 1
    preserve_mtime: true
    max_total_size: 100 * 1024 * 1024
}) ! panic(E.message)
```

#### allow_hardlinks

Whether TAR hard links may be extracted; when `false`, hard links throw `unsafe_path`.

#### allow_symlinks

Whether symbolic links may be extracted; when `false`, symlinks throw `unsafe_path`.

#### exclude

Optional glob patterns; matching entries are skipped.

#### filter

Optional predicate; only entries for which it returns `true` are extracted.

#### include

Optional glob patterns (`*`, `**`, `?`, `[a-z]`); when non-empty, only matching entries
are extracted.

#### max_entries

Maximum number of entries to process; 0 means unlimited. Defaults to 100,000.

#### max_file_size

Maximum uncompressed bytes for a single file; 0 means unlimited.

#### max_ratio

Maximum uncompressed-to-compressed ratio (e.g. `100` for 100:1) to guard against
decompression bombs; 0 means unlimited.

#### max_total_size

Maximum total uncompressed bytes to write across all entries; 0 means unlimited.
Defaults to 1 GiB.

#### overwrite

What to do when a destination file already exists (`replace` by default).

#### preserve_mtime

Restore each extracted file's modification time from the archive when positive.

#### preserve_permissions

Restore sanitized permission bits on extracted files and directories (`true` by default).

#### strip_components

Drop this many leading path components from each entry name; entries with no remaining
components are skipped.

```js
// How an entry is written. Every field has a default:
+ struct Options {
    // ZIP only: optional entry comment written to the central directory.
    + comment: String
    // ZIP only: compress the contents. A file that does not get smaller is stored as it is.
    + compress: bool
    // ZIP only: compression algorithm when `compress` is set (`deflate` by default, or `zstd`).
    + compression: Compression
    // ZIP only: custom raw extra field bytes (each record: u16 id, u16 size, payload).
    + extra: &[u8]
    // TAR only: numeric owner group ID.
    + gid: uint
    // TAR only: owner group name.
    + gname: String
    // ZIP only: the compression level, from 1 (fastest) to 9 (smallest).
    + level: uint
    // The permission bits; 0 means `0c644` for files, `0c755` for directories and `0c777` for symlinks (or the file's mode from disk in `add_file` and `add_tree`).
    + mode: u32
    // The modification time in seconds since the Unix epoch; `null` means now (or the file's modification time from disk in `add_file` and `add_tree`).
    + mtime: ?int
    // Sub-second modification time in nanoseconds (`0..999_999_999`); written in TAR PAX `mtime` and ZIP NTFS `0x000a` extra fields when non-zero.
    + mtime_nsec: u32
    // TAR only: custom PAX extended header attributes for this entry.
    + pax: ?Map[String]
    // TAR only: numeric owner user ID.
    + uid: uint
    // TAR only: owner user name.
    + uname: String
}
```

### Options

How an entry is written. Every field has a default:

```valk
zip.add("run.sh", script, archive.Options { mode: 0c755 }) ! panic(E.message)
```

#### comment

ZIP only: optional entry comment written to the central directory.

#### compress

ZIP only: compress the contents. A file that does not get smaller is stored as it is.

#### compression

ZIP only: compression algorithm when `compress` is set (`deflate` by default, or `zstd`).

#### extra

ZIP only: custom raw extra field bytes (each record: u16 id, u16 size, payload).

#### gid

TAR only: numeric owner group ID.

#### gname

TAR only: owner group name.

#### level

ZIP only: the compression level, from 1 (fastest) to 9 (smallest).

#### mode

The permission bits; 0 means `0c644` for files, `0c755` for directories and `0c777` for
symlinks (or the file's mode from disk in `add_file` and `add_tree`).

#### mtime

The modification time in seconds since the Unix epoch; `null` means now (or the file's
modification time from disk in `add_file` and `add_tree`).

#### mtime_nsec

Sub-second modification time in nanoseconds (`0..999_999_999`); written in TAR PAX
`mtime` and ZIP NTFS `0x000a` extra fields when non-zero.

#### pax

TAR only: custom PAX extended header attributes for this entry.

#### uid

TAR only: numeric owner user ID.

#### uname

TAR only: owner user name.

```js
// Reads the contents of the current TAR entry; returned by `TarReader.stream`.
+ class TarEntryReader is Reader {
    // Fills `buf` with the next bytes of the entry and returns the count; 0 at the end.
    + fn read(buf: local mut &[u8]) uint !io:IoError
}
```

### TarEntryReader

Reads the contents of the current TAR entry; returned by `TarReader.stream`.

#### read

Fills `buf` with the next bytes of the entry and returns the count; 0 at the end.

```js
// Reads a TAR archive entry by entry from any `io.Reader`, uncompressed, gzip-compressed or Zstandard-compressed.
+ class TarReader {
    // Maximum uncompressed bytes allowed when decompressing a gzip or Zstandard archive; 0 means no extra cap beyond `max_zstd_size`.
    + max_decompressed_size: uint
    // Maximum decompression ratio (e.g. `100` for 100:1) for compressed TAR streams, checked once more than 64 KiB has been decompressed; 0 means unlimited.
    + max_ratio: uint
    // Maximum uncompressed bytes allowed when decompressing a Zstandard archive; 0 means unlimited. Defaults to 1 GiB.
    + max_zstd_size: uint

    // Closes the file that `open` opened. A reader over another source leaves closing it to its owner.
    + fn close() void
    // Extracts the rest of the archive into the directory `dir`, which is created when missing.
    + fn extract(dir: String, options: ExtractOptions (ExtractOptions{})) void !Error
    // Reads a TAR archive that is in memory; the bytes are not copied.
    + static fn from_bytes(data: &[u8]) TarReader
    // Reads a TAR archive from `source`. Gzip and Zstandard data are recognized and decompressed as they stream.
    + static fn new(source: Reader) TarReader
    // Returns the next entry, or `null` after the last one.
    + fn next() ?Entry !Error
    // Opens the TAR file at `path`, which may be gzip-compressed (`.tar.gz`, `.tgz`) or Zstandard-compressed (`.tar.zst`, `.tzst`).
    + static fn open(path: String) TarReader !Error
    // Returns the contents of the current entry, or what is left of them.
    + fn read(max_size: uint (0)) String !Error
    // Reads the remaining contents of the current entry directly into `out` without allocating an intermediate buffer, and returns the number of bytes written.
    + fn read_in(out: local mut &[u8]) uint !Error
    // Writes the contents of the current entry to `out` and returns the bytes written.
    + fn read_into(out: Writer, max_size: uint (0)) uint !Error
    // Reuses this reader and its internal buffers for a new `source`.
    + fn reset(source: Reader) void
    // Reuses this reader and its internal buffers for a new in-memory TAR archive.
    + fn reset_bytes(data: &[u8]) void
    // Returns an `io.Reader` over the contents of the current entry.
    + fn stream() TarEntryReader
}
```

### TarReader

Reads a TAR archive entry by entry from any `io.Reader`, uncompressed, gzip-compressed or
Zstandard-compressed.

Uncompressed, `.tar.gz` and `.tar.zst` archives all stream in O(1) memory; Zstandard
archives also enforce `max_zstd_size` as they decompress. Reads ustar, PAX (long names,
large sizes, exact times, global headers) and GNU long names.

```valk
let tar = archive.TarReader.open("backup.tar.gz") ! panic(E.message)
while true {
    let entry = tar.next() ! panic(E.message)
    if !isset(entry) : break
    if entry.is_file() : println(entry.name + ": " + tar.read() ! panic(E.message))
}
```

#### max_decompressed_size

Maximum uncompressed bytes allowed when decompressing a gzip or Zstandard archive;
0 means no extra cap beyond `max_zstd_size`.

#### max_ratio

Maximum decompression ratio (e.g. `100` for 100:1) for compressed TAR streams, checked
once more than 64 KiB has been decompressed; 0 means unlimited.

#### max_zstd_size

Maximum uncompressed bytes allowed when decompressing a Zstandard archive; 0 means
unlimited. Defaults to 1 GiB.

#### close

Closes the file that `open` opened. A reader over another source leaves closing it to
its owner.

#### extract

Extracts the rest of the archive into the directory `dir`, which is created when missing.

Throws `unsafe_path` for an entry that would end up outside `dir`: an absolute name,
a `..` component, or a symlink or hard link that points out of it. Entries before it are
already written then. Devices and FIFOs are skipped. See `archive.extract` and
`ExtractOptions`.

#### from_bytes

Reads a TAR archive that is in memory; the bytes are not copied.

#### new

Reads a TAR archive from `source`. Gzip and Zstandard data are recognized and
decompressed as they stream.

bzip2 and xz are recognized too, and throw `unsupported` on the first `next`.

#### next

Returns the next entry, or `null` after the last one.

The contents of the entry can be read with `read`, `read_in`, `read_into` or `stream`
until the next call; what is left of them is skipped.

#### open

Opens the TAR file at `path`, which may be gzip-compressed (`.tar.gz`, `.tgz`) or
Zstandard-compressed (`.tar.zst`, `.tzst`).

The file closes when the last entry was read, or on `close`.

#### read

Returns the contents of the current entry, or what is left of them.

`max_size` limits the bytes returned (0 means unlimited); throws `format` if exceeded.

#### read_in

Reads the remaining contents of the current entry directly into `out` without
allocating an intermediate buffer, and returns the number of bytes written.

Throws `format` if the remaining contents do not fit in `out`.

#### read_into

Writes the contents of the current entry to `out` and returns the bytes written.

`max_size` limits the bytes written (0 means unlimited); throws `format` if exceeded.

#### reset

Reuses this reader and its internal buffers for a new `source`.

Preserves configured limits (`max_zstd_size`, `max_decompressed_size`, `max_ratio`).

#### reset_bytes

Reuses this reader and its internal buffers for a new in-memory TAR archive.

#### stream

Returns an `io.Reader` over the contents of the current entry.

It reads nothing more once `next` is called.

```js
// Writes a TAR archive in the PAX format — uncompressed, gzip-compressed or Zstandard-compressed — to any `io.Writer`.
+ class TarWriter is Writer {
    // Adds a file with the contents `data`.
    + fn add(name: String, data: local &[u8], options: Options (Options{})) void !Error
    // Adds a directory.
    + fn add_dir(name: String, options: Options (Options{})) void !Error
    // Adds a named pipe (FIFO) entry.
    + fn add_fifo(name: String, options: Options (Options{})) void !Error
    // Adds the file or directory at `path` under `name`, with its mode and modification time.
    + fn add_file(path: String, name: String, options: Options (Options{})) void !Error
    // Adds a file of exactly `size` bytes read from `source`, in pieces.
    + fn add_from(name: String, source: Reader, size: uint, options: Options (Options{})) void !Error
    // Adds a hard link pointing to an earlier archive entry named `target`.
    + fn add_hardlink(name: String, target: String, options: Options (Options{})) void !Error
    // Adds a symlink that points to `target`.
    + fn add_symlink(name: String, target: String, options: Options (Options{})) void !Error
    // Adds everything below the directory `dir`, with names relative to it after `prefix`.
    + fn add_tree(dir: String, prefix: String (""), options: Options (Options{}), filter: ?local fn(String)(bool) (null)) void !Error
    // Ends the archive and writes what is left; closes the file that `create` opened.
    + fn close() void !Error
    // Creates the file at `path`, or replaces it, and writes a TAR archive to it.
    + static fn create(path: String, level: ?uint (null)) TarWriter !Error
    // Writes an uncompressed or gzip-compressed TAR archive into an in-memory buffer; retrieve the archive with `to_bytes` or `to_buffer`.
    + static fn in_memory(gzip: bool (false), level: ?uint (null), capacity: uint (0)) TarWriter
    // Writes a Zstandard-compressed TAR archive into an in-memory buffer; retrieve the archive with `to_bytes` or `to_buffer`.
    + static fn in_memory_zstd(level: uint (3), capacity: uint (0)) TarWriter
    // Writes a TAR archive to `out`, gzip-compressed when `gzip` is set.
    + static fn new(out: Writer, gzip: bool (false), level: ?uint (null)) TarWriter
    // Writes a Zstandard-compressed TAR archive to `out` at `level` (0 stores, 1 is fastest, 9 is smallest), streaming in O(1) memory.
    + static fn new_zstd(out: Writer, level: uint (3)) TarWriter
    // Reuses this writer and its internal buffers to write a new TAR archive to `out`.
    + fn reset(out: Writer, gzip: bool (false), level: ?uint (null)) void
    // Reuses this writer and its internal buffers to write a new Zstandard-compressed TAR archive to `out`.
    + fn reset_zstd(out: Writer, level: uint (3)) void
    // Finishes an in-memory archive (created with `in_memory` or `in_memory_zstd`) and returns its `ByteBuffer`.
    + fn to_buffer() ByteBuffer !Error
    // Finishes an in-memory archive (created with `in_memory` or `in_memory_zstd`) and returns its bytes without copying.
    + fn to_bytes() String !Error
}
```

### TarWriter

Writes a TAR archive in the PAX format — uncompressed, gzip-compressed or
Zstandard-compressed — to any `io.Writer`.

Names and link targets that do not fit a ustar header, sizes from 8 GiB and times outside
the ustar range are written in PAX records, which every current `tar` reads. Both gzip and
Zstandard outputs stream in O(1) memory.

```valk
let tar = archive.TarWriter.create("backup.tar.gz") ! panic(E.message)
tar.add("notes.txt", "hello") ! panic(E.message)
tar.add_tree("photos", "photos/") ! panic(E.message)
tar.close() ! panic(E.message)
```

#### add

Adds a file with the contents `data`.

Throws `unsafe_path` for a name that `extract` would refuse: empty, absolute or with a
`..` component.

#### add_dir

Adds a directory.

#### add_fifo

Adds a named pipe (FIFO) entry.

#### add_file

Adds the file or directory at `path` under `name`, with its mode and modification time.

A file is streamed from disk, so it never has to fit in memory. A directory is added
without its contents; `add_tree` adds those. Fields set on `options` (`compress`,
`level`, `compression`, `comment`, non-zero `mode`, non-null `mtime`) override the
defaults from disk.

#### add_from

Adds a file of exactly `size` bytes read from `source`, in pieces.

TAR needs the size before the contents. Throws `io` when the source ends early; the
archive cannot be used then.

#### add_hardlink

Adds a hard link pointing to an earlier archive entry named `target`.

Throws `unsafe_path` for a name or target that `extract` would refuse.

#### add_symlink

Adds a symlink that points to `target`.

#### add_tree

Adds everything below the directory `dir`, with names relative to it after `prefix`.

Entries are added in sorted order, directories included. Symlinks are stored as
symlinks, not followed; on Windows they are skipped. `options` controls compression and
optional `mode`/`mtime` overrides. When `filter` is provided, it receives each entry's
relative path (with `/` separators) and only entries returning `true` are added.

```valk
zip.add_tree("public", "site/") ! panic(E.message)
```

#### close

Ends the archive and writes what is left; closes the file that `create` opened.

Calling it again does nothing.

#### create

Creates the file at `path`, or replaces it, and writes a TAR archive to it.

A path that ends in `.gz` or `.tgz` gets a gzip-compressed archive; `.zst` or `.tzst`
gets a Zstandard-compressed archive. Optional `level` overrides the default compression
level. `close` closes the file.

#### in_memory

Writes an uncompressed or gzip-compressed TAR archive into an in-memory buffer;
retrieve the archive with `to_bytes` or `to_buffer`.

#### in_memory_zstd

Writes a Zstandard-compressed TAR archive into an in-memory buffer; retrieve the
archive with `to_bytes` or `to_buffer`.

#### new

Writes a TAR archive to `out`, gzip-compressed when `gzip` is set.

`level` sets the gzip compression level (0 stores, 1 is fastest, 9 is smallest); `null`
uses the default level. `close` ends the archive but does not close `out`.

#### new_zstd

Writes a Zstandard-compressed TAR archive to `out` at `level` (0 stores, 1 is fastest,
9 is smallest), streaming in O(1) memory.

`close` ends the archive but does not close `out`.

#### reset

Reuses this writer and its internal buffers to write a new TAR archive to `out`.

#### reset_zstd

Reuses this writer and its internal buffers to write a new Zstandard-compressed TAR
archive to `out`.

#### to_buffer

Finishes an in-memory archive (created with `in_memory` or `in_memory_zstd`) and
returns its `ByteBuffer`.

#### to_bytes

Finishes an in-memory archive (created with `in_memory` or `in_memory_zstd`) and
returns its bytes without copying.

```js
// What `ZipWriter` and `TarWriter` have in common, for code that writes either format.
+ interface Writer {
    // Adds a file with the contents `data`.
    + fn add(name: String, data: local &[u8], options: Options (Options{})) void !Error
    // Adds a directory.
    + fn add_dir(name: String, options: Options (Options{})) void !Error
    // Adds the file or directory at `path` under `name`, with its mode and modification time.
    + fn add_file(path: String, name: String, options: Options (Options{})) void !Error
    // Adds a file of exactly `size` bytes read from `source`, in pieces.
    + fn add_from(name: String, source: Reader, size: uint, options: Options (Options{})) void !Error
    // Adds a symlink that points to `target`.
    + fn add_symlink(name: String, target: String, options: Options (Options{})) void !Error
    // Adds everything below the directory `dir`, with names relative to it after `prefix`.
    + fn add_tree(dir: String, prefix: String (""), options: Options (Options{}), filter: ?local fn(String)(bool) (null)) void !Error
    // Writes what is left and ends the archive.
    + fn close() void !Error
}
```

### Writer

What `ZipWriter` and `TarWriter` have in common, for code that writes either format.

#### add

Adds a file with the contents `data`.

#### add_dir

Adds a directory.

#### add_file

Adds the file or directory at `path` under `name`, with its mode and modification time.

A file is streamed from disk, so it never has to fit in memory. A directory is added
without its contents; `add_tree` adds those. Fields set on `options` (`compress`,
`level`, `compression`, `comment`, non-zero `mode`, non-null `mtime`) override the
defaults from disk.

#### add_from

Adds a file of exactly `size` bytes read from `source`, in pieces.

#### add_symlink

Adds a symlink that points to `target`.

#### add_tree

Adds everything below the directory `dir`, with names relative to it after `prefix`.

Entries are added in sorted order, directories included. Symlinks are stored as
symlinks, not followed; on Windows they are skipped. `options` controls compression and
optional `mode`/`mtime` overrides. When `filter` is provided, it receives each entry's
relative path (with `/` separators) and only entries returning `true` are added.

```valk
zip.add_tree("public", "site/") ! panic(E.message)
```

#### close

Writes what is left and ends the archive.

```js
// Reads the contents of one ZIP entry; returned by `ZipReader.stream`.
+ class ZipEntryReader is Reader {
    // Fills `buf` with the next bytes of the entry and returns the count; 0 at the end.
    + fn read(buf: local mut &[u8]) uint !io:IoError
}
```

### ZipEntryReader

Reads the contents of one ZIP entry; returned by `ZipReader.stream`.

The CRC-32 and the size are checked when the end is reached: a mismatch, or data that is not
valid compressed data, throws `read`.

#### read

Fills `buf` with the next bytes of the entry and returns the count; 0 at the end.

```js
// Streams an unknown-size entry into a `ZipWriter`; returned by `ZipWriter.open_entry`.
+ class ZipEntryWriter is Writer, Closer {
    // Finishes the entry, writes its data descriptor, and unlocks the parent `ZipWriter`.
    + fn close() void !io:IoError
    // Writes `data` to the open ZIP entry and returns its length.
    + fn write(data: local &[u8]) uint !io:IoError
}
```

### ZipEntryWriter

Streams an unknown-size entry into a `ZipWriter`; returned by `ZipWriter.open_entry`.

Write bytes with `write`, then call `close` to flush compressed data and write the entry's
data descriptor before adding further entries or closing the archive.

#### close

Finishes the entry, writes its data descriptor, and unlocks the parent `ZipWriter`.

Calling it again does nothing.

#### write

Writes `data` to the open ZIP entry and returns its length.

```js
// Reads a ZIP archive from a file or from memory.
+ class ZipReader {
    // The archive comment.
    ~ comment: String
    // Every entry, in the order of the central directory.
    ~ entries: Array[Entry]

    // Closes the file; a reader made by `from_bytes` has nothing to close.
    + fn close() void
    // Returns the names of every entry in central directory order.
    + fn entry_names() Array[String]
    // Extracts every entry into the directory `dir`, which is created when missing.
    + fn extract(dir: String, options: ExtractOptions (ExtractOptions{})) void !Error
    // Returns the entry with this name, or `null`. A trailing `/` is ignored.
    + fn find(name: String) ?Entry
    // Reads a ZIP archive that is in memory; the bytes are not copied.
    + static fn from_bytes(data: &[u8]) ZipReader !Error
    // Returns whether the archive contains an entry with this name. A trailing `/` is ignored.
    + fn has(name: String) bool
    // Opens the ZIP file at `path` and reads its central directory.
    + static fn open(path: String) ZipReader !Error
    // Returns the contents of the entry with this name.
    + fn read(name: String, max_size: uint (0)) String !Error
    // Returns the contents of `entry` directly, avoiding a name lookup and allowing earlier duplicate entries to be read.
    + fn read_entry(entry: Entry, max_size: uint (0)) String !Error
    // Reads the contents of `entry` directly into `out` without a name lookup and returns the number of bytes written.
    + fn read_entry_in(entry: Entry, out: local mut &[u8]) uint !Error
    // Writes the contents of `entry` to `out` without a name lookup and returns the bytes written.
    + fn read_entry_into(entry: Entry, out: Writer, max_size: uint (0)) uint !Error
    // Returns a zero-copy byte slice of an in-memory stored `entry`, or `null` when file-backed or compressed.
    + fn read_entry_view(entry: Entry) ?&[u8] !Error
    // Reads the contents of the entry with this name directly into `out` and returns the number of bytes written.
    + fn read_in(name: String, out: local mut &[u8]) uint !Error
    // Writes the contents of the entry with this name to `out` and returns the bytes written.
    + fn read_into(name: String, out: Writer, max_size: uint (0)) uint !Error
    // Returns a zero-copy byte slice of an in-memory stored entry, or `null` when the archive is file-backed or the entry is compressed.
    + fn read_view(name: String) ?&[u8] !Error
    // Reuses this reader and its internal buffers for a new in-memory ZIP archive.
    + fn reset_bytes(data: &[u8]) void !Error
    // Returns an `io.Reader` over the contents of the entry with this name.
    + fn stream(name: String) ZipEntryReader !Error
    // Returns an `io.Reader` over the contents of `entry` without a name lookup.
    + fn stream_entry(entry: Entry) ZipEntryReader !Error
}
```

### ZipReader

Reads a ZIP archive from a file or from memory.

The central directory is read when the archive is opened, so `entries` lists every entry
at once, and any entry can be read without reading the ones before it.

```valk
let zip = archive.ZipReader.open("site.zip") ! panic(E.message)
each zip.entries as entry : println(entry.name + " " + entry.size)
let html = zip.read("index.html") ! panic(E.message)
zip.close()
```

#### comment

The archive comment.

#### entries

Every entry, in the order of the central directory.

#### close

Closes the file; a reader made by `from_bytes` has nothing to close.

#### entry_names

Returns the names of every entry in central directory order.

#### extract

Extracts every entry into the directory `dir`, which is created when missing.

Throws `unsafe_path`, before anything is written, when an entry would end up outside
`dir`: an absolute name, a `..` component, a symlink chain that points out of it, or a
path through a symlink. See `archive.extract` and `ExtractOptions`.

#### find

Returns the entry with this name, or `null`. A trailing `/` is ignored.

When a name occurs twice, the last entry wins.

#### from_bytes

Reads a ZIP archive that is in memory; the bytes are not copied.

#### has

Returns whether the archive contains an entry with this name. A trailing `/` is ignored.

#### open

Opens the ZIP file at `path` and reads its central directory.

The file stays open until `close`.

#### read

Returns the contents of the entry with this name.

`max_size` limits the uncompressed bytes returned (0 means unlimited). Throws `missing`
when there is no such entry, `checksum` when the CRC-32 does not match and `format`
when the data is damaged or exceeds `max_size`. A symlink's contents are its target.

#### read_entry

Returns the contents of `entry` directly, avoiding a name lookup and allowing earlier
duplicate entries to be read.

#### read_entry_in

Reads the contents of `entry` directly into `out` without a name lookup and returns
the number of bytes written.

#### read_entry_into

Writes the contents of `entry` to `out` without a name lookup and returns the bytes written.

#### read_entry_view

Returns a zero-copy byte slice of an in-memory stored `entry`, or `null` when
file-backed or compressed.

#### read_in

Reads the contents of the entry with this name directly into `out` and returns the
number of bytes written.

Zero-allocation for stored entries, and reuses caller-provided storage for compressed
entries. Throws `format` if the entry does not fit in `out`, `missing` if not found,
and `checksum` if the CRC-32 does not match.

#### read_into

Writes the contents of the entry with this name to `out` and returns the bytes written.

The entry is read and written in pieces, so it never has to fit in memory. `max_size`
limits the uncompressed bytes written (0 means unlimited). Throws as `read` does, and
`io` when `out` fails.

#### read_view

Returns a zero-copy byte slice of an in-memory stored entry, or `null` when the archive
is file-backed or the entry is compressed.

The local header, size and CRC-32 are verified before returning the view. Throws
`missing` when not found, `unsupported` when encrypted, `format` when damaged and
`checksum` when the CRC-32 does not match.

#### reset_bytes

Reuses this reader and its internal buffers for a new in-memory ZIP archive.

#### stream

Returns an `io.Reader` over the contents of the entry with this name.

Several entries can be streamed at the same time. Throws `missing` when there is no such
entry. A symlink's stream yields its target.

#### stream_entry

Returns an `io.Reader` over the contents of `entry` without a name lookup.

```js
// Writes a ZIP archive to any `io.Writer`, entry by entry.
+ class ZipWriter is Writer {
    // The archive comment, written by `close`.
    + comment: String

    // Adds a file with the contents `data`, compressed unless the options say otherwise.
    + fn add(name: String, data: local &[u8], options: Options (Options{})) void !Error
    // Adds a directory.
    + fn add_dir(name: String, options: Options (Options{})) void !Error
    // Adds the file or directory at `path` under `name`, with its mode and modification time.
    + fn add_file(path: String, name: String, options: Options (Options{})) void !Error
    // Adds a file of exactly `size` bytes read from `source`, in pieces, compressed unless the options say otherwise.
    + fn add_from(name: String, source: Reader, size: uint, options: Options (Options{})) void !Error
    // Adds a symlink that points to `target`. The target is stored as the entry's contents, as Info-ZIP does.
    + fn add_symlink(name: String, target: String, options: Options (Options{})) void !Error
    // Adds everything below the directory `dir`, with names relative to it after `prefix`.
    + fn add_tree(dir: String, prefix: String (""), options: Options (Options{}), filter: ?local fn(String)(bool) (null)) void !Error
    // Writes the central directory and ends the archive; closes the file that `create` opened.
    + fn close() void !Error
    // Creates the file at `path`, or replaces it, and writes a ZIP archive to it. `close` closes the file.
    + static fn create(path: String) ZipWriter !Error
    // Writes a ZIP archive into an in-memory buffer; retrieve the archive with `to_bytes` or `to_buffer`.
    + static fn in_memory(capacity: uint (0)) ZipWriter
    // Writes a ZIP archive to `out`. `close` ends the archive but does not close `out`.
    + static fn new(out: Writer) ZipWriter
    // Opens a streaming entry writer for an unknown-size file.
    + fn open_entry(name: String, options: Options (Options{})) ZipEntryWriter !Error
    // Reuses this writer and its internal buffers to write a new ZIP archive to `out`.
    + fn reset(out: Writer) void
    // Finishes an in-memory archive (created with `in_memory`) and returns its `ByteBuffer`.
    + fn to_buffer() ByteBuffer !Error
    // Finishes an in-memory archive (created with `in_memory`) and returns its bytes without copying.
    + fn to_bytes() String !Error
}
```

### ZipWriter

Writes a ZIP archive to any `io.Writer`, entry by entry.

Each entry is stored, deflated, or Zstandard-compressed as its options say. ZIP64 records
are written when an entry, the archive or the number of entries needs them, and names are
marked as UTF-8 when needed.

```valk
let zip = archive.ZipWriter.create("site.zip") ! panic(E.message)
zip.add("index.html", html) ! panic(E.message)
zip.add_file("logo.png", "img/logo.png") ! panic(E.message)
zip.close() ! panic(E.message)
```

#### comment

The archive comment, written by `close`.

#### add

Adds a file with the contents `data`, compressed unless the options say otherwise.

Throws `unsafe_path` for a name that `extract` would refuse: empty, absolute or with a
`..` component.

#### add_dir

Adds a directory.

#### add_file

Adds the file or directory at `path` under `name`, with its mode and modification time.

A file is streamed from disk, so it never has to fit in memory. A directory is added
without its contents; `add_tree` adds those. Fields set on `options` (`compress`,
`level`, `compression`, `comment`, non-zero `mode`, non-null `mtime`) override the
defaults from disk.

#### add_from

Adds a file of exactly `size` bytes read from `source`, in pieces, compressed unless
the options say otherwise.

The CRC-32 and the compressed size follow the data in a data descriptor. Throws `io`
when the source ends early; the archive cannot be used then.

#### add_symlink

Adds a symlink that points to `target`. The target is stored as the entry's contents,
as Info-ZIP does.

#### add_tree

Adds everything below the directory `dir`, with names relative to it after `prefix`.

Entries are added in sorted order, directories included. Symlinks are stored as
symlinks, not followed; on Windows they are skipped. `options` controls compression and
optional `mode`/`mtime` overrides. When `filter` is provided, it receives each entry's
relative path (with `/` separators) and only entries returning `true` are added.

```valk
zip.add_tree("public", "site/") ! panic(E.message)
```

#### close

Writes the central directory and ends the archive; closes the file that `create`
opened.

Calling it again does nothing.

#### create

Creates the file at `path`, or replaces it, and writes a ZIP archive to it. `close`
closes the file.

#### in_memory

Writes a ZIP archive into an in-memory buffer; retrieve the archive with `to_bytes`
or `to_buffer`.

#### new

Writes a ZIP archive to `out`. `close` ends the archive but does not close `out`.

#### open_entry

Opens a streaming entry writer for an unknown-size file.

Writes a ZIP64 data descriptor on `ZipEntryWriter.close`, so any size can be streamed
without buffering or knowing the length up front. Close the returned writer before
adding another entry or closing the archive.

#### reset

Reuses this writer and its internal buffers to write a new ZIP archive to `out`.

#### to_buffer

Finishes an in-memory archive (created with `in_memory`) and returns its `ByteBuffer`.

#### to_bytes

Finishes an in-memory archive (created with `in_memory`) and returns its bytes without
copying.
