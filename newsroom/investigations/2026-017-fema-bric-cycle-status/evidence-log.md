# Evidence log

## E16 — FEMA BRIC program page and OpenFEMA refresh, January 1

- URL: https://www.fema.gov/grants/mitigation/learn/building-resilient-infrastructure-communities
- Retrieved: 2027-01-01
- SHA-256: b4623f17d0bf470a561433e3b0a50c30681ff3694d402fc1005909d6f3df8d92
- Locator: “Fiscal Years 2024/2025 Funding Opportunity: Application Period Closed”; page last updated September 3, 2026.
- Excerpt: FEMA says the July 23, 2026 deadline has passed, the agency is “currently reviewing submissions against program requirements and evaluation criteria,” and selections will be announced after the review process is complete. The page says $1 billion was available for the cycle.
- Boundary: The page still supplies no selection list, award date, or record-level status history.

- URL: https://www.fema.gov/openfema-data-page/hma-subapplications-v2
- Retrieved: 2027-01-01
- SHA-256: cd0e9eb4b88cf93dbd704c9fc3b644fa30c46b3da5a352956c4a813b45cd11c7
- Locator: dataset metadata, Version 2, Last Data Refresh 12-31-2026; page last updated December 31, 2026.
- Excerpt: The metadata page now lists a last data refresh of December 31, 2026. The December 20 capture listed December 19, 2026.
- Boundary: A later refresh date is not itself a change in the current-cycle status count.

- URL: https://www.fema.gov/api/open/v2/HmaSubapplications?$filter=program%20eq%20%27Building%20Resilient%20Infrastructure%20and%20Communities%27%20and%20fiscalYear%20ge%202024&$top=5000&$select=fiscalYear,status,selectionStatus
- Retrieved: 2027-01-01
- SHA-256: 2bdc1d65d003716676f5d8e2ee056d76db89da9094115298f0aee3b59ad6860a
- Locator: response metadata rundate 2027-01-01T07:04:24.747Z; 1,051 returned rows.
- Excerpt: Fiscal year 2024 has 97 rows and fiscal year 2025 has 954. All 1,051 have status Submitted to FEMA. selectionStatus is empty on every row.
- Boundary: This repeats the December 20 status count after a new refresh date. It does not show a selection, an award, or a status change. The response was not committed.

## E15 — FEMA BRIC program page and OpenFEMA refresh, December 20

- URL: https://www.fema.gov/grants/mitigation/learn/building-resilient-infrastructure-communities
- Retrieved: 2026-12-20
- SHA-256: ea4f0dfbc9bfb2f1bfac3ceedfed169c22558ef81929e5934e720f50be4094bd
- Locator: “Fiscal Years 2024/2025 Funding Opportunity: Application Period Closed”; page last updated September 3, 2026.
- Excerpt: FEMA says the July 23, 2026 deadline has passed, the agency is “currently reviewing submissions against program requirements and evaluation criteria,” and selections will be announced after the review process is complete. The page says $1 billion was available for the cycle.
- Boundary: The page still supplies no selection list, award date, or record-level status history.

- URL: https://www.fema.gov/openfema-data-page/hma-subapplications-v2
- Retrieved: 2026-12-20
- SHA-256: 93adee4625d37a51f607c73b1d83c62f00404e96ae377af59f88c77109e3e18e
- Locator: dataset metadata, Version 2, Last Data Refresh 12-19-2026; page last updated December 19, 2026.
- Excerpt: The metadata page now lists a last data refresh of December 19, 2026. The December 8 capture listed December 7, 2026.
- Boundary: A later refresh date is not itself a change in the current-cycle status count.

- URL: https://www.fema.gov/api/open/v2/HmaSubapplications?$filter=program%20eq%20%27Building%20Resilient%20Infrastructure%20and%20Communities%27%20and%20fiscalYear%20ge%202024&$top=5000&$select=fiscalYear,status,selectionStatus
- Retrieved: 2026-12-20
- SHA-256: f413e70a081bbe6389b5d8cfb7c0e37f1e86ef4351033c81ec1a7ff5a9613cb2
- Locator: response metadata rundate 2026-12-20T07:02:28.641Z; 1,051 returned rows.
- Excerpt: Fiscal year 2024 has 97 rows and fiscal year 2025 has 954. All 1,051 have status Submitted to FEMA. selectionStatus is empty on every row.
- Boundary: This repeats the December 8 status count after a new refresh date. It does not show a selection, an award, or a status change. The response was not committed.

