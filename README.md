# atlas-096-sarah

**Harmonic imprint** · Excite pitched harmonics from live audio.

![Atlas 096 Harmonic imprint CLAP editor with Analyze, Tilt, Spread and Decay controls](docs/screenshot.png)

[More in Spectrum and repair](https://github.com/offlineartisan/gedk-atlas#spectrum-and-repair) · [Browse all 150 plugins](https://github.com/offlineartisan/gedk-atlas)

## Background

Built from [getdunne/SARAH](https://github.com/getdunne/SARAH) (MIT) as a real-time stereo CLAP plugin (Instrument / Synth) with an embedded software-rendered Arcade Phosphor UI, ported to pure Rust DSP using [GEDK](https://github.com/offlineartisan/gedk).

Upstream project description — Harmonic-analysis synthesizer

## Download (Linux & macOS CLAP)

Prebuilt CLAP binaries are published on the [Releases](https://github.com/offlineartisan/atlas-096-sarah/releases) page:

- **Linux (`x86_64`)**: `atlas-096-sarah-linux-x86_64.clap.tar.gz` — extract `atlas-096-sarah.clap` to `~/.clap/`
- **macOS (`arm64`)**: `atlas-096-sarah-macos-arm64.clap.tar.gz` — extract `atlas-096-sarah.clap` bundle to `~/Library/Audio/Plug-Ins/CLAP/`

## Build from Source

Requires Rust (edition 2024) and [GEDK](https://github.com/offlineartisan/gedk):

```bash
ATLAS_DEVICE_ID=96 cargo build --release --no-default-features --features clap
```

On Linux, copy `target/release/libatlas_096_sarah.so` to `atlas-096-sarah.clap`.
On macOS, package `target/release/libatlas_096_sarah.dylib` into `atlas-096-sarah.clap/Contents/MacOS/atlas-096-sarah`.

## Built With

- **[GEDK](https://github.com/offlineartisan/gedk)** — Rust audio DSP and UI toolkit
- Upstream attribution and third-party notices: [NOTICES.md](./NOTICES.md)
