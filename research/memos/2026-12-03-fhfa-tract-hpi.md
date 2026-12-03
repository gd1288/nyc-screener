# FHFA House Price Index — census-tract developmental index

**Verdict: recommend** · candidate file: `research/candidates/fhfa-tract-hpi.json`

## What it is
FHFA's tract-level repeat-sales House Price Index (`hpi_at_bdl_tract.csv`), published annually off
the same FAQ page as FHFA's county/CBSA/ZIP HPI products. Index level (base year = 100) plus
already-computed annual appreciation, built from mortgages sold to or guaranteed by Fannie
Mae/Freddie Mac.

## Why it could help
The project's only home-value appreciation series today is Zillow ZHVI (`zillow_research.py`),
which is ZIP-level and has to be apportioned down to NTAs by weighting against DOF sale counts —
an approximation, and one that only works where the project already has NYC condo sales loaded.
FHFA's tract HPI is:
- **Finer-grained** than ZIP (census tract vs. ZIP code), so it should map to NTAs more directly
  (NTA boundaries are built from tracts) than ZIP-to-NTA weighting ever can.
- **National**, which matters directly for this project's stated goal of generalizing beyond NYC
  to any US neighborhood — this is arguably the single most "ready to go national" candidate
  available, since it needs no NYC-specific apportionment logic at all.
- The project's own evaluation methodology (per `research-sources` skill step 4) already names
  FHFA tract HPI growth as one of the two benchmark series a new candidate should be checked
  against — meaning the backtest is effectively already assuming this series exists or should.

## Evaluation
No quantitative correlation run — `app/research/evaluate_series.py` doesn't exist yet (Phase 4 not
built), so this is a qualitative read only, per the skill's own fallback. Qualitatively: tract-level
repeat-sales HPI is a well-established, academically-used methodology (it's the same family of
index as the national/CBSA FHFA HPI widely cited in industry), and tract → NTA crosswalk logic
already exists in this codebase (`census_acs.py`'s `tract_to_nta` lookup and 2010→2020
`tract2010_to_nta` relationship-file logic), so reuse is straightforward.

## Caveats before implementing
- Didn't confirm the exact column names or starting year of the *current* `hpi_at_bdl_tract.csv`
  file directly (this research session couldn't reach `fhfa.gov` over HTTP to fetch it — see the
  mortgage-rate memo for the same network restriction). A related FHFA working-paper tract dataset
  covers 1989–2021, but that may not be the same operational CSV; verify on first ingestion attempt.
- **Verify NYC tract coverage on first ingestion.** The index is built from repeat sales on
  Fannie Mae/Freddie Mac conforming loans. Manhattan has a disproportionate share of jumbo-loan,
  all-cash, and co-op transactions, none of which enter that pool — so some NYC tracts could be
  thin or suppressed in the file even though national coverage is strong overall. This is exactly
  the use case (NYC condos) the project cares about most, so check actual NYC tract row counts
  before leaning on this as a backtest benchmark for this city specifically.
- Would need a decision on whether this *replaces* ZHVI in the Growth Score / backtest, or runs
  alongside it as a second signal — recommend starting as a second signal so the backtest can show
  which one actually predicts better, rather than swapping blind.

## Recommendation
Build this one first of the four candidates from this run. It is the best architectural fit
(slots into the existing per-NTA `neighborhood` Source pattern with no new plumbing), the best
license/cost profile (free government CSV, no key), and the most directly useful to the project's
national-generalization goal.
