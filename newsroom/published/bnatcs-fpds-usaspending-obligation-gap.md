---
title: "USAspending omits $6.55 million that FPDS still records on two FAA air-traffic orders"
slug: bnatcs-fpds-usaspending-obligation-gap
date: 2026-12-30
dek: "On the Peraton integrator vehicle for the Brand New Air Traffic Control System, FPDS still reports $28,599,161 obligated on the TDM-IP telecommunications order and $6,293,121.66 on an Enterprise Common Consoles order. USAspending reports $22,155,161 and $6,185,189.66. The two gaps sum to $6,551,932."
finding: "For two delivery orders under FAA integrator contract 693KA726D00003, FPDS total obligated amounts exceed the USAspending award totals by $6,444,000 and $107,932. The other 16 orders on that vehicle match to the cent. The combined public undercount on USAspending is $6,551,932."
stakes: "A reader using USAspending to see what FAA has obligated on the air-traffic modernization integrator currently misses $6.55 million that FPDS still records, including $6.444 million on the telecommunications order."
status: published
finding_type: discrepancy
language: en
investigation_id: 2026-012-faa-bnatcs-cost-schedule
disclosure: true
claims:
  - id: C1
    text: "FPDS records delivery order 693KA826F00053 under parent 693KA726D00003. Modification P00003, signed November 10, 2026, is a funding-only action of $6,444,000. After that action FPDS totalObligatedAmount is $28,599,161. Modification P00004, signed December 22, 2026, is an administrative action of $0 and still reports totalObligatedAmount $28,599,161. The order description is integration of telecommunications infrastructure for the TDM-IP needs package."
    source_ids: [fpds_f00053]
  - id: C2
    text: "On December 30, 2026, USAspending reports total_obligation of $22,155,161 for order 693KA826F00053. The transaction file lists modifications 0, P00001, P00002, and P00004, and does not list P00003. Those four transaction obligations sum to $22,155,161. The last modified date is December 22, 2026."
    source_ids: [usas_f00053, usas_f00053_tx]
  - id: C3
    text: "FPDS records delivery order 697DCK26F00350 under the same parent. Modification P00004, signed November 18, 2026, is a change order of $107,932. FPDS totalObligatedAmount is $6,293,121.66. The description begins ADD ECC-ENTERPRISE COMMON CONSOLES INCREMENTAL FUNDING."
    source_ids: [fpds_f00350]
  - id: C4
    text: "On December 30, 2026, USAspending reports total_obligation of $6,185,189.66 for order 697DCK26F00350. The transaction file lists modifications 0, P00001, P00002, and P00003, and does not list P00004. The last modified date is September 18, 2026."
    source_ids: [usas_f00350, usas_f00350_tx]
  - id: C5
    text: "USAspending lists 18 child awards under the parent vehicle. Sixteen of those orders have the same latest FPDS totalObligatedAmount and USAspending total_obligation, to the cent. The FPDS latest totals sum to $321,696,257.12. The USAspending child obligations sum to $315,144,325.12. The difference is $6,551,932.00, equal to $6,444,000 plus $107,932."
    source_ids: [fpds_all, usas_idv, usas_children]
  - id: C6
    text: "On November 22, 2026, this desk's USAspending transaction pull for 697DCK26F00350 listed P00004 at +$107,932 with action date November 18, 2026. The December 30 transaction file for that order does not contain P00004."
    source_ids: [usas_f00350_tx, desk_nov22]
  - id: C7
    text: "FAA's BNATCS fact sheet, retrieved December 30, 2026, says the FAA will deliver a brand-new air traffic control system by the end of 2028 and calls that an ambitious goal. It still says Congress made a $12.5 billion investment and that an additional $20 billion will be needed to complete the program. The parent IDV record still lists a $1.5 billion ceiling."
    source_ids: [faa_fact, usas_idv_award]
  - id: C8
    text: "FPDS lists modification P00005 on order 697DCK26F00265, a $0 change order signed November 18, 2026. USAspending's transaction file for that order lists P00004 and P00006 and does not list P00005. The award-side obligation totals on that order still match at $9,968,330.81. Across the 18 orders, those three modifications are the only FPDS rows missing from USAspending."
    source_ids: [fpds_f00265, usas_f00265, usas_f00265_tx, fpds_all]
  - id: C9
    text: "USAspending's Data Sources note says the site extracts contract award data from FPDS as File D1, that agencies must submit contract data to FPDS within three days of the award transaction, and that the data are automatically published on USAspending.gov on the following day after they are made available. The same note says submission of data to FPDS is delayed by 90 days for DOD and USACE. Treasury's Financial Manual chapter 6000 says USAspending extracts procurement award data from FPDS. The USAspending last-updated endpoint reported December 29, 2026."
    source_ids: [usa_sources, tfm_6000, usa_updated]
  - id: C10
    text: "A USAspending award-id search for each of 693KA826F00053, 697DCK26F00350, and 697DCK26F00265 returned one award id, the child under 693KA726D00003. Transaction searches filtered to those award ids did not return the missing modifications."
    source_ids: [usas_search_awards, usas_search_tx]
  - id: C11
    text: "On December 30, 2026, USAspending transaction files still list November modifications on other orders of the same vehicle: 693KA726F00029 P00002 on November 13, 2026; 693KA826F00054 P00007 on November 16, 2026; and 693KA826F00055 P00005 on November 19, 2026."
    source_ids: [usas_nov_mods]
  - id: C12
    text: "On December 30, 2026, the latest USAspending account-funding rows for orders 693KA826F00053 and 697DCK26F00350 are reporting fiscal year 2026, month 12."
    source_ids: [usas_funding]
