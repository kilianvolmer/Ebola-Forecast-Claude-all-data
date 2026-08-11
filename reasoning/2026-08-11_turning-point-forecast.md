# Turning-point / regime-change forecast — 2026 Bundibugyo (BDBV) outbreak, DRC (+ Uganda, closed)

**forecast_date:** 2026-08-11 (from run context; no clock available)
**Output:** `forecasts/turning_points/2026-08-11.csv` (80 data rows = 2 countries x 2 metrics x 5 events x 4 horizons)
**Prior companions:** `reasoning/2026-08-04_turning-point-forecast.md` and `reasoning/2026-07-28_turning-point-forecast.md`
— read and used as priors to compare against, **not** copied. Every number below was re-derived from the
refreshed repository data, and the central read has changed materially (see §8).

This file forecasts **the probability that the shape of the reported curve changes** — a regime
classification (`continued_trend` / `plateau` / `peak_decline` / `reacceleration`) at four point-in-time
snapshots. It is **not** a forecast of case or death counts, of spillover, or of under-ascertainment.

---

## 1. Sources actually read in this repository

| Source | Path | What was taken from it |
|---|---|---|
| INSP daily national series (DRC) | `data/processed/DRC_numerical_data_daily.csv` | cumulative confirmed cases/deaths/recoveries, daily validated suspected cases, suspected cases in isolation, contacts seen in prev. 24 h; last usable row **4 209 / 1 916 / 828** |
| INSP series provenance | `data/processed/DRC_numerical_data_daily_metadata.json` | GitHub series `latest_date` 2026-08-08 / `latest_value` 4 209 (cases), 1 916 (deaths), 828 (recoveries), 595 (isolation); fallback records for **SitRep N°083 (05-08)**, **N°084 (06-08)**, **N°085 (07-08)**; the 2026-08-06 fallback row (values 5 / 53 / 3 / 4 / 2) |
| Uganda MoH dashboard case series | `data/processed/uganda/numerical_data_uganda_cases.csv` | daily new / cumulative confirmed cases 2026-05-15 → **2026-07-28**; zero every day from 2026-06-22 |
| Uganda MoH dashboard snapshot | `data/processed/uganda/numerical_data_uganda_numerical_values.csv` | two rows (2026-07-21, 2026-07-28) **identical in all 16 fields**: 20 cases, 2 deaths, 0 admissions, 0 active contacts, 18 recoveries, 821/831 contacts completed, 2 482 tested, 5 465 travellers screened |
| Uganda metadata | `data/processed/uganda/numerical_data_uganda_metadata.json` | `dashboard_as_of_date` 2026-07-28, **"Updated 10 days ago"**, `case_series_end` 2026-07-28, 66 rows |
| Context summaries (INSP / WHO-AFRO / Africa CDC) | `data/context-summaries/context_summary.json` | INSP daily assessments to the data of 4 Aug; WHO SitRep 12 (as of 2 Aug); INSP internal inconsistencies on 5, 6, 7 Aug; frontline-personnel series; Ituri/NK/HU shares; PARTNERS 60 / EBO-PEP 41 participants at 5 Aug; NK week-31 record; Africa CDC data-quality notes 6–7 Aug |
| Spread summaries | `data/spread-summaries/spread_summary.json` | DRC country record with the **complete daily national series and provincial split to reporting day 2026-08-07**; Uganda country record `status: "ended"` through Africa CDC brief No. 82 (7 Aug) |
| NPI summaries | `data/npi-summaries/npi_summary.json` | daily alerts managed, 24-h investigation rate, validated suspected cases with living/community-death split (to 5–7 Aug); contact follow-up 77.7 % (5 Aug) → **83.4 %** (7 Aug); Ituri burial/death-alert series |
| Pharma summaries | `data/pharma-summaries/pharma_summary.json` | national isolation load 674 (4 Aug) → 694 (5 Aug) → 721 (6 Aug); Ituri occupancy 468/833 (4 Aug) → 488/833 (6 Aug) → **595/860 (7 Aug)**; CTE saturation at Rwampara/ISTM/Nizi; **hygienists' strike at CTE CME Bunia on 5 Aug**; EBO-PEP 41 participants |
| Web research — effectiveness | `data/web_research/effectiveness_summary.json` | responder-pay escalation (Mongbwalu blockade 3 Aug; **protest outside the Bunia governor's office and abandonment of several facilities on 6 Aug**); 120/100-bed CTE **Rwankole inaugurated 4 Aug**; community-death share 63 % (2 wks to 30 Jul) → **67 %** (week to 7 Aug) → 74 % (Ituri, 6 Aug); village-centred strategy shift |
| Web research — acceptance | `data/web_research/acceptance_summary.json` | new North Kivu resistance wave (Butembo Kyaghala coffin opened 31 Jul, Beni ambulance stoned 1 Aug, Crinovic hospital and Zawadi health post burned 30 Jul–1 Aug); counter-signal of improving uptake in Bunia |
| Web research — other findings | `data/web_research/other_findings_summary.json` | WHO-vs-government cumulative divergence; Africa CDC attributing the ~50 % weekly death rise to backlog; **WHO stating (10 Aug) the outbreak began in February 2026**; presidential crisis meeting 5 Aug; Kaseya's proposed mutation study (7 Aug); contact-tracing denominator dispute (60–70 % vs 80 % of cases outside monitored contacts) |
| Web research — flexible | `data/web_research/flexible_summary.json` | WHO stochastic SEIRD 12-week importation probabilities (Uganda 94.2 %); reconstructed-onset Rt / detection-ceiling preprint; doubling-time preprints; **forecast-evaluation preprint (30 Jul) finding 21 days the longest defensible operational horizon**; ECDC page last updated 10 Aug |
| Mobility mirror description | `data/raw/bdbv2026_mobility_data/README_bdbv2026_mobility_data.md` | dataset coverage; manifest `checked_at` 2026-07-27; **no mobility layer covers 2026-07/08** (newest are April 2026 Flowminder relocations, 24 May short-trip annex, 18 May PoE means) |
| Cross-border PoE volumes | `.../cross-border-movements/processed/cross_border__poe_passengers__static.csv` (full content quoted in the README above) | 7 PoEs, **4 357** mean daily passengers into Uganda |

**Reconciliation rule applied.** Cadences are never mixed. Where the INSP daily cumulative and WHO's weekly
"as of" figure cover the same Sunday they are *identical*: checked on 2026-07-26 (3 262 / 1 437) and on
2026-08-02 (WHO SitRep 12: 3 802 / 1 707, +540 cases and +270 deaths, +16.6 % and +18.8 %). Africa CDC is
used only for corroboration and for the two indicators INSP did not publish (national isolation load on
5–6 Aug); its briefs No. 79–82 reproduce INSP's national totals to the unit. Al Jazeera's
government-sourced figures for 30 July (3 442 / 1 521) are **not** used — WHO/INSP is more authoritative for
the same date — and the divergence is logged as a confounder.

**Two data-integrity decisions, both material.**

1. **The 2026-08-06 row of `DRC_numerical_data_daily.csv` is corrupt and is excluded.** It carries
   cases = 5, deaths = 53, recoveries = 3, suspected = 4, isolation = 2 — i.e. the scraper picked up
   non-cumulative cells from SitRep N°084. The authoritative values for reporting day 6 August are
   **4 120 / 1 887** (INSP SitRep N°084, corroborated by Africa CDC brief No. 81).
2. **The CSV's last row is dated 2026-08-08 but contains the reporting-day-7-August figures.**
   4 209 / 1 916 / 828 are exactly the values INSP SitRep N°085 publishes for the reporting day
   **7 August** and that Africa CDC brief No. 82 publishes for **reporting date 7 August** (including the
   828 recoveries). The date label is a publication-date artefact. Following the "trust the more
   authoritative source" rule, **`anchor_date` = 2026-08-07**.
   Similarly, the 595 in `national_suspected_cases_in_isolation` on that row is **Ituri's** occupancy
   (595 patients for 860 beds, 69 %), not the national load, which Africa CDC puts at **721 on 6 August**.
   The national isolation series therefore *rose* (674 → 694 → 721) and did not fall; this correction
   reverses the "capacity pressure easing" reading of the prior run.

---

## 2. Countries included / excluded

**Included — DRC (active).** Last confirmed cases notified **2026-08-07** (89 new: Ituri 73, North Kivu 12,
Haut-Uele 4). **53 of 140** health zones and 246 of 3 104 health areas across five provinces (Ituri 28/36,
North Kivu 12/34, Haut-Uele 6/13, Tshopo 6/23, South Kivu 1/34) after Gombari (Haut-Uele) and Bafwasende
(Tshopo) were reached on 5 August. Outbreak not closed.

**Included but FLAGGED — Uganda (formally closed 2026-07-28; closure now fully consolidated).**
`spread_summary.json` records Uganda as `status: "ended"` and Africa CDC briefs No. 71 and No. 74–82
(reporting dates 27 July → **7 August**) each state that Uganda's Ministry of Health declared the outbreak
over on 28 July 2026 and that its 20 cases / 2 deaths / 18 recoveries are retained *only* as historical
continental totals, "not included in DRC operational indicators" (brief No. 82). WHO's SitRep 12 (data as of
2 August) records Kampala's date of last case as 21 June with **42 days elapsed** — the full countdown is
now complete, which is new since the prior run.

