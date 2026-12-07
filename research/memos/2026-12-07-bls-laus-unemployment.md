# BLS LAUS county unemployment rate -- RECOMMEND WITH CAVEAT

**Status: unevaluated** -- `app/research/evaluate_series.py` doesn't exist yet, so no correlation
numbers back this up.

## What it is
BLS's Local Area Unemployment Statistics program publishes monthly and annual-average unemployment
rates by county, nationwide, back to roughly 1990 depending on the area. A free API v2 key (email +
org name, arrives by email, no account login) raises the limit from 25 to 500 queries/day; the
unregistered tier works fine too for this project's periodic refresh cadence.

## Why it could help
No labor-market signal exists anywhere in the codebase today -- `income_cagr_10y` (from
`census_acs.py`) is the closest thing, but that's income growth, not employment. Unemployment is a
standard, well-understood demand-side indicator for housing markets generally, and it's genuinely
national, which fits this project's stated goal of generalizing beyond NYC.

## The catch: geographic granularity, right now
County is the finest level LAUS publishes unemployment at. NYC has exactly five counties (one per
borough). As a `NeighborhoodMetric` today, this would take only five distinct values across every
neighborhood in the city -- every Brooklyn NTA would get the identical Kings County rate, every
Queens NTA the identical Queens County rate, and so on. The backend's scoring invariant
(CLAUDE.md: "every metric becomes a percentile within its comparison set") would turn that into a
near-useless signal within a single-city comparison set: most neighborhoods tie.

This metric becomes much more valuable once the project's planned area-model/CBSA migration lands
and the comparison set spans multiple metros -- county-level unemployment differentiates Phoenix
from Pittsburgh far better than it differentiates Astoria from Jackson Heights (both Queens).

## Fit and cost
- Public domain, free, well documented, long history, monthly updates.
- Fits `kind='neighborhood'` mechanically (county lookup -> all NTAs in that county get the same
  value), similar to how borough-wide signals could already be mapped if any existed.

## Recommendation
**Recommend with caveat.** Real gap, genuinely free and generalizable, but sequence it *after* the
CBSA migration rather than now -- implementing it today would add a metric that's constant across
most of the comparison set and wouldn't move any neighborhood's percentile rank meaningfully.
