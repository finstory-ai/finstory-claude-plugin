# Changelog

All notable changes to the finstory plugin are recorded here. The version is the one in `.claude-plugin/plugin.json`.

## Unreleased

- `finstory-scroll-story`: every step gets its own visual (two steps on one chart come back as a misfit), and figures read report rows by name, never by position: finstory saves a position as its row's label and refuses a save whose row the report no longer has (KAN-2012, KAN-2014).

## 1.0.25 (2026-12-08)

The first public release since 1.0.16. It brings together the changes made from 1.0.17 to 1.0.24, which were not published one by one.

- **Removes the `board-story` skill.** finstory retired page-by-page stories and their PowerPoint export, and the connector no longer has the page tools (`story_add_page`, `story_add_page_content`, `story_update_page`, `story_remove_page`, `story_remove_chip`, `story_get_display_pack`, `story_get_display_pack_detail`, `story_get_page_image`) or the story export view. Stories are built as scroll stories with `finstory-scroll-story`; the other skills, the README and the manifests point there, and nothing promises a PowerPoint or PDF export of a story. `report-builder` no longer mentions story notes pinned to a report component (KAN-564).
- **All three skills use the company memory** finstory shares with Reeve in the finstory app. `company_get_context` with `about` lists what bears on the request; Claude never asks again what it answers ("Still true?" when it may have changed), says when an item is used, with who and when, and saves answers, corrections and decisions with `company_remember` (KAN-550).
- `report-builder`: a breakdown of a dimension in the header is a dynamic list of the children of the header's pick (parent `@default`), so every component follows the reader's pick; drill-down arrows need a fixed list (KAN-1659).
- `report-builder`: a drilldown goes on an account that adds up lines the statement does not show, never on a subtotal such as gross margin, EBITDA or net income, which would open lines the statement already shows.
- `finstory-scroll-story`: the spec and visuals guides list only what finstory draws (meter, heatmap, scatter, html, step `upto` and `zoom` are gone). Line and bars take `events` (a dated rule or a shaded window on the time axis, which a step can light); `stacked` takes `mode: "amounts"`; KPI tiles, hero trio figures and table rows take a `trend` sparkline; chapter tables take `heat` shading and a `barCol` bar; a waterfall leg can be a `subtotal` bar and a waterfall takes a `goal` line; a columns `delta` takes `invert`; several `$series` in one list join into one series; bars take a `line` drawn against a right-hand axis in its own unit (KAN-348, KAN-354, KAN-355, KAN-358).
- `finstory-scroll-story`: the format reference says to write `k.1` or `num` for amounts below $100K, as `k` rounds them to whole thousands (KAN-363).
- All three skills now get the company background. `company_get_context` sends `company_profile` only with `include_narrative: true`, which no skill passed, so Claude worked without the profile the company's finance admins wrote. The first call now passes `include_narrative: true` and the user's request as `about`. `finstory-scroll-story` also lists `company_find_members` among its tools, since the story context names no accounts for a slice.
- All three skills say in one line what they save to the company's memory with `company_remember`, so the user can have Claude take it back. finstory's own assistant shows an Undo for each item it remembers; in Claude a save was silent, although every editor and Reeve see a company item.
- README: the privacy policy is a Markdown link (the directory scan did not count the bare URL as a privacy link), the data section says Claude can keep what you tell it in the workspace's memory, and the connector's removable items include a story chapter.
- `finstory-scroll-story`: the spec, visuals and writing guides no longer describe the offline builder (the `storylib` helpers, `story.json`, the `html` escape hatch, the engine's own checks) or page stories (their annotations, subtitles and display pack). The visuals guide maps report components and data shapes onto the nine types finstory draws, with fields written as JSON; the spec says what a save refuses and what it returns to check; stale words are caught with the `refresh` save and `stillTrue` evidence.
- `finstory-scroll-story`: the examples use a made-up company ("Example Group") and made-up amounts, the same ones finstory's own assistant uses, and the description lists only general ways to ask for a scroll story, without a customer's name (KAN-281).
- `finstory-scroll-story`, from the claude.ai customer tests: the "Always allow" line comes before the first finstory call (or opens the outline when a tool ran first); the outline is written as text before any question picker; answers are recorded only after `story_create`, under a chapter that exists; every chapter whose data has budget and last year follows the compare switch, the bridge included, and one that can't says "vs budget only"; the outline uses a statement opener, a stacked mix, cards and a timeline where they fit; saves go straight into `story_update`, not built in a script; source names differ by more than capitals; the appendix lists its own sources and a large one is saved one table per call (`scroll.appendixTable`); a read-back uses `story_get` view `"summary"` (KAN-275, KAN-282, KAN-287).
- `finstory-scroll-story` now covers changing a saved story, which the `board-story` skill used to: read only the chapters you change, one field with `patch`, a chapter with `chapter`, `removeChapter` or `order`, a rename with `storyId`, new data at the same period with `refresh: true`, the next period as a new story `basedOn` the last, and `copyFrom` for a copy; the description says so. The review step reads `repeatsChapter` and `misfits` from the save reply, as finstory returns them. The skill names `company_remember` among its tools (it saves to memory), says what to do when the connector is missing, and skips the profile when the conversation already has it. The format reference lists `patch`, `order`, `refresh`, `copyFrom`, `scroll.answers` and the refusal of money formats on a ratio.
- `finstory-scroll-story` reads the published reports from `report_list` (it said "story-ready reports", a flag the list no longer has), and `report-builder` names the "Recycle Bin" group for retiring a report instead of "retiring it from stories".
- `financial-questions`, from a customer walk on DEV: a budget or plan is a category member under the company's own name ("FY2026 Plan"), taken from the category members the context lists rather than searched for as "budget"; every variance quoted comes from finstory (a `breakdown` or `cross_tab` with two categories and `include_variance`, a subtotal's from a breakdown of its parent at level `children`), and a line only a `snapshot` or `comparison` reaches gets both figures and the direction, never a difference Claude worked out.
- `report-builder`, from a customer walk on DEV: the plan is found among the category members rather than searched for as "budget"; a `todate` list gives the year's months up to the header's period, so the later months without actuals stay out; a margin KPI read from the model needs a percentage number format (only calculated ratios get one automatically); the variance colours are checked in the rendered image, where a cost over budget must read as unfavourable; and a request to take a report off the menu, move it or bin it starts from the editing guide.
- `finstory-scroll-story`, from a customer walk on DEV: report previews take the story's period (a report source that names none already reads it); `story_create` returns the chapter ids, not the drafted chapters, so the skill reads them once with `story_get`; the switch's two option labels are checked against the columns behind them before a side is called last year; the review step says which `repeatsHero`, `repeatsChapter` and `stepsWithoutBasis` entries need what; the format reference describes the refusal of a `pct` whose words point the other way, the `reads`, `shareOfRevenue` and `signCheck` evidence, and how the draft tells budget and last year apart; the writing guide says a step's figures must be in the chart it shows.

