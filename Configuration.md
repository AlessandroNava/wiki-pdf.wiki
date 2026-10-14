# ⚙️ Configurazione: wiki.config.json

Tutto ciò che distingue una wiki dall'altra sta in `tools/pdf/wiki.config.json`. Il file viene **controllato all'avvio**: una chiave scritta male o un valore non valido fermano il comando con un messaggio che indica il problema.

> 💡 **Suggerimento**  
> Con la riga `"$schema": "./node_modules/wiki-pdf/wiki.config.schema.json"` l'editor (es. VS Code) suggerisce le chiavi, mostra la descrizione e segnala gli errori mentre scrivi.

---

## Indice

- [Riepilogo delle chiavi](#riepilogo-delle-chiavi)
- [Dettaglio delle chiavi](#dettaglio-delle-chiavi)
- [Esempi](#esempi)
- [Controlli sulla configurazione](#controlli-sulla-configurazione)

---

## Riepilogo delle chiavi

| Chiave | Tipo | Default | Obbligatoria |
|---|---|---|:---:|
| [`wikiUrl`](#wikiurl) | URL | — | ✅ |
| [`wikiRoot`](#wikiroot) | percorso | `"."` | |
| [`label`](#label) | testo | `"Wiki"` | |
| [`accent` / `accentSoft`](#accent-e-accentsoft) | colore `#rrggbb` | `"#e8471c"` / `"#fff4ef"` | |
| [`logo`](#logo) | percorso o `null` | `null` | |
| [`linkStyle`](#linkstyle) | `"markdown"` o `"html-right"` | `"markdown"` | |
| [`landscapeDiagramMaxHeight`](#landscapediagrammaxheight) | misura CSS | `"95mm"` | |
| [`exclude`](#exclude) | elenco di nomi | `[]` | |
| [`outDir`](#outdir) | percorso | `"pdf"` | |
| [`locale`](#locale) | codice lingua | `"it-IT"` | |
| [`font`](#font) | `"bundled"` o `"system"` | `"bundled"` | |
| [`callouts`](#callouts) | `true` / `false` | `true` | |
| [`diagramTheme`](#diagramtheme) | `"accent"` o `"neutral"` | `"accent"` | |
| [`dateSource`](#datesource) | `"git"` o `"build"` | `"git"` | |
| [`outline`](#outline) | `true` / `false` | `true` | |
| `$schema` | percorso | — | |

Le chiavi da `font` a `outline` sono disponibili da **v1.1.0**.

---

## Dettaglio delle chiavi

### wikiUrl

Indirizzo della wiki pubblicata, es. `"https://github.com/<utente>/<repository>/wiki"`. L'eventuale `/` finale viene tolto.

Nei PDF i link interni della wiki diventano link assoluti:

| Nella pagina | Nel PDF |
|---|---|
| `[Installazione](./Installation)` | `https://github.com/<utente>/<repository>/wiki/Installation` |
| `[Passo 1](./Installation#passo-1)` | `https://github.com/<utente>/<repository>/wiki/Installation#passo-1` |

### wikiRoot

Cartella che contiene le pagine `.md`, **relativa al file di configurazione** (accetta anche un percorso assoluto). Con la struttura consigliata (`<wiki>/tools/pdf/wiki.config.json`) vale `"../.."`.

### label

Testo mostrato **nell'intestazione** (sopra il titolo della pagina) e **nel piè di pagina** di ogni PDF, es. `"La mia app · Manuale d'uso"`.

### accent e accentSoft

Colori del progetto in formato esadecimale (`#rrggbb` o `#rgb`):

| Chiave | Dove si vede |
|---|---|
| `accent` | Linea sotto l'intestazione, titoli, bordo dei riquadri |
| `accentSoft` | Sfondo dei riquadri e delle intestazioni di tabella |

### logo

Immagine mostrata a sinistra nell'intestazione, con percorso **relativo alla cartella della wiki** (es. `"images/Logo/logo.png"`). Formati: png, jpg, svg. Viene incorporata nel PDF. Con `null` o senza chiave non c'è logo.

### linkStyle

Forma del link al PDF che il generatore inserisce sotto il titolo di ogni pagina:

| Valore | Testo inserito | Aspetto su GitHub |
|---|---|---|
| `"markdown"` | `[📄 Scarica PDF](pdf/Pagina.pdf)` | Link su una riga, a sinistra |
| `"html-right"` | `<p align="right"><a href="pdf/Pagina.pdf">📄 Scarica in PDF</a></p>` | Link allineato a destra |

Le due forme vengono riconosciute entrambe: cambiando `linkStyle`, alla generazione successiva i link esistenti vengono convertiti.

### landscapeDiagramMaxHeight

Altezza massima degli schemi Mermaid nelle pagine con `<!-- pdf: landscape -->` (es. `"75mm"`). Unità ammesse: `mm`, `cm`, `in`, `px`, `pt`. Un valore più basso lascia spazio per testo e schema nella prima pagina. Vedi [Marcatori](./Page-Markers).

### exclude

Pagine per cui **non** generare il PDF, indicate con il nome del file senza `.md`, es. `["Home", "Flows", "Bozze"]`. Utile per indici, pagine vuote o di manutenzione. Le pagine che iniziano con `_` (`_Sidebar`, `_Footer`) sono sempre escluse.

### outDir

Cartella dei PDF, relativa alla wiki. Determina anche il percorso scritto nel link (`<outDir>/<Pagina>.pdf`). Di solito si lascia `"pdf"`.

### locale

Lingua usata per la data nel piè di pagina, per l'attributo `lang` della pagina (da cui dipende la **sillabazione**) e per le etichette dei riquadri, es. `"it-IT"` o `"en-GB"`. Le etichette sono in italiano per `it`, in inglese per tutte le altre lingue.

### font

| Valore | Effetto |
|---|---|
| `"bundled"` | Usa il carattere **Inter** (licenza OFL), incluso nel pacchetto e incorporato nel PDF: lo stesso aspetto su Windows, Linux (anche GitHub Actions) e macOS, senza installare nulla. |
| `"system"` | Usa i caratteri installati: Segoe UI su Windows, il carattere di sistema altrove. Il numero di pagine può cambiare da un sistema all'altro. |

Le emoji e i pochi simboli che Inter non contiene (es. `→`) usano comunque i caratteri di sistema.

### callouts

Con `true` i riquadri (le citazioni `>`) sono **colorati per tipo**, con i colori degli avvisi di GitHub. Il tipo si riconosce dall'emoji iniziale o dalla sintassi degli avvisi di GitHub:

| Tipo | Emoji iniziale | Sintassi GitHub | Colore |
|---|---|---|---|
| Nota | ℹ️ | `> [!NOTE]` | 🔵 blu |
| Suggerimento | 💡 | `> [!TIP]` | 🟢 verde |
| Importante | ❗ 📌 | `> [!IMPORTANT]` | 🟣 viola |
| Attenzione | ⚠️ 🚧 | `> [!WARNING]` | 🟡 giallo |
| Cautela | ⛔ 🛑 🚫 | `> [!CAUTION]` | 🔴 rosso |

Con la sintassi GitHub, nel PDF `[!NOTE]` viene sostituito dall'etichetta nella lingua di `locale` (es. **Nota**). I riquadri senza un tipo riconosciuto restano nei colori `accent` / `accentSoft`. Con `false` tutti i riquadri usano i colori della wiki.

### diagramTheme

| Valore | Effetto |
|---|---|
| `"accent"` | Gli schemi Mermaid usano i colori della wiki: riquadri in `accentSoft` con bordo `accent`, testo e frecce grigio scuro, stesso carattere del testo. |
| `"neutral"` | Tema grigio standard di Mermaid (aspetto della v1.0.0). |

È la scelta per **tutta la wiki**. Una singola pagina può fare eccezione con i marcatori `<!-- pdf: diagrams-accent -->` o `<!-- pdf: diagrams-neutral -->` (da v1.2.0): vedi [Marcatori nelle pagine](./Page-Markers#diagrams-accent-e-diagrams-neutral-colori-degli-schemi).

### dateSource

Data mostrata nel piè di pagina:

| Valore | Data |
|---|---|
| `"git"` | **Ultimo commit** della pagina: dice quanto è aggiornato il contenuto. Se la pagina ha modifiche non ancora committate (o la wiki non è un repository Git) si usa la data di oggi. |
| `"build"` | Data di generazione del PDF (comportamento della v1.0.0). |

### outline

Con `true` il PDF contiene i **segnalibri** dei titoli `##`, `###`, … (l'indice cliccabile nel pannello laterale del lettore PDF) e la **struttura per l'accessibilità** (PDF *tagged*), utile ai lettori di schermo. Con `false` i PDF sono un po' più leggeri.

---

## Esempi

### Minimo

```json
{
  "$schema": "./node_modules/wiki-pdf/wiki.config.schema.json",
  "wikiUrl": "https://github.com/<utente>/<repository>/wiki",
  "wikiRoot": "../.."
}
```

### Manuale utente (intestazione blu, link a destra)

```json
{
  "$schema": "./node_modules/wiki-pdf/wiki.config.schema.json",
  "wikiUrl": "https://github.com/<utente>/<app>/wiki",
  "wikiRoot": "../..",
  "label": "La mia app · Manuale d'uso",
  "accent": "#0969da",
  "accentSoft": "#eef5ff",
  "logo": "images/Logo/logo.png",
  "linkStyle": "html-right",
  "landscapeDiagramMaxHeight": "75mm",
  "exclude": ["Manuals", "PDF-Generation"]
}
```

### Documentazione tecnica (colori predefiniti, indici senza PDF)

```json
{
  "$schema": "./node_modules/wiki-pdf/wiki.config.schema.json",
  "wikiUrl": "https://github.com/<utente>/<progetto>/wiki",
  "wikiRoot": "../..",
  "label": "Documentazione del progetto",
  "logo": "images/Logo/logo.png",
  "linkStyle": "markdown",
  "exclude": ["Home", "Flows"]
}
```

---

## Controlli sulla configurazione

All'avvio vengono verificati, e segnalati tutti insieme:

| Controllo | Esempio di messaggio |
|---|---|
| File presente e JSON valido | `Configurazione non trovata: …` · `JSON non valido (…)` |
| Nessuna chiave sconosciuta | `chiave sconosciuta "colore"` |
| `wikiUrl` presente e con `http(s)://` | `"wikiUrl" è obbligatorio e deve essere un URL …` |
| `linkStyle` tra i valori ammessi | `"linkStyle" deve essere uno tra: markdown, html-right` |
| Colori esadecimali | `"accent" deve essere un colore esadecimale (es. #0969da)` |
| Misura CSS valida | `"landscapeDiagramMaxHeight" deve essere una misura CSS (es. 75mm)` |
| `exclude` elenco di testi | `"exclude" deve essere un elenco di nomi di pagina` |
| `font`, `diagramTheme`, `dateSource` tra i valori ammessi | `"font" deve essere uno tra: bundled, system` |
| `callouts`, `outline` vero o falso | `"outline" deve essere true o false` |
| Cartella della wiki esistente | `Cartella della wiki non trovata: … (wikiRoot = "…")` |
| Logo esistente | `Logo non trovato: …` |

Vedi anche: [Primi passi](./Getting-Started) · [Problemi comuni](./Troubleshooting)
