# Turning-point / regime-change forecast — 2026 Bundibugyo (BDBV) outbreak, DRC (+ Uganda, closed)

**forecast_date:** 2026-09-08 (from run context; no clock available)
**Output:** `forecasts/turning_points/2026-09-08.csv` (80 data rows = 2 countries × 2 metrics × 5 events × 4 horizons)
**Prior companion:** `reasoning/2026-09-01_turning-point-forecast.md` (newest, used as a **prior, not a template**), with the
08-25 / 08-18 / 08-11 / 08-04 / 07-28 files as the longer series. Every number below was re-derived from the
refreshed repository data.

**Headline change versus the prior run — the decline has stopped and reversed.** The 1 September run read the
epidemic as an "established but shallow post-peak decline of roughly 8–12 % per week" and forecast whether that
decline would persist, stall, steepen or reverse. Six further reporting days (31 August – 5 September, SitReps
N°109–N°114) answer that question: **it has stalled and turned back up.** On the 7-day window ending at the
anchor, confirmed cases are **563 (30 Aug – 5 Sep) against 527 (23–29 Aug) and 569 (16–22 Aug)** — **+6.8 %**
after **−7.4 %**; on the Monday–Saturday alignment **504 against 457 and 493** — **+10.3 %** after **−7.3 %**.
There was **zero retrospective backfill** (504 = 6 604 − 6 100 to the unit), the **confirmed-per-validated-suspect
ratio rose 20.2 % → 22.3 %** on a slightly larger alert flow, and **North Kivu laboratory positivity doubled
(9.1 % → 18.1 %) on 17 % *fewer* samples per day** while the province's confirmations rose **~65–77 %**. Deaths
flattened rather than fell (**264 vs 269**, −1.9 %, after −15.1 % and −13.2 %). **The salient forecasting question
has therefore changed again: it is no longer "will the shallow decline persist?" but "is the plateau the floor,
or the base of a second wave whose engine is North Kivu?"**

This file forecasts **the probability that the shape of the reported curve changes** — a regime classification
(`continued_trend` / `plateau` / `peak_decline` / `reacceleration`) at four point-in-time snapshots. It is
**not** a forecast of case or death counts, of spillover, or of under-ascertainment.

---

## 1. Sources actually read in this repository

| Source | Path | What was taken from it |
|---|---|---|
| INSP daily national series (DRC) | `data/processed/DRC_numerical_data_daily.csv` | cumulative confirmed cases / deaths / recoveries and isolation load, rows **2026-08-03 → 2026-09-05**; the previously scrambled 08-23/25/27/29/30 rows, now **repaired** |
| INSP series provenance | `data/processed/DRC_numerical_data_daily_metadata.json` | GitHub series `latest_date` **2026-09-05** / `latest_value` **6 604** (cases), **3 175** (deaths), **1 548** (recoveries), **851** (isolation); `insp_fallback` for **SitRep N°114 (05-09-2026)**, four grid indicators found; the historical `insp_gap_fallbacks` and `parser_preferred_overrides` (08-05, 08-06, 08-08, 08-12/13/14, 08-16, 08-18, 08-21, 08-23, 08-25, 08-27, 08-29) |
| Spread summaries (INSP / WHO-AFRO / Africa CDC) | `data/spread-summaries/spread_summary.json` | authoritative daily national and provincial narrative to reporting day **2026-09-05** (SitRep N°109–N°114), with daily new cases, community/CTE death split, provincial split and health-zone count; **WHO external situation report 15 (data as of 2026-08-23)**; WHO SR14 (as of 2026-08-16); Uganda country record `status: "ended"`, `last_confirmed_case_date` **2026-06-21**; border-zone records (Aru, Ariwara, Mahagi, Mutwanga, Kayna) |
| Uganda MoH dashboard case series | `data/processed/uganda/numerical_data_uganda_cases.csv` | daily new / cumulative confirmed cases 2026-05-15 → **2026-07-28**; **zero every day from 2026-06-22** |
| Uganda MoH dashboard snapshot | `data/processed/uganda/numerical_data_uganda_numerical_values.csv` | rows 2026-07-21 and 2026-07-28; **`total_persons_tested` still 3 525** (frozen for a second consecutive week); 20 cases, 2 deaths, 0 admissions, 0 active contacts, 18 recoveries, 821/831 contacts completed, 5 465 travellers screened |
| Uganda metadata | `data/processed/uganda/numerical_data_uganda_metadata.json` | `dashboard_as_of_date` 2026-07-28, **"Updated 42 days ago"**, `case_series_end` 2026-07-28, 66 rows, `latest_total_persons_tested` 3 525 |
| NPI summaries | `data/npi-summaries/npi_summary.json` | **daily provincial laboratory throughput and positivity 25 August – 5 September**; daily alerts recorded / verified / validated-as-suspected 25 Aug – 5 Sep; national and provincial contact-follow-up numerator and denominator 31 Aug – 5 Sep; INSP's own flag on the 31 August alert spike; WHO's 22-laboratory / 3 036-samples-per-day capacity statement (23 Aug) |
| Pharma summaries | `data/pharma-summaries/pharma_summary.json` | INSP daily bed occupancy 24 Aug – 5 Sep (Ituri 978 beds, North Kivu 220 beds, Haut-Uele 120–128, Tshopo 25); North Kivu **128.2 % (30 Aug), 105.5 %, 118.6 %, 102.7 %, 107.7 %, 115.0 % (5 Sep)**; Ervebo campaign confined to **Tshopo and Bas-Uele** (1 834 vaccinated at 3 Sep; 500 at Buta by 5 Sep with a **stockout** and temporary suspension); saturated Ituri sites (Nizi, Bambu, Kigonze, Lolwa, Lita, CME Bunia) |
| Context summaries | `data/context-summaries/context_summary.json` | provincial laboratory positivity 25 Aug and 1 Sep; **Ituri point-of-control strike widening to 8 of 11 crossings on 2 September** then clearing on 4 September; Magambe (Haut-Uele) screening refusals (209 on 3 Sep); absconding of a confirmed patient at Katwa and refusal of transfer at Lubero (4 Sep); school-based interventions starting in North Kivu hotspot zones (3 Sep) |
| Web research — flexible | `data/web_research/flexible_summary.json` | sub-national hierarchical-Bayesian Rt for the week of 6 Aug (Ituri 0.91, North Kivu 1.23, Haut-Uele 1.79; Katwa 1.39); **school-reopening "introduction pressure" preprint** (national 10.97 expected infected school-age children, 2.5–97.5 % 5.56–20.97; top zones **Bunia, Rwampara, Nizi, Katwa, Nia Nia**); second IHR EC report (Rt 1.24 case-based / 1.55 mortality-based, true size 3–4× reported, growth "very high" at 12 Aug); WHO SEIRD 12-week Uganda importation probability **94.2 %**; **ECDC CDTR week 35: WHO declared the end of Uganda's outbreak on 25 August 2026**; isolation-leakage preprint (R0 3.67, leakage 0.034/day); Nextstrain narrative of 1 Sep (>700 genomes, Uganda = multiple independent introductions) |
| Web research — acceptance | `data/web_research/acceptance_summary.json` | **42 bodies in Ituri could not be tested because communities refused sampling**, and "more than seven deaths in ten in the preceding week occurred in the community" (RFI Telegram, 1 and 4 Sep); teachers at **Mambasa demanding suspension of classes** one week after the 1 September reopening (7 Sep); ≥43 deaths in a week from armed-group attacks in Mambasa territory (2 Sep) |
| Web research — effectiveness | `data/web_research/effectiveness_summary.json` | **"containment holding: re-infection of a cleared zone and a North Kivu surge"** — Kayna re-seeded (6 Sep), North Kivu +~16 % 30 Aug – 4 Sep and ~one third of national new cases, "sharp increase" (8 Sep); treatment-centre over-occupancy 31 Aug – 7 Sep incl. Lita holding suspected and confirmed together above 100 %; Rwampara reported quiet by Radio Okapi (5 Sep) — **contradicted by INSP, see §5** |
| Web research — other findings | `data/web_research/other_findings_summary.json` | **revised 180-day, US$1.3 bn multisectoral plan launched in Kinshasa 4 September**, justified on the grounds that "most deaths are occurring in communities among people never identified as contacts"; discrete incidents 30 Aug – 4 Sep (body removed from the Pawa CTE, assault at Kalunguta, absconding at Katwa, arson threat against the Katwa CTE, 10 of 24 Haut-Uele health areas mapped as resistance zones); wire-vs-national reporting lag of ~2 days around the 3 000-death mark; teachers' union (Syeco) strike colliding with the 1 September reopening |
| Mobility mirror description | `data/raw/bdbv2026_mobility_data/README_bdbv2026_mobility_data.md`, `manifest.json` | manifest `checked_at` **2026-07-27**; **no mobility layer covers 2026-08 or 2026-09** |
| Cross-border PoE volumes | `.../cross-border-movements/processed/cross_border__poe_passengers__static.csv` | 7 PoEs, **4 357** mean daily passengers into Uganda (Kamango/Busunga 1 308; **Mutwanga/Mpondwe 1 047**; Mahagi/Goli 593; Aru/Vurra 566; Ariwara/Odramacaku 448; Boga/Ntoroko 264; Binza/Busanza 131) |

