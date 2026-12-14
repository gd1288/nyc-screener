# FHFA developmental tract/ZIP house price indexes

**Candidate file:** `research/candidates/fhfa-tract-hpi.json`
**Recommendation:** Don't recommend (for now)

## What it is

FHFA publishes "developmental"/"experimental" annual house price appreciation indexes at census
tract (2010 geography) and 5-digit ZIP granularity, nationwide, built from repeat sales of homes
financed with conforming (Fannie Mae/Freddie Mac-eligible) purchase mortgages. Free static
CSV/Excel download, no key, no login. This is distinct from FHFA's official quarterly state/MSA
HPI, which is far too coarse to be useful here (all five NYC boroughs are one metro area).

## Why it looked interesting

The project's own backtest (`backend/app/scoring/backtest.py`) tests whether the Growth Score's
price pillars predict future appreciation, using Zillow ZHVI history as its only ground truth. A
second, independent, tract-level national series looked like a natural cross-check, and tract
granularity would join cleanly to NTAs using the same tract-relationship-file machinery
`census_acs.py` already has for Census ACS. It also looked attractive for the project's stated
goal of generalizing beyond NYC to any US neighborhood, since it's nationwide at a fine grain.

## Why it doesn't clear the bar right now

1. **Coverage mismatch for NYC condos.** FHFA's index only uses conforming-loan purchase
   transactions. NYC condos frequently exceed conforming loan limits (jumbo financing is the norm
   in much of Manhattan/Brooklyn) and co-ops are excluded entirely. The series this project most
   needs to validate against is exactly the slice FHFA's methodology underrepresents.
2. **No evaluation tooling exists yet.** The procedure calls for running candidates through
   `app/research/evaluate_series.py` (correlation/lead-lag vs. FHFA HPI and Zillow ZORI) before
   recommending — that file doesn't exist in this repo. Without it, "add a cross-check source" is
   speculative; there's no mechanism yet to show it actually adds signal over Zillow ZHVI.
3. **Lower frequency than what's already in place.** Annual vs. Zillow's monthly ZHVI/ZORI — a
   downgrade in temporal resolution for the NYC neighborhoods the project already covers well.
4. **Could not verify current vintage or confirm license from primary source.**
   `www.fhfa.gov` was unreachable from this research session's network. A data.gov catalog entry
   lists CC0 1.0 for "FHFA House Price Index," but a differently-named catalog entry for what
   looks like the same data says "no license provided" — probably fine (US federal agency data is
   usually public domain) but not confirmed directly against FHFA's own Terms of Use page, and the
   exact current end-year of the tract/ZIP files wasn't confirmed either.

## Recommendation

Don't implement now. Its only real value here is as a cross-check on data the project already
has, and the project doesn't yet have the tooling to make that cross-check meaningful, while the
coverage gap (conforming-loan-only, no co-ops) is a particularly bad fit for NYC condos
specifically. Worth revisiting if: (a) `evaluate_series.py` gets built and a real correlation run
becomes possible, or (b) the project's "any US neighborhood" expansion reaches markets where
conforming loans dominate and Zillow's ZIP coverage is thin.
