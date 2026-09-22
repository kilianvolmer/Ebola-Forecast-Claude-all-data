# Reporting-delay / backfill nowcast — 2026 Bundibugyo (BDBV) outbreak, DR Congo (+ Uganda contingency)

**forecast_date:** 2026-09-22 (from run context; no clock available)
**current reporting week (cohort assessed):** ISO/epi **week 38 = Mon 2026-09-14 → Sun 2026-09-20**, `current_week_ending = 2026-09-20`
**anchor_date:** **2026-09-19** — INSP SitRep **N°128**, data for the reporting day of 19 September 2026 (`spread_summary.json` L883: "INSP's situation report N°128 for the reporting day of 19 September 2026 records 58 new confirmed cases nationally, including 13 community deaths confirmed by post-mortem swab, together with 10 confirmed intra-CTE deaths, taking the cumulative national total to 7,672 confirmed cases and 3,699 confirmed deaths (case fatality 48.2%)"). The DRC `report_history` ends at `date_report 2026-09-20 → 2026-09-19_INSP_report.pdf`, confirming the D+1 publication rhythm. **There is no sitrep for Sunday 20 September anywhere in the repo**, so the anchor covers **6 of the cohort week's 7 days** — the same geometry as the last two runs, which makes the headline directly comparable.
**Note on layer lag:** the *numerical* layer is one day behind the *narrative* layer this run. `DRC_numerical_data_daily.csv` ends at **2026-09-18** (7 614 / 3 676) and `DRC_numerical_data_daily_metadata.json` `insp_fallback` is **2026-09-18**, SitRep **N°127** (`post_url .../sitrep-n127-mvebdb-18-09-2026/`). The 19 September values are taken from the INSP N°128 narrative in `spread_summary.json`, which is the same primary source (INSP) one publication cycle ahead of the scraper. The two agree exactly on every overlapping day (§1).
**Horizons:** +1 = 2026-09-27, +2 = 2026-10-04, +3 = 2026-10-11, +4 = 2026-10-18

**Week arithmetic (re-derived).** 2026-01-01 is a Thursday, so ISO week 1 of 2026 = Mon 2025-12-29 → Sun 2026-01-04 and week *n* opens on 2025-12-29 + 7(*n*−1). Week 37 opened 2026-09-07 (verified last run: 2026-09-07 is 252 days after 2025-12-29, 252/7 = 36). Week 38 therefore opens **Mon 2026-09-14** and closes **Sun 2026-09-20**. Week 39 opened 21 September and has two elapsed days at the forecast date, so **week 38 is the most recent reporting week**, and it closed two days ago.

**What this is.** A nowcast of *recoverable* reporting delay for the most recent reporting week (cases by occurrence/symptom-onset week, deaths by week of death). `unreported_this_week` = the fraction of that week's TRUE cases/deaths absent from the week-38 report **as it stands at the anchor**; `late_report_fraction` = the incremental fraction arriving as late reports in each of the next four weeks; `still_unreported_fraction_+4` = the residual, which is **the bridge to the separately-estimated permanent undercount**, not that estimate itself. This is **not** a four-week count forecast.

**Countries.** **DRC** is the only country with active/ongoing transmission. WHO's **weekly external situation report 18, data as of 13 September 2026** (`spread_summary.json` L883) records the outbreak across **62 health zones in seven provinces**, with **49 of the 62 affected health zones (79.0%) reporting at least one new confirmed case** in the most recent 21 days and 13 (21.0%) none, and **six of the seven provinces with active transmission**. Inside the cohort week INSP added a **63rd affected health zone — Dungu, Haut-Uélé, on 18 September** (`spread_summary.json` L5948, L6526: "one new health zone, Dungu in Haut-Uélé Province, was affected in the last 24 hours, bringing the national count to 63 of 167 affected health zones (37.7%)").
**Uganda is included as an explicitly conditional contingency, not as an affected country.** Its `spread_summary.json` country record (L4009–4015) carries `"status": "ended"` and `"last_confirmed_case_date": "2026-06-21"`; the most recent WHO statement in the repo (external situation report 17, data as of 6 September) lists Uganda's outbreak status as ended at **20 confirmed cases and 2 confirmed deaths plus 1 probable case and 1 probable death** (21 cases, 3 deaths, CFR 14.3%). Uganda's expected TRUE week-38 cohort is ~0 and its rows are the completeness profile that **would** apply to a fresh undetected importation in that week (§6).
**Excluded as single imported / medevac-only cases with no local transmission:** **France** (imported case discharged 4 July, outbreak over under the 42-day norm) and the unnamed European destination of the aid worker medevaced 12 July. Pathoplexus holdings include 2 Germany and 1 France sequences (`flexible_summary.json` L153) — importation artefacts, not transmission.

---

## 1. Sources actually read for this run

