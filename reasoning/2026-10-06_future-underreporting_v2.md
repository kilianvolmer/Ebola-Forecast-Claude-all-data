# Reporting-delay / backfill nowcast — 2026 Bundibugyo (BDBV) outbreak, DR Congo

**forecast_date:** 2026-10-06 (pipeline runtime contract)
**Information cutoff:** everything committed in this repository at `/home/user/Ebola-Forecast-Claude-all-data` as of 2026-10-06. No web access, no shell, no scripts: every number below was computed by hand.
**current reporting week (cohort assessed):** ISO/epi **week 40 = Mon 2026-09-28 → Sun 2026-10-04**, so `current_week_ending = 2026-10-04`.
**anchor_date:** **2026-10-02** — the latest date on or before the cutoff on which the DRC series reports cumulative confirmed cases or deaths. `anchor` = **8 442 cumulative confirmed cases / 4 080 cumulative confirmed deaths** (INSP SitRep **N°141**, reporting day 2 October 2026).
**Horizons:** +1 = 2026-10-11, +2 = 2026-10-18, +3 = 2026-10-25, +4 = 2026-11-01 (= `current_week_ending` + 7k).
**Country:** DRC only. Uganda enters only through the separate spillover forecast.

**Week arithmetic (re-derived by hand).** 2026-01-01 is a Thursday (2025-01-01 was a Wednesday and 2025 has 365 days). Day-of-year for 6 October 2026 = 31+28+31+30+31+30+31+31+30 (= 273, through 30 September) + 6 = **279**; (279 − 1) mod 7 = 278 − 273 = 5, so 2026-10-06 is Thursday + 5 = **Tuesday**. The latest Sunday on or before it is **2026-10-04**. Week 39 opened Mon 2026-09-21 (re-derived last run), so week 40 = **Mon 2026-09-28 → Sun 2026-10-04** ✔. Horizon dates: 10-04 + 7 = **10-11**; + 14 = **10-18**; + 21 = **10-25**; + 28 = **11-01** (October has 31 days, so 10-25 + 7 = 11-01) ✔.

**Safety boundary.** Everything below is population-level surveillance aggregation: daily and weekly case and death counts, alert and validation volumes, numbers of samples analysed and positivity percentages, burial-alert and swab-coverage counts, contact-follow-up percentages, point-of-entry screening percentages, laboratory-network size and aggregate daily capacity, and report-publication dates. Where a repository source mixed these with operational biological, laboratory-method, specimen-handling or clinical-treatment detail, only the high-level epidemiological aggregate was taken and the operational portions were ignored; no such detail is reconstructed, restated or inferred anywhere in this file.

---

## 0. The one convention change this run — read before comparing with the prior

The prior runs (through `forecasts/future_underreporting/2026-09-29.csv`) cut **horizon 0 at the anchor date**, not at `current_week_ending`. With a Saturday anchor and a Sunday week-end that gave a "6 of 7 days" horizon-0 window, and the prior file explicitly flagged this as "the single most important caveat" and told the reader to compare runs "only after adjusting for anchor geometry".

**This run cuts horizon 0 at `current_week_ending` = 2026-10-04, i.e. the full 7 of 7 days.** Two reasons:

1. **The specification says so.** "`unreported_this_week` (horizon `0`) — the fraction not yet reported by `current_week_ending`", and "`current_week_ending` = the latest Sunday on or before `forecast_date` (**the week may extend past `anchor_date`**)". The parenthetical is explicit that the anchor and the week-end are allowed to differ and that the week-end governs.
2. **Only this makes the horizons tile.** Horizon +1 is defined as the week ending `current_week_ending` + 7. If horizon 0 stopped at the anchor (2 October), the +1 "week" would span 9 days and the weights would not be a partition of the delay distribution. The identity `unreported_this_week = Σ_k late_+k + still_+4` would then be an identity over mismatched windows.

This matters a great deal this run, because the anchor is **Friday 2 October**, two days short of the week-end, not one. On the prior's anchor-based convention the case figure would read **0.925** and the death figure **0.949** (§4.3); on the specification's convention they read **0.822** and **0.873**. The price of the correct convention is that the reporting days of **Saturday 3 and Sunday 4 October are projected, not observed** — see §2.1, where that projection is calibrated on six weeks of measured Mon–Fri shares.

For like-for-like comparison with the prior at a common 7-of-7 geometry: prior week 39 would have been **0.804 (cases) / 0.860 (deaths)**; this run is **0.822 / 0.873**. Both lanes are less complete on time than a week ago.

**The denominator is unchanged from last run:** the cohort's cases and deaths that will **eventually be reported as confirmed**. Cases and deaths never reported are excluded and belong to the separate underreporting task; the detection-multiplier material (Africa CDC "three times", WHO "two to four times") is **not** used to set any number here.

---

## 1. Sources actually read for this run

| File | What was used |
|---|---|
| `data/processed/DRC_numerical_data_daily.csv` | Daily national cumulative series **through 2026-10-02** (verified: last data row 135 = `DRC,2026-10-02,8442,4080,2213,,,846,`). Rows 80–135 read for the weekday-share calculation (weeks 34–40). **Row 130 (2026-09-27) is now present at 8 116 / 3 924, closing week 39.** |
| `data/processed/DRC_numerical_data_daily_metadata.json` | GitHub series `latest_date 2026-10-02` = 8 442 cases / 4 080 deaths / 2 213 recovered / 846 in isolation; `insp_fallback` keyed to **2026-10-01**, SitRep **N°141**, `post_url .../sitrep-n141-mve-bdbv-01-10-2026/`, `pdf_url .../SitRep_MVEBDB_141_02_10_2026.pdf`, `filename 2026-10-01_n141_INSP_report.pdf`, `missing_columns` = suspected cases / suspected deaths / under investigation; `insp_parser_preferred_overrides` unchanged (8 and 25 August) |
| `data/spread-summaries/spread_summary.json` | **L953 DRC country record** — SitRep **N°136–N°141** narratives for reporting days 27 September → 2 October with cumulative, 24-hour, provincial and community-vs-CTE death figures; **WHO external situation report 19 still the latest weekly item (data as of 20 September 2026)**; **L16–L944 `report_history`** (INSP files through `date_report 2026-10-03`; AfroWHO series ending at `2026-09-20_afro_who_reports.pdf`); L1906 Ituri; L2619 Mongbwalu; L3347 Rwampara; L4095 Bunia; L4907 Nyankunde; L5840 North Kivu; L6428 Butembo; L7066 Katwa; L7249 Goma; L9016/L9414 South Kivu |
| `data/context-summaries/context_summary.json` | **L5521** contact follow-up day by day 28 September → 2 October; **L4522** harmonisation / revision / unallocated-Ituri-deaths history (ends at **408 on 8 September**); **L16459** point-of-entry traveller volumes and screening 28 September → 2 October and the provinces transmitting no PoE data; **L18142** death-based ascertainment of validations and the community-death share, 30 September → 2 October; **L22729** health zones at ≥42 days (29 September); **L23513** North Kivu alert volumes and community-alert notification; **L24967** Haut-Uélé's total alert-reporting breakdown on 29 September; **L30364** the 30 September alert-verification collapse; **L17105** Nizi suspension for insecurity; **L8335** laboratory backlog history and the WHO laboratory-network/turnaround statements; **L10693** epidemic-curve onset-date coverage; **L13865** unswabbed-body causes; L622 health-worker infections; L13281 isolation occupancy; L18781 provincial case fatality; L19911 Ituri community-engagement completeness; L21259 national transmission narrative; L23213 psychosocial coverage |
| `data/npi-summaries/npi_summary.json` | **L823** alerts, 24-h verification, validation, investigation and transfers for reporting days **28 September → 2 October**; **L1835** national and provincial contact follow-up for the same five days; **L2693** Ituri safe-burial alerts, burials, swabs and carry-over, five days; **L3501** provincial laboratory throughput and positivity, five days; **L7391** point-of-entry functionality and screening; **L10021** Ituri community alerts and reporting completeness; **L13243** Ituri ring opening and decontamination; **L13846** North Kivu safe burials and swabs; **L15346** North Kivu community-alert notification; **L17570** risk-mitigation/security coverage incl. the 1 October Beni morgue incident; **L18300** Tshopo morgue swabs; **L19276** Haut-Uélé burials; **L20759** Bas-Uélé death alerts and swab resistance; L4597 treatment-centre capacity; L5720 isolation admissions/exits |
| `data/web_research/effectiveness_summary.json` | **L3534** the Damas (Djugu, Ituri) full response suspension from 13 September with resumption made conditional — **still no resumption recorded anywhere in the repo**; **L2055** the US CDC / PEPFAR technical-support end date of **30 September 2026**, "affecting laboratory capacity that had been important for outbreak detection"; L4730 the latest addition marker, **"added 29 September 2026"** |
| `data/web_research/other_findings_summary.json` | **L325** detection-multiplier record (read, **not used numerically** — it belongs to the underreporting task); **L1304** the same CDC/PEPFAR funding and support-end item |
| `data/web_research/acceptance_summary.json` | L1467, L3147, L3780, L3856 — all four newest items carry **"added 29 September 2026"** |
| `data/web_research/flexible_summary.json` | L3828 (FTS), L4251 (ACLED), L7031 and L8124 (Pathoplexus LAPIS, 851 sequences) — **all re-queried 29 September 2026**. Corroboration of pipeline length only; **not used to set any number** |
| `data/processed/README_bdbv2026_mobility_data.md` + `data/raw/bdbv2026_mobility_data/` | Manifest `checked_at 2026-07-27T00:18:32Z`, **unchanged for an eleventh run**; review date 2026-09-17. The snapshot carries **no reporting-timeliness signal** (its newest layer is an April 2026 relocation matrix) and is used only as background on why delay is long in border health zones. **Never used to quantify delay.** |
| `reasoning/2026-09-29_future-underreporting.md`, `forecasts/future_underreporting/2026-09-29.csv` | Prior companion (no `prior_forecasts/` mount this run); read as a prior, calibrated against in §6 and revised |

