# Gravity Desktop — Binaries

Public release channel for the optional sidecar binaries used by [Gravity Desktop](https://github.com/Osama-Yusuf/Gravity-Desktop).

The main app repo is private; this one exists only to host downloadable artifacts. The app's first-run setup pulls binaries directly from the **Releases** here.

## What's published

| Binary | Platform | Purpose |
|--------|----------|---------|
| `gravity-diarize-sherpa-darwin-arm64` | macOS / Apple Silicon | Token-free local speaker diarization sidecar — uses [sherpa-onnx](https://github.com/k2-fsa/sherpa-onnx). Downloaded by the app when the user picks "Local — sherpa-onnx" in Settings → Speaker Identification. |

The two ONNX models that the diarize binary needs (segmentation + speaker embedding) are pulled directly from [k2-fsa/sherpa-onnx releases](https://github.com/k2-fsa/sherpa-onnx/releases) — no auth, no license agreement.

## Why a separate repo

Keeping source private while making release artifacts public requires a separate public repo. Anyone can `curl` the binaries via:

```
https://github.com/Osama-Yusuf/gravity-desktop-binaries/releases/latest/download/<asset>
```
