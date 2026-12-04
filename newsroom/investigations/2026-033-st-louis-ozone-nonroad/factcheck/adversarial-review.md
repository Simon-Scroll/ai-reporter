# Adversarial review: St. Louis ozone nonroad baseline

Reviewed: `newsroom/drafts/st-louis-ozone-nonroad-baseline.md`, the claim ledger, and both evidence notes.
Method: re-ran `npm run fetch-doc` on both Federal Register PDFs. sha256 values match the evidence notes (`dc8042ac...1226` for 2026-24690 and `12547cc7...9166` for 2026-24689). I checked every number against the cached PDF text (`.cache/docs/dc8042acbcd23944.txt` for Illinois, `.cache/docs/12547cc763a639c1.txt` for Missouri). The evidence notes were not used as the reference. No intent is alleged here.

## Same-object test

| Dimension | Illinois 2026-24690 | Missouri 2026-24689 | Same? |
|---|---|---|---|
| Geography | "Missouri" block of the bi-state St. Louis area, Tables 2 and 3 | "Missouri" block of the same area (Franklin County limited to Boles Township) | Yes by label. Illinois does not describe the Missouri block's geography. |
| Year | 2023 attainment year | 2023 attainment year | Yes |
| Pollutant | NOx | NOx | Yes |
| Category | Nonroad | Nonroad | Yes by label. Definitions differ in wording (see gaps). |
| Unit | tons per ozone season day | tons/ozone season day | Yes by label. Missouri says its nonroad run is a "typical weekday in July". |

The two cells are the same labeled object in the same bi-state table structure. Rows around them agree where the draft says they agree.

- 2017 Missouri nonroad NOx is 26.74 vs 26.7.
- 2030 is 18.93 vs 18.9.
- 2037 is 18.79 vs 18.8.
- 2023 on-road NOx is 31.24 vs 31.2.
- 2023 nonpoint NOx is 5.15 vs 5.2.

Only 2023 diverges: 11.56 vs 21.3.

Neither notice mentions the other's figure. "11.56" appears 0 times in Missouri's text, and no 21.3 or 21.26 appears in Illinois's nonroad context. Neither notice has a footnote, caveat, or sentence that reconciles the two.

## Claims that survive

Verified character for character against the PDF text:

- **C1, C2.** Document numbers, FR pages (79626 and 79608), dockets, and January 4, 2027 comment dates match.
- **C3.**
  - Illinois Table 2: Missouri nonroad NOx is 26.74 / 11.56 / -15.18.
  - Illinois Table 2: the entire-area nonroad cell is 34.90 / 19.40.
  - Illinois Table 2: the entire-area total is 224.24 / 130.19 / -94.05.
  - The text says "decreased by 94.05".
- **C4.**
  - Illinois Table 3 (91 FR 79637): Illinois nonroad 2023 is 7.84.
  - Table 3: Missouri nonroad is 11.56 / 18.93 / 18.79 / 7.23.
  - Table 3: the entire-area nonroad cell is 29.10 / 26.13 / 25.78 / -3.32.
  - Table 3: the entire-area total is 139.89 / 108.24 / 97.22 / -42.67.
- **C5.**
  - Missouri Table 2: Missouri nonroad is 26.7 / 21.3 / -5.5.
  - Missouri Table 2: the Missouri total is 172.9 / 105.1, and the entire area is 219.0 / 139.5 / -79.5.
  - Missouri Table 3: Missouri nonroad is 21.3 / 18.9 / 18.8 / -2.5.
  - Missouri Table 3: the entire-area nonroad cell is 29.1 and the entire-area total is 139.5 / 109.1 / 98.0 / -41.5.
  - The text says "79.5", and Table 3 says -41.5.
- **C7 (design values).** The monitor tables agree for every monitor and year.
  - The 2023-2025 values are 0.070 at most sites, 0.069 at Blair Street, and 0.067 at the St. Clair RAPS Trailer.
  - The Jefferson monitor's 2025 fourth-high is 0.071, and its design value is 0.070 (0.078 / 0.061 / 0.071).
  - Both notices state the area design value is 0.070.
  - The draft's "highest is 0.070" is correct.
  - The 2023 on-road figures (31.24 / 20.76 vs 31.2 / 20.8) are correct.
