# Reporting-delay / backfill nowcast — 2026 Bundibugyo (BDBV) outbreak, DR Congo

**forecast_date:** 2026-11-03 (pipeline runtime contract)
**Information cutoff:** 2026-11-03T00:00:00Z. Everything below comes from files in this repository at `/home/user/Ebola-Forecast-Claude-all-data`. No web access. **Every number was computed by hand; no script was written or run.**
**current reporting week (cohort assessed):** epi **week 44 = Mon 2026-10-26 → Sun 2026-11-01**, so `current_week_ending = 2026-11-01`.
**anchor_date:** **2026-10-31** — the latest date on or before the cutoff on which the DRC series reports cumulative confirmed cases or deaths. `anchor` = **10 467 cumulative confirmed cases / 5 103 cumulative confirmed deaths** (INSP SitRep **N°170**, reporting day 31 October 2026).
**Horizons:** +1 = 2026-11-08, +2 = 2026-11-15, +3 = 2026-11-22, +4 = 2026-11-29.
**Country:** DRC only. Uganda, Kenya, Nigeria and the European detections enter only through the separate spillover forecast.

**Week arithmetic (re-derived by hand).** The 2026-10-27 run established 2026-10-25 as a Sunday. 2026-10-25 + 7 = **2026-11-01**, also a Sunday (October has 31 days, so 25 + 7 = 32 → 1 November). 2026-11-03 is therefore a Tuesday and the latest Sunday on or before it is **2026-11-01**; the cohort week is **Mon 2026-10-26 → Sun 2026-11-01** (epi week 44; week 43 was 19–25 Oct). Horizon dates: 11-01 + 7 = **11-08**; +14 = **11-15**; +21 = **11-22**; +28 = **11-29** ✔. 2026-10-31 is the Saturday of the cohort week.

**The structural position this run (identical in form to last run's).** Six of the cohort week's seven reporting days (26–31 October) are observed in the series and **Sunday 1 November is unobserved**: `report_history` (`spread_summary.json` L1089–L1093) ends at `date_report 2026-11-01` carrying the **31 October** file, and no INSP item for reporting day 1 November appears anywhere in the repository. Projection uncertainty is therefore again present, but §4.4 **narrows** the bands relative to last run because last run's Sunday projection method was validated against the now-observed Sunday 25 October (§6). The central `w0` is unaffected by the projection: it comes from the delay CDF applied to onsets spread over the cohort week, not from the observed increments (which enter only §5's implied counts and the trajectory).

**Safety boundary.** Everything used below is population-level surveillance aggregation: daily and weekly confirmed case and death counts, alert/verification/validation/investigation/transfer volumes, numbers of samples analysed and aggregate positivity percentages, burial-alert / safe-burial / post-mortem-swab *counts*, contact-follow-up percentages, point-of-entry traveller and screening percentages and reporting-completeness percentages, laboratory-network size and aggregate daily capacity, community-alert notification percentages, report-publication dates, and the published description of a national data-harmonisation exercise and the cumulative totals it moved. Where a repository source mixed these with operational biological, laboratory-method, specimen-handling or clinical-treatment detail, only the high-level epidemiological aggregate was taken and the operational portions were ignored. No such detail is retrieved, restated, transformed or inferred anywhere in this file.

---

## 1. Sources actually read for this run

