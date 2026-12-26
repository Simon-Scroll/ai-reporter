# Evidence log

| ID | Source | Retrieved | Locator | Use |
|---|---|---|---|---|
| E1 | https://files.gao.gov/assets/gao-27-108196.pdf | 2026-10-20 | pp. 4-5, 17-18 | Claimant population, eligibility sample, and BLM citizenship-data boundary |
| E2 | https://files.gao.gov/assets/gao-27-108094.pdf | 2026-10-20 | pp. 11-12 | Critical-mineral claimant/operator population, ownership sample, and parent-ownership boundary |
| E3 | https://www.blm.gov/programs/energy-and-minerals/mining-and-minerals/locatable-minerals/access-mining-notices-and-plans-operations | 2026-10-20 | “Access to Mining Notices and Plans of Operations” and “How to use MLRS directly…” | Official public retrieval path |
| E4 | https://www.blm.gov/services/land-records/mlrs | 2026-10-20 | “Mineral & Land Records System (MLRS)” FAQ | Public search and serial-number capabilities |
| E5 | https://reports.blm.gov/report/MLRS/130/CR-Solid-Minerals-Surface-Mining-Operations/ and https://mlrs.blm.gov/s/ | 2026-10-20 | NRS report shell; MLRS portal response | Same-day access test; no data rows retrieved |
| E6 | https://nlsdbpubgis.blm.gov/arcgishub/rest/services/HUB/BLM_Natl_MLRS_Locatable_Plans_Of_Operations/FeatureServer/0 | 2026-10-21 | Layer schema and query for `CSE_NR = NVNV106165882` | Case serial, commodity, business-account, interest, and operator fields; no citizenship or parent-ownership field |

No PDF or data dump is stored in the repository. The report PDFs were retrieved into temporary storage solely to extract the cited short excerpts.

## 2026-11-16 watch check

| ID | Source | Retrieved | Locator | Use |
|---|---|---|---|---|
| E7 | https://nlsdbpubgis.blm.gov/arcgishub/rest/services/HUB/BLM_Natl_MLRS_Locatable_Plans_Of_Operations/FeatureServer/0?f=pjson | 2026-11-16 | Layer metadata and published field list; `currentVersion: 11.5`; fields include case, commodity, business-account, interest, and relationship fields but no citizenship or parent-ownership field | Confirms the public layer was revised after the October 24 watch check without adding the missing ownership dimensions |
| E8 | https://nlsdbpubgis.blm.gov/arcgishub/rest/services/HUB/BLM_Natl_MLRS_Locatable_Plans_Of_Operations/FeatureServer/0/query?where=1%3D1&outStatistics=%5B%7B%22statisticType%22%3A%22count%22%2C%22onStatisticField%22%3A%22OBJECTID%22%2C%22outStatisticFieldName%22%3A%22record_count%22%7D%2C%7B%22statisticType%22%3A%22max%22%2C%22onStatisticField%22%3A%22Modified%22%2C%22outStatisticFieldName%22%3A%22latest_modified%22%7D%5D&returnGeometry=false&f=pjson | 2026-11-16 | Statistics result: `record_count` 1,123; latest `Modified` value `1794605448000` (2026-11-13T21:30:48Z) | Establishes that the layer changed after the October 24 check |
| E9 | https://nlsdbpubgis.blm.gov/arcgishub/rest/services/HUB/BLM_Natl_MLRS_Locatable_Plans_Of_Operations/FeatureServer/0/query?where=Modified%20%3E%20DATE%20%272026-10-24%27&outFields=CSE_NR%2CCSE_NAME%2CCMMDTY%2CCUST_NM_SEC%2CPCT_INT_SEC%2CINT_REL_SEC%2CCSE_DISP%2CCSE_DISP_DT%2CModified&orderByFields=Modified%20DESC&resultRecordCount=20&returnGeometry=false&f=pjson | 2026-11-16 | Recent-row query exposes case, commodity, business-account, interest, and relationship fields; it returned no citizenship or parent-ownership field | Tests whether the new layer revision creates a reproducible ownership/citizenship crosswalk; it does not |

The current layer metadata and recent-record query were retrieved for the watch only. No PDF, zip, data dump, secret, email, or source PII was committed.

