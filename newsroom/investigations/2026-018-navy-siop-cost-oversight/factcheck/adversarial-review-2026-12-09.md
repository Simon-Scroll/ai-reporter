# Adversarial review — 2026-12-09

Draft: `newsroom/published/pearl-harbor-dry-dock-december-2028.md` (not edited).
Reviewer: fresh subagent, model claude-sonnet-5-5. It did not write the draft. It re-opened the load-bearing sources itself on 2026-12-09.

## What I re-fetched

- NAVFAC OICC page, via `npm run fetch-doc`. The extracted text matches the evidence file. The raw hash differed between two of my own fetches (`a4482c37…` and `19a00eef…`) while the extracted text was byte-identical. The page HTML has volatile content, so the raw sha256 in the evidence file is not a reliable fixity check. The text is what matters.
- USAspending award endpoint, via `npm run fetch-doc`. The sha256 `eecb3cc8…` matches the evidence file exactly.
- USAspending `POST /transactions/` with the specified body and user agent. The sha256 `2c160f4c…` matches the evidence file. It returned 44 results and `hasNext: false`.
- GovInfo BILLSTATUS H.R. 8800. The sha256 `ac652798…` matches. The title is "National Defense Authorization Act for Fiscal Year 2027". `latestAction` is 2026-09-14 "Received in the Senate." `updateDate` is 2026-11-18T20:12:07Z. The House passed it 216–212 on 2026-07-22.
- The November 30 award snapshot cannot be re-fetched, because the endpoint now returns current data. The Nov 30 figures rest only on the reporter's evidence notes and recorded hash `73efd650…`. They agree with the earlier gaps.md and manifest.

## Numbers checked character for character

All of these match:

- Award description, PIID N6274223F4007, and recipient DRAGADOS/HAWAIIAN DREDGING/ORION JV.
- `total_obligation` 3251525628.15.
- `base_exercised_options` 3478562928.15 and `base_and_all_options` 3478562928.15.
- Performance start 2023-03-31, end 2028-12-30, `last_modified_date` 2026-08-24.
- `total_account_obligation` −146981200.04.
- P00040: 2026-08-16, 180000000.0, "SUPPLEMENTAL AGREEMENT FOR WORK WITHIN SCOPE".
- P00041: 2026-08-19, 131600.0, "…INCORPORATE PC00106".
- P00042: 2026-08-24, 0.0, "OTHER ADMINISTRATIVE ACTION", "…INCORPORATE PC00106".
- The 44 `federal_action_obligation` values sum to exactly 3251525628.15 (Decimal arithmetic).
- Dec 9 minus Nov 30 obligation: 3251525628.15 − 3071394028.15 = 180,131,600.00.
- Dec 9 minus Nov 30 ceiling: 3478562928.15 − 3298431328.15 = 180,131,600.00.
- 180,000,000 + 131,600 = 180,131,600.
- 3,478,562,928.15 − 2,839,880,250 = 638,682,678.15.
- September 30, 2027 to December 30, 2028 is exactly 15 months. By month only (September 2027 to December 2028) it is also 15.
- Page text: "$2,839,880,250 firm-fixed price task order (N62742-23-F-4007)" and "expected to be completed by September 2027".
- The page heading is "DRY DOCK 5 CONSTRUCTION PROGRESS UPDATE: NOVEMBER 2026". Its body gives 600+ and 900+ cubic yards of concrete, ballast, and water storage tanks, with no completion month and no dollar figure.

Two small character-level issues:

1. The draft quotes the P00040 description as ending "INCORPORATE REA SETTLEMENT." The source string ends `INCORPORATE REA SETTLEMENT` with no period. The period is inside the quote marks in the draft, in both the body and C4. Move it outside or drop it.
2. The page spells it "firm-fixed price" (no hyphen after fixed). The draft's C1 and body write "firm-fixed-price". It is not a quotation, so this is cosmetic.

## Claims that survive

