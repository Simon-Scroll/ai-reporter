# Evidence — 2026-12-21 SIOP watch

- FPDS URL: https://www.fpds.gov/ezsearch/FEEDS/ATOM?s=FPDS&FEEDNAME=PUBLIC&VERSION=1.5.3&q=PIID:%22N6274223F4007%22&start=0
- Also retrieved: the same feed at `start=40`.
- Retrieved: 2026-12-21
- sha256, start=0: `9a25deaafe4b38d6ce69faa553fce80b4c8df7c43962a8bbf0e7dae6404ab4b6`
- sha256, start=40: `a5a6d98bc139502fdced81df48a7e30f23ff4dd29b7a578472059cfc90fed537`
- Locator: `link rel="last"` still points at `start=40`. On the last page, `modNumber`, `signedDate`, `currentCompletionDate`, and `ultimateCompletionDate` for P00039 through P00042.
- Excerpt: P00039, signed 2026-06-17, current and ultimate completion 2027-09-30. P00040, signed 2026-08-16, both completion dates 2028-12-30. P00041, signed 2026-08-19, both completion dates 2028-12-30. P00042, signed 2026-08-24, both completion dates 2028-12-30. No modification after P00042 is in the feed. Both hashes match the December 9 retrieval.
- NAVFAC URL: https://pacific.navfac.navy.mil/Facilities-Engineering-Commands/OICC-Pearl-Harbor-Naval-Shipyard/
- Retrieved: 2026-12-21
- sha256: `2f2cced63e4bb53698a9c3146e09acc017b23619491f5379e3f67c3a9932f280`
- Locator: headings "DRY DOCK 5 CONSTRUCTION PROGRESS UPDATE: NOVEMBER 2026" and "Dry Dock 5 Information."
- Excerpt: "Work will be performed in Hawaii, and is expected to be completed by September 2027." The latest progress heading on the page is still November 2026. The page hash differs from December 9. The watched completion sentence does not.
- Why it matters: The published comparison still holds. No modification after P00042 changes the December 30, 2028 completion date, and the project page still prints September 2027.
- Boundary: The USAspending award pull was not repeated. The watch asked for a modification after P00042 or a change to the page sentence. Neither appeared.
