# Adversarial review: 2026-041 Talbott retention instruction

- Reviewer: fresh subagent (claude-sonnet-5-6)
- Date: 2026-12-27
- Draft: `newsroom/drafts/talbott-retention-instruction-change.md`
- **Recommendation: KILL the finding. Do not hold it for December 30.**

## Sources re-opened

All retrieved with `npm run fetch-doc`. Each sha256 matches the hash in the evidence note.

- D.D.C. Doc. 209 (17 pages, `36b0b5dd…`)
- WHS Volume 2, Change 2 (41 pages, `f6d4b798…`)
- Dkt. 48-28, Volume 2, Change 1 (41 pages, `570c9a64…`)
- D.C. Circuit No. 25-5087 (107 pages, `6c6cce8c…`)
- EO 14183, 90 FR 8757 (`95331ad7…`)
- DoD instructions index (`1888ef15…`)
- The `613003_vol02.PDF` and `130028p.pdf` URLs, both HTTP 404

## Killing objections

### K1. The headline and dek attribute to Doc. 209 something it does not say

- The dek says the court "said the Talbott injunction still requires the June 2022 retention instruction." The headline says "the court said the old instruction stands." The View says the opinion says the injunction "still requires the June 2022 retention instruction."
- Doc. 209 is about birth-sex standards and reinstatement. It denies a stay. It makes no ruling about Volume 2 or medical retention.
- What "stands 'unchanged'" on page 1 is the injunction, not an instruction.
- The page 1 sentence reads: reinstate an earlier military policy, identified by number, title, and date, **"that permits Plaintiffs to serve in their self-identified gender."** The draft and C1 cut the sentence before that clause. The clause points to DoDI 1300.28 (footnote 6: it "governs identification in DEERS"), not to the medical retention volume.
- Page 15 restates the obligations as maintaining the status quo, "**including DoDI 1300.28**." The draft's "including" is followed by Volume 2 instead.
- Volume 2 Change 1 appears only inside the page 5 quotation of the March 2025 order (Dkt. 88). That quotation lists it after "**e.g.**," as one example of the status quo "that existed immediately before" EO 14183. The draft replaces "e.g." with "including" and drops the qualifier. Footnote 6 confirms these are "examples."

It is a fair inference that Dkt. 88's list still operates for covered plaintiffs. It is not something Doc. 209 "said" on December 26.

### K2. The two texts govern different populations, so there is no discrepancy

- The injunction covers only the named plaintiffs who are currently serving (D.C. Circuit). Doc. 209 reads that as those serving when the injunction issued.
- Change 2 is a department-wide instruction. It governs everyone else.
- Nothing retrieved requires DoD to withdraw, amend, or annotate a general instruction because a few named plaintiffs are protected from it.
- Change 2 took effect February 6, 2026, **while the injunction was stayed**. The D.C. Circuit stayed it on December 9, 2025 (opinion page 9; Doc. 209 page 6). The mandate returned November 17, 2026 (Doc. 209 page 6). The draft omits both the stay and the mandate.
- A communications office answer fits every document: "We lawfully updated the instruction during the stay. It applies to non-plaintiffs. We do not enforce it against covered plaintiffs."

The skill asks whether the incompatibility involves the same population. It does not.

### K3. Nothing shows the posted bar is being applied to any plaintiff

- Doc. 209 shows the opposite on the dispute that is live. Plaintiffs are receiving return-to-duty notices (pages 6-7). The fight is over requiring them to serve in their birth sex, under HQDA EXORD 175-25 guidance, and over reinstating those who separated.
- The stakes paragraph puts the eight separated plaintiffs next to the medical bar. No document connects them.
- The draft concedes this under "What this does not prove." With that concession, what remains is that a general rule and a plaintiff-specific injunction differ.

### K4. A careful reader gets this from the sources' own first pages

- EO 14183 section 4(a) orders Volume 2 Change 1 to be updated. DoD updated it.
- Doc. 209 page 4 already quotes the Hegseth Policy sentence, "are no longer eligible for military service," which is word for word what Change 2 paragraph 3.2.c says.
- Change 2's own summary says it implements EO 14168 and EO 14183.
- That DoD's current rule carries out the policy this litigation challenges is the premise of the case, not a finding.

## Claims that die

