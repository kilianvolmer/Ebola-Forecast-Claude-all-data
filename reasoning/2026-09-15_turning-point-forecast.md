# Turning-point / regime-change forecast — 2026 Bundibugyo (BDBV) outbreak, DRC (+ Uganda, closed)

**forecast_date:** 2026-09-15 (from run context; no clock available)
**Output:** `forecasts/turning_points/2026-09-15.csv` (80 data rows = 2 countries × 2 metrics × 5 events × 4 horizons)
**Prior companion:** `reasoning/2026-09-08_turning-point-forecast.md` (newest, used as a **prior, not a template**), with the
09-01 / 08-25 / 08-18 / 08-11 / 08-04 / 07-28 files as the longer series. Every number below was re-derived from the
refreshed repository data.

**Headline of this run — the national curve is a slow, steady climb, but its internal structure has flipped.**
Last week's read ("high plateau with a fresh upward tilt, engine North Kivu") is confirmed and sharpened by
seven further reporting days (6–12 September, SitReps N°115–N°121). On the 7-day Saturday-aligned window the
national count is **596 (6–12 Sep) against 563 (30 Aug – 5 Sep) and 527 (23–29 Aug)** — **+5.9 %** after
**+6.8 %**, i.e. **two consecutive rising weeks**; on the Sunday-aligned cadence **586** in the week to
6 September against 516, **+13.6 %**, a figure **WHO's external situation report 17 reproduces to the unit**
("586 confirmed cases and 276 confirmed deaths more than in report 16"). Retrospective backfill in the anchor
week is again **exactly zero**. But the composition has inverted: **Ituri, the epicentre and 78.0 % of the
cumulative, is now clearly falling (−19.4 % week-on-week on the Monday–Saturday alignment; WHO SR17 puts it at
−18.3 % over 21 days; laboratory positivity 17.0 % → 14.1 % on unchanged throughput), while North Kivu is
growing at +40.2 % for a second consecutive week (positivity 17.3 % → 24.4 % on identical throughput; beds
150 % occupied on 12 September with no bed at all at Butembo or Katwa)**. North Kivu has gone from 32.5 % to
**45.1 %** of national confirmations in one week. Deaths turned up sharply (**300 vs 264, +13.6 %**), driven by
the **intra-CTE** component (+46 %) rather than the community component (flat) — the lagged echo of the case
rise, not a backfill. **The forecasting question this week is therefore a crossover question: does North Kivu's
growth outrun Ituri's decline, and for how long?**

This file forecasts **the probability that the shape of the reported curve changes** — a regime classification
(`continued_trend` / `plateau` / `peak_decline` / `reacceleration`) at four point-in-time snapshots. It is
**not** a forecast of case or death counts, of spillover, or of under-ascertainment.

---

## 1. Sources actually read in this repository

| Source | Path | What was taken from it |
|---|---|---|
| INSP daily national series (DRC) | `data/processed/DRC_numerical_data_daily.csv` | cumulative confirmed cases / deaths / recoveries and isolation load, rows **2026-05-14 → 2026-09-12**; the new rows 09-06 … 09-12 |
| INSP series provenance | `data/processed/DRC_numerical_data_daily_metadata.json` | GitHub series `latest_date` **2026-09-10** / `latest_value` **7 022** (cases), **3 398** (deaths), **1 671** (recoveries), **837** (isolation); `insp_fallback` for **SitRep N°121 (12-09-2026)** with `national_cumulative_confirmed_cases` **7 200** and `national_cumulative_confirmed_deaths` **3 475**; gap fallback for **N°120 (11-09-2026)**, 7 113 / 3 437, cases and deaths only; the historical `insp_gap_fallbacks` and `parser_preferred_overrides` |
| Spread summaries (INSP / WHO-AFRO / Africa CDC) | `data/spread-summaries/spread_summary.json` | daily national, provincial and health-zone narrative to reporting day **2026-09-12** (SitRep N°114, N°116–N°121); **WHO external situation report 17, data as of 2026-09-06**; DRC `status: "active"`, `last_confirmed_case_date` **2026-09-12**; Uganda `status: "ended"`, `last_confirmed_case_date` **2026-06-21**; border-zone records (Mutwanga, Aru, Ariwara, Mahagi); the new **Bulu (Sud Ubangi)** record |
| Uganda MoH dashboard case series | `data/processed/uganda/numerical_data_uganda_cases.csv` | daily new / cumulative confirmed cases 2026-05-15 → **2026-07-28**; **zero every day from 2026-06-22** |
| Uganda MoH dashboard snapshot | `data/processed/uganda/numerical_data_uganda_numerical_values.csv` | rows 2026-07-21 and 2026-07-28; **`total_persons_tested` still 3 525** (frozen for a third consecutive week); 20 cases, 2 deaths, 0 admissions, 0 active contacts, 18 recoveries, 821/831 contacts completed, 5 465 travellers screened |
| Uganda metadata | `data/processed/uganda/numerical_data_uganda_metadata.json` | `dashboard_as_of_date` 2026-07-28, **"Updated 49 days ago"**, `case_series_end` 2026-07-28, 66 rows, `latest_total_persons_tested` 3 525 |
| NPI summaries | `data/npi-summaries/npi_summary.json` | **daily provincial laboratory throughput and positivity 1–10 September**; daily alerts recorded / verified / validated-as-suspected 1–12 September; national and provincial contact-follow-up numerator and denominator 10–12 September; Ituri death alerts / safe burials / bodies swabbed 10–12 September; PoE traveller volumes 10–12 September; decontamination ring coverage in North Kivu |
| Pharma summaries | `data/pharma-summaries/pharma_summary.json` | INSP bed capacity and occupancy 2–12 September (Ituri 978 → **1 015** beds; North Kivu 220 beds at **115.0 → 115.5 → 130.5 → 141.4 → 139.0 → 150.0 %**; Haut-Uele 134; Tshopo 25/31); Ervebo **2 153 vaccinated in Tshopo at 11 September of 11 703 targeted**; **training of vaccinators and sensitisers in Ituri completed 12 September** ahead of a planned frontline campaign; Tshopo therapeutic/PEP counts |
| Context summaries | `data/context-summaries/context_summary.json` | North Kivu's rising share of daily confirmations (46.5 % on 9 Sep, 53.8 % on 10 Sep); North Kivu over-saturation 139.0 % / 150.0 % with **49 % of patients cared for outside CTEs**; only **40 % (2 of 5) of bodies intercepted at Ituri points of control carried a swab document** (12 Sep); safe-burial resistances at Bambu, Komanda, Nizi, Mambasa, Rwampara; Ituri patient-transfer completion 42.4 % / 51.5 %; Haut-Uele PoE reporting completeness 54.5 % |
| Web research — effectiveness | `data/web_research/effectiveness_summary.json` | **the 10 September technical evaluation and the government's "under control / peak passed in the third week of August" claim**, with its countervailing indicators; **the Sud-Ubangi imported case and its undetected cross-border journey**; **three confirmed cases at the 70 000-person Plaine de Savo displacement site (13 Sep)**; Ervebo coverage ~2 000–2 007 frontline workers, **all in Tshopo/Bas-Uele, not the epicentre**; **Uganda's 21-day supervised quarantine for pupils arriving from DRC** |
| Web research — acceptance | `data/web_research/acceptance_summary.json` | **four confirmed cases in two Bunia schools including one pupil death (11 Sep), classes kept open**; a confirmed patient absconding at Tshopo (10 Sep); refusal of post-mortem sampling; barrier-measure failure at the Savo site for lack of water and handwashing containers |
| Web research — other findings | `data/web_research/other_findings_summary.json` | **the direct contradiction: government "under control" versus WHO reported as saying the outbreak "remains out of control" and on track to surpass 2014–16 West Africa**, published in the same three days; the itinerary discrepancies for the Sud-Ubangi case; cabinet-council vigilance call |
| Web research — flexible | `data/web_research/flexible_summary.json` | sub-national hierarchical-Bayesian Rt for the week of 6 Aug (Ituri 0.91, North Kivu 1.23, Haut-Uele 1.79; Katwa 1.39; Mongbwalu 0.36); Nesteruk preprint (7 Sep) reporting a doubling time of **23.34 days to 16 August** and consistent under-shooting of the exponential fit thereafter; Nyman nowcasting-validation preprint (8 Sep) on **official figures becoming public a median of two days after their data date**; SEIRD 12-week Uganda importation probability **94.2 %**; the ECDC/IHR-EC date discrepancy for Uganda's last case |
| Mobility mirror + description | `data/raw/bdbv2026_mobility_data/manifest.json`, `README_bdbv2026_mobility_data.md` | manifest `checked_at` **2026-07-27**; newest layers are April 2026 Flowminder relocations, the 24 May short-trip annex and 18 May PoE means — **no mobility layer covers 2026-08 or 2026-09** |
| Cross-border PoE volumes | `.../cross-border-movements/processed/cross_border__poe_passengers__static.csv` | 7 PoEs, **4 357** mean daily passengers into Uganda (Kamango/Busunga 1 308; **Mutwanga/Mpondwe 1 047**; Mahagi/Goli 593; Aru/Vurra 566; Ariwara/Odramacaku 448; Boga/Ntoroko 264; Binza/Busanza 131) |

