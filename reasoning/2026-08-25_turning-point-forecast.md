# Turning-point / regime-change forecast — 2026 Bundibugyo (BDBV) outbreak, DRC (+ Uganda, closed)

**forecast_date:** 2026-08-25 (from run context; no clock available)
**Output:** `forecasts/turning_points/2026-08-25.csv` (80 data rows = 2 countries × 2 metrics × 5 events × 4 horizons)
**Prior companions:** `reasoning/2026-08-18_turning-point-forecast.md` (newest, used as prior), and the
2026-08-11 / 2026-08-04 / 2026-07-28 files — read and compared against, **not** copied. Every number below
was re-derived from the refreshed repository data.

**Headline change versus the prior run.** The 18 August run read the epidemic as *accelerating* (+19.2 % on
cases, +20.5 % on deaths for the week 9–15 August). The seven days that have arrived since have gone the other
way: **569 confirmed cases in 16–22 August against 651 in 9–15 August (−12.6 %) and 317 confirmed deaths
against 365 (−13.2 %)**, with Ituri laboratory positivity falling to 21.0 % on rising sample throughput. The
central read is now **growth extinguished, with the first declining week of the outbreak banked but the turn
not yet confirmed**.

This file forecasts **the probability that the shape of the reported curve changes** — a regime classification
(`continued_trend` / `plateau` / `peak_decline` / `reacceleration`) at four point-in-time snapshots. It is
**not** a forecast of case or death counts, of spillover, or of under-ascertainment.

---

## 1. Sources actually read in this repository

| Source | Path | What was taken from it |
|---|---|---|
| INSP daily national series (DRC) | `data/processed/DRC_numerical_data_daily.csv` | cumulative confirmed cases / deaths / recoveries and isolation load to the row labelled **2026-08-22**; the corrupt 2026-08-06 row; the column-scrambled 2026-08-12/13/14, 08-16, 08-18, 08-21 and 08-22 rows |
| INSP series provenance | `data/processed/DRC_numerical_data_daily_metadata.json` | GitHub series `latest_date` **2026-08-20** / `latest_value` 5 375 (cases), 2 557 (deaths), 1 167 (recoveries), 737 (isolation); `insp_fallback` for **SitRep N°0100 (22-08-2026)**; `insp_gap_fallbacks` for N°094 (16-08), N°096 (18-08), N°099 (21-08) and N°0100 (22-08), each with columns transposed |
| Spread summaries (INSP / WHO-AFRO / Africa CDC) | `data/spread-summaries/spread_summary.json` | the **authoritative daily national narrative to reporting day 2026-08-22** (SitRep N°094–N°0100, Africa CDC brief No. 91, WHO weekly external situation report **14** with data as of **2026-08-16**), with daily new cases, daily deaths split community/CTE, and the provincial split; `report_history`; Uganda country record `status: "ended"` through Africa CDC brief No. 83 (8 Aug) |
| Uganda MoH dashboard case series | `data/processed/uganda/numerical_data_uganda_cases.csv` | daily new / cumulative confirmed cases 2026-05-15 → **2026-07-28**; zero every day from 2026-06-22 |
| Uganda MoH dashboard snapshot | `data/processed/uganda/numerical_data_uganda_numerical_values.csv` | rows 2026-07-21 and 2026-07-28; identical in 15 of 16 fields, **`total_persons_tested` now 3 525 on the 07-28 row (was 2 482 at the last run)**; 20 cases, 2 deaths, 0 admissions, 0 active contacts, 18 recoveries, 821/831 contacts completed, 5 465 travellers screened |
| Uganda metadata | `data/processed/uganda/numerical_data_uganda_metadata.json` | `dashboard_as_of_date` 2026-07-28, **"Updated 28 days ago"**, `case_series_end` 2026-07-28, 66 rows, `latest_total_persons_tested` **3 525** |
| NPI summaries | `data/npi-summaries/npi_summary.json` | daily alerts recorded / verified / validated-as-suspected **to 22 August**; national daily contact-follow-up numerator and denominator 17–22 August; provincial follow-up; national isolation load and bed occupancy 18–22 August; contacts listed around Ituri cases |
| Pharma summaries | `data/pharma-summaries/pharma_summary.json` | Ituri installed capacity **965 beds** and daily occupancy/admissions/discharges 19–22 August; North Kivu 206 beds; Haut-Uele 130 beds; continuing saturation of the Nizi and Bambu CTEs; **launch of compassionate ERVEBO vaccination on 19 August with 2 000 doses for Makiso-Kisangani, Kabondo, Mangobo (Tshopo) and Buta (Bas-Uele)** |
| Context summaries | `data/context-summaries/context_summary.json` | laboratory throughput and positivity by province 17–20 August; ring opening in Ituri (7 of 152 expected on 17 Aug; 17 of 52 on 20 Aug); decontamination-worker strikes; six Haut-Uele points of control on strike 21 Aug and five on 22 Aug; unpaid North Kivu logistics providers; absconding (14 patients on 21 Aug, ten at Sota for want of food) and refusals of isolation; point-of-entry throughput 246 466–318 703 people/day |
| Web research — other findings | `data/web_research/other_findings_summary.json` | AP via Canadian Press (21 Aug): contact tracing at **16 % of expected contacts**, **<10 % of cases from known contacts**, Africa CDC's Yap Boum saying **only 30–40 % of cases are detected**; Al Jazeera (24 Aug) claiming tracing improved from 30 % in June to >85 %; DRC Ministry of Communication (20 Aug) claiming 85.5 % follow-up; Ervebo licensure dispute (AP/PBS 20 Aug, Al Jazeera 20 and 22 Aug); Al Jazeera (21 Aug) reporting the funding pool runs out within weeks |
| Web research — acceptance | `data/web_research/acceptance_summary.json` | attacks on responders 17–19 August across three provinces (Butembo machete assault 17 Aug, Beni and Irumu attacks 19 Aug, two ambulances burned at Aru); Red Cross tallies of 9–12 volunteers injured (RFI/Euronews 24 Aug); persistence of hoax narratives (Al Jazeera 21 Aug) |
| Web research — effectiveness | `data/web_research/effectiveness_summary.json` | the mid-August Kasenyi (12 Aug) and Nizi (13 Aug) pay walkouts, and the longer arrears history at Bunia, Mongbwalu, Rwampara and Kisangani |
| Web research — flexible | `data/web_research/flexible_summary.json` | **ICG release of 70 000 Ervebo doses notified to DRC on 17 August, announced by WHO/Africa CDC 20 August, of which 20 000 for a Phase 3 trial**; second **IHR Emergency Committee held 18 August**, updated Temporary Recommendations published **24 August** adding social measures / mass-gathering and domestic-mobility restrictions; WHO 100-day statement (24 Aug): 19 laboratories, >3 000 samples/day capacity, >1 300 beds, >900 facilities with IPC support; npj Vaccines review (22 Aug) on Ervebo's unproven BDBV cross-protection; WHO Rapid Risk Assessment v4 (~20 Aug); stochastic model with spillover back-inferred to 19 February 2026; WHO stochastic SEIRD 12-week Uganda importation probability 94.2 % |
| Mobility mirror description | `data/raw/bdbv2026_mobility_data/README_bdbv2026_mobility_data.md` | manifest `checked_at` **2026-07-27**; **no mobility layer covers 2026-08**; full content of the PoE vector |
| Cross-border PoE volumes | `.../cross-border-movements/processed/cross_border__poe_passengers__static.csv` (quoted in full in the README above) | 7 PoEs, **4 357** mean daily passengers into Uganda; **Mutwanga/Mpondwe 1 047/day** |

