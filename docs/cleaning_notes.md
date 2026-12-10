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
timing review unnoticed. We went looking for this after one result stood out: a
racer near the back of the field on both the swim and the run who posted one of the
fastest bike splits of that season.

**Method 1 — cross-discipline mismatch.** For every result, rank the racer's swim,
bike, and run times as a percentile within their own year+sex field, and flag anyone
whose bike percentile is far better than the average of their own swim and run
percentiles. This works for single-race entrants, but has a real false-positive
problem: it can't tell a shortened bike apart from someone who's just a strong
cyclist and a weaker swimmer/runner (a completely normal athlete profile).

**Method 2 — self-baseline ratio.** For riders who raced more than once, compare
each race's bike time against the *same rider's own* bike time in their other races.
A genuine one-lap-instead-of-two should land around 55–70% of their normal time
(not an exact 50%, since some of the leg — mounting, dismounting, the initial
stretch — doesn't scale with lap count). This method is much more reliable since it
controls for individual ability, but only works for repeat racers.

**What we found:** eleven results across both methods have a bike time in the
suspicious 55–70%-of-normal range.

- **One is a meaningfully strong case.** A repeat racer whose bike split in one
  season came in at roughly 58% of their own, very consistent, time from their other
  seasons — and that result changed the outcome of a small age-group division.
- **The other ten** are numerically similar but didn't affect any placing that
  matters; none is a podium finish. Several have an ordinary explanation. For example,
  one multi-year racer posts a near-identical, strong bike split every single season
  alongside middling swim and run times: a genuinely strong cyclist, and exactly the
  profile Method 1 can't tell apart from a shortcut.

**Racers are deliberately not named here.** This is statistical inference, not proof,
and these are real people's public results, so the notes describe the pattern without
pointing at anyone. The site carries the same short note.

**Nothing in the dataset was changed because of this.** There's no lap-by-lap timing
data to confirm any of it directly, and editing a real person's recorded race result
on the strength of an inference (even a fairly strong one) isn't something this
project should do unilaterally. If it matters, that's a conversation for whoever
holds the original race-day timing records, not something to resolve by rewriting
the spreadsheet.

## Output
`triathlon_clean.csv` — 24 columns, tidy one-row-per-racer-result, ready for analysis/viz.
