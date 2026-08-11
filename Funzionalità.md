# Funzionalità

## Trasferimenti (download)

- Coda download con **avanzamento**, velocità, **fonti**, tempo stimato, priorità ed **età** (da quanti giorni il file è in coda).
- Barra di avanzamento **colorata** per stato: verde = completo, blu = in trasferimento, arancione = in pausa, rosso = in attesa senza fonti, rosso scuro = errore.
- Azioni: **pausa / riprendi / ferma / elimina**, impostazione **priorità** (bassa/normale/alta/auto), assegnazione **categoria**.
- **Selezione multipla** per applicare le azioni a più file insieme.
- **Aggiunta link eD2k** (`ed2k://…`).
- **Rimozione dei completati**; i file completati restano visibili finché non li rimuovi tu.
- I nomi mostrati sono quelli reali dei file (non i percorsi interni `.part`).

## Ricerca

- Modalità **Locale** e **Globale (server)** — default: Globale. *(La ricerca su Kademlia non è offerta; la rete Kad resta comunque avviabile/arrestabile dalla sezione Server.)*
- Filtri: **tipo di file**, **estensione**, **dimensione minima/massima** (KB/MB/GB su Mac).
- **Ricerca a schede**: ogni ricerca apre una scheda; puoi tornare alle ricerche precedenti e scaricare i file quando vuoi.
- **Timeout automatico** di 120 secondi: una ricerca troppo lunga si ferma da sola (i risultati già ricevuti restano).
- Doppio clic / tocco per avviare il download di un risultato.
- **Risultati evidenziati**: un file già presente nei tuoi trasferimenti appare in **rosso**, uno già scaricato in precedenza in **verde**.

## Server

- Elenco server con **utenti**, **file**, **ping** e conteggio errori.
- **Connetti** a un server specifico (doppio clic / tocco), **connessione automatica**, **disconnetti**.
- **Aggiungi** / **rimuovi** server, **aggiorna la lista** da URL (`server.met`).
- Controllo delle reti **eD2k** e **Kademlia** (avvia/ferma).

## File condivisi *(solo macOS)*

- Elenco dei file condivisi con richieste, upload e priorità.
- Ricarica delle cartelle condivise, copia link eD2k.

## Statistiche e Log

- Velocità, limiti, utenti/file per rete, nodi Kad, totali di sessione.
- **Log del server** in tempo reale.

## Impostazioni di aMule (remote)

Lette e **scritte** direttamente su `amuled`. La struttura rispecchia le voci di `amule.conf`.

**macOS** — set completo:

- **Generale**: nickname, cartelle (incoming, temp, condivise), categorie.
- **Connessione**: limiti di banda, porte TCP/UDP, limiti connessioni, reti abilitate.
- **Server**: gestione lista, connessione sicura, punteggio, ecc.
- **File**: ICH, AICH, allocazione, spazio libero, nuovi download in pausa…
- **Sicurezza**: ipfilter, offuscamento del protocollo, SecIdent, chi vede i condivisi.
- **Filtri**: filtro messaggi, firma in linea.
- **Avanzate**: core tweaks (buffer, coda upload, keepalive) e URL nodes.dat Kademlia.
- **Controllo remoto**: webserver (amuleweb).

**iOS / iPadOS** — le voci più utili: Generale e cartelle, Connessione, Server, File, Sicurezza, Avanzate.

## Specifico per iOS / iPadOS

- Interfaccia a **tab** (Trasferimenti, Ricerca, Server, Altro).
- **Notifiche** al completamento di un download, con inoltro automatico su **Apple Watch**.
- **Ordinamento** delle liste (incluso "Appena aggiunti").
- **Disconnessione automatica** dopo un periodo di inattività **impostabile** (default 120 s) per risparmiare batteria e dati.
- Salvataggio di server e password nel **Portachiavi**.
- **Server interrotto**: se `amuled` si ferma, l'app si disconnette da sola e mostra un banner "Server interrotto" invece di un errore di rete tecnico (vale anche su macOS).

## Specifico per macOS

- Finestra a colonne ordinabili in stile aMuleGUI.
- Sezione **File condivisi** dedicata.
