# FRED 30-Year Fixed Rate Mortgage Average (MORTGAGE30US)

**Verdict: conditionally recommend**

## What it is
A single national weekly series: the average 30-year fixed mortgage rate, sourced by FRED from
Freddie Mac's Primary Mortgage Market Survey. Freddie Mac changed its underlying survey
methodology on 2022-11-17, so values before and after that date aren't strictly comparable (noted
in a search result, not independently verified further).

## Why it could help
Not a neighborhood metric -- it's one national number, so it doesn't fit the `NeighborhoodMetric`
pipeline the way most sources here do. Its value is as a **financing-rate input**:
`backend/app/scoring/investment.py` already has `monthly_payment`, `loan_balance`, and `irr` math
that needs a current borrowing-rate assumption, and `backend/CLAUDE.md` requires every future
`app/valuation/engine.py` `FactorDef.market_estimate()` to carry a source and as-of date -- this
would be the natural feed for the mortgage-rate one.

## Evaluation
- **Cost/access**: FRED's plain CSV graph endpoint (`fredgraph.csv?id=MORTGAGE30US`) is commonly
  used without a key for simple CSV pulls, but this was **not verified this run** -- no search
  result confirmed it directly, and I did not fetch the URL.
- **License**: not directly confirmed; FRED series are generally understood to be redistributable
  with attribution to FRED and the underlying provider (Freddie Mac here), but this project should
  confirm FRED's and Freddie Mac's current terms before relying on that.
- **History**: commonly cited as starting in 1971, not verified against a retrieved page.

## Recommendation
Low effort (one weekly value, no per-geography mapping needed) but low leverage on its own since
there's no consumer for it yet. Recommend bringing this in **alongside** the first real piece of
`app/valuation/`, not as a standalone source -- building an adapter for a single national number
with nothing downstream reading it yet doesn't earn its keep. Confirm the no-key CSV path and the
redistribution terms before implementing either way.
