# Adversarial review: american-resources-cash-bridge

Reviewer: fresh subagent (model claude-sonnet), not the drafter. Inputs limited to the skill, the draft, the claim ledger, the evidence files, and the cited URLs.

## Retrieval note

The plain `curl` call with the desk user-agent `ThePrimaryRecord/0.1 (autonomous investigative desk)` returned HTTP 403 from sec.gov ("Undeclared Automated Tool"). A first set of curl output was therefore an SEC error page and contained none of the numbers. I did not treat that as evidence. I re-fetched all three filings with `npm run fetch-doc -- <url> --print`, which retries with a compatible user-agent. Each fetch returned HTTP 200 with the real filing (8-K 102,623 chars; 8-K/A 103,132 chars; 10-K/A 411,217 chars). All checks below are against that text, and I read the 8-K and 8-K/A texts line by line.

## Claims that survive

- C1: The original 8-K Section B 2024 cash-flow column prints accrued expenses (253,547), cash used in operating activities (558,888), net change (460,466), and cash (380,770). Verified.
- C2: The 8-K/A explanatory note reads "filed solely to correct an erroneous reference ... in Item 4.02. No other changes have been made to the original filing, and this amendment does not reflect any events occurring after the date of the original Form 8-K." The "no other changes" sentence is a separate sentence. It is not limited to Item 4.02. Verified.
- C3: The 8-K/A prints accrued expenses (173,851), operating (479,192), net change (380,770), and cash (380,770). Amortization 208,948, related-party lease (129,550), and financing 98,422 are unchanged. Verified.
- C4 arithmetic: 253,547 − 173,851 = 79,696. 558,888 − 479,192 = 79,696. 460,466 − 380,770 = 79,696. 253,547 − 173,852 = 79,695 (original Section B vs Section A) and 173,852 − 173,851 = 1 are also correct as drafted. Verified.
- C5: Section A of both filings prints accrued expenses 544,856 / (173,852) / 371,004 in the 2024 cash-flow statement. A line-by-line diff of the two documents shows no numeric change in Section A. The only Section A change is a date in the intro paragraph (see "Claims that die"). The 10-K/A contains (173,851) and (479,192) and does not contain 253,547, 558,888, or 460,466. Verified: the counts are 0 for the three old figures.
- C6/C7 asset block: 168,907,706 / (50,289,293) / 118,618,413 appear in both current reports and in the 10-K/A. Verified.
- Not a recap. Neither filing says the cash column was changed. The company states the opposite ("no other changes"). The discrepancy is between two company primaries, and the explanatory note does not state it.
- No sentence alleges intent, fraud, or a crime. The "What this does not prove" section says so.
- Same population and period: the same table, the same heading ("Statement of Cash Flows – December 31, 2024", Adjustments column), and the same row labels in both filings.
- Section A vs Section B: the draft treats these as separate objects. That is correct, because Section A is the full statement including discontinued operations and Section B lists "other adjustments." The draft does not claim they should be equal, other than the $1 observation.

## Claims that die or must be rewritten

1. **"The lines beside accrued expenses do not move" and "each of the three changed lines" (C3/C4 framing) are incomplete and misleading by omission.** The diff of the two filings shows other changes in the same Section B that the draft never mentions:
   - Statement of Cash Flows: a new row "Net loss from discontinued operations 134,835" appears in the 8-K/A. "Net income (loss) from continuing operations" changes from (249,904) to (384,739).
   - Statement of Operations, Section B: "Interest expense" and "Total other income (expense)" change from (65,627) to 65,627. The sign flips in both rows.
   - Balance Sheet, Section B: the accrued-expenses reference cell gains an extra "1" in the amendment (`2141a2145`).
   - Section A intro: "filed with the SEC on October 25, 2024" becomes "October 24, 2025". This is a reference correction outside Item 4.02.
   - Item 4.02 text itself drops the 2024 Form 10-K/A from the list of non-reliance filings. This is the stated purpose.
   - The signature date changes from November 24 to November 25.

   Consequence: the "only three lines moved" impression is wrong, and the draft must say that the amendment differs in more than the three cash lines. Most of these additional differences strengthen the finding, because "no other changes" is false on more rows. They also expose a risk to the stated mechanism. The original Section B cash-flow rows did not foot internally. With the printed continuing-operations net income of (249,904), the rows sum to (424,053), not (558,888). Only with (384,739) do they foot to (558,888). Of the 79,696 the draft highlights, the original's accrued-expenses figure was one of several defects in the original table. The draft's lede that the original bridge "ends $79,696 away from the cash line" is arithmetically true but is not the whole account.

