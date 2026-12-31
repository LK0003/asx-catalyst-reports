# ASX CATALYST SWEEP — 12:39pm AEDT, 31 December 2026

Research/screening note only — not financial advice. Nothing here is a recommendation to buy, sell, enter or short any security.

Previous report: `reports/2026-12-31/1015_sweep.md`, actual window end W = **10:13am** (that report's stated scan-time cutoff; it gave no later explicit window-end, so the scan time is used as W per the production rule).
Data timestamp (screener query, Melbourne time): 12:33pm AEDT. update_mode for all screener rows: `streaming`.
TradingView relative volume — methodology unverified (field `relative_volume_10d_calc`; not described as time-adjusted or full-day).
Liquidity rule: traded value ≥ A$100,000 AND market cap ≥ A$5m.
ASX today's-announcements listing retrieved this run: 209 rows, 7:35am–12:31pm (most-recent-first), via direct curl of todayAnns.do.

**Reconciliation:** Screener rows: gainers 8 + losers 3 = 11; A 2 + B 0 + C 8 + D 0 + E 1 = 11.

## Category A — CONFIRMED LIQUID

| Ticker | Company | Chg % | Rel.vol (TV, unverified) | Traded value (A$) | Mkt cap (ASX header) | Catalyst | Listing time | LISTING/CONTENT + source | Key risk |
|---|---|---|---|---|---|---|---|---|---|
| ABV | Advanced Braking Technology | +18.52% | 18.87 | 120,806 | $53.7m (verified) | UNEXPLAINED — RESEARCH REQUIRED. No ASX announcement 25–31/12/2026 (per-company listing, 0 rows). Latest TradingView news (FY NPAT A$2.1m) dated 26 Aug 2026 — stale. | time not verified (no matching ASX row) | LISTING: not verified (absent from today's 209-row feed and from 7-day per-company listing). CONTENT: not accessed. Source: [ASX per-company listing](https://www.asx.com.au/asx/v2/statistics/announcements.do?by=asxCode&asxCode=ABV&timeframe=D&period=W) | Illiquid microcap (traded value only marginally above threshold); move may be noise, not news |
| AGR | Aguia Resources | +22.22% | 5.42 | 103,429 | $21.7m (verified) | UNEXPLAINED — RESEARCH REQUIRED. No ASX announcement 25–31/12/2026 (per-company listing, 0 rows). Latest TradingView news is a 21 Dec 2026 "Agrees to sell Santa Barbara Gold Project" item — 10 days old, already stale/priced-in. | time not verified (no matching ASX row) | LISTING: not verified. CONTENT: not accessed (no qualifying document found). Source: [ASX per-company listing](https://www.asx.com.au/asx/v2/statistics/announcements.do?by=asxCode&asxCode=AGR&timeframe=D&period=W) | Illiquid microcap; prior Santa Barbara sale news already 10 days old — any link to today's move unverified |

## Category B — CAP NOT VERIFIED
None. Every row with traded value ≥ A$100k returned a market cap from the ASX header API this run.

## Category E — DATA CONFLICT (not a confirmed mover)

| Ticker | Screener chg/vol | ASX header chg/vol | Conflict | Explanation (read) |
|---|---|---|---|---|
| ILA | +18.18%, vol 411,497 | 0%, vol 0 | Header shows 0 volume/0% change vs screener's stale +18.18%/411,497 vol — mismatch >5pp and volume discrepancy | ILA requested a trading halt at **9:19am** today (ASX per-company listing, verified), pending release of results from its Galidesivir Marburg dose-optimisation study (CONTENT read: halt-request PDF, idsId 03183632, [pdfURL](https://announcements.asx.com.au/asxpdf/20261231/pdf/078cg93mm9bvtg.pdf), 3,501 chars extracted). ILA also filed a Response to ASX Price Query on 30/12 2:50pm (CONTENT read: idsId 03183482, [pdfURL](https://announcements.asx.com.au/asxpdf/20261230/pdf/078bw1w4xsx7f8.pdf), 10,917 chars extracted) stating it is unaware of any unannounced information explaining the pre-halt trading and pointing only to its 2 Dec 2026 announcement that the Marburg study's 28-day observation period/topline results were still pending. Key risk: binary clinical-readout risk once the halt lifts (by 5 Jan 2027 at the latest); direction of any topline result is unknown — speculation, not fact. |

## Category C — traded value < A$100,000 (market cap not required)
Count: 8. Top 5 by traded value (desc): PBL +25.33% $46,582; ALY +33.33% $31,467; CTN −15.09% $27,870; BLU +33.33% $14,487; SKN −50.00% $11,000.

## Category D — traded value ≥ A$100k but verified market cap < A$5m
Count: 0.

## Overlap evidence — W−45min (9:28am) through scan (12:39pm), price-sensitive only

65 price-sensitive rows total in today's 209-row listing; 30 fall in the 9:28am–12:39pm window. Each gets its own row per the production rule; non-price-sensitive items in-window are not itemised (count: window contains additional non-price-sensitive rows, not individually assessed).

| Time | Ticker | Title | idsId | Grep result | Classification |
|---|---|---|---|---|---|
| 12:22pm | EMN | Completes Tranche 1 of Placement, Update on Offer & Board Change | 03183697 | no match | NEW |
| 11:50am | QRI | Dividend/Distribution — QRI | 03183682 | no match | NEW |
| 11:01am | GMV | Final Dividend/Distribution period ending 31 Dec 2026 | 03183677 | no match | NEW |
| 10:32am | RVT | Placement Timetable Update | 03183663 | no match | NEW |
| 9:58am | VHG | Final Dividend/Distribution period ending 31 Dec 2026 | 03183649 | 1015_sweep.md:18 | DEDUPLICATED |
| 9:58am | VBA | Final Dividend/Distribution period ending 31 Dec 2026 | 03183649 | 1015_sweep.md:18 | DEDUPLICATED |
| 9:58am | RMB | Final Dividend/Distribution period ending 31 Dec 2026 | 03183649 | 1015_sweep.md:18 | DEDUPLICATED |
| 9:58am | XGO | Final Dividend/Distribution period ending 31 Dec 2026 | 03183649 | 1015_sweep.md:18 | DEDUPLICATED |
| 9:58am | 5GO | Final Dividend/Distribution period ending 31 Dec 2026 | 03183649 | 1015_sweep.md:18 | DEDUPLICATED |
| 9:58am | 1GO | Final Dividend/Distribution period ending 31 Dec 2026 | 03183649 | 1015_sweep.md:18 | DEDUPLICATED |
| 9:58am | TBI | Final Dividend/Distribution period ending 31 Dec 2026 | 03183649 | 1015_sweep.md:18 | DEDUPLICATED |
| 9:58am | LEN | Final Dividend/Distribution period ending 31 Dec 2026 | 03183649 | 1015_sweep.md:18 | DEDUPLICATED |
| 9:58am | GCA | Final Dividend/Distribution period ending 31 Dec 2026 | 03183649 | 1015_sweep.md:18 | DEDUPLICATED |
| 9:58am | GRN | Final Dividend/Distribution period ending 31 Dec 2026 | 03183649 | 1015_sweep.md:18 | DEDUPLICATED |
| 9:58am | REI | Final Dividend/Distribution period ending 31 Dec 2026 | 03183649 | 1015_sweep.md:18 | DEDUPLICATED |
| 9:58am | FLO | Final Dividend/Distribution period ending 31 Dec 2026 | 03183649 | 1015_sweep.md:18 | DEDUPLICATED |
| 9:58am | IFR | Final Dividend/Distribution period ending 31 Dec 2026 | 03183649 | 1015_sweep.md:18 | DEDUPLICATED |
| 9:58am | MVS | Final Dividend/Distribution period ending 31 Dec 2026 | 03183649 | 1015_sweep.md:18 (MVB-group) | DEDUPLICATED |
| 9:58am | MVW | Final Dividend/Distribution period ending 31 Dec 2026 | 03183649 | 1015_sweep.md:18 (MVB-group) | DEDUPLICATED |
| 9:58am | MVE | Final Dividend/Distribution period ending 31 Dec 2026 | 03183649 | 1015_sweep.md:18 (MVB-group) | DEDUPLICATED |
| 9:58am | MVR | Final Dividend/Distribution period ending 31 Dec 2026 | 03183649 | 1015_sweep.md:18 (MVB-group) | DEDUPLICATED |
| 9:58am | MVA | Final Dividend/Distribution period ending 31 Dec 2026 | 03183649 | 1015_sweep.md:18 (MVB-group) | DEDUPLICATED |
| 9:58am | MVB | Final Dividend/Distribution period ending 31 Dec 2026 | 03183649 | 1015_sweep.md:18 | DEDUPLICATED |
| 9:58am | VGR | Final Dividend/Distribution period ending 31 Dec 2026 | 03183649 | 1015_sweep.md:18 | DEDUPLICATED |
| 9:40am | WOW | Update on Woolworths Group cyber incidents | 03183645 | 1015_sweep.md:12-15 | DEDUPLICATED |
| 9:37am | NMG | NMG notes Odyssey announcement on competing proposal | 03183643 | 1015_sweep.md:7-10 | DEDUPLICATED |
| 9:37am | ODY | NMG: NMG notes ODY announcement of competing proposal | 03183643 | 1015_sweep.md:7-10 | DEDUPLICATED |
| 9:32am | GHI | Estimated distribution — December 2026 | 03183642 | no match | MISSED BY EARLIER REPORT |
| 9:32am | ASU | Estimated distribution — December 2026 | 03183642 | no match | MISSED BY EARLIER REPORT |
| 9:32am | GSC | Estimated distribution — December 2026 | 03183642 | no match | MISSED BY EARLIER REPORT |

**Content now read for the above (beyond what 1015_sweep had):**
- **WOW** (idsId 03183645, 4,786 chars extracted): FACT — cumulative sales impact from the cyber incidents is now **≈A$1.0 billion** (≈$860m Australian Food, NZ$90m NZ Food, $80m BIG W) for 8–30 Dec, versus the ~$180m figure cited in the 14 Dec update referenced by the prior report. INTERPRETATION: this is a materially larger disclosed hit than previously quantified, not merely a reiteration — a negative surprise relative to the number the market had been working with, pending confirmation this wasn't previously flagged elsewhere. Online shopping restoring progressively from today; full systems restoration guided to Q3.
- **NMG/ODY** (idsId 03183643, 3,514 chars extracted): FACT — ODY's board determined Monument's competing proposal is **not a Superior Proposal** and continues to unanimously recommend the existing binding NMG sale; NMG's binding agreement terms are unchanged. INTERPRETATION: this resolves (does not merely raise) the deal-completion uncertainty flagged by the prior report.
- **EMN** (idsId 03183697, 29,621 chars extracted): FACT — Tranche 1 of a placement completed (5,360,794 shares + warrants to Orion at C$0.06/share, ~A$342k); a director (James Connolly) resigned; total raise restructured to ~A$7.7m. Dilutive financing/board-change item, not independently screened as a price mover this run.
- **RVT** (idsId 03183663, 2,218 chars): FACT — placement settlement delayed to 5 Jan 2027 (timetable slip), A$1.91m of a targeted ~A$3m received to date; routine administrative update.
- **GHI/ASU/GSC** (idsId 03183642, 5,258 chars) and the VanEck dividend batch (idsId 03183649, 8,323 chars): both read and confirmed routine — Ausbil/VanEck estimated and final ETF/fund distribution notices, no new information.
- **QRI** (idsId 03183682, 9,712 chars) and **GMV** (idsId 03183677, 5,402 chars): read and confirmed routine Appendix 3A.1 distribution notices.

## Price queries / ASX aware letters
ILA's Response to ASX Price Query (above) is the only one in-window; it adds no new information, pointing back to the already-disclosed 2 Dec 2026 study-commencement announcement (28-day observation period, topline pending).

## Non-ASX-native catalyst check
Explicit search run this scan: no US federal court/agency action dated in or near today's window was found for an ASX-listed name. One older item surfaced (Federal Court dismissed US1 Critical Minerals' (ASX:USC) claims against Dateline Resources (ASX:DTR) over California rare-earth tenements, ruling dated 22 Dec 2026) — outside today's window, not re-verified as new, noted only for awareness. [Kalkine](https://kalkine.com.au/news/announcements/dateline-resources-wins-federal-court-ruling-rejecting-usc-critical-minerals-claims-over-252-us-mining-tenements)

## Source coverage

| Source | Status | Notes |
|---|---|---|
| ASX todayAnns listing | OK | 209 rows, 7:35am–12:31pm, curl direct |
| ASX per-company listing (ABV, AGR, ILA) | OK | ABV/AGR: 0 rows in window; ILA: 2 rows (halt, price-query response) |
| ASX header API (market cap) | OK | ILA $123.1m, ABV $53.7m, AGR $21.7m |
| ASX documents | OK | see table below |
| TradingView screener | OK | 2 calls, 11 total rows, no truncation |
| TradingView get-news | OK | ABV, AGR, ILA queried |
| Company IR / mirrors | Not needed | ASX ladder sufficed for all documents attempted |
| Web search (non-ASX-native) | OK | 2 queries, nothing dated in-window found |

**Documents:** downloaded 10/10, text extracted 10/10, used as basis of a "read" label 10/10.

| idsId | Ticker | pdfURL | HTTP | Bytes | Chars extracted | Used? |
|---|---|---|---|---|---|---|
| 03183632 | ILA | [link](https://announcements.asx.com.au/asxpdf/20261231/pdf/078cg93mm9bvtg.pdf) | 200 | 260,306 | 3,501 | Yes |
| 03183482 | ILA | [link](https://announcements.asx.com.au/asxpdf/20261230/pdf/078bw1w4xsx7f8.pdf) | 200 | 232,106 | 10,917 | Yes |
| 03183697 | EMN | [link](https://announcements.asx.com.au/asxpdf/20261231/pdf/078cn1527x656h.pdf) | 200 | 406,916 | 29,621 | Yes |
| 03183682 | QRI | [link](https://announcements.asx.com.au/asxpdf/20261231/pdf/078clrst0ph9wd.pdf) | 200 | 14,492 | 9,712 | Yes |
| 03183677 | GMV | [link](https://announcements.asx.com.au/asxpdf/20261231/pdf/078cl2bjbc5r8d.pdf) | 200 | 161,394 | 5,402 | Yes |
| 03183663 | RVT | [link](https://announcements.asx.com.au/asxpdf/20261231/pdf/078cjxdpvmxz43.pdf) | 200 | 173,085 | 2,218 | Yes |
| 03183645 | WOW | [link](https://announcements.asx.com.au/asxpdf/20261231/pdf/078ch9sbwxfsw7.pdf) | 200 | 179,967 | 4,786 | Yes |
| 03183643 | NMG/ODY | [link](https://announcements.asx.com.au/asxpdf/20261231/pdf/078ch4xw7n7qq2.pdf) | 200 | 489,144 | 3,514 | Yes |
| 03183642 | GHI/ASU/GSC | [link](https://announcements.asx.com.au/asxpdf/20261231/pdf/078ch1n17kcdkr.pdf) | 200 | 175,101 | 5,258 | Yes |
| 03183649 | VanEck dividend batch | [link](https://announcements.asx.com.au/asxpdf/20261231/pdf/078chq5h0d4ksy.pdf) | 200 | 182,329 | 8,323 | Yes |

**Gaps:** ABV and AGR remain UNEXPLAINED — no ASX announcement in the lookback window and no fresh TradingView news; a non-ASX source (broker note, social media, intraday price action off a tiny print) cannot be ruled out but was not located this run. ILA's actual trial outcome is unknown and unknowable until the halt lifts.

Tools called outside Bash/Read/Write/Edit/Glob/Grep/WebFetch/WebSearch/ToolSearch and the TradingView read tools (run-screener, get-news): none.
