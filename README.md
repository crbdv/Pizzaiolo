# 'O Pizzaiuolo

Calcolatore ufficiale d' 'a pizza: dosi per pizza napoletana e in teglia, con il quaderno delle ricette (appunti, guaie, voto e foto).

Web app statica, installabile sul telefono e utilizzabile anche offline. Non serve nessun server: ricette e foto restano sul dispositivo di chi la usa. Dal quaderno si possono esportare e importare come backup.

## File

| File | A cosa serve |
|---|---|
| `index.html` | L'app intera |
| `manifest.webmanifest` | Nome, colori e icone per l'installazione |
| `sw.js` | Service worker: fa funzionare l'app offline |
| `icon.svg`, `icon-180.png`, `icon-192.png`, `icon-512.png` | Icone |

## Pubblicarla gratis

Tutti i file vanno nella stessa cartella, alla radice del sito. Serve HTTPS, che i servizi qui sotto danno già.

### Netlify Drop (il più rapido, nessun account Git)
1. Vai su https://app.netlify.com/drop
2. Trascina la cartella con questi file.
3. Ti dà subito un indirizzo `https://qualcosa.netlify.app`. Dalle impostazioni puoi cambiare il nome o collegare un tuo dominio.

### GitHub Pages
1. Crea un repository pubblico, ad esempio `pizzaiuolo`.
2. Carica questi file nella radice (Add file → Upload files).
3. Settings → Pages → Source: "Deploy from a branch", branch `main`, cartella `/ (root)`.
4. Dopo un minuto l'app è su `https://<tuo-utente>.github.io/pizzaiuolo/`.

## Installarla sul telefono
- **iPhone (Safari):** Condividi → Aggiungi alla schermata Home.
- **Android (Chrome):** menu ⋮ → Installa app (oppure Aggiungi a schermata Home).

## Aggiornare l'app
Sostituisci i file e ripubblica. Se cambi `index.html`, aumenta anche il numero in `sw.js` (`pizzaiuolo-v1` → `pizzaiuolo-v2`): così i telefoni scaricano la nuova versione invece di quella salvata.

## Note
- I dati di ciascuno restano nel suo browser: se svuota i dati del sito o cambia telefono senza backup, il quaderno si perde. Per questo c'è "Esporta" nel quaderno.
- Su iPhone l'audio rispetta il volume dei media. Se è tutto basso, alza il volume mentre l'app è aperta.