Under my own inclusion rule ("active/ongoing transmission, **not formally closed**") Uganda fails the test
and would be dropped. I have nonetheless **kept Uganda in the CSV, explicitly flagged**, because (a) the
launching task names Uganda; (b) WHO continues to assess Uganda as at **high risk of reintroduction** from
the ongoing DRC outbreak along cross-border mobility corridors, and Africa CDC repeats in every brief of
4–7 August that preparedness must be maintained around Mahagi, Aru and Ariwara; (c) comparability with the
two prior runs; and (d) a re-introduction watch is more informative than silence. **Consumers who require
the strict "not formally closed" definition should drop the 40 Uganda rows.** For Uganda the only
meaningful regime change is now a re-introduction; the "42-day completion" route to `peak_decline` that the
28 July run allowed is closed, because the declaration *and* the 42 days both fell before this window.

**Excluded.**
- **France** — single imported case (ALIMA intensive-care physician, confirmed 24 June, recovered,
  discharged 4 July), `status: silent`, no secondary transmission. Excluded as a single
  imported/recovered case.
- **Germany** — single imported case: a humanitarian worker infected in Bunia, medevaced to Frankfurt
  (WHO data as of 12 July); no local chain. Excluded as a single imported case.
- **Kenya, South Sudan, Rwanda, Burundi** — preparedness / modelled-importation mentions only, no cases.
  Excluded.
- **EU/EEA** — ECDC's outbreak page (last updated 10 August) still assesses the likelihood of infection for
  people living in the EU/EEA as very low. No affected-country status.
- **South Kivu** is a *province*, not a country (57 days without a confirmed case at 5 August). Provincial
  quiescence does not change country inclusion.

---

## 3. Framing

- **Reporting week-ending = Sunday.** Verified against the newest situation-report dates: WHO's weekly
  external situation report **12** carries data **as of 2026-08-02 (Sunday)** and report 11 as of 26 July;
  predecessors are as of 19 July, 12 July, 5 July and 28 June — all Sundays. INSP publishes daily
  (SitRep N°085 for reporting day 7 August, published 8 August).
- 2026-08-11 is a Tuesday, so 2026-08-09 (Sunday) has already passed. **Horizons** (the next four Sunday
  week-endings on/after forecast_date): **+1 = 2026-08-16, +2 = 2026-08-23, +3 = 2026-08-30,
  +4 = 2026-09-06.**
- **Anchors.**
  - **DRC:** `anchor_date` **2026-08-07**, cumulative **4 209 confirmed cases / 1 916 confirmed deaths**
    (INSP SitRep N°085; 828 recoveries; crude CFR 45.5 %). `days_from_anchor` = 9 / 16 / 23 / 30.
  - **Uganda:** `anchor_date` **2026-07-28**, cumulative **20 confirmed cases / 2 confirmed deaths**, 0 new
    cases, 0 admissions, 0 active contacts, 18 recoveries, 2 482 persons tested (MoH dashboard as-of date;
    the dashboard has not moved for 10 days). `days_from_anchor` = 19 / 26 / 33 / 40.
- Each horizon is a **snapshot**: the regime at `horizon_date` compared with the anchor trajectory, not a
  cumulative "emerged by +k". Probabilities are therefore **not** forced monotone across +1→+4.

---

## 4. DRC — growth read with arithmetic

### 4.1 The daily series reconciles exactly, which lets the newest week be measured

Daily new confirmations from `spread_summary.json` (INSP narrative, reporting day) for 3–7 August:
72 + 99 + 80 + 67 + **89** = **407**. Cumulative check: 4 209 − 3 802 = **407**. Identical, so the newest
five days are internally consistent and contain **no harmonisation dump**.

Deaths for the same five days: 44 + 52 + 49 + 37 + 29 = 211 against a cumulative move of
1 916 − 1 707 = **209** (the 2-unit gap is the North Kivu provincial-vs-health-zone correction INSP applies
on 4 August, where 52 deaths were reported but the cumulative advanced 50).

### 4.2 Cases — the apparent turn of the week to 2 August has reverted

Weekly incidence at Sunday week-endings, on a **current-notification** basis (WHO's 272-case batch
component stripped from the week to 26 July, the only week for which the repo quantifies it):

| Week ending | Cumulative | New in week (raw) | New (current-notification) | Ratio | Cases/day |
|---|---|---|---|---|---|
| 2026-06-28 | 1 307 (WHO) | 259 | 259 | — | 37.0 |
| 2026-07-05 | 1 624 | 317 | 317 | 1.224 | 45.3 |
| 2026-07-12 | 1 963 | 339 | 339 | 1.069 | 48.4 |
| 2026-07-19 | 2 423 | 460 | 460 | 1.357 | 65.7 |
| 2026-07-26 | 3 262 | 839 | **567** | 1.233 | 81.0 |
| 2026-08-02 | 3 802 | 540 | 540 | 0.952 | 77.1 |
| **2026-08-09 (partial, 3–7 Aug)** | **4 209 @ 7 Aug** | **407 in 5 d** | **407 in 5 d** | **—** | **81.4** |

- **Three-week sequence of daily means: 81.0 → 77.1 → 81.4 cases/day.** The prior run's "first non-growth
  week of the outbreak" has been followed by a week running *back at* the 26 July level. Fitting a line to
  the three log weekly rates (ln 567 = 6.340, ln 540 = 6.292, ln 570 = 6.346, weekly run-rate basis) gives a
  slope of **+0.003/week**, i.e. r ≈ **+0.0004/day** and an **Rt proxy (Tg ≈ 14 d) of exp(0.006) = 1.01**.
  Doubling/halving time is effectively **undefined (infinite)**. This is a plateau, not a decline.
- **Partial-week run-rate ratio:** 81.4/77.1 = **1.056** (+5.6 %) → r = ln(1.056)/7 = **+0.0078/day**,
  Rt proxy = exp(0.109) = **1.12**, Td = 89 d.
