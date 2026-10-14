# 🤖 GitHub Actions: PDF aggiornati in automatico

Con un workflow GitHub Actions i PDF si rigenerano da soli ogni volta che una pagina della wiki viene modificata, anche dall'editor web.

> ⚠️ **Stato**  
> Il workflow descritto qui è un modello e non è ancora stato provato sui runner Linux di GitHub: verifica il primo avvio come descritto nel [Passo 2](#passo-2-primo-avvio).

---

## Indice

- [Come funziona](#come-funziona)
- [Passo 1: aggiungere il workflow](#passo-1-aggiungere-il-workflow)
- [Passo 2: primo avvio](#passo-2-primo-avvio)
- [Note](#note)

---

## Come funziona

Le Actions non girano nel repository della wiki, ma il repository principale riceve l'evento **`gollum`** quando una pagina della wiki viene creata o modificata.

```mermaid
flowchart LR
    A["✏️ Pagina della wiki<br/>modificata"] --> B["⚡ Evento gollum<br/>sul repository"]
    B --> C["📥 Checkout<br/>della wiki"]
    C --> E["📦 npm ci<br/>+ npm run build"]
    E --> F["⬆️ Commit e push<br/>dei PDF"]
```

Il push fatto dal workflow con il token automatico non fa ripartire il workflow: non si crea un ciclo.

---

## Passo 1: aggiungere il workflow

wiki-pdf è pubblico: il workflow lo installa con `npm ci` senza chiavi né secret aggiuntivi.

Nel repository principale crea `.github/workflows/wiki-pdf.yml` sul **branch predefinito**:

```yaml
name: Wiki PDF

on:
  gollum:
  workflow_dispatch:

permissions:
  contents: write

concurrency:
  group: wiki-pdf
  cancel-in-progress: false

jobs:
  build-pdf:
    runs-on: ubuntu-latest
    timeout-minutes: 10
    steps:
      - uses: actions/checkout@v4
        with:
          repository: ${{ github.repository }}.wiki
          path: wiki

      - uses: actions/setup-node@v4
        with:
          node-version: 20
          cache: npm
          cache-dependency-path: wiki/tools/pdf/package-lock.json

      - name: Install emoji font
        run: |
          sudo apt-get update -q
          sudo apt-get install -y -q fonts-noto-color-emoji

- name: Install wiki-pdf
        working-directory: wiki/tools/pdf
        run: npm ci

      - name: Build PDF
        working-directory: wiki/tools/pdf
        env:
          CHROME_PATH: /usr/bin/google-chrome
          GITHUB_TOKEN: ${{ secrets.GITHUB_TOKEN }}
        run: npm run build

      - name: Commit and push PDF
        working-directory: wiki
        run: |
          git config user.name "github-actions[bot]"
          git config user.email "41898282+github-actions[bot]@users.noreply.github.com"
          git add pdf *.md
          if git diff --cached --quiet --no-textconv; then
            echo "Nessun PDF modificato"
            exit 0
          fi
          git commit -m "Aggiorna PDF della wiki [automatico]"
          git push
```

| Punto | Perché |
|---|---|
| `gollum` | Parte a ogni modifica della wiki |
| `workflow_dispatch` | Permette l'avvio a mano dalla scheda *Actions* |
| `fonts-noto-color-emoji` | Senza questo font le emoji nei PDF diventano quadratini |
| `git add pdf *.md` | Il generatore può aggiungere il link al PDF nelle pagine nuove |
| `--no-textconv` | Confronta i PDF come file binari, anche dove Git è configurato per confrontarli come testo |
| `CHROME_PATH: /usr/bin/google-chrome` | Sui runner `ubuntu-latest` Google Chrome è già installato: non serve scaricarlo |

---

## Passo 2: primo avvio

1. *Actions › Wiki PDF › Run workflow*.
2. Tutti i passi devono essere verdi; nella cronologia della wiki compare il commit *Aggiorna PDF della wiki [automatico]*.
3. Modifica una pagina della wiki dal sito e verifica che parta una nuova esecuzione.

> ⚠️ **Da verificare**  
> È documentato che `gollum` parte per le modifiche dall'editor web; con `git push` dal clone locale verifica che parta, altrimenti avvia il workflow a mano o genera i PDF in locale.

---

## Note

- Ogni esecuzione rigenera tutti i PDF e quindi crea un commit anche se il contenuto non cambia (Chrome non produce file identici byte per byte).
- Prima di lavorare sul clone locale della wiki fai `git pull`: il workflow potrebbe aver aggiunto commit.

Vedi anche: [Comandi](./Commands) · [Problemi comuni](./Troubleshooting)
