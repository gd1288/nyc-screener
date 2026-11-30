# FHFA House Price Index -- Annual Local HPIs (county / ZIP5 / tract)

**Verdict: recommend**

## What it is
FHFA publishes its flagship repeat-sales HPI quarterly at national/state/MSA level, but it also
publishes a separate **annual "local HPI"** edition built from its full all-transactions dataset,
specifically to give small-area detail: county, ZIP5, and census-tract indexes. FHFA labels this
edition "experimental"/"developmental." A 2025 FAQ gives observation counts of 2,787 county
indexes, 18,956 ZIP5 indexes, and 63,779 census-tract indexes -- genuinely national, with
sub-metro variance.

## Why it could help
`backend/app/scoring/backtest.py` validates the Growth Score today by pulling Zillow ZHVI history
per NTA (via `zillow_research.py`'s sale-weighted ZIP-to-NTA mapping) and checking whether the
price pillars (valuation gap, momentum) predict 10-year forward appreciation. That works in NYC
because Zillow's ZHVI coverage is dense here, but per CLAUDE.md's "generalizing to any US
neighborhood" goal, Zillow's ZIP coverage thins out fast in smaller markets. The FHFA tract/ZIP
file is the one truly national series with real sub-metro geographic variance, which is what the
backtest actually needs to generalize. **Important correction from an earlier draft of this
candidate:** the MSA-level file is the wrong level to pull -- it would assign every NYC
neighborhood the same value and contribute zero cross-sectional signal to a neighborhood-level
backtest. The tract file is the one worth building toward.

Treat it as a second growth-validation series alongside Zillow ZHVI, not a replacement: it's
annual (coarser than monthly ZHVI) and FHFA calls it experimental.

## Evaluation
No quantitative correlation number -- `app/research/evaluate_series.py` doesn't exist yet, so
every ranking in this research pass is qualitative, per the research-sources skill's own fallback
for that case.

- **Cost / access**: free static file download, no login or key found in anything retrieved.
- **License**: FHFA's own datasets page (per a search snippet) says the data is free and publicly
  accessible with attribution required under FHFA's API Terms of Service. FHFA separately holds
  trademarks on "FHFA House Price Index®"/"FHFA HPI®" -- fine to cite as a source, just
  don't brand a product feature with those marks.
- **Unverified** (see the candidate JSON's `unverified` list): the exact current download URL for
  the tract file (an older FAQ names `hpi_at_bdl_tract.csv` under `/hpi/download/annually/`, a
  newer FAQ instead points to the general datasets page -- confirm live before building), and how
  far back the annual local series' history goes.
- `fhfa.gov` could not be reached directly from this session (WebFetch was blocked by the
  network allowlist) -- everything above is from search-result snippets, not a page read directly.

## Recommendation
Recommend as the top candidate from this run. Before an adapter is built: (1) confirm the live
download path on `fhfa.gov/data/hpi/datasets?tab=additional-data` (needs that host allowed in
this environment's network policy, or done from a session that has it), (2) confirm the local
series' history start year, (3) decide whether tract or ZIP5 is the better match for NTA-level
granularity (tract is likely the closer analog to NYC's NTA boundaries).
