# ASX CATALYST SWEEP

**Date:** Wednesday 30 December 2026 **Scan time:** ~12:39pm AEDT (Melbourne)
**Previous report:** `reports/2026-12-30/1015_sweep.md`, stated window end W = **~10:13am** (only a scan time was stated there, not an exact window end — used as-is per rule).
**Data timestamp:** TradingView screener queried ~12:37pm AEDT, `update_mode: streaming` for all rows. ASX listing retrieved 12:33pm and re-checked 12:39pm (no new rows in the gap; 137 rows, 7:47am–12:14pm).
**Relative volume:** TradingView relative volume — methodology unverified.
**Liquidity rule:** traded value (close×volume, A$) ≥ $100,000 AND market cap ≥ $5m.
**Reconciliation:** Screener rows: gainers 8 + losers 5 = 13; A 2 + B 0 + C 10 + D 0 + E 1 = 13.

## Category A — CONFIRMED LIQUID

| Ticker | Company | Chg | Rel.vol (TV, unverified) | Traded value (A$) | Mkt cap (ASX header) | Catalyst | Listing time | LISTING/CONTENT | Key risk |
|---|---|---|---|---|---|---|---|---|---|
| NVX | Novonix | −27.3% | 11.74 | $1,294,533 | $76.84m (verified) | **Event of Default** on US$7m Yorkville amortisation payment (due 21 Dec, grace period lapsed 30 Dec). Interest jumps 5%→18% p.a.; from 20 Jan 2027 Yorkville may demand immediate repayment or convert outstanding US$15.9m balance to shares at 80% of lowest 10-day VWAP (dilutive). Cash US$20.8m (A$32m), runway to ~June 2027, or to mid-Jan 2027 if forced to repay in full. | 11:35am | LISTING verified (idsId 03183435); CONTENT read — https://announcements.asx.com.au/asxpdf/20261230/pdf/078bqg5hzc288b.pdf | Genuinely material negative: default + toxic/death-spiral conversion mechanism + shortened runway if enforced. Not already priced in — fresh event today. |
| HAS | Hastings Technology Metals | +31.6% | 4.69 | $133,564 | $49.4m (verified) | **UNEXPLAINED — RESEARCH REQUIRED.** ASX per-company listing (week): "No announcements were released by HAS during your search period." TradingView news: latest dated item is 9 Dec 2026 (CEO redundancy/office downsizing) — no fresh item today. Web search found no dated news for today. | n/a — no listing found | LISTING: no matching announcement found in the retrieved listing (137 rows, 7:47am–12:14pm); CONTENT: not accessed (nothing to read) | Move may be sector/sentiment driven (rare earths) or a price query in progress; genuinely unexplained from sources available this run. |

## Category E — DATA CONFLICT (not counted as confirmed movers)

| Ticker | Screener chg | ASX header chg | Conflict | idsId/catalyst context |
|---|---|---|---|---|
| DXN | +22.5% (TV, confirmed twice via live screener + batch quote, streaming) | +12.5% (ASX markitdigital header; priceLast 0.225 vs TV close 0.245; header volume 3.80m vs TV 4.76m) | 10.0pp gap, exceeds 5pp threshold. ASX per-company listing checked — **no trading halt notice found**; only announcement this week is the 9:35am contract win below. Header appears to be a lagged snapshot (lower bid/ask than live TV quote), not evidence of a halt. | idsId 03183384. Content read: binding ~A$1.3m contract (5th order from same repeat global-internet customer) for a modular Cable Landing Station, commissioning mid-2027. A$1.3m is modest against DXN's reported ~$30.8m backlog — **interpretation:** the headline-reaction size (+12.5% to +22.5% depending on source) looks large relative to deal size; may reflect repeat-customer/AI-datacentre thematic re-rating rather than the dollar value alone. Not independently verified against consensus. |

## Category C — traded value < $100k (10 rows; not liquid)

Examples (top 5 by traded value): ILA +19.7% TV=$88,916 · GAS +33.3% TV=$34,260 · LUX +18.5% TV=$20,599 · BLU +33.3% TV=$14,487 · SM1 +17.3% TV=$14,113. (Also: SKN −50.0% $11,000; M2M −25.0% $10,290; NX1 −36.4% $10,015; KYN +22.2% $5,705; RKB −50.0% $3,423.)

## Category D — count: 0

No rows had traded value ≥$100k with verified market cap <$5m this scan.

## Overlap evidence (window: W−45min 9:28am through 12:14pm last-retrieved row; price-sensitive only, 17 items; 48 non-price-sensitive items in window not individually assessed)

