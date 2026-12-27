# atlas-029-mda-plugins-juce

JUCE ports of the classic MDA audio plug-in collection

## Background

Built from [hollance/mda-plugins-juce](https://github.com/hollance/mda-plugins-juce) (MIT) as a real-time stereo CLAP plugin (Audio Effect) with an embedded software-rendered Arcade Phosphor UI, ported to pure Rust DSP using [GEDK](https://github.com/offlineartisan/gedk).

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
