# Adversarial review — 2026-035-tractor-wheels-upc

Draft: `newsroom/drafts/tractor-wheels-upc.md`

Reviewer: fresh subagent, model claude-sonnet-5-5-medium. It did not read the journal or the reporter narrative.

I re-fetched the three sources on 2026-12-15 with `npm run fetch-doc` and checked every number against the extracted text in `.cache/docs/`:

- `404aec6d7d1f3571.txt` is the announcement.
- `1660886f24f908f4.txt` is H-0254-2027.
- `0897ef9454aba1a3.txt` is event 100264.

I did not re-open the FDA advisory (C5, C7 in part). It was not on the required list. Those parts are unverified by me.

## Re-verified against the extracted text

- **Announcement (C1).**
  - 810003512949 appears zero times on the page. `grep -c` returned 0.
  - 810003512925 is printed as "TW 30 Ct Variety Pack ... 30 count".
  - Company date is October 30, 2026 and FDA publish date is November 02, 2026.
  - "all lots and varieties" is in the title, the description and the body.
  - The sentence "UPC codes for the 5 count boxes were corrected on 11/25/2026." is present.
  - The page prints "three consumer complaints ... reported to FDA for choking. No injuries have been reported to date."
  - "Content current as of: 11/02/2026" is present.
- **H-0254-2027 (C2).**
  - Event 100264, Class I, initiated 20261030, classified 20261201, reported 20261202.
  - The product line ends "UPC 30 bars/case: 810003512925 UPC 48 bars/case: 810003512949".
  - The quantity line is "73,036 cases (30 bars/case); 859 cases (48 bars/case)".
  - The code line is "Best by: 10/30/2026 to 8/26/2027".
  - The disclaimer says "you should assume all results are unvalidated".
  - `meta.last_updated` is **2026-12-09**.
- **Event rows (C3).** `results.total` is 8, covering H-0250 to H-0257. The other seven rows carry nine UPCs, and all nine are printed on the announcement:
  - 810003512611, 810003512932, 810003512604, 810003512840, 810003512628, 810003512918
  - 10810003513670, 10810003513694, 10810003513687
  - 810003512949 appears once in the event, in H-0254.
- **Arithmetic (C4).** 859 × 48 = 41,232. 73,036 × 30 = 2,191,080.
- **Distribution (C6).** All rows carry the same pattern: 45 states plus Puerto Rico. The missing jurisdictions are AK, NM, ND, WV, WY, plus DC, which the pattern never lists anyway. The announcement says "nationwide, including Puerto Rico."
- **Window (C7).** The announcement's "10/30/2026 to 8/26/2027" matches the code line.

## Claims that survive

- **C1, C2 (numbers and UPC), C3, C4, C6.** Verified verbatim, except the last_updated defect below.
- **The core observation.** The announcement's identification list does not print 810003512949. H-0254-2027 does print it, with 859 cases of 48 bars. This holds.
- **Same object.** Same firm (Once Upon a Farm PBC), same event 100264, same product family, same dates. The scope is not different in the way that matters:
  - The enforcement rows and the announcement describe one recall.
  - The announcement covers "all lots and varieties".
  - The enforcement code line and the announcement's unexpired window are identical.
  - The distribution difference (45 states and PR versus "nationwide") is disclosed and not used as part of the finding.
- **The "all varieties" defense.** The draft concedes it. If 949 is a Tractor Wheels variety, "all varieties" already recalls it. The piece is about an identifier gap, not an exemption. This framing is honest and survives.
- **Intent and harm.** The draft makes no accusation of intent, concealment, crime or harm. "They do not say the code was left off on purpose" is a negation, not an allegation. I recommend cutting the phrase "left off on purpose" because it plants the idea. It is not a fail.
- **Disclaimer and "(16-5 bars)".** Both are disclosed in the body. The 810003512949 UPC and the 859 figure are read directly from the field, not from the "(16-5 bars)" phrase.

## Claims that die or must be fixed

1. **Last_updated is stated two ways in the draft, and one is wrong.**
   - Body paragraph 3 says "The file's last_updated field is 2026-12-02".
   - The ledger source locator for `enf` says "meta.last_updated 2026-12-02".
   - Both live responses say **2026-12-09**.
   - The C2 text, the later body paragraph and ledger C2 say 12-09, which is correct.
   - The draft contradicts itself, and the `enf` locator is false. A character-for-character failure. **Must fix.**
   - Note also that `last_updated` is dataset-level, not row-level. The draft implies it dates the row. Say "dataset last_updated".
2. **"(16-5 bars)" speculation.**
   - The body offers "Sixteen plus sixteen plus sixteen is 48, which fits ... and '16-5' can also be read as cartons of five".
   - The reading of 16 × 5 = 80 per flavor does not fit 48.
   - The row's other packs print e.g. "(8 cartons/case; 5 bars/carton)", so "16-5" may well mean 16 cartons of 5 bars, which is 80 bars per flavor.
   - Either delete the arithmetic reading or state plainly that the phrase is unexplained and that 48 is not derived from it. The current text invites a reader to treat 3 × 16 = 48 as support, which the record does not give. **Weak. Cut it.**
