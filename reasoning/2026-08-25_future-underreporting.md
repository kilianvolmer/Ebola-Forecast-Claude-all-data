# Reporting-delay / backfill nowcast — 2026 Bundibugyo (BDBV) outbreak, DR Congo (+ Uganda contingency)

**forecast_date:** 2026-08-25 (from run context; no clock available)
**current reporting week (cohort assessed):** ISO/epi **week 34 = Mon 2026-08-17 → Sun 2026-08-23**, `current_week_ending = 2026-08-23`
**anchor_date:** **2026-08-22** — INSP SitRep **N°0100**, data for the reporting day of 22 August 2026 (`DRC_numerical_data_daily_metadata.json` `insp_fallback`: `post_url .../sitrep-n0100-mvebdb-22-08-2026/`, `pdf_url .../100.pdf`, `report_number "100"`), whose narrative values (**5 514 cases / 2 642 deaths**) are given in `spread_summary.json` L723. Uganda shares the anchor date only nominally; its own dashboard is frozen at **2026-07-28** (see §6).
**Horizons:** +1 = 2026-08-30, +2 = 2026-09-06, +3 = 2026-09-13, +4 = 2026-09-20

**What this is.** A nowcast of *recoverable* reporting delay for the most recent occurrence week (cases by symptom-onset week, deaths by week of death). `unreported_this_week` = the fraction of that week's TRUE cases/deaths absent from the week-34 report as it stands at the anchor; `late_report_fraction` = the incremental fraction arriving as late reports in each of the next four weeks; `still_unreported_fraction_+4` = the residual, which is **the bridge to the separately-estimated permanent undercount**, not that estimate itself. This is **not** a four-week count forecast.

**Countries.** **DRC** is the only country with active/ongoing transmission: `spread_summary.json` DRC country record L720–721 gives `status: "active"`, `last_confirmed_case_date: 2026-08-22`; the outbreak covers **six** provinces (Haut-Uélé, Ituri, North Kivu, South Kivu, Tshopo, Bas Uélé) and **57 of 151 health zones** (37.7%) after Viadana (Bas Uélé, 18 Aug) and Mutwanga (North Kivu, 21 Aug) were added inside the cohort week.
**Uganda is included as an explicitly conditional contingency, not as an affected country.** `spread_summary.json` Uganda country record L3239–3240 reads `status: "ended"`, `last_confirmed_case_date: 2026-06-21`; Uganda's MoH declared the outbreak over on **28 July 2026** and Africa CDC briefs No. 74–83 retain Uganda's 20 cases / 2 deaths "only as historical continental totals … not included in DRC operational indicators". Uganda's expected TRUE week-34 cohort is ~0 and its rows are the completeness profile that **would** apply to a fresh undetected importation in that week (§6).
**Excluded as single imported / medevac-only cases with no local transmission:** France (physician evacuated 23 June) and the unnamed European destination of the aid worker medevaced 12 July (`spread_summary.json` DRC record; Africa CDC briefs 14–17 July).

---

## 1. Sources actually read for this run

| File | What was used |
|---|---|
| `data/processed/DRC_numerical_data_daily.csv` | Daily national cumulative series through the row dated **2026-08-22**; rows 2026-08-18, 21 and 22 carry **column mis-assignments** (integrity note 1) |
| `data/processed/DRC_numerical_data_daily_metadata.json` | GitHub series `latest_date 2026-08-20 = 5 375` cases / `2 557` deaths / `1 167` recovered; `insp_fallback` for **2026-08-22** (SitRep N°0100); gap-fallbacks for 2026-08-16 (N°094), 18 (N°096), 21 (N°099), 22 (N°0100), and the earlier mis-parsed rows |
| `data/spread-summaries/spread_summary.json` | L660–713 `report_history` (INSP files through `2026-08-22_INSP_report.pdf`, each dated **D+1**); **L723 DRC country record** — daily SitRep N°094–N°0100 narratives for reporting days 16 → 22 August with cumulative, 24-hour and community-vs-CTE death figures, the Viadana (18 Aug) and Mutwanga (21 Aug) extensions, the **Tshopo +1 retrospective case of 19 August** and the **Haut-Uélé +1 data-correction case of 22 August**; **WHO weekly external situation report 14, data as of 16 August** (5 021 / 2 378; "564 cases and 314 deaths in the last 7 days"; 1 759 / 941 over 27 Jul–16 Aug); L3234–3242 Uganda country record (`ended`) |
| `data/context-summaries/context_summary.json` | L3987 harmonisation / revision / internal-inconsistency history **through 20 August** (Ituri treatment-centre deaths "to be allocated": 84 → 98 → 130 → **187** → **206**); L4631 contact follow-up day by day **through 22 August**; L5095 point-of-entry alert handling and reporting completeness **through 22 August**; L6925 laboratory throughput and positivity **through 20 August**; L8971 onset-date coverage of the epidemic curve; L2717 security / burial-team access **through 18 August**; L21870 Africa CDC contact-identification denominator; L22091 Bas-Uele surveillance transmission **through 22 August**; **L22330 pillar-level reporting completeness 16 → 22 August** |
| `data/npi-summaries/npi_summary.json` | L588 alert volumes, verification, validation and investigation rates for every reporting day **16 → 22 August**, plus the Africa CDC/WHO corroboration for 16 August |
| `data/web_research/other_findings_summary.json` | **L257 the new detection estimate — AP via The Canadian Press News, 21 August 2026, Africa CDC's Yap Boum: "only 30 to 40 percent of cases have been detected", the outbreak "could be three times the currently known size"**, alongside the older WHO "more than double" / "two to four times"; L780 WHO-vs-government cumulative discrepancies; L895 Africa CDC backlog caveat on a weekly jump |
| `data/web_research/effectiveness_summary.json` | L340 waits >4 days for some test results, MSF "hundreds of samples awaiting analysis"; **L1147 community-death share — AP/Canadian Press 21 Aug (97% of deaths reported on 17 Aug outside CTEs) and RFI/PressAfrik 23 Aug (">60% cumulative")**; L1983 the mid-August pay strike closing Kasenyi (12 Aug) and Nizi (13 Aug); **L2294 WHO surge of 100 epidemiologists + 500 community health agents announced 18–19 August**; L2474 the 100-day assessment of 23 August |
| `data/web_research/acceptance_summary.json` | **L1809 the renewed wave of attacks on response teams 17–19 August** (machete attack on a swabbing team at Butembo 17 Aug; Beni and Irumu 19 Aug; Ugandan Red Cross convoy attacked in Ituri 17 Aug; two volunteers injured at a Haut-Uélé burial 18 Aug; two ambulances burned at Aru; Red Cross tally of nine volunteers injured) |
| `data/web_research/flexible_summary.json` | L416 "detection ceiling" preprint; L935 epiforecasts nowcast (described; no numeric ascertainment); L2352 Preprints.org 3 August (laboratory indicators reconstructed from only **68 of 77** expected daily sitreps through 30 July); L2901 medRxiv 12 August back-calculation (transmission onset 19 April, 16 days before the WHO alert) |
| `data/processed/uganda/numerical_data_uganda_metadata.json` | `dashboard_as_of_date: 2026-07-28`, `dashboard_updated_relative: "Updated 28 days ago"`, 20 cases, **`latest_total_persons_tested: "3525"`** |
| `data/processed/uganda/numerical_data_uganda_numerical_values.csv` | 2026-07-21 row 2 482 tested; 2026-07-28 row **3 525** tested — a **+1 043 (+42.0%) upward revision to a fixed as-of date** against the 2 482 recorded for the same date in the 2026-08-18 companion (§6) |
| `data/processed/uganda/numerical_data_uganda_cases.csv` | Daily series ends **2026-07-28**, 0 new / 20 cumulative |
| `data/raw/bdbv2026_mobility_data/README_bdbv2026_mobility_data.md` and `data/cross-border-movements/processed/cross_border__poe_passengers__static.csv` | Reviewed in full; manifest `checked_at 2026-07-27T00:18:32Z`, **unchanged for a fifth run and carrying no reporting-timeliness signal** (IDP ends 2025-12-22, Flowminder OD is a Mar/Apr 2026 snapshot, short-trip annexes stop 2026-05-24, PoE volumes are undated static means). Used only for *why* delay is long in border/mining zones — weekly PoE passengers into Uganda: Kamango/Busunga 9 158, **Mutwanga/Mpondwe 7 326**, Mahagi/Goli 4 150, Aru/Vurra 3 964, Ariwara/Odramacaku 3 137, Boga/Ntoroko 1 846, Binza/Busanza 919 → **30 500/week**. Newly relevant this week: **Mutwanga became an affected health zone on 21 August**, and it is the DRC-side zone of the second-busiest crossing into Uganda. Never used to quantify delay. |
| `reasoning/2026-08-18_future-underreporting.md`, `forecasts/future_underreporting/2026-08-18.csv` | Prior companion, read as a prior, calibrated against (§5) and explicitly revised |