- **7-day rolling, cumulative basis (the one window that points down):** 1–7 Aug = 4 209 − 3 674 = **535**
  against 25–31 Jul = 3 674 − 3 075 = **599** → 535/599 = **0.893** (−10.7 %/week), r = ln(0.893)/7 =
  **−0.0162/day**, Rt proxy = exp(−0.226) = **0.80**, halving time 43 d. But 172 of the 599 are the
  **inferred 28–29 July two-day lump** (no INSP report for those reporting days) and 24–25 July (102, 125)
  are the two highest days of late July, immediately after the 22 July dump. This window is therefore the
  least trustworthy of the three.
- **5-day-to-5-day (the one window that points up):** 3–7 Aug = 407 against 29 Jul–2 Aug = 86 + 73 + 69 +
  74 + 54 = **356** → 407/356 = **1.143** over a 5-day lag → 1.143^(7/5) = **1.206** (+20.6 %/week).
  Also gap-dependent (the 29 July figure is inferred).
- **The honest summary is the middle window:** on the only comparison that uses no inferred days
  (Sunday-aligned weekly means, 81.0 → 77.1 → 81.4/day), the case curve has been **flat for three weeks**
  with ±5 % noise. Over the same three weeks the *rate* stopped decelerating: doubling time went ~10–12 d
  (May–early June, INRB BEAST and Research Square preprints) → 23–25 d (late June–mid July) → **effectively
  infinite** now. Weekly log ratios for the last six weeks are +0.202, +0.067, +0.305, +0.209, −0.049,
  +0.054 → mean +0.131, **SD ≈ 0.130/week**, and the last two observations straddle zero.
- Cross-checks in the repo, all now behind the data: WHO log-linear fit 12 July **2.3 %/day** (Rt 1.38);
  Cori Rt on Richardson–Lucy reconstructed onsets **1.28 on 7 July**; the 30 July forecast-evaluation
  preprint judging **21 days** the longest defensible operational horizon (relevant to my +4).

**Provincial decomposition — the structure has rotated since the prior run.**

| Date | Ituri | North Kivu | Haut-Uele | Tshopo | National |
|---|---|---|---|---|---|
| 2 Aug | 39 | 18 | 1 | 0 | 58 |
| 3 Aug | 58 | 12 | 2 | 0 | 72 |
| 4 Aug | 85 | 10 | 4 | 0 | 99 |
| 5 Aug | ~61 | ~11 | ~7 | ~1 | 80 |
| 6 Aug | 42 | 11 | **13** | 1 | 67 |
| 7 Aug | 73 | 12 | 4 | 0 | 89 |

(5 August provincial split inferred from the day's laboratory positives — Ituri 70, NK 11, HU 7, Tshopo 1 —
which include re-samplings, so it is approximate; the national 80 is authoritative.)

- **Ituri's decline reverted.** The prior run read Ituri falling ~26 %/week off 39 confirmations on 2 August.
  Ituri then went 58 → 85 → ~61 → 42 → 73. Mean 3–7 Aug ≈ 319/5 = **63.8/day** against ≈ 59.7/day for
  27 Jul–2 Aug: **+7 %**, not −26 %. Ituri's share of cumulative cases is essentially flat (88.1 % on
  30 Jul → 87.1 % on 3–4 Aug) and WHO puts **87.9 % of cases and 84.8 % of deaths of the previous 21 days**
  in Ituri, with the Bunia–Nizi–Mongbwalu–Rwampara corridor alone at ~55 % of new cases and ten zones at
  ~84 %. The 39 of 2 August was a low outlier, not a trend.
- **North Kivu peaked and came off.** INSP records **week 31 (27 Jul–2 Aug) as North Kivu's highest week of
  the outbreak, 101 cases after 82 in week 30**. Daily NK for 3–7 Aug is 12, 10, ~11, 11, 12 ≈ **11.2/day
  (~78/week)**, i.e. **−22 %** on week 31. The prior run's "North Kivu compounding at 2.2x/week" has
  reversed — a genuine downward revision to `reacceleration`.
- **Haut-Uele is the new engine.** 1 → 2 → 4 → ~7 → **13** → 4 per day, with Gombari newly affected on
  5 August and WHO noting that "continued increases in Isiro and Wamba indicate that the outbreak is
  becoming increasingly established in Haut-Uele". Absolute volume is small (~6/day) but the province has
  **no standard treatment centre in any of its six affected health zones** (INSP, 7 Aug), contact follow-up
  of 53 %, and transmitted no alert, laboratory or IPC data at all for 7 August.
- **Tshopo re-expanded** (Bafwasende 5 Aug, after Kabondo and Wanie-Rukula in the week to 2 Aug), giving
  Kisangani-axis urban seeding.
- INSP's own verdict on 5 August is that reaching **two new health zones in two distinct provinces within
  24 hours** is "a geographic diffusion after several days of stability".

### 4.3 Deaths

| Week ending | Cumulative | New (raw) | New (current-notification) | Ratio | Deaths/day |
|---|---|---|---|---|---|
| 2026-06-28 | 377 (WHO) | 110 | 110 | — | 15.7 |
| 2026-07-05 | 521 | 144 | 144 | 1.309 | 20.6 |
| 2026-07-12 | 719 | 198 | 198 | 1.375 | 28.3 |
| 2026-07-19 | 967 | 248 | 248 | 1.253 | 35.4 |
| 2026-07-26 | 1 437 | 470 | **296** | 1.194 | 42.3 |
| 2026-08-02 | 1 707 | 270 | 270 | 0.912 | 38.6 |
| **2026-08-09 (partial, 3–7 Aug)** | **1 916 @ 7 Aug** | **209 in 5 d** | **209 in 5 d** | **—** | **41.8** |

- **Three-week sequence: 42.3 → 38.6 → 41.8 deaths/day.** Run-rate ratio 41.8/38.6 = **1.083**
  (+8.3 %) → r = ln(1.083)/7 = **+0.0114/day**, Rt proxy = exp(0.160) = **1.17**, Td = 61 d. Slope through
  the three log rates ≈ **−0.005/week**, r ≈ −0.0007/day, Rt proxy ≈ **0.99**. Deaths are flat, exactly as
  a flat case curve one to three weeks earlier implies.
- **7-day rolling:** 1–7 Aug = 1 916 − 1 621 = **295** against 25–31 Jul = 1 621 − 1 354 = **267** →
  **+10.5 %/week**, r = +0.0143/day, Rt proxy = **1.22** — the mirror image of the case-side 7-day window
  (−10.7 %), because the 28–29 July gap sits in the comparison base for both. The disagreement between the
  two 7-day windows is itself the reason not to read a turn out of either.
- **CFR (crude, cumulative):** 39.9 % (19 Jul) → 44.05 % (26 Jul) → 44.90 % (2 Aug) → **45.52 %** (7 Aug).
  Increment +4.14 pp → +0.85 pp → **+0.62 pp over 5 days (= +0.87 pp/week)**. So the collapse in the CFR
  increment that the prior run recorded has **stopped at ~+0.85 pp/week** rather than continuing toward zero.
- **Weekly deaths ÷ weekly cases:** 53.9 % (to 19 Jul) → 52.2 % (to 26 Jul, adj.) → 50.0 % (to 2 Aug) →
  **51.4 % (3–7 Aug)**. Flat, with a slight uptick — the "earlier detection" mechanism has stalled.
- **Recoveries:** 828 − 727 = **101 in 5 days (20.2/day)** against 20.6/day in the week to 2 August and
  16.3/day in the week to 26 July. Flat.
- **The last two days of the death series are soft and probably understated.** SitRep N°084 announces
  **15 new confirmed deaths on its cover but 42 in its key messages** while the cumulative advances 37;
  Radio Okapi reporting Ituri provincial data as at 6 August gives **47 deaths in 24 hours in Ituri alone**
  (35 community, 12 in centres), which exceeds the national figure. On 7 August only 29 deaths are recorded
  (21 new, 8 in treatment centres) while Haut-Uele transmitted nothing and North Kivu's IPC/burial reporting
  covered only 5 of its 11 health zones. Expect backfill into the week to 16 August.