- **C8.**
  - Missouri's Table 4 footnote gives banked VOC credits of 3.1 and 2.4 tons/day in 2030 and 2037 and none in 2023.
  - Illinois's Missouri point VOC row is 9.58 / 9.52 / 9.51.
  - 9.52 + 3.1 = 12.62 (printed 12.6), and 9.51 + 2.4 = 11.91 (printed 11.9). The credits fully account for the future-year VOC point difference, as the draft says.
- **C9.**
  - 2017 Missouri on-road is 73.65 / 34.36 in Illinois and 68.9 / 22.1 in Missouri.
  - 2017 Missouri nonroad NOx is 26.74 vs 26.7.
  - Missouri does state that it asked EPA to replace the approved 2017 base-year inventory, mainly to move the on-road and nonroad components to MOVES5, and that it made "minor corrections" to point and nonpoint.
  - The draft's wording, that this is not tied to Illinois's numbers, is appropriately cautious.

Arithmetic, recomputed:

| Expression | Result | Verdict |
|---|---|---|
| 7.84 + 11.56 | 19.40 | Equals Illinois Table 2 area nonroad. Survives. |
| 29.10 - 7.84 | 21.26 | Rounds to 21.3. Survives. |
| 29.10 - 19.40 | 9.70 | Survives. |
| 139.89 - 130.19 | 9.70 | Survives. |
| 18.79 - 11.56 | 7.23 | Equals the printed net change. Survives. |
| 18.8 - 21.3 | -2.5 | Equals the printed net change. Survives. |

Other checks:

- **Column consistency.** Illinois Table 3's 2030 and 2037 area columns tie exactly to the state rows: 7.20 + 18.93 = 26.13, and 6.99 + 18.79 = 25.78. Only the 2023 area nonroad cell (29.10) and total (139.89) fail to tie to the state rows above them.
  - The area cell is also internally consistent with its own -3.32 net change (29.10 - 25.78).
  - The 2023 state rows sum to 34.42 + 95.78 = 130.20, not 139.89. The gap is 9.69 against the Table 3 state rows and 9.70 against the Table 2 printed total (130.19). Both are consistent with "about 9.7".
- **Illinois self-inconsistency.** This is a real, verifiable finding. Within one Illinois notice, Table 2's area 2023 nonroad is 19.40 and Table 3's is 29.10. Both tables are "2023 attainment year" and "entire area".
- **Missouri's arithmetic.** Missouri's 2023 area nonroad is 29.1 = 21.3 + 7.8, so its table is internally consistent. This is also consistent with the Illinois Table 3 area figure.

## Alternative explanations tested

- **Banked credits.** Dead as an explanation. Missouri's footnotes say no banked credits are in any 2023 point inventory (NOx or VOC), and credits are a point-source concept in 2030 and 2037. They cannot touch a 2023 nonroad cell.
- **Rail vs nonpoint classification.**
  - Illinois defines nonroad as including airport equipment, landscaping, and rail.
  - Missouri's nonroad definition lists construction, agriculture, nonroad transportation, and recreation, and does not mention rail.
  - Missouri's methods text groups "CMV/rail/aircraft" with nonpoint, derived from 2017 NEI and a 2016v1 platform. A category-boundary difference is therefore possible in principle.
  - It does not fit the numbers. A reclassification would show up as an offset in another Missouri-block row, but the other rows barely move: nonpoint 5.15 vs 5.2, on-road 31.24 vs 31.2, and point 47.83 vs 47.4.
  - The Missouri-block 2023 totals differ by 9.32 (105.1 vs 95.78), almost the whole nonroad gap of 9.74, so there is no compensating row.
  - Also, Missouri's nonpoint row is the larger of the two by only 0.05, nowhere near enough to hold 9.7 tons.
  - The 2017, 2030, and 2037 nonroad cells agree, so any classification difference would have to apply to 2023 only.
