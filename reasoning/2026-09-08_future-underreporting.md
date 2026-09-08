# Reporting-delay / backfill nowcast — 2026 Bundibugyo (BDBV) outbreak, DR Congo (+ Uganda contingency)

**forecast_date:** 2026-09-08 (from run context; no clock available)
**current reporting week (cohort assessed):** ISO/epi **week 36 = Mon 2026-08-31 → Sun 2026-09-06**, `current_week_ending = 2026-09-06`
**anchor_date:** **2026-09-05** — INSP SitRep **N°114**, data for the reporting day of 5 September 2026 (`DRC_numerical_data_daily_metadata.json` `insp_fallback`: `date "2026-09-05"`, `post_url .../sitrep-n114-mvebdb-06-09-2026/`, `pdf_url .../SitRep_MVEBDB_114_05_09_2026.pdf`, `report_number "114"`; GitHub series `latest_date 2026-09-05` = **6 604** cases / **3 175** deaths / 1 548 recovered). `spread_summary.json` `report_history` ends at `date_report 2026-09-06 → 2026-09-05_INSP_report.pdf`. **There is no N°115 (data for Sunday 6 September) anywhere in the repo**, so the anchor covers **6 of the cohort week's 7 days**. Uganda shares the anchor date only nominally; its own dashboard is frozen at **2026-07-28** (see §6).
**Horizons:** +1 = 2026-09-13, +2 = 2026-09-20, +3 = 2026-09-27, +4 = 2026-10-04

**What this is.** A nowcast of *recoverable* reporting delay for the most recent completed occurrence week (cases by symptom-onset week, deaths by week of death). `unreported_this_week` = the fraction of that week's TRUE cases/deaths absent from the week-36 report **as it stands at the anchor**; `late_report_fraction` = the incremental fraction arriving as late reports in each of the next four weeks; `still_unreported_fraction_+4` = the residual, which is **the bridge to the separately-estimated permanent undercount**, not that estimate itself. This is **not** a four-week count forecast.

**Countries.** **DRC** is the only country with active/ongoing transmission: `spread_summary.json` DRC record (L803) reports the outbreak active across **six provinces** and **61 of 151 health zones (40.4 %)** after **Kayna (North Kivu) was added on 4 September, inside the cohort week**, with 246 of 3 104 health areas affected (Ituri 28/36, North Kivu 16/34, Haut-Uélé 6/13, Tshopo 7/23, South Kivu 1/34, Bas-Uélé 3/11) and the most recent confirmed case date advancing daily to 5 September.
**Uganda is included as an explicitly conditional contingency, not as an affected country.** WHO's **weekly external situation report 15, data as of 23 August 2026** (`spread_summary.json` L3612) records Uganda at **38 consecutive days without a new confirmed case** since the last patient was discharged on 16 July, all identified contacts having completed follow-up, outbreak status "controlled", **20 confirmed cases and 2 confirmed deaths plus 1 probable case and 1 probable death**; Uganda's MoH declared the outbreak over on 28 July and WHO on 25–26 August. Uganda's expected TRUE week-36 cohort is ~0 and its rows are the completeness profile that **would** apply to a fresh undetected importation in that week (§6).
**Excluded as single imported / medevac-only cases with no local transmission:** **France** — WHO report 15 records 50 consecutive days with no new case since the imported case was discharged on 4 July, outbreak "considered over under WHO's norm of 42 days" (`spread_summary.json` L12688) — and the unnamed European destination of the aid worker medevaced 12 July.

---

## 1. Sources actually read for this run

| File | What was used |
|---|---|
| `data/processed/DRC_numerical_data_daily.csv` | Daily national cumulative series **through 2026-09-05**. **The column mis-assignments that contaminated 21, 23, 25, 27, 29 and 30 August in the previous scrape are gone**: rows 2026-08-24 → 2026-09-05 now carry cases, deaths and recovered in their correct columns and reconcile exactly with the INSP sitrep narratives (integrity note 1) |
| `data/processed/DRC_numerical_data_daily_metadata.json` | GitHub series `latest_date 2026-09-05` = 6 604 cases / 3 175 deaths / 1 548 recovered / 851 suspected in isolation; `insp_fallback` for **2026-09-05** (SitRep N°114); `insp_parser_preferred_overrides` confirming **2 744** (not 2 755) as the 25 August deaths value |
| `data/spread-summaries/spread_summary.json` | L700–793 `report_history` (INSP files through `2026-09-05_INSP_report.pdf`, each dated **D+1**; an `AfricaCDC` item dated 2026-09-01 and an `AfroWHO` item dated 2026-08-23); **L803 DRC country record** — daily SitRep **N°109–N°114** narratives for reporting days 31 August → 5 September with cumulative, 24-hour and community-vs-CTE death figures and provincial breakdowns, plus **WHO weekly external situation report 15, data as of 23 August 2026** (5 584 cases / 2 680 deaths; "563 new confirmed cases and 302 new confirmed deaths since report 14"); L2174 the Kayna record; L3612 Uganda; L12688 France |
| `data/context-summaries/context_summary.json` | **L4232** harmonisation / revision / internal-inconsistency history **through 5 September** (Ituri treatment-centre deaths "to be allocated": … 329 → **339 → 345 → 354 → 361 → 366**; Africa CDC's calls on 29, 30 and 31 August to reconcile "unventilated or pending" data; **WHO's 23 August caution** that the 3.1 % 21-day decline "should be interpreted cautiously, given … the potential influence of reporting delays and retrospective data reconciliation"); **L5021** contact follow-up day by day through 5 September; **L5625** point-of-entry functionality and completeness through 5 September; **L7525** laboratory throughput, positivity and the 23 August WHO capacity statement; L9020 isolation refusals and escapes; L9563 screening refusals; L11948 bed occupancy; **L12472** Ituri post-mortem swabbing and unswabbed bodies; L13257 the unallocated-death record; L1087 ring opening and household decontamination |
| `data/npi-summaries/npi_summary.json` | **L673** alert volumes, verification, validation, investigation and transfers for reporting days **31 August → 5 September**, including the **31 August +50.2 % alert jump flagged by INSP as "requiring verification of the completeness and of the reporting period"**; **L2238** Ituri safe-burial pillar day by day; **L2906** provincial laboratory throughput and positivity day by day; L3932/L4895 bed occupancy; L11916 North Kivu safe-burial pillar |
| `data/web_research/other_findings_summary.json` | **L298 the detection estimate, restated inside the cohort week — AP via ABC News, 2 September 2026: Africa CDC estimating the true number of cases may be three times the recorded figure**, alongside Boum's 21 August "only 30 to 40 percent of cases have been detected" and WHO's older "more than double" / "two to four times"; L243 the unresolved contact-tracing/detection discrepancy |
| `data/web_research/effectiveness_summary.json` | L400 AP/ABC and NBC (2 September) — **CDC saying up to 80 % of new cases are occurring outside known contacts** and containment measures below established response targets; L400 national follow-up 86 % on data to 4 September (21 909 of 25 500) and 88 % on data to 31 August (22 499 of 25 560); L1377 "more than seven deaths in ten in the preceding week occurred in the community"; L1732 the Lita treatment-centre expansion (5 September press visit); L3129 the Kayna detection "in an area previously considered cleared"; L3183 North Kivu beds at 128 % on data to 31 August |
| `data/web_research/acceptance_summary.json` | L2695/L2900 the Ituri post-mortem-swab refusals of 30 August – 4 September (**42 bodies unsampled on 1 September**, 9 on 31 August); L2853 refusal of isolation as the single most frequent obstacle, 17–21 per day in Ituri; L2937 Tshopo community opposition preventing the rings around confirmed cases 20, 21 and 22 from being opened at all; L184 threats and attacks on burial teams; L2966 the *improvement* at Rwampara |
| `data/web_research/flexible_summary.json` | **L144 the Pathoplexus/LAPIS query of 8 September 2026** — 821 Bundibugyo entries (764 DRC) against 723 on 18 August, i.e. ~98 in three weeks; the 18 August query's **latest sample collection date of 9 August (a 9-day specimen→public-deposition lag)**; L435 the "detection saturation" preprint reading of a reported case plateau |
| `data/processed/uganda/numerical_data_uganda_metadata.json` | `dashboard_as_of_date: 2026-07-28`, `dashboard_updated_relative: "Updated 42 days ago"` (35 last run), 20 cases, `latest_total_persons_tested: "3525"` — **unchanged for a second consecutive week: the +1 043 testing-denominator revision has not repeated** |
| `data/processed/uganda/numerical_data_uganda_cases.csv`, `..._numerical_values.csv` | Case series ends 2026-07-28 at 0 new / 20 cumulative; 3 525 tested |
| `data/raw/bdbv2026_mobility_data/README_bdbv2026_mobility_data.md` | Manifest `checked_at 2026-07-27T00:18:32Z`, **unchanged for a seventh run**, carrying no reporting-timeliness signal. Used only for *why* delay is long in border zones (weekly PoE passenger volumes into Uganda ≈ 30 500). **Never used to quantify delay.** |
| `reasoning/2026-09-01_future-underreporting.md`, `forecasts/future_underreporting/2026-09-01.csv` | Prior companion, read as a prior, calibrated against (§5) and explicitly revised |