### Data-integrity notes that matter for the arithmetic

1. **The numerical and narrative layers agree exactly on every overlapping day.** CSV rows 2026-09-27 → 2026-10-02 are 8 116/3 924, 8 171/3 954, 8 224/3 982, 8 300/4 018, 8 376/4 042, 8 442/4 080; the N°136–N°141 narratives at `spread_summary.json` L953 give the identical cumulative pairs.
2. **One date-labelling disagreement, noted and resolved in favour of the series.** The metadata's `insp_fallback` carries `date: "2026-10-01"` and a `post_url` ending `01-10-2026` for SitRep N°141, but the same record's `pdf_url` is `SitRep_MVEBDB_141_02_10_2026.pdf`, the narrative at L953 says "N°141 for the reporting day of **2 October 2026**", and the processed series places 8 442/4 080 on **2026-10-02**. Per the task's rule that "the DRC series in `data/processed/` is the reference for all counts", **anchor_date = 2026-10-02**. The disagreement is recorded here rather than silently resolved.
3. **The series is not restated.** Rows 123–135 are strictly increasing on both metrics (cases 7 733 → 8 442, deaths 3 732 → 4 080); no prior-week revision appears anywhere in the cumulative layer. This is why §3.4 lists the absence of a revision history as a limitation rather than a measurement.
4. **Residual scraper gaps.** `national_cumulative_suspected_cases`, `national_cumulative_suspected_deaths` and `national_suspected_cases_under_investigation` are blank on all week-40 rows, matching the metadata `missing_columns`. Neither affects the confirmed-case or confirmed-death series used here.
5. **No INSP artefact exists in the repo for reporting days 3, 4 or 5 October.** `report_history` ends at `date_report 2026-10-03` (the N°141 file). See §2.3.

---

## 2. Truncation evidence

### 2.1 The anchor covers 5 of the cohort week's 7 days — measured, not assumed

The anchor (Friday 2 October) holds the week's **Mon–Fri** flow only. To state horizon 0 at `current_week_ending` I must project Saturday 3 and Sunday 4 October. The measured basis is the **Mon–Fri share of the completed week**, computed by hand from the processed series for the six completed weeks 34–39:

| Epi week | Dates | Week total cases | Mon–Fri cases | Mon–Fri share | Week total deaths | Mon–Fri deaths | Mon–Fri share |
|---|---|---|---|---|---|---|---|
| 34 | 17–23 Aug | 563 | 84+103+82+85+83 = **437** | 437/563 = **77.62 %** | 302 | 42+56+40+41+49 = **228** | 228/302 = **75.50 %** |
| 35 | 24–30 Aug | 516 | 72+57+81+69+82 = **361** | 361/516 = **69.96 %** | 270 | 35+29+42+38+38 = **182** | 182/270 = **67.41 %** |
| 36 | 31 Aug–6 Sep | 586 | 86+64+92+94+86 = **422** | 422/586 = **72.01 %** | 276 | 57+32+33+23+39 = **184** | 184/276 = **66.67 %** |
| 37 | 7–13 Sep | 572 | 71+86+99+80+91 = **427** | 427/572 = **74.65 %** | 284 | 41+43+39+49+39 = **211** | 211/284 = **74.30 %** |
| 38 | 14–20 Sep | 475 | 87+59+71+66+73 = **356** | 356/475 = **74.95 %** | 222 | 35+32+28+34+37 = **166** | 166/222 = **74.77 %** |
| 39 | 21–27 Sep | 383 | 40+47+70+56+43 = **256** | 256/383 = **66.84 %** | 192 | 27+20+20+34+19 = **120** | 120/192 = **62.50 %** |

Each row reconciles: e.g. week 39, 256 (Mon–Fri) + 78 (Sat 26 Sep) + 49 (Sun 27 Sep) = 383 = 8 116 − 7 733 ✓; deaths 120 + 49 + 23 = 192 = 3 924 − 3 732 ✓.

Means: **cases (77.62 + 69.96 + 72.01 + 74.65 + 74.95 + 66.84)/6 = 436.03/6 = 72.672 %**; **deaths (75.50 + 67.41 + 66.67 + 74.30 + 74.77 + 62.50)/6 = 421.15/6 = 70.192 %**.

**So the anchor holds ≈ 72.7 % of the cohort week's report-date case flow and ≈ 70.2 % of its death flow.** Last run a Saturday anchor held ≈ 87.8 % / 85.5 %. The right-truncation of the *observed* layer is materially deeper this run — about 15 points deeper on both metrics — purely because the anchor slipped a day.

**Sunday 27 September is now in the series** at **+49 cases / +23 deaths** (row 130: 8 116 / 3 924). That is the **sixth consecutive Sunday** shown to be delay rather than loss (23 Aug, 30 Aug, 6 Sep, 13 Sep, 20 Sep, 27 Sep). Sunday ratio to the preceding six-day mean: cases 49/[(383−49)/6] = 49/55.667 = **0.880**; deaths 23/[(192−23)/6] = 23/28.167 = **0.817**. Sunday share of the week: 49/383 = 12.79 % cases, 23/192 = 11.98 % deaths.

### 2.2 Week-40 day-by-day increments (the cohort week, 5 of 7 days observed)

SitReps N°137–N°141 (`spread_summary.json` L953), cross-checked against CSV rows 131–135:

| Reporting day | Cum. cases | Δ cases | Cum. deaths | Δ deaths | Community / CTE deaths | Provincial confirmations |
|---|---|---|---|---|---|---|
| Mon 28 Sep (N°137) | 8 171 | +55 | 3 954 | +30 | 17 / 13 | Ituri 36, NK 12, HU 5, Tshopo 2 |
| Tue 29 Sep (N°138) | 8 224 | +53 | 3 982 | +28 | 22 / 6 | Ituri 32, NK 17, HU 4 |
| Wed 30 Sep (N°139) | 8 300 | +76 | 4 018 | +36 | 28 / 8 | Ituri 43, NK 31, HU 2 |
| Thu 1 Oct (N°140) | 8 376 | +76 | 4 042 | +24 | 19 / 5 | Ituri 49, NK 23, HU 3, Tshopo 1 |
| Fri 2 Oct (N°141) | 8 442 | +66 | 4 080 | +38 | 22 / 16 | NK 33, Ituri 28, HU 3, Tshopo 2 |

Sums: 55+53+76+76+66 = **326** = 8 442 − 8 116 ✓. 30+28+36+24+38 = **156** = 4 080 − 3 924 ✓. Community + CTE reconciles every day (17+13=30, 22+6=28, 28+8=36, 19+5=24, 22+16=38 ✓; community 108, CTE 48, 108+48 = 156 ✓). Provincial confirmations sum exactly to the national daily figure on **all five days** (36+12+5+2 = 55 ✓; 32+17+4 = 53 ✓; 43+31+2 = 76 ✓; 49+23+3+1 = 76 ✓; 33+28+3+2 = 66 ✓).

**Level and projection.** Week-40 Mon–Fri mean = 326/5 = **65.2 cases/day** against week 39's Mon–Fri 256/5 = 51.2 — **+27.3 %**. Deaths 156/5 = **31.2/day** against 24.0 — **+30.0 %**. Applying the measured Mon–Fri shares: **projected full week 40 ≈ 326/0.72672 = 448.5 ≈ 449 cases** and **156/0.70192 = 222.3 ≈ 222 deaths**, i.e. **+17.2 %** on week 39's 383 cases and **+15.6 %** on its 192 deaths, with the projected Sat+Sun tail ≈ 123 cases / 66 deaths. *(This projection serves two purposes: it sets the implied-count context in §5, and — unlike previous runs — it is what justifies carrying the horizon-0 window through to Sunday 4 October.)*

*Calibration of the projection method.* Last run projected week 39 at **380 / 198** from a 6/7 anchor; the realised full week is **383 / 192** — errors of **−0.8 %** on cases and **+3.1 %** on deaths. Across six projections the method is roughly unbiased (cases −2.4 %, +2.8 %, −0.8 %, −0.8 %; deaths −6.2 %, +3.5 %, −0.5 %, +3.1 %). The two-day projection used this run is necessarily less precise than the one-day projection used before, and §4.4 widens the intervals for it.

### 2.3 Named week-40 items still missing or unreconciled

