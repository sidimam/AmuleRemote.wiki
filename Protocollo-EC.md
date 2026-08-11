# Protocollo EC (dettagli tecnici)

aMule Remote implementa da zero il protocollo **EC (External Connections)** di aMule, versione **`0x0204`**, compatibile con aMule 2.3.x. Di seguito i dettagli principali dell'implementazione (utili per chi vuole contribuire).

## Framing di trasmissione

Ogni pacchetto è preceduto da un header di 8 byte (tutti i numeri **big-endian**):

```
u32 flags
u32 lunghezza_payload
```

Il payload contiene: `u8 opcode`, `u16 numero_tag`, seguìto dai tag.

I flag di base valgono `0x20`. Possono includere `EC_FLAG_ZLIB` (payload compresso con zlib) e `EC_FLAG_UTF8_NUMBERS`. L'app invia sempre in chiaro (niente zlib/utf8-numbers) e sa **decomprimere** le risposte zlib del server.

## Formato dei tag

Ogni tag sul filo (modalità normale):

```
u16  (nome << 1) | ha_figli
u8   tipo
u32  lunghezza_tag
[ u16 numero_figli + figli... ]   (se ha_figli)
byte del valore
```

`lunghezza_tag` = lunghezza del valore + dimensione serializzata di tutti i figli (header di 7 byte per figlio, +2 byte se quel figlio ha a sua volta figli, ricorsivamente).

Tipi supportati: `uint8/16/32/64`, `string` (NUL-terminata), `double` (ASCII), `ipv4`, `hash16`, `custom`.

## Autenticazione (handshake)

1. Il client invia **`EC_OP_AUTH_REQ`** con nome client, versione e `EC_TAG_PROTOCOL_VERSION`.
2. Il server risponde con **`EC_OP_AUTH_SALT`** contenente un salt.
3. Il client calcola:

   ```
   passHex  = md5_hex(password)
   saltHex  = md5_hex( sprintf("%llX", salt) )      // salt maiuscolo esadecimale
   hashFinale = MD5( passHex.lowercased() + saltHex )
   ```

4. Il client invia **`EC_OP_AUTH_PASSWD`** con `EC_TAG_PASSWD_HASH` = `hashFinale`.
5. Il server risponde **`EC_OP_AUTH_OK`** (o `EC_OP_AUTH_FAIL`).

## Serializzazione delle richieste

Le operazioni usano opcode e tag documentati in `ECCodes.abstract`/`ECTagTypes.abstract` del progetto aMule. Esempi implementati:

| Operazione | OpCode |
|---|---|
| Statistiche | `EC_OP_STAT_REQ` |
| Stato connessione | `EC_OP_GET_CONNSTATE` |
| Coda download | `EC_OP_GET_DLOAD_QUEUE` |
| Pausa/riprendi/prio/elimina | `EC_OP_PARTFILE_*` |
| Ricerca | `EC_OP_SEARCH_START/PROGRESS/RESULTS` |
| Scarica risultato | `EC_OP_DOWNLOAD_SEARCH_RESULT` |
| Lista/gestione server | `EC_OP_GET_SERVER_LIST`, `EC_OP_SERVER_*` |
| Preferenze | `EC_OP_GET/SET_PREFERENCES` |

## Nota sulla concorrenza

Il protocollo EC **non ha ID di richiesta**: le risposte si abbinano alle richieste solo per **ordine**. Il client serializza quindi le richieste con una coda FIFO: una sola coppia richiesta/risposta può essere sul filo in un dato momento, altrimenti le letture dal socket si mescolerebbero.

## Verifica

L'implementazione è stata verificata end-to-end contro un `amuled` 2.3.x reale (in Docker): autenticazione, statistiche, gestione server, link eD2k, coda download, pausa/priorità/eliminazione, ricerca, lettura e scrittura delle preferenze, log, e rifiuto della password errata.
