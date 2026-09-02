# Funzionalità

## Novità della versione 1.1 (build 16)

- **Tema chiaro / scuro / di sistema** — selettore su iOS (*Altro → Impostazioni app*) e macOS (*Impostazioni, ⌘,*).
- **7 lingue**: italiano, inglese, spagnolo, francese, tedesco, cinese semplificato e arabo (layout destra→sinistra) — selettore in-app con opzione **Sistema**, cambio immediato dell'interfaccia.
- **Profili server**: più server amuled salvati con nome; **profilo predefinito** ★ proposto all'avvio; cambio rapido dalla tab Altro (iOS) o dal footer della barra laterale (macOS). Il server già configurato migra da solo al primo avvio.
- **Blocco con Face ID / Touch ID** (opzionale): l'app chiede l'autenticazione biometrica all'apertura e, su iOS, al ritorno in primo piano; fallback al codice del dispositivo.
- **Notifiche**: download completati e **disconnessioni dalle reti eD2k/Kad**. Su iOS il monitoraggio continua anche dopo la disconnessione per inattività (controllo al minuto finché l'app è aperta) e periodicamente in background con il Background App Refresh.
- **App per Apple Watch**: velocità down/up, stato reti e coda download con avanzamento, sincronizzati dall'iPhone; le notifiche arrivano al polso.
- **Siri e Comandi rapidi** *(iOS)*: «Stato di aMule Remote», «Metti in pausa i download», «Riprendi i download», «Aggiungi link eD2k» — funzionano anche ad app chiusa.
- **Link `ed2k://` cliccabili**: un tocco/clic su un link eD2k in Safari, Mail o altrove apre l'app e accoda il download previa conferma.
- **Icona adattiva**: variante scura e "tinted" su iOS 18+; su macOS l'icona del Dock segue il tema di sistema.

## Modalità demo

Dalla schermata di connessione, il pulsante **"Prova la modalità demo"** (o l'inserimento di `DEMO` come host e `DEMO` come password) apre l'app **popolata con dati di esempio** — contenuti liberi come open movie, ISO Linux e testi del Progetto Gutenberg — senza bisogno di un server. Tutte le funzioni sono utilizzabili e simulate in locale (nessuna connessione di rete): utile per esplorare l'app prima di configurare `amuled`. Per uscire: *Altro → Disconnetti* (iOS) o Disconnetti (macOS).

## Trasferimenti (download)

- Coda download con **avanzamento**, velocità, **fonti**, tempo stimato, priorità ed **età** (da quanti giorni il file è in coda).
- Barra di avanzamento **colorata** per stato: verde = completo, blu = in trasferimento, arancione = in pausa, rosso = in attesa senza fonti, rosso scuro = errore.
- Azioni: **pausa / riprendi / ferma / elimina**, impostazione **priorità** (bassa/normale/alta/auto), assegnazione **categoria**.
- **Selezione multipla** per applicare le azioni a più file insieme.
- **Aggiunta link eD2k** (`ed2k://…`).
- **Rimozione dei completati**; i file completati restano visibili finché non li rimuovi tu.
- I nomi mostrati sono quelli reali dei file (non i percorsi interni `.part`).

## Ricerca

- Modalità **Locale** e **Globale (server)** — default: Globale. *(La ricerca su Kademlia non è offerta; su macOS la rete Kad resta comunque avviabile/arrestabile dalla sezione Server.)*
- Filtri: **tipo di file**, **estensione**, **dimensione minima/massima** (KB/MB/GB su Mac).
- **Ricerca a schede**: ogni ricerca apre una scheda; puoi tornare alle ricerche precedenti e scaricare i file quando vuoi.
- **Timeout automatico** di 120 secondi: una ricerca troppo lunga si ferma da sola (i risultati già ricevuti restano).
- Doppio clic / tocco per avviare il download di un risultato.
- **Risultati evidenziati**: un file già presente nei tuoi trasferimenti appare in **rosso**, uno già scaricato in precedenza in **verde**.

## Server

- Elenco server con **utenti**, **file**, **ping** e conteggio errori.
- **Connetti** a un server specifico (doppio clic / tocco), **connessione automatica**, **disconnetti**.
- **Aggiungi** / **rimuovi** server, **aggiorna la lista** da URL (`server.met`).
- Controllo delle reti **eD2k** e **Kademlia** (avvia/ferma) *(macOS)*.
- Su **iOS** la sezione Server è essenziale: connetti / disconnetti, aggiungi / rimuovi, e un menu con "Aggiorna lista server" e "Ricarica dal server".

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

**iOS / iPadOS** — l'editor completo delle preferenze remote è disponibile su **macOS**. Su iOS la sezione "Altro" è dedicata a diagnostica e informazioni (Statistiche, Log, Test connessione, Informazioni app) anziché alla modifica di `amule.conf`.

## Specifico per iOS / iPadOS

- Interfaccia a **tab** (Trasferimenti, Ricerca, Server, Altro).
- **Notifiche** al completamento di un download, con inoltro automatico su **Apple Watch**.
- **Ordinamento** delle liste (incluso "Appena aggiunti"); il controllo di ordinamento è nella stessa posizione (in alto a sinistra) in Ricerca e Trasferimenti.
- **Test connessione** (in "Altro"): verifica che la **porta EC** (4712) del server risponda e, opzionalmente, che un **webserver** risponda a un dominio configurabile (via HTTPS/HTTP).
- **Informazioni app** (in "Altro"): versione e numero di build in uso.
- **Disconnessione automatica** dopo un periodo di inattività **impostabile** (default 120 s) per risparmiare batteria e dati.
- Salvataggio di server e password nel **Portachiavi**.
- **Server interrotto**: se `amuled` si ferma, l'app si disconnette da sola e mostra un banner "Server interrotto" invece di un errore di rete tecnico (vale anche su macOS).

## Specifico per macOS

- Finestra a colonne ordinabili in stile aMuleGUI.
- Sezione **File condivisi** dedicata.
