# 🚀 Primi passi: i PDF nella wiki del tuo repository

Questa guida è per chi **non ha mai usato wiki-pdf**. Alla fine la wiki del tuo repository avrà un PDF per ogni pagina e il link **📄 Scarica PDF** in cima alle pagine.

> ⏱️ **Tempo**: circa 10 minuti la prima volta.

---

## Indice

- [Cosa ti serve](#cosa-ti-serve)
- [Passo 1: clona la wiki](#passo-1-clona-la-wiki)
- [Passo 2: crea la cartella tools/pdf](#passo-2-crea-la-cartella-toolspdf)
- [Passo 3: scrivi wiki.config.json](#passo-3-scrivi-wikiconfigjson)
- [Passo 4: escludi i file temporanei](#passo-4-escludi-i-file-temporanei)
- [Passo 5: installa e genera i PDF](#passo-5-installa-e-genera-i-pdf)
- [Passo 6: controlla il risultato](#passo-6-controlla-il-risultato)
- [Passo 7: pubblica](#passo-7-pubblica)
- [Uso quotidiano](#uso-quotidiano)
- [Personalizzare](#personalizzare)

---

## Cosa ti serve

| | Requisito | Come verificarlo |
|:---:|---|---|
| 🟩 | **Node.js 18 o superiore** | `node --version` |
| 🌐 | **Google Chrome** o **Microsoft Edge** | Deve essere installato; lo strumento lo trova da solo |
| 🌿 | **Git** | `git --version` |
| 📖 | **Wiki del repository** già creata (almeno una pagina) | Scheda *Wiki* del repository su GitHub |
| 🔐 | **GitHub CLI** (`gh`) autenticata — *facoltativa* | Serve solo se le pagine contengono immagini incollate dall'editor web di GitHub (`user-attachments`): `gh auth status` |

> ℹ️ **Nota**  
> Internet serve solo per `npm install`: dopo, il generatore e le sue librerie (schemi Mermaid compresi) sono installati in locale e i PDF si creano anche offline.

> 💡 **Suggerimento**  
> wiki-pdf è **pubblico**: per installarlo non servono chiavi SSH, token o permessi.

---

## Passo 1: clona la wiki

La wiki di un repository GitHub è un repository Git a sé, con indirizzo `<repository>.wiki.git`:

```bash
git clone https://github.com/<utente>/<repository>.wiki.git
cd <repository>.wiki
```

---

## Passo 2: crea la cartella tools/pdf

Crea la cartella `tools/pdf` e, al suo interno, il file **`package.json`**. Puoi anche copiare i due file pronti dalla cartella [`examples/tools/pdf`](https://github.com/AlessandroNava/wiki-pdf/tree/main/examples/tools/pdf) del repository e modificarli.

```json
{
  "name": "<repository>-wiki-pdf",
  "private": true,
  "type": "module",
  "scripts": {
    "build": "wiki-pdf build",
    "check": "wiki-pdf check"
  },
  "dependencies": {
    "wiki-pdf": "github:AlessandroNava/wiki-pdf#v1.2.0"
  }
}
```

| Parte | Significato |
|---|---|
| `"build"` / `"check"` | Abilitano i comandi `npm run build` e `npm run check`. |
| `github:AlessandroNava/wiki-pdf` | Dove npm scarica il generatore (questo repository, pubblico). |
| `#v1.2.0` | **Versione** del generatore. Usa l'ultima in [Versioni e sviluppo](./Versions-and-Development). |

---

## Passo 3: scrivi wiki.config.json

Sempre in `tools/pdf`, crea **`wiki.config.json`**. La configurazione minima è:

```json
{
  "$schema": "./node_modules/wiki-pdf/wiki.config.schema.json",
  "wikiUrl": "https://github.com/<utente>/<repository>/wiki",
  "wikiRoot": "../..",
  "label": "Wiki <Nome progetto>"
}
```

| Chiave | Cosa scrivere |
|---|---|
| `$schema` | Lascia com'è: fa suggerire e controllare le chiavi dall'editor (VS Code). |
| `wikiUrl` | L'indirizzo della wiki pubblicata. Serve a trasformare i link tra pagine in link cliccabili nel PDF. |
| `wikiRoot` | Dov'è la wiki rispetto a `tools/pdf`: con questa struttura è sempre `"../.."`. |
| `label` | Il testo che compare in alto e in fondo a ogni pagina del PDF. |

Più avanti potrai aggiungere logo, colori, pagine escluse e altro: vedi [Personalizzare](#personalizzare).

La struttura finale è:

```text
<repository>.wiki/
├── Home.md
├── Altra-Pagina.md
├── images/                  (se ci sono immagini)
└── tools/
    └── pdf/
        ├── package.json
        └── wiki.config.json
```

---

## Passo 4: escludi i file temporanei

Nella cartella principale della wiki crea (o completa) il file **`.gitignore`**:

```gitignore
node_modules/
pdf/.*.html
```

---

## Passo 5: installa e genera i PDF

```bash
cd tools/pdf
npm install          # solo la prima volta: scarica wiki-pdf e le sue librerie
npm run build        # crea i PDF
```

Per ogni pagina compare una riga come questa:

```text
✔ pdf/Home.pdf (2 pag.)
✔ pdf/Altra-Pagina.pdf (3 pag.)
```

> ℹ️ **Nota**  
> `npm run build` **modifica le pagine**: aggiunge sotto il titolo di ognuna il link `[📄 Scarica PDF](pdf/Pagina.pdf)`. È voluto, non serve scriverlo a mano.

---

## Passo 6: controlla il risultato

1. Apri qualche PDF in `pdf/`: intestazione, immagini e tabelle devono essere a posto.
2. Se compaiono righe con **⚠**, leggi il messaggio: le cause più comuni sono in [Problemi comuni](./Troubleshooting).
3. Se ci sono pagine che non devono avere un PDF (indici, pagine vuote), aggiungile a `exclude` in `wiki.config.json` e rilancia `npm run build`.

---

## Passo 7: pubblica

Dalla cartella principale della wiki:

```bash
git add .gitignore tools/pdf/package.json tools/pdf/package-lock.json tools/pdf/wiki.config.json pdf *.md
git commit -m "Aggiunge i PDF delle pagine con wiki-pdf"
git push
```

Su GitHub ogni pagina mostra ora il link **📄 Scarica PDF**.

> 💡 **Suggerimento**  
> Aggiungi la tua wiki alla tabella *Wiki che lo usano* nella [Home](./Home).

---

## Uso quotidiano

Ogni volta che modifichi le pagine:

```bash
git pull                       # parti dall'ultima versione (anche modifiche fatte dal web)
cd tools/pdf
npm run check                  # dice quali PDF sono da rifare e con quale comando
npm run build -- Pagina1 Pagina2
cd ../..
git add -A && git commit -m "…" && git push
```

> ⚠️ **Attenzione**  
> I PDF **non si aggiornano da soli**: se modifichi una pagina e non lanci `npm run build`, il PDF resta quello vecchio. Per l'aggiornamento automatico vedi [GitHub Actions](./GitHub-Actions).

---

## Personalizzare

| Vuoi… | Cosa fare | Dettagli |
|---|---|---|
| Il **logo** nell'intestazione | `"logo": "images/Logo/logo.png"` (percorso dentro la wiki) | [Configurazione](./Configuration#logo) |
| I **colori** del progetto | `"accent": "#0969da"`, `"accentSoft": "#eef5ff"` | [Configurazione](./Configuration#accent-e-accentsoft) |
| Il link al PDF **a destra** | `"linkStyle": "html-right"` | [Configurazione](./Configuration#linkstyle) |
| Niente PDF per alcune pagine | `"exclude": ["Indice", "Bozze"]` | [Configurazione](./Configuration#exclude) |
| Uno **schema** in A4 orizzontale | `<!-- pdf: landscape -->` in prima riga della pagina | [Marcatori](./Page-Markers) |
| Una **guida rapida** da un foglio | `<!-- pdf: compact -->` in prima riga della pagina | [Marcatori](./Page-Markers) |
| Gli **schemi grigi** in tutta la wiki | `"diagramTheme": "neutral"` | [Configurazione](./Configuration#diagramtheme) |
| Schemi grigi (o colorati) **in una sola pagina** | `<!-- pdf: diagrams-neutral -->` (o `diagrams-accent`) prima del titolo | [Marcatori](./Page-Markers#diagrams-accent-e-diagrams-neutral-colori-degli-schemi) |
| Un **riquadro colorato** (nota, attenzione…) | Inizia la citazione con un'emoji (`> ⚠️ **Attenzione**`) o con `> [!WARNING]` | [Marcatori › Riquadri colorati](./Page-Markers#riquadri-colorati) |
| Tutti i riquadri nel colore della wiki | `"callouts": false` | [Configurazione](./Configuration#callouts) |
| Il **carattere di sistema** invece di Inter | `"font": "system"` | [Configurazione](./Configuration#font) |
| Nel piè di pagina la **data di generazione** | `"dateSource": "build"` | [Configurazione](./Configuration#datesource) |
| PDF più leggeri, **senza segnalibri** | `"outline": false` | [Configurazione](./Configuration#outline) |
| PDF aggiornati in automatico | Workflow GitHub Actions | [GitHub Actions](./GitHub-Actions) |

Esempi di configurazione completa: [Configurazione › Esempi](./Configuration#esempi).
