# Installazione su iPhone e iPad

Ci sono due modi per installare l'app sul dispositivo.

## A) Via Xcode (cavo)

1. Installa **Xcode** dal Mac App Store e aprilo una volta (accetta la licenza, installa la piattaforma iOS).
2. Aggiungi il tuo **Apple ID** in *Xcode → Settings → Accounts*.
3. Apri `AmuleRemoteiOS.xcodeproj`, seleziona il target → *Signing & Capabilities* → scegli il tuo **Team**.
4. Collega l'iPhone/iPad col cavo e **autorizza** il computer sul dispositivo.
5. La prima volta, sul dispositivo attiva la **Modalità Sviluppatore**: *Impostazioni → Privacy e Sicurezza → Modalità Sviluppatore* (il dispositivo si riavvia).
6. In Xcode seleziona il tuo dispositivo e premi **▶ Run**.
7. Se l'app non si apre: *Impostazioni → Generali → VPN e gestione dispositivi → il tuo Apple ID → Autorizza*.

### Durata dell'installazione

- **Apple ID gratuito**: l'app scade dopo **7 giorni** (basta ricollegare e rifare Run).
- **Apple Developer Program** (a pagamento): la firma dura **1 anno**.

## B) Via TestFlight

Se hai l'Apple Developer Program, puoi distribuire l'app tramite **TestFlight** e installarla/aggiornarla **via internet**, senza cavo:

1. Carica la build su App Store Connect.
2. Aggiungi te stesso come tester interno.
3. Sul dispositivo installa l'app **TestFlight** e accetta l'invito (o inserisci il codice di riscatto).
4. Gli aggiornamenti successivi si installano con un tocco su *Aggiorna*.

> Su TestFlight assicurati di essere loggato con lo **stesso Apple ID** dell'account sviluppatore.

## Modalità Sviluppatore non visibile?

La voce *Modalità Sviluppatore* compare **solo dopo** che Xcode ha tentato di installare un'app di sviluppo sul dispositivo. Collega il dispositivo, avvia un Run da Xcode una volta, poi ricontrolla in *Impostazioni → Privacy e Sicurezza*.
