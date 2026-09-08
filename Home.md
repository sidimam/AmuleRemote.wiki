# aMule Remote

**aMule Remote** is a native app for **macOS, iOS, iPadOS and visionOS** (with an **Apple Watch** companion) that lets you remotely control an **aMule (`amuled`)** server — running on a NAS, a Raspberry Pi, Unraid or any home computer — over the **EC (External Connections)** protocol, the same one used by aMuleGUI and amulecmd.

The app does not download files to your device and contains no catalog of content: it is simply a **control panel** for *your own* aMule server.

> Compatible with EC protocol `0x0204` (aMule 2.3.x).

<p align="center">
  <a href="https://github.com/sidimam/AmuleRemoteiOS/releases/latest/download/aMuleRemote-macOS.dmg">
    <img src="https://img.shields.io/badge/macOS-Download_the_DMG_(latest)-0071e3?style=for-the-badge&logo=apple&logoColor=white" alt="Download the macOS DMG" height="44">
  </a>
  &nbsp;&nbsp;
  <a href="https://apps.apple.com/app/amule-remote/id6800020841">
    <img src="https://tools.applemediaservices.com/api/badges/download-on-the-app-store/black/en-us?size=250x83" alt="Download on the App Store" height="44">
  </a>
</p>

## Wiki index

- **[📥 Download](Download)** — get the app for Mac (DMG, Homebrew, Mac App Store), iPhone/iPad and Apple Vision Pro
- **[Server setup](Server-setup)** — how to enable External Connections on `amuled` (including Unraid/Docker)
- **[Features](Features)** — everything you can do, and what's new in 1.2
- **[Building and signing](Building-and-signing)** — how to build the apps from source
- **[Installing on iPhone and iPad](Installing-on-iPhone-and-iPad)** — via Xcode or TestFlight
- **[EC protocol](EC-protocol)** — technical details of the implementation
- **[FAQ and troubleshooting](FAQ)**
- **[Privacy](Privacy)**

## At a glance

| Platform | How to get it |
|---|---|
| **Mac** | **[DMG from the Releases page](https://github.com/sidimam/AmuleRemoteiOS/releases/latest)** (Developer ID signed, notarized), `brew install --cask sidimam/tap/amule-remote`, or the [Mac App Store](https://apps.apple.com/app/amule-remote/id6800020841) |
| **iPhone / iPad** | **[App Store](https://apps.apple.com/app/amule-remote/id6800020841)** (free), Apple Watch app included — or from source with Xcode |
| **Apple Vision Pro** | App Store, in the countries where Vision Pro is sold |

## Requirements

- An **amuled** server with **External Connections enabled** (see [Server setup](Server-setup)).
- The **EC port** (default `4712`) reachable from your device.
- For access from outside your home a **VPN** (WireGuard/Tailscale) is strongly recommended, because the EC protocol is not encrypted.

## License and credits

A project by **Simone Di Mambro**. The EC protocol belongs to the [aMule project](https://amule-org.github.io).
