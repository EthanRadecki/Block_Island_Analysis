# Block Island Triathlon — Analysis Pipeline

Reproducible code behind the results site (`index.html`): every Block Island
Triathlon finish from **2016 to 2026** (no race was held in 2020), with
trends, records, age-group breakdowns, a searchable results table, and a
tool to search for any racer and plot several racers side by side.

Three scripts, run in order, take the raw race-results spreadsheet all the
way to the live page.

```
Triathlon_Data_Full.xlsx       (not in the repo)
        │
        ▼  01_clean_data.py
data/triathlon_clean.csv       (3,393 rows, 2016–2026 — this is what's in the repo)
        │
        ▼  02_build_site_data.py
data_payload.json              (every derived stat/table the charts use)
        │
        ▼  03_update_html_data.py
index.html                     (swaps the embedded JSON, nothing else changes)
```

Running steps 2 and 3 against `data/triathlon_clean.csv` reproduces the
data embedded in the published `index.html` exactly.

## Repository layout

```
index.html                 the site: markup, styles, chart code, embedded data
data/triathlon_clean.csv   cleaned results, one row per finisher per year
python_files/              the three pipeline scripts
docs/cleaning_notes.md     what was wrong with the source data and how it was fixed
images/headshots/          photos used for the featured racers in "Compare racers"
```

## Requirements

```
pip install pandas numpy openpyxl
```

No other dependencies for the Python side. The site loads Chart.js from
`cdnjs.cloudflare.com` and its fonts (Cormorant Infant, Work Sans) from
Google Fonts at load time; there's no build step and no server, so
`index.html` can be hosted anywhere static files are served (e.g. GitHub
Pages), alongside the `images/` folder.

## 1. `01_clean_data.py`

```
python python_files/01_clean_data.py Triathlon_Data_Full.xlsx data/triathlon_clean.csv
```

Reverses two Excel autocorrect corruptions in the source file (place/total
fractions like "15/48" getting read as dates; split times like "31:10"
getting read as 31 hours instead of 31 minutes), then removes rows that
were never usable individual results (relay teams, a disqualification, a
few rows too incomplete to reconstruct). The narrative writeup of *why*
each fix works is in the code comments and in `docs/cleaning_notes.md`.

Every step prints its row count, so you can see exactly where rows drop:
3,412 raw → 3,393 final.

## 2. `02_build_site_data.py`

```
python python_files/02_build_site_data.py data/triathlon_clean.csv data_payload.json
```

One function per site section — the docstring on each explains what it
feeds and any non-obvious modeling choice (e.g. why the age-vs-time trend
line uses a 5-year rolling average, or why "what decides your place" is a
variance decomposition rather than a naive regression). Look here first if
you want to understand or change any specific chart's logic.

`build_tier_by_year` powers "Where the field separates", a radar chart
comparing Top 5/25/100/200 finishers' swim/bike/run pace. It went through
two earlier designs (first grouped by age+sex, then by age alone) because
small subgroups have so few people per year that a cutoff like "Top 100"
can silently become identical to "Top 200". The final version offers only
year and gender filters, and the page explains the rare case where a
small-field year + gender combination still hits that edge.

### Removed fields

Fields that nothing on the page reads are deleted rather than carried
forward:

- Earlier: `overall_pace`, `perfect_attendance`, `top_fastest`, the old
  non-filterable `heatmap`, and `agegroup_stats`'s `pct_bucket`/`bucket_order`.
- With the "Compare racers" redesign: `named_racers`, `featured_percentiles`
  and `featured_timeline` (ranks and percentiles are now computed in the
  browser for *every* racer, from `explorer`), `bump` (race positions,
  likewise), and `age_scatter` (the
  age-vs-time chart now reads the same `explorer` rows). That cut the
  embedded data from about 1.4 MB to about 1.05 MB.

They're replaced by one small field, `featured`: the names the "Featured
racers" button loads, plus an alias map that merges spelling variants of
one person's name (e.g. a "Jr" added in one year's roster). Edit
`FEATURED_NAMES` at the top of the script to change either. A photo shows
on the chart for a featured racer if `images/headshots/First_Last.png`
exists.

## 3. `03_update_html_data.py`

```
python python_files/03_update_html_data.py index.html data_payload.json index.html
```

Finds the `<script id="data-payload" type="application/json">` tag in
`index.html` and replaces its contents with a fresh payload, leaving every
other line of the file untouched. To add a new year: append its rows to
the raw spreadsheet, rerun all three scripts, redeploy `index.html`. Year
counts, year ranges and totals on the page are read from the data, so no
copy needs editing by hand.

## The page

Sections, top to bottom: a hero with headline numbers and finishers per
year, a "Find a racer" search, then six sections labelled Leg one to Leg six — **Year by year**,
**Inside the race**, **Age & gender**, **Records**, **Compare racers**, and
**All results** — reachable from the sticky top navigation.

The look borrows from the Block Island tourism site
([blockislandinfo.com](https://www.blockislandinfo.com/)): its harbor and
sea blues, navy, coral accent and sand, its Cormorant Infant headings over
Work Sans body text, the dashed-line dividers and pill-shaped buttons.

### Compare racers

Search any racer (from the hero search, the Compare section, or the
"+ Compare" button on any row of All results), add as many as 12, and plot
them across every year they raced: place that year, time, % of the field
beaten, or % of their own age group + gender beaten, for the whole race or
any single leg. A "Show photos" switch puts the featured racers' headshots on their latest point, or hides them (the choice is remembered in the browser). Below the chart, "Leg by leg through one race" follows the selected racers'
place after the swim, bike and finish (optionally after each transition
too) in any year they raced, placed among everyone, their gender, or their
age group + gender, with the year's top 5 as grey context lines and a
table of places gained or lost on each leg. Tapping a point on the main
chart, or a year in a racer's history, jumps it to that race; tapping a
line opens that racer's history. It replaces the old fixed "How rankings
shift during the race" chart, and its places match that chart's exactly.
An "At a glance" table and a per-racer history card (with
per-leg percentile charts) sit under the chart. The selection is kept in
the page address (`?racers=…`) so a comparison can be shared as a link.

People are identified in the browser by name (after aliases), gender and a
consistent birth year (race year minus age, within 3 years), so different
people who share a name (three different racers share one name in 2025 alone) stay separate
and are labelled with an approximate birth year.

## Where the chart code lives

All of it is inline in `index.html`, in the plain `<script>` tag right
after the data payload: shared helpers and the `PEOPLE` index first, then
one IIFE per section in page order (hero wave → pace → year-over-year →
where the clock goes → age groups → field separation → what decides your
place → records → heatmap → age scatter →
divisions → compare racers → all results). Nothing is minified or built,
so it reads the same in the browser's dev tools as in the source file.

## A note on suspected shortened bike legs

`docs/cleaning_notes.md` describes a check for results that look like one
bike lap instead of two. Eleven results fit the pattern; they are described
without naming anyone, and nothing in the data was changed because of them.
