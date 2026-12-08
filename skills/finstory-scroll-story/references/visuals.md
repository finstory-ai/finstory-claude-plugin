# Choosing visuals

> **finstory draws nine visual types: bars, stacked (shares, or amounts to scale), hbars, columns, waterfall, line,
> table, cards and timeline**, and a chapter of words alone needs no visual (a statement). Any other type is refused
> on save: a heatmap is a `table` with `heat`, spark tiles are KPI tiles with a `trend`, and dated events go on a line
> or bars as `events`. Write the fields as JSON, with figures as references (reference-format.md); spec.md has every
> field.

This guide maps finstory report components and data shapes onto those types, and covers the edge cases that break a
naive chart.

Contents: 1 Principles · 2 finstory report component → visual · 3 Data shape → visual · 4 Edge cases · 5 Chart types
finstory doesn't have · 6 Before you build

## 1 · Principles

- **The data's job picks the visual**, not the finstory chart type. Ask what the step claims: a change over time,
  a bridge from A to B, which items moved, a share of a whole, a relationship between two measures, one figure
  against its comparisons, progress to a goal. Section 3 maps each job to a type.
- **One axis per chart.** Two measures in different units (revenue in $ and margin in %) are two visuals in the same
  chapter, and the steps switch between them. Never fake a second axis by rescaling. The one exception is a volume
  with its rate (emails sent and the open rate): `bars` with a `line` on its own right-hand axis.
- **Colour means something.** Blue is this year (`focal`), grey last year (`context`), the dark tick budget
  (`marker`), light blue a forecast (`soft`). Green and red only ever mean better and worse. Segments use `s1`–`s5`
  in that order, and the same entity keeps the same colour across visuals.
- **A step must change the picture**: another visual, a highlight (`rows`, `cats`, `series`), a waterfall leg revealed.
  A visual nobody points at, or four steps on an unchanging chart, is a sign the chapter needs restructuring.
- **Fewer, bigger marks.** Twelve months, eight rows, seven bridge legs, five segments: beyond that, fold the tail
  into "Other" and put the full list in the appendix.
- **Values in the chart's unit.** `unit: "k"` takes thousands, `"m"` millions, `"pct"` fractions (0.394); finstory
  converts each figure. Pick `k` for figures up to about 50 million and `m` above; keep one unit per chapter.

## 2 · finstory report component → visual

A chapter often reads a finstory report (`report_preview_values` with `dataset: true` shows its components and
figures). Its components map onto story visuals:

