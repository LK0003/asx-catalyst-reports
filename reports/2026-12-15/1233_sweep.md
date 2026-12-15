# ASX MIDDAY SWEEP

**Date:** Tuesday, 15 December 2026
**Actual scan time:** ~12:33pm–12:34pm AEDT (Melbourne)
**Previous report:** `reports/2026-12-15/1015_sweep.md` — its stated coverage window ran "through to ~10:13am this morning"; that report gave no separate scan timestamp, so **W = 10:13am** (approximate, as the prior report itself wrote it).
**Data timestamp (TradingView screener):** ~12:34pm AEDT, 15 Dec 2026; all returned rows show `update_mode: streaming`.
**TradingView relative volume — methodology unverified** (field `relative_volume_10d_calc`; not described as time-adjusted or as a full-day ratio).
**Liquidity rule:** traded value ≥ A$100,000 AND market cap ≥ A$5m to count as a confirmed liquid mover.
**Research/screening tool, not financial advice.** Nothing below is a recommendation to buy, sell, enter or short.

**Reconciliation:** Screener rows: gainers G=10 + losers L=6 = T=16; A=1 + B=0 + C=15 + D=0 + E=0 = 16.

---

## Category A — CONFIRMED LIQUID (traded value ≥$100k, market cap verified ≥$5m, no conflict)

| Ticker | Company | Price chg | Rel. vol (TV, unverified methodology) | Traded value (A$) | Market cap (ASX header) | Verified catalyst | Listing time | LISTING/CONTENT | Key risk |
|---|---|---|---|---|---|---|---|---|---|
| SVL | Silver Mines Ltd | -75.6% (screener); ASX header -75.2%, no conflict (0.4pp) | 34.7x | $6,308,260 (0.0305 × 206,828,182) | $344,663,153 (ASX header, verified) | **NSW Independent Planning Commission (IPC) refused development consent for the Bowdens Project** (Mudgee, NSW) — Australia's largest undeveloped silver deposit, DFS completed Jul 2026. Company "extremely disappointed," says it will review the Statement of Reasons and "potential legal and regulatory pathways." No replacement value/timeline given. | 9:11am | LISTING=verified (SVL per-company listing + today's main listing, both show 9:11am, idsId 03178807). CONTENT=read — https://announcements.asx.com.au/asxpdf/20261215/pdf/077vhrzmqqx85t.pdf | Regulatory refusal removes near-term development optionality for the company's flagship asset; "potential legal pathways" is speculative, not a commitment to appeal. Was NOT a "priced-in" event — IPC had reaffirmed approvability in the DPHI supplementary assessment, so this is a genuine negative surprise, not an expected outcome. |

## Category B — CAP NOT VERIFIED
None. Every row with traded value ≥$100k (only SVL) had market cap successfully verified via the ASX header API.

## Category E — DATA CONFLICT
None identified.

## Categories C and D
- **D (traded value ≥$100k, verified mcap <$5m):** 0 rows.
- **C (traded value <$100k):** 15 rows, total NRL $82,396 (chg +16.7%), DWG $55,985 (-15.4%), ANT $42,288 (+16.1%), RHY $38,527 (-16.7%), HRE $33,038 (-15.4%); also LRD, OMG, BOC, STV, G88, AD1, SPX, AAU, KFM, ZMM (all <$25k).
  - ANT's and RHY's screener moves line up directionally with the matching overlap-window announcements below (Trafigura shipment; CEO resignation) — below the $100k threshold, so not called confirmed liquid movers.

---

## Overlap evidence (price-sensitive announcements, window = W−45min to now = 9:28am–12:33pm)

*32 price-sensitive rows retrieved in this window from the 297-row today's-announcements listing (Bash curl, HTTP 200, rows timestamped 12:31pm newest to 7:30am oldest). Non-price-sensitive items in this window: not individually assessed (count not separately tallied; this report lists only price-sensitive rows per instruction).*

