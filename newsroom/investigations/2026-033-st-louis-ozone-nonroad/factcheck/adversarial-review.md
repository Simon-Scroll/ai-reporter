# Adversarial review: st-louis-ozone-nonroad-baseline

Reviewed: 2026-12-15. Draft status: `draft`, `finding_type: discrepancy`.

Method: both load-bearing PDFs were re-fetched with `npm run fetch-doc`. sha256 values match the evidence notes (IL `dc8042ac...`, 17 pp; MO `12547cc7...`, 19 pp). Every load-bearing number was checked against `.cache/docs/dc8042acbcd23944.txt` (Illinois) and `.cache/docs/12547cc763a639c1.txt` (Missouri), not against the draft or the evidence notes. Page markers were mapped to the Federal Register printed page header on each file page.

## Claims that survive

All cell values verified character for character against the extracted tables.

- **Same cell, two values (C3, C4, C5, C9).**
  - Illinois (91 FR 79635, Table 2; 79637, Table 3) prints Missouri nonroad NOx as 26.74 (2017), 11.56 (2023), 18.93 (2030), 18.79 (2037), net change +7.23.
  - Missouri (91 FR 79617 Table 2; 79620 Table 3) prints 26.7, 21.3, 18.9, 18.8, net change -2.5.
  - 2017, 2030 and 2037 agree to rounding. Only 2023 does not. The draft's "the year that does not match is the attainment year" is correct.
- **Illinois's internal inconsistency (C3, C4).** This is the strongest part of the piece.
  - Table 2 area nonroad 2023 is 19.40 (7.84 + 11.56) and the area total is 130.19. The text says -94.05 for 2017 to 2023, and 224.24 - 130.19 = 94.05.
  - Table 3 area nonroad 2023 is 29.10 and the area total is 139.89. The same table's Missouri row is 11.56.
  - Net -3.32 and -42.67 in Table 3 are consistent with the 29.10 and 139.89 starting values.
  - So the Illinois notice carries both 19.40/130.19 and 29.10/139.89 for the same area and year. Within Table 3, only the 2023 column is off (2030 and 2037 area totals do sum).
- **Missouri side (C5).**
  - Missouri nonroad 21.3, Missouri total 105.1 (47.4 + 5.2 + 31.2 + 21.3 = 105.1), area nonroad 29.1, area total 139.5. The text says -79.5 (2017 to 2023) and -41.5 (2023 to 2037).
  - The Missouri notice is internally additive with 21.3.
  - Illinois's Missouri total 95.78 is additive with 11.56 (47.83 + 5.15 + 31.24 + 11.56 = 95.78).
- **Arithmetic (C10).**
  - 29.10 - 7.84 = 21.26, which rounds to 21.3.
  - 29.10 - 19.40 = 9.70.
  - 139.89 - 130.19 = 9.70.
  - 21.3 - 11.56 = 9.74.
  - 105.1 - 95.78 = 9.32.
  - 47.83 rounds to 47.8.
  - 9.7 / 105.1 is about 9.2 percent, so "about 9 percent" holds.
