# Reporting-delay / backfill nowcast — 2026 Bundibugyo (BDBV) outbreak, DR Congo

**forecast_date:** 2026-10-20 (pipeline runtime contract)
**Information cutoff:** 2026-10-20T00:00:00Z. Everything below comes from files in this repository at `/home/user/Ebola-Forecast-Claude-all-data`. No web access. **Every number was computed by hand; no script was written or run.**
**current reporting week (cohort assessed):** ISO/epi **week 42 = Mon 2026-10-12 → Sun 2026-10-18**, so `current_week_ending = 2026-10-18`.
**anchor_date:** **2026-10-18** — the latest date on or before the cutoff on which the DRC series reports cumulative confirmed cases or deaths. `anchor` = **9 552 cumulative confirmed cases / 4 602 cumulative confirmed deaths** (INSP SitRep **N°157**, reporting day 18 October 2026).
**Horizons:** +1 = 2026-10-25, +2 = 2026-11-01, +3 = 2026-11-08, +4 = 2026-11-15.
**Country:** DRC only. Uganda, France, Kenya enter only through the separate spillover forecast.

**Week arithmetic (re-derived by hand).** Last run established 2026-10-13 as a Tuesday. 2026-10-13 + 7 = **2026-10-20**, also a Tuesday, so the latest Sunday on or before `forecast_date` is **2026-10-18** and the cohort week is **Mon 2026-10-12 → Sun 2026-10-18** (epi week 42; week 41 was 5–11 Oct). Horizon dates: 10-18 + 7 = **10-25**; +14 = **11-01** (October has 31 days, so 25 + 7 = 32 → 1 November); +21 = **11-08**; +28 = **11-15** ✔.

**The single most important structural change this run: `anchor_date` = `current_week_ending` = 2026-10-18.** For the first time in this forecast series the anchor falls exactly on the cohort week's last day, so **all seven reporting days of the cohort week are observed** and **no day has to be projected**. Horizon 0's report-date window (486 confirmed cases / 221 confirmed deaths reported during week 42) is a measurement, not an estimate. Every previous run had to project one or two days from historical weekday shares, and that projection was the largest single contributor to the interval widths. That source of width is gone this run (§4.4).

**Safety boundary.** Everything used below is population-level surveillance aggregation: daily and weekly confirmed case and death counts, alert/verification/validation/investigation/transfer volumes, numbers of samples analysed and aggregate positivity percentages, burial-alert and post-mortem-swab *counts*, contact-follow-up percentages, point-of-entry traveller and screening percentages, laboratory-network size and aggregate daily capacity, community-alert notification percentages, and report-publication dates. Where a repository source mixed these with operational biological, laboratory-method, specimen-handling or clinical-treatment detail, only the high-level epidemiological aggregate was taken and the operational portions were ignored. No such detail is retrieved, restated, transformed or inferred anywhere in this file.

---

## 1. Sources actually read for this run

| File | What was used |
|---|---|
| `data/processed/DRC_numerical_data_daily.csv` | Daily national cumulative series. Rows 100–151 read; header row 1 read. Last data row 151 = `DRC,2026-10-18,9552,4602,2550,,,937,`. **The 2026-10-03 row, absent last run, is now present** (`DRC,2026-10-03,8544,4114,2229,,,824,`). Rows 140 (2026-10-07) and 141 (2026-10-08) **still carry blank confirmed-case and confirmed-death cells**. Handling in §1.1. |
| `data/processed/DRC_numerical_data_daily_metadata.json` | GitHub series now reaches **`latest_date 2026-10-16` = 9 415 / 4 536** (last run it stopped at 10-06); `insp_fallback` keyed to **2026-10-18**, SitRep **N°157**, `pdf_url .../SitRep_MVEBDB_157_18_10_2026.pdf`; `insp_gap_fallbacks` for **2026-10-15 (N°154)**, **2026-10-17 (N°156)** and **2026-10-18 (N°157)** with full numeric values, and the old **2026-10-07 (N°146)** / **2026-10-08 (N°147)** entries still carrying the parser sentinel `"4"` / `"2"`; `github_parser_conflicts` adds a new **2026-10-11** entry (GitHub 9 066 vs parser 9 065, `github_retained`); `missing_columns` = suspected cases / suspected deaths / under investigation |
| `data/spread-summaries/spread_summary.json` | **L1033 DRC country record** — INSP SitRep **N°150–N°157** national narratives for reporting days 11 → 18 October, with new-case counts, confirmed deaths of the day, community-vs-CTE death splits and provincial confirmations; also the **Nord-Ubangi** eighth-province declaration (Wapinda health zone, 16 Oct) and the 66-of-178 affected-health-zone count; **L2061** Ituri provincial record for 11–18 October; **L8–L1030 `report_history`** (INSP items with `date_report` running unbroken **2026-10-13 → 2026-10-19**; AfroWHO items ending at **2026-10-04**); WHO external situation reports 11–21 inventory |
| `data/npi-summaries/npi_summary.json` | **L903** alert → verification → validation → investigation → transfer for reporting days **11–18 October**; **L2000** national contact follow-up, same days; **L2938** Ituri safe-burial alerts, burials and post-mortem swabs, same days; **L3826** provincial laboratory throughput and positivity, same days; **L6125** isolation / bed occupancy; **L7926** point-of-entry traveller volumes and screening; **L14821** North Kivu expected deaths, burials, swabs and carried-over alerts; **L16516** North Kivu community-alert notification; **L10716** Ituri community alerts and feedback; **L18905** North Kivu security coverage and incidents |
| `data/context-summaries/context_summary.json` | **L30825** the **Bafwasende (Tshopo)** escalation — community resistance, refusal of swabbing and assaults preventing the investigations around the province's 65th–70th confirmed cases on 15, 17 and 18 October, and a body forcibly taken from the Red Cross safe-burial team on 14 October; **L32107** North Kivu decontamination teams attacked at Butsili and Butanuka (Beni), 18 October; **L36064** Avakubi point of control non-functional for insecurity on **13, 14, 15, 16, 17 and 18 October**, Zunguluka no longer named; **L36250** 26 active laboratories as of 4 October with >4 700 samples/day combined capacity; **L4652** harmonisation / revision / batch-reporting history (ends 30 July) and the last published onset-date completeness figure (3 066 confirmed cases with vital status and date of symptom onset); **L9187** the October Mambasa admission refusals (9–10 Oct); **L2454** Ituri IPC-supply lists naming Damas on 13–14 October; **L5731** contact-follow-up completeness history |
| `data/web_research/other_findings_summary.json` | **L4151** — Reuters/Africanews/Radio Okapi (14–16 October): the Africa CDC / DRC funding-accountability dispute, and the operational consequence that **72 of 97 implementing structures are barred from operating until they justify their spending**; **L3990** external corroboration of the series at three points (AP via PBS 13 Oct = the 11 Oct row 9 066/4 381; WHO update via Radio Okapi 16 Oct = the 12 Oct row 9 144/4 410; MoH report via Radio Okapi 19 Oct = the 17 Oct row 9 455/4 561/2 530/925 exactly); **L298** detection/contact-tracing multiplier material (read, **not used numerically** — underreporting task) |
| `data/web_research/effectiveness_summary.json` | **L2432** the **North Kivu province-wide restriction package from Monday 19 October** — one-week ban on travellers from Ituri, passenger limits, checkpoints, gathering suspensions and **public administrations on minimum service for one month**; **L483** contact-follow-up press readings (NK 79 % on 12 Oct; MoH 80 % as of 17 Oct); **L3679** the Damas (Djugu, Ituri) response suspension from 13 September, **still with no recorded resumption**; L1521 AP/PBS material on deaths outside treatment centres (read, **not used numerically**) |
| `data/web_research/acceptance_summary.json` | **L5418** Kanyabayonga (Kayna, NK) two reference health centres under strict quarantine since 2 October, 13th day by 14 October; **L5351** Lubero territory, 31 new confirmed cases over more than a week across seven health zones; **L5455/L5604/L4093** acceptance and denial material (read, not used numerically) |
| `data/pharma-summaries/pharma_summary.json`, `data/web_research/flexible_summary.json` | Scanned; no reporting-timeliness quantity taken from either. **Not used to set any number.** |
| `data/processed/README_bdbv2026_mobility_data.md` + `data/raw/bdbv2026_mobility_data/` | Manifest `checked_at 2026-07-27T00:18:32Z`, **unchanged for a thirteenth run**; newest layer is an April 2026 relocation matrix and a 2026-06-08 cohort snapshot. Carries **no reporting-timeliness signal**; used only as background on why delay is long in border health zones. **Never used to quantify delay.** |
| `reasoning/2026-10-13_future-underreporting.md`, `forecasts/future_underreporting/2026-10-13.csv` | The operative prior (no `prior_forecasts/` mount this run). Calibrated against in §6 and revised. |

### 1.1 Data-integrity notes that matter for the arithmetic

1. **The 2026-10-03 gap has been filled retrospectively.** Last run the Saturday 3 October row was absent and the day's increment (+102 cases / +34 deaths) had to be derived by subtraction. The row is now present at **8 544 / 4 114**, and 8 544 − 8 442 = **+102** and 4 114 − 4 080 = **+34** — i.e. **the prior run's hand reconstruction was exactly right, to the unit, on both metrics**. This is the first direct in-repo confirmation that the prior's gap-filling method works, and it is why §6 raises confidence in the same method applied to 7–8 October.
2. **2026-10-07 and 2026-10-08 still carry blank confirmed-case and confirmed-death cells**, because the only source for those two days remains the INSP parser, which returned the sentinel `"4"` / `"2"` (`insp_gap_fallbacks`, entries for 2026-10-07 and 2026-10-08). The pipeline left the cells blank rather than ingest the sentinel. The values are recoverable exactly from the narratives (8 787 / 4 242 on 7 Oct; 8 845 / 4 275 on 8 Oct) and were verified last run; they lie **outside this run's cohort week** and do not enter any week-42 arithmetic. Week-41's totals are recoverable from the week-end cumulatives alone (§3.1), so the blanks cost nothing here either.
3. **One new one-unit conflict at the week-41/week-42 boundary.** `github_parser_conflicts` records **2026-10-11: GitHub 9 066 vs parser 9 065, `github_retained`**. The SitRep narrative chain is consistent with 9 065 (N°150 records 88 new cases on 11 Oct: 8 978 + 88 = 9 066 ✔ — so the narrative actually supports 9 066 — while N°151's 79 new cases on 12 Oct against the series' 9 144 implies a 9 065 base). **The processed series is the reference per the task spec**, so week 41 = 9 066 − 8 603 = **463** and week 42 = 9 552 − 9 066 = **486**. The narrative day-sum for week 42 is 487, one more. The 1-case disagreement is recorded, not resolved; it is 0.2 % of the week and changes nothing.
4. **Three independent external corroborations of the series, all exact.** AP via PBS News (13 October) reports 9 066 / 4 381 = the **11 October** row; Radio Okapi (16 October) citing a WHO update published 15 October reports 9 144 / 4 410 = the **12 October** row; Radio Okapi (19 October) citing a Ministry of Public Health epidemiological report with data as of 17 October reports 9 455 / 4 561 / 2 530 / 925 / 40 new = the **17 October** row exactly, on four columns plus the daily increment. **The publication lane is intact and the series is not drifting from its sources.** Note the label lag: the WHO web update of 15 October carried 12 October data (D+3).
5. **The series is still never restated.** Rows 131–151 are strictly increasing on both metrics. No prior-day or prior-week cumulative is revised anywhere. (The 2026-10-03 row is an *addition*, not a restatement.) This is why §3.4 lists the absence of a revision history as a limitation rather than a measurement.
6. **Two printed percentages are internally inconsistent with their own counts** in the alert table: 13 October prints "3 080 verified (93.8 %)" where 3 080/3 140 = 98.1 %, and 15 October prints "3 421 (92.9 %)" where 3 421/3 779 = 90.5 %. **The counts, not the percentages, are used throughout** (§3.3).
7. **Provincial reconciliation.** Provincial confirmations sum exactly to the national daily figure on all seven cohort days (§2.2). Community + CTE deaths reconcile exactly on all seven days. Provincial laboratory positives equal the national confirmations on six of seven days; the exception is 16 October, where the laboratory lines cover Ituri 44 + North Kivu 14 + Haut-Uélé 7 = 65 against a national 67, the missing 2 being **Nord-Ubangi**, which became the eighth affected province that day and has **no provincial laboratory line in the INSP table** (§2.3).