## 1.0.16 (2026-10-18)

- `finstory-scroll-story`: the "Always allow" note moves to the start. The host asks permission the first time each finstory tool is used, reading tools included, so the skill tells the user in its first reply line, before any finstory call; in the 18 Oct test the note placed before the first save never reached the user (KAN-269).

## 1.0.15 (2026-10-18)

- `finstory-scroll-story` works lean: SKILL.md is short enough for a host to read whole, chapter design moves to `references/design.md` and the writing rules to `references/writing.md` section 0, and each reference is read once, at the step that needs it. The skill loads its tools in one search, calls `company_get_context` once, saves three or four chapters per `story_update` (`scroll.chapters`) with the hero, appendix and notes in the last save, writes both switch positions before saving, files each answer under the chapter that cites it, reviews with the save replies (`charts`, `repeatsHero`, `stepsWithoutBasis`) instead of reading the story back, and tells the user once that "Always allow" on the Story tools avoids a prompt per save. Design adds a mix angle and when to use statement, cards and timeline chapters; writing adds shares above 100%. Needs the finstory connector with `scroll.chapters` (KAN-269).

## 1.0.14 (2026-10-17)

- `finstory-scroll-story`: drill to a detail chapter. A bars category (`drill[]`, one per category), an hbars row or a waterfall leg may name the chapter that details it (`drill`); tapping its figure opens the source card with "Open detail: <chapter> ›", which goes there. A drill to no chapter of the story is refused at save. Needs the finstory app and connector with drill (KAN-266).

## 1.0.13 (2026-10-17)

- The manifest drops the directory listing keys (`icon`, `privacyPolicyUrl`, `termsOfServiceUrl`, `supportUrl`). claude.ai showed every customer who synced the plugin since 1.0.9 a warning that these keys are unrecognized and stripped. The directory listing keeps the icon and links it read when the plugin was submitted. No skill changes.

## 1.0.12 (2026-10-16)