* **The daily layer itself slipped a day, and then stopped.** `report_history` ends at `date_report 2026-10-03`, carrying the N°141 file. Every preceding run had the anchor three days before the forecast date; this run it is **four**, and **no artefact exists for reporting days 3, 4 or 5 October**. That is not evidence that INSP failed to publish — six consecutive Sundays have been recovered — but it is a measured one-day lengthening of the ingest-to-publication pipeline inside the cohort week.
* **The weekly report layer has stalled completely.** The AfroWHO series in `report_history` ends at **`2026-09-20_afro_who_reports.pdf`**, and `spread_summary.json` still names **external situation report 19, data as of 20 September 2026**, as the latest weekly item. **Sixteen days have passed with no new weekly report**, and no item for the 27 September data date exists. Last run the equivalent weekly item for the preceding cohort week had arrived in sequence inside the +1 window, for the second consecutive week; that pattern has broken. Separately, **no AfroWHO item dated 2026-08-30 exists at all — 37 days after its data date** — even though report 17 quotes its cumulative totals; and the 2026-08-09 item entered the repository between the 09-06 and 09-13 items, i.e. a confirmed **33-day ≈ 4.7-week** backfill. These three facts set the lump shift in §4 and the floor on the beyond-+4 tail.
* **Alert verification collapsed on 30 September, inside the cohort week.** INSP records **2 688 alerts of which only 1 556 (57.9 %) were verified — "the lowest verification share of the series" — so that "more than a thousand alerts raised that day were left unverified"** (`context_summary.json` L30364; `npi_summary.json` L823). Verification then recovered to 99.6 % (1 Oct) and 99.9 % (2 Oct).
* **Haut-Uélé's alert reporting broke down entirely on 29 September**: "every one of the province's alert indicators — alerts received from living persons and from the dead, alerts verified and validated as suspected cases, alerts invalidated, suspected cases investigated and suspected cases transferred — is recorded as zero" (`context_summary.json` L24967). A whole province's front end dark for a day inside the cohort week.
* **North Kivu's alert volume more than halved in a day.** 966 alerts among living persons plus 39 among the dead on 28 September, but **only 459 on 29 September, none of them among the dead** — "a fall of more than half in a single day in a province with sustained transmission" (`context_summary.json` L23513). North Kivu is the growing pole (WHO report 19: **+72.7 %** over 31 August – 20 September).
* **The unallocated Ituri treatment-centre death pool has no published reading since 408 on 8 September** (`context_summary.json` L4522 runs 84 → 98 → 130 → 187 → 206 → 223 → 233 → 280 → 314 → 329 → 339 → 345 → 354 → 361 → 366 → 387 → **408**, then stops). From 8 September to the 2 October anchor is **24 days dark** (18 last run), for a pool that was growing at **+21/day** at its last reading, counted in the national death total but attributable to no health zone.
* **A full response stoppage now spans four cohort weeks.** Radio Okapi (`effectiveness_summary.json` L3534) reports doctors, nurses, hygienists and community health workers in **Damas health zone (Djugu, Ituri)** suspending Ebola response activities from **Monday 13 September** — explicitly including patient care, contact tracing, safe and dignified burials and prevention awareness — with resumption made conditional. **No resumption is recorded anywhere in the repo.**
* **Infection-prevention and safe-burial activities were suspended at Nizi (Ituri) on 28 September because of insecurity** (`context_summary.json` L17105), with resistance persisting at Mangala, Fataki and Nizi through 1–2 October.
* **Ituri's community-engagement reporting completeness is unchanged and very low**: 9 of 28 affected health zones (32.1 %) on 29 September and 1–2 October, **8 of 28 (28.6 %)** on 30 September (`npi_summary.json` L10021; `context_summary.json` L19911).
* **Four provinces still transmit no point-of-entry data at all** — Haut-Uélé, Bas-Uélé, South Kivu and Sud Ubangi (`context_summary.json` L16459) — and **South Kivu continues to appear in no case table**; INSP reports "the six reporting provinces" on every day of the week.
* **Bodies still passing without a safe burial.** Tshopo on 1 October: **4 of 6 bodies admitted to morgues swabbed, no safe and dignified burial carried out**. Bas-Uélé on 1 October: of four death alerts, three swabbed, no safe burial, with **strong resistance to swabbing in the Bomea health area (Buta)**; on 2 October: of three alerts, two swabbed at Ganga, no safe burial, one failure.
* **A family attempted to remove a confirmed case's body by force from the Beni general referral hospital morgue on 1 October**, order being restored by the risk-mitigation pillar (`npi_summary.json` L17570).
* **The epidemic curve's documentation is now nine weeks stale.** The last published figure remains that of 3 August: the curve rested on **3 066** confirmed cases with vital status and date of symptom onset against a cumulative of 3 874 → onset-date coverage **79.1 %**, "the most recent period of the curve … explicitly flagged as potentially incomplete" (`context_summary.json` L4522). A case that never receives an onset date never joins any onset week; that structural loss sits in the never-reported question, not in the recoverable part measured here.
* **The external corroboration layer is frozen.** Every newest item in `data/web_research/` carries "added 29 September 2026" or "re-queried 29 September 2026". For the cohort week I therefore have the INSP daily layer and nothing else.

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
| 38 | 14–20 Sep | 7 733 | 475 | 3 732 | 222 |
| 39 | 21–27 Sep | **8 116 (complete — closed this run)** | **383** | **3 924** | **192** |
| **40** | **28 Sep–4 Oct** | **8 442 (as of Fri 2 Oct)** | **326 in 5 of 7 days** | **4 080** | **156 in 5 of 7 days** |

**The week-39 decline reversed within one week.** Mon–Fri flow went 256 → 326 cases (**+27.3 %**) and 120 → 156 deaths (**+30.0 %**). This bears on the implied counts in §5, not on the fractions.

### 3.2 Batch / retrospective component: an eleventh consecutive week with essentially none

Scanning `context_summary.json` L4522 day by day for 28 September – 2 October, **no retrospective case or death reallocation is recorded at all** — no provincial database integration, no harmonised-database footnote of the 22 July kind, no reallocation event. The only reconciliation-adjacent item is the frozen unallocated Ituri pool.

Updated weeks 30–40 identified batch share:

cases (272 − 4 + 0 − 1 + 2 + 0 + 0 + 0 + 0 + 0 + 0) / (839+540+579+640+563+516+586+572+475+383+326)
= **269 / 6 019 = 4.469 %**

deaths (174 + 31 − 2 + 3 + 0 + 0 + 0 + 0 + 0 + 0 + 0) / (470+270+304+367+302+270+276+284+222+192+156)
= **206 / 3 113 = 6.617 %**

**Ratio deaths : cases = 6.617 / 4.469 = 1.481** (1.473 last run, 1.471 before that, 1.459 before that). Deaths still backfill about **1.48×** as much as cases, and the ratio has crept up for four consecutive runs — the stable anchor for keeping more of the death mass at +2/+3/+4.

**The harmonisation lump is now eleven weeks overdue.** The three large events fell on 16 June, the period to 5 July and 22 July (+272 cases / +174 deaths from integration of the harmonised Ituri and North Kivu databases) — intervals of 19 and 17 days. **22 July + 72 days = 2 October**, and nothing has landed. Meanwhile the visible unreconciled pool has been dark for 24 days and the weekly report layer has stalled for 16. A pool counted in the national death total but attributable to no health zone, whose current size is unknown, is exactly the mechanism that produces a late lump.

### 3.3 Onset → national-report lag, stage by stage, for week 40

**Front end (alert → verification → validation → investigation → transfer), `npi_summary.json` L823.**

| Reporting day | Alerts | Verified within 24 h | Validated as suspected | Investigated | Transferred |
|---|---|---|---|---|---|
| 28 Sep | 2 621 | 2 539 (**96.9 %**) | 420 (16.5 %) | 416 (99.0 %) | 241 |
| 29 Sep | 1 971 | 1 971 (**100 %**) | 334 (16.9 %) | 334 (100 %) | 218 |
| 30 Sep | 2 688 | 1 556 (**57.9 %**) | 425 (27.3 % of verified) | 407 (95.8 %) | 213 |
| 1 Oct | 2 402 | 2 393 (**99.6 %**) | 514 (21.5 % of verified) | 514 (100 %) | 255 |
| 2 Oct | 2 493 | 2 492 (**99.9 %**) | 405 (16.3 % of verified) | 405 (100 %) | 207 |

* **Alert volume** = 2 621+1 971+2 688+2 402+2 493 = **12 175 over five days = 2 435.0/day**, against week 39's 2 169.7/day — **+12.2 %**, a wider front-end net.
* **24-h verification: pooled 2 539+1 971+1 556+2 393+2 492 = 10 951 of 12 175 = 89.95 %**, against week 39's pooled **96.17 %** — **−6.2 points**, driven entirely by the single 30 September collapse. Four of five days are ≥ 96.9 %.
* **Validated as suspected** = 420+334+425+514+405 = **2 098 = 419.6/day**, against week 39's 356.2/day (**+17.8 %**); validated share of alerts **2 098/12 175 = 17.23 %** against 16.42 % — **+0.8 points**.
* **Investigation of validated suspects** = 416+334+407+514+405 = **2 076 of 2 098 = 98.95 %**, against week 39's 96.7 % — **+2.3 points**, three of five days at 100 %.
* **Transfers** = 241+218+213+255+207 = **1 134 of 2 076 investigated = 54.6 %**, against week 39's 51.2 % — **+3.4 points**.

**Middle (sample → result), `npi_summary.json` L3501.** All five days have provincial laboratory lines.
28 Sep: Ituri 200 → 36 (18.0 %), NK 140 → 12 (8.6 %), HU 20 → 5 (20.0 %), Tshopo 10 → 2 (25.0 %), BU 10 → 0 ⇒ **380 / 55 (14.5 %)**;
29 Sep: Ituri 175 → 32 (18.3 %), NK 124 → 17 (13.7 %), HU 21 → 4 (19.0 %), Tshopo 6 → 0, BU 2 → 0 ⇒ **328 / 53 (16.2 %)**;
30 Sep: Ituri 209 → 43 (20.6 %), NK 230 → 31 (13.5 %), HU 18 → 2 (11.1 %), Tshopo 10 → 0, BU 7 → 0 ⇒ **474 / 76 (16.0 %)**;
1 Oct: Ituri 291 → 49 (16.8 %), NK 142 → 23 (16.2 %), HU 8 → 3 (37.5 %), Tshopo 11 → 1 (9.1 %) ⇒ **452 / 76 (16.8 %)**, plus **18 Bas-Uélé samples sent to Isiro with results pending**;
2 Oct: Ituri 171 → 28 (16.4 %), NK 116 → 33 (28.4 %), HU 20 → 3 (15.0 %), Tshopo 9 → 2 (22.2 %) ⇒ **323 / 66 (20.4 %)**, plus 7 samples at the Buta laboratory in Bas-Uélé.