---

## 2. Truncation evidence

### 2.1 The anchor covers 7 of the cohort week's 7 days — zero projection

`anchor_date` = **2026-10-18** = `current_week_ending`. Nothing has to be projected. The Mon–Sat share machinery used in every previous run (and the Sunday-ratio cross-check) is **not needed and not used** this run. It is reported below only as calibration of the prior (§6).

For the record, the realised weekday structure of the cohort week, from the series:

| Day | Cum. cases | Δ cases | Cum. deaths | Δ deaths |
|---|---|---|---|---|
| Sun 11 Oct (week-41 close) | 9 066 | — | 4 381 | — |
| Mon 12 Oct | 9 144 | **+78** | 4 410 | **+29** |
| Tue 13 Oct | 9 212 | **+68** | 4 441 | **+31** |
| Wed 14 Oct | 9 277 | **+65** | 4 478 | **+37** |
| Thu 15 Oct | 9 348 | **+71** | 4 510 | **+32** |
| Fri 16 Oct | 9 415 | **+67** | 4 536 | **+26** |
| Sat 17 Oct | 9 455 | **+40** | 4 561 | **+25** |
| Sun 18 Oct | 9 552 | **+97** | 4 602 | **+41** |

Sums: 78+68+65+71+67+40+97 = **486** = 9 552 − 9 066 ✔. 29+31+37+32+26+25+41 = **221** = 4 602 − 4 381 ✔.

### 2.2 Narrative cross-check of the cohort week, day by day

INSP SitReps N°151–N°157 (`spread_summary.json` L1033):

| Reporting day | Report | New cases | Deaths | Community / CTE | Provincial confirmations (sum) |
|---|---|---|---|---|---|
| Mon 12 Oct | N°151 | 79 | 29 | 18 / 11 | Ituri 40, NK 27, HU 8, Tshopo 4 (= 79 ✔) |
| Tue 13 Oct | N°152 | 68 | 31 | 20 / 11 | Ituri 41, NK 25, HU 2 (= 68 ✔) |
| Wed 14 Oct | N°153 | 65 | 37 | 22 / 15 | Ituri 31, NK 28, HU 5, Tshopo 1 (= 65 ✔) |
| Thu 15 Oct | N°154 | 71 | 32 | 18 / 14 | Ituri 41, NK 22, Tshopo 7, HU 1 (= 71 ✔) |
| Fri 16 Oct | N°155 | 67 | 26 | 18 / 8 | Ituri 44, NK 14, HU 7, **Nord-Ubangi 2** (= 67 ✔) |
| Sat 17 Oct | N°156 | 40 | 25 | 9 / 16 | Ituri 27, NK 9, HU 2, Tshopo 2 (= 40 ✔) |
| Sun 18 Oct | N°157 | 97 | 41 | 30 / 11 | NK 48, Ituri 42, HU 7 (= 97 ✔) |

Death reconciliation: 18+11 = 29 ✔; 20+11 = 31 ✔; 22+15 = 37 ✔; 18+14 = 32 ✔; 18+8 = 26 ✔; 9+16 = 25 ✔; 30+11 = 41 ✔. Week totals: community 18+20+22+18+18+9+30 = **135**; CTE 11+11+15+14+8+16+11 = **86**; 135 + 86 = **221** = the series' week-42 death increment ✔.
Case narrative sum 79+68+65+71+67+40+97 = **487** against the series' **486** — the one-unit 11 October conflict of §1.1 note 3.

### 2.3 Named items of the cohort week that bear on delay

* **Ituri transmitted alert and contact data on all seven days.** Week 41's defining defect — the epicentre dark in the national alert table on 8 and 10 October — did **not** recur. The alert lines name Ituri among the transmitting provinces on 12, 13, 14, 15, 16, 17 and 18 October. Sud-Ubangi was the province missing on 12, 15, 16 and 17 October.
* **The daily INSP lane is unbroken and fast.** `report_history` runs `date_report` **2026-10-13 → 2026-10-19** with no gap (files `2026-10-12_INSP_report.pdf` … `2026-10-18_INSP_report.pdf`), i.e. **D+1 ingest every day for the whole cohort week**, and the anchor is at **D−2** against D−3 last run and D−4 two runs ago.
* **The weekly WHO lane has gone silent again.** `report_history` contains **no AfroWHO item after `2026-10-04`**. External situation report **22 (data as of 11 October) is absent 9 days after its data date**; report **20 (27 September) is absent at 23 days**; report **16 (30 August) is absent at 51 days**. The lane's hit rate over reports 11–22 is **9 of 12 = 75 %** (11, 12, 13-backfilled-at-33-days, 14, 15, 17, 18, 19, 21 present; 16, 20, 22 absent). Per the rule adopted last run, this lane is scored on its **hit rate over the series**, not on the latest observation.
* **A response-wide administrative stoppage landed inside the cohort week.** Radio Okapi (16 October) relaying the ACP account, within the Africa CDC / DRC funding-accountability dispute: **72 of 97 implementing structures are barred from operating until they justify their spending** (`other_findings_summary.json` L4151). Safe-burial, swabbing, decontamination, community-engagement and contact-tracing activities are overwhelmingly partner-implemented. The repo contains **no measurement** of this measure's effect on surveillance output; it is scored conservatively for that reason (§4.1 judgement call ii).
* **North Kivu imposed province-wide restrictions from Monday 19 October** — the first day of the +1 window: a one-week ban on travellers from Ituri, passenger limits on motorcycles and vehicles, police checkpoints, gathering suspensions, and **public administrations on minimum service for one month** (`effectiveness_summary.json` L2432, corroborated by Radio Moto, actualite.cd, Radio Okapi and AP). North Kivu supplied 48 of the 97 confirmed cases of 18 October.
* **Bafwasende (Tshopo) is a named, active blockage of confirmation.** INSP for 15 October records community resistance and physical assaults or threats against the rapid-intervention teams at Bafwasende, where a female patient's body was forcibly taken from the Red Cross safe-burial team on 14 October; on 17 and 18 October INSP repeats that **refusal of swabbing and threats against the teams are preventing the investigations around the province's 65th to 70th confirmed cases** (`context_summary.json` L30825). This is the most explicit in-repo statement this run that specific confirmations are being held up.
* **Insecurity around the response continued.** Decontamination teams attacked at Butsili and Butanuka (Beni, NK) on 18 October, with public order restored at the La Grace medical centre (L32107); the **Avakubi** point of control non-functional for insecurity on **every day 13–18 October** (L36064), Zunguluka no longer named; safe-burial and decontamination teams in NK required military escort on 12, 13, 14, 15 and 16 October (`npi_summary.json` L18905).
* **Nord-Ubangi became the eighth affected province on 16 October** (Wapinda health zone), taking the national count to 66 of 178 affected health zones (37.1 %). Its 2 confirmations do **not** appear in any provincial laboratory line — a new channel with no established local confirmation lane.
* **Damas (Djugu, Ituri) still has no recorded resumption** of the response suspended from 13 September — now a **sixth** cohort week. Weak counter-evidence: INSP's Ituri IPC lists name Damas among zones receiving kits and among zones lacking transport on 13–14 October (`context_summary.json` L2454), so the zone is at least being supplied.
* **No retrospective reallocation anywhere in October.** A full-text search of `context_summary.json`, `npi_summary.json` and `spread_summary.json` for an October-dated harmonisation, reclassification, retrospective-consolidation or batch event returns **nothing**; every such event in the repo is dated June or July (last: 30 July). **Thirteenth consecutive week with essentially zero identified batch movement** (§3.2).
* **The epidemic curve's documentation is now eleven weeks stale.** The last published figure remains that of 3 August: 3 066 confirmed cases with vital status and date of symptom onset, with "the most recent period of the curve explicitly flagged as potentially incomplete" (`context_summary.json` L4652).
* **South Kivu continues to appear in no case table**; Sud-Ubangi did not transmit alert data on four of seven cohort days.

### 2.4 Week-level trajectory (bears on the implied counts in §5, not on the fractions)

With week 41 now closed at the anchor's own measurement, the report-date flow is **flat, not falling**:

| Epi week | Dates | Cum. cases at week end | Δ cases | Cum. deaths | Δ deaths |
|---|---|---|---|---|---|
| 39 | 21–27 Sep | 8 116 | 383 | 3 924 | 192 |
| 40 | 28 Sep–4 Oct | 8 603 | 487 | 4 148 | 224 |
| 41 | 5–11 Oct | 9 066 | **463** | 4 381 | **233** |
| 42 | 12–18 Oct | **9 552** | **486** | **4 602** | **221** |

486/463 = 1.050 on cases week-on-week; 486/487 = 0.998 over two weeks. Deaths 221/233 = 0.949 week-on-week; 221/224 = 0.987 over two weeks. **g ≈ 1.00 for cases and ≈ 0.98–1.00 for deaths** is the central assumption in §5.

---

## 3. Arithmetic — how big and how fast is the delayed stream?

### 3.1 Weekly report-date increments (weeks end Sunday)

See §2.4. Week 42 is **complete** at 486 / 221; no partial-week figure appears anywhere in this run.

### 3.2 Batch / retrospective component: a thirteenth consecutive week with essentially none