**Two data-integrity notes that matter for the arithmetic.**
1. **The daily CSV's cumulative-cases column is contaminated on 18, 21 and 22 August.** The `2026-08-18` row puts 2 476 in `national_cumulative_recovered_cases` — that is SitRep N°096's cumulative **deaths** (bracketed by 2 420 on 17 Aug and 2 516 on 19 Aug). The `2026-08-21` row reads cases = 2 606 and recovered = 5 458, i.e. **cases and deaths swapped**: SitRep N°099 gives 5 458 cases / 2 606 deaths. The `2026-08-22` row reads cases = 2 642 and recovered = 1 200; 2 642 is SitRep N°0100's cumulative **deaths**, and the CSV carries **no cases value at all for 22 August**. The metadata confirms the mis-mapping (`insp_fallback` for 2026-08-22 lists only `national_cumulative_confirmed_cases: "2642"` and `national_cumulative_recovered_cases: "1200"`). **All weekly arithmetic below uses the INSP sitrep values keyed to reporting day from `spread_summary.json` L723** — WHO/INSP over the scraper.
2. **The earlier deaths↔recovered swap (12–14 Aug) and the mis-parsed 2026-08-06 row persist** and are discarded exactly as in the previous run.

---

## 2. Choice of current week, and the truncation evidence

**Week arithmetic.** The previous run established that 2026-08-10 is the Monday opening ISO week 33 (days from 2025-12-29 to 2026-08-10 = 224 = 32 × 7). Hence **2026-08-17 is the Monday opening week 34** and **2026-08-23 is its Sunday**; 2026-08-22 is a Saturday and 2026-08-25 a Tuesday. The cohort is again the most recent **completed** occurrence week.

**The anchor covers 6 of the cohort week's 7 days — the same geometry as last run.** Reports exist for reporting days Mon 17 (N°095), Tue 18 (N°096), Wed 19 (N°097), Thu 20 (N°098), Fri 21 (N°099) and Sat 22 August (N°0100). **Sunday 23 August has no report at all** in this repo. `spread_summary.json` L660–713 shows the publication rule exactly: the file for reporting day D carries `date_report` D+1 in every case from 15 to 22 August. The last item is `date_report 2026-08-23 → 2026-08-22_INSP_report.pdf`. One of the seven occurrence days therefore contributes **structurally zero** to the horizon-0 report.

**Last week's missing Sunday landed one day later — measured.** The 2026-08-18 run's anchor (15 Aug) also missed a Sunday (16 Aug). SitRep **N°094 for reporting day 16 August was published on 17 August** and added **+76 cases and +53 deaths**. That is a directly observed confirmation that the missing anchor day is **delay, not loss**, and it is the single strongest justification for a large `late_+1`. It also calibrates the Sunday effect (§3.1).

**The authoritative weekly layer reaches only week 33, and even there it is truncated.** WHO's weekly external situation report **14, data as of 16 August** (`spread_summary.json` L723) gives cumulative 5 021 / 2 378 and states that "**564 confirmed cases and 314 confirmed deaths were notified in the last 7 days**". But its own cumulative implies a 10–16 August increment of **5 021 − 4 381 = 640** cases and **2 378 − 2 011 = 367** deaths. The shortfall is **exactly the 16 August daily increment (76 cases, 53 deaths)**, i.e. WHO's weekly count is one day short of its own cumulative. Its 21-day windows are *not* truncated in the same way — 1 759 = 5 021 − 3 262 ✓, 941 = 2 378 − 1 437 ✓, and the preceding 21-day pair 1 638 = 3 262 − 1 624 ✓, 916 = 1 437 − 521 ✓ — so the truncation is specific to the most recent week. **Measured right-truncation of the authoritative weekly layer: 76/640 = 11.9 % of cases and 53/367 = 14.4 % of deaths absent from the week's own headline figure.** Week 34 has no weekly source at all.

**Named week-34 items still missing or unreconciled** (from `context_summary.json` L3987, L4631, L5095, L22091, L22330 and `npi_summary.json` L588):
* **Ituri treatment-centre deaths awaiting allocation by health zone rose from 130 (15 Aug) to 187 (19 Aug) to 206 (20 Aug)** — +76 in five days, a 58 % increase in a pool that is counted nationally but not yet attributed.
* **On 22 August eight Ituri health zones did not transmit their contact-follow-up data**; the province's contacts-to-follow fell from 13 629 to 6 940 and the national denominator from 23 492 to 17 127 — a **27 % collapse of the surveillance denominator on the anchor day itself**.
* **Haut-Uélé transmitted no alert data on 19 August**, so the national alert table covered five provinces; Haut-Uélé and Tshopo transmitted no point-of-entry data on 19 August; the PoE table covered only Ituri, North Kivu and South Kivu on 20 and 21 August.
* PoE reporting completeness on 22 August: **Haut-Uélé 45 % (5 of 11), South Kivu 55.5 %, Tshopo 77.3 %, Bas-Uélé 42.1 % (8 of 19)**; only **36.0 % (9 of 25)** of strategic points of entry functional nationally.
* Infection-prevention reporting covered only 9 of Ituri's 14 health zones on 16–18 August and 7 of North Kivu's 12 on 17, 19, 20 and 22 August; the security pillar received no data from North Kivu, Ituri, Haut-Uélé or Tshopo on 18 August; community-feedback reporting fell to 19 % of affected zones (from 23 %).
* **Two retrospective additions inside the week**: Tshopo's cumulative raised from 14 to 15 by harmonisation (19 Aug) and one Haut-Uélé case added by data correction (22 Aug), explicitly *not* counted among that day's 55 confirmations.
* **Six Haut-Uélé points of control on strike for want of remuneration** throughout 17–22 August (five still on strike on 22 August), on top of the Kasenyi (12 Aug) and Nizi (13 Aug) treatment-centre closures that have not been reported as resolved.
* An independent reconstruction found only **68 of 77 expected daily national sitreps** retrievable through 30 July (`flexible_summary.json` L2352) — ~12 % missingness in the daily stream itself.

---

## 3. Arithmetic — how big is the delayed stream? (DRC)

### 3.1 Weekly report-date increments (weeks end Sunday; INSP sitrep values by reporting day)

| Epi week | Dates | Cum. cases at week end | Δ cases | Cum. deaths | Δ deaths |
|---|---|---|---|---|---|
| 30 | 20–26 Jul | 3 262 | 839 | 1 437 | 470 |
| 31 | 27 Jul–2 Aug | 3 802 | 540 | 1 707 | 270 |
| 32 | 3–9 Aug | 4 381 | 579 | 2 011 | 304 |
| 33 | 10–16 Aug | **5 021** | **640** (complete) | **2 378** | **367** (complete) |
| **34** | **17–23 Aug** | **5 514 (as of Sat 22 Aug)** | **493 in 6 of 7 days** | **2 642** | **264 in 6 of 7 days** |

