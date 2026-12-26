# Adversarial review — `bnatcs-fpds-usaspending-obligation-gap` (WRITE pass)

- Reviewed: 2026-12-26
- Who reviewed: fresh skeptic subagent (this run). Investigation and draft were not seen before this pass.
- Article under review: `newsroom/drafts/bnatcs-fpds-usaspending-obligation-gap.md` (`status: draft`, `finding_type: discrepancy`)
- Cadence: publication blocked until 2026-12-30; this is a **WRITE** review only (no publish recommendation today).

## Recommendation

**DRAFT** — keep the draft for publication after cadence and `npm run validate:all`. Do **not** kill. Do **not** recommend publish today.

**Killing objections:** none. No claim checked against live primaries failed in a way that collapses the finding.

**Continue?** Optional hardening only: an independent same-day re-pull of all 18 FPDS child feeds (paginated parent query) to lock C5’s “sixteen match to the cent” without relying on the investigation’s comparison table. Arithmetic closure (below) makes omission unlikely but this reviewer did not re-run all eighteen pairwise FPDS pulls.

---

## Primary re-checks (this reviewer)

All retrievals 2026-12-26 from `/agent/repos/ai-reporter` unless noted.

| Source | Method | SHA-256 (matches E9 when noted) |
|--------|--------|----------------------------------|
| FPDS `693KA826F00053` | `npm run fetch-doc --` ATOM URL | `5ed310a5…` (matches) |
| USAspending award `693KA826F00053` | `npm run fetch-doc --` | `b84f9778…` (matches) |
| USAspending transactions `693KA826F00053` | POST `.../transactions/` limit 100 page 1 | live |
| FPDS `697DCK26F00350` | `npm run fetch-doc --` | `6977d26f…` (matches) |
| USAspending award `697DCK26F00350` | `npm run fetch-doc --` | `0edad176…` (matches) |
| USAspending transactions `697DCK26F00350` | POST | live |
| IDV amounts `693KA726D00003` | `npm run fetch-doc --` | `7a4e9911…` (matches) |
| Parent IDV award (ceiling) | `npm run fetch-doc --` | `f8bdca69…` (matches) |
| Child list (18) | POST `.../idvs/awards/` | live |

### Order 693KA826F00053 (telecommunications / TDM-IP)

**FPDS (verified in cache XML):**

- P00003: `signedDate` 2026-11-10; `obligatedAmount` 6444000.00; `totalObligatedAmount` 28599161.00; `reasonForModification` FUNDING ONLY ACTION (C).
- P00004: `signedDate` 2026-12-22; `obligatedAmount` 0.00; `totalObligatedAmount` 28599161.00; OTHER ADMINISTRATIVE ACTION (M).
- Description text matches draft (TDM-IP telecommunications integration).
- Feed has **5** `<entry>` elements (0, P00001–P00004); no hidden mods on a second ATOM page for this PIID.

**USAspending award API:**

- `total_obligation` 22155161.0; `total_account_obligation` 22155161.0; `period_of_performance.last_modified_date` 2026-12-22.

**USAspending transactions:**

- Modifications returned: **0**, P00001, P00002, P00004 — **no P00003**.
- `federal_action_obligation`: 8398100 + 12254847 + 1502214 + 0 = **22,155,161** (matches award totals).
- `page_metadata.hasNext` false at limit 100 — not a pagination miss.

**Gap:** 28,599,161 − 22,155,161 = **6,444,000** (matches C1, C2, dek).

### Order 697DCK26F00350 (Enterprise Common Consoles)

**FPDS:**

- P00004: `signedDate` 2026-11-18; `obligatedAmount` 107932.00; `totalObligatedAmount` 6293121.66; description begins **ADD ECC-ENTERPRISE COMMON CONSOLES INCREMENTAL FUNDING** (truncated in feed).
- Five entries; latest cumulative total on P00004 is 6293121.66.

**USAspending award:**

- `total_obligation` and `total_account_obligation` both **6185189.66**; `last_modified_date` **2026-09-18**.

**USAspending transactions:**

- **0**, P00001, P00002, P00003 only — **no P00004**; sum of obligations = **6,185,189.66**; `hasNext` false.

**Gap:** 6,293,121.66 − 6,185,189.66 = **107,932** (matches C3, C4).

### Vehicle rollup (C5 partial independent check)

- IDV amounts: `child_award_count` **18**; `child_award_total_obligation` **315,144,325.12** (verified).
- POST child list: **18** rows; Σ `obligated_amount` = **315,144,325.12** (verified).
- If only the two verified gaps apply to an otherwise matching set: 315,144,325.12 + 6,444,000 + 107,932 = **321,696,257.12** (matches draft FPDS sum; does not alone prove sixteen pairwise matches).

Parent `base_and_all_options` **1,500,000,000.0** on `CONT_IDV_693KA726D00003_6920` (supports C7 ceiling clause). FAA fact sheet PDF was **not** re-opened this pass (outside the user’s read list); stake language in C7 is context, not the measured finding.

