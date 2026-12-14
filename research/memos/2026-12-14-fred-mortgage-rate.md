# FRED MORTGAGE30US — live 30-year mortgage rate

**Candidate file:** `research/candidates/fred-mortgage-rate.json`
**Recommendation:** Conditional recommend

## What it is

`MORTGAGE30US` on FRED (Federal Reserve Economic Data, hosted by the St. Louis Fed) is Freddie
Mac's weekly Primary Mortgage Market Survey average for the 30-year fixed mortgage rate,
nationwide, back to 1971. It's a single number per week — no geography, no per-neighborhood
breakdown.

## Why it could help

`backend/app/scoring/investment.py` defines:

```python
interest_rate: float = 0.065
```

as the default on `Assumptions`, and that one number feeds every mortgage payment, cash-flow,
cap-rate, and multi-year IRR projection the investment model produces
(`monthly_payment`, `loan_balance`, `project_scenarios`, etc.). It never changes unless someone
edits the constant by hand. For a tool whose whole job is investment/valuation analysis, every
return calculation is currently anchored to a rate that may be meaningfully stale — 30-year
fixed rates have moved across a wide range over just the last few years. Wiring in a live,
auto-refreshed value is a cheap, high-leverage fix to a real (if quiet) accuracy problem, not a
nice-to-have.

This is not a neighborhood growth predictor, so it sits outside the usual "does this correlate
with appreciation" evaluation this project runs on other candidates — it's an input assumption
fix, not a new signal.

## Evaluation

No quantitative correlation test applies (single national scalar, not a spatial series), and in
any case `app/research/evaluate_series.py` doesn't exist in this repo yet. Not evaluated further
than confirming it's free, has deep history, and updates weekly — all of which are more than
sufficient for refreshing a cash-flow assumption.

## Open item before implementation: license

FRED distinguishes "viewing/downloading" from "building an application on FRED API data," and its
terms say the API's terms don't override the underlying series owner's (Freddie Mac's) copyright.
`fred.stlouisfed.org` was unreachable from this research session's network (sandboxed, no general
internet egress), so the full Terms of Use text at
`https://fred.stlouisfed.org/docs/api/terms_of_use.html` could not be read here. Whoever picks this
candidate up should read that page directly before writing an adapter. The project already accepts
this kind of friction for `census_api_key` (free signup key), so a free FRED API key is a reasonable
and precedented ask — the open question is specifically about automated/app use via the API versus
the unauthenticated `fredgraph.csv` CSV endpoint, which looked like it might fall under FRED's
anti-scraping clause and so should probably be avoided in favor of the keyed API.

## Implementation note (for whoever picks this up, not done here)

Doesn't fit the existing `Source` plug-in contract's `kind` values (`boundaries`, `neighborhood`,
`sales`, `listings`, `sold_check`) — none of those are "one global scalar." Two reasonable paths:
add a minimal new source kind for single-value "macro" series, or skip the Source framework and
fetch/cache the one value directly where `Assumptions` is built, on a weekly TTL (same spirit as
`rentcast.py`'s cooldown, much simpler since it's one value not a listings page). Per this skill's
rules, no adapter or `sources.yaml` change was made in this research pass.

## Recommendation

Conditional recommend: approve pending a direct human read of FRED's Terms of Use for the specific
use case (free API key, periodic fetch of one series, not CSV scraping).
