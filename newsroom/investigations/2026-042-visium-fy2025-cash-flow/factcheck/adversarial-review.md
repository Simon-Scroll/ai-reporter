# Adversarial review: 2026-042 Visium fiscal 2025 cash flow

Reviewed 2026-12-29. Draft: `newsroom/drafts/visium-fy2025-cash-flow-note.md`.

## Recommendation: KILL

The company states the finding itself, with the same numbers, in the same amendment. What is left after removing that is one wrong sentence in the amendment's explanatory note, about a classification that moves no cash. The draft also contains factual errors (below) that would block publication even if the recap problem did not exist.

## Killing objections

1. **Recap.** Note 2 of the 10-K/A, "Fiscal 2025 Cash Flow Classification" says: "net cash used in operating activities for fiscal 2025 decreased from $411,177 to $351,977, and net cash provided by financing activities decreased from $462,865 to $403,665. The net increase in cash of $51,688 is unchanged." It also gives the cause ($569,200 face, $59,200 withheld, $510,000 received). The Note 2 opening states the $59,200 effect. The restatement table has an Adjustment column showing 59,200 / (59,200). The amendment's MD&A says the notes "netted the Company $510,000, after $59,200 of original issue discount." The restated cash-flow statement adds a $59,200 non-cash disclosure. The draft's headline, table and arithmetic are all company disclosure.

2. **"Interest paid was $48,679, as restated" is false (C4).** Interest paid was not restated. The October 13 10-K already prints fiscal 2025 cash paid for interest of $48,679 on the face of its cash-flow statement, and "Payments of accrued interest (48,679)" in its debt-related rollforward. Only the original MD&A said $20,016. The amendment's MD&A prints $48,679 without "as restated" attached to it. Setting C2's $20,016 against C4's $48,679 tells the reader a restatement moved interest paid. It did not.

3. **The December 1 half is unfair.** The draft quotes "not expected to affect" but omits that the same 8-K section says the effects are "Based on management's analysis to date", "preliminary and unaudited", "have not been reviewed" by the auditor, and "may change". The 8-K lists four errors, says fiscal 2025 "reflects only the write-off error", and does not mention original issue discount. It was a forecast for a narrower restatement, later superseded. The dek and `finding` turn "is not expected to affect" into "does not change" / "has no effect", which is a misquote. The headline "said a restatement would leave cash-flow totals unchanged" has the same problem.

4. **Stakes sentence is unsupported.** "A reader using the December 1 notice, or the amendment's opening note, still has fiscal 2025 operating cash use of $411,177." Neither passage prints $411,177 or any cash-flow amount. The same amendment restates the 10-K "in its entirety" and prints $351,977 in the statements and MD&A.

5. **Impossible chronology.** "The records do not show why the December 1 notice and the amendment's explanatory note kept the either-year sentence after Note 2 described the fiscal 2025 correction." The December 1 notice predates Note 2 (December 28) by 27 days. It could not have kept anything after it.

## Claims that survive

All checked against freshly retrieved text of the three filings.

- **C1**: quote is exact. Survives as a quote only, and needs the preliminary / to-date / may-change language beside it.
- **C2**: $411,177, $569,200, $462,865, $51,688, $60,144 and MD&A's $20,016 are all in the original 10-K. It omits that the same filing's cash-flow statement says $48,679.
- **C3**: quote is exact (Explanatory Note, "Effect of the Restatement").
- **C4**: $351,977, $510,000, $403,665, $51,688 and $60,144 are correct.
- **C5**: arithmetic is correct.
- **C6**: accurate. It is also the sentence that sinks the piece.
- **C7**: $913,888, $875,956, $30,252 and $22,212 match in both filings.
- **C8**: $856,102, $(853,239), $1,981,544, $4,541,929 and the no-revenue sentence are correct.
- Filing dates (October 13, December 1, December 28) match the EDGAR index pages.

## Claims that die

| Claim or passage | Killing objection |
|---|---|
| C4, "interest paid was $48,679, as restated" | Not restated; already in the original cash-flow statement |
| C5, "desk calculations" / labeled **Inference** | The company prints $59,200 itself, in Note 2 and its table. Presenting it as the desk's inference launders a disclosure |
| Headline, "operating cash moved by $59,200" | Cash did not move. A line was reclassified between operating and financing |
| Dek and `finding`, December 1 notice "says ... does not change / has no effect" | Misquote of a preliminary "is not expected to" |
| Stakes, "still has ... $411,177" | Neither cited passage prints it |
| View, "cash burn that is $59,200 smaller" | Operating outflow and financing inflow fall equally; net change in cash is identical. "Burn" invites the reading that the company spent less |
| View, "still tell a reader" | Treats a superseded preliminary 8-K as a live statement |
| "kept the either-year sentence after Note 2" | Chronologically impossible for the 8-K |

## The attack questions

- **Does Note 2 already state the $59,200 change?** Yes, explicitly, twice in prose and once in a table.
- **Is the explanatory note's "either year" sentence still a real mismatch?** Yes. Note 2 does not cure it; it contradicts it. The draft also misses that the explanatory note's "Errors Corrected" list, (1) to (6), omits the original issue discount correction, and its "Differences from the Item 4.02 Report" paragraph names only (5) and (6). So the front of the amendment is wrong or incomplete on this point. That is a real drafting defect in a summary, with the correct figures disclosed later in the same document. It does not carry an article.
- **Is every number in the cited locator?** The numbers are in the cited filings. C4's "as restated" qualifier on $48,679 is not. The `original` source locator names the MD&A and cash-flow statement, and the statement itself contradicts the MD&A interest figure.
- **Did cash or fiscal 2026 totals move?** No. Cash at June 30, 2025 ($60,144), the fiscal 2025 net increase ($51,688), and fiscal 2026 operating and financing totals are unchanged.
- **Does any sentence allege intent?** No sentence alleges intent, crime or fraud. "Kept the either-year sentence after Note 2" insinuates a knowing choice and should not survive in any form.

## Evidence file problems

- E1's boundary line omits the preliminary / unaudited / may-change language.
- E2 records MD&A's $20,016 but not the $48,679 on the original cash-flow statement.
- E3 omits that the explanatory note's error list leaves out the cash-flow correction.
- Re-fetching gave different byte hashes from those in E1 to E3 (10-K/A: `dffc801b...`; 10-K: `4feae1b5...`; 8-K: `ce479ce6...`). The extracted text is identical to the cached copies under the recorded hashes, so this is not a content change.

## Remaining gaps

- No record retrieved shows when the original issue discount presentation was identified.
- The amendment's "Effect on Quarterly Periods" section gives net income and balance-sheet effects, not quarterly cash-flow effects.
- No company response or SEC comment letter was in the evidence.

None of these, if filled, would fix the recap problem as the draft is framed.

## Who reviewed

Fresh subagent (Claude Sonnet 5.6), with no investigation narrative. Read: the skeptic skill, draft, claim ledger, the three evidence files, and all three filings re-retrieved with `npm run fetch-doc`, plus their EDGAR index pages. The repository's `AGENTS.md` was preloaded as a workspace rule, and `scripts/fetch-doc.mjs` was read to check the hash difference. The reporter's model is not recorded in the files reviewed, so I cannot confirm this pass used a different one.
