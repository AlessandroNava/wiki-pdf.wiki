# 🏷️ Marcatori nelle pagine

I marcatori sono **commenti HTML** che si scrivono nella pagina della wiki: su GitHub non si vedono, ma cambiano l'impaginazione del PDF di quella pagina.

---

## Indice

- [Elenco dei marcatori](#elenco-dei-marcatori)
- [landscape: schemi in orizzontale](#landscape-schemi-in-orizzontale)
- [compact: guide rapide da un foglio](#compact-guide-rapide-da-un-foglio)
- [diagrams-accent e diagrams-neutral: colori degli schemi](#diagrams-accent-e-diagrams-neutral-colori-degli-schemi)
- [Riquadri colorati](#riquadri-colorati)
- [Regole di scrittura](#regole-di-scrittura)

---

## Elenco dei marcatori

| Marcatore | Effetto | Uso tipico |
|---|---|---|
| `<!-- pdf: landscape -->` | A4 **orizzontale**, schemi a tutta larghezza | Pagine con un flusso o uno schema Mermaid |
| `<!-- pdf: compact -->` | Testo e spaziature ridotti, separatori nascosti | Guide rapide da stampare su **un foglio** |
| `<!-- pdf: diagrams-accent -->` | Schemi Mermaid **nei colori della wiki** in questa pagina | Uno schema da mettere in evidenza in una wiki con schemi grigi |
| `<!-- pdf: diagrams-neutral -->` | Schemi Mermaid **grigi** in questa pagina | Schemi tecnici o di riferimento in una wiki con schemi colorati |

I marcatori si possono combinare (es. `landscape` con `diagrams-neutral`), uno per riga. `diagrams-accent` e `diagrams-neutral` sono da v1.2.0.

---

## landscape: schemi in orizzontale

````markdown
<!-- pdf: landscape -->
# Flusso: ciclo di vita dell'attrezzatura

```mermaid
flowchart LR
    A["Assegnazione"] --> B["Utilizzo"] --> C["Restituzione"]
```
````

Effetti nel PDF:

- pagina **A4 orizzontale**;
- gli schemi Mermaid occupano **tutta la larghezza** del foglio;
- l'altezza degli schemi è limitata da [`landscapeDiagramMaxHeight`](./Configuration#landscapediagrammaxheight) (default `95mm`), così titolo, introduzione e schema stanno nella prima pagina.

> 💡 **Suggerimento**  
> Se lo schema finisce da solo sulla seconda pagina, riduci `landscapeDiagramMaxHeight` (es. `75mm`) o accorcia il testo prima dello schema.

---

## compact: guide rapide da un foglio

```markdown
<!-- pdf: compact -->
# Guida rapida: primo accesso
```

Effetti nel PDF:

- caratteri più piccoli e spaziature ridotte;
- le linee di separazione `---` non vengono stampate;
- se il PDF supera **una pagina**, il comando avvisa con `⚠ guida rapida su più di un foglio`.

> 💡 **Suggerimento**  
> Per rientrare in un foglio: accorcia il testo, unisci righe di tabella con la stessa azione, riduci la larghezza (`width`) delle immagini.

---

## diagrams-accent e diagrams-neutral: colori degli schemi

Il colore degli schemi Mermaid si sceglie per **tutta la wiki** con [`diagramTheme`](./Configuration#diagramtheme) e si può cambiare **pagina per pagina** con questi due marcatori:

| Marcatore | Schemi della pagina |
|---|---|
| *(nessuno)* | Come `diagramTheme` della configurazione (default: colori della wiki) |
| `<!-- pdf: diagrams-accent -->` | Colori della wiki: riquadri in `accentSoft` con bordo `accent` |
| `<!-- pdf: diagrams-neutral -->` | Grigi, tema `neutral` di Mermaid |

Esempio: una wiki con gli schemi colorati, in cui una pagina di riferimento li vuole grigi.

````markdown
<!-- pdf: landscape -->
<!-- pdf: diagrams-neutral -->
# Flusso: architettura dei server

```mermaid
flowchart LR
    A["Client"] --> B["Server"] --> C["Database"]
```
````

Il marcatore vale per **tutti gli schemi** della pagina. Se una pagina contiene entrambi i marcatori, vale `diagramTheme` della configurazione e il comando avvisa con `⚠ marcatori diagrams-accent e diagrams-neutral insieme`.

> 💡 **Suggerimento**  
> Per scegliere: lascia `diagramTheme` sul valore usato dalla maggior parte delle pagine e metti il marcatore solo nelle eccezioni.

---

## Riquadri colorati

Non servono marcatori: i riquadri (le citazioni che iniziano con `>`) vengono **colorati per tipo** in base a come iniziano. Si può scrivere in due modi, e su GitHub restano normali citazioni.

**Con un'emoji iniziale** (consigliato: si legge bene anche nella wiki):

```markdown
> ⚠️ **Attenzione**  
> Prima di cancellare un deposito controlla che sia vuoto.
```

**Con la sintassi degli avvisi di GitHub** (su GitHub diventa un avviso con icona):

```markdown
> [!WARNING]
> Prima di cancellare un deposito controlla che sia vuoto.
```

Nel PDF `[!WARNING]` viene sostituito dall'etichetta nella lingua di [`locale`](./Configuration#locale) (es. **Attenzione**).

| Tipo | Emoji iniziale | Sintassi GitHub | Colore nel PDF |
|---|---|---|---|
| Nota | ℹ️ | `> [!NOTE]` | 🔵 blu |
| Suggerimento | 💡 | `> [!TIP]` | 🟢 verde |
| Importante | ❗ 📌 | `> [!IMPORTANT]` | 🟣 viola |
| Attenzione | ⚠️ 🚧 | `> [!WARNING]` | 🟡 giallo |
| Cautela | ⛔ 🛑 🚫 | `> [!CAUTION]` | 🔴 rosso |

I riquadri che iniziano in un altro modo (es. `> ⚡ **Guide rapide**`) restano nei colori della wiki ([`accent` / `accentSoft`](./Configuration#accent-e-accentsoft)). Per avere tutti i riquadri nei colori della wiki: [`"callouts": false`](./Configuration#callouts).

---

## Regole di scrittura

- Ogni marcatore va su una **riga a sé**, scritto esattamente come sopra (spazi compresi); di solito nelle **prime righe**, prima del titolo `#`. Più marcatori vanno su righe consecutive.
- Il generatore inserisce il link al PDF **dopo il titolo** anche se il titolo è preceduto da uno o più marcatori.
- I marcatori scritti **dentro un blocco di codice** (come gli esempi di questa pagina) sono ignorati: la documentazione può mostrarli senza attivarli.

Vedi anche: [Come viene creato il PDF](./Rendering) · [Configurazione](./Configuration)
