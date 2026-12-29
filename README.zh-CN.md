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
- **硬件加速 CRC-32 与 SIMD EOCD 扫描（`0.1.5`）**：在 ARM64（`PMULL`）/ x86-64（`PCLMULQDQ`）上通过 `core.cpu.Clmul64Raw` 执行 64 字节并行 IEEE 802.3 CRC-32 折叠（`2.78–2.87 GB/s`、`0 B / 0 allocs`），在 `wasm32-wasi`/`js-none` 等目标自动回退至编译期常量 slicing-by-8；配套 `core.simd.U8x16` 逆向 EOCD 扫描、栈数组小端头编码与零分配 `ValidateEntryName` 快速路径。
- **零拷贝与复用缓冲 API（`0.1.5`）**：新增 `Archive.ReadStoredSlice`、`Archive.ReadEntryInto`、`Archive.ReadEntryWithLimitInto`、`Writer.WithCapacity`、`Writer.AddSlice`、`Writer.SetCompressionLevel`、`Writer.FinishInto`、`ZipStreamWriter.WithCapacity`（原地 `Finish`）、`Crc32Slice` 与 `DeflateLevel`。
- **安全解包与压缩炸弹防护**：落盘前严格校验条目路径（拒绝空路径、NUL/控制字节含 `0x7F`、绝对/UNC 路径、Windows 盘符前缀、冒号、`..` 穿越、Windows 尾随空格/点、保留设备名与符号链接），并通过 `SecurityLimits`（`maxEntries`、`maxEntryBytes`、`maxTotalBytes`、`maxCompressionRatio`、`minRatioCheckBytes`、`allowSymlinks`）配合 `Archive.OpenWithLimits`、`ReadEntrySecure`、`ExtractToSecure` 与 `ValidateCompressionRatio` 防护压缩炸弹。
- **纯 Lin 边界**：零 FFI、零原生动态库依赖；`src/accel.lin` 中的 `core.cpu`/`core.simd`/`core.mem` 底层加速均隔离在带 `// SAFETY:` 审计注释的边界检查路径中，完整支持 `native`、`x86_64-linux`、`x86_64-windows`、`wasm32-wasi` 与 `js-none`。
- **跨目标支持**：文件系统辅助 API（`Archive.OpenFile`、`ExtractTo`、`ExtractToWithLimits`、`ExtractToSecure`、`Writer.WriteToFile` 与 `ZipStreamWriter.WriteToFile`）位于受 `@file:When(BuildTarget.HAS_FS)` 保护的 `zip_fs.lin` 中，因此所有内存归档、流式写入、ZIP64 与校验 API 均可直接在 `js-none` 等无文件系统目标上编译。

## 依赖

| 包名 | 版本 | 用途 |
| :--- | :--- | :--- |
| `lin-community/gzip` | `>=0.3.3` | 纯 Lin RFC 1951 DEFLATE 编解码（紧凑 U16 哈希表、64 位解压快循环、受限解压） |

自 `0.1.1` 起，`zip` 已移除内置重复的 DEFLATE 实现，改为复用已发布的纯 Lin 包 `lin-community/gzip`，保持纯 Lin 且无 FFI 或 path 依赖。

## 基准测试

测试环境：Apple M6，`Lin 0.22.0-rc.1 --opt speed`（`lin bench --opt speed --samples 5 --time 200ms`），以及 1 MiB（`256x4KiB`）对比 Go `1.27.5` `archive/zip` 与 Python `3.15.2` `zipfile`：

