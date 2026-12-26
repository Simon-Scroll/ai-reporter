# Evidence — FPDS and USAspending obligation totals, 26 December 2026

- Retrieved: 2026-12-26
- Parent IDV: 693KA726D00003, Peraton BNATCS integrator
- Boundary: FPDS `totalObligatedAmount` and USAspending `total_obligation` are both award-side obligation totals for the same delivery-order PIID. Account-side File C amounts are recorded separately and are not treated as a third definition of the FPDS total.

## IDV rollup

- URL: https://api.usaspending.gov/api/v2/idvs/amounts/CONT_IDV_693KA726D00003_6920/
- SHA-256: `7a4e9911a0b943b548656e38d7c8151678310ea7ae6fe196e7e0a2296f628ba5`
- Award record: https://api.usaspending.gov/api/v2/awards/CONT_IDV_693KA726D00003_6920/
- Award SHA-256: `f8bdca699887cdff33dbf191f38df6d7dc67afbbde2000b6d95239bbeea82d01`
- Locator: `child_award_count`, `child_award_total_obligation`, `child_award_base_and_all_options_value`, parent `base_and_all_options`
- Excerpt: 18 child awards. USAspending child obligations sum to $315,144,325.12. Combined base-and-all-options is $1,127,959,218.40. Parent ceiling remains $1,500,000,000. On 22 November 2026 the same rollup was $274,322,489.79 obligated and $1,438,168,739.40 potential.

## Order 693KA826F00053 — TDM-IP telecommunications

- FPDS ATOM: https://www.fpds.gov/ezsearch/FEEDS/ATOM?FEEDNAME=PUBLIC&q=PIID:%22693KA826F00053%22
- FPDS SHA-256: `5ed310a5a7ea2dc3af2640902795707b1e352de6bdc6312cb43baf86f093bba7`
- USAspending award: https://api.usaspending.gov/api/v2/awards/CONT_AWD_693KA826F00053_6920_693KA726D00003_6920/
- Award SHA-256: `b84f977814ab799656f3aa05a7f0bd2ac2575e95dd61e4915bf48e2711618de8`
- USAspending transactions: POST https://api.usaspending.gov/api/v2/transactions/ with that award id
- Transaction SHA-256: `cb1507be34dd5418421b00f6268210fd1b5280a88b3d76a2e947347e14716aad`
- Locator: FPDS P00003 `signedDate`, `obligatedAmount`, `totalObligatedAmount`, `reasonForModification`; FPDS P00004 `signedDate` and `totalObligatedAmount`; USAspending `total_obligation`, `total_account_obligation`, `period_of_performance.last_modified_date`; transaction `modification_number` list
- Excerpt: FPDS P00003, signed 2026-11-10, is a funding-only action of $6,444,000. After that action FPDS `totalObligatedAmount` is $28,599,161. FPDS P00004, signed 2026-12-22, is an administrative action of $0 and still reports `totalObligatedAmount` $28,599,161. The order description is integration of telecommunications infrastructure for the TDM-IP needs package. USAspending `total_obligation` and `total_account_obligation` are both $22,155,161. The transaction file lists modifications 0, P00001, P00002, and P00004. It does not list P00003. Last modified date is 2026-12-22. The four USAspending transaction obligations sum to $22,155,161.

## Order 697DCK26F00350 — Enterprise Common Consoles

- FPDS ATOM: https://www.fpds.gov/ezsearch/FEEDS/ATOM?FEEDNAME=PUBLIC&q=PIID:%22697DCK26F00350%22
- FPDS SHA-256: `6977d26f757cfc31416be2825cea61fc446ec2c91bb92d39cc339b1adf54e902`
- USAspending award: https://api.usaspending.gov/api/v2/awards/CONT_AWD_697DCK26F00350_6920_693KA726D00003_6920/
- Award SHA-256: `0edad176124ef259041b5a12db1a4618997efb31ae45a44e1774e1638927cd49`
- Transaction SHA-256: `cb5f8891c6014850d05373860f39b341f60aa39f3fc59fa28656b816631825be`
- Locator: FPDS P00004 `signedDate`, `obligatedAmount`, `totalObligatedAmount`, `descriptionOfContractRequirement`; USAspending `total_obligation`, `total_account_obligation`, `last_modified_date`; transaction modification list
- Excerpt: FPDS P00004, signed 2026-11-18, is a change order of $107,932. FPDS `totalObligatedAmount` is $6,293,121.66. The description begins "ADD ECC-ENTERPRISE COMMON CONSOLES INCREMENTAL FUNDING". USAspending `total_obligation` and `total_account_obligation` are both $6,185,189.66. The transaction file lists modifications 0, P00001, P00002, and P00003. It does not list P00004. Last modified date is 2026-09-18. On 22 November 2026 this investigation's transaction pull listed P00004 at +$107,932.

## Eighteen-order comparison

- Method: paginated FPDS ATOM (`start=0`, then `start=10` where the first page returned 10 entries) against the 18 USAspending child award records.
- Excerpt: Sixteen orders match to the cent on latest FPDS `totalObligatedAmount` and USAspending `total_obligation`. The two mismatches are 693KA826F00053 ($6,444,000) and 697DCK26F00350 ($107,932). FPDS latest totals sum to $321,696,257.12. USAspending child obligations sum to $315,144,325.12. The difference is $6,551,932.00. Potential-value fields match on all 18 orders after pagination, including 693KA726F00013 P00010, which reduced that order's base-and-all-options value to $124,332,904.63.

## FAA fact sheet, same day

- URL: https://www.faa.gov/newsroom/fact_sheets/BNATCS_fact_sheet.pdf
- SHA-256: `dc0ecf803080c39df648b21cc41c56b7242b956e008a81ee1af54d8a3053b185`
- Locator: page 2, "Where is the funding from?"
- Excerpt: Congress made a $12.5 billion investment in BNATCS. The sheet still says an additional $20 billion will be needed. That program figure is context for the stake. It is not the obligation comparison.

## Retrieval notes

- USAspending HTML award pages returned a script shell to the desk client. The API records above are the USAspending channel used.
- No PDF, zip, secret, email, or source PII was committed.