**Reconciliation rule applied.** Cadences are never mixed. WHO weekly "as of Sunday" and INSP daily cumulative
agree exactly wherever they overlap: 2026-07-26 (3 262 / 1 437), 2026-08-02 (3 802 / 1 707), and now
2026-08-16, where **WHO external situation report 14 gives 5 021 / 2 378 — identical to INSP SitRep N°094**.
WHO's own 21-day block reproduces the INSP cumulative to the unit (1 759 cases = 5 021 − 3 262; 941 deaths =
2 378 − 1 437; prior 21 days 1 638 = 3 262 − 1 624 and 916 = 1 437 − 521, giving WHO's stated +7.4 % and
+2.7 %). WHO's "last 7 days" block (564 cases / 314 deaths) is in fact the 10–15 August six-day increment
measured off report 13's 9 August cut-off (4 945 − 4 381 = 564; 2 325 − 2 011 = 314) — an internal
inconsistency in WHO's own report, which I note and route around by using INSP reporting days throughout.
Africa CDC brief No. 91 (16 Aug) reproduces INSP to the unit. Ministry-of-communication and wire figures are
not used where WHO/INSP covers the same date.

**Data-integrity decisions, all documented.** The combined CSV is unusable as-is for the newest week:

1. **2026-08-21 row**: `national_cumulative_confirmed_cases` = 2 606 and `national_cumulative_recovered_cases`
   = 5 458 — the two are **swapped**. SitRep N°099 publishes 5 458 cases / 2 606 deaths.
2. **2026-08-22 row**: `national_cumulative_confirmed_cases` = 2 642, which is the **death** cumulative of
   SitRep N°0100; the case cumulative **5 514 is absent from the CSV altogether**. Recoveries 1 200 are correct.
3. **2026-08-18 row**: deaths blank, `recovered` = 2 476, which is the **death** cumulative of SitRep N°096.
4. **2026-08-16 row**: deaths blank (SitRep N°094 gives 2 378); recoveries 1 061 are correct.
5. Carried forward from the last run: the **2026-08-12/13/14** rows have deaths and recoveries transposed; the
   **2026-08-08** row carries reporting-day-7-August values (8 August, 4 294 / 1 960, is missing entirely); the
   **2026-08-06** row (5 / 53 / 3 / 4 / 2) is corrupt (authoritative: 4 120 / 1 887).

**I therefore take the whole case and death series from the INSP narrative in `spread_summary.json`**, which
is internally consistent and reconciles to WHO. `anchor_date` = **2026-08-22** (SitRep N°0100), the newest
reliable reporting day.

---

## 2. Countries included / excluded

**Included — DRC (active).** Last confirmed cases notified **2026-08-22** (55 new: Ituri 35, North Kivu 16,
Haut-Uele 4). **57 of 151** health zones and 246 of 3 104 health areas across **six** provinces (Ituri 28/36,
North Kivu 13/34, Haut-Uele 6/13, Tshopo 7/23, South Kivu 1/34, Bas-Uele 2/11). Outbreak not closed.
Geographic extension **continued inside the anchor week**: 55 zones at 15 August → **56 on 18 August**
(Viadana, Bas-Uele) → **57 on 21 August** (Mutwanga, North Kivu).

**Included but FLAGGED — Uganda (formally closed 2026-07-28).** `spread_summary.json` records Uganda as
`status: "ended"`; Africa CDC briefs No. 74–83 (to reporting date 8 August) each state that the Ministry of
Health declared the outbreak over on 28 July 2026 and that its 20 cases / 2 deaths / 18 recoveries are retained
only as historical continental totals. WHO SitRep 12 records the full 42 days elapsed from the 21 June last
case. Africa CDC brief No. 91 (16 August) describes DRC as "the only active outbreak setting".

Under my own inclusion rule ("active/ongoing transmission, **not formally closed**") Uganda fails and would be
dropped. I keep it in the CSV, **explicitly flagged**, because (a) the launching task names Uganda; (b) WHO
continues to assess Uganda as at high risk of reintroduction along cross-border corridors; (c) comparability
with the four prior runs; (d) a re-introduction watch is more informative than silence. **Consumers who require
the strict "not formally closed" definition should drop the 40 Uganda rows.** For Uganda the only meaningful
regime change is a re-introduction.

**Excluded.**
- **France** — single imported case (physician, confirmed 24 June, recovered, discharged 4 July), no secondary
  transmission. Excluded as a single imported/recovered case.
- **Germany** — imported cases only (a US healthcare worker transferred 18 May, discharged from Charité 6 June;
  a second US humanitarian worker medevaced 13 July). No local chain. Excluded.
- **Czechia, United Kingdom, United Arab Emirates** — a transferred contact, a precautionary asymptomatic
  evacuation and a travel-history alert with no cases. Excluded.
- **Kenya, South Sudan, Rwanda, Burundi, CAR** — preparedness / modelled-importation only, no cases. Excluded.
  (Two ECDC fellows remain deployed to Juba and, since 18 August, one expert to Africa CDC in Kampala — support
  deployments, not cases.)
- **South Kivu, Bas-Uele, Tshopo are provinces, not countries.** South Kivu has had no confirmed case since
  26 May; Bas-Uele reached a second zone on 18 August. Provincial status does not change country inclusion.

---

## 3. Framing

- **Reporting week-ending = Sunday**, verified against the newest situation reports: WHO's weekly external
  situation report **14** carries data as of **2026-08-16 (Sunday)**, report 12 as of 2 August, report 11 as of
  26 July, predecessors as of 19 July, 12 July, 5 July, 28 June — all Sundays. INSP publishes daily (SitRep
  N°0100 for reporting day 22 August).
- 2026-08-25 is a **Tuesday** (16 August is the Sunday of WHO SR14; 23 August is therefore a Sunday and has
  already passed). **Horizons** — the next four Sunday week-endings on/after forecast_date: **+1 = 2026-08-30,
  +2 = 2026-09-06, +3 = 2026-09-13, +4 = 2026-09-20.**
- **Anchors.**
  - **DRC:** `anchor_date` **2026-08-22**, cumulative **5 514 confirmed cases / 2 642 confirmed deaths**
    (INSP SitRep N°0100; 1 200 recoveries; crude CFR 47.9 %). `days_from_anchor` = **8 / 15 / 22 / 29**.
  - **Uganda:** `anchor_date` **2026-07-28**, cumulative **20 confirmed cases / 2 confirmed deaths**, 0 new
    cases, 0 admissions, 0 active contacts, 18 recoveries, **3 525 persons tested** (MoH dashboard as-of date).
    `days_from_anchor` = **33 / 40 / 47 / 54**.
- Each horizon is a **snapshot**: the regime at `horizon_date` versus the anchor trajectory, not a cumulative
  "emerged by +k". Probabilities are therefore **not** forced monotone across +1→+4.

---

## 4. DRC — growth read with arithmetic

### 4.1 The daily series reconciles, so the newest week can be measured cleanly

Daily new confirmations from the INSP narrative, reporting days 16–22 August:
76 + 84 + 103 + 81 + 85 + 83 + 55 = **567**. Cumulative check: 5 514 − 4 945 = **569**. The two-unit gap is
the two documented retrospective additions — one Tshopo case added on 19 August after harmonisation with the
province, one Haut-Uele case added on 22 August after data correction, neither counted among the day's new
confirmations. **The retrospective component of this week is therefore 2 cases (0.35 %)** — not a backlog dump.

Daily confirmed deaths, same seven days: 53 + 42 + 56 + 40 + 41 + 49 + 36 = **317**, exactly the cumulative
move 2 642 − 2 325 = **317**. The community/CTE split reconciles day by day (30+23, 29+13, 35+21, 23+17,
18+23, 27+22, 23+13).

### 4.2 Cases — growth extinguished; one declining week banked

**A. Complete, aligned 7-day windows on the reporting-day cumulative (no inferred days).**

| 7-day window | Cumulative arithmetic | New in window | Cases/day |
|---|---|---|---|
| 26 Jul – 1 Aug | 3 748 − 3 200 | **548** | 78.3 |
| 2 – 8 Aug | 4 294 − 3 748 | **546** | 78.0 |
| 9 – 15 Aug | 4 945 − 4 294 | **651** | 93.0 |
| **16 – 22 Aug** | **5 514 − 4 945** | **569** | **81.3** |

