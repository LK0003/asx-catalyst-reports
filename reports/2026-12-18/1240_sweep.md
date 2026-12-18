# ASX MIDDAY SWEEP — 18 December 2026, scan 12:40pm AEDT

Research/screening tool only — not financial advice. Nothing here recommends buying, selling, entering or shorting any security; presents evidenced research only.

**Previous report:** `reports/2026-12-18/1015_sweep.md`. Its stated window end W = **~10:15am AEDT** (title/text only gave an approximate scan time, not a to-the-minute cutoff — used as-is per instruction).
**Data timestamp:** TradingView screener queried ~12:33–12:34pm AEDT, `update_mode: "streaming"` on all rows. ASX listing fetched 12:34pm AEDT via Bash curl (HTTP 200, 564,893 bytes, 319 rows, most-recent 12:30pm, oldest 7:30am — appears complete to scan time, no pagination needed).
**TradingView relative volume — methodology unverified.** Not described as time-adjusted or a full-day ratio.
**Liquidity rule:** traded value (close × volume, A$) ≥ $100,000 AND market cap ≥ A$5m = CONFIRMED LIQUID (A). Market cap sourced from `asx.api.markitdigital.com/asx-research/1.0/companies/<ticker>/header`.

**Reconciliation:** Screener rows: gainers 11 + losers 6 = 17; A 0 + B 0 + C 15 + D 0 + E 2 = 17.

## Category A — CONFIRMED LIQUID
None this scan.

## Category B — CAP NOT VERIFIED
None this scan.

## Category E — DATA CONFLICT (not counted as confirmed movers)

| Ticker | Screener chg/vol | ASX header | Conflict | Catalyst | LISTING/CONTENT |
|---|---|---|---|---|---|
| **STV** (Swift TV) | +20.0%, vol 19,697,068, traded value A$118,182 | priceChange 0%, volume 0, mkt cap $8,730,252 | Header shows zero trading; no halt found in ASX per-company listing (period=W) for STV today — last announcement 17/12 9:34am ("Swift secures $11.7m order from Sodexo") | **UNEXPLAINED — RESEARCH REQUIRED.** No halt notice found; discrepancy between screener and ASX header not resolved this run. | LISTING: verified for 17/12 9:34am row (ASX per-company listing, this run). CONTENT: headline only (Reuters via TradingView news) |
| **AVE** (Avecho Biotech) | −22.2%, vol 15,563,026, traded value A$108,941 | priceChange 0%, volume 0, mkt cap $27,046,081 | Header zero volume consistent with confirmed Trading Halt | Trading halt lodged 17/12/2026 9:15am "at the request of AVE, pending the release of an announcement… regarding a capital raising." Halt lasts until normal trading Mon 21 Dec or earlier release. Dilutive-raise signal, negative for existing holders if pricing is below market. | LISTING: verified (ASX per-company listing, this run, row "17/12/2026 \| 9:15am \| Trading Halt"). CONTENT: **read** — `https://announcements.asx.com.au/asxpdf/20261217/pdf/077ycrsn2l4d03.pdf` (idsId 03179810), extracted text confirms reason quoted above |

## Category C — traded value < A$100k (count: 15; top 5 by traded value)
ORP $65,852 (+17.0%) · SP3 $64,986 (+50.0%) · RON $30,574 (+42.9%) · NGX $27,957 (+37.8%) · H3E $26,006 (−25.0%)
(Remaining 10: TMX, VRC, AXM, TRU, G88, MEL, AUR, FLX, KNO, PER — all < $100k traded value, not elaborated)

## Category D — traded value ≥ A$100k, verified cap < A$5m
None this scan (count: 0).

## Overlap evidence (price-sensitive announcements, 9:30am–12:30pm; W=10:15am, window start = W−45min = 9:30am)
148 rows retrieved in window; 34 price-sensitive (shown below); 114 non-price-sensitive, not individually assessed.

