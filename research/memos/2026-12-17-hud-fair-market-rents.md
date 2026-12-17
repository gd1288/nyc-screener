# HUD Fair Market Rents / SAFMR -- conditional, not recommended for NYC right now

**What it is.** HUD's administratively set rent benchmarks: Fair Market Rents (FMR) at county/metro
level, or Small Area FMRs (SAFMR) at ZIP level within metro areas, by bedroom count, updated annually
each federal fiscal year. https://www.huduser.gov/portal/datasets/fmr.html

**Why it could help, and why it's weaker than it looks.** This project already pulls Zillow ZORI
(actual market-observed asking rents) via `zillow_research.py`, which is a more direct and more
frequently updated rent signal than HUD's administratively set FMR figures. HUD's main point of
differentiation is coverage in places Zillow's ZIP-level ZORI doesn't reach well -- rural counties
and small metros -- which matters for this project's stated goal of generalizing beyond NYC, but adds
nothing for NYC today, where Zillow coverage is dense.

**Caveats.** The documented API route (huduser.gov HUD USER API) requires a free bearer token --
a login wall. There's a static SAFMR spreadsheet that may not require login, but that wasn't
independently confirmed in this pass and should be checked before relying on it. Update cadence is
annual, versus ZORI's monthly cadence.

**Evaluation.** Not run -- `evaluate_series.py` doesn't exist yet, and given the overlap with ZORI
this wasn't judged worth burning a search on the login question this run.

**Recommendation.** Conditional. Revisit specifically when (or if) this project expands coverage
into rural/small-metro US markets where Zillow's rent coverage is thin -- not before. Confirm the
SAFMR static-file login situation at that point.
