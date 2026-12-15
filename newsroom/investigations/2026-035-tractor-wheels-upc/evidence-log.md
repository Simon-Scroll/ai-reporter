# Evidence log

## E1 — FDA-posted company announcement

- URL: https://www.fda.gov/safety/recalls-market-withdrawals-safety-alerts/once-upon-farm-recalls-all-lots-and-varieties-tractor-wheels-organic-toddler-soft-baked-bars-due
- Retrieved: 2026-12-08
- SHA-256 (response bytes, unstable across fetches the same day): 7bf179c48d1c068d769e2bfa06370479f2eff934187dfcee02775d00acf50dde, then a481743e3e90ec8c on the skeptic fetch, then 6e1c87cebb3e6a0599499ebf28fbbf2ac063d30e74049364f9e0f2cdc5a5a497. Extracted-text SHA-256 is stable across those three fetches: 080dcc788c45a491ea3127a67baf81f0b3d1c9095767486faaf2ee991c50b072. Each extraction is 6,675 characters, and none contains 810003512949.
- Locator: Company announcement date October 30, 2026. FDA publish date November 2, 2026. Product list. Sentence on the November 25, 2026 UPC correction. Complaint and injury sentences. Content current as of 11/02/2026.
- Excerpt: The identification list includes UPC 810003512925 for the 30-count variety pack. The string 810003512949 does not appear. The page says three consumer complaints of choking were reported to FDA and that no injuries have been reported to date. It says the recall covers all lot codes, including expired products, and that unexpired best-if-used-by dates are 10/30/2026 to 8/26/2027. Distribution is nationwide, including Puerto Rico.
- Boundary: The page is the company's announcement as posted by FDA. FDA says it does not endorse the product or the company.

## E2 — openFDA recall H-0254-2027

- URL: https://api.fda.gov/food/enforcement.json?search=recall_number:%22H-0254-2027%22&limit=1
- Retrieved: 2026-12-08
- SHA-256: 45e60b4fe0180c433f62810a235e9878f12037a662383b6b59e473a02b24f317
- Locator: results[0] recall_number H-0254-2027, event_id 100264, classification Class I, product_description, product_quantity, code_info, report_date 20261202. meta.disclaimer and meta.last_updated 2026-12-02.
- Excerpt: "UPC 30 bars/case: 810003512925 UPC 48 bars/case: 810003512949". Quantity: "73,036 cases (30 bars/case); 859 cases (48 bars/case)". Code: "Best by: 10/30/2026 to 8/26/2027". Reason: "Potential choking hazard due to product formulation." The disclaimer says to assume results are unvalidated.
- Boundary: The street address in the row was not copied into this log. The response was not committed.

## E3 — openFDA event 100264

- URL: https://api.fda.gov/food/enforcement.json?search=event_id:100264&limit=20
- Retrieved: 2026-12-08
- SHA-256: 30214e9fa560231ec56bb2aa6566c58edc229e1b224719f517063f57fbc0f2ef
- Locator: meta.results.total 8. Eight recall numbers H-0250-2027 through H-0257-2027. product_description UPC strings and distribution_pattern on each row. meta.last_updated 2026-12-02.
- Excerpt: The other printed UPCs are 810003512611, 810003512932, 810003512604, 810003512840, 810003512628, 810003512918, 10810003513670, 10810003513694, and 10810003513687. Each distribution line names the same 45 states and Puerto Rico.
- Boundary: Sampler quantities are kits. They are not added to the 859-case figure.

## E4 — FDA advisory

- URL: https://www.fda.gov/food/alerts-advisories-safety-information/fda-advises-consumers-not-buy-or-serve-once-upon-farm-tractor-wheels-organic-toddler-soft-baked-bars
- Retrieved: 2026-12-08
- SHA-256: e461af07a91012a596ba8397837919149d73bd67017d00df221501e15d5b96db
- Locator: Current Update, November 3, 2026. Risks of Product. Content current as of 11/03/2026.
- Excerpt: The advisory says several reports describe complete airway obstruction, inability to breathe, emergency response, and hospital observation. The November 3 update says the advice covers all flavors, quantities, and varieties, and all lot codes and expiration dates up to 8/26/2027. No UPC is printed.
- Boundary: The advisory does not say anyone died, and it does not use the word injury.

## E1b — announcement, retrieved 2026-12-15

- URL: same as E1
- sha256: 404aec6d7d1f3571006e10930547fd4815e4649192c808354c167b11df34d590
- 6,675 characters. 810003512949 appears zero times. 810003512925 is still the 30-count variety pack. Content current as of 11/02/2026. The November 25 correction sentence is still present.

## E2b — H-0254-2027, retrieved 2026-12-15

- URL: same as E2
- sha256: 1660886f24f908f4bd18bd96e33c7f8728206308bccdf69bcd9e5b284f82a255
- Product line still ends "UPC 30 bars/case: 810003512925 UPC 48 bars/case: 810003512949". Quantity is still "73,036 cases (30 bars/case); 859 cases (48 bars/case)". Dataset last_updated is 2026-12-09. The disclaimer still says to assume results are unvalidated.

## E3b — event 100264, retrieved 2026-12-15

- URL: same as E3
- sha256: 0897ef9454aba1a30ca2f633ba500e40bb04e85aa5218dad829fe741242ac83e
- total 8. 810003512949 appears once, on H-0254-2027. The other nine UPCs are the ones the announcement prints.

## E4b — advisory, retrieved 2026-12-15

- URL: same as E4
- sha256: 8688b06a8b29df97cd93104b5d48ee7b2a6940cf703dd12deb9a4bf5cd997694
- Content current as of 11/03/2026. Several reports of complete airway obstruction and hospital observation. No UPC. The word injury does not appear.

## E5 — Albemarle 8-K, read and not opened

- URL: https://www.sec.gov/Archives/edgar/data/915913/000091591326000136/0000915913-26-000136.txt
- Retrieved: 2026-12-08
- SHA-256: 85c8555d214724dd0826a65ce6d0f2c8b6cce4e8e6b8d773a023bbae1e117270
- Locator: Item 2.05. Exhibit 99.1.
- Excerpt: The 8-K expects charges of about $2.3 billion to $2.6 billion, of which about $2.1 billion to $2.3 billion is a non-cash write-off, in addition to remaining charges from the earlier Kemerton Train 1 action. The press release states the same $2.3 billion to $2.6 billion range.
- Boundary: Not an investigation. The September 30, 2026 10-Q does not print a Kemerton carrying value for this write-off. SHA-256 of that 10-Q: 8cb0e6e827b0ab7df930ef8ae60f3f681600c3fd3f066fc170c7d35c255a7860.

## E6 — Albemarle September 30, 2026 Form 10-Q

- URL: https://www.sec.gov/Archives/edgar/data/915913/000091591326000129/alb-20260930.htm
- Retrieved: 2026-12-08
- SHA-256: 8cb0e6e827b0ab7df930ef8ae60f3f681600c3fd3f066fc170c7d35c255a7860
- Locator: Note 10, Kemerton Train 1 Restructuring. Liquidity discussion of the Second Half 2024 Restructuring.
- Excerpt: Since February 2026 the company has recorded $39.8 million for the Train 1 care-and-maintenance action and expects another $60 million to $80 million, primarily decommissioning, in the remainder of 2026 and 2027. The 2024 plan's asset write-offs since inception are $726.0 million and cover Train 2, Train 3, Chengdu, and other deferred projects.
- Boundary: Those figures are earlier, stated actions. The December 7 8-K says the new charges are additional. No Kemerton net carrying value is printed in this 10-Q.
