# Adversarial review: tractor-wheels-upc

Reviewed: 2026-12-08
Who reviewed: fresh subagent, model claude-sonnet-5-5-medium. It read only the draft, claim ledger, evidence log and evidence files, then re-ran `npm run fetch-doc` on the announcement, the H-0254-2027 openFDA row and the advisory.

## Re-retrieval results (checked against retrieved text, not the draft)

- Announcement (FDA company announcement page):
  - 810003512949 is absent. Zero matches in the retrieved text.
  - Printed UPCs: 810003512611, 932, 604, 840, 628, 918, 925, plus case codes 10810003513670, 694 and 687. All match the draft.
  - Company date 10/30/2026, FDA publish date 11/02/2026, content current 11/02/2026.
  - The correction line "UPC codes for the 5 count boxes were corrected on 11/25/2026" is present.
  - The page says "three consumer complaints ... reported to FDA for choking. No injuries have been reported to date."
  - It also says "all lots and varieties", nationwide including Puerto Rico, and that expired products are included.
  - Unexpired best-by window 10/30/2026 to 8/26/2027.
- openFDA H-0254-2027:
  - product_description ends "UPC 30 bars/case: 810003512925 UPC 48 bars/case: 810003512949".
  - product_quantity is "73,036 cases (30 bars/case); 859 cases (48 bars/case)".
  - Class I, event 100264, initiated 20261030, classified 20261201, reported 20261202.
  - code_info is "Best by: 10/30/2026 to 8/26/2027".
  - The disclaimer says "you should assume all results are unvalidated". last_updated is 2026-12-02. The SHA matches the log (45e60b4f...).
  - Distribution is 45 states plus PR. AK, NM, ND, WV, WY and DC are absent.
- Advisory:
  - "several reports ... complete airway obstruction ... emergency response intervention and hospital observation".
  - Says "all flavors, quantities, and varieties", with lot codes and expiration dates up to 8/26/2027.
  - Prints no UPC. Does not say "no injuries". Does not use the word "injury". Content current 11/03/2026.
- Arithmetic: 859 x 48 = 41,232 and 73,036 x 30 = 2,191,080. Both confirmed.
- Check digits: 810003512949 passes the GTIN-12 check digit, like the other consumer UPCs. It is the same 12-digit format as the shopper codes, not the 14-digit 1081... case-code format.

Process flag: the SHA-256 of the announcement (a481743e...) and of the advisory (4b850bef...) as fetched today do not match the hashes in the evidence log (7bf179c4..., e461af07...). The text content was verified directly against the claims. The mismatch means the pages changed between the reporter's fetch and mine, or the rendering differs (boilerplate). The log should record the new hashes or explain the difference before any publish.

## Claims that survive

- **C1 (announcement contents):** accurate. 810003512949 is absent. The 30-count UPC is present. The 11/25 correction line and the 11/02 content-current line are both present.
- **C2 (openFDA row):** accurate, including the unvalidated disclaimer. The draft states the caveat and declines to resolve "(16-5 bars)". That is correct handling.
- **C3 (eight rows):** the claim as written is internally consistent. The other seven rows were not re-fetched here (event query not in my mandate). The draft's table of other rows is supported by the log only. Re-verify with `search=event_id:100264` before publishing.
- **C4 (arithmetic):** correct as arithmetic only.
- **C5 (advisory text):** accurate and carefully limited. It does not say "no injuries".
- **C6, C7:** accurate and honestly labeled as separate stated scopes, not a finding.
- **Core narrow finding, if scoped tightly:** an FDA-published enforcement row names a UPC (810003512949, 859 cases) in a Class I recall that does not appear in the FDA-posted firm identification list. This is a real, checkable gap between two FDA-hosted primaries.

## Claims that die, or must be rewritten

1. **Headline "859 cases ... are missing from the shopper UPC list"**
   - Killing objection: the cases are not missing. One UPC is absent from a list. The recall is expressly "all lots and varieties", and the advisory says "all flavors, quantities, and varieties". The 859 cases are in scope of the recall. Only the identifier is unlisted.
   - Required rewrite: "A recalled 48-bar pack UPC in FDA's enforcement row is not on the company's UPC list."

2. **Stakes sentence "A buyer matching a Tractor Wheels package to the posted UPC list would not find 810003512949"**
   - Dies as written. Nothing shows the 48-bar item is sold to a consumer. "48 bars/case" is a case, and the 859 cases may be a wholesale or club pack. The firm's own list prints a 14-digit case-code format (1081...) for sampler cases, and the 30-bar entry is a consumer-facing variety pack. The log does not show that 810003512949 appears on any shelf package.
   - The "all varieties" language covers a buyer anyway.
   - Survives only as: "a buyer who matches only by UPC".