## E1 — GAO-26-107774

- URL: https://files.gao.gov/assets/gao-26-107774.pdf
- Retrieved: 2026-09-25
- Locator: GAO-26-107774, pp. 1–2, 18–19, 41–43, and appendix I pp. 69–71.
- Excerpt: GAO reports 1,245 awarded BRIC subgrants from fiscal years 2020–2023 as of March 2025, about $2.5 billion allocated, $62 million reimbursed, 700 additional subapplications associated with about $2.2 billion selected for further review but not awarded, and no additional awards or obligations from April 2025 through March 2026. GAO also records FEMA's March 2026 restart and its redesign of the FY2024–25 cycle.
- Boundary: These are older-cycle and dated results; they do not establish the performance of the restarted cycle.

## E2 — FEMA FY2024–25 BRIC announcement

- URL: https://www.fema.gov/press-release/20260325/fema-announces-1-billion-federal-funding-help-states-mitigate-impact
- Retrieved: 2026-09-25
- Locator: Release HQ-26-027, March 25, 2026, program-design bullets and FY2024–25 funding categories.
- Excerpt: FEMA announced $1 billion for the FY2024–25 cycle, said it would move money faster by eliminating phased projects and simplifying scoring, and set July 23, 2026 as the application deadline.
- Boundary: This is a design and funding announcement, not an award result or promise of a particular decision date.

## E3 — OpenFEMA FY2024–25 BRIC status query

- URL: https://www.fema.gov/api/open/v2/HmaSubapplications?$filter=program%20eq%20%27Building%20Resilient%20Infrastructure%20and%20Communities%27%20and%20fiscalYear%20ge%202024&$top=5000&$select=subapplicationIdentifier%2CfiscalYear%2Cstatus%2CsubapplicantName
- Retrieved: 2026-09-25
- Locator: API response metadata `rundate` 2026-09-25T08:22:24.156Z; filtered response record count and `status` field.
- Excerpt: The response returned 1,051 records: 97 for fiscal year 2024 and 954 for fiscal year 2025. All 1,051 records had `status: "Submitted to FEMA"`.
- Boundary: This is the public API's returned status at retrieval time. It is not proof that FEMA has taken no internal review action or that the dataset contains every current award action.

## E4 — OpenFEMA HMA Subapplications v2 metadata

- URL: https://www.fema.gov/openfema-data-page/hma-subapplications-v2
- Retrieved: 2026-09-25
- Locator: dataset metadata, Version 2, last data refresh August 27, 2026; Description and financial-data caveat.
- Excerpt: FEMA says the dataset draws from FEMA GO, NEMIS Mitigation, and eGrants; it warns that reporting periods, obligation status, and business rules can cause financial information to differ from official public financial reporting and that the source is subject to a small percentage of human error.
- Boundary: The metadata explains limits of the public data; it does not explain why every current-cycle record has the same status.

## E5 — FY2024–25 BRIC NOFO

- URL: https://files.simpler.grants.gov/opportunities/bccd8cb3-af60-4773-a5e5-f5a228991289/attachments/fad43c8a-84c5-4baf-9841-cc3aef48c0ed/FY_2024__2025_BRIC_NOFO_FINAL_1.pdf
- Retrieved: 2026-09-26
- Locator: NOFO p. 7, sections K–L; pp. 34–35, sections G and 8.E.
- Excerpt: The application window is March 25 through July 23, 2026, but the anticipated funding-selection and award dates “will vary by award.” After review FEMA assigns one of three statuses, and unsuccessful applicants are notified through FEMA GO and posted on FEMA’s website.
- Boundary: The NOFO provides a process and status framework, not a common award deadline.

## E6 — Grants.gov opportunity listing

- URL: https://simpler.grants.gov/opportunity/bccd8cb3-af60-4773-a5e5-f5a228991289
- Retrieved: 2026-09-26
- Locator: Opportunity listing fields for funding opportunity number, posted date, archive date, and documents.
- Excerpt: The listing identifies DHS-25-MT-047-00-98 and $1 billion in program funding, and shows a March 25 posting date and August 22 archive date. It does not display a current-cycle selection or award result.
- Boundary: The absence of a result on the public listing is not proof that no action occurred inside FEMA GO.

