# Reporting-delay / backfill nowcast — 2026 Bundibugyo (BDBV) outbreak, DR Congo (+ Uganda contingency)

**forecast_date:** 2026-08-04 (from run context; no clock available)
**current reporting week (cohort assessed):** ISO/epi **week 31 = Mon 2026-07-27 → Sun 2026-08-02**, `current_week_ending = 2026-08-02`
**anchor_date:** **2026-08-02** for DRC (INSP SitRep N°080, data as of 2 August 2026, published 3 August); **2026-07-28** for Uganda (dashboard as-of date)
**Horizons:** +1 = 2026-08-09, +2 = 2026-08-16, +3 = 2026-08-23, +4 = 2026-08-30

**What this is.** A nowcast of *recoverable* reporting delay for the most recent occurrence week (cases by symptom-onset week, deaths by week of death). `unreported_this_week` = fraction of that week's TRUE cases/deaths absent from the week-31 report; `late_report_fraction` = the incremental fraction arriving as late reports in each of the next four weeks; `still_unreported_fraction_+4` = the residual, which is **the bridge to the separately-estimated permanent undercount**, not that estimate itself. This is **not** a four-week count forecast.

**Countries.** **DRC** is the only country with active/ongoing transmission: `spread_summary.json` DRC record L565–568 gives `status: "active"`, `last_confirmed_case_date: 2026-08-02`, 51 of 140 affected health zones after Lubero (North Kivu) recorded its first confirmed case on 2 August.
**Uganda is included as an explicitly conditional contingency, not as an affected country.** The same file's Uganda record (L2631–2637) now reads `status: "ended"`, `last_confirmed_case_date: 2026-06-21`: Africa CDC brief No. 71 (published 28 July) records that **Uganda's Ministry of Health declared the outbreak over on 28 July 2026**, and briefs No. 74–76 (30, 31 July, 1 August) state that Uganda's figures "are retained only as historical cumulative totals". `acceptance_summary.json` L747 confirms the MoH's own 28 July "Uganda is officially Ebola free" post. Uganda's expected TRUE week-31 cohort is therefore ~0, and its rows are the completeness profile that **would** apply to a fresh undetected importation in that week (see §6). **Excluded as single imported/medevac cases with no local transmission:** France (physician evacuated 23 June) and the unnamed European destination of the aid worker medevaced 12 July (`spread_summary.json` DRC record, Africa CDC briefs 14–17 July).

---

## 1. Sources actually read for this run

