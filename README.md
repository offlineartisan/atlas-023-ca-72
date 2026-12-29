# atlas-023-ca-72

**Four poles** · Drive saw and pulse waves into a four-pole filter.

![Atlas 023 Four poles CLAP editor with Saw, Detune, Resonance and Sweep controls](docs/screenshot.png)

[More in Bass and leads](https://github.com/offlineartisan/gedk-atlas#bass-and-leads) · [Browse all 150 plugins](https://github.com/offlineartisan/gedk-atlas)

## Background

Built from [idlefoundry/ca-72](https://github.com/idlefoundry/ca-72) (Apache-2.0) as a real-time stereo CLAP plugin (Instrument / Synth) with an embedded software-rendered Arcade Phosphor UI, ported to pure Rust DSP using [GEDK](https://github.com/offlineartisan/gedk).

Upstream project description — SPICE circuit-modeled 1970s monosynth/polysynth in Rust

## Download (Linux & macOS CLAP)

Prebuilt CLAP binaries are published on the [Releases](https://github.com/offlineartisan/atlas-023-ca-72/releases) page:

- **Linux (`x86_64`)**: `atlas-023-ca-72-linux-x86_64.clap.tar.gz` — extract `atlas-023-ca-72.clap` to `~/.clap/`
- **macOS (`arm64`)**: `atlas-023-ca-72-macos-arm64.clap.tar.gz` — extract `atlas-023-ca-72.clap` bundle to `~/Library/Audio/Plug-Ins/CLAP/`

## Build from Source

Requires Rust (edition 2024) and [GEDK](https://github.com/offlineartisan/gedk):

```bash
ATLAS_DEVICE_ID=23 cargo build --release --no-default-features --features clap
```

On Linux, copy `target/release/libatlas_023_ca_72.so` to `atlas-023-ca-72.clap`.
On macOS, package `target/release/libatlas_023_ca_72.dylib` into `atlas-023-ca-72.clap/Contents/MacOS/atlas-023-ca-72`.

## Built With

- **[GEDK](https://github.com/offlineartisan/gedk)** — Rust audio DSP and UI toolkit
- Upstream attribution and third-party notices: [NOTICES.md](./NOTICES.md)
