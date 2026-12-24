# Adversarial review (rewrite): HHS peptide non-enforcement policy

- Draft reviewed: `newsroom/drafts/hhs-peptide-compounders.md`
- Date: 2026-12-24
- Who reviewed: fresh subagent, model gemini-4-neon (not the reporter)
- Read: `newsroom/drafts/hhs-peptide-compounders.md`, `claim-ledger.yml`, all eight files in `evidence/`, the two prior adversarial reviews (solely to note which framings were already killed), and all four load-bearing PDFs re-fetched via `npm run fetch-doc` and checked in `.cache/docs/`. The journal was not read.

## Recommendation

**DRAFT. Do not publish this version.**

The rewrite successfully killed the prior overclaims ("cannot tell," treating the interim PDF as still in force, "still posted," and the C6 reporting error), and its core comparison is genuine and **not** a recap of HHS's final-policy summary. However, the draft still fails adversarial review on multiple concrete defects: **C10 misstates the final Background section** (only the first sentence drops physicians; the very next paragraph still names `"a licensed pharmacist or licensed physician"`), **`stakes` overclaims globally** (`"HHS did not say why"`) without checking HHS press releases or webpages, **a load-bearing claim in `dek`/`finding`/`View`** (that neither text flags or explains the narrowing) is undeclared in `claims` and absent from the body's `Fact` paragraphs, **provenance locators and ledger text have mismatches**, **C9 omits the interim policy's revisit clause**, and **`finding_type: discrepancy` stretches the category** for two successive versions where `record_gap` is the more accurate label.

If a check of HHS's website or press releases turns up an announcement explaining why HHS narrowed the final policy to pharmacies, **kill** the piece. Otherwise, repair the defects below and re-check before publishing (and remember to set `status: published` when moving to `published/`).

## Sources re-opened

All four load-bearing URLs returned HTTP 200 via `npm run fetch-doc` on 2026-12-24, with sha256 hashes matching `evidence/2026-12-24-hhs-interim-policy.md`, `evidence/2026-12-24-hhs-policy.md`, and `evidence/2026-12-24-fr-notice.md`.

| Source | Pages | Text file | sha256 |
| --- | --- | --- | --- |
| Interim policy (4-page) | 4 | `.cache/docs/20cfc5f7f539119c.txt` | `20cfc5f7f539119c46eec5c6b6f0da8e27b4831dace985c6d9d7f601c954f465` |
| Interim policy with Appendix B | 16 | `.cache/docs/437d53a605baadb7.txt` | `437d53a605baadb77f97083cf3cd24f046ca294e91815f2cac1240bae075dda1` |
| Final policy | 19 | `.cache/docs/3f304513c6ec24b4.txt` | `3f304513c6ec24b47760cf264bfd3ed1764de54deb40a47e78471f491ab5fef4` |
| 91 FR 85409 (FR Doc. 2026-26219) | 1 | `.cache/docs/a5c817cc96a499e0.txt` | `a5c817cc96a499e096c82075161ee647aa43fc75dec4d26df7d5a2ea397ac6df` |

## Killing / blocking objections

### 1. C10 misstates the final Background section

C10 and body line 87 state:

> "The final Background describes section 503A as covering compounding by a licensed pharmacist in a state-licensed pharmacy."

In `.cache/docs/3f304513c6ec24b4.txt` (PDF p. 1, `BACKGROUND`):
- **First sentence** drops `"or Federal facility, or by a licensed physician"` (even leaving a stray comma: `"compounded by a licensed pharmacist in a State-licensed pharmacy, to be exempt"`). `"Federal facility"` appears zero times anywhere in the final PDF.
- **Second sentence (next paragraph, PDF p. 1)** still reads: `"One of the conditions that must be met for a compounded drug product to qualify for these exemptions is that a licensed pharmacist or licensed physician compounds the drug product using bulk drug substances that..."`

The final Background does **not** drop `"licensed physician"` cleanly; it drops both groups in the first sentence while retaining `"licensed physician"` in the very next paragraph (and in the general definition of compounding above Background on p. 1). C10 must be narrowed to the first sentence of the Background and note the retained physician reference in the next paragraph.

### 2. `stakes` overclaims beyond the retrieved documents

`stakes` states: `"HHS did not say why those two groups were dropped."`

The evidence files check only the four PDFs (plus earlier FDA filings E2–E6). No HHS press release, HHS compounding landing page, FAQ, or public-comment docket was fetched or checked — even though the prior review (`adversarial-review-interim.md`) explicitly flagged that gap. A communications office could point to a December 22/23 HHS webpage or press release explaining the pharmacy-only narrowing or announcing replacement of the interim policy. Until HHS web pages/releases are checked, `stakes` must be bounded strictly to the documents read (`"neither the final policy nor the Federal Register notice says why those two groups were dropped"`).

### 3. Central factual claim in `dek`, `finding`, and `View` is undeclared and absent from body `Fact` paragraphs

