# FAQ e risoluzione problemi

## Posso provare l'app senza avere un server aMule?

Sì: nella schermata di connessione tocca **"Prova la modalità demo"** (oppure inserisci `DEMO` come host e `DEMO` come password). L'app si popola con dati di esempio e tutte le funzioni sono utilizzabili, senza alcuna connessione di rete. Per uscire dalla demo usa Disconnetti.

## L'app si connette ma non vedo download / server / configurazione

Assicurati di usare una versione recente. Un bug ormai risolto lasciava le liste vuote perché le richieste EC concorrenti si sovrapponevano. Aggiorna all'ultima build.

## Errore "NWError -65554 NoSuchRecord" al login

Significa che l'app non riesce a **risolvere l'indirizzo del server** (errore DNS). La causa più comune è uno **spazio accidentale** all'inizio o alla fine dell'host (es. incollato con uno spazio davanti). Dalla build 12 l'app rimuove automaticamente gli spazi dall'host; se usi una versione precedente, cancella e riscrivi l'indirizzo del server senza spazi. Verifica anche che l'hostname sia corretto e raggiungibile (VPN attiva se sei fuori casa).

## Il tasto "Connetti" resta con la rotellina all'infinito

Se il server non è raggiungibile, la connessione ora **scade dopo 12 secondi** con un messaggio d'errore. Se resta bloccato: verifica che l'host, la porta e la password siano corretti e che il server sia raggiungibile (VPN attiva se sei fuori casa).

## Come verifico se il server è raggiungibile?

Su iOS, in **Altro → Test connessione**, puoi controllare se la **porta EC** (4712) del server risponde e, opzionalmente, se un **webserver** risponde a un dominio che indichi tu (via HTTPS o HTTP). Utile per capire se il problema è di rete/VPN prima ancora di provare il login. Il test non usa la password: verifica solo la raggiungibilità.

## "Autenticazione fallita: password errata"

`ECPassword` in `amule.conf` deve contenere **l'hash MD5** della password, non la password in chiaro. Rigeneralo con:

```bash
echo -n "lamiapassword" | md5sum
```

E nell'app inserisci la password **in chiaro** (l'app calcola l'hash da sola).

## Quando seleziono un server si connette a un altro

Il comando di connessione è mirato al server scelto, ma se quel server è **morto** (non risponde), è **amuled** stesso che ripiega su un altro server (opzione "Riconnetti automaticamente"). Scegli server con pochi errori e ping basso, oppure disattiva la riconnessione automatica in *Impostazioni aMule → Connessione*.

## I file completati spariscono dalla lista

Comportamento normale di `amuled` (rimuove i completati dalla coda). L'app li **mantiene visibili** lato client finché non premi "Rimuovi completati".

## I file completati non finiscono nella cartella giusta / spariscono

È una questione di configurazione del **server**, non dell'app: verifica i percorsi in *Impostazioni aMule → Generale → Cartelle sul server* e le mappature del container. Vedi [Configurazione del server](Configurazione-del-server) (sezione Unraid/Docker e la nota sulla cartella temporanea nella cache).

## La password non si compila da sola con l'AutoFill di iOS

Risolto in una build recente: prima un aggiornamento interno la cancellava subito. Aggiorna all'ultima versione.

## L'app iOS scade dopo pochi giorni

Con un **Apple ID gratuito** le app installate da Xcode durano 7 giorni. Con l'**Apple Developer Program** durano 1 anno (e puoi usare TestFlight). Vedi [Installazione su iPhone/iPad](Installazione-su-iPhone-e-iPad).

## Cosa significa il banner "Server interrotto"?

Quando `amuled` viene fermato (o la connessione cade), l'app se ne accorge, si **disconnette automaticamente** e mostra il banner "Server interrotto" nella schermata di connessione. È il comportamento previsto: riavvia il server e premi di nuovo Connetti.

## La cronologia dei file già scaricati è sparita dopo un aggiornamento

Risolto dalla build 11. Nelle versioni precedenti, aggiungendo nuovi campi ai dati salvati, la cronologia (file già scaricati, mostrati in verde nella ricerca) poteva non essere più letta dopo un aggiornamento dell'app. Ora la lettura dei dati salvati è **resiliente ai cambi di schema**: la cronologia sopravvive agli aggiornamenti e, se presente, viene recuperata anche quella salvata dalle versioni precedenti.

## Da quanti giorni un file è in download?

Nei Trasferimenti l'app mostra l'**età** di ogni download (colonna "Età" su macOS, "da N giorni" su iOS). Nota: il conteggio parte da quando l'app ha visto il file per la prima volta, perché il protocollo EC non fornisce la data reale di creazione del `.part` sul server.

## È sicuro esporre la porta 4712 su Internet?

**No.** Il protocollo EC non è cifrato. Usa una **VPN** (WireGuard/Tailscale). Vedi la sezione sicurezza in [Configurazione del server](Configurazione-del-server).