* Five-day totals: 380+328+474+452+323 = **1 957 samples**; positives 55+53+76+76+66 = **326** ⇒ **391.4 samples/day at 326/1 957 = 16.66 % positivity**.
* **This is the single most important stage change of the week, and it exactly reverses last week's.** Week 39 ran at 2 507/6 = 417.8 samples/day at 13.32 %. Week 40 is **−6.3 % on throughput with positivity up 5.11… recomputed +3.34 points**. Fewer specimens taken per case found, at a higher hit rate, is the signature of a **narrowing** net — a delay-lengthening signal under the rule adopted last run (always pair throughput with positivity).
* **Specimens per validated suspected case fell 1.17 → 0.933** (1 957/2 098 against 2 507/2 137), i.e. the validation→sampling queue is re-accumulating: 2 098 suspects validated against only 1 957 specimens analysed, a five-day shortfall of 141.
* **Capacity is not the binding constraint.** WHO (data as of 20 September, `context_summary.json` L8335) records the network grown to **26 active laboratories** with a reported combined capacity of **more than 4 700 samples a day**; week-40 national throughput of 391.4/day is **≈ 8.3 % of that capacity**. WHO simultaneously still lists **"improved turnaround-time data capture, specimen management and partner reporting"** among the priorities — i.e. turnaround time itself is still not captured as a metric.
* **Provincial positives sum exactly to the day's national confirmations on all five days** (55, 53, 76, 76, 66). **The result → national-sitrep step therefore has no measurable lag for provinces that transmit**; the delay is entirely upstream, and in the provinces that do not transmit (South Kivu throughout; Haut-Uélé's alert channel on 29 September).

**Contacts (`npi_summary.json` L1835, `context_summary.json` L5521).** National daily follow-up: **82.0 %** (28 Sep, 24 717/30 159), **78.7 %** (29 Sep, 24 206/30 751), **80.6 %** (30 Sep, 26 089/32 363), **81.3 %** (1 Oct, 25 277/31 092), **73.1 %** (2 Oct, 23 876/32 654).
* Week-40 mean = (82.0+78.7+80.6+81.3+73.1)/5 = 395.7/5 = **79.14 %**, against week 39's **79.65 %** — essentially flat (**−0.5 points**), and INSP states on every day that the ≥95 % threshold is not met.
* **But the weak province moved to where the epidemic is growing.** Ituri recovered to **82.1–85.3 %** (from 73.2–75.7 % in week 39), while **North Kivu fell to 60.2 % on 2 October** (8 793 of 14 598) after 71.4 % on 29 September — the weakest provincial reading in the stretch read here, in the province WHO measures at **+72.7 %** over 31 August – 20 September.
* Denominator: (30 159+30 751+32 363+31 092+32 654)/5 = 157 019/5 = **31 403.8**, against week 39's 31 215.5 — **+0.6 %** — while confirmations rose 27.3 %. Contacts listed per daily confirmed case fell 561 → **482** (−14 %).
* Al Jazeera's 25 September ~7 % contact-listing figure bears on the **never-reported** question, not on backfill of the eventually-reported cohort, and is **not** used numerically here.

**Community alerts.** North Kivu notified **259 of 650 expected (39.8 %)** on 29 September, 277/650 (42.6 %) on 30 September, 256/650 (39.4 %) on 1 October and **466/650 (71.7 %)** on 2 October (`npi_summary.json` L15346) — mean 48.4 %, against week 39's ~40.2 %, and on an expected denominator **raised from 450 to 650**. Ituri's community-engagement reporting completeness is unchanged at 8–9 of 28 health zones (28.6–32.1 %).

**Points of entry (`npi_summary.json` L7391, `context_summary.json` L16459).** Strategic points of entry and control were **100 % functional in Ituri, North Kivu and Tshopo on all five days**, with 97.0–97.9 % of travellers screened and volumes rising 251 267 → 275 103. This is a clear improvement on week 39, when national PoE *reporting* completeness fell to 88.6–88.7 % with Tshopo at 44.4 %. The counterweight: **Haut-Uélé, Bas-Uélé, South Kivu and Sud Ubangi again transmit no point-of-entry data at all**.

**Death ascertainment.**
* **Community-death share of confirmed deaths: week 40 = 108/156 = 69.23 %**, against week 39's full-week 123/192 = **64.06 %** and its six-day 105/169 = 62.13 %. The intra-CTE share — the fastest, same-day-attributable lane — fell to 48/156 = **30.77 %**. This is the largest single move in either stage table.
* **Death-based ascertainment of validations** stands at **122 of 425 (28.7 %)** on 30 September, 128 of 514 (24.9 %) on 1 October and **115 of 405 (28.4 %)** on 2 October (`context_summary.json` L18142) — roughly a quarter to three-tenths of all validated suspects are already dead at validation.
* **Ituri post-mortem swab coverage of death alerts fell.** 28 Sep 82 alerts (8 carried over), 58 burials (70.7 %), **58 swabbed**, 19 not swabbed; 29 Sep 82 alerts (5 carried over), 60 burials (73.2 %), **55 swabbed**, 15 not swabbed; 30 Sep 76 alerts (5 carried over), 54 burials (71.1 %), **55 swabbed**; 1 Oct 92 alerts (4 carried over), 57 burials (62.0 %), **63 swabbed**, 27 not swabbed; 2 Oct 69 alerts (8 carried over), 49 burials (71.0 %), **38 swabbed**, 10 not swabbed. Over the five days: **269 swabbed of 401 death alerts = 67.08 %**, against week 39's 257/365 = **70.41 %** — **−3.3 points**. Burial coverage 278/401 = **69.33 %** against 71.5 %. Unswabbed bodies are attributed on four of five days to want of inputs and teams at Mandima or to family refusals (`context_summary.json` L13865).
* **But the Ituri body carry-over queue stopped growing: 8 → 5 → 5 → 4 → 8** (mean 6.0), against week 39's monotone 4 → 8 → 9 → 11.
* **North Kivu swab coverage stayed very high**: 45 of 47 alerts (95.7 %) on 29 September, 43 of 45 (95.6 %) on 30 September, and **51 of 51 alerts with all 51 safe burials carried out (100 %)** on 2 October — though only **38 safe burials of 56 alerts (67.9 %)** on 28 September.
* **Pulling the other way:** the unallocated Ituri pool unread for 24 days; a seventh consecutive week with zero identified retrospective death movement; Tshopo and Bas-Uélé carrying out no safe burial at all on 1 October; the 1 October Beni morgue incident.

**Structural notes.**
* **The epidemic is quiescing at the periphery while concentrating at the core.** On 29 September **12 health zones had reached ≥42 days without a new confirmed case and 13 were between 22 and 42 days** (`context_summary.json` L22729), against 8 at ≥42 days in week 39. No newly affected health zone appears in any week-40 narrative. At the same time North Kivu supplied 33 of 66 confirmations on 2 October, overtaking Ituri for the first time in the stretch read here.
* **US CDC technical support to PEPFAR programmes was due to end on 30 September 2026, "affecting laboratory capacity that had been important for outbreak detection"** (`effectiveness_summary.json` L2055; `other_findings_summary.json` L1304). The end date falls inside the cohort week. **No in-repo measurement of its realised effect exists**; it is entered in §4.1 at a deliberately small weight and flagged as speculative.

**Direct measured onset→report intervals anywhere in the repo:** Uganda's last case — symptoms 15 June, entered Uganda 19 June, isolated 20 June, reported 21 June = **6 days** (a border detection with sub-24-hour turnaround). The DRC-side quantification remains the back-calculation of the outbreak's origin (transmission onset 19 April against a WHO alert on 5 May = 16 days; laboratory confirmation 14 May = 25 days). Used only as corroboration that the pipeline is long, and as the outer bracket on the median in §4.4.

### 3.4 What the permitted evidence does NOT let me assess

* **No line-level onset-date data exist in the repo**, and the last published onset-date completeness figure is **3 August** (3 066 of 3 874 confirmed cases with vital status and onset date = 79.1 %). The onset→report distributions in §4 are therefore **inferred from pipeline stages, not measured**.
* **No test turnaround-time distribution is published.** WHO itself still lists "improved turnaround-time data capture" as a priority as of 20 September, i.e. the metric is not yet captured. I can bound the laboratory stage only by throughput, positivity, the specimens-per-suspect ratio and the fact that provincial positives equal national confirmations same-day.
* **No revision history of past weekly increments exists in the repo.** The daily cumulative series is not restated (§1, note 3), so I cannot directly measure how much a given *occurrence* week's count grew after the fact. The narrative reconciliation events (§3.2) are the only observable proxy, and they are a lower bound on true revision.
* **No breakdown of confirmations by occurrence week** is published, so report-date increments are the only weekly quantity available and the occurrence-week cohort size must be inferred (§5).
* **The two last days of the cohort week are not observed.** Saturday 3 and Sunday 4 October are projected from six weeks of Mon–Fri shares (§2.1). I cannot test that projection against anything within this run.
* **The unallocated Ituri death pool's current size is unknown** (dark since 8 September), so the largest identified candidate for a late death lump cannot be sized.
* **The realised effect of the 30 September end of US CDC support to PEPFAR on laboratory capacity cannot be measured** from anything in the repo.
* **South Kivu's and Haut-Uélé's channels** cannot be assessed for delay: South Kivu transmits no alert data at all and appears in no case table; Haut-Uélé's entire alert table was zero on 29 September.
* **No external corroboration exists for the cohort week.** The whole `data/web_research/` layer is frozen at 29 September, so WHO/Africa CDC/press cross-checks are available only for week 39 and earlier.

---

