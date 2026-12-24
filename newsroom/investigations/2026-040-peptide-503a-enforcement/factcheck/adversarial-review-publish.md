# Adversarial review, publish gate — HHS peptide compounding policy

Reviewed 2026-12-24 by a fresh subagent (Claude Sonnet 5.6). Draft reviewed: `newsroom/drafts/hhs-peptide-compounders.md`, sha256 `f445fe3db5afab544297908cc74547a8127f7c6a3665ef67e72dda1ed0e0a118`.

**Recommendation: DRAFT.** The finding survives. Two narrow wording defects remain, both in frontmatter. Neither needs a new source. Once both are fixed exactly, this review's recommendation is **publish**.

## Prior edits

| Requested edit | Status |
|---|---|
| Describe the change as wording | Mostly done. Title, stakes, body and View speak of "the sentence". "Extended non-enforcement" and "extends it only" are gone. The dek and `finding` still say the final **policy** names only a pharmacy (objection 1). |
| Delete the claim that the final policy is harder to apply | Done. No such comparison remains. |
| State that both versions use the same final-rule endpoint | Done in the body and ledger. **Not done** in frontmatter claim C9 (objection 2). |

## Remaining objections

### 1. Dek and `finding` overstate the omission (blocking)

Both say: "The final policy announced December 23 [2026] names only a state-licensed pharmacy."

That is false read on its own. The final policy names "a licensed physician" twice on PDF page 1: in the description of compounding, and in the paragraph after the first Background sentence. The draft's own C10 says so. Only the non-enforcement sentence is limited to a pharmacy. A dek or finding line is often quoted without the sentence before it.

Fix, in both fields:

- "The final policy announced December 23 names only a state-licensed pharmacy" → "The corresponding sentence in the final policy announced December 23 names only a state-licensed pharmacy" (keep ", 2026" in `finding`).

### 2. Frontmatter C9 was not updated (blocking, one line)

The frontmatter still reads: "The interim policy says its non-enforcement lasts until … Both the interim and final policies also say HHS may revisit …". This is the interim-only account of the endpoint that the prior review asked to remove. The body and the ledger now say both versions use it. C9 is the only one of the 11 claim texts that differs between draft and ledger.

Fix: replace the draft's C9 `text` with the ledger's C9 `text`.

## Source check

I ran `npm run fetch-doc -- <url>` on all four PDFs today. Each returned HTTP 200 from the cited URL, and each SHA-256 matches its evidence file. I read the extracted text of all four.

| Document | Pages | sha256 prefix |
|---|---|---|
| Interim policy | 4 | `20cfc5f7f539119c` |
| Interim policy with Appendix B | 16 | `437d53a605baadb7` |
| Final policy | 19 | `3f304513c6ec24b4` |
| 91 FR 85409 | 1 | `a5c817cc96a499e0` |

## Claims that survive

- **C1, C3:** Quotations match. Interim pp. 1–2 name pharmacy, federal facility and licensed physician in both the summary sentence and the operative sentence. The corresponding two final sentences name only a pharmacy. The final title adds "by Pharmacies". The final text contains no "federal facility" anywhere.
- **C2, C4:** Both Appendix A lists match. The interim Appendix B already identifies acetate forms for five substances and free base for Semax, so "the same six peptides" holds.
- **C5:** The final PDF has no "interim" and no withdrawal language. Both quoted notice passages match.
- **C6:** 10 and 11 numbered circumstances. The twice-yearly, electronic-format and added-field changes are in final condition 6 (pp. 3–4).
- **C7:** BPC-157 acetate and Semax free base passages match.
- **C8:** All three HHS PDFs retrieved today. This shows retrieval only.
- **C9:** Substance is correct: both versions carry the same "Until … final rule" clause and the same right to revisit.
- **C10:** All three Background statements match.
- **C11:** Neither the final policy nor the notice identifies the two omissions. The claim is limited to those two documents.

All 11 declared claims are cited in the body, and no undeclared claim is cited. I found no new allegation of intent, crime, enforcement or effect on any practitioner. The View section is labeled and stays within the facts.

## Originality

The final policy and the notice openly state pharmacy-only scope, and the title says "by Pharmacies". HHS could fairly answer that nothing was hidden about current scope. That does not defeat the comparison: neither document tells a reader that two categories were named before and are not now. It takes the interim text to establish that. `finding_type: discrepancy` is defensible for a measured change in wording, not for two policies both in force, and the draft does not claim the latter.

## Gaps (non-blocking)

- The records reviewed give no reason for the edit, no transition terms, no posting date for the interim text, and no evidence of effect. The draft claims none of these.
- I did not search other HHS pages. The draft says its silence finding is limited to two documents.
- Optional: the dek omits that the non-enforcement is conditional. "under listed conditions" after "six peptides" would cover it.
- Optional: C6 says the interim policy "required" product reporting. It was a condition of the discretion, not a free-standing legal duty.

## Cadence and release

December 24 is nine days after December 15, so the six-day cadence given to me is met. After the two fixes, set `status: published` for the copy going to `published/`, remove the draft copy, and run `npm run validate:all`.
