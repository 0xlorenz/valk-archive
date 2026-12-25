# valk-archive

Safe, streaming ZIP and TAR archives in pure Valk — read, create, and extract `.zip`, `.tar`, `.tar.gz`, and `.tar.zst` with built-in path-traversal protection.

**[Example](example/) · [API Reference](docs/api.md) · [Full API](docs/api-full.md)**

## Install

Requires Valk 0.12.0 or newer.

```sh
vman install github.com/0xlorenz/valk-archive
```

## Quick start

Whole directories and automatic format detection take one line:

```rust
use archive

archive.extract("release.tar.gz", "out") ! panic(E.message)
archive.create("backup.zip", "photos") ! panic(E.message)
let entries = archive.list("release.tar.zst") ! panic(E.message)
```

Read and write ZIP or TAR archives entry by entry (or stream directly over any `io.Reader` / `io.Writer`):

```rust
// Write a ZIP with deflate, stored, Zstandard, or unknown-size streaming entries
let zip = archive.ZipWriter.create("site.zip") ! panic(E.message)
zip.add("index.html", html) ! panic(E.message)
zip.add("fast.json", json, archive.Options { compression: archive.Compression.zstd, level: 3 }) ! panic(E.message)
let live = zip.open_entry("live.log") ! panic(E.message)
live.write("line 1\n") ! panic(E.message)
live.close() ! panic(E.message)
zip.add_tree("assets", "assets/") ! panic(E.message)
zip.close() ! panic(E.message)

// Stream a .tar.gz or .tar.zst in O(1) memory
let tar = archive.TarReader.open("backup.tar.gz") ! panic(E.message)
while true {
    let entry = tar.next() ! panic(E.message)
    if !isset(entry) : break
    if entry.is_file() : println(entry.name + ": " + (tar.read() ! panic(E.message)))
}
```

## Highlights

- **Auto-detected formats** — Recognizes ZIP (including self-extractors), TAR, `.tar.gz`/`.tgz`, and `.tar.zst`/`.tzst` by magic bytes (`detect`, `detect_file`, `extract`, `list`, `create`).
- **Full ZIP support** — Stored, deflate, and Zstandard (method 93), ZIP64, random-access central directory, hardware-accelerated CRC-32, UTF-8/Info-ZIP/CP437 names, Unix modes, extended/NTFS timestamps, and `open_entry` streaming.
- **Full TAR support** — Streaming O(1)-memory gzip and Zstandard decompression/compression, PAX headers (nanosecond mtimes, >8 GiB files, custom `pax_attr`), ustar, GNU long names/links, symlinks, hardlinks, and FIFOs.
- **Safe extraction by default** — Zero `@unsafe` blocks; rejects path traversal (`..`, absolute paths, drive letters, NUL bytes, symlink/hardlink escapes & loops) with `unsafe_path`, sanitizes permission bits, and enforces DoS caps.
- **Zero-copy & reusable handles** — Zero-copy `read_view`, buffer-reusing `read_in`, streaming `read_into`, and `reset*()` across `ZipReader`, `ZipWriter`, `TarReader`, and `TarWriter` (sharing `archive.Writer`).
- **Typed errors** — `archive.Error` reports `.format`, `.checksum`, `.unsupported`, `.unsafe_path`, `.missing`, and `.io`.

<details>
<summary><strong>Ergonomic vs. high-performance APIs</strong></summary>