**Read: both metrics are on a high-level plateau at ~80 cases/day and ~40 deaths/day, with Rt proxy ≈ 1.0
and no established turn in either direction.** Because deaths lag cases 1–3 weeks and because death
backfill is the noisiest component of this series, every death regime-change probability is set **below**
its case counterpart at the same horizon.

### 4.4 Leading indicators (INSP CSV + `npi_summary.json` + `pharma_summary.json`)

| Indicator | 20–26 Jul | 27 Jul–2 Aug | 3–7 Aug | Change |
|---|---|---|---|---|
| Validated suspected cases / day | 2 201/7 = **314.4** | 1 518/5 = **303.6** | (289+267+282)/3 = **279.3** | −3.4 % then **−8.0 %** |
| Alerts managed / day | 10 397/7 = **1 485.3** | 7 023/5 = **1 404.6** | 6 372/5 = **1 274.4** | −5.4 % then **−9.3 %** |
| 24-h alert-investigation rate (national) | 79.5–87.4 % | 78.7–92.0 % | 82.3, 65.6, 90.3, 93.8, 68.8 % | **erratic; two sub-70 % days** |
| **Ituri** 24-h investigation rate | 64.0–81.9 % | 66.6–86.1 % | 61.9, **49.0**, 76.9 % | **deteriorating in the epicentre** |
| National isolation load | 722–773 | 690–760 | 717, 674, 694, **721** | **rising again** (Africa CDC) |
| Ituri occupancy | — | 707/1 050 (67.3 %, WHO 2 Aug) | 468/833 → 488/833 → **595/860 (69 %)** | **rising; Rwampara/ISTM/Nizi saturated, Bambu/Nizi/Logo extensions requested** |
| Contacts under follow-up | 15 440 → 15 498 | 17 472 → 18 508 | **18 886 (5 Aug) → 17 896 (7 Aug)** | levelling off |
| Contact follow-up coverage | 77.8–78.2 % | 75.3–80.1 % | 77.7 % → **83.4 %** | **best of the outbreak**, still below 85/95 % |
| Community deaths / validated suspected | 28.8–33.7 % | 25.1–44.7 % | 35.3, 33.3, **28.0 %** | **falling** |
| Community deaths / confirmed deaths | — | 63 % (2 wks to 30 Jul) | 66.7, 71.2, 67.3 %; **67 % week to 7 Aug** (Kaseya) | **not improving** |

Four readings follow. **First, the front of the pipeline is genuinely shrinking**: validated suspected cases
−8.0 % and alerts −9.3 % on the previous week, on top of −3.4 % and −5.4 % the week before. **Second, that
shrinkage is at least partly a detection failure, not a transmission fall** — Ituri's own 24-h investigation
rate fell to **49.0 % on 4 August**, Haut-Uele filed no alert table on 5 August and nothing at all on
7 August, and Tshopo reported no alert dated 4 August. This is the exact reverse of the prior run's finding
that "detection effort improved while counts fell", and it is the single biggest reason my `peak_decline`
mass is *lower* than the prior run's. **Third, capacity pressure is increasing, not easing**: the national
isolation load rose 674 → 721, Ituri occupancy rose to 595/860, and the CTEs of Rwampara, ISTM and Nizi are
saturated (Africa CDC recorded up to 233 % saturation for confirmed cases at Nizi/ISTM/Bambu on 4 August)
with extensions requested for Bambu, Nizi and Logo — despite the 120-bed Rwankole CTE opening on 4 August.
**Fourth, the two genuinely favourable indicators are contact follow-up (83.4 % on 7 August, the best of the
outbreak, on a falling denominator) and the community-death share of validated suspected cases (28.0 %).**

**Column-label errors carried forward.** `national_suspected_cases_under_investigation` matches INSP's
*contacts seen in the previous 24 hours* value for value (14 050 on 2 Aug, 14 300 on 3 Aug, 13 393 on 4 Aug,
14 673 on 5 Aug); `national_cumulative_suspected_cases` is the *daily* validated-suspected count, not a
cumulative (270 on 4 Aug). Neither is what its name says.

---

## 5. DRC — confounders that can mimic (or mask) a turn

1. **Responder strikes, now realised inside the anchor window.** A **strike with demonstration by the
   hygienists of the CTE CME in Bunia on 5 August interrupted or slowed admissions**, with "only a timid
   resumption of work" (INSP). On **6 August dozens of health workers, including nurses caring for Ebola
   patients, protested outside the Ituri governor's office and abandoned several health facilities** (AP via
   ABC News and Al Jazeera), and Al Jazeera reports walkouts recurring nationwide since mid-July, after the
   3 August Mongbwalu hospital blockade and the halving of the daily premium from US$25 to US$12. 6 August
   is the lowest case day (67) and one of the two soft death days of the five. **A strike week manufactures a
   false plateau and the catch-up week a false re-acceleration.** This is a two-sided confounder sitting
   directly across the anchor and horizon +1.
2. **Missing and partial provincial reporting.** No INSP report for reporting days 28–29 July (172 of the
   week-to-2-August total is an inferred lump); Haut-Uele filed no alert table on 5 August and no alert,
   laboratory or IPC data at all on 7 August; North Kivu's laboratory reporting was incomplete on 6 and
   7 August and its IPC/burial reporting covered 5 of 11 zones; Ituri's burial reporting covered 10 of 29
   zones (34 %) on 7 August. Falls in alerts and validated suspected cases are therefore partly missing
   provinces.
3. **Batch reporting / harmonisation.** WHO quantified it once: 272 of 839 cases (32 %) and 174 of 470 deaths
   (37 %) in the week to 26 July were retrospective reconciliation. WHO explicitly attributes the "markedly
   lower proportional increases" of the week to 2 August (16.6 % / 18.8 %) to the *absence* of a comparable
   dump. Africa CDC made the same error in reverse (Al Jazeera, 30 July: the ~50 % weekly death rise
   "reflected a backlog"). No dump is present in 3–7 August, but several are queued.
4. **Right-truncation and internal inconsistency in the newest reports.** WHO shades the most recent
   epidemiological week as incomplete. INSP repeats through 4 August that fluctuations over weeks 26–31
   "must be interpreted with caution because of notification delays and the progressive consolidation of the
   data", and its curve rests on only 3 066 of 3 874 confirmed cases with onset date and vital status
   (3 August). The 5 August report gives 1 851 deaths in its provincial table against 1 850 elsewhere,
   denies any new geographic extension while its own highlights report two new zones, and compares the day's
   80 cases with "85 the previous day" where 99 had been published. The 6 August report announces 15 new
   deaths on its cover and 42 in its key messages, and 93.8 % alert verification against a 27.8 %
   investigation rate. Africa CDC states on 6 August that it carried the contacts denominator forward for
   want of an update and that health-worker figures (stuck at 154) require reconciliation.
5. **Death backfill.** 63 % of confirmed deaths in the two weeks to 30 July, 66.7–71.2 % on 3–5 August and
   **67 % in the week to 7 August** occurred outside treatment centres and are confirmed post-mortem days
   later. Ituri provincial data for 6 August (47 deaths, 35 community) exceed the national figure published
   for the same day. Death-series week boundaries are soft in both directions.
6. **WHO-vs-government figure divergence** (~160 cases / 66 deaths on 30 July). Which series a downstream
   reader uses changes the weekly ratio materially.