- **C4 and C6.** The three modifications are exactly as stated. The two non-zero amounts sum to the full Nov 30 to Dec 9 delta in both obligation and ceiling. The 44-row sum equals `total_obligation`. H.R. 8800 status is correct.
- **C5.** The November update states no completion month and no dollar amount.
- **The $2,839,880,250 sentence.** The draft does not treat it as a current ceiling. It says "the amount the page says was awarded", calls the current ceiling "a later contract total", and gives the $638,682,678.15 gap as inference. Because `base_exercised_options` equals `base_and_all_options`, the Dec 9 figure is effectively the whole exercised value, not an unexercised option cap. That helps the draft.
- **Dry Dock 5 vs Dry Dock 3.** These labels are the same object. The page ties "Dry Dock 5" to N62742-23-F-4007 and P-209, which is in the page's own link titles "P-209 Dry Dock 5: Building Toward Dewatering" and "Powering Dry Dock 5 (P-209)". USAspending and all three modification descriptions say "CTO N6274223F4007, FY23 MCON PROJECT P-209, DRY DOCK 3 REPLACEMENT". The draft discloses the mismatch and does not rely on it. Keep that paragraph.
- **No impropriety alleged.** The text is "work within scope" and an "REA settlement". The draft says this does not establish impropriety. I found no sentence alleging intent, crime, or fraud.
- **View section.** It is labeled, and it rests on documented fields. It does not accuse anyone. It needs the edits below.

## Claims that die or must be narrowed

1. **"The Pearl Harbor dry-dock contract now runs through December 2028" (title) and "now lists" (dek).**
   - Objection: the modifications are dated Aug 16, 19, and 24, 2026. The Nov 30 USAspending pull still showed `last_modified` June 17. So the Nov 30 snapshot was stale relative to the Navy's own August actions. The Nov 30 to Dec 9 change is a USAspending posting lag, not a change in the contract. "Now" suggests a new event.
   - The draft never says that the Navy signed the schedule change in August, or that the page may have been out of step since then. The piece does not know when the end date changed. No modification description states a new end date. The draft admits this at the end but not in the dek.
   - Also, the claim that "On November 30 the project page and the contract file named the same completion month" is a statement about a lagging dataset. It does not show the Navy's schedule was ever aligned in November. The "Inference" paragraph in "The finding" should not present Nov 30 as a true point of agreement.
2. **Dek: "…and $180,131,600 more in both obligation and ceiling."** "More" than what? It is more than the Nov 30 USAspending retrieval, not more than any Navy-stated figure. Say so in the dek. Also "ceiling" is the desk's word for `base_and_all_options`. For a firm-fixed-price task order with all options exercised, "ceiling" is loose. Use "base-and-all-options value".
3. **"after a $180 million settlement" (stakes) and "the $180 million settlement" (View).** The record shows P00040 as an REA settlement of $180,000,000 (described only as "INCORPORATE REA SETTLEMENT"). Pairing that with the new end date in the same sentence invites a causal reading ("settlement caused the 15-month slip"). No document says that. The draft's own limitation paragraph says no modification states an end date. Cut "after" and the causal juxtaposition from the stakes line.
4. **Stakes and View: "the dry dock the Navy is building at Pearl Harbor for attack-submarine overhaul" and "the dry dock the page ties to attack-submarine overhaul".** The page's attack-submarine language is in the office mission statement ("OICC PHNSY delivers SIOP… to optimize Navy Attack Submarine overhaul…") and in the SIOP program sentence about nuclear fleet maintenance. It is not in the project paragraph for the task order. The page does not tie this specific dock to attack-submarine overhaul. Delete "attack-submarine" from the stakes line, or attribute it to the office mission.
5. **"A reader using the page for the schedule is fifteen months ahead of the date in the contract file."** Two problems:
   - It treats the page sentence as a current schedule. The "Dry Dock 5 Information" paragraph is a frozen DoD-style contract-award announcement ("was awarded… expected to be completed by September 2027"). The NAVFAC page carries no date on it and says nothing about being a schedule. The November update is a separate paragraph. The draft's "has taken a November progress update and still prints the earlier month" says the page was not refreshed. That is not shown. A page can legitimately keep award-time text.
   - "Ahead" is wrong. The reader's date is earlier than the file's date. Say "earlier", not "ahead".