- Week-on-week ratio: 651/546 = 1.192, then **569/651 = 0.874 (−12.6 %)**.
- r = ln(0.874)/7 = −0.13465/7 = **−0.01924/day**; **Rt proxy (Tg ≈ 14 d) = exp(−0.2693) = 0.76**;
  **halving time = ln2/0.01924 = 36.0 days**.
- Two-week: 569/546 = 1.0421 over 14 d → r = 0.04126/14 = **+0.00295/day**, Rt proxy **1.04**, Td 235 d.
- Three-week (21-day blocks off the same series): 2–22 Aug = 5 514 − 3 748 = **1 766**; 12 Jul – 1 Aug =
  3 748 − 1 963 = **1 785**. Ratio 0.9894 → **−1.1 %**, r = −0.00051/day, **Rt proxy 0.99**.
  WHO's own equivalent block one week earlier (27 Jul – 16 Aug vs 6–26 Jul) was **+7.4 %**. The 21-day
  growth measure has crossed zero within the week.

**B. Sunday-aligned weekly incidence (the only week for which the repo quantifies a batch, the week to
26 July, is shown both raw and with WHO's 272 retrospective cases stripped).**

| Week ending | Cumulative | New in week | Ratio | Cases/day |
|---|---|---|---|---|
| 2026-06-28 | 1 307 | 259 | — | 37.0 |
| 2026-07-05 | 1 624 | 317 | 1.224 | 45.3 |
| 2026-07-12 | 1 963 | 339 | 1.069 | 48.4 |
| 2026-07-19 | 2 423 | 460 | 1.357 | 65.7 |
| 2026-07-26 | 3 262 | **567** (839 raw) | 1.233 | 81.0 |
| 2026-08-02 | 3 802 | 540 | 0.952 | 77.1 |
| 2026-08-09 | 4 381 | 579 | 1.072 | 82.7 |
| **2026-08-16** | **5 021** | **640 — the largest week of the outbreak** | **1.105** | **91.4** |
| 2026-08-23 (partial, 17–22 Aug, 6 d) | 5 514 @ 22 Aug | **493 in 6 d** | **0.899** (on the 575/wk run rate) | **82.2** |

- Eight weekly log ratios: +0.202, +0.067, +0.305, +0.209, −0.049, +0.070, +0.100, −0.106.
  Mean **+0.0998/week**, SD **0.1367/week**.
- Least-squares trend through those eight ratios: Σ(x−x̄)(y−ȳ) = −1.4770, Σ(x−x̄)² = 42 →
  slope **−0.0352/week²**. The growth rate is decaying ~3.5 pp per week, faster than the −0.0204/week² fitted
  a week ago; the fitted line crosses zero in the week ending ~23 August, exactly where the data now sits.
- **The peak week is identifiable: the week to 16 August (640 cases).** For the first time in the outbreak
  there is a completed week clearly below the week before it that is not explained by a batch correction.

**C. Provincial decomposition — the fall is led by the epicentre, North Kivu is flat.**

| Province | 9–15 Aug | 16–22 Aug | Change |
|---|---|---|---|
| Ituri | 57+53+98+67+41+85+89 = **490** | 63+52+82+56+63+62+35 = **413** | **−15.7 %** |
| North Kivu | 15+15+18+25+16+19+8 = **116** | 11+26+12+18+17+18+16 = **118** | **+1.7 %** |
| Haut-Uele | 15+2+6+4+12+3 = **42** | 1+6+8+7+5+3+4 = **34** | **−19.0 %** |
| Tshopo | 3 | 1 | low |
| Bas-Uele | 1 | 1 | low |
| National | **652** | **567** | **−13.0 %** |

Ituri's share of cumulative confirmed cases continued to erode: 84.8 % (15 and 16 Aug) → 84.4 → 84.3 → 84.1 →
83.9 → 83.8 → **83.6 %** (22 Aug), and its share of the week's confirmations fell 75.2 % → 72.8 %. The
non-Ituri provinces are still growing relative to the epicentre even as the national total falls.

### 4.3 Deaths — the same turn, one week without lag

| 7-day window | New deaths | Deaths/day | Ratio |
|---|---|---|---|
| 26 Jul – 1 Aug | 1 657 − 1 405 = **252** | 36.0 | — |
| 2 – 8 Aug | 1 960 − 1 657 = **303** | 43.3 | 1.202 |
| 9 – 15 Aug | 2 325 − 1 960 = **365** | 52.1 | 1.205 |
| **16 – 22 Aug** | **2 642 − 2 325 = 317** | **45.3** | **0.868** |

- r = ln(0.868)/7 = −0.14100/7 = **−0.02014/day**; **Rt proxy = exp(−0.2820) = 0.75**;
  **halving time = 34.4 days**.
- Two-week: 317/303 = 1.0462 → r = +0.00323/day, Rt proxy **1.05**. 21-day: 985/938 = 1.050 → **+5.0 %**,
  Rt proxy 1.03. So on the death side the 21-day measure is still slightly positive while the 7-day has turned.
- Sunday-aligned weekly deaths: 270 (to 2 Aug) → 304 (to 9 Aug) → **367 (to 16 Aug, WHO-corroborated at
  2 378 cumulative)** → 264 in six days (17–22 Aug) = 308/week run rate. Log ratios +0.119, +0.188, −0.175.
- **Crude cumulative CFR:** 47.0 % (15 Aug) → 47.4 → 47.4 → 47.5 → 47.6 → 47.6 → 47.7 → **47.9 %** (22 Aug).
  Increment **+0.9 pp in 7 days**, down from **+1.31 pp/week** the previous week and +0.87 pp/week before that.
  The CFR increment has stopped re-accelerating.
- **Weekly deaths ÷ weekly cases:** 50.0 % (week to 2 Aug) → 52.5 % (to 9 Aug) → **57.3 % (to 16 Aug)** →
  **53.5 %** (17–22 Aug). Off its peak but still far above July.
- **Community share of confirmed deaths:** 185 of 317 = **58.4 %** on 16–22 August against 113 of 194 =
  **58.2 %** on 12–15 August — flat, having improved from ~69 % in early August. **A structural point that
  matters for the lag argument:** 185 of the week's 569 new cases (32.5 %) were community deaths confirmed by
  post-mortem swab, i.e. simultaneously a new case and a new death. Roughly a third of the death series carries
  no lag at all; only the 132 CTE deaths (41.6 %) reflect infections 1–3 weeks earlier. That is why the death
  curve turned in the same week as the case curve, and it is a reason to treat the death turn as partly
  mechanical rather than as independent confirmation.
- **Recoveries:** 1 040 (15 Aug) → 1 200 (22 Aug) = **160 in 7 days (22.9/day)**, down from 30.5/day on
  12–15 August but above the 20.6/day of the week to 2 August.

**Read: both metrics have turned down by roughly 13 % on the newest complete week**, with Rt proxies of 0.76
(cases) and 0.75 (deaths) on the 7-day comparison, 1.04 / 1.05 on the 14-day and 0.99 / 1.03 on the 21-day.
Because roughly a third of deaths are confirmed post-mortem simultaneously with the case, and because the CTE
component still encodes infections from the peak week, **every death regime-change probability is set below
its case counterpart at the same horizon**.

### 4.4 Leading indicators — is the fall real, or is the pipeline shrinking?

| Indicator | 10–15 Aug | 16–22 Aug | Change |
|---|---|---|---|
| Alerts recorded / day | 1605, 1542, 1531, 1679, 1699, 1730 → **1 631.0** | 1067, 1654, 1840, 1904, 1588, 1656, 1164 → **1 553.3** | **−4.8 %** (weekdays 17–21 Aug mean **1 728.4**, **+6.0 %**) |
| Validated suspected cases / day | 389, 324, 328, 330, 403, 380 → **359.0** | 272, 394, 389, 366, 301, 345, 212 → **325.6** | **−9.3 %** |
| Confirmed ÷ validated suspected ("positivity") | 566/2 154 = **26.3 %** | 569/2 279 = **25.0 %** | **−1.3 pp** |
| **Ituri laboratory positivity (new samples)** | 1–5 Aug: (67+53+64+91)/(290+210+275+247) = **26.9 %** | 17–20 Aug: (52+82+56+63)/(287+307+265+344) = **21.0 %** | **−5.9 pp on +18 % more samples/day** |
| North Kivu laboratory positivity | 13.2–14.4 % (early Aug) | 13.5, 11.9, 15.0, 14.5 % | flat |
| Haut-Uele laboratory positivity | — | 53.3 % (8/15), 23.3 % (7/30), 31.2 % (5/16) | **very high on tiny denominators — under-detected** |
| Contacts under follow-up (national) | 24 383 (15 Aug) | 24 332, 22 043, 19 720, 23 001, 23 492, 17 127* | broadly flat (*22 Aug depressed: eight Ituri zones did not report) |
| Contact follow-up coverage | 82.4–85.3 % | 84.1, 84.0, 82.9, 85.5, 84.4, 83.4 % | flat ~83–85 % |
| WHO's own contact workload | 16 183 (9 Aug) | **19 630 (16 Aug), +21.3 %**, 82.2 % seen | rising |
| New contacts listed around Ituri cases | 810–898 (14–15 Aug) | **184 (21 Aug), 236 (22 Aug)** | **collapsed** |
| Ituri bed occupancy | 545/991 = 55.0 % (14 Aug) | 447, 551, 536, 521, **528 of 965 = 54.7 %** (18–22 Aug) | **flat**; Nizi, Bambu, Kilo, Logo, Kigonze still saturated for suspected cases |
| North Kivu bed occupancy | — | 205/206 (99.5 %) → **167/206 (81.1 %)** | easing from full |
| Ituri rings opened | — | **7 of 152 expected (17 Aug); 17 of 52 (20 Aug)**; 24 of 51 households decontaminated (22 Aug) | **badly degraded** |

Four readings follow.

**First, the decisive discriminator is Ituri laboratory positivity, and it points to a real fall.** Ituri
analysed **300.8 new samples/day on 17–20 August against 255.5/day on 1–5 August (+17.7 %)** and returned
**21.0 % positive against 26.9 %**. Testing effort up, positivity down, confirmations down — that is the
signature of an epidemic slowing faster than case-finding, not of case-finding collapsing. WHO's 100-day
statement of 24 August puts national laboratory capacity at 19 sites and **>3 000 samples/day**, against actual
national throughput of roughly 500–600 samples/day, so testing is not the binding constraint.

**Second, the alert pipeline is roughly flat, and the one weak number is a weekend artefact.** The 16 August
figure (1 067 alerts, an Africa CDC figure with South Kivu not transmitting) is a Sunday and the 22 August
figure (1 164) a Saturday; the five weekdays in between average **1 728 alerts/day, above the 1 631/day of
10–15 August**. Validated suspected cases fell 9.3 %, roughly in step with the 12.6 % fall in confirmations, so
the confirmed-per-suspected ratio moved only −1.3 pp. Neither a testing-scale-up artefact (which would show
confirmations rising faster than the alert flow) nor a surveillance collapse (which would show a much larger
fall in alerts than in confirmations) fits.

**Third, the response is degrading, not improving — which argues the fall is epidemiological, not programmatic.**
Only **7 of Ituri's 152 expected rings** were opened on 17 August and 17 of 52 on 20 August, with decontamination-worker
strikes and insecurity cited; five to six Haut-Uele points of control were on strike for want of pay on 21–22
August; North Kivu logistics providers' June bonus was unpaid; 14 patients absconded from Ituri centres on
21 August, ten of them at Sota for lack of food, alongside 14 refusals of isolation; responders were attacked
on 17, 18 and 19 August in Butembo, Beni, Irumu and Haut-Uele, with two ambulances burned at Aru. A curve that
falls **while** ring vaccination-equivalent containment activities collapse is unlikely to be falling because
containment improved; it is more likely that the concentrated Ituri foci (Bunia, Rwampara, Nizi, Mongbwalu,
Nia-Nia, Katwa — 67.4 % of the period's cases per WHO SR14) are running out of susceptibles and that the
enormous CTE build-out (>1 300 beds nationally, Ituri occupancy 54.7 % against repeated saturation a week
earlier) is finally shortening community infectious periods.

**Fourth, the one indicator that could manufacture the fall is contact elicitation, and it did collapse.**
New contacts listed around Ituri cases fell from 810–898/day on 14–15 August to **184 and 236** on 21–22
August. The national contact denominator, however, is broadly flat (~23 000–24 300 on 17–21 August; WHO
records a 21.3 % rise from 9 to 16 August), so the collapse in *new* listings mostly tracks the smaller number
of Ituri cases to list around. AP (21 Aug) puts tracing at **16 % of expected contacts** with **<10 % of cases
arising from known contacts**; Africa CDC's Yap Boum says only **30–40 % of cases are detected**. Against
that, Al Jazeera (24 Aug) reports tracing "improving sharply from 30 % in June to more than 85 %" and the DRC
Ministry of Communication (20 Aug) claims 85.5 % — figures computed on already-registered contacts and not
comparable. The divergence is logged, not resolved; it is the largest single uncertainty in this read.

---

## 5. DRC — confounders that can mimic (or mask) a turn

1. **One week is one week.** The weekly log-ratio SD in this series is **0.137**; the observed −0.106
   (Sunday-aligned) is within 1 SD of a zero-growth process. The week to 2 August fell 4.8 % and was followed
   by +7.2 % and +10.5 %. The 22 August value (55 cases) is the lowest daily count since 2 August; replacing
   it with the week's mean would make the week −8.0 % rather than −12.6 %.
2. **Retrospective additions can still raise the week.** This series has produced two harmonisation dumps
   (22 July, +369 in a day; the week to 26 July, 272 of 839 cases and 174 of 470 deaths identified by WHO as
   retrospective reconciliation). The 16–22 August week carries only **2** documented retrospective cases, but
   WHO's weekly report for the week to 23 August is not in the repo, so a later upward revision cannot be
   excluded — only judged unlikely on present evidence.
3. **The under-observed provinces are the newest and the most positive.** Haut-Uele returned 53.3 %, 23.3 %
   and 31.2 % laboratory positivity on 15, 30 and 16 samples; Bas-Uele 50.0 % on two samples; Tshopo, South
   Kivu and Bas-Uele reported **no new confirmed case at all** on 19–22 August, and eight Ituri health zones
   did not transmit contact-follow-up data on 22 August. Any catch-up in these provinces would read as
   `reacceleration` with no change in transmission.
4. **A live and widening pay dispute.** Kasenyi (from 12 Aug) and Nizi (from 13 Aug) walked out; the Nizi CTE
   is nevertheless recorded as admitting and saturated for suspected cases on 19–22 August, so that specific
   suppression appears to have resolved. But decontamination workers struck in Ituri through 18–19 August,
   Haut-Uele points of control were still on strike on 22 August, and North Kivu decontamination teams and
   logistics providers remain unpaid. A strike week depresses reported counts; the catch-up week inflates them.
5. **Death backfill.** Community deaths are 58.4 % of confirmed deaths and are confirmed post-mortem days
   later; INSP still carries 130–187 Ituri CTE deaths "to be allocated" by health zone. Death-week boundaries
   are soft in both directions.
6. **Ascertainment can move the reported curve without transmission changing, in both directions.** Detection
   is variously put at 30–40 % (Africa CDC, 21 Aug) and tracing at 16 % of expected contacts against a
   claimed >85 % follow-up. A 16 %-to-25 % improvement in elicitation would add cases with no transmission
   change; a funding-driven contraction would subtract them.
7. **Funding runway.** Al Jazeera (21 Aug), citing UN Senior Ebola Coordinator Julien Harneis, reports the
   existing pool of money runs out **within weeks** without new allocations, against ~US$1 billion in pledges
   (RFI, 23 Aug) that do not reconcile with earlier totals. UNICEF alone reports a 71 % funding gap
   (US$80.8 M of US$113.5 M) as of 31 July. A financing cliff inside the window is a two-sided risk: it
   degrades both transmission control and case ascertainment.
8. **Two pharmaceutical/policy step-changes landed inside the window and are unpriced.**
   (a) **Ervebo.** The ICG notified DRC on **17 August** of an immediate release of **70 000 doses** (20 000
   for a Phase 3 trial); INSP records the **launch of compassionate vaccination on 19 August with 2 000 doses**
   for Makiso-Kisangani, Kabondo, Mangobo (Tshopo) and Buta (Bas-Uele); 16 250–16 520 doses arrived on
   21 August with ~50 120 expected by 24 August. **Ervebo is licensed for Zaire ebolavirus only; the npj
   Vaccines review of 22 August reports only partial protection against BDBV challenge in animals (3 of 4) and
   reduced cross-reactive antibodies in humans.** Ring vaccination needs ~10 days to protection and the doses
   are being sent first to the smallest foci, so any effect is unlikely before +3/+4 and may be nil.
   (b) **The second IHR Emergency Committee met on 18 August** and the Director-General's updated Temporary
   Recommendations, published **24 August**, add an entirely new section on social measures, mass gatherings
   and domestic mobility. Implementation is undocumented; a change in case definitions or reporting cadence
   would show as a regime change with no transmission change.
9. **Geographic diffusion has not stopped.** 55 → 56 zones (Viadana, Bas-Uele, 18 Aug) → 57 (Mutwanga, North
   Kivu, 21 Aug), against 8 of 55 zones with no case in 21 days at WHO's 16 August cut-off. The 13 August
   Preprints.org cohort finds **58.8 %** of quiet DRC health zones recur after 21 days, so apparent contraction
   in active-zone counts should be discounted.
10. **WHO's own newest published assessment contradicts a decline.** External situation report 14 (data as of
    16 August) states that **"transmission has not entered a clear declining phase"** and that the risk of
    further geographic spread within the country is **very high**. Its cut-off precedes six of the seven days
    that produced the fall, but it is the most authoritative qualitative statement in the repo and I weight it.
11. **No mobility layer covers the forecast window.** Newest are April 2026 Flowminder relocations, the 24 May
    short-trip annex and 18 May PoE means (manifest `checked_at` 2026-07-27), so no behavioural signal can
    corroborate or refute the deceleration.
12. **The epidemic's age is contested** — WHO's genomic February 2026 start, a stochastic model back-inferring
    spillover to **19 February**, the 12 August medRxiv onset of 19 April, IFRC's first known case 24 April.
    On any of these the epidemic is 4–6 months old at +4, within the range where filovirus outbreaks in this
    region have historically turned.

---

## 6. DRC — regime definitions used, and the balance of forces

**Why the definitions need stating, and how they changed.** The anchor is transitional: the epidemic grew on
every multi-week measure through 16 August (the week to 16 August, 640 cases, was the largest of the outbreak)
and then posted one clearly declining week. I therefore keep the **reference regime = the growth/high-level
expansion that prevailed through 16 August**, consistent with the four prior rounds, and treat the 17–22 August
window as *evidence about* which regime will hold rather than as the regime itself. This preserves
comparability and keeps the labels informative:

- `continued_trend` — the expansion regime is intact: the horizon week is at or above roughly the anchor level
  (≳ 545 cases/week) with no established turn; the 16–22 August dip proves to have been a sawtooth trough, as
  the week to 2 August was.
- `plateau` — growth is extinguished and the curve has levelled: the horizon week sits roughly 4–13 % per week
  below the anchor path, flat-to-gently-easing, with no sustained decline established. Also absorbs
  fall-then-rebound and rise-then-fall-back paths.
- `peak_decline` — a clear peak (the week to 16 August) followed by **sustained** decline: the horizon week is
  ≥ ~12 %/week below the anchor on average, with two or more consecutive declining weeks.
- `reacceleration` — a marked upward break: growth resumes at ≳ +12 %/week, or a discrete step (a harmonisation
  dump, a detection catch-up in Haut-Uele / Tshopo / Bas-Uele, or a new urban focus taking off).

**Readers who instead anchor on the new lower level** — treating 569 cases/week as "now" and asking only
whether the *next* week differs from *it* — should move roughly 0.10–0.15 of my `plateau` mass into
`continued_trend`. I flag this explicitly because the anchor regime is genuinely ambiguous this week.

**For a turn down (`plateau` / `peak_decline`)**
- The newest complete 7-day window fell **−12.6 % on cases and −13.2 % on deaths**; 21-day growth crossed zero
  (**−1.1 %**, from WHO's +7.4 % a week earlier); the fitted growth-rate decay steepened to **−0.0352/week²**.
- **Ituri laboratory positivity 26.9 % → 21.0 % on 17.7 % more samples per day** — the single strongest
  argument that the fall is epidemiological rather than a reporting artefact.
- The epicentre led the fall (Ituri −15.7 %, Haut-Uele −19.0 %) and Ituri bed occupancy is 54.7 % of 965 beds
  against repeated saturation of individual structures a week earlier; North Kivu occupancy eased 99.5 % → 81.1 %.
- Capacity is now very large relative to incidence: >1 300 beds and 19 laboratories with >3 000 samples/day of
  capacity (WHO, 24 Aug) against ~570 cases/week.
- The CFR increment decelerated (+1.31 → +0.9 pp/week) and the weekly death:case ratio came off its peak
  (57.3 % → 53.5 %).
- Susceptible depletion in concentrated foci: WHO puts 67.4 % of the period's cases in six health zones.
- Ervebo doses arrived 21–24 August with compassionate vaccination launched 19 August, and the updated IHR
  Temporary Recommendations of 24 August add mobility and mass-gathering measures — both could contribute at
  +3/+4 even if neither is decisive.
- Epidemic age of 4–6 months by +4 on any of the competing start dates.

**Against a turn (`continued_trend`)**
- **One week, within 1 SD of noise**, on a series whose weekly log ratios have SD 0.137 and which has twice
  produced a one-week dip followed by two rising weeks.
- **WHO's newest published assessment (SR14, 16 Aug) says transmission "has not entered a clear declining
  phase"** and rates the risk of further internal spread "very high".
- **North Kivu is flat, not falling** (116 → 118), against near-daily assaults on responders in Butembo and
  Beni and 81–99 % bed occupancy; **geographic extension continued inside the anchor week** to a 56th and a
  57th health zone.
- Response degradation is live and severe: 7 of 152 expected Ituri rings opened on 17 August, decontamination
  strikes, unpaid points of control in Haut-Uele on 22 August, 14 absconding patients on 21 August, ambulances
  burned at Aru.
- Detection is poor and possibly worsening: 30–40 % of cases detected, tracing at 16 % of expected contacts,
  <10 % of cases from known contacts; new contacts listed around Ituri cases collapsed from ~850/day to
  ~200/day.
- The funding pool reportedly runs out within weeks.
- Haut-Uele and Bas-Uele returned 23–53 % laboratory positivity on 2–30 samples: their true incidence is
  unmeasured and their reported contribution can only go up.

**For a further `reacceleration`**
- Detection catch-up in Bas-Uele (two zones, essentially no surveillance data), Haut-Uele (points of control on
  strike, 61.6–77.9 % contact coverage) or Tshopo (no case reported 17–22 August after a case on 16 August).
- A queued harmonisation dump, of which this series has produced two.
- The Kisangani axis (Bafwasende insecurity, Wanie-Rukula, Tshopo health zone) and the newly affected Mutwanga
  in North Kivu, on the second-busiest crossing to Uganda.
- Against all of that: a marked upward break immediately after a 12.6 % fall, with Ituri positivity down and
  bed occupancy at 55 %, is the least-supported of the four regimes — which is why `reacceleration` is cut from
  the prior run's 0.13–0.16 to **0.11–0.15**.

**Quantitative sanity check.** Model the cumulative log change of weekly incidence from the anchor week to the
horizon week, G_k ~ N(m_k, s_k), with m = −0.05, −0.11, −0.18, −0.26 (the newest week's −0.106 shrunk toward
the eight-week mean of +0.0998 and then carried forward at roughly half the fitted −0.0352/week² decay, with a
downward nudge for falling positivity and an upward nudge for the degraded response) and s = 0.16, 0.23, 0.29,
0.34 (process SD 0.137 compounding with horizon plus parameter uncertainty). Thresholds:
`reacceleration` G ≥ +0.12 / +0.20 / +0.26 / +0.32; `continued_trend` G ≥ −0.04 / −0.08 / −0.12 / −0.16;
`peak_decline` G < −0.13 / −0.24 / −0.33 / −0.42, discounted by 0.55 / 0.70 / 0.80 / 0.85 for the "clear peak
and sustained" requirement with the residue falling to `plateau`; plus a flat 0.030–0.035 discrete hazard of a
dump / detection-catch-up jump taken from `continued_trend`:

| +k | m | s | P(reacc) | P(peak_decline) | P(plateau) | P(continued) |
|---|---|---|---|---|---|---|
| +1 | −0.05 | 0.16 | 0.144 + 0.030 = 0.174 | 0.309 × 0.55 = 0.170 | 0.216 + 0.139 = 0.355 | 0.301 |
| +2 | −0.11 | 0.23 | 0.089 + 0.035 = 0.124 | 0.286 × 0.70 = 0.200 | 0.266 + 0.086 = 0.352 | 0.324 |
| +3 | −0.18 | 0.29 | 0.065 + 0.035 = 0.100 | 0.303 × 0.80 = 0.242 | 0.280 + 0.061 = 0.341 | 0.318 |
| +4 | −0.26 | 0.34 | 0.044 + 0.035 = 0.079 | 0.319 × 0.85 = 0.271 | 0.297 + 0.048 = 0.345 | 0.305 |

Rounded, with `reacceleration` **flattened** across horizons (the Gaussian tail makes a late upward break look
mechanically less likely than it is, because the threshold widens faster than the variance; the dump,
detection-catch-up and funding-cliff hazards do not decay with time), the mass taken from `plateau` and
`peak_decline`:

**DRC cases — 0.15 / 0.18 / 0.36 / 0.31 · 0.13 / 0.20 / 0.35 / 0.32 · 0.12 / 0.23 / 0.34 / 0.31 ·
0.11 / 0.26 / 0.33 / 0.30** (reacceleration / peak_decline / plateau / continued_trend).

---

## 7. Uganda — read with arithmetic

**Anchor (2026-07-28):** cumulative **20 confirmed cases, 2 confirmed deaths**, 0 new cases, 0 current
admissions, 0 active contacts, 821 of 831 listed contacts having completed 21-day follow-up, 18 recoveries,
**3 525 persons tested**. Outbreak declared over by the Ministry of Health on 2026-07-28; the full 42 days
since the last confirmed case (21 June) elapsed by 2 August (WHO SitRep 12).

- **Cumulative test positivity:** 20/3 525 = **0.567 %** (against 0.806 % on 2 482 tests at the last run,
  0.89 % on 2 242 at 13 July and 1.2 % on 1 787 at 2 July) — falling positivity as volume grows.
- **Incidence:** 20 cases 15 May – 21 June, then **0 new cases on every one of the 37 days 22 June – 28 July**.
  r = 0; observed Rt of the local chain 0; doubling/halving time undefined.
- **Clock:** 37 days since last case at the anchor, **65 days at forecast_date**, 91 days at +4.
- **Dashboard caveat, but a partial reversal of last week's.** The metadata still reads
  `dashboard_as_of_date` 2026-07-28 and **"Updated 28 days ago"**, so the headline is frozen — but
  `total_persons_tested` on the 2026-07-28 row has moved from **2 482 to 3 525 (+1 043 tests, +42 %)** since
  the last scrape, with cases still 20 and deaths still 2. Uganda's testing system is demonstrably live and has
  returned **1 043 consecutive negatives**. That materially strengthens the zero-incidence signal relative to
  the 18 August run, which could only observe a wholly frozen dashboard.
- The newest Uganda observation of any kind in the repo is Africa CDC brief No. **91** (reporting date
  **16 August**), which describes DRC as "the only active outbreak setting"; the country-specific Uganda record
  in `spread_summary.json` still ends at brief No. 83 (8 August).

**Importation pressure (quantified from the repo).**
- `cross_border__poe_passengers__static.csv`: 7 PoEs, **4 357 mean daily passengers into Uganda**
  (Kamango/Busunga 1 308; **Mutwanga/Mpondwe 1 047**; Mahagi/Goli 593; Aru/Vurra 566; Ariwara/Odramacaku 448;
  Boga/Ntoroko 264; Binza/Busanza 131).
- **The single most important Uganda development of the week: Mutwanga health zone (North Kivu) became newly
  affected on 21 August 2026** (INSP SitRep N°099). Mutwanga/Mpondwe is the **second-busiest** crossing in the
  repo's PoE file. The affected, border-adjacent zones Africa CDC names in every brief (Mahagi, Aru, Ariwara)
  carry 1 607 passengers/day; adding Mutwanga takes that to **2 654/day, +65 %**. Two ambulances were also
  burned at **Aru**, on the Ugandan border, on or about 19–21 August (DW via allAfrica, 21 Aug).
- The DRC epidemic is now **9.2×** the size at which the WHO SEIRD model was calibrated (5 514 cases at
  22 August vs 598 at 8 June) and spans six provinces and 57 health zones — but it **decelerated ~13 % in the
  anchor week**, which cuts the other way.
- **Model hazard.** WHO stochastic SEIRD (Lancet ID, 25 June): 12-week Uganda importation probability
  **94.2 %** → weekly hazard 1 − 0.058^(1/12) = 1 − exp(−0.2373) = **0.211/week**.
- **Empirical hazard.** **0 importations detected in the 61 days (8.71 weeks) 22 June – 22 August.** Jeffreys
  Beta(0.5, 0.5): mean weekly hazard 0.5/(8.71 + 1) = **0.052**; 95 % upper bound 1 − 0.05^(1/8.71) =
  1 − exp(−0.3439) = **0.291**.
- **Central estimate ≈ 0.10/week**, between the empirical 0.052 and the modelled 0.211, weighted toward the
  empirical (nine zero weeks with screening, two border mobile laboratories at Bwera and Arua, and 1 043 new
  negative tests) but nudged **up** from the prior run's 0.094 for the Mutwanga extension and the Aru incidents.
- **Exposure window.** Taking 16 August as the last (indirect) negative observation and allowing ~5 days from
  event to confirmation and publication, the unobserved-hazard windows to each horizon are
  **9 / 16 / 23 / 30 days = 1.286 / 2.286 / 3.286 / 4.286 weeks**:
  1 − exp(−0.10 w) = **0.121 / 0.204 / 0.280 / 0.349**.
- **Reporting-visibility discount ≈ 0.60** (raised slightly from 0.55–0.62 last run because the testing counter
  demonstrably moved): → **0.07 / 0.12 / 0.17 / 0.21**, rounded up to **0.08 / 0.13 / 0.18 / 0.22** for the
  Mutwanga step-change in border-adjacent exposure.
- **Conditional on a detected importation**, P(single contained case with no onward spread) ≈ 0.53 →
  `plateau`; P(sustained onward transmission) ≈ 0.34 → `reacceleration`; P(flare that clearly peaks and
  declines inside the window) ≈ 0.13 → `peak_decline`. Uganda's earlier chain did generate secondary
  transmission (5 locally acquired of 20; 4 health-worker infections), but a chain seeded early in the window
  will not yet *look* sustained at +1/+2, so early horizons load onto `plateau` and the mix shifts toward
  `reacceleration` at +3/+4.

**Regime definitions used for Uganda** (necessary because a plateau at exactly zero is indistinguishable from
continued quiescence, and the country is closed):
- `continued_trend` = zero-incidence quiescence persists; the outbreak stays closed.
- `reacceleration` = renewed **sustained** transmission — a re-introduction generating onward cases.
- `plateau` = the curve steps off zero to a very low non-zero level and flattens — a single detected
  re-introduction contained with no onward spread.
- `peak_decline` = a flare that clearly peaks and then declines within the window.

**Uganda deaths.** Confirmed deaths have stood at 2 since Africa CDC's 28 May report — no new death for
~12 weeks. Uganda's outcome mix is 18 recoveries of 20 cases (CFR 10.0 %) against DRC's 47.9 %. A death-regime
change requires a new case *and* survival of the 1–2-week illness-to-death interval, so P(death change) ≈
P(case change) × ~0.35–0.40. The floor of 0.01 per component is not zero because of a **live bookkeeping
route**: WHO counts Uganda at 21 cases / 3 deaths (including 1 probable) while MoH / Africa CDC count 20 / 2,
so a reconciliation could move the reported death count with no transmission at all.

---

## 8. Probabilities and the reasoning per cell

**DRC, cases** — `continued_trend` **0.31 → 0.32 → 0.31 → 0.30**; aggregate change
**0.69 → 0.68 → 0.69 → 0.70**. `plateau` **0.36 → 0.35 → 0.34 → 0.33** is the modal outcome at every horizon:
the most likely single description of the DRC curve at any of the next four Sundays is "growth extinguished,
incidence high and roughly level", because that is what the newest week shows, because the response is too
degraded to drive a fast decline, and because the under-observed provinces set a floor. `peak_decline`
**0.18 → 0.20 → 0.23 → 0.26** — already substantial at +1 (unlike the 0.05 of the prior run) because one
declining week is banked and the peak week is identifiable, and rising thereafter as a second and third
declining week become arithmetically possible and as the Ervebo deployment and the 24 August Temporary
Recommendations get time to act. `reacceleration` **0.15 → 0.13 → 0.12 → 0.11**, cut from the prior run because
the fall in Ituri positivity on rising throughput makes a marked upward break the least-supported regime; its
remaining drivers are Bas-Uele/Haut-Uele/Tshopo detection catch-up, a queued harmonisation dump, Mutwanga and
the Kisangani axis, and the reported funding cliff.

**DRC, deaths** — `continued_trend` **0.38 → 0.37 → 0.35 → 0.33**; aggregate change
**0.62 → 0.63 → 0.65 → 0.67**, below the case figures at every horizon (0.62 ≤ 0.69; 0.63 ≤ 0.68; 0.65 ≤ 0.69;
0.67 ≤ 0.70). `continued_trend` is *higher* than on the case side at every horizon because 41.6 % of confirmed
deaths occur in treatment centres and encode infections from the peak week (640 cases, week to 16 August), so
the death series has a mechanical reason to hold up for another one to two weeks; because the 21-day death
measure is still **+5.0 %** while the 21-day case measure is **−1.1 %**; and because deaths are the noisier and
more backfilled of the two series (130–187 Ituri CTE deaths still unallocated by health zone). `plateau`
0.33 → 0.32 mirrors the case-side plateau; `peak_decline` 0.15 → 0.25 lags the case side by roughly one
horizon; `reacceleration` 0.14 → 0.10, sustained by the community share of deaths stuck at 58.4 %, North Kivu's
67.0 % provincial CFR against Ituri's ~42 %, and the demonstrated habit of attaching earlier deaths
retrospectively.

**Uganda, cases** — `continued_trend` **0.92 → 0.87 → 0.82 → 0.78**; aggregate change
**0.08 → 0.13 → 0.18 → 0.22**, tracking a ~0.10/week re-introduction hazard over unobserved windows of
1.29/2.29/3.29/4.29 weeks, discounted ~0.60 for reporting visibility. Within it, `plateau` (a single contained
re-introduction) 0.06 → 0.11 and `reacceleration` (sustained renewed transmission) 0.01 → 0.08, the mix
shifting toward `reacceleration` at the far horizons because a chain seeded early has time to declare itself.
`peak_decline` 0.01 → 0.03. Slightly **above** the prior run at every horizon, entirely because **Mutwanga**
— a health zone sitting on a 1 047-passengers-a-day crossing into Uganda — became affected on 21 August,
raising affected-zone-adjacent border flow by 65 %; partly offset downward by a ninth consecutive zero week,
1 043 additional negative tests and the DRC epidemic's own deceleration. These are *reported*-curve
probabilities: the MoH dashboard's as-of date has not moved for 28 days, so an unreported re-introduction is a
live possibility this forecast deliberately does not score.

**Uganda, deaths** — `continued_trend` **0.97 → 0.95 → 0.94 → 0.92**; aggregate change
**0.03 → 0.05 → 0.06 → 0.08**, always well below the case values (0.03 ≤ 0.08; 0.05 ≤ 0.13; 0.06 ≤ 0.18;
0.08 ≤ 0.22), reflecting Uganda's 10 % CFR plus the WHO-vs-MoH 3-versus-2 bookkeeping route.

Nothing is set at 0.00 or 1.00.

**Change versus the 2026-08-18 prior, and why.** The prior run read an accelerating epidemic (+19.2 % cases,
+20.5 % deaths) and put DRC case `any_substantial_change` at 0.46 / 0.52 / 0.57 / 0.61 with `peak_decline` at
only 0.05 at +1. **That read has been overtaken.** Five facts drive the revision:
(i) **the newest complete week fell −12.6 % on cases and −13.2 % on deaths** (569/317 against 651/365), the
first non-batch-explained decline of the outbreak, with the peak week (640 cases to 16 August) now identifiable;
(ii) **21-day growth crossed zero** — −1.1 % on cases for 2–22 August against 12 Jul–1 Aug, where WHO's
equivalent block one week earlier read +7.4 %;
(iii) **Ituri laboratory positivity fell 26.9 % → 21.0 % while sample throughput rose 17.7 %**, which
distinguishes a real slowdown from a surveillance contraction, and the alert flow held up on weekdays
(1 728/day, above the prior week's 1 631/day);
(iv) **the retrospective component of the week is 2 cases (0.35 %)**, against 32 % in the week to 26 July, so
the fall is not a batch artefact;
(v) **two step-changes landed** — 70 000 Ervebo doses released on 17 August with compassionate vaccination
launched 19 August, and updated IHR Temporary Recommendations published 24 August adding social and mobility
measures — neither decisive within four weeks but both shifting the balance downward at +3/+4.
Consequently `peak_decline` is raised sharply at the near horizons (0.05/0.10 → 0.18/0.20 at +1/+2) and
modestly at +4 (0.21 → 0.26), `plateau` becomes the modal regime rather than merely the modal *change*
(0.28 → 0.36 at +1), `reacceleration` is cut (0.13–0.16 → 0.11–0.15), and DRC case `any_substantial_change`
rises from 0.46–0.61 to **0.68–0.70**. Uganda's aggregate rises slightly for the overlapping dates
(prior: 0.12 for 30 Aug, 0.17 for 6 Sep, 0.21 for 13 Sep; now 0.08 / 0.13 / 0.18 / 0.22) on the Mutwanga
border-zone extension.

---

## 9. Leading indicators to watch before the next run

1. **The week to 30 August on the 7-day cumulative window.** 548 → 546 → 651 → **569**. A second window at or
   below ~540 would establish `peak_decline`; ~560–620 would confirm `plateau`; ≥ ~650 would say the dip was a
   sawtooth trough and the expansion is intact.
2. **Ituri laboratory positivity and sample throughput together.** 26.9 % on 255/day (1–5 Aug) → 21.0 % on
   301/day (17–20 Aug). Positivity continuing down on flat-or-rising throughput is the cleanest confirmation
   that the turn is real; positivity flat while throughput falls would say the pipeline, not the epidemic, is
   contracting.
3. **Whether a retrospective reconciliation appears.** Read WHO's next weekly report for the "identified
   through retrospective data reconciliation" figure *before* computing any week-over-week ratio. This week's
   was 2 cases; the week to 26 July's was 272.
4. **North Kivu.** 116 → 118 cases/week, flat while Ituri fell 15.7 %; bed occupancy 81–99 %; Mutwanga newly
   affected 21 August; near-daily assaults in Butembo and Beni. Two consecutive weeks above ~130 would
   reopen the `reacceleration` case on its own.
5. **Haut-Uele, Tshopo and Bas-Uele.** Laboratory positivity of 23–53 % on 2–30 samples, points of control on
   strike, no confirmed case reported at all on 19–22 August in three of the six provinces. A sudden appearance
   of these provinces in the data would read as `reacceleration` with no transmission change.
6. **Contact elicitation, not coverage.** New contacts listed around Ituri cases collapsed from ~850/day
   (14–15 Aug) to 184 and 236 (21–22 Aug) while the national denominator stayed ~23 000. Watch the
   contacts-per-case ratio and whether the AP figure (16 % of expected contacts) or the Al Jazeera / ministry
   figure (>85 %) is the one that moves.
7. **Ervebo deployment.** 2 000 compassionate doses launched 19 August in Tshopo/Bas-Uele; ~50 120 of the
   70 000 ICG doses expected by 24 August; 20 000 earmarked for a Phase 3 ring trial with no registration yet
   found on ClinicalTrials.gov (sweep of 25 Aug). Watch for actual ring vaccination in Ituri and North Kivu,
   and for any BDBV efficacy read-out — cross-protection remains unproven.
8. **The funding cliff.** Harneis's "runs out within weeks" (21 Aug) against ~US$1 billion pledged (23 Aug).
   A financing interruption would degrade transmission control and ascertainment simultaneously and could
   produce a false plateau followed by a real re-acceleration.
9. **Implementation of the 24 August Temporary Recommendations** (mass-gathering postponement, crowding
   limits, one-passenger motorbike rule, school-opening measures) and any change to case definitions or the
   reporting cadence that would move the reported curve without a transmission change.
10. **Uganda**: any new confirmed case; whether the MoH dashboard's as-of date resumes moving (it has read
    28 July for 28 days, while `total_persons_tested` rose 2 482 → 3 525); and any alert at Mutwanga/Mpondwe,
    Mahagi/Goli, Aru/Vurra or Ariwara/Odramacaku.

## 10. Key uncertainties

- **The turn rests on a single week.** Weekly log ratios in this series have SD 0.137; −0.106 is inside 1 SD of
  a zero-growth process, and the last day of the window (55 cases on Saturday 22 August) is the lowest daily
  count since 2 August — remove it and the week is −8.0 % rather than −12.6 %.
- **WHO's newest published assessment disagrees** ("transmission has not entered a clear declining phase",
  SR14, data as of 16 August). Its cut-off precedes the evidence, but no in-repo source yet endorses a decline.
- **The contact-tracing evidence is irreconcilable in-repo**: 16 % of expected contacts and <10 % of cases from
  known contacts (AP, 21 Aug) against ">85 %" (Al Jazeera, 24 Aug) and 85.5 % (ministry, 20 Aug), on
  unspecified and non-comparable denominators. If the low figure is right, the reported curve is a weak proxy
  for transmission in either direction.
- **Detection is estimated at only 30–40 %** (Africa CDC, 21 Aug), so a fall in *reported* cases is a fall in a
  fraction of an unknown total; this forecast scores the reported curve, not the epidemic.
- **The death series is partly mechanical.** 58.4 % of confirmed deaths are community deaths confirmed by
  post-mortem swab and are simultaneously new cases, so the death turn is not an independent confirmation of
  the case turn to the degree a lagged series would be.
- **The combined CSV is unusable for the newest week** (cases and deaths swapped on 21 August, the 22 August
  case cumulative absent entirely, deaths missing on 16 and 18 August); the entire series used here is taken
  from the INSP narrative and cross-checked against WHO SR14. Anyone recomputing from
  `DRC_numerical_data_daily.csv` will get different, wrong numbers.
- **Bas-Uele, Tshopo and Haut-Uele are effectively unobserved**, and their laboratory positivity (23–53 % on
  2–30 samples) suggests substantial undetected incidence that could surface abruptly.
- **The Ervebo effect is unknowable from the repo**: the vaccine is not licensed for BDBV, animal protection
  was 3 of 4, human cross-reactive antibody responses are reduced, doses arrived only on 21–24 August, and the
  first 2 000 went to the smallest foci.
- **My +4 horizon exceeds the defensible range identified in-repo.** The 30 July forecast-evaluation preprint
  concludes 21 days, not 29, is the longest routine operational horizon supportable by this outbreak's history.
- **The `continued_trend` / `plateau` boundary is judgement-laden and matters more this week than ever**,
  because the anchor regime is itself transitional. §6 states the alternative anchoring and the ~0.10–0.15 of
  mass it would move.
- **Uganda's importation hazard is bracketed only loosely** (0.052/week empirical vs 0.211/week modelled, a
  factor of 4), its post-declaration surveillance intensity is undocumented, and its dashboard as-of date has
  not moved for 28 days — so the gap between "a re-introduction occurs" and "a re-introduction appears in the
  reported series" is wide and only crudely priced (a 0.60 visibility factor).
