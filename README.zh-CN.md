# progress

[English](README.md) | 简体中文

面向 [Lin](https://github.com/linlang-dev/lin) 编程语言的零依赖终端进度条、平滑子字符 Unicode 进度条、字节吞吐/ETA 估算器以及 CLI 旋转指示器（spinner）。

## 功能特性

- **进度条（`Bar`）**：
  - 内置 `BarStyle` 预设：`Ascii`（`[====>    ]`）、`Block`（`████░░░░`）、`Smooth`（1/8 子字符 Unicode `▏▎▍▌▋▊▉█`）、`Line`（`━━━━────`），并支持自定义 `BarChars`。
  - 支持离散计数模式（`Bar.New(total)`）与 IEC 字节模式（`Bar.NewBytes(totalBytes)`，以 `B`、`KiB`、`MiB/s`、`GiB/s` 格式化计数与吞吐）。
  - 防溢出钳制（`0..=total`）、零/未知总量（`total <= 0`）安全处理，提供 `Ratio()`、`Percent()`、`RatePerSec(elapsedMs)` 与 `EtaMs(elapsedMs)`。
  - 提供用于确定性测试的纯函数 `RenderAt(elapsedMs)` / `RenderBar()`，以及用于实时单调渲染的 `Render()`、`Draw()`（`\r` + 行内容 + `\u{1B}[K`）和 `Finish(doneMsg)`。
- **CLI 旋转指示器（`Spinner`）**：
  - 内置 `SpinnerKind` 预设：`Dots`（`⠋⠙⠹⠸⠼⠴⠦⠧⠇⠏`）、`Line`（`-`、`\`、`|`、`/`）、`Arc`（`◜◠◝◞◡◟`）、`Arrow`、`Bounce`，以及 `Spinner.Custom(frames)`。
  - 提供 `Tick()`、`FrameAt(step)`、`RenderAt(step)`、`Render()`、`Draw()` 与 `FinishSymbol(symbol, msg)` / `Finish(symbol, msg)`（例如 `✓ Done`）。
- **可复用缓冲区（`LineBuffer`、`ProgressLineRenderer`）**：
  - `LineBuffer` 是仅追加的 UTF-8 字节缓冲区，内置零分配的整数、字节、速率与时长格式化器以及 `Clear()`。
  - 所有 `*Into` 渲染方法都会向调用方持有的 `LineBuffer` **追加写入而不会清空已有内容**；复用缓冲区绘制新帧前请先调用 `buf.Clear()`。
  - `ProgressLineRenderer` 缓存终端宽度探测结果，并在多次 `RenderAt`/`DrawLineAt` 调用间复用内部缓冲区。
- **格式化辅助函数（`@NoGC`）**：
  - `FormatDurationMs(ms)`（`00:05`、`02:14`、`1:05:09`）
  - `FormatBytes(bytes)`（`512 B`、`1.5 KiB`、`32.0 MiB`、`2.4 GiB`）
  - 纯数值计算与字形查表辅助函数均已标注 `@NoGC`，降低渲染热路径 GC 开销。

## 安装

请通过 `lin add lin-community/progress` 添加至 `lin.toml`：

```toml
[dependencies]
"lin-community/progress" = "0.1.10"
```

要求 Lin `>=0.22.0`。

```bash
lin fetch
```

## 性能基准

实测环境：Apple Silicon（`aarch64-macos`），[Lin](https://github.com/linlang-dev/lin) `0.22.0-rc.1`（`lin bench . --opt speed --samples 5 --time 200ms`，`0 unsafe`）：

| 基准项 | `0.1.9` 中位数 | `0.1.10` 中位数 | 加速比 | `0.1.10` 吞吐 | B/op | allocs/op |
| :--- | ---: | ---: | ---: | ---: | ---: | ---: |
| `BenchBarRenderAtInto` | 1.3 us | 381.5 ns | 3.41× | 300.0 MB/s | 0 B | 0 |
| `BenchBarRenderAt` | 1.3 us | 516.2 ns | 2.52× | 221.7 MB/s | 112 B | 1 |
| `BenchSpinnerRenderAtInto` | 202.1 ns | 91.0 ns | 2.22× | 251.4 MB/s | 0 B | 0 |
| `BenchFormatDurationMsHotPath` | 171.6 ns | 84.8 ns | 2.02× | 90.0 MB/s | 16 B | 1 |
| `BenchFormatBytesHotPath` | 161.9 ns | 92.5 ns | 1.75× | 164.9 MB/s | 14 B | 1 |

`0.1.10` 将 `LineBuffer.Append` / `AppendRepeated` 逐字节循环替换为批量 `AppendSlice` 与 64 重复 `.rodata` 轨道块，将进度条统计段合并为单次栈 `Array[U8, 128]` 写入，并直接在栈数组上格式化 `FormatBytes` / `FormatDurationMs`（分配次数 `2 -> 1`）。

## 使用示例

```lin
import progress

pub fun Main() -> I64 {
	// 带 1/8 平滑 Unicode 方块的字节下载进度条
	var bar = progress.Bar.NewBytes(33554432)
	bar.SetWidth(20)
	bar.SetStyle(.Smooth)
	bar.SetPrefix("download")
	bar.SetMessage("lin-package.tar.gz")

	bar.Set(16777216)
	Println(bar.RenderAt(2000))
	// download [██████████          ] 50.0% 16.0 MiB/32.0 MiB 8.0 MiB/s ETA 00:02 lin-package.tar.gz

	// CLI 旋转指示器
	var sp = progress.Spinner.WithMessage(.Dots, "Compiling package")
	sp.Tick()
	Println(sp.Render())
	// ⠙ Compiling package
	Println(sp.FinishSymbol("✓", "Build succeeded"))
	// ✓ Build succeeded
	0
}
```

## 许可证

Apache-2.0