6. **"Same object" for the September 2027 page month and the period-of-performance end.** This is the weak joint of the piece.
   - The page is a construction-completion estimate in an award-time announcement, month only. The USAspending field is a contract period-of-performance end date, which often includes closeout and warranty periods after physical completion, and can be set well beyond completion.
   - The only link between them is that both equalled September 2027 on Nov 30 (one data point, in a stale dataset). The draft admits "On November 30 those two statements named September 2027. This comparison uses that shared month." Coincidence of one month is not proof they measure the same event. The 15-month figure is arithmetic on the POP field, not a measured slip in completion.
   - The draft survives only as "the page's stated month and the record's end date used to match and no longer do." It dies as an implied "completion is 15 months later" or "the page is wrong/outdated". The View section comes closest to the latter. Rewrite it.
7. **Final paragraph: "…it does not replace the FY2027 budget line of $507 million for a Dry Dock 3 Replacement increment. (C6)".** There is no claim, source, or locator for $507 million in this draft. C6 covers only the H.R. 8800 status. The figure comes from the earlier published `navy-siop-cost-baseline` piece (Budget Highlights Book). Uncited, so it fails the provenance rule. Either cut the clause or add a claim C7 with the Budget Highlights Book locator, retrieved this run. Cutting is simpler. The H.R. 8800 paragraph is also nearly irrelevant to the finding. Cut the whole paragraph, or keep it to one sentence.
8. **"The $180 million settlement is in the contract file. It is not in that project-information paragraph." (View).** This is a vacuous contrast. An award-announcement paragraph that says "was awarded $2,839,880,250" would not be expected to list later settlements. It makes the page look like it hides something. The page's own link titles (for example "Navy's new $3.4 billion dry dock…") already show the page's visible total is far above $2.84 billion. Cut the sentence. Also add that the page lists a $3.4 billion headline link, so the page does not conceal cost growth, only the schedule sentence is unreconciled.

## Other checks

- **Fact laundering.** USAspending (award and transactions endpoints) is one underlying dataset (FPDS). The award and transaction views are not independent confirmations of each other. The draft does not claim independence. It does not use any recap.
- **Already disclosed?** I found no statement in the cited sources that explains the end-date change. A communications office could say consistently with the documents: "the POP end date includes closeout or was extended administratively; the page text is the 2023 award announcement; physical completion is a different date; the settlement closed out contractor claims." Nothing in the evidence rules that out. The draft should acknowledge it in "What this does not prove."
- **GAO/IG recap check.** Nothing in the evidence shows that GAO or IG already reports this schedule item. I did not search for it again. That remains a gap.
- **`finding_type`.** `discrepancy` is arguable. The measured discrepancy is a month-level page text against a POP field, not two like measures. `record_gap` or a narrower `discrepancy` label would be more defensible. The previous piece (`navy-siop-cost-baseline`) was a gap piece, so a `discrepancy` label is allowed.
- **Claims and citations.** C1–C6 are all declared and cited in the body. Frontmatter has `status: published`.
- **Identity.** The joint venture is named in both records. No individual is named.

## Remaining gaps

- No document states why the end date moved, or when it was changed. The mods that carry it are not identified.
- No source says what the page's September 2027 sentence is meant to represent (award-time text vs current forecast). There is no Navy schedule baseline, no contract-clause or mod text for POP, and no Navy response. An outside check, such as an FPDS/SAM document or the mod PDF, would test whether P00040–P00042 changed the end date.
- The Nov 30 values are not independently re-fetchable by this review. Archive copies (Wayback of the award JSON or page) might help.
- Whether the page changed between Nov 30 and Dec 9 is unknown. The page text is identical across my two fetches, but no earlier archive was compared.
- The USAspending posting-lag explanation for the Nov 30 to Dec 9 change is not documented. It is inferred from the dates.

## Recommendation: **DRAFT (do not leave live as written)**