7. **Ascertainment can move the reported curve without transmission changing, in both directions.** WHO's
   standing caveat is that true burden is 2–4x official (STAT/AP) or "more than double" (WHO DG via
   Al Jazeera); Africa CDC's Kaseya says 60–70 % of new cases arise outside monitored contacts (WHO-sourced
   reporting says 80 %) and that DRC contact lists average ~10 contacts per patient against >40 in Uganda,
   which makes any coverage percentage a weak indicator. North Kivu's provincial CFR of 67.0–68.8 % against
   Ituri's ~41.7 % implies severe under-ascertainment there; Haut-Uele's is worse. Any improvement in
   detection in Haut-Uele/Tshopo/North Kivu would read as `reacceleration` with no change in transmission.
8. **Detection ceiling (argument now neutral, not weak).** The 17 July medRxiv reading — flat cases plus a
   *rising* death:case ratio implies saturated detection rather than a turn — was weakened in the prior run
   by falling death:case and falling occupancy. Both have now stopped moving favourably (death:case 50.0 %
   → 51.4 %; isolation load 674 → 721; Ituri investigation rate to 49.0 %). The detection-ceiling reading of
   the three-week plateau is therefore live again.
9. **Timeline revision.** WHO stated on 10 August, on genomic grounds, that the outbreak **began in February
   2026**, not around the 15 May declaration, with early cases misattributed to malaria and typhoid. That
   makes the epidemic ~6 months old rather than ~3, which shifts prior expectations of where a natural peak
   should sit — but no revised case count or exact date is given, so it cannot be quantified here.
10. **Possible response step-change, unquantified.** A presidential crisis meeting on 5 August with the WHO
    Director-General and the Africa CDC Director-General agreed free healthcare, workforce stabilisation, a
    village-centred response, and accelerated vaccine and therapeutic development; the 120-bed Rwankole CTE
    opened on 4 August; PARTNERS enrolment reached **60** participants and EBO-PEP **41** at 5 August, up
    from a combined 22 on 1 August. No budget, timetable or implementing authority is reported for the
    free-care commitment, and there is still **no licensed BDBV vaccine and no vaccination campaign** — only
    protocol preparation and Phase 1 trials. None of this can plausibly bend the curve inside four weeks,
    but it raises the variance.
11. **No mobility layer covers the forecast window.** The newest are April 2026 Flowminder relocations, the
    24 May short-trip annex and 18 May PoE means (manifest `checked_at` 2026-07-27), so no behavioural signal
    can corroborate or refute the plateau.

---

## 6. DRC — regime definitions used, and the balance of forces

**Why the definitions need stating.** The anchor regime is itself a **near-plateau with residual drift**
(three weeks flat at ~80 cases/day; Rt proxy ≈ 1.0–1.1; five-week trend still +14 %/week; INSP and WHO both
still classifying the outbreak as "sustained transmission" / "expansion phase" with geographic diffusion
from 48 → 51 → 53 zones). When the current state is flat, `continued_trend` and `plateau` risk collapsing
into the same numerical outcome, so I separate them explicitly:

- `continued_trend` — the present dynamic persists: high-level fluctuating incidence roughly within
  0.85–1.20x the anchor run-rate, with the sawtooth intact, residual mild upward drift, continuing
  geographic extension, and official language unchanged.
- `plateau` — a **confirmed, unambiguous level-off**: horizon-week incidence within ~±10 % of the anchor rate
  *with* the multi-week drift extinguished, the fluctuation band narrowing, no further new health zones, and
  WHO/INSP language shifting from expansion to stabilisation. Also absorbs rise-then-fall-back and
  fall-then-rebound paths.
- `peak_decline` — horizon-week incidence ≤ ~0.80x the anchor rate (≤ ~65 cases/day) **and** two or more
  consecutive declining weeks, i.e. week 31 or 32 established as the peak with a sustained fall after it.
- `reacceleration` — horizon-week incidence ≥ ~1.25x the anchor rate (≥ ~100 cases/day, ~710/week) or
  resumed growth of ≥ +15 %/week over two weeks; includes ascertainment-driven jumps in
  Haut-Uele/Tshopo/North Kivu and any new harmonisation dump.

The `continued_trend` / `plateau` boundary is the most judgement-laden element of this forecast and is
flagged as such.

**For a turn down (`peak_decline`)**
- The front of the pipeline is contracting for a second week: validated suspected cases −8.0 %, alerts
  −9.3 %, both on top of −3.4 % / −5.4 % the week before.
- Contact follow-up reached **83.4 %** on 7 August — the best of the outbreak — on a *falling* denominator
  (18 886 → 17 896), which is the classic pre-peak signature.
- Community deaths fell to **28.0 %** of validated suspected cases.
- The rate has decelerated monotonically for two months: doubling time ~10–12 d → 23–25 d → effectively
  infinite. Rt proxy on the three-week fit is 1.01.
- North Kivu's week 31 is now a *past* peak (101 → ~78/week, −22 %).
- Susceptible depletion in the concentrated foci: the Bunia–Nizi–Mongbwalu–Rwampara corridor carries ~55 %
  of new cases and ten zones ~84 %; INSP's own five-hotspot argument implies a curve that can bend fast once
  foci saturate.
- Capacity and therapeutics scaled inside the anchor week: 120-bed Rwankole CTE (4 Aug), PARTNERS 60 /
  EBO-PEP 41 participants, presidential policy package (5 Aug), village-centred strategy.
- On WHO's revised February start date the epidemic is ~6 months old by +4, well into the range where
  filovirus outbreaks in this region turn.

**Against a turn (`continued_trend`)**
- **The last week went up, not down.** 81.4 cases/day and 41.8 deaths/day against 77.1 and 38.6. There is
  no downward leg for a "peak-then-sustained-decline" to be built on at +1.
- The prior run's two structural pillars have both reverted: Ituri is not falling 26 %/week (≈ +7 %), and
  detection effort in Ituri *deteriorated* (24-h investigation rate 81.5 % → 61.9 % → **49.0 %** → 76.9 %).
- Capacity pressure is rising again (isolation 674 → 721; Ituri 595/860; Rwampara/ISTM/Nizi saturated,
  up to 233 % saturation for confirmed cases at Nizi/ISTM/Bambu).
- Geographic diffusion resumed: 51 → **53** zones, two new zones in two provinces in a single 24 h on
  5 August, which INSP itself calls a diffusion after several days of stability.
- Community deaths as a share of *confirmed deaths* are **not** improving (63 % → 67 % → 74 % in the Ituri
  snapshot), and 60–80 % of new cases arise outside monitored contacts.
- Official assessments are unchanged: INSP on 3 and 4 August, "sustained transmission with a high level of
  viral circulation"; WHO on 2 August, the outbreak "continues to expand rapidly", "remains in an expansion
  phase despite an increasingly robust response", now the largest BDBV outbreak ever and the second largest
  Ebola outbreak in history.
- Response degradation is live: strikes on 5 and 6 August, three months of arrears, premium halved, no
  standard CTE in any of Haut-Uele's six affected zones, essential-medicine shortages, free-care directive
  unfunded.
- Historical precedent in this very series: the week to 12 July grew only 1.069x and was immediately
  followed by 1.357x. One flat or one rising week means little; weekly SD is ≈ 0.13 in log space.
- No pharmaceutical lever can act within four weeks (no licensed BDBV vaccine; ~101 trial participants
  against ~570 cases/week).

**For `reacceleration`**
- **Haut-Uele is establishing**: 13 confirmations on 6 August against 1–4/day before, Gombari newly
  affected, WHO explicitly noting continued increases in Isiro and Wamba, and a province with **no standard
  treatment centre in any of its six affected zones**, 53 % contact follow-up and days of no reporting at
  all. A detection catch-up there alone could add 15–25 cases/day.
