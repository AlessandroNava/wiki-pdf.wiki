# 📄 wiki-pdf

**wiki-pdf** genera i **PDF delle pagine di una wiki GitHub**: un PDF A4 per ogni pagina, con intestazione, piè di pagina, schemi Mermaid e immagini, e il link **📄 Scarica PDF** inserito in cima alla pagina.

Funziona con la wiki di **qualsiasi repository GitHub**: ogni wiki contiene soltanto un piccolo file di configurazione, `wiki.config.json`. È gratuito e open source, con [licenza MIT](./License).

> 🚀 **Non l'hai mai usato?**  
> Parti da [Primi passi](./Getting-Started): in 10 minuti aggiungi i PDF alla wiki del tuo repository.

---

## 📚 Pagine

| | Pagina | Contenuto |
|:---:|---|---|
| 🚀 | [Primi passi](./Getting-Started) | Aggiungere wiki-pdf alla wiki del tuo repository, passo per passo |
| ⚙️ | [Configurazione](./Configuration) | Tutte le chiavi di `wiki.config.json`: colori, logo, carattere, riquadri, schemi, data, segnalibri, con esempi |
| 🏷️ | [Marcatori nelle pagine](./Page-Markers) | PDF orizzontali per gli schemi, PDF da un foglio per le guide rapide, colore degli schemi pagina per pagina, riquadri colorati |
| ⌨️ | [Comandi](./Commands) | `build`, `check`, opzioni, variabili d'ambiente, codici di uscita, uso da codice |
| 🧩 | [Come viene creato il PDF](./Rendering) | Pagine considerate, link, titolo, Markdown, schemi, immagini, impaginazione |
| 🤖 | [GitHub Actions](./GitHub-Actions) | Rigenerare i PDF in automatico a ogni modifica della wiki |
| 📦 | [Versioni e sviluppo](./Versions-and-Development) | Tag, aggiornamento di una wiki, modifiche al generatore |
| ❓ | [Problemi comuni](./Troubleshooting) | Messaggi di errore e soluzioni |
| ⚖️ | [Licenza](./License) | Cosa puoi fare con wiki-pdf (licenza MIT) |

---

## ✨ Cosa trovi nei PDF

| | Elemento | Dettagli |
|:---:|---|---|
| 🏷️ | **Intestazione** con logo, nome della wiki e titolo della pagina | [`label`](./Configuration#label), [`logo`](./Configuration#logo) |
| 📅 | **Piè di pagina** con la data dell'ultima modifica della pagina e il numero di pagina | [`dateSource`](./Configuration#datesource) |
| 🔤 | **Carattere Inter** incluso, sillabazione italiana, niente righe isolate | [`font`](./Configuration#font) |
| 🎨 | **Colori del progetto** su titoli, riquadri e tabelle | [`accent` / `accentSoft`](./Configuration#accent-e-accentsoft) |
| 🟦 | **Riquadri colorati per tipo**: nota, suggerimento, importante, attenzione, cautela | [`callouts`](./Configuration#callouts), [come scriverli](./Page-Markers#riquadri-colorati) |
| 📊 | **Schemi Mermaid** nei colori della wiki o grigi, per tutta la wiki o pagina per pagina | [`diagramTheme`](./Configuration#diagramtheme), [marcatori](./Page-Markers#diagrams-accent-e-diagrams-neutral-colori-degli-schemi) |
| ↔️ | **Pagine orizzontali** per i flussi e **guide rapide da un foglio** | [Marcatori](./Page-Markers) |
| 🔖 | **Segnalibri** dei titoli nel lettore PDF e PDF accessibile | [`outline`](./Configuration#outline) |
| 🔗 | **Link** tra le pagine cliccabili, verso la wiki online | [Come viene creato il PDF](./Rendering#markdown-e-link) |

---

## 🔄 Come funziona, in breve

```mermaid
flowchart LR
    A["📝 Pagina .md<br/>della wiki"] --> B["⚙️ wiki.config.json<br/>della wiki"]
    B --> C["📦 wiki-pdf<br/>installato con npm"]
    C --> D["🌐 Chrome / Edge<br/>senza finestra"]
    D --> E["📄 pdf/Pagina.pdf<br/>+ link nella pagina"]
```

1. Nella wiki crei la cartella `tools/pdf` con `package.json` e `wiki.config.json`.
2. `npm install` scarica wiki-pdf da questo repository.
3. `npm run build` crea i PDF in `pdf/` e aggiunge il link in ogni pagina.
4. Fai commit e push di pagine e PDF.

---

## 🤝 Contribuire

Segnalazioni e proposte sono benvenute nelle [issue del repository](https://github.com/AlessandroNava/wiki-pdf/issues). Il codice sorgente è in [AlessandroNava/wiki-pdf](https://github.com/AlessandroNava/wiki-pdf).
