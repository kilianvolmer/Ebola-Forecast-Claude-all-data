# Reporting-delay / backfill nowcast — 2026 Bundibugyo (BDBV) outbreak, DR Congo

**forecast_date:** 2026-09-29 (pipeline runtime contract)
**Information cutoff:** 2026-09-29T00:00:00Z — only material published at or before this is used.
**current reporting week (cohort assessed):** ISO/epi **week 39 = Mon 2026-09-21 → Sun 2026-09-27**, so `current_week_ending = 2026-09-27`.
**anchor_date:** **2026-09-26** — INSP SitRep **N°135**, reporting day 26 September 2026. `anchor` = **8 067 cumulative confirmed cases / 3 901 cumulative confirmed deaths**.
**Horizons:** +1 = 2026-10-04, +2 = 2026-10-11, +3 = 2026-10-18, +4 = 2026-10-25 (= `current_week_ending` + 7k, and the first four Sundays strictly after `forecast_date`).
**Country:** DRC only. Uganda rows are not carried this run (the task restricts the deliverable to `country = DRC`; Uganda enters only through the separate spillover forecast).

**Week arithmetic (re-derived by hand).** 2025-01-01 was a Wednesday and 2025 has 365 days, so **2026-01-01 is a Thursday** and ISO week 1 of 2026 = Mon 2025-12-29 → Sun 2026-01-04; week *n* opens on 2025-12-29 + 7(*n*−1). Days from 2025-12-29 to 2026-09-21: 3 (to 1 Jan) + 263 (1 Jan → 21 Sep, day-of-year 264 − 1) = **266 = 7 × 38**, so **week 39 opens Mon 2026-09-21 and closes Sun 2026-09-27**. 2026-09-29 is the Tuesday of week 40, so week 39 is the most recent reporting week; 2026-09-27 is also the latest Sunday on or before the forecast date. ✔

**Anchor geometry.** The newest INSP artefact in the repo is N°135 for **Saturday 26 September**; `report_history` ends at `date_report 2026-09-27 → 2026-09-26_INSP_report.pdf`, confirming the D+1 rhythm, and **no sitrep for Sunday 27 September exists anywhere in the repo** (grep for "reporting day of 27 September 2026" returns nothing). **The horizon-0 window therefore covers 6 of the cohort week's 7 days**, the same geometry as the four preceding runs, so the headline is directly comparable with them once the denominator change in §0 is applied.

---

## 0. What changed in the deliverable's definition this run (read this before comparing with the prior)

This run's specification fixes the **denominator as the cohort's cases/deaths that will eventually be reported as confirmed**; cases and deaths that are *never* reported are excluded and belong to the separate underreporting task. The in-repo priors (`forecasts/future_underreporting/2026-09-22.csv` and earlier) used the week's **TRUE** cases/deaths as the denominator: they multiplied the conditional delay weights *w* by an eventually-reported fraction **R** (0.37 for cases, 0.54 for deaths, taken from Africa CDC's "three times", Boum's 30–40 % and WHO's 2×–4×).

Mapping, so the two are comparable:

| | prior 2026-09-22 (TRUE denominator) | conditional equivalent | this run (conditional denominator) |
|---|---|---|---|
| cases `unreported_this_week` | 0.951 = 1 − 0.37 × 0.132 | 1 − 0.132 = **0.868** | **0.866** |
| deaths `unreported_this_week` | 0.945 = 1 − 0.54 × 0.101 | 1 − 0.101 = **0.899** | **0.907** |
| cases `still_unreported_+4` | 0.644 = 0.37 × 0.039 + 0.63 | 0.039 | **0.039** |
| deaths `still_unreported_+4` | 0.498 = 0.54 × 0.072 + 0.46 | 0.072 | **0.073** |

Two consequences. (i) On a like-for-like basis the **case** profile is essentially unchanged and the **death** profile is ~0.8 points *less* complete on time. (ii) Because **R has dropped out of the product entirely**, the intervals are much narrower than the prior's: they no longer carry the 0.23–0.51 detection-fraction band, only the genuine uncertainty in the *delay*. The prior's 90 % band on cases `unreported_this_week` was 0.903–0.980 on the TRUE denominator; the conditional band this run is **0.777–0.933**. The schema also changes from `median,lo50,hi50,lo90,hi90` to the full `lo90…hi90` ladder, and Uganda's 18 rows are dropped (18 rows total, not 36).

**Safety boundary.** Everything below is population-level surveillance aggregation: daily and weekly case/death counts, alert and validation volumes, numbers of samples analysed and positivity percentages, burial-alert and swab-coverage counts, contact-follow-up percentages, laboratory-network size and aggregate daily capacity. Where a repository source mixed these with operational biological, laboratory-method, specimen-handling or clinical-treatment detail, only the high-level epidemiological aggregate was taken and the operational portions were ignored; no such detail is reconstructed, restated or inferred anywhere in this file.

---

## 1. Sources actually read for this run

| File | What was used |
|---|---|
| `data/processed/DRC_numerical_data_daily.csv` | Daily national cumulative series **through 2026-09-26** (rows 122–129 = 19 Sep → 26 Sep). **Row 123 (2026-09-20) is now present at 7 733 / 3 732, closing week 38.** |
| `data/processed/DRC_numerical_data_daily_metadata.json` | GitHub series `latest_date 2026-09-21` = 7 773 / 3 759 / 1 935 / 839; `insp_fallback` for **2026-09-26** (SitRep **N°135**, `post_url .../sitrep-n135-mve-bdbv-26-09-2026/`) = 8 067 / 3 901; `insp_gap_fallbacks` newly carrying **2026-09-20 (N°129) = 7 733 / 3 732**, **2026-09-22 (N°131)**, **2026-09-23 (N°132)**, **2026-09-24 (N°133)**, **2026-09-25 (N°134)** and **2026-09-26 (N°135)**; `insp_parser_preferred_overrides` unchanged (8 and 25 August) |
| `data/spread-summaries/spread_summary.json` | **L923 DRC country record** — SitRep **N°129–N°135** narratives for reporting days 20 → 26 September with cumulative, 24-hour, provincial and community-vs-CTE death figures, plus **WHO external situation report 19, data as of 20 September 2026**; **L8–L913 `report_history`** (INSP files through `2026-09-26_INSP_report.pdf`; the AfroWHO series **2026-08-02, 08-16, 08-23, 09-06, then the out-of-order 2026-08-09, then 09-13, then 09-20**); L1846 Ituri; L2529 Mongbwalu; L3227 Rwampara; L3945 Bunia; L5645 North Kivu; L6203 Butembo; L6816 Katwa |
| `data/context-summaries/context_summary.json` | **L5391** contact follow-up day by day through **26 September**; **L4447** harmonisation / revision / unallocated-deaths history; **L6145** point-of-entry reporting completeness 20–23 September; **L8160** laboratory network, capacity and provincial positivity 20–26 September; **L10370** screening refusals at Ituri points of control (25 Sep); **L10503** epidemic-curve / onset-date completeness; **L24332** Haut-Uélé reporting weakness (26 Sep); L577 frontline-provider infections in Tshopo; L26722 (SEA-reporting awareness — read and judged irrelevant to case reporting delay); L30674 contacts-under-follow-up denominators |
| `data/npi-summaries/npi_summary.json` | **L793** alerts, 24-h verification, validation, investigation and transfers for reporting days **21 → 26 September**; **L2603** Ituri safe-burial pillar 21–24 September and the WHO week-to-20-September burial-coverage figures; **L3381** provincial laboratory throughput and positivity **21 → 26 September** (all six days present); **L13466** North Kivu safe-burial pillar 22–26 September and the 24 September Beni incident; L9736 Ituri community alerts and community-incident reporting completeness; L14901 North Kivu community-alert notification rates; L17085 burial-team escorting |
| `data/web_research/effectiveness_summary.json` | **L436** contact-follow-up commentary and the **Al Jazeera 25 September** contacts-listed figure; **L3534** the Damas health-zone full response suspension from 13 September with resumption made conditional and **no resumption recorded**; **L4270** the two-speed national/North-Kivu framing to 28 September and Radio Okapi's 27 September ministry statement; L1571 Africa CDC's 50 health-worker deaths (28 September); L4485 vaccination campaign scale |
| `data/web_research/other_findings_summary.json` | **L325** the detection-multiplier record, **explicitly unchanged**: Africa CDC "three times" (2 September), WHO "two to four times", and "No outlet in this round narrows the estimate further". Not used numerically this run (R has dropped out of the denominator) |
| `data/web_research/acceptance_summary.json` | **L3780** the 24 September fatal clash at the Beni burial; L3807 the 23 September Beni community engagement on burials and post-mortem sampling; L3856 the Mambasa school death; L3887 Rwampara's reported improvement; L3147 Katwa discharges |
| `data/web_research/flexible_summary.json` | **L153** — the Pathoplexus/LAPIS record is **unchanged since the 15 September query** (905 entries, DRC 847). Corroboration of pipeline length only; **not used to set any number** |
| `data/processed/README_bdbv2026_mobility_data.md` + `data/raw/bdbv2026_mobility_data/` | Manifest `checked_at 2026-07-27T00:18:32Z`, **unchanged for a tenth run**; review date 2026-09-17; the snapshot carries **no reporting-timeliness signal** and is used only as background on why delay is long in border health zones. **Never used to quantify delay.** |
| `reasoning/2026-09-22_future-underreporting.md`, `forecasts/future_underreporting/2026-09-22.csv` | Prior companion (no `prior_forecasts/` mount this run); read as a prior, calibrated against in §6 and revised |