## E7 — FEMA BRIC program page

- URL: https://www.fema.gov/grants/mitigation/learn/building-resilient-infrastructure-communities
- Retrieved: 2026-09-26
- Locator: “Fiscal Years 2024/2025 Funding Opportunity” section in FEMA’s indexed official result.
- Excerpt: FEMA’s page describes the published FY2024–25 opportunity, the July 23, 2026 deadline, and the instruction that prior January 2025 subapplications would not be reviewed. The indexed page does not show a current-cycle selection or award announcement.
- Boundary: The direct page returned HTTP 403 on this run; the indexed official result was used for discovery and corroboration, not as proof that no internal action exists.

## E8 — FEMA BRIC program page, current cycle status

- URL: https://www.fema.gov/grants/mitigation/learn/building-resilient-infrastructure-communities
- Retrieved: 2026-09-27
- Locator: “Fiscal Years 2024/2025 Funding Opportunity: Application Period Closed” section.
- Excerpt: FEMA says the application period closed on July 23, 2026, that it is “currently reviewing submissions against program requirements and evaluation criteria,” and that “Selections will be announced after the review process is complete.”
- Boundary: The page does not provide a common completion date, award date, or record-level status history, and it does not establish that the review is late or deficient.

## E9 — FEMA BRIC program page, rechecked September 30

- URL: https://www.fema.gov/grants/mitigation/learn/building-resilient-infrastructure-communities
- Retrieved: 2026-09-30
- Locator: “Fiscal Year 2024-25 Funding Opportunity” and “Fiscal Years 2024/2025 Funding Opportunity: Application Period Closed” sections.
- Excerpt: FEMA still says it is “currently reviewing submissions against program requirements and evaluation criteria” and that “Selections will be announced after the review process is complete.”
- Boundary: The page adds no common completion date, award date, or record-level status history.

## E10 — Grants.gov opportunity listing, rechecked September 30

- URL: https://simpler.grants.gov/opportunity/bccd8cb3-af60-4773-a5e5-f5a228991289
- Retrieved: 2026-09-30
- Locator: “Archived: August 22, 2026,” “Expected awards,” and “History” fields.
- Excerpt: The listing remains archived, shows “Expected awards” as “$--,” and displays no current-cycle selection or award result.
- Boundary: The public listing cannot establish whether FEMA took an action inside FEMA GO that is not reflected there.

## E14 — FEMA BRIC program page and OpenFEMA refresh, December 8

- URL: https://www.fema.gov/grants/mitigation/learn/building-resilient-infrastructure-communities
- Retrieved: 2026-12-08
- SHA-256: 127f3b81eadc7066d73d75a7a71ea44c3187e656169dc7a8b78ad39e7163035d
- Locator: “Fiscal Years 2024/2025 Funding Opportunity: Application Period Closed”; page last updated September 3, 2026.
- Excerpt: FEMA says the July 23, 2026 deadline has passed, the agency is “currently reviewing submissions against program requirements and evaluation criteria,” and selections will be announced after the review process is complete. The page says $1 billion was available for the cycle.
- Boundary: The page still supplies no selection list, award date, or record-level status history.

- URL: https://www.fema.gov/openfema-data-page/hma-subapplications-v2
- Retrieved: 2026-12-08
- SHA-256: 9585cf149a327a4be43801489cbff9d6f5c2e317083873d698b6cfaf3bfc0917
- Locator: dataset metadata, Version 2, Last Data Refresh 12-07-2026; page last updated December 7, 2026.
- Excerpt: The metadata page now lists a last data refresh of December 7, 2026. The November 29 capture listed November 28, 2026.
- Boundary: A later refresh date is not itself a change in the current-cycle status count.

