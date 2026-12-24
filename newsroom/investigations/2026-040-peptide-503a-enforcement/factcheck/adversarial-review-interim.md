# Adversarial review: interim vs final HHS peptide policy

- Draft reviewed: `newsroom/drafts/hhs-peptide-compounders.md`
- Date: 2026-12-24
- Reviewer: fresh subagent, model claude-opus-5-6. Not the reporter.
- Read: the draft, `claim-ledger.yml`, all eight files in `evidence/`, and the four load-bearing PDFs, re-fetched with `npm run fetch-doc` and checked in `.cache/docs/`. The journal and the earlier review were not read.

## Recommendation

**DRAFT. Do not publish this version.**

The finding as framed (a physician "cannot tell" whether interim coverage survives) is **killed**. The quotations are accurate, and a narrower finding survives: between the interim and final policies, HHS dropped federal facilities and licensed physicians from its non-enforcement sentence. That is a different headline, finding, stakes, and View, so it needs a rewrite and a new review.

## Sources re-opened

All four returned 200 through `fetch-doc`. All four sha256 values match the evidence files.

| Source | Text file | Pages |
|---|---|---|
| Interim policy | `20cfc5f7f539119c.txt` | 4 |
| Interim policy with Appendix B | `437d53a605baadb7.txt` | 16 |
| Final policy | `3f304513c6ec24b4.txt` | 19 |
| 91 FR 85409, FR Doc. 2026-26219 | `a5c817cc96a499e0.txt` | 1 |

## Killing objections

### 1. The Federal Register notice says which text is current, and the draft omits it

Section II of the notice gives the final PDF's URL and then says:

> "Use the HHS website listed in the previous sentence to find the most current version of the policy."

The same notice calls the earlier document "the original interim enforcement discretion." Read together, HHS describes an original interim version and directs readers to the final PDF's address for the most current version. That is not an express withdrawal, but it is direct evidence on the exact question the draft says cannot be answered.

The draft cites this notice and tells readers what it does not say. It does not disclose this sentence. Neither does evidence file E7. That is a material omission, and a communications office would quote the sentence first.

### 2. "Interim" and "final" already state the relationship

- The interim document calls itself "this interim policy" and has the heading "HHS Interim Enforcement Policy."
- The later document calls itself the "final enforcement policy" and "this final policy," with the heading "HHS Final Enforcement Policy."
- They share the same issuer, subject, six peptides, structure, and most of their wording.

The ordinary reading is that the final replaces the interim. An old PDF that still loads at its old URL does not show that the old policy is in force. The draft concedes this under "What this does not prove," which undercuts its own headline and stakes.

**Does the word "final" by itself withdraw the interim policy?** Not expressly. The defensible statement is: "HHS did not expressly say the interim policy is withdrawn, but it labeled the new policy final and directed readers to it for the most current version."

### 3. "Cannot tell" is an overclaim

It appears in `stakes` ("cannot tell from the two HHS PDFs") and in the View ("A physician cannot tell from those texts"). The `stakes` wording survives literally only by confining the reader to two PDFs and leaving out the notice the draft itself cites. The View has no such limit. Both should go.

The present-tense headline, "the interim policy still posted also covers physicians," has the same defect: it implies current legal coverage that no source establishes.

### 4. The best evidence for the reporter's side is also missing

The interim policy sets its own end point: "Until a peptide bulk drug substance is addressed in a final **rule**." The final policy is not a final rule. This is the strongest argument that the interim policy did not expire by its own terms, and the draft does not use it. It does not rescue "cannot tell" against objections 1 and 2, but any discussion of the interim policy's status must give both this sentence and the "most current version" sentence.

## Checks requested