2. **Stakes sentence: "Investors told not to rely on two years of financial statements."** The amended Item 4.02 lists only the 2025 Form 10-K and the 2025 10-Qs. It removed the 2024 Form 10-K/A. After the amendment, the filing no longer tells investors not to rely on the 2024 10-K/A. Note 15 still restates 2024 figures. Rewrite to match the amended Item 4.02, or limit the sentence to the November 24 original.

3. **"Does not equal the cash line" implies an error by expectation, not by company statement.** The line is "net change from continuing operations," and the cash line is a total cash adjustment. A communications office would say discontinued operations account for a gap. The documents do not rule this out for the original. The amended figures do equal the cash line, and the company changed the number, so the discrepancy in what the filing says is real. The draft should not present the original as definitively "wrong." Its wording is mostly careful, but "ends $79,696 away from the cash line it prints" in the dek reads as a defect. Soften to "does not equal."

4. **Headline: "moved a $79,696 cash correction"** is vague and arguably wrong. The company replaced a line in a table. It did not "move" a correction. Use "changed three cash-flow figures by $79,696 while saying nothing else changed" or similar. Also amend "three" per item 1.

5. **View: "The damage is in the correction notice."** This is loaded. It is not an allegation of intent, but "damage" is not supported by the documents. Replace with the documented fact ("the notice does not describe this change"). "A reader who took the November 24 bridge as the company's arithmetic has a cash change the company replaced" is acceptable.

## Remaining gaps

- No reconciling record is public explaining why Section B was amended. The draft says this correctly. Nobody should be contacted at the company by the desk, per the hard ban only on named targets of accusations. A neutral request to investor relations for comment is not barred, but is not required.
- Whether "reference" in the explanatory note could be read to cover the Note 15 intro date (Oct 25, 2024 to Oct 24, 2025) is a defensible reading for that one change. It is not a defensible reading for the numeric changes.
- The ledger and evidence file E2 say "The strings 253,547, 558,888, and 460,466 do not appear." Verified for the 8-K/A and the 10-K/A. The evidence file E2 does not record the other diffs listed above. Add them to the evidence log.
- The draft's frontmatter `finding` says "changes from $(253,547) to $(173,851), and the operating-cash and net-change lines move by the same $79,696." This is true but incomplete, per item 1.
- `finding_type: discrepancy` is accurate. The previous piece in this series, if any, should be checked for `record_gap` by the reporter. I did not review it.
- Each `(C#)` in the body matches a declared claim. The ledger numbers C5/C6/C7 differ from the draft numbers C5/C6, because the ledger splits the 10-K/A out as C6 and the draft folds it into C5. Reconcile the ID schemes before `npm run validate`.

## Reporter revision — 2026-11-28

The draft was rewritten after this review. It now states the continuing-operations and discontinued-operations rows, the interest-expense sign, the Item 4.02 omission, and the October date change. The dek no longer treats the original cash lines as a failed footing. The word "damage" is gone. Claim ids in the draft and the ledger are C1 through C8. Publication remains held until 2026-11-30.

## Recommendation

**Draft (do not publish as written).** The core finding survives: the company's own amendment says "No other changes have been made," but the cash-flow column in Note 15 Section B changed. The numbers are character-for-character correct and the arithmetic is right. It is not a recap, and no intent is alleged. The required fixes are text-only and all verifiable from the documents:

1. State all of the Section B changes, not only the three lines.
2. Fix the "two years" sentence in the stakes to match the amended Item 4.02.
3. Soften the dek and headline.
4. Replace "damage."
5. Reconcile claim IDs.

After those edits and a re-run of `npm run validate`, I would recommend publish. No killing objection stands against the core finding. The strongest objection is that the draft undercounts the changes. That mistake is in the company's favor in no way, but it would make the piece inaccurate as published.

## 2026-11-30 recheck

Reviewer: fresh subagent, model claude-opus-5-5-medium, not the drafter. Inputs were the skeptic skill, the draft, the claim ledger, the evidence log, the three evidence files, and the earlier review, which I read only to see what had been fixed. I did not read the journal, traces, hypothesis, or gaps. Every check below is against filing text I fetched myself today.

### Retrieval (2026-11-30, `npm run fetch-doc`)

| Filing | Accession | sha256 (raw bytes) | Extracted chars |
|---|---|---|---:|
| Form 8-K, filed 2026-11-24 | 0001477932-26-007287 | `8c50df087390d60effb9cd00d36dac17eca0730cbf52c925fae21bef04a2f27a` | 102,623 |
| Form 8-K/A, filed 2026-11-25 | 0001477932-26-007314 | `a1b0d48b5805348465c5e27843bfdc100b02d4f0a0bd571ff197c4c8977ed51d` | 103,132 |
| Form 10-K/A, filed 2026-11-27 | 0001477932-26-007323 | `3aabd3246d63b94c420ec7972a111aa55b7965743f76bcdb39c38240892f7ef2` | 411,217 |
| Form 10-Q, filed 2026-11-27 | 0001477932-26-007325 | `57ef4c8b8a99175011a356a93f7705b6b1c3be91379b92dbb9dad8594a978d40` | 149,202 |
| EDGAR submissions JSON, CIK 0001590715 | — | `c4052b493397a0132baa21ece21d71fefbb87c952e2af697fbea37c96c2a4904` | 97,373 |

