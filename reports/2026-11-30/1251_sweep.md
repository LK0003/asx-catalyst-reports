# ASX MIDDAY SWEEP

**Date:** Monday, 30 November 2026 | **Scan time:** ~12:49pm AEDT (Melbourne)
**Previous report:** `reports/2026-11-30/1015_sweep.md` — window end W = **~10:12am AEDT** (as stated there: "lodged ~9:35am–10:12am AEDT"; approximate as given in that source, carried forward unchanged)
**Data timestamp:** TradingView screener queried ~12:45pm AEDT; `update_mode: streaming`
**TradingView relative volume — methodology unverified** (not described as time-adjusted or full-day; definition not inferred)
**Liquidity rule:** traded value ≥ A$100,000 AND market cap ≥ A$5m
**Reconciliation:** Screener rows: gainers 4 + losers 4 = 8; A 3 + B 0 + C 5 + D 0 + E 0 = 8

*Research/screening tool only — not financial advice. No recommendation to buy, sell, enter or exit is made.*

---

## Category A — Confirmed liquid movers

| Ticker | Company | Change | Rel. vol. (unverified) | Traded value (A$) | Mkt cap (ASX header) | Catalyst | Listing time | LISTING/CONTENT | Key risk |
|---|---|---|---|---|---|---|---|---|---|
| BST | Boresight Ltd | +52.0% | 10.57x | ~535,499 | $26,127,848 | Shipped ~A$569k of the US$383,275 North American drone order (announced 7 Sep 2026, ~98% now shipped); BQ-400 demoed to Saab Australia + an Asian military. | 8:19am (not PS-flagged) | LISTING verified / CONTENT read (idsId 03172304) | Fulfilment of an already-announced order, not a new contract; move likely amplified by thin liquidity on a $26m-cap stock. |
| RGL | Riversgold Ltd | +16.7% | 5.06x | ~113,995 | $15,097,115 | Binding Ore Purchase Agreement with Forrestania: FRS may buy up to 2Mt from Northern Zone over 24 months; no upfront RGL mining/processing capital (MEGA funds, 50/50 profit share). | 8:16am (PS-flagged) | LISTING verified / CONTENT read (idsId 03172271) | Subject to RGL obtaining final mining approvals + other conditions precedent; micro-cap. |
| IVZ | Invictus Energy | **−17.2%** | 8.97x | ~680,114 | $114,325,593 | Mixed same morning: 9:23am binding $10.7m placement (209.9m new shares @ $0.051, dilutive) vs 9:30am "rig acceptance, Musuma-1 spud imminent" (positive). Net move negative — dilution appears to outweigh pre-spud progress; well result unknown. | 9:23–9:30am (PS) | LISTING verified / CONTENT read (03172432, 03172453) | Musuma-1 is a pure exploration well, no result yet — real catalyst, binary risk unresolved. |

No Category B or E rows this scan (all traded-value≥$100k candidates had market cap independently confirmed via ASX header API with no volume/change conflict vs the screener).

## Category C / D

- **D (verified mkt cap <$5m):** 0 rows.
- **C (traded value <A$100k):** 5 of 5 candidates (all shown, numerically ranked by traded value desc.): VR1 −20.8% (~$75,911); NGY +27.3% (~$71,846); QUE +30.0% (~$9,590); ZAG −18.2% (~$8,349); IFG −25.0% (~$2,460).

---

## Overlap evidence — price-sensitive announcements, W−45min (9:27am) to scan time (12:49pm)

Previous window end W ≈ 10:12am. 200 total announcements in this range; 169 non-price-sensitive (not individually assessed); 31 price-sensitive, each below.

