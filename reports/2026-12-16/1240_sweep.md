# ASX MIDDAY SWEEP

**Date:** Wednesday, 16 December 2026 | **Scan time:** 12:40pm AEDT (Melbourne), listing fetched ~12:33pm
**Previous report:** `reports/2026-12-16/1015_sweep.md`, stated window end W = 10:10am AEDT (its "Coverage window" field; note it used "~" — not stated to the exact minute in that report)
**Data timestamp:** TradingView screener queried ~12:36pm AEDT; `update_mode: streaming` on all rows
**Relative volume:** TradingView relative volume — methodology unverified (not time-adjusted, not a confirmed full-day ratio — no inference made)
**Liquidity rule:** traded value ≥ A$100,000 AND market cap ≥ A$5m
**ASX listing:** 349 rows retrieved via `curl` from `todayAnns.do`, HTTP 200, 621,192 bytes; first (most recent) row 12:30pm, last (oldest) row 7:30am — listing appears complete for the day so far, not truncated.

**Research/screening tool only — not financial advice. Nothing below is a recommendation to buy, sell, enter or short any security.**

---

## Reconciliation
Screener rows: gainers 9 + losers 10 = 19; A 4 + B 0 + C 15 + D 0 + E 0 = 19.

## Category A — CONFIRMED LIQUID movers

