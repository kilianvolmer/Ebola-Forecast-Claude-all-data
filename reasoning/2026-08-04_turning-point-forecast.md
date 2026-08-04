# Turning-point / regime-change forecast — 2026 Bundibugyo (BDBV) outbreak, DRC (+ Uganda, now closed)

**forecast_date:** 2026-08-04 (from run context; no clock available)
**Output:** `forecasts/turning_points/2026-08-04.csv` (80 rows = 2 countries x 2 metrics x 5 events x 4 horizons)
**Prior companion:** `reasoning/2026-07-28_turning-point-forecast.md` / `forecasts/turning_points/2026-07-28.csv`
— read and used as a prior to compare against, **not** copied. Every number below was re-derived from the
refreshed repository data.

This file forecasts **the probability that the shape of the reported curve changes** — a regime
classification (`continued_trend` / `plateau` / `peak_decline` / `reacceleration`) at four point-in-time
snapshots. It is **not** a forecast of case or death counts, of spillover, or of under-ascertainment.

---

## 1. Sources actually read in this repository

| Source | Path | What was taken from it |
|---|---|---|
| INSP daily national series (DRC) | `data/processed/DRC_numerical_data_daily.csv` | cumulative confirmed cases/deaths/recoveries, daily validated suspected cases, suspected cases in isolation, contacts seen in prev. 24 h; **extends to 2026-08-02** |
| INSP series provenance | `data/processed/DRC_numerical_data_daily_metadata.json` | GitHub series latest 2026-08-01 (3 748 / 1 657); fallback row for 2026-08-02 (3 802 / 1 707) scraped from SitRep **N°080 of 02-08-2026**; gap-fallback dates 12, 14, 21, 24 July |
| Uganda MoH dashboard case series | `data/processed/uganda/numerical_data_uganda_cases.csv` | daily new / cumulative confirmed cases 2026-05-15 → **2026-07-28** |
| Uganda MoH dashboard snapshot | `data/processed/uganda/numerical_data_uganda_numerical_values.csv` | two rows (2026-07-21 and 2026-07-28) that are **identical in every field**: 20 cases, 2 deaths, 0 admissions, 0 active contacts, 2 482 tested |
| Uganda metadata | `data/processed/uganda/numerical_data_uganda_metadata.json` | `dashboard_as_of_date` 2026-07-28, "Updated 7 days ago", `case_series_end` 2026-07-28, 66 rows |
| Context summaries (INSP / WHO-AFRO / Africa CDC) | `data/context-summaries/context_summary.json` | INSP weekly-trend readings to 2 Aug; WHO's decomposition of the week to 26 July into current vs batch-reported; Ituri/North Kivu shares; isolation load and occupancy; harmonisation and non-regression breaches; contact-follow-up series |
| Spread summaries | `data/spread-summaries/spread_summary.json` | DRC country record (daily new confirmations by province, 20 July → 2 Aug, health-zone counts); **Uganda country record `status: "ended"`**; France (`silent`) and Germany (single medevac) records |
| NPI summaries | `data/npi-summaries/npi_summary.json` | daily alerts managed / 24-h investigation rate / validated suspected cases with living-vs-community-death split, 20 July → 2 Aug; Ituri death-alert and safe-burial series |
| Pharma summaries | `data/pharma-summaries/pharma_summary.json` | PARTNERS + EBO-PEP: **22 participants** cumulatively (19 on product/placebo, 3 on remdesivir) at 1 Aug; free-care review still phase 1, directive outstanding |
| Web research — effectiveness | `data/web_research/effectiveness_summary.json` | Uganda declaration 28 July; 63 % of deaths outside treatment centres (2 weeks to 30 July); responder pay halved $25→$12 and Mongbwalu blockade 3 Aug; 100-bed ETC + Kigonze transit centre |
| Web research — acceptance | `data/web_research/acceptance_summary.json` | new resistance wave in Butembo/Beni 30 July–1 Aug (coffin opened, ambulance stoned, Crinovic hospital and Zawadi health post burned) |
| Web research — other findings | `data/web_research/other_findings_summary.json` | WHO-vs-government cumulative discrepancy (30–31 July); Africa CDC attributing the ~50 % weekly death rise to backlog (Al Jazeera 30 July); discrepancy over the basis of Uganda's declaration |
| Web research — flexible | `data/web_research/flexible_summary.json` | WHO stochastic SEIRD 12-week importation probabilities; reconstructed-onset Rt / detection-ceiling preprint; doubling-time preprints |
| Mobility mirror description | `data/raw/bdbv2026_mobility_data/README_bdbv2026_mobility_data.md` | dataset coverage; manifest `checked_at` 2026-07-27; **no mobility layer covers 2026-07/08** (latest are April 2026 Flowminder relocations and the 18 May 2026 PoE means) |
| Cross-border PoE volumes | `.../data/cross-border-movements/processed/cross_border__poe_passengers__static.csv` | 7 PoEs, 4 357 mean daily passengers into Uganda |

**Reconciliation rule applied.** Cadences are never mixed. Sunday week-endings come from the INSP daily
cumulative series, which for every Sunday I need is *identical* to the WHO weekly "as of" figure — checked
on 2026-07-26 (INSP 3 262 / 1 437 = WHO's 2 423 + 839 cases and 967 + 470 deaths) and on 2026-07-30
(INSP 3 605 / 1 587 = the WHO-sourced figures cited by AFP/NAN/WSWS). The one Sunday absent from the CSV
(2026-06-28) is taken from WHO's as-of-28-June figures (1 307 / 377) quoted in `spread_summary.json`.
Africa CDC is used only as corroboration (its totals combine DRC + Uganda). Al Jazeera's
government-sourced 30 July figures (3 442 / 1 521 and 3 532 / 1 556) are **not** used — the WHO/INSP
figures are the more authoritative for the same date, and the discrepancy is logged as a confounder.

---

## 2. Countries included / excluded

**Included — DRC (active).** Last confirmed cases notified 2026-08-02 (58 new: Ituri 39, North Kivu 18,
Haut-Uele 1). **51 of 140** health zones affected across five provinces (Ituri, North Kivu, South Kivu,
Haut-Uele, Tshopo) after Lubero (North Kivu) recorded its first case, a death, on 2 August. Outbreak not
closed.

**Included but FLAGGED — Uganda (formally closed 2026-07-28).** This is the material change since the
prior run. `spread_summary.json` now records Uganda as `status: "ended"`: Africa CDC executive situation
brief No. 71 (reporting date 27 July, published 28 July) and briefs No. 74–76 (30, 31 July, 1 August) each
state that **Uganda's Ministry of Health declared the outbreak over on 28 July 2026**, leaving the DRC as
the only country with an ongoing outbreak; Uganda's 20 cases / 2 deaths / 18 recoveries are retained only
as historical cumulative totals. `effectiveness_summary.json` and `other_findings_summary.json` corroborate
via Al Jazeera and Xinhua (both 28 July) quoting Health Minister Chris Baryomunsi, while flagging an
unresolved discrepancy over the countdown start date (Al Jazeera: 42 days from a 16 June discharge;
Xinhua: an early declaration justified on epidemiological grounds; Matooke Republic, 16 July: a 42-day
clock from the 16 July discharge would have ended ~27 August).

Under my own inclusion rule ("active/ongoing transmission, **not formally closed**") Uganda now fails the
test and would be dropped. I have nonetheless **kept Uganda in the CSV, explicitly flagged**, because
(a) the launching task names Uganda; (b) the closure is 7 days old, is contested as possibly early, and
WHO on 26 July still had Uganda on "Day 10 of 42"; (c) WHO (26 July) assesses Uganda as at **high risk of
reintroduction** along the Ariwara–Aru–Mahagi corridor into West Nile and the Bunia–Nizi–Mahagi,
Bunia–Tchomia (Lake Albert) and Beni–Kasindi routes; and (d) a re-introduction watch is more informative
than silence. **Consumers who require the strict "not formally closed" definition should drop the 40
Uganda rows.** For Uganda the only meaningful regime change is now a re-introduction, and the "formal
establishment of sustained decline" route to `peak_decline` that the prior run allowed (42-day completion
~27 Aug) is **closed**, because the declaration already happened before the forecast window — which is why
Uganda's `peak_decline` is lower than in the prior run.