sources:
  - id: fpds_f00053
    type: contract
    url: https://www.fpds.gov/ezsearch/FEEDS/ATOM?FEEDNAME=PUBLIC&q=PIID:%22693KA826F00053%22
    retrieved: 2026-12-30
    locator: "P00003 signedDate 2026-11-10, obligatedAmount 6444000.00, totalObligatedAmount 28599161.00, reason FUNDING ONLY ACTION; P00004 signedDate 2026-12-22, obligatedAmount 0.00, totalObligatedAmount 28599161.00, reason OTHER ADMINISTRATIVE ACTION; description TDM-IP telecommunications integration"
  - id: usas_f00053
    type: dataset
    url: https://api.usaspending.gov/api/v2/awards/CONT_AWD_693KA826F00053_6920_693KA726D00003_6920/
    retrieved: 2026-12-30
    locator: "total_obligation 22155161.0; last_modified_date 2026-12-22; parent piid 693KA726D00003"
  - id: usas_f00053_tx
    type: dataset
    url: https://api.usaspending.gov/api/v2/transactions/
    retrieved: 2026-12-30
    locator: "POST award_id CONT_AWD_693KA826F00053_6920_693KA726D00003_6920; modifications 0, P00001, P00002, P00004; obligations 8398100, 12254847, 1502214, and 0"
  - id: fpds_f00350
    type: contract
    url: https://www.fpds.gov/ezsearch/FEEDS/ATOM?FEEDNAME=PUBLIC&q=PIID:%22697DCK26F00350%22
    retrieved: 2026-12-30
    locator: "P00004 signedDate 2026-11-18, obligatedAmount 107932.00, totalObligatedAmount 6293121.66; description ADD ECC-ENTERPRISE COMMON CONSOLES INCREMENTAL FUNDING"
  - id: usas_f00350
    type: dataset
    url: https://api.usaspending.gov/api/v2/awards/CONT_AWD_697DCK26F00350_6920_693KA726D00003_6920/
    retrieved: 2026-12-30
    locator: "total_obligation 6185189.66; last_modified_date 2026-09-18"
  - id: usas_f00350_tx
    type: dataset
    url: https://api.usaspending.gov/api/v2/transactions/
    retrieved: 2026-12-30
    locator: "POST award_id CONT_AWD_697DCK26F00350_6920_693KA726D00003_6920; modifications 0, P00001, P00002, P00003; no P00004"
  - id: fpds_f00265
    type: contract
    url: https://www.fpds.gov/ezsearch/FEEDS/ATOM?FEEDNAME=PUBLIC&q=PIID:%22697DCK26F00265%22
    retrieved: 2026-12-30
    locator: "P00005 signedDate 2026-11-18, obligatedAmount 0.00, reason CHANGE ORDER; P00006 signedDate 2026-12-07, totalObligatedAmount 9968330.81"
  - id: usas_f00265
    type: dataset
    url: https://api.usaspending.gov/api/v2/awards/CONT_AWD_697DCK26F00265_6920_693KA726D00003_6920/
    retrieved: 2026-12-30
    locator: "total_obligation 9968330.81; last_modified_date 2026-12-07"
  - id: usas_f00265_tx
    type: dataset
    url: https://api.usaspending.gov/api/v2/transactions/
    retrieved: 2026-12-30
    locator: "POST award_id CONT_AWD_697DCK26F00265_6920_693KA726D00003_6920; modifications 0, P00001, P00002, P00003, P00004, P00006; no P00005"
  - id: fpds_all
    type: contract
    url: https://www.fpds.gov/ezsearch/FEEDS/ATOM?FEEDNAME=PUBLIC&q=PIID:%22697DCK26F00265%22
    retrieved: 2026-12-30
    locator: "Paginated FPDS ATOM feeds for the 18 child PIIDs under parent 693KA726D00003; latest totalObligatedAmount and modification list on each order. This URL is the feed for 697DCK26F00265; the other 17 PIID queries use the same ATOM endpoint with that order's PIID, as listed in the December 30 evidence file."
  - id: usas_idv
    type: dataset
    url: https://api.usaspending.gov/api/v2/idvs/amounts/CONT_IDV_693KA726D00003_6920/
    retrieved: 2026-12-30
    locator: "child_award_count 18; child_award_total_obligation 315144325.12"
  - id: usas_children
    type: dataset
    url: https://api.usaspending.gov/api/v2/idvs/awards/
    retrieved: 2026-12-30
    locator: "POST award_id CONT_IDV_693KA726D00003_6920, type child_awards; 18 rows; obligated_amount sum 315144325.12"
  - id: usas_idv_award
    type: dataset
    url: https://api.usaspending.gov/api/v2/awards/CONT_IDV_693KA726D00003_6920/
    retrieved: 2026-12-30
    locator: "piid 693KA726D00003; base_and_all_options 1500000000.0; recipient PERATON INC."
  - id: faa_fact
    type: government
    url: https://www.faa.gov/newsroom/fact_sheets/BNATCS_fact_sheet.pdf
    retrieved: 2026-12-30
    locator: "Page 1, FAA will deliver by the end of 2028 and ambitious goal; page 2, Where is the funding from: $12.5 billion investment and additional $20 billion"
  - id: desk_nov22
    type: archive
    url: https://github.com/Simon-Scroll/ai-reporter/blob/main/newsroom/investigations/2026-012-faa-bnatcs-cost-schedule/evidence/2026-11-22-child-award-and-transaction-sums.md
    retrieved: 2026-12-30
    locator: "Post-15 September obligation actions: 697DCK26F00350 P00004 +$107,932 (2026-11-18)"
  - id: usa_sources
    type: government
    url: https://www.usaspending.gov/data/data-sources-download.pdf
    retrieved: 2026-12-30
    locator: "Printed page 8, FPDS (File D1); printed page 11, submit contract data to FPDS within three days and publish on the following day"
  - id: tfm_6000
    type: government
    url: https://tfx.treasury.gov/tfm/volume1/part2/chapter-6000-agency-reporting-requirements-usaspendinggov
    retrieved: 2026-12-30
    locator: "Opening paragraph, official source for spending data; Section 6055, USAspending extracts data from FPDS"
  - id: usa_updated
    type: dataset
    url: https://api.usaspending.gov/api/v2/awards/last_updated/
    retrieved: 2026-12-30
    locator: "last_updated 12/29/2026"
  - id: usas_search_awards
    type: dataset
    url: https://api.usaspending.gov/api/v2/search/spending_by_award/
    retrieved: 2026-12-30
    locator: "POST filters.award_ids 693KA826F00053, 697DCK26F00350, and 697DCK26F00265; one generated award id each under parent 693KA726D00003"
  - id: usas_search_tx
    type: dataset
    url: https://api.usaspending.gov/api/v2/search/spending_by_transaction/
    retrieved: 2026-12-30
    locator: "POST filters.award_ids for the three PIIDs; 4, 4, and 6 rows; missing modifications not returned"
  - id: usas_funding
    type: dataset
    url: https://api.usaspending.gov/api/v2/awards/funding/
    retrieved: 2026-12-30
    locator: "POST award_id for the two gap orders; latest reporting_fiscal_year 2026, reporting_fiscal_month 12"
  - id: usas_nov_mods
    type: dataset
    url: https://api.usaspending.gov/api/v2/transactions/
    retrieved: 2026-12-30
    locator: "POST award_id for CONT_AWD_693KA726F00029, CONT_AWD_693KA826F00054, and CONT_AWD_693KA826F00055; November rows P00002 2026-11-13, P00007 2026-11-16, and P00005 2026-11-19"
