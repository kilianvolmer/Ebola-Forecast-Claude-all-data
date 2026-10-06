# Four-week reported-numbers forecast — 2026 Bundibugyo (BDBV) outbreak, DR Congo

**forecast_date:** 2026-10-06 (pipeline runtime contract)
**Information cutoff:** everything committed in this repository at 2026-10-06
**Output:** `/home/user/Ebola-Forecast-Claude-all-data/forecasts/numbers/2026-10-06.csv` (16 rows, DRC only)
**Prior (not copied; scored in §2):** `reasoning/2026-09-29_numbers-forecast.md` and
`forecasts/numbers/2026-09-29.csv`. No `prior_forecasts/` mount this run.

**Headline — the September decline has ended.** The 7-day rolling total of national confirmed cases
bottomed at **375 on 25 September** and has risen on **seven consecutive days** to **453 on
2 October** (+20.8 % off the trough). Deaths did the same: 176 → **228**. Crucially the rise is
**not** a testing artifact: national samples analysed fell from ~414.6/day (20–26 Sep) to
**371.2/day** (27 Sep – 2 Oct) while positivity rose **13.6 % → 16.8 %**, and in North Kivu samples
fell **18.5 %** while positivity went **9.8 % → 15.6 %**. Rising positivity on a shrinking denominator
means the reported series is, if anything, *understating* the turn. I therefore reverse last week's
declining median: central four-week geometric growth moves **0.890 → ≈1.000/week**, with the reported
curve bumping up at +1, cresting near +2 and easing thereafter, and with **much wider** intervals
(effective σ 0.20 / 0.305 / 0.41 / 0.515 against 0.16 / 0.235 / 0.31 / 0.385 last run).

**Basis:** reported **laboratory-confirmed** cases and **confirmed** deaths only
(`national_cumulative_confirmed_cases`, `national_cumulative_confirmed_deaths`). Suspected/probable
excluded: `national_cumulative_suspected_deaths` still stops at **2026-07-11** and
`national_cumulative_suspected_cases` at **2026-08-04**
(`DRC_numerical_data_daily_metadata.json`), so no suspected-series forecast is defensible.

**Scope.** This forecasts reported *counts* for DRC only. It is not a forecast of curve-shape change,
of spillover, or of under-ascertainment.

---

## 1. Sources actually read this run

| File | What I took from it |
|---|---|
| `data/processed/DRC_numerical_data_daily.csv` | DRC daily cumulative confirmed cases / deaths / recoveries, 2026-05-14 → **2026-10-02**. Six new rows since last run: 09-27 **8116/3924**, 09-28 **8171/3954**, 09-29 **8224/3982**, 09-30 **8300/4018**, 10-01 **8376/4042**, 10-02 **8442/4080/2213**. No negative daily steps. The **2026-09-16 deaths cell remains blank** (it held 3605 two runs ago) |
| `data/processed/DRC_numerical_data_daily_metadata.json` | Provenance (INSP sitreps via the INRB-UMIE/BDBV2026-Data GitHub CSVs). GitHub CSV `latest_date` **2026-10-02**, `latest_value` **8442 / 4080 / 2213**, `national_suspected_cases_in_isolation` **846** — matching the combined CSV exactly. Suspected series frozen at **2026-08-04** (270) and **2026-07-11** (91). `insp_fallback` for **2026-10-01** = SitRep **N°141** (`https://insp.cd/sitrep-n141-mve-bdbv-01-10-2026/`, `downloaded_report: false`) with `values: {}` but `grid_indicators_found` for confirmed cases and deaths. No new `github_parser_conflicts` or `insp_gap_fallbacks` in the forecast-relevant window |
| `data/spread-summaries/spread_summary.json` | Day-by-day INSP narrative to **2026-10-02**. DRC `status: "active"`, `last_confirmed_case_date 2026-10-02`. Daily national sitreps **N°136–N°141** quoted in full (§1a(ii)). **N°141 (2 Oct): 66 new confirmed cases — North Kivu 33, Ituri 28, Haut-Uélé 3, Tshopo 2 — including 22 community deaths confirmed by post-mortem swab, plus 16 intra-CTE confirmed deaths (38 confirmed deaths of the day); cumulative 8,442 / 4,080.** Province cumulatives at 2 Oct: **Ituri 6,370 / 2,933 (CFR 46.0 %)**, **North Kivu 1,657 / 979 (CFR 59.1 %)**, Haut-Uélé 352 / 146, Tshopo 48 / 16. **The newly affected health zone of Alimbongo (North Kivu) raises the national count to 64 of 167 health zones (38.3 %)** — the first new zone in a fortnight. NK zone detail on 2 Oct: Beni 9, Katwa 8, Alimbongo 4, Mabalako 3, Butembo/Kalunguta/Kayna 2 each, Kyondo/Lubero/Musienene 1 each. Ituri on 2 Oct: Rwampara 7, Bunia 5, Mandima 4, Nia-Nia 4, Komanda 3, five zones 1 each |
| `data/npi-summaries/npi_summary.json` | **National and provincial samples analysed with positives, every day 27 Sep – 2 Oct** (the discriminating series, §4c); contact follow-up daily to 2 October (**73.1 % on 2 Oct**, 23,876/32,654, North Kivu ~77 %); Ituri safe-burial pillar 28 Sep – 2 Oct (82 alerts / 15 bodies unswabbed on 29 Sep; **27 unswabbed on 1 Oct**; 69 alerts, 49 burials, 38 swabbed, **10 unswabbed on 2 Oct**); North Kivu acted on **all 51** of its burial alerts on 2 Oct; points of entry 100 % functional in Ituri/NK/Tshopo, 251,267–275,103 travellers/day at 97.0–97.9 % screened, with **five–six Haut-Uélé points of control closed by a strike of unremunerated providers**; isolation census daily (Ituri 381 → 392 → 398 → 394 → **378**, 37–39 % bed occupancy) |
| `data/pharma-summaries/pharma_summary.json` | Daily beds/occupancy/admissions to **2 Oct**: Ituri 74 admissions against 90 exits (9 recoveries), **378 patients, 37.2 % occupancy**; national 846 in isolation. **Vaccination: Ituri cumulative 817 persons vaccinated as of 30 Sep, with a temporary ERVEBO stock-out causing a temporary interruption of vaccination in Ituri on 30 September**; Bas-Uélé **1,147 of a 13,202 target (8.7 %)** by 2 Oct, compassionate vaccination starting at Aketi (1 Oct, 11 persons) and Viadana (2 Oct, 13 persons); Sud-Ubangi 300 ERVEBO doses at Bulu. CTE build-out continuing (Meteo/Tshopo to 30 beds, Bafwasende, Kongakonga, Buta transit centre) |
| `data/context-summaries/context_summary.json` | **No IPC/hygiene kit at all supplied to any household, health establishment or school in Ituri on 1 and 2 October**; unswabbed bodies attributed to want of inputs and of teams at Mandima and to family refusals; **industrial action again cut IPC ring-opening in the epicentre on 2 October (Ituri rings opened 53 %)**; only 7 of 30 identified households decontaminated in North Kivu on 2 Oct; a validated live suspected case again refused transfer in Ituri on 2 Oct; contact follow-up fell back sharply to 73.1 % on 2 Oct; documented inter-provincial movement (a Mambasa alert on a traveller from Musienene, NK, 29 Sep) |
| `data/web_research/{effectiveness,other_findings,acceptance,flexible}_summary.json` | **Not refreshed this run**: the newest `date_published` anywhere under `data/web_research/` is **2026-09-28**. Carried forward and used only as standing context: health-ministry statement of a favourable national evolution (27 Sep, data to 22 Sep); WHO's regional epidemiologist on Ituri −26 %, Haut-Uélé −15 %, North Kivu +73 % over 31 Aug – 20 Sep; the **Beni response-provider strike from 21 September**; WHO's statement that the country is running out of health workers and Africa CDC's count of 50 health-worker deaths (28 Sep); Bunia vaccination at 135 doses/day against a 300/day target (27 Sep); four third-party reproductions of the series to the unit through 26 Sep; the contact-tracing denominator problem (~30,000 listed against ~420,000 expected); US$267 m (US) and US$175 m + US$80 m (World Bank). **Historical BDBV case-fatality range 25–51 %**; 2007 Uganda BDBV Rt **1.55 (1.02–2.36)** pre-control and **0.50 (0.17–1.15)** post; US CDC **R0 2.51 (IQI 2.27–2.82)** with **average interval between cases 10–16 days**; the rolling-origin evaluation preprint warning that a Gompertz benchmark achieved only 25.9–34.1 % (cases) and 0.0–23.5 % (deaths) 80 % coverage — a standing argument against saturating extrapolation and narrow bands |
| `data/processed/README_bdbv2026_mobility_data.md` + `data/raw/bdbv2026_mobility_data/manifest.json` | Manifest `checked_at` **2026-07-27T00:18:32Z**, review date 2026-09-17, snapshot unchanged for a tenth week (IDP matrices end 2025-12-22; flowminder March/April 2026). Used qualitatively only; **no mobility number enters a DRC-only count forecast** |

### 1a. Reconciling the sources

