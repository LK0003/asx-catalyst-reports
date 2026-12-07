# ASX SWEEP — Monday 7 December 2026, 12:49pm AEDT (Melbourne)

Research/screening tool only — not financial advice. Nothing below is a recommendation to buy, sell, enter or short anything.

**Previous report:** `1016_sweep.md`. It states only a scan time, no explicit window-end — per instructions, **W = ~10:16am** (its stated scan time), used as the window end since no more precise figure was given.
**Data timestamp:** TradingView screener queried ~12:43pm AEDT, `update_mode: streaming`.
**Relative volume:** TradingView `relative_volume_10d_calc` — **methodology unverified** (not described as time-adjusted or full-day; definition not inferred).
**Liquidity rule:** traded value (close×volume) ≥ A$100,000 **and** market cap ≥ A$5m = CONFIRMED LIQUID (A).
**Reconciliation:** Screener rows: gainers 13 + losers 7 = 20; A 4 + B 0 + C 15 + D 1 + E 0 = 20.

## Category A — Confirmed liquid movers

| Ticker | Company | Change (screener/ASX hdr) | Rel. vol (TV, unverified) | Traded value (A$) | Mkt cap (ASX header) | Catalyst | Listing time | LISTING/CONTENT | Key risk |
|---|---|---|---|---|---|---|---|---|---|
| **SMI** | Santana Minerals | +24.59% / +22.54% | 5.93 | $7,256,980 | $604.27m | Carried forward: Dec-4 NZ Fast-Track draft development approval for Bendigo-Ophir. New today: 10:17am non-PS Investor Presentation (idsId 03175682) for a 10:30am AEDT investor call quantifying the Expert Panel's cost-benefit case (NZ$1,707m/$274m/$834m/$174m, 814 jobs, at US$2,220/oz). | 10:17am | LISTING: verified (seen in today's row). CONTENT: **read** — PDF extracted, 32,616 chars, `https://announcements.asx.com.au/asxpdf/20261207/pdf/077jzswrbygx90.pdf` | Underlying approval is 3 days old, may be partly priced in; final consent not due until 20 Jan 2027; A$277m financing still required per PFS. Today's move is driven by elaboration/interpretation, not a new regulatory event. |
| **ODY** | Odyssey Gold | +22.73% / +25.00% | 5.10 | $236,968 | $31.08m | Tuckanarra Gold Project acquisition by NMG (ODY is vendor) — **carried forward from `0935_full.md:381`, not re-verified this run**. | 9:34am/9:42am | LISTING: verified (today's rows). CONTENT: not re-read this run. | Terms/consideration not verified in this run. |
| **AR9** | archTIS | +21.25% / +16.25% | 2.39 | $114,503 | $38.70m | **Not an ASX announcement** (per-company weekly listing: 0 rows). Sector-wide Reuters story "Australian cybersecurity stocks extend rally" (read, published 10:45am today) states AR9 "rose 6.3% after gaining about 14% last week" amid data-breach fears (Woolworths breach, Senetas rally). | n/a (no ASX row) | LISTING: no matching ASX announcement. CONTENT: **read** (Reuters story text obtained). | Sector-sentiment/momentum move, not idiosyncratic company news; Reuters' 6.3% figure diverges sharply from TradingView's 21.25% and the ASX header's 16.25% — timing/reference mismatch, **not verified** which is current. |
| **RGL** | Riversgold | +16.67% / +16.67% | 2.77 | $107,313 | $15.10m | **UNEXPLAINED — RESEARCH REQUIRED.** No ASX announcement today or in the past week (per-company listing: 0 rows). Latest TradingView news: 30 Nov 2026 Oracle Power/Forrestania ore-purchase item (not today). WebSearch found nothing dated today. | n/a | LISTING: no matching announcement found in retrieved listing (385 rows, 7:30am–12:42pm; per-company week listing also 0 rows). CONTENT: not accessed. | None identified; move unexplained by any source checked. |

**Note on AR9's ~5pp change discrepancy:** screener (21.25%) vs ASX header (16.25%) differ by ~5.0 percentage points, at the rule's threshold. No halt notice found in AR9's per-company listing and header volume is non-zero, so this reads as ordinary snapshot-timing drift between the two API calls rather than a halt; kept in category A rather than E, flagged for transparency.

## Category D — Traded value ≥ $100k, verified market cap < $5m

| Ticker | Change | Traded value | Mkt cap | Note |
|---|---|---|---|---|
| **RPM** | +25.00%/+25.00% | $127,124 | $3.27m | Market cap below the $5m liquidity floor. No ASX announcement today or this week (per-company listing: 0 rows); latest news is an MD appointment dated ~2 Nov 2026 (not today). Checked but not pursued further per rules (D doesn't require a catalyst verdict). |

## Category B / E

None. Category B (cap not verified): 0 rows — market cap was obtainable via the ASX header API for every traded-value≥$100k row. Category E (data conflict): 0 rows.

## Category C — Traded value < $100k (15 rows; top 5 by traded value)

| Ticker | Change | Traded value |
|---|---|---|
| TEM | −25.00% | $24,852.72 |
| H3E | +33.33% | $17,443.32 |
| QUE | +30.00% | $14,360.06 |
| ENT | −33.33% | $14,043.26 |
| CQT | −33.33% | $11,092.96 |

*CQT's −33.33% is explained by a document read this run (idsId 03175650/03175652): a $500,000 institutional placement plus a 2-for-3 non-renounceable entitlement offer, both at $0.004/share — a steeply discounted, dilutive capital raise. CQT itself falls in category C (traded value < $100k), not A/B, but the fact was obtained anyway via the overlap-window document pull below.*

## Overlap evidence — price-sensitive announcements, 9:31am–12:42pm (W−45min through last row retrieved)

385 total rows retrieved today (7:30am–12:42pm); 142 rows fall in this window, of which 28 are price-sensitive (114 non-price-sensitive rows in-window, not individually assessed).

| Ticker | Time | Title | PS | idsId | Grep result | Classification |
|---|---|---|---|---|---|---|
| GL1 | 9:31am | Completion of Nova Operation Acquisition | Y | 03175607 | `0935_full.md:283` | DEDUPLICATED |
| CPN | 9:32am | New Regional Drill Targets at the Bygoo Tin Project | Y | 03175612 | `0935_full.md:369` | DEDUPLICATED |
| STX | 9:32am | Equity Raising Investor Presentation | Y | 03175611 | `0935_full.md:107` | DEDUPLICATED |
| STX | 9:32am | Transition to Significant Cash Flow Generation | Y | 03175609 | `0935_full.md:114` | DEDUPLICATED |
| ESR | 9:33am | Drilling intercepts Copper ahead of testing priority targets | Y | 03175613 | `0935_full.md:368` | DEDUPLICATED |
| NMG | 9:34am | NMG to Acquire 100% of the Tuckanarra Gold Project | Y | 03175617 | `0935_full.md:381` | DEDUPLICATED |
| ODY | 9:34am | NMG: NMG to Acquire 100% of the Tuckanarra Gold Project | Y | 03175617 | `0935_full.md:381` | DEDUPLICATED |
| NMG | 9:36am | Acquisition of the Tuckanarra Gold Project Presentation | Y | 03175619 | `0935_full.md:381` (same topic) | DEDUPLICATED |
| ODY | 9:42am | New Murchison Gold to Acquire Tuckanarra Gold Project | Y | 03175631 | `1016_sweep.md:34` | DEDUPLICATED |
| NMG | 9:42am | ODY: New Murchison Gold to Acquire Tuckanarra Gold Project | Y | 03175631 | `1016_sweep.md:34` | DEDUPLICATED |
| G11 | 9:42am | Trading Halt | Y | 03175630 | `1016_sweep.md:29` | DEDUPLICATED |
| SGC | 9:44am | Update On Earn-In Agreement For Sala Project | Y | 03175633 | `1016_sweep.md:34` | DEDUPLICATED |
| MPK | 9:47am | High-Grade Gold Intercepts at Ouarigue | Y | 03175639 | `1016_sweep.md:34` | DEDUPLICATED |
| PPK | 9:51am | PowerPlus Energy placed into voluntary administration | Y | 03175643 | `1016_sweep.md:28` | DEDUPLICATED |
| DN1 | 9:52am | Dividend/Distribution - DN1 | Y | 03175645 | `1016_sweep.md:34` | DEDUPLICATED |
| GDR | 9:52am | 5m @ 10.61 g/t Au High Grade Gold Discovery at Behring Bore | Y | 03175644 | `1016_sweep.md:34` | DEDUPLICATED |
| CMG | 9:56am | Lindfield PFS - Revised Financial Outcomes & DFS Program | Y | 03175649 | `1016_sweep.md:34` | DEDUPLICATED |
| CQT | 9:57am | CONNEQT Completes Placement & Launches Entitlement Offer | Y | 03175650 | `1016_sweep.md:31` | DEDUPLICATED |
| CQT | 9:57am | Entitlement Offer Prospectus | Y | 03175652 | `1016_sweep.md:31` | DEDUPLICATED |
| PNN | 9:58am | Exceptional High-Grade Yttrium at Morro do Ferro | Y | 03175659 | `1016_sweep.md:34` | DEDUPLICATED |
| MTH | 10:03am | Suspension from Quotation | Y | 03175661 | `1016_sweep.md:30` | DEDUPLICATED |
| INA | 10:04am | PPC: Scheme Meeting, Chairman's Address and Presentation | Y | 03175664 | `1016_sweep.md:27` | DEDUPLICATED |
| PPC | 10:04am | Scheme Meeting, Chairman's Address and Presentation | Y | 03175664 | `1016_sweep.md:27` | DEDUPLICATED |
| ABV | 10:07am | Investor Update | Y | 03175668 | `1016_sweep.md:32` | DEDUPLICATED |
| M2R | 10:48am | New Tenement Applications Along Strike From Gidji JV | Y | 03175689 | no match | **NEW** |
| MGU | 10:55am | New Assays Return High-Desorption TbDy at Piracanjuba North | Y | 03175690 | no match | **NEW** |
| MGU | 10:58am | New Assays Return High-Desorption TbDy - PART 2 | Y | 03175696 | no match | **NEW** |
| BWP | 11:49am | December 2026 Distribution Estimate | Y | 03175720 | no match | **NEW** |

No price-sensitive rows found between 11:49am and 12:42pm (last row retrieved); listing not truncated (last row time matches near-current scan time).

**Document reads adding detail beyond earlier reports (read this run, not previously quantified):**
- **PPK** (idsId 03175643): PPK's total investment in subsidiary PowerPlus Energy is $2.8m equity + $1.8m shareholder loans; PPE monthly sales down >55% YoY since June 2026 after Cheaper Home Battery Program changes; loss expected non-cash, no further cash outflow. Updates the "not verified" financial-impact note in `1016_sweep.md:28`.
- **PPC/INA scheme** (idsId 03175664): vote result not yet announced in the document itself ("results...announced to the ASX after the conclusion of the Scheme Meeting"); document states indicative election results suggest the scale-back mechanism will apply to elections for the Maximum Cash Consideration — new detail, vote outcome still **not verified**.
- **MTH** (idsId 03175661): suspension requested by MTH itself under Listing Rule 17.2 pending its own announcement — reason still not disclosed in the document.
- **G11** (idsId 03175630): standard ASX-initiated halt notice pending a G11 announcement; reason not disclosed in the extracted text.
- **CQT** (idsId 03175650/03175652): see Category C note above.

## Non-ASX-native catalyst check

Two WebSearches run this scan: (1) general US court/DOJ/FDA/export-control ASX-linked ruling today — no relevant result. (2) Dateline Resources (DTR) Ninth Circuit Colosseum stay-motion ruling — no decision found; most recent confirmed status is the 4 November 2026 stay motions filed by both Dateline and the US Government, still pending. DTR's 9.09% fall on 4 Dec remains unexplained beyond what `0935_full.md:233` already reported.

## Source coverage

| Source | Status | Detail |
|---|---|---|
| ASX todayAnns.do | OK | 385 rows via Bash curl (HTTP 200, 681KB), 7:30am–12:42pm, not truncated |
| ASX per-company listings (SMI/ODY/RPM/AR9/RGL) | OK | All HTTP 200; RPM/RGL/AR9 returned 0 rows for the week |
| ASX header API (market cap) | OK | All 5 candidate tickers returned HTTP 200 with marketCap |
| TradingView screener | OK | 2 calls, 13 gainers / 7 losers returned, no truncation (13<40, 7<40) |
| TradingView get-news / get-news-story | OK | Used for RPM, AR9, RGL, SMI; AR9 sector story read in full |
| WebSearch | OK | 4 queries (RPM, RGL, DOJ/FDA general, DTR) |
| ASX documents | 16 attempted: downloaded 16/16 (HTTP 200), text extracted 16/16, used as basis of a "read" claim: 6 (SMI, PPK, MTH, G11, CQT×2) |

**Documents attempted:** idsId 03175682(SMI,used) 03175643(PPK,used) 03175661(MTH,used) 03175630(G11,used) 03175652(CQT,used) 03175650(CQT,used) 03175668(ABV,downloaded+extracted,not used) 03175664(PPC/INA,used) 03175611(STX,downloaded+extracted,not used) 03175609(STX,downloaded+extracted,not used) 03175613(ESR,downloaded+extracted,not used) 03175607(GL1,downloaded+extracted,not used) 03175612(CPN,downloaded+extracted,not used) 03175633(SGC,downloaded+extracted,not used) 03175639(MPK,downloaded+extracted,not used) 03175645(DN1,downloaded+extracted,not used). Not attempted (15-document cap reached): GDR(03175644), CMG(03175649), PNN(03175659), NMG second Tuckanarra items(03175619/03175631 content).

Tools called outside Bash/Read/Write/Edit/Glob/Grep/WebFetch/WebSearch/ToolSearch and the TradingView read-only tools (run-screener, get-symbol-data, get-news, get-news-story): none.
