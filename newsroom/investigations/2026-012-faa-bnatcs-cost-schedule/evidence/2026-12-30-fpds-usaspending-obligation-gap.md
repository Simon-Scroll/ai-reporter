# Evidence — FPDS and USAspending obligation totals, 30 December 2026

- Retrieved: 2026-12-30
- Parent IDV: 693KA726D00003, Peraton BNATCS integrator
- Boundary: FPDS `totalObligatedAmount` and USAspending `total_obligation` are both award-side obligation totals for the same delivery-order PIID. Account-side File C amounts are recorded separately and are not treated as a third definition of the FPDS total.
- Same-day re-fetch of the December 26 comparison. The two gap orders, the IDV rollup, and the transaction files hashed identically to the December 26 retrievals.

## IDV rollup

- URL: https://api.usaspending.gov/api/v2/idvs/amounts/CONT_IDV_693KA726D00003_6920/
- SHA-256: `7a4e9911a0b943b548656e38d7c8151678310ea7ae6fe196e7e0a2296f628ba5`
- Award record: https://api.usaspending.gov/api/v2/awards/CONT_IDV_693KA726D00003_6920/
- Award SHA-256: `f8bdca699887cdff33dbf191f38df6d7dc67afbbde2000b6d95239bbeea82d01`
- Child list: POST https://api.usaspending.gov/api/v2/idvs/awards/ with `award_id` CONT_IDV_693KA726D00003_6920, `type` child_awards, limit 50
- Child-list SHA-256: `440edb7da32692f5ad6f8dcf431bb175214957fb8e2e39b8bf5c8339dafa5688`
- Locator: `child_award_count`, `child_award_total_obligation`, `child_award_base_and_all_options_value`, parent `base_and_all_options`, child `piid` and `obligated_amount`
- Excerpt: 18 child awards. USAspending child obligations sum to $315,144,325.12. Combined base-and-all-options is $1,127,959,218.40. Parent ceiling remains $1,500,000,000. Recipient PERATON INC.

## Order 693KA826F00053 — TDM-IP telecommunications

- FPDS ATOM: https://www.fpds.gov/ezsearch/FEEDS/ATOM?FEEDNAME=PUBLIC&q=PIID:%22693KA826F00053%22
- FPDS SHA-256: `5ed310a5a7ea2dc3af2640902795707b1e352de6bdc6312cb43baf86f093bba7`
- USAspending award: https://api.usaspending.gov/api/v2/awards/CONT_AWD_693KA826F00053_6920_693KA726D00003_6920/
- Award SHA-256: `b84f977814ab799656f3aa05a7f0bd2ac2575e95dd61e4915bf48e2711618de8`
- USAspending transactions: POST https://api.usaspending.gov/api/v2/transactions/ with that award id
- Transaction SHA-256: `cb1507be34dd5418421b00f6268210fd1b5280a88b3d76a2e947347e14716aad`
- Locator: FPDS P00003 `signedDate`, `obligatedAmount`, `totalObligatedAmount`, `reasonForModification`; FPDS P00004 `signedDate`, `obligatedAmount`, `totalObligatedAmount`, `reasonForModification`; USAspending `total_obligation`, `total_account_obligation`, `period_of_performance.last_modified_date`; transaction `modification_number` list
- Excerpt: FPDS P00003, signed 2026-11-10, is a funding-only action of $6,444,000. After that action FPDS `totalObligatedAmount` is $28,599,161. FPDS P00004, signed 2026-12-22, is an other-administrative action of $0 and still reports `totalObligatedAmount` $28,599,161. The order description is integration of telecommunications infrastructure for the TDM-IP needs package. USAspending `total_obligation` and `total_account_obligation` are both $22,155,161. The transaction file lists modifications 0, P00001, P00002, and P00004. It does not list P00003. Last modified date is 2026-12-22. The four USAspending transaction obligations sum to $22,155,161. `page_metadata.hasNext` is false.

## Order 697DCK26F00350 — Enterprise Common Consoles

- FPDS ATOM: https://www.fpds.gov/ezsearch/FEEDS/ATOM?FEEDNAME=PUBLIC&q=PIID:%22697DCK26F00350%22
- FPDS SHA-256: `6977d26f757cfc31416be2825cea61fc446ec2c91bb92d39cc339b1adf54e902`
- USAspending award: https://api.usaspending.gov/api/v2/awards/CONT_AWD_697DCK26F00350_6920_693KA726D00003_6920/
- Award SHA-256: `0edad176124ef259041b5a12db1a4618997efb31ae45a44e1774e1638927cd49`
- Transaction SHA-256: `cb5f8891c6014850d05373860f39b341f60aa39f3fc59fa28656b816631825be`
- Locator: FPDS P00004 `signedDate`, `obligatedAmount`, `totalObligatedAmount`, `descriptionOfContractRequirement`; USAspending `total_obligation`, `total_account_obligation`, `last_modified_date`; transaction modification list
- Excerpt: FPDS P00004, signed 2026-11-18, is a change order of $107,932. FPDS `totalObligatedAmount` is $6,293,121.66. The description begins "ADD ECC-ENTERPRISE COMMON CONSOLES INCREMENTAL FUNDING". USAspending `total_obligation` and `total_account_obligation` are both $6,185,189.66. The transaction file lists modifications 0, P00001, P00002, and P00003. It does not list P00004. Last modified date is 2026-09-18. `page_metadata.hasNext` is false. On 22 November 2026 this investigation's transaction pull listed P00004 at +$107,932.

