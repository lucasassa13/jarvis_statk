J.A.R.V.I.S. STARK EDITION — PROTOTIPO PWA

Contenuto:
- index.html: interfaccia HUD responsive, sintesi vocale, riconoscimento vocale quando supportato, meteo via Open-Meteo, accesso fotocamera tramite permesso browser, apertura Gmail/WhatsApp/Spotify.
- manifest.webmanifest: configurazione installabile.
- sw.js: cache offline essenziale.

INSTALLAZIONE SU IPHONE:
1. Pubblicare i tre file su un hosting HTTPS (es. GitHub Pages o altro hosting statico).
2. Aprire l'indirizzo con Safari su iPhone.
3. Toccare Condividi > Aggiungi alla schermata Home.
4. Aprire JARVIS dalla nuova icona.

LIMITI IMPORTANTI:
- Il prototipo non ha accesso totale a iOS o ai dati interni di altre app.
- Il meteo usa Open-Meteo senza chiave API e richiede posizione e Internet.
- L'accesso camera dipende da HTTPS e dal permesso dell'utente.
- La descrizione intelligente delle immagini richiede ancora un modello AI di visione.
- Gmail, WhatsApp e Spotify vengono aperti; non sono collegati per leggere o inviare dati.
- Il riconoscimento vocale dipende dal supporto del browser; la sintesi vocale usa le voci disponibili sul dispositivo.
- Le conferme in questa demo proteggono le azioni di apertura; non autorizzano azioni in app esterne.
