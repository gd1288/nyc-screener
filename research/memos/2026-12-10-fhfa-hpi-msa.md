# FHFA House Price Index (MSA level)

**Candidate JSON:** `research/candidates/fhfa-hpi-msa.json`
**Recommendation: recommend**

## What it is
FHFA (Federal Housing Finance Agency) publishes a repeat-sales house price index — purchase-only
for the 100 largest metros, all-transactions (longer history, includes refinance appraisals) for a
broader set, plus state and national aggregates. Quarterly, free bulk CSV/JSON/XML/SQL download at
https://www.fhfa.gov/data/hpi/datasets, no login, no API key.

## Why it could help
This project's own `research-sources` skill names FHFA HPI as *the* intended backtest target —
"does the Growth Score predict future appreciation" is meant to be checked against FHFA HPI (and
Zillow ZORI) growth. Right now that series isn't itself a pipeline input; it would only show up
later, inside an eval script that doesn't exist yet. Pulling it in as a real `NeighborhoodMetric`
source would let:
- The Growth Score use actual recent appreciation as one of its own percentile inputs, not just
  a thing it's graded against after the fact.
- Any new US metro added under the generalize-beyond-NYC goal get a real appreciation signal
  immediately, instead of depending on a NYC-specific feed like `dof_condo_sales`.

## Evaluation
No quantitative correlation run — `backend/app/research/evaluate_series.py` (the Phase 4 tool
`research-sources` SKILL.md calls for) doesn't exist in this repo yet. Qualitatively this is about
as strong a candidate as exists: it's the field's standard long-running repeat-sales appreciation
benchmark, used precisely because it correlates well with "future appreciation" by construction.

## License / cost
Clean. US federal agency, public-domain-style bulk download, no account, no rate limit, no
commercial-use carve-out found. The best license posture of the five candidates evaluated this run.

## Caveats
- Confirmed granularity this run: metro/CBSA, state, national. This project's own
  `research-sources` SKILL.md (step 4) separately refers to "FHFA tract HPI growth" as an eval
  benchmark — implying FHFA also publishes tract- and/or ZIP-level annual indexes beyond what this
  run confirmed directly. That's not independently verified here (fhfa.gov could not be reached
  directly from this session — a WebFetch attempt failed because the host isn't in the session's
  allowed network list — so this is from search-engine summaries only). If tract/ZIP data is real,
  the intra-NYC-differentiation caveat below is much weaker than it looks; if it isn't, MSA-level
  data mostly helps the generalize-to-any-metro goal rather than NYC neighborhood ranking.
- The exact MSA/tract CSV filenames on the datasets page weren't pinned down first-hand — whoever
  implements this must read https://www.fhfa.gov/data/hpi/datasets directly rather than assume a
  filename from this memo.
- One source found this run said FHFA's API carries an attribution requirement; not independently
  confirmed on fhfa.gov. Treat the license as "free, attribution likely required," not as fully
  unrestricted.

## Recommendation
Recommend implementing via `add-data-source`, kind=`neighborhood`, no API key/budget plumbing
needed (unlike `rentcast.py`) — but confirm granularity and exact file layout directly on
fhfa.gov before committing to an adapter design.
