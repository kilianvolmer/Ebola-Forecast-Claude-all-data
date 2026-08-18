# Turning-point / regime-change forecast — 2026 Bundibugyo (BDBV) outbreak, DRC (+ Uganda, closed)

**forecast_date:** 2026-08-18 (from run context; no clock available)
**Output:** `forecasts/turning_points/2026-08-18.csv` (80 data rows = 2 countries x 2 metrics x 5 events x 4 horizons)
**Prior companions:** `reasoning/2026-08-11_turning-point-forecast.md` (newest, used as prior),
`reasoning/2026-08-04_…`, `reasoning/2026-07-28_…` — read and compared against, **not** copied.
Every number below was re-derived from the refreshed repository data. **The central read has changed
materially and in the opposite direction from the prior run** (see §8): the three-week plateau the
11 August run identified has broken **upward**.

This file forecasts **the probability that the shape of the reported curve changes** — a regime
classification (`continued_trend` / `plateau` / `peak_decline` / `reacceleration`) at four point-in-time
snapshots. It is **not** a forecast of case or death counts, of spillover, or of under-ascertainment.

---

## 1. Sources actually read in this repository

| Source | Path | What was taken from it |
|---|---|---|
| INSP daily national series (DRC) | `data/processed/DRC_numerical_data_daily.csv` | cumulative confirmed cases / deaths / recoveries and isolation load to the row labelled **2026-08-15 (4 945 / 2 325 / 1 040)**; the corrupt 2026-08-06 row; the column-swapped 2026-08-12/13/14 rows |
| INSP series provenance | `data/processed/DRC_numerical_data_daily_metadata.json` | GitHub series `latest_date` **2026-08-11** / `latest_value` 4 566 (cases), 2 128 (deaths), 918 (recoveries), 570 (isolation); `insp_fallback` for **SitRep N°093 (15-08-2026)** = 4 945 / 2 325 / 1 040; `insp_gap_fallbacks` for **N°090 (12-08)**, **N°091 (13-08)**, **N°092 (14-08)** — each with deaths and recoveries transposed — and the corrupt 2026-08-06 record |
| Spread summaries (INSP / WHO-AFRO / Africa CDC) | `data/spread-summaries/spread_summary.json` | the **authoritative daily national narrative to reporting day 2026-08-15** (SitRep N°080–N°093, Africa CDC briefs No. 77–85), with daily new cases, daily deaths and the provincial split; `report_history` mapping sitrep filenames to reporting days; Uganda country record `status: "ended"` through Africa CDC brief No. 83 (8 Aug) |
| Uganda MoH dashboard case series | `data/processed/uganda/numerical_data_uganda_cases.csv` | daily new / cumulative confirmed cases 2026-05-15 → **2026-07-28**; zero every day from 2026-06-22 |
| Uganda MoH dashboard snapshot | `data/processed/uganda/numerical_data_uganda_numerical_values.csv` | two rows (2026-07-21, 2026-07-28) **identical in all 16 fields**: 20 cases, 2 deaths, 0 admissions, 0 active contacts, 18 recoveries, 821/831 contacts completed, 2 482 tested, 5 465 travellers screened |
| Uganda metadata | `data/processed/uganda/numerical_data_uganda_metadata.json` | `dashboard_as_of_date` 2026-07-28, **"Updated 21 days ago"**, `case_series_end` 2026-07-28, 66 rows |
| NPI summaries | `data/npi-summaries/npi_summary.json` | daily alerts recorded / verified / validated-as-suspected **to 15 August**; contact follow-up numerator and denominator **to 15 August**; provincial follow-up performance; Africa CDC's contact-elicitation caveat of 10 August |
| Pharma summaries | `data/pharma-summaries/pharma_summary.json` | inauguration of the **CTE Mongbwalu on 14 August taking Ituri installed capacity to 991 beds (497 confirmed / 494 suspected)**; saturation of the CTE Rwankole (12 Aug), the CT Kigonze (12, 13, 15 Aug) and the CT Nia-Nia (10 Aug); Simisimi (Tshopo) CTE under construction (15 Aug); 250 blood units to Ituri (14 Aug) |
| Context summaries | `data/context-summaries/context_summary.json` | Red Cross suspension paralysing decontamination/SDB in Wamba (11 Aug, lifted 12 Aug); Haut-Uele PPE/hygiene-kit stockouts and fuel alert (11, 14, 15 Aug); **Bas-Uele transmitting no alert data at all from its first case**; Haut-Uele IPC scorecards 29–68 %; non-payment of police at Katwa/Kitatumba CTEs (12–15 Aug); growing insecurity at Baego (Bafwasende, Tshopo, 15 Aug); "infected tablets" rumour in Katwa (15 Aug); Tshopo stockouts and 178 uncovered motorcycles (15 Aug) |
| Web research — effectiveness | `data/web_research/effectiveness_summary.json` | **mid-August responder-pay strike: Kasenyi CTE suspended from 12 Aug, Nizi CTE from 13 Aug, Nizi "closed temporarily" after >3 months without pay (Radio Okapi 14 Aug; AP/ABC 15 Aug)**; contact-tracing coverage series; WHO warning (via Outlook India 14 Aug) that "transmission is occurring faster than case detection and isolation" |
| Web research — acceptance | `data/web_research/acceptance_summary.json` | North Kivu resistance now **near-daily in Butembo** (REHDO via Radio Okapi 12 Aug: four health facilities burned, seven arson attempts prevented); bodies handled in Kyaghala/Mizebere (Reporter.cd 11 Aug); Bishop of Butembo-Beni public appeal (Radio Okapi 16 Aug) |
| Web research — other findings | `data/web_research/other_findings_summary.json` | **AP/ABC/NBC 17 August citing WHO for "a record weekly total of 579 cases and 304 deaths in the previous week"**; the persistent WHO-vs-government figure divergence; contact-tracing denominator dispute (60–70 % vs >80 % of cases outside monitored contacts; Haut-Uele 58 % coverage) |
| Web research — flexible | `data/web_research/flexible_summary.json` | WHO **DON615 (14 Aug)**: second IHR Emergency Committee meeting scheduled **18 August 2026** with an updated Rapid Risk Assessment; PARTNERS has enrolled **>100 confirmed cases** across three Ituri facilities; WHO TAG recommendation of 7 Aug to move **Ervebo into a Phase 3 ring trial**; Africa CDC 10 Aug financing (US$450 M mobilised, US$242 M US, up to US$50 M Gavi) and the presidential six-point framework, repeated 17 Aug; **medRxiv 12 Aug** early-phase r = 0.1261/day, Td 5.50 d, onset 19 April; **medRxiv 12 Aug** spatial hazard model (Rethy highest-hazard unaffected zone); **Preprints.org 13 Aug** health-zone recurrence after 21 quiet days = 58.8 %; ECDC WCDTR week 33 (14 Aug); the 30 July forecast-evaluation preprint (21 days the longest defensible horizon); WHO stochastic SEIRD 12-week Uganda importation probability 94.2 % |
| Mobility mirror description | `data/raw/bdbv2026_mobility_data/README_bdbv2026_mobility_data.md` | manifest `checked_at` **2026-07-27**; **no mobility layer covers 2026-07/08** (newest are April 2026 Flowminder relocations, the 24 May short-trip annex and 18 May PoE means) |
| Cross-border PoE volumes | `.../cross-border-movements/processed/cross_border__poe_passengers__static.csv` (full content quoted in the README above) | 7 PoEs, **4 357** mean daily passengers into Uganda |

**Reconciliation rule applied.** Cadences are never mixed. WHO's weekly "as of Sunday" figure and INSP's daily
cumulative are identical where they overlap: 2026-07-26 (3 262 / 1 437), 2026-08-02 (3 802 / 1 707), and now
2026-08-09, where WHO's weekly increment reported by AP on 17 August (**579 cases / 304 deaths**) reproduces the
INSP daily cumulative exactly (4 381 − 3 802 = 579; 2 011 − 1 707 = 304). Africa CDC is used only for
corroboration; briefs No. 83–85 reproduce INSP's national totals to the unit. Al Jazeera / ministry-of-
communication figures are not used where WHO/INSP covers the same date; the divergence is logged as a confounder.