## 4. The delay distribution actually used

**Construction.** Onsets (deaths: dates of death) are taken uniform over the 7 days of week 40 (Mon 28 Sep = day 1 … Sun 4 Oct = day 7). A case with onset on day *d* occurs on 27 Sep + *d*. It appears in the horizon-0 report iff its onset→national-report lag *L* ≤ (**4 Oct** − onset) = **7 − d**, i.e. windows **6, 5, 4, 3, 2, 1, 0**. Cumulative capture by the end of horizon week +k (cut-off **4 Oct** + 7k) uses the window **7k + 7 − d**. All weights are **conditional on the case/death ever being reported as confirmed**.

### 4.1 Case lane — net stage arithmetic, week 39 → week 40

| Stage change, measured | Effect on the case median |
|---|---|
| **Laboratory throughput −6.3 %** (417.8 → 391.4 samples/day) at **positivity +3.34 points** (13.32 % → 16.66 %) — fewer specimens taken per case found | **+0.12 d** |
| **Specimens per validated suspected case 1.17 → 0.933** — a five-day shortfall of 141 specimens against validated suspects; the validation→sampling queue is re-accumulating | **+0.10 d** |
| **24-h alert verification pooled 96.17 % → 89.95 %**, with **>1 100 alerts left unverified on 30 September** (57.9 %, the lowest of the series) but full recovery to 99.6 % / 99.9 % within two days | **+0.06 d** |
| **Haut-Uélé's alert table entirely zero on 29 September** — a province's front end dark for a day | **+0.07 d** |
| **North Kivu alerts halved in a day** (966 living + 39 dead on 28 Sep → 459, none among the dead, on 29 Sep) in the province with +72.7 % 21-day growth | **+0.08 d** |
| **Contact follow-up 79.65 % → 79.14 %** (flat), but **North Kivu fell to 60.2 % on 2 October** while Ituri recovered to 82–85 %; contacts listed per daily confirmed case 561 → 482 | **+0.05 d** |
| **Insecurity and suspensions**: Nizi IPC/safe-burial suspended 28 September; resistance at Mangala, Fataki, Nizi; Beni morgue incident 1 October; **Damas still suspended with no recorded resumption, now a fourth cohort week** | **+0.06 d** |
| **The weekly report layer has stalled** — no AfroWHO item after 2026-09-20 (16 days), no report for the 27 September data date, the 2026-08-30 item still absent at 37 days | **+0.07 d** |
| **The daily layer slipped a day** — `report_history` ends at `date_report 2026-10-03`, anchor at D−4 against D−3 in every preceding run | **+0.05 d** |
| **US CDC support to PEPFAR ended 30 September**, flagged as affecting laboratory capacity important for outbreak detection; no in-repo measurement of the realised effect | **+0.04 d** |
| **Alert volume +12.2 %** (2 169.7 → 2 435.0/day), **validations +17.8 %** (356.2 → 419.6/day), validated share of alerts 16.42 % → 17.23 % — a wider front-end net | **−0.10 d** |
| **Investigation of validated suspects 96.7 % → 98.95 %**, three of five days at 100 % | **−0.04 d** |
| **Transfers of investigated suspects 51.2 % → 54.6 %** | **−0.02 d** |
| **Points of entry 100 % functional** in Ituri, North Kivu and Tshopo on all five days at 97.0–97.9 % screening, against 88.6–88.7 % national PoE reporting completeness and Tshopo at 44.4 % in week 39 | **−0.04 d** |
| **North Kivu community-alert notification 40.2 % → 48.4 %** of an expected base raised from 450 to 650 | **−0.03 d** |
| **No new health zone all week; 12 zones at ≥42 days without a confirmed case** (8 last week), 13 more at 22–42 days | **−0.03 d** |
| **Net** | **+0.44 d** |

Sum: positives +0.12+0.10+0.06+0.07+0.08+0.05+0.06+0.07+0.05+0.04 = **+0.70**; negatives −0.10−0.04−0.02−0.04−0.03−0.03 = **−0.26**. **Net +0.44 d.**

*Judgement calls stated.* (i) The three largest positives (throughput narrowing, specimens-per-suspect, the North Kivu alert halving) bear directly on **time to confirmation**; the largest negative (a wider front-end net, −0.10) bears on **how many** are found and only secondarily on how fast. I weight time-to-confirmation stages above ascertainment-breadth stages, as last run. (ii) The 30 September verification collapse is deliberately given only **+0.06** despite involving >1 100 alerts, because verification recovered fully within one day: it shifts one day's alerts by a few days, not by weeks. (iii) The CDC/PEPFAR term is the weakest entry in the table (+0.04) and rests on a forward-looking statement, not on a measurement; removing it entirely would move the case median from 7.31 to 7.27 d and the headline from 0.822 to 0.821.

**Case CDF** (median **7.31 d**, last run 6.86 d): F(0)=0.011, F(1)=0.037, F(2)=0.085, F(3)=0.155, F(4)=0.236, F(5)=0.320, F(6)=0.401, F(7)=0.478, F(8)=0.548, F(9)=0.611, F(10)=0.664, F(11)=0.709, F(12)=0.746, F(13)=0.777, F(14)=0.804, F(21)=0.897, F(28)=0.946, F(35)=0.971 (linear interpolation between anchors).
Median check: 0.5 lies between F(7)=0.478 and F(8)=0.548 → 7 + 0.022/0.070 = **7.31 d** ✓. Daily increments 0.026, 0.048, 0.070, 0.081, 0.084, 0.081, 0.077, 0.070, 0.063, 0.053, 0.045, 0.037, 0.031, 0.027 — unimodal with the mode at days 4–5, as a sum of incubation-to-care-seeking plus validation plus laboratory stages should be.

* **horizon 0** = (1/7)[F(6)+F(5)+F(4)+F(3)+F(2)+F(1)+F(0)] = (1/7)(0.401+0.320+0.236+0.155+0.085+0.037+0.011) = 1.245/7 = **0.177857**
* cum by +1 = (1/7)[F(13)+…+F(7)] = (1/7)(0.777+0.746+0.709+0.664+0.611+0.548+0.478) = 4.533/7 = **0.647571** → incremental +1 = **0.469714**
* cum by +2 = (1/7)[F(20)…F(14)]; interpolating F(15..20) at step (0.897−0.804)/7 = 0.0132857/day gives 0.8172857, 0.8305714, 0.8438571, 0.8571429, 0.8704286, 0.8837143, and the sum with F(14)=0.804 is 5.9070000 ⇒ **0.843857** → incremental +2 = **0.196286**
* cum by +3 = (1/7)[F(27)…F(21)]; step (0.946−0.897)/7 = 0.007/day gives 0.897, 0.904, 0.911, 0.918, 0.925, 0.932, 0.939, sum 6.426 ⇒ **0.918000** → incremental +3 = **0.074143**
* cum by +4 = (1/7)[F(34)…F(28)]; step (0.971−0.946)/7 = 0.0035714/day gives 0.946, 0.9495714, 0.9531429, 0.9567143, 0.9602857, 0.9638571, 0.9674286, sum 6.6970000 ⇒ **0.956714** → incremental +4 = **0.038714**; **beyond +4 = 0.043286**

**Anchor-geometry effect isolated.** On the prior's anchor-based convention (horizon 0 cut at Friday 2 October, so only onsets on days 1–5 can contribute, with windows 4,3,2,1,0 and nothing for days 6–7) the horizon-0 share would be (1/7)(0.236+0.155+0.085+0.037+0.011) = 0.524/7 = **0.074857**, i.e. `unreported_this_week` = **0.925**. The convention choice is worth **0.103** on the headline — larger than every stage term combined. This is why §0 argues the convention question before anything else.

**Lump shift.** I move **0.046** out of +1 into the later horizons: +2 (+0.0253), +3 (+0.0138), +4 (+0.0069), in proportions (0.55, 0.30, 0.15). Last run the shift was 0.038.
*For a larger shift:* the weekly report layer has **stalled entirely** (16 days, no report for the 27 September data date), where last run it had delivered twice in sequence; the 2026-08-30 item is absent at **37 days** and the 2026-08-09 item took a confirmed **33 days**; an eleventh consecutive week with zero identified batch movement; the harmonisation lump **72 days** overdue; the unallocated Ituri pool **24 days** dark; Damas suspended for a fourth week; Haut-Uélé's alert channel dark for a day; the daily layer itself a day later than usual.
*Against:* six consecutive Sundays recovered inside the +1 window; verification recovering to 99.9 % within two days; the front-end net widening (alerts +12.2 %, validations +17.8 %, investigation 99 %); 12 zones at ≥42 days.

**Cases (DRC): w = (0.178, 0.424, 0.222, 0.088, 0.046), beyond +4 = 0.043**
(unrounded 0.177857, 0.423714, 0.221586, 0.087943, 0.045614, 0.043286; Σ = 1.000000 ✓)

### 4.2 Death lane — net stage arithmetic, week 39 → week 40

