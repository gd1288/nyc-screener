# FEMA National Risk Index (NRI)

**Recommendation: recommend with caveats — verify license before implementing**

## What it is
FEMA's composite risk index: Expected Annual Loss, Social Vulnerability, and Community
Resilience scores, broken out by 18 natural-hazard types (riverine/coastal flood, hurricane,
wildfire, winter weather, heat wave, tornado, earthquake, and more), published at county and
census-tract granularity as bulk CSV/shapefile/geodatabase downloads. No API; no login wall found
for the downloads. Not a time series — it's a versioned, point-in-time index (most recent major
release found this run: January 2025), so there's no multi-year trend to backtest the way
`backtest.py` does for Zillow/DOF appreciation.

data.gov lists its license as the standard US-government-works designation (public domain-style),
and FEMA's disclaimer page only asks for attribution, not a commercial-use restriction. **However,
FEMA's own FAQ has a direct "can this be used commercially" entry that this session could not open
— `hazards.fema.gov` isn't on this container's network allowlist.** Treat the license as
provisionally fine but re-verify that FAQ answer directly before writing an adapter.

## Why it could help
The screener's only climate-risk signal today is `FutureFloodplain` (2050s flood projection),
feeding `flood_risk_penalty` in the Growth Score. That's a reasonable single-hazard proxy for New
York City, but `CLAUDE.md` states this project's explicit goal is "generalizing to any US
neighborhood and property type." A flood-only penalty is close to meaningless for, say, a
California wildfire corridor or a Gulf Coast hurricane zone. NRI is the natural fit for a
multi-hazard penalty that would actually mean something once the screener covers other metros.

## Evaluation
No quantitative correlation run — a single point-in-time index has nothing to correlate against
in `backtest.py`'s framework, and `app/research/evaluate_series.py` doesn't exist in this repo yet
(Phase 4, per the research-sources skill). This is a structural/coverage evaluation, not a
predictive one: does it measure something the app needs, that it doesn't already have? Yes, for
hazards beyond flood; no additional value for NYC flood risk specifically, which is already
covered.

## Integration cost
Moderate, not low. NRI ships keyed by census tract GEOID. `backend/app/sources/census_acs.py`
already solves the tract→NTA join (via the Socrata `hm78-6dwm` crosswalk plus a tract-relationship
file for vintage changes), so this is reusing an existing pattern rather than inventing new
geocoding — but it's still real work, unlike FRED's single scalar. For non-NYC areas (once the
area-model migration in `backend/CLAUDE.md` lands), a tract→CBSA rollup would need its own
crosswalk.

## Caveats
1. **License not fully confirmed from this session** — re-check FEMA's FAQ page directly once
   network access allows it, before building an adapter.
2. **Not a refreshed time series.** It won't slot into a weekly/monthly cron the way most sources
   do; it's closer to the yearly NTA-boundary source in spirit — pull on new FEMA releases, not on
   a tight schedule.
3. **Low marginal value for NYC today**, since flood is already covered and NYC has negligible
   wildfire/hurricane/earthquake exposure. Its payoff is mostly latent until the project expands
   past NYC.

## Recommendation
Worth a human look and worth keeping in the backlog, but the two open items (license
confirmation, and "this mostly helps a future multi-metro version of the app, not the NYC
screener as it exists today") mean it shouldn't jump ahead of lower-effort, immediately-useful
work like the FRED mortgage-rate candidate from this same run.
