# Turning-point / regime-change forecast — 2026 Bundibugyo (BDBV) outbreak, DRC (+ Uganda, closed)

**forecast_date:** 2026-09-22 (from run context; no clock available)
**Output:** `forecasts/turning_points/2026-09-22.csv` (80 data rows = 2 countries × 2 metrics × 5 events × 4 horizons)
**Prior companion:** `reasoning/2026-09-15_turning-point-forecast.md` (newest, used as a **prior, not a template**),
with the 09-08 / 09-01 / 08-25 / 08-18 / 08-11 / 08-04 / 07-28 files as the longer series. Every number below was
re-derived from the refreshed repository data.

**Headline of this run — the reported national curve has turned down hard, the provincial engine has switched
off, and the single most important question is how much of the fall is a laboratory-throughput artefact.**
Last week's read ("slow national climb; Ituri falling, North Kivu surging at +40 %/week") has been overturned
in one week. On the Saturday-aligned 7-day window the national count is **472 (13–19 Sep) against 596
(6–12 Sep)** — **−20.8 %**; on the Friday alignment **501 (12–18 Sep) against 591 (5–11 Sep)**, **−15.2 %**; on
the Monday–Friday alignment **356 against 427**, **−16.6 %**. All alignments agree in sign for the first time in
the series, and they agree *downward*. Retrospective backfill in the anchor week is again **exactly zero**
(a fifth consecutive week). The driver is entirely provincial: **North Kivu collapsed from 269 to 133
confirmations (−50.6 %) while Ituri was flat-to-up (289 → 298, +3.1 %)**.

But the two provinces' laboratory data point in opposite directions, and only one of them is reassuring.
**North Kivu's fall is real**: throughput **146.5 → 156.4 samples/day (+6.8 %)** with positivity **24.40 % →
12.15 % (−12.25 pp)**, plus contact follow-up 69.2 % → 83.3 % and decontamination rings 65.9 % → 77.5 %.
**Ituri's flatness is not credible**: throughput **305.8 → 187.3 samples/day (−38.7 %)** with positivity
**14.15 % → 22.73 % (+8.58 pp)** — fewer tests, much higher yield, same case count — against a documented
backdrop of unpaid-arrears strikes (Damas from 13 Sep, Nizi decontamination teams 14 Sep), INSP's own repeated
listing of "weak upward reporting of data in several health zones" (16–19 Sep), hygiene-kit stockouts and 12 of
79 bodies unswabbed on 19 September. **Across the two provinces combined the entire week-over-week fall in
confirmations is matched by the fall in testing volume: throughput −24.0 %, confirmations −22.0 %, positivity
essentially unchanged at 17.47 % → 17.91 %.** The turn is therefore real in North Kivu, unverified nationally,
and this run prices it as such.

This file forecasts **the probability that the shape of the reported curve changes** — a regime classification
(`continued_trend` / `plateau` / `peak_decline` / `reacceleration`) at four point-in-time snapshots. It is
**not** a forecast of case or death counts, of spillover, or of under-ascertainment.

---

## 1. Sources actually read in this repository

| Source | Path | What was taken from it |
|---|---|---|
| INSP daily national series (DRC) | `data/processed/DRC_numerical_data_daily.csv` | cumulative confirmed cases / deaths / recoveries and isolation load, rows **2026-05-14 → 2026-09-18**; the new rows 09-13 … 09-18 |
| INSP series provenance | `data/processed/DRC_numerical_data_daily_metadata.json` | GitHub series `latest_date` **2026-09-16** / `latest_value` **7 475** (cases), **3 605** (deaths), **1 798** (recoveries), **905** (isolation); `insp_fallback` for **SitRep N°127 (18-09-2026)** with **7 614** / **3 676** (cases and deaths only); gap fallbacks for **N°126 (17-09-2026)** 7 541 / 3 639 and **N°123 (14-09-2026)** 7 345 / 3 545; the historical `insp_gap_fallbacks` and `parser_preferred_overrides` |
| Spread summaries (INSP / WHO-AFRO / Africa CDC) | `data/spread-summaries/spread_summary.json` | daily national, provincial and health-zone narrative to reporting day **2026-09-19** (SitReps N°122–N°128); DRC `status: "active"`, `last_confirmed_case_date` **2026-09-19**; Uganda `status: "ended"`, `last_confirmed_case_date` **2026-06-21**; province and zone cumulative totals at 19 September; border-zone records (Mutwanga active to **17 Sep**, Aru 28 Aug, Ariwara silent since 17 Aug, Mahagi ended 27 Jul) |
| Uganda MoH dashboard case series | `data/processed/uganda/numerical_data_uganda_cases.csv` | daily new / cumulative confirmed cases 2026-05-15 → **2026-07-28**; **zero every day from 2026-06-22** |
| Uganda MoH dashboard snapshot | `data/processed/uganda/numerical_data_uganda_numerical_values.csv` | rows 2026-07-21 and 2026-07-28; **`total_persons_tested` still 3 525**; 20 cases, 2 deaths, 0 admissions, 0 active contacts, 18 recoveries, 821/831 contacts completed, 5 465 travellers screened |
| Uganda metadata | `data/processed/uganda/numerical_data_uganda_metadata.json` | `dashboard_as_of_date` 2026-07-28, **"Updated 56 days ago"**, `case_series_end` 2026-07-28, 66 rows, `latest_total_persons_tested` 3 525 |
| NPI summaries | `data/npi-summaries/npi_summary.json` | **daily provincial laboratory throughput and positivity 13–19 September**; daily alerts recorded / verified / validated 13–19 September; national and provincial contact-follow-up numerators and denominators 13–19 September; Ituri safe-burial alerts, burials and body swabbing 13–19 September; PoE traveller volumes and alerts; North Kivu decontamination-ring coverage |
| Pharma summaries | `data/pharma-summaries/pharma_summary.json` | INSP bed capacity and occupancy 13–19 September (Ituri **1 015** beds, 472 → 439 patients, 46.5 % → 43.3 %; North Kivu 332 → 403 → 376 patients, standards-compliant capacity **228** beds at 94.7–98.2 %, no bed at Butembo or Katwa); Ituri daily admissions/exits; Tshopo therapeutic/PEP counts (146 treated at 17 Sep); WHO emergency supply pipeline US$ 12.84 m |
| Context summaries | `data/context-summaries/context_summary.json` | **INSP attributing the 19 September contact-follow-up retreat (87.8 % → 79.9 %) explicitly to "a fall in reporting completeness in several health zones"**; repeated listing of **"demotivation of Ituri's response actors linked to unpaid arrears"** and "weak upward reporting of data" 16–19 September; the **Nizi decontamination-team strike (14 Sep)** and Nzebi PoE strike; Ituri hygiene-kit supply interrupted mid-September with **none supplied on 18 September**; Ituri safe-burial swabbing gaps; daily positivity by province at 19 September |
| Web research — effectiveness | `data/web_research/effectiveness_summary.json` | **the Damas (Djugu, Ituri) response suspension from 13 September over three months of unpaid risk bonuses, interrupting patient care, contact tracing and safe burials**; **Health Minister Kamba (15 Sep) claiming the peak is passed with Rt "down to 0.9 from 1.2–2.0"**; **Muyembe (14 Sep) "Ituri's indicators are regressing"**; **Africa CDC's Mbala (16 Sep) "progress remarkable but uneven … some Ituri zones showing slight increases, the North Kivu curve still ascending"**; **WHO DG Tedros (16 Sep) "encouraging signs … in the most affected parts of Ituri" while the epidemic "continues to grow and to kill"**; **UN (16 Sep) transmission slowing since a mid-August peak but "still progressing exponentially in North Kivu"**; **MSF (20–21 Sep): North Kivu ≈ half of new cases and positivity there "risen sharply"; cases "plateaued in the original epicentre"**; **vaccination: 3 771 vaccinated at 17 September (3 063 Tshopo, 708 Bas-Uele), campaign launched in Bunia and Mongbwalu on Saturday 19 September**; Uganda's 21-day pupil quarantine |
| Web research — acceptance | `data/web_research/acceptance_summary.json` | the 19 September Bunia Ervebo launch (Ituri military governor taking the first dose) and mixed health-worker sentiment; MSF's BRAVO effectiveness study launched the same day; Logo health zone (Mahagi) with neither a confirmed nor a suspected case, 15 patients cured |
| Web research — other findings | `data/web_research/other_findings_summary.json` | **Uganda's closure of the Kasindi crossing with Beni, North Kivu (reported 17 September), disrupting trade**; **MSF (20 Sep) "believing the epidemic is under control would be an error" and Kergosien's warning that undetected chains are already established, set directly against WHO's "encouraging signs"**; the three-way tally discrepancy for the same week (government 7 022/3 398 at 10 Sep; WHO 6 757/3 267 at 7 Sep; a European agency 7 200/3 475 at 12 Sep); teachers' strike suspended and classes resuming; US/Canada travel measures |
| Web research — flexible | `data/web_research/flexible_summary.json` | **the operational positivity/volume framework (thresholds: 5-percentage-point positivity change, 20 % testing-volume change) with its finding that both require contextual corroboration to separate selective testing, surveillance expansion and laboratory constraints**; the 16 September subnational-escalation ecological study (61 zones, 108 reports, data through 6 September); Pathoplexus 847 BDBV-2026 sequences, latest collection **6 September**; Africa CDC ECG (16–17 Sep) recommending the PHECS be maintained; FTS revised DRC requirement US$2.13 bn, 49.4 % funded; IOM DTM ~423 000 IDPs across 54 sites in Ituri and North Kivu |
| Mobility mirror + description | `data/raw/bdbv2026_mobility_data/manifest.json`, `README_bdbv2026_mobility_data.md` | manifest `checked_at` **2026-07-27**; newest layers are April 2026 Flowminder relocations, the 24 May short-trip annex and 18 May PoE means — **no mobility layer covers 2026-08 or 2026-09** |
| Cross-border PoE volumes | `.../cross-border-movements/processed/cross_border__poe_passengers__static.csv` | 7 PoEs, **4 357** mean daily passengers into Uganda (Kamango/Busunga 1 308; **Mutwanga/Mpondwe 1 047**; Mahagi/Goli 593; Aru/Vurra 566; Ariwara/Odramacaku 448; Boga/Ntoroko 264; Binza/Busanza 131) |

