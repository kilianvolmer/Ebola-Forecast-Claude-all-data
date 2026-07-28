# Turning-point / regime-change forecast — 2026 Bundibugyo (BDBV) outbreak, DRC + Uganda

**forecast_date:** 2026-07-28 (from run context; no clock available)
**Output:** `forecasts/turning_points/2026-07-28.csv` (80 rows = 2 countries x 2 metrics x 5 events x 4 horizons)
**Prior companion:** none — globbed `reasoning/**/*.md` and `forecasts/**/*.csv`, both empty. This is the first run, so no prior forecast is carried forward.

This file forecasts **the probability that the shape of the reported curve changes**, i.e. a regime
classification (`continued_trend` / `plateau` / `peak_decline` / `reacceleration`) at four point-in-time
snapshots. It is **not** a forecast of case or death counts, of spillover, or of under-ascertainment.

---

## 1. Sources actually read in this repository

| Source | Path | What was taken from it |
|---|---|---|
| INSP daily national series (DRC) | `data/processed/DRC_numerical_data_daily.csv` | cumulative confirmed cases/deaths, suspected cases in isolation, contacts seen in prev. 24 h |
| INSP series provenance | `data/processed/DRC_numerical_data_daily_metadata.json` | latest date 2026-07-25, values 3200 / 1405; SitRep N°72 (25-07-2026); gap-fallback dates 21, 24 July |
| Uganda MoH dashboard case series | `data/processed/uganda/numerical_data_uganda_cases.csv` | daily new / cumulative confirmed cases 2026-05-15 → 2026-07-21 |
| Uganda MoH dashboard snapshot | `data/processed/uganda/numerical_data_uganda_numerical_values.csv` | as-of 2026-07-21: 20 cases, 2 deaths, 0 admissions, 0 active contacts, 2482 tested |
| Uganda metadata | `data/processed/uganda/numerical_data_uganda_metadata.json` | `dashboard_as_of_date` 2026-07-21, "Updated 7 days ago" |
| Context summaries (INSP / WHO-AFRO / Africa CDC) | `data/context-summaries/context_summary.json` | WHO log-linear growth rate; INSP weekly-trend readings; Haut-Uele and Tshopo data-quality collapse; burial-team attacks; epidemic-curve completeness caveats |
| Spread summaries | `data/spread-summaries/spread_summary.json` | DRC country record (daily new confirmations 20–25 July, harmonisation note); Uganda country record (`status: silent`, last case 2026-06-21) |
| NPI summaries | `data/npi-summaries/npi_summary.json` | daily alerts / investigation rates / suspected cases validated; contacts under follow-up and coverage, 20–25 July |
| Pharma summaries | `data/pharma-summaries/pharma_summary.json` | PARTNERS (MBP134 + remdesivir) and EBO-PEP (obeldesivir) trials; DRC vaccine work still "preparatory"; free care in 4 Ituri zones |
| Web research — effectiveness | `data/web_research/effectiveness_summary.json` | contact-tracing shortfall (22–25 July); strikes at Elikya ETC; burial-capacity gaps; Uganda 42-day countdown; Oxford Phase I vaccine |
| Web research — acceptance | `data/web_research/acceptance_summary.json` | safe-burial refusal; 76 security incidents / 45 injured since 15 May (OCHA, 8 July) |
| Web research — other findings | `data/web_research/other_findings_summary.json` | WHO "true burden 2–4x official"; Uganda border closure (27 May); PM Ituri visit 23 July then strike resumption |
| Web research — flexible | `data/web_research/flexible_summary.json` | INRB phylodynamic doubling time; US CDC R0; WHO SEIRD cross-border importation probabilities; reconstructed-onset Rt / detection-ceiling preprint |
| Mobility mirror description | `data/raw/bdbv2026_mobility_data/README_bdbv2026_mobility_data.md` | dataset coverage and temporal limits |
| Cross-border PoE volumes | `.../data/cross-border-movements/processed/cross_border__poe_passengers__static.csv` | 7 PoEs, mean daily passengers into Uganda |
| Flowminder cohort mobility | `.../data/flowminder_short_trips/raw/drc-bvd_ituri-cohort_subscriber-days-2026_06_08-v1.0-external.csv` | prior-vs-follow-up log2 ratios of subscriber presence days |