The piece's non-recap hook — `"Neither the final policy nor the Federal Register notice points out that change"` (`dek`), `"Neither the final policy nor the notice flags that narrowing"` (`finding`), and `"It does not tell a physician or a federal facility that those groups were removed, or why"` (`View`) — is **neither declared as a `(C#)` claim nor stated as a `**Fact.**` in the body**. C5 covers only the absence of `"interim"` and withdrawal language in the final PDF, plus the FR notice's two quotes.

In addition, the draft omits that HHS changed the **title** of the final policy (and the FR notice heading) from `"503A Compounding Using Certain Peptide Bulk Drug Substances"` to `"503A Compounding by Pharmacies Using Certain Peptide Bulk Drug Substances"`. A communications office would cite that title addition immediately as signaling the pharmacy-only scope up front — and disclosing it actually strengthens the point that the narrowing was deliberate while keeping accurate the fact that neither text flags it as a change from the interim version.

### 4. Provenance, locator, and ledger defects

- **Uncovered citation on line 107:** `"Semax is free base in both versions. (C7)"` cites C7, but C7's declared text mentions only BPC-157 acetate, and `interim-b`'s source locator (`"PDF pages 5–6, BPC-157 acetate discretion"`) omits PDF page 8, where Semax (free base) actually appears in `interim-b` (and PDF page 9 of `final`). In fact, `interim-b` pp. 5–10 already specifies the acetate form for all five other peptides as well (TB-500, epitalon, KPV, MOTS-c), not just BPC-157.
- **Missing page in `interim` locator:** `sources[0].locator` cites `"PDF pages 1–2 ... PDF page 4, Appendix A and condition 10"` and omits **PDF page 3**, where interim condition 5 (product reporting, required for C6) appears.
- **Uncited factual paragraph on line 109:** `"Neither policy places these peptides on the 503A bulks list. Both are enforcement discretion, not a final rule."` has no `(C#)` citation.
- **`claim-ledger.yml` and evidence drift:** `claim-ledger.yml` still contains the killed phrases `"still-posted"` (C1) and `"The December 23 final policy"` (C3), diverging from the rewritten draft frontmatter. `evidence/2026-12-24-hhs-interim-policy.md` (E8) still says `"Both still-posted PDFs"`, and neither E1 nor E8 documents the new facts added for C6, C9, C10, or Semax.

### 5. C9 omits the interim policy's revisit clause

C9 and line 85 state that the interim policy sets its own end point lasting until a peptide is addressed in a final rule, and that the final policy is not that rule. That is literally true of PDF p. 2, but both the interim PDF (p. 1) and the final PDF (p. 1) also state:

> "HHS may revisit application of this interim [final] policy (in whole or in part) if, among other things, a safety signal or product quality issue arises with a compounded drug product within the scope of this policy."

Omitting `"revisit ... (in whole or in part) if, among other things"` makes the final-rule end point sound more binding than the text supports. Also note that the final policy repeats the identical `"Until a peptide bulk drug substance is addressed in a final rule..."` sentence on p. 2.

### 6. `finding_type: discrepancy` vs `record_gap`

Because the rewrite rightly accepts that the final policy replaced the interim policy (`"the version it replaced"`, line 97; `"does not treat the interim PDF as still in force"`, line 105), the two PDFs are **successive versions for different periods**, not two simultaneous official records giving incompatible values for the same period. A policy revision between an interim text and a final text is not a live contradiction; the reportable finding is an **unexplained omission** in the final policy and Federal Register notice. That is a `record_gap`, not a `discrepancy` (though borderline if defined loosely as a textual diff between versions). Because the last published piece on 2026-12-15 was a `discrepancy`, `record_gap` is permitted by sequence rules and is the more honest classification.

