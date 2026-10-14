# 🏷️ Versioni e sviluppo

---

## Indice

- [Versioni disponibili](#versioni-disponibili)
- [Regole di versione](#regole-di-versione)
- [Aggiornare una wiki a una nuova versione](#aggiornare-una-wiki-a-una-nuova-versione)
- [Modificare il generatore](#modificare-il-generatore)
- [Struttura del repository](#struttura-del-repository)

---

## Versioni disponibili

| Versione | Data | Novità |
|---|---|---|
| `v1.2.0` | 14/10/2026 | Marcatori `<!-- pdf: diagrams-accent -->` e `<!-- pdf: diagrams-neutral -->` per scegliere il colore degli schemi pagina per pagina. Correzione: link al PDF inserito dopo il titolo anche con più marcatori prima del titolo. |
| `v1.1.0` | 14/10/2026 | Grafica dei PDF: carattere Inter incorporato (`font`), riquadri colorati per tipo anche con la sintassi `> [!NOTE]` (`callouts`), schemi Mermaid nei colori della wiki (`diagramTheme`), data dell'ultimo commit della pagina (`dateSource`), segnalibri e PDF accessibile (`outline`), sillabazione e controllo delle righe isolate. Stesso numero di pagine della v1.0.0 sulle wiki di prova. |
| `v1.0.0` | 14/10/2026 | Prima versione pubblica. Comando `wiki-pdf build\|check`, configurazione validata con schema JSON, chiavi `wikiRoot`, `outDir`, `locale`. |

Il dettaglio è in `CHANGELOG.md` del repository. Le versioni sono i **tag Git** del repository (`git tag` o scheda *Tags* su GitHub).

---

## Regole di versione

Si segue il [Semantic Versioning](https://semver.org/lang/it/):

| Tipo | Esempio | Quando |
|---|---|---|
| **patch** | `1.0.1` | Correzioni che non cambiano volutamente l'aspetto dei PDF |
| **minor** | `1.1.0` | Nuove chiavi di configurazione o nuovi marcatori, compatibili con le wiki esistenti |
| **major** | `2.0.0` | Cambi che richiedono di modificare `wiki.config.json` o le pagine |

Ogni wiki resta sulla versione scritta nel proprio `package.json` finché non decide di aggiornarsi: una nuova versione non cambia nulla nelle wiki esistenti.

---

## Aggiornare una wiki a una nuova versione

1. In `tools/pdf/package.json` cambia il tag:
   ```json
   "wiki-pdf": "github:AlessandroNava/wiki-pdf#v1.1.0"
   ```
2. Installa e rigenera:
   ```bash
   cd tools/pdf
   npm install
   npm run build
   ```
3. Controlla i PDF: numero di pagine simile a prima, guide rapide su un foglio, nessun ⚠ nuovo.
4. Pubblica `package.json`, `package-lock.json` e i PDF.

---

## Modificare il generatore

Il codice si modifica **solo in questo repository**, mai nelle wiki.

### Passo 1: clonare e installare

```bash
git clone https://github.com/AlessandroNava/wiki-pdf.git
cd wiki-pdf
npm install
```

### Passo 2: provare la modifica su una wiki senza pubblicarla

```bash
cd <wiki>/tools/pdf
npm install --no-save <percorso>/wiki-pdf   # usa la copia locale del generatore
npm run build
npm install                                 # torna alla versione scritta in package.json
```

> ℹ️ **Nota**  
> La copia locale deve avere le proprie dipendenze installate (`npm install` nel Passo 1).

### Passo 3: verificare su tutte le wiki

Genera i PDF di **tutte** le wiki che usano wiki-pdf (vedi [Home](./Home)) e confronta con la versione precedente: numero di pagine, guide rapide su un foglio, schemi, immagini, intestazione.

### Passo 4: pubblicare

> ❗ **Importante**  
> Il ramo `main` è protetto da una regola dell'organizzazione: **non si può fare push diretto**, le modifiche entrano solo con una **pull request**.

1. Aggiorna `CHANGELOG.md`, la versione in `package.json` e la tabella [Versioni disponibili](#versioni-disponibili) di questa pagina.
2. Se aggiungi o cambi una chiave di configurazione, aggiorna anche `wiki.config.schema.json`, `src/config.mjs` e la pagina [Configurazione](./Configuration).
3. Lavora su un branch e apri la pull request:
   ```bash
   git checkout -b feature/descrizione
   git commit -am "Descrizione della modifica"
   git push -u origin feature/descrizione
   gh pr create --base main
   ```
4. Dopo l'approvazione e il merge, crea il tag **sul commit di `main`**:
   ```bash
   git checkout main && git pull
   git tag -a v1.1.0 -m "wiki-pdf 1.1.0"
   git push origin v1.1.0
   ```
5. Aggiorna le wiki come descritto sopra.

> ℹ️ **Nota**  
> Le modifiche solo alla documentazione (README, esempi) seguono la stessa strada ma non richiedono un nuovo tag. Le pagine di questa wiki invece si modificano direttamente (dal sito o con push sul repository `wiki-pdf.wiki`).

---

## Struttura del repository

```text
wiki-pdf/
├── bin/wiki-pdf.mjs           comando da terminale: argomenti, messaggi, codici di uscita
├── src/config.mjs             lettura, default e controllo di wiki.config.json
├── src/build.mjs              generazione dei PDF
├── src/check.mjs              confronto pagine/PDF con Git
├── src/index.mjs              funzioni esportate per l'uso da codice
├── src/style.css              stile di stampa dei PDF
├── wiki.config.schema.json    schema JSON della configurazione
├── examples/tools/pdf/        package.json e wiki.config.json da copiare in una nuova wiki
├── CHANGELOG.md
└── README.md
```

| Dipendenza | Versione | Uso |
|---|---|---|
| `marked` | 12.0.2 | Markdown → HTML |
| `marked-gfm-heading-id` | 3.1.3 | Ancore dei titoli come su GitHub |
| `mermaid` | 10.9.1 | Disegno degli schemi |
| `puppeteer-core` | 22.15.0 | Controllo di Chrome/Edge per la stampa (senza scaricare un browser) |

Vedi anche: [Come viene creato il PDF](./Rendering) · [Configurazione](./Configuration)