No October-dated retrospective case or death reallocation appears anywhere in the repository (§2.3). Updated weeks 30–42 identified batch share (numerators unchanged from the prior; denominators extended with the now-complete week 41 = 463/233 and the complete week 42 = 486/221):

**cases** (272 − 4 + 0 − 1 + 2 + 0 + 0 + 0 + 0 + 0 + 0 + 0 + 0) / (839+540+579+640+563+516+586+572+475+383+487+463+486)
= **269 / 7 129 = 3.773 %**
(denominator: 839+540 = 1 379; +579 = 1 958; +640 = 2 598; +563 = 3 161; +516 = 3 677; +586 = 4 263; +572 = 4 835; +475 = 5 310; +383 = 5 693; +487 = 6 180; +463 = 6 643; +486 = 7 129)

**deaths** (174 + 31 − 2 + 3 + 0 + 0 + 0 + 0 + 0 + 0 + 0 + 0 + 0) / (470+270+304+367+302+270+276+284+222+192+224+233+221)
= **206 / 3 635 = 5.667 %**
(denominator: 470+270 = 740; +304 = 1 044; +367 = 1 411; +302 = 1 713; +270 = 1 983; +276 = 2 259; +284 = 2 543; +222 = 2 765; +192 = 2 957; +224 = 3 181; +233 = 3 414; +221 = 3 635)

**Ratio deaths : cases = 5.667 / 3.773 = 1.502** (1.459, 1.471, 1.473, 1.481, 1.490 on the five preceding runs). Deaths still backfill about **1.50×** as much as cases, and the ratio has now risen for **six consecutive runs** — the stable empirical anchor for keeping more of the death mass at +2/+3/+4 and for a larger death lump shift.

**The harmonisation lump is now thirteen weeks overdue.** 22 July + 86 days = 16 October, inside the cohort week, and nothing has landed. The only lump-like event of the whole inter-run period is Sunday **18 October's +97 cases** against a Mon–Fri mean of 69.8 — a *within-week* surge, not a revision of an earlier week.

### 3.3 Onset → national-report lag, stage by stage, week 41 → week 42

**Front end (`npi_summary.json` L903).** Cohort week:

| Reporting day | Alerts | Verified | Validated as suspected | Investigated | Transferred |
|---|---|---|---|---|---|
| 12 Oct (5 prov) | 3 098 | 3 047 | 522 (16.8 %) | 496 (95.0 %) | 262 (52.8 %) |
| 13 Oct (6 prov) | 3 140 | 3 080 | 513 (16.7 %) | 506 (98.6 %) | 317 (62.6 %) |
| 14 Oct (6 prov) | 4 048 | 3 988 | 612 (15.3 %) | 612 (100 %) | 242 (39.5 %) |
| 15 Oct (5 prov) | 3 779 | 3 421 | 545 (15.9 %) | 528 (97.1 %) | 240 (44.1 %) |
| 16 Oct (5 prov) | 3 320 | 3 289 | 530 (16.1 %) | 513 (96.8 %) | 271 (51.1 %) |
| 17 Oct (5 prov) | 2 659 | 2 651 | 458 (17.3 %) | 450 (98.3 %) | 151 (33.6 %) |
| 18 Oct (6 prov) | 3 244 | 3 241 | 474 (14.6 %) | 468 (98.7 %) | 232 (49.6 %) |

Week-42 totals, by hand:
* **Alerts** 3 098+3 140 = 6 238; +4 048 = 10 286; +3 779 = 14 065; +3 320 = 17 385; +2 659 = 20 044; +3 244 = **23 288**, i.e. **3 326.9/day**.
 Week 41 (11 Oct line: 2 503 alerts, all verified, 334 validated (13.3 %), 334 investigated (100 %), 143 transferred (42.8 %)): 3 093+3 035 = 6 128; +3 197 = 9 325; +1 722 = 11 047; +3 149 = 14 196; +1 713 = 15 909; +2 503 = **18 412** = 2 630.3/day raw. Because 8 and 10 October were Ituri-dark, the honest comparator is week 41's **five full-coverage days** (5, 6, 7, 9, 11 Oct): (3 093+3 035+3 197+3 149+2 503)/5 = 14 977/5 = **2 995.4/day**. **Week 42 is +11.1 % like-for-like** (+26.5 % on the raw seven-day figure).
* **Verification: pooled 3 047+3 080 = 6 127; +3 988 = 10 115; +3 421 = 13 536; +3 289 = 16 825; +2 651 = 19 476; +3 241 = 22 717 of 23 288 = 97.55 %**, against week 41's 3 093+3 035+3 197+1 722+3 059+1 713+2 503 = 18 322 of 18 412 = **99.51 %** — **−2.0 points**. The loss is concentrated on 15 October (3 421 of 3 779 = 90.5 % by count; 358 alerts not verified within 24 hours) and 13 October (98.1 %).
* **Validated as suspected** = 522+513 = 1 035; +612 = 1 647; +545 = 2 192; +530 = 2 722; +458 = 3 180; +474 = **3 654** = 522.0/day, against week 41's 498+494+506+270+473+310+334 = **2 885**. Validated **share** of alerts 3 654/23 288 = **15.69 %** against 2 885/18 412 = 15.67 % — **flat**. The funnel's selectivity is unchanged; the funnel's mouth is wider.
* **Investigation of validated suspects** = 496+506 = 1 002; +612 = 1 614; +528 = 2 142; +513 = 2 655; +450 = 3 105; +468 = **3 573 of 3 654 = 97.78 %**, against week 41's **2 885 of 2 885 = 100 %** — **−2.2 points, and the first week below 100 % in several runs**. 81 validated suspects were not investigated.
* **Transfers** = 262+317 = 579; +242 = 821; +240 = 1 061; +271 = 1 332; +151 = 1 483; +232 = **1 715 of 3 573 investigated = 48.00 %**, against week 41's 1 267+143 = 1 410 of 2 885 = **48.87 %** — **−0.9 points**, with a 33.6 % floor on 17 October. Referral remains the named weakest link of the cascade.

**Middle (sample → result), `npi_summary.json` L3826.** All seven cohort days have laboratory lines.
12 Oct: 419 analysed, 79 positive (18.9 %) — Ituri 227→40, NK 141→27, HU 36→8, Tshopo 12→4, BU 3→0.
13 Oct: 394, 68 (17.3 %) — Ituri 196→41, NK 157→25, HU 23→2, Tshopo 3→0, BU 15→0.
14 Oct: 506, 65 (12.8 %) — Ituri 244→31, NK 216→28, HU 23→5, Tshopo 8→1, BU 15→0.
15 Oct: 462, 71 (15.4 %) — Ituri 270→41, NK 128→22, HU 21→1, Tshopo 16→7, Buta/Isiro 27→0.
16 Oct: Ituri 155→44, NK 239→14, HU 28→7, Tshopo 7→0, BU 26→0 ⇒ **455 / 65** (14.3 %). (National confirmations 67; the 2-case difference is Nord-Ubangi, §1.1 note 7.)
17 Oct: 411, 40 (9.7 %) — Ituri 165→27, NK 185→9, HU 30→2, Tshopo 12→2, Buta/Isiro 19→0.
18 Oct: 500, 97 (19.4 %) — Ituri 202→42, NK 247→48, HU 28→7, Tshopo 11→0, Buta 12→0.

* Seven-day totals: 419+394 = 813; +506 = 1 319; +462 = 1 781; +455 = 2 236; +411 = 2 647; +500 = **3 147 samples**; positives 79+68 = 147; +65 = 212; +71 = 283; +65 = 348; +40 = 388; +97 = **485** ⇒ **449.6 samples/day at 485/3 147 = 15.41 % positivity**.
 Week 41 (adding the 11 October line, 423 samples / 88 positives, to the prior's 5–10 October 2 493 / 375): **2 916 samples / 463 positives = 416.6/day at 15.88 %**.
* **Throughput +7.9 % with positivity down 0.47 points** — the net is still widening, but far less decisively than last week's +6–9 % at −1.6 points. Under the "always pair throughput with positivity" rule this is scored as a **mild** accelerant.
* **Specimens per validated suspected case fell: 3 147/3 654 = 0.861** against week 41's like-for-like **2 081/2 305 = 0.903** on its five full-coverage days (samples 311+523+393+431+423 = 2 081; validated 498+494+506+473+334 = 2 305). Validated suspects grew +26.7 % while samples grew only +7.9 %, so **the validation → sampling queue is re-accumulating**. This reverses last week's signal and is scored as a slowing term.
* **Capacity is still not the binding constraint.** WHO (data as of 4 October, `context_summary.json` L36250): **26 active laboratories** with a combined reported capacity of **more than 4 700 samples a day**. Week-42 throughput of 449.6/day is **≈ 9.6 % of that capacity** (416.6/4 700 = 8.9 % last week). The constraint is upstream of the laboratory, not inside it.
* **Provincial positives equal the day's national confirmations on six of seven days**, the exception being Nord-Ubangi's first two cases on 16 October. **The result → national-sitrep step therefore still has no measurable lag for provinces with a laboratory line**; the delay is entirely upstream, and a brand-new province is by construction slower.

**Contacts (`npi_summary.json` L2000).** 12 Oct 25 469/32 811 = 77.62 %; 13 Oct 26 870/32 864 = 81.76 %; 14 Oct 25 956/33 264 = 78.03 %; 15 Oct 27 976/35 306 = 79.24 %; 16 Oct 26 216/33 125 = 79.14 %; 17 Oct 28 144/35 162 = 80.04 %; 18 Oct 25 164/32 744 = 76.85 % (seven provinces transmitting).
* Mean = (77.62+81.76+78.03+79.24+79.14+80.04+76.85)/7 = 552.68/7 = **78.95 %**, against week 41's (80.4+82.0+80.0+83.5+83.1+81.0+79.5)/7 = 569.5/7 = **81.36 %** — **−2.4 points**, and far below the 95 % threshold INSP restates daily.
* Denominator mean = 235 276/7 = **33 610.9**, against week 41's 199 263/7 = 28 466.1 (**+18.1 %**; week 41's figure is depressed by two partial days). Contacts listed per daily confirmed case = 33 610.9/(486/7 = 69.43) = **484.1**, against 28 466.1/(463/7 = 66.14) = 430.4 — up 12.5 %. **More contacts listed, a smaller proportion seen.**
* Press corroboration: Congo Quotidien (12 October) gives North Kivu 13 021/16 510 = 79 %; Radio Okapi (19 October) citing the MoH report as of 17 October gives 80 % nationally — both consistent with the INSP table.

