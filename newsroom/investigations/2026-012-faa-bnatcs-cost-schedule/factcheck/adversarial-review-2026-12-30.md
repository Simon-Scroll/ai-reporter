# Adversarial review: FPDS and USAspending obligation gap

- Draft: `newsroom/drafts/bnatcs-fpds-usaspending-obligation-gap.md`
- Date: 2026-12-30
- Reviewer: fresh subagent (Claude Opus 5.6). It had not seen the investigation narrative.
- **Recommendation: DRAFT. Do not publish the text as written.** The award-side gap survives. The headline finding also relies on account totals from an earlier period, and that part fails the same-object test. The fixes are textual. If they are made and re-checked, I have no killing objection to the narrower finding.

## What was re-opened live

- `npm run fetch-doc`: FPDS feeds for 693KA826F00053 and 697DCK26F00350, the USAspending award record for 693KA826F00053, the IDV amounts and IDV award records, and the FAA fact sheet. All six SHA-256 hashes match the December 30 evidence file.
- Direct GET: USAspending award record for 697DCK26F00350.
- POST `/api/v2/transactions/`: all 18 child orders, following pagination.
- POST `/api/v2/idvs/awards/`: 18 child awards, one page.
- FPDS ATOM: all 18 orders, paginated. Every entry has parent 693KA726D00003.
- Outside the assigned reading list: two public USAspending endpoints the draft does not cite, `/api/v2/awards/funding/` (both gap orders) and `/api/v2/awards/last_updated/`. The first supports objection 1.
- The constitution was not on the reading list and was not opened. The same-object test applied here is the skill's wording: same population, same period, same definition.

## Claims that survive

- **C1.** FPDS P00003: signed 2026-11-10, funding only, $6,444,000.00, total $28,599,161.00. P00004: signed 2026-12-22, other administrative action, $0.00, same total. Both have status FINAL.
- **C2, award side.** `total_obligation` is 22155161.0. Transactions are 0, P00001, P00002 and P00004, with obligations 8,398,100 + 12,254,847 + 1,502,214 + 0 = 22,155,161. P00003 is absent and `hasNext` is false. The account figure is quoted correctly, but see objection 1.
- **C3.** FPDS P00004: signed 2026-11-18, change order, $107,932.00, total $6,293,121.66. The description begins as quoted.
- **C4, award side.** `total_obligation` is 6185189.66. Transactions are 0 and P00001 to P00003. Last modified 2026-09-18. The account figure is quoted correctly, but see objection 1.
- **C5.** Recomputed independently. FPDS sums to $321,696,257.12, USAspending to $315,144,325.12, and the difference is $6,551,932.00. Sixteen totals match to the cent. On every order the FPDS action amounts also sum to the latest FPDS total, so the gap is not a stale FPDS total field.
- **C6, as a desk record.** The November 22 file lists P00004 at +$107,932. Its 11 listed post-September 15 actions sum to exactly -$861,364.79, the total that file reports, only if that row is included. Git shows the file committed on 2026-11-22, and its public GitHub URL returns 200. The raw API response is not among the files I was given.
- **C7.** The fact sheet has the $12.5 billion and additional $20 billion figures on page 2. The IDV record has `base_and_all_options` 1500000000.0 and recipient PERATON INC.

**Same-object test, award side: passes.** Same order numbers, same parent, same modification series, same retrieval day, and the same measure (cumulative award obligations). The gap equals the missing rows exactly. The other 16 orders reconcile, so a difference in definition is not a plausible explanation.

## Claims that die

### 1. "Award and account totals" both undercount FPDS (`finding`, View paragraph 2)

**Killing objection: different periods.** The account rows for these two orders end at fiscal year 2026, period 12, which is September 2026. The missing modifications were signed on November 10 and November 18, in fiscal year 2027. The account figures could not include them, whether or not the award file was complete.

The draft's own cited IDV record shows the mismatch. `child_total_account_obligation` is $275,277,815.58 and `child_award_total_obligation` is $315,144,325.12. Account data trails award data by $39,866,509.54 across the vehicle, including on orders the draft counts as matching.

