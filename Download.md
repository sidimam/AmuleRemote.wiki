# Download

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


## Mac

### DMG (recommended)

Download **`aMuleRemote-macOS.dmg`** from the latest release:

**➡️ [Download the latest version](https://github.com/sidimam/AmuleRemote/releases/latest)**

1. Open the downloaded `.dmg`.
2. In the window that appears, **drag the aMule Remote icon onto the Applications folder** next to it.
3. Eject the disk image and launch **aMule Remote** from Launchpad or `/Applications`.

The app is signed with a **Developer ID** and **notarized by Apple**: it opens right away, with no Gatekeeper warning, no "right-click → Open" and no keychain password prompt. It requires an **Apple Silicon** Mac (M1 or later) running macOS 14 or later.

Every release also ships `aMuleRemote-macOS.zip` (same app, same signature) for those who prefer a zip.

### Homebrew

```bash
brew install --cask sidimam/tap/amule-remote
```

The cask installs the very same notarized DMG into `/Applications`; update it with `brew upgrade --cask amule-remote`. The tap lives at [sidimam/homebrew-tap](https://github.com/sidimam/homebrew-tap).

### Mac App Store

The sandboxed Mac build is on the [same App Store page](https://apps.apple.com/app/amule-remote/id6800020841) as the iPhone/iPad app (universal purchase): one download, every Apple device.

## iPhone / iPad

- **App Store**: [aMule Remote on the App Store](https://apps.apple.com/app/amule-remote/id6800020841) — free, with the **Apple Watch** app included.
- **TestFlight**: preview builds for invited testers.
- **From source**: build it with Xcode — see [Installing on iPhone and iPad](Installing-on-iPhone-and-iPad).

## Apple Vision Pro

Version 1.2 adds a native **visionOS** app. It is available on the App Store in the countries where Apple Vision Pro is sold (United States, Canada, United Kingdom, France, Germany, Japan, China, Hong Kong, Singapore, Australia, South Korea, United Arab Emirates, Saudi Arabia, Taiwan). Search for "aMule Remote" from the headset, or open the [App Store page](https://apps.apple.com/app/amule-remote/id6800020841).

## Apple TV

Version 1.3 adds a native **tvOS** app (Apple TV HD and Apple TV 4K running tvOS 17 or later). Open the App Store on the Apple TV and search for "aMule Remote"; it is part of the same universal purchase. Tip: turn on **iCloud sync** on your iPhone first — the Apple TV then offers to restore your server profiles, so you never type an address or a password with the remote. See [Apple TV](Apple-TV).

## Try it without a server (demo mode)

The app includes a **demo mode**: on the connection screen tap **"Try the demo mode"** (or enter `DEMO` as host and `DEMO` as password). On Apple Vision Pro the demo button is in the top-right corner of the connection window; on Apple TV it sits under the Connect button. The app fills up with sample data, without any server: handy to explore the interface before configuring `amuled`.

## After installing

Since 1.4 the first launch shows a short **guided introduction** that also offers to restore your server profiles from an **iCloud backup** and to allow **notifications**; skip it if you prefer, everything is available later in the app settings. To connect to your server you need `amuled` with **External Connections** enabled: see [Server setup](Server-setup).
