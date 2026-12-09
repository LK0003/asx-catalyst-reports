# ASX SWEEP — 9 December 2026, scan time 12:50pm AEDT (Melbourne)

**Previous report:** `reports/2026-12-09/1015_sweep.md` — stated window end W = **10:11am AEDT** ("9:40am–10:11am AEDT")
**Data timestamp:** TradingView screener queried ~12:43pm AEDT; `update_mode: streaming` on all rows
**Relative volume:** TradingView relative volume (`relative_volume_10d_calc`) — methodology unverified; not described as time-adjusted or full-day
**Liquidity rule:** traded value ≥ A$100,000 AND market cap ≥ A$5m
**Reconciliation:** Screener rows: gainers 12 + losers 15 = 27; A 5 + B 0 + C 21 + D 0 + E 1 = 27

Research/screening tool, not financial advice. Nothing below is a recommendation to buy, sell, enter or short anything.

---

## Category A — CONFIRMED LIQUID movers

| Ticker | Company | Change | Rel. vol (TV, unverified) | Traded value | Mkt cap (ASX header) | Catalyst | Listing time | LISTING/CONTENT | Key risk |
|---|---|---|---|---|---|---|---|---|---|
| AR9 | archTIS | +16.67% | 2.52x | A$204,170 | A$43.5m | **UNEXPLAINED — RESEARCH REQUIRED.** No ASX announcement in today's listing or AR9's past-week per-company listing (only routine director's-interest/unquoted-securities notices, 3–8 Dec). TradingView news: latest AR9-specific item is a 7 Dec 2026 sector piece ("Australian cyber stocks extend rally"), 2 days old, not today. | n/a | LISTING: verified (today's full listing, 299 rows, no AR9 row) · CONTENT: not accessed (no doc exists to fetch) | Move may be pure sector momentum (ASX cyber-security names), not company-specific; could reverse without a filed catalyst |
| AEM | Advanced Engineered Materials | +20.41% | 5.50x | A$178,289 | A$144.4m | **UNEXPLAINED — RESEARCH REQUIRED.** AEM's past-week ASX per-company listing returned "No announcements." TradingView news: latest dated item 2 Dec 2026 (HPA/semiconductor demand pipeline), a week old. | n/a | LISTING: verified (today's full listing has no AEM row) · CONTENT: not accessed (no doc exists) | Possible read-through from HPA/semiconductor sector sentiment; no fresh company filing found this scan |
| MX1 | Micro-X | +26.09% | 11.64x | A$157,605 | A$17.3m | "Micro-X to advance Full-Body CT after PARADIGM Phase One" — **mixed, not simply positive**: final ARPA-H Phase One payment (~US$923,000) received, but Micro-X **was not selected** to continue into PARADIGM's next funding phase; company frames this as low-impact since it retains full IP and is redeploying engineers to Head CT/FDA 510(k) and RoverX (24 Rover units ordered since July) | 9:15am | LISTING: verified (today's listing, idsId 03176774) · CONTENT: read (PDF text extracted, facts above) | Loss of ARPA-H next-phase funding is a real negative buried under a positive-sounding headline — materiality test flag |
| OLY | Olympio Metals | −33.33% | 83.72x | A$100,392 | A$5.06m | Placement + SPP: $820,000 firm-commitment placement at $0.013/share (2 tranches) + SPP to raise up to a further $1.5m, 1-for-2 free attaching options at $0.03 exp. 3yrs — funds Jacknife (Idaho) and Bousquet (Quebec) | 9:12am | LISTING: verified (idsId 03176766) · CONTENT: read | Standard dilutive capital raise; explains the drop cleanly |
| EGR | EcoGraf | +21.21% | 8.57x | A$100,046 | A$79.7m | European Commission formally granted Epanko (Tanzania) **Strategic Project status** under the EU Critical Raw Materials Act — one of 19 non-EU projects selected from 68 applications (8 Dec 2026 EU announcement); supports financing/offtake discussions with European institutions | 9:50am | LISTING: verified (idsId 03176819) · CONTENT: read this run (PDF text extracted) — **carried forward from `1015_sweep.md:24`**, that report flagged it "not verified" for mechanics; this run confirms the EU-selection figures (19 of 68) from the primary document | De-risking/status event, not a funding or offtake commitment yet |

## Category E — DATA CONFLICT (excluded from confirmed movers)

| Ticker | Traded value | Conflict | Catalyst | Listing/Content |
|---|---|---|---|---|
| PIL | A$486,067 | TradingView screener shows +33.33% change; ASX header (markitdigital) shows +25.00% — diff 8.33pp (>5pp threshold). PIL's per-company listing shows **no halt notice** for today — this looks like a cross-source timing/calc discrepancy, not a trading halt. Volumes agree closely (60.76m screener vs 60.67m header). | "Record November: Income Up 68% as Payments Processed Double to A$1.15 Billion" — Nov income attributable to Peppermint Bizmoto A$543,119 (+68% on Oct); gross processing fees +80% to A$4.14m; A$1.15bn processed (double Oct) from 72m transactions; merchant deposits +106% to 26.4bn (Philippines P2M payments) | LISTING: verified (idsId 03176641, 8:19am) · CONTENT: read (PDF extracted, facts above) |