| 基准项 | `zip 0.1.4` | `zip 0.1.5` | 加速比 | Go `1.27.5` | Python `3.15.2` |
|---|---:|---:|---:|---:|---:|
| `crc32_slice_64k`（`0 allocs`） | — | **21.9 us (2.78 GB/s)** | — | — | — |
| `store_write_16x4k` / `WithCap+Into` | 228.9 us (273 MB/s) | 62.5 / **39.1 us (1.56 GB/s)** | 3.66x / **5.85x** | — | — |
| `store_read_16x4k` / `ReadStoredSlice` | 180.3 us (347 MB/s) | 38.0 / **34.3 us (1.78 GB/s)** | 4.74x / **5.26x** | — | — |
| `stream_store_write_16x4k` | 237.6 us (263 MB/s) | **46.1 us (1.32 GB/s)** | **5.15x** | — | — |
| `deflate_write_16x4k` | 1.4 ms (43.5 MB/s) | **582.1 us (107.4 MB/s)** | **2.41x** | — | — |
| `deflate_read_16x4k` | 426.9 us (146 MB/s) | **159.6 us (391.5 MB/s)** | **2.67x** | — | — |
| 1 MiB（`256x4KiB`）STORE Write / `WithCap+Into` | 3,003 us (333 MB/s) | 741 / **609 us (1.64 GB/s)** | 4.05x / **4.93x** | 432 us (2.32 GB/s) | 945 us (1.06 GB/s) |
| 1 MiB（`256x4KiB`）STORE StreamWrite | 3,535 us (283 MB/s) | **659 us (1.52 GB/s)** | **5.36x** | — | 945 us (1.06 GB/s) |
| 1 MiB（`256x4KiB`）STORE Open+Read / `ReadStoredSlice` | 2,399 us (417 MB/s) | 550 / **444 us (2.25 GB/s)** | 4.36x / **5.40x** | 517 us (1.93 GB/s) | 993 us (1.01 GB/s) |
| 1 MiB（`256x4KiB`）DEFLATE Open+Read | 4,926 us (203 MB/s) | **3,136 us (319 MB/s)** | **1.57x** | 1,408 us (710 MB/s) | 1,738 us (576 MB/s) |

## 安装

在 `lin.toml` 中添加依赖：

```toml
[dependencies]
"lin-community/zip" = "0.1.5"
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
- `Writer`：`New`、`WithCapacity`、`NewZip64`、`SetForceZip64`、`SetCompressionLevel`、`SetComment`、`AddStore`、`AddDeflate`、`AddBytes`、`AddSlice`、`AddText`、`AddDir`、`Finish`、`FinishInto`、`WriteToFile`。
- `ZipStreamWriter`：`New`、`WithCapacity`、`NewZip64`、`SetForceZip64`、`SetComment`、`BeginEntry`、`WriteChunk`、`WriteChunkSlice`、`EndEntry`、`AddDir`、`Finish`、`WriteToFile`。
- `Archive`：`Open`、`OpenWithLimits`、`OpenFile`、`IsZip64`、`Entries`、`EntryNames`、`TotalUncompressedBytes`、`Comment`、`Find`、`ReadEntry`、`ReadEntryWithLimit`、`ReadEntrySecure`、`ReadEntryInto`、`ReadEntryWithLimitInto`、`ReadStoredSlice`、`Read`、`ReadText`、`ExtractTo`、`ExtractToWithLimits`、`ExtractToSecure`。
- `Entry`：`name`、`method`、`crc32`、`compressedSize`、`uncompressedSize`、`compressedSize64`、`uncompressedSize64`、`localHeaderOffset64`、`isZip64`、`modTime`、`modDate`、`flags`、`externalAttr`、`localHeaderOffset`、`comment`、`IsDir`、`IsSymlink`、`CompressedSize64`、`UncompressedSize64`、`LocalHeaderOffset64`、`MethodName`。
- `SecurityLimits` 与校验函数：`SecurityLimits.Default()`、`Validate`、`ValidateCompressionRatio`、`ValidateEntryName`、`SafeExtractPath`。
- 底层辅助函数：`Deflate`、`DeflateLevel`、`Inflate`、`InflateWithLimit`、`Crc32Bytes`、`Crc32Slice`、`BytesToString`、`StringToBytes`。
- 错误类型：`ZipError`、`ZipErrorKind`（`InvalidFormat`、`UnsupportedMethod`、`CrcMismatch`、`SizeMismatch`、`CorruptDeflate`、`UnsafePath`、`EntryNotFound`、`IoError`、`ZipBomb`）。

## 开发与测试

```bash
lin fmt --check
lin check --deny-warnings
lin test -v
```

## 许可证

Apache-2.0，详见 [LICENSE](LICENSE)。
