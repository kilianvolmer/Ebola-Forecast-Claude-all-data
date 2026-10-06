# Turning-point / regime-change forecast — 2026 Bundibugyo (BDBV) outbreak, DR Congo

**forecast_date:** 2026-10-06 (pipeline runtime contract)
**Information cutoff:** 2026-10-06T00:00:00Z
**Output:** `forecasts/turning_points/2026-10-06.csv` — **40 data rows** = 1 country (DRC) × 2 metrics × 5 events × 4 horizons
**Previous run (in-repo, used as prior and scoring target, not as a template):**
`forecasts/turning_points/2026-09-29.csv` + `reasoning/2026-09-29_turning-point-forecast.md`.
No `prior_forecasts/` mount this run. Every number below was re-derived from the refreshed repository data.

---

## Headline — the decline has broken. The curve has turned back up, and the laboratory data say it is real.

Last week I re-centred the reference regime on a **−13 %/week decline** after three consecutive down weeks
with a clean positivity/throughput corroboration. That decline lasted exactly one more week and then reversed.

On the anchor-aligned 7-day cadence the national series went **591 → 501 → 375 → 453 confirmed cases**: the
latest week is **+20.8 %** on its predecessor. On the Monday–Friday cadence (no weekend asymmetry at all) it is
**256 → 326, +27.3 %**. On the Sunday cadence the completed week to 27 September landed at **383** — inside the
380–416 range I projected last week — and the week to 4 October projects to **~451, +17.8 %**.

The discriminator I nominated last week settles this one too, and settles it the other way. **National testing
volume fell 6.1 % (Monday–Friday, 2 085 → 1 957 samples) while national positivity rose 4.38 percentage points
(12.28 % → 16.66 %) and confirmations rose 27.3 %.** Both epicentre provinces moved the same way: **Ituri
−7.9 % volume, +4.68 pp positivity, +24.5 % cases; North Kivu −8.8 % volume, +5.61 pp positivity, +43.2 %
cases** — North Kivu breaching the in-repo 5-pp threshold in the *adverse* direction. More confirmations on
fewer tests at a higher yield is the cleanest available evidence that incidence is genuinely rising, not that
detection widened. Corroborating load indicators move the same way: the national isolation census rose from its
**773 trough (26 September) to 846–869**, the first **new health zone in ten days** was added (**Alimbongo,
North Kivu, 2 October → 64 of 167**), and on **2 October North Kivu (33 cases) overtook Ituri (28) for the first
time in this series**.

So the forecast pivots again, and this time the central judgement is explicitly about *how much to believe one
week*. Twice in three runs I have let the freshest strongly-corroborated week set the drift and been
whipsawed. This run I state the shrinkage openly: the raw short-window reads are **+16 % to +27 %/week**, the
14–28-day reads are **−12.5 % to −12.9 %/week**, and I adopt a **60/40 short/long blend giving a reference
regime of +8 %/week (Rt proxy ≈ 1.17)**, not the +21 % the freshest week prints.

This file forecasts **the probability that the shape of the reported curve changes** — a regime classification
(`continued_trend` / `plateau` / `peak_decline` / `reacceleration`) at four point-in-time snapshots. It is
**not** a forecast of case or death counts, of spillover, or of under-ascertainment.

---

## 1. Sources actually read in this repository

| Source | Path | What was taken from it |
|---|---|---|
| **INSP daily national series (reference series)** | `data/processed/DRC_numerical_data_daily.csv` | cumulative confirmed cases / deaths / recoveries / isolation, rows **2026-05-14 → 2026-10-02**; the new rows 09-27 … 10-02; the 2026-09-16 death cell, blank last week, is now filled (3 605) |
| INSP series provenance | `data/processed/DRC_numerical_data_daily_metadata.json` | GitHub series `latest_date` **2026-10-02** / `latest_value` **8 442** (cases), **4 080** (deaths), **2 213** (recoveries), **846** (isolation); `insp_fallback` for **SitRep N°141 (01/02-10-2026)**; the historical `insp_gap_fallbacks`, `parser_preferred_overrides` and `github_parser_conflicts` (all pre-September) |
| Spread summaries (INSP / WHO-AFRO / Africa CDC) | `data/spread-summaries/spread_summary.json` | daily national, provincial and health-zone narrative to reporting day **2026-10-02** (SitReps N°136–N°141); DRC `status: "active"`, `last_confirmed_case_date` **2026-10-02**; the daily provincial splits and community/intra-CTE death splits for 27 Sep – 2 Oct; Ituri and North Kivu provincial cumulatives; the **Alimbongo (North Kivu) new health zone on 2 October, 64 of 167 nationally, 17 of 34 in North Kivu**; the 2 October North Kivu zone breakdown (Beni 9, Katwa 8, Alimbongo 4, Mabalako 3, Butembo/Kalunguta/Kayna 2, Kyondo/Lubero/Musienene 1) |
| NPI summaries | `data/npi-summaries/npi_summary.json` | **daily national samples analysed and positivity 22 September – 2 October**; **daily provincial (Ituri / North Kivu) samples analysed and positives for the same window**; daily alerts reported 17 September – 2 October; national contacts under follow-up and follow-up rates 28 September – 2 October; Ituri and North Kivu safe-burial alerts, burials and completion 27 September – 2 October; patients in isolation nationally and in Ituri 28 September – 2 October; ring-opening coverage in Ituri and North Kivu; WHO weekly aggregates for 14–20 September (15 668 alerts, 2 238/day, +14 %; contact workload +22 %; 1 176 burials on 1 359 death alerts) |
| Pharma summaries | `data/pharma-summaries/pharma_summary.json` | Ituri vaccination 66–158 persons/day, **cumulative 817 by 30 September**, with a **temporary ERVEBO stock-out interrupting Ituri vaccination on 30 September**; Bas-Uele **1 147 of a 13 202 target (8.7 %)** by 2 October, compassionate vaccination starting at Aketi (1 Oct) and Viadana (2 Oct); **frontline-provider (PPL) vaccination still not started in North Kivu** at the last explicit statement (26 September); Ituri bed census and admissions/exits 27 September – 2 October |
| Context summaries | `data/context-summaries/context_summary.json` | INSP key messages for 29 Sep – 2 Oct ("active and sustained community transmission in Ituri, North Kivu and Haut-Uele"; Sud Ubangi quiet; a lull in Tshopo); **no infection-prevention/hygiene kit supplied at all in Ituri on 1 and 2 October**, with **27 unswabbed bodies on 1 October and 10 on 2 October** attributed to want of inputs and teams at Mandima or to family refusals; **industrial action again cutting ring-opening coverage in Ituri on 2 October**; transport shortfalls for Kilo, Nia-Nia, Mandima, Damas and Fataki teams; national contact-follow-up falling back to 73 % on 2 October and the contact-denominator reconciliation problem (denominators varying ~9 % day to day); death-based ascertainment of validated suspects (122/425 on 30 Sep, 128/514 on 1 Oct, 115/405 on 2 Oct); traveller volumes 264 294 / 275 103 / 268 489; a 19-year-old traveller from Beni validated as a suspected case at Mambasa on 30 September; North Kivu CFR 59 % vs national 48 % |
| Web research — effectiveness / acceptance / other / flexible | `data/web_research/*.json` | **nothing in this corpus is published after 2026-09-28**, so it carries over unchanged from last run: the Beni provider strike from 21 September, the Damas (Djugu) suspension from 13 September, AP/WHO's "uncontrolled over a vast area", the ministry's "globally favourable" reading on data to 22 September, US$267 m + World Bank US$175 m + Canada $36 m, the 180-day plan of 26 September, the Kigonze displacement site (~19 000 people), the ACAPS thematic report (28 Sep, cut-off 26 Sep), the **operational positivity/volume framework (5-pp positivity, 20 % volume, both requiring contextual corroboration)**, INRB genomic **doubling time 11.7 d**, US CDC **R0 median 2.51 (IQR 2.27–2.82)**, and the 30 July forecast-evaluation preprint's 21-day horizon ceiling |
| Mobility mirror + description | `data/raw/bdbv2026_mobility_data/manifest.json`, `data/processed/README_bdbv2026_mobility_data.md` | manifest `checked_at` **2026-07-27T00:18:32Z**, unchanged; newest layers are April 2026 relocations, the 24 May short-trip annex and the 18 May PoE means — **no mobility layer covers 2026-09 or 2026-10** |

**Reconciliation rule applied.** Cadences are never mixed. `data/processed/DRC_numerical_data_daily.csv` is the
reference for all counts; the narrative summaries are used only to interpret it and to supply the laboratory,
alert, burial, bed and contact denominators the CSV does not carry. WHO's weekly aggregates are used only
against weekly quantities and only where stated (they currently reach 20 September for alerts and burials, and
nothing institutional in the repository assesses case incidence after 26 September). No wire or ministry figure
is used for the series.

**Data-integrity notes for this run.**

1. **Cases and deaths close exactly to the unit against the INSP narrative for every day 27 September –
   2 October** (worked in §4.1), and **each day's confirmations equal that day's laboratory positives exactly**.
   **Retrospective additions in the anchor week: 0** — a **seventh consecutive** zero-backfill week.