## Category B — none this scan (all 6 traded-value≥$100k candidates had market cap obtainable)

## Category C (traded value < A$100,000) — 21 rows; top 5 by traded value
RLC +33.33% A$20,576 · NRL +16.67% A$18,994 · SP8 +20.00% A$18,096 · CR3 −20.00% A$14,793 · AVW −20.00% A$14,198

## Category D — none this scan

---

## Overlap: ASX listing re-checked from 9:26am (W−45min) through 12:43pm scan time, 299 total rows retrieved 7:30am–12:42pm (full day, not truncated). 31 price-sensitive announcements fall in this window.

| Time | Ticker | Headline | idsId | Grep result | Classification |
|---|---|---|---|---|---|
| 9:27am | ACM | District Scale Potential at Riqueza Cu Au Ag Project | 03176794 | no match | MISSED BY EARLIER REPORT — headline only, not accessed this run |
| 9:30am | OSL | Trading Halt | 03176796 | `0935_full.md:253` (9:30am, exact match) | DEDUPLICATED |
| 9:36am | DCO | DCOR Estimated Distribution November 2026 | 03176800 | no match | MISSED BY EARLIER REPORT — headline only |
| 9:40am | MP1 | Cyber Security Incident | 03176805 | `0935_full.md:87-106` | DEDUPLICATED |
| 9:40am | AVW | Broad Gold Zones – New High-Grade Target at Sirdar | 03176806 | no match | MISSED BY EARLIER REPORT — headline only |
| 9:41am | NRX | Drilling Underway at Rosy Copper, Namibia | 03176808 | no match | MISSED BY EARLIER REPORT — headline only |
| 9:45am | AVM | Trading Halt | 03176811 | `1015_sweep.md:20` (exact match) | DEDUPLICATED |
| 9:47am | ADR | Investor Presentation | 03176814 | no match (ADR mentions found are for 9:05am halt / 10:02am items only) | MISSED BY EARLIER REPORT — headline only |
| 9:48am | MP1 | Response to ASX Price Query | 03176816 | `1015_sweep.md:41` (exact match) | DEDUPLICATED |
| 9:50am | EGR | EU Grants Strategic Project Status to Epanko | 03176819 | `1015_sweep.md:24` (exact match) | DEDUPLICATED — content read this run, see Category A |
| 9:52am | BM8 | Trading Halt | 03176826 | `1015_sweep.md:47` (grouped mention only, no detail) | DEDUPLICATED (cursory) |
| 9:52am | NRL | Final Infill Results Extend Barje High-Grade South | 03176825 | `1015_sweep.md:46` | DEDUPLICATED |
| 9:53am | RNU | Renascor Produces Battery-Grade PSG from Siviour Graphite | 03176829 | `1015_sweep.md:32` | DEDUPLICATED |
| 9:55am | NTU | Treasurer Commences Civil Penalty Proceedings | 03176833 | `1015_sweep.md:28` | DEDUPLICATED |
| 9:55am | IXR | IXR Completes Successful $8.4 Million Placement | 03176831 | no match | MISSED BY EARLIER REPORT — **content read this run**: $8.4m placement at $0.27/share incl. $3.0m strategic stake from Argentem Creek Partners; funds Belfast Commercial/Demo Plant, Makuutu, Viridion JV; $0.4m director participation |
| 9:57am | TAT | Pause in Trading | 03176836 | `1015_sweep.md:47` (grouped mention only) | DEDUPLICATED (cursory) |
| 9:58am | CTS | FDA Pre-Submission request lodged | 03176842 | no match | MISSED BY EARLIER REPORT — headline only |
| 9:58am | SMI | New High-Grade Lens Keeps Growing | 03176837 | no match | MISSED BY EARLIER REPORT — headline only |
| 9:59am | HZR | M Resources Invests in HZR, Expands Collaboration | 03176843 | `1015_sweep.md:38` | DEDUPLICATED |
| 10:02am | ADR | Prospectus | 03176846 | `1015_sweep.md:35` | DEDUPLICATED |
| 10:02am | ADR | Placement and AREO Offer to Raise up to $6.0 million | 03176845 | `1015_sweep.md:35-36` | DEDUPLICATED |
| 10:04am | MTH | Mithril Closes Fully Subscribed Placement to Raise A$8.05 Million | 03176847 | no match | MISSED BY EARLIER REPORT — **content read this run**: 57,523,295 shares at A$0.14; first tranche ~A$6.55m under existing capacity; follows 4 Dec announcement |
| 10:42am | MTH | Reinstatement to Quotation | 03176862 | n/a (after W) | NEW — content read: suspension lifted following the capital-raising announcement above |
| 10:47am | TAT | Trading Halt | 03176867 | n/a (after W) | NEW — content read: halt at TAT's own request pending an announcement, reason not disclosed in notice |
| 10:54am | PME | PME signs 5-year A$83M Open Archive deal with Sutter Health | 03176872 | n/a (after W) | NEW — content read: Visage Imaging (PME's US subsidiary) signs 5-yr, A$83m Visage 7 \| Open Archive deal with Sutter Health; adds to existing Visage 7 Viewer implementation; transaction-based pricing with "potential upside"; PME is not a 15%+ mover today |
| 11:09am | EXR | Letter to Shareholders | 03176877 | n/a (after W) | NEW — content read: Elixir Energy independent NED discloses a s.249D requisition notice from substantial shareholder Omega Oil and Gas seeking a general meeting to remove the Non-Executive Chair — boardroom dispute, not an operational catalyst |
| 11:34am | CLA | Security Class Reinstatement to Quotation – CLAO | 03176890 | n/a (after W) | NEW — content read: one listed security class (CLAO) reinstated after Listing Rule 2.5 compliance; routine |
| 11:43am | ORT | Pause in Trading | 03176894 | n/a (after W) | NEW — content read: temporary pause pending further announcement, no reason given |
| 11:47am | HAS | Management Changes | 03176896 | n/a (after W) | NEW — content read: Hastings Technology Metals downsizes Perth office as focus shifts to Thailand hydromet plant (Yangibana under care and maintenance) |
| 11:51am | OLL | OLL Raises $1.59 Million from Placements & Entitlement Offer | 03176897 | n/a (after W) | NEW — content read: $930k Nov placement + $661,110 entitlement offer (incl. $525k from largest holder ECA); new shares trade from 14 Dec |
| 12:11pm | ORT | Trading Halt | 03176908 | n/a (after W) | NEW — content read: halt at ORT's own request pending an announcement (follows the 11:43am pause above), reason not disclosed |

Non-price-sensitive announcements in the same window: not individually assessed (count not separately tallied this run — out of scope given the 31 price-sensitive rows already itemised).

**MISSED BY EARLIER REPORT total: 9** (ACM, DCO, AVW, NRX, ADR 9:47am, IXR, CTS, SMI, MTH 10:04am). None of these are category A/B/E movers; AVW is category C.

---

## Price queries / aware letters
No new ASX price-query response in this window beyond MP1's 9:48am response (deduplicated above, content not re-read this run — carried forward from `1015_sweep.md:41`, not re-verified).

## Non-ASX-native catalyst check
Web search run for US federal court/agency action against ASX-linked critical-minerals companies. Only dated development found: Dateline Resources (DTR)/Colosseum (California rare-earths-gold project) — District Court denied stay applications from both DTR and the US Government against the 10 August 2026 injunction; most recent dated coverage found is from late September 2026, nothing dated to today's window. DTR is not a mover in today's screen. **No new dated development found for 9 Dec 2026** — absence of a hit is not proof nothing happened; search-indexing lag is a known limitation (per prior reports).

## Source coverage

| Source | Status | Notes |
|---|---|---|
| ASX todayAnns listing | OK | curl, 535,981 bytes, 299 rows parsed, 7:30am–12:42pm, not truncated |
| ASX per-company listing | OK | AR9, AEM (no announcements), PIL (used for context) |
| ASX header API (market cap) | OK | 6/6 lookups succeeded (PIL, AR9, AEM, MX1, OLY, EGR) |
| ASX documents | OK | 15/15 downloaded, 15/15 text-extracted, 15/15 used — see table below |
| TradingView screener | OK | 2 calls, 12+15 rows, not truncated |
| TradingView news | OK | AR9, AEM checked, no same-day hits |
| Web search | OK | 1 search, non-ASX-native catalyst check, no dated hit for today |
| Company IR / mirrors | Not needed | All documents served directly from announcements.asx.com.au |

**Documents: 15 downloaded (HTTP 200) / 15 text-extracted (pdftotext exit 0) / 15 used**

| idsId | Ticker | HTTP | Bytes | Extracted chars | Used |
|---|---|---|---|---|---|
| 03176641 | PIL | 200 | 454,887 | 14,447 | Yes |
| 03176774 | MX1 | 200 | 387,760 | 13,114 | Yes |
| 03176766 | OLY | 200 | 356,385 | 13,189 | Yes |
| 03176819 | EGR | 200 | 271,293 | 7,696 | Yes |
| 03176847 | MTH | 200 | 205,984 | 17,515 | Yes |
| 03176862 | MTH | 200 | 84,475 | 790 | Yes |
| 03176867 | TAT | 200 | 412,418 | 3,718 | Yes |
| 03176872 | PME | 200 | 184,117 | 6,457 | Yes |
| 03176877 | EXR | 200 | 274,239 | 19,460 | Yes |
| 03176890 | CLA | 200 | 95,839 | 742 | Yes |
| 03176894 | ORT | 200 | 114,353 | 536 | Yes |
| 03176896 | HAS | 200 | 220,007 | 1,182 | Yes |
| 03176897 | OLL | 200 | 464,557 | 9,691 | Yes |
| 03176908 | ORT | 200 | 216,402 | 3,130 | Yes |
| 03176831 | IXR | 200 | 442,029 | 22,164 | Yes |

Tools called outside Bash/Read/Write/Edit/Glob/Grep/WebFetch/WebSearch/ToolSearch and the TradingView read tools (run-screener, get-symbol-data, get-news): none.
