# ASX CATALYST SWEEP — 14 December 2026, ~12:39pm AEDT (Melbourne)

**Research/screening tool, not financial advice.** Nothing here is a recommendation to buy, sell, enter or short — evidence is presented for the reader to evaluate.

**Previous report:** `reports/2026-12-14/1015_sweep.md`. That report stated no explicit window-end; only a scan time (~10:15am AEDT, "fetched ~10:15am AEDT" in its Sources line) — so **W = 10:15am**, used as the window end per the production rule, and this is flagged as a scan-time substitute, not a stated window end.
**Data timestamp:** TradingView screener queried ~12:35pm AEDT; `update_mode`="streaming" on all rows (live/delayed-streaming feed, not end-of-day).
**TradingView relative volume — methodology unverified** (do not read as time-adjusted or full-day).
**Liquidity rule:** traded value (close × volume, A$) ≥ $100,000 AND market cap ≥ $5m = CONFIRMED LIQUID (A).
**Reconciliation:** Screener rows: G 12 + L 7 = T 19; A 6 + B 0 + C 13 + D 0 + E 0 = T 19.

---

## 1. Today's ASX listing retrieval
`todayAnns.do` via Bash/curl: 355 rows retrieved, timestamps 7:30am–12:29pm (full day to scan time; last row THL 7:30am matches the 0815 report's first row, confirming no gap at the start).

## 2. Category A — CONFIRMED LIQUID movers (≥15% move, rel-vol ≥2, TV≥$100k, mkt cap≥$5m verified)

| Ticker | Co. | Chg | Rel.vol (methodology unverified) | Traded value | Mkt cap (ASX header) | Catalyst | Listing time | LISTING/CONTENT | Key risk |
|---|---|---|---|---|---|---|---|---|---|
| BMN | Bannerman Energy | +19.46%/+17.03% (ASX hdr) | 2.62 | A$10.45m | $884.6m | **UNEXPLAINED — RESEARCH REQUIRED.** No matching announcement found in the retrieved listing for today (1 row retrieved, 10 Dec only, "Etango Construction Update"). TradingView news: none dated today. Possibly uranium-sector-wide; not verified. | n/a | LISTING: none found. CONTENT: n/a. | Unexplained move |
| BC8 | Black Cat Syndicate | -22.56% | 3.16 | A$4.25m | $484.8m | A$30m placement at A$0.55/sh (17.3% discount to A$0.665 last close) + A$5m SPP, same price. Pro forma cash ~A$113m. | 9:46am | LISTING verified. CONTENT read (ASX PDF, idsId 03178346). | Dilutive raise at a double-digit discount; stock fell roughly in line with/beyond the discount |
| AEU | Atomic Eagle | +15.94%/+11.59% (ASX hdr) | 3.45 | A$706,919 | $148.4m | **UNEXPLAINED — RESEARCH REQUIRED.** No matching announcement found in the retrieved listing (0 rows, period W). TradingView news: none dated today. Possibly uranium-sector-wide; not verified. | n/a | LISTING: none found. CONTENT: n/a. | Unexplained move |
| CRS | Caprice Resources | -35.62% | 31.99 | A$512,795 | $64.3m | WA Dept of Planning/Lands/Heritage registered Lake Austin (Island landmass) as an Aboriginal heritage site under the Aboriginal Heritage Act, overlapping Caprice's Island Gold Project tenement. | 9:24am | LISTING verified. CONTENT read (ASX PDF, idsId 03178308). | Heritage-site registration directly threatens access to the project area; negative, not a routine update |
| AR9 | archTIS | -28.18%/-27.27% (ASX hdr) | 4.14 | A$362,482 | $53.2m | A$4.66m placement at A$0.065/sh (28.6% discount to 15-day VWAP A$0.091) + A$1.0m unsecured loan from an entity associated with the Chairman. | 9:35am | LISTING verified. CONTENT read (ASX PDF, idsId 03178330). | Deep-discount raise; related-party loan from Chairman-linked entity is a governance flag |
| CYB | AUCyber | +25.71%/+21.43% (ASX hdr) | 6.48 | A$133,302 | $14.7m | **UNEXPLAINED — RESEARCH REQUIRED.** Only 3 routine Change-of-Director's-Interest notices today (non-PS); no other row. TradingView news: none dated today. | n/a | LISTING: only routine notices. CONTENT: n/a. | Unexplained; thin micro-cap |

## 3. Category B (CAP NOT VERIFIED)
None — market cap was obtained for every row with traded value ≥$100k.

## 4. Category E (DATA CONFLICT)
None — all 6 candidates' ASX-header change/volume were within 5pp of the screener and showed no halt/zero-volume conflict.

## 5. Categories C and D
**D (TV≥$100k, verified mkt cap <$5m): 0.**
**C (TV<$100k): 13 rows**, top 5 by traded value: NRL +33.3% TV=A$88,792; KPO +25.0% TV=A$85,202; AM3 +25.0% TV=A$35,205; KNG +18.2% TV=A$31,740; SMX -16.7% TV=A$22,459.

## 6. Overlap evidence — price-sensitive announcements, 9:30am–12:39pm (W-45min → now)

| Time | Ticker | idsId | Title | Grep result | Classification |
|---|---|---|---|---|---|
| 9:30am | CZR | 03178320 | High-grade assays confirm extensive copper-gold potential | 0935_full.md:147 | DEDUPLICATED |
| 9:31am | VMC | 03178321 | Sandstone Bellchambers Gold Project | no match | MISSED BY EARLIER REPORT |
| 9:34am | AW1 | 03178328 | Highest grade indium/molybdenum hits West Desert | 0935_full.md:146 | DEDUPLICATED |
| 9:35am | GML | 03178329 | First RC Drilling at Haflinger Confirms Primary Gold System | no match | MISSED BY EARLIER REPORT |
| 9:35am | AR9 | 03178330 | Placement and Loan Facility (headline as listed) | no match | MISSED BY EARLIER REPORT |
| 9:37am | BML | 03178333 | Sorby Hills — Financial Close | 1015_sweep.md:25 | DEDUPLICATED |
| 9:39am | IVZ | 03178334 | Trading Halt | 1015_sweep.md:26 | DEDUPLICATED |
| 9:42am | BFG | 03178337 | Profit before tax down 18% for 11 mths to Nov 2026 | 1015_sweep.md:28 | DEDUPLICATED |
| 9:44am | TEA | 03178341 | Acquisition of Total Hoists & Cranes | no match | MISSED BY EARLIER REPORT |
| 9:45am | MGH | 03178342 | Receipt of Non-Binding Indicative Offer | 1015_sweep.md:27 | DEDUPLICATED (ticker was left ambiguous there — see note below) |
| 9:45am | IXC | 03178343 | $9.1M Placement Oversubscribed + CEO Appointment | 1015_sweep.md:30 | DEDUPLICATED |
| 9:46am | NHE | 03178348 | NHE Capital Raise to support testing and data analysis | no match | MISSED BY EARLIER REPORT |
| 9:46am | BC8 | 03178346 | Black Cat Completes A$30m Placement + Launches A$5m SPP | 1015_sweep.md:30 | DEDUPLICATED |
| 9:48am | EMD | 03178358 | Empax Group Appoints Mary-Ann Rennie as CEO | no match | MISSED BY EARLIER REPORT |
| 9:48am | PGL | 03178352 | A$40M Placement — Strategic Investment | 1015_sweep.md:30 | DEDUPLICATED |
| 9:48am | BAS | 03178357 | Bass Operations Update — November 2026 | no match | MISSED BY EARLIER REPORT |
| 9:49am | APA | 03178363 | APA advances contracted power generation growth strategy | 1015_sweep.md:29 | DEDUPLICATED |
| 9:50am | APA | 03178366 | APA Group Investor Presentation | 1015_sweep.md:29 (same grouped range) | DEDUPLICATED |
| 9:52am | CYM | 03178370 | Additional Tranches of Senior Debt Facility Approved | no match | MISSED BY EARLIER REPORT |
| 9:55am | CYM | 03178377 | Heap Leach Performance and Plant Wet Commissioning Update | no match | MISSED BY EARLIER REPORT |
| 10:19am | CHM | 03178391 | Leadership Transition | — | NEW |
| 10:20am | HMD | 03178393 | HeraMED Signs Global Reseller Agreement with Philips | — | NEW |
| 10:22am | APA | 03178394 | APA Estimated Interim Distribution | — | NEW |
| 10:26am | NHE | 03178398 | Noble Investor Presentation | — | NEW |
| 10:37am | RCE | 03178403 | AUD $7.5M R&D Rebate Approved | — | NEW |
| 10:38am | APZ | 03178404 | Dividend/Distribution — APZ | — | NEW |
| 10:43am | ABG | 03178406 | Dividend/Distribution — ABG | — | NEW |
| 10:47am | IXC | 03178410 | Investor Presentation — Rekover Acquisition | — | NEW |
| 11:01am | PRU | 03178415 | PRU Appendix 3A.1 — Notification of Dividend/Distribution | — | NEW |
| 11:04am | IMU | 03178416 | Imugene — azer-cel Data from Phase 1b Study (ASH) | — | NEW |
| 11:27am | M2M | 03178424 | Pause in Trading | — | NEW |
| 11:33am | M2M | 03178426 | Trading Halt | — | NEW |
| 12:09pm | OWL | 03178442 | 2026 AGM Chairman's Address | — | NEW |

Non-price-sensitive announcements in the window: 103 (136 window rows − 33 price-sensitive); not individually assessed.

**Content notes (CONTENT read, all via ASX PDF this run):** BML 03178333 — Financial Close + first drawdown, A$236m Sorby Hills debt facilities, construction underway. PGL 03178352 — A$40m placement: L1 Capital $18.3m (~15%) + Argonaut Special Situations Fund I $12.2m (~10%). IXC 03178343/03178410 — $9.1m placement at $0.08/sh (incl. $4.5m Tenmile), oversubscribed; +prior $0.9m, total $10m for Rekover Therapeutics acquisition. IVZ 03178334 — standard company-requested halt, reason not stated, expires 16 Dec. BFG 03178337 — unaudited PBT $39.5m, down 18% on pcp; no consensus comparison obtained. M2M 03178424/03178426 — pause then halt, standard notices, reason not stated. IMU 03178416 — Phase 1b azer-cel ORR 81%/86%, CR 41%/43%, no Grade≥3 CRS/GvHD; conference data, not a regulatory milestone. CYM 03178377/03178370 — heap leach meeting commercial rates; separately a binding US$41m increase to the Nebari senior debt facility (Nifty Copper restart). RCE 03178403 — AUD $7,500,046 R&D tax rebate received from ATO; routine. HMD 03178393 — 3-year Philips master reseller agreement for HeraCARE/HeraBEAT.

**MGH note:** Maas Group Holdings (mkt cap ~$1.09bn), +15.18%/+15.48% today, excluded from Category A because TradingView relative volume (0.75) is below the 2.0 threshold — correctly excluded, not an error. CONTENT read (03178342): on 13 Dec an entity linked to CEO/MD Wes Maas made a non-binding proposal to acquire all MGH shares not already owned at $4.25 cash/share via scheme; an Independent Board Committee has been formed. **Resolves the 1015 report's MGH/MGX/TAM ambiguity**: MGH is unrelated to MGX (flat today)/TAM (+0.7%) and their separate "Jims Gold Mine" story (idsId 03178174/03178184, 8:19–8:21am, outside this window) — the two were conflated in error in the earlier report.

## 7. Price queries / halts outside the window
No new price-query/ASX-aware-letter responses were identified in the 9:30am–12:39pm window. Halts today (ACM, DM1, OIL, TAT, APA 8:47am) were all lodged before 9:30am and are unchanged from the 0935 report; APA's 8:47am halt row is **confirmed present** in today's raw listing (idsId 03178243), contradicting the 0935 report's "possible feed-scrape error" — its 9:49–9:50am strategy update/investor presentation is consistent with the halt having been resolved by then.

## 8. Non-ASX-native catalyst check
Explicit search run this scan (WebSearch) for US federal court/DOJ/agency action affecting ASX resource companies dated 14 Dec 2026: none found. DTR's (Dateline Resources) Ninth Circuit Colosseum stay motion remains unresolved per TradingView news (newest item: Tony Ferguson appointed Acting Chairman, ~20 Nov 2026) — no ruling today.

## 9. Source coverage

| Source | Status | Notes |
|---|---|---|
| ASX todayAnns listing | OK | 355 rows, 7:30am–12:29pm, via Bash curl |
| ASX per-company listings (BMN, AEU, CRS, CYB) | OK | All HTTP 200; BMN 1 row, AEU 0 rows, CRS 1 row, CYB 3 routine rows |
| ASX header API (6 Category-A tickers + MGH, MGX, TAM, WOW) | OK | All HTTP 200 |
| ASX documents | OK | 16 attempted, 16 downloaded (200/bytes), 16 text-extracted (pdftotext exit 0, non-empty), 16 used — see table below |
| TradingView screener (gainers/losers) | OK | 12 + 7 rows, no truncation |
| TradingView get-news (BMN, AEU, CYB, DTR) | OK | No same-day stories for BMN/AEU/CYB |
| TradingView get-symbol-data/batch (MGH, MGX, TAM, WOW) | OK | — |
| WebSearch (non-ASX-native check) | OK | No relevant Dec-14 ruling found |

**Documents** (idsId: bytes/chars, all HTTP 200, downloaded✓/extracted✓/used✓): 03178308 CRS 535k/10.4k; 03178346 BC8 344k/25.7k; 03178330 AR9 288k/9.7k; 03178333 BML 276k/21.4k; 03178334 IVZ 597k/7.0k; 03178337 BFG 70k/3.0k; 03178352 PGL 1094k/33.9k; 03178343 IXC 236k/13.3k; 03178426 M2M 818k/2.7k; 03178424 M2M 114k/0.5k; 03178416 IMU 258k/8.3k; 03178377 CYM 1202k/18.6k; 03178370 CYM 648k/20.7k; 03178403 RCE 282k/4.5k; 03178393 HMD 290k/10.0k; 03178342 MGH 239k/9.5k. 16 attempted (1 over the 15-doc guideline — MGH added after discovering a ~$1.1bn take-private proposal mid-run, higher priority than the lowest-queued item).

Tools called outside Bash/Read/Write/Edit/Glob/Grep/WebFetch/WebSearch/ToolSearch and the TradingView read tools: none.