**Excluded.**
- **France** — single imported case (physician, confirmed 24 June, recovered, discharged 4 July), `status:
  silent`, no secondary transmission. Excluded as a single imported/recovered case.
- **Germany** — single imported case: a US humanitarian worker infected in Bunia, medevaced to the
  high-level isolation unit at Frankfurt University Hospital (WHO data as of 12 July); no local chain,
  Germany not even in WHO's country summary table. Excluded as a single imported case.
- **Kenya, South Sudan** — preparedness/risk-corridor mentions only, no cases. Excluded.
- **South Kivu** is a *province*, not a country (Miti-Murhesa at 52–53 days without a case at 31 July–2 Aug,
  as against INSP's own arithmetic which puts the real interval one day shorter). Provincial quiescence does
  not change country inclusion.

---

## 3. Framing

- **Reporting week-ending = Sunday.** Verified against the newest situation-report dates: WHO's weekly
  external situation report 11 carries data **as of 2026-07-26 (Sunday)**, and its predecessors are as of
  19 July, 12 July, 5 July and 28 June — all Sundays. INSP publishes daily (SitRep N°080 for the reporting
  day 2 August, published 3 August).
- 2026-08-04 is a Tuesday. **Horizons** (next four Sunday week-endings on/after forecast_date):
  **+1 = 2026-08-09, +2 = 2026-08-16, +3 = 2026-08-23, +4 = 2026-08-30.**
- **Anchors.**
  - **DRC:** `anchor_date` **2026-08-02** (Sunday), cumulative **3 802 confirmed cases / 1 707 confirmed
    deaths** (INSP SitRep N°080; 727 recoveries; crude CFR 44.9 %). `days_from_anchor` = 7 / 14 / 21 / 28.
  - **Uganda:** `anchor_date` **2026-07-28**, cumulative **20 confirmed cases / 2 confirmed deaths**, 0 new
    cases, 0 admissions, 0 active contacts, 18 recoveries, 2 482 persons tested (MoH dashboard as-of date).
    `days_from_anchor` = 12 / 19 / 26 / 33.
- Each horizon is a **snapshot**: the regime at `horizon_date` compared with the anchor trajectory, not a
  cumulative "emerged by +k". Probabilities are therefore **not** forced monotone across +1→+4.

---

## 4. DRC — growth read with arithmetic

### 4.1 The decisive step: separating current notifications from batch reporting

WHO (data as of 26 July) states that of the **839 additional confirmed cases and 470 additional confirmed
deaths** reported since 19 July, **272 cases and 174 deaths were identified through retrospective data
reconciliation (batch reporting)** and do not necessarily represent new infections in the period. This
reconciles *exactly* with INSP's daily narrative: on 22 July INSP reported **97 new confirmed cases and 62
confirmed deaths** in 24 h while the cumulative jumped by 369 cases and 236 deaths, footnoting that the
large increase "resulted mainly from the integration of the harmonised Ituri and North Kivu provincial
databases". Arithmetic: 369 − 97 = **272**; 236 − 62 = **174**. The two sources agree to the unit, so the
22 July harmonisation dump *is* the whole of WHO's batch component.

Summing INSP's daily "new confirmed in previous 24 h" for 20–26 July: 50 + 63 + 97 + 68 + 102 + 125 + 62 =
**567** cases; deaths 32 + 34 + 62 + 40 + 45 + 51 + 32 = **296**. Identical to 839 − 272 and 470 − 174.
So **current-notification incidence** for the week to 26 July is 567 cases / 296 deaths.

For the week to 2 August the daily narrative and the cumulative series reconcile with **no comparable
dump**: 27 Jul +98, [28–29 Jul absent from the repo], 30 Jul +73, 31 Jul +69, 1 Aug +74, 2 Aug +58 (the
cumulative moved +54, a 4-unit downward reclassification). Cumulative 3 802 − 3 262 = **540** cases;
1 707 − 1 437 = **270** deaths. The 28–29 July increment is inferred as 3 605 − 3 360 − 73 = **172**
(86/day), because no INSP report for those two reporting days exists in the repo.

### 4.2 Cases

Cumulative confirmed cases at Sunday week-endings, and weekly incidence on a **current-notification**
basis (batch component stripped from the week to 26 July only, since that is the only week where the repo
quantifies it):

| Week ending | Cumulative | New in week (raw) | New in week (current-notification) | Ratio |
|---|---|---|---|---|
| 2026-06-21 | 1 048 | — | — | — |
| 2026-06-28 | 1 307 (WHO) | 259 | 259 | — |
| 2026-07-05 | 1 624 | 317 | 317 | 1.224 |
| 2026-07-12 | 1 963 | 339 | 339 | 1.069 |
| 2026-07-19 | 2 423 | 460 | 460 | 1.357 |
| 2026-07-26 | 3 262 | 839 | **567** | 1.233 |
| **2026-08-02** | **3 802** | **540** | **540** | **0.952** |

- **Last week:** 540/567 = **0.952** → r = ln(0.952)/7 = −0.0492/7 = **−0.0070 /day**;
  Rt proxy (Tg ≈ 14 d) = exp(−0.0070 × 14) = exp(−0.098) = **0.91**. Daily mean 540/7 = **77.1/day**
  against 567/7 = **81.0/day**.
- **Last two weeks:** (540/460)^(1/2) = 1.174^0.5 = **1.0835/week (+8.4 %)** → r = 0.0802/7 =
  **0.0115 /day**, doubling time ln2/r = **60.5 d**, Rt proxy = exp(0.160) = **1.17**.
- **Last five weeks (geometric):** (540/259)^(1/5) = 2.085^0.2 = **1.158/week (+15.8 %)** →
  r = 0.1470/7 = **0.0210 /day**, Td = **33.0 d**, Rt proxy = exp(0.294) = **1.34**.
- Comparison with the prior run's window (28 Jun → 19 Jul): +21.1 %/week, r = 0.0273/day, Td 25.4 d,
  Rt 1.47. So the epidemic has **decelerated further**: Td has stretched 25 d → 33 d (5-week) → 60 d
  (2-week), and the newest week is the **first non-growth week of the outbreak**.
- In-repo cross-checks (all now behind the data): WHO log-linear fit 12 July **2.3 %/day** (Td 30.1 d,
  Rt 1.38); Cori-method Rt on Richardson–Lucy reconstructed onsets **1.28 on 7 July** (medRxiv, 17 July);
  INRB BEAST doubling time **11.7 d** for 2 May – 23 June; Research Square 7-day doubling times 10.5 d
  (21–27 May) and 10.3 d (4–10 June). The trajectory from ~10–12 d doubling in May to ~60 d over the last
  fortnight is monotone deceleration.

**Provincial decomposition (this is the key structural finding).** Daily new confirmations by province:

| Date | Ituri | North Kivu | Haut-Uele | National |
|---|---|---|---|---|
| 26 Jul | 53 | 8 | 1 | 62 |
| 27 Jul | 87 | 11 | 0 | 98 |
| 30 Jul | 52 | 15 | 6 | 73 |
| 31 Jul | 53 | 12 | 4 | 69 |
| 1 Aug | 49 | 22 | 3 | 74 |
| 2 Aug | 39 | 18 | 1 | 58 |

- **Ituri (87.2 % of cumulative cases on 2 Aug) is declining.** Its daily confirmations moved from 53–87
  (26–27 July) to 39–53 (30 July–2 Aug); 39/53 over the 7 days 26 Jul → 2 Aug = **0.736/week (−26 %)**.
  INSP's own metric confirms it: Ituri's share of the day's confirmations fell 85.5 % (26 Jul) → 88.8 %
  (27 Jul) → 71.2 % → 76.8 % → 66.2 % → **67.2 %** (2 Aug), and its share of *cumulative* cases from
  88.9 % to **87.2 %**.
- **North Kivu is accelerating.** Mean 9.5/day (26–27 Jul) → 16.75/day (30 Jul–2 Aug), window centres
  5 days apart → (16.75/9.5)^(7/5) = 1.76^1.4 = **2.2x/week**. On 2 August INSP makes North Kivu the
  "salient fact of the day": 31.0 % of new cases, past the 400-confirmed mark, a twelfth affected zone of
  34, plus a new zone (Lubero) — and a provincial **CFR of 68.8 % against Ituri's 41.7 %**, a 27-point gap
  INSP reads as very late detection, with 48 % of its suspected cases of the day being community deaths and
  35 % intra-treatment-centre mortality. Its alert flow more than doubled in one day (571 → 728).

So the national bend-down is Ituri-driven, and the re-acceleration risk is North Kivu-driven. Because
Ituri is ~4.5x North Kivu in daily volume, Ituri still dominates — but if North Kivu keeps compounding at
even a fraction of 2.2x/week it offsets Ituri's −26 %/week within roughly 3–4 weeks. That timing is
precisely why my `reacceleration` mass does not decay across horizons while `plateau` does.

### 4.3 Deaths

| Week ending | Cumulative | New (raw) | New (current-notification) | Ratio |
|---|---|---|---|---|
| 2026-06-21 | 267 | — | — | — |
| 2026-06-28 | 377 (WHO) | 110 | 110 | — |
| 2026-07-05 | 521 | 144 | 144 | 1.309 |
| 2026-07-12 | 719 | 198 | 198 | 1.375 |
| 2026-07-19 | 967 | 248 | 248 | 1.253 |
| 2026-07-26 | 1 437 | 470 | **296** | 1.194 |
| **2026-08-02** | **1 707** | **270** | **270** | **0.912** |

- **Last week:** 270/296 = **0.912** → r = ln(0.912)/7 = **−0.0131 /day**, Rt proxy = exp(−0.184) =
  **0.83**. Daily mean 38.6/day against 42.3/day.
- **Last two weeks:** (270/248)^(1/2) = **1.0434/week (+4.3 %)** → r = 0.0061/day, Td = **114 d**,
  Rt proxy = exp(0.085) = **1.09**.
- **Last five weeks:** (270/110)^(1/5) = 2.4545^0.2 = **1.1967/week (+19.7 %)** → r = 0.0257/day,
  Td = **27.0 d**, Rt proxy = exp(0.359) = **1.43**. (Prior run, 28 Jun → 19 Jul: +31.1 %/week, Rt 1.72.)
- **Residual retrospective content in the newest week is material and pushes the true figure lower.**
  Explicit retrospective death additions inside the week to 2 August, from `context_summary.json`:
  27 July, +11 deaths added to North Kivu by upward harmonisation; 30 July, 7 Haut-Uele deaths previously
  "under harmonisation" integrated (province to 53 cases / 28 deaths); 2 August, North Kivu's cumulative
  advanced 23 units although only **14** confirmed deaths were recorded in 24 h (9 among newly confirmed,
  5 in treatment/transit centres), the other **9** being earlier deaths attached retrospectively, plus
  Haut-Uele's cumulative deaths raised 30 → 34 (**+4**). Total identified retrospective ≥ **31**, so
  current-period deaths ≈ 270 − 31 = **239** → 239/296 = **0.807 (−19 %/week)**.
- **CFR trajectory (crude, confirmed):** 967/2 423 = **39.9 %** (19 Jul) → 1 437/3 262 = **44.05 %**
  (26 Jul) → 1 707/3 802 = **44.90 %** (2 Aug). The increment collapsed from **+4.14 pp** to **+0.84 pp**
  in a week, ending the monotone +2.5–4 pp/week climb of June–July.
- **Weekly deaths ÷ weekly cases:** 248/460 = **53.9 %** (to 19 Jul) → 296/567 = **52.2 %** (to 26 Jul,
  adjusted) → 270/540 = **50.0 %** (to 2 Aug). Falling — which directly weakens the "detection-ceiling"
  reading (a flat case count with a *rising* death:case ratio) that the 17 July medRxiv preprint used to
  argue the late-June plateau was artefactual.
- **Recoveries accelerating:** 469 (19 Jul) → 583 (26 Jul) → 727 (2 Aug); weekly 114 then **144** (+26 %).

**Read: deaths have turned down slightly, one week behind cases, and their acceleration has stopped.**
Because deaths lag cases 1–3 weeks and because death backfill is the single noisiest component of this
series, every death regime-change probability is set **below** its case counterpart at the same horizon.

### 4.4 Leading indicators (INSP CSV + `npi_summary.json`)

| Indicator | 13–19 Jul | 20–26 Jul | 27 Jul–2 Aug | Change |
|---|---|---|---|---|
| Validated suspected cases / day (mean) | 1 755/6 = **292.5** | 2 201/7 = **314.4** | 1 518/5 = **303.6** | +7.5 % then **−3.4 %** |
| Alerts managed / day (mean) | — | 10 397/7 = **1 485.3** | 7 023/5 = **1 404.6** | **−5.4 %** |
| 24-h alert-investigation rate | 68–94 % | 79.5–87.4 % | 80.1, 84.1, 78.7, **87.2, 92.0 %** | **improving** |
| Suspected cases in isolation | 722–753 | 722–773 | 733, 748, 760, **690**, 707 | 690 is the lowest since 6 Jul; occupancy 71.3 → 72.4 → **65.7 %** |
| Contacts under follow-up | 10 519–12 430 | 15 440 → 15 498 | 17 588 → 17 863 → 18 508 → 17 472 → **18 276** | **+18.4 % since 25 Jul** |
| Contact follow-up coverage | 67–86 % | 77.8 → 78.2 % | 78.9, 75.3, 78.0, 80.1, **79.2 %** | flat-to-improving, still far below 95 % |
| Contacts seen in prev. 24 h (CSV) | 8 382 → 10 517 | 12 010 → 12 122 | 13 882 → 13 988 → **14 466** | +20 % since 25 Jul |
| Community-death share of validated suspected | 112/268 = 41.8 %, 137/252 = 54.4 % | 31.7 %, 28.8 %, 33.7 % | 33.6, 25.1, 40.8, 33.9, **44.7 %** | **drifting up**; 2 Aug is the period high |
| Ituri death alerts (burial pillar) | — | cum. 2 708 at 26 Jul (39.8/day since 20 May) | cum. 3 061 (30 Jul) → 3 247 (1 Aug); daily 72, 71, **99** | **88–93/day, ~2.3x the outbreak average, rising** |

Three readings follow. **First, the front of the pipeline has stopped growing**: validated suspected cases
−3.4 % and alerts −5.4 % while confirmed cases fell 4.8 %. Critically, the **investigation rate improved
to 87.2 % and 92.0 %** on 1–2 August — i.e. detection *effort per alert* went up while confirmations went
down, which is the opposite of a detection-saturation artefact and is the strongest single argument that
the case-side bend is at least partly real. **Second, capacity pressure eased**: isolation occupancy fell
from ~72 % to 65.7 %. **Third, two indicators point the other way**: contacts under follow-up are still
climbing (+18.4 % in eight days; Ituri listed 510 new contacts on 2 Aug alone), which normally precedes
more incident detections at 1–3 weeks; and **Ituri death alerts are at 88–93/day against an outbreak
average of 39.8/day, with 99 on 2 August** and community deaths at 44.7 % of validated suspected cases —
a pipeline of post-mortem-confirmed deaths that has not yet cleared into the confirmed-death series.

**Column-label error carried forward.** `national_suspected_cases_under_investigation` in
`DRC_numerical_data_daily.csv` matches, value for value, INSP's *contacts seen in the previous 24 hours*
(14 466 on 2 Aug, 13 988 on 1 Aug, 13 882 on 27 Jul, 12 122 on 26 Jul). It is **not** a suspected-case
count. The daily validated-suspected-case counts sit in `national_cumulative_suspected_cases`, which is
also mislabelled (it is a daily, not cumulative, figure: 275 on 2 Aug).

---

## 5. DRC — confounders that can mimic (or mask) a turn

1. **Batch reporting / harmonisation dumps.** Quantified for the first time this run: 272 of 839 cases
   (32 %) and 174 of 470 deaths (37 %) in the week to 26 July were batch. **This mechanically inflates the
   comparison base and manufactures an apparent turn in the following week.** If I had compared 540
   against the raw 839 I would have read −36 %/week (r = −0.0625/day, Rt proxy 0.42) — a spurious
   `peak_decline`. Africa CDC made exactly this error in reverse (Al Jazeera, 30 July: the ~50 % weekly
   death rise "reflected a backlog"). Stripping the batch component turns −36 % into **−4.8 %**. This is
   the single most important adjustment in this forecast, and it is what keeps `peak_decline` at only 0.10
   at +1 rather than being the modal call.
2. **Missing report days.** No INSP report for the reporting days **28 and 29 July** (report_history jumps
   from `2026-07-27_INSP_report.pdf` to `2026-07-30_INSP_report.pdf`), so 172 of the week's 540 cases are
   an inferred two-day lump. Earlier gaps: 12 and 26 June, 2 July, 16 July, 15–17 July.
3. **Right-truncation.** WHO shades the most recent epidemiological week of its onset curve as incomplete;
   INSP repeats in every report from 30 July to 2 August that "the fluctuations of an epidemic curve
   showing sustained transmission over weeks 26 to 31 must be interpreted with caution because of
   notification delays and the progressive consolidation of the data". Retrospective additions land in the
   cumulative on the day of integration, so next week's increment can absorb this week's shortfall.
4. **Provincial reporting completeness collapsing in the newest days.** The "reduced alert volume" of
   1–2 August is partly a reporting artefact: on 1 August **Haut-Uele presented no alert-management slide**
   so the national total covered only four provinces; on 2 August **Haut-Uele again and Tshopo transmitted
   nothing**, so the national alert total covered only **three** provinces, and North Kivu's own
   completeness was 25 of 34 health zones (73.5 %). Tshopo has transmitted no contact data. So the
   validated-suspected-case fall (227 on 1 Aug, 275 on 2 Aug) is at least partly missing provinces, not
   falling incidence.
5. **Non-regression breaches and reclassifications.** On 2 August North Kivu's retained cumulative
   (414 / 285) diverges from a carry-forward (418 / 271); Ituri's frontline-personnel cumulative *fell*
   142 → 140, which INSP itself says breaches the non-regression rule; Ituri's laboratory breakdown of
   39 new confirmations + 18 re-samplings does not tally with 53 positives reported; the 1 August
   provincial table shows 50 of 140 zones against 49 in the narrative. **Positive re-samplings** (10 on
   30 Jul, 11 on 31 Jul, 18 on 1 Aug, 18 on 2 Aug) are re-tests of already-counted patients and are
   correctly excluded from new confirmations — but they inflate "positives of the day" headlines.
   Wanie-Rukula (Tshopo, seventh provincial case confirmed 29 July) is still **outside** the cumulative
   totals pending harmonisation: a pending dump.
6. **WHO-vs-government figure divergence.** For 30 July, WHO-sourced reporting gives 3 605 / 1 587 while
   Al Jazeera's government-sourced update gives 3 442 / 1 521 — a gap of ~160 cases and 66 deaths on the
   same day. Which series a downstream reader uses changes the weekly ratio materially.
7. **Strike-driven under-reporting, live in the anchor week.** Government bonus disbursement began
   29 July (Elikya team first, ~12 000 Ituri responders ≈ 80 % of personnel) but by 3 August staff at
   Elikya, Rwampara and Lita reported the daily risk premium **halved from US$25 to US$12**, and nurses,
   hygienists, sanitation staff and laboratory technicians **blocked the main entrance of Mongbwalu general
   referral hospital** on 3 August over three months of arrears with a 24-hour strike ultimatum. A strike
   week suppresses both care and reporting → a false plateau, then a catch-up week → a false
   re-acceleration. This is a two-sided confounder sitting exactly inside horizon +1.
8. **Death backfill.** 63 % of confirmed deaths in the two weeks to 30 July occurred **outside** treatment
   centres; community deaths are confirmed post-mortem days later; ≥31 of the newest week's 270 deaths are
   explicitly retrospective. Death-series week boundaries are soft in both directions.
9. **Detection ceiling (now weaker).** The 17 July medRxiv argument — flat cases plus a *rising*
   death:case ratio implies saturated detection, not a turn — no longer fits: the weekly death:case ratio
   is **falling** (53.9 → 52.2 → 50.0 %), the CFR increment has collapsed to +0.84 pp, isolation occupancy
   has fallen to 65.7 %, and the alert-investigation rate has *risen* to 87–92 %. WHO's standing caveat
   that true burden is 2–4x official still means the reported curve can turn while transmission does not.

---

## 6. DRC — balance of forces behind the probabilities

**For a turn (favours `plateau` / `peak_decline`)**
- The **first non-growth week of the outbreak** on a batch-adjusted basis, in **both** metrics: cases
  −4.8 % (Rt proxy 0.91), deaths −8.8 % raw / −19 % retrospectively adjusted (Rt proxy 0.83).
- Monotone deceleration of the *rate*: doubling time ~10–12 d (May–early June) → 25 d (late June–mid July)
  → 33 d (5-week) → 60 d (2-week).
- **Ituri, at 87 % of the epidemic, is falling ~26 %/week** while its own share of daily confirmations
  drops from ~86–89 % to ~66–67 %. The initial common-source cohorts (Mongbwalu, PK 51) have burnt through
  and INSP's five-hotspot concentration argument implies a curve that can bend fast once foci saturate.
- Detection effort **improved** while counts fell (investigation rate 87.2 % then 92.0 %; contact coverage
  80.1 %), so the fall is not simply a surveillance failure.
- Capacity pressure easing: isolation load 690 (1 Aug, lowest since 6 Jul), occupancy 65.7 %; recoveries
  +26 %/week; a **100-bed ETC** (the DRC's largest) due to be inaugurated in the week of 3 August plus a
  new transit centre at the Kigonze displacement camp near Bunia.
- CFR increment collapsed from +4.14 pp to +0.84 pp/week, and weekly deaths/weekly cases fell to 50.0 % —
  earlier detection, i.e. the mechanism that had been pushing deaths above cases is weakening.
- Historical shape: by 30 August the epidemic is ~5 months from the 1 April index cluster and ~3.5 months
  from declaration; filovirus outbreaks in this region typically turn on that timescale.

**Against a turn (favours `continued_trend`)**
- **One week is one week.** There is a direct in-repo precedent for a near-flat week reverting: the week to
  12 July grew only 1.069x and was immediately followed by 1.357x. Week-over-week log ratios of the last
  five weeks are 0.202, 0.067, 0.306, 0.209, −0.049 — mean +0.147, SD ≈ 0.14, so the newest observation is
  only ~1.4 SD below the running mean.
- INSP's own verdict on 30 July, 31 July, 1 and 2 August is unchanged: "the epidemic remains in a phase of
  **sustained transmission with a high level of viral circulation**", curve showing sustained transmission
  over weeks 26 to 31. WHO on 26 July: the outbreak "remains uncontrolled", now the **largest BDBV outbreak
  to date**, current interventions "not yet sufficient to reduce transmission intensity".
- **Contacts under follow-up +18.4 % in eight days** (15 440 → 18 276) with coverage still only ~79 % and
  2 062 contacts not seen on 2 August, three Ituri zones concentrating 76.5 % of the misses (Mangala 904 not
  seen at 43.7 % follow-up, Bunia 552 at 61.8 %, Fataki 122). Kambala, Logo and Damas have **no contact
  listed at all** despite cumulative cases. This is a forward-looking signal of more incident cases.
- **Ituri death alerts at 88–93/day (99 on 2 Aug) vs a 39.8/day outbreak average**, with community deaths
  at 44.7 % of validated suspected cases — an unconverted pipeline into the confirmed-death series.
- Continuing geographic expansion: 48 → **51** health zones inside the anchor week (Lubero in North Kivu on
  2 Aug; Wanie-Rukula in Tshopo pending integration).
- Response degradation, not improvement, at the anchor: premium halved US$25 → US$12; Mongbwalu hospital
  entrance blockaded 3 August with a strike ultimatum; essential-generic-medicine shortages "weakening
  overall patient care" repeated every day to 2 August; the free-care directive still unissued and costed at
  US$2.21–3.98 m/month against no secured funding; reported decline in US aid.
- **No pharmaceutical lever can act within four weeks.** PARTNERS + EBO-PEP had a cumulative **22
  participants** at 1 August (19 on product/placebo, 3 on remdesivir); there is no licensed BDBV vaccine
  and no vaccination campaign, only "preparatory works … related to the vaccine strategies".
- No mobility layer in the repo covers July–August, so I cannot detect a behavioural change that would
  support or refute a turn; the newest mobility signal is April 2026 relocations and 18 May PoE means.

**For `reacceleration`**
- **North Kivu is the engine**: ~2.2x/week, 31.0 % of new cases on 2 August, past 400 cases, a twelfth
  affected zone plus Lubero new, alert flow doubled 571 → 728 in a day, CFR 68.8 % against Ituri's 41.7 %
  (INSP: very late detection) — meaning North Kivu's *reported* curve has room to rise sharply as detection
  catches up, an ascertainment-driven rise that will look like transmission re-acceleration.
- **A fresh acceptance collapse in North Kivu**, distinct from the earlier Ituri incidents: a safe-burial
  team forced to open a coffin in Butembo's Kyaghala neighbourhood (31 July) with a video of youths
  handling the body; an ambulance stoned in Beni's Cité Belge (1 August); **Crinovic hospital and the
  Zawadi health post burned between 30 July and 1 August**; Butembo described as the provincial epicentre;
  both outlets drawing the comparison with the 2018–20 North Kivu response.
- Pending harmonisation dumps are queued (Wanie-Rukula outside the totals; North Kivu reclassifying
  retrospectively; Haut-Uele deaths harmonised 30 → 34).
- Urban seeding risk along the Butembo–Beni–Goma and Bunia–Komanda–Mambasa–Nia-Nia–Kisangani corridors.
- But the bar is a *marked* upward change on a baseline that is now only +4 to +16 %/week, so the bar is
  **lower than last run** — which is why `reacceleration` is held at **0.12** across all four horizons
  rather than the 0.08–0.09 used on 28 July.

**Timing logic.** +1 is 7 days from anchor. A second consecutive flat week is quite plausible and would
read as a confirmed `plateau` (0.28). A `peak_decline` needs a peak *plus* sustained decline: two weeks of
downturn would be visible at +1 (weeks to 26 July and 2 August, if the batch adjustment is accepted), so
0.10 rather than the 0.03 used last run — but a single further flat-or-up week kills it. By +3/+4 there is
room for a genuine decline to establish, hence 0.26/0.30. `plateau` *falls* from 0.28 to 0.22 across
horizons because a plateau observed at +1/+2 either converts into decline or reverts to growth by +4 —
this is a deliberate non-monotonicity, permitted because each horizon is an endpoint comparison.

**Quantitative sanity check on the +1 split.** Treating next week's log growth as
g₁ ~ N(μ = +0.03, σ = 0.172) (σ² = 0.14² process noise + 0.10² uncertainty on μ), and classifying
g₁ > ln 1.25 = 0.223 as `reacceleration`, g₁ < ln 0.85 = −0.163 as a decline, g₁ ∈ [−0.163, −0.02] as
`plateau` and g₁ ∈ [−0.02, 0.223] as `continued_trend`:
P(reacceleration) = 1 − Φ(1.12) = 0.13; P(decline) = Φ(−1.12) = 0.13, discounted by ~0.7 for the
"sustained" requirement → 0.09, the residue falling to `plateau`;
P(continued_trend) = Φ(1.12) − Φ(−0.29) = 0.868 − 0.386 = 0.48; P(plateau) = Φ(−0.29) − Φ(−1.12) + 0.04 =
0.254 + 0.04 = 0.29. Rounded to 0.50 / 0.28 / 0.10 / 0.12, nudging `continued_trend` up slightly for the
strike/backlog two-sided confounder.

---

## 7. Uganda — read with arithmetic

**Anchor (2026-07-28):** cumulative **20 confirmed cases, 2 confirmed deaths**, 0 new cases, 0 current
admissions, 0 active contacts, 821 of 831 listed contacts having completed 21-day follow-up, 18 recoveries,
2 482 persons tested. **Outbreak declared over by the Ministry of Health on 2026-07-28.**

- **Cumulative test positivity:** 20/2 482 = **0.806 %** (Africa CDC: 1.2 % on 1 787 samples at 2 July,
  0.89 % on 2 242 at 13 July) — a falling positivity trend as volume grew.
- **Incidence:** 20 cases over 15 May – 21 June (38 days), then **0 new cases on every one of the 37 days
  22 June – 28 July**. Last non-zero day 21 June (+1, the DRC–Uganda truck driver, symptomatic 15 June,
  entered 19 June, isolated 20 June at Mulago). r = 0 over the last five weeks; the local chain's observed
  Rt is 0; doubling/halving time undefined.
- **Clock:** 37 days since last case at anchor, **44 days at forecast_date**, 70 days at +4. The formal
  declaration (28 July) already fell **before** the forecast window.
- **Dashboard caveat (important).** The two snapshot rows for 2026-07-21 and 2026-07-28 in
  `numerical_data_uganda_numerical_values.csv` are **identical in all 16 fields**, including
  `total_persons_tested` = 2 482 and `travellers_screened` = 5 465, and the metadata says "Updated 7 days
  ago". So Uganda's zero-case record for 22–28 July may be a **frozen carry-forward** rather than fresh
  surveillance, and the dashboard has recorded **no new tests at all** for a week. Post-declaration, the
  probability that a re-introduction is promptly *reported* (which is what I forecast) is therefore lower
  than the probability that one occurs.

**Importation pressure (quantified from the repo).**
- `cross_border__poe_passengers__static.csv`: 7 PoEs, **4 357 mean daily passengers into Uganda**
  (Kamango/Busunga 1 308; Mutwanga/Mpondwe 1 047; Mahagi/Goli 593; Aru/Vurra 566; Ariwara/Odramacaku 448;
  Boga/Ntoroko 264; Binza/Busanza 131). The three affected, border-adjacent DRC zones Africa CDC names
  (Mahagi, Aru, Ariwara) alone carry **1 607 passengers/day** into Uganda.
- The DRC epidemic is now **6.4x** the size at which the WHO SEIRD model was calibrated (3 802 cases on
  2 Aug vs 598 on 8 June) and spans 51 health zones. WHO (26 July) explicitly flags sustained transmission
  along the **Ariwara–Aru–Mahagi corridor toward West Nile** and the Bunia–Nizi–Mahagi, Bunia–Tchomia
  (Lake Albert) and Beni–Kasindi cross-border routes.
- **Model hazard.** WHO stochastic SEIRD (Lancet ID, 25 June): 12-week importation probability for Uganda
  **94.2 %** → weekly hazard 1 − (1 − 0.942)^(1/12) = 1 − exp(ln 0.058 / 12) = 1 − exp(−0.2373) =
  **0.211/week**, i.e. a 4-week probability of 1 − 0.789⁴ = **0.61**.
- **Empirical hazard.** **0 importations detected in the 6 weeks 22 June – 2 August.** Jeffreys
  Beta(0.5, 0.5) posterior with 0/6: mean weekly hazard 0.5/7 = **0.071**; 95 % upper bound
  1 − 0.05^(1/6) = 1 − exp(−0.4993) = **0.393**.
- **Central estimate: ~0.09/week**, between the empirical 0.071 and the modelled 0.211 and weighted toward
  the empirical (six zero weeks with screening, two border labs at Bwera and Arua, 7-1-7 readiness), but
  nudged up because the DRC epidemic has grown a further 19 % in a week, because border-adjacent DRC zones
  became affected only in mid-July, and because Uganda's response posture has now stood down. Over the
  26 days from forecast_date to +4 (3.71 weeks): 1 − 0.91^3.71 = **0.295**; net of a ~5-day
  detection-and-reporting lag (effective 3.0 weeks) → 1 − 0.91^3.0 = **0.246**, plus ~0.03 for an
  already-seeded undetected importation → **~0.27**. I trim to **0.23** at +4 to reflect the frozen
  dashboard, i.e. that an event might occur without appearing in the reported series by the horizon.
- **Conditional on an importation, P(sustained onward transmission) ≈ 0.35** — Uganda's earlier chain did
  generate secondary transmission (5 locally acquired of 20; 4 health-worker infections in Kampala) — but a
  chain seeded early in the window will not yet *look* sustained at +1/+2, so early horizons load onto
  `plateau` and the split shifts toward `reacceleration` at +3/+4.

**Regime definitions used for Uganda** (necessary because a plateau at exactly zero is indistinguishable
from continued quiescence, and the country is now closed):
- `continued_trend` = zero-incidence quiescence persists; the outbreak stays closed.
- `reacceleration` = renewed **sustained** transmission — a re-introduction generating onward cases and
  re-establishing a growing series.
- `plateau` = the curve steps off zero to a very low non-zero level and flattens — a single detected
  re-introduction contained with no onward spread (net near-zero change in trajectory).
- `peak_decline` = a flare that clearly peaks and then declines within the window. **The alternative route
  the prior run allowed — formal establishment of sustained decline via 42-day completion ~27 August — is
  now closed, because the declaration happened on 28 July, before the window.** Hence `peak_decline` is
  0.01–0.04, and lower at +1/+2 than in the prior run.

**Uganda deaths.** Confirmed deaths have been 2 since Africa CDC's 28 May report; no new death for ~9
weeks. Uganda's outcome mix is 18 recoveries of 20 cases (CFR 10.0 %) against DRC's 44.9 %. A death-regime
change requires a new case *and* survival of the 1–2-week illness-to-death interval, so
P(death change) ≈ P(case change) × ~0.3–0.4. The floor of 0.01 per component at +1 is not zero because of a
**live bookkeeping route**: WHO counts Uganda at 21 cases / 3 deaths (including 1 probable) while
MoH/Africa CDC count 20 / 2, so a reconciliation could move the reported death count with no new
transmission at all.

---

## 8. Probabilities and the reasoning per cell

**DRC, cases** — `continued_trend` **0.50 → 0.42 → 0.38 → 0.36**. This is a large downward revision from
the prior run's 0.74 → 0.55, driven entirely by the batch-adjusted arithmetic: the first non-growth week of
the outbreak (540 vs 567; Rt proxy 0.91), Ituri falling ~26 %/week, and detection effort *improving* while
counts fall. `plateau` **0.28 → 0.26 → 0.24 → 0.22**: highest at +1, where a second flat week is the single
most likely non-trend outcome, then decaying as any plateau either converts to decline or reverts.
`peak_decline` **0.10 → 0.20 → 0.26 → 0.30**: needs peak plus sustained decline, so it is small at +1 and
becomes the modal change by +4. `reacceleration` **flat at 0.12** — raised from 0.08–0.09 last run because
the bar is now much lower (baseline only +4 to +16 %/week) and because North Kivu is compounding at ~2.2x/
week with a 68.8 % CFR, a fresh acceptance collapse in Butembo/Beni, and pending harmonisation dumps.
Aggregate change **0.50 → 0.58 → 0.62 → 0.64** (prior run: 0.26 → 0.45).

**DRC, deaths** — `continued_trend` **0.56 → 0.48 → 0.43 → 0.40**; aggregate change
**0.44 → 0.52 → 0.57 → 0.60**, sitting below the case figures at every horizon (0.44 ≤ 0.50; 0.52 ≤ 0.58;
0.57 ≤ 0.62; 0.60 ≤ 0.64) to respect the 1–3-week case-to-death lag. `plateau` 0.24 → 0.21 mirrors the
case-side plateau arriving a week or two later; `peak_decline` 0.08 → 0.27 lags the case-side by roughly
one horizon; `reacceleration` flat at 0.12, sustained by the Ituri death-alert pipeline (88–93/day, 99 on
2 Aug, against a 39.8/day outbreak average), community deaths at 44.7 % of validated suspected cases, 63 %
of deaths occurring outside treatment centres, North Kivu's 68.8 % CFR and 35 % intra-ETC mortality, and
the demonstrated habit of attaching earlier deaths retrospectively (≥31 in the newest week alone).

**Uganda, cases** — `continued_trend` **0.94 → 0.88 → 0.82 → 0.77**; aggregate change
**0.06 → 0.12 → 0.18 → 0.23**, tracking the cumulative re-introduction hazard of ~0.09/week net of
reporting lag. Within it, `plateau` (a single contained re-introduction) 0.04 → 0.11 and `reacceleration`
(sustained renewed transmission) 0.01 → 0.08, the mix shifting toward `reacceleration` at the far horizons
because a chain seeded early in the window has time to declare itself. `peak_decline` 0.01 → 0.04, lower
than the prior run because the 42-day-completion route has already been consumed by the 28 July
declaration. Note these are *reported*-curve probabilities: the frozen dashboard means an unreported
re-introduction is a live possibility that this forecast deliberately does not score.

**Uganda, deaths** — `continued_trend` **0.97 → 0.95 → 0.93 → 0.91**; aggregate change
**0.03 → 0.05 → 0.07 → 0.09**, always well below the case values (0.03 ≤ 0.06; 0.05 ≤ 0.12; 0.07 ≤ 0.18;
0.09 ≤ 0.23) and reflecting Uganda's 10 % CFR plus the WHO-vs-MoH 3-vs-2 bookkeeping route.

Nothing is set at 0.00 or 1.00.

**Change versus the 2026-07-28 prior, and why.** DRC case `any_substantial_change` roughly doubles
(0.26 → 0.50 at +1; 0.45 → 0.64 at +4) and DRC death change more than doubles at +1 (0.20 → 0.44). Three
new facts drive this: (i) WHO's explicit 272-case / 174-death batch decomposition, which lets me strip the
22 July dump properly and reveals a −4.8 % case week and a −8.8 % (raw) / −19 % (adjusted) death week
rather than the +24 %/+14 % I estimated last week from a cruder single-day exclusion; (ii) Ituri's
provincial decline with detection effort simultaneously *improving*; (iii) capacity and CFR indicators all
easing. Uganda's change probabilities are essentially unchanged in aggregate (0.10–0.15 → 0.06–0.23,
lower at +1/+2 and higher at +3/+4) but re-composed: less `peak_decline` (route consumed), more
`reacceleration` at the far horizons.

---

## 9. Leading indicators to watch before the next run

1. **The batch component.** Read WHO's next weekly report for the "identified through retrospective data
   reconciliation" figure *before* computing any week-over-week ratio. Without it the ratio is
   uninterpretable: for the week to 26 July it was the difference between −36 % and −4.8 %.
2. **North Kivu daily confirmations and CFR.** 8 → 11 → 15 → 12 → 22 → 18/day with CFR 68.8 %. If NK
   sustains ≥20/day while Ituri stays ≤45/day, the national curve re-accelerates and `plateau` collapses.
   Watch whether NK's alert flow holds at ~730/day and whether its reporting completeness (25 of 34 zones)
   improves — an improving denominator will *raise* reported cases without more transmission.
3. **Ituri daily confirmations.** 53 → 87 → 52 → 53 → 49 → 39. Two more weeks below ~45/day would confirm
   a real Ituri peak; a bounce above ~70/day would restore `continued_trend`.
4. **Ituri death alerts** (88–93/day, 99 on 2 Aug, against a 39.8/day outbreak average) and the
   **community-death share of validated suspected cases** (44.7 % on 2 Aug, the period high). Both must
   fall before the death-side turn can be trusted; while they rise, the confirmed-death series has an
   unconverted backlog.
5. **Provincial reporting completeness.** Haut-Uele filed no alert slide on 1 and 2 August; Tshopo filed
   nothing on 2 August; Kambala, Logo and Damas list no contacts at all. Any apparent fall in validated
   suspected cases while provinces are missing is an artefact, not a turn.
6. **Isolation load and occupancy** (690–707 patients, 65.7–72.4 %) and **recoveries** (+26 %/week). If the
   isolation load falls while confirmations fall, the turn is real; if it rises while confirmations fall,
   the flattening is a capacity/detection artefact.
7. **Contacts under follow-up** (18 276 at 79.2 % coverage, 2 062 not seen, +510 new in Ituri on 2 Aug).
   Coverage crossing ~90 % while the absolute number falls would be the strongest single sign of an
   approaching peak.
8. **The pay dispute.** Whether the Mongbwalu blockade (3 Aug) became a strike, and whether the US$25 →
   US$12 premium cut spreads. A strike week manufactures a false plateau and the catch-up week a false
   re-acceleration.
9. **Uganda:** any new confirmed case; whether the MoH dashboard resumes moving (`total_persons_tested`
   stuck at 2 482 for a week); and any alert at Mahagi/Goli, Aru/Vurra or Ariwara/Odramacaku.

## 10. Key uncertainties

- **One week is thin evidence.** Weekly log ratios over the last five weeks are 0.202, 0.067, 0.306, 0.209,
  −0.049 (mean +0.147, SD ≈ 0.14): the newest observation is only ~1.4 SD below the running mean, and the
  week to 12 July already produced a near-flat 1.069x that reverted to 1.357x the next week.
- **The 28–29 July gap.** 172 of the week's 540 cases are an inferred two-day lump; if those days were
  actually low and later back-filled, the week to 2 August is understated and the week to 9 August will be
  mechanically overstated.
- **Whether the 22 July dump contained recent-onset cases.** WHO says the 272 batch cases "do not
  necessarily represent new infections … during the reporting period" — "not necessarily" is not "do not".
  If a third of them were recent, the week-to-26-July base rises and the newest week's fall deepens.
- **WHO-vs-government divergence** (~160 cases / 66 deaths on 30 July) means the *level* of the reported
  series depends on the source, and therefore so does any ratio computed across sources.
- **Haut-Uele and Tshopo remain unreliable** (no alert slides, no contact data, Wanie-Rukula outside the
  cumulative pending harmonisation). Their integration can generate spurious regime signals in either
  direction.
- **North Kivu's true size is unknown.** A 68.8 % CFR against Ituri's 41.7 % implies severe
  under-ascertainment; the reported NK curve can rise steeply purely from improving detection, which would
  read as `reacceleration` without any change in transmission.
- **Uganda's importation hazard is bracketed only loosely**: 0.071/week empirical vs 0.211/week modelled, a
  factor of 3. Whether the 27 May border closure was extended, eased or lifted still cannot be established
  from the repo, and Uganda's post-declaration surveillance intensity is undocumented.
- **The basis of Uganda's declaration is unresolved in the repo** (42 days from 16 June vs an early
  declaration from a 16 July discharge). If it was early, the residual risk of a late-emerging linked case
  is higher than my `reacceleration` figures assume.
