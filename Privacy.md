# Privacy

**aMule Remote does not collect, store or transmit any personal data.**

- The app is a remote control for an aMule server (`amuled`) **owned by the user**. It connects exclusively to the server address the user enters.
- The server address is stored **only on the user's device**, in the app's own data (the server profile); the access password is stored in the system **Keychain**. Since 1.5.3 the passwords saved in plain text by 1.5.1 and 1.5.2 are moved into the Keychain at the first launch.
- **Optional iCloud sync** (off by default): if turned on, server profiles (without passwords) and app settings are stored in the user's own iCloud account as a file **encrypted with AES-GCM 256** (the app's iCloud folder; for Apple TV, Key-Value Storage), while passwords and the encryption key are in the user's **iCloud Keychain** — Apple infrastructure, under the user's Apple Account; the developer has no access to it.
- No data is sent to the developers or to third parties.
- No advertising, no tracking, no accounts.
- The only network communication happens between the device and the aMule server specified by the user, over the EC (External Connections) protocol.
- **Optional additional information** (since 1.5.4): if the user runs the companion *amule-info* service on the same server, the app sends it the names of the search results (authenticated with a hash of the EC password) and receives covers, ratings and descriptions. Cover images and 30-second previews are loaded directly from the public sources that publish them (for example TMDB, Open Library, Wikipedia, Apple): like any web request they see the device's IP address, but no account, identifier or personal data is sent. Without the service the app contacts nothing but the aMule server.
- The app does not download files to the device and contains no catalog of content.
- Notifications are generated locally on the device; no push server is involved.

Official page: **https://sidimam.github.io/AmuleRemote/**
