# ch. 7 vocabulary — Quizlet set export

This repo holds the text export of the Quizlet set [ch. 7 vocabulary](https://quizlet.com/1249210405/ch-7-vocabulary-flash-cards/), created by `sydquiggs17`. The set has 18 cards.

## Files

- `ch-7-vocabulary.txt` — Quizlet export format: term, tab, definition, one card per line.
- `ch-7-vocabulary.json` — the same 18 cards as JSON.

## Tools that extract Quizlet sets to text

1. **QuickCards** — browser extension for Chrome, Edge, Brave, Opera and Firefox, plus a web app at [quickcards.org](https://quickcards.org).
   - Open a Quizlet set page, and the extension fetches its cards with no login.
   - Exports to TXT, CSV, JSON, PDF and Anki.
   - Source: [github.com/ImGajeed76/quick-cards](https://github.com/ImGajeed76/quick-cards)
2. **Quizlet built-in Export** — works only on sets you created.
   - Open the set, select **More → Export**, pick separators (tab between term and definition, new line between cards), then **Copy text**.
   - Help page: [Exporting your sets](https://help.quizlet.com/hc/en-us/articles/360034345672-Exporting-your-sets)
3. **quizlet-export** — browser extension that exports to TXT, JSON, XML, Markdown, HTML, YAML and CSV.
   - Source: [github.com/ruskicoder/quizlet-export](https://github.com/ruskicoder/quizlet-export)

This export was taken from Quizlet's public data endpoint:

```
https://quizlet.com/webapi/3.4/studiable-item-documents?filters%5BstudiableContainerId%5D=1249210405&filters%5BstudiableContainerType%5D=1&perPage=1000&page=1
```

The text keeps the original spelling from the set, including `the prisonner`, `plusieur + noun` and `it´s better`.