| Time | Ticker | Title | idsId | Grep result | Classification |
|---|---|---|---|---|---|
| 12:24pm | GHM | Notice of AGM/CDI Voting Instruction Form | 03180524 | T>W | NEW |
| 12:15pm | DXS | Portfolio valuation update | 03180520 | T>W | NEW — **read**: +0.1%/+$11.1m vs book, cap rate 5.99% vs 6.06% at 30 Jun; office −0.2%, industrial +0.9% |
| 10:30am | MEL | Entitlement Offer Results | 03180476 | T>W | NEW — **read**: only $279,896 cash raised (25.4m shares); 158.27m-share shortfall absorbed by partial underwriter + GSC $1m debt-for-equity conversion (no new cash) — weak take-up |
| 10:15am | RMY | Entitlement Offer Presentation | 03180463 | T=W (at-cutoff): 0935_full.md:150,221,241; 1015_sweep.md:18,42 — all re: "halt, reason not disclosed" | MISSED BY EARLIER REPORT (content not matched; downloaded/extracted, not used — duplicate of 03180462) |
| 10:15am | RMY | $2.25m Entitlement Offer and $1.0m Convertible Notes | 03180462 | T=W (at-cutoff): same refs as above | MISSED BY EARLIER REPORT — **read**: 1-for-3 non-renounceable at $0.01/sh, A$1.40m underwritten (HD Capital Partners $800k, others $600k), directors/substantial holder committed ~$851k; A$1.0m secured convertible notes, 12%, 24mo, converts at $0.01. This is RMY's halt reason — prior reports said "reason not disclosed" |
| 10:10am | NAG | Replacement Announcement - Analysis of ALKs ADD007 Drillhole | 03180457 | no match | MISSED BY EARLIER REPORT — **read**: NAG's own mathematical reanalysis of JV partner Alkane's (ASX:ALK) 9-Dec drill result (73.3m@2.7g/t Au) at Nagambie; concludes "Big West Pit could be very profitable, very long life." Speculative — third-party reinterpretation of already-disclosed Alkane data, not new NAG drilling |
| 10:09am | EMN | EMN Announces Equity Raising | 03180451 | 1015_sweep.md:17 | DEDUPLICATED |
| 10:08am | IFN | Merredin Energy Capacity Credit Agreement with Perth Energy | 03180448 | 1015_sweep.md:20 | DEDUPLICATED |
| 10:06am | ORE | Orezone Reports New High-Grade Drill Results at Bombore | 03180443 | 1015_sweep.md:15 | DEDUPLICATED |
| 10:05am | AXM | Significant Mineral Resource Growth at Commonwealth Project | 03180440 | 1015_sweep.md:13 | DEDUPLICATED |
| 10:04am | SP3 | Placement and Entitlement Offer | 03180437 | 1015_sweep.md:17 | DEDUPLICATED |
| 10:03am | HAR | Oversubscribed Placement to advance Lincoln Gold Project | 03180432 | 1015_sweep.md:14 | DEDUPLICATED |
| 10:02am | ORP | Exploration Target Defined at Oobagooma Prospect WA | 03180430 | 1015_sweep.md:20 (generic "cleansing-notice" lump) | MISSED BY EARLIER REPORT — content mischaracterized (exploration target ≠ cleansing notice) |
| 10:00am | EMD | Empax Secures $3.3M Placement as Dosing Activity Increases | 03180427 | 1015_sweep.md:20 (generic "cleansing-notice" lump) | MISSED BY EARLIER REPORT — content mischaracterized (capital raise ≠ cleansing notice) |
| 9:59am | AWJ | Share Purchase Plan Closes with Strong Support | 03180426 | 1015_sweep.md:20 (generic "cleansing-notice" lump) | MISSED BY EARLIER REPORT — content mischaracterized (SPP result ≠ cleansing notice) |
| 9:56am | VKA | Drilling Confirms Tungsten Mineralisation 500m From Linka | 03180421 | 1015_sweep.md:20 | DEDUPLICATED |
| 9:54am | PHO | US Government Awards US$5M to PhosCo | 03180418 | 1015_sweep.md:40 | DEDUPLICATED |
| 9:51am | KLI | 600m Step-Out Hole Intersects 125m of Massive Magnetite | 03180416 | 1015_sweep.md:16 | DEDUPLICATED |
| 9:46am | ADC | Drill Rig Mobilising to Mt Jackson Gold Project | 03180413 | 1015_sweep.md:20 | DEDUPLICATED |
| 9:45am | DWG | Trading Halt | 03180411 | 1015_sweep.md:18 | DEDUPLICATED |
| 9:44am | NIC | Operating Update | 03180409 | no match | MISSED BY EARLIER REPORT |
| 9:43am | ABR | Greg Hill Appointed as Managing Director | 03180408 | 1015_sweep.md:20 | DEDUPLICATED |
| 9:43am | VEN | Completion Of Share Purchase Plan | 03180407 | 1015_sweep.md:20 | DEDUPLICATED |
| 9:43am | ASN | Appointment of Director and Relocation of COO Position to US | 03180406 | no match | MISSED BY EARLIER REPORT |
| 9:40am | KCN | Kingsgate Advances Proposed ASX Listing of Nueva Esperanza | 03180404 | 1015_sweep.md:20 | DEDUPLICATED |
| 9:40am | SNG | Soil Sampling Extends Endeavour Shear Zone Targets | 03180403 | 1015_sweep.md:20 | DEDUPLICATED |
| 9:40am | ANX | US$50m Funding and Offtake Partner Selected for Whim Creek | 03180402 | 1015_sweep.md:11 | DEDUPLICATED |
| 9:40am | PGL | Issue of Tranche 1 Placement Shares and Update on SPP | 03180401 | 1015_sweep.md:20 | DEDUPLICATED |
| 9:39am | ANX | Strategic Consolidation of 100% Ownership of Whim Creek | 03180398 | 1015_sweep.md:11 | DEDUPLICATED |
| 9:38am | LRV | Modification 9 Approved for Dry Stack Tailings at Hillgrove | 03180396 | 1015_sweep.md:18,20,42 (all re: halt/"LRV-adjacent", not this topic) | MISSED BY EARLIER REPORT — content mischaracterized |
| 9:35am | AXP | Oklahoma Acquisition Completed - Field Work Underway | 03180394 | 1015_sweep.md:20 | DEDUPLICATED |
| 9:35am | AUG | Trading Halt | 03180393 | 1015_sweep.md:18 | DEDUPLICATED |
| 9:32am | DLI | Yinnetharra Drilling and High Grade Gold Rock Chips | 03180390 | no match | MISSED BY EARLIER REPORT |
| 9:30am | BRN | Section 249D Notice | 03180386 | no match | MISSED BY EARLIER REPORT |