| Time | Ticker | Title | idsId | Content | Classification (grep result) |
|---|---|---|---|---|---|
| 9:28am | HVY | Red Hill maiden garnet resource | 03172446 | carried forward, not re-verified | DEDUPLICATED — `0935_full.md:182` |
| 9:29am | LAC | Galiano Gold backs Lac Gold, A$12.3m strategic investment | 03172450 | **read** (idsId 03172450) | **MISSED BY EARLIER REPORT** — no match in any 2026-11-30 report |
| 9:29am | NAE | Wallah assays/geophysics target | 03172449 | carried forward (grouped), not re-verified | DEDUPLICATED (grouped mention) — `0935_full.md:189` |
| 9:30am | IVZ | Rig acceptance, Musuma-1 spud prep | 03172453 | **read** | DEDUPLICATED (funding/rig theme) — `0935_full.md:215` |
| 9:31am | LEG | Suspension from quotation | 03172455 | carried forward, not re-verified | DEDUPLICATED — `0935_full.md:154` |
| 9:32am | IVX | Invion wet AMD preclinical update | 03172457 | **read** | **MISSED BY EARLIER REPORT** — no match |
| 9:33am | NYR | PROTECT-MI Phase IIa update #5 | 03172458 | **read** | **MISSED BY EARLIER REPORT** — no match |
| 9:34am | JMS | CEO Matthew Jarvis confirmed | 03172459 | **read** | **MISSED BY EARLIER REPORT** — no match |
| 9:37am | STX | WA gas-reservation exemption confirmed | 03172464 | carried forward, not re-verified | DEDUPLICATED — `1015_sweep.md:30` |
| 9:39am | PEN | Reinstatement to quotation | 03172474 | carried forward, not re-verified | DEDUPLICATED — `1015_sweep.md:40` |
| 9:40am | CDA | Trading update | 03172477 | carried forward, not re-verified | DEDUPLICATED — `1015_sweep.md:32` |
| 9:43am | TUA | AGM address (PS-flagged) | 03172479 | carried forward, not re-verified | DEDUPLICATED — `1015_sweep.md:33` |
| 9:45am | AQD | Trading halt | 03172483 | carried forward, not re-verified | DEDUPLICATED — `1015_sweep.md:34` |
| 9:56am | GSN | Golden Boulder high-grade gold | 03172502 | carried forward, not re-verified | DEDUPLICATED — `1015_sweep.md:31` |
| 9:59am | PPC | Scheme update, ACCC conditions satisfied | 03172509 | carried forward, not re-verified | DEDUPLICATED — `1015_sweep.md:28` |
| 10:03am | TTT | Pause in trading | 03172513 | carried forward, not re-verified | DEDUPLICATED — `1015_sweep.md:34` |
| 10:15am | RCM | $2.93m placement + SPP, NSW/Canada exploration | 03172523 | **read** | NEW |
| 10:24am | QRI | Dividend/Distribution | 03172534 | headline only | NEW |
| 10:32am | ZGL | Chairman's AGM address | 03172540 | headline only | NEW |
| 10:37am | MBH | Chair's AGM address | 03172543 | headline only | NEW |
| 10:39am | MBH | CEO's AGM presentation | 03172545 | headline only | NEW |
| 10:42am | GMN | Additional rare earth mineralisation, Down Under (Brazil) | 03172550 | **read** | NEW |
| 10:42am | MGH | Aerotropolis + corporate update incl. earnings guidance | 03172547 | **read** | NEW |
| 10:53am | SIV | Chair's AGM address | 03172555 | headline only | NEW |
| 10:55am | MNC | AGM presentation | 03172558 | headline only | NEW |
| 10:57am | MGH | Reinstatement to quotation | 03172559 | **read** | NEW |
| 11:00am | NSM | 2026 AGM — Chairman's address | 03172561 | headline only | NEW |
| 11:42am | KNO | Libero US entry — 1-for-1 rights issue, ~$4.3m | 03172591 | **read** | NEW |
| 11:56am | TTT | Confirming capital structure (post-scheme) | 03172604 | **read** | NEW |
| 12:17pm | AMX | New banking relationship with ANZ | 03172620 | headline only | NEW |
| 12:32pm | SWP | AGM presentation | 03172637 | headline only | NEW |