- `finstory-scroll-story`: tables and tiles. A table can group columns under a header (`groups`) and give a row an accent band (`tone`); KPI tiles take a second line (`sub2`), sit in labelled rows (`row`) and may write out a goal from a recorded answer they cite (`basis`); text figures format in basis points (`bps`). Needs the finstory app and connector with these (KAN-262).

## 1.0.11 (2026-10-16)

- `finstory-scroll-story`: more chart forms. `stacked` is drawn as a mix (each column 100%, its total above, dashed connectors between segments); a line series can be `dash`ed or dotted throughout, or dashed from a category on (`dashedFrom`, a projection); a line chart can shade `bands` between two figures from a category on, labelled inside, above and below; a band or reference line (a goal) may take its numbers from a recorded answer it cites (`basis`). Needs the finstory app, document service and connector with these charts (KAN-260).

## 1.0.10 (2026-10-16)

- `finstory-scroll-story`: text-only chapters. A chapter with no visuals is a statement (one large phrase per step, building up as the reader scrolls) for the headline message and section openers; cards take a coloured accent (`tone`) and a figure (`value`) and light up per step (`item`); `timeline` is drawn, moving through its phases per step (`phase`) with a "Today" mark. The line `dashedFrom` and `area` fields, which finstory refuses, are no longer recommended. Needs the finstory app and document service with text chapters (KAN-258).

## 1.0.9 (2026-10-15)

- Listing assets for the Claude Directory: the finstory icon (512×512) and the privacy policy, terms of service and support URLs in the plugin manifest. No skill changes.

## 1.0.8 (2026-10-13)

- `finstory-scroll-story`: the review pass reads the chart mix finstory now returns on every save (`charts` per type, `repeatsHero`) and redesigns the chapters that push a chart type past four or draw the hero chart again. Needs the finstory connector with the chart mix in its save reply.

## 1.0.7 (2026-10-13)

- `finstory-scroll-story`: answers are recorded in one call (`scroll.answers`), and a step that cites an answer writes out the user's own figures, never the process behind them. The story holds one frame, puts the bridge before the chapters that explain its legs (never drawing the same legs twice), keeps each chart type to four uses and the hero's chart out of the chapters, and reads right under both switch positions. Headlines carry a verb and a cause; movement verbs need a material figure and comparisons both sides. Variance lists sort best to worst, axis cuts only for small changes, and a stock build in a cash or capital bridge reads as a use of cash. A last review pass checks all of this before the reply. Needs the finstory connector with `scroll.answers`.

## 1.0.6 (2026-10-13)

- `finstory-scroll-story`: each chapter argues one finding and shows it from the angles that prove it (the period against its comparisons, the trend by month, the breakdown, a ratio, a bridge, the effect on cash or the year), mixing chapters that walk one chart part by part with chapters that show one issue in two or three charts. A second chart must add a measure, a time span or a breakdown, not the same rows against another comparison. Chapters follow the findings and use the workspace's analysis reports and any earlier finstory story the user names; the draft is scaffolding, and the number of chapters follows the scope.

## 1.0.5 (2026-10-12)

- New skill `finstory-scroll-story`, until now shared as a separate zip: builds an interactive scroll story in finstory. Claude agrees an outline from the request, the data, the company context and last period's story; finstory drafts it without AI (`story_create` with `draft`); Claude asks at most three questions per chapter about what finstory's evidence shows stands out, judged against each line's usual monthly swing rather than a fixed percentage; records the user's answers with `story_update` (`scroll.answer`), stamped by finstory with who and when; and writes the words chapter by chapter, giving every step a basis: the data, the user's answer, or an assumption. Readers see that basis when they switch Basis on. Needs the finstory connector with scroll-story answers, evidence and drafts.

## 1.0.4 (2026-10-10)

- `board-story`: notes on a page are numbered 1, 2, 3 (or A, B, C) in reading order, with what each note is about in its title. A note's badge is drawn in a small circle on the report, where a word such as "EBITDA" was cut off and covered the figure; the finstory connector now refuses a badge longer than two characters.
- `board-story`: when the user shares a slide to recreate, Claude matches each chart and table to a report and offers to build a missing one with the report-builder skill, rather than typing its figures into a text block that goes stale when the story rolls forward. It checks the basis the slide states (consolidated or not, the period) before saying the figures match.
- `report-builder`: a waterfall can bridge by P&L line (budget EBITDA through revenue and cost lines to actual EBITDA), built as a fixed list of accounts named by their account codes so costs subtract.
- `report-builder`: when the user shares a picture of a report to rebuild, Claude first writes down everything it shows (every component, table row, style and figure), builds it part by part (handing parts to sub-agents where the host offers them), then compares the rendered preview with the picture and fixes differences, for up to three rounds.

