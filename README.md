# zip

English | [简体中文](README.zh-CN.md)

Pure-Lin ZIP/ZIP64 archive reader, writer, and streaming Data Descriptor writer for the [Lin](https://github.com/linlang-dev/lin) programming language (`>=0.22.0`).

## Features

- **Store & Deflate**: Full support for compression method `0` (Store) and method `8` (RFC 1951 Deflate).
  - Delegates raw DEFLATE compression/decompression and IEEE 802.3 CRC-32 to the pure-Lin `lin-community/gzip` codec via thin wrappers (`Deflate`, `Inflate`, `InflateWithLimit`, `Crc32Bytes`).
  - Supports inflating stored (`BTYPE=0`), fixed Huffman (`BTYPE=1`), and dynamic Huffman (`BTYPE=2`) blocks, with bounded output enforced incrementally against decompression bombs.
- **ZIP64 Support**: Full parsing and writing of ZIP64 Extended Information extra fields (`0x0001`), ZIP64 End of Central Directory Record (`0x06064B50`), and ZIP64 End of Central Directory Locator (`0x07064B50`), with automatic upgrade beyond 32-bit sizes/offsets or 65,535 entries and explicit `Writer.NewZip64()` / `SetForceZip64(true)` support.
- **Streaming Writer (`ZipStreamWriter`)**: Emits Local File Headers with general-purpose bit flag `0x0008` and trailing Data Descriptors (`0x08074B50`, 32-bit or ZIP64 64-bit), computing IEEE 802.3 CRC-32 incrementally across `WriteChunk` / `WriteChunkSlice` calls with zero entry-level buffering for `METHOD_STORE`.
- **Archive Reading**: Parses EOCD, ZIP64 EOCD/Locator, Central Directory File Headers, Local File Headers, trailing Data Descriptors, entry metadata (32-bit and 64-bit), and verifies uncompressed size and IEEE 802.3 CRC-32 checksums.
- **Hardware-Accelerated CRC-32 & SIMD EOCD Scanner (`0.1.5`)**: Uses `core.cpu.Clmul64Raw` (`PMULL` on ARM64 / `PCLMULQDQ` on x86-64) for 64-byte parallel IEEE 802.3 CRC-32 folding (`2.78–2.87 GB/s`, `0 B / 0 allocs`) with portable compile-time slicing-by-8 fallback on `wasm32-wasi`/`js-none`, backward `core.simd.U8x16` EOCD scanning, stack-array LE header codecs, and zero-alloc `ValidateEntryName` fast path.
- **Zero-Copy & Reusable-Buffer APIs (`0.1.5`)**: `Archive.ReadStoredSlice`, `Archive.ReadEntryInto`, `Archive.ReadEntryWithLimitInto`, `Writer.WithCapacity`, `Writer.AddSlice`, `Writer.SetCompressionLevel`, `Writer.FinishInto`, `ZipStreamWriter.WithCapacity` (with in-place `Finish`), `Crc32Slice`, and `DeflateLevel`.
- **Safe Extraction & Zip-Bomb Protection**: Validates all entry paths before touching the filesystem (rejecting empty paths, NUL/control bytes including `0x7F`, absolute/UNC paths, Windows drive prefixes, colons, `..` traversal, Windows trailing spaces/dots, reserved device names, and symlinks) and enforces configurable `SecurityLimits` (`maxEntries`, `maxEntryBytes`, `maxTotalBytes`, `maxCompressionRatio`, `minRatioCheckBytes`, `allowSymlinks`) via `Archive.OpenWithLimits`, `ReadEntrySecure`, `ExtractToSecure`, and `ValidateCompressionRatio`.
- **Pure-Lin Boundary**: No FFI, no native libraries; all dependencies are pure-Lin packages (see [Dependencies](#dependencies)). Low-level `core.cpu`/`core.simd`/`core.mem` acceleration in `src/accel.lin` is isolated behind `// SAFETY:`-audited bounds checks and compiles cleanly across `native`, `x86_64-linux`, `x86_64-windows`, `wasm32-wasi`, and `js-none`.
- **Cross-Target Support**: Filesystem helpers (`Archive.OpenFile`, `ExtractTo`, `ExtractToWithLimits`, `ExtractToSecure`, `Writer.WriteToFile`, and `ZipStreamWriter.WriteToFile`) live in `zip_fs.lin` behind `@file:When(BuildTarget.HAS_FS)`, so all in-memory archive, streaming, ZIP64, and validation APIs compile cleanly on targets without a filesystem such as `js-none`.

## Dependencies

| Package | Version | Purpose |
| :--- | :--- | :--- |
| `lin-community/gzip` | `>=0.3.3` | Pure-Lin RFC 1951 DEFLATE codec (compact U16 hash tables, 64-bit inflate fast-loop, bounded decompression) |

Since `0.1.1`, `zip` reuses the published pure-Lin `lin-community/gzip` package instead of embedding duplicate DEFLATE implementations, remaining pure Lin with no FFI or path dependencies.

## Benchmarks

Measured on Apple M6 with `Lin 0.22.0-rc.1 --opt speed` (`lin bench --opt speed --samples 5 --time 200ms`) and 1 MiB (`256x4KiB`) vs Go `1.27.5` `archive/zip` & Python `3.15.2` `zipfile`:

| Benchmark | `zip 0.1.4` | `zip 0.1.5` | Speedup | Go `1.27.5` | Python `3.15.2` |
|---|---:|---:|---:|---:|---:|
| `crc32_slice_64k` (`0 allocs`) | — | **21.9 us (2.78 GB/s)** | — | — | — |
| `store_write_16x4k` / `WithCap+Into` | 228.9 us (273 MB/s) | 62.5 / **39.1 us (1.56 GB/s)** | 3.66x / **5.85x** | — | — |
| `store_read_16x4k` / `ReadStoredSlice` | 180.3 us (347 MB/s) | 38.0 / **34.3 us (1.78 GB/s)** | 4.74x / **5.26x** | — | — |
| `stream_store_write_16x4k` | 237.6 us (263 MB/s) | **46.1 us (1.32 GB/s)** | **5.15x** | — | — |
| `deflate_write_16x4k` | 1.4 ms (43.5 MB/s) | **582.1 us (107.4 MB/s)** | **2.41x** | — | — |
| `deflate_read_16x4k` | 426.9 us (146 MB/s) | **159.6 us (391.5 MB/s)** | **2.67x** | — | — |
| 1 MiB (`256x4KiB`) STORE Write / `WithCap+Into` | 3,003 us (333 MB/s) | 741 / **609 us (1.64 GB/s)** | 4.05x / **4.93x** | 432 us (2.32 GB/s) | 945 us (1.06 GB/s) |
| 1 MiB (`256x4KiB`) STORE StreamWrite | 3,535 us (283 MB/s) | **659 us (1.52 GB/s)** | **5.36x** | — | 945 us (1.06 GB/s) |
| 1 MiB (`256x4KiB`) STORE Open+Read / `ReadStoredSlice` | 2,399 us (417 MB/s) | 550 / **444 us (2.25 GB/s)** | 4.36x / **5.40x** | 517 us (1.93 GB/s) | 993 us (1.01 GB/s) |
| 1 MiB (`256x4KiB`) DEFLATE Open+Read | 4,926 us (203 MB/s) | **3,136 us (319 MB/s)** | **1.57x** | 1,408 us (710 MB/s) | 1,738 us (576 MB/s) |

## Installation

Add `lin-community/zip` to your `lin.toml`:

```toml
[dependencies]
"lin-community/zip" = "0.1.5"
```

Then fetch and build:

```bash
lin fetch
lin build
```

## Usage

```lin
import zip

pub fun Main() -> I64 {
	// 1. Write a ZIP archive (Store + Deflate)
	var w = zip.Writer.New()
	w.SetComment("Created with lin-community/zip")
	_ = w.AddDir("docs")
	_ = w.AddText("docs/hello.txt", "Hello, Lin!", zip.METHOD_STORE)
	_ = w.AddText("docs/notes.txt", "Repeated text repeated text repeated text", zip.METHOD_DEFLATE)

	let archiveBytes = match w.Finish() {
		.Ok(b) => b
		.Err(e) => {
			Println("write error: " + e.ToString())
			return 1
		}
	}

	// 2. Open and list entries
	let arch = match zip.Archive.Open(archiveBytes) {
		.Ok(a) => a
		.Err(e) => {
			Println("open error: " + e.ToString())
			return 1
		}
	}
	for entry in arch.Entries() {
		Println(entry.name + " (" + entry.MethodName() + ")")
	}

	// 3. Read an entry with CRC-32 verification
	match arch.ReadText("docs/notes.txt") {
		.Ok(text) => Println(text)
		.Err(e) => Println("read error: " + e.ToString())
	}

	// 4. Safely extract to disk (rejects Zip Slip / path traversal)
	match arch.ExtractTo("./out") {
		.Ok(_) => Println("extracted safely")
		.Err(e) => Println("extract error: " + e.ToString())
	}
	0
}
```

## API Overview

- `METHOD_STORE`, `METHOD_DEFLATE`: Compression method constants (`0`, `8`).
- `Writer`: `New`, `WithCapacity`, `NewZip64`, `SetForceZip64`, `SetCompressionLevel`, `SetComment`, `AddStore`, `AddDeflate`, `AddBytes`, `AddSlice`, `AddText`, `AddDir`, `Finish`, `FinishInto`, `WriteToFile`.
- `ZipStreamWriter`: `New`, `WithCapacity`, `NewZip64`, `SetForceZip64`, `SetComment`, `BeginEntry`, `WriteChunk`, `WriteChunkSlice`, `EndEntry`, `AddDir`, `Finish`, `WriteToFile`.
- `Archive`: `Open`, `OpenWithLimits`, `OpenFile`, `IsZip64`, `Entries`, `EntryNames`, `TotalUncompressedBytes`, `Comment`, `Find`, `ReadEntry`, `ReadEntryWithLimit`, `ReadEntrySecure`, `ReadEntryInto`, `ReadEntryWithLimitInto`, `ReadStoredSlice`, `Read`, `ReadText`, `ExtractTo`, `ExtractToWithLimits`, `ExtractToSecure`.
- `Entry`: `name`, `method`, `crc32`, `compressedSize`, `uncompressedSize`, `compressedSize64`, `uncompressedSize64`, `localHeaderOffset64`, `isZip64`, `modTime`, `modDate`, `flags`, `externalAttr`, `localHeaderOffset`, `comment`, `IsDir`, `IsSymlink`, `CompressedSize64`, `UncompressedSize64`, `LocalHeaderOffset64`, `MethodName`.
- `SecurityLimits` & Guards: `SecurityLimits.Default()`, `Validate`, `ValidateCompressionRatio`, `ValidateEntryName`, `SafeExtractPath`.
- `Deflate`, `DeflateLevel`, `Inflate`, `InflateWithLimit`, `Crc32Bytes`, `Crc32Slice`, `BytesToString`, `StringToBytes`: Low-level helpers.
- `ZipError`, `ZipErrorKind`: Structured error reporting (`InvalidFormat`, `UnsupportedMethod`, `CrcMismatch`, `SizeMismatch`, `CorruptDeflate`, `UnsafePath`, `EntryNotFound`, `IoError`, `ZipBomb`).

## Development

```bash
lin fmt --check
lin check --deny-warnings
lin test -v
```

## License

Apache-2.0. See [LICENSE](LICENSE).
