# ASX Sweep — 4 December 2026, scan 12:50pm AEDT

Research/screening tool, not financial advice. No recommendations to buy/sell/enter/short.

Previous report: `reports/2026-12-04/1015_sweep.md`, actual window end W = 10:15am (report states only an approximate "~10:15am" scan/cutoff time; no exact minute given, so 10:15am is used as stated).
Data timestamp: screener queried ~12:46pm AEDT 4 Dec 2026, all rows `update_mode: "streaming"`.
TradingView relative volume = "TradingView relative volume — methodology unverified."
Liquidity rule: traded value ≥ A$100,000 AND market cap ≥ A$5m.
Reconciliation: Screener rows: gainers 13 + losers 5 = 18; A 5 + B 0 + C 12 + D 0 + E 1 = 18.

## Category A — Confirmed liquid movers

| Ticker | Company | Chg | Rel.vol (unverified) | Traded value | Mkt cap (ASX header) | Catalyst | Listing time | LISTING/CONTENT | Key risk |
|---|---|---|---|---|---|---|---|---|---|
| MMA | Maronan Metals | +55.6% | 36.6x | A$5.91m | $147.5m | **Verified**: unconditional all-cash takeover A$0.63/sh from Kinterra (via Isa Resources Pty Ltd), 56% premium to 1 Dec close, best-and-final absent rival bid; implied equity value ~A$243m, Board recommends subject to IE | 9:28am (03174976); related Bidder's Statement 9:35am (03174996) | LISTING verified; CONTENT read — pdfURL .../077gfbrbkrkb14.pdf | Best-and-final caps upside absent rival bid; IE opinion pending |
| SEN | Senetas Corp | +30.4%* | 6.1x | A$0.23m | $38.1m | **Verified but soft**: response to NSA/Anthropic/OpenAI post-quantum commentary; says existing encryptors already support PQC, US certification "in progress." No new contract/revenue — reassurance, not a deal | 9:30am (03174984) | LISTING verified; CONTENT read — pdfURL .../077gfx22n6x10x.pdf | Rally may be theme/sympathy-driven, not fundamentals |
| SMM | Somerset Minerals | +25.0% | 21.5x | A$0.35m | $7.06m | **UNEXPLAINED — RESEARCH REQUIRED**. No row in today's feed or company's last-week listing (latest: 3 Dec 5:30pm, non-PS). Most recent news (trading-halt request, Reuters/TradingView) dated 19 Nov — stale | n/a | LISTING: no match (400 rows, 7:30am–12:38pm); CONTENT: not accessed | Thin 0.5c micro-cap; no identified driver |
| AR9 | archTIS | +15.8% | 3.8x | A$0.12m | $36.8m | **UNEXPLAINED — RESEARCH REQUIRED**. No row today; listing shows only a 3 Dec non-PS notice. Latest news (A$217k US defence contract) dated 11 Nov — stale | n/a | LISTING: no match; CONTENT: not accessed | Possible residual Nov momentum, not a fresh catalyst |
| TER | TerraCom | +18.2%* | 2.3x | A$0.11m | $40.1m | **UNEXPLAINED — RESEARCH REQUIRED**. No row today or in weekly listing (latest: 1 Dec non-PS). Latest news (director appointment) dated 27 Nov — stale | n/a | LISTING: no match; CONTENT: not accessed | Thin coal-sector name; no fresh verified driver |

\*Screener figure; TER's 4.5pp gap to ASX header (18.2% vs 13.6%) is inside the 5pp tolerance, not flagged as conflict (see Category E for AXE, which exceeds it).

## Category B — Cap not verified
None (every row with traded value ≥A$100k returned a market cap from the ASX header API).

## Category E — Data conflict

| Ticker | Chg (screener) | Chg (ASX header) | Traded value | Mkt cap | Conflict | Catalyst check |
|---|---|---|---|---|---|---|
| AXE | +27.3% | +18.2% (re-checked twice, stable) | A$0.36m | $46.9m | 9.1pp gap, exceeds 5pp threshold. No halt in AXE's weekly listing (0 rows: "No announcements were released by AXE during your search period") — not halt-driven, likely a timing/snapshot discrepancy between the two live pulls on a thinly-traded name | No fresh ASX announcement or news found (latest: FY net loss, Reuters, dated Nov — stale). Not counted as confirmed liquid pending resolution |

