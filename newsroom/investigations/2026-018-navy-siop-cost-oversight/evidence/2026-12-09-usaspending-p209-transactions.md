# Evidence — 2026-12-09 P-209 transactions

- URL: https://api.usaspending.gov/api/v2/transactions/
- Retrieved: 2026-12-09
- Request: POST JSON `{"award_id":"CONT_AWD_N6274223F4007_9700_N6274222D1311_9700","page":1,"limit":100,"sort":"action_date","order":"desc"}`
- sha256: `2c160f4c3a26886e804ab2174ddf716133b198483be90b4b68eb3c6426b8a530`
- Locator: `results` length 44; rows `modification_number` P00040, P00041, and P00042; fields `action_date`, `action_type_description`, `description`, `federal_action_obligation`.
- Excerpt: P00040, 2026-08-16, "SUPPLEMENTAL AGREEMENT FOR WORK WITHIN SCOPE," federal action obligation 180000000.0, description ends "INCORPORATE REA SETTLEMENT." P00041, 2026-08-19, same action type, obligation 131600.0, description ends "INCORPORATE PC00106." P00042, 2026-08-24, "OTHER ADMINISTRATIVE ACTION," obligation 0.0, description ends "INCORPORATE PC00106." Each description identifies CTO N6274223F4007 as FY23 MCON Project P-209, Dry Dock 3 Replacement. The 44 `federal_action_obligation` values sum to 3251525628.15.
- Why it matters: The two non-zero amounts sum to 180131600, the entire increase in both obligation and ceiling since the November 30 award snapshot.
- Boundary: None of the three descriptions states a new period-of-performance end date.
