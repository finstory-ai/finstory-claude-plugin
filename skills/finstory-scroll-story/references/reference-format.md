# The reference format

A scroll story is saved as blocks: the `hero`, each chapter, the `appendix`. Each block lists where its numbers come
from (`sources`), names the numbers it uses (`figures`), and then uses them in its text and charts. finstory reads
every source as the saving user, fills every figure in, and keeps a receipt for each one. `meta`, `lens` and `notes`
hold words only.

Contents: 1 Sources · 2 Figures · 3 Text placeholders · 4 Chart values and series · 5 Tables · 6 Bridges ·
7 What is refused · 8 Saving and changing · 9 Answers and basis · 10 Evidence · 11 The draft

## 1 · Sources

```jsonc
"sources": {
  "pl":     {"report": "<report_id>", "pov": {"year": "2026", "period": "Sep"}},          // a whole report
  "kpis":   {"report": "<report_id>", "component": "<component_id>"},                     // one component of it
  "stores": {"slice": {"template": "cross_tab", "params": {…}, "pov": {…}}}                // a slice of any data
}
```
- A report source reads the report as `report_preview_values(report_id, dataset: true, pov)` shows it: one table per
  component, columns by position, rows by label. `pov` goes over the report's own slice, as in that tool; a report
  source that names neither a year nor a period reads the story's period.
- A slice source is `cells.slice` from `analysis_query(…, raw_cells: true)` (template, params, pov; add `model` when
  the workspace has several). Pass it back as it came, so the question is asked again exactly.
- Names (`pl`, `stores`) are yours; they only need to be unique within the block, and differ by more than
  capitals (`pl` and `pL` in one chapter fail before the call reaches finstory).
- Readers see each source once under the chapter's chart, as "Source: <report name> · <period>" (a slice reads
  "Analysis of <accounts>"). A `source` you write on the panel or a chart replaces it. finstory keeps the full
  detail (report id and version, slice, read time) with the story.

## 2 · Figures

```jsonc
"figures": {
  "rev":    {"$ref": "pl", "row": "Revenue", "col": "Actual"},
  "revBud": {"$ref": "pl", "row": "Revenue", "col": 1},
  "revYtd": {"$ref": "pl", "row": "Revenue", "col": 4, "table": "<component_id>"},
  "revVar": {"$calc": "diff",  "of": ["rev", "revBud"]},
  "revPct": {"$calc": "pct",   "of": ["rev", "revBud"]},
  "share":  {"$calc": "share", "of": [{"$ref": "stores", "row": "Example Store A", "col": 0}, "storeTotal"]},
  "storeTotal": {"$calc": "sum", "of": [{"$ref": "stores", "row": 0, "col": 0}, {"$ref": "stores", "row": 1, "col": 0}]}
}
```
- `$ref`: a cell of a source. `row` and `col` by label (exact, then ignoring case) or by position from 0. A label that
  appears twice is refused: give its position. `table` picks a component (its id or position); without it, the first
  table that has the row.
- `$calc`, the only five calculations:
  - `diff` a − b
  - `pct` (a − b) / |b|; empty when b is 0
  - `share` a / b
  - `ratio` a / b
  - `sum` of one or more
- An input is a figure name, a `$ref` or another `$calc`. Anything richer belongs in a report formula column.
- Each figure's receipt records its source, row, column and value, or its calculation with the receipts of its inputs.

## 3 · Text placeholders

Any text field can hold `{{name|format}}`:

| format | reads | use |
|---|---|---|
| `money` (the default) | $4.2M, $210K, $950 | money in text and KPI tiles |
| `k` / `m` | 4,200 / 4.2 | table cells in $000 or $M; below $100K write `k.1` (12.7) or `num` ($12,656), as `k` rounds $12,656 to 13 |
| `num` | 1,250 | counts |
| `pct` | 39.4% | a ratio, a % change, a share |
| `pts` | 1.4 pts | a change in a ratio |
| `bps` | 140 bps | a change in a ratio, in basis points |
| `x` | 2.5x | a multiple |
| `updown`, `higherlower`, `overunder`, `betterworse`, `tone` | up/down/flat, higher/lower/unchanged, over/under/on, better/worse/in line, good/bad/flat | words from the sign |

- `.0` to `.3` set the decimals (`pct.2`), `+` signs a rise (`money +` → +$210K), `abs` drops the sign
  (`{{revVar|money abs}}` → $210K when you wrote the direction in words).
- A trailing `-` on a word format reads a rise as worse, for costs: `{{opexVar|betterworse-}}`, `{{opexVar|tone-}}`.
- Negatives read the way the workspace prints them: −$95K, or ($95K) where it uses parentheses.
- KPI tiles: `"value": "{{rev|money}}", "delta": "{{revVar|money +}}", "tone": "{{revVar|tone}}", "sub": "vs {{revBud|money}} budget"`.