## 1.0.3 (2026-09-30)

- `board-story`: works when a story page comes back without the report image, as it does on a host without MCP Apps such as Claude Code. The page notes decide: when the user is shown the rendered report, Claude writes around it as before; when no image came with the result, Claude says once that the report image isn't shown in this app, shows the page's headline figures and the rows its questions cite as one small table on each page, and writes from those figures without describing a picture. The skill also handles the notice that no image was rendered with the result and that the story-page app loads it itself, which can come with any result on any host: Claude doesn't call the image missing, and writes around what the app reports showing. An image the app could not show, and charts that failed to draw on it, are taken from the app's own update; the cases an earlier connector version sends (no notice, or a notice in the pack that the image was too large or could not be rendered) are kept. The page notes in each result decide over the connector's session tool notes.
- `financial-questions` and `report-builder`: an account of type Balance (a level such as headcount) shows its level in every view, so a quarter or year shows its latest month and a rolling-average view the average level; a level held in another account type of a scenario stored year to date is still read at year to date. Levels are never added up over periods.
- README: the privacy link points at the "finstory in Claude" section of the privacy policy, the install section says the repository is public and is its own marketplace, the `board-story` row says what happens without the report image, and the data section says who sees a new report and that changes to a published report or shared story show straight away.
- SECURITY.md: points to the reporting instructions on the security page rather than to a form, since the page has none.

## 1.0.2 (2026-09-29)

Review fixes to 1.0.1.

- `financial-questions` and `board-story`: "last month" and "last closed month" never pick the current calendar month, which may still be loading, so a part-month is not set against a full-month budget. Only "this month" reads the current month, and the answer says it is not closed. The board-story lookup passes `model` on a workspace with several models.
- `financial-questions`: a `PLAN_MISSING` line stays in rankings, bridges and the reading, labelled unbudgeted, because it still moves the total; before calling it an overrun, Claude checks whether its budget sits on another line. A currency is printed only when the query's scope sets one.
- `board-story`: a month or column missing from a display pack table may have been cut to fit, so Claude asks for it rather than saying the report lacks it. When a rolled-forward page keeps the old period, Claude checks the page's own scope and a `"@default"` story period before saying the report fixes its period.
- `report-builder`: the metrics-by-month principle points to `report_build_list` and `report_describe_schema` for rolling lists.
- `financial-questions` (8b193ea, added after the version bump under the same number): the account-model favourability fallback applies only when a long list of accounts spans more than one group; a wide query within one group keeps the result's own favourability statement.

## 1.0.1 (2026-09-29)

Fixes from the first live test of the skills.

- `financial-questions`: a relative period ("last month", "last closed month") now starts from the latest month with actuals rather than the workspace's default period. A subtotal the user names but the model lacks is searched for, and the answer names the line it used instead of adding accounts together. Favourability can now be read from the account model when a result carries none, and a `PLAN_MISSING` row is described as unbudgeted rather than as a driver. The worked example prints figures the way a result's `formatting` gives them.
- `report-builder`: preview values are quoted in the report's number format rather than as raw floats. After publishing, the report's menu group and link come from the tool results. The design principles and the model layout description turn a metrics-by-month table around so its months can roll.
- `board-story`: a relative period is proposed from the latest month with actuals. When no report fits a page, the skill offers to build one with report-builder and return. Rolling a story forward now also checks tags, text blocks and notes for stale wording, and flags pages whose report fixes its own period. The story link is used only when a tool returned it. Display pack notices distinguish components that could not be read from components beyond the summary's limit. A long export falls back to one page at a time when a batch is still too large for the host.

## 1.0.0 (2026-09-28)

First release.

- Bundles the finstory connector (`https://mcp.finstory.ai/mcp-finstory`) through `.mcp.json`.
- Adds the `financial-questions` skill: answers questions about actuals, budget and forecast with a headline, one visual, a short reading of the drivers and lettered next steps.
- Adds the `report-builder` skill: designs, builds, previews and publishes finstory reports, and edits existing ones.
- Adds the `board-story` skill: builds finstory board stories one page at a time, rolls a story forward to a new period, and exports a story for other formats.
- Moves the workflow and presentation guidance that the connector used to return into these skills, so the connector describes only its tools.