| File | What was used |
|---|---|
| `data/processed/DRC_numerical_data_daily.csv` | Daily national cumulative series **through 2026-09-18** (rows 116–121 = 13 Sep → 18 Sep). The **13 September row (7 258 / 3 510 / 1 726) is now present, closing week 37** |
| `data/processed/DRC_numerical_data_daily_metadata.json` | GitHub series `latest_date 2026-09-16` = 7 475 / 3 605 / 1 798 / 905 in isolation; `insp_fallback` for **2026-09-18** (SitRep **N°127**) = 7 614 / 3 676; `insp_gap_fallbacks` for **2026-09-17** (N°126) = 7 541 / 3 639 and **2026-09-14** (N°123) = 7 345 / 3 545; `insp_parser_preferred_overrides` unchanged (8 and 25 August). **No fallback entry exists for 13, 15, 16 or 19 September**, so those days came from the GitHub scraper (13, 15, 16) or, for 19 September, only from the narrative layer |
| `data/spread-summaries/spread_summary.json` | **L883 DRC country record** — daily SitRep **N°122–N°128** narratives for reporting days 13 → 19 September with cumulative, 24-hour and community-vs-CTE death figures and provincial breakdowns, plus **WHO weekly external situation report 18, data as of 13 September 2026** (7 258 cases / 3 510 deaths; "Since report 17 a further 572 confirmed cases and 284 confirmed deaths were reported"; national 21-day cases 1 674 vs 1 782, −6.1%; Ituri −25.0% 1 338→1 004, Nord-Kivu **+76.1%** 314→553, Haut-Uélé −16.7% 120→100, Tshopo 8→13, Bas-Uélé 2→3, Sud-Ubangi 1); **L8–L873 `report_history`** (INSP files through `2026-09-19_INSP_report.pdf`, each dated D+1; the **AfroWHO series 2026-08-02, 08-16, 08-23, 09-06, then the out-of-order backfilled 2026-08-09, then 2026-09-13**); L1766 Ituri; L5410 Nord-Kivu; L5948 Butembo; L6526 Katwa; L4009–4015 Uganda (`status: ended`) |
| `data/context-summaries/context_summary.json` | **L5291** contact follow-up day by day through **19 September**; **L29289** the 19 September contacts-denominator movement; **L4397** harmonisation / revision / internal-inconsistency history (unallocated Ituri treatment-centre deaths: 354 → 361 → 366 → 387 → **408 on 8 September, with no reading since**; WHO's repeated shading of the most recent epi week as "incomplete because of reporting delays"; the 3 August onset-date completeness figures); **L6000** point-of-entry reporting completeness through 19 September; **L7970** laboratory capacity, backlogs and the 19-laboratory statement; **L12675** bed occupancy 17–19 September; **L13234 / L14442** Ituri safe-burial and post-mortem swabbing 14–19 September; L24108, L25239, L26060, L26376, L27956 provincial swab failures; L28205 South Kivu PoE; L29191 threats at North Kivu points of control; L18143 Ituri community-incident reporting completeness; L10248 epidemic-curve documentation |
| `data/npi-summaries/npi_summary.json` | **L753** alert volumes, 24-h verification, validation, investigation and transfers for reporting days **14 → 19 September**; **L2488** Ituri safe-burial pillar day by day; **L3226** provincial laboratory throughput and positivity **14 → 19 September** (all six days present this week); **L12413** ring opening and decontamination 14–19 September; L12956 North Kivu safe-burial pillar |
| `data/web_research/other_findings_summary.json` | **L298 the detection estimate, again explicitly unchanged** — Africa CDC "true number of cases may be **three times** the recorded figure" (AP via ABC News, 2 September), Boum's "only 30 to 40 percent of cases have been detected" (21 August), WHO's "two to four times", and the closing sentence **"No outlet in this round narrows the estimate further or explains the basis for the multiplier."** |
| `data/web_research/effectiveness_summary.json` | **L3469 the Damas health-zone full response suspension from Monday 13 September** over three months of unpaid risk bonuses and PPE supply, with resumption made conditional; **L3615** the 15–16 September ministerial "peak passed / R = 0.9" claim and its countervailing indicators; **L409** Placide Mbala (Africa CDC, 16 September) putting national contact follow-up at ~80% against a 95–100% target; **L3984** vaccination coverage (3 771 doses as of 17 September, all outside the epicentre) and the **Bunia/Mongbwalu launch on 19 September**; **L4157** MSF (20 September) — North Kivu now close to half of new confirmed cases with positivity "risen sharply in recent days"; WHO DG (16 September) "encouraging signs … epidemic continues to grow and to kill" |
| `data/web_research/acceptance_summary.json` | **L3247 Bule health zone (Djugu, Ituri), 14 September — several community deaths per day, teams struggling to secure bodies and obtain post-mortem samples**; L3616 Muyembe (14–16 September) crediting "earlier case detection" for Ituri's improvement; L3569/L3655 the 19 September Bunia vaccination launch |
| `data/web_research/flexible_summary.json` | **L153 the Pathoplexus/LAPIS query of 15 September 2026 — unchanged this run** (905 entries, DRC 847); the 18 August query's **latest sample collection date of 9 August (a 9-day specimen→public-deposition lag)**; **L1222 WHO's 100-day statement (24 August): laboratory capacity expanded to 19 laboratories able to process more than 3 000 samples a day**; L824 the systematic review giving a historical BDBV case-fatality range of **25% to 51%** |
| `data/processed/uganda/numerical_data_uganda_metadata.json` | `dashboard_as_of_date: 2026-07-28`, `dashboard_updated_relative: "Updated 56 days ago"` (49 last run, +7 — consistent), 20 cases, `latest_total_persons_tested: "3525"` — **unchanged for a fourth consecutive week** |
| `data/processed/uganda/numerical_data_uganda_cases.csv` | Case series ends 2026-07-28 at 0 new / 20 cumulative (row 67) |
| `data/raw/bdbv2026_mobility_data/README_bdbv2026_mobility_data.md` + `.../cross-border-movements/processed/cross_border__poe_passengers__static.csv` | Manifest `checked_at 2026-07-27T00:18:32Z`, **unchanged for a ninth run**, carrying no reporting-timeliness signal. Used only for *why* delay is long in border zones (weekly PoE passenger volumes into Uganda = 3 137 + 3 964 + 919 + 1 846 + 9 158 + 4 150 + 7 326 = **30 500**). **Never used to quantify delay.** |
| `reasoning/2026-09-15_future-underreporting.md`, `forecasts/future_underreporting/2026-09-15.csv` | Prior companion, read as a prior, calibrated against (§5) and revised |

**Three data-integrity notes that matter for the arithmetic.**
1. **The narrative and numerical layers agree exactly on every overlapping day.** CSV rows 2026-09-14 → 2026-09-18 are 7 345/3 545, 7 404/3 577, 7 475/3 605, 7 541/3 639, 7 614/3 676; the N°123–N°127 narratives in `spread_summary.json` L883 give the identical cumulative pairs. The 19 September value (7 672 / 3 699) exists only in the narrative layer and is consistent with it: 7 672 − 7 614 = **58** = the stated new confirmed cases ✓ and 3 699 − 3 676 = **23** = 13 community + 10 intra-CTE ✓.
2. **WHO and INSP reconcile exactly on the matching date, for a second consecutive week.** WHO external situation report **18** (data as of **13 September**) gives cumulative **7 258 confirmed cases and 3 510 confirmed deaths**; the INSP daily series gives 7 258 / 3 510 for 13 September. WHO's stated "a further 572 confirmed cases and 284 confirmed deaths … since report 17" equals 7 258 − 6 686 = 572 ✓ and 3 510 − 3 226 = 284 ✓. **Where the authoritative weekly layer and the national daily layer both exist, they agree to the unit**, so no source-precedence adjustment is needed. (Where the two ever disagree I take WHO/INSP over the GitHub scraper; here they do not.)
3. **Residual scraper gaps.** CSV rows for 11, 12, 17 and 18 September carry blanks for `recovered` / `in isolation`, matching the `missing_columns` lists in the metadata; 19 September is absent from the CSV entirely. Neither affects the confirmed-case or confirmed-death series used here.

---

## 2. Choice of current week, and the truncation evidence

**The anchor is one day short of the week end for a third consecutive run.** The repo's newest INSP artefact is N°128 for **Saturday 19 September**; no report for Sunday 20 September exists (on the observed D+1 rhythm it would be posted on 21 September). **The horizon-0 window therefore covers 6 of the cohort week's 7 days**, and the seventh day contributes exactly zero to horizon 0. The level of `unreported_this_week` is therefore directly comparable with the 2026-09-08 and 2026-09-15 runs (both 6/7) but **not** with the 2026-09-01 run (7/7).

**How big is that calendar effect, measured?** Four Sundays have now been observed with a complete anchor:

| Sunday | Δ cases | Δ deaths | 6-day mean cases | 6-day mean deaths | Sunday ratio (cases) | Sunday ratio (deaths) | Sunday share of week (cases) | (deaths) |
|---|---|---|---|---|---|---|---|---|
| 23 Aug (N°101) | +70 | +38 | (563−70)/6 = 82.17 | (302−38)/6 = 44.00 | 0.852 | 0.864 | 70/563 = 12.43 % | 38/302 = 12.58 % |
| 30 Aug (N°108) | +59 | +39 | (516−59)/6 = 76.17 | (270−39)/6 = 38.50 | 0.775 | 1.013 | 59/516 = 11.43 % | 39/270 = 14.44 % |
| 6 Sep | +82 | +51 | (586−82)/6 = 84.00 | (276−51)/6 = 37.50 | 0.976 | 1.360 | 82/586 = 13.99 % | 51/276 = 18.48 % |
| **13 Sep (N°122)** | **+58** | **+35** | (572−58)/6 = 85.67 | (284−35)/6 = 41.50 | **0.677** | **0.843** | 58/572 = 10.14 % | 35/284 = 12.32 % |

Means: **0.820 for cases, 1.020 for deaths**; Sunday share **12.00 % of cases, 14.46 % of deaths**. **The anchor therefore holds ≈ 88.0 % of the cohort week's own report-date case flow and ≈ 85.5 % of its death flow** before any onset-lag consideration. This is a directly measured, in-repo right-truncation of the reported layer.

**The missing Sunday is again proven to be delay, not loss — now for a fourth consecutive week.** Sunday **13 September** (+58 cases, +35 deaths) is now present in the processed daily CSV (row 116) **and** in WHO external situation report 18. It arrived through the GitHub scraper channel (no `insp_gap_fallbacks` entry for 13 September exists), while the INSP narrative for that day is N°122. Four consecutive Sundays — 23 August, 30 August, 6 September, 13 September — have now been recovered inside the +1 window.

**The 33-day report-layer backfill is now pinned down, and a second weekly report is still missing.** In `spread_summary.json` `report_history` the AfroWHO series runs `2026-08-02, 2026-08-16, 2026-08-23, 2026-09-06,` then the out-of-order **`2026-08-09`**, then **`2026-09-13`**. Two things follow. (i) The WHO weekly report with data as of **9 August** entered the repository between the 6 September and 13 September items, i.e. **9 August → ≈ 11 September = 33 days ≈ 4.7 weeks** — the strongest in-repo evidence that a non-trivial share of a cohort week's information arrives *beyond* the four-week horizon, and the reason the tail beyond +4 is kept non-trivial. (ii) **No AfroWHO item dated 2026-08-30 exists at all** (WHO report 16, data as of 30 August), even though report 17 quotes its cumulative totals (6 100 / 2 950) — a weekly report still absent from the repo's report layer 23 days after its data date.
Pulling the other way: the **2026-09-13 AfroWHO item (report 18) is present**, so the authoritative weekly layer for the *previous* cohort week arrived inside the +1 window and reconciled to the unit. Both facts are used in §3.4 to set the size of the +1→later lump shift.

**WHO continues to name reporting delay as an active confounder at the recent end of the curve** (`context_summary.json` L4397): it repeatedly "marks the most recent epidemiological week in its curve as incomplete because of reporting delays", and its 6 September caution that a 21-day decline "should be interpreted cautiously given reporting delays and retrospective data reconciliation" has not been withdrawn.

**Named week-38 items still missing or unreconciled:**
* **The anchor day is explicitly flagged incomplete by INSP itself.** National contact follow-up fell from 87.8 % (18 Sep) to **79.9 % on 19 September**, INSP "explicitly attributing the retreat to a fall in reporting completeness in several health zones" (`context_summary.json` L5291). The same day the contacts denominator jumped ~8 % (30 541 → 32 958) with Ituri's own base rising 14 861 → 17 365 while North Kivu's fell 13 801 → 12 981, so "day-to-day movements in the national indicator continue to reflect changes in the base as well as in field performance" (L29289).
* **A 63rd health zone (Dungu, Haut-Uélé) was added on 18 September**, two days before the week end, with no surveillance history of its own.
* **Sud Ubangi still does not transmit alert data.** `npi_summary.json` L753 records for **14 September** that "six of the seven affected provinces (Sud-Ubangi not reporting) transmitted alert-management data" and for **16 September** "the six affected provinces other than Sud-Ubangi". Its contact follow-up stood at **41.0 % (16/39)** on 14, 15 and 16 September before jumping to 73.5 % (17 Sep) and 100 % (18–19 Sep) — an indicator that moves in steps because the channel is being built, not because the field is changing. On **18 September** the samples taken around **two community deaths in Sud-Ubangi were sent away with results still awaited**, and on **15 September** three Sud-Ubangi samples were pending (`npi_summary.json` L3226).
* **South Kivu's point-of-entry reporting completeness stayed frozen at 55.6 % (5 of 9)** on 14, 15, 16, 17 and 18 September — "the largest completeness gap nationally" (`context_summary.json` L28205).
* **Ituri's unallocated treatment-centre death pool has no reading at all since 8 September (408).** `context_summary.json` L4397 runs 354 (3 Sep) → 361 (4 Sep) → 366 (5 Sep) → 387 (7 Sep) → 408 (8 Sep) and then stops. Eleven days without a figure for a pool that was growing at **+21/day**.
* **Ituri community-incident reporting covered only 8 of 28 health zones (29 %) on 17 September and 11 of 28 (39 %) on 18 September** (`context_summary.json` L18143).
* **A full response stoppage ran through the entire cohort week.** Radio Okapi (14 September) and a corroborating Telegram relay report doctors, nurses, hygienists and community health workers in **Damas health zone (Djugu, Ituri) suspending Ebola response activities from Monday 13 September** over three months of unpaid risk bonuses and PPE supply, with resumption made conditional (`effectiveness_summary.json` L3469). No resumption is recorded anywhere in the repo. In addition the **Nizi health-zone decontamination teams were on strike over non-payment on 14 September** (`npi_summary.json` L12413), and INSP records **threats against the providers of North Kivu's points of control on 16 September**, with no security support on the Butembo-axis crossings (`context_summary.json` L29191).
* **Bodies still passing unsampled.** A body intercepted at **Uguro (Mahagi, Ituri) on 14 September** was validated as an alert but not swabbed, only half the province's intercepted bodies being swabbed that day; **10 bodies at Fataki and Mandima were left unswabbed on 15 September** for want of inputs and teams and through family refusal; a body at **CM Horizon, Makiso-Kisangani on 15 September** could not be swabbed because the sampling team could not be mobilised; a body at the **PK10 point of control (Isiro, Haut-Uélé) on 17 September** was forcibly recovered by the family, so **0 %** of that province's intercepted bodies were swabbed that day; and **12 of 79 Ituri bodies (15.2 %) went unswabbed on the anchor day, 19 September**.
* **Nine bodies were carried over from 18 to 19 September** in Ituri's safe-burial pillar — a measured one-day queue on a base of ~90 daily death alerts.
* **Community deaths are outrunning the teams in Bule.** Radio Okapi and Congo Quotidien (14 September, `acceptance_summary.json` L3247) report several deaths a day in the community in **Bule health zone (Djugu, Ituri)** with response teams "struggling to secure the bodies, take the required samples and organise dignified and safe burials".
* **The epidemic curve's own documentation is now seven weeks stale.** The last published figure remains that of 3 August: the curve rested on only **3 066** confirmed cases with vital status and date of symptom onset against a cumulative of 3 874 → onset-date coverage **79.1 %**; the demographic pyramids on 3 415 (88.2 %) (`context_summary.json` L4397). A case that never receives an onset date never joins any onset week; that structural loss sits inside the +4 residual, not in the recoverable part.

---

## 3. Arithmetic — how big is the delayed stream? (DRC)

### 3.1 Weekly report-date increments (weeks end Sunday; INSP sitrep values by reporting day)

| Epi week | Dates | Cum. cases at week end | Δ cases | Cum. deaths | Δ deaths |
|---|---|---|---|---|---|
| 30 | 20–26 Jul | 3 262 | 839 | 1 437 | 470 |
| 31 | 27 Jul–2 Aug | 3 802 | 540 | 1 707 | 270 |
| 32 | 3–9 Aug | 4 381 | 579 | 2 011 | 304 |
| 33 | 10–16 Aug | 5 021 | 640 | 2 378 | 367 |
| 34 | 17–23 Aug | 5 584 | 563 (complete) | 2 680 | 302 (complete) |
| 35 | 24–30 Aug | 6 100 | 516 (complete) | 2 950 | 270 (complete) |
| 36 | 31 Aug–6 Sep | 6 686 | 586 (complete) | 3 226 | 276 (complete) |
| 37 | 7–13 Sep | **7 258** | **572 (complete — closed this run)** | **3 510** | **284 (complete)** |
| **38** | **14–20 Sep** | **7 672 (as of Sat 19 Sep)** | **414 in 6 of 7 days** | **3 699** | **189 in 6 of 7 days** |

Week 38 day by day (SitReps N°123–N°128, `spread_summary.json` L883; CSV rows 117–121 for 14–18 Sep):

| Reporting day | Cum. cases | Δ cases | Cum. deaths | Δ deaths | Community / CTE deaths | Provincial confirmations | Note |
|---|---|---|---|---|---|---|---|
| Mon 14 Sep (N°123) | 7 345 | +87 | 3 545 | +35 | 26 / 9 | Ituri 57, NK 21, HU 9 | Contact follow-up rebounds to 89.3 %; Nizi decontamination teams on strike; Uguro body unswabbed |
| Tue 15 Sep (N°124) | 7 404 | +59 | 3 577 | +32 | 16 / 16 | Ituri 35, NK 21, BU 2, Tshopo 1 | 10 bodies unswabbed at Fataki/Mandima; 3 Sud-Ubangi samples pending |
| Wed 16 Sep (N°125) | 7 475 | +71 | 3 605 | +28 | 18 / 10 | Ituri 41, NK 27, HU 2, Tshopo 1 | Sud-Ubangi again not reporting alerts; threats at NK points of control |
| Thu 17 Sep (N°126) | 7 541 | +66 | 3 639 | +34 | 16 / 18 | Ituri 37, NK 20, Tshopo 5, HU 4 | **Validation dump: 1 329 suspected cases validated** (see §3.3); Isiro body forcibly recovered |
| Fri 18 Sep (N°127) | 7 614 | +73 | 3 676 | +37 | 25 / 12 | Ituri 46, NK 18, HU 6, Tshopo 3 | **63rd health zone (Dungu, HU)**; two Sud-Ubangi community-death samples sent, results awaited |
| Sat 19 Sep (N°128) | 7 672 | +58 | 3 699 | +23 | 13 / 10 | Ituri 38, NK 14, HU 5, Tshopo 1 | **Contact follow-up falls to 79.9 %, INSP citing reporting completeness**; 12 of 79 Ituri bodies unswabbed |

Sums: 87+59+71+66+73+58 = **414** = 7 672 − 7 258 ✓. 35+32+28+34+37+23 = **189** = 3 699 − 3 510 ✓. Community + CTE reconciles day by day: 26+9 = 35 ✓, 16+16 = 32 ✓, 18+10 = 28 ✓, 16+18 = 34 ✓, 25+12 = 37 ✓, 13+10 = 23 ✓ (community total 114, CTE total 75, 114+75 = 189 ✓). Provincial confirmations sum exactly to the national daily figure on **all six days**: 57+21+9 = 87 ✓, 35+21+2+1 = 59 ✓, 41+27+2+1 = 71 ✓, 37+20+5+4 = 66 ✓, 46+18+6+3 = 73 ✓, 38+14+5+1 = 58 ✓.

**Both flows fell sharply.** Week-38 six-day mean = 414/6 = **69.00 cases/day** against week 37's comparable first-six-days 514/6 = 85.67 (**−19.5 %**) and its full-week 572/7 = 81.71 (**−15.6 %**). Deaths 189/6 = **31.50/day** against 41.50 on the six-day basis (**−24.1 %**) and 40.57 on the full-week basis (**−22.4 %**). Applying the measured Sunday ratios (0.820 cases, 1.020 deaths) to the six-day means gives a projected Sunday 20 September of **0.820 × 69.00 ≈ 57 cases** and **1.020 × 31.50 ≈ 32 deaths**, hence a projected **full week-38 report-date increment ≈ 471 cases / 221 deaths** — cases **−17.7 %** on week 37 (572), deaths **−22.2 %** (284). *(This projection is used only for the implied-count context in §3.7; it does not enter the fractions.)*

*Calibration of the projection method:* last run projected week 37 at 588 cases / 294 deaths from a 6/7 anchor; the realised full week is **572 / 284**, i.e. the projection **over-shot by 2.8 % on cases and 3.5 % on deaths** (the run before under-shot by 2.4 % / 6.2 %). The Sunday ratios have been updated with that fourth observation, which lowered the case ratio from 0.868 to 0.820 and the death ratio from 1.079 to 1.020.

**Is the fall real?** WHO report 18 puts the national 21-day change at **−6.1 % (1 674 vs 1 782)** with a pronounced redistribution: Ituri **−25.0 %** (1 338→1 004) but **Nord-Kivu +76.1 %** (314→553), the province's share of newly reported cases rising to 33.0 %. MSF (20 September, `effectiveness_summary.json` L4157) says North Kivu now accounts for close to half of new confirmed cases with positivity risen sharply. The week-38 fall is therefore not a uniform epidemiological decline, and §3.3 shows a large concurrent contraction in specimen throughput. Both readings matter for R (§3.5).

### 3.2 Batch component: a ninth consecutive week with essentially none

**Week 30 (measured by WHO, report 11).** "Of the 839 additional confirmed cases and 470 additional confirmed deaths reported since 19 July, **272 cases and 174 deaths were identified through retrospective data reconciliation (batch reporting)**" (`context_summary.json` L4397). Batch share **32.4 %** of cases, **37.0 %** of deaths.
**Week 31.** WHO report 12 attributes the lower increases to "the absence of the large retrospective data reconciliation"; identified death backfill +31 of 270, case backfill −4 of 540.
**Week 32.** ≈ 0 for cases; −2 of 304 for deaths.
**Week 33.** Net −1 case, +3 deaths.
**Week 34.** +1 case (Tshopo harmonisation, 19 August) and +1 case (Haut-Uélé correction, 22 August); no retrospective death movement.
**Weeks 35, 36 and 37.** Zero identified movement.
**Week 38.** Scanning L4397 day by day for 14–19 September, **no retrospective case or death movement is recorded at all** — no provincial database integration, no harmonised-database footnote of the 22 July kind, no reallocation event. The only reconciliation-adjacent items are the frozen unallocated Ituri pool (408, last read 8 September) and the 19 September completeness caveat.

**Identified batch share of the week-38 increment: cases 0/414 = 0.00 %; deaths 0/189 = 0.00 %.**
Combining weeks 30–38:
cases (272 − 4 + 0 − 1 + 2 + 0 + 0 + 0 + 0) / (839+540+579+640+563+516+586+572+414) = **269 / 5 249 = 5.125 %**
deaths (174 + 31 − 2 + 3 + 0 + 0 + 0 + 0 + 0) / (470+270+304+367+302+270+276+284+189) = **206 / 2 732 = 7.540 %**
**Ratio deaths : cases = 7.540 / 5.125 = 1.471**, against 1.459 last run, 1.450 before that and 1.42 before that. Deaths still backfill about **1.47×** as much as cases — the anchor for the R_deaths/R_cases ratio in §3.5.

**The harmonisation lump is now nine weeks overdue.** The three large events fell on 16 June, the period to 5 July, and 22 July (+272 cases / +174 deaths from integration of the harmonised Ituri and North Kivu databases) — intervals of 19 and 17 days. **22 July + 59 days = 19 September**, still nothing. Meanwhile the visible unreconciled pool has gone dark: Ituri's unallocated treatment-centre deaths were last published at **408 on 8 September**, growing at +21/day, and no figure has appeared since. A pool counted in the national death total but attributable to no health zone, whose size is now unknown, is exactly the mechanism that produces a late lump.

### 3.3 Onset → national-report lag: the pipeline, stage by stage, for week 38

**Front end (alert → verification → validation → investigation), `npi_summary.json` L753.**

| Reporting day | Alerts | Verified within 24 h | Validated as suspected | Investigated | Transferred | Provinces transmitting |
|---|---|---|---|---|---|---|
| 14 Sep | 2 022 | 1 568 (**77.5 %**) | 413 | 408 (98.8 %) | 207 | **6 of 7** (no Sud-Ubangi) |
| 15 Sep | 2 590 | 1 963 (**75.8 %**) | 423 | 423 (100 %) | 185 | 7 of 7 |
| 16 Sep | 2 222 | 1 922 (**86.5 %**) | 417 | 417 (100 %) | 202 | **6 of 7** (no Sud-Ubangi) |
| 17 Sep | 2 819 | 2 507 (**88.9 %**) | **1 329** | 1 329 (100 %) | 201 | 7 of 7 |
| 18 Sep | 1 852 | 1 447 (**78.1 %**) | 360 | 360 (100 %) | 183 | 7 of 7 |
| 19 Sep | 2 399 | 2 132 (**88.9 %**) | 427 | 417 (97.7 %) | 179 | 7 of 7 |

* **Week-38 alert volume = 2 022+2 590+2 222+2 819+1 852+2 399 = 13 904 over six days = 2 317.3/day** against week 37's 11 744/6 = 1 957.3/day — **+18.4 %**, while confirmations fell 19.5 %. The front end is casting a materially wider net.
* **24-h verification: pooled 11 539/13 904 = 82.99 %** against week 37's pooled 81.74 % — **+1.25 points**, a modest recovery, though 15 September (75.8 %) was the weakest day of the last fortnight.
* **A measured one-day validation dump on 17 September.** 1 329 alerts were validated as suspected cases, against a five-day mean of (413+423+417+360+427)/5 = **408.0/day** — a **3.26× jump**, i.e. **≈ 921 excess validations ≈ 2.3 weeks of normal validation throughput cleared in a single day**, and **all 1 329 were investigated (100 %)**. This is a directly observed backlog clearance at the validation stage inside the cohort week, and it is the strongest in-repo evidence this run that the fast catch-up channel is live.
* **Validated share of alerts** = 3 369/13 904 = 24.2 % including the dump; **excluding 17 September, 2 040/11 085 = 18.4 %** against week 37's 20.2 % — **−1.8 points**: many more alerts, a lower share of them genuine.
* **Transfers of validated suspects**: 1 157/3 369 = 34.3 % with the dump; **excluding 17 September, 956/2 040 = 46.9 %** against week 37's 49.85 % — **−3.0 points**.

**Contacts (`context_summary.json` L5291, L29289).** National follow-up: **89.3 %** (14 Sep, 31 389/35 158), **87.4 %** (15 Sep, 28 065/32 094), **87.6 %** (16 Sep, 26 181/29 873), **87.2 %** (17 Sep, 27 842/31 902), **87.8 %** (18 Sep, 26 803/30 541), **79.9 %** (19 Sep, 26 319/32 958).
* Week-38 mean = (89.3+87.4+87.6+87.2+87.8+79.9)/6 = 519.2/6 = **86.53 %**, against week 37's 86.6 % — **flat (−0.1 point)** — but the fall is concentrated entirely on the anchor day and INSP attributes it to reporting completeness, not field performance.
* **The denominator expanded sharply.** Mean contacts-to-follow = (35 158+32 094+29 873+31 902+30 541+32 958)/6 = 192 526/6 = **32 087.7**, against week 37's 25 789 — **+24.4 %** — while confirmed cases per day fell 19.5 %. Contacts listed per daily confirmed case rose from 25 789/85.67 = **301** to 32 088/69.00 = **465** (**+54 %**). More cases should therefore be found as listed contacts (the fastest lane) rather than as walk-ins or deaths.
* Haut-Uélé (69.3–83.1 %) and Tshopo (75.3–83.9 %) remain the persistent laggards even on days when the national rate is above threshold; Bas-Uélé was still searching on 18 September for contacts never seen at the **35th day in Buta** and the 23rd day in Ganga, Poko and Viadana.
* Africa CDC's Placide Mbala (16 September, `effectiveness_summary.json` L409) puts national follow-up at "about 80 percent" against a 95–100 % target — a lower read than INSP's published mid-80s.

**Middle (sample → result), `npi_summary.json` L3226.** All six days have provincial laboratory lines this week (week 37 had only four):
14 Sep Ituri 203 → 57 (28.1 %), NK 151 → 21 (13.9 %), HU 45 → 9 (20.0 %), Tshopo 5 → 0, BU 5 → 0 ⇒ **409 / 87**;
15 Sep Ituri 177 → 35 (19.8 %), NK 160 → 21 (13.1 %), HU 13 → 0, Tshopo 6 → 1 (16.7 %), BU 6 → 2 (33.3 %) ⇒ **362 / 59**;
16 Sep Ituri 204 → 41 (20.1 %), NK 217 → 27 (12.4 %), HU/Isiro 16 → 2 (12.5 %), Tshopo 7 → 1 (14.3 %), BU 3 → 0 ⇒ **447 / 71**;
17 Sep Ituri 165 → 37 (22.4 %), NK 171 → 20 (11.7 %), HU/Isiro 21 → 4 (19.0 %), Tshopo 17 → 5 (29.4 %), BU 3 → 0 ⇒ **377 / 66**;
18 Sep Ituri 200 → 46 (23.0 %), NK 116 → 18 (15.5 %), HU/Isiro 34 → 6 (17.6 %), Tshopo 6 → 3 (50.0 %), BU 4 → 0 ⇒ **360 / 73**;
19 Sep Ituri 151 → 38 (25.2 %), NK 116 → 14 (12.1 %), HU/Isiro 19 → 5 (26.3 %), Tshopo 4 → 1 (25.0 %), BU 2 → 0 ⇒ **292 / 58**.
* Six-day totals: **2 247 samples, 414 positives ⇒ 374.5 samples/day at 18.43 % positivity**.
* **This is the single most important stage change of the week. Throughput fell 22.0 % while positivity rose 1.25 points.** Week 37, excluding the one-day Haut-Uélé backlog dump of 10 September, ran at **480.3 samples/day at 17.18 %**; week 36 at 481.8/day at 17.40 %. Testing had been flat for three weeks; it has now contracted sharply, and the yield per test has risen. **Fewer specimens per case detected at a higher hit rate is the classic signature of a narrowing net**, and it is the reverse of last week's "flat testing at flat positivity", which was the explicit reason R was held rather than cut.
* **Specimens per validated suspected case fell 1.24 → 0.92.** Week 37 ex-dump: 1 921 samples / 1 552 validated (7–10 Sep) = 1.24. Week 38 ex-17 September: (2 247 − 377) / 2 040 = 1 870/2 040 = **0.92**. A growing share of validated suspected cases is not being sampled within the day.
* **Capacity is not the constraint.** WHO's 100-day statement (24 August, `flexible_summary.json` L1222) credits the network with **19 laboratories able to process more than 3 000 samples a day**; week-38 national throughput of 374.5/day is **≈ 12 % of that**. No reagent stockout or laboratory closure appears anywhere in the repo for 14–19 September. The contraction is therefore in specimen collection and transport in the field — exactly the stage that the Damas stoppage, the Nizi decontamination strike and the North Kivu point-of-control threats attack.
* **The provincial positives sum exactly to the day's national confirmations on all six days** (87, 59, 71, 66, 73, 58). **The result → national-sitrep step therefore has no measurable lag for provinces that transmit**; the delay is entirely upstream and in the provinces that do not (Sud Ubangi on 14 and 16 September; South Kivu absent from the case tables throughout).
* Corroborating a multi-day laboratory-to-record lag: the Pathoplexus/LAPIS query of 18 August found the **latest sample collection date present was 9 August — a 9-day specimen→public-deposition lag**; the record is unchanged this run (905 entries at the 15 September query, DRC 847). Sequencing covers ~84 entries/week against ~471 confirmed cases/week, so this is corroboration of pipeline length, **not** a surveillance notification lag, and is not used to set any number.

**Death ascertainment — the lane that improved on both ascertainment and routing.**
* **Community deaths confirmed by post-mortem swab, week 38: 26+16+18+16+25+13 = 114 of 189 = 60.3 %**, against week 37's 170/249 = 68.3 % on the comparable six-day basis — an **8.0-point fall**. Correspondingly the **intra-CTE share rose 31.7 % → 39.7 %** (79/249 → 75/189). Deaths are increasingly occurring among patients already isolated and already confirmed, which is the fastest reporting lane and is same-day attributable.
* **Ituri post-mortem swab coverage of death alerts rose 66.9 % → 68.8 %.** Week 38 (`npi_summary.json` L2488, `context_summary.json` L13234/L14442): 14 Sep 54 swabs of 79 alerts (61 burials), 15 Sep 61/83 (66 burials), 18 Sep 69/104 (80 burials), 19 Sep 67/99 (81 burials, 9 carried over) ⇒ **251 swabbed of 365 death alerts = 68.8 %** on the four days with alert totals, against week 37's 356/532 = 58.6→66.9 %. On the bodies-presented basis, **251 of 290 = 86.6 %** against week 37's 356/429 = 83.0 % — **+3.6 points**.
* **North Kivu's safe-burial pillar swabbed essentially every body**: 58/58 (100 %) on 15 September, 56/56 (100 %) on 16 September, 60/61 (98.4 %) on 17 September with the single failure at Katwa attributed to community resistance in Vihole (`npi_summary.json` L12956, `context_summary.json` L26376).
* **A measured one-day queue.** INSP records **nine bodies carried over from 18 to 19 September** in Ituri — a ~9 % one-day carry-over on a base of ~90 daily death alerts.
* **Pulling the other way:** the **unallocated Ituri treatment-centre death pool has no reading since 408 on 8 September**; **12 of 79 Ituri bodies (15.2 %) went unswabbed on the anchor day**; 10 were left unswabbed at Fataki and Mandima on 15 September for want of inputs, teams and family refusal; the Uguro (Mahagi) interception on 14 September was not swabbed; the Isiro PK10 body was forcibly recovered by the family on 17 September (0 % of Haut-Uélé's intercepted bodies swabbed); the CM Horizon body at Makiso-Kisangani could not be swabbed on 15 September because the sampling team could not be mobilised; and **Bule health zone (Djugu) is reported on 14 September to be losing several community deaths a day** to teams unable to secure the bodies. North Kivu's zone-level confirmed-case fatality remains the highest in the country (Butembo 64.4–66.1 %, Katwa ~64 %).

**Structural reasons the tail is long.**
* **A 63rd affected health zone (Dungu, Haut-Uélé) was added on 18 September**, and **Sud Ubangi still transmits no alert data**; its two community deaths of 18 September had samples in transit with results awaited at the anchor. WHO's standing caution is that first cases in newly reporting zones may reflect previously undetected transmission; their week-38 occurrences enter the national count only as reporting matures.
* **South Kivu's point-of-entry reporting has been frozen at 55.6 % (5 of 9) for five consecutive days**, "the largest completeness gap nationally", and the province appears in no case table.
* **Response-worker stoppages spanning the whole cohort week**: Damas health zone (Djugu, Ituri) fully suspended from 13 September with no recorded resumption; Nizi decontamination teams on strike 14 September; threats against North Kivu point-of-control providers on 16 September with no security support on the Butembo axis.
* Pulling the other way, and these are genuine +0/+1/+2 accelerants that will also surface older backlog: **points of entry back near-complete** — national report completeness **93.9 % (17 Sep), 92.1 % (18 Sep), 96.2 % (19 Sep)** with all strategic points functional and 265 594 travellers screened at 96.6 % on the anchor day (`context_summary.json` L6000, L15733); **North Kivu bed pressure eased from 150.0 % on 12 September to 95.2 % (17 Sep), 98.2 % (18 Sep) and 95.6 % (19 Sep)** on standards-compliant structures, with Ituri at 42.4–43.3 % of 1 015 beds (`context_summary.json` L12675); **Ituri ring opening rose from 33.6 % to 57.0 %** — 21/57, 26/42, 29/41, 27/44, 23/37 = 126 of 221 across the five days with data (`npi_summary.json` L12413); **Ervebo vaccination reached the epicentre on 19 September** (Bunia and Mongbwalu health zones, after 3 771 doses given entirely outside the epicentre as of 17 September); and Muyembe (14–16 September) attributes Ituri's improvement partly to **"earlier case detection"**.

**Direct measured onset→report interval anywhere in the repo:** Uganda's last case — **symptoms 15 June, entered Uganda 19 June, isolated 20 June, reported 21 June = 6 days** — a border detection with <24 h turnaround. The DRC-side quantification remains the medRxiv back-calculation of 12 August (transmission onset 19 April against a WHO alert on 5 May = 16 days, laboratory confirmation 14 May = 25 days). Used only as corroboration that the pipeline is long.

### 3.4 The delay PMF actually used (DRC)

Onsets are taken as uniform over the 7 days of week 38 (Mon 14 Sep = day 1 … Sun 20 Sep = day 7). A case with onset on day *d* occurs on 13 Sep + *d*. It appears in the horizon-0 report iff its onset→national-report lag *L* ≤ (**19 Sep** − onset) = **6 − d**, i.e. windows 5, 4, 3, 2, 1, 0 and **−1 (day 7 contributes nothing)**. Cumulative capture by the end of horizon week +k (cut-off **20 Sep** + 7k) uses the window **7k + 7 − d**.

**Net stage arithmetic, week 37 → week 38 (case lane).**

| Stage change, measured | Effect on the case median |
|---|---|
| **Laboratory throughput −22.0 %** (480.3 → 374.5 samples/day) at **positivity +1.25 points** (17.18 % → 18.43 %) — fewer specimens taken per case found | **+0.10 d** |
| **Specimens per validated suspected case 1.24 → 0.92** — a growing queue between validation and sampling | **+0.07 d** |
| 24-h alert verification pooled **81.74 % → 82.99 %** (+1.25 pts) | **−0.02 d** |
| **Alert volume +18.4 %** (1 957.3 → 2 317.3/day) against a 19.5 % fall in confirmations — a wider front-end net | **−0.05 d** |
| **The 17 September validation dump**: 1 329 validations against a 408/day mean ≈ 921 excess ≈ 2.3 weeks of queue cleared in a day, all investigated | **−0.04 d** |
| **Contacts-to-follow denominator +24.4 %** (25 789 → 32 088); contacts per daily case 301 → 465 — more cases found as listed contacts | **−0.09 d** |
| Contact follow-up rate flat (86.6 % → 86.53 %) **but the anchor day fell to 79.9 %, INSP citing a fall in reporting completeness in several health zones** | **+0.06 d** |
| Points of entry near-complete (**93.9 / 92.1 / 96.2 %** on 17–19 Sep) with all strategic points functional | **−0.03 d** |
| North Kivu bed pressure **150.0 % → 95.2–98.2 %**; Ituri ring opening **33.6 % → 57.0 %** | **−0.04 d** |
| Strikes and threats spanning the week: **Damas fully suspended from 13 Sep (no resumption recorded)**, Nizi decontamination teams (14 Sep), North Kivu point-of-control providers threatened (16 Sep) | **+0.06 d** |
| A **63rd health zone (Dungu, 18 Sep)**; **Sud Ubangi transmitting no alerts** on 14 and 16 Sep; South Kivu's PoE frozen at 55.6 % for five days | **+0.04 d** |
| Death-first ascertainment: community deaths 114 of a projected 471-case cohort = **24.2 %**, against 170/572 = 29.7 % (at ~+5 d for that subgroup) | **−0.02 d** |
| **Net** | **+0.04 d** |

The case CDF is therefore shifted **0.04 d slower** than last run, to a median of **≈ 6.88 days** (last run 6.84 d):

F(0)=0.012, F(1)=0.041, F(2)=0.096, F(3)=0.171, F(4)=0.258, F(5)=0.346, F(6)=0.432, F(7)=0.509, F(8)=0.578, F(9)=0.637, F(10)=0.687, F(11)=0.728, F(12)=0.763, F(13)=0.792, F(14)=0.817, F(21)=0.906, F(28)=0.952, F(35)=0.974 (linear interpolation between anchors).
Median check: 0.5 falls between F(6)=0.432 and F(7)=0.509 → 6 + 0.068/0.077 = **6.88 d**.

* **horizon 0** = (1/7)[F(5)+F(4)+F(3)+F(2)+F(1)+F(0)+0] = (1/7)(0.346+0.258+0.171+0.096+0.041+0.012) = 0.924/7 = **0.13200**
* cumulative by +1 = (1/7)[F(13)+F(12)+F(11)+F(10)+F(9)+F(8)+F(7)] = (1/7)(0.792+0.763+0.728+0.687+0.637+0.578+0.509) = 4.694/7 = **0.67057** → incremental +1 = **0.53857**
* cumulative by +2 = (1/7)[F(20)…F(14)] = (1/7)(0.8933+0.8806+0.8679+0.8551+0.8424+0.8297+0.817) = 5.986/7 = **0.85514** → incremental +2 = **0.18457**
* cumulative by +3 = (1/7)[F(27)…F(21)] = (1/7)(0.9454+0.9389+0.9323+0.9257+0.9191+0.9126+0.906) = 6.480/7 = **0.92571** → incremental +3 = **0.07057**
* cumulative by +4 = (1/7)[F(34)…F(28)] = (1/7)(0.9709+0.9677+0.9646+0.9614+0.9583+0.9551+0.952) = 6.730/7 = **0.96143** → incremental +4 = **0.03572**; beyond +4 = **0.03857**

**Calendar effect isolated.** With a 7-of-7-day anchor on this same CDF the horizon-0 share would be (1/7)[F(6)+F(5)+…+F(0)] = 1.356/7 = **0.19371**. **The missing seventh reporting day is worth −0.0617 of on-time capture** — again by far the largest single component of the level, and unchanged in magnitude from last run because the anchor geometry is unchanged.

**Lump shift.** I move **0.042** out of +1 into the later horizons: +2 (+0.023), +3 (+0.013), +4 (+0.006). This is slightly *less* than last run's 0.045, and the reasons cut both ways.
*For a larger shift:* a ninth consecutive week with zero identified batch movement; the unallocated Ituri death pool dark since 8 September; the confirmed **33-day** AfroWHO backfill and the **still-absent 2026-08-30 weekly report**; a 63rd health zone added two days before the week end; Sud Ubangi with no alert channel; Damas suspended all week.
*Against:* the **17 September validation dump** proves the pipeline can clear ~2.3 weeks of queue in a day; and the **WHO weekly layer for week 37 (AfroWHO 2026-09-13, report 18) arrived inside the +1 window and reconciled to the unit**, which is the single cleanest observation this run that the +1 lane delivers.

PMF used, conditional on the case ever being reported:

**Cases (DRC): w = (0.132, 0.497, 0.208, 0.084, 0.042), beyond +4 = 0.039** (Σ = 1.000 on the unrounded values 0.13200, 0.49657, 0.20757, 0.08357, 0.04172, 0.03857)

**Net stage arithmetic, week 37 → week 38 (death lane).**

| Stage change, measured | Effect on the death median |
|---|---|
| Community-death share of confirmed deaths **68.3 % → 60.3 %**; intra-CTE share 31.7 % → **39.7 %** — more deaths among already-isolated, already-confirmed patients, attributed same day | **−0.24 d** |
| Ituri post-mortem swab coverage of death alerts **66.9 % → 68.8 %**; bodies-swabbed share **83.0 % → 86.6 %** | **−0.10 d** |
| North Kivu safe-burial swab coverage at **100 %, 100 %, 98.4 %** on 15–17 September | **−0.05 d** |
| **Unallocated Ituri treatment-centre deaths unobserved for 11 days** (last 408 on 8 September, then growing at +21/day) | **+0.12 d** |
| Zero identified retrospective death movement for a fifth consecutive week | **+0.05 d** |
| Bodies passing unsampled: 12 of 79 in Ituri on the anchor day; 10 at Fataki/Mandima (15 Sep); Uguro (14 Sep); CM Horizon Makiso (15 Sep); PK10 Isiro forcibly recovered, 0 % of Haut-Uélé interceptions swabbed (17 Sep) | **+0.08 d** |
| Bule health zone unable to secure community deaths (14 Sep) | **+0.05 d** |
| North Kivu bed pressure **150 % → ~96 %**, though still no bed at Butembo or Katwa and the highest zone-level CFRs in the country | **−0.03 d** |
| Damas health zone fully suspended all week; Nizi decontamination teams on strike | **+0.06 d** |
| **Net** | **−0.06 d** |

Deaths CDF (median **≈ 8.44 d**, against last run's 8.50 d): F(0)=0.015, F(1)=0.037, F(2)=0.071, F(3)=0.126, F(4)=0.194, F(5)=0.267, F(6)=0.341, F(7)=0.410, F(8)=0.474, F(9)=0.533, F(10)=0.585, F(11)=0.629, F(12)=0.668, F(13)=0.703, F(14)=0.733, F(21)=0.856, F(28)=0.915, F(35)=0.946. Median: 8 + 0.026/0.059 = **8.44 d**.
* horizon 0 = (1/7)(0.267+0.194+0.126+0.071+0.037+0.015) = 0.710/7 = **0.10143**
* cum +1 = 4.002/7 = **0.57171** → incr **0.47028**; cum +2 = 5.500/7 = **0.78571** → incr **0.21400**; cum +3 = 6.169/7 = **0.88130** → incr **0.09559**; cum +4 = 6.498/7 = **0.92830** → incr **0.04700**; tail **0.07170**
Shifting **0.041** out of +1 into +2 (+0.023), +3 (+0.012), +4 (+0.006) for the lumpiness of retrospective death attribution and the now-unobserved unallocated pool — marginally less than last run's 0.043 because the intra-CTE share, which is attributed same day, rose 8 points:

**Deaths (DRC): w = (0.101, 0.429, 0.237, 0.108, 0.053), beyond +4 = 0.072** (Σ = 1.000 on the unrounded values 0.10143, 0.42928, 0.23700, 0.10759, 0.05300, 0.07170)

7-of-7 geometry for the count exercise (§3.7): deaths horizon 0 would be (1/7)(0.341+0.267+0.194+0.126+0.071+0.037+0.015) = 1.051/7 = **0.15014**, so the missing Sunday costs **−0.0487** of on-time death capture.

### 3.5 The eventually-reported fraction R (the bridge to permanent undercount)

**The binding wire evidence did not move this week, and the repo says so explicitly.** `other_findings_summary.json` **L298** closes with: *"No outlet in this round narrows the estimate further or explains the basis for the multiplier."* The standing figures are therefore unchanged: Africa CDC's **"true number of cases may be three times the recorded figure"** (AP via ABC News, 2 September 2026 → R_cases ≈ 1/3 = **0.333**), Boum's "only **30 to 40 percent** of cases have been detected" (21 August → R ∈ [0.30, 0.40]) and WHO's older "**two to four times**" (R ∈ [0.25, 0.50]).

Week-on-week movement in the *measurable* ascertainment indicators is genuinely two-sided this week, and the two sides act on different stages:
* **The front end widened, materially.** Alert volume **+18.4 %** against a 19.5 % fall in confirmations; contacts-to-follow denominator **+24.4 %**, i.e. **465 contacts listed per daily confirmed case against 301** — the widest in the series; points of entry near-complete (92–96 %) with all strategic points functional and 265 594 travellers screened at 96.6 % on the anchor day; 24-h verification up 1.25 points; Ituri ring opening **33.6 % → 57.0 %**; North Kivu beds down from 150 % to ~96 %; Ituri post-mortem swab coverage up; vaccination reaching Bunia and Mongbwalu on 19 September; Muyembe crediting "earlier case detection".
* **The confirmation stage narrowed, materially.** Laboratory throughput **−22.0 %** (480.3 → 374.5 samples/day) at **positivity +1.25 points** (17.18 % → 18.43 %); specimens per validated suspected case **1.24 → 0.92**; validated share of alerts (ex-dump) **20.2 % → 18.4 %**; transfers of validated suspects **49.9 % → 46.9 %**. National throughput is **≈ 12 % of the 3 000 samples/day** WHO credits to the 19-laboratory network, and no reagent or laboratory failure is recorded, so the binding constraint is specimen collection in the field — which is exactly where the Damas suspension, the Nizi strike and the North Kivu point-of-control threats bite.
* **The frontier widened again:** a 63rd health zone (Dungu) on 18 September, Sud Ubangi still without an alert channel, South Kivu's points of entry frozen at 55.6 % for five days.

These offset. A wider alert and contact net raises the probability that a true case is *noticed*; a contracting specimen pipeline lowers the probability that a noticed case is *confirmed and reported*, and it is confirmation that produces a counted case. Since the offsetting is close and the only quantified external anchor (0.333) has not moved, I **hold R_cases = 0.37**, unchanged for a third run. I do not raise it despite the contact-listing surge, because that surge has not converted into specimens; and I do not cut it to reflect the testing contraction, because the contraction is one week old and coincides with a genuine 25 % fall in Ituri incidence that WHO independently measures. I do, however, **widen the lower half of the R band** (slow-50 0.305, slow 0.23, against 0.31/0.24 last run) to carry the testing-contraction risk.

Deaths are more visible than cases (bodies, death alerts, post-mortem swabbing) but community deaths released unswabbed are permanently lost. I set **R_deaths = 0.37 × 1.471 = 0.5443 ≈ 0.54**, preserving the **1.471** deaths : cases retrospective-backfill ratio measured across weeks 30–38 (§3.2).

**Consistency check via the CFR identity:** reported cumulative CFR = 3 699/7 672 = **48.21 %** (INSP N°128 states 48.2 % ✓); implied true CFR = 48.21 % × R_c/R_d = 48.21 % × 0.37/0.54 = **33.0 %** — inside the BDBV benchmark range recorded in the repo (`flexible_summary.json` L824: a systematic review giving **25 % to 51 %**; 2007 Uganda ≈ 25 %, 2012 DRC ≈ 36 %), whereas the reported 48.2 % is inflated exactly as expected when the missed cases are the mild and surviving ones.

### 3.6 Mapping the PMF to the reported quantities

`unreported_this_week = 1 − R·w0`; `late_report_+k = R·w_k`; `still_unreported_+k = unreported − Σ_{j≤k} late_+j`; and identically `still_+4 = R·tail + (1−R)`.

**DRC cases (R = 0.37):**
on-time = 0.37 × 0.13200 = 0.04884 ⇒ **unreported_this_week = 0.951**
late: +1 = 0.37×0.49657 = **0.184**; +2 = 0.37×0.20757 = **0.077**; +3 = 0.37×0.08357 = **0.031**; +4 = 0.37×0.04172 = **0.015** (Σ = 0.307)
still: +1 **0.767**, +2 **0.690**, +3 **0.659**, +4 **0.644**
cross-checks: R·tail + (1−R) = 0.37×0.03857 + 0.63 = 0.01427 + 0.630 = **0.644** ✓; Σ late + still_+4 = 0.307 + 0.644 = **0.951** ✓

**DRC deaths (R = 0.54):**
on-time = 0.54 × 0.10143 = 0.05477 ⇒ **unreported_this_week = 0.945**
late: +1 = 0.54×0.42928 = **0.232**; +2 = 0.54×0.23700 = **0.128**; +3 = 0.54×0.10759 = **0.058**; +4 = 0.54×0.05300 = **0.029** (Σ = 0.447)
still: +1 **0.713**, +2 **0.585**, +3 **0.527**, +4 **0.498**
cross-checks: 0.54×0.07170 + 0.46 = 0.03872 + 0.460 = **0.499** ≈ 0.498 ✓ (0.001 rounding gap; the subtraction chain value 0.498 is used for exact coherence); Σ late + still_+4 = 0.447 + 0.498 = **0.945** ✓

**Decomposition of the change from the 2026-09-15 run.**
* Cases: last run 0.950, this run **0.951**. The anchor geometry is identical (6/7 both runs) and R is unchanged at 0.37; the only movement is the CDF shape (w0 at 6/7 geometry 0.1341 → 0.1320, a marginally slower pipeline), worth **+0.0008** on `unreported`, which shows at three decimal places as +0.001. **The stability of the headline is real, not an artefact: the same geometry, the same R and an almost unchanged pipeline speed.**
* Deaths: last run 0.947, this run **0.945**. Shape alone (a faster death CDF, w0 0.0989 → 0.1014) is worth −0.0014.
* `still_+4` is the geometry-free, run-comparable quantity: cases 0.645 → **0.644**, deaths 0.498 → **0.498**. Essentially unchanged, as expected when R and the tail are unchanged.

### 3.7 Implied counts (context only, not the deliverable)

Because the horizon-0 window covers only six of seven days, the count exercise uses a separate **full-week** weight set describing what fraction of an occurrence week's eventual reports land inside each *report* week: cases **v = (0.194, 0.435, 0.208, 0.084, 0.042)**, tail 0.039; deaths **v = (0.150, 0.381, 0.237, 0.108, 0.053)**, tail 0.072 (same CDFs, 7-of-7 geometry, same lump shifts). With a geometric cohort E_v = E_38·g^(v−38), the report-date increment in week 38 equals E_38·Σ_k v_k g^(−k). **This week g < 1**, so the observed increment contains a large inflow of late reports from earlier, larger cohorts and Σ v_k g^(−k) exceeds 1.

* **Cases.** Observed report-date growth (Sunday-projected) is 471/572 = **0.823**. Σ v_k g^(−k) = **1.277** at g = 0.82, **1.209** at g = 0.85 and **1.111** at g = 0.90. Against a projected 471, E_38 ≈ 369 (g = 0.82), **390 (g = 0.85)**, 424 (g = 0.90). So the eventually-reported week-38 case cohort **E_38 ≈ 370–425, centre ≈ 395** — against week 37's centre of ~620. Of these, already in hand at the anchor ≈ 0.132 × 395 ≈ **52**; late arrivals ≈ **+1 196, +2 82, +3 33, +4 17** (Σ ≈ 328), with ≈ 15 after +4. Implied true week-38 cases ≈ 395/0.37 ≈ **1 068**, of which ≈ 0.644 × 1 068 ≈ **688** still missing after +4.
* **Deaths.** Observed growth 221/284 = **0.778**. Σ v_k g^(−k) = **1.336** at g = 0.80 and **1.203** at g = 0.85. Against a projected 221, E_38 ≈ 165 (g = 0.80), 184 (g = 0.85). So **E_38 ≈ 165–185, centre ≈ 175**. In hand ≈ 0.101 × 175 ≈ **18**; late ≈ **+1 75, +2 41, +3 19, +4 9** (Σ ≈ 144), with ≈ 13 after +4. Implied true week-38 deaths ≈ 175/0.54 ≈ **324**, residual after +4 ≈ 0.498 × 324 ≈ **161**.
* Sanity: implied true week-38 cohort CFR ≈ 324/1 068 = **30.3 %**, against the **33.0 %** from the cumulative CFR identity in §3.5, and both inside the repo's 25–51 % BDBV range. They differ by ~3 points because the week-38 report-date CFR (221/471 = 46.9 %) is *below* the cumulative 48.2 %. **Treat all counts as order-of-magnitude; the deliverable is the fractions.** The count exercise is also the most fragile part of this file, because Σ v_k g^(−k) is highly sensitive to g when g is well below 1.

### 3.8 Interval construction

Bands are built from five internally coherent "pipeline-speed" scenarios, each a valid (R, w) pair whose weights sum to 1, spanning fast to slow. The R ranges are set by the intersection of the 2 September "three times" (0.333), Boum's 30–40 % and WHO's 2×–4×, widened for the current-week-versus-cumulative difference, for the uncertainty in the estimate itself, and — on the low side this run — for the 22 % testing contraction.

| Scenario | R_cases | w (0,+1,+2,+3,+4) | tail | R_deaths | w (0,+1,+2,+3,+4) | tail |
|---|---|---|---|---|---|---|
| fast (lo90 on `unreported` / lo90 on `still`) | 0.51 | 0.190, 0.586, 0.135, 0.050, 0.021 | 0.018 | 0.75 | 0.148, 0.528, 0.180, 0.071, 0.038 | 0.035 |
| fast-50 | 0.425 | 0.159, 0.543, 0.180, 0.064, 0.028 | 0.026 | 0.625 | 0.122, 0.483, 0.215, 0.089, 0.044 | 0.047 |
| median | 0.37 | 0.132, 0.496, 0.208, 0.084, 0.042 | 0.038 | 0.54 | 0.101, 0.429, 0.237, 0.108, 0.053 | 0.072 |
| slow-50 | 0.305 | 0.110, 0.446, 0.238, 0.103, 0.052 | 0.051 | 0.449 | 0.084, 0.380, 0.258, 0.129, 0.062 | 0.087 |
| slow (hi90 on `unreported` / hi90 on `still`) | 0.23 | 0.085, 0.386, 0.275, 0.132, 0.072 | 0.050 | 0.338 | 0.064, 0.324, 0.285, 0.154, 0.084 | 0.089 |

R_deaths in each scenario is R_cases × **1.471**, the measured weeks 30–38 backfill ratio (0.750 capped at 0.75 in the fast scenario).

`unreported_this_week` and `still_unreported_+k` bands are read straight off these scenarios, which guarantees `still_unreported` is non-increasing in k **at every quantile column**, not just at the median. `late_report_+k` bands are **marginal** products of the quantile ranges for R and for w_k separately (cases w1 90 % [0.386, 0.586], w2 [0.135, 0.275], w3 [0.050, 0.132], w4 [0.021, 0.072]; deaths w1 [0.324, 0.528], w2 [0.180, 0.285], w3 [0.071, 0.154], w4 [0.038, 0.084]), because the +1↔+3/+4 trade-off flips direction with pipeline speed and a scenario reading would collapse the +2/+3/+4 bands artificially. **Each late-report row's band is therefore a marginal, not a joint scenario**, and `late` and `still` bands are anti-correlated by construction. Coherence is enforced exactly on the rounded medians.

---

## 4. Results

**DRC — cases** (fractions of the week-38 true case cohort):
`unreported_this_week` **0.951** (50 % 0.932–0.966; 90 % 0.903–0.980)
late: +1 0.184, +2 0.077, +3 0.031, +4 0.015 · still: +1 0.767, +2 0.690, +3 0.659, **+4 0.644**

**DRC — deaths:**
`unreported_this_week` **0.945** (50 % 0.924–0.962; 90 % 0.889–0.978)
late: +1 0.232, +2 0.128, +3 0.058, +4 0.029 · still: +1 0.713, +2 0.585, +3 0.527, **+4 0.498**

**Uganda — cases (contingency):** `unreported_this_week` **0.907** (90 % 0.840–0.962); late +1 0.339, +2 0.139, +3 0.039, +4 0.015; still +4 **0.375**
**Uganda — deaths (contingency):** `unreported_this_week` **0.919** (90 % 0.856–0.968); late +1 0.316, +2 0.141, +3 0.045, +4 0.017; still +4 **0.400**

---

## 5. Calibration against the 2026-09-15 prior, and what changed

| | prior (week 37, anchor 12 Sep, **6/7 days**) | this run (week 38, anchor 19 Sep, **6/7 days**) |
|---|---|---|
| DRC cases `unreported_this_week` | 0.950 | **0.951** |
| DRC deaths `unreported_this_week` | 0.947 | **0.945** |
| DRC cases in-week share w0 | 0.134 | **0.132** |
| DRC cases `still_+4` | 0.645 | **0.644** |
| DRC deaths `still_+4` | 0.498 | **0.498** |
| DRC cases R | 0.37 | **0.37** |
| DRC deaths R | 0.54 | **0.54** |
| case delay median | 6.84 d | **6.88 d** |
| death delay median | 8.50 d | **8.44 d** |
| deaths : cases backfill ratio | 1.459 | **1.471** |

**What the prior got right, now observable.**
1. **The prior's central claim that the missing Sunday is delay, not loss, is confirmed a fourth time.** Sunday 13 September (+58 cases, +35 deaths) is now in the processed series and in WHO report 18 — recovered inside the +1 window, again through the GitHub/WHO channel rather than an INSP gap-fallback.
2. **The prior's 33-day report-layer backfill claim is now pinned down exactly.** The AfroWHO 2026-08-09 item sits between the 2026-09-06 and 2026-09-13 entries in `report_history`, confirming arrival around 11 September. The prior also warned that the tail beyond +4 must stay non-trivial; the **still-missing 2026-08-30 weekly report** (report 16, whose totals report 17 quotes) is a second instance of the same mechanism.
3. **The harmonisation lump still did not arrive** — a **ninth** consecutive week at an identified batch share of essentially zero (0 of 414 cases, 0 of 189 deaths) — exactly as the prior's central reading allowed.
4. **The prior's death-lane reading was right in direction.** It predicted the community-death share would keep falling and the intra-CTE share keep rising; community deaths fell 68.3 % → 60.3 % and intra-CTE rose 31.7 % → 39.7 %, which is why the death median shortened 8.50 → 8.44 d.

**What the prior got wrong, or over-read, and the correction.**
5. **The prior's Sunday-ratio projection over-shot for the first time.** It projected week 37 at 588/294; realised 572/284 — over-shooting by 2.8 % and 3.5 %. The fourth Sunday (0.677 cases, 0.843 deaths) is the lowest yet and pulls the ratios down to 0.820 and 1.020. The method is now roughly unbiased across four observations (two under-shoots, one over-shoot, one near-exact) with a ±3–6 % spread.
6. **The prior said "flat testing at flat positivity is a *stable* net, neither widening nor narrowing … the main reason R is held rather than cut further". That stability broke this week, sharply.** Throughput fell 22.0 % and positivity rose 1.25 points. R is nonetheless still held at 0.37, because the front end moved the other way just as hard (alerts +18.4 %, contacts +24.4 %, 465 contacts per case against 301) and because WHO independently measures a genuine 25 % fall in Ituri incidence. The disagreement is carried in a widened lower R band (slow-50 0.31 → 0.305, slow 0.24 → 0.23) rather than in the median.
7. **The prior expected the case flow to stay flat.** It did not: report-date cases/day went 83.7 (wk 36) → 81.7 (wk 37) → **69.0 (6-day, wk 38)**, a projected full week of 471 against 572. Deaths fell harder still (−22.2 %). But the fall is geographically lopsided — Ituri −25.0 % against Nord-Kivu **+76.1 %** over WHO's 21-day windows — and coincides with a 22 % testing contraction, so it cannot yet be read as a clean epidemiological decline.
8. **The prior treated the alert-dump risk as retired after one quiet week.** A different kind of dump recurred: **1 329 validations on 17 September against a 408/day mean**. It is recorded here as an accelerant (it clears queue) rather than a risk, but it also means part of what surfaces at +1/+2 will belong to earlier occurrence weeks.

**Traceable reasons the case pipeline is marginally slower this week.**
* **Laboratory throughput −22.0 % at positivity +1.25 points**; specimens per validated suspect **1.24 → 0.92**.
* **The anchor day is flagged by INSP itself** as suffering "a fall in reporting completeness in several health zones" (contact follow-up 87.8 % → 79.9 %).
* **Damas health zone's response suspended for the whole cohort week**, plus the Nizi decontamination strike and threats against North Kivu point-of-control providers.
* **A 63rd health zone added two days before the week end**; Sud Ubangi still without an alert channel; South Kivu's points of entry frozen at 55.6 %.

**Traceable reasons it is not slower still, and why the death lane improved.**
* **Alert volume +18.4 %** and **contacts-to-follow +24.4 %** against a 19.5 % fall in cases.
* **The 17 September validation dump** cleared ≈ 2.3 weeks of queue in a day, all 1 329 investigated.
* **Points of entry near-complete (92–96 %)** with all strategic points functional; **24-h verification up to 83.0 %**.
* **North Kivu beds from 150 % to ~96 %**; **Ituri ring opening 33.6 % → 57.0 %**; vaccination reached Bunia and Mongbwalu on 19 September.
* **Provincial laboratory positives reconcile exactly with national confirmations on all six days**, and all six days have laboratory lines (week 37 had four).
* **Community-death share 68.3 % → 60.3 %**, intra-CTE **31.7 % → 39.7 %**; Ituri swab coverage up; North Kivu swabbing at ~100 %.

---

## 6. Uganda — a contingency profile, not a measurement

**Status.** Uganda's `spread_summary.json` country record carries `"status": "ended"` with `"last_confirmed_case_date": "2026-06-21"`; the most recent WHO statement in the repo (external situation report 17, data as of 6 September) lists Uganda's outbreak status as ended, with no new confirmed case and no new confirmed death in the last seven days and cumulative totals unchanged at **20 confirmed cases and 2 confirmed deaths plus 1 probable case and 1 probable death** (21 cases, 3 deaths, CFR 14.3 %), while continuing to assess the risk of spread to countries sharing land borders with DRC. Uganda's MoH declared the outbreak over on 28 July and WHO on 25–26 August.

**Week-38 data: there is none, and the archive did not move for a fourth consecutive week.** `numerical_data_uganda_metadata.json` gives `dashboard_as_of_date: 2026-07-28` and `dashboard_updated_relative: "Updated 56 days ago"` (49 last run — consistent, +7); `numerical_data_uganda_cases.csv` ends 2026-07-28 at 0 new / 20 cumulative; `latest_total_persons_tested` remains **3 525**, i.e. **the +1 043 (+42.0 %) upward revision to a fixed as-of date seen between the 2026-08-18 and 2026-08-25 scrapes has not repeated for a fourth week**. That single event remains the only directly measured backfill in Uganda's channel: (i) the channel does backfill, on roughly a four-week lag; (ii) what backfills is the *testing denominator*, not the case count — 1 043 additional tests returned zero positives, cutting cumulative positivity from 20/2 482 = 0.81 % to 20/3 525 = **0.57 %**. Uganda's expected TRUE week-38 cohort remains **<1 case**, and a ratio to a zero denominator is undefined.

**Accordingly the Uganda rows are a conditional profile:** the completeness that would apply *if* an undetected importation had occurred in Uganda during 14–20 September. They are **not** a claim that Uganda has current transmission.

**Delay PMF.** Built from Uganda's single measured interval (**symptoms 15 June → reported 21 June = 6 days**), four operational laboratories with mobile units at **Bwera (Kasese) and Arua City**, backed by **CERSL Wandegeya and UVRI Entebbe** and served by an integrated national sample-transport network with a **turnaround time of under 24 hours** (`context_summary.json` L6201), and with the **same 6-of-7-day anchor geometry as DRC**: cases CDF F(0)=0.019, F(1)=0.052, F(2)=0.110, F(3)=0.188, F(4)=0.278, F(5)=0.367, F(6)=0.445, F(7)=0.520, F(8)=0.590, F(9)=0.653, F(10)=0.708, F(11)=0.755, F(12)=0.794, F(13)=0.827, F(14)=0.855, F(21)=0.940, F(28)=0.970, F(35)=0.983 (median 6 + 0.055/0.075 = **6.73 d**). Raw weights (0.145, 0.548, 0.199, 0.061, 0.023), tail 0.024; **0.018 shifted from +1 to +2** (0.015 last run, raised by 0.003 for a further week of dormancy) because a re-introduction would surface first through the Africa CDC/WHO weekly channel, not the frozen dashboard ⇒ **cases w = (0.145, 0.530, 0.217, 0.061, 0.023), tail 0.024** — fast, front-loaded 1–2-week catch-up, the opposite shape from DRC's harmonisation drag.
**Deaths** use a longer median (**7.29 d**) because 1 of Uganda's WHO-counted deaths is a *probable* death, so classification adds lag: raw (0.131, 0.524, 0.214, 0.072, 0.027), tail 0.033, with **0.015 shifted from +1 to +2** ⇒ **deaths w = (0.131, 0.509, 0.228, 0.072, 0.027), tail 0.033**.

**R.** An importation would be highly visible (all suspected cases reclassified so only confirmed are reported; **3 525 tests for 20 cases = 176 tests per case**), and the border-facing posture remains tight (Uganda's 21-day supervised quarantine for pupils arriving from DRC, 13 September; more than 30 countries with measures; arrivals into the United States funnelled through Dulles, Atlanta and JFK for 21 days' monitoring). Against that, the dashboard is now **56 days** stale, the testing denominator has been frozen for four weeks, and the contact cohort has been fully discharged for ten weeks. Net: staleness −0.01, posture unchanged ⇒ **R_cases = 0.64** and **R_deaths = 0.62**, each **0.01 below** last run. The residual risk group remains cross-border truckers and informal crossers who may return to DRC before detection (and would then be counted as DRC, never Uganda), against weekly PoE volumes into Uganda of ≈ **30 500 passengers** (Kamango/Busunga 9 158, Mutwanga/Mpondwe 7 326, Mahagi/Goli 4 150, Aru/Vurra 3 964, Ariwara/Odramacaku 3 137, Boga/Ntoroko 1 846, Binza/Busanza 919, `cross_border__poe_passengers__static.csv`), and the DRC-side border health zones Mahagi, Aru and Ariwara remain active.

**Resulting values:** cases `unreported_this_week` = 1 − 0.64×0.145 = **0.907**; late +1 0.339, +2 0.139, +3 0.039, +4 0.015 (Σ 0.532); still +1 0.568, +2 0.429, +3 0.390, **+4 0.375** (check 0.64×0.024 + 0.36 = 0.375 ✓). Deaths `unreported_this_week` = 1 − 0.62×0.131 = **0.919**; late +1 0.316, +2 0.141, +3 0.045, +4 0.017 (Σ 0.519); still +1 0.603, +2 0.462, +3 0.417, **+4 0.400** (check 0.62×0.033 + 0.38 = 0.400 ✓). Intervals are much wider than DRC's because the denominator is hypothetical and the post-declaration surveillance posture is untested. **Implied late counts ≈ 0 cases and 0 deaths.**

---

## 7. Uncertainties

* **The headline level remains an artefact of a 6-of-7-day anchor, and that is the single most important caveat — but for a third run it is a *stable* artefact.** All three of the last runs have a 6/7 anchor, so the headlines (0.951 cases, 0.945 deaths) are directly comparable and are essentially unchanged. The isolated calendar term is **−0.0617 of w0 for cases and −0.0487 for deaths**; at a 7/7 anchor the case figure would read **0.928** and the death figure **0.919**, with no change whatever in surveillance quality. Four consecutive Sundays (23 August, 30 August, 6 September, 13 September) have now been shown to be **delay, not loss**. **Consumers should read the level as "on-time completeness of a 6-of-7-day anchor" and compare across runs only after adjusting for anchor geometry. `still_unreported_+4` is the geometry-free quantity.**
* **The anchor day this week is itself flagged incomplete by the reporting agency.** INSP attributes the 19 September collapse in contact follow-up (87.8 % → 79.9 %) to "a fall in reporting completeness in several health zones", and the contacts denominator moved ~8 % the same day for reasons the repo says reflect "changes in the base as well as in field performance". The horizon-0 figure is therefore drawn from a day that INSP itself treats as under-reported — which pushes `unreported_this_week` up rather than down.
* **R still dominates the product, and it rests on wire quotes that did not move.** `other_findings_summary.json` L298 states outright that no outlet in this round narrowed the estimate. The 0.37 rests on Africa CDC's "three times" (R ≈ 0.333, 2 September), Boum's 30–40 % and WHO's 2×–4×. All are second-hand, method-free and *cumulative-to-date*, so they include the essentially undetected February–May period. If current-week ascertainment is genuinely better than the cumulative average, R could be nearer 0.51 and `unreported_this_week` nearer 0.90; if the testing contraction signals a real detection ceiling, R could be nearer 0.23 and `still_+4` nearer 0.78. The 90 % band (0.903–0.980 on `unreported`, 0.499–0.782 on the +4 residual) spans both.
* **The 22 % testing contraction is the largest new uncertainty, and it is two-sided.** 374.5 samples/day at 18.43 % positivity against 480.3/day at 17.18 % is either (i) fewer specimens because there are genuinely fewer suspects (Ituri −25.0 % on WHO's 21-day windows, ring-opening and bed indicators all improving), or (ii) fewer specimens because field collection is failing (Damas suspended, Nizi decontamination on strike, North Kivu point-of-control providers threatened, specimens per validated suspect down 1.24 → 0.92). Reading (ii) would justify cutting R toward 0.30 and raising `unreported_this_week` toward 0.96. One week of data cannot discriminate; the band carries it.
* **The harmonisation lump is nine weeks overdue and the visible pool has gone dark.** The last large dump was 22 July (+272 cases / +174 deaths); weeks 31–38 each show an identified batch share of essentially zero, and Ituri's unallocated treatment-centre deaths were last published at **408 on 8 September** while growing at +21/day. **No value exists for 9–19 September anywhere in the repo**, so the pool's current size is unknown. If a lump lands in the +1 window, `late_+1` could be 0.05–0.10 larger and `late_+3/+4` correspondingly smaller, **without changing `unreported_this_week`**.
* **The 17 September validation dump is a two-sided signal.** 1 329 validations against a 408/day baseline, all investigated, is unambiguous backlog clearance and shows the pipeline can absorb ~2.3 weeks of queue in a day (supporting a fast +1). But part of what those validations confirm will belong to *earlier* occurrence weeks, inflating measured week-38 backfill at +1/+2.
* **A 33-day report-layer backfill and a still-missing weekly report set a floor on the beyond-+4 tail.** A WHO weekly report with data as of **9 August** entered the repository around **11 September** (4.7 weeks, longer than the whole forecast horizon), and **no AfroWHO item dated 2026-08-30 exists at all** 23 days after its data date. That is why the case tail beyond +4 is held at 0.039 and the death tail at 0.072 rather than being squeezed toward zero.
* **The geographic frontier is still widening, and one province has no channel.** A 63rd health zone (Dungu, Haut-Uélé) was added on 18 September; Sud Ubangi transmitted no alert data on 14 or 16 September and its two community deaths of 18 September had samples in transit at the anchor; South Kivu's points of entry have been frozen at 55.6 % for five days and it appears in no case table; Haut-Uélé and Tshopo remain the persistent contact-follow-up laggards. Their week-38 occurrences enter the national count only as reporting matures, possibly after +4.
* **Is the fall really a decline?** Report-date cases/day went 83.7 → 81.7 → **69.0 (6-day)**. Three readings compete: a genuine decline (WHO measures Ituri −25.0 % and 13 of 62 affected zones with no case in 21 days; the Health Minister claims R = 0.9 and a passed peak, 15 September); a redistribution rather than a decline (**Nord-Kivu +76.1 %**, now 33 % of newly reported cases per WHO and "close to half" per MSF on 20 September, with MSF reporting positivity there "risen sharply"); or an ascertainment artefact of the 22 % testing contraction. WHO's Director-General on 16 September simultaneously described "encouraging signs" in Ituri and an epidemic that "continues to grow and to kill". The fractions in this file do not depend on which reading is right; the implied counts in §3.7 do, strongly.
* **The death lane improved on ascertainment and routing but not on attribution.** Community-death share 68.3 % → **60.3 %**, intra-CTE **39.7 %**, Ituri swab coverage 66.9 % → 68.8 %, North Kivu swabbing ~100 % — all shorten the lane. But the unobserved unallocated pool, 12 of 79 Ituri bodies unswabbed on the anchor day, the Fataki/Mandima, Uguro, Makiso and PK10 failures, the Bule health-zone report, and a fifth week with zero retrospective death movement all lengthen it. Net the death median moved only −0.06 d. This is why the deaths PMF still keeps more mass at +2/+3/+4 than the cases PMF despite the deaths' higher R.
* **No line-level onset data, and the last completeness figure is seven weeks old.** Onset dates were missing for **20.9 %** of DRC confirmed cases at the last published count (3 066 of 3 874 on the curve on 3 August); no later update exists in the repo. The 6.88-day case median and 8.44-day death median are inferred from pipeline stages plus Uganda's single measured 6-day interval, not from an empirical delay distribution.
* **Confounders in both directions.** Vaccination reaching Bunia and Mongbwalu on 19 September, points of entry near-complete, ring opening at 57 %, beds freed in North Kivu and a 24 % wider contact denominator will simultaneously accelerate catch-up *and* surface older backlog at +1..+3, so late reports will mix true week-38 cases with pre-week-38 cases. Re-samplings inflate positives without adding cases. Pulling the other way: Damas suspended for the whole week with no recorded resumption, Ituri community-incident reporting covering 29–39 % of health zones, Bas-Uélé still searching for contacts unseen at the 35th day, and Africa CDC's own read of national follow-up at "about 80 percent" against INSP's mid-80s.
* **Scraper integrity is good this run, with one structural lag.** Every value 14–18 September matches the INSP sitrep narratives, all six days' provincial confirmations sum exactly to the national figure, all six days' community+CTE deaths reconcile exactly, and WHO report 18 matches the daily series to the unit on 13 September. The residual issues are the blank `recovered` / `in isolation` cells on 17–18 September and the fact that **19 September exists only in the narrative layer** — the numerical scraper is one publication cycle behind, which is itself a small instance of the delay being measured.
* **Uganda's denominator.** With the outbreak recorded as **ended**, the dashboard 56 days stale and an expected true cohort of ~0, the Uganda fractions are a contingency profile for a fresh importation, not a measurement. The only measured movement remains the +1 043 retrospective revision of the testing denominator, which has now not repeated for four weeks.
* **Distinct from permanent undercount.** `still_unreported_+4` (DRC **0.644** cases / **0.498** deaths; Uganda 0.375 / 0.400) is the **handover point** to the separately-estimated permanent undercount, not itself that estimate. A thin tail (0.039 of eventually-reported cases, 0.072 of deaths) is expected to arrive *after* +4 in later harmonisations — the 33-day WHO-report backfill and the missing 30 August weekly are exactly that mechanism — and is included inside the +4 residual. The medRxiv back-calculation of 12 August and WHO's restatement that the outbreak began in February 2026 with cases misattributed to malaria and typhoid belong to that permanent-undercount question and are used here only as evidence about the surveillance system's misclassification propensity — **not** to set any fraction in this file.

---

## 8. Self-check

* Every fraction in `forecasts/future_underreporting/2026-09-22.csv` lies in (0, 1); no 0.000 or 1.000 appears.
* **36 rows + header**; 18 rows per country (1 + 4 + 4 per metric × 2 metrics); header matches the specification exactly.
* Coherence, DRC cases: 0.184 + 0.077 + 0.031 + 0.015 + 0.644 = **0.951** = `unreported_this_week` ✓; still chain 0.951 − 0.184 = 0.767, −0.077 = 0.690, −0.031 = 0.659, −0.015 = 0.644 ✓; non-increasing ✓.
* Coherence, DRC deaths: 0.232 + 0.128 + 0.058 + 0.029 + 0.498 = **0.945** ✓; still chain 0.945 → 0.713 → 0.585 → 0.527 → 0.498 ✓ (analytic `R·tail + (1−R)` = 0.499, a 0.001 rounding gap).
* Coherence, Uganda cases: 0.339 + 0.139 + 0.039 + 0.015 + 0.375 = **0.907** ✓; still chain 0.907 → 0.568 → 0.429 → 0.390 → 0.375 ✓.
* Coherence, Uganda deaths: 0.316 + 0.141 + 0.045 + 0.017 + 0.400 = **0.919** ✓; still chain 0.919 → 0.603 → 0.462 → 0.417 → 0.400 ✓.
* Ordering `lo90 ≤ lo50 ≤ median ≤ hi50 ≤ hi90` holds on all 36 rows.
* `still_unreported` is non-increasing in k at **every** quantile column for all four (country, metric) pairs, because those bands are read off internally coherent scenarios rather than assembled marginally.
* `horizon` is `0` on every `unreported_this_week` row and `+1`..`+4` on every other row; `horizon_week_ending` is 2026-09-20 at horizon 0 and 2026-09-27 / 2026-10-04 / 2026-10-11 / 2026-10-18 at +1..+4.
* Every figure above traces to a file read in this run and listed in §1.
