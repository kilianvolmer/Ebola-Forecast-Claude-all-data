# Reporting-delay / backfill nowcast — 2026 Bundibugyo (BDBV) outbreak, DR Congo (+ Uganda contingency)

**forecast_date:** 2026-09-15 (from run context; no clock available)
**current reporting week (cohort assessed):** ISO/epi **week 37 = Mon 2026-09-07 → Sun 2026-09-13**, `current_week_ending = 2026-09-13`
**anchor_date:** **2026-09-12** — INSP SitRep **N°121**, data for the reporting day of 12 September 2026 (`DRC_numerical_data_daily_metadata.json` `insp_fallback`: `date "2026-09-12"`, `post_url .../sitrep-n121-mvebdb-12-09-2026/`, `pdf_url .../SitRep_MVEBDB_121_12_09_2026.pdf`, `report_number "121"`, values 7 200 cases / 3 475 deaths). `spread_summary.json` `report_history` ends at `date_report 2026-09-13 → 2026-09-12_INSP_report.pdf`, confirming the D+1 publication rhythm. **There is no sitrep for Sunday 13 September anywhere in the repo**, so the anchor covers **6 of the cohort week's 7 days**. Uganda shares the anchor date only nominally; its own dashboard is frozen at **2026-07-28** (§6).
**Horizons:** +1 = 2026-09-20, +2 = 2026-09-27, +3 = 2026-10-04, +4 = 2026-10-11

**Week arithmetic (re-derived).** 2026-01-01 is a Thursday (2025-01-01 was a Wednesday; 2025 has 365 days), so ISO week 1 of 2026 = Mon 2025-12-29 → Sun 2026-01-04 and week *n* opens on 2025-12-29 + 7(*n*−1). 2026-09-07 is day 250 of 2026 (31+28+31+30+31+30+31+31 = 243, +7), i.e. 249 days after 2026-01-01 and 252 days after 2025-12-29; 252/7 = 36, so **2026-09-07 opens week 37**. Week 38 opens 14 September and has at most one elapsed day at the forecast date, so **week 37 is the most recent completed occurrence week**.

**What this is.** A nowcast of *recoverable* reporting delay for the most recent completed occurrence week (cases by symptom-onset week, deaths by week of death). `unreported_this_week` = the fraction of that week's TRUE cases/deaths absent from the week-37 report **as it stands at the anchor**; `late_report_fraction` = the incremental fraction arriving as late reports in each of the next four weeks; `still_unreported_fraction_+4` = the residual, which is **the bridge to the separately-estimated permanent undercount**, not that estimate itself. This is **not** a four-week count forecast.

**Countries.** **DRC** is the only country with active/ongoing transmission. `spread_summary.json` L843 (SitRep N°119, reporting day 10 September) records **the arrival of the outbreak in a seventh province, Sud Ubangi, through Bulu health zone**, inside the cohort week; by N°120/N°121 the country stands at **62 of 167 affected health zones (37.1%)** and 246 of 3 104 health areas (7.9%) across seven provinces (Haut-Uélé, Ituri, North Kivu, South Kivu, Tshopo, Bas-Uélé, Sud Ubangi), with the most recent confirmed case date advancing daily to 12 September.
**Uganda is included as an explicitly conditional contingency, not as an affected country.** WHO's **weekly external situation report 17, data as of 6 September 2026** (`spread_summary.json` L3817) lists **Uganda's outbreak status as ended**, with no new confirmed case and no new confirmed death in the last seven days and cumulative totals unchanged at **20 confirmed cases and 2 confirmed deaths plus 1 probable case and 1 probable death** (21 cases, 3 deaths, CFR 14.3%). Uganda's MoH declared the outbreak over on 28 July and WHO on 25–26 August. Uganda's expected TRUE week-37 cohort is ~0 and its rows are the completeness profile that **would** apply to a fresh undetected importation in that week (§6).
**Excluded as single imported / medevac-only cases with no local transmission:** **France** (WHO records the imported case discharged 4 July and the outbreak over under the 42-day norm) and the unnamed European destination of the aid worker medevaced 12 July. Pathoplexus holdings this run include 2 Germany and 1 France sequences (`flexible_summary.json` L153) — importation artefacts, not transmission.

---

## 1. Sources actually read for this run