## Eighteen-order comparison

- Method: paginated FPDS ATOM (`start=0`, then `start=10` where the first page returned 10 entries) against the 18 USAspending child award records retrieved the same day.
- Excerpt: Sixteen orders match to the cent on latest FPDS `totalObligatedAmount` and USAspending `total_obligation`. The two mismatches are 693KA826F00053 ($6,444,000) and 697DCK26F00350 ($107,932). FPDS latest totals sum to $321,696,257.12. USAspending child obligations sum to $315,144,325.12. The difference is $6,551,932.00.

| PIID | FPDS latest total | USAspending obligation | Match |
|---|---:|---:|---|
| 693KA726F00008 | 8,500,000.00 | 8,500,000.00 | yes |
| 693KA726F00009 | 55,300,000.00 | 55,300,000.00 | yes |
| 693KA726F00010 | 1,750,000.00 | 1,750,000.00 | yes |
| 693KA726F00011 | 750,000.00 | 750,000.00 | yes |
| 693KA726F00012 | 14,341,286.63 | 14,341,286.63 | yes |
| 693KA726F00013 | 25,520,967.00 | 25,520,967.00 | yes |
| 693KA726F00014 | 10,499,527.88 | 10,499,527.88 | yes |
| 693KA726F00020 | 10,737,992.31 | 10,737,992.31 | yes |
| 693KA726F00029 | 89,665,972.00 | 89,665,972.00 | yes |
| 693KA726F00032 | 2,526,712.00 | 2,526,712.00 | yes |
| 693KA826F00053 | 28,599,161.00 | 22,155,161.00 | no |
| 693KA826F00054 | 27,547,063.42 | 27,547,063.42 | yes |
| 693KA826F00055 | 19,018,455.00 | 19,018,455.00 | yes |
| 693KA826F00112 | 10,530,525.99 | 10,530,525.99 | yes |
| 693KA826F00301 | 147,141.42 | 147,141.42 | yes |
| 697DCK26F00265 | 9,968,330.81 | 9,968,330.81 | yes |
| 697DCK26F00266 | 0.00 | 0.00 | yes |
| 697DCK26F00350 | 6,293,121.66 | 6,185,189.66 | no |

## FAA fact sheet, same day

- URL: https://www.faa.gov/newsroom/fact_sheets/BNATCS_fact_sheet.pdf
- SHA-256: `dc0ecf803080c39df648b21cc41c56b7242b956e008a81ee1af54d8a3053b185`
- Locator: page 1, "The FAA will deliver a brand-new state-of-the-art air traffic control system by the end of 2028" and "ambitious goal"; page 2, "Where is the funding from?"
- Excerpt: Congress made a $12.5 billion investment in BNATCS. The sheet still says an additional $20 billion will be needed. FAA says it will deliver the system by the end of 2028 and calls that an ambitious goal. Those program figures and the date are context for the stake. They are not the obligation comparison.

## Third missing modification, dollar totals unchanged

- FPDS ATOM: https://www.fpds.gov/ezsearch/FEEDS/ATOM?FEEDNAME=PUBLIC&q=PIID:%22697DCK26F00265%22
- FPDS SHA-256: `e848dcf8b90e9450158e3241c4d5777ddbb67ed09cccbad678e8eb7423e0eb41`
- USAspending award: https://api.usaspending.gov/api/v2/awards/CONT_AWD_697DCK26F00265_6920_693KA726D00003_6920/
- Award SHA-256: `d07248e480c2e47224b379c25228e848c0a740d2d19e838ba8b4b4099a398de3`
- Transaction SHA-256: `69ae1061cd3a01d0d0f8bff9dbdb81c276d09230e0b93239e6d46e6083168af2`
- Locator: FPDS P00005 `signedDate` 2026-11-18, `obligatedAmount` 0.00, `reasonForModification` CHANGE ORDER; FPDS P00006 signed 2026-12-07, totalObligatedAmount 9968330.81; USAspending transaction modification list; award `total_obligation` 9968330.81; `last_modified_date` 2026-12-07
- Excerpt: FPDS lists P00005 on 697DCK26F00265, a $0 change order signed November 18, 2026. USAspending lists P00004 and P00006 and does not list P00005. Award-side obligation totals still match at $9,968,330.81. Account obligation on that award is $3,614,238.81, which is a different measure.

## Modification-history comparison, all 18 orders

- Method: paginated FPDS ATOM modification lists against paginated USAspending transaction files for every child PIID.
- Excerpt: Fifteen orders have the same modification list on both files. Three do not. USAspending omits 693KA826F00053 P00003 ($6,444,000, signed 2026-11-10), 697DCK26F00350 P00004 ($107,932, signed 2026-11-18), and 697DCK26F00265 P00005 ($0, signed 2026-11-18). No extra USAspending modification appears on any of the 18 orders.