**Community alerts.** North Kivu notification of expected community alerts: 435/650 = 66.9 % (12 Oct), 469/650 = 72.2 % (13 Oct), 561/650 = 86.3 % (14 Oct), 263/650 = 40.5 % (15 Oct), 266/650 = 40.9 % (16 Oct), 372/650 = 57.2 % (17 Oct), 562/650 = 86.5 % (18 Oct) (`npi_summary.json` L16516). Mean = (66.9+72.2+86.3+40.5+40.9+57.2+86.5)/7 = 450.5/7 = **64.36 %**, against week 41's ≈ **43 %** (26.8 %, 41.4 %, 60.9 % on the three available readings) — **+21 points in the growing pole**, the single largest clean improvement of the week. Ituri community alerts notified: 209, 340, 345, 309, 314, 354, 304 = **2 175 over seven days = 310.7/day** (`npi_summary.json` L10716).

**Points of entry (`npi_summary.json` L7926).** Traveller volumes 241 651 (11 Oct) → 277 065 → 289 038 → 284 157 over 11–14 October with **97.8–98.2 % screened**; PoE alerts investigated and transferred to treatment centres same-day. Counterweights: Avakubi non-functional for insecurity on every cohort day; four provinces still transmit no PoE data; North Kivu's new entry restrictions from 19 October will change the denominator in the +1 window.