## Category C / D
C (traded value <A$100k, 12 rows): top 5 by traded value — CLA +25.0% A$70,882; BUS +18.1% A$38,940; TEM −25.0% A$24,853; ENT −16.7% A$17,554; H3E +33.3% A$17,443.
D (traded value ≥A$100k, verified mkt cap <A$5m): 0 rows.

## Overlap evidence (W=10:15am; window checked 9:30am–12:38pm, last row retrieved)

| Time | Ticker | Title | PS | idsId | Grep result | Classification |
|---|---|---|---|---|---|---|
| 9:30am | SEN | Senetas response to NSA/AI cryptography research | Y | 03174984 | no match in any 2026-12-04 report | MISSED BY EARLIER REPORT |
| 9:30am | PMV | FY26 AGM Chair's Address to Shareholders | Y | 03174983 | no match | MISSED — content read: FY26 NPAT $129.2m; 1H27 first-18-weeks sales (incl. Black Friday) down 7.5%, LFL down 5.7% — negative trading disclosure not previously captured |
| 9:34am | HAL | Matthew Roberts Ceases as MD | Y | 03174993 | no match | MISSED — content read: routine, consulting agreement concluded, remains non-exec director |
| 9:35am | MMA | Isa Resources – Bidder's Statement | Y | 03174996 | no match (only the separate 9:28am item was referenced in 0935_full.md) | MISSED — content read (see Category A) |
| 9:35am | SBS | Estimated Distribution Announcement | Y | 03174994 | no match | MISSED — content read: State Street ETF distribution (SBSL 29.3828cpu), immaterial |
| 9:35am | SBH | Estimated Distribution Announcement | Y | 03174994 | no match | MISSED — same document as SBS (SBHI 28.4447cpu), immaterial |
| 9:49am | NEU | US patent allowance NNZ-2591, Prader-Willi | Y | 03175011 | `1015_sweep.md:21` | DEDUPLICATED — carried forward, not re-verified |
| 9:50am | LIN | Successful A$70m Targeted Syndicate Placement | Y | 03175014 | `1015_sweep.md:22` | DEDUPLICATED — carried forward, not re-verified |
| 9:54am | AXL | Prospectus – Non-Renounceable Rights Issue | Y | 03175021 | `1015_sweep.md:23` | DEDUPLICATED — carried forward, not re-verified |
| 9:56am | SPX | Spenda signs definitive agreement, removes $2.77m debt | Y | 03175024 | no match | MISSED — content read: pays Capricorn $1.25m cash to forfeit $2,776,241.64 debt, security released — genuine deleveraging |
| 9:56am | OVT | OVT Capital Raise | Y | 03175023 | no match | MISSED — content read: $500k placement at $0.00083944/sh, 20% discount to 5-day VWAP — small, dilutive |
| 9:59am | ESR | ESR signs Ore Sale Agreement with Million Link | Y | 03175026 | `1015_sweep.md:24` | DEDUPLICATED — carried forward, not re-verified |
| 10:00am | SGI | Pause in Trading | Y | 03175028 | `1015_sweep.md:19` | DEDUPLICATED — carried forward, not re-verified |
| 10:07am | AQC | Appointment of Liquidators | Y | 03175029 | `1015_sweep.md:20` | DEDUPLICATED — carried forward, not re-verified |
| 10:10am | SGI | Trading Halt | Y | 03175030 | `1015_sweep.md:19` (same row covers both) | DEDUPLICATED — carried forward, not re-verified |
| 10:29am | HPC | Results of Rights Offer | Y | 03175039 | n/a (T>W) | NEW — content read: only A$20,659.32 raised, immaterial |
| 10:54am | ACW | Accepted for podium presentation, AD/PD'27 Barcelona | Y | 03175057 | n/a (T>W) | NEW — content read: conference acceptance of existing XanaMIA data, no new efficacy data |
| 11:18am | EAX | Changes to CBA Facility Agreement | Y | 03175075 | n/a (T>W) | NEW — content read: revolver $3.0m→$4.0m, extended to Jan 2029; fixed-term loan ($0.725m) repaid/cancelled — mildly positive |
| 11:29am | MTH | Offering Document | Y | 03175080 | n/a (T>W) | NEW — content read: supports LIFE offering below |
| 11:29am | MTH | Non-Brokered LIFE Offering, up to C$6.09m | Y | 03175079 | n/a (T>W) | NEW — content read: 46.87m shares at C$0.13, 22.1% discount to 15-day VWAP — dilutive |