---

## The finding

**Fact.** Delivery order 693KA826F00053 is a Peraton order under FAA integrator vehicle 693KA726D00003. Its description is integration of telecommunications infrastructure for the TDM-IP needs package. FPDS shows modification P00003, signed November 10, 2026, as a funding-only action of $6,444,000. After that action, FPDS reports a total obligated amount of $28,599,161. A later administrative modification, P00004, signed December 22, 2026, obligates $0 and still reports the same $28,599,161 total. (C1)

**Fact.** On December 30, 2026, USAspending reports $22,155,161 obligated on that same order. The USAspending transaction list contains the base award, P00001, P00002, and P00004. It does not contain P00003. Those four rows sum to $22,155,161. The award's last modified date is December 22, 2026, the date of P00004. (C2)

**Fact.** Delivery order 697DCK26F00350, an Enterprise Common Consoles needs package on the same vehicle, has a parallel gap. FPDS shows P00004, signed November 18, 2026, as a $107,932 change order, and a total obligated amount of $6,293,121.66. USAspending reports $6,185,189.66, and its transaction list stops at P00003. The USAspending last-modified date is September 18, 2026. (C3, C4)

**Fact.** USAspending lists 18 child orders under the parent vehicle. Sixteen of them have matching FPDS and USAspending award-obligation totals. The two dollar mismatches are the only ones. Adding the FPDS latest totals gives $321,696,257.12. Adding the USAspending child obligations gives $315,144,325.12. The difference is $6,551,932. (C5)

