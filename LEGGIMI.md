# App iOS «Gestionale» (Media Marketer)

Progetto generato con PWABuilder: un'app iOS che apre https://gestionale.mediamarketer.it a schermo intero.
Identificativo (Bundle ID): `it.mediamarketer.gestionale`.

## Come si compila senza Mac
Il file `.github/workflows/ios.yml` usa i Mac di GitHub Actions:
1. Crea un repository **privato** su GitHub e carica questa cartella (o collega GitHub a Claude e lo faccio io).
2. Ad ogni modifica GitHub controlla che il progetto compili (scheda *Actions*).
3. Quando l'account Apple Developer è attivo, imposta i 4 segreti elencati in testa a `ios.yml`
   e avvia a mano «App iOS» → *Run workflow*: l'app viene firmata e caricata su App Store Connect,
   da dove si distribuisce con TestFlight o come app «non in elenco».

## Prima del primo invio (una volta, su App Store Connect)
- Crea l'app con Bundle ID `it.mediamarketer.gestionale` e nome «Gestionale Media Marketer».
- Crea una chiave API (Utenti e accesso → Integrazioni → App Store Connect API, ruolo *App Manager*):
  scarica il file `.p8` (si scarica una volta sola) e annota Key ID e Issuer ID.

## Notifiche push
Il progetto ha la predisposizione Firebase (`PushNotifications.swift`, `GoogleService-Info.plist` da sostituire),
ancora spenta. Va attivata con un progetto Firebase e la chiave notifiche (APNs) di Apple.