| finstory component | visual | notes |
|---|---|---|
| KPI cards | chapter `kpis` | up to 4; steps highlight them with `kpi` |
| Waterfall / bridge | `waterfall` | cost-only bridges: `invert: true`; fold beyond 7 legs |
| Margin walk (margin from A to B, by driver) | `waterfall` with `unit: "pct"`, `legUnit: "pts"` | totals read 28.6%, legs +2.3 pts |
| Column chart over months | `bars` | budget or last year as `marker`, or as a second series |
| Line chart over months | `line` | ratios: `zeroBased: false`; a projection: `dashedFrom`; a target range: `bands`; actual, budget and forecast lines: `dash` |
| Combo (bars + line on two axes) | `bars` and `line`, two visuals | the line usually carries a % (margin, growth) |
| Stacked columns by segment | `stacked` | shares (the mix), or `mode: "amounts"` to scale; series hold the amounts; max 5 segments |
| Pie or donut | `hbars` sorted, `unit: "pct"` | or `stacked` share with one column when 2–4 parts |
| Variance table, B/(W) by row | `hbars` with `mode: "variance"` | sort `"desc"` (best to worst, so colours don't zig-zag); cost rows: B/(W), not the raw change |
| Actual vs budget vs last year of one figure | `columns` with `delta` | three columns, bracket between two |
| Gauge, progress to target | `hbars` with `compare`, or a KPI tile with a `trend` goal | the tick is the target |
| Bullet (actual vs target per row) | `hbars` with `compare` | the tick is the target |
| A volume and a rate over time (emails and open rate) | `bars` with a `line` | the line reads against the right-hand axis |
| Two periods across named items (channels, stores) | `hbars` with `compare` (this year bar, last year tick) | reads better than two-series bars with long names |
| P&L or KPI table | `table`, rows with a `level` (`detail`, `sub`, `total`, `ratio`) | wide ones go to the appendix |
| Matrix of variances (lines × months, stores × lines) | `table` with `heat` | `scale: "div"`; `invert` on cost rows |
| KPI grid with sparklines | `kpis` with `trend` | four tiles per row, rows by `row` label |
| Text block, priorities, risks | `cards` | 2–4 cards; steps highlight with `item`; `tone` gives a card an accent, `value` a figure |
| Roadmap, dated milestones | `timeline` | steps move through with `phase` |

## 3 · Data shape → visual

| the step is about | use |
|---|---|
| a monthly series, this year vs budget | `bars` with a budget `marker` |
| this year vs last year by month | `bars`, two series (roles default to grey, blue) |
| a trend over 12–36 months | `line` |
| a ratio over time (margin, DSO) | `line`, `zeroBased: false`, a budget line in `refs` |
| actual months then forecast | `bars` with `forecastFrom` (per series) and `forecastLabel`, or `line` with `dashedFrom` |
| what bridges A to B | `waterfall`, with `vsLabel` naming the comparison |
| how a margin moved, driver by driver | `waterfall`, totals in `pct`, legs in `pts` (`legUnit`) |
| which items beat or missed | `hbars` variance, `sort: "desc"` (best to worst) |
| the size of items, ranked | `hbars` value, `sort: "desc"`, with a `total` (printed, not drawn) |
| the mix (shares of a whole) over time or across measures | `stacked` |
| one figure against two comparisons | `columns` with `delta` (for a % the pill reads in pts) |
| progress to a goal | `hbars` with `compare`, or a `waterfall` with a `goal`: the walk from today to the goal, legs as the levers |
| a variance for every item and month | `table` with `heat`, `"heat": {"cols": [0, 1, 2], "scale": "div"}` |
| many KPIs, each with a trend | `kpis` (or the hero `trio`) with `trend`: `{"values": {"$series": …}, "goal": "goal26"}` |
| how a total is built (by plan, by month; billed plus still to bill) | `stacked` with `mode: "amounts"`, the open part with role `soft` |
| what happened when (a price change, a launch) | `line` or `bars` with `events`: `[{"at": "Feb", "label": "Price up 9 Feb", "pos": "start"}]` |
| retention by cohort, a sensitivity grid | `table` with `heat`; levers sized by impact: `barCol` |
| figures to look up, not compare | `table` |
| reasons, priorities, risks | `cards` |

## 4 · Edge cases

**Bridges**
- *Profit bridge from budget or last year*: income legs are actual − comparison, cost legs comparison − actual
  (`{"$calc": "diff", "of": ["costBud", "cost"]}`), so a saving is a positive (green) leg.
- *Cost bridge* (opex budget → actual): legs are actual − budget per cost line and `invert: true`, so an overrun is
  an up leg in red and the pill reads red when total costs rose.
- *More than 7 legs*: list the six largest (in their order) and let finstory add the rest as "Other"; give every leg
  a `short` name (≤10 characters) for phones.
- *It doesn't close*: finstory adds what the listed legs leave out as an "Other" leg with its own receipt, and
  `evidence` reports it as a `gap`. A large Other means a line is missing (often an unbudgeted line such as interest):
  add it. Use `allowGap` only when the source report itself doesn't close, and say so in the data notes.
- *Small legs on big totals*: the engine cuts the axis of money bridges automatically, with break marks and an "Axis
  starts at" note. Keep the cut only when the change is under 5% of the base; set `axisFrom: 0` otherwise, and when
  the totals' sizes against each other are the finding (net debt up 58%, a margin halving), since a cut exaggerates
  the change. A cost overrun of a few lines is a variance `hbars`, not a cost bridge.
- *Capital and cash bridges*: an asset build (inventory, receivables) is a use of cash, so it must not read green:
  give the leg `tone: "bad"` (or `invert` the bridge), and keep the KPI tile's tone the same. Ratio bridges start at
  zero unless you zoom with `axisFrom`. *Negative start or end* (a loss): fine, the axis goes below zero.
- *A bridge per lens option*: build each with its own comparison and put them in one lens map,
  `{"$lens": {"bud": <the bridge from budget>, "ly": <the bridge from last year>}}`; give their steps lens-aware
  `reveal` and `rows` when the legs differ.
- *A margin walk*: margins don't add like money, but their point changes do: totals in `pct` (fractions), legs in
  points (fractions too) with `legUnit: "pts"`, so the start reads 28.6%, a leg +2.3 pts and the pill +4.4 pts.
- *On phones* a bridge with 7 or more columns, or whose labels would be cut, turns sideways by itself (labels on the
  left, values on the right). Short forms still help: `short` on legs, start and end.

**Signs and percentages**
- B/(W) convention: positive is better. For a cost line the B/(W) is comparison − actual, so an overrun is negative.
  Beside a variance bar, describe a cost's change in words, `{{opexPct|pct abs}} {{opexPct|overunder}}` → "4.7%
  over", never "+4.7%" next to a red bar.
- A % change on a small, zero or opposite-sign base is not meaningful: write `n.m.` in a table, and in text say
  "turned positive" or give the amounts.
- Differences between two percentages are points: `{{d|pts +}}` → "+1.4 pts", unit `"pts"` in charts.
- Margins and shares go in as fractions with `unit: "pct"`. Never multiply by 100.

**Missing and partial data**
- A comparison that exists under one lens option only (a budget series but no last-year one): `null` under the other
  option, for the marker or the KPI delta (`"marker": {"$lens": {"bud": {…}, "ly": null}}`), or two different visuals
  in one slot (an EBITDA bridge under one option, a gross profit bridge under the other). Say in the step what the
  other view lacks.
- No budget for a measure (cash flow, balance sheet, KPIs): plain values, not a lens map; compare with last year or
  the prior month, and the chapter reads the same under both lens options. A story with no budget at all has no lens.
- No budget for the year ahead (an outlook story): the plan to compare with is the latest management forecast or
  reforecast; relabel the switch rather than calling it a budget.
- Months not yet closed: `null` in a line ends it; bars skip it. Don't plot zeros for months with no data.
- A placeholder in the data (a flat figure repeated, "Item_8", a member with a garbled name): leave it out of the
  chart, keep it in the appendix if useful, and name it in the data notes.
- A dimension that doesn't add up to the total (members missing from the query): show the members you have and an
  "Other / unallocated" row for the gap, so totals still tie.

**Labels**
- Bars: `labels: "auto"` labels the focal series' max and last when crowded; `"all"` labels every bar of every
  series; `"focal"` every bar of the focal series. Two different measures in one bar chart (EBITDA and net profit)
  only label one of them: draw one chart per measure.
- Line: `"auto"` labels the max and the latest point and drops labels that would collide; `"all"` labels every point
  of the focal series; a `callout` on a step replaces the label at its point. Use callouts to tell the story month by
  month.
- Text and chart agree when both use one figure name: finstory rounds the text and the chart label the same way.
  Never round a chart value yourself.

**Crowding**
- Long names: every label that can be cut takes a short form, used where the full one would be cut and then by
  every sibling, desktop included, so it must read well alone ("WHLSUP", not "WHLSUP BS"):
  `categoryShort` for bars, line and stacked; `short` on waterfall legs, hbars rows and columns items. The tooltip,
  the Data table and the appendix keep the full names.
- More than 12 categories: bars thin their labels automatically; for 24–36 months prefer `line`.
- A line whose values move less than 2% across the chart says nothing as a chart: use a table or a sentence.
- More than 8 rows: the top 7 by size plus an "Other" row in the chart (a `$calc` `diff` of the total and the sum of
  the seven), every row in the appendix only when the list is a finding in itself.
- More than 5 segments: fold the smallest into "All other".

**Structure**
- One number only: a KPI tile or the hero stat, not a chart.
- Two figures (actual vs budget): `columns` with `delta`, or a KPI tile with a delta.
- `columns` with a `delta`: order the items so the two compared sit side by side (`[last year, budget, forecast]`,
  `"delta": {"from": 1, "to": 2}`); a pill that spans a taller column covers its label.
- A text-only chapter: the message or a section opener is a statement (a chapter without visuals, one phrase per
  step); priorities, themes and definitions are `cards`, lit one step at a time; a dated process is a `timeline` with
  a `marks` entry for "Today".
- Scenarios (base / upside / downside): `columns`, or a lens when each scenario changes the whole story.
- Different bases in different chapters (consolidated vs unconsolidated, reported vs adjusted): a basis lens with its
  own option ids (`rep`, `adj`), or say which basis each chapter uses in its eyebrow and panel chip.
- Month and year-to-date in one chapter: one visual each, and the eyebrow or panel chip names the period.

## 5 · Chart types finstory doesn't have

| asked for | draw instead | why |
|---|---|---|
| dual-axis combo | `bars` with a `line` for a volume and its rate; otherwise two visuals, one per measure | one scale per chart reads honestly |
| pie / donut | `hbars` sorted by share (or one-column `stacked`) | lengths compare better than angles |
| stacked area | `stacked` by month (shares), or `line` per segment | same data, readable values |
| funnel | `hbars` value mode, in stage order (no sort) | each stage's drop is a bar length |
| treemap | `hbars`, top 7 plus "Other" | sizes compare on one axis |
| gauge with zones | `line` with `bands` and `refs`, or `hbars` with `compare` | zones become bands |
| radar / spider | `hbars` per dimension, or `table` | radial scales distort |
| histogram | `bars` over value buckets | |
| map by region | `hbars`, or a `table` with `heat`, by region | |
| sparkline table | `table` with row `trend`s | |
| scatter or bubble | two `hbars`, or a `table` | |
| Sankey, flow from sales to profit | `waterfall` | each step of the flow is a leg |
| org chart, process flow | `cards`, or a `timeline` for a process in phases | |

## 6 · Before you build

- Does every chapter have one visual per claim, and every step a change on screen?
- Does each second or third visual in a chapter add a measure, a time span or a breakdown, not the same rows against
  another comparison? Do months, bridges and ratios appear where the findings call for them?
- Is each comparison named for what it is (budget, last year, the reforecast, the 2025 run rate)?
- Are cost lines in B/(W) terms, and their notes in words?
- Is anything crowded: over 7 legs, 8 rows, 12 categories, 5 segments, long labels without short forms?
- Do two units share a chart? Split it, unless it is a volume with its rate.
- Under the lens, does each visual change to the right comparison, and do the step texts follow?