- **Tshopo/Kisangani urban seeding**: Bafwasende (5 Aug) after Kabondo and Wanie-Rukula, on the
  Bunia–Komanda–Mambasa–Nia-Nia–Kisangani corridor.
- **North Kivu's reported curve has room to rise on ascertainment alone** — provincial CFR 67.0 % against
  Ituri's ~41.7 %, intra-CTE mortality 39 %, and a fresh acceptance collapse (Butembo coffin opened 31 July,
  Beni ambulance stoned 1 August, Crinovic hospital and Zawadi health post burned 30 July–1 August, both
  outlets drawing the 2018–20 comparison).
- **Queued backfill**: the 6 August death figure (15 on the cover, 42 in the key messages, +37 in the
  cumulative) against Ituri's own 47; the 7 August total with Haut-Uele silent; frontline-personnel and
  health-worker counts flagged by Africa CDC as requiring reconciliation.
- **Post-strike catch-up** after the 5–6 August walkouts.
- The bar is a *marked* upward change on a baseline that is now only ~0 to +6 %/week, so the bar is low.

**Timing logic.** +1 is 9 days from the anchor and covers the week 10–16 August, of which nothing is in the
repo. A `peak_decline` at +1 would require the weeks to 9 and 16 August both clearly below the week to
2 August, and the week to 9 August is running **above** it — hence `peak_decline` is only 0.06 at +1. A
second consecutive flat week is the single most likely non-trend outcome, so `plateau` is 0.28 at +1.
`peak_decline` then rises to 0.20 by +4 as room appears for two declining weeks to accumulate.
`reacceleration` rises from 0.11 to 0.17, tracking the Haut-Uele/Tshopo diffusion clock and the widening
variance. `plateau` is deliberately **non-monotone-flat then falling** (0.28, 0.28, 0.27, 0.25) because a
plateau observed at +1/+2 either consolidates, converts to decline or breaks upward by +4.

**Quantitative sanity check.** Model next week's log growth in weekly incidence as
g₁ ~ N(μ = −0.02, σ = 0.158) (σ² = 0.130² process noise + 0.090² uncertainty on μ; drift −0.02/week for
mild net downward pressure), with cumulative variance k·σ_proc² + k²·σ_μ² at +k, and thresholds
ln 1.25 / ln 1.30 / ln 1.35 / ln 1.40 for `reacceleration` and ln 0.80 / ln 0.75 / ln 0.70 / ln 0.65 for a
decline, the decline tail discounted by 0.55 / 0.75 / 0.85 / 0.90 for the "sustained" requirement and the
residue falling to `plateau`, plus a flat 0.03–0.05 discrete hazard of a harmonisation-dump /
detection-catch-up jump, and a "consolidation" probability of 0.30 / 0.35 / 0.38 / 0.38 splitting the central
band between `plateau` and `continued_trend`:

| +k | sd | P(reacc) | P(peak_decline) | P(plateau) | P(continued) |
|---|---|---|---|---|---|
| +1 | 0.158 | 0.112 | 0.052 | 0.280 | 0.556 |
| +2 | 0.257 | 0.170 | 0.118 | 0.274 | 0.437 |
| +3 | 0.352 | 0.193 | 0.162 | 0.263 | 0.383 |
| +4 | 0.444 | 0.204 | 0.185 | 0.245 | 0.366 |

Rounded, and trimmed slightly on `reacceleration` (whose 0.17–0.20 raw values overweight a *marked* upward
break on evidence that is mostly small-province and ascertainment-driven) with the mass moved to `plateau`
and `peak_decline`:

**0.11 / 0.06 / 0.28 / 0.55 · 0.16 / 0.12 / 0.28 / 0.44 · 0.16 / 0.17 / 0.27 / 0.40 · 0.17 / 0.20 / 0.25 / 0.38.**

---

## 7. Uganda — read with arithmetic

**Anchor (2026-07-28):** cumulative **20 confirmed cases, 2 confirmed deaths**, 0 new cases, 0 current
admissions, 0 active contacts, 821 of 831 listed contacts having completed 21-day follow-up, 18 recoveries,
2 482 persons tested. **Outbreak declared over by the Ministry of Health on 2026-07-28; the full 42 days
since the last confirmed case elapsed by 2 August (WHO SitRep 12).**

- **Cumulative test positivity:** 20/2 482 = **0.806 %** (Africa CDC: 1.2 % on 1 787 samples at 2 July,
  0.89 % on 2 242 at 13 July) — falling positivity as volume grew.
- **Incidence:** 20 cases over 15 May – 21 June (38 days), then **0 new cases on every one of the 37 days
  22 June – 28 July** in the MoH case series. Last non-zero day 21 June (the DRC–Uganda truck driver,
  symptomatic 15 June, entered 19 June, isolated 20 June at Mulago). r = 0; observed Rt of the local chain
  is 0; doubling/halving time undefined.
- **Clock:** 37 days since last case at the anchor, **51 days at forecast_date**, 77 days at +4.
- **Dashboard caveat (now stronger).** The 2026-07-21 and 2026-07-28 snapshot rows are identical in all 16
  fields — including `total_persons_tested` 2 482 and `travellers_screened` 5 465 — and the metadata now
  reads **"Updated 10 days ago"** (it read "7 days ago" at the last run). The dashboard has recorded **no new
  tests for at least 17 days**. So the probability that a re-introduction is promptly *reported* — which is
  what this forecast scores — is lower than the probability that one occurs.

**Importation pressure (quantified from the repo).**
- `cross_border__poe_passengers__static.csv`: 7 PoEs, **4 357 mean daily passengers into Uganda**
  (Kamango/Busunga 1 308; Mutwanga/Mpondwe 1 047; Mahagi/Goli 593; Aru/Vurra 566; Ariwara/Odramacaku 448;
  Boga/Ntoroko 264; Binza/Busanza 131). The three affected, border-adjacent DRC zones Africa CDC names in
  every brief of 4–7 August (Mahagi, Aru, Ariwara) alone carry **1 607 passengers/day** into Uganda.
- The DRC epidemic is now **7.0x** the size at which the WHO SEIRD model was calibrated (4 209 cases at
  7 Aug vs 598 at 8 June) and spans 53 health zones. WHO (26 July, repeated 2 August) flags sustained
  transmission along the **Ariwara–Aru–Mahagi corridor toward West Nile** and the Bunia–Nizi–Mahagi,
  Bunia–Tchomia (Lake Albert) and Beni–Kasindi cross-border routes.
- **Model hazard.** WHO stochastic SEIRD (Lancet ID, 25 June): 12-week importation probability for Uganda
  **94.2 %** → weekly hazard 1 − (1 − 0.942)^(1/12) = 1 − exp(ln 0.058 / 12) = 1 − exp(−0.2373) =
  **0.211/week**.
- **Empirical hazard.** **0 importations detected in the 47 days (6.7 weeks) 22 June – 7 August.** Jeffreys
  Beta(0.5, 0.5) posterior with 0/7: mean weekly hazard 0.5/8 = **0.063**; 95 % upper bound
  1 − 0.05^(1/7) = 1 − exp(−0.4279) = **0.348**.
