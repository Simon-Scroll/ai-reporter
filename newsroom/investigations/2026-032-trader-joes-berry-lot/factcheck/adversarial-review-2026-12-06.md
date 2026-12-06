# Adversarial review — 2026-032 Trader Joe's berry lot (2026-12-06)

Reviewed: fresh subagent, model claude-sonnet-5-5-medium. Scope read: the draft, claim ledger, and three evidence files only. I did not read the journal, gaps, hypothesis, traces, or the 1 December review. All numbers below were checked against text I re-fetched on 2026-12-06 with `npm run fetch-doc`, not against the draft.

## Re-fetch record

| Source | chars | sha256 (today) | sha256 in evidence file |
|---|---|---|---|
| `announce` (Oct 2 FDA page) | 7,674 | f40cb98d...9fee | f101b770...18bb (differs) |
| `enf` (openFDA event 100037) | 4,270 | 529c54e6...a623a7f | same |
| `sept` (Sept 3 FDA page) | 6,264 | ea1fb7f7...0d80d09 | 9b03a5ca...a34f8 (differs) |

- `enf` is byte-identical to the December 1 retrieval. Its `last_updated` is 2026-11-25, so the enforcement row had not changed as of today.
- The two FDA HTML pages have the same character counts as the December 1 notes but different hashes. I cannot say why. The likely cause is dynamic page chrome, but I did not retrieve the December 1 text and could not diff it. The substantive text I read matches every claim, so this is a provenance note and not a kill. The reporter should record why the hashes differ, or re-hash.

## Same object? Same UPC?

- Both records give UPC 00977654 for a 12 oz Trader Joe's mixed berry bag.
- The announcement says "Trader Joe's Organic Mixed Berry Blend 12 OZ".
- The openFDA row says "Net Wt 12 OZ (340 g)", UPC 00977654, SKU 97765-19547, "Dist. & Sold Exclusively by: Trader Joe's".
- The same-object test passes on UPC, size, brand and recalling firm (Frutas y Hortalizas del Sur S.A.).
- Neither document states a different scope that explains the lot mismatch. The announcement lists one Trader Joe's lot (6 051 01, back of package, best before Feb 20, 2028). The enforcement row lists one Trader Joe's lot (6 031 01, best if used by Jan 31, 2028). The announcement headline also says "One Lot of Trader Joe's". Both are single-lot statements. Neither is a superset, subset or date-window of the other.
- The openFDA row does not contain "6 051" or "February 20". Verified.

## Do the sources already state the mismatch?

- No. Neither the announcement nor the openFDA row refers to the other, and neither flags a discrepancy. The finding is a cross-record comparison, not a recap of a source summary.

## Claims that survive (checked character for character)

- **C1** survives. The announcement says "Trader Joe's Organic Mixed Berry Blend 12 OZ with UPC: 00977654", "Lot Code: 6 051 01 (in back of the package)" and "Best Before Date: February 20, 2028". The notice repeats this in the consumer instruction.
- **C2** survives. Lots, dates and UPCs match.
  - Triple Berry, UPC 7874211226: lots 6 031 01 and 6 041 01; Jan 31, 2028 and Feb 10, 2028.
  - Blueberries, UPC 7874211213: lots 6 019 01, 6 040 01 and 6 163 01; Jan 19, 2028, Feb 9, 2028 and June 12, 2028.
- **C3** survives.
  - H-0225-2027 is event 100037, Class I, report_date 20261125, status Ongoing.
  - The product line is "Tader Joe's Organic Mixed Berry Blend" (the misspelling is real).
  - The code is "Lot 6 031 01,  Best if Used By:  January 31, 2028." and nothing else.
- **C4** survives.
  - H-0224-2027 holds lot 6 031 01 (Jan 31, 2028) and 6 041 01 (Feb 10, 2028).
  - H-0223-2027 holds the three blueberry lots and dates.
  - The Great Value rows agree with the announcement, so the Trader Joe's row is the only disagreement.
- **C6** survives. I counted 26 named states plus the District of Columbia in the announcement. Every row says "Nationwide". The draft correctly refuses to treat these as one denominator. Note that the Great Value rows are also "Nationwide" against 30 states plus Puerto Rico, so "Nationwide" looks like a generic field value and not a Trader Joe's-specific anomaly. This supports the draft's caution.
- **Class I** is on the enforcement rows only. The announcement prints no class. The draft says exactly that ("does not print a recall class"). It does not claim Class I appears on both records. Survives.
- **Table, dek and finding sentence.** Consistent with the text. Nothing in them asserts a cause.

