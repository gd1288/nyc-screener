# FRED MORTGAGE30US (30-year fixed mortgage rate) -- HOLD, DO NOT IMPLEMENT YET

**Status: unevaluated** -- `app/research/evaluate_series.py` doesn't exist yet, and
`fred.stlouisfed.org` is not reachable from this session's sandboxed network, so nothing here was
confirmed by direct fetch. Everything below is from web-search result summaries only.

## What it is
FRED's `MORTGAGE30US` series is the weekly average 30-year fixed mortgage rate from Freddie Mac's
Primary Mortgage Market Survey (PMMS), redistributed by the St. Louis Fed, with history back to
1971. Freddie Mac changed its survey methodology on 2022-11-17 (now based on submitted loan
applications rather than a lender survey) -- pre/post-2022 values aren't directly comparable,
which matters for anything backtesting across that date.

## Why it's the most valuable candidate on paper
`app/scoring/investment.py`'s `Assumptions` dataclass hardcodes `interest_rate: float = 0.065`
(line 21) and uses it in every `monthly_payment`/`loan_balance`/projection calculation in the
investment math. This is the single clearest "an investor cares about this and it's currently a
constant, not data" gap found this run, and it's named explicitly in the research-sources skill's
own description ("rent growth, vacancy, interest rates").

## Why this is a hold, not a recommend
A search of FRED's terms-of-use summary this run surfaced language describing permitted use as
**"non-commercial, educational, and personal use."** That's a real conflict with a project whose
own `CLAUDE.md` states a goal of "generalizing to any US neighborhood and property type" and
describes a Workbench "Approve" workflow -- language pointing toward something more than a purely
personal hobby tool. This session could not read FRED's actual terms page
(`fred.stlouisfed.org/legal/`) directly -- the host is blocked by this sandbox's network policy --
so this is reported as an unresolved flag, not a confirmed blocker or a confirmed clear.

Separately: getting a FRED API key requires creating an account at `fredaccount.stlouisfed.org`,
not just an emailed key (unlike BLS or Census) -- a heavier onboarding step worth knowing about
even if the license question resolves favorably.

As a fallback, this run also checked whether the original source -- Freddie Mac's own PMMS archive
-- has a clearer data license than FRED's redistribution. It doesn't appear to: the only explicit
terms found were for Freddie Mac's unrelated Single-Family Loan-Level Dataset, and the PMMS archive
page itself only carries a generic "don't alter this document" notice, not a data-reuse license.

## Architecture note (separate from the license question)
This is a single national time series, not a per-neighborhood metric -- it doesn't fit
`kind='neighborhood'`, which writes one percentiled `NeighborhoodMetric` row per NTA. It would need
either a small new storage mechanism (e.g. an `AppSetting` row or a new table) or to become the
`market_estimate()` input for a future valuation `FactorDef`'s interest-rate input, per the backend
`CLAUDE.md`'s valuation invariants (P10/P90 range, source, as-of date). That's an implementation
decision, not a blocker to research, but worth flagging before anyone starts the `add-data-source`
checklist for this one.

## Recommendation
**Hold pending verification.** Don't implement until a human (outside this sandbox, where
fred.stlouisfed.org is reachable) reads `https://fred.stlouisfed.org/legal/` and confirms whether
the non-commercial/personal/educational restriction actually applies to this project's use case. If
it does block, check whether Freddie Mac publishes PMMS history directly under clearer terms before
giving up on a live mortgage-rate input entirely.
