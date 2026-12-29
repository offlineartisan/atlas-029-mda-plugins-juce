# atlas-029-mda-plugins-juce

**Vintage strip** · Compress, limit and gate a stereo track.

![Atlas 029 Vintage strip CLAP editor with Input, Speed, Colour and Blend controls](docs/screenshot.png)

[More in EQ and dynamics](https://github.com/offlineartisan/gedk-atlas#eq-and-dynamics) · [Browse all 150 plugins](https://github.com/offlineartisan/gedk-atlas)

## Background

Built from [hollance/mda-plugins-juce](https://github.com/hollance/mda-plugins-juce) (MIT) as a real-time stereo CLAP plugin (Audio Effect) with an embedded software-rendered Arcade Phosphor UI, ported to pure Rust DSP using [GEDK](https://github.com/offlineartisan/gedk).

Upstream project description — JUCE ports of the classic MDA audio plug-in collection

## Download (Linux & macOS CLAP)

Prebuilt CLAP binaries are published on the [Releases](https://github.com/offlineartisan/atlas-029-mda-plugins-juce/releases) page:

- **Linux (`x86_64`)**: `atlas-029-mda-plugins-juce-linux-x86_64.clap.tar.gz` — extract `atlas-029-mda-plugins-juce.clap` to `~/.clap/`
- **macOS (`arm64`)**: `atlas-029-mda-plugins-juce-macos-arm64.clap.tar.gz` — extract `atlas-029-mda-plugins-juce.clap` bundle to `~/Library/Audio/Plug-Ins/CLAP/`

## Build from Source

Requires Rust (edition 2024) and [GEDK](https://github.com/offlineartisan/gedk):

```bash
ATLAS_DEVICE_ID=29 cargo build --release --no-default-features --features clap
```

On Linux, copy `target/release/libatlas_029_mda_plugins_juce.so` to `atlas-029-mda-plugins-juce.clap`.
On macOS, package `target/release/libatlas_029_mda_plugins_juce.dylib` into `atlas-029-mda-plugins-juce.clap/Contents/MacOS/atlas-029-mda-plugins-juce`.

## Built With

- **[GEDK](https://github.com/offlineartisan/gedk)** — Rust audio DSP and UI toolkit
- Upstream attribution and third-party notices: [NOTICES.md](./NOTICES.md)