| File | What was used |
|---|---|
| `data/processed/DRC_numerical_data_daily.csv` | Daily national cumulative confirmed cases/deaths **2026-05-14 → 2026-08-02**; suspected-case and contact columns |
| `data/processed/DRC_numerical_data_daily_metadata.json` | Latest source = INSP SitRep **N°080 (02-08-2026)**, values 3 802 cases / 1 707 deaths; GitHub series latest 2026-08-01 (3 748/1 657) with 2026-08-02 supplied by the INSP fallback scrape; gap-fallbacks for 12, 14, 21, 24 July |
| `data/processed/uganda/numerical_data_uganda_metadata.json` | `dashboard_as_of_date: 2026-07-28`, `dashboard_updated_relative: "Updated 7 days ago"`, 20 cumulative cases, 2 482 tested |
| `data/processed/uganda/numerical_data_uganda_cases.csv` | 0 new confirmed cases every day 2026-06-22 → 2026-07-28 |
| `data/processed/uganda/numerical_data_uganda_numerical_values.csv` | Rows for 2026-07-21 and 2026-07-28 are **identical** (20 cases, 2 deaths, 0 contacts, 0 admissions, 604 alerts/594 verified, 2 482 tested, 5 465 screened) — dashboard frozen |
| `data/context-summaries/context_summary.json` | L3477 harmonisation/revision history through 2 August (incl. WHO's 272/174 batch decomposition for the week to 26 July and the 2 August North Kivu/Haut-Uele retrospective death attributions); L5361 alert-investigation timeliness through 2 August; L5870 laboratory backlog/turnaround through 2 August; L7701 onset-date availability; L10571 DHIS2-extract completeness on 27 July; L9806 post-mortem swabbing vs death alerts through 2 August; L16928 cases outside contact chains |
| `data/spread-summaries/spread_summary.json` | L562–568 DRC daily notifications 26 July → 2 August and the SitRep N°077–080 detail; L2629–2637 Uganda record (`status: "ended"`, declaration 28 July) |
| `data/npi-summaries/npi_summary.json` | L448 alert volumes, carry-overs and %-investigated-within-24 h for 27 July → 2 August; L1020 contacts under follow-up / seen 27 July → 2 August |
| `data/web_research/other_findings_summary.json` | L101 WHO reported-vs-true multiplier ("more than double"; "two to four times"); L474 dispute over the basis of Uganda's declaration; L499 Africa CDC attributing the ~50 % weekly death-toll rise to an unconfirmed/unrecorded backlog (Al Jazeera, 30 July); L535 maternal deaths outside facilities 9.1 % → 17.4 % |
| `data/web_research/effectiveness_summary.json` | L131 waits >4 days for some test results, patients leaving before diagnosis; L168 burial-supply shortages; L354 **WHO X post 1 August: week to 30 July highest weekly total "with 567 cases and 296 deaths"**; L674 63 % of confirmed deaths in the two weeks to 30 July outside treatment centres |
| `data/web_research/acceptance_summary.json` | L747 Uganda MoH "Ebola free" post of 28 July and residual distrust |
| `data/web_research/flexible_summary.json` | L1089 WHO AFRO 17 July (>80 % of new cases outside known contact lists; ~2/3 of deaths in communities; labs 1→16); L1143 medRxiv 30 July — "same-day co-reporting of cases and deaths was common"; L358 "detection ceiling" preprint; L868 epiforecasts nowcast (described, no numeric ascertainment given) |
| `data/raw/bdbv2026_mobility_data/README_bdbv2026_mobility_data.md` | Reviewed; manifest `checked_at 2026-07-27`, **unchanged since the prior run and carrying no reporting-timeliness signal** (IDP ends 2025-12-22, Flowminder OD is a March/April 2026 monthly snapshot, short-trip annexes stop 2026-05-24, PoE volumes are undated static means). Used only for *why* delay is long in border/mining zones — weekly PoE passengers into Uganda: Kamango/Busunga 9 158, Mutwanga/Mpondwe 7 326, Mahagi/Goli 4 150, Aru/Vurra 3 964, Ariwara/Odramacaku 3 137, Boga/Ntoroko 1 846, Binza/Busanza 919 (≈30 500/week) — never to quantify delay |
| `reasoning/2026-07-28_future-underreporting.md`, `forecasts/future_underreporting/2026-07-28.csv` | Prior companion, read as a prior and explicitly revised (§5) |

**Note on a mislabelled column.** `national_suspected_cases_under_investigation` in the DRC CSV is not suspected cases: its values (12 122 on 26 July, 13 882 on 27 July, 13 988 on 1 August, 14 466 on 2 August) match exactly the *contacts seen in the previous 24 hours* in `npi_summary.json` L1020. It is used here only as a contact-tracing throughput indicator.

---

## 2. Choice of current week, and the truncation evidence

Week 30 ended Sunday 2026-07-26 (prior run; confirmed in-repo). 2026-07-26 + 7 d = **2026-08-02, a Sunday**, so ISO week 31 = Mon 27 July → Sun 2 August. This is corroborated by INSP itself: reports for 26 and 27 July describe "sustained transmission over **weeks 25 to 30**", while the reports for 30, 31 July, 1 and 2 August all describe "**weeks 26 to 31**" (`context_summary.json` L3477) — the curve rolls over between 27 and 30 July, i.e. week 31 begins Monday 27 July.

**The anchor covers all 7 days of the cohort week.** The last row of the DRC series is 2026-08-02 and the corresponding source is INSP SitRep N°080 with data as of 2 August (`DRC_numerical_data_daily_metadata.json` `insp_fallback`). This is a material change from the prior run, whose anchor (25 July) covered only 6 of week 30's 7 days.

**Both INSP and WHO still flag the latest week as incomplete.** INSP repeats in every report published 31 July – 3 August that "the fluctuations of an epidemic curve showing sustained transmission over weeks 26 to 31 must be interpreted with caution because of notification delays and the progressive consolidation of the data", and on 27 July that "the most recent week of its symptom-onset curve [is] again shaded as potentially incomplete" (L3477). WHO "marks the most recent epidemiological week in its curve as incomplete because of reporting delays" (same line). **WHO's weekly external situation report series stops at report 11, data as of 26 July** (latest `AfroWHO` entry in every `report_history` is `2026-07-26`), so no authoritative weekly source has yet published on week 31 — the authoritative layer is itself right-truncated.

**Named, still-missing week-31 items.** Tshopo's fifth affected health zone, Wanie-Rukula, where the province's seventh confirmed case was confirmed **29 July**, was still excluded from the cumulative counts on 30, 31 July and 1 August "pending harmonisation with the provincial health division" (L3477) — a literal week-31 case not in the week-31 national total. Haut-Uele presented **no alert-management slide** on 1 and 2 August and Tshopo **transmitted no deck at all** on 2 August, so the national alert totals covered only four and then three of the five affected provinces (`npi_summary.json` L448). North Kivu's "reporting completeness remained limited to **25 of its 34 health zones (73.5 %)**" on 2 August (same line).

---

## 3. Arithmetic — how big is the delayed stream? (DRC)

### 3.1 Weekly report-date increments (from `DRC_numerical_data_daily.csv`; weeks end Sunday)

| Epi week | Dates | Cum. cases at week end | Δ cases | Cum. deaths | Δ deaths |
|---|---|---|---|---|---|
| 25 | 15–21 Jun | 1 048 | 240 | 267 | 75 |
| 26 | 22–28 Jun | 1 307 (WHO as-of 28 Jun) | 259 | 377 | 110 |
| 27 | 29 Jun–5 Jul | 1 624 | 317 | 521 | 144 |
| 28 | 6–12 Jul | 1 963 | 339 | 719 | 198 |
| 29 | 13–19 Jul | 2 423 | 460 | 967 | 248 |
| 30 | 20–26 Jul | 3 262 | **839** | 1 437 | **470** |
| **31** | **27 Jul–2 Aug** | **3 802** | **540** | **1 707** | **270** |

Sum of increments 240+259+317+339+460+839+540 = 2 994 = 3 802 − 808 (cumulative on 14 June) ✓. WHO's own weekly deltas match the CSV on every matching date (259/110 to 28 June, 317/144 to 5 July, 839/470 to 26 July), so WHO/INSP are used in preference to Africa CDC wherever they diverge.

### 3.2 Week 30 vs week 31: the batch component collapsed for cases and shrank for deaths

**Week 30 (measured by WHO).** `context_summary.json` L3477: "of the 839 additional confirmed cases and 470 additional confirmed deaths reported since 19 July, **272 cases and 174 deaths were identified through retrospective data reconciliation (batch reporting)** and therefore do not necessarily represent new infections or deaths that occurred during the reporting period".
* batch share of cases = 272/839 = **32.4 %**; of deaths = 174/470 = **37.0 %** (ratio deaths:cases = 1.14)
* residual "genuine" week-30 increments = 839 − 272 = **567** cases and 470 − 174 = **296** deaths. **These are exactly the figures WHO published for the latest week** in its 1 August X post ("the week to 30 July was the highest weekly total so far with 567 cases and 296 deaths", `effectiveness_summary.json` L354) — an independent confirmation of the decomposition.

**Week 31 (assembled by hand from the daily reports).** Own-day notifications from `spread_summary.json` L568: 27 Jul **98** cases / **50** deaths; 30 Jul **73** (narrative 77); 31 Jul **69** / **34**; 1 Aug **74** / **36**; 2 Aug **58** / **37**. No INSP report exists in-repo for 28 or 29 July, and the cumulative moves 3 360 (27 Jul) → 3 605 (30 Jul) = +245 cases, so 28+29 July together = 245 − 73 = **172** cases (86/day).
* Sum of own-day case notifications = 98 + 172 + 73 + 69 + 74 + 58 = **544** against a cumulative increment of **540**. The −4 gap is exactly the 2 August North Kivu downward reclassification: "North Kivu's retained provincial cumulative (414 confirmed cases and 285 deaths) diverges from a simple carry-forward (418 cases and 271 deaths) because of retrospective reclassifications … mainly at Katwa (+6 cases and +14 deaths) and Butembo (−1 case and +2 deaths)" (L3477). **Upward case backfill in week 31 ≈ 0; net −4, i.e. −0.7 % of the week's increment.**
* Deaths: identified retrospective components are +**11** on 27 July (North Kivu, "after an upward harmonisation of 11 deaths across North Kivu health zones", `spread_summary.json` L568), +**7** on 30 July (the Haut-Uele deaths previously "under harmonisation" integrated, province to 53 cases/28 deaths), and +**13** on 2 August. The 2 August figure is derived: INSP reports 37 new confirmed deaths in 24 h but the national cumulative advances 1 657 → 1 707 = **+50**; the 13-unit excess is accounted for exactly by the nine North Kivu "earlier deaths attached retrospectively" (of a 23-unit provincial advance, "only 14 confirmed deaths were recorded in the 24 hours — nine among newly confirmed cases and five in the treatment and transit centres") plus Haut-Uele's "retrospective harmonisation [which] raised its cumulative deaths from 30 to 34" (+4). 9 + 4 = 13 ✓.
* **Death backfill in week 31 = 11 + 7 + 13 = 31 of 270 = 11.5 %.** Genuine week-31 deaths ≈ 270 − 31 = **239**.

**Combining the two weeks:** deaths (174+31)/(470+270) = 205/740 = **27.7 %** batch; cases 272/(839+540) = 272/1 379 = **19.7 %**. **Ratio deaths:cases = 1.41.** Deaths continue to backfill more than cases, consistent with INSP's standing footnote since 25 May that "deaths among confirmed cases are underestimated because diagnostic confirmation is late".

**Reading of the collapse.** The 22 July harmonisation flushed the accumulated *case* backlog (weeks 25–29), and week 31 shows essentially no fresh case dump. But the dump cadence in this outbreak is 2–3 weeks (16 June: +1 case/+25 deaths as backlog; reporting period to 5 July: 77 unallocated cases and 10 deaths retrospectively reallocated; 22 July: +272/+174; 27 July: +11 deaths; 30 July: +7 deaths; 2 August: +13 deaths — intervals of 19 and 17 days between the three large events), so the **next harmonisation is due around mid-August, i.e. horizon +2**. And Africa CDC, quoted by Al Jazeera on 30 July, attributes the ~50 % week-on-week rise in the death toll to "a backlog of cases and deaths that had not yet been confirmed or recorded" (`other_findings_summary.json` L499) — i.e. an unrecorded backlog is still explicitly acknowledged to exist. Cumulative check on that claim: deaths went 1 033 (21 July) → 1 587 (30 July) = **+53.6 %** ✓.

### 3.3 Onset → national-report lag: the pipeline, stage by stage, for week 31

**Front end (onset → alert → investigation), `npi_summary.json` L448.** Alerts managed and % investigated within 24 h: 27 Jul 1 425 (1 263 new + **162** carried over) → 1 142 = 80.1 %; 30 Jul 1 535 (1 465 + 70) → 1 291 = **84.10 %**; 31 Jul 1 641 (1 403 + **238**) → 1 292 = 78.7 %; 1 Aug 1 157 (1 077 + 80) → 1 009 = 87.2 %; 2 Aug 1 265 (1 241 + **15**) → 1 164 = **92.0 %**.
* national week-31 mean = (80.1+84.10+78.7+87.2+92.0)/5 = 422.1/5 = **84.4 %** (week-30 mean 83.2 %)
* Ituri: 66.6, 70.04, 76.8, 86.1, 81.5 → mean = 381.04/5 = **76.2 %**, up from the week-30 mean of (72.8+66.7+64.0+53.8+74.0+85.1... using 20–25 July: 72.8, 66.7, 64.0, 53.8, 74.0, 81.9) = 413.2/6 = **68.9 %**
* carry-over of uninvestigated alerts falls to **15 of 1 265 (1.2 %)** on 2 August, from 162 on 27 July; INSP twice attributes the improvement to "the reduction of investigation carry-overs and the reinforcement of surveillance teams", but also notes on 1 August that "the recovery of the investigation rate rests on a reduced alert volume".
* Against this: Tshopo investigated 33.8 % (24/71) on 30 July and 25.0 % (5/20, on data closed at 30 July) on 1 August; South Kivu 18.2 % (10/55) on 31 July and no report at all on 30 July; Haut-Uele no slide on 1–2 August.

**Middle (sample → result), `context_summary.json` L5870.** North Kivu analyses still under way: 26 (30 Jul), **44** (31 Jul), 4 (1 Aug), 5 (2 Aug) against ~130–150 samples received per day — i.e. the overnight pending fraction falls from ~35 % to ~4 %. South Kivu on 2 August: "**94 % of its samples being analysed within a day of collection**" — the only explicit turnaround statistic in the repo. Ituri throughput 206 (27 Jul), 241 (30 Jul), 238 (31 Jul), 290 (1 Aug), 210 (2 Aug) samples/day with apparent positivity falling 42.2 % → 25.7 / 27.1 / 23.1 / 25.2 % — more testing per case found. WHO counts **19** diagnostic laboratories and testing units operational as of 26 July (16 on 19 July, 1 in mid-May). Offsetting: **Haut-Uele has only 1 of its 13 planned laboratories operational** (Isiro) and on 31 July "received 17 samples of which only eight were analysed"; Tshopo reports non-conforming specimens and samples arriving without investigation forms; STAT/AP (22 July) reports "waits of more than four days for some Ebola test results, with patients leaving facilities before being diagnosed" (`effectiveness_summary.json` L131); WHO still repeats that "laboratory operations continue to face **delayed result reporting**, weak data integration and information-management systems".

**Death ascertainment (the current week's sharpest measurement), `context_summary.json` L9806.** Ituri performed **34 post-mortem swabs against 71 death alerts on 1 August** (47.9 %) and **60 swabs against 99 death alerts on 2 August** (60.6 %) — combined 94/170 = **55.3 % of death alerts swabbed on the day**, so ~45 % waited or were lost, with nine refusals recorded on 2 August (Nia-Nia 5, Mandima 2, Bunia 1, Nyankunde 1) and two on 1 August. North Kivu, by contrast, "swabbed and secured all 42 bodies notified" (2 Aug). Reluctance towards post-mortem sampling, community resistance and **insecurity targeting the burial teams** remains INSP's **first-ranked challenge** in every report of the week "with the stated impact of delayed confirmation, **under-estimation of cases** and disruption of key activities".

**Back end (result → national sitrep).** Same/next day for provinces that transmit; but Haut-Uele's figures were carried forward unchanged in mid-July "because the provincial report had not arrived", Tshopo's alert data on 1 August were "closed at 30 July", and Ituri's health-zone distribution has previously lagged the provincial total by two days. On top sits the DHIS2 cleaning/harmonisation drag that produced the 22 July dump.

**Structural reasons the tail is long.** WHO AFRO, 17 July: "**more than 80 % of new cases were being identified outside known contact lists**" and "approximately **two-thirds of deaths were occurring in communities among people who never reached a health facility**" (`flexible_summary.json` L1089); WHO, 5 July: only **32.4 %** of confirmed cases were ever detected through contact follow-up, cumulatively **15–20 %** attached to a registered contact (L16928). Al Jazeera, 30 July: **63 % of confirmed deaths over the preceding two weeks occurred outside treatment centres**. Contact follow-up on 2 August left **2 062 contacts not seen**, 76.5 % of them in three Ituri zones (Mangala 904 not seen, 43.7 % follow-up; Fataki 122; Bunia 552), with Kambala, Logo and Damas carrying **no listed contacts at all despite cumulative cases** and North Kivu reporting 152 lost to follow-up and **915 never seen** (`npi_summary.json` L1020). Care avoidance is measurable in a non-Ebola metric: maternal deaths in Ituri occurring outside health centres rose from **9.1 % to 17.4 %** between the pre-outbreak baseline and 25 May–19 July (`other_findings_summary.json` L535), and nine of twelve health posts in one Djugu health area closed (`effectiveness_summary.json` L307).

**Documentation completeness of the curve itself** (`context_summary.json` L10571, INSP analyses for 27 July): the notification-week epidemic curve covers **2 931 of 3 360** confirmed cases (87.2 %), the **symptom-onset curve only 2 567 (76.4 %)**, the age/sex pyramid 2 837, and the **mortality pyramid only 864 of the confirmed deaths (58.1 %)**. Historically 232/311 suspected and 28/48 confirmed had an onset date on 22 May, 481/550 on 7 June, and 592/808 had a report date on 14 June (L7701).

**Direct measured onset→report interval anywhere in the repo:** Uganda's last case — onset 15 June, entered Uganda 19 June, isolated 20 June, **reported 21 June = 6 days** — and that was a border detection with <24 h turnaround. DRC's pipeline is slower at every stage; the outbreak's own detection ran signal 5 May → notification 8 May → confirmation 14–15 May.

### 3.4 The delay PMF actually used (DRC)

Onsets are taken as uniform over the 7 days of week 31 (Mon = 1 … Sun = 7). A case with onset on day *d* is in the week-31 report iff its onset→national-report lag *L* ≤ 7 − *d*, so the in-week share is (1/7)·Σ_{d=1..7} F(7−d). From the stage arithmetic above — onset → care-seeking/death ~3–4 d, alert → investigation ~1 d (84.4 % within 24 h), sample → result ~1–2 d (NK pending down to 4 %, SK 94 % within a day, Ituri proximity labs), result → sitrep ~1 d — I use a lag CDF conditional on eventual report with **median ≈ 8 days** for cases:

F(0)=0.01, F(1)=0.04, F(2)=0.10, F(3)=0.18, F(4)=0.27, F(5)=0.36, F(6)=0.45, F(7)=0.53, F(8)=0.60, F(9)=0.65, F(10)=0.70, F(11)=0.735, F(12)=0.765, F(13)=0.79, F(14)=0.81, F(21)=0.91, F(28)=0.955, F(35)=0.975 (linear interpolation between anchors).

* week 0 = (1/7)[F(6)+F(5)+F(4)+F(3)+F(2)+F(1)+F(0)] = (1/7)(0.45+0.36+0.27+0.18+0.10+0.04+0.01) = 1.41/7 = **0.201**
* week +1 = (1/7)Σ_d [F(14−d)−F(7−d)] = (1/7)(0.34+0.405+0.465+0.52+0.55+0.56+0.52) = 3.36/7 = **0.480**
* week +2 = (1/7)(0.108+0.120+0.135+0.155+0.190+0.225+0.280) = 1.213/7 = **0.173**
* week +3 = (1/7)(0.052+0.059+0.068+0.077+0.085+0.093+0.100) = 0.534/7 = **0.076**
* week +4 = (1/7)(0.0225+0.026+0.029+0.032+0.036+0.040+0.045) = 0.2305/7 = **0.033**
* beyond +4 = 1 − 0.963 = **0.037**

**Calendar effect worth isolating.** With the same CDF but a 6-of-7-day window (last week's anchor geometry) the in-week share would be (1/7)[F(5)+F(4)+F(3)+F(2)+F(1)+F(0)+0] = 0.96/7 = **0.137**. The single extra reporting day of this week's anchor therefore raises on-time capture by ≈0.064 in absolute terms (≈+47 % relative) — a purely calendrical reason why this week's `unreported_this_week` must be lower than last week's, before any epidemiology.

Because the late stream still arrives in harmonisation lumps and the next one is due around mid-August (§3.2), I move ≈0.05 of mass from +1 into +2/+3/+4 and thin the tail slightly (the 22 July flush removed the standing case backlog). PMF used, conditional on the case ever being reported:

**Cases (DRC): w = (0.200, 0.430, 0.210, 0.090, 0.040), beyond +4 = 0.030**

For deaths the same logic applies with (i) a slightly longer median (~9 d) because the mortality pyramid documents only 58.1 % of deaths, because retrospective attribution of deaths among already-confirmed cases (Katwa +14, Haut-Uele 30→34, nine NK "earlier deaths attached retrospectively") runs for weeks, and because only 55.3 % of Ituri death alerts were swabbed on the day; partially offset by (ii) "**same-day co-reporting of cases and deaths was common**" (medRxiv, 30 July, `flexible_summary.json` L1143), since a community death and its case enter together via the post-mortem swab. Scaling the +2..+tail mass by the measured 1.41 deaths:cases batch ratio:

**Deaths (DRC): w = (0.180, 0.395, 0.220, 0.105, 0.050), beyond +4 = 0.050**

### 3.5 The eventually-reported fraction R (the bridge to permanent undercount)

`other_findings_summary.json` L101: Al Jazeera (25 July) reports the **WHO Director-General warning actual cases could be more than double** government figures; STAT/AP (22 July) reports **WHO estimating the true scale at two to four times** official figures. That brackets the ever-reported case fraction at R ≈ 0.25–0.50. I use **R_cases = 0.46** (≈2.2×, the optimistic end) because part of the cumulative reported-vs-true gap in this outbreak is *not-yet-reported* rather than never-reported and must not be double-counted here, and because the week-31 evidence is of a pipeline that has caught up (no case dump, 19 labs, NK overnight pending 4 %, alert carry-over 1.2 %). This is a touch above the prior run's 0.45.

Deaths are more visible than cases (bodies, death alerts, post-mortem swabbing: North Kivu swabbed all 33 and all 42 bodies notified on 1 and 2 August) but community deaths released unswabbed are permanently lost: **R_deaths = 0.62**. Consistency check via the CFR identity: reported cumulative CFR = 1 707/3 802 = **44.9 %**; true CFR = 44.9 % × R_c/R_d = 44.9 % × 0.46/0.62 = **33.3 %** — a plausible BDBV CFR, whereas the reported 44.9 % (up from 25.5 % on 21 June) is inflated exactly as expected when the missed cases are the mild and surviving ones.

---

## 4. Mapping the PMF to the reported quantities (DRC)

`unreported_this_week = 1 − R·w0`; `late_report_+k = R·w_k`; `still_unreported_+k = unreported − Σ_{j≤k} late_+j`.

**DRC cases (R = 0.46):**
on-time = 0.46 × 0.200 = 0.092 ⇒ **unreported_this_week = 0.908**
late: +1 = 0.46×0.430 = **0.198**; +2 = 0.46×0.210 = **0.097**; +3 = 0.46×0.090 = **0.041**; +4 = 0.46×0.040 = **0.018** (Σ = 0.354)
still: +1 0.710, +2 0.613, +3 0.572, **+4 0.554**
cross-check: R·tail + (1−R) = 0.46×0.030 + 0.54 = 0.014 + 0.540 = **0.554** ✓; Σ late + still_+4 = 0.354 + 0.554 = 0.908 ✓

**DRC deaths (R = 0.62):**
on-time = 0.62 × 0.180 = 0.112 ⇒ **unreported_this_week = 0.888**
late: +1 = **0.245**; +2 = **0.136**; +3 = **0.065**; +4 = **0.031** (Σ = 0.477)
still: +1 0.643, +2 0.507, +3 0.442, **+4 0.411**
cross-check: 0.62×0.050 + 0.38 = 0.031 + 0.380 = **0.411** ✓; 0.477 + 0.411 = 0.888 ✓

### Implied counts (context only, not the deliverable)

The convolution `report-date increment in week v = Σ_k w_k · E_{v−k}` (E = eventually-reported occurrence-week cohort) can be checked against the observed week-31 increments.

* **Deaths — a clean check.** Using WHO's genuine weekly deaths as cohort proxies (E_27 = 144, E_28 = 198, E_29 = 248, E_30 = 296) and E_31 = 250: 0.180×250 + 0.395×296 + 0.220×248 + 0.105×198 + 0.050×144 = 45.0 + 116.9 + 54.6 + 20.8 + 7.2 = **244.5** against the observed genuine 239 (within 2 %). So E_31 ≈ 240–260 eventually-reported deaths; on-time in week 31 ≈ 0.180 × 250 = **45**; late ≈ **+1 99, +2 55, +3 26, +4 13** (Σ ≈ 193); implied true week-31 deaths ≈ 250/0.62 ≈ **400**, of which ≈0.411 × 400 ≈ **165** still missing after +4.
* **Cases.** With a plateauing cohort (g ≈ 1.15/week) and E_31 = 600: 0.200×600 + 0.430×576 + 0.210×500 + 0.090×430 + 0.040×370 = 120 + 248 + 105 + 39 + 15 = **526** against the observed 540. Allowing for the 2-week average (839+540)/2 = 690/week the cohort could be as high as ~780, so E_31 ≈ **540–780**, centre ≈ 650: on-time ≈ **130**; late ≈ **+1 280, +2 137, +3 59, +4 26** (Σ ≈ 500); implied true week-31 cases ≈ 650/0.46 ≈ **1 410**, of which ≈0.554 × 1 410 ≈ **780** still missing after +4.
* Sanity: implied true week-31 CFR ≈ 400/1 410 = **28 %**, against the 33 % from the CFR identity in §3.5 — consistent within the uncertainty, and far better reconciled than in the prior run, precisely because week 31 has almost no dump inflating the death path. **Treat all counts as order-of-magnitude; the deliverable is the fractions.**

### Interval construction

The dominant driver is R (WHO's 2×–4× range, widened at the optimistic end to 0.27–0.62 for cases and 0.44–0.78 for deaths to allow for the delay/permanent split), the secondary driver the in-week share w0 (0.15–0.30 for cases, 0.13–0.27 for deaths, reflecting whether the median lag is nearer 6 or nearer 11 days), and for the +1..+4 split the timing of the next harmonisation lump (w1 0.30–0.52, w2 0.12–0.34 for cases). Bands are the products of those ranges at the corresponding quantiles, rounded and checked for `lo90 ≤ lo50 ≤ median ≤ hi50 ≤ hi90` and for `still_unreported` non-increasing in k at **every** quantile column. `late` and `still` bands are anti-correlated by construction (a faster pipeline means larger `late` and smaller `still`), so each row's band is a marginal, not a joint scenario.

---

## 5. What changed against the 2026-07-28 prior, and why

| | prior (week 30, anchor 25 Jul) | this run (week 31, anchor 2 Aug) |
|---|---|---|
| DRC cases `unreported_this_week` | 0.948 | **0.908** |
| DRC deaths `unreported_this_week` | 0.935 | **0.888** |
| DRC cases `still_+4` | 0.573 | **0.554** |
| DRC deaths `still_+4` | 0.430 | **0.411** |
| DRC cases in-week share w0 | 0.115 | 0.200 |

Five traceable reasons for the downward revision of `unreported_this_week`:
1. **Anchor geometry.** The anchor now covers 7/7 days of the cohort week instead of 6/7; with an unchanged lag CDF that alone lifts w0 from 0.137 to 0.201 (§3.4).
2. **The case backlog was flushed and no new one has surfaced.** Batch share of the weekly case increment fell from **32.4 % (272/839)** in week 30 to **≈0 % (net −4/540)** in week 31.
3. **Front-end timeliness improved.** Ituri's 24-h alert-investigation rate rose from a week-30 mean of 68.9 % to **76.2 %**, national from 83.2 % to **84.4 %** and to **92.0 %** on 2 August, with carry-over down to **15 alerts (1.2 %)** from 162.
4. **Laboratory turnaround improved.** North Kivu's overnight pending analyses fell from 44 (31 Jul) to 4–5 (1–2 Aug) of ~130–150 received/day; South Kivu analysed **94 % of samples within a day of collection**; 19 laboratories operational.
5. **R nudged up** from 0.45 to 0.46 for cases for the same reason.

Reasons the revision is only moderate, not large: the death batch component is still **11.5 %** of the weekly increment; Africa CDC still describes an unconfirmed/unrecorded backlog (30 July); Haut-Uele and Tshopo dropped out of the national alert totals on 1–2 August and Wanie-Rukula's 29 July case is still excluded from the cumulative counts; North Kivu reported from only **73.5 %** of its health zones on 2 August; and only **55.3 %** of Ituri death alerts were swabbed on the day.

---

## 6. Uganda — a contingency profile, not a measurement

**Status.** Uganda's Ministry of Health **declared the outbreak over on 28 July 2026** (Africa CDC brief No. 71, published 28 July; repeated in briefs No. 74–76 for 30, 31 July and 1 August, which retain Uganda's figures "only as historical cumulative totals"); `spread_summary.json` L2635 sets `status: "ended"`. The declaration's basis is disputed in-repo — Al Jazeera (28 July) counts the 42 days from the 16 June discharge of the last locally-acquired case, Xinhua (28 July) says the last patient was discharged 16 July and the ministry justified an **early** declaration, and earlier screened reporting said a countdown from 16 July would end around 27 August (`other_findings_summary.json` L474) — but the fact of the declaration is not.

**Week-31 data.** 0 new confirmed cases on every day from 22 June to 28 July (`numerical_data_uganda_cases.csv`); the 2026-07-21 and 2026-07-28 snapshot rows are byte-identical (20 confirmed cases, 2 deaths, **0 contacts under follow-up**, 0 current admissions, 604 alerts / 594 verified = 98.3 %, **2 482 persons tested** — unchanged, so 0 additional tests in the week — 5 465 travellers screened), and the metadata records `dashboard_updated_relative: "Updated 7 days ago"`. Cumulative positivity 20/2 482 = **0.81 %**. Uganda's expected TRUE week-31 cohort is therefore **<1 case**, and a ratio to a zero denominator is undefined.

**Accordingly the Uganda rows are a conditional profile:** the completeness that would apply *if* an undetected importation had occurred in Uganda during 27 July – 2 August. They should not be read as a claim that Uganda has current transmission.

**Delay PMF.** Built from Uganda's single measured interval (onset 15 June → reported 21 June = **6 days**, and that with active border screening), the documented malaria-misdiagnosis delay for case 2, four operational laboratories with mobile units at Bwera and Arua keeping **turnaround under 24 h**, and 98.3 % alert verification — but lengthened to a **median ≈7 days** because the response has stood down: 0 contacts under follow-up (so the contact channel that found several earlier cases no longer exists), all 831 contacts discharged, the dashboard frozen, and residual public distrust of the ministry recorded after the declaration (`acceptance_summary.json` L747). Convolving as in §3.4: w0 = 1.76/7 = 0.251, +1 = 3.405/7 = 0.486, +2 = 1.312/7 = 0.187, +3 = 0.275/7 = 0.039, +4 ≈ 0.014, tail ≈ 0.023. PMF used, **cases w = (0.250, 0.480, 0.185, 0.040, 0.015), tail 0.030** — fast, front-loaded 1–2-week catch-up, the opposite shape from DRC's harmonisation drag. **Deaths w = (0.215, 0.455, 0.220, 0.050, 0.015), tail 0.045**: a fatal case would be confirmed with the death, but 1 of Uganda's 3 deaths in WHO's count is a *probable* death, so classification adds a small lag.

**R.** An importation would be highly visible (all suspected cases were reclassified so only confirmed are reported; 2 482 tests for 20 cases), so **R_cases = 0.72** and **R_deaths = 0.70** — far above DRC's, but well short of 1 because the residual risk group is cross-border truckers and informal crossers who may return to DRC before detection (and would then be counted as DRC, never Uganda), with WHO and Africa CDC repeating that "sustained mobility keeps cross-border risk high" along the Ariwara–Aru–Mahagi corridor, against weekly PoE volumes into Uganda of ≈30 500 passengers.

**Resulting values:** cases `unreported_this_week` = 1 − 0.72×0.250 = **0.820**; late +1 0.346, +2 0.133, +3 0.029, +4 0.011 (Σ 0.519); still +1 0.474, +2 0.341, +3 0.312, **+4 0.301** (check 0.72×0.030 + 0.28 = 0.302 ✓). Deaths `unreported_this_week` = 1 − 0.70×0.215 = **0.850**; late +1 0.319, +2 0.154, +3 0.035, +4 0.011 (Σ 0.519); still +1 0.531, +2 0.377, +3 0.342, **+4 0.331** (check 0.70×0.045 + 0.30 = 0.332 ✓). Intervals are much wider than DRC's because the denominator is hypothetical and the post-declaration surveillance posture is untested. **Implied late counts ≈ 0 cases and 0 deaths.**

---

## 7. Uncertainties

* **R dominates the level.** The 90 % intervals on `unreported_this_week` (DRC cases 0.845–0.960) and above all on the +4 residual (0.370–0.775) are driven mainly by WHO's unresolved 2×–4× range; the 4× end gives on-time capture of only 0.05 and a residual near 0.77.
* **The +1..+4 split is the least certain part of the product.** Harmonisation is calendar-driven and lumpy, not smooth: the three large events fell 19 and 17 days apart, so the next one plausibly lands at +2 (9–16 August) but could land at +1 or +3, moving ~0.05–0.08 between `late_+1..+2` and `late_+3..+4` without changing `unreported_this_week`.
* **No line-level onset data.** Onset dates are missing for a documented **23.6 %** of DRC confirmed cases (2 567 of 3 360 on the onset curve) and the mortality pyramid covers only **58.1 %** of deaths, so the 8–9-day median lag is inferred from pipeline stages plus Uganda's single measured 6-day interval — not from an empirical delay distribution. A case that never receives an onset date never joins any onset week; that structural loss sits inside the +4 residual here, not in the recoverable part.
* **Confounders in both directions.** Testing scale-up (19 laboratories, Ituri throughput up to 290 samples/day, positivity down 42 %→25 %) simultaneously accelerates catch-up *and* surfaces older backlog, so late reports at +1..+2 will mix true week-31 cases with pre-week-31 cases. Re-samplings inflate reported positives without adding cases (Ituri: 10 on 30 July, 11 on 31 July, 18 on 1 August, 18 on 2 August), and reclassification can move counts **down** (2 August North Kivu −4 cases). Pulling the other way: Haut-Uele and Tshopo dropped out of the national alert totals on 1–2 August, North Kivu reported from only 73.5 % of its zones, three Ituri zones list no contacts despite cumulative cases, 2 062 contacts went unseen on 2 August, and burial-team insecurity remains INSP's first-ranked challenge.
* **A plateau that may not be one.** Week-31's 540 cases sit below week-30's dump-adjusted 567. A medRxiv preprint (17 July) argues that a flat case count with a rising death-to-case ratio indicates a **"detection ceiling"** — saturated ascertainment — rather than a true turning point (`flexible_summary.json` L358). If that reading is right, `unreported_this_week` sits nearer the upper end of the interval given here.
* **Uganda's denominator.** With the outbreak declared over and an expected true cohort of ~0, the Uganda fractions are a contingency profile for a fresh importation, not a measurement.
* **Distinct from permanent undercount.** `still_unreported_+4` (DRC 0.554 cases / 0.411 deaths; Uganda 0.301 / 0.331) is the **handover point** to the separately-estimated permanent undercount, not itself that estimate. A thin tail (0.030 of eventually-reported cases, 0.050 of deaths) is expected to arrive *after* +4 in later harmonisations and is included inside the +4 residual.