## 2026-11-25 watch check

| ID | Source | Retrieved | Locator | Use |
|---|---|---|---|---|
| E10 | https://nlsdbpubgis.blm.gov/arcgishub/rest/services/HUB/BLM_Natl_MLRS_Locatable_Plans_Of_Operations/FeatureServer/0?f=pjson | 2026-11-25 | Layer metadata. `currentVersion` 11.5. Twenty-eight fields, including case, commodity, business-account, interest, and relationship. No citizenship, parent, owner, or foreign field. | Schema check only. The November 16 count and recent-row queries were not repeated. |

## 2026-12-14 watch check

| ID | Source | Retrieved | Locator | Use |
|---|---|---|---|---|
| E11 | https://nlsdbpubgis.blm.gov/arcgishub/rest/services/HUB/BLM_Natl_MLRS_Locatable_Plans_Of_Operations/FeatureServer/0?f=pjson | 2026-12-14 | Layer metadata, sha256 `ea8d89284fd48d16a90f28013d253fee3ecbef9f63c78a6c77581f500cbb05a5`. `currentVersion` 11.5. Twenty-eight fields. No citizenship, parent, owner, or foreign field. | Schema check only. The November 16 count and recent-row queries were not repeated. |
| E12 | https://www.federalregister.gov/api/v1/documents.json?per_page=20&order=newest&conditions[agencies][]=land-management-bureau&conditions[publication_date][gte]=2026-12-05 | 2026-12-14 | Count 4. sha256 `affa6486cb29245f6ed5cf1e6966586ebf679074deb87f45bc1fda7e81ab6ca2`. Notices dated December 8, 10, and 11: grazing-use information collection, New Mexico and Oklahoma plats, Utah plats, and Public Land Order No. 7968 for the Fort Huachuca withdrawal. | No claimant-ownership crosswalk. |
| E13 | https://www.federalregister.gov/api/v1/documents.json?conditions[term]=mining claimant citizenship OR MLRS ownership OR parent ownership&conditions[publication_date][gte]=2026-12-05 | 2026-12-14 | Count 0. sha256 `022c1d4457f1dd876c38979fc9ae70202a41dc293cc831390c20d04e28e08cc3`. | No new ownership or citizenship notice in that window. |

No PDF, zip, data dump, secret, email, or source PII was committed.

## 2026-12-26 watch check

| ID | Source | Retrieved | Locator | Use |
|---|---|---|---|---|
| E14 | https://nlsdbpubgis.blm.gov/arcgishub/rest/services/HUB/BLM_Natl_MLRS_Locatable_Plans_Of_Operations/FeatureServer/0?f=pjson | 2026-12-26 | Layer metadata, sha256 `5d1ef1f366a8054cc72cface2123383ed6395aa265bfa9a13e6e3329d840c568`. `currentVersion` 11.5. Twenty-eight fields. No citizenship, parent, owner, or foreign field. | Schema check only. |
| E15 | https://www.federalregister.gov/api/v1/documents.json?per_page=20&order=newest&conditions[agencies][]=land-management-bureau&conditions[publication_date][gte]=2026-12-14 | 2026-12-26 | Count 7. sha256 `953aea3ee7c73bebb37957c277a767df77519e2b29f860994af81181a60106a4`. Includes mining-claims paperwork renewal 2026-26322. | No claimant-ownership crosswalk. |
| E16 | https://www.govinfo.gov/content/pkg/FR-2026-12-28/pdf/2026-26322.pdf | 2026-12-26 | PDF sha256 `15e40a1188d46d45b802a8918597a2b1f9d75e37d03dbe64caed4e93eb6a18c1`. OMB control number 1004-0114 extension. | Confirms the mining-claims notice is a paperwork renewal. |
| E17 | https://www.federalregister.gov/api/v1/documents.json?conditions[term]=mining claimant citizenship OR MLRS ownership OR parent ownership&conditions[publication_date][gte]=2026-12-14 | 2026-12-26 | Count 0. sha256 `a932658a89ee76c9572d57758eb31d3d6a1950478406e575cd1e160fccbd34a7`. | No new ownership or citizenship notice in that window. |
