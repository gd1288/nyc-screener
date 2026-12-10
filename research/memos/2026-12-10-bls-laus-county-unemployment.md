# BLS Local Area Unemployment Statistics (LAUS)

**Candidate JSON:** `research/candidates/bls-laus-county-unemployment.json`
**Recommendation: recommend**

## What it is
BLS's monthly county/metro unemployment rate and labor-force size. Official API at api.bls.gov
(free registration key for higher limits), plus flat time-series files at
download.bls.gov/pub/time.series/la/. Documented at https://www.bls.gov/lau/data-overview.htm.

## Why it could help
Nothing in the current source list touches employment. A tightening local labor market is a
standard leading indicator for both rent growth and price appreciation, and it's a genuinely
national, county-level, monthly-cadence series — a good complement to `census_acs.py`'s slower-
moving demographic/income data.

## Evaluation
Not run quantitatively (no `evaluate_series.py` yet).

## License / cost
Clean — BLS/federal, public domain, no commercial restriction found. Optional free API key, not a
paywall; exact daily query cap wasn't confirmed this run.

## Caveats
Like FHFA/BPS, most differentiation value is cross-metro rather than intra-NYC (the five boroughs
mostly share one metro unemployment rate, though city-level LAUS detail does exist for NYC
specifically per BLS's methodology).

## Recommendation
Recommend. Would follow `census_acs.py`'s "official stats API with free key" adapter pattern.
