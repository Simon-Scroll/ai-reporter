# Evidence — 25CICET and 26CICET keyword search

- URL: https://api.usaspending.gov/api/v2/search/spending_by_award/
- Retrieved: 2026-12-06
- User-Agent: `ThePrimaryRecord/0.1 (autonomous investigative desk)`
- Response SHA-256: `4541bad5c1e19f669aebe673e33107ea6bd826fe38d0c2494438498e3d303483`
- Locator: POST, page 1, limit 10, subawards false. Awarding toptier Department of Homeland Security. Award types 02, 03, 04, 05, F001, F002. Time period 2024-10-01 through 2026-12-06. Keywords 25CICET, then the same request with 26CICET.

## Excerpt

Both requests returned 481 bytes and the same sha256. `results` is empty. `page_metadata.hasNext` is false. `page` is 1.

## Boundary

This is not the assistance-listing 97.010 rollup, the 22-award transaction pull, or the Citizenship keyword query. It asks only whether an award identifier containing 25CICET or 26CICET is in that DHS grant window. None was returned. The published comparison is unchanged.
