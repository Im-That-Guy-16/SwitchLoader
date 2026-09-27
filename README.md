<p align="center">
  <img src="https://im-that-guy-16.github.io/app-artwork/assets/SwitchLoader/brand/banner.png" alt="SwitchLoader" width="100%">
</p>

<p align="center">
  <img alt="Platform" src="https://img.shields.io/badge/Platform-macOS-111827?style=for-the-badge&logo=apple&logoColor=white">
  <img alt="Swift" src="https://img.shields.io/badge/Swift-SwiftUI-F05138?style=for-the-badge&logo=swift&logoColor=white">
  <img alt="Metadata" src="https://img.shields.io/badge/Metadata-IGDB-9147FF?style=for-the-badge">
  <img alt="Requires" src="https://img.shields.io/badge/Requires-libusb-0A84FF?style=for-the-badge">
</p>

---

## Overview

SwitchLoader is a multi-use companion tool: a local game library with metadata and
artwork management, queue building, file utilities, and RCM payload injection.

## Features

- Native macOS app built with SwiftUI.
- Local game library with IGDB metadata, fanart, cover art, title artwork, trailers,
  file sizes and quick selection.
- Custom title artwork overrides from image URLs or local files.
- Split and merge tools for large local files.
- RCM payload selection, connection status and injection.
- Activity log for transfer, metadata, library and RCM events.

## Requirements

| | |
|---|---|
| macOS | 13 or later |
| Xcode | 15 or later |
| Dependency | `libusb` |

```sh
brew install libusb
```

The checked-in Xcode project is configured for the standard Apple Silicon Homebrew
layout.

## Build and run

**Terminal**

```sh
swift run SwitchLoader
swift test
```

**Xcode**

Open `SwitchLoader.xcodeproj` and run the `SwitchLoader` scheme.

## Targets

| Target | Purpose |
|---|---|
| `SwitchLoader` | The macOS app |
| `SwitchLoaderCore` | Reusable transfer and file framework |
| `App/Assets.xcassets` | App icon and assets |
