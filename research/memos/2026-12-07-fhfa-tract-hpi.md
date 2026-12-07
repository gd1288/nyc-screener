# FHFA tract-level House Price Index -- RECOMMEND WITH CAVEAT

**Status: unevaluated against ZORI/itself** -- `app/research/evaluate_series.py` doesn't exist yet,
and `www.fhfa.gov` is not reachable from this session's sandboxed network, so no numbers back this
up. This is a qualitative recommendation based on documentation found via web search only.

## What it is
FHFA publishes a repeat-sales house price index at the Census tract level, annually, nationwide
(`hpi_at_bdl_tract.csv` under FHFA's "HPI at other geographic levels" downloads). The same series
underlies FHFA Working Paper 21-01, which describes a balanced panel of 63,122 tracts from
1989-2021 using 2010 tract definitions. FHFA's own FAQ classifies tract-level HPI as
"experimental/developmental," not a flagship release.

**Unverified this run:** whether the currently downloadable file extends past 2021 (continuously
updated) or is a static copy of the WP21-01 research panel. The FHFA host could not be reached from
this sandbox to check the file directly -- someone should open
`https://www.fhfa.gov/hpi/download/annually/hpi_at_bdl_tract.csv` from outside this environment and
confirm the latest year before committing to implement.

## Why it matters more than it looks
The research-sources skill's own evaluation step (step 4) says to score every future candidate by
correlating it against "FHFA tract HPI growth and Zillow ZORI" -- but nothing in `app/sources/`
currently ingests FHFA data. That benchmark is assumed to exist but isn't built. Ingesting this
series would be the thing that makes `app/scoring/backtest.py`'s "does the score predict future
appreciation" question answerable with an *independent* ground truth, rather than circularly
checking the Growth Score against the same Zillow ZHVI / DOF repeat-sales numbers that feed it.

## Fit and cost
- Free, static annual CSV, no API key, no rate limit.
- Tract-level, nationwide -- fits the project's stated US-wide goal, unlike the NYC-only DOF sales
  data.
- WP21-01 uses 2010 tract definitions; `app/sources/census_acs.py` already has a
  `tract2010_to_nta` crosswalk helper for exactly this case, so the tract-to-NTA aggregation
  machinery already exists in the codebase.
- License: US federal agency output, generally public domain like the other government sources
  already in this project (DOF, Census, NYPD) -- but this is inferred from the agency's category,
  not confirmed from FHFA's current terms page, which this session could not reach.

## Where it should NOT go
Don't add it as another Growth Score input alongside `condo_repeat_sales_cagr` (DOF) and
`zhvi_cagr_5y`/`zhvi_cagr_10y` (Zillow) -- that would be redundant appreciation signal. Its value is
as the backtest's independent target series, not a third price-growth pillar metric.

## Recommendation
**Recommend with caveat.** Highest strategic value of this run's four candidates, but confirm the
file's current vintage (post-2021 data or not) from outside this sandbox before implementing --
if it turns out to be frozen at 2021, it's still useful as a one-time historical backtest baseline,
just not a source that benefits from `sources.yaml`'s normal refresh cadence.