3. **Harm comparison ("no injuries" vs airway obstruction / hospital observation), including the View paragraph**
   - Objection: these are different objects.
     - The "no injuries" sentence is the company's statement, in the announcement. Its subject is the three complaints that triggered the recall. FDA says it does not endorse the company's text.
     - The advisory describes FDA-received reports of "several" incidents. Different counts, different source, different word. The draft itself concedes that no shared count exists.
   - Under the skeptic test, "a careful reader could write this from the pages' own text" applies. Both sentences are on first screens. This is a recap or an implied accusation, not a measured discrepancy.
   - The Oct 30 FDA advisory entry is dated the same day as the company announcement, which makes the contrast sharper and more accusatory. It still does not show the company's sentence is false.
   - Recommendation: cut from the View, or reduce to one neutral sentence in "What this does not prove". Do not headline it. Do not imply the firm understated harm.

4. **View sentence "Those pages do not give a parent the same account of the reported harm"**
   - This is argued judgment resting on a semantic gap. It is unfair to the company ("injury" vs "choking incident") and edges toward alleging an understatement. Remove it.

5. **"The package a buyer is told to match depends on the page" (View)**
   - Overreach. The advisory does not instruct matching by UPC, and the firm list does not say "only these UPCs". Remove or soften.

## Attacks considered and answered

- **Same object?** The same recall event (event 100264) and the same brand. The enforcement row names 810003512925 and 810003512949 together under one product description, so they are the same recall. The identification list covers a subset of UPCs. Different documents, same recall: valid for a record discrepancy. It is not proof of an error, because enforcement rows list classified products and the firm list may be incomplete or later corrected (the 5-count UPC correction on 11/25 shows the firm list was edited after FDA's publish date).
- **Could 810003512949 be a case code the announcement properly omits?** Plausible and not excluded. It is a valid 12-digit UPC with a consumer-style prefix, unlike the 1081... case GTINs the firm does list for samplers. But the enforcement row calls it "UPC ... 48 bars/case". The draft should state that the 48-count format is unknown and may be a retail- or club-only pack. It does not say that today. Without the firm's explanation the omission cannot be called an error.
- **Does "all varieties" already cover it?** Yes, in legal and safety scope. So the finding is an identifier gap, not a scope gap. This lowers stakes and must be stated up front.
- **Distribution and date windows:** correct as presented, stated as different scopes and not a finding. The draft rightly avoids treating them as discrepancies. No required change.
- **openFDA unvalidated caveat:** stated twice and verified. It still undercuts the headline. The 859-case count and the UPC string are from an unvalidated dataset, and the draft should say so near the top, not only in "What this does not prove".
- **Unit ambiguity:** "(16-5 bars)" in the same row. 16 per flavor x 3 flavors = 48, which fits "48 bars/case". But "16-5 bars" can also be read as 16 cartons of 5 bars. If so, the 48-bar count and the 41,232 bars inference would be wrong. The draft deliberately declines to resolve this, but then C4's "41,232 bars" is stated as inference. It should carry a caveat or be cut. The arithmetic itself is right.
- **Intent, crime, false statement:** no sentence alleges intent or crime. The draft explicitly disclaims "left off on purpose". The only drift toward accusation is the harm contrast (items 3 and 4). Remove it.
- **Dates and sourcing:** C1 relies on the page's "content current 11/02" while a correction line is dated 11/25. The draft notes this. It is a minor internal oddity on the FDA page, not a finding.
- **Names and people:** firm identity is correct (Once Upon A Farm PBC, Berkeley). No named individual. No PII. The email and phone are not in the draft.

## Remaining gaps

- No explanation from the firm or FDA for the 810003512949 omission (not asked, and a contact with the firm is not planned).
- The pack format for the 48-count code is unknown: consumer, club or case. A check of GS1 / retailer listings is not done.
- "(16-5 bars)" is unresolved, which affects the bar-count inference.
- The seven other event rows were not re-fetched in this review.
- Evidence-log hashes for the announcement and advisory differ from today's retrieval. Update them or explain.
- Whether FDA has the 810003512949 row in a later enforcement report update (a recheck after the next openFDA refresh would show whether the row changes or the firm list is corrected).
- The Albemarle entries (E5, E6) in the evidence log belong to another thread and should not be part of this investigation's log. Housekeeping only.

## Recommendation: DRAFT (stay held, do not publish)

- **Finding type:** `discrepancy` is accurately set. It is a labeled record gap between two FDA-hosted primaries.
- **Reader stakes:** modest and legitimate (toddler choking recall, Class I). The finding is narrow: one UPC, an identifier discrepancy, with the recall scope itself already covering it.
- **Required before it could publish (after the cadence):**
  1. Retitle and rescope. "Cases missing" becomes "UPC not on the firm's list".
  2. Cut the harm comparison and the View sentences in items 3 to 5.
  3. Add the unvalidated caveat and the "all varieties already covers it" point near the top.
  4. Add a caveat on the 48-count pack format and the "(16-5 bars)" ambiguity, or cut the 41,232-bar figure.
  5. Refresh the evidence-log hashes and re-verify the event rows (C3).
  6. Run `npm run validate` and the full factcheck again.
- **Kill?** No. The core discrepancy is real and checkable. It is thin, though. If the firm list is later corrected or the 48-count turns out to be a club or case pack, the piece dies. Hold it, and re-fetch the announcement for changes before the cadence date.
