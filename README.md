# zip

Pure-Lin ZIP archive reader and writer library for the [Lin](https://github.com/linlang-dev/lin) programming language.

纯 Lin 实现的 ZIP 归档读写库，支持 Store（方法 0）与 Deflate（方法 8）压缩、CRC-32 完整性校验与 Zip Slip 路径穿越防护。

## Features / 核心特性

- **Store & Deflate**: Full support for compression method `0` (Store) and method `8` (RFC 1951 Deflate).
  - Supports inflating stored (`BTYPE=0`), fixed Huffman (`BTYPE=1`), and dynamic Huffman (`BTYPE=2`) blocks.
  - Compresses with LZ77 hash-chain matching + fixed Huffman coding, automatically falling back to stored blocks on incompressible data.
- **Archive Reading**: Parses End of Central Directory (EOCD), Central Directory File Headers, Local File Headers, entry metadata, and verifies uncompressed size and IEEE 802.3 CRC-32 checksums.
- **Safe Extraction (Zip Slip Protection)**: Validates all entry paths before touching the filesystem, rejecting empty paths, null bytes, control characters, absolute paths (`/` or `\`), Windows drive prefixes (`C:`), colons, `..` traversal components, Windows trailing spaces/dots, reserved device names (`CON`, `NUL`, `COM1..9`, `LPT1..9`, ...), and symbolic-link entries. Local-file-header names, CRCs, and sizes are cross-checked against the Central Directory.
- **Decompression Bomb Limits**: `Inflate`, `ReadEntry`, and `ExtractTo` default to a 256 MiB per-entry uncompressed cap; use `InflateWithLimit` / `ReadEntryWithLimit` for custom limits. Writer APIs return errors instead of truncating names over 65535 bytes or offsets/sizes over 32 bits.
- **Archive Writing**: Builds valid ZIP archives in memory or directly to disk with Store/Deflate entries, directory entries, UTF-8 filename flags, CRC-32, Central Directory, and EOCD comments.
- **Zero External Dependencies**: Self-contained pure-Lin implementation.

### Note on DEFLATE Implementation / 关于 DEFLATE 实现的说明

`zip` initially attempted to depend on `lin-community/gzip` via `lin.toml`, but package fetching (`lin add` / `lin fetch`) failed in the build environment due to filesystem permission errors when cloning/writing into `.lin/deps` (`error[PKG003]` / `error[PKG005]`). Therefore, `zip` embeds a clean, zero-dependency pure-Lin RFC 1951 DEFLATE codec (`src/deflate.lin`) directly inside the package.

`zip` 最初尝试通过 `lin.toml` 依赖 `lin-community/gzip`，但在当前构建环境中 `lin add` / `lin fetch` 在拉取索引与检出 `.lin/deps` 时遇到权限错误（`error[PKG003]` / `error[PKG005]`）。因此 `zip` 内置了零外部依赖的纯 Lin RFC 1951 DEFLATE 编解码器（`src/deflate.lin`）。

## Installation / 安装

Add `lin-community/zip` to your `lin.toml`:

```toml
[dependencies]
"lin-community/zip" = "0.1.1"
```

Then fetch and build:

```bash
lin fetch
lin build
```

## Usage / 使用示例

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

## API Overview / API 概览

- `METHOD_STORE`, `METHOD_DEFLATE`: Compression method constants (`0`, `8`).
- `Writer`: `New`, `SetComment`, `AddStore`, `AddDeflate`, `AddBytes`, `AddText`, `AddDir`, `Finish`, `WriteToFile`.
- `Archive`: `Open`, `OpenFile`, `Entries`, `EntryNames`, `Comment`, `Find`, `ReadEntry`, `ReadEntryWithLimit`, `Read`, `ReadText`, `ExtractTo`.
- `Entry`: `name`, `method`, `crc32`, `compressedSize`, `uncompressedSize`, `modTime`, `modDate`, `flags`, `externalAttr`, `localHeaderOffset`, `comment`, `IsDir`, `MethodName`.
- `ValidateEntryName`, `SafeExtractPath`: Zip Slip / path traversal validators.
- `Deflate`, `Inflate`, `InflateWithLimit`, `Crc32Bytes`, `BytesToString`, `StringToBytes`: Low-level helpers.
- `ZipError`, `ZipErrorKind`: Structured error reporting (`InvalidFormat`, `UnsupportedMethod`, `CrcMismatch`, `SizeMismatch`, `CorruptDeflate`, `UnsafePath`, `EntryNotFound`, `IoError`).

## Development / 开发与测试

```bash
lin fmt --check
lin check --deny-warnings
lin test -v
```

## License / 许可证

Apache-2.0. See [LICENSE](LICENSE).