**(i) The anchor is the CSV's own last row.** `DRC_numerical_data_daily.csv` 2026-10-02 = **8,442 /
4,080**; the GitHub-CSV metadata `latest_value` for the same date = **8442 / 4080**; and
`spread_summary.json`'s quotation of SitRep N°141 = **8,442 confirmed cases and 4,080 confirmed
deaths**. Crude CFR 4080/8442 = **48.329 %**, printed as 48.3 % ✓. No one-day extension is needed.
**No third-party (non-INSP) corroboration of these six new rows exists in the repo this run**, because
the web-research block was not refreshed past 2026-09-28 — see §6.

**(ii) The whole week closes to the unit, with no dump and no interpolation.**
Cases 8067 +49 = 8116 +55 = 8171 +53 = 8224 +76 = 8300 +76 = 8376 +66 = **8,442**.
Sum of daily increments **375** = 8442 − 8067 ✓.
Deaths 3901 +23 = 3924 +30 = 3954 +28 = 3982 +36 = 4018 +24 = 4042 +38 = **4,080**. Sum **179** ✓.
**Provincial splits from the sitrep quotations (27 Sep – 2 Oct):**
Ituri 27+36+32+43+49+28 = **215** → 6,155 → **6,370** ✓;
North Kivu 18+12+17+31+23+33 = **134** → 1,523 → **1,657** ✓;
Haut-Uélé 4+5+4+2+3+3 = **21** → **352**; Tshopo 0+2+0+0+1+2 = **5** → **48**.
215 + 134 + 21 + 5 = **375** ✓.
Provincial deaths: Ituri 2,834 → 2,933 = **99**; North Kivu 906 → 979 = **73**; residual **7**.
99 + 73 + 7 = **179** ✓.
**Community / intra-CTE split of confirmed deaths, day by day:** 18+5 = 23 ✓; 17+13 = 30 ✓;
22+6 = 28 ✓; 28+8 = 36 ✓; 19+5 = 24 ✓; 22+16 = 38 ✓. Totals community **126**, intra-CTE **53**,
sum **179** ✓. **Community share 126/179 = 70.4 %**, up from 62.9 % the previous week — see §4c.
**No harmonisation dump anywhere in the week.**

**(iii) The laboratory positives equal the confirmations, day by day.** Ituri positives from
`npi_summary.json` (27, 36, 32, 43, 49, 28) and North Kivu (18, 12, 17, 31, 23, 33) are *identical*
to the provincial new-case counts in `spread_summary.json`; national positives (49, 55, 53, 76, 76,
66) are identical to the national new-case counts. Two independently summarised pillars agree to the
unit, so the case series and the denominator series in §4c are mutually consistent.

**(iv) The 2026-09-16 deaths cell is still blank.** It affects exactly one point of the *death* 7-day
rolling series (23 Sep), which I interpolate at **3,608** (midpoint of 3,577 and 3,639) and flag. **No
weekly figure in §4 uses it:** the Friday-week arithmetic needs 09-11, 09-18, 09-25 and 10-02, all
present.

**(v) WHO external situation report 19 (data as of 20 September) remains the newest WHO sitrep in the
repo.** Its measurements (national −5.0 %, Ituri −25.8 %, Haut-Uélé −18.3 %, Nord-Kivu **+72.7 %**,
Bunia −29.5 %, Rwampara −45.3 %, Mongbwalu +79.5 % over 31 Aug – 20 Sep) are now **two weeks stale**.
Where they overlap the series they reconcile exactly (7,733 / 3,732 on 20 September = the CSV row ✓).
WHO's North Kivu **+72.7 %/period** measurement is the one part of report 19 that the new data
*confirms* rather than contradicts.

**(vi) Contested sources and how they are treated.** The in-repo qualitative voices (health ministry,
WHO regional) all date from 22–28 September and describe a *declining* epidemic; the INSP daily data
for 27 September – 2 October describes a *rising* one. I resolve this in favour of the newer
numerical series and its laboratory denominator, and note explicitly that **the qualitative narrative
in this repository is now one to two weeks behind the numbers**. Contact-tracing percentages remain
internally inconsistent across consecutive INSP reports (denominators 30,751 → 32,363 → 31,092 →
32,654 on four consecutive days) and are used as a reason for width, not direction. No
contact-tracing percentage moves any part of the median.

## 2. Scoring the prior run (2026-09-29; its +1 horizon was 2026-10-04)

The prior anchored at 2026-09-26 (**8,067 / 3,901**) and its +1 was Sunday **4 October**, an 8-day
increment (27 Sep – 4 Oct). The repo series stops at **2 October**, so I score the 6 observed days
and carry two estimated days.

Observed 27 Sep – 2 Oct = **375 cases, 179 deaths** (cumulative 8,442 / 4,080).
Carry for 3–4 October (Sat, Sun), not present anywhere in the repo. Day-of-week ratios to the
contemporaneous week mean: Saturdays 78 (26 Sep, week mean 56.4/day → 1.383) and 58 (19 Sep,
67.4/day → 0.861), mean **1.122**; Sundays 49 (27 Sep, week to 2 Oct mean 64.7/day → 0.757) and 61
(20 Sep, 67.9/day → 0.898), mean **0.828**. At the current 64.7/day that is ≈ **73** and ≈ **54**
cases, i.e. ≈ **127** over the two days. On deaths at 32.6/day with the same factors, ≈ 36 + 28 =
**64**.
So the 8-day realisation is ≈ **502 cases** and ≈ **243 deaths**; cumulative ≈ **8,569 / 4,144**.

| Quantity (4 Oct, 8 d) | Prior median | lo50–hi50 | lo90–hi90 | Observed 27 Sep – 2 Oct + est. 3–4 Oct | Verdict |
|---|---|---|---|---|---|
| DRC cases new | 400 | 360–445 | 305–580 | 375 + ≈ 127 = **≈ 502** | inside 90 %, **above hi60 (460)**, ≈ **P90** |
| DRC cases cumulative | 8,467 | 8,427–8,512 | 8,372–8,647 | **≈ 8,569** | inside 90 %, ≈ P90 |
| DRC deaths new | 202 | 177–232 | 143–316 | 179 + ≈ 64 = **≈ 243** | inside 90 %, **above hi60 (242)**, ≈ **P80** |
| DRC deaths cumulative | 3,901+243 = **≈ 4,144** | 4,078–4,133 | 4,044–4,217 | **≈ 4,144** | inside 90 %, ≈ P80 |

**A directional miss low, reversing the previous two rounds' misses high.** Ten-round record of the
central weekly growth assumption:

| Run | Central weekly g assumed | Delivered | Error direction |
|---|---|---|---|
| 2026-07-28 | strongly rising | slower | 1.39× **high** |
| 2026-08-04 | falling | rising | **low** |
| 2026-08-11 | 0.97 | 1.19 | **low** |
| 2026-08-18 | 1.07 | 0.87 | **high** |
| 2026-08-25 | 1.00 | 0.92 | slightly **high** |
| 2026-09-01 | 0.95 | 1.11 | **low** |
| 2026-09-08 | 0.99 | 1.059 | slightly **low** |
| 2026-09-15 | 1.0385 | 0.792 | badly **high** |
| 2026-09-22 | 0.96 | 0.837 | **high**, 1.147× |
| **2026-09-29** | **0.890** | **≈ 1.17** | badly **low**, 1.32× |

Five high, five low. The lesson of the 2026-09-29 run was "stop hedging upward against the last
window"; that lesson was applied and was immediately wrong in the other direction. **The real failure
mode is extrapolating the last window's *direction*,** in a reported series that oscillates on a
roughly two-week beat (Friday-week ratios: 0.970, 0.792, 1.185, 1.024, 0.848, 0.749, **1.208**).

**Four changes made as a result.**
1. **The median is set by the ensemble, not by the last window.** The four-week geometric centre is
   **1.000**, between the ensemble median (0.9585) and the ensemble mean (1.0099) and far below the
   last observed ratio (1.208). The *shape* (up at +1, crest at +2, easing after) comes from the
   provincial structure in §4f, not from a smoothed extrapolation.
2. **Intervals widened substantially**: effective σ **0.20 / 0.305 / 0.41 / 0.515** against last run's
   0.16 / 0.235 / 0.31 / 0.385. This is driven by measurement, not feel: the realised weekly log-SD of
   the increment rose **0.130 → 0.189** and the ensemble dispersion rose **0.090 → 0.124** (§4h).
3. **The one-sided upper add-on is dropped.** Last run bolted an asymmetric reconciliation/resurgence
   add-on above P85. With the realised misses now balanced in both directions, the band is a clean
   symmetric lognormal in the growth factor — which is still upward-skewed in levels (at +4 the
   median is 453, lo90 194 = −259, hi90 1,057 = +604, a 2.3:1 skew).