| Check | Result |
|---|---|
| Numbered conditions | Interim **10**, final **11**. Confirmed. |
| Interim Appendix A | BPC-157; Epitalon; KPV; MOTS-c; Semax; TB-500. Confirmed in both interim PDFs. |
| Final Appendix A | BPC-157 acetate; Epitalon acetate; KPV acetate; MOTS-c acetate; Semax (free base); TB-500 acetate. Confirmed. |
| Final PDF contains "interim" | No. Zero matches, case-insensitive. |
| Final PDF says the interim policy is withdrawn | No. Also zero matches for supersede, replace, rescind, or revoke. |
| Final PDF names a Federal facility | No, nowhere in the document. |
| Final PDF names a licensed physician | Not in either non-enforcement sentence. It does appear twice in general descriptions of compounding, so the draft must keep its "that sentence" limit. |
| `(C#)` citations | C1-C8 are all declared and cited. None undeclared. Ledger text matches the frontmatter. No unused sources. |

**Same object?** Yes: same policy subject, same six peptides, same statutory section. But they are successive versions, each labeled with its stage. A difference between them is a change over time, not two simultaneous official statements in conflict.

## Claims that survive

- **C1.** Accurate. The three-party wording appears twice, on PDF pages 1 and 2.
- **C2.** Accurate.
- **C3.** Accurate. The change looks deliberate: the final title adds "by Pharmacies," and the final Background also removes "or Federal facility, or by a licensed physician" from its description of section 503A.
- **C4.** Accurate.
- **C5.** Literally accurate, but misleading without the "most current version" sentence. Must be amended.
- **C7.** Survives. Interim condition 2 makes the Appendix B identity binding, and Appendix B describes BPC-157 acetate.
- **C8.** The second sentence survives. See below for the first.

## Claims that die or need repair

- **Headline, `finding`, `stakes`, and View as framed:** die on objections 1-3.
- **C6, "adds a twice-yearly compounded-product report":** wrong as worded. Interim condition 5 already requires compounders to "Report products compounded" and lists the data. The final policy moves that duty into its own condition 6 and adds a twice-yearly schedule, electronic format, and more data fields, including telehealth platforms. That split is why the count rises from 10 to 11. The labeling half of C6 is correct.
- **C8, "still posted":** the evidence shows the interim PDFs were *retrievable* at direct URLs. No evidence file shows an HHS page linking to them. Use "still retrievable" throughout. The retrieval is also a fact, not an inference, and should be a separate claim.
- **"The interim Appendix B already discussed the acetate forms":** too broad. Semax is free base in the interim Appendix B and in the final policy.
- **"The December 23 final policy":** December 23 is the notice's publication date. The policy PDF carries no date in its extracted text. Say "announced December 23."
- **21 CFR 216.23 sentence:** uncited in the body. The support is in E5, which is not among the draft's sources.

## finding_type

`discrepancy` is wrong for the current framing. "The final text does not say the interim text is withdrawn" is an absence, so it is a `record_gap`, and a weak one given the notice. For the narrowed finding, `discrepancy` is defensible as a measured difference between two official texts, provided the piece calls it a change between versions and not a live conflict.

Sequence does not block either label. The last published piece was a `discrepancy` on 2026-12-15, and either type may follow it.

## What a rewrite could say

> HHS's interim peptide policy said it did not intend to act against a State-licensed pharmacy, a Federal facility, or a licensed physician. The final policy, announced December 23, names only a State-licensed pharmacy. Neither the final policy nor the Federal Register notice points out that change.

I checked the last sentence against both texts, and neither flags or explains the narrowing. That silence keeps this from being a recap of HHS's own summary. The rewrite must also:

1. quote the "most current version" sentence and the interim "final rule" end point;
2. drop "cannot tell," and drop any suggestion that the interim policy is still in force;
3. say that omission from a non-enforcement sentence is not an announcement of enforcement against physicians or federal facilities;
4. fix C6, "still posted," and the acetate sentence;
5. rebuild the View around asking HHS to explain why it dropped the two groups.

## Remaining gaps

- No HHS explanation for the narrowing was found in the four documents.
- No issue date for the interim policy is in evidence. The draft gives none.
- It is not established whether any HHS or FDA page still links to the interim PDFs, or whether a press release or web page says the final policy replaces them. I did not search beyond the cited URLs. The reporter should check before any rewrite, because an express replacement statement would settle the question.
- A direct header request to the three HHS PDFs returned 403, so no last-modified dates were obtained.
