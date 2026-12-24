# valk-archive

ZIP and TAR for [Valk](https://valk-lang.dev): list, read, stream and extract archives, and write
them entry by entry or from a directory. Written in Valk on top of the standard library's
`valk.compress`, with no os-package dependencies.

Requires Valk 0.12.0 or newer.

## Install

```
vman install github.com/0xlorenz/valk-archive
```

## Whole directories

```rust
use archive

archive.extract("release.tar.gz", "out") ! panic(E.message)
archive.create("backup.zip", "photos") ! panic(E.message)
let entries = archive.list("release.tar.zst") ! panic(E.message)
```

`extract` and `list` (plus in-memory `extract_bytes` and `list_bytes`) recognize ZIP (including
self-extracting / prefixed archives), TAR, gzip-compressed TAR and Zstandard-compressed TAR by
their contents; `detect(data)`, `detect_file(path)` and `format_from_path(path)` expose format
detection directly as `archive.Format`. `create` picks the format from the extension (`.zip`,
`.tar`, `.tar.gz`, `.tgz`, `.tar.zst` or `.tzst`) and accepts optional `Options`, a
`local fn(String)(bool)` filter, and an archive `prefix`.

`extract` (as well as `extract_bytes`, `ZipReader.extract` and `TarReader.extract`) accepts an
optional `archive.ExtractOptions` struct for DoS limits (`max_entries`, `max_total_size`,
`max_file_size`, `max_ratio`), permission and modification-time restoration
(`preserve_permissions`, `preserve_mtime`), `strip_components`, `overwrite` policy (`replace`,
`skip`, `error`), `allow_symlinks`, `allow_hardlinks`, glob `include`/`exclude` patterns
(`archive.glob_match`) and entry filtering.

## ZIP

```rust
let zip = archive.ZipReader.open("site.zip") ! panic(E.message)
each zip.entries as entry {
    println(entry.name + " " + entry.size + " bytes")
}
if zip.has("index.html") {
    let html = zip.read("index.html") ! panic(E.message) // the whole entry
}
let reader = zip.stream("video.mp4") ! panic(E.message)  // an io.Reader over one entry
zip.read_into("big.csv", out) ! panic(E.message)         // into any io.Writer
zip.extract("site") ! panic(E.message)
zip.close()
```

`ZipReader.from_bytes(data)` reads an archive that is in memory, and `zip.entry_names()` lists
all entry names. The central directory is read once, so any entry can be read without the ones
before it, and several at the same time; direct-entry variants (`read_entry`, `read_entry_in`,
`read_entry_into`, `read_entry_view`, `stream_entry`) skip the name lookup and allow reading
duplicate entry names. The CRC-32 (hardware-accelerated via `valk.compress.crc32`) and size of
every entry are checked as it is read.

```rust
let zip = archive.ZipWriter.create("site.zip") ! panic(E.message)
zip.add("index.html", html) ! panic(E.message)
zip.add("data.bin", bytes, archive.Options { compress: false }) ! panic(E.message)
zip.add("fast.json", json, archive.Options { compression: archive.Compression.zstd, level: 3 }) ! panic(E.message)
zip.add_from("video.mp4", source, size) ! panic(E.message)   // streamed from an io.Reader
let entry = zip.open_entry("live.log") ! panic(E.message)    // unknown-size streaming io.Writer
entry.write("line 1\n") ! panic(E.message)
entry.close() ! panic(E.message)
zip.add_file("/tmp/report.pdf", "docs/report.pdf") ! panic(E.message)
zip.add_dir("empty") ! panic(E.message)
zip.add_tree("assets", "assets/") ! panic(E.message)         // a directory from disk
zip.close() ! panic(E.message)
```

`ZipWriter.new(out)` writes to any `io.Writer` and never seeks; `ZipWriter.in_memory()` builds
an archive in memory for retrieval via `to_bytes()` / `to_buffer()`. Entries are deflated (or
Zstandard-compressed with `Compression.zstd`, method 93), or stored when compression is not
smaller. ZIP64 records are added when an entry, the archive or the number of entries needs them,
and names/comments are marked as UTF-8 when needed.

It reads stored, deflated and Zstandard (method 93) entries, ZIP64, data descriptors, UTF-8 names
and comments (by flag or by Info-ZIP Unicode `0x7075`/`0x6375` fields), code page 437 names,
Windows backslash paths, entry and archive comments, Unix modes/symlinks/UID/GID (`0x7875`),
signed extended timestamps (`0x5455`), NTFS sub-second/post-2038 timestamps (`0x000a`), raw
extra fields (`entry.extra_field(id)`), and archives with data in front of them, such as
self-extractors.

## TAR

```rust
let tar = archive.TarReader.open("backup.tar.gz") ! panic(E.message)
while true {
    let entry = tar.next() ! panic(E.message)
    if !isset(entry) : break
    if entry.is_file() : println(entry.name + ": " + (tar.read() ! panic(E.message)))
}
```

`TarReader.new(source)` reads any `io.Reader`, such as a socket or `io.stdin()`, and
`TarReader.from_bytes(data)` reads an in-memory byte slice. Gzip and Zstandard (`.tar.zst`,
`.tzst`) are both recognized by their magic bytes and decompressed as they stream in O(1) memory;
compressed streams enforce `max_zstd_size` (1 GiB by default), `max_decompressed_size`, and
`max_ratio`. `tar.read()`, `tar.read_in(buf)`, `tar.read_into(out)` and `tar.stream()` give the
contents of the current entry; what is not read is skipped by `next`.

```rust
let tar = archive.TarWriter.create("backup.tar.gz") ! panic(E.message) // gzip or zstd by extension
tar.add("notes.txt", "hello") ! panic(E.message)
tar.add_from("db.dump", source, size) ! panic(E.message)
tar.add_symlink("latest", "db.dump") ! panic(E.message)
tar.add_hardlink("db.bak", "db.dump") ! panic(E.message)
tar.add_fifo("events.pipe") ! panic(E.message)
tar.close() ! panic(E.message)
```

`TarWriter.new(out, gzip, level)` writes uncompressed or gzip-compressed TAR to any `io.Writer`,
`TarWriter.new_zstd(out, level)` writes streaming Zstandard-compressed TAR in O(1) memory, and
`TarWriter.in_memory()` / `TarWriter.in_memory_zstd()` build archives in memory for `to_bytes()`
/ `to_buffer()`. Archives are written in the PAX format: ustar headers with `uid`/`gid`/`uname`/`gname`,
plus PAX records for long or non-ASCII names/links/owners, sizes from 8 GiB, sub-second or
out-of-range mtimes, and custom PAX attributes (`Options.pax`). It reads ustar, PAX (global
headers, deletions, nanosecond mtimes, custom attributes via `entry.pax_attr(key)`), GNU long
names and links, FIFOs, and base-256 numbers.

## High-performance APIs

Alongside the ergonomic `read` / `add` / `extract` helpers, safe zero-copy, buffer-reusing and
streaming APIs avoid allocations on hot paths:

- `ZipReader.read_view(name)` / `read_entry_view(entry)`: zero-copy `&[u8]` slice directly into
  an in-memory archive for stored entries (returns `null` when file-backed or compressed),
  verifying CRC-32 and size first.
- `ZipReader.read_in(name, out)` / `read_entry_in(entry, out)` and `TarReader.read_in(out)`: read
  directly into a reusable caller-owned `local mut &[u8]` buffer without allocating output strings.
- `ZipReader.read_into(name, out, max_size)` / `read_entry_into(entry, out, max_size)` and
  `TarReader.read_into(out, max_size)`: stream into any `io.Writer` using reused internal scratch
  buffers.
- `ZipReader.read(name, max_size)` / `read_entry(entry, max_size)` and `TarReader.read(max_size)`:
  cap per-entry memory against untrusted inputs; in-memory ZIP reads use a direct single-pass
  inflate/unzstd fast path.
- `ZipWriter.open_entry(name, options)`: returns a `ZipEntryWriter` (`io.Writer` + `io.Closer`)
  that streams unknown-size entries with a ZIP64 data descriptor without buffering.
- Reusable handles via `ZipWriter.reset(out)`, `ZipReader.reset_bytes(data)`,
  `TarWriter.reset(out, gzip, level)`, `TarWriter.reset_zstd(out, level)`,
  `TarReader.reset(source)` and `TarReader.reset_bytes(data)` avoid buffer reallocations across
  archives in hot loops.
- Both `TarWriter.new_zstd` and `TarReader` stream `.tar.zst` in O(1) memory via
  `valk.compress.Compressor` / `Decompressor`.

## Entries and options

An `Entry` has a `name` (with `/` between components and no trailing `/`), a `kind` (`file`,
`directory`, `symlink`, `hardlink`, `fifo` or `other`), helpers `is_file()`, `is_dir()`,
`is_symlink()`, `is_hardlink()` and `is_fifo()`, the `size` of its contents, its `mode` such as
`0c644`, its `mtime` in Unix seconds plus `mtime_nsec` sub-second nanoseconds, the `link` target
of a link, `crc`/`method`/`comment`/`extra`/`extra_field(id)` (ZIP), and
`uid`/`gid`/`uname`/`gname`/`pax`/`pax_attr(key)` (TAR / ZIP Unix extra).

`archive.Options` sets how an entry is written; every field has a default:

| Option | Default | |
|---|---|---|
| `mode` | `0` | Permission bits; `0` means `0c644` for files, `0c755` for directories, `0c777` for symlinks (or disk mode in `add_file`/`add_tree`). |
| `mtime` | `null` | Modification time in Unix seconds; `null` means now (or disk mtime in `add_file`/`add_tree`). |
| `mtime_nsec` | `0` | Sub-second modification time in nanoseconds (`0..999_999_999`); written in TAR PAX `mtime` and ZIP NTFS `0x000a` when non-zero. |
| `compress` | `true` | ZIP: compress the contents. |
| `level` | `6` | ZIP: the compression level, 1 to 9. |
| `compression` | `Compression.deflate` | ZIP: `Compression.deflate` (method 8) or `Compression.zstd` (method 93). |
| `comment` | `""` | ZIP: optional entry comment. |
| `extra` | `""` | ZIP: optional custom raw extra field bytes. |
| `uid` / `gid` | `0` | TAR: numeric owner user/group IDs (uses PAX when exceeding ustar octal range). |
| `uname` / `gname` | `""` | TAR: owner user/group names (uses PAX when > 32 bytes or non-ASCII). |
| `pax` | `null` | TAR: optional `Map[String]` of custom PAX extended header attributes. |

`archive.ExtractOptions` controls extraction safety, limits and behavior:

| Option | Default | |
|---|---|---|
| `max_entries` | `100000` | Maximum entries processed (`0` = unlimited). |
| `max_total_size` | `1073741824` | Maximum total bytes written across all entries, 1 GiB (`0` = unlimited). |
| `max_file_size` | `0` | Maximum bytes for a single file (`0` = unlimited). |
| `max_ratio` | `0` | Maximum uncompressed-to-compressed ratio (`0` = unlimited) for decompression-bomb protection. |
| `preserve_permissions` | `true` | Restore sanitized permission bits on extracted files and directories. |
| `preserve_mtime` | `false` | Restore modification times (including nanoseconds) on extracted files and directories. |
| `strip_components` | `0` | Drop leading path components (like `tar --strip-components=N`). |
| `overwrite` | `Overwrite.replace` | Existing destination policy: `replace`, `skip` or `error`. |
| `allow_symlinks` | `true` | Reject symlinks with `unsafe_path` when `false`. |
| `allow_hardlinks` | `true` | Reject TAR hard links with `unsafe_path` when `false`. |
| `include` | `null` | Optional `Array[String]` of glob patterns (`*`, `**`, `?`, `[a-z]`); only matching entries are extracted. |
| `exclude` | `null` | Optional `Array[String]` of glob patterns; matching entries are skipped. |
| `filter` | `null` | Optional `fn(Entry)(bool)` predicate; only matching entries are extracted. |

`ZipWriter` and `TarWriter` share the `archive.Writer` interface, so code can write either.

## Safe extraction

The library contains zero `@unsafe` blocks and uses checked arithmetic and bounded preallocations
on all untrusted archive headers.

Extracting never writes outside the destination. An entry with an absolute name, a drive letter,
a NUL byte, a `..` component, a symlink or chained symlink (`sub/a -> ..` + `sub/b -> a/..`) or
hard link whose target leads out of the destination, a symlink loop, or a path that runs through a
symlink throws `unsafe_path`. A ZIP archive is checked as a whole before anything is written; a
TAR archive is a stream, so the entries before the unsafe one are written. Files keep their mode
without setuid, setgid, sticky and group/other write bits, devices and FIFOs are skipped, and a
hard link becomes a copy (counted against extraction size limits). Writers refuse unsafe names.

## Errors

`archive.Error` has a `message` and one of these variants: `format` (not a valid archive, or cut
short), `checksum` (a CRC-32, TAR header checksum or Zstandard checksum does not match),
`unsupported`, `unsafe_path`, `missing` (no entry with that name) and `io`.

## Benchmarks

One tree of 1201 files, 360 MB (1000 log files of 100 KB, 200 random files of 250 KB and one
200 MB log), on tmpfs, best of three runs on one machine. Deflate level 6 everywhere. Extraction
reads the same archive for every tool. `python3 bench/bench.py` reproduces it.

| Task | valk-archive | Info-ZIP / GNU tar | Python 3.14 |
|---|---|---|---|
| Create `.zip` | 16.3 s | 16.4 s (`zip -r`) | 7.4 s (`zipfile`) |
| Extract `.zip` | 1.12 s | 1.28 s (`unzip`) | 0.39 s |
| Create `.tar.gz` | 16.5 s | 16.2 s (`tar -czf`) | 11.0 s (`tarfile`) |
| Extract `.tar.gz` | 1.40 s | 0.54 s (`tar -xzf`) | 0.45 s |
| Create `.tar` | 0.21 s | 0.18 s | 0.19 s |
| Extract `.tar` | 0.22 s | 0.18 s | 0.26 s |

Compression and decompression run in `valk.compress`, which is pure Valk; Python uses zlib.

## Not supported

- ZIP: encryption, compression methods other than stored, deflate and Zstandard (e.g. bzip2,
  LZMA, Deflate64), split and spanned archives, and updating an archive in place.
- TAR: GNU sparse files (read as `other`), bzip2 and xz compression.
- Extraction does not restore owners. Symlinks are written only where the OS allows it; `add_tree`
  skips them on Windows.

## Development

`make test` runs the suite, `make example` runs the example, `make lint` checks the sources and
`make docs` regenerates the API documentation. `python3 tests/crosscheck.py` regenerates the
archives in `tests/samples` (written by Python, Info-ZIP and GNU tar) and what Python reads from
them. `sh bench/crosscheck.sh` checks the other direction: archives written by this package must
read and extract the same with Python, `unzip`, GNU tar and bsdtar. `python3 bench/bench.py`
runs the benchmarks.

## License

[MIT](LICENSE).
