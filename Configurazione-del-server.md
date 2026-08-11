# Configurazione del server

Per usare aMule Remote devi abilitare le **External Connections (EC)** sul tuo `amuled`.

## 1. Modifica `amule.conf`

Nel file di configurazione di aMule (di solito `~/.aMule/amule.conf`, oppure nella cartella di configurazione del container) trova la sezione `[ExternalConnect]`:

```ini
[ExternalConnect]
AcceptExternalConnections=1
ECPort=4712
ECPassword=<MD5 della tua password>
```

- **`AcceptExternalConnections=1`** abilita le connessioni esterne.
- **`ECPort=4712`** è la porta (puoi cambiarla, ricordati di riportarla nell'app).
- **`ECPassword`** deve contenere **l'hash MD5** della password, non la password in chiaro.

### Generare l'hash MD5 della password

```bash
echo -n "lamiapassword" | md5sum
```

Copia la stringa risultante (32 caratteri esadecimali) come valore di `ECPassword`.

> ⚠️ Modifica il file **a `amuled` fermo**, altrimenti al riavvio le tue modifiche verranno sovrascritte.

## 2. Riavvia amuled

Riavvia il demone (o il container) per applicare le modifiche.

## 3. Apri/inoltra la porta

Assicurati che la porta EC (default **4712/TCP**) sia raggiungibile dal dispositivo:

- **Stessa rete locale**: di solito funziona subito.
- **Da fuori casa**: NON esporre la 4712 direttamente su Internet. Usa una **VPN** (vedi sotto).

## Caso specifico: Unraid / Docker

Nei container aMule la configurazione vive in un volume mappato (es. `/config` o `/home/amule/.aMule`). Punti di attenzione tipici:

1. **Path mapping**: verifica che le cartelle **Incoming** e **Temp** dell'app siano mappate a share reali di Unraid, non solo a `appdata` (che di solito sta sulla cache SSD). Puoi controllare i percorsi visti dal server in *Impostazioni aMule → Generale → Cartelle sul server*.
2. **Porta EC**: esponi la **4712/TCP** del container nelle *Port mappings*.
3. Dopo aver modificato `amule.conf`, riavvia il container.

### ⚠️ Cartella temporanea sulla cache

Se la cartella dei file temporanei punta dentro `appdata` (cache SSD), i download in corso possono riempire la cache e impedire il completamento dei file. In quel caso, a container fermo, sposta i `.part` in una cartella su un disco capiente e aggiorna `TempDir` di conseguenza.

## Sicurezza: usa una VPN

Il protocollo EC **non è cifrato**: la password è hashata ma il traffico dei comandi no. Per l'accesso remoto:

- **WireGuard** (molti router, incluso FRITZ!Box, lo supportano nativamente), oppure
- **Tailscale** installato sul NAS/server.

Con la VPN attiva, nell'app usi semplicemente l'IP interno del server. Evita di aprire la porta 4712 su Internet.
