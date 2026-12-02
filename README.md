# SmartFace

Sito web di SmartFace: siti web su misura per attività commerciali, con prenotazioni, appuntamenti, acquisti online e collegamenti a gestionali, calendari e circuiti di pagamento.

Il sito è una singola pagina statica (`index.html`) scritta in HTML, CSS e JavaScript, senza dipendenze da installare.

## Vederlo in locale

Apri `index.html` nel browser.

## Pubblicazione

Il sito è pubblicato su **Netlify** (progetto `smartfacewebdesign`), collegato a questo repository:

- ogni push sul ramo `main` viene pubblicato in automatico (15 crediti a pubblicazione sul piano Free);
- ogni pull request riceve un'anteprima gratuita, utile per controllare le modifiche prima di unirle.

## Modulo contatti

Il modulo usa i **moduli Netlify** (`name="contatti"`, `data-netlify="true"`), con campo nascosto anti-bot (`bot-field`) e filtro antispam di Netlify.
Le richieste si leggono in Netlify → Forms; la notifica email si imposta in Forms → Submission notifications.
Il campo `email` del modulo fa sì che premendo "Rispondi" si scriva direttamente a chi ha compilato il modulo.