- **Central estimate ≈ 0.085/week**, between the empirical 0.063 and the modelled 0.211, weighted toward the
  empirical (seven zero weeks with screening in place, two border mobile laboratories at Bwera and Arua,
  7-1-7 readiness) but nudged up because the DRC epidemic keeps growing, because border-adjacent DRC zones
  became affected only in mid-July, and because Uganda's response posture has stood down.
  From forecast_date: +1 = 5 days (0.71 wk) → 1 − 0.915^0.71 = **0.061**; +2 = 12 days (1.71 wk) →
  **0.141**; +3 = 19 days (2.71 wk) → **0.214**; +4 = 26 days (3.71 wk) → **0.281**. Net of a ~5-day
  detection-and-reporting lag (effective 0.0 / 1.0 / 2.0 / 3.0 weeks) → 0.00 / 0.085 / 0.163 / 0.234, plus
  ~0.02–0.03 for an already-seeded undetected importation → ~0.03 / 0.11 / 0.18 / 0.26, then trimmed for the
  frozen dashboard (an event may occur without appearing in the reported series by the horizon) and floored
  above zero at +1 → **0.06 / 0.10 / 0.15 / 0.20**.
- **Conditional on a detected importation**, P(single contained case with no onward spread) ≈ 0.55 →
  `plateau`; P(sustained onward transmission) ≈ 0.33 → `reacceleration`; P(flare that clearly peaks and
  declines inside the window) ≈ 0.12 → `peak_decline`. Uganda's earlier chain did generate secondary
  transmission (5 locally acquired of 20; 4 health-worker infections), but a chain seeded early in the
  window will not yet *look* sustained at +1/+2, so early horizons load onto `plateau` and the mix shifts
  toward `reacceleration` at +3/+4.

**Regime definitions used for Uganda** (necessary because a plateau at exactly zero is indistinguishable
from continued quiescence, and the country is closed):
- `continued_trend` = zero-incidence quiescence persists; the outbreak stays closed.
- `reacceleration` = renewed **sustained** transmission — a re-introduction generating onward cases.
- `plateau` = the curve steps off zero to a very low non-zero level and flattens — a single detected
  re-introduction contained with no onward spread.
- `peak_decline` = a flare that clearly peaks and then declines within the window. **The alternative route
  the 28 July run allowed — formal establishment of sustained decline via 42-day completion — is closed:
  both the declaration (28 July) and the 42-day mark (2 August) fell before this window.**

**Uganda deaths.** Confirmed deaths have stood at 2 since Africa CDC's 28 May report — no new death for
~10 weeks. Uganda's outcome mix is 18 recoveries of 20 cases (CFR 10.0 %) against DRC's 45.5 %. A
death-regime change requires a new case *and* survival of the 1–2-week illness-to-death interval, so
P(death change) ≈ P(case change) × ~0.3–0.4. The floor of 0.01 per component is not zero because of a
**live bookkeeping route**: WHO counts Uganda at 21 cases / 3 deaths (including 1 probable) while
MoH/Africa CDC count 20 / 2, so a reconciliation could move the reported death count with no transmission
at all.

---

## 8. Probabilities and the reasoning per cell

**DRC, cases** — `continued_trend` **0.55 → 0.44 → 0.40 → 0.38**; aggregate change
**0.45 → 0.56 → 0.60 → 0.62**. `plateau` **0.28 → 0.28 → 0.27 → 0.25** (the modal *change* at every
horizon: a confirmed level-off is what a three-week-flat curve with Rt proxy 1.01 most plausibly converts
into). `peak_decline` **0.06 → 0.12 → 0.17 → 0.20** — small at +1 because the most recent week rose
(81.4 vs 77.1 cases/day), so there is no downward leg to build a peak on, and because the pipeline
contraction that would support a fall is confounded by Ituri's investigation rate falling to 49.0 % and by
Haut-Uele/Tshopo non-reporting. `reacceleration` **0.11 → 0.16 → 0.16 → 0.17**, driven by Haut-Uele
establishing (13 cases on 6 August, no standard CTE in six affected zones), Tshopo/Kisangani seeding,
North Kivu's ascertainment gap (CFR 67.0 %) with a fresh acceptance collapse, queued backfill and
post-strike catch-up.

