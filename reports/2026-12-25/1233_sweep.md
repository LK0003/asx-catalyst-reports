# ASX MIDDAY SWEEP

**Date:** Friday, 25 December 2026 (Christmas Day) | **Actual scan time:** 12:33pm AEDT (Melbourne)
**Previous report:** `reports/2026-12-25/1015_sweep.md` — window end W = ~10:15am AEDT (its own text states only an approximate "~10:15am" scan time, no explicit window-end; W taken as that scan time per the overlap rule)
**Data timestamp (this run):** ASX listing fetched 12:33pm AEDT 25 Dec 2026 (Melbourne), HTTP 200. TradingView screener queried same time; `update_mode: streaming`.
**TradingView relative volume — methodology unverified.**
**Liquidity rule:** traded value ≥ A$100,000 AND market cap ≥ A$5m.

**This is a research/screening tool only — not financial advice.**

---

## Market remains closed — 5th independent confirmation today

`curl -s -A 'Mozilla/5.0' https://www.asx.com.au/asx/v2/statistics/todayAnns.do` (HTTP 200, 2,234 bytes) returns, verbatim: *"No company announcements have been published by ASX on 25 December 2026."* **0 rows retrieved.** This is the same result independently obtained at 8:15am, 9:35am and 10:15am today. The ASX trading calendar (cited in `0935_full.md`) lists 25 Dec as a non-trading public holiday.

## Price/volume screen — run per protocol, result is NOT new data

Screener calls (gainers ≥15% & relative-vol ≥2; losers ≤-15% & relative-vol ≥2) returned 8 and 4 rows respectively (neither list hit the 40-row cap, so neither is truncated). Reconciliation: **Screener rows: gainers 8 + losers 4 = 12; A 2 + B 0 + C 10 + D 0 + E 0 = 12.**

Traded value (A$ = close × volume) computed via `/tmp/.../movers.py`:

**Category A (traded value ≥$100k, market cap verified ≥$5m via ASX header API):**

| Ticker | Company | Price change | Rel. vol (unverified) | Traded value (A$) | Market cap (ASX header) | Status |
|---|---|---|---|---|---|---|
| GEM | G8 Education | -27.78% | 5.69 | $1,118,290 | $136.2m | **Not a new catalyst.** Identical to Dec-24's confirmed close (-27.78%, $0.13) per `reports/2026-12-24/1233_sweep.md:13` and `1545_full.md` — Process Deed with Majority Capital Partners terminated, already read/reported. No fresh ASX lodgement today (0 rows, above). |
| ERD | EROAD | +19.40% | 6.81 | $230,649 | $126.7m | **Not a new catalyst.** Identical to Dec-24's confirmed close (+19.4%, $0.80) per `reports/2026-12-24/1233_sweep.md:14` — rejected Omegro approach, already read/reported. No fresh ASX lodgement today. |

These two rows are not fresh movers: the screener is evidently still serving the last completed trading session's (24 Dec, 4:10pm close) price/change/volume fields unchanged, consistent with the exchange being shut. Note also: a direct `get-symbol-data` pull for ASX:SKN returned a `time` field decoding to **Mon/Tue 22 Dec 09:00 AEDT**, two days before the confirmed last session (24 Dec) — the feed's `time` field is not a reliable session indicator and is flagged here as a data-quality caveat, not used to exclude any row.

**Category B (cap not verified):** none this scan.
**Category E (data conflict):** none — GEM and ERD's header figures agree with the screener (no halt, no >5pp discrepancy).
**Category C (traded value <$100k):** 10 rows — all penny stocks, traded value from $4,560 (SKN) down; top 5 by traded value: NPM -33.33%/$78,135, SER -31.03%/$48,484, CNJ +16.67%/$25,030, CMO +33.33%/$24,402, TMX +21.87%/$21,064.
**Category D:** none.

## Overlap check (production rule)

Window: W−45min (≈9:30am) through 12:33pm. Per-ticker/per-announcement check against the listing retrieved this run: **0 rows exist for all of 25 Dec 2026**, so there is nothing to classify as deduplicated/missed/new. Per the mandated wording: **No matching announcement found in the retrieved listing (0 rows retrieved, 25 Dec N/A – N/A).** This does not prove no relevant news exists; it reflects only what the ASX listing returned this run. Non-price-sensitive count: 0 (not individually assessed — none exist).

## Price queries / ASX aware letters

None found in a 0-row listing; not applicable this run.

## Source coverage

| Source | Status | Detail |
|---|---|---|
| ASX today's-announcements listing | OK | HTTP 200, 2,234 bytes, 0 company rows, holiday message verbatim |
| ASX per-company listing | Not run | No candidate required it (GEM/ERD catalysts already fully sourced in 24 Dec reports; not re-verified this run per evidence rules) |
| ASX header API | OK | GEM, ERD — HTTP 200, both fetched this run |
| ASX documents | Downloaded 0 / extracted 0 / used 0 — no new price-sensitive documents existed to fetch this run |
| TradingView screener | OK | 8 + 12 rows, `update_mode: streaming`, data matches last completed session (24 Dec) |
| TradingView get-symbol-data | OK | ASX:SKN — `time` field anomaly noted above (data-quality caveat) |
| TradingView news / search / IR / mirrors / web search | Not run | Not needed — no unexplained Category A/B/E row this scan |

## Gaps

GEM and ERD's current catalysts are carried forward from `reports/2026-12-24/1233_sweep.md` and `1545_full.md`, not re-verified this run (per evidence rules, since no new ASX lodgement exists to re-check against). No other gaps.

Tools called outside Bash/Read/Write/Edit/Glob/Grep/WebFetch/WebSearch/ToolSearch and the TradingView read tools (run-screener, get-symbol-data): **none.**