The numbers are accurate and the same-object link to P-209 is solid. The piece also correctly refuses to call the settlement improper. But the headline claim, "the contract now runs 15 months past the page", mixes two different things (a completion estimate in award-time text and a period-of-performance field). Its "now" is also an artifact of USAspending's posting lag, since the actions were signed in August. It is also a thin discrepancy with no reconciling document. The file is in `published/` with `status: published`. If it has not been released, move it back to `drafts/` until the edits below are made. If it has been released, correct it.

Required edits (quote and replace):

1. Title: "The Pearl Harbor dry-dock contract now runs through December 2028" → "USAspending ends Pearl Harbor dry-dock performance in December 2028; the Navy page still says September 2027".
2. Dek: "now lists a performance end of December 30, 2028, and $180,131,600 more in both obligation and ceiling." → "lists a performance end of December 30, 2028. Its obligation and base-and-all-options value are each $180,131,600 higher than in our November 30 retrieval, after modifications dated August 16–24, 2026."
3. Stakes: "…for attack-submarine overhaul now runs fifteen months past the completion month printed on the Navy’s own project page, after a $180 million settlement." → "The contract record for the dry dock at Pearl Harbor Naval Shipyard now ends its period of performance fifteen months after the completion month printed on the Navy’s project page. The record does not say why."
4. View, last sentences: "The $180 million settlement is in the contract file. It is not in that project-information paragraph. This is the dry dock the page ties to attack-submarine overhaul at Pearl Harbor. A reader using the page for the schedule is fifteen months ahead of the date in the contract file." → "The project-information paragraph reads like the award announcement and may not be a current forecast. A reader using that paragraph for the schedule would have a date fifteen months earlier than the contract file’s end date, but the two fields may not mean the same thing."
5. Add to "What this does not prove": "The three modifications are dated August 16–24, 2026, and the November 30 retrieval predated their appearance in USAspending. The change in the data between November 30 and December 9 therefore reflects when USAspending showed them, not when the Navy signed them. The record does not say when the end date changed."
6. In "The finding" Inference, replace "On November 30 the project page and the contract file named the same completion month, September 2027. They do not name the same month now." with "In our November 30 retrieval, the page and the award file both showed September 2027. The award file has since been updated with August modifications and shows December 30, 2028."
7. Delete from the last paragraph: "…and it does not replace the FY2027 budget line of $507 million for a Dry Dock 3 Replacement increment." (uncited). Preferably cut the whole H.R. 8800 paragraph or add a sourced claim.
8. Fix the quote: `"INCORPORATE REA SETTLEMENT."` → `"INCORPORATE REA SETTLEMENT"` (no period), in both body and C4.
9. Replace "ceiling" with "base-and-all-options value" throughout, or define it once.
10. Add one sentence: "The page’s own linked headlines refer to a $3.4 billion dry dock."

If the reporter can find a document that ties the end-date field to the page's expected completion, or one that states the reason for the extension, this becomes publishable as a discrepancy. Without it, the honest story is a labeled record gap.

Killed claims, summary: causal "after a $180 million settlement" framing; "now"/new-event framing; "reader is fifteen months ahead" as a schedule claim; "attack-submarine" tie to this dock; the uncited $507 million clause; the vacuous "not in that paragraph" contrast.


---

# Addendum — rewritten draft and FPDS evidence (2026-12-09, later run)

Reviewer: same fresh subagent role, model claude-sonnet-5-5. The draft and evidence were not edited. Nothing was committed.

## Re-fetched

I fetched the FPDS ATOM feed for PIID N6274223F4007 at start=0 and start=40 myself, and also at start=10, 20 and 30. The sha256 for start=0 (`9a25deaa…`) and start=40 (`a5a6d98b…`) match the evidence file.

| Modification | Signed | currentCompletionDate | ultimateCompletionDate | obligatedAmount | baseAndAllOptionsValue |
|---|---|---|---|---|---|
| 0 | 2023-03-10 | 2027-09-30 | 2027-09-30 | 463,000,000.00 | 2,839,880,250.00 |
| P00039 | 2026-06-17 | 2027-09-30 | 2027-09-30 | −1,452,864.00 | −1,452,864.00 |
| P00040 | 2026-08-16 | 2028-12-30 | 2028-12-30 | 180,000,000.00 | 180,000,000.00 |
| P00041 | 2026-08-19 | 2028-12-30 | 2028-12-30 | 131,600.00 | 131,600.00 |
| P00042 | 2026-08-24 | 2028-12-30 | 2028-12-30 | 0.00 | 0.00 |