### C6 — consoles P00004 appeared then absent

- Archived desk note `evidence/2026-11-22-child-award-and-transaction-sums.md` lists **697DCK26F00350 P00004 +$107,932 (2026-11-18)**.
- Live 2026-12-26 transaction POST does not contain P00004; FPDS still does.
- Draft correctly labels C6 as archived pull vs live API. This supports “not a one-day lag” section; it does not prove malice (and the draft does not allege malice).

---

## Attack list (results)

| Attack | Result |
|--------|--------|
| Numbers character-for-character in cited locators | **Survive** on C1–C4 and IDV rollup; transaction mod list and sums verified live. |
| URL hosts primary, not recap | **Survive** — FPDS ATOM and USAspending API JSON are primaries. |
| Two sources = same filing republished | **Weak attack** — both trace to federal reporting, but the finding is **incompatibility between two official public views**, not “independent confirmation.” Draft does not overclaim independence. |
| Seasonal / statutory / already disclosed | **No kill** — GAO BNATCS report does not state this FPDS vs USAspending obligation mismatch on these PIIDs. Not a GAO recap. |
| Definition mismatch (File C vs award vs FPDS total) | **Partial friction, not fatal** — IDV `child_total_account_obligation` (275,277,815.58) ≠ `child_award_total_obligation` (315,144,325.12) at portfolio level; draft boundaries award-side FPDS `totalObligatedAmount` vs USAspending `total_obligation`. On the **two gap orders**, account obligation equals the **lower** award total, not FPDS — as draft states. Does not explain away FPDS 28.6M vs USAspending 22.2M on the telecom order. |
| Pagination | **Survive** — transaction endpoints report no further pages; per-order FPDS feeds are 5 entries each. eighteen-order FPDS parent pagination was **not** re-run here. |
| Lag | **Survive as story point** — P00003 signed 2026-11-10 still missing 2026-12-26 while later $0 P00004 is present; consoles last_modified frozen at 2026-09-18 while FPDS shows Nov mod. Simple ingestion lag is insufficient; draft’s inference is labeled and scoped. |
| Deletion / regression | **Survive** for consoles P00004 — Nov 22 desk archive vs Dec 26 API; live source today agrees with draft’s “no P00004.” |
| Recap (Phase 2) | **Survive** — a reader cannot derive the two-order, six-mod comparison from FAA fact sheet or GAO alone. |
| Intent / fraud | **Survive** — “What this does not prove” blocks money-missing claims; View is normative (“should match”), not criminal. |
| `(C#)` ↔ frontmatter claims | **Survive** — body citations C1–C7 align with declared claims. |
| `finding_type: discrepancy` | **Appropriate** — two public primaries disagree on obligated totals for the same PIIDs, not a single missing reconciler. |

**Communications-office story (consistent with documents):** “USAspending reflects submitted linkage to financial accounts and may omit or reorder mods until File C catches up; FPDS shows contract actions faster.” That story **fails** on the telecom order where a **later administrative $0 mod (P00004)** is present while **P00003 ($6.444M funding)** is not, and account obligation still equals the lower award figure. On consoles, omission of P00004 with stale `last_modified_date` fits partial lag but not the draft’s sharper point about **broken public history** when combined with the archived prior presence of P00004.

---

## Claims

### Survive

- **C1** — FPDS P00003 / P00004 amounts, dates, reasons, and 28,599,161 total on latest mods.
- **C2** — USAspending 22,155,161; mods 0, P00001, P00002, P00004; no P00003; last modified 2026-12-22.
- **C3** — FPDS P00004 consoles funding mod and 6,293,121.66 total.
- **C4** — USAspending 6,185,189.66; transactions through P00003 only; last modified 2026-09-18.
- **C5 (core arithmetic)** — IDV child obligation sum 315,144,325.12; combined gap 6,551,932; FPDS-implied rollup 321,696,257.12 if only those two deltas. **Sixteen-of-eighteen pairwise match** accepted from investigation evidence pending optional full re-pull.
- **C6** — Archive vs live regression on consoles P00004, with correct archive disclaimer.
- **C7 (ceiling)** — Parent IDV 1.5B ceiling live. Fact-sheet dollars not re-fetched this pass.

### Die

- None.

### Remaining gaps

1. Same-day independent eighteen-order FPDS ↔ USAspending pairwise table (pagination on parent PIID query).
2. C7 fact-sheet quotes if stake paragraphs must be bulletproof on publication day (re-fetch PDF).
3. Whether USAspending will ingest P00003 / restore consoles P00004 without notice — time-dependent; draft is dated appropriately.

---

## Subagent note

Skill prefers a fresh subagent on a different model from the draft author. This pass was run as an assigned fresh skeptic subagent with only the listed draft, ledger, and evidence inputs, plus mandatory live `fetch-doc` / POST re-opens. No subagent spawning was used beyond this assignment.