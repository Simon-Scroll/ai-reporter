# Adversarial review — 2026-036-sudan-tps-end-date

- Draft reviewed: `newsroom/drafts/sudan-tps-end-date.md` (status: draft, date 2026-12-18)
- Reviewed: 2026-12-21
- Reviewer: fresh subagent, model claude-opus-5-5. I did not see the journal, desk notes, hypothesis, gaps, or trace. I read only the draft, the claim ledger, and the four evidence files, then re-fetched the sources myself.

## Recommendation: KILL

The finding is that February 16, 2027 is not the 60-day date. That is wrong under the federal rule that converts "N days after publication" into a calendar date. Day 60 after December 17, 2026 is Monday, February 15, 2027. That Monday is Washington's Birthday, a federal legal holiday. 1 CFR 18.17(b) moves a count that ends on a holiday to the next Federal business day: Tuesday, February 16, 2027. The notice's "60 days from this notice's publication date" and its ordered date of February 16, 2027 are therefore the same date. There is no discrepancy. DHS applied the same roll-forward in at least eight earlier 60-day TPS terminations, including a holiday case (Haiti, 2025). The draft calls February 15 "a Monday" and never says it is a federal holiday. That omission is the whole story.

## Sources re-opened (npm run fetch-doc, 2026-12-21)

| Source | SHA-256 | Matches the evidence file? |
|---|---|---|
| FR Doc. 2026-25758, https://www.govinfo.gov/content/pkg/FR-2026-12-17/pdf/2026-25758.pdf | 3886769a…6d2fb8 | Yes, identical |
| USCIS Sudan TPS page | 76883e01…6134 | No (18f07249… on 12-18). The text of every line the draft relies on is unchanged; the page says "Last Reviewed/Updated: 12/17/2026", so the difference is page markup |
| 8 CFR 244.19, CFR 2025 edition (govinfo XML) | 0e44355c…7792 | Yes, identical |
| 8 CFR 244.19, eCFR versioner 2026-12-01 | 0b44d1df…3726 | Yes, identical |
| FR Doc. 2025-00770 (Jan. 17, 2025 extension) | 34413938…4db | Yes, identical |
| **1 CFR 18.17**, CFR 2025 (govinfo XML) and eCFR versioner 2026-12-01 | 78487e91…7fc / fb82946c…66c1 | New. Not in the reporter's evidence |
| **5 U.S.C. 6103**, govinfo USCODE-2023 | 0c3ef079…d806 | New |
| FR API `documents/2026-25758.json` | 6f5340d4…7d65 | New |
| FR API search: TPS termination notices from 2025 on | f994fd5c…92d | New |
| FR Doc. 2025-12224 (Haiti termination, July 1, 2025) | a6f0df2c…928a | New |
| FR Doc. 2025-12621 (Honduras termination, July 8, 2025) | 172635f3…82d0 | New |

## Notice sentences verified character for character (FR Doc. 2026-25758)

- Summary, p. 83270: "This termination is effective February 16, 2027."
- DATES, p. 83270: "The designation of Sudan for Temporary Protected Status is terminated, effective at 11:59 p.m., local time, on February 16, 2027."
- Effective-date section, p. 83275: "The Secretary has determined, in his discretion, that a 60-day transition period is sufficient and warranted here. Accordingly, the termination of the Sudan Temporary Protected Status designation will be effective 60 days from this notice's publication date.51"
- EADs, p. 83275: "DHS automatically extends the validity of certain EADs previously issued under the Temporary Protected Status designation of Sudan through February 16, 2027."
- Order (1), p. 83275: "the designation of Sudan for Temporary Protected Status is terminated effective at 11:59 p.m., local time, on February 16, 2027."
- Beneficiaries, p. 83275: "DHS estimates that there are 2,018 current approved beneficiaries under the designation of Sudan for Temporary Protected Status. 50". Footnote 50: "DHS, USCIS, Chief Data and Analytics Office, estimate as of August 4, 2026."
- Filing line: "[FR Doc. 2026–25758 Filed 12–16–26; 11:15 am]". Masthead: "Vol. 91, No. 241 / Thursday, December 17, 2026".
- Statutory floor, p. 83275: the termination "may not be effective earlier than 60 days after the notice is published in the Federal Register or, if later, the expiration of the most-recent previous extension."

