# ASX MIDDAY SWEEP

**Date:** Thursday, 3 December 2026 **Scan time:** 12:50pm AEDT (Melbourne) **Window checked to:** 12:43pm
**Previous report:** `reports/2026-12-03/1016_sweep.md`, actual window end **W = 10:14am** (its own text: "9:40–10:14am window")
**Listing retrieval:** Bash curl of `todayAnns.do`, 311 rows, 7:30am–12:39pm, not truncated.
**TradingView screener data timestamp:** ~12:45–12:46pm AEDT; `update_mode` = "streaming" on all rows.
**Relative volume field:** TradingView relative volume — methodology unverified (not time-adjusted, not a full-day ratio by any confirmed definition).
**Liquidity rule:** traded value (A$) = close×volume ≥ A$100,000 AND market cap ≥ A$5m.

**Reconciliation:** Screener rows: gainers 11 + losers 7 = 18; A 4 + B 0 + C 14 + D 0 + E 0 = 18.

*Research/screening tool only. Not financial advice — no buy/sell/enter/short calls.*

---

## Category A — CONFIRMED LIQUID

| Ticker | Company | Chg% | Rel.vol (TV, unverified) | Traded value A$ | Mkt cap (ASX header) | Catalyst | Listing time | LISTING/CONTENT | Key risk |
|---|---|---|---|---|---|---|---|---|---|
| SLB | Stelar Metals | +33.33% | 5.95 | 473,140 | $19.6m | **UNEXPLAINED** — no ASX lodgement today (per-company feed: last item 1 Dec), no dated news today via TradingView get-news (latest 3 Aug) | n/a | — | Thin, illiquid microcap; move unexplained by any source checked |
| LKO | Lakes Blue Energy | −28.30% | 4.04 | 266,373 | $26.5m | Wombat-5 perforation/flowback update (not flagged price-sensitive by ASX): well flowing 20,000–50,000 scfd gas, still returning completion fluid. **Interpretation (not fact):** modest/variable flow rate after "160m of strong gas shows" while drilling may read as a disappointing flowback test, consistent with the sell-off — not stated as fact by the company | 10:23am | LISTING verified / CONTENT read — asxpdf 077f5kgglnmw9q.pdf | Early-stage well test; no reserve or production conclusion drawn in the release itself |
| VBC | Verbrec | +16.13% | 4.66 | 186,356 | $47.5m | **UNEXPLAINED** — ASX per-company feed (week) returned "No announcements"; no dated news today | n/a | — | Illiquid-ish mover with no disclosed cause found |
| SHO | SportsHero | +17.14% | 5.34 | 176,346 | $32.0m | **UNEXPLAINED** — last ASX lodgement 1 Dec (admin notices); no dated news today (latest TradingView item 10 Nov) | n/a | — | Move unexplained by sources checked |

## Category B — CAP NOT VERIFIED
None (0 rows).

## Category C / D
**C (traded value < A$100k): 14 rows.** Top 5: VR8 +30.0% ($74,673) · AN1 +33.33% ($51,510, *see overlap table — special dividend/governance resolution, price-sensitive*) · BPH +50% ($46,515) · TEM −25% ($24,853) · SMX −16.67% ($20,000).
**D (cap < $5m): 0 rows.**

## Category E — DATA CONFLICT
None (0 rows).

---

## Overlap evidence (W−45min = 9:29am, through 12:43pm) — every price-sensitive lodgement, individually

