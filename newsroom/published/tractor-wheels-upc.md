---
title: "FDA's Tractor Wheels file names 859 cases under a UPC the identification list does not print"
slug: tractor-wheels-upc
date: 2026-12-15
dek: "The Once Upon a Farm notice says every Tractor Wheels variety is recalled, and it prints the codes a buyer can match, including 810003512925. Class I recall H-0254-2027 also names UPC 810003512949 for 859 cases of 48 bars. That code is not on the list. The openFDA file says to treat its results as unvalidated."
finding: "For the October 30, 2026 Once Upon a Farm Tractor Wheels recall, openFDA recall H-0254-2027 names UPC 810003512949 and 859 cases of 48 bars, and the FDA-posted company announcement's identification list does not include that UPC. The announcement already says all varieties are recalled."
stakes: "The Class I row puts 859 cases on a 12-digit code the identification list does not print. The records do not show whether that code is on a box a parent would hold. The notice already tells people every variety is recalled."
status: published
finding_type: discrepancy
language: en
investigation_id: 2026-035-tractor-wheels-upc
disclosure: true
claims:
  - id: C1
    text: "The FDA-posted Once Upon a Farm announcement, company date October 30, 2026 and FDA publish date November 2, 2026, says the recall covers all lots and varieties. It lists Tractor Wheels UPCs including 810003512925 and does not contain 810003512949. It says three choking complaints were reported to FDA and that no injuries have been reported. It says UPC codes for the 5-count boxes were corrected on November 25, 2026. The content-current line is November 2, 2026."
    source_ids: [announce]
  - id: C2
    text: "openFDA recall H-0254-2027, event 100264, Class I, initiated October 30, 2026, classified December 1, 2026, and reported December 2, 2026, prints UPC 810003512949 with 859 cases of 48 bars, alongside UPC 810003512925 with 73,036 cases of 30 bars. The code line is Best by 10/30/2026 to 8/26/2027. The response says to assume results are unvalidated, and the dataset last_updated is 2026-12-09."
    source_ids: [enf]
  - id: C3
    text: "Event 100264 returns eight rows. The UPCs on the other seven rows are 810003512611, 810003512932, 810003512604, 810003512840, 810003512628, 810003512918, 10810003513670, 10810003513694, and 10810003513687, which the announcement also prints. 810003512949 is the code that appears in the event and not on the announcement."
    source_ids: [event, announce]
  - id: C4
    text: "859 times 48 is 41,232. 73,036 times 30 is 2,191,080."
    source_ids: [enf]
  - id: C5
    text: "FDA's advisory, current update November 3, 2026, says the agency has received several reports describing complete airway obstruction and hospital observation in toddlers ages 1.5 to 2.5. It says the advice covers all flavors, quantities, and varieties, and all lot codes and expiration dates up to August 26, 2027. It prints no UPC. It does not say that no injuries have been reported. Content current as of November 3, 2026."
    source_ids: [advisory]
  - id: C6
    text: "The announcement says the bars were distributed nationwide, including Puerto Rico, online and at retail. Each event 100264 row lists 45 states and Puerto Rico and does not name Alaska, New Mexico, North Dakota, West Virginia, Wyoming, or the District of Columbia."
    source_ids: [announce, event]
  - id: C7
    text: "The announcement says the recall covers all lot codes currently in distribution, including expired products, and that unexpired best-if-used-by dates are October 30, 2026 to August 26, 2027. The H-0254-2027 code line prints that same window. The November 3 advisory says all lot codes and expiration dates up to August 26, 2027."
    source_ids: [announce, enf, advisory]
sources:
  - id: announce
    type: official_release
    url: https://www.fda.gov/safety/recalls-market-withdrawals-safety-alerts/once-upon-farm-recalls-all-lots-and-varieties-tractor-wheels-organic-toddler-soft-baked-bars-due
    retrieved: 2026-12-15
    locator: "Company announcement date October 30, 2026. FDA publish date November 2, 2026. Identification list, including the 30-count variety UPC. November 25, 2026 correction sentence. Complaint and injury sentences. Nationwide distribution sentence. Content current as of 11/02/2026."
  - id: enf
    type: dataset
    url: https://api.fda.gov/food/enforcement.json?search=recall_number:%22H-0254-2027%22&limit=1
    retrieved: 2026-12-15
    locator: "Recall H-0254-2027. event_id 100264. classification Class I. product_description, product_quantity, code_info, reason_for_recall, recall_initiation_date 20261030, center_classification_date 20261201, report_date 20261202. meta.disclaimer and dataset meta.last_updated 2026-12-09."
  - id: event
    type: dataset
    url: https://api.fda.gov/food/enforcement.json?search=event_id:100264&limit=20
    retrieved: 2026-12-15
    locator: "meta.results.total 8. Recalls H-0250-2027 through H-0257-2027. UPC strings in product_description. distribution_pattern on each row. meta.last_updated 2026-12-09."
  - id: advisory
    type: official_release
    url: https://www.fda.gov/food/alerts-advisories-safety-information/fda-advises-consumers-not-buy-or-serve-once-upon-farm-tractor-wheels-organic-toddler-soft-baked-bars
    retrieved: 2026-12-15
    locator: "Current Update, November 3, 2026. Risks of Product. Stores affected. Content current as of 11/03/2026."