**Reconciliation rule applied.** Cadences are never mixed. The daily INSP cumulative and the narrative daily
increments close **to the unit** for every reporting day 13–19 September (worked in §4.1). Where the CSV and the
narrative both exist they agree exactly (7 200 at 12 Sep unchanged since the last run; 7 614 at 18 Sep =
SitRep N°127 = `insp_fallback`). WHO's weekly "as of Sunday" series is used only against Sunday cumulatives;
the newest WHO external situation report in the repository still has a data date of **6 September** (6 686 /
3 226), so no institutional weekly source covers the anchor week. Wire and ministry-of-communication figures are
not used for the series: `other_findings_summary.json` documents three different tallies for the same week
depending on data date, and the in-repo Nyman preprint puts the median publication lag of the compiled official
figure at two days after its data date.

**Data-integrity notes.**
1. **Cases and deaths close exactly against the narrative for every day 13–19 September** (§4.1). Retrospective
   additions in the anchor week: **0**. The 12 September cumulative (7 200 / 3 475) is unchanged from last run.
2. **Recoveries are unusable after 2026-09-16.** The metadata records a parsed
   `national_cumulative_recovered_cases` of **"7"** for SitRep N°126 (17 Sep) — an evident parse failure against
   1 798 at 16 September — and no recovery value at all for N°127 (18 Sep). Recoveries are read only to
   2026-09-16 and are used qualitatively.
3. **Suspected-cases-in-isolation is blank for 09-17 and 09-18** in the CSV; the narrative gives national
   patients in isolation or in CTEs as **905 (13 Sep), 938 (14), 930 (15), 905 (16)** and **886 (19 Sep)**,
   which I use qualitatively only.
4. **The affected-health-zone denominator is unchanged at 167.** The numerator moved 62 → **63** in the anchor
   week (Nyankunde re-notifying on 18 September); geographic spread slowed to +1 zone with no new province.

**`anchor_date` = 2026-09-18** (SitRep N°127, a Friday), the newest day present in the designated numerical
series `data/processed/DRC_numerical_data_daily.csv`; cumulative **7 614 confirmed cases / 3 676 confirmed
deaths**. **Reporting day 19 September (SitRep N°128, 7 672 / 3 699) is available in
`spread_summary.json` and is arithmetically reconciled to the CSV (7 614 + 58 = 7 672; 3 676 + 13 + 10 = 3 699),
so it is used as a one-day corroborating extension throughout §4 but not as the CSV anchor.** The anchor is
**4 days stale** relative to `forecast_date`.

---

## 2. Countries included / excluded

**Included — DRC (active).** Last confirmed cases notified **2026-09-19** (58 new: Ituri 38, North Kivu 14,
Haut-Uélé 5, Tshopo 1). **63 of 167** health zones across **seven** provinces (Ituri, North Kivu, Haut-Uele,
Tshopo, South Kivu, Bas-Uele, Sud Ubangi). Outbreak not closed; INSP describes "active and persistent community
transmission" with at least one confirmed case in each of five provinces over the last seven days.