2. The recoveries and isolation columns, corrupted for 23–25 September in last week's file, are **repaired**:
   recoveries now read 1 951 / 1 966 / 2 001 / 2 033 / 2 070 for 22–26 September and isolation 885 / 893 / 848 /
   828 / 773, matching the narrative. The 2026-09-16 death cell, blank last week, now reads **3 605**.
   No earlier case or death cumulative was revised.
3. Daily sample volume is volatile (270 on 27 September, 474 on 30 September, 323 on 2 October), so all
   positivity comparisons below are made on **5- or 7-day aggregates**, never on single days.
4. **64 of 167 health zones (38.3 %) are affected** after Alimbongo (North Kivu) was added on 2 October — the
   first new zone since 19 September. North Kivu now has **17 of its 34 zones** affected.

**`anchor_date` = 2026-10-02** (Friday; SitRep N°141), the latest date in the reference series carrying either
cumulative value. **Anchor: 8 442 confirmed cases / 4 080 confirmed deaths**; crude cumulative CFR
4 080 / 8 442 = **48.33 %**. The anchor is **4 days stale** relative to `forecast_date`.

---

## 2. Framing

- **Country: DRC only** (`country` = `DRC`), per the launching contract. Ituri, North Kivu, Haut-Uele, Tshopo,
  Bas-Uele, Sud-Ubangi and South Kivu are **provinces, not countries**, and enter only through the provincial
  decomposition in §4.2D. Uganda and the other importation countries are out of scope.
- **Reporting week-ending = Sunday**, consistent with WHO's weekly cadence; INSP publishes daily.
- **forecast_date** 2026-10-06 is a Tuesday. **Horizons** = the first four Sundays strictly after it:
  **+1 = 2026-10-11, +2 = 2026-10-18, +3 = 2026-10-25, +4 = 2026-11-01.**
- **`days_from_anchor`** from 2026-10-02: 2 Oct → 11 Oct = **9**; then **16 / 23 / 30** (2 Oct → 31 Oct is 29
  days, +1 = 30).
- The anchor is a **Friday** while the horizons are Sunday-ending. §4.2 reports the Friday-aligned
  (anchor-aligned), Monday–Friday and Sunday-aligned series; all three agree in sign and closely in magnitude,
  so the two-day offset is immaterial and is stated rather than hidden.
- Each horizon is a **point-in-time snapshot**: the net regime at `horizon_date` versus the anchor trajectory,
  not a cumulative "emerged by +k". Probabilities are therefore **not** forced monotone across +1 → +4, and in
  fact `peak_decline` is essentially flat across horizons while `reacceleration` falls and `continued_trend`
  rises.
- **Generation time for the Rt proxy: Tg = 14 days**, justified from the repository exactly as in previous runs:
  the INRB genomic fit gives an early-phase doubling time of **11.7 days** ⇒ r = ln2/11.7 = 0.059243/day; the US
  CDC branching-process fit gives **R0 median 2.51**. exp(0.059243 × 14) = **2.29** and exp(0.059243 × 15) =
  2.43, both inside CDC's IQR 2.27–2.82, so Tg = 14 d is the value most consistent with two independent in-repo
  parameters. Every Rt proxy below is exp(r × 14) = exp(2 × weekly log ratio); with Tg = 15 d they would sit
  ~3–5 % further from 1.

---

## 3. Scoring the 2026-09-29 forecast, and what I changed

Horizon **+1 (2026-10-04)** of the previous run is five-sevenths observed (28 September – 2 October); +2/+3/+4
(2026-10-11 / -18 / -25) have not resolved.

**Setting.** The prior run's anchor Sunday week (w/e 27 Sep) was projected at 380–416, central ~390. It
**landed at 383** (8 116 − 7 733) — inside the range, below centre. Its death projection for the same week was
202–220, central ~204; it **landed at 192** (3 924 − 3 732), ten below the lower bound. So the prior run's
one-week arithmetic was good for cases and again slightly pessimistic for deaths.

**Cases at +1 — the prior run's modal call was wrong, but its hedge was nearly right.** Under the prior run's
own bands (`continued_trend` ḡ ∈ (−0.21, −0.05]; `plateau` (−0.05, +0.05]; `reacceleration` > +0.05;
`peak_decline` ≤ −0.21) the realised +1 log change is ln(451 / 383) = ln(1.17755) = **+0.1634** (the w/e 4 Oct
projection is worked in §4.2E). That is **`reacceleration`**, to which the prior assigned **0.28** — its
second-ranked category, 0.03 behind `continued_trend` at 0.31.

**Deaths at +1 — the same.** Realised ln(222 / 192) = **+0.1452**, above the prior's `reacceleration` threshold
of +0.08. The prior assigned **0.24**, second behind `continued_trend` at 0.37.

**Why the central call failed.** The prior run inferred a *persistent* −13 %/week regime from three
laboratory-corroborated down weeks. The corroboration was sound — Ituri's positivity really did fall 6.20 pp on
11.6 % more testing in 20–26 September — but it established only that the *level* had fallen, not that the
*rate* would persist. The very hazards the prior run listed (the 26 September Mandima surge, the Beni strike,
the North Kivu arm falling only 9 %) are the ones that materialised, and the North Kivu arm is now the fastest
growing in the country.

**What I changed as a result.**

1. **Re-centred the reference regime, and the sign flipped**: from **−0.13/week** to **+0.08/week** (§4.2C,
   §6). Regime labels are relative to "now", and "now" changed again.
2. **Stopped letting the freshest week set the drift.** The raw short reads are +0.149 to +0.242/week; I adopt
   **+0.08**, an explicit 60/40 blend of four short-window and four long-window estimates (§4.2C). This is the
   single most consequential change in this file and is a direct response to being whipsawed twice.
3. **Raised the case process SD from 0.149 to 0.160/week** (recomputed on 13 complete Sunday weeks, §4.2E) and
   **raised drift uncertainty from 0.075 to 0.095/week**, because the regime question has re-opened rather than
   closed.
4. **Raised the death process SD from 0.150 to 0.155/week**, held above the 0.113 empirical value for
   death-reconciliation risk.
5. **Moved the `peak_decline` shape-discount residue from `continued_trend` to `plateau`**, which is the
   adjacent category on the same side, and cut the discount from 0.85–0.95 to **0.80/0.88/0.93/0.95** — the
   task's classification rule is explicitly an *endpoint* comparison, so a heavy "clear peak and sustained"
   discount is not warranted beyond the +1 horizon where one week simply cannot establish a shape.
6. **Kept `reacceleration` high at +1** (cases **0.30**, deaths **0.27**) rather than decaying it from last
   week's 0.28/0.24. The upward hazard list is not only intact but larger: a new health zone, a North Kivu arm
   at +43 % Monday–Friday with frontline vaccination not started, Ituri kit stockouts and continuing industrial
   action, and 10–27 unswabbed bodies a day in Ituri whose resolution is a mechanical upward step.

---

## 4. DRC — growth read with arithmetic

### 4.1 The daily series closes exactly, so there is no compilation gap and no backfill

Daily new confirmations from the CSV cumulative, reporting days 27 September – 2 October:
8 116 − 8 067 = **49**; 8 171 − 8 116 = **55**; 8 224 − 8 171 = **53**; 8 300 − 8 224 = **76**;
8 376 − 8 300 = **76**; 8 442 − 8 376 = **66**.
Sum = 49 + 55 + 53 + 76 + 76 + 66 = **375**; cumulative check 8 442 − 8 067 = **375** ✔.
INSP's narrative matches every day (N°136 "49", N°137 "55", N°138 "53", N°139 "76", N°140 "76", N°141 "66"), and
the provincial splits sum exactly: 27+18+4 = 49; 36+12+5+2 = 55; 32+17+4 = 53; 43+31+2 = 76; 49+23+3+1 = 76;
33+28+3+2 = 66 ✔. **Retrospective component of the anchor week: exactly 0 cases (0.0 %)** — seventh consecutive
week.

Daily confirmed deaths, same six days, from the community post-mortem + intra-CTE split:
(18+5) = **23**, (17+13) = **30**, (22+6) = **28**, (28+8) = **36**, (19+5) = **24**, (22+16) = **38**.
Sum **179** = 4 080 − 3 901 ✔, and each day matches the CSV cumulative difference to the unit
(3 924−3 901 = 23; 3 954−3 924 = 30; 3 982−3 954 = 28; 4 018−3 982 = 36; 4 042−4 018 = 24; 4 080−4 042 = 38).

**Laboratory closure.** National positives equal national confirmations on every one of those days
(49/270, 55/380, 53/328, 76/474, 76/452, 66/323), and the provincial laboratory positives equal the provincial
confirmations exactly (Ituri 27, 36, 32, 43, 49, 28; North Kivu 18, 12, 17, 31, 23, 33). The two data streams
are internally consistent and carry no retrospective component.

### 4.2 Cases — three down weeks, then a decisive upturn on every alignment

**A. Anchor-aligned 7-day windows (Saturday→Friday, ending at the anchor).**