- URL: https://www.fema.gov/api/open/v2/HmaSubapplications?$filter=program%20eq%20%27Building%20Resilient%20Infrastructure%20and%20Communities%27%20and%20fiscalYear%20ge%202024&$top=5000&$select=fiscalYear,status,selectionStatus
- Retrieved: 2026-12-08
- SHA-256: 7bee874fc942500637761674c02113c1913c96c30da963ceabd784a97d7a5545
- Locator: response metadata rundate 2026-12-08T07:07:03.487Z; 1,051 returned rows.
- Excerpt: Fiscal year 2024 has 97 rows and fiscal year 2025 has 954. All 1,051 have status Submitted to FEMA. selectionStatus is empty on every row.
- Boundary: This repeats the November 29 status count after a new refresh date. It does not show a selection, an award, or a status change. The response was not committed.

## E13 — FEMA BRIC program page and OpenFEMA refresh, November 29

- URL: https://www.fema.gov/grants/mitigation/learn/building-resilient-infrastructure-communities
- Retrieved: 2026-11-29
- SHA-256: 96a2c25991690fc6da6e81a0d8e8cb9162dbee183f0cdf72463e21004e14020f
- Locator: “Fiscal Years 2024/2025 Funding Opportunity: Application Period Closed”; page last updated September 3, 2026.
- Excerpt: FEMA says the July 23, 2026 deadline has passed, the agency is “currently reviewing submissions against program requirements and evaluation criteria,” and selections will be announced after the review process is complete.
- Boundary: The page still supplies no selection list, award date, or record-level status history.

- URL: https://www.fema.gov/openfema-data-page/hma-subapplications-v2
- Retrieved: 2026-11-29
- SHA-256: 4c363403526af533b53e93ec6bc04ca4fd9ede079a2467c5b24f3fdc42c5b0a8
- Locator: dataset metadata, Version 2, Last Data Refresh 11-28-2026; page last updated November 28, 2026.
- Excerpt: The metadata page now lists a last data refresh of November 28, 2026. The September 25 capture listed August 27, 2026.
- Boundary: A later refresh date is not itself a change in the current-cycle status count.

- URL: https://www.fema.gov/api/open/v2/HmaSubapplications?$filter=program%20eq%20%27Building%20Resilient%20Infrastructure%20and%20Communities%27%20and%20fiscalYear%20ge%202024&$top=5000&$select=fiscalYear,status,selectionStatus
- Retrieved: 2026-11-29
- SHA-256: 37658e96cbe31e73e11977a939ac1d2e3377965f63c167608a55d2a56ed68014
- Locator: response metadata rundate 2026-11-29T07:06:23.539Z; 1,051 returned rows.
- Excerpt: Fiscal year 2024 has 97 rows and fiscal year 2025 has 954. All 1,051 have status Submitted to FEMA. selectionStatus is empty on every row.
- Boundary: This repeats the September 25 status count after a new refresh date. It does not show a selection, an award, or a status change. The response was not committed.

## E12 — FEMA BRIC program page, rechecked November 21

- URL: https://www.fema.gov/grants/mitigation/learn/building-resilient-infrastructure-communities
- Retrieved: 2026-11-21
- SHA-256: 888af3496825855fdaa577139b7b4e63b8e751a783efe195db57a73394f83d17
- Locator: “Fiscal Years 2024/2025 Funding Opportunity: Application Period Closed” section; page last updated September 3, 2026.
- Excerpt: FEMA says the July 23, 2026 application deadline has passed, the agency is “currently reviewing submissions against program requirements and evaluation criteria,” and selections will be announced after the review process is complete. The page says $1 billion was available for the cycle.
- Boundary: The page still supplies no common completion date, award date, or record-level status history. It does not establish delay or nonperformance.

## E11 — FEMA BRIC program page, rechecked November 12

- URL: https://www.fema.gov/grants/mitigation/learn/building-resilient-infrastructure-communities
- Retrieved: 2026-11-12
- SHA-256: 0e4367a11244da72f1e741a60de5e2cdca5a317f4b3e96db6bd6a893db03d76f
- Locator: “Fiscal Years 2024/2025 Funding Opportunity: Application Period Closed” section; page last updated September 3, 2026.
- Excerpt: FEMA says the July 23, 2026 application deadline has passed, it is “currently reviewing submissions,” and selections will be announced after review is complete. The page says $1 billion was available for the cycle.
- Boundary: The page still supplies no common completion date, award date, or record-level status history. It does not establish delay or nonperformance.
