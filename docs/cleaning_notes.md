# Triathlon Data Cleaning Notes

**Source:** Triathlon_Data_Full.xlsx (2016–2026, excl. 2020) — 3,412 racer-results rows.

## Issues found & fixed

**1. PLC/TOT (division place/total), e.g. "15-Jan" or "Jan-48"**
Excel auto-converted "PLACE/TOTAL" text (e.g. "1/15") into a date, since a number ≤12
looks like a month. Reconstructed as:
- Plain string like "14/48" → already safe (PLACE was >12, so Excel couldn't convert it) → split on "/"
- Date with year ≥ 2000 → PLACE = month, TOTAL = day
- Date with year < 2000 → PLACE = month, TOTAL = (year − 1900)  [Excel's 2-digit-year fallback for invalid "day" values >31]
- 2 rows (Feb 29 edge case) manually corrected to Place=2 using surrounding-row context.

**2. Split times (swim/T1/bike/T2/run), e.g. "31:10:00" for a bike split**
Times entered as "MM:SS" (e.g. "31:10") were auto-interpreted by Excel as "H:MM"
(31 hours, 10 min), which for splits ≥24h rolled into a multi-day duration.
Correction: divide the corrupted total by 60 — UNLESS the cell already had a nonzero
seconds component, which means it was a genuine "H:MM:SS" entry (some very slow
run/bike splits legitimately exceed 60 minutes).

**3. 13 rows with a leftover ~60-second placeholder on bike or run**
After the above fix, splits still didn't sum to the recorded finish time for 13 rows.
In each case, exactly one leg (bike or run) showed an implausible ~60-65 second split —
almost certainly a timing-mat glitch in the *original* race results, not a paste error.
Backfilled using: true_split = FinishTime − (sum of other 4 known-good legs).

**4. Non-errors, left as-is**
- `CITY` containing "==========" → runner opted out of showing location (159 rows) → set to null, flagged `CityRedacted`
- `VE` (Wave) → start wave codes 1–9, A–F, not an error
- 16 `Name` entries with RELAY/DQ/DNB/no-swim annotations → extracted into `NameFlag`, name text cleaned
- A handful of "--" split values → genuine DNS on that leg, left null

## Suspected shortened bike splits (investigated, not corrected)

The bike leg is two laps of a fixed road course. It's possible for someone to ride
only one lap while still finishing officially — and if that rider isn't fast enough
for the resulting time to look impossibly fast in isolation, it can pass through
timing review unnoticed. We went looking for this after a specific result (Dana
Furlong, 2026) looked odd: one of the slowest swimmers and runners in the men's
field that year, but the single fastest men's bike split of the whole season.

**Method 1 — cross-discipline mismatch.** For every result, rank the racer's swim,
bike, and run times as a percentile within their own year+sex field, and flag anyone
whose bike percentile is far better than the average of their own swim and run
percentiles. This works for single-race entrants like Furlong, but has a real false-
positive problem: it can't tell a shortened bike apart from someone who's just a
strong cyclist and a weak swimmer/runner (a completely normal athlete profile).

**Method 2 — self-baseline ratio.** For riders who raced more than once, compare
each race's bike time against the *same rider's own* bike time in their other races.
A genuine one-lap-instead-of-two should land around 55–70% of their normal time
(not an exact 50%, since some of the leg — mounting, dismounting, the initial
stretch — doesn't scale with lap count). This method is much more reliable since it
controls for individual ability, but only works for repeat racers.

**What we found:** eleven results across both methods with a bike time in the
suspicious 55–70%-of-normal range. Of those, one is a meaningfully strong case:

- **Bill Hoadley, 2024** — bike split 26.0 min. His only other two races (2025: 43.4
  min, 2026: 45.7 min) are close to each other, giving a reliable personal baseline —
  the 2024 result is ~58% of that. It's also the one race where he won his division
  (1st of 8, men 60–64); in 2025 and 2026 he finished 9th/15 and 12th/17. Same person,
  same rough age and fitness, one race at roughly half his own normal bike pace, and
  it's the exact race that flipped a small division into an outright win.

The other ten results on the list (including Dana Furlong, who can't be checked
against a personal baseline at all — 2026 is his only race on record) are numerically
similar but didn't affect any placing that matters; none is a podium finish. Several
have a completely ordinary alternate explanation (see: John Cotter, 7 races, a
consistent 36.6–38.0 min bike split every single year — a genuinely strong cyclist
who's a mediocre swimmer/runner, not a shortcut, and exactly the profile Method 1
can't tell apart from one).

**Nothing in the dataset was changed because of this.** This is statistical inference
based on pattern-matching against a rider's own history, not proof — there's no lap-
by-lap timing data to confirm it directly, and editing a real person's recorded race
result on the strength of an inference (even a fairly strong one, as in Hoadley's
case) isn't something this project should do unilaterally. If it matters, that's a
conversation for whoever holds the original race-day timing records, not something
to resolve by rewriting the spreadsheet.

## Output
`triathlon_clean.csv` — 24 columns, tidy one-row-per-racer-result, ready for analysis/viz.
