# ASX Catalyst Sweep — 28 December 2026, 12:35pm AEDT

**Research/screening tool only — not financial advice.**

- Previous report: `reports/2026-12-28/1015_sweep.md`. It states only a scan time (~10:15am AEDT), no explicit window-end, so per instructions W = 10:15am AEDT (scan-time fallback, noted here).
- Data timestamp: TradingView screener queried 12:33–12:34pm AEDT 28 Dec 2026. Rows returned `update_mode: "streaming"`, but OHLCV cross-checks (below) show the underlying change/volume figures are dated to the last completed session, **Thursday 24 December 2026** — today is a non-trading public holiday (ASX substitute Boxing Day holiday).
- TradingView relative volume — methodology unverified.
- Liquidity rule: traded value ≥ A$100,000 AND market cap ≥ A$5m = Category A.
- Reconciliation: Screener rows: gainers 8 + losers 4 = 12; A 2 + B 0 + C 10 + D 0 + E 0 = 12.

## Market status — independently re-verified this run
Fetched `https://www.asx.com.au/asx/v2/statistics/todayAnns.do` via curl this run (HTTP 200, 2,368 bytes, 12:33pm AEDT). Page states verbatim: "No company announcements have been published by ASX on 28 December 2026." Fresh check, not carried forward — consistent with the 08:15, 09:35 and 10:15 reports' findings.

## Category A — confirmed liquid movers (data dated to 24 Dec close, not today)
| Ticker | Company | Change (24 Dec close vs 23 Dec) | Rel. vol (TV, unverified methodology) | Traded value | Mkt cap (ASX header) | Catalyst | Listing time | LISTING/CONTENT | Key risk |
|---|---|---|---|---|---|---|---|---|
| GEM | G8 Education | -27.78% | 5.69 | A$1,118,290 | A$136.2m (HTTP 200) | Carried forward from `reports/2026-12-24/1233_sweep.md:13` and `1545_full.md`, not re-verified this run: Process Deed with Majority Capital Partners (A$0.26/sh scheme) **terminated**; exclusivity ended without implementation deed. | 9:04am 24 Dec (per carried-forward report) | LISTING: carried forward, not re-verified. CONTENT: carried forward (PDF read in 24 Dec report), not re-verified. | Stale 4-day-old close; next scheduled catalyst FY results 23 Feb 2027 |
| ERD | EROAD | +19.40% | 6.81 | A$230,649 | A$126.7m (HTTP 200) | Carried forward from `reports/2026-12-24/1233_sweep.md:14`, not re-verified this run: board disclosed and **rejected** unsolicited non-binding Omegro (Constellation Software/Volaris) approach at NZ$1.05–1.10/sh cash; no DD access granted. | 7:32am 24 Dec | LISTING: carried forward. CONTENT: carried forward. | Rejected, non-binding — no live deal; NZX-primary dual listing |

No data conflict for either: ASX header `priceChangePercent`/volume match the screener exactly; no halt text found in the 24 Dec per-company checks cited above.

## Category B — none (0 rows)
## Category E — none (0 rows)
## Category C — traded value < A$100k: 10 rows. Top 5 by traded value (desc.): NPM −33.33% A$78,135 | SER −31.03% A$48,484 | CNJ +16.67% A$25,030 | CMO +33.33% A$24,403 | TMX +21.88% A$21,064.
## Category D — none (0 rows; market cap not checked for Category C per rules)

## Non-ASX-native catalyst check (explicit search this run)
Searched TradingView `get-news` for ASX:USC, ASX:DTR, ASX:CPV (US federal-court/agency angle, standing watchlist). Most recent items found: USC federal-court-proceedings update (Tue 22 Dec, 9:24pm AEDT); DTR Trafigura-financing "Daily Wrap" (Wed 23 Dec, 4:45pm AEDT); CPV trading-halt headline (Wed 23 Dec, 11:33am AEDT). Nothing published after 23 Dec was found — no new non-ASX-native catalyst this run.

## Overlap check (production rule)
`1015_sweep.md` gave only a scan time, no explicit window-end, so W = 10:15am AEDT (noted above). Window checked: 9:30am–12:34pm AEDT today. Today's ASX listing retrieved this run (see Market status) contains 0 rows total, so there is nothing to classify in this window. Per evidence rules: **"No matching announcement found in the retrieved listing (0 rows retrieved, N/A – N/A)."** This does not prove there is no relevant news generally — only that today's ASX feed (HTTP 200, 12:33pm) shows no lodgements.

## Price queries / ASX aware letters / media-speculation responses
None found in today's listing (0 rows) and none newly surfaced in the TradingView news check above.

## Watchlist carried from earlier reports (not re-verified this run)
USC/DTR (Colosseum Federal Court ruling + Trafigura financing), CPV (Augenium capital-raise halt), WEC (Dartbrook), MGU, PBL — unchanged; see `reports/2026-12-28/1015_sweep.md` and `0935_full.md`. No new primary-source information found for any of these this run.

## Source coverage
| Source | Status | Detail |
|---|---|---|
| ASX todayAnns listing | OK | HTTP 200, 2,368 bytes, 0 rows, re-verified this run |
| ASX per-company listing | Not run | No new today's candidate required it; GEM/ERD catalysts carried forward per evidence rules |
| ASX header API | OK | GEM, ERD fetched, HTTP 200 each |
| ASX documents | Not attempted this run | 0 downloaded / 0 extracted / 0 used — no new price-sensitive item in overlap window; GEM/ERD PDFs already read in `reports/2026-12-24/1233_sweep.md` (not re-fetched) |
| TradingView screener | OK | 2 calls, 12 total rows (8 gainers ≥15%, 4 losers ≤−15%, rel-vol≥2); not truncated (<40 rows each) |
| TradingView OHLCV | OK | Used to confirm screener figures are dated to 24 Dec close (SKN, NPM, GEM checked) |
| TradingView news | OK | USC, DTR, CPV checked; nothing newer than 23 Dec found |
| Company IR / mirrors / web search | Not used this run | Not required — no new candidate |

Document table: none attempted this run (0 downloaded / 0 extracted / 0 used).

## Bottom line
Market remains closed for the substitute Boxing Day holiday — independently reconfirmed this run via a fresh ASX feed check. The only screener-flagged movers above the liquidity threshold (GEM, ERD) are unchanged 24-December closes whose catalysts were already fully verified in `reports/2026-12-24/1233_sweep.md` and `1545_full.md`; nothing new. No price-sensitive ASX lodgement exists today to check against the previous report's window. No new non-ASX-native catalyst news found for the standing watchlist (USC/DTR/CPV/WEC/MGU/PBL).

Tools called outside Bash/Read/Write/Edit/Glob/Grep/WebFetch/WebSearch/ToolSearch and the TradingView read tools (run-screener, get-screener-columns, get-symbol-data, get-symbol-data-batch, get-ohlcv, get-news, get-news-story, search-symbols): none.