| Stage change, measured | Effect on the death median |
|---|---|
| **Community-death share 64.06 % → 69.23 %** (108 of 156); intra-CTE share 35.94 % → **30.77 %** — markedly more deaths needing post-mortem swab attribution rather than same-day intra-CTE attribution | **+0.14 d** |
| **Death-based ascertainment of validations 24.9–28.7 %** of all validated suspects already dead at validation (30 Sep, 1 Oct, 2 Oct) | **+0.03 d** |
| **Ituri post-mortem swab coverage of death alerts 70.41 % → 67.08 %** (269 of 401), with 19, 15, 27 and 10 bodies unswabbed on four of five days for want of inputs and teams at Mandima or family refusals | **+0.09 d** |
| **Ituri burial coverage 71.5 % → 69.33 %** (278 of 401) | **+0.03 d** |
| **Unallocated Ituri treatment-centre deaths unobserved for 24 days** (last 408 on 8 September, then growing at +21/day) | **+0.13 d** |
| **Zero identified retrospective death movement for a seventh consecutive week**; deaths : cases identified batch ratio up again, 1.473 → **1.481** | **+0.05 d** |
| **Body-handling failures and incidents**: Tshopo 1 Oct, 4 of 6 morgue bodies swabbed with **no safe burial at all**; Bas-Uélé 1–2 Oct, no safe burial on either day with strong swab resistance at Bomea; Beni morgue forced-removal attempt 1 Oct; Nizi safe-burial suspension 28 Sep | **+0.07 d** |
| **Shared front end** (verification pooled 89.95 %, throughput −6.3 % at positivity +3.34 points, Haut-Uélé alert outage, North Kivu alerts halved, weekly layer stalled, daily layer a day later) | **+0.16 d** |
| **Ituri body carry-over queue stopped growing**: 8 → 5 → 5 → 4 → 8 (mean 6.0) against week 39's monotone 4 → 8 → 9 → 11 | **−0.06 d** |
| **North Kivu swab coverage stayed very high**: 95.7 %, 95.6 %, and **51 of 51 alerts with all 51 burials carried out on 2 October** | **−0.05 d** |
| **Shared front-end improvements** (alerts +12.2 %, validations +17.8 %, investigation 98.95 %, transfers 54.6 %, PoE 100 % functional, 12 zones at ≥42 days) | **−0.08 d** |
| **Net** | **+0.51 d** |

Sum: positives 0.14+0.03+0.09+0.03+0.13+0.05+0.07+0.16 = **+0.70**; negatives −0.06−0.05−0.08 = **−0.19**. **Net +0.51 d.**

**Death CDF** (median **9.19 d**, last run 8.67 d): F(0)=0.010, F(1)=0.028, F(2)=0.057, F(3)=0.102, F(4)=0.162, F(5)=0.230, F(6)=0.300, F(7)=0.368, F(8)=0.431, F(9)=0.490, F(10)=0.544, F(11)=0.591, F(12)=0.632, F(13)=0.668, F(14)=0.700, F(21)=0.833, F(28)=0.899, F(35)=0.935.
Median check: 0.5 lies between F(9)=0.490 and F(10)=0.544 → 9 + 0.010/0.054 = **9.19 d** ✓.

* horizon 0 = (1/7)(0.300+0.230+0.162+0.102+0.057+0.028+0.010) = 0.889/7 = **0.127000**
* cum +1 = (1/7)(0.668+0.632+0.591+0.544+0.490+0.431+0.368) = 3.724/7 = **0.532000** → incremental **0.405000**
* cum +2: step (0.833−0.700)/7 = 0.019/day gives F(15..20) = 0.719, 0.738, 0.757, 0.776, 0.795, 0.814; sum with F(14)=0.700 is 5.299 ⇒ **0.757000** → incremental **0.225000**
* cum +3: step (0.899−0.833)/7 = 0.0094286/day gives 0.833, 0.8424286, 0.8518571, 0.8612857, 0.8707143, 0.8801429, 0.8895714, sum 6.0290000 ⇒ **0.861286** → incremental **0.104286**
* cum +4: step (0.935−0.899)/7 = 0.0051429/day gives 0.899, 0.9041429, 0.9092857, 0.9144286, 0.9195714, 0.9247143, 0.9298571, sum 6.4010000 ⇒ **0.914429** → incremental **0.053143**; **beyond +4 = 0.085571**

Anchor-geometry effect, deaths: on the prior's convention horizon 0 would be (1/7)(0.162+0.102+0.057+0.028+0.010) = 0.359/7 = **0.051286**, i.e. `unreported_this_week` = **0.949** — the convention is worth **0.076** on the death headline.

**Lump shift (deaths): 0.050** out of +1 into +2 (+0.0275), +3 (+0.0150), +4 (+0.0075) — up from last run's 0.044, because the unallocated pool has now been dark for 24 days rather than 18, the community-death share rose 5.2 points, the weekly layer has stalled, and this is a seventh zero-batch week.

**Deaths (DRC): w = (0.127, 0.355, 0.252, 0.119, 0.061), beyond +4 = 0.086**
(unrounded 0.127000, 0.355000, 0.252500, 0.119286, 0.060643, 0.085571; Σ = 1.000000 ✓)

### 4.3 Mapping the PMF to the reported quantities (medians)

`unreported_this_week = 1 − w0`; `late_report_+k = w_k`; `still_unreported_+k = 1 − Σ_{j≤k} w_j`; and identically `still_+4 = tail`.

**DRC cases:** 1 − 0.177857 = **0.822**; late +1 **0.424**, +2 **0.222**, +3 **0.088**, +4 **0.046**; still +1 = 1 − 0.601571 = **0.398**, +2 = 1 − 0.823157 = **0.177**, +3 = 1 − 0.911100 = **0.089**, +4 = 1 − 0.956714 = **0.043**.
*Cross-check:* 0.424 + 0.222 + 0.088 + 0.046 + 0.043 = 0.823 against 0.822 — a **0.001 rounding gap**. On the unrounded values 0.423714+0.221586+0.087943+0.045614+0.043286 = **0.822143** exactly ✓. Still chain 0.822 → 0.398 → 0.177 → 0.089 → 0.043, non-increasing ✓ (the one 0.001 discrepancy, 0.398 − 0.222 = 0.176 against the reported 0.177, is the same rounding artefact; unrounded 0.398429 − 0.221586 = 0.176843 ✓).

**DRC deaths:** 1 − 0.127000 = **0.873**; late +1 **0.355**, +2 **0.252**, +3 **0.119**, +4 **0.061**; still +1 = 1 − 0.482000 = **0.518**, +2 = 1 − 0.734500 = **0.266**, +3 = 1 − 0.853786 = **0.146**, +4 = 1 − 0.914429 = **0.086**.
*Cross-check:* 0.355 + 0.252 + 0.119 + 0.061 + 0.086 = **0.873** = `unreported` ✓ exactly. Still chain 0.873 → 0.518 → 0.266 → 0.146 → 0.086 ✓ non-increasing; the 0.266 − 0.119 = 0.147 against 0.146 and 0.146 − 0.061 = 0.085 against 0.086 steps are ≤0.001 rounding artefacts (unrounded 0.2655 − 0.119286 = 0.146214 ✓ and 0.146214 − 0.060643 = 0.085571 ✓). *(`late_+2` for deaths is 0.2525 unrounded; I report 0.252 rather than 0.253 precisely so the median identity closes exactly.)*

### 4.4 Interval construction and the dependence assumed

Two latent factors, assumed independent of each other.

**Factor S — pipeline speed.** Five internally coherent scenarios, each a valid PMF summing to 1, placed at the 5th/25th/50th/75th/95th percentiles. Their spread is set by the range of onset→report medians the in-repo evidence permits: Uganda's single measured 6-day interval at the fast end, the outbreak-origin back-calculation (16 d to alert, 25 d to laboratory confirmation) and the 33-day weekly-report backfill and 37-day absent weekly item at the slow end. **The bands are wider than last run** for two specific reasons: the horizon-0 window now contains **two projected reporting days instead of one**, and the weekly layer's reliability is no longer evidenced.

| Scenario (cases) | median delay | w0 | w+1 | w+2 | w+3 | w+4 | tail |
|---|---|---|---|---|---|---|---|
| fast (5th) | ≈ 4.9 d | 0.288 | 0.465 | 0.151 | 0.056 | 0.024 | 0.016 |
| fast-50 (25th) | ≈ 6.1 d | 0.231 | 0.450 | 0.186 | 0.070 | 0.034 | 0.029 |
| median | 7.31 d | 0.178 | 0.424 | 0.222 | 0.088 | 0.046 | 0.043 |
| slow-50 (75th) | ≈ 8.8 d | 0.133 | 0.389 | 0.249 | 0.108 | 0.059 | 0.062 |
| slow (95th) | ≈ 11.0 d | 0.090 | 0.336 | 0.274 | 0.133 | 0.076 | 0.091 |

| Scenario (deaths) | median delay | w0 | w+1 | w+2 | w+3 | w+4 | tail |
|---|---|---|---|---|---|---|---|
| fast (5th) | ≈ 6.4 d | 0.218 | 0.428 | 0.184 | 0.080 | 0.042 | 0.048 |
| fast-50 (25th) | ≈ 7.7 d | 0.170 | 0.396 | 0.221 | 0.100 | 0.051 | 0.062 |
| median | 9.19 d | 0.127 | 0.355 | 0.252 | 0.119 | 0.061 | 0.086 |
| slow-50 (75th) | ≈ 11.0 d | 0.092 | 0.311 | 0.270 | 0.138 | 0.075 | 0.114 |
| slow (95th) | ≈ 13.6 d | 0.058 | 0.251 | 0.283 | 0.160 | 0.091 | 0.157 |

Each row sums to 1.000 (verified by hand; e.g. cases slow 0.090+0.336+0.274+0.133+0.076+0.091 = 1.000 ✓; deaths fast 0.218+0.428+0.184+0.080+0.042+0.048 = 1.000 ✓). Along S, `unreported_this_week` and every `still_unreported_+k` move **together and monotonically**, which is what guarantees `still_unreported` is non-increasing in k **at every quantile column**, not just at the median. Along S, `late_report_+1` moves in the **opposite** direction to `late_report_+2..+4`: a slower pipeline shifts mass out of +1 into +2/+3/+4.

