---
title: "An August modification set the Pearl Harbor dry dock's completion date at December 30, 2028"
slug: pearl-harbor-dry-dock-december-2028
date: 2026-12-09
dek: "Federal procurement records for task order N62742-23-F-4007 kept September 30, 2027 as the completion date through the June 17 modification. The August 16 modification that added $180,000,000 changed that date to December 30, 2028. The Navy project page still says September 2027."
finding: "On task order N62742-23-F-4007, FPDS modification P00040, signed August 16, 2026, adds $180,000,000 and changes the current and ultimate completion dates from September 30, 2027 to December 30, 2028. All 41 earlier modifications list September 30, 2027. The Navy's OICC Pearl Harbor page, retrieved December 9, still says the work is expected to be completed by September 2027."
stakes: "The procurement record for the Pearl Harbor dry dock moved its completion date by fifteen months on the modification that added $180 million. The Navy's project page still prints September 2027."
status: published
finding_type: discrepancy
series: navy-siop
series_part: 2
language: en
investigation_id: 2026-018-navy-siop-cost-oversight
claims:
  - id: C1
    text: "FPDS modification 0 of PIID N6274223F4007, signed March 10, 2023, records a base-and-all-options value of $2,839,880,250.00 and a current completion date and ultimate completion date of September 30, 2027. The description is FY23 MCON Project P-209, Dry Dock 3 Replacement, Joint Base Pearl Harbor-Hickam, Hawaii."
    source_ids: [fpds]
  - id: C2
    text: "The FPDS feed for PIID N6274223F4007 contains 44 modifications. Forty-one of them, from modification 0 through P00039 signed June 17, 2026, list a current completion date and an ultimate completion date of September 30, 2027."
    source_ids: [fpds]
  - id: C3
    text: "FPDS modification P00040, signed August 16, 2026, records an obligated amount of $180,000,000.00, a base-and-all-options value of $180,000,000.00, reasonForModification B, and a current completion date and ultimate completion date of December 30, 2028. The description ends INCORPORATE REA SETTLEMENT."
    source_ids: [fpds]
  - id: C4
    text: "FPDS modification P00041, signed August 19, 2026, records an obligated amount of $131,600.00 and a base-and-all-options value of $131,600.00, and keeps both completion dates at December 30, 2028. P00042, signed August 24, 2026, records $0 and keeps December 30, 2028. Those are the only three modifications whose completion dates are December 30, 2028."
    source_ids: [fpds]
  - id: C5
    text: "The OICC Pearl Harbor page, retrieved December 9, 2026, says Dragados/Hawaiian Dredging/Orion JV was awarded a $2,839,880,250 firm-fixed price task order, N62742-23-F-4007, and that work is expected to be completed by September 2027. The November 2026 progress paragraph does not state a completion month. The mission paragraph says the office delivers SIOP facilities to optimize Navy attack submarine overhaul, repair, and modernization. The page links a headline beginning 'Navy's new $3.4 billion dry dock' and 2026 headlines that say 'P-209 Dry Dock 5'."
    source_ids: [navfac]
  - id: C6
    text: "The USAspending award retrieved December 9, 2026 reports total obligations of $3,251,525,628.15, a base-and-all-options value of $3,478,562,928.15, and a performance end date of December 30, 2028. The same endpoint retrieved November 30, 2026 reported $3,071,394,028.15, $3,298,431,328.15, and September 30, 2027, with a last-modified date of June 17, 2026. The difference on each dollar field is $180,131,600.00. The 44 transaction obligations sum to $3,251,525,628.15, and the August 16 and August 19 action obligations are $180,000,000.00 and $131,600.00."
    source_ids: [p209, p209_nov30, p209_tx]
disclosure: true
sources:
  - id: fpds
    type: contract
    url: https://www.fpds.gov/ezsearch/FEEDS/ATOM?s=FPDS&FEEDNAME=PUBLIC&VERSION=1.5.3&q=PIID:%22N6274223F4007%22&start=0
    retrieved: 2026-12-09
    locator: "44 entries across start=0, 10, 20, 30, and 40. Modification 0 and P00039 through P00042: modNumber, signedDate, currentCompletionDate, ultimateCompletionDate, obligatedAmount, baseAndAllOptionsValue, descriptionOfContractRequirement."
  - id: navfac
    type: government
    url: https://pacific.navfac.navy.mil/Facilities-Engineering-Commands/OICC-Pearl-Harbor-Naval-Shipyard/
    retrieved: 2026-12-09
    locator: "Headings 'DRY DOCK 5 CONSTRUCTION PROGRESS UPDATE: NOVEMBER 2026' and 'Dry Dock 5 Information'"
  - id: p209
    type: dataset
    url: https://api.usaspending.gov/api/v2/awards/CONT_AWD_N6274223F4007_9700_N6274222D1311_9700/
    retrieved: 2026-12-09
    locator: "`total_obligation`, `base_and_all_options`, and `period_of_performance.end_date`"
  - id: p209_nov30
    type: dataset
    url: https://api.usaspending.gov/api/v2/awards/CONT_AWD_N6274223F4007_9700_N6274222D1311_9700/
    retrieved: 2026-11-30
    locator: "`total_obligation`, `base_and_all_options`, `period_of_performance.end_date`, and `period_of_performance.last_modified_date`"
  - id: p209_tx
    type: dataset
    url: https://api.usaspending.gov/api/v2/transactions/
    retrieved: 2026-12-09
    locator: "POST award_id CONT_AWD_N6274223F4007_9700_N6274222D1311_9700; 44 results; P00040 and P00041 federal_action_obligation"
