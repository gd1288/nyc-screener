# FRED MORTGAGE30US — 30-Year Fixed Rate Mortgage Average

**Verdict: weak recommend, pending a license check** · candidate file:
`research/candidates/fred-mortgage30us.json`

## What it is
A weekly national average 30-year fixed mortgage rate (Freddie Mac PMMS, redistributed by FRED/St.
Louis Fed), available via FRED's documented REST API with a free registered key.

## Why it could help
`Assumptions.interest_rate` in `backend/app/scoring/investment.py` is a hardcoded `0.065` — every
property's financed cash-flow projection uses that same number regardless of when the user is
actually looking at it or what rates have actually done. A live-updating national rate is a
meaningfully better default than a constant that will silently go stale as the rate environment
moves, with no code change required to notice.

## Evaluation
No correlation evaluation applies here — this isn't a neighborhood growth predictor, it's an input
to the cash-flow/financing math itself, so the skill's FHFA/ZORI correlation check isn't the right
test. The real question is "is this number trustworthy and current," and the answer is yes: it's
the standard, widely-cited reference rate for this purpose (used throughout mortgage/real-estate
industry reporting).

## Caveats before implementing
- **Architecture gap, not a small one.** Every existing adapter in `app/sources/` is `kind =
  "neighborhood"`, `"sales"`, `"listings"`, `"boundaries"`, or `"sold_check"`, all of which write
  rows tied to an NTA or a listing. This series is a single national scalar with no `nta_code` to
  key on — `write_metrics()` can't take it as-is. Implementing this means first deciding where a
  macro/global assumption like this lives (a new tiny table, a settings value refreshed on a
  schedule, or a new `Source.kind` altogether) — that's a real design decision, not just "write
  a new adapter file."
- **License not actually verified — treat as an open question, not a cleared check.** This
  research session's network could not resolve `fred.stlouisfed.org` (blocked by this sandbox's
  network allowlist, not a FRED-side problem), so the terms-of-use and 1971-start-date claims
  above come from search-result summaries only, not a direct read of FRED's own pages. This
  series is specifically a Freddie Mac PMMS product mirrored by FRED, not a plain government
  statistic, so it may carry its own reprint/redistribution terms distinct from FRED's generic
  terms of use. Re-confirm both FRED's terms and Freddie Mac's PMMS reprint terms before shipping
  anything derived from this series in the product — this is why the verdict is "weak recommend,"
  not a full recommend.
- Same mortgage-rate-plumbing decision would also benefit `rent_growth` and `vacancy_pct` if either
  of those candidates (see the other two memos from this run) is ever picked up, so it's worth
  designing that mechanism once, not three times.

## Recommendation
Recommend, but treat it as "approved pending a small design decision" rather than a drop-in
`add-data-source` task — flag the macro-assumption storage question to whoever picks this up.