The View says the account and award figures "currently agree with each other, and both sit below FPDS". That reads as corroboration and is a timing artifact. Remove the account totals from the finding, or state the September cutoff and say they do not test the November actions.

### 2. "FAA should make the public obligation totals for these two orders match" (View)

**Killing objection: responsibility is not shown.** FAA's side of the record is complete in FPDS: both missing actions are FINAL, with approval dates of November 10 and November 18. Nothing cited shows that FAA caused the omission or can repair it. The row is missing from USAspending, a separate publisher. From background knowledge, not a source retrieved here, Treasury operates USAspending and its contract rows come from FPDS. If so, a dropped row during ingestion is the leading innocent explanation.

The draft never says who runs USAspending or how it gets contract data. It should cite that, present the two files as upstream and downstream rather than independent, and direct the View to the publisher or to both parties.

### 3. "FAA says must be delivered by the end of 2028" (View)

**Killing objection: not the source's words.** The fact sheet says FAA "will deliver" the system by the end of 2028 and calls that an "ambitious goal". It does not say "must". The 2028 date is also missing from the text of C7, which the sentence cites.

## Material omission

**A third modification is missing from USAspending.** FPDS lists 697DCK26F00265 P00005, a $0 change order signed 2026-11-18. USAspending lists that order's P00004 and P00006 and skips P00005.

This does not change C5, because the action is worth $0. It does matter to the story:

- "The two mismatches are the only ones" is true of dollar totals and false of modification histories. The draft should say which it means.
- All three missing rows are dated November 10 or 18. That points to a processing fault more than to anything specific to the two funded orders.
- USAspending does carry other November actions on this vehicle, including November 13, 16 and 19, so a general November cutoff does not explain it.

## Attacks that failed

- **Ordinary lag:** USAspending has later actions on two of the three affected orders (P00004 dated December 22 and P00006 dated December 7). The site reports a last update of 12/29/2026.
- **Pagination or wrong parent:** ruled out on all 18 orders.
- **Allegation of intent or missing money:** none. The draft disclaims both.
- **Claim citations:** C1 to C7 are all declared and all cited.
- **`finding_type`:** `discrepancy` is accurate for the award-side gap.
- **Cadence:** December 24 to December 30 is six days, which meets the minimum.

## Remaining gaps

- No PIID-wide USAspending transaction search was run. The missing rows could sit under another award ID. Run this before publication.
- The sentence that the records "do not include a correction notice" describes only the pages opened. No search for a USAspending data-quality notice is documented. Search, or narrow the sentence.
- I did not check whether USAspending already discloses this kind of omission. If it does, the piece must say so.
- The removal of the consoles P00004 rests on one desk record. Keep the existing caveat.
- The November 22 sum also implies that P00003 on the telecommunications order was already absent 12 days after signing. The draft could say so.
- Draft claim IDs do not match the ledger's (draft C1 is ledger C9, and so on). The November 22 observation has no ledger claim, and ledger C13 is still `provisional`.
- News value is modest. The gap is about 2 percent of FPDS obligations on the vehicle. The stronger angle is a published row that later disappeared, plus three missing rows from the same nine days.

## Required before publish

1. Remove "and account" from `finding`, and rewrite View paragraph 2 with the September 2026 cutoff.
2. Rewrite the View's call to action, with a cited source for who runs USAspending and where its contract data comes from.
3. Replace "must be delivered" with the fact sheet's wording, and add the 2028 date to C7.
4. Disclose 697DCK26F00265 P00005 and limit "the only ones" to dollar totals.
5. Run the PIID-wide transaction search and record the result.
6. Re-check both gap orders on the day of publication, set `status: published`, and pass `npm run validate`.

## Recommendation

**DRAFT.** Not a kill: the $6,551,932 award-side difference is real, exact and reproducible. Not a publish: the stated finding includes a comparison across different periods, and the View assigns FAA a repair the documents do not show is FAA's to make.