**Reconciliation rule applied.** Where sources disagree on the same date I used WHO/INSP over aggregators
and never mixed cadences: Sunday week-endings are taken from WHO situation-report "as of" values
(31 May, 7, 14, 21, 28 June, 5, 12, 19 July — all Sundays, which is what fixes the reporting week-ending),
and intra-week values from the INSP daily series. The one Sunday I need that is absent from the INSP CSV
(2026-06-28) is taken from WHO's as-of-28-June figures (1307 cases / 377 deaths) quoted in
`spread_summary.json`; 2026-07-05, -07-12 and -07-19 agree between INSP and WHO. Africa CDC totals were
used only as corroboration (they combine DRC + Uganda).

---

## 2. Countries included / excluded

**Included — DRC (active).** Last confirmed cases notified 2026-07-25; 48 of 140 health zones affected
across five provinces (Ituri, North Kivu, South Kivu, Haut-Uele, Tshopo), 47 of them in active
transmission on 23–25 July. Outbreak not closed.

**Included — Uganda (contained-but-not-closed).** `spread_summary.json` records Uganda as `status: silent`,
last confirmed case 2026-06-21, 42-day countdown started 2026-07-16 when the last patient was discharged
after a second negative test; projected all-clear ~2026-08-27 (i.e. **after** my +4 horizon of 2026-08-23).
A contained chain that is not formally closed still counts, so Uganda is forecast — and for Uganda the
salient change is `reacceleration`, not plateau/peak.

**Excluded.**
- **France** — single imported case, no secondary transmission (WHO, 12 and 19 July). Excluded as a
  single imported/recovered case.
- **Germany** — a US humanitarian worker infected in Bunia was medevaced to a high-level isolation unit at
  Frankfurt University Hospital on 12 July; no local chain reported. Excluded as a single imported case.
- **Kenya** — preparedness assessment only (WHO, 12 July), no cases. Excluded.
- **South Kivu** is a *province*, not a country: 53 days without a case on 19 July and eligible for a
  provincial end-declaration, but the DRC national series remains active, so it does not change country
  inclusion.

---

## 3. Framing

- **Reporting week-ending = Sunday**, verified against the WHO as-of dates listed above and Africa CDC/INSP
  publication cadence. 2026-07-28 is a Tuesday, so 2026-07-26 is the most recent Sunday.
- **Horizons** (next four Sunday week-endings on/after 2026-07-28): +1 = 2026-08-02, +2 = 2026-08-09,
  +3 = 2026-08-16, +4 = 2026-08-23.
- **Anchors.**
  - DRC: `anchor_date` 2026-07-25, cumulative **3 200 confirmed cases / 1 405 confirmed deaths**
    (INSP SitRep N°72). `days_from_anchor` = 8 / 15 / 22 / 29.
  - Uganda: `anchor_date` 2026-07-21, cumulative **20 confirmed cases / 2 confirmed deaths**, 0 new cases,
    0 active contacts, 0 admissions (MoH dashboard as-of date; Africa CDC brief of 21 July identical).
    `days_from_anchor` = 12 / 19 / 26 / 33.
- Each horizon is a **snapshot** comparison of the regime at `horizon_date` against the anchor trajectory,
  not a cumulative "emerged by +k"; probabilities are therefore not forced to be monotone.

---

## 4. DRC — growth read with arithmetic

### 4.1 Cases

Cumulative confirmed cases at Sunday week-endings (INSP CSV; 28 June from WHO):

| Week ending | Cumulative | New in week |
|---|---|---|
| 2026-06-21 | 1 048 | — |
| 2026-06-28 | 1 307 (WHO) | 259 |
| 2026-07-05 | 1 624 | 317 |
| 2026-07-12 | 1 963 | 339 |
| 2026-07-19 | 2 423 | 460 |
| 2026-07-20→25 (6 d) | 3 200 | 777 (partial week) |

