# ASX Catalyst Sweep — 2 December 2026, scan 12:49pm AEDT

Research/screening tool — not financial advice. Evidenced findings only; reader decides.

- Previous report: `reports/2026-12-02/1015_sweep.md`. Its stated window end W = **10:15am** (report states it reviewed the ASX feed "9:30am–10:15am"; this is the window-end wording given, not a to-the-minute lodgement cutoff — used as-is).
- Data timestamp: TradingView screener queried ~12:45pm AEDT 2 Dec 2026; `update_mode` = `streaming` on every returned row.
- TradingView relative volume — methodology unverified (not time-adjusted, not a full-day ratio; definition not inferred).
- Liquidity rule: traded value ≥ A$100,000 AND market cap ≥ A$5m.
- Reconciliation: Screener rows: gainers 10 + losers 4 = 14; A 3 + B 0 + C 10 + D 0 + E 1 = 14.

## Category A — CONFIRMED LIQUID

| Ticker | Company | Chg | Rel. vol (TV, unverified methodology) | Traded value | Mkt cap (ASX header) | Catalyst | Listing time | LISTING/CONTENT | Key risk |
|---|---|---|---|---|---|---|---|---|---|
| CBE | Cobre Ltd | +23.8% (TV) / +26.2% (ASX hdr, <5pp diff — no conflict) | 3.21x | A$3.35m | A$273.4m | First drill assays, Cobre Atacama (Chile): 218.1m @ 0.84% CuT & 7.0g/t Ag from 282.3m, incl. 90.8m @ 1.52% CuT & 13.3g/t Ag from 374.4m, incl. 28.9m @ 2.06% CuT & 18.9g/t Ag. Beneath existing Nicolasa underground mine. | 9:08am | LISTING verified (this run) / CONTENT read (this run) — https://announcements.asx.com.au/asxpdf/20261202/pdf/077cdc59ggrd0t.pdf | Assay-only, no updated resource/reserve yet; this desk's prior reports flagged a sector pattern of capital raises riding strong drill news at Cobre — check for a same-day cleansing notice/placement before treating as unambiguous |
| ABX | ABx Group Ltd | +38.5% | 8.65x | A$155.5k | A$7.0m | First batch of 170 assays (31 holes), Deep Leads, Tasmania: 16 of 170 intervals >350ppm TREO-CeO2 cut-off (3 intervals >1,000ppm; best 11m @ 958ppm TREO-CeO2 from 1m). Dy+Tb = 4.5% of TREO, Y = 27% of TREO (high-value HREE mix). 236 further samples pending. | 9:28am | LISTING verified (this run) / CONTENT read (this run) — https://announcements.asx.com.au/asxpdf/20261202/pdf/077ch2mvr7r48g.pdf | Only 16/170 intervals above cut-off in this first batch; not yet resource-defining; market cap A$7.0m is close to the A$5m liquidity floor |
| ILA | Island Pharmaceuticals Ltd | +16.4% | 4.01x | A$126.6k | A$81.4m | Galidesivir dose-optimisation study vs Marburg (Angola strain) has **commenced** at USAMRIID (Fort Detrick). Primary endpoint: day-28 survival. This is a study start, not an efficacy readout — topline data pending after 28-day observation. | 9:47am | LISTING verified (this run) / CONTENT read (this run) — https://announcements.asx.com.au/asxpdf/20261202/pdf/077cjv9qm9j7dk.pdf | Early-stage biodefence/animal-model program; no efficacy data in this announcement; multi-step path to any NDA |

## Category B — CAP NOT VERIFIED
None. All 4 screener rows with traded value ≥A$100k returned a market cap from the ASX header API.

## Category E — DATA CONFLICT (not counted as confirmed movers)

