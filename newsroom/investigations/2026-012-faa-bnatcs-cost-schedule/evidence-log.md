# Evidence log

## E1 — GAO-26-107992

- URL: https://www.gao.gov/products/gao-26-107992
- PDF: https://www.gao.gov/assets/gao-26-107992.pdf
- Retrieved: 2026-09-15
- Locator: report pages i–ii, 15, 20, 23–24, 26–34.
- Excerpt: GAO reports phase 1 completion targeted for December 2028, a $10.6 billion June 2026 high-level estimate for phase-1 systems modernization, approximately $10.2 billion for phase 2 systems modernization excluding facilities, and approximately $876 million as the final negotiated price for the integrator. GAO says the phase-1 estimate omits government costs, most operations and maintenance costs, and all phase-2 costs; it also says FAA had 11,389 nonintegrated project schedules as of May 2026.
- Boundary: GAO's report is proof of what it reviewed and found, not proof that the current contract totals are comparable to its program estimates.

## E2 — FAA BNATCS fact sheet

- URL: https://www.faa.gov/newsroom/fact_sheets/BNATCS_fact_sheet.pdf
- Retrieved: 2026-09-15
- Locator: PDF pages 1–2, sections “What are we doing?”, “How is the contract structured?”, and “Where is the funding from?”
- Excerpt: FAA states that BNATCS will be delivered by the end of 2028, that a single integrator will manage the effort, and that Congress provided a $12.5 billion investment while an additional $20 billion will be needed to complete the entire program.
- Boundary: The fact sheet is an FAA summary and does not define the accounting scope of the $20 billion or disclose the detailed contract transaction basis.

## E3 — FAA FY 2025–2029 CIP

- URL: https://www.faa.gov/air_traffic/publications/cip/media/CIP-Overview-2024.pdf
- Retrieved: 2026-09-15
- Locator: PDF pages 1–2, 4, 10–13, and 16–18.
- Excerpt: FAA describes the CIP as a five-year plan for NAS capital investments and says proposed investments require lifecycle cost and schedule estimates and disclosure of interdependencies before Joint Resources Council review. The plan's roadmaps list legacy programs such as ERAM, STARS, TFMS, E-IDS, and TFDM across a 2021–2035 planning horizon.
- Boundary: This plan predates BNATCS and does not establish that its legacy programs map one-for-one to BNATCS phase 1.

## E4 — USAspending BNATCS integrator IDV

- URL: https://www.usaspending.gov/award/CONT_IDV_693KA726D00003_6920
- Retrieved: 2026-09-15
- Locator: “Dates,” “Award Amounts,” “Orders Made Under this IDV,” and “Award History” sections.
- Excerpt: The Peraton IDV has an ordering period ending December 31, 2035. USAspending reports $332,637,029.89 in combined current award amounts, $317,185,966.58 in combined obligations, and $1,752,456,094.08 in combined potential award amounts across 18 child awards. The page lists an August 26, 2026 BNATCS enterprise needs-package delivery order for $49,702,112 and a potential amount of $290,346,940.54.
- Boundary: USAspending warns that the IDV amount tab is pulled from awards referencing the IDV; potential award amounts are not obligations or proof of the negotiated integrator price.

## E5 — USAspending BNATCS enterprise needs-package order

- URL: https://www.usaspending.gov/award/CONT_AWD_693KA726F00029_6920_693KA726D00003_6920
- Retrieved: 2026-09-15
- Locator: “Dates,” “Award Amounts,” “Description,” and “Additional Information” sections.
- Excerpt: The FAA awarded Peraton delivery order 693KA726F00029 on August 26, 2026, with a current and obligated amount of $49,702,112, a current end date of January 19, 2029, and a potential award amount of $290,346,940.54. The description calls it a BNATCS enterprise needs package.
- Boundary: The page says the award has not been linked to a federal account and does not disclose the underlying needs-package scope in the public page text.

## E6 — USAspending IDV amounts, 22 November 2026

- URL: https://api.usaspending.gov/api/v2/idvs/amounts/CONT_IDV_693KA726D00003_6920/
- Retrieved: 2026-11-22
- Locator: IDV amounts object; award description and `base_and_all_options` on https://api.usaspending.gov/api/v2/awards/CONT_IDV_693KA726D00003_6920/
- Excerpt: Eighteen child awards; obligations $274,322,489.79; exercised options $289,773,553.10; base and all options $1,438,168,739.40; outlays $53,573,676.81. The parent record's base and all options is $1,500,000,000. The description says the potential value is the cumulative total of the needs packages.
- Boundary: Current rollup only. It does not store the September 15 page.

## E7 — Child-award and transaction sums, 22 November 2026

- URL: https://api.usaspending.gov/api/v2/idvs/awards/ and https://api.usaspending.gov/api/v2/transactions/
- Retrieved: 2026-11-22
- Locator: 18 child amount fields and every `federal_action_obligation` by action date.
- Excerpt: Child sums match the rollup to the cent. Transactions before 2026-09-15 sum to $275,183,854.58. Transactions on or after that date sum to −$861,364.79. Order 693KA726F00029 is now obligated at $58,568,298; its base-and-all-options value is still $290,346,940.54.
- Boundary: Transaction history used here does not include base-and-all-options changes.

## E9 — FPDS and USAspending obligation totals, 26 December 2026

- See `evidence/2026-12-26-fpds-usaspending-obligation-gap.md`
- Retrieved: 2026-12-26
- Locator: FPDS P00003 on 693KA826F00053 and P00004 on 697DCK26F00350; USAspending award and transaction records for those two orders; 18-order comparison
- Excerpt: FPDS latest totals sum to $321,696,257.12. USAspending child obligations sum to $315,144,325.12. Sixteen orders match. The two gaps are $6,444,000 and $107,932.
- Boundary: Account-obligation fields match the lower USAspending award totals. They do not match the FPDS totals.

## E10 — FPDS and USAspending obligation totals, 30 December 2026

- See `evidence/2026-12-30-fpds-usaspending-obligation-gap.md`
- Retrieved: 2026-12-30
- Locator: FPDS P00003 on 693KA826F00053 and P00004 on 697DCK26F00350; USAspending award and transaction records for those two orders; paginated 18-order comparison
- Excerpt: The December 26 hashes for the two gap orders, the IDV rollup, and the two transaction files were unchanged. FPDS latest totals still sum to $321,696,257.12. USAspending child obligations still sum to $315,144,325.12. Sixteen orders match. The two gaps remain $6,444,000 and $107,932. A third missing modification, 697DCK26F00265 P00005, is a $0 change order and does not change the dollar totals.
- Boundary: Account-funding rows on the two gap orders stop at fiscal year 2026, month 12. They are not the finding.

## E8 — GAO ceiling footnote

- URL: https://www.gao.gov/assets/gao-26-107992.pdf
- Retrieved: 2026-11-22
- Locator: printed pp. 22–23, footnote 36.
- Excerpt: Peraton integrator ceiling of $1.5 billion. FAA officials told GAO the negotiated price is approximately $876 million, more than $600 million under the ceiling, and that the savings leave room to add work without exceeding $1.5 billion.
- Boundary: GAO already states this ceiling-versus-price difference. It is context, not the finding.