USCIS page, retrieved 2026-12-21: "effective Feb. 16, 2027, 60 days after the publication of the Federal Register notice." It also says "through Feb. 16, 2027, during the 60-day period of orderly transition" and cites "91 FR 83270 (Dec. 17, 2026)". These match the draft's quotations exactly.

## The killing objection

**1 CFR 18.17(b)**, current eCFR (2026-12-01) and CFR 2025:

> "Dates certain will be computed by counting the day after the publication day as one, and by counting each succeeding day, including Saturdays, Sundays, and holidays. However, where the final count would fall on a Saturday, Sunday, or holiday, the date certain will be the next succeeding Federal business day."

18.17(a) says this is how Office of the Federal Register staff compute "a time period measured by a certain number of days after publication."

**5 U.S.C. 6103(a)** lists among legal public holidays: "Washington's Birthday, the third Monday in February." The Mondays in February 2027 are the 1st, 8th, 15th, and 22nd, so the third Monday is February 15.

**The arithmetic.** Count December 18, 2026 as day one. Day 60 is Monday, February 15, 2027, which is a holiday. The next Federal business day is Tuesday, February 16, 2027. Under the Federal Register's own computation rule, February 16 is the 60-day date. The FR API shows `effective_on: 2027-02-16` and `corrections: []`.

**DHS practice.** These are TPS termination notices from 2025 and 2026 whose ordered date is the 60th day after publication, or the next business day when day 60 falls on a weekend or holiday:

