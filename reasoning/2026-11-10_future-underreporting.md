# Reporting-delay / backfill nowcast — 2026 Bundibugyo (BDBV) outbreak, DR Congo

**forecast_date:** 2026-11-10 (pipeline runtime contract)
**Information cutoff:** 2026-11-10T00:00:00Z. Everything below comes from files in this repository at `/home/user/Ebola-Forecast-Claude-all-data`. No web access. **Every number was computed by hand; no script was written or run.**
**current reporting week (cohort assessed):** epi **week 45 = Mon 2026-11-02 → Sun 2026-11-08**, so `current_week_ending = 2026-11-08`.
**anchor_date:** **2026-11-07** — the latest date on or before the cutoff on which the DRC series reports cumulative confirmed cases or deaths. `anchor` = **10 920 cumulative confirmed cases / 5 323 cumulative confirmed deaths** (`DRC_numerical_data_daily.csv` row 170; INSP SitRep **N°177**, reporting day 7 November 2026). Matches the contract's expected anchor.
**Horizons:** +1 = 2026-11-15, +2 = 2026-11-22, +3 = 2026-11-29, +4 = 2026-12-06.
**Country:** DRC only. Uganda, Kenya, Nigeria and the European detections enter only through the separate spillover forecast.

**Week arithmetic (re-derived by hand).** The 2026-11-03 run established 2026-11-01 as a Sunday. 2026-11-01 + 7 = **2026-11-08**, also a Sunday. 2026-11-10 is therefore a Tuesday and the latest Sunday on or before it is **2026-11-08**; the cohort week is **Mon 2026-11-02 → Sun 2026-11-08** (epi week 45; week 44 was 26 Oct – 1 Nov). Horizon dates: 11-08 + 7 = **11-15**; +14 = **11-22**; +21 = **11-29**; +28 = **12-06** (November has 30 days, so 29 + 7 = 36 → 6 December) ✔. 2026-11-07 is the Saturday of the cohort week.

**The structural position this run is WORSE than last run's.** Only **five of the cohort week's seven reporting days are distinctly observed**. Sunday 8 November is unobserved (as always), **and there is no INSP situation report at all for reporting day 2 November** — no N°172 appears anywhere in the repository and `report_history` (`spread_summary.json` L1089–L1128) runs `date_report` 2026-11-01, **2026-11-02**, *(gap)*, 2026-11-04, 11-05, 11-06, 11-07, 11-08, where `date_report 2026-11-02` carries the **1 November** file and `date_report 2026-11-04` carries the **3 November** file. Monday 2 November's counts are not lost — they are absorbed into the 3 November cumulative as a two-day increment — but the day has **no** alert, laboratory, burial, contact or point-of-entry detail. Bands are **widened** this run accordingly (§4.4), and because last run's Sunday projection method failed badly (§6).

**Safety boundary.** Everything used below is population-level surveillance aggregation: daily and weekly confirmed case and death counts, alert/verification/validation/investigation/transfer volumes, numbers of samples analysed and aggregate positivity percentages, burial-alert / safe-burial / post-mortem-swab *counts*, contact-follow-up percentages, point-of-entry traveller and reporting-completeness percentages, bed-occupancy and admission counts, laboratory-network size and aggregate daily capacity, counts of out-of-service equipment and of samples left pending, community-alert notification percentages, report-publication dates, and the published description of a national data-harmonisation exercise and the cumulative totals it moved. Where a repository source mixed these with operational biological, laboratory-method, specimen-handling, platform/assay or clinical-treatment detail, **only the high-level epidemiological aggregate was taken and the operational portions were ignored** (e.g. laboratory items are used only as "N active laboratories, combined reported capacity > X samples/day", "one machine out of order", "samples left pending"). No such detail is retrieved, restated, transformed or inferred anywhere in this file.

---

## 1. Sources actually read for this run

