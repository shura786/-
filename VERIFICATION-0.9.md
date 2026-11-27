# WinPerf 0.9 verification

## Changes and resource costs

- PNG selection reads the 33-byte header. An explicit image job decodes the source and releases the decoded data when it ends. The current result is held by one preview URL. Repeating **Make thumbnail** reuses the PNG. A new selection revokes that URL, including replacement by a file of the same dimensions. Corrupt bodies fail during the first render.
- A fresh single-worker export transfers ownership of its disposable input buffer. The shared comparison input still uses the existing preserving path. A 2048 × 2048 RGBA input avoids one 16 MiB allocation and copy in the transfer path. Parallel dispatch keeps the input available as it creates its worker slices.
- Engine calibration still tests six paired rounds, compares exact raw pixels, and reserves hardware-only automatic GPU selection. It encodes the verified pixels once at the end. The previous implementation encoded 12 times for two CPU engines or 18 times with a working third engine. The 10% CPU and 15% GPU routing margins use engine time plus the same measured encoder cost for each candidate. The rebuild control runs the selected engine again.
- WebGPU uses the full image when it fits the limits. It falls back to sequential row stripes when the storage binding, dispatch, or requested buffer budget requires it. GPU buffers and the shader pipeline are reused within the job. Each stripe starts on an even input row, so the exact 2 × 2 filter requires no overlap. At 2048 × 2048, a software-adapter test completed with 786,448 requested buffer bytes, down from 25,165,840 bytes for a full dispatch. These are app-requested buffer sizes. Host pixels, browser internals, and driver allocations are additional.
- Windows launch profiles, disk chunk storage and sparse NTFS scratch, and commit-headroom reporting are available through their existing paths.

## Portable verification

Chromium exercised the dashboard with GPU disabled and with software WebGPU. Tests include session isolation, both launch controls using simulated Windows responses, invalid input, real PNG download, lazy decoding, exact result reuse, same-size replacement, cancellation, the timed-out GPU device cleanup path, and desktop and 360-pixel viewport layouts. Each engine configuration matched the independent 323-case alpha and odd-dimension oracle. Five software WebGPU cases compared exact bytes between CPU, full GPU and budget-limited GPU paths.

The paired dashboard benchmark measures browser-side time through a completed status update. First export includes fixture selection, repeat export uses the same selected fixture, and comparison exercises both CPU engine configurations with GPU disabled. It excludes automation round trips and hashing time. The result file contains the complete samples, paired bootstrap intervals and live memory observations. Reused-export times are reported with a 0.1 ms floor. These timings describe the tested thumbnail workload.

A Windows VM or compatible hypervisor was unavailable here. OS performance, native app-ready timing, NTFS allocation, Windows scheduling, physical Ryzen GPU, heat and energy require the included Windows workflow. Linux results cover the browser image pipeline. The release cross-publishes a self-contained Windows x64 executable.

## Paired Linux dashboard benchmark

Thirty randomized AB/BA pairs in each memory condition. The seeded random fixture held 4 GiB. Effective available memory fell from 7.28 GiB to 3.28 GiB when the fixture was loaded. Every first export, repeated export and comparison matched the baseline PNG SHA-256.

| Condition | Action | 0.8 median | 0.9 median | Median paired speedup | Paired median time saved, 95% bootstrap interval |
|---|---|---:|---:|---:|---:|
| Clean | First export | 75.15 ms | 72.85 ms | 1.05× | 2.45 ms [-13.80, 19.20] |
| Clean | Repeat export | 58.05 ms | 0.10 ms | 564.50× | 57.95 ms [49.65, 63.10] |
| Clean | Compare engines | 1013.00 ms | 940.00 ms | 1.11× | 105.30 ms [-169.00, 177.90] |
| Pressured | First export | 77.75 ms | 59.05 ms | 1.18× | 13.50 ms [-4.50, 28.75] |
| Pressured | Repeat export | 65.75 ms | 0.10 ms | 567.00× | 65.65 ms [52.00, 74.70] |
| Pressured | Compare engines | 982.90 ms | 871.65 ms | 1.13× | 126.00 ms [27.35, 263.65] |

The Windows x64 executable is 50,480,894 bytes. Bundle inspection verified the .NET and ASP.NET Core 10.0.15 runtime payload. Executable SHA-256 `fc8ce92aebfa71a0cd0ec9557e9e3b990a4e8f9b0ad89def22d4b9b7e3d63063`.