**Data-integrity notes that matter for the arithmetic.**
1. **The numerical and narrative layers agree exactly on every overlapping day.** CSV rows 2026-09-21 → 2026-09-26 are 7 773/3 759, 7 820/3 779, 7 890/3 799, 7 946/3 833, 7 989/3 852, 8 067/3 901; the N°130–N°135 narratives in `spread_summary.json` L923 give the identical cumulative pairs. Unlike last run, the numerical layer is **not** behind the narrative layer: both end at 26 September.
2. **WHO and INSP reconcile to the unit, for a third consecutive week.** WHO external situation report **19** (data as of **20 September**) gives **7 733 confirmed cases and 3 732 confirmed deaths**, identical to the INSP daily series for 20 September, and states "a further **475** confirmed cases and **222** confirmed deaths since external situation report 18" — exactly 7 733 − 7 258 ✓ and 3 732 − 3 510 ✓.
3. **Residual scraper gaps.** CSV rows for 20, 23, 24, 25 and 26 September carry blanks for some of `recovered` / `in isolation`, matching the `missing_columns` lists in the metadata. Neither affects the confirmed-case or confirmed-death series used here.

---

## 2. Truncation evidence

### 2.1 The missing Sunday, measured for a fifth time

Sunday **20 September** is now present in the processed series (row 123) and in the metadata as an `insp_gap_fallbacks` entry (SitRep **N°129**) at **+61 cases / +33 deaths**. That is the **fifth consecutive Sunday** shown to be *delay, not loss* (23 Aug, 30 Aug, 6 Sep, 13 Sep, 20 Sep). Updated Sunday table:

| Sunday | Δ cases | Δ deaths | 6-day mean cases | 6-day mean deaths | Sunday ratio (cases) | (deaths) | Sunday share of week (cases) | (deaths) |
|---|---|---|---|---|---|---|---|---|
| 23 Aug | +70 | +38 | (563−70)/6 = 82.17 | (302−38)/6 = 44.00 | 0.852 | 0.864 | 70/563 = 12.43 % | 38/302 = 12.58 % |
| 30 Aug | +59 | +39 | (516−59)/6 = 76.17 | (270−39)/6 = 38.50 | 0.775 | 1.013 | 59/516 = 11.43 % | 39/270 = 14.44 % |
| 6 Sep | +82 | +51 | (586−82)/6 = 84.00 | (276−51)/6 = 37.50 | 0.976 | 1.360 | 82/586 = 13.99 % | 51/276 = 18.48 % |
| 13 Sep | +58 | +35 | (572−58)/6 = 85.67 | (284−35)/6 = 41.50 | 0.677 | 0.843 | 58/572 = 10.14 % | 35/284 = 12.32 % |
| **20 Sep (N°129)** | **+61** | **+33** | (475−61)/6 = 69.00 | (222−33)/6 = 31.50 | **0.884** | **1.048** | 61/475 = 12.84 % | 33/222 = 14.86 % |

Means over five observations: **case ratio 4.164/5 = 0.8328**, **death ratio 5.128/5 = 1.0256**; Sunday share **12.166 % of cases, 14.536 % of deaths**. **The anchor therefore holds ≈ 87.8 % of the cohort week's report-date case flow and ≈ 85.5 % of its death flow** before any onset-lag consideration. This is a directly measured, in-repo right-truncation of the *reported* layer.

### 2.2 Week-39 day-by-day increments (the cohort week, 6 of 7 days)

SitReps N°130–N°135 (`spread_summary.json` L923), cross-checked against CSV rows 124–129:

| Reporting day | Cum. cases | Δ cases | Cum. deaths | Δ deaths | Community / CTE deaths | Provincial confirmations |
|---|---|---|---|---|---|---|
| Mon 21 Sep (N°130) | 7 773 | +40 | 3 759 | +27 | 14 / 13 | Ituri 19, NK 13, HU 5, Tshopo 3 |
| Tue 22 Sep (N°131) | 7 820 | +47 | 3 779 | +20 | 13 / 7 | Ituri 35, NK 11, Sud Ubangi 1 |
| Wed 23 Sep (N°132) | 7 890 | +70 | 3 799 | +20 | 11 / 9 | Ituri 31, NK 31, HU 6, BU 1, Tshopo 1 |
| Thu 24 Sep (N°133) | 7 946 | +56 | 3 833 | +34 | 23 / 11 | Ituri 35, NK 17, HU 3, BU 1 |
| Fri 25 Sep (N°134) | 7 989 | +43 | 3 852 | +19 | 10 / 9 | Ituri 31, NK 9, HU 3 |
| Sat 26 Sep (N°135) | 8 067 | **+78** | 3 901 | **+49** | **34 / 15** | Ituri 57, NK 17, HU 3, BU 1 |

Sums: 40+47+70+56+43+78 = **334** = 8 067 − 7 733 ✓. 27+20+20+34+19+49 = **169** = 3 901 − 3 732 ✓. Community + CTE reconciles every day (14+13=27, 13+7=20, 11+9=20, 23+11=34, 10+9=19, 34+15=49 ✓; community 105, CTE 64, 105+64 = 169 ✓). Provincial confirmations sum exactly to the national daily figure on **all six days** (19+13+5+3 = 40 ✓; 35+11+1 = 47 ✓; 31+31+6+1+1 = 70 ✓; 35+17+3+1 = 56 ✓; 31+9+3 = 43 ✓; 57+17+3+1 = 78 ✓).

**Level and projection.** Week-39 six-day mean = 334/6 = **55.67 cases/day** against week 38's comparable 414/6 = 69.00 (**−19.3 %**) and its full-week 475/7 = 67.86 (**−18.0 %**). Deaths 169/6 = **28.17/day** against 31.50 (**−10.6 %**) and 31.71 (**−11.2 %**). Applying the measured five-Sunday ratios: projected **Sunday 27 Sep ≈ 0.8328 × 55.67 = 46 cases** and **1.0256 × 28.17 = 29 deaths**, hence a **projected full week-39 report-date increment ≈ 380 cases / 198 deaths** — cases **−20.0 %** on week 38 (475), deaths **−10.8 %** (222). *(This projection is used only for the implied-count context in §5; it does not enter the fractions.)*

*Calibration of the projection method.* Last run projected week 38 at **471 / 221** from a 6/7 anchor; the realised full week is **475 / 222**, an under-shoot of **0.8 %** on cases and **0.5 %** on deaths — the most accurate of the five projections made so far (previous errors: −2.4 %/−6.2 %, +2.8 %/+3.5 %). Adding the fifth Sunday raised the case ratio 0.820 → 0.8328 and the death ratio 1.020 → 1.0256.

### 2.3 Named week-39 items still missing or unreconciled