| Ticker | Company | Chg | Rel.vol (TV, unverified) | Traded value | Mkt cap (ASX header) | Catalyst | Listing time | LISTING/CONTENT | Key risk |
|---|---|---|---|---|---|---|---|---|---|
| CUV | Clinuvel Pharmaceuticals | −34.86%(screener)/−34.98%(header) | 7.89 | A$6,227,195 | A$420.05m | **Verified, negative.** CUV105 (SCENESSE+NB-UVB) Phase III vitiligo study: "no statistically significant difference" vs NB-UVB alone on T-VASI/F-VASI at day 140/224. Board decision on program deferred to Jan 2027 pending independent review. | 9:24am | LISTING verified (today's feed); CONTENT read — PDF `announcements.asx.com.au/asxpdf/20261216/pdf/077x0bypw0fgvv.pdf` (idsId 03179338) | Primary efficacy miss on a non-registration trial; program continuation itself now uncertain pending Jan 2027 board decision |
| IVZ | Invictus Energy | −61.76%(screener)/−60.29%(header) | 4.61 | A$905,259 | A$66.84m | **Verified, negative.** Musuma-1 well (Cabora Bassa, Zimbabwe) to 1,166m: "did not encounter significant moveable hydrocarbons" in primary Dande Formation target; well plugged and abandoned. Residual-gas indications only in secondary Forest Formation. | 9:22am | LISTING verified; CONTENT read — PDF `.../077wzqkj52nj70.pdf` (idsId 03179329) | Dry hole on flagship exploration well; company reverting focus to existing Mukuyu Gas Field |
| CTM | Centaurus Metals | −17.86%(screener)/−17.86%(header, exact match) | 2.72 | A$521,631 | A$184.29m | **Verified, negative.** Jaguar Nickel Sulphide Project (Brazil): company has deferred completing the development funding package, citing equity-market conditions and unacceptable dilution; first production now pushed to H1 2030 (from earlier timeline); Glencore/CNGR sunset-date extension talks ongoing. Cash A$42m. | 10:01am | LISTING verified; CONTENT read — PDF `.../077x57mjs0w51q.pdf` (idsId 03179406) | FID/funding timeline slip is a real delay, not just caution language — production pushed out materially |
| PVT | Pivotal Metals | −33.33%(screener)/−33.33%(header, exact match) | 9.05 | A$11.84m | **UNEXPLAINED — RESEARCH REQUIRED.** No PVT row in today's ASX feed (349 rows checked) and none in its own per-company listing for 10–16 Dec. `get-news` (7 headlines) returns nothing dated today — most recent is a 2025 placement story. | n/a | LISTING: no matching announcement found in the retrieved listing (349 rows, 7:30am–12:30pm); CONTENT: not accessed (no document exists to fetch) | Move is unexplained by any ASX or news source found this run; could be a delayed market reaction to older news, a halt-adjacent liquidity gap, or an error — flag for re-check |

## Category B — CAP NOT VERIFIED
None. All 4 liquid-eligible rows had market cap obtained from the ASX header API.

## Category E — DATA CONFLICT
None. All 4 rows' screener change vs ASX-header change differed by <5 percentage points and header volume was non-zero.

## Category C — traded value < A$100,000 (15 rows; market cap not needed)
Top 5 by traded value (descending): ASV +20.00%, A$74,433 · RGL +16.67%, A$50,489 · IMC +23.26%, A$30,361 · ADR −26.42%, A$28,383 · NGX +37.76%, A$27,957.
(Full set of 15: ASV, RGL, IMC, ADR, NGX, RRR, TMX, RMY, EQX, STV, G88, SPX, EMU, AUR, KFM.)

## Category D — traded value ≥ A$100,000 but verified market cap < A$5m
None.

---

## Overlap evidence table (W − 45min = 9:25am through 12:40pm; price-sensitive items only; 31 rows, all T ≤ W=10:10am, so none are "NEW")

| Ticker | Listing time | Title | idsId | Grep result | Classification |
|---|---|---|---|---|---|
| TAT | 9:26am | $2.15m placement funds aggressive exploration in 2027 | 03179344 | `0935_full.md:164` | DEDUPLICATED |
| KRR | 9:28am | Mindoolah Phase 2 Drilling Defines Priority Targets | 03179352 | `0935_full.md:186` (grouped) | DEDUPLICATED |
| NHE | 9:28am | Entitlement Issue Prospectus | 03179347 | `0935_full.md:158` | DEDUPLICATED |
| M2M | 9:29am | Funding Secured to Advance Calypso Drilling | 03179353 | `0935_full.md:166` | DEDUPLICATED |
| IOV | 9:30am | Launch of US Commercialisation | 03179356 | no match | **MISSED BY EARLIER REPORT** — CONTENT read (PDF `.../077x1m62qtpk94.pdf`): ION Video Ltd — Falls Bridge Energy LLC (1GW US data-centre) to run a fully-funded commercial trial of ION tech; partnership with The Livingston Group (DC lobbying firm); AWS-adjacent AACC Pacific NW tie-in. No binding revenue terms yet. |
| NYM | 9:31am | Narryer completes acquisition of Redhill Copper Project | 03179360 | `0935_full.md:97` | DEDUPLICATED |
| AEL | 9:33am | Capital expenditure guidance improved | 03179365 | `0935_full.md:144` | DEDUPLICATED |
| ODE | 9:34am | Strong Soil Anomalies Highlight Major Ag-Pb-Zn Potential | 03179367 | `0935_full.md:186` (grouped) | DEDUPLICATED |
| UNT | 9:35am | Notice of Annual General Meeting/Proxy Form | 03179369 | no match | **MISSED BY EARLIER REPORT** — CONTENT read (PDF `.../077x2jrrp4cxwg.pdf`): Unith Ltd AGM bundles resolutions for placement options, 10% placement capacity, future capital-raising approval, LR7.1/7.1A placement ratification and a share consolidation — governance/dilution-approval package, not a new capital event |
| GNM | 9:36am | Douglas Creek Drill Target and High-Grade Copper Prospects | 03179373 | `1015_sweep.md:35` (grouped) | DEDUPLICATED |
| CAV | 9:39am | Aircore drilling identifies two new gold zones at Kookynie | 03179378 | `1015_sweep.md:35` (grouped) | DEDUPLICATED |
| PRB | 9:41am | First-pass drilling expands gold footprint at Brians Mill | 03179379 | `1015_sweep.md:35` (grouped) | DEDUPLICATED |
| AM3 | 9:43am | Entitlement Issue Prospectus | 03179381 | `1015_sweep.md:32` | DEDUPLICATED |
| SMX | 9:44am | Initial Grade Control Drilling Results at Zelica | 03179385 | `1015_sweep.md:35` (grouped) | DEDUPLICATED |
| KKO | 9:44am | Early Gas Production Permit Application Lodged | 03179384 | `1015_sweep.md:35` (grouped) | DEDUPLICATED |
| SNT | 9:44am | Syntara stops development of SNT-9465 for skin scarring | 03179383 | `1015_sweep.md:26` | DEDUPLICATED |
| AEU | 9:46am | High-grade drilling demonstrates continuity at Chisebuka | 03179386 | `1015_sweep.md:35` (grouped) | DEDUPLICATED |
| OVT | 9:47am | OVT iSentric signs three MoUs with Tajikistan government | 03179388 | `1015_sweep.md:33` (grouped) | DEDUPLICATED |
| CVV | 9:47am | Managing Director Transition | 03179387 | no match | **MISSED BY EARLIER REPORT** — CONTENT read (PDF `.../077x3v8fb90wq5.pdf`): Caravel Minerals — MD Don Hyma steps down 1 Jan 2027 after delivering the Caravel Copper DFS (30 Nov 2026); Executive Director Alasdair Cooke acts as interim MD; board searching for a funding-focused CEO. Framed as planned succession, not a sudden departure. |
| NGX | 9:48am | Exploration Work Commences at the Erongo Gold Project | 03179389 | `1015_sweep.md:35` (grouped) | DEDUPLICATED (NGX also a Category-C screener gainer, +37.76%, TV only A$27,957 — below liquidity threshold) |
| MRZ | 9:49am | MRZ Signs Non-Binding LOI for Rare Earth Offtake | 03179391 | `1015_sweep.md:33` (grouped) | DEDUPLICATED |
| INI | 9:52am | INIF – Estimated Distribution – December 2026 | 03179392 | no match | **MISSED BY EARLIER REPORT** — CONTENT read: InvestSMART Australian Equity Income Fund (INIF), routine est. distribution $0.03515/unit, half-year to 31 Dec 2026. Routine, immaterial. |
| VEA | 9:53am | Geelong Refining Margin and Update on Fuel Supply Agreement | 03179395 | `1015_sweep.md:29` | DEDUPLICATED — CONTENT now read (PDF `.../077x4flpvqryhk.pdf`): Nov GRM US$10.9/bbl, down US$11.3/bbl MoM; Dec GRM "expected to contribute to a reported Energy & Infrastructure EBITDA loss for 4Q26"; Vitol has elected to exercise its 5-year FSA renewal option (subject to LR10.1 shareholder approval). VEA's intraday change is −15.5% to −15.7% (TradingView/header) but relative_volume_10d_calc = 1.85 — below the 2.0 screener filter, so it correctly did not appear in Category A/the gainers/losers screener pull. |
| IIG | 9:53am | IIGF – Estimated Distribution – December 2026 | 03179394 | no match | **MISSED BY EARLIER REPORT** — CONTENT read: InvestSMART Equity Growth Fund (IIGF), nil distribution, half-year to 31 Dec 2026. Routine, immaterial. |
| EMN | 9:53am | Pause in Trading | 03179393 | `1015_sweep.md:27` (same row covers 9:53 pause → 10:03 halt) | DEDUPLICATED |
| INE | 9:54am | INES – Estimated Distribution – December 2026 | 03179396 | no match | **MISSED BY EARLIER REPORT** — CONTENT read: InvestSMART Ethical Share Fund (INES), nil distribution, half-year to 31 Dec 2026. Routine, immaterial. |
| CXU | 9:58am | CXU adds 18.5Mlbs eU3O8 at Yanrey – a 33% increase | 03179401 | `1015_sweep.md:28` | DEDUPLICATED |
| AXE | 9:59am | Archer awarded $3.05M Industry Growth Program Grant | 03179403 | `1015_sweep.md:31` | DEDUPLICATED |
| CTM | 10:01am | Jaguar Project Funding and Strategic Update | 03179406 | `1015_sweep.md:30` | DEDUPLICATED — prior report had headline-only ("not verified beyond headline"); CONTENT now read, see Category A table above |
| RGS | 10:01am | Ramsay Santé launches a share buyback program | 03179405 | no match | **MISSED BY EARLIER REPORT** — CONTENT read (PDF `.../077x55c06pjl51.pdf`): buyback of up to 1,600,000 CDIs, max €4m, to fund employee long-term-incentive plan deliveries (16 Dec 2026–30 Apr 2027); not a capital-return signal. Also increased resources to its liquidity agreement. Low materiality. |
| EMN | 10:03am | Trading Halt | 03179409 | `1015_sweep.md:27` (same row) | DEDUPLICATED — CONTENT now read (PDF `.../077x5gdz3v0wjn.pdf`): halt confirmed requested "in connection with a proposed material capital raising... institutional placement and a share [purchase plan, text cut off]." Halt until earlier of Fri 18 Dec open or announcement release. Resolves the "unresolved" flag in `1015_sweep.md:27`. |

Non-price-sensitive announcements in the same window: not individually assessed (count not separately tallied in this pass; the 31 rows above are the full price-sensitive set for 9:25am–12:40pm).

## Price queries / halt letters read this run
EMN halt letter (idsId 03179409) read in full per ladder step 3 — confirms reason (capital raising) and resolves prior "unresolved" status; no separate underlying announcement to cross-check since the halt *is* the response to the pending raise, not a reaction to media speculation.

## Non-ASX-native catalyst check (US court/agency actions)
**DTR (Dateline Resources):** Web search found no Ninth Circuit ruling on the Colosseum preliminary-injunction stay as of this scan; most recent indexed coverage is early November 2026. Status unchanged — injunction remains in place pending the stay decision. Standing watch, no update.
**NTU (Northern Minerals):** Web search found no newly-dated December Federal Court outcome beyond the previously-flagged 8 Dec report of action against four non-compliant investors (Treasurer Chalmers). No hearing/ruling confirmed this run. Standing watch, no update.

---

## Source coverage

| Source | Status | Detail |
|---|---|---|
| ASX todayAnns listing | OK | `curl`, HTTP 200, 349 rows, 7:30am–12:30pm, not truncated |
| ASX per-company listing (CUV/IVZ/CTM/PVT/EMN) | OK | All HTTP 200; PVT returned 0 rows (confirms no announcement) |
| ASX header API (market cap) | OK | 4/4 lookups succeeded (CUV, IVZ, CTM, PVT) |
| ASX documents (PDF) | OK | 13 attempted, 13 downloaded, 13 text-extracted, 13 used — see table below |
| TradingView screener | OK | 2 calls (gainers/losers), no truncation (9 and 10 rows vs 40 cap) |
| TradingView get-symbol-data/batch | OK | VEA, IOV, UNT, CVV, EMN spot checks |
| TradingView get-news | OK | PVT (7 headlines, none dated today) |
| Web search (non-ASX-native) | OK | DTR, NTU — no new rulings found |

### Documents attempted (idsId | ticker | HTTP | bytes | extracted chars | used?)
| idsId | Ticker | HTTP | Bytes | Extracted chars | Used? |
|---|---|---|---|---|---|
| 03179338 | CUV | 200 | 150,092 | 16,348 | Yes |
| 03179329 | IVZ | 200 | 729,193 | 14,184 | Yes |
| 03179357 | IVZ | 200 | 17,761 | 13,250 | Yes (context only — routine settlement-timing update, not primary cause) |
| 03179406 | CTM | 200 | 657,374 | 14,545 | Yes |
| 03179409 | EMN | 200 | 236,793 | 3,070 | Yes |
| 03179356 | IOV | 200 | 136,597 | 26,146 | Yes |
| 03179369 | UNT | 200 | 414,870 | 128,718 | Yes |
| 03179387 | CVV | 200 | 182,361 | 5,307 | Yes |
| 03179392 | INI | 200 | 213,275 | 2,714 | Yes |
| 03179394 | IIG | 200 | 206,799 | 2,290 | Yes |
| 03179396 | INE | 200 | 204,707 | 2,453 | Yes |
| 03179395 | VEA | 200 | 161,614 | 6,818 | Yes |
| 03179405 | RGS | 200 | 290,818 | 5,050 | Yes |

Gaps: no gap in listing coverage. PVT's move remains unexplained despite exhausting the ladder (ASX today/per-company listing, news) — genuinely "sources worked, nothing found," not a source failure.

---

Tools called outside Bash/Read/Write/Edit/Glob/Grep/WebFetch/WebSearch/ToolSearch and the permitted TradingView read tools (`run-screener`, `get-symbol-data`, `get-symbol-data-batch`, `get-news`): none.