- **One-decimal rounding.** Dead. The maximum rounding error is 0.05 per cell. The gap is 9.74 (21.3 - 11.56), about 190 times that. Missouri's own footnote about "totals may not add up exactly due to rounding" cannot cover it. 7.8 vs 7.84 and 2037's 18.8 vs 18.79 show the rounding behaviour: it shows up only at the second decimal.
- **Different method (2022v2 vs MOVES5 defaults).**
  - This cannot be ruled out, and it is the leading unconfirmed explanation. It is not a kill.
  - Illinois says "2023 emissions were obtained from EPA's 2022v2 emissions inventory and modeling platform" for the nonroad category. Illinois writes this about the inventories it provided, so it is not stated to apply to the Missouri block.
  - Missouri says it used MOVES5 defaults for 2017 and 2023, for a typical July weekday.
  - If both blocks came from the same Missouri inputs in 2017, 2030, and 2037 but not in 2023, no notice says why.
- **"Ozone season day" vs "typical weekday in July".** A definitional difference could explain a level difference between two methods. It would not be expected to produce agreement in 2017, 2030, and 2037 and a near-2x split only in 2023.

## Claims that die or must be softened

1. **"The Illinois area-wide total adds up only if the higher number is used" (dek).** It is true to about +/-0.02: with 21.26, 53.97 + 6.61 + 50.21 + 29.10 = 139.89, and the state rows with 21.26 sum to about 139.90. The wording is correct, but the dek reads as if it proves 21.3 is the right number. It only shows that Table 3's area column was built from something near 21.26. **Soften to "the Table 3 area column fits".**
2. **"That 2023 area total sits with Illinois Table 3, not with Illinois Table 2" (body, after C5).** Dies as written. Missouri's 139.5 is not equal to Illinois Table 3's 139.89. They differ by 0.39 because Missouri's 2023 point NOx is 47.4 against Illinois's 47.83 for the same block (see below). Rewrite to "close to" or drop. It is also not rounding: 47.83 rounds to 47.8, not 47.4.
3. **"The notices do not describe the same nonroad procedure" / C6.** The wording is too strong as a contrast. Illinois's 2022v2 sentence is scoped to Illinois's own inventory and the 2030/2037 projections, and does not say how the Missouri-block rows in Table 2 and Table 3 were sourced. The draft presents it as a contrast between the two notices, but the Illinois notice never says where its Missouri nonroad row came from. **Rewrite as a gap, not as a documented methods difference.**
4. **"The Illinois notice already contains both answers."** Survives only as arithmetic inference (labeled). It must not be presented as fact that Illinois "has" 21.3 anywhere. 21.26 is a derived value, not printed.

## Does either notice already state the finding?

No. Neither notice mentions the other's 2023 Missouri nonroad value or any discrepancy. A reader of either notice alone would not see it. The Illinois internal mismatch (19.40 vs 29.10) is visible only by comparing Table 2 and Table 3 inside the same notice. The finding is not in either source's own summary.

The draft's "net change +7.23 vs -2.5" framing is accurate. It is a consequence of the 2023 cell alone, because the 2037 endpoints agree (18.79 vs 18.8).

## Remaining gaps

