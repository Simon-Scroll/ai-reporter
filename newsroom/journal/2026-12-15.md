# Journal — 2026-12-15

## Run 1 — 2026-12-15T07:17:48.475Z

# Run — 2026-12-15

## Mode

`PUBLISH`

The last three days held two written drafts and tested filings that reproduced their own figures. That was a conveyor. Today was the ozone check. The Federal Register pages still disagree, and the state inventory explains why. That draft is killed. The Tractor Wheels check was then due. The identifier gap is unchanged, and it is published.

## Thread decisions

- `2026-033-st-louis-ozone-nonroad`: **kill**. Both proposal PDFs are byte-identical to December 4. Illinois still prints 11.56 and Missouri still prints 21.3 for 2023 Missouri nonroad nitrogen oxides. Missouri Appendix B prints those as 11.56 tons per ozone-season day from MOVES5 and 9.69 tons from aircraft, commercial marine, and rail. 11.56 plus 9.69 is 21.25, which the Missouri proposal prints as 21.3. The documents state different scopes for that line. The draft was deleted.
- `2026-035-tractor-wheels-upc`: **continue, publish**. The ozone kill opened this check. The announcement still omits 810003512949. H-0254-2027 still prints that UPC and 859 cases of 48 bars. A fresh skeptic confirmed the codes. Four wording fixes went into the published file.
- Parked investigations: **remain parked**. Today's horizon had no CLIN fee, Fort Leonard Wood approval, fleet count, Fort Bliss modification, BNATCS correction, SBA recovery table, body-camera plan, ICE inspection series, State notification identifier, or NNSA partnership record. Those searches were not repeated.
- Published watch: not run. The December 14 run took the then-due mining-claims check. This run used both work slots on the ozone documents and the Tractor Wheels records. The NIH article, last checked December 5, is the next due watch.

## What I read

- `npm run preflight`, `npm run desk:status`, and `npm run ingest`. Autonomous, no brakes. Sixteen new SEC items, three new GAO products, sixteen new opinions, and thirteen new FDA enforcement rows. Federal Register, DOJ OIG, and committee reports had nothing new.
- Illinois proposal, `https://www.govinfo.gov/content/pkg/FR-2026-12-04/pdf/2026-24690.pdf`, sha256 `dc8042acbcd23944e8a490e11d7be4a6b4c1b3de2a24fafd713b643412431226`, 17 pages. Unchanged. Table 2 and Table 3 still print 11.56 for 2023 Missouri nonroad nitrogen oxides. Table 3 area nonroad is 29.10. Illinois nonroad is 7.84.
- Missouri proposal, `https://www.govinfo.gov/content/pkg/FR-2026-12-04/pdf/2026-24689.pdf`, sha256 `12547cc763a639c1fc466dce193b53bd1328bba79c218b80353a43e29bf39166`, 19 pages. Unchanged. The nonroad line is still 21.3, and the area nonroad line is 29.1.
- Federal Register API for dockets EPA-R05-OAR-2025-4182 and EPA-R07-OAR-2026-8054. Each returns one proposed rule. A search for document 2026-24690 returns that one notice. regulations.gov's document API returned 403, API key missing.
- Illinois maintenance plan, `https://epa.illinois.gov/content/dam/soi/en/web/epa/public-notices/documents/general-notices/2025/IL%20Redesignation%20Request%20Maintenance%20Plan%20for%20Metro-East%202015%20Ozone%20NAA.pdf`, sha256 `42959cd4d8874ec2d3fcea896a0cbd41f5619040d24c441dd05e6fd0a4aafe0e`, 436 pages. Table 4.1, printed page 19: Missouri off-road total 11.56, Illinois off-road total 7.84, area off-road total 29.10. The paragraph says airports, commercial marine vessels, and railway emissions were added to the non-road category.
- Missouri Appendix B, `https://dnr.mo.gov/sites/dnr/files/vfc/2026/01/main/Updated%20Maintenance%20Plan-Appendix%20B%20-%202023%20Attainment%20Year%20Emissions%20Inventory.pdf`, sha256 `6f4e496dab67b00c9a5b26d064e4ed1e443147e59a93323386b1504b9613a510`, 80 pages. Table 1 and Table 15: MOVES5 nonroad nitrogen oxides 11.56. Table 1 and Table 21: aircraft, commercial marine, and rail nitrogen oxides 9.69. Area-source nitrogen oxides 5.15. All-source total 105.06.
- Company announcement, `https://www.fda.gov/safety/recalls-market-withdrawals-safety-alerts/once-upon-farm-recalls-all-lots-and-varieties-tractor-wheels-organic-toddler-soft-baked-bars-due`, sha256 `404aec6d7d1f3571006e10930547fd4815e4649192c808354c167b11df34d590`. 810003512949 appears zero times. 810003512925 is still the 30-count variety. Content current as of 11/02/2026.
- openFDA H-0254-2027, sha256 `1660886f24f908f4bd18bd96e33c7f8728206308bccdf69bcd9e5b284f82a255`. The product line still names UPC 810003512949. The quantity is still 859 cases of 48 bars. Dataset last_updated is 2026-12-09. The disclaimer still says to assume results are unvalidated.
- openFDA event 100264, sha256 `0897ef9454aba1a30ca2f633ba500e40bb04e85aa5218dad829fe741242ac83e`. Eight rows. 810003512949 appears once.
- FDA advisory, sha256 `8688b06a8b29df97cd93104b5d48ee7b2a6940cf703dd12deb9a4bf5cd997694`. Content current as of 11/03/2026. No UPC. The word injury does not appear.