**DRC, deaths** — `continued_trend` **0.60 → 0.50 → 0.44 → 0.41**; aggregate change
**0.40 → 0.50 → 0.56 → 0.59**, below the case figures at every horizon (0.40 ≤ 0.45; 0.50 ≤ 0.56;
0.56 ≤ 0.60; 0.59 ≤ 0.62) to respect the 1–3-week case-to-death lag. `plateau` 0.25 → 0.24 mirrors the
case-side plateau arriving a week later; `peak_decline` 0.05 → 0.19 lags the case side by roughly one
horizon; `reacceleration` 0.10 → 0.16, sustained by the unresolved 6 August death count (15 vs 42 vs +37,
against Ituri's own 47), 67 % of deaths occurring in communities in the week to 7 August, the demonstrated
habit of attaching earlier deaths retrospectively, and North Kivu's 39 % intra-CTE mortality.

**Uganda, cases** — `continued_trend` **0.94 → 0.90 → 0.85 → 0.80**; aggregate change
**0.06 → 0.10 → 0.15 → 0.20**, tracking a ~0.085/week re-introduction hazard net of reporting lag. Within
it, `plateau` (a single contained re-introduction) 0.04 → 0.10 and `reacceleration` (sustained renewed
transmission) 0.01 → 0.07, the mix shifting toward `reacceleration` at the far horizons because a chain
seeded early has time to declare itself. `peak_decline` 0.01 → 0.03. These are *reported*-curve
probabilities: with the dashboard frozen for 10+ days and no new tests recorded for 17 days, an unreported
re-introduction is a live possibility this forecast deliberately does not score.

**Uganda, deaths** — `continued_trend` **0.97 → 0.96 → 0.94 → 0.92**; aggregate change
**0.03 → 0.04 → 0.06 → 0.08**, always well below the case values (0.03 ≤ 0.06; 0.04 ≤ 0.10; 0.06 ≤ 0.15;
0.08 ≤ 0.20), reflecting Uganda's 10 % CFR plus the WHO-vs-MoH 3-versus-2 bookkeeping route.

Nothing is set at 0.00 or 1.00.

**Change versus the 2026-08-04 prior, and why.** DRC case `any_substantial_change` falls slightly
(0.50 → 0.45 at +1; 0.64 → 0.62 at +4) but its **composition changes a lot**: `peak_decline` is cut roughly
in half at every horizon (0.10/0.20/0.26/0.30 → 0.06/0.12/0.17/0.20) and `reacceleration` is raised
(0.12 flat → 0.11/0.16/0.16/0.17). Four new facts drive this:
(i) **the newest five days (407 cases, 81.4/day) put incidence back at the 26 July level**, so the week to
2 August's −4.8 % was noise, not the start of a fall — the three-week sequence is 81.0 → 77.1 → 81.4/day,
Rt proxy 1.01;
(ii) **Ituri's supposed −26 %/week reverted** (39 → 58 → 85 → 42 → 73/day; ≈ +7 % on the week) and
**Ituri's own 24-h alert-investigation rate fell to 49.0 %**, so the prior run's decisive argument —
"detection effort improved while counts fell" — no longer holds;
(iii) **capacity pressure is rising, not easing**: the 595 the CSV shows for the anchor is Ituri's occupancy,
not the national load, which Africa CDC puts at 721 and rising, with Rwampara/ISTM/Nizi saturated;
(iv) **geographic diffusion resumed** (51 → 53 zones, two new zones in two provinces in 24 h) with
Haut-Uele establishing and Tshopo re-expanding.
Partly offsetting: North Kivu's week 31 is now a past peak (−22 %), the alert/suspected-case pipeline is
contracting for a second week, and contact follow-up hit 83.4 %. Uganda's aggregate is revised down
(prior run's 0.12 for 16 August and 0.23 for 30 August → 0.06 and 0.15) because a seventh consecutive zero
week lowers the empirical hazard to 0.063/week, the 42-day countdown is fully complete, and the dashboard
has been frozen for 10+ days.

---

## 9. Leading indicators to watch before the next run

1. **Ituri daily confirmations**: 39 → 58 → 85 → ~61 → 42 → 73. Two consecutive weeks with a mean below
   ~50/day would finally establish a real Ituri peak; a mean above ~75/day restores `continued_trend` and
   feeds `reacceleration`.
2. **Ituri's 24-h alert-investigation rate** (81.5 % → 61.9 % → **49.0 %** → 76.9 %). Any fall in
   confirmations while this stays below ~70 % is a detection artefact, not a turn. Conversely a fall in
   confirmations *with* the rate above ~85 % would be the strongest single sign of a genuine peak.
3. **Haut-Uele**: daily confirmations (1 → 13 → 4), whether a standard CTE appears in any of the six
   affected zones, whether it files alert/laboratory/IPC data at all, and its contact follow-up (53 %).
   A sustained 15–25/day there alone would break the national plateau upward.
4. **Tshopo / Kisangani**: whether Bafwasende, Kabondo and Wanie-Rukula generate second-generation cases on
   the Nia-Nia–Kisangani axis.
5. **The batch component.** Read WHO's next weekly report for the "identified through retrospective data
   reconciliation" figure *before* computing any week-over-week ratio. For the week to 26 July it was the
   difference between −36 % and −4.8 %.
6. **The pay dispute.** Whether the 5–6 August Bunia strike and facility abandonment continued into the week
   to 16 August, and whether the US$25 → US$12 premium cut and the three months of arrears were resolved.
   A strike week manufactures a false plateau; the catch-up week a false re-acceleration.
7. **National isolation load and occupancy** (674 → 694 → 721; Ituri 595/860, Rwampara/ISTM/Nizi saturated).
   If the load falls while confirmations fall, the turn is real; if it keeps rising while confirmations
   fall, the flattening is a capacity/detection artefact.
8. **Contact follow-up** (83.4 % of 17 896 on 7 August). Coverage crossing ~90 % while the absolute number
   keeps falling would be the clearest approach-to-peak signal available in this series.
9. **The death-side backlog**: reconciliation of the 6 August figure (15 on the cover, 42 in the key
   messages, +37 in the cumulative, against Ituri's own 47), and whether the community share of confirmed
   deaths falls below ~60 %.
10. **Uganda**: any new confirmed case; whether the MoH dashboard resumes moving (`total_persons_tested`
    stuck at 2 482 since at least 21 July); and any alert at Mahagi/Goli, Aru/Vurra or Ariwara/Odramacaku.

## 10. Key uncertainties

- **The three 7-day windows disagree in sign.** Cumulative-basis 1–7 Aug vs 25–31 Jul gives −10.7 % for
  cases and +10.5 % for deaths; the Sunday-aligned run-rate comparison gives +5.6 % and +8.3 %; the
  5-day-to-5-day comparison gives +20.6 %. The disagreement is driven entirely by the **missing 28–29 July
  reporting days**, 172 of whose cases are an inferred lump. I have anchored on the Sunday-aligned window
  because it uses no inferred days, but this is the single largest source of error in the read.
- **The anchor's own last two days are strike-affected.** 5 August (hygienists' strike at CTE CME Bunia) and
  6 August (protest outside the governor's office, several facilities abandoned) are the days with the lowest
  case count (67) and the most inconsistent death count of the five. Both the 5-day total of 407 and the
  209 deaths could be understated.
- **The 6 August death count is irreconcilable in-repo** (15 vs 42 vs +37 nationally, against 47 in Ituri
  alone), so the death anchor level is soft by up to ~10–15 units.
- **North Kivu's and Haut-Uele's true sizes are unknown.** Provincial CFRs of 67.0 % (NK) against Ituri's
  ~41.7 % imply severe under-ascertainment; a detection improvement would read as `reacceleration` with no
  change in transmission. Haut-Uele has no standard CTE in any affected zone and reports intermittently.
- **WHO's 10 August revision of the outbreak's start to February 2026** materially lengthens the epidemic's
  age but comes with no revised counts or exact date, so it cannot be quantified.
- **The response step-change is unpriced.** The 5 August presidential package (free care, village-centred
  response, workforce stabilisation), the 120-bed Rwankole CTE and the trial scale-up (PARTNERS 60 /
  EBO-PEP 41) all raise variance but have no budget, timetable or coverage data attached, and there is no
  licensed BDBV vaccine.
- **WHO-vs-government divergence** (~160 cases / 66 deaths on 30 July) means the *level* of the series
  depends on the source, and so does any ratio computed across sources.
- **The `continued_trend` / `plateau` boundary is judgement-laden** because the anchor regime is already
  near-flat; readers who define `plateau` purely as |net change| < 10 % should merge my `continued_trend`
  and `plateau` masses for the central band.
- **My +4 horizon exceeds the defensible range identified in-repo.** The 30 July forecast-evaluation
  preprint concludes that 21 days, not 28, is the longest routine operational horizon supportable by this
  outbreak's mature history; +4 (30 days from anchor) should be read with correspondingly wide humility.
- **Uganda's importation hazard is bracketed only loosely** (0.063/week empirical vs 0.211/week modelled, a
  factor of 3.3), the basis of its 28 July declaration remains contested in-repo, and its post-declaration
  surveillance intensity is undocumented — the dashboard has recorded no new test for 17 days.
- **No mobility data covers the forecast window.** Newest layers: April 2026 relocations, 24 May short-trip
  annex, 18 May PoE means.
- The anchor is 4 days stale for the DRC and 14 days stale for Uganda relative to forecast_date.

## 11. Self-check

- `continued_trend + any_substantial_change = 1` at all 16 (country, metric, horizon) cells. Verified
  exactly.
- `any_substantial_change = plateau + peak_decline + reacceleration` at all 16 cells. Verified exactly:
  DRC cases 0.28+0.06+0.11=0.45, 0.28+0.12+0.16=0.56, 0.27+0.17+0.16=0.60, 0.25+0.20+0.17=0.62;
  DRC deaths 0.25+0.05+0.10=0.40, 0.26+0.09+0.15=0.50, 0.26+0.15+0.15=0.56, 0.24+0.19+0.16=0.59;
  Uganda cases 0.04+0.01+0.01=0.06, 0.06+0.01+0.03=0.10, 0.08+0.02+0.05=0.15, 0.10+0.03+0.07=0.20;
  Uganda deaths 0.01+0.01+0.01=0.03, 0.02+0.01+0.01=0.04, 0.03+0.01+0.02=0.06, 0.04+0.01+0.03=0.08.
- All probabilities in [0, 1], two decimals, none equal to 0.00 or 1.00.
- Death regime-change ≤ case regime-change at every horizon: DRC 0.40 ≤ 0.45, 0.50 ≤ 0.56, 0.56 ≤ 0.60,
  0.59 ≤ 0.62; Uganda 0.03 ≤ 0.06, 0.04 ≤ 0.10, 0.06 ≤ 0.15, 0.08 ≤ 0.20.
- 40 rows per country, 80 data rows plus header; header matches the required schema exactly.
- No monotonicity forced: DRC case `plateau` is flat then falling (0.28, 0.28, 0.27, 0.25) and DRC death
  `plateau` rises then falls (0.25, 0.26, 0.26, 0.24) while `peak_decline` rises; DRC `reacceleration` is
  flat across +2/+3 (0.16, 0.16).
- Each cell is an endpoint comparison of the regime at `horizon_date` against the anchor trajectory, not a
  cumulative "emerged by +k".
- Every figure traces to a file listed in §1; all arithmetic is shown in §4 and §7. The two data-integrity
  corrections (corrupt 2026-08-06 row; 2026-08-08 row carrying reporting-day-7-August values, and its 595
  being Ituri-only occupancy) are documented in §1 and are the reason the anchor differs from the CSV's last
  date label.
