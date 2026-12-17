# ASX MIDDAY SWEEP — 17 December 2026

**Scan time:** 12:33pm–12:50pm AEDT (Melbourne), actual clock time this run executed.
**Data timestamp:** TradingView screener queried ~12:34pm AEDT; `update_mode: streaming` on all returned rows.
**Previous report:** `reports/2026-12-17/1015_sweep.md`, stated window "~9:35am through ~10:15am AEDT" (approximate, no to-the-minute end given — per rule, using the stated **W = 10:15am**, noting it is approximate, not exact-to-the-minute).
**Relative volume:** TradingView relative volume — methodology unverified.
**Liquidity rule:** traded value (close×volume, A$) ≥ $100,000 AND market cap ≥ $5m = CONFIRMED LIQUID (A).
**Research/screening tool only — not financial advice. Nothing below is a recommendation to buy, sell, enter or short any security.**

**Reconciliation:** Screener rows: gainers 9 + losers 9 = 18; A 0 + B 0 + C 15 + D 1 + E 2 = 18.

## Category A — CONFIRMED LIQUID
None. No screener row (≥15%/≤-15% move, rel.vol ≥2) both cleared the $100k traded-value bar and verified ≥$5m market cap without a data conflict.

## Category B — CAP NOT VERIFIED
None. Every row with traded value ≥$100k returned a market cap from the ASX header API.

## Category E — DATA CONFLICT (excluded from "liquid", conflict explained)
| Ticker | Screener chg | ASX header chg | Δ | Header vol | Mkt cap (header) | Explanation | Listing/Content |
|---|---|---|---|---|---|---|---|
| ORD | -32.61% | -27.17% | 5.44pp (>5pp) | 573,019 (vs 747,206 screener) | $35.04m (verified ≥$5m) | No trading halt found on ORD's per-company listing (2 rows retrieved this run: 8:33am maiden 300koz MRE at Barimaia [PS], 14/12 substantial-holding change). Move is continued reaction to the already-known 8:33am Barimaia resource; the volume/% gap looks like TradingView/ASX-header timing lag, not a halt. Cause not independently confirmed. | LISTING verified (per-company listing, this run). CONTENT **read**: ORD PDF (idsId 03179732, pdftotext 178,301 chars) confirms maiden Indicated+Inferred MRE of 8.7Mt @ 1.1g/t Au for 300koz at McNabs East, Barimaia, WA. |
| AVE | -22.22% | 0.00% | n/a | 0 | $27.05m (verified ≥$5m) | Explained: AVE requested a **Trading Halt at 9:15am today** pending a capital-raising announcement (halt extends to Monday 21 Dec or earlier release) — header's 0 volume/0% change reflects the halt freeze; screener's -22.22%/non-zero volume is stale pre-halt data. | LISTING verified (per-company listing, this run, 9:15am). CONTENT **read**: AVE halt notice (idsId 03179810, 3,808 chars) — halt is for a capital raising, no terms disclosed. |

## Category C (traded value <$100k) — 15 rows
Count: 15. Top 5 by traded value (desc): STV $94,989 (+40%); KPO $61,583 (-16.67%); CMO $38,997 (-40%); ATV $34,935 (-16.67%); NGX $27,957 (+37.76%).

## Category D (traded value ≥$100k, verified cap <$5m) — 1 row
IFG — traded value $221,624; verified market cap $3.67m (<$5m). Catalyst context (read, see overlap table): AUD 14m potential-revenue Thai payment-gateway contract (AUD 2.35m payable upfront), announced 9:32am today.

---

## Overlap — price-sensitive announcements, W(10:15am, approx) − 45min (9:30am) through 12:33pm scan
Listing retrieved this run: 342 rows, first 12:29pm, last 7:30am (full day to scan time, not truncated). 29 price-sensitive rows fall in the 9:30am–12:33pm window.