Week 33 day by day (N°088–094): +68, +117, +99, +62, +116, +102, **+76** = **640** ✓ = 5 021 − 4 381. Deaths +50, +67, +56, +30, +58, +53, +53 = **367** ✓.

Week 34 day by day (SitReps N°095–N°0100, cumulative differences with the narrative 24-hour figure in brackets):

| Reporting day | Cum. cases | Δ cases | Cum. deaths | Δ deaths | Community / CTE deaths | Narrative note |
|---|---|---|---|---|---|---|
| Mon 17 Aug (N°095) | 5 105 | +84 (84) | 2 420 | +42 | 29 / 13 | Ituri 52, NK 26, Haut-Uélé 6; Ituri only 61.9 % of the day's cases |
| Tue 18 Aug (N°096) | 5 208 | +103 (103) | 2 476 | +56 | 35 / 21 | **Viadana (Bas Uélé) newly affected → 56 zones** |
| Wed 19 Aug (N°097) | 5 290 | +82 (**81 + 1 retrospective**) | 2 516 | +40 | 23 / 17 | Tshopo harmonised 14 → 15 cases; Haut-Uélé transmitted no alert data |
| Thu 20 Aug (N°098) | 5 375 | +85 (85) | 2 557 | +41 | 18 / 23 | PoE table covers 3 provinces only |
| Fri 21 Aug (N°099) | 5 458 | +83 (83) | 2 606 | +49 | 27 / 22 | **Mutwanga (North Kivu) newly affected → 57 zones** |
| Sat 22 Aug (N°0100) | 5 514 | +56 (**55 + 1 data-correction case**) | 2 642 | +36 | 23 / 13 | 8 Ituri zones did not transmit contact data; alert volume down to 1 164 |

Sums: 84+103+82+85+83+56 = **493** = 5 514 − 5 021 ✓. 42+56+40+41+49+36 = **264** = 2 642 − 2 378 ✓.
Daily means over the 6 observed days: **82.2 cases/day** (week 33 Mon–Sat: 564/6 = 94.0) and **44.0 deaths/day** (week 33 Mon–Sat: 314/6 = 52.3).

**The missing Sunday, calibrated rather than flat-scaled.** Observed Sunday increment ÷ the same week's Mon–Sat mean: week 30 62/129.5 = **0.48**; week 31 54/81.0 = **0.67**; week 32 87/82.0 = **1.06**; week 33 76/94.0 = **0.81** — mean 0.755, median ~0.74. Last run assumed a flat 1.00 and over-predicted week 33 by 2.8 % (658 predicted vs 640 actual), so this run applies **0.81** (the most recent observation): Sunday 23 Aug ≈ 82.2 × 0.81 ≈ **67 cases**, giving a week-34 report-date increment of ≈ **560 cases**. For deaths the same ratios are 0.44, 1.36, 1.21 and 1.01 — mean ~1.005, so Sunday ≈ 44.0 × 1.01 ≈ **44 deaths**, total ≈ **308**. These are used only for the count context in §3.6, not for the fractions.

**A first fall in the report-date flow.** 560/640 = **0.875** for cases and 308/367 = **0.839** for deaths — the first week-on-week decline of the outbreak at this granularity, though week 34's Mon–Sat rate (82.2/day) is level with week 32's (82.0/day) rather than below it. Whether this is transmission or ascertainment is unresolved (see §7).

### 3.2 Batch component: a fifth consecutive week with essentially none

**Week 30 (measured by WHO, report 11).** "Of the 839 additional confirmed cases and 470 additional confirmed deaths reported since 19 July, **272 cases and 174 deaths were identified through retrospective data reconciliation (batch reporting)**" (`context_summary.json` L3987). Batch share 272/839 = **32.4 %** of cases, 174/470 = **37.0 %** of deaths.
**Week 31.** WHO report 12 attributes the lower proportional increases to "the **absence of the large retrospective data reconciliation**"; identified death backfill +31 of 270, case backfill −4 of 540.
**Week 32.** Identified batch ≈ 0 for cases, −2 of 304 for deaths.
**Week 33.** −1 case (11 Aug), −1 case (12 Aug), +3 deaths (12 Aug Haut-Uélé harmonisation), +1 case restored (15 Aug) → net −1 case, +3 deaths.
**Week 34.** Scanning L723 and L3987 day by day for 17–22 August, the only traceable retrospective movements are **+1 case (Tshopo harmonisation, 19 Aug)** and **+1 case (Haut-Uélé data correction, 22 Aug)**. No retrospective death movement is recorded at all. No provincial database integration, no "harmonised database" footnote of the 22 July kind.

**Identified batch share of the week-34 increment: cases +2/493 = +0.41 %; deaths 0/264 = 0.00 %.** Combining weeks 30–34: cases (272 − 4 + 0 − 1 + 2)/(839+540+579+640+493) = 269/3 091 = **8.70 %**; deaths (174 + 31 − 2 + 3 + 0)/(470+270+304+367+264) = 206/1 675 = **12.30 %**; **ratio deaths : cases = 1.41**, unchanged across four runs. Deaths still backfill about 1.4× as much as cases — the single most stable quantity in this series, and the anchor for the R_deaths/R_cases ratio in §3.5.

**The harmonisation lump is now five weeks overdue while the visible unreconciled pool grows.** The three large events fell on 16 June, the period to 5 July, and 22 July (+272 / +174 from the integration of the harmonised Ituri and North Kivu databases) — intervals of 19 and 17 days. 22 July + 31 days = 22 August, still nothing. Meanwhile **Ituri treatment-centre deaths awaiting health-zone allocation went 84 (12 Aug) → 98 (13 Aug) → 130 (15 Aug) → 187 (19 Aug) → 206 (20 Aug)**. That pool is counted in the national death total but not attributed, and its growth is direct evidence that the reconciliation engine is falling behind. §3.4 therefore applies a slightly **larger** lump shift than last run (0.040 for cases, 0.035 for deaths, against 0.035/0.030).

### 3.3 Onset → national-report lag: the pipeline, stage by stage, for week 34

**Front end (alert → verification → investigation), `npi_summary.json` L588.** National alerts recorded / verified within 24 h / validated as suspected / investigated:
16 Aug 1 067 → 957 = 89.7 %, 272 validated (28.4 %), 270 investigated (99.3 %), 134 transferred (five provinces reporting); 17 Aug **1 654 → 1 239 = 74.9 %** (six provinces), 394 validated (31.8 %), 291 investigated (73.9 %); 18 Aug 1 840 → 1 636 = 88.9 % (six provinces), 389 validated (23.8 %), **388 investigated (99.7 %)**; 19 Aug 1 904 → 1 752 = 92.0 % (five provinces, Haut-Uélé silent), 366 validated (23.8 %), 327 investigated (89.3 %); 20 Aug 1 588 → 1 340 = 84.4 % (six provinces), 301 validated (22.5 %), 239 investigated (79.4 %); 22 Aug **1 164 → 1 109 = 95.3 %** (six provinces), 212 validated (19.1 %), 198 investigated (93.4 %); 21 Aug 1 656 → 1 488 = 89.9 % (six provinces), 345 validated (23.2 %), **all investigated (100 %)**.
* **Week-34 mean 24-h verification = (74.9 + 88.9 + 92.0 + 84.4 + 89.9 + 95.3)/6 = 525.4/6 = 87.6 %**, against the week-33 mean of **92.5 %** — a **4.9-point deterioration**, driven by the 74.9 % of 17 August.
* But **investigation of validated suspected cases improved**: (291+388+327+239+345+198)/(394+389+366+301+345+212) = **1 788/2 007 = 89.1 %**, against week 33's 85.9 % (12–15 Aug). The bottleneck moved back upstream.
* **Six of six provinces transmitted alert data on 5 of the 6 cohort days** (all but 19 August), against week 33 where six provinces reported on only one day and four provinces on three days. This is the clearest completeness gain of the week.
* Alert volume was flat week on week (week 34 total 9 806 over six days = 1 634/day; week 33 9 786/6 = 1 631/day), but **fell to 1 164 on the anchor day**, 29 % below the week's own mean, with the validated share dropping to 19.1 % — a right-truncation signature on the last observed day.