**Factor L — lump timing.** The timing of a retrospective reconciliation event (the 22 July event alone moved +272 cases / +174 deaths in one step; the harmonisation lump is now 72 days overdue, the unallocated Ituri pool is 24 days dark and the weekly layer has stalled). L shifts δ of mass between +1 and (+2, +3, +4) in the proportions (0.55, 0.30, 0.15), **leaving w0 and the tail unchanged**, with **δ = ±0.07 for cases and ±0.08 for deaths** at its 12.5th/87.5th points (probability 0.25 / 0.50 / 0.25 on L−/L0/L+), up from ±0.06/±0.07 last run. Because L leaves w0 and the tail untouched, it does **not** affect `unreported_this_week` or `still_unreported_+4`; it widens `still_unreported_+1/+2/+3` and all four `late_report` rows. Var(L) = 2 × 0.25 × δ² = 0.5δ², so σ_L = δ√0.5: **cases 0.049497, deaths 0.056569**. On `still_+k` the L-induced shifts are δ (k=1), 0.45δ (k=2), 0.15δ (k=3), 0 (k=4), since the cumulative change through +k is −δ + δ·Σ_{j≤k} proportions.

**Assembly.**
* `unreported_this_week` and `still_unreported_+4`: read straight off the S ladder, interpolated between the five anchors **linearly in the standard-normal quantile z** (z = −1.645, −1.282, −1.036, −0.842, −0.674, −0.524, −0.385, −0.253, −0.126, 0, …, +1.645).
* `still_unreported_+1/+2/+3`: the same S ladder, with deviations from the median scaled by the S⊕L variance inflation √(1 + σ²_L/σ²_S) — **cases 1.117, 1.063, 1.018**; **deaths 1.142, 1.060, 1.015**. (Worked example, cases +1: σ_S = (0.574 − 0.247)/3.29 = 0.099392; σ_L = 0.049497; ratio = √(1 + 0.24798) = **1.117**. Deaths +1: σ_S = (0.691 − 0.354)/3.29 = 0.102432; σ_L = 0.056569; ratio = √(1 + 0.304993) = **1.142**.)
* `late_report_+k`: **marginal** quantiles, median ± z·σ with σ = √(σ²_S + σ²_L). (Cases +1: σ_S = (0.465 − 0.336)/3.29 = 0.039210, σ_L = 0.049497, σ = **0.0631**; +2: 0.037386 ⊕ 0.027223 = **0.0462**; +3: 0.023404 ⊕ 0.014849 = **0.0277**; +4: 0.015805 ⊕ 0.0074246 = **0.0175**. Deaths +1: 0.053799 ⊕ 0.056569 = **0.0781**; +2: 0.030091 ⊕ 0.031113 = **0.0433**; +3: 0.024316 ⊕ 0.016971 = **0.0297**; +4: 0.014894 ⊕ 0.0084853 = **0.0171**.)

*Worked example of a single CSV cell, so the reader can reproduce any of them.* Cases `unreported_this_week`, `lo80` (the 10th percentile, z = −1.282): the S anchors at z = −1.645 and z = −0.674 are 0.712 and 0.769, so the segment slope is (0.769 − 0.712)/(1.645 − 0.674) = 0.057/0.971 = 0.058702 per unit z; the value is 0.712 + (1.645 − 1.282) × 0.058702 = 0.712 + 0.363 × 0.058702 = 0.712 + 0.021309 = **0.733**. Deaths `late_report_+3`, `hi50` (75th percentile, z = +0.674): 0.119 + 0.674 × 0.0297 = 0.119 + 0.020018 = **0.139**.

**Stated dependence:** within a metric, `unreported` and all `still` rows are perfectly rank-correlated through S; `late_+1` is negatively rank-correlated with them through S and positively through L; `late_+2..+4` are positively correlated with the `still` rows through S. The `late_report` rows are therefore **marginals of the joint, not a single scenario read**, which is why the identity holds only approximately across quantile columns. The two metrics are assumed strongly but not perfectly dependent (they share a front end but differ in the post-mortem lane); each metric's rows are internally coherent.

---

## 5. Implied counts (context only, not the deliverable)

Horizon 0 now covers the full week, so the PMF `w` is also the full-week report-week weight set. With a geometric occurrence-week trajectory E_v = E_40·g^(v−40), the report-date increment in week 40 equals E_40·Σ_k w_k g^(−k). The epidemic is **rising** this week (report-date growth 449/383 = 1.172 for cases, 222/192 = 1.156 for deaths), so with **g > 1** the observed increment contains inflow from earlier, *smaller* cohorts and Σ w_k g^(−k) < 1.

* **Cases.** Σ w_k g^(−k) = 0.178 + 0.424/g + 0.222/g² + 0.088/g³ + 0.046/g⁴ = **0.8445** at g = 1.10, **0.7987** at g = 1.15, **0.7586** at g = 1.20. Against a projected 449: E_40 ≈ **532** (g = 1.10), **562** (g = 1.15), **592** (g = 1.20). So the eventually-reported week-40 case cohort **E_40 ≈ 530–590, centre ≈ 560** — against the week-39 centre of ~310 estimated last run. In hand by 4 October ≈ 0.178 × 560 ≈ **100**; late arrivals ≈ **+1 237, +2 124, +3 49, +4 26** (Σ ≈ 436), with ≈ **24** after +4.
* **Deaths.** Σ w_k g^(−k) = **0.7891** at g = 1.10, **0.7394** at g = 1.15, **0.6961** at g = 1.20. Against a projected 222: E_40 ≈ **281**, **300**, **319**. So **E_40 ≈ 280–320, centre ≈ 300**. In hand ≈ 0.127 × 300 ≈ **38**; late ≈ **+1 107, +2 76, +3 36, +4 18** (Σ ≈ 237), with ≈ **26** after +4.
* **Caveat.** The implied cohort ratio 300/560 ≈ 53.6 % sits above the reported cumulative case fatality of 48.3 % but close to the week-40 report-date ratio 222/449 = 49.4 % — a better reconciliation than last run's 58 %. Σ w_k g^(−k) is highly sensitive to g, the case and death lanes have slightly different g, and the sum ignores inflow from occurrence weeks older than −4 (which in a *rising* epidemic is small and would raise E_40 slightly). **Treat all counts as order-of-magnitude; the deliverable is the fractions.**

---

## 6. Calibration against the 2026-09-29 prior, and what changed

No `prior_forecasts/` mount this run; `reasoning/2026-09-29_future-underreporting.md` and `forecasts/future_underreporting/2026-09-29.csv` are used as the prior.

| | prior (week 39, anchor 26 Sep, 6/7 convention) | this run (week 40, anchor 2 Oct, 7/7 convention) |
|---|---|---|
| cases w0 (in-window share, conditional) | 0.134 | **0.178** |
| deaths w0 | 0.093 | **0.127** |
| cases `unreported_this_week` | 0.866 | **0.822** |
| deaths `unreported_this_week` | 0.907 | **0.873** |
| **like-for-like at 7/7** (cases / deaths) | **0.804 / 0.860** | **0.822 / 0.873** |
| **like-for-like at this run's anchor** (cases / deaths) | — | 0.925 / 0.949 |
| cases `still_+4` | 0.039 | **0.043** |
| deaths `still_+4` | 0.072 | **0.086** |
| case delay median | 6.86 d | **7.31 d** |
| death delay median | 8.67 d | **9.19 d** |
| deaths : cases identified-batch ratio | 1.473 | **1.481** |
| lump shift, cases / deaths | 0.038 / 0.044 | **0.046 / 0.050** |
| L half-range, cases / deaths | ±0.06 / ±0.07 | **±0.07 / ±0.08** |

**What the prior got right, now observable.**
1. **The missing Sunday is delay, not loss — confirmed a sixth time.** Sunday 27 September (+49 cases, +23 deaths) is now in the processed series at row 130 (8 116 / 3 924), recovered inside the +1 window.
2. **The Sunday-ratio projection held.** The prior projected week 39 at 380/198; realised 383/192 — errors of −0.8 % and +3.1 %. Six observations in, the method is roughly unbiased.
3. **The prior's insistence that the week-39 fall was not a clean epidemiological decline is emphatically borne out.** Week 40's Mon–Fri flow is **+27.3 %** on cases and **+30.0 %** on deaths against the same days of week 39; North Kivu supplied more confirmations than Ituri on 2 October for the first time in the stretch read here.
4. **The "pair throughput with positivity" rule the prior introduced did exactly the work it was introduced for.** Week 39 was throughput +11.6 % at positivity −5.1 points (a widening net, read as a mild accelerant); week 40 is throughput −6.3 % at positivity +3.34 points (a narrowing net). The rule flips the sign cleanly and produces the largest single case-lane term this run (+0.12 d). **Kept unchanged.**
5. **The prior's refusal to squeeze the beyond-+4 tail toward zero is vindicated.** The 2026-08-30 AfroWHO item is **still entirely absent, 37 days after its data date**.

