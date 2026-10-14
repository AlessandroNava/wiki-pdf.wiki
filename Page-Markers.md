# 🏷️ Marcatori nelle pagine

I marcatori sono **commenti HTML** che si scrivono nella pagina della wiki: su GitHub non si vedono, ma cambiano l'impaginazione del PDF di quella pagina.

---

## Indice

- [Elenco dei marcatori](#elenco-dei-marcatori)
- [landscape: schemi in orizzontale](#landscape-schemi-in-orizzontale)
- [compact: guide rapide da un foglio](#compact-guide-rapide-da-un-foglio)
- [Regole di scrittura](#regole-di-scrittura)

---

## Elenco dei marcatori

| Marcatore | Effetto | Uso tipico |
|---|---|---|
| `<!-- pdf: landscape -->` | A4 **orizzontale**, schemi a tutta larghezza | Pagine con un flusso o uno schema Mermaid |
| `<!-- pdf: compact -->` | Testo e spaziature ridotti, separatori nascosti | Guide rapide da stampare su **un foglio** |

I due marcatori si possono usare insieme.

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

## Regole di scrittura

- Il marcatore va su una **riga a sé**, scritto esattamente come sopra (spazi compresi); di solito nella **prima riga**, prima del titolo `#`.
- Il generatore inserisce il link al PDF **dopo il titolo** anche se il titolo è preceduto da un marcatore.
- I marcatori scritti **dentro un blocco di codice** (come gli esempi di questa pagina) sono ignorati: la documentazione può mostrarli senza attivarli.

Vedi anche: [Come viene creato il PDF](./Rendering) · [Configurazione](./Configuration)
