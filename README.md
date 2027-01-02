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

Measured with the official `Lin 0.22.0` toolchain (`lin bench --opt speed --samples 5 --time 200ms`) on `aarch64-macos` (`zip 0.1.8`):

| Benchmark | `zip 0.1.8` Median | Throughput | B/op | allocs/op |
|---|---:|---:|---:|---:|
| `crc32_slice_64k` | **21.2 us** | **2.88 GB/s** | 0 B | 0 |
| `store_write_16x4k` / `store_withcap_into_16x4k` | 46.4 / **37.0 us** | 1.32 / **1.65 GB/s** | 315.5 / 66.8 KB | 12 / 4 |
| `store_read_16x4k` / `store_read_slice_16x4k` | 34.6 / **29.3 us** | 1.77 / **2.08 GB/s** | 66.5 / 1.8 KB | 50 / 18 |
| `deflate_write_16x4k` | **592.5 us** | **105.5 MB/s** | 615.6 KB | 444 |
| `deflate_read_16x4k` | **167.4 us** | **373.3 MB/s** | 114.8 KB | 193 |
| `zip64_store_write_16x4k` | **56.8 us** | **1.07 GB/s** | 316.4 KB | 12 |
| `zip64_store_read_16x4k` | **42.7 us** | **1.43 GB/s** | 66.5 KB | 50 |
| `stream_store_write_16x4k` | **45.9 us** | **1.33 GB/s** | 250.0 KB | 12 |
| `stream_deflate_write_16x4k` | **689.8 us** | **90.6 MB/s** | 616.8 KB | 446 |

## Installation

Add `lin-community/zip` to your `lin.toml`:

```toml
[dependencies]
"lin-community/zip" = "0.1.8"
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
