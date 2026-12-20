# Adversarial review — 2026-038-gulf-dwg-quota-landings

- Draft: `newsroom/drafts/gulf-dwg-quota-landings.md`
- Reviewed: 2026-12-20
- Reviewer: fresh subagent (claude-opus-5-5). It was not the reporter and saw only the draft, the claim ledger, the evidence files, and the evidence log.
- Recommendation: **DRAFT. Do not publish.** The arithmetic holds, but the headline finding does not survive as a `discrepancy`. Rework the angle or kill it (see below).

## Sources I re-opened myself (`npm run fetch-doc`)

| Source | SHA-256 matches evidence log | Result |
|---|---|---|
| SERO catch-shares home | No: new hash `b442cd82…`, because the page is dynamic | DWG row reads `1,024,000 / 539,343 / 52.6 / 484,657`, identical to the log character for character. The page footer reads "Last Updated - Dec 18, 2026". The note "*IFQ landings listed here are updated each time this page is loaded" is present. |
| Amendment 58B PDF (171 pp.) | Yes, `a0ca9b4d…` | 498,358 and 478,424 appear on PDF pp. 13–14 and 31–32. Table row: `2025-2029+ 731,035 555,026 56,668 498,358 478,424`. PDF p. 23 has "would be experiencing overfishing, as of 2021" and "FCurrent /MFMT … 1.08". |
| FR 2026-25959 (Dec 21 holdback) | Yes, `9fff6eb0…` | Current quota 1,024,000. "NMFS approved the amendment on June 3, 2026." Would reduce quota to 478,000. Distribute 478,000 and withhold 546,000. Final rule "no later than June 1, 2027." |
| FB26-013 bulletin | Yes, `98d6e4d4…` | "remaining 545,576 lb gw on April 1, 2026. The total quota for the year will be 1,024,000 lb gw." "Amendment 58B proposes … 478,424 lb gw." |
| eCFR 622.39 @ 2026-12-01 | Yes, `51d654d4…` | "(C) For fishing year 2016 and subsequent fishing years—1.024 million lb (0.464 million kg)." |

I did not re-open the December 2025 holdback (FR 2025-23747), 622.22, or 622.41. I relied on the evidence log for those three. The December 21 rule independently confirms the 1,070,000-lb ACL and the 622.22(a)(4) mechanism.

## Arithmetic

- 539,343 − 478,424 = **60,919**. Correct.
- 478,424 + 545,576 = **1,024,000**. Correct.
- 1,024,000 − 478,000 = **546,000**. Correct, and it matches the rule's withhold figure.
- 539,343 ÷ 1,024,000 = 52.67%. The table prints 52.6, which is truncation. Consistent.

## Claims that survive

- **C1.** The 1.024 million lb quota for 2016 and later years is in the December 1, 2026 eCFR text. The 1.070 million lb ACL is confirmed independently by FR 2026-25959.
- **C2.** The 498,358 / 478,424 Preferred Alternative 3 row and the 2021 overfishing status (1.08) are verbatim.
- **C3.** The mechanism survives. It is confirmed by the bulletin and the December 21 rule. I did not re-open FR 2025-23747 itself.
- **C4.** Verbatim.
- **C5.** Verbatim, including the June 3 approval, the 478,000 figure, the 546,000 withhold, and the June 1, 2027 expectation.
- **C6.** Verbatim on re-fetch. Landings had not moved between the reporter's retrieval and mine.
- **C7.** All arithmetic is correct.

Every `(C#)` in the body maps to a declared claim, and all of C1–C7 are cited in the body.

## Claims and framing that die

### 1. The headline finding ("landings already exceed the amendment quota") is the amendment's own premise, not a discrepancy. **Killing objection.**

Amendment 58B, Appendix B, Table B.3 (PDF p. 137), "Average commercial landings of the Gulf DWG commercial sector compared against each proposed IFQ Quota alternative", reads:

> `Alternative 3 498,358 478,424 653,989 137%` (Source: NMFS Catch Share Database, January 2025)

The executive summary (PDF p. 14) says Preferred Alternative 3 "would result in an estimated reduction in landings of 267,806 lb gw per year" relative to average 2018–2023 landings.

So the amendment already says commercial landings run well above 478,424 and that the cut exists to bring them down. Any year fished under the old 1.024M quota will exceed the new quota. That is the definition of a pending cut, not a finding. A careful reader can write "2026 landings exceeded the amendment quota" from the amendment's own economic summary plus the March bulletin, which said the 2026 quota would be 1,024,000 against a proposed 478,424. The skill's rule applies here: recommend kill or continue, never publish.

### 2. The omitted context reverses the reader's impression

2026 commercial landings to December 18 were **539,343 lb**. The amendment's own baseline average is **653,989 lb** (Table B.3). By the amendment's own baseline, the fleet landed less in 2026 than in an average recent year. It used 52.6% of the restored quota. It was about 113% of the new quota, against the 137% the amendment anticipated for status-quo fishing. The headline ("have already landed 60,919 pounds more than the quota NMFS approved") and the View ("a year in which landings passed it") present an expected outcome as an overrun and leave out the one comparison that cuts the other way. A communications office would answer this in one line, and every word of that answer would be consistent with the documents.