**Two data-integrity notes that matter for the arithmetic.**
1. **The processed daily CSV is clean this run.** Rows 2026-08-24 → 2026-09-05 carry `national_cumulative_confirmed_cases`, `..._deaths` and `..._recovered` in their proper columns, and every value matches the corresponding INSP sitrep narrative in `spread_summary.json` L803 (6 186/3 007, 6 250/3 039, 6 342/3 072, 6 436/3 095, 6 522/3 134, 6 604/3 175). Last run's mis-mapped 2026-08-30 row (cases = "39", recovered = "6 100") has been corrected to 6 100 / 2 950 / 1 383. **All arithmetic below still uses the INSP sitrep values keyed to reporting day** (WHO/INSP over the scraper), but this run the two agree everywhere.
2. **WHO and INSP reconcile exactly on the matching date.** WHO weekly external situation report 15 (data as of **23 August**) gives cumulative **5 584 confirmed cases and 2 680 confirmed deaths**; the INSP daily series gives 5 584 / 2 680 for 23 August. WHO's stated "563 new confirmed cases and 302 new confirmed deaths since report 14" equals 5 584 − 5 021 = 563 ✓ and 2 680 − 2 378 = 302 ✓. **On the one date where the authoritative weekly layer and the national daily layer both exist, they agree to the unit** — so no source-precedence adjustment is needed this run.

---

## 2. Choice of current week, and the truncation evidence

**Week arithmetic.** 2026-08-24 opens ISO week 35 (established last run: days from 2025-12-29 to 2026-08-10 = 224 = 32 × 7, so 2026-08-10 opens week 33). Hence **week 36 = Mon 2026-08-31 → Sun 2026-09-06**. Week 37 opens 7 September and has at most one elapsed day at the forecast date. Week 36 is therefore the most recent **completed** occurrence week.

**The single largest change this run: the anchor is again one day short of the week end.** The prior run had a **7-of-7** anchor (SitRep N°108 for Sunday 30 August was in the repo). This run the repo's newest INSP artefact is N°114 for **Saturday 5 September**; N°115 (data for Sunday 6 September, which on the observed D+1 rhythm would be posted on 7 September) is absent. **The horizon-0 window therefore covers 6 of the cohort week's 7 days**, and the seventh day contributes exactly zero to horizon 0.

**How big is that calendar effect, measured?** The two Sundays that *have* been observed with a complete anchor:
* Sunday **23 August** (N°101): **+70 cases, +38 deaths**, against week-34 six-day means of (563 − 70)/6 = 82.2 cases and (302 − 38)/6 = 44.0 deaths → Sunday ratios **0.851** and **0.864**.
* Sunday **30 August** (N°108): **+59 cases, +39 deaths**, against week-35 six-day means of (516 − 59)/6 = 76.2 cases and (270 − 39)/6 = 38.5 deaths → Sunday ratios **0.774** and **1.013**.
Means: **0.81 for cases, 0.94 for deaths**. Equivalently, a Sunday carried **70/563 = 12.4 %** and **59/516 = 11.4 %** of its week's report-date case increment — mean **11.9 %**. **The anchor therefore holds ≈ 88 % of the cohort week's own report-date flow before any onset-lag consideration.** This is a directly measured, in-repo right-truncation of the reported layer.
Both prior runs confirmed that the missing Sunday was **delay, not loss** (N°101 landed on 24 August, N°108 on 31 August). The prior run explicitly warned that "if the week-36 anchor again misses a Sunday, `unreported_this_week` will mechanically return to ≈ 0.95 with no change whatever in surveillance quality." **That is exactly what has happened** (§5).

**Right-truncation measured by the authoritative weekly layer.** WHO report 14 (data as of 16 August) stated "**564 confirmed cases and 314 confirmed deaths were notified in the last 7 days**" while its own cumulative implied a 10–16 August increment of 5 021 − 4 381 = **640** cases and 2 378 − 2 011 = **367** deaths — a shortfall of exactly the 16 August daily increment (76 / 53): **76/640 = 11.9 % of cases and 53/367 = 14.4 % of deaths**. **New this run:** report **15** (data as of 23 August) reports its 7-day movement as a cumulative difference (563 / 302) that matches the INSP daily stream exactly, so the weekly layer carries **no additional lag beyond the daily layer** — report 14's shortfall was a one-day notification-date truncation, not a systematic weekly under-count. Weeks 35 and 36 still have no weekly source at all.

**WHO names reporting delay as an active confounder at the recent end of the curve** (`context_summary.json` L4232, 23 August): the 3.1 % decline in confirmed cases over the most recent 21 days (3–23 August) relative to the preceding 21 days "should be interpreted cautiously, given the small magnitude of the decline and the potential influence of **reporting delays and retrospective data reconciliation**, and … does not yet provide clear evidence of declining transmission".

**Named week-36 items still missing or unreconciled:**
* **A documented backlog dump in the alert stream on the first day of the cohort week.** INSP recorded **2 445 alerts on 31 August against 1 628 on 30 August (+50.2 %), with validated suspected cases rising from 258 to 454, and flagged the jump as "requiring verification of the completeness and of the reporting period"** (`npi_summary.json` L673) — INSP itself suspecting that day's count spans more than 24 hours. A second spike on **2 September (2 610 alerts, 99.0 % verified)**.
* **Ituri treatment-centre deaths awaiting allocation by health zone rose 329 (30 Aug) → 339 (31 Aug) → 345 (1 Sep) → 354 (3 Sep) → 361 (4 Sep) → 366 (5 Sep)** — **+37 inside the cohort week**, a pool counted in the national death total but attributable to no health zone.
* **South Kivu transmitted no alert data on 3 and 5 September.**
* **Only 31.8 % of strategic points of entry and control were functional on 5 September — 9.1 % in Ituri (1 of 11, for the fourth consecutive day) and 55.0 % in Haut-Uélé**; PoE reporting completeness 84.6 % overall, **55.5 % in South Kivu and 55.0 % in Haut-Uélé**, where five points (Doko, Dusu, Apodo, Aungba, Gossamu) **transmitted no data for want of a connection**; only 18 of Tshopo's 30 planned points of control were activated on 3 September.
* **Ring opening in the epicentre is failing**: Ituri opened only **12 of 41 expected rings (29 %) on 4 September and 18 of 60 expected (30 %) on 5 September**; in **Tshopo, community opposition prevented the rings around confirmed cases 20, 21 and 22 from being opened at all**.
* **108 bodies were left unswabbed in Ituri for community resistance across the six anchor days** (9, 42, 11, 9, 7, 30), peaking on the anchor day at Nyankunde, Rwampara, Nia-Nia, Tchomia, Mangala, Mandima and Fataki.
* **One health zone joined inside the cohort week**: **Kayna (North Kivu) on 4 September**, taking the count 60 → 61 of 151 — and reported as "an area previously considered cleared", the signature of previously undetected transmission.
* **Escapes and isolation refusals**: two suspected cases escaped at Mangala after leaving hospital at night (1 September); escapes at Rwampara and Nizi (31 August); **17–21 refusals of isolation per day in Ituri** across 30 August – 4 September.
* **North Kivu beds remained over capacity all week** (261/220 = 118 %, 237/220 = 107 %, 225/220 = 102 %), though below week 35's 128.2 % peak; Ituri beds were comfortable (44–57 % of 978).
* On 1 September the provincial laboratory lines (Ituri 39 + NK 20 + HU 4 = 63 positives) fall **one short** of the sitrep's 64 notified confirmations, the extra being a Tshopo case with no matching laboratory line that day.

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
| **36** | **31 Aug–6 Sep** | **6 604 (as of Sat 5 Sep)** | **504 in 6 of 7 days** | **3 175** | **225 in 6 of 7 days** |