*(Minor View critique: line 97's claim that `"Leaving that change unexplained makes the current policy harder to apply than the version it replaced"` is soft. A communications office would reply that the current policy is straightforward to apply — it covers only State-licensed pharmacies under 11 conditions — and the defect is lack of transparency about the removal, not ambiguity in how pharmacies apply the current text.)*

## Answers to specific attack checks

| Attack check | Result |
| --- | --- |
| Interim & final non-enforcement sentences quoted accurately? | **Yes.** `"a State-licensed pharmacy, Federal facility, or licensed physician"` matches interim PDFs pp. 1 and 2 character for character. `"a State-licensed pharmacy"` matches final PDF pp. 1 and 2 character for character (FR notice lowercases `"state-licensed pharmacy"`). FR quotes `"the original interim enforcement discretion"` and `"Use the HHS website listed in the previous sentence to find the most current version of the policy."` match 91 FR 85409 character for character. |
| Does final Background really drop Federal facility and licensed physician? | **Partially — C10 overstates it.** Final Background sentence 1 (p. 1) drops both (leaving a stray comma after `State-licensed pharmacy,`). `"Federal facility"` appears nowhere in the final PDF. However, Background paragraph 2 (p. 1) **still** says `"a licensed pharmacist or licensed physician compounds the drug product"`. |
| Does the draft still overclaim that the interim policy is in force? | **No.** `"Cannot tell"` is gone, title/dek/finding/stakes use past tense for the interim text, line 83 and line 105 explicitly disclaim treating retrieval as proof it remains in force, and line 97 calls the interim text `"the version it replaced"`. (C9's omission of the p. 1 revisit clause is a minor leftover that should be tightened.) |
| Recap of HHS's own final-policy summary, or something a reader of final alone wouldn't have? | **Not a recap.** Neither the final policy PDF (0 matches for `interim`) nor 91 FR 85409 discloses that federal facilities and licensed physicians were previously covered and removed. A reader of the final policy and FR notice alone would not have this finding. |
| `finding_type`: `discrepancy` vs `record_gap` | **`record_gap` is more accurate.** Two successive versions (interim vs. final) do not conflict on the same period; the finding rests on HHS not flagging or explaining the narrowing in the final text/notice. Last published piece (2026-12-15) was `discrepancy`, so `record_gap` is not blocked. |
| Every `(C#)` declared and cited? | **Yes for C1–C10** (all 10 declared in frontmatter, all 10 cited in body, no undeclared `(C#)`, all 4 sources used). **However**, line 107 cites `(C7)` for Semax (not in C7), line 109 is uncited, the "neither document flags the narrowing" claim is undeclared, and `claim-ledger.yml` is out of sync with the draft frontmatter. |
| Any sentence alleging enforcement against physicians? | **No.** Lines 99 and 103 explicitly disclaim any inference of enforcement action against physicians or federal facilities. |

## Claims that survive

- **C1** (frontmatter wording) — Verified against both interim PDFs, pp. 1–2. *(Fix `claim-ledger.yml` to drop `"still-posted"`.)*
- **C2** — Verified character for character against both interim PDFs, p. 4.
- **C3** (frontmatter wording) — Verified against final PDF pp. 1–2 and 91 FR 85409. *(Fix `claim-ledger.yml` to say `"announced December 23, 2026"`.)*
- **C4** — Verified against final PDF p. 5 (`Epitalon acetate` is capitalized in Appendix A).
- **C5** — Verified against final PDF (0 matches for `interim`, `withdraw`, `replace`, `supersede`, `rescind`, `revoke`) and 91 FR 85409.
- **C6** — Verified against interim PDF pp. 2–4 (10 conditions; condition 5 on p. 3 requires product reporting) and final PDF pp. 2–4 (11 conditions; condition 6 on p. 3 splits product reporting out with twice-yearly schedule, electronic SPL format, and additional fields). *(Add PDF p. 3 to `interim` source locator.)*
- **C7** (as to BPC-157 acetate) — Verified against interim PDF p. 2 (condition 2) and `interim-b` pp. 5–6. *(Do not cite C7 for Semax without expanding C7 and `interim-b`'s locator to p. 8.)*
- **C8** — Verified on 2026-12-24; all three HHS PDFs returned HTTP 200.

## Claims that die or need repair

| Item | Killing / blocking objection |
| --- | --- |
| **C10** and body line 87 | Overbroad/inaccurate as written: only the **first sentence** of the final Background drops Federal facilities and licensed physicians; the **second paragraph** of the final Background still says `"a licensed pharmacist or licensed physician"`. |
| **`stakes`** (`"HHS did not say why those two groups were dropped"`) | Overclaims beyond the 4 PDFs retrieved; no HHS press release, webpage, or docket was checked. Bound to the final policy and FR notice, or check HHS web pages first. |
| **Undeclared silence claim** (`dek`, `finding`, `View`) | `"Neither the final policy nor the Federal Register notice points out/flags that narrowing"` is load-bearing but has no `(C#)` claim and no `**Fact.**` sentence in the body. Also disclose the final title change (`"by Pharmacies"`). |
| **Body line 107** (`"Semax is free base in both versions. (C7)"`) | Misattributed to C7; C7 covers only BPC-157 acetate and `interim-b`'s locator stops at p. 6 (Semax is on p. 8 of `interim-b` and p. 5/9 of `final`). |
| **C9** and body line 85 | Omits the p. 1 `"HHS may revisit application of this interim policy (in whole or in part) if, among other things..."` clause, overstating the rigidity of the final-rule end point. |
| **`finding_type: discrepancy`** | Successive versions (interim vs. final) are not a simultaneous contradiction; `record_gap` is the more defensible label. |
| **Ledger / locators / line 109** | `claim-ledger.yml` still carries killed wording (`"still-posted"`, `"December 23 final policy"`); `interim` locator omits p. 3 (condition 5); line 109 has no `(C#)` citation. |

## Remaining gaps

1. **No check of HHS press releases, compounding landing pages, or public-comment docket.** If HHS posted an accompanying webpage or press release explaining why it narrowed the final policy to pharmacies (or stating that the final policy supersedes the interim policy), that would undercut or kill the "unexplained narrowing" framing.
2. **No publication date for the interim policy.** Neither interim PDF carries an issue date in extracted text, and no archived or dated HHS announcement is in evidence.
3. **No verification of whether any live HHS or FDA webpage still links to the interim PDFs** (the draft appropriately disclaims this, so it is a gap rather than an error).
4. **No direct comment from HHS / OASH** (the FR notice lists `Victoria Marshall, Office of the Assistant Secretary for Health, OASH-RFI@hhs.gov` as contact — noting only that no agency explanation is in the four retrieved documents).
