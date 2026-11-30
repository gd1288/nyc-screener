# BLS Local Area Unemployment Statistics (LAUS)

**Verdict: conditionally recommend**

## What it is
Monthly unemployment rate and labor force size by county and metropolitan area, from BLS's LAUS
program. A search result states coverage spans all ~3,141 US county-equivalents and 387 MSAs,
free of charge, published roughly 4-5 weeks after the reference month for substate geographies.

## Why it could help
A genuinely national economic-health signal. The project's current "local conditions" sources
(`nypd_felonies`, `liquor_licenses` in `app/sources/livability.py`) are NYC-specific by
construction and won't generalize to other US metros -- LAUS would be a reasonable fit for a
"local economy" pillar in the Growth Score once the project moves beyond NYC.

## Evaluation
- **Access**: a third-party scraper vendor's page (not BLS's own documentation) claims the BLS
  public API can be used for this without registration or a key. BLS's actual v2 API rate limits
  with vs. without a free key, and how many series can be batched per request, were **not
  confirmed** from anything retrieved this run.
- **Signal quality, qualitatively**: unemployment is widely understood as a lagging or at best
  coincident indicator for housing-price appreciation, not a strong leading one -- this is a
  judgment call, not something `evaluate_series.py` confirmed (it doesn't exist yet).

## Recommendation
Reasonable secondary signal, not a priority over FHFA HPI. Worth implementing once there's a
concrete "local economy" pillar to feed, and once the actual API key/rate-limit situation is
confirmed directly against BLS's current API docs (not the third-party claim this pass relied on).
