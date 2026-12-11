# ASX CATALYST SWEEP — 11 December 2026, ~12:50pm AEDT (Melbourne)

**Research/screening tool, not financial advice.** Nothing here is a recommendation to buy, sell, enter or short — evidence is presented for the reader to evaluate.

- **Previous report:** `reports/2026-12-11/1019_sweep.md`. Its window only stated a scan time (~10:19am), not an explicit window-end-to-the-minute, so **W = 10:19am** is used here with that caveat.
- **TradingView screener data timestamp:** query run 12:46pm AEDT; every returned row carried `update_mode: "streaming"` (live, not delayed/EOD).
- **TradingView relative volume** (`relative_volume_10d_calc`) — methodology unverified; not described as time-adjusted or as over/understating intraday volume.
- **Liquidity rule:** traded value (close×volume) ≥ A$100,000 **and** market cap ≥ A$5m.
- **Reconciliation:** Screener rows: gainers 16 + losers 11 = 27; A 5 + B 0 + C 19 + D 0 + E 3 = 27.
- **ASX today's listing:** retrieved via Bash curl (HTTP 200, 481,941 bytes, 273 rows, 7:30am–12:40pm, no pagination markers found → treated as the complete list to the scan time).

## Category A — Confirmed liquid movers

| Ticker | Company | Chg | Relvol (unverified) | Traded value | Mkt cap (ASX header API) | Verified catalyst | Listing time | LISTING/CONTENT | Key risk |
|---|---|---|---|---|---|---|---|---|---|
| **INA** | Ingenia Communities | −23.29% | 3.04 | A$53,022,191 | $1,785,214,696 | AVID confirmed in writing it will **not** submit a binding offer for INA before 15 Dec (deadline tied to INA's superior-proposal termination right, which expires at the Peet scheme 2nd court hearing, 15 Dec 10:15am Perth time). INA separately disclosed and **declined to engage on** a non-binding $1.093bn offer from Discovery Parks for the Ingenia Holidays business. Peet (PPC) confirmed a key scheme condition precedent (cl 3.1(m)) satisfied. Corroborated by Reuters/DJ Newswires headlines "Ingenia's Shares Tumble After Final Suitor Exits" and Barrenjoey cutting PT 18% to A$4.40 (TradingView news, not independently re-verified). | 10/12 4:08pm (INA doc) & 10/12 12:08pm (PPC doc) | LISTING verified (seen in INA & PPC per-company listings retrieved this run, both dated 10 Dec) / CONTENT read — https://announcements.asx.com.au/asxpdf/20261210/pdf/077q0ng25m1hjq.pdf and .../077pqj39tkb490.pdf | Scheme completion/2nd court hearing (15 Dec) still pending |
| **MKR** | Manuka Resources | −27.66% | 4.16 | A$376,334 | $84,540,438 | $5.9m placement (163.89M new shares) to fund de-slime circuit at Wonawinta; commissioning now pushed to Mar/Apr 2027; $360k related-party debt repaid in shares. Dilutive. | 10:40am (today, NEW) | LISTING verified (today's listing) / CONTENT read — https://announcements.asx.com.au/asxpdf/20261211/pdf/077r1d86tq7lfj.pdf | Further dilution; delayed production ramp |
| **HZR** | Hazer Group | +17.65% | 5.75 | A$307,125 | $68,412,810 | M Resources named **preferred bidder** for Whyalla Steelworks (confirmed by PM/SA Premier government statement, not just a company claim); separately, $7.3m placement anchored by M Resources funds Hazer's Kwinana facility to FID (targeted 1H2028); in-principle graphite offtake with Generation Steel at $400/t. | 9:59am (dedup, see overlap table) | LISTING verified / CONTENT read — https://announcements.asx.com.au/asxpdf/20261211/pdf/077qyn927tycf8.pdf, .../077qyqdq4ypv9j.pdf | Whyalla deal "subject to further transaction steps," not binding on Hazer; placement dilution |
| **AVM** | Advance Metals | −21.62% | 7.03 | A$157,093 | $18,749,611 | $4.0m 2-tranche placement + $0.5m SPP at $0.030/share (2.4% discount to 15-day VWAP), following 9 Dec maiden JORC resource at Gavilanes. **Carried forward from `0935_full.md:142/159`** (flagged "Not verified" there) — terms now read for the first time this run. | 9:16am (today, outside this run's 9:34am–now overlap window) | LISTING verified (today's listing) / CONTENT read — https://announcements.asx.com.au/asxpdf/20261211/pdf/077qt64szv9lqb.pdf | Repeat small-tranche raiser (pattern of $1.5m/$2.55m/$13m raises per 0935 report) — ongoing cash-burn signal |
| **ZEU** | Zeus Resources | −20.00% | 3.29 | A$136,579 | $11,278,078 | ZDD-01 intersected 19.3m **visual** chalcopyrite zone at Diaguili; copper only confirmed by qualitative portable-XRF spot readings, **no assay grades**; lab assays pending, results expected within ~8 weeks. | 9:55am (dedup, see overlap table) | LISTING verified / CONTENT read — https://announcements.asx.com.au/asxpdf/20261211/pdf/077qy4p59v0nj8.pdf | Despite positive-sounding headline, no quantified grade — move reads as sell-the-news; assays pending could swing either way |

## Category B — Cap not verified
None this scan (every row with traded value ≥A$100k returned a market cap from the ASX header API).

## Category E — Data conflicts (never counted as confirmed movers)

| Ticker | Chg (screener) | Traded value | ASX header | Conflict / explanation |
|---|---|---|---|---|
| **AR9** | +22.22%, relvol 4.96 | A$421,281 | volume 0, change 0%, priceLast 0.11 | Confirmed via per-company listing + trading-halt letter text (read this run): AR9 has been in a trading halt since **10 Dec 9:15am**, pending a capital-raising announcement, with no resolving announcement found this week. Screener figures are stale pre-halt prices, not a live move. |
| **1CG** | +16.67%, relvol 11.51 | A$126,973 | volume 0, change 0% | Checked per-company listing (trailing week): **no halt notice, no announcements at all** this week. Cause of the 0-volume/0-change reading **not verified** — possibly ASX header API staleness, not a halt. |
| **DWG** | +16.67%, relvol 4.71 | A$102,853 | volume 0, change 0% | Same check as 1CG: no halt notice, no announcements this week in the per-company listing. Cause **not verified**. |

## Categories C and D

- **C (traded value < A$100k): 19 rows.** Top 5 by traded value: ADR −25.71% (A$54,400), CVB +17.65% (A$29,280), IVG +29.63% (A$28,550), ALB +16.67% (A$27,051), CMO +20.00% (A$23,941).
- **D (verified market cap < A$5m): 0 rows.**

## Overlap evidence table (W=10:19am minus 45min = 9:34am, through 12:50pm scan)

One row per price-sensitive announcement; non-price-sensitive announcements in this window (89 of 117 total rows) are not individually assessed.

| Time | Ticker | idsId | Title | Grep result | Classification |
|---|---|---|---|---|---|
| 9:38am | ANX | 03177761 | Mons Cupri NW Follow-Up Drilling Results | `1019_sweep.md:26` | DEDUPLICATED |
| 9:40am | NUZ | 03177762 | Completion of Share Purchase Plan | `1019_sweep.md:25` | DEDUPLICATED |
| 9:48am | CAY | 03177769 | Reinstatement to Quotation | `1019_sweep.md:21` | DEDUPLICATED |
| 9:50am | SPA | 03177771 | Trading Halt | `1019_sweep.md:23` | DEDUPLICATED |
| **9:50am** | **RDN/ANX** | **03177772** | **Anax Launches Pilbara Consolidation with Mt Sholl Option** | no match (0935_full.md:114 covers a *different*, 8:24am option announcement; 1019_sweep.md:26 explicitly distinguishes its own ANX row from "the Mt Sholl/Raiden option story already in the full report") | **MISSED BY EARLIER REPORT** — read this run: 3-month exclusive option, Anax to acquire 80% of Mt Sholl Cu-Ni-PGE project from Raiden, $50k option fee + $2.7m further consideration, JORC 23.4Mt @0.36%Ni/0.40%Cu/0.31g/t 3E |
| 9:53am | ADR | 03177776 | Completion of Placement and Institutional Entitlement Offer | `1019_sweep.md:24` | DEDUPLICATED |
| 9:53am | SLB | 03177777 | Stelar Raises $3.6M to advance Hill of Leaders Project | `1019_sweep.md:28` | DEDUPLICATED |
| 9:53am | CAF | 03177778 | Board Changes | `1019_sweep.md:28` | DEDUPLICATED |
| 9:54am | G11 | 03177781 | Gold Drill Targets Identified at Little Owen Prospect | `1019_sweep.md:28` | DEDUPLICATED |
| 9:54am | BML | 03177784 | Pause in Trading | `1019_sweep.md:23` | DEDUPLICATED |
| 9:55am | ZEU | 03177786 | Drilling intercepts visual chalcopyrite within sulphide zone | `1019_sweep.md:22` | DEDUPLICATED |
| 9:59am | HZR | 03177793 | M Resources Selected as Preferred Whyalla Bidder | `1019_sweep.md:20` | DEDUPLICATED |
| 9:59am | HZR | 03177794 | $7.3M Placement to Develop First Commercial Hazer Facility | `1019_sweep.md:20` | DEDUPLICATED |
| 9:59am | HZR | 03177795 | Investor Presentation | `1019_sweep.md:20` | DEDUPLICATED |
| 10:00am | BML | 03177798 | Trading Halt | `1019_sweep.md:23` | DEDUPLICATED |
| 10:02am | AGR | 03177800 | Strong Progress with Second Phosphate Project at Lucena | `1019_sweep.md:28` | DEDUPLICATED |
| 10:03am | SX2 | 03177801 | Pause in trading | `1019_sweep.md:23` | DEDUPLICATED |
| 10:05am | LOT | 03177802 | Lotus (Africa) Board Appointment & Shipments Update | `1019_sweep.md:28` | DEDUPLICATED |
| 10:05am | CEL | 03177803 | Challenger Closes US$12.3M Tranche 2 Convertible Debentures | `1019_sweep.md:27` | DEDUPLICATED |
| 10:08am | SX2 | 03177807 | Trading Halt | `1019_sweep.md:23` | DEDUPLICATED |
| 10:10am | GSN | 03177808 | Edinburgh Park Exploration Update | `1019_sweep.md:28` | DEDUPLICATED |
| 10:16am | HAV | 03177812 | PACE Co-funding for Deep Well and Birksgate Copper Targets | `1019_sweep.md:28` | DEDUPLICATED |
| 10:40am | MKR | 03177829 | $A5.90 Million Capital Raising Undertaken | n/a (T>W) | NEW — read, see Category A |
| 11:00am | TTM | 03177837 | Corporate and Board Update | n/a (T>W) | NEW — read this run: non-binding Lingbao Gold takeover proposal (A$0.90 cash or A$1.10 scrip/share, received 29 Oct) has been **paused**, not progressing to a binding deal, "due to recent volatility in the gold price"; TTM remains suspended pending a dilutive capital raising; new NED appointed. Negative-leaning: takeover-premium optionality deflating, similar dynamic to INA. Not in screener (suspended, no live price) |
| 11:18am | AUC | 03177842 | Scheme Implementation | n/a (T>W) | NEW — read this run: routine completion of an already shareholder- and court-approved OceanaGold scheme; fully expected/priced-in, not a fresh catalyst |
| 11:36am | MML | 03177850 | Extension of Entitlement Offer Closing Date | n/a (T>W) | NEW — read this run: procedural timetable extension only, to allow shareholders time to digest separate TEMAS/Barossa transactions; low materiality on its own |
| 11:46am | CQR | 03177853 | Dividend/Distribution - CQR | n/a (T>W) | NEW — routine REIT distribution notice, not individually chased further |

## Non-ASX-native catalyst check
Web search run for Dateline Resources (DTR) Ninth Circuit Colosseum stay motion (flagged pending in `0935_full.md`): **no ruling found**, stay motion still described as pending before a three-judge panel; DTR's 4 Dec 9.09% fall was not tied to a court decision by any source checked. Carried forward, not re-verified beyond this search.

## Source coverage

| Source | Status | Detail |
|---|---|---|
| ASX todayAnns listing | OK | curl, HTTP 200, 273 rows, 7:30am–12:40pm, no truncation found |
| ASX per-company listings | OK | 9 tickers queried (INA, AVM, MKR, ZEU, HZR, AR9, CAY, 1CG, DWG), all HTTP 200 |
| ASX header API (market cap) | OK | 8 tickers queried, all HTTP 200 |
| ASX documents | OK | 13 downloaded (200/13), 13 text-extracted (pdftotext exit 0, 13/13), 13 used |
| TradingView screener | OK | 2 calls (gainers 16 rows, losers 11 rows), neither truncated at limit 40 |
| TradingView news | OK | 5 symbols queried (INA, MKR, HZR, AVM, ZEU), corroborating headlines found for INA, MKR, HZR, AVM |
| Web search (non-ASX-native) | OK | 1 query (DTR/Ninth Circuit), no ruling found |

**Document table** (idsId | ticker | pdfURL | HTTP | bytes | extracted chars | used):
| idsId | Ticker | HTTP | Bytes | Extracted chars | Used |
|---|---|---|---|---|---|
| 03177480 | INA | 200 | 205,787 | 5,932 | Y |
| 03177371 | PPC | 200 | 144,570 | 2,958 | Y |
| 03177793 | HZR | 200 | 362,848 | 7,714 | Y |
| 03177794 | HZR | 200 | 717,455 | 23,286 | Y |
| 03177829 | MKR | 200 | 214,118 | 7,370 | Y |
| 03177786 | ZEU | 200 | 1,267,978 | 40,265 | Y |
| 03177732 | AVM | 200 | 262,436 | 16,727 | Y |
| 03177243 | AR9 | 200 | 250,769 | 2,529 | Y |
| 03177772 | RDN/ANX | 200 | 1,357,853 | 130,339 | Y |
| 03177842 | AUC | 200 | 282,448 | 2,928 | Y |
| 03177769 | CAY | 200 | 80,005 | 738 | Y (confirms procedure only, no completion figures) |
| 03177850 | MML | 200 | 239,189 | 5,040 | Y |
| 03177837 | TTM | 200 | 387,855 | 14,262 | Y |

No gaps requiring a mirror/IR fallback this scan — all primary ASX documents retrieved successfully.

Tools called outside Bash/Read/Write/Edit/Glob/Grep/WebFetch/WebSearch/ToolSearch and the TradingView read tools (run-screener, get-screener-columns, get-symbol-data-batch, get-news, get-news-story, search-symbols): none.
