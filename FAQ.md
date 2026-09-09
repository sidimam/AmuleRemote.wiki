# FAQ and troubleshooting

## Can I try the app without an aMule server?

Yes: on the connection screen tap **"Try the demo mode"** (or enter `DEMO` as host and `DEMO` as password). The app fills up with sample data and every feature works, with no network connection. On Apple Vision Pro the demo button is in the top-right corner of the window. To leave the demo use Disconnect.

## How do I install it on the Mac?

Three ways: the notarized **DMG** from the [Releases](https://github.com/sidimam/AmuleRemote/releases/latest) (drag the app to Applications), **Homebrew** (`brew install --cask sidimam/tap/amule-remote`) or the **Mac App Store**. See [Download](Download).

## Notifications don't arrive

Notifications must be turned on in the app first: *More → Notifications* (iOS/iPadOS/visionOS) or *Settings ⌘, → Notifications* (Mac). Turning the master switch on asks the system for permission and sends a test notification. If the permission was denied earlier, enable it in the system Settings (iOS: *Settings → aMule Remote → Notifications*; Mac: *System Settings → Notifications → aMule Remote*). eD2k/Kad disconnection alerts are sent only when the server's **auto-reconnect** is off — if amuled reconnects by itself there is nothing to report. On iOS, background checks depend on Background App Refresh and never run more often than every 15 minutes.

## The app connects but I see no downloads / servers / preferences

Make sure you are on a recent version. A long-fixed bug left the lists empty because concurrent EC requests overlapped. Update to the latest build.

## A search doesn't start

Fixed in 1.2: the app now stops any stale search still open on the daemon before starting a new one. If you are on an older version, retry once or twice.

## Error "NWError -65554 NoSuchRecord" at login

The app cannot **resolve the server address** (DNS error). The most common cause is a stray **space** at the beginning or end of the host (e.g. pasted with a leading space). The app trims spaces automatically; also check that the hostname is correct and reachable (VPN on if you are away from home).

## The "Connect" button spins forever

If the server is unreachable, the connection **times out after 12 seconds** with an error message. If it stays stuck: check host, port and password, and that the server is reachable (VPN on if you are away from home).

## How do I check whether the server is reachable?

On iOS, in **More → Connection test**, you can check whether the server's **EC port** (4712) answers and, optionally, whether a **web server** answers at a domain you enter (HTTPS or HTTP). Useful to tell network/VPN problems apart before even trying to log in. The test doesn't use the password: it only checks reachability.

## "Authentication failed: wrong password"

`ECPassword` in `amule.conf` must contain the **MD5 hash** of the password, not the plain-text password. Regenerate it with:

```bash
echo -n "mypassword" | md5sum
```

In the app, enter the password **in plain text** (the app computes the hash itself). Use the eye icon in the password field to check what you typed.

## I pick a server and it connects to another one

The connect command targets the chosen server, but if that server is **dead** (not answering), it is **amuled** itself that falls back to another server ("Reconnect automatically" option). Choose servers with few errors and low ping, or disable automatic reconnection in *aMule preferences → Connection* (Mac app).

## What is the "Offline" banner?

Since 1.3 the app no longer disconnects you after the idle period: it closes the connection to save battery and data but keeps the last data on screen, with an *Offline · data updated at HH:MM* banner. Tap or click anywhere (or press **Reconnect**) and the connection resumes. The same happens when the app goes to the background and comes back. Choose the idle period in *App settings → Go offline after inactivity* ("Never" keeps the connection always on; on the Mac this is the default).

## How does iCloud sync work? Do I have to type the password on every device?

Turn on *Sync profiles with iCloud* in the app settings on one device: the profiles go to your iCloud account and the passwords to your **iCloud Keychain** (make sure iCloud Keychain is on in the system settings of each device, otherwise only the profiles arrive and you will be asked for the password once). On the other devices the connection screen offers **Restore N profiles from iCloud**. The sync is optional and can be turned off at any time; nothing is sent to the developer. It works on every official build (App Store, DMG, Homebrew); if the switch is greyed out you are running an unsigned local build.

## Where are the quick actions?

Long-press the app icon on iPhone/iPad (Add eD2k link, Pause all, Resume all, Search). On the Mac right-click the Dock icon while the app is running, or use the **Transfers** menu (⌘L, ⌥⌘P, ⌥⌘R). Apple Vision Pro and Apple TV have no icon menu — use Siri / Shortcuts.

## Completed files disappear from the list

Normal `amuled` behavior (it removes completed files from the queue). The app **keeps them visible** client-side until you use "Remove completed" (✓ menu in Transfers).

## Completed files don't end up in the right folder / disappear

That's a **server** configuration matter, not the app's: check the paths in *aMule preferences → General → Folders on the server* and the container mappings. See [Server setup](Server-setup) (Unraid/Docker section and the note about the temp folder on the cache).

## The app icon didn't change color

The color applies to iPhone, iPad and Apple Vision Pro (iOS 16+), and to the Mac Dock icon while the app is running. Apple Watch always shows the original icon: watchOS offers no API for alternate icons. On the Mac, the icon shown in the Finder/Applications folder stays the original too.

## The iOS app expires after a few days

With a **free Apple ID**, apps installed from Xcode last 7 days. With the **Apple Developer Program** they last 1 year (and you can use TestFlight). The App Store version never expires. See [Installing on iPhone and iPad](Installing-on-iPhone-and-iPad).

## What does the "Server stopped" banner mean?

When `amuled` is stopped (or the connection drops), the app notices, **disconnects automatically** and shows the "Server stopped" banner on the connection screen. This is expected: restart the server and press Connect again.

## The history of already-downloaded files vanished after an update

Fixed since build 11. The saved data is now read in a **schema-change-resilient** way: the history survives app updates and, when present, the one saved by earlier versions is recovered too.

## How many days has a file been downloading?

In Transfers the app shows each download's **age** ("Age" column on the Mac, "N days" on iOS). Note: the count starts from when the app first saw the file, because the EC protocol doesn't provide the real creation date of the `.part` on the server.

## Is it safe to expose port 4712 to the Internet?

**No.** The EC protocol is not encrypted. Use a **VPN** (WireGuard/Tailscale). See the security section in [Server setup](Server-setup).
