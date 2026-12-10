# HUD Fair Market Rents (FMR / Small Area FMR)

**Candidate JSON:** `research/candidates/hud-fair-market-rents.json`
**Recommendation: conditional** (downgraded from an initial "recommend" after verifying the
codebase — see correction below)

## What it is
HUD's annual estimated gross rent by bedroom count, published per county/metro (and, for many
large metros including NYC, at ZIP-code "Small Area FMR" granularity). Free, public, documented at
https://www.huduser.gov/portal/datasets/fmr.html; HUD advertises an API as well as spreadsheet
downloads.

## Correction — this project already has a rent series
This memo originally claimed "no rent series at all" exists in the project. That was wrong:
`backend/app/sources/zillow_research.py` already pulls Zillow's ZORI rent index by ZIP (free
Zillow Research CSV, not scraped) and computes `zori_rent`, `zori_cagr_3y`, and
`gross_rent_yield` as NeighborhoodMetric fields. So HUD FMR is not filling a missing capability.

## Why it could still help
Its real incremental value is narrower than first described:
- **Bedroom-count granularity.** ZORI is one blended rent index per ZIP; FMR breaks rent out by
  0-4+ bedroom unit size, which a unit-mix-aware yield calculation could use that ZORI alone can't.
- **An independent, federally-sourced cross-check.** ZORI is Zillow's private index; FMR comes from
  HUD's own administrative rent-survey methodology. Having both lets a future valuation check flag
  cases where they diverge sharply, rather than trusting a single private index.

Both of those are real but smaller than "fills a missing signal," hence the downgrade to
`conditional`.

## Evaluation
Not run quantitatively (no `evaluate_series.py` yet). Also: FMR is annual, which is coarser than
the FHFA/ZORI quarterly-or-better cadence the eval script is meant to compare against — a
year-over-year FMR change is still a meaningful signal, just a slower-moving one than the other
candidates here.

## License / cost
Clean — HUD/federal, public domain, no login for the documentation/spreadsheet downloads. The API
itself wasn't fully pinned down this run (exact base URL and whether a free token is required);
that's a short confirm, not a blocker, since the spreadsheet fallback is unambiguously free and
accessible either way.

## Recommendation
Conditional. This is an incremental refinement to an existing rent signal (bedroom-count detail,
a second independent benchmark), not a new capability — worth it only if someone decides that's
worth a second rent-data adapter and the annual-vs-monthly cadence mismatch with ZORI. Before
implementing, decide between standard county FMR (simpler adapter) and Small Area FMR (ZIP-level,
better NYC granularity, more parsing complexity) and confirm the API details.