| Task | Ergonomic API | High-Performance API |
| :--- | :--- | :--- |
| Whole archive | `extract`, `extract_bytes`, `list`, `list_bytes`, `create` | Pass `ExtractOptions` (`max_entries`, `max_total_size`, `max_file_size`, `max_ratio`, `include`/`exclude` globs) |
| Read ZIP entry | `zip.read(name)`, `zip.has(name)`, `zip.entry_names()` | `read_view(name)` (zero-copy stored `&[u8]`), `read_in(name, buf)`, `read_into(name, w)`, `read_entry*` (skips name lookup) |
| Read TAR entry | `tar.read()`, `tar.stream()` | `tar.read_in(buf)`, `tar.read_into(w, max_size)` (O(1) memory for `.tar.gz` & `.tar.zst`) |
| Write archive | `add`, `add_file`, `add_dir`, `add_tree`, `in_memory()` | `add_from(name, reader, size)`, `zip.open_entry(name)` (ZIP64 streaming `io.Writer`), `TarWriter.new_zstd` |
| Reuse handles | Open/create per archive | `ZipWriter.reset`, `ZipReader.reset_bytes`, `TarWriter.reset` / `reset_zstd`, `TarReader.reset` / `reset_bytes` |

</details>

<details>
<summary><strong>Entry options, extraction limits &amp; format notes</strong></summary>

- **`Entry` metadata**: `name`, `kind` (`file`, `directory`, `symlink`, `hardlink`, `fifo`, `other` + `is_*()`), `size`, `mode`, `mtime`, `mtime_nsec`, `link`, ZIP `crc`/`method`/`comment`/`extra_field(id)`, and TAR/Unix `uid`/`gid`/`uname`/`gname`/`pax_attr(key)`.
- **`archive.Options`** (writing): `mode` (`0` = defaults), `mtime` (`null` = now), `mtime_nsec`, `compress` (`true`), `level` (`6`, 1–9), `compression` (`.deflate` or `.zstd`), `comment`, `extra`, `uid`/`gid`, `uname`/`gname`, `pax`.
- **`archive.ExtractOptions`** (extracting): `max_entries` (`100000`), `max_total_size` (`1 GiB`), `max_file_size` (`0`), `max_ratio` (`0`), `preserve_permissions` (`true`), `preserve_mtime` (`false`), `strip_components` (`0`), `overwrite` (`.replace` / `.skip` / `.error`), `allow_symlinks` (`true`), `allow_hardlinks` (`true`), `include` / `exclude` globs (`archive.glob_match`), `filter` predicate.
- **Safety notes**: ZIP archives are validated completely before writing; TAR streams validate entries as they arrive. Hard links extract as bounded copies; devices/FIFOs are skipped.
- **Not supported**: ZIP encryption, compression methods other than stored/deflate/zstd, split/spanned ZIPs, in-place updates; TAR GNU sparse files (read as `other`), bzip2/xz; restoring file owners (and `add_tree` skips symlinks on Windows).

</details>

<details>
<summary><strong>Benchmarks</strong></summary>

1,201 files (360 MB total: 1,000 × 100 KB logs, 200 × 250 KB random files, 1 × 200 MB log) on tmpfs, best of 3 runs, deflate level 6 (`valk.compress` is pure Valk; Python uses zlib). Reproduce with `python3 bench/bench.py`.

| Task | valk-archive | Info-ZIP / GNU tar | Python 3.14 |
| :--- | :---: | :---: | :---: |
| Create `.zip` | 16.3 s | 16.4 s (`zip -r`) | 7.4 s (`zipfile`) |
| Extract `.zip` | 1.12 s | 1.28 s (`unzip`) | 0.39 s |
| Create `.tar.gz` | 16.5 s | 16.2 s (`tar -czf`) | 11.0 s (`tarfile`) |
| Extract `.tar.gz` | 1.40 s | 0.54 s (`tar -xzf`) | 0.45 s |
| Create `.tar` | 0.21 s | 0.18 s | 0.19 s |
| Extract `.tar` | 0.22 s | 0.18 s | 0.26 s |

</details>

## Development

```sh
make test                    # Run the test suite
make example                 # Run the included example
make lint                    # Lint with --deny-warnings
make docs                    # Regenerate docs/api.md and docs/api-full.md
python3 tests/crosscheck.py  # Regenerate Python/Info-ZIP/GNU tar interop samples
sh bench/crosscheck.sh       # Verify output with Python, unzip, GNU tar & bsdtar
python3 bench/bench.py       # Run benchmarks
```

## License

[MIT](LICENSE).
