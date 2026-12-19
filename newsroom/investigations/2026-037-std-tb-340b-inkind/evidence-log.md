# Evidence log

## E1 — HRSA interpretive rule, Federal Register 2026-25841

- URL: https://www.govinfo.gov/content/pkg/FR-2026-12-18/pdf/2026-25841.pdf
- Retrieved: 2026-12-19
- sha256: faf5df067534df37ba9842cceb64b2465dc43986e47c3ce11ca253ef6d94d9ab
- Pages: 5. Printed pages 83873–83876.
- Locator: summary and dates on printed page 83873; program-experience paragraph and footnote 4 on printed pages 83874–83875; reliance and transition paragraphs on printed page 83875; implementation section on printed page 83876.
- Excerpt: "As of July 2026, 60 percent (2,893 of 4,858) of active STD clinics and 37 percent (741 out of 2,017) of active TB clinics claim 340B eligibility based solely on in-kind products (e.g., test kits, drugs, condoms, or marketing materials) or services (e.g., lab or training) purchased with section 318 funds." Footnote 4: "See data from https://340bopais.hrsa.gov." The notice says such entities "will continue to be eligible to obtain covered outpatient drugs at or below the 340B ceiling price through December 31, 2027."
- Boundary: The notice dates the counts to July 2026. It does not publish the entity-level list behind 2,893 or 741.

## E2 — Public OPAIS covered-entity search export

- URL: https://340bopais.hrsa.gov/SearchCe (Export All; Nature of Support included)
- Retrieved: 2026-12-19
- File: 340B_CoveredEntity_Export_20261219_020927.xlsx, not committed
- sha256: 2d4e5fe337b9a5f860305d6bf2f9eed7b4dcbd6c10913a308c58689e7fbfa05b
- Locator: export header row; unique participating rows with Entity Type STD or TB; Nature Of Support column.
- Excerpt: Participating STD entities: 4,903. Of those, 2,927 have only in-kind rows, 1,576 have only direct-funding rows, and 400 have both. Participating TB entities: 2,019. Of those, 744 have only in-kind rows, 1,163 have only direct-funding rows, and 112 have both. July 31, 2026 participation reconstruction: STD 4,850, of which 2,887 have only in-kind rows; TB 2,017, of which 741 have only in-kind rows.
- Boundary: The export stores one row per support record, not one row per entity. A first-row count is not the solely-in-kind count. Nature of Support on this file is the December 19 value. The daily JSON export, sha256 dc40a0ac922500ccce7d7e625a50c292738013ca2abe4321fee071233563df57, has the same participating counts and does not include Nature of Support. The JSON and the workbook were not committed.

## E3 — HRSA 2025 covered-entity purchases

- URL: https://www.hrsa.gov/opa/updates/2025-340b-covered-entity-purchases
- Retrieved: 2026-12-19
- sha256: c8efda404b2ecbf77faf4c838f4a4cf297dc6157f4233e0a404caad25137c69e
- Locator: 2025 Total Purchases table, Sexually Transmitted Disease Clinics and Tuberculosis Clinics.
- Excerpt: "Sexually Transmitted Disease Clinics $2,860,922,521". "Tuberculosis Clinics $13,074,491".
- Boundary: Prime Vendor purchases, not a split between in-kind and direct-funding clinics.

## E4 — HRSA 2024 covered-entity purchases

- URL: https://www.hrsa.gov/opa/updates/2024-340b-covered-entity-purchases
- Retrieved: 2026-12-19
- sha256: e12767d68412d6b5083628dd43be96fc94c53fac64cbb97d679fb498677326aa
- Locator: 2024 Total Purchases table, Sexually Transmitted Disease Clinics and Tuberculosis Clinics.
- Excerpt: "Sexually Transmitted Disease Clinics $2,256,706,191". "Tuberculosis Clinics $9,101,397".
- Boundary: Used only to check the notice's 26.8 percent sentence. That sentence reproduces. It is not the finding.

## E5 — Public OPAIS detail page

- URL: https://340bopais.hrsa.gov/CeDetails/75676
- Retrieved: 2026-12-19
- Locator: Main Details, Nature Of Support, for 340B ID STD00612.
- Excerpt: The public detail page shows "Nature Of Support" and the value "Direct Funding (dollars received from CDC or an intermediate organization)".
- Boundary: One record, used to confirm the field is public. Contact names and telephone numbers on that page are not copied here.

## E6 — HRSA 340B FAQ page

- URL: https://www.hrsa.gov/opa/faqs
- Retrieved: 2026-12-19
- sha256: ce7f4062922d4b8a66074d2473ca0217c2c9a5d7845ff97606a42a66cadb54af
- Locator: FAQ heading "Can the receipt of in-kind contributions through section 317 or 318 of the Public Health Service Act (PHSA) qualify an entity for participation in the 340B Drug Pricing Program?"
- Excerpt: "An entity receiving in-kind contributions through section 317 or 318 may qualify for the 340B Drug Pricing Program provided all the remaining 340B requirements are met."
- Boundary: The notice says HRSA will remove this FAQ on January 1, 2027. Its presence on December 19 is consistent with that date. It is not the finding.
