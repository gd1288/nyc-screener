# Census ACS vacancy proxy (B25002/B25004) -- RECOMMEND

**Status: unevaluated against FHFA/ZORI** -- `app/research/evaluate_series.py` doesn't exist yet, so
no correlation/lead-lag numbers back this up. This is a qualitative recommendation only.

## What it is
Census ACS 5-year estimates publish occupancy status (B25002: occupied vs. vacant) and a vacancy
breakdown (B25004: for rent, for sale, seasonal, other) at the Census tract level, nationwide,
updated annually. From these, a for-rent vacancy proxy can be derived per tract:

```
vacancy_for_rent_pct = B25004_002E / (B25003_003E + B25004_002E)
```
(vacant-for-rent units over total rental stock -- renter-occupied plus vacant-for-rent.)

This is **not** the Census Bureau's officially published rental vacancy rate -- that figure comes
from the quarterly Housing Vacancy Survey (HVS), which only reports down to the national/state
level (Q4 2025: 7.2% national rental vacancy; Q2 2026: 7.3%). ACS tables don't carry an HVS-style
rate at tract granularity; this is a derived proxy and should be labeled as such everywhere it
surfaces (candidate JSON, any future MetricDef label, UI).

## Why it could help
No vacancy signal exists in the codebase today. `app/sources/census_acs.py` already pulls B25003
(tenure: owner/renter split) but nothing about vacancy, and `app/scoring/neighborhood.py` has no
vacancy `MetricDef`. Vacancy is one of the three example factors named directly in the
research-sources skill description ("rent growth, vacancy, interest rates").

## Fit and cost
This is the cheapest candidate of the four by a wide margin:
- Same adapter (`CensusAcs`), same `CENSUS_API_KEY`, same tract-to-NTA aggregation pattern already
  in the file -- add two or three variables to `VARS`, no new `Source` subclass, no new `kind`.
- License is already cleared (it's the Census Bureau's own API, already in use).
- Confirmed this run: B25004 variables exist in the `acs5` dataset (checked via the Census Data
  API's variable pages, e.g. `B25004_001M` under `/data/2023/acs/acs5/` and `/data/2024/acs/acs5/`),
  so tract-level 5-year vacancy data is real and current, not an `acs1`-only table.

## Caveats
- It's a proxy, not an official rate -- don't call it "vacancy rate" in any UI copy.
- Census guidance warns against aggregating 5-year ACS estimates across overlapping release years;
  use point-in-time snapshots the way `census_acs.py` already does for its 10-year comparison.
- No quantitative backtest was possible this run (see Status above).

## Recommendation
**Recommend.** Low cost, real gap filled, no new license risk, verified table availability. Good
first pick among this run's candidates precisely because it's the least architecturally disruptive.