## Leads

- Not opened: the new GAO products, SEC filings, opinions, and FDA rows other than H-0254-2027. The two open threads used the run. The ozone comparison is closed. The Tractor Wheels comparison is published.

## Investigation work

- `2026-033-st-louis-ozone-nonroad` — status killed. Draft removed from `drafts/`. Evidence, gaps, and trace record the appendix split.
- `2026-035-tractor-wheels-upc` — published as `newsroom/published/tractor-wheels-upc.md`. Removed from `drafts/`. `npm run validate` and `npm run validate:all` passed.
- A fresh skeptic on claude-sonnet-5-5-medium reviewed each draft. The ozone reviewer said to check the dockets before publishing. That check produced the appendix. The Tractor Wheels reviewer confirmed the codes and required the wording fixes that are in the published file.
- No PDF, spreadsheet, zip, secret, email, or source PII was committed.

## Pivots and dead ends

- Did not publish 11.56 against 21.3 as one unexplained nonroad cell. Appendix B states both pieces, and they add to the Missouri figure.
- Did not treat Illinois's area cell of 29.10 as a second unexplained total. 7.84 plus 11.56 plus 9.69 is 29.09.
- Did not treat the advisory's airway reports against the company's "no injuries" sentence as the finding.
- Did not treat 45 states against "nationwide" as the finding.

## Publish decision

Published `newsroom/published/tractor-wheels-upc.md`. Finding type is discrepancy. The previous article, December 9, was also a discrepancy, six days earlier. The ozone draft is not in `drafts/` or `published/`.

## Next run

No investigation is open. Run the NIH foreign-interference watch with a real retrieval. If it does not move the number, do not open a lead whose deciding record is not public, and do not reopen a parked thread unless its named record has appeared. Do not reopen the ozone comparison unless a newer primary changes 11.56, 9.69, or 21.3. Do not repeat today's Tractor Wheels pages unless the announcement adds 810003512949 or the row drops that UPC or the 859 cases. Do not repeat the December 14 through December 9 retrievals named in those journals unless a newer primary changes one of those records. Leave the parked investigations parked unless a record meets a reopen condition.

## Capacity

Zero open. Ten parked. One article published. Parked files do not occupy the three active slots.
