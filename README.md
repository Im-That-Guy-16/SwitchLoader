<p align="center">
  <img src="brand/readme-banner.svg" alt="SwitchLoader banner" width="100%">
</p>

<p align="center">
  <img alt="Platform" src="https://img.shields.io/badge/Platform-macOS%2014%2B-111827?style=for-the-badge&logo=apple&logoColor=white">
  <img alt="Swift" src="https://img.shields.io/badge/Swift-6-F05138?style=for-the-badge&logo=swift&logoColor=white">
  <img alt="Version" src="https://img.shields.io/badge/Version-1.2.2-2563EB?style=for-the-badge">
</p>

# SwitchLoader

A native macOS companion app for Nintendo Switch homebrew workflows. It does five jobs in one place:

- **Install** NSP/NSZ/XCI/XCZ files over USB or Wi-Fi
- **Library**: browse your game backups with metadata and artwork
- **Split and merge** large files for FAT32 SD cards
- **Homebrew**: collect and push homebrew apps
- **RCM**: inject payloads

## Screenshots

### Library

Point the app at a folder of game files. It groups base games, updates and DLC, then fills each title with IGDB
metadata, cover art, fanart, title artwork, media and trailers.

<p align="center">
  <img src="docs/screenshots/library.jpg" alt="Library tab with a game's detail panel" width="100%">
</p>

### Install

A step-by-step USB or Wi-Fi/LAN install flow with an install queue and split/merge tools.

<p align="center">
  <img src="docs/screenshots/install-usb.jpg" alt="Install tab, USB mode" width="100%">
</p>

## Features

### Install over USB
- Sends NSP, NSZ, XCI, XCZ and split folders to a Switch running an Awoo- or Tinfoil-compatible USB installer.
- Uses `libusb` directly. No drivers or helper tools are needed on macOS.
- An install queue with progress, plus a status pill (Idle, Ready, Installing) in the toolbar.

### Install over Wi-Fi / LAN
- Runs a small HTTP file server on the Mac (port `6060` by default) and sends the file list to the Switch's
  network installer.
- Picks the Mac's IPv4 address on the same subnet as the Switch, so VPN and bridge interfaces aren't handed out
  by mistake.
- Fails fast when the Switch can't be reached, and can be stopped cleanly mid-transfer.

### Library
- Scans a folder (including external drives) and groups files per title into **Base**, **Update** and **DLC**
  entries with sizes.
- **IGDB metadata**: release date, rating, genres, modes, developer, publisher and synopsis. OAuth tokens are
  cached and requests are rate-limited.
- A featured panel with fanart, a cover, title artwork, a media strip with an enlarged viewer, and YouTube
  trailers.
- **Manual Match**, custom title art from a URL or a local image, and an explicit **Fetch New Art**. A normal
  refresh uses cached data, so it makes no network calls.
- **Add All**, or add only the main game, updates or DLC, to the install queue in a safe order (main game first).

### Split / Merge
- Splits files bigger than 4 GB into FAT32-safe parts, and merges split folders back into a single file. Output
  goes beside the source or to a folder you choose.

### Homebrew
- A homebrew library built from a curated catalogue plus any GitHub repository you add.
- Downloads the latest releases into a local **HomebrewApps** archive and builds an SD-card folder from the apps
  you tick.
- Pushes that folder to the Switch over USB with the **SwitchLoader Receiver** companion.

### RCM
- Launches RCM payloads (for example Hekate or Fusée) on a Switch in recovery mode, connected by USB. The app shows
  connection status and launch diagnostics.
- The launcher is derived from [CrystalRCM](https://github.com/prayerie/CrystalRCM) (GPL-3.0). See
  [THIRD_PARTY_NOTICES.md](THIRD_PARTY_NOTICES.md).

### Log
- A full event log of transfers, scans, metadata requests and errors.

## Switch-side companions

| Folder | What it is |
| --- | --- |
| `SwitchLoaderReceiverNative/` | The native libnx companion (**SwitchLoader Receiver**). It receives files and homebrew folders over USB and handles NSP/XCI installs on the console. It is built with devkitPro. |
| `SwitchLoaderReceiver/` | An [nx.js](https://nxjs.n8.io) prototype of the Switch-side UI, used for design experiments. |

## Requirements

- macOS 14 Sonoma or later
- Xcode 16 / Swift 6 toolchain
- [Homebrew](https://brew.sh) `libusb`: `brew install libusb`
- Optional: an [IGDB](https://api-docs.igdb.com) (Twitch) developer app for Library metadata
- For the native companion: [devkitPro](https://devkitpro.org) with `libnx`

## Build & run

```bash
brew install libusb

# Build and run the macOS app
swift build -c release
swift run SwitchLoader

# Tests
swift test
```

You can also open `SwitchLoader.xcodeproj` in Xcode to build a signed `.app` bundle.

Build the Switch companion:

```bash
cd SwitchLoaderReceiverNative
make
```

## Getting started

1. **Library**: choose your games folder, add IGDB credentials when asked, then press **Fetch New Art** once.
2. **Install (USB)**: open your USB installer on the Switch, connect a data cable, choose files and press **Awoo/Tinfoil**.
3. **Install (Wi-Fi)**: put the Switch and the Mac on the same network, enter the Switch's IP and press **Send Over Wi-Fi**.
4. **Install order**: install base games first, then updates, then DLC. The Library's *Add All* does this for
   you.

## Project layout

| Path | What's there |
| --- | --- |
| `Sources/SwitchLoaderApp` | SwiftUI app: tabs, library panel, trailer player, app model |
| `Sources/SwitchLoaderCore/USB` | libusb device connection, Tinfoil/Awoo USB installer, receiver protocol, RCM launcher |
| `Sources/SwitchLoaderCore/Network` | LAN file server, network install handshake, IPv4 resolver |
| `Sources/SwitchLoaderCore/Files` | Split/merge service and transfer file models |
| `Sources/CLibUSB` | System library module map for `libusb-1.0` |
| `Tests/SwitchLoaderCoreTests` | Unit tests for the network and file code |
| `App/`, `brand/` | Info.plist, icon source and README artwork |

## Notes

- SwitchLoader doesn't include or download any games, keys or firmware. Use it only with content you own.
- Only download homebrew from sources you trust.
- Metadata credentials are stored in a local Application Support settings file.
- See [CHANGELOG.md](CHANGELOG.md) for release history.