**Death ascertainment.**
* **Community-death share of confirmed deaths fell again: week 42 = 135/221 = 61.09 %**, against **157/233 = 67.38 %** in week 41 (and 68.95 % over week 40's six observed days). The intra-CTE share — the fastest, same-day-attributable lane — rose **32.62 % → 38.91 %**. This is a **second consecutive ~6-point improvement** and the largest single accelerant in the death lane.
* **Ituri post-mortem swab coverage.** 12 Oct 113 burial alerts (5 carried over), 80 burials (70.8 %), **76 of 102 bodies swabbed**; 13 Oct 113 (15), 79 (69.9 %), **88 of 96**; 14 Oct 94 (2), 61 (64.9 %), **64 of 81** (79.0 %); 15 Oct 102 (14), 64 (62.7 %), **69 of 90** (76.7 %); 16 Oct 99 (14), 59 (59.6 %), **75 of 92** (81.5 %), 31 burial failures; 17 Oct 89, 74 (83.1 %), **65 of 79** (82.3 %); 18 Oct 76, 44 (57.9 %), **51 of 67** (76.1 %), 21 burial failures.
 Seven-day totals: alerts 113+113 = 226; +94 = 320; +102 = 422; +99 = 521; +89 = 610; +76 = **686**. Burials 80+79 = 159; +61 = 220; +64 = 284; +59 = 343; +74 = 417; +44 = **461**. Swabs 76+88 = 164; +64 = 228; +69 = 297; +75 = 372; +65 = 437; +51 = **488**.
 **Swabs / death alerts = 488/686 = 71.14 %**, against week 41's 471/668 = **70.51 %** (415/600 over 5–10 Oct plus 56/68 on 11 Oct) — **+0.6 points**. **Burial coverage = 461/686 = 67.20 %** against 454/668 = **67.96 %** — **−0.8 points**. Of the bodies actually reached, **488/607 = 80.4 % were swabbed**.
* **North Kivu's body queue stabilised.** Carried-over burial alerts: 45 (11 Oct) → 41 (12 Oct) → … → 45 (15 Oct) → 44 (16 Oct) → 47 (17 Oct) → **40 (18 Oct)**, against week 41's rising 42 → 51 → 37 → 48 → 45. Burial coverage 60.6 % (12 Oct), 57.9 % (15 Oct), 57.7 % (16 Oct), 53.9 % (17 Oct), 60.8 % (18 Oct) — low but no longer deteriorating. Critically, **swabbing kept pace with or exceeded burials** (59 swabs vs 63 burials on 12 Oct; 57 vs 62 on 15 Oct; 59 vs 60 on 16 Oct; **58 vs 55 on 17 Oct and 55 vs 62 on 18 Oct, both recorded "without any sampling failure"**). On 13 October all 39 death alerts were buried and all 39 swabbed. **The death-confirmation lane in NK is functioning even with a burial backlog** — which is why the NK body queue is scored much more gently than last run.
* **Deaths-sourced positives are reported same-day** in every provincial laboratory line (e.g. 18 Oct Ituri 14 of 42 positives from deaths, NK 16 of 48), and provincial positives equal national confirmations on six of seven days — so the confirmation → publication step for deaths has no measurable lag either.
* **Pulling the other way:** a thirteenth consecutive zero-batch week; the deaths : cases identified-batch ratio up again to 1.502; **Bafwasende's explicit refusal of swabbing and the body forcibly removed from the burial team on 14 October**; 31 Ituri burial failures on 16 October and 21 on 18 October; 50 NK burials pending for lack of family agreement on 14 October, with 27 of 49 deaths (55.1 %) occurring in non-dedicated facilities.

**Direct measured onset→report intervals anywhere in the repo:** unchanged from last run — Uganda's last case **6 days** from symptoms to report; Kenya's imported case **2 days** from sampling to reported confirmation; and the outbreak-origin back-calculation (transmission onset 19 April against a WHO alert on 5 May = 16 days; laboratory confirmation 14 May = 25 days). These are used only as outer brackets on the median in §4.4; both single-case intervals are urban, high-attention detections and are **not** representative of a rural Congolese occurrence week.

### 3.4 What the permitted evidence does NOT let me assess

* **No line-level onset-date data exist in the repo**, and the last published onset-date completeness figure is **3 August** (3 066 confirmed cases with vital status and onset date, against a cumulative of 3 874 = **79.1 %**), now eleven weeks stale. The onset→report distributions in §4 are **inferred from pipeline stages, not measured**.
* **No test turnaround-time distribution is published.** The laboratory stage can be bounded only by throughput, positivity, specimens-per-suspect, capacity utilisation and the fact that provincial positives equal national confirmations same-day.
* **No revision history of past weekly increments exists.** The cumulative series is never restated, so I cannot directly measure how much a given *occurrence* week's count grew after the fact. Narrative reconciliation events are the only observable proxy and are a lower bound on true revision.
* **No breakdown of confirmations by occurrence week** is published, so report-date increments are the only weekly quantity available and the occurrence-week cohort size must be inferred (§5).
* **The operational effect of the partner suspension (72 of 97 structures) is not measured anywhere in the repo.** I know the measure exists and its date; I do not know how many surveillance teams stopped, in which provinces, or for how long. The same is true of North Kivu's "minimum service" order. Both are scored from first principles with deliberately moderate weights (§4.1 judgement call ii).
* **Bafwasende's blocked investigations cannot be sized.** INSP names the province's 65th–70th confirmed cases as the ones whose investigations are prevented, but gives no count of cases or deaths held up.
* **Sud-Ubangi's alert channel cannot be assessed on four of seven days**, South Kivu cannot be assessed at all, and Nord-Ubangi has no provincial laboratory line.
* **Nothing in this run is a measurement of the cohort's own backfill.** The quantity being forecast — how an *occurrence* week fills in — is never published. Everything here is a stage-based inference.

---

## 4. The delay distribution actually used

**Construction (unchanged in form from the prior).** Onsets (deaths: dates of death) are taken uniform over the 7 days of week 42 (Mon 12 Oct = day 1 … Sun 18 Oct = day 7). A case with onset on day *d* appears in the horizon-0 report iff its onset→national-report lag *L* ≤ (18 Oct − onset) = 7 − *d*, i.e. windows **6, 5, 4, 3, 2, 1, 0**. Cumulative capture by the end of horizon week +k (cut-off 18 Oct + 7k) uses the window **7k + 7 − d**. All weights are **conditional on the case or death ever being reported as confirmed**. Horizon 0 is cut at `current_week_ending` — which this run coincides with the anchor, so the convention question that occupied earlier runs is moot here.

### 4.1 Case lane — net stage arithmetic, week 41 → week 42

| Stage change, measured | Effect on the case median |
|---|---|
| **Ituri's alert and contact channels transmitted on all 7 days** (reversing the +0.10 d charged last run for two dark days in the province holding ~three-quarters of cumulative cases) | **−0.10 d** |
| **Anchor = current_week_ending**: the whole cohort week observed, D+1 ingest every day, anchor at D−2 against D−3 | **−0.05 d** |
| **Laboratory throughput +7.9 %** (416.6 → 449.6 samples/day) at **positivity −0.47 points** (15.88 % → 15.41 %) — still a widening net, but much milder than last week's | **−0.06 d** |
| **Alert volume +11.1 % like-for-like** (2 995.4 → 3 326.9/day) with the **validated share flat at 15.69 %** — a broader front end at constant selectivity | **−0.05 d** |
| **North Kivu community-alert notification ≈ 43 % → 64.4 %** in the growing pole | **−0.06 d** |
| **Series corroborated at three independent external points** (AP/PBS 13 Oct, WHO update via Radio Okapi 16 Oct, MoH report via Radio Okapi 19 Oct), all exact, with a maximum label lag of 3 days | **−0.03 d** |
| **72 of 97 implementing structures barred from operating** pending spending justification (15–16 October) — a response-wide administrative stoppage spanning the +1..+4 windows | **+0.12 d** |
| **North Kivu province-wide restrictions from 19 October**, including public administrations on **minimum service for one month**, a one-week entry ban on travellers from Ituri and police checkpoints, in the province supplying ~half of the latest day's cases | **+0.08 d** |
| **24-h verification 99.51 % → 97.55 %** (22 717 of 23 288), with 358 alerts unverified on 15 October | **+0.05 d** |
| **Investigation of validated suspects 100 % → 97.78 %** — 81 validated suspects not investigated, the first sub-100 % week in several runs | **+0.04 d** |
| **Specimens per validated suspect 0.903 → 0.861** like-for-like; validated suspects +26.7 % against samples +7.9 % — the sampling queue is re-accumulating | **+0.05 d** |
| **Bafwasende (Tshopo)**: refusal of swabbing and assaults explicitly preventing the investigations around the province's 65th–70th confirmed cases on 15, 17 and 18 October | **+0.05 d** |
| **Contact follow-up 81.36 % → 78.95 %**, with the listed denominator up 18.1 % | **+0.04 d** |
| **Transfers of investigated suspects 48.87 % → 48.00 %**, 33.6 % on 17 October; referral still the named principal weakness | **+0.02 d** |
| **Weekly WHO lane silent since the 4 October item** — report 22 absent at 9 days, report 20 at 23 days, report 16 at 51 days; lane hit rate 9 of 12 over reports 11–22 | **+0.04 d** |
| **New and persistent structural gaps**: Nord-Ubangi newly affected (16 Oct) with no provincial laboratory line; Avakubi closed for insecurity on all seven days; Damas with no recorded resumption for a sixth week; Sud-Ubangi silent on four of seven days | **+0.04 d** |
| **Net** | **+0.18 d** |

Sum: negatives −0.10 − 0.05 − 0.06 − 0.05 − 0.06 − 0.03 = **−0.35**; positives +0.12 + 0.08 + 0.05 + 0.04 + 0.05 + 0.05 + 0.04 + 0.02 + 0.04 + 0.04 = **+0.53**. **Net +0.18 d.**

*Judgement calls stated.*
(i) The week's **coverage** indicators (alert volume, provincial transmission, community alerts, laboratory throughput) improved while almost every **conversion-rate** indicator (verification, investigation, transfer, contacts seen, specimens per suspect) got worse. I weight the conversion rates above coverage for the *delay* question, because coverage widens the net (which matters for the never-reported question) while conversion rates govern how fast a detected case reaches the national count. That is the reason the net is positive despite six genuine improvements.
(ii) The **partner-suspension term is held at +0.12 d and the NK minimum-service term at +0.08 d** rather than larger, even though both are in principle capable of halting large parts of the response, because (a) the repository contains **no measurement** of their surveillance effect, and (b) the measured week-42 volumes (alerts +11 %, samples +8 %, contacts listed +18 %, PoE travellers +15 %) show no sign of collapse through 18 October. Both measures land at or after the cohort week's end, so their bite falls on the +1..+4 windows rather than on w0 — which is why they also push up the lump shift rather than only the median.
(iii) The **NK body-queue term carried at +0.12 d last run is dropped from the case lane and heavily reduced in the death lane**, because the queue stabilised (carry-over 40–47 against a rising 42→51) and because swabbing kept pace with or exceeded burials on five of seven days, twice explicitly "without any sampling failure".
(iv) The **weekly WHO lane is scored on its hit rate (9/12), not on the latest absence**, per the rule adopted last run after over-reading a single missing item as a stall. +0.04 d, not more.
(v) The **ingest-fragility term (+0.03 d) carried last run is dropped**: the GitHub series resumed and now reaches 2026-10-16, the daily lane ran at D+1 for fifteen consecutive days, and the 2026-10-03 gap was repaired upstream.

**Case CDF** (median **7.39 d**, last run 7.21 d). Each anchor of the prior CDF is shifted by 0.18 × the local density f(t) = [F(t+1) − F(t−1)]/2 of the prior (F(−1) := 0), exactly the device the prior used:

f(0..14) = 0.0205, 0.0385, 0.0610, 0.0765, 0.0825, 0.0825, 0.0785, 0.0730, 0.0660, 0.0570, 0.0480, 0.0400, 0.0335, 0.0290, 0.0200; f(21) = 0.0100; f(28) = 0.0052; f(35) = 0.0034.

F(0) = 0.014 − 0.18×0.0205 = 0.010; F(1) = 0.041 − 0.00693 = 0.034; F(2) = 0.091 − 0.01098 = 0.080; F(3) = 0.163 − 0.01377 = 0.149; F(4) = 0.244 − 0.01485 = 0.229; F(5) = 0.328 − 0.01485 = 0.313; F(6) = 0.409 − 0.01413 = 0.395; F(7) = 0.485 − 0.01314 = 0.472; F(8) = 0.555 − 0.01188 = 0.543; F(9) = 0.617 − 0.01026 = 0.607; F(10) = 0.669 − 0.00864 = 0.660; F(11) = 0.713 − 0.00720 = 0.706; F(12) = 0.749 − 0.00603 = 0.743; F(13) = 0.780 − 0.00522 = 0.775; F(14) = 0.807 − 0.00360 = 0.803; F(21) = 0.898 − 0.00180 = 0.896; F(28) = 0.947 − 0.00094 = 0.946; F(35) = 0.971 − 0.00061 = 0.970.

Median check: 0.5 lies between F(7) = 0.472 and F(8) = 0.543 → 7 + 0.028/0.071 = **7.394 d** ✔.
Daily increments 0.024, 0.046, 0.069, 0.080, 0.084, 0.082, 0.077, 0.071, 0.064, 0.053, 0.046, 0.037, 0.032, 0.028 — unimodal with the mode at days 4–5, as a sum of care-seeking + validation + laboratory stages should be ✔.

* **horizon 0** = (1/7)[F(6)+F(5)+F(4)+F(3)+F(2)+F(1)+F(0)] = (1/7)(0.395+0.313+0.229+0.149+0.080+0.034+0.010) = 1.210/7 = **0.1728571**
* cum by +1 = (1/7)[F(13)…F(7)] = (1/7)(0.775+0.743+0.706+0.660+0.607+0.543+0.472) = 4.506/7 = **0.6437143** → incremental +1 = **0.4708572**
* cum by +2 = (1/7)[F(20)…F(14)]; step (0.896 − 0.803)/7 = 0.0132857/day gives F(15..20) = 0.8162857, 0.8295714, 0.8428571, 0.8561429, 0.8694286, 0.8827143; sum with F(14) = 0.803 is 5.9000000 ⇒ **0.8428571** → incremental +2 = **0.1991428**
* cum by +3 = (1/7)[F(27)…F(21)]; step (0.946 − 0.896)/7 = 0.0071429/day gives 0.896, 0.9031429, 0.9102857, 0.9174286, 0.9245714, 0.9317143, 0.9388571; sum 6.4220000 ⇒ **0.9174286** → incremental +3 = **0.0745715**
* cum by +4 = (1/7)[F(34)…F(28)]; step (0.970 − 0.946)/7 = 0.0034286/day gives 0.946, 0.9494286, 0.9528571, 0.9562857, 0.9597143, 0.9631429, 0.9665714; sum 6.6940000 ⇒ **0.9562857** → incremental +4 = **0.0388571**; **beyond +4 = 0.0437143**
* Check: 0.1728571 + 0.4708572 + 0.1991428 + 0.0745715 + 0.0388571 + 0.0437143 = **1.0000000** ✔

**Lump shift.** I move **δ = 0.048** out of +1 into the later horizons: +2 (+0.0264), +3 (+0.0144), +4 (+0.0072), in proportions (0.55, 0.30, 0.15). Last run the shift was 0.042.
*Raised because:* a thirteenth consecutive week with zero identified batch movement and a harmonisation lump now **86 days** overdue; the weekly WHO lane silent again since 4 October with reports 22, 20 and 16 absent at 9, 23 and 51 days; **72 of 97 implementing structures barred from operating** — precisely the condition that produces a later bulk reconciliation rather than a smooth stream; North Kivu on minimum service for a month from 19 October.
*Still bounded because:* the anchor is complete and at D−2; the daily INSP lane has run unbroken at D+1 for fifteen days; Ituri transmitted every day; the laboratory network is running at ~9.6 % of capacity, so there is ample headroom to absorb a catch-up.

**Cases (DRC): w = (0.173, 0.423, 0.226, 0.089, 0.046), beyond +4 = 0.044**
(unrounded 0.1728571, 0.4228572, 0.2255428, 0.0889715, 0.0460571, 0.0437143; Σ = 1.0000000 ✔ — 0.1728571+0.4228572 = 0.5957143; +0.2255428 = 0.8212571; +0.0889715 = 0.9102286; +0.0460571 = 0.9562857; +0.0437143 = 1.0000000)

### 4.2 Death lane — net stage arithmetic, week 41 → week 42

| Stage change, measured | Effect on the death median |
|---|---|
| **Community-death share 67.38 % → 61.09 %** (135 of 221); intra-CTE share 32.62 % → **38.91 %** — a second consecutive ~6-point shift toward same-day attribution inside treatment centres | **−0.15 d** |
| **North Kivu community-alert notification ≈ 43 % → 64.4 %**; the NK body queue **stabilised** (carry-over 40–47 against a rising 42→51 last week); swabs kept pace with or exceeded burials on five of seven days, twice "without any sampling failure" | **−0.10 d** |
| **Ituri post-mortem swab coverage of death alerts 70.51 % → 71.14 %** (488 of 686), and 80.4 % of the bodies actually reached were swabbed | **−0.04 d** |
| **Shared front-end accelerants** (Ituri transmitting all 7 days; anchor = week end at D−2 with D+1 ingest; alert volume +11.1 %; laboratory throughput +7.9 % at positivity −0.47 pts; three exact external corroborations of the series) | **−0.12 d** |
| **72 of 97 implementing structures barred from operating** — safe-burial, swabbing, decontamination and community-engagement activity is overwhelmingly partner-implemented | **+0.14 d** |
| **North Kivu province-wide restrictions from 19 October**, with public administrations on minimum service for one month, in the growing pole | **+0.09 d** |
| **Bafwasende (Tshopo): explicit refusal of swabbing**, a body forcibly taken from the Red Cross safe-burial team on 14 October, and assaults preventing the investigations around the province's 65th–70th confirmed cases on 15, 17 and 18 October | **+0.08 d** |
| **Ituri burial coverage 67.96 % → 67.20 %**, with 31 burial failures on 16 October and 21 on 18 October, and the swab rate of reached bodies falling to 76.1 % on 18 October; 50 NK burials pending for lack of family agreement on 14 October with 27 of 49 deaths in non-dedicated facilities | **+0.05 d** |
| **Shared front-end deteriorations** (verification −2.0 pts; investigation of validated suspects 100 % → 97.78 %; transfers −0.9 pts; contacts −2.4 pts; specimens per suspect 0.903 → 0.861; Avakubi closed all week; Damas unresumed for a sixth week; Nord-Ubangi newly affected with no provincial laboratory line) | **+0.09 d** |
| **Thirteenth consecutive week with zero identified retrospective death movement**; deaths : cases identified-batch ratio up again, 1.490 → **1.502** | **+0.05 d** |
| **Net** | **+0.09 d** |

Sum: negatives −0.15 − 0.10 − 0.04 − 0.12 = **−0.41**; positives +0.14 + 0.09 + 0.08 + 0.05 + 0.09 + 0.05 = **+0.50**. **Net +0.09 d.**

*Judgement call stated.* The death lane has the week's two largest clean improvements (the community-death share and NK's community-alert notification and stabilised queue) set against the two largest unmeasured institutional shocks (the partner suspension and NK's minimum-service order) plus one explicit, named blockage (Bafwasende). I resolve it on the slow side, but only just (+0.09 d, smaller than the case lane's +0.18 d), because the *measured* death-lane indicators moved favourably on balance while the slowing terms are mostly prospective. A reader who discounted the two institutional terms entirely would get about −0.14 d and a death headline near 0.873 instead of 0.879; that is the single least robust number in this file.

**Death CDF** (median **9.33 d**, last run 9.24 d). Same device, shift 0.09 × the prior's local density.
f(0..14) = 0.0135, 0.0230, 0.0360, 0.0520, 0.0640, 0.0690, 0.0690, 0.0655, 0.0610, 0.0565, 0.0510, 0.0445, 0.0385, 0.0340, 0.0255714; f(21) = 0.0142857; f(28) = 0.0072857; f(35) = 0.0051429.