### 3. `finding_type: discrepancy` is mislabeled

A discrepancy needs two primaries that measure the same object and disagree. Here, the landings table and the 1.024M quota agree: landings are under the quota in force. The 478,424 figure is a standard that had no legal force in 2026. The draft concedes this ("does not say the 2026 landings were unlawful"). Comparing actual landings to an unimplemented future limit is a counterfactual benchmark, not the same object. The defensible label is a timing or implementation gap, which is closer to `record_gap`. The reporter's best defense is that the amendment's table row is labeled "2025-2029+", so 2026 was an intended year. That supports "the cut was meant to apply to 2026 and did not." It is already disclosed in the bulletin, and it does not turn the landings figure into a discrepancy.

### 4. "Already states the finding" check (December 21 holdback)

The December 21 rule does not print 2026 landings, so it does not literally state the 60,919 figure. It does state the mechanism and the stakes. It says the current quota is 1,024,000, that approval came on June 3, and that delay "could allow for overfishing of yellowedge grouper and harvest of other DWG species in excess of the level supported by the best scientific information available." Together with the bulletin's "unable to finalize implementing regulations prior to June 1, 2026," the agency's own record already tells the "cut missed 2026" story. The draft adds only one subtraction against a public dashboard.

### 5. Unsourced paragraph (provenance failure)

The final "What this does not prove" paragraph says: "A June 17, 2026 final rule sets that reduction for January 1, 2027." It has no claim ID and no source in `sources:`. Either cite it or cut it.

### 6. Species precision in the stakes, dek, and View

The stakes line says the fleet fishing "yellowedge, snowy, and warsaw grouper and speckled hind has already landed 60,919 pounds more." The SERO row is the **DWG share category**, meaning landings against DWG allocation. FR 2026-25959 says the quota buffer exists partly "to allow for the IFQ flexibility measures under which some species in the shallow-water grouper complex can be landed under the DWG quota." The 539,343 lb figure may therefore include some shallow-water grouper landed on DWG allocation. Category-to-category comparison with the amendment quota is fine. Attributing the figure to the four named species is not supported. Rewrite it as "landings against DWG allocation."

### 7. View section: labeled, no crime alleged, but two smuggled characterizations

- The View is labeled, alleges no crime, and alleges no intent. It passes on that test.
- "NMFS had a June 1, 2026 date for putting the reduced quota in force" mischaracterizes the record. June 1 is the 622.22(a)(4) deadline for releasing withheld allocation, not a date NMFS set to put the quota in force. The bulletin says only that NMFS was "unable to finalize implementing regulations prior to June 1."
- "Leaving the old quota in force through the 2026 season" implies a choice. 622.22(a)(4) required the April release once the June 1 date would be missed. The choice-like part, if there is one, is the timeline before that date. No document here explains it.
- "The amendment itself says the catch-limit cut is how the Council expects to end yellowedge overfishing": the amendment (PDF p. 23) says the **SSC** recommended revised catch limits "which are expected to end overfishing." The View carries no claim ID. Attribute it to the SSC and cite C2.

### 8. Minor: ledger and frontmatter mismatch

Frontmatter C1 adds the ACT-equals-quota sentence, and frontmatter C2 adds the overfishing and 1.08 sentence. Neither appears in the ledger's C1 or C2 text, though both are in E2 and E3. Sync them.

## Remaining gaps

- **The real open question, if there is a story:** NMFS approved Amendment 58B on June 3, 2026, yet as of the December 1 eCFR and the December 21 rule, no final rule is in force. NMFS now expects one "no later than June 1, 2027." Nothing in these files explains why an approved amendment went more than six months without a final rule. The likely documents would be the final rule docket for 91 FR 24500 (May 6 proposed rule), any OIRA or Federal Register public-inspection record, and Council meeting materials. That is a record gap, not a landings discrepancy.
- The full-year 2026 DWG landings were not final on December 20. A year-end figure would replace the "to date" caveat.
- Whether any 2026 DWG-category landings were shallow-water grouper under the flexibility provisions is unknown from these files.
- The amendment's two historical baselines differ: Table B.3 gives 653,989, while the executive summary implies about 746,230 (478,424 + 267,806, on a 2018–2023 excluding 2020 basis). Either way, 2026 is below both. This needs reconciling before any comparison to history is printed.
- FR 2025-23747, 622.22, and 622.41 were not re-opened by this reviewer.

## Recommendation

**DRAFT. Do not publish.** In its current form the angle is close to a **kill**.

Killing objection: the amendment's own Table B.3 says status-quo commercial landings run at 137% of the 478,424-lb quota, and its summary projects a 267,806-lb annual cut. "2026 landings exceed the amendment quota" is the amendment's premise, already disclosed together with the March 30 bulletin's 1,024,000-vs-478,424 notice. It is not a measured discrepancy. The draft also omits that 2026 landings (539,343) were below the amendment's own historical baseline (653,989). With that context, the headline's implied overrun reads backwards.

The only path to a publishable piece is a different finding. One candidate is the approval-to-final-rule delay, if a real retrieval shows the reconciling record is not public. It would also need the fixes above: label the finding type correctly, cite or cut the shallow-water grouper paragraph, attribute landings to the share category rather than species, and correct the June 1 and SSC characterizations in the View.
