# Installing on iPhone and iPad

The easiest way is the **[App Store](https://apps.apple.com/app/amule-remote/id6800020841)** (free). If you prefer to build the app yourself, there are two ways to put it on your device.

## A) Via Xcode (cable)

1. Install **Xcode** from the Mac App Store and open it once (accept the license, install the iOS platform).
2. Add your **Apple ID** in *Xcode → Settings → Accounts*.
3. Open `AmuleRemoteiOS.xcodeproj`, select the target → *Signing & Capabilities* → choose your **Team**.
4. Connect the iPhone/iPad with a cable and **trust** the computer on the device.
5. The first time, enable **Developer Mode** on the device: *Settings → Privacy & Security → Developer Mode* (the device restarts).
6. In Xcode select your device and press **▶ Run**.
7. If the app doesn't open: *Settings → General → VPN & Device Management → your Apple ID → Trust*.

### How long the install lasts

- **Free Apple ID**: the app expires after **7 days** (just reconnect and Run again).
- **Apple Developer Program** (paid): the signature lasts **1 year**.

## B) Via TestFlight

If you are in the Apple Developer Program you can distribute the app through **TestFlight** and install/update it **over the Internet**, no cable needed:

1. Upload the build to App Store Connect.
2. Add yourself as an internal tester.
3. Install the **TestFlight** app on the device and accept the invitation (or enter the redeem code).
4. Later updates install with a tap on *Update*.

> On TestFlight make sure you are signed in with the **same Apple ID** as the developer account.

## Developer Mode not visible?

The *Developer Mode* entry appears **only after** Xcode has tried to install a development app on the device. Connect the device, run once from Xcode, then check again under *Settings → Privacy & Security*.

## Apple Vision Pro

The same project has an `AmuleRemoteVision` target: select an Apple Vision Pro (or the visionOS simulator) as destination and Run. The published app is on the App Store in the countries where Vision Pro is sold.

## Apple TV

The `AmuleRemoteTV` target builds the tvOS app: select an Apple TV (or the tvOS simulator, runtime installed with `xcodebuild -downloadPlatform tvOS`) and Run. The published app is on the App Store on the Apple TV.
