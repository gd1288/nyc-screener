# FRED MORTGAGE30US -- recommend (as a model-input fix, not a neighborhood metric)

**What it is.** FRED series `MORTGAGE30US`: Freddie Mac's weekly national average 30-year fixed
mortgage rate, distributed through the St. Louis Fed's FRED API, free back to 1971.
https://fred.stlouisfed.org/series/MORTGAGE30US

**Why it could help.** `backend/app/scoring/investment.py:21` defines
`Assumptions.interest_rate: float = 0.065` as a hardcoded default that every IRR/cash-flow
projection in the investment model uses unless a caller overrides it. That number doesn't move with
actual market conditions -- right now the app always assumes a static 6.5% mortgage rate, whatever
today's rate actually is. A free, well-documented, long-running national series is a direct fix.

**Caveats.**
- It's national-only -- FRED has no county/metro breakdown for `MORTGAGE30US`, so this doesn't add
  neighborhood granularity, it only keeps one global assumption current.
- The documented, ToS-sanctioned route requires a free FRED account and registered API key. That's
  the same credential pattern this project already has for `rentcast_api_key` (Settings/.env), so
  it's not a new category of friction, just one more key to provision. A keyless CSV endpoint
  (`fredgraph.csv?id=MORTGAGE30US`, the link behind each series page's own "Download Data" button)
  was reported by an unverified third-party source; its standing for a recurring scheduled pull
  (versus an occasional manual download) wasn't confirmed, so the registered-key API is the safer
  route for an automated adapter, not the keyless CSV link.
- It doesn't fit the existing `neighborhood`-kind adapter contract (`write_metrics` is keyed by NTA);
  this would need either a small new source kind that updates a settings/config value, or a
  scheduled job refreshing `Assumptions.interest_rate`'s default directly. That integration point is
  a product decision, not something to guess at from a research pass.

**Evaluation.** Not run against FHFA HPI/ZORI -- this isn't a growth-score input, so that
correlation test doesn't apply here.

**Recommendation.** Recommend as a correctness fix to the investment math. The registration
requirement follows a pattern this project already has infrastructure for, so it isn't a blocker --
the open question is the integration point (new source kind vs. a settings-refresh job), which is
flagged for a human decision before implementation (this skill proposes, it doesn't implement).
