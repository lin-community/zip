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
- **Safe Extraction & Zip-Bomb Protection**: Validates all entry paths before touching the filesystem (rejecting empty paths, NUL/control bytes including `0x7F`, absolute/UNC paths, Windows drive prefixes, colons, `..` traversal, Windows trailing spaces/dots, reserved device names, and symlinks) and enforces configurable `SecurityLimits` (`maxEntries`, `maxEntryBytes`, `maxTotalBytes`, `maxCompressionRatio`, `minRatioCheckBytes`, `allowSymlinks`) via `Archive.OpenWithLimits`, `ReadEntrySecure`, `ExtractToSecure`, and `ValidateCompressionRatio`.
- **Pure-Lin Boundary**: No FFI, no `unsafe`, no native libraries; all dependencies are pure-Lin packages (see [Dependencies](#dependencies)).
- **Cross-Target Support**: Filesystem helpers (`Archive.OpenFile`, `ExtractTo`, `ExtractToWithLimits`, `ExtractToSecure`, `Writer.WriteToFile`, and `ZipStreamWriter.WriteToFile`) live in `zip_fs.lin` behind `@file:When(BuildTarget.HAS_FS)`, so all in-memory archive, streaming, ZIP64, and validation APIs compile cleanly on targets without a filesystem such as `js-none`.

## Dependencies

| Package | Version | Purpose |
| :--- | :--- | :--- |
| `lin-community/gzip` | `>=0.3.1` | Pure-Lin RFC 1951 DEFLATE codec and IEEE 802.3 CRC-32 (bounded decompression APIs + `Crc32Bytes`) |

Since `0.1.1`, `zip` reuses the published pure-Lin `lin-community/gzip` package instead of embedding duplicate DEFLATE/CRC-32 implementations, remaining pure Lin with no FFI or path dependencies.

## Installation

Add `lin-community/zip` to your `lin.toml`:

```toml
[dependencies]
"lin-community/zip" = "0.1.3"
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
- `Writer`: `New`, `NewZip64`, `SetForceZip64`, `SetComment`, `AddStore`, `AddDeflate`, `AddBytes`, `AddText`, `AddDir`, `Finish`, `WriteToFile`.
- `ZipStreamWriter`: `New`, `NewZip64`, `SetForceZip64`, `SetComment`, `BeginEntry`, `WriteChunk`, `WriteChunkSlice`, `EndEntry`, `AddDir`, `Finish`, `WriteToFile`.
- `Archive`: `Open`, `OpenWithLimits`, `OpenFile`, `IsZip64`, `Entries`, `EntryNames`, `TotalUncompressedBytes`, `Comment`, `Find`, `ReadEntry`, `ReadEntryWithLimit`, `ReadEntrySecure`, `Read`, `ReadText`, `ExtractTo`, `ExtractToWithLimits`, `ExtractToSecure`.
- `Entry`: `name`, `method`, `crc32`, `compressedSize`, `uncompressedSize`, `compressedSize64`, `uncompressedSize64`, `localHeaderOffset64`, `isZip64`, `modTime`, `modDate`, `flags`, `externalAttr`, `localHeaderOffset`, `comment`, `IsDir`, `IsSymlink`, `CompressedSize64`, `UncompressedSize64`, `LocalHeaderOffset64`, `MethodName`.
- `SecurityLimits` & Guards: `SecurityLimits.Default()`, `Validate`, `ValidateCompressionRatio`, `ValidateEntryName`, `SafeExtractPath`.
- `Deflate`, `Inflate`, `InflateWithLimit`, `Crc32Bytes`, `BytesToString`, `StringToBytes`: Low-level helpers.
- `ZipError`, `ZipErrorKind`: Structured error reporting (`InvalidFormat`, `UnsupportedMethod`, `CrcMismatch`, `SizeMismatch`, `CorruptDeflate`, `UnsafePath`, `EntryNotFound`, `IoError`, `ZipBomb`).

## Development

```bash
lin fmt --check
lin check --deny-warnings
lin test -v
```

## License

Apache-2.0. See [LICENSE](LICENSE).