Week-over-week ratios: 317/259 = **1.22**; 339/317 = **1.07**; 460/339 = **1.36**.
Geometric mean 28 Jun → 19 Jul: (460/259)^(1/3) = 1.776^(1/3) = **1.211** → **+21.1 %/week**.
Growth rate r = ln(1.211)/7 = 0.19139/7 = **0.0273 /day (2.73 %/day)**.
Doubling time = ln2/r = 0.6931/0.0273 = **25.4 days**.
Rt proxy (generation time Tg ≈ 14 d) = exp(0.0273 x 14) = exp(0.3828) = **1.47**.

Independent in-repo cross-checks:
- WHO log-linear fit to daily incidence, 12 July: **2.3 %/day (95 % CI 2.0–2.5)** → Td = 30.1 d, Rt proxy
  exp(0.023 x 14) = **1.38**.
- Cori-method Rt on Richardson–Lucy-reconstructed onsets (medRxiv preprint, 17 July): **1.28 on 7 July**.
- INRB BEAST coalescent on 139 genomes (2 May – 23 June): doubling time **11.7 d (95 % HPD 6.8–17.5)** —
  the *earlier, faster* phase, with the authors noting possible deceleration by early June.
- Research Square preprint: 7-day doubling times 10.5 d (21–27 May) and 10.3 d (4–10 June).

So the case curve has decelerated from a ~10–12-day doubling time in May–early June to a **~23–30-day
doubling time in July**, with Rt proxy **≈ 1.3–1.5** — still clearly above 1, no week of decline yet.

**Last (partial) week, artifact-adjusted.** Daily new confirmations were 20 Jul +50, 21 Jul +63,
**22 Jul +369**, 23 Jul +68, 24 Jul +102, 25 Jul +125. INSP states explicitly that the 22 July jump
"resulted mainly from the integration of the harmonised Ituri and North Kivu provincial databases and did
not reflect the notifications of the previous 24 hours alone."
- Raw: 777/6 = 129.5/day vs prior week 460/7 = 65.7/day → ratio **1.97**, implying r = 0.0968/day,
  Td = 7.2 d, Rt proxy 3.9 — **implausible, artifact-driven**.
- Dropping 22 July: (50+63+68+102+125)/5 = 408/5 = **81.6/day** → 7-day equivalent 571 → ratio
  571/460 = **1.24 (+24 %/week)** → r = ln(1.24)/7 = **0.0307/day**, Td = **22.6 d**, Rt proxy
  exp(0.43) = **1.54**.

**Read: steady-to-mildly-accelerating exponential growth**, ~21–24 %/week, r ≈ 2.7–3.1 %/day,
Td ≈ 23–25 days, Rt ≈ 1.3–1.55. INSP's own weekly analysis calls weeks 25–30 a period of "sustained
transmission with a high level of viral circulation" at >300 confirmed cases/week — a *high plateau by
onset week* rather than an explosive rise, which is the main quantitative argument for putting real
weight on `plateau`.

### 4.2 Deaths

| Week ending | Cumulative deaths | New in week | Ratio |
|---|---|---|---|
| 2026-06-21 | 267 | — | — |
| 2026-06-28 | 377 (WHO) | 110 | — |
| 2026-07-05 | 521 | 144 | 1.31 |
| 2026-07-12 | 719 | 198 | 1.375 |
| 2026-07-19 | 967 | 248 | 1.25 |
| 2026-07-20→25 (6 d) | 1 405 | 438 (partial) | 2.06 raw |

Geometric mean 28 Jun → 19 Jul: (248/110)^(1/3) = 2.2545^(1/3) = **1.311** → **+31.1 %/week**
→ r = ln(1.311)/7 = **0.0387/day**, halving/doubling time = **17.9 days**,
Rt proxy = exp(0.0387 x 14) = **1.72**.
Artifact-adjusted last week (dropping the 22 July +236 death dump): 202/5 = 40.4/day → 283/week →
ratio 283/248 = **1.14 (+14 %/week)** → r = 0.0187/day, Td = 37 d, Rt proxy 1.30. The adjusted figure is
noisy because 54 % of the week's recorded deaths landed on the harmonisation day.

