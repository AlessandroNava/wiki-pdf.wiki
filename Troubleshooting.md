# ❓ Problemi comuni

---

## Installazione

| Problema | Causa | Soluzione |
|---|---|---|
| `npm install` risponde `Repository not found` o non trova la versione | Tag scritto male in `package.json` (la parte dopo `#`) | Usa un tag esistente: sono elencati nella scheda *Tags* del repository e in [Versioni e sviluppo](./Versions-and-Development). |
| `'wiki-pdf' non è riconosciuto` / `wiki-pdf: not found` | Generatore non installato | Esegui `npm install` in `tools/pdf`. |
| `npm ci` fallisce | `package-lock.json` non allineato a `package.json` | Esegui `npm install` in locale e pubblica il `package-lock.json` aggiornato. |

---

## Configurazione

| Messaggio | Soluzione |
|---|---|
| `Configurazione non trovata: …` | Lancia il comando da `tools/pdf`, oppure indica il file con `--config`. |
| `JSON non valido (…)` | Controlla virgole e virgolette nel file (l'editor con `$schema` le evidenzia). |
| `chiave sconosciuta "…"` | Nome sbagliato, oppure chiave di una versione più recente: correggi il nome o aggiorna il tag. Vedi [Configurazione](./Configuration). |
| `"wikiUrl" è obbligatorio …` | Aggiungi `wikiUrl` con l'indirizzo della wiki. |
| `Cartella della wiki non trovata` | `wikiRoot` è relativo al file di configurazione: in `tools/pdf` vale `"../.."`. |
| `Logo non trovato` | Il percorso del logo è relativo alla **cartella della wiki**, non a `tools/pdf`. |

---

## Generazione

| Problema | Causa | Soluzione |
|---|---|---|
| `Chrome/Edge non trovato` | Browser non installato o in un percorso non standard | Installa Chrome o Edge, oppure imposta `CHROME_PATH`. |
| `⚠ guida rapida su più di un foglio` | Pagina `compact` troppo lunga | Accorcia il testo o riduci le immagini. Vedi [Marcatori](./Page-Markers). |
| `⚠ N schema/i mermaid non disegnato/i` | Errore di sintassi nello schema | Prova lo schema su [mermaid.live](https://mermaid.live) e correggilo. |
| `⚠ immagine non caricata: …` | File inesistente o percorso errato | Controlla nome e percorso in `images/`. |
| `⚠ nessun token GitHub` / `⚠ download fallito (404)` | Immagini incollate dall'editor web senza accesso | `gh auth login` o `GITHUB_TOKEN`; meglio salvare le immagini in `images/`. |
| Lo schema landscape finisce in seconda pagina | Schema troppo alto | Riduci [`landscapeDiagramMaxHeight`](./Configuration#landscapediagrammaxheight). |
| Tutti i PDF risultano modificati dopo `build` | Chrome non crea file identici byte per byte | Normale. Per rigenerare solo il necessario usa `npm run check`. |
| Emoji come quadratini (Linux) | Manca il font delle emoji | Installa `fonts-noto-color-emoji`. |

---

## Pubblicazione

| Problema | Soluzione |
|---|---|
| Su GitHub il link al PDF dà errore | Verifica di aver fatto commit e push anche della cartella `pdf/`. |
| Il PDF online è vecchio | Hai modificato la pagina senza rigenerare: `npm run check`, poi `npm run build -- <Pagina>`. |
| Git dice che i PDF non sono cambiati ma lo sono | Su Windows Git può confrontare i PDF come testo: usa `git diff --no-textconv`. |

Vedi anche: [Primi passi](./Getting-Started) · [Comandi](./Commands)