## 4 · Chart values and series

- A chart's `value`, `compare` and each item of `values` is a figure: its name (`"value": "rev"`), a `$ref` or a
  `$calc`. finstory writes it in the chart's `unit`: `k` divides by 1,000, `m` by a million, `b` by a billion; `pct`
  stays a fraction.
- A whole series in one go:
  - `{"$series": "pl", "row": "Revenue", "cols": [0, 1, 2]}` — one row across columns (all columns when `cols` is
    left out)
  - `{"$series": "stores", "col": "Actual", "rows": ["Example Store A", "Example Store B"]}` — one column down rows
    (all rows when `rows` is left out)
  - Several in one list join into one series, each point with its own receipt: actuals, then the forecast, then the
    plan on one axis, `"values": [{"$series": "act", "row": "Run rate"}, {"$series": "fcst", "row": "Run rate", "cols": [9, 10, 11]}, "plan27"]`.
- Categories and labels are words you write; they must match the series length (finstory's checker says so when they
  do not).

## 5 · Tables

A table cell (`cells`) is text: a placeholder (`"{{rev|k}}"`) or a figure with a format
(`{"$ref": "pl", "row": "Revenue", "col": 1, "fmt": "k"}`). A whole row of cells can be one series with a format:
`"cells": {"$series": "pl", "row": "Revenue", "cols": [0, 1, 2], "fmt": "k"}`.

## 6 · Bridges

A waterfall's `start`, `legs` and `end` values are figures. When the legs do not add up to the end, finstory adds one
more leg itself, "Other", with its own receipt (the figures are unrounded, so a gap is always what the listed legs
leave out). So list the legs that matter (seven at most) and let finstory show the rest. A `subtotal` leg is left out
of that sum, and a `goal` value is a figure like any other.

## 7 · What is refused

- A digit in text, unless it is part of a year (2026, 2025/26), a period name (Q3, FY26, H1, P09, W40), a date
  (30 Sep, Sep 30), a chapter number ("Chapter 2"), a unit ("$000"), a name (a word that starts with a letter, such
  as B2C, or a word of `meta.company`, `meta.title` or `meta.context`), a source's name, or a row or column label
  of one of the block's sources that has a letter in it ("4000 Sales"); a label made only of digits must be the whole
  text. "Top 10 stores" and "12M" are refused: write "the ten largest stores" or name them, and use a placeholder for
  the amount.
- A number typed into a chart's `value`, `values` or `compare`, or into a table cell.
- `money`, `k` or `m` on a ratio (a margin, a share): use `pct` or `pts`.
- A `pct` change whose words point the other way: a direction word right after it ("lower", "below", "smaller",
  "higher", "above", "more") or right before it ("fell", "declined", "down", "rose", "grew", "up") must agree with its
  sign, and pct of [a, b] is the change of a against b. On a loss (a profit line below zero) the words describe the
  line, not the size of the loss: "the loss was {{p|pct abs}} smaller" is refused when the result improved; write
  "{{p|pct abs}} better", or compare the two amounts.
- A reference that does not resolve: an unknown source, row, column or figure, an ambiguous label, a calculation
  with the wrong number of inputs.

The error lists every field at fault, block by block, and nothing is saved; fix them and save the block again.
Axis settings (`yMin`, `yMax`, `axisFrom`) and indexes (`visual`, `kpi`, `reveal`, `delta.from`) stay plain numbers.

## 8 · Saving and changing

- `story_create(storyId, pov?: {year, period}, scroll: {meta, lens?, hero?, chapters: [...], appendix?, notes?, basedOn?})`
  — every chapter needs a unique `id`. `pov` is the period the story covers (story_list and story_get show it);
  `basedOn` is the documentId of the earlier story it follows.
- `story_update(documentId, scroll: {chapter})` replaces the chapter with that id or adds it at the end;
  `{chapters: [...]}` does the same for several in one save; `{removeChapter: "<id>"}` drops one; `{hero}`,
  `{appendix}`, `{meta}`, `{lens}`, `{notes}` replace theirs, and can share one save with the chapters. Only the
  changed blocks are read again; a new `meta` re-reads every block, because the currency may have changed. A refused
  save stores nothing and names the chapter and field.
- `{appendixTable: {index, table, sources?, figures?}}` replaces table `index` of the appendix (index = the table
  count adds one). Only that table's sources are read; the other tables keep their figures. Its sources and figures
  join the appendix's own; one that another table reads cannot be defined anew (give it another name).
- `{patch: [{chapter: "<id>" or "hero", path: "steps[2].visual", value}]}` sets single fields of a block (not its
  `id` or `answers`) without sending the block again; that block is read again. `{order: [every chapter id]}` puts
  the chapters in a new order. `storyId` beside `scroll` renames the story.