| Time | Ticker | idsId | Headline | Grep result | Classification |
|---|---|---|---|---|---|
| 9:29am | AXL | 03174473 | Axel ISR field-trial $3M fully committed | `0940_full.md:226,245,295` | DEDUPLICATED |
| 9:31am | CQT | 03174479 | Trading Halt | `0940_full.md:223,296` | DEDUPLICATED |
| 9:35am | AN1 | 03174481 | Withdrawal of s203D/249D notices, special dividend | no match | **MISSED** — read (077f0d8dkpt3vj.pdf): spill-meeting withdrawn, 0.3¢/sh special unfranked div (~$2.98m), Pevcic→Chair |
| 9:36am | WMG | 03174489 | Sighter metallurgical testwork, saleable Ni concentrate | no match | **MISSED** — read: 12%+ Ni concentrate, Mt Keith-style flowsheet, early-stage proof-of-concept |
| 9:39am | AGE | 03174493 | Uranium mineralisation extension at Samphire | no match | **MISSED** — read: resource extends ~1.6km south of Blackbush; incremental, feeds future MRE |
| 9:41am | SGQ | 03174495 | Araxa testwork, 27% TREO feed | `1016_sweep.md:41` | DEDUPLICATED |
| 9:43am | IMU | 03174499 | Complete response, mantle cell lymphoma | `1016_sweep.md:42` | DEDUPLICATED |
| 9:46am | ERE | 03174506 | HoA to acquire Korsbäck (Finland REE) | no match | **MISSED** — read: non-binding HoA, €15k signing + milestones, historical hole 3.0m@1.62% TREO |
| 9:46am | DAL | 03174505 | Dalaroo raises A$4.75m, Bondoukou drilling | ticker "DAL" appears in prior reports re a *different* matter (multi-day halt status carried from 1 Dec), not this announcement — content not matched | **MISSED** (this specific content) — read: firm $4.75m placement @ $0.082, funds ~20,000m drilling after 18m@7.31g/t Au discovery; likely resolves the halt flagged unresolved since 1 Dec in `reports/2026-12-01…/2026-12-02…` sweeps (not independently re-verified as the same halt event this run) |
| 9:47am | EPM | 03174509 | Traxys Greenland REE cooperation | `1016_sweep.md:39` | DEDUPLICATED |
| 9:48am | MTH | 03174513 | Pause in Trading | `1016_sweep.md:33,52` | DEDUPLICATED |
| 9:48am | ODE | 03174512 | CEO appointment | no match | **MISSED** — read: ex-Cygnus Metals CEO hired; management signal only, no resource/financial event |
| 9:48am | AMN | 03174510 | Trading Halt | `1016_sweep.md:32,52` | DEDUPLICATED |
| 9:50am | GTI | 03174516 | Seniors Card rewards store expansion | no match | **MISSED** — read: company states "financial impact cannot yet be reliably quantified" |
| 9:51am | MVF | 03174517 | Pause in Trading | `1016_sweep.md:31,52` | DEDUPLICATED |
| 9:52am | PIM | 03174518 | Completes APT Tungsten acquisition | `1016_sweep.md:40` | DEDUPLICATED |
| 9:59am | MVF | 03174530 | Trading Halt | `1016_sweep.md:31` (same row) | DEDUPLICATED |
| 10:16am | MTH | 03174545 | Trading Halt | T > W | **NEW** — read: halt explicitly for "a material capital raising," pending to Mon 7 Dec |
| 10:35am | RCE | 03174556 | Phase 3 recruitment/Indonesian regulatory update | T > W | **NEW** — read: enrolment >130 (was 90, 20 Oct); DMC reviews unblinded 75-pt dataset "later this month" — real catalyst (DMC outcome) still pending |
| 10:47am | WAF | 03174559 | Drill hit 33m@5.9g/t below M5 South | T > W | **NEW** — read: incl. 8m@40.2g/t/1m@300.8g/t; feeds Q1-2027 resource update; incremental for a producing miner |
| 11:39am | CTO | 03174575 | Bidder's statement, Renaissance US | T > W | **NEW** — read: binding off-market bid for 14.25% of Citigold only, register date 7 Dec |
| 11:41am | GEN | 03174576 | A$2.56m placement, "strategic investor" | T > W | **NEW** — read: placement to Renuka, an associate of existing 19.9%-holder Mr Barot, at 4.4% VWAP premium; follows prior $3.0m+$1.0m related-party funding — recurring related-party pattern, not an independent new investor |
| 11:53am | EPI | 03174579 | DETECT study, 125th patient | T > W | **NEW** — read: operational enrolment milestone, no efficacy data, target 210 by June 2027 |
| 12:14pm | ADX | 03174596 | ADXOC reinstatement to quotation | T > W | **NEW** — read: routine ASX Supervision administrative notice |
| 12:35pm | EIG | 03174601 | EIGA November distribution | T > W | **NEW** — read: scheduled fund distribution, 1.785¢/unit, routine |

