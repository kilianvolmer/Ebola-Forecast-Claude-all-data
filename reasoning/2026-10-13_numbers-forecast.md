# Four-week reported-numbers forecast — 2026 Bundibugyo (BDBV) outbreak, DR Congo

**forecast_date:** 2026-10-13 (pipeline runtime contract)
**Information cutoff:** 2026-10-13T00:00:00Z — everything committed in this repository at that time
**Output:** `/home/user/Ebola-Forecast-Claude-all-data/forecasts/numbers/2026-10-13.csv` (16 rows, DRC only)
**Prior (not copied; scored in §2):** `reasoning/2026-10-06_numbers-forecast_v2.md` and
`forecasts/numbers/2026-10-06_v2.csv`. No `prior_forecasts/` mount this run.

**Headline — the early-October rebound crested on 6 October and the curve is now flat.** The 7-day
rolling total of national confirmed cases rose from its 25 September trough of 375 to a peak of
**504 on 6 October** and has since eased to **434 on 10 October**. The discriminating diagnostic has
*reversed sign* from last week: national samples analysed rose **371.2/day → 403.4/day (+8.7 %)**
while positivity fell **16.84 % → 15.37 %**, so a flat reported count now rests on *more* testing and
*less* positivity — the opposite configuration from last run. Underneath the flat national line the
composition moved sharply: **Ituri fell −15.5 %/day** (with both its denominator and its positivity
down) while **North Kivu rose +19.6 %/day**, but NK's rise is mostly denominator (samples/day +27.2 %,
positivity 15.56 % → 14.63 %). I therefore set a **plateau median**: four-week geometric growth
**≈ 0.991/week**, essentially flat with a gentle fade, and I **narrow** the intervals materially
(effective σ **0.185 / 0.25 / 0.315 / 0.38** against last run's 0.20 / 0.305 / 0.41 / 0.515), because
the ten-estimator ensemble has converged from bimodal (SD 0.124) to unimodal around 0.99 (SD 0.076)
and because two independent third-party sources now reproduce the series.

**Basis:** reported **laboratory-confirmed** cases and **confirmed** deaths only
(`national_cumulative_confirmed_cases`, `national_cumulative_confirmed_deaths`). Suspected/probable
excluded: `national_cumulative_suspected_deaths` still stops at **2026-07-11** and
`national_cumulative_suspected_cases` at **2026-08-04**
(`DRC_numerical_data_daily_metadata.json`), so no suspected-series forecast is defensible.

**Scope.** This forecasts reported *counts* for DRC only. It is **not** a forecast of curve-shape
change, of spillover, or of under-ascertainment.

---

## 1. Sources actually read this run

| File | What I took from it |
|---|---|
| `data/processed/DRC_numerical_data_daily.csv` | DRC daily cumulative confirmed cases / deaths / recoveries, 2026-05-14 → **2026-10-10**. New rows since last run: 10-04 **8603/4148/2235**, 10-05 **8665/4178/2259**, 10-06 **8728/4205/2269**, 10-07 **—/—/2292**, 10-08 **—/—/2320**, 10-09 **8914/4315/2338**, 10-10 **8978/4336/2356**. **The 2026-10-03 row is absent entirely** and the **case/death cells for 10-07 and 10-08 are blank** — both handled explicitly in §1a(ii)–(iii). No negative daily steps anywhere |
| `data/processed/DRC_numerical_data_daily_metadata.json` | Provenance (INSP sitreps via the INRB-UMIE/BDBV2026-Data GitHub CSVs). GitHub CSV `latest_date` **2026-10-06**, `latest_value` **8728 / 4205 / 2269**. `insp_fallback` **2026-10-10** = SitRep **N°149**, values **8978 / 4336 / 2356 / 945 in isolation**, `downloaded_report: false`. `insp_gap_fallbacks` also supply **10-09** (N°148, 8914 / 4315) and — critically — **10-07 (N°146)** and **10-08 (N°147)** with `national_cumulative_confirmed_cases: "4"` and `..._deaths: "2"`, i.e. **a parser failure, not a reporting gap**; because GitHub has no value for those two dates the combined CSV left them blank. New `github_parser_conflicts` for **10-04, 10-05, 10-06** show the same parser-vs-GitHub pattern (parser "4"/"2", GitHub retained). Suspected series still frozen at 2026-08-04 / 2026-07-11 |
| `data/spread-summaries/spread_summary.json` | Day-by-day INSP narrative to **2026-10-10** (`last_confirmed_case_date 2026-10-10`, `status: "active"`). Sitreps **N°143–N°149** quoted in full with daily new cases, provincial splits and community/intra-CTE death splits (§1a). **These quotations supply the 10-07 and 10-08 cumulatives (8,787 / 4,242 and 8,845 / 4,275) that the CSV left blank, and the 59 new cases of 4 October that pin the missing 3 October row.** Geographic extent **65 of 167 health zones (38.9 %)** in seven provinces after **Dakwa (Bas-Uélé)** was newly affected on 8 October; Alimbongo (NK) on 2 October. Also **WHO AFRO external situation report 21, data as of 4 October**: *487 confirmed cases and 224 confirmed deaths in the week ending 4 October*, cumulative **8,603 / 4,148**, 46 of 64 zones with a case in the last 21 days, and the outbreak's extension to **Kenya** (fourth country) in a traveller who left DRC via Beni and Uganda |
| `data/npi-summaries/npi_summary.json` | **National and provincial samples analysed with positives, every day 4–10 October** (the discriminating series, §4c), plus the 27 Sep – 2 Oct comparison window. Laboratory network stated at **26 active laboratories, >4,700 samples/day combined capacity** (WHO, 4 October) — i.e. throughput is limited by sample *collection*, not by capacity |
| `data/context-summaries/context_summary.json` | For 7–10 October: national contact follow-up **80.0 % on 7 Oct (24,717/30,891)**, Ituri 83.0 % (12,569/15,145), North Kivu 76–80.2 %, all below the 95 % threshold; **no IPC/hygiene kit supplied anywhere in Ituri on any of 7, 8, 9, 10 October**; **Ituri's alert indicators carried as not available for 8 October and the province transmitted no updated alert or contact data for 10 October**; Ituri safe burials 73.6 / 57.6 / 62.6 / 64.8 % of expected, with **20.8 / 32.3 / 28.6 %** of post-mortem sampling attempts defeated by refusals on 7–9 Oct; community deaths **26/37, 14/33, 30/40, 13/21** of confirmed deaths on 7–10 Oct; **Ituri bed occupancy 35.5 % (7 Oct) → 31.1 % → 30.6 % → 35.5 % (10 Oct) while North Kivu approaches saturation**; alerts refused admission at Mambasa for want of places on 9 and 10 October |
| `data/pharma-summaries/pharma_summary.json` | Ituri 10 October: **80 new admissions against 59 exits, 336 in isolation, 35.5 % occupancy**. Vaccination: **8,497 persons vaccinated across 15 health zones in five provinces (Bas-Uélé, Tshopo, Kinshasa, Ituri, Sud-Ubangi) as of 4 October**; Bas-Uélé **1,500 of a 13,202 target (11.4 %)** with **provincial ERVEBO stock exhausted from 8 October**; Haut-Uélé launched 8 October, **399 of 858 pre-registered by 10 October**; **vaccination still suspended in Ituri pending ERVEBO supply (10 October)**. Tshopo experimental-treatment cohort 439 persons (40 confirmed cases), 399 post-exposure prophylaxis |
| `data/web_research/{other_findings,effectiveness,acceptance,flexible}_summary.json` | **Refreshed this run** (`date_accessed` 2026-10-13; newest `date_published` 2026-10-12). Used: the **medRxiv v2 preprint of 9 October**, which extends its analysis to **public cumulative counts on 6 October 2026 of 8,728 cases and 4,205 deaths** — an independent reproduction of the CSV — and reports North Kivu zones with higher adjusted odds of a reported death than Ituri zones (**OR 1.46, 95 % CrI 0.99–2.14**) but concludes these ratios index *ascertainment*, not severity, and are unstable across cut-offs (1.78 → 2.54 → 1.67 → 1.51 → 1.46). Al Jazeera (11 Oct): **23,741 of 29,535 identified contacts followed up as of 4 October (80.4 %)**; Africa CDC's Kaseya (7 Oct): **only 23 % of *expected* contacts ever traced**. Acceptance: **bodies of two patients seized from the Bunia ISTM treatment centre on 5 October** after police fired warning shots; **a rapid-response team stoned at Biakato (Mandima, Ituri) on 8 October, 12 arrests**; mistrust and misinformation cited as drivers of the North Kivu surge in Beni and Butembo; Lubero territory's **seven health zones all now affected**. Health Minister Kamba announced on **2 October** a significant drop in new cases. Standing context retained: historical BDBV CFR range **25–51 %**; 2007 Uganda BDBV Rt **1.55 (1.02–2.36)** pre-control, **0.50 (0.17–1.15)** post; US CDC **R0 2.51**, **average interval between cases 10–16 days**; the rolling-origin evaluation preprint's warning that **21 days, not 28, is the longest routine horizon supportable** and that a Gompertz benchmark achieved only 25.9–34.1 % (cases) / 0.0–23.5 % (deaths) 80 % coverage |
| `data/processed/README_bdbv2026_mobility_data.md` + `data/raw/bdbv2026_mobility_data/manifest.json` | Manifest `checked_at` **2026-07-27T00:18:32Z**; snapshot unchanged for an eleventh week (IDP matrices end 2025-12-22; flowminder March/April 2026; short trips end 2026-06-08). Used qualitatively only; **no mobility number enters a DRC-only count forecast** |

### 1a. Reconciling the sources — three data problems, all closed

**(i) The anchor is the CSV's own last row.** `DRC_numerical_data_daily.csv` 2026-10-10 = **8,978 /
4,336**; `insp_fallback` for the same date = **8978 / 4336**; `spread_summary.json`'s quotation of
SitRep N°149 = **8,978 confirmed cases and 4,336 confirmed deaths**. Crude CFR 4336/8978 =
**48.295 %**, printed as 48.3 % ✓.

**(ii) The missing 3 October row is recoverable to the unit, and I do not interpolate it.** There is
no 2026-10-03 row in the CSV, no GitHub value and no `insp_gap_fallback` entry — no sitrep for that
reporting day exists in the repo. But SitRep **N°143 (4 October)** records **59 new confirmed cases**
and **23 community + 11 intra-CTE = 34 confirmed deaths**, "taking the national cumulative total to
8,603 confirmed cases and 4,148 confirmed deaths". Therefore
cum(3 Oct) = 8603 − 59 = **8,544** and 4148 − 34 = **4,114**, so
**3 October = 8544 − 8442 = 102 new cases and 4114 − 4080 = 34 new deaths.**
102 is the largest single day since 11 August (118). Because no sitrep was published for that
reporting day, **I treat the 102 as a probable catch-up/two-day artifact and trim it from the level
estimate** (§4e), while retaining it in every window-sum arithmetic.

**(iii) The blank 10-07 and 10-08 cells are a parser failure, not missing data.** The metadata's
`insp_gap_fallbacks` for those dates carry `national_cumulative_confirmed_cases: "4"` and
`national_cumulative_confirmed_deaths: "2"` — the same nonsense values the parser produced for 10-01,
10-04, 10-05 and 10-06, where GitHub values existed and were retained. For 10-07/10-08 GitHub had
nothing, so the cells were left blank. `spread_summary.json` supplies them from SitRep N°146 and
N°147: **8,787 / 4,242** (7 Oct) and **8,845 / 4,275** (8 Oct). **The chain is therefore complete and
closes exactly**, with no interpolation anywhere:

Cases 8442 **+102** = 8544 +59 = 8603 +62 = 8665 +63 = 8728 +59 = 8787 +58 = 8845 +69 = 8914 +64 =
**8,978**. Sum of the eight increments **536** = 8978 − 8442 ✓
Deaths 4080 **+34** = 4114 +34 = 4148 +30 = 4178 +27 = 4205 +37 = 4242 +33 = 4275 +40 = 4315 +21 =
**4,336**. Sum **256** ✓

**(iv) The provincial splits close to the unit for the last seven days.**
Ituri 23+30+33+29+20+47+30 = **212**; North Kivu 33+26+30+26+30+17+25 = **187**;
Haut-Uélé 2+5+0+4+3+1+7 = **22**; Tshopo 1+1+0+0+4+2+2 = **10**; Bas-Uélé 0+0+0+0+1+2+0 = **3**.
212+187+22+10+3 = **434** = the 7-day total 4–10 October ✓ (and this sum is independent of the
inferred 3 October value).

**(v) The laboratory positives equal the confirmations, day by day.** From `npi_summary.json`:
4 Oct 331 samples / 59 positive, 5 Oct 311/62, 6 Oct 523/63, 7 Oct 393/59, 8 Oct 390/58,
9 Oct 431/69, 10 Oct 445/64. Provincial sample totals sum to the national totals on every day
(e.g. 10 Oct: 198 Ituri + 220 NK + 13 HU + 7 Tshopo + 7 Bas-Uélé = 445 ✓; positives
30+25+7+2+0 = 64 ✓), and the positives are *identical* to the new-case counts in
`spread_summary.json`. Two independently summarised pillars agree to the unit.

**(vi) Two independent third-party reproductions this run** (absent last run): WHO AFRO report 21
gives **487 cases / 224 deaths for the week ending 4 October**, which equals
cum(10-04) − cum(09-27) = 8603 − 8116 = **487** and 4148 − 3924 = **224** ✓; and the medRxiv v2
preprint of 9 October uses **8,728 / 4,205 on 6 October**, equal to the CSV row ✓. Evidential
independence is materially better than last run, and that is one of the three reasons the bands
narrow (§4h).

**(vii) Contested sources and how they are treated.** The ministry's 2 October statement of a
"significant drop" and WHO report 21's "continues to expand geographically" are both partly right
and describe different things (incidence vs geography); the numerical series resolves the incidence
question and says *plateau*. Contact-tracing percentages remain irreconcilable across sources
(80.4 % of listed contacts vs 23 % of expected contacts, both published 7–11 October) and are used as
a reason for **width**, not direction. No contact-tracing percentage moves any part of the median.

## 2. Scoring the prior run (2026-10-06; its +1 horizon was 2026-10-11)

The prior anchored at 2026-10-02 (**8,442 / 4,080**) and its +1 was Sunday **11 October**, a 9-day
increment (3–11 Oct). The repo series now stops at **10 October**, so **8 of the 9 days are
observed** and only 11 October must be carried.

Observed 3–10 October = **536 cases, 256 deaths** (§1a(iii)).
Carry for Sunday 11 October. Recent Sundays: 20 Sep **61**, 27 Sep **49**, 4 Oct **59**; mean 56.3
against a contemporaneous daily mean of ~62–68, i.e. a Sunday factor ≈ 0.87. At the current
62.0 cases/day that is ≈ **54–60**; I take **57**. Deaths on the same Sundays: 33, 23, 34; mean 30,
against ~31.7/day, i.e. a factor ≈ 0.95 → ≈ **30**.

So the 9-day realisation is ≈ **593 cases** and ≈ **286 deaths**; cumulative ≈ **9,035 / 4,366**.

| Quantity (11 Oct, 9 d) | Prior median | lo50–hi50 | lo90–hi90 | Observed 3–10 Oct + est. 11 Oct | Verdict |
|---|---|---|---|---|---|
| DRC cases new | 615 | 537–704 | 443–855 | 536 + ≈ 57 = **≈ 593** | between lo20 (585) and lo10 (600) → **≈ P43** |
| DRC cases cumulative | 9,057 | 8,979–9,146 | 8,885–9,297 | **≈ 9,035** | ≈ P43 |
| DRC deaths new | 301 | 254–357 | 200–455 | 256 + ≈ 30 = **≈ 286** | between lo30 (274) and lo20 (283) → **≈ P41** |
| DRC deaths cumulative | 4,381 | 4,334–4,437 | 4,280–4,535 | **≈ 4,366** | ≈ P41 |

**The first +1 in eleven rounds to land essentially on the median.** Eleven-round record of the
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
| 2026-09-22 | 0.96 | 0.837 | **high** |
| 2026-09-29 | 0.890 | ≈ 1.17 | badly **low** |
| **2026-10-06** | **1.056 (first week)** | **1.042 (Friday week to 9 Oct)** | **≈ right (1.3 % high)** |

What the prior got right and wrong, in detail. Its first-week assumption of 1.056 against the
delivered Friday-week ratio of **472/453 = 1.042** was almost exact. Its *composition* was wrong in
offsetting directions: it assumed **Ituri 0.99** and delivered **≈ 0.855**, and assumed
**North Kivu 1.17** and delivered **1.182**. The national hit was therefore partly luck — Ituri fell
far faster than assumed and NK grew slightly faster, and the errors cancelled.

**Four changes made as a result.**
1. **The median is a plateau, not a direction.** The ten-estimator ensemble has converged on
   **median 0.987, mean 0.987** with dispersion SD 0.124 → **0.076** (§4d). I set a four-week
   geometric centre of **0.991**, with the curve flat at +1/+2 and fading mildly at +3/+4.
2. **Provincial factors are damped harder toward 1.** Ituri's measured 0.855 is carried as
   **0.92**, North Kivu's measured 1.182 as **1.09** (§4f). Last run's error was under-damping both;
   the single-week provincial ratio has mean-reverted in three consecutive rounds (NK 1.44 → 1.18;
   Ituri 1.04 → 0.855).
3. **Intervals narrowed** from σ 0.20 / 0.305 / 0.41 / 0.515 to **0.185 / 0.25 / 0.315 / 0.38**, on
   measured grounds: ensemble dispersion 0.124 → **0.076**, realised weekly log-SD 0.189 → **0.178**,
   and the return of independent third-party corroboration (§1a(vi)).
4. **The death ratio path is lowered and its upward drift reduced** (0.490→0.497 becomes
   **0.489→0.495**), because the community-death share fell 70.4 % → 64.4 % and because the medRxiv
   v2 preprint now puts the NK-vs-Ituri reported-fatality contrast at OR 1.46 with a credible lower
   limit of **0.99** — i.e. the provincial mix argument for a rising ratio has weakened.

## 3. Frame

* **Day-of-week, re-verified from first principles.** 2024-01-01 was a Monday; 2024 is a leap year
  (366 mod 7 = 2) → 2025-01-01 Wednesday; 2025 = 365 d (mod 7 = 1) → **2026-01-01 Thursday**.
  Day-of-year of 2026-10-10 = 31+28+31+30+31+30+31+31+30+10 = **283**; (283−1) mod 7 = 282 mod 7 = 2;
  Thursday + 2 = **Saturday**, so the anchor is a Saturday ✓. 2026-10-13 has doy 286;
  285 mod 7 = 5 → **Tuesday** ✓ (forecast_date). 2026-10-18 doy 291; 290 mod 7 = 3 → **Sunday** ✓,
  and remainder 3 also holds for 10-25 (doy 298), 11-01 (305) and 11-08 (312) ✓. Corroboration: WHO
  external situation reports 18, 19 and 21 carry data "as of" 13 and 20 September and 4 October
  (doy 256, 263, 277 — remainder 3 each) — all Sundays ✓.
* **Anchor.** `anchor_date` = **2026-10-10**, the latest date on or before the cutoff on which the
  DRC series reports cumulative confirmed cases or deaths (10-07 and 10-08 are blank for cases and
  deaths, and 10-03 has no row at all — §1a(ii)–(iii)). `anchor` = **8,978 confirmed cases** and
  **4,336 confirmed deaths**. Supporting detail at that date: crude CFR **48.295 %**, recoveries
  **2,356**, 945 patients in isolation, **65 of 167 health zones (38.9 %) in seven provinces**.
* **Horizons** (the first four Sundays strictly after 2026-10-13): **+1 = 2026-10-18,
  +2 = 2026-10-25, +3 = 2026-11-01, +4 = 2026-11-08**, with `days_from_anchor` = **8 / 15 / 22 / 29**.
* **Bridging interval.** `new` at **+1 spans 8 days (11 October – 18 October inclusive)** — one day
  longer than a week, because the anchor is a Saturday and the first horizon Sunday is eight days
  later. `new` at +2/+3/+4 spans the clean 7 days ending on the horizon date (19–25 Oct, 26 Oct –
  1 Nov, 2–8 Nov). Note that 11, 12 and 13 October have already occurred in real time but **no value
  for any of them exists anywhere in this repository**, so they are forecast like the rest.
* **Country.** DRC only. Uganda is `ended` (last confirmed case 2026-06-21, dashboard frozen at
  2026-07-28 with 20 confirmed cases and 2 deaths); France, Germany and now **Kenya** (WHO report 21:
  one case, a 40-year-old resident of DRC who flew Entebbe→Nairobi on 3 October) are single
  exported/medevac records with no in-country chain. Haut-Uélé, Tshopo, Bas-Uélé, Sud-Ubangi and
  South Kivu are DRC transmission settings with no independent series in the repo and sit inside the
  national total.

## 4. The arithmetic

### 4a. Weekly-new confirmed, two ways

**Saturday-to-Saturday 7-day differences** (the anchor is a Saturday; 3 Oct from §1a(ii)):

| 7 days ending (Sat) | Cases | cases/day | Deaths | deaths/day | death:case |
|---|---|---|---|---|---|
| 2026-09-12 | 7200−6604 = **596** | 85.1 | 3475−3175 = **300** | 42.9 | 0.5034 |
| 2026-09-19 | 7672−7200 = **472** | 67.4 | 3699−3475 = **224** | 32.0 | 0.4746 |
| 2026-09-26 | 8067−7672 = **395** | 56.4 | 3901−3699 = **202** | 28.9 | 0.5114 |
| 2026-10-03 | 8544−8067 = **477** | 68.1 | 4114−3901 = **213** | 30.4 | 0.4465 |
| **2026-10-10** | 8978−8544 = **434** | **62.0** | 4336−4114 = **222** | **31.7** | **0.5115** |

Week-on-week case ratios: 0.792, 0.837, 1.208, **0.910**. Death ratios: 0.747, 0.902, 1.054, **1.042**.

**Friday-to-Friday 7-day differences** (for continuity with the prior run, whose anchor was a Friday):

| 7 days ending (Fri) | Cases | Deaths |
|---|---|---|
| 2026-08-14 | **634** | **356** |
| 2026-08-21 | **615** | **334** |
| 2026-08-28 | **487** | **256** |
| 2026-09-04 | **577** | **272** |
| 2026-09-11 | **591** | **303** |
| 2026-09-18 | **501** | **239** |
| 2026-09-25 | **375** | **176** |
| 2026-10-02 | **453** | **228** |
| **2026-10-09** | 8914−8442 = **472** | 4315−4080 = **235** |

Friday case ratios: 0.970, 0.792, 1.185, 1.024, 0.848, 0.749, 1.208, **1.042**.
Friday death ratios: 0.938, 0.766, 1.063, 1.114, 0.789, 0.736, 1.295, **1.031**.

**The 7-day rolling case total, day by day** (`cum(t) − cum(t−7)`), 20 September → 10 October:

475, 428, 416, 415, 405, **375 (25 Sep)**, 395, 383, 398, 404, 410, 430, 453, 477, 487, 494,
**504 (6 Oct)**, 487, 469, 472, **434 (10 Oct)**.

The trough was **375 on 25 September**; the series rose for **eleven consecutive days to 504 on
6 October (+34.4 %)** and has fallen on four of the last four days to **434**, i.e. **−13.9 % off the
6 October crest** and **−27.2 %** off the 12 September peak of 596. Part of the shape is mechanical:
the 102 of 3 October entered the window on 3 October and left it on 10 October.

**The 7-day rolling death total**: 202 (26 Sep), 192, 195, 203, 219, 209, 228, 213, 224, 224, 223,
224, 233, **235 (9 Oct)**, **222 (10 Oct)** — essentially flat at 222–235 for the whole period.

### 4b. Where the flat national line comes from — the structural decomposition

| Province | 27 Sep – 2 Oct (6 d) | per day | **4 – 10 Oct (7 d)** | per day | change/day | share of last 7 d |
|---|---|---|---|---|---|---|
| **Ituri** | 27+36+32+43+49+28 = **215** | 35.83 | 23+30+33+29+20+47+30 = **212** | **30.29** | **−15.5 %** | **48.8 %** |
| **North Kivu** | 18+12+17+31+23+33 = **134** | 22.33 | 33+26+30+26+30+17+25 = **187** | **26.71** | **+19.6 %** | **43.1 %** |
| Haut-Uélé + Tshopo + Bas-Uélé | 21+5+0 = **26** | 4.33 | 22+10+3 = **35** | **5.00** | +15.4 % | 8.1 % |
| **National** | **375** | **62.50** | **434** | **62.00** | **−0.8 %** | 100 % |

(3 October is excluded from both windows because no provincial split exists for it; the comparison is
made per day. Window midpoints are 29.5 September and 7 October, **7.5 days apart**, so a weekly
factor is the per-day ratio raised to the 7/7.5 power.)

**Read:** the national count is flat to a rounding error, but **North Kivu has overtaken Ituri as a
share of the flow for the first time on a weekly basis** (43.1 % against 48.8 %, with NK exceeding
Ituri on 4, 6, 7 and 8 October). Ituri's share of *cumulative* confirmed cases fell 76.3 % (25 Sep) →
75.5 % (2 Oct) → **74.1 % (9 Oct)**.

### 4c. Is the plateau real, or a reporting artifact? (the discriminating test)

**Laboratory denominators, read day by day from `npi_summary.json`.**

*National:*

| Window | Samples | Positives | Samples/day | Positivity |
|---|---|---|---|---|
| 27 Sep – 2 Oct (6 d) | 270+380+328+474+452+323 = **2,227** | **375** | 371.2 | **16.84 %** |
| **4 – 10 Oct (7 d)** | 331+311+523+393+390+431+445 = **2,824** | **434** | **403.4** | **15.37 %** |

*Ituri:*

| Window | Samples | Positives | Samples/day | Positivity |
|---|---|---|---|---|
| 20 – 26 Sep | 1,464 | 242 | 209.1 | 16.5 % |
| 27 Sep – 2 Oct | 1,183 | 215 | 197.2 | 18.17 % |
| **4 – 10 Oct** | 146+146+221+175+139+218+198 = **1,243** | **212** | **177.6** | **17.06 %** |

*North Kivu:*

| Window | Samples | Positives | Samples/day | Positivity |
|---|---|---|---|---|
| 20 – 26 Sep | 1,233 | 121 | 176.1 | 9.8 % |
| 27 Sep – 2 Oct | 861 | 134 | 143.5 | 15.56 % |
| **4 – 10 Oct** | 161+116+265+180+180+156+220 = **1,278** | **187** | **182.6** | **14.63 %** |

**The verdict is the mirror image of last week's, and it is the single most important finding of this
run.** Last week the rise came with *falling* sample volume and *rising* positivity — the signature of
detection losing ground. This week the flat count comes with **rising sample volume (+8.7 %/day) and
falling positivity (−8.7 % relative)** — so **true incidence is, if anything, falling slightly while
the reported count holds flat on more testing.**

* **Ituri: a genuine decline, not a testing artifact.** Samples/day **−9.9 %** *and* positivity
  **18.17 % → 17.06 %** (−6.1 % relative). Both legs down, so the −15.5 %/day in reported cases is
  roughly two-thirds denominator and one-third signal — but the signal leg is real.
* **North Kivu: mostly a denominator effect.** Samples/day **+27.2 %** while positivity fell
  **15.56 % → 14.63 %**. On a constant denominator NK would have been roughly **flat to −6 %**, not
  +19.6 %. This materially weakens the "North Kivu is exploding" reading that drove last week's
  median.
* Combined Ituri + NK: samples/day 340.7 → **360.1 (+5.7 %)**, positivity **17.07 % → 15.83 %**.

**Second leg — the surveillance funnel improved slightly but remains broken.** Contact follow-up rose
from 73.1 % (2 Oct) to **80.0 % nationally on 7 October** (24,717/30,891), Ituri 83.0 %, NK 76–80.2 %,
every province below the 95 % threshold; Africa CDC separately puts the share of *expected* contacts
ever traced at **23 %**. Community deaths fell from **70.4 %** of confirmed deaths to **64.4 %**
(143 of 222 over 4–10 October) — a modest improvement in the detection-ceiling diagnostic.

**Third leg — but reporting completeness in the epicentre is degrading.** Ituri's alert indicators
are carried as **not available for 8 October** and the province **transmitted no updated alert or
contact data for 10 October**, so the national alert/contact figures of those two days exclude the
province holding three-quarters of cumulative cases. **No IPC/hygiene kit was supplied anywhere in
Ituri on any of 7–10 October.** Between **20.8 % and 32.3 %** of Ituri's post-mortem sampling
attempts were defeated by refusals; only 57.6–73.6 % of expected safe burials were carried out. Two
bodies were **seized from the Bunia treatment centre on 5 October**; a rapid-response team was
**stoned at Biakato on 8 October**. Unswabbed and seized bodies are unconfirmed cases.

**Counter-evidence that stops me projecting a decline as fast as the last week's 0.910.**
1. **North Kivu is still adding geography and is saturating its beds.** Alimbongo newly affected
   2 October; **all seven health zones of Lubero territory now affected**; NK bed occupancy
   "approaching saturation" while Ituri's large capacity stays little used. Saturation caps
   admission-based detection but does not cap post-mortem confirmation.
2. **Ituri is not monotone.** It reported **47 cases on 9 October**, its highest day since 1 October,
   and 80 admissions against 59 exits on 10 October (admissions now exceed exits, a reversal of the
   2 October picture).
3. **The 10 October anchor day is mildly truncated** (§4e).
4. **A new health zone on 8 October** (Dakwa, Bas-Uélé), taking the country to 65 of 167.
5. **The eleven-round record** shows that extrapolating the last window's direction is this
   forecaster's dominant failure mode, in both directions.

**Counter-evidence that stops me projecting renewed growth.**
1. **The positivity/denominator test above**, in both major provinces and nationally.
2. **Four consecutive falling days** in the rolling total off the 6 October crest.
3. **Ituri's two-leg decline**: fewer samples *and* lower positivity, with bed occupancy down from
   37–39 % (early Oct) to 30.6–35.5 % and 336 patients against 378 on 2 October.
4. **Community-death share down** 70.4 % → 64.4 %; contact follow-up up 73.1 % → 80.0 %.
5. **Vaccination cannot be credited.** The national cumulative is **8,497 persons vaccinated across
   15 health zones in five provinces as of 4 October** — overwhelmingly frontline workers in
   provinces that are *not* the epicentre (Tshopo, Bas-Uélé, Kinshasa, Sud-Ubangi). **Vaccination
   remains suspended in Ituri pending ERVEBO supply as of 10 October**, and **Bas-Uélé's provincial
   stock was exhausted from 8 October** at 1,500 of a 13,202 target (11.4 %). In-repo evidence on
   Ervebo cross-protection against Bundibugyo is animal-challenge and binding-antibody evidence only,
   with WHO stating efficacy against BVD in humans remains unknown; BDBV-specific candidates
   (ChAdOx1, mRNA-1469) are Phase I. **No vaccine effect enters the median**; it supports P05–P20 at
   +3/+4 only. The Tshopo experimental-treatment cohort (439 persons, 40 confirmed cases) is far too
   small to move a national count and is likewise excluded from the median.

### 4d. Central growth — an ensemble of ten

All computed here, by hand, from in-repo data.

| # | Framing | g/week |
|---|---|---|
| 1 | Log-linear fit to the 7-day rolling total, **21 days** (20 Sep – 10 Oct), slope +0.0072268/day | **1.052** |
| 2 | Log-linear fit to the 7-day rolling total, **14 days** (27 Sep – 10 Oct), slope +0.0156549/day | **1.116** |
| 3 | Log-linear fit to the 7-day rolling total, **7 days** (4 – 10 Oct), slope −0.0181695/day | **0.881** |
| 4 | Log-linear fit to nine **Friday** weeks 634, 615, 487, 577, 591, 501, 375, 453, 472, slope −0.0460230/wk | **0.955** |
| 5 | Non-overlapping **14-day blocks**: 867 (13–26 Sep) → 911 (27 Sep–10 Oct), ratio 1.050750 over 2 wk | **1.025** |
| 6 | Last **Saturday-week ratio** 477 → 434 | **0.910** |
| 7 | **Two-week geometric mean** of the last two Saturday-week ratios √(1.207595 × 0.909853) | **1.048** |
| 8 | **Structural**, provincial per-day ratios × current shares (§4b) | **1.019** |
| 9 | Non-overlapping **28-day blocks**: 2,179 (16 Aug–12 Sep) → 1,778 (13 Sep–10 Oct), ratio 0.816017 over 4 wk | **0.950** |
| 10 | **Constant-denominator proxy**: cases at fixed testing volume, i.e. the positivity ratio 15.37/16.84 = 0.91270 over 7.5 d | **0.918** |

Worked arithmetic for #1: n = 21, x = 0…20, x̄ = 10, Σ(x−x̄)² = 2×385 = 770; rolling totals 475, 428,
416, 415, 405, 375, 395, 383, 398, 404, 410, 430, 453, 477, 487, 494, 504, 487, 469, 472, 434 with
logs 6.163315, 6.059123, 6.030685, 6.028278, 6.003887, 5.926926, 5.978886, 5.948035, 5.986452,
6.001415, 6.016157, 6.063785, 6.115892, 6.167510, 6.188264, 6.202535, 6.222576, 6.188264, 6.150603,
6.156979, 6.073044. Σ(x−x̄)y = 338.565209 − 333.000610 = **+5.564599**; slope = 5.564599/770 =
+0.00722675/day; ×7 = +0.0505873 → g = e^(0.0505873) = **1.0519**.
Worked arithmetic for #2: n = 14, Σ(x−x̄)² = 227.5; Σ(x−x̄)y = 150.629184 − 147.067688 =
**+3.561496**; slope = +0.01565493/day; ×7 = +0.10958 → g = **1.1158**. (This estimator starts at the
trough and is the ensemble's upper outlier.)
Worked arithmetic for #3: n = 7, Σ(x−x̄)² = 28; Σ(x−x̄)y = 36.683693 − 37.192438 = **−0.508745**;
slope = −0.01816946/day; ×7 = −0.12719 → g = **0.8806**.
Worked arithmetic for #4: x̄ = 4, Σ(x−x̄)² = 60; Σ(x−x̄)y = 61.046050 − 63.807432 = **−2.761382**;
slope = −0.04602303/week → g = e^(−0.046023) = **0.9550**.
Worked arithmetic for #5: 8978 − 8067 = 911; 8067 − 7200 = 867; 911/867 = 1.050750;
√1.050750 = **1.02506**.
Worked arithmetic for #8: Ituri (30.286/35.833) = 0.84518 over 7.5 d → e^(ln 0.84518 × 7/7.5) =
e^(−0.157023) = **0.85469**; NK (26.714/22.333) = 1.19617 → e^(+0.167206) = **1.18200**;
other (5.000/4.333) = 1.15385 → e^(+0.133561) = **1.14289**. Shares 212/434 = 0.48848,
187/434 = 0.43088, 35/434 = 0.08065. Weighted: 0.48848×0.85469 + 0.43088×1.18200 + 0.08065×1.14289 =
0.417498 + 0.509300 + 0.092174 = **1.01897**.
Worked arithmetic for #9: 8978 − 7200 = 1,778; 7200 − 5021 = 2,179; 1778/2179 = 0.816017;
e^(ln 0.816017 / 4) = e^(−0.050833) = **0.95044**.
Worked arithmetic for #10: 15.37/16.84 = 0.912708 over 7.5 d → e^(ln 0.912708 × 7/7.5) =
e^(−0.085256) = **0.91828**.

Sorted: 0.881, 0.910, 0.918, 0.950, **0.955, 1.019**, 1.025, 1.048, 1.052, 1.116.
**Median of the ten = 0.987; mean = 0.9874.** Unlike last run the ensemble is **unimodal and tightly
clustered around 0.99**: seven of ten estimators lie between 0.91 and 1.05. Dispersion of the logs:
mean −0.0153062, Σ squared deviations 0.0524502, variance (n−1 = 9) 0.0058278 → **SD = 0.0763 per
week**, against 0.1240 last run. **The direction of the four-week trend is no longer contested; only
its magnitude is.**

### 4e. Right-truncation, the 3 October artifact, and the level

Daily confirmations 4–10 October: 59, 62, 63, 59, 58, 69, **64**. The anchor day 10 October is a
**Saturday**. Saturday values over five weeks: 12 Sep **87**, 19 Sep **58**, 26 Sep **78**,
3 Oct **102**, 10 Oct **64**, against contemporaneous week means of 85.1, 67.4, 56.4, 68.1, 62.0 —
ratios 1.022, 0.860, 1.383, 1.497, **1.032**, mean of the first four **1.19**. On a
day-of-week-adjusted basis the anchor day therefore runs roughly **13 % below** what a typical
Saturday would imply (62.0 × 1.19 ≈ 74 expected against 64 observed), but the Saturday factor is far
too volatile (0.86 to 1.50) to carry explicitly. Its mechanism is visible and mild: 445 samples were
analysed on 10 October, the second-highest of the week, at the **lowest Ituri positivity of the week
(15.2 %)**. I treat this as a **small (~3 %) downward truncation**, not the 13 % the raw day-of-week
factor suggests.

**The 3 October level problem.** 102 cases on a day with **no situation report in the repository** is
the single largest distortion in the window. It inflates the 7-day window ending 3 October to 477 and
deflates the window ending 10 October to 434 purely by entering and leaving. I therefore compute an
**outlier-trimmed level** from the nine days 1, 2, 4, 5, 6, 7, 8, 9, 10 October:
cases 76+66+59+62+63+59+58+69+64 = **576**; 576/9 = **64.0/day = 448/week**.
Deaths 24+38+34+30+27+37+33+40+21 = **284**; 284/9 = **31.56/day = 220.9/week**.

Three readings of the current level: last clean 7 days **434**, trimmed 9-day **448**, 14-day mean
**455.5**. I use **r₀ = 440/week (62.9/day)**, between the last-7 and the trimmed-9, i.e. a **+1.4 %**
level correction on the observed 434 covering the anchor-day truncation. I do **not** use 455.5,
because the 14-day window contains the full 102.

### 4f. Central path for cases

Base week (4–10 Oct): **434 cases** = Ituri **212** (48.8 %), North Kivu **187** (43.1 %), other
**35** (8.1 %). Check: 212 + 187 + 35 = 434 ✓.

Structural weekly blocks, with B1 = 11–17 Oct, B2 = 18–24 Oct, B3 = 25–31 Oct, B4 = 1–7 Nov,
B5 = 8–14 Nov. Factors applied province by province, then the whole path scaled by the level
correction 440/434 = **1.01382** (§4e):

| Block | Ituri (g) | North Kivu (g) | Other (g) | Raw total | **× 1.01382** | implied national g |
|---|---|---|---|---|---|---|
| observed, 4–10 Oct | 212 | 187 | 35 | **434** | 440 (level) | — |
| B1 (11–17 Oct) | 195.04 (0.92) | 203.83 (1.09) | 36.75 (1.05) | 435.62 | **441.64** | 1.0037 |
| B2 (18–24 Oct) | 181.39 (0.93) | 216.06 (1.06) | 37.85 (1.03) | 435.30 | **441.32** | 0.9993 |
| B3 (25–31 Oct) | 170.51 (0.94) | 222.54 (1.03) | 37.85 (1.00) | 430.90 | **436.85** | 0.9899 |
| B4 (1–7 Nov) | 161.98 (0.95) | 222.54 (1.00) | 37.09 (0.98) | 421.61 | **427.43** | 0.9784 |
| B5 (8–14 Nov) | 153.88 (0.95) | 215.86 (0.97) | 35.61 (0.96) | 405.35 | **410.95** | 0.9614 |

Four-week geometric mean of the structural total (421.61/434)^(1/4) = e^(ln 0.971452 / 4) =
e^(−0.0072403) = **0.99278** — essentially flat, slightly above the ensemble centre of 0.987 and far
from either single-week reading (0.910 or 1.208).

**The judgment calls, named.**
* **Ituri 0.92 → 0.95.** Ituri's measured ratio is **0.855**; I carry 0.92, i.e. I damp the measured
  decline by about half. *For a real decline:* both legs point down (samples/day −9.9 %, positivity
  18.17 % → 17.06 %); bed occupancy 37–39 % → 30.6–35.5 % with 336 patients against 378 on 2 October;
  WHO's 21-day Ituri measure of −25.8 % (to 20 Sep) with Bunia −29.5 % and Rwampara −45.3 %; Ituri's
  cumulative share falling 76.3 % → 74.1 %; 18 of 64 zones with no case in 21 days (WHO report 21).
  *Against:* 47 cases on 9 October; 80 admissions against 59 exits on 10 October; **no IPC kits at all
  on 7–10 October**; 20.8–32.3 % of post-mortem sampling defeated by refusals; bodies seized at Bunia
  on 5 October and a team stoned at Biakato on 8 October; the province transmitted no alert or contact
  data on 10 October; ERVEBO vaccination suspended. **If Ituri's measured 0.855 is in fact the truth,
  the realisation lands in the lower half of the band** — this is the largest single source of width.
* **North Kivu 1.09 → 0.97.** NK's measured ratio is **1.182**, which I damp to 1.09 at +1 and below
  1 by +4. The decisive reason is §4c: NK's rise is largely a denominator effect (samples/day +27.2 %
  on falling positivity), so on a constant-testing basis NK is roughly flat. NK is nonetheless held
  above 1 at +1/+2 because of Alimbongo (2 Oct), all seven Lubero zones now affected, front-line
  worker infections (3 of 30 cases on 9 Oct), and documented mistrust in Beni and Butembo. The peak
  of the NK path (222.5 at B3/B4) stays **well below NK's own observed weekly maximum of ~269**.
* **Other 1.05 → 0.96.** Haut-Uélé 22, Tshopo 10, Bas-Uélé 3 in the base week; Dakwa (Bas-Uélé) newly
  affected 8 October and Haut-Uélé's 7 cases on 10 October argue for a touch of growth from a small,
  volatile base; held near flat and faded.
* **No turning point is imposed.** The path is a plateau with a mild fade; the band spans a resumed
  decline (P05–P25) and renewed growth (P75–P95).

**Horizon windows** (`new` at +1 covers 8 days, 11–18 Oct; +2…+4 cover 7 days each):

| Horizon | days | composition | increment |
|---|---|---|---|
| +1 (to 18 Oct) | **8** | B1 (11–17 Oct) = 441.64, plus 1 day of B2 = 441.32/7 = 63.05 | 504.69 → **505** |
| +2 (to 25 Oct) | 7 | 6/7 × B2 + 1/7 × B3 = 378.27 + 62.41 | 440.68 → **441** |
| +3 (to 1 Nov) | 7 | 6/7 × B3 + 1/7 × B4 = 374.44 + 61.06 | 435.50 → **436** |
| +4 (to 8 Nov) | 7 | 6/7 × B4 + 1/7 × B5 = 366.37 + 58.71 | 425.08 → **425** |

Cumulative: 8978 + 505 = **9,483**; +441 = **9,924**; +436 = **10,360**; +425 = **10,785**.
**The median crosses 10,000 reported confirmed cases between 25 October and 1 November.**

Consistency check on the implied 7-day-window ratios: the +1 increment scaled to seven days is
505 × 7/8 = **441.9**, so 441.9/440 = **1.0043**; 441/441.9 = **0.998**; 436/441 = **0.9887**;
425/436 = **0.9748**. Product = 1.0043 × 0.998 × 0.9887 × 0.9748 = **0.96619** → four-week geometric
mean e^(ln 0.96619 / 4) = e^(−0.008599) = **0.9914** ✓, matching the structural 0.9928 to within the
level-correction rounding.

**Benchmark checks.**
(a) Implied Rt with the US CDC-cited **average interval between cases of 10–16 days** (mid-point
13 d): first week r = ln(1.0043)/7 = 0.0006130/day → Rt = e^(0.0006130 × 13) = **1.008**; over +2…+4
the geometric weekly factor is (425/441.9)^(1/3) = e^(−0.013000) = 0.9871 → Rt = **0.976**. The median
therefore sits **just at 1 now and just below 1 later** — the right statement for a curve that has
crested and flattened, and far below the US CDC R0 of 2.51.
(b) **P05 implies Rt ≈ 0.73** (four-week weekly factor 0.847), inside the 2007 Uganda BDBV
post-intervention credible interval (0.50, 0.17–1.15); **P95 implies Rt ≈ 1.32** (weekly factor
1.159), below the 2007 pre-control Rt of 1.55.
(c) Median daily rate runs **63.1/day at +1 to 60.7/day at +4**, against **62.0/day observed** in the
anchor week, 64.0/day on the trimmed nine days and 65.1/day over 14 days.
(d) Throughput: the **P95 at +4 of 794/week = 113/day** would require ~28 % positivity on the current
403 samples/day — high but observed on single days (28.4 % in NK on 2 October), and far inside the
network's stated >4,700 samples/day capacity. **The upper tail no longer requires a reconciliation
dump to be reachable**, unlike last run. The **P05 at +4 of 227/week = 32.4/day** implies ~8 %
positivity, just below the observed national low of 9.1 % (25 September). Both tails are attainable.
(e) At Africa CDC's ~3× under-ascertainment (IHR EC 3–4×) the +4 median cumulative maps to
**≈ 32,400 true cases** (32,400–43,100). Context only; this forecast is of reported counts.

### 4g. Deaths and CFR

Same-window new deaths / new cases on Saturday 7-day windows: 0.5034, 0.4746, 0.5114, 0.4465,
**0.5115**. Trimmed 9-day (§4e) **284/576 = 0.4931**. Trailing 14-day 435/911 = **0.4775**; 21-day
637/1306 = **0.4877**; 28-day 861/1778 = **0.4843**.

Crude cumulative CFR: 48.33 % (2 Oct) → **48.295 % (10 Oct)** — flat at 48.2–48.4 % for seven weeks.
Resolved-case CFR: 4336/(4336+2356) = **64.79 %**, barely moved from 64.83 % on 2 October.
Recoveries 2,213 (2 Oct) → **2,356 (10 Oct)**, i.e. **+143 in eight days, 17.9/day**, down from
23.8/day — recovery reporting is slowing.

**Four forces, and where they now point.**
* **Down — the community-death share fell.** Community deaths confirmed by post-mortem swab were
  **143 of 222 (64.4 %)** over 4–10 October, against **126 of 179 (70.4 %)** the previous week.
  For community deaths the lag is zero (death confirmation *is* case confirmation), so a falling
  community share mechanically lowers the same-window ratio.
* **Up, but weakly — the provincial mix.** North Kivu's share of confirmed cases rose 33.3 % → 43.1 %
  and NK's cumulative CFR (≈ 58–59 %) exceeds Ituri's (≈ 46 %). But the medRxiv v2 preprint of
  9 October puts the NK-vs-Ituri *adjusted* odds of a reported death at **OR 1.46 with 95 % CrI
  0.99–2.14**, unstable across cut-offs (1.78, 2.54, 1.67, 1.51, 1.46 on 20 Jul, 30 Aug, 30 Sep,
  5 Oct, 6 Oct), and concludes that **a 1.25-fold difference in the ratio of death-to-case
  ascertainment between provinces would suffice to produce the whole contrast**. I therefore apply
  the mix effect at roughly a quarter of the strength last run used.
* **Neutral — the lag.** On a flat case curve the same-window ratio is approximately unbiased; the
  35.6 % intra-CTE fraction carries a genuine ~one-week lag whose effect on a flat curve is < 0.005.
* **Mixed — case management.** Resolved-case CFR essentially unchanged (65.33 % → 64.83 % → 64.79 %);
  Ituri occupancy low at 30.6–35.5 % **but admissions now exceed exits** (80 vs 59 on 10 October);
  recoveries slowing to 17.9/day; alerts refused admission at Mambasa for lack of places on 9 and
  10 October; Bas-Uélé still has **no standards-compliant treatment centre and no ambulance**.

**Central same-window ratio path 0.489, 0.491, 0.493, 0.495** — a shade below the trimmed-window
0.4931, above the 14-day 0.4775, and with a much shallower upward drift than last run's 0.490 → 0.497.

* +1: 0.489 × 505 = 246.9 → **247**; cumulative 4336 + 247 = **4,583**
* +2: 0.491 × 441 = 216.5 → **217**; cumulative **4,800**
* +3: 0.493 × 436 = 214.9 → **215**; cumulative **5,015**
* +4: 0.495 × 425 = 210.4 → **210**; cumulative **5,225**

Implied crude cumulative CFR: 4583/9483 = **48.33 %**, 4800/9924 = **48.37 %**, 5015/10360 =
**48.41 %**, 5225/10785 = **48.45 %** — drifting up only **0.16 points** from the observed 48.295 %,
and far below the 64.79 % resolved-case figure. Implied deaths/day at +1 = 247/8 = **30.9**, against
the observed **31.7/day**. Increment CFR over the four weeks **889/1,807 = 49.2 %**, against the last
fortnight's 0.4775 and the last week's 0.5115 — in between, and at the top of the in-repo historical
BDBV **25–51 %** band, where this outbreak has sat throughout.

*Lag treatment.* Deaths are modelled off same-window cases rather than lagged cases because **64.4 %
of confirmed deaths in this series are community deaths confirmed by post-mortem swab**, for which
the lag is zero. The remaining 35.6 % carry a real lag, which on a flat curve is negligible in
aggregate.

*Where the data were too thin:* **I could not decompose this week's deaths by province.** The
sitreps give the intra-CTE deaths by province on only two of the seven days (4 and 9 October) and
never the community deaths by province, so no provincial death:case ratios are computable for
4–10 October. The mix argument is therefore carried on *cumulative* provincial CFRs plus the medRxiv
odds ratio, both of which are weaker evidence than last run's direct computation — a further reason
the ratio drift is set small.

### 4h. Intervals — coherent percentile paths and the dependence assumed

**Dependence.** The dominant uncertainty is about the **regime** — whether Ituri's measured −15 %/day
is the true trend or an artifact of its falling sample volume, whether North Kivu's growth survives
the removal of its denominator effect, and whether Ituri's degrading reporting completeness
suppresses the count or produces a later reconciliation. Regimes persist across weeks; week-to-week
counting noise is small by comparison (434 cases/week implies a Poisson CV of ~4.8 %). I therefore
assume the four weekly increments are **perfectly positively dependent through a single latent
draw**: for a standard normal draw z,

`new(+h) = median(+h) × e^(σ_h z)` with `σ = 0.185, 0.25, 0.315, 0.38`,
`deaths(+h) = new(+h) × ratio(+h)` with `ratio(+h) = median_ratio(+h) × e^(ρ_h z)`,
`ρ = 0.045, 0.052, 0.059, 0.066` (same z — an upside case path is a detection-degraded,
community-death-heavy path and therefore carries a higher death:case ratio).

Each reported percentile is therefore **one internally consistent scenario path** in which a path that
is low at +1 stays low at +2…+4. Consequently `cumulative = anchor + Σ new` holds **exactly at every
percentile**, and in particular the +1 cumulative quantile equals anchor + the matching +1 new
quantile. This is the *widest* coherent choice for the cumulative (perfect dependence maximises the
sum's spread).

**Calibrating the width.** Week-on-week ratios of Friday-ending 7-day windows (8 ratios): 0.970,
0.792, 1.185, 1.024, 0.848, 0.749, 1.208, **1.042**. Logs −0.030459, −0.233194, 0.169743, 0.023717,
−0.164875, −0.289016, 0.188967, 0.041140; sum −0.293977; mean −0.0367471; Σ squared deviations
0.2219945; variance (n−1 = 7) 0.0317135 → **SD = 0.1781 per week** (0.1893 last run).
Trend uncertainty from the ten ensemble g values of §4d: **SD = 0.0763 per week** (0.1240 last run).
Mechanical combination at horizon h = √(0.1781² + (h × 0.0763)²) = **0.194, 0.235, 0.290, 0.354**.

**Delivered spreads: σ = 0.185, 0.25, 0.315, 0.38** at +1…+4 — slightly *below* the mechanical value
at +1 and slightly *above* it at +2…+4. Below at +1 because the 8-day bridge is short, the ensemble
is tight and three of its days (11–13 Oct) have already happened; above at +2…+4 because the
mechanical combination treats the trend as a random walk in the growth rate and ignores three live
regime risks that are not in the historical ratio series: **Ituri's reporting completeness failures
on 8 and 10 October**, **North Kivu bed saturation**, and the possibility of a retrospective
reconciliation dump (the 22 July dump was 272 cases, 10.7 % of the then-cumulative). The
rolling-origin evaluation preprint's finding that **21 days is the longest routine horizon
supportable** is the explicit reason I do not narrow +3/+4 as far as the mechanical figure.

A one-week 50 % interval at +1 is ×e^(±0.6745 × 0.185) = ×0.883 to ×1.133 and a 90 % interval
×e^(±1.645 × 0.185) = ×0.738 to ×1.356; on a +1 median of 505 that is **446–572 (50 %)** and
**373–685 (90 %)**.

| Path | +1 increment | implied four-week weekly g | death:case | Scenario |
|---|---|---|---|---|
| **P05** | 373 | 0.847 | 0.454 → 0.444 | Ituri's measured −15 %/day is the truth and generalises; North Kivu's growth was entirely denominator and reverses as testing plateaus; the improving contact follow-up (73 → 80 %) and falling community-death share compound; zones keep crossing 42 days case-free (18 of 64 already) |
| **P25** | 446 | 0.915 | 0.474 → 0.473 | The medium-window estimators (#9 0.950, #4 0.955, #10 0.918, #6 0.910) are the trend: a steady ~8 %/week decline resumes once the testing ramp stops flattering the count |
| **P50** | 505 | ~0.991 | 0.489 → 0.495 | The reported curve plateaus near 425–440/week: Ituri eases at ~6 %/week, North Kivu grows then stalls below its own September maximum, the mix shifts toward North Kivu |
| **P75** | 572 | 1.054 | 0.505 → 0.517 | The short-window and structural estimators (#2 1.116, #1 1.052, #7 1.048, #5 1.025, #8 1.019) are closer to right: North Kivu's Lubero/Beni/Butembo expansion keeps running, Ituri's IPC-kit stockouts and burial refusals bite, and deaths follow the community-confirmation channel |
| **P95** | 685 | 1.159 | 0.527 → 0.552 | Renewed growth in reported terms: Ituri's reporting gaps on 8 and 10 October were suppressing the count and it rebounds; the North Kivu testing ramp keeps finding chains; the Bunia/Biakato resistance incidents spread; **plus a possible retrospective reconciliation** (every documented revision in this series has been upward) |

**Case increments and cumulatives (19 quantiles).** Increment = 505/441/436/425 × e^(σ_h z) with
z = −1.6449, −1.2816, −1.0364, −0.8416, −0.6745, −0.5244, −0.3853, −0.2533, −0.1257, 0, +0.1257,
+0.2533, +0.3853, +0.5244, +0.6745, +0.8416, +1.0364, +1.2816, +1.6449.

| | +1 | +2 | +3 | +4 | cum +1 | cum +2 | cum +3 | cum +4 |
|---|---|---|---|---|---|---|---|---|
| lo90 (P05) | 373 | 292 | 260 | 227 | 9,351 | 9,643 | 9,903 | 10,130 |
| lo80 (P10) | 398 | 320 | 291 | 261 | 9,376 | 9,696 | 9,987 | 10,248 |
| lo70 (P15) | 417 | 340 | 315 | 287 | 9,395 | 9,735 | 10,050 | 10,337 |
| lo60 (P20) | 432 | 357 | 334 | 309 | 9,410 | 9,767 | 10,101 | 10,410 |
| lo50 (P25) | 446 | 373 | 353 | 329 | 9,424 | 9,797 | 10,150 | 10,479 |
| lo40 (P30) | 458 | 387 | 370 | 348 | 9,436 | 9,823 | 10,193 | 10,541 |
| lo30 (P35) | 470 | 401 | 386 | 367 | 9,448 | 9,849 | 10,235 | 10,602 |
| lo20 (P40) | 482 | 414 | 403 | 386 | 9,460 | 9,874 | 10,277 | 10,663 |
| lo10 (P45) | 493 | 427 | 419 | 405 | 9,471 | 9,898 | 10,317 | 10,722 |
| **median** | **505** | **441** | **436** | **425** | **9,483** | **9,924** | **10,360** | **10,785** |
| hi10 (P55) | 517 | 455 | 454 | 446 | 9,495 | 9,950 | 10,404 | 10,850 |
| hi20 (P60) | 529 | 470 | 472 | 468 | 9,507 | 9,977 | 10,449 | 10,917 |
| hi30 (P65) | 542 | 486 | 492 | 492 | 9,520 | 10,006 | 10,498 | 10,990 |
| hi40 (P70) | 556 | 503 | 514 | 519 | 9,534 | 10,037 | 10,551 | 11,070 |
| hi50 (P75) | 572 | 522 | 539 | 549 | 9,550 | 10,072 | 10,611 | 11,160 |
| hi60 (P80) | 590 | 544 | 568 | 585 | 9,568 | 10,112 | 10,680 | 11,265 |
| hi70 (P85) | 612 | 571 | 604 | 630 | 9,590 | 10,161 | 10,765 | 11,395 |
| hi80 (P90) | 640 | 608 | 653 | 692 | 9,618 | 10,226 | 10,879 | 11,571 |
| hi90 (P95) | 685 | 665 | 732 | 794 | 9,663 | 10,328 | 11,060 | 11,854 |

Worked examples: P05 at +1 = 505 × e^(0.185 × −1.6449) = 505 × e^(−0.304307) = 505 × 0.737634 =
372.5 → **373**. P95 at +4 = 425 × e^(0.38 × 1.6449) = 425 × e^(0.625062) = 425 × 1.868351 = 794.0 →
**794**. P75 at +3 = 436 × e^(0.315 × 0.6745) = 436 × e^(0.212468) = 436 × 1.236724 = 539.2 →
**539**.

**Death increments and cumulatives (19 quantiles)**, each = the matching case path × its ratio path:

| | ratio (+1…+4) | +1 | +2 | +3 | +4 | cum +1 | cum +2 | cum +3 | cum +4 |
|---|---|---|---|---|---|---|---|---|---|
| lo90 (P05) | .4541 .4507 .4474 .4441 | 169 | 132 | 116 | 101 | 4,505 | 4,637 | 4,753 | 4,854 |
| lo80 (P10) | .4616 .4593 .4571 .4549 | 184 | 147 | 133 | 119 | 4,520 | 4,667 | 4,800 | 4,919 |
| lo70 (P15) | .4667 .4652 .4638 .4623 | 195 | 158 | 146 | 133 | 4,531 | 4,689 | 4,835 | 4,968 |
| lo60 (P20) | .4708 .4700 .4691 .4683 | 203 | 168 | 157 | 145 | 4,539 | 4,707 | 4,864 | 5,009 |
| lo50 (P25) | .4744 .4741 .4738 .4734 | 212 | 177 | 167 | 156 | 4,548 | 4,725 | 4,892 | 5,048 |
| lo40 (P30) | .4776 .4778 .4780 .4782 | 219 | 185 | 177 | 166 | 4,555 | 4,740 | 4,917 | 5,083 |
| lo30 (P35) | .4806 .4813 .4819 .4826 | 226 | 193 | 186 | 177 | 4,562 | 4,755 | 4,941 | 5,118 |
| lo20 (P40) | .4835 .4846 .4857 .4868 | 233 | 201 | 196 | 188 | 4,569 | 4,770 | 4,966 | 5,154 |
| lo10 (P45) | .4862 .4878 .4894 .4911 | 240 | 208 | 205 | 199 | 4,576 | 4,784 | 4,989 | 5,188 |
| **median** | **.4890 .4910 .4930 .4950** | **247** | **217** | **215** | **210** | **4,583** | **4,800** | **5,015** | **5,225** |
| hi10 (P55) | .4918 .4942 .4967 .4991 | 254 | 225 | 225 | 223 | 4,590 | 4,815 | 5,040 | 5,263 |
| hi20 (P60) | .4946 .4975 .5004 .5033 | 262 | 234 | 236 | 236 | 4,598 | 4,832 | 5,068 | 5,304 |
| hi30 (P65) | .4976 .5009 .5043 .5077 | 270 | 243 | 248 | 250 | 4,606 | 4,849 | 5,097 | 5,347 |
| hi40 (P70) | .5007 .5046 .5085 .5124 | 278 | 254 | 261 | 266 | 4,614 | 4,868 | 5,129 | 5,395 |
| hi50 (P75) | .5041 .5085 .5130 .5175 | 288 | 265 | 277 | 284 | 4,624 | 4,889 | 5,166 | 5,450 |
| hi60 (P80) | .5079 .5130 .5181 .5233 | 300 | 279 | 294 | 306 | 4,636 | 4,915 | 5,209 | 5,515 |
| hi70 (P85) | .5123 .5182 .5241 .5300 | 314 | 296 | 317 | 334 | 4,650 | 4,946 | 5,263 | 5,597 |
| hi80 (P90) | .5180 .5248 .5317 .5387 | 332 | 319 | 347 | 373 | 4,668 | 4,987 | 5,334 | 5,707 |
| hi90 (P95) | .5266 .5348 .5432 .5518 | 361 | 356 | 398 | 438 | 4,697 | 5,053 | 5,451 | 5,889 |

The ratio band runs **0.444 to 0.552** at +4. Its top sits just below this outbreak's observed weekly
maximum (0.5615, week to 14 August) and its bottom just below the observed minimum (0.4465, week to
3 October) — so the death band is anchored to the series' own realised range rather than to an
external CFR prior. The empirical week-on-week log-SD of the ratio, computed from the five
Saturday-week ratios 0.5034, 0.4746, 0.5114, 0.4465, 0.5115 (logs −0.686370, −0.745271, −0.670603,
−0.806306, −0.670407; mean −0.715791; Σ squared deviations 0.014030; variance (n−1 = 4) 0.0035075),
is **0.0592**. The band uses 0.045 at +1 rising to 0.066 at +4 — tighter than the raw ratio volatility
at +1 because part of that volatility is already carried by the case band, and widening with horizon
because the provincial mix and the community-death share are themselves uncertain.

**How the width changes across horizons, and why.** On the **weekly-new increment** the 90 % width as
a share of the median runs 312/505 = **61.8 %**, 373/441 = **84.6 %**, 472/436 = **108.3 %**,
567/425 = **133.4 %** — against last run's 67.0 / 104.8 / 145.4 / 190.5 %, i.e. materially narrower at
every horizon and most at +3/+4. Three measured reasons: ensemble dispersion fell
**0.1240 → 0.0763** (the estimators no longer disagree about direction); realised weekly volatility
fell **0.1893 → 0.1781**; and **independent third-party corroboration returned** (WHO report 21
reproduces the week ending 4 October to the unit; the medRxiv v2 preprint reproduces the 6 October
cumulative). Width still grows ~2.2× from +1 to +4, driven by trend uncertainty compounding with the
square of the horizon.
On the **cumulative**, the 90 % width is 312 → 685 → 1,157 → **1,724**, i.e. 1,724/10,785 = **16.0 %**
at +4 against last run's 23.6 %. On deaths the cumulative 90 % width is 192 → 416 → 698 → **1,035**
(19.8 % of the +4 median).

**Asymmetry.** At +4, cases: median 10,785, lo90 10,130 (−655), hi90 11,854 (+1,069) — a **1.6:1
upside skew** on the cumulative, arising purely from the lognormal in levels plus the fact that a
cumulative series cannot fall. As last run, **no separate one-sided add-on is applied**.

**Implied cumulative crude CFR at +4 by path:** 4854/10130 = **47.92 %**; 5048/10479 = **48.17 %**;
5225/10785 = **48.45 %**; 5450/11160 = **48.84 %**; 5889/11854 = **49.68 %**. All within ±1.4 points
of the observed crude **48.295 %** and far below the resolved-case **64.79 %**.
**Increment** CFRs over the four weeks: 518/1,152 = **45.0 %** (P05), 712/1,501 = **47.4 %** (P25),
889/1,807 = **49.2 %** (P50), 1,114/2,182 = **51.1 %** (P75), 1,553/2,876 = **54.0 %** (P95). P05–P50
sit inside the in-repo historical BDBV **25–51 %** band; P75 is at its edge; P95 sits above it but
**inside this outbreak's own observed weekly range** (0.4465–0.5615), which is the more binding
comparator.

## 5. What changed from the prior run, and why

1. **The rebound crested and the discriminating diagnostic flipped back.** Last week both major
   provinces showed rising positivity on shrinking denominators; this week the nation shows **falling
   positivity (16.84 % → 15.37 %) on a growing denominator (371 → 403 samples/day)** with a flat case
   count. Central four-week geometric g moves **1.000 → 0.991** and, more importantly, the *shape*
   moves from "crest at +2 then ease" to "flat then fade".
2. **The 7-day rolling total peaked at 504 on 6 October** and has fallen four days to 434. On the
   common horizon date of **18 October** the case median moves **9,540 → 9,483** and the death median
   **4,619 → 4,583** — a small downward revision, well inside last run's interval.
3. **North Kivu is re-read as mostly a denominator effect.** NK samples/day **+27.2 %** with
   positivity **down** 15.56 % → 14.63 %. Its weekly factor in the median falls **1.17 → 1.09**.
4. **Ituri is now falling on both legs** (samples/day −9.9 % *and* positivity 18.17 % → 17.06 %), with
   bed occupancy down to 30.6–35.5 % and 336 patients against 378. Its weekly factor moves
   **0.99 → 0.92**, still damped from its measured 0.855.
5. **Detection improved modestly**: community share of confirmed deaths **70.4 % → 64.4 %**; contact
   follow-up **73.1 % → 80.0 %**. Offsetting this, **Ituri's alert/contact reporting failed on 8 and
   10 October**, the IPC-kit stockout ran unbroken 7–10 October, and 21–32 % of post-mortem sampling
   attempts were refused.
6. **The death ratio path was lowered and flattened**, from 0.490 → 0.497 to **0.489 → 0.495**,
   because the community-death share fell and because the NK-vs-Ituri reported-fatality contrast is
   now OR 1.46 with a credible lower limit of 0.99 and is explicitly attributed to ascertainment.
7. **Intervals narrowed materially** (σ 0.20/0.305/0.41/0.515 → **0.185/0.25/0.315/0.38**) on measured
   grounds: ensemble dispersion 0.1240 → **0.0763**, realised weekly log-SD 0.1893 → **0.1781**, and
   the return of two independent third-party reproductions of the series.
8. **Three data pathologies were resolved rather than interpolated**: the missing 3 October row
   (recovered as 102 / 34 from SitRep N°143), the blank 10-07 and 10-08 cells (recovered as
   8,787/4,242 and 8,845/4,275 from SitReps N°146 and N°147), and the parser's "4"/"2" values
   (identified in the metadata as a parse failure, superseded by GitHub or by the narrative).

## 6. Assumptions and where the data were too thin

1. **Reported ≠ true.** Africa CDC puts the true epidemic at ~3× reported and the IHR Emergency
   Committee at 3–4×; Africa CDC's own count is that only **23 % of expected contacts** have ever been
   traced. §4c argues the detection gap *narrowed* slightly in the anchor week. This forecasts the
   *reported confirmed* series only, and says nothing about curve-shape change in true incidence,
   spillover, or under-ascertainment.
2. **The anchor is the processed CSV's own last row**, sourced from the INSP sitrep fallback and
   corroborated to the unit by the `spread_summary.json` quotation of SitRep N°149. No PDF in this
   repo has `downloaded_report: true`, so every INSP value here is a parse or a narrative quotation,
   not a read of the source document.
3. **3 October is reconstructed, not reported.** 102 cases and 34 deaths are *implied* by SitRep
   N°143's "59 new ... taking the cumulative to 8,603 / 4,148". No sitrep for that reporting day
   exists in the repo. The implied value is arithmetically forced, but its *interpretation* (a real
   day vs a catch-up) is not, which is why it is trimmed from the level and retained in the sums.
4. **10-07 and 10-08 are supplied by the narrative, not the CSV.** Both are quoted cumulative totals
   from SitReps N°146 and N°147 and both close the daily chain exactly; no value is interpolated.
5. **No provincial death decomposition was possible for 4–10 October** (§4g), so the mix effect on
   the death ratio rests on cumulative provincial CFRs plus a single published odds ratio whose lower
   credible limit is 0.99. This is weaker evidence than last run had, and the ratio drift is set
   correspondingly small.
6. **Laboratory windows are six days for the comparison period against seven for the new period**, so
   every positivity comparison in §4c is made on a per-day basis, and the implied weekly factors in
   §4b use the 7.5-day separation of the window midpoints.
7. **CFR mechanism.** Deaths are modelled off same-window cases at 0.489–0.495, not off a lagged
   infection-fatality logic, because 64.4 % of confirmed deaths here are post-mortem community
   confirmations for which death and case confirmation coincide.
8. **Vaccine and therapeutics are in the lower intervals, not the median.** 8,497 persons vaccinated
   nationally as of 4 October, overwhelmingly frontline workers outside the epicentre; **vaccination
   suspended in Ituri pending ERVEBO supply as of 10 October**; Bas-Uélé's stock exhausted from
   8 October at 11.4 % of target; in-repo evidence on Ervebo cross-protection against Bundibugyo is
   animal-challenge and binding-antibody evidence only, with efficacy against BVD in humans stated as
   unknown; BDBV-specific candidates are Phase I. The Tshopo experimental-treatment cohort is 439
   persons (40 confirmed cases). All contribute to P05–P20 at +3/+4 only.
9. **Mobility used qualitatively only.** The mirror is unchanged since 2026-07-27 for an eleventh week.
   No mobility number enters a DRC-only count forecast.
10. **Too thin for a defensible separate forecast:** province-level series as standalone forecasts
    (Bas-Uélé 3 cases and Tshopo 10 in the base week); the suspected series
    (`national_cumulative_suspected_deaths` stops 2026-07-11, `national_cumulative_suspected_cases`
    2026-08-04); any spatial metapopulation forecast, for the mobility reasons above; and **11, 12
    and 13 October**, which are in the past but have no reported value anywhere in this repository
    and are therefore forecast rather than observed. The province decomposition in §4b/§4f informs
    the national median; it is not published as separate rows.
11. **Uganda, France, Germany and Kenya are not forecast here.** Uganda is `ended`; France, Germany
    and Kenya are single exported/medevac records with no in-country chain. Cross-border risk belongs
    to the spillover forecast.

## 7. Self-check

* **Ordering** `lo90 ≤ lo80 ≤ … ≤ lo10 ≤ median ≤ hi10 ≤ … ≤ hi90` holds on all 16 rows (each row is
  monotone in the single latent draw z by construction, and was verified value by value against the
  tables in §4h); all values are **non-negative integers**.
* **`new` covers the bridging interval at +1 (8 days, 11–18 Oct) and 7 days at +2…+4** (19–25 Oct,
  26 Oct – 1 Nov, 2–8 Nov); `days_from_anchor` = **8 / 15 / 22 / 29** from 2026-10-10.
* **Cumulative ≥ anchor everywhere** (minimum 9,351 ≥ 8,978 cases and 4,505 ≥ 4,336 deaths) and
  **non-decreasing across horizons** at every quantile (e.g. lo90 cases 9,351 → 9,643 → 9,903 →
  10,130; hi90 deaths 4,697 → 5,053 → 5,451 → 5,889).
* **`+1` cumulative = anchor + `+1` new at every quantile.** Worked: 8978+373 = 9351;
  8978+446 = 9424; 8978+505 = 9483; 8978+572 = 9550; 8978+685 = 9663; 4336+169 = 4505;
  4336+212 = 4548; 4336+247 = 4583; 4336+288 = 4624; 4336+361 = 4697. And
  `cumulative = anchor + Σ new` holds at every quantile at every horizon: e.g. median cases
  8978+505 = 9483, +441 = 9924, +436 = 10360, +425 = 10785; hi90 cases 8978+685 = 9663, +665 = 10328,
  +732 = 11060, +794 = 11854; lo90 deaths 4336+169 = 4505, +132 = 4637, +116 = 4753, +101 = 4854;
  median deaths 4336+247 = 4583, +217 = 4800, +215 = 5015, +210 = 5225; hi50 deaths 4336+288 = 4624,
  +265 = 4889, +277 = 5166, +284 = 5450.
* **Interval widths increase with horizon.** Cases cumulative 90 % width **312 → 685 → 1,157 →
  1,724**; 50 % width **126 → 275 → 461 → 681**. Cases *new* 90 %: 312 → 373 → 472 → 567; 50 %:
  126 → 149 → 186 → 220. Deaths cumulative 90 %: **192 → 416 → 698 → 1,035**; 50 %: 76 → 164 → 274 →
  402. Deaths *new* 90 %: 192 → 224 → 282 → 337; 50 %: 76 → 88 → 110 → 128.
* **16 rows** (2 metrics × 2 types × 4 horizons), `country` = DRC on every row; header matches the
  required schema exactly:
  `forecast_date,anchor_date,days_from_anchor,country,metric,type,horizon,horizon_date,lo90,lo80,lo70,lo60,lo50,lo40,lo30,lo20,lo10,median,hi10,hi20,hi30,hi40,hi50,hi60,hi70,hi80,hi90`.
* **Benchmarks.** Implied Rt (US CDC average interval between cases 10–16 d, mid-point 13 d): P05
  ≈ 0.73, P25 ≈ 0.86, **P50 1.01 in the first week then 0.98**, P75 ≈ 1.07, P95 ≈ 1.32 — the centre
  straddling 1 as a just-crested curve requires, the bottom inside the 2007 Uganda BDBV
  post-intervention credible interval (0.17–1.15), the top below the 2007 pre-control Rt of 1.55 and
  far below the US CDC R0 of 2.51. Implied cumulative crude CFR at +4: 47.92 / 48.17 / 48.45 / 48.84 /
  49.68 % against the observed 48.295 %. Both tails are reachable within the observed national
  laboratory throughput of ~403 samples/day (P95 ≈ 28 % positivity, P05 ≈ 8 %).
* Every figure above traces to one of the files listed in §1; the daily chain, the provincial splits,
  the community/intra-CTE death splits and the laboratory positives are each reconciled to the unit in
  §1a; no current-outbreak figure is carried from memory or from outside this repository. All
  arithmetic in this file was done by hand; no code was run.