- `{refresh: true}`, on its own, reads every figure again at the story's period and keeps the words; one figure that
  can't be read saves nothing. The reply lists per block each text figure that moved (`at`, `fig`, `was`, `now`,
  `change`, `pct`, `flipped`), how many chart and table values moved, and the answers tied to them; `story_get` keeps
  it as `outline.refresh`.
- `story_create(storyId, copyFrom: "<documentId>")` copies a saved story as it is.
- Saves return the chapter ids, how many figures were filled, from how many sources and when, never the figures,
  plus `charts`, `repeatsHero`, `repeatsChapter`, `misfits` (each entry with its `problem`) and `stepsWithoutBasis`
  (per chapter, the positions of steps with no basis).
- `story_get(documentId)` returns `outline`: the blocks as you wrote them, with their references. `chapters: [ids]`
  limits it to those; `view: "summary"` gives only the period, `basedOn`, the chapter ids and titles, and the answers.
- Once saved, the story stands alone: changing or deleting a report later changes nothing in it.

## 9 · Answers and basis

```jsonc
// record what the user said; finstory adds the id, who (recorded via Claude) and when
"scroll": {"answer": {"chapter": "revenue", "q": "What drove revenue above budget?", "a": "Two wholesale orders landed early.", "fig": "revVar"}}
// a step that rests on it, and one that rests on your own reading
"steps": [
  {"title": "Revenue {{revVar|money +}} vs budget", "body": "Two wholesale orders landed early.", "basis": {"answers": ["a1"]}},
  {"title": "June should give some back", "body": "Most likely a timing effect.", "basis": {"assumption": "The early orders were June's."}}
]
```
- Only `scroll.answer` (`scroll.answers` for several) writes answers; a chapter that carries `answers` itself is
  refused. `id` replaces an earlier
  answer, `fig` names the chapter figure it explains (that is what makes "still true?" work next period).
- Answer text is kept word for word, numbers included. An assumption is checked like any other text: no typed numbers.
- `basis.answers` must name answers of the same chapter. A step whose text uses figures already rests on data, unless
  it names a cause ("because", "due to", "thanks to", "lifted by", "as a result of"): a save lists such steps, and
  steps with no figure, under `stepsWithoutBasis`.
- `story_get` returns `outline.answers` and `outline.basedOn`; the drawn chapter carries its answers for the Basis
  switch.

## 10 · Evidence

Every save returns `evidence` for the chapters it read; `story_get` keeps every chapter's in `outline.evidence`.
finstory applies no threshold:

| kind | what it says |
|---|---|
| `movement` | a named difference: `fig`, `about` ("Revenue: Actual vs Budget"), `value`; `reads` ("Actual better than Budget") where the model knows which way is good for the account (check it on a KPI: more burn is worse); `shareOfRevenue` for a cost, both sides, where the sources hold revenue; `usualMonthlyMove` and `timesUsual` where the chapter's sources hold a monthly series of that line; `answered` when an answer names it |
| `signCheck` | a line the model counts as revenue reads below zero: revenue may be held with its sign reversed, so check the line before any margin on it (a margin or profit line below zero is no such problem) |
| `gap` | what a bridge's listed legs leave out (the Other leg) |
| `warning` | a slice's data warning: `code`, `member`, `detail` |
| `catchAll` | a balance on an Uncategorized, Ask My Accountant or Suspense row |
| `incompleteMonth` | a line's latest month under half its usual level |
| `stillTrue` | an answer in the `basedOn` story whose figure changed direction: `was`, `now`, the answer |

## 11 · The draft

```jsonc
"draft": {"meta": {...}, "basedOn": "<documentId>", "chapters": [
  {"id": "revenue", "title": "Revenue", "datasets": {"pl": {"report": "<report_id>"}, "trend": {"slice": {...}}}}
]}
```
- Datasets are sources (section 1). finstory reads them all at once and drafts per dataset: a monthly series as a
  `line`; actual against budget or last year as `hbars` (`columns` for a single line); one column as ranked
  `hbars`; up to three KPI tiles; the lens (below); up to four steps from the movements largest against their usual
  monthly move; empty lead and step bodies.
- finstory knows the columns by their labels: budget, plan, forecast or fcst is budget; LY, last year, prior, PY or
  an earlier year is last year. Where no label says last year, of months side by side the latest is the actual and
  the one before it is read as last year (a cash report's March and October, say). A dataset read at last year's
  period is actuals to the draft. The lens comes on when the datasets hold a budget and a last year, in one dataset or
  between them, and its two options carry those columns' labels.
- Figures are named `d<dataset>r<row>_<role>`: `_act`, `_bud`, `_ly`, and the differences `_dbud`, `_dly`.
- The reply adds `draft.slots` (each empty text and the figures it may use) and, when something was left out,
  `draft.left_out`. It names the chapters but does not return them: read them once with `story_get`.
