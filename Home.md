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
| ⚙️ | [Configurazione](./Configuration) | Tutte le chiavi di `wiki.config.json`, con valori ammessi ed esempi |
| 🏷️ | [Marcatori nelle pagine](./Page-Markers) | PDF orizzontali per gli schemi, PDF da un foglio per le guide rapide |
| ⌨️ | [Comandi](./Commands) | `build`, `check`, opzioni, variabili d'ambiente, codici di uscita, uso da codice |
| 🧩 | [Come viene creato il PDF](./Rendering) | Pagine considerate, link, titolo, Markdown, schemi, immagini, impaginazione |
| 🤖 | [GitHub Actions](./GitHub-Actions) | Rigenerare i PDF in automatico a ogni modifica della wiki |
| 📦 | [Versioni e sviluppo](./Versions-and-Development) | Tag, aggiornamento di una wiki, modifiche al generatore |
| ❓ | [Problemi comuni](./Troubleshooting) | Messaggi di errore e soluzioni |
| ⚖️ | [Licenza](./License) | Cosa puoi fare con wiki-pdf (licenza MIT) |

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