F(0) = 0.009 − 0.001215 = 0.008; F(1) = 0.027 − 0.00207 = 0.025; F(2) = 0.055 − 0.00324 = 0.052; F(3) = 0.099 − 0.00468 = 0.094; F(4) = 0.159 − 0.00576 = 0.153; F(5) = 0.227 − 0.00621 = 0.221; F(6) = 0.297 − 0.00621 = 0.291; F(7) = 0.365 − 0.005895 = 0.359; F(8) = 0.428 − 0.00549 = 0.423; F(9) = 0.487 − 0.005085 = 0.482; F(10) = 0.541 − 0.00459 = 0.536; F(11) = 0.589 − 0.004005 = 0.585; F(12) = 0.630 − 0.003465 = 0.627; F(13) = 0.666 − 0.00306 = 0.663; F(14) = 0.698 − 0.0023014 = 0.696; F(21) = 0.832 − 0.0012857 = 0.831; F(28) = 0.898 − 0.0006557 = 0.897; F(35) = 0.934 − 0.0004629 = 0.933.

Median check: 0.5 lies between F(9) = 0.482 and F(10) = 0.536 → 9 + 0.018/0.054 = **9.333 d** ✔.

* horizon 0 = (1/7)(0.291+0.221+0.153+0.094+0.052+0.025+0.008) = 0.844/7 = **0.1205714**
* cum +1 = (1/7)(0.663+0.627+0.585+0.536+0.482+0.423+0.359) = 3.675/7 = **0.5250000** → incremental **0.4044286**
* cum +2: step (0.831 − 0.696)/7 = 0.0192857/day gives F(15..20) = 0.7152857, 0.7345714, 0.7538571, 0.7731429, 0.7924286, 0.8117143; sum with F(14) = 0.696 is 5.2770000 ⇒ **0.7538571** → incremental **0.2288571**
* cum +3: step (0.897 − 0.831)/7 = 0.0094286/day gives 0.831, 0.8404286, 0.8498571, 0.8592857, 0.8687143, 0.8781429, 0.8875714; sum 6.0150000 ⇒ **0.8592857** → incremental **0.1054286**
* cum +4: step (0.933 − 0.897)/7 = 0.0051429/day gives 0.897, 0.9021429, 0.9072857, 0.9124286, 0.9175714, 0.9227143, 0.9278571; sum 6.3870000 ⇒ **0.9124286** → incremental **0.0531429**; **beyond +4 = 0.0875714**
* Check: 0.1205714 + 0.4044286 + 0.2288571 + 0.1054286 + 0.0531429 + 0.0875714 = **1.0000000** ✔

**Lump shift (deaths): δ = 0.052** out of +1 into +2 (+0.0286), +3 (+0.0156), +4 (+0.0078) — up from last run's 0.046 for the same reasons as the case lane, and held above the case lane's 0.048 because the deaths : cases identified-batch ratio has risen for a sixth consecutive run to **1.502**, because this is a thirteenth zero-batch week, and because the partner suspension and NK minimum-service order bear hardest on the burial/swab lane.

**Deaths (DRC): w = (0.121, 0.352, 0.257, 0.121, 0.061), beyond +4 = 0.088**
(unrounded 0.1205714, 0.3524286, 0.2574571, 0.1210286, 0.0609429, 0.0875714; Σ = 1.0000000 ✔ — 0.1205714+0.3524286 = 0.4730000; +0.2574571 = 0.7304571; +0.1210286 = 0.8514857; +0.0609429 = 0.9124286; +0.0875714 = 1.0000000)

### 4.3 Mapping the PMF to the reported quantities (medians)

`unreported_this_week = 1 − w0`; `late_report_+k = w_k`; `still_unreported_+k = 1 − Σ_{j≤k} w_j`; and identically `still_+4 = tail`.

**DRC cases:** 1 − 0.1728571 = **0.827**; late +1 **0.423**, +2 **0.226**, +3 **0.089**, +4 **0.046**; still +1 = 0.8271429 − 0.4228572 = **0.404**, +2 = 0.4042857 − 0.2255428 = **0.179**, +3 = 0.1787429 − 0.0889715 = **0.090**, +4 = 0.0897714 − 0.0460571 = **0.044**.
*Cross-check:* 0.423 + 0.226 + 0.089 + 0.046 + 0.044 = 0.828 against 0.827 — a **0.001 rounding gap**. On the unrounded values 0.4228572 + 0.2255428 + 0.0889715 + 0.0460571 + 0.0437143 = **0.8271429** = `unreported` exactly ✔. Still chain 0.827 → 0.404 → 0.179 → 0.090 → 0.044, non-increasing ✔.

**DRC deaths:** 1 − 0.1205714 = **0.879**; late +1 **0.352**, +2 **0.257**, +3 **0.121**, +4 **0.061**; still +1 = 0.8794286 − 0.3524286 = **0.527**, +2 = 0.5270000 − 0.2574571 = **0.270**, +3 = 0.2695429 − 0.1210286 = **0.149**, +4 = 0.1485143 − 0.0609429 = **0.088**.
*Cross-check:* 0.352 + 0.257 + 0.121 + 0.061 + 0.088 = **0.879** = `unreported` exactly, no rounding gap ✔. Still chain 0.879 → 0.527 → 0.270 → 0.149 → 0.088, non-increasing ✔.

### 4.4 Interval construction and the dependence assumed

Two latent factors, assumed independent of each other.

**Factor S — pipeline speed.** Five internally coherent scenarios, each a valid PMF summing to 1, placed at the 5th / 25th / 50th / 75th / 95th percentiles. Their spread is set by the range of onset→report medians the in-repo evidence permits: at the fast end Uganda's measured 6-day interval and Kenya's 2-day confirmation (both urban, high-attention single-case detections); at the slow end the outbreak-origin back-calculation (16 d to alert, 25 d to laboratory confirmation), the 33-day weekly-report backfill of report 13, and the 51-day absence of report 16.

**The bands on `unreported_this_week` and `still_unreported_+4` are about 5 % narrower than last run**, for one specific, mechanical reason: the horizon-0 window now contains **zero projected reporting days** instead of one. Last run's band carried the uncertainty of projecting Sunday 11 October from a six-week Mon–Sat share — and that projection turned out to be badly wrong (§6). This run there is nothing to project: 486 cases and 221 deaths were measured across all seven days. I narrow only 5 % rather than more because the *delay-shape* evidence is genuinely more contradictory than last week's (six coverage improvements against seven conversion-rate deteriorations plus two large unmeasured institutional shocks), which offsets most of the gain.
**The `late_report` and `still_+1/+2/+3` bands are *wider* than last run**, because the L half-range rises (below).

| Scenario (cases) | median delay | w0 | w+1 | w+2 | w+3 | w+4 | tail |
|---|---|---|---|---|---|---|---|
| fast (5th) | ≈ 5.3 d | 0.267 | 0.461 | 0.163 | 0.060 | 0.027 | 0.022 |
| fast-50 (25th) | ≈ 6.3 d | 0.220 | 0.448 | 0.192 | 0.073 | 0.036 | 0.031 |
| median | 7.39 d | 0.173 | 0.423 | 0.226 | 0.089 | 0.046 | 0.043 |
| slow-50 (75th) | ≈ 8.7 d | 0.135 | 0.392 | 0.252 | 0.107 | 0.057 | 0.057 |
| slow (95th) | ≈ 10.6 d | 0.095 | 0.347 | 0.274 | 0.129 | 0.072 | 0.083 |

| Scenario (deaths) | median delay | w0 | w+1 | w+2 | w+3 | w+4 | tail |
|---|---|---|---|---|---|---|---|
| fast (5th) | ≈ 6.6 d | 0.206 | 0.419 | 0.192 | 0.083 | 0.045 | 0.055 |
| fast-50 (25th) | ≈ 7.9 d | 0.161 | 0.387 | 0.228 | 0.103 | 0.054 | 0.067 |
| median | 9.33 d | 0.121 | 0.352 | 0.257 | 0.121 | 0.061 | 0.088 |
| slow-50 (75th) | ≈ 10.9 d | 0.094 | 0.311 | 0.272 | 0.137 | 0.075 | 0.111 |
| slow (95th) | ≈ 13.1 d | 0.065 | 0.258 | 0.284 | 0.157 | 0.088 | 0.148 |

Each row sums to 1.000, verified by hand (cases slow: 0.095+0.347 = 0.442; +0.274 = 0.716; +0.129 = 0.845; +0.072 = 0.917; +0.083 = 1.000 ✔. deaths fast: 0.206+0.419 = 0.625; +0.192 = 0.817; +0.083 = 0.900; +0.045 = 0.945; +0.055 = 1.000 ✔).
Along S, `unreported_this_week` and every `still_unreported_+k` move **together and monotonically**, which is what guarantees `still_unreported` is non-increasing in k **at every quantile column**, not just at the median. Along S, `late_report_+1` moves in the **opposite** direction to `late_report_+2..+4`.

Derived S-ladder values (cases): `unreported` 0.733 / 0.780 / 0.827 / 0.865 / 0.905; `still_+1` 0.272 / 0.332 / 0.404 / 0.473 / 0.558; `still_+2` 0.109 / 0.140 / 0.179 / 0.221 / 0.284; `still_+3` 0.049 / 0.067 / 0.090 / 0.114 / 0.155; `still_+4` 0.022 / 0.031 / 0.044 / 0.057 / 0.083.
(deaths): `unreported` 0.794 / 0.839 / 0.879 / 0.906 / 0.935; `still_+1` 0.375 / 0.452 / 0.527 / 0.595 / 0.677; `still_+2` 0.183 / 0.224 / 0.270 / 0.323 / 0.393; `still_+3` 0.100 / 0.121 / 0.149 / 0.186 / 0.236; `still_+4` 0.055 / 0.067 / 0.088 / 0.111 / 0.148.

**Factor L — lump timing.** The timing of a retrospective reconciliation event (the 22 July event alone moved +272 cases / +174 deaths in one step; the lump is now 86 days overdue, the WHO weekly lane is silent since 4 October, and 72 of 97 implementing structures are barred from operating). L shifts δ of mass between +1 and (+2, +3, +4) in the proportions (0.55, 0.30, 0.15), **leaving w0 and the tail unchanged**, with **δ = ±0.070 for cases and ±0.080 for deaths** at its 12.5th/87.5th points (probability 0.25 / 0.50 / 0.25 on L−/L0/L+), **up** from ±0.065 / ±0.075 last run. Because L leaves w0 and the tail untouched, it does **not** affect `unreported_this_week` or `still_unreported_+4`; it widens `still_unreported_+1/+2/+3` and all four `late_report` rows. Var(L) = 2 × 0.25 × δ² = 0.5δ², so σ_L = δ√0.5: **cases 0.0494975, deaths 0.0565685**. On `still_+k` the L-induced shift is δ (k = 1), 0.45δ (k = 2), 0.15δ (k = 3), 0 (k = 4).