Week 36 day by day (SitReps N°109–N°114, `spread_summary.json` L803; CSV rows 103–108):

| Reporting day | Cum. cases | Δ cases | Cum. deaths | Δ deaths | Community / CTE deaths | Provincial confirmations | Note |
|---|---|---|---|---|---|---|---|
| Mon 31 Aug (N°109) | 6 186 | +86 | 3 007 | +57 | 43 / 14 | Ituri 49, NK 32, HU 5 | **Alerts jump 1 628 → 2 445 (+50.2 %), completeness/period flagged** |
| Tue 1 Sep (N°110) | 6 250 | +64 | 3 039 | +32 | 25 / 7 | Ituri 39, NK 20, HU 4, Tshopo 1 | **42 bodies unswabbed in Ituri**; 126 death alerts |
| Wed 2 Sep (N°111) | 6 342 | +92 | 3 072 | +33 | 24 / 9 | Ituri 60, NK 25, HU 5, Tshopo 2 | 2 610 alerts, 99.0 % verified; 21 isolation refusals |
| Thu 3 Sep (N°112) | 6 436 | +94 | 3 095 | +23 | 17 / 6 | Ituri 60, NK 25, HU 9 | South Kivu silent on alerts |
| Fri 4 Sep (N°113) | 6 522 | +86 | 3 134 | +39 | 30 / 9 | Ituri 53, NK 31, HU 2 | **Kayna (NK) newly affected → 61 zones** |
| Sat 5 Sep (N°114) | 6 604 | +82 | 3 175 | +41 | 32 / 9 | Ituri 49, NK 31, HU 2 | **30 bodies unswabbed in Ituri**; South Kivu silent |

Sums: 86+64+92+94+86+82 = **504** = 6 604 − 6 100 ✓. 57+32+33+23+39+41 = **225** = 3 175 − 2 950 ✓. Community + CTE reconciles day by day: 43+14 = 57 ✓, 25+7 = 32 ✓, 24+9 = 33 ✓, 17+6 = 23 ✓, 30+9 = 39 ✓, 32+9 = 41 ✓. Provincial confirmations sum exactly to the national daily figure on all six days (49+32+5 = 86 ✓, 39+20+4+1 = 64 ✓, 60+25+5+2 = 92 ✓, 60+25+9 = 94 ✓, 53+31+2 = 86 ✓, 49+31+2 = 82 ✓).

**The two-week fall in the report-date case flow has reversed.** Week-36 mean = 504/6 = **84.0 cases/day** against week 35's 516/7 = 73.7 and week 34's 80.4 — **+14.0 %**. Deaths 225/6 = **37.5/day** against 38.6 — **−2.8 %**. Applying the measured Sunday ratios (0.81 cases, 0.94 deaths) to the six-day means gives a projected Sunday 6 September of **0.81 × 84.0 ≈ 68 cases** and **0.94 × 37.5 ≈ 35 deaths**, hence a projected **full week-36 report-date increment ≈ 572 cases / 260 deaths** — cases **+10.9 %** on week 35 (516), deaths **−3.7 %** (270). *(This projection is used only for the implied-count context in §3.7; it does not enter the fractions.)*

### 3.2 Batch component: a seventh consecutive week with essentially none

**Week 30 (measured by WHO, report 11).** "Of the 839 additional confirmed cases and 470 additional confirmed deaths reported since 19 July, **272 cases and 174 deaths were identified through retrospective data reconciliation (batch reporting)**" (`context_summary.json` L4232). Batch share **32.4 %** of cases, **37.0 %** of deaths.
**Week 31.** WHO report 12 attributes the lower increases to "the absence of the large retrospective data reconciliation"; identified death backfill +31 of 270, case backfill −4 of 540.
**Week 32.** ≈ 0 for cases; −2 of 304 for deaths (North Kivu Katwa/Butembo reclassifications, 2 August).
**Week 33.** Net −1 case, +3 deaths.
**Week 34.** +1 case (Tshopo harmonisation, 19 August) and +1 case (Haut-Uélé correction, 22 August); no retrospective death movement.
**Week 35.** Zero identified movement.
**Week 36.** Scanning L4232 day by day for 31 August – 5 September, **no retrospective case or death movement is recorded at all** — no provincial database integration, no harmonised-database footnote of the 22 July kind, no reallocation event. The only reconciliation *language* is Africa CDC's repeated call, in its briefs on the data of 29, 30 and 31 August, for "unventilated or pending data to be reconciled quickly".

**Identified batch share of the week-36 increment: cases 0/504 = 0.00 %; deaths 0/225 = 0.00 %.**
Combining weeks 30–36:
cases (272 − 4 + 0 − 1 + 2 + 0 + 0) / (839+540+579+640+563+516+504) = **269 / 4 181 = 6.434 %**
deaths (174 + 31 − 2 + 3 + 0 + 0 + 0) / (470+270+304+367+302+270+225) = **206 / 2 208 = 9.330 %**
**Ratio deaths : cases = 9.330 / 6.434 = 1.450**, against 1.42 last run and 1.41 in the three before. Deaths still backfill about **1.45×** as much as cases — the anchor for the R_deaths/R_cases ratio in §3.5.

**The harmonisation lump is now seven weeks overdue.** The three large events fell on 16 June, the period to 5 July, and 22 July (+272 cases / +174 deaths from integration of the harmonised Ituri and North Kivu databases) — intervals of 19 and 17 days. **22 July + 45 days = 5 September**, still nothing. But the visible unreconciled pool, which last run was accelerating, is now growing at about half the rate: Ituri unallocated CTE deaths went **233 (22 Aug) → 329 (30 Aug)**, i.e. ≈ 249 on 23 August interpolated → 329, **+11.4/day**; this week **329 → 366 in six days = +6.2/day**. §3.4 therefore applies a marginally **smaller** lump shift than last run (0.040 for cases, 0.038 for deaths, against 0.045/0.040).

### 3.3 Onset → national-report lag: the pipeline, stage by stage, for week 36

**Front end (alert → verification → validation → investigation), `npi_summary.json` L673.** Alerts recorded / verified within 24 h / validated as suspected / investigated / transferred:
31 Aug **2 445 → 2 056 (84.1 %)**, 454 validated, **all 454 investigated (100 %)**, 246 transferred (six provinces); 1 Sep 1 705 → 1 632 (**95.7 %**), 348 validated, 100 % investigated, 186 transferred (six provinces); 2 Sep 2 610 → 2 585 (**99.0 %**), 433 validated, 100 %, 240 transferred (six provinces); 3 Sep 1 792 → 1 512 (84.4 %), 345 validated, 100 %, 190 transferred (five provinces, South Kivu silent); 4 Sep 2 144 → 1 955 (91.2 %), 399 validated, 100 %, 222 transferred (six provinces); 5 Sep 1 628 → 1 369 (84.1 %), 286 validated, 100 %, 136 transferred (five provinces, South Kivu silent).

* **Week-36 alert volume = 2 445+1 705+2 610+1 792+2 144+1 628 = 12 324 over six days = 2 054/day** against week 35's 13 713/7 = 1 959/day — **+4.9 %**.
* **24-h verification, mean of daily rates = (84.1+95.7+99.0+84.4+91.2+84.1)/6 = 538.5/6 = 89.75 %** (pooled 11 109/12 324 = 90.1 %), against week 35's 86.6 % (pooled 86.5 %) — **+3.2 points**, the clearest front-end improvement of the week.
* **Investigation of validated suspected cases reached 100.0 % on all six days (2 265 of 2 265)**, matching week 35's 100 %.
* Validated share of alerts = 2 265/12 324 = **18.4 %**, against 18.3 % — flat, i.e. the net width is unchanged.
* **Provinces transmitting:** six of six on four days, five of six on two (South Kivu, 3 and 5 September), against five of six on four of seven days in week 35 — a modest improvement.

**Contacts (`context_summary.json` L5021).** National follow-up: **88.0 %** (31 Aug, 22 499/25 560), **89.0 %** (1 Sep, 16 719/18 784), **86.5 %** (2 Sep, 17 910/20 711), **88.5 %** (3 Sep, 21 678/24 497), **86.0 %** (4 Sep, 21 909/25 500), **85.7 %** (5 Sep, 20 459/23 880).
* Week-36 mean = 523.7/6 = **87.3 %**, against week 35's 84.0 % — **+3.3 points, and all six days above the 85 % operational threshold** for the first time in the series.
* **But the denominator fell.** Mean contacts-to-follow = 138 932/6 = **23 155**, against week 35's 24 728 — **−6.4 %** — while confirmed cases per day rose 14.0 %. **Fewer contacts are being listed per case.** Corroborated externally: AP via ABC/NBC (2 September) reports CDC saying **up to 80 % of new cases are occurring outside known contacts**, and in Tshopo community opposition left the rings around confirmed cases 20, 21 and 22 unopened; Ituri opened only 29–30 % of expected rings on 4–5 September. The improvement is in *following* listed contacts, not in *finding* them.

