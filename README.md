# Rosetta Gaming

**A native Android library manager, downloader, and multi-engine runner for games and visual novels, with configurable sources and content preferences.**

This repository hosts **pre-built APKs and release notes** for Rosetta Gaming. The application's source code currently lives in a separate private repository.

---

## What it is

Rosetta Gaming is a single app that replaces the usual "browse a forum on a phone browser → click through an ad-laden shortener → download a `.zip` → find a file manager → extract it → figure out which engine it needs → sideload an emulator/runtime" routine with one native flow: browse, download, and play, all from a single library screen.

## Who it's for

Anyone who plays games or visual novels on Android and is tired of juggling browser tabs, file-host popups, and separate runner apps. Choose a source profile, enable the catalogs you use, and manage supported games from one library.

## Features

- **Native browsing for free sources** — Multiple sources are integrated into a real, scrollable app UI (catalogs, search, user-managed tag filters, detail pages and galleries) instead of an embedded mobile web browser.
- **Encrypted credentials, stored on-device only** — optional login for sites that unlock more content when signed in, and for premium file-host accounts so downloads skip free-tier wait timers and captchas. Nothing leaves your device except the login requests themselves.
- **One download manager, many hosts** — automatic link resolution across MediaFire, GoFile, PixelDrain, Google Drive, Rapidgator, and more, with resumable (Range-request) transfers and a real progress/speed display. Hosts that require solving a real captcha or clicking through an ad page fall back to an in-app browser view — with built-in ad-blocking and popup/click-hijack protection — instead of dumping you into your phone's default browser.
- **Automatic archive handling** — ZIP/RAR/7z extraction, including password-protected and RAR5 archives, with correct handling of non-UTF-8 (Shift-JIS) filenames common in Japanese-authored releases.
- **Multi-engine game runner** — RPG Maker MV/MZ and TyranoScript run through an in-app WebView-based host; Ren'Py games use embedded native runtimes; compatible Godot games use a unified companion; and an experimental PC/Windows runner handles selected WOLF RPG and other Windows titles.
- **Native Steam support** — sign in, browse the owned library, download purchased depots, launch supported Windows games through the PC Runner and synchronize compatible Cloud Saves across devices.
- **A real library** — cover art, categories, source and engine filters, play statistics, version metadata, developer collections and patch/mod management instead of a flat folder of `.zip` files.
- **Per-game player journal** — keep dated notes and screenshots next to each installed game, including captures made directly from supported runners.
- **Torrent/magnet awareness** — if a source's only distribution method is a `.torrent` or magnet link, Rosetta hands it off to your own BitTorrent app rather than pretending to support it.

## What's new in 1.0.0

- **Steam** is now an operational native source with authentication, owned-library browsing, high-throughput depot downloads, PC Runner launch integration and real Cloud Save synchronization.
- The native game-facing Steam bridge provides persona/presence, read-only stats and achievements, Remote Storage and Cloud APIs. Multiplayer transport and stat/achievement writes remain planned.
- **SubscribeStar** gains persistent native authentication, feed and creator navigation, complete post media/metadata extraction and Rosetta-managed download links.
- The new **player journal** stores dated notes, imported images and screenshots captured from supported runners.
- Steam links found in RyuuGames and other sources route to the native Steam detail and owned-game install flow.
- Compatibility expanded across Ren'Py 8.0.3, protected RPG Maker/NW.js/Electron games, encrypted Godot packs and several source/download flows.

See the [1.0.0 release](../../releases/tag/v1.0.0) for downloads and validation details. Source range: [`950cc88...fac6997`](https://github.com/StarsFord/StarsRemote/compare/950cc889324e014c8ed3e82d581b94d15a4a5443...fac6997e5cafc3beb5782c29d83c558bf3afeb5e).

## Installation

1. Download the APK matching your device's architecture from the [1.0.0 release](../../releases/tag/v1.0.0).
2. Enable "Install unknown apps" for your browser/file manager if prompted (this is a normal Android requirement for anything installed outside the Play Store).
3. Install and open.

| File | Use if... |
|---|---|
| `rosetta-gaming-<version>-arm64-v8a.apk` | **Most devices from ~2017 onward.** Full feature set, including Ren'Py and the experimental PC/Windows runner. If you're not sure which one you need, start here. |
| `rosetta-gaming-<version>-armeabi-v7a.apk` | Older 32-bit-ARM-only devices. RPGMaker/TyranoScript games and all browsing/download/library features work; **Ren'Py games and the PC/Windows runner are not available on this build** (their native runtimes are 64-bit only). |

The release also provides the optional ARM64 companions `rosetta-godot-runtime-<version>-arm64-v8a.apk` and `rosetta-pc-runner-<version>-arm64-v8a.apk`, plus the PC runtime archive. All five downloads include SHA-256 sidecars. The PC Runner APK bundles the runtime payload; the archive is also available separately. Companion versions are aligned with the main app.

Not sure which your phone is? If the `arm64-v8a` build installs, use it — it's the fuller build.

## Status

The current public release is **1.0.0**. Some engine compatibility paths and the PC/Windows runner remain experimental. Builds retain Rosetta's existing signing identity so they update previous public installations normally.

## Planned implementations

- Planned release of an immersive desktop launcher with integrated remote gaming, bringing Rosetta's library-first experience to Windows through the StarsRemote host and client stack.

## Reporting a problem

Please use this repository's **[Issues](../../issues)** tab. When reporting a bug, it helps a lot to include:
- Which APK you installed (`arm64-v8a` or `armeabi-v7a`) and your device model.
- What you were doing when it happened (which source, which game, which step of a download).
- Whether it's reproducible.

Feature requests and source-site suggestions are welcome there too.

## License / third-party notices

Rosetta Gaming aggregates content from third-party community sites and file hosts; it does not claim ownership of any game, image, or file it helps you access. See the main project for third-party component licenses (adrenotools, Ren'Py, zip4j, junrar, and others).