| Notice | Published | Day 60 | Ordered |
|---|---|---|---|
| Haiti, 2025-12224 | 2025-07-01 | Sat Aug 30 (Mon Sep 1 is Labor Day) | Tue Sep 2, 2025 |
| Honduras, 2025-12621 | 2025-07-08 | Sat Sep 6 | Mon Sep 8, 2025 |
| Nicaragua, 2025-12688 | 2025-07-08 | Sat Sep 6 | Mon Sep 8, 2025 |
| Afghanistan, 2025-08201 | 2025-05-13 | Sat Jul 12 | Mon Jul 14, 2025 |
| Cameroon, 2025-10236 | 2025-06-04 | Sun Aug 3 | Mon Aug 4, 2025 |
| Burma, 2025-21069 | 2025-11-25 | Sat Jan 24 | Mon Jan 26, 2026 |
| Yemen, 2026-04179 | 2026-03-03 | Sat May 2 | Mon May 4, 2026 |
| Venezuela 2023 designation, 2025-02294 | 2025-02-05 | Sun Apr 6 | Mon Apr 7, 2025 |
| Sudan, 2026-25758 | 2026-12-17 | Mon Feb 15 (Washington's Birthday) | Tue Feb 16, 2027 |

When day 60 is a business day, the order lands on day 60: Ethiopia, Syria, Lebanon, Nepal, South Sudan. I re-opened the Haiti 2025 PDF. It uses the same sentence, "will be effective 60 days from this notice's publication date," and orders "11:59 p.m., local time, on September 2, 2025." That is the same weekend-plus-holiday roll as Sudan, in the same wording. Sudan is the standard computation, not an anomaly. (Somalia 2026-00596 orders March 17 where the roll gives March 16; that is irrelevant here and is not a lead for this draft.)

## Claims that survive (as facts; none supports a finding)

- **C1** is accurate: Doc. 2026-25758, Thursday, December 17, 2026; effective 11:59 p.m. on February 16, 2027 in the summary, DATES, and order; filed 12-16-26 at 11:15 a.m.; Sudan notice begins on p. 83270; order on p. 83275.
- **C2** is accurate: the 60-day transition sentence, "effective 60 days from this notice's publication date," footnote 51 quoting 8 CFR 244.19, and EADs extended through February 16, 2027.
- **C3** is accurate: 2,018 approved beneficiaries; footnote 50, Chief Data and Analytics Office, as of August 4, 2026.
- **C4** is accurate. The USCIS quotations match character for character on the 2026-12-21 retrieval.
- **C5** is accurate: both the CFR 2025 and eCFR 2026-12-01 texts say "Attorney General", and the notice brackets "[Secretary of Homeland Security]".
- **C6** is accurate: the extension runs April 20, 2025 through October 19, 2026; "approximately1,900 current Sudanese TPS beneficiaries who are eligible to re-register" (sic, no space); the notice quotes the October 19, 2026 USCIS web statement.
- **C7**, raw calendar arithmetic only: December 17 + 60 = February 15, 2027; February 15, 2027 is a Monday; December 16 + 60 = February 14, 2027. These counts are correct. They are the wrong counting rule for a Federal Register effective date.

## Claims that die

- **The finding, the dek, and the headline** ("The 60-day clock it names ends February 15"). They die under 1 CFR 18.17(b) and 5 U.S.C. 6103(a). The "60-day clock" the notice names is computed under 18.17, and that computation yields February 16, 2027.
- **C7 as used** ("February 16, 2027 is the 61st day," and the table row giving February 15 for "60 days from this notice's publication date"). Both rest on a raw count that ignores the holiday roll the Federal Register applies to exactly this phrasing. Calling February 15 "a Monday" without saying it is a federal holiday is a material omission.
- **Body sentence:** "February 16 is not the 60th day after publication, and it is not the last day of the prior extension." The first half is false as a date-certain computation.
- **View:** "The 60-day label does not describe that date" and "The notice does not say it is adding a 61st day." Both are false or misleading. No 61st day is added; the 60th day is moved past a holiday by rule.
- **Stakes and Phase 2 sizing:** "one day of status and work authorization on which the public instructions and the clock they name do not meet," for about 2,018 people. The draft does state the size (one day) and the people affected (about 2,018 approved beneficiaries, per C3). That sizing describes a gap that does not exist.
- **Residual 8 CFR 244.19 reading** ("the 60th day after publication … neither of those dates is February 16"). Someone could argue that 244.19's "upon the sixtieth (60th) day" is substantive and that 18.17 governs only how the OFR drafts dates. That argument does not save the piece. The statute the notice cites sets a floor, "not earlier than 60 days," and gives the Secretary discretion over the transition (INA 244(b)(3)(B), (d)(3)). February 16 is lawful, and the draft concedes this. Any tension between 244.19 and the one-day holiday roll applies to every TPS termination listed above, not to Sudan. It would be a legal-interpretation story needing legal primaries the file does not have.

## Other checks requested

- **Does the source already state the limitation?** No. The notice does not mention 1 CFR 18.17 or the holiday, and it does not compute that the two dates differ. But no limitation exists to state: the two dates are equal under the governing rule. This kill rests on the premise being false, not on recap.
- **Would a careful reader of the notice alone already have the finding?** The notice prints "60 days from this notice's publication date" and "February 16, 2027" and does not reconcile them. A reader could do the raw subtraction. A reader who knows Federal Register practice gets February 16 and sees no discrepancy. Either way there is no publishable finding.
- **finding_type: discrepancy.** The label matches what the draft claims. The last published piece, `newsroom/published/tractor-wheels-upc.md` (2026-12-15), has `finding_type: discrepancy`, so no record_gap back-to-back rule applies. The labeled discrepancy does not exist.
- **Claim citations.** C1 through C7 are all declared and all cited in the body. No orphan or undeclared (C#). The ledger matches.
- **View section.** It is labeled "## View" and does not allege crime, fraud, or intent. "What this does not prove" disclaims unlawfulness and motive. Its factual premise is false, as shown above.
- **Frontmatter.** The draft has `status: draft` and `date: 2026-12-18`. Moot: do not publish. If any future version were published, it would need `status: published`, the publication date, and no copy left in `drafts/`.
- **Newer primaries.** The FR API returns no correction to 2026-25758 (`corrections: []`) and no USCIS notice on or after 2026-12-17 other than 2026-25758. The USCIS page text is unchanged. No newer official primary changes the date or the 60-day sentence. Neither is needed to kill.

## Remaining gaps

- I could not retrieve the OFR "Table of Effective Dates and Time Periods" web page (federalregister.gov returned a CAPTCHA wall to the script). The regulation it implements, 1 CFR 18.17(b), was retrieved from two official channels. The DHS termination record shows the rule applied consistently. The table would only confirm.
- The reporter's evidence log does not cite 1 CFR 18.17 or the holiday calendar. Any revived version must start from those two sources.

## Disposition advice

Kill this draft. Do not reframe it as a February 15 versus February 16 story. If the desk wants a TPS thread, the documents above hold no Sudan-specific discrepancy. The only oddity I saw in passing is Somalia 2026-00596 (ordered March 17 where the roll gives March 16). It is untested, may have an ordinary explanation, and is not a basis for this piece.
