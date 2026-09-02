# Download

<p align="center">
  <a href="https://github.com/sidimam/AmuleRemoteiOS/releases/latest/download/aMuleRemote-macOS.dmg">
    <img src="https://img.shields.io/badge/macOS-Scarica_il_DMG_(ultima_versione)-0071e3?style=for-the-badge&logo=apple&logoColor=white" alt="Scarica il DMG per macOS" height="44">
  </a>
  &nbsp;&nbsp;
  <a href="https://apps.apple.com/it/app/amule-remote/id6800020841">
    <img src="https://tools.applemediaservices.com/api/badges/download-on-the-app-store/black/it-it?size=250x83" alt="Scarica dall'App Store per iPhone e iPad" height="44">
  </a>
</p>

## macOS — DMG (consigliato)

Scarica **`aMuleRemote-macOS.dmg`** dall'ultima release:

**➡️ [Scarica l'ultima versione](https://github.com/sidimam/AmuleRemoteiOS/releases/latest)**

### Installazione

1. Apri il file `.dmg` scaricato.
2. Nella finestra che si apre, **trascina l'icona di aMule Remote sulla cartella Applications** che trovi accanto.
3. Espelli il disco e avvia **aMule Remote** dal Launchpad o da `/Applicazioni`.

L'app è firmata con **Developer ID** e **notarizzata da Apple**: si avvia subito,
senza avvisi di Gatekeeper, senza "clic destro → Apri" e senza richieste di
password del portachiavi. Richiede un Mac **Apple Silicon** (M1 o successivi) con
macOS 14 o successivo.

Nella pagina delle release è disponibile anche `aMuleRemote-macOS.zip` (stessa
app, stessa firma) per chi preferisce lo zip.

## iPhone / iPad

- **App Store**: [aMule Remote su App Store](https://apps.apple.com/it/app/amule-remote/id6800020841) — la versione 1.1 (build 16) è in arrivo, con app per **Apple Watch** inclusa.
- **TestFlight**: build di anteprima per gli utenti invitati.
- **Da sorgente**: si compila con Xcode — vedi
  [Installazione su iPhone/iPad](Installazione-su-iPhone-e-iPad).

## Prova senza server (modalità demo)

Dalla build 15 l'app include una **modalità demo**: nella schermata di
connessione tocca **"Prova la modalità demo"** (oppure inserisci `DEMO` come
host e `DEMO` come password). L'app si popola con dati di esempio, senza alcun
server: utile per esplorare l'interfaccia prima di configurare `amuled`.

## Dopo l'installazione

Per collegarti al tuo server serve `amuled` con le **External Connections**
abilitate: vedi [Configurazione del server](Configurazione-del-server).
