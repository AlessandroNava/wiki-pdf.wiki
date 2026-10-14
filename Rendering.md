# 🧩 Come viene creato il PDF

Specifica di cosa fa `wiki-pdf build` per ogni pagina. Serve a capire il risultato e a modificare il generatore senza sorprese.

---

## Indice

- [Le fasi](#le-fasi)
- [Pagine considerate](#pagine-considerate)
- [Link al PDF nella pagina](#link-al-pdf-nella-pagina)
- [Titolo del PDF](#titolo-del-pdf)
- [Markdown e link](#markdown-e-link)
- [Schemi Mermaid](#schemi-mermaid)
- [Immagini](#immagini)
- [Impaginazione](#impaginazione)
- [File temporanei](#file-temporanei)

---

## Le fasi

```mermaid
flowchart LR
    A["📝 Pagina .md"] --> B["🔗 Link al PDF<br/>inserito o aggiornato"]
    B --> C["🧩 HTML<br/>marked + stile"]
    C --> D["🖼️ Immagini e<br/>schemi Mermaid"]
    D --> E["🌐 Chrome / Edge<br/>puppeteer-core"]
    E --> F["📄 pdf/Pagina.pdf"]
```

1. Legge e controlla [`wiki.config.json`](./Configuration).
2. Elenca le pagine da generare.
3. Per ogni pagina: aggiorna il link al PDF, converte in HTML, carica immagini e schemi, stampa il PDF, conta le pagine e mostra gli avvisi.

---

## Pagine considerate

- Tutti i file `*.md` nella cartella della wiki (le sottocartelle non sono considerate).
- Esclusi i file che iniziano con `_` (`_Sidebar.md`, `_Footer.md`) e quelli elencati in [`exclude`](./Configuration#exclude).
- Con `build -- Pagina1 Pagina2` solo le pagine indicate.

---

## Link al PDF nella pagina

- Se la pagina contiene già un link al PDF (in una delle due forme di [`linkStyle`](./Configuration#linkstyle)), viene **aggiornato dov'è**.
- Altrimenti viene inserito **dopo il titolo `#` iniziale**, anche se il titolo è preceduto da uno o più marcatori come `<!-- pdf: landscape -->`, con una riga vuota prima e dopo. Se la pagina non inizia con un titolo, va in cima.
- Le terminazioni di riga della pagina (LF o CRLF) vengono mantenute.
- Il link viene **tolto** dal contenuto stampato: nel PDF non serve.
- Link e marcatori scritti dentro i blocchi di codice sono ignorati.

---

## Titolo del PDF

Usato nell'intestazione e nel piè di pagina, scelto in quest'ordine:

1. il primo titolo `# …` o `<h1>` della pagina, senza emoji né formattazione;
2. il testo del link alla pagina in `_Sidebar.md`;
3. il nome del file, con `-` al posto degli spazi.

---

## Markdown e link

- Conversione con **marked** in modalità GitHub Flavored Markdown: tabelle, liste di attività, testo barrato, link automatici.
- **Ancore come su GitHub** (`marked-gfm-heading-id`): i link `#ancora` funzionano anche nel PDF.
- L'**HTML nelle pagine** è mantenuto: `<p align="center">`, `<img width>`, `<sub>`, `<br />`…
- Shortcode: `:top:` diventa ⬆️.
- Link interni `./Pagina` e `./Pagina#ancora` → `<wikiUrl>/Pagina#ancora`. I link esterni restano invariati.

---

## Schemi Mermaid

- I blocchi ```` ```mermaid ```` vengono disegnati con **Mermaid 10.9.1**, incluso nel pacchetto (non serve internet), nei colori della wiki oppure con il tema grigio `neutral`: per tutta la wiki con [`diagramTheme`](./Configuration#diagramtheme), per una singola pagina con i [marcatori `diagrams-accent` / `diagrams-neutral`](./Page-Markers#diagrams-accent-e-diagrams-neutral-colori-degli-schemi).
- Il generatore **aspetta** la fine del disegno (fino a 30 secondi) prima di stampare.
- Gli schemi non disegnati, di solito per un errore di sintassi, producono un avviso.
- Nelle pagine `landscape` gli schemi sono larghi quanto il foglio, con altezza massima [`landscapeDiagramMaxHeight`](./Configuration#landscapediagrammaxheight).

---

## Immagini

| Tipo | Gestione |
|---|---|
| Percorso relativo (`images/…`) | Risolto rispetto alla cartella della wiki |
| Allegato dell'editor web (`https://github.com/user-attachments/assets/…`) | Scaricato con `GITHUB_TOKEN` o con `gh auth token` e incorporato nel PDF; senza token l'immagine manca e compare un avviso |
| Immagine che non si carica | Avviso `immagine non caricata: …` |

> 💡 **Suggerimento**  
> Salva le immagini nella wiki (cartella `images/`) invece di incollarle nell'editor web: i PDF si generano senza token e le immagini restano sotto controllo di versione.

---

## Impaginazione

| Elemento | Contenuto |
|---|---|
| **Formato** | A4 verticale (orizzontale con `landscape`), margini 22 / 16 / 20 / 16 mm, sfondi stampati |
| **Intestazione** | Logo, [`label`](./Configuration#label) e titolo della pagina, con linea nel colore [`accent`](./Configuration#accent-e-accentsoft) |
| **Piè di pagina** | `label · titolo · data` a sinistra, `Pagina N di M` a destra. La data è quella dell'ultimo commit della pagina (vedi [`dateSource`](./Configuration#datesource)) |
| **Testo** | Inter 10,5 pt incorporato nel PDF, oppure i caratteri di sistema (vedi [`font`](./Configuration#font)); più piccolo con `compact` |
| **Riquadri** | Colorati per tipo: nota, suggerimento, importante, attenzione, cautela (vedi [`callouts`](./Configuration#callouts)) |
| **Tipografia** | Sillabazione nella lingua di [`locale`](./Configuration#locale) (non nei titoli, nelle tabelle e nel codice); almeno 3 righe di un paragrafo in fondo e in cima alla pagina |
| **Interruzioni di pagina** | Evitate dentro righe di tabella, immagini, riquadri e schemi; un titolo non resta da solo in fondo alla pagina; l'intestazione delle tabelle si ripete nella pagina successiva |
| **Segnalibri** | Indice cliccabile dei titoli nel pannello laterale del lettore PDF e PDF accessibile (*tagged*), vedi [`outline`](./Configuration#outline) |
| **Stile** | `src/style.css` del pacchetto, con i colori della configurazione |

---

## File temporanei

Per ogni pagina viene creato `<outDir>/.<Pagina>.html`, cancellato alla fine anche in caso di errore. Va comunque escluso con `.gitignore` (`pdf/.*.html`).

Vedi anche: [Marcatori](./Page-Markers) · [Configurazione](./Configuration)
