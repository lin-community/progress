# progress

English | [简体中文](README.zh-CN.md)

Zero-dependency terminal progress bars, smooth sub-cell Unicode bars, byte throughput/ETA estimators, and CLI spinners for the [Lin](https://github.com/linlang-dev/lin) programming language.

## Features

- **Progress Bars (`Bar`)**:
  - Built-in `BarStyle` presets: `Ascii` (`[====>    ]`), `Block` (`████░░░░`), `Smooth` (1/8th sub-cell Unicode `▏▎▍▌▋▊▉█`), `Line` (`━━━━────`), plus custom `BarChars`.
  - Discrete item mode (`Bar.New(total)`) and IEC byte mode (`Bar.NewBytes(totalBytes)` formatting counts and throughput in `B`, `KiB`, `MiB/s`, `GiB/s`).
  - Overflow-safe clamping (`0..=total`), zero/indeterminate total (`total <= 0`) safety, `Ratio()`, `Percent()`, `RatePerSec(elapsedMs)`, and `EtaMs(elapsedMs)`.
  - Pure deterministic `RenderAt(elapsedMs)` / `RenderBar()` for reproducible testing alongside live monotonic `Render()`, `Draw()` (`\r` + line + `\u{1B}[K`), and `Finish(doneMsg)`.
- **CLI Spinners (`Spinner`)**:
  - Built-in `SpinnerKind` presets: `Dots` (`⠋⠙⠹⠸⠼⠴⠦⠧⠇⠏`), `Line` (`-`, `\`, `|`, `/`), `Arc` (`◜◠◝◞◡◟`), `Arrow`, `Bounce`, plus `Spinner.Custom(frames)`.
  - `Tick()`, `FrameAt(step)`, `RenderAt(step)`, `Render()`, `Draw()`, and `FinishSymbol(symbol, msg)` / `Finish(symbol, msg)` (e.g. `✓ Done`).
- **Reusable Buffers (`LineBuffer`, `ProgressLineRenderer`)**:
  - `LineBuffer` is an append-only UTF-8 byte buffer with allocation-free integer, byte, rate, and duration formatters plus `Clear()`.
  - Every `*Into` render method appends into the caller-owned `LineBuffer` **without clearing existing contents**; call `buf.Clear()` before reusing a buffer for a replacement frame.
  - `ProgressLineRenderer` caches the terminal width probe and reuses its internal buffer across `RenderAt`/`DrawLineAt` calls.
- **Formatting Helpers (`@NoGC`)**:
  - `FormatDurationMs(ms)` (`00:05`, `02:14`, `1:05:09`)
  - `FormatBytes(bytes)` (`512 B`, `1.5 KiB`, `32.0 MiB`, `2.4 GiB`)
  - Pure math and glyph lookup helpers are annotated `@NoGC` for zero-GC-overhead rendering.

## Installation

```toml
[dependencies]
"lin-community/progress" = "0.1.10"
```

Requires Lin `>=0.22.0`.

```bash
lin fetch
```

## Performance

Measured on Apple Silicon (`aarch64-macos`) with [Lin](https://github.com/linlang-dev/lin) `0.22.0-rc.1` (`lin bench . --opt speed --samples 5 --time 200ms`, `0 unsafe`):

| Benchmark | `0.1.9` Median | `0.1.10` Median | Speedup | `0.1.10` Throughput | B/op | allocs/op |
| :--- | ---: | ---: | ---: | ---: | ---: | ---: |
| `BenchBarRenderAtInto` | 1.3 us | 381.5 ns | 3.41× | 300.0 MB/s | 0 B | 0 |
| `BenchBarRenderAt` | 1.3 us | 516.2 ns | 2.52× | 221.7 MB/s | 112 B | 1 |
| `BenchSpinnerRenderAtInto` | 202.1 ns | 91.0 ns | 2.22× | 251.4 MB/s | 0 B | 0 |
| `BenchFormatDurationMsHotPath` | 171.6 ns | 84.8 ns | 2.02× | 90.0 MB/s | 16 B | 1 |
| `BenchFormatBytesHotPath` | 161.9 ns | 92.5 ns | 1.75× | 164.9 MB/s | 14 B | 1 |

`0.1.10` replaces byte-by-byte `LineBuffer.Append` / `AppendRepeated` loops with bulk `AppendSlice` and 64-repeat `.rodata` track chunks, batches bar statistics into a single stack `Array[U8, 128]` flush, and formats `FormatBytes` / `FormatDurationMs` directly on stack arrays (`2 -> 1` alloc).

## Usage

```lin
import progress

pub fun Main() -> I64 {
	// Byte download progress bar with smooth 1/8th Unicode blocks
	var bar = progress.Bar.NewBytes(33554432)
	bar.SetWidth(20)
	bar.SetStyle(.Smooth)
	bar.SetPrefix("download")
	bar.SetMessage("lin-0.1.0.tar.gz")

	bar.Set(16777216)
	Println(bar.RenderAt(2000))
	// download [██████████          ] 50.0% 16.0 MiB/32.0 MiB 8.0 MiB/s ETA 00:02 lin-0.1.0.tar.gz

	// CLI spinner
	var sp = progress.Spinner.WithMessage(.Dots, "Compiling package")
	sp.Tick()
	Println(sp.Render())
	// ⠙ Compiling package
	Println(sp.FinishSymbol("✓", "Build succeeded"))
	// ✓ Build succeeded
	0
}
```

## License

Apache-2.0
