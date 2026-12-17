# BLS LAUS county unemployment -- recommend

**What it is.** BLS Local Area Unemployment Statistics: monthly county-level unemployment rate and
labor force, via the BLS Public Data API. https://www.bls.gov/lau/

**Key requirement at the scale this project needs.** Unregistered access (25 queries/day x 25
series/query, ~625 series/day) can't complete a national pull of the ~3,200 US counties in a
reasonable window. The free registration (email + CAPTCHA, annual renewal) raises that to 500
queries/day x 50 series/query (~25,000 series/day), which does cover a national refresh in one run.
So: free, but registration is effectively required for this project's stated US-wide goal, not
optional.

**Why it could help.** No employment/labor-market data is pulled anywhere in `backend/app` today.
`census_acs.py` covers ACS demographic and income levels, but ACS is annual and slow-moving;
unemployment is monthly and is a standard leading indicator for local housing demand -- a county
where unemployment is falling tends to see rent and price pressure build before it shows up in sales
data. This is a genuinely new signal, not a duplicate of anything already wired in.

**Caveats.** County is the finest granularity BLS publishes (some metro/city series exist too, but
nothing at tract/NTA level), and data is released with roughly a 2-month lag. Per
`backend/CLAUDE.md`'s scoring invariant ("every metric becomes a percentile within its comparison
set"), this matters more than it first looks: NYC's 5 counties map 1:1 to its 5 boroughs, so
percentiling this metric across NYC's ~190 NTAs would produce only 5 distinct values -- closer to a
borough dummy variable than a real within-city differentiator. It adds a regional-economy signal,
not a neighborhood-differentiating one, within NYC specifically -- its value as a scored input grows
as this project generalizes to other US metros where county and neighborhood boundaries interact
more usefully, or if it's surfaced as a region-level context field rather than an NTA-percentiled
score input.

**Evaluation.** Qualitative only; `evaluate_series.py` doesn't exist yet in this repo. Multi-decade
history is available for most counties, enough for a meaningful backtest once that tool exists.

**Recommendation.** Recommend. Free (with registration needed at national scale), fills a real gap
(no labor-market signal exists today), and the real limitations -- the county-level floor and the
resulting near-constant value within NYC -- are inherent properties of the data, not a flaw in
sourcing it. Worth implementing now for the US-wide case even though its within-NYC differentiating
power is weak today.