163 non-price-sensitive announcements also fell in this window; not individually assessed.

Non-ASX-native catalyst check: searched explicitly this scan for new December 2026 US federal court/DOJ/DOE rulings affecting ASX-listed critical-minerals names. No new ruling found beyond the already-known Dateline Resources (DTR)/Colosseum Ninth Circuit stay proceedings (status unchanged since prior reports) and the already-resolved Rhyolite Ridge/ioneer matter.

## Source coverage

| Source | Status | Notes |
|---|---|---|
| ASX todayAnns listing | OK | curl, HTTP 200, 696,525 bytes, 400 rows parsed, 7:30am–12:38pm, not truncated (reached current time) |
| ASX per-company listings | OK | SMM, AR9, TER, AXE, MMA, SEN all fetched HTTP 200; AXE returned 0 rows ("No announcements...") |
| ASX header API (market cap) | OK | 6/6 lookups succeeded (MMA, AXE, SMM, SEN, AR9, TER), HTTP 200 each |
| ASX documents | OK | 13 downloaded / 13 text-extracted (pdftotext exit 0) / 13 used — see table below |
| TradingView screener | OK | 2 calls (gainers/losers), 18 total rows, no truncation |
| TradingView news | OK | SMM, AR9, TER, AXE queried; most recent items 3–4 weeks stale, no fresh catalyst found |
| Web search (non-ASX-native) | OK | 1 query, no new Dec-2026 ruling found |
| Company IR / mirrors | Not needed | All documents resolved via ASX pdfURL ladder step 3 |

Documents — downloaded / extracted / used:

| idsId | Ticker | pdfURL | HTTP | Bytes | Chars extracted | Used? |
|---|---|---|---|---|---|---|
| 03174976 | MMA | .../20261204/pdf/077gfbrbkrkb14.pdf | 200 | 849,693 | 172,331 | Yes |
| 03174984 | SEN | .../077gfx22n6x10x.pdf | 200 | 137,222 | 10,893 | Yes |
| 03174996 | MMA | .../077ggrl8tdyv1n.pdf | 200 | 7,046,935 | 230,440 | Yes |
| 03174983 | PMV | .../077gfty7wdbqkx.pdf | 200 | 7,013,044 | 29,673 | Yes |
| 03174993 | HAL | .../077ggk1g6qvxtg.pdf | 200 | 160,729 | 2,363 | Yes |
| 03174994 | SBS/SBH | .../077ggm8s5jwckh.pdf | 200 | 177,456 | 7,082 | Yes |
| 03175024 | SPX | .../077gjt8dbpkj8m.pdf | 200 | 211,547 | 8,602 | Yes |
| 03175023 | OVT | .../077gjr2sr7f2my.pdf | 200 | 107,796 | 4,068 | Yes |
| 03175039 | HPC | .../077gl23855h7y6.pdf | 200 | 1,909,752 | 7,904 | Yes |
| 03175057 | ACW | .../077gmgmrvjw5qf.pdf | 200 | 254,393 | 8,868 | Yes |
| 03175075 | EAX | .../077gnvtwrlclmz.pdf | 200 | 138,402 | 4,285 | Yes |
| 03175080 | MTH | .../077gp909960yby.pdf | 200 | 652,655 | 46,355 | Yes |
| 03175079 | MTH | .../077gp6v8dcc78r.pdf | 200 | 146,663 | 15,439 | Yes |

Base for all paths above: `https://announcements.asx.com.au/asxpdf/20261204/pdf/`.

Tools called outside Bash/Read/Write/Edit/Glob/Grep/WebFetch/WebSearch/ToolSearch and the TradingView read tools (run-screener, get-symbol-data, get-news): none.
