# FRED: 30-Year Fixed Rate Mortgage Average (MORTGAGE30US)

**Recommendation: recommend with caveats — verify redistribution terms before implementing**

## What it is
A weekly national series — Freddie Mac's Primary Mortgage Market Survey (PMMS) average 30-year
fixed mortgage rate, in percent — republished through the St. Louis Fed's FRED API as series
`MORTGAGE30US`. Confirmed this run: weekly cadence (ending Thursday), and a methodology break on
2022-11-17 when Freddie Mac moved from a lender survey to an application-based methodology — any
rolling average spanning that date mixes two regimes. The commonly-cited "history back to 1971"
is from general knowledge, not independently confirmed this session; verify the earliest available
observation via the API directly.

Free. Requires a free, instant-approval API key from the St. Louis Fed — same shape of requirement
this project already accepts for Census (`CENSUS_API_KEY`) and RentCast.

## License — corrected after one more check
An earlier pass at this candidate assumed MORTGAGE30US was a public-domain federal series. It
isn't: it's Freddie Mac's own PMMS data, republished via FRED, and Freddie Mac is a
government-sponsored enterprise, not a federal agency — the public-domain-government-work
reasoning doesn't carry over automatically.

Freddie Mac's own content-use terms (`sf.freddiemac.com/general/content-terms-of-use`) say that
publishing "automatically updated data content, such as the Primary Mortgage Market Survey" does
not require prior written consent, under their Content Use Policy, with attribution and no
alteration of the content. That covers displaying the headline rate. But Freddie Mac's broader
terms elsewhere state that commercial redistribution or resale of its data, or products derived
from it, can require an executed data license agreement — and FRED's own API terms of use (a
separate question from Freddie Mac's site terms) couldn't be fetched this session because
`fred.stlouisfed.org` is outside this container's network allowlist.

**Before implementing: read FRED's API terms of use directly, and confirm "use the latest rate as
a default assumption in a property-investment tool" falls under the no-consent-needed republishing
clause rather than the redistribution-license clause.** This is a real open question, not a
formality — it's the reason this candidate moved from "recommend" to "recommend with caveats."

## Why it could still help
`backend/app/scoring/investment.py` hardcodes the financing default:

```python
interest_rate: float = 0.065
```

This is **not hidden from the user** — `frontend/src/app/listing/[id]/page.tsx` already exposes
"Mortgage rate %" as an editable field per listing (confirmed via grep this run). So the honest
framing is: the *default* the app starts every new listing with is a frozen snapshot, not that the
rate is invisible or unchangeable. Every new calculation still starts from 6.5% regardless of the
actual rate environment, and most users won't know to override it. Auto-populating the default
from the latest `MORTGAGE30US` print (or a short trailing average, to smooth weekly noise) would
make the starting point realistic without touching the existing override behavior at all.

## Evaluation
No correlation/backtest step applies: this isn't a neighborhood-growth predictor feeding the
Growth Score, it's a default-value correction to the investment math, so
`app/research/evaluate_series.py` (which doesn't exist yet in this repo) isn't the right tool.

## Integration cost
Low. One national scalar, weekly cadence, no geocoding or NTA crosswalk needed — unlike almost
every other source in `sources.yaml`. Closest existing pattern for "a single app-wide value, not a
per-neighborhood metric" is the `AppSetting` table already used by `scoring/neighborhood.py`'s
score-weight storage, not `NeighborhoodMetric`. The existing per-listing manual override is
untouched either way.

## Recommendation
Recommend with caveats. Cheapest integration of anything evaluated this run, and a real
improvement to a default that currently doesn't track the market — but resolve the Freddie
Mac/FRED redistribution-terms question (needs network access to `fred.stlouisfed.org`, which this
session didn't have) before writing the adapter.