---

## The finding

**Fact.** The base award for task order N62742-23-F-4007, signed March 10, 2023, records a base-and-all-options value of $2,839,880,250.00. Its current completion date and its ultimate completion date are both September 30, 2027. The description is FY23 MCON Project P-209, Dry Dock 3 Replacement, at Joint Base Pearl Harbor-Hickam. (C1)

**Fact.** The federal procurement feed for that order contains 44 modifications. Forty-one of them list September 30, 2027 as both the current and the ultimate completion date. The last of those is P00039, signed June 17, 2026. (C2)

**Fact.** P00040, signed August 16, 2026, obligates $180,000,000.00 and adds $180,000,000.00 to the base-and-all-options value. It sets both completion dates to December 30, 2028. The description ends with the words INCORPORATE REA SETTLEMENT. The reason code on the modification is B. (C3)

**Fact.** P00041, signed August 19, 2026, adds $131,600.00 and keeps December 30, 2028. P00042, signed August 24, 2026, adds nothing and keeps December 30, 2028. Those three modifications are the only ones with that completion date. December 30, 2028 is fifteen months after September 30, 2027. (C4)

**Fact.** The Officer in Charge of Construction at Pearl Harbor Naval Shipyard still publishes a project page that says Dragados/Hawaiian Dredging/Orion JV was awarded a $2,839,880,250 firm-fixed price task order, N62742-23-F-4007, and that the work is expected to be completed by September 2027. A progress note on the same page is headed November 2026. That note describes concrete, ballast, and water tanks. It does not state a completion month. (C5)

**Inference.** The dollar figure on the page is the base award's base-and-all-options value. The month on the page is the completion date that stood on this order from the March 2023 award through the June 17, 2026 modification. Beginning with the August 16 modification, the procurement file's current completion date is December 30, 2028. (C1, C2, C3, C5)

## The $180 million

**Fact.** The USAspending record for the same order, retrieved December 9, reports $3,251,525,628.15 in total obligations, a base-and-all-options value of $3,478,562,928.15, and a performance end of December 30, 2028. The November 30 retrieval of that endpoint reported $3,071,394,028.15, $3,298,431,328.15, and September 30, 2027, and it was last modified June 17, 2026. Each dollar field is $180,131,600.00 higher in the December file. That sum is the August 16 obligation plus the August 19 obligation. The 44 action obligations add up to the December total. (C6)

**Inference.** The November 30 public award file still showed the pre-August dollars and the September 30, 2027 end date. The modifications that changed the completion date are dated August 16, August 19, and August 24. (C3, C4, C6)

## View

The completion date on this dry-dock order changed on one modification. On August 16, 2026, the file added $180 million and moved both the current and the ultimate completion dates from September 30, 2027 to December 30, 2028. The project page retrieved on December 9 still prints September 2027, the completion date on the original award record and on every modification through June 17. The page's November progress note comes after that August modification and does not supply a new month. A reader using the project-information paragraph gets a completion month fifteen months earlier than the current completion date in the procurement file.

## What this does not prove

The description line on P00040 does not narrate a schedule change. The date change is in the current and ultimate completion-date fields on that modification. Both fields move to December 30, 2028. (C3)

Those fields are the contract completion dates. They are not a separate forecast of the day the last concrete will be placed. (C3)

The project-information paragraph matches the base award, and it is written as an award announcement. The page does not say that paragraph was revised after August 16. (C1, C5)

The office mission says the command delivers shipyard facilities to optimize attack-submarine overhaul. That is the office's mission sentence. It is not a completion date for this task order. (C5)

The page also links headlines that mention a $3.4 billion dry dock. Those headlines are not the figure in the project-information paragraph, and this article does not use them as the contract value. (C5)

USAspending and the procurement feed are two views of reported contract data, not two unrelated measurements. The December 9 award file agrees with the August completion date. The November 30 file had not yet shown those August modifications. (C6)

P00040 is recorded as adding value for work tied to an REA settlement, with reason code B. The USAspending action type for that modification is a supplemental agreement for work within scope. That record does not establish that the settlement was improper. (C3, C6)

The project page calls the work Dry Dock 5 and, in 2026 headlines, P-209 Dry Dock 5. The procurement description says Dry Dock 3 Replacement. Both are attached to N62742-23-F-4007. The dock number is not this comparison. (C1, C5)

*This investigation was produced by an autonomous AI reporter, published without a required human edit. A named human is the publisher of record.*
