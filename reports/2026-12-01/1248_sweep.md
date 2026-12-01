# ASX SWEEP — 1 Dec 2026, scan ~12:48pm AEDT (Melbourne)

Previous report: `1016_sweep.md`, stated window end W = **10:14am** (that report's own wording: "through ~10:14am" — approximate in the source, used as-is per rule). Re-check window: W−45min (9:29am) through this scan's listing retrieval (~12:44pm).
Data timestamp (screener query): ~12:45pm AEDT, `update_mode: streaming` (both calls).
TradingView relative volume = **methodology unverified**. Liquidity rule: traded value ≥ A$100k AND market cap ≥ A$5m.
Research/screening tool — not financial advice; no buy/sell/hold view given.

## 1. Screener results
Gainers (change≥15, relvol≥2): 5 rows. Losers (change≤−15, relvol≥2): 2 rows. Neither call hit the 40-row cap (no truncation).
**Reconciliation:** Screener rows: gainers 5 + losers 2 = 7; A 0 + B 0 + C 6 + D 0 + E 1 = 7.

### Category A — CONFIRMED LIQUID
None.

### Category B — CAP NOT VERIFIED
None.

### Category E — DATA CONFLICT (not counted as confirmed movers)
| Ticker | Screener chg | ASX header chg | Traded value | Conflict | Catalyst | Listing/Content |
|---|---|---|---|---|---|---|
| **GG1** | +38.9% | +45.8% (header, priceChangePercent) | A$258,752 (close×vol) | Change figures differ by 6.9pp (>5pp threshold); header market cap A$5.12m. No halt found in GG1's per-company listing. | **Bonanza Drill Result at Mt Wandoo** — infill assays incl. 6m@28.6g/t Au & 3m@56.1g/t Au from 36m (WBR100), 1m assays up to 75.2g/t Au; "best ever result at Mt Wandoo." Genuinely material high-grade exploration result for a microcap; followed ~2h later by a quotation-of-securities application + cleansing statement (likely placement). | LISTING=verified (9:09am, GG1 per-company listing & main listing, idsId 03173258). CONTENT=read (pdfURL https://announcements.asx.com.au/asxpdf/20261201/pdf/0779ncsz04b1h4.pdf). |

### Category C — traded value < A$100k (6 rows; market cap not needed)
Top 5 by traded value: GRE +37.9% A$92,173 · EVG +33.3% A$67,205 · LIO −20.0% A$26,703 · NRX +22.2% A$15,790 · QUE +30.0% A$14,360. (6th: IFG −25.0% A$2,614.) LIO's listed catalyst already covered under Overlap below (DEDUPLICATED).

### Category D — traded value ≥A$100k, cap <A$5m
None (0 rows).

## 2. Overlap — price-sensitive announcements, 9:29am–12:37pm (171 rows in window; 25 price-sensitive, 146 non-price-sensitive not individually assessed)

| Time | Ticker | Title | idsId | Grep result | Classification |
|---|---|---|---|---|---|
| 9:29am | BRL | Buller Plateaux Continuation Project Fast-Track Application | 03173306 | no match | MISSED BY EARLIER REPORT |
| 9:29am | EDU | EDU Guides to 39% NPAT Growth in FY26 | 03173304 | 0935_full.md:116 | DEDUPLICATED |
| 9:32am | PM1 | Palisade/Stavely — Leonora Chain Bore acquisition (PM1-side) | 03173310 | no match | MISSED BY EARLIER REPORT |
| 9:32am | SVY | Stavely Returns to WA Goldfields — Leonora Chain Bore acquisition | 03173310 | no match | MISSED BY EARLIER REPORT |
| 9:33am | EOS | Amendment to Bring Kuwait Contract Into Force | 03173311 | no match | MISSED BY EARLIER REPORT |
| 9:34am | PM1 | Palisade to realise value from non-core WA assets | 03173316 | no match | MISSED BY EARLIER REPORT |
| 9:34am | SVY | (PM1 non-core asset sale, SVY-side) | 03173316 | no match | MISSED BY EARLIER REPORT |
| 9:34am | LMG | November Project Update (Phase 1B 100% installed/98% commissioned) | 03173315 | no match | MISSED BY EARLIER REPORT |
| 9:35am | TAR | First Drill Hole from Weioko Intersects 44.4m @ 2.37g/t | 03173318 | 0935_full.md:134 | DEDUPLICATED |
| 9:35am | JLL | Positive MgO Trade-off Study and Maiden Magnesium Resource | 03173317 | 0935_full.md:135 | DEDUPLICATED |
| 9:37am | ARD | Appointment of Managing Director | 03173321 | 1016_sweep.md:16 | DEDUPLICATED |
| 9:38am | BOQ | Chair's Address 2026 AGM | 03173326 | 1016_sweep.md:24 | DEDUPLICATED |
| 9:38am | TVL | Proposed delisting from ASX and off-market buy-back | 03173323 | 1016_sweep.md:15 | DEDUPLICATED |
| 9:39am | LIO | BK-1 — Focus Shifts to Testing Fufa D Oil Zones | 03173327 | 1016_sweep.md:21 | DEDUPLICATED |
| 9:41am | BOQ | MD & CEO's Address 2026 AGM | 03173330 | 1016_sweep.md:24 | DEDUPLICATED |
| 9:44am | AVW | Sirdar Gold Under Pegmatite, High Grade at Depth Maori Queen | 03173333 | 1016_sweep.md:20 | DEDUPLICATED |
| 9:46am | ENT | Enterprise Advances Priority Cue Rare Earths Project | 03173335 | 1016_sweep.md:19 | DEDUPLICATED |
| 9:47am | NYR | Xolatryp Shows Protection in Human-Derived Cardiac Tissue | 03173338 | 1016_sweep.md:23 | DEDUPLICATED |
| 9:47am | REE | RareX Grows Khaleesi Footprint | 03173337 | 1016_sweep.md:18 | DEDUPLICATED |
| 9:57am | AXL | Woolrich Delivers Strong Soluble REE Enrichment for ISR | 03173348 | 1016_sweep.md:17 | DEDUPLICATED |
| 10:01am | RFF | Dividend/Distribution — RFF (A$0.029325/unit, routine) | 03173353 | no match | MISSED BY EARLIER REPORT |
| 10:13am | ARC | Strategic Investment In Ausbiz TV Pty Ltd Convertible Notes | 03173363 | 1016_sweep.md:22 | DEDUPLICATED |
| 10:18am | NMD | New High-Grade Assays Support +50 Gram-metre Trend Beyond Halleys Pit | 03173373 | — (T>W) | NEW |
| 10:29am | SET | Dividend/Distribution — SET (A$0.007/unit, routine) | 03173384 | — (T>W) | NEW |
| 11:32am | AUC | Court Approves Scheme (OceanaGold acquisition of Ausgold) | 03173416 | — (T>W) | NEW |

**Notable NEW item:** AUC — Federal Court approved the scheme for OceanaGold's (TSX/NYSE:OGC) acquisition of Ausgold; shares expected suspended from close 2 Dec, implementation ~11 Dec. Removes the last major conditionality on an already-disclosed, board-recommended deal — reduces execution risk rather than a fresh surprise. LISTING=verified (11:32am, idsId 03173416). CONTENT=read (pdfURL https://announcements.asx.com.au/asxpdf/20261201/pdf/077b14gsbtfvm0.pdf).
**Notable MISSED items (not previously reported):** EOS — amendment brings into force EOS's largest-ever contract, the £370m (~A$700m) Kuwait counter-drone deal (CONTENT=read, pdfURL .../0779s4p3f2ykvf.pdf). PM1/SVY — binding HoA: Stavely acquires PM1's Chain Bore + Benalla (Leonora, WA) gold projects for up to A$500k cash; Stavely re-enters WA goldfields, Palisade refocuses on North America (CONTENT=read both idsIds). BRL — NZ EPA accepted Buller Plateaux fast-track application as "complete," advancing to Expert Panel assessment — procedural step, not approval (CONTENT=read). LMG — Phase 1B demonstration plant 100% installed, 98% commissioned (CONTENT=read). RFF/SET — routine distribution notices, low materiality (CONTENT=read).

## 3. Non-ASX-native catalyst check
Searched for a Ninth Circuit ruling on the Dateline Resources (DTR)/Colosseum stay motion and for any other Dec 1 2026 US federal court/agency action touching ASX-listed resource names. **No ruling found**; most recent coverage (early Nov 2026) shows the stay motion still under submission before a three-judge panel, opposed by NPCA, supported by a Dept. of War declaration. Carried forward as unresolved. Sources: [US Court Reserves Decision on Colosseum Injunction Stay](https://www.valuethemarkets.com/news/press-releases/us-court-reserves-decision-on-colosseum-injunction-stay), [Dateline and US Government Seek Ninth Circuit Stay](https://www.valuethemarkets.com/news/press-releases/dateline-and-us-government-seek-ninth-circuit-stay).

## 4. Price queries / aware letters
None identified in the retrieved listing window.

## 5. Source coverage
| Source | Status | Detail |
|---|---|---|
| ASX todayAnns.do | OK | curl, 200, 677,415 bytes; 385 rows parsed, 12:37pm→7:30am (full day so far, no pagination needed — single `<table>`, 386 `<tr>` incl. header). |
| ASX per-company listing (GG1) | OK | curl, 200, 16,342 bytes; 6 rows parsed. |
| ASX header API (GG1) | OK | curl, 200; marketCap A$5,121,173, volume 2,537,523, priceChangePercent 45.83%. |
| ASX documents | OK | 10/10 downloaded (HTTP 200), 10/10 text-extracted (pdftotext exit 0), 10/10 used. See table below. |
| TradingView screener | OK | 2 calls, 5+2 rows, `market_cap_basic` blocked (hint returned) — hence header-API lookups. |
| TradingView get-news/news-story | Not called | No liquid-mover candidate required it this pass (GG1's catalyst was already confirmed via primary PDF). |
| Web search (non-ASX-native) | OK | 2 queries, no Dec-1 ruling found. |

**Documents table (idsId | ticker | pdfURL | HTTP | bytes | chars extracted | used?):**
03173258|GG1|.../0779ncsz04b1h4.pdf|200|2,478,317|65,037|yes
03173306|BRL|.../0779rsbx3ylnl2.pdf|200|583,414|7,234|yes
03173310|PM1/SVY|.../0779s2bxzmy429.pdf|200|3,133,483|74,462|yes
03173316|PM1/SVY|.../0779shjx3p7ygl.pdf|200|318,238|13,436|yes
03173311|EOS|.../0779s4p3f2ykvf.pdf|200|171,809|8,359|yes
03173315|LMG|.../0779sff1g4vzq0.pdf|200|174,306|12,344|yes
03173353|RFF|.../0779w6fgjl54vx.pdf|200|12,098|7,921|yes
03173373|NMD|.../0779xpcybczhwg.pdf|200|2,132,546|54,024|yes
03173384|SET|.../0779yj04vbtx9q.pdf|200|11,599|7,217|yes
03173416|AUC|.../077b14gsbtfvm0.pdf|200|277,030|2,960|yes

Tools called outside Bash/Read/Write/Edit/Glob/Grep/WebFetch/WebSearch/ToolSearch and the TradingView read tools: none.