| Time | Ticker | Title | idsId | Grep result | Classification | Key fact (CONTENT where read) |
|---|---|---|---|---|---|---|
| 9:28am | IFG | Trading Halt | 03178839 | `0935_full.md:194` | DEDUPLICATED | Still halted now (ASX header: volume 0); no new release today beyond the halt notice. |
| 9:30am | IOV | Trading Halt | 03178842 | `0935_full.md:193` | DEDUPLICATED | Still halted now (header statusCode "RE", volume 0). |
| 9:30am | BM8 | Reinstatement to Quotation | 03178843 | `0935_full.md:165` | DEDUPLICATED | Now trading, +12.1% per ASX header. |
| 9:33am | ROC | Trading Halt | 03178848 | `0935_full.md:192` | DEDUPLICATED | Still halted now (header volume 0); per-company listing shows only the halt notice since. |
| 9:36am | PPT | Update on sale of Wealth Management business | 03178851 | `1015_sweep.md:16` | DEDUPLICATED | CONTENT=read: completion **pushed from Q4 CY2026 to Q1 2027** — Bain's FIRB review needs more time; ACCC/ASIC conditions already cleared. Negative timing surprise, deal itself intact. |
| 9:36am | AEV | Avenira Commences Operations with Pre Strip at Wonarah | 03178850 | `1015_sweep.md:18` | DEDUPLICATED | Not re-read this run (outside the 15-doc cap). |
| 9:37am | WMG | Mulga Tank Scoping Study Confirms Development Potential | 03178852 | `1015_sweep.md:17` | DEDUPLICATED | CONTENT=read: fully quantified — Pre-tax NPV8 A$749m (20Mtpa)–A$2,195m (40Mtpa) at US$19,000/t Ni; capex A$1,711m–A$2,886m; 51-yr mine life at 20Mtpa. Not a vague "conceptual" study as flagged possible at 10:15am — genuine economics disclosed. |
| 9:37am | TTM | Reinstatement to Quotation | 03178854 | `1015_sweep.md:27` | DEDUPLICATED | Header shows TTM -14.5% since reinstatement — takeover-premium unwind partly playing out as the 9:35am report flagged as a risk. |
| 9:40am | JEP | Distribution Notice | 03178857 | no match | MISSED BY EARLIER REPORT | Headline only — routine managed-fund distribution notice (shares idsId with 5 other J-coded funds below); not independently read, low materiality. |
| 9:40am | JPH | Distribution Notice | 03178857 | no match | MISSED BY EARLIER REPORT | Same document as JEP — headline only. |
| 9:40am | JPE | Distribution Notice | 03178857 | no match | MISSED BY EARLIER REPORT | Same document as JEP — headline only. |
| 9:40am | JHP | Distribution Notice | 03178857 | no match | MISSED BY EARLIER REPORT | Same document as JEP — headline only. |
| 9:40am | JEG | Distribution Notice | 03178857 | no match | MISSED BY EARLIER REPORT | Same document as JEP — headline only. |
| 9:40am | JHG | Distribution Notice | 03178857 | no match | MISSED BY EARLIER REPORT | Same document as JEP — headline only. |
| 9:41am | MKR | Update on November 2026 Gold Production | 03178859 | `1015_sweep.md:20` | DEDUPLICATED | Not re-read this run. |
| 9:43am | SPA | Spacetalk Receives Commitments for $3.0M to Support Growth | 03178863 | `1015_sweep.md:25` | DEDUPLICATED | CONTENT=read: $3m placement (binding commitments, institutional/professional investors) to fund app development, inventory and working capital; price/discount not disclosed in this document. |
| 9:46am | SBK | Ruhizha Tungsten Project, Drilling to Commence | 03178866 | `1015_sweep.md:26` | DEDUPLICATED | Not re-read this run. |
| 9:51am | CKA | Cokal Completes Deferred Coal Shipment as River Normalises | 03178872 | `1015_sweep.md:23` | DEDUPLICATED | CONTENT=read: Nov-deferred shipment now completed as Barito River levels normalised; a further shipment targeted Dec 2026; 2027 RKAB work-plan approval pending with Indonesian authorities. |
| 9:57am | MEM | Memphasys Secures Mexican Felix Distribution Agreement | 03178877 | `1015_sweep.md:24` | DEDUPLICATED | CONTENT=read: exclusive 3-yr Mexico deal, Biomedical Center, min. purchases US$819,400 (~A$1.2m) — largest Felix™ minimum-value deal to date; live only once Mexican COFEPRIS registration clears (4–6 months). |
| 9:57am | FFI | Profit Guidance | 03178878 | `1015_sweep.md:21` | DEDUPLICATED | CONTENT=read: expects H1 FY27 NPBT ~A$3.2m vs A$2.3m pcp — **~40% increase**, a genuine quantified upgrade (not just a headline-positive framing — the figure is explicit and compares directly to pcp). |
| 10:02am | RHY | Resignation of Managing Director and Chief Executive Officer | 03178885 | `1015_sweep.md:22` | DEDUPLICATED | CONTENT=read: CEO Dr David Atkins resigns effective 18 Dec, remains until 18 Mar 2027 notice end; board says strategy "unchanged." Screener shows RHY -16.7% today — a real, not purely sentiment-noise, price reaction. |
| 10:13am | ANT | First Antimony Concentrate Dispatched to Trafigura | 03178888 | `1015_sweep.md:19` (at-cutoff-minute item; T=W=10:13am, grep confirms match) | DEDUPLICATED | CONTENT=read: first of two deliveries under the binding 50 WMT Trafigura contract (~30 WMT dispatched); further ~20 WMT due Jan 2027; up to 90% of provisional value paid within 5 business days of assay. Execution of an already-known offtake, not a new deal. |
| 10:16am | GMN | High-Grade Tungsten Samples from Skarn Zones at Emprogeo | 03178889 | n/a (T>W) | NEW | CONTENT=read: rock-chip grab samples up to 5.8% WO₃ (median 1.17%) from a prospect first reported 5 Oct 2026. Grab samples are explicitly flagged by the company as selective/non-representative — early-stage exploration, not a resource. |
| 10:24am | OIL | Optiscan to Raise $10M to Fund US Commercial Rollout | 03178891 | n/a (T>W) | NEW | CONTENT=read: ~$10.1m partially-underwritten entitlement offer (Peters Investments underwriting its ~$3.8m pro-rata); funds US rollout of InForm™/InVue™ (510(k)s filed Oct 2026, FDA clearance anticipated Oct 2027); limited US release from 1H 2027. |
| 10:27am | NES | Nelson Secures Historical Cu-Mo-Ag Pine Tree Porphyry Deposit | 03178894 | n/a (T>W) | NEW | CONTENT=read: 37 BLM lode claims staked, 100% ownership, no vendor dilution/royalty; hosts a **2012 foreign NI 43-101 estimate (not JORC-compliant)**: 219.1Mt @0.09%Cu/0.040%MoS₂/1.59g/t Ag (Indicated) + 268.5Mt @0.10%Cu/0.021%MoS₂/2.02g/t Ag (Inferred). Historical/foreign figures only — not a JORC resource. |
| 11:16am | AVL | AVL Selected as Preferred Proponent to Deliver the Kalgoorlie VBESS | 03178912 | n/a (T>W) | NEW | CONTENT=read: selected by WA Govt as preferred proponent for a 50MW/500MWh vanadium flow battery; to negotiate a Funding Agreement for **up to $150m** in WA Govt financial support; Sumitomo Electric (tech), Sedgman/CIMIC (EPC) named as partners. This appears to be the "material commercial development" the 9:16am trading halt (flagged in `0935_full.md:191`) was pending — AVL is now trading again, +6.3% per ASX header, confirming the halt has lifted. |
| 11:21am | E25 | Element 25 Awards Major Construction Contract for Butcherbird Expansion | 03178914 | n/a (T>W) | NEW | CONTENT=read: ~A$20m (ex-GST) main construction contract with Qetra Pty Ltd for Butcherbird manganese expansion to 1.1Mtpa; practical completion targeted Apr–May 2027; **substantive works conditional on a NAIF financing condition being satisfied** — not yet unconditional. |
| 11:40am | CQE | Dividend/Distribution - CQE | 03178925 | n/a (T>W) | NEW | Headline only — not independently read this run (outside the 15-doc cap); routine distribution notice. |
| 11:43am | ZMM | POs Received from Distributor Trader for A$1.06m | 03178926 | n/a (T>W) | NEW | Headline only — not independently read this run; ZMM also appears in today's screener gainer list (+33.3%, but traded value only $2,000 — category C, sub-$100k liquidity). |
| 11:54am | ACR | Acrux sells pre-FDA portfolio for US$1.8m (A$2.763m) | 03178934 | n/a (T>W) | NEW | CONTENT=read: sells 19 pre-FDA-submission generic products to Sola Pharmaceuticals for US$1.8m (A$2.763m), received in full same day; retains existing commercialised generics; proceeds earmarked for Female Testosterone MDTS Phase III. Small absolute sum relative to typical Phase III costs. |
| 12:07pm | MAQ | MAQ signs IC3SW customer contract and secures funding | 03178942 | n/a (T>W) | NEW | CONTENT=read: Macquarie Data Centres' IC3 SuperWest building (part of a campus expanded 65MW→73MW) leased in full to **a subsidiary of Anthropic, PBC** on a 15-year initial term; ~**A$230m p.a. accounting EBITDA contribution once fully operational**; $950m amended/extended/upsized debt facilities signed to fund delivery. Large, quantified, multi-year contract for an ASX-listed name — one of the more material items in this window. |
| 12:09pm | MAQ | MAQ IC3SW Investor Presentation | 03178944 | n/a (T>W) | NEW | Headline only — not independently read this run (outside the 15-doc cap; same underlying event as the 12:07pm contract announcement above, read). |