| File | What was used |
|---|---|
| `data/processed/DRC_numerical_data_daily.csv` | Daily national cumulative series. Header row 1 and rows 130–171 read. **Last data row 170 = `DRC,2026-11-07,10920,5323,2940,,,1010,`**; the series extends seven rows past last run's anchor (10-31 → 11-07). Three changes relative to last run: (i) **Sunday 1 November is now observed at 10 532 / 5 126** (row 165); (ii) **row 163 (2026-10-30), which was blank on the death column last run, is now filled at 5 058** = 5 026 + the day's own 32 — i.e. the +314 harmonisation was **rejected**, not deferred (§1.1 note 2); (iii) **there is no row for 2026-11-02 at all** (row 165 = 11-01, row 166 = 11-03). Rows 140–141 (2026-10-07/08) still carry blank confirmed-case and confirmed-death cells. |
| `data/processed/DRC_numerical_data_daily_metadata.json` | GitHub series now reaches **`latest_date 2026-11-06` = 10 878 / 5 302**; `insp_fallback` keyed to **2026-11-07**, SitRep **N°177**, `pdf_url .../SitRep_MVE_RDC_N177_07-11-2026_final_corrige.pdf`; a new `insp_gap_fallbacks` entry for **2026-11-07 (N°177)**. Two `github_parser_conflicts` matter: the **2026-10-30** entry records `github_value 5058` vs `parser_value 5372` with `resolution github_retained` — the explicit, dated rejection of the harmonised death figure; and a **2026-11-06** entry, `national_cumulative_confirmed_cases` github 10 878 vs parser 10 879, github retained (§1.1 note 3). **No gap fallback exists for 2026-11-02**, confirming the publication gap rather than a parse failure. |
| `data/spread-summaries/spread_summary.json` | **L1138 DRC national record** — INSP SitRep narratives **N°170, N°171, N°173–N°177** for reporting days 31 October and **1, 3, 4, 5, 6, 7 November** (new-case counts, provincial splits, community-vs-CTE death splits, daily samples analysed and positivity, cumulative totals) and **WHO external situation report 24, data as of 1 November 2026** — the weekly lane has returned. **L2271** Ituri provincial record (daily provincial cumulative cases/deaths, health-zone splits, and the 29 October harmonisation statement repeated in N°171). **L3034** Mongbwalu, **L3917** Rwampara and other zone records. **L1089–L1128 `report_history`** (the 2 November gap; the **AfroWHO** item at `date_report 2026-11-01`). |
| `data/npi-summaries/npi_summary.json` | **L1003** alert → verification → validation → investigation → transfer for reporting days **1, 3, 4, 5, 6 November**, plus **WHO's week-44 aggregate** (24 532 alerts, 3 550 validated, 3 378 investigated, 1 793 transferred within 24 h); **L2200** national contact follow-up, 1–6 November; **L3228** Ituri safe-burial alerts, burials and swabs, 3–5 November; **L4216** national laboratory sample and positivity lines, 3–6 November; **L6640** Ituri admissions / patients in isolation; **L8616** points of entry, 3–5 November; **L10020/L16570/L17168/L19305** IPC volumes; **L16016** North Kivu burials, swabs, rings; **L17911** North Kivu community-alert notification, 3–5 November; **L20120** the providers' strike, 3–5 November, with WHO's 1 November attribution; **L20888/L21281** Tshopo; **L28424** Bafwasende response stoppage on 6 November. |
| `data/context-summaries/context_summary.json` | **L5951** contact follow-up 1–6 November with WHO's week-44 average (36 750 contacts/day against 31 040 in 19–25 October, +18.4 %); **L6905** point-of-entry reporting completeness 1, 3, 4, 5 November; **L9070 / L33387** laboratory equipment constraints (Isiro one of five machines out of order; Kisangani two modules out of service and close to a buffer stock-out; **Buta unable to analyse any of 4 samples on 3 November and only 4 of 9 on 4 November because of a generator breakdown, the remainder left pending**); **L9928** a body repatriated from Burundi through the Kavimvira point of entry (South Kivu) on 3 November notified **without any sample being taken**; **L14676 / L29641** bed occupancy and the share of North Kivu patients managed outside designated centres; **L16683** burials and swabs by province on 4 November incl. **22 Ituri swab failures**; **L17432** the Kasenyi treatment centre transmitting no case-management data because of its providers' strike (1 and 3 November); **L23711** WHO's 1 November assessment; **L27136** the 1 November community-death split; **L33056** Bafwasende suspended since 24 October after a treatment-centre building was burnt, two confirmed patients untraced; **L39703** the laboratory network as of 1 November (**30 active laboratories, combined reported capacity over 5 000 samples a day**, Nord-Ubangi's provincial laboratory beginning to report at the end of October) and **WHO's week-44 testing total (2 885 samples, 469 positive, 16.3 %)**; **L41630** the 29 October harmonisation **and Africa CDC's adoption of it in its continental brief of 1 November**; **L4767** the data-quality record, including WHO's July quantification of batch reporting and the last published onset-date completeness figure (3 August). |
| `data/web_research/*` | **Checked and found NOT refreshed this run**: the newest `date_accessed` anywhere in `acceptance_summary.json`, `effectiveness_summary.json`, `other_findings_summary.json`, `flexible_summary.json`, `screened_sources.json` and `flexible_screened_sources.json` is **2026-11-03**, and no `date_published` is later than 2026-11-03. The items used last run (≈80 % of cases outside monitored contact chains; "at least half"/"about one third" of deaths outside treatment centres before testing; MSF's closure of Elikya on 31 October; the responder-pay dispute; the external-toll divergence record) are therefore **level context only, not re-charged as week-45 changes**. `other_findings_summary.json` L4920 still carries the "5372" external figure. |
| `data/processed/README_bdbv2026_mobility_data.md` + `data/raw/bdbv2026_mobility_data/` | Manifest `checked_at 2026-07-27T00:18:32Z`, **unchanged for a sixteenth run** (review date 2026-09-17, "snapshot unchanged since `checked_at`"); newest layer is an April 2026 relocation matrix and a 2026-06-08 cohort snapshot. Carries **no reporting-timeliness signal**; **never used to quantify delay**. |
| `reasoning/2026-11-03_future-underreporting.md`, `forecasts/future_underreporting/2026-11-03.csv` | The operative prior (no `prior_forecasts/` mount this run). Calibrated against in §6 and revised. |

### 1.1 Data-integrity notes that matter for the arithmetic

1. **The series remains strictly non-decreasing and is never restated downward row-by-row.** Rows 158–170: cases 10 060 → 10 141 → 10 193 → 10 274 → 10 351 → 10 414 → 10 467 → 10 532 → *(no 11-02 row)* → 10 668 → 10 741 → 10 803 → 10 878 → 10 920; deaths 4 887 → 4 928 → 4 960 → 4 992 → 5 026 → 5 058 → 5 103 → 5 126 → *(gap)* → 5 198 → 5 230 → 5 267 → 5 302 → 5 323.
2. **The single biggest finding of the run: last run's +314 death batch did NOT arrive — and the series has now written the un-harmonised figure into the previously blank cell.** Last run, 2026-10-30's death cell was blank because the combined series rejected SitRep N°169's harmonised cumulative of 5 372. It is now filled at **5 058 = 5 026 + the day's own 32** ✔, and the metadata's `github_parser_conflicts` entry for 2026-10-30 records the resolution explicitly (`github 5058` vs `parser 5372`, `github_retained`).
 Over the whole of horizon +1 relative to last run's cohort (1 → 7 November) the national death cumulative moved **5 103 → 5 323 = +220**, and **every single day reconciles to its own narrative count** (1 Nov +23; 2 Nov +38 implied; 3 Nov +34; 4 Nov +32; 5 Nov +37; 6 Nov +35; 7 Nov +21 — see §2.2). Ituri's own provincial cumulative likewise: 3 483 (31 Oct) → 3 492 (1 Nov, = +9 the day's own) → 3 594 (7 Nov), each published step equal to that day's confirmations. **No batch of any size entered the national or the provincial series.**
 **WHO's external situation report 24, data as of 1 November, independently gives 10 532 / 5 126** — the un-harmonised track — and states that 895 cases and 480 deaths were added since report 23 (9 637 + 895 = 10 532 ✔; 4 646 + 480 = 5 126 ✔) (`spread_summary.json` L1138).
 **But the divergence is not closed.** `context_summary.json` L41630 records that **Africa CDC carried the revision into its continental brief of 1 November 2026**, reporting Ituri's cumulative deaths at 3 750 and a national case-fatality rate of 51.6 %, "so the mortality series published before the revision cannot be compared with those published after it"; and INSP's own N°171 narrative (reporting day 1 November, `spread_summary.json` L2271) repeats that the exercise "led to adjustments of the figures reported for the province" **while publishing 3 492**. So a **314-death disagreement between agencies is unresolved at the cutoff**, with the DRC series — the task's stated reference — on the lower track. Consequences for the forecast are drawn in §3.1 and §4.2.
3. **A ±1 case artefact on 6–7 November that nets to zero.** SitRep N°176 (6 November) records 76 new cases and a cumulative of **10 879**; the series carries **10 878** (metadata `github_parser_conflicts` 2026-11-06, github retained). SitRep N°177 (7 November) records 41 new cases and a cumulative of **10 920**, which the series carries, so the day's series increment is **+42**. Over the cohort week the two cancel: narrative day-sum 388 = series 388 (§2.2). This is a source-reconciliation artefact, **not** a retrospective case movement.
4. **No INSP situation report exists for reporting day 2 November.** No N°172 appears in any summary; `report_history` skips it; no gap fallback was generated. The day's counts are recoverable only as the two-day increment 10 532 → 10 668 = **+136 cases** and 5 126 → 5 198 = **+72 deaths**, of which the 3 November sitrep claims 62 and 34, implying **2 November = 74 cases and 38 deaths**. Its alert, laboratory, burial, contact and point-of-entry detail is simply absent.
5. **Operational detail thins at both ends of the cohort week.** Alert/contact/burial/point-of-entry lines exist for **3, 4, 5 and (alerts, contacts, laboratory only) 6 November**; laboratory lines for **3–7 November**; nothing operational for **2 November** or **7 November** beyond the national sitrep line, and nothing at all for 8 November. Weekly rates below are therefore computed over the days available and the denominator is stated each time.
6. **2026-10-07 and 2026-10-08 still carry blank confirmed-case and confirmed-death cells.** They lie four weeks outside the cohort and enter no week-45 arithmetic.
7. **The weekly WHO lane has returned.** External situation report **24** (data as of 1 November) is present, ingested as `AfroWHO` at `date_report 2026-11-01`. Hit rate over reports 11–24: present 11, 12, 13 (backfilled at 33 days), 14, 15, 17, 18, 19, 21, 23, 24 = **11 of 14 = 78.6 %**, up from 71.4 %.
8. **One cross-source disagreement to record.** WHO's week-44 testing total is **2 885 samples, 469 positive (16.3 %)** (`context_summary.json` L39703); the INSP daily lines for the same seven days sum to **3 099 samples, 469 positives (15.13 %)**. The **positives agree exactly**; the denominators differ by 214. Against that, WHO's week-44 **alert** total (24 532) and **validated-suspect** total (3 550) reproduce the INSP daily sums **exactly** (§3.2), as does its 21-day case count (1 466 = 486 + 508 + 472). This is the strongest cross-source agreement this project has recorded, and it is used in §4.1 as evidence that the report-date case series is internally consistent.

---

## 2. Truncation evidence

### 2.1 The anchor covers 5 of the cohort week's 7 reporting days distinctly — one bridged, one projected

| Day | Cum. cases | Δ cases | Cum. deaths | Δ deaths |
|---|---|---|---|---|
| Sun 1 Nov (week-44 close) | 10 532 | — | 5 126 | — |
| Mon 2 Nov | **no report** | — | **no report** | — |
| Tue 3 Nov | 10 668 | **+136** (two-day) | 5 198 | **+72** (two-day) |
| Wed 4 Nov | 10 741 | **+73** | 5 230 | **+32** |
| Thu 5 Nov | 10 803 | **+62** | 5 267 | **+37** |
| Fri 6 Nov | 10 878 | **+75** | 5 302 | **+35** |
| Sat 7 Nov | 10 920 | **+42** | 5 323 | **+21** |
| Sun 8 Nov | **not reported** | — | **not reported** | — |

Sums: 136 + 73 = 209; +62 = 271; +75 = 346; +42 = **388** = 10 920 − 10 532 ✔. Deaths 72 + 32 = 104; +37 = 141; +35 = 176; +21 = **197** = 5 323 − 5 126 ✔.

**Projecting Sunday 8 November** (needed only for §5's implied counts and for band widths, not for the fractions). Last run's calibration (§6) showed the Sunday-share method **over-projected badly**, so this run it is run on a *trailing-weighted* mean that gives the most recent week the largest weight, and the spread of defensible answers is reported honestly rather than narrowed.

Mon–Sat share of the completed week, cases: week 41 375/463 = **80.99 %**, week 42 389/486 = **80.04 %**, week 43 412/508 = **81.10 %**, week 44 407/472 = **86.23 %**.
*Worked*: w41 Sunday 11 Oct = 9 066 − 8 978 = 88, so Mon–Sat = 463 − 88 = 375; w42 Sunday = 9 552 − 9 455 = 97, Mon–Sat = 389; w43 Sunday = 10 060 − 9 964 = 96, Mon–Sat = 412; w44 Sunday = 10 532 − 10 467 = **65**, Mon–Sat = 407.
* Trailing-weighted (0.1, 0.2, 0.3, 0.4 on weeks 41→44): 0.1×80.99 + 0.2×80.04 + 0.3×81.10 + 0.4×86.23 = 8.099 + 16.008 + 24.330 + 34.492 = **82.93 %** ⇒ W₄₅ = 388/0.8293 = **467.9**, Sunday ≈ **80**.
* Simple 4-week mean 82.09 % ⇒ W₄₅ = 388/0.8209 = **472.7**, Sunday ≈ 85. Week-44-only 86.23 % ⇒ **450.0**, Sunday ≈ 62.
* **Central: W₄₅ ≈ 468 cases (Sunday ≈ 80), range 450–473.**

Deaths: Mon–Sat shares w41 188/233 = **80.69 %**, w42 180/221 = **81.45 %**, w43 239/285 = **83.86 %**, w44 216/239 = **90.38 %** (Sunday 1 Nov = 5 126 − 5 103 = **23**).
* Trailing-weighted: 0.1×80.69 + 0.2×81.45 + 0.3×83.86 + 0.4×90.38 = 8.069 + 16.290 + 25.158 + 36.152 = **85.67 %** ⇒ W₄₅ = 197/0.8567 = **229.9**, Sunday ≈ **33**.
* Simple mean 84.10 % ⇒ 234.2, Sunday ≈ 37. Week-44-only 90.38 % ⇒ 218.0, Sunday ≈ 21.
* **Central: W₄₅ ≈ 231 deaths (Sunday ≈ 34), range 218–234.**

**The Sunday reporting share has collapsed and that is itself delay evidence.** Sunday's share of the week was 19.01 %, 19.96 %, 18.90 % in weeks 41–43 and **13.77 %** (65/472) in week 44 on cases; 19.31 %, 18.55 %, 16.14 % and **9.62 %** (23/239) on deaths. Horizon 0 is cut at a **Sunday**, so a thinner Sunday report mechanically leaves more of the cohort out of hand at the cut. This is charged explicitly in §4.1 (+0.03 d) and §4.2 (+0.04 d).

### 2.2 Narrative cross-check of the cohort week, day by day

INSP SitReps N°173–N°177 (`spread_summary.json` L1138), with the 2 November day implied by subtraction:

| Reporting day | New cases | Provincial confirmations (sum) | Community / CTE deaths | Samples / positives |
|---|---|---|---|---|
| Mon 2 Nov | **74 (implied)** | *no report* | *no report* (38 implied) | *no report* |
| Tue 3 Nov | 62 | NK 36, Ituri 23, HU 3 (= 62 ✔) | 18 / 16 = 34 ✔ | 441 / 62 (14.1 %) |
| Wed 4 Nov | 73 | NK 36, Ituri 30, HU 6, Tshopo 1 (= 73 ✔) | 23 / 9 = 32 ✔ | 526 / 73 (13.8 %) |
| Thu 5 Nov | 62 | NK 32, Ituri 28, HU 1, Tshopo 1 (= 62 ✔) | 22 / 15 = 37 ✔ | 454 / 62 (13.7 %) |
| Fri 6 Nov | 76 | Ituri 47, NK 24, HU 4, N-Ubangi 1 (= 76 ✔) | 22 / 13 = 35 ✔ | 456 / 76 (16.7 %) — series +75 (§1.1 note 3) |
| Sat 7 Nov | 41 | Ituri 24, NK 12, HU 5 (= 41 ✔) | 12 / 9 = 21 ✔ | 423 / 41 (9.7 %) |

Narrative case day-sum 74 + 62 + 73 + 62 + 76 + 41 = **388** = the series ✔ (the −1/+1 of 6–7 November cancels). Death day-sum 38 + 34 + 32 + 37 + 35 + 21 = **197** = the series ✔.
Community-death total over the five *reported* days 18 + 23 + 22 + 22 + 12 = **97**; CTE 16 + 9 + 15 + 13 + 9 = **62**; 97 + 62 = 159 ✔. **Community share 97/159 = 61.01 %**, against week 44's 155/239 = **64.85 %** (community 28, 20, 18, 20, 23, 26, 20; CTE 13, 12, 14, 14, 9, 19, 3).

### 2.3 Named items of the cohort week that bear on delay

* **A whole publication day was lost and recovered at D+2.** No sitrep for 2 November; the day's 74 cases and 38 deaths entered the national cumulative inside the 3 November report. This is the first break in a daily lane that had run unbroken at D+1 for the whole of the preceding twelve weeks. It is a *publication* delay, resolved inside the same reporting week, so it does not move mass across weekly horizons — but it demonstrates the lane can slip, and it removes two of the cohort's seven days from the operational record.
* **The +314 Ituri death harmonisation did not arrive** (§1.1 note 2) — the central calibration result of this run.
* **The providers' strike escalated materially and is now quantified.** `npi_summary.json` L20120, three consecutive reporting days: on **3 November** five points of control of the Viadana health zone (Bas-Uélé) did not function and **no complete safe and dignified burial could be carried out** there, Ituri's **Kasenyi** treatment centre did not report, and Tshopo's public-establishment strike persisted; on **4 November** the Bas-Uélé strike of non-physician health professionals left only **188 of 515 agents (36.5 %) present in the 13 general referral hospitals and 84 of 192 (43.8 %) in eight reference health centres**; on **5 November** "the dry strike of the nursing providers affected the whole province and paralysed the provision of care and the strike had further intensified", three Nia-Nia points of control (Ituri) were down over **two months' unpaid wages**, Haut-Uélé's **Magambe** control point remained at a standstill with its providers threatening to strike, and Tshopo's strike continued to **disrupt contact follow-up**. **WHO (1 November)** attributes to these strikes outstanding safe-burial requests, the suspension of Magambe and the non-reporting of five Haut-Uélé control points, low Bas-Uélé point-of-entry completeness, the Kasenyi non-reporting, and **the lowest contact-follow-up rate of all provinces in Tshopo**.
* **Contact follow-up deteriorated sharply.** 84.0 % (1 Nov), 83.9 % (3 Nov), 82.7 % (4 Nov), 82.6 % (5 Nov), **75.4 % (6 Nov, a 7.2-point one-day fall)** (`npi_summary.json` L2200, `context_summary.json` L5951). Week-45 mean over the four cohort days = **81.15 %** against week 44's **85.43 %**.
* **Alert, investigation and transfer volumes improved.** Alerts 3 898 / 3 972 / 3 885 / 4 176 on 3–6 November = **3 982.8/day**, against WHO's week-44 average of 3 504.6/day (**+13.6 %**), itself already +10.1 % on week 43. Investigation of validated suspects ran 100 %, 100 %, 97.7 %, 100 % = **99.38 %** against week 44's **95.2 %**.
* **Laboratory throughput rose while positivity fell** — a *widening* net under the project's paired rule. 441, 526, 454, 456, 423 samples on 3–7 November = 2 300, **460.0/day** against week 44's 442.7/day (+3.9 %); positives 62, 73, 62, 76, 41 = 314, **13.65 %** against week 44's 15.13 % (−1.48 points).
* **The laboratory network grew again**: **30 active laboratories** with a combined reported capacity of **over 5 000 samples a day** as of 1 November, up from 26 on 19 October, with the **Nord-Ubangi** provincial laboratory beginning to report at the end of October (`context_summary.json` L39703). Week-45 throughput is 460/5 000 ≈ **9.2 %** of capacity.
* **…but peripheral laboratory outages left samples explicitly pending.** **Buta (Bas-Uélé)**: none of the 4 samples received on 3 November could be analysed, and only 4 of 9 on 4 November, "the remainder staying pending because of the breakdown of the generator"; **Kisangani (Tshopo)**: two modules out of service and close to a stock-out of buffer, with a failing solar regulator interrupting the electricity supply; **Isiro (Haut-Uélé)**: one of five machines out of order (`context_summary.json` L9070, L33387; `npi_summary.json` L4216).
* **Death ascertainment: Ituri roughly flat, North Kivu worse.** Ituri (`npi_summary.json` L3228): 3 Nov 83 burials of 115 alerts (72.2 %), 75 swabbed; 4 Nov 53 of 90 (58.9 %), 49 swabbed with **22 swab failures** (`context_summary.json` L16683); 5 Nov 69 of 102 (67.6 %), 75 of 84 swabbed. Three-day totals: alerts **307**, burials **205**, swabs **199** ⇒ burial coverage **66.78 %** (week 44: 67.01 %), swab coverage of alerts **64.82 %** (63.34 %), swabs/burials **97.1 %** (94.5 %). North Kivu (L16016): 3 Nov 56 burials of 81 alerts (69.1 %), 53 swabbed, 23 postponed; 4 Nov 71 of 100 (71.0 %), 69 swabbed; 5 Nov 64 burials, 61 swabbed. Swabs **183** against burials **191** = **95.8 %**, against week 44's 336/328 = **102.4 %** — **the province that now contributes the plurality of confirmations has stopped swabbing every body it buries.**
* **A third cross-border body unsampled.** On 3 November the body of a 77-year-old woman who had died in Bujumbura was repatriated through the Kavimvira point of entry (South Kivu) towards Nundu (Fizi) and **notified without any sample being taken** (`context_summary.json` L9928).
* **Insecurity: Bafwasende (Tshopo) remains shut.** Response activities suspended since 24 October after a treatment-centre building was burnt; still stopped on **6 November**, with **the health zone's contact-follow-up data unavailable as a result**, and two confirmed patients untraced (`npi_summary.json` L28424; `context_summary.json` L33056).
* **North Kivu's care capacity is exceeded and a third of its patients sit outside designated centres**: 179 of 541 (33.1 %) on 1 November, **233 of 634 on 3 November**, 210 of 595 on 4 November, 184 of 578 on 5 November, with treatment and transit centres at 90.8–94.6 % occupancy (`context_summary.json` L14676, L29641).
* **Point-of-entry reporting completeness fell again on a shrunken network**: 79.5 % (105 of 132) on 1 November, 86.4 % (114/132) on 3 November, **81.8 % (108/132)** on 4 November, **84.1 % (111/132)** on 5 November — mean over the three cohort days **84.1 %**, against week 44's 85.5 % — with Bas-Uélé at **59 % → 55 % → 50 %**, South Kivu stuck at **56 %**, and the counted network down from 144–149 sites to **132** (`context_summary.json` L6905; `npi_summary.json` L8616).
* **North Kivu community-alert notification jumped**: 567 of 650 (87.2 %) on 3 November, **747 of 650 (114.9 %)** on 4 November, 582 of 650 (89.5 %) on 5 November — mean **97.2 %** against week 44's **66.21 %** (`npi_summary.json` L17911).
* **The weekly WHO lane returned** (§1.1 note 7) and its week-44 aggregates reconcile exactly with the INSP daily sums (§3.2).
* **No new health zone** was affected in the last 24 hours on any cohort day; the national count held at **67 of 178 (37.6 %)** across eight provinces.
* **WHO's 1 November assessment**: the outbreak is at a critical juncture, transmission is not declining, the cumulative count has passed 10 000, the national seven-day average held between **67 and 76 confirmed cases a day for three weeks**, Nord-Kivu contributed **60.0 %** of the day's cases and is becoming the epicentre, and 45 of the 67 affected health zones (67.2 %) reported a case in the most recent 21 days.
* **The epidemic curve's documentation is now fourteen weeks stale**: the last published onset-date completeness figure remains 3 August's 3 066 confirmed cases with vital status and date of symptom onset.

### 2.4 Week-level trajectory (bears on the implied counts in §5, not on the fractions)

| Epi week | Dates | Cum. cases at week end | Δ cases | Cum. deaths | Δ deaths |
|---|---|---|---|---|---|
| 41 | 5–11 Oct | 9 066 | 463 | 4 381 | 233 |
| 42 | 12–18 Oct | 9 552 | 486 | 4 602 | 221 |
| 43 | 19–25 Oct | 10 060 | 508 | 4 887 | 285 |
| 44 | 26 Oct–1 Nov | 10 532 | **472** *(now complete)* | 5 126 | **239** *(now complete)* |
| 45 | 2–8 Nov | 10 920 *(Sat)* | **388 in 6 days ≈ 468 projected** | 5 323 *(Sat)* | **197 in 6 days ≈ 231 projected** |

Cases: 388/6 = **64.7/day** against week 44's Mon–Sat 407/6 = 67.8/day — −4.6 %; on full weeks 468/472 = **0.992**. Deaths: 197/6 = **32.8/day** against 216/6 = 36.0/day — −8.7 %; on full weeks 231/239 = **0.967**. **g ≈ 0.99 for cases, g ≈ 0.97 for deaths.** WHO's independent 21-day count (1 466 for 12 Oct – 1 Nov = 486 + 508 + 472 ✔) confirms the report-date case flow is flat-to-slightly-falling and not being inflated by batches.

---

## 3. Arithmetic — how big and how fast is the delayed stream?

### 3.1 Batch / retrospective component

* **cases**: prior numerator **262** (weeks 30–44, ending with the +3 of 28 October). Week 45 adds **nothing**: the only movement is the −1/+1 source artefact of 6–7 November, which nets to zero (§1.1 note 3). Denominator 8 044 + 65 (1 Nov, completing week 44) + 388 (week 45 six days) = **8 497**.
 **262 / 8 497 = 3.083 %** (prior run: 3.257 %). Check: 8 497 × 0.03083 = 262.0 ✔.
* **deaths**: two numerators must now be carried, because the +314 is in one agency's series and not in another's. Prior numerator was 519 (= 205 + 314). Denominator 4 136 + 23 + 197 = **4 356**.
 **With the +314: 519 / 4 356 = 11.914 %. Without it: 205 / 4 356 = 4.706 %.**
 **Ratio deaths : cases = 3.864 (with) or 1.526 (without)**, against last run's 3.853 / 1.522 — i.e. the week added no new identified batch on either side and the bracket is unchanged.

**Judgement call (the central one of this run), and it reverses last run's.** Last run I treated the +314 as "a real, identified, outstanding late-death stream" and let it drive the death lump shift and the L half-range, implicitly weighting it ≈0.6. One full reporting week has now passed and:
 (i) the national cumulative took **no batch at all** — all seven days reconcile to their own narrative counts (§1.1 note 2);
 (ii) the combined series has **written the un-harmonised 5 058 into the previously blank 30 October cell**, with the metadata recording the rejection explicitly;
 (iii) **WHO's external situation report 24, data as of 1 November, independently gives 5 126**, agreeing with the series to the unit;
 (iv) against that, **Africa CDC's 1 November continental brief carries the +314** and INSP's own 1 November narrative still describes the exercise as having "led to adjustments of the figures reported for the province" while publishing the lower number.
I therefore **cut the effective weight on the +314 from ≈0.6 to ≈0.35**: effective numerator 205 + 0.35 × 314 = **314.9**, giving 314.9/4 356 = **7.23 %** and a deaths : cases ratio of **7.23/3.083 = 2.35** (last run's effective 2.92). Crucially I also **move what weight remains out of the +1…+4 lump and into the far tail**: a batch that did not appear in the first week after it was identified, and which the two agencies that publish the reference series have both declined to carry, is far more likely to arrive (if at all) **beyond four weeks**, or to belong to the separate never-reported/underreporting question, than to land at +1 or +2. That is exactly how §4.2 is parameterised: the death lump shift falls 0.072 → **0.060** and the death L half-range falls ±0.110 → **±0.092**, while the death beyond-+4 share is held essentially unchanged at **0.093**.

**What the episode still proves.** Whatever its resolution, the exercise is documented evidence that **death records can sit unreconciled between a provincial and a national database at a magnitude of 9.1 % of the province's cumulative deaths (314/3 436) and 5.8 % of the national cumulative**, and that **the same exercise moved no cases at all** (Ituri's cases stepped 7 346 → 7 380 → 7 412 → 7 431 → … → 7 614, every step equal to the day's own confirmations). That asymmetry remains the cleanest in-repo evidence that death attribution backfills more than case confirmation, and it is why the two lanes' parameters still diverge sharply.

### 3.2 Onset → national-report lag, stage by stage, week 44 → week 45

**Front end (`npi_summary.json` L1003).** Cohort-week days with data:

| Reporting day | Provinces | Alerts | Verified | Validated as suspected | Investigated | Transferred |
|---|---|---|---|---|---|---|
| 3 Nov | 5 | 3 898 (3 707 live, 191 deaths) | 3 898 (100.0 %) | 502 (12.9 %) | 502 (100.0 %) | 227 |
| 4 Nov | 5 | 3 972 (3 809 / 163) | 3 972 (100.0 %) | 539 (13.6 %) | 539 (100.0 %) | 280 |
| 5 Nov | 6 | 3 885 (3 715 / 170) | 3 883 (99.9 %) | 559 (14.4 %) | 546 (97.7 %) | 280 |
| 6 Nov | 6 | 4 176 (4 012 / 164) | 3 855 (**92.3 %**) | 506 (13.1 %) | 506 (100.0 %) | 493 |

Week-45 totals over those four days, by hand:
* **Alerts** 3 898 + 3 972 = 7 870; +3 885 = 11 755; +4 176 = **15 931**, i.e. **3 982.8/day** against week 44's **3 504.6/day** (24 532/7) — **+13.6 %**.
* **Verified** 3 898 + 3 972 = 7 870; +3 883 = 11 753; +3 855 = **15 608 of 15 931 = 97.97 %**, against week 44's WHO-stated **98.7 %** — **−0.73 points**, the whole of it on 6 November (321 alerts unverified).
* **Validated as suspected** 502 + 539 = 1 041; +559 = 1 600; +506 = **2 106** = **526.5/day** against 507.1/day (3 550/7) — **+3.8 %**; share of alerts **2 106/15 931 = 13.22 %** against **3 550/24 532 = 14.47 %** — **−1.25 points**.
* **Investigated** 502 + 539 = 1 041; +546 = 1 587; +506 = **2 093 of 2 106 = 99.38 %**, against week 44's **3 378/3 550 = 95.2 %** — **+4.2 points**, the best in the series.
* **Transferred** 227 + 280 = 507; +280 = 787; +493 = **1 280 of 2 093 = 61.16 %**, against week 44's **1 793/3 378 = 53.08 %** (WHO: 53.1 %, vs 54.9 % the week before and 48.0 % in mid-October) — **+8.1 points**. **But 6 November is an outlier at 493/506 = 97.4 %** against 45.2 %, 51.9 % and 51.3 % on the other three days; excluding it the rate is **787/1 587 = 49.59 %, i.e. −3.5 points**. Under the project's own rule on single-day outliers this stage is scored as **ambiguous and charged small** (§4.1).

**Cross-source validation.** WHO's week-44 aggregate (`npi_summary.json` L1003) gives **24 532 alerts** at 3 505/day (+10.1 % on 22 284 the week before), verification 98.7 %, **3 550 validated**, **3 378 (95.2 %) investigated** and **1 793 (53.1 %) transferred within 24 hours**. My own INSP daily sums for the same week are 4 203 + 3 990 + 3 743 + 2 790 + 3 802 + 3 246 + 2 758 = **24 532** ✔ and 581 + 632 + 611 + 413 + 465 + 506 + 342 = **3 550** ✔ — **exact on both**.

**Middle (sample → result), national laboratory lines (`spread_summary.json` L1138, `npi_summary.json` L4216).**
* Five-day totals: 441 + 526 = 967; +454 = 1 421; +456 = 1 877; +423 = **2 300 samples**; positives 62 + 73 = 135; +62 = 197; +76 = 273; +41 = **314** ⇒ **460.0 samples/day at 314/2 300 = 13.65 % positivity**, against week 44's **442.7/day at 15.13 %**.
* **Throughput +3.9 % with positivity down 1.48 points** — under the "always pair throughput with positivity" rule this is a **widening** net, the first clear widening since week 42, and the reverse of last week's narrowing.
* **Specimens per validated suspected case rose to 1 877/2 106 = 0.891** (the four days with both), against week 44's 3 099/3 550 = **0.873** — the sampling queue drained slightly.
* **Capacity is far from binding**: 30 active laboratories at a combined reported capacity over 5 000 samples/day; week-45 throughput ≈ **9.2 %** of it.
* **Result → national-sitrep has no measurable lag**: provincial confirmations equal the day's national total on every one of the five reported days.
* **Counter-signal**: Buta analysed **0 of 4** samples on 3 November and **4 of 9** on 4 November, the remainder explicitly left pending on a generator breakdown; Kisangani is running on two fewer modules and close to a buffer stock-out; Isiro is one machine down.

**Contacts (`npi_summary.json` L2200, `context_summary.json` L5951).** 3 Nov 33 281/39 667 = 83.9 %; 4 Nov 30 882/37 364 = 82.7 %; 5 Nov 31 419/38 054 = 82.6 %; 6 Nov 24 930/33 053 = **75.4 %**.
* Mean = (83.9 + 82.7 + 82.6 + 75.4)/4 = 324.6/4 = **81.15 %**, against week 44's (84.5 + 85.4 + 87.2 + 84.5 + 85.8 + 86.6 + 84.0)/7 = 598.0/7 = **85.43 %** — **−4.3 points**, far below the 95 % threshold INSP restates daily.
* Denominator mean = 148 138/4 = **37 034.5** against week 44's 257 252/7 = **36 750.3** — **+0.8 %**, essentially flat, so the fall is performance, not workload. (WHO: week-44 workload 36 750/day against 31 040 in week 43, **+18.4 %**, with average performance improving only slightly to ≈85 %.)

**Community alerts (`npi_summary.json` L17911).** North Kivu notification of the 650 expected: 87.2 % (3 Nov), 114.9 % (4 Nov), 89.5 % (5 Nov). Mean = **97.2 %** against week 44's (56.0 + 56.0 + 60.0 + 81.8 + 63.4 + 78.5 + 67.8)/7 = 463.5/7 = **66.21 %** — **+31.0 points**.

**Death ascertainment.**
* **Community-death share of confirmed deaths fell: week 45 = 97/159 = 61.01 %**, against week 44's **155/239 = 64.85 %**. The intra-CTE share — the fastest, same-day-attributable lane — rose **35.15 % → 38.99 %**, reversing last week's deterioration.
* **Ituri** burial coverage 67.01 % → **66.78 %** (flat), swab coverage of alerts 63.34 % → **64.82 %** (+1.5 points), swabs/burials 94.5 % → **97.1 %** — but **22 swab failures on 4 November alone**, against 13–16/day in week 44.
* **North Kivu** swabs/burials 102.4 % → **95.8 %** (183 swabs for 191 burials), with 23 and 25 burials postponed on 3 and 4 November.
* **Bas-Uélé**: no complete safe and dignified burial possible on 3 November because of the strike, and WHO attributes "outstanding safe and dignified burial requests" to the strikes generally.
* **Tshopo**: Bafwasende suspended since 24 October, contact-follow-up data unavailable.
* **South Kivu**: a third repatriated cross-border body notified without a sample (3 November).

**Direct measured onset→report intervals anywhere in the repo** (unchanged, used only as outer brackets in §4.4): Uganda's last case 6 days symptoms→report; Kenya's imported case 2 days sampling→reported confirmation; the Abuja case **13 days onset→laboratory confirmation** (onset 7 October, care sought 11 October, confirmation 20 October), which WHO itself calls prolonged; and the outbreak-origin back-calculation (16 days to alert, 25 days to laboratory confirmation). Also bounding, not an onset→report interval: WHO's median **8 days from symptom onset to death**.

**A measured batch-share datum, kept as a far-tail anchor** (`context_summary.json` L4767): WHO quantified retrospective reconciliation for the week to 26 July 2026 — of the 839 additional confirmed cases and 470 additional confirmed deaths reported since 19 July, **272 cases (32.4 %) and 174 deaths (37.0 %) were identified through retrospective data reconciliation (batch reporting) and do not necessarily represent new infections or deaths occurring during the period**. It is a July figure from a period of intense harmonisation and is used only to bound the far tail, not to set a median; but the death share exceeding the case share by 4.6 points is a second, independent instance of the same asymmetry.

### 3.3 What the permitted evidence does NOT let me assess

* **No line-level onset-date data exist in the repo**, and the last published onset-date completeness figure is **3 August** (3 066 confirmed cases with vital status and onset date against a cumulative of 3 874 = **79.1 %**), now fourteen weeks stale. The onset→report distributions in §4 are **inferred from pipeline stages, not measured.**
* **No test turnaround-time distribution is published.** The laboratory stage is bounded only by throughput, positivity, specimens-per-suspect, capacity utilisation, named equipment outages and the fact that provincial confirmations equal national confirmations same-day.
* **No revision history of past weekly increments by occurrence week exists.** The cumulative series is never restated row-by-row, so I cannot measure how much a given *occurrence* week's count grew after the fact. The +314 is a cumulative-level figure with no occurrence-week breakdown.
* **The +314's ultimate fate is still unknown.** It is in Africa CDC's published series and not in INSP's or WHO's. Whether it eventually enters the national cumulative (late reporting, in scope here) or never does (underreporting, out of scope here) cannot be determined from the repository.
* **Two of the cohort's seven days have no operational record at all** (2 and 8 November) and a third (7 November) has only the national sitrep line. Every stage rate above rests on three to five days.
* **The pay dispute's surveillance effect is only partly sized.** I have a staffing figure for Bas-Uélé's hospitals (36.5 % present) and named non-reporting facilities and control points; I do not know how many surveillance or burial teams stopped elsewhere, where, or for how long.
* **Bafwasende's suspension cannot be sized** beyond "contact-follow-up data unavailable", and nor can the prevalence of families withholding bodies.
* **Provincial transmission remains intermittent**: five or six provinces reported alerts on any given day, Nord-Ubangi transmitted no alert data on 1 November, Haut-Uélé transmitted neither case-management nor psychosocial data, and South Kivu's point-of-entry completeness sat at 56 %.
* **The web-research lane was not refreshed** (newest `date_accessed` 2026-11-03), so there is no independent external corroboration of anything in week 45 beyond WHO's report 24 and Africa CDC's 1 November brief.
* **Nothing in this run is a measurement of the cohort's own backfill.** The quantity being forecast — how an *occurrence* week fills in — is never published.

---

## 4. The delay distribution actually used

**Construction (unchanged in form from the prior).** Onsets (deaths: dates of death) are taken uniform over the 7 days of week 45 (Mon 2 Nov = day 1 … Sun 8 Nov = day 7). A case with onset on day *d* appears in the horizon-0 report iff its onset→national-report lag *L* ≤ (8 Nov − onset) = 7 − *d*, i.e. windows **6, 5, 4, 3, 2, 1, 0**. Cumulative capture by the end of horizon week +k (cut-off 8 Nov + 7k) uses the window **7k + 7 − d**. All weights are **conditional on the case or death ever being reported as confirmed**. Horizon 0 is cut at `current_week_ending` = 2026-11-08, one day past the anchor.

### 4.1 Case lane — net stage arithmetic, week 44 → week 45

| Stage change, measured or named | Effect on the case median |
|---|---|
| **Investigation of validated suspects 95.2 % → 99.38 %** (+4.2 points), the best in the series, 100 % on three of four days | **−0.07 d** |
| **Laboratory throughput +3.9 %** (442.7 → 460.0 samples/day) at **positivity −1.48 points** (15.13 % → 13.65 %) — a **widening** net | **−0.06 d** |
| **Alerts +13.6 %** (3 504.6 → 3 982.8/day), on top of week 44's +10.1 % | **−0.04 d** |
| **NK community-alert notification 66.21 % → 97.2 %** (+31.0 points), one day above target | **−0.04 d** |
| **The weekly WHO lane returned** (external situation report 24, data as of 1 November; hit rate 10/14 → 11/14) **and its week-44 aggregates reproduce the INSP daily sums exactly** on alerts (24 532), validated suspects (3 550) and 21-day case notifications (1 466) — the strongest cross-source agreement recorded, and evidence that the report-date case series is not hiding a batch | **−0.04 d** |
| **Laboratory network 26 → 30 active laboratories at >5 000 samples/day**, Nord-Ubangi's provincial laboratory newly reporting, utilisation ≈9.2 % — ample headroom to absorb catch-up without queueing | **−0.03 d** |
| **Specimens per validated suspect 0.873 → 0.891** — the sampling queue drained slightly | **−0.02 d** |
| **Transfer of investigated suspects**: 53.08 % → 61.16 % *including* 6 November's outlying 97.4 %, but **49.59 % (−3.5 points) excluding it**. Scored as ambiguous and charged small | **−0.02 d** |
| **Contact follow-up 85.43 % → 81.15 %** (−4.3 points) on a flat denominator (+0.8 %), with **6 November at 75.4 %**, Tshopo's strike explicitly disrupting follow-up and Bafwasende's data unavailable. Contact-derived detection is the fast lane | **+0.09 d** |
| **The providers' strike escalated and is now quantified** — Bas-Uélé's whole-province nursing strike with only 36.5 % of agents present in referral hospitals and five control points down daily; Nia-Nia control points down over two months' arrears; Kasenyi transmitting no case-management data; Magambe at a standstill; WHO attributing five named surveillance failures to it. Charged as an **increment** on last run's +0.06, not re-charged in full | **+0.08 d** |
| **One whole reporting day was not published** (no sitrep for 2 November), the first break in twelve weeks of D+1 daily reporting; the counts were recovered at D+2 inside the same reporting week | **+0.05 d** |
| **Peripheral laboratory outages with samples explicitly left pending**: Buta 0 of 4 and 4 of 9 analysed on a generator breakdown; Kisangani two modules down and near a buffer stock-out; Isiro one machine down — small volumes, but dated pending-sample backlogs in the thinnest-coverage provinces | **+0.04 d** |
| **Point-of-entry reporting completeness 85.5 % → 84.1 %** on a network counted down from 144–149 to **132** sites, Bas-Uélé 59 → 55 → 50 %, South Kivu 56 %, Nord-Ubangi transmitting no alert data on 1 November | **+0.04 d** |
| **The Sunday reporting share collapsed** (19.0/20.0/18.9 % in weeks 41–43 → **13.77 %** in week 44), and horizon 0 is cut on a Sunday | **+0.03 d** |
| **Insecurity**: Bafwasende (Tshopo) response suspended since 24 October after a treatment-centre building was burnt, still stopped on 6 November | **+0.03 d** |
| **North Kivu saturated**: treatment and transit centres at 90.8–94.6 %, **a third of its patients (179–233) managed outside designated centres**, in the province now contributing 60 % of the day's confirmations | **+0.03 d** |
| **Verification 98.7 % → 97.97 %** (−0.73 points), all of it on 6 November (92.3 %, 321 alerts unverified) | **+0.02 d** |
| **Validated share of alerts 14.47 % → 13.22 %** (−1.25 points) — charged small because alerts rose 13.6 %, so this may be dilution rather than a slowdown | **+0.02 d** |
| **Net** | **+0.11 d** |

Sum: negatives −0.07 − 0.06 − 0.04 − 0.04 − 0.04 − 0.03 − 0.02 − 0.02 = **−0.32**; positives +0.09 + 0.08 + 0.05 + 0.04 + 0.04 + 0.03 + 0.03 + 0.03 + 0.02 + 0.02 = **+0.43**. **Net +0.11 d.**

*Judgement calls stated.*
(i) **The measured-stage block is now net FAVOURABLE.** Taking only the measured stages (investigation, laboratory throughput/positivity, alerts, community alerts, specimens-per-suspect, transfers, contacts, verification, validated share): −0.07 − 0.06 − 0.04 − 0.04 − 0.02 − 0.02 + 0.09 + 0.02 + 0.02 = **−0.12 d**. The entire +0.23 d of slowing comes from the contextual block (publication gap, strike, laboratory outages, point-of-entry, Sunday share, insecurity, saturation, minus the WHO-lane and capacity accelerants). I resolve on the slow side because the contextual items this week are **dated, named and partly quantified** (36.5 % staffing, 0-of-4 samples analysed, a missing publication day, a zone shut since 24 October) rather than atmospheric — but the sensitivity is large and is stated in (v).
(ii) **The transfer stage is deliberately under-weighted.** Its headline improvement (+8.1 points) rests entirely on one day at 97.4 % against three days near 50 %. Scoring it at full weight would have produced a case median *below* last run's.
(iii) **The strike is charged as an increment (+0.08), not re-charged.** Cumulatively the dispute has now drawn +0.12, +0.06 and +0.08 across three runs. The increment is justified this week because the evidence changed in kind — a whole province's care provision paralysed, a named treatment centre not transmitting case-management data, WHO attributing five specific surveillance failures — but it is capped below last run's first charge for the same reason the prior gave (do not compound a level into a rate).
(iv) **The missing 2 November report is charged at +0.05, not more**, because the counts were recovered at D+2 **inside the same reporting week**, so no mass crosses a weekly horizon boundary; what it buys is a demonstration that the daily lane can slip, plus genuine loss of operational visibility.
(v) **Sensitivity.** A reader who discounted the whole contextual block would get **−0.12 d**, a case median of ≈7.55 d and a case headline near **0.837** instead of 0.851. A reader who scored transfers at their headline value as well would get ≈7.49 d and ≈0.834. That ≈0.017 spread on the headline is the least robust part of the case lane.

**Case CDF** (median **7.78 d**, last run 7.67 d). Each anchor of the prior CDF is shifted by 0.11 × the local density f(t) = [F(t+1) − F(t−1)]/2 of the prior (F(−1) := 0), the device the prior used.

Prior F (t = 0…14): 0.005596, 0.02459, 0.0642792, 0.1283752, 0.2061216, 0.289736, 0.3726536, 0.4511648, 0.5239512, 0.5904472, 0.6459768, 0.694236, 0.7332296, 0.7664668, 0.7971183; F(21) = 0.8931529; F(28) = 0.9445563; F(35) = 0.9692.
f(0..14) = 0.012295, 0.0293416, 0.0518926, 0.0709212, 0.0806804, 0.083266, 0.0807144, 0.0756488, 0.0696412, 0.0610128, 0.0518944, 0.0436264, 0.0361154, 0.0319444, 0.0221854; f(21) = 0.0105313; f(28) = 0.0054319; f(35) = 0.0025.
(worked: f(5) = (0.3726536 − 0.2061216)/2 = 0.083266; f(14) = (F(15) − F(13))/2 with F(15) = 0.7971183 + (0.8931529 − 0.7971183)/7 = 0.8108375 ⇒ (0.8108375 − 0.7664668)/2 = 0.0221854.)

F(0) = 0.005596 − 0.0013525 = **0.0042436**; F(1) = 0.02459 − 0.0032276 = **0.0213624**; F(2) = 0.0642792 − 0.0057082 = **0.0585710**; F(3) = 0.1283752 − 0.0078013 = **0.1205739**; F(4) = 0.2061216 − 0.0088748 = **0.1972468**; F(5) = 0.289736 − 0.0091593 = **0.2805767**; F(6) = 0.3726536 − 0.0088786 = **0.3637750**; F(7) = 0.4511648 − 0.0083214 = **0.4428434**; F(8) = 0.5239512 − 0.0076605 = **0.5162907**; F(9) = 0.5904472 − 0.0067114 = **0.5837358**; F(10) = 0.6459768 − 0.0057084 = **0.6402684**; F(11) = 0.694236 − 0.0047989 = **0.6894371**; F(12) = 0.7332296 − 0.0039727 = **0.7292569**; F(13) = 0.7664668 − 0.0035139 = **0.7629529**; F(14) = 0.7971183 − 0.0024404 = **0.7946779**; F(21) = 0.8931529 − 0.0011584 = **0.8919945**; F(28) = 0.9445563 − 0.0005975 = **0.9439588**; F(35) = 0.9692 − 0.000275 = **0.968925**.

Median check: 0.5 lies between F(7) = 0.4428434 and F(8) = 0.5162907 → 7 + 0.0571566/0.0734473 = **7.778 d** ✔.
Daily increments 0.017, 0.037, 0.062, 0.077, 0.083, 0.083, 0.079, 0.073, 0.067, 0.057, 0.049, 0.040, 0.034, 0.032 — unimodal, mode at days 4–5 ✔.

* **horizon 0** = (1/7)[F(6)+F(5)+F(4)+F(3)+F(2)+F(1)+F(0)] = (1/7)(0.3637750 + 0.2805767 + 0.1972468 + 0.1205739 + 0.0585710 + 0.0213624 + 0.0042436) = 1.0463494/7 = **0.1494785**
* cum by +1 = (1/7)[F(13)…F(7)] = (1/7)(0.7629529 + 0.7292569 + 0.6894371 + 0.6402684 + 0.5837358 + 0.5162907 + 0.4428434) = 4.3647852/7 = **0.6235408** → incremental +1 = **0.4740623**
* cum by +2 = (1/7)[F(20)…F(14)]; step (0.8919945 − 0.7946779)/7 = **0.0139024**/day, so the mean equals F(17) = 0.7946779 + 3 × 0.0139024 = **0.8363850** → incremental +2 = **0.2128442**
* cum by +3 = mean of F(21…27) = F(24); step (0.9439588 − 0.8919945)/7 = 0.0074235; F(24) = 0.8919945 + 0.0222704 = **0.9142649** → incremental +3 = **0.0778799**
* cum by +4 = mean of F(28…34) = F(31); step (0.968925 − 0.9439588)/7 = 0.0035666; F(31) = 0.9439588 + 0.0106998 = **0.9546586** → incremental +4 = **0.0403937**; **beyond +4 = 0.0453414**
* Check: 0.1494785 + 0.4740623 + 0.2128442 + 0.0778799 + 0.0403937 + 0.0453414 = **1.0000000** ✔

**Lump shift (cases): δ = 0.055, held at last run's value.** Moved out of +1 into (+2, +3, +4) in proportions (0.55, 0.30, 0.15): +2 (+0.030250), +3 (+0.016500), +4 (+0.008250).
*Not raised, because:* week 45 produced **no case-side retrospective movement at all** (the only ±1 is a source-conflict artefact that nets to zero); WHO's week-44 aggregates reproduce the INSP daily sums exactly on three independent quantities; the laboratory network has grown to 30 sites at ≈9 % utilisation, so catch-up can be absorbed smoothly rather than in blocks.
*Not cut, because:* a whole publication day was skipped and recovered as a 136-case two-day lump (within-week, so it does not cross a horizon, but it is a demonstrated lumping mechanism); the strike repeatedly stops and restarts activity in named zones, which is an activity-stops-then-discharges mechanism; Buta's samples were left explicitly pending.

**Cases (DRC): w = (0.149, 0.419, 0.243, 0.094, 0.049), beyond +4 = 0.045**
(unrounded 0.1494785, 0.4190623, 0.2430942, 0.0943799, 0.0486437, 0.0453414; Σ = 1.0000000 ✔ — 0.1494785 + 0.4190623 = 0.5685408; +0.2430942 = 0.8116350; +0.0943799 = 0.9060149; +0.0486437 = 0.9546586; +0.0453414 = 1.0000000)

### 4.2 Death lane — net stage arithmetic, week 44 → week 45

The death lane inherits the **shared net of +0.11 d** (§4.1) and adds death-specific terms:

| Death-specific change, measured or named | Effect |
|---|---|
| **The +314 Ituri death batch did NOT arrive.** Over the whole of the week after it was identified, the national cumulative moved 5 103 → 5 323 with every day equal to its own narrative count, Ituri's provincial cumulative likewise, the previously blank 30 October cell was written at the un-harmonised 5 058, and WHO's report 24 independently gives 5 126 at 1 November. Last run's +0.10 d harmonisation charge is therefore **largely withdrawn** | **−0.07 d** |
| **Community-death share 64.85 % → 61.01 %** (97 of 159); intra-CTE share **35.15 % → 38.99 %**, moving mass back into the fastest, same-day-attributable lane | **−0.06 d** |
| **Ituri swab coverage of burial alerts 63.34 % → 64.82 %** (199 of 307) and swabs/burials 94.5 % → **97.1 %** | **−0.03 d** |
| **Every death day in the cohort week reconciles exactly** to its own narrative count (38 implied, 34, 32, 37, 35, 21 = 197 = the series) — no residual retrospective movement inside week 45 | **−0.02 d** |
| **North Kivu swabs/burials 102.4 % → 95.8 %** (183 swabs for 191 burials), in the province that now supplies the plurality of confirmations, with 23 and 25 burials postponed on 3–4 November | **+0.06 d** |
| **Ituri recorded 22 swab failures on 4 November alone**, against 13–16/day in week 44, with burial coverage flat at 66.8 % | **+0.04 d** |
| **The strike broke the post-mortem channel in Bas-Uélé** — "no complete safe and dignified burial could be carried out" on 3 November and five Viadana control points down every day — and WHO attributes outstanding safe-burial requests to the strikes generally; **Bafwasende (Tshopo) remains shut** | **+0.04 d** |
| **The Sunday death-reporting share collapsed to 9.62 %** (23 of 239) from 16–19 % in weeks 41–43, and horizon 0 is cut on a Sunday — charged **above** the case lane's +0.03 because the fall was proportionally larger | **+0.04 d** |
| **A third of North Kivu's patients are managed outside designated treatment centres** (179–233 of 541–634), where death attribution runs through the slower post-mortem route | **+0.03 d** |
| **The inter-agency death discrepancy is unresolved**: Africa CDC's 1 November continental brief carries Ituri at 3 750 and a 51.6 % national case-fatality rate while INSP's series and WHO's report 24 carry the lower track. Whatever its resolution, a 314-death gap (9.1 % of the province's cumulative deaths) demonstrably sat unreconciled between databases. Charged mostly on the **tail and the L factor**, lightly on the median | **+0.03 d** |
| **A third repatriated cross-border body notified without a sample** (Kavimvira, 3 November) | **+0.02 d** |
| **Death-specific net** | **+0.08 d** |

Death-specific sum: negatives −0.07 − 0.06 − 0.03 − 0.02 = **−0.18**; positives +0.06 + 0.04 + 0.04 + 0.04 + 0.03 + 0.03 + 0.02 = **+0.26**. Net **+0.08 d**. **Total death-lane shift = +0.11 + 0.08 = +0.19 d.**

*Judgement calls stated.* The four **measured** death-lane indicators net to roughly zero (community share −0.06, Ituri swabs −0.03, NK swabs +0.06, Ituri swab failures +0.04 = **+0.01**); the +0.07 remainder is the contextual block minus the harmonisation withdrawal. A reader who dropped the contextual block entirely and kept only measured stages on both lanes would get **−0.12 + 0.01 = −0.11 d**, a death median of ≈9.88 d and a death headline near **0.909** instead of 0.917 — a much tighter sensitivity than the case lane's, because the harmonisation withdrawal and the community-share improvement are themselves measured.

**Death CDF** (median **10.18 d**, last run 9.99 d). Same device, shift 0.19 × the prior's local density.
Prior F: 0.0007441, 0.0112841, 0.0301517, 0.0612999, 0.1108662, 0.1743910, 0.2439103, 0.3136959, 0.3806428, 0.4430145, 0.5003579, 0.5533531, 0.5998579, 0.6388129, 0.6776551 at t = 0…14; F(21) = 0.8210848; F(28) = 0.8919712; F(35) = 0.9299486.
f(0..14) = 0.0056421, 0.0147038, 0.0250079, 0.0403573, 0.0565456, 0.0665221, 0.0696525, 0.0683663, 0.0646593, 0.0598576, 0.0551693, 0.049750, 0.0427299, 0.0388986, 0.0296661; f(21) = 0.0153083; f(28) = 0.0077760; f(35) = 0.0040.

F(0) = 0.0007441 − 0.19 × 0.0056421 = −0.0003279, which is negative, so the **floor rule** applies: no anchor may be cut below half its prior value, giving F(0) = **0.0003721**. (This is the only anchor that binds.)
F(1) = 0.0112841 − 0.0027937 = **0.0084904**; F(2) = 0.0301517 − 0.0047515 = **0.0254002**; F(3) = 0.0612999 − 0.0076679 = **0.0536320**; F(4) = 0.1108662 − 0.0107437 = **0.1001226**; F(5) = 0.1743910 − 0.0126392 = **0.1617518**; F(6) = 0.2439103 − 0.0132340 = **0.2306763**; F(7) = 0.3136959 − 0.0129896 = **0.3007063**; F(8) = 0.3806428 − 0.0122853 = **0.3683575**; F(9) = 0.4430145 − 0.0113729 = **0.4316416**; F(10) = 0.5003579 − 0.0104822 = **0.4898757**; F(11) = 0.5533531 − 0.0094525 = **0.5439006**; F(12) = 0.5998579 − 0.0081187 = **0.5917392**; F(13) = 0.6388129 − 0.0073907 = **0.6314222**; F(14) = 0.6776551 − 0.0056366 = **0.6720185**; F(21) = 0.8210848 − 0.0029086 = **0.8181762**; F(28) = 0.8919712 − 0.0014774 = **0.8904938**; F(35) = 0.9299486 − 0.00076 = **0.9291886**.

Median check: 0.5 lies between F(10) = 0.4898757 and F(11) = 0.5439006 → 10 + 0.0101243/0.0540249 = **10.187 d** ✔.

* horizon 0 = (1/7)(0.2306763 + 0.1617518 + 0.1001226 + 0.0536320 + 0.0254002 + 0.0084904 + 0.0003721) = 0.5804454/7 = **0.0829208**
* cum +1 = (1/7)(0.6314222 + 0.5917392 + 0.5439006 + 0.4898757 + 0.4316416 + 0.3683575 + 0.3007063) = 3.3576431/7 = **0.4796633** → incremental **0.3967425**
* cum +2 = mean of F(14…20) = F(17); step (0.8181762 − 0.6720185)/7 = 0.0208797; F(17) = 0.6720185 + 0.0626390 = **0.7346576** → incremental **0.2549943**
* cum +3 = mean of F(21…27) = F(24); step (0.8904938 − 0.8181762)/7 = 0.0103311; F(24) = 0.8181762 + 0.0309932 = **0.8491694** → incremental **0.1145119**
* cum +4 = mean of F(28…34) = F(31); step (0.9291886 − 0.8904938)/7 = 0.0055278; F(31) = 0.8904938 + 0.0165835 = **0.9070773** → incremental **0.0579078**; **beyond +4 = 0.0929227**
* Check: 0.0829208 + 0.3967425 + 0.2549943 + 0.1145119 + 0.0579078 + 0.0929227 = **1.0000000** ✔

**Lump shift (deaths): δ = 0.060, CUT from last run's 0.072** out of +1 into +2 (+0.033000), +3 (+0.018000), +4 (+0.009000).
*Cut because* the single piece of evidence that drove last run's rise — a measured +314 batch apparently about to land — produced **nothing** in the following week: no batch of any size entered the national or the provincial series, the series wrote the un-harmonised figure into the formerly blank cell, and WHO's independent weekly report agrees with the lower track. A batch that does not appear in week +1, and that the two agencies publishing the reference series decline to carry, is not well modelled as mass waiting to land at +1…+4.
*Not cut further* (i.e. not back to the 0.056 of two runs ago) because the inter-agency gap is still open, North Kivu has stopped swabbing every body it buries, Bas-Uélé's burial channel was broken by the strike and Bafwasende is shut — all mechanisms that discharge in blocks when they resume.

**Beyond-+4 anchor.** The harmonisation still calibrates the very-late tail: **314 / 3 750 = 8.37 %** of Ituri's deaths on the harmonised basis sat outside the published series at a point in time, spanning ~25 weeks of occurrence, i.e. almost all of it more than four weeks after death; nationally 314/5 372 = 5.85 %. WHO's July measurement of batch reporting (174 of 470 weekly death additions = **37.0 %** identified as retrospective reconciliation) brackets it from above for a harmonisation-heavy period. The model's **0.0929** sits inside that range and is **held essentially unchanged** (0.0918 → 0.0929) — deliberately, because the week's news moves the *timing* of the batch later rather than removing it. By contrast the same exercise moved **no cases**, which is why the case beyond-+4 tail stays at **0.0453**.

**Deaths (DRC): w = (0.083, 0.337, 0.288, 0.133, 0.067), beyond +4 = 0.093**
(unrounded 0.0829208, 0.3367425, 0.2879943, 0.1325119, 0.0669078, 0.0929227; Σ = 1.0000000 ✔ — 0.0829208 + 0.3367425 = 0.4196633; +0.2879943 = 0.7076576; +0.1325119 = 0.8401695; +0.0669078 = 0.9070773; +0.0929227 = 1.0000000)

### 4.3 Mapping the PMF to the reported quantities (medians)

`unreported_this_week = 1 − w0`; `late_report_+k = w_k`; `still_unreported_+k = 1 − Σ_{j≤k} w_j`; and identically `still_+4 = tail`.

**DRC cases:** 1 − 0.1494785 = **0.851**; late +1 **0.419**, +2 **0.243**, +3 **0.094**, +4 **0.049**; still +1 = 0.8505215 − 0.4190623 = **0.431**, +2 = 0.4314592 − 0.2430942 = **0.188**, +3 = 0.1883650 − 0.0943799 = **0.094**, +4 = 0.0939851 − 0.0486437 = **0.045**.
*Cross-check:* 0.419 + 0.243 + 0.094 + 0.049 + 0.045 = 0.850 against `unreported` 0.851 — a **0.001 rounding gap**. On the unrounded values 0.4190623 + 0.2430942 + 0.0943799 + 0.0486437 + 0.0453414 = **0.8505215** = `unreported` exactly ✔. Still chain 0.851 → 0.431 → 0.188 → 0.094 → 0.045, non-increasing ✔.

**DRC deaths:** 1 − 0.0829208 = **0.917**; late +1 **0.337**, +2 **0.288**, +3 **0.133**, +4 **0.067**; still +1 = 0.9170792 − 0.3367425 = **0.580**, +2 = 0.5803367 − 0.2879943 = **0.292**, +3 = 0.2923424 − 0.1325119 = **0.160**, +4 = 0.1598305 − 0.0669078 = **0.093**.
*Cross-check:* 0.337 + 0.288 + 0.133 + 0.067 + 0.093 = 0.918 against 0.917 — a 0.001 rounding gap; exact on the unrounded values (0.3367425 + 0.2879943 + 0.1325119 + 0.0669078 + 0.0929227 = 0.9170792) ✔. Still chain 0.917 → 0.580 → 0.292 → 0.160 → 0.093, non-increasing ✔.

### 4.4 Interval construction and the dependence assumed

Two latent factors, assumed independent of each other.

**Factor S — pipeline speed.** Five internally coherent scenarios, each a valid PMF summing to 1, placed at the 5th / 25th / 50th / 75th / 95th percentiles. Their spread is set by the range of onset→report medians the in-repo evidence permits: at the fast end Uganda's 6-day and Kenya's 2-day intervals (urban, high-attention single-case detections); at the slow end Abuja's **13-day** onset→laboratory-confirmation interval in a well-resourced urban setting, the outbreak-origin back-calculation (16 d to alert, 25 d to laboratory confirmation), the 33-day backfill of weekly report 13 and the continued absence of reports 16, 20 and 22. Scenario PMFs are obtained by **interpolating the prior run's scenario ladder in median-delay space**, exactly as the prior did, and the resulting deviations from the interpolated central are added to this run's CDF-derived central (so the central stays the primary calculation and the ladder supplies only the spread).

**The bands are WIDENED this run** — by **8 % on cases and 6 % on deaths** relative to last run's deviations — for three specific reasons, which reverse last run's 5 %/2 % narrowing:
1. **Last run's Sunday projection failed badly.** It projected Sunday 1 November at ≈102 cases and ≈43 deaths against actuals of **65 and 23**, and the whole week at ≈509/≈259 against **472/239** (§6). The weekday pattern is no longer stable, and the Sunday share has moved from ~19 % to 13.8 % (cases) and from ~17 % to 9.6 % (deaths).
2. **A whole reporting day of the cohort week was not published**, the first such break in twelve weeks, leaving five distinctly observed days instead of six and removing two days of operational detail.
3. Offsetting, and the reason the widening is 8 %/6 % rather than more: **WHO's week-44 aggregates reproduce the INSP daily sums exactly** on alerts, validated suspects and 21-day case notifications, and the weekly lane has returned. Deaths are widened less than cases because the death lane's dominant uncertainty — the fate of the +314 — moved from "unknown timing inside the window" to "did not arrive", which is a *reduction* in one component offset by the inter-agency gap remaining open.

Scenario medians: cases, prior deviations (−2.14, −1.19, 0, +1.38, +3.37) widened 8 % to −2.31, −1.29, 0, +1.49, +3.64 and recentred on 7.78 → **5.47, 6.49, 7.78, 9.27, 11.42 d**. Deaths, prior deviations (−2.86, −1.49, 0, +1.65, +3.90) widened 6 % to −3.03, −1.58, 0, +1.75, +4.13 and recentred on 10.18 → **7.15, 8.60, 10.18, 11.93, 14.31 d**.

| Scenario (cases) | median delay | w0 | w+1 | w+2 | w+3 | w+4 | tail |
|---|---|---|---|---|---|---|---|
| fast (5th) | ≈ 5.47 d | 0.258 | 0.456 | 0.170 | 0.063 | 0.029 | 0.023 |
| fast-50 (25th) | ≈ 6.49 d | 0.210 | 0.443 | 0.200 | 0.076 | 0.038 | 0.033 |
| median | 7.78 d | 0.149 | 0.419 | 0.243 | 0.094 | 0.049 | 0.045 |
| slow-50 (75th) | ≈ 9.27 d | 0.119 | 0.378 | 0.261 | 0.116 | 0.062 | 0.064 |
| slow (95th) | ≈ 11.42 d | 0.073 | 0.322 | 0.288 | 0.140 | 0.080 | 0.097 |

| Scenario (deaths) | median delay | w0 | w+1 | w+2 | w+3 | w+4 | tail |
|---|---|---|---|---|---|---|---|
| fast (5th) | ≈ 7.15 d | 0.183 | 0.406 | 0.209 | 0.093 | 0.049 | 0.060 |
| fast-50 (25th) | ≈ 8.60 d | 0.134 | 0.373 | 0.246 | 0.113 | 0.059 | 0.075 |
| median | 10.18 d | 0.083 | 0.337 | 0.288 | 0.133 | 0.067 | 0.093 |
| slow-50 (75th) | ≈ 11.93 d | 0.069 | 0.275 | 0.291 | 0.150 | 0.083 | 0.132 |
| slow (95th) | ≈ 14.31 d | 0.036 | 0.220 | 0.295 | 0.171 | 0.098 | 0.181 |

Each row sums to 1.000, verified by hand (cases fast: 0.258 + 0.456 = 0.714; +0.170 = 0.884; +0.063 = 0.947; +0.029 = 0.976; +0.023 = 0.999 ✔ to rounding. cases slow: 0.073 + 0.322 = 0.395; +0.288 = 0.683; +0.140 = 0.823; +0.080 = 0.903; +0.097 = 1.000 ✔. deaths slow-50: 0.069 + 0.275 = 0.344; +0.291 = 0.635; +0.150 = 0.785; +0.083 = 0.868; +0.132 = 1.000 ✔).
Along S, `unreported_this_week` and every `still_unreported_+k` move **together and monotonically**, which is what guarantees `still_unreported` is non-increasing in k **at every quantile column**. Along S, `late_report_+1` moves in the **opposite** direction to `late_report_+2..+4`.

Derived S-ladder values (cases): `unreported` 0.746 / 0.794 / 0.851 / 0.885 / 0.931; `still_+1` 0.287 / 0.348 / 0.431 / 0.503 / 0.605; `still_+2` 0.114 / 0.145 / 0.188 / 0.239 / 0.315; `still_+3` 0.051 / 0.069 / 0.094 / 0.124 / 0.175; `still_+4` 0.022 / 0.031 / 0.045 / 0.062 / 0.095.
(deaths): `unreported` 0.822 / 0.871 / 0.917 / 0.936 / 0.969; `still_+1` 0.402 / 0.484 / 0.580 / 0.647 / 0.735; `still_+2` 0.195 / 0.240 / 0.292 / 0.357 / 0.441; `still_+3` 0.105 / 0.129 / 0.160 / 0.210 / 0.274; `still_+4` 0.058 / 0.073 / 0.093 / 0.130 / 0.178.
*(Worked example of a ladder entry.* Cases, 95th percentile `unreported`: the interpolated scenario at 11.42 d has w0 = 0.072789, so U = 0.927211; the interpolated **central** at 7.78 d has w0 = 0.153449, so U = 0.846551; the deviation is +0.080660, which added to the CDF-derived central 0.850522 gives **0.931182 → 0.931**.)

**Factor L — lump timing.** The timing of a retrospective reconciliation event. L shifts δ of mass between +1 and (+2, +3, +4) in the proportions (0.55, 0.30, 0.15), **leaving w0 and the tail unchanged**, with **δ = ±0.076 for cases (unchanged) and ±0.092 for deaths (cut from ±0.110)** at its 12.5th/87.5th points (probability 0.25 / 0.50 / 0.25 on L−/L0/L+).
*The death half-range is cut by a sixth* because the batch that justified last run's rise did not arrive in week +1 and the reference series has written the un-harmonised figure; the residual uncertainty about *which* of weeks +1…+4 it lands in has shrunk, and what remains has migrated to the far tail and to the never-reported question. *The case half-range is unchanged* because week 45 produced no case-side retrospective movement at all but did produce a skipped publication day.
Var(L) = 2 × 0.25 × δ² = 0.5δ², so σ_L = δ√0.5: **cases 0.0537401, deaths 0.0650538**. Because L leaves w0 and the tail untouched, it does **not** affect `unreported_this_week` or `still_unreported_+4`. On `still_+k` the L-induced shift is δ (k = 1), 0.45δ (k = 2), 0.15δ (k = 3), 0 (k = 4); on `late_+k` it is δ, 0.55δ, 0.30δ, 0.15δ.

**Assembly.**
* `unreported_this_week` and `still_unreported_+4`: read straight off the S ladder, interpolated between the five anchors **linearly in the standard-normal quantile z** (z = −1.645, −1.282, −1.036, −0.842, −0.674, −0.524, −0.385, −0.253, −0.126, 0, …, +1.645).
* `still_unreported_+1/+2/+3`: the same S ladder, with deviations from the median scaled by the S⊕L variance inflation √(1 + σ²_{L,eff}/σ²_S) — **cases 1.143546, 1.075347, 1.022598**; **deaths 1.189397, 1.073723, 1.017912**.
 (Worked: cases +1, σ_S = (0.605339 − 0.286598)/3.29 = 0.318741/3.29 = 0.0968818; σ_L = 0.0537401; ratio = √(1 + 0.554703²) = √1.307695 = **1.143546**. Deaths +1, σ_S = (0.734576 − 0.402206)/3.29 = 0.1010243; σ_L = 0.0650538; ratio = √(1 + 0.643944²) = √1.414664 = **1.189397**.)
* `late_report_+k`: **marginal** quantiles, median ± z·σ with σ = √(σ²_S + σ²_{L,eff}).
 (Cases +1: σ_S = (0.459530 − 0.325842)/3.29 = 0.0406347, σ_{L,eff} = 0.0537401, σ = √(0.00165118 + 0.00288800) = **0.0673734**; +2: 0.0357271 ⊕ 0.0295571 = **0.0463687**; +3: 0.0234498 ⊕ 0.0161220 = **0.0284572**; +4: 0.0154259 ⊕ 0.0080610 = **0.0174052**. Deaths +1: 0.0563128 ⊕ 0.0650538 = **0.0860415**; +2: 0.0261547 ⊕ 0.0357796 = **0.0443198**; +3: 0.0235428 ⊕ 0.0195161 = **0.0305801**; +4: 0.0147361 ⊕ 0.0097581 = **0.0176740**.)

*Worked examples of single CSV cells, so the reader can reproduce any of them.*
**Cases `unreported_this_week`, `lo80`** (10th percentile, z = −1.282): the S anchors at z = −1.645 and z = −0.674 are 0.746129 and 0.794425, slope = 0.048296/0.971 = 0.0497384 per unit z; value = 0.746129 + (1.645 − 1.282) × 0.0497384 = 0.746129 + 0.018055 = **0.764**.
**Cases `still_unreported_+1`, `hi30`** (65th percentile, z = +0.385): the inflated anchor at z = +0.674 is 0.431459 + 1.143546 × (0.502701 − 0.431459) = 0.431459 + 0.081468 = 0.512927, slope = 0.081468/0.674 = 0.1208723; value = 0.431459 + 0.385 × 0.1208723 = 0.431459 + 0.046536 = **0.478**.
**Deaths `late_report_+3`, `hi50`** (75th percentile, z = +0.674): 0.1325119 + 0.674 × 0.0305801 = 0.1325119 + 0.020611 = **0.153**.
**Deaths `still_unreported_+4`, `lo50`** (25th percentile, z = −0.674): read straight off the S ladder = **0.073**.
**Deaths `unreported_this_week`, `lo10`** (45th percentile, z = −0.126): the anchors at z = −0.674 and z = 0 are 0.871275 and 0.917079, slope = 0.045804/0.674 = 0.0679585; value = 0.871275 + (0.674 − 0.126) × 0.0679585 = 0.871275 + 0.037241 = **0.909**.

**Stated dependence.** Within a metric, `unreported` and all `still` rows are perfectly rank-correlated through S; `late_+1` is negatively rank-correlated with them through S and positively through L; `late_+2..+4` are positively correlated with the `still` rows through S. The `late_report` rows are therefore **marginals of the joint, not a single scenario read**, which is why the identity holds only approximately across quantile columns (and why the symmetric-normal treatment of the `late` marginals approximates a mildly skewed true marginal). The two metrics are assumed strongly but not perfectly dependent — they share a front end but differ in the post-mortem lane, and this run's harmonisation evidence bears on only one of them; each metric's rows are internally coherent.

---

## 5. Implied counts (context only, not the deliverable)

Horizon 0 covers the full cohort week, so the PMF `w` is also the full-week report-week weight set. With a geometric occurrence-week trajectory E_v = E₄₅·g^(v−45), the report-date increment in week 45 equals E₄₅·Σ_k w_k g^(−k).

* **Cases.** Σ w_k g^(−k) = 0.149 + 0.419/g + 0.243/g² + 0.094/g³ + 0.049/g⁴ = **1.030** at g = 0.95, **0.969** at g = 0.99, **0.955** at g = 1.00, **0.891** at g = 1.05. Against the projected week-45 report-date flow of ≈ 468 (§2.1): E₄₅ ≈ **454** (g = 0.95), **483** (g = 0.99), **490** (g = 1.00), **526** (g = 1.05). The case report-date flow fell 472 → ≈468, so **E₄₅ ≈ 455–525, centre ≈ 483**.
 In hand by 8 November ≈ 0.149 × 483 ≈ **72**; late arrivals ≈ **+1 202, +2 117, +3 46, +4 24** (Σ ≈ 389), with ≈ **22** after +4. (72 + 202 + 117 + 46 + 24 + 22 = 483 ✔)
* **Deaths.** Σ w_k g^(−k) = 0.083 + 0.337/g + 0.288/g² + 0.133/g³ + 0.067/g⁴ = **1.032** at g = 0.93, **0.957** at g = 0.97, **0.907** at g = 1.00. Against the projected ≈ 231: E₄₅ ≈ **224** (g = 0.93), **241** (g = 0.97), **255** (g = 1.00). The death flow fell 8.7 % week on week, so **E₄₅ ≈ 224–255, centre ≈ 241**.
 In hand ≈ 0.083 × 241 = **20**; late ≈ **+1 81, +2 69, +3 32, +4 16** (Σ ≈ 198), with ≈ **22** after +4. (20 + 81 + 69 + 32 + 16 + 22 = 240 ≈ 241 ✔)
* **Reconciliation check — it holds for a second consecutive run.** The implied cohort ratio 241/483 = **49.9 %** sits close to the reported cumulative case fatality **5 323/10 920 = 48.75 %** (SitRep N°177), and the week-45 report-date ratio is 197/388 = **50.8 %**. All three now agree within about a point, which is an independent check that the death PMF used here, with its long right tail, is the shape that makes the cohort reconcile.
* **Caveat.** Σ w_k g^(−k) is sensitive to g, the two lanes have different g, the Sunday projection carries ±5 % on cases, one cohort day's counts are only recoverable by subtraction, and the sum ignores inflow from occurrence weeks older than −4. **Treat all counts as order-of-magnitude; the deliverable is the fractions.**

---

## 6. Calibration against the 2026-11-03 prior, and what changed

No `prior_forecasts/` mount this run. `reasoning/2026-11-03_future-underreporting.md` and `forecasts/future_underreporting/2026-11-03.csv` are the operative prior.

| | prior (week 44, anchor 31 Oct) | this run (week 45, anchor 7 Nov) |
|---|---|---|
| anchor coverage of the cohort week | 6 of 7 days observed; Sunday 1 Nov projected | **5 of 7 distinctly observed**; 2 Nov bridged, 8 Nov projected |
| cases w0 (conditional) | 0.156 | **0.149** |
| deaths w0 | 0.090 | **0.083** |
| cases `unreported_this_week` | 0.844 | **0.851** |
| deaths `unreported_this_week` | 0.910 | **0.917** |
| cases `still_+4` | 0.045 | **0.045** |
| deaths `still_+4` | 0.092 | **0.093** |
| case delay median | 7.67 d | **7.78 d** |
| death delay median | 9.99 d | **10.18 d** |
| deaths : cases identified-batch ratio | 3.853 (1.522 excl. harmonisation) | **3.864 (1.526 excl.)**; effective weight on the +314 cut 0.6 → **0.35** |
| lump shift, cases / deaths | 0.055 / 0.072 | **0.055 / 0.060** |
| L half-range, cases / deaths | ±0.076 / ±0.110 | **±0.076 / ±0.092** |
| 90 % width, cases `unreported` | 0.174 | **0.185** |
| 90 % width, deaths `unreported` | 0.142 | **0.147** |

**What the prior got right, now observable.**
1. **"The missing Sunday is delay, not loss" holds for an eleventh time** — Sunday 1 November arrived at 10 532 / 5 126 and its sitrep was ingested at `date_report 2026-11-02`, D+1 like every other day.
2. **The prior's refusal to let the harmonisation move the median much was correct.** It held the harmonisation term at +0.10 d on a batch 1.21× a whole week's death flow, explicitly because "its effect is overwhelmingly on *when* mass arrives, not on the median lag of an ordinary death". Had it been charged at anything like its size, this run would be reversing a much larger error.
3. **The prior's reading that week 43's death jump was partly retrospective attribution continues to hold.** Week 44's death flow fell further (239 against 285) and the implied cohort case fatality again reconciles with the reported cumulative (49.9 % vs 48.75 %, §5).
4. **The "pair throughput with positivity" rule earns its place again**, flagging week 45 as a **widening** net (+3.9 % throughput at −1.48 points positivity) where week 44 was narrowing, and catching the specimen-queue recovery (0.873 → 0.891).
5. **The hit-rate rule for reporting lanes was right not to over-react.** Last run the WHO weekly lane had lapsed and was charged only +0.03 d; this run it returned with report 24, and the charge reverses cleanly to −0.04 d.

**What the prior got wrong or over-read, and what I changed.**
6. **The Sunday projection was badly wrong in both metrics, in the opposite direction to the run before.** The prior weighted the Sunday-share method 0.75 *because* it had been validated on 25 October, and projected week 44 at **≈509 cases (range 495–525) and ≈259 deaths (range 248–272)**. Observed: **472 and 239** — both **outside** the stated ranges. Sunday 1 November came in at **65 cases and 23 deaths** against projections of ≈102 and ≈43, a Sunday share of 13.77 % and 9.62 % against the 19.29 % and 18.00 % assumed. *Changes:* (a) the Sunday share is now estimated from a **trailing-weighted** four-week mean (0.1/0.2/0.3/0.4) that gives the most recent, lowest week the largest weight, and the full spread of defensible answers is reported (§2.1); (b) the band narrowing the prior applied **is reversed and then some** — bands are widened 8 % on cases and 6 % on deaths; (c) the collapse in the Sunday share is charged explicitly as a slowing term (+0.03 d cases, +0.04 d deaths), because horizon 0 is cut on a Sunday.
7. **The prior's central judgement call — that the +314 was "a real, identified, outstanding late-death stream" about to land — is not supported by what followed.** It raised the death lump shift 0.056 → 0.072 and the death L half-range ±0.082 → ±0.110 on that basis. A full week later the national series has taken no batch, has written the un-harmonised 5 058 into the formerly blank cell, and WHO's report 24 independently confirms 5 126. *Changes:* the death lump shift is cut **0.072 → 0.060**, the death L half-range **±0.110 → ±0.092**, the effective weight on the +314 in §3.1 is cut from ≈0.6 to **≈0.35**, and the median charge for it is **withdrawn at −0.07 d**. What is deliberately **not** cut is the beyond-+4 death tail (0.092 → 0.093): the lesson is that the batch, if it arrives, arrives **later than four weeks**, not that it does not exist. The prior's own §7 anticipated exactly this branch ("if it lands later, or is silently absorbed into daily increments over months, the beyond-+4 share is larger").
8. **The prior treated the external sources as converging on the series.** They have not: Africa CDC's 1 November continental brief carries the +314 and the 51.6 % case-fatality rate while INSP's series and WHO's report 24 do not. *Change:* §3.1 now carries **two** death numerators explicitly rather than one with a sensitivity note, and §1.1 note 2 records the disagreement with the series as the task requires.
9. **The prior assumed the daily INSP lane was effectively unbreakable** ("unbroken and fast… D+1 ingest every day"). It broke: **no sitrep at all for reporting day 2 November**. *Change:* charged at +0.05 d; the cohort week is now described as 5 of 7 distinctly observed days; bands widened; and §1.1 note 4 shows how the day is recovered by subtraction.
10. **The prior over-read the North Kivu death-confirmation lane as "keeping functioning".** Week 45 shows NK swabbing **below** burials for the first time (95.8 % against 102.4 %) while the province becomes the epicentre. *Change:* the NK term flips from −0.03 d to **+0.06 d**.
11. **The prior charged the strike at +0.06 d as a widening level.** The evidence has since changed in kind — a whole province's care paralysed with 36.5 % staffing, a named treatment centre not transmitting case-management data, control points down for two months' arrears, WHO attributing five specific surveillance failures. *Change:* charged at **+0.08 d**, still capped below its first-run charge of +0.12.
12. **The prior could not use any weekly cross-check.** It now exists and is excellent: WHO's week-44 alert total (24 532), validated-suspect total (3 550) and 21-day case count (1 466) each reproduce the INSP daily sums **exactly**. *Change:* a new −0.04 d accelerant on the case lane, and an explicit note that the case-side report stream is not hiding a batch — which is why the **case** lump shift is held rather than raised despite the publication gap.

**Net effect.** Both lanes are slower again — cases 7.67 → **7.78 d** (headline 0.844 → **0.851**) and deaths 9.99 → **10.18 d** (headline 0.910 → **0.917**) — but for the first time the slowing is driven by the *contextual* block alone while the *measured* stages improved (−0.12 d on the shared block). The bands **widen** about 8 % on cases and 6 % on deaths. The gap between the metrics widens slightly (2.32 → 2.40 d) even though the harmonisation charge was withdrawn, because the death-specific channels (North Kivu swabbing, Bas-Uélé burials, Ituri swab failures, the Sunday collapse) deteriorated more than the case channels.

---

## 7. Uncertainties

* **No empirical delay distribution exists anywhere in the repo.** The 7.78-day case median and 10.18-day death median are inferred from pipeline stages plus four single-case intervals (Kenya 2 days, Uganda 6 days, Abuja 13 days, the outbreak-origin back-calculation 16–25 days), none of which is a rural Congolese occurrence week. Onset dates were missing for **20.9 %** of DRC confirmed cases at the last published count (**3 August**, now fourteen weeks stale), and nothing lets me test the uniform-onset-within-week assumption. If onsets skew late in the week, w0 falls and `unreported_this_week` rises.
* **The case lane's +0.11 d rests entirely on unmeasured context.** The measured stages net to **−0.12 d**; discounting the contextual block gives a case headline near **0.837** rather than 0.851. That is the single least robust number in this file, and it is a larger sensitivity than last run's equivalent.
* **The +314's fate is still open and the agencies disagree.** It is in Africa CDC's 1 November brief and not in INSP's series or WHO's report 24. If it eventually enters the national cumulative it will move `late_+k` or the beyond-+4 share without changing `unreported_this_week`; if it never does, it belongs to the separate underreporting task and the death tail modelled here (0.093) is somewhat too fat. Its occurrence-week distribution is unknown in either case.
* **Two of the cohort's seven days have no operational record** (2 and 8 November) and a third has only the national line. Every stage rate in §3.2 rests on three to five days, so a single bad day (6 November's 75.4 % contact follow-up and 92.3 % verification) carries 25 % of the weekly weight.
* **The Sunday projection is now demonstrably unstable.** The three defensible methods give W₄₅ = 450, 468 and 473 cases (a 5 % spread) and 218, 230 and 234 deaths. This is why the bands widened; it does not bias the central fractions, which come from the delay CDF, but it does drive §5's implied counts.
* **The slowing terms are mostly unmeasured.** The strike contributes +0.08 d, the publication gap +0.05 d, laboratory outages +0.04 d, point-of-entry +0.04 d, the Sunday collapse +0.03 d, insecurity +0.03 d and saturation +0.03 d, and the repository gives dates and named sites but **no measurement** of how many surveillance or burial teams stopped, where, or for how long.
* **Confounders act in both directions.** A 30-laboratory network at >5 000 samples/day running at ≈9.2 % utilisation, with alerts up 13.6 % and investigation at 99.4 %, can absorb a large catch-up quickly — and will **simultaneously accelerate catch-up and surface older backlog**, so late reports at +1/+2 will mix true week-45 cases with pre-week-45 cases; the fractions here are conditional on occurrence week and would be biased *low* on `late_+1` if a large share of the +1 inflow belongs to earlier weeks. Pulling the other way: contact follow-up at 81 % and falling, North Kivu swabbing below burials, Bas-Uélé's burial channel broken by the strike, Buta's samples pending on a generator, Bafwasende shut since 24 October, a third cross-border body unsampled, and a third of North Kivu's patients outside designated centres.
* **Geography: the reporting footprint continues to thin.** The point-of-entry network counted fell from 144–149 sites to 132, Bas-Uélé ran at 50–59 %, South Kivu at 56 %, Nord-Ubangi transmitted no alert data on 1 November and Haut-Uélé neither case-management nor psychosocial data. Occurrences in zones with no channel enter the national count only as reporting matures, possibly after +4.
* **The web-research lane was not refreshed** (newest access 2026-11-03), so the acceptance, effectiveness and external-toll evidence is one week old and is used only as level context.
* **Distinct from permanent undercount.** `still_unreported_+4` (cases **0.045**, deaths **0.093**) is the share of the **eventually-reported** cohort arriving *after* four weeks — very late reports, **not** never-reported cases. Detection-multiplier material in the repository belongs to the separate underreporting task and is **not** used to set any number in this file. The 29 October harmonisation is used here only to the extent that its 314 deaths might still be reported, late; to the extent that they never are, they belong to the other task — which is precisely why the effective weight on them was cut to ≈0.35 this run.

---

## 8. Self-check

* Every fraction in `forecasts/future_underreporting/2026-11-10.csv` lies strictly in (0, 1); no 0.000 or 1.000 appears. Minimum **0.020** (cases `late_report_+4` lo90), maximum **0.969** (deaths `unreported_this_week` hi90).
* **18 rows + header**; 9 rows per metric (1 + 4 + 4); `country` = `DRC` on every row; header matches the specification exactly, in the order `lo90,lo80,lo70,lo60,lo50,lo40,lo30,lo20,lo10,median,hi10,hi20,hi30,hi40,hi50,hi60,hi70,hi80,hi90`; all fractions to 3 decimal places.
* `forecast_date` = 2026-11-10, `anchor_date` = 2026-11-07, `current_week_ending` = 2026-11-08 on every row.
* `horizon` = `0` on every `unreported_this_week` row and `+1`..`+4` on every other row; `horizon_week_ending` = 2026-11-08 at horizon 0 and 2026-11-15 / 2026-11-22 / 2026-11-29 / 2026-12-06 at +1..+4, matching `current_week_ending` + 7k.
* Median coherence, cases: 0.419 + 0.243 + 0.094 + 0.049 + 0.045 = 0.850 against `unreported` 0.851 — a 0.001 rounding gap, exact on the unrounded values (§4.3). Still chain 0.851 → 0.431 → 0.188 → 0.094 → 0.045, non-increasing ✔.
* Median coherence, deaths: 0.337 + 0.288 + 0.133 + 0.067 + 0.093 = 0.918 against 0.917 — a 0.001 rounding gap, exact on the unrounded values. Still chain 0.917 → 0.580 → 0.292 → 0.160 → 0.093, non-increasing ✔.
* `still_unreported` is non-increasing in k and ≤ `unreported_this_week` **at every one of the 19 quantile columns** for both metrics — verified column by column. Cases lo90: 0.746 > 0.266 > 0.108 > 0.050 > 0.022 ✔; lo50: 0.794 > 0.336 > 0.142 > 0.068 > 0.031 ✔; lo10: 0.840 > 0.414 > 0.180 > 0.089 > 0.043 ✔; median: 0.851 > 0.431 > 0.188 > 0.094 > 0.045 ✔; hi50: 0.885 > 0.513 > 0.243 > 0.125 > 0.062 ✔; hi80: 0.914 > 0.586 > 0.294 > 0.157 > 0.083 ✔; hi90: 0.931 > 0.630 > 0.325 > 0.177 > 0.095 ✔. Deaths lo90: 0.822 > 0.369 > 0.188 > 0.104 > 0.058 ✔; lo50: 0.871 > 0.466 > 0.236 > 0.129 > 0.073 ✔; lo10: 0.909 > 0.559 > 0.282 > 0.154 > 0.089 ✔; median: 0.917 > 0.580 > 0.292 > 0.160 > 0.093 ✔; hi50: 0.936 > 0.659 > 0.361 > 0.211 > 0.130 ✔; hi80: 0.957 > 0.725 > 0.418 > 0.251 > 0.160 ✔; hi90: 0.969 > 0.764 > 0.452 > 0.276 > 0.178 ✔. The remaining columns were checked the same way. This holds by construction because those bands are read off internally coherent S scenarios with only a monotone variance inflation applied.
* Ordering `lo90 ≤ lo80 ≤ … ≤ lo10 ≤ median ≤ hi10 ≤ … ≤ hi90` holds on all 18 rows — verified row by row; every assembly slope used is positive.
* Every figure above traces to a file read in this run and listed in §1; every current-outbreak quantity (daily and weekly increments, weekday shares, the harmonisation magnitude and the cumulative totals on either side of it, alert / verification / validation / investigation / transfer volumes, sample counts and positivity, contact-follow-up rates, burial, swab and swab-failure counts, postponed-burial queues, community-alert notification rates, point-of-entry volumes and reporting-completeness rates, bed occupancy and outside-centre patient counts, report-history dates, laboratory-network size and capacity) is quoted with its source file and, where the file is a single long line, the line number.
* All arithmetic was done by hand; **no script was written or run**, and no code was executed to produce any forecast value or intermediate quantity.
* Safety boundary respected: only population-level surveillance aggregates were used; no laboratory, specimen-handling, diagnostic, platform/assay, clinical, dosing or experimental-protocol detail is retrieved, restated, transformed or inferred anywhere in this file.
