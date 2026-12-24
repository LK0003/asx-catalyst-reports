# ASX CATALYST SWEEP — 24 December 2026, 12:33pm AEDT (scan time)

**Research/screening tool only — not financial advice.** Previous report: `reports/2026-12-24/1015_sweep.md`, stated window end **~10:15am** (no to-the-minute figure given there — only an approximate scan time; used as W=10:15am, flagged approximate per source rules).

Data timestamp: TradingView screener queried 12:33pm AEDT 24 Dec 2026, `update_mode: streaming`. **TradingView relative volume — methodology unverified.** Liquidity rule: traded value ≥ A$100,000 AND market cap ≥ A$5m.

**Reconciliation:** Screener rows: gainers 6 + losers 7 = 13; A 2 + B 0 + C 11 + D 0 + E 0 = 13.

## Category A — Confirmed liquid movers

| Ticker | Company | Chg | Rel.vol (unverified) | Traded value | Mkt cap (ASX header) | Catalyst | Listing time | LISTING/CONTENT | Key risk |
|---|---|---|---|---|---|---|---|---|---|
| GEM | G8 Education | -27.78% (header) / -29.17% (screener) | 4.59 | A$884,825 | A$136.2m | **Verified (negative):** Process Deed with Majority Capital Partners (A$0.26/sh scheme proposal) **terminated**; exclusivity ended without scheme implementation deed; non-exclusive talks to continue, no certainty of outcome. Reuters headline (paywalled, via TradingView) corroborates: "worst plunge in 13 years." | 9:04am | LISTING: verified (9:04 am). CONTENT: read — PDF idsId 03182715, https://announcements.asx.com.au/asxpdf/20261224/pdf/07872zhkk05cmw.pdf | Non-exclusive talks may never produce a transaction; next scheduled update is FY results 23 Feb 2027 |
| ERD | EROAD | +21.64% | 5.82 | A$200,654 | A$126.7m | **Verified:** Board disclosed and **rejected** unsolicited non-binding approach from Omegro (Constellation Software/Volaris) at NZ$1.05–1.10/sh cash, stating it materially undervalues the company; not engaging, no DD access granted. | 7:32am | LISTING: verified (7:32 am). CONTENT: read — PDF idsId 03182619, https://announcements.asx.com.au/asxpdf/20261224/pdf/0786vsg86zsw4k.pdf | Rejected, non-binding — no live deal; move reflects re-rating on disclosed interest, not a transaction; NZX-primary dual listing |

No data conflicts found for either (ASX header volume/priceChangePercent within tolerance of screener; no halt text on per-company listing pages for GEM or ERD this scan).

## Category B — Cap not verified
None this scan (both traded-value≥$100k rows had market cap confirmed via ASX header API).

## Category E — Data conflict / halted
None this scan.

## Categories C and D
**C (traded value < A$100k):** 11 rows. Top 5 by traded value: ATW -30.00% $76,412; NPM -33.33% $73,716; CNJ +16.67% $25,030; TMX +21.88% $21,064; SER -17.24% $15,849. Not individually researched (below liquidity threshold).
**D (cap < A$5m verified):** 0 rows.

## Overlap evidence (price-sensitive, window 9:30am–12:30pm; W=10:15am approx.)

115 total rows in window; 24 price-sensitive. Non-price-sensitive rows (91) not individually assessed.

