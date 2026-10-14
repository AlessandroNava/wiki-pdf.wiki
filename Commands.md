# ⌨️ Comandi

Nella wiki i comandi si lanciano dalla cartella `tools/pdf` con `npm run`, che chiama il comando `wiki-pdf` installato dal pacchetto.

---

## Indice

- [Riepilogo](#riepilogo)
- [build: generare i PDF](#build-generare-i-pdf)
- [check: quali PDF rifare](#check-quali-pdf-rifare)
- [Opzioni e variabili d'ambiente](#opzioni-e-variabili-dambiente)
- [Codici di uscita](#codici-di-uscita)
- [Uso da codice (API)](#uso-da-codice-api)

---

## Riepilogo

| Con npm (da `tools/pdf`) | Comando diretto | Cosa fa |
|---|---|---|
| `npm install` | — | Installa wiki-pdf alla versione scritta in `package.json` |
| `npm run build` | `wiki-pdf build` | Genera i PDF di tutte le pagine |
| `npm run build -- A B` | `wiki-pdf build A B` | Genera solo le pagine `A.md` e `B.md` |
| `npm run check` | `wiki-pdf check` | Elenca i PDF da rigenerare |
| — | `wiki-pdf --help` | Mostra l'aiuto |

> ℹ️ **Nota**  
> Con `npm run` gli argomenti vanno dopo `--`: `npm run build -- Home Installation`.

---

## build: generare i PDF

```bash
npm run build                    # tutte le pagine
npm run build -- Home Usage      # solo alcune(nome del file senza .md)
```

Output:

```text
✔ pdf/Home.pdf (2 pag.)
✔ pdf/Quick-Guide.pdf (2 pag.)
  ⚠ guida rapida su più di un foglio
```

| Avviso | Significato |
|---|---|
| `⚠ guida rapida su più di un foglio` | Pagina `compact` più lunga di una pagina A4 |
| `⚠ N schema/i mermaid non disegnato/i` | Errore di sintassi in uno schema |
| `⚠ immagine non caricata: …` | Immagine inesistente o percorso errato |
| `⚠ nessun token GitHub: …` | Immagini `user-attachments` senza token per scaricarle |
| `⚠ download fallito (404): …` | Il token non vede l'immagine allegata |
| `⚠ pagina "X" non trovata o esclusa …` | Nome di pagina errato o presente in `exclude` |
| `⚠ marcatori diagrams-accent e diagrams-neutral insieme: …` | La pagina contiene entrambi i marcatori del colore degli schemi: vale `diagramTheme` della configurazione |

> ⚠️ **Attenzione**  
> `build` **modifica le pagine** (aggiunge o aggiorna il link al PDF) e **riscrive tutti i PDF generati**: Chrome non produce file identici byte per byte, quindi anche i PDF di pagine non cambiate risultano modificati. Per rigenerare solo il necessario usa prima `check`.

---

## check: quali PDF rifare

```bash
npm run check
```

Confronta con Git ogni pagina con il suo PDF:

| Messaggio | Condizione |
|---|---|
| `PDF mancante` | La pagina dovrebbe avere un PDF ma il file non esiste |
| `pagina modificata e non committata` | La pagina ha modifiche non committate e il PDF no |
| `pagina modificata dopo il PDF` | L'ultimo commit della pagina è più recente di quello del PDF |

e termina con il comando da lanciare:

```text
⚠ Usage: pagina modificata e non committata

Per rigenerarli:  npm run build -- Usage
```

> ℹ️ **Nota**  
> `check` guarda solo le **pagine**. Dopo aver cambiato un'immagine rigenera le pagine che la usano; dopo aver cambiato `wiki.config.json` o la versione di wiki-pdf rigenera tutto.

---

## Opzioni e variabili d'ambiente

| Opzione | Descrizione |
|---|---|
| `--config <file>`, `-c <file>` | File di configurazione da usare. Default: `wiki.config.json` nella cartella corrente. |
| `--help`, `-h` | Mostra l'aiuto. |

| Variabile | Descrizione |
|---|---|
| `CHROME_PATH` | Percorso di Chrome o Edge, se non è installato in un percorso standard. |
| `GITHUB_TOKEN` | Token per scaricare le immagini allegate `github.com/user-attachments`; se manca si usa `gh auth token`. |

Percorsi di Chrome/Edge cercati automaticamente:

| Sistema | Percorsi |
|---|---|
| Windows | `C:/Program Files/Google/Chrome/…`, `C:/Program Files (x86)/Google/Chrome/…`, `C:/Program Files (x86)/Microsoft/Edge/…`, `C:/Program Files/Microsoft/Edge/…` |
| Linux | `/usr/bin/google-chrome`, `/usr/bin/google-chrome-stable`, `/usr/bin/chromium`, `/usr/bin/chromium-browser` |
| macOS | `/Applications/Google Chrome.app/…` |

---

## Codici di uscita

| Codice | Significato |
|---|---|
| `0` | Completato. Gli avvisi ⚠ non cambiano il codice. |
| `1` | Errore (configurazione non valida, browser non trovato, stampa fallita) oppure, per `check`, ci sono PDF da rigenerare. |

---

## Uso da codice (API)

Il pacchetto si può usare anche da uno script Node:

```js
import { loadConfig, build, check } from 'wiki-pdf';

const ctx = loadConfig('tools/pdf/wiki.config.json');  // { config, wiki, out, file }
const results = await build(ctx, ['Home']);             // [{ name, pages, warnings }]
const outdated = check(ctx);                            // [{ name, reason }]
```

| Esportazione | Descrizione |
|---|---|
| `loadConfig(file)` | Legge e valida la configurazione; restituisce `{ config, wiki, out, file }` |
| `build(ctx, pagine?)` | Genera i PDF; restituisce per ogni pagina nome, numero di pagine e avvisi |
| `check(ctx)` | Restituisce le pagine con PDF da rigenerare e il motivo |
| `listPages(wiki, config)` | Elenca le pagine che avranno un PDF |
| `DEFAULTS` | Valori di default della configurazione |
| `LANDSCAPE_MARKER`, `COMPACT_MARKER`, `DIAGRAMS_ACCENT_MARKER`, `DIAGRAMS_NEUTRAL_MARKER` | Testo esatto dei [marcatori](./Page-Markers) |

Vedi anche: [Primi passi](./Getting-Started) · [Problemi comuni](./Troubleshooting)