**Included but FLAGGED — Uganda (formally closed).** `spread_summary.json` records Uganda as `status: "ended"`
with `last_confirmed_case_date` **2026-06-21**; the Ministry of Health declared the outbreak over on
**28 July 2026** and WHO on **25 August 2026**. Under my own inclusion rule ("active/ongoing transmission,
**not formally closed**") Uganda fails and would be dropped. I keep it in the CSV, **explicitly flagged**,
because (a) the launching task names Uganda; (b) re-introduction into Uganda remains the leading cross-border
risk in the in-repo assessments; (c) comparability with the eight prior runs; (d) a re-introduction watch is
more informative than silence. **Consumers who require the strict "not formally closed" definition should drop
the 40 Uganda rows.** For Uganda the only meaningful regime change is a re-introduction.

**Excluded.**
- **France** — country-level record `status: "ended"`, first and last case both 2026-06-24, single imported and
  recovered case, no secondary transmission. Excluded as a single imported/recovered case.
- **Germany** — country-level record; single imported case (medevac) with **no local transmission reported**.
  Excluded.
- **Czechia, United Kingdom, United Arab Emirates** — a transferred contact, a precautionary asymptomatic
  evacuation, and a travel-history alert with no cases. Excluded.
- **Kenya, South Sudan, Rwanda, Burundi, CAR** — preparedness / modelled-importation only, no cases. Excluded.
- **Ituri, North Kivu, Haut-Uele, Tshopo, South Kivu, Bas-Uele and Sud Ubangi are provinces, not countries.**
  South Kivu remains affected-but-quiescent. Provincial status does not change country inclusion.

---

## 3. Framing

- **Reporting week-ending = Sunday**, verified against the newest situation reports: WHO's weekly external
  situation reports carry data as of Sundays (SR17 = 2026-09-06, SR15 = 23 August, SR14 = 16 August); INSP
  publishes daily (SitRep N°128 for reporting day 19 September, published 20 September).
- 2026-09-22 is a **Tuesday**. **Horizons** — the next four Sunday week-endings on/after forecast_date:
  **+1 = 2026-09-27, +2 = 2026-10-04, +3 = 2026-10-11, +4 = 2026-10-18.** (2026-09-27 is a Sunday: 22 Tue,
  23 Wed, 24 Thu, 25 Fri, 26 Sat, 27 Sun — which also confirms 18 September was a Friday and 19 September a
  Saturday, the alignments used in §4.)
- **Anchors.**
  - **DRC:** `anchor_date` **2026-09-18**, cumulative **7 614 confirmed cases / 3 676 confirmed deaths**
    (INSP SitRep N°127; crude CFR 3 676/7 614 = **48.28 %**). `days_from_anchor` = **9 / 16 / 23 / 30**.
    Corroborating one-day extension: 19 September, **7 672 / 3 699**, CFR **48.21 %** (SitRep N°128).
  - **Uganda:** `anchor_date` **2026-07-28**, cumulative **20 confirmed cases / 2 confirmed deaths**, 0 new
    cases, 0 admissions, 0 active contacts, 18 recoveries, **3 525 persons tested** (MoH dashboard as-of date,
    unchanged, "Updated 56 days ago"). `days_from_anchor` = **61 / 68 / 75 / 82**.
- The anchor is a **Friday** while the horizons are Sunday-ending. §4.2 reports the Sunday-aligned,
  Friday-aligned, Saturday-aligned and Monday–Friday series; all four agree in sign, so the offset is immaterial
  and is stated rather than hidden.
- Each horizon is a **snapshot**: the regime at `horizon_date` versus the anchor trajectory, not a cumulative
  "emerged by +k". Probabilities are therefore **not** forced monotone across +1→+4.

---

## 4. DRC — growth read with arithmetic

### 4.1 The daily series closes exactly, so the fall is not a reporting *gap* in the national compilation

Daily new confirmations from the CSV cumulative, reporting days 13–18 September:
7 258−7 200 = **58**; 7 345−7 258 = **87**; 7 404−7 345 = **59**; 7 475−7 404 = **71**; 7 541−7 475 = **66**;
7 614−7 541 = **73**. Adding SitRep N°128 for 19 September: 7 672−7 614 = **58**. Sum over 13–19 September
= 58+87+59+71+66+73+58 = **472**; cumulative check 7 672 − 7 200 = **472** ✔.
The INSP narrative matches for every one of those seven days (N°122 "58 new confirmed cases", N°123 "87",
N°124 "59", N°125 "71", N°126 "66", N°127 "73", N°128 "58").
**The retrospective component of the week is exactly 0 cases (0.0 %)** — a fifth consecutive week with no
backfill, and the 12 September cumulative is unchanged since the last run.

Daily confirmed deaths, same seven days, from the narrative's community + intra-CTE split:
(23+12)=**35**, (26+9)=**35**, (16+16)=**32**, (18+10)=**28**, (16+18)=**34**, (25+12)=**37**, (13+10)=**23**.
Sum **224** = 3 699 − 3 475 ✔, and each day matches the CSV cumulative difference to the unit
(3 510−3 475=35; 3 545−3 510=35; 3 577−3 545=32; 3 605−3 577=28; 3 639−3 605=34; 3 676−3 639=37).
**Community post-mortem deaths 137, intra-CTE deaths 87 over 13–19 September.**

Provincial closure at 19 September: Ituri **5 913**, North Kivu **1 402**, Haut-Uélé **307**, Tshopo **39**
(SitRep N°128 cumulatives). Ituri week = 5 913 − 5 615 = **298** = 44+57+35+41+37+46+38 ✔; North Kivu week =
1 402 − 1 269 = **133** = 12+21+21+27+20+18+14 ✔; others = 472 − 298 − 133 = **41**.

### 4.2 Cases — a sharp, all-alignment down-week

**A. Sunday-aligned weekly incidence** (the cadence the horizons use; the week to 26 July is shown with WHO's
272 retrospective cases stripped, as in every prior run). The week to 20 September is incomplete at the
19 September extension (six of seven days) and is shown as such.

| Week ending | Cumulative | New in week | Ratio | log ratio | Cases/day |
|---|---|---|---|---|---|
| 2026-07-26 | 3 262 | **567** (839 raw) | — | — | 81.0 |
| 2026-08-02 | 3 802 | 540 | 0.9524 | −0.0488 | 77.1 |
| 2026-08-09 | 4 381 | 579 | 1.0722 | +0.0697 | 82.7 |
| **2026-08-16** | **5 021** | **640 — peak week to date** | 1.1054 | +0.1002 | 91.4 |
| 2026-08-23 | 5 584 | 563 | 0.8797 | −0.1281 | 80.4 |
| 2026-08-30 | 6 100 | 516 | 0.9165 | −0.0872 | 73.7 |
| 2026-09-06 | 6 686 | 586 (WHO SR17 ✔) | 1.1357 | +0.1272 | 83.7 |
| 2026-09-13 | 7 258 | **572** | 0.9761 | −0.0242 | 81.7 |
| *2026-09-20 (6 of 7 days)* | *7 672 at 19 Sep* | *414 in 6 d* | *—* | *—* | ***69.0*** |

Last week's projection for the week to 13 September was 573–596 central ~586; it landed at **572**, just below
the range. Projecting the week to 20 September: Sundays in this series run 76 (16 Aug), 70 (23 Aug), 59
(30 Aug), 82 (6 Sep), 58 (13 Sep), mean 69.0. Adding 58–82 to 414 gives **472–496, central ~483** — i.e.
483/572 = **0.844, log ratio −0.169**, a **−15.6 %** week.

**B. Friday-aligned 7-day windows (complete weeks ending at the CSV anchor).**

| 7-day window | New cases | Ratio vs previous | log ratio | Cases/day |
|---|---|---|---|---|
| 15–21 Aug | 5 375 − 4 843 = **532** | — | — | 76.0 |
| 22–28 Aug | 5 945 − 5 375 = **570** | 1.0714 | +0.0690 | 81.4 |
| 29 Aug – 4 Sep | 6 522 − 5 945 = **577** | 1.0123 | +0.0122 | 82.4 |
| 5–11 Sep | 7 113 − 6 522 = **591** | 1.0243 | +0.0240 | 84.4 |
| **12–18 Sep (anchor)** | 7 614 − 7 113 = **501** | **0.8477** | **−0.1652** | **71.6** |

**C. Saturday-aligned (using the 19 September extension).** 6–12 Sep **596** → 13–19 Sep **472**;
ratio **0.7920**, log **−0.2332**.

**D. Monday–Friday alignment (removes the weekend asymmetry entirely).**
24–28 Aug: 72+57+81+69+82 = **361**. 31 Aug – 4 Sep: 86+64+92+94+86 = **422**. 7–11 Sep: 71+86+99+80+91 =
**427**. 14–18 Sep: 87+59+71+66+73 = **356**. Ratios 427/422 = 1.0118 (+1.2 %) then **356/427 = 0.8337
(−16.6 %)**.

**Derived parameters at the anchor.**
- **7-day (Friday):** 501/591 = 0.84772 → r = ln(0.84772)/7 = −0.165218/7 = **−0.023603/day**;
  **Rt proxy (Tg ≈ 14 d) = exp(−0.023603 × 14) = exp(−0.330436) = 0.72**; **halving time = ln2/0.023603 =
  29.4 days**.
- **7-day (Saturday, incl. 19 Sep):** 472/596 → r = −0.233242/7 = **−0.033320/day**; **Rt proxy = 0.63**;
  halving 20.8 days.
- **Mon–Fri:** r = −0.181847/7 = **−0.025978/day**; **Rt proxy = 0.70**; halving 26.7 days.
- **14-day separation (Friday):** 501/577 = 0.868284 → r = ln(0.868284)/14 = −0.141243/14 =
  **−0.010089/day**; **Rt proxy = 0.87**; **halving 68.7 days**; **−6.8 %/week**.
- **28-day (14-day blocks):** 5–18 Sep = 7 614 − 6 522 = **1 092**; 22 Aug – 4 Sep = 6 522 − 5 375 = **1 147**;
  ratio 0.952049 → r = −0.049148/14 = **−0.003511/day**; **Rt proxy = 0.95**; **−2.4 %/week**.
- **All four windows now agree in sign for the first time as a decline:** −15.2 % (7-day Friday), −16.6 %
  (Mon–Fri), −6.8 %/week (14-day), −2.4 %/week (28-day). **The reported national curve is falling, at a rate
  between −2 % and −16 % per week depending on window, Rt proxy 0.72–0.95.**
- **Weekly log ratios, eleven complete Sunday-aligned weeks:** +0.202, +0.067, +0.305, +0.209, −0.0488,
  +0.0697, +0.1002, −0.1281, −0.0872, +0.1272, −0.0242. Mean **+0.0720/week**; Σ squared deviations 0.18306,
  ÷10 = 0.018306 → **SD 0.1353/week**. Least-squares trend (x = 1…11, x̄ = 6): Σ(x−x̄)(y−ȳ) = **−2.5920**,
  Σ(x−x̄)² = 110 → slope **−0.02356/week²**; fitted value at the anchor week −0.046 against an observed
  −0.024, and at the projected week to 20 September −0.069 against a projected **−0.169**. **The latest week is
  ~0.10 below the long-run decay trend** — i.e. it is a genuine step down, not merely the trend continuing.
- **Mean of the last four Sunday-aligned log ratios: (−0.0872 + 0.1272 − 0.0242 − 0.169)/4 = −0.0383/week;**
  last five: **−0.0562/week**. **The multi-week regime is therefore a decline of about −4 % to −6 % per week**
  — the number the regime bands in §6 are centred on.

**E. Provincial decomposition — the engine switched off.** (Saturday-aligned 7-day windows, from the
cumulative provincial totals published with each daily narrative.)

| Province | 6–12 Sep | 13–19 Sep | Change | Cumulative at 19 Sep |
|---|---|---|---|---|
| **Ituri** | 5 615 − 5 326 = **289** | 5 913 − 5 615 = **298** | **+3.1 %** | **5 913** (77.1 % of national) |
| **North Kivu** | 1 269 − 1 000 = **269** | 1 402 − 1 269 = **133** | **−50.6 %** | **1 402** |
| Haut-Uélé / Tshopo / Bas-Uele / others | **38** | **41** | +7.9 % | 307 / 39 / … |
| **National** | **596** | **472** | **−20.8 %** | **7 672 / 3 699** |

Growth rates by province (7-day):
- **Ituri:** 298/289 = 1.03114 → r = +0.030664/7 = **+0.004381/day**; **Rt proxy = 1.06**; doubling 158 days.
  Mon–Fri check: 7–11 Sep 41+55+47+30+33 = **206**; 14–18 Sep 57+35+41+37+46 = **216**, **+4.9 %** — same sign.
- **North Kivu:** 133/269 = 0.49442 → r = −0.704423/7 = **−0.100632/day**; **Rt proxy = exp(−1.40885) = 0.24**;
  **halving time 6.9 days**. Mon–Fri check: 7–11 Sep 27+27+46+43+50 = **193**; 14–18 Sep 21+21+27+20+18 =
  **107**, **−44.6 %**.
- **Shares of the anchor week: Ituri 298/472 = 63.1 % (was 48.5 %), North Kivu 133/472 = 28.2 % (was 45.1 %),
  others 8.7 %.** North Kivu's single-day national share peaked at 54.9 % on 11 September and was 24.1 %
  (14/58) on 19 September.

### 4.3 Deaths — falling faster than cases, but for a composition reason that is not reassuring

| 7-day window (Friday) | New deaths | Ratio | log ratio | Deaths/day |
|---|---|---|---|---|
| 15–21 Aug | 2 557 − 2 272 = **285** | — | — | 40.7 |
| 22–28 Aug | 2 862 − 2 557 = **305** | 1.0702 | +0.0678 | 43.6 |
| 29 Aug – 4 Sep | 3 134 − 2 862 = **272** | 0.8918 | −0.1145 | 38.9 |
| 5–11 Sep | 3 437 − 3 134 = **303** | 1.1140 | +0.1080 | 43.3 |
| **12–18 Sep (anchor)** | 3 676 − 3 437 = **239** | **0.7888** | **−0.2372** | **34.1** |

- **7-day (Friday):** r = −0.237199/7 = **−0.033886/day**; **Rt proxy = exp(−0.474398) = 0.62**; halving
  20.5 days.
- **7-day (Saturday, incl. 19 Sep):** 224 vs 300 = 0.74667 → r = −0.292130/7 = **−0.041733/day**;
  **Rt proxy = 0.56**; halving 16.6 days.
- **14-day separation:** 239/272 = 0.878676 → r = −0.129337/14 = **−0.009238/day**; **Rt proxy = 0.88**;
  halving 75.0 days; **−6.3 %/week**.
- **28-day (14-day blocks):** 5–18 Sep = 3 676 − 3 134 = **542**; 22 Aug – 4 Sep = 3 134 − 2 557 = **577**;
  ratio 0.939341 → r = −0.062572/14 = **−0.004469/day**; **Rt proxy = 0.94**; **−3.1 %/week**.
- **Sunday-aligned:** 367 (w/e 16 Aug, peak) → 302 → 270 → 276 → **284** (w/e 13 Sep) → 189 in six days to
  19 September; recent Sunday deaths run 53, 38, 39, 51, 35 (mean 43.2), so the week to 20 September projects to
  **~224–240, central 232**, i.e. **−18.3 %** against 284. Last four Sunday log ratios: −0.1120, +0.0220,
  +0.0286, −0.2023 → mean **−0.0659/week**; last five → **−0.0917/week**.
- **The one-week-lag relationship broke this week.** Weekly deaths ÷ *previous* week's cases: 300/586 =
  **51.2 %**, 264/516 = **51.2 %**, and now **224/596 = 37.6 %** — a 13.6-pp break in a ratio that had been
  stable to the first decimal for two weeks. Either survival improved abruptly (implausible at that speed with
  intra-CTE deaths flat) or post-mortem confirmation capacity fell.
- **Composition says the latter is the larger part.** Community post-mortem deaths **137** and intra-CTE deaths
  **87** over 13–19 September (7 days), against **170** and **79** over 7–12 September (6 days). Per day:
  community **28.33 → 19.57 (−30.9 %)**; intra-CTE **13.17 → 12.43 (−5.6 %)**. **The community share of
  confirmed deaths fell from 68.3 % to 61.2 %.** In-facility mortality — the component least dependent on
  swabbing effort — is essentially flat, on an admitted cohort that is also essentially flat (national patients
  in isolation/CTEs 923 on 12 Sep → 905, 938, 930, 905 → **886 on 19 Sep**). Meanwhile **Ituri safe-burial
  alerts rose from 68/day (13 Sep) to 99–104/day (18–19 Sep)** while 12 of 79 bodies (15.2 %) went unswabbed on
  19 September and 10 at Fataki and Mandima on 15 September. **Rising burial demand with falling confirmed
  community deaths is the signature of a swabbing-capacity shortfall, not of falling mortality.**
- **Crude cumulative CFR:** 48.36 % (30 Aug) → 48.08 % (5 Sep) → 48.26 % (12 Sep) → **48.21 %** (19 Sep).
  Provincial CFRs at 19 September: **North Kivu 850/1 402 = 60.6 %**, Ituri 2 703/5 913 = 45.7 %,
  Haut-Uélé 126/307 = 41.0 %, Tshopo 14/39 = 35.9 %.
- **Weekly deaths ÷ weekly cases (same week):** 46.9 % → 50.3 % → **47.5 %** (224/472).
- **Recoveries** 1 671 (10 Sep) → 1 726 (13 Sep) → **1 798** (16 Sep) = 127 in 6 days (**21.2/day**, from
  24.6/day); Africa CDC gives 1 726 at 13 September against 1 563 at 6 September (163 in 7 days, 23.3/day).
  Values for 17–19 September are unusable (§1 note 2).

### 4.4 Leading indicators — is the fall real? (Real in North Kivu; not yet demonstrated in Ituri or nationally.)

| Indicator | 7–12 Sep (or 7–10 Sep) | 13–19 Sep | Change |
|---|---|---|---|
| **Ituri laboratory throughput** | **305.8** samples/day (7–10 Sep) | 211, 203, 177, 204, 165, 200, 151 → 1 311/7 = **187.3**/day | **−38.7 %** |
| **Ituri laboratory positivity** | 173/1 223 = **14.15 %** | 298/1 311 = **22.73 %** | **+8.58 pp** |
| **North Kivu laboratory throughput** | **146.5** samples/day (7–10 Sep) | 164, 151, 160, 217, 171, 116, 116 → 1 095/7 = **156.4**/day | **+6.8 %** |
| **North Kivu laboratory positivity** | 143/586 = **24.40 %** | 133/1 095 = **12.15 %** | **−12.25 pp** |
| **Two-province throughput** | 1 809/4 d = **452.3**/day | 2 406/7 d = **343.7**/day | **−24.0 %** |
| **Two-province positivity** | 316/1 809 = **17.47 %** | 431/2 406 = **17.91 %** | **+0.44 pp (flat)** |
| Alerts recorded / day | 1 957.3 (Mon–Sat 7–12 Sep) | 1 965, 2 022, 2 590, 2 819, 2 399 → mean **2 359** | **+20.5 %** |
| Validated suspected cases / day | ~394.8 | 351, 413, 423, 427 (17 Sep's 1 329 is a different denominator and excluded) → ~**404** | ~flat |
| **Confirmed ÷ validated suspected** | 514/2 369 = **21.70 %** | ≈ 472/2 828 = **16.69 %** | **−5.0 pp** |
| National contact follow-up | 87.6–88.0 % | 78.6 → 89.3 → 87.4 → 87.6 → 87.2 → 87.8 → **79.9 %** (19 Sep, INSP attributing the drop to reporting completeness) | volatile |
| **North Kivu contact follow-up** | **69.2 %** (13 Sep) | 86.9 → 83.3 → … → **81.4 %** (19 Sep) | **+12 pp** |
| North Kivu contacts under follow-up | 12 310 (12 Sep) | 12 490 → 13 717 → **12 981** (19 Sep) | +5.5 % |
| **North Kivu decontamination rings** | 29 of 44 (**65.9 %**) | 31 of 40 (**77.5 %**) | **+11.6 pp** |
| Ituri bed occupancy | 1 015 beds, ~46.9 % | 472 → 485 → 461 → 442 → 430 → 434 → **439** patients (**43.3 %**) | **−7 %** census |
| **North Kivu census** | 332 patients (145.6 %) | 348, 373, 376, **403**, 392, **376**; standards-compliant 228 beds at **94.7–98.2 %**, no bed at Butembo or Katwa | **+13 %** census |
| National patients in isolation / CTEs | 923 (12 Sep) | 905, 938, 930, 905, …, **886** (19 Sep) | ~flat |
| Ituri safe-burial alerts | 68 (13 Sep) | 79, 83, …, **104** (18 Sep), **99** (19 Sep) | **+46 %** |
| Ituri bodies unswabbed | 9 (13 Sep) | 10 (15 Sep), 11 of 80 (18 Sep), **12 of 79 = 15.2 %** (19 Sep) | worsening |
| Affected health zones | 62 of 167 | **63 of 167** (Nyankunde re-notifying 18 Sep) | +1, no new province |

Five readings follow.

**First, North Kivu's decline is epidemiological and well corroborated.** The in-repo operational framework
(`flexible_summary.json`) sets the discriminating thresholds at **a 5-percentage-point positivity change and a
20 % testing-volume change**. North Kivu breaches the positivity threshold by a factor of 2.5 **in the
reassuring direction** (−12.25 pp) with volume essentially stable (+6.8 %, well inside the 20 % band) — a
falling yield on an unchanged-to-larger denominator is the cleanest possible evidence of falling incidence.
It is corroborated by contact follow-up rising 69.2 % → 81–87 %, decontamination rings 65.9 % → 77.5 %, and
Kasindi reporting no case since the start of September. The **one dissonant fact is the census**: North Kivu's
hospitalised total rose 332 → 403 → 376 while confirmations halved. That census includes suspected cases and
reflects length of stay, but it is a genuine caution and it is why I do not treat North Kivu as settled.

**Second, Ituri's flat count is not credible as a transmission statement.** Ituri breaches **both** thresholds
simultaneously and **both in the artefact direction**: volume **−38.7 %** (nearly twice the 20 % threshold) and
positivity **+8.58 pp** (nearly twice the 5-pp threshold). The framework's own conclusion is that such a
combination "required contextual corroboration to distinguish selective testing, surveillance expansion and
laboratory constraints" — and the context here corroborates **laboratory and surveillance constraint**:
response workers in **Damas (Djugu) suspended all activities from 13 September** over three months of unpaid
risk bonuses, explicitly interrupting patient care, contact tracing and safe burials; **Nizi's decontamination
teams struck on 14 September** over non-payment; INSP itself lists "demotivation of Ituri's response actors
linked to unpaid arrears" **and "weak upward reporting of data in several health zones"** among Ituri's
challenges on 16, 17, 18 and 19 September, and attributes the 19 September collapse in national contact
follow-up (87.8 % → 79.9 %) to reporting completeness. Naively holding positivity at 22.73 % and restoring the
prior throughput of 306/day would have produced ~**486** Ituri confirmations instead of 298; that upper bound
overstates the effect (yield falls as one tests further down the prior), but the direction is unambiguous.
**Ituri's true incidence is more likely rising than flat.**

**Third, the national aggregate has no independent corroboration at all this week.** Across the two provinces
that carry 91 % of the cases, **throughput fell 24.0 % and confirmations fell 22.0 % while positivity moved
+0.44 pp — statistically indistinguishable from zero.** On the positivity metric alone there was **no national
decline in the anchor week**. The flatness is the arithmetic coincidence of North Kivu's real fall and Ituri's
artefactual one, on shifting sample weights (Ituri's share of samples 67.6 % → 54.5 %). This is the single
largest reason `plateau` and `reacceleration` together retain more than half the change mass at +1.

**Fourth, the alert funnel argues the other way, and is the best evidence that part of the fall is real.**
Alerts recorded rose **~20 %** (1 957 → ~2 359/day) and validated suspected cases were roughly flat, while
confirmations fell 21 % — so the **confirmed-per-validated-suspect ratio fell 21.70 % → ~16.69 %, a −5.0 pp
move**. A surveillance system that is *narrowing* produces fewer alerts; this one produced more. The constraint
is at the laboratory/swab stage in Ituri, not at the community-detection stage. That also implies a **pending
sample backlog** in Ituri, which is a discrete upward hazard, not a downward one.

**Fifth, the first genuine downward force has finally reached the epicentre, but too late to act inside +1.**
Ervebo frontline vaccination **launched in Bunia and Mongbwalu on 19 September** (the Ituri military governor
taking the first dose), alongside MSF's **BRAVO** effectiveness study, after 3 771 people had been vaccinated
by 17 September **entirely in Tshopo (3 063) and Bas-Uele (708)** — ~7.5 % of the 50 000 frontline doses three
weeks after launch. Efficacy against Bundibugyo is explicitly unproven (WHO guidance says Ervebo should not be
used programmatically for BDBV; the in-repo 15 September meta-analysis pools cross-reactivity evidence). Any
effect lands at +2 to +4 at the earliest. Against it: only 17 of 33 ambulance movements completed in Ituri on
18 September, one ambulance for the whole Bule health zone restricted to daytime by insecurity, hygiene-kit
supply interrupted with **none at all supplied on 18 September**, and FTS showing the DRC plan 49.4 % funded
against a revised US$2.13 bn requirement.

---

## 5. DRC — confounders that can mimic (or mask) the turn

1. **The throughput confounder is this week's dominant uncertainty** (§4.4, readings two and three). Ituri's
   testing volume fell 38.7 % with positivity up 8.58 pp; nationally the fall in confirmations is fully
   accounted for by the fall in testing. A turn that appears in counts but not in positivity is precisely what
   the in-repo operational framework warns against.
2. **Dated, named industrial action in the epicentre.** Damas (Djugu) response suspension from 13 September;
   Nizi decontamination-team strike 14 September; Nzebi PoE strike to 15 September; "demotivation … linked to
   unpaid arrears" listed by INSP on four consecutive days. These degrade transmission control **and**
   ascertainment simultaneously — the classic mechanism for a false plateau followed by a real re-acceleration.
3. **The death series' community component fell 31 %/day while burial demand rose 46 %.** With 15.2 % of Ituri
   bodies unswabbed on 19 September and 68 % of this outbreak's confirmed deaths historically arising from
   post-mortem swabs, the death "turn" is the least trustworthy of the two metrics — which is why the death
   `peak_decline` probability is held below the case one at every horizon.
4. **One week is one week.** Weekly log-ratio SD in this series is **0.1353**; the observed Friday-aligned
   −0.165 is 1.2 SD and the Sunday-aligned projected −0.169 is 1.25 SD from zero. The series has already
   produced one false turn: an apparent peak in the week to 16 August, followed by +13.6 % in the week to
   6 September.
5. **Mean reversion is the empirical norm here.** Sunday-aligned weekly counts: 640, 563, 516, **586**, 572,
   ~483. Every previous two-week fall in this series (640→563→516) was followed by a bounce (+13.6 %).
6. **In-repo sources still contradict each other at the highest level, and now on the same days.**
   `other_findings_summary.json` sets **WHO's Tedros (16 Sep) "encouraging signs of gaining ground in the most
   affected parts of Ituri"** and the **Health Minister's (15 Sep) "peak passed, Rt down to 0.9"** directly
   against **MSF (20 Sep): "believing the epidemic is under control would be an error"**, with Kergosien
   stating that **undetected transmission chains appear already established in the main hotspots** and that
   judging the epidemic controlled because treatment centres receive fewer patients would be a mistake — which
   is an explicit, in-repo statement of the throughput confounder. **Africa CDC's Mbala (16 Sep)** splits the
   difference: "progress remarkable but uneven, some Ituri zones showing slight increases, the North Kivu curve
   still ascending". **MSF's 20 September claim that North Kivu positivity has "risen sharply in recent days"
   directly contradicts the INSP laboratory record (24.40 % → 12.15 %)** and is most likely built on data to
   ~12 September; I use the INSP daily laboratory series and flag the conflict.
7. **A pending Ituri sample backlog is a live upward step.** Alerts +20 %, validated suspects flat, samples
   analysed −38.7 %. If arrears are paid and the laboratory clears, the catch-up would read as
   `reacceleration` with no transmission change.
8. **Ascertainment remains biased downward by a variable amount.** 61 % of confirmed deaths are community
   post-mortem confirmations; 12 of 79 bodies unswabbed at 19 September; the IHR EC has put true size at
   **3–4× reported**.
9. **Backlog / harmonisation dumps.** None in the anchor week (cases and deaths both close to the unit), but
   the series has produced two (22 July, +369 in a day; 272 of 839 cases in the week to 26 July) and one
   death reconciliation (174 deaths attached retrospectively in a single July week).
10. **Amplification settings from the previous run are still live and land at +1/+2.** Four confirmed cases in
    two Bunia schools with classes kept open (11 Sep); three confirmed cases at the **Plaine de Savo**
    displacement site (>70 000 people, 13 Sep); IOM's DTM counts ~**423 000 IDPs across 54 sites** in Ituri and
    North Kivu. The teachers' strike ended and classes resumed (14 Sep), restoring school mixing.
11. **Right-truncation and weekday effects.** The anchor is a **Friday**; the Sunday that closes the horizon
    cadence (20 September) is not in the repository and the week to 20 September is projected from six of seven
    days. All four alignments are reported and they agree in sign.
12. **Death allocation and the lag structure.** The one-week-lagged 51 %-scaled relationship that held for two
    weeks broke to 37.6 % this week, so deaths can no longer be read as a clean confirmatory copy of cases.
    North Kivu's zone CFRs (province-wide 60.6 %) against Ituri's 45.7 % mean the national CFR will drift
    *down* mechanically as North Kivu's share falls, independent of severity.
13. **Security, access and financing.** 17 of 33 ambulance movements completed (18 Sep); one daytime-only
    ambulance for Bule; the DRC plan 49.4 % funded against a revised US$2.13 bn requirement; Africa CDC's ECG
    (16–17 Sep) recommending the PHECS be **maintained**.
14. **No mobility layer covers the forecast window.** Manifest `checked_at` **2026-07-27**; newest layers April
    2026 relocations, 24 May short-trip annex, 18 May PoE means. Nothing corroborates or refutes the North Kivu
    collapse behaviourally.
15. **No institutional weekly source covers the anchor week.** The newest WHO external situation report in the
    repository has a data date of **6 September**; the newest in-repo modelling preprint (16 Sep) uses
    situation reports **through 6 September**; the newest genomic sequence collection date in Pathoplexus is
    **6 September**. Everything after that is INSP's own daily bulletins plus news reporting.

---

## 6. DRC — regime definitions used

**Reference regime as of 2026-09-18/19: a moderate decline of about −4 % to −6 %/week, established over four to
five weeks, on top of a sharp but only partly corroborated −16 % to −21 % anchor week** — **501 confirmed
cases and 239 confirmed deaths in the 7 days to 18 September (472 and 224 to 19 September)**; cases **−15.2 %
week-over-week (Rt proxy 0.72)**, **−6.8 %/week over 14 days (Rt 0.87)** and **−2.4 %/week over 28 days
(Rt 0.95)**; deaths **−21.1 % week-over-week (Rt 0.62)**, **−6.3 %/week over 14 days** and **−3.1 %/week over
28 days**; **North Kivu −50.6 % (Rt proxy 0.24) and Ituri +3.1 % (Rt proxy 1.06) on 38.7 % less testing**.

Labels (ḡ = *average* weekly log change of weekly incidence from the anchor week to the horizon week; the
anchor Sunday week, w/e 2026-09-20, is ~483 cases and ~232 deaths):

- `continued_trend` — the shallow-to-moderate decline persists: **ḡ ∈ (−0.12, +0.01]**, i.e. between about
  −11.3 % and +1 % per week. Width 0.13 ≈ 0.96 SD of the weekly noise (SD 0.1353), centred at **−0.055**, which
  brackets the four-week mean (−0.038), the five-week mean (−0.056), the 14-day rate (−0.068) and the 28-day
  rate (−0.024).
- `plateau` — the **decline is arrested**: incidence levels off at or near the current level, **ḡ ∈ (+0.01,
  +0.07]**. Against a −5 %/week baseline this is a substantial change of regime. Also absorbs
  fall-then-rebound and rise-then-fall-back paths that net to approximately no change.
- `reacceleration` — a substantial upward break: **ḡ > +0.07** (renewed sustained growth ≳ 7 %/week, doubling
  ≤ ~69 days), or a discrete step (an Ituri laboratory/arrears catch-up; a harmonisation dump; a Haut-Uele /
  Bas-Uele / Tshopo detection catch-up; the Bunia school chains; the Plaine de Savo and other displacement
  sites; a new long-distance seeding).
- `peak_decline` — a **clear, sustained** post-peak fall: **ḡ ≤ −0.12** (≥ 11.3 %/week, halving ≤ ~42 days),
  with a "clear peak and sustained" shape discount applied (§6.1a). This is the regime the raw anchor week
  points to if it is real and persists.

**Balance of forces.**

*For `peak_decline`* — every alignment fell (7-day −15.2 %/−20.8 %, Mon–Fri −16.6 %); the anchor week sits
~0.10 below an already-negative long-run trend (slope −0.0236/week²); **North Kivu halved with positivity
halving on a stable-to-larger denominator** and with contact follow-up and decontamination both improving;
Ituri's hospital census fell 7 % and Mahagi's Logo zone reports neither a confirmed nor a suspected case; the
confirmed-per-validated-suspect ratio fell 5.0 pp on a 20 % larger alert flow; the WHO DG, the UN humanitarian
coordinator, the Health Minister and Muyembe all describe a slowdown; Ervebo frontline vaccination reached
Bunia and Mongbwalu on 19 September; the epidemic will be five months old at +4 with 63 of 167 zones touched.

*For `continued_trend`* — the multi-week rate (−4 % to −6 %/week) is exactly the middle of the band; four and
five-week means, the 14-day and the 28-day rates all sit inside it; the series' weekly SD (0.135) means a
single −0.17 week is 1.25 SD and is not yet evidence of a steeper regime; averaging over more weeks damps the
single-week noise, which is why `continued_trend` rises across horizons.

*For `plateau` / `reacceleration`* — **two-province positivity was flat (17.47 % → 17.91 %) while throughput
fell 24.0 %**, so the national fall has no independent corroboration; **Ituri breached both artefact thresholds
in the artefact direction** against a documented strike-and-reporting-failure backdrop; alerts rose 20 % with
validated suspects flat and samples analysed down 39 %, implying a **pending Ituri sample backlog** that would
be released as a step; North Kivu's hospitalised census *rose* 13 % while its confirmations halved; MSF states
that undetected chains are already established in the main hotspots; the previous apparent peak (mid-August)
was falsified within three weeks; the school and displacement-site amplification settings are still live.

### 6.1 Quantitative sanity check (cases)

Model the cumulative log change of weekly incidence from the anchor Sunday week (w/e 20 Sep, ~483) to the
horizon week, G_k ~ N(m_k, s_k²). **Drift:** a weighted blend of three scenarios —
(A) the decline is real and continues at ~−10 %/week (G = −0.105, −0.211, −0.316, −0.421), weight **0.40**;
(B) it is substantially a throughput artefact, testing and swabbing recover and reported incidence bounces to
~540 then drifts (G = +0.111, +0.083, +0.044, +0.004), weight **0.25**;
(C) a mixed path, a shallow −3 %/week (G = −0.030, −0.060, −0.090, −0.120), weight **0.35**.
→ **m = −0.025, −0.085, −0.147, −0.209** (cumulative), i.e. ḡ = −0.025, −0.043, −0.049, −0.052/week.
**Dispersion:** process variance 0.1353² = 0.018225 per week compounding, plus drift uncertainty **0.085/week**
(raised from 0.080 last week because the artefact question is unresolved and the provincial structure inverted
for the second consecutive week) — s_k = √(0.018225k + (0.085k)²) = **0.1595, 0.2556, 0.3460, 0.4342**.

Thresholds from §6: `reacceleration` G > +0.07k (+0.07, +0.14, +0.21, +0.28); `continued_trend` upper bound
G ≤ +0.01k; `peak_decline` G ≤ −0.12k (−0.12, −0.24, −0.36, −0.48).

| +k | m | s | P(reacc) | P(cont) | P(plateau) | P(peak, raw) |
|---|---|---|---|---|---|---|
| +1 | −0.025 | 0.1595 | 1−Φ(0.596) = 0.276 | 1 − 0.413 − 0.276 = 0.311 | 0.413 − 0.276 = 0.138 | Φ(−0.596) = 0.276 |
| +2 | −0.085 | 0.2556 | 1−Φ(0.880) = 0.189 | 1 − 0.341 − 0.272 = 0.387 | 0.341 − 0.189 = 0.151 | Φ(−0.606) = 0.272 |
| +3 | −0.147 | 0.3460 | 1−Φ(1.032) = 0.151 | 1 − 0.305 − 0.269 = 0.426 | 0.305 − 0.151 = 0.153 | Φ(−0.616) = 0.269 |
| +4 | −0.209 | 0.4342 | 1−Φ(1.126) = 0.130 | 1 − 0.283 − 0.266 = 0.451 | 0.283 − 0.130 = 0.153 | Φ(−0.624) = 0.266 |

Two adjustments, both documented:

(a) **"Clear peak and sustained" discount** on `peak_decline` — a low endpoint is necessary but not sufficient
for the shape to read as a decisive sustained decline, and the epidemic falsified one such reading five weeks
ago. Factors 0.70 / 0.78 / 0.85 / 0.90 (rising because more consecutive weeks make the shape unambiguous),
residue to `continued_trend`: peak → **0.193 / 0.212 / 0.229 / 0.240**; cont → 0.394 / 0.447 / 0.467 / 0.477.

(b) **Discrete upward-shock hazard**, taken from `continued_trend`, split ⅔ to `reacceleration` and ⅓ to
`plateau`. Components: **Ituri surveillance/laboratory recovery and arrears settlement producing a confirmation
catch-up 0.05 / 0.05 / 0.04 / 0.03** (the dominant term this week); harmonisation/compilation dump 0.02 flat;
Bunia school chains and Plaine de Savo / displacement-site amplification 0.03 / 0.03 / 0.02 / 0.02;
Haut-Uele / Bas-Uele / Tshopo detection catch-up 0.02 flat; a new long-distance seeding 0.01 / 0.02 / 0.02 /
0.02. Gross 0.13 / 0.14 / 0.12 / 0.11, **halved to 0.065 / 0.070 / 0.060 / 0.055** to avoid double counting
against an already-fat Gaussian upper tail.

| +k | continued_trend | plateau | peak_decline | reacceleration |
|---|---|---|---|---|
| +1 | 0.329 | 0.159 | 0.193 | 0.319 |
| +2 | 0.377 | 0.175 | 0.212 | 0.236 |
| +3 | 0.407 | 0.173 | 0.229 | 0.191 |
| +4 | 0.422 | 0.171 | 0.240 | 0.167 |

Rounded → **DRC cases: 0.33 / 0.16 / 0.19 / 0.32 · 0.38 / 0.17 / 0.21 / 0.24 · 0.41 / 0.17 / 0.23 / 0.19 ·
0.42 / 0.17 / 0.24 / 0.17** (continued_trend / plateau / peak_decline / reacceleration).

### 6.2 Quantitative sanity check (deaths)

Same structure. **Drift:** the one-week-lagged 51 %-scaled relationship broke to 37.6 % this week, so the death
path is *not* hard-wired to the case path; instead m_deaths ≈ 0.77 × m_cases beyond +1, with +1 pulled toward
zero because the death series overshot its lagged-case expectation by −26 % in a single week and a swabbing
catch-up would restore it → **m = −0.010, −0.065, −0.115, −0.160**. **Dispersion:** process SD 0.15/week
(deaths are the noisier and more backfilled series), drift uncertainty 0.085/week → s_k = √(0.0225k +
(0.085k)²) = **0.1724, 0.2719, 0.3641, 0.4534**. **Bands are widened to ±~0.08 around a −0.06 centre**
(`continued_trend` ḡ ∈ (−0.145, +0.02]; `plateau` ḡ ∈ (+0.02, +0.09]; `reacceleration` ḡ > +0.09;
`peak_decline` ḡ ≤ −0.145) precisely because the death series is noisier and more ascertainment-driven — a
larger move is required before it counts as a change of regime rather than measurement noise.

| +k | m | s | P(reacc) | P(cont) | P(plateau) | P(peak, raw) |
|---|---|---|---|---|---|---|
| +1 | −0.010 | 0.1724 | 1−Φ(0.580) = 0.281 | 1 − 0.431 − 0.217 = 0.352 | 0.431 − 0.281 = 0.150 | Φ(−0.783) = 0.217 |
| +2 | −0.065 | 0.2719 | 1−Φ(0.901) = 0.184 | 1 − 0.350 − 0.204 = 0.446 | 0.350 − 0.184 = 0.166 | Φ(−0.828) = 0.204 |
| +3 | −0.115 | 0.3641 | 1−Φ(1.058) = 0.145 | 1 − 0.315 − 0.190 = 0.495 | 0.315 − 0.145 = 0.170 | Φ(−0.879) = 0.190 |
| +4 | −0.160 | 0.4534 | 1−Φ(1.147) = 0.126 | 1 − 0.298 − 0.177 = 0.525 | 0.298 − 0.126 = 0.173 | Φ(−0.926) = 0.177 |

Adjustments: (a) the same shape discount 0.70/0.78/0.85/0.90 with residue to `continued_trend` → peak 0.152 /
0.159 / 0.161 / 0.160; (b) a discrete shock of 0.045/0.045/0.040/0.035 (death reconciliation/backfill — 174
deaths were once attached retrospectively in one July week; resolution of the unswabbed-body backlog, 12 of 79
in Ituri on 19 September against rising burial demand; the flat intra-CTE component on a flat 886–938 admitted
cohort), split ⅔ / ⅓; (c) **`plateau`, `peak_decline` and `reacceleration` each capped at their case
counterparts at every horizon**, the excess returned to `continued_trend`.

Rounded → **DRC deaths: 0.38 / 0.16 / 0.15 / 0.31 · 0.46 / 0.17 / 0.16 / 0.21 · 0.50 / 0.17 / 0.16 / 0.17 ·
0.52 / 0.17 / 0.16 / 0.15**.

---

## 7. Uganda — read with arithmetic

**Anchor (2026-07-28):** cumulative **20 confirmed cases, 2 confirmed deaths**, 0 new cases, 0 admissions,
0 active contacts, 821 of 831 listed contacts having completed 21-day follow-up, 18 recoveries, **3 525 persons
tested**. Outbreak declared over by the Ministry of Health on **28 July 2026** and by **WHO on 25 August 2026**.

- **Cumulative test positivity:** 20/3 525 = **0.567 %**.
- **Incidence:** 20 cases 15 May – 21 June, then **0 new cases on every one of the 37 days 22 June – 28 July**
  in the case series, and no case reported anywhere in the repository since. r = 0; observed Rt of the local
  chain 0; doubling/halving time undefined.
- **Clock:** **93 days** since the last confirmed case at `forecast_date`; **119 days** at +4.
- **Dashboard caveat.** `dashboard_as_of_date` is still 2026-07-28 and the metadata now reads **"Updated 56
  days ago"**; `total_persons_tested` has been **frozen at 3 525 for a fourth consecutive week**. The dashboard
  supplies no fresh negative evidence; the absence of any Ugandan case in the in-repo daily INSP/Africa CDC
  briefs through 19 September, and in web research accessed to 21 September, does.

**Importation pressure (quantified from the repo).**
- `cross_border__poe_passengers__static.csv`: 7 PoEs, **4 357** mean daily passengers into Uganda;
  Kamango/Busunga 1 308; **Mutwanga/Mpondwe 1 047**; Mahagi/Goli 593; Aru/Vurra 566; Ariwara/Odramacaku 448.
- **Border-zone status (from `spread_summary.json`):** **Mutwanga active, last confirmed case 17 September**
  (it was 12 September at the last run); **Aru active, last case 28 August**; **Ariwara silent since
  17 August**; **Mahagi ended, last case 27 July**. No *new* border zone was affected in the anchor week.
- **The direction of pressure fell sharply this week, for three independent reasons.**
  (i) **Uganda closed the Kasindi crossing with Beni, North Kivu** as part of its Ebola measures (reported
  17 September in `other_findings_summary.json`, via the trade disruption it caused) — that is the single
  busiest high-risk corridor, immediately downstream of the Beni–Butembo–Katwa axis.
  (ii) **North Kivu's epidemic halved in the anchor week** (269 → 133 confirmations, positivity 24.4 % →
  12.2 %), so the source pressure itself fell.
  (iii) **No Ebola case has been recorded at Kasindi since the start of September** (Radio Okapi, 15 September).
  Counter-pressures: Mutwanga is still transmitting; the Sud-Ubangi case documents a symptomatic traveller
  crossing Rwanda and Uganda undetected; DRC PoE screening covered 96.6–98.1 % of 265 000–292 000 daily
  travellers with only 3–6 alerts/day, a thin yield.
- **Model hazard.** WHO stochastic SEIRD (Lancet ID, 25 June): 12-week Uganda importation probability
  **94.2 %** → weekly hazard 1 − 0.058^(1/12) = 1 − exp(−0.23728) = **0.211/week**.
- **Empirical hazard.** **0 importations detected in the 89 days (12.714 weeks) 22 June – 19 September.**
  Jeffreys Beta(0.5, 0.5): mean weekly hazard 0.5/(12.714 + 1) = **0.0365**; 95 % upper bound
  1 − 0.05^(1/12.714) = 1 − exp(−0.23558) = **0.210**.
- **Central estimate ≈ 0.09/week**, between the empirical 0.0365 and the modelled 0.211, weighted toward the
  empirical and **lowered from 0.11 last week** because of the Kasindi closure, the North Kivu halving and a
  thirteenth consecutive zero week; held above the pure empirical value because Mutwanga is still active on the
  Mpondwe corridor and Uganda's 21-day pupil quarantine has no compliance data.
- **Exposure window.** The last negative observation is 19 September. Allowing ~4 days from event to
  confirmation and publication, the unobserved-hazard windows to each horizon are **4 / 11 / 18 / 25 days =
  0.571 / 1.571 / 2.571 / 3.571 weeks**: 1 − exp(−0.09 w) = **0.050 / 0.132 / 0.207 / 0.275**.
- **Reporting-visibility / detection discount ≈ 0.60** (covers both non-detection within the horizon and
  reporting lag; a re-introduction after a WHO end-of-outbreak declaration would be highly newsworthy, but the
  dashboard has been frozen for 56 days and the in-repo detection cascade for this virus has run long — the
  Sud-Ubangi case took ~8 weeks from travel to confirmation): → **0.030 / 0.079 / 0.124 / 0.165**, rounded to
  **0.03 / 0.08 / 0.12 / 0.16**.
- **Conditional on a detected importation**, P(single contained case, no onward spread) → `plateau`;
  P(sustained onward transmission) → `reacceleration`; P(flare that clearly peaks and declines inside the
  window) → `peak_decline`. Mix 0.60/0.25/0.15 at +1 shifting to 0.46/0.42/0.12 at +4 — a chain seeded late in
  the window will not yet *look* sustained, so early horizons load onto `plateau`. Uganda's earlier episode did
  generate secondary transmission (5 locally acquired of 20; 4 health-worker infections), which is why
  `reacceleration` is not negligible at the far horizons. At +1 the three components are at the 0.01
  two-decimal floor.

**Regime definitions used for Uganda** (necessary because a plateau at exactly zero is indistinguishable from
continued quiescence, and the country is closed):
- `continued_trend` = zero-incidence quiescence persists; the outbreak stays closed.
- `reacceleration` = renewed **sustained** transmission — a re-introduction generating onward cases.
- `plateau` = the curve steps off zero to a very low non-zero level and flattens — a single detected
  re-introduction contained with no onward spread.
- `peak_decline` = a flare that clearly peaks and then declines within the window.

**Uganda deaths.** Confirmed deaths have stood at 2 since Africa CDC's 28 May report — no new death for ~16
weeks. Uganda's outcome mix is 18 recoveries of 20 cases (CFR 10.0 %) against DRC's 48.2 %. A death-regime
change requires a new case *and* survival of the 1–2-week illness-to-death interval, so
P(death change) ≈ P(case change) × ~0.35–0.45. The floor of 0.01 per component is not zero because of a **live
bookkeeping route**: WHO's series counts Uganda at 21 cases / 3 deaths including 1 probable while MoH /
Africa CDC count 20 / 2, so a reconciliation could move the reported death count with no transmission at all.

---

## 8. Probabilities and the reasoning per cell

**DRC, cases** — `continued_trend` **0.33 → 0.38 → 0.41 → 0.42**; aggregate change **0.67 → 0.62 → 0.59 →
0.58**. This is the **highest aggregate-change probability of the run series**, and it is deliberately split
**both ways**: `reacceleration` **0.32 → 0.24 → 0.19 → 0.17** and `peak_decline` **0.19 → 0.21 → 0.23 → 0.24**
are nearly balanced at +1 and cross by +3. `reacceleration` is carried by the fact that the national fall has
**no positivity corroboration** (two-province positivity 17.47 % → 17.91 % on 24.0 % less testing), by Ituri's
double threshold breach in the artefact direction (throughput −38.7 %, positivity +8.58 pp), by the named
unpaid-arrears strikes in Damas and Nizi and INSP's own "weak upward reporting of data in several health
zones", by the implied **pending Ituri sample backlog** (alerts +20 %, validated suspects flat, samples −39 %),
and by MSF's statement that undetected chains are already established in the main hotspots. It decays across
horizons because a *four-week average* of ≥ +7 %/week requires a sustained reversal, not a one-week catch-up.
`peak_decline` is carried by **North Kivu halving with positivity halving on a stable-to-larger denominator**,
by contact follow-up there rising 69.2 % → 83 % and decontamination rings 65.9 % → 77.5 %, by a −5.0 pp fall in
the confirmed-per-validated-suspect ratio on a 20 % larger alert flow, by Ituri's hospital census falling 7 %,
and by Ervebo reaching Bunia and Mongbwalu on 19 September; it *rises* across horizons because more consecutive
weeks make the shape unambiguous and the shape discount relaxes from 0.70 to 0.90. `plateau` **0.16 → 0.17 →
0.17 → 0.17** is nearly flat: the decline being arrested at the current level is the natural resolution if the
North Kivu fall is real but Ituri's masked rise surfaces. `continued_trend` — the shallow −4 % to −6 %/week
decline persists — is modal from +2 onward and rises because averaging over more weeks damps single-week noise.

**DRC, deaths** — `continued_trend` **0.38 → 0.46 → 0.50 → 0.52**; aggregate change **0.62 → 0.54 → 0.50 →
0.48**, below the case figures at every horizon (0.62 ≤ 0.67; 0.54 ≤ 0.62; 0.50 ≤ 0.59; 0.48 ≤ 0.58) and with
every component also ≤ its case counterpart. `reacceleration` **0.31 → 0.21 → 0.17 → 0.15** is unusually high
at +1 because the death series **broke its own lag relationship by −26 % in one week** (224 against the
51 %-scaled expectation of 304) in the one component most exposed to swabbing effort — community post-mortem
confirmations fell 30.9 %/day while intra-CTE deaths fell only 5.6 % on a flat admitted cohort, and Ituri
burial alerts rose 46 % with 15.2 % of bodies unswabbed. A swab catch-up would restore it mechanically.
`peak_decline` **0.15 → 0.16 → 0.16 → 0.16** is held below the case value at every horizon precisely because
the death fall is the more ascertainment-dependent of the two, and `plateau` **0.16 → 0.17** is capped at its
case counterpart.

**Uganda, cases** — `continued_trend` **0.97 → 0.92 → 0.88 → 0.84**; aggregate change **0.03 → 0.08 → 0.12 →
0.16**, tracking a ~0.09/week re-introduction hazard over unobserved windows of 0.57/1.57/2.57/3.57 weeks,
discounted 0.60 for detection and reporting visibility. Within it, `plateau` (a single contained
re-introduction) 0.01 → 0.07 and `reacceleration` (sustained renewed transmission) 0.01 → 0.07, the mix
shifting toward `reacceleration` at the far horizons because a chain seeded early has time to declare itself;
`peak_decline` 0.01 → 0.02. **The weekly hazard is lowered from 0.11 to 0.09** because **Uganda closed the
Kasindi crossing with Beni** (reported 17 September), because **North Kivu's epidemic halved** with Kasindi
itself reporting no case since the start of September, and because this is a thirteenth consecutive zero week;
the offsets are Mutwanga still transmitting on the Mpondwe corridor to 17 September and the demonstrated
ability of a symptomatic traveller to cross Uganda undetected. These are *reported*-curve probabilities: the
MoH dashboard's as-of date has not moved for 56 days and its testing counter is frozen, so an unreported
re-introduction is a live possibility this forecast deliberately does not score.

**Uganda, deaths** — `continued_trend` **0.97 → 0.96 → 0.95 → 0.93**; aggregate change **0.03 → 0.04 → 0.05 →
0.07**, always at or below the case values (0.03 ≤ 0.03 at +1, where the 0.01 two-decimal floor on three
components binds; 0.04 ≤ 0.08; 0.05 ≤ 0.12; 0.07 ≤ 0.16), reflecting Uganda's 10 % CFR plus the WHO-versus-MoH
21/3 against 20/2 bookkeeping route.

Nothing is set at 0.00 or 1.00.

**Change versus the 2026-09-15 prior, and why.** The prior run put DRC case `any_substantial_change` at
0.46–0.61 with `reacceleration` 0.27–0.39 and `peak_decline` 0.06–0.10. Five facts drive this revision:
(i) **the rise reversed** — 472 confirmed cases in the 7 days to 19 September against 596 and 563, with all
four alignments negative for the first time, the anchor week ~0.10 below an already-negative trend, and again
**exactly zero retrospective additions**;
(ii) **the provincial structure inverted a second time** — North Kivu went from +40 %/week (Rt proxy 2.30) to
**−50.6 %** (Rt proxy 0.24) with positivity **24.4 % → 12.2 % on stable-to-rising throughput**, while Ituri
went from −19.4 % to **+3.1 %**;
(iii) **the discriminator turned ambiguous** — Ituri's throughput fell 38.7 % with positivity up 8.58 pp, and
**two-province positivity was flat while confirmations and testing both fell ~23 %**, so the national fall has
no independent corroboration, in contrast to the clean controlled comparison available last week;
(iv) **a dated mechanism for the artefact appeared** — the Damas response suspension from 13 September, the
Nizi strike of 14 September, and INSP's own repeated "weak upward reporting of data in several health zones",
with INSP explicitly attributing the 19 September follow-up collapse to reporting completeness;
(v) **deaths broke their lag relationship downward by 26 %, entirely in the community post-mortem component,
while burial demand rose 46 %** — a fall that is at least partly a swabbing artefact.
Consequently `peak_decline` rises from 0.06–0.10 to **0.19–0.24** and becomes the largest change component from
+3; `reacceleration` falls from 0.27–0.39 to **0.17–0.32** but stays the largest single change component at +1;
`plateau` rises from 0.12–0.13 to **0.16–0.17**; `continued_trend` falls from 0.39–0.54 to **0.33–0.42**; and
Uganda's weekly hazard is lowered from 0.11 to **0.09**.

---

## 9. Leading indicators to watch before the next run

1. **Ituri laboratory throughput, before anything else.** 306.8 (1–5 Sep) → 305.8 (7–10 Sep) → **187.3/day
   (13–19 Sep)**. If it returns to ~300/day and confirmations jump above ~400/week in Ituri, the anchor week was
   an artefact and `reacceleration` was right. If throughput stays near 190/day, the reported national series
   cannot be interpreted as a transmission signal at all and every regime read is provisional. Watch positivity
   alongside: **22.73 % this week**; a fall below ~15 % on restored volume would confirm a real Ituri decline.
2. **The week to 27 September on the Sunday cadence.** 640 → 563 → 516 → 586 → 572 → ~483 (projected). A week
   ≥ ~545 would establish `reacceleration`; ~430–545 would confirm `continued_trend`; ~400–430 would say
   `plateau` has been overtaken; ≤ ~400 would make `peak_decline` modal. Read the completed week to 20
   September first: it should land at 472–496; a value **above 520** means the six-day projection understated.
3. **North Kivu.** 269 → **133** cases/week; positivity **24.40 % → 12.15 %** on 156 samples/day; contacts
   under follow-up 12 981; standards-compliant beds 228 at 95.6 % with none at Butembo or Katwa; census
   332 → 376. Watch whether positivity holds near 12 %, whether the **census finally falls** (it rose 13 %
   while confirmations halved — the one unexplained dissonance), and Katwa, Butembo, Beni, Musienene and
   Kyondo zone counts.
4. **The arrears/strike file.** Damas (suspended from 13 Sep), Nizi decontamination teams (14 Sep), Nzebi PoE
   (to 15 Sep), and INSP's standing entry "demotivation of Ituri's response actors linked to unpaid arrears"
   with "weak upward reporting of data in several health zones". Resolution should be read as a **reporting**
   event first and an epidemiological one second.
5. **The community post-mortem death component.** 137 deaths (19.6/day) against 170 (28.3/day), with Ituri
   burial alerts 68 → 99–104/day and 12 of 79 bodies (15.2 %) unswabbed on 19 September. If burial alerts keep
   rising while confirmed community deaths fall, the death decline is not real.
6. **The confirmed-per-validated-suspect ratio.** 25.0 % → 20.2 % → 22.3 % → 21.7 % → **~16.7 %**. This is the
   cleanest single number that says part of the fall is real. A return above ~20 % on a stable alert flow would
   say the fall has reversed.
7. **Ervebo in the epicentre.** Launched in Bunia and Mongbwalu 19 September; 3 771 vaccinated at 17 September,
   all in Tshopo and Bas-Uele; the target is 20 000 frontline workers across Ituri and North Kivu over six to
   nine months, with MSF's BRAVO study measuring effectiveness. Watch doses administered in Ituri/North Kivu
   and any early BRAVO signal — efficacy against Bundibugyo remains unproven.
8. **Any retrospective reconciliation.** Read the next WHO external situation report (the newest in repo still
   has a 6 September data date) and Africa CDC's briefs for a "retrospective data reconciliation" figure
   **before** computing any week-over-week ratio. The last five weeks each carried 0.
9. **Displacement and school settings.** Plaine de Savo (>70 000 people, 3 confirmed cases); IOM's 423 000 IDPs
   across 54 sites; the Bunia school chains with classes kept open and the teachers' strike now ended.
10. **Uganda**: any new confirmed case; whether the MoH dashboard's as-of date or its testing counter resumes
    moving (frozen at 28 July / 3 525 for 56 days); whether the **Kasindi closure** holds and what it does to
    informal crossings; and any alert at Mutwanga/Mpondwe (DRC side active to 17 September), Kamango/Busunga,
    Aru/Vurra, Mahagi/Goli or Ariwara/Odramacaku.

## 10. Key uncertainties

- **The whole forecast reduces to one question: how much of a −21 % week is a −24 % testing week?** Across the
  two provinces carrying 91 % of cases, confirmations fell 22.0 % and throughput fell 24.0 % while positivity
  moved +0.44 pp. I price this with an inflated drift uncertainty (0.085/week) and a near-symmetric split
  between `peak_decline` and `reacceleration` rather than pretending to resolve it.
- **The two provinces point in opposite directions on the same diagnostic.** North Kivu: positivity −12.25 pp on
  +6.8 % volume (real decline). Ituri: positivity +8.58 pp on −38.7 % volume (artefact, and possibly a masked
  rise). The national aggregate is their weighted sum, and the weights moved (Ituri's sample share 67.6 % →
  54.5 %), so the flat national positivity is partly a composition accident.
- **North Kivu's halving is a 136-case move on a 1 402-case cumulative**, corroborated by positivity, contact
  follow-up and decontamination but contradicted by a 13 % rise in its hospitalised census. It could be a real
  burn-out of small foci, or partly a shift of confirmation into an over-saturated care system.
- **Authoritative sources disagree in the same week, and one of them contradicts the in-repo laboratory
  record.** WHO's DG and the Health Minister describe a slowdown; MSF says believing the epidemic is controlled
  would be an error and that undetected chains are already established; MSF also says North Kivu positivity has
  "risen sharply", which the INSP daily series flatly contradicts (24.4 % → 12.2 %). I score the reported curve
  from the primary daily series and flag the conflicts rather than adjudicating them.
- **Ascertainment is deteriorating in Ituri's death pipeline.** 61 % of confirmed deaths are community
  post-mortem confirmations; 15.2 % of bodies unswabbed on 19 September against a 46 % rise in burial alerts;
  the IHR EC puts the true epidemic at **3–4×** reported. A fall in *reported* deaths is a movement in an
  unknown fraction of an unknown total.
- **No in-repo institutional source has assessed anything after 6 September.** The newest WHO external
  situation report, the newest modelling preprint and the newest genomic collection date all stop at
  6 September. The strongest same-period corroboration for 13–19 September is INSP's own daily bulletins plus
  news reporting graded medium confidence.
- **The death series lost its usefulness as an independent confirmatory signal** when the one-week-lagged
  51 %-scaled relationship broke to 37.6 %. Its week boundaries remain soft in both directions and 174 deaths
  were once attached retrospectively in a single week.
- **My +4 horizon exceeds the defensible range identified in-repo.** The 30 July forecast-evaluation preprint
  concludes 21 days, not 28, is the longest routine operational horizon supportable by this outbreak's history;
  the Nyman validation preprint separately shows official-trend extrapolation degrading sharply at phase
  transitions, which is exactly where this outbreak now sits — for the second consecutive week, in opposite
  directions.
- **The regime boundaries are judgement-laden and moved this week.** The `continued_trend` band was recentred
  from +0.025 to **−0.055** because the reference regime changed sign; `plateau` was redefined from "soft
  downward inflection" to "the decline is arrested", and `peak_decline` from "any clear sustained fall" to
  "≥ 11.3 %/week sustained". Readers who prefer an "is the epidemic still expanding?" convention should read
  `continued_trend` as "the shallow decline persists" and `plateau` as "the decline stops".
- **Uganda's importation hazard is bracketed only loosely** (0.0365/week empirical vs 0.211/week modelled, a
  factor of 5.8), its post-declaration surveillance intensity is undocumented, its dashboard has been frozen for
  56 days, and the Sud-Ubangi case shows the detection cascade can run to eight weeks — so the gap between
  "a re-introduction occurs" and "a re-introduction appears in the reported series" is wide and only crudely
  priced (a 0.60 factor). The Kasindi closure is priced as a hazard reduction on a single news report with no
  quantified effect on informal crossings.
- **No mobility data covers the forecast window.** Newest layers: April 2026 relocations, 24 May short-trip
  annex, 18 May PoE means (manifest checked 27 July). Nothing covers August, September, the Kasindi closure or
  the North Kivu reversal.
- **Recoveries and isolation load are unusable for 17–19 September** (parse failure and blanks, §1 notes 2–3),
  so two secondary indicators were dropped after 16 September.
- The anchor is **4 days stale for the DRC** and **56 days stale for Uganda** relative to `forecast_date`.

## 11. Self-check

- `continued_trend + any_substantial_change = 1` at all 16 (country, metric, horizon) cells. Verified exactly:
  DRC cases 0.33+0.67, 0.38+0.62, 0.41+0.59, 0.42+0.58; DRC deaths 0.38+0.62, 0.46+0.54, 0.50+0.50, 0.52+0.48;
  Uganda cases 0.97+0.03, 0.92+0.08, 0.88+0.12, 0.84+0.16; Uganda deaths 0.97+0.03, 0.96+0.04, 0.95+0.05,
  0.93+0.07.
- `any_substantial_change = plateau + peak_decline + reacceleration` at all 16 cells. Verified exactly:
  DRC cases 0.16+0.19+0.32=0.67, 0.17+0.21+0.24=0.62, 0.17+0.23+0.19=0.59, 0.17+0.24+0.17=0.58;
  DRC deaths 0.16+0.15+0.31=0.62, 0.17+0.16+0.21=0.54, 0.17+0.16+0.17=0.50, 0.17+0.16+0.15=0.48;
  Uganda cases 0.01+0.01+0.01=0.03, 0.04+0.01+0.03=0.08, 0.06+0.02+0.04=0.12, 0.07+0.02+0.07=0.16;
  Uganda deaths 0.01+0.01+0.01=0.03, 0.02+0.01+0.01=0.04, 0.02+0.01+0.02=0.05, 0.03+0.01+0.03=0.07.
- All probabilities in [0, 1], two decimals, none equal to 0.00 or 1.00.
- Death regime-change ≤ case regime-change at every horizon: DRC 0.62 ≤ 0.67, 0.54 ≤ 0.62, 0.50 ≤ 0.59,
  0.48 ≤ 0.58; Uganda 0.03 ≤ 0.03, 0.04 ≤ 0.08, 0.05 ≤ 0.12, 0.07 ≤ 0.16. **Each component is also ≤ its case
  counterpart at every horizon** (DRC death `plateau`, `peak_decline` and `reacceleration` were explicitly
  capped for this reason, §6.2c; the Uganda +1 equality is forced by the 0.01 two-decimal floor on three
  components).
- 40 rows per country, 80 data rows plus header; header matches the required schema exactly.
- No monotonicity forced: DRC case `reacceleration` falls (0.32, 0.24, 0.19, 0.17) while `peak_decline` rises
  (0.19, 0.21, 0.23, 0.24) and `continued_trend` rises (0.33, 0.38, 0.41, 0.42); `plateau` is flat
  (0.16, 0.17, 0.17, 0.17); Uganda death `peak_decline` is flat at 0.01 throughout.
- Each cell is an endpoint comparison of the regime at `horizon_date` against the anchor trajectory, not a
  cumulative "emerged by +k".
- Every figure traces to a file listed in §1; all arithmetic is shown in §4, §6.1, §6.2 and §7. The daily
  cumulative differences were checked to the unit against the INSP narrative for every day 2026-09-13 →
  2026-09-19, the provincial weekly totals were checked against the published provincial cumulatives
  (Ituri 298, North Kivu 133, others 41, sum 472 = 7 672 − 7 200), and the provincial laboratory positives were
  checked to equal the provincial confirmations exactly (Ituri 298 = 298; North Kivu 133 = 133).
