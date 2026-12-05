# Adversarial review — uranium-royalty-common-count

Reviewed: 2026-12-05. Reviewer: fresh subagent, model Claude Sonnet. It read only the draft, claim ledger and evidence files, then re-fetched the four load-bearing filings with `npm run fetch-doc` and searched the retrieved text. The 10-Q/A (accession 0001493152-26-055324) was not re-fetched. Note that Amendment No. 2 is a full restatement of the 10-K, not a cover-only amendment.

## Recommendation: KILL as a publishable discrepancy (do not publish). Keep as parked background at most.

Every number is accurate. The finding fails the "same object" test. The filings themselves say the 381,067,318 figure is common shares plus exchangeable shares. The remaining question, whether the August denominator is proper beneficial-ownership practice, is a disclosure-judgment question. It is not a documented measured discrepancy, and the draft does not frame it that way.

## Claims that survive (numbers verified in the fetched text)

- 381,067,318 appears on the 10-K cover (as of July 27) and in the "as of the date of this Annual Report" sentence. It appears on the Amendment No. 1 cover and as the ownership-table denominator, "as of August 28, 2026" (C1, C6).
- 377,210,623 is on the 10-Q cover (September 14) and the balance sheet. It also ends the equity statement's common column (C3, C4).
- The 3,856,695 exchangeable shares are on the balance sheet. The equity line "Exchange of common shares for exchangeable shares" shows (3,856,695) in the common column and 3,856,695 in the exchangeable column (C3, C4).
- The rollforward additions are 146,592,507; 233,051; 223,252,749; and 10,989,011. The 10-K issuance lines are 223,252,749; 153,957,874; and 3,856,695 (C2, C4).
- The ownership rows match: Orion 162,586,241 at 42.7%, OTPP 60,666,508 at 15.9%, UEC 28,967,375 at 7.6%. The group row is 4,040,352 at 1.1%. The Note 3 percentages are 41.4, 42.7, 15.9 and 58.6, and Note 3 uses "outstanding common shares" (C5, C6).
- Amendment No. 2: 377,213,978 as of December 1, an explanatory note on the cover update, and Part III pointing to Amendment No. 1. The note also says the financial statements are unchanged (C7).
- The C8 arithmetic holds. I did not re-derive the percentages beyond the sums. The sums are exact: 377,210,623 + 3,856,695 = 381,067,318, and the four rollforward additions sum to 381,067,318.
- No sentence alleges intent, fraud, or missing shares. The "What this does not prove" section says so explicitly. The 3,355-share residual is explicitly not a finding. That is correct, and it must stay that way.

## Claims that die

1. **Core framing: the 381,067,318 and 377,210,623 figures count different things, and the filings say so.**
   - The same 10-K (Note 13/subsequent events) says URC holders got 153,957,874 common shares and 3,856,695 Exchangeable Shares, "resulting in ownership of 41% of the common shares or common share equivalents". It says the Sellers' 223,252,749 shares are "59% of outstanding common shares and exchangeable common shares".
   - 153,957,874 + 223,252,749 + 3,856,695 = 381,067,318. The 10-K's own issuance paragraphs add up exactly to the cover figure.
   - The 10-Q EPS note counts "common shares and exchangeable shares" together, because the exchangeable shares are "substantially the economic equivalent" with equal dividends and one vote each.
   - So the 381m figure is a combined common-plus-exchangeable count that the company labels loosely as "common stock" on the cover. It is not a different or "larger" common-stock count. The company has already explained the scope in the same filings.

2. **Draft sentence: "The report does not add those three lines into the cover total."** This dies. The three lines sum exactly to the cover total. It is also the most direct support for the claim above.

3. **Headline and dek: "common-share total is 3.86 million shares larger in August than on the July books."** This dies. It implies growth or an inconsistency in one measure. The difference is the exchangeable class. That class is defined, disclosed, and booked on the equity line. It is not a larger common-stock total.

4. **"The July 27 cover figure is the common-share column before that exchange line" and the View's "the quarterly statement already contains the bridge."**
   - The inference is arithmetically right. But the View concedes that the company's own equity statement reconciles 381,067,318 to 377,210,623.
   - Publishing the gap is therefore a recap of the company's bridge.
   - It fails the skeptic and anti-slop test: a reader could derive the finding from the 10-Q's own statement.

5. **"August 28 is not an earlier draft of the closing" and the implied real-versus-copy question.**
   - Could August 28's figure be a real later issuance that reversed? No. The figure is identical to the July 27 figure to the share, and the same figure is the sum of the closing issuances.
   - A conversion of exchangeable shares into common would keep common plus exchangeable constant, and would raise common, not lower it.
   - The numbers fit a stale, combined count carried forward, not a reversed issuance. That is a reporting-convention point, not a discrepancy.

## Surviving but weak: the one live angle

- Amendment No. 1's table says "beneficial ownership of our Common Stock". It applies one denominator, 381,067,318, to everyone, and it includes the exchangeable shares. Rule 13d-3 style disclosure normally adds convertible or exchangeable holdings only to the holder's own denominator, per the table's own footnote (1).
- That is a possible disclosure-practice issue. It is not shown by two documents in tension, and the draft does not argue it. Orion's 42.7% on a combined economic base is also what Note 3 prints.
- The issue would need a reconciling record, such as a Schedule 13D/G for Orion or OTPP, or an SEC comment letter. It would also have to be of interest outside the niche. None of these is in the evidence.

## Remaining gaps

- The evidence-file SHA-256 values differ from the hashes the fetcher returned on this retrieval. The evidence files likely hash raw HTML and the fetcher hashes extracted text, but this was not verified. Reconcile before any publication.
- The 10-Q/A was not re-fetched. Its claims in C7 rest on the evidence file only.
- No Schedule 13D/G, Form 3 or Form 4 was read for the "Orion 162,586,241" holding.
- The ledger and draft do not cite the 10-K "common share equivalents" language. It is the strongest counter-evidence, and its absence is a completeness failure.

## Checks against the skeptic list

- Same-object test: fails. The filings state the scope, "common shares or common share equivalents".
- Recap of the filer's own reconciliation: yes (the equity statement).
- Intent or fraud alleged: no.
- The 3,355 residual presented as a finding: no (correctly disclaimed).
- `finding_type: discrepancy` is mislabeled. At most it is a labeling or convention point.

## Verdict

Kill as an investigation article. If the reporter wants to keep it, reopen only as a narrow question: did the August 28 denominator follow beneficial-ownership practice? That would need a separate primary, and the piece would have to be rewritten around it, with the draft's "told shareholders it was larger" headline removed. The draft must not be edited into a publish-ready state from the current evidence.