**Reconciliation rule applied.** Cadences are never mixed. WHO weekly "as of Sunday" and the INSP daily
cumulative agree **exactly** wherever they overlap: 2026-07-26 (3 262 / 1 437), 2026-08-02 (3 802 / 1 707),
2026-08-16 (**5 021 / 2 378**, WHO SR14) and now 2026-08-23 (**5 584 / 2 680**, WHO SR15 — "563 new confirmed
cases and 302 new confirmed deaths since report 14", identical to the INSP week). Ministry-of-communication and
wire figures are **not** used: `other_findings_summary.json` documents AP/ABC/NBC copy of 2 September carrying
6 186 / 3 007 as "current" when the national bulletin for that day was 6 342 / 3 072, a ~2-day lag that would be
read as a change in the epidemic if mixed with national reporting.

**Data-integrity note — the combined CSV is usable again this week.** Every defect the 1 September run had to
work around in the newest week has been repaired in the refreshed file: 2026-08-23 now carries 5 584 / 2 680,
08-25 carries **5 713 / 2 744** (the narrative value, replacing the deviant 2 755), 08-27 carries 5 863 / 2 824,
08-29 carries 6 041 / 2 911 and 08-30 carries 6 100 / 2 950 / 1 383 in the correct columns. I re-verified the
whole analysis window **2026-08-16 → 2026-09-05** against the INSP daily narrative in `spread_summary.json`:
every daily cumulative difference equals the narrative's daily new confirmations and the narrative's
community + intra-CTE death split, to the unit (worked in §4.1). Residual defects (2026-08-05 blank,
2026-08-06/07 without recoveries) lie outside the analysis window. **`anchor_date` = 2026-09-05** (SitRep N°114,
a Saturday), the newest reliable reporting day; the anchor is **3 days stale** relative to `forecast_date`.

---

## 2. Countries included / excluded

**Included — DRC (active).** Last confirmed cases notified **2026-09-05** (82 new: Ituri 49, North Kivu 31,
Haut-Uele 2; no confirmation in Tshopo, South Kivu or Bas-Uele). **61 of 151** health zones across **six**
provinces (at 1 September: Ituri 28/36, North Kivu 15/34, Haut-Uele 6/13, Tshopo 7/23, South Kivu 1/34,
Bas-Uele 3/11 = 60; **Kayna (North Kivu) added on 4 September → 61**). Outbreak not closed. Geographic
extension **slowed but did not stop**: +3 zones in the week to 30 August, **+1** in the week to 5 September —
and the one addition, Kayna, is a **re-seeding of a zone previously considered cleared** (effectiveness file,
6 Sep). Note for the Uganda section: Kayna is inland Lubero territory, **not** a border zone.

**Included but FLAGGED — Uganda (formally closed three times over).** `spread_summary.json` records Uganda as
`status: "ended"` with `last_confirmed_case_date` **2026-06-21**; the Ministry of Health declared the outbreak
over on **28 July 2026**; and `flexible_summary.json` now carries the **ECDC Communicable Disease Threats Report
for week 35**, which states that **WHO declared the end of the outbreak on 25 August 2026** after 42 days
without a confirmed case. (The same entry flags that the IHR Emergency Committee report of 28 August instead
says "no new cases detected since 16 July 2026" — a date discrepancy, logged and not resolved.) WHO SR15 (data
as of 23 August) records Uganda at **38 consecutive days without a case**, status **controlled**.

Under my own inclusion rule ("active/ongoing transmission, **not formally closed**") Uganda fails and would be
dropped. I keep it in the CSV, **explicitly flagged**, because (a) the launching task names Uganda; (b) WHO's
IHR EC report still names re-introduction into Uganda as the leading cross-border risk; (c) comparability with
the six prior runs; (d) a re-introduction watch is more informative than silence. **Consumers who require the
strict "not formally closed" definition should drop the 40 Uganda rows.** For Uganda the only meaningful regime
change is a re-introduction.

**Excluded.**
- **France** — single imported case (physician, confirmed 24 June, recovered, discharged 4 July), no secondary
  transmission. Excluded as a single imported/recovered case.
- **Germany** — imported cases only (a US healthcare worker transferred 18 May, discharged 6 June; a second US
  humanitarian worker medevaced 13 July). No local chain. Excluded.
- **Czechia, United Kingdom, United Arab Emirates** — a transferred contact, a precautionary asymptomatic
  evacuation, and a travel-history alert with no cases. Excluded.
- **Kenya, South Sudan, Rwanda, Burundi, CAR** — preparedness / modelled-importation only, no cases. Excluded.
- **Ituri, North Kivu, Haut-Uele, Tshopo, South Kivu, Bas-Uele are provinces, not countries.** South Kivu has
  had no confirmed case since 29 May (WHO SR15: the only affected province **without** active transmission).
  Provincial status does not change country inclusion.

---

## 3. Framing

- **Reporting week-ending = Sunday**, verified against the newest situation reports: WHO's weekly external
  situation report **15** carries data as of **2026-08-23 (Sunday)**, report 14 as of 16 August, report 12 as of
  2 August, report 11 as of 26 July — all Sundays. INSP publishes daily (SitRep N°114 for reporting day
  5 September, posted 6 September).
- 2026-09-08 is a **Tuesday**; the last Sunday before it (6 September) is already past. **Horizons** — the next
  four Sunday week-endings on/after forecast_date: **+1 = 2026-09-13, +2 = 2026-09-20, +3 = 2026-09-27,
  +4 = 2026-10-04.**
- **Anchors.**
  - **DRC:** `anchor_date` **2026-09-05**, cumulative **6 604 confirmed cases / 3 175 confirmed deaths**
    (INSP SitRep N°114; recoveries 1 548; suspected cases in isolation 851; crude CFR 3 175/6 604 = **48.08 %**).
    `days_from_anchor` = **8 / 15 / 22 / 29**.
  - **Uganda:** `anchor_date` **2026-07-28**, cumulative **20 confirmed cases / 2 confirmed deaths**, 0 new
    cases, 0 admissions, 0 active contacts, 18 recoveries, **3 525 persons tested** (MoH dashboard as-of date,
    unchanged, "Updated 42 days ago"). `days_from_anchor` = **47 / 54 / 61 / 68**.
- The anchor is a **Saturday**, so the "anchor week" I measure is the 7 days to 5 September while the horizons
  are Sunday-ending. The one-day offset is immaterial for a week-over-week ratio and is stated rather than
  hidden; §4.2 reports both the Sunday-aligned and the Saturday-aligned series and they agree in sign and
  magnitude.
- Each horizon is a **snapshot**: the regime at `horizon_date` versus the anchor trajectory, not a cumulative
  "emerged by +k". Probabilities are therefore **not** forced monotone across +1→+4.

---

## 4. DRC — growth read with arithmetic

### 4.1 The daily series closes exactly, so the reversal is not a backfill artefact

Daily new confirmations from the CSV cumulative, reporting days 31 August – 5 September:
6 186−6 100 = **86**; 6 250−6 186 = **64**; 6 342−6 250 = **92**; 6 436−6 342 = **94**; 6 522−6 436 = **86**;
6 604−6 522 = **82**. Sum **504**; cumulative check 6 604 − 6 100 = **504** ✔.
Each of these equals the INSP narrative exactly: N°109 "86 new confirmed cases", N°110 "64", N°111 "92",
N°112 "94", N°113 "86", N°114 "82". **The retrospective component of the week is exactly 0 cases (0.0 %)** —
a third consecutive week with no backfill.

Daily confirmed deaths, same six days: 3 007−2 950 = **57**; 3 039−3 007 = **32**; 3 072−3 039 = **33**;
3 095−3 072 = **23**; 3 134−3 095 = **39**; 3 175−3 134 = **41**. Sum **225** = 3 175 − 2 950 ✔.
Narrative splits: (43+14), (25+7), (24+9), (17+6), (30+9), (32+9) = 57, 32, 33, 23, 39, 41 ✔.
**Community deaths 171, intra-CTE deaths 54.**

### 4.2 Cases — the decline has stopped and reversed

**A. Sunday-aligned weekly incidence** (the cadence the horizons use; the week to 26 July is shown with WHO's
272 retrospective cases stripped, as in every prior run). The week to 6 September is incomplete at the anchor
(six of seven days) and is shown as such.

| Week ending | Cumulative | New in week | Ratio | log ratio | Cases/day |
|---|---|---|---|---|---|
| 2026-07-26 | 3 262 | **567** (839 raw) | — | — | 81.0 |
| 2026-08-02 | 3 802 | 540 | 0.952 | −0.049 | 77.1 |
| 2026-08-09 | 4 381 | 579 | 1.072 | +0.070 | 82.7 |
| **2026-08-16** | **5 021** | **640 — peak week** | 1.105 | +0.100 | 91.4 |
| 2026-08-23 | 5 584 | 563 | 0.8797 | −0.128 | 80.4 |
| 2026-08-30 | 6 100 | 516 | 0.9165 | −0.087 | 73.7 |
| *2026-09-06 (6 of 7 days)* | *6 604 at 5 Sep* | *504 in 6 d* | *—* | *—* | ***84.0*** |

**B. Saturday-aligned 7-day windows (complete weeks, used for all arithmetic below).**

| 7-day window | New cases | Ratio vs previous | log ratio | Cases/day |
|---|---|---|---|---|
| 09–15 Aug | 4 945 − 4 294 = **651** | — | — | 93.0 |
| 16–22 Aug | 5 514 − 4 945 = **569** | 0.8740 | **−0.1346** | 81.3 |
| 23–29 Aug | 6 041 − 5 514 = **527** | 0.9262 | **−0.0767** | 75.3 |
| **30 Aug – 5 Sep (anchor)** | 6 604 − 6 041 = **563** | **1.0683** | **+0.0661** | **80.4** |

**C. Monday–Saturday alignment (removes the Sunday-effect asymmetry entirely).**
17–22 Aug: 84+103+82+85+83+56 = **493** (82.2/day). 24–29 Aug: 72+57+81+69+82+96 = **457** (76.2/day).
31 Aug – 5 Sep: 86+64+92+94+86+82 = **504** (84.0/day). Ratios **457/493 = 0.9270 (−7.3 %)** then
**504/457 = 1.1028 (+10.3 %)**. Same sign and larger magnitude than the 7-day window, so the reversal is **not**
an artefact of the weekday alignment.

**Derived parameters at the anchor.**
- **7-day:** 563/527 = 1.0683 → r = ln(1.0683)/7 = 0.06607/7 = **+0.00944/day**;
  **Rt proxy (Tg ≈ 14 d) = exp(0.06607 × 2) = exp(0.13214) = 1.14**; **doubling time = ln2/0.00944 = 73.4 days**.
- **Mon–Sat 7-day-separated:** r = ln(1.1028)/7 = **+0.01398/day**; **Rt proxy = exp(0.19572) = 1.22**;
  **doubling time = 49.6 days**.
- **14-day:** 563/569 = 0.9895 → r = ln(0.9895)/14 = **−0.000754/day**; **Rt proxy = exp(−0.01056) = 0.99**.
  **Over two weeks the national curve is flat.**
- **28-day (14-day blocks):** 23 Aug – 5 Sep = 6 604 − 5 514 = **1 090**; 9–22 Aug = 5 514 − 4 294 = **1 220**;
  ratio 0.8934 → r = ln(0.8934)/14 = **−0.00805/day**; **Rt proxy = 0.89**; halving time 86 days.
- **Weekly log ratios, ten Sunday-aligned weeks** (taking the week to 6 September at its projected ~+0.10, see
  below): +0.202, +0.067, +0.305, +0.209, −0.049, +0.070, +0.100, −0.128, −0.087, +0.100.
  Mean **+0.0789/week**; **SD 0.1378/week** (Σ squared deviations 0.17098, ÷9 = 0.019).
  Least-squares trend (x = 1…10, x̄ = 5.5): Σ(x−x̄)(y−ȳ) = **−2.1869**, Σ(x−x̄)² = 82.5 → slope
  **−0.02651/week²**, fitted value at the anchor week **−0.040** against an observed **+0.100**. The latest week
  therefore sits **~0.14 above** the decaying trend — a genuine departure, not a continuation.
- **Projection of the incomplete Sunday week.** Sundays in this series run 76 (16 Aug), 70 (23 Aug), 59
  (30 Aug). Adding 59–76 to 504 gives **563–580** for the week to 6 September against **516** — i.e. the
  Sunday-aligned week that closes one day after the anchor will almost certainly be **+9 % to +12 %**.

**D. Provincial decomposition — the reversal is one province.** (Mon–Sat, the only clean 6-day-to-6-day
comparison; provincial daily splits from the INSP narrative, cumulative-checked.)

| Province | 24–29 Aug | 31 Aug – 5 Sep | Change | Cumulative at 5 Sep |
|---|---|---|---|---|
| Ituri | 61+34+52+43+66+61 = **317** | 49+39+60+60+53+49 = **310** | **−2.2 %** | 5 326 / 2 398 (CFR 45.0 %) |
| **North Kivu** | 7+18+22+13+12+28 = **100** | 32+20+25+25+31+31 = **164** | **+64.0 %** | **1 000 / 659 (CFR 65.9 %)** |
| Haut-Uele | 3+5+5+11+4+7 = **35** | 5+4+5+9+2+2 = **27** | **−22.9 %** | — |
| Tshopo | 4 | 3 | — | — |
| Bas-Uele | 2 | 0 | — | — |
| **National** | **457** (458 by province sum; ±1 day-level attribution) | **504** | **+10.3 %** | **6 604 / 3 175** |

Cumulative checks: Ituri 5 326 − 5 016 = 310 ✔; North Kivu 1 000 − 836 = 164 ✔.
**North Kivu's share of new confirmations rose from 20.9 % (108/516 in the week to 30 August) to 32.5 %
(164/504); Ituri's fell from 70.0 % to 61.5 %.** On the Sunday-aligned cadence North Kivu ran 121 → 108 →
**~191 (164 × 7/6)** cases/week. Its 7-day-separated growth rate is r = ln(1.64)/7 = **+0.0707/day**,
**Rt proxy = exp(0.4947) = 1.64** — a hot, small-denominator signal, but the direction is unambiguous.
**Ituri, 82 % of the cumulative, is flat at ~51.7 cases/day; Haut-Uele is falling.** WHO SR15 anticipated this
composition shift: between the 21-day periods 13 July–2 August and 3–23 August, Ituri **−13.4 %** (share
84.0 % → 75.1 %), Nord-Kivu **+32.5 %** (12.9 % → 17.6 %), Haut-Uele **+122.2 %** (2.9 % → 6.7 %).

### 4.3 Deaths — the decline has flattened, and the composition has deteriorated

| 7-day window | New deaths | Ratio | log ratio | Deaths/day |
|---|---|---|---|---|
| 09–15 Aug | 2 325 − 1 960 = **365** | — | — | 52.1 |
| 16–22 Aug | 2 642 − 2 325 = **317** | 0.8685 | **−0.1410** | 45.3 |
| 23–29 Aug | 2 911 − 2 642 = **269** | 0.8486 | **−0.1643** | 38.4 |
| **30 Aug – 5 Sep (anchor)** | 3 175 − 2 911 = **264** | **0.9814** | **−0.0188** | **37.7** |

- **7-day:** r = ln(0.9814)/7 = **−0.00268/day**; **Rt proxy = exp(−0.03755) = 0.96**; halving time 258 days —
  i.e. **effectively flat**.
- **14-day:** 264/317 = 0.8328 → r = **−0.01306/day**; **Rt proxy = exp(−0.18288) = 0.83**; halving 53 days.
- **Sunday-aligned:** 367 (w/e 16 Aug, peak) → 302 → 270 → **225 in six days (37.5/day)**, i.e. the week to
  6 September will land at roughly **260–270**, flat against 270.
- **Composition, the most important structural change of the week.** Community post-mortem deaths **171** and
  intra-CTE deaths **54** in six days, against 171 and 99 in the previous seven. Per day: community
  24.4 → **28.5 (+16.8 %)**, intra-CTE 14.1 → **9.0 (−36.1 %)**. **The community share of confirmed deaths rose
  from 63.3 % to 76.0 %.** This is independently corroborated: RFI (1 and 4 September) reports "more than seven
  deaths in ten in the preceding week occurred in the community rather than in a care structure", and gives the
  first explicit count of **42 bodies in Ituri that could not be sampled because communities refused**.
- **Why the two components move oppositely.** The 54 intra-CTE deaths encode infections isolated 1–3 weeks
  earlier, i.e. the declining 640 → 563 → 516-case weeks — so their fall is arithmetically committed and is a
  *lagged* signal. The 171 community deaths are confirmed by post-mortem swab and are therefore
  **simultaneously new cases** (171 of the week's 504 confirmations, **33.9 %**), so they track the *current*,
  rising curve with no lag at all. **Three quarters of the death series now carries no case-to-death lag**,
  which tightens the coupling between the two metrics and means the death curve is increasingly a measure of
  post-mortem swabbing effort rather than of clinical outcome.
- **Crude cumulative CFR:** 47.99 % (23 Aug) → 48.36 % (30 Aug) → **48.08 %** (5 Sep). **The first fall of the
  series**, after increments of +1.31, +0.90, +0.63 and +0.37 pp.
- **Weekly deaths ÷ weekly cases:** 55.7 % (w/e 22 Aug) → 51.0 % (29 Aug) → **46.9 %** (5 Sep).
- **Recoveries:** 1 215 → 1 383 (23–30 Aug) = 168 in 7 d (24.0/day); 1 383 → 1 548 = **165 in 6 d (27.5/day)**.
  Rising.

**Read: cases have re-accelerated modestly (7-day +6.8 %, Mon–Sat +10.3 %, Rt proxy 1.14–1.22) while remaining
flat over 14 days (Rt proxy 0.99); deaths have flattened (−1.9 %, Rt proxy 0.96) with three quarters of them
now simultaneous with case confirmation. The anchor regime is a high plateau with a fresh upward tilt, whose
engine is North Kivu.**

### 4.4 Leading indicators — is the rise real, or a surveillance artefact? (This week: real.)

| Indicator | 25–30 Aug (6 d) | 31 Aug – 5 Sep (6 d) | Change |
|---|---|---|---|
| Alerts recorded / day | 2 371, 2 026, 2 033, 2 025, 1 830, 1 628 → **1 985.5** | 2 445, 1 705, 2 610, 1 792, 2 144, 1 628 → **2 054.0** | **+3.4 %** |
| Validated suspected cases / day | 390, 431, 400, 395, 320, 258 → **365.7** | 454, 348, 433, 345, 399, 286 → **377.5** | **+3.2 %** |
| **Confirmed ÷ validated suspected** | 444/2 194 = **20.2 %** | 504/2 265 = **22.3 %** | **+2.0 pp** |
| **Ituri laboratory positivity (new samples)** | 300/1 686 = **17.8 %** on **281.0** samples/day | 310/1 789 = **17.3 %** on **298.2** samples/day | **−0.5 pp on +6.1 % throughput** |
| **North Kivu laboratory positivity** | 83/911 = **9.1 %** on **182.2** samples/day | **164/905 = 18.1 %** on **150.8** samples/day | **+9.0 pp on −17.2 % throughput** |
| Haut-Uele laboratory positivity | 33/103 = **32.0 %** on 20.6/day | 27/147 = **18.4 %** on 24.5/day | **−13.6 pp on more samples** |
| Contacts to be followed (national) | 21 959 … 24 330 → mean **24 831** | 25 560, 18 784, 20 711, 24 497, 25 500, 23 880 → mean **23 155** | **−6.8 %** |
| Contact follow-up coverage | 84.6–87.3 % → mean **84.6 %** | 88.0, 89.0, 86.5, 88.5, 86.0, 85.7 → mean **87.3 %** | **+2.7 pp** |
| Ituri bed occupancy (978 beds) | 49.9–56.4 % | 53.6, 57.7, 44.4, 44.4, 50.6, **52.1 %** | flat, ~50 % |
| **North Kivu bed occupancy (220 beds)** | 94.2 → 103.9 → 105.5 → 107.3 % | **128.2, 105.5, 118.6, 102.7, 107.7, 115.0 %** | **permanently over capacity** |
| National suspected cases in isolation | mean **789.9** (24–30 Aug) | 830, 869, 770, 738, 817, 851 → mean **812.5** | **+2.9 %** |
| Affected health zones | 57 → 58 → 60 (+3) | 60 → **61** (+1, Kayna, a **re-seeded** zone) | slower, but re-seeding |

Four readings follow.

**First, the national uptick is epidemiological, not a testing artefact.** A testing-driven artefact produces
*rising* confirmations with *rising* throughput and *falling* positivity. The opposite happened: the
**confirmed-per-validated-suspect ratio rose 20.2 % → 22.3 %** on an alert flow that grew only 3.4 %, and
**North Kivu positivity doubled (9.1 % → 18.1 %) on 17 % fewer samples per day**. Rising yield on a shrinking
denominator means North Kivu's true rise is, if anything, **understated** by the reported curve. Ituri is
internally consistent the other way: throughput up 6.1 %, positivity essentially unchanged (17.8 % → 17.3 %),
cases flat.

**Second, the one alert anomaly is flagged in-repo and does not drive the result.** INSP itself recorded that
the 31 August jump "from 1 628 to 2 445 (+50.2 %), with a parallel rise in validated suspected cases from 258 to
454, was flagged as requiring verification of the completeness and of the reporting period" — i.e. a probable
weekend compilation catch-up. Confirmations on 31 August were 86, unremarkable against the week's 64–94 range,
so the anomaly sits in the denominator, not the numerator, and if anything it *deflates* the
confirmed-per-suspect ratio I use as evidence.

**Third, the counter-signals that would argue for a genuine downturn are confined to Ituri and Haut-Uele.**
Intra-CTE deaths −36 %, recoveries up to 27.5/day, CFR falling for the first time, weekly deaths ÷ cases down
to 46.9 %, Haut-Uele positivity 32.0 % → 18.4 % on higher throughput, WHO SR15 recording Ituri −13.4 % between
21-day periods with Mongbwalu −61.5 % and Nizi −34.8 %, Ituri beds at ~50 % of 978. **These are real and are why
`peak_decline` is not negligible.** But Ituri is flat, not falling, in the anchor week.

**Fourth, the response is not improving fast enough to bend the curve inside the window, and in North Kivu it
is losing ground.** North Kivu beds have been **over 100 % occupied every day since 26 August** (peak 128.2 %
on 30 August); a confirmed patient absconded at Katwa and another refused transfer at Lubero on 4 September; a
health team was assaulted at Kalunguta and a household refused decontamination in Butembo on 3 September; the
population threatened to burn the Katwa CTE under construction; **Kayna, a cleared zone, was re-seeded on
4 September**. In Ituri, **8 of 11 strategic points of control were on strike for non-payment on 2 September**
(4 on 3 September, cleared on 4 September), the Lita CTE was holding suspected and confirmed cases together
above 100 % occupancy, and **42 bodies went unsampled through community refusal**. The Ervebo campaign remains
confined to **Tshopo and Bas-Uele** (1 834 people at 3 September, then a **stockout and temporary suspension at
Buta on 5 September**) — two provinces contributing **3 of 504** confirmations in the anchor week — and the
vaccine is licensed for Zaire ebolavirus only. The **revised 180-day, US$1.3 bn plan launched on 4 September**
is a costed appeal, not money in hand, and cannot act inside four weeks.

---

## 5. DRC — confounders that can mimic (or mask) the turn

1. **One week is one week.** The weekly log-ratio SD in this series is **0.138**; the observed +0.066 (7-day) is
   inside 0.5 SD of a zero-growth process, and the Mon–Sat +0.098 is ~0.7 SD. The series produced −4.9 % then
   +7.0 % then +10.5 % in August. A single rising week after two falling ones is **not** proof that the peak of
   16 August has been undone.
2. **The 14-day and 28-day rates still point down or flat** (Rt proxies 0.99 and 0.89). Whether "now" is a
   plateau or a rising epidemic depends on the window chosen — this is the single largest framing uncertainty
   in the run and it is why `continued_trend` is centred slightly above zero rather than on the 7-day rate.
3. **Ascertainment is deteriorating in a way that biases the reported curve *down*.** 76.0 % of confirmed deaths
   are community post-mortem confirmations; **42 Ituri bodies were refused sampling**; the government's own
   justification for the new 180-day plan is that "most deaths are occurring in communities among people never
   identified as contacts". The IHR EC puts true size at **3–4× reported**, with only ~20 % of cases found
   through contact follow-up and 13 listed contacts per case. A partial reversal of refusal — or any active
   case-finding push under the new plan — would add cases without any transmission change and read as
   `reacceleration`.
4. **The contact denominator fell 6.8 % while coverage rose 2.7 pp.** A smaller, better-followed contact list is
   ambiguous: it can mean chains are being closed out, or that fewer contacts are being elicited per case. The
   provincial split favours the second reading in North Kivu, whose denominator rose steadily
   (8 293 → 9 034 → 9 060 → 9 491 → **10 163**) while Ituri's swung 7 932 → 13 839 → 11 339.
5. **Schools reopened on 1 September** across Ituri and North Kivu. The in-repo school-reopening preprint puts
   national "introduction pressure" at **10.97 infected school-age children (5.56–20.97)** and ranks **Bunia,
   Rwampara, Nizi, Katwa and Nia Nia** highest — four of the five in the two provinces that matter. With a
   ~14-day generation time plus reporting delay, any effect lands around **+2 and +3** (20 and 27 September).
   Complications: a national teachers' strike (Syeco) of uncertain compliance, reopening under AFC/M23
   authority in some areas, and **Mambasa teachers demanding suspension of classes on 7 September**.
6. **Backlog / harmonisation dumps.** None in the anchor week (cases and deaths both close to the unit), but the
   series has produced two (22 July, +369 in a day; 272 of 839 cases in the week to 26 July). The 31 August
   alert spike shows compilation catch-ups still occur.
7. **Death backfill and allocation.** With three quarters of deaths confirmed post-mortem, week boundaries are
   soft in both directions and the death series is partly a function of swabbing effort. North Kivu's provincial
   CFR is **65.9 %** against Ituri's **45.0 %**; the national CFR will drift upward mechanically as North Kivu's
   share of cases grows, independent of severity.
8. **Right-truncation and weekday effects.** The anchor is a **Saturday**; the Sunday that closes the horizon
   cadence (6 September) is not yet in the repository. I therefore report both alignments; both agree.
9. **In-repo sources disagree at health-zone level.** Radio Okapi (5 September) reports Rwampara "had recorded
   no new cases in the weeks before publication", while INSP records Rwampara at 7, 7, 6, 5, 3 new confirmations
   on 1–5 September. **INSP is the more authoritative source on the same dates and is used.** Flagged.
10. **Sub-national Rt is heterogeneous and partly supercritical.** The in-repo hierarchical-Bayesian preprint
    gives, for the week of 6 August, Ituri **0.91** (0.68–1.24), North Kivu **1.23** (0.87–1.72), Haut-Uele
    **1.79** (1.24–2.67), and Katwa **1.39** (0.85–1.99). A flat national curve can sit on top of a
    supercritical North Kivu — which is exactly what the anchor week shows.
11. **Institutional assessments still describe growth, not decline.** The IHR EC report (meeting 18 August,
    transmitted 28 August) rates growth "very high" as of 12 August with Rt **1.24** (case-based) and **1.55**
    (mortality-based); WHO SR14 says transmission "has not entered a clear declining phase"; WHO SR15 (23 August)
    describes "sustained transmission, high mortality and continued geographic expansion". No in-repo
    institutional source endorses a decline.
12. **Security and financing.** ≥43 deaths in a week from armed-group attacks in Mambasa territory (2 September);
    Ituri points of control on strike; 10 of 24 Haut-Uele health areas mapped as resistance zones; the
    US$1.3 bn plan unfunded. A financing or access interruption degrades transmission control and ascertainment
    simultaneously — a two-sided risk that can produce a false plateau followed by a real re-acceleration.
13. **No mobility layer covers the forecast window.** The manifest's `checked_at` is **2026-07-27**; the newest
    layers are April 2026 Flowminder relocations, the 24 May short-trip annex and 18 May PoE means. Nothing
    corroborates or refutes the school reopening or the North Kivu surge behaviourally.

---

## 6. DRC — regime definitions used, and why they moved again

**The reference regime has moved for the second week running, and this is a data-driven re-anchoring, stated
plainly.** On 1 September I anchored on "an established but shallow post-peak decline of 8–12 %/week". Six
further reporting days show that decline did not persist. **The reference regime as of 2026-09-05 is a high
plateau with a fresh upward tilt: ~563 confirmed cases and ~264 confirmed deaths in the 7 days to the anchor,
+6.8 % on cases (Rt proxy 1.14) and −1.9 % on deaths (Rt proxy 0.96) week-over-week, flat over 14 days
(Rt proxy 0.99), with Ituri flat, North Kivu +64 % and Haut-Uele −23 %.** Labels (ḡ = *average* weekly log
change of weekly incidence from the anchor week to the horizon week):

- `continued_trend` — the high plateau persists, flat to mildly rising: **ḡ ∈ (−0.06, +0.10)**, i.e. between
  about −5.8 % and +10.5 % per week. Width 0.16 ≈ 1.16 SD of the weekly noise, centred at **+0.02** — between
  the 14-day rate (≈0) and the 7-day rate (+0.066), because which is "now" is genuinely ambiguous (§5.2).
- `reacceleration` — a substantial upward break: **ḡ ≥ +0.10** (sustained growth ≳ 10.5 %/week, doubling
  ≤ ~50 days), or a discrete step (harmonisation dump; detection catch-up in Haut-Uele / Bas-Uele / Tshopo; the
  school effect; North Kivu generalising along the Beni–Butembo–Kasindi axis).
- `plateau` — the **soft downward inflection**: growth is extinguished and the curve rolls over into a shallow
  decline, **ḡ ∈ (−0.12, −0.06]** (about −5.8 % to −11.3 %/week). Also absorbs rise-then-fall-back and
  fall-then-rebound paths that net to a small decline.
- `peak_decline` — a **clear, sustained** post-peak fall: **ḡ ≤ −0.12** (≥ 11.3 %/week, halving ≤ ~41 days),
  with a "clear peak and sustained" shape discount applied (§6.1).

**Consequence for comparability, stated plainly.** DRC case `any_substantial_change` moves from the prior run's
0.53–0.61 to **0.46–0.60** — barely changed in aggregate, but its *composition* is transformed:
`reacceleration` goes from 0.11–0.16 to **0.23–0.37** and is now the largest change component at every horizon,
while `peak_decline` falls from 0.16–0.25 to **0.07–0.11**. That is the substantive news of this run. Readers
who wish to retain the older "expansion through 16 August" reference should read `continued_trend` (0.40–0.54)
as "the epidemic is neither clearly growing nor clearly declining"; on that convention
`any_substantial_change` would sit at ~0.85–0.95 at every horizon. The regime label describes the curve's shape
at the horizon **relative to now**, and "now" has moved.

**For `reacceleration`**
- **North Kivu +64 % week-on-week** (100 → 164 Mon–Sat; 121 → 108 → ~191 Sunday-aligned), Rt proxy 1.64, share
  of national cases 20.9 % → 32.5 %; **positivity 9.1 % → 18.1 % on 17 % fewer samples**; beds over 100 % every
  day since 26 August (peak 128.2 %); provincial CFR 65.9 %; preprint Rt 1.23 (Katwa 1.39); **Kayna, a cleared
  zone, re-seeded on 4 September**; absconding, assault, decontamination refusal and an arson threat in the
  province in the anchor week.
- **Schools reopened 1 September** with in-repo introduction pressure ranking Bunia, Rwampara, Nizi, **Katwa**
  and Nia Nia highest; effect lands at **+2/+3**.
- **Ascertainment is biased downward now** (42 refused post-mortem swabs; 76 % community deaths; true size
  3–4× reported), so a catch-up would add cases mechanically.
- Haut-Uele, Bas-Uele and Tshopo remain nearly unobserved (8–37 samples/day) with a preprint Rt of 1.79 in
  Haut-Uele; 10 of 24 Haut-Uele health areas are mapped resistance zones.

**For `continued_trend` (the plateau persists)**
- **Ituri, 82 % of the cumulative and 61.5 % of the anchor week, is flat** (−2.2 %) with positivity flat
  (17.8 % → 17.3 %) on rising throughput and beds at ~50 % of 978.
- The 14-day national rate is ~0 and the 28-day rate is −11 %; the ten-week least-squares slope is
  −0.0265/week².
- North Kivu's +64 % is a six-day, small-denominator burst that cannot be extrapolated; mechanically, if North
  Kivu grows 25 % and Ituri stays flat the national rate is +6.7 %/week, and if North Kivu grows 10 % and Ituri
  falls 5 % it is −1.2 %/week — both inside the `continued_trend` band.
- Capacity is large in Ituri and growing (MSF Beni centre; Lita, Nizi and Bambu extensions under way); the new
  180-day plan was launched 4 September; contact-follow-up coverage rose to 87.3 %.

**For `plateau` / `peak_decline` (a further turn down)**
- **Intra-CTE deaths −36 %** week-on-week; recoveries up to **27.5/day**; **CFR fell for the first time**
  (48.36 % → 48.08 %); weekly deaths ÷ cases 55.7 % → 51.0 % → **46.9 %**.
- **Haut-Uele −22.9 %** with positivity 32.0 % → 18.4 % on higher throughput.
- WHO SR15's 21-day comparison: Ituri **−13.4 %**, Mongbwalu 223 → 50 (**−61.5 %**), Nizi **−34.8 %** —
  susceptible depletion in the largest original foci is real.
- Epidemic age 4–6 months at +4; geographic diffusion slowed from +3 to +1 zones.
- Against: a decline driven by depletion in a few Ituri foci, with a supercritical province attached, typically
  flattens into a long tail rather than accelerating downward — which is why `plateau` exceeds `peak_decline`
  at every horizon from +2 onward.

### 6.1 Quantitative sanity check (cases)

Model the cumulative log change of weekly incidence from the anchor week to the horizon week,
G_k ~ N(m_k, s_k²). **Drift:** the anchor's +0.066 (7-day) shrunk toward the flat 14-day rate and toward the
−0.0265/week² long-run decay, with an upward nudge at +2/+3 for the school reopening and North Kivu — weekly
increments **+0.04, +0.03, +0.01, −0.01**, giving **m = +0.04, +0.07, +0.08, +0.07**. **Dispersion:** process
variance 0.138²= 0.019 per week compounding, plus drift uncertainty 0.075/week (raised from 0.065 last week
because the direction just reversed and the provincial dynamics are strongly divergent) —
s_k = √(0.019k + (0.075k)²) = **0.157, 0.246, 0.328, 0.407**.

Thresholds from §6: `reacceleration` G ≥ +0.10k (+0.10, +0.20, +0.30, +0.40); `continued_trend` lower bound
G > −0.06k (−0.06, −0.12, −0.18, −0.24); `peak_decline` G ≤ −0.12k (−0.12, −0.24, −0.36, −0.48).

| +k | m | s | P(reacc) | P(cont) | P(plateau) | P(peak, raw) |
|---|---|---|---|---|---|---|
| +1 | +0.04 | 0.157 | 1−Φ(0.382) = 0.351 | 0.649 − 0.262 = 0.387 | 0.262 − 0.154 = 0.108 | Φ(−1.020) = 0.154 |
| +2 | +0.07 | 0.246 | 1−Φ(0.529) = 0.299 | 0.701 − 0.220 = 0.482 | 0.220 − 0.104 = 0.116 | Φ(−1.260) = 0.104 |
| +3 | +0.08 | 0.328 | 1−Φ(0.671) = 0.251 | 0.749 − 0.214 = 0.535 | 0.214 − 0.090 = 0.124 | Φ(−1.342) = 0.090 |
| +4 | +0.07 | 0.407 | 1−Φ(0.810) = 0.209 | 0.791 − 0.223 = 0.568 | 0.223 − 0.089 = 0.135 | Φ(−1.350) = 0.089 |

Two adjustments, both documented:

(a) **"Clear peak and sustained" discount** on `peak_decline` — a low endpoint is necessary but not sufficient
for the shape to read as a decisive sustained decline, and the epidemic has just falsified one such reading.
Factors 0.70 / 0.78 / 0.85 / 0.90 (rising because more consecutive weeks make the shape unambiguous), residue
to `continued_trend`: peak → **0.108 / 0.081 / 0.076 / 0.080**; cont → 0.433 / 0.504 / 0.548 / 0.577.

(b) **Discrete upward-shock hazard**, taken from `continued_trend`, split ⅔ to `reacceleration` and ⅓ to
`plateau`. Components: harmonisation/compilation dump ~0.02 (flat); Haut-Uele / Bas-Uele / Tshopo detection
catch-up ~0.02 (flat); school reopening 0.01 / 0.03 / 0.04 / 0.03 (lands at +2/+3); North Kivu generalising
0.03 / 0.03 / 0.02 / 0.02. Gross 0.08 / 0.10 / 0.10 / 0.09, **halved to 0.03 / 0.04 / 0.04 / 0.035** to avoid
double counting against an already-fat Gaussian upper tail.

| +k | continued_trend | plateau | peak_decline | reacceleration |
|---|---|---|---|---|
| +1 | 0.403 | 0.118 | 0.108 | 0.371 |
| +2 | 0.464 | 0.129 | 0.081 | 0.325 |
| +3 | 0.508 | 0.137 | 0.076 | 0.278 |
| +4 | 0.542 | 0.147 | 0.080 | 0.232 |

Rounded → **DRC cases: 0.40 / 0.12 / 0.11 / 0.37 · 0.46 / 0.13 / 0.08 / 0.33 · 0.51 / 0.14 / 0.07 / 0.28 ·
0.54 / 0.15 / 0.08 / 0.23** (continued_trend / plateau / peak_decline / reacceleration).

**Why `reacceleration` falls across horizons while `plateau` rises.** These are endpoint comparisons on the
*average* weekly rate. One further week at ≥ +10.5 % is easy — North Kivu alone could deliver it — but four
consecutive weeks *averaging* ≥ +10.5 % requires the surge to generalise beyond one province and to survive the
susceptible depletion already visible in Mongbwalu and Nizi. Conversely, the further out one looks, the more
room there is for the North Kivu burst to burn through its susceptibles and for the curve to roll over. No
monotonicity is forced anywhere.

### 6.2 Quantitative sanity check (deaths)

Same structure. **Drift:** the intra-CTE component (−36 %) will keep falling for one to two weeks because it
encodes the declining 640 → 516-case weeks, while the community component (+17 %) tracks the rising case curve
— weekly increments **−0.02, 0.00, +0.02, +0.02**, giving **m = −0.02, −0.02, 0.00, +0.02**. **Dispersion:**
process SD 0.15/week (deaths are the noisier and more backfilled series), drift uncertainty 0.075/week →
s_k = √(0.0225k + (0.075k)²) = **0.168, 0.260, 0.344, 0.424**. **Bands are widened to ±0.10 around the drift**
(`continued_trend` ḡ ∈ (−0.11, +0.09); `plateau` ḡ ∈ (−0.17, −0.11]; `peak_decline` ḡ ≤ −0.17;
`reacceleration` ḡ ≥ +0.09) precisely because the death series is noisier — a larger move is required before it
counts as a change of regime rather than measurement noise.

| +k | P(reacc) | P(cont) | P(plateau) | P(peak, raw) |
|---|---|---|---|---|
| +1 | 1−Φ(0.656) = 0.256 | 0.744 − 0.296 = 0.448 | 0.296 − 0.186 = 0.110 | Φ(−0.894) = 0.186 |
| +2 | 1−Φ(0.770) = 0.221 | 0.779 − 0.221 = 0.558 | 0.221 − 0.109 = 0.112 | Φ(−1.232) = 0.109 |
| +3 | 1−Φ(0.786) = 0.216 | 0.784 − 0.169 = 0.615 | 0.169 − 0.069 = 0.100 | Φ(−1.484) = 0.069 |
| +4 | 1−Φ(0.801) = 0.212 | 0.789 − 0.139 = 0.650 | 0.139 − 0.050 = 0.089 | Φ(−1.650) = 0.050 |

Adjustments: (a) the same shape discount 0.70/0.78/0.85/0.90 with residue to `continued_trend`; (b) a discrete
shock of 0.025/0.03/0.03/0.03 (death reconciliation/backfill — 174 deaths were attached retrospectively in one
July week; a reversal of the post-mortem-swab refusals; North Kivu's 65.9 % provincial CFR taking a larger
share), split ⅔ / ⅓; (c) **`peak_decline` capped at the case value at +1 and +2** so that no death component
exceeds its case counterpart (§8 self-check), the excess returned to `continued_trend`.

Rounded → **DRC deaths: 0.50 / 0.12 / 0.11 / 0.27 · 0.56 / 0.12 / 0.08 / 0.24 · 0.59 / 0.11 / 0.06 / 0.24 ·
0.62 / 0.10 / 0.05 / 0.23**.

---

## 7. Uganda — read with arithmetic

**Anchor (2026-07-28):** cumulative **20 confirmed cases, 2 confirmed deaths**, 0 new cases, 0 admissions,
0 active contacts, 821 of 831 listed contacts having completed 21-day follow-up, 18 recoveries, **3 525 persons
tested**. Outbreak declared over by the Ministry of Health on **28 July 2026** and **declared ended by WHO on
25 August 2026** (ECDC CDTR week 35) after 42 days without a confirmed case. WHO SR15 (data as of 23 August)
records **38 consecutive days without a case** and status **controlled**.

- **Cumulative test positivity:** 20/3 525 = **0.567 %** (0.806 % on 2 482 tests three runs ago; 0.89 % on 2 242
  at 13 July; 1.2 % on 1 787 at 2 July) — falling positivity as volume grew.
- **Incidence:** 20 cases 15 May – 21 June, then **0 new cases on every one of the 37 days 22 June – 28 July**
  in the case series, and no case reported anywhere in the repository since. r = 0; observed Rt of the local
  chain 0; doubling/halving time undefined.
- **Clock:** **79 days** since the last confirmed case at `forecast_date`; **105 days** at +4.
- **Dashboard caveat.** `dashboard_as_of_date` is still 2026-07-28 and the metadata now reads **"Updated 42 days
  ago"**; `total_persons_tested` has been **frozen at 3 525 for a second consecutive week**. The dashboard
  supplies no fresh negative evidence; the WHO declaration and the absence of any Ugandan case in the daily
  INSP/Africa CDC briefs through 5 September, and in web research accessed 8 September, do.
- **Genomic context:** the Nextstrain narrative of 1 September attributes Uganda's cases to **multiple
  independent introductions from DRC** with limited local transmission (16 sequenced of 20 cases) — i.e. the
  historical hazard was importation-dominated, which is the hazard being priced here.

**Importation pressure (quantified from the repo).**
- `cross_border__poe_passengers__static.csv`: 7 PoEs, **4 357** mean daily passengers into Uganda;
  Kamango/Busunga 1 308; **Mutwanga/Mpondwe 1 047**; Mahagi/Goli 593; Aru/Vurra 566; Ariwara/Odramacaku 448.
- **Border-zone status this week (from `spread_summary.json`):** **Mutwanga active, last confirmed case
  31 August** (1 047 passengers/day, the Kasindi–Mpondwe corridor); **Aru active, last case 28 August**
  (566/day); Ariwara active but quiescent, last case 17 August; **Mahagi silent since 27 July**. No *new* border
  zone was affected in the anchor week (the only addition, Kayna, is inland Lubero).
- **The direction of pressure changed this week.** North Kivu — the province that feeds Mutwanga/Mpondwe via
  Beni, Butembo and Katwa — grew **~64–77 %** and now supplies a third of national cases; the national curve is
  no longer declining. That argues the hazard **up**. Against it: a further zero week for Uganda, and a formal
  42-day WHO clearance with active surveillance behind it.
- **Model hazard.** WHO stochastic SEIRD (Lancet ID, 25 June): 12-week Uganda importation probability
  **94.2 %** → weekly hazard 1 − 0.058^(1/12) = 1 − exp(−0.23728) = **0.211/week**.
- **Empirical hazard.** **0 importations detected in the 75 days (10.714 weeks) 22 June – 5 September.**
  Jeffreys Beta(0.5, 0.5): mean weekly hazard 0.5/(10.714 + 1) = **0.043**; 95 % upper bound
  1 − 0.05^(1/10.714) = 1 − exp(−0.27962) = **0.244**.
- **Central estimate ≈ 0.10/week**, between the empirical 0.043 and the modelled 0.211, weighted toward the
  empirical (eleven zero weeks with screening, two border mobile laboratories at Bwera and Arua, Uganda
  operating laboratory/treatment support at Aru and Kasenyi inside DRC) but nudged **up** from the prior run's
  0.09 for the North Kivu surge on the Mpondwe corridor and the end of the national decline.
- **Exposure window.** The last negative observation is 5 September (no Ugandan case in any in-repo daily brief
  through the anchor, web research accessed 8 September). Allowing ~4 days from event to confirmation and
  publication, the unobserved-hazard windows to each horizon are **4 / 11 / 18 / 25 days = 0.571 / 1.571 /
  2.571 / 3.571 weeks**: 1 − exp(−0.10 w) = **0.056 / 0.145 / 0.227 / 0.300**.
- **Reporting-visibility / detection discount ≈ 0.60** (covers both non-detection within the horizon and
  reporting lag; a re-introduction after a WHO end-of-outbreak declaration would be highly newsworthy, but the
  dashboard has been frozen for 42 days and the in-repo detection cascade for this virus has run long):
  → **0.033 / 0.087 / 0.136 / 0.180**, rounded (with a small floor for the WHO-vs-MoH bookkeeping route) to
  **0.04 / 0.09 / 0.14 / 0.18**.
- **Conditional on a detected importation**, P(single contained case with no onward spread) → `plateau`;
  P(sustained onward transmission) → `reacceleration`; P(flare that clearly peaks and declines inside the
  window) → `peak_decline`. Mix 0.60/0.25/0.15 at +1 shifting to 0.46/0.42/0.12 at +4 — a chain seeded late in
  the window will not yet *look* sustained, so early horizons load onto `plateau`. Uganda's earlier episode did
  generate secondary transmission (5 locally acquired of 20; 4 health-worker infections), which is why
  `reacceleration` is not negligible at the far horizons.

**Regime definitions used for Uganda** (necessary because a plateau at exactly zero is indistinguishable from
continued quiescence, and the country is closed):
- `continued_trend` = zero-incidence quiescence persists; the outbreak stays closed.
- `reacceleration` = renewed **sustained** transmission — a re-introduction generating onward cases.
- `plateau` = the curve steps off zero to a very low non-zero level and flattens — a single detected
  re-introduction contained with no onward spread.
- `peak_decline` = a flare that clearly peaks and then declines within the window.

**Uganda deaths.** Confirmed deaths have stood at 2 since Africa CDC's 28 May report — no new death for
~14 weeks. Uganda's outcome mix is 18 recoveries of 20 cases (CFR 10.0 %) against DRC's 48.1 %. A death-regime
change requires a new case *and* survival of the 1–2-week illness-to-death interval, so
P(death change) ≈ P(case change) × ~0.35–0.40. The floor of 0.01 per component is not zero because of a **live
bookkeeping route**: WHO counts Uganda at 21 cases / 3 deaths (including 1 probable) while MoH / Africa CDC
count 20 / 2, so a reconciliation could move the reported death count with no transmission at all.

---

## 8. Probabilities and the reasoning per cell

**DRC, cases** — `continued_trend` **0.40 → 0.46 → 0.51 → 0.54**; aggregate change **0.60 → 0.54 → 0.49 →
0.46**. `reacceleration` **0.37 → 0.33 → 0.28 → 0.23** is the **largest change component at every horizon and
the headline revision of this run** (prior: 0.11–0.16): it is carried by North Kivu at +64 % with positivity
doubling on fewer samples and beds permanently over capacity, by a re-seeded Kayna, by the 1 September school
reopening landing at +2/+3 with Bunia, Rwampara, Nizi and Katwa top-ranked for introduction pressure, and by a
downward-biased ascertainment base (42 refused post-mortem swabs; 76 % community deaths) that could catch up
abruptly. It decays across horizons because a *four-week average* of ≥ +10.5 %/week requires the surge to
generalise beyond one province. `continued_trend` (the high plateau persists) is modal from +2 onward and rises
across horizons because averaging over more weeks damps single-week noise, and because Ituri — 82 % of the
cumulative — is flat with flat positivity on rising throughput. `plateau` **0.12 → 0.13 → 0.14 → 0.15** rises
mildly: a soft roll-over into a shallow decline becomes more available the further out one looks, as the North
Kivu burst exhausts itself. `peak_decline` **0.11 → 0.08 → 0.07 → 0.08** collapses from the prior run's
0.16–0.25: a clear, sustained ≥ 11 %/week fall now requires reversing a *rising* week first, and the only
provinces delivering falls are Haut-Uele (27 cases) and, on WHO's 21-day comparison, parts of Ituri.

**DRC, deaths** — `continued_trend` **0.50 → 0.56 → 0.59 → 0.62**; aggregate change **0.50 → 0.44 → 0.41 →
0.38**, below the case figures at every horizon (0.50 ≤ 0.60; 0.44 ≤ 0.54; 0.41 ≤ 0.49; 0.38 ≤ 0.46) and with
every component also ≤ its case counterpart. `continued_trend` is *higher* than on the case side for a
mechanical reason: the death curve is already flat (−1.9 %), the intra-CTE component (−36 %) is committed to
falling for another one to two weeks by the case declines of mid-August, and the community component (+17 %)
is committed to rising with the current case curve — the two partly cancel, which is the definition of a
persistent plateau. `reacceleration` **0.27 → 0.24 → 0.24 → 0.23** is nearly flat across horizons because
**76.0 % of confirmed deaths are now simultaneous with case confirmation**, so a case re-acceleration
translates into deaths with almost no lag; it is further supported by North Kivu's **65.9 %** provincial CFR
against Ituri's 45.0 % as North Kivu's share of cases grows, and by the demonstrated habit of attaching earlier
deaths retrospectively (174 in one July week). `peak_decline` **0.11 → 0.08 → 0.06 → 0.05** and `plateau`
**0.12 → 0.12 → 0.11 → 0.10** both decay: with the community share at three quarters, the death series can no
longer fall independently of cases, and cases are not falling.

**Uganda, cases** — `continued_trend` **0.96 → 0.91 → 0.86 → 0.82**; aggregate change **0.04 → 0.09 → 0.14 →
0.18**, tracking a ~0.10/week re-introduction hazard over unobserved windows of 0.57/1.57/2.57/3.57 weeks,
discounted 0.60 for detection and reporting visibility. Within it, `plateau` (a single contained
re-introduction) 0.02 → 0.08 and `reacceleration` (sustained renewed transmission) 0.01 → 0.08, the mix
shifting toward `reacceleration` at the far horizons because a chain seeded early has time to declare itself;
`peak_decline` 0.01 → 0.02. **Marginally above the prior run at the two overlapping dates** (prior: 0.13 for
20 Sep, 0.17 for 27 Sep; now 0.09 and 0.14 — *below*, because the prior run's horizons were one week earlier
and its unobserved windows correspondingly longer at the same calendar date; on a like-for-like weekly-hazard
basis the hazard was **raised** from 0.09 to 0.10/week). The upward revision to the hazard is driven by North
Kivu's surge on the Mpondwe corridor (1 047 passengers/day) with **Mutwanga active to 31 August**, and by the
end of the national decline; the offsets are an eleventh consecutive zero week, the formal WHO clearance of
25 August, and the absence of any *new* border zone. These are *reported*-curve probabilities: the MoH
dashboard's as-of date has not moved for 42 days and its testing counter is frozen, so an unreported
re-introduction is a live possibility this forecast deliberately does not score.

**Uganda, deaths** — `continued_trend` **0.97 → 0.96 → 0.95 → 0.93**; aggregate change **0.03 → 0.04 → 0.05 →
0.07**, always at or below the case values (0.03 ≤ 0.04; 0.04 ≤ 0.09; 0.05 ≤ 0.14; 0.07 ≤ 0.18), reflecting
Uganda's 10 % CFR plus the WHO-vs-MoH 3-versus-2 bookkeeping route.

Nothing is set at 0.00 or 1.00.

**Change versus the 2026-09-01 prior, and why.** The prior run put DRC case `any_substantial_change` at
0.53–0.61 with `continued_trend` (= "the shallow decline persists") modal at 0.39–0.47, `peak_decline`
0.16–0.25 and `reacceleration` 0.11–0.16. Five facts drive this revision:
(i) **the decline did not persist** — 563 confirmed cases in the 7 days to 5 September against 527 and 569,
+6.8 %, and +10.3 % on the Mon–Sat alignment, with **exactly zero retrospective additions**;
(ii) **the reversal is one province** — North Kivu +64 %, share 20.9 % → 32.5 %, Rt proxy 1.64, while Ituri is
flat and Haut-Uele is down 23 %;
(iii) **the discriminators say it is real** — North Kivu positivity 9.1 % → **18.1 % on 17 % fewer samples**,
confirmed-per-validated-suspect 20.2 % → 22.3 %, beds over 100 % every day since 26 August, a **cleared zone
(Kayna) re-seeded**;
(iv) **deaths stopped falling** (264 vs 269, −1.9 %, after −15.1 % and −13.2 %) and their composition
deteriorated sharply — community share 63.3 % → **76.0 %**, intra-CTE −36 %, with **42 Ituri bodies refused
sampling**;
(v) **the dated upward shock has now occurred** — schools reopened on 1 September, its epidemiological effect
falls at +2/+3, and Mambasa teachers were already demanding suspension by 7 September.
Consequently the **reference regime is reset to "high plateau with an upward tilt"** (§6); `reacceleration`
rises from 0.11–0.16 to **0.23–0.37** and becomes the modal change component; `peak_decline` falls from
0.16–0.25 to **0.07–0.11**; `plateau` is re-specified as the *soft downward inflection* at 0.12–0.15; and
Uganda's weekly hazard is raised from 0.09 to 0.10.

---

## 9. Leading indicators to watch before the next run

1. **The week to 13 September on the 7-day cumulative.** 651 → 569 → 527 → **563**. A week ≥ ~625 would
   establish `reacceleration`; ~530–620 would confirm `continued_trend`; ~500–530 would say `plateau`;
   ≤ ~500 would reinstate `peak_decline`. Read the **Sunday-aligned** week to 6 September first: it should land
   at 563–580 against 516, and if it lands **below 540** the Mon–Sat reading of this run was a weekday artefact.
2. **North Kivu, first and foremost.** 121 → 108 → ~191 cases/week; positivity 9.1 % → 18.1 % on 150.8
   samples/day; beds 220 at 102.7–128.2 %; cumulative crossed **1 000 cases** on 5 September; Kayna re-seeded.
   Watch (a) whether positivity stays near 18 % **and** throughput recovers toward 185/day — that would confirm
   the surge on a proper denominator; (b) Katwa, Butembo, Beni, Musienene, Kalunguta and Lubero zone counts;
   (c) whether the Matanda and Musienene CTE works come on line.
3. **Ituri's flat line.** 361 → 310 cases per equivalent week; positivity 17.8 % → 17.3 % on 298 samples/day;
   beds ~50 % of 978. Two consecutive weeks below ~270 would restore a national decline regardless of North
   Kivu; two weeks above ~340 would make `reacceleration` the modal regime outright.
4. **The post-mortem-swab refusal count.** 42 untested bodies in Ituri is the first explicit figure in this
   repository and has no denominator. If it grows, the reported curve is being suppressed and both metrics
   understate; if refusals are resolved, expect a mechanical jump that must **not** be read as transmission.
5. **The school-reopening signal, due from ~15 September.** Watch school-based alerts and case upticks in
   **Bunia, Rwampara, Nizi, Katwa and Nia Nia** (the preprint's top five), the Syeco strike's actual
   compliance, and whether the Mambasa suspension demand spreads.
6. **The confirmed-per-validated-suspect ratio.** 25.0 % (16–22 Aug) → 20.2 % (25–30 Aug) → **22.3 %**
   (31 Aug – 5 Sep). Continuing up on a stable alert flow is the cleanest confirmation that the rise is
   epidemiological; falling back below 20 % while confirmations rise would point to a widened case definition.
7. **Haut-Uele, Bas-Uele and Tshopo.** Haut-Uele positivity fell 32.0 % → 18.4 % on 24.5 samples/day and its
   cases fell 23 %, but 10 of its 24 health areas are mapped resistance zones and 209 screening refusals were
   recorded at Magambe on 3 September. A sudden appearance of these provinces would read as `reacceleration`
   with no transmission change.
8. **Any retrospective reconciliation.** Read WHO's next weekly report (SR16, data as of 30 August, and SR17)
   and Africa CDC's briefs for a "retrospective data reconciliation" figure **before** computing any
   week-over-week ratio. The last three weeks each carried 0.
9. **Ervebo reaching the epicentre.** Deployment is still confined to Tshopo and Bas-Uele (1 834 vaccinated at
   3 September; Buta **stocked out** on 5 September). Any extension to Ituri or North Kivu — and any BDBV
   efficacy signal, cross-protection being unproven — would be the first genuine downward force in the window.
10. **Funding of the US$1.3 bn 180-day plan** launched 4 September: how much is committed, and whether responder
    pay reaches the Ituri points of control (8 of 11 struck on 2 September) and the CME Bunia hygienists.
11. **Uganda**: any new confirmed case; whether the MoH dashboard's as-of date or its testing counter resumes
    moving (frozen at 28 July / 3 525 for 42 days); and any alert at **Mutwanga/Mpondwe** (active DRC side to
    31 August), Kamango/Busunga, Aru/Vurra, Mahagi/Goli or Ariwara/Odramacaku.

## 10. Key uncertainties

- **The reversal rests on one week, and the framing depends on the window.** The 7-day rate is +6.8 %, the
  14-day rate is ≈0 and the 28-day rate is −11 %. Weekly log ratios in this series have SD 0.138, so +0.066 is
  inside 0.5 SD of a zero-growth process. If the next week reverts to ~520, this run's `reacceleration` mass
  will have been too high.
- **The anchor is a Saturday and the horizon cadence is Sunday.** The week that closes one day after the anchor
  is not in the repository. I report both alignments and they agree, but the Sunday-aligned week to
  6 September is a *projection* (563–580) and is used only to check the sign.
- **The rise is a single-province phenomenon on small denominators.** North Kivu's +64 % is 64 additional cases
  over six days. It is corroborated by positivity, occupancy and re-seeding, but it is not yet a national
  regime and could burn out inside one generation interval.
- **Ascertainment is deteriorating and is biased downward.** 76.0 % of confirmed deaths are community
  post-mortem confirmations; 42 Ituri bodies were refused sampling; the IHR EC puts the true epidemic at
  **3–4×** reported with only ~20 % of cases found through contact follow-up. A fall or rise in *reported* cases
  is a movement in an unknown fraction of an unknown total; this forecast scores the reported curve only.
- **No in-repo institutional source has yet assessed the newest week.** WHO SR15 stops at 23 August and the IHR
  EC assessment at 12 August; both describe sustained transmission and continued expansion, neither covers the
  reversal. The strongest same-period corroboration is two Telegram-relayed news channels, graded medium
  confidence.
- **In-repo sources conflict at health-zone level** (Radio Okapi's "no new cases at Rwampara" against INSP's
  7/7/6/5/3 on 1–5 September), and wire copy runs ~2 days behind national bulletins around the 3 000-death
  mark. INSP/WHO are used throughout; the conflicts are flagged, not resolved.
- **The death series is now three-quarters simultaneous with cases**, so it provides much weaker independent
  confirmation of a case-side regime than a properly lagged death curve would, and its week boundaries are soft
  in both directions.
- **Sub-national Rt is heterogeneous** — Ituri 0.91, North Kivu 1.23, Haut-Uele 1.79, Katwa 1.39 for the week of
  6 August in the in-repo hierarchical-Bayesian preprint — so a flat national curve can and does sit on top of
  supercritical transmission.
- **My +4 horizon exceeds the defensible range identified in-repo.** The 30 July forecast-evaluation preprint
  concludes 21 days, not 28, is the longest routine operational horizon supportable by this outbreak's history.
- **The `continued_trend` / `plateau` / `peak_decline` / `reacceleration` boundaries are judgement-laden and
  were re-specified this week** because the reference regime moved from "shallow post-peak decline" to "high
  plateau with an upward tilt". §6 states the alternative anchoring and its consequence
  (`any_substantial_change` ~0.85–0.95 on an "expansion" convention). Two re-specifications in two weeks is
  itself a signal that the epidemic is at an inflection and that regime labels are unstable here.
- **Uganda's importation hazard is bracketed only loosely** (0.043/week empirical vs 0.211/week modelled, a
  factor of 4.9), its post-declaration surveillance intensity is undocumented, and its dashboard has been frozen
  for 42 days — so the gap between "a re-introduction occurs" and "a re-introduction appears in the reported
  series" is wide and only crudely priced (a 0.60 factor).
- **No mobility data covers the forecast window.** Newest layers: April 2026 relocations, 24 May short-trip
  annex, 18 May PoE means (manifest checked 27 July). Nothing covers August, September or the school reopening.
- The anchor is **3 days stale for the DRC** and **42 days stale for Uganda** relative to `forecast_date`.

## 11. Self-check

- `continued_trend + any_substantial_change = 1` at all 16 (country, metric, horizon) cells. Verified exactly:
  DRC cases 0.40+0.60, 0.46+0.54, 0.51+0.49, 0.54+0.46; DRC deaths 0.50+0.50, 0.56+0.44, 0.59+0.41, 0.62+0.38;
  Uganda cases 0.96+0.04, 0.91+0.09, 0.86+0.14, 0.82+0.18; Uganda deaths 0.97+0.03, 0.96+0.04, 0.95+0.05,
  0.93+0.07.
- `any_substantial_change = plateau + peak_decline + reacceleration` at all 16 cells. Verified exactly:
  DRC cases 0.12+0.11+0.37=0.60, 0.13+0.08+0.33=0.54, 0.14+0.07+0.28=0.49, 0.15+0.08+0.23=0.46;
  DRC deaths 0.12+0.11+0.27=0.50, 0.12+0.08+0.24=0.44, 0.11+0.06+0.24=0.41, 0.10+0.05+0.23=0.38;
  Uganda cases 0.02+0.01+0.01=0.04, 0.05+0.01+0.03=0.09, 0.07+0.02+0.05=0.14, 0.08+0.02+0.08=0.18;
  Uganda deaths 0.01+0.01+0.01=0.03, 0.02+0.01+0.01=0.04, 0.02+0.01+0.02=0.05, 0.03+0.01+0.03=0.07.
- All probabilities in [0, 1], two decimals, none equal to 0.00 or 1.00.
- Death regime-change ≤ case regime-change at every horizon: DRC 0.50 ≤ 0.60, 0.44 ≤ 0.54, 0.41 ≤ 0.49,
  0.38 ≤ 0.46; Uganda 0.03 ≤ 0.04, 0.04 ≤ 0.09, 0.05 ≤ 0.14, 0.07 ≤ 0.18. **Each component is also ≤ its case
  counterpart at every horizon** (DRC peak_decline was explicitly capped at +1 and +2 for this reason, §6.2c).
- 40 rows per country, 80 data rows plus header; header matches the required schema exactly.
- No monotonicity forced: DRC case `reacceleration` falls (0.37, 0.33, 0.28, 0.23) while `plateau` rises
  (0.12, 0.13, 0.14, 0.15) and `peak_decline` falls then ticks up (0.11, 0.08, 0.07, 0.08); DRC death
  `reacceleration` is essentially flat (0.27, 0.24, 0.24, 0.23) while `plateau` falls (0.12, 0.12, 0.11, 0.10);
  Uganda death `peak_decline` is flat at 0.01 throughout.
- Each cell is an endpoint comparison of the regime at `horizon_date` against the anchor trajectory, not a
  cumulative "emerged by +k".
- Every figure traces to a file listed in §1; all arithmetic is shown in §4, §6.1, §6.2 and §7. The daily
  cumulative differences were checked to the unit against the INSP narrative for every day 2026-08-16 →
  2026-09-05, and the cumulative totals were reconciled against **WHO SR14 (5 021 / 2 378 at 16 August)** and
  **WHO SR15 (5 584 / 2 680 at 23 August)**.