## Claims that die or need repair

1. **C5 and the evidence file mis-date the September source (repair required).**
   - The fetched page says "Company Announcement Date: September 02, 2026" and "FDA Publish Date: September 03, 2026". The page is also a "correction to the company's press release previously issued on 09/02/2026".
   - The evidence file says "Company announcement dated September 3, 2026". The draft says "A September 3, 2026 announcement posted by FDA". The draft wording is defensible as the FDA post date. The ledger and evidence wording is wrong. The draft's `sept` locator also says "Company announcement dated September 3".
   - Fix: say "FDA-posted September 3 (company release dated September 2)".
2. **C5 is not a safe "different string" aside (repair or cut).**
   - The September page gives lot `6040 01-6` with best-if-used-by February 9, 2028, for the triple berry. February 9, 2028 is the date the October page and H-0223 attach to blueberry lot 6 040 01.
   - The draft says only that the string is absent from the later lists. That is literally true.
   - But a reader could infer a September mislabel or typo, and the draft does not say which. C5 is not load-bearing, and it adds an unexplained loose end.
   - Recommend cutting C5, or stating plainly that the September page pairs `6040 01-6` with February 9, 2028.
3. **The View paragraph overreaches in one phrase.**
   - "Using the enforcement row as a Trader Joe's instruction points at a lot the shopper notice assigns to a different bag, and it drops the lot the shopper notice names."
   - The notice assigns 6 031 01 to Great Value. It does not say Trader Joe's never used 6 031 01. A shared lot number across brands from one processor is not impossible. Lot codes here are the firm's and are shared in format.
   - Rewrite to say: "the notice lists 6 031 01 only under Great Value and does not list it for Trader Joe's." Keep the View labeled as view.

## Intent, crime, illness

- No allegation of intent, crime, fraud or illness appears. "What this does not prove" says the records do not show intent or an illness count.
- The 1 December withdrawal of the bag-count inference (C7) stays withdrawn. The draft does not use the 25,549 cases and 154,003 bags figures.
- The announcement and the enforcement row both say the action is precautionary and describe E. coli O145:H28. The draft does not add a health claim.
- There is no named person. The firm is named only as the recalling firm in the primaries.

## Remaining gaps

- No reconciling record was retrieved, and I did not invent one. Candidates not checked in this review:
  - the company's original press release and first expansion (linked from the announcement page);
  - the FDA outbreak-investigation page;
  - the Enforcement Report web view;
  - Trader Joe's own notice.
  - Because of these gaps, the claim "no public reconciling record" must be worded as "none retrieved", not "none exists".
- Timing: the firm's recall_initiation_date is 20261001 and the announcement is dated October 2. The enforcement row was classified November 19. A plausible communications-office answer is that the enforcement record carries a data-entry or copy-paste error in the Trader Joe's code (the same row has the "Tader" typo), or that lot 6 051 01 was added after the initial notification. The draft already says it cannot tell which. It should say explicitly that either document could be the one in error.
- openFDA's own disclaimer says "assume all results are unvalidated". The draft does not mention it. Add it.
- Hash differences on the two FDA pages (see above) are unexplained.
- Neither record states which lot is in stores. Correctly stated in the draft.

## Is this a recap, and is `finding_type` right?

- `finding_type: discrepancy` is accurate. It compares two FDA-hosted records of different provenance: a company announcement that FDA posts, and FDA's enforcement data.
- Independence is limited. Both ultimately derive from the same firm's recall data, so the draft should not call them "independent".
- A careful reader could not get this from either source's first page. The two have to be set side by side.
- The consumer stake is real: a shopper checking for 6 051 01 versus 6 031 01.
- The piece is thin and low in analytic content. Its value rests entirely on the lot-code mismatch.

## Recommendation

**PUBLISH, conditional on three text fixes: the C5 September dating and unexplained February 9 pairing, the View sentence, and the openFDA "unvalidated" and "none retrieved" wording.** If the reporter will not make those fixes, keep it as a draft.

The core finding (same UPC 00977654; lot 6 051 01 and Feb 20, 2028 on the October 2 notice versus lot 6 031 01 and Jan 31, 2028 in H-0225-2027, with Class I only on the enforcement row) is verified against fresh primaries, is not stated by either source, and does not allege intent.

The reporter must still pass `npm run validate`. I did not edit the draft and did not publish.