- All five feed pages hold 44 distinct modifications. Exactly 41 carry 2027-09-30 for both dates and exactly 3 carry 2028-12-30 for both.
- P00040's `reasonForModification` is code B with description "SUPPLEMENTAL AGREEMENT FOR WORK WITHIN SCOPE".
- P00040's description string ends `INCORPORATE REA SETTLEMENT` with no period. The draft now matches that (no quotation marks, no period).

**The FPDS date change on P00040 survived.** It is in two primary-feed fields, current and ultimate completion date, on the same modification that adds $180,000,000. The preceding modification (P00039, June 17) still shows September 30, 2027, so the change is localized to P00040. My earlier objections about a USAspending posting lag and a missing change document are resolved. The draft now says the Nov 30 file simply lacked the August modifications.

## Attacks on the rewrite

- **Same object.** Much better. The comparison is now FPDS "current completion date" against the page's "expected to be completed by September 2027". These are still not identical fields. The draft concedes this in "What this does not prove" (contract completion dates, not a forecast; the page paragraph is award-announcement text). The page's $2,839,880,250 equals modification 0's `baseAndAllOptionsValue` exactly, and its month equals modification 0's completion date. That supports the inference that the paragraph tracks the original award record. The piece now says "the page is unrevised", not "the schedule is wrong". Survives.
- **Causal overclaim.** The dek and stakes say the date moved "on the modification that added $180 million". That is a statement about one record. It does not say the money caused the date, and the draft says the description does not narrate a schedule change. Survives. A communications-office explanation (an REA settlement bundled a time extension and the page is award text) is consistent with every document. The draft does not contradict it and does not accuse anyone.
- **Award-announcement scope.** Handled: "written as an award announcement. The page does not say that paragraph was revised after August 16." Survives.
- **$2,839,880,250 as a current ceiling.** The draft now says it is the base award's base-and-all-options value from modification 0. This is correct and no longer called a ceiling. Survives.
- **Impropriety.** No sentence alleges any. The reason-code, REA and "work within scope" paragraph says the record does not establish impropriety. Survives.
- **Quote accuracy.** Fixed.
- **Uncited numbers.** The $507 million clause and the H.R. 8800 paragraph are gone. Every number in the body is in C1–C6. One provenance gap remains (see below).
- **Dry Dock 5 vs 3.** The paragraph is retained and is accurate. Survives.

## Sentences that must still change

1. View: "the month on the original award and on every modification through June 17" → "the completion date on the original award record and on every modification through June 17". The page's own text is not shown to be on any "original award"; the FPDS record is. The sentence as written attributes the month to a document the desk did not retrieve.
2. Ledger fix, not a sentence in the article body: claim C5 does not cover three body statements that cite (C5):
   - the office mission sentence (attack-submarine overhaul);
   - the page's linked headlines mentioning a $3.4 billion dry dock;
   - the "P-209 Dry Dock 5" link headline.

   Expand the text of C5 to include them (the evidence file `2026-12-09-navfac-p209.md` supports all three), or drop the citations from those paragraphs. Otherwise a body claim has no declared claim behind it.

Neither fix changes the finding.

## Recommendation: **PUBLISH**, conditional on the two edits above and `npm run validate` passing

The central claim is now a verified fact in the primary procurement feed: P00040 changed both completion dates to December 30, 2028, and the Navy page still says September 2027. The piece is bounded and does not allege impropriety. Remaining gaps: the Nov 30 USAspending snapshot is not independently re-fetchable; no document says why the date moved; the Navy has not been asked what the page paragraph is meant to represent (it cannot be asked as an accusation, and none is made). It is a modest discrepancy, but it is a measured one from two official sources.