* **The end of the cohort week is the noisiest part of it.** Saturday 26 September carries **+78 cases and +49 deaths, of which 34 are community deaths** — the largest single-day community-death count in the stretch read here, on an anchor day. Positivity on that day jumped back to **18.5 %** from 9.1 % the day before. A large, lumpy anchor day makes the horizon-0 count itself less representative of the week.
* **The unallocated Ituri treatment-centre death pool has no published reading since 408 on 8 September** (`context_summary.json` L4447 runs 84 → 98 → 130 → 187 → 206 → 223 → 233 → 280 → 314 → 329 → 339 → 345 → 354 → 361 → 366 → 387 → **408**, then stops). **Eighteen days dark**, for a pool that was growing at **+21/day** at its last reading and that is counted in the national death total while attributable to no health zone.
* **A full response stoppage now spans two cohort weeks.** Radio Okapi (14 September, `effectiveness_summary.json` L3534) reports doctors, nurses, hygienists and community health workers in **Damas health zone (Djugu, Ituri)** suspending Ebola response activities from **Monday 13 September** — explicitly including **patient care, contact tracing, safe and dignified burials and prevention awareness work** — over three months of unpaid risk bonuses and PPE supply, resumption made conditional. **No resumption is recorded anywhere in the repo.**
* **Point-of-entry reporting completeness fell.** National completeness went **95.2 % (100/105) on 20 September → 88.6 % (93/105) on 21 September → 88.7 % (94/106) on 22 September**, against 92–96 % through week 38, with **Tshopo collapsing from 100 % (18/18) to 44.4 % (8/18)** (`context_summary.json` L6145). Bas-Uélé had only **16 of 41 point-of-control sites activated (39 %)** and none of its 11 points of entry reinforced on 22 September, and INSP recorded a **weak completeness of alert entry in the DHIS2 Tracker in Ituri** the same day.
* **Community-level alert completeness is low in both transmission poles.** North Kivu community actors notified **139 of 450 expected alerts (30.9 %) on 21 September**, 214/450 (47.6 %) on 23 September and 189/450 (42.0 %) on 24 September (`npi_summary.json` L14901). Ituri community-incident reporting completeness stood at **32.1 % (9 of 28 health zones) on 26 September** (`npi_summary.json` L9736).
* **Contact follow-up fell on every day of the week and the epicentre is now the weakest province.** See §3.3.
* **A safe-burial team was attacked at Beni on 24 September** (warning shots, a stoned vehicle, one death among the population, injuries among security agents), directly causing **four swab failures at Beni on 25 September** (`npi_summary.json` L13466, L17085; `acceptance_summary.json` L3780).
* **The epidemic curve's documentation is now eight weeks stale.** The last published figure remains that of 3 August: the curve rested on **3 066** confirmed cases with vital status and date of symptom onset against a cumulative of 3 874 → onset-date coverage **79.1 %**, "the most recent period of the curve … explicitly flagged as potentially incomplete" (`context_summary.json` L4447). A case that never receives an onset date never joins any onset week; that structural loss sits in the never-reported question, not in the recoverable part measured here.

### 2.4 The weekly report layer: one channel delivering, one still missing

In `report_history` the AfroWHO series now runs `2026-08-02, 08-16, 08-23, 09-06,` then the out-of-order **`2026-08-09`**, then `09-13`, then **`09-20`**.
* **Delivering:** the weekly report for the *previous* cohort week (report 19, data as of 20 September) is present **in sequence** and reconciles to the unit with the daily series. That is the **second consecutive week** in which the authoritative weekly layer for the preceding cohort week arrived inside the +1 window.
* **Still missing:** **no AfroWHO item dated 2026-08-30 exists at all**, even though report 17 quotes its cumulative totals (6 100 / 2 950) — **30 days** after its data date at the cutoff. And the 2026-08-09 item entered the repository between the 09-06 and 09-13 items, i.e. **9 August → ≈ 11 September = 33 days ≈ 4.7 weeks**, longer than the entire forecast horizon.
Both facts are used in §4 to size the lump shift and to keep the beyond-+4 tail non-trivial.

---

## 3. Arithmetic — how big and how fast is the delayed stream?

### 3.1 Weekly report-date increments (weeks end Sunday; INSP sitrep values by reporting day)

| Epi week | Dates | Cum. cases at week end | Δ cases | Cum. deaths | Δ deaths |
|---|---|---|---|---|---|
| 30 | 20–26 Jul | 3 262 | 839 | 1 437 | 470 |
| 31 | 27 Jul–2 Aug | 3 802 | 540 | 1 707 | 270 |
| 32 | 3–9 Aug | 4 381 | 579 | 2 011 | 304 |
| 33 | 10–16 Aug | 5 021 | 640 | 2 378 | 367 |
| 34 | 17–23 Aug | 5 584 | 563 | 2 680 | 302 |
| 35 | 24–30 Aug | 6 100 | 516 | 2 950 | 270 |
| 36 | 31 Aug–6 Sep | 6 686 | 586 | 3 226 | 276 |
| 37 | 7–13 Sep | 7 258 | 572 | 3 510 | 284 |
| 38 | 14–20 Sep | **7 733** | **475 (complete — closed this run)** | **3 732** | **222 (complete)** |
| **39** | **21–27 Sep** | **8 067 (as of Sat 26 Sep)** | **334 in 6 of 7 days** | **3 901** | **169 in 6 of 7 days** |

### 3.2 Batch / retrospective component: a tenth consecutive week with essentially none

Scanning `context_summary.json` L4447 day by day for 21–26 September, **no retrospective case or death reallocation is recorded at all** — no provincial database integration, no harmonised-database footnote of the 22 July kind, no reallocation event. The only reconciliation-adjacent item is the frozen unallocated Ituri pool.

Updated weeks 30–39 identified batch share:
cases (272 − 4 + 0 − 1 + 2 + 0 + 0 + 0 + 0 + 0) / (839+540+579+640+563+516+586+572+475+334)
= **269 / 5 644 = 4.766 %**
deaths (174 + 31 − 2 + 3 + 0 + 0 + 0 + 0 + 0 + 0) / (470+270+304+367+302+270+276+284+222+169)
= **206 / 2 934 = 7.021 %**
**Ratio deaths : cases = 7.021 / 4.766 = 1.473** (1.471 last run, 1.459 before that, 1.450 before that). Deaths still backfill about **1.47×** as much as cases — the stable anchor for keeping more of the death mass at +2/+3/+4.

**The harmonisation lump is now ten weeks overdue.** The three large events fell on 16 June, the period to 5 July and 22 July (+272 cases / +174 deaths from integration of the harmonised Ituri and North Kivu databases) — intervals of 19 and 17 days. **22 July + 66 days = 26 September**, and nothing has landed. Meanwhile the visible unreconciled pool has been dark for 18 days. A pool counted in the national death total but attributable to no health zone, whose current size is unknown, is exactly the mechanism that produces a late lump.

### 3.3 Onset → national-report lag, stage by stage, for week 39

**Front end (alert → verification → validation → investigation → transfer), `npi_summary.json` L793.**

| Reporting day | Alerts | Verified within 24 h | Validated as suspected | Investigated | Transferred |
|---|---|---|---|---|---|
| 21 Sep | 1 898 | 1 872 (**98.6 %**) | 359 | 355 | n/r |
| 22 Sep | 2 806 | 2 687 (**95.8 %**) | 449 | 427 (95.1 %) | 195 |
| 23 Sep | 2 173 | 2 133 (**98.2 %**) | 353 | 342 (96.9 %) | 165 |
| 24 Sep | 1 877 | 1 851 (**98.6 %**) | 300 | 290 (96.7 %) | 175 |
| 25 Sep | 1 924 | 1 892 (**98.3 %**) | 321 | 315 (98.1 %) | 170 |
| 26 Sep | 2 340 | 2 084 (**89.1 %**) | 355 | 338 (95.2 %) | 172 |

* **Alert volume** = 1 898+2 806+2 173+1 877+1 924+2 340 = **13 018 over six days = 2 169.7/day**, against week 38's 13 904/6 = 2 317.3 — **−6.4 %**, a slightly narrower front-end net.
* **24-h verification: pooled 12 519/13 018 = 96.17 %** against week 38's pooled **82.99 %** — **+13.2 points**. This is the single largest front-end improvement measured anywhere in this series, and it is broad-based (five of six days ≥ 95.8 %), not a one-day artefact.
* **Validated as suspected** = 359+449+353+300+321+355 = **2 137 = 356.2/day**, against week 38's ex-dump 408.0/day (**−12.7 %**); validated share of alerts **2 137/13 018 = 16.42 %** against 18.4 % ex-dump — **−2.0 points**.
* **Investigation of validated suspects** = 2 067/2 137 = **96.7 %**, against ~100 % in week 38 — **−3.3 points**.
* **Transfers** (22–26 Sep, the five days with a figure) = 877 of 1 712 investigated = **51.2 %**, against week 38's ex-dump 46.9 % — **+4.3 points**.
* **The 17 September validation dump did not recur.** Week 39's highest validation day is 449 against a mean of 356; nothing resembling the 1 329 of 17 September. The dump was a one-off queue clearance, not a new operating mode.