**CFR trajectory (crude, confirmed):** 25.5 % (21 Jun) → 28.8 % (28 Jun) → 32.1 % (5 Jul) →
36.6 % (12 Jul) → 39.9 % (19 Jul) → **43.9 % (25 Jul)**; i.e. +2.5 to +4 pp/week, monotone.
Deaths are growing **faster** than cases. Mechanisms visible in the repo: an increasing share of cases
first detected post-mortem (community deaths were 112 of 268 validated suspected cases on 13 July,
137 of 252 on 19 July, 102 of 322 on 20 July, 88 of 306 on 21 July), plus treatment-centre disruption
(Elikya strike 25 July, Nyankunde hospital storming 17 July, Mongbwalu ETC arson, generator failure).

**Read: deaths accelerating relative to cases.** Deaths lag cases by ~1–3 weeks, so any case-side plateau
would only surface in the death series after the +2/+3 horizon — the reason every death regime-change
probability is set below its case counterpart.

### 4.3 Leading indicators (all from `npi_summary.json` and the INSP CSV)

| Indicator | 13–19 Jul | 20–25 Jul | Change |
|---|---|---|---|
| Suspected cases validated / day (mean) | (268+418+389+236+192+252)/6 = **292.5** | (322+306+318+315+274+340)/6 = **312.5** | **+6.8 %** |
| Alerts recorded / day (mean) | (1156+1151+1270+1227+872+1103)/6 = **1 129.8** | (1310+1415+1484+1531+1937+1417)/6 = **1 515.7** | **+34 %** |
| Contacts under follow-up | 12 430 (13 Jul) → 10 519 (19 Jul) | 11 739 (20 Jul) → **15 440 (25 Jul)** | **+31.5 % in 6 days** |
| Contact follow-up coverage | 67–86 % | 82.0 → 77.2 → 74.5 → 73.9 → 76.4 → **77.8 %** | falling; Ituri 81.8 → 75.6 % |
| Suspected cases in isolation (CSV) | 753, 737, 725, 722, 724, 734 | 737, 738, 722, 766, 755, 773 | **flat, 722–780 for 19 days** |
| Contacts seen in prev. 24 h (CSV) | 8 382 (13 Jul) | **12 010 (25 Jul)** | +43 % in 12 days |

Two things follow. First, **validated suspected cases are essentially flat (+7 %) while confirmed cases
rose 24–97 % and alerts rose 34 %** — the front end of the pipeline is not accelerating anything like as
fast as the confirmed count, so a large share of the confirmed-case rise is ascertainment (more alerts,
decentralised labs, UNHAS sample flights) plus database harmonisation, not a step change in transmission.
Second, **contacts under follow-up jumped 31.5 % in six days** — a genuine forward-looking signal of more
incident cases in the next 1–3 weeks, which argues against an imminent turn.

Note a **column-label error** to carry forward: `national_suspected_cases_under_investigation` in
`DRC_numerical_data_daily.csv` matches, value for value, INSP's *contacts seen in the previous 24 hours*
(12 010 on 25 July, 11 100 on 24 July, 8 382 on 13 July). It is not a suspected-case count and must not be
used as one.

---

## 5. DRC — confounders that can mimic (or mask) a turn

1. **Database harmonisation dumps.** 22 July: +369 cases / +236 deaths in one day, explicitly attributed by
   INSP to integrating the harmonised Ituri and North Kivu provincial databases. Precedents: 28 May
   (+84, laboratory backlog clearance), 17 June (DHIS2 cleaning, 56 probable cases under validation),
   11 June (North Kivu revised *down* 44 → 40), 5 July (WHO reallocated 77 previously unallocated cases and
   10 deaths), 25 July (Haut-Uele revised 16 → 38 cases after harmonisation, CFR falling 62.5 → 52.6 %).
   These produce step changes that look like `reacceleration`, and the *following* week then looks like a
   `plateau` purely because the inflated base is hard to beat. This directly raises my +1 `plateau` mass.
2. **Detection ceiling.** Suspected cases in isolation have been pinned at 722–780 for 19 days; test
   turnaround exceeds four days in places with patients leaving before diagnosis (STAT/AP, 22 July);
   nine of twelve health posts in Djugu's Heritage health area closed (Radio Okapi, 15 July); WHO puts true
   burden at 2–4x official. A flat *reported* count with a rising death:case ratio is the classic
   detection-saturation signature — exactly the argument of the 17 July medRxiv preprint about the
   25 June – 13 July "plateau at 40–52 confirmed/day". Because I am forecasting the *reported* curve, this
   raises `plateau` probability without implying any transmission change; I flag it as an artifact risk.
