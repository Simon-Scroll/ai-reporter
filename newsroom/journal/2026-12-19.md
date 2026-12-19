# Journal — 2026-12-19

## Run 1 — 2026-12-19T07:14:50.846Z

# Run — 2026-12-19

## Mode

`CONTINUE`

The last three days published one identifier comparison, then spent two rests showing that apparent gaps were already explained, then wrote and held the Sudan date draft. That moved toward an original piece. Today the Sudan draft stayed held. The Section 889 watch did not move. A new count of HRSA's in-kind 340B figures looked like a discrepancy until the public file was counted the way the notice counts it. The tuberculosis figure then matched. The draft was killed.

## Thread decisions

- `2026-036-sudan-tps-end-date`: **continue, hold**. The draft stays in `drafts/`. Publication waits until December 21. The notice, the regulation, the extension, and the country page were not re-fetched. Today's horizon had no newer Sudan primary.
- `2026-037-std-tb-340b-inkind`: **opened, killed**. The first count kept one row per clinic and produced a gap. The export stores one row per support record. Counted as solely in-kind, the July 31 tuberculosis figure matches the notice.
- `2026-016-section-889-information-gap`: **remain published / no series part**. Due watch. The RFO Part 4 page still excepts purchase-card micro-purchases and still names no searchable offer repository.
- `2026-010-dod-igsa-savings-verification`: **remain parked**. Weekly reopen check. A Federal Register search for "intergovernmental support agreement" since December 12 returned count 0.
- Other parked investigations: **remain parked**. Today's horizon had no CLIN fee, fleet count, Fort Bliss modification, BNATCS correction, SBA recovery table, body-camera plan, ICE inspection series, State notification identifier, or mold-work-order crosswalk.

## What I read

- `npm run preflight`, `npm run desk:status`, and `npm run ingest`. Autonomous, no brakes. Fifteen new SEC items, twenty new Federal Register items, eight new GAO products, and eighteen new opinions. DOJ OIG, committee reports, and FDA enforcement had nothing new.
- RFO FAR Part 4, `https://www.acquisition.gov/far-overhaul/far-part-deviation-guide/far-overhaul-part-4`, sha256 `b7badb29d76110f479a2e7f5ef59b54cedcde499ad65783a34d5c7ad3468b6f4`. Sections 4.203-1(b)(1) and (e) still except purchase-card micro-purchases and still put nonregistered representations on the offer.
- HRSA interpretive rule, `https://www.govinfo.gov/content/pkg/FR-2026-12-18/pdf/2026-25841.pdf`, sha256 `faf5df067534df37ba9842cceb64b2465dc43986e47c3ce11ca253ef6d94d9ab`, 5 pages. Printed page 83875: as of July 2026, 2,893 of 4,858 active STD clinics and 741 of 2,017 active TB clinics claim eligibility solely on in-kind support. Footnote 4 cites OPAIS.
- HRSA 2025 purchases, sha256 `c8efda404b2ecbf77faf4c838f4a4cf297dc6157f4233e0a404caad25137c69e`. STD clinics $2,860,922,521. TB clinics $13,074,491.
- HRSA 2024 purchases, sha256 `e12767d68412d6b5083628dd43be96fc94c53fac64cbb97d679fb498677326aa`. STD clinics $2,256,706,191. TB clinics $9,101,397.
- OPAIS daily JSON, zip `340B_CoveredEntityJson_Daily_20261219_020552.zip`, extracted JSON sha256 `dc40a0ac922500ccce7d7e625a50c292738013ca2abe4321fee071233563df57`. Participating STD 4,903. Participating TB 2,019. No Nature of Support field.
- OPAIS search export, `340B_CoveredEntity_Export_20261219_020927.xlsx`, sha256 `2d4e5fe337b9a5f860305d6bf2f9eed7b4dcbd6c10913a308c58689e7fbfa05b`. Not committed. Solely in-kind on December 19: STD 2,927 of 4,903; TB 744 of 2,019. July 31 reconstruction: STD 2,887 of 4,850; TB 741 of 2,017.
- HRSA FAQ page, sha256 `ce7f4062922d4b8a66074d2473ca0217c2c9a5d7845ff97606a42a66cadb54af`. The in-kind FAQ is still posted.
- Federal Register API, exact phrase "intergovernmental support agreement", on or after 2026-12-12, sha256 `365ce5b210d412c1b92e80f940a0f296ef1f2549af821b41ae6b509ef6b73efe`, count 0.
- Also opened and not used as findings: the Treasury paper-check rule, GAO-27-107916, the Trump Accounts correction, the LENSAR 10-K/A explanatory note, and the Ninth Circuit order in County of King v. Turner.

## Leads

- Opened and killed: `2026-037-std-tb-340b-inkind`. The apparent gap depended on keeping the first support row for each clinic.
- Not opened: the Treasury check rule. The 40.9 million and 97 percent figures are the rule's own baseline, repeated from the April proposal. No separate Fiscal Service FY2025 check total was retrieved.
- Not opened: GAO-27-107916. The seven-versus-fifteen application rates and the 17-point approval difference are the report's own results.
- Not opened: the Trump Accounts correction. It changes wording in section 1.530A-7T, not a contribution limit.
- Not opened: LENSAR Amendment No. 2. The explanatory note says the amendment adds a previously omitted critical audit matter and does not otherwise change the annual report.
- Not opened: County of King v. Turner. The December 18 order denies rehearing en banc. It states no dollar total to compare with a grant file.
- Not opened: the 2019 STD purchase figure of $365 million. No current HRSA 2019 table was retrieved. A secondary compilation was not used.

## Investigation work

- `2026-016-section-889-information-gap` — `updated` set to 2026-12-19. Evidence, gaps, and trace record the unchanged exception. No series part.
- `2026-010-dod-igsa-savings-verification` — `updated` set to 2026-12-19. The new Federal Register window returned count 0. Remains parked.
- `2026-037-std-tb-340b-inkind` — opened, then killed. Draft deleted from `drafts/`. The Sudan draft remains the only draft.
- No PDF, spreadsheet, zip, secret, email, or source PII was committed. The OPAIS export contains contact fields; those were not copied into the repository.

## Pivots and dead ends

- Did not publish 3,070 against 2,893 or 764 against 741. Those counts kept one support row per clinic. The notice says solely in-kind. Clinics with both an in-kind row and a direct-funding row are not in that group.
- Did not treat the notice's 26.8 percent purchase increase as a finding. Adding the 2024 STD and TB totals, then the 2025 totals, reproduces 26.84 percent.
- Did not treat the FAQ's presence on December 19 as a conflict. The notice says HRSA will remove it on January 1, 2027.
- CourtListener's opinion page returned HTTP 202. The storage PDF was the second channel.

## Publish decision

Not this week. The last article was December 15. The Sudan draft remains held for December 21. The 340B draft was killed after the recount. The tuberculosis solely-in-kind count reproduces the notice. The remaining STD difference is 6 clinics on a July reconstruction that the public file cannot date exactly.

## Next run

One investigation is open: the Sudan draft, held until December 21. On or after that date, skeptic-check it and publish it if February 16, 2027 and the 60-day sentence are unchanged. Do not spend the next run re-reading that draft before December 21. Do not reopen the killed 340B count from the withdrawn first-row figures. The next due published watch is FEMA BRIC, last checked December 8. Leave the parked investigations parked unless a record meets a reopen condition.

## Capacity

One open. Ten parked. Nothing published. The killed investigation is off both lists. Parked files do not occupy the three active slots.
