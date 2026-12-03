
# Documentation

Namespaces: [main](#main)

---

# main

## Enums for 'main'

```js
// Compression algorithm used when writing ZIP entries with `Options.compress` enabled.
+ enum Compression { deflate, zstd }
// What an archive entry is.
+ enum EntryKind { file, directory, symlink, hardlink, other }
// What extraction does when a destination file already exists.
+ enum Overwrite { replace, skip, error }
```

## Functions for 'main'

```js
// Creates an archive at `path` with everything below the directory `dir`, named relative to it.
+ fn create(path: String, dir: String, options: Options (Options{}), filter: ?fn(String)(bool) (null)) void !Error
// Extracts the ZIP or TAR archive at `path` into the directory `dir`, which is created when missing.
+ fn extract(path: String, dir: String, options: ExtractOptions (ExtractOptions{})) void !Error
// Lists all entries in the ZIP or TAR archive at `path`.
+ fn list(path: String) Array[Entry] !Error
```

## Classes for 'main'

```js
// One file, directory or link in an archive.
+ class Entry {
    // ZIP: the entry comment; empty for TAR entries or when unset.
    + comment: String
    // ZIP: the size of the stored data, compressed or not. TAR: the same as `size`.
    + compressed_size: uint
    // TAR: numeric group ID of the owner; 0 for ZIP entries.
    + gid: uint
    // TAR: owner group name; empty for ZIP entries or when unset.
    + gname: String
    // What the entry is: a file, a directory, a link or something else.
    + kind: EntryKind
    // The target of a symlink or hard link; empty otherwise.
    + link: String
    // The permission bits, such as `0c644`.
    + mode: u32
    // The modification time in seconds since the Unix epoch.
    + mtime: int
    // The path inside the archive, with `/` between components and no trailing `/`.
    + name: String
    // The size of the contents in bytes; 0 for directories and links.
    + size: uint
    // TAR: numeric user ID of the owner; 0 for ZIP entries.
    + uid: uint
    // TAR: owner user name; empty for ZIP entries or when unset.
    + uname: String

    // Whether this is a directory.
    + fn is_dir() bool
    // Whether this is a regular file.
    + fn is_file() bool
    // Whether this is a TAR hard link.
    + fn is_hardlink() bool
    // Whether this is a symbolic link.
    + fn is_symlink() bool
}
```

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

```js
// Controls how an archive is extracted. Every field has a default:
+ struct ExtractOptions {
    // Whether TAR hard links may be extracted; when `false`, hard links throw `unsafe_path`.
    + allow_hardlinks: bool
    // Whether symbolic links may be extracted; when `false`, symlinks throw `unsafe_path`.
    + allow_symlinks: bool
    // Optional predicate; only entries for which it returns `true` are extracted.
    + filter: ?fn(Entry)(bool)
    // Maximum number of entries to process; 0 means unlimited. Defaults to 100,000.
    + max_entries: uint
    // Maximum uncompressed bytes for a single file; 0 means unlimited.
    + max_file_size: uint
    // Maximum total uncompressed bytes to write across all entries; 0 means unlimited. Defaults to 1 GiB.
    + max_total_size: uint
    // What to do when a destination file already exists (`replace` by default).
    + overwrite: Overwrite
    // Restore each extracted file's modification time from the archive when positive.
    + preserve_mtime: bool
    // Drop this many leading path components from each entry name; entries with no remaining components are skipped.
    + strip_components: uint
}
```

```js
// How an entry is written. Every field has a default:
+ struct Options {
    // ZIP only: optional entry comment written to the central directory.
    + comment: String
    // ZIP only: compress the contents. A file that does not get smaller is stored as it is.
    + compress: bool
    // ZIP only: compression algorithm when `compress` is set (`deflate` by default, or `zstd`).
    + compression: Compression
    // ZIP only: the compression level, from 1 (fastest) to 9 (smallest).
    + level: uint
    // The permission bits; 0 means `0c644` for files, `0c755` for directories and `0c777` for symlinks (or the file's mode from disk in `add_file` and `add_tree`).
    + mode: u32
    // The modification time in seconds since the Unix epoch; `null` means now (or the file's modification time from disk in `add_file` and `add_tree`).
    + mtime: ?int
}
```

```js
// Reads the contents of the current TAR entry; returned by `TarReader.stream`.
+ class TarEntryReader is Reader {
    // Fills `buf` with the next bytes of the entry and returns the count; 0 at the end.
    + fn read(buf: local mut &[u8]) uint !io:IoError
}
```

```js
// Reads a TAR archive entry by entry from any `io.Reader`, uncompressed, gzip-compressed or Zstandard-compressed.
+ class TarReader {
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
    // Returns an `io.Reader` over the contents of the current entry.
    + fn stream() TarEntryReader
}
```

```js
// Writes a TAR archive in the PAX format — uncompressed, gzip-compressed or Zstandard-compressed — to any `io.Writer`.
+ class TarWriter is Writer {
    // Adds a file with the contents `data`.
    + fn add(name: String, data: local &[u8], options: Options (Options{})) void !Error
    // Adds a directory.
    + fn add_dir(name: String, options: Options (Options{})) void !Error
    // Adds the file or directory at `path` under `name`, with its mode and modification time.
    + fn add_file(path: String, name: String, options: Options (Options{})) void !Error
    // Adds a file of exactly `size` bytes read from `source`, in pieces.
    + fn add_from(name: String, source: Reader, size: uint, options: Options (Options{})) void !Error
    // Adds a hard link pointing to an earlier archive entry named `target`.
    + fn add_hardlink(name: String, target: String, options: Options (Options{})) void !Error
    // Adds a symlink that points to `target`.
    + fn add_symlink(name: String, target: String, options: Options (Options{})) void !Error
    // Adds everything below the directory `dir`, with names relative to it after `prefix`.
    + fn add_tree(dir: String, prefix: String (""), options: Options (Options{}), filter: ?fn(String)(bool) (null)) void !Error
    // Ends the archive and writes what is left; closes the file that `create` opened.
    + fn close() void !Error
    // Creates the file at `path`, or replaces it, and writes a TAR archive to it.
    + static fn create(path: String, level: ?uint (null)) TarWriter !Error
    // Writes a TAR archive to `out`, gzip-compressed when `gzip` is set.
    + static fn new(out: Writer, gzip: bool (false), level: ?uint (null)) TarWriter
    // Writes a Zstandard-compressed TAR archive to `out` at `level` (0 stores, 1 is fastest, 9 is smallest), streaming in O(1) memory.
    + static fn new_zstd(out: Writer, level: uint (3)) TarWriter
}
```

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
    + fn add_tree(dir: String, prefix: String (""), options: Options (Options{}), filter: ?fn(String)(bool) (null)) void !Error
    // Writes what is left and ends the archive.
    + fn close() void !Error
}
```

```js
// Reads the contents of one ZIP entry; returned by `ZipReader.stream`.
+ class ZipEntryReader is Reader {
    // Fills `buf` with the next bytes of the entry and returns the count; 0 at the end.
    + fn read(buf: local mut &[u8]) uint !io:IoError
}
```

```js
// Streams an unknown-size entry into a `ZipWriter`; returned by `ZipWriter.open_entry`.
+ class ZipEntryWriter is Writer, Closer {
    // Finishes the entry, writes its data descriptor, and unlocks the parent `ZipWriter`.
    + fn close() void !io:IoError
    // Writes `data` to the open ZIP entry and returns its length.
    + fn write(data: local &[u8]) uint !io:IoError
}
```

```js
// Reads a ZIP archive from a file or from memory.
+ class ZipReader {
    // The archive comment.
    ~ comment: String
    // Every entry, in the order of the central directory.
    ~ entries: Array[Entry]

    // Closes the file; a reader made by `from_bytes` has nothing to close.
    + fn close() void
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
    // Reads the contents of the entry with this name directly into `out` and returns the number of bytes written.
    + fn read_in(name: String, out: local mut &[u8]) uint !Error
    // Writes the contents of the entry with this name to `out` and returns the bytes written.
    + fn read_into(name: String, out: Writer, max_size: uint (0)) uint !Error
    // Returns a zero-copy byte slice of an in-memory stored entry, or `null` when the archive is file-backed or the entry is compressed.
    + fn read_view(name: String) ?&[u8] !Error
    // Returns an `io.Reader` over the contents of the entry with this name.
    + fn stream(name: String) ZipEntryReader !Error
}
```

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
    + fn add_tree(dir: String, prefix: String (""), options: Options (Options{}), filter: ?fn(String)(bool) (null)) void !Error
    // Writes the central directory and ends the archive; closes the file that `create` opened.
    + fn close() void !Error
    // Creates the file at `path`, or replaces it, and writes a ZIP archive to it. `close` closes the file.
    + static fn create(path: String) ZipWriter !Error
    // Writes a ZIP archive to `out`. `close` ends the archive but does not close `out`.
    + static fn new(out: Writer) ZipWriter
    // Opens a streaming entry writer for an unknown-size file.
    + fn open_entry(name: String, options: Options (Options{})) ZipEntryWriter !Error
}
```