| 7-day window | Cumulative at end | New cases | Ratio | log ratio | Cases/day |
|---|---|---|---|---|---|
| 22–28 Aug | 5 945 | 5 945 − 5 458 = **487** | — | — | 69.6 |
| 29 Aug – 4 Sep | 6 522 | 6 522 − 5 945 = **577** | 1.1848 | +0.1696 | 82.4 |
| 5–11 Sep | 7 113 | 7 113 − 6 522 = **591** | 1.0243 | +0.0240 | 84.4 |
| 12–18 Sep | 7 614 | 7 614 − 7 113 = **501** | 0.8477 | −0.1652 | 71.6 |
| 19–25 Sep | 7 989 | 7 989 − 7 614 = **375** | 0.7485 | −0.2897 | 53.6 |
| **26 Sep – 2 Oct (anchor)** | **8 442** | 8 442 − 7 989 = **453** | **1.2080** | **+0.1890** | **64.7** |

**B. Monday–Friday alignment** (removes weekend asymmetry entirely).
7–11 Sep: 71+86+99+80+91 = **427**. 14–18 Sep: 87+59+71+66+73 = **356**. 21–25 Sep: 40+47+70+56+43 = **256**.
28 Sep – 2 Oct: 55+53+76+76+66 = **326**. Ratios 0.8337, 0.7191, then **326/256 = 1.2734 (+27.3 %)**.

**C. Derived parameters at the anchor (cases), and the drift I actually adopt.**

- **7-day:** 453/375 = 1.20800 → r = ln(1.20800)/7 = +0.188952/7 = **+0.026993/day**;
  **Rt proxy = exp(+0.37790) = 1.46**; **doubling time = ln2/0.026993 = 25.7 days**; **+20.8 %/week**.
- **Monday–Friday:** r = +0.241747/7 = **+0.034535/day**; **Rt proxy = exp(0.48349) = 1.62**;
  doubling 20.1 days; **+27.3 %/week**.
- **Sunday-aligned (projected, §4.2E):** +0.163432/week → r = **+0.023347/day**; **Rt proxy = 1.39**;
  **+17.8 %/week**.
- **14-day log-linear regression on the 14 daily counts 19 Sep – 2 Oct** (ln counts, t = 1…14,
  Σ(t−t̄)² = 227.5, Σ(t−t̄)·ln y = **+4.8526**): slope = 4.8526/227.5 = **+0.021330/day** → **+14.9 %/week**
  (weekly log +0.1493); **Rt proxy = exp(0.29862) = 1.35**; doubling 32.5 days. Cross-check: the mean of the
  last seven log counts (4.1539) minus the mean of the first seven (3.9636) is **+0.1903**, i.e. the same
  +19 % weekly step as window A.
- **21-day log-linear regression (12 Sep – 2 Oct, Σ(t−t̄)² = 770, Σ(t−t̄)·ln y = −5.4274):** slope
  **−0.0070486/day** → **−4.8 %/week**; Rt proxy 0.91.
- **14-day separation:** 453/591 = 0.766497 → r = −0.265898/14 = **−0.018993/day**; **Rt proxy = 0.77**;
  **−12.5 %/week**.
- **28-day (14-day blocks):** 19 Sep – 2 Oct = 8 442 − 7 614 = **828**; 5–18 Sep = 7 614 − 6 522 = **1 092**;
  ratio 0.758242 → r = −0.276786/14 = **−0.019770/day**; **Rt proxy = 0.76**; **−12.9 %/week**.
- **Four-week log-linear fit to the weekly totals 591, 501, 375, 453** (x = −1.5, −0.5, +0.5, +1.5;
  Σx² = 5; Σxy = −0.5437): slope **−0.1087/week** → **−10.3 %/week**.
- **EWMA (0.5 / 0.3 / 0.2) of the last three Sunday-aligned weekly log ratios** (+0.1634, −0.2153, −0.1858):
  0.5(+0.1634) + 0.3(−0.2153) + 0.2(−0.1858) = 0.0817 − 0.0646 − 0.0372 = **−0.0201/week**.

**The adopted reference drift ḡ₀.** Mean of the four short-window reads
(+0.1890, +0.2417, +0.1634, +0.1493) = **+0.1859**; mean of the four long-window reads
(−0.0493, −0.1384, −0.1087, −0.0201) = **−0.0791**. A 60/40 short/long blend gives
0.6(+0.1859) + 0.4(−0.0791) = 0.11154 − 0.03164 = **+0.0799 ≈ +0.08/week (Rt proxy exp(0.16) = 1.17)**.
The 60 % weight on the short reads is a judgement and rests on the laboratory corroboration in §4.4 (positivity
up on lower volume in both epicentre provinces); the 40 % on the long reads prices the facts that the 19–25
September base week was ~1.4 SD below trend and that the anchor week's 453 is still **23 %** below the 591 of
three weeks earlier. **This is the single most consequential number in the file and it is a judgement, not a
measurement.**

**D. Provincial decomposition.** The 19 September provincial split is taken from the laboratory positives of
that day (Ituri 38, North Kivu 14, others 6 = national 58), which the data stream guarantees equal that day's
confirmations.

| Province | 19–25 Sep | 26 Sep – 2 Oct | Change | Rt proxy (Tg 14 d) | Share of anchor week |
|---|---|---|---|---|---|
| **Ituri** | **223** | **272** | **+22.0 %** | 272/223 = 1.21973 → r = +0.028295/d → **1.49** | 60.0 % (was 59.5 %) |
| **North Kivu** | **118** | **151** | **+28.0 %** | 151/118 = 1.27966 → r = +0.035283/d → **1.64** | 33.3 % (was 31.5 %) |
| Haut-Uele / Tshopo / Sud-Ubangi | **34** | **30** | −11.8 % | 30/34 = 0.88235 → r = −0.017868/d → **0.78** | 6.6 % |
| **National** | **375** | **453** | **+20.8 %** | **1.46** | 100 % |

Monday–Friday cross-checks agree in sign and are steeper: **Ituri 151 → 188 (+24.5 %)**; **North Kivu
81 → 116 (+43.2 %)**. Both epicentre provinces rise on both alignments. On **2 October North Kivu reported
33 confirmed cases against Ituri's 28** — the first day in this series in which North Kivu led — spread across
ten health zones (Beni 9, Katwa 8, **Alimbongo 4 — newly affected**, Mabalako 3, Butembo 2, Kalunguta 2,
Kayna 2, Kyondo 1, Lubero 1, Musienene 1).

**E. Sunday-aligned weekly incidence (the cadence the horizons use).** The week to 26 July is shown with WHO's
272 retrospective cases stripped, as in every prior run.

| Week ending | Cumulative | New in week | Ratio | log ratio |
|---|---|---|---|---|
| 2026-08-16 | 5 021 | **640 — August peak week** | — | — |
| 2026-08-23 | 5 584 | 563 | 0.8797 | −0.1281 |
| 2026-08-30 | 6 100 | 516 | 0.9165 | −0.0872 |
| 2026-09-06 | 6 686 | 586 | 1.1357 | +0.1272 |
| 2026-09-13 | 7 258 | 572 | 0.9761 | −0.0242 |
| 2026-09-20 | 7 733 | 475 | 0.8304 | −0.1858 |
| **2026-09-27** | **8 116** | **383** | **0.8063** | **−0.2153** |
| *2026-10-04 (5 of 7 days)* | *8 442 at 2 Oct* | *326 in 5 d* | *—* | *—* |

**Projection for w/e 4 October.** The week needs Saturday 3 and Sunday 4 October. Recent Saturdays: 87 (12 Sep),
58 (19), 78 (26) → mean 74.3, last two 68.0. Recent Sundays: 58 (13 Sep), 61 (20), 49 (27) → mean 56.0.
Weekend share of its week ran 25.3 % (w/e 13 Sep), 25.1 % (w/e 20 Sep), 33.2 % (w/e 27 Sep) — mean **27.9 %**.
Additive method: 326 + 70 + 55 = **451**. Proportional method: 326 / (1 − 0.279) = **452**.
I take **~451, range 430–470**. Against 383 that is ratio 1.17755, **log +0.1634, +17.8 %**.

**Weekly log ratios, thirteen complete Sunday-aligned weeks:** +0.202, +0.067, +0.305, +0.209, −0.0488,
+0.0697, +0.1002, −0.1281, −0.0872, +0.1272, −0.0242, −0.1858, **−0.2153**.
Sum = **0.3909**, mean **+0.030069/week**. Σy² = 0.320960; Σ(y−ȳ)² = 0.320960 − 13(0.030069)² = 0.309206;
variance = 0.309206/12 = 0.025767 → **SD = 0.1605/week** (I use **0.160**).
**Trailing means:** last two weeks (incl. the projection) **−0.0260/week**; last three **−0.0792/week**; last
four **−0.0745/week**. The series has **never sustained a monotone run of more than three weeks** in thirteen
observations, and every two-week fall in it (640→563→516; 572→475→383) has so far been followed by a bounce.

### 4.3 Deaths — rising faster than cases, and the rise is concentrated in one component

| 7-day window (anchor-aligned) | New deaths | Ratio | log ratio | Deaths/day |
|---|---|---|---|---|
| 22–28 Aug | 2 862 − 2 606 = **256** | — | — | 36.6 |
| 29 Aug – 4 Sep | 3 134 − 2 862 = **272** | 1.0625 | +0.0606 | 38.9 |
| 5–11 Sep | 3 437 − 3 134 = **303** | 1.1140 | +0.1080 | 43.3 |
| 12–18 Sep | 3 676 − 3 437 = **239** | 0.7888 | −0.2372 | 34.1 |
| 19–25 Sep | 3 852 − 3 676 = **176** | 0.7364 | −0.3061 | 25.1 |
| **26 Sep – 2 Oct (anchor)** | 4 080 − 3 852 = **228** | **1.2955** | **+0.2589** | **32.6** |

