# ASX MIDDAY SWEEP — Tuesday, 8 December 2026

**Scan time:** ~12:49pm AEDT (Melbourne). **Previous report:** `reports/2026-12-08/1015_sweep.md`, actual window end **W = 10:15am** (its stated window was "9:35am–10:15am"). **Overlap re-check:** 9:30am (W−45min) through 12:43pm.
**Data timestamp:** TradingView screener queried ~12:44pm AEDT 8 Dec 2026; `update_mode: streaming` on all returned rows.
**TradingView relative volume — methodology unverified** (field `relative_volume_10d_calc`; not described as time-adjusted or full-day).
**Liquidity rule:** traded value ≥A$100,000 AND market cap ≥A$5m.
**Reconciliation:** Screener rows: gainers G 8 + losers L 8 = T 16; A 2 + B 0 + C 13 + D 0 + E 1 = T 16.

*Research/screening tool only — not financial advice. Nothing below is a recommendation to buy, sell, enter or short anything.*

## Category A — CONFIRMED LIQUID (traded value ≥A$100k, market cap verified ≥A$5m, no conflict)

| Ticker | Company | Chg | Rel vol (unverified) | Traded value | Mkt cap (ASX header) | Verified catalyst | Listing time | LISTING/CONTENT | Key risk |
|---|---|---|---|---|---|---|---|---|---|
| STP | Step One Clothing | +57.69% | 33.80x | A$434,832 | A$23.17m | 1H27 trading update: revenue guided A$34–36m (vs A$36.3m pcp — flat/slightly down) but **adj. EBITDA guided A$4.0–5.0m vs A$1.0m pcp**, on gross-margin gain (74–77% vs 73.2%) and cost discipline; no FY27 guidance given | 8:27am | LISTING verified (todayAnns + STP per-co listing, idsId 03176113) / CONTENT read (pdftotext, 4,039 chars) — https://announcements.asx.com.au/asxpdf/20261208/pdf/077l7nz7mv3wxn.pdf | Figures unaudited/preliminary; EBITDA beat partly attributed to a November "short sale involving moderate discounting" — may not repeat; no new guidance given |
| FDR | Finder Energy Holdings | +27.91% | 3.38x | A$689,199 | A$119.16m | **UNEXPLAINED — RESEARCH REQUIRED** | n/a | LISTING: no matching announcement found in today's retrieved listing (311 rows, 7:35am–12:41pm) or FDR's past-week per-company listing (last entry 3 Dec: FID/reserves upgrade); CONTENT: not accessed — no document exists | Thinly-traded oil explorer; move follows a volatile pattern after the 3 Dec FID spike (high $0.305 → pulled back to $0.215) with no new release found this scan — could be momentum/short-covering rather than news |

## Category B — CAP NOT VERIFIED
None. Every mover with traded value ≥A$100k returned a market cap from the ASX header API this scan.

## Category E — DATA CONFLICT (not counted as confirmed movers)

| Ticker | Conflict | Explanation |
|---|---|---|
| INA | Screener: −17.46% to $4.35, vol 8,818,295. ASX header (same scan): vol 0, change 0% | **Trading halt**, confirmed on INA's per-company listing: "Pause in Trading" 9:58am (idsId 03176251) then "Trading Halt" 10:36am (idsId 03176273). CONTENT read (halt doc, 3,086 chars): halt requested pending an announcement on the **AVID Proposal** — INA itself is subject to competing non-exclusive A$5.60/security takeover proposals; Warburg Pincus consortium withdrew 7 Dec (idsId 03175567, read, 6,654 chars — https://announcements.asx.com.au/asxpdf/20261207/pdf/077jqj52rdmc8k.pdf); AVID Property Group's proposal remains live, binding-offer deadline 5pm 9 Dec. Separately, INA is the **acquirer** in a scheme to take over Peet Ltd (ASX:PPC) — Peet's scheme resolution passed 7 Dec (idsId 03175790, read, 9,801 chars), Second Court Hearing 15 Dec. Screener's −17.46%/volume reflects pre-halt trading, unavailable in the header at query time. |

## Category C (<A$100k traded value, 13 rows) / D (verified mkt cap <A$5m, 0 rows)
C top-5 by traded value: BMH +17.65% ($32,192) · SIS −33.33% ($32,136) · AN1 −37.5% ($28,559) · PRX −18.46% ($22,614) · H3E +33.33% ($17,443). Remaining C: QUE, AD1, USC, BHL, LCY, 8CO, TXR, FCT — not individually researched (below liquidity threshold).

## Overlap evidence — every price-sensitive announcement, 9:30am–12:43pm (23 rows; non-price-sensitive items not listed, see Source coverage)

