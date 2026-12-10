# ASX CATALYST SWEEP — 10 December 2026, 12:50pm AEDT

*Research/screening tool, not financial advice. Does not tell the reader what to do.*

**Scan time:** 12:50pm AEDT. **Previous report:** `reports/2026-12-10/1015_sweep.md`; its stated window end **W = 10:12am AEDT** (explicit text: "9:36am–10:12am AEDT" — the 10:12am item, IMM, is the last row in that table).
**Data timestamp (screener query):** ~12:43–12:45pm AEDT 10 Dec 2026; `update_mode: streaming` for all rows.
**TradingView relative volume — methodology unverified.** Not time-adjusted/full-day/intraday-stated; definition not inferred.
**Liquidity rule:** traded value (close×volume) ≥ A$100,000 AND market cap ≥ A$5m.
**Reconciliation:** Screener rows: gainers 16 + losers 7 = 23; A 5 + B 0 + C 15 + D 1 + E 2 = 23.

## Category A — CONFIRMED LIQUID
| Ticker | Co. | Chg (screener/ASX hdr) | Rel.vol | Traded value | Mkt cap (ASX header) | Catalyst | Listing time | Flags/source | Key risk |
|---|---|---|---|---|---|---|---|---|---|
| NXT | Nextdc | +18.80% / +19.43% | 5.34 | $532,851,187 | $7,887,573,682 | **Verified.** Responded to a substantial-holding notice: Ackland (JV vehicle equally owned by Goodman Group ASX:GMG and Digital Realty NYSE:DLR) built a stake to 19.9% (9.9% via total-return swaps with two banks, unvoteable pending FIRB), buying 38m shares (5.0%) from CPPIB at A$12.25/share plus a reported further 5.0% share raid; CPPIB holds price protection above A$12.25 on a future change-of-control. NXT board says no control offer received; is "engaging with other parties." | 8:54am | LISTING verified / CONTENT read ([pdf](https://announcements.asx.com.au/asxpdf/20261210/pdf/077pb5hvw1rhm4.pdf)) | No binding bid exists; this is a stake-build/governance dispute, not a confirmed takeover |
| TAM | Tanami Gold | +33.33% / +33.33% | 28.77 | $377,300 | $133,961,063 | **Verified.** Received non-binding indicative proposal from MGX Resources (ASX:MGX) for 100% acquisition by scheme: A$0.08/share cash OR 1 MGX share per 3.5 TAM shares; ~35–36% premium to last close. Subject to due diligence, independent board committee review, FIRB, and MGX shareholder approval under ASX LR10.1 (APAC Resources is a related party on both sides). | 8:18am | LISTING verified / CONTENT read ([pdf](https://announcements.asx.com.au/asxpdf/20261210/pdf/077p42c1n20qmv.pdf)) | Non-binding; no certainty of a binding deal; extensive conditions |
| HAR | Haranga Resources | +15.00% / +13.33% | 3.31 | $161,825 | $31,982,219 | **Verified.** Lincoln Project JORC MRE increased 66% to 3.944Mt @ 5.3g/t Au for 667koz (91koz Ind/576koz Inf), driven by conversion of South Spring Hill exploration target to a maiden 265koz @ 5.54g/t inferred resource. Next MRE update guided for Jan-2027. | 8:19am | LISTING verified / CONTENT read ([pdf](https://announcements.asx.com.au/asxpdf/20261210/pdf/077p4f3jy937bs.pdf)) | Resource only, no mine decision; PFS still in progress |
| ALR | Altair Minerals | −19.35% / −22.58% | 6.64 | $428,028 | $205,496,922 | **Verified but ambiguous.** Maiden drilling at South Oko/North Peters returned broad but low-grade intercepts (24m@1.43g/t Au, 51m@1.10g/t Au, 30m@1.06g/t Au etc.); ~15,000m of samples still awaiting assay. **Interpretation (not verified):** stock fell despite a positive-sounding headline — plausibly because grades/continuity undershot expectations after a recent run-up; no consensus/expectation data available to confirm this. | 9:50am | LISTING verified / CONTENT read ([pdf](https://announcements.asx.com.au/asxpdf/20261210/pdf/077pjz7rbf0m4c.pdf)) | Early-stage; grade continuity and economics unproven |
| 1CG | One Click Group | +16.67% / +16.67% | 11.51 | $126,952 | $7,843,717 | **UNEXPLAINED — RESEARCH REQUIRED.** No matching announcement found in the retrieved listing (271 rows, 7:30am–12:41pm) nor in the per-company week listing (0 rows, 04/12–10/12/2026). TradingView news is stale (latest: HY loss of A$1.3m, dated ~27 Aug 2026). | n/a | LISTING: none found / CONTENT: not accessed (nothing to read) | Thin micro-cap (rel.vol 11.5x) move with no disclosed cause found |

## Category B — CAP NOT VERIFIED
None. Every row with traded value ≥ $100k returned a market cap from the ASX header API.

## Category E — DATA CONFLICT (not counted as confirmed movers)
| Ticker | Co. | Conflict | Explanation | Catalyst if real | Flags |
|---|---|---|---|---|---|
| AR9 | archTIS | Screener: +22.22%, vol 3,829,826. ASX header: volume **0**, change **0%**. | **Resolved — trading halt.** Per-company listing confirms AR9 halted from 9:15am today at its own request, "pending an announcement...regarding a capital raising" (specific raise terms not disclosed). Header reflects the halted (no-trade) state; screener change is a stale pre-halt reading. | n/a — halted pending capital raise | LISTING verified / CONTENT read ([pdf](https://announcements.asx.com.au/asxpdf/20261210/pdf/077pdkw8bfv8n4.pdf)) |
| AAR | Astral Resources | Screener: +16.67%, vol 5,303,577. ASX header: +5.00%, vol 2,779,221 (gap >5pp and ~1.9x volume gap). | **Not resolved.** Per-company week listing shows only one announcement (Theia Deeps infill, 8:26am) and no halt notice. Cause of the screener/header mismatch not verified — could be feed-timing lag between the two sources; not confirmed. | If real: Theia Deeps in-fill assays incl. 0.3m@89.1g/t Au, 29.52m@1.64g/t Au and a new mineralised zone north of Theia within the 1.4Moz Mandilla deposit | LISTING verified / CONTENT read ([pdf](https://announcements.asx.com.au/asxpdf/20261210/pdf/077p807t7j3bkd.pdf)) |

## Category D — traded value ≥$100k but verified market cap <$5m (count: 1)
TAT (Tartana Minerals): +60.00%, traded value $531,110, market cap $4,346,068. Catalyst read: 73.4m @0.89% Cu incl. 48.2m @1.24% Cu from the current diamond drilling campaign beneath the existing open pit at the Tartana Cu project, Chillagoe QLD (first assays from this campaign). LISTING verified / CONTENT read ([pdf](https://announcements.asx.com.au/asxpdf/20261210/pdf/077pjjt7sxk6cp.pdf)).

## Category C — traded value <$100k (count: 15)
Top 5 by traded value (descending), not individually researched: MRQ +100.00% $40,560; IBX +33.33% $39,670; SIS −33.33% $32,136; CYB +17.24% $31,202; SP8 +20.00% $20,676.

## Overlap evidence (window: W−45min 9:27am → scan time 12:45pm; previous window end W=10:12am)
117 total announcements in window; 24 price-sensitive (not-individually-assessed non-price-sensitive count: 93).

| Time | Ticker | Title | PS | idsId | Grep result | Classification |
|---|---|---|---|---|---|---|
| 9:27am | EXR | Elixir Shareholder Presentation | Y | 03177271 | no match | MISSED BY EARLIER REPORT |
| 9:28am | AVE | Recruitment advances in pivotal Phase III insomnia trial | Y | 03177273 | no match | MISSED BY EARLIER REPORT |
| 9:29am | DRX | Northern Silica Project advances approval process | Y | 03177275 | `0935_full.md:218` (grouped mention) | DEDUPLICATED |
| 9:31am | ODY | Positive Laterite Gold Recoveries at Tuckanarra | Y | 03177277 | `0935_full.md:218` (grouped mention) | DEDUPLICATED |
| 9:32am | DEM | 2026 Annual Investor Presentation | Y | 03177278 | no match | MISSED BY EARLIER REPORT |
| 9:36am | AGN | $2.38m R&D Tax Rebate Received | Y | 03177282 | no match | MISSED BY EARLIER REPORT |
| 9:40am | IGO | Update on Tianqi Tax Audit | Y | 03177291 | `1015_sweep.md:18` | DEDUPLICATED |
| 9:40am | HMD | Trading Halt | Y | 03177289 | `1015_sweep.md:16` | DEDUPLICATED |
| 9:43am | TAR | TWD002 intercepts 121m near-continuous Au mineralisation | Y | 03177294 | `1015_sweep.md:21` | DEDUPLICATED |
| 9:45am | MCP | Cyber Security Incident | Y | 03177297 | `1015_sweep.md:19` | DEDUPLICATED |
| 9:47am | TAT | Tartana hits 73.4m at 0.89% Cu incl. 48.2m at 1.24% Cu | Y | 03177298 | `1015_sweep.md:20` | DEDUPLICATED |
| 9:50am | ALR | Maiden holes hit broad mineralisation at SOKO and NP | Y | 03177304 | `1015_sweep.md:22` | DEDUPLICATED |
| 9:50am | INA | Pause in Trading | Y | 03177301 | `1015_sweep.md:14` | DEDUPLICATED |
| 9:51am | SPX | Spenda Divests Spenda Retail Platform to Carpet Court | Y | 03177305 | `1015_sweep.md:23` | DEDUPLICATED |
| 9:56am | PGL | Trading Halt | Y | 03177315 | `1015_sweep.md:15` | DEDUPLICATED |
| 9:57am | BC8 | Pause in Trading | Y | 03177317 | `1015_sweep.md:13` | DEDUPLICATED |
| 9:59am | VHM | KfW IPEX Confirms Interest in Goschen Project Financing | Y | 03177318 | `1015_sweep.md:17` | DEDUPLICATED |
| 10:10am | INA | Trading Halt | Y | 03177323 | `1015_sweep.md:14` (same halt, "10:10am (halt)") | DEDUPLICATED |
| 10:11am | BC8 | Trading Halt | Y | 03177324 | `1015_sweep.md:13` (same halt, "10:11am (halt)") | DEDUPLICATED |
| 10:12am | IMM | Final Overall Survival Results in PD-L1 Negative HNSCC | Y | 03177325 | `1015_sweep.md:12` | DEDUPLICATED (at-cutoff-minute item, T=W) |
| 10:25am | SLA | Solara to Acquire Significant US Hard Rock Lithium Projects | Y | 03177328 | — (T>W) | NEW |
| 10:41am | VBS | Vectus completes Placement | Y | 03177334 | — (T>W) | NEW |
| 12:08pm | INA | PPC: Update on Conditions Precedent for Scheme | Y | 03177371 | — (T>W) | NEW |
| 12:08pm | PPC | Update on Conditions Precedent for Scheme | Y | 03177370 | — (T>W) | NEW |

**Content on the two 12:08pm NEW items (read via PPC's document, idsId 03177370):** Ingenia Communities (INA) is acquiring 100% of Peet (PPC) by scheme of arrangement (SID dated 26 Aug 2026). Peet confirms it has received all required third-party consents/waivers under Specified Contracts, satisfying that condition precedent provided they aren't withdrawn before the Second Court Hearing, now scheduled 10:15am Perth time, Tue 15 Dec 2026 (Federal Court, WA registry). This is deal-progression news, not a new transaction. LISTING verified / CONTENT read ([pdf](https://announcements.asx.com.au/asxpdf/20261210/pdf/077pqfzf55cngq.pdf)).

**IGO content (carried forward from 1015_sweep.md, now read):** ATO has completed its audit of the 2021 Tianqi/TLEA restructure and determined Part IVA anti-avoidance provisions apply; primary position assesses Tianqi Lithium Holdings for ~A$239m additional tax (formal assessment not yet issued). IGO's indemnity exposure is capped at A$96.75m and IGO "anticipates an indemnity payment may be required in the near term." Negative/cash-outflow-risk update, not a resolution. LISTING verified / CONTENT read ([pdf](https://announcements.asx.com.au/asxpdf/20261210/pdf/077pj0ln0whnr6.pdf)).

**MCP content (carried forward from 1015_sweep.md, now read):** Cyber incident detected 9 Dec has "prevented McPherson's ability to fulfil orders" placed since that date; contained as of this morning; financial impact not yet determined. LISTING verified / CONTENT read ([pdf](https://announcements.asx.com.au/asxpdf/20261210/pdf/077pjg7zpnkhzy.pdf)).

**BC8/PGL/HMD halts (carried forward from 1015_sweep.md, now read):** All three are generic ASX-template halt notices ("pending the release of an announcement by [company]") with no specific reason disclosed in the halt request itself — reason remains not verified for all three.

**VHM content (carried forward from 1015_sweep.md, now read):** Non-binding Letter of Interest from KfW IPEX (German ECA-linked bank) for up to US$100m of senior debt financing for the Goschen rare-earths/mineral-sands project, with an indicative German ECA guarantee of up to 90% of the facility; complements earlier non-binding EFA/EXIM support. Non-binding, amount/terms undetermined.

**TAR content (carried forward from 1015_sweep.md, now read):** TWD002 at the East Normanby project (Normanby Island, PNG) returned 66.9m@0.52g/t Au+3.9g/t Ag from 6.7m and 49.0m@0.34g/t Au+2.5g/t Ag from 78.6m — wide but low-grade; no resource estimate yet.

## Source coverage
| Source | Status | Detail |
|---|---|---|
| ASX todayAnns.do | OK | 271 rows, Bash curl, HTTP 200, 487,735 bytes; first 12:41pm, last 7:30am; no pagination controls found in the HTML — treated as the complete today-to-date list, not confirmed exhaustive |
| ASX per-company listings | OK | Checked AAR, AR9, 1CG, ALR (trailing week, `period=W`); all HTTP 200 |
| ASX header API (marketCap/volume/priceChangePercent) | OK | 8/8 lookups succeeded (NXT, AAR, TAT, ALR, AR9, TAM, HAR, 1CG), all HTTP 200 |
| ASX documents | OK | 15 attempted; **15 downloaded**, **15 text-extracted** (pdftotext exit 0), **15 used**. See table below |
| TradingView screener | OK | Two calls (gainers ≥15%/losers ≤−15%, rel.vol≥2), 16+7=23 rows, not truncated |
| TradingView news | OK | Used for 1CG, AAR cross-check |
| Company IR / mirrors | Not needed | All documents resolved via the ASX pdfURL ladder |

### Documents table
| idsId | Ticker | HTTP | Bytes | Extracted chars | Used? |
|---|---|---|---|---|---|
| 03177210 | NXT | 200 | 184,446 | 18,241 | yes |
| 03177181 | AAR | 200 | 5,869,565 | 115,912 | yes |
| 03177298 | TAT | 200 | 14,093,812 | 94,211 | yes |
| 03177304 | ALR | 200 | 1,867,881 | 92,723 | yes |
| 03177243 | AR9 | 200 | 250,769 | 2,529 | yes |
| 03177124 | TAM | 200 | 149,330 | 4,182 | yes |
| 03177129 | HAR | 200 | 2,280,845 | 169,310 | yes |
| 03177291 | IGO | 200 | 161,563 | 3,276 | yes |
| 03177370 | PPC | 200 | 144,570 | 2,958 | yes |
| 03177324 | BC8 | 200 | 219,388 | 2,851 | yes |
| 03177315 | PGL | 200 | 178,752 | 3,295 | yes |
| 03177289 | HMD | 200 | 252,128 | 3,101 | yes |
| 03177297 | MCP | 200 | 337,950 | 2,939 | yes |
| 03177294 | TAR | 200 | 5,005,551 | 169,983 | yes |
| 03177318 | VHM | 200 | 666,122 | 13,051 | yes |

Tools called outside Bash/Read/Write/Edit/Glob/Grep/WebFetch/WebSearch/ToolSearch and the TradingView read tools: none.