- **7-day:** r = +0.258862/7 = **+0.036980/day**; **Rt proxy = exp(+0.51772) = 1.68**; doubling 18.7 days;
  **+29.5 %/week**.
- **Monday–Friday:** 166 (14–18 Sep) → 120 (21–25 Sep) → **156 (28 Sep – 2 Oct)**; 156/120 = 1.30 →
  **+30.0 %/week**; Rt proxy exp(0.52473) = **1.69**.
- **14-day separation:** 228/303 = 0.752475 → r = −0.284470/14 = **−0.020319/day**; **Rt proxy = 0.75**;
  **−13.3 %/week**.
- **28-day (14-day blocks):** 19 Sep – 2 Oct = 4 080 − 3 676 = **404**; 5–18 Sep = 3 676 − 3 134 = **542**;
  ratio 0.745387 → r = −0.293937/14 = **−0.020995/day**; **Rt proxy = 0.75**; **−13.7 %/week**.
- **Sunday-aligned:** 367 (w/e 16 Aug, peak) → 302 → 270 → 276 → 284 → 222 → **192** (w/e 27 Sep) → 156 in five
  days to 2 October. Recent Saturdays 38, 23, 49 (mean 36.7); recent Sundays 35, 33, 23 (mean 30.3); weekend
  share 25.7 %, 25.2 %, 37.5 % → mean 29.5 %. Additive 156 + 67 = 223; proportional 156/0.705 = 221 →
  **central ~222, range 205–240**, i.e. 222/192 = 1.15625, **log +0.1452, +15.6 %**.
- **Weekly death log ratios, six complete Sunday weeks:** −0.1948, −0.1120, +0.0220, +0.0286, −0.2462,
  −0.1451. Mean **−0.1079/week**; Σ(y−ȳ)² = 0.063566 → variance 0.012713 → **empirical SD 0.1128/week**.
  I nonetheless use **0.155/week**, because this series once attached **174 deaths retrospectively in a single
  July week** and because 70 % of its current content is post-mortem-confirmation-dependent.
- **Reference drift for deaths.** Short reads (+0.2589, +0.2624, +0.1452) mean **+0.2222**; long reads
  (−0.1422, −0.1470) mean **−0.1446**. The same 60/40 blend gives 0.6(0.2222) + 0.4(−0.1446) = **+0.0754**,
  i.e. essentially the same as the case reference (+0.0799). I then apply a **0.95 haircut** (§6.2) for the
  identified North Kivu post-mortem-confirmation catch-up, which is a one-off level effect.
- **The composition of the rise is the key diagnostic, and it cuts both ways.** Over the anchor week
  **community post-mortem confirmations of death were 160 of 228 (70.2 %)** against **68 intra-CTE (29.8 %)**.
  In the previous 7 days the split was approximately **107 / 69**. So the **entire** increase sits in the
  community component (**+49 %**) while in-facility deaths are **flat (−1.4 %)** on a census that rose
  (Ituri 380 → 378 with a 394–398 mid-week peak; national isolation 773 → 846). Two readings compete:
  (i) genuinely worsening community transmission and care-seeking, consistent with the case rise; and
  (ii) an **ascertainment catch-up in North Kivu**, where post-mortem confirmation coverage reached
  **45 of 47 alerts (29 Sep), 43 of 45 (30 Sep) and 51 of 51 — 100 % — on 2 October**, against Ituri's
  continuing shortfall (**safe-burial completion 62–73 %, 27 unswabbed bodies on 1 October and 10 on
  2 October**, attributed to want of inputs and teams at Mandima and to family refusals). Reading (ii) is why
  the death drift is haircut 5 % and why the death `reacceleration` is held **below** the case figure at every
  horizon rather than above it.
- **Post-mortem confirmations as a share of all new confirmations:** 160/453 = **35.3 %** in the anchor week
  against ≈ 107/375 = **28.5 %** the week before. Part of the *case* rise is therefore also death-driven
  confirmation, which is a genuine epidemiological signal (more community deaths) but a poor proxy for
  incidence of living cases.
- **Lag relationship.** Weekly deaths ÷ *same-week* cases: 50.1 % (w/e 27 Sep) → 222/451 = **49.2 %** — stable.
  Deaths ÷ *previous* week's cases: 192/475 = 40.4 % → 222/383 = 58.0 % (the jump is the mechanical result of
  the case trough, not a change in severity).
- **Crude cumulative CFR:** 48.36 % (26 Sep) → **48.33 %** (2 Oct). Provincial CFRs stay far apart:
  **North Kivu 979/1 657 = 59.1 %**, **Ituri 2 933/6 370 = 46.0 %** — so the rising North Kivu share
  (31.5 % → 33.3 % of weekly cases) mechanically pushes the national CFR and the death curve up even at
  constant transmission.
- **Recoveries** 2 070 (26 Sep) → **2 213** (2 Oct) = 143 in 6 days (**23.8/day**, down from 27.3/day).

### 4.4 Leading indicators — the laboratory data again decide, and this time against the decline

All comparisons are **Monday–Friday on Monday–Friday** (the only fully complete like-for-like window at the
anchor) unless stated.

| Indicator | 21–25 Sep | 28 Sep – 2 Oct | Change |
|---|---|---|---|
| **National samples analysed** | 384, 328, 453, 446, 474 → **2 085** (417.0/day) | 380, 328, 474, 452, 323 → **1 957** (391.4/day) | **−6.1 %** |
| **National positivity** | 256/2 085 = **12.28 %** | 326/1 957 = **16.66 %** | **+4.38 pp** |
| **Ituri samples analysed** | 172, 190, 257, 202, 315 → **1 136** (227.2/day) | 200, 175, 209, 291, 171 → **1 046** (209.2/day) | **−7.9 %** |
| **Ituri positivity** | 151/1 136 = **13.29 %** | 188/1 046 = **17.97 %** | **+4.68 pp** |
| **North Kivu samples analysed** | 180, 130, 162, 218, 135 → **825** (165.0/day) | 140, 124, 230, 142, 116 → **752** (150.4/day) | **−8.8 %** |
| **North Kivu positivity** | 81/825 = **9.82 %** | 116/752 = **15.43 %** | **+5.61 pp** |
| Alerts reported / day | 1 898, 2 806, 2 173, 1 877, 1 924 → **2 135.6** | 2 621, 1 971, 2 688, 2 402, 2 493 → **2 435.0** | **+14.0 %** |
| Validated suspected cases / day | ≈ **351** (20–26 Sep mean) | 425 (30 Sep), 514 (1 Oct), 405 (2 Oct) → ≈ **448** | **≈ +28 %** |
| Confirmed ÷ validated suspected | **16.09 %** | 76/425, 76/514, 66/405 → ≈ **16.3 %** | flat |
| Samples analysed per validated suspect | **1.18** | 1 957 / ≈ 2 240 = **0.87** | **−26 %** |
| National patients in isolation | 886 (19 Sep) → **773** (26 Sep) | 759, 851, 842, **869**, **846** (2 Oct) | **+9.4 % off the trough** |
| Ituri bed census / occupancy | 439 (19 Sep) → **380** (26 Sep), 37.4 % | 381, 392, **398**, 394, **378** (2 Oct), 36–39 % | flat / mild rise |
| National contacts under follow-up | ≈ 30 000–32 700 (22–26 Sep) | 30 159, 30 751, **32 363**, 31 092, **32 654** | rising |
| National contact follow-up rate | 84.5 % (21 Sep) → **74.7 %** (26 Sep) | 82 %, 78 %, 80 %, 81 %, **73 %** (2 Oct) | volatile, still weak |
| Ituri safe-burial completion | 82.0 % → **60.4 %** (late Sep) | 70 %, 73 %, 71 %, **62 %**, 71 % | still weak |
| North Kivu post-mortem confirmation coverage | — | 45/47, 43/45, **51/51 (100 %, 2 Oct)** | **catch-up complete** |
| Affected health zones | 63 of 167 for a full week | **64 of 167 on 2 Oct (Alimbongo, North Kivu)** | **first new zone in 10 days** |
| Ituri infection-prevention kits supplied | intermittent | **none at all on 1 and 2 October** | **worsening** |

Five readings follow.

**First, the rise is not a testing artefact — it is the opposite of one.** The in-repo operational framework
(`flexible_summary.json`) discriminates with a **5-percentage-point positivity change** and a **20 % testing-
volume change**, both requiring contextual corroboration. Nationally the volume change is **−6.1 %** (well
inside the band) while positivity rose **+4.38 pp** (just under the threshold); **North Kivu breaches the
positivity threshold outright at +5.61 pp on 8.8 % less testing**, and Ituri is at +4.68 pp on 7.9 % less
testing. **More confirmations, on fewer tests, at a higher yield, in both epicentre provinces** is the cleanest
available evidence of genuinely rising incidence. The contextual corroboration the framework asks for is
present: a new health zone, a rising isolation census, and a rising contact workload.