**What the prior got wrong or over-read, and what I changed.**
6. **The prior leaned on two consecutive on-time weekly WHO deliveries as evidence that the +1 lane is reliable, and used that to hold the lump shift down to 0.038.** The weekly layer has since **stalled completely**: no AfroWHO item after 2026-09-20, no report for the 27 September data date, 16 days elapsed. *Change:* the lump shift rises to 0.046 (cases) / 0.050 (deaths) and the L half-range to ±0.07 / ±0.08, and I no longer treat one or two on-time weekly deliveries as standing evidence of a reliable weekly lane — two deliveries is not a track record.
7. **The prior made the Ituri body carry-over queue (4 → 8 → 9 → 11) a headline death-lane signal.** It stopped growing (8, 5, 5, 4, 8), so that term flips from +0.07 d to −0.06 d. But the prior did **not** anticipate the **community-death share jumping 64.1 % → 69.2 %**, which is now the largest death-lane term (+0.14 d). *Change:* the death median lengthens for a second consecutive run, 8.67 → 9.19 d, and the death tail rises 0.073 → 0.086. The death lane remains the deteriorating one.
8. **The prior treated the 24-h verification jump to 96.2 % as the week's broad-based front-end accelerant.** Verification fell back to a pooled 89.95 %, and on 30 September collapsed to 57.9 % with >1 100 alerts left unverified — then recovered to 99.9 % within two days. *Change:* I now treat verification as a **volatile** indicator and weight single-day excursions at a fraction of their raw size (+0.06 d for a >1 100-alert one-day backlog), because the series shows such excursions clearing within days.
9. **The prior read contact follow-up as a national average.** It is now flat nationally (79.65 % → 79.14 %) while its **composition** moved: Ituri recovered 10 points and **North Kivu fell to 60.2 %** — i.e. the weakest province is now the growing one. *Change:* the contacts term is scored on the province-weighted picture (+0.05 d) rather than on the national mean, which would have scored it ≈ 0.
10. **Convention (the largest single change, §0).** The prior cut horizon 0 at the anchor; this run cuts it at `current_week_ending` as the specification states and as window-tiling requires. Worth **0.103 on cases and 0.076 on deaths** this run — more than every stage term combined. I report both numbers in the table above so the series can be read either way.

---

## 7. Uncertainties

* **The headline level is still largely a function of how much of the cohort week the anchor covers, and this run the anchor covers less of it than ever.** Five of seven reporting days are observed; **Saturday 3 and Sunday 4 October are projected** from six weeks of measured Mon–Fri shares (72.67 % cases, 70.19 % deaths, §2.1). If those two days under-deliver relative to the historical share, the true `unreported_this_week` is **higher** than 0.822 / 0.873; if a Saturday lump lands as it did on 26 September (+78 cases, +49 deaths), it is lower. This is the single largest contributor to the width of the horizon-0 bands and the reason they are wider than last run's.
* **No empirical delay distribution exists anywhere in the repo.** The 7.31-day case median and 9.19-day death median are inferred from pipeline stages plus Uganda's single measured 6-day interval and the outbreak-origin back-calculation. Onset dates were missing for **20.9 %** of DRC confirmed cases at the last published count (3 August), and no later update exists. Nothing in the repo lets me test the uniform-onset-within-week assumption; if onsets skew late in the week — plausible in a week whose Mon–Fri flow rose 27 % — w0 falls and `unreported_this_week` rises.
* **The week's two strongest stage signals point in opposite directions, and one week cannot discriminate.** A wider front-end net (alerts +12.2 %, validations +17.8 %, investigation 99 %, PoE 100 % functional) says more is being caught; a narrowing specimen net (throughput −6.3 % at positivity +3.34 points, specimens per validated suspect 1.17 → 0.933) says what is caught is being confirmed more slowly. The net is **+0.44 d** on the case median, and the 90 % band (0.712–0.910 on `unreported`, 0.016–0.091 on the case +4 residual) is what carries the disagreement.
* **A 16-day gap in the weekly layer is a genuinely new condition, and I may be over- or under-reacting to it.** Two prior absences resolved as 33-day and (still) 37-day backfills. If the weekly layer resumes inside the +1 window, `late_+1` could be 0.05–0.10 larger and `late_+3/+4` correspondingly smaller, **without changing `unreported_this_week` or `still_+4`** — which is exactly the L factor in §4.4, and why the `late` bands are wider than an S-only read would give.
* **The harmonisation lump is eleven weeks overdue and the visible pool has been dark for 24 days.** The last large dump was 22 July (+272 cases / +174 deaths); weeks 31–40 each show an identified batch share of essentially zero; Ituri's unallocated treatment-centre deaths were last published at **408 on 8 September** while growing at +21/day, and **no value exists for 9 September – 2 October anywhere in the repo**.
* **The death lane's further deterioration rests on one large signal and several small ones.** The community-death share's 5.2-point jump is large and clean; the swab-coverage fall (−3.3 points), the burial-coverage fall (−2.2 points), the Tshopo and Bas-Uélé zero-safe-burial days, the Beni morgue incident and the 24-day blackout are each within normal variation. Together they justify +0.51 d, but the death median remains the least robust number in the file.
* **The CDC/PEPFAR term is speculative.** The support end date (30 September) falls inside the cohort week and the repo describes it as affecting laboratory capacity important for outbreak detection, but **no measurement of the realised effect exists**. It carries +0.04 d of the case lane's +0.44 d; dropping it entirely would give 7.27 d and a headline of 0.821 rather than 0.822.
* **Geography: the periphery is quiescing while two provinces remain structurally invisible.** Twelve health zones at ≥42 days without a confirmed case (8 last week) and 13 more at 22–42 days is a genuine improvement. But **South Kivu transmits no alert data at all** and appears in no case table, **Haut-Uélé's entire alert table was zero on 29 September**, and four provinces transmit no point-of-entry data. Occurrences in zones with no channel enter the national count only as reporting matures, possibly after +4.
* **Confounders act in both directions.** A 26-laboratory network at >4 700 samples/day capacity running at 8.3 % utilisation, 12.2 % more alerts and 17.8 % more validations will simultaneously **accelerate catch-up and surface older backlog**, so late reports at +1/+2 will mix true week-40 cases with pre-week-40 cases; the fractions here are conditional on occurrence week and would be biased *low* on `late_+1` if a large share of the +1 inflow belongs to earlier weeks. Pulling the other way: Damas suspended for a fourth week with no recorded resumption, Nizi's IPC and safe-burial activities suspended for insecurity from 28 September, and persistent resistance at Mangala, Fataki, Nizi and Bomea.
* **No external cross-check exists for the cohort week.** The entire `data/web_research/` layer is frozen at 29 September and the WHO weekly layer at 20 September, so nothing independent corroborates the INSP daily series for 28 September – 2 October. Last run, WHO report 19 reconciled to the unit; this run there is nothing to reconcile against.
* **Scraper integrity is good this run, with one labelling disagreement.** Every value 27 September – 2 October matches the INSP sitrep narratives; all five days' provincial confirmations sum exactly to the national figure; all five days' community + CTE deaths reconcile exactly; provincial laboratory positives equal national confirmations on all five days. The one disagreement is the N°141 date label (metadata `date: 2026-10-01` and post URL `01-10-2026` against a PDF name and narrative of 2 October); resolved in favour of the processed series (§1, note 2). The residual issues are blank suspected-case columns on all week-40 rows.
* **Distinct from permanent undercount.** `still_unreported_+4` (cases **0.043**, deaths **0.086**) is the share of the **eventually-reported** cohort arriving *after* four weeks — very late reports, **not** never-reported cases. The detection-multiplier material (Africa CDC "three times", WHO "two to four times", Al Jazeera's ~7 % contact-listing figure) belongs to the separate underreporting task and is **not** used to set any number in this file.

---

## 8. Self-check

* Every fraction in `forecasts/future_underreporting/2026-10-06.csv` lies strictly in (0, 1); no 0.000 or 1.000 appears. Minimum 0.016 (cases `still_+4` lo90), maximum 0.942 (deaths `unreported` hi90).
* **18 rows + header**; 9 rows per metric (1 + 4 + 4); `country` = `DRC` on every row; header matches the specification exactly, in the order `lo90,lo80,lo70,lo60,lo50,lo40,lo30,lo20,lo10,median,hi10,hi20,hi30,hi40,hi50,hi60,hi70,hi80,hi90`; all fractions to 3 decimal places.
* `forecast_date` = 2026-10-06, `anchor_date` = 2026-10-02, `current_week_ending` = 2026-10-04 on every row.
* `horizon` = `0` on every `unreported_this_week` row and `+1`..`+4` on every other row; `horizon_week_ending` = 2026-10-04 at horizon 0 and 2026-10-11 / 2026-10-18 / 2026-10-25 / 2026-11-01 at +1..+4, matching `current_week_ending` + 7k.
* Median coherence, cases: 0.424 + 0.222 + 0.088 + 0.046 + 0.043 = 0.823 against `unreported` 0.822 — a 0.001 rounding gap, exact on the unrounded values (§4.3). Still chain 0.822 → 0.398 → 0.177 → 0.089 → 0.043 ✓, non-increasing ✓.
* Median coherence, deaths: 0.355 + 0.252 + 0.119 + 0.061 + 0.086 = **0.873** = `unreported` ✓ exactly. Still chain 0.873 → 0.518 → 0.266 → 0.146 → 0.086 ✓, non-increasing ✓.
* `still_unreported` is non-increasing in k and ≤ `unreported_this_week` **at every one of the 19 quantile columns** for both metrics — verified column by column. Cases lo90: 0.712 > 0.229 > 0.091 > 0.039 > 0.016 ✓; cases hi90: 0.910 > 0.595 > 0.308 > 0.168 > 0.091 ✓; deaths lo90: 0.782 > 0.331 > 0.164 > 0.089 > 0.048 ✓; deaths hi90: 0.942 > 0.716 > 0.417 > 0.250 > 0.157 ✓. This holds by construction because those bands are read off internally coherent S scenarios with only a monotone variance inflation applied.
* Ordering `lo90 ≤ lo80 ≤ … ≤ lo10 ≤ median ≤ hi10 ≤ … ≤ hi90` holds on all 18 rows — verified row by row.
* Every figure above traces to a file read in this run and listed in §1; every current-outbreak quantity (increments, weekday shares, alert and validation volumes, sample counts and positivity, contact-follow-up rates, burial and swab counts, report-history dates, laboratory-network size, health-zone counts) is quoted with its source file and, where the file is a single long line, the line number.
* All arithmetic was done by hand; no script was written or run, and no code was executed to produce any forecast value or intermediate quantity.