| Claim | Why |
| --- | --- |
| Headline, dek, `finding` field, View sentence on what the December 26 opinion "requires" | K1. |
| C1 as written | The page 1 clause is truncated, and "e.g." and the "immediately before" qualifier are dropped. The eight plaintiffs and December 31 parts survive. |
| `stakes` framing | K3. "The instruction ... did not" treat gender dysphoria as a bar is also stronger than the Change 1 text supports (see gaps). |
| C7 as written | "Remains enjoined" has no population limit. Change 2 also implements EO 14168. Narrowed, it survives only as: the injunction bars enforcing EO 14183 and its implementing policies against covered plaintiffs (Doc. 209 page 8). That is a legal consequence, not a discrepancy. |
| `finding_type: discrepancy` | K2. |
| "The current WHS path for that older file returned HTTP 404" (also repeated in the last section) | The 404 is real, but nothing shows `613003_vol02.PDF` ever hosted Change 1. The live `vol2.PDF` path now serves Change 2. Not in C3. |

## Claims that survive

- **C2.** Verified. The cover reads Change 2, effective February 6, 2026. The summary sentence and the paragraph 3.2.c quotation match exactly. Paragraph 5.28.e lists the same condition.
- **C3.** Verified. Paragraph 1.1.b contains the DoDI 1300.28 exemption. Summary of Change 1 is about HIV. Section 5.28 (a through e) does not name gender dysphoria.
- **C4.** Verified. The index shows Volume 2 at CH 2, 2/6/2026, lists 1300.27 and 1300.29, and has no "1300.28" string. It does no work for the finding and sits under the appeals-court heading.
- **C5.** Verified and accurately stated. Affirmed for current servicemembers, vacated for accession, narrowed to named plaintiffs currently serving. Rogers also limits relief to the named plaintiffs. The draft omits that Doc. 209 reads "currently serving" to include plaintiffs who separated later. Without that, its stakes and its narrowing section appear to contradict each other.
- **C6.** Verified, including the 60 days and the June 6, 2022 Change 1.
- **The December 31 date and the eight plaintiffs.** Verified. The deadline is to *initiate* reinstatement in good faith, was set at the December 17 hearing, and focuses on those seeking immediate reinstatement.

## Attack list answers

- **Does Doc. 209 quote Dkt. 88 naming Volume 2 Change 1, June 6, 2022?** Yes (page 5), as an "e.g." example.
- **Does current Volume 2 say Change 2, EO 14183, "no longer eligible"?** Yes.
- **Does Change 1 have the 1300.28 exemption and omit gender dysphoria from 5.28?** Yes.
- **Is the D.C. Circuit narrowing accurate?** Yes, but incomplete (see C5).
- **Contempt, crime, or department-wide violation alleged?** Not expressly. Contempt is disclaimed. The headline still implies DoD is defying the court, with no evidence of application.
- **Is Volume 1 kept off the finding?** Yes. "Now Change 7" has no claim id and no frontmatter source.
- **One-document test?** Fails (K4).

## Smaller defects

- Body statements with no matching ledger claim: the stay denial, both 404s, the CAC-restricted database, Dkt. 88 not being public, and Volume 1 Change 7.
- The draft omits that the government has appealed (Doc. 209 footnote 8) and has a certiorari petition pending (page 6). Either could change the picture before December 30 or 31.

## Remaining gaps

- Dkt. 88 itself was not retrieved. Its text is known only through Doc. 209's quotation.
- Paragraph 1.1.b of Change 1 implies there are "gender dysphoria-related standards" that apply to non-exempt members. The September 2020 DoDI 1300.28 it relies on was not retrieved, so "Change 1 did not bar gender dysphoria" is not established.
- No record shows which medical standard DoD applies to a plaintiff being returned or reinstated.

**What would make this a different, publishable story:** Change 2 paragraph 3.1.b applies its standards to former service members being medically evaluated for return to service, where Volume 1 paragraph 4.1 criteria do not apply. A primary document showing a covered plaintiff screened, delayed, or refused under Change 2 (for example, a filing after December 31) would be a real collision. That evidence is not in hand.

## Recommendation

**Kill** this finding. A rewrite that fixes K1 leaves K2 to K4: the posted rule and the injunction are both doing what their scope allows. Park or reopen only on evidence that Change 2 is being applied to a covered plaintiff.