- **C11.** Missouri point NOx 2023 is 47.83 (IL) vs 47.4 (MO). Missouri totals are 95.78 vs 105.1.
- **C7.** The monitor tables match (Illinois on 79628, Missouri's table in the 79613 to 79615 range). The highest design value is 0.070. Jefferson 29-099-0019 is 0.078 / 0.061 / 0.071 with a design value of 0.070 in both. Missouri-portion 2023 on-road is 31.24 / 20.76 (IL) vs 31.2 / 20.8 (MO).
- **C8.** The Missouri Table 4 footnote says 3.1 and 2.4 tons/day of banked credits in 2030 and 2037, and none in 2023. Missouri point VOC 2030 is 12.6 (12.6 - 3.1 = 9.5, consistent with Illinois's 9.52). Illinois's Missouri point VOC row is 9.58 / 9.52 / 9.51.
- **C9.** 2017 Missouri on-road is 73.65 / 34.36 (IL) vs 68.9 / 22.1 (MO). Missouri says it is replacing its approved 2017 inventory to update on-road and nonroad to MOVES5. The draft correctly does not equate the Illinois numbers with the replaced inventory.
- **C1, C2.** Document numbers, FR start pages (79626, 79608), dockets (EPA-R05-OAR-2025-4182, EPA-R07-OAR-2026-8054) and the comment deadline (January 4, 2027) are all correct.
- **C6.** The Illinois sentence reads "For the nonroad category, 2023 emissions were obtained from EPA's 2022v2 emissions inventory and modeling platform". It sits in a passage that begins "Illinois has provided inventories". Nowhere does the Illinois notice say where its Missouri rows came from. The Missouri notice does say MOVES5 defaults and a typical July weekday, and "Illinois emissions were provided by the Illinois EPA". The draft's wording is accurate.
- **Recap check.** Neither notice states the Missouri 2023 nonroad mismatch or reconciles it.
  - The only "error" language in the Illinois notice concerns an I/M modeling table (Table 5.2, 79632 area) and is unrelated.
  - Neither notice cross-references the other's inventory numbers. This is not a recap of a summary.
- **Intent / crime.** None alleged. "What this does not prove" disclaims lower-number-chosen-on-purpose. The View is labeled and rests on printed numbers.
- **Citations.** Every `(C1)` to `(C11)` in the body maps to a declared claim, and every declared claim is cited.
- **finding_type.** `discrepancy` is accurate. This is two printed values for one cell, not a missing record.

## Claims that die or must be rewritten

1. **"9.70 tons higher than the sum of its own state rows" (frontmatter `finding`) fails by 0.01.**
   - Table 3's state rows for 2023 are 34.42 (IL) and 95.78 (MO), which sum to 130.20.
   - 139.89 - 130.20 = 9.69, not 9.70.
   - 9.70 is only reached against Table 2's printed 130.19, which is a different table.
   - The nonroad cell is exact: 29.10 - (7.84 + 11.56) = 9.70.
   - **Fix:** anchor the "own state rows" sentence on the nonroad cell, or write "9.7" and name Table 2's 130.19 as the comparator.
2. **"banked credits ... that were not emitted in 2023" (What this does not prove, C8) is an overreach.**
   - The footnote says no banked credits are *included in* the 2023 inventory.
   - Credits are not emissions, so "not emitted" is wrong.
   - **Fix:** use "that are not included in the 2023 inventory".
3. **"2022v2 platform" juxtaposition (C6) can mislead.**
   - The draft states the 2022v2 sentence directly before the Missouri rows. A reader could infer 2022v2 explains the Missouri line.
   - The Illinois sentence is plainly about Illinois's own inventory.
   - The draft hedges ("does not say"), so this survives as written. It must not be expanded into a cause.

## Remaining gaps

- **Dockets not read.**
  - Neither docket (EPA-R05-OAR-2025-4182, EPA-R07-OAR-2026-8054) nor the state maintenance-plan appendices were checked.
  - Missouri says detail is in its Appendix B, and Illinois's submittal is in its docket.
  - A communications office would say: "Illinois's Table 3 carried an old Missouri placeholder; Missouri's appendix is the source of record; it does not change attainment or maintenance."
  - That answer is consistent with the printed pages. Nothing here rules it out.
  - The skill's carve-out requires a *real retrieval* showing no public reconciling record. A docket check has not been done. This is the main reason the piece is not ready.
- **Scope and definitions not fully locked.**
  - Missouri's inventory is for a "typical weekday in July" with MOVES5 defaults, and Franklin County is cut to Boles Township at 20 percent.
  - Illinois does not state its Missouri rows' day type or Boles Township treatment.
  - Because the 2017, 2030 and 2037 nonroad cells and the other 2023 categories agree to rounding, a systematic definition difference is unlikely. It is not excluded.
- **Other Missouri 2017 cells diverge and are not discussed.**
  - Missouri point NOx 2017 is 72.43 (IL) vs 71.9 (MO). Missouri total NOx is 178.12 vs 172.9. Area total is 224.24 vs 219.0. The area 2017 to 2023 declines are 94.05 vs 79.5.
  - The draft covers on-road only.
  - The nonroad 2023 gap is the largest single-cell discrepancy in the tables checked, but "two proposals differ in many Missouri cells" is part of the honest picture.
  - A reader could ask why the headline is nonroad and not "the 2017 to 2023 area decline differs by 14.5".
- **Locator precision.**
  - The Missouri source locator says "Table 2 at 91 FR 79617". The area-wide rows (29.1, 139.5) are on 79618, with the Table 2 continuation.
  - The 41.5 text is on 79620, not 79619.
  - Illinois locators check out. The nonroad method paragraph sits wholly on 79634 (the evidence note says 79634-79635).
  - **Fix:** cite 79617 to 79618 for Missouri Table 2.
- **Prior published pieces.** I was told not to read the journal, so I did not check whether a prior published piece was a `record_gap`. This is a `discrepancy`, so the rule does not bite.
- **Materiality.** The area-wide maintenance test passes under either printed total. The draft says so. The reader-outside-the-niche test is weak: the mismatch changes a sub-line from rising to falling, not the conclusion.

## Recommendation: DRAFT (do not publish yet)

- The core finding is real and survives on the printed pages. The Illinois notice prints Missouri 2023 nonroad NOx as 11.56 in Tables 2 and 3, and prints a Table 3 area cell consistent with about 21.26. The Missouri notice prints 21.3.
- The numbers are verified except the 9.70 vs 9.69 "state rows" phrasing and the "not emitted" wording, which must be corrected.
- Before publishing:
  1. Fix the two wording errors and the Missouri Table 2 locator (79617 to 79618).
  2. Check the two dockets and Missouri's Appendix B for a public reconciling record. If one exists, the piece becomes a recap of a known correction, which is a **kill** or **continue** outcome.
  3. If the docket shows nothing, publish with the stated limits.
- No allegations of intent or crime need removal. Do not publish on the current frontmatter `finding` wording.

## Failed numbers

- 9.70 as "higher than the sum of its own state rows" (Table 3): the correct value is 9.69 (139.89 - 130.20). 9.70 holds only against Table 2's 130.19, and for the nonroad cell (29.10 vs 19.40).
- No other cell, total, net change or text figure failed.

## Who reviewed

Fresh subagent, model claude-sonnet-5-5-medium. It saw only the skill, the draft, the claim ledger and the two evidence notes, then re-opened both Federal Register PDFs itself. It did not read the journal or the reporter's narrative.

## Reporter follow-up, 2026-12-15

The subagent recommended draft until the dockets were checked. The Federal Register API lists one document in each docket and no correction. regulations.gov returned 403 for a missing API key. Illinois's posted maintenance plan and Missouri's Appendix B are public.

Appendix B Table 1 and Table 15 print 11.56 tons per ozone-season day of MOVES5 nonroad nitrogen oxides. Table 1 and Table 21 print 9.69 tons for aircraft, commercial marine, and rail. 11.56 plus 9.69 is 21.25. The Missouri proposal prints 21.3. The Illinois proposal's Missouri row matches 11.56. The same-object test fails. The draft was killed and was not published.
