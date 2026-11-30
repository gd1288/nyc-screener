# Census Bureau Building Permits Survey (BPS)

**Verdict: do not recommend**

## What it is
Count and dollar valuation of new residential building permits issued, collected monthly from
nearly 20,000 permit-issuing jurisdictions, rolled up to national/state/CBSA/county/place.

## Why it looked promising
National new-construction-supply data, which could complement the existing NYC-specific
development pipeline sources (`housing_database`, `rezonings` in `app/sources/development.py`)
when the project generalizes past NYC.

## Why it doesn't clear the bar
- No documented, stable **programmatic API** for county-level BPS turned up in this pass --
  access appears to be flat-file downloads plus third-party query tools (HUD's SOCDS, a Texas
  A&M mirror), not a clean REST/CSV endpoint comparable to this project's existing Socrata-based
  adapters (`app/sources/socrata.py`).
- Census changed how it imputes activity for non-reporting jurisdictions starting with the
  January 2025 data release -- a methodology break that would complicate using this in a
  multi-year backtest without extra care.
- Meaningful overlap in *purpose* (not data) with sources this project already has for NYC; the
  marginal value is specifically "this would generalize nationally," which isn't enough on its own
  given the access-method uncertainty.

## Recommendation
Don't recommend this run. Revisit only if a concrete official programmatic access path is found
(not a scraped mirror), or a future gap specifically calls for national new-construction-supply
data that `development.py`'s NYC-specific sources can't provide.