## Non-ASX-native catalyst check
WebSearch (standard) for ASX critical-minerals US federal court/agency action dated today found no Dec-18-2026-dated ruling. Dateline Resources (DTR)/Colosseum Ninth Circuit matter: status unchanged from prior reports (carried forward from `reports/2026-12-18/1015_sweep.md`, not re-verified this run) — search results reference an earlier District Court stay denial without a confirmed date. No fresh ruling found.

## Source coverage

| Source | Status | Notes |
|---|---|---|
| ASX todayAnns listing | OK | HTTP 200, 564,893 bytes, 319 rows, 12:30pm–7:30am |
| ASX per-company listing (STV, AVE) | OK | HTTP 200 each |
| ASX header API (STV, AVE, +BHP as control) | OK | HTTP 200 each; BHP confirms API is live (vol 4,573,074, +1.42%) |
| ASX documents | OK | Downloaded: 6/6 (HTTP 200). Text extracted: 6/6 (pdftotext exit 0, all non-empty). Used as basis of a "read" label: 5 (03180462 RMY, 03180476 MEL, 03180457 NAG, 03180520 DXS, 03179810 AVE). 03180463 (RMY presentation) downloaded + extracted, not read/used — duplicate info. |
| TradingView screener | OK | 2 calls, 11 + 17(→6) rows within limit, no truncation |
| TradingView news (STV, AVE) | OK | Headlines only (paywalled Reuters bodies) |
| Company IR / mirrors | Not accessed | Not required — ASX primary source sufficient for all items this run |
| WebSearch | OK | 1 query, non-ASX-native catalyst check |

No tools were called outside Bash/Read/Write/Edit/Glob/Grep/WebFetch/WebSearch/ToolSearch and the TradingView read tools (run-screener, get-symbol-data, get-ohlcv, get-news): none.
