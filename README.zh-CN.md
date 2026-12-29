# zip

[English](README.md) | 简体中文

纯 Lin 实现的 ZIP/ZIP64 归档与流式数据描述符读写库，面向 [Lin](https://github.com/linlang-dev/lin) `>=0.22.0`。

## 核心特性

- **Store 与 Deflate**：完整支持压缩方法 `0`（Store）与方法 `8`（RFC 1951 Deflate）。
  - 通过轻量封装（`Deflate`、`Inflate`、`InflateWithLimit`、`Crc32Bytes`）将原始 DEFLATE 编解码与 IEEE 802.3 CRC-32 委托给纯 Lin 包 `lin-community/gzip`。
  - 支持解压 Store（`BTYPE=0`）、固定 Huffman（`BTYPE=1`）与动态 Huffman（`BTYPE=2`）块，并在解压过程中增量强制输出字节上限以防解压炸弹。
- **ZIP64 支持**：完整解析与写出 ZIP64 扩展信息字段（`0x0001`）、ZIP64 EOCD（`0x06064B50`）与 ZIP64 EOCD Locator（`0x07064B50`）；超出 32 位尺寸/偏移或 65,535 条目时自动升级，并支持 `Writer.NewZip64()` / `SetForceZip64(true)` 显式启用。
- **流式写入器（`ZipStreamWriter`）**：写出携带通用位标志 `0x0008` 的本地文件头与尾部数据描述符（`0x08074B50`，支持 32 位与 ZIP64 64 位）；在 `WriteChunk` / `WriteChunkSlice` 过程中增量计算 IEEE 802.3 CRC-32，`METHOD_STORE` 无需条目级整块缓冲。
- **归档读取**：解析 EOCD、ZIP64 EOCD/Locator、中央目录文件头、本地文件头、尾部数据描述符与条目元数据（32/64 位），并校验解压尺寸与 IEEE 802.3 CRC-32。
- **安全解包与压缩炸弹防护**：落盘前严格校验条目路径（拒绝空路径、NUL/控制字节含 `0x7F`、绝对/UNC 路径、Windows 盘符前缀、冒号、`..` 穿越、Windows 尾随空格/点、保留设备名与符号链接），并通过 `SecurityLimits`（`maxEntries`、`maxEntryBytes`、`maxTotalBytes`、`maxCompressionRatio`、`minRatioCheckBytes`、`allowSymlinks`）配合 `Archive.OpenWithLimits`、`ReadEntrySecure`、`ExtractToSecure` 与 `ValidateCompressionRatio` 防护压缩炸弹。
- **纯 Lin 边界**：零 FFI、零 `unsafe`、零原生动态库依赖。
- **跨目标支持**：文件系统辅助 API（`Archive.OpenFile`、`ExtractTo`、`ExtractToWithLimits`、`ExtractToSecure`、`Writer.WriteToFile` 与 `ZipStreamWriter.WriteToFile`）位于受 `@file:When(BuildTarget.HAS_FS)` 保护的 `zip_fs.lin` 中，因此所有内存归档、流式写入、ZIP64 与校验 API 均可直接在 `js-none` 等无文件系统目标上编译。

## 依赖

| 包名 | 版本 | 用途 |
| :--- | :--- | :--- |
| `lin-community/gzip` | `>=0.3.1` | 纯 Lin RFC 1951 DEFLATE 编解码与 IEEE 802.3 CRC-32（含受限解压 API 与 `Crc32Bytes`） |

自 `0.1.1` 起，`zip` 已移除内置重复的 DEFLATE/CRC-32 实现，改为复用已发布的纯 Lin 包 `lin-community/gzip`，保持纯 Lin 且无 FFI 或 path 依赖。

## 安装

在 `lin.toml` 中添加依赖：

```toml
[dependencies]
"lin-community/zip" = "0.1.3"
```

随后拉取并构建：

```bash
lin fetch
lin build
```

## 使用示例

```lin
import zip

pub fun Main() -> I64 {
	// 1. 写入 ZIP 归档（Store + Deflate）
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

	// 2. 打开并列出条目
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

	// 3. 读取条目并校验 CRC-32
	match arch.ReadText("docs/notes.txt") {
		.Ok(text) => Println(text)
		.Err(e) => Println("read error: " + e.ToString())
	}

	// 4. 安全解包（拦截 Zip Slip / 路径穿越）
	match arch.ExtractTo("./out") {
		.Ok(_) => Println("extracted safely")
		.Err(e) => Println("extract error: " + e.ToString())
	}
	0
}
```

## API 概览

- `METHOD_STORE`、`METHOD_DEFLATE`：压缩方法常量（`0`、`8`）。
- `Writer`：`New`、`NewZip64`、`SetForceZip64`、`SetComment`、`AddStore`、`AddDeflate`、`AddBytes`、`AddText`、`AddDir`、`Finish`、`WriteToFile`。
- `ZipStreamWriter`：`New`、`NewZip64`、`SetForceZip64`、`SetComment`、`BeginEntry`、`WriteChunk`、`WriteChunkSlice`、`EndEntry`、`AddDir`、`Finish`、`WriteToFile`。
- `Archive`：`Open`、`OpenWithLimits`、`OpenFile`、`IsZip64`、`Entries`、`EntryNames`、`TotalUncompressedBytes`、`Comment`、`Find`、`ReadEntry`、`ReadEntryWithLimit`、`ReadEntrySecure`、`Read`、`ReadText`、`ExtractTo`、`ExtractToWithLimits`、`ExtractToSecure`。
- `Entry`：`name`、`method`、`crc32`、`compressedSize`、`uncompressedSize`、`compressedSize64`、`uncompressedSize64`、`localHeaderOffset64`、`isZip64`、`modTime`、`modDate`、`flags`、`externalAttr`、`localHeaderOffset`、`comment`、`IsDir`、`IsSymlink`、`CompressedSize64`、`UncompressedSize64`、`LocalHeaderOffset64`、`MethodName`。
- `SecurityLimits` 与校验函数：`SecurityLimits.Default()`、`Validate`、`ValidateCompressionRatio`、`ValidateEntryName`、`SafeExtractPath`。
- 底层辅助函数：`Deflate`、`Inflate`、`InflateWithLimit`、`Crc32Bytes`、`BytesToString`、`StringToBytes`。
- 错误类型：`ZipError`、`ZipErrorKind`（`InvalidFormat`、`UnsupportedMethod`、`CrcMismatch`、`SizeMismatch`、`CorruptDeflate`、`UnsafePath`、`EntryNotFound`、`IoError`、`ZipBomb`）。

## 开发与测试

```bash
lin fmt --check
lin check --deny-warnings
lin test -v
```

## 许可证

Apache-2.0，详见 [LICENSE](LICENSE)。