### Materiality notes on standout items (FACT vs INTERPRETATION)

- **LAC (missed):** FACT — Galiano Gold (TSX/NYSE-A: GAU) invests A$12.3m at $0.30/share (13.2% premium to 25-Nov close $0.265), reaching ~19.5% of Lac Gold, post due-diligence on Rouyn's 1.66Moz resource. INTERPRETATION — premium-priced strategic investment from a producer is a financing/credibility de-risking signal, not just a placement; genuinely missed by the 10:15 report.
- **MGH:** FACT — the specific Aerotropolis deal behind the 23–25 Nov halt has **ceased** (terms not agreed); other parties have separately proposed alternative Aerotropolis deals; FY27 Underlying EBITDA guidance set at $190m–$260m vs FY26 actual $143.3m. INTERPRETATION — deal collapse reads negative, but guidance implies 33–81% growth; net direction not determinable without consensus (not verified) — a mixed, not one-sided, catalyst.
- **IVX/NYR/JMS (missed):** FACT — Invion: positive rabbit-model wet-AMD preclinical data with partner Sangmyung. Nyrada: 8 patients dosed in PROTECT-MI Phase IIa, on track, no efficacy data yet. Jupiter Mines: interim CEO confirmed permanent. INTERPRETATION — all incremental/procedural, no binary readout — lower materiality than LAC, but should not have been entirely absent from the prior sweep.
- **GMN:** FACT — 171 samples from 22 shallow auger holes (avg 7.8m) show further REE mineralisation at Ayrton Senna/Irajuba, Brazil; full vertical extent untested. INTERPRETATION — early-stage, incremental; no resource estimate yet.
- **KNO / RCM:** FACT — Knosys: 1-for-1 rights issue to raise up to ~$4.3m for US "Libero" entry. Rapid Critical Metals: $2.93m placement at $0.013/share plus SPP. INTERPRETATION — both dilutive raises tied to growth/exploration funding, not standalone operational catalysts.
- **TTT:** FACT — confirms 1,822,003,394 CDIs on issue post US redomiciliation Scheme (effective 27 Nov 2026) — explains both the 10:03am pause and 11:56am item as one corporate-structure event, not an adverse-news halt.

---

## Source coverage

| Source | Status | Detail |
|---|---|---|
| ASX todayAnns listing | OK | `curl -A Mozilla/5.0`, HTTP 200, 740,567 bytes; 419 rows parsed, 12:36pm (newest) → 7:30am (oldest); no pagination/"Next" control found — treated as complete for today-to-date. |
| ASX per-company listing | Not called | Not needed — dedup resolved via grep of same-day reports per overlap rule. |
| ASX header API (market cap) | OK | 3 calls (BST, RGL, IVZ), all HTTP 200; no conflicts vs screener volume/change. |
| ASX documents (pdfURL → pdftotext) | OK | **Downloaded: 14/14. Text extracted: 14/14 (pdftotext exit 0, 3,418–80,383 chars each). Used: 14/14.** idsIds: 03172304(BST), 03172271(RGL), 03172432(IVZ), 03172453(IVZ), 03172450(LAC), 03172457(IVX), 03172458(NYR), 03172459(JMS), 03172523(RCM), 03172550(GMN), 03172547(MGH), 03172559(MGH), 03172591(KNO), 03172604(TTT). |
| TradingView screener | OK | 2 calls (gainers ≥15%/≥2x relvol; losers ≤−15%/≥2x relvol); 4+4 rows, well under 40-row cap, not truncated. `market_cap_basic` blocked ("cannot be offered within TradingView") — ASX header API used instead per rule. |
| TradingView news / get-news-story | Not called | Primary ASX documents answered all content questions directly; not needed this scan. |
| Company IR / mirrors / web search | Not called | Not needed — ASX ladder steps 1–3 sufficed for all candidates. |

**Tools called outside Bash/Read/Write/Edit/Glob/Grep/WebFetch/WebSearch/ToolSearch and the TradingView read tools: none.**