3. **Mislabeled "shopper list" headline and dek.**
   - The announcement list is of retail UPCs, with 5-, 10-, 20- and 30-count packs.
   - The enforcement row labels the same retail 30-count UPC 810003512925 as "30 bars/case". So the row does not distinguish retail UPC from case code.
   - The 12-digit 949 is therefore not shown to be a different kind of identifier than 925.
   - "Under a UPC the shopper list does not print" is accurate as a literal description. The dek and the View imply an unknown retail pack. The draft partly hedges ("The records do not show ... on a box a parent would hold"). **Keep the hedge in the headline area or soften "shopper".**
4. **Staleness of the announcement.**
   - The announcement carries a 11/25/2026 correction yet "Content current as of 11/02/2026".
   - The announcement was edited after the classification date of 12/01 only in the 5-count UPCs.
   - The draft states this. But it never says that an omission of 949 could simply be a late-corrected company list, or that H-0254's UPC could be a typo (the row's UPC labels are visibly sloppy: "30 bars/case" for a retail pack; "16-5"). The unvalidated disclaimer plus these two label oddities means an enforcement-row data-entry error is a live alternative explanation. The draft lists the disclaimer but not this explanation. **Add it.**
5. **"Class I row puts 859 cases on a 12-digit code the shopper list does not print."**
   - The scope claim is true as worded. Do not extend it to product being in commerce.
   - The draft stops short of that. OK.

## What a communications office would say, consistent with the documents

- "The 48-count is a club or warehouse pack and the 30-count is the retail variety. All varieties are recalled. The enforcement report was prepared by FDA from our recall data. We will update the notice."
- Or: "The 949 line is a data-entry error in the enforcement report."
- Neither is excluded by the records. The draft says so in part.

## Other checks

- **Recap test.**
  - A careful reader could not write this from the announcement's first page alone. The comparison needs the enforcement row.
  - The announcement does not state the discrepancy. The enforcement row does not either. The discrepancy is a real, labeled gap between two official primaries.
  - The reconciling record, such as a firm notice naming 949, was not found in these sources.
- **finding_type.** `discrepancy` is accurate. The draft is a two-primary identifier mismatch, not a "record shows nothing" piece. I did not check whether the previous published piece was a record_gap, since I was told not to read the journal.
- **Claim ledger vs body.**
  - C1 to C7 are all declared.
  - Body citations use C1 to C7, and I found no orphan.
  - C5 and C7 rely on the advisory, which I did not re-open.
- **Frontmatter.** `status: draft`. That is correct for now. It must be `published` before copying to `published/`.
- **View section.** It argues from verified facts and does not allege intent. Acceptable once item 3 is softened.
- **Independence.** The announcement and the enforcement data are separate documents (company text on fda.gov versus FDA's enforcement database). They are not one filing republished. The enforcement report derives from firm-supplied data, so they are not strictly independent origins. The draft does not claim independence.
- **Named firm.** The firm is named. The piece makes no accusation of intent or harm. It says "does not prove".
- **Evidence-file hygiene.** The evidence files record retrieval on 2026-12-08, while the draft sources cite 2026-12-15. The files hold excerpts, not extracts. The `enf` ledger locator carries the stale date. Refresh the evidence copies from the 12-15 fetch.

## Remaining gaps

- No primary says what 810003512949 is: retail box, club pack or case code. Not found in the sources I opened.
- No firm or FDA statement reconciling the lists. No check for a later update to the announcement beyond the 11/25 line.
- The advisory was not re-verified by me.
- No second enforcement snapshot shows whether the row was later corrected. A re-fetch before publication is needed, because the dataset is still "Ongoing" and updated 12-09.

## Recommendation

**DRAFT. Do not publish yet.** Fix the following and re-run `npm run validate`:

1. Correct last_updated to 2026-12-09 in body paragraph 3 and in the `enf` locator, and note that it is dataset-level.
2. Delete or neutralize the 3 × 16 = 48 reading of "(16-5 bars)".
3. Add the data-entry or typo alternative and the "30 bars/case" mislabel on a retail UPC, so readers do not read 949 as a confirmed distinct retail pack.
4. Soften "shopper list" in the headline or dek, or keep it tied to the literal "identification list".
5. Re-fetch the enforcement row immediately before publish to confirm it has not been revised.

With those fixes the core finding is a verified, narrowly stated discrepancy between two FDA-hosted records, with no intent or harm allegation. It is publishable but thin. If the reporter cannot say what 949 is, the stakes line stays "unknown whether it is on a shelf", and it should be weighed against the Phase 2 bar of a reader outside the niche caring.

**Failed claims:** the last_updated 2026-12-02 statement (body paragraph 3 and the `enf` locator), and the 3 × 16 = 48 reading of "(16-5 bars)". No other number or UPC failed.

## Reporter follow-up, 2026-12-15

The five fixes are in the file that was published. Body and locator now say dataset last_updated 2026-12-09. The 16-plus-16 sentence is gone. The "what this does not prove" section states that the row's "30 bars/case" label and the unvalidated disclaimer leave a data-entry error open. The headline and table say identification list. The advisory was re-fetched the same day: sha256 `8688b06a8b29df97cd93104b5d48ee7b2a6940cf703dd12deb9a4bf5cd997694`, content current 11/03/2026, no UPC, and the word injury does not appear. The enforcement row was not revised between the skeptic's fetch and publication.