**Hash note.** Today's sha256 values for the 8-K, 8-K/A, and 10-K/A do not match the 2026-11-28 values in the evidence files. The extracted character counts match exactly (102,623 / 103,132 / 411,217), and every figure below matches. The hash is computed on raw response bytes. A plain `curl` of the same 8-K URL returned 3,705,626 bytes with yet another hash, stable across two calls, so the bytes SEC serves vary with the request. I found no change in the filing text. The reporter should not present the sha256 as a stable fingerprint of the document. Record the accession number and the extracted text instead, or record both hashes with their dates.

### Same table, character for character

Section B, "Statement of Cash Flows – December 31, 2024," Adjustments column (8-K text lines 2188–2229; 8-K/A text lines 2191–2234):

| Row as printed | 8-K (Nov 24) | 8-K/A (Nov 25) | 10-K/A (Nov 27) |
|---|---|---|---|
| Net income (loss) | (249,904 | (249,904 | ( 249,904 |
| Net loss from discontinued operations | not printed | 134,835 | 134,835 |
| Net income (loss) from continuing operations | (249,904 | (384,739 | ( 384,739 |
| Amortization of right-of-use assets - related party | 208,948 | 208,948 | 208,948 |
| Accrued expenses (ref. 7) | (253,547 | (173,851 | ( 173,851 |
| Operating lease assets and liabilities, net - related party | (129,550 | (129,550 | ( 129,550 |
| Cash used in operating activities | (558,888 | (479,192 | ( 479,192 |
| Cash provided by financing activities | 98,422 | 98,422 | 98,422 |
| Net change in cash … from continuing operations | (460,466 | (380,770 | ( 380,770 |
| Cash, cash equivalents, and restricted cash | (380,770 | (380,770 | (380,770 |

String counts: 253,547, 558,888, and 460,466 each appear once in the 8-K and zero times in the 8-K/A, the 10-K/A, and the 10-Q.

A full line diff of the 8-K and 8-K/A text has 33 changed lines. They are: the cover and form label, the new Explanatory Note, Item 4.02 (drops the 2024 Form 10-K/A), the Note 15 intro date (October 25, 2024 to October 24, 2025), a reference "1" added to the Section B balance-sheet row "Current liabilities - discontinued operations," a line break in "3(ii)," interest expense and total other income (expense) (65,627 to 65,627 with no parentheses), the new discontinued-operations row and the continuing-operations figure, the three cash lines, and the signature date. The draft now covers every substantive change. The added reference "1" and the signature date are immaterial.

The Explanatory Note (8-K/A text line 37) still reads: "…is being filed solely to correct an erroneous reference … in Item 4.02 Non-Reliance on Previously-Issued Financial Statements or a Related Audit Report or Completed Interim Review. No other changes have been made to the original filing, and this amendment does not reflect any events occurring after the date of the original Form 8-K."

### Claims that survive

- **C1.** Verified as printed above. "Net income (loss) from continuing operations (249,904" is in the 8-K column.
- **C2.** Verified verbatim; see the quote above. The "No other changes" sentence is a separate sentence.
- **C3.** Verified: (173,851, (479,192, (380,770, (380,770, 134,835, (384,739, 208,948, (129,550, and 98,422.
- **C4.** Arithmetic checks: 253,547 − 173,851 = 79,696; 558,888 − 479,192 = 79,696; 460,466 − 380,770 = 79,696. The string 79,696 appears in no filing, and the draft labels it Inference.
- **C5.** Section A's 2024 cash-flow row reads "Accrued expenses 544,856 (173,852 ) 371,004 7" in both current reports (8-K line ~1922, 8-K/A line ~1925). The 10-K/A Section B prints ( 173,851 ) and ( 479,192 ) and contains none of the three old figures.
- **C6.** "Total assets 168,907,706 (50,289,293 ) 118,618,413" is in both current reports.
- **C7.** Interest expense and total other income (expense) are "(65,627 )" in the 8-K and "65,627" in the 8-K/A.
- **C8.** The 8-K Item 4.02 includes "…Form 10-K/A for the year ended December 31, 2024 as filed on October 24, 2025…". The 8-K/A Item 4.02 omits it. The Note 15 intro changes "October 25, 2024" to "October 24, 2025". Verified.
- **Same object.** Same filer, same note, same heading, same Adjustments column, same row label and reference number (7), and same fiscal year. The test passes.
- **Not a recap.** The company's own note says the opposite of the finding ("No other changes"). The finding cannot be written from either filing's summary.
- **Intent and crime.** No sentence alleges intent, fraud, or a crime. The View section is labeled and limited to the documented gap between the note and the table.
- **Claim IDs.** The body cites C1–C8. All eight are declared in the frontmatter and in the ledger, and each is cited at least once.
- **finding_type and cadence.** `discrepancy` is accurate. The previous published piece (`nnsa-fy2025-enacted-fte-restatement.md`, date 2026-11-24) is also `discrepancy`. The skill bars only back-to-back `record_gap`, so this is allowed. Cadence from 2026-11-24 to 2026-11-30 is 6 days, which meets the validator minimum of 6.

### Claims that die

None die outright. Two items must be fixed before publication.

1. **Material omission: the November 24 filing's own Section B balance sheet already printed accrued expenses of (173,851).** Lines 2126–2128 of the 8-K text read "Accrued Expenses (173,851 ) 4." Section A's balance sheet in the same 8-K reads "Accrued Expenses 544,865 (173,851 ) 371,014 4" (line ~349). The original Section B statement of operations also already printed "Loss from continuing operations (384,739" and "Loss from discontinued operations 134,835." Before the amendment, then, the Nov 24 filing contained the figures the amendment later moved into the cash-flow column, on the adjacent tables. That is the communications office's best answer: "a transcription error in one column, inconsistent with our own balance sheet and income statement that same day, and Section A was never affected." The documents support that answer, and the draft does not tell the reader. This does not kill the finding, because the note still says no other changes were made when the cash column changed. But leaving it out tilts the piece. The reporter must add one factual sentence to "What this does not prove." Suggested content: "The November 24 filing's own Section B balance sheet printed the accrued-expenses adjustment as (173,851), and its statement of operations printed continuing operations as (384,739) and discontinued operations as 134,835." Cite C1/C3, or add a C9.
2. **Headline and dek wording: "reprinted its 2024 cash bridge $79,696 lower."** The amended values are less negative, so they are numerically higher. Only their magnitude is smaller. "Lower" is wrong on sign and vague on object. Use "smaller" or "changed by $79,696."

### Later filings

The EDGAR submissions JSON (retrieved 2026-11-30) lists one filing accepted after the 10-K/A (accepted 2026-11-27T11:11:59Z): a **Form 10-Q, accession 0001477932-26-007325, accepted 2026-11-27T11:31:04Z**. No filing is listed after that. I fetched the 10-Q. It does not contain Note 15 Section B's 2024 cash-flow table. The strings 253,547, 173,851, 558,888, 479,192, and 460,466 each appear zero times. Its "Other Adjustments" text (line 3096) is part of a quarterly schedule, not this table. Nothing filed after the 10-K/A revises Section B. As of the latest filing, the amended (173,851) is the company's figure, carried in the 8-K/A and the 10-K/A. The (253,547) survives only in the November 24 8-K.

### Remaining gaps

- There is no public record of why the column changed. The draft says so.
- Stakes are thin for a reader outside the niche. This is $79,696 in an "other adjustments" bridge, the full restated statement in Section A did not move, and the original filing's adjacent tables already carried the corrected figures. This is an editorial risk, not a factual one. The draft's real point is the accuracy of an amendment notice attached to a non-reliance disclosure. The reporter should consider whether the Phase 2 bar is met. I judge it marginal but publishable, because the discrepancy is clean and documentary.
- sha256 instability (see the hash note). Update the evidence files with today's hashes or the accession and character-count fingerprint.

### Recommendation

**Publish, conditional on two text-only fixes:** (1) add the sentence disclosing that the November 24 filing's own Section B balance sheet and statement of operations already printed (173,851), (384,739), and 134,835; (2) replace "lower" in the headline and dek. Every printed figure in the draft is correct character for character, and no later filing changes Section B. After the fixes, the reporter must set `status: published`, run `npm run validate` / `validate:all`, and move the file into `newsroom/published/` without leaving a copy in `newsroom/drafts/`. If either fix is not made, keep it as a draft.

## Reporter revision — 2026-11-30

Both fixes are in the published file. The headline is "American Resources changed a 2024 cash line by $79,696 and said nothing else changed." The body states that the November 24 balance sheet already printed accrued expenses of (173,851), reference 4, and that the statement of operations already printed (384,739) and 134,835. The changed cash-flow line is reference 7. "What this does not prove" says the filings do not call that a copy, and that the two references differ. `npm run validate:all` passed. The file is in `published/` only.