| Ticker | TV screener chg/vol | ASX header chg/vol | Conflict | Catalyst found | Note |
|---|---|---|---|---|---|
| SLB | +62.5% / 774,702 | +56.25% / 628,280 | Change differs by 6.25pp (>5pp threshold) | Absent from today's 315-row listing. Per-company listing (prior 2 days) shows most recent PS item **1 Dec 2026, 9:01am**: "Hill of Leaders Initial Drilling Hits Broad and High-Grade Tungsten" — incl. 1m @ >1.26% WO₃ (subject to overlimit confirmation), 31m @ 0.12% WO₃ from 19m. | LISTING verified / CONTENT read (both this run) — https://announcements.asx.com.au/asxpdf/20261201/pdf/0779m7dd76w1dz.pdf. No announcement today; looks like second-day continuation, not a fresh catalyst. ASX header shows no halt — discrepancy is data-source, not a halt. TradingView news: only Aug-2026-or-earlier, none current. |

## Category C — traded value < A$100k (10 rows; market cap not required)
Top 5 by traded value: BCA (+17.4%, A$66.3k), BPH (+50.0%, A$39.4k), LIO (−20.0%, A$35.0k), TEM (−25.0%, A$24.9k), QUE (+30.0%, A$14.4k). (Remainder: MEM, SP3, PLC, AJL, IFG — all <A$15k traded value.)

## Category D — traded value ≥ A$100k, market cap < A$5m
None this scan.

## Overlap evidence (window: W−45min = 9:30am through scan time 12:49pm; price-sensitive items only, one row each)

| Time | Ticker | Title | PS | idsId | Grep result | Classification |
|---|---|---|---|---|---|---|
| 9:32 am | CHR | Medcalf drilling confirms wider lithium mineralisation | Y | 03173943 | `1015_sweep.md:23` (listed in screened-out cluster) | DEDUPLICATED |
| 9:35 am | VKA | Drone survey maps open workings at Linka tungsten project | Y | 03173945 | `1015_sweep.md:23` | DEDUPLICATED |
| 9:36 am | AXL | Trading Halt | Y | 03173948 | `1015_sweep.md:20` | DEDUPLICATED |
| 9:36 am | MMA | Trading Halt | Y | 03173947 | `1015_sweep.md:21` | DEDUPLICATED |
| 9:37 am | BTE | Serowe CBM Project Update | Y | 03173950 | `1015_sweep.md:23` | DEDUPLICATED |
| 9:37 am | VFL | Final Distribution Announcement | Y | 03173949 | no match in any 2026-12-02 report | MISSED BY EARLIER REPORT — document read: this is a Vanguard Australian Floating Rate Bond Index ETF (code shown as VFLT in the document body) final distribution notice, 21.6021 cents/unit; not an equity catalyst, immaterial to stock screening |
| 9:41 am | CU6 | SECuRE trial update | Y | 03173954 | `1015_sweep.md:23` ("CU6 ... biotech trial updates") | DEDUPLICATED |
| 9:41 am | MRD | Indicated Heavy Rare Earth Resource Defined at Grass Patch | Y | 03173953 | `1015_sweep.md:19` | DEDUPLICATED — content read this run: maiden Indicated MRE 42.1Mt @ 840ppm TREO = 35,385t contained TREO (14,904t HREO), ~1/3 of global resource now Indicated |
| 9:47 am | ILA | Galidesivir Marburg dose optimisation study commences | Y | 03173962 | `1015_sweep.md:23` ("CU6 and ILA biotech trial updates") | DEDUPLICATED (now independently re-verified this run — see Category A) |
| 9:50 am | FXG | Gold to End of Hole at NW Array and Infill at Treasure Creek | Y | 03173968 | `1015_sweep.md:23` | DEDUPLICATED — content: 24.38m @ 2.87g/t Au to end of hole incl. 1.52m @ 27.93g/t Au; 3.93m @ 5.22% Sb from surface |
| 9:55 am | ADX | Vienna Basin Fields Well Work Update — Production Increase | Y | 03173972 | `1015_sweep.md:23` | DEDUPLICATED — content: recompleted wells GA-93/GA-72A add ~70 BOEPD, ~30% increase in Austrian production rate |
| 10:06 am | E79 | Drilling Commences at the Cue Gold Project | Y | 03173980 | `1015_sweep.md:23` | DEDUPLICATED — content: first modern RC drilling in 20+ years, targeting Ada/Chloe prospects |
| 10:20 am | GMN | Extensive Tungsten Anomalies at Logradouro | Y | 03173984 | no match | NEW — content: high-grade rock samples + 1,311 soil samples define tungsten anomalies, early-stage/target generation; TV price change −2.5% today |
| 10:32 am | PRX | Results of Entitlement Offer | Y | 03173988 | no match | NEW — content: completion of 1-for-2 non-renounceable entitlement offer at $0.047/share (dilutive raise); TV price change 0% today |
| 11:17 am | AUC | Scheme Legally Effective | Y | 03174012 | no match | NEW — content: Federal Court orders approving OceanaGold's scheme acquisition of Ausgold lodged with ASIC; document states this follows "Ausgold's announcement made yesterday" — real catalyst was prior-day, today is procedural; TV price change 0% today, consistent with already-priced-in |
| 12:33 pm | TDO | T/49P Joint Venture Update, Otway Basin | Y | 03174049 | no match | NEW — content: ConocoPhillips has given notice to withdraw and resign as operator of T/49P (TDO holds 20% non-op interest); TV price change 0% today |