---

## Source coverage

| Source | Status | Detail |
|---|---|---|
| ASX today's-announcements listing | OK | Bash curl, HTTP 200, 533,157 bytes, 297 rows parsed, 12:31pm (newest) to 7:30am (oldest). |
| ASX per-company listings (SVL, STV, ROC, IFG, IOV) | OK | All 5 fetched, HTTP 200. |
| ASX header API (market cap/price/volume lookups) | OK | All lookups returned HTTP 200 with usable fields. |
| ASX documents (PDF retrieval + pdftotext) | OK | 16 documents attempted (1 liquid-mover + 15 overlap-window, capped per instructions). **Downloaded: 16/16. Text extracted: 16/16 (all pdftotext exit 0, nonzero chars). Used as basis for a "read" label: 16/16.** No gaps. |
| TradingView screener | OK | Both gainer/loser screens returned under the 40-row cap (10 and 6 rows) — not truncated. |
| TradingView news/get-news | Not used | Primary-document reads supplied sufficient CONTENT evidence for all items prioritised; not needed this run. |
| Non-ASX-native catalyst check (US court/agency) | OK, nothing new found | WebSearch x2 for Dateline Resources (DTR)/Colosseum injunction and general ASX-linked US federal rulings around 15 Dec 2026. No ruling or filing dated after the 9:35am report's coverage was found — DTR situation unchanged (August 2026 preliminary injunction remains in place; stay applications denied; Ninth Circuit stay decision still pending). |
| Company IR / mirrors | Not used | Not required — all prioritised documents were retrieved directly from ASX. |