| File | What was used |
|---|---|
| `data/processed/DRC_numerical_data_daily.csv` | Daily national cumulative series. Header row 1 and rows 120–164 read. **Last data row 164 = `DRC,2026-10-31,10467,5103,2824,,,980,`**; the series extends seven rows past last run's anchor (10-24 → 10-31), so **Sunday 25 October is now observed at 10 060 / 4 887** (row 158). Row 163 (2026-10-30) carries a **blank confirmed-death cell**; rows 140–141 (2026-10-07/08) still carry blank confirmed-case and confirmed-death cells. Handling in §1.1. |
| `data/processed/DRC_numerical_data_daily_metadata.json` | GitHub series now reaches **`latest_date 2026-10-29` = 10 351 / 5 026** (last run 10-21); `insp_fallback` keyed to **2026-10-31**, SitRep **N°170**, `pdf_url .../final_draft_SitRep_MVE_RDC_N_170_31-10-2026.pdf`; new `insp_gap_fallbacks` for **2026-10-30 (N°169)** and **2026-10-31 (N°170)**. **The 2026-10-30 gap fallback carries `national_cumulative_confirmed_deaths: "5372"`** — the harmonised figure the combined series rejected as non-monotone (§1.1 note 2). One new `github_parser_conflicts` entry at **2026-10-27** (suspected cases in isolation, GitHub 936 vs parser 36, GitHub retained — a parser artefact, no effect here). |
| `data/spread-summaries/spread_summary.json` | **L1103 DRC national record** — INSP SitRep narratives N°164–N°170 for reporting days **25 → 31 October** (new-case counts, provincial splits, community-vs-CTE death splits, daily samples analysed and positivity, cumulative totals) **including the 30 October harmonisation statement**; and WHO external situation report **23** (data as of 19 October) as the newest WHO weekly item. **L2201** Ituri provincial record (daily provincial cumulative cases/deaths, health-zone splits, the harmonisation statement and the 3 750-vs-3 769 highlights/table discrepancy); **L2954** Mongbwalu, **L3807** Rwampara, **L4695/L6620/L12204/L14825/L17701** other zone/province records; **L1008–L1094 `report_history`** (INSP items with `date_report` running unbroken **2026-10-20 → 2026-11-01**, i.e. D+1 every day; the last **AfroWHO** item is still at `date_report 2026-10-19`). |
| `data/npi-summaries/npi_summary.json` | **L973** alert → verification → validation → investigation → transfer for reporting days **26–31 October**; **L2140** national contact follow-up, days 25–31 October; **L3143** Ituri safe-burial alerts, burials, swabs and swab failures; **L15696** North Kivu burial alerts, burials, swabs, postponed burials and IPC rings; **L17526** NK community-alert notification and home visits; **L21032** Tshopo safe-burial alerts, burials and swabs; **L24292** Bas-Uélé; **L16230/L20422/L20795/L21565/L22649** provincial IPC and RCCE volumes; **L26945** an Ituri-zone alert-investigation / samples-tested pair dated 27 October and 1 November. |
| `data/context-summaries/context_summary.json` | **L6840** points of entry for **28–31 October** (alert counts, reporting completeness 85.0 / 88.2 / 87.9 / 87.1 %, traveller volumes 330 106 / 313 291 / — / 272 771 at 97–98 % screened); **L23749/L34840/L39557** South Kivu's 55.6–56 % point-of-entry completeness, its absence from the alert and contact tables on 26–27 October, and two cross-border bodies received without any swab reported (28 and 30 October); **L27615** Haut-Uélé on 29 October (3 of 12 control points not reporting for want of a network connection, case-management and psychosocial data not reaching the national report, only 4 of 7 health zones transmitting IPC data); **L36024** three live alerts validated at the Zongo REGIDESO point of entry that **do not appear in the national monitoring table because that control point is not yet operational**; **L38697** Bas-Uélé point-of-entry completeness 50 % (28 Oct) → 64 % (29 Oct) → 73 % (30 Oct); **L38742** laboratory network as of **19 October** (26 active laboratories, combined capacity **over 5 000 samples a day**) — still the newest capacity figure; **L4757** the harmonisation / revision history and the last published onset-date completeness figure (3 066 confirmed cases with vital status and date of symptom onset, 3 August); **L39867** the Abuja case's **13-day onset→laboratory-confirmation interval** (onset 7 October, care sought 11 October, confirmation 20 October), used only as an outer bracket; **L26706** WHO's median **8 days from symptom onset to death**. |
| `data/web_research/effectiveness_summary.json` | **L549** contact tracing — AP via CBS19 (27 Oct), NBC (31 Oct) and The Manila Times (1 Nov): **about 80 % of recorded cases arise outside monitored contact chains**, against an Africa CDC benchmark that ≥95 % should come from known contacts; Radio Okapi (28 and 30 Oct) on teams struggling to follow contacts; **L1624** deaths outside treatment centres — AP via CBS19 (27 Oct) "at least half", WHO's Dr Patrick Otim via The Manila Times (1 Nov) "about one third … **outside treatment centres, before testing**"; **L6147** MSF's closure of the ~100-bed Elikya treatment centre in Bunia **on 31 October** (it had treated 572 confirmed cases, no longer admits patients); **L6088** the Ania reference health centre (Aru) closed about a week; **L6229** the responder-pay dispute and its **UPDATE to 1 November** (Nia-Nia bonuses unpaid since late August; repeated strikes at several facilities with **some treatment centres closed as a result**; Tchomia staff owed four months; Beni services halted at some centres for lack of fuel and central-government financing); **L6267/L6607** PPE shortages at Katwa and along the Beni–Butembo–Lubero axis; **L6546** no new confirmed case at the Mongbwalu treatment centre since 18 October (reported 27–28 Oct); **L6697** AP (27 Oct): **surveillance "appears lax, with most first cases in affected areas confirmed long after symptoms began or after the patient had already travelled"**; **L6343** Nord-Ubangi has no treatment centre; **L3782** Damas — no resumption recorded since 13 September. |
| `data/web_research/other_findings_summary.json` | **L4941** the external-toll divergence record — Radio Okapi (28 Oct) citing ministry data released 25 October giving **10 060 / 4 887** (= the series' 25 October row), Turkiye Today (2 Nov) citing US CDC as of 28 October giving DRC **10 274 / 4 992** (= the 28 October row), AP via NBC (31 Oct) and The Manila Times (1 Nov) giving **10 351 / 5 026** (= the 29 October row), and **Bastille Post (2 Nov) giving 10 414 / 5 372 as of 30 October**, the only outlet to explain the jump, **attributing it to a retrospective adjustment of data between the local data-processing team and Ituri Province**; **L4583** the killing of a nurse and wounding of a health worker responding to an Ebola alert at Bafwasende (Tshopo) on Saturday 24 October; **L363** detection-multiplier material (read, **not used numerically** — underreporting task). |
| `data/web_research/acceptance_summary.json` | **L223** AP via CBS19 (27 Oct): families resist releasing sick or deceased relatives for safe burial, many people do not report symptoms or accept care; restated at national level by NBC (31 Oct) and The Manila Times (1 Nov); **L5928** confirmed patients leaving or refusing care, now in **four** locations (Bafwasende, Alimbongo, Wapinda in Nord-Ubangi, and two escapes at Kasindi reported 29–30 Oct); **L6392** prevention measures little respected along the Beni–Butembo–Lubero axis (29 Oct). |
| `data/pharma-summaries/pharma_summary.json`, `data/web_research/flexible_summary.json` | Scanned; no reporting-timeliness quantity taken from either. **Not used to set any number.** |
| `data/processed/README_bdbv2026_mobility_data.md` + `data/raw/bdbv2026_mobility_data/` | Manifest `checked_at 2026-07-27T00:18:32Z`, **unchanged for a fifteenth run** (review date 2026-09-17, "snapshot unchanged since `checked_at`"); newest layer is an April 2026 relocation matrix and a 2026-06-08 cohort snapshot. Carries **no reporting-timeliness signal**; **never used to quantify delay**. |
| `reasoning/2026-10-27_future-underreporting.md`, `forecasts/future_underreporting/2026-10-27.csv` | The operative prior (no `prior_forecasts/` mount this run). Calibrated against in §6 and revised. |

### 1.1 Data-integrity notes that matter for the arithmetic

1. **The series is still never restated downward row-by-row.** Rows 158–164 are strictly non-decreasing on both metrics: cases 10 060 → 10 141 → 10 193 → 10 274 → 10 351 → 10 414 → 10 467; deaths 4 887 → 4 928 → 4 960 → 4 992 → 5 026 → (blank) → 5 103. No earlier cumulative is revised anywhere.
2. **The single biggest finding of the run: a measured retrospective DEATH batch of +314, applied on 30 October and withdrawn on 31 October.** INSP's SitRep **N°169** for the reporting day of **30 October** records 63 new confirmed cases and 32 confirmed deaths, yet gives cumulative national totals of **10 414 confirmed cases and 5 372 confirmed deaths (case fatality 51.6 %)** — "totals that incorporate a **data-harmonisation exercise carried out on 29 October 2026** between the national Data Management pillar and Ituri's provincial MVE-BDBV incident management team, **which affected reported data for 97 % of Ituri's health zones** and **raised the province's cumulative death count from 3 436 to 3 750** in the report's highlights (**3 769 in the provincial table**)" (`spread_summary.json` L1103 and L2201).
 Arithmetic: 5 026 (29 Oct) + 32 (day) = 5 058; 5 058 + **314** = **5 372** ✔. Ituri: 3 436 + 19 (day) = 3 455; 3 455 + 314 = 3 769 = the provincial-table figure ✔ (the highlights' 3 750 is 19 lower, i.e. it omits the day's own deaths).
 **Then SitRep N°170 for 31 October reverts.** It records 53 new cases and 45 confirmed deaths and gives **10 467 / 5 103 (case fatality 48.8 %)**: 5 026 + 32 + 45 = **5 103** ✔, i.e. the +314 is **not carried**. Ituri likewise returns to **3 483** = 3 436 + 19 + 28 ✔. Cases were never affected: Ituri 7 346 → 7 380 (+34 = the day's confirmations) → 7 412 (+32 = the day's confirmations).
 The combined series handled this by **blanking the 30 October death cell** (the metadata's gap fallback still carries the raw "5372"). **The processed series is the reference per the task spec**, so week 44's observed six-day death increment is **216** (5 103 − 4 887), reconciling exactly with the narrative day-sum 41+32+32+34+32+45 = 216.
 External corroboration: Bastille Post (2 November) reported 5 372 deaths as of the Friday at a 51.6 % case-fatality rate and is "the only outlet [to offer] an explanation, attributing the sharp rise in reported deaths to a retrospective adjustment of data between the local data-processing team and the Ituri Province" (`other_findings_summary.json` L4941).
3. **A small positive case-side retrospective movement on 28 October.** SitRep N°167 records **78** new confirmed cases (Ituri 40, NK 30, HU 6, Tshopo 2 = 78 ✔, and the day's laboratory line gives exactly 78 positives of 488 samples), but the series moves 10 193 → **10 274**, i.e. **+81**. 10 193 + 78 = 10 271, three short. **The 28 October sitrep therefore absorbs a net retrospective correction of +3 cases.** Every other cohort day reconciles exactly: 10 060 + 81 = 10 141 ✔, 10 141 + 52 = 10 193 ✔, 10 274 + 77 = 10 351 ✔, 10 351 + 63 = 10 414 ✔, 10 414 + 53 = 10 467 ✔.
4. **Provincial reconciliation is exact on all six cohort days** (26 Oct 36+36+6+3 = 81 ✔; 27 Oct 31+16+3+2 = 52 ✔; 28 Oct 40+30+6+2 = 78 ✔; 29 Oct 45+28+3+1 = 77 ✔; 30 Oct 34+25+4 = 63 ✔; 31 Oct 32+18+3 = 53 ✔), and community + CTE deaths reconcile every day (28+13 = 41; 20+12 = 32; 18+14 = 32; 20+14 = 34; 23+9 = 32; 26+19 = 45).
5. **The weekly WHO lane has lapsed again.** The newest WHO weekly item in the repository is still **external situation report 23 (data as of 19 October)**, summarised at `spread_summary.json` L1103, and the last **AfroWHO** entry in `report_history` is still `date_report 2026-10-19`. A report 24 (data as of ~26 October) would be due; it is absent at the cutoff, as reports 16, 20 and 22 were before it. Hit rate over reports 11–24: present 11, 12, 13 (backfilled at 33 days), 14, 15, 17, 18, 19, 21, 23 = **10 of 14 = 71.4 %**, down from 76.9 %.
6. **2026-10-07 and 2026-10-08 still carry blank confirmed-case and confirmed-death cells** (parser sentinel `"4"` / `"2"` in `insp_gap_fallbacks`). They lie three weeks outside the cohort and enter no week-44 arithmetic.
7. **Two new metadata curiosities, recorded not used.** The 2026-10-27 GitHub/parser conflict (936 vs 36 suspected cases in isolation) is an obvious parser artefact on a column that plays no part in this forecast; and the 30 October gap fallback preserves the un-reverted harmonised death figure, which is why note 2 can be verified from two independent files.

---

## 2. Truncation evidence

### 2.1 The anchor covers 6 of the cohort week's 7 days — one day projected

| Day | Cum. cases | Δ cases | Cum. deaths | Δ deaths |
|---|---|---|---|---|
| Sun 25 Oct (week-43 close) | 10 060 | — | 4 887 | — |
| Mon 26 Oct | 10 141 | **+81** | 4 928 | **+41** |
| Tue 27 Oct | 10 193 | **+52** | 4 960 | **+32** |
| Wed 28 Oct | 10 274 | **+81** | 4 992 | **+32** |
| Thu 29 Oct | 10 351 | **+77** | 5 026 | **+34** |
| Fri 30 Oct | 10 414 | **+63** | *(blank)* | *(narrative +32)* |
| Sat 31 Oct | 10 467 | **+53** | 5 103 | **+45** (two-day +77) |
| Sun 1 Nov | **not reported** | — | **not reported** | — |

Sums: 81+52 = 133; +81 = 214; +77 = 291; +63 = 354; +53 = **407** = 10 467 − 10 060 ✔. Deaths 41+32 = 73; +32 = 105; +34 = 139; +32 = 171; +45 = **216** = 5 103 − 4 887 ✔ (the two-day 30–31 October increment 5 103 − 5 026 = 77 = 32 + 45 ✔, which is how the blank 30 October cell is bridged).

**Projecting Sunday 1 November** (needed only for §5's implied counts and for the band widths, not for the fractions). Last run's calibration (§6) showed the **Sunday-share** method far outperformed the Mon–Fri method, so it is weighted **0.75** this run against **0.25**.
* Sunday shares of the week, cases: week 41 88/463 = **19.01 %**, week 42 97/486 = **19.96 %**, week 43 96/508 = **18.90 %**. Mean **19.29 %** ⇒ W₄₄ = 407/0.8071 = **504.3**, Sunday ≈ 97.
* Mon–Fri cross-check: Mon–Fri shares 311/463 = **67.17 %** (w41), 349/486 = **71.81 %** (w42), 324/508 = **63.78 %** (w43), mean **67.59 %**; week 44's Mon–Fri is 10 414 − 10 060 = 354, giving W₄₄ = 354/0.6759 = **523.7**, Sunday ≈ 117.
* Weighted: 0.75 × 504.3 = 378.2; 0.25 × 523.7 = 130.9. **Central: W₄₄ ≈ 509 cases (Sunday ≈ 102), range 495–525.** The two methods now differ by only 20 cases (≈4 % of the week) against 40 (≈8 %) last run.
* Deaths: Sunday shares 45/233 = **19.31 %** (w41), 41/221 = **18.55 %** (w42), 46/285 = **16.14 %** (w43), mean **18.00 %** ⇒ W₄₄ = 216/0.820 = **263.4**, Sunday ≈ 47. Mon–Thu cross-check (Friday's death cell is blank): Mon–Thu shares 129/221 = 58.37 % (w42) and 155/285 = 54.39 % (w43), mean **56.38 %**; week 44's Mon–Thu is 5 026 − 4 887 = 139 ⇒ W₄₄ = 139/0.5638 = **246.5**. Weighted 0.75/0.25: 0.75 × 263.4 = 197.6; 0.25 × 246.5 = 61.6. **Central: W₄₄ ≈ 259 deaths (Sunday ≈ 43), range 248–272.**

### 2.2 Narrative cross-check of the cohort week, day by day

INSP SitReps N°165–N°170 (`spread_summary.json` L1103):

| Reporting day | New cases | Provincial confirmations (sum) | Community / CTE deaths | Samples / positives |
|---|---|---|---|---|
| Mon 26 Oct | 81 | Ituri 36, NK 36, HU 6, Tshopo 3 (= 81 ✔) | 28 / 13 = 41 ✔ | 383 / 81 (21.4 %) |
| Tue 27 Oct | 52 | Ituri 31, NK 16, Tshopo 3, HU 2 (= 52 ✔) | 20 / 12 = 32 ✔ | 474 / 52 (11.0 %) |
| Wed 28 Oct | 78 | Ituri 40, NK 30, HU 6, Tshopo 2 (= 78 ✔) | 18 / 14 = 32 ✔ | 488 / 78 (16.0 %) — series +81 (§1.1 note 3) |
| Thu 29 Oct | 77 | NK 45, Ituri 28, HU 3, Tshopo 1 (= 77 ✔) | 20 / 14 = 34 ✔ | 430 / 77 (17.9 %) |
| Fri 30 Oct | 63 | Ituri 34, NK 25, HU 4 (= 63 ✔) | 23 / 9 = 32 ✔ | 439 / 14.4 % (= 63.2) |
| Sat 31 Oct | 53 | Ituri 32, NK 18, HU 3 (= 53 ✔) | 26 / 19 = 45 ✔ | 421 / 53 (12.6 %) |

Week-44 community deaths 28+20 = 48; +18 = 66; +20 = 86; +23 = 109; +26 = **135**. CTE deaths 13+12 = 25; +14 = 39; +14 = 53; +9 = 62; +19 = **81**. 135 + 81 = **216** = the series ✔. Narrative case day-sum 81+52+78+77+63+53 = **404** against the series' **407** (the +3 of 28 October).

### 2.3 Named items of the cohort week that bear on delay

* **A measured retrospective death batch appeared and was withdrawn inside the cohort week** (§1.1 note 2). This is the first quantified retrospective death movement since 22 July: **+314 deaths**, **9.14 % of Ituri's pre-exercise cumulative** (314/3 436), **5.85 % of the national cumulative** (314/5 372), and **1.21 times a whole week's reported national death flow** (314/259). It is the single most informative datum in the repository about the shape of the death-reporting tail.
* **The responder-pay dispute widened rather than resolved.** AP via NBC News (31 October) and The Manila Times (1 November) report repeated strikes at several facilities with **some treatment centres closed as a result**, staff at **Tchomia (Ituri) owed four months** of wages, and in **Beni (North Kivu)** a lack of fuel and of central-government financing halting services at some centres; AP via CBS19 (27 October) dates the Nia-Nia bonuses to unpaid since **late August** (`effectiveness_summary.json` L6229). Last run's named stoppage at Nia-Nia (suspending epidemiological surveillance, CREC and IPC) is therefore not resolved.
* **MSF closed the ~100-bed Elikya treatment centre in Bunia on 31 October**, the last day of the cohort week; it had treated 572 confirmed cases and no longer admits patients, who go to the four other Bunia centres (`effectiveness_summary.json` L6147). Ania (Aru) remains closed; Kitsombiro and Kasingiri (Alimbongo) remain closed. The intra-CTE lane is the fastest part of the death-attribution pipeline, so capacity withdrawal there pushes deaths into the slower community lane.
* **Detection is overwhelmingly outside known contact chains.** Africa CDC via AP (27 October, repeated 31 October and 1 November): **about 80 % of recorded cases arise outside monitored contact chains**, against a benchmark that at least 95 % should come from known contacts before an outbreak is considered largely under control (`effectiveness_summary.json` L549). AP (27 October) adds that surveillance "appears lax, with most first cases in affected areas confirmed long after symptoms began or after the patient had already travelled" (L6697). Neither is a measurement, but both describe a reactive detection system with a long onset→confirmation interval.
* **Deaths outside treatment centres, before testing.** AP via CBS19 (27 October) puts deaths among people not admitted to treatment centres at "at least half"; WHO's Dr Patrick Otim via The Manila Times (1 November) at "about one third … outside treatment centres, **before testing**" (`effectiveness_summary.json` L1624). The series' own split for the cohort week is **135 of 216 = 62.50 % community** (post-mortem-swab-confirmed), up from 60.00 % in week 43.
* **Point-of-entry reporting completeness fell.** 85.0 % (123 of 144) on 28 October, 88.2 % (127 of 144) on 29 October, 87.9 % (131 of 149) on 30 October, 87.1 % (115 of 132) on 31 October, against **94 % (131 of 140)** on 24 October. South Kivu stuck at 55.6–56 % (five of nine) throughout; Bas-Uélé 50 % → 64 % → 73 %; Sud-Ubangi 60 % on 30 October with Libenge and Dongo not reporting (`context_summary.json` L6840, L23749, L34840, L38697).
* **A named channel through which detections fall outside the national table.** On 29 October, three live alerts validated at the **Zongo REGIDESO point of entry** and transferred to the Zongo general referral hospital "do not appear in the monitoring table because that point of control is not yet operational, so part of the province's detections remains out[side]" (`context_summary.json` L36024). On 29 October Haut-Uélé had 3 of 12 control points not reporting for want of a network connection, its case-management and psychosocial data did not reach the national report, and only 4 of 7 health zones transmitted IPC data (L27615).
* **Tshopo's post-mortem ascertainment channel failed for most of the cohort week** (`npi_summary.json` L21032): 26 October, 1 safe burial of 10 alerts with **7 of 10 bodies not swabbed**; 27 October, 1 of 10 with **9 of 10 not swabbed**; 28 October, **no safe burial and 0 of 6 bodies swabbed** "because the recommendations of the provincial decree were not implemented"; 29 October, 11 alerts and no safe burial; 31 October, 5 burials and **1** swab.
* **Two cross-border bodies entered South Kivu unsampled** — one intercepted at the Kavimvira point of entry (Uvira) from Burundi on 28 October and notified without any swab reported, and a further one on 30 October (`context_summary.json` L34840, L39557).
* **The daily INSP lane is unbroken and fast.** `report_history` runs `date_report` **2026-10-20 → 2026-11-01** with no gap (files `2026-10-19_INSP_report.pdf` … `2026-10-31_INSP_report.pdf`), i.e. **D+1 ingest every day for the whole cohort week, including the Sunday** (the 25 October file was ingested at `date_report 2026-10-26`).
* **The weekly WHO lane lapsed** (§1.1 note 5); no report 24 at the cutoff.
* **Laboratory capacity is unchanged and far from binding**: WHO for 19 October, 26 active laboratories, combined reported capacity **over 5 000 samples a day** (`context_summary.json` L38742). Week-44 throughput is 439.2/5 000 = **≈ 8.8 %** of it, so the week's throughput fall is demand-side, not capacity-bound.
* **Acceptance is unchanged to worse**: families resisting the release of sick or deceased relatives for safe burial and widespread public disbelief leading to attacks on health workers (AP, 27 and 31 October, 1 November); a **nurse killed and a health worker severely injured** while responding to an Ebola alert at Bafwasende (Tshopo) on Saturday 24 October; confirmed patients leaving or refusing care now recorded in **four** provinces (Bafwasende, Alimbongo, Wapinda in Nord-Ubangi, Kasindi); prevention measures little respected along the Beni–Butembo–Lubero axis on 29 October (`acceptance_summary.json` L223, L5928, L6392; `other_findings_summary.json` L4583).
* **One clean favourable item:** no new health zone was affected in the last 24 hours on any cohort day; the national count moved from 66 to **67 of 178 health zones (37.6 %)** across eight provinces on 28 October and then held.
* **Damas (Djugu, Ituri) still has no recorded resumption** of the response suspended from 13 September — an **eighth** cohort week.
* **The epidemic curve's documentation is now thirteen weeks stale**: the last published onset-date completeness figure remains 3 August's 3 066 confirmed cases with vital status and date of symptom onset.

### 2.4 Week-level trajectory (bears on the implied counts in §5, not on the fractions)

| Epi week | Dates | Cum. cases at week end | Δ cases | Cum. deaths | Δ deaths |
|---|---|---|---|---|---|
| 41 | 5–11 Oct | 9 066 | 463 | 4 381 | 233 |
| 42 | 12–18 Oct | 9 552 | 486 | 4 602 | 221 |
| 43 | 19–25 Oct | 10 060 | **508** *(now complete)* | 4 887 | **285** *(now complete)* |
| 44 | 26 Oct–1 Nov | 10 467 *(Sat)* | **407 in 6 days ≈ 509 projected** | 5 103 *(Sat)* | **216 in 6 days ≈ 259 projected** |

Cases: 407/6 = **67.8/day** against week 43's Mon–Sat 412/6 = 68.7/day — −1.2 %; on full weeks 509/508 = **1.002**. Deaths: 216/6 = **36.0/day** against week 43's Mon–Sat 239/6 = 39.8/day — **−9.6 %**; on full weeks 259/285 = **0.909**. **g ≈ 1.00 for cases, g ≈ 0.91 for deaths.** The death flow's fall-back is exactly what last run's reading (b) predicted — that week 43's +26 % death jump was partly retrospective attribution of earlier deaths — and §5 shows the implied cohort case fatality now reconciles almost exactly.

---

## 3. Arithmetic — how big and how fast is the delayed stream?

### 3.1 Batch / retrospective component

Identified retrospective movements, carried forward from the prior and extended:
* **cases**: prior numerator 269 (weeks 30–42) − 10 (21 October) **+ 3 (28 October)** = **262**. Denominator 7 129 (weeks 30–42) + 508 (week 43, now complete) + 407 (week 44 six days) = **8 044**.
 **262 / 8 044 = 3.257 %** (prior run: 3.435 %). Check: 8 044 × 0.03257 = 262.0 ✔.
* **deaths**: prior numerator 206 − 1 (21 October) **+ 314 (29/30 October Ituri harmonisation)** = **519**. Denominator 3 635 + 285 + 216 = **4 136**.
 **519 / 4 136 = 12.548 %** (prior run: 5.292 %). Check: 4 136 × 0.12548 = 519.0 ✔.

**Ratio deaths : cases = 12.548 / 3.257 = 3.853**, against 1.459, 1.471, 1.473, 1.481, 1.490, 1.502, 1.541 on the seven preceding runs. The jump is entirely the harmonisation. **Sensitivity**: if the +314 is excluded on the ground that the 31 October sitrep withdrew it, deaths = 205/4 136 = **4.957 %** and the ratio is **4.957/3.257 = 1.522** — essentially last run's 1.541. So the ratio is bounded by **1.52 and 3.85**, and the truth depends on whether the harmonisation is re-applied.

**Judgement call (the central one of this run).** I treat the +314 as a *real, identified, outstanding* late-death stream rather than an error, because (i) INSP's own narrative describes it as a harmonisation between the national Data Management pillar and the province affecting 97 % of Ituri's health zones — the language of reconciliation, not of a typo; (ii) the provincial table and the highlights differ by exactly the day's 19 deaths, i.e. the exercise was internally consistent; (iii) an independent outlet (Bastille Post, 2 November) reported and explained it; (iv) nothing in the repository records a retraction or a correction notice. I therefore let it drive the **death tail and the lump shift**, while keeping the **median** move modest (§4.2) because the 31 October withdrawal means I cannot date when it lands. An effective 0.6 weight on the +314 would give 393/4 136 = 9.50 % and a ratio of 2.92; the forecast below sits nearer that than either extreme.

**The harmonisation lump is no longer "overdue" — it has been sized.** 22 July + 99 days = 29 October. What landed is 2.0× the 22 July event's death movement (+314 against +174) and is **deaths-only**: the exercise moved **no cases** (Ituri cases 7 346 → 7 380 → 7 412, each step equal to the day's own confirmations). That asymmetry is the cleanest in-repo evidence this project has produced that **death attribution backfills far more than case confirmation**, and it is why the death lane's +2/+3/+4 mass and lump shift rise sharply this run while the case lane's barely move.

### 3.2 Onset → national-report lag, stage by stage, week 43 → week 44

**Front end (`npi_summary.json` L973).** Cohort week:

| Reporting day | Provinces | Alerts | Verified / classified | Validated as suspected | Investigated | Transferred |
|---|---|---|---|---|---|---|
| 26 Oct | 6 | 4 203 (4 048 live, 155 deaths) | 4 203 (100.0 %) | 581 (13.8 %) | 557 (95.9 %) | 293 |
| 27 Oct | 5 | 3 990 (3 839 / 151) | 3 724 (93.3 %; 266 awaiting — NK 171, Ituri 95) | 632 (17.0 %) | 614 (97.2 %) | 320 |
| 28 Oct | 6 | 3 743 (3 584 / 159) | 3 743 (100.0 %) | 611 (16.3 %) | 601 (98.4 %) | 285 |
| 29 Oct | 5 | 2 790 (2 684 / 106) | 2 773 (99.4 %) | 413 (14.8 %) | 409 (99.0 %) | 266 |
| 30 Oct | 6 | 3 802 (3 658 / 144) | 3 802 (100.0 %) | 465 (12.2 %) | 366 (**78.7 %**) | 212 |
| 31 Oct | 5 | 3 246 (3 093 / 153) | 3 209 (98.9 %) | 506 (15.6 %) | 494 (97.6 %) | 220 |

Week-44 totals, by hand:
* **Alerts** 4 203+3 990 = 8 193; +3 743 = 11 936; +2 790 = 14 726; +3 802 = 18 528; +3 246 = **21 774**, i.e. **3 629.0/day** against week 43's **3 407.5/day** — **+6.5 %**.
* **Verified / classified** 4 203+3 724 = 7 927; +3 743 = 11 670; +2 773 = 14 443; +3 802 = 18 245; +3 209 = **21 454 of 21 774 = 98.53 %**, against week 43's **95.82 %** — **+2.7 points**. Last run's North Kivu backlog (626 unverified including 972 carried over on 23 October) has **cleared**: the worst day this week left 266 awaiting.
* **Validated as suspected** 581+632 = 1 213; +611 = 1 824; +413 = 2 237; +465 = 2 702; +506 = **3 208** = **534.7/day** against 520.7/day — **+2.7 %**. Validated share 3 208/21 774 = **14.73 %** against **15.28 %** — down 0.55 points.
* **Investigation of validated suspects** 557+614 = 1 171; +601 = 1 772; +409 = 2 181; +366 = 2 547; +494 = **3 041 of 3 208 = 94.80 %**, against week 43's **92.57 %** — **+2.2 points**, with one bad day (30 October, 78.7 %, 99 validated suspects uninvestigated).
* **Transfers** 293+320 = 613; +285 = 898; +266 = 1 164; +212 = 1 376; +220 = **1 596 of 3 041 investigated = 52.48 %**, against week 43's **53.73 %** — **−1.25 points**.

**Middle (sample → result), the national laboratory lines at `spread_summary.json` L1103.** All six cohort days have laboratory lines and provincial positives equal the national confirmations each day (28 October excepted by +3, §1.1 note 3).
* Six-day totals: 383+474 = 857; +488 = 1 345; +430 = 1 775; +439 = 2 214; +421 = **2 635 samples**; positives 81+52 = 133; +78 = 211; +77 = 288; +63 = 351; +53 = **404** ⇒ **439.2 samples/day at 404/2 635 = 15.33 % positivity**, against week 43's **510.5/day at 13.78 %**.
* **Throughput −14.0 %** (439.2/510.5 = 0.8603) **with positivity up 1.55 points** — under the "always pair throughput with positivity" rule this is a **narrowing net**, the first clear narrowing since week 42 and the exact reverse of last week.
* **Specimens per validated suspected case fell to 2 635/3 208 = 0.821**, against week 43's **0.980** and week 42's 0.861 — the validation → sampling queue that drained last week has **re-accumulated**, and is now below where it was two weeks ago.
* **Capacity is not the constraint.** 26 active laboratories at >5 000 samples/day; week-44 throughput is **≈8.8 %** of it. The fall is in specimen collection, not in testing.
* **The result → national-sitrep step has no measurable lag**: provincial positives equal the day's national confirmations on five of six days, and the sixth differs by +3.

**Contacts (`npi_summary.json` L2140).** 26 Oct 29 528/34 935 = 84.5 %; 27 Oct 32 930/38 538 = 85.4 %; 28 Oct 31 489/36 095 = 87.2 %; 29 Oct 31 573/37 367 = 84.5 %; 30 Oct 32 306/37 674 = 85.8 %; 31 Oct 31 621/36 517 = 86.6 %.
* Mean = (84.5+85.4+87.2+84.5+85.8+86.6)/6 = 514.0/6 = **85.67 %**, against week 43's **84.48 %** — **+1.2 points**, still below the 95 % threshold INSP restates daily.
* Denominator mean = 221 126/6 = **36 854.3** against 32 904.7 — **+12.0 %**, a material expansion of contact listing.
* (Sunday 25 October, outside the cohort, shows the weekend pattern: 16 205/19 853 = 81.6 % in only five provinces.)

**Community alerts (`npi_summary.json` L17526).** North Kivu notification of the 650 expected community alerts: 364 = 56.0 % (26 Oct), 364 = 56.0 % (27 Oct), 390 = 60.0 % (28 Oct), 532 = 81.8 % (29 Oct), 412 = 63.4 % (30 Oct), 510 = 78.5 % (31 Oct). Mean = (56.0+56.0+60.0+81.8+63.4+78.5)/6 = 395.7/6 = **65.95 %**, against week 43's **61.55 %** — **+4.4 points**.

**Death ascertainment.**
* **Community-death share of confirmed deaths rose: week 44 = 135/216 = 62.50 %**, against **144/240 = 60.00 %** in week 43 and 61.09 % in week 42. The intra-CTE share — the fastest, same-day-attributable lane — fell **40.00 % → 37.50 %**, reversing three consecutive favourable moves.
* **Ituri safe burial and swabbing (`npi_summary.json` L3143).** 26 Oct 46 burials of 84 alerts (54.8 %), 40 swabs, resistance at Bambu, Mangala and Mandima; 27 Oct 44 of 72 incl. 23 postponed (61.1 %), 58 swabs, 16 burials (22 %) failed; 28 Oct 66 of 93 incl. 12 postponed (71.0 %), 58 swabs, **16 swab failures (17 %)**; 29 Oct 47 of 68 (69.1 %), 40 swabs, **13 swab failures**; 30 Oct 60 of 83 (72.3 %), 56 of 69 swabbed, **13 swab failures**; 31 Oct 66 of 91 incl. 10 postponed (72.5 %), **59 of 78 swabbed**, 12 burials postponed, **13 swab failures (16.7 %)**.
 Six-day totals: alerts 84+72 = 156; +93 = 249; +68 = 317; +83 = 400; +91 = **491**; burials 46+44 = 90; +66 = 156; +47 = 203; +60 = 263; +66 = **329**; swabs 40+58 = 98; +58 = 156; +40 = 196; +56 = 252; +59 = **311**. **Burial coverage = 329/491 = 67.01 %** against week 43's **66.28 %** — +0.7 points, flat. **Swab coverage of alerts = 311/491 = 63.34 %** against week 43's 292/437 = **66.82 %** — **−3.5 points**; and swabs now reach only 311/329 = **94.5 %** of burials against 99.7 % last week, with **55 named swab failures across four days**.
* **North Kivu (`npi_summary.json` L15696).** 26 Oct 59 burials of 108 alerts, 55 swabs, IPC rings 24/60 (40.0 %), ring opening and household decontamination weak at Katwa and Beni; 27 Oct 52 of 89, 57 swabs, rings 33/37 (89.2 %), 3 swab failures at Lubero and Mutwanga, 37 burials postponed; 28 Oct 66 of 71 (36 postponed from the previous day), 67 swabs, rings 24/25 (96.0 %), 40 postponed; 29 Oct 47 of 47, **all 47 swabbed**, rings 16/24 (66.7 %), 40 postponed; 30 Oct 46 burials and **51 swabs of 51 alerts**, rings 23/27 (85.2 %), 42 postponed; 31 Oct 58 of 79, 59 swabs, rings 22/26 (84.6 %), **48 postponed including 38 at Beni**.
 Totals: alerts **445**, burials **328**, swabs **336**. **Swabbing met or exceeded burials on five of six days** — the NK death-confirmation lane keeps functioning — but the postponed-burial queue grew monotonically through the week (37, 40, 40, 42, 48) and concentrated at Beni.
* **Tshopo's channel essentially failed** (§2.3) and two cross-border bodies entered South Kivu unsampled.

**Direct measured onset→report intervals anywhere in the repo:** Uganda's last case 6 days from symptoms to report; Kenya's imported case 2 days from sampling to reported confirmation; the outbreak-origin back-calculation (transmission onset 19 April, WHO alert 5 May = 16 days, laboratory confirmation 14 May = 25 days); and **newly used this run, the Abuja case: onset 7 October, care sought 11 October, laboratory confirmation 20 October = 13 days**, which WHO itself calls a prolonged period (`context_summary.json` L39867). Also relevant but not an onset→report interval: WHO's median **8 days from symptom onset to death** (L26706), which bounds how far a death's date can lag its case's onset. These are used only as outer brackets on the median in §4.4; none is representative of a rural Congolese occurrence week.

### 3.3 What the permitted evidence does NOT let me assess

* **No line-level onset-date data exist in the repo**, and the last published onset-date completeness figure is **3 August** (3 066 confirmed cases with vital status and onset date against a cumulative of 3 874 = **79.1 %**), now thirteen weeks stale. The onset→report distributions in §4 are **inferred from pipeline stages, not measured**.
* **No test turnaround-time distribution is published.** The laboratory stage can be bounded only by throughput, positivity, specimens-per-suspect, capacity utilisation and the fact that provincial positives equal national confirmations same-day.
* **No revision history of past weekly increments exists.** The cumulative series is never restated row-by-row, so I cannot measure how much a given *occurrence* week's count grew after the fact. The 29/30 October harmonisation is a **cumulative-level** figure with no breakdown by occurrence week, so I know its size (314) but not how it distributes over the 24 weeks of Ituri's epidemic.
* **The harmonisation's fate is unknown.** The repository records it applied on 30 October and absent on 31 October, with no retraction, correction notice or restatement plan. Whether it lands at +1, at +4, or after +4 is the dominant uncertainty on the death `late_report` rows, and it is handled by the L factor rather than the median.
* **No breakdown of confirmations by occurrence week** is published, so report-date increments are the only weekly quantity available and the cohort size must be inferred (§5).
* **Sunday 1 November is unobserved**, so one seventh of the cohort week's reporting days is a projection (§2.1); the two defensible methods now differ by only 20 cases.
* **The pay dispute's surveillance effect cannot be sized.** I know it is unresolved, has widened to several facilities and four months of arrears at Tchomia, and has closed some treatment centres; I do not know how many surveillance teams stopped, where, or for how long.
* **Tshopo's burial-decree failure cannot be sized** beyond the daily counts, and nor can the prevalence of families withholding bodies.
* **South Kivu, Sud-Ubangi, Nord-Ubangi and Bas-Uélé transmit alert data only intermittently** (five or six provinces across the six days), South Kivu was absent from both the alert and contact tables on 26–27 October, and the Zongo REGIDESO detections are explicitly outside the national monitoring table.
* **Nothing in this run is a measurement of the cohort's own backfill.** The quantity being forecast — how an *occurrence* week fills in — is never published. Everything here is a stage-based inference anchored on one cumulative-level batch.

---

## 4. The delay distribution actually used

**Construction (unchanged in form from the prior).** Onsets (deaths: dates of death) are taken uniform over the 7 days of week 44 (Mon 26 Oct = day 1 … Sun 1 Nov = day 7). A case with onset on day *d* appears in the horizon-0 report iff its onset→national-report lag *L* ≤ (1 Nov − onset) = 7 − *d*, i.e. windows **6, 5, 4, 3, 2, 1, 0**. Cumulative capture by the end of horizon week +k (cut-off 1 Nov + 7k) uses the window **7k + 7 − d**. All weights are **conditional on the case or death ever being reported as confirmed**. Horizon 0 is cut at `current_week_ending` = 2026-11-01, one day past the anchor; the resulting projection uncertainty is carried in the bands (§4.4), not in the central value.

### 4.1 Case lane — net stage arithmetic, week 43 → week 44

| Stage change, measured | Effect on the case median |
|---|---|
| **Verification 95.82 % → 98.53 %** (+2.7 points); last run's explicitly counted NK backlog (626 unverified including 972 carried over) has cleared, worst day 266 awaiting | **−0.07 d** |
| **Investigation of validated suspects 92.57 % → 94.80 %** (+2.2 points) | **−0.05 d** |
| **Contact follow-up 84.48 % → 85.67 %** (+1.2 points) on a denominator up 12.0 % (32 905 → 36 854) | **−0.04 d** |
| **Alerts +6.5 %** (3 407.5 → 3 629.0/day) | **−0.03 d** |
| **NK community-alert notification 61.55 % → 65.95 %** (+4.4 points) | **−0.03 d** |
| **Laboratory headroom**: 26 laboratories at >5 000 samples/day run at ≈8.8 % utilisation, so this week's throughput fall is demand-side and reversible, and catch-up can be absorbed without queueing | **−0.03 d** |
| **INSP daily lane unbroken at D+1** for the whole cohort week including the Sunday (2026-10-31 file ingested 2026-11-01; the 2026-10-25 Sunday file was ingested 2026-10-26) | **−0.02 d** |
| **The national Data Management pillar demonstrably runs reconciliation exercises** (29 October, Ituri, 97 % of health zones) — for the case lane a mild accelerant, since it moved no cases but shows the machinery works | **−0.02 d** |
| **Laboratory throughput −14.0 %** (510.5 → 439.2 samples/day) at **positivity +1.55 points** (13.78 % → 15.33 %) — a narrowing net | **+0.11 d** |
| **Specimens per validated suspect 0.980 → 0.821** — the sampling queue has re-accumulated, below even week 42's 0.861 | **+0.08 d** |
| **Point-of-entry reporting completeness 94 % (24 Oct) → 85.0 / 88.2 / 87.9 / 87.1 %**, South Kivu at 56 % throughout and absent from the alert and contact tables on 26–27 October, Zongo REGIDESO detections outside the national monitoring table, Haut-Uélé losing 3 of 12 control points to connectivity on 29 October | **+0.05 d** |
| **The responder-pay dispute widened to 1 November** — repeated strikes at several facilities, some treatment centres closed as a result, Tchomia four months in arrears, Beni services halted for fuel and financing, Nia-Nia unpaid since late August — charged as an **increment** on last run's +0.12, not re-charged in full | **+0.06 d** |
| **Treatment capacity actually withdrawn inside the cohort week**: MSF's Elikya (Bunia, ~100 beds, 572 cases treated) closed **31 October**; Ania (Aru) and Kitsombiro/Kasingiri (Alimbongo) still closed | **+0.03 d** |
| **About 80 % of recorded cases arise outside monitored contact chains** against a ≥95 % benchmark, with AP reporting most first cases in affected areas confirmed long after symptom onset — charged small because it is a *level*, not a change | **+0.03 d** |
| **The weekly WHO lane lapsed again** — no external situation report 24 at the cutoff, hit rate 10 of 14 = 71.4 % | **+0.03 d** |
| **Transfers of investigated suspects 53.73 % → 52.48 %** (−1.25 points) | **+0.02 d** |
| **Net** | **+0.12 d** |

Sum: negatives −0.07 − 0.05 − 0.04 − 0.03 − 0.03 − 0.03 − 0.02 − 0.02 = **−0.29**; positives +0.11 + 0.08 + 0.05 + 0.06 + 0.03 + 0.03 + 0.03 + 0.02 = **+0.41**. **Net +0.12 d.**

*Judgement calls stated.*
(i) **The split this week is the mirror image of last week's.** The *front end* (alerts, verification, investigation, contacts, community alerts) improved materially; the *middle* (specimen collection and laboratory throughput) deteriorated materially. The **measured-stages-only** net is −0.29 + (0.11 + 0.08 + 0.02) = **−0.08 d**, i.e. slightly faster. The whole of the +0.20 d slowing comes from the five contextual terms (PoE completeness, pay dispute, closures, 80-%-outside-contacts, WHO lane). I resolve on the slow side because specimen collection is the binding stage — a validated suspect with no specimen cannot be confirmed at any speed, and the laboratory has 91 % spare capacity — but I keep the contextual terms deliberately small, which is the prior's own lesson (§6, item 7).
(ii) **The institutional terms are charged incrementally, not re-charged.** Last run charged +0.12 d for the newly named Nia-Nia stoppage. It is unresolved and has widened, but week-44 volumes show no collapse (alerts +6.5 %, verification +2.7 points, investigation +2.2 points, contacts +1.2 points on a 12 % larger denominator). Re-charging at full weight would compound a level effect into a rate change, so it is cut to +0.06 d.
(iii) **The case lump shift is raised only marginally** (0.052 → 0.055), despite a province-wide harmonisation exercise having actually taken place, because **the exercise moved no cases**: Ituri's cumulative cases stepped 7 346 → 7 380 → 7 412, each step equal to the day's own confirmations. The only case-side retrospective movement of the inter-run period is **+3 on 28 October**.
(iv) **The 30 October investigation dip (78.7 %) is not extrapolated**; the other five days average 97.6 %. Same rule as the prior's on single-day, single-province deteriorations.
(v) **Sensitivity.** A reader who discounted all five contextual terms (+0.05 + 0.06 + 0.03 + 0.03 + 0.03 = +0.20 d) would get a net of **−0.08 d**, a case median of ≈ 7.47 d and a case headline near **0.838** instead of 0.844. That is the least robust number in the case lane.

**Case CDF** (median **7.67 d**, last run 7.55 d). Each anchor of the prior CDF is shifted by 0.12 × the local density f(t) = [F(t+1) − F(t−1)]/2 of the prior (F(−1) := 0), exactly the device the prior used.

Prior F (t = 0…14): 0.0073, 0.0284, 0.0708, 0.13708, 0.21588, 0.29972, 0.38228, 0.46016, 0.5322, 0.59764, 0.65208, 0.69936, 0.73748, 0.7702, 0.7997; F(21) = 0.8944, F(28) = 0.9452, F(35) = 0.9695.
f(0..14) = 0.0142, 0.03175, 0.05434, 0.07254, 0.08132, 0.0832, 0.08022, 0.07496, 0.06874, 0.05994, 0.05086, 0.0427, 0.03542, 0.03111, 0.0215143; f(21) = 0.0103929; f(28) = 0.0053643; f(35) = 0.0025.
(worked: f(4) = (0.29972 − 0.13708)/2 = 0.08132; f(14) = (F(15) − F(13))/2 with F(15) = 0.7997 + (0.8944 − 0.7997)/7 = 0.8132286 ⇒ (0.8132286 − 0.7702)/2 = 0.0215143.)

F(0) = 0.0073 − 0.001704 = **0.005596**; F(1) = 0.0284 − 0.00381 = **0.02459**; F(2) = 0.0708 − 0.0065208 = **0.0642792**; F(3) = 0.13708 − 0.0087048 = **0.1283752**; F(4) = 0.21588 − 0.0097584 = **0.2061216**; F(5) = 0.29972 − 0.009984 = **0.289736**; F(6) = 0.38228 − 0.0096264 = **0.3726536**; F(7) = 0.46016 − 0.0089952 = **0.4511648**; F(8) = 0.5322 − 0.0082488 = **0.5239512**; F(9) = 0.59764 − 0.0071928 = **0.5904472**; F(10) = 0.65208 − 0.0061032 = **0.6459768**; F(11) = 0.69936 − 0.005124 = **0.694236**; F(12) = 0.73748 − 0.0042504 = **0.7332296**; F(13) = 0.7702 − 0.0037332 = **0.7664668**; F(14) = 0.7997 − 0.0025817 = **0.7971183**; F(21) = 0.8944 − 0.0012471 = **0.8931529**; F(28) = 0.9452 − 0.0006437 = **0.9445563**; F(35) = 0.9695 − 0.0003 = **0.9692**.

Median check: 0.5 lies between F(7) = 0.4511648 and F(8) = 0.5239512 → 7 + 0.0488352/0.0727864 = **7.671 d** ✔.
Daily increments 0.019, 0.040, 0.064, 0.078, 0.084, 0.083, 0.078, 0.073, 0.067, 0.055, 0.048, 0.039, 0.033, 0.031 — unimodal with the mode at days 4–5 ✔.

* **horizon 0** = (1/7)[F(6)+F(5)+F(4)+F(3)+F(2)+F(1)+F(0)] = (1/7)(0.3726536+0.289736+0.2061216+0.1283752+0.0642792+0.02459+0.005596) = 1.0913516/7 = **0.1559074**
* cum by +1 = (1/7)[F(13)…F(7)] = (1/7)(0.7664668+0.7332296+0.694236+0.6459768+0.5904472+0.5239512+0.4511648) = 4.4054724/7 = **0.6293532** → incremental +1 = **0.4734458**
* cum by +2 = (1/7)[F(20)…F(14)]; step (0.8931529 − 0.7971183)/7 = 0.0137192/day gives F(15..20) = 0.8108375, 0.8245567, 0.8382759, 0.8519951, 0.8657143, 0.8794335; sum with F(14) = 5.8679313 ⇒ **0.8382759** → incremental +2 = **0.2089227**
* cum by +3 = (1/7)[F(27)…F(21)]; step (0.9445563 − 0.8931529)/7 = 0.0073433/day; sum 6.4062796 ⇒ **0.9151828** → incremental +3 = **0.0769069**
* cum by +4 = (1/7)[F(34)…F(28)]; step (0.9692 − 0.9445563)/7 = 0.0035205/day; sum 6.6858246 ⇒ **0.9551178** → incremental +4 = **0.0399350**; **beyond +4 = 0.0448822**
* Check: 0.1559074 + 0.4734458 + 0.2089227 + 0.0769069 + 0.0399350 + 0.0448822 = **1.0000000** ✔

**Lump shift.** δ = **0.055** moved out of +1 into the later horizons in proportions (0.55, 0.30, 0.15): +2 (+0.030250), +3 (+0.016500), +4 (+0.008250). Last run 0.052.
*Raised because:* the national Data Management pillar demonstrably executes province-wide batch reconciliations (29 October); the pay dispute has widened and is an activity-stops-then-discharges mechanism; 99 validated suspects went uninvestigated on 30 October; the specimen queue has re-accumulated.
*Held to a small raise because:* **the 29 October exercise moved no cases at all**, and the only case-side retrospective movement of the week was **+3**; verification recovered to 98.5 % and the NK alert backlog cleared; the laboratory network runs at ≈8.8 % of a >5 000/day capacity, so there is ample headroom to absorb catch-up smoothly.

**Cases (DRC): w = (0.156, 0.418, 0.239, 0.093, 0.048), beyond +4 = 0.045**
(unrounded 0.1559074, 0.4184458, 0.2391727, 0.0934069, 0.0481850, 0.0448822; Σ = 1.0000000 ✔ — 0.1559074+0.4184458 = 0.5743532; +0.2391727 = 0.8135259; +0.0934069 = 0.9069328; +0.0481850 = 0.9551178; +0.0448822 = 1.0000000)

### 4.2 Death lane — net stage arithmetic, week 43 → week 44

The death lane inherits the **shared front-end net of +0.12 d** (§4.1) and adds death-specific terms:

| Death-specific change, measured | Effect |
|---|---|
| **The 29 October Ituri harmonisation measured a +314 death backlog** across 97 % of the province's health zones — 9.14 % of Ituri's pre-exercise cumulative, 5.85 % of the national cumulative, and 1.21× a whole week's national death flow. Deaths moved; cases did not. This is direct evidence that death attribution lags materially at the time of occurrence | **+0.10 d** |
| **…and the 31 October sitrep withdrew it** (national back to 5 103 = 5 026 + 32 + 45; Ituri back to 3 483 = 3 436 + 19 + 28), so the identified backlog is still outstanding. Most of this falls on the lump shift and the L factor rather than the median | **+0.02 d** |
| **Community-death share 60.00 % → 62.50 %** (135 of 216); intra-CTE share **40.00 % → 37.50 %** — reversing three consecutive favourable moves and pushing mass into the post-mortem-swab lane | **+0.06 d** |
| **Ituri swab coverage of burial alerts 66.82 % → 63.34 %** (311 of 491), swabs/burials 99.7 % → 94.5 %, with **55 named swab failures across four days** (16 on 28 Oct, 13 each on 29, 30 and 31 Oct) and resistance at Bambu, Mangala and Mandima — charged moderately because burial coverage was flat (66.28 % → 67.01 %) | **+0.05 d** |
| **Tshopo's post-mortem channel failed for most of the cohort week**: 1 of 10, 1 of 10, 0 of 6 bodies swabbed on 26–28 October, no burial on 28–29 October, 5 burials and 1 swab on 31 October — charged modestly because Tshopo is ~2 % of national deaths | **+0.04 d** |
| **Deaths outside treatment centres, before testing**: WHO's Dr Otim (1 November) "about one third", AP (27 October) "at least half"; the three-way divergence of published proportions is itself a sign the attribution lane is unsettled | **+0.03 d** |
| **Fifteenth consecutive week with no positive retrospective death reallocation *carried* in the series**, now with one identified and withdrawn; deaths : cases identified-batch ratio 1.541 → **3.853** (or 1.522 excluding the harmonisation) | **+0.02 d** |
| **North Kivu's swabbing met or exceeded burials on five of six days** (55/59, 57/52, 67/66, 47/47, 51/46, 59/58), and on 29–30 October **every alert was swabbed** (47 of 47, 51 of 51) — partly offset by a postponed-burial queue growing monotonically 37 → 48 and concentrating at Beni (38 of 48 on 31 October) | **−0.03 d** |
| **Deaths-sourced positives reported same-day** — community deaths confirmed by post-mortem swab are counted in the day's national confirmations in every cohort-day sitrep | **−0.02 d** |
| **Death-specific net** | **+0.27 d** |

Death-specific sum: negatives −0.03 − 0.02 = **−0.05**; positives +0.10 + 0.02 + 0.06 + 0.05 + 0.04 + 0.03 + 0.02 = **+0.32**. Net **+0.27 d**. **Total death-lane shift = +0.12 + 0.27 = +0.39 d.**

*Judgement calls stated.* The death lane's measured indicators are net-negative for a second week: the only clean improvement is NK's swab-vs-burial balance, against a 2.5-point rise in the community share, a 3.5-point fall in Ituri's swab coverage with 55 named failures, Tshopo's near-total failure, and a province-wide harmonisation that found 314 missing deaths. I hold the harmonisation term at **+0.10 d on the median** — far less than its size would suggest — because its effect is overwhelmingly on *when* mass arrives, not on the median lag of an ordinary death, and because its withdrawal means I cannot date it. A reader who dropped both harmonisation terms (+0.12) and the five shared contextual terms (+0.20) would get **+0.07 d**, a death median of ≈ 9.69 d and a death headline near **0.896** instead of 0.910; keeping only the measured stage terms on both lanes (−0.08 shared, +0.10 death-specific) gives **+0.02 d**, a median of ≈ 9.64 d and a headline near **0.894**.

**Death CDF** (median **9.99 d**, last run 9.62 d). Same device, shift 0.39 × the prior's local density.
Prior F: 0.004375, 0.01862, 0.041995, 0.079355, 0.134585, 0.20099, 0.27099, 0.33986, 0.405165, 0.465615, 0.521065, 0.571805, 0.61569, 0.652995, 0.6884186 at t = 0…14; F(21) = 0.8268364, F(28) = 0.8948871, F(35) = 0.9315086.
f(0..14) = 0.00931, 0.01881, 0.0303675, 0.046295, 0.0608175, 0.0682025, 0.069435, 0.0670875, 0.0628775, 0.05795, 0.053095, 0.0473125, 0.040595, 0.0363643, 0.0275988; f(21) = 0.0147478; f(28) = 0.0074766; f(35) = 0.0040.

F(0) = 0.004375 − 0.0036309 = **0.0007441**; F(1) = 0.01862 − 0.0073359 = **0.0112841**; F(2) = 0.041995 − 0.0118433 = **0.0301517**; F(3) = 0.079355 − 0.0180551 = **0.0612999**; F(4) = 0.134585 − 0.0237188 = **0.1108662**; F(5) = 0.20099 − 0.0265990 = **0.1743910**; F(6) = 0.27099 − 0.0270797 = **0.2439103**; F(7) = 0.33986 − 0.0261641 = **0.3136959**; F(8) = 0.405165 − 0.0245222 = **0.3806428**; F(9) = 0.465615 − 0.0226005 = **0.4430145**; F(10) = 0.521065 − 0.0207071 = **0.5003579**; F(11) = 0.571805 − 0.0184519 = **0.5533531**; F(12) = 0.61569 − 0.0158321 = **0.5998579**; F(13) = 0.652995 − 0.0141821 = **0.6388129**; F(14) = 0.6884186 − 0.0107635 = **0.6776551**; F(21) = 0.8268364 − 0.0057516 = **0.8210848**; F(28) = 0.8948871 − 0.0029159 = **0.8919712**; F(35) = 0.9315086 − 0.00156 = **0.9299486**.

Median check: 0.5 lies between F(9) = 0.4430145 and F(10) = 0.5003579 → 9 + 0.0569855/0.0573434 = **9.994 d** ✔ (the density-shift device is first-order, so the realised 9.99 d is 0.02 d short of the nominal 9.62 + 0.39 = 10.01; the CSV uses the realised CDF).

* horizon 0 = (1/7)(0.2439103+0.1743910+0.1108662+0.0612999+0.0301517+0.0112841+0.0007441) = 0.6326473/7 = **0.0903782**
* cum +1 = (1/7)(0.6388129+0.5998579+0.5533531+0.5003579+0.4430145+0.3806428+0.3136959) = 3.4297350/7 = **0.4899621** → incremental **0.3995839**
* cum +2: step (0.8210848 − 0.6776551)/7 = 0.0204900/day gives F(15..20) = 0.6981451, 0.7186351, 0.7391251, 0.7596151, 0.7801051, 0.8005951; sum with F(14) = 5.1738757 ⇒ **0.7391251** → incremental **0.2491630**
* cum +3: step (0.8919712 − 0.8210848)/7 = 0.0101266/day; sum 5.9602522 ⇒ **0.8514646** → incremental **0.1123395**
* cum +4: step (0.9299486 − 0.8919712)/7 = 0.0054253/day; sum 6.3577297 ⇒ **0.9082471** → incremental **0.0567825**; **beyond +4 = 0.0917529**
* Check: 0.0903782 + 0.3995839 + 0.2491630 + 0.1123395 + 0.0567825 + 0.0917529 = **1.0000000** ✔

**Lump shift (deaths): δ = 0.072** out of +1 into +2 (+0.039600), +3 (+0.021600), +4 (+0.010800) — up sharply from last run's 0.056. Raised because the **size of a real death batch has now been measured**: +314 deaths, 5.85 % of the national cumulative, 9.14 % of Ituri's, and **1.21× a whole week's national death flow**, identified in one exercise and then withdrawn within 24 hours. A pipeline that moves death records in blocks of that size does not deliver a cohort's deaths smoothly. The community-death share rising, Ituri's swab coverage falling, Tshopo's channel failing and the NK postponed-burial queue growing all point the same way.

**Beyond-+4 anchor.** The harmonisation also calibrates the very-late tail directly: **314 / 3 750 = 8.37 %** of Ituri's eventually-reported deaths surfaced in a single retrospective batch spanning ~24 weeks of occurrence, i.e. almost all of it more than four weeks after death. Nationally that is 314/5 372 = 5.85 % if no other province holds a comparable backlog and ≈8.4 % if they do. The model's **0.0918** sits just above that range, which I keep because the harmonisation is a *lower* bound (it counts one identified batch only, and Tshopo's and South Kivu's failures this week are not in it). By contrast the exercise moved **no cases**, which is why the case beyond-+4 tail stays at **0.0449**.

**Deaths (DRC): w = (0.090, 0.328, 0.289, 0.134, 0.068), beyond +4 = 0.092**
(unrounded 0.0903782, 0.3275839, 0.2887630, 0.1339395, 0.0675825, 0.0917529; Σ = 1.0000000 ✔ — 0.0903782+0.3275839 = 0.4179621; +0.2887630 = 0.7067251; +0.1339395 = 0.8406646; +0.0675825 = 0.9082471; +0.0917529 = 1.0000000)

### 4.3 Mapping the PMF to the reported quantities (medians)

`unreported_this_week = 1 − w0`; `late_report_+k = w_k`; `still_unreported_+k = 1 − Σ_{j≤k} w_j`; and identically `still_+4 = tail`.

**DRC cases:** 1 − 0.1559074 = **0.844**; late +1 **0.418**, +2 **0.239**, +3 **0.093**, +4 **0.048**; still +1 = 0.8440926 − 0.4184458 = **0.426**, +2 = 0.4256468 − 0.2391727 = **0.186**, +3 = 0.1864741 − 0.0934069 = **0.093**, +4 = 0.0930672 − 0.0481850 = **0.045**.
*Cross-check:* 0.418 + 0.239 + 0.093 + 0.048 + 0.045 = 0.843 against `unreported` 0.844 — a **0.001 rounding gap**. On the unrounded values 0.4184458 + 0.2391727 + 0.0934069 + 0.0481850 + 0.0448822 = **0.8440926** = `unreported` exactly ✔. Still chain 0.844 → 0.426 → 0.186 → 0.093 → 0.045, non-increasing ✔.

**DRC deaths:** 1 − 0.0903782 = **0.910**; late +1 **0.328**, +2 **0.289**, +3 **0.134**, +4 **0.068**; still +1 = 0.9096218 − 0.3275839 = **0.582**, +2 = 0.5820379 − 0.2887630 = **0.293**, +3 = 0.2932749 − 0.1339395 = **0.159**, +4 = 0.1593354 − 0.0675825 = **0.092**.
*Cross-check:* 0.328 + 0.289 + 0.134 + 0.068 + 0.092 = 0.911 against 0.910 — a 0.001 rounding gap; exact on the unrounded values (0.3275839+0.2887630+0.1339395+0.0675825+0.0917529 = 0.9096218) ✔. Still chain 0.910 → 0.582 → 0.293 → 0.159 → 0.092, non-increasing ✔.

### 4.4 Interval construction and the dependence assumed

Two latent factors, assumed independent of each other.

**Factor S — pipeline speed.** Five internally coherent scenarios, each a valid PMF summing to 1, placed at the 5th / 25th / 50th / 75th / 95th percentiles. Their spread is set by the range of onset→report medians the in-repo evidence permits: at the fast end Uganda's measured 6-day interval and Kenya's 2-day confirmation (both urban, high-attention single-case detections); at the slow end **Abuja's 13-day onset→laboratory-confirmation interval in a well-resourced urban setting**, the outbreak-origin back-calculation (16 d to alert, 25 d to laboratory confirmation), the 33-day weekly-report backfill of report 13 and the continued absence of reports 16, 20, 22 and 24. Scenario PMFs are obtained by interpolating the prior run's scenario ladder in median-delay space and applying this run's lump shift.

**The bands are about 5 % narrower than last run** for one specific, mechanical reason: last run's Sunday projection method was **validated** (§6, item 1) — the Sunday-share method projected Sunday 25 October at ≈100 cases against an actual 96, and the deaths projection was exact — so the two defensible methods now differ by 20 cases (≈4 % of the week) rather than 40 (≈8 %). Case `unreported` 90 % width 0.183 → **0.174**. The death band is narrowed by only ≈2 % (0.145 → **0.142**) because the harmonisation introduces a genuine new uncertainty about the whole level of death ascertainment.

Scenario medians: prior deviations from its median (cases −2.25, −1.25, 0, +1.45, +3.55 d) narrowed 5 % to −2.14, −1.19, 0, +1.38, +3.37 and recentred on 7.67 → **5.53, 6.48, 7.67, 9.05, 11.04 d**. Deaths: prior deviations (−2.92, −1.52, 0, +1.68, +3.98) narrowed 2 % to −2.86, −1.49, 0, +1.65, +3.90 and recentred on 9.99 → **7.13, 8.50, 9.99, 11.64, 13.89 d**.

| Scenario (cases) | median delay | w0 | w+1 | w+2 | w+3 | w+4 | tail |
|---|---|---|---|---|---|---|---|
| fast (5th) | ≈ 5.53 d | 0.255 | 0.455 | 0.172 | 0.064 | 0.030 | 0.024 |
| fast-50 (25th) | ≈ 6.48 d | 0.210 | 0.443 | 0.200 | 0.076 | 0.038 | 0.033 |
| median | 7.67 d | 0.156 | 0.418 | 0.239 | 0.093 | 0.048 | 0.045 |
| slow-50 (75th) | ≈ 9.05 d | 0.124 | 0.384 | 0.258 | 0.113 | 0.060 | 0.061 |
| slow (95th) | ≈ 11.04 d | 0.081 | 0.332 | 0.283 | 0.136 | 0.077 | 0.091 |

| Scenario (deaths) | median delay | w0 | w+1 | w+2 | w+3 | w+4 | tail |
|---|---|---|---|---|---|---|---|
| fast (5th) | ≈ 7.13 d | 0.184 | 0.406 | 0.208 | 0.093 | 0.049 | 0.060 |
| fast-50 (25th) | ≈ 8.50 d | 0.137 | 0.376 | 0.243 | 0.112 | 0.058 | 0.074 |
| median | 9.99 d | 0.090 | 0.328 | 0.289 | 0.134 | 0.068 | 0.092 |
| slow-50 (75th) | ≈ 11.64 d | 0.073 | 0.282 | 0.291 | 0.147 | 0.081 | 0.126 |
| slow (95th) | ≈ 13.89 d | 0.042 | 0.230 | 0.294 | 0.167 | 0.095 | 0.172 |

Each row sums to 1.000, verified by hand (cases slow: 0.081+0.332 = 0.413; +0.283 = 0.696; +0.136 = 0.832; +0.077 = 0.909; +0.091 = 1.000 ✔. deaths fast: 0.184+0.406 = 0.590; +0.208 = 0.798; +0.093 = 0.891; +0.049 = 0.940; +0.060 = 1.000 ✔. deaths slow-50: 0.073+0.282 = 0.355; +0.291 = 0.646; +0.147 = 0.793; +0.081 = 0.874; +0.126 = 1.000 ✔).
Along S, `unreported_this_week` and every `still_unreported_+k` move **together and monotonically**, which is what guarantees `still_unreported` is non-increasing in k **at every quantile column**. Along S, `late_report_+1` moves in the **opposite** direction to `late_report_+2..+4`.

Derived S-ladder values (cases): `unreported` 0.745 / 0.790 / 0.844 / 0.876 / 0.919; `still_+1` 0.290 / 0.347 / 0.426 / 0.492 / 0.587; `still_+2` 0.118 / 0.147 / 0.186 / 0.234 / 0.304; `still_+3` 0.054 / 0.071 / 0.093 / 0.121 / 0.168; `still_+4` 0.024 / 0.033 / 0.045 / 0.061 / 0.091.
(The `unreported` ladder is built from the prior's own median-to-headline slopes: 0.0470/d below 6.3 d, 0.0456/d from 6.3 to 7.55 d, 0.0234/d from 7.55 to 9.0 d, 0.0214/d above. Worked: 0.8441 − 1.19 × 0.0456 = 0.7898 → 0.790; 0.7898 − 0.95 × 0.0470 = 0.7452 → 0.745; 0.8441 + 1.38 × 0.0234 = 0.8764 → 0.876; 0.8764 + 1.99 × 0.0214 = 0.9190 → 0.919.)
(deaths): `unreported` 0.816 / 0.863 / 0.910 / 0.927 / 0.958; `still_+1` 0.410 / 0.487 / 0.582 / 0.645 / 0.728; `still_+2` 0.202 / 0.244 / 0.293 / 0.354 / 0.434; `still_+3` 0.109 / 0.132 / 0.159 / 0.207 / 0.267; `still_+4` 0.060 / 0.074 / 0.092 / 0.126 / 0.172.
(Death slopes from the prior: 0.0343/d below 8.1 d, 0.0316/d from 8.1 to 9.62 d, 0.0107/d from 9.62 to 11.3 d, 0.0135/d above. Worked: 0.9096 − 1.49 × 0.0316 = 0.8625 → 0.863; 0.8625 − 1.37 × 0.0343 = 0.8155 → 0.816; 0.9096 + 1.65 × 0.0107 = 0.9273 → 0.927; 0.9273 + 2.25 × 0.0135 = 0.9577 → 0.958.)

**Factor L — lump timing.** The timing of a retrospective reconciliation event. L shifts δ of mass between +1 and (+2, +3, +4) in the proportions (0.55, 0.30, 0.15), **leaving w0 and the tail unchanged**, with **δ = ±0.076 for cases and ±0.110 for deaths** at its 12.5th/87.5th points (probability 0.25 / 0.50 / 0.25 on L−/L0/L+), against ±0.072 / ±0.082 last run.
*The death half-range is raised by a third* because the repository now contains a **measured** batch — +314 deaths, 1.21× a whole week's national death flow — that was applied and then withdrawn within 24 hours, so its arrival week is genuinely unknown within and beyond the +1..+4 window. *The case half-range is raised only slightly* because the same exercise moved no cases.
Var(L) = 2 × 0.25 × δ² = 0.5δ², so σ_L = δ√0.5: **cases 0.0537396, deaths 0.0777810**. Because L leaves w0 and the tail untouched, it does **not** affect `unreported_this_week` or `still_unreported_+4`. On `still_+k` the L-induced shift is δ (k = 1), 0.45δ (k = 2), 0.15δ (k = 3), 0 (k = 4); on `late_+k` it is δ, 0.55δ, 0.30δ, 0.15δ.

**Assembly.**
* `unreported_this_week` and `still_unreported_+4`: read straight off the S ladder, interpolated between the five anchors **linearly in the standard-normal quantile z** (z = −1.645, −1.282, −1.036, −0.842, −0.674, −0.524, −0.385, −0.253, −0.126, 0, …, +1.645).
* `still_unreported_+1/+2/+3`: the same S ladder, with deviations from the median scaled by the S⊕L variance inflation √(1 + σ²_{L,eff}/σ²_S) — **cases 1.16378, 1.08764, 1.02670**; **deaths 1.28357, 1.11641, 1.02909**.
 (Worked: cases +1, σ_S = (0.587 − 0.290)/3.29 = 0.297/3.29 = 0.0902736; σ_L = 0.0537396; ratio = √(1 + 0.595300²) = √1.354382 = **1.16378**. Deaths +1, σ_S = (0.728 − 0.410)/3.29 = 0.0966565; σ_L = 0.0777810; ratio = √(1 + 0.804715²) = √1.647566 = **1.28357**.)
* `late_report_+k`: **marginal** quantiles, median ± z·σ with σ = √(σ²_S + σ²_{L,eff}).
 (Cases +1: σ_S = (0.455 − 0.332)/3.29 = 0.0373860, σ_{L,eff} = 0.0537396, σ = √(0.00139771 + 0.00288794) = **0.0654649**; +2: 0.0337386 ⊕ 0.0295568 = **0.0448541**; +3: 0.0218845 ⊕ 0.0161219 = **0.0271819**; +4: 0.0142857 ⊕ 0.0080609 = **0.0164030**. Deaths +1: 0.0534954 ⊕ 0.0777810 = **0.0944015**; +2: 0.0261398 ⊕ 0.0427796 = **0.0501336**; +3: 0.0224924 ⊕ 0.0233343 = **0.0324099**; +4: 0.0139818 ⊕ 0.0116672 = **0.0182102**.)

*Worked examples of single CSV cells, so the reader can reproduce any of them.*
**Cases `unreported_this_week`, `lo80`** (10th percentile, z = −1.282): the S anchors at z = −1.645 and z = −0.674 are 0.745 and 0.790, slope = 0.045/0.971 = 0.0463440 per unit z; value = 0.745 + (1.645 − 1.282) × 0.0463440 = 0.745 + 0.016823 = **0.762**.
**Cases `still_unreported_+1`, `hi30`** (65th percentile, z = +0.385): the inflated anchor at z = +0.674 is 0.4256468 + 1.16378 × (0.492 − 0.4256468) = 0.4256468 + 0.0772204 = 0.5028672, slope = 0.0772204/0.674 = 0.1145703; value = 0.4256468 + 0.385 × 0.1145703 = 0.4256468 + 0.044110 = **0.470**.
**Deaths `late_report_+3`, `hi50`** (75th percentile, z = +0.674): 0.1339395 + 0.674 × 0.0324099 = 0.1339395 + 0.021844 = **0.156**.
**Deaths `still_unreported_+4`, `lo50`** (25th percentile, z = −0.674): read straight off the S ladder = **0.074**.
**Deaths `unreported_this_week`, `lo10`** (45th percentile, z = −0.126): the anchors at z = −0.674 and z = 0 are 0.863 and 0.9096218, slope = 0.0466218/0.674 = 0.0691718; value = 0.863 + (0.674 − 0.126) × 0.0691718 = 0.863 + 0.037906 = **0.901**.

**Stated dependence.** Within a metric, `unreported` and all `still` rows are perfectly rank-correlated through S; `late_+1` is negatively rank-correlated with them through S and positively through L; `late_+2..+4` are positively correlated with the `still` rows through S. The `late_report` rows are therefore **marginals of the joint, not a single scenario read**, which is why the identity holds only approximately across quantile columns (and why the symmetric-normal treatment of the `late` marginals approximates a mildly skewed true marginal). The two metrics are assumed strongly but not perfectly dependent — they share a front end but differ in the post-mortem lane, and this run's harmonisation evidence applies to only one of them; each metric's rows are internally coherent.

---

## 5. Implied counts (context only, not the deliverable)

Horizon 0 covers the full cohort week, so the PMF `w` is also the full-week report-week weight set. With a geometric occurrence-week trajectory E_v = E_44·g^(v−44), the report-date increment in week 44 equals E_44·Σ_k w_k g^(−k).

* **Cases.** Σ w_k g^(−k) = 0.156 + 0.418/g + 0.239/g² + 0.093/g³ + 0.048/g⁴ = **1.028** at g = 0.95, **0.954** at g = 1.00, **0.891** at g = 1.05. Against the projected week-44 report-date flow of ≈ 509 (§2.1): E_44 ≈ **495** (g = 0.95), **534** (g = 1.00), **571** (g = 1.05). The case report-date flow is flat (508 → ≈509), so **E_44 ≈ 495–570, centre ≈ 534**.
 In hand by 1 November ≈ 0.156 × 534 ≈ **83**; late arrivals ≈ **+1 223, +2 128, +3 50, +4 26** (Σ ≈ 427), with ≈ **24** after +4. (83 + 223 + 128 + 50 + 26 + 24 = 534 ✔)
* **Deaths.** Σ w_k g^(−k) = 0.090 + 0.328/g + 0.289/g² + 0.134/g³ + 0.068/g⁴ = **0.995** at g = 0.95, **0.909** at g = 1.00, **1.079** at g = 0.909. Against the projected ≈ 259: E_44 ≈ **285** (g = 1.00), **260** (g = 0.95), **240** (g = 0.909). The death flow fell 9 % week on week, so **E_44 ≈ 240–290, centre ≈ 260**.
 In hand ≈ 0.090 × 260 = **23**; late ≈ **+1 85, +2 75, +3 35, +4 18** (Σ ≈ 213), with ≈ **24** after +4. (23 + 85 + 75 + 35 + 18 + 24 = 260 ✔)
* **Reconciliation check — last run's main internal-consistency problem has resolved.** The implied cohort ratio 260/534 = **48.7 %** now sits almost exactly on the reported cumulative case fatality **5 103/10 467 = 48.75 %** (SitRep N°170), against last run's badly discrepant 61.6 % versus 48.6 %. The week-44 report-date ratio is 216/407 = 53.1 %, between the two. This vindicates last run's reading (b) — that a material share of week 43's reported deaths belonged to earlier occurrence weeks — and it is an independent check that the death PMF used here, with its long right tail, is the shape that makes the cohort reconcile.
* **Caveat.** Σ w_k g^(−k) is sensitive to g, the two lanes have different g, the Sunday projection carries ±4 % on cases, and the sum ignores inflow from occurrence weeks older than −4 (which this run's harmonisation shows can be large on the death side). **Treat all counts as order-of-magnitude; the deliverable is the fractions.**

---

## 6. Calibration against the 2026-10-27 prior, and what changed

No `prior_forecasts/` mount this run. `reasoning/2026-10-27_future-underreporting.md` and `forecasts/future_underreporting/2026-10-27.csv` are the operative prior.

| | prior (week 43, anchor 24 Oct, 6 of 7 days) | this run (week 44, anchor 31 Oct, 6 of 7 days) |
|---|---|---|
| anchor share of the cohort week | 6 of 7 days; Sunday 25 Oct projected | 6 of 7 days; **Sunday 1 Nov projected** |
| cases w0 (conditional) | 0.163 | **0.156** |
| deaths w0 | 0.107 | **0.090** |
| cases `unreported_this_week` | 0.837 | **0.844** |
| deaths `unreported_this_week` | 0.893 | **0.910** |
| cases `still_+4` | 0.044 | **0.045** |
| deaths `still_+4` | 0.089 | **0.092** |
| case delay median | 7.55 d | **7.67 d** |
| death delay median | 9.62 d | **9.99 d** |
| deaths : cases identified-batch ratio | 1.541 | **3.853** (1.522 excluding the harmonisation) |
| lump shift, cases / deaths | 0.052 / 0.056 | **0.055 / 0.072** |
| L half-range, cases / deaths | ±0.072 / ±0.082 | **±0.076 / ±0.110** |
| 90 % width, cases `unreported` | 0.183 | **0.174** |
| 90 % width, deaths `unreported` | 0.145 | **0.142** |

**What the prior got right, now observable.**
1. **The Sunday projection, done the prior's preferred way, was good — and the blend was not.** The prior projected week 43 at ≈485 cases (range 470–515) and ≈285 deaths (range 275–295). Observed: **508 cases and 285 deaths**. The **deaths projection was exact**; the case projection was 4.5 % low, and the whole of the miss came from blending the Sunday-share method (which gave Sunday ≈100 against an actual 96, and a week of ≈512 against 508) down toward the Mon–Fri method (which gave Sunday ≈60). *Change:* the Sunday-share method is weighted **0.75** this run (§2.1), and the band widening the prior applied for projection uncertainty is **reversed by 5 %**.
2. **"The missing Sunday is delay, not loss" holds for a tenth time** — Sunday 25 October arrived at 10 060 / 4 887 and its sitrep was ingested at `date_report 2026-10-26`, i.e. D+1 like every other day.
3. **The prior's reading that week 43's death jump was partly retrospective attribution was right.** It flagged the implied cohort case fatality of 61.6 % against a reported 48.6 % as "this run's main internal-consistency problem" and said reading (b) — retrospective attribution — was the more likely. The week-44 death flow fell back 9.6 % and the implied cohort ratio now lands at 48.7 % against 48.75 % (§5). **Reading kept and strengthened.**
4. **The prior's refusal to squeeze the beyond-+4 death tail toward zero is emphatically vindicated.** It held deaths `still_+4` at 0.089 on stage-based inference alone. The 29 October harmonisation now measures a comparable quantity directly: **314/3 750 = 8.37 %** of Ituri's eventually-reported deaths surfaced in one retrospective batch. **Rule kept**, and the tail is raised only marginally to 0.092.
5. **The "pair throughput with positivity" rule earns its place again**, flagging week 44 as a **narrowing** net (−14.0 % throughput at +1.55 points positivity) where week 43 was strongly widening — and it caught the specimen-queue reversal (0.980 → 0.821) that the headline front-end improvements would have masked.
6. **The hit-rate rule for reporting lanes was right not to over-react in either direction.** Last run the WHO weekly lane returned and was scored an accelerant; this run it has lapsed again and is charged only +0.03 d on a 10-of-14 hit rate rather than re-scored in full.

**What the prior got wrong or over-read, and what I changed.**
7. **The prior said "the harmonisation lump is ninety-four days overdue" and then argued itself out of it**, concluding from a −10/−1 movement that "reconciliation is happening continuously in small amounts rather than accumulating" and raising the lump shift only from 0.048/0.052 to 0.052/0.056. **Five days later a +314-death harmonisation landed.** *Change:* the death lump shift is raised 0.056 → **0.072** and the death L half-range ±0.082 → **±0.110**; §3.1 now carries the +314 in the numerator and reports the 1.52–3.85 sensitivity band on the deaths:cases ratio; and the "continuous small reconciliation" reading is retired for the death lane while being **kept for the case lane**, where the exercise moved nothing and the only movement was +3.
8. **The prior treated the deaths-vs-cases backfill asymmetry as an empirical regularity of modest size (~1.5×).** The harmonisation shows it is a *mechanism*: a province-wide reconciliation moved **314 deaths and zero cases**. *Change:* the two lanes' parameters now diverge much more than before — median gap 2.07 d → **2.32 d**, headline gap 0.056 → **0.066**, lump-shift gap 0.004 → **0.017**, L half-range gap 0.010 → **0.034**.
9. **The prior over-weighted the Ituri responder strike at +0.12 d, treating it as a new, named, surveillance-specific stoppage.** Week 44's measured front end shows no collapse — verification 98.5 %, investigation 94.8 %, alerts +6.5 %, contacts +1.2 points on a 12 % bigger denominator — even though the dispute widened. *Change:* charged as an increment at **+0.06 d**, and the whole contextual block is kept to +0.20 d against a measured-stage net of −0.08 d, with the sensitivity stated in §4.1(v).
10. **The prior assumed the NK alert backlog (972 carried over) would persist.** It cleared. *Change:* verification flips from +0.07 d to **−0.07 d**.
11. **The prior did not use the Abuja onset→confirmation interval.** It is in the repository (`context_summary.json` L39867: onset 7 October, confirmation 20 October = 13 days, with WHO itself calling the interval prolonged) and is the best-documented slow bracket available. *Change:* added to the §4.4 slow-end bracket set.
12. **New this run and not anticipated by any prior: a cumulative figure that moved and then moved back.** No previous run had to handle a sitrep whose cumulative was revised upward and then reverted within 24 hours. *Change:* §1.1 note 2 reconciles both days from two independent files, §3.1 states the judgement call on whether to count it, and the uncertainty is carried in the L factor rather than the median, which is why the death `late` bands are the widest this project has produced (90 % width on `late_+1` = 0.311 against 0.256 last run).

**Net effect.** Both lanes are slower again — cases 7.55 → **7.67 d** (headline 0.837 → **0.844**) and deaths 9.62 → **9.99 d** (headline 0.893 → **0.910**). The bands narrow about 5 % on cases and 2 % on deaths because the Sunday projection is better grounded. The gap between the metrics widens for a second consecutive run, now on a measured mechanism rather than an inferred one.

---

## 7. Uncertainties

* **No empirical delay distribution exists anywhere in the repo.** The 7.67-day case median and 9.99-day death median are inferred from pipeline stages plus four single-case intervals (Kenya 2 days, Uganda 6 days, Abuja 13 days, the outbreak-origin back-calculation 16–25 days), none of which is a rural Congolese occurrence week. Onset dates were missing for **20.9 %** of DRC confirmed cases at the last published count (**3 August**, now thirteen weeks stale), and nothing lets me test the uniform-onset-within-week assumption. If onsets skew late in the week, w0 falls and `unreported_this_week` rises.
* **The harmonisation's arrival week is unknown, and it is the dominant uncertainty on the death rows.** The repository shows +314 deaths applied on 30 October and absent on 31 October, with no retraction or restatement plan. If it lands inside the +1..+4 window it will move `late_+k` by several points without changing `unreported_this_week` or `still_+4`; if it lands later, or is silently absorbed into daily increments over months, the beyond-+4 share is larger than 0.092. This is exactly the L factor, and it is why the death `late` bands are wide.
* **Its occurrence-week distribution is unknown.** 314 deaths spread over ~24 weeks of Ituri's epidemic is ~13 per week on average, but the repository gives no breakdown. If the backlog is concentrated in recent weeks, the cohort's own `still_+4` is higher than modelled; if it is concentrated in May–July, lower.
* **The death lane's +0.39 d is the least robust number in this file.** Dropping both harmonisation terms and the five shared contextual terms gives +0.07 d and a death headline near **0.896**; keeping only measured stage terms gives +0.02 d and ≈**0.894**.
* **One of the cohort week's seven reporting days is a projection.** The Sunday-share method gives 504 cases and the Mon–Fri method 524 — a 4 % spread. This is the reason the bands are 5 % narrower than last run; it does not bias the central fractions, which come from the delay CDF.
* **The slowing terms are mostly unmeasured.** The pay dispute contributes +0.06 d, treatment-centre closures +0.03 d and the reactive-detection characterisation +0.03 d, and the repository gives dates and stated scope but **no measurement** of how many surveillance teams stopped, in which health areas, or for how long. Tshopo's burial-decree failure and the prevalence of families withholding bodies cannot be sized either.
* **Confounders act in both directions.** A 26-laboratory network at >5 000 samples/day running at ≈8.8 % utilisation can absorb a large catch-up quickly, and will **simultaneously accelerate catch-up and surface older backlog**, so late reports at +1/+2 will mix true week-44 cases with pre-week-44 cases; the fractions here are conditional on occurrence week and would be biased *low* on `late_+1` if a large share of the +1 inflow belongs to earlier weeks. Pulling the other way: the specimen queue (0.821 specimens per validated suspect), the NK postponed-burial queue concentrating at Beni, Tshopo's failed post-mortem channel, two unsampled cross-border bodies in South Kivu, Damas unresumed for an eighth week, and the closure of Elikya removing part of the intra-CTE attribution lane that has been the fastest part of the death pipeline.
* **Geography: the reporting footprint thinned.** Point-of-entry completeness fell from 94 % to 85–88 %; South Kivu sat at 56 % all week and was absent from the alert and contact tables on 26–27 October; three Zongo REGIDESO detections are explicitly outside the national monitoring table; Haut-Uélé lost 3 of 12 control points to connectivity on 29 October and its case-management data did not reach the national report. Occurrences in zones with no channel enter the national count only as reporting matures, possibly after +4.
* **Distinct from permanent undercount.** `still_unreported_+4` (cases **0.045**, deaths **0.092**) is the share of the **eventually-reported** cohort arriving *after* four weeks — very late reports, **not** never-reported cases. The detection-multiplier material in the repository (the 26 October anonymous-doctor three- to four-fold claim, which the magazine itself flags as unverified, and the "confirmed cases are only about a third of all cases" attribution) belongs to the separate underreporting task and is **not** used to set any number in this file. The 29 October harmonisation *is* used here, because its 314 deaths were reported — late — rather than never.

---

## 8. Self-check

* Every fraction in `forecasts/future_underreporting/2026-11-03.csv` lies strictly in (0, 1); no 0.000 or 1.000 appears. Minimum **0.021** (cases `late_report_+4` lo90), maximum **0.958** (deaths `unreported_this_week` hi90).
* **18 rows + header**; 9 rows per metric (1 + 4 + 4); `country` = `DRC` on every row; header matches the specification exactly, in the order `lo90,lo80,lo70,lo60,lo50,lo40,lo30,lo20,lo10,median,hi10,hi20,hi30,hi40,hi50,hi60,hi70,hi80,hi90`; all fractions to 3 decimal places.
* `forecast_date` = 2026-11-03, `anchor_date` = 2026-10-31, `current_week_ending` = 2026-11-01 on every row.
* `horizon` = `0` on every `unreported_this_week` row and `+1`..`+4` on every other row; `horizon_week_ending` = 2026-11-01 at horizon 0 and 2026-11-08 / 2026-11-15 / 2026-11-22 / 2026-11-29 at +1..+4, matching `current_week_ending` + 7k.
* Median coherence, cases: 0.418 + 0.239 + 0.093 + 0.048 + 0.045 = 0.843 against `unreported` 0.844 — a 0.001 rounding gap, exact on the unrounded values (§4.3). Still chain 0.844 → 0.426 → 0.186 → 0.093 → 0.045 ✔, non-increasing ✔.
* Median coherence, deaths: 0.328 + 0.289 + 0.134 + 0.068 + 0.092 = 0.911 against 0.910 — a 0.001 rounding gap, exact on the unrounded values. Still chain 0.910 → 0.582 → 0.293 → 0.159 → 0.092 ✔, non-increasing ✔.
* `still_unreported` is non-increasing in k and ≤ `unreported_this_week` **at every one of the 19 quantile columns** for both metrics — verified column by column. Cases lo90: 0.745 > 0.268 > 0.112 > 0.053 > 0.024 ✔; cases lo20: 0.824 > 0.391 > 0.170 > 0.085 > 0.040 ✔; cases median: 0.844 > 0.426 > 0.186 > 0.093 > 0.045 ✔; cases hi50: 0.876 > 0.503 > 0.238 > 0.122 > 0.061 ✔; cases hi80: 0.903 > 0.572 > 0.286 > 0.152 > 0.080 ✔; cases hi90: 0.919 > 0.613 > 0.314 > 0.170 > 0.091 ✔; deaths lo90: 0.816 > 0.361 > 0.191 > 0.108 > 0.060 ✔; deaths lo50: 0.863 > 0.460 > 0.238 > 0.131 > 0.074 ✔; deaths lo20: 0.892 > 0.536 > 0.273 > 0.149 > 0.085 ✔; deaths median: 0.910 > 0.582 > 0.293 > 0.159 > 0.092 ✔; deaths hi50: 0.927 > 0.663 > 0.361 > 0.208 > 0.126 ✔; deaths hi80: 0.946 > 0.730 > 0.417 > 0.247 > 0.155 ✔; deaths hi90: 0.958 > 0.769 > 0.450 > 0.270 > 0.172 ✔. This holds by construction because those bands are read off internally coherent S scenarios with only a monotone variance inflation applied.
* Ordering `lo90 ≤ lo80 ≤ … ≤ lo10 ≤ median ≤ hi10 ≤ … ≤ hi90` holds on all 18 rows — verified row by row.
* Every figure above traces to a file read in this run and listed in §1; every current-outbreak quantity (daily and weekly increments, weekday shares, the harmonisation magnitude and the cumulative totals on either side of it, alert / verification / validation / investigation / transfer volumes, sample counts and positivity, contact-follow-up rates, burial, swab and swab-failure counts, postponed-burial queues, community-alert notification rates, point-of-entry volumes and reporting-completeness rates, report-history dates, laboratory-network size and capacity) is quoted with its source file and, where the file is a single long line, the line number.
* All arithmetic was done by hand; **no script was written or run**, and no code was executed to produce any forecast value or intermediate quantity.
* Safety boundary respected: only population-level surveillance aggregates were used; no laboratory, specimen-handling, diagnostic, clinical, dosing or experimental-protocol detail is retrieved, restated, transformed or inferred anywhere in this file.