Non-price-sensitive announcements in the 9:30am–12:49pm window: 103 (not individually assessed).

No US-court/federal-agency/foreign-regulatory catalyst affecting an ASX-listed name was identified this scan (checked via TradingView news for the Category A/E names; nothing matching found).

## Source coverage

| Source | Status | Detail |
|---|---|---|
| ASX todayAnns listing | OK | 315 rows retrieved via Bash curl, 7:30am–12:42pm (last row 7 min before scan; not truncated) |
| ASX per-company listing | OK | Used for SLB (asxCode=SLB, period=W) |
| ASX header API | OK | CBE, SLB, ABX, ILA all returned marketCap/volume/priceChangePercent (HTTP 200 each) |
| ASX documents | OK | 16 attempted (15 priority-ranked by traded value + SLB's prior-day doc); 16 downloaded (HTTP 200), 16 text-extracted (pdftotext exit 0), 16 used. CHR, VKA, BTE (lowest traded-value overlap PS items, already deduplicated) excluded under the 15-doc cap for the main batch |
| TradingView screener | OK | 2 calls, 10+4 rows, no truncation (well under 40-row cap) |
| TradingView get-symbol-data-batch | OK | 15/16 resolved; VFL not found (confirmed via search-symbols: no ASX:VFL stock listing — doc shows code VFLT, an ETF) |
| TradingView get-news | OK | SLB only; 8 headlines, all Aug-2026-or-earlier, none explain today's move |
| Company IR / mirrors / web search | Not required this run — ASX source ladder resolved every candidate |

Document table (idsId|ticker|HTTP|extracted chars|used), all downloaded HTTP 200:
03173900 CBE 156,708 Y · 03173938 ABX 85,019 Y · 03173962 ILA 7,530 Y · 03173954 CU6 23,168 Y · 03174012 AUC 6,739 Y · 03173953 MRD 307,662 Y · 03173968 FXG 131,100 Y · 03173948 AXL 3,994 Y · 03173947 MMA 3,116 Y · 03173984 GMN 354,201 Y · 03174049 TDO 8,508 Y · 03173980 E79 13,719 Y · 03173988 PRX 3,529 Y · 03173972 ADX 10,982 Y · 03173949 VFL 6,810 Y · 03173242 SLB(prior-day) 69,943 Y

Tools called outside Bash/Read/Write/Edit/Glob/Grep/WebFetch/WebSearch/ToolSearch and the TradingView read tools (run-screener, get-screener-columns, get-symbol-data, get-symbol-data-batch, get-ohlcv, get-news, get-news-story, search-symbols): none.