**Second, the surveillance funnel widened at the same time, which is a partial — but only partial — confounder.**
Alerts rose 14.0 % and validated suspected cases ~28 %, so the confirmed-per-validated-suspect ratio was
essentially flat (16.1 % → 16.3 %); on that metric alone some of the rise tracks a wider funnel. But
**samples analysed per validated suspect fell 26 %** (1.18 → 0.87): the system is testing *less* intensively
within a *larger* suspect pool and still confirming more. That combination cannot be produced by surveillance
expansion. I price the funnel widening as a haircut on the size of the real rise — which is exactly what the
60/40 blend in §4.2C does — not as a reversal.

**Third, North Kivu has become the engine and is the least-controlled arm.** +43.2 % Monday–Friday, +28.0 % on
7 days, Rt proxy **1.64**, positivity +5.61 pp, **17 of 34 health zones** affected with **Alimbongo newly
added on 2 October**, a **59.1 % cumulative CFR**, community refusals of decontamination at Katwa, only
10 of 24 (41 %) and 15 of 25 (60 %) identified case households reached by ring activity on 1 and 2 October, a
family attempting to remove a body by force from the Beni hospital morgue on 1 October — and **frontline-
provider vaccination that had still not started** at the last explicit in-repo statement. The one genuinely
improved indicator there is post-mortem confirmation coverage (100 % on 2 October), which is why part of the
province's case and death rise is a one-off ascertainment gain.

**Fourth, Ituri's rise is accompanied by deteriorating infection-prevention logistics, so its reported curve
probably understates it.** **No infection-prevention or hygiene kit at all was supplied in Ituri on 1 or
2 October**; **27 unswabbed bodies on 1 October and 10 on 2 October** are attributed to want of inputs and teams
at Mandima or to family refusals; **industrial action again cut ring-opening coverage on 2 October** (53 %);
transport is insufficient for the Kilo, Nia-Nia, Mandima, Damas and Fataki teams; community-feedback
completeness covers only 9 of the province's 28 affected zones. Each of these is simultaneously a control
failure (pushing true incidence up) and an ascertainment failure (pushing reported incidence down), so their
resolution is a discrete *upward* step in the reported series with no change in transmission. That asymmetry is
priced in the shock hazard in §6.1(b).

**Fifth, no intervention in the repository can plausibly bend the reported curve inside this window.**
Ituri had vaccinated a **cumulative 817 persons by 30 September** (66–158/day) and a **temporary ERVEBO
stock-out interrupted vaccination there on 30 September**; Bas-Uele stands at **1 147 of a 13 202 target
(8.7 %)**; North Kivu's frontline-provider campaign had not started. Efficacy against Bundibugyo remains
unproven in the repository and no trial can report inside four weeks. What has arrived is **capacity and
money** — new treatment-centre construction at Buta, Bafwasende, Kongakonga, Mangina and the Météo extension,
plus the September financing package and the 180-day plan. Money that settles arrears is **double-edged for
this forecast**: it improves control *and* restores reporting completeness, and the second effect looks exactly
like `reacceleration` with no change in transmission.

---

## 5. Confounders that can mimic (or mask) the turn

1. **Mean reversion from an unusually low base.** The 19–25 September week (375) sits **1.4 SD** below the
   13-week mean on the Sunday cadence; a large part of the +20.8 % rebound may be regression to the local mean
   rather than a new growth regime. This is the main reason the adopted drift is +0.08 and not +0.19.
2. **The alert/suspect funnel widened 14–28 % in the same week.** Some of the rise in confirmations tracks a
   wider funnel. Offset by the 26 % fall in testing intensity per suspect (§4.4, second reading).
3. **A one-off post-mortem-confirmation catch-up in North Kivu** (100 % coverage on 2 October against 86 %
   nationally in WHO's week to 20 September) mechanically raises both the case and the death counts without any
   change in transmission. This is why the death drift is haircut and the death regime-change probabilities are
   capped below the case ones.
4. **Ituri's ascertainment is moving the other way** (10–27 unswabbed bodies/day, no kits at all on 1–2 October,
   62–73 % burial completion, ring opening at 53 %), so Ituri's +22 % is more likely an under- than an
   over-statement. The two provincial biases partly cancel at national level, with unknown residual.
5. **Named industrial action remains live** — ring-opening coverage in Ituri explicitly attributed to it on
   2 October; Beni response providers on strike from 21 September; the Damas (Djugu) suspension since
   13 September; points of control in Haut-Uele and Ituri closed for non-payment. Settlement is a **reporting**
   event first and an epidemiological one second.
6. **Contact tracing cannot terminate this epidemic at current levels.** The national follow-up rate swung
   82 % → 73 % within the anchor week on a denominator that the in-repo context summary notes varies by ~9 %
   from day to day; roughly 32 000 contacts are listed against the ~420 000 expected figure WHO was cited for
   on 25 September. A rise driven by multi-focal seeding while tracing covers ~8 % of expected contacts is the
   configuration that produces long, high tails rather than clean peaks.
7. **Backlog / harmonisation dumps.** None in the anchor week (cases and deaths close to the unit, positives
   equal confirmations every day), but the series has produced two case dumps (22 July, +369 in a day; 272 of
   839 in the week to 26 July) and one death reconciliation (174 deaths attached retrospectively in a single
   July week).
8. **Amplification settings are live.** The Kigonze displacement site in Bunia (~19 000 people, security
   incidents since 20 September); a documented 19-year-old traveller from Beni validated as a suspected case at
   Mambasa on 30 September on 147 000–152 000 daily screened movements in Ituri alone; Bas-Uele still without a
   compliant treatment centre or an ambulance, holding 16 suspected patients in non-compliant transit
   structures at Poko, Bondo, Limba and Ko; Haut-Uele's Pawa and Wamba zones without a compliant centre.
9. **Right-truncation and weekday effects.** The anchor is a **Friday**; the Sunday that closes the horizon
   cadence (4 October) is not in the repository, and the week to 4 October is projected from five of seven days
   by two methods that bracket **451–452** with a stated range 430–470. All three alignments are reported and
   agree in sign.
10. **Ascertainment remains biased downward by an unknown, variable amount.** The IHR Emergency Committee has
    put the true size at 3–4× reported; **70.2 %** of confirmed deaths and **35.3 %** of confirmed cases in the
    anchor week arose from post-mortem confirmation.
11. **No mobility layer covers the forecast window.** Manifest `checked_at` **2026-07-27**; newest layers April
    2026 relocations, the 24 May short-trip annex and the 18 May PoE means. Nothing corroborates the provincial
    pattern behaviourally.
12. **No institutional source in the repository assesses case incidence after 26 September.** The newest WHO
    weekly aggregates in the repository cover **14–20 September** (alerts, contacts, burials); the whole
    `data/web_research` corpus stops at **2026-09-28**. Everything after is INSP's own daily bulletins, graded
    medium confidence — but they close arithmetically to the unit and reconcile against the laboratory stream,
    which is the strongest internal check available.

---

## 6. Regime definitions used, and the balance of forces

**Reference regime as of 2026-10-02: renewed growth of roughly +8 %/week (Rt proxy ≈ 1.17), after a
three-week decline that ended in the week to 27 September.** In the 7 days to 2 October: **453 confirmed cases
and 228 confirmed deaths**; cases **+20.8 % week-over-week (Rt proxy 1.46)**, **+27.3 % Monday–Friday
(Rt 1.62)**, but **−12.5 %/week over 14 days** and **−12.9 %/week over 28 days**; deaths **+29.5 %
week-over-week (Rt 1.68)** against **−13.3 %/week over 14 days**. **Ituri +22.0 % (Rt 1.49) on 7.9 % less
testing and 4.68 pp more positivity; North Kivu +28.0 % (Rt 1.64) on 8.8 % less testing and 5.61 pp more
positivity.** The adopted drift of +0.08/week is the 60/40 short/long blend of §4.2C, deliberately well below
the freshest reads.

Labels (ḡ = *average* weekly log change of weekly incidence from the anchor Sunday week, w/e 2026-10-04
≈ 451 cases and ≈ 222 deaths, to the horizon week):

**Cases** — `continued_trend` centred on ḡ₀ = +0.08/week with half-width 0.09 ≈ 0.56 SD of the weekly noise
(SD 0.160):
- `continued_trend` — the renewed growth regime persists: **ḡ ∈ (−0.01, +0.17]**, i.e. between −1 % and
  +18.5 % per week. This brackets the adopted reference (+0.08), the 14-day regression (+0.149), the
  Sunday-aligned projection (+0.163) and the 7-day read (+0.189), and also absorbs a mild fade to flat.
- `reacceleration` — a substantial upward break beyond the current rate: **ḡ > +0.17** (sustained ≥ 18.5 %/week,
  doubling ≤ 3.7 weeks), or a discrete upward step (a North Kivu multi-zone expansion; an Ituri
  input/industrial-action resolution producing a reporting catch-up; an arrears-settlement catch-up; a
  harmonisation dump; a Tshopo / Bas-Uele / Haut-Uele chain or detection catch-up; dispersal from Kigonze).