- **No reconciling record located.** The Illinois maintenance plan, Missouri maintenance plan appendices (Missouri says Illinois inventory details are in Illinois EPA's plan), and the dockets (EPA-R05-OAR-2025-4182, EPA-R07-OAR-2026-8054) were not read. The draft rests on the two proposals. Missouri's "appendix B" 2023 detail and the Illinois plan inventory could show which number is the plan's own. State the retrieval boundary in the piece: only the two proposals were checked.
- **Undisclosed second discrepancy.**
  - Missouri-block point NOx 2023 is 47.83 (Illinois) vs 47.4 (Missouri). 2017 is 72.43 vs 71.9, and 2030 is 46.28 vs 47.1.
  - None of that is rounding, and the Missouri footnote credits for NOx point (0.2 / 0.1) do not close the 2030 or 2037 gap.
  - The draft is silent on this. A reader of both tables will notice, and it dilutes any claim that the two proposals "print the same inventory except nonroad". The draft should say the Missouri-block totals do not match in other cells either (2023 total 95.78 vs 105.1), so 11.56 vs 21.3 accounts for about 9.74 of the 9.32 net difference. The nonroad gap is by far the largest, and the rest nets to about -0.4.
- **Which number is EPA's maintenance baseline.** Neither proposal says whether the Illinois action's maintenance test uses 11.56 or 29.10 for the area. Both notices say future emissions must stay "at or below 2023 levels", and neither says which 2023 area nonroad figure. Whether a plan's actual maintenance demonstration depends on this cell is not shown. For NOx the area total falls under either figure (130.19 or 139.89 down to 97.22), so the "maintenance test" sentence in the dek overstates the stakes unless the piece says the margin is large under both.
- **The View's "swing of about 9.7 tons" and "about 9 percent of 105.1".** 9.74 / 105.1 is 9.3 percent, and 9.70 / 105.1 is 9.2 percent. "About 9 percent" is acceptable. Note it is a share of Missouri's own total, not of the Illinois-notice total (95.78, where it would be 10.1 percent).
- **Geography of the Missouri block.** Missouri's 2023 nonroad includes Franklin County at 20 percent (Boles Township). Illinois does not say what counties or Boles treatment its Missouri block uses. A Boles-Township scaling difference is a possible geography explanation and cannot be excluded from these documents. It is unlikely to change a figure by a factor of about 2 in one year only.
- **Illinois nonroad sentence scope** (see claim 3 above).
- **Names and identity.** No named person or firm is accused. Agencies named (EPA, Illinois EPA, MoDNR) are cited as sources, with no accusation.
- **finding_type.** `discrepancy` is accurate: two official primaries, one about the same labeled cell, plus an internal inconsistency. This is not a `record_gap` recap.
- **Claim hygiene.**
  - C1-C10 are all used in the body, and every body `(C#)` matches a declared claim.
  - The ledger's C10 is labeled `inference` and the body labels it **Inference**.
  - The View is labeled and does not allege intent, error, or fault.
  - The Illinois notice's own inconsistency and the Missouri disagreement are described as printed figures.
  - Frontmatter is still `status: draft`, which is correct for `drafts/`.

## Communications-office reply consistent with the documents

"The Missouri portion of the inventory was developed by MoDNR with MOVES5 defaults. The Illinois proposal's Missouri rows may reflect an earlier or different run, or a typo in the state rows, and the 29.10 area figure was the correct one." The documents do not rule that out, and the draft must not choose between 11.56 and 21.3. The draft mostly honors this ("does not say which inventory is the true emissions"). Keep that line.

## Recommendation

**DRAFT (hold until the cadence allows publishing), with the fixes above. Not kill.**

The same-object test passes. Same area, year, pollutant, and category label in the notices' parallel tables, with agreement in every adjacent year and row. The gap is 190 times any rounding error. Neither source explains it. Banked credits, rail/nonpoint classification, and rounding are each ruled out by the printed numbers, and the Illinois Table 2 vs Table 3 inconsistency is verifiable within one document.

If the cadence allowed publishing today, I would publish only after these edits:

1. Change "sits with Illinois Table 3" to "close to" (139.5 vs 139.89), and disclose the 47.83 vs 47.4 point NOx difference.
2. Recast the 2022v2 vs MOVES5 sentence as an unresolved gap, not a documented methods contrast.
3. Add a retrieval-boundary line: only the two proposals were checked, and the maintenance plans and dockets were not.
4. Soften the dek's "adds up only if" and state that the maintenance conclusion for the area may not turn on this cell.

## Who reviewed

Fresh subagent, model claude-sonnet-5-5-medium. It was given only the skeptic skill, the draft, the claim ledger, and the two evidence notes, and it re-fetched both load-bearing PDFs and checked the numbers against the PDF text.