| Time | Ticker | Title | PS | idsId | Grep result | Class. | CONTENT |
|---|---|---|---|---|---|---|---|
| 9:31am | BPG | Finance Update | Y | 03182748 | no match in reports/2026-12-24/*.md | MISSED BY EARLIER REPORT | read — BNZ overdraft repaid/closed; covenant test date moved 31 Dec→31 Jan |
| 9:31am | AWG | Proposed Sale Of 70% Interest in Saraya Uranium Project | Y | 03182746 | 0935_full.md:43 | DEDUPLICATED | carried forward from 0935_full.md, not re-verified this run |
| 9:33am | NPM | Phase 2 Drilling Successfully Intercepts Targeted Gold Zone | Y | 03182749 | 0935_full.md:252 | DEDUPLICATED | carried forward from 0935_full.md, not re-verified this run |
| 9:34am | IPX | IperionX U.S. Redomiciliation – Dispatch of Scheme Booklet | Y | 03182751 | no match | MISSED BY EARLIER REPORT | read — Scheme Booklet dispatched; Scheme Meeting 11am AWST 27 Jan 2027, Perth |
| 9:40am | WMC | Significant Results from Resource Drilling at Happy Jack | Y | 03182756 | 1015_sweep.md:40 | DEDUPLICATED | carried forward, not re-verified this run |
| 9:42am | RCM | Update on Placement | Y | 03182757 | 1015_sweep.md:37 | DEDUPLICATED | carried forward, not re-verified this run |
| 9:47am | RCM | Strong Zinc Germanium Gallium Drill Results at Prophet River | Y | 03182764 | no match | MISSED BY EARLIER REPORT | read — PR-006: 30.0m @2.68% Zn,15g/t Ge,21g/t Ga from 33m; maiden drilling, BC Canada |
| 9:47am | SIS | Simble Advances Light-Activated NanoSensor for Gas Detection | Y | 03182763 | no match | MISSED BY EARLIER REPORT | read — early-stage UV-activation benchmarking underway; not yet a validated commercial device |
| 9:51am | ALA | Changes to Board Composition | Y | 03182765 | 1015_sweep.md:34 | DEDUPLICATED | carried forward, not re-verified this run |
| 9:52am | THL | thl update on Indie proposal, exclusivity extended | Y | 03182767 | 1015_sweep.md:31 | DEDUPLICATED | carried forward, not re-verified this run |
| 9:55am | WDS | Woodside agrees to sell Browse interest to XRG | Y | 03182769 | 1015_sweep.md:22 | DEDUPLICATED | carried forward, not re-verified this run |
| 9:58am | HJH | Estimated Distribution for 31 December 2026 | Y | 03182772 | no match | MISSED BY EARLIER REPORT | not accessed (deprioritized under 15-doc cap; routine scheduled fund distribution by title pattern) |
| 10:04am | PBL | Option to Acquire 70% Interest in Saraya Uranium Project | Y | 03182774 | 1015_sweep.md:25 | DEDUPLICATED | carried forward, not re-verified this run |
| 10:08am | TCG | Completion of Afema Ownership Consolidation | Y | 03182775 | 1015_sweep.md:28 | DEDUPLICATED | carried forward, not re-verified this run |
| 10:31am | 1TT | Response to ASX Query Letter | Y | 03182787 | n/a (lodged after W) | NEW | read — detailed response to 11 Dec query on leasehold-improvement ($2,789,913) and lease-rent disclosure timing; substantive, not a mere pointer |
| 10:35am | XAR | Estimated December 2026 Quarterly Distribution | Y | 03182788 | n/a | NEW | not accessed (deprioritized; routine fund distribution) |
| 10:44am | MGW | Estimated Distribution for 31 December 2026 | Y | 03182793 | n/a | NEW | not accessed (deprioritized; routine fund distribution) |
| 10:46am | FDR | Finder Executes Major EPC Contract with SLB OneSubsea | Y | 03182795 | n/a | NEW | read — EPC contract for KTJ subsea production/boosting system, Timor-Leste; builds on 3 Dec early-works award |
| 11:00am | NOR | European Tier 1 operator funds mobilisation for potential OpenSpan deployment | Y | 03182801 | n/a | NEW | read — ~A$181k mobilisation payment; no production agreement signed yet, operator makes no further commitment |
| 11:15am | IML | IMLC 31 December 2026 – Distribution Announcement | Y | 03182809 | n/a | NEW | not accessed (deprioritized; routine fund distribution) |
| 11:17am | GFX | Estimated Distribution for 31 December 2026 | Y | 03182810 | n/a | NEW | not accessed (deprioritized; routine fund distribution) |
| 11:25am | EQI | EQIN 31 December 2026 – Distribution Announcement | Y | 03182816 | n/a | NEW | not accessed (deprioritized; routine fund distribution) |
| 11:56am | ROG | Yarrow Stimulation Program Mobilising | Y | 03182836 | n/a | NEW | read — Santos (operator, 80%) mobilising stimulation spread; start date weather-dependent, not yet confirmed; no new drilling/resource estimate |
| 12:07pm | AQZ | North Pacific Connector Contract | Y | 03182842 | n/a | NEW | read — Alliance Aviation/DFAT agreement-in-principle, ~A$45-50m cumulative revenue over 2 yrs, services from Jul 2027; financial terms otherwise confidential |

## Price queries / responses
**1TT** (see overlap table) is a formal ASX query-letter response, read in full: it adds substantive new information (specific dates and dollar figures on when leasehold-improvement costs and lease-rent terms were known) rather than merely pointing to an existing release — this is a disclosure-timing matter, not a routine confirmation.

## Non-ASX-native catalyst check
One explicit web search run this scan for US federal court/agency action against ASX-listed resource companies (query: court ruling/DOJ/DOE/FDA injunction, Dec 2026). No December 2026 ruling found; most relevant hits (Dateline Resources DTR stay motion, Ioneer INR Rhyolite Ridge) are dated March–September 2026, not today. [DOJ Resolution Copper](https://www.justice.gov/opa/pr/justice-department-clears-path-resolution-copper-project-arizona-strengthening-us-resource); [Dateline stay motion](https://stocksdownunder.com/dateline-resources-asxdtr-colosseum-stay/).

## Source coverage

| Source | Status | Notes |
|---|---|---|
| ASX todayAnns listing | OK | curl, HTTP 200, 447KB; 250 rows parsed, 12:30pm (newest) to 7:32am (oldest) — reaches start of day, not truncated |
| ASX per-company listing | OK | GEM, ERD weekly listings fetched (HTTP 200); no halt text found for either |
| ASX header API | OK | GEM, ERD market cap/volume/price fetched (HTTP 200) |
| ASX documents | Partial | 11/17 candidate PS docs fetched within 15-doc cap; 6 routine fund-distribution notices (HJH,XAR,MGW,IML,GFX,EQI) deprioritized, not accessed |
| TradingView screener | OK | 2 calls, 13 rows combined, not truncated |
| TradingView news | OK | GEM, ERD — corroborating headlines (Reuters, Small Caps, Dow Jones), not used as primary source |
| Web search | OK | 1 search, non-ASX-native catalyst check — no Dec 2026 hit |
| Company IR / mirrors | Not needed | All documents reached via ASX pdfURL directly |

**Document table (idsId | ticker | HTTP | bytes | extracted chars | used?):**
03182715 GEM 200 211075 3237 used | 03182619 ERD 200 127591 3522 used | 03182748 BPG 200 87122 1630 used | 03182751 IPX 200 892518 52206 used | 03182763 SIS 200 737758 18855 used | 03182764 RCM2 200 3674144 98682 used | 03182787 1TT 200 501275 53368 used | 03182795 FDR 200 1111188 20831 used | 03182801 NOR 200 209090 3411 used | 03182836 ROG 200 179398 7255 used | 03182842 AQZ 200 261565 4899 used.

Downloaded: 11. Extracted: 11. Used: 11. Gaps: 6 routine distribution notices not attempted (immaterial by title pattern, capacity reserved for corporate-news items).

Tools called outside Bash/Read/Write/Edit/Glob/Grep/WebFetch/WebSearch/ToolSearch and the TradingView read tools (run-screener, get-news, get-symbol data): **none.**
