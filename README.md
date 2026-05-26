# BlastMouth — Public Release Binaries

Public download mirror for [BlastMouth](https://github.com/aryswisnu/blastmouth-vst) — mouth drumming to MIDI, AI VST3 / AU plugin.

**Latest:** [v1.0.11](https://github.com/aryswisnu/blastmouth-releases/releases/latest)

macOS universal build (arm64 + x86_64). Contains VST3 + AU + Standalone.

## Install (macOS)

1. Download the zip from Releases.
2. Unzip.
3. Copy:
   - `Blastmouth.vst3` → `~/Library/Audio/Plug-Ins/VST3/`
   - `Blastmouth.component` → `~/Library/Audio/Plug-Ins/Components/`
   - `Blastmouth.app` → `/Applications/`
4. Restart your DAW.

First launch: macOS Gatekeeper blocks unsigned bundles. Right-click → Open, or run:
```
xattr -dr com.apple.quarantine ~/Library/Audio/Plug-Ins/VST3/Blastmouth.vst3
```

## Web app

https://blastmouth-web-prototype-603193157925.asia-southeast1.run.app/