**Three data-integrity decisions, all documented.**

1. **The row labelled 2026-08-08 carries reporting-day-7-August values.** 4 209 / 1 916 / 828 are exactly the
   figures INSP SitRep N°085 publishes for reporting day **7 August** and Africa CDC brief No. 82 for
   reporting date 7 August. The reporting-day-**8**-August values (**4 294 / 1 960**, INSP SitRep N°086 /
   Africa CDC brief No. 83) are **absent from the CSV altogether**. I use the narrative series, so 8 August
   is restored.
2. **From 2026-08-09 the CSV date labels match the INSP reporting days exactly** — 4 381 (9 Aug, N°087),
   4 449 (10 Aug, N°088), 4 566 (11 Aug, N°089), 4 665 (12 Aug, N°090), 4 727 (13 Aug, N°091),
   4 843 (14 Aug, N°092), 4 945 (15 Aug, N°093) — each verified against the SitRep narrative in
   `spread_summary.json`. **`anchor_date` = 2026-08-15**, the newest reliable reporting day.
3. **The 2026-08-12/13/14 rows have deaths and recoveries transposed.** The values 2 184 / 2 214 / 2 272 sit
   in `national_cumulative_recovered_cases` but are the **confirmed-death** cumulatives of SitRep N°090/091/092;
   the `national_cumulative_confirmed_deaths` column instead holds 634 / 749 / 777, which are neither deaths
   (the series runs 2 128 → 2 325) nor recoveries (918 → 1 040) and are most plausibly the isolation load
   (Africa CDC put it at 722 on 8 August; the CSV's own isolation column reads 704, 716, 570 on 9–11 August).
   The same transposition is present in `insp_gap_fallbacks`. **I take deaths from the narrative series and do
   not use the 634 / 749 / 777 values at all.** The 2026-08-06 row (5 / 53 / 3 / 4 / 2) remains corrupt and is
   excluded; the authoritative figures for 6 August are 4 120 / 1 887.

---

## 2. Countries included / excluded

**Included — DRC (active).** Last confirmed cases notified **2026-08-15** (101 new: Ituri 89, North Kivu 8,
Haut-Uele 3, Tshopo 1). **55 of 151** health zones and 246 of 3 104 health areas across **six** provinces
(Ituri 28/36, North Kivu 12/34, Haut-Uele 6/13, Tshopo 7/23, South Kivu 1/34, **Bas-Uele 1/11**). Outbreak not
closed. Geographic extension resumed inside the anchor window: 53 zones / 5 provinces on 7 August →
54 zones / **6 provinces** on 12 August (Buta, Bas-Uele) → 55 zones on 13 August (Tshopo health zone).

**Included but FLAGGED — Uganda (formally closed 2026-07-28; closure fully consolidated).**
`spread_summary.json` records Uganda as `status: "ended"`; Africa CDC briefs No. 71 and No. 74–83 (reporting
dates 27 July → **8 August**) each state that the Ministry of Health declared the outbreak over on 28 July 2026
and that its 20 cases / 2 deaths / 18 recoveries are retained only as historical continental totals, excluded
from DRC operational indicators. WHO SitRep 12 records Kampala's date of last case as 21 June with the full
**42 days elapsed**.

Under my own inclusion rule ("active/ongoing transmission, **not formally closed**") Uganda fails and would be
dropped. I keep it in the CSV, **explicitly flagged**, because (a) the launching task names Uganda; (b) WHO
continues to assess Uganda as at **high risk of reintroduction** along cross-border corridors, and Africa CDC
repeats in every brief that preparedness must be maintained around Mahagi, Aru and Ariwara; (c) comparability
with the three prior runs; (d) a re-introduction watch is more informative than silence.
**Consumers who require the strict "not formally closed" definition should drop the 40 Uganda rows.** For
Uganda the only meaningful regime change is a re-introduction.

**Excluded.**
- **France** — single imported case (physician, confirmed 24 June, recovered, discharged 4 July), no secondary
  transmission. Excluded as a single imported/recovered case.
- **Germany** — imported cases only: a US healthcare worker transferred 18 May (recovered, discharged from
  Charité 6 June) and a second US humanitarian worker medevaced 13 July (ECDC WCDTR week 33, 14 Aug). No local
  chain. Excluded.
- **Czechia, United Kingdom, United Arab Emirates** — a transferred contact, a precautionary asymptomatic
  evacuation and a travel-history alert with no cases respectively (ECDC WCDTR week 33). Excluded.
- **Kenya, South Sudan, Rwanda, Burundi, CAR** — preparedness / modelled-importation only, no cases. Excluded.
- **EU/EEA** — ECDC (WCDTR week 33, 14 August) still assesses risk to people in the EU/EEA as very low.
- **South Kivu and Bas-Uele are provinces, not countries.** South Kivu has had no confirmed case since
  26 May and no active contact at 15 August; Bas-Uele was newly affected on 12 August. Provincial status does
  not change country inclusion.

---

## 3. Framing

- **Reporting week-ending = Sunday**, verified against the newest situation-report dates: WHO's weekly external
  situation report **12** carries data as of **2026-08-02 (Sunday)**, report 11 as of 26 July, predecessors as
  of 19 July, 12 July, 5 July, 28 June — all Sundays; and the WHO weekly increment quoted by AP on 17 August
  (579 / 304) is exactly the Sunday week to **2026-08-09**. INSP publishes daily (SitRep N°093 for reporting
  day 15 August).
- 2026-08-18 is a **Tuesday** (2026-01-01 was a Thursday; 18 August is day 230; (230−1) mod 7 = 5;
  Thursday + 5 = Tuesday). 2026-08-16 (Sunday) has therefore already passed. **Horizons** — the next four
  Sunday week-endings on/after forecast_date: **+1 = 2026-08-23, +2 = 2026-08-30, +3 = 2026-09-06,
  +4 = 2026-09-13.**
- **Anchors.**
  - **DRC:** `anchor_date` **2026-08-15**, cumulative **4 945 confirmed cases / 2 325 confirmed deaths**
    (INSP SitRep N°093; 1 040 recoveries; crude CFR 47.0 %). `days_from_anchor` = **8 / 15 / 22 / 29**.
  - **Uganda:** `anchor_date` **2026-07-28**, cumulative **20 confirmed cases / 2 confirmed deaths**, 0 new
    cases, 0 admissions, 0 active contacts, 18 recoveries, 2 482 tested (MoH dashboard as-of date; the
    dashboard has not moved for 21 days). `days_from_anchor` = **26 / 33 / 40 / 47**.
- Each horizon is a **snapshot**: the regime at `horizon_date` versus the anchor trajectory, not a cumulative
  "emerged by +k". Probabilities are therefore **not** forced monotone across +1→+4.

---

## 4. DRC — growth read with arithmetic

### 4.1 The daily series reconciles, so the newest two weeks can be measured cleanly

Daily new confirmations from the INSP narrative (`spread_summary.json`), reporting days 9–15 August:
87 + 68 + 118 + 100 + 62 + 116 + 101 = **652**. Cumulative check: 4 945 − 4 294 = **651**. The one-unit gap is
the footnote in SitRep N°093 recording a Makiso-Kisangani (Tshopo) case of 14 August omitted from N°092 — so
the cumulative rises by 102 while 101 new cases are reported. **No harmonisation dump is present in the
window**, unlike 22 July (+369 in one day) or the week to 26 July (272 of 839 cases and 174 of 470 deaths
identified by WHO as retrospective reconciliation).

Deaths, same seven days: 2 325 − 1 960 = **365**; the day-level components published (53 on 12 Aug, 30 on
13 Aug, 58 on 14 Aug, 33+20 = 53 on 15 Aug) reconcile to the cumulative moves within ±3 units.

### 4.2 Cases — the three-week plateau has broken upward

**A. Complete, aligned 7-day windows on the reporting-day cumulative (no inferred days).**

| 7-day window | Cumulative at end | New in window | Cases/day |
|---|---|---|---|
| 26 Jul – 1 Aug | 3 748 (1 Aug) − 3 200 (25 Jul) | **548** | 78.3 |
| 2 – 8 Aug | 4 294 (8 Aug) − 3 748 | **546** | 78.0 |
| **9 – 15 Aug** | **4 945 (15 Aug) − 4 294** | **651** | **93.0** |

- Week-on-week ratio: 546/548 = **0.996** then 651/546 = **1.192 (+19.2 %)**.
- r = ln(1.192)/7 = 0.17590/7 = **+0.02513/day**; **Rt proxy (Tg ≈ 14 d) = exp(0.3518) = 1.42**;
  **doubling time = ln2/0.02513 = 27.6 days**.
- Two-week: 651/548 = 1.188 over 14 d → r = 0.17229/14 = **+0.01231/day**, Rt proxy = **1.19**, Td = 56.3 d.

**B. Sunday-aligned weekly incidence (current-notification basis; the 272-case batch stripped from the week
to 26 July, the only week for which the repo quantifies it).**

| Week ending | Cumulative | New in week | Ratio | Cases/day |
|---|---|---|---|---|
| 2026-06-28 | 1 307 (WHO) | 259 | — | 37.0 |
| 2026-07-05 | 1 624 | 317 | 1.224 | 45.3 |
| 2026-07-12 | 1 963 | 339 | 1.069 | 48.4 |
| 2026-07-19 | 2 423 | 460 | 1.357 | 65.7 |
| 2026-07-26 | 3 262 | **567** (839 raw) | 1.233 | 81.0 |
| 2026-08-02 | 3 802 | 540 | 0.952 | 77.1 |
| **2026-08-09** | **4 381** | **579** — *WHO's "record weekly total"* | **1.072** | **82.7** |
| 2026-08-16 (partial, 10–15 Aug, 6 d) | 4 945 @ 15 Aug | **564 in 6 d** | — | **94.0** |

- Four-week sequence of daily means: **81.0 → 77.1 → 82.7 → 94.0**. Fitting a line to the four log rates
  (4.3944, 4.3452, 4.4152, 4.5433 against weeks 0–3) gives slope Σ(x−x̄)(y−ȳ)/Σ(x−x̄)² = 0.25835/5.0 =
  **+0.0517/week** → r = **+0.00738/day**, **Rt proxy = exp(0.1033) = 1.11**, Td = 93.9 d. The *last* week
  alone gives 94.0/82.7 = 1.136 → r = **+0.01829/day**, **Rt proxy = 1.29**, Td = 37.9 d.
- The prior run's finding — "flat for three weeks at ~80 cases/day, Rt proxy 1.01, doubling time effectively
  infinite" — is **falsified by the data that has arrived since**. 11 August recorded **118 confirmations, the
  highest single day of the outbreak** (INSP SitRep N°089, stated as such).
- Weekly log ratios for the last seven weeks: +0.202, +0.067, +0.305, +0.209, −0.049, +0.070, +0.128.
  Mean **+0.1332/week**, SD **0.1167/week**. A trend line through those seven ratios has slope
  −0.5712/28 = **−0.0204/week²** — i.e. the *growth rate* is still decaying by ~2 pp per week, but from a
  clearly positive level, and the last two observations are both above zero.
- Cross-checks in the repo: WHO log-linear fit 12 July 2.3 %/day (Rt 1.38); Cori Rt on Richardson–Lucy
  reconstructed onsets 1.28 on 7 July; **medRxiv 12 August back-calculating the early phase at r = 0.1261/day,
  Td 5.50 d** (that is the April–May phase, ~5× the current rate — the epidemic has decelerated a great deal
  since, but has not turned).

**C. Provincial decomposition — the acceleration is broad-based, not one province.**

| Province | 2–8 Aug (new cases) | 9–15 Aug | Change |
|---|---|---|---|
| Ituri | 39+58+85+~61+42+73+68 = **426** (60.9/d) | 57+53+98+67+41+85+89 = **490** (70.0/d) | **+15.0 %** |
| North Kivu | 18+12+10+~11+11+12+10 = **84** (12.0/d) | 15+15+18+25+16+19+8 = **116** (16.6/d) | **+38.1 %** |
| Haut-Uele | 1+2+4+~7+13+4+7 = **38** | 15+(no data 10 Aug)+2+6+4+12+3 = **42** in 6 reporting days | **+~30 %**, volatile |
| Tshopo | 1 (6 Aug) | 1 (12 Aug) + 1 (13 Aug) + 1 (15 Aug) = 3 | low but persistent |
| Bas-Uele | — | 1 (Buta, 12 Aug) | newly affected |

(5 August provincial split inferred from that day's laboratory positives; the daily national totals are
authoritative. North Kivu's own record week — week 31, 27 Jul–2 Aug, 101 cases — was **matched in six days**
on 10–15 August: 15+18+25+16+19+8 = 101.)

Ituri's share of cumulative confirmed cases fell **87.1 % (3–4 Aug) → 85.7 % (12 Aug) → 85.0 % (13 Aug) →
84.8 % (14 and 15 Aug)**: the non-Ituri provinces are growing faster than the epicentre. The prior run's
"North Kivu peaked and came off (−22 %)" has reversed within a week.

### 4.3 Deaths — two consecutive +20 % weeks

| 7-day window | New deaths | Deaths/day | Ratio |
|---|---|---|---|
| 26 Jul – 1 Aug | 1 657 − 1 405 = **252** | 36.0 | — |
| 2 – 8 Aug | 1 960 − 1 657 = **303** | 43.3 | **1.202** |
| **9 – 15 Aug** | **2 325 − 1 960 = 365** | **52.1** | **1.205** |

- r = ln(1.205)/7 = 0.18648/7 = **+0.02664/day**; **Rt proxy = exp(0.373) = 1.45**; **Td = 26.0 days**.
- Two-week: 365/252 = 1.4484 → r = 0.37046/14 = +0.02646/day, Rt proxy 1.45, Td 26.2 d. **The death-side
  acceleration is the more established of the two**: it has now run for two consecutive weeks at almost
  identical ratios, whereas the case side has one flat week then one +19 % week.
- Sunday-aligned weekly deaths: 296 (to 26 Jul, adj.) → 270 (to 2 Aug) → **304 (to 9 Aug, WHO-corroborated)**
  → 314 in six days (10–15 Aug) = 366/week run-rate. Log ratios −0.092, +0.119, +0.186.
- **Crude cumulative CFR:** 45.5 % (7 Aug) → 45.6 → 45.9 → 46.3 → 46.6 → 46.8 → 46.8 → 46.9 → **47.0 %**
  (15 Aug). Increment **+1.5 pp in 8 days = +1.31 pp/week**, up from +0.87 pp/week over 3–7 August and
  +0.85 pp/week the week before that. The CFR increment is **re-accelerating**, not decaying.
- **Weekly deaths ÷ weekly cases:** 50.0 % (week to 2 Aug) → **52.5 %** (304/579, week to 9 Aug) →
  **55.7 %** (314/564, 10–15 Aug). Rising.
- **Recoveries:** 918 (11 Aug) → 1 040 (15 Aug) = **122 in 4 days (30.5/day)**, against 20.2/day on 3–7 August
  and 20.6/day in the week to 2 August. Rising faster than cases — consistent with more patients reaching
  treatment centres.
- **Community share of confirmed deaths is improving**: 66.7 % (3 Aug), 71.2 % (4 Aug), 67.3 % (5 Aug),
  67 % (week to 7 Aug, Kaseya) → 52.8 % (28/53, 12 Aug), 46.7 % (14/30, 13 Aug), 65.5 % (38/58, 14 Aug),
  62.3 % (33 of a +53 move, 15 Aug); mean 12–15 Aug = 113/194 = **58.2 %** against 100/145 = **69.0 %** on
  3–5 August. An ~11 pp improvement — the single most favourable indicator in this run.

**Read: both metrics are accelerating.** Cases +19.2 % and deaths +20.5 % on the newest complete week, with
Rt proxies of 1.42 and 1.45 on the 7-day comparison and 1.19 / 1.45 on the 14-day. Because deaths lag cases
1–3 weeks and because the death series is the noisier of the two, **every death regime-change probability is
set below its case counterpart at the same horizon**.

### 4.4 Leading indicators (`npi_summary.json`, `pharma_summary.json`, `context_summary.json`)

| Indicator | 3–9 Aug | 10–15 Aug | Change |
|---|---|---|---|
| Alerts recorded / day | 1290, 1335, 1288, 1141, 1318, 1282, 1426 → **1 297.1** | 1605, 1542, 1531, 1679, 1699, 1730 → **1 631.0** | **+25.7 %** |
| Validated suspected cases / day | 289, 267, 282, [948 — anomalous], 443, 258, 242 → **296.8** (6 usable days) | 389, 324, 328, 330, 403, 380 → **359.0** | **+21.0 %** |
| Confirmed ÷ validated suspected ("positivity") | 512/1 781 = **28.7 %** | 565/2 154 = **26.2 %** | **−2.5 pp** |
| Alert verification rate (national) | 92.0–93.8 %, 68.8 % on 7 Aug | 92.7, 92.2, 90.7, **97.1**, 91.2, 91.0 % | steady, ~91–97 % |
| Contacts under follow-up | 17 896 (7 Aug) → 16 183 (9 Aug) | 16 862 → 20 728 → 20 740 → 21 926 → 16 802 → **24 383** (15 Aug) | **+36.2 % vs 7 Aug** |
| Contact follow-up coverage | 83.4, 84.6, 86.7 % | 82.7, 82.4, 84.2, 82.6, 83.2, **85.3 %** | flat ~83–85 %, above the 85 % national threshold only on 15 Aug; Ituri 89.8 %, NK 79.0 %, **Haut-Uele 61.8 %**, Tshopo 100 % |
| New contacts listed around the day's cases (Ituri) | 113 (10 Aug) | 280 (12 Aug), 387 (13 Aug), 898 (14 Aug), **810 (15 Aug)** | **rising sharply** |
| Ituri installed CTE capacity | 860 beds (7 Aug) | **991 beds** after the CTE Mongbwalu inauguration (14 Aug) | **+15 %** |
| Saturated structures (Ituri) | Rwampara / ISTM / Nizi (4–7 Aug) | CT Nia-Nia (10 Aug), CTE Rwankole suspected side (12 Aug), CT Kigonze (12, 13, **15 Aug**) | **still saturating despite new beds** |

Four readings follow, and they point the opposite way from the prior run.

**First, the front of the surveillance pipeline is expanding, not contracting.** Alerts +25.7 %, validated
suspected cases +21.0 %, contact list +36.2 %, new Ituri contacts listed per day 113 → ~810–898. The prior
run's "−8.0 % validated suspected, −9.3 % alerts" has reversed completely.

**Second, that expansion is roughly proportional to the case rise, so it neither manufactures nor explains it.**
Confirmations rose +19.2 % while validated suspected cases rose +21.0 % and the confirmed-per-suspected ratio
fell only 2.5 pp (28.7 % → 26.2 %). A pure testing-scale-up artefact would show confirmations rising *faster*
than the alert flow and positivity holding or rising; a pure detection artefact would show positivity falling
sharply. Neither is what the data does.

**Third, the death-side evidence argues the rise is real transmission, not detection.** Under a detection
scale-up you expect the weekly death:case ratio to *fall* (more live, milder cases found). It **rose**, 50.0 %
→ 52.5 % → 55.7 %, while the community share of deaths *fell* 69 % → 58 %. That combination — more deaths per
case, but more of those deaths occurring inside treatment centres — is the signature of an epidemic outrunning
ascertainment, which is exactly what WHO says in its own words (via Outlook India, 14 August): "transmission is
occurring faster than case detection and isolation while tracing capacity is increasingly strained."

**Fourth, capacity is scaling but is still being overrun.** Ituri went from 860 to **991 beds** on 14 August
with the CTE Mongbwalu inauguration, and the Simisimi CTE (Tshopo) is under construction — yet the CT Kigonze
was saturated on 12, 13 and 15 August, the CTE Rwankole (opened 4 August, 120 beds) was saturated on its
suspected side on 12 August, and the CT Nia-Nia on 10 August. Africa CDC's 10 August caveat is that DRC lists
about **8 contacts per confirmed case against a 40–60 target**, so true contact coverage is **12–18 %** of the
78 000–118 000 contacts expected — meaning the 85.3 % headline is a coverage measure of a badly under-elicited
denominator.

---

## 5. DRC — confounders that can mimic (or mask) a turn

1. **A responder strike is live inside the forecast window and is a two-sided confounder.** Radio Okapi
   (14 Aug) reports staff at the **Kasenyi CTE (Lake Albert) suspending activities from 12 August** and at the
   **Nizi CTE (Djugu) from 13 August**, both over several months of unpaid bonuses; AP/ABC (15 Aug) report the
   **Nizi centre closed temporarily** after workers went more than three months without pay. This follows the
   3 August Mongbwalu hospital blockade, the 5 August hygienists' strike at the CTE CME Bunia and the 6 August
   protest outside the Ituri governor's office. **A strike week manufactures a false plateau; the catch-up week
   a false re-acceleration.** Both Nizi and Kasenyi are Ituri, which carries ~85 % of cases.
2. **Provincial non-reporting, now worse at the frontier.** Haut-Uele transmitted no data on 10 August;
   **Bas-Uele has transmitted no alert data at all since its first case on 12 August** (all indicators "not
   available" on 12, 13 and 14 August); Tshopo did not report alerts on 14 or 15 August; four Haut-Uele health
   zones did not report contact follow-up on 15 August. The newest provinces are the least observed, so their
   contribution to the national curve is an unknown that can move in either direction.
3. **Batch reporting / harmonisation.** WHO quantified it once: 272 of 839 cases (32 %) and 174 of 470 deaths
   (37 %) in the week to 26 July. **No reconciliation figure is quoted anywhere in the repo for the weeks to
   9 or 16 August**, and INSP labels 11 August's 118 as a genuine record day rather than a dump — but WHO's
   full weekly report for the week to 9 August is not in the repo, so a reconciliation component cannot be
   excluded, only judged unlikely.
4. **Right-truncation.** The week to 16 August is measured on six of seven days (10–15 August) and projected to
   a run rate. INSP's own standing caveat is that recent weeks "must be interpreted with caution because of
   notification delays and the progressive consolidation of the data".
5. **Death backfill.** Community deaths still make up ~58 % of confirmed deaths and are confirmed post-mortem
   days later; the 12 August day-total (53 reported) against a +56 cumulative move is a small unresolved gap;
   the 6 August report remains irreconcilable in-repo (15 on the cover, 42 in the key messages, +37 in the
   cumulative, against 47 in Ituri alone per Radio Okapi). Death-week boundaries are soft in both directions.
6. **WHO-vs-government figure divergence persists**, and AP's own 17 August story is internally inconsistent
   (a 33-death daily increment alongside a 304-death weekly figure, uncorroborated elsewhere).
7. **Ascertainment can move the reported curve without transmission changing, in both directions.** 60–70 %
   (Kaseya, AP 15 Aug) or >80 % (Irish Times 4 Aug, Mongabay citing WHO) of new cases arise outside monitored
   contacts; Haut-Uele's contact coverage is 58–62 %; contact elicitation runs at ~8 per case against a 40–60
   target. Any improvement in elicitation or in Haut-Uele/Tshopo/Bas-Uele reporting would read as
   `reacceleration` with no change in transmission.
8. **The detection-ceiling reading is now weakened but not dead.** The 17 July medRxiv argument (flat cases
   plus a rising death:case ratio implies saturated detection) partly applies: death:case is rising
   (50.0 → 55.7 %). But cases are *not* flat, the alert flow is up 25.7 %, the contact list is up 36.2 % and
   the community share of deaths is falling — so this is more plausibly an epidemic outgrowing a *growing*
   detection effort than a static detection ceiling.
9. **Timeline revision.** WHO stated on 10 August, on genomic grounds, that the outbreak began in February 2026;
   the 12 August medRxiv preprint places transmission onset at **19 April (95 % HDI 9–27 April)**, 16 days
   before the WHO alert. Either makes the epidemic 4–6 months old rather than 3, which shifts prior expectations
   about where a natural peak should sit — but neither comes with revised counts.
10. **Zone-level quiescence is not decline.** The 13 August Preprints.org cohort finds **58.8 %** of DRC health
    zones that completed 21 days without a newly attributed case subsequently recurred (Kaplan-Meier cumulative
    recurrence 41.3 % by day 14, 56.0 % by day 28), and warns against using the 21-day interval as a
    de-escalation trigger. Any apparent contraction in the number of active zones should be discounted.
11. **Response step-change, still unpriced.** US$450 M mobilised plus US$242 M announced by the US on 5 August
    and up to US$50 M from Gavi; the presidential "One Response, six interventions" framework (village-centred
    response, protocol-governed expanded Ervebo use, free care, remdesivir and PEP access), restated by
    Africa CDC on 17 August with **no measurable implementation targets**; PARTNERS has enrolled **>100
    confirmed cases** across three Ituri facilities (WHO DON615, 14 Aug) against ~650 cases a week; the WHO TAG
    recommended on 7 August that **Ervebo enter a Phase 3 ring trial** — a recommendation, not a campaign, and
    there is still **no licensed BDBV vaccine and no vaccination under way**. None of this can plausibly bend
    the curve inside four weeks; all of it raises variance.
12. **A scheduled institutional event sits on forecast_date.** WHO DON615 (14 August) confirms the **second IHR
    Emergency Committee meeting for 18 August 2026** with an updated Rapid Risk Assessment. A change in PHEIC
    status or in case definitions/reporting cadence inside the window would show up as a regime change in the
    reported curve without a transmission change.
13. **Acceptance is deteriorating in North Kivu, the fastest-growing province.** REHDO (via Radio Okapi,
    12 Aug) reports assaults on responders and arson **almost every day** in Butembo, with four health
    facilities burned and seven further attempts prevented; bodies were handled by youths in Kyaghala and
    Mizebere (Reporter.cd, 11 Aug); the Bishop of Butembo-Beni made a public appeal on 16 August; an "infected
    tablets" rumour persists in Katwa (INSP, 15 Aug). Police assigned to the Katwa and Kitatumba CTEs are
    unpaid (INSP, 12–15 Aug).
14. **No mobility layer covers the forecast window.** Newest are April 2026 Flowminder relocations, the 24 May
    short-trip annex and 18 May PoE means (manifest `checked_at` 2026-07-27), so no behavioural signal can
    corroborate or refute the acceleration.

---

## 6. DRC — regime definitions used, and the balance of forces

**Why the definitions need stating.** The anchor regime is now **growth, and accelerating growth at that**
(+19.2 % on cases and +20.5 % on deaths for the newest complete week; Rt proxy 1.42 / 1.45 on the 7-day
comparison, 1.11 / 1.45 on the longer fits). That changes what each label means relative to the prior run:

- `continued_trend` — the present dynamic persists: weekly incidence keeps rising at roughly the current order
  (about +2 % to +25 %/week in log terms), the sawtooth intact, geographic extension continuing, official
  language unchanged.
- `plateau` — a **net levelling-off**: the horizon week's growth is extinguished (roughly −8 % to +2 %/week),
  incidence flat relative to the anchor run-rate of ~93 cases/day. Also absorbs rise-then-fall-back and
  fall-then-rebound paths.
- `peak_decline` — the horizon week is clearly below the anchor rate (growth ≤ −8 %/week) **and** the decline
  is sustained, i.e. two or more consecutive declining weeks with the peak identifiable behind them.
- `reacceleration` — growth rises **markedly above the current already-elevated rate** (≥ ~+25 %/week
  sustained), or a discrete step: a harmonisation dump, a detection catch-up in Haut-Uele / Tshopo / Bas-Uele,
  or a new urban focus (Kisangani, Isiro, Buta) taking off.

Note the bar for `reacceleration` is **higher than in the prior run**, because the baseline it is measured
against has itself moved up. Much of what the 11 August run priced as `reacceleration` risk has now been
*realised* and is inside `continued_trend`.

**For a turn down (`peak_decline` / `plateau`)**
- The growth *rate* is still decaying: trend through the last seven weekly log ratios is **−0.0204/week²**,
  and the epidemic's doubling time has gone ~5.5 d (April–May, medRxiv 12 Aug) → 10–12 d (May–June) →
  23–25 d (late June–mid July) → ~28–56 d now. Deceleration in the *rate* usually precedes a peak.
- The community share of confirmed deaths fell **69 % → 58 %**, and recoveries rose to 30.5/day from 20.2 —
  more patients are reaching and surviving care, which shortens infectious periods in the community.
- Capacity scaled inside the anchor week: Ituri **991 beds** (CTE Mongbwalu inaugurated 14 Aug), Simisimi CTE
  under construction, PARTNERS >100 enrolled, 250 blood units delivered to Ituri.
- Susceptible depletion in concentrated foci: WHO puts 87.9 % of cases and 84.8 % of deaths of the previous
  21 days in Ituri, with ten zones at ~84 % of new cases. Concentrated epidemics can bend fast once foci
  saturate, and Ituri's share of the cumulative is already slipping (87.1 % → 84.8 %).
- Financing and political attention peaked in the window (US$450 M + US$242 M + up to US$50 M; presidential
  framework; IHR EC meeting on 18 August).
- On either revised start date (February per WHO, 19 April per the 12 August preprint) the epidemic is 4–6
  months old by +4, within the range where filovirus outbreaks in this region have historically turned.
- The mid-August strike at Nizi and Kasenyi will mechanically depress reported Ituri counts in the week to
  23 August, which raises the odds of an *observed* plateau at +1 whether or not transmission changes.

**Against a turn (`continued_trend`)**
- **The newest complete week is the largest of the outbreak on both metrics** (651 cases, 365 deaths on the
  9–15 August window; 579/304 for the Sunday week to 9 August, which WHO itself called a record). There is no
  downward leg on which to build a peak at +1.
- **Deaths have run +20 % for two consecutive weeks** — a more stable signal than the case side, and one that
  by construction encodes transmission 1–3 weeks *earlier*, i.e. it will keep rising even if cases turn now.
- The surveillance pipeline is expanding in step (alerts +25.7 %, validated suspected +21.0 %, contacts
  +36.2 %), so the rise is not a reporting artefact that will unwind.
- **Geographic diffusion resumed and reached a sixth province**: 53 → 54 → 55 zones, Bas-Uele (Buta) newly
  affected on 12 August, Tshopo health zone on 13 August, with the 12 August spatial-hazard preprint putting
  Rethy (Ituri) at ~75 % probability of a first case within 14 days at its final origin.
- **North Kivu is compounding again** (+38.1 % on the week, matching its record week in six days) against a
  backdrop of near-daily arson and assaults in Butembo and unpaid police at Katwa/Kitatumba.
- Detection is losing ground on its own terms: 60–80 % of cases arise outside monitored contacts, elicitation
  is ~8 contacts per case against a 40–60 target (true coverage 12–18 %), Haut-Uele coverage is 58–62 %, and
  Bas-Uele reports nothing at all.
- Response degradation is live and material: two Ituri CTEs on strike, three months of arrears, PPE and
  hygiene-kit stockouts and a fuel alert in Haut-Uele, Tshopo out of head covers and masks with 349 kg of
  chlorine against an 1 800 kg requirement, IPC scorecards of 29–68 % in Haut-Uele facilities.
- No pharmaceutical lever can act within four weeks: no licensed BDBV vaccine, Ervebo only *recommended* for a
  Phase 3 ring trial on 7 August, ~100 trial participants against ~650 cases/week.
- Historical precedent in this very series: the week to 12 July grew only 1.069× and was immediately followed
  by 1.357×; the week to 2 August fell 4.8 % and was followed by two rising weeks. Weekly SD is 0.117 in log
  space, so one week in either direction means little.

**For a further `reacceleration`**
- A detection catch-up in **Bas-Uele** (no alert data at all) or **Haut-Uele** (no data 10 Aug; 61.8 %
  follow-up; four zones not reporting on 15 Aug) could add 15–30 cases/day with no transmission change.
- **Kisangani-axis urban seeding** continues (Tshopo health zone newly affected 13 Aug; a case at
  Makiso-Kisangani on 14 Aug; growing insecurity at Baego in Bafwasende on 15 Aug; Simisimi CTE not yet built).
- **Post-strike catch-up** at Nizi and Kasenyi.
- Any queued harmonisation dump, of which this series has produced two (22 July; the week to 26 July).
- Against all of that: the baseline is already ~+19 %/week, so the bar for a *marked further* upward break is
  genuinely high — which is why `reacceleration` is held at 0.13–0.16 rather than raised.

**Timing logic.** +1 is 8 days from the anchor and covers the week 17–23 August, of which nothing is in the
repo. A `peak_decline` at +1 would need the weeks to 16 and 23 August both clearly below the week to 9 August,
and the week to 16 August is running ~14 % *above* it — hence `peak_decline` is only 0.05 at +1. A first flat
week is by far the most likely non-trend outcome at +1 (helped mechanically by the Nizi/Kasenyi strike), so
`plateau` is 0.28. `peak_decline` then climbs to 0.21 by +4 as room appears for two declining weeks to
accumulate and as the growth-rate decay (−0.0204/week²) has time to cross zero. `plateau` is deliberately
**flat-then-falling** (0.28, 0.27, 0.26, 0.24) because a plateau observed at +1/+2 either consolidates,
converts to decline or breaks upward by +4.

**Quantitative sanity check.** Model the weekly log growth g_k of weekly incidence at horizon +k as
g_k ~ N(μ_k, s_k) with μ = +0.08, +0.07, +0.06, +0.05 (the newest week's +0.176 shrunk toward the seven-week
mean of +0.133 and then decayed at the fitted −0.0204/week², with a downward nudge for the strike and for
scaled capacity) and s = 0.13, 0.15, 0.17, 0.19 (process SD 0.117 plus widening parameter uncertainty).
Thresholds: `reacceleration` g ≥ +0.25; `plateau` −0.08 < g ≤ +0.02; decline g ≤ −0.08, discounted by
0.45 / 0.65 / 0.75 / 0.80 for the "sustained peak" requirement with the residue falling to `plateau`; plus a
flat 0.030–0.035 discrete hazard of a dump / detection-catch-up jump taken from `continued_trend`:

| +k | μ | s | P(reacc) | P(peak_decline) | P(plateau) | P(continued) |
|---|---|---|---|---|---|---|
| +1 | 0.08 | 0.13 | 0.096 + 0.030 = 0.126 | 0.109 × 0.45 = 0.049 | 0.213 + 0.060 = 0.273 | 0.552 |
| +2 | 0.07 | 0.15 | 0.115 + 0.035 = 0.150 | 0.159 × 0.65 = 0.103 | 0.211 + 0.056 = 0.267 | 0.481 |
| +3 | 0.06 | 0.17 | 0.132 + 0.035 = 0.167 | 0.205 × 0.75 = 0.154 | 0.202 + 0.051 = 0.253 | 0.426 |
| +4 | 0.05 | 0.19 | 0.146 + 0.035 = 0.181 | 0.247 × 0.80 = 0.198 | 0.190 + 0.049 = 0.239 | 0.382 |

Rounded, with `reacceleration` trimmed by 0.01–0.02 at +3/+4 (a *marked further* break on top of an already
+19 %/week baseline is harder than the Gaussian tail implies) and the mass moved to `peak_decline` and
`continued_trend`, and `plateau` nudged up 0.01 at +1 for the Nizi/Kasenyi strike:

**0.13 / 0.05 / 0.28 / 0.54 · 0.15 / 0.10 / 0.27 / 0.48 · 0.15 / 0.16 / 0.26 / 0.43 · 0.16 / 0.21 / 0.24 / 0.39.**

---

## 7. Uganda — read with arithmetic

**Anchor (2026-07-28):** cumulative **20 confirmed cases, 2 confirmed deaths**, 0 new cases, 0 current
admissions, 0 active contacts, 821 of 831 listed contacts having completed 21-day follow-up, 18 recoveries,
2 482 persons tested. **Outbreak declared over by the Ministry of Health on 2026-07-28**; the full 42 days
since the last confirmed case (21 June) elapsed by 2 August (WHO SitRep 12).

- **Cumulative test positivity:** 20/2 482 = **0.806 %** (Africa CDC: 1.2 % on 1 787 samples at 2 July,
  0.89 % on 2 242 at 13 July) — falling positivity as volume grew.
- **Incidence:** 20 cases over 15 May – 21 June, then **0 new cases on every one of the 37 days
  22 June – 28 July** in the MoH case series. r = 0; observed Rt of the local chain is 0; doubling/halving
  time undefined.
- **Clock:** 37 days since last case at the anchor, **58 days at forecast_date**, 84 days at +4.
- **Dashboard caveat, now stronger still.** The 2026-07-21 and 2026-07-28 snapshot rows are identical in all
  16 fields — including `total_persons_tested` 2 482 and `travellers_screened` 5 465 — and the metadata now
  reads **"Updated 21 days ago"** (it read "10 days ago" at the last run, "7 days" the run before). The
  dashboard has recorded **no new test for at least 28 days**. So the probability that a re-introduction is
  promptly *reported in this series* — which is what this forecast scores — is lower than the probability that
  one occurs. The newest Uganda observation of any kind in the repo is Africa CDC brief No. 83 for reporting
  date **8 August**, which repeats the closed-outbreak historical totals.

**Importation pressure (quantified from the repo).**
- `cross_border__poe_passengers__static.csv`: 7 PoEs, **4 357 mean daily passengers into Uganda**
  (Kamango/Busunga 1 308; Mutwanga/Mpondwe 1 047; Mahagi/Goli 593; Aru/Vurra 566; Ariwara/Odramacaku 448;
  Boga/Ntoroko 264; Binza/Busanza 131). The three affected, border-adjacent DRC zones Africa CDC names in
  every brief (Mahagi, Aru, Ariwara) alone carry **1 607 passengers/day** into Uganda.
- The DRC epidemic is now **8.3×** the size at which the WHO SEIRD model was calibrated (4 945 cases at
  15 August vs 598 at 8 June), spans **six provinces and 55 health zones**, and is **accelerating** — so the
  per-week importation hazard is higher than at any earlier run.
- **Model hazard.** WHO stochastic SEIRD (Lancet ID, 25 June): 12-week Uganda importation probability
  **94.2 %** → weekly hazard 1 − (1 − 0.942)^(1/12) = 1 − exp(ln 0.058 / 12) = 1 − exp(−0.2373) =
  **0.211/week**.
- **Empirical hazard.** **0 importations detected in the 55 days (7.86 weeks) 22 June – 15 August.** Jeffreys
  Beta(0.5, 0.5) posterior with 0/7.86: mean weekly hazard 0.5/8.86 = **0.056**; 95 % upper bound
  1 − 0.05^(1/7.86) = 1 − exp(−0.3811) = **0.317**.
- **Central estimate ≈ 0.09/week**, between the empirical 0.056 and the modelled 0.211, weighted toward the
  empirical (eight zero weeks with screening in place, two border mobile laboratories at Bwera and Arua) but
  nudged *up* from the prior run's 0.085 because the DRC epidemic accelerated by ~19 % in the anchor week and
  reached a sixth province.
- **Exposure window.** The last Uganda observation in the repo is 8 August; a detected re-introduction needs
  ~5 days from event to confirmation and publication. Unobserved-hazard windows to each horizon are therefore
  8 Aug → (horizon − 5 d) = **10 / 17 / 24 / 31 days = 1.43 / 2.43 / 3.43 / 4.43 weeks**:
  1 − exp(−0.09431 × w) = **0.126 / 0.205 / 0.276 / 0.342**.
- **Reporting-visibility discount ≈ 0.55–0.62** for the frozen dashboard and for the chance that an event
  occurs but is not confirmed and published by the horizon: → **0.07 / 0.12 / 0.17 / 0.21**.
- **Conditional on a detected importation**, P(single contained case with no onward spread) ≈ 0.55 →
  `plateau`; P(sustained onward transmission) ≈ 0.33 → `reacceleration`; P(flare that clearly peaks and
  declines inside the window) ≈ 0.12 → `peak_decline`. Uganda's earlier chain did generate secondary
  transmission (5 locally acquired of 20; 4 health-worker infections), but a chain seeded early in the window
  will not yet *look* sustained at +1/+2, so early horizons load onto `plateau` and the mix shifts toward
  `reacceleration` at +3/+4.

**Regime definitions used for Uganda** (necessary because a plateau at exactly zero is indistinguishable from
continued quiescence, and the country is closed):
- `continued_trend` = zero-incidence quiescence persists; the outbreak stays closed.
- `reacceleration` = renewed **sustained** transmission — a re-introduction generating onward cases.
- `plateau` = the curve steps off zero to a very low non-zero level and flattens — a single detected
  re-introduction contained with no onward spread.
- `peak_decline` = a flare that clearly peaks and then declines within the window. **The alternative route the
  28 July run allowed — establishing sustained decline via 42-day completion — is closed: both the declaration
  (28 July) and the 42-day mark (2 August) fell before this window.**

**Uganda deaths.** Confirmed deaths have stood at 2 since Africa CDC's 28 May report — no new death for
~11 weeks. Uganda's outcome mix is 18 recoveries of 20 cases (CFR 10.0 %) against DRC's 47.0 %. A death-regime
change requires a new case *and* survival of the 1–2-week illness-to-death interval, so P(death change) ≈
P(case change) × ~0.3–0.4. The floor of 0.01 per component is not zero because of a **live bookkeeping route**:
WHO counts Uganda at 21 cases / 3 deaths (including 1 probable) while MoH / Africa CDC count 20 / 2, so a
reconciliation could move the reported death count with no transmission at all.

---

## 8. Probabilities and the reasoning per cell

**DRC, cases** — `continued_trend` **0.54 → 0.48 → 0.43 → 0.39**; aggregate change
**0.46 → 0.52 → 0.57 → 0.61**. `plateau` **0.28 → 0.27 → 0.26 → 0.24** is the modal *change* at +1 and +2: a
curve that has just posted its largest week most often flattens before it falls, and the Nizi/Kasenyi strike
gives an additional mechanical route to a flat reported week. `peak_decline` **0.05 → 0.10 → 0.16 → 0.21** —
very small at +1 because the newest week rose 19.2 % and there is no downward leg to build a peak on, then
rising as the fitted growth-rate decay (−0.0204/week²) has time to carry g below zero and as two declining
weeks become arithmetically possible. `reacceleration` **0.13 → 0.15 → 0.15 → 0.16**, held down relative to
the prior run *because the baseline has already risen*: what the 11 August run priced as an upward break has
partly been realised. Its remaining drivers are Bas-Uele (no surveillance data at all), Haut-Uele (61.8 %
follow-up, a non-reporting day), post-strike catch-up, Kisangani-axis urban seeding and a queued harmonisation
dump.

**DRC, deaths** — `continued_trend` **0.60 → 0.54 → 0.48 → 0.43**; aggregate change
**0.40 → 0.46 → 0.52 → 0.57**, below the case figures at every horizon (0.40 ≤ 0.46; 0.46 ≤ 0.52;
0.52 ≤ 0.57; 0.57 ≤ 0.61) to respect the 1–3-week case-to-death lag. `continued_trend` is *higher* than on the
case side at every horizon because the death acceleration is the better-established signal — two consecutive
weeks at +20.2 % and +20.5 %, a CFR increment that re-accelerated to +1.31 pp/week, and a death:case ratio
rising 50.0 → 52.5 → 55.7 %. `plateau` 0.25 → 0.24 mirrors the case-side plateau arriving a week later;
`peak_decline` 0.03 → 0.18 lags the case side by roughly one horizon, and is only 0.03 at +1 because deaths
occurring in the week to 23 August were infected before the anchor; `reacceleration` 0.12 → 0.15, sustained by
community deaths still at ~58 % of the total, the demonstrated habit of attaching earlier deaths
retrospectively, North Kivu's 67.0 % provincial CFR against Ituri's ~42 %, and the unresolved 6 and 12 August
day-totals.

**Uganda, cases** — `continued_trend` **0.93 → 0.88 → 0.83 → 0.79**; aggregate change
**0.07 → 0.12 → 0.17 → 0.21**, tracking a ~0.09/week re-introduction hazard over unobserved windows of
1.43/2.43/3.43/4.43 weeks, discounted ~0.6 for reporting visibility. Within it, `plateau` (a single contained
re-introduction) 0.05 → 0.11 and `reacceleration` (sustained renewed transmission) 0.01 → 0.07, the mix
shifting toward `reacceleration` at the far horizons because a chain seeded early has time to declare itself.
`peak_decline` 0.01 → 0.03. These are *reported*-curve probabilities: with the dashboard frozen for 21 days and
no new tests recorded for 28 days, an unreported re-introduction is a live possibility this forecast
deliberately does not score.

**Uganda, deaths** — `continued_trend` **0.97 → 0.96 → 0.94 → 0.92**; aggregate change
**0.03 → 0.04 → 0.06 → 0.08**, always well below the case values (0.03 ≤ 0.07; 0.04 ≤ 0.12; 0.06 ≤ 0.17;
0.08 ≤ 0.21), reflecting Uganda's 10 % CFR plus the WHO-vs-MoH 3-versus-2 bookkeeping route.

Nothing is set at 0.00 or 1.00.

**Change versus the 2026-08-11 prior, and why.** The prior run read a three-week plateau (81.0 → 77.1 →
81.4 cases/day, Rt proxy 1.01, doubling time effectively infinite) and put DRC case `any_substantial_change`
at 0.45 / 0.56 / 0.60 / 0.62 with `plateau` as the modal change and `peak_decline` rising to 0.20. **That read
has been falsified.** Five facts drive the revision:
(i) **the newest complete week is the largest of the outbreak** — 651 cases and 365 deaths on 9–15 August
against 546 and 303 on 2–8 August, +19.2 % and +20.5 %, with WHO itself calling the Sunday week to 9 August
(579 / 304) a record;
(ii) **the death side has accelerated for two consecutive weeks at almost identical ratios (1.202, 1.205)**,
which no plateau reading survives;
(iii) **the alert and contact pipeline expanded rather than contracted** (alerts +25.7 %, validated suspected
+21.0 %, contacts +36.2 %), reversing the prior run's decisive "pipeline contracting" argument, while
positivity fell only 2.5 pp — so the rise is not manufactured by testing;
(iv) **geographic diffusion reached a sixth province** (Bas-Uele/Buta, 12 Aug) and 55 zones, and North Kivu
matched its own record week in six days (+38.1 %), reversing the prior run's "North Kivu peaked" call;
(v) **the death:case ratio rose (50.0 → 52.5 → 55.7 %) while the community share of deaths fell (69 → 58 %)** —
the signature of an epidemic outrunning a growing detection effort, corroborated by WHO's own mid-August
language.
Consequently `plateau` remains the modal change but `peak_decline` is cut at the near horizons (0.06/0.12 →
0.05/0.10 at +1/+2) even as it ends slightly higher at +4 (0.20 → 0.21), and `reacceleration` is held roughly
flat (0.11/0.16/0.16/0.17 → 0.13/0.15/0.15/0.16) **only because the baseline it is measured against has
risen** — a further *marked* break is now a higher bar. Uganda's aggregate is essentially unchanged for the
overlapping dates (prior: 0.10 for 23 Aug, 0.15 for 30 Aug, 0.20 for 6 Sep; now 0.07 / 0.12 / 0.17) — slightly
lower because an eighth consecutive zero week lowers the empirical hazard to 0.056/week and the dashboard has
now been frozen for 21 days, partly offset upward by the DRC epidemic accelerating to 8.3× the SEIRD
calibration size.

---

## 9. Leading indicators to watch before the next run

1. **The week to 23 August on the 7-day cumulative window.** 548 → 546 → **651**. A fourth window at or below
   ~650 with the Nizi/Kasenyi strike resolved would be the first genuine evidence of a plateau; ≥ ~730 would
   confirm the acceleration; ≤ ~590 would start a `peak_decline` case only if the strike had *ended*.
2. **Whether the Nizi and Kasenyi strikes were resolved, and when.** A strike week manufactures a false
   plateau and the catch-up week a false re-acceleration. Check Ituri daily counts against the strike dates
   (Kasenyi from 12 Aug, Nizi from 13 Aug) before reading any turn.
3. **The death:case ratio and the CFR increment.** 50.0 → 52.5 → 55.7 % weekly; CFR increment +0.85 →
   +0.87 → **+1.31 pp/week**. A fall back below ~50 % with the community death share continuing down would be
   the strongest available sign that detection is catching up and a peak is approaching.
4. **North Kivu.** 84 → 116 cases/week (+38.1 %), 101 in six days on 10–15 August. Two consecutive weeks below
   ~90 would matter; continued compounding against near-daily Butembo arson would not.
5. **Haut-Uele, Tshopo and Bas-Uele reporting completeness.** Bas-Uele has filed no alert data since its first
   case; Tshopo filed none on 14–15 August; Haut-Uele filed none on 10 August and had four zones missing from
   contact follow-up on 15 August. A sudden appearance of these provinces in the data would read as
   `reacceleration` with no transmission change.
6. **The batch component.** Read WHO's next weekly report for the "identified through retrospective data
   reconciliation" figure *before* computing any week-over-week ratio. For the week to 26 July it was the
   difference between −36 % and −4.8 %.
7. **Contact elicitation, not coverage.** ~8 contacts listed per confirmed case against a 40–60 target
   (Africa CDC, 10 Aug) means the 85.3 % coverage headline is nearly uninformative. Watch the contacts-per-case
   ratio and the absolute contact denominator (17 896 on 7 Aug → 24 383 on 15 Aug).
8. **Isolation load and saturation.** Ituri capacity is now 991 beds, yet the CT Kigonze was saturated on 12,
   13 and 15 August. If the load falls while confirmations fall, the turn is real; if it keeps rising while
   confirmations fall, the flattening is a capacity/detection artefact. Note the CSV's isolation column is
   empty from 12 August and the 634 / 749 / 777 values are mislabelled.
9. **The 18 August IHR Emergency Committee outcome and the updated WHO Rapid Risk Assessment**, and whether
   the Ervebo Phase 3 ring trial recommended on 7 August actually begins enrolment.
10. **Uganda**: any new confirmed case; whether the MoH dashboard resumes moving (`total_persons_tested` stuck
    at 2 482 since at least 21 July, `dashboard_updated_relative` now "21 days ago"); and any alert at
    Mahagi/Goli, Aru/Vurra or Ariwara/Odramacaku.

## 10. Key uncertainties

- **The acceleration rests on one complete week of cases and two of deaths.** Weekly log ratios in this series
  have SD 0.117, and the week to 2 August fell 4.8 % only to be followed by +7.2 % and +13.6 %. One week in
  either direction has repeatedly meant little in this outbreak; the death-side confirmation (two weeks at
  +20 %) is what makes me treat the case rise as signal rather than noise.
- **The week to 16 August is right-truncated**, measured on six of seven days and projected. The 9–15 August
  7-day window (651 cases, 365 deaths) is the primary evidence and uses no inferred days.
- **I cannot rule out a reconciliation component in the weeks to 9 or 16 August.** WHO's full weekly report
  for those weeks is not in the repo; only AP's second-hand quotation of "579 cases and 304 deaths" is, and it
  carries no batch breakdown. If a third of the week to 9 August were retrospective, as in the week to 26 July,
  the acceleration would shrink materially.
- **The strike is unquantified.** Two Ituri CTEs stopped work on 12 and 13 August with no reported resumption.
  How much of the 62-case dip on 13 August and of any dip in the week to 23 August it explains is unknowable
  from the repo.
- **Bas-Uele and Tshopo are effectively unobserved**, and Haut-Uele is partly so. The national curve's newest
  components are its least reliable.
- **Two provincial figures for 5 August are inferred** from the day's laboratory positives (which include
  re-samplings), so the Ituri and North Kivu 2–8 August comparisons carry ±5 cases of slack. The national
  totals do not.
- **The `continued_trend` / `plateau` boundary is judgement-laden.** Readers who define `plateau` purely as
  |net change| < 10 %/week should merge part of my `continued_trend` mass into `plateau`.
- **My +4 horizon exceeds the defensible range identified in-repo.** The 30 July forecast-evaluation preprint
  concludes 21 days, not 29, is the longest routine operational horizon supportable by this outbreak's history;
  +4 (29 days from anchor) should be read with correspondingly wide humility.
- **The epidemic's true age is contested** (WHO: February 2026; medRxiv 12 August: transmission onset 19 April,
  95 % HDI 9–27 April; IFRC: first known case 24 April), which changes any prior about where a natural peak
  should sit but cannot be resolved here.