4. **The death:case ratio is lowered slightly but given an upward drift** (0.490 → 0.497 against last
   run's 0.505 → 0.490), because the observed ratio eased to 0.5033 on the week but the provincial mix
   is now shifting *toward* higher-CFR North Kivu (§4g).

## 3. Frame

* **Weekly reporting week-ending = Sunday. Re-verified from first principles.** 2024-01-01 was a
  Monday; 2024 is a leap year (366 mod 7 = 2) → 2025-01-01 Wednesday; 2025 = 365 d (mod 7 = 1) →
  **2026-01-01 Thursday**. Day-of-year of 2026-10-02 = 31+28+31+30+31+30+31+31+30+2 = **275**;
  (275−1) mod 7 = 274 mod 7 = 1; Thursday + 1 = **Friday**, so the anchor is a Friday ✓.
  2026-10-06 has doy 279; 278 mod 7 = 5 → **Tuesday** ✓ (forecast_date).
  2026-10-11 doy 284; 283 mod 7 = 3 → **Sunday** ✓; the same remainder 3 holds for 10-18 (doy 291),
  10-25 (298) and 11-01 (305) ✓. Corroboration: WHO external situation reports 18 and 19 carry data
  "as of" 13 and 20 September (doy 256 and 263, remainder 3 each) — both Sundays ✓.
* **Anchor.** `anchor_date` = **2026-10-02**, the latest date on or before the cutoff on which the DRC
  series reports cumulative confirmed cases or deaths. `anchor` = **8,442 confirmed cases** and
  **4,080 confirmed deaths**. Supporting detail at that date: crude CFR **48.33 %**, recoveries
  **2,213**, 846 patients in isolation, **64 of 167 health zones (38.3 %) in seven provinces**,
  Ituri 6,370/2,933, North Kivu 1,657/979, Haut-Uélé 352/146, Tshopo 48/16.
* **Horizons** (the first four Sundays strictly after 2026-10-06): **+1 = 2026-10-11,
  +2 = 2026-10-18, +3 = 2026-10-25, +4 = 2026-11-01**, with `days_from_anchor` = **9 / 16 / 23 / 30**.
* **Bridging interval.** `new` at **+1 spans 9 days (3 October – 11 October inclusive)** — two days
  longer than a week, because the anchor is a Friday and the forecast_date is the following Tuesday.
  `new` at +2/+3/+4 spans the clean 7 days ending on the horizon date (12–18 Oct, 19–25 Oct,
  26 Oct – 1 Nov). Note that 3, 4 and 5 October have already occurred in real time but **no value for
  any of them exists anywhere in this repository**, so they are forecast like the rest of the window.
* **Country.** DRC only. Uganda is `ended` in `spread_summary.json` (last confirmed case 2026-06-21)
  with its dashboard frozen at 2026-07-28 (20 confirmed cases, 2 deaths); France and Germany are
  single exported/medevac records with no in-country chain. Haut-Uélé, Tshopo, Bas-Uélé, Sud-Ubangi
  and South Kivu are DRC transmission settings with no independent series in the repo and sit inside
  the national total.

## 4. The arithmetic

### 4a. Weekly-new confirmed, two ways

**Friday-to-Friday 7-day differences** (all observed; the anchor is a Friday):

| 7 days ending (Fri) | Cases | cases/day | Deaths | deaths/day | death:case |
|---|---|---|---|---|---|
| 2026-08-14 | 4843−4209 = **634** | 90.6 | 2272−1916 = **356** | 50.9 | 0.5615 |
| 2026-08-21 | 5458−4843 = **615** | 87.9 | 2606−2272 = **334** | 47.7 | 0.5431 |
| 2026-08-28 | 5945−5458 = **487** | 69.6 | 2862−2606 = **256** | 36.6 | 0.5257 |
| 2026-09-04 | 6522−5945 = **577** | 82.4 | 3134−2862 = **272** | 38.9 | 0.4714 |
| 2026-09-11 | 7113−6522 = **591** | 84.4 | 3437−3134 = **303** | 43.3 | 0.5127 |
| 2026-09-18 | 7614−7113 = **501** | 71.6 | 3676−3437 = **239** | 34.1 | 0.4770 |
| 2026-09-25 | 7989−7614 = **375** | 53.6 | 3852−3676 = **176** | 25.1 | 0.4693 |
| **2026-10-02** | 8442−7989 = **453** | **64.7** | 4080−3852 = **228** | **32.6** | **0.5033** |

Week-on-week case ratios: 0.970, 0.792, 1.185, 1.024, 0.848, 0.749, **1.208**.
Week-on-week death ratios: 0.938, 0.766, 1.063, 1.114, 0.789, 0.736, **1.295**.
Two-week geometric mean on cases √(0.749 × 1.208) = √0.904792 = **0.9512**.

**The 7-day rolling case total, day by day** (`cum(t) − cum(t−7)`), from the 12 September peak:

596 (12 Sep), 572, 588, 561, 533, 519, 501, 472 (19 Sep), 475, 428, 416, 415, 405, **375 (25 Sep)**,
395, 383, 398, 404, 410, 430, **453 (2 Oct)**.

The trough is **375 on 25 September**; the series has risen on **seven consecutive days** since, by
**+20.8 %**, and is **−24.0 %** off the 12 September peak of 596 (against −37.1 % at the trough).

The death 7-day rolling total: 300 (12 Sep), 284, 278, 267, 256, 241, 239, 224 (19 Sep), 222, 214,
202, ≈191\*, 194, **176 (25 Sep)**, 202, 192, 195, 203, 219, 209, **228 (2 Oct)**
(\*the 23 Sep point uses the interpolated 09-16 value of 3,608, §1a(iv)). Up **+29.5 %** off its own
trough.

**Sunday-to-Sunday cumulative differences** (the reporting week), for comparison:

| Week ending (Sun) | Cases | Deaths |
|---|---|---|
| 2026-09-06 | 6686−6100 = **586** | 3226−2950 = **276** |
| 2026-09-13 | 7258−6686 = **572** | 3510−3226 = **284** |
| 2026-09-20 | 7733−7258 = **475** | 3732−3510 = **222** |
| 2026-09-27 | 8116−7733 = **383** | 3924−3732 = **192** |

(The Sunday week ending 4 Oct is not yet complete in the repo; 3 and 4 October are unreported.)

### 4b. Where the turn comes from — the structural decomposition

Non-overlapping **6-day blocks** (so that the comparison is clean against the anchor; the anchor week
contains 26 September, which the prior run flagged as an upward post-mortem-batching day):

| Province | 21–26 Sep | **27 Sep – 2 Oct** | 6-day ratio | implied weekly g | share of last 6 d |
|---|---|---|---|---|---|
| **Ituri** | 19+35+31+35+31+57 = **208** | 27+36+32+43+49+28 = **215** | 1.0337 | **1.039** | **57.3 %** |
| **North Kivu** | 13+11+31+17+9+17 = **98** | 18+12+17+31+23+33 = **134** | 1.3674 | **1.441** | **35.7 %** |
| Haut-Uélé + Tshopo + Bas-Uélé + Sud-Ubangi | **28** | **26** | 0.9286 | 0.917 | 6.9 % |
| **National** | 40+47+70+56+43+78 = **334** | **375** | 1.1228 | **1.146** | 100 % |

(Weekly factors are the 6-day ratios raised to the 7/6 power: e.g. Ituri e^(ln 1.0337 × 7/6) =
e^(0.038667) = 1.0394; NK e^(ln 1.3674 × 7/6) = e^(0.365094) = 1.4407.)

**Read:** Ituri — 57 % of the flow — is **flat** (35.8/day against 34.6/day the previous week, +3.5 %).
**North Kivu is the engine**, up **+29 %** on a daily basis (17.3 → 22.3/day), and it is the province
with the higher case-fatality (cumulative 59.1 % against Ituri's 46.0 %), so the mix shift also pushes
deaths up (§4g). North Kivu also supplied the week's only new health zone (**Alimbongo**, 2 October),
ending a fortnight with none.

### 4c. Is the rebound real, or a reporting artifact? (the discriminating test)

**Laboratory denominators, read day by day from `npi_summary.json` for 27 September – 2 October and
set against the 20–26 September week read last run.**

*National:*

| Window | Samples | Positives | Samples/day | Positivity |
|---|---|---|---|---|
| 20 – 26 Sep (7 d) | 2,902 | 395 | 414.6 | **13.6 %** |
| **27 Sep – 2 Oct (6 d)** | 270+380+328+474+452+323 = **2,227** | 49+55+53+76+76+66 = **375** | **371.2** | **16.84 %** |

*Ituri:*

| Window | Samples | Positives | Samples/day | Positivity |
|---|---|---|---|---|
| 13 – 19 Sep | 1,311 | 298 | 187.3 | 22.7 % |
| 20 – 26 Sep | 1,464 | 242 | 209.1 | 16.5 % |
| **27 Sep – 2 Oct** | 137+200+175+209+291+171 = **1,183** | **215** | **197.2** | **18.17 %** |

*North Kivu:*

| Window | Samples | Positives | Samples/day | Positivity |
|---|---|---|---|---|
| 13 – 19 Sep | 1,095 | 133 | 156.4 | 12.1 % |
| 20 – 26 Sep | 1,233 | 121 | 176.1 | 9.8 % |
| **27 Sep – 2 Oct** | 109+140+124+230+142+116 = **861** | **134** | **143.5** | **15.56 %** |

**The verdict is unambiguous, and it is the mirror image of last week's.** Last week the fall came
with *rising* sample volume and *falling* positivity — the signature of a real decline. This week the
rise comes with **falling sample volume and rising positivity** — which cannot be manufactured by
detection expansion, and which means **true incidence is growing at least as fast as the reported
count, and probably faster.**

* Ituri: samples/day **−5.7 %**, positivity **16.5 % → 18.2 %**, cases **+3.5 %/day**.
* North Kivu: samples/day **−18.5 %**, positivity **9.8 % → 15.6 %** (and **28.4 % on 2 October**, the
  highest single day of the week on the smallest sample, 116), cases **+29 %/day**.
* Combined Ituri + NK: samples 2,697 → 2,044 (**−11.6 %/day**), positivity **13.5 % → 17.1 %**.

**Second leg — the surveillance funnel is degrading.** Contact follow-up fell to **73.1 % on
2 October** (23,876/32,654) from 83.4 % on 23 September, with North Kivu at ~77–78 %. In Ituri **no
IPC/hygiene kit at all was supplied to any household, health establishment or school on 1 or
2 October**; **27 bodies went unswabbed on 1 October** and 10 on 2 October; **industrial action cut
Ituri's ring-opening to 53 % on 2 October**; and five to six Haut-Uélé points of control remain
closed by a strike of unremunerated providers. Unswabbed community deaths are unconfirmed cases.

**Third leg — the detection-ceiling diagnostic now fires.** The community share of confirmed deaths
rose **62.9 % → 70.4 %** (126 of 179). A rising share of deaths found only at death, on a falling
sample volume and rising positivity, is the classic signature of case-finding losing ground to
transmission. Against that: the resolved-case CFR eased 65.33 % → 4080/(4080+2213) = **64.83 %** and
Ituri bed occupancy is low and stable at **37–39 %** of 1,015 beds.

**Counter-evidence that stops me projecting 1.208 forward.**
1. **Ituri, 57 % of the flow, is flat, not rising.** Its weekly totals run 298 → 242 → ~251 (the 6-day
   215 scaled to seven days); its two biggest zones were measured by WHO at **Bunia −29.5 %** and
   **Rwampara −45.3 %** over 21 days; its bed occupancy is 37–39 % and falling, with 74 admissions
   against 90 exits on 2 October.
2. **The reported series oscillates on a two-week beat.** 1.208 is a *trough-to-peak* ratio. The
   previous such ratio (1.185, week to 4 September) was followed by 1.024 then 0.848 — it did not
   persist.
3. **Every long-window estimator is below 1** (#1 0.867, #4 0.945, #5 0.871, #7 0.951, #9 0.983,
   #10 0.955 in §4d), and WHO's own national 21-day measure was −5.0 %.
4. **Part of the within-week rise is laboratory throughput.** Daily cases 27 Sep – 2 Oct: 49, 55, 53,
   76, 76, 66. First three days 157 cases on 978 samples (16.05 % positivity); last three days 218 on
   1,249 samples (17.45 %). Sample volume rose 28 % across the halves while positivity rose only
   8.7 % relative — so roughly two-thirds of the second-half jump is throughput, one-third signal.
5. **North Kivu's 1.44/week cannot be sustained.** Its own observed weekly peak is 269 (mid-September);
   at 1.44/week from 151 it would exceed that by +3.
6. **The ten-round record** shows that extrapolating the last window's direction is this forecaster's
   dominant failure mode in both directions.

**Counter-evidence that stops me projecting a resumed decline.**
1. The **positivity/denominator test** above, in both major provinces.
2. **Seven consecutive rising days** in the rolling total, and six in the death rolling total.
3. **A new health zone (Alimbongo, NK) on 2 October**, ending a fortnight with none; 64 of 167 zones
   in seven provinces.
4. **Community-death share at 70.4 %**, contact follow-up at **73.1 %**, kit stockouts, unswabbed
   bodies, and strike action now reaching **Ituri's** IPC ring-opening as well as Beni's response
   providers and Haut-Uélé's points of control.
5. **Vaccination cannot be credited.** Ituri's cumulative is **817 persons vaccinated** as of
   30 September and an **ERVEBO stock-out temporarily interrupted vaccination in Ituri that very
   day**; Bas-Uélé stands at 1,147 of a 13,202 target (8.7 %); Bunia was running at 135 doses/day
   against a 300/day target. In-repo evidence on Ervebo cross-protection against Bundibugyo is
   animal-challenge and binding-antibody evidence only; BDBV-specific candidates (Oxford ChAdOx1,
   Moderna mRNA) are Phase I. **No vaccine effect enters the median**; it supports P05–P20 at +3/+4
   only. The Tshopo experimental-treatment cohort (29 confirmed cases) is far too small to move a
   national count and is likewise excluded from the median.

### 4d. Central growth — an ensemble of ten

All computed here, by hand, from in-repo data.

| # | Framing | g/week |
|---|---|---|
| 1 | Log-linear fit to the 7-day rolling total, **21 days** (12 Sep – 2 Oct), slope −0.0204647/day | **0.867** |
| 2 | Log-linear fit to the 7-day rolling total, **14 days** (19 Sep – 2 Oct), slope −0.0055944/day | **0.962** |
| 3 | Log-linear fit to the 7-day rolling total, **7 days** (26 Sep – 2 Oct), slope +0.0240071/day | **1.183** |
| 4 | Log-linear fit to eight **Friday** weeks 634, 615, 487, 577, 591, 501, 375, 453, slope −0.0561615/wk | **0.945** |
| 5 | Non-overlapping **14-day blocks**: 1,092 (5–18 Sep) → 828 (19 Sep–2 Oct), ratio 0.758242 over 2 wk | **0.871** |
| 6 | Last **Friday-week ratio** 375 → 453 | **1.208** |
| 7 | **Two-week geometric mean** of the last two Friday-week ratios √(0.749 × 1.208) | **0.951** |
| 8 | **Structural**, 6-day provincial ratios × current shares (§4b): 0.5733×1.0394 + 0.3573×1.4407 + 0.0693×0.9172 | **1.174** |
| 9 | **WHO report 19 national 21-day** measure, −5.0 % → 0.95^(1/3) | **0.983** |
| 10 | Non-overlapping **28-day blocks**: 2,313 (8 Aug–4 Sep) → 1,920 (5 Sep–2 Oct), ratio 0.830092 over 4 wk | **0.955** |

Worked arithmetic for #1: n = 21, x = 0…20, x̄ = 10, Σ(x−x̄)² = 2×385 = 770; rolling totals 596, 572,
588, 561, 533, 519, 501, 472, 475, 428, 416, 415, 405, 375, 395, 383, 398, 404, 410, 430, 453 with
logs 6.39024, 6.34924, 6.37673, 6.32972, 6.27852, 6.25190, 6.21661, 6.15698, 6.16332, 6.05912,
6.03069, 6.02828, 6.00389, 5.92693, 5.97889, 5.94804, 5.98645, 6.00141, 6.01615, 6.06379, 6.11589;
Σy = 128.67279, Σxy = 1270.97009; Σ(x−x̄)y = 1270.97009 − 10×128.67279 = **−15.75781**; slope =
−15.75781/770 = −0.0204647/day; ×7 = −0.1432529 → g = e^(−0.1432529) = **0.8665**.
Worked arithmetic for #2: n = 14, Σ(x−x̄)² = 227.5; Σy = 84.47983, Σxy = 547.84618;
Σ(x−x̄)y = 547.84618 − 6.5×84.47983 = **−1.27272**; slope = −0.0055944/day; ×7 = −0.0391608 →
g = **0.9616**.
Worked arithmetic for #3: n = 7, Σ(x−x̄)² = 28; Σy = 42.11062, Σxy = 127.00406;
Σ(x−x̄)y = 127.00406 − 3×42.11062 = **+0.67220**; slope = +0.0240071/day; ×7 = +0.16805 →
g = **1.1830**.
Worked arithmetic for #4: logs 6.452047, 6.421622, 6.188264, 6.357844, 6.381815, 6.216606, 5.926926,
6.115892; x̄ = 3.5, Σ(x−x̄)² = 42; Σy = 50.061016, Σxy = 172.854772; Σ(x−x̄)y = 172.854772 −
3.5×50.061016 = **−2.358784**; slope = −0.0561615/week → g = e^(−0.0561615) = **0.9454**.
Worked arithmetic for #5: 8442 − 7614 = 828; 7614 − 6522 = 1,092; 828/1092 = 0.758242;
√0.758242 = **0.87077**.
Worked arithmetic for #10: 8442 − 6522 = 1,920; 6522 − 4209 = 2,313; 1920/2313 = 0.830092;
e^(ln 0.830092 / 4) = e^(−0.046554) = **0.95452**.

Sorted: 0.867, 0.871, 0.945, 0.951, **0.955, 0.962**, 0.983, 1.174, 1.183, 1.208.
**Median of the ten = 0.9585; mean = 1.0099.** The ensemble is sharply bimodal — seven medium- and
long-window estimators at 0.87–0.98 and three short-window/structural ones at 1.17–1.21 — and it
**straddles 1.0**. That is the honest summary of the evidence: the medium-run trend is still mildly
downward, the current week is sharply upward, and neither reading can be dismissed.

### 4e. Right-truncation and the anchor day

Daily confirmations 27 Sep – 2 Oct: 49, 55, 53, 76, 76, **66**. Day-of-week values over the last three
weeks: Fri (73, 43, **66**), Sat (87, 58, 78), Sun (58, 61, 49), Mon (71, 87, 55), Tue (86, 59, 53),
Wed (99, 71, 76), Thu (80, 66, 76). The anchor day 2 October is a **Friday**; its 66 is **13.8 %
above** the mean of the two preceding Fridays (58), while the week as a whole is **20.8 % above** the
preceding week — so on a day-of-week-adjusted basis the anchor day runs about **6 % below** the week's
own level (expected 58 × 1.208 = 70.1 against 66 observed).

The mechanism is visible and points the same way: only **323 samples** were analysed on 2 October
against 452 and 474 on the two preceding days, while positivity rose to **20.4 %** — the week's
highest. The anchor day is **throughput-limited, not epidemic-limited**.

**Conclusion: a small (~6 %) downward truncation at the anchor day, which I do not carry explicitly,**
but which is the reason I do **not** trim the level entering the window below the observed 453 despite
the 26 September batching artifact sitting inside it. I use **r₀ = 453/week = 64.7/day** as the level,
noting that the 6-day block scaled to seven days gives 375 × 7/6 = 437.5 and the last three days give
72.7/day, so 453 sits conservatively in the middle of the three readings.

### 4f. Central path for cases

Base window (7 d to 2 Oct, i.e. 26 Sep – 2 Oct): **453 cases** = Ituri 57 + 215 = **272** (60.0 %),
North Kivu 17 + 134 = **151** (33.3 %), other 4 + 26 = **30** (6.6 %). Check: 272 + 151 + 30 = 453 ✓.

Structural weekly blocks (this is what fixes the shape):

| Week | Ituri (g) | North Kivu (g) | Other (g) | Total | implied national g |
|---|---|---|---|---|---|
| observed, 7 d to 2 Oct | 272 | 151 | 30 | **453** | — |
| W1 (3–9 Oct) | 269.3 (0.99) | 176.7 (1.17) | 30.0 (1.00) | **476** | 1.051 |
| W2 (10–16 Oct) | 261.2 (0.97) | 194.3 (1.10) | 29.4 (0.98) | **485** | 1.019 |
| W3 (17–23 Oct) | 248.2 (0.95) | 202.1 (1.04) | 28.5 (0.97) | **479** | 0.988 |
| W4 (24–30 Oct) | 233.3 (0.94) | 200.1 (0.99) | 27.4 (0.96) | **461** | 0.962 |
| W5 (31 Oct–6 Nov) | 216.9 (0.93) | 190.1 (0.95) | 26.0 (0.95) | **433** | 0.939 |

Four-week geometric mean of the structural total (461/453)^(1/4) = e^(ln 1.017660 / 4) =
e^(0.0043765) = **1.0044** — i.e. **essentially flat over the four weeks**, between the ensemble
median (0.9585) and the ensemble mean (1.0099) and closer to the mean. This is a deliberate hedge
*downward* against the last observed ratio of 1.208, and *upward* against last run's 0.890.

**The judgment calls, named.**
* **Ituri 0.99 → 0.93.** Ituri's last comparable ratio is **1.039**, so setting it just below 1 at +1
  is a judgement that its mid-September decline reasserts. It rests on: WHO's 21-day Ituri measure of
  **−25.8 %** with Bunia −29.5 % and Rwampara −45.3 %; bed occupancy at 37–39 % and falling with exits
  exceeding admissions on 2 October; and seven health zones past 42 days without a case. Against it:
  Ituri positivity rose 16.5 % → 18.2 %, no IPC kits were supplied on 1–2 October, 27 bodies went
  unswabbed on 1 October, and the decontamination strike cut ring-opening to 53 %. **If Ituri is in
  fact flat or rising, the realisation lands in the upper half of the band** — this is the single
  largest source of width.
* **North Kivu 1.17 → 0.95.** Its last comparable ratio is **1.441**, which I damp heavily to 1.17 at
  +1 and to below 1 by +4. The peak of the NK path (202 at W3) stays **below** NK's own observed
  weekly maximum of 269. NK is held above 1 at +1/+2 because positivity nearly doubled on a 18.5 %
  smaller denominator, Alimbongo was newly seeded, Beni/Katwa/Mabalako supplied the largest clusters,
  and the Beni response-provider strike has run since 21 September; it is brought below 1 by +4
  because WHO itself recorded "an apparent decline in the most recent days" and because 1.44/week
  cannot be sustained for a month.
* **Other 1.00 → 0.95.** Haut-Uélé was measured at −18.3 % and contributed 21 cases in six days;
  Tshopo is rising from a very small base (5 in six days, cumulative 48); Bas-Uélé and Sud-Ubangi are
  recent seedings. Held near flat.
* **No turning point is imposed.** The crest at W2 is an arithmetic consequence of NK decelerating
  while Ituri eases; the band spans a resumed decline (P05–P25) and continued growth (P75–P95).

**Horizon windows** (`new` at +1 covers 9 days, 3–11 Oct; +2…+4 cover 7 days each):

| Horizon | days | composition | increment |
|---|---|---|---|
| +1 (to 11 Oct) | **9** | W1 (3–9 Oct) = 476, plus 2 days of W2 = 2/7 × 485 = 138.6 | 614.6 → **615** |
| +2 (to 18 Oct) | 7 | 5/7 × W2 + 2/7 × W3 = 346.4 + 136.9 | 483.3 → **483** |
| +3 (to 25 Oct) | 7 | 5/7 × W3 + 2/7 × W4 = 342.1 + 131.7 | 473.8 → **474** |
| +4 (to 1 Nov) | 7 | 5/7 × W4 + 2/7 × W5 = 329.3 + 123.7 | 453.0 → **453** |

Cumulative: 8442 + 615 = **9,057**; +483 = **9,540**; +474 = **10,014**; +453 = **10,467**.
The median crosses **10,000 reported confirmed cases between 18 and 25 October**.

Consistency check on the implied 7-day-window ratios: the +1 increment scaled to seven days is
615 × 7/9 = **478.3**, so 478.3/453 = **1.056**; 483/478.3 = **1.010**; 474/483 = **0.981**;
453/474 = **0.956**. Product = 1.056 × 1.010 × 0.981 × 0.956 = **1.0001** → four-week geometric mean
**1.000** ✓, matching §4f's structural 1.0044 to within rounding.

**Benchmark checks.**
(a) Implied Rt with the US CDC-cited **average interval between cases of 10–16 days** (mid-point 13 d):
first week r = ln(1.056)/7 = 0.054488/7 = 0.0077840/day → Rt = e^(0.0077840 × 13) = **1.106**; over
+2…+4 the geometric weekly factor is (453/478.3)^(1/3) = e^(−0.018113) = 0.982 → Rt = **0.967**. The
median therefore has Rt **just above 1 now, crossing below 1 inside the window** — the right statement
for a curve that has just turned back up, and well below the US CDC R0 of 2.51 and the IHR EC's
period-average case-based Rt of 1.24.
(b) **P05 implies Rt ≈ 0.70** (first-week factor 0.761, four-week factor 0.826), inside the 2007
Uganda BDBV post-intervention credible interval (0.50, 0.17–1.15); **P75 ≈ 1.10–1.42**; **P95 ≈ 1.33**
over +2…+4 (its first-week figure of ~2.0 reflects an assumed retrospective reconciliation dump, not a
transmission rate).
(c) Median daily rate runs **68.3/day at +1 to 64.7/day at +4**, against **64.7/day observed** in the
anchor week, 62.5/day over the last six days and 72.7/day over the last three. The health minister's
"about 80 a day" (15 September, down from ~120 at the peak) brackets it from above.
(d) At Africa CDC's ~3× under-ascertainment (IHR EC 3–4×), the +4 median cumulative maps to
**≈ 31,400 true cases** (31,400–41,900). Context only; this forecast is of reported counts.

### 4g. Deaths and CFR

Same-window new deaths / new cases on Friday 7-day windows: 0.5615, 0.5431, 0.5257, 0.4714, 0.5127,
0.4770, 0.4693, **0.5033**. Trailing two-week 404/828 = **0.4879**; trailing four-week 946/1,920 =
**0.4927**.

Crude cumulative CFR: 48.26 % (11 Sep) → 48.28 % (18 Sep) → 48.22 % (25 Sep) → **48.33 % (2 Oct)**.
Flat at 48.2–48.4 % for six weeks.
Resolved-case CFR: 4080/(4080+2213) = **64.83 %**, easing from 65.33 % (26 Sep).
Recoveries 2,070 (26 Sep) → **2,213 (2 Oct)**, i.e. **+143 in six days, 23.8/day**, down from
27.3/day.

**Provincial mix, 27 September – 2 October:** Ituri **99/215 = 0.4605** (down from 0.541), North Kivu
**73/134 = 0.5448** (up from 0.463), other **7/26 = 0.2692**. National check with the §4b shares:
0.5733×0.4605 + 0.3573×0.5448 + 0.0693×0.2692 = 0.264004 + 0.194657 + 0.018656 = **0.47732** against
the observed 179/375 = **0.47733** ✓ to five decimals.
Applying the §4f W4 shares (Ituri 233.3/461 = 50.6 %, NK 200.1/461 = 43.4 %, other 27.4/461 = 5.9 %):
0.506×0.4605 + 0.434×0.5448 + 0.059×0.2692 = 0.233013 + 0.236443 + 0.015883 = **0.48534** — the mix
shift **toward higher-CFR North Kivu raises the ratio by ~0.8 points** over four weeks. This is the
opposite of last run's mix effect and is the reason the median ratio path now drifts *up*.

**Central same-window ratio 0.490, 0.492, 0.495, 0.497** — just below the last observed 0.5033, above
the two-week 0.4879 and the four-week 0.4927, with a slight upward drift. The four forces:
* **Up — provincial mix.** North Kivu's share of confirmed cases rises from 33.3 % to ~43 % and NK's
  same-window ratio is 0.545 against Ituri's 0.461 (+0.8 points, computed above).
* **Up — the community-death share.** 70.4 % of confirmed deaths this week were community deaths
  confirmed by post-mortem swab, against 62.9 % last week. For those, death confirmation *is* case
  confirmation, so a rising community share mechanically raises the same-window ratio. With contact
  follow-up at 73.1 %, no IPC kits in Ituri and bodies going unswabbed, that share is unlikely to fall
  inside the window.
* **Down — the lag, while the curve rises.** In a *rising* reported epidemic the same-window ratio
  drifts *down*, because this week's intra-CTE deaths resolve from last week's smaller cohort. The
  intra-CTE share is **29.6 %** (53/179); at +5 %/week with a ~one-week lag the deflation is
  1 − 0.296 × 0.048 ≈ 0.986, i.e. about −0.007 on a 0.49 ratio. Small, and it reverses to inflation
  once the curve turns down at +3/+4.
* **Down — case management.** Resolved-case CFR 65.33 % → **64.83 %**; Ituri occupancy 37–39 % with
  exits exceeding admissions on 2 October; new ETC capacity at Butembo, Meteo (Tshopo, to 30 beds),
  Bafwasende and Buta. Partly offset by recoveries slowing to 23.8/day.

Net, the upward forces lead slightly, which is why the ratio path rises rather than falls.

* +1: 0.490 × 615 = 301.4 → **301**; cumulative **4,381**
* +2: 0.492 × 483 = 237.6 → **238**; cumulative **4,619**
* +3: 0.495 × 474 = 234.6 → **235**; cumulative **4,854**
* +4: 0.497 × 453 = 225.1 → **225**; cumulative **5,079**

Implied crude cumulative CFR: 4381/9057 = **48.37 %**, 4619/9540 = **48.42 %**, 4854/10014 =
**48.47 %**, 5079/10467 = **48.52 %** — drifting up ~0.19 points from the observed 48.33 %, the
correct direction given the NK mix shift, and far below the 64.83 % resolved-case figure. Implied
deaths/day at +1 = 301/9 = **33.4**, against the observed **32.6/day** — rising in step with cases ✓.
Increment CFR over the four weeks **999/2,025 = 49.3 %**, against the last fortnight's 404/828 =
48.8 % and the last week's 50.3 % — in between, and at the top of the in-repo historical BDBV
**25–51 %** band, where this outbreak has been throughout.

*Lag treatment.* Deaths are modelled off same-window cases rather than lagged cases because **70.4 %
of confirmed deaths in this series are now community deaths confirmed by post-mortem swab** — for
those the lag is zero, since death confirmation *is* case confirmation. The remaining 29.6 % carry a
real lag, which is small in aggregate and is reflected in the ratio path's shallow drift.

### 4h. Intervals — coherent percentile paths and the dependence assumed

**Dependence.** The dominant uncertainty is about the **regime** — whether the rebound is a real
re-acceleration driven by North Kivu or a two-week oscillation about a declining trend, whether
Ituri resumes falling or turns up, and whether reporting is suppressed by strikes and input stockouts
or inflated by retrospective reconciliation. Regimes persist across weeks; week-to-week counting
noise is small by comparison (453 cases/week implies a Poisson CV of ~4.7 %). I therefore assume the
four weekly increments are **perfectly positively dependent through a single latent draw**: for a
standard normal draw z,

`new(+h) = median(+h) × e^(σ_h z)` with `σ = 0.20, 0.305, 0.41, 0.515`,
`deaths(+h) = new(+h) × ratio(+h)` with `ratio(+h) = median_ratio(+h) × e^(ρ_h z)`,
`ρ = 0.050, 0.058, 0.066, 0.074` (same z — an upside case path is an NK-driven,
detection-degraded path and therefore carries a higher death:case ratio).

Each reported percentile is therefore **one internally consistent scenario path** in which a path that
is low at +1 stays low at +2…+4. Consequently `cumulative = anchor + Σ new` holds **exactly at every
percentile**, and in particular the +1 cumulative quantile equals anchor + the matching +1 new
quantile. This is the *widest* coherent choice for the cumulative (perfect dependence maximises the
sum's spread) and is deliberate given §2.

**Calibrating the width.** Week-on-week ratios of Friday-ending 7-day windows: 0.970, 0.792, 1.185,
1.024, 0.848, 0.749, **1.208**. Logs −0.030459, −0.233194, 0.169743, 0.023717, −0.164875, −0.289016,
0.188967; sum −0.335117; mean −0.047874; Σ squared deviations 0.215060; variance (n−1 = 6) 0.035843 →
**SD = 0.1893 per week in log space** (0.1303 last run — a 45 % increase in realised volatility).
Separately, the **trend** is uncertain: the logs of the ten ensemble g values in §4d are −0.142716,
−0.138113, −0.056570, −0.050241, −0.046044, −0.038740, −0.017146, 0.160417, 0.168054, 0.188967;
mean 0.0027868; Σ squared deviations 0.138; variance (n−1 = 9) 0.01536 → **SD = 0.1240 per week**
(0.0898 last run — the ensemble is now sharply bimodal).
Mechanical combination at horizon h = √(0.1893² + (h × 0.1240)²) = **0.226, 0.312, 0.417, 0.531**.

**Delivered spreads: σ = 0.20, 0.305, 0.41, 0.515** at +1…+4 — just below the mechanical combination
at every horizon, because the perfect-dependence construction already maximises the cumulative spread
and because the four-week growth process has genuine mean reversion (the oscillation is transient, not
a random walk in the growth rate). σ₁ = 0.20 rather than 0.19 because the +1 window is **9 days** and
contains three days (3, 4, 5 October) that have already happened but are unreported anywhere in the
repo.
A one-week 50 % interval is ×e^(±0.6745 × 0.20) = ×0.874 to ×1.144 and a 90 % interval
×e^(±1.645 × 0.20) = ×0.720 to ×1.390; on a +1 median of 615 that is **537–704 (50 %)** and
**443–855 (90 %)**.

| Path | +1 increment | implied four-week weekly g | death:case | Scenario |
|---|---|---|---|---|
| **P05** | 443 | 0.826 | 0.451 → 0.440 | The rebound was an oscillation and a laboratory catch-up: Ituri's −25.8 %/21 days generalises, Rwampara- and Bunia-type collapses spread, North Kivu's 2 October spike proves to be a post-mortem batch, the Ervebo rings in Bunia/Mongbwalu and the new Bas-Uélé/Sud-Ubangi rings contribute at +3/+4, and zones keep crossing 42 days case-free |
| **P25** | 537 | 0.915 | 0.474 → 0.473 | The medium-window estimators (#1 0.867, #5 0.871, #4 0.945, #7 0.951, #10 0.955) are the true trend: a sustained ~8 %/week decline resumes after a one-week bump |
| **P50** | 615 | ~1.000 | 0.490 → 0.497 | The reported curve plateaus near 450–485/week: North Kivu grows then decelerates, Ituri eases gently, the mix shifts toward higher-CFR North Kivu |
| **P75** | 704 | 1.054 | 0.507 → 0.522 | The short-window and structural estimators (#3 1.183, #8 1.174, #6 1.208) are closer to right: North Kivu runs at its WHO-measured +72.7 %/period from Beni/Katwa/Mabalako/Alimbongo, Ituri turns back up as the decontamination strike and IPC-kit stockouts bite, and deaths follow the community-confirmation channel |
| **P95** | 855 | 1.167 | 0.532 → 0.561 | A full second wave in reported terms: the September decline was substantially a detection artifact; undetected chains surface as the funding-driven laboratory expansion lands; Ituri and North Kivu both accelerate; **plus retrospective reconciliation** (every documented revision in this series has been upward, and the 22 July dump was 272 cases, 10.7 % of the then-cumulative 2,536) |

**Case increments and cumulatives (19 quantiles).** Increment = 615/483/474/453 × e^(σ_h z) with
z = −1.6449, −1.2816, −1.0364, −0.8416, −0.6745, −0.5244, −0.3853, −0.2533, −0.1257, 0, +0.1257,
+0.2533, +0.3853, +0.5244, +0.6745, +0.8416, +1.0364, +1.2816, +1.6449.

| | +1 | +2 | +3 | +4 | cum +1 | cum +2 | cum +3 | cum +4 |
|---|---|---|---|---|---|---|---|---|
| lo90 (P05) | 443 | 292 | 241 | 194 | 8,885 | 9,177 | 9,418 | 9,612 |
| lo80 (P10) | 476 | 327 | 280 | 234 | 8,918 | 9,245 | 9,525 | 9,759 |
| lo70 (P15) | 500 | 352 | 310 | 266 | 8,942 | 9,294 | 9,604 | 9,870 |
| lo60 (P20) | 520 | 374 | 336 | 294 | 8,962 | 9,336 | 9,672 | 9,966 |
| lo50 (P25) | 537 | 393 | 359 | 320 | 8,979 | 9,372 | 9,731 | 10,051 |
| lo40 (P30) | 554 | 412 | 382 | 346 | 8,996 | 9,408 | 9,790 | 10,136 |
| lo30 (P35) | 569 | 429 | 405 | 371 | 9,011 | 9,440 | 9,845 | 10,216 |
| lo20 (P40) | 585 | 447 | 427 | 398 | 9,027 | 9,474 | 9,901 | 10,299 |
| lo10 (P45) | 600 | 465 | 450 | 425 | 9,042 | 9,507 | 9,957 | 10,382 |
| **median** | **615** | **483** | **474** | **453** | **9,057** | **9,540** | **10,014** | **10,467** |
| hi10 (P55) | 631 | 502 | 499 | 483 | 9,073 | 9,575 | 10,074 | 10,557 |
| hi20 (P60) | 647 | 522 | 526 | 516 | 9,089 | 9,611 | 10,137 | 10,653 |
| hi30 (P65) | 664 | 543 | 555 | 552 | 9,106 | 9,649 | 10,204 | 10,756 |
| hi40 (P70) | 683 | 567 | 588 | 593 | 9,125 | 9,692 | 10,280 | 10,873 |
| hi50 (P75) | 704 | 593 | 625 | 641 | 9,146 | 9,739 | 10,364 | 11,005 |
| hi60 (P80) | 728 | 624 | 669 | 699 | 9,170 | 9,794 | 10,463 | 11,162 |
| hi70 (P85) | 757 | 663 | 725 | 773 | 9,199 | 9,862 | 10,587 | 11,360 |
| hi80 (P90) | 795 | 714 | 802 | 877 | 9,237 | 9,951 | 10,753 | 11,630 |
| hi90 (P95) | 855 | 798 | 930 | 1,057 | 9,297 | 10,095 | 11,025 | 12,082 |

Worked examples: P05 at +1 = 615 × e^(0.20 × −1.6449) = 615 × e^(−0.32898) = 615 × 0.71966 = 442.6 →
**443**. P95 at +4 = 453 × e^(0.515 × 1.6449) = 453 × e^(0.847124) = 453 × 2.33293 = 1,056.8 →
**1,057**. P75 at +3 = 474 × e^(0.41 × 0.6745) = 474 × e^(0.276545) = 474 × 1.31855 = 625.0 → **625**.

**Death increments and cumulatives (19 quantiles)**, each = the matching case path × its ratio path:

| | ratio (+1…+4) | +1 | +2 | +3 | +4 | cum +1 | cum +2 | cum +3 | cum +4 |
|---|---|---|---|---|---|---|---|---|---|
| lo90 (P05) | .4513 .4472 .4441 .4400 | 200 | 131 | 107 | 85 | 4,280 | 4,411 | 4,518 | 4,603 |
| lo80 (P10) | .4596 .4568 .4549 .4520 | 219 | 149 | 127 | 106 | 4,299 | 4,448 | 4,575 | 4,681 |
| lo70 (P15) | .4653 .4633 .4623 .4603 | 233 | 163 | 143 | 122 | 4,313 | 4,476 | 4,619 | 4,741 |
| lo60 (P20) | .4698 .4686 .4683 .4670 | 244 | 175 | 157 | 137 | 4,324 | 4,499 | 4,656 | 4,793 |
| lo50 (P25) | .4738 .4731 .4735 .4728 | 254 | 186 | 170 | 151 | 4,334 | 4,520 | 4,690 | 4,841 |
| lo40 (P30) | .4773 .4773 .4782 .4781 | 264 | 197 | 183 | 165 | 4,344 | 4,541 | 4,724 | 4,889 |
| lo30 (P35) | .4807 .4811 .4826 .4830 | 274 | 206 | 195 | 179 | 4,354 | 4,560 | 4,755 | 4,934 |
| lo20 (P40) | .4838 .4848 .4868 .4878 | 283 | 217 | 208 | 194 | 4,363 | 4,580 | 4,788 | 4,982 |
| lo10 (P45) | .4869 .4884 .4909 .4924 | 292 | 227 | 221 | 209 | 4,372 | 4,599 | 4,820 | 5,029 |
| **median** | **.4900 .4920 .4950 .4970** | **301** | **238** | **235** | **225** | **4,381** | **4,619** | **4,854** | **5,079** |
| hi10 (P55) | .4931 .4956 .4991 .5016 | 311 | 249 | 249 | 242 | 4,391 | 4,640 | 4,889 | 5,131 |
| hi20 (P60) | .4963 .4993 .5034 .5064 | 321 | 261 | 265 | 261 | 4,401 | 4,662 | 4,927 | 5,188 |
| hi30 (P65) | .4995 .5031 .5078 .5114 | 332 | 273 | 282 | 282 | 4,412 | 4,685 | 4,967 | 5,249 |
| hi40 (P70) | .5030 .5072 .5124 .5167 | 344 | 288 | 301 | 306 | 4,424 | 4,712 | 5,013 | 5,319 |
| hi50 (P75) | .5068 .5116 .5175 .5224 | 357 | 303 | 323 | 335 | 4,437 | 4,740 | 5,063 | 5,398 |
| hi60 (P80) | .5111 .5166 .5233 .5289 | 372 | 322 | 350 | 370 | 4,452 | 4,774 | 5,124 | 5,494 |
| hi70 (P85) | .5161 .5225 .5300 .5366 | 391 | 346 | 384 | 415 | 4,471 | 4,817 | 5,201 | 5,616 |
| hi80 (P90) | .5224 .5300 .5387 .5464 | 415 | 378 | 432 | 479 | 4,495 | 4,873 | 5,305 | 5,784 |
| hi90 (P95) | .5320 .5413 .5518 .5613 | 455 | 432 | 513 | 593 | 4,535 | 4,967 | 5,480 | 6,073 |

The ratio band runs **0.440 to 0.561** at +4. Its top is this outbreak's own observed weekly maximum
(0.5615, week to 14 August) and its bottom sits just below the observed minimum (0.4693, week to
25 September) — so the death band is anchored to the series' own realised range rather than to an
external CFR prior. The empirical week-on-week log-SD of the ratio is **0.0672** (computed from the
eight Friday-week ratios 0.5615, 0.5431, 0.5257, 0.4714, 0.5127, 0.4770, 0.4693, 0.5033: logs
−0.577143, −0.610461, −0.643024, −0.752048, −0.668065, −0.740239, −0.756513, −0.686569; mean
−0.679258; Σ squared deviations 0.031636; variance (n−1 = 7) 0.004519), and the band uses 0.050 at +1
rising to 0.074 at +4 — tighter than the raw ratio volatility at +1 because part of that volatility is
already carried by the case band, and widening with horizon because the provincial mix shift is itself
uncertain.

**How the width changes across horizons, and why.** On the **weekly-new increment** the 90 % width as
a share of the median runs 412/615 = **67.0 %**, 506/483 = **104.8 %**, 689/474 = **145.4 %**,
863/453 = **190.5 %** — against last run's 68.8 / 91.9 / 127.3 / 165.3 %, i.e. materially wider at
+2…+4 and about equal at +1. Three reasons: realised weekly volatility rose 0.1303 → **0.1893**; the
ensemble is now bimodal and straddles 1.0 (dispersion 0.0898 → **0.1240**), so the *direction* of the
four-week trend is genuinely contested for the first time since August; and the only new evidence this
run is the INSP sitrep stream — the web-research block was not refreshed past 2026-09-28, so there is
**no independent third-party reproduction of any of the six new daily rows**.
On the **cumulative**, the 90 % width is 412 → 918 → 1,607 → **2,470**, i.e. 2,470/10,467 = **23.6 %**
at +4 against last run's 14.1 %. On deaths the cumulative 90 % width is 255 → 556 → 962 → **1,470**
(28.9 % of the +4 median).

**Asymmetry.** At +4, cases: median 10,467, lo90 9,612 (−855), hi90 12,082 (+1,615) — a **1.9:1
upside skew** on the cumulative, which arises purely from the lognormal in levels plus the fact that a
cumulative series cannot fall. Unlike last run I add **no** separate one-sided add-on; the ten-round
record no longer supports treating the upside as the only live risk.

**Implied cumulative crude CFR at +4 by path:** 4603/9612 = **47.89 %**; 4841/10051 = **48.17 %**;
5079/10467 = **48.52 %**; 5398/11005 = **49.05 %**; 6073/12082 = **50.26 %**. All within ±1.8 points
of the observed crude **48.33 %** and far below the resolved-case **64.83 %**.
**Increment** CFRs over the four weeks: 523/1,170 = **44.7 %** (P05), 761/1,609 = **47.3 %** (P25),
999/2,025 = **49.3 %** (P50), 1,318/2,563 = **51.4 %** (P75), 1,993/3,640 = **54.8 %** (P95). P05–P50
sit inside the in-repo historical BDBV **25–51 %** band; P75 is at its edge; P95 sits above it but
**inside this outbreak's own observed weekly range** (0.469–0.562), which is the more binding
comparator.

**One acknowledged strain in the upper tail.** The +4 P95 of 1,057 cases is 151/day of reported
confirmations, against a maximum observed national laboratory throughput of ~475 samples/day. At
30 % positivity that throughput caps reported confirmations near ~142/day, so the P95 implicitly
requires either the funding-driven laboratory expansion (US$267 m from the US; US$175 m + a planned
US$80 m from the World Bank) to land inside the window, or a retrospective reconciliation dump, which
is not throughput-limited. Both are in the P95 scenario description; the figure is deliberately kept
at the edge of plausibility rather than trimmed.

## 5. What changed from the prior run, and why

1. **The decline ended and the discriminating diagnostic flipped.** Last week both major provinces
   showed *falling* positivity on *growing* denominators; this week both show *rising* positivity on
   *shrinking* denominators (national 13.6 % → 16.8 % on 414.6 → 371.2 samples/day). Central four-week
   geometric g moves **0.890 → 1.000**.
2. **Seven consecutive rising days** in the 7-day rolling total (375 on 25 Sep → 453 on 2 Oct) and six
   in the death rolling total (176 → 228). On the common horizon date of **11 October** the case
   median moves **8,777 → 9,057** and the death median **4,258 → 4,381**.
3. **North Kivu is now the engine and is gaining share.** NK 17.3 → 22.3 cases/day (+29 %), positivity
   9.8 % → 15.6 % on an 18.5 % smaller denominator, a new health zone (Alimbongo, 2 Oct, the first in
   a fortnight), and on 2 October **more cases than Ituri for the first time** (33 against 28). This
   is the one part of WHO report 19 (NK +72.7 %/period) that the new data confirms.
4. **Ituri has stopped falling but has not turned.** 34.6 → 35.8 cases/day, positivity 16.5 % →
   18.2 %, bed occupancy steady at 37–39 % with exits exceeding admissions on 2 October.
5. **Detection is degrading, so the reported series understates the turn.** Community share of
   confirmed deaths 62.9 % → **70.4 %**; contact follow-up to **73.1 %**; **no IPC kits at all** in
   Ituri on 1–2 October; **27 unswabbed bodies** on 1 October; the decontamination strike cutting
   Ituri ring-opening to 53 %; five–six Haut-Uélé points of control closed by strike.
6. **The death ratio path was lowered in level and reversed in slope**, from 0.505 → 0.490 to
   **0.490 → 0.497**, because the observed ratio eased to 0.5033 while the provincial mix now shifts
   toward higher-CFR North Kivu (+0.8 points over four weeks).
7. **Intervals widened materially and the one-sided upper add-on was dropped** (§4h), on measured
   grounds: realised weekly log-SD 0.1303 → **0.1893**, ensemble dispersion 0.0898 → **0.1240**, and a
   ten-round error record that is now five high and five low.
8. **The qualitative evidence base did not advance.** Nothing under `data/web_research/` is newer than
   2026-09-28, so every third-party corroboration and every WHO/ministry narrative statement is one to
   two weeks behind the numbers. This is carried as width, and as an explicit caveat (§6).

## 6. Assumptions and where the data were too thin

1. **Reported ≠ true.** Africa CDC puts the true epidemic at ~3× reported and the IHR Emergency
   Committee at 3–4×; WHO's own contact arithmetic (~30,000 listed against ~420,000 expected) implies
   large unobserved chains, and §4c argues that the detection gap *widened* in the anchor week. This
   forecasts the *reported confirmed* series only, and says nothing about curve-shape change in true
   incidence, spillover, or under-ascertainment.
2. **The anchor is the processed CSV's own last row**, sourced from the INRB-UMIE GitHub CSVs and
   corroborated to the unit by the `spread_summary.json` quotation of SitRep N°141. No PDF in this
   repo has `downloaded_report: true`, so every INSP value here is a parse or a narrative quotation,
   not a read of the source document.
3. **No third-party corroboration of the new rows.** Unlike the previous four runs, no non-INSP source
   in this repository reproduces any date after 26 September. The six new daily rows rest on a single
   reporting chain. This is a genuine reduction in evidential independence and is one of the three
   stated reasons for the wider bands.
4. **The 2026-09-16 confirmed-deaths cell remains blank.** One rolling-window death point (23 Sep)
   uses an interpolation (3,608) and is flagged; **no weekly figure in §4 depends on it.**
5. **No harmonisation dump is present in 27 September – 2 October** — the provincial splits, the
   community/intra-CTE death splits and the laboratory positives all sum exactly to the cumulative
   increments (§1a(ii)–(iii)). This week's rise is treated as signal. Retrospective reconciliation
   remains a live upside risk and is carried in the P85–P95 scenarios.
6. **Laboratory windows are six days for the new period against seven for the comparison period**, so
   every positivity comparison in §4c is made on a per-day basis; the national sample total for
   13–19 September is not quoted in the repo, so the longer Ituri/NK series is used there instead.
7. **CFR mechanism.** Deaths are modelled off same-window cases at 0.490–0.497, not off a lagged
   infection-fatality logic, because 70.4 % of confirmed deaths here are post-mortem community
   confirmations for which death and case confirmation coincide. The 29.6 % intra-CTE share carries a
   genuine lag; its effect is quantified in §4g and is small.
8. **Vaccine and therapeutics are in the lower intervals, not the median.** Ituri's cumulative is 817
   persons vaccinated with a stock-out interrupting vaccination on 30 September; Bas-Uélé is at 8.7 %
   of its target; Bunia ran at 135 doses/day against a 300/day target; in-repo evidence on Ervebo
   cross-protection against Bundibugyo is animal-challenge and binding-antibody evidence only, and
   BDBV-specific candidates are Phase I. The Tshopo experimental-treatment cohort is 29 confirmed
   cases. All contribute to P05–P20 at +3/+4 only.
9. **Mobility used qualitatively only.** The mirror is unchanged since 2026-07-27 for a tenth week
   (IDP matrices end 2025-12-22; flowminder covers March–April 2026; short-trip snapshots end
   2026-06-08). No mobility number enters a DRC-only count forecast.
10. **Too thin for a defensible separate forecast:** province-level series as standalone forecasts
    (Bas-Uélé and Sud-Ubangi contributed nothing identifiable in the week; Tshopo five cases); the
    suspected series (`national_cumulative_suspected_deaths` stops 2026-07-11,
    `national_cumulative_suspected_cases` 2026-08-04); any spatial metapopulation forecast, for the
    mobility reasons above; and **3, 4 and 5 October**, which are in the past but have no reported
    value anywhere in the repo and are therefore forecast rather than observed. The province
    decomposition in §4b/§4f informs the national median; it is not published as separate rows.
11. **Uganda, France and Germany are not forecast here.** Uganda is `ended` with its dashboard frozen
    at 2026-07-28 (20 confirmed cases, 2 deaths); France and Germany are single exported/medevac
    records with no in-country chain. Cross-border risk belongs to the spillover forecast.

## 7. Self-check

* **Ordering** `lo90 ≤ lo80 ≤ … ≤ lo10 ≤ median ≤ hi10 ≤ … ≤ hi90` holds on all 16 rows (each row is
  monotone in the single latent draw z by construction, and was verified value by value against the
  tables in §4h); all values are **non-negative integers**.
* **`new` covers the bridging interval at +1 (9 days, 3–11 Oct) and 7 days at +2…+4** (12–18 Oct,
  19–25 Oct, 26 Oct – 1 Nov); `days_from_anchor` = **9 / 16 / 23 / 30** from 2026-10-02.
* **Cumulative ≥ anchor everywhere** (minimum 8,885 ≥ 8,442 cases and 4,280 ≥ 4,080 deaths) and
  **non-decreasing across horizons** at every quantile (e.g. lo90 cases 8,885 → 9,177 → 9,418 →
  9,612; hi90 deaths 4,535 → 4,967 → 5,480 → 6,073).
* **`+1` cumulative = anchor + `+1` new at every quantile.** Worked: 8442+443 = 8885;
  8442+537 = 8979; 8442+615 = 9057; 8442+704 = 9146; 8442+855 = 9297; 4080+200 = 4280;
  4080+254 = 4334; 4080+301 = 4381; 4080+357 = 4437; 4080+455 = 4535. And
  `cumulative = anchor + Σ new` holds at every quantile at every horizon: e.g. median cases
  8442+615 = 9057, +483 = 9540, +474 = 10014, +453 = 10467; hi90 cases 8442+855 = 9297, +798 = 10095,
  +930 = 11025, +1057 = 12082; lo90 deaths 4080+200 = 4280, +131 = 4411, +107 = 4518, +85 = 4603;
  median deaths 4080+301 = 4381, +238 = 4619, +235 = 4854, +225 = 5079; hi50 deaths 4080+357 = 4437,
  +303 = 4740, +323 = 5063, +335 = 5398.
* **Interval widths increase with horizon.** Cases cumulative 90 % width **412 → 918 → 1,607 →
  2,470**; 50 % width **167 → 367 → 633 → 954**. Cases *new* 90 %: 412 → 506 → 689 → 863; 50 %: 167 →
  200 → 266 → 321. Deaths cumulative 90 %: **255 → 556 → 962 → 1,470**; 50 %: 103 → 220 → 373 → 557.
  Deaths *new* 90 %: 255 → 301 → 406 → 508; 50 %: 103 → 117 → 153 → 184.
* **16 rows** (2 metrics × 2 types × 4 horizons), `country` = DRC on every row; header matches the
  required schema exactly:
  `forecast_date,anchor_date,days_from_anchor,country,metric,type,horizon,horizon_date,lo90,lo80,lo70,lo60,lo50,lo40,lo30,lo20,lo10,median,hi10,hi20,hi30,hi40,hi50,hi60,hi70,hi80,hi90`.
* **Benchmarks.** Implied Rt (US CDC average interval between cases 10–16 d, mid-point 13 d): P05
  ≈ 0.70, P25 ≈ 0.86, **P50 1.11 in the first week then 0.97**, P75 ≈ 1.10–1.42, P95 ≈ 1.33 — the
  centre straddling 1 as a just-turned curve requires, the bottom inside the 2007 Uganda BDBV
  post-intervention credible interval (0.17–1.15), the top below the US CDC R0 of 2.51. Implied
  cumulative crude CFR at +4: 47.89 / 48.17 / 48.52 / 49.05 / 50.26 % against the observed 48.33 %.
* Every figure above traces to one of the files listed in §1; the daily chain, the provincial splits,
  the community/intra-CTE death splits and the laboratory positives are each reconciled to the unit in
  §1a; no current-outbreak figure is carried from memory or from outside this repository. All
  arithmetic in this file was done by hand; no code was run.