| Time | Ticker | Title | PS | idsId | Grep result | Classification |
|---|---|---|---|---|---|---|
| 9:30am | TAT | Undrilled Spaniard high grade gold | Y | 03179842 | 0935_full.md:151 | DEDUPLICATED |
| 9:32am | IFG | AUD 14m Thai payment gateway contract | Y | 03179845 | no match (only unrelated generic IFG mention, 0815_sweep.md:31) | MISSED BY EARLIER REPORT |
| 9:33am | NMG | Lydia Drilling Results | Y | 03179846 | 0935_full.md:150 | DEDUPLICATED |
| 9:34am | STV | Swift $11.7m Sodexo order | Y | 03179848 | no match | MISSED BY EARLIER REPORT |
| 9:38am | ABX | Heavy rare earth potential, N. Tasmania | Y | 03179854 | 1015_sweep.md:34 | DEDUPLICATED |
| 9:40am | SPL | DEP HER2-Lu FIH Phase 1 trial approved | Y | 03179856 | 1015_sweep.md:35 | DEDUPLICATED |
| 9:40am | EF2 | US SEC Form 8-K | N | 03179857 | 1015_sweep.md:36 | DEDUPLICATED (non-PS) |
| 9:43am | RAU | Integra Capital takeover bid acknowledged | Y | 03179861 | 1015_sweep.md:27 | DEDUPLICATED |
| 9:44am | OLL | World Citi Group lifts investment to $750k | Y | 03179865 | no match | MISSED BY EARLIER REPORT |
| 9:48am | ORP | Up to 5.7% U3O8 rock chips, McArthur NT | Y | 03179872 | 1015_sweep.md:33 | DEDUPLICATED |
| 9:51am | ROC | RocketBoots raise for international expansion | Y | 03179878 | no match | MISSED BY EARLIER REPORT |
| 9:52am | RAC | EMILI trial ethics approval + CRO selected | Y | 03179881 | no match | MISSED BY EARLIER REPORT |
| 9:53am | BH6 | Icebreaker drilling confirms gold mineralisation | Y | 03179882 | 1015_sweep.md:32 | DEDUPLICATED |
| 9:54am | REE | IP survey defines copper targets, Niobe | Y | 03179883 | no match (0935 "REE" refs are CHW, different co.) | MISSED BY EARLIER REPORT |
| 9:55am | JLL | Trading Halt | Y | 03179886 | 1015_sweep.md:28 | DEDUPLICATED |
| 9:57am | PKY | TrialKey wins A$65,000 Vectus contract | Y | 03179888 | no match | MISSED BY EARLIER REPORT |
| 9:57am | MFD | Pause in Trading | Y | 03179889 | 1015_sweep.md:29 | DEDUPLICATED |
| 9:59am | SNM | Columbia resource grows to 1.1Moz gold | Y | 03179890 | 1015_sweep.md:26 | DEDUPLICATED |
| 10:00am | VEU | Final Distribution Announcement | Y | 03179892 | no match | MISSED BY EARLIER REPORT |
| 10:03am | GA8 | Gold intersected, Mt Stirling extension | Y | 03179897 | 1015_sweep.md:31 | DEDUPLICATED |
| 10:05am | MFD | Trading Halt (escalated from pause) | Y | 03179899 | 1015_sweep.md:29 | DEDUPLICATED |
| 10:06am | BML | High-grade silver-lead hits, mine life upside | Y | 03179904 | 1015_sweep.md:30 | DEDUPLICATED |
| 10:19am | BTE | Serowe CBM Project Update | Y | 03179923 | — | NEW |
| 11:22am | MXO | Results of Meetings | Y | 03179958 | — | NEW |
| 11:41am | GNP | Genus awarded Arrow Energy EPC framework | Y | 03179970 | — | NEW |
| 11:41am | LF1 | Dividend/Distribution - LF1 | Y | 03179971 | — | NEW |
| 11:51am | PHO | Pause in Trading | Y | 03179974 | — | NEW |
| 12:11pm | PHO | Trading Halt | Y | 03179979 | — | NEW |
| 12:23pm | DTM | Walwa Tin Project — first hole completed | Y | 03179988 | — | NEW |

Non-price-sensitive announcements in window: not individually assessed (count not separately tallied beyond EF2 above, which is non-PS but already carried as dedup context).

### Content notes on NEW / MISSED items (documents read, see Source coverage table)
- **IFG** (MISSED, D-category): **read** — AUD 10.11m staged contract (AUD 2.78m initial dev + AUD 6.25m ongoing services + AUD 1.08m card-payment dev) plus AUD 4.04m conditional extension = AUD 14.15m total potential; AUD 2.35m payable upfront. Commercially real but company cap only $3.67m — large relative move, small absolute float.
- **STV** (MISSED): **read** — $11.7m (ex-GST) purchase order from Sodexo for Wi-Fi equipment at Rio Tinto WA sites; equipment-supply only. A related, larger "Project Services" contract (design/install/commissioning) is tendered but **not yet awarded** — no contract signed for that larger piece. Materiality: confirmed equipment order is real revenue, but the bigger prize remains unconfirmed.
- **RAC** (MISSED): **read** — Sheba Medical Center granted final ethics approval for EMILI Phase 2b/3 AML trial of RC220; PSI CRO engaged (Letter of Intent only, "initial start-up project"); Veeva Systems for EDC. De-risking/administrative milestone, not efficacy data.
- **VEU** (MISSED): **read** — routine ETF final distribution notice (US$1.3805/unit), ex-date 18 Dec. Administrative, not a trading catalyst despite PS flag.
- **GNP** (NEW): **read** — Arrow Energy EPC framework agreement (via subsidiary MPK), 5-year initial term + two 1-year extensions, anticipated $100m–$150m p.a. revenue for first two years, **no minimum expenditure commitment** — revenue contingent on individual work orders Arrow may or may not issue.
- **MXO** (NEW): **read** — shareholders/optionholders voted in favour of IVE Group Australia's scheme-of-arrangement acquisition of Motio; confirms progress of an already-flagged takeover, not a new deal.
- **PHO** (NEW): **read** (12:11pm Halt doc) — halt pending a "material strategic funding agreement," terms undisclosed; Pause-in-Trading at 11:51am preceded the full halt by 20 minutes, consistent pattern with other halts this morning.
- **RAU** (DEDUP, re-read for detail): **read** — Resouro Strategic Metals (dual TSX-V/ASX) confirms it has **not received a formal offer, bid circular, or related documents** from Integra Capital; shareholders/CDI holders explicitly told to **take no action**. Materially downgrades the "takeover" framing — this is an acknowledgment of a press release, not a confirmed bid in hand.
- **JLL** (DEDUP, re-read for detail): **read** — halt reason now confirmed: pending announcement of a **convertible note placement with attaching options** (capital raising), not an operational update.
- **BML, BH6, NMG, SPL, ORD, AVE**: see Category E and prior dedup references; all independently read this run (see Source coverage).
- **BTE, LF1, DTM, OLL, ROC, REE, PKY**: headline only — not among the top-15 traded-value-prioritised documents this run; materiality **not verified**.