| Time | Ticker | Title | idsId | Grep result | Classification |
|---|---|---|---|---|---|
| 9:32am | MLX | 2026 Renison Ore Reserve Update | 03176216 | `0935_full.md:187` | DEDUPLICATED |
| 9:38am | SLA | Trading Halt | 03176220 | `1015_sweep.md:31` | DEDUPLICATED |
| 9:40am | VBS | Trading Halt | 03176223 | `1015_sweep.md:31` | DEDUPLICATED |
| 9:41am | STX | Strike completes bookbuild for A$48m Placement | 03176229 | `1015_sweep.md:26` | DEDUPLICATED |
| 9:47am | OSL | FDA approves OncoSil post-approval study (PAS) in US | 03176237 | `1015_sweep.md:29` | DEDUPLICATED |
| 9:52am | KNO | Extension of Non-Renounceable Rights Issue | 03176244 | `1015_sweep.md:27` | DEDUPLICATED |
| 9:55am | FHS | November Aggregate Sales Steady at $612,000 | 03176248 | `1015_sweep.md:35` | DEDUPLICATED |
| 9:55am | PEC | 3D Modelling Advances Drill Targeting, Nevada Scheelite | 03176247 | `1015_sweep.md:35` | DEDUPLICATED |
| 9:56am | TAR | Taruga Secures 100% of PNG Gold/Copper-Gold Projects | 03176249 | `1015_sweep.md:28` | DEDUPLICATED |
| 9:58am | INA | Pause in Trading | 03176251 | `1015_sweep.md:30` | DEDUPLICATED |
| 10:10am | AAS | Pause in trading | 03176256 | `1015_sweep.md:30` | DEDUPLICATED |
| 10:11am | MIC | Pause in Trading | 03176257 | `1015_sweep.md:30` | DEDUPLICATED |
| 10:20am | ANT | Pause in Trading | 03176266 | no match | NEW |
| 10:34am | ANT | Trading Halt | 03176272 | no match | NEW |
| 10:36am | INA | Trading Halt | 03176273 | no match | NEW |
| 10:48am | AAS | Trading Halt - AASF | 03176275 | no match | NEW |
| 10:48am | MIC | Trading Halt - MICH | 03176274 | no match | NEW |
| 10:55am | TMK | LF-08 Drilling and Operations Update | 03176277 | no match | NEW |
| 11:33am | MPP | Directors' Statement re Takeover | 03176289 | no match | NEW |
| 11:34am | MPP | Bidder's Statement | 03176291 | no match | NEW |
| 12:12pm | MIC | Lifting of Trading Halt - Resumption of Market Making | 03176311 | no match | NEW |
| 12:12pm | AAS | Lifting of Trading Halt - Resumption of Market Making | 03176310 | no match | NEW |
| 12:12pm | CHC | Dividend/Distribution - CHC | 03176309 | no match | NEW |

Non-price-sensitive rows in the 9:30am–12:43pm window: 106 (129 total rows − 23 price-sensitive); not individually assessed.

Content notes on NEW items (CONTENT read, docs below): TMK — LF-08 drilling ahead at 386m, 62m gassy net coal intersected in line with pre-drill prognosis, Nov daily gas production figure given. MPP (NZ-listed Metro Performance Glass, dual-listed/unrelated to ASX movers above) — Amari Metals' takeover offer document despatched under NZ Takeovers Code r45. CHC — Charter Hall Group distribution A$0.26310/security, ex-date 30 Dec, payable 26 Feb 2027.

## Non-ASX-native catalyst check
Explicit searches run (WebSearch): (1) US federal court/DOJ/FDA/SEC rulings affecting ASX companies, 8 Dec 2026 — no new matching ruling found. (2) Dateline Resources (DTR) Colosseum Ninth Circuit stay — still pending; most recent confirmed status is the 4 Dec 2026 close ($0.10, −9.1%); no post-4-Dec ruling found. Carried forward from `1015_sweep.md`, not re-verified beyond this search.

## Source coverage

| Source | Status | Notes |
|---|---|---|
| ASX todayAnns.do listing | OK | Bash curl, 553,797 bytes, 311 rows parsed, 7:35am–12:41pm (full day to scan time) |
| ASX per-company listings | OK | STP, FDR, INA fetched (`by=asxCode`, period W) |
| ASX header API (market cap) | OK | STP, FDR, INA all returned `marketCap`; 200 each |
| TradingView screener | OK | 2 calls (gainers ≥15%, losers ≤−15%, rel-vol ≥2x); 8+8 rows, neither truncated |
| TradingView get-news | OK | FDR (no same-day item; latest 3 Dec) |
| ASX documents | OK | 15/15 downloaded, 15/15 text-extracted, 15/15 used — see table below |
| Company IR / mirrors | Not needed | All content sourced from primary ASX PDFs |
| WebSearch | OK | 2 queries, non-ASX-native catalyst check |

Documents: idsId | ticker | HTTP | bytes | extracted chars | used
03176113|STP|200|128,771|4,039|yes · 03176273|INA|200|804,226|3,086|yes · 03175567|INA|200|175,458|6,654|yes · 03175790|PPC/INA|200|365,574|9,801|yes · 03176229|STX|200|458,832|20,679|yes · 03176244|KNO|200|177,325|6,310|yes · 03176249|TAR|200|758,146|35,105|yes · 03176237|OSL|200|402,842|12,428|yes · 03176216|MLX|200|887,133|131,628|yes · 03176277|TMK|200|370,910|5,376|yes · 03176289|MPP|200|285,024|5,531|yes · 03176291|MPP|200|2,056,847|290,046|yes · 03176248|FHS|200|422,426|8,230|yes · 03176247|PEC|200|1,458,369|143,823|yes · 03176309|CHC|200|11,676|7,181|yes

No gaps: every planned retrieval succeeded; no inaccessible documents this scan.

## Bottom line
Two confirmed liquid movers this scan: STP's EBITDA-driven trading update is a genuine (if revenue-flat) positive surprise with explicit management caveats; FDR's +27.91% has no identifiable catalyst and is flagged UNEXPLAINED. The standout story is INA (category E): a trading halt tied to a live A$5.60/security takeover contest (AVID vs. the now-withdrawn Warburg Pincus consortium), compounded by INA's own simultaneous acquisition of Peet Ltd — worth a dedicated follow-up once INA's halt lifts. All 12 price-sensitive items inside the previous report's window were deduplicated (no misses); 11 new price-sensitive items since 10:15am are mostly trading-halt mechanics plus one NZ-listed takeover document (MPP) and routine items (TMK, CHC).

Tools called outside Bash/Read/Write/Edit/Glob/Grep/WebFetch/WebSearch/ToolSearch and the TradingView read-only tools: none.