- **No mobility data covers the forecast window.** Newest layers: April 2026 relocations, 24 May short-trip
  annex, 18 May PoE means (manifest checked 27 July).
- The anchor is **3 days stale for the DRC** and **28 days stale for Uganda** relative to forecast_date.

## 11. Self-check

- `continued_trend + any_substantial_change = 1` at all 16 (country, metric, horizon) cells. Verified exactly.
- `any_substantial_change = plateau + peak_decline + reacceleration` at all 16 cells. Verified exactly:
  DRC cases 0.36+0.18+0.15=0.69, 0.35+0.20+0.13=0.68, 0.34+0.23+0.12=0.69, 0.33+0.26+0.11=0.70;
  DRC deaths 0.33+0.15+0.14=0.62, 0.33+0.18+0.12=0.63, 0.32+0.22+0.11=0.65, 0.32+0.25+0.10=0.67;
  Uganda cases 0.06+0.01+0.01=0.08, 0.08+0.02+0.03=0.13, 0.10+0.02+0.06=0.18, 0.11+0.03+0.08=0.22;
  Uganda deaths 0.01+0.01+0.01=0.03, 0.02+0.01+0.02=0.05, 0.03+0.01+0.02=0.06, 0.04+0.01+0.03=0.08.
- All probabilities in [0, 1], two decimals, none equal to 0.00 or 1.00.
- Death regime-change ≤ case regime-change at every horizon: DRC 0.62 ≤ 0.69, 0.63 ≤ 0.68, 0.65 ≤ 0.69,
  0.67 ≤ 0.70; Uganda 0.03 ≤ 0.08, 0.05 ≤ 0.13, 0.06 ≤ 0.18, 0.08 ≤ 0.22.
- 40 rows per country, 80 data rows plus header; header matches the required schema exactly.
- No monotonicity forced: DRC case `continued_trend` rises then falls (0.31, 0.32, 0.31, 0.30) and `plateau`
  falls (0.36, 0.35, 0.34, 0.33) while `peak_decline` rises; DRC death `plateau` is flat then falls
  (0.33, 0.33, 0.32, 0.32); Uganda death `peak_decline` is flat at 0.01 throughout.
- Each cell is an endpoint comparison of the regime at `horizon_date` against the anchor trajectory, not a
  cumulative "emerged by +k".
- Every figure traces to a file listed in §1; all arithmetic is shown in §4 and §7. The data-integrity
  corrections (2026-08-21 cases/recoveries swapped; the 2026-08-22 case cumulative absent from the CSV;
  deaths in the recoveries column on 2026-08-18; deaths missing on 2026-08-16; and the carried-forward
  2026-08-06, 2026-08-08 and 2026-08-12/13/14 defects) are documented in §1 and are the reason the series used
  here differs from the CSV's own columns.
