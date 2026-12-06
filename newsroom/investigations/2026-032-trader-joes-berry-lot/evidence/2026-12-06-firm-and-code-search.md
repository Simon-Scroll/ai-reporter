# openFDA firm search and code_info search — 2026-12-06

- Firm URL: https://api.fda.gov/food/enforcement.json?search=recalling_firm:%22Frutas+y+Hortalizas%22&limit=20
- Firm sha256: `1361994eb80e04c77b325c4910f0630412631f94db3d9f500be587225b321a3e`
- Code URL: https://api.fda.gov/food/enforcement.json?search=code_info:%226+051%22&limit=5
- Code response sha256: `57b1e7534d003e4246182162fd2469cdf038de39405056f44fc006715e5496da`
- Retrieved: 2026-12-06
- Locator: firm meta.results.total 5, last_updated 2026-11-25; code search HTTP 404, error.code NOT_FOUND, message "No matches found!"

Excerpt: The five firm rows are H-0223-2027, H-0224-2027, H-0225-2027, H-1181-2026 (event 99373, report date 20260722, "Lot 6040 01 Best by Date Feb 09 2028"), and H-1380-2026 (event 99831, report date 20260923, Organic Triple Berry Blend, "Lot 6 040 01-6 Best by Date Feb 09 2028"). None of the five code_info fields contains 6 051. The code_info query for 6 051 returned no matches.

Use: No later enforcement row puts lot 6 051 on the Trader Joe's UPC. H-1380-2026 is an earlier triple-berry row. Its spaced code is not treated as a second finding. The September shopper page prints 6040 01-6, and the July pages already print 60401 and "Lot 6040 01" for a blueberry lot.
