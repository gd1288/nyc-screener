# EPA National Walkability Index -- conditional, right pillar but wrong kind of signal for this run

**What it is.** EPA's Smart Location Database / National Walkability Index: a composite walkability
score per census block group (intersection density, transit proximity, land-use mix, jobs/housing
mix), covering every block group in the 50 states + DC. Free static CSV/ZIP download, no login.
Current published version: Smart Location Database v3 (2021).
https://www.epa.gov/smartgrowth/national-walkability-index-user-guide-and-methodology

**Why it could help.** It's a genuinely new, free, national, fine-grained (block-group level, finer
than tract) livability signal with no overlap in the current pipeline -- it's adjacent to but
distinct from `subway_access` (transit.py) and the crime/liquor-license/floodplain livability
metrics in `livability.py`.

**Why it's a weaker fit for this run specifically.** This search was primarily aimed at
growth/appreciation predictors that can be backtested against FHFA HPI growth and Zillow ZORI (per
the research-sources skill's evaluation step). The Walkability Index is a point-in-time
characteristic, not a time series -- there's one value per block group per multi-year release, so
there's no growth/lead-lag relationship to test, and "no measurable correlation with appreciation
growth" would be the wrong bar to judge it against. A fair evaluation of this candidate would be a
cross-sectional correlation against current price/rent *levels*, which wasn't run here and is a
different kind of evaluation than this skill's default procedure describes.

**Evaluation.** Not run; not applicable as a growth-series correlation. No history/versioning
cadence to speak of (infrequent full-dataset revisions, not a tracked trend).

**Recommendation.** Conditional -- legitimate candidate, but for the livability/amenity pillar
specifically, not as a growth-score predictor. Worth a dedicated pass when that pillar's coverage is
being expanded, with a cross-sectional (not lead-lag) evaluation method.