- `plateau` — **net near-zero change**: growth stops and incidence levels off, **ḡ ∈ (−0.08, −0.01]**. Against a
  +8 %/week reference this is a substantial change of regime. It also absorbs rise-then-fall-back and
  fall-then-rebound paths that net to approximately no change.
- `peak_decline` — a **clear peak followed by a sustained decline**: **ḡ ≤ −0.08** (≥ 7.7 %/week, halving
  ≤ 9.0 weeks), with a "clear peak and sustained" shape discount at the short horizons (§6.1a).

**Deaths** — centred on ḡ₀ ≈ +0.075/week, with **wider** bands (half-width 0.10) because the death series is
noisier and more ascertainment-driven: `continued_trend` ḡ ∈ (−0.025, +0.175]; `reacceleration` > +0.175;
`plateau` (−0.10, −0.025]; `peak_decline` ≤ −0.10.

**Note on convention.** Because the reference regime has flipped sign since last week, so has the meaning of
the labels. `continued_trend` now means "the renewed rise continues"; `plateau` means "the rise stops";
`peak_decline` means "the rise crests and reverses into a sustained fall". Readers comparing week to week must
compare the **bands**, not only the probabilities: last week `peak_decline` required ≥ 18.9 %/week *against an
already-falling baseline*; this week it requires ≥ 7.7 %/week *against a rising one*. A `peak_decline` of 0.20
this week against 0.17 last week is mostly a change of threshold.

**Balance of forces.**

*For `continued_trend` (the rise persists)* — positivity up 4.38 pp nationally, 4.68 pp in Ituri and 5.61 pp in
North Kivu, all on **lower** testing volume; testing intensity per validated suspect down 26 % while
confirmations rose 27 %; both epicentre provinces rising on both alignments, Rt proxies 1.49 and 1.64; a new
health zone after ten days without one; the isolation census up 9.4 % off its trough; contacts under follow-up
up to 32 654; INSP's own daily assessment of "active and sustained community transmission" in three provinces;
frontline vaccination not started in the fastest-growing province; Ituri with no infection-prevention kits at
all on 1–2 October, continuing industrial action and 10–27 unswabbed bodies a day.

*For `plateau`* — this is the natural resolution of a bounce off a 1.4-SD-low base: the 13-week series has
never sustained a monotone run beyond three weeks; the EWMA of the last three weekly log ratios is **−0.020**,
essentially flat; the anchor week's 453 is still 23 % below the 591 of three weeks earlier and 29 % below the
August peak week; the "others" provinces are falling (34 → 30) with INSP recording a lull in Tshopo and no case
in Sud Ubangi; the mature Ituri foci are thinning (Mongbwalu 1–2 confirmations/day, Rwampara 1–7);
capacity and financing improved materially through late September.

*For `peak_decline`* — the mid-September decline was real and laboratory-corroborated, so the response can
evidently bend this curve; recoveries continue at ~24/day; eight-plus zones are past 42 days; the bar is only
7.7 %/week against a reference that may itself be a one-week artefact of a low base; and the 28-day rate is
**still −12.9 %/week**, so a reversion to the four-week trend alone would land in this category.

*For `reacceleration`* — North Kivu at +43.2 % Monday–Friday with 17 of 34 zones, a brand-new zone and no
frontline vaccination; the asymmetric reporting hazard in Ituri (kits, teams, strike, unswabbed bodies) whose
resolution is a mechanical upward step; the arrears-settlement catch-up the September financing makes more
likely; the harmonisation-dump precedent; Bas-Uele and Haut-Uele structurally unready; Kigonze; and ~147 000
daily screened movements in Ituri alone.

### 6.1 Quantitative model (cases)

Model the cumulative log change of weekly incidence from the anchor Sunday week (w/e 4 Oct, ~451) to the
horizon week, G_k ~ N(m_k, s_k²).

**Drift — a weighted blend of three scenarios:**
- **(A) the renewed growth is real and persists** (~+10 %/week, decaying slightly):
  G = +0.10, +0.19, +0.27, +0.34. Weight **0.45**. *Rests on:* positivity up on lower volume in both epicentre
  provinces; testing intensity per suspect down 26 %; the new zone; the rising isolation census and contact
  workload; North Kivu's vaccination gap; Ituri's logistics collapse.
- **(B) the bounce is partly rebound; the curve plateaus at ~450–500/week**:
  G = +0.05, +0.05, +0.04, +0.03. Weight **0.35**. *Rests on:* the 1.4-SD-low base week; the EWMA of −0.020;
  thirteen weeks with no monotone run beyond three; the falling "others" provinces; thinning mature foci;
  arriving capacity and money.
- **(C) the September decline resumes after a short interruption** (~−10 %/week):
  G = −0.08, −0.18, −0.28, −0.38. Weight **0.20**. *Rests on:* the 28-day rate still at −12.9 %/week; the
  demonstrated ability of the response to bend this curve in 13–26 September; the possibility that the
  28 Sep – 2 Oct cluster is a transient burst (a Bunia run of 8 → 9 → 14 and a North Kivu
  post-mortem-confirmation catch-up).

m₁ = 0.45(+0.10) + 0.35(+0.05) + 0.20(−0.08) = 0.0450 + 0.0175 − 0.0160 = **+0.0465**
m₂ = 0.45(+0.19) + 0.35(+0.05) + 0.20(−0.18) = 0.0855 + 0.0175 − 0.0360 = **+0.0670**
m₃ = 0.45(+0.27) + 0.35(+0.04) + 0.20(−0.28) = 0.1215 + 0.0140 − 0.0560 = **+0.0795**
m₄ = 0.45(+0.34) + 0.35(+0.03) + 0.20(−0.38) = 0.1530 + 0.0105 − 0.0760 = **+0.0875**

**Dispersion:** process variance 0.160² = 0.0256 per week compounding, plus drift uncertainty **0.095/week**
(raised from 0.075 because the regime question re-opened). s_k = √(0.0256k + (0.095k)²):
s₁ = √0.034625 = **0.18608**; s₂ = √0.087300 = **0.29547**; s₃ = √0.158025 = **0.39752**;
s₄ = √0.246800 = **0.49679**.

**Thresholds:** `reacceleration` G > +0.17k (+0.17, +0.34, +0.51, +0.68); `continued_trend` lower bound
G > −0.01k (−0.01, −0.02, −0.03, −0.04); `peak_decline` G ≤ −0.08k (−0.08, −0.16, −0.24, −0.32).

| +k | m | s | z_reacc | P(reacc) | P(G ≤ −0.01k) | P(plateau) | z_peak | P(peak, raw) | P(cont) |
|---|---|---|---|---|---|---|---|---|---|
| +1 | +0.0465 | 0.18608 | 0.6637 | 1−Φ = **0.2535** | Φ(−0.3036) = 0.3807 | 0.3807 − 0.2483 = **0.1324** | −0.6798 | Φ = **0.2483** | **0.3658** |
| +2 | +0.0670 | 0.29547 | 0.9240 | **0.1778** | Φ(−0.2944) = 0.3842 | 0.3842 − 0.2212 = **0.1630** | −0.7683 | **0.2212** | **0.4380** |
| +3 | +0.0795 | 0.39752 | 1.0830 | **0.1394** | Φ(−0.2755) = 0.3915 | 0.3915 − 0.2108 = **0.1807** | −0.8037 | **0.2108** | **0.4691** |
| +4 | +0.0875 | 0.49679 | 1.1927 | **0.1165** | Φ(−0.2567) = 0.3987 | 0.3987 − 0.2060 = **0.1927** | −0.8203 | **0.2060** | **0.4848** |

Two adjustments, both documented:

**(a) "Clear peak and sustained" shape discount** on `peak_decline`, **0.80 / 0.88 / 0.93 / 0.95**, with the
residue to `plateau` (the adjacent category on the same side of the distribution; last week the residue went to
`continued_trend`, which I now regard as wrong under an endpoint-classification rule). The discount is steepest
at +1 because a single week after an upturn cannot establish a peak-and-sustained-decline shape at all:
peak → **0.1987 / 0.1946 / 0.1960 / 0.1957**; plateau → 0.1821 / 0.1896 / 0.1955 / 0.2030.

**(b) Discrete upward-shock hazard**, taken from `continued_trend`, split ⅔ to `reacceleration` and ⅓ to
`plateau`. Components (each traced to §4.4/§5): North Kivu multi-zone expansion (Alimbongo new; 17 of 34 zones;
no frontline vaccination) **0.04 / 0.04 / 0.03 / 0.03**; Ituri input/industrial-action resolution producing a
reporting and post-mortem-confirmation catch-up **0.03 / 0.03 / 0.03 / 0.02**; arrears settlement restoring
reporting and ring opening **0.02 / 0.03 / 0.03 / 0.02**; harmonisation/compilation dump **0.02** flat;
Tshopo / Bas-Uele / Haut-Uele new chain or detection catch-up **0.02** flat; Kigonze dispersal
**0.01 / 0.02 / 0.02 / 0.02**. Gross **0.14 / 0.16 / 0.15 / 0.13**, **halved to 0.070 / 0.080 / 0.075 / 0.065**
to avoid double-counting against an already-fat Gaussian upper tail.