- **Uganda's importation hazard is bracketed only loosely** (0.056/week empirical vs 0.211/week modelled, a
  factor of 3.8), its post-declaration surveillance intensity is undocumented, and its dashboard has recorded
  no new test for 28 days — so the gap between "a re-introduction occurs" and "a re-introduction appears in
  the reported series" is wide and only crudely priced (a 0.6 visibility factor).
- **No mobility data covers the forecast window.** Newest layers: April 2026 relocations, 24 May short-trip
  annex, 18 May PoE means.
- The anchor is **3 days stale for the DRC** and **21 days stale for Uganda** relative to forecast_date.

## 11. Self-check

- `continued_trend + any_substantial_change = 1` at all 16 (country, metric, horizon) cells. Verified exactly.
- `any_substantial_change = plateau + peak_decline + reacceleration` at all 16 cells. Verified exactly:
  DRC cases 0.28+0.05+0.13=0.46, 0.27+0.10+0.15=0.52, 0.26+0.16+0.15=0.57, 0.24+0.21+0.16=0.61;
  DRC deaths 0.25+0.03+0.12=0.40, 0.25+0.07+0.14=0.46, 0.25+0.13+0.14=0.52, 0.24+0.18+0.15=0.57;
  Uganda cases 0.05+0.01+0.01=0.07, 0.08+0.01+0.03=0.12, 0.10+0.02+0.05=0.17, 0.11+0.03+0.07=0.21;
  Uganda deaths 0.01+0.01+0.01=0.03, 0.02+0.01+0.01=0.04, 0.03+0.01+0.02=0.06, 0.04+0.01+0.03=0.08.
