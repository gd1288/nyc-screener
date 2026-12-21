# BLS Local Area Unemployment Statistics (LAUS), county series

**Recommendation: do not recommend (for the NYC screener as it exists today)**

## What it is
Monthly county-level labor force, employment, and unemployment-rate estimates from BLS, covering
over 7,500 areas nationally, back to roughly 1990 for most counties (general knowledge, not
independently confirmed this run). BLS data is a US-government work; believed free with a
registration-gated API, but **this session could not reach `www.bls.gov` to confirm the exact
registration requirement or rate limits** — a web search surfaced a commonly-cited no-registration
tier (~25 queries/day) and registered tier (~500/day), but that wasn't verified against BLS's own
developer documentation. Either tier would almost certainly be enough for ~5 NYC counties, but
that's an estimate, not a confirmed fact.

## Why it looked promising
An unemployment-rate trend is a textbook economic indicator for neighborhood demand, and it's
genuinely free and well-documented — on the surface a good fit for the "demographics"/economic
pillar alongside the existing Census ACS income/education/age metrics.

## Why it doesn't clear the bar here
The screener's neighborhood model ranks ~190 NYC NTAs by percentile. NYC's five boroughs *are*
its five counties, so a county-level LAUS series would assign the exact same unemployment number
to every NTA within a borough — Williamsburg and Bushwick (both Kings County) would get an
identical value, as would every NTA in Manhattan. Fed into `scoring/neighborhood.py`'s
percentile-rank machinery, this collapses to a 5-valued step function stapled onto a model built
to differentiate ~190 neighborhoods. `backend/app/sources/census_acs.py` already aggregates ACS
to the tract level specifically so it *can* differentiate at NTA granularity — LAUS can't match
that without a finer (BLS doesn't publish finer) or modeled (e.g. ACS-based disaggregation, which
would mean building something BLS doesn't provide) geography.

## Evaluation
Not run quantitatively — the granularity mismatch is a structural disqualifier before a
correlation check would even be informative; five repeated values per borough wouldn't produce a
meaningful percentile spread to correlate against anything.

## Where it would earn its keep
Once the area-model migration (`backend/CLAUDE.md`) expands the screener to metros where a county
is a meaningful sub-unit of the area being scored (most of the country outside NYC, where
counties are much smaller relative to the metro than NYC's boroughs are to NYC), county-level
LAUS becomes a reasonable resolution. Revisit then rather than now.

## Recommendation
Do not recommend for the current NYC-only deployment. Flag for reconsideration once non-NYC
metros are onboarded.