| +k | continued_trend | plateau | peak_decline | reacceleration | sum |
|---|---|---|---|---|---|
| +1 | 0.3658 − 0.0700 = **0.2959** | 0.1821 + 0.0233 = **0.2054** | **0.1987** | 0.2535 + 0.0467 = **0.3001** | 1.0000 |
| +2 | 0.4380 − 0.0800 = **0.3580** | 0.1896 + 0.0267 = **0.2163** | **0.1946** | 0.1778 + 0.0533 = **0.2311** | 1.0000 |
| +3 | 0.4691 − 0.0750 = **0.3941** | 0.1955 + 0.0250 = **0.2205** | **0.1960** | 0.1394 + 0.0500 = **0.1894** | 1.0000 |
| +4 | 0.4848 − 0.0650 = **0.4198** | 0.2030 + 0.0217 = **0.2247** | **0.1957** | 0.1165 + 0.0433 = **0.1598** | 1.0000 |

Rounded to two decimals by the largest-remainder rule (so each horizon sums to exactly 1.00):
**DRC cases: 0.30 / 0.20 / 0.20 / 0.30 · 0.36 / 0.22 / 0.19 / 0.23 · 0.39 / 0.22 / 0.20 / 0.19 ·
0.42 / 0.22 / 0.20 / 0.16** (continued_trend / plateau / peak_decline / reacceleration).
`any_substantial_change` = **0.70 / 0.64 / 0.61 / 0.58**.

### 6.2 Quantitative model (deaths)

Same structure. **Drift:** the death reference (+0.0754) is within 0.005 of the case reference, so the death
path is tied to the case path, with a **0.95 haircut at every horizon** for the one-off North Kivu post-mortem-
confirmation catch-up (coverage reached 100 % on 2 October and cannot rise further, so that component of the
rise is not repeatable): **m = +0.0442, +0.0637, +0.0755, +0.0831**.
**Dispersion:** process SD **0.155/week** (empirical 0.113, held higher for death-reconciliation risk — 174
deaths were once attached retrospectively in a single July week), drift uncertainty 0.095/week →
s_k = √(0.024025k + (0.095k)²) = **0.18180, 0.29009, 0.39153, 0.49041**.
**Thresholds:** `reacceleration` G > +0.175k; `continued_trend` lower G > −0.025k; `peak_decline` G ≤ −0.10k.

| +k | m | s | z_reacc | P(reacc) | P(G ≤ −0.025k) | P(plateau) | z_peak | P(peak, raw) | P(cont) |
|---|---|---|---|---|---|---|---|---|---|
| +1 | +0.0442 | 0.18180 | 0.7195 | **0.2359** | Φ(−0.3806) = 0.3517 | 0.3517 − 0.2138 = **0.1379** | −0.7932 | **0.2138** | **0.4124** |
| +2 | +0.0637 | 0.29009 | 0.9869 | **0.1618** | Φ(−0.3920) = 0.3476 | 0.3476 − 0.1817 = **0.1659** | −0.9090 | **0.1817** | **0.4906** |
| +3 | +0.0755 | 0.39153 | 1.1481 | **0.1255** | Φ(−0.3844) = 0.3504 | 0.3504 − 0.1688 = **0.1816** | −0.9591 | **0.1688** | **0.5242** |
| +4 | +0.0831 | 0.49041 | 1.2579 | **0.1042** | Φ(−0.3734) = 0.3544 | 0.3544 − 0.1623 = **0.1922** | −0.9851 | **0.1623** | **0.5414** |

Adjustments:
**(a)** the same shape discount **0.80 / 0.88 / 0.93 / 0.95** with residue to `plateau` → peak
**0.1711 / 0.1599 / 0.1570 / 0.1542**; plateau 0.1807 / 0.1877 / 0.1934 / 0.2003.
**(b)** a discrete upward-shock hazard of **0.045 / 0.055 / 0.045 / 0.040**, split ⅔ / ⅓, covering: the Ituri
unswabbed-body backlog resolving (27 bodies on 1 October, 10 on 2 October, burial completion 62–73 %)
**0.03 / 0.03 / 0.03 / 0.02**; death reconciliation or backfill **0.02** flat; the 59.1 %-CFR North Kivu arm
growing fastest **0.02 / 0.03 / 0.02 / 0.02**; and the anchor week's case rise feeding the death series at a
one-to-two-week lag **0.02 / 0.03 / 0.02 / 0.02**. Gross 0.09 / 0.11 / 0.09 / 0.08, halved.
**(c)** **`plateau`, `peak_decline` and `reacceleration` each capped at their case counterparts** at every
horizon — because the death series is the more ascertainment-dependent of the two (70.2 % post-mortem-derived)
and should not carry more confidence in any regime change than the case series does. **The cap did not bind at
any horizon this week** (every death component is already below its case counterpart), so no mass was moved.

| +k | continued_trend | plateau | peak_decline | reacceleration | sum |
|---|---|---|---|---|---|
| +1 | **0.3674** | **0.1957** | **0.1711** | **0.2659** | 1.0000 |
| +2 | **0.4356** | **0.2060** | **0.1599** | **0.1985** | 1.0000 |
| +3 | **0.4792** | **0.2084** | **0.1570** | **0.1555** | 1.0000 |
| +4 | **0.5014** | **0.2136** | **0.1542** | **0.1309** | 1.0000 |

Rounded (largest remainder):
**DRC deaths: 0.37 / 0.19 / 0.17 / 0.27 · 0.43 / 0.21 / 0.16 / 0.20 · 0.48 / 0.21 / 0.16 / 0.15 ·
0.50 / 0.21 / 0.16 / 0.13**. `any_substantial_change` = **0.63 / 0.57 / 0.52 / 0.50**.

---

## 7. Probabilities and the reasoning per cell

**DRC, cases** — `continued_trend` **0.30 → 0.36 → 0.39 → 0.42**; aggregate change **0.70 → 0.64 → 0.61 →
0.58**. At **+1 the distribution is bimodal and almost flat on the upper side**: `continued_trend` 0.30 and
`reacceleration` 0.30 are tied, with `plateau` and `peak_decline` at 0.20 each. That is an honest
representation of a week in which the curve has just reversed direction: the dominant uncertainty is not *which
way* it is pointing but *how far it runs*.
`reacceleration` **0.30 → 0.23 → 0.19 → 0.16** is carried by North Kivu (+43.2 % Monday–Friday, Rt proxy 1.64,
a new health zone, 17 of 34 zones, frontline vaccination not started, a 59.1 % CFR, North Kivu outnumbering
Ituri for the first time on 2 October) and by the asymmetric reporting hazard in Ituri (no kits at all on 1–2
October, continuing industrial action, 10–27 unswabbed bodies a day, ring opening at 53 %). It decays across
horizons because a *four-week average* of ≥ 18.5 %/week requires a sustained reversal, not a one-week catch-up.
`plateau` **0.20 → 0.22 → 0.22 → 0.22** is nearly flat and is the structural call: thirteen weeks with no
monotone run beyond three, an EWMA of −0.020, an anchor week still 23 % below three weeks earlier, falling
minor provinces and thinning mature Ituri foci.
`peak_decline` **0.20 → 0.19 → 0.20 → 0.20** is also nearly flat. It is deliberately not small: the 28-day rate
is **still −12.9 %/week**, so a simple reversion to the four-week trend would land here; the response
demonstrably bent this curve once in September. It is held down at +1 only by the shape discount, since one
week cannot establish a peak.
`continued_trend` becomes modal from +2 because averaging over more weeks damps single-week noise and the band
widens in absolute terms.

**DRC, deaths** — `continued_trend` **0.37 → 0.43 → 0.48 → 0.50**; aggregate change **0.63 → 0.57 → 0.52 →
0.50**, below the case figures at every horizon (0.63 ≤ 0.70; 0.57 ≤ 0.64; 0.52 ≤ 0.61; 0.50 ≤ 0.58) with every
component also below its case counterpart without the cap having to bind.
`reacceleration` **0.27 → 0.20 → 0.15 → 0.13** is the largest change component at +1 — deaths rose faster than
cases in the anchor week (+29.5 % vs +20.8 %), the fastest-growing province carries a 59.1 % CFR, and Ituri's
unswabbed-body backlog is a mechanical upward step waiting to be released.
`plateau` **0.19 → 0.21 → 0.21 → 0.21** and `peak_decline` **0.17 → 0.16 → 0.16 → 0.16** mirror the case logic
one lag later and are each slightly below their case counterparts because the wider death bands make a
classified change harder to reach.
Both metrics' probabilities are held below their case analogues because **70.2 % of confirmed deaths are
post-mortem confirmations**, so the death series measures ascertainment at least as much as mortality.

Nothing is set at 0.00 or 1.00.

---

## 8. Leading indicators to watch before the next run

1. **National positivity on flat-to-lower volume — the metric that decided this week.** 12.28 % (21–25 Sep) →
   **16.66 %** (28 Sep – 2 Oct) on 417 → 391 samples/day. A further rise above **~19 %** on ≥ 380 samples/day
   would confirm `reacceleration`; a fall back below **~13 %** on stable volume would make `plateau` or
   `peak_decline` modal.
