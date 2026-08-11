# Compilazione e firma

## macOS

Richiede i **Command Line Tools** di Xcode (Swift 5.9+).

```bash
cd aMuleRemote
swift build -c release
```

Per aggiornare il bundle `aMule Remote.app` dopo una modifica:

```bash
swift build -c release
cp .build/release/AmuleRemote "aMule Remote.app/Contents/MacOS/aMule Remote"
codesign --force --deep --sign "aMule Remote Signing" "aMule Remote.app"
```

L'app usa un **certificato di firma locale** (autofirmato, valido 10 anni) creato nel Portachiavi, così la firma resta stabile tra le ricompilazioni e il Portachiavi non richiede autorizzazioni ripetute. È valida solo sul Mac su cui è stata creata.

## iOS / iPadOS

Richiede **Xcode completo** (gratuito dal Mac App Store).

Il progetto Xcode è generato da `project.yml` con [XcodeGen](https://github.com/yonaskolb/XcodeGen):

```bash
xcodegen generate
```

Poi apri `AmuleRemoteiOS.xcodeproj`, imposta il tuo **Team** in *Signing & Capabilities* e compila. Vedi [Installazione su iPhone/iPad](Installazione-su-iPhone-e-iPad).

### Versioning

La *marketing version* resta fissa a **1.0**; cambia solo il **numero di build** progressivo (`CURRENT_PROJECT_VERSION` in `project.yml` e `CFBundleVersion` nell'`Info.plist` del Mac). Le due piattaforme vengono mantenute allineate.

## Struttura del progetto

```
aMuleRemote/
├── Package.swift                 # target macOS (SPM)
├── project.yml                   # spec XcodeGen per il target iOS
├── Sources/AmuleRemote/          # CODICE CONDIVISO (macOS + iOS)
│   ├── ECCodes.swift             # costanti del protocollo EC
│   ├── ECPacket.swift            # serializzazione tag/pacchetti
│   ├── ECClient.swift            # client TCP + handshake auth
│   ├── Models.swift              # modelli dati (download, server, …)
│   ├── RemotePrefs.swift         # preferenze remote di amuled
│   ├── AppState.swift            # logica applicativa
│   ├── Keychain.swift            # salvataggio credenziali
│   ├── App.swift / *View.swift   # interfaccia macOS (SwiftUI)
├── iOS/                          # interfaccia iOS/iPadOS (SwiftUI)
└── docs/                         # pagina privacy (GitHub Pages)
```

Il **motore EC** (`ECCodes`, `ECPacket`, `ECClient`, `Models`, `RemotePrefs`, `AppState`, `Keychain`) è condiviso tra macOS e iOS; cambia solo il livello di interfaccia.