Non-price-sensitive lodgements in the 9:29am–12:43pm window: not individually assessed (count not separately tallied this run; included in the 311 total rows retrieved).

**Non-ASX-native catalyst check:** WebSearch run for US federal court/agency/foreign-regulatory action affecting ASX resource/critical-minerals names. No December-2026-dated new ruling/filing found. Background-only: Dateline Resources/Colosseum (Ninth Circuit appeal, unchanged), ioneer Rhyolite Ridge, Resolution Copper — all pre-dating this window, consistent with prior reports. Also checked US1 Critical Minerals (ASX:USC) Federal Court of Australia matter re Apex USA tenement dispute — latest located update June 2026, nothing new found.

---

## Source coverage

| Source | Status | Detail |
|---|---|---|
| ASX todayAnns listing | OK | curl, 311 rows, 7:30am–12:39pm |
| ASX per-company listings | OK | Used for SLB/LKO/VBC/SHO + all overlap tickers; VBC returned "No announcements" |
| ASX header API (market cap) | OK | All 4 qualifying Cat-A lookups succeeded first attempt |
| TradingView screener/news | OK | 2 screener calls (18 rows, no truncation), get-news for SLB/SHO/VBC/overlap tickers |
| ASX documents | OK | 15/15 downloaded (HTTP 200), 15/15 text-extracted (pdftotext), 15/15 used as "read" basis — see table below |
| Company IR / mirrors | Not needed | All documents resolved via ASX pdfURL directly |
| Web search (non-ASX-native) | OK | No new Dec-2026 filing found |

**Document table (overlap-item PDFs; root `https://announcements.asx.com.au/asxpdf/20261203/pdf/`):**

| idsId | Ticker | File | HTTP | Bytes | Extracted chars | Used |
|---|---|---|---|---|---|---|
| 03174545 | MTH | 077f5138370lbf.pdf | 200 | 251,057 | 2,950 | Y |
| 03174556 | RCE | 077f5xn0lxvzsv.pdf | 200 | 323,371 | 6,981 | Y |
| 03174559 | WAF | 077f66n11qkj4l.pdf | 200 | 5,366,357 | 193,245 | Y |
| 03174575 | CTO | 077f7ny19yfnsc.pdf | 200 | 984,000 | 197,518 | Y |
| 03174576 | GEN | 077f7rdvk9wr5q.pdf | 200 | 255,643 | 13,317 | Y |
| 03174579 | EPI | 077f81fd93qqty.pdf | 200 | 106,148 | 6,436 | Y |
| 03174596 | ADX | 077f9bxp8ftc3f.pdf | 200 | 96,158 | 732 | Y |
| 03174601 | EIG | 077f9v5p1qk1x3.pdf | 200 | 82,455 | 6,550 | Y |
| 03174481 | AN1 | 077f0d8dkpt3vj.pdf | 200 | 114,819 | 8,757 | Y |
| 03174489 | WMG | 077f0yfjfhr60v.pdf | 200 | 1,197,360 | 72,053 | Y |
| 03174493 | AGE | 077f17g54wvls0.pdf | 200 | 1,931,960 | 106,377 | Y |
| 03174506 | ERE | 077f25fkmt4p7x.pdf | 200 | 13,035,381 | 70,386 | Y |
| 03174505 | DAL | 077f239my7g43r.pdf | 200 | 308,071 | 17,863 | Y |
| 03174512 | ODE | 077f2lfrw965jd.pdf | 200 | 286,000 | 7,306 | Y |
| 03174516 | GTI | 077f2w95vv7xyl.pdf | 200 | 102,280 | 3,457 | Y |
| — | LKO | 077f5kgglnmw9q.pdf | 200 | 418,684 | 3,474 | Y |

No tool errors encountered this run.

**Tools called outside Bash/Read/Write/Edit/Glob/Grep/WebFetch/WebSearch/ToolSearch and the TradingView read tools: none.**