- **No mobility data covers the forecast window.** The newest layers are April 2026 relocations and 18 May
  PoE means, so no behavioural signal can corroborate or refute the turn.
- The anchor is 2 days stale for the DRC and 7 days stale for Uganda relative to forecast_date.

## 11. Self-check

- `continued_trend + any_substantial_change = 1` at all 16 (country, metric, horizon) cells. Verified
  exactly.
- `any_substantial_change = plateau + peak_decline + reacceleration` at all 16 cells. Verified exactly
  (DRC cases 0.28+0.10+0.12=0.50, 0.26+0.20+0.12=0.58, 0.24+0.26+0.12=0.62, 0.22+0.30+0.12=0.64;
  DRC deaths 0.24+0.08+0.12=0.44, 0.24+0.16+0.12=0.52, 0.23+0.22+0.12=0.57, 0.21+0.27+0.12=0.60;
  Uganda cases 0.04+0.01+0.01=0.06, 0.08+0.01+0.03=0.12, 0.10+0.03+0.05=0.18, 0.11+0.04+0.08=0.23;
  Uganda deaths 0.01+0.01+0.01=0.03, 0.03+0.01+0.01=0.05, 0.04+0.01+0.02=0.07, 0.05+0.01+0.03=0.09).
- All probabilities in [0, 1], two decimals, none equal to 0.00 or 1.00.
- Death regime-change ≤ case regime-change at every horizon: DRC 0.44 ≤ 0.50, 0.52 ≤ 0.58, 0.57 ≤ 0.62,
  0.60 ≤ 0.64; Uganda 0.03 ≤ 0.06, 0.05 ≤ 0.12, 0.07 ≤ 0.18, 0.09 ≤ 0.23.
- 40 rows per country, 80 data rows plus header; header matches the required schema exactly.
- No monotonicity forced: DRC `plateau` declines across +1→+4 (0.28, 0.26, 0.24, 0.22) for cases and
  +2→+4 (0.24, 0.23, 0.21) for deaths while `peak_decline` rises; `reacceleration` is flat at 0.12 for both
  DRC metrics.
- Every figure traces to a file listed in section 1; all arithmetic is shown in sections 4 and 7.