**Document ladder (idsId | ticker | HTTP | bytes | extracted chars | used?), all pdfURL=`announcements.asx.com.au/asxpdf/20261215/pdf/<code>.pdf`:**

| idsId | Ticker | HTTP | Bytes | Extracted chars | Used? |
|---|---|---|---|---|---|
| 03178807 | SVL | 200 | 450,480 | 9,226 | used |
| 03178851 | PPT | 200 | 511,507 | 5,532 | used |
| 03178852 | WMG | 200 | 7,883,303 | 157,761 | used |
| 03178888 | ANT | 200 | 3,644,073 | 18,827 | used |
| 03178912 | AVL | 200 | 2,620,753 | 20,214 | used |
| 03178914 | E25 | 200 | 2,087,835 | 15,459 | used |
| 03178891 | OIL | 200 | 204,386 | 20,231 | used |
| 03178934 | ACR | 200 | 164,081 | 5,484 | used |
| 03178942 | MAQ | 200 | 143,800 | 8,998 | used |
| 03178894 | NES | 200 | 1,331,468 | 85,419 | used |
| 03178889 | GMN | 200 | 2,763,631 | 57,575 | used |
| 03178878 | FFI | 200 | 256,199 | 2,897 | used |
| 03178885 | RHY | 200 | 553,213 | 7,100 | used |
| 03178872 | CKA | 200 | 371,486 | 9,092 | used |
| 03178877 | MEM | 200 | 257,538 | 8,264 | used |
| 03178863 | SPA | 200 | 181,351 | 7,019 | used |

---

Tools called outside Bash/Read/Write/Edit/Glob/Grep/WebFetch/WebSearch/ToolSearch and the TradingView research tools (run-screener, get-symbol-data, get-news, etc.): **none.**