**Middle (sample → result), `context_summary.json` L7525 and `npi_summary.json` L2906.** New samples analysed / positives by province:
31 Aug Ituri 255 → 49 (19.2 %), NK 224 → 32 (14.2 %), HU 18 → 5 (27.7 %), BU 5 → 0, Tshopo 4 → 0 ⇒ **506 / 86**;
1 Sep Ituri 347 → 39 (11.2 %), NK 110 → 20 (18.1 %), HU 26 → 4 (15.3 %), BU 1 → 0 ⇒ **484 / 63** (+1 Tshopo confirmation with no laboratory line);
2 Sep Ituri 267 → 60 (22.5 %), NK 110 → 25 (22.7 %), HU 21 → 5 (23.8 %), Tshopo 6 → 2 (33.3 %), BU 4 → 0 ⇒ **408 / 92**;
3 Sep Ituri 287 → 60 (20.9 %), NK 176 → 25 (14.2 %), HU 37 → 9 (24.3 %), BU 8 → 0, Tshopo 6 → 0 ⇒ **514 / 94**;
4 Sep Ituri 341 → 53 (15.5 %), NK 189 → 31 (16.4 %), HU 37 → 2 (5.4 %), BU 5 → 0, Tshopo 3 → 0 ⇒ **575 / 86**;
5 Sep Ituri 292 → 49 (16.8 %), NK 96 → 31 (32.3 %), HU 8 → 2 (25.0 %), BU 3 → 0, Tshopo 5 → 0 ⇒ **404 / 82**.
* **Mean throughput = 2 891/6 = 481.8 samples/day**, against week 35's 489.7 — **−1.6 %, i.e. flat**.
* **Mean positivity = 503/2 891 = 17.4 %**, against week 35's 15.1 %, week 34's 19.5 % and week 33's 21.7 % — **a 2.3-point rise, reversing three consecutive falls**. Flat testing + rising positivity + rising cases is the signature of a net that has **stopped widening** relative to the epidemic; it is the opposite of last week's evidence and it is the main reason R is revised down in §3.5.
* **The provincial positives sum exactly to the day's national confirmations on five of six days** (31 Aug, 2, 3, 4, 5 Sep); on 1 September they fall one short (63 vs 64, the Tshopo case). **The result → national-sitrep step therefore has no measurable lag for provinces that transmit**; the delay is entirely upstream and in the provinces that do not.
* **Capacity is not the constraint.** WHO on 23 August (`context_summary.json` L7525) reports the network grown from two laboratories to **22 active laboratories supported by 42 RadiOne point-of-care PCR and nine RT-PCR platforms, with capacity exceeding 3 036 samples per day**, and new capacity at Buta, Butembo and Durba. Observed throughput of ~482/day is **~15.9 % of stated capacity** — specimen collection and transport, not analysis, are binding.
* **Cross-validation of the INSP laboratory series.** WHO's own measured demand for 15–21 August was **3 435 specimens tested, of which 727 (21.2 %) positive** = 490.7/day at 21.2 %. Our INSP-derived series gives 452.8/day (week 34) and 489.7/day (week 35) on the same scale — the two independent sources agree on magnitude.
* Corroborating a multi-day laboratory-to-record lag: the Pathoplexus/LAPIS query of 18 August found the **latest sample collection date present was 9 August — a 9-day specimen→public-deposition lag** (`flexible_summary.json` L144). Sequencing covers only ~33 entries/week against ~570 confirmed cases/week, so this is corroboration of pipeline length, **not** a surveillance notification lag, and is not used to set any number.

**Death ascertainment — the lane that deteriorated.**
* **Community deaths confirmed by post-mortem swab, week 36: 43+25+24+17+30+32 = 171 of 225 = 76.0 %**, against week 35's 171/270 = 63.3 % and week 34's 56.6 % — a **12.7-point rise**. Corroborated by AP (4 September): "more than seven deaths in ten in the preceding week occurred in the community rather than in a care structure", which the wire notes makes contact tracing for those chains impossible to start.
* **Ituri post-mortem swab coverage of death alerts fell from 70.6 % to 58.6 %.** Week 36 (`npi_summary.json` L2238): 31 Aug 61/93 (65.6 %), 1 Sep 65/126 (51.6 %), 2 Sep 56/91 (61.5 %), 3 Sep 48/83 (57.8 %), 4 Sep 52/80 (65.0 %), 5 Sep 56/104 (53.8 %) ⇒ pooled **338/577 = 58.6 %**, against week 35's 250/354 = 70.6 %. Ituri death alerts themselves rose to 577/6 = **96.2/day** from 88.5/day.
* **108 bodies were left unswabbed in Ituri for community resistance** across the six days (9, 42, 11, 9, 7, 30), the 1 September spike and the 5 September spike both externally reported (`acceptance_summary.json` L2695/L2900).
* **The unallocated Ituri treatment-centre death pool reached 366** on 5 September.
* Pulling the other way: **North Kivu's safe-burial pillar swabbed 45 of 46 bodies (97.8 %) on 3 September and all 44 and all 43 notified bodies on 4 and 5 September with no failures** — the problem is concentrated in Ituri, not national. And the deaths chain reconciles exactly day by day.

**Structural reasons the tail is long.**
* **Kayna (North Kivu) joined on 4 September in "an area previously considered cleared"** — WHO's standing caution is that first cases in newly reporting zones may reflect previously undetected transmission; their week-36 occurrences enter the national count only as reporting matures.
* **Point-of-entry surveillance is largely non-functional**: 31.8 % of strategic points functional nationally on 5 September, **1 of Ituri's 11 (9.1 %)**, five Haut-Uélé points transmitting nothing for want of a connection, PoE completeness 55.0–55.5 % in Haut-Uélé and South Kivu.
* **Screening refusals are large and rumour-driven**: 2 581 refusals of screening and 2 998 of handwashing in Ituri plus 228 in Haut-Uélé on 5 September, INSP attributing them explicitly to rumours that the water is poisoned and the thermal scanners harmful.
* **Isolation refusals and escapes**: 17–21 refusals per day in Ituri; escapes at Rwampara and Nizi (31 August) and Mangala (1 September); a live alert validated at the Dele point of control isolated but refusing transfer (2 September).
* **North Kivu beds over capacity all week** (102–118 %), with suspected cases held outside standard treatment centres.
* Pulling the other way: **the Lita treatment centre (Djugu) was expanded with six new tents and twelve beds separating suspected from confirmed cases, with a functional laboratory** (press visit 5 September); Rwampara — an early epicentre — has moved from resistance to actively supporting the response; the Bayaku groupement chief secured village-chief commitments (4–5 September). These are +1/+2/+3 accelerants that will also surface older backlog.

**Documentation completeness of the curve itself.** The last published figure remains that of **3 August**: the epidemic curve rested on only **3 066** confirmed cases with vital status and date of symptom onset against a cumulative of 3 874 → onset-date coverage **79.1 %**; the demographic pyramids on 3 415 (**88.2 %**) (`context_summary.json` L4232). No later update exists in the repo — now five weeks stale. A case that never receives an onset date never joins any onset week; that structural loss sits inside the +4 residual, not in the recoverable part.

**Direct measured onset→report interval anywhere in the repo:** Uganda's last case — onset 15 June, entered Uganda 19 June, isolated 20 June, **reported 21 June = 6 days** — a border detection with <24 h turnaround. The DRC-side quantification remains the medRxiv back-calculation of 12 August (transmission onset 19 April against a WHO alert on 5 May = 16 days, laboratory confirmation 14 May = 25 days). Used only as corroboration that the pipeline is long.

### 3.4 The delay PMF actually used (DRC)

Onsets are taken as uniform over the 7 days of week 36 (Mon 31 Aug = day 1 … Sun 6 Sep = day 7). A case with onset on day *d* occurs on 30 Aug + *d*. It appears in the horizon-0 report iff its onset→national-report lag *L* ≤ (**5 Sep** − onset) = **6 − d**, i.e. windows 5, 4, 3, 2, 1, 0 and **−1 (day 7 contributes nothing)**. Cumulative capture by the end of horizon week +k (cut-off **6 Sep** + 7k) uses the window **7k + 7 − d**.

