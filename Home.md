# aMule Remote

**aMule Remote** is a native app for **macOS, iOS, iPadOS, visionOS and tvOS** (with an **Apple Watch** companion) that lets you remotely control an **aMule (`amuled`)** server — running on a NAS, a Raspberry Pi, Unraid or any home computer — over the **EC (External Connections)** protocol, the same one used by aMuleGUI and amulecmd.

The app does not download files to your device and contains no catalog of content: it is simply a **control panel** for *your own* aMule server.

> Compatible with EC protocol `0x0204` (aMule 2.3.x).

<p align="center">
  <a href="https://github.com/sidimam/AmuleRemote/releases/latest/download/aMuleRemote-macOS.dmg">
    <img src="https://img.shields.io/badge/macOS-Download_the_DMG_(latest)-0071e3?style=for-the-badge&logo=apple&logoColor=white" alt="Download the macOS DMG" height="44">
  </a>
  &nbsp;&nbsp;
  <a href="https://apps.apple.com/app/amule-remote/id6800020841">
    <img src="https://tools.applemediaservices.com/api/badges/download-on-the-app-store/black/en-us?size=250x83" alt="Download on the App Store (iPhone, iPad, Mac, Apple Vision Pro, Apple TV)" height="44">
  </a>
</p>
<p align="center">
  <a href="https://github.com/sidimam/AmuleRemote/releases/latest">
    <img src="https://img.shields.io/github/v/release/sidimam/AmuleRemote?label=latest%20release&style=flat-square" alt="Latest release">
  </a>
  &nbsp;
  <a href="https://github.com/sidimam/homebrew-tap">
    <img src="https://img.shields.io/badge/Homebrew-sidimam%2Ftap%2Famule--remote-fbb040?style=flat-square&logo=homebrew&logoColor=white" alt="Homebrew cask">
  </a>
  &nbsp;
  <a href="https://github.com/sidimam/AmuleRemote/blob/main/changelog.md">
    <img src="https://img.shields.io/badge/What's_new-CHANGELOG-green?style=flat-square" alt="What's new">
  </a>
</p>


## Wiki index

- **[📥 Download](Download)** — get the app for Mac (DMG, Homebrew, Mac App Store), iPhone/iPad, Apple Vision Pro and Apple TV
- **[Server setup](Server-setup)** — how to enable External Connections on `amuled` (including Unraid/Docker)
- **[Features](Features)** — everything you can do, and what's new in 1.5.8 (same look as aMule's web interface, category tabs, status pills), 1.5.7 (*More* on iPad laid out like Settings on iPadOS), 1.5.6 (*More* organised like Settings on iPhone and iPad), 1.5.5 (automatic download category), 1.5.4 (covers, ratings and *already downloaded* in search, Rating sort), 1.5.3 (passwords only in the Keychain, encrypted iCloud configuration, unencrypted connection warning), 1.5.2 (explanations behind an (i) button, Mac signed with the new G2 Developer ID), 1.5.1 (lower idle CPU, password in the server profile) and 1.5 (iPhone Duo layouts, server lists, Continuity, Share Extension, controls and widget)
- **[Apple TV](Apple-TV)** — the tvOS app and how to use it with the Siri Remote
- **[Building and signing](Building-and-signing)** — how to build the apps from source
- **[Installing on iPhone and iPad](Installing-on-iPhone-and-iPad)** — via Xcode or TestFlight
- **[EC protocol](EC-protocol)** — technical details of the implementation
- **[FAQ and troubleshooting](FAQ)**
- **[Privacy](Privacy)**

## At a glance

| Platform | How to get it |
|---|---|
| **Mac** | **[DMG from the Releases page](https://github.com/sidimam/AmuleRemote/releases/latest)** (Developer ID signed, notarized), `brew install --cask sidimam/tap/amule-remote`, or the [Mac App Store](https://apps.apple.com/app/amule-remote/id6800020841) |
| **iPhone / iPad** | **[App Store](https://apps.apple.com/app/amule-remote/id6800020841)** (free), Apple Watch app included — or from source with Xcode |
| **Apple Vision Pro** | App Store, in the countries where Vision Pro is sold |
| **Apple TV** | **[App Store](https://apps.apple.com/app/amule-remote/id6800020841)** on the Apple TV (tvOS 17+), same universal purchase |

## Requirements

- An **amuled** server with **External Connections enabled** (see [Server setup](Server-setup)).
- The **EC port** (default `4712`) reachable from your device.
- For access from outside your home a **VPN** (WireGuard/Tailscale) is strongly recommended, because the EC protocol is not encrypted.

## Support

- 🐞 **[Report a problem](https://github.com/sidimam/AmuleRemote/issues/new/choose)** — the *Report a problem* link inside the app (About section) opens a pre-filled issue with version, build and platform.
- 💡 Feature requests are welcome through the same page.

## License and credits

aMule Remote is **free software** released under the **[MIT License](https://github.com/sidimam/AmuleRemote/blob/main/LICENSE)** — Copyright © 2026 **Simone Di Mambro**. The license text is also shown inside the app (About → License). The EC protocol belongs to the [aMule project](https://amule-org.github.io).