### Non-ASX-native catalyst check
TradingView news for ASX:DTR (Dateline Resources): newest headline is 20 Nov 2026 (acting-chairman appointment) — **no new item this run**. Web search found no Ninth Circuit ruling on the Colosseum injunction stay as of this scan; status unchanged, injunction remains in force (sources: businessnews.com.au, valuethemarkets.com, stocksdownunder.com — not ASX-primary, not independently read as documents this run). Separately, a web search surfaced a **Federal Court of Australia** matter (not US federal court) — US1 Critical Minerals (ASX:USC)/Dateline/Apex USA Resources dispute over California REE tenements — with judgment reportedly listed for **10:15am, 22 December 2026** per secondary source marketindex.com.au; **not verified against the primary ASX announcement this run**, flagged as an upcoming binary date to watch.

---

## Source coverage
| Source | Status | Notes |
|---|---|---|
| ASX todayAnns.do | OK | 342 rows, 7:30am–12:29pm, full day to scan time (Bash curl) |
| ASX per-company listing | OK | ORD, AVE, IFG fetched (2/1/3 rows resp.) |
| ASX header API | OK | ORD, IFG, AVE market cap/vol/chg fetched, HTTP 200 all |
| ASX documents | OK | 15/15 downloaded (HTTP 200), 15/15 text-extracted (pdftotext exit 0), 15/15 used |
| TradingView screener | OK | 2 calls (gainers/losers), 9+9 rows, neither truncated |
| TradingView get-symbol-data-batch | OK | 26 symbols, 0 missing |
| TradingView get-news | OK | ASX:DTR, 10 headlines, newest 20 Nov 2026 |
| Web search | OK | DTR Ninth Circuit status, USC/DTR Federal Court of Australia matter |
| Company IR / mirrors | Not accessed | Not needed — all priority documents resolved via ASX primary PDFs |

**Document table (idsId \| ticker \| pdfURL \| HTTP \| bytes \| extracted chars \| used?):**
03179732\|ORD\|.../077y64yt4p49p0.pdf\|200\|5,777,683\|178,301\|Yes
03179810\|AVE\|.../077ycrsn2l4d03.pdf\|200\|203,045\|3,808\|Yes
03179845\|IFG\|.../077yg8crjhsnqm.pdf\|200\|560,928\|25,826\|Yes
03179846\|NMG\|.../077ygbrv4smdt4.pdf\|200\|4,402,872\|145,303\|Yes
03179848\|STV\|.../077ygh5sgp07lw.pdf\|200\|309,534\|6,668\|Yes
03179856\|SPL\|.../077yh2bw67s820.pdf\|200\|197,076\|15,744\|Yes
03179861\|RAU\|.../077yhfdqnc9zhj.pdf\|200\|95,550\|5,295\|Yes
03179881\|RAC\|.../077yjvp7wtd91y.pdf\|200\|1,004,487\|20,548\|Yes
03179882\|BH6\|.../077yjxy6pzmn99.pdf\|200\|2,194,209\|122,875\|Yes
03179886\|JLL\|.../077yk6z107zy6k.pdf\|200\|379,479\|4,160\|Yes
03179892\|VEU\|.../077yknjy3bp70v.pdf\|200\|160,407\|6,163\|Yes
03179904\|BML\|.../077yljcbl009l1.pdf\|200\|2,120,925\|83,709\|Yes
03179958\|MXO\|.../077yqr4wff83fc.pdf\|200\|581,897\|12,829\|Yes
03179970\|GNP\|.../077yrpl1f756d1.pdf\|200\|210,077\|5,270\|Yes
03179979\|PHO\|.../077ysj8nnzv95l.pdf\|200\|253,076\|3,705\|Yes
(all under `https://announcements.asx.com.au/asxpdf/20261217/pdf/`)

**Tools called outside Bash/Read/Write/Edit/Glob/Grep/WebFetch/WebSearch/ToolSearch and the permitted TradingView read tools (run-screener, get-symbol-data-batch, get-news):** none.