| Time | Ticker | Title | idsId | Grep result | Classification |
|---|---|---|---|---|---|
| 9:35am | DXN | Global Internet Customer Awards ~A$1.3m CLS Contract | 03183384 | No match in any 2026-12-30 report | **MISSED BY EARLIER REPORT** |
| 9:46am | SLF | Distribution Announcement December 2026 | 03183391 | `1015_sweep.md:13` (named in grouped list) | DEDUPLICATED |
| 9:48am | OZR | Distribution Announcement December 2026 | 03183396 | `1015_sweep.md:13` | DEDUPLICATED |
| 9:48am | SYI | Distribution Announcement December 2026 | 03183393 | `1015_sweep.md:13` | DEDUPLICATED |
| 9:54am | FSC | Distribution Announcement | 03183402 | `1015_sweep.md:13` | DEDUPLICATED |
| 9:54am | LEV | Distribution Announcement | 03183403 | `1015_sweep.md:13` | DEDUPLICATED |
| 9:55am | XX2 | Distribution Announcement | 03183405 | `1015_sweep.md:13` | DEDUPLICATED |
| 9:55am | WDI | Distribution Announcement December 2026 | 03183404 | `1015_sweep.md:13` | DEDUPLICATED |
| 9:56am | SER | Canobie Diamond Drill Program Results | 03183406 | `1015_sweep.md:18` (own row) | DEDUPLICATED — **content now read this run**: best intercept only 1m @ 1.25% Cu, 0.23g/t Au at Alcala; Charcoal Bore returned no significant Cu, best 2m @ 0.27g/t Au; MD quoted saying targets "did not return the widths and grades we were looking for." Narrow, low-grade — reads as a disappointing/non-material result despite neutral headline framing, resolving the prior report's "could not verify assay grades" flag. |
| 9:57am | E20 | Distribution Announcement December 2026 | 03183407 | `1015_sweep.md:13` | DEDUPLICATED |
| 9:59am | RQA | Distribution Announcement | 03183409 | `1015_sweep.md:13` | DEDUPLICATED |
| 10:07am | QMI | Distribution Announcement December 2026 | 03183413 | `1015_sweep.md:13` | DEDUPLICATED |
| 10:14am | BON | Distribution Announcement December 2026 | 03183415 | n/a (T>W) | NEW — content read: routine BOND ETF cash distribution, 27.3424 cpu. Not a catalyst. |
| 11:07am | TCA | TCAP – Estimated Distribution – December 2026 | 03183427 | n/a (T>W) | NEW — content read: routine TCAP ETF estimated distribution, 10.80 cpu. Not a catalyst. |
| 11:08am | NTI | Neurotech secures US patent protection for NTI164 | 03183428 | n/a (T>W) | NEW — content read: USPTO grant, US Patent 12,843,249, term to 30 Mar 2043 (NTI164, neuroinflammation method). IP-strengthening, no clinical/revenue event attached; materiality: incremental, protects existing asset rather than creating new near-term value. |
| 11:35am | NVX | Yorkville Funding Agreement | 03183435 | n/a (T>W) | NEW — see Category A row above. |
| 12:01pm | MEL | Extension of Loan Agreements | 03183440 | n/a (T>W) | NEW — content read: Glennon Small Companies loan maturities (Loan Note Deed, Convertible Loan Agreement, Bridging Facility) pushed from 30 Dec 2026 to 30 Jun 2027, same terms. Avoids near-term repayment/refinancing event; not a new-money or dilution event itself. |

## Non-ASX-native catalyst check

Repeated web search for US court/agency rulings affecting ASX-listed critical-minerals names. No new development beyond the already-reported 22 Dec Federal Court ruling (US1 Critical Minerals v Dateline Resources, 252 tenements) and the pending Ninth Circuit stay motion on the Colosseum injunction — both carried forward from earlier reports, not re-verified this run.

## Source coverage

| Source | Status | Detail |
|---|---|---|
| ASX todayAnns listing | OK | curl, 2 pulls (12:33pm, 12:39pm), 137 rows both times, 7:47am–12:14pm, no gap |
| ASX per-company listing | OK | DXN, HAS fetched; HAS returned "no announcements this search period" |
| ASX header API (market cap) | OK | NVX, DXN, HAS all resolved; DXN re-pulled to check staleness (unchanged) |
| ASX documents (pdfURL→PDF→pdftotext) | OK | 7 attempted, 7 downloaded (HTTP 200), 7 text-extracted (pdftotext exit 0), 7 used. Table: 03183384(DXN) 266,928B/5,521ch/used · 03183435(NVX) 95,589B/10,352ch/used · 03183428(NTI) 104,039B/7,111ch/used · 03183406(SER) 698,343B/30,114ch/used · 03183415(BON) 136,538B/11,284ch/used · 03183427(TCA) 123,446B/3,698ch/used · 03183440(MEL) 118,810B/1,593ch/used. Routine distribution notices for the other 10 price-sensitive overlap items (SLF/OZR/SYI/FSC/LEV/XX2/WDI/E20/RQA/QMI) were not individually re-fetched this run — deprioritised below the traded-value/price-sensitive cap given they were already identified by name in the prior report and are self-evident LIC/ETF distributions. |
| TradingView screener/news | OK | Both screens returned <40 rows (not truncated); news pulled for HAS, NVX, DXN |
| Web search (HAS catalyst, non-ASX-native) | OK | No dated Dec-30 result for HAS; no new court/agency item beyond 22 Dec |
| Company IR / mirrors | Not attempted | Not needed — all targeted documents resolved via ASX pdfURL |

Tools called outside Bash/Read/Write/Edit/Glob/Grep/WebFetch/WebSearch/ToolSearch and the TradingView read tools: none.