**Net stage arithmetic, week 35 → week 36.** Verification +3.2 points (86.6 → 89.8 %) removes a ~1-day queue for ~3 % of alerts ⇒ ≈ **−0.03 d**. Laboratory throughput flat at rising positivity, i.e. the queue is growing relative to demand ⇒ ≈ **+0.02 d**. Loading: confirmed cases per day up 14.0 % against flat testing ⇒ ≈ **+0.10 d**. Death-first ascertainment: 171 of the projected 572-case cohort = **29.9 %**, down from 171/516 = 33.1 %, at ~+5 d for that subgroup ⇒ ≈ **−0.16 d**. Net ≈ −0.03 + 0.02 + 0.10 − 0.16 = **−0.07 d**. The case CDF is therefore shifted **0.07 d faster** than last run, to a median of **≈ 6.82 days** (last run 6.90 d):

F(0)=0.013, F(1)=0.043, F(2)=0.099, F(3)=0.176, F(4)=0.264, F(5)=0.352, F(6)=0.437, F(7)=0.514, F(8)=0.583, F(9)=0.641, F(10)=0.691, F(11)=0.732, F(12)=0.766, F(13)=0.795, F(14)=0.820, F(21)=0.909, F(28)=0.954, F(35)=0.975 (linear interpolation between anchors).
Median check: 0.5 falls between F(6)=0.437 and F(7)=0.514 → 6 + 0.063/0.077 = **6.82 d**.

* **horizon 0** = (1/7)[F(5)+F(4)+F(3)+F(2)+F(1)+F(0)+0] = (1/7)(0.352+0.264+0.176+0.099+0.043+0.013) = 0.947/7 = **0.1353**
* cumulative by +1 = (1/7)[F(13)+F(12)+F(11)+F(10)+F(9)+F(8)+F(7)] = (1/7)(0.795+0.766+0.732+0.691+0.641+0.583+0.514) = 4.722/7 = **0.6746** → incremental +1 = **0.5393**
* cumulative by +2 = (1/7)[F(20)…F(14)] = (1/7)(0.8963+0.8836+0.8709+0.8581+0.8454+0.8327+0.820) = 6.007/7 = **0.8581** → incremental +2 = **0.1835**
* cumulative by +3 = (1/7)[F(27)…F(21)] = (1/7)(0.9476+0.9411+0.9347+0.9283+0.9219+0.9154+0.909) = 6.498/7 = **0.9283** → incremental +3 = **0.0702**
* cumulative by +4 = (1/7)[F(34)…F(28)] = (1/7)(0.972+0.969+0.966+0.963+0.960+0.957+0.954) = 6.741/7 = **0.9630** → incremental +4 = **0.0347**; beyond +4 = **0.0370**

**Calendar effect isolated.** With a 7-of-7-day anchor on this same CDF the horizon-0 share would be (1/7)[F(6)+F(5)+…+F(0)] = 1.384/7 = **0.1977**. **The missing seventh reporting day is worth −0.0624 of on-time capture**, and it is by far the largest single component of the change from the prior run (§5).

Because the reconciliation engine remains stalled (no batch movement for a seventh week; Africa CDC still asking for unventilated data to be reconciled; the unallocated pool at 366) — but is falling behind at half last week's rate — and because the **31 August and 2 September alert dumps sit at the front of the pipeline and will convert at +1 to +2**, I move **0.040** out of +1 into the later horizons: +2 (+0.023), +3 (+0.012), +4 (+0.005). PMF used, conditional on the case ever being reported:

**Cases (DRC): w = (0.135, 0.499, 0.207, 0.082, 0.040), beyond +4 = 0.037** (Σ = 1.000)

