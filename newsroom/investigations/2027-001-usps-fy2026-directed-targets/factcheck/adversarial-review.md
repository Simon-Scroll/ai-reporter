# Adversarial review — USPS FY 2026 directed targets

Reviewed January 2, 2027, by a fresh skeptic subagent (`gpt-6.2-sol`), not the reporter.

**Recommendation: DRAFT.** No killing objection to 17 of 20. The cohort result is neither the USPS scorecard nor an FY 2026 finding by the Commission. Fix the scope and comparisons below. The six-day cadence bars publication before January 5, 2027.

I independently reopened the [FY 2025 determination](https://www.prc.gov/sites/default/files/reports/Annual%20Compliance%20determination.pdf) and [FY 2026 compliance report](https://prc.arkcase.com/api/prc-dockets/filing/downloadFile?fileId=266643&inline=false) with `npm run fetch-doc`. I also reopened the [USPS-FY26-29 ZIP](https://prc.arkcase.com/api/prc-dockets/filing/downloadFile?fileId=266555&inline=false), its [preface](https://prc.arkcase.com/api/prc-dockets/filing/downloadFile?fileId=266554&inline=false), the [FY 2025 USPS compliance report](https://prc.arkcase.com/api/prc-dockets/filing/downloadFile?fileId=250714&inline=false), and the [FY 2026 Annual Report to Congress](https://about.usps.com/what/financials/annual-reports/fy2026.pdf). The counts below come from the documents, not the evidence excerpts. The USPS report and its attachments are parts of the same filing package, not independent corroboration by different organizations.

## Claims that survive

- **C1–C2 — exactly 20 directed products/categories.** The March 27, 2026 determination, printed pp. 2–3 and 73–76, says 20 out of 27 and directs USPS to meet applicable FY 2026 targets. Appendix A's list starts on p. 7 of 14 and continues on p. 8 of 14: eight First-Class/international rows, six Marketing Mail, two Periodicals, three Package Services and one Special Services. The list includes separate service-speed rows but treats combined labels such as Media Mail/Library Mail as one row. Cite Appendix A **pp. 7–8**, and pp. 71 and 74 for the decade-long Two-Day Letters/Postcards example.
- **C3 — three met, 17 missed.** Match each Appendix A row to Table 11 in the December 29, 2026 USPS filing (cover stamp: Filing ID 141582; printed p. 22). Compare FY 2026 score with FY 2026 target; equality counts. The three are Single-Piece Letters/Postcards Three-to-Five-Day (**84.7 / 81.75**), High Density and Saturation Letters (**96.0 / 96.00**; raw Marketing Mail workbook score **96.00342294**), and Bound Printed Matter Parcels (**99.4 / 99.20**). The remaining 17 are below their targets. Cite both documents for the cohort count.
- **C3 — the 7-of-29 sentence does not state the finding.** USPS discloses 7 of 29 on printed p. 21; Table 11 reproduces all seven. The other four passes are Ancillary Services, International Ancillary Services, Money Orders and Stamp Fulfillment Services. Each was already above or at target in FY 2025 (FY 2025 ACR, Table 11, and FY 2025 ACD, p. 76), and none is in Appendix A's 20. The determination supplies the earlier cohort; the USPS report supplies the later outcomes. The original work is the cohort comparison, not the fact that USPS missed most overall targets. Do not frame the two counts as a contradiction or suggest USPS concealed its misses.
- **C4 — outbound international arithmetic survives.** FY 2026 Table 11: **56.5%** on a target of **80.00%**; Table 12 and the original FY 2025 ACR Table 11 both give **67.7%** for FY 2025. The reported score fell **11.2 percentage points** and missed the FY 2026 target by **23.5 points**, the largest FY 2026 shortfall among the 20. The FY26-29 report §1.a–b and the international supplement pp. 3–4 impose an important limit on what that score means (below).
- **C5 — six lower reported scores, 14 higher.** Table 12 (p. 23) and the original FY 2025 ACR Table 11 agree on the six declines: Presort Overnight **93.3 → 92.5**; outbound international **67.7 → 56.5**; Marketing Mail Parcels **97.9 → 97.8**; High Density and Saturation Flats/Parcels **90.6 → 88.3**; Marketing Mail Flats **80.1 → 78.9**; Post Office Box Service **86.0 → 85.4**. Include the 14 increases for context. The lower-score count is descriptive, not a significance test or proof of slower delivery under fixed standards.
- **C6 — both Two-Day misses, and the 78.0 choice, survive.** Table 11 and the FY26-29 Service Performance Report, §1.b, p. 3, give Letters/Postcards **86.0 / 87.50** and First-Class Flats **78.0 / 80.00**. `FCM On-Time Performance` cells D10 and D18 store **86.045416887012** and **78.00278029**, respectively, both displayed to one decimal. Table 12 gives Flats **78.2**: this is not rounding of D18. Keep the disclosed discrepancy and use Table 11 for target comparisons. Either value misses the target and is above the reported FY 2025 score of **73.4**.
- **C7 — volume context only.** `FY26_AttachB_Total MeasuredUn-MeasuredVol.xlsx`, `FY26`, Total First Class Mail, stores **30,574,850,157.970417** in B4 (`Total Number of Pieces (RPW-ODIS)`) and **19,955,077,404** in B5 (`Total Number of Pieces in Measurement`). The draft's **30,574,850,157.97** rounds the underlying value, but the sheet displays whole pieces. Use **about 30.6 billion**, **about 20.0 billion in measurement**, or **65.27%** (B10). This is a class-wide volume, not the number of late pieces or the denominator of the 20-row analysis.
- **C8 — no composite leaked into the count.** The Annual Report, pp. 38–39, defines Single-Piece First-Class Mail to include letters, postcards and flats, then gives Two-Day **85.77 / 87.00**, a **1.23-point** miss. ACR Table 11's Two-Day letters-and-cards row excludes flats and has an **87.50** target. Neither this Annual Report measure nor the related quarterly PDF's annual row belongs in the cohort calculation. Cite C3 as well as C8 where the draft contrasts the numbers.

All eight declared claim IDs are cited in the body and all body IDs are declared. `status: draft` is correct. `finding_type: discrepancy` is defensible for the measured gap between a regulator-directed target and the reported score, not for incompatible accounts of the same denominator. The labeled View contains no explicit accusation of intent, crime, or fraud.

## Claims or readings that fail

- **“56.5 percent on time” as an estimate of delivery abroad.** The filed outbound measure stops at the final outgoing processing scan at a designated U.S. international service center, when the pieces are sorted and ready to leave. It does not measure foreign delivery. The international supplement also says the FY 2026 outbound service standard went into effect that year. State both limits with the outbound example and cite the service report §1.a–b and international supplement pp. 3–4 (add those locators to C4). Say the *reported score* fell, not that end-to-end transit under an unchanged standard deteriorated by 11.2 points. The supplement itself already presents the two years and says both missed target; that example is disclosed evidence, not the original finding.
- **“Ordered back to target” and “were still late” as shortcuts.** These categories had already missed FY 2025 targets; “back” implies earlier attainment not established here. FY 2026 targets were filed November 29, 2025 (FY26-29 Preface, p. 2), before the March directive. The FY 2026 measurements cover October 1, 2025–September 30, 2026 (`FCM On-Time Performance` B3); an annual score does not isolate what happened after the order or show whether USPS ignored it. Say “17 of 20 categories the regulator directed USPS to bring up to their FY 2026 on-time targets missed those targets.” In the stakes, describe categories missing targets rather than saying the mail itself “was still late.” In the View, remove “did not ask for a general improvement narrative”; the Commission expressly also asked for analysis, corrective plans and reporting.
- **C6–C7 as claims of literal spreadsheet display.** The spreadsheet stores, rather than prints, **78.00278029**. The volume workbook does not display a fractional count of physical pieces. Replace the excess precision in the article. Avoid calling the service report and workbook independent sources.

## Remaining gaps and publication checks

- There is no FY 2026 Commission compliance judgment in the reviewed record. USPS's filing establishes reported target outcomes, not a new finding of legal noncompliance. Don't infer causes for the cohort, failure to implement corrective actions, or a full year of nonresponse. The most direct USPS reply is that scores rose for 14 of these 20 and that 16 of the 19 directed rows with a Day +1 value reach the same numerical threshold at that longer window (Table 11; Post Office Box Service has no Day +1 score). Neither changes the on-time count. Use this context if needed and distinguish the longer window from meeting the original target.
- The cause of Flats **78.2 versus 78.0** is not established. A second non-dispositive conflict: the original FY 2025 ACR lists Outside County Periodicals at **79.1**, while the Commission's FY 2025 determination (p. 75) and FY 2026 ACR Table 12 use **78.6**. Both are below its FY 2025 target of **84.00** and below its FY 2026 score of **80.4**. Neither conflict changes the cohort or the counts.
- Do not add the USPS narrative's p. 21 “20 of 29” improvement claim as a cross-check without attribution and reconciliation. A direct reading of Table 12's published scores gives 16 increases, 10 decreases and three ties across 29; those are not the cohort figures. The p. 21 **7 of 29 met target** statement does reconcile to Table 11.
- For reader auditability, link or show the 20-row calculation, make the two-source method explicit, and update the draft/ledger locators above. The review does not change the draft or clear it for publication.

## Recount from Appendix A and FY 2026 ACR Tables 11–12

Table 11 supplies the target and current score for the target check. Table 12 supplies the two scores for the direction check. The only FY 2026 score difference between those tables in this cohort is noted inline.

| Appendix A row (short name) | FY 2026 target | FY 2026 score (T11) | FY 2025 score (T12) | Target result |
|---|---:|---:|---:|---|
| Single-Piece Letters/Postcards Two-Day | 87.50 | 86.0 | 83.6 | Missed |
| Single-Piece Letters/Postcards Three-to-Five-Day | 81.75 | 84.7 | 73.3 | Met |
| Presort Letters/Postcards Overnight | 94.25 | 92.5 | 93.3 | Missed |
| First-Class Flats Overnight | 80.00 | 75.2 | 73.6 | Missed |
| First-Class Flats Two-Day | 80.00 | 78.0 (T12: 78.2) | 73.4 | Missed |
| First-Class Flats Three-to-Five-Day | 80.00 | 77.2 | 67.9 | Missed |
| Outbound Single-Piece First-Class Mail International | 80.00 | 56.5 | 67.7 | Missed |
| Inbound Letter Post | 80.00 | 77.5 | 69.9 | Missed |
| Marketing Mail Letters | 95.20 | 94.9 | 94.7 | Missed |
| Marketing Mail Parcels | 98.90 | 97.8 | 97.9 | Missed |
| Marketing Mail Carrier Route | 94.00 | 92.0 | 91.7 | Missed |
| Marketing Mail High Density and Saturation Letters | 96.00 | 96.0 | 95.4 | Met |
| Marketing Mail High Density and Saturation Flats/Parcels | 92.00 | 88.3 | 90.6 | Missed |
| Marketing Mail Flats | 86.00 | 78.9 | 80.1 | Missed |
| Periodicals Within County | 84.00 | 80.7 | 79.1 | Missed |
| Periodicals Outside County | 84.00 | 80.4 | 78.6 | Missed |
| Bound Printed Matter Flats | 80.00 | 75.3 | 74.6 | Missed |
| Bound Printed Matter Parcels | 99.20 | 99.4 | 98.6 | Met |
| Media Mail/Library Mail | 97.00 | 96.6 | 95.1 | Missed |
| Post Office Box Service | 87.00 | 85.4 | 86.0 | Missed |
