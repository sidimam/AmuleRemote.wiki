# aMule Remote

**aMule Remote** è un'app nativa per **macOS, iOS e iPadOS** che permette di controllare da remoto un server **aMule (`amuled`)** — ad esempio in esecuzione su NAS, Raspberry Pi, Unraid o qualsiasi computer di casa — tramite il protocollo **EC (External Connections)**, lo stesso usato da aMuleGUI e amulecmd.

L'app non scarica file sul dispositivo e non contiene alcun catalogo di contenuti: è semplicemente un **pannello di controllo** per il *tuo* server aMule.

> Compatibile con il protocollo EC `0x0204` (aMule 2.3.x).

<p align="center">
  <a href="https://github.com/sidimam/AmuleRemoteiOS/releases/latest/download/aMuleRemote-macOS.dmg">
    <img src="https://img.shields.io/badge/macOS-Scarica_il_DMG_(ultima_versione)-0071e3?style=for-the-badge&logo=apple&logoColor=white" alt="Scarica il DMG per macOS" height="44">
  </a>
  &nbsp;&nbsp;
  <a href="https://apps.apple.com/it/app/amule-remote/id6800020841">
    <img src="https://tools.applemediaservices.com/api/badges/download-on-the-app-store/black/it-it?size=250x83" alt="Scarica dall'App Store per iPhone e iPad" height="44">
  </a>
</p>


## Indice del wiki

- **[📥 Download](Download)** — scarica l'app per macOS (DMG notarizzato) e iOS
- **[Configurazione del server](Configurazione-del-server)** — come abilitare le External Connections su `amuled` (incluso Unraid/Docker)
- **[Funzionalità](Funzionalità)** — elenco completo di cosa puoi fare
- **[Compilazione e firma](Compilazione-e-firma)** — come compilare le app da sorgente
- **[Installazione su iPhone/iPad](Installazione-su-iPhone-e-iPad)** — via Xcode o TestFlight
- **[Protocollo EC](Protocollo-EC)** — dettagli tecnici dell'implementazione
- **[FAQ e risoluzione problemi](FAQ)**
- **[Privacy](Privacy)**

## Panoramica rapida

| Piattaforma | Come si ottiene |
|---|---|
| **macOS** | **[DMG dalla pagina Release](https://github.com/sidimam/AmuleRemoteiOS/releases/latest)** — firmato Developer ID e notarizzato da Apple (vedi [Download](Download)) |
| **iPhone / iPad** | **[App Store](https://apps.apple.com/it/app/amule-remote/id6800020841)** (gratis) — o da sorgente con Xcode |

## Requisiti

- Un server **amuled** in esecuzione con le **External Connections abilitate** (vedi [Configurazione del server](Configurazione-del-server)).
- La **porta EC** (default `4712`) raggiungibile dal dispositivo.
- Per l'accesso da fuori casa: una **VPN** (WireGuard/Tailscale) è fortemente consigliata, perché il protocollo EC non è cifrato.

## Licenza e crediti

Progetto di **Simone Di Mambro**. Il protocollo EC è quello del [progetto aMule](https://amule-org.github.io).