3. **Right-truncation and missing report days.** No INSP report for 12 and 26 June, 2 July, 16 July, and a
   gap between 15 and 17 July; the newest one or two points are routinely revised upward. WHO explicitly
   shades its most recent weeks as incomplete, and its epidemic curves cover only 181/321 (31 May),
   481/550 (7 June) and 592/808 (14 June) confirmed cases with usable onset dates.
4. **New provinces with broken surveillance.** Haut-Uele's 24-h alert-investigation rate collapsed to
   8.9 % (4/45) on 24 July and 11.5 % (6/52) on 25 July, with ~40 alerts carried over daily, contact
   follow-up 72.1 % then 64.8 %, and no bed-capacity data at all; Tshopo's rate swung 86.7 % (22 Jul) →
   27.3 % (23 Jul) → 18.2 % (25 Jul). Provinces entering or being harmonised into the national count move
   the curve mechanically.
5. **Strike-driven under-reporting.** Response-worker strikes (Bunia General Hospital from ~15 July,
   Elikya ETC 25 July, epidemiologists/investigators/drivers/gravediggers per Euronews 24 July) suppress
   both care and reporting. A strike-week can manufacture a false plateau and a subsequent catch-up
   week a false re-acceleration.
6. **Death backfill.** Community deaths are confirmed post-mortem days after they occur; 84.7 % of the
   59 deaths added on 6 July were community deaths. Death-series week boundaries are therefore soft.

---

## 6. DRC — balance of forces behind the probabilities

**Against a turn (favours `continued_trend`)**
- Rt proxy 1.3–1.55 sustained for ~10 weeks; not one declining week in the series.
- Transmission largely outside known chains: ~70–80 % of new cases from unknown chains (STAT/AP 22 July;
  Xinhua/Africa CDC DG 22 July); of ~97 000 contacts that *should* have been traced, ~10 000 identified and
  ~8 500 under follow-up (<9 % coverage of expected contacts).
- Contacts under follow-up +31.5 % in six days; 15 440 on 25 July with only 77.8 % seen.
- Continuing geographic expansion: 48 of 140 health zones (Rungu, Haut-Uele, added 23 July); new
  transmission in Isiro (5 confirmed + 2 community deaths in 24 h, 21 July); first case in Mahagi on the
  Ugandan border 15 July; Kisangani urban cases.
- Response degradation, not improvement, in the anchor week: recurring strikes over months of salary
  arrears; burial-team attacks (Muchanga bridge; Nyankunde paralysis) repeated as INSP's first-ranked
  challenge in every report 21–26 July; 76 security incidents / 45 injured since 15 May (OCHA);
  essential-medicine stock-outs "weakening overall patient care"; falling safe-burial acceptance.
- **No pharmaceutical lever can act within four weeks:** no licensed BDBV vaccine; DRC vaccine work is
  still "preparatory works … related to the vaccine strategies" (INSP, 25 July); the Oxford ChAdOx1-BDBV
  trial is Phase I in 50 UK adults with first doses ~13–27 July; PARTNERS (MBP134/remdesivir) and EBO-PEP
  (obeldesivir) are enrolling single-digit numbers of patients.
- Mobility has barely fallen: Flowminder cohort log2 ratios (12 Apr–3 May vs 18 May–8 Jun) are mostly
  −0.02 to −0.53, i.e. only ~1–30 % reductions in average presence days, and −0.059 for Nia-Nia itself.

**For a turn (favours `plateau` / `peak_decline`)**
- INSP's own weekly read is *sustained*, not accelerating: >300 confirmed/week across weeks 25–30, with
  weeks 25–26 previously described as the peak — a level high plateau by onset week.
- Extreme focality: five Ituri hotspots = 81.7 % of provincial and 72.8 % of national cases (19 July);
  Ituri = 88.6–89.3 % of cumulative cases. Highly focal epidemics can bend quickly when a few foci
  saturate, and the initial common-source cohorts (Mongbwalu, PK 51 mining site) have largely burnt through.