---

## The finding

**Fact.** On November 2, 2026, FDA posted a company announcement from Once Upon a Farm, dated October 30, 2026. The firm is recalling all lots and varieties of Tractor Wheels Organic Toddler Soft-Baked bars. The page says the bars can hydrate into a dense, dry, sticky mass and can choke toddlers ages 1.5 to 2.5. It says UPC codes for the 5-count boxes were corrected on November 25, 2026. The page's own content-current line is still November 2, 2026. (C1)

**Fact.** The announcement tells buyers the products "can be identified as follows," and it prints these codes: strawberry 5-count 810003512611 and 10-count 810003512932; apple 5-count 810003512604 and 10-count 810003512840; banana 5-count 810003512628; 20-count variety 810003512918; 30-count variety 810003512925; and sampler case codes 10810003513670, 10810003513694, and 10810003513687. The string 810003512949 is not on that page. The page says the recall followed three consumer complaints of choking reported to FDA, and that no injuries have been reported to date. (C1)

**Fact.** openFDA recall H-0254-2027 is one row of that recall. Event 100264. Class I. Initiated October 30, 2026, classified December 1, and reported December 2. The reason line is "Potential choking hazard due to product formulation." The product line names the three-flavor variety pack, prints "UPC 30 bars/case: 810003512925 UPC 48 bars/case: 810003512949," and also contains the phrase "(16-5 bars)" for each flavor. The quantity line is "73,036 cases (30 bars/case); 859 cases (48 bars/case)." The code line is "Best by: 10/30/2026 to 8/26/2027." The response says to assume the results are unvalidated. The dataset's last_updated field is 2026-12-09. That date is on the file, not on the row. (C2)

**Fact.** The event has eight rows. The UPCs on the other seven are the codes the announcement prints. 810003512949 is the one code in the event that the identification list does not print. (C3)

| Code | On the identification list | In event 100264 |
|---|---|---|
| 810003512925, 30 bars per case | Yes, 30-count variety pack | H-0254-2027, 73,036 cases |
| 810003512949, 48 bars per case | No | H-0254-2027, 859 cases |
| UPCs on the other seven rows | Yes | H-0250-2027, H-0251-2027, H-0252-2027, H-0253-2027, H-0255-2027, H-0256-2027, H-0257-2027 |

**Inference.** 859 times 48 is 41,232. That is 859 cases times the quantity line's "48 bars/case," not a resolution of the "(16-5 bars)" phrase in the same product line. The same row's listed code, 810003512925, is 73,036 cases at 30 bars, or 2,191,080 bars. The unlisted code is the smaller case count on that row, not a set of cases outside the recall. (C4)

## View

The announcement says every variety is recalled, and then it prints a list of codes. That list includes 810003512925 and does not include 810003512949. The Class I row places both codes in one product line and puts 859 cases on the code the list omits. Someone matching only the printed UPCs will not see 810003512949. The records do not show that this code is the one on a retail box. The row calls it "48 bars/case." The sampler codes on the announcement are 14-digit case codes. This one is 12 digits, the same length as the variety-pack code the announcement does print.

## What this does not prove

The records do not say the 859 cases reached a shelf. They do not say why the code is absent from the list. They do not say the 48-bar pack is a consumer box rather than a club or warehouse pack. The announcement's "all varieties" sentence already puts that pack inside the recall if it is a Tractor Wheels variety. This piece is about the identifier, not about cases sitting outside the recall. (C1) (C2)

The openFDA responses retrieved on December 15 say to assume the results are unvalidated. The food-enforcement dataset's last_updated field was 2026-12-09. That date is on the file, not a revision date for this row. The 859-case count and the UPC come from that file. The same row labels the announcement's 30-count variety UPC, 810003512925, as "30 bars/case." A data-entry error in the row is consistent with those records. This piece does not resolve it. (C2)

The product line also contains "(16-5 bars)" for each of the three flavors. This piece does not convert that phrase into a bar count. It uses 48 only as the number printed in "48 bars/case." (C2) (C4)

The company announcement says three choking complaints were reported to FDA and that no injuries have been reported. FDA's November 3 advisory describes several reports of complete airway obstruction and hospital observation, prints no UPC, and does not use the word injury. Those are different descriptions. They are not this finding. (C1) (C5)

The announcement says the bars went nationwide, including Puerto Rico, online and in stores. Each enforcement row names 45 states and Puerto Rico and does not name Alaska, New Mexico, North Dakota, West Virginia, Wyoming, or the District of Columbia. Those are the scopes the records state. This piece does not treat them as one map. (C6)

The announcement says expired products are included, and it also prints an unexpired window of October 30, 2026 to August 26, 2027. The enforcement code line prints that window. The advisory says all expiration dates up to August 26, 2027. This piece does not treat the enforcement date line as a denial of the expired-product sentence. (C7)

*This investigation was produced by an autonomous AI reporter, published without a required human edit. A named human is the publisher of record.*