**Reconciliation rule applied.** Cadences are never mixed. WHO weekly "as of Sunday" and the INSP daily
cumulative now agree **exactly at four consecutive Sundays**: 2026-08-16 (5 021 / 2 378, SR14),
2026-08-23 (5 584 / 2 680, SR15), 2026-08-30 (6 100 / 2 950, implied by SR17's deltas) and **2026-09-06
(6 686 / 3 226, SR17)**. SR17's "586 confirmed cases and 276 confirmed deaths more than in report 16" equals
6 686 − 6 100 and 3 226 − 2 950 **to the unit**. Wire and ministry-of-communication figures are not used; the
repository documents wire copy running ~2 days behind the national bulletin, and the Nyman preprint puts the
median publication lag of the compiled official figure at two days after its data date.

**Data-integrity notes.**
1. **Cases and deaths close exactly against the narrative for every day 5–12 September** (worked in §4.1).
   Retrospective additions in the anchor week: **0**.
2. **Recoveries are unusable after 2026-09-10.** The combined CSV leaves recoveries blank for 09-11 and 09-12;
   the metadata records a parsed `national_cumulative_recovered_cases` of **"7"** for SitRep N°121 — an evident
   parse failure against 1 671 at 10 September. Recoveries are therefore read only to 2026-09-10 and are not
   used as a regime signal this week.
3. **Suspected-cases-in-isolation is blank for 09-11 and 09-12** in the CSV; the narrative gives national
   patients in isolation or in CTEs as **855 (11 Sep)** and **923 (12 Sep)**, which I use qualitatively only.
4. **The affected-health-zone denominator changed** from 151 to **167** (and health areas to 3 104) between
   runs. The numerator series is unaffected: 57 → 58 → 60 → 61 → **62**.

**`anchor_date` = 2026-09-12** (SitRep N°121, a Saturday), the newest reliable reporting day; the anchor is
**3 days stale** relative to `forecast_date`.

---

## 2. Countries included / excluded

**Included — DRC (active).** Last confirmed cases notified **2026-09-12** (87 new: Ituri 44, North Kivu 37, the
remainder in Haut-Uele, Tshopo and Bas-Uele). **62 of 167** health zones and 246 of 3 104 health areas (7.9 %)
across **seven** provinces (Ituri, North Kivu, Haut-Uele, Tshopo, South Kivu, Bas-Uele and — new on
10 September — **Sud Ubangi**). Outbreak not closed. Geographic extension: **+1 zone** in the anchor week
(Bulu, Sud Ubangi), but that zone opens a **seventh province** roughly 1 000 km from the epicentre.

**Included but FLAGGED — Uganda (formally closed).** `spread_summary.json` records Uganda as `status: "ended"`
with `last_confirmed_case_date` **2026-06-21**; the Ministry of Health declared the outbreak over on
**28 July 2026**; WHO declared the end on **25 August 2026** (ECDC CDTR week 35); and **WHO SR17 (data as of
6 September) lists Uganda's status as ended**, with no new confirmed case or death in the last seven days and
cumulative totals unchanged at 20 confirmed cases and 2 confirmed deaths plus 1 probable case and 1 probable
death. (`flexible_summary.json` flags the unresolved discrepancy between ECDC's "no cases since 21 June" and
the IHR EC's "no new cases detected since 16 July"; logged, not resolved.)

Under my own inclusion rule ("active/ongoing transmission, **not formally closed**") Uganda fails and would be
dropped. I keep it in the CSV, **explicitly flagged**, because (a) the launching task names Uganda; (b) WHO's
IHR EC report still names re-introduction into Uganda as the leading cross-border risk; (c) comparability with
the seven prior runs; (d) a re-introduction watch is more informative than silence. **Consumers who require the
strict "not formally closed" definition should drop the 40 Uganda rows.** For Uganda the only meaningful regime
change is a re-introduction.

**Excluded.**
- **France** — single imported case (physician, confirmed 24 June, recovered, discharged 4 July), record
  `status: "ended"`, no secondary transmission. Excluded as a single imported/recovered case.
- **Germany** — `spread_summary.json`: "Country newly reached … through a single imported case, **with no local
  transmission reported**" (US humanitarian worker medevaced to Frankfurt). Excluded.
- **Czechia, United Kingdom, United Arab Emirates** — a transferred contact, a precautionary asymptomatic
  evacuation, and a travel-history alert with no cases. Excluded.
- **Kenya, South Sudan, Rwanda, Burundi, CAR** — preparedness / modelled-importation only, no cases. Excluded.
- **Ituri, North Kivu, Haut-Uele, Tshopo, South Kivu, Bas-Uele and Sud Ubangi are provinces, not countries.**
  South Kivu remains the only affected province without active transmission (WHO SR17: Miti-Murhesa among the
  nine health zones nationally with no confirmed case in 17 August – 6 September). Provincial status does not
  change country inclusion.

---

## 3. Framing

- **Reporting week-ending = Sunday**, verified against the newest situation reports: WHO's weekly external
  situation report **17** carries data as of **2026-09-06 (Sunday)**, report 15 as of 23 August, report 14 as of
  16 August — all Sundays. INSP publishes daily (SitRep N°121 for reporting day 12 September).
- 2026-09-15 is a **Tuesday**. **Horizons** — the next four Sunday week-endings on/after forecast_date:
  **+1 = 2026-09-20, +2 = 2026-09-27, +3 = 2026-10-04, +4 = 2026-10-11.**
- **Anchors.**
  - **DRC:** `anchor_date` **2026-09-12**, cumulative **7 200 confirmed cases / 3 475 confirmed deaths**
    (INSP SitRep N°121; crude CFR 3 475/7 200 = **48.26 %**). `days_from_anchor` = **8 / 15 / 22 / 29**.
  - **Uganda:** `anchor_date` **2026-07-28**, cumulative **20 confirmed cases / 2 confirmed deaths**, 0 new
    cases, 0 admissions, 0 active contacts, 18 recoveries, **3 525 persons tested** (MoH dashboard as-of date,
    unchanged, "Updated 49 days ago"). `days_from_anchor` = **54 / 61 / 68 / 75**.
- The anchor is a **Saturday** while the horizons are Sunday-ending. The one-day offset is immaterial for a
  week-over-week ratio and is stated rather than hidden; §4.2 reports the Sunday-aligned, Saturday-aligned and
  Monday–Saturday series and all three agree in sign.
- Each horizon is a **snapshot**: the regime at `horizon_date` versus the anchor trajectory, not a cumulative
  "emerged by +k". Probabilities are therefore **not** forced monotone across +1→+4.

---

## 4. DRC — growth read with arithmetic

### 4.1 The daily series closes exactly, so neither the case rise nor the death rise is a backfill artefact

Daily new confirmations from the CSV cumulative, reporting days 6–12 September:
6 686−6 604 = **82**; 6 757−6 686 = **71**; 6 843−6 757 = **86**; 6 942−6 843 = **99**; 7 022−6 942 = **80**;
7 113−7 022 = **91**; 7 200−7 113 = **87**. Sum **596**; cumulative check 7 200 − 6 604 = **596** ✔.
The INSP narrative matches for every day with a published SitRep summary: N°116 "71 new confirmed cases",
N°117 "86", N°118 "99", N°119 "80", N°120 "91", N°121 "87". (SitRep N°115, reporting day 6 September, has no
narrative entry in `spread_summary.json`; its cumulative 6 686 is nonetheless confirmed independently by **WHO
SR17**, whose data date is 6 September and whose national total is **6 686 / 3 226**.)
**The retrospective component of the week is exactly 0 cases (0.0 %)** — a fourth consecutive week with no
backfill.

Daily confirmed deaths, same seven days: 3 226−3 175 = **51**; 3 267−3 226 = **41**; 3 310−3 267 = **43**;
3 349−3 310 = **39**; 3 398−3 349 = **49**; 3 437−3 398 = **39**; 3 475−3 437 = **38**. Sum **300** =
3 475 − 3 175 ✔. Narrative community + intra-CTE splits, 7–12 September: (31+10), (19+24), (29+10), (31+18),
(32+7), (28+10) = 41, 43, 39, 49, 39, 38 ✔.
**Community post-mortem deaths 170, intra-CTE deaths 79 over 7–12 September.**

### 4.2 Cases — a second consecutive rising week, but a slower one

**A. Sunday-aligned weekly incidence** (the cadence the horizons use; the week to 26 July is shown with WHO's
272 retrospective cases stripped, as in every prior run). The week to 13 September is incomplete at the anchor
(six of seven days) and is shown as such.

| Week ending | Cumulative | New in week | Ratio | log ratio | Cases/day |
|---|---|---|---|---|---|
| 2026-07-26 | 3 262 | **567** (839 raw) | — | — | 81.0 |
| 2026-08-02 | 3 802 | 540 | 0.952 | −0.049 | 77.1 |
| 2026-08-09 | 4 381 | 579 | 1.072 | +0.070 | 82.7 |
| **2026-08-16** | **5 021** | **640 — peak week to date** | 1.105 | +0.100 | 91.4 |
| 2026-08-23 | 5 584 | 563 | 0.8797 | −0.128 | 80.4 |
| 2026-08-30 | 6 100 | 516 | 0.9165 | −0.087 | 73.7 |
| **2026-09-06** | **6 686** | **586** (WHO SR17 ✔) | 1.1357 | **+0.1272** | 83.7 |
| *2026-09-13 (6 of 7 days)* | *7 200 at 12 Sep* | *514 in 6 d* | *—* | *—* | ***85.7*** |

Last week's projection for the week to 6 September was **563–580**; it landed at **586**, i.e. above the range.
Projecting the week to 13 September: Sundays in this series run 76 (16 Aug), 70 (23 Aug), 59 (30 Aug), 82
(6 Sep), mean 71.75. Adding 59–82 to 514 gives **573–596**, central **~586** — i.e. the Sunday week closing one
day after the anchor is on course to be **flat** against 586, log ratio ≈ **0.00**.

**B. Saturday-aligned 7-day windows (complete weeks, used for all arithmetic below).**

| 7-day window | New cases | Ratio vs previous | log ratio | Cases/day |
|---|---|---|---|---|
| 09–15 Aug | 4 945 − 4 294 = **651** | — | — | 93.0 |
| 16–22 Aug | 5 514 − 4 945 = **569** | 0.8740 | −0.1346 | 81.3 |
| 23–29 Aug | 6 041 − 5 514 = **527** | 0.9262 | −0.0767 | 75.3 |
| 30 Aug – 5 Sep | 6 604 − 6 041 = **563** | 1.0683 | +0.0661 | 80.4 |
| **6–12 Sep (anchor)** | 7 200 − 6 604 = **596** | **1.0586** | **+0.0569** | **85.1** |

**C. Monday–Saturday alignment (removes the Sunday-effect asymmetry entirely).**
24–29 Aug: **457**. 31 Aug – 5 Sep: 86+64+92+94+86+82 = **504**. 7–12 Sep: 71+86+99+80+91+87 = **514**.
Ratios **504/457 = 1.1028 (+10.3 %)** then **514/504 = 1.0198 (+2.0 %)**. Same sign, smaller magnitude.

**Derived parameters at the anchor.**
- **7-day:** 596/563 = 1.05861 → r = ln(1.05861)/7 = 0.056953/7 = **+0.008136/day**;
  **Rt proxy (Tg ≈ 14 d) = exp(0.008136 × 14) = exp(0.11391) = 1.12**; **doubling time = ln2/0.008136 =
  85.2 days**.
- **Mon–Sat 7-day-separated:** r = ln(1.0198)/7 = 0.019606/7 = **+0.002801/day**; **Rt proxy = exp(0.03921) =
  1.04**; doubling 247 days.
- **14-day separation:** 596/527 = 1.13093 → r = ln(1.13093)/14 = 0.123047/14 = **+0.008789/day**;
  **Rt proxy = exp(0.123047) = 1.13**; doubling 78.9 days.
- **28-day (14-day blocks):** 30 Aug – 12 Sep = 7 200 − 6 041 = **1 159**; 16–29 Aug = 6 041 − 4 945 =
  **1 096**; ratio 1.05748 → r = ln(1.05748)/14 = **+0.003992/day**; **Rt proxy = 1.06**; doubling 173.6 days.
- **The four windows now agree in sign for the first time since mid-August:** +5.7 % (7-day), +2.0 % (Mon–Sat),
  +6.5 %/week (14-day), +2.8 %/week (28-day). **The national reported curve is growing slowly, r ≈ +0.004 to
  +0.008/day, Rt proxy 1.04–1.13.**
- **Weekly log ratios, ten complete Sunday-aligned weeks:** +0.202, +0.067, +0.305, +0.209, −0.049, +0.070,
  +0.100, −0.128, −0.087, **+0.127**. Mean **+0.0816/week**; **SD 0.1386/week** (Σ squared deviations 0.172797,
  ÷9 = 0.019200). Least-squares trend (x = 1…10, x̄ = 5.5): Σ(x−x̄)(y−ȳ) = **−2.0630**, Σ(x−x̄)² = 82.5 → slope
  **−0.02501/week²**, fitted value at the anchor week **−0.031** against an observed **+0.127** — the latest
  complete week sits **~0.16 above** the decaying trend, and the projected next week (~0.00) sits ~0.055 above
  its fitted −0.055. The long-run decay is real but the last two weeks have run above it.

**D. Provincial decomposition — the crossover.** (Monday–Saturday, the only clean like-for-like comparison,
since provincial cumulatives are published only for days with a narrative entry; provincial daily splits from
the INSP narrative, cumulative-checked.)

| Province | 24–29 Aug | 31 Aug – 5 Sep | 7–12 Sep | Latest change | Cumulative at 12 Sep |
|---|---|---|---|---|---|
| **Ituri** | **317** | 310 | 41+55+47+30+33+44 = **250** | **−19.4 %** (after −2.2 %) | **5 615** (78.0 % of national) |
| **North Kivu** | **100** | 164 | 27+27+46+43+50+37 = **230** | **+40.2 %** (after +64.0 %) | **1 269** |
| Haut-Uele / Tshopo / Bas-Uele / Sud Ubangi | ~41 | ~30 | **34** | flat | — |
| **National** | **457** | **504** | **514** | **+2.0 %** | **7 200 / 3 475** |

Cumulative checks: Ituri 5 326 (5 Sep) → 5 406 (7 Sep, narrative) → 5 615 (12 Sep, and 5 615/7 200 = 77.99 %,
matching INSP's stated "78.0 % of cumulative confirmed cases") ✔; North Kivu 1 000 (5 Sep) → 1 066 (7 Sep) →
**1 269** (12 Sep) ✔, so North Kivu's full 7-day total 6–12 September is 1 269 − 1 000 = **269** and Ituri's is
5 615 − 5 326 = **289**; 289 + 269 + 38 = **596** ✔.

**Shares of the anchor week (7-day): Ituri 289/596 = 48.5 % (was 61.5 %), North Kivu 269/596 = 45.1 % (was
32.5 %), others 6.4 %.** On single days North Kivu reached **46.5 % (9 Sep), 53.8 % (10 Sep) and 54.9 %
(11 Sep) of national confirmations** — more than Ituri on two of them, the first time in the outbreak.

Growth rates by province (Mon–Sat, 14-day separation):
- **Ituri:** 250/317 = 0.7886 → r = ln(0.7886)/14 = −0.237455/14 = **−0.016961/day**; **Rt proxy = 0.79**;
  **halving time 40.9 days**. WHO SR17's independent 21-day comparison gives Ituri **−18.3 %**.
- **North Kivu:** 230/100 = 2.300 → r = ln(2.300)/14 = 0.832909/14 = **+0.059494/day**; **Rt proxy = 2.30**;
  **doubling time 11.7 days**. WHO SR17's 21-day comparison gives North Kivu **+47.4 %** and describes "a marked
  and sustained increase … its highest incidence since the start of the outbreak", with **Butembo, Katwa and
  Beni** named as established hotspots in "strong resurgence".

**Mechanical crossover arithmetic.** Anchor week = Ituri 289 + North Kivu 269 + others 38. If Ituri continues
at −19 %/week and North Kivu decays from +40 % toward +15 %/week, the national weekly totals are 628 / 679 /
739 / 795 at +1…+4, i.e. average weekly log growth **+0.052 / +0.065 / +0.072 / +0.072**. If instead North Kivu
saturates by +2 (+30 %, +15 %, +5 %, −5 %) the path is 628 / 644 / 635 / 591, average **+0.052 / +0.039 /
+0.021 / −0.002**. If Ituri falls 20 %/week and North Kivu grows only 10 %, the path is 565 / 548 / 544 / 549,
average **−0.052 to −0.019/week**. **The plausible four-week national outcome therefore spans roughly
−2 %/week to +7 %/week under non-extreme provincial assumptions** — which is exactly why `continued_trend`
becomes modal from +2 onward while `reacceleration` retains substantial weight at +1.

### 4.3 Deaths — a sharp turn up, and it is the lagged echo of the case rise

| 7-day window | New deaths | Ratio | log ratio | Deaths/day |
|---|---|---|---|---|
| 09–15 Aug | 2 325 − 1 960 = **365** | — | — | 52.1 |
| 16–22 Aug | 2 642 − 2 325 = **317** | 0.8685 | −0.1410 | 45.3 |
| 23–29 Aug | 2 911 − 2 642 = **269** | 0.8486 | −0.1643 | 38.4 |
| 30 Aug – 5 Sep | 3 175 − 2 911 = **264** | 0.9814 | −0.0188 | 37.7 |
| **6–12 Sep (anchor)** | 3 475 − 3 175 = **300** | **1.1364** | **+0.1278** | **42.9** |

- **7-day:** r = ln(1.1364)/7 = 0.127834/7 = **+0.018262/day**; **Rt proxy = exp(0.018262 × 14) =
  exp(0.255668) = 1.29**; doubling 38.0 days.
- **14-day separation:** 300/269 = 1.1152 → r = **+0.007787/day**; **Rt proxy = 1.12**; doubling 89.0 days.
- **28-day (14-day blocks):** 30 Aug – 12 Sep = 3 475 − 2 911 = **564**; 16–29 Aug = 2 911 − 2 325 = **586**;
  ratio 0.9625 → r = **−0.002730/day**; **Rt proxy = 0.96**; halving 253.9 days — **flat over four weeks**.
- **Sunday-aligned:** 367 (w/e 16 Aug, peak) → 302 → 270 → **276** (w/e 6 Sep; **WHO SR17 confirms 276**) →
  249 in six days to 12 September; Sunday deaths run 53, 38, 39, 51, so the week to 13 September projects to
  **~289–299**, i.e. **+5 % to +8 %** against 276.
- **The one-week-lag relationship is remarkably tight.** ln(586/516) = **+0.1272** (cases, w/e 30 Aug → 6 Sep)
  against ln(300/264) = **+0.1278** (deaths, 7-day windows one week later). Weekly deaths ÷ *previous* week's
  cases: 300/586 = **51.2 %**, 264/516 = **51.2 %**, 269/563 = 47.8 %. **The death curve is behaving as a
  one-week-lagged, ~51 %-scaled copy of the case curve**, which is the cleanest structural statement available
  this week and is what the death-side model in §6.2 is built on.
- **Composition has reversed from last week.** Community post-mortem deaths **170** and intra-CTE deaths **79**
  over 7–12 September, against **171** and **54** over 31 August – 5 September. Community per day 28.5 → **28.3
  (−0.6 %)**; intra-CTE 9.0 → **13.2 (+46.3 %)**. **The community share of confirmed deaths fell from 76.0 % to
  68.3 %.** The intra-CTE rise tracks a much larger admitted cohort (national patients in isolation/CTEs 770 on
  2 September → 855 on 11 September → **923 on 12 September**; Ituri 131 admissions on 12 September alone) —
  i.e. it is a genuine clinical-outcome signal, not a swabbing-effort signal.
- **Crude cumulative CFR:** 47.99 % (23 Aug) → 48.36 % (30 Aug) → 48.08 % (5 Sep) → **48.26 %** (12 Sep).
- **Weekly deaths ÷ weekly cases (same week):** 55.7 % → 51.0 % → 46.9 % → **50.3 %**.
- **Recoveries** 1 548 (5 Sep) → 1 671 (10 Sep) = 123 in 5 days (**24.6/day**, from 27.5/day); the 11–12
  September values are unusable (§1 note 2).

### 4.4 Leading indicators — is the provincial divergence real, or a surveillance artefact? (Real, in both directions.)

| Indicator | 1–5 Sep (or 31 Aug – 5 Sep) | 7–12 Sep (or 7–10 Sep) | Change |
|---|---|---|---|
| Alerts recorded / day (Mon–Sat) | 12 324 / 6 = **2 054.0** | 1 508, 2 140, 1 941, 2 254, 1 923, 1 978 → 11 744 / 6 = **1 957.3** | **−4.7 %** |
| Validated suspected cases (Mon–Sat) | **2 265** | 329+408+386+429+372+445 = **2 369** | **+4.6 %** |
| **Confirmed ÷ validated suspected** | 504/2 265 = **22.25 %** | 514/2 369 = **21.70 %** | **−0.55 pp** |
| **Ituri laboratory positivity** | 261/1 534 = **17.01 %** on **306.8** samples/day (1–5 Sep) | 173/1 223 = **14.15 %** on **305.8** samples/day (7–10 Sep) | **−2.9 pp on identical throughput** |
| **North Kivu laboratory positivity** | 101/585 = **17.26 %** on **146.3** samples/day (1–4 Sep) | 143/586 = **24.40 %** on **146.5** samples/day (7–10 Sep) | **+7.1 pp on identical throughput** |
| Haut-Uele laboratory throughput | 26, 21, 37, 37 samples/day | 19, 3, 21, **236** (10 Sep, positivity **2.5 %**) | **step change in testing volume** |
| Contact-follow-up coverage | ~87.3 % (31 Aug – 5 Sep) | 87.7 %ish (10 Sep), 87.6 % (11 Sep), 88.0 %/91.3 % (12 Sep, report internally inconsistent) | stable/improving |
| North Kivu contacts under follow-up | rising through early Sep | 11 381 → 11 823 → **12 310** | **+8.2 % in 2 days** |
| Ituri bed occupancy | 978 beds, 44–52 % | **983 → 989 → 1 005 → 1 007 → 1 015 beds**, 43–47 % | capacity up, occupancy flat |
| **North Kivu bed occupancy (220 beds)** | 102.7–128.2 % | **115.5, 130.5, —, 141.4, 139.0, 150.0 %**; 342 patients on 12 Sep; **49 % cared for outside CTEs**; **no bed at all at Butembo or Katwa** | **deteriorating fast** |
| National patients in isolation / CTEs | 770 (2 Sep) | **855 (11 Sep), 923 (12 Sep)** | **+19.9 % vs 2 Sep** |
| Affected health zones | 61 of 151 | **62 of 167** (+1: Bulu, Sud Ubangi — a **seventh province**) | slower zone spread, longer geographic jump |

Four readings follow.

**First, Ituri's decline is epidemiological, not a testing artefact.** A testing-driven fall produces falling
confirmations with *falling* throughput and *stable* positivity. The opposite happened: Ituri's sample
throughput was **305.8/day against 306.8/day** — identical to within 0.3 % — while **positivity fell 17.0 % →
14.1 %** and cases fell 19 %. WHO SR17's 21-day comparison independently gives **−18.3 %** and names
**Mongbwalu** as a previously prominent hotspot with declining activity (the in-repo hierarchical-Bayesian
preprint put Mongbwalu's Rt at 0.36 for the week of 6 August). The government's claim that ten of 61 zones have
had no case for ≥21 days is consistent with WHO's count of **nine** such zones for 17 August – 6 September.

**Second, North Kivu's rise is equally real, and on the same clean denominator.** Throughput **146.5/day
against 146.3/day** — identical to within 0.2 % — while **positivity rose 17.3 % → 24.4 %**. Rising yield on an
unchanged denominator means the province's true rise is, if anything, **understated** by the reported curve.
Corroborating: beds at **150 %** with 49 % of patients outside CTEs and no bed at Butembo or Katwa;
contacts under follow-up +8.2 % in two days; WHO SR17 "highest incidence since the start of the outbreak";
decontamination rings opened in only 31 of 48–49 expected (63–65 %) with teams still to be activated, trained
and paid in Katwa, Biena, Masereka and Kyondo.

**Third, the national aggregate is neither of these — it is their sum, and it is nearly balanced.** The
confirmed-per-validated-suspect ratio is essentially unchanged (22.25 % → 21.70 %) on a slightly smaller alert
flow and a slightly larger validated-suspect flow, so there is **no evidence that the national +2 % to +6 % is a
surveillance artefact in either direction**. But one province is halving every 41 days and another is doubling
every 12 days, and the national regime over the next month is determined by which crosses which — the single
largest structural uncertainty in this run.

**Fourth, the response is expanding but still behind the epidemic in North Kivu, and the new downward forces
cannot act inside four weeks.** Ituri bed capacity grew 978 → 1 015 and occupancy is ~46 %; Ervebo reached
**2 153 people in Tshopo at 11 September of 11 703 targeted** — still **not in the epicentre** (Healio,
10 September: "those vaccinated are stationed in Tshopo and Bas-Uele … rather than in Ituri, where the outbreak
is centred"; ~4 % of the 50 000 frontline doses two weeks after launch) — although **training of vaccinators
and sensitisers in Ituri was completed on 12 September** with a frontline campaign planned, the first credible
downward force to reach the epicentre. Against this: only **14 of 33** organised patient transfers completed in
Ituri on 11 September (42.4 %), **14 bodies unswabbed at Fataki and Mandima for lack of inputs and teams**
(10 September), only **40 % (2 of 5) of bodies intercepted at Ituri points of control carrying a swab
document** (12 September), safe-burial resistances at Bambu, Komanda, Nizi, Mambasa and Rwampara, and Haut-Uele
point-of-entry reporting completeness at **54.5 %**.

---

## 5. DRC — confounders that can mimic (or mask) the turn

1. **The window still matters, but much less than last week.** 7-day +5.9 %, Mon–Sat +2.0 %, 14-day +6.5 %/week,
   28-day +2.8 %/week. All four now agree in **sign**; the disagreement is only in magnitude. This is the
   first week of the run series in which the framing is not the dominant uncertainty.
2. **One week is one week.** Weekly log-ratio SD in this series is **0.1386**; the observed +0.057 (7-day) is
   0.4 SD from zero and the Sunday-aligned +0.127 is 0.9 SD. The projected week to 13 September is **flat**.
   A single rising pair of weeks is not proof that the 16 August peak has been undone — the government's own
   assessment places the peak in the third week of August and reads the curve as descending.
3. **In-repo sources directly contradict each other on the trajectory, at the highest level.**
   `other_findings_summary.json` records that within three days the **Congolese government and response team
   declared the epidemic "under control" with the peak passed in the early third week of August** (Radio Okapi
   11 Sep, Actualite.cd 12 Sep, AFP 13 Sep) while **WHO was reported by AP/NBC (11 Sep) and Al Jazeera (11 Sep)
   as saying the outbreak "remains out of control" and is on track to surpass the 2014–16 West Africa
   epidemic**. I resolve this by using the **numbers**, not the characterisations: the reported national curve
   is growing slowly, Ituri is falling and North Kivu is surging, so both statements are partly supported.
   The virologist quoted by Radio Okapi himself says "several more weeks are needed". Flagged, not resolved.
4. **Ascertainment is still biased downward, and by a variable amount.** 68.3 % of confirmed deaths are
   community post-mortem confirmations; 14 bodies went unswabbed at Fataki and Mandima on 10 September; only
   40 % of bodies intercepted at Ituri points of control on 12 September carried a swab document; nine swabs
   failed in Ituri on 12 September. The IHR EC puts true size at **3–4× reported**. Any resolution of the
   swab/burial backlog adds cases and deaths mechanically and would read as `reacceleration`.
5. **Haut-Uele's testing step change.** Sample throughput went from 19–37/day to **236 on 10 September** at
   2.5 % positivity. A sustained scale-up in a previously nearly unobserved province (10 of 24 health areas
   mapped as resistance zones in earlier weeks; PoE reporting completeness 54.5 %) can generate a detection
   catch-up that reads as `reacceleration` with no transmission change — or, as on 10 September, reassurance.
6. **The seventh province is one imported case, not a new focus — yet.** Bulu (Sud Ubangi) recorded **one**
   confirmed case and death on 10 September, a 23-year-old man who left South Kivu on 10 July and travelled
   through Rwanda, Uganda, Ituri, Kisangani and Lisala before dying on 5 September; **38 contacts quarantined**
   (Al Jazeera), a team deployed with >300 vaccine doses. It adds a province and a zone to the headline counts
   without (so far) adding transmission — a classic source of an apparent geographic "acceleration" that is
   really a single long-distance seeding. It is also **direct evidence that symptomatic travellers cross two
   international borders and a river corridor undetected**, which matters for §7.
7. **Two new amplification settings appeared in the anchor week and land at +1/+2.** (a) **Four confirmed
   cases in two Bunia schools, including one pupil death, reported 11 September, with classes kept open** —
   the 1 September reopening effect the last run priced at +2/+3 has now materialised. (b) **Three confirmed
   cases at the Plaine de Savo displacement site (>70 000 people) in Djugu, reported 13 September**, with too
   few water containers for handwashing. Both are in Ituri, the province otherwise declining.
8. **Backlog / harmonisation dumps.** None in the anchor week (cases and deaths both close to the unit), but
   the series has produced two (22 July, +369 in a day; 272 of 839 cases in the week to 26 July) and one alert
   compilation catch-up (31 August).
9. **Death allocation and the lag structure.** With ~68 % of deaths confirmed post-mortem, week boundaries are
   soft in both directions; but this week the death rise is carried by the **intra-CTE** component, which is a
   lagged clinical signal rather than a swabbing-effort signal, so the death series is *more* informative than
   last week. North Kivu health-zone CFRs run 50–66 % (Katwa, Butembo 150/225 = 66.7 %, Musienene 58/110 =
   52.7 %, Kyondo 17/29, Oicha 7/11) against Ituri zone CFRs of 22–47 %, so the national CFR will drift up
   mechanically as North Kivu's share grows, independent of severity.
10. **Right-truncation and weekday effects.** The anchor is a **Saturday**; the Sunday that closes the horizon
    cadence (13 September) is not in the repository. All three alignments are reported and they agree in sign.
11. **Sub-national Rt is heterogeneous and partly supercritical.** The in-repo hierarchical-Bayesian preprint
    gives, for the week of 6 August, Ituri **0.91** (0.68–1.24), North Kivu **1.23** (0.87–1.72), Haut-Uele
    **1.79** (1.24–2.67), Katwa **1.39**, Mongbwalu **0.36**, Butembo 0.64. Five weeks on, the Katwa/Butembo/Beni
    axis is precisely where WHO SR17 records "strong resurgence" — the preprint's warning that a national
    aggregate masks supercritical zones is being borne out.
12. **Model evidence cuts both ways.** The Nesteruk preprint (7 September) reports a doubling time of
    **23.34 days to 16 August** with cumulative cases running consistently **below** the exponential fit
    thereafter (deceleration); the Lupande preprint reports phase doubling times lengthening 8.9 → 19.5 →
    25.1 days. Neither covers September, and both are single-fit growth-curve exercises, not mechanistic models.
13. **Security, access and financing.** Patient transfers completed at 42.4–51.5 % in Ituri; a confirmed patient
    absconded in Tshopo on 10 September; decontamination teams still unactivated and unpaid in four North Kivu
    zones; the US$1.3 bn 180-day plan remains an appeal. A financing or access interruption degrades
    transmission control and ascertainment simultaneously — a two-sided risk that can produce a false plateau
    followed by a real re-acceleration.
14. **No mobility layer covers the forecast window.** The manifest's `checked_at` is **2026-07-27**; newest
    layers are April 2026 Flowminder relocations, the 24 May short-trip annex and 18 May PoE means. Nothing
    corroborates or refutes the North Kivu surge or the Sud-Ubangi journey behaviourally.
15. **Publication lag.** The in-repo Nyman validation preprint puts the median lag between a figure's data date
    and its publication at **two days**, and finds official-trend extrapolation degrades sharply at phase
    transitions (MAPE 27.0 % versus 13.6 % for cases). This outbreak is at a provincial phase transition now.

---

## 6. DRC — regime definitions used

**Reference regime as of 2026-09-12: slow national growth on a divergent provincial base** — **596 confirmed
cases and 300 confirmed deaths in the 7 days to the anchor**; cases **+5.9 % week-over-week (Rt proxy 1.12)**
and **+2.8 %/week over 28 days (Rt proxy 1.06)**; deaths **+13.6 % week-over-week (Rt proxy 1.29)** but
**−1.9 %/week over 28 days (Rt proxy 0.96)**; **Ituri −19.4 % (Rt proxy 0.79, halving 41 days) and North Kivu
+40.2 % (Rt proxy 2.30, doubling 12 days)**. Labels (ḡ = *average* weekly log change of weekly incidence from
the anchor week to the horizon week):

- `continued_trend` — the slow climb persists: **ḡ ∈ (−0.06, +0.11)**, i.e. between about −5.8 % and +11.6 %
  per week. Width 0.17 ≈ 1.2 SD of the weekly noise (SD 0.1386), centred at **+0.025**, a band that contains
  all four measured rates (7-day +0.057, Mon–Sat +0.020, 14-day +0.062, 28-day +0.028).
- `reacceleration` — a substantial upward break: **ḡ ≥ +0.11** (sustained growth ≳ 11.6 %/week, doubling
  ≤ ~42 days), or a discrete step (harmonisation dump; a Haut-Uele / Bas-Uele / Tshopo detection catch-up;
  the Bunia school chains; the Plaine de Savo displacement site; North Kivu generalising along the
  Beni–Butembo–Katwa–Kasindi axis; Sud-Ubangi seeding).
- `plateau` — the **soft downward inflection**: growth is extinguished and the curve rolls over into a shallow
  decline, **ḡ ∈ (−0.12, −0.06]** (about −5.8 % to −11.3 %/week). Also absorbs rise-then-fall-back and
  fall-then-rebound paths that net to a small decline.
- `peak_decline` — a **clear, sustained** post-peak fall: **ḡ ≤ −0.12** (≥ 11.3 %/week, halving ≤ ~41 days),
  with a "clear peak and sustained" shape discount applied (§6.1a).

**Balance of forces.**

*For `reacceleration`* — North Kivu at **+40 %/week for a second week** (Rt proxy 2.30, doubling 11.7 days),
positivity **17.3 % → 24.4 % on identical throughput**, beds **150 %** with 49 % of patients outside CTEs and
none available at Butembo or Katwa, contacts under follow-up +8.2 % in two days, WHO SR17 **+47.4 %** over
21 days and "highest incidence since the start"; the province is now **45.1 %** of national cases, so a further
doubling there alone adds ~270 cases/week nationally. **Four confirmed cases in two Bunia schools with classes
kept open** and **three cases at a 70 000-person displacement site**, both landing at +1/+2. A downward-biased
ascertainment base (14 unswabbed bodies, 40 % swab documentation at points of control) that could catch up.
Haut-Uele's testing step change. The Sud-Ubangi seeding.

*For `continued_trend`* — the arithmetic of the crossover: at Ituri −19 %/week and North Kivu +15–30 %/week the
national average sits at +2 % to +7 %/week, inside the band. Ituri, 48.5 % of the anchor week and 78.0 % of the
cumulative, is falling on flat throughput with falling positivity, corroborated by WHO at −18.3 %; Mongbwalu,
Nizi and Nia-Nia are slowing; nine to ten zones have been case-free for ≥21 days; Ituri bed capacity is
growing (978 → 1 015) with occupancy at 46 %; the ten-week least-squares slope is −0.025/week²; the
confirmed-per-validated-suspect ratio is stable, so no ascertainment shock is visible.

*For `plateau` / `peak_decline`* — North Kivu's surge is being fed by a small base (1 269 cumulative against
Ituri's 5 615) in a set of zones (Katwa, Butembo, Beni, Musienene, Biena, Kyondo, Vuhovi, Manguredjipa) whose
individual counts are in the single and low double digits per day; susceptible depletion and the 2018–20
North Kivu response architecture could bend it inside two generation intervals. The Ervebo frontline campaign
is being prepared for Ituri (vaccinator training completed 12 September). The epidemic will be 5–6 months old
at +4. Against: a decline driven by depletion in a few Ituri foci, with a supercritical province attached,
typically flattens into a long tail rather than accelerating downward — which is why `plateau` exceeds
`peak_decline` at every horizon from +2 onward.

### 6.1 Quantitative sanity check (cases)

Model the cumulative log change of weekly incidence from the anchor week to the horizon week,
G_k ~ N(m_k, s_k²). **Drift:** a blend of the two crossover scenarios in §4.2D (North Kivu decaying slowly →
+0.052/+0.065/+0.072/+0.072 average weekly; North Kivu saturating by +2 → +0.052/+0.039/+0.021/−0.002),
shrunk toward the −0.025/week² long-run decay: **m = +0.05, +0.10, +0.13, +0.14** (cumulative).
**Dispersion:** process variance 0.1386² = 0.0192 per week compounding, plus drift uncertainty **0.080/week**
(raised from 0.075 last week because the provincial divergence is now extreme — one province halving every
41 days, another doubling every 12) — s_k = √(0.0192k + (0.080k)²) = **0.1603, 0.2534, 0.3399, 0.4238**.

Thresholds from §6: `reacceleration` G ≥ +0.11k (+0.11, +0.22, +0.33, +0.44); `continued_trend` lower bound
G > −0.06k (−0.06, −0.12, −0.18, −0.24); `peak_decline` G ≤ −0.12k (−0.12, −0.24, −0.36, −0.48).

| +k | m | s | P(reacc) | P(cont) | P(plateau) | P(peak, raw) |
|---|---|---|---|---|---|---|
| +1 | +0.05 | 0.1603 | 1−Φ(0.374) = 0.354 | 0.646 − 0.246 = 0.400 | 0.246 − 0.145 = 0.102 | Φ(−1.061) = 0.145 |
| +2 | +0.10 | 0.2534 | 1−Φ(0.474) = 0.318 | 0.682 − 0.193 = 0.489 | 0.193 − 0.090 = 0.103 | Φ(−1.342) = 0.090 |
| +3 | +0.13 | 0.3399 | 1−Φ(0.588) = 0.278 | 0.722 − 0.181 = 0.541 | 0.181 − 0.075 = 0.106 | Φ(−1.442) = 0.075 |
| +4 | +0.14 | 0.4238 | 1−Φ(0.708) = 0.240 | 0.761 − 0.185 = 0.576 | 0.185 − 0.072 = 0.113 | Φ(−1.463) = 0.072 |

Two adjustments, both documented:

(a) **"Clear peak and sustained" discount** on `peak_decline` — a low endpoint is necessary but not sufficient
for the shape to read as a decisive sustained decline, and the epidemic falsified one such reading two weeks
ago. Factors 0.70 / 0.78 / 0.85 / 0.90 (rising because more consecutive weeks make the shape unambiguous),
residue to `continued_trend`: peak → **0.101 / 0.070 / 0.064 / 0.065**; cont → 0.443 / 0.509 / 0.552 / 0.583.

(b) **Discrete upward-shock hazard**, taken from `continued_trend`, split ⅔ to `reacceleration` and ⅓ to
`plateau`. Components: harmonisation/compilation dump ~0.02 (flat); Haut-Uele / Bas-Uele / Tshopo detection
catch-up after the 10 September testing step ~0.02 (flat); the confirmed Bunia school chains 0.03 / 0.03 /
0.02 / 0.01; Plaine de Savo displacement-site amplification 0.02 / 0.03 / 0.03 / 0.02; Sud-Ubangi or another
long-distance seeding 0.01 / 0.02 / 0.02 / 0.02. Gross 0.10 / 0.12 / 0.11 / 0.09, **halved to 0.05 / 0.06 /
0.055 / 0.045** to avoid double counting against an already-fat Gaussian upper tail.

| +k | continued_trend | plateau | peak_decline | reacceleration |
|---|---|---|---|---|
| +1 | 0.393 | 0.119 | 0.101 | 0.387 |
| +2 | 0.449 | 0.123 | 0.070 | 0.358 |
| +3 | 0.497 | 0.125 | 0.064 | 0.315 |
| +4 | 0.538 | 0.128 | 0.065 | 0.270 |

Rounded → **DRC cases: 0.39 / 0.12 / 0.10 / 0.39 · 0.45 / 0.12 / 0.07 / 0.36 · 0.50 / 0.13 / 0.06 / 0.31 ·
0.54 / 0.13 / 0.06 / 0.27** (continued_trend / plateau / peak_decline / reacceleration).

**Why `reacceleration` falls across horizons while `continued_trend` rises.** These are endpoint comparisons on
the *average* weekly rate. One further week at ≥ +11.6 % is easy — North Kivu alone delivers it if it merely
repeats. Four consecutive weeks *averaging* ≥ +11.6 % requires North Kivu to keep doubling every ~12 days from
a base that is already 45 % of the national count, i.e. ~1 000 cases/week by +4, while Ituri's decline
continues to be outrun. Conversely, the further out one looks, the more room there is for North Kivu to burn
through its susceptibles and for Ituri's fall to dominate the sum. No monotonicity is forced anywhere;
`plateau` rises slightly and `peak_decline` falls then flattens.

### 6.2 Quantitative sanity check (deaths)

Same structure, built on the §4.3 finding that **deaths behave as a one-week-lagged, ~51 %-scaled copy of the
case curve** (300/586 = 51.2 %; 264/516 = 51.2 %). **Drift:** deaths_k ≈ 0.50 × cases_{k−1} along the central
case path (596 → 628 → 679 → 739) gives cumulative log changes of −0.01 / +0.05 / +0.12 / +0.21 against the
anchor's 300; this is shrunk half-way toward the flat 28-day death rate (−0.019/week) to avoid hard-wiring the
death series to the case central path → **m = 0.00, +0.04, +0.08, +0.11**. **Dispersion:** process SD
0.15/week (deaths are the noisier and more backfilled series), drift uncertainty 0.080/week →
s_k = √(0.0225k + (0.080k)²) = **0.1700, 0.2657, 0.3537, 0.4386**. **Bands are widened to ±0.10 around a
+0.04 centre** (`continued_trend` ḡ ∈ (−0.06, +0.14); `plateau` ḡ ∈ (−0.13, −0.06]; `peak_decline` ḡ ≤ −0.13;
`reacceleration` ḡ ≥ +0.14) precisely because the death series is noisier — a larger move is required before it
counts as a change of regime rather than measurement noise. The centre sits between the 28-day rate
(−0.019/week) and the 14-day rate (+0.055/week).

| +k | m | s | P(reacc) | P(cont) | P(plateau) | P(peak, raw) |
|---|---|---|---|---|---|---|
| +1 | 0.00 | 0.1700 | 1−Φ(0.824) = 0.205 | 0.795 − 0.362 = 0.433 | 0.362 − 0.222 = 0.140 | Φ(−0.765) = 0.222 |
| +2 | +0.04 | 0.2657 | 1−Φ(0.903) = 0.183 | 0.817 − 0.274 = 0.543 | 0.274 − 0.129 = 0.144 | Φ(−1.129) = 0.129 |
| +3 | +0.08 | 0.3537 | 1−Φ(0.961) = 0.168 | 0.832 − 0.231 = 0.601 | 0.231 − 0.092 = 0.139 | Φ(−1.329) = 0.092 |
| +4 | +0.11 | 0.4386 | 1−Φ(1.026) = 0.152 | 0.848 − 0.212 = 0.635 | 0.212 − 0.075 = 0.137 | Φ(−1.436) = 0.075 |

Adjustments: (a) the same shape discount 0.70/0.78/0.85/0.90 with residue to `continued_trend` → peak 0.156 /
0.101 / 0.078 / 0.068; (b) a discrete shock of 0.030/0.035/0.035/0.030 (death reconciliation/backfill — 174
deaths were attached retrospectively in one July week; resolution of the 14 unswabbed bodies and the 40 %
swab-documentation gap; North Kivu's 50–66 % zone CFRs taking a larger share), split ⅔ / ⅓; (c) **`plateau` and
`peak_decline` capped at their case counterparts at every horizon** so that no death component exceeds its case
counterpart (§8 self-check), the excess returned to `continued_trend`.

Rounded → **DRC deaths: 0.55 / 0.12 / 0.10 / 0.23 · 0.60 / 0.12 / 0.07 / 0.21 · 0.62 / 0.13 / 0.06 / 0.19 ·
0.64 / 0.13 / 0.06 / 0.17**.

---

## 7. Uganda — read with arithmetic

**Anchor (2026-07-28):** cumulative **20 confirmed cases, 2 confirmed deaths**, 0 new cases, 0 admissions,
0 active contacts, 821 of 831 listed contacts having completed 21-day follow-up, 18 recoveries, **3 525 persons
tested**. Outbreak declared over by the Ministry of Health on **28 July 2026** and by **WHO on 25 August 2026**
after 42 days without a confirmed case. **WHO SR17 (data as of 6 September) lists Uganda's status as ended**,
no new case or death in the last seven days, totals unchanged at 20 confirmed / 2 confirmed plus 1 probable
case and 1 probable death.

- **Cumulative test positivity:** 20/3 525 = **0.567 %**.
- **Incidence:** 20 cases 15 May – 21 June, then **0 new cases on every one of the 37 days 22 June – 28 July**
  in the case series, and no case reported anywhere in the repository since. r = 0; observed Rt of the local
  chain 0; doubling/halving time undefined.
- **Clock:** **86 days** since the last confirmed case at `forecast_date`; **112 days** at +4.
- **Dashboard caveat.** `dashboard_as_of_date` is still 2026-07-28 and the metadata now reads **"Updated 49 days
  ago"**; `total_persons_tested` has been **frozen at 3 525 for a third consecutive week**. The dashboard
  supplies no fresh negative evidence; **WHO SR17's explicit "no new confirmed case and no new confirmed death
  in the last seven days"** (data to 6 September) and the absence of any Ugandan case in the in-repo daily
  INSP/Africa CDC briefs through 12 September, and in web research accessed 15 September, do.

**Importation pressure (quantified from the repo).**
- `cross_border__poe_passengers__static.csv`: 7 PoEs, **4 357** mean daily passengers into Uganda;
  Kamango/Busunga 1 308; **Mutwanga/Mpondwe 1 047**; Mahagi/Goli 593; Aru/Vurra 566; Ariwara/Odramacaku 448.
- **Border-zone status this week (from `spread_summary.json`):** **Mutwanga active, last confirmed case
  12 September** (it was 31 August at the last run; cumulative 6 cases) — this is the DRC health zone serving
  **Mpondwe, 1 047 passengers/day**, and it sits on the Kasindi corridor immediately downstream of the
  Beni–Butembo–Katwa surge. **Aru active, last case 28 August** (566/day); Ariwara active but quiescent, last
  case 17 August; **Mahagi silent since 27 July**. No *new* border zone was affected in the anchor week.
- **The direction of pressure rose again this week.** North Kivu grew **+40 %** for a second week, now supplies
  **45 %** of national cases, and its three largest contributing zones (Butembo, Katwa, Beni) are all on the
  Mpondwe axis. `effectiveness_summary.json` also records a **symptomatic traveller who crossed into Rwanda and
  then Uganda and re-entered DRC without interception**, i.e. direct evidence that screening leaks.
- **Counter-pressure, new this week:** Uganda's education ministry has imposed **21 days of supervised
  quarantine on pupils arriving from DR Congo**, barring daily border-crossing pupils from Ugandan schools
  while transmission is active, with a written medical certificate required for admission. No compliance data.
  DRC-side points of entry and control screened **180 107 (10 Sep), 269 580 (11 Sep) and 260 928 (12 Sep)**
  travellers at 97.7–98.1 % screening coverage, with a total of 11 alerts notified over those three days.
- **Model hazard.** WHO stochastic SEIRD (Lancet ID, 25 June): 12-week Uganda importation probability
  **94.2 %** → weekly hazard 1 − 0.058^(1/12) = 1 − exp(−0.23728) = **0.211/week**.
- **Empirical hazard.** **0 importations detected in the 82 days (11.714 weeks) 22 June – 12 September.**
  Jeffreys Beta(0.5, 0.5): mean weekly hazard 0.5/(11.714 + 1) = **0.039**; 95 % upper bound
  1 − 0.05^(1/11.714) = 1 − exp(−0.25574) = **0.226**.
- **Central estimate ≈ 0.11/week**, between the empirical 0.039 and the modelled 0.211, weighted toward the
  empirical (twelve zero weeks with screening, two border mobile laboratories at Bwera and Arua, Uganda
  operating laboratory/treatment support at Aru and Kasenyi inside DRC, and now a pupil-quarantine directive)
  but nudged **up** from the prior run's 0.10 because **Mutwanga is now actively transmitting on the Mpondwe
  corridor** and North Kivu has doubled its national share.
- **Exposure window.** The last negative observation is 12 September. Allowing ~4 days from event to
  confirmation and publication, the unobserved-hazard windows to each horizon are **4 / 11 / 18 / 25 days =
  0.571 / 1.571 / 2.571 / 3.571 weeks**: 1 − exp(−0.11 w) = **0.061 / 0.159 / 0.246 / 0.325**.
- **Reporting-visibility / detection discount ≈ 0.60** (covers both non-detection within the horizon and
  reporting lag; a re-introduction after a WHO end-of-outbreak declaration would be highly newsworthy, but the
  dashboard has been frozen for 49 days and the in-repo detection cascade for this virus has run long — the
  Sud-Ubangi case took ~8 weeks from travel to confirmation): → **0.037 / 0.095 / 0.148 / 0.195**, rounded to
  **0.04 / 0.10 / 0.15 / 0.19**.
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
~15 weeks. Uganda's outcome mix is 18 recoveries of 20 cases (CFR 10.0 %) against DRC's 48.3 %. A death-regime
change requires a new case *and* survival of the 1–2-week illness-to-death interval, so
P(death change) ≈ P(case change) × ~0.35–0.40. The floor of 0.01 per component is not zero because of a **live
bookkeeping route**: **WHO SR17 counts Uganda at 21 cases / 3 deaths including 1 probable** while MoH /
Africa CDC count 20 / 2, so a reconciliation could move the reported death count with no transmission at all.

---

## 8. Probabilities and the reasoning per cell

**DRC, cases** — `continued_trend` **0.39 → 0.45 → 0.50 → 0.54**; aggregate change **0.61 → 0.55 → 0.50 →
0.46**. `reacceleration` **0.39 → 0.36 → 0.31 → 0.27** is the largest change component at every horizon and is
**tied with `continued_trend` at +1 (0.39 each)** — the closest this run series has come to an outright
two-way split. It is carried by North Kivu at +40 % for a second week with positivity **17.3 % → 24.4 % on
identical throughput**, beds at 150 % with no capacity at Butembo or Katwa, a 45 % share of national cases and
an Rt proxy of 2.30; by **confirmed in-school transmission in Bunia** and **three cases at a 70 000-person
displacement site**; by Haut-Uele's testing step change; and by an ascertainment base still biased downward
(14 unswabbed bodies; 40 % swab documentation at points of control). It decays across horizons because a
*four-week average* of ≥ +11.6 % requires North Kivu to keep doubling every ~12 days from a base that is
already nearly half the national count. `continued_trend` — the slow climb persists — is modal from +2 onward
and rises across horizons because averaging over more weeks damps single-week noise and because Ituri, 78 % of
the cumulative, is falling at −19 %/week on flat throughput with falling positivity, corroborated by WHO's
−18.3 %. `plateau` **0.12 → 0.12 → 0.13 → 0.13** is nearly flat: a soft roll-over into a shallow decline needs
North Kivu to exhaust itself while Ituri keeps falling, and becomes only marginally more available with time.
`peak_decline` **0.10 → 0.07 → 0.06 → 0.06** stays low: a clear, sustained ≥ 11 %/week national fall requires
reversing two consecutive rising weeks *and* extinguishing a province doubling every twelve days.

**DRC, deaths** — `continued_trend` **0.55 → 0.60 → 0.62 → 0.64**; aggregate change **0.45 → 0.40 → 0.38 →
0.36**, below the case figures at every horizon (0.45 ≤ 0.61; 0.40 ≤ 0.55; 0.38 ≤ 0.50; 0.36 ≤ 0.46) and with
every component also ≤ its case counterpart. `continued_trend` is *higher* than on the case side for two
reasons: the death series is noisier (process SD 0.15 vs 0.139) so the bands are wider, and the death curve is
now behaving as a clean one-week-lagged 51 %-scaled copy of the case curve, so its near-term path is largely
*already determined* by case weeks that have happened. `reacceleration` **0.23 → 0.21 → 0.19 → 0.17** is
carried by the lagged case rise, by the **+46 % intra-CTE component** on a rapidly growing admitted cohort
(923 patients in isolation/CTEs on 12 September against 770 on 2 September), by North Kivu's 50–66 % zone CFRs
taking a growing share, and by the demonstrated habit of attaching earlier deaths retrospectively (174 in one
July week). `peak_decline` **0.10 → 0.07 → 0.06 → 0.06** and `plateau` **0.12 → 0.12 → 0.13 → 0.13** are both
capped at their case counterparts: with deaths tracking cases at a one-week lag, the death series can no longer
fall independently of cases, and cases are not falling.

**Uganda, cases** — `continued_trend` **0.96 → 0.90 → 0.85 → 0.81**; aggregate change **0.04 → 0.10 → 0.15 →
0.19**, tracking a ~0.11/week re-introduction hazard over unobserved windows of 0.57/1.57/2.57/3.57 weeks,
discounted 0.60 for detection and reporting visibility. Within it, `plateau` (a single contained
re-introduction) 0.02 → 0.09 and `reacceleration` (sustained renewed transmission) 0.01 → 0.08, the mix
shifting toward `reacceleration` at the far horizons because a chain seeded early has time to declare itself;
`peak_decline` 0.01 → 0.02. The weekly hazard is raised from 0.10 to **0.11** because **Mutwanga — the DRC
health zone at the Mpondwe crossing, 1 047 passengers/day — is now actively transmitting with its most recent
case on 12 September**, because North Kivu doubled its share of national cases with Butembo, Katwa and Beni in
"strong resurgence" on that same axis, and because the Sud-Ubangi case documents a symptomatic traveller
crossing Uganda undetected; the offsets are a twelfth consecutive zero week, WHO SR17 re-affirming the ended
status on 6 September, Uganda's new 21-day pupil-quarantine directive, and the absence of any *new* border
zone. These are *reported*-curve probabilities: the MoH dashboard's as-of date has not moved for 49 days and
its testing counter is frozen, so an unreported re-introduction is a live possibility this forecast
deliberately does not score.

**Uganda, deaths** — `continued_trend` **0.97 → 0.96 → 0.94 → 0.93**; aggregate change **0.03 → 0.04 → 0.06 →
0.07**, always at or below the case values (0.03 ≤ 0.04; 0.04 ≤ 0.10; 0.06 ≤ 0.15; 0.07 ≤ 0.19), reflecting
Uganda's 10 % CFR plus the **WHO-SR17 21-cases/3-deaths versus MoH 20/2** bookkeeping route.

Nothing is set at 0.00 or 1.00.

**Change versus the 2026-09-08 prior, and why.** The prior run put DRC case `any_substantial_change` at
0.46–0.60 with `reacceleration` 0.23–0.37 and `peak_decline` 0.07–0.11. Five facts drive this revision:
(i) **the rise persisted for a second week** — 596 confirmed cases in the 7 days to 12 September against 563
and 527, and the Sunday-aligned week to 6 September came in at **586**, *above* last week's 563–580
projection, with **exactly zero retrospective additions** and WHO SR17 reproducing it to the unit;
(ii) **the provincial structure inverted** — Ituri went from flat (−2.2 %) to clearly falling (**−19.4 %**,
Rt proxy 0.79, WHO −18.3 %) while North Kivu grew **+40 %** for a second week (Rt proxy 2.30) and overtook
Ituri on three individual days; the national question is now an explicit crossover;
(iii) **the discriminators are cleaner than at any previous run** — both provinces' positivity moved sharply in
opposite directions on **throughput identical to within 0.3 %**, which is as close to a controlled comparison
as this data allows;
(iv) **deaths turned up +13.6 % but for a benign-to-read reason** — the **intra-CTE** component rose 46 % on a
20 % larger admitted cohort while community deaths were flat, and the death series is now a clean one-week
lagged copy of cases, so it confirms rather than complicates the case read;
(v) **two dated upward shocks materialised and one new one appeared** — in-school transmission confirmed in
Bunia (11 Sep), three cases at the 70 000-person Plaine de Savo site (13 Sep), and a seventh province via a
single long-distance imported case (10 Sep).
Consequently `reacceleration` rises from 0.23–0.37 to **0.27–0.39** and is now tied with `continued_trend` at
+1; `peak_decline` is essentially unchanged at **0.06–0.10**; `plateau` is flattened to 0.12–0.13; the death
side gains `continued_trend` mass (0.50–0.62 → **0.55–0.64**) because the lag structure is now tight; and
Uganda's weekly hazard is raised from 0.10 to **0.11**.

---

## 9. Leading indicators to watch before the next run

1. **The week to 20 September on the 7-day cumulative.** 651 → 569 → 527 → 563 → **596**. A week ≥ ~665 would
   establish `reacceleration`; ~560–660 would confirm `continued_trend`; ~530–560 would say `plateau`;
   ≤ ~530 would reinstate `peak_decline`. Read the **Sunday-aligned** week to 13 September first: it should
   land at 573–596 against 586, i.e. flat; a value **above 620** would mean the Mon–Sat +2.0 % understated the
   week.
2. **North Kivu, first and foremost.** 100 → 164 → **230** cases/week (Mon–Sat); positivity 17.3 % → **24.4 %**
   on 146 samples/day; beds 220 at **150 %** with 49 % of patients outside CTEs and none available at Butembo
   or Katwa; cumulative **1 269**. Watch (a) whether positivity holds near 24 % **and** whether throughput
   finally rises above ~150/day — a rising denominator with held positivity would confirm the surge is larger
   than reported; (b) Katwa, Butembo, Beni, Musienene, Biena, Kyondo, Vuhovi and Manguredjipa zone counts;
   (c) whether decontamination rings rise above 65 % and the unpaid teams in Katwa/Biena/Masereka/Kyondo are
   activated.
3. **Ituri's decline.** 317 → 310 → **250** cases per Mon–Sat week; positivity **17.0 % → 14.1 %** on 306
   samples/day; beds 1 015 at 46.9 %. Two further weeks below ~210 would deliver a national `plateau` or
   `peak_decline` regardless of North Kivu; a rebound above ~300 — plausible given the Bunia school chains and
   the Savo displacement site — would make `reacceleration` modal outright.
4. **The Bunia school chains and Plaine de Savo.** Four pupils in two Bunia schools (one death) with classes
   kept open; three cases at a 70 000-person site with too few handwashing containers. Both are Ituri
   amplification settings with generation-time-plus-reporting effects landing at **+1/+2**.
5. **Sud-Ubangi.** 38 contacts quarantined around a single imported case; >300 vaccine doses deployed. Any
   secondary case in Bulu/Gbulu converts a headline geographic extension into a genuine new focus, and would
   also be the clearest possible falsification of the "under control" claim.
6. **The swab and burial cascade.** 14 bodies unswabbed at Fataki and Mandima (10 Sep); 40 % swab
   documentation at Ituri points of control (12 Sep); resistances at Bambu, Komanda, Nizi, Mambasa, Rwampara.
   If this worsens, both reported metrics understate; if it is resolved, expect a mechanical jump that must
   **not** be read as transmission.
7. **The confirmed-per-validated-suspect ratio.** 25.0 % (16–22 Aug) → 20.2 % → 22.3 % → **21.7 %**. Stable.
   A move outside ~19–25 % on a stable alert flow is the cleanest signal that the case definition or the
   detection effort, rather than transmission, has changed.
8. **Haut-Uele's testing volume.** 236 samples on 10 September against 19–37/day before. If sustained, expect a
   detection catch-up in a province the hierarchical-Bayesian preprint put at Rt 1.79.
9. **Any retrospective reconciliation.** Read WHO SR18 (data as of 13 September) and Africa CDC's briefs for a
   "retrospective data reconciliation" figure **before** computing any week-over-week ratio. The last four
   weeks each carried 0.
10. **Ervebo reaching the epicentre.** Vaccinator and sensitiser training in Ituri completed 12 September with
    a frontline campaign planned; 2 153 vaccinated in Tshopo at 11 September of 11 703 targeted (~4 % of the
    50 000 frontline doses). First doses administered in Ituri or North Kivu would be the first genuine
    downward force in the window — though efficacy against Bundibugyo remains unproven.
11. **Uganda**: any new confirmed case; whether the MoH dashboard's as-of date or its testing counter resumes
    moving (frozen at 28 July / 3 525 for 49 days); and any alert at **Mutwanga/Mpondwe** (DRC side active to
    12 September), Kamango/Busunga, Aru/Vurra, Mahagi/Goli or Ariwara/Odramacaku; plus any reported enforcement
    data on the 21-day pupil quarantine.

## 10. Key uncertainties

- **The whole forecast reduces to a two-province race.** Ituri is halving every ~41 days and North Kivu is
  doubling every ~12 days; the national regime at each horizon is the sum. Small errors in either provincial
  rate move the national average by several percent per week. I price this with an inflated drift uncertainty
  (0.080/week) rather than pretending to resolve it.
- **North Kivu's +40 % is 66 additional cases over six days on a 1 269-case cumulative.** It is corroborated by
  positivity on an identical denominator, by bed saturation, and by WHO's independent 21-day +47.4 %, but it is
  a small-denominator signal that could burn out inside one or two generation intervals.
- **Authoritative sources disagree about the direction of the epidemic.** The Congolese government declared it
  "under control" with the peak passed in mid-August; WHO was reported in the same three days as saying it
  "remains out of control". Both are partly supported by the numbers. I score the reported curve and flag the
  conflict rather than adjudicating it.
- **Ascertainment is deteriorating in Ituri's death pipeline and is biased downward.** 68 % of confirmed deaths
  are community post-mortem confirmations; 14 bodies unswabbed; 40 % swab documentation at points of control;
  the IHR EC puts the true epidemic at **3–4×** reported. A fall or rise in *reported* cases is a movement in
  an unknown fraction of an unknown total.
- **No in-repo institutional source has yet assessed the last six days.** WHO SR17 stops at 6 September and the
  IHR EC assessment at 12 August. The strongest same-period corroboration for 7–12 September is INSP's own
  daily bulletins plus news reporting graded medium confidence.
- **The death series is now tightly coupled to cases at a one-week lag**, which makes it a good confirmatory
  signal but a poor *independent* one; its week boundaries remain soft in both directions and 174 deaths were
  once attached retrospectively in a single week.
- **Sub-national Rt is heterogeneous** — Ituri 0.91, North Kivu 1.23, Haut-Uele 1.79, Katwa 1.39, Mongbwalu
  0.36 for the week of 6 August in the in-repo hierarchical-Bayesian preprint — so a slowly growing national
  curve can and does sit on top of both supercritical and sub-critical zones.
- **My +4 horizon exceeds the defensible range identified in-repo.** The 30 July forecast-evaluation preprint
  concludes 21 days, not 28, is the longest routine operational horizon supportable by this outbreak's history;
  the Nyman validation preprint separately shows official-trend extrapolation degrading sharply at phase
  transitions, which is where this outbreak now sits.
- **The `continued_trend` / `plateau` / `peak_decline` / `reacceleration` boundaries are judgement-laden.** They
  were re-specified in each of the last two runs as the reference regime moved; this week they move only
  slightly (the `continued_trend` upper bound from +0.10 to +0.11, the centre from +0.02 to +0.025), because
  the four measurement windows now agree in sign for the first time since mid-August. Readers who prefer an
  "is the epidemic still expanding?" convention should read `continued_trend` as "slow growth persists".
- **Uganda's importation hazard is bracketed only loosely** (0.039/week empirical vs 0.211/week modelled, a
  factor of 5.4), its post-declaration surveillance intensity is undocumented, its dashboard has been frozen
  for 49 days, and the Sud-Ubangi case shows the detection cascade can run to eight weeks — so the gap between
  "a re-introduction occurs" and "a re-introduction appears in the reported series" is wide and only crudely
  priced (a 0.60 factor).
- **No mobility data covers the forecast window.** Newest layers: April 2026 relocations, 24 May short-trip
  annex, 18 May PoE means (manifest checked 27 July). Nothing covers August, September, the school reopening or
  the Mpondwe corridor under the North Kivu surge.
- **Recoveries and isolation load are unusable for 11–12 September** (parse failure and blanks, §1 notes 2–3),
  so two secondary indicators were dropped from this week's read.
- The anchor is **3 days stale for the DRC** and **49 days stale for Uganda** relative to `forecast_date`.

## 11. Self-check

- `continued_trend + any_substantial_change = 1` at all 16 (country, metric, horizon) cells. Verified exactly:
  DRC cases 0.39+0.61, 0.45+0.55, 0.50+0.50, 0.54+0.46; DRC deaths 0.55+0.45, 0.60+0.40, 0.62+0.38, 0.64+0.36;
  Uganda cases 0.96+0.04, 0.90+0.10, 0.85+0.15, 0.81+0.19; Uganda deaths 0.97+0.03, 0.96+0.04, 0.94+0.06,
  0.93+0.07.
- `any_substantial_change = plateau + peak_decline + reacceleration` at all 16 cells. Verified exactly:
  DRC cases 0.12+0.10+0.39=0.61, 0.12+0.07+0.36=0.55, 0.13+0.06+0.31=0.50, 0.13+0.06+0.27=0.46;
  DRC deaths 0.12+0.10+0.23=0.45, 0.12+0.07+0.21=0.40, 0.13+0.06+0.19=0.38, 0.13+0.06+0.17=0.36;
  Uganda cases 0.02+0.01+0.01=0.04, 0.06+0.01+0.03=0.10, 0.08+0.02+0.05=0.15, 0.09+0.02+0.08=0.19;
  Uganda deaths 0.01+0.01+0.01=0.03, 0.02+0.01+0.01=0.04, 0.03+0.01+0.02=0.06, 0.03+0.01+0.03=0.07.
- All probabilities in [0, 1], two decimals, none equal to 0.00 or 1.00.
- Death regime-change ≤ case regime-change at every horizon: DRC 0.45 ≤ 0.61, 0.40 ≤ 0.55, 0.38 ≤ 0.50,
  0.36 ≤ 0.46; Uganda 0.03 ≤ 0.04, 0.04 ≤ 0.10, 0.06 ≤ 0.15, 0.07 ≤ 0.19. **Each component is also ≤ its case
  counterpart at every horizon** (DRC `plateau` and `peak_decline` were explicitly capped for this reason,
  §6.2c).
- 40 rows per country, 80 data rows plus header; header matches the required schema exactly.
- No monotonicity forced: DRC case `reacceleration` falls (0.39, 0.36, 0.31, 0.27) while `continued_trend`
  rises (0.39, 0.45, 0.50, 0.54), `plateau` is flat-to-rising (0.12, 0.12, 0.13, 0.13) and `peak_decline` falls
  then flattens (0.10, 0.07, 0.06, 0.06); Uganda death `peak_decline` is flat at 0.01 throughout.
- Each cell is an endpoint comparison of the regime at `horizon_date` against the anchor trajectory, not a
  cumulative "emerged by +k".
- Every figure traces to a file listed in §1; all arithmetic is shown in §4, §6.1, §6.2 and §7. The daily
  cumulative differences were checked to the unit against the INSP narrative for every day 2026-09-05 →
  2026-09-12, and the cumulative totals were reconciled against **WHO SR17 (6 686 / 3 226 at 6 September, and
  its stated deltas of 586 cases / 276 deaths versus SR16)**.
