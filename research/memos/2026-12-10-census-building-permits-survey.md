# Census Bureau Building Permits Survey (BPS)

**Candidate JSON:** `research/candidates/census-building-permits-survey.json`
**Recommendation: conditional** (downgraded from an initial "recommend" after verifying the
codebase — see correction below)

## What it is
Census Bureau's monthly survey of new residential construction permits, by county and
permit-issuing place, covering unit counts and construction valuation. Free bulk download / query
builder at https://www.census.gov/construction/bps/, no login.

## Correction — NYC already has a real permits signal
This memo originally framed BPS as capturing "actual permits being pulled" where the existing
`rezonings` source only captures planned/potential supply. That undersold what's already there:
`app/sources/development.py`'s `housing_database` adapter (NYC DCP Housing Database) already
tracks filed/approved/**permitted** units by NTA — NYC already has an actual-permit-pipeline
signal, not just a rezonings one.

## Why it could still help
BPS's real value is narrower: it's the only free, national substitute for a DCP-style permit feed
for any US county that *isn't* NYC. That only matters once/if this project actually expands to a
second metro — for NYC alone, it would likely duplicate `housing_database` at coarser (county, not
NTA) granularity.

## Evaluation
Not run quantitatively (no `evaluate_series.py` yet).

## License / cost
Clean — Census Bureau, public domain, free. No API with stable documented query parameters was
confirmed this run; the access pattern looks like bulk flat files / a web query-builder rather than
a REST endpoint, closer to `dof_sales.py`'s pattern than `rentcast.py`'s.

## Caveats
Granularity is county / permit-issuing place — coarser than NTA, and would duplicate
`housing_database`'s existing NYC permit coverage at that coarser grain. Only a clear win for a
*new* metro the project expands into, which would otherwise have zero supply-side signal.

## Recommendation
Conditional — low priority unless/until the project is actually about to add a second US metro.
If/when that happens, implementation would need someone to find the stable machine-readable
download format (county monthly files) before committing to an adapter design — this run confirmed
the data exists and is free, not the exact file layout.
