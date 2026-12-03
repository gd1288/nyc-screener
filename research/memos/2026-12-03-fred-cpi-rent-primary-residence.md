# BLS CPI: Rent of Primary Residence (FRED CUSR0000SEHA)

**Verdict: weak recommend, likely redundant** · candidate file:
`research/candidates/fred-cpi-rent-primary-residence.json`

## What it is
A monthly, seasonally-adjusted BLS CPI component tracking US rent inflation, mirrored on FRED
under the same free API/key mechanism as MORTGAGE30US.

## Why it could help (and why it probably doesn't, here)
`Assumptions.rent_growth` is hardcoded at `0.03`. This series would replace that constant with a
live national figure. But the project already has a strictly better signal for the same purpose:
`zillow_research.py` computes `zori_cagr_3y` — actual observed rent growth **per NTA**, from real
market rents, already loaded into `NeighborhoodMetric`. A single national CPI rent number is
coarser information than what the screener already has, so adding it as a primary replacement
would be a step backward in granularity, not forward.

## Evaluation
No quantitative correlation run (`evaluate_series.py` doesn't exist yet). Qualitatively: this
series moves slowly and nationally (2.8–2.9% YoY per the latest observations found), so it mostly
tracks the kind of broad inflation trend the existing ZORI CAGR already reflects implicitly over
longer windows — low expected marginal value as a *replacement*.

## Caveats
- Same architecture issue as MORTGAGE30US: single national scalar, not a per-NTA metric — needs
  the same macro-assumption plumbing decision if pursued at all.
- A FRED graph page for this series carries a "data in this graph are copyrighted" note (it's a
  BLS product with its own citation requirements) — read the exact redistribution terms if this is
  ever surfaced in the product UI, not just used as an internal assumption.
- Not independently re-verified against fred.stlouisfed.org directly (same network restriction as
  the mortgage-rate candidate).

## Recommendation
Don't prioritize. Only worth revisiting as a **fallback** for neighborhoods where Zillow ZORI has
no coverage at all (e.g. very low sales-volume NTAs with no ZIP-weight data), not as a general
replacement for the per-neighborhood signal the project already has.
