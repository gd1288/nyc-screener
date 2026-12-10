# FRED MORTGAGE30US (Freddie Mac 30-Year Fixed Rate Mortgage Average)

**Candidate JSON:** `research/candidates/fred-mortgage30us.json`
**Recommendation: conditional — do not implement on this memo alone**

## What it is
The standard national weekly 30-year fixed mortgage rate series, sourced from Freddie Mac,
republished via the Federal Reserve Bank of St. Louis's FRED API (free key, series history back to
1971).

## Correction — there's already a static default, not a total gap
This memo originally implied the valuation math had no mortgage-rate input at all. In fact
`app/scoring/investment.py`'s `Assumptions.interest_rate` already defaults to `0.065` and can be
overridden per-call. So this candidate isn't "the first rate feed" — it's (a) a way to keep that
default current automatically instead of someone remembering to bump a hardcoded number, and (b)
a historical weekly series a future scenario/backtest tool could use to replay past financing
conditions, which a single static default can't support.

## Evaluation
N/A — this is a financing-math input, not a geographic appreciation/rent series, so the usual
FHFA HPI / Zillow ZORI correlation check this project's eval step is meant to run doesn't apply.

## License / cost — the reason this is "conditional," not "recommend"
This is the one real caution flag from this run. FRED's own API Terms of Use and FAQ state that
redistributing a **copyrighted** series for **commercial use** requires the copyright holder's
permission, and MORTGAGE30US carries a Freddie Mac copyright notice on at least some published
snapshots ("Reprinted with permission"). Pulling the series server-side to drive this project's own
internal valuation math is a much weaker case for infringement than republishing a Freddie Mac feed
or chart as a public-facing product feature — but this run could not find explicit language
clearing that server-side/internal use, only the general "ask the copyright holder for commercial
redistribution" rule. This needs a direct read of FRED's API Terms of Use and Freddie Mac's PMMS
data-use terms (not a search-engine summary) before anyone writes the adapter, and possibly a
decision to look for a public-domain alternative rate series (e.g. a Treasury-published rate) if
Freddie Mac's terms turn out to be restrictive.

## Recommendation
Don't implement from this memo. Get an explicit license answer first (or find an alternative,
unambiguously public-domain, published mortgage/financing-rate series) — this is flagged rather
than silently dropped because the signal itself is genuinely needed by the valuation engine's own
documented invariants, not because it's a bad idea.
