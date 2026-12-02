# SmartFace – cose da sistemare e dati da inserire

Elenco raccolto dalla chat di lavoro sul sito. Spunta le voci man mano che sono fatte.

## Dati da fornire

- [x] **WhatsApp** – per ora non previsto: il pulsante resta nascosto nel codice. Se in futuro serve, inserire il numero.
      Nota originale: – il pulsante "Scrivici su WhatsApp" nella sezione Contattaci è nascosto finché non c'è il numero vero.
      In `index.html`: sostituire `39XXXXXXXXXX` (prefisso 39, senza + né spazi) e togliere `hidden` da `<div class="wa" hidden>`.
- [ ] **Partita IVA** – tolta dal footer e dalla Privacy Policy finché non è disponibile; da reinserire quando c'è.
- [ ] **Logo in alta risoluzione o vettoriale (SVG)** – il logo sul sito è ricavato da un'immagine 1080×1080: va bene per il web, non per stampa o insegne.
- [x] **Tempi di realizzazione** – fatto: nelle FAQ "a partire da 5 giorni lavorativi".
      Nota originale: – nelle FAQ i tempi sono "indicati nel preventivo"; se volete indicare un intervallo (es. "da 7 a 15 giorni"), fornirlo.
- [ ] **IVA sui prezzi** – nelle FAQ il sito base "parte da 150,00 €": chiarire se il prezzo è IVA inclusa, esclusa o se non si applica, e scriverlo.

## Pubblicazione e dominio

- [x] **GitHub Pages sul nuovo account** – verificato: il sito e i link delle card si aprono correttamente (Safari).
      Nota originale: – il repository è passato a `SmartFaceWebDesign/SmartFace`. Verificare in Settings → Pages che sia attivo
      ("Deploy from a branch", ramo `main`, cartella `/ (root)`). Nuovo indirizzo: https://smartfacewebdesign.github.io/SmartFace/
- [ ] **Vecchio indirizzo** `sikert17.github.io/SmartFace/` – dopo lo spostamento di norma non funziona più: aggiornare eventuali link già condivisi (bio Instagram, biglietti, ecc.).
- [ ] **Dominio personalizzato** (es. `smartface.it`) – da acquistare; poi impostare i DNS (CNAME `www` → `smartfacewebdesign.github.io`, record A per il dominio senza www) e inserirlo in Settings → Pages → Custom domain.
- [ ] **Nuova sessione Claude** – per lavorare sul sito, aprire le prossime sessioni con il repository `SmartFaceWebDesign/SmartFace` selezionato.

## Progetti nel portfolio

- [x] **Link delle card** – fatto: Studio Cerasa → https://bit.ly/4jJwTA2, Aurelio Carollo → https://bit.ly/4jM0F7d.
      Nota originale: – Studio Cerasa e Aurelio Carollo puntano ad anteprime private su Claude, che i visitatori non possono aprire.
      Soluzione: pubblicare i repository `studio-cerasa` e `Carollo-Coaching` con GitHub Pages e aggiornare i link delle card
      (oppure condividere le anteprime con "chiunque abbia il link").
- [ ] **Etichette delle card** – entrambe dicono "Sito professionale"; valutare etichette più specifiche (es. "Sito per studio professionale", "Sito per coach").

## Privacy e note legali

- [x] **Caratteri della pagina Privacy** – fatto: anche privacy.html usa i caratteri ospitati sul sito, nessuna richiesta a Google.
      Nota originale: – `privacy.html` carica ancora i caratteri da Google Fonts, mentre la home li ospita sul sito.
      Allineare `privacy.html` alla home, così nessuna pagina contatta Google.
- [ ] **Coerenza dell'informativa** – far verificare il testo della Privacy Policy da un consulente (servizi usati: Netlify per hosting e modulo, WhatsApp).
- [ ] **Accordi con i clienti** – se SmartFace gestisce dati o pagamenti per conto dei clienti, valutare un accordo scritto da "responsabile del trattamento" (GDPR).

## Modulo contatti

- [ ] **Notifica email dei moduli Netlify** – in Netlify → Forms → Submission notifications aggiungere una notifica email verso smartface.webdesign@gmail.com (se l'indirizzo non è del team, confermare dall'email che arriva).
- [ ] **Prova di invio** – dopo la pubblicazione su `main`, inviare una richiesta di prova con dati realistici (email vera, frase vera) e controllare Gmail, anche Spam e Promozioni.
- [ ] **Disattivare Formspree** – solo dopo la prova riuscita; prima scaricare le richieste da conservare (archivio di 30 giorni).
- [ ] **Disattivare GitHub Pages** – Settings → Pages: su GitHub Pages il nuovo modulo non funziona, e due copie del sito si fanno concorrenza su Google.
- [ ] **Rendere pubblico il sito su Netlify** – oggi è visibile solo dopo il login al team Netlify.
- [ ] **Conferma automatica a chi scrive** – da attivare quando c'è il dominio (serve un dominio verificato su Resend o Brevo).

- [x] **Telefono obbligatorio** – fatto, il campo è di nuovo obbligatorio.
      Nota originale: – nella versione dell'anteprima portata sul sito il campo Telefono è diventato facoltativo (prima era obbligatorio). Decidere quale tenere.
- [x] **Modulo contatti** – verificato: le richieste arrivano tramite Formspree.
      Nota originale: – verificare su formspree.io (modulo `mdeegvzr` → Settings) l'indirizzo che riceve le richieste.

## Già fatto (per riferimento)

- Modulo collegato a Formspree, con consenso privacy obbligatorio e tendina "Di cosa hai bisogno?" con campo "Spiegaci meglio".
- Pagina Privacy Policy con i dati del Titolare (Progetto SmartFace, Palermo, smartface.webdesign@gmail.com).
- Nuovo logo con il profilo del viso, sezioni Come lavoriamo e FAQ, prezzo di partenza del sito base nelle FAQ.