| File | What was used |
|---|---|
| `data/processed/DRC_numerical_data_daily.csv` | Daily national cumulative series **through 2026-09-12** (rows 109–115 = 6 Sep → 12 Sep). The 6 September row (6 686 / 3 226 / 1 563) is now present, closing week 36 |
| `data/processed/DRC_numerical_data_daily_metadata.json` | GitHub series `latest_date 2026-09-10` = 7 022 / 3 398 / 1 671 / 837 in isolation; `insp_fallback` for **2026-09-12** (SitRep N°121) = 7 200 / 3 475; `insp_gap_fallbacks` for **2026-09-11** (N°120) = 7 113 / 3 437; `insp_parser_preferred_overrides` unchanged |
| `data/spread-summaries/spread_summary.json` | L770–834 `report_history` (INSP files through `2026-09-12_INSP_report.pdf`, each dated **D+1**; an `AfroWHO` item dated 2026-09-06; **an `AfroWHO` item dated 2026-08-09 inserted between the 11 and 12 September INSP entries**); **L843 DRC country record** — daily SitRep **N°116–N°121** narratives for reporting days 7 → 12 September with cumulative, 24-hour and community-vs-CTE death figures and provincial breakdowns, plus **WHO weekly external situation report 17, data as of 6 September 2026** (6 686 cases / 3 226 deaths; "586 confirmed cases and 276 confirmed deaths more than in report 16"); L3817 Uganda |
| `data/context-summaries/context_summary.json` | **L4337** harmonisation / revision / internal-inconsistency history **through 8 September** (Ituri treatment-centre deaths "to be allocated": 354 → 361 → 366 → **387 → 408**; **WHO's 6 September caution** that the 21-day declines "should be interpreted cautiously given reporting delays and retrospective data reconciliation"); **L5181** contact follow-up day by day through 12 September incl. the 12 September internal inconsistency; **L5840** point-of-entry functionality and completeness through 12 September; **L7780** laboratory capacity and the WHO 19-laboratory statement; L1107/L2139 Ituri ring opening; L8129 decontamination/burial team and mobility shortages; L11106 patient transfers; L12338 bed occupancy; L14050 Ituri safe burial and post-mortem swabbing; L14659 point-of-control strikes; L16824 validation-among-deaths; L17601 community resistance; L18028 North Kivu community-alert notification; L19943 South Kivu / Sud Ubangi silence; L20457/L25162 escapes; L6041 Uganda laboratory network; L9996/L13652 epidemic-curve documentation |
| `data/npi-summaries/npi_summary.json` | **L713** alert volumes, 24-h verification, validation, investigation and transfers for reporting days **7 → 12 September**; **L2368** Ituri safe-burial pillar day by day; **L3066** provincial laboratory throughput and positivity **7 → 10 September** (no laboratory lines for 11–12 September anywhere in the repo); L1610 contact follow-up; L4117/L5130 bed occupancy and isolation; L6586 points of entry |
| `data/web_research/other_findings_summary.json` | **L298 the detection estimate, explicitly unchanged this round** — Africa CDC "true number of cases may be **three times** the recorded figure" (AP via ABC News, 2 September), Boum's "only 30 to 40 percent of cases have been detected" (21 August), WHO's "two to four times", and the statement that **"No outlet in this round narrows the estimate further or explains the basis for the multiplier"**; L2740 the WHO "out of control" vs government "under control" contradiction of 10–13 September; L2899 US/Canada border measures; L2870 the 13 September cabinet council |
| `data/web_research/effectiveness_summary.json` | L3538 the 10 September technical evaluation and the official "peak passed / under control" claim with its countervailing indicators (NK at 141.4%, seventh province); **L3439 the Damas health-zone strike from Monday 13 September over three months of unpaid risk bonuses**; L3468 the Iga-Barrière–Nizi control-point work stoppage (11 September) |
| `data/web_research/acceptance_summary.json` | **L3182 Bule health zone (Djugu, Ituri), 14 September — several community deaths per day, teams struggling to secure bodies and obtain post-mortem samples**; L3274 four confirmed cases in two Bunia schools (11 September); L3300 the Tshopo escapee still at home; L3227 Uganda's 21-day school quarantine for pupils arriving from DRC (13 September); L3337 Plaine de Savo displacement site |
| `data/web_research/flexible_summary.json` | **L153 the Pathoplexus/LAPIS query of 15 September 2026** — 905 entries against 821 on 8 September (+84 in one week), DRC 847; the 18 August query's **latest sample collection date of 9 August (a 9-day specimen→public-deposition lag)**; L824 the systematic review giving a historical BDBV case-fatality range of **25% to 51%** |
| `data/processed/uganda/numerical_data_uganda_metadata.json` | `dashboard_as_of_date: 2026-07-28`, `dashboard_updated_relative: "Updated 49 days ago"` (42 last run, +7 — consistent), 20 cases, `latest_total_persons_tested: "3525"` — **unchanged for a third consecutive week** |
| `data/processed/uganda/numerical_data_uganda_cases.csv` | Case series ends 2026-07-28 at 0 new / 20 cumulative |
| `data/raw/bdbv2026_mobility_data/README_bdbv2026_mobility_data.md` | Manifest `checked_at 2026-07-27T00:18:32Z`, **unchanged for an eighth run**, carrying no reporting-timeliness signal. Used only for *why* delay is long in border zones (weekly PoE passenger volumes into Uganda = 3 137 + 3 964 + 919 + 1 846 + 9 158 + 4 150 + 7 326 = **30 500**). **Never used to quantify delay.** |
| `reasoning/2026-09-08_future-underreporting.md`, `forecasts/future_underreporting/2026-09-08.csv` | Prior companion, read as a prior, calibrated against (§5) and revised |

**Two data-integrity notes that matter for the arithmetic.**
1. **The processed daily CSV is clean and complete for the cohort week.** Rows 2026-09-07 → 2026-09-12 carry `national_cumulative_confirmed_cases` and `..._deaths` in their proper columns and every value matches the corresponding INSP sitrep narrative in `spread_summary.json` L843 (6 757/3 267, 6 843/3 310, 6 942/3 349, 7 022/3 398, 7 113/3 437, 7 200/3 475). The 11 and 12 September rows carry blanks for `recovered`/`in isolation`, matching the `missing_columns` lists in the metadata — a minor, non-binding gap.
2. **WHO and INSP reconcile exactly on the matching date.** WHO weekly external situation report **17** (data as of **6 September**) gives cumulative **6 686 confirmed cases and 3 226 confirmed deaths**; the INSP daily series gives 6 686 / 3 226 for 6 September. WHO's stated "586 confirmed cases and 276 confirmed deaths more than in report 16" equals 6 686 − 6 100 = 586 ✓ and 3 226 − 2 950 = 276 ✓. **On the one date where the authoritative weekly layer and the national daily layer both exist, they agree to the unit** — so no source-precedence adjustment is needed this run. (Where the two ever disagree I take WHO/INSP over the GitHub scraper; here they do not.)

---

## 2. Choice of current week, and the truncation evidence

**The anchor is one day short of the week end for a second consecutive run.** The repo's newest INSP artefact is N°121 for **Saturday 12 September**; no report for Sunday 13 September exists (on the observed D+1 rhythm it would be posted on 14 September). **The horizon-0 window therefore covers 6 of the cohort week's 7 days**, and the seventh day contributes exactly zero to horizon 0. The level of `unreported_this_week` is therefore directly comparable with the 2026-09-08 run (also 6/7) but **not** with the 2026-09-01 run (7/7).

**How big is that calendar effect, measured?** Three Sundays have now been observed with a complete anchor:

| Sunday | Δ cases | Δ deaths | 6-day mean cases | 6-day mean deaths | Sunday ratio (cases) | Sunday ratio (deaths) | Sunday share of week (cases) | (deaths) |
|---|---|---|---|---|---|---|---|---|
| 23 Aug (N°101) | +70 | +38 | (563−70)/6 = 82.17 | (302−38)/6 = 44.00 | 0.852 | 0.864 | 70/563 = 12.43 % | 38/302 = 12.58 % |
| 30 Aug (N°108) | +59 | +39 | (516−59)/6 = 76.17 | (270−39)/6 = 38.50 | 0.775 | 1.013 | 59/516 = 11.43 % | 39/270 = 14.44 % |
| **6 Sep** | **+82** | **+51** | (586−82)/6 = 84.00 | (276−51)/6 = 37.50 | **0.976** | **1.360** | 82/586 = 13.99 % | 51/276 = 18.48 % |

Means: **0.868 for cases, 1.079 for deaths**; Sunday share **12.62 % of cases, 15.17 % of deaths**. **The anchor therefore holds ≈ 87.4 % of the cohort week's own report-date case flow and ≈ 84.8 % of its death flow before any onset-lag consideration.** This is a directly measured, in-repo right-truncation of the reported layer.

**The missing Sunday is again proven to be delay, not loss — through a *different* channel.** INSP N°115 (data for Sunday 6 September) **never appears in `report_history`** (the sequence runs `date_report 2026-09-06 → 2026-09-05_INSP_report.pdf`, then `2026-09-08 → 2026-09-07_INSP_report.pdf`). Yet the 6 September value 6 686 / 3 226 is present in the processed daily CSV **and** in WHO external situation report 17. So the previous cohort week's missing Sunday was recovered **inside the +1 window**, via the GitHub series and the WHO weekly layer rather than via a daily sitrep. That is the third consecutive Sunday confirmed as recoverable.

**A directly observed 33-day report-layer backfill.** `spread_summary.json` `report_history` gained, between the 2026-09-11 and 2026-09-12 INSP entries, an **AfroWHO item dated 2026-08-09** (`2026-08-09_afro_who_reports.pdf`), which the country records describe as **"a backfilled report that predates the updates above"** (WHO external situation report 13, data as of 9 August 2026). A WHO weekly report with data as of 9 August therefore entered the repository around 11–12 September: **9 August → 11 September = 33 days ≈ 4.7 weeks**. This is the strongest in-repo evidence that a non-trivial share of a cohort week's information arrives *beyond* the four-week horizon, and it is why the tail beyond +4 is kept non-trivial.

**WHO again names reporting delay as an active confounder at the recent end of the curve** (`context_summary.json` L4337, data as of 6 September): the modest 21-day national declines (**cases −5.3 %, deaths −9.9 %**, 17 August – 6 September vs the preceding 21 days) "masks divergent provincial trajectories and should be interpreted cautiously given **reporting delays and retrospective data reconciliation**".

**Named week-37 items still missing or unreconciled:**
* **A seventh province with no surveillance channel of its own.** Sud Ubangi (Bulu health zone) reported its first confirmed case on **10 September**; its alert indicators are **'not available'** on 10, 11 and 12 September (`context_summary.json` L19943, `npi_summary.json` L713) and it analysed exactly **one sample** (10 September, positive). A province that has just reported its index case and transmits nothing is, by construction, close to 100 % unreported for the current week.
* **South Kivu transmitted no alert data at all on 10 September** ("transmitted nothing at all again … all of its alert indicators being marked 'not available'") and its point-of-entry reporting completeness stayed at **55.5 % (5 of 9)** on 11 and 12 September.
* **North Kivu community-alert notification collapsed at the end of the week**: 210 of 450 expected (46.6 %) on 9 September, 394/450 (87.5 %) on 10 September, **241/450 (53.5 %) on 11 September and 174/450 (38.6 %) on 12 September** — the anchor day, in the province now supplying **50.6–54.9 %** of the day's confirmations.
* **Ituri treatment-centre deaths awaiting allocation by health zone rose 366 (5 Sep) → 387 (7 Sep) → 408 (8 Sep)** — **+21/day**, against +6.2/day in week 36 and +11.4/day the week before. No values for 9–12 September exist in the repo. A pool counted in the national death total but attributable to no health zone.
* **Affected health areas frozen at 246 of 3 104** across 10, 11 and 12 September despite 258 new confirmations in those three days — the health-area documentation layer is not keeping up with the case layer.
* **Payment strikes inside and immediately after the cohort week.** Ituri points of control Nzebi, Galay, Pluto and Bey on strike **7 September**; five points (Nzebi, Galay, DGRPI Nizi, Base Yedi, Mabakese) on **10 September**, narrowing to Nzebi alone by 12 September; the Avakubi crossing non-functional for insecurity throughout. Actualite.cd (11 September): agents at the Iga-Barrière–Nizi control points stopped work at the start of the week. **Radio Okapi (14 September): doctors, nurses, hygienists and community health workers in the Damas health zone (Djugu, Ituri) suspended response activities from Monday 13 September over three months of unpaid risk bonuses** — a stoppage beginning the day after the cohort week that will slow that zone's +1 backfill.
* **North Kivu bed saturation worsened every single day**: 115.5 % (7 Sep, 254/220) → 130.5 % (8 Sep, 287) → 132.2 % (9 Sep, 291) → 141.4 % (10 Sep, 311) → 139.0 % (11 Sep, 317) → **150.0 % (12 Sep, 342)**, with **no bed available at Butembo or Katwa** on 12 September, three ambulance calls unhonoured for want of beds, and **49 % of NK patients cared for outside Ebola treatment centres** on both 11 and 12 September.
* **Under half of organised patient transfers completed in Ituri**: 16/32 (50 %) on 7 September, 14/33 (42 %) on 8 September, 14/33 (42.4 %) on 11 September, 17/33 (51.5 %) on 12 September.
* **Ring opening in the epicentre remains failing**: Ituri opened 25/70, 15/59, 24/77, 25/83, 26/71 and 28/66 expected rings across 7–12 September = **143 of 426 (33.6 %)**. North Kivu's own ring opening fell from 87–93 % earlier in the week to **63.3 % and 64.6 %** on 11–12 September.
* **Ituri bodies left unswabbed**: of 429 safe and dignified burials conducted across the six days, **356 were swabbed and 73 were not** — attributed by INSP to **absence of teams and lack of inputs at Fataki and Mandima** (14 bodies on 10 September, nine failed swabs on 12 September), plus repeated resistance at Nizi, Bambu, Komanda, Mambasa and Rwampara.
* **Bodies passing the front door unsampled**: on **12 September**, of five bodies intercepted at Ituri points of control (three at Kasenyi/Tchomia, two in Mahagi), **three passed without any swab document** — 2 of 5 (40 %) swabbed in the province, 3 of 6 (50 %) nationally.
* **Escapes**: a confirmed case that escaped the Tshopo treatment centre was **still at home on 10, 11 and 12 September**; a confirmed case absconded after confirmation at Masereka (North Kivu), still listed on 9 September.
* **Laboratory lines are absent for 11 and 12 September** anywhere in the repo — the two most recent days of the cohort week have only the national confirmation counts, no provincial testing detail.
* **The 12 September report is internally inconsistent** on its headline surveillance indicator: its cover page and key messages give a daily contact-follow-up proportion of **88.0 %** while its surveillance section reports **91.3 % (24 476 of 26 816)**.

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
| 36 | 31 Aug–6 Sep | **6 686** | **586 (complete — closed this run)** | **3 226** | **276 (complete)** |
| **37** | **7–13 Sep** | **7 200 (as of Sat 12 Sep)** | **514 in 6 of 7 days** | **3 475** | **249 in 6 of 7 days** |

Week 37 day by day (SitReps N°116–N°121, `spread_summary.json` L843; CSV rows 110–115):

| Reporting day | Cum. cases | Δ cases | Cum. deaths | Δ deaths | Community / CTE deaths | Provincial confirmations | Note |
|---|---|---|---|---|---|---|---|
| Mon 7 Sep (N°116) | 6 757 | +71 | 3 267 | +41 | 31 / 10 | Ituri 41, NK 27, HU 3 | 4 Ituri points of control on strike; PoE completeness 71.1 % |
| Tue 8 Sep (N°117) | 6 843 | +86 | 3 310 | +43 | 19 / 24 | Ituri 55, NK 27, HU 2, Tshopo 2 | **24-h alert verification collapses to 64.9 %** |
| Wed 9 Sep (N°118) | 6 942 | +99 | 3 349 | +39 | 29 / 10 | Ituri 47, NK 46, HU 6 | Contact follow-up 84.4 %, below threshold |
| Thu 10 Sep (N°119) | 7 022 | +80 | 3 398 | +49 | 31 / 18 | Ituri 30, NK 43, HU 6, **Sud Ubangi 1** | **Seventh province**; South Kivu silent; **Haut-Uélé laboratory dump (236 samples)** |
| Fri 11 Sep (N°120) | 7 113 | +91 | 3 437 | +39 | 32 / 7 | NK 50, Ituri 33, HU 6, Tshopo 1, BU 1 | NK beds 139.0 %; NK community alerts 53.5 % |
| Sat 12 Sep (N°121) | 7 200 | +87 | 3 475 | +38 | 28 / 10 | Ituri 44, NK 37, HU 3, Tshopo 3 | **NK beds 150.0 %, no bed at Butembo/Katwa**; NK community alerts **38.6 %**; 3 of 5 intercepted bodies unsampled |

Sums: 71+86+99+80+91+87 = **514** = 7 200 − 6 686 ✓. 41+43+39+49+39+38 = **249** = 3 475 − 3 226 ✓. Community + CTE reconciles day by day: 31+10 = 41 ✓, 19+24 = 43 ✓, 29+10 = 39 ✓, 31+18 = 49 ✓, 32+7 = 39 ✓, 28+10 = 38 ✓. Provincial confirmations sum exactly to the national daily figure on **all six days** (41+27+3 = 71 ✓, 55+27+2+2 = 86 ✓, 47+46+6 = 99 ✓, 30+43+6+1 = 80 ✓, 50+33+6+1+1 = 91 ✓, 44+37+3+3 = 87 ✓).

**The case flow has flattened; the death flow has picked up.** Week-37 six-day mean = 514/6 = **85.67 cases/day** against week 36's comparable first-six-days 504/6 = 84.00 (**+2.0 %**) and its full-week 586/7 = 83.71 (**+2.3 %**). Deaths 249/6 = **41.50/day** against 37.50 on the six-day basis (**+10.7 %**) and 39.43 on the full-week basis (**+5.3 %**). Applying the measured Sunday ratios (0.868 cases, 1.079 deaths) to the six-day means gives a projected Sunday 13 September of **0.868 × 85.67 ≈ 74 cases** and **1.079 × 41.50 ≈ 45 deaths**, hence a projected **full week-37 report-date increment ≈ 588 cases / 294 deaths** — cases **+0.3 %** on week 36 (586), deaths **+6.5 %** (276). *(This projection is used only for the implied-count context in §3.7; it does not enter the fractions.)*

*Calibration of the projection method:* last run projected week 36 at 572 cases / 260 deaths from a 6/7 anchor; the realised full week is **586 / 276**, i.e. the projection under-shot by **2.4 % on cases and 6.2 % on deaths**. The Sunday ratios have been updated with that third observation, which raised the case ratio from 0.81 to 0.868 and the death ratio from 0.94 to 1.079.

### 3.2 Batch component: an eighth consecutive week with essentially none

**Week 30 (measured by WHO, report 11).** "Of the 839 additional confirmed cases and 470 additional confirmed deaths reported since 19 July, **272 cases and 174 deaths were identified through retrospective data reconciliation (batch reporting)**" (`context_summary.json` L4337). Batch share **32.4 %** of cases, **37.0 %** of deaths.
**Week 31.** WHO report 12 attributes the lower increases to "the absence of the large retrospective data reconciliation"; identified death backfill +31 of 270, case backfill −4 of 540.
**Week 32.** ≈ 0 for cases; −2 of 304 for deaths (North Kivu Katwa/Butembo reclassifications, 2 August).
**Week 33.** Net −1 case, +3 deaths.
**Week 34.** +1 case (Tshopo harmonisation, 19 August) and +1 case (Haut-Uélé correction, 22 August); no retrospective death movement.
**Weeks 35 and 36.** Zero identified movement.
**Week 37.** Scanning L4337 day by day for 7–12 September, **no retrospective case or death movement is recorded at all** — no provincial database integration, no harmonised-database footnote of the 22 July kind, no reallocation event. The only reconciliation-adjacent items are the growth of the unallocated Ituri pool (387 → 408) and WHO's 6 September caution.

**Identified batch share of the week-37 increment: cases 0/514 = 0.00 %; deaths 0/249 = 0.00 %.**
Combining weeks 30–37:
cases (272 − 4 + 0 − 1 + 2 + 0 + 0 + 0) / (839+540+579+640+563+516+586+514) = **269 / 4 777 = 5.631 %**
deaths (174 + 31 − 2 + 3 + 0 + 0 + 0 + 0) / (470+270+304+367+302+270+276+249) = **206 / 2 508 = 8.214 %**
**Ratio deaths : cases = 8.214 / 5.631 = 1.459**, against 1.450 last run, 1.42 before that and 1.41 in the three before. Deaths still backfill about **1.46×** as much as cases — the anchor for the R_deaths/R_cases ratio in §3.5.

**The harmonisation lump is now eight weeks overdue, and the visible unreconciled pool is re-accelerating.** The three large events fell on 16 June, the period to 5 July, and 22 July (+272 cases / +174 deaths from integration of the harmonised Ituri and North Kivu databases) — intervals of 19 and 17 days. **22 July + 52 days = 12 September**, still nothing. Meanwhile Ituri's unallocated treatment-centre deaths went **366 (5 Sep) → 387 (7 Sep) → 408 (8 Sep)**, i.e. **+21/day**, against **+6.2/day** in week 36 and +11.4/day the week before — **more than triple the week-36 rate over the two days for which data exist**. §3.4 therefore applies a marginally **larger** lump shift than last run (0.045 for cases, 0.043 for deaths, against 0.040/0.038).

### 3.3 Onset → national-report lag: the pipeline, stage by stage, for week 37

**Front end (alert → verification → validation → investigation), `npi_summary.json` L713.**

| Reporting day | Alerts | Verified within 24 h | Validated as suspected | Investigated | Transferred | Provinces transmitting |
|---|---|---|---|---|---|---|
| 7 Sep | 1 508 | 1 240 (**82.2 %**) | 329 | 329 (100 %) | 154 | 6 of 6 |
| 8 Sep | 2 140 | 1 389 (**64.9 %**) | 408 | 408 (100 %) | 229 | 6 of 6 |
| 9 Sep | 1 941 | 1 666 (**85.8 %**) | 386 | 386 (100 %) | 205 | 6 of 6 |
| 10 Sep | 2 254 | 1 846 (**81.9 %**) | 429 | 429 (100 %) | 192 | **5 of 7** (no South Kivu, no Sud Ubangi) |
| 11 Sep | 1 923 | 1 658 (**86.2 %**) | 372 | 372 (100 %) | 204 | **6 of 7** (no Sud Ubangi) |
| 12 Sep | 1 978 | 1 801 (**91.1 %**) | 445 | 445 (100 %) | 197 | **6 of 7** |

* **Week-37 alert volume = 1 508+2 140+1 941+2 254+1 923+1 978 = 11 744 over six days = 1 957.3/day** against week 36's 12 324/6 = 2 054.0/day — **−4.7 %**.
* **24-h verification: pooled 9 600/11 744 = 81.74 %; mean of daily rates = 492.1/6 = 82.02 %**, against week 36's pooled 90.1 % and mean 89.75 % — **−7.7 points, the clearest front-end deterioration of the week**, driven almost entirely by 8 September, when **751 of 2 140 alerts (35.1 %) were not verified within 24 hours**. The anchor day recovered to 91.1 %, the highest of the week.
* **No alert dump this week.** The largest day-on-day change was 1 508 → 2 140 (+41.9 %) on 8 September, and **INSP attached no completeness / reporting-period caveat** of the kind it attached to the +50.2 % jump of 31 August. That flag does not recur anywhere in week 37.
* **Investigation of validated suspected cases reached 100.0 % on all six days** (2 369 of 2 369), matching weeks 35 and 36.
* **Validated share of alerts = 2 369/11 744 = 20.17 %**, against 18.38 % — **+1.8 points**: fewer alerts, a higher share of them genuine.
* **Transfers of validated suspects fell: 1 181/2 369 = 49.85 %** against week 36's 1 220/2 265 = 53.9 % — **−4.1 points**, consistent with North Kivu's beds at 150 % and no bed at Butembo or Katwa on the anchor day.

**Contacts (`context_summary.json` L5181, `npi_summary.json` L1610).** National follow-up: **86.4 %** (7 Sep, 21 359/24 719), **86.5 %** (8 Sep, 21 723/25 108), **84.4 %** (9 Sep, 19 945/23 630), **87.6 %** (10 Sep, 25 117/28 672), ≈**87.6 %** (11 Sep, "similar to the previous day"), and on 12 Sep an internally inconsistent **88.0 % (cover page) vs 91.3 % (surveillance section, 24 476/26 816)**.
* Taking the conservative cover-page figure for 12 September, the week-37 mean over the five well-specified days = (86.4+86.5+84.4+87.6+88.0)/5 = **86.6 %**, against week 36's 87.3 % — **essentially flat (−0.7 point)**, with one day (9 September) below the 85 % operational threshold.
* **But the denominator recovered strongly.** Mean contacts-to-follow over the five days with stated denominators = (24 719+25 108+23 630+28 672+26 816)/5 = 128 945/5 = **25 789**, against week 36's 23 155 — **+11.4 %** — while confirmed cases per day rose only 2.0 %. **More contacts are being listed per case**, reversing last week's −6.4 %. Listing around the Sud Ubangi index case was under way on 10 and 11 September.

**Middle (sample → result), `npi_summary.json` L3066.** New samples analysed / positives by province:
7 Sep Ituri 279 → 41 (14.7 %), NK 174 → 27 (15.5 %), HU 19 → 3 (15.8 %), BU 3 → 0, Tshopo 6 → 0 ⇒ **481 / 71**;
8 Sep Ituri 338 → 55 (16.3 %), NK 137 → 27 (19.7 %), HU 3 → 2 (66.7 %), Tshopo 27 → 2 (7.4 %), BU 2 → 0 ⇒ **507 / 86**;
9 Sep Ituri 312 → 47 (15.1 %), NK 139 → 46 (33.1 %), HU 21 → 6 (28.6 %), BU 11 → 0, Tshopo 5 → 0, SK 8 → 0 ⇒ **496 / 99**;
10 Sep Ituri 294 → 30 (10.2 %), NK 136 → 43 (31.6 %), **HU 236 → 6 (2.5 %)**, Sud Ubangi 1 → 1 (100 %), BU 3 → 0, Tshopo 3 → 0 ⇒ **673 / 80**.
**No laboratory lines exist for 11 or 12 September** anywhere in the repo.
* Four-day totals: **2 157 samples, 336 positives ⇒ 539.25 samples/day at 15.58 % positivity**, against week 36's 2 891/6 = 481.83/day at 503/2 891 = 17.40 %.
* **But 10 September's Haut-Uélé line is a measured laboratory backlog dump.** Haut-Uélé analysed **236 samples** on 10 September against 19, 3 and 21 on 7–9 September (mean 14.3/day) — a **16.5× one-day jump** returning only 6 positives (**2.5 % positivity**, against 15.8–66.7 % on the preceding days). ≈ 222 excess samples ≈ **15.5 days' worth of Haut-Uélé's normal throughput cleared in a single day at very low yield**, i.e. mostly older, negative specimens. This is a directly observed backlog clearance inside the cohort week.
* **Excluding it, the laboratory is flat:** 2 157 − 236 = 1 921 samples over four days = **480.3/day** (week 36: 481.8 → **−0.3 %**) at 330/1 921 = **17.18 %** positivity (week 36: 17.40 % → **−0.2 points**). Flat testing at flat positivity is a *stable* net, neither widening nor narrowing — better than last week's "positivity rising at flat throughput", which is the main reason R is held rather than cut further (§3.5).
* **The provincial positives sum exactly to the day's national confirmations on all four days with laboratory lines** (71, 86, 99, 80). **The result → national-sitrep step therefore has no measurable lag for provinces that transmit**; the delay is entirely upstream and in the provinces that do not (South Kivu, Sud Ubangi).
* **Capacity is not the constraint, and decentralisation continues.** WHO (reported 10 September, `npi_summary.json` L3066 / `context_summary.json` L7780) reports **19 operational laboratories and testing units**, with additional laboratories being established in the **Rwampara, Fataki, Bambu-Mine, Boga and Mambasa** health zones of Ituri, a diagnostic platform installed at **Isiro** and **seven RadiOne platforms acquired in Haut-Uélé**. Four refrigerators were received for the Isiro and Wamba laboratories on 7 September. Specimen collection and transport, not analysis, are binding.
* Corroborating a multi-day laboratory-to-record lag: the Pathoplexus/LAPIS query of 18 August found the **latest sample collection date present was 9 August — a 9-day specimen→public-deposition lag**; the 15 September query shows **905 entries against 821 on 8 September (+84 in a week)**, DRC 847 (`flexible_summary.json` L153). Sequencing covers only ~84 entries/week against ~588 confirmed cases/week, so this is corroboration of pipeline length, **not** a surveillance notification lag, and is not used to set any number.

**Death ascertainment — the lane that improved on ascertainment but worsened on attribution.**
* **Community deaths confirmed by post-mortem swab, week 37: 31+19+29+31+32+28 = 170 of 249 = 68.3 %**, against week 36's 171/225 = 76.0 % on the comparable six-day basis — a **7.7-point fall**. Correspondingly the **intra-CTE share rose 24.0 % → 31.7 %** (54/225 → 79/249). Deaths are increasingly occurring among patients already isolated and already confirmed, which is the fastest reporting lane.
* **Ituri post-mortem swab coverage of death alerts rose from 58.6 % to 66.9 %.** Week 37 (`npi_summary.json` L2368): 7 Sep 67 swabs of 92 alerts (79 burials), 8 Sep 51/75 (62 burials), 9 Sep 65/96 (77 burials, 7 alerts carried over), 10 Sep 54/95 (71 burials, 13 carried over), 11 Sep 56/82 (66 burials), 12 Sep 63/92 (74 burials) ⇒ **356 swabbed of 532 death alerts = 66.9 %**, against week 36's 338/577 = 58.6 % — **+8.3 points**. Burial coverage 429/532 = 80.6 %.
* **A measured one-day queue.** INSP records **7 bodies carried over from 8 to 9 September and 13 from 9 to 10 September** — a 8–14 % one-day carry-over on a base of ~89 daily death alerts.
* **73 bodies were buried unswabbed**, INSP attributing the failures at **Fataki and Mandima to an absence of teams and a lack of inputs** rather than to refusal — a logistics failure, which is more likely to be recoverable later than refusal is. Resistance persisted at Bunia, Nizi, Nia-Nia, Aru, Nyankunde, Mambasa, Rwampara, Bambu and Komanda.
* **Pulling the other way:** the **unallocated Ituri treatment-centre death pool reached 408** on 8 September (+21/day); **3 of 5 bodies intercepted at Ituri points of control on 12 September passed without any swab document**; **Radio Okapi and Congo Quotidien (14 September) report that several deaths occur in the community each day in Bule health zone (Djugu, Ituri) and that teams struggle to secure the bodies and take the required samples**; North Kivu's confirmed-case fatality stood at **63.1–63.7 %** against 45.4–45.6 % in Ituri and 48.2–48.4 % nationally, with 49 % of its patients cared for outside treatment centres.
* Ascertainment at death, national: **103 of the 329 suspected cases validated on 7 September (31.3 %) and 96 of the 408 on 8 September (23.5 %) were validated among deaths** (`context_summary.json` L16824).

**Structural reasons the tail is long.**
* **Sud Ubangi joined on 10 September** — a seventh province ~2 500 km from the epicentre — and transmits **no alert data at all**. WHO's standing caution is that first cases in newly reporting zones may reflect previously undetected transmission; their week-37 occurrences enter the national count only as reporting matures.
* **Point-of-entry surveillance recovered but remains uneven**: all strategic points functional (**100 %**) on 7, 9, 10 and 11 September, with reporting completeness 71.1 % (7 Sep) → 84.6 % → 88.0 % → 86.3 % → 88.9 % → **90.6 % (12 Sep)** — a marked improvement on the 31.8 % functionality and 84.6 % completeness of 5 September. But **South Kivu stayed at 55.5 % (5 of 9)** and **Haut-Uélé at 54.5 % (6 of 11)** on both 11 and 12 September, with **five Haut-Uélé crossings (Dusu, Apodo, Aungba, Gossamu, Doko) failing to report on 12 September for want of a network connection**, only 18 of Tshopo's 30 planned points of control activated, and the Avakubi crossing (Ituri) closed for insecurity.
* **Response-worker strikes** (§2) at Ituri points of control on 7 and 10 September, on the Iga-Barrière–Nizi axis from the start of the week, and — from **Monday 13 September** — a full suspension of response activities in **Damas health zone (Djugu, Ituri)** over three months of unpaid risk bonuses.
* **North Kivu beds over capacity all week and worsening daily to 150 %**, with suspected and confirmed cases held outside standard treatment centres (49 %).
* **Escapes and in-school transmission**: a confirmed Tshopo escapee still at home on 10–12 September; a Masereka absconder; four confirmed cases in two Bunia schools on 11 September with classes continuing.
* Pulling the other way: **the laboratory network reached 19 operational units with five new Ituri laboratories under establishment**, points of entry returned to 100 % functionality, the contacts denominator widened 11.4 %, verification recovered to 91.1 % on the anchor day, and Ituri's swab coverage rose 8.3 points. These are +1/+2/+3 accelerants that will also surface older backlog.

**Documentation completeness of the curve itself.** The last published figure remains that of **3 August**: the epidemic curve rested on only **3 066** confirmed cases with vital status and date of symptom onset against a cumulative of 3 874 → onset-date coverage **79.1 %**; the demographic pyramids on 3 415 (**88.2 %**) (`context_summary.json` L4337). No later update exists in the repo — now **six weeks stale**. A case that never receives an onset date never joins any onset week; that structural loss sits inside the +4 residual, not in the recoverable part.

**Direct measured onset→report interval anywhere in the repo:** Uganda's last case — **symptoms 15 June, entered Uganda 19 June, isolated 20 June, reported 21 June = 6 days** (`spread_summary.json` L3816/L3817) — a border detection with <24 h turnaround. The DRC-side quantification remains the medRxiv back-calculation of 12 August (transmission onset 19 April against a WHO alert on 5 May = 16 days, laboratory confirmation 14 May = 25 days). Used only as corroboration that the pipeline is long.

### 3.4 The delay PMF actually used (DRC)

Onsets are taken as uniform over the 7 days of week 37 (Mon 7 Sep = day 1 … Sun 13 Sep = day 7). A case with onset on day *d* occurs on 6 Sep + *d*. It appears in the horizon-0 report iff its onset→national-report lag *L* ≤ (**12 Sep** − onset) = **6 − d**, i.e. windows 5, 4, 3, 2, 1, 0 and **−1 (day 7 contributes nothing)**. Cumulative capture by the end of horizon week +k (cut-off **13 Sep** + 7k) uses the window **7k + 7 − d**.

**Net stage arithmetic, week 36 → week 37 (case lane).**

| Stage change, measured | Effect on the case median |
|---|---|
| 24-h verification pooled 90.1 % → 81.7 %: the un-verified-within-24-h share rose 9.9 % → 18.3 %, so an extra **8.4 %** of alerts queue ≥ 1 day | **+0.08 d** |
| Laboratory throughput and positivity flat once the Haut-Uélé dump is excluded (480.3 vs 481.8 samples/day; 17.18 % vs 17.40 %) | **0.00 d** |
| The Haut-Uélé dump itself removed a standing provincial queue (≈ 222 excess samples, 15.5 days' throughput) | **−0.02 d** |
| Loading: confirmed cases/day **+2.0 %** on the comparable six-day basis against flat testing | **+0.02 d** |
| Contacts-to-follow denominator **+11.4 %** (23 155 → 25 789) against a 2.0 % case rise — more cases found as listed contacts rather than as walk-ins or deaths | **−0.06 d** |
| Death-first ascertainment 170 of a projected 588-case cohort = **28.9 %**, against 171/586 = 29.2 % on the comparable full-week basis (at ~+5 d for that subgroup) | **−0.01 d** |
| Points of entry restored to **100 %** functionality; PoE reporting completeness 84.6 % → **90.6 %** | **−0.03 d** |
| Payment strikes (Ituri points of control, Iga-Barrière–Nizi, Damas from 13 Sep) plus South Kivu and Sud Ubangi silent | **+0.05 d** |
| **Net** | **+0.03 d** |

The case CDF is therefore shifted **0.03 d slower** than last run, to a median of **≈ 6.84 days** (last run 6.82 d):

F(0)=0.013, F(1)=0.042, F(2)=0.098, F(3)=0.174, F(4)=0.262, F(5)=0.350, F(6)=0.435, F(7)=0.512, F(8)=0.581, F(9)=0.639, F(10)=0.689, F(11)=0.730, F(12)=0.764, F(13)=0.793, F(14)=0.818, F(21)=0.907, F(28)=0.952, F(35)=0.974 (linear interpolation between anchors).
Median check: 0.5 falls between F(6)=0.435 and F(7)=0.512 → 6 + 0.065/0.077 = **6.84 d**.

* **horizon 0** = (1/7)[F(5)+F(4)+F(3)+F(2)+F(1)+F(0)+0] = (1/7)(0.350+0.262+0.174+0.098+0.042+0.013) = 0.939/7 = **0.1341**
* cumulative by +1 = (1/7)[F(13)+F(12)+F(11)+F(10)+F(9)+F(8)+F(7)] = (1/7)(0.793+0.764+0.730+0.689+0.639+0.581+0.512) = 4.708/7 = **0.6726** → incremental +1 = **0.5384**
* cumulative by +2 = (1/7)[F(20)…F(14)] = (1/7)(0.8943+0.8816+0.8689+0.8561+0.8434+0.8307+0.818) = 5.993/7 = **0.8561** → incremental +2 = **0.1836**
* cumulative by +3 = (1/7)[F(27)…F(21)] = (1/7)(0.9456+0.9391+0.9327+0.9263+0.9199+0.9134+0.907) = 6.484/7 = **0.9263** → incremental +3 = **0.0702**
* cumulative by +4 = (1/7)[F(34)…F(28)] = (1/7)(0.9709+0.9677+0.9646+0.9614+0.9583+0.9551+0.952) = 6.730/7 = **0.9614** → incremental +4 = **0.0351**; beyond +4 = **0.0386**

**Calendar effect isolated.** With a 7-of-7-day anchor on this same CDF the horizon-0 share would be (1/7)[F(6)+F(5)+…+F(0)] = 1.374/7 = **0.1963**. **The missing seventh reporting day is worth −0.0622 of on-time capture** — again by far the largest single component of the level, though this run it is *unchanged* from the prior run because the anchor geometry is unchanged (§5).

Because the reconciliation engine remains stalled (no batch movement for an eighth week; the unallocated Ituri pool at 408 and growing at +21/day, more than triple week 36's rate; a fresh silent province added), and because the repo itself demonstrated a **33-day report-layer backfill** this week (§2), I move **0.045** out of +1 into the later horizons: +2 (+0.025), +3 (+0.014), +4 (+0.006). PMF used, conditional on the case ever being reported:

**Cases (DRC): w = (0.134, 0.493, 0.209, 0.084, 0.041), beyond +4 = 0.039** (Σ = 1.000)

**Net stage arithmetic, week 36 → week 37 (death lane).**

| Stage change, measured | Effect on the death median |
|---|---|
| Community-death share of confirmed deaths **76.0 % → 68.3 %**; intra-CTE share 24.0 % → 31.7 % — more deaths occur among already-isolated, already-confirmed patients | **−0.22 d** |
| Ituri post-mortem swab coverage of death alerts **58.6 % → 66.9 %** | **−0.14 d** |
| Unallocated Ituri treatment-centre deaths accelerating from +6.2/day to **+21/day** (366 → 387 → 408) | **+0.12 d** |
| Zero identified retrospective death movement for a fourth consecutive week | **+0.05 d** |
| North Kivu beds to **150 %**, no bed at Butembo or Katwa, 49 % of patients outside CTEs, NK CFR 63.1–63.7 % | **+0.10 d** |
| 3 of 5 bodies intercepted at Ituri points of control passing unsampled on the anchor day; Bule health zone unable to secure bodies (14 Sep) | **+0.06 d** |
| **Net** | **−0.03 d** |

Deaths CDF (median **≈ 8.50 d**, against last run's 8.53 d): F(0)=0.014, F(1)=0.035, F(2)=0.068, F(3)=0.122, F(4)=0.190, F(5)=0.263, F(6)=0.337, F(7)=0.406, F(8)=0.470, F(9)=0.530, F(10)=0.582, F(11)=0.627, F(12)=0.666, F(13)=0.701, F(14)=0.732, F(21)=0.855, F(28)=0.915, F(35)=0.946. Median: 8 + 0.030/0.060 = **8.50 d**.
* horizon 0 = (1/7)(0.263+0.190+0.122+0.068+0.035+0.014) = 0.692/7 = **0.0989**
* cum +1 = 3.982/7 = **0.5689** → incr **0.4700**; cum +2 = 5.493/7 = **0.7847** → incr **0.2159**; cum +3 = 6.165/7 = **0.8807** → incr **0.0960**; cum +4 = 6.498/7 = **0.9283** → incr **0.0476**; tail **0.0717**
Shifting 0.043 out of +1 into +2 (+0.024), +3 (+0.013), +4 (+0.006) for the lumpiness of retrospective death attribution and the 408-death unallocated pool:

**Deaths (DRC): w = (0.099, 0.427, 0.240, 0.109, 0.054), beyond +4 = 0.071** (Σ = 1.000)

### 3.5 The eventually-reported fraction R (the bridge to permanent undercount)

**The binding evidence did not move this week, and the repo says so explicitly.** `other_findings_summary.json` **L298** closes with: *"No outlet in this round narrows the estimate further or explains the basis for the multiplier."* The standing figures are therefore unchanged: Africa CDC's **"true number of cases may be three times the recorded figure"** (AP via ABC News, 2 September 2026 → R_cases ≈ 1/3 = **0.333**), Boum's "only **30 to 40 percent** of cases have been detected" (21 August → R ∈ [0.30, 0.40]) and WHO's older "**two to four times**" (R ∈ [0.25, 0.50]).

Week-on-week movement in the *measurable* ascertainment indicators is mixed with a mild positive tilt:
* **Up:** contacts-to-follow denominator **+11.4 %** against a 2.0 % case rise (reversing last week's −6.4 %); points of entry restored to **100 % functional** with PoE completeness **84.6 % → 90.6 %**; Ituri post-mortem swab coverage **58.6 % → 66.9 %**; community-death share **76.0 % → 68.3 %**; laboratory network to **19 operational units** with five new Ituri laboratories under establishment; investigation of validated suspects 100 % on every day; validated share of alerts **18.4 % → 20.2 %**.
* **Down:** 24-h alert verification **89.8 % → 82.0 %**; alert volume **−4.7 %**; transfers of validated suspects **53.9 % → 49.8 %**; North Kivu community-alert notification down to **38.6 %** on the anchor day; South Kivu and Sud Ubangi silent; a **seventh province** added with no surveillance channel; response strikes over unpaid bonuses; the Tshopo escapee at large for three days.
* **Flat, and this is the key reversal from last run:** laboratory throughput **and** positivity are both flat once the Haut-Uélé backlog dump is removed (480.3/day at 17.18 % vs 481.8/day at 17.40 %). Last run's central argument for cutting R from 0.40 to 0.37 was "positivity rising 2.3 points at flat throughput = the net has stopped widening". That specific deterioration has **stopped**, but it has not reversed into a widening.

I therefore **hold R_cases = 0.37**, unchanged: the newest specific agency figure (0.333) has not moved, the measurable indicators are mixed, and the week-37 cohort is observed by a marginally larger machine (19 laboratories, 1 015 Ituri beds, 100 % PoE functionality) than the cumulative average implied by wire figures that include the essentially undetected February–May period. I do **not** move it back to 0.40, because the geographic frontier widened again (a seventh province with no channel), a second province is intermittently silent, and the front end deteriorated.

Deaths are more visible than cases (bodies, death alerts, post-mortem swabbing) but community deaths released unswabbed are permanently lost. I set **R_deaths = 0.37 × 1.46 = 0.5402 ≈ 0.54**, preserving the **1.46** deaths : cases retrospective-backfill ratio measured across weeks 30–37 (§3.2).

**Consistency check via the CFR identity:** reported cumulative CFR = 3 475/7 200 = **48.26 %**; implied true CFR = 48.26 % × R_c/R_d = 48.26 % × 0.37/0.54 = **33.1 %** — inside the BDBV benchmark range recorded in the repo (`flexible_summary.json` L824: a systematic review giving **25 % to 51 %**; 2007 Uganda ≈ 25 %, 2012 DRC ≈ 36 %), whereas the reported 48.3 % is inflated exactly as expected when the missed cases are the mild and surviving ones.

### 3.6 Mapping the PMF to the reported quantities

`unreported_this_week = 1 − R·w0`; `late_report_+k = R·w_k`; `still_unreported_+k = unreported − Σ_{j≤k} late_+j`; and identically `still_+4 = R·tail + (1−R)`.

**DRC cases (R = 0.37):**
on-time = 0.37 × 0.134 = 0.0496 ⇒ **unreported_this_week = 0.950**
late: +1 = 0.37×0.493 = **0.182**; +2 = 0.37×0.209 = **0.077**; +3 = 0.37×0.084 = **0.031**; +4 = 0.37×0.041 = **0.015** (Σ = 0.305)
still: +1 **0.768**, +2 **0.691**, +3 **0.660**, +4 **0.645**
cross-checks: R·tail + (1−R) = 0.37×0.039 + 0.63 = 0.0144 + 0.630 = **0.644 ≈ 0.645** ✓ (rounding); Σ late + still_+4 = 0.305 + 0.645 = **0.950** ✓

**DRC deaths (R = 0.54):**
on-time = 0.54 × 0.099 = 0.0535 ⇒ **unreported_this_week = 0.947**
late: +1 = 0.54×0.427 = **0.231**; +2 = 0.54×0.240 = **0.130**; +3 = 0.54×0.109 = **0.059**; +4 = 0.54×0.054 = **0.029** (Σ = 0.449)
still: +1 **0.716**, +2 **0.586**, +3 **0.527**, +4 **0.498**
cross-checks: 0.54×0.071 + 0.46 = 0.0383 + 0.460 = **0.498** ✓; 0.449 + 0.498 = **0.947** ✓

**Decomposition of the change from the 2026-09-08 run.**
* Cases: last run 0.950, this run **0.950**. The anchor geometry is identical (6/7 both runs) and R is unchanged at 0.37; the only movement is the CDF shape (w0 at 7/7 geometry 0.1977 → 0.1963, i.e. a marginally slower pipeline), worth **+0.0006** on `unreported`, which vanishes at three decimal places. **The stability of the headline is real, not an artefact: the same geometry, the same R and an almost unchanged pipeline speed.**
* Deaths: last run 0.947, this run **0.947**. Shape alone (slightly faster death CDF, w0 0.0979 → 0.0989) is worth −0.0005.
* The `still_+4` moves are tiny and come entirely from the tails: cases 0.643 → **0.645** (tail 0.037 → 0.039), deaths 0.499 → **0.498** (tail 0.074 → 0.071). `still_+4` remains the geometry-free, run-comparable quantity.

### 3.7 Implied counts (context only, not the deliverable)

Because the horizon-0 window covers only six of seven days, the count exercise uses a separate **full-week** weight set describing what fraction of an occurrence week's eventual reports land inside each *report* week: cases **v = (0.196, 0.431, 0.209, 0.084, 0.041)**, tail 0.039; deaths **v = (0.147, 0.379, 0.240, 0.109, 0.054)**, tail 0.071 (same CDFs, 7-of-7 geometry, same lump shifts). With a geometric cohort E_v = E_37·g^(v−37), the report-date increment in week 37 equals E_37·Σ_k v_k g^(−k).

* **Cases.** Σ v_k g^(−k) = 0.961 at g = 1.00, **0.936** at g = 1.02 and 0.902 at g = 1.05. The observed week-36 → week-37 growth in (Sunday-projected) report-date increments is 588/586 = **1.003**, so g ≈ 1.00–1.02 is the relevant range — **the case flow has flattened**. Against a projected 588, E_37 ≈ 612 (g = 1.00), **628 (g = 1.02)**, 652 (g = 1.05). So the eventually-reported week-37 case cohort **E_37 ≈ 610–655, centre ≈ 620**. Of these, already in hand at the anchor ≈ 0.134 × 620 ≈ **83**; late arrivals ≈ **+1 306, +2 130, +3 52, +4 25** (Σ ≈ 513), with ≈ 24 after +4. Implied true week-37 cases ≈ 620/0.37 ≈ **1 676**, of which ≈ 0.645 × 1 676 ≈ **1 081** still missing after +4.
* **Deaths.** Σ v_k g^(−k) = 0.929 at g = 1.00, **0.889** at g = 1.03 and 0.847 at g = 1.065; observed growth 294/276 = **1.065**. Against a projected 294, E_37 ≈ 316 (g = 1.00), **331 (g = 1.03)**, 347 (g = 1.065). So **E_37 ≈ 315–350, centre ≈ 330**. In hand ≈ 0.099 × 330 ≈ **33**; late ≈ **+1 141, +2 79, +3 36, +4 18** (Σ ≈ 274), with ≈ 23 after +4. Implied true week-37 deaths ≈ 330/0.54 ≈ **611**, residual after +4 ≈ 0.498 × 611 ≈ **304**.
* Sanity: implied true week-37 cohort CFR ≈ 611/1 676 = **36.5 %**, against the **33.1 %** from the cumulative CFR identity in §3.5. They differ by about three points because the week-37 report-date CFR (294/588 = 50.0 %) is *above* the cumulative 48.3 % — the mirror image of last week, and consistent with a cohort in which deaths (+6.5 %) are accelerating faster than cases (+0.3 %). Both lie inside the repo's 25–51 % BDBV range. **Treat all counts as order-of-magnitude; the deliverable is the fractions.**

### 3.8 Interval construction

Bands are built from five internally coherent "pipeline-speed" scenarios, each a valid (R, w) pair whose weights sum to 1, spanning fast to slow. The R ranges are set by the intersection of the 2 September "three times" (0.333), Boum's 30–40 % and WHO's 2×–4×, widened for the current-week-versus-cumulative difference and for the uncertainty in the estimate itself.

| Scenario | R_cases | w (0,+1,+2,+3,+4) | tail | R_deaths | w (0,+1,+2,+3,+4) | tail |
|---|---|---|---|---|---|---|
| fast (lo90 on `unreported` / lo90 on `still`) | 0.52 | 0.190, 0.583, 0.137, 0.050, 0.022 | 0.018 | 0.75 | 0.146, 0.526, 0.182, 0.072, 0.039 | 0.035 |
| fast-50 | 0.43 | 0.159, 0.540, 0.182, 0.064, 0.029 | 0.026 | 0.62 | 0.120, 0.481, 0.217, 0.090, 0.045 | 0.047 |
| median | 0.37 | 0.134, 0.493, 0.209, 0.084, 0.041 | 0.039 | 0.54 | 0.099, 0.427, 0.240, 0.109, 0.054 | 0.071 |
| slow-50 | 0.31 | 0.112, 0.445, 0.237, 0.102, 0.053 | 0.051 | 0.45 | 0.082, 0.378, 0.260, 0.130, 0.063 | 0.087 |
| slow (hi90 on `unreported` / hi90 on `still`) | 0.24 | 0.087, 0.388, 0.274, 0.130, 0.071 | 0.050 | 0.35 | 0.063, 0.322, 0.287, 0.155, 0.084 | 0.089 |

R_deaths in each scenario is R_cases × **1.46**, the measured weeks 30–37 backfill ratio (0.759 capped at 0.75 in the fast scenario).

`unreported_this_week` and `still_unreported_+k` bands are read straight off these scenarios, which guarantees `still_unreported` is non-increasing in k **at every quantile column**, not just at the median. `late_report_+k` bands are **marginal** products of the quantile ranges for R and for w_k separately (cases w1 90 % [0.388, 0.583], w2 [0.137, 0.274], w3 [0.050, 0.130], w4 [0.022, 0.071]; deaths w1 [0.322, 0.526], w2 [0.182, 0.287], w3 [0.072, 0.155], w4 [0.039, 0.084]), because the +1↔+3/+4 trade-off flips direction with pipeline speed and a scenario reading would collapse the +2/+3/+4 bands artificially. **Each late-report row's band is therefore a marginal, not a joint scenario**, and `late` and `still` bands are anti-correlated by construction. Coherence is enforced exactly on the rounded medians.

---

## 4. Results

**DRC — cases** (fractions of the week-37 true case cohort):
`unreported_this_week` **0.950** (50 % 0.932–0.965; 90 % 0.901–0.979)
late: +1 0.182, +2 0.077, +3 0.031, +4 0.015 · still: +1 0.768, +2 0.691, +3 0.660, **+4 0.645**

**DRC — deaths:**
`unreported_this_week` **0.947** (50 % 0.926–0.963; 90 % 0.891–0.978)
late: +1 0.231, +2 0.130, +3 0.059, +4 0.029 · still: +1 0.716, +2 0.586, +3 0.527, **+4 0.498**

**Uganda — cases (contingency):** `unreported_this_week` **0.906** (90 % 0.830–0.964); late +1 0.346, +2 0.139, +3 0.040, +4 0.015; still +4 **0.366**
**Uganda — deaths (contingency):** `unreported_this_week` **0.918** (90 % 0.846–0.970); late +1 0.322, +2 0.142, +3 0.045, +4 0.017; still +4 **0.392**

---

## 5. Calibration against the 2026-09-08 prior, and what changed

| | prior (week 36, anchor 5 Sep, **6/7 days**) | this run (week 37, anchor 12 Sep, **6/7 days**) |
|---|---|---|
| DRC cases `unreported_this_week` | 0.950 | **0.950** |
| DRC deaths `unreported_this_week` | 0.947 | **0.947** |
| DRC cases in-week share w0 | 0.135 | **0.134** |
| DRC cases `still_+4` | 0.643 | **0.645** |
| DRC deaths `still_+4` | 0.499 | **0.498** |
| DRC cases R | 0.37 | **0.37** |
| DRC deaths R | 0.54 | **0.54** |
| case delay median | 6.82 d | **6.84 d** |
| death delay median | 8.53 d | **8.50 d** |
| deaths : cases backfill ratio | 1.450 | **1.459** |

**What the prior got right, now observable.**
1. **The prior's central claim that the missing Sunday was delay, not loss, is confirmed a third time.** Sunday 6 September (+82 cases, +51 deaths) is now in the processed series and in WHO report 17 — recovered inside the +1 window, though through the GitHub/WHO channel rather than an INSP sitrep (N°115 never appears in `report_history`).
2. **The prior's Sunday-ratio projection was close and conservative.** It projected week 36 at 572 cases / 260 deaths; realised 586 / 276 — under-shooting by 2.4 % and 6.2 %. The third Sunday raises the ratios to 0.868 (cases) and 1.079 (deaths).
3. **The harmonisation lump still did not arrive** — an **eighth** consecutive week at an identified batch share of essentially zero (0 of 514 cases, 0 of 249 deaths) — exactly as the prior's central reading allowed.
4. **The prior's warning about geometry comparability is the thing to carry forward.** Because this run has the same 6/7 anchor, the headline is directly comparable and is genuinely unchanged; had the anchor been 7/7, `unreported_this_week` for cases would read **0.927** (1 − 0.37 × 0.1963) with no change whatever in surveillance quality.

**What the prior got wrong, or over-read, and the correction.**
5. **The prior read rising positivity at flat throughput as "the net has stopped widening" and cut R to 0.37. That specific deterioration has stopped.** Positivity is now flat (17.40 % → 17.18 % excluding the Haut-Uélé dump) at flat throughput, and the contacts denominator has swung from −6.4 % to **+11.4 %**. R is *held* at 0.37 rather than restored to 0.40, because the frontier widened (seventh province, no channel) and 24-h verification fell 7.7 points.
6. **The prior expected the case flow to keep re-accelerating.** It has not: report-date cases/day went 80.4 (wk 34) → 73.7 → 83.7 → **85.7 (6-day)**, i.e. a projected full week of 588 against 586 — flat. Deaths, by contrast, rose 6.5 %.
7. **The prior's alert-dump risk did not recur.** No ≥50 % alert jump and no INSP completeness/reporting-period caveat appears anywhere in week 37; the +50.2 % 31 August event was a one-off.

**Traceable reasons the case pipeline is marginally slower this week.**
* **24-h alert verification fell 89.8 % → 82.0 %**, with 751 of 2 140 alerts (35.1 %) unverified within 24 hours on 8 September alone.
* **Payment strikes** at Ituri points of control (7 and 10 September), on the Iga-Barrière–Nizi axis, and a full response stoppage in **Damas health zone from 13 September**.
* **A seventh province with no alert channel** (Sud Ubangi) and **South Kivu silent on 10 September**.
* **North Kivu community-alert notification fell to 38.6 % on the anchor day** in the province supplying over half the day's cases.
* **Transfers of validated suspects fell 53.9 % → 49.8 %** as North Kivu's beds reached 150 %.

**Traceable reasons it is not slower still, and why the death lane improved.**
* **Contacts-to-follow denominator +11.4 %** to ~25 789 while cases rose 2.0 %.
* **Points of entry back to 100 % functionality**, completeness 84.6 % → **90.6 %**.
* **Investigation of validated suspects 100 % on every day** (2 369/2 369); verification recovered to **91.1 %** on the anchor day.
* **Provincial laboratory positives reconcile exactly with national confirmations on all four days with lines.**
* **Community-death share fell 76.0 % → 68.3 %**, intra-CTE share rose 24.0 % → 31.7 %.
* **Ituri post-mortem swab coverage rose 58.6 % → 66.9 %**, with the residual failures attributed to missing teams and inputs rather than refusal.
* **The Haut-Uélé laboratory cleared ~222 backlogged specimens on 10 September** and the network reached 19 operational units with five new Ituri laboratories under establishment.

---

## 6. Uganda — a contingency profile, not a measurement

**Status.** WHO's **weekly external situation report 17 (data as of 6 September 2026)** lists **Uganda's outbreak status as ended**, with no new confirmed case and no new confirmed death in the last seven days and cumulative totals unchanged at **20 confirmed cases and 2 confirmed deaths plus 1 probable case and 1 probable death** (21 cases, 3 deaths, CFR 14.3 %), while continuing to assess the risk of spread to countries sharing land borders with DRC (`spread_summary.json` L3817). Uganda's MoH declared the outbreak over on 28 July and WHO on 25–26 August.

**Week-37 data: there is none, and the archive did not move for a third consecutive week.** `numerical_data_uganda_metadata.json` gives `dashboard_as_of_date: 2026-07-28` and `dashboard_updated_relative: "Updated 49 days ago"` (42 last run — consistent, +7); `numerical_data_uganda_cases.csv` ends 2026-07-28 at 0 new / 20 cumulative; `latest_total_persons_tested` remains **3 525**, i.e. **the +1 043 (+42.0 %) upward revision to a fixed as-of date seen between the 2026-08-18 and 2026-08-25 scrapes has not repeated for a third week**. That single event remains the only directly measured backfill in Uganda's channel: (i) the channel does backfill, on roughly a four-week lag; (ii) what backfills is the *testing denominator*, not the case count — 1 043 additional tests returned zero positives, cutting cumulative positivity from 20/2 482 = 0.81 % to 20/3 525 = **0.57 %**. Uganda's expected TRUE week-37 cohort remains **<1 case**, and a ratio to a zero denominator is undefined.

**Accordingly the Uganda rows are a conditional profile:** the completeness that would apply *if* an undetected importation had occurred in Uganda during 7–13 September. They are **not** a claim that Uganda has current transmission.

**New this week, and relevant to the detection posture.** Radio Okapi (13 September 2026, `acceptance_summary.json` L3227) reports that **Uganda's education ministry now requires pupils arriving from DR Congo to complete 21 days of supervised quarantine, with a final medical assessment and a written health-service certificate before any school may admit them, and bars pupils who cross the border daily from attending Ugandan schools.** The Rio Times (14 September 2026, `other_findings_summary.json` L2899) records that arrivals from Uganda into the United States are funnelled through Dulles, Atlanta and JFK for screening and 21 days of monitoring, and that more than 30 countries have imposed measures. Uganda's border-facing surveillance posture is therefore maintained and if anything tightened, against a domestic reporting channel that has been dormant for 49 days.

**Delay PMF.** Built from Uganda's single measured interval (**symptoms 15 June → reported 21 June = 6 days**, `spread_summary.json` L3816/L3817), four operational laboratories with mobile units at **Bwera (Kasese) and Arua City**, backed by **CERSL Wandegeya and UVRI Entebbe** and served by an integrated national sample-transport network with a **turnaround time of under 24 hours** (`context_summary.json` L6041), and with the **same 6-of-7-day anchor geometry as DRC**: cases CDF F(0)=0.019, F(1)=0.052, F(2)=0.110, F(3)=0.188, F(4)=0.278, F(5)=0.367, F(6)=0.445, F(7)=0.520, F(8)=0.590, F(9)=0.653, F(10)=0.708, F(11)=0.755, F(12)=0.794, F(13)=0.827, F(14)=0.855, F(21)=0.940, F(28)=0.970, F(35)=0.983 (median 6 + 0.055/0.075 = **6.73 d**). Raw weights (0.145, 0.548, 0.199, 0.061, 0.023), tail 0.024; **0.015 shifted from +1 to +2** because a re-introduction would surface first through the Africa CDC/WHO weekly channel, not the frozen dashboard ⇒ **cases w = (0.145, 0.533, 0.214, 0.061, 0.023), tail 0.024** — fast, front-loaded 1–2-week catch-up, the opposite shape from DRC's harmonisation drag.
**Deaths** use a longer median (**7.29 d**) because 1 of Uganda's WHO-counted deaths is a *probable* death, so classification adds lag: CDF F(0)=0.017, F(1)=0.046, F(2)=0.098, F(3)=0.169, F(4)=0.251, F(5)=0.334, F(6)=0.409, F(7)=0.480, F(8)=0.548, F(9)=0.612, F(10)=0.668, F(11)=0.718, F(12)=0.760, F(13)=0.795, F(14)=0.826, F(21)=0.925, F(28)=0.960, F(35)=0.976; raw (0.131, 0.524, 0.214, 0.072, 0.027) tail 0.033, with 0.012 shifted from +1 to +2 ⇒ **deaths w = (0.131, 0.512, 0.226, 0.072, 0.033 tail, 0.027 at +4)**.

**R.** An importation would be highly visible (all suspected cases reclassified so only confirmed are reported; **3 525 tests for 20 cases = 176 tests per case**), and the border-facing posture has tightened (21-day school quarantine, 13 September). Against that, the dashboard is now **49 days** stale and the contact cohort has been fully discharged for nine weeks. Net: staleness −0.02, tightened border surveillance +0.01 ⇒ **R_cases = 0.65** and **R_deaths = 0.63**, each **0.01 below** last run rather than the 0.02 shaved in each of the previous two weeks. The residual risk group remains cross-border truckers and informal crossers who may return to DRC before detection (and would then be counted as DRC, never Uganda), against weekly PoE volumes into Uganda of ≈ **30 500 passengers** (Kamango/Busunga 9 158, Mutwanga/Mpondwe 7 326, Mahagi/Goli 4 150, Aru/Vurra 3 964, Ariwara/Odramacaku 3 137, Boga/Ntoroko 1 846, Binza/Busanza 919, `README_bdbv2026_mobility_data.md`).

**Resulting values:** cases `unreported_this_week` = 1 − 0.65×0.145 = **0.906**; late +1 0.346, +2 0.139, +3 0.040, +4 0.015 (Σ 0.540); still +1 0.560, +2 0.421, +3 0.381, **+4 0.366** (check 0.65×0.024 + 0.35 = 0.366 ✓). Deaths `unreported_this_week` = 1 − 0.63×0.131 = **0.918**; late +1 0.322, +2 0.142, +3 0.045, +4 0.017 (Σ 0.526); still +1 0.596, +2 0.454, +3 0.409, **+4 0.392** (analytic check 0.63×0.033 + 0.37 = 0.391, i.e. 0.001 below the subtraction chain — within rounding). Intervals are much wider than DRC's because the denominator is hypothetical and the post-declaration surveillance posture is untested. **Implied late counts ≈ 0 cases and 0 deaths.**

---

## 7. Uncertainties

* **The headline level remains an artefact of a 6-of-7-day anchor, and that is the single most important caveat — but this week it is a *stable* artefact.** Both this run and the last have a 6/7 anchor, so the two headlines (0.950 cases, 0.947 deaths) are directly comparable and are genuinely unchanged. The isolated calendar term is **−0.062 of w0 for cases and −0.048 for deaths**; at a 7/7 anchor the case figure would read **0.927**. Three consecutive Sundays (23 August, 30 August, 6 September) have now been shown to be **delay, not loss**. **Consumers should read the level as "on-time completeness of a 6-of-7-day anchor" and compare across runs only after adjusting for anchor geometry. `still_unreported_+4` is the geometry-free quantity.**
* **R still dominates the product, and it rests on wire quotes that did not move.** `other_findings_summary.json` L298 states outright that no outlet in this round narrowed the estimate. The 0.37 rests on Africa CDC's "three times" (R ≈ 0.333, 2 September), Boum's 30–40 % and WHO's 2×–4×. All are second-hand, method-free and *cumulative-to-date*, so they include the essentially undetected February–May period. If current-week ascertainment is genuinely better than the cumulative average, R could be nearer 0.50 and `unreported_this_week` nearer 0.90; if the detection-ceiling reading is right, R could be nearer 0.24 and `still_+4` nearer 0.77. The 90 % band (0.901–0.979 on `unreported`, 0.490–0.772 on the +4 residual) spans both.
* **The harmonisation lump is eight weeks overdue and the unallocated pool is re-accelerating.** The last large dump was 22 July (+272 cases / +174 deaths); weeks 31–37 each show an identified batch share of essentially zero while **408 Ituri treatment-centre deaths sit unallocated and the pool grew +21/day over 7–8 September**, more than triple week 36's rate. If a lump lands in the +1 window, `late_+1` could be 0.05–0.10 larger and `late_+3/+4` correspondingly smaller, **without changing `unreported_this_week`**. No 9–12 September values for the pool exist in the repo, so its end-of-week size is unknown.
* **The Haut-Uélé laboratory dump is a two-sided signal.** 236 samples analysed on 10 September against a 14.3/day baseline, returning 6 positives at 2.5 % positivity, is unambiguous backlog clearance. It shows the pipeline *can* clear multi-week specimen queues in a day (supporting a fast +1), but it also means part of what surfaces at +1/+2 will belong to *earlier* occurrence weeks, inflating measured week-37 backfill. The absence of any laboratory line for 11 and 12 September prevents checking whether the clearance continued.
* **A seventh province with no surveillance channel is the clearest new mechanism pushing mass beyond +4.** Sud Ubangi reported its index case on 10 September and has transmitted **no alert data on any subsequent day**; South Kivu was silent on 10 September; Haut-Uélé has five crossings with no network connection; Tshopo activated 18 of 30 planned points of control; North Kivu's community-alert notification fell to **38.6 %** on the anchor day. Their week-37 occurrences enter the national count only as reporting matures, possibly after +4.
* **A directly observed 33-day report-layer backfill sets a floor on the beyond-+4 tail.** A WHO weekly report with data as of **9 August** entered the repository around **11 September**. That is 4.7 weeks, longer than the whole forecast horizon, and it is why the case tail beyond +4 is held at 0.039 and the death tail at 0.071 rather than being squeezed toward zero.
* **Is the case flow really flat?** Report-date cases/day went 80.4 → 73.7 → 83.7 → **85.7 (6-day)**, with a projected full week of 588 against 586. Three readings compete: a genuine plateau; the official "peak passed" claim (Kinshasa technical evaluation, 10 September; ten of 61 zones with no case for ≥21 days); or a detection ceiling. **WHO, via AP/NBC and Al Jazeera on 11 September, simultaneously described the outbreak as "out of control" and on track to surpass the 2014–2016 West Africa epidemic** (`other_findings_summary.json` L2740). Flat testing at flat positivity does not discriminate between them, and deaths rose 6.5 % while cases were flat — which under a "fatal infections are more consistently ascertained" reading argues the case plateau is partly an ascertainment ceiling.
* **The death lane improved on ascertainment but not on attribution.** Community-death share 76.0 % → **68.3 %** and Ituri swab coverage 58.6 % → **66.9 %** both shorten the lane; but the 408-death unallocated pool, the 3-of-5 unsampled bodies at Ituri points of control on the anchor day, the Bule health-zone report of 14 September, North Kivu at 150 % occupancy with 49 % of patients outside CTEs and a 63 % provincial CFR, and a fourth week with zero retrospective death movement, all lengthen it. Net the death median moved only −0.03 d. This is why the deaths PMF still keeps more mass at +2/+3/+4 than the cases PMF despite the deaths' higher R.
* **Strikes over unpaid bonuses are a live +1 risk.** Ituri control points struck on 7 and 10 September; the Iga-Barrière–Nizi axis stopped work at the start of the week; and from **Monday 13 September** the entire response workforce of **Damas health zone (Djugu, Ituri)** suspended activities over three months of arrears. A stoppage that begins the day after the cohort week does not affect horizon 0 but directly slows that zone's +1 backfill.
* **No line-level onset data, and the last completeness figure is six weeks old.** Onset dates were missing for **20.9 %** of DRC confirmed cases at the last published count (3 066 of 3 874 on the curve on 3 August); no later update exists in the repo, and the affected-health-area count has been frozen at 246 of 3 104 for three consecutive reporting days. The 6.84-day case median and 8.50-day death median are inferred from pipeline stages plus Uganda's single measured 6-day interval, not from an empirical delay distribution.
* **Confounders in both directions.** Laboratory decentralisation (19 units, five new Ituri laboratories, the Isiro platform, seven RadiOne units in Haut-Uélé), restored points of entry and the widened contact denominator will simultaneously accelerate catch-up *and* surface older backlog at +1..+3, so late reports will mix true week-37 cases with pre-week-37 cases. Re-samplings inflate positives without adding cases. Pulling the other way: North Kivu beds at 150 % with no bed at Butembo or Katwa, under half of Ituri's organised transfers completed, Ituri ring opening at 33.6 %, an escaped Tshopo case at home for three days and in-school transmission in Bunia with classes continuing.
* **Scraper integrity is good this run.** Every value 7–12 September matches the INSP sitrep narratives, all six days' provincial confirmations sum exactly to the national figure, all six days' community+CTE deaths reconcile exactly, and WHO report 17 matches the daily series to the unit on 6 September. The residual integrity issues are the blank `recovered`/`in isolation` cells on 11–12 September and the **12 September report's internal contradiction on contact follow-up (88.0 % cover page vs 91.3 % surveillance section)**.
* **Uganda's denominator.** With the outbreak listed as **ended** by WHO in report 17, the dashboard 49 days stale and an expected true cohort of ~0, the Uganda fractions are a contingency profile for a fresh importation, not a measurement. The only measured movement remains the +1 043 retrospective revision of the testing denominator, which has now not repeated for three weeks.
* **Distinct from permanent undercount.** `still_unreported_+4` (DRC **0.645** cases / **0.498** deaths; Uganda 0.366 / 0.392) is the **handover point** to the separately-estimated permanent undercount, not itself that estimate. A thin tail (0.039 of eventually-reported cases, 0.071 of deaths) is expected to arrive *after* +4 in later harmonisations — the 33-day WHO-report backfill observed this week is exactly that mechanism — and is included inside the +4 residual. The medRxiv back-calculation of 12 August and WHO's restatement that the outbreak began in February 2026 with cases misattributed to malaria and typhoid belong to that permanent-undercount question and are used here only as evidence about the surveillance system's misclassification propensity — **not** to set any fraction in this file.

---

## 8. Self-check

* Every fraction in `forecasts/future_underreporting/2026-09-15.csv` lies in (0, 1); no 0.000 or 1.000 appears.
* **36 rows + header**; 18 rows per country (1 + 4 + 4 per metric × 2 metrics); header matches the specification exactly.
* Coherence, DRC cases: 0.182 + 0.077 + 0.031 + 0.015 + 0.645 = **0.950** = `unreported_this_week` ✓; still chain 0.950 − 0.182 = 0.768, −0.077 = 0.691, −0.031 = 0.660, −0.015 = 0.645 ✓; non-increasing ✓.
* Coherence, DRC deaths: 0.231 + 0.130 + 0.059 + 0.029 + 0.498 = **0.947** ✓; still chain 0.947 → 0.716 → 0.586 → 0.527 → 0.498 ✓.
* Coherence, Uganda cases: 0.346 + 0.139 + 0.040 + 0.015 + 0.366 = **0.906** ✓; still chain 0.906 → 0.560 → 0.421 → 0.381 → 0.366 ✓.
* Coherence, Uganda deaths: 0.322 + 0.142 + 0.045 + 0.017 + 0.392 = **0.918** ✓; still chain 0.918 → 0.596 → 0.454 → 0.409 → 0.392 ✓ (analytic `R·tail + (1−R)` = 0.391, a 0.001 rounding gap).
* Ordering `lo90 ≤ lo50 ≤ median ≤ hi50 ≤ hi90` holds on all 36 rows.
* `still_unreported` is non-increasing in k at **every** quantile column for all four (country, metric) pairs, because those bands are read off internally coherent scenarios rather than assembled marginally.
* Every figure above traces to a file read in this run and listed in §1.