**Middle (sample → result), `npi_summary.json` L3381 and `context_summary.json` L8160.** All six days have provincial laboratory lines.
21 Sep Ituri 172 → 19 (11.0 %), NK 180 → 13 (7.2 %), HU/Isiro 27 → 5 (18.5 %), Tshopo 4 → 3 (75 %), BU 1 → 0 ⇒ **384 / 40**;
22 Sep ⇒ **328 / 47** (14.3 %); 23 Sep Ituri 257 → 31 (12.1 %), NK 162 → 31 (19.1 %), HU 26 → 6 (23.1 %), Tshopo 4 → 1, BU 4 → 1 ⇒ **453 / 70** (15.5 %); 24 Sep ⇒ **446 / 56** (12.6 %); 25 Sep ⇒ **474 / 43** (9.1 %); 26 Sep Ituri 212 → 57 (26.9 %), NK 179 → 17 (9.5 %), HU 9 → 3, BU 15 → 1, Tshopo 7 → 0 ⇒ **422 / 78** (18.5 %).
* Six-day totals: 384+328+453+446+474+422 = **2 507 samples**, positives 40+47+70+56+43+78 = **334** ⇒ **417.8 samples/day at 334/2 507 = 13.32 % positivity**.
* **This is the single most important stage change of the week, and it exactly reverses last week's.** Week 38 ran at 2 247 samples / 414 positives = **374.5/day at 18.43 %**. Week 39 is **+11.6 % on throughput with positivity down 5.11 points**. More specimens taken per case found, at a lower hit rate, is the signature of a **widening** net — the opposite of the contraction that dominated last run's read.
* **Specimens per validated suspected case rose 0.92 → 1.17** (2 507/2 137 against week 38's ex-dump 1 870/2 040 = 0.92), i.e. the validation→sampling queue cleared.
* **Capacity is not the constraint, and it grew.** WHO (data as of 20 September, `context_summary.json` L8160) records the network grown from two laboratories at outbreak onset to **26 active laboratories** with a reported combined capacity of **more than 4 700 samples a day**, against **19 laboratories / more than 3 000 a day** on 24 August. Week-39 national throughput of 417.8/day is **≈ 8.9 % of that capacity**. WHO simultaneously lists **"improved turnaround-time data capture, specimen management and partner reporting"** among the priorities for consolidating the network — i.e. turnaround time itself is still not being captured as a metric.
* **Provincial positives sum exactly to the day's national confirmations on all six days** (40, 47, 70, 56, 43, 78). **The result → national-sitrep step therefore has no measurable lag for provinces that transmit**; the delay is entirely upstream, and in the province that does not transmit alerts (South Kivu, "six reporting provinces" on every day of the week).

**Contacts (`context_summary.json` L5391, L30674).** National daily follow-up: **84.5 %** (21 Sep, 26 707/31 612), **78.3 %** (22 Sep, 25 652/32 745), **83.4 %** (23 Sep, 26 980/32 342), **79.2 %** (24 Sep, 23 392/29 542), **77.8 %** (25 Sep, 23 364/30 018), **74.7 %** (26 Sep, 23 187/31 034).
* Week-39 mean = (84.5+78.3+83.4+79.2+77.8+74.7)/6 = 477.9/6 = **79.65 %**, against week 38's **86.53 %** — **a 6.9-point deterioration**, and INSP states on **every single day** that *no province followed up all of its contacts*.
* **The epicentre is now the weakest province in the country**: Ituri 75.7 % (25 Sep) and 73.2 % (26 Sep). Tshopo collapsed to 34.8 % on 24 September. Sud Ubangi, by contrast, ran 65.5–94.9 % — its channel is now live, unlike week 38 when it transmitted no alert data at all.
* Denominator: (31 612+32 745+32 342+29 542+30 018+31 034)/6 = 187 293/6 = **31 215.5**, against week 38's 32 087.7 — **−2.7 %** — while confirmations fell 19.3 %. Contacts listed per daily confirmed case rose 465 → **561** (+21 %).
* WHO for 14–20 September: workload **+22.4 %** (26 373 → 32 292 average contacts requiring daily follow-up), average performance broadly stable at **85.8 %**, still below the ≥95 % target, with the gaps concentrated in **Ituri (79.9 %) and North Kivu (83.3 %)** — "operationally important given the province's large contact burden and increasing transmission".
* Al Jazeera (25 September, `effectiveness_summary.json` L436) reports that the contacts *expected* from confirmed cases should number roughly **420 000** against about **30 000 listed** (~7 %). The repo itself notes this "is a statement about contacts ever identified rather than about follow-up of those listed". It bears on the **never-reported** question, not on backfill of the eventually-reported cohort, and is **not** used numerically here.

**Death ascertainment.**
* **Community-death share of confirmed deaths: week 39 = 105/169 = 60.4 %… recomputed 105/169 = 62.1 %**, against week 38's six-day 114/189 = 60.3 % and full-week 136/222 = 61.3 %. The share **ticked back up**; the intra-CTE share (the fastest, same-day-attributable lane) fell to 64/169 = **37.9 %** from 39.7 %.
* **Ituri post-mortem swab coverage of death alerts rose slightly.** 21 Sep 98 alerts (4 carried over), 76 of 94 burials (80.9 %), **68 swabbed**; 22 Sep 104 alerts (8 carried over), 76 burials (73.1 %), **71 swabbed**, **19 (18.3 %) not swabbed** at Fataki and Mandima for lack of inputs and teams and elsewhere for family refusals; 23 Sep 91 alerts (9 carried over), 55 burials (60.4 %), **66 swabbed**, **25 swab failures**, 11 carried over; 24 Sep 72 alerts (11 carried over), 54 burials (75.0 %), **52 swabbed**, 9 swab failures. Over the four days with both figures: **257 swabbed of 365 death alerts = 70.4 %**, against week 38's 251/365 = **68.8 %** — **+1.6 points**.
* **But the Ituri body queue grew monotonically through the week: 4 → 8 → 9 → 11 carried over**, against a single 9-body carry-over in week 38.
* **North Kivu swab coverage stays very high**: 54/54 without failure on 22 September (on 54 new alerts *plus 23 carried over* — the largest single-province queue recorded), 50 swabbed of 54 alerts on 25 September with **4 swab failures at Beni following the 24 September cemetery attack**, and 39 swabbed of 40 alerts on 26 September (87.5 % burial rate) with one failure at Katwa for community resistance.
* **WHO for the week to 20 September**: **1 176 safe and dignified burials following 1 359 death alerts = 86.5 % coverage**; **176 death alerts did not result in a safe and dignified burial**; **8 burials were conducted more than 24 hours after notification**; failure rates reached **53.7 % in Fataki**.
* **Bodies still passing unsampled.** The single alert at Ituri's **Kasenyi point of entry (Tchomia) on 23 September** — a body in transit from Kampala to a Bunia morgue — was validated and buried but **not swabbed**, so 0 % of that day's intercepted bodies were swabbed.
* **Pulling the other way:** the unallocated Ituri treatment-centre death pool unread for 18 days; a sixth consecutive week with zero identified retrospective death movement.

**Structural notes.**
* **The geographic frontier stopped widening.** No new health zone was affected on any of the six anchor days; the country held at **63 of 167 affected health zones (37.7 %)** throughout week 39 (a 63rd, Dungu, had been added on 18 September). **8 health zones had reported no confirmed case for ≥42 days** and 55 remained active in five provinces (21 September). This is the first cohort week since early September without a new zone with no surveillance history of its own.
* WHO report 19 puts the national 21-day change (31 Aug – 20 Sep) at **1 633 cases, −5.0 %**, with **Ituri −25.8 %** and **Haut-Uélé −18.3 %** against **Nord-Kivu +72.7 %** and Tshopo 10 → 20; **49 of the 63 affected health zones (77.8 %) reported at least one new confirmed case** in that period and 14 (22.2 %) none. The fall is therefore a redistribution as much as a decline — relevant to the implied counts in §5, not to the fractions.

**Direct measured onset→report intervals anywhere in the repo:** Uganda's last case — symptoms 15 June, entered Uganda 19 June, isolated 20 June, reported 21 June = **6 days** (a border detection with sub-24-hour turnaround). The DRC-side quantification remains the back-calculation of the outbreak's origin (transmission onset 19 April against a WHO alert on 5 May = 16 days; laboratory confirmation 14 May = 25 days). Used only as corroboration that the pipeline is long, and as the outer bracket on the median.

### 3.4 What the permitted evidence does NOT let me assess

* **No line-level onset-date data exist in the repo**, and the last published onset-date completeness figure is **3 August** (3 066 of 3 874 confirmed cases with vital status and onset date = 79.1 %). The onset→report distribution below is therefore **inferred from pipeline stages, not measured**.
* **No test turnaround-time distribution is published.** WHO itself lists "improved turnaround-time data capture" as a priority as of 20 September, i.e. the metric is not yet captured. I can bound the laboratory stage only by throughput, positivity and the fact that provincial positives equal national confirmations same-day.
* **No revision history of past weekly increments exists in the repo.** The daily cumulative series is not restated, so I cannot directly measure how much a given *occurrence* week's count grew after the fact. The narrative reconciliation events (§3.2) are the only observable proxy, and they are a lower bound on true revision.
* **No breakdown of confirmations by occurrence week** is published, so report-date increments are the only weekly quantity available and the occurrence-week cohort size must be inferred (§5).
* **The unallocated Ituri death pool's current size is unknown** (dark since 8 September), so the largest identified candidate for a late death lump cannot be sized.
* **Sud Ubangi's and South Kivu's channels** cannot be assessed for delay: South Kivu transmits no alert data at all and appears in no case table; Sud Ubangi's contact channel only came live this week.

---

## 4. The delay distribution actually used

**Construction.** Onsets are taken uniform over the 7 days of week 39 (Mon 21 Sep = day 1 … Sun 27 Sep = day 7). A case with onset on day *d* occurs on 20 Sep + *d*. It appears in the horizon-0 report iff its onset→national-report lag *L* ≤ (**26 Sep** − onset) = **6 − d**, i.e. windows 5, 4, 3, 2, 1, 0 and **−1 (day 7 contributes nothing)**. Cumulative capture by the end of horizon week +k (cut-off **27 Sep** + 7k) uses the window **7k + 7 − d**. All weights below are **conditional on the case/death ever being reported as confirmed**.

### 4.1 Case lane — net stage arithmetic, week 38 → week 39

| Stage change, measured | Effect on the case median |
|---|---|
| **Laboratory throughput +11.6 %** (374.5 → 417.8 samples/day) at **positivity −5.11 points** (18.43 % → 13.32 %) — more specimens taken per case found | **−0.14 d** |
| **Specimens per validated suspected case 0.92 → 1.17** — the validation→sampling queue cleared | **−0.09 d** |
| **24-h alert verification pooled 82.99 % → 96.17 %** (+13.2 pts), broad-based across five of six days | **−0.16 d** |
| Laboratory network **19 labs / >3 000 per day → 26 labs / >4 700 per day**; throughput 8.9 % of capacity | **−0.03 d** |
| Transfers of investigated suspects **46.9 % → 51.2 %** | **−0.02 d** |
| **No new health zone all week** (63/167 held); Sud Ubangi's contact channel now live; 8 zones at ≥42 days | **−0.04 d** |
| Alert volume **−6.4 %** and validated share of alerts **18.4 % → 16.4 %** — a slightly narrower front-end net | **+0.05 d** |
| Investigation of validated suspects **100 % → 96.7 %** | **+0.03 d** |
| **Contact follow-up 86.53 % → 79.65 %** (−6.9 pts), Ituri now the weakest province (73.2–75.7 %), "no province followed up all of its contacts" on all six days | **+0.18 d** |
| National PoE reporting completeness **92–96 % → 88.6–88.7 %**; Tshopo 100 % → 44.4 % | **+0.05 d** |
| Ituri community-incident reporting completeness **32.1 % (9/28)**; NK community alerts **30.9–47.6 %** of expected | **+0.05 d** |
| **Damas fully suspended for a second consecutive week**; Beni burial-team attack (24 Sep) | **+0.05 d** |
| **No validation dump this week** (the 17 Sep clearance of ~2.3 weeks of queue did not recur) | **+0.04 d** |
| **Net** | **−0.03 d** |

Sum: negatives −0.14−0.09−0.16−0.03−0.02−0.04 = **−0.48**; positives +0.05+0.03+0.18+0.05+0.05+0.05+0.04 = **+0.45**. **Net −0.03 d.**
*Judgement stated:* the stages that most directly set **time to confirmation** (24-h verification, specimen throughput with capacity headroom) improved sharply; the stage that deteriorated (contact follow-up) governs primarily **which** cases are found and only secondarily **how fast**, so it is weighted below its raw size. That is the main judgement call in this table, and it is the reason the net is slightly negative rather than slightly positive.

**Case CDF** (median **6.86 d**, last run 6.88 d): F(0)=0.013, F(1)=0.043, F(2)=0.098, F(3)=0.174, F(4)=0.261, F(5)=0.349, F(6)=0.434, F(7)=0.511, F(8)=0.580, F(9)=0.639, F(10)=0.688, F(11)=0.729, F(12)=0.764, F(13)=0.793, F(14)=0.817, F(21)=0.906, F(28)=0.952, F(35)=0.974 (linear interpolation between anchors).
Median check: 0.5 lies between F(6)=0.434 and F(7)=0.511 → 6 + 0.066/0.077 = **6.86 d** ✓.

* **horizon 0** = (1/7)[F(5)+F(4)+F(3)+F(2)+F(1)+F(0)+0] = (1/7)(0.349+0.261+0.174+0.098+0.043+0.013) = 0.938/7 = **0.134000**
* cum by +1 = (1/7)[F(13)+…+F(7)] = (1/7)(0.793+0.764+0.729+0.688+0.639+0.580+0.511) = 4.704/7 = **0.672000** → incremental +1 = **0.538000**
* cum by +2 = (1/7)[F(20)…F(14)] = (1/7)(0.8933+0.8806+0.8679+0.8551+0.8424+0.8297+0.817) = 5.9860/7 = **0.855143** → incremental +2 = **0.183143**
* cum by +3 = (1/7)[F(27)…F(21)] = (1/7)(0.9454+0.9389+0.9323+0.9257+0.9191+0.9126+0.906) = 6.4800/7 = **0.925714** → incremental +3 = **0.070571**
* cum by +4 = (1/7)[F(34)…F(28)] = (1/7)(0.9709+0.9677+0.9646+0.9614+0.9583+0.9551+0.952) = 6.7300/7 = **0.961429** → incremental +4 = **0.035715**; **beyond +4 = 0.038571**

**Calendar effect isolated.** With a 7-of-7-day anchor the horizon-0 share would be (1/7)[F(6)+F(5)+…+F(0)] = (0.938+0.434)/7 = 1.372/7 = **0.196000**. **The missing seventh reporting day is worth −0.0620 of on-time capture** — again by far the largest single component of the headline level, and identical in magnitude to last run because the anchor geometry is unchanged.

**Lump shift.** I move **0.038** out of +1 into the later horizons: +2 (+0.021), +3 (+0.011), +4 (+0.006). Slightly *less* than last run's 0.042.
*For a larger shift:* a tenth consecutive week with zero identified batch movement; the harmonisation lump 66 days overdue; the unallocated Ituri death pool dark for 18 days; the **still-absent 2026-08-30 weekly report** (30 days) and the confirmed **33-day** 2026-08-09 backfill; Damas suspended for a second week; PoE and community-incident completeness down.
*Against:* the **WHO weekly layer for week 38 (report 19, data as of 20 September) arrived in sequence and reconciled to the unit** — the second consecutive on-time weekly delivery; **24-h verification at 96.2 %**; throughput up at falling positivity; no new health zone; Sud Ubangi's channel live.

**Cases (DRC): w = (0.134, 0.500, 0.204, 0.082, 0.042), beyond +4 = 0.039**
(unrounded 0.134000, 0.500000, 0.204143, 0.081571, 0.041715, 0.038571; Σ = 1.000000 ✓)

### 4.2 Death lane — net stage arithmetic, week 38 → week 39

| Stage change, measured | Effect on the death median |
|---|---|
| Community-death share **60.3 % → 62.1 %**; intra-CTE share **39.7 % → 37.9 %** — more deaths needing post-mortem confirmation rather than same-day intra-CTE attribution | **+0.06 d** |
| **26 September alone: 34 of 49 deaths (69.4 %) community-confirmed** — the largest single-day community-death count in the stretch, landing on the anchor day | **+0.04 d** |
| Ituri post-mortem swab coverage of death alerts **68.8 % → 70.4 %** | **−0.08 d** |
| **Ituri body carry-over queue grew monotonically 4 → 8 → 9 → 11** (week 38: a single 9-body carry-over) | **+0.07 d** |
| Ituri swab failures **19 (18.3 %) on 22 Sep and 25 on 23 Sep**, for lack of inputs and teams at Fataki/Mandima and family refusals | **+0.06 d** |
| North Kivu swab coverage ~93–100 % (54/54 without failure 22 Sep; 39/40 on 26 Sep) but a **23-body carry-over on 22 Sep** | **−0.02 d** |
| WHO week to 20 Sep: **86.5 % burial coverage, 176 death alerts without a safe burial, 8 burials >24 h after notification, Fataki failing 53.7 %** | **+0.03 d** |
| **Safe-burial team attacked at Beni on 24 September**; 4 consequent swab failures at Beni on 25 Sep; Katwa refusal 26 Sep | **+0.05 d** |
| **Kasenyi (Tchomia) body validated and buried unswabbed, 23 Sep** — 0 % of that day's intercepted bodies swabbed | **+0.02 d** |
| **Unallocated Ituri treatment-centre deaths unobserved for 18 days** (last 408 on 8 September, then growing at +21/day) | **+0.12 d** |
| Zero identified retrospective death movement for a sixth consecutive week | **+0.05 d** |
| 24-h alert verification **83.0 % → 96.2 %**; laboratory throughput **+11.6 %** at positivity **−5.1 points** (shared front end) | **−0.18 d** |
| **Net** | **+0.22 d** |

Sum: positives 0.06+0.04+0.07+0.06+0.03+0.05+0.02+0.12+0.05 = **+0.50**; negatives −0.08−0.02−0.18 = **−0.28**. **Net +0.22 d.**

**Death CDF** (median **8.67 d**, last run 8.44 d): F(0)=0.012, F(1)=0.032, F(2)=0.064, F(3)=0.114, F(4)=0.179, F(5)=0.251, F(6)=0.325, F(7)=0.395, F(8)=0.460, F(9)=0.520, F(10)=0.574, F(11)=0.619, F(12)=0.659, F(13)=0.695, F(14)=0.726, F(21)=0.852, F(28)=0.913, F(35)=0.945.
Median check: 0.5 lies between F(8)=0.460 and F(9)=0.520 → 8 + 0.040/0.060 = **8.67 d** ✓.

* horizon 0 = (1/7)(0.251+0.179+0.114+0.064+0.032+0.012) = 0.652/7 = **0.093143**
* cum +1 = (1/7)(0.695+0.659+0.619+0.574+0.520+0.460+0.395) = 3.922/7 = **0.560286** → incremental **0.467143**
* cum +2 = (1/7)(0.834+0.816+0.798+0.780+0.762+0.744+0.726) = 5.460/7 = **0.780000** → incremental **0.219714**
* cum +3 = (1/7)(0.9043+0.8956+0.8869+0.8781+0.8694+0.8607+0.852) = 6.1470/7 = **0.878143** → incremental **0.098143**
* cum +4 = (1/7)(0.9404+0.9359+0.9313+0.9267+0.9221+0.9176+0.913) = 6.4870/7 = **0.926714** → incremental **0.048571**; **beyond +4 = 0.073286**

7-of-7 geometry (used only for the count exercise): horizon 0 would be (1/7)(0.652+0.325) = 0.977/7 = **0.139571**, so the missing Sunday costs **−0.0464** of on-time death capture.

**Lump shift (deaths): 0.044** out of +1 into +2 (+0.024), +3 (+0.013), +4 (+0.007) — marginally *more* than last run's 0.041, because the unallocated pool has now been dark for 18 days rather than 11 and the community-death share rose.

**Deaths (DRC): w = (0.093, 0.423, 0.244, 0.111, 0.056), beyond +4 = 0.073**
(unrounded 0.093143, 0.423143, 0.243714, 0.111143, 0.055571, 0.073286; Σ = 1.000000 ✓)

### 4.3 Mapping the PMF to the reported quantities (medians)

`unreported_this_week = 1 − w0`; `late_report_+k = w_k`; `still_unreported_+k = 1 − Σ_{j≤k} w_j`; and identically `still_+4 = tail`.

**DRC cases:** 1 − 0.134000 = **0.866**; late +1 **0.500**, +2 **0.204**, +3 **0.082**, +4 **0.042**; still +1 = 1 − 0.634000 = **0.366**, +2 = 1 − 0.838143 = **0.162**, +3 = 1 − 0.919714 = **0.080**, +4 = 1 − 0.961429 = **0.039**.
*Cross-check:* 0.500 + 0.204 + 0.082 + 0.042 + 0.039 = 0.867 against 0.866 — a **0.001 rounding gap**, because 0.081571 and 0.041715 both round up. On the unrounded values 0.500000+0.204143+0.081571+0.041715+0.038571 = 0.866000 exactly ✓.

**DRC deaths:** 1 − 0.093143 = **0.907**; late +1 **0.423**, +2 **0.244**, +3 **0.111**, +4 **0.056**; still +1 = 1 − 0.516286 = **0.484**, +2 = 1 − 0.760000 = **0.240**, +3 = 1 − 0.871143 = **0.129**, +4 = 1 − 0.926714 = **0.073**.
*Cross-check:* 0.423 + 0.244 + 0.111 + 0.056 + 0.073 = **0.907** ✓ exactly; still chain 0.907 → 0.484 → 0.240 → 0.129 → 0.073 ✓.

### 4.4 Interval construction and the dependence assumed

Two latent factors, assumed independent of each other:

**Factor S — pipeline speed.** Five internally coherent scenarios, each a valid PMF summing to 1, placed at the 5th/25th/50th/75th/95th percentiles. Their spread is set by the range of onset→report medians the in-repo evidence permits: Uganda's single measured 6-day interval at the fast end, the outbreak-origin back-calculation (16 d to alert, 25 d to laboratory confirmation) and the 33-day weekly-report backfill at the slow end.

| Scenario (cases) | median delay | w0 | w+1 | w+2 | w+3 | w+4 | tail |
|---|---|---|---|---|---|---|---|
| fast (5th) | ≈ 4.6 d | 0.223 | 0.548 | 0.136 | 0.053 | 0.023 | 0.017 |
| fast-50 (25th) | ≈ 5.7 d | 0.176 | 0.527 | 0.171 | 0.066 | 0.032 | 0.028 |
| median | 6.86 d | 0.134 | 0.500 | 0.204 | 0.082 | 0.042 | 0.038 |
| slow-50 (75th) | ≈ 8.2 d | 0.100 | 0.459 | 0.232 | 0.102 | 0.053 | 0.054 |
| slow (95th) | ≈ 10.2 d | 0.067 | 0.398 | 0.259 | 0.128 | 0.069 | 0.079 |

| Scenario (deaths) | median delay | w0 | w+1 | w+2 | w+3 | w+4 | tail |
|---|---|---|---|---|---|---|---|
| fast (5th) | ≈ 6.0 d | 0.160 | 0.490 | 0.185 | 0.078 | 0.042 | 0.045 |
| fast-50 (25th) | ≈ 7.3 d | 0.124 | 0.459 | 0.218 | 0.096 | 0.049 | 0.054 |
| median | 8.67 d | 0.093 | 0.423 | 0.244 | 0.111 | 0.056 | 0.073 |
| slow-50 (75th) | ≈ 10.3 d | 0.068 | 0.378 | 0.262 | 0.129 | 0.068 | 0.095 |
| slow (95th) | ≈ 12.6 d | 0.044 | 0.313 | 0.279 | 0.153 | 0.086 | 0.125 |

Each row sums to 1.000 (verified by hand). Along S, `unreported_this_week` and every `still_unreported_+k` move **together and monotonically**, which is what guarantees `still_unreported` is non-increasing in k **at every quantile column**, not just at the median. Along S, `late_report_+1` moves in the **opposite** direction to `late_report_+2..+4`: a slower pipeline shifts mass out of +1 into +2/+3/+4.

**Factor L — lump timing.** The timing of a retrospective reconciliation event (the 22 July event alone moved +272 cases / +174 deaths in one step; the harmonisation lump is now 66 days overdue and the unallocated Ituri pool is dark). L shifts δ of mass between +1 and (+2, +3, +4) in the proportions (0.55, 0.30, 0.15), **leaving w0 and the tail unchanged**, with δ = ±0.06 for cases and ±0.07 for deaths at its 12.5th/87.5th points (probability 0.25 / 0.50 / 0.25 on L−/L0/L+). Because L leaves w0 and the tail untouched, it does **not** affect `unreported_this_week` or `still_unreported_+4`; it widens `still_unreported_+1/+2/+3` and all four `late_report` rows.

**Assembly.**
* `unreported_this_week` and `still_unreported_+4`: read straight off the S ladder, interpolated between the five anchors linearly in the standard-normal quantile *z* (z = −1.645, −0.674, 0, +0.674, +1.645).
* `still_unreported_+1/+2/+3`: the same S ladder, with deviations from the median scaled by the S⊕L variance inflation √(1 + σ²_L/σ²_S) — **cases 1.10, 1.06, 1.02**; **deaths 1.14, 1.07, 1.02**. (Worked example, cases +1: σ_S = (0.535 − 0.229)/3.29 = 0.093; σ_L = 0.06 × √0.5 = 0.0424; combined = √(0.00865 + 0.00180) = 0.1022; ratio 1.10.)
* `late_report_+k`: **marginal** quantiles, median ± z·σ with σ = √(σ²_S + σ²_L). (Cases +1: σ_S = (0.548 − 0.398)/3.29 = 0.0456, σ_L = 0.0424, σ = 0.0623; +2: 0.0374 ⊕ 0.0233 = 0.0441; +3: 0.0228 ⊕ 0.0127 = 0.0261; +4: 0.0140 ⊕ 0.0064 = 0.0154. Deaths +1: 0.0538 ⊕ 0.0495 = 0.0731; +2: 0.0286 ⊕ 0.0272 = 0.0395; +3: 0.0228 ⊕ 0.0148 = 0.0272; +4: 0.0134 ⊕ 0.0074 = 0.0153.)
**Stated dependence:** within a metric, `unreported` and all `still` rows are perfectly rank-correlated through S; `late_+1` is negatively rank-correlated with them through S and positively through L; `late_+2..+4` are positively correlated with the `still` rows through S. The `late_report` rows are therefore **marginals of the joint, not a single scenario read**, which is why the identity holds only approximately across quantile columns. The two metrics are assumed strongly but not perfectly dependent; each metric's rows are internally coherent.

---

## 5. Implied counts (context only, not the deliverable)

The horizon-0 window covers six of seven days, so the count exercise uses a separate **full-week (7/7)** weight set describing what share of an occurrence week's eventual reports lands inside each *report* week: cases **v = (0.196, 0.438, 0.204, 0.082, 0.042)**, tail 0.039; deaths **v = (0.140, 0.377, 0.244, 0.111, 0.056)**, tail 0.073 (same CDFs, 7-of-7 geometry, same lump shifts). With a geometric occurrence-week trajectory E_v = E_39·g^(v−39), the report-date increment in week 39 equals E_39·Σ_k v_k g^(−k). With **g < 1** the observed increment contains inflow from earlier, larger cohorts, so Σ v_k g^(−k) > 1.

* **Cases.** Observed report-date growth (Sunday-projected) = 380/475 = **0.800**. Σ v_k g^(−k) = 0.196 + 0.438/g + 0.204/g² + 0.082/g³ + 0.042/g⁴ = **1.325** at g = 0.80, **1.208** at g = 0.85, **1.111** at g = 0.90. Against a projected 380: E_39 ≈ **287** (g = 0.80), **315** (g = 0.85), **342** (g = 0.90). So the eventually-reported week-39 case cohort **E_39 ≈ 285–340, centre ≈ 310** — against week 38's centre of ~395. In hand at the anchor ≈ 0.134 × 310 ≈ **42**; late arrivals ≈ **+1 155, +2 63, +3 25, +4 13** (Σ ≈ 256), with ≈ **12** after +4.
* **Deaths.** Observed growth 198/222 = **0.892**. Σ v_k g^(−k) = **1.209** at g = 0.85, **1.118** at g = 0.89, **1.005** at g = 0.95. Against a projected 198: E_39 ≈ **164** (g = 0.85), **177** (g = 0.89), **197** (g = 0.95). So **E_39 ≈ 165–195, centre ≈ 180**. In hand ≈ 0.093 × 180 ≈ **17**; late ≈ **+1 76, +2 44, +3 20, +4 10** (Σ ≈ 150), with ≈ **13** after +4.
* **Caveat.** The implied cohort ratio 180/310 ≈ 58 % is well above the reported cumulative case fatality of 48.4 % and above the week-39 report-date ratio of 198/380 = 52.1 %. That gap is an artefact of Σ v_k g^(−k) being highly sensitive to g when g is well below 1, and of the case and death lanes having different g this week (cases falling ~20 %, deaths ~11 %). **Treat all counts as order-of-magnitude; the deliverable is the fractions.** The counts also ignore inflow from occurrence weeks older than −4, which in a declining epidemic is positive and would lower E_39 further.

---

## 6. Calibration against the 2026-09-22 prior, and what changed

No `prior_forecasts/` mount this run; `reasoning/2026-09-22_future-underreporting.md` and `forecasts/future_underreporting/2026-09-22.csv` are used as the prior.

| | prior (week 38, anchor 19 Sep, 6/7) | this run (week 39, anchor 26 Sep, 6/7) |
|---|---|---|
| cases w0 (in-week share, conditional) | 0.132 | **0.134** |
| deaths w0 | 0.101 | **0.093** |
| cases `unreported_this_week` (conditional) | 0.868 | **0.866** |
| deaths `unreported_this_week` (conditional) | 0.899 | **0.907** |
| cases `still_+4` (conditional) | 0.039 | **0.039** |
| deaths `still_+4` (conditional) | 0.072 | **0.073** |
| case delay median | 6.88 d | **6.86 d** |
| death delay median | 8.44 d | **8.67 d** |
| deaths : cases backfill ratio | 1.471 | **1.473** |
| lump shift, cases / deaths | 0.042 / 0.041 | **0.038 / 0.044** |

**What the prior got right, now observable.**
1. **The missing Sunday is delay, not loss — confirmed a fifth time.** Sunday 20 September (+61 cases, +33 deaths) is now in the processed series (row 123) and in the metadata as SitRep N°129, recovered inside the +1 window.
2. **The Sunday-ratio projection was the most accurate yet.** The prior projected week 38 at 471/221; realised 475/222 — errors of −0.8 % and −0.5 %. Across five observations the method is now roughly unbiased with a ±0.5–6 % spread.
3. **The prior's insistence that the week-38 fall was not a clean epidemiological decline is borne out.** WHO report 19 measures Ituri −25.8 % and Haut-Uélé −18.3 % against **Nord-Kivu +72.7 %** over 31 August – 20 September.
4. **The zero-batch reading held for a tenth week**, and the prior's warning that the beyond-+4 tail must stay non-trivial is reinforced: the **2026-08-30 AfroWHO item is still entirely absent, 30 days after its data date**.
5. **WHO and INSP reconciled to the unit again** (report 19: 7 733 / 3 732 and "a further 475 / 222"), as the prior predicted for the +1 lane.

**What the prior got wrong or over-read, and what I changed.**
6. **The prior made the 22 % week-38 testing contraction "the largest new uncertainty" and widened the lower R band for it. It reversed within one week**: throughput +11.6 % to 417.8 samples/day with positivity down 5.11 points to 13.32 %. *Change:* I no longer read a single week's throughput move on its own; every throughput term in §4.1 is now paired with its positivity change, so a fall at rising positivity (narrowing) and a rise at falling positivity (widening) are treated as different signals rather than as "testing up/down".
7. **The prior treated the 17 September validation dump as evidence that the fast +1 lane is live.** It did not recur (validations 356/day, no day above 449). *Change:* the dump is not carried forward as a standing accelerant; the front-end acceleration this week rests instead on the **24-h verification jump from 83.0 % to 96.2 %**, which is broad-based across six days, and the absence of a dump is entered as a small +0.04 d drag.
8. **The prior expected the death lane to keep shortening on a falling community-death share.** It did not: the community share ticked back up (60.3 % → 62.1 %) and 26 September alone carried 34 community deaths of 49. Combined with the 18-day blackout on the unallocated Ituri pool and the monotonically growing Ituri body carry-over (4 → 8 → 9 → 11), **the death median lengthened 8.44 → 8.67 d** and the death lump shift was raised 0.041 → 0.044. **The death profile is now the one that has deteriorated**, and it is the only metric whose conditional `unreported_this_week` rose.
9. **The prior read the contact surge (465 contacts per case) as a delay-shortening accelerant.** Contact *follow-up* has since fallen 6.9 points to 79.65 %, with the **epicentre now the weakest province in the country**. *Change:* the contacts term flipped sign, from −0.09 d to +0.18 d, and is the largest single positive term in the case table.
10. **Definition and scope.** As set out in §0, the denominator changed from TRUE cases to eventually-reported cases, Uganda's rows were dropped, and the schema widened to the full lo90…hi90 ladder. The practical effect is that **R no longer enters the product**, so the intervals narrowed sharply and now describe delay uncertainty alone.

---

## 7. Uncertainties

* **The headline level is still largely an artefact of a 6-of-7-day anchor, and that remains the single most important caveat — but for a fifth run it is a *stable* artefact.** The isolated calendar term is **−0.0620 of w0 for cases and −0.0464 for deaths**; at a 7/7 anchor the case figure would read **0.804** and the death figure **0.860**, with no change whatever in surveillance quality. Five consecutive Sundays have now been shown to be delay, not loss. **Read the level as "on-time completeness of a 6-of-7-day anchor" and compare across runs only after adjusting for anchor geometry. `still_unreported_+4` is the geometry-free quantity.**
* **No empirical delay distribution exists anywhere in the repo.** The 6.86-day case median and 8.67-day death median are inferred from pipeline stages plus Uganda's single measured 6-day interval and the outbreak-origin back-calculation. Onset dates were missing for **20.9 %** of DRC confirmed cases at the last published count (3 August), and no later update exists. Nothing in the repo lets me test the uniform-onset-within-week assumption; if onsets skew late in the week, w0 falls and `unreported_this_week` rises.
* **The two strongest stage signals of the week point in opposite directions, and one week cannot discriminate.** 24-h verification at 96.2 % and a widening specimen net (throughput +11.6 % at positivity −5.1 points) say the pipeline got materially faster. Contact follow-up at 79.65 % with the epicentre weakest, PoE completeness down, Ituri community-incident reporting at 32.1 % and North Kivu community alerts at 31–48 % of expected say ascertainment at the community end got worse. The net is −0.03 d on the case median — i.e. essentially a wash — and the 90 % band (0.777–0.933 on `unreported`, 0.017–0.079 on the case +4 residual) is what carries the disagreement.
* **The harmonisation lump is ten weeks overdue and the visible pool has been dark for 18 days.** The last large dump was 22 July (+272 cases / +174 deaths); weeks 31–39 each show an identified batch share of essentially zero; Ituri's unallocated treatment-centre deaths were last published at **408 on 8 September** while growing at +21/day, and **no value exists for 9–26 September anywhere in the repo**. If a lump lands in the +1 window, `late_+1` could be 0.05–0.10 larger and `late_+3/+4` correspondingly smaller, **without changing `unreported_this_week` or `still_+4`** — which is exactly the L factor in §4.4, and why the `late` bands are wider than an S-only read would give.
* **A 30-day-absent weekly report and a confirmed 33-day backfill set the floor on the beyond-+4 tail.** No AfroWHO item dated 2026-08-30 exists at all, and the 2026-08-09 item arrived around 11 September. That is why the case tail is held at 0.039 and the death tail at 0.073 rather than being squeezed toward zero.
* **The anchor day is the lumpiest day of the week.** 26 September carried +78 cases and +49 deaths (34 of them community deaths) with positivity rebounding from 9.1 % to 18.5 %. A single large anchor day makes the horizon-0 count less representative of the cohort week in both directions.
* **The death lane's deterioration rests on several small signals, none decisive.** Community share +1.8 points, carry-over queue 4 → 11, 19 and 25 swab failures on consecutive days, one violent burial incident, an 18-day blackout on the unallocated pool, a sixth week with no retrospective death movement. Individually each is within normal variation; together they justify +0.22 d, but this is the least robust number in the file.
* **Geography: the frontier stopped widening, but two provinces remain structurally invisible.** No new health zone all week (63/167 held), which is a genuine improvement. But **South Kivu transmits no alert data at all** and appears in no case table ("six reporting provinces" on every day), and Tshopo's point-of-entry completeness collapsed to 44.4 %. Occurrences in zones with no channel enter the national count only as reporting matures, possibly after +4.
* **Confounders act in both directions.** A near-doubled laboratory network (26 labs, >4 700 samples/day capacity), 96 % 24-h verification and a wider specimen net will simultaneously **accelerate catch-up and surface older backlog**, so late reports at +1/+2 will mix true week-39 cases with pre-week-39 cases; the fractions below are conditional on occurrence week and would be biased *low* on `late_+1` if a large share of the +1 inflow belongs to earlier weeks. Pulling the other way: Damas suspended for a second week with no recorded resumption, screening refusals of 46 % and 32 % at two Ituri points of control on 25 September, and Africa CDC's 28 September report of 50 health-worker deaths.
* **Scraper integrity is good this run.** Every value 21–26 September matches the INSP sitrep narratives; all six days' provincial confirmations sum exactly to the national figure; all six days' community + CTE deaths reconcile exactly; provincial laboratory positives equal national confirmations on all six days; and WHO report 19 matches the daily series to the unit on 20 September. The residual issues are blank `recovered` / `in isolation` cells on several days.
* **Distinct from permanent undercount.** `still_unreported_+4` (cases **0.039**, deaths **0.073**) is the share of the **eventually-reported** cohort arriving *after* four weeks — very late reports, **not** never-reported cases. The detection-multiplier material (Africa CDC "three times", WHO "two to four times", Al Jazeera's ~7 % contact-listing figure of 25 September) belongs to the separate underreporting task and is **not** used to set any number in this file.

---

## 8. Self-check

* Every fraction in `forecasts/future_underreporting/2026-09-29.csv` lies strictly in (0, 1); no 0.000 or 1.000 appears.
* **18 rows + header**; 9 rows per metric (1 + 4 + 4); `country` = `DRC` on every row; header matches the specification exactly, in the order `lo90,lo80,lo70,lo60,lo50,lo40,lo30,lo20,lo10,median,hi10,hi20,hi30,hi40,hi50,hi60,hi70,hi80,hi90`.
* `horizon` = `0` on every `unreported_this_week` row and `+1`..`+4` on every other row; `horizon_week_ending` = 2026-09-27 at horizon 0 and 2026-10-04 / 2026-10-11 / 2026-10-18 / 2026-10-25 at +1..+4, matching `current_week_ending` + 7k.
* Median coherence, cases: 0.500 + 0.204 + 0.082 + 0.042 + 0.039 = 0.867 against `unreported` 0.866 — a 0.001 rounding gap, exact on the unrounded values (§4.3). Still chain 0.866 → 0.366 → 0.162 → 0.080 → 0.039 ✓, non-increasing ✓.
* Median coherence, deaths: 0.423 + 0.244 + 0.111 + 0.056 + 0.073 = **0.907** = `unreported` ✓ exactly. Still chain 0.907 → 0.484 → 0.240 → 0.129 → 0.073 ✓, non-increasing ✓.
* `still_unreported` is non-increasing in k and ≤ `unreported_this_week` **at every one of the 19 quantile columns** for both metrics — verified column by column, e.g. cases lo90 0.777 > 0.215 > 0.089 > 0.039 > 0.017 and deaths hi90 0.956 > 0.665 > 0.373 > 0.213 > 0.125. This holds by construction because those bands are read off internally coherent S scenarios with only a monotone variance inflation applied.
* Ordering `lo90 ≤ lo80 ≤ … ≤ lo10 ≤ median ≤ hi10 ≤ … ≤ hi90` holds on all 18 rows — verified row by row.
* Every figure above traces to a file read in this run and listed in §1; every current-outbreak quantity (increments, Sunday ratios, alert and validation volumes, sample counts and positivity, contact-follow-up rates, burial and swab counts, report-history dates, laboratory-network size) is quoted with its source file and, where the file is a single long line, the line number.
* All arithmetic was done by hand; no script was written or run.