**Assembly.**
* `unreported_this_week` and `still_unreported_+4`: read straight off the S ladder, interpolated between the five anchors **linearly in the standard-normal quantile z** (z = −1.645, −1.282, −1.036, −0.842, −0.674, −0.524, −0.385, −0.253, −0.126, 0, …, +1.645).
* `still_unreported_+1/+2/+3`: the same S ladder, with deviations from the median scaled by the S⊕L variance inflation √(1 + σ²_{L,eff}/σ²_S) — **cases 1.1507, 1.0841, 1.0262**; **deaths 1.1746, 1.0766, 1.0209**.
 (Worked: cases +1, σ_S = (0.558 − 0.272)/3.29 = 0.286/3.29 = 0.0869301; σ_L = 0.0494975; ratio = √(1 + 0.569385²) = √1.324199 = **1.1507**. Deaths +1, σ_S = (0.677 − 0.375)/3.29 = 0.0917933; σ_L = 0.0565685; ratio = √(1 + 0.616215²) = √1.379721 = **1.1746**.)
* `late_report_+k`: **marginal** quantiles, median ± z·σ with σ = √(σ²_S + σ²_{L,eff}).
 (Cases +1: σ_S = (0.461 − 0.347)/3.29 = 0.0346505, σ_{L,eff} = 0.0494975, σ = √(0.00120066 + 0.00245000) = **0.0604207**; +2: 0.0337386 ⊕ 0.0272236 = **0.0433522**; +3: 0.0209726 ⊕ 0.0148493 = **0.0256973**; +4: 0.0136778 ⊕ 0.0074246 = **0.0155628**. Deaths +1: 0.0489362 ⊕ 0.0565685 = **0.0747980**; +2: 0.0279635 ⊕ 0.0311127 = **0.0418325**; +3: 0.0224924 ⊕ 0.0169706 = **0.0281765**; +4: 0.0130699 ⊕ 0.0084853 = **0.0155827**.)

*Worked examples of single CSV cells, so the reader can reproduce any of them.*
**Cases `unreported_this_week`, `lo80`** (10th percentile, z = −1.282): the S anchors at z = −1.645 and z = −0.674 are 0.733 and 0.780, slope = (0.780 − 0.733)/(1.645 − 0.674) = 0.047/0.971 = 0.0484037 per unit z; value = 0.733 + (1.645 − 1.282) × 0.0484037 = 0.733 + 0.363 × 0.0484037 = 0.733 + 0.017571 = **0.751**.
**Cases `still_unreported_+1`, `hi30`** (65th percentile, z = +0.385): inflated anchors at z = 0 and z = +0.674 are 0.4043 and 0.4043 + 1.1507 × (0.473 − 0.4043) = 0.4043 + 0.079053 = 0.483353, slope = 0.079053/0.674 = 0.1172893; value = 0.4043 + 0.385 × 0.1172893 = 0.4043 + 0.045156 = **0.449**.
**Deaths `late_report_+3`, `hi50`** (75th percentile, z = +0.674): 0.1210286 + 0.674 × 0.0281765 = 0.1210286 + 0.018991 = **0.140**.
**Deaths `still_unreported_+4`, `lo50`** (25th percentile, z = −0.674): read straight off the S ladder = **0.067**.

**Stated dependence.** Within a metric, `unreported` and all `still` rows are perfectly rank-correlated through S; `late_+1` is negatively rank-correlated with them through S and positively through L; `late_+2..+4` are positively correlated with the `still` rows through S. The `late_report` rows are therefore **marginals of the joint, not a single scenario read**, which is why the identity holds only approximately across quantile columns (and why the symmetric-normal treatment of the `late` marginals is an approximation to a mildly skewed true marginal). The two metrics are assumed strongly but not perfectly dependent — they share a front end but differ in the post-mortem lane; each metric's rows are internally coherent.

---

## 5. Implied counts (context only, not the deliverable)

Horizon 0 covers the full week, so the PMF `w` is also the full-week report-week weight set. With a geometric occurrence-week trajectory E_v = E_42·g^(v−42), the report-date increment in week 42 equals E_42·Σ_k w_k g^(−k). The report-date flow is **flat** this run (487 → 463 → 486 cases; 224 → 233 → 221 deaths), so g ≈ 1.00 is the central assumption and Σ w_k g^(−k) ≈ 1 − tail.

* **Cases.** Σ w_k g^(−k) = 0.173 + 0.423/g + 0.226/g² + 0.089/g³ + 0.046/g⁴ = **1.029** at g = 0.95, **0.957** at g = 1.00, **0.896** at g = 1.05. Against the measured 486: E_42 ≈ **472** (g = 0.95), **508** (g = 1.00), **543** (g = 1.05). So the eventually-reported week-42 case cohort **E_42 ≈ 470–545, centre ≈ 505**.
 In hand by 18 October ≈ 0.173 × 505 ≈ **87**; late arrivals ≈ **+1 214, +2 114, +3 45, +4 23** (Σ ≈ 396), with ≈ **22** after +4. (87 + 214 + 114 + 45 + 23 + 22 = 505 ✔)
* **Deaths.** Σ w_k g^(−k) = 0.121 + 0.352/g + 0.257/g² + 0.121/g³ + 0.061/g⁴ = **0.992** at g = 0.95, **0.912** at g = 1.00, **0.844** at g = 1.05. Against the measured 221: E_42 ≈ **223** (g = 0.95), **242** (g = 1.00), **262** (g = 1.05). The death flow is flat to slightly down, so **E_42 ≈ 225–262, centre ≈ 240**.
 In hand ≈ 0.121 × 240 = **29**; late ≈ **+1 84, +2 62, +3 29, +4 15** (Σ ≈ 190), with ≈ **21** after +4. (29 + 84 + 62 + 29 + 15 + 21 = 240 ✔)
* **Reconciliation check, much improved.** The implied cohort ratio 240/505 = **47.5 %** now sits essentially on the reported cumulative case fatality of **48.2 %** (SitRep N°157) and just above the week-42 report-date ratio 221/486 = 45.5 %. Last run the same check gave 57.8 % against 48.3 %, and §6 identifies why: the prior's projection made the case trajectory look like a 12 % decline when it was flat, which inflated Σ w_k g^(−k) for cases and so deflated E_42 for cases. With the full week observed, that distortion disappears. **This is the strongest internal validation the method has produced.**
* **Caveat.** Σ w_k g^(−k) remains sensitive to g, the two lanes have different g, and the sum ignores inflow from occurrence weeks older than −4. **Treat all counts as order-of-magnitude; the deliverable is the fractions.**

---

## 6. Calibration against the 2026-10-13 prior, and what changed

No `prior_forecasts/` mount this run. `reasoning/2026-10-13_future-underreporting.md` and `forecasts/future_underreporting/2026-10-13.csv` are the operative prior.

| | prior (week 41, anchor 10 Oct, 6 of 7 days observed) | this run (week 42, anchor 18 Oct, **7 of 7** days observed) |
|---|---|---|
| anchor share of the cohort week | 87.7 % / 85.9 % (projected) | **100 % / 100 % (measured)** |
| cases w0 (conditional) | 0.184 | **0.173** |
| deaths w0 | 0.125 | **0.121** |
| cases `unreported_this_week` | 0.816 | **0.827** |
| deaths `unreported_this_week` | 0.875 | **0.879** |
| cases `still_+4` | 0.043 | **0.044** |
| deaths `still_+4` | 0.087 | **0.088** |
| case delay median | 7.21 d | **7.39 d** |
| death delay median | 9.24 d | **9.33 d** |
| deaths : cases identified-batch ratio | 1.490 | **1.502** |
| lump shift, cases / deaths | 0.042 / 0.046 | **0.048 / 0.052** |
| L half-range, cases / deaths | ±0.065 / ±0.075 | **±0.070 / ±0.080** |
| 90 % width, cases `unreported` | 0.181 | **0.172** |
| 90 % width, deaths `unreported` | 0.148 | **0.141** |

**What the prior got right, now observable.**
1. **The 3 October reconstruction was exactly right.** The prior derived Saturday 3 October as **+102 cases / +34 deaths** purely by subtraction from a week-end cumulative, with no sitrep in the repo for that day. The row has since been ingested at **8 544 / 4 114**, giving 8 544 − 8 442 = **+102** and 4 114 − 4 080 = **+34**. The method reproduced both metrics to the unit (§1.1 note 1).
2. **The missing Sunday is delay, not loss — confirmed an eighth time.** Sunday 11 October is in the series at 9 066 / 4 381, recovered inside the +1 window, as were the seven Sundays before it.
3. **The prior's refusal to squeeze the beyond-+4 tail toward zero is vindicated again.** WHO external situation report 16 (30 August) is **still entirely absent, now 51 days after its data date**; report 20 (27 September) is absent at 23 days; report 22 (11 October) has joined them at 9 days.
4. **The prior's decision to score Ituri's two dark days at +0.10 d rather than +0.20 was right.** Ituri's confirmation lane never stopped, and the alert channel came back in full the following week — all seven days of week 42.
5. **The prior's new rule — score a reporting lane on its hit rate over the whole series, not on the last one or two observations — paid off immediately.** The weekly WHO lane delivered on time once (report 21) and has now missed twice; a run-to-run reading would have whipsawed. The +0.04 d charged this run is the hit-rate reading, not the recency reading. **Kept.**
6. **The "pair throughput with positivity" rule keeps earning its place**, flagging week 42 as a mildly widening net (+7.9 % throughput, −0.47 pts positivity) where week 41 was strongly widening and week 40 narrowing. **Kept unchanged.**

**What the prior got wrong or over-read, and what I changed.**
7. **The prior's weekday-share projection under-called week 41 by 7.7 % on cases and 6.1 % on deaths.** It projected 427.5 / 218.9; the realised week was **463 / 233**. The cause: it projected Sunday 11 October at ~52–53 cases / 31 deaths from a six-week Mon–Sat share of 87.7 % / 85.9 %, and Sunday delivered **+88 cases / +45 deaths**. The realised Mon–Sat share was 375/463 = **81.0 %** and 188/233 = **80.7 %** — 6.7 and 5.2 points below the means used, and outside the six-week range (86.0–89.9 % for cases) the prior called "tightly spread". That is now **two consecutive weeks** in which the projection under-called (week 40 by 7.8 %, week 41 by 7.7 %), both times because the weekend delivered far more than its historical share.
 *Diagnosis:* the Sunday share of the week has structurally shifted. Sunday shares of weekly cases: 12.4 %, 11.4 %, 14.0 %, 10.1 %, 12.8 %, 12.8 %, 12.1 % in weeks 34–40, then **19.0 %** (week 41) and **20.0 %** (week 42). Deaths: 12.6 %, 14.4 %, 18.5 %, 12.3 %, 14.9 %, 12.0 %, 15.2 %, then **19.3 %** and **18.6 %**. The weekend reporting pattern changed around week 41 and the prior's six-week lookback could not see it.
 *Change:* this run needs no projection at all, so the error cannot recur here. But I record the structural break explicitly, and **any future run that must project a partial week should use a lookback no longer than three weeks for the weekday shares, or project the Sat+Sun pair jointly** (the pair is far more stable: 33.1 %, 32.8 %, 28.2 % in weeks 40–42) rather than Sunday alone.
