# Census Housing Vacancy Survey — rental vacancy rate

**Verdict: do not recommend** · candidate file: `research/candidates/census-hvs-rental-vacancy.json`

## What it is
The Census Bureau's quarterly/annual Housing Vacancy Survey, which publishes rental and homeowner
vacancy rates for the US, regions, states, and the 75 largest Metropolitan Statistical Areas.

## Why it looked promising
`Assumptions.vacancy_pct` is hardcoded at `0.05` for every property — a real vacancy-rate feed
would, in principle, make that assumption market-aware instead of a flat guess.

## Why it doesn't clear the bar
Two independent problems, either one close to disqualifying on its own:
1. **Geography too coarse.** The finest breakdown is metro-level, and only for the 75 largest
   MSAs. One number would stand in for every NYC neighborhood in the screener — no better than the
   current flat constant in terms of differentiating NTAs from each other, which is the whole
   point of a neighborhood screener.
2. **No clean documented feed.** Unlike the other three candidates this run, searches did not turn
   up a bulk CSV or REST API for the HVS rate tables themselves — releases are published as HTML
   pages and PDF press releases. Building an adapter against that would mean parsing HTML/PDF on
   every refresh, which is a materially worse integration path than this project's existing
   sources (Socrata APIs, Census ACS API, Zillow bulk CSVs, FHFA bulk CSV) and cuts against the
   stated preference for documented APIs/bulk downloads over scraping.

## Evaluation
Not evaluated quantitatively — rejected on coverage/access grounds before it would be worth the
effort of a correlation check.

## Recommendation
Do not implement. If a real per-neighborhood vacancy signal is wanted later, the better next move
is a targeted search for (a) NYC's own Housing and Vacancy Survey (NYCHVS, run by HPD/Census every
few years at a finer NYC-specific geography), or (b) an ACS-based vacancy-status table at the tract
level via the Census API already used in `census_acs.py` — that one has a documented API this
project already calls. Neither was chased down this run; it would need its own, separate search
budget.
