# Adversarial review: std-tb-340b-inkind-count

Reviewer: the same session that was given the skeptic skill, not a fresh subagent (no subagent tool available). Model: Claude. The reviewer did not write the draft and read the sources, not the reporter's narrative. No personal contact details from OPAIS or the notice are reproduced here.

## Recommendation: KILL (as written). Do not publish.

The headline discrepancy (3,070 vs 2,893; 764 vs 741) is produced by the draft's own counting rule, not by HRSA. When the "solely in-kind" test is applied to the OPAIS file, the TB number reproduces the notice exactly (741) and the STD number lands within 6 (2,887 vs 2,893). The draft's "177 / 23 gap" is an artifact.

## What I re-opened

- Notice: `npm run fetch-doc -- https://www.govinfo.gov/content/pkg/FR-2026-12-18/pdf/2026-25841.pdf`. Sha256 `faf5df06...d94d9ab` matches the evidence log. 5 pages, printed 83873-83877. Text confirmed (below).
- HRSA purchases: `npm run fetch-doc -- .../2025-340b-covered-entity-purchases`. The fresh raw sha (`984bc7e8...`) differs from the log's (`c8efda40...`), but the extracted text is identical (diff empty, cached `c8efda40...txt` vs `984bc7e8...txt`). STD $2,860,922,521 and TB $13,074,491 are present. The sha in the log is not stable across fetches; do not cite it as a fixity check.
- OPAIS: https://340bopais.hrsa.gov/SearchCe returns HTTP 200, but it is a Blazor app shell. The export cannot be pulled by plain HTTP. I used `/tmp/opais-export-all/340B_CoveredEntity_Export_20261219_020927.xlsx`. Its sha256 matches the ledger (`2d4e5fe3...fa05b`). The export header says "Exported On 2026-12-19 02:09:27".

## Recount of the workbook (independent, openpyxl)

Columns: 340B ID, CE ID, Entity Type, Grant Number, Participating, Start, Termination, Entity Name, ..., Nature Of Support, ..., Support From/To dates.

Structure the draft does not disclose: the export has one row per entity-and-grant-support record, not one row per entity. Entities can carry two rows, one "In-Kind" and one "Direct Funding".

| | STD | TB |
|---|---|---|
| Participating rows (Participating=True) | 5,303 | 2,131 |
| Unique participating 340B IDs | 4,903 | 2,019 |
| Row-level In-Kind / Direct | 3,327 / 1,976 | 856 / 1,275 |
| IDs with ONLY in-kind row(s) | 2,927 | 744 |
| IDs with BOTH in-kind and direct rows | 400 | 112 |
| IDs with ONLY direct row(s) | 1,576 | 1,163 |
| IDs with at least one in-kind row | 3,327 | 856 |
| Draft's "in-kind" = first row per ID | 3,070 | 764 |
| Draft's "direct" = first row per ID | 1,833 | 1,255 |

So the draft's 3,070 / 1,833 / 764 / 1,255 reproduce only if each entity is collapsed to its first listed row. That is an arbitrary rule. The two-row entities have no stated order. The draft says "unique" but never states the collapse rule. The ledger locator ("unique participating Entity Type STD and TB; Nature Of Support") does not either.

Note: 3,070 + 1,833 = 4,903 is therefore arithmetic that exists only because of the collapse. Direct = 1,833 is not "entities funded directly"; 1,576 entities have only direct rows.

July 31, 2026 reconstruction (start <= 7/31 and no termination or termination > 7/31), same file:

| | STD | TB |
|---|---|---|
| Entities participating | 4,850 | 2,017 |
| First-row in-kind (draft's 3,030 / 761) | 3,030 | 761 |
| ONLY in-kind rows ("solely") | 2,887 | 741 |
| Both | 395 | 113 |
| Any in-kind row | 3,282 | 854 |

The notice says 2,893 of 4,858 (STD) and 741 of 2,017 (TB). On a "solely in-kind" reading, TB is 741 of 2,017, an exact match on both numerator and denominator. STD is 2,887 of 4,850, within 6 and 8 of the notice. The result is the same for any date from July 1 to Aug 31 (the set is unchanged). June 1 or June 30 gives 2,921 of 4,929 STD and 746 of 2,030 TB, so the notice sits in a narrow window around the July start and the six-entity residue is plausibly roll-in/roll-out timing or HRSA's internal view. That residue (6 STD) is the only unexplained difference, and it is not a 177.

## Attack results

1. Different scopes (July vs Dec 19). The notice states "As of July 2026". The draft concedes the file is not a July extract, then tries to close the gap with a reconstruction. The scope difference is stated in the document and the draft's own caveat concedes it; on its own this would make the mismatch weak. The reconstruction is what makes the draft appear to survive, and the reconstruction is flawed (see 3). Partial survival only as a scope point; dies as a finding.

2. Is Nature of Support "In-Kind" the same object as "claim eligibility based solely on in-kind"? No. This is the killing objection. The notice says "solely." In the export, 400 STD and 112 TB entities have both in-kind and direct-funding rows. They do not claim eligibility solely on in-kind. The draft counts them as in-kind if their first row happens to be in-kind. Using the notice's own word, the TB count reproduces to the unit. The draft's C3/C6 compare two different objects. The ledger even types C3 as "Nature of Support is In-Kind for 764" and then the draft equates this with the notice's "solely" group without stating the difference.

3. July 31 reconstruction. Mechanically fine on dates (my 4,850 and 2,017 match). It is not a fair check of the in-kind count because it applies the same first-row collapse. Fair version: 2,887 and 741 (above). The draft's sentence "the in-kind count on that set is still 20 above 741" is false on a like-for-like definition: it is 0 above.

4. Numbers absent from the locator. All notice numbers (2,893; 4,858; 741; 2,017; 60 and 37 percent; Dec 31, 2026 / Dec 31, 2027; January 1, 2027) are in the text. Page placement: footnote 4 and the 2,893/741 sentence are printed page 83875; the transition language is on 83875; effective date is 83873. The draft's locator "83873 and 83875" is accurate. Purchases figures are in the cited table. Not in any cited locator: the 3,070, 3,030 and the unique-row counts, because the export's collapse rule is undocumented (see 2). The notice's section III repeats 2,893 of 4,858 "since July 2026" for STD only; not used by the draft.

5. Other objections.
   - The notice's "active" is not defined; the draft treats "active" = "participating", and the TB match above shows that is reasonable.
   - The draft's "Inference" that the notice's count is "short of the public file" and that a reader "can't reproduce" it is false: TB reproduces exactly from the public file.
   - Dek: "Those clinics bought $2.86 billion in 340B drugs in 2025" attaches the entity-type total to the in-kind clinics and implies the stake belongs to the discrepancy. The draft's own caveat says the total is not split by support type. Misleading in the dek.
   - The View ("short of the public file by 177 STD entities and 23 TB entities") rests on the failed premise.
   - Same-object test failed, so a record_gap/discrepancy label is not supported. Also the notice's own summary was not the issue; the problem is the draft's definition.
   - Intent/crime: none alleged. Good.
   - Named persons: none. Good.

## Claims that survive

- C1 (notice text, footnote 4, effective date): supported.
- C2 (transition and Jan 1, 2027 language): supported. Note the draft's paraphrase "clinics that were participating on December 31, 2026" is fine.
- C5 (purchase table figures): supported (text identical on re-fetch).
- Arithmetic that 4,903 - 4,858 = 45 and 2,019 - 2,017 = 2 is correct as subtraction, but it compares a Dec 19 count with a July count and means nothing on its own.

## Claims that die

- C3 as used (3,070 / 764 as "in-kind entities" and 1,833 / 1,255 as "direct funding"): wrong object. The first-row collapse is arbitrary.
- C4 (3,030 / 761 on July 31): same flaw.
- C6/C7 arithmetic (177, 23, 137, 20): not a finding.
- The finding line, dek, "Why the July date does not close the gap" section, Inference paragraphs, and View.

## Sentences that must change (if any version is revived)

- Dek: "The public 340B file on December 19 marks 3,070 of 4,903 participating STD clinics that way." Remove. 2,927 STD (and 744 TB) have only in-kind rows on December 19.
- Finding: "The public OPAIS export on December 19, 2026 marks 3,070 of 4,903 ... and 764 of 2,019 ... as in-kind. The differences are 177 STD entities and 23 TB entities." Remove.
- Stakes: "STD clinics bought $2,860,922,521 ..." must not be tied to the in-kind group.
- "The public export ... marks 3,070 ... as in-kind, and 1,833 as direct funding." Wrong, see table.
- "New participation after July does not account for the in-kind gap ... the in-kind count on that set is still 20 above 741." False on the solely-in-kind basis (741 = 741).
- "A reader of the public file has 3,070 and 764." False; a reader can derive 741 TB exactly.
- View: "the stated scale of the in-kind group is short of the public file by 177 STD entities and 23 TB entities." Remove.
- Ledger C3/C4 locators must state the collapse rule, and the evidence log must say rows are per-grant-support, not per-entity.

## Remaining gaps and what is left

- A narrower, possibly publishable observation: the public file contains 400 STD and 112 TB participating entities with both in-kind and direct-funding rows, and the notice's "solely in-kind" count depends on how those are treated. That is a definition note, not a measured discrepancy, and it is probably not enough for Phase 2.
- Residual: STD 2,887 vs 2,893 (6) and denominator 4,850 vs 4,858 (8). Possibly roll-in/roll-out, or HRSA's "active" excludes/includes something. Too small and unexplained to publish on; would need the extract behind the notice.
- Whether OPAIS row order means anything: untested; irrelevant once "solely" is applied.
- Export retrieval was not reproducible by HTTP here; the workbook came from the earlier session. Sha matched.

## Verdict: KILL. (Hold only if the reporter wants to re-scope; do not publish.)
