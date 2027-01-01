# ASX MIDDAY SWEEP

**Date:** Friday, 1 January 2027 (New Year's Day public holiday)
**Scan time:** ~12:37pm AEDT (Melbourne)
**Previous report:** `reports/2027-01-01/1015_sweep.md`. It stated only a scan time (~10:15am AEDT), not an explicit window-end — so **W = 10:15am AEDT**, using the scan time per the fallback rule.
**Data timestamp (TradingView screener query):** ~12:38pm AEDT, 1 Jan 2027. `update_mode` returned: `"streaming"` for all rows (see caveat below — not treated at face value).
**TradingView relative volume field:** not used as a filter result this run beyond the screen query itself — methodology unverified, not described as time-adjusted or full-day.
**Liquidity rule:** traded value ≥ A$100,000 AND market cap ≥ A$5m.
**Reconciliation:** Screener rows: gainers 9 + losers 5 = 14; A 1 + B 0 + C 12 + D 0 + E 1 = 14.

This is a research/screening note, not financial advice. Nothing here is a recommendation to buy, sell, enter or short any security.

---

## Market status (re-confirmed this run)

`todayAnns.do` re-fetched directly via curl this run: HTTP 200, page states *"No company announcements have been published by ASX on 01 January 2027."* — 0 rows. This is the **4th independent confirmation today** (0815, 0935, 1015, now 1233) that the ASX cash market has no live session and no lodgements today.

## Screener data-quality caveat (FACT + INTERPRETATION, kept separate)

FACT: Despite the confirmed zero-announcement, no-session status above, the TradingView screener (run this scan) returned 14 non-zero rows (9 gainers ≥15%/relvol≥2, 5 losers ≤-15%/relvol≥2), each tagged `update_mode: "streaming"`.
FACT: Cross-checking the two rows clearing the A$100k traded-value threshold against ASX's own header API (`asx.api.markitdigital.com`) found an internal conflict for one (ILA: header shows volume 0 / change 0%, vs TradingView's volume 411,497 / change 18.18%) and a close match for the other (ATS: header 17.02% matches TradingView 17.02%).
FACT: TradingView news for ILA shows its most recent headline ("Island Pharmaceuticals Trading Halt Requested Pending Galidesivir Marburg Study Results", Reuters) published at 2026-12-30 22:20 UTC ≈ **9:20am AEDT, 31 Dec 2026** — matching the 9:19am, 31/12/2026 halt already logged in `reports/2026-12-31/1908_sweep.md`. TradingView news for ATS shows its most recent headline dated 2026-12-23 — over a week old.
INTERPRETATION: both rows' numeric data most plausibly reflect carried-over last-traded-session values (31 Dec 2026, the last live session before the holiday), not today's activity — consistent with the confirmed market closure. This is an interpretation, not a verified fact about the data provider's internals. Treated here as a **data-quality caveat**, not as evidence of today's trading.

## Category A — CONFIRMED LIQUID (mechanical test only; see caveat above)

| Ticker | Company | Change | Rel. vol (TV, unverified methodology) | Traded value (A$) | Market cap (ASX header) | Catalyst | Listing time | LISTING/CONTENT | Key risk |
|---|---|---|---|---|---|---|---|---|---|
| ATS | Australis Oil & Gas | +17.02% | 2.03x | $294,911 | $65.7m (verified, ASX header) | UNEXPLAINED – RESEARCH REQUIRED. Per-company listing (26 Dec–1 Jan) shows **zero** announcements; latest TradingView news item dated 23 Dec 2026, unrelated in time. | time not verified (no row seen in a listing this run) | LISTING: no matching row found. CONTENT: not accessed (no document exists to fetch). | **Figure is almost certainly not today's trading** — ASX confirms no session; likely stale carryover from last live close. Do not treat as a live mover. |

## Category B — CAP NOT VERIFIED

None this run (both ≥$100k-traded-value rows resolved a market cap).

## Category E — DATA CONFLICT

| Ticker | Company | TradingView | ASX header | Conflict | Status |
|---|---|---|---|---|---|
| ILA | Island Pharmaceuticals | change +18.18%, vol 411,497 | change 0%, vol 0 | >5pp divergence; header shows flat/zero, TV shows active | Not counted as a confirmed mover. Underlying move traces to the 31/12/2026 9:19am trading halt (re "Galidesivir Marburg" data), already logged in `reports/2026-12-31/1908_sweep.md`. No new announcement found today. |

## Category C (traded value < A$100k) — count 12

Top 5 by traded value (descending): PEB +18.97% ($88,105); ALY +33.33% ($31,987); CTN -15.09% ($27,870); BLU +33.33% ($14,487); SKN -50% ($11,000).

## Category D (cap < A$5m verified) — count 0

---

## Overlap check (W−45min = 9:30am through 12:37pm scan time)

`todayAnns.do` for the full day returned 0 rows (first/last lodgement time: not applicable — no announcements at all today). **No matching announcement found in the retrieved listing (0 rows retrieved, 01 Jan 2027).** This does not prove no relevant news exists; it reflects what the ASX listing shows for today. No price-sensitive announcements fall in the window because none were lodged. Non-price-sensitive count in window: 0 (not individually assessed, per rule, as there are none).

## Non-ASX-native catalyst check (mandatory, done this run)

WebSearch run for both standing threads:
- **Dateline Resources (DTR) / US1 Critical Minerals (USC)** federal court dispute: no report found of any appeal or new ruling dated January 2027; most recent substantive development remains the 22 Dec 2026 judgment, already reported. NEUTRAL, no change.
- **Viridis Mining and Minerals (VMM) / Colossus, Brazil**: no January 2027 reporting found; most recent development remains the 21–22 Dec 2026 TJMG injunction, already reported. The formal internal appeal (agravo interno) status versus the later injunction is still not confirmed either way — carried forward as an open question, not re-verified further this run.

## Price queries / halts

None found — consistent with zero announcements and no trading session today.

---

## Source coverage

| Source | Result | Notes |
|---|---|---|
| ASX `todayAnns.do` | OK (HTTP 200) | 0 rows, re-confirmed |
| ASX per-company listing (ILA, ATS, 26 Dec–1 Jan) | OK (HTTP 200 both) | ILA: 2 rows (31/12 9:19am, 30/12 2:50pm), no headline text parsed this run. ATS: 0 rows. |
| ASX header API (ALY, ILA, ATS) | OK (HTTP 200 all) | Internal inconsistency noted (see caveat) |
| TradingView `run-screener` (gainers, losers) | OK | 9 + 5 rows |
| TradingView `get-news` (ATS, ILA) | OK | Used to date-check catalysts; no today-dated items |
| WebSearch (DTR/USC, VMM non-ASX-native) | OK | No new Jan 2027 developments found |
| PDF documents | Not attempted | No price-sensitive announcement existed today to fetch; 0 downloaded / 0 extracted / 0 used |

**Gaps:** None of today's screener "movers" could be tied to a same-day announcement or news item — consistent with the confirmed market closure, not a research gap.

---

Tools called outside Bash/Read/Write/Edit/Glob/Grep/WebFetch/WebSearch/ToolSearch and the TradingView read tools listed in the task rules: none.