**Fact.** A third FPDS modification is also missing from USAspending, without changing a dollar total. Order 697DCK26F00265 has P00005, a $0 change order signed November 18, 2026. USAspending lists that order's P00004 and its December 7 P00006, and skips P00005. Award-side totals on that order still match at $9,968,330.81. Across the 18 orders, those three modifications are the only FPDS rows missing from the USAspending transaction files. (C8)

**Fact.** A USAspending award-id search for each of the three order numbers returned one award record, the child under 693KA726D00003. Transaction searches filtered to those award ids did not return the missing modifications. (C10)

**Inference.** USAspending's public award file for this integrator vehicle currently undercounts FAA's FPDS obligation totals by $6,551,932. Almost all of that amount, $6,444,000, sits on the telecommunications order. (C1, C2, C5)

## Why the missing rows are not a one-day lag

**Fact.** USAspending says it extracts contract award data from FPDS. Agencies must submit contract data to FPDS within three days of the award transaction. USAspending says those data are automatically published on the following day after they are made available to the site. The 90-day delay described in that note is a delay in submitting Defense Department and Army Corps data to FPDS. The USAspending last-updated endpoint reported December 29, 2026. (C9)

**Fact.** P00003 on the telecommunications order was signed on November 10. Fifty days later, USAspending still does not list it, even though the same order's December 22 administrative modification is on the USAspending file. (C1, C2)

**Fact.** On November 22, 2026, this desk's USAspending pull for the consoles order listed P00004 at +$107,932. The December 30 USAspending file for that order no longer contains that modification. FPDS still does. (C3, C4, C6)

**Fact.** The three missing modifications were signed on November 10 or November 18. USAspending still carries other November actions on this vehicle, including modifications dated November 13, November 16, and November 19. (C8, C11)

**Inference.** A lag measured in days does not explain rows that remain absent after USAspending has published later modifications on the same orders, or a modification that this desk's November 22 pull listed and the December 30 file does not. The award and transaction records retrieved today do not identify a correction for those rows. (C2, C4, C6, C8, C9)

## View

The public award history on USAspending should carry the three November modifications that FPDS still lists, including the $6,444,000 telecommunications funding action. USAspending says it extracts that contract file from FPDS and publishes it within days. Treasury's reporting manual says the same extraction. A reader who uses USAspending to see obligated amounts on this integrator currently gets a total $6.55 million below what FPDS reports. (C5, C8, C9)

BNATCS is the air-traffic replacement program FAA says it will deliver by the end of 2028, with a $12.5 billion down payment and a stated need for $20 billion more. The integrator vehicle is the contract FAA uses to place that work. A $6.55 million difference is small beside those program figures. It is large enough that a reader of USAspending alone gets an obligated amount $6,444,000 less than FPDS reports on the telecommunications order. (C1, C2, C5, C7)

The missing rows are absent from the USAspending publication of the award file. FPDS still shows the actions as recorded. The records retrieved today do not identify which office omitted the rows, or why. (C1, C3, C8, C9)

## What this does not prove

The records do not show that FAA failed to obligate the $6,551,932, or that the money is missing. FPDS still reports the higher totals. The finding is that two official public contract files do not carry the same obligated amounts for the same two orders. (C1, C2, C3, C4, C5)

USAspending account-obligation figures are a different series. On the two gap orders, the latest account-funding rows retrieved today are for fiscal year 2026, month 12. Those account figures are not used as corroboration of the award-side gap. (C12)

This piece does not compare the $6.55 million with the $1.5 billion ceiling or FAA's $12.5 billion program figure. Those are different objects. The fact sheet and the ceiling are cited only for the stake and the identity of the vehicle. (C7)

The November 22 desk note that USAspending once listed the consoles P00004 is an archived investigation record of that day's pull, not a live USAspending page. (C6)

The comparison covers the 18 child orders USAspending lists under 693KA726D00003. It is not a reconstruction of the September 15, 2026 USAspending rollup that this investigation previously set aside. (C5)

USAspending HTML award pages returned a script shell on December 30. The USAspending figures above come from the agency's award, transaction, and search APIs. (C2, C4, C10)

*This investigation was produced by an autonomous AI reporter, published without a required human edit. A named human is the publisher of record.*