For deaths the same construction with a **longer** median (**≈ 8.53 d**, against last run's 8.36 d — the death lane is the one that clearly worsened): the community-death share rose 63.3 % → **76.0 %**; Ituri post-mortem swab coverage fell 70.6 % → **58.6 %** with **108 bodies unswabbed for community resistance**; the unallocated Ituri treatment-centre pool reached **366**; retrospective death attribution has produced nothing for three consecutive weeks. Partially offsetting: North Kivu swabbed 97–100 % of notified bodies with zero failures on 3–5 September, Ituri death alerts rose to 96.2/day, and the deaths chain reconciles exactly day by day.
Deaths CDF: F(0)=0.014, F(1)=0.034, F(2)=0.067, F(3)=0.121, F(4)=0.188, F(5)=0.261, F(6)=0.335, F(7)=0.404, F(8)=0.468, F(9)=0.528, F(10)=0.580, F(11)=0.625, F(12)=0.664, F(13)=0.699, F(14)=0.730, F(21)=0.853, F(28)=0.913, F(35)=0.944. Median: 8 + 0.032/0.060 = **8.53 d**.
* horizon 0 = (1/7)(0.261+0.188+0.121+0.067+0.034+0.014) = 0.685/7 = **0.0979**
* cum +1 = 3.968/7 = **0.5669** → incr **0.4690**; cum +2 = 5.479/7 = **0.7827** → incr **0.2158**; cum +3 = 6.151/7 = **0.8787** → incr **0.0960**; cum +4 = 6.484/7 = **0.9263** → incr **0.0476**; tail **0.0737**
Shifting 0.038 out of +1 into +2 (+0.022), +3 (+0.011), +4 (+0.005) for the lumpiness of retrospective death attribution and the 366-death unallocated pool:

**Deaths (DRC): w = (0.098, 0.431, 0.238, 0.107, 0.052), beyond +4 = 0.074** (Σ = 1.000)

### 3.5 The eventually-reported fraction R (the bridge to permanent undercount)

The binding evidence **moved this week, and inside the cohort week**. `other_findings_summary.json` **L298**: *"Restated in early September. Associated Press copy carried by ABC News (**2 September 2026**) reports **Africa CDC estimating that the true number of cases may be three times the recorded figure**, which matches the late-August AP formulation and sits inside the earlier WHO-attributed range of two to four times."* A "three times" statement implies **R_cases ≈ 1/3 = 0.333**. It sits at the *lower* end of Boum's 21 August band ("only 30 to 40 percent of cases have been detected") and inside WHO's older 2×–4× (R ∈ [0.25, 0.50]).

Last run I used **R_cases = 0.40**, at the top of Boum's band, on three measured week-on-week improvements. **Two of those three have reversed:**
1. Laboratory **positivity rose 15.1 % → 17.4 %** at throughput **flat (−1.6 %)** — the net has stopped widening. (Last run: three consecutive falls at rising throughput.)
2. The **contacts-to-follow denominator fell 6.4 %** to a mean 23 155 while cases per day rose 14.0 % — fewer contacts listed per case. (Last run: +14.1 %.)
3. Alert volume still rose (+4.9 %, against +20.9 %), verification improved (+3.2 points), follow-up improved (+3.3 points) and investigation stayed at 100 % — these still point up.
Add: **CDC saying up to 80 % of new cases arise outside known contacts** and containment below targets (AP, 2 September); **Ituri opening only 29–30 % of expected rings** and **Tshopo unable to open the rings around three consecutive cases**; **1 of 11 Ituri strategic crossings functional**; **Kayna re-emerging in an area considered cleared**.

I therefore set **R_cases = 0.37**, down from 0.40 — above the bare 0.333 of the 2 September wire because those figures are *cumulative-to-date* detection shares that include the essentially undetected February–May period, whereas the week-36 cohort is observed by a materially larger machine (22 laboratories, >3 036 samples/day capacity, 1 308 active beds, 49 consolidated facilities, WHO 23 August), but no longer at the top of the band.

Deaths are more visible than cases (bodies, death alerts, post-mortem swabbing) but community deaths released unswabbed are permanently lost. I set **R_deaths = 0.37 × 1.45 = 0.5365 ≈ 0.54**, preserving the **1.45** deaths : cases retrospective-backfill ratio measured across weeks 30–36 (§3.2). The direction of travel matches the death lane's independent deterioration (community share 76.0 %, Ituri swab coverage 58.6 %, 108 unswabbed bodies).

**Consistency check via the CFR identity:** reported cumulative CFR = 3 175/6 604 = **48.08 %**; implied true CFR = 48.08 % × R_c/R_d = 48.08 % × 0.37/0.54 = **32.9 %** — squarely inside the BDBV benchmark range (2007 Uganda ≈ 25 %, 2012 DRC ≈ 36 %), whereas the reported 48.1 % is inflated exactly as expected when the missed cases are the mild and surviving ones.

### 3.6 Mapping the PMF to the reported quantities

`unreported_this_week = 1 − R·w0`; `late_report_+k = R·w_k`; `still_unreported_+k = unreported − Σ_{j≤k} late_+j`; and identically `still_+4 = R·tail + (1−R)`.

**DRC cases (R = 0.37):**
on-time = 0.37 × 0.135 = 0.0500 ⇒ **unreported_this_week = 0.950**
late: +1 = 0.37×0.499 = **0.185**; +2 = 0.37×0.207 = **0.077**; +3 = 0.37×0.082 = **0.030**; +4 = 0.37×0.040 = **0.015** (Σ = 0.307)
still: +1 **0.765**, +2 **0.688**, +3 **0.658**, +4 **0.643**
cross-checks: R·tail + (1−R) = 0.37×0.037 + 0.63 = 0.0137 + 0.630 = **0.644 ≈ 0.643** ✓ (rounding); Σ late + still_+4 = 0.307 + 0.643 = **0.950** ✓

**DRC deaths (R = 0.54):**
on-time = 0.54 × 0.098 = 0.0529 ⇒ **unreported_this_week = 0.947**
late: +1 = **0.233**; +2 = **0.129**; +3 = **0.058**; +4 = **0.028** (Σ = 0.448)
still: +1 **0.714**, +2 **0.585**, +3 **0.527**, +4 **0.499**
cross-checks: 0.54×0.074 + 0.46 = 0.0400 + 0.460 = **0.500 ≈ 0.499** ✓ (rounding); 0.448 + 0.499 = **0.947** ✓

**Decomposition of the change from the 2026-09-01 run.**
* Cases: last run 0.922. Holding R at 0.40 and applying this run's (marginally faster) CDF on last run's 7-of-7 geometry gives 1 − 0.40×0.1977 = **0.921** (−0.001 from shape). **Removing the seventh reporting day** (w0 0.1977 → 0.1353) gives 1 − 0.40×0.1353 = **0.946** (+0.025, the calendar). Moving R to 0.37 gives **0.950** (+0.004 from R). **About 89 % of the move is the fact that Sunday 6 September is not in the repo.**
* Deaths: last run 0.913. Shape alone (slower CDF) at 7/7 → 1 − 0.57×0.1457 = **0.917** (+0.004); removing the seventh day → 1 − 0.57×0.0979 = **0.944** (+0.027); R 0.57 → 0.54 → **0.947** (+0.003).
* The `still_+4` moves (cases 0.615 → 0.643, deaths 0.469 → 0.499) are almost entirely R, since `still_+4 ≈ (1 − R) + R·tail`; **the calendar does not touch them**. `still_+4` is therefore the interval-comparable quantity across runs; `unreported_this_week` is not, without adjusting for anchor geometry.

### 3.7 Implied counts (context only, not the deliverable)

Because the horizon-0 window covers only six of seven days, the count exercise uses a separate **full-week** weight set describing what fraction of an occurrence week's eventual reports land inside each *report* week: cases **v = (0.198, 0.437, 0.207, 0.082, 0.040)**, tail 0.037; deaths **v = (0.146, 0.383, 0.238, 0.107, 0.053)**, tail 0.074 (same CDFs, 7-of-7 geometry, same lump shifts). With a geometric cohort E_v = E_36·g^(v−36), the report-date increment in week 36 equals E_36·Σ_k v_k g^(−k).

* **Cases.** Σ v_k g^(−k) = 0.963 at g = 1.00, **0.905** at g = 1.05, **0.874** at g = 1.08 and 0.845 at g = 1.11. The observed week-35 → week-36 growth in (Sunday-projected) report-date increments is 572/516 = **1.109**, so g ≈ 1.05–1.11 is the relevant range. Against a projected 572, E_36 ≈ 594 (g = 1.00), 632 (g = 1.05), **654 (g = 1.08)**, 677 (g = 1.11). So the eventually-reported week-36 case cohort **E_36 ≈ 595–680, centre ≈ 650**. Of these, already in hand at the anchor ≈ 0.135 × 650 ≈ **88**; late arrivals ≈ **+1 324, +2 135, +3 53, +4 26** (Σ ≈ 538), with ≈ 24 after +4. Implied true week-36 cases ≈ 650/0.37 ≈ **1 760**, of which ≈ 0.643 × 1 760 ≈ **1 130** still missing after +4.
* **Deaths.** Σ v_k g^(−k) = 0.926 at g = 1.00, **0.986** at g = 0.96 and 1.054 at g = 0.92; observed growth 260/270 = 0.963. Against a projected 260, E_36 ≈ 281 (g = 1.00), **264 (g = 0.96)**, 247 (g = 0.92). So **E_36 ≈ 245–280, centre ≈ 265**. In hand ≈ 0.098 × 265 ≈ **26**; late ≈ **+1 114, +2 63, +3 28, +4 14** (Σ ≈ 219), with ≈ 20 after +4. Implied true week-36 deaths ≈ 265/0.54 ≈ **490**, residual after +4 ≈ 0.499 × 490 ≈ **245**.
* Sanity: implied true week-36 cohort CFR ≈ 490/1 760 = **27.8 %**, against the **32.9 %** from the cumulative CFR identity in §3.5. They differ by about five points because the week-36 report-date CFR (260/572 = 45.5 %) is *below* the cumulative 48.1 % — the mirror image of last week, and consistent with a cohort in which cases are accelerating faster than deaths. Both lie inside the plausible BDBV range. **Treat all counts as order-of-magnitude; the deliverable is the fractions.**

### 3.8 Interval construction

Bands are built from five internally coherent "pipeline-speed" scenarios, each a valid (R, w) pair whose weights sum to 1, spanning fast to slow. The R ranges are set by the intersection of the 2 September "three times" (0.333), Boum's 30–40 % and WHO's 2×–4×, widened for the current-week-versus-cumulative difference and for the uncertainty in the estimate itself.

| Scenario | R_cases | w (0,+1,+2,+3,+4) | tail | R_deaths | w (0,+1,+2,+3,+4) | tail |
|---|---|---|---|---|---|---|
| fast (lo90 on `unreported` / lo90 on `still`) | 0.52 | 0.190, 0.588, 0.135, 0.048, 0.021 | 0.018 | 0.75 | 0.145, 0.530, 0.180, 0.070, 0.038 | 0.037 |
| fast-50 | 0.43 | 0.160, 0.545, 0.180, 0.062, 0.028 | 0.025 | 0.62 | 0.119, 0.485, 0.215, 0.088, 0.044 | 0.049 |
| median | 0.37 | 0.135, 0.499, 0.207, 0.082, 0.040 | 0.037 | 0.54 | 0.098, 0.431, 0.238, 0.107, 0.052 | 0.074 |
| slow-50 | 0.31 | 0.113, 0.450, 0.235, 0.100, 0.052 | 0.050 | 0.45 | 0.081, 0.382, 0.258, 0.128, 0.062 | 0.089 |
| slow (hi90 on `unreported` / hi90 on `still`) | 0.24 | 0.088, 0.392, 0.272, 0.128, 0.070 | 0.050 | 0.35 | 0.062, 0.325, 0.285, 0.153, 0.083 | 0.092 |

R_deaths in each scenario is R_cases × **1.45**, the measured weeks 30–36 backfill ratio (capped at 0.75 in the fast scenario).

`unreported_this_week` and `still_unreported_+k` bands are read straight off these scenarios, which guarantees `still_unreported` is non-increasing in k **at every quantile column**, not just at the median. `late_report_+k` bands are **marginal** products of the quantile ranges for R and for w_k separately (cases w1 90 % [0.392, 0.588], w2 [0.135, 0.272], w3 [0.048, 0.128], w4 [0.021, 0.070]; deaths w1 [0.325, 0.530], w2 [0.180, 0.285], w3 [0.070, 0.153], w4 [0.038, 0.083]), because the +1↔+3/+4 trade-off flips direction with pipeline speed and a scenario reading would collapse the +2/+3/+4 bands artificially. **Each late-report row's band is therefore a marginal, not a joint scenario**, and `late` and `still` bands are anti-correlated by construction. Coherence is enforced exactly on the rounded medians.

---

## 4. Results

**DRC — cases** (fractions of the week-36 true case cohort):
`unreported_this_week` **0.950** (50 % 0.931–0.965; 90 % 0.901–0.979)
late: +1 0.185, +2 0.077, +3 0.030, +4 0.015 · still: +1 0.765, +2 0.688, +3 0.658, **+4 0.643**

**DRC — deaths:**
`unreported_this_week` **0.947** (50 % 0.926–0.964; 90 % 0.891–0.978)
late: +1 0.233, +2 0.129, +3 0.058, +4 0.028 · still: +1 0.714, +2 0.585, +3 0.527, **+4 0.499**

**Uganda — cases (contingency):** `unreported_this_week` **0.904** (90 % 0.819–0.964); late +1 0.352, +2 0.141, +3 0.040, +4 0.015; still +4 **0.356**
**Uganda — deaths (contingency):** `unreported_this_week` **0.916** (90 % 0.839–0.969); late +1 0.328, +2 0.144, +3 0.046, +4 0.017; still +4 **0.381**

---

## 5. Calibration against the 2026-09-01 prior, and what changed

| | prior (week 35, anchor 30 Aug, **7/7 days**) | this run (week 36, anchor 5 Sep, **6/7 days**) |
|---|---|---|
| DRC cases `unreported_this_week` | 0.922 | **0.950** |
| DRC deaths `unreported_this_week` | 0.913 | **0.947** |
| DRC cases in-week share w0 | 0.194 | **0.135** |
| DRC cases `still_+4` | 0.615 | **0.643** |
| DRC deaths `still_+4` | 0.469 | **0.499** |
| DRC cases R | 0.40 | **0.37** |
| DRC deaths R | 0.57 | **0.54** |
| case delay median | 6.90 d | **6.82 d** |
| death delay median | 8.36 d | **8.53 d** |

**What the prior got right, now observable.**
1. **The prior's explicit warning fired.** It wrote: "If the week-36 anchor again misses a Sunday, `unreported_this_week` will mechanically return to ≈ 0.95 with no change whatever in surveillance quality." The week-36 anchor does miss Sunday 6 September, and cases land at **0.950**. **The prior's headline caveat, not its headline number, is the thing that transferred.**
2. **The prior's projected week-35 → week-36 Sunday logic held.** It calibrated Sunday ratios of 0.85/0.86 from week 34; week 35's realised Sunday (30 Aug, +59/+39) gave 0.774/1.013, and the two-Sunday mean (0.81/0.94) is what this run uses.
3. **The harmonisation lump did not arrive**, as the prior's central reading allowed — a **seventh** consecutive week at an identified batch share of essentially zero (0 of 504 cases, 0 of 225 deaths).
4. **The prior's "reconciliation engine falling behind" reading is now partly relieved**: the unallocated Ituri pool grew at +6.2/day against +11.4/day, so this run applies a *smaller* lump shift (0.040/0.038 vs 0.045/0.040).

**What the prior got wrong, and the correction.**
5. **The prior read the falling positivity as a widening net and moved R up to 0.40. That has reversed.** Positivity 15.1 % → **17.4 %** at flat throughput, contacts denominator −6.4 %, and a *newer* agency statement (AP/ABC, **2 September**, inside the cohort week) putting the true count at **three times** the recorded figure. R is revised down to 0.37 / 0.54.
6. **The prior expected the two-week fall in the case flow to be ambiguous; it has reversed upward.** Report-date cases per day 91.4 (wk 33) → 80.4 → 73.7 → **84.0**, with a projected full-week 572 against 516. Rising incidence at flat testing and rising positivity is the strain/ceiling reading, not the improvement reading.

**Traceable reasons the pipeline is marginally faster on the case lane.**
* **24-h alert verification rose 86.6 % → 89.8 %**, with 95.7 % and 99.0 % on 1 and 2 September.
* **Contact follow-up rose 84.0 % → 87.3 %, above the 85 % threshold on all six days** for the first time in the series.
* **Investigation of validated suspects held at 100 % on every day** (2 265/2 265).
* **Provincial laboratory positives reconcile exactly with national daily confirmations on five of six days.**
* **The share of the week's cases first ascertained at death fell 33.1 % → 29.9 %.**
* Six of six provinces transmitted alerts on four days (against five of six on four of seven days last week); Ituri beds comfortable at 44–57 %.

**Traceable reasons it is not faster still, and why the death lane slowed.**
* **Laboratory positivity rose 2.3 points at flat throughput** — the net stopped widening while cases rose 14 %.
* **Community-death share rose 63.3 % → 76.0 %**; **Ituri post-mortem swab coverage fell 70.6 % → 58.6 %**; **108 bodies unswabbed for community resistance** in Ituri across six days.
* **The unallocated Ituri treatment-centre death pool reached 366**; no retrospective death movement for a third consecutive week.
* **Contact identification is narrowing** (denominator −6.4 %, CDC putting up to 80 % of new cases outside known contacts, Ituri opening 29–30 % of expected rings, Tshopo unable to open three consecutive rings).
* **Point-of-entry surveillance is largely dark**: 31.8 % of strategic points functional, 1 of 11 in Ituri, five Haut-Uélé points with no connection, PoE completeness 55 % in two provinces.
* **South Kivu silent on alerts on two of six days**; **Kayna re-emerged in an area considered cleared**; **North Kivu beds over capacity all week**.

---

## 6. Uganda — a contingency profile, not a measurement

**Status.** Outbreak declared over by Uganda's MoH on 28 July 2026 and by WHO on 25–26 August 2026. **WHO's weekly external situation report 15 (data as of 23 August)** records **38 consecutive days without a new confirmed case** since the last patient was discharged on 16 July, all identified contacts having completed follow-up with no further cases, status "controlled", **20 confirmed cases and 2 confirmed deaths plus 1 probable case and 1 probable death**, and warns that continued high transmission in eastern DRC keeps cross-border risk live (`spread_summary.json` L3612; `context_summary.json` L5821).

**Week-36 data: there is none, and the archive did not move for a second consecutive week.** `numerical_data_uganda_metadata.json` gives `dashboard_as_of_date: 2026-07-28` and `dashboard_updated_relative: "Updated 42 days ago"` (35 last run — consistent, +7); `numerical_data_uganda_cases.csv` ends 2026-07-28 at 0 new / 20 cumulative; `total_persons_tested` remains **3 525**, i.e. **the +1 043 (+42.0 %) upward revision to a fixed as-of date seen between the 2026-08-18 and 2026-08-25 scrapes has not repeated for a second week**. That single event remains the only directly measured backfill in Uganda's channel: (i) the channel does backfill, on roughly a four-week lag; (ii) what backfills is the *testing denominator*, not the case count — 1 043 additional tests returned zero positives, cutting cumulative positivity from 20/2 482 = 0.81 % to 20/3 525 = **0.57 %**. Uganda's expected TRUE week-36 cohort remains **<1 case**, and a ratio to a zero denominator is undefined.

**Accordingly the Uganda rows are a conditional profile:** the completeness that would apply *if* an undetected importation had occurred in Uganda during 31 August – 6 September. They are **not** a claim that Uganda has current transmission.

**Delay PMF.** Built from Uganda's single measured interval (onset 15 June → reported 21 June = **6 days**, with active border screening), four operational laboratories with mobile units at Bwera and Arua backed by CERSL Wandegeya and UVRI Entebbe and an integrated national sample-transport network with **turnaround under 24 hours** (`context_summary.json` L5821), and 98.3 % alert verification, with the **same 6-of-7-day anchor geometry as DRC**: cases CDF F(0)=0.019, F(1)=0.052, F(2)=0.110, F(3)=0.188, F(4)=0.278, F(5)=0.367, F(6)=0.445, F(7)=0.520, F(8)=0.590, F(9)=0.653, F(10)=0.708, F(11)=0.755, F(12)=0.794, F(13)=0.827, F(14)=0.855, F(21)=0.940, F(28)=0.970, F(35)=0.983 (median 6 + 0.055/0.075 = **6.73 d**). Raw weights (0.145, 0.548, 0.199, 0.062, 0.023), tail 0.024; **0.015 shifted from +1 to +2** because a re-introduction would surface first through the Africa CDC/WHO channel, not the frozen dashboard ⇒ **cases w = (0.145, 0.533, 0.214, 0.061, 0.023), tail 0.024** — fast, front-loaded 1–2-week catch-up, the opposite shape from DRC's harmonisation drag.
**Deaths** use a longer median (**7.29 d**) because 1 of Uganda's WHO-counted deaths is a *probable* death, so classification adds lag: CDF F(0)=0.017, F(1)=0.046, F(2)=0.098, F(3)=0.169, F(4)=0.251, F(5)=0.334, F(6)=0.409, F(7)=0.480, F(8)=0.548, F(9)=0.612, F(10)=0.668, F(11)=0.718, F(12)=0.760, F(13)=0.795, F(14)=0.826, F(21)=0.925, F(28)=0.960, F(35)=0.976; raw (0.131, 0.524, 0.214, 0.072, 0.027) tail 0.033, with 0.012 shifted from +1 to +2 ⇒ **deaths w = (0.131, 0.512, 0.225, 0.072, 0.027), tail 0.033**.

**R.** An importation would be highly visible (all suspected cases reclassified so only confirmed are reported; **3 525 tests for 20 cases**), so **R_cases = 0.66** and **R_deaths = 0.64** — each down 0.02 from last run purely for staleness: the dashboard is now **42 days** old and the contact cohort has been fully discharged for eight weeks, against which WHO's report 15 documents an explicit maintained-surveillance posture. The residual risk group remains cross-border truckers and informal crossers who may return to DRC before detection (and would then be counted as DRC, never Uganda), against weekly PoE volumes into Uganda of ≈ **30 500 passengers** (Kamango/Busunga 9 158, Mutwanga/Mpondwe 7 326, Mahagi/Goli 4 150, Aru/Vurra 3 964, Ariwara/Odramacaku 3 137, Boga/Ntoroko 1 846, Binza/Busanza 919, `README_bdbv2026_mobility_data.md`); Mutwanga, the DRC-side zone of the second-busiest crossing, has been affected since 21 August.

**Resulting values:** cases `unreported_this_week` = 1 − 0.66×0.145 = **0.904**; late +1 0.352, +2 0.141, +3 0.040, +4 0.015 (Σ 0.548); still +1 0.552, +2 0.411, +3 0.371, **+4 0.356** (check 0.66×0.024 + 0.34 = 0.356 ✓). Deaths `unreported_this_week` = 1 − 0.64×0.131 = **0.916**; late +1 0.328, +2 0.144, +3 0.046, +4 0.017 (Σ 0.535); still +1 0.588, +2 0.444, +3 0.398, **+4 0.381** (check 0.64×0.033 + 0.36 = 0.381 ✓). Intervals are much wider than DRC's because the denominator is hypothetical and the post-declaration surveillance posture is untested. **Implied late counts ≈ 0 cases and 0 deaths.**

---

## 7. Uncertainties

* **The headline move is again a calendar artefact, and it is the single most important caveat.** 89 % of the rise in `unreported_this_week` for cases (0.922 → 0.950) comes from Sunday 6 September's sitrep not being in the repo; the isolated calendar term is **−0.062 of w0 for cases and −0.048 for deaths**. Two consecutive Sundays (23 and 30 August) have been shown to be **delay, not loss**, and N°115 should land at +1. **Consumers should read the level as "on-time completeness of a 6-of-7-day anchor" and compare across runs only after adjusting for anchor geometry. `still_unreported_+4` is the geometry-free quantity.**
* **R still dominates the product, and it rests on wire quotes.** The 0.40 → 0.37 revision follows the newest, most specific agency figure (AP via ABC News, **2 September**, Africa CDC: true cases ≈ **three times** recorded, i.e. R ≈ 0.333) plus the reversal in positivity. But all these estimates are second-hand, method-free and *cumulative-to-date*, so they include the essentially undetected February–May period. If current-week ascertainment is genuinely better than the cumulative average, R could be nearer 0.50 and `unreported_this_week` nearer 0.90; if the detection-ceiling reading is right, R could be nearer 0.24 and `still_+4` nearer 0.77. The 90 % band (0.901–0.979 on `unreported`, 0.489–0.772 on the +4 residual) spans both.
* **The harmonisation lump is seven weeks overdue and its timing is the least certain part of the product.** The last large dump was 22 July (+272 cases / +174 deaths); weeks 31–36 each show an identified batch share of essentially zero while 366 Ituri treatment-centre deaths sit unallocated and Africa CDC repeats its call for reconciliation. If a lump lands in the +1 window, `late_+1` could be 0.05–0.10 larger and `late_+3/+4` correspondingly smaller, **without changing `unreported_this_week`**.
* **The 31 August and 2 September alert dumps are a two-sided risk.** INSP itself flagged the 31 August +50.2 % jump as "requiring verification of the completeness and of the reporting period". If that alert volume was genuinely a multi-day batch, part of the confirmations it generates at +1/+2 will belong to *earlier* occurrence weeks, inflating measured week-36 backfill; if it was a real single-day surge, `late_+1` is if anything understated.
* **Is the case-flow turn real?** Report-date cases per day went 91.4 → 80.4 → 73.7 → **84.0**. Three readings compete: genuine re-acceleration; the alert-dump artefact above; or recovery of previously suppressed ascertainment. **Rising laboratory positivity (15.1 % → 17.4 %) at flat throughput argues for the first two, not the third.** Deaths did not follow (37.5/day against 38.6), which under a "fatal infections are more consistently ascertained" reading would argue the case rise is partly ascertainment — but the death lane simultaneously deteriorated, so the two cannot be separated with in-repo data.
* **The death lane deteriorated on every measurable axis.** Community-death share 63.3 % → **76.0 %**; Ituri post-mortem swab coverage 70.6 % → **58.6 %** with **108 bodies unswabbed** across six days (42 on 1 September alone, 30 on the anchor day); 366 unallocated Ituri treatment-centre deaths; zero identified retrospective death movement for a third week. This is why the deaths PMF keeps more mass at +2/+3/+4 than the cases PMF despite the deaths' higher R, and why the death median lengthened 8.36 → 8.53 d against the case median shortening.
* **Two provinces are weak, one zone is new and the front door is shut.** South Kivu transmitted no alerts on 3 and 5 September; Haut-Uélé has five points of control with no connection and 55 % PoE completeness; **only 1 of Ituri's 11 strategic crossings is functional**; Tshopo activated 18 of 30 planned points; **Kayna (North Kivu) joined on 4 September in an area previously considered cleared**. Their week-36 occurrences enter the national count only as reporting matures, possibly after +4 — the main mechanism pushing DRC mass beyond the four-week horizon.
* **No line-level onset data, and the last completeness figure is five weeks old.** Onset dates were missing for **20.9 %** of DRC confirmed cases at the last published count (3 066 of 3 874 on the curve on 3 August); no later update exists in the repo. The 6.82-day case median and 8.53-day death median are inferred from pipeline stages plus Uganda's single measured 6-day interval, not from an empirical delay distribution.
* **Confounders in both directions.** The Lita treatment-centre expansion, the Ervebo campaign, the Rwampara turnaround and the Bayaku chiefs' commitments will simultaneously accelerate catch-up *and* surface older backlog at +1..+3, so late reports will mix true week-36 cases with pre-week-36 cases. Re-samplings inflate positives without adding cases. Pulling the other way: North Kivu beds at 102–118 %, screening refusals at 2 581 (Ituri, 5 September) driven by poisoning and thermoflash rumours, 17–21 isolation refusals per day, and escapes from Rwampara, Nizi and Mangala.
* **Scraper integrity is good this run** — the processed daily CSV's column mis-assignments are resolved and every value 24 August – 5 September matches the INSP sitrep narratives and WHO report 15 on the one overlapping date. The residual integrity issue is the 1 September provincial-laboratory shortfall (63 positives listed against 64 notified confirmations).
* **Uganda's denominator.** With the outbreak declared over by both MoH and WHO, the dashboard 42 days stale and an expected true cohort of ~0, the Uganda fractions are a contingency profile for a fresh importation, not a measurement. The only measured movement remains the +1 043 retrospective revision of the testing denominator, which has now not repeated for two weeks.
* **Distinct from permanent undercount.** `still_unreported_+4` (DRC **0.643** cases / **0.499** deaths; Uganda 0.356 / 0.381) is the **handover point** to the separately-estimated permanent undercount, not itself that estimate. A thin tail (0.037 of eventually-reported cases, 0.074 of deaths) is expected to arrive *after* +4 in later harmonisations and is included inside the +4 residual. The medRxiv back-calculation of 12 August (transmission onset 19 April, 16 days before the WHO alert) and WHO's restatement that the outbreak began in February 2026 with cases misattributed to malaria and typhoid belong to that permanent-undercount question and are used here only as evidence about the surveillance system's misclassification propensity — **not** to set any fraction in this file.