8. **The prior read the epidemic as "turning down in cases" (427.5/487 = 0.878, a 12.2 % fall).** It was not: week 41 came in at 463 and week 42 at 486, so the report-date flow is **flat** (486/487 = 0.998 over two weeks). *Change:* §5 now uses g ≈ 1.00 instead of g ≈ 0.90–0.95, which is also what fixes the prior's own flagged reconciliation problem — the implied cohort CFR falls from 57.8 % against a reported 48.3 % to **47.5 % against a reported 48.2 %**. I now treat a projected week-on-week decline as **not evidence of a turn** until the week is closed at an anchor that covers it.
9. **The prior scored North Kivu's body queue at +0.12 d (deaths) as a deteriorating lane.** It stabilised: carry-over 40–47 against a rising 42→51→37→48, burial coverage flat at 54–61 %, and swabbing keeping pace with or exceeding burials on five of seven days with two explicit "no sampling failure" days. *Change:* the term is removed from the case lane and folded into a **net −0.10 d** accelerant in the death lane alongside NK's community-alert improvement. This is the third run in a row in which a province-level pathology the prior extrapolated forward instead reverted — Ituri's queue, then Ituri's alert outage, now NK's queue. **I am now explicitly reluctant to extrapolate a single province's single-week deterioration beyond one run.**
10. **The prior carried an ingest-fragility term at +0.03 d.** The GitHub series resumed and now reaches 2026-10-16, the 2026-10-03 gap was repaired upstream, and the daily lane ran at D+1 for fifteen days. *Change:* dropped entirely, as the CDC/PEPFAR term was dropped last run on the same principle — do not carry a speculative term once the realised indicators move the other way.
11. **New this run and not anticipated by any prior: two large institutional shocks that are not surveillance indicators at all** — 72 of 97 implementing structures barred from operating, and North Kivu's one-month minimum-service order. The prior's stage table had no slot for an administrative stoppage of the implementing partners. *Change:* both enter the stage tables explicitly, at deliberately moderate weights (§4.1 judgement call ii), and both push the **lump shift** up (0.042 → 0.048 cases; 0.046 → 0.052 deaths) and the **L half-range** up (±0.065 → ±0.070; ±0.075 → ±0.080), because their mechanism is "activity stops, then restarts and discharges a backlog" rather than "every case is slower by a constant".

**Net effect.** Both lanes are slower than last week — cases 7.21 → **7.39 d** (headline 0.816 → **0.827**) and deaths 9.24 → **9.33 d** (headline 0.875 → **0.879**). The headline bands narrow about 5 % because the cohort week is fully observed, while the `late_report` and `still_+1/+2/+3` bands widen because the lump factor grows. The gap between the two metrics narrows slightly (0.059 → 0.052 on the headline; 2.03 → 1.94 d on the median) for the first time in four runs, driven by the death lane's second consecutive 6-point improvement in the community-death share.

---

## 7. Uncertainties

* **No empirical delay distribution exists anywhere in the repo.** The 7.39-day case median and 9.33-day death median are inferred from pipeline stages plus three single-case intervals (Uganda 6 days, Kenya 2 days, the outbreak-origin back-calculation 16–25 days), none of which is a rural Congolese occurrence week. Onset dates were missing for **20.9 %** of DRC confirmed cases at the last published count (**3 August**, now eleven weeks stale), and nothing lets me test the uniform-onset-within-week assumption. If onsets skew late in the week, w0 falls and `unreported_this_week` rises.
* **The two largest slowing terms are unmeasured.** The partner suspension (72 of 97 structures) and North Kivu's minimum-service order together contribute +0.20 d to the case median and +0.23 d to the death median — more than the whole net shift — and the repository contains **no measurement of their surveillance effect**. If they prove to be paper measures, the case headline falls to about 0.813 and the death headline to about 0.871; if they halt the response in North Kivu for the full month, the +2/+3/+4 mass is materially larger than modelled. This is the dominant uncertainty of this run and it is carried mainly in the upper half of the S ladder and in the enlarged L factor.
* **The weekend reporting structure changed and I do not know why.** Sunday's share of the week jumped from ~12 % to ~19–20 % across weeks 41 and 42, while Saturday 17 October delivered only 40 cases (8.2 % of the week) against Saturday 3 October's 102 (20.9 %). Nothing in the repository explains it. Because the cohort week is fully observed, it does not bias this run's horizon 0; but it does mean the within-week arrival of results has become lumpier, which is weak support for the larger lump shift and a warning for any future partial-week projection (§6 item 7).
* **Bafwasende is a named blockage I cannot size.** INSP says refusal of swabbing and assaults are preventing the investigations around Tshopo's 65th–70th confirmed cases on three separate days, but gives no count of cases or deaths held up and no resolution date. Those confirmations are either very late or never — and this file cannot distinguish the two.
* **The death lane's +0.09 d net is the least robust number in this file.** Two large, clean, measured improvements (community-death share −6.3 points; NK community alerts +21 points with a stabilised queue) are set against two large, prospective, unmeasured deteriorations. A reader who discounted the institutional terms would get about −0.14 d and a death headline near **0.873** instead of 0.879.
* **The harmonisation lump is thirteen weeks overdue.** The last large dump was 22 July (+272 cases / +174 deaths); weeks 31–42 each show an identified batch share of essentially zero. A single such event landing inside the +1..+4 window would move `late_+k` by several points without changing `unreported_this_week` or `still_+4` — which is exactly the L factor, and why the `late` bands are wider than an S-only read would give.
* **Confounders act in both directions.** A 26-laboratory network at >4 700 samples/day running at 9.6 % utilisation, 11 % more alerts and 18 % more contacts listed will simultaneously **accelerate catch-up and surface older backlog**, so late reports at +1/+2 will mix true week-42 cases with pre-week-42 cases; the fractions here are conditional on occurrence week and would be biased *low* on `late_+1` if a large share of the +1 inflow belongs to earlier weeks. Pulling the other way: Damas suspended for a sixth week with no recorded resumption, Avakubi closed for insecurity every day of the cohort week, teams assaulted at Beni on 18 October, and a body forcibly removed from the burial team at Bafwasende on 14 October.
* **Geography: two provinces remain structurally invisible, a third is newly affected with no laboratory line, and a fourth was intermittently silent.** South Kivu transmits no alert data and appears in no case table; Nord-Ubangi became the eighth affected province on 16 October with its 2 cases absent from every provincial laboratory line; Sud-Ubangi did not transmit alert data on four of seven cohort days; four provinces transmit no point-of-entry data. Occurrences in zones with no channel enter the national count only as reporting matures, possibly after +4.
* **One unresolved one-unit disagreement at the cohort boundary.** GitHub 9 066 vs INSP parser 9 065 on 11 October; the series retains 9 066 and the narrative day-sum for week 42 is therefore 487 against the series' 486. The series is the reference; the discrepancy is 0.2 % of the week.
* **Distinct from permanent undercount.** `still_unreported_+4` (cases **0.044**, deaths **0.088**) is the share of the **eventually-reported** cohort arriving *after* four weeks — very late reports, **not** never-reported cases. The detection-multiplier and contact-tracing-coverage material in the repository (including AP/PBS's 13 October "confirmed cases are only about a third of all cases") belongs to the separate underreporting task and is **not** used to set any number in this file.

---

## 8. Self-check

* Every fraction in `forecasts/future_underreporting/2026-10-20.csv` lies strictly in (0, 1); no 0.000 or 1.000 appears. Minimum **0.020** (cases `late_report_+4` lo90), maximum **0.935** (deaths `unreported_this_week` hi90).
* **18 rows + header**; 9 rows per metric (1 + 4 + 4); `country` = `DRC` on every row; header matches the specification exactly, in the order `lo90,lo80,lo70,lo60,lo50,lo40,lo30,lo20,lo10,median,hi10,hi20,hi30,hi40,hi50,hi60,hi70,hi80,hi90`; all fractions to 3 decimal places.
* `forecast_date` = 2026-10-20, `anchor_date` = 2026-10-18, `current_week_ending` = 2026-10-18 on every row.
* `horizon` = `0` on every `unreported_this_week` row and `+1`..`+4` on every other row; `horizon_week_ending` = 2026-10-18 at horizon 0 and 2026-10-25 / 2026-11-01 / 2026-11-08 / 2026-11-15 at +1..+4, matching `current_week_ending` + 7k.
* Median coherence, cases: 0.423 + 0.226 + 0.089 + 0.046 + 0.044 = 0.828 against `unreported` 0.827 — a 0.001 rounding gap, exact on the unrounded values (§4.3). Still chain 0.827 → 0.404 → 0.179 → 0.090 → 0.044 ✔, non-increasing ✔.
* Median coherence, deaths: 0.352 + 0.257 + 0.121 + 0.061 + 0.088 = **0.879** = `unreported` exactly ✔. Still chain 0.879 → 0.527 → 0.270 → 0.149 → 0.088 ✔, non-increasing ✔.
* `still_unreported` is non-increasing in k and ≤ `unreported_this_week` **at every one of the 19 quantile columns** for both metrics — verified column by column. Cases lo90: 0.733 > 0.252 > 0.103 > 0.048 > 0.022 ✔; cases median: 0.827 > 0.404 > 0.179 > 0.090 > 0.044 ✔; cases hi90: 0.905 > 0.581 > 0.293 > 0.157 > 0.083 ✔; deaths lo90: 0.794 > 0.348 > 0.176 > 0.099 > 0.055 ✔; deaths median: 0.879 > 0.527 > 0.270 > 0.149 > 0.088 ✔; deaths hi90: 0.935 > 0.703 > 0.402 > 0.238 > 0.148 ✔. This holds by construction because those bands are read off internally coherent S scenarios with only a monotone variance inflation applied.
* Ordering `lo90 ≤ lo80 ≤ … ≤ lo10 ≤ median ≤ hi10 ≤ … ≤ hi90` holds on all 18 rows — verified row by row.
* Every figure above traces to a file read in this run and listed in §1; every current-outbreak quantity (daily and weekly increments, weekday shares, alert / verification / validation / investigation / transfer volumes, sample counts and positivity, contact-follow-up rates, burial and swab counts, carried-over body counts, community-alert notification rates, report-history dates, laboratory-network size, point-of-entry volumes) is quoted with its source file and, where the file is a single long line, the line number.
* All arithmetic was done by hand; **no script was written or run**, and no code was executed to produce any forecast value or intermediate quantity.
* Safety boundary respected: only population-level surveillance aggregates were used; no laboratory, specimen-handling, diagnostic, clinical, dosing or experimental-protocol detail is retrieved, restated, transformed or inferred anywhere in this file.