**Contacts, `context_summary.json` L4631.** National follow-up: 84.1 % (17 Aug, 20 337/24 332), 84.0 % (18 Aug, 18 517/22 043), 82.9 % (19 Aug, 16 355/19 720), **85.5 %** (20 Aug, 19 674/23 001), 84.4 % (21 Aug, 19 829/23 492) and 83.4 % (22 Aug, 14 277/17 127). Week-34 mean = 504.3/6 = **84.1 %**, against week 33's 83.4 % — a 0.7-point gain, with the 85 % operational threshold reached on 20 August. Bas-Uélé climbed from 18.6 % (17 Aug) to 59.5 % (19–20 Aug) and 51–53 % (21–22 Aug); Haut-Uélé stayed at 56.6–77.9 %.
**But the denominator is the problem, not the rate.** Africa CDC (`context_summary.json` L21870) states that the published rate "reflects only the proportion of the … currently listed contacts being followed and not the completeness of contact identification, which it expects to be between **78 000 and 118 000** contacts for the 1 958 cases reported in the previous three weeks; each confirmed case currently has about **eight** contacts listed, well below the target of 40 to 60 per case, so the actual contact-tracing rate is in the range of **12 to 18 %** of the expected" (10 Aug), restated on 12 and 13 August as 17.7–26.5 %. And on the anchor day the denominator itself fell 27 % because eight Ituri zones did not report.

**Middle (sample → result), `context_summary.json` L6925.** New samples analysed and positives: 16 Aug 404 → 76 (18.8 %); 17 Aug Ituri 287 → 52 (18.1 %, plus 38 of 90 re-collected positive), North Kivu 192 → 26 (13.5 %), Haut-Uélé 6 confirmed, Bas-Uélé 6 negative, South Kivu 2 negative ⇒ ≈ **487 samples / 84 positives**; 18 Aug Ituri 307 → 82 (26.7 %), NK 101 → 12 (11.9 %), Haut-Uélé 15 → 8 (53.3 %), Bas-Uélé 2 → 1 ⇒ **425 / 103**; 19 Aug Ituri 265 → 56 (21.1 %), NK 127 → 18 (15.0 %), Haut-Uélé 30 → 7 (23.3 %) ⇒ **422 / 81**; 20 Aug Ituri 344 → 63 (18.3 %), NK 117 → 17 (14.5 %), Haut-Uélé 16 → 5 (31.2 %) ⇒ **477 / 85**.
* **Mean throughput 17–20 Aug = (487+425+422+477)/4 = 452.8 samples/day**, against week 33's (400+405+376+516)/4 = **424.3** — up **6.7 %**.
* **Mean positivity 17–20 Aug = 353/1 811 = 19.5 %**, against week 33's (85+87+78+118)/(400+405+376+516) = 368/1 697 = **21.7 %** — more testing per case found, i.e. the testing net is widening slightly faster than the epidemic.
* **The provincial positives sum exactly to the day's national confirmations** on 17 Aug (52+26+6 = 84 ✓), 18 Aug (82+12+8+1 = 103 ✓), 19 Aug (56+18+7 = 81 ✓) and 20 Aug (63+17+5 = 85 ✓). **The result → national-sitrep step therefore has no measurable lag for provinces that transmit**; the delay is entirely upstream (onset → care-seeking/death → alert → validated suspect → sample) and in the provinces that do not transmit.
* **No laboratory throughput is summarised anywhere in the repo for 21 or 22 August** — itself a reporting-completeness signal on the last two anchor days.
* Against the scale-up: WHO's report of 16 August states that "operational gaps persisted in specimen transport, the timely return of results, laboratory reporting and data integration"; STAT/AP report waits of more than four days for some results with patients leaving before diagnosis, and MSF "hundreds of samples awaiting analysis" (`effectiveness_summary.json` L340).

**Death ascertainment.** Community deaths confirmed by post-mortem swab, week 34 (L723): 29/42, 35/56, 23/40, 18/41, 27/49, 23/36 → **155/264 = 58.7 %**, essentially flat against week 33's (28+14+38+33+30)/(53+30+58+53+53) = 143/247 = **57.9 %**. Ituri post-mortem-swab coverage of death alerts is **not summarised for any week-34 day** in this repo (week 33: 67.1 %). Three week-34 facts push the death lane the wrong way: the **206 unallocated Ituri CTE deaths** on 20 August; the **17 August machete attack on a dignified-burial team taking a swab from a body at Butembo**, the injury of two volunteers attempting a burial in Haut-Uélé on 18 August and the wounding of a team at Mungamba (Irumu) on 19 August (`acceptance_summary.json` L1809); and the Haut-Uélé PoE strike. AP/Canadian Press (21 Aug) reports **97 % of the deaths reported on 17 August occurred outside treatment centres**, which conflicts with INSP's own 29 of 42 = 69.0 % split for that day; **INSP is used** (national MoH over an aggregator/wire), and the discrepancy is logged.

**Structural reasons the tail is long, some of them new this week.**
* **A renewed wave of violence against responders, 17–19 August, across three provinces** — Butembo (burial/swab team, 17 Aug), Beni and Irumu (19 Aug), a Ugandan Red Cross convoy attacked in Ituri (17 Aug) with two ambulances stoned, two ambulances burned at Aru near the Ugandan border, nine Red Cross volunteers injured in total. This attacks the swabbing and burial lane directly.
* **Ring-vaccination reach, a case-finding channel, collapsed**: only **21 of 97** expected rings opened in Ituri on 16 August, **7 of 152** on 17 August and **19 of 74** on 18 August, insecurity being explicitly cited (`context_summary.json` L2717).
* **Geographic expansion continued inside the cohort week**: Viadana (Bas Uélé) on 18 August and Mutwanga (North Kivu) on 21 August. WHO's standing caution is that first cases in newly reporting zones "may reflect previously undetected transmission rather than recent introduction".
* **Two Ituri treatment centres remain shut** over unpaid staff (Kasenyi 12 Aug, Nizi 13 Aug) in the province carrying ~84 % of cases.
* Pulling the other way: **WHO announced on 18–19 August the deployment of 100 additional epidemiologists and the mobilisation of 500 community health agents** for contact tracing and active case-finding (`effectiveness_summary.json` L2294) — too late to affect the cohort week's on-time capture, plausibly a +1/+2/+3 accelerant that will also surface older backlog; and the mass antimalarial campaign begun 14 August continues to strip malaria fevers out of the suspect pool.

**Documentation completeness of the curve itself.** The last published figure remains that of **3 August**: the epidemic curve rested on only **3 066** confirmed cases with vital status and date of symptom onset against a cumulative of 3 874 → onset-date coverage **79.1 %**; the demographic pyramids on 3 415 (**88.2 %**) (`context_summary.json` L3987). No later update exists in the repo — now three weeks stale. A case that never receives an onset date never joins any onset week; that structural loss sits inside the +4 residual, not in the recoverable part.

**Direct measured onset→report interval anywhere in the repo:** Uganda's last case — onset 15 June, entered Uganda 19 June, isolated 20 June, **reported 21 June = 6 days** — and that was a border detection with <24 h turnaround. The DRC-side quantification remains the medRxiv back-calculation of 12 August (`flexible_summary.json` L2901): transmission onset 19 April against a WHO alert on 5 May (16 days) and laboratory confirmation on 14 May (25 days), with the 21 May confirmed-vs-suspected fatality gap read as "evidence of ascertainment lag". That is an outbreak-origin statement, used here only as corroboration that the pipeline is long.

