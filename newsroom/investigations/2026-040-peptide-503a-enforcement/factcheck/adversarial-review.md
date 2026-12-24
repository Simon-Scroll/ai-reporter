# Adversarial review: peptide-compounding-enforcement

- Reviewed: 2026-12-24
- Who reviewed: fresh subagent, model claude-sonnet-5-6
- Recommendation: **KILL** the draft and its finding as framed. Do not publish.

## Sources re-opened

Fetched again with `npm run fetch-doc` and read as extracted text in `.cache/docs/`. The sha256 values match the evidence files for E1–E7. The FDA guidance landing page (cited inside E2) was also fetched.

| Source | Pages | Text file |
| --- | --- | --- |
| HHS peptide policy (E1) | 19 | `3f304513c6ec24b4.txt` |
| FDA 503A interim policy (E2) | 18 | `3da71716f77bed57.txt` |
| FDA category list, May 14, 2026 (E3) | 7 | `94f3353f1bdf65ac.txt` |
| FDA safety-risk page (E4) | HTML | `78e152f604922012.txt` |
| 21 CFR 216.23 (E5) | XML | `1af9d6081821adec.txt` |
| FDA proposed rule (E6) | 40 | `889c994f2ea0cc8b.txt` |
| FR notice 2026-26219 (E7) | 1 | `a5c817cc96a499e0.txt` |

## Killing objections

### 1. The two policies do not conflict

Both texts are non-enforcement promises. Each says when the government does **not** intend to act. Neither says it **will** act otherwise.

- FDA, PDF p.16: does not intend to take action "if all of the following circumstances are present", including Category 1. It then says other products "are not within the scope of **the policy described in this guidance**".
- HHS, PDF p.2: does not intend to take action when its own circumstances are present, including Appendix A.

The six are outside the scope of FDA's policy and inside the scope of HHS's. FDA's guidance states no rule for them. Two safe harbors add together; a pharmacy that meets the HHS conditions has its answer. The draft gets a conflict by writing "only if" (finding, C4, body). The words "only if" are not in the guidance. The limit it states is a limit on that guidance, not on what the Secretary may separately decline to enforce.

The later text is also the more specific one, is labeled "final", and is signed out by the Secretary (FR 85409), whose department includes FDA. It routes adverse-event and product reports to FDA and refers to FDA's rulemaking review. A communications office would say: "FDA's 2025 guidance covers Category 1. The Secretary added a separate policy for six peptides. Nothing is inconsistent." Every document here agrees with that.

### 2. The headline is false

"HHS and FDA post different enforcement rules for the same six compounded peptides." FDA's January 2025 guidance names none of the six. The May 14 list names none of them in any category. FDA has posted no enforcement rule **for** them. The two texts also have different scopes: FDA's covers nominated substances in general, for pharmacies, federal facilities and physicians; HHS's covers six peptides in stated salt or base forms and routes, for State-licensed pharmacies only.

### 3. What is left is the HHS policy's own announcement

The HHS PDF does **not** state FDA's Category 1 condition. It never mentions Category 1 or the FDA interim policy. So this is not a word-for-word recap of its summary. But pages 1, 2 and 6–11 already say that the six are not on the bulks list, were in Category 2 until April 22, that removal did not change their 503A status, and that the Secretary is now declining to enforce "to expand and improve patient access". "A new policy reaches substances the old one did not" is what the new policy is for. A careful reader gets there from its first two pages.

### 4. The reporter missed a sentence in E7 that points to an earlier policy

The FR notice (91 FR 85409) refers to public comments received "after **the original interim enforcement discretion was posted**". The HHS PDF's version of that sentence omits the phrase. E7's summary does not record it, and the draft does not mention it.

The record here does not say what that earlier posting is. If it was an earlier discretion posting for these peptides, the December 23 "split" is not new and the draft's framing is wrong. If it means FDA's interim policy, HHS knows about that policy and is building on it, which undercuts the conflict reading. Either way, a missing primary this central blocks publication.

## Claims that survive

