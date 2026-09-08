# Building and signing

## macOS (Swift Package)

Requires the Xcode **Command Line Tools** (Swift 5.9+).

```bash
cd aMuleRemote
swift build -c release
```

To refresh the `aMule Remote.app` bundle after a change:

```bash
swift build -c release
cp .build/release/AmuleRemote "aMule Remote.app/Contents/MacOS/aMule Remote"
xcrun xcstringstool compile Localizable.xcstrings --output-directory "aMule Remote.app/Contents/Resources"
codesign --force --deep --sign - "aMule Remote.app"
```

The last line applies an **ad-hoc signature**, fine for local use. The builds published in the Releases (and via Homebrew) are instead signed with a **Developer ID Application** certificate, hardened runtime, and **notarized by Apple** — see below.

## iOS / iPadOS, watchOS, visionOS, Mac App Store

Requires the **full Xcode** (free from the Mac App Store).

The Xcode project is generated from `project.yml` with [XcodeGen](https://github.com/yonaskolb/XcodeGen):

```bash
xcodegen generate
```

Then open `AmuleRemoteiOS.xcodeproj`, set your **Team** in *Signing & Capabilities* and build. Targets:

| Target | What it builds |
|---|---|
| `AmuleRemoteiOS` | iPhone / iPad app (embeds the Watch app) |
| `AmuleRemoteWatch` | Apple Watch companion |
| `AmuleRemoteVision` | Apple Vision Pro app |
| `AmuleRemoteMac` | sandboxed Mac App Store build (same bundle id as iOS, universal purchase) |

See [Installing on iPhone and iPad](Installing-on-iPhone-and-iPad).

> ℹ️ The shared sources in `Sources/AmuleRemote` are listed **one by one** in `project.yml`: a new shared file is not compiled into the iOS/visionOS apps until you add it there. The SPM macOS target picks up the whole folder automatically.

### Versioning

Marketing version and build number are kept **aligned across all platforms** (`MARKETING_VERSION` / `CURRENT_PROJECT_VERSION` in every target of `project.yml`, and `CFBundleShortVersionString` / `CFBundleVersion` in the Mac bundle's `Info.plist`). Current: **1.2 (build 17)**. Release tags: `v1.2-build17`.

## Signing and notarization (release process)

```bash
# 1) bundle
swift build -c release
cp .build/release/AmuleRemote "aMule Remote.app/Contents/MacOS/aMule Remote"
xcrun xcstringstool compile Localizable.xcstrings --output-directory "aMule Remote.app/Contents/Resources"

# 2) Developer ID signature with hardened runtime
xattr -cr "aMule Remote.app"
codesign --force --deep --options runtime --timestamp \
  --sign "Developer ID Application: YOUR NAME (TEAMID)" "aMule Remote.app"

# 3) notarize and staple
ditto -c -k --keepParent "aMule Remote.app" notarize.zip
xcrun notarytool submit notarize.zip --key AuthKey.p8 --key-id KEYID --issuer ISSUER --wait
xcrun stapler staple "aMule Remote.app"

# 4) DMG: app + symlink to /Applications, Finder icon layout, compress,
#    then sign + notarize + staple the DMG itself
hdiutil create -volname "aMule Remote" -srcfolder dmgroot -fs HFS+ -format UDRW -o rw.dmg
hdiutil convert rw.dmg -format UDZO -imagekey zlib-level=9 -o aMuleRemote-macOS.dmg
codesign --force --timestamp --sign "Developer ID Application: YOUR NAME (TEAMID)" aMuleRemote-macOS.dmg
xcrun notarytool submit aMuleRemote-macOS.dmg --key AuthKey.p8 --key-id KEYID --issuer ISSUER --wait
xcrun stapler staple aMuleRemote-macOS.dmg
```

The DMG is attached to the GitHub release as `aMuleRemote-macOS.dmg` (always the same name, so the download buttons and the Homebrew cask point to `releases/latest`).

## Homebrew cask

The cask lives in the [sidimam/homebrew-tap](https://github.com/sidimam/homebrew-tap) repository (`Casks/amule-remote.rb`). For every release: update `version` and `sha256` (`shasum -a 256 aMuleRemote-macOS.dmg`), then `brew audit --cask --online amule-remote`.

## Project layout

```
aMuleRemote/
├── Package.swift                 # macOS target (SPM)
├── project.yml                   # XcodeGen spec: iOS, Watch, Vision and Mac App Store targets
├── Localizable.xcstrings         # string catalog, 7 languages (keys are the Italian strings)
├── Sources/AmuleRemote/          # SHARED CODE (macOS + iOS + visionOS)
│   ├── ECCodes.swift             # EC protocol constants
│   ├── ECPacket.swift            # tag/packet serialization
│   ├── ECClient.swift            # TCP client + auth handshake
│   ├── Models.swift              # data models (downloads, servers, …)
│   ├── RemotePrefs.swift         # remote amuled preferences
│   ├── AppState.swift            # application logic
│   ├── Notifier.swift            # local notifications
│   ├── BackgroundMonitor.swift   # checks while disconnected
│   ├── IconColor.swift           # app icon colors
│   ├── PasswordField.swift       # password field with show/hide
│   ├── Keychain.swift            # credential storage
│   ├── App.swift / *View.swift   # macOS interface (SwiftUI)
├── iOS/                          # iPhone/iPad/visionOS interface (SwiftUI)
├── Watch/                        # Apple Watch app
├── Vision/                       # visionOS assets (layered icons)
├── Mac/                          # Mac App Store assets and Dock icons
├── SupportFiles/                 # extra Info.plist keys per target
└── docs/                         # privacy page (GitHub Pages)
```

The **EC engine** (`ECCodes`, `ECPacket`, `ECClient`, `Models`, `RemotePrefs`, `AppState`, `Keychain`) is shared by every platform; only the interface layer changes.
