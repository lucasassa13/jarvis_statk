J.A.R.V.I.S. — STARK EDITION GRATUITA

CONTENUTO
- index.html: interfaccia mobile, voce, meteo, fotocamera, lettore Spotify incorporato e composizione email.
- manifest.webmanifest: configurazione PWA installabile.
- sw.js: cache offline essenziale.

INSTALLAZIONE SU IPHONE
1. Pubblicare i tre file su un hosting HTTPS statico.
2. Aprire l'indirizzo con Safari su iPhone.
3. Toccare Condividi > Aggiungi alla schermata Home.
4. Avviare J.A.R.V.I.S. dalla schermata Home.
5. Consentire l'accesso alla fotocamera e alla posizione quando richiesto.

FUNZIONI E LIMITI (SENZA CHIAVI API)
- Fotocamera: usa getUserMedia, scatta e salva una foto sul dispositivo. Richiede HTTPS.
- Spotify: usa il player ufficiale incorporato. Incollare un link pubblico di playlist/album/brano. Non richiede una chiave API sviluppatore. Alcuni contenuti, funzioni e modalità di ascolto dipendono dall'account e dalle regole Spotify.
- Gmail: compone una bozza e apre Gmail con i campi precompilati. L'utente verifica e invia in Gmail. Non legge la posta in arrivo e non invia email in background.
- Meteo: usa Open-Meteo senza chiave API.
- Voce: sintesi vocale tramite il browser/dispositivo. La dettatura Web Speech non è supportata in modo uniforme da tutti i browser iOS.
- Visione AI: non inclusa. La fotocamera acquisisce immagini, ma il riconoscimento automatico richiede un modello AI locale o un servizio esterno. Non viene simulata una capacità inesistente.

GRATUITÀ E PRIVACY
Il progetto non include backend a pagamento, chiavi API o Client Secret. L'hosting HTTPS può avere piani gratuiti (ad esempio GitHub Pages), soggetti ai termini del provider. Spotify e Gmail sono servizi esterni e possono richiedere l'accesso al proprio account. L'apertura di Gmail per inviare una bozza avviene fuori dal controllo diretto della pagina.

NOTA
Questa versione è progettata per iPhone e browser moderni. Il comportamento di installazione PWA e alcune API dipendono dalla versione di iOS/Safari.
