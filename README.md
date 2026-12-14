# Bamboo Releases

Official Apple-notarized macOS releases and Sparkle auto-update feed for **Bamboo** — control real iPhone and Android devices from macOS, CLI, or AI coding agents.

## Download

- **Latest Release (macOS Apple Silicon DMG):** [Download Latest](https://github.com/MaururuTakumi/bamboo-releases/releases/latest)
- **Sparkle Auto-Update Feed:** `https://github.com/MaururuTakumi/bamboo-releases/releases/latest/download/appcast.xml`

## Requirements

- macOS 14.0+ (Apple Silicon `arm64`)
- For wired iPhone capture/control: USB connection + programmed Pico HID + macOS Camera permission
- For Android capture/control: USB Debugging (`adb`) enabled on device

## Quick Start

1. Download the `.dmg` from [Releases](https://github.com/MaururuTakumi/bamboo-releases/releases/latest), open it, and drag **Bamboo.app** to **Applications**.
2. Launch **Bamboo** and click **接続セットアップ確認** (Setup Check) in the top bar or Hub menu to verify USB, Camera permission, and ADB/Pico readiness.
3. Subsequent updates arrive automatically via **Bamboo → アップデートを確認…** (signed with Sparkle EdDSA and notarized by Apple).

## Free & Pro Features

| Capability | Free | Pro |
|---|---|---|
| Single-device Grid & Focus control | Included | Included |
| USB & Camera Setup Wizard + Scrubbed Diagnostics | Included | Included |
| Single-device CLI & MCP automation | Included | Included |
| Multi-device Fleet & Sync Broadcast | — | Unlocked |
| Human-Like Motor & Session Mode (`natural` / `cautious`) | — | Unlocked |
| Remote Access Gateway, Mobile QR Pairing & Usage Export | — | Unlocked |

## CLI & Agent Integration

Once Bamboo Hub is running locally (`http://127.0.0.1:8780`), control devices or activate a license key with the `bamboo` CLI:

```bash
bamboo devices
bamboo tap --device <id> --nx 0.5 --ny 0.5
bamboo license status
bamboo license activate <your-license-key>
```

> Source code is maintained in a private repository; this repository hosts signed/notarized binary releases and documentation only.