- Very large surge: alerts +34 %/week, lab decentralisation, free care in four priority Ituri zones,
  Prime-Ministerial visit 23 July, funding pledges.
- Detection-ceiling saturation can flatten the *reported* series (see confounder 2) irrespective of
  transmission — a genuine route to an observed `plateau`.
- Historical shape: filovirus outbreaks in this region typically turn within 3–6 months of the first
  acceleration; by 23 August the epidemic is ~5.5 months from the 1 April index cluster.
- Deceleration is already visible in the *rate*: doubling time has stretched from ~10–12 d (May–early June)
  to ~23–30 d (July). A continued stretch is the natural path into a plateau.

**For `reacceleration`**
- Further harmonisation dumps are likely (Haut-Uele under "revision for harmonisation", Tshopo denominators
  "still being consolidated").
- Urban seeding risk: Kisangani (Tshopo), Isiro (Haut-Uele), Goma (rumour that "Ebola does not exist in
  Goma", 8 July).
- But the baseline is *already* 21–24 %/week growth, so a *marked further* upward change is a demanding bar.
  Hence `reacceleration` is held at 0.08–0.09 for cases.

**Timing.** +1 is only 8 days from anchor: a recognisable regime change that fast is mostly limited to an
artifact-driven apparent plateau. `peak_decline` requires a peak *plus* sustained decline, which needs
roughly two or more weeks of downturn, so it stays very low at +1 (0.03) and grows to 0.13 by +4.

---

## 7. Uganda — read with arithmetic

**Anchor (2026-07-21):** cumulative 20 confirmed cases, 2 confirmed deaths, 0 new cases, 0 current
admissions, 0 active contacts under follow-up, 821 of 831 listed contacts having completed 21-day
follow-up, 18 recoveries, 2 482 persons tested.

- **Cumulative test positivity:** 20/2 482 = **0.81 %** (Africa CDC reported 0.89 % on 2 242 samples at
  13 July and 1.2 % on 1 787 samples at 2 July) — a *falling* positivity trend as testing volume grew.
- **Incidence:** 20 cases over 15 May – 21 June (38 days), then **0 new cases on every one of the 30 days
  22 June – 21 July**; the last non-zero day is 21 June (+1, the DRC–Uganda truck driver, symptomatic
  15 June, isolated 20 June). r = 0 over the last four weeks; doubling/halving time undefined; the local
  chain's observed Rt is 0.
- **Clock:** 30 days since last case at anchor, 37 days at forecast_date, 63 days at +4. But the *official*
  42-day countdown began 2026-07-16 (last patient's second negative test and discharge), so the formal
  all-clear falls ~**2026-08-27 — four days after my +4 horizon**. Uganda therefore remains an open,
  not-closed episode across all four horizons.
- **Screening/laboratory posture:** 5 465 travellers screened, 2 105 inbound and 1 714 outbound logged,
  594 of 604 alerts verified; two mobile laboratories at Bwera and Arua (Africa CDC, 13 July).

**Importation pressure (quantified from the repo).**
- `cross_border__poe_passengers__static.csv`: 7 points of entry, **4 357 mean daily passengers into
  Uganda** (Kamango/Busunga 1 308; Mutwanga/Mpondwe 1 047; Mahagi/Goli 593; Aru/Vurra 566;
  Ariwara/Odramacaku 448; Boga/Ntoroko 264; Binza/Busanza 131). The three DRC health zones now affected
  *and* border-adjacent (Mahagi, Aru, Ariwara) alone carry **1 607 passengers/day** into Uganda.
- The DRC epidemic is now ~5x the size it was when the WHO SEIRD model was calibrated (3 200 cases on
  25 July vs 598 on 8 June) and, unlike in May–June, includes health zones directly on the Ugandan border
  (Mahagi's first case 15 July).
- WHO stochastic SEIRD (Lancet ID, 25 June): 12-week cross-border importation probability for Uganda
  **94.2 %**. Converting to a weekly hazard: 1 − (1 − 0.942)^(1/12) = 1 − exp(ln 0.058 / 12)
  = 1 − exp(−0.2373) = **0.211/week**, implying a 4-week probability of
  1 − 0.789^4 = 1 − 0.387 = **0.61**.
- Empirical counter-evidence: **0 importations detected in the 5 weeks since 21 June** despite that hazard.
  Under a Jeffreys Beta(0.5, 0.5) posterior with 0/5 weeks, the mean weekly hazard is 0.5/6 = **0.083**, and
  the 95 % upper bound is 1 − 0.05^(1/5) = **0.451**.
- I take a central weekly hazard of **~0.10** (between the empirical 0.083 and the model 0.21, weighted
  toward the empirical because Uganda has held zero for five weeks with active screening, closed/partially
  closed crossings since 27 May, 7-1-7 readiness and two border labs — but nudged up because the
  border-adjacent DRC zones only became affected in mid-July). That implies a 4-week probability of at
  least one new confirmed case of 1 − 0.90^4 = **0.34**, consistent with the ~0.30–0.40 aggregate implied
  by my four snapshot probabilities.
- Conditional on an importation, P(sustained onward transmission) ≈ **0.35** — Uganda's earlier chain did
  generate secondary transmission (5–7 locally acquired of 20 cases, 4 health-worker infections in
  Kampala), but the country now has zero active contacts, a cleared ETU and a rehearsed response.

**Regime definitions used for Uganda** (necessary because a plateau at exactly zero is indistinguishable
from continued quiescence):
- `continued_trend` = zero-incidence quiescence persists (the current declining/quiescent regime continues).
- `reacceleration` = renewed **sustained** transmission — an importation or chain that generates onward
  cases, resetting the clock and re-establishing a growing series.
- `plateau` = the curve steps off zero to a very low non-zero level and flattens, i.e. a single detected
  importation contained with no onward spread (net near-zero change in trajectory).
- `peak_decline` = a flare that clearly peaks and then declines within the window, **or** the formal
  establishment of sustained decline (42-day completion, due ~27 August, just past +4) — hence 0.01–0.02.

**Uganda deaths.** Cumulative confirmed deaths have been 2 since Africa CDC's 28 May report (WHO counts 3
including one probable); no new death for ~8 weeks. A death-regime change requires a new case first, then
survival of the 1–2-week illness-to-death interval; Uganda's observed outcome mix is 18 recoveries of
20 cases (CFR 10 %), far better than DRC's 43.9 %. So P(death change) ≈ P(case change) x ~0.3–0.45,
which is what the CSV encodes (0.04 / 0.05 / 0.06 / 0.07 against 0.10 / 0.12 / 0.14 / 0.15).

---

## 8. Probabilities and the reasoning per cell

**DRC, cases** — dominant regime is `continued_trend` (growth persists), decaying 0.74 → 0.55 as the
window lengthens. `plateau` 0.15 → 0.23: at +1 it is mostly artifact-driven (post-dump base effect,
capacity-capped ascertainment); by +3/+4 it also carries genuine hotspot saturation and the stretching
doubling time. `peak_decline` 0.03 → 0.13: needs peak plus sustained decline, essentially impossible by
+1 and only plausible by +3/+4. `reacceleration` flat at 0.08–0.09: further harmonisation dumps and urban
seeding are real, but the bar is a *marked* increase on top of an already 21–24 %/week epidemic.

**DRC, deaths** — `continued_trend` 0.80 → 0.62; every regime-change probability sits below the
corresponding case figure (0.20/0.26/0.32/0.38 vs 0.26/0.34/0.40/0.45) to respect the 1–3-week case-to-death
lag and the rising CFR, which keeps deaths climbing even if cases flatten. `plateau` 0.11 → 0.21 (the
mirror of the case-side plateau arriving a week or two later, plus the post-dump base effect);
`peak_decline` 0.02 → 0.09; `reacceleration` 0.07–0.08, sustained by community-death backfill and
treatment-centre disruption.

**Uganda, cases** — `continued_trend` 0.90 → 0.85 (quiescence persists). `any_substantial_change`
0.10 → 0.12 → 0.14 → 0.15, rising mildly because border-adjacent DRC zones only became affected in mid-July
and the DRC epidemic keeps growing. Within that, `plateau` (single contained importation) 0.05–0.07 and
`reacceleration` (sustained renewed transmission) 0.04 → 0.07. `plateau` dips at +4 (0.06) while
`reacceleration` and `peak_decline` rise — a case imported early in the window would by 23 August either
have become sustained or resolved, so a "stepped-up-and-flat" snapshot is slightly less likely at the far
horizon. This is a deliberate non-monotonicity, permitted because each horizon is an endpoint comparison.

**Uganda, deaths** — `continued_trend` 0.96 → 0.93; change 0.04 → 0.07, always below the case values.

Nothing is set at 0.00 or 1.00.

---

## 9. Leading indicators to watch before the next run

1. **Validated suspected cases per day** (INSP): flat at ~290–315 through 25 July. A sustained fall below
   ~250/day would be the earliest genuine plateau signal; a rise above ~400/day the earliest
   re-acceleration signal.
2. **Suspected cases in isolation** (INSP CSV): pinned at 722–780 for 19 days. If this breaks upward while
   confirmed cases flatten, the flattening is a **capacity artifact**, not a turn. If it falls while
   confirmed cases fall, the turn is real.
3. **Contacts under follow-up and coverage**: 15 440 at 77.8 % on 25 July. Coverage crossing ~90 % while the
   absolute number falls would be the strongest single indicator of an approaching peak.
4. **Community-death share of validated suspected cases** (28–54 % in July) and the crude CFR
   (43.9 % on 25 July): a falling CFR means earlier detection and would support a real turn; a still-rising
   CFR means detection is losing ground.
5. **Hotspot concentration**: the five Ituri hotspots at 72.8 % of national cases (19 July). A break of
   concentration means new foci and re-acceleration; deeper concentration with falling counts means a peak.
6. **Ituri 24-h alert-investigation rate** (53.8–81.9 % over 20–25 July) and whether ETC strikes are
   resolved — both directly control how much of any observed turn is reporting versus transmission.
7. **Uganda**: any new confirmed case, or any alert at the Mahagi/Goli, Aru/Vurra or Ariwara/Odramacaku
   points of entry; and whether the 42-day clock (started 16 July) survives to ~27 August.

## 10. Key uncertainties

- Whether the 22 July step (+369 cases / +236 deaths) contained recent-onset cases or purely retrospective
  ones is not resolvable from the repo; it changes the artifact-adjusted weekly ratio from 1.24 to 1.97 and
  the Rt proxy from 1.54 to 3.9.
- WHO's own statement that the true burden is 2–4x official means the *reported* curve I forecast can turn
  while transmission does not (and vice versa). This forecast is explicitly about the reported curve.
- Haut-Uele's and Tshopo's series are unreliable (alert-investigation rates of 8.9–18.2 %, contact data
  "ND" for days). Their integration into national totals can generate spurious regime signals.
- Uganda's importation hazard is bracketed only loosely: 0.083/week empirical vs 0.211/week modelled, a
  factor of 2.5. Whether the 27 May border closure was extended, eased or lifted could not be established
  from the repo.
- No situation report later than 2026-07-25 (INSP) / 2026-07-21 (Uganda MoH) exists in the repo, so the
  anchor is 3 days (DRC) and 7 days (Uganda) stale relative to forecast_date.

## 11. Self-check

- `continued_trend + any_substantial_change = 1` at all 16 (country, metric, horizon) cells. Verified.
- `any_substantial_change = plateau + peak_decline + reacceleration` at all 16 cells (exact, no rounding
  drift). Verified.
- All probabilities in [0, 1], two decimals, none equal to 0.00 or 1.00.
- Death regime-change probability ≤ case regime-change probability at every horizon: DRC 0.20 ≤ 0.26,
  0.26 ≤ 0.34, 0.32 ≤ 0.40, 0.38 ≤ 0.45; Uganda 0.04 ≤ 0.10, 0.05 ≤ 0.12, 0.06 ≤ 0.14, 0.07 ≤ 0.15.
- 40 rows per country, 80 rows plus header; header matches the required schema.
- No monotonicity forced: Uganda cases `plateau` falls from 0.07 (+3) to 0.06 (+4); DRC cases
  `reacceleration` is flat at 0.09 across +2..+4.
- Every figure traces to a file listed in section 1.