2. **North Kivu above everything else.** 81 → **116** confirmations Monday–Friday (+43.2 %), positivity
   9.82 % → **15.43 %**, **17 of 34 zones** with **Alimbongo new on 2 October**, CFR **59.1 %**, frontline
   vaccination not started. Watch Beni, Katwa, Butembo, Mabalako, Kalunguta, Kayna and Alimbongo daily counts
   and whether any further zone is added.
3. **The week to 11 October on the Sunday cadence.** 640 → 563 → 516 → 586 → 572 → 475 → 383 → ~451
   (projected). Read the completed week to 4 October first: it should land at **430–470**; a value **below
   410** means the five-day projection overstated and the bounce was transient. Then for w/e 11 October:
   **> 535** establishes `reacceleration`; **448–535** `continued_trend`; **417–447** `plateau`; **≤ 416**
   `peak_decline`.
4. **The same for deaths.** 367 → 302 → 270 → 276 → 284 → 222 → 192 → ~222 (projected). For w/e 11 October:
   **> 264** `reacceleration`; **217–264** `continued_trend`; **202–216** `plateau`; **≤ 201** `peak_decline`.
5. **The split between community post-mortem and in-facility deaths.** 160 community vs 68 intra-CTE in the
   anchor week (70.2 % / 29.8 %) against ~107/69 the week before. If intra-CTE deaths start to rise with the
   census, the mortality rise is real; if the whole rise stays in the community component while North Kivu's
   coverage sits at 100 %, it is incidence rather than catch-up — and if Ituri's coverage recovers, expect a
   one-off step.
6. **Ituri's supply and industrial-action file, read as a reporting event first.** No infection-prevention or
   hygiene kits at all on 1 and 2 October; 27 then 10 unswabbed bodies; ring opening at 53 %; transport short
   for the Kilo, Nia-Nia, Mandima, Damas and Fataki teams. Resolution should be expected to **raise** counts
   before it lowers them.
7. **Testing intensity per validated suspect.** 1.18 (20–26 Sep) → **0.87** (28 Sep – 2 Oct). A fall below
   ~0.75 would mean the system is losing the ability to test its own suspect pool, and the reported curve would
   start to understate incidence materially.
8. **Bed census and isolation load.** National 773 (26 Sep) → **846** (2 Oct), peak 869; Ituri 378–398 with
   occupancy 36–39 %. These are the least reporting-dependent load indicators available; a continued rise is
   the strongest corroboration of `continued_trend` or `reacceleration`.
9. **Contact follow-up and its denominator.** 82 % → **73 %** within the anchor week on denominators that move
   ~9 % day to day; ~32 650 listed against the ~420 000 expected figure. A sustained fall below ~70 % would
   raise both `plateau` and `reacceleration`.
10. **Any retrospective reconciliation.** Seven consecutive zero-backfill weeks. Read the next WHO external
    situation report (the newest aggregates in repo cover 14–20 September) and Africa CDC's briefs for a
    "retrospective data reconciliation" figure **before** computing any week-over-week ratio.
11. **New geography.** 64 of 167 zones after Alimbongo. Watch Haut-Uele (Pawa and Wamba still without a
    compliant treatment centre), Bas-Uele (no compliant centre, no ambulance, 16 suspected patients in
    non-compliant transit structures), Tshopo (a lull on 1–2 October) and Sud Ubangi (no case on 1–2 October).
12. **Vaccination reaching the second epicentre.** Ituri cumulative 817 by 30 September with a temporary
    ERVEBO stock-out that day; Bas-Uele 1 147 of 13 202 (8.7 %); North Kivu not started. None of this can bend
    the curve inside four weeks, but a start in North Kivu would change the +3/+4 picture for the next run.

## 9. Key uncertainties

- **The reference drift is the forecast.** +0.08/week is a 60/40 blend of reads that range from −0.138 to
  +0.242. At +0.19 (the raw 7-day read) `reacceleration` and `continued_trend` would dominate and
  `peak_decline` would collapse; at −0.02 (the EWMA) `plateau` would be modal everywhere. I have stated the
  blend and its weights explicitly rather than hiding the sensitivity, and the scenario weights (0.45 / 0.35 /
  0.20) are the second most consequential judgement.
- **I have now been whipsawed twice.** On 22 September I priced a fall as possibly artefactual and it was real;
  on 29 September I priced the fall as persistent and it reversed within a week. The lesson I have drawn —
  shrink the freshest week hard toward the multi-week average, and keep both tails fat — may itself be
  over-fitted to two observations. The widened drift uncertainty (0.095/week) is the hedge.
- **Part of the rise is an ascertainment gain that cannot repeat.** North Kivu's post-mortem confirmation
  coverage reached 100 % on 2 October. Part is an ascertainment *loss* in Ituri that could reverse upward at
  any moment. The net bias at national level is unknown in sign.
- **One week of rising positivity is strong evidence about direction and weak evidence about persistence.**
  The same framework said the opposite thing one week ago on equally clean data.
- **The epidemic's structure has shifted under the aggregate.** North Kivu's share of weekly cases went
  31.5 % → 33.3 % and it led the country for the first time on 2 October, with a CFR 13 points above Ituri's.
  A national curve that is the sum of a 46 %-CFR arm and a 59 %-CFR arm on moving weights will move its death
  series for compositional reasons alone.
- **No institutional source in the repository assesses incidence after 26 September**, and the entire web-
  research corpus stops at 28 September. The anchor week rests on INSP's daily bulletins alone — internally
  consistent to the unit, but unaudited externally.
- **My +4 horizon exceeds the defensible range identified in-repo.** The 30 July forecast-evaluation preprint
  concludes 21 days, not 28, is the longest routine operational horizon supportable by this outbreak's history,
  and separately shows official-trend extrapolation degrading sharply at phase transitions — which is exactly
  where this outbreak sits, for the fourth consecutive week.
- **The regime boundaries moved again, and their sign flipped.** `continued_trend` was centred at −0.13/week
  last week and at **+0.08/week** now; `peak_decline` was "≥ 18.9 %/week sustained" and is now "≥ 7.7 %/week
  sustained". Week-to-week comparisons of the probabilities alone are meaningless without the bands.
- **No mobility data covers the forecast window** (manifest checked 2026-07-27), so nothing corroborates the
  provincial pattern behaviourally — notably not the North Kivu → Ituri movement implied by the Beni traveller
  validated at Mambasa on 30 September.
- The anchor is **4 days stale** relative to `forecast_date`, and the Sunday that closes the anchor cadence
  (4 October) is not in the repository; the anchor week is projected from five of seven days.

## 10. Self-check

- `continued_trend + any_substantial_change = 1` at all 8 (metric, horizon) cells. Verified exactly:
  cases 0.30+0.70, 0.36+0.64, 0.39+0.61, 0.42+0.58; deaths 0.37+0.63, 0.43+0.57, 0.48+0.52, 0.50+0.50.
- `any_substantial_change = plateau + peak_decline + reacceleration` at all 8 cells. Verified exactly:
  cases 0.20+0.20+0.30 = 0.70; 0.22+0.19+0.23 = 0.64; 0.22+0.20+0.19 = 0.61; 0.22+0.20+0.16 = 0.58;
  deaths 0.19+0.17+0.27 = 0.63; 0.21+0.16+0.20 = 0.57; 0.21+0.16+0.15 = 0.52; 0.21+0.16+0.13 = 0.50.
- All probabilities in [0, 1], two decimals, none equal to 0.00 or 1.00.
- Death regime-change ≤ case regime-change at every horizon (0.63 ≤ 0.70; 0.57 ≤ 0.64; 0.52 ≤ 0.61;
  0.50 ≤ 0.58), and **each component is also ≤ its case counterpart at every horizon** (§6.2c; the cap did not
  need to bind).
- **40 data rows** plus header; header matches the required schema exactly:
  `forecast_date,anchor_date,days_from_anchor,country,metric,event,horizon,horizon_date,probability`.
  `country` = `DRC` on every row; `metric` ∈ {cases, deaths}; `event` ∈ the five required values;
  `horizon` ∈ {+1, +2, +3, +4}; `horizon_date` ∈ {2026-10-11, 2026-10-18, 2026-10-25, 2026-11-01};
  `anchor_date` = 2026-10-02 on every row; `days_from_anchor` = 9 / 16 / 23 / 30.
- **No monotonicity forced.** Case `plateau` is flat-to-rising (0.20, 0.22, 0.22, 0.22), `peak_decline` is
  non-monotone (0.20, 0.19, 0.20, 0.20), `reacceleration` falls (0.30, 0.23, 0.19, 0.16) and `continued_trend`
  rises (0.30, 0.36, 0.39, 0.42). The death profile is analogous.
- Each cell is an **endpoint comparison** of the net regime at `horizon_date` against the anchor trajectory, not
  a cumulative "emerged by +k".
- Every figure traces to a file listed in §1; all arithmetic is shown in §4, §6.1 and §6.2. The daily cumulative
  differences were checked to the unit against the INSP narrative for every day 2026-09-27 → 2026-10-02, the
  provincial daily splits were checked to sum to the national total on each of those days (49, 55, 53, 76, 76,
  66), the community-plus-intra-CTE death splits were checked to equal the national daily deaths (23, 30, 28,
  36, 24, 38) and to sum to 4 080 − 3 901 = 179, and the national and provincial laboratory positives were
  checked to equal the corresponding confirmations exactly on every day of the anchor week.