- All probabilities in [0, 1], two decimals, none equal to 0.00 or 1.00.
- Death regime-change ≤ case regime-change at every horizon: DRC 0.40 ≤ 0.46, 0.46 ≤ 0.52, 0.52 ≤ 0.57,
  0.57 ≤ 0.61; Uganda 0.03 ≤ 0.07, 0.04 ≤ 0.12, 0.06 ≤ 0.17, 0.08 ≤ 0.21.
- 40 rows per country, 80 data rows plus header; header matches the required schema exactly.
- No monotonicity forced: DRC case `plateau` falls across horizons (0.28, 0.27, 0.26, 0.24) while
  `peak_decline` rises; DRC death `plateau` is flat then falls (0.25, 0.25, 0.25, 0.24); DRC case and death
  `reacceleration` are flat across +2/+3 (0.15, 0.15 and 0.14, 0.14).
- Each cell is an endpoint comparison of the regime at `horizon_date` against the anchor trajectory, not a
  cumulative "emerged by +k".
- Every figure traces to a file listed in §1; all arithmetic is shown in §4 and §7. The three data-integrity
  corrections (corrupt 2026-08-06 row; the 2026-08-08 row carrying reporting-day-7-August values with
  reporting day 8 August missing entirely; deaths/recoveries transposed on 2026-08-12/13/14) are documented in
  §1 and are the reason the death series used here differs from the CSV's own columns.