### 3.4 The delay PMF actually used (DRC)

Onsets are taken as uniform over the 7 days of week 34 (Mon 17 Aug = day 1 … Sun 23 Aug = day 7). A case with onset on day *d* occurs on 16 Aug + *d*. It appears in the horizon-0 report iff its onset→national-report lag *L* ≤ (22 Aug − onset) = **6 − d**; for **d = 7 this is negative**, so Sunday 23 August contributes exactly zero to horizon 0. Cumulative capture by the end of horizon week +k (cut-off 23 Aug + 7k) uses the window **7k + 7 − d**.

From the stage arithmetic above — onset → care-seeking or death ~3–4 d (58.7 % of the week's deaths still community deaths), alert → verification ~1 d but **slower** (24-h verification 92.5 % → 87.6 %), validated suspect → investigation ~1–2 d and **faster** (85.9 % → 89.1 %), sample → result ~1–2 d at higher throughput and lower positivity (452.8 samples/day at 19.5 %), result → sitrep **same day** for provinces that transmit (verified exactly on four days) — the net is a marginal slowing. I shift the case CDF about **0.2 d later** than last run, to a median of **≈ 7.0 days** (last run 6.82 d):

F(0)=0.011, F(1)=0.039, F(2)=0.092, F(3)=0.167, F(4)=0.253, F(5)=0.339, F(6)=0.424, F(7)=0.501, F(8)=0.570, F(9)=0.629, F(10)=0.680, F(11)=0.721, F(12)=0.756, F(13)=0.786, F(14)=0.812, F(21)=0.905, F(28)=0.952, F(35)=0.973 (linear interpolation between anchors).
Median check: 0.5 falls between F(6)=0.424 and F(7)=0.501 → 6 + 0.076/0.077 = **6.99 d**.

* **horizon 0** = (1/7)[F(5)+F(4)+F(3)+F(2)+F(1)+F(0)+0] = (1/7)(0.339+0.253+0.167+0.092+0.039+0.011) = 0.901/7 = **0.1287**
* cumulative by +1 = (1/7)[F(13)+F(12)+F(11)+F(10)+F(9)+F(8)+F(7)] = (1/7)(0.786+0.756+0.721+0.680+0.629+0.570+0.501) = 4.643/7 = **0.6633** → incremental +1 = **0.5346**
* cumulative by +2 = (1/7)[F(20)…F(14)] = (1/7)(0.8917+0.8784+0.8651+0.8519+0.8386+0.8253+0.8120) = 5.9630/7 = **0.8519** → incremental +2 = **0.1886**
* cumulative by +3 = (1/7)[F(27)…F(21)] = (1/7)(0.9453+0.9386+0.9319+0.9252+0.9184+0.9117+0.9050) = 6.4761/7 = **0.9252** → incremental +3 = **0.0733**
* cumulative by +4 = (1/7)[F(34)…F(28)] = (1/7)(0.9700+0.9670+0.9640+0.9610+0.9580+0.9550+0.9520) = 6.7270/7 = **0.9610** → incremental +4 = **0.0358**; beyond +4 = **0.0390**

**Calendar effect isolated.** With the same CDF and a full 7-of-7-day anchor window the horizon-0 share would be (1/7)[F(6)+…+F(0)] = 1.325/7 = **0.1893**; the single missing Sunday costs **0.061** of on-time capture. Last run's identical geometry means the calendar contributes **nothing** to the change between runs — unlike last week, when it drove the whole move.

Because the reconciliation engine is visibly behind (unallocated Ituri CTE deaths 130 → 206 in five days; eight Ituri zones dark on the anchor day; Haut-Uélé PoE on strike) but no harmonisation lump has landed for five weeks, I move **0.040** out of +1 into the later horizons: +2 (+0.023), +3 (+0.011), +4 (+0.006). PMF used, conditional on the case ever being reported:

**Cases (DRC): w = (0.129, 0.494, 0.212, 0.084, 0.042), beyond +4 = 0.039** (Σ = 1.000)

For deaths the same construction with a longer median (**≈ 8.3 d**, against last run's 8.10 d): retrospective attribution of deaths runs for weeks (Katwa +14, Haut-Uélé 30→34, nine North Kivu deaths attached retrospectively in week 31, −2 in week 32, +3 in week 33, **0 in week 34**); the pool of Ituri treatment-centre deaths awaiting allocation grew 130 → 206 inside the cohort week; swab teams were physically attacked on 17, 18 and 19 August; no Ituri post-mortem-swab coverage figure exists for any week-34 day. Partially offsetting: the community-death share is flat rather than rising, and CTE deaths rose to 23 of 41 on 20 August.
Deaths CDF: F(0)=0.015, F(1)=0.036, F(2)=0.072, F(3)=0.128, F(4)=0.198, F(5)=0.273, F(6)=0.348, F(7)=0.417, F(8)=0.481, F(9)=0.540, F(10)=0.591, F(11)=0.635, F(12)=0.674, F(13)=0.708, F(14)=0.739, F(21)=0.860, F(28)=0.919, F(35)=0.949. Median: 8 + 0.019/0.059 = **8.32 d**.
* horizon 0 = (1/7)(0.273+0.198+0.128+0.072+0.036+0.015) = 0.722/7 = **0.1031**
* cum +1 = 4.046/7 = **0.5780** → incr **0.4749**; cum +2 = 5.5359/7 = **0.7908** → incr **0.2128**; cum +3 = 6.1971/7 = **0.8853** → incr **0.0945**; cum +4 = 6.5229/7 = **0.9318** → incr **0.0465**; tail **0.0682**
Shifting 0.035 out of +1 into +2 (+0.020), +3 (+0.010), +4 (+0.005) for the lumpiness of retrospective death attribution and the 206-death unallocated pool:

**Deaths (DRC): w = (0.103, 0.440, 0.233, 0.104, 0.052), beyond +4 = 0.068** (Σ = 1.000)

### 3.5 The eventually-reported fraction R (the bridge to permanent undercount) — **materially revised this run**

The binding new evidence is `other_findings_summary.json` **L257**: Associated Press copy carried by **The Canadian Press News on 21 August 2026** quotes **Africa CDC's Yap Boum saying only 30 to 40 per cent of cases have been detected**, which the wire says would mean the outbreak could be **three times** the currently known size. This is (i) newer than the WHO statements, (ii) inside the cohort week, (iii) from a public-health agency rather than an aggregator, and (iv) narrower than and consistent with the earlier bracket (Al Jazeera 25 July: WHO Director-General, actual cases "more than double"; STAT/AP 22 July: WHO, "two to four times", i.e. R ∈ [0.25, 0.50]). The intersection is **R ∈ [0.30, 0.40]**.

I use **R_cases = 0.38**, at the upper end of Boum's band and a large downward revision from last run's 0.46. Reasons to sit at the top of the band rather than at its 0.35 midpoint: Boum's figure is a *cumulative-to-date* detection share and therefore includes the essentially undetected February–May period (WHO has restated that the outbreak began in February 2026 with cases misattributed to malaria and typhoid), whereas the week-34 cohort is being observed by a much larger machine — six of six provinces transmitting alert data on five of six days, investigation of validated suspects at 89.1 %, contact follow-up at 84.1 % touching 85.5 %, laboratory throughput up 6.7 % at falling positivity, Bas-Uélé's follow-up up from 18.6 % to ~53 %, and a WHO surge of 100 epidemiologists and 500 community health agents announced on 18–19 August. Reasons not to go higher: contact **identification** is still only **12–26 %** of the expected denominator with ~8 contacts listed per case against a 40–60 target; 24-h alert verification fell 92.5 % → 87.6 %; two Ituri treatment centres remain closed over pay; ring opening collapsed to 7 of 152 on 17 August; responders were attacked in three provinces on 17–19 August; and eight Ituri health zones stopped transmitting contact data on the anchor day.

Deaths are more visible than cases (bodies, death alerts, post-mortem swabbing) but community deaths released unswabbed are permanently lost, and RFI/PressAfrik (23 Aug) puts **more than 60 % of all deaths since the start of the outbreak as having occurred outside, and often far from, treatment centres**. I set **R_deaths = 0.54**, preserving the ratio R_d/R_c = **1.42**, which matches the independently measured deaths : cases retrospective-backfill ratio of **1.41** across weeks 30–34 (§3.2) — the one quantity in this series that has not moved in four runs.

Consistency check via the CFR identity: reported cumulative CFR = 2 642/5 514 = **47.9 %**; implied true CFR = 47.9 % × R_c/R_d = 47.9 % × 0.38/0.54 = **33.7 %** — squarely inside the BDBV benchmark range (2007 Uganda ≈ 25 %, 2012 DRC ≈ 36 %), whereas the reported 47.9 % (up from 25.5 % on 21 June) is inflated exactly as expected when the missed cases are the mild and surviving ones.

### 3.6 Mapping the PMF to the reported quantities

`unreported_this_week = 1 − R·w0`; `late_report_+k = R·w_k`; `still_unreported_+k = unreported − Σ_{j≤k} late_+j`; and identically `still_+4 = R·tail + (1−R)`.

**DRC cases (R = 0.38):**
on-time = 0.38 × 0.129 = 0.0490 ⇒ **unreported_this_week = 0.951**
late: +1 = 0.38×0.494 = **0.188**; +2 = 0.38×0.212 = **0.081**; +3 = 0.38×0.084 = **0.032**; +4 = 0.38×0.042 = **0.016** (Σ = 0.317)
still: +1 **0.763**, +2 **0.682**, +3 **0.650**, +4 **0.634**
cross-checks: R·tail + (1−R) = 0.38×0.039 + 0.62 = 0.0148 + 0.620 = **0.635** ≈ 0.634 ✓ (rounding); Σ late + still_+4 = 0.317 + 0.634 = **0.951** ✓

**DRC deaths (R = 0.54):**
on-time = 0.54 × 0.103 = 0.0556 ⇒ **unreported_this_week = 0.944**
late: +1 = **0.238**; +2 = **0.126**; +3 = **0.056**; +4 = **0.028** (Σ = 0.448)
still: +1 **0.706**, +2 **0.580**, +3 **0.524**, +4 **0.496**
cross-checks: 0.54×0.068 + 0.46 = 0.0367 + 0.460 = **0.497** ≈ 0.496 ✓; 0.448 + 0.496 = **0.944** ✓

**Decomposition of the change from the 2026-08-18 run** (anchor geometry identical at 6/7, so calendar contributes nothing):
* Cases: last run 0.938. Holding R at 0.46 and using this run's w0 = 0.129 gives 1 − 0.46×0.129 = **0.941** (+0.003 from the slower delay shape). Moving R to 0.38 gives **0.951** (+0.010 from R). **77 % of the move is the Africa CDC detection statement.**
* Deaths: last run 0.932. With R = 0.63 and w0 = 0.103 → 0.935 (+0.003 from shape); with R = 0.54 → **0.944** (+0.009 from R).
* The `still_+4` moves (cases 0.556 → 0.634, deaths 0.409 → 0.496) are almost entirely R, since `still_+4 ≈ (1 − R) + R·tail`.

### Implied counts (context only, not the deliverable)

For the count check I use the *full-week* weights (horizon-0 window 7 days rather than 6), because the observed weekly report-date increment is generated by a whole week of reporting: cases (0.189, 0.434, 0.212, 0.084, 0.042) tail 0.039; deaths (0.153, 0.390, 0.233, 0.104, 0.052) tail 0.068. With a geometric cohort E_v = E_34·g^(v−34), the report-date increment in week 34 equals E_34·Σ_k w_k g^(−k).

* **Cases.** Σ w_k g^(−k) = 0.961 at g = 1.00, **1.030** at g = 0.95 and 0.902 at g = 1.05. The observed week-33 → week-34 growth in report-date increments is 560/640 = **0.875**, so g ≈ 0.95 is the relevant central value. Against a Sunday-calibrated increment of ≈ **560**, E_34 ≈ 560/1.030 ≈ **544** (g = 0.95), 583 (g = 1.00) and 621 (g = 1.05). So the eventually-reported week-34 case cohort **E_34 ≈ 540–620, centre ≈ 570**. Of these, already in hand at the anchor ≈ 0.129 × 570 ≈ **74**; late arrivals ≈ **+1 282, +2 121, +3 48, +4 24** (Σ ≈ 475), with ≈ 22 after +4. Implied true week-34 cases ≈ 570/0.38 ≈ **1 500**, of which ≈ 0.634 × 1 500 ≈ **950** still missing after +4.
* **Deaths.** Σ w_k g^(−k) = 0.932 at g = 1.00 and **1.007** at g = 0.95. Against 308, E_34 ≈ 308/1.007 ≈ **306** (g = 0.95) and 330 at g = 1.00. So **E_34 ≈ 300–335, centre ≈ 315**. In hand ≈ 0.103 × 315 ≈ **32**; late ≈ **+1 139, +2 73, +3 33, +4 16** (Σ ≈ 261), with ≈ 21 after +4. Implied true week-34 deaths ≈ 315/0.54 ≈ **583**, residual after +4 ≈ 0.496 × 583 ≈ **289**.
* Sanity: implied true week-34 cohort CFR ≈ 583/1 500 = **38.9 %**, against the **33.7 %** from the cumulative CFR identity in §3.5. They differ by about five points because the week-34 report-date CFR (308/560 = 55.0 %) is far above the cumulative 47.9 %; both lie inside the plausible BDBV range. **Treat all counts as order-of-magnitude; the deliverable is the fractions.**

### Interval construction

Bands are built from five internally coherent "pipeline-speed" scenarios, each a valid (R, w) pair whose weights sum to 1, spanning fast to slow. The R ranges are set by the intersection of Boum's 30–40 % with WHO's 2×–4×, widened for the current-week-versus-cumulative difference and for the uncertainty in the estimate itself.

| Scenario | R_cases | w (0,+1,+2,+3,+4) | tail | R_deaths | w (0,+1,+2,+3,+4) | tail |
|---|---|---|---|---|---|---|
| fast (hi90 on-time / lo90 still) | 0.52 | 0.180, 0.580, 0.150, 0.052, 0.020 | 0.018 | 0.70 | 0.148, 0.530, 0.185, 0.070, 0.035 | 0.032 |
| fast-50 | 0.44 | 0.152, 0.540, 0.185, 0.068, 0.030 | 0.025 | 0.61 | 0.125, 0.485, 0.212, 0.088, 0.043 | 0.047 |
| median | 0.38 | 0.129, 0.494, 0.212, 0.084, 0.042 | 0.039 | 0.54 | 0.103, 0.440, 0.233, 0.104, 0.052 | 0.068 |
| slow-50 | 0.32 | 0.108, 0.445, 0.235, 0.105, 0.055 | 0.052 | 0.47 | 0.086, 0.395, 0.253, 0.119, 0.060 | 0.087 |
| slow (lo90 on-time / hi90 still) | 0.24 | 0.085, 0.370, 0.290, 0.155, 0.075 | 0.025 | 0.37 | 0.066, 0.322, 0.300, 0.165, 0.087 | 0.060 |

`unreported_this_week` and `still_unreported_+k` bands are read straight off these scenarios, which guarantees `still_unreported` is non-increasing in k **at every quantile column**, not just at the median. `late_report_+k` bands are marginal products of the quantile ranges for R and for w_k separately (cases w1 90 % [0.35, 0.60], w2 [0.14, 0.30], w3 [0.045, 0.160], w4 [0.018, 0.080]; deaths w1 [0.30, 0.56], w2 [0.165, 0.31], w3 [0.060, 0.175], w4 [0.028, 0.092]), because the +1↔+3/+4 trade-off flips direction with pipeline speed and a scenario reading would collapse the +2 band artificially. **Each late-report row's band is therefore a marginal, not a joint scenario**, and `late` and `still` bands are anti-correlated by construction. Coherence is enforced exactly on the rounded medians.

---

## 4. Results

**DRC — cases** (fractions of the week-34 true case cohort):
`unreported_this_week` **0.951** (50 % 0.933–0.965; 90 % 0.906–0.980)
late: +1 0.188, +2 0.081, +3 0.032, +4 0.016 · still: +1 0.763, +2 0.682, +3 0.650, **+4 0.634**

**DRC — deaths:**
`unreported_this_week` **0.944** (50 % 0.924–0.960; 90 % 0.896–0.976)
late: +1 0.238, +2 0.126, +3 0.056, +4 0.028 · still: +1 0.706, +2 0.580, +3 0.524, **+4 0.496**

**Uganda — cases (contingency):** `unreported_this_week` **0.902** (90 % 0.826–0.963); late +1 0.348, +2 0.154, +3 0.046, +4 0.018; still +4 **0.336**
**Uganda — deaths (contingency):** `unreported_this_week` **0.916** (90 % 0.846–0.969); late +1 0.325, +2 0.155, +3 0.053, +4 0.022; still +4 **0.361**

---

## 5. Calibration against the 2026-08-18 prior, and what changed

| | prior (week 33, anchor 15 Aug, 6/7 days) | this run (week 34, anchor 22 Aug, 6/7 days) |
|---|---|---|
| DRC cases `unreported_this_week` | 0.938 | **0.951** |
| DRC deaths `unreported_this_week` | 0.932 | **0.944** |
| DRC cases in-week share w0 | 0.134 | **0.129** |
| DRC cases `still_+4` | 0.556 | **0.634** |
| DRC deaths `still_+4` | 0.409 | **0.496** |
| DRC cases R | 0.46 | **0.38** |
| DRC deaths R | 0.62→0.63 | **0.54** |
| case delay median | 6.82 d | **6.99 d** |

**What the prior got right, now observable.**
1. **The missing Sunday was delay, not loss.** The prior's uncertainty note said that if the 16 August sitrep landed as normal, roughly 0.06 of the case cohort's on-time share would reappear immediately. SitRep N°094 (16 Aug) was published on 17 August with +76 cases and +53 deaths. Exactly the predicted mechanism; it validates the large `late_+1`.
2. **The 7-day scaling of the anchor week.** The prior predicted a week-33 report-date increment of ≈ 658 cases / 366 deaths from the 6-day observation. Actual: **640 / 367** — deaths within 0.3 %, cases over-predicted by 2.8 %. The error was entirely the flat-Sunday assumption (Sunday ran at 0.81 of the Mon–Sat mean), corrected this run.
3. **The harmonisation lump did not arrive**, as the prior's central reading allowed. Identified batch in week 34 is **+2 cases of 493 (0.41 %) and 0 deaths of 264** — the fifth consecutive week at essentially zero. The prior's alternative reading, that the reconciliation engine is falling behind, is now better supported: the unallocated Ituri CTE death pool went 130 → 206.
4. **The deaths : cases backfill ratio held at 1.41** with week 34 added, exactly as in the previous three runs.

**Why `unreported_this_week` rose anyway.** Almost entirely R (§3.6 decomposition): the Africa CDC detection statement of 21 August ("only 30 to 40 per cent of cases have been detected") is the first *specific, agency-attributed, current* ascertainment figure in this repo, and it sits below the 0.46 the prior had inferred from WHO's unresolved 2×–4× bracket. The delay *shape* moved only marginally (median 6.82 → 6.99 d) and the calendar not at all.

**Traceable reasons the pipeline is marginally slower.**
* 24-h alert verification fell from a week-33 mean of **92.5 %** to **87.6 %** (74.9 % on 17 August).
* Validated-suspect yield fell from 22.0 % to 20.5 % of alerts, and to **19.1 %** on the anchor day, when the alert volume itself dropped to 1 164.
* On 22 August **eight Ituri health zones did not transmit contact data**, cutting the national contacts-to-follow denominator by 27 % on the anchor day.
* The unallocated Ituri treatment-centre death pool grew **130 → 187 → 206** between 15 and 20 August.
* A renewed wave of attacks on responders across three provinces on 17–19 August, including on a swabbing team at Butembo and a burial team in Haut-Uélé; ring opening in Ituri fell to 7 of 152 on 17 August.

**Traceable reasons it is not slower still.**
* Investigation of validated suspected cases improved from 85.9 % to **89.1 %** (99.7 % on 18 August, 100 % on 21 August).
* **Six of six provinces transmitted alert data on five of the six cohort days**, against one of six days in week 33.
* Contact follow-up rose from 83.4 % to **84.1 %**, reaching 85.5 % on 20 August; Bas-Uélé's follow-up trebled from 18.6 % to ~53 %.
* Laboratory throughput rose 6.7 % at **falling** positivity (21.7 % → 19.5 %), and the provincial positives reconcile exactly with the national daily confirmations on four days — the back end has no measurable lag.

---

## 6. Uganda — a contingency profile, not a measurement

**Status.** Outbreak declared over by Uganda's MoH on **28 July 2026**; `spread_summary.json` L3240 `status: "ended"`, last confirmed case 21 June 2026. Africa CDC briefs No. 74–83 retain Uganda "only as a historical continental total … excluded from DRC operational indicators", and WHO's report 12 records Kampala's date of last case as 21 June with the full **42 days elapsed**, all 831 contacts having completed follow-up. No Uganda record later than Africa CDC brief No. 83 (8 August) appears anywhere in this repo.

**Week-34 data: there is none — but the archive moved.** `numerical_data_uganda_metadata.json` gives `dashboard_as_of_date: 2026-07-28` and `dashboard_updated_relative: "Updated 28 days ago"` (it was "21 days ago" last run); `numerical_data_uganda_cases.csv` ends 2026-07-28 at 0 new / 20 cumulative. **However, the 2026-07-28 snapshot row is no longer identical to the 2026-07-21 row: `total_persons_tested` now reads 3 525 against the 2 482 recorded for the same as-of date in the 2026-08-18 companion — a +1 043 (+42.0 %) upward revision keyed to a fixed as-of date, observed between two consecutive weekly scrapes.** Cumulative confirmed cases (20) and deaths (2) did **not** move. This is the only directly measured backfill event for Uganda in this repo, and it says two useful things: (i) Uganda's channel does still backfill, on a roughly four-week lag; (ii) what backfills is the *testing denominator*, not the case count — 1 043 additional tests returned zero positives, cutting cumulative positivity from 20/2 482 = 0.81 % to 20/3 525 = **0.57 %**. Uganda's expected TRUE week-34 cohort remains **<1 case**, and a ratio to a zero denominator is undefined.

**Accordingly the Uganda rows are a conditional profile:** the completeness that would apply *if* an undetected importation had occurred in Uganda during 17–23 August. They are **not** a claim that Uganda has current transmission.

**Delay PMF.** Built from Uganda's single measured interval (onset 15 June → reported 21 June = **6 days**, with active border screening), four operational laboratories with mobile units at Bwera and Arua keeping **turnaround under 24 h**, and 98.3 % alert verification (594 of 604), with the same 6-of-7-day anchor geometry: **cases w = (0.144, 0.512, 0.226, 0.068, 0.026), tail 0.024** (median ≈ 6.8 d) — fast, front-loaded 1–2-week catch-up, the opposite shape from DRC's harmonisation drag; 0.015 is shifted from +1 to +2 because a re-introduction would surface first through the Africa CDC/WHO channel, not the frozen dashboard. **Deaths w = (0.128, 0.492, 0.235, 0.080, 0.033), tail 0.032** (median ≈ 7.4 d): a fatal case would be confirmed with the death, but 1 of Uganda's 3 deaths in WHO's count is a *probable* death, so classification adds lag.

**R.** An importation would be highly visible (all suspected cases reclassified so only confirmed are reported; **3 525 tests for 20 cases**), so **R_cases = 0.68** and **R_deaths = 0.66** — unchanged from last run on a net of two offsetting moves: the dashboard is now **28 days** stale and the contact cohort has been fully discharged for six weeks (down), but the +1 043 tests with zero positives show that testing and screening continued through the post-declaration period (up). The residual risk group remains cross-border truckers and informal crossers who may return to DRC before detection (and would then be counted as DRC, never Uganda), against weekly PoE volumes into Uganda of ≈ **30 500 passengers**. **This week the border hazard rose in a specifically traceable way: Mutwanga became an affected North Kivu health zone on 21 August (SitRep N°099), and Mutwanga is the DRC-side zone of the Mutwanga/Mpondwe crossing, which carries 1 047 passengers a day / 7 326 a week into Uganda — the second-busiest of the seven crossings in `cross_border__poe_passengers__static.csv`.** Two ambulances were also burned at Aru, the fourth-busiest crossing, and a Ugandan Red Cross convoy was attacked in Ituri on 17 August.

**Resulting values:** cases `unreported_this_week` = 1 − 0.68×0.144 = **0.902**; late +1 0.348, +2 0.154, +3 0.046, +4 0.018 (Σ 0.566); still +1 0.554, +2 0.400, +3 0.354, **+4 0.336** (check 0.68×0.024 + 0.32 = 0.336 ✓). Deaths `unreported_this_week` = 1 − 0.66×0.128 = **0.916**; late +1 0.325, +2 0.155, +3 0.053, +4 0.022 (Σ 0.555); still +1 0.591, +2 0.436, +3 0.383, **+4 0.361** (check 0.66×0.032 + 0.34 = 0.361 ✓). Intervals are much wider than DRC's because the denominator is hypothetical and the post-declaration surveillance posture is untested. **Implied late counts ≈ 0 cases and 0 deaths.**

---

## 7. Uncertainties

* **R now dominates the product, and it rests on one wire quote.** The 0.46 → 0.38 revision, and with it three-quarters of the move in `unreported_this_week` and essentially all of the move in `still_+4`, comes from a single Associated Press sentence attributing "only 30 to 40 percent of cases have been detected" to Africa CDC's Yap Boum (21 August). It is agency-attributed, current and consistent with WHO's earlier bracket, but it is second-hand, undated as to its own reference period, and gives no method. If it refers to the cumulative outbreak and current-week ascertainment is genuinely better, the true R for week 34 could be nearer 0.45 and `unreported_this_week` nearer 0.94; if the "detection ceiling" reading is right and ascertainment is saturating as the epidemic grows, R could be nearer 0.30 and `still_+4` nearer 0.72. The 90 % band (0.906–0.980 on `unreported`, 0.489–0.766 on the +4 residual) is set to span both.
* **The missing anchor day is knowable and matters.** Sunday 23 August had no report when this was written. Last week's equivalent gap closed within 24 hours (§5), so the expectation is that ≈ 0.06 of the case cohort's on-time share reappears immediately; that is why `late_+1` is large. If it was never published (9 of 77 expected daily sitreps were already unretrievable through 30 July), the mass shifts into +1/+2 instead.
* **The harmonisation lump is now five weeks overdue and its timing is the least certain part of the product.** The last large dump was 22 July; weeks 31–34 each show an identified batch share of essentially zero while the visible unreconciled pool grows (Ituri treatment-centre deaths awaiting allocation 130 → 206 in five days). If a lump lands in the +1 window, `late_+1` could be 0.05–0.10 larger and `late_+3/+4` correspondingly smaller, without changing `unreported_this_week`.
* **Is the week-34 fall real?** The report-date flow fell 640 → ≈ 560 cases (−12.5 %) and 367 → ≈ 308 deaths (−16 %), with the anchor day itself down to 55 new confirmations and 1 164 alerts. Three competing readings, none resolvable here: genuine deceleration; the anchor-day reporting collapse (eight Ituri zones dark; no laboratory data summarised for 21 or 22 August); or the detection ceiling of `flexible_summary.json` L416, which argues that a flat case count with a rising death-to-case ratio indicates saturated ascertainment rather than a turning point. Under the second and third readings `unreported_this_week` sits nearer the upper end of the interval.
* **The death lane is the weakest evidence this week.** No Ituri post-mortem-swab coverage figure exists for any week-34 day (week 33: 67.1 %); no laboratory throughput for 21–22 August; no retrospective death movement recorded at all, against a pool of 206 unallocated Ituri treatment-centre deaths. AP puts community deaths at 97 % of 17 August's total where INSP's own split gives 69.0 %; the discrepancy is unresolved and INSP is used.
* **Two provinces are weak and two health zones are new.** Haut-Uélé transmitted no alert data on 19 August and has six points of control on strike; Bas-Uélé's contact follow-up is the national floor at ~53 %; Viadana (18 Aug) and Mutwanga (21 Aug) joined the outbreak inside the cohort week. Their week-34 occurrences enter the national count only as their reporting matures, possibly after +4 — the main mechanism pushing DRC mass beyond the four-week horizon.
* **No line-level onset data, and the last completeness figure is three weeks old.** Onset dates were missing for **20.9 %** of DRC confirmed cases at the last published count (3 066 of 3 874 on the curve on 3 August); the mortality pyramid covered 58.1 % of deaths; no later update exists in the repo. The 7.0-day case median and 8.3-day death median are inferred from pipeline stages plus Uganda's single measured 6-day interval, not from an empirical delay distribution.
* **Confounders in both directions.** The WHO surge of 100 epidemiologists and 500 community health agents announced on 18–19 August, and the mass antimalarial campaign from 14 August, will simultaneously accelerate catch-up *and* surface older backlog at +1..+3, so late reports will mix true week-34 cases with pre-week-34 cases. Re-samplings inflate positives without adding cases (38 of 90 re-collected specimens were positive in Ituri on 17 August). Pulling the other way: the Kasenyi and Nizi treatment centres remain closed over unpaid staff; nine Red Cross volunteers were injured in the 17–19 August attack wave; ring opening in Ituri fell to 7 of 152 on 17 August.
* **Scraper integrity.** The processed daily CSV carries no cumulative case value at all for 22 August and swaps cases with deaths on 21 August; every figure here is taken from the INSP sitrep narratives instead. If a downstream consumer reads the CSV columns literally it will compute a week-34 increment that is negative.
* **Uganda's denominator.** With the outbreak declared over, the dashboard 28 days stale and an expected true cohort of ~0, the Uganda fractions are a contingency profile for a fresh importation, not a measurement. The only measured movement is the +1 043 retrospective revision of the testing denominator.
* **Distinct from permanent undercount.** `still_unreported_+4` (DRC 0.634 cases / 0.496 deaths; Uganda 0.336 / 0.361) is the **handover point** to the separately-estimated permanent undercount, not itself that estimate. A thin tail (0.039 of eventually-reported cases, 0.068 of deaths) is expected to arrive *after* +4 in later harmonisations and is included inside the +4 residual. The medRxiv back-calculation of 12 August (transmission onset 19 April, 16 days before the WHO alert) and WHO's restatement that the outbreak began in February 2026 with cases misattributed to malaria and typhoid belong to that permanent-undercount question and are used here only as evidence about the surveillance system's misclassification propensity — not to set any fraction in this file.
