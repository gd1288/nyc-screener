# HUD Fair Market Rents (FMR)

**Verdict: conditionally recommend -- access path unresolved**

## What it is
HUD's estimated gross rent (contract rent + utilities) at the 40th (or 50th, in some areas)
percentile, by bedroom count, published per county / HUD FMR area, used to set Section 8 payment
standards. Derived from ACS gross-rent data plus HUD's own adjustments -- not a primary survey.

## Why it could help
Checked for redundancy first: `backend/app/sources/census_acs.py` currently ingests tenure /
renter-share (ACS table `B25003`) but **not** gross or median rent (`B25064`/`B25058`/`B25077`),
so FMR would be a genuinely new rent benchmark, not a repackaged copy of something already
ingested. At county granularity nationwide, it directly fills the gap of benchmarking rents
outside NYC and outside RentCast's 31-request/month budget cap -- useful for the investment
yield / cap-rate assumptions the project wants to generalize past NYC.

## Evaluation
- **Coverage**: every US county and HUD-defined FMR area, per a search result describing the
  county coding scheme (2-digit state + 3-digit county + a trailing `99999`).
- **Update frequency**: annual, new fiscal-year file each October.
- **The blocking question**: HUD's current documented access path is an **API that requires free
  account registration** (`huduser.gov/hudapi/register`) -- the kind of login wall the
  research-sources skill says to avoid. Whether the per-fiscal-year bulk Excel/CSV files on the
  FMR landing page are still downloadable **without** that registration was **not confirmed** --
  `huduser.gov` was blocked by this session's network allowlist, so this is unresolved rather than
  ruled out either way.
- **License**: no commercial-use restriction found in anything retrieved; standard US government
  statistical data.

## Recommendation
Hold on implementing until someone (with `huduser.gov` reachable) checks whether a true no-login
bulk download exists on the FMR page. If yes: recommend, it's a solid, non-redundant national rent
benchmark. If the registered API turns out to be the only route: downgrade to do-not-recommend on
the login-wall rule alone, even though the underlying data looks useful. This is the one candidate
most likely to flip verdict on a single page read.
