# ASX CATALYST SWEEP — Midday

**Date:** Tuesday 22 December 2026 (Melbourne) | **Scan time:** 12:40pm AEDT | **Previous report:** `reports/2026-12-22/1015_sweep.md`, stated window end **not given to the minute** — header said "~10:15am", body said "reviewed to ~10:11am" (both approximate, "~"). I use **W = 10:11am** (the more specific, if still approximate, in-body statement) and flag the inconsistency. Overlap re-check window: **W−45min (9:26am) through now (12:27pm, last row of today's listing retrieved)**.

**Research/screening tool only — not financial advice.** No buy/sell/entry/short language used. Facts, interpretation and speculation kept separate; unverifiable items marked **Not verified**.

**TradingView relative volume — methodology unverified** (not described as time-adjusted or a full-day ratio). **Liquidity rule:** traded value ≥ A$100,000 AND market cap ≥ A$5m. **Data timestamp:** screener queried ~12:34pm AEDT 22 Dec 2026, `update_mode="streaming"` on every returned row (both calls).

**Reconciliation:** Screener rows: gainers 12 + losers 5 = 17. A 4 + B 0 + C 13 + D 0 + E 0 = 17. ✓

---

## Category A — CONFIRMED LIQUID (traded value ≥$100k, market cap verified ≥$5m, no conflict)

| Ticker | Company | Chg | Rel.vol (TV methodology unverified) | Traded value | Mkt cap (ASX header API) | Verified catalyst | Listing time | LISTING/CONTENT | Key risk |
|---|---|---|---|---|---|---|---|---|---|
| LRV | Larvotto Resources | −31.51% (screener); header −32.19% (0.68pp diff, within tolerance) | 4.45 | A$4,520,160 | A$381.6m (verified) | A$38.8m institutional placement @ A$0.50/sh (non-underwritten) + up to A$5.0m SPP; proceeds fund Hillgrove tungsten ramp-up/working capital. Current price (A$0.50) sits exactly at placement price. | 9:35am | LISTING=verified (seen in today's listing, idsId 03181689); CONTENT=read (pdftotext, 19,500 chars) — https://announcements.asx.com.au/asxpdf/20261222/pdf/07845mq5rwsk13.pdf | Dilutive raise (~77.6m new shares); price move looks like re-rating to the placement price rather than a fundamentals shock — **not confirmed** which dominates |
| VFY | Vitrafy Life Sciences | +15.29% (screener=header, match) | 2.84 | A$332,061 | A$194.4m (verified) | US FDA device listing (Class II, 510(k)-exempt) for Guardion cryopreservation freezer, plasma validated first; company says this unlocks US commercialisation with blood-collection centres. | 8:22am (per-company listing; outside overlap window) | LISTING=verified (per-company listing, idsId 03181565); CONTENT=read (9,449 chars) — https://announcements.asx.com.au/asxpdf/20261222/pdf/0783wp1p4r5sqg.pdf | Listing ≠ commercial contracts yet; revenue timing **not verified** |
| DWG | Dataworks Group | +38.10% (match) | 5.21 | A$331,812 | A$14.5m (verified) | New A$27.6m NSW Government contract (statewide gaming self-exclusion register, DCITHS); company states EBITDA-accretive, cash-flow positive. | 8:59am (per-company listing; outside overlap window) | LISTING=verified (idsId 03181617); CONTENT=read (18,293 chars) — https://announcements.asx.com.au/asxpdf/20261222/pdf/07840gyn8hnq84.pdf | Contract execution/delivery risk; "up to" value includes 2 optional extension years, not all guaranteed |
| JAN | Janison Education | +63.98% (match) | 56.50 | A$204,214 | A$24.2m (verified) | Binding Scheme Implementation Deed with Volaris Education Australia (Volaris Group subsidiary) at **A$0.16/share cash**, a 78% premium to 18 Dec close of A$0.09; board unanimous rec; founder (~26%) intends to vote in favour. | Lodged 21 Dec 5:44pm (yesterday, after hours — not in today's listing) | LISTING=verified (per-company listing, idsId 03181404); CONTENT=read (353,361 chars) — https://announcements.asx.com.au/asxpdf/20261221/pdf/0783bd614qbj2m.pdf | Scheme subject to shareholder/regulatory/Court approval; current price (A$0.1525) still ~5% below deal value, consistent with completion-risk discount, not confirmation of close |

## Category B — CAP NOT VERIFIED
None this scan (no row cleared the A$100k traded-value test while failing the market-cap lookup).

## Category E — DATA CONFLICT
None this scan.

## Category C — traded value <A$100k (count=13; market cap not required)
Top 5 by traded value: VTX +15.85% A$94,057 | IFG +28.57% A$78,105 | E25 +17.95% A$68,170 | SP3 −16.67% A$29,678 | TMX +21.87% A$21,064.
Full set (13): VTX, IFG, E25, SP3, TMX, NAE, ECS, TR2, TON, EGA, MVL, SKN, TGH. Note: E25 and TMX both have an identified price-sensitive catalyst today (E25: A$50m NAIF financial close — see overlap table; TMX: A$445k placement) despite sitting below the liquidity threshold; the rest were not individually investigated (sub-threshold).

## Category D — traded value ≥A$100k, verified market cap <A$5m
None (every row clearing the A$100k test also cleared market cap ≥$5m — see Category A).

---

## Overlap: price-sensitive announcements, W−45min (9:26am) → now
Previous report (1015_sweep.md) covered as grouped headlines (not row-by-row, itself a gap against this run's methodology): LMG×2, BLG, VKA, MMA, and a bare list "KRR maiden drilling, ENT/PRB/QEM..., ADN/EQT/GEN/TMX/ANX/NAE..., CUE/OIL/LOT/AEL routine updates." Below, every PS item in-window gets its own row; multi-code single-document releases (same idsId) are shown once. Grouped mentions in the earlier report are marked "(grouped)" — a generic bucket mention, not a specific check of that item.

**T ≤ W (10:11am) — checked for dedup:**

| Time | Ticker | Title | idsId | Grep (earlier reports) | Classification |
|---|---|---|---|---|---|
| 9:56am | NAE | $2.5M Capital Raising and Board Appointment | 03181744 | 1015_sweep.md:34 (grouped) | DEDUPLICATED (grouped) |
| 9:56am | REP | Dividend Details | 03181743 | no match | MISSED BY EARLIER REPORT (routine) |
| 9:52am | CUE/ECH/CTP | Palm Valley Drilling Update | 03181735 | 1015_sweep.md:34 (grouped, "CUE/...routine updates") | DEDUPLICATED (grouped, weak match) |
| 9:52am | BLG | Proposed US IPO/Nasdaq Listing | 03181732 | 1015_sweep.md:29 (specific) | DEDUPLICATED |
| 9:49am | LMG | Response to ASX Query | 03181731 | no match | MISSED BY EARLIER REPORT |
| 9:46am | VKA | Accepted into US DIBC | 03181728 | 1015_sweep.md:30 (specific) | DEDUPLICATED |
| 9:45am | AMU | Lo Herma Permitting Starts | 03181726 | no match | MISSED BY EARLIER REPORT |
| 9:44am | ANX | A$9M Placement | 03181719 | 1015_sweep.md:34 (grouped) | DEDUPLICATED (grouped) |
| 9:43am | TMX | Placement Bids $445,000 | 03181714 | 1015_sweep.md:34 (grouped) | DEDUPLICATED (grouped) |
| 9:42am | LMG | First Metal at Demonstration Plant | 03181712 | 1015_sweep.md:28 (specific) | DEDUPLICATED |
| 9:42am | ADN | Appoints CEO | 03181709 | 1015_sweep.md:34 (grouped) | DEDUPLICATED (grouped) |
| 9:42am | EQT | Extension of group debt facility | 03181710 | 1015_sweep.md:34 (grouped; topic mismatch — grouped text says "capital-raising/board", not financing) | DEDUPLICATED (grouped, weak match) |
| 9:41am | EAF | Estimated Distribution Dec 2026 | 03181707 | no match | MISSED BY EARLIER REPORT (routine) |
| 9:41am | GEN | Update on A$2.56M Placement | 03181706 | 1015_sweep.md:34 (grouped) | DEDUPLICATED (grouped) |
| 9:40am | KRR | Maiden Drilling to Commence at Serendipity | 03181705 | 1015_sweep.md:34 ("KRR maiden drilling" — specific) | DEDUPLICATED |
| 9:40am | ENT | Advances Prep for Cue Rare Earths Drilling | 03181704 | 1015_sweep.md:34 (grouped) | DEDUPLICATED (grouped) |
| 9:40am | LMG | Replacement US PEA | 03181703 | 1015_sweep.md:28 (specific) | DEDUPLICATED |
| 9:39am | IFG | $2.25M upfront, Thai payment gateway | 03181702 | no match | MISSED BY EARLIER REPORT |
| 9:37am | MMA | Maronan Silver declared Coordinated Project | 03181700 | 1015_sweep.md:31 (specific) | DEDUPLICATED |
| 9:36am | QEM | Appoints CEO Rod Watt | 03181697 | 1015_sweep.md:34 (grouped) | DEDUPLICATED (grouped) |
| 9:36am | PRB | Mount Padbury Greenstone Belt Extended | 03181696 | 1015_sweep.md:34 (grouped) | DEDUPLICATED (grouped) |
| 9:35am | BRK | 1,000-Acre Milestone, Riverbend AOI | 03181691 | no match | MISSED BY EARLIER REPORT |
| 9:35am | VMM | Installation Licence Assessment to Resume | 03181690 | no match | MISSED BY EARLIER REPORT |
| 9:35am | LRV | A$38.8 Million Placement | 03181689 | no match anywhere in 0815/0935/1015 | **MISSED BY EARLIER REPORT** (today's largest traded-value mover; entirely absent from the 10:15am sweep despite lodging at 9:35am, inside its stated window) |
| 9:33am | IMI | $1m Sale Agreement, Cangai Project | 03181684 | no match | MISSED BY EARLIER REPORT |
| 9:31am | ABX | TAS Govt Support, Hydrogen Fluoride Pilot Plant | 03181682 | no match | MISSED BY EARLIER REPORT |
| 9:30am | RMY | Completion of Institutional Entitlement Offer | 03181679 | 0935_full.md:229 (specific) | DEDUPLICATED |
| 9:29am | PE1 | Dividend/Distribution | 03181672 | 0935_full.md:296 (grouped) | DEDUPLICATED (grouped) |
| 9:29am | ACP | Update of Funding and Capital Raising | 03181671 | 0935_full.md:231 (specific) | DEDUPLICATED |
| 9:28am | EIQ | Appointment of CEO | 03181669 | no match | MISSED BY EARLIER REPORT |
| 9:27am | OZR/OZF/GOV/BON/WDI/DJR/QMI/E20/SSO/STW/SFY/SLF/SYI | Distribution Estimate (one multi-code LIC/ETF-suite document) | 03181668 | STW/SFY/SLF in 0935_full.md:296 (grouped); other 10 codes no match | STW/SFY/SLF DEDUPLICATED (grouped); OZR/OZF/GOV/BON/WDI/DJR/QMI/E20/SSO/SYI MISSED BY EARLIER REPORT (routine distribution estimates, not individually material) |
| 9:27am | NGX | Erongo Gold Project Expands by 30% | 03181665 | 0935_full.md:247 (specific) | DEDUPLICATED |

**T > W (10:11am) — NEW (never "missed"):**

| Time | Ticker | Title | idsId | Classification / note |
|---|---|---|---|---|
| 12:04pm | MPP | Directors' Statement re Takeover | 03181804 | NEW. Not read this scan (document budget exhausted); relates to the already-known Amari bid per `0935_full.md:153` — **not re-verified** whether terms changed |
| 11:39am | SND | Saunders Secures $70m in Contract Awards | 03181796 | NEW. Headline only — **not accessed** |
| 11:19am | SDF | Scheme of Arrangement Approved by Court and is Effective | 03181788 | NEW. CONTENT=read (13,251 chars) — https://announcements.asx.com.au/asxpdf/20261222/pdf/0784f3ppd0y9ly.pdf. Confirms NSW Supreme Court approved the scheme and it is now legally effective — resolves the binary watch item flagged unresolved in `0815_sweep.md` and `1015_sweep.md`. Deal terms (A$6.00/sh) carried forward from `0935_full.md:40`, **not re-verified** this run |
| 11:19am | ECH/CTP/CUE | Echelon PV Drilling Update | 03181787 | NEW. Headline only — **not accessed** (distinct document from the 9:52am Palm Valley update above, same tickers) |
| 11:15am | RNU | Exploration Update (Marree/Bruce, Eyre Peninsula) | 03181783 | NEW. CONTENT=read (62,067 chars) — https://announcements.asx.com.au/asxpdf/20261222/pdf/0784dr7b3xyp18.pdf. Pre-drilling site visits/heritage surveys for 2027; a A$312,500 PACE Minerals grant will co-fund Flat Hill drilling. Early-stage, not a drill result |
| 11:01am | BPG | Blackpearl sells non-core New Old Stamp, retains data access | 03181779 | NEW. Headline only — **not accessed** |
| 10:40am | E25 | Element 25 Achieves Financial Close, A$50M NAIF Facility (Butcherbird Expansion) | 03181765 | NEW. CONTENT=read (15,642 chars) — https://announcements.asx.com.au/asxpdf/20261222/pdf/0784c8l4vxxhc2.pdf. A$42.5m term + A$7.5m cost-overrun facility, non-dilutive; also appears in screener Category C (+17.95%, TV A$68,170, below liquidity threshold) |
| 10:30am | KKC | Dividend/Distribution | 03181761 | NEW. Headline only — **not accessed** (routine) |
| 10:22am | YRL | Giedi Prime Air-core Drilling Identifies Gold Targets | 03181757 | NEW. Headline only — **not accessed** |

Non-price-sensitive announcements in the same 9:26am–12:27pm window: not individually assessed (count not separately tallied this run — the parser filtered to price-sensitive rows only; full-window row count was 354 total today, 104 price-sensitive today).

---

## Additional document reads (for Category A / high-interest overlap items only)
| Ticker | Headline | idsId/doc | Key fact extracted |
|---|---|---|---|
| LMG | First Metal at Demonstration Plant | 078477ztkn2jhj.pdf | Confirms first magnesium metal (not just MgO) produced in commercial-scale retorts at Latrobe Valley, meeting guidance of "first metal by end of 2026" — genuine operational milestone, now CONTENT=read (was headline-only in 1015_sweep.md) |
| BLG | Proposed US IPO/Nasdaq Listing | 07848p53fmxtjm.pdf | Public filing of Form F-1 with SEC; targeting US$20m gross proceeds; Nasdaq Capital Market ADS listing; EGM in Jan 2027 required. Confirms the claim flagged "entirely unverified" in `1015_sweep.md:29` — now CONTENT=read |
| VKA | Accepted into US DIBC | 07848cp5xq8b5m.pdf | Viking's US subsidiary (Viking Tungsten LLC) admitted to the Dept-of-Defense-backed Defense Industrial Base Consortium; access to solicitations/funding, not a funding commitment itself. Confirms `1015_sweep.md:30` — now CONTENT=read |
| ANX | A$9M Placement | 07847r33zmg548.pdf | Firm commitments for A$9.0m at A$0.023/sh, incl. A$0.30m director participation (subject to shareholder approval); tied to Whim Creek FID progress and a separate US$50m financing proposal |
| GEN | Update on A$2.56M Placement | 07846tzmn1c1nx.pdf | **Not a routine update — negative substance behind a neutral headline.** Subscriber Renuka (associated with a substantial shareholder) has flagged a "material adverse matter" re the Baniaka mining permit during due diligence; completion is now conditional/at risk. Materiality test: headline reads procedural, content shows the financing is in doubt |
| MMA | Maronan Silver declared Coordinated Project | 07846dhr9707nq.pdf | QLD Coordinator-General declared Maronan Silver a "coordinated project" — streamlines environmental-assessment pathway toward a Mining Lease; not a resource/reserve upgrade itself |
| KRR | Maiden Drilling to Commence at Serendipity | 07846rqp24q1df.pdf | ~1,500m RC drilling planned for **February 2027** (not imminent) targeting Au/Cu at Tennant Creek, NT; early-stage exploration news |
| TMX | Placement Bids $445,000 | 07847d8409hckv.pdf | Small raise (~11.1m shares @ $0.04 + options); Executive Director subscribed $200k (shareholder approval pending) |

---

## Non-ASX-native catalyst check (one explicit search this scan)
Searched: US1 Critical Minerals / Dateline Resources federal court matter. Finding: this involves **two separate, distinct proceedings** — (1) US1 v. Baghdadi in the **Federal Court of Australia** (tenement dispute, originally filed Dec 2025, hearing previously set for 23 Dec — an Australian, not US, court), and (2) a genuinely US-federal matter: the **Ninth Circuit Court of Appeals** stay-motion proceedings over an August 2026 US District Court (Central District of California) preliminary injunction halting Dateline's Colosseum mine (National Parks Conservation Association v. Dateline/US Govt), with both Dateline and the US Justice Department having filed notices of appeal and stay motions. **No December 2026 ruling found in either matter** via this search. Today's ASX listing shows only a 9:16am USC trading halt (idsId 03181642) and no DTR announcement at all today; DTR's most recent is a 21 Dec 9:22am trading halt. Carried forward from `0815_sweep.md`/`0935_full.md`/`1015_sweep.md`, **not re-verified** beyond confirming the halts are still showing — this remains an open watch item, source: web search (Earthjustice, Kalkine, MiningNews, StocksDownUnder — no primary court-filing access attempted this scan).

---

## Source coverage

| Source | Status | Notes |
|---|---|---|
| ASX todayAnns.do listing | OK | curl, 630,890 bytes, HTTP 200; 354 rows parsed, 7:30am–12:27pm, full day to date (not partial) |
| ASX per-company listings (LRV/VFY/DWG/JAN/USC/DTR) | OK | curl, HTTP 200 each |
| ASX header API (market cap) | OK | 4/4 lookups succeeded (LRV, VFY, DWG, JAN) |
| ASX documents (PDF) | OK | 15 attempted, 15 downloaded (HTTP 200), 15 text-extracted (pdftotext exit 0), 15 used as basis for a "read" label. Table below |
| TradingView screener | OK | Both calls succeeded; neither hit the 40-row cap (12 and 5 rows) — not truncated. `market_cap_basic` blocked ("cannot be offered within TradingView") — used ASX header API instead per rule |
| TradingView get-news / get-news-story | Not used this scan | Document-ladder reads (ASX PDFs) were sufficient and prioritised within the 15-document budget; no slots remained for supplementary news pulls |
| Web search (non-ASX-native) | OK | 1 search run, see above; no company IR sites or mirrors needed this scan |

**Document table (idsId | ticker | pdfURL | HTTP | bytes | extracted chars | used):**
| idsId | Ticker | pdfURL | HTTP | Bytes | Extracted chars | Used |
|---|---|---|---|---|---|---|
| 03181689 | LRV | .../07845mq5rwsk13.pdf | 200 | 211,488 | 19,500 | Yes |
| 03181565 | VFY | .../0783wp1p4r5sqg.pdf | 200 | 285,498 | 9,449 | Yes |
| 03181617 | DWG | .../07840gyn8hnq84.pdf | 200 | 275,974 | 18,293 | Yes |
| 03181404 | JAN | .../0783bd614qbj2m.pdf | 200 | 1,748,840 | 353,361 | Yes |
| 03181788 | SDF | .../0784f3ppd0y9ly.pdf | 200 | 482,393 | 13,251 | Yes |
| 03181712 | LMG | .../078477ztkn2jhj.pdf | 200 | 901,904 | 13,497 | Yes |
| 03181732 | BLG | .../07848p53fmxtjm.pdf | 200 | 272,455 | 9,768 | Yes |
| 03181728 | VKA | .../07848cp5xq8b5m.pdf | 200 | 133,060 | 5,930 | Yes |
| 03181719 | ANX | .../07847r33zmg548.pdf | 200 | 192,960 | 11,334 | Yes |
| 03181765 | E25 | .../0784c8l4vxxhc2.pdf | 200 | 671,926 | 15,642 | Yes |
| 03181706 | GEN | .../07846tzmn1c1nx.pdf | 200 | 215,254 | 7,033 | Yes |
| 03181700 | MMA | .../07846dhr9707nq.pdf | 200 | 489,488 | 14,847 | Yes |
| 03181705 | KRR | .../07846rqp24q1df.pdf | 200 | 3,736,467 | 70,404 | Yes |
| 03181714 | TMX | .../07847d8409hckv.pdf | 200 | 159,380 | 3,543 | Yes |
| 03181783 | RNU | .../0784dr7b3xyp18.pdf | 200 | 10,866,637 | 62,067 | Yes |

All 15 documents: downloaded 15/15, text-extracted 15/15, used 15/15. Document budget (max 15/scan) fully used; MPP/SND/ECH-CTP-CUE(11:19am)/BPG/KKC/YRL were headline-only this scan due to budget exhaustion — prioritised by traded value (where available) then apparent materiality, since most overlap-window items have no screener price data to rank by.

**Gaps:** No trading-halt-specific list page was fetched separately; halt status inferred from per-company listings for USC/DTR only. get-news/get-news-story tools (TradingView) were not called this scan.

**Tools used outside Bash/Read/Write/Edit/Glob/Grep/WebFetch/WebSearch/ToolSearch and the TradingView read tools (run-screener, get-screener-columns): none.**