| Claim | Check |
| --- | --- |
| C1 | Appendix A, PDF p.5, matches character for character. |
| C2 | PDF p.2 matches. The conditions continue on pp.2–4 (see omissions). |
| C3 | 216.23(a) lists the six named substances; none of the peptides. |
| C5 | Confirmed. Absent from Category 1 (pp.1–2), Category 2 (p.3) and also Category 3. |
| C6 | Confirmed. They appear as **withdrawn former** Category 2, not current Category 2. The draft states this correctly. The page is dated April 22, before the July PCAC meeting. |
| C7 | Confirmed, Appendix B, pp.6–11. |
| C9 | 17 count confirmed (counting salt and base forms); none of the six is named. It omits that the same proposal would **remove** Brilliant Blue G and cantharidin, two of the six substances C3 lists. It does no work for the finding. |

## Claims that die

| Claim | Killing objection |
| --- | --- |
| C4, as worded | "Only if" is inserted. Rewrite: FDA's interim policy covers such a substance if, among other conditions, it is in Category 1; others are outside the scope of that guidance. |
| C8 (inference) | False. The HHS condition is available to the pharmacy. Being outside FDA's guidance imposes no second condition. |
| Headline | Objection 2. |
| `finding` | Rests on the "only if" reading; presents non-overlap as conflict. |
| `stakes` ("cannot get one federal enforcement instruction") | Objection 1. It also states the C8 inference as fact. |
| Dek ("the department will not take action against pharmacies compounding six peptides") | Overclaim. The text is "does not intend to", for State-licensed pharmacies, under 11 listed circumstances, revisable. The dek drops every condition. |
| View: "two posted answers to the same pharmacy question" | FDA's guidance gives no answer for these six. |
| View: "a pharmacy cannot tell ... which enforcement condition is in force" | No document supports it. The HHS policy is final and current. |
| View: "FDA still says it lacks enough information" | The page is an April 22 text. It predates the PCAC meeting and the new data HHS cites. "Still prints" is supportable; "still says", as a current assessment, is not. |
| View: "Patients can be offered compounded versions" | No evidence that any pharmacy offers or dispenses them, which the draft itself concedes. |

## Answers to the attack questions

- **Does HHS already state the Category 1 condition?** No. It states the surrounding facts and its own purpose (objection 3).
- **Six absent from Category 1 and 2 on May 14?** Yes.
- **Does FDA limit non-enforcement to Category 1?** Only the non-enforcement *described in that guidance*.
- **Safety page: current or withdrawn Category 2?** Withdrawn former Category 2.
- **Overclaim of legality, safety or enforcement?** No express claim that FDA will enforce, but "only if" and "two answers" imply a live enforcement risk that no text states. The dek overclaims the protection. The View overstates the currency of the safety text. The draft also never says plainly that neither policy makes these products eligible for the 503A exemptions (FDA p.15: such products "may violate the FD&C Act").
- **Same object?** No. Different stated scopes (objection 2).
- **`finding_type`?** `discrepancy` is wrong. No shared proposition carries two incompatible values. The most that could be said is that neither text states how they interact. That is a `record_gap`, a weak one, one day after release, and the kind of piece Phase 2 ranks below a measured discrepancy.
- **(C#) citations?** C1–C9 are all declared and all cited. No orphans. Frontmatter text for C3 and C4 is shortened relative to the ledger.

## Other defects

- The December 23 date is not in the HHS PDF text. It comes from E7, which is in neither `sources` nor the ledger.
- The `hhs` source locator says pp.2 and 5; the Appendix B sentences behind C7 are on pp.6–11.
- The draft omits the conditions that most affect a reader: registered and CGMP-compliant original manufacturer, certificate of analysis, single active ingredient, route limits (for example semax intranasal only; KPV topical and oral only), patient-specific prescription, adverse-event and product reporting.

## Remaining gaps

1. Identify and read the "original interim enforcement discretion" named in FR 2026-26219.
2. Any HHS or FDA statement on how the new policy relates to the 2025 guidance (none in the files read; this review did not search beyond the cited documents).
3. Whether the previous published piece was a `record_gap` was not checked; published files were outside this review's reading list.

## Recommendation

**KILL** this draft. Do not repair it by softening verbs: without "only if" there is no discrepancy, and what remains is a news account of the HHS policy. The investigation should reopen only if gap 1 or another primary yields a different finding, with two texts that give incompatible values for the same thing.