## Award-id search, missing rows not under another award id

- POST https://api.usaspending.gov/api/v2/search/spending_by_award/ with `filters.award_ids` 693KA826F00053, 697DCK26F00350, and 697DCK26F00265
- Award-search SHA-256: `b58c92abd67ab8fe919ee56d6d00d4fcfff6d5e7c227119b5c6325a4f50d7820`, `5bf95dd11930c9caaeca2187617ff7644eeecb5070bb494e508b6c9b77a05709`, `56db595c20497aa0916606a20b74eb891e15b8ac6afdd6e350d7a1a54ec741cf`
- POST https://api.usaspending.gov/api/v2/search/spending_by_transaction/ with the same `filters.award_ids`
- Transaction-search SHA-256: `13a8caf560f39027f3136978004a2a902db5483683e5ab64d583832de33673cb`, `bb0cbc98773b07ce4a4e7b73a050eb022c9561c5a3a44b731c822e9c8499b3be`, `cbaeb1ce22700f94d586522363435afd86777f7186b7d7ab103e273fb970dcd7`
- Excerpt: Each award-id search returned one generated award id, the child under 693KA726D00003. Transaction search for 693KA826F00053 returned four rows and no P00003. Transaction search for 697DCK26F00350 returned four rows and no P00004. Transaction search for 697DCK26F00265 returned six rows and no P00005. An earlier keyword search returned the same award ids; the award-id filter is the locator used in the draft.

## Account-funding periods, not used as the finding

- POST https://api.usaspending.gov/api/v2/awards/funding/
- 693KA826F00053 SHA-256: `d9c3036f4c0b46a3cc36827d5f7f3a04255d650cf2401fdb5e71ab5b1e1d685b`
- 697DCK26F00350 SHA-256: `b4d9424f22a20c99431f1dd4966773e48deeab1b7e80308acc4dd0ee040371ce`
- Locator: `reporting_fiscal_year`, `reporting_fiscal_month`
- Excerpt: The latest funding row on both gap orders is fiscal year 2026, month 12. Those account rows stop in September 2026, before the November modifications. Account totals are not the comparison used in the finding.
- IDV amounts `child_total_account_obligation` is $275,277,815.58 against `child_award_total_obligation` $315,144,325.12.

## Other November modifications still on USAspending

- POST https://api.usaspending.gov/api/v2/transactions/
- 693KA726F00029 SHA-256: `5fea96feba9ba5099a463d2085a6efc36abe852d5583c05d31dd2d59b4d181c4`. P00002 action_date 2026-11-13, obligation 473120.0.
- 693KA826F00054 SHA-256: `56bc0611fa042aadfec950d371e37cdd6e1e2fb666a1797058309789997137c1`. P00007 action_date 2026-11-16, obligation 5000000.0.
- 693KA826F00055 SHA-256: `78e8f87a18bfd480bb6797e52c8cbc5ea6b888665c22fb026ad655f584a4da72`. P00005 action_date 2026-11-19, obligation -9081881.0.
- Excerpt: USAspending still lists these November actions on the same parent vehicle. A general November cutoff does not explain the three missing rows.

## USAspending source and timing

- Data Sources PDF: https://www.usaspending.gov/data/data-sources-download.pdf
- SHA-256: `dc4459b44804758f254ce1457759627ed2701862aa18943c64f9784512167619`
- Locator: printed page 8, "FPDS (File D1)"; printed page 11, "Federal agencies must submit contract data to FPDS within three days of the award transaction"
- Excerpt: USAspending.gov extracts File D1 from FPDS. Agencies must submit contract data to FPDS within three days of the award transaction. The day after submission, the data are made available to USAspending.gov. On the following day, they are automatically published. The 90-day delay applies to DOD and USACE, not to FAA.
- Treasury Financial Manual chapter 6000: https://tfx.treasury.gov/tfm/volume1/part2/chapter-6000-agency-reporting-requirements-usaspendinggov
- SHA-256: `cb12a8d289969a3ca6d245d2afa37397e7555c6a46e5d058a90bbdbfe9185ce7`
- Locator: opening paragraph; Section 6055
- Excerpt: USAspending.gov is the official source for spending data for the United States Federal Government. Section 6055: FPDS is the system in which federal agencies report procurement award data. USAspending extracts data from FPDS for purposes of File D1 and subsequent publishing on USAspending.gov.
- Last updated: https://api.usaspending.gov/api/v2/awards/last_updated/
- SHA-256: `c8455e96aae51bd13e31db60234fa301d830146653074399ea8ad3894a0c66b8`
- Excerpt: `{"last_updated":"12/29/2026"}`

## Retrieval notes

- USAspending HTML award pages and the About page returned a 15-character script shell (`USAspending.gov`) to the desk client. SHA-256 `c54a1b615c0426385a7fdccceab8e65dbe3f1940dbdffd4822b734c822d44d7f`. The API records and the Data Sources PDF are the USAspending channel used.
- No PDF, zip, secret, email, or source PII was committed.
