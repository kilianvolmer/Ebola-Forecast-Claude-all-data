# Four-week reported-numbers forecast — 2026 Bundibugyo (BDBV) outbreak, DR Congo

**forecast_date:** 2026-10-27 (pipeline runtime contract)
**Information cutoff:** 2026-10-27T00:00:00Z — everything committed in this repository at that time
**Output:** `/home/user/Ebola-Forecast-Claude-all-data/forecasts/numbers/2026-10-27.csv` (16 rows, DRC only)
**Prior (not copied; scored in §2):** `reasoning/2026-10-20_numbers-forecast.md` and
`forecasts/numbers/2026-10-20.csv`. No `prior_forecasts/` mount this run.

**Headline — the case curve is still flat; the *death* curve has stepped up.** Reported confirmed
cases are running at **68.7/day** over the six days 19–24 October against **69.4/day** over
12–18 October and **66.1/day** over 5–11 October: a fourth consecutive flat period. But confirmed
deaths moved from **31.6/day** to **39.8/day**, a level shift sustained across all six days
(44, 41, 40, 30, 46, 38), lifting the same-window death:case ratio from **0.455** to **0.580** and
the crude cumulative CFR from **48.18 %** to **48.59 %**. Underneath the flat case line the testing
ramp accelerated again (**450 → 510.5 samples/day**) while positivity fell hard
(**15.41 % → 13.78 %**), so on a constant denominator reported incidence fell ~11 % in the week.
I therefore keep a **flat case median at +1 with a gentle fade after** (four-week geometric
**≈ 0.983/week**) and **raise the death-ratio path sharply, from last run's 0.470 → 0.473 to
0.530 → 0.515**. Intervals widen slightly at every horizon (σ **0.180 / 0.245 / 0.300 / 0.350**
against last run's 0.175 / 0.235 / 0.285 / 0.335) because ensemble dispersion rose
(SD 0.0373 → **0.0481**), the +1 window is an **8-day bridge**, and three new field-capacity shocks
(open-ended responder strikes suspending surveillance in Ituri zones, the MSF Elikya CTE closing
31 October, a nurse killed and health workers attacked) sit inside the window.

**Basis:** reported **laboratory-confirmed** cases and **confirmed** deaths only
(`national_cumulative_confirmed_cases`, `national_cumulative_confirmed_deaths`). Suspected/probable
excluded: `national_cumulative_suspected_deaths` still stops at **2026-07-11** and
`national_cumulative_suspected_cases` at **2026-08-04** (`DRC_numerical_data_daily_metadata.json`),
so no suspected-series forecast is defensible.

**Scope.** This forecasts reported *counts* for DRC only. It is **not** a forecast of curve-shape
change, of spillover, or of under-ascertainment.

---

## 1. Sources actually read this run

| File | What I took from it |
|---|---|
| `data/processed/DRC_numerical_data_daily.csv` | DRC daily cumulative confirmed cases / deaths / recoveries / in-isolation, now to **2026-10-24**. New rows since last run: 10-19 **9637/4646/2574**, 10-20 **9704/4687/2595**, 10-21 **9765/4727/2618**, 10-22 **9816/4757/2635**, 10-23 **9876/4803/2646**, 10-24 **9964/4841/2670**. The **10-07 and 10-08 case/death cells remain blank**; no negative daily steps anywhere |
| `data/processed/DRC_numerical_data_daily_metadata.json` | Provenance (INSP sitreps via the INRB-UMIE/BDBV2026-Data GitHub CSVs). GitHub CSV `latest_date` **2026-10-21**, `latest_value` **9765 / 4727 / 2618 / 1091 in isolation**. `insp_fallback` **2026-10-24** = SitRep **N°163**, values **9964 / 4841 / 2670 / 1008**, `downloaded_report: false`. `insp_gap_fallbacks` also supply **10-20** (N°159, 9704/4687), **10-22** (N°161, 9816/4757) and **10-23** (N°162, 9876/4803). Suspected series still frozen at 2026-08-04 / 2026-07-11 |
| `data/spread-summaries/spread_summary.json` | Day-by-day INSP narrative to **2026-10-24** (`last_confirmed_case_date 2026-10-24`, `status: "active"`). SitReps **N°158–N°163** quoted with daily new cases, provincial splits and community / intra-CTE death splits (§1a). Provincial cumulatives at 24 October: **Ituri 7,179 / 3,355 (CFR 46.7 %), 72.0 % of national cases, 28 of 36 zones**; **North Kivu 2,251 / 1,262 (CFR 56.1 %), 17 of 34 zones**; **Haut-Uélé 436 / 190 (43.6 %)**; one further province 77 / 27 (35.1 %, 7 of 23 zones). Also used for the 7 and 8 October reconstructions (N°146: 59 new; N°147: 58 new) |
| `data/npi-summaries/npi_summary.json` | **National and provincial samples analysed with positives, every day 19–24 October** — the discriminating series (§4c): 19 Oct **514/85 (16.5 %)**, 20 Oct **462/67 (14.5 %)**, 21 Oct **580/71 (12.3 %)**, 22 Oct **545/51 (9.4 %)**, 23 Oct **450/60 (13.3 %)**, 24 Oct **512/88 (17.2 %)**, with the Ituri / North Kivu / Haut-Uélé / Tshopo / Bas-Uélé split on every day and, on 19–20 October, the living-vs-post-mortem split of the positives |
| `data/context-summaries/context_summary.json` | Contact follow-up **84.8 % on 21 Oct (28,615/33,736)**, **89.1 % on 22 Oct**, **88.4 % on 23 Oct (32,023/36,218)**, **87.1 % on 24 Oct (32,697/37,552, lowest North Kivu 82.4 %)** — up from ~80 % the previous week but still below the 95 % threshold, on a *growing* contact list. Bed occupancy: **Ituri 499 patients / 48 % (21 Oct, 178 confirmed + 321 suspected, 57 critically ill) and 49.2 % (22 Oct, 64 critically ill) → 397 / 38 % (23 Oct) → 422 / 40 % (24 Oct)**; **North Kivu 80.7 % → 82.7 % → 82.9 % (340/410 beds, suspect beds 91.7 %) → 84.9 % (348/410, suspect beds 97.9 % saturated)**. Ituri safe-burial/post-mortem sampling failing: **20 of 70 bodies (28.6 %) unswabbed on 21 Oct; 22 of 78 alerts (28.2 %) unperformed on 24 Oct**, attributed to resistance at Bambu, Mangala, Fataki. Screening refusals surging at Ituri crossings (**30 % at Mongbwalu 23 Oct; 39 % at Nzebi 24 Oct**). Health-worker infection continuing (Katwa HGR 21 Oct; a Meteo CTE nurse in Tshopo confirmed 23 Oct) |
| `data/pharma-summaries/pharma_summary.json` | Vaccination scaling but still frontline-targeted: **Ituri cumulative 1,613 vaccinated** (from 1,120 on 15 Oct), **North Kivu/Beni 192 (17 Oct) → 322 (18) → 472 (19) → 600 (20–21 Oct) of a 7,105 Beni sub-target (8.4 %)**, **Haut-Uélé 589 at a standstill**, **Bas-Uélé 1,660 of 13,202 (12.6 %)**. Partners, EBO-PEP and Oracle trials continuing; TUMAINI trials launched 23 October. Case-management context: Ituri **151 admissions vs 104 exits (21 Oct)**, 102 vs 102 (22 Oct), 93 vs 99 (23 Oct), 88 vs 76 (24 Oct); **blood insufficient in Ituri every day 21–24 October**; free-care subsidy deficit in Haut-Uélé's 7 most affected zones; only **472 of 717 cured patients (65.8 %) followed up** |
| `data/web_research/{other_findings,effectiveness,acceptance,flexible}_summary.json` | **Refreshed this run** (`date_accessed` 2026-10-27; newest `date_published` 2026-10-26). Used: (a) **two independent reproductions of the series** — Reuters via ThePrint (26 Oct) giving INSP's Friday figure of **9,964 confirmed cases and ~48.6 % fatality across eight provinces** = CSV 10-24 ✓; Radio Moto (26 Oct, citing the Ministry with WHO) **9,816 / 4,757 / 2,635** = CSV 10-22 on all three fields ✓. (b) **Responder-pay strikes suspending surveillance in Ituri**: an open-ended "grève sèche" at Nia-Nia (Mambasa) from 22–23 October suspending *all* activities in the zone including epidemiological surveillance, CREC and IPC, after arrears for August–October; a parallel 48-hour ultimatum from Rwampara (Bunia) field providers after 77 days without bonuses. (c) **MSF announced closure of its ~100-bed Elikya ETC in Bunia on 31 October** (it had treated 572 confirmed cases and no longer admits). (d) **Attacks**: youths with machetes and batons attacked two community health workers at Bafwasende (Tshopo) on 23 October; a nurse was killed; the UN condemned the killing. (e) **North Kivu's 13 anti-Ebola measures of 19 October** — bans on concerts, gatherings, sports competitions, political demonstrations and nightlife, plus a four-passengers-per-vehicle transport rule that pushed Butembo–Beni fares from 20,000 to 30,000 CDF. (f) Health-facility closures after staff infection (Ania in Aru, ~15 cases; Kitsombiro and Kasingiri in Alimbongo). (g) **72 of 97 implementing structures still barred** from field work pending financial accreditation after >US$700 m of ~US$962 m was left unaccounted for. (h) Uganda imposed a **21-day quarantine on returnees from DRC** (25 Oct) and completed follow-up of 60 contacts of the Kenyan case with no onward transmission. Standing context retained: historical BDBV CFR range **25–51 %**; 2007 Uganda BDBV Rt **1.55 (1.02–2.36)** pre-control, **0.50 (0.17–1.15)** post; US CDC **R0 2.51** and **average interval between cases 10–16 days**; Africa CDC ~3× under-ascertainment (IHR EC 3–4×) |
| `data/processed/README_bdbv2026_mobility_data.md` + `data/raw/bdbv2026_mobility_data/manifest.json` | Manifest `checked_at` **2026-07-27T00:18:32Z**; snapshot unchanged for a thirteenth week. Used qualitatively only; **no mobility number enters a DRC-only count forecast** |

### 1a. Reconciling the sources

**(i) The daily chain closes for five of the six new days.** From SitReps N°158–N°163
(`spread_summary.json`), new confirmed cases by day were **85, 67, 71, 51, 60, 88** and the CSV's
daily differences are **85, 67, 61, 51, 60, 88**. Five of six match exactly. The sum of the CSV
differences is 85+67 = 152; +61 = 213; +51 = 264; +60 = 324; +88 = **412** = 9964 − 9552 ✓ exactly.

**(ii) The one disagreement is 21 October, and it is North Kivu.** SitRep N°160 reports 71 national
new cases (Ituri 40, Nord-Kivu 27, Haut-Uélé 4), and the laboratory tally for that day gives 71
positives (580 samples, 12.3 %, of which NK 27 of 278 = 9.7 %). But the **provincial cumulatives in
the same sitrep series move by only 17 in North Kivu** (2,146 on 20 Oct → 2,163 on 21 Oct → 2,183 on
22 Oct, the latter step matching N°161's stated 20 new cases), and Ituri moves by exactly 40
(7,040 → 7,080). Ituri 40 + NK 17 + Haut-Uélé 4 = **61**, which is the CSV difference.
**I use the CSV (61)** throughout, as the spec requires, and use NK = 17 in the provincial
decomposition so that it closes to the CSV. The disagreement is 10 cases, 2.4 % of the six-day total.
It is recorded here rather than forced away. (N°160's own gloss calling 27 "the province's highest
recent daily level" is inconsistent with its neighbours' 33 and 29, which is a further reason to
prefer the cumulative chain.)

**(iii) The death chain closes exactly.** Community deaths confirmed by post-mortem swab by day were
**29, 23, 23, 12, 31, 26 = 144**; intra-CTE confirmed deaths **15, 18, 17, 18, 15, 12 = 95**
(the 21 and 22 October intra-CTE figures are derived as CSV total minus the stated community count);
144 + 95 = **239** = 4841 − 4602 ✓. Daily deaths from the CSV: 44, 41, 40, 30, 46, 38 = 239 ✓.

**(iv) The provincial case splits close to the CSV.**
*19–24 Oct (6 d):* Ituri 43+37+40+27+28+44 = **219**; North Kivu 33+29+17+20+29+39 = **167**;
Haut-Uélé 6+0+4+4+2+5 = **21**; Tshopo 2+1+0+0+1+0 = **4**; Nord-Ubangi 1+0+0+0+0+0 = **1**.
219+167+21+4+1 = **412** ✓ = the CSV difference exactly.
*12–18 Oct (7 d, carried from last run and unchanged):* Ituri **266**, North Kivu **173**,
Haut-Uélé **32**, Tshopo **14**, Nord-Ubangi **2** = 487 (CSV 486; the known 11 October GitHub-vs-parser
unit conflict).

**(v) The provincial death chain checks out.** Ituri's cumulative confirmed deaths move
**3,217 (18 Oct) → 3,355 (24 Oct) = 138**; North Kivu's **1,176 (18 Oct, = 1,191 on 19 Oct minus that
day's 15) → 1,262 (24 Oct) = 86**. 138 + 86 = 224 of the national 239, leaving 15 for Haut-Uélé,
Tshopo and the smaller provinces. So **Ituri's own same-window death:case ratio was 138/219 = 0.630**
and North Kivu's 86/167 = 0.515 — the surge is primarily an Ituri phenomenon, not only a mix effect
(§4g).

**(vi) The 10-07 / 10-08 blanks are reconstructed from the repo, again.** SitRep N°146 records
**59** new confirmed cases on 7 October and N°147 **58** on 8 October, so cum(10-07) = 8728 + 59 =
**8,787** and cum(10-08) = **8,845**. These two values are used **only** inside the daily 7-day
rolling series of §4a (estimators #1 and #2). They touch neither the anchor nor any block sum used
for the level: every block boundary below (09-05, 09-12, 09-19, 09-26, 10-03, 10-10, 10-11, 10-17,
10-18, 10-24) is present in the CSV.

**(vii) Two independent third-party reproductions this run** (three last run): Reuters/ThePrint
26 October giving INSP's **9,964 / ~48.6 % CFR** = CSV 10-24 (4841/9964 = 48.585 % ✓), and Radio Moto
26 October giving **9,816 / 4,757 / 2,635** = CSV 10-22 on all three fields ✓.

**(viii) Contested material, and how it is treated.** Al Jazeera's "more than 9,800 cases and more
than 4,700 deaths", AFP's "passed 9,700 cases", and AP's "at least 4,000 deaths since May" are
undated rounded formulations and are **not** used. The North Kivu governor's "60 percent fatality
rate" claim of 19 October is logged in the repo as an unresolved discrepancy with no stated scope and
is **not** used — note, however, that North Kivu's *provincial* cumulative CFR is now 56.1 %, which
narrows the gap. Contact-tracing percentages remain irreconcilable (87–89 % of *listed* contacts vs
Africa CDC's 23 % of *expected*) and inform **width**, not direction.

## 2. Scoring the prior run (2026-10-20; its +1 horizon, 2026-10-25, is **not yet observable**)

The prior anchored at 2026-10-18 (**9,552 / 4,602**) and its +1 was Sunday **25 October**, a clean
7-day window (19–25 Oct). The repository carries data only to **24 October**, so **six of the seven
days are observed and 25 October is not**. This is a partial score.

Observed 19–24 Oct = **412 cases** (9964 − 9552) and **239 deaths** (4841 − 4602).

| Quantity (25 Oct, 7 d) | Prior median | lo50–hi50 | lo90–hi90 | Observed 6 of 7 d | Partial verdict |
|---|---|---|---|---|---|
| DRC cases new | 491 | 436–553 | 368–655 | **412** (6 d) | needs 79 on 25 Oct to hit the median; recent Sundays were 59, 88, 97 → realisation most likely **460–510 ⇒ ≈ P35–P60**. The case call looks **close to right** |
| DRC deaths new | 231 | 200–267 | 162–329 | **239** (6 d) | already **above** the 7-day median with a day in hand; adding a typical ~38 gives ~277 ⇒ between hi60 (277) and hi70 (288), **≈ P80**. The death call was **≈ 20 % too low** |

Worked percentile arithmetic for deaths: if 25 October delivers ~38, the week is 277;
277/231 = 1.19913, ln = 0.181596, divided by the prior's combined +1 death exponent 0.215 gives
**z = +0.845** → Φ ≈ **0.80**.

**Where the prior went right and wrong.**
* **The case level and rate were good.** Its r₀ was 484/week (69.1/day) and the realisation so far is
  68.7/day — a 0.6 % error. Its first-week factor of 1.0145 was ~1.5 % high; its four-week geometric
  0.995 remains defensible. This is the second consecutive run in which the *case* level call has
  held, after the 2026-10-13 run's 14 % miss on the level.
* **The death-ratio call was badly wrong, and in the direction I had just moved it.** The prior cut
  the ratio from 0.489 → 0.495 down to **0.470 → 0.473** on four arguments: a falling community-death
  share, a mix shift toward lower-CFR Ituri, improving resolved-case CFR, and a realised week of
  0.4547. The realised 19–24 October ratio is **0.5801**. Three of those four arguments turned out to
  be either flat or reversed: the community share is flat (61.1 % → 60.3 %), the mix moved back
  *toward* higher-CFR North Kivu (NK case share 35.6 % → 40.5 %), and **Ituri's own ratio surged to
  0.630** despite its low cumulative CFR. Only the resolved-case CFR held (64.35 % → 64.45 %).
* **The lesson is the same one the case series taught in October: do not extrapolate a single
  week's move in a noisy same-window ratio.** 0.4547 was the *bottom* of the realised range and I
  projected forward from it. This run I anchor the ratio on the 14- and 21-day pooled values
  (both ≈ 0.512) rather than on either the lowest (0.455) or the highest (0.580) single week.

**The thirteen-round record of the central weekly growth assumption for cases:**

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
| 2026-10-06 | 1.056 (first week) | 1.042 | ≈ right |
| 2026-10-13 | 1.0043 (first week) | 1.1415 | ≈ 12 % **low** |
| **2026-10-20** | **1.0145 (first week, on r₀ = 484)** | **≈ 0.989 on the per-day rate** | **≈ 2 % high — the best call in the series** |

**Four changes made as a result.**
1. **The death-ratio path is raised sharply**, from 0.470 → 0.473 to **0.530 → 0.515** (§4g), anchored
   on the 14-/21-day pooled 0.512 with a mix premium, not on either extreme single week.
2. **ρ, the extra death-ratio dispersion, is raised** from 0.040–0.061 to **0.055–0.076**, because the
   measured weekly log-SD of the ratio rose from 0.0546 to **0.0731** once the 0.5501 week entered.
3. **The case level is again taken from the recent observed rate, but from the 13-day mean rather
   than the last 7-day window**, because the 7-day window ending 24 October (509) is mechanically
   inflated by the 17 October reporting dip (40 cases) leaving it (§4e).
4. **σ is widened slightly at every horizon** (0.175/0.235/0.285/0.335 → **0.180/0.245/0.300/0.350**)
   on measured grounds — ensemble dispersion 0.0373 → **0.0481** — and on three new, named
   field-capacity shocks inside the window (§4h).

## 3. Frame

* **Day-of-week, re-verified from first principles.** 2024-01-01 was a Monday; 2024 is a leap year
  (366 mod 7 = 2) → 2025-01-01 Wednesday; 2025 = 365 d (mod 7 = 1) → **2026-01-01 Thursday**.
  Day-of-year of 2026-10-24 = 31+28+31+30+31+30+31+31+30+24 = **297**; (297−1) mod 7 = 296 mod 7 = 2;
  Thursday + 2 = **Saturday**, so the anchor is a Saturday. 2026-10-27 has doy 300; 299 mod 7 = 5 →
  **Tuesday** ✓ (forecast_date). Horizon Sundays: 2026-11-01 doy 305, 304 mod 7 = 3 → Sunday ✓;
  2026-11-08 doy 312, 311 mod 7 = 3 ✓; 2026-11-15 doy 319, 318 mod 7 = 3 ✓; 2026-11-22 doy 326,
  325 mod 7 = 3 ✓. Corroboration: WHO external situation reports carry data "as of" 13 and
  20 September and 4 October (doy 256, 263, 277 — remainder 3 each), all Sundays ✓.
* **Anchor.** `anchor_date` = **2026-10-24**, the latest date on or before the cutoff on which the
  DRC series reports cumulative confirmed cases or deaths (it is the CSV's last row and is complete
  for both metrics). `anchor` = **9,964 confirmed cases** and **4,841 confirmed deaths**. Supporting
  detail at that date: crude CFR 4841/9964 = **48.585 %**, printed by Reuters as "about 48.6 %" ✓;
  recoveries **2,670**; **1,008 patients in isolation**; eight affected provinces.
* **Horizons** (the first four Sundays strictly after 2026-10-27): **+1 = 2026-11-01,
  +2 = 2026-11-08, +3 = 2026-11-15, +4 = 2026-11-22**, with `days_from_anchor` = **8 / 15 / 22 / 29**.
* **Bridging interval.** The anchor is a Saturday, so **`new` at +1 spans 8 days (25 October –
  1 November inclusive)** — one day longer than a week. +2/+3/+4 each span exactly 7 days
  (2–8 Nov, 9–15 Nov, 16–22 Nov). Note that 25, 26 and 27 October have already occurred in real time
  but **no value for any of them exists anywhere in this repository**, so they are forecast like the
  rest. On the median path the series crosses **10,000 reported confirmed cases on 25 October**
  (9,964 + ~69).
* **Country.** DRC only. Uganda is `ended` (last confirmed case 2026-06-21); France, Germany, Kenya
  and Nigeria are exported/medevac records with no DRC in-country effect. Haut-Uélé, Tshopo,
  Bas-Uélé, Sud-Ubangi, Nord-Ubangi and South Kivu are DRC transmission settings with no independent
  series in the repo and sit inside the national total.

## 4. The arithmetic

### 4a. Weekly-new confirmed

**Sunday-to-Sunday 7-day differences** (through the last complete Sunday week), plus the partial
block since:

| 7 days ending | Cases | cases/day | Deaths | deaths/day | death:case |
|---|---|---|---|---|---|
| 2026-09-06 | 6686−6186 = **500** | 71.4 | 3226−3007 = **219** | 31.3 | 0.4380 |
| 2026-09-13 | 7258−6686 = **572** | 81.7 | 3510−3226 = **284** | 40.6 | 0.4965 |
| 2026-09-20 | 7733−7258 = **475** | 67.9 | 3732−3510 = **222** | 31.7 | 0.4674 |
| 2026-09-27 | 8116−7733 = **383** | 54.7 | 3924−3732 = **192** | 27.4 | 0.5013 |
| 2026-10-04 | 8603−8116 = **487** | 69.6 | 4148−3924 = **224** | 32.0 | 0.4600 |
| 2026-10-11 | 9066−8603 = **463** | 66.1 | 4381−4148 = **233** | 33.3 | 0.5032 |
| 2026-10-18 | 9552−9066 = **486** | 69.4 | 4602−4381 = **221** | 31.6 | 0.4547 |
| **19–24 Oct (6 d)** | 9964−9552 = **412** | **68.7** | 4841−4602 = **239** | **39.8** | **0.5801** |
| *7 d ending 2026-10-24* | 9964−9455 = *509* | *72.7* | 4841−4561 = *280* | *40.0* | *0.5501* |

**The 7-day rolling case total, day by day** (`cum(t) − cum(t−7)`), 4 October → 24 October
(10-07/10-08 supplied as in §1a(vi)):

487, 494, 504, 487, 469, 472, **434 (10 Oct)**, 463, 479, 484, 490, 503, 501, **477 (17 Oct)**, 486,
493, 492, 488, 468, 461, **509 (24 Oct)**.

**The 7-day rolling death total**, same period: 213, 224, 224, 223, 224, 233, 235, 222, 233, 232,
236, 236, 235, 221, 221, 236, 246, 249, 247, 267, **280 (24 Oct)**. **This is the clean signal of
the week:** the rolling death total was flat at 221–236 for three weeks and has risen monotonically
from 221 to 280 (+26.7 %) in six days, while the rolling case total moved from 486 to 509 (+4.7 %)
and is itself distorted by the 17 October dip leaving the window.

### 4b. Where the flat case line comes from — the structural decomposition

Block A = 12–18 Oct (7 d), block B = 19–24 Oct (6 d). Because the blocks differ in length I compare
**per-day** rates; their centres are 6.5 days apart, so a per-block ratio is raised to the power
7/6.5 = 1.0769 to put it on a weekly footing.

| Province | A (7 d) | A per day | **B (6 d)** | **B per day** | B/A per day | weekly ratio | share of B |
|---|---|---|---|---|---|---|---|
| **Ituri** | 266 | 38.00 | **219** | **36.50** | 0.9605 | **0.958** | **53.2 %** |
| **North Kivu** | 173 | 24.71 | **167** | **27.83** | 1.1262 | **1.137** | **40.5 %** |
| Haut-Uélé | 32 | 4.571 | **21** | 3.500 | 0.7657 | 0.750 | 5.1 % |
| Tshopo | 14 | 2.000 | **4** | 0.667 | 0.3335 | 0.307 | 1.0 % |
| Nord-Ubangi | 2 | 0.286 | **1** | 0.167 | 0.5839 | 0.560 | 0.2 % |
| **National** | **487** | **69.57** | **412** | **68.67** | **0.9871** | **0.986** | 100 % |

Worked: 36.50/38.00 = 0.960526, ln = −0.040278, ×1.0769 = −0.043375, e^ = **0.95755**;
27.833/24.714 = 1.126202, ln = 0.118846, ×1.0769 = 0.127986, e^ = **1.13654**.

**Read: the composition flipped sign again, for the fourth consecutive week.** Ituri was 0.855, then
1.086, now **0.958**; North Kivu was 1.182, then 0.951, now **1.137**. The two single-week provincial
ratios have now alternated in four consecutive rounds, which is the standing reason to damp them
hard. Two-week geometric means: Ituri √(1.086 × 0.958) = √1.040388 = **1.0200**; North Kivu
√(0.951 × 1.137) = √1.081287 = **1.0398**. **Both** of those are mildly above 1, which is why I do
not impose a decline at +1.

The small provinces reversed: Haut-Uélé 4.57 → 3.50/day and Tshopo 2.00 → 0.67/day, together now
6.1 % of the national flow against 9.4 % last week. Tshopo's collapse coincides with the Bafwasende
attack and the killing of a nurse there (23–25 October) and with the Kisangani medical-internship
suspension, i.e. it is at least partly a surveillance effect rather than an epidemiological one.

### 4c. Is the plateau real, or a reporting artifact? (the discriminating test)

**Laboratory denominators, read day by day from `npi_summary.json`.**

*National:*

| Window | Samples | Positives | Samples/day | Positivity |
|---|---|---|---|---|
| 27 Sep – 2 Oct (6 d) | 2,227 | 375 | 371.2 | **16.84 %** |
| 5 – 11 Oct (7 d) | 2,916 | 463 | 416.6 | **15.88 %** |
| 12 – 18 Oct (7 d) | 3,147 | 485 | 449.6 | **15.41 %** |
| **19 – 24 Oct (6 d)** | 514+462+580+545+450+512 = **3,063** | **422** | **510.5** | **13.78 %** |

Arithmetic: 514+462 = 976; +580 = 1,556; +545 = 2,101; +450 = 2,551; +512 = **3,063**;
3063/6 = **510.5**. Positives 85+67+71+51+60+88 = **422**; 422/3063 = **13.778 %**.
(The 422 lab positives against the CSV's 412 cases is the 21 October North Kivu discrepancy of §1a(ii).)

Decomposition of the national per-day ratio: 510.5/449.6 = **1.1354** (denominator) × 13.778/15.411 =
**0.8940** (positivity) = **1.0150**, against the lab-positive per-day ratio 70.33/69.29 = 1.015 ✓ and
the CSV per-day ratio **0.9871** (the 0.028 residual being the 21 October gap).
**On a constant denominator the reported count fell ~10.6 % in six days — the strongest decline
signal the series has produced.** Converted to a weekly rate: 0.8940^(7/6.5) = e^(−0.112064 × 1.0769)
= e^(−0.120680) = **0.8864**.

*Ituri:* samples 278+227+272+232+225+257 = **1,491** → **248.5/day** (from 208.4), positives **219**,
positivity **14.69 %** (from 18.23 %). So Ituri's reported fall of 3.9 %/day is a 19.2 % rise in
sampling against a 19.4 % relative fall in positivity.
*North Kivu:* samples 199+209+278+278+179+229 = **1,372** → **228.7/day** (from 187.6), positives
**177**, positivity **12.90 %** (from 13.18 %). So North Kivu's growth is 21.9 % more sampling on
near-flat positivity — i.e. **North Kivu's rise is genuine detection of a flat-to-rising epidemic**,
while **Ituri's flat-to-down count sits on sharply falling positivity**.

**Counter-evidence that stops me projecting a decline at +1.**
1. **Both major provinces have two-week geometric case ratios above 1** (Ituri 1.020, NK 1.040).
2. **The testing ramp has offset falling positivity for four consecutive weeks** (371 → 403/417 →
   450 → 510 samples/day against 16.84 → 15.88 → 15.41 → 13.78 %), and nothing in the repo says it
   is about to stop; the network's stated capacity is far above current volume.
3. **North Kivu's suspect beds are 97.9 % occupied** and overall occupancy is 84.9 % and rising —
   admission-based detection there is capped, which suppresses rather than inflates its count.
4. **The contact list is still growing** (33,736 → 36,218 → 37,552 under follow-up in four days).
5. **Nosocomial clusters keep seeding**: ~15 cases at the Ania centre in Aru, staff infections at
   Katwa and at a Tshopo CTE, two Alimbongo facilities closed.
6. **The thirteen-round record** shows that extrapolating the last window's direction is this
   forecaster's dominant failure mode, in both directions.

**Counter-evidence that stops me projecting renewed growth.**
1. **The positivity/denominator test**, nationally (−10.6 %) and in Ituri (−19.4 % relative), three
   weeks running and now much stronger.
2. **Contact follow-up improved materially**: ~80 % → **84.8 / 89.1 / 88.4 / 87.1 %** on 21–24 October,
   on a larger denominator, with Ituri at 87.0 % on 21 October against 76.3 % a week earlier.
3. **North Kivu's 13 measures of 19 October** (gatherings, concerts, sport, political demonstrations,
   nightlife banned; four passengers per vehicle). Any *transmission* effect arrives after roughly
   1.5–2 generation intervals (US CDC: average interval between cases 10–16 days), i.e. **3–14
   November**, which is +2/+3/+4 — this is the single clearest reason the median fades after +1.
4. **Vaccination is finally scaling in the epicentre**: Ituri 1,120 → **1,613**; Beni 192 → **600**
   in four days. Still frontline-targeted and ~8 % of the Beni sub-target, so it does **not** enter
   the median, but it supports the lower band at +3/+4.
5. **Recoveries continue**: 2,550 → **2,670** in six days (20.0/day).

**Two-sided risks that are not in the historical ratio series.** (a) The **open-ended responder-pay
strike at Nia-Nia (Mambasa)** from 22–23 October explicitly suspends epidemiological surveillance,
CREC and IPC in the zone, with a parallel ultimatum from Rwampara (Bunia); this removes reported
cases directly while worsening transmission. (b) **MSF closes the ~100-bed Elikya CTE in Bunia on
31 October**, inside the +1 window. (c) **Attacks** — a nurse killed and health workers assaulted at
Bafwasende on 23 October; 28 % of Ituri's safe-burial alerts unperformed because of resistance at
Bambu, Mangala and Fataki; 30–39 % of travellers refusing screening at two Ituri crossings.
(d) **72 of 97 implementing structures remain barred** from field operations. All four cut both ways
— lower reported counts now, higher transmission later — and all four are reasons for **width**
rather than for a median shift.

### 4d. Central growth — an ensemble of ten

All computed here, by hand, from in-repo data.

| # | Framing | g/week |
|---|---|---|
| 1 | Log-linear fit to the 7-day rolling total, **21 days** (4 – 24 Oct), slope +0.00054068/day | **1.004** |
| 2 | Log-linear fit to the 7-day rolling total, **14 days** (11 – 24 Oct), slope +0.00074439/day | **1.005** |
| 3 | Log-linear fit to the 7-day rolling total, **7 days** (18 – 24 Oct), slope −0.00162514/day | **0.989** |
| 4 | Log-linear fit to seven non-overlapping **Saturday-ending weeks** 596, 472, 395, 477, 434, 477, 509, slope −0.0127909/wk | **0.987** |
| 5 | Non-overlapping **14-day blocks**: 911 (27 Sep–10 Oct) → 986 (11–24 Oct), ratio 1.082328 over 2 wk | **1.040** |
| 6 | Last **7-day window ratio** 477 → 509 | **1.067** |
| 7 | **Per-day block ratio** B/A (§4b), 68.67/69.57 over 6.5 d, annualised to a week | **0.986** |
| 8 | **Structural**, provincial weekly ratios × current shares (§4b) | **1.012** |
| 9 | Non-overlapping **28-day blocks**: 2,026 (30 Aug–26 Sep) → 1,897 (27 Sep–24 Oct), ratio 0.936328 over 4 wk | **0.984** |
| 10 | **Constant-denominator proxy**: positivity ratio 13.778/15.411 = 0.894035 over 6.5 d | **0.886** |

Worked arithmetic for #1: n = 21, x = 0…20, x̄ = 10, Σ(x−x̄)² = 2 × 385 = **770**. Using the
symmetric form Σ(x−x̄)y = Σ_{k=1..10} k·(y₁₀₊ₖ − y₁₀₋ₖ) on the logs of the rolling totals listed in
§4a: terms 0.038505, 0.089810, 0.089346, 0.452620, 0.217645, 0.287256, 0.014350, −0.592856,
−0.622170, 0.441820; sum **+0.416326**; slope = 0.416326/770 = **+0.00054068**/day; ×7 = +0.0037848
→ g = **1.00379**.
Worked arithmetic for #2: n = 14, Σ(x−x̄)² = **227.5**; symmetric terms 0.009347, −0.024146,
−0.055278, −0.014315, −0.151272, −0.210628, +0.615641; sum **+0.169349**; slope = **+0.00074439**/day;
×7 = +0.005211 → g = **1.00522**.
Worked arithmetic for #3: n = 7, Σ(x−x̄)² = **28**; terms −0.050010, −0.134208, +0.138714; sum
**−0.045504**; slope = −0.00162514/day; ×7 = −0.011376 → g = **0.98869**.
Worked arithmetic for #4: the seven Saturday-ending 7-day blocks are 7200−6604 = **596**,
7672−7200 = **472**, 8067−7672 = **395**, 8544−8067 = **477**, 8978−8544 = **434**, 9455−8978 =
**477**, 9964−9455 = **509**. x̄ = 3, Σ(x−x̄)² = 28; symmetric terms +0.094168, +0.021070, −0.473382;
sum **−0.358144**; slope = −0.0127909/week → g = **0.98729**.
Worked arithmetic for #5: 9964 − 8978 = **986**; 8978 − 8067 = **911**; 986/911 = 1.082328;
√1.082328 = **1.04035**.
Worked arithmetic for #8: weights 219/412 = 0.531553, 167/412 = 0.405340, 21/412 = 0.050971,
4/412 = 0.009709, 1/412 = 0.002427; weighted sum 0.508983 + 0.460684 + 0.038241 + 0.002976 +
0.001360 = **1.01224**.
Worked arithmetic for #9: 9964 − 8067 = **1,897**; 8067 − 6041 = **2,026**; 1897/2026 = 0.936328;
ln = −0.065795; /4 = −0.016449 → e^ = **0.98369**.
Worked arithmetic for #10: 13.778/15.411 = 0.894035 over 6.5 d; ln = −0.112064; ×(7/6.5) = −0.120680
→ g = **0.88639**.

Sorted: 0.886, 0.984, 0.986, 0.987, **0.989, 1.004**, 1.005, 1.012, 1.040, 1.067.
**Median of the ten = 0.9965; geometric mean = 0.9953.** Dispersion of the logs: mean −0.0047274,
Σ squared deviations 0.0207805, variance (n−1 = 9) 0.0023090 → **SD = 0.0481 per week**, against
0.0373 last run and 0.0763 the run before. The rise is driven almost entirely by the two outliers,
#10 (0.886) and #6 (1.067), which between them contribute 87 % of the sum of squares. **The central
mass of the estimators again says flat; the disagreement is about whether the testing ramp or the
falling positivity wins.**

### 4e. The level, and the truncation question

Daily confirmations 19–24 October: 85, 67, 61, 51, 60, 88. No single day dominates; the spread
(51–88) is normal for this series. There is no evidence of right-truncation at the anchor:
24 October reported the **highest** count of its block (88, at 17.2 % positivity on 512 samples, the
second-largest sample day of the block).

Five readings of the current weekly level:
* last 6 observed days × 7/6 = 412 × 1.1667 = **480.7**
* last 13 days (12–24 Oct): 9964 − 9066 = 898 over 13 d = 69.08/day → **483.6**
* last 14 days (11–24 Oct): 986/2 = **493.0**
* last 7-day window (18–24 Oct) = **509**
* last three Sunday weeks (487, 463, 486) mean = **478.7**

I use **b₀ = 69.1 cases/day = 483.7/week**, which is the 13-day mean to three figures and 0.6 % above
the last six days. **I deliberately do not use the 509 of the 18–24 October window**: that window is
mechanically inflated because the 17 October reporting dip (40 cases, against a block mean of 69)
leaves it, exactly the mirror of the 3 October artifact that depressed the 10 October window and
caused the 2026-10-13 run's 14 % level error. Equally I do not trim to the 480.7 of the last six
days, because last run's correction (take the level from the data, not from an artifact-adjusted
figure) was validated.

### 4f. Central path for cases

Weekly factors applied to b₀ = 69.1/day, with block centres 21.5 Oct (base) → 28.5 Oct (+1) →
5 Nov (+2) → 12 Nov (+3) → 19 Nov (+4), i.e. ~7 days apart at each step:

| Block | window | days | weekly factor | daily rate | median new |
|---|---|---|---|---|---|
| base | 19–24 Oct | 6 | — | 68.67 observed / **69.10 used** | 412 observed |
| +1 | 25 Oct – 1 Nov | **8** | **1.000** | 69.10 | 69.10 × 8 = 552.8 → **553** |
| +2 | 2–8 Nov | 7 | **0.988** | 68.27 | 68.27 × 7 = 477.9 → **478** |
| +3 | 9–15 Nov | 7 | **0.978** | 66.77 | 66.77 × 7 = 467.4 → **467** |
| +4 | 16–22 Nov | 7 | **0.970** | 64.77 | 64.77 × 7 = 453.4 → **453** |

Four-week geometric factor: 1.000 × 0.988 × 0.978 × 0.970 = 0.935344; ln = −0.066837; /4 = −0.016709
→ **0.98343/week**, i.e. a fade of ~1.7 %/week, sitting between the ensemble geometric mean (0.995)
and the 28-day block estimator (0.984), and well above the constant-denominator estimator (0.886).

Cumulative: 9964 + 553 = **10,517**; +478 = **10,995**; +467 = **11,462**; +453 = **11,915**.

**The judgment calls, named.**
* **+1 held flat (factor 1.000).** *For flat:* both major provinces have two-week geometric ratios
  above 1 (Ituri 1.020, NK 1.040); the structural estimator is 1.012; the testing ramp accelerated
  to +13.5 %/week and has offset falling positivity for four straight weeks; three of the eight days
  in the +1 window are already past with no value in the repo, so there is no truncation argument
  either way; and the contact list keeps growing. *Against flat:* the constant-denominator signal is
  0.886 and Ituri's positivity fell 19 % relative. **If the testing ramp stalls at +1 the realisation
  lands near P15–P25** — this is the largest single source of width at +1.
* **The fade at +2…+4 (0.988 → 0.978 → 0.970) rests on dated, identifiable causes, not on
  extrapolation.** North Kivu's 13 restrictions took effect 19–20 October; at a 10–16-day average
  interval between cases their first transmission effect on confirmations is due 3–14 November
  (+2/+3/+4). Contact follow-up improved from ~80 % to 87–89 % over the same days. Vaccination in
  Beni went 192 → 600 in four days and in Ituri 1,120 → 1,613. **The fade is deliberately gentler
  than the mechanical constant-denominator reading** (which would give 0.886/week and a +4 median
  near 300) because that estimator has pointed down for three consecutive weeks while the reported
  count stayed flat, and because over-calling turning points is this forecaster's dominant failure
  mode (§2).
* **Provincial factors are not published separately and are used only as the §4d #8 cross-check.**
  Their two-week geometric means (Ituri 1.020, NK 1.040) are above my national path, which is a
  deliberate choice: the four-week alternation of the single-week provincial ratios means a
  composition built from them over-weights whichever province happened to rise last.
* **No turning point is imposed.** The path is a plateau with a gentle late fade; the band spans a
  sharp resumed decline (P05–P20, consistent with the constant-denominator estimator) and renewed
  growth (P75–P95).

**Benchmark checks.**
(a) Implied Rt with the US CDC-cited **average interval between cases of 10–16 days** (mid-point
13 d): at +1 the factor is 1.000 → **Rt = 1.00**; over +2…+4 the geometric weekly factor is
(0.988 × 0.978 × 0.970)^(1/3) = e^(−0.064778/3) = 0.97864 → r = −0.0030847/day → Rt =
e^(−0.040101) = **0.961**. The median therefore sits **at 1 now and just below 1 later** — the right
statement for a four-period plateau, and far below the US CDC R0 of 2.51.
(b) **P05 implies Rt ≈ 0.74** (four-week weekly factor (255/483.7)^(1/4) = 0.8521), inside the 2007
Uganda BDBV post-intervention credible interval (0.50, 0.17–1.15); **P95 implies Rt ≈ 1.27**
(weekly factor (806/483.7)^(1/4) = 1.1362), below the 2007 pre-control Rt of 1.55.
(c) Throughput: the median +1 of 69.1/day at the observed 510.5 samples/day implies **13.5 %**
positivity, against the observed **13.78 %** — i.e. the median is "current testing volume, current
positivity". The **P95 at +4 of 806/week = 115.1/day** implies ~22.6 % at the current volume, above
the observed national single-day maximum (20.8 % on 11 October) but below Ituri's 28.4 % on
16 October. The **P05 at +4 of 255/week = 36.4/day** implies ~7.1 %, just below the observed national
low (9.1 % on 25 September; 9.4 % on 22 October) — or, equivalently, a collapse in sample collection
of the kind the strikes and the partner ban could cause. Both tails are attainable.
(d) At Africa CDC's ~3× under-ascertainment (IHR EC 3–4×) the +4 median cumulative maps to
**≈ 35,700 true cases** (35,700–47,700). Context only; this forecast is of reported counts.

### 4g. Deaths and CFR — the substantive change this run

Same-window new deaths / new cases (§4a): 0.4380, 0.4965, 0.4674, 0.5013, 0.4600, 0.5032, 0.4547,
and now **0.5801** over 19–24 October (0.5501 over the 7 days to 24 October).
Pooled trailing ratios, each computed from CSV cumulatives:
* 14 days (11–24 Oct): (4841−4336)/(9964−8978) = 505/986 = **0.5122**
* 21 days (4–24 Oct): (4841−4114)/(9964−8544) = 727/1420 = **0.5120**
* 28 days (27 Sep–24 Oct): (4841−3901)/(9964−8067) = 940/1897 = **0.4955**

Crude cumulative CFR: 48.295 % (10 Oct) → 48.179 % (18 Oct) → **48.585 % (24 Oct)**, reproduced by
Reuters as "about 48.6 %" ✓. Resolved-case CFR: 4841/(4841+2670) = **64.45 %**, essentially unchanged
from 64.35 % on 18 October. Recoveries 2,550 → **2,670** in six days = **20.0/day**, down from
24.3/day.

**Why the ratio stepped up, and how much of it should persist.**
* **It is not a one-day batch.** Daily deaths ran 44, 41, 40, 30, 46, 38 across all six days against
  a prior-week mean of 31.6. The rolling 7-day death total rose monotonically 221 → 236 → 246 → 249
  → 247 → 267 → 280.
* **It is not a shift to post-mortem-only ascertainment.** Community deaths confirmed by post-mortem
  swab were **144 of 239 (60.3 %)**, against 61.1 % (12–18 Oct), 64.4 % (4–10 Oct) and 70.4 %
  (27 Sep–3 Oct). The community share is flat-to-falling, so the mechanism that lowered the ratio in
  previous weeks has simply stopped helping.
* **It is mostly Ituri.** Ituri's own same-window ratio was **138/219 = 0.630**; North Kivu's
  **86/167 = 0.515**. Ituri's cumulative CFR rose 46.22 % → **46.73 %**; North Kivu's eased
  56.3 % → **56.1 %**.
* **Part of it is a lagged capacity effect that should ease.** Ituri's hospitalised census built from
  380 (16 Oct) to **499 (21–22 Oct, with 57 then 64 critically ill)** before falling back to 397 and
  422; intra-CTE confirmed deaths rose from 12.3/day to 15.8/day over the same window. On
  21 October Ituri recorded 151 admissions against 104 exits of which 25 deaths (14 confirmed). As
  the census has come back down, this component should partially revert.
* **Part of it is a denominator effect that should also partially revert.** Live-case confirmations
  fell from 351/7 = 50.1/day (12–18 Oct) to 268/6 = **44.7/day**, while post-mortem confirmations rose
  from 19.3/day to **24.0/day**. Surveillance in at least two Ituri zones is suspended by the pay
  strike and screening refusals at Ituri crossings hit 30–39 % — all of which suppress *live* case
  finding while burial alerts keep generating confirmed deaths. A ratio inflated by a suppressed
  denominator is not a stable ratio.
* **Up — capacity and governance.** MSF closes the ~100-bed Elikya CTE on 31 October; blood is
  reported insufficient in Ituri on every day 21–24 October; North Kivu's suspect beds are 97.9 %
  occupied; 72 of 97 implementing structures remain barred; the Beni–Butembo–Lubero health-worker
  union's 14-day strike ultimatum of 15 October expires ~29 October, inside the +1 window.
* **Up — the provincial mix reversed again.** North Kivu's share of new confirmed cases rose
  **35.6 % → 40.5 %**, and its cumulative CFR (56.1 %) is 9.4 points above Ituri's (46.7 %). A
  5-point mix shift toward North Kivu is worth roughly +0.005 on the national ratio
  (0.05 × (0.561 − 0.467) = 0.0047).
* **Neutral — the lag.** With 60.3 % of confirmed deaths being post-mortem community confirmations
  (zero lag, since death confirmation *is* case confirmation), the same-window ratio is approximately
  unbiased on a flat case curve; the 39.7 % intra-CTE fraction carries a genuine ~one-week lag whose
  effect on a near-flat curve is < 0.01.

**Central same-window ratio path 0.530, 0.525, 0.520, 0.515.** Construction: start from the 14-/21-day
pooled **0.512** (which already absorbs one week at 0.455 and one at 0.580), add **+0.005** for the
North Kivu mix shift and **+0.013** for the fact that the two most recent windows (0.550 and 0.580)
both sit above the pooled value and the rolling death total is still rising, giving **0.530** at +1;
then drift down **−0.005/week** as the Ituri census effect unwinds, the suppressed live-case
denominator recovers, and vaccination/contact-tracing gains accumulate — but only by 0.005/week,
because the capacity and governance pressures listed above all point the other way. This is a
**+0.060 to +0.042 shift from last run's 0.470 → 0.473 path**, the largest single revision in this
forecast.

* +1: 0.530 × 553 = 293.09 → **293**; cumulative 4841 + 293 = **5,134**
* +2: 0.525 × 478 = 250.95 → **251**; cumulative **5,385**
* +3: 0.520 × 467 = 242.84 → **243**; cumulative **5,628**
* +4: 0.515 × 453 = 233.30 → **233**; cumulative **5,861**

Implied deaths/day: 293/8 = **36.6**, 251/7 = **35.9**, 243/7 = **34.7**, 233/7 = **33.3**, against
**39.8/day** observed over 19–24 October and **31.6/day** over 12–18 October — i.e. the median sits
roughly midway and closer to the recent level.
Implied crude cumulative CFR: 5134/10517 = **48.82 %**, 5385/10995 = **48.98 %**, 5628/11462 =
**49.10 %**, 5861/11915 = **49.19 %** — rising ~0.6 points from the observed 48.585 %, which is the
necessary consequence of a same-window ratio above the cumulative CFR, and still far below the
64.45 % resolved-case figure. Increment CFR over the four weeks **1,020/1,951 = 52.3 %**: above the
in-repo historical BDBV band of **25–51 %**, but inside this outbreak's own realised weekly range
(0.438–0.580, with an August maximum of 0.5615). I flag the exceedance explicitly rather than cap the
median at 51 %, because the outbreak's own series is the binding comparator and the last six days
delivered 58 %.

*Lag treatment.* Deaths are modelled off same-window cases rather than lagged cases because **60.3 %
of confirmed deaths in this series are community deaths confirmed by post-mortem swab**, for which
the lag is zero. The remaining 39.7 % carry a real lag, negligible in aggregate on a near-flat curve.

*Where the data were too thin:* **the community-death split by province is not reported**, so I can
compute provincial *total* death:case ratios (Ituri 0.630, NK 0.515, from provincial cumulatives) but
cannot decompose them into community and in-care components. The claim that Ituri's surge is partly a
lagged census effect therefore rests on the census series (380 → 499 → 422) and the national
community/intra-CTE split, not on a direct provincial computation.

### 4h. Intervals — coherent percentile paths and the dependence assumed

**Dependence.** The dominant uncertainty is about the **regime** — whether the testing ramp
(450 → 510 samples/day) continues, stalls or reverses; whether the Ituri surveillance strikes spread
or are settled; whether North Kivu's 19 October restrictions bite; whether the death-ratio step up is
a level shift or a one-week excursion. Regimes persist across weeks; week-to-week counting noise is
small by comparison (553 cases/week implies a Poisson CV of ~4.3 %). I therefore assume the four
weekly increments are **perfectly positively dependent through a single latent draw**: for a standard
normal draw z,

`new(+h) = median(+h) × e^(σ_h z)` with `σ = 0.180, 0.245, 0.300, 0.350`,
`deaths(+h) = median_deaths(+h) × e^((σ_h + ρ_h) z)` with `ρ = 0.055, 0.062, 0.069, 0.076`
(same z — an upside case path is a detection-degraded, community-death-heavy path and therefore
carries a higher death:case ratio; a downside case path is one where surveillance collapsed, which
also raises the ratio a little, but the modelling choice is the conservative monotone one).

Each reported percentile is therefore **one internally consistent scenario path** in which a path
that is low at +1 stays low at +2…+4. Consequently `cumulative = anchor + Σ new` holds **exactly at
every percentile**, and in particular the +1 cumulative quantile equals anchor + the matching +1 new
quantile. This is the *widest* coherent choice for the cumulative (perfect dependence maximises the
sum's spread).

**Calibrating the width.** Week-on-week ratios of the seven non-overlapping Saturday-ending 7-day
blocks (596, 472, 395, 477, 434, 477, 509) are 0.791946, 0.836864, 1.207595, 0.909853, 1.099078,
1.067086. Logs −0.233262, −0.178093, +0.188631, −0.094472, +0.094472, +0.064931; mean −0.0262988;
Σ squared deviations 0.139627; variance (n−1 = 5) 0.0279254 → **SD = 0.1671 per week**. Two of the
six ratios (0.837 and 1.208) are the mechanical shadow of the 3 October reporting artifact and
contribute 50 % of that sum of squares. Last run's Sunday-block equivalent was 0.1797 raw / 0.1376
trimmed. I take a blended realised weekly log-SD of **0.160**.
Trend uncertainty from the ten ensemble g values of §4d: **SD = 0.0481 per week**.
Mechanical combination at horizon h = √(0.160² + (h × 0.0481)²) = **0.167, 0.187, 0.215, 0.250**.

**Delivered spreads: σ = 0.180, 0.245, 0.300, 0.350** at +1…+4 — above the mechanical value at every
horizon, and by a growing margin. Reasons, each tied to something read this run:
* at **+1** the window is an **8-day bridge**, one day longer than any realised block used to
  calibrate the 0.160; three of its eight days are already past with no value in the repo; and the
  Beni–Butembo–Lubero health-worker strike ultimatum expires inside it;
* at **+2…+4** three live field-capacity shocks sit outside the historical ratio series: the
  **open-ended Ituri responder-pay strike suspending surveillance** (Nia-Nia from 22–23 October, with
  Rwampara threatening), the **MSF Elikya CTE closing on 31 October**, and **attacks on responders**
  (a nurse killed at Bafwasende; 28 % of Ituri safe-burial alerts unperformed; 30–39 % screening
  refusals at two Ituri crossings) — on top of the continuing bar on **72 of 97 implementing
  structures**;
* against which, the stabilising evidence is weaker than last run: **two** independent third-party
  reproductions rather than three, and a measured **rise** in ensemble dispersion (0.0373 → 0.0481).

A one-week 50 % interval at +1 is ×e^(±0.6745 × 0.180) = ×0.8857 to ×1.1291 and a 90 % interval
×e^(±1.645 × 0.180) = ×0.7437 to ×1.3446; on a +1 median of 553 that is **490–624 (50 %)** and
**411–744 (90 %)**.

| Path | +1 increment (8 d) | implied four-week weekly g | death:case | Scenario |
|---|---|---|---|---|
| **P05** | 411 | 0.852 | 0.484 → 0.455 | The testing ramp stalls or reverses: the Ituri surveillance strikes spread, the partner ban removes field capacity, and the constant-denominator signal (0.886/week) finally shows through in the reported count; North Kivu's 19 October restrictions bite hard; zones keep crossing 42 days case-free |
| **P25** | 490 | 0.928 | 0.510 → 0.489 | The medium-window estimators (#9 0.984, #4 0.987, #7 0.986) understate the fade slightly: a steady ~7 %/week decline resumes once the testing ramp plateaus |
| **P50** | 553 | 0.984 | 0.530 → 0.515 | The reported curve stays on its plateau near 455–480/week: Ituri easing on falling positivity, North Kivu flat then easing under the new restrictions, Haut-Uélé and Tshopo small and noisy, deaths running ~34–37/day |
| **P75** | 624 | 1.044 | 0.550 → 0.542 | The short-window and structural estimators (#6 1.067, #5 1.040, #8 1.012) are closer to right: North Kivu's genuine growth (+21.9 % sampling on flat positivity) continues, nosocomial clusters (Aru, Katwa, Alimbongo, Tshopo) keep seeding, Ituri's census build-up converts into confirmations |
| **P95** | 744 | 1.136 | 0.580 → 0.583 | Renewed growth in reported terms: the strikes and the partner ban degrade control faster than they degrade detection; resistance escalates (nurse killed, 39 % screening refusals, 28 % of burials unperformed); North Kivu bed saturation pushes care outside Ebola structures and post-mortem confirmation rises further; **plus a possible retrospective reconciliation** (every documented revision in this series has been upward) |

(The "implied four-week weekly g" column is (new at +4 ÷ b₀ × 7)^(1/4) with b₀ × 7 = 483.7: e.g. P25
358/483.7 = 0.74013, ln = −0.300935, /4 = −0.075234 → **0.9275**; P75 574/483.7 = 1.18669,
ln = 0.171116, /4 = 0.042779 → **1.0437**.)

**Case increments and cumulatives (19 quantiles).** Increment = 553/478/467/453 × e^(σ_h z) with
z = −1.6449, −1.2816, −1.0364, −0.8416, −0.6745, −0.5244, −0.3853, −0.2533, −0.1257, 0, +0.1257,
+0.2533, +0.3853, +0.5244, +0.6745, +0.8416, +1.0364, +1.2816, +1.6449.

| | +1 | +2 | +3 | +4 | cum +1 | cum +2 | cum +3 | cum +4 |
|---|---|---|---|---|---|---|---|---|
| lo90 (P05) | 411 | 319 | 285 | 255 | 10,375 | 10,694 | 10,979 | 11,234 |
| lo80 (P10) | 439 | 349 | 318 | 289 | 10,403 | 10,752 | 11,070 | 11,359 |
| lo70 (P15) | 459 | 371 | 342 | 315 | 10,423 | 10,794 | 11,136 | 11,451 |
| lo60 (P20) | 475 | 389 | 363 | 337 | 10,439 | 10,828 | 11,191 | 11,528 |
| lo50 (P25) | 490 | 405 | 381 | 358 | 10,454 | 10,859 | 11,240 | 11,598 |
| lo40 (P30) | 503 | 420 | 399 | 377 | 10,467 | 10,887 | 11,286 | 11,663 |
| lo30 (P35) | 516 | 435 | 416 | 396 | 10,480 | 10,915 | 11,331 | 11,727 |
| lo20 (P40) | 528 | 449 | 433 | 415 | 10,492 | 10,941 | 11,374 | 11,789 |
| lo10 (P45) | 541 | 463 | 450 | 433 | 10,505 | 10,968 | 11,418 | 11,851 |
| **median** | **553** | **478** | **467** | **453** | **10,517** | **10,995** | **11,462** | **11,915** |
| hi10 (P55) | 566 | 493 | 485 | 473 | 10,530 | 11,023 | 11,508 | 11,981 |
| hi20 (P60) | 579 | 509 | 504 | 495 | 10,543 | 11,052 | 11,556 | 12,051 |
| hi30 (P65) | 593 | 525 | 524 | 518 | 10,557 | 11,082 | 11,606 | 12,124 |
| hi40 (P70) | 608 | 544 | 547 | 544 | 10,572 | 11,116 | 11,663 | 12,207 |
| hi50 (P75) | 624 | 564 | 572 | 574 | 10,588 | 11,152 | 11,724 | 12,298 |
| hi60 (P80) | 643 | 587 | 601 | 608 | 10,607 | 11,194 | 11,795 | 12,403 |
| hi70 (P85) | 666 | 616 | 637 | 651 | 10,630 | 11,246 | 11,883 | 12,534 |
| hi80 (P90) | 696 | 654 | 686 | 709 | 10,660 | 11,314 | 12,000 | 12,709 |
| hi90 (P95) | 744 | 715 | 765 | 806 | 10,708 | 11,423 | 12,188 | 12,994 |

Worked examples: P05 at +1 = 553 × e^(0.180 × −1.6449) = 553 × e^(−0.296082) = 553 × 0.743726 =
411.3 → **411**. P95 at +4 = 453 × e^(0.350 × 1.6449) = 453 × e^(0.575715) = 453 × 1.778401 = 805.6 →
**806**. P75 at +3 = 467 × e^(0.300 × 0.6745) = 467 × e^(0.202350) = 467 × 1.224277 = 571.7 →
**572**. Cumulative check at P95: 9964 + 744 = 10,708; +715 = 11,423; +765 = 12,188; +806 = **12,994** ✓.
Cumulative check at the median: 9964 + 553 = 10,517; +478 = 10,995; +467 = 11,462; +453 = **11,915** ✓.

**Death increments and cumulatives (19 quantiles)**, each = median_deaths(+h) × e^((σ_h + ρ_h) z)
with combined exponents **0.235, 0.307, 0.369, 0.426** and unrounded bases 293.09, 250.95, 242.84,
233.30:

| | +1 | +2 | +3 | +4 | cum +1 | cum +2 | cum +3 | cum +4 |
|---|---|---|---|---|---|---|---|---|
| lo90 (P05) | 199 | 151 | 132 | 116 | 5,040 | 5,191 | 5,323 | 5,439 |
| lo80 (P10) | 217 | 169 | 151 | 135 | 5,058 | 5,227 | 5,378 | 5,513 |
| lo70 (P15) | 230 | 183 | 166 | 150 | 5,071 | 5,254 | 5,420 | 5,570 |
| lo60 (P20) | 240 | 194 | 178 | 163 | 5,081 | 5,275 | 5,453 | 5,616 |
| lo50 (P25) | 250 | 204 | 189 | 175 | 5,091 | 5,295 | 5,484 | 5,659 |
| lo40 (P30) | 259 | 214 | 200 | 187 | 5,100 | 5,314 | 5,514 | 5,701 |
| lo30 (P35) | 268 | 223 | 211 | 198 | 5,109 | 5,332 | 5,543 | 5,741 |
| lo20 (P40) | 276 | 232 | 221 | 209 | 5,117 | 5,349 | 5,570 | 5,779 |
| lo10 (P45) | 285 | 241 | 232 | 221 | 5,126 | 5,367 | 5,599 | 5,820 |
| **median** | **293** | **251** | **243** | **233** | **5,134** | **5,385** | **5,628** | **5,861** |
| hi10 (P55) | 302 | 261 | 254 | 246 | 5,143 | 5,404 | 5,658 | 5,904 |
| hi20 (P60) | 311 | 271 | 267 | 260 | 5,152 | 5,423 | 5,690 | 5,950 |
| hi30 (P65) | 321 | 282 | 280 | 275 | 5,162 | 5,444 | 5,724 | 5,999 |
| hi40 (P70) | 332 | 295 | 295 | 292 | 5,173 | 5,468 | 5,763 | 6,055 |
| hi50 (P75) | 343 | 309 | 311 | 311 | 5,184 | 5,493 | 5,804 | 6,115 |
| hi60 (P80) | 357 | 325 | 331 | 334 | 5,198 | 5,523 | 5,854 | 6,188 |
| hi70 (P85) | 374 | 345 | 356 | 363 | 5,215 | 5,560 | 5,916 | 6,279 |
| hi80 (P90) | 396 | 372 | 390 | 403 | 5,237 | 5,609 | 5,999 | 6,402 |
| hi90 (P95) | 431 | 416 | 446 | 470 | 5,272 | 5,688 | 6,134 | 6,604 |

Worked examples: P05 at +1 deaths = 293.09 × e^(0.235 × −1.6449) = 293.09 × e^(−0.386552) =
293.09 × 0.679395 = 199.1 → **199**. P95 at +4 deaths = 233.30 × e^(0.426 × 1.6449) =
233.30 × e^(0.700727) = 233.30 × 2.015217 = 470.2 → **470**. P75 at +2 deaths =
250.95 × e^(0.307 × 0.6745) = 250.95 × e^(0.207072) = 250.95 × 1.230071 = 308.7 → **309**.
Cumulative check at the median: 4841 + 293 = 5,134; +251 = 5,385; +243 = 5,628; +233 = **5,861** ✓.
Cumulative check at P05: 4841 + 199 = 5,040; +151 = 5,191; +132 = 5,323; +116 = **5,439** ✓.

The implied increment death:case ratio band at +4 runs **0.455 (P05) to 0.583 (P95)**, against this
outbreak's realised weekly range of 0.438–0.580 — i.e. the band is anchored to the series' own
realised range rather than to an external CFR prior, with its top at the realised maximum. The
empirical week-on-week log-SD of the ratio, computed from the eight windows 0.4380, 0.4965, 0.4674,
0.5013, 0.4600, 0.5032, 0.4547, 0.5501 (logs −0.825536, −0.700172, −0.760565, −0.690550, −0.776529,
−0.686767, −0.788117, −0.597655; mean −0.728236; Σ squared deviations 0.037409; variance (n−1 = 7)
0.0053441), is **0.0731** — up from 0.0546 last run. The band uses ρ = 0.055 at +1 rising to 0.076 at
+4: below the raw ratio volatility at +1 because part of that volatility is already carried by the
case band, and widening with horizon because the provincial mix, the Ituri census effect and the
surveillance-suppression effect on the denominator are all themselves uncertain.

**How the width changes across horizons, and why.** On the **weekly-new increment** the 90 % width as
a share of the median runs 333/553 = **60.2 %**, 396/478 = **82.8 %**, 480/467 = **102.8 %**,
551/453 = **121.6 %** — against last run's 58.5 / 79.2 / 97.3 / 115.8 %, i.e. wider at every horizon.
Two measured reasons plus one structural: ensemble dispersion rose **0.0373 → 0.0481**; independent
third-party reproductions fell from three to two; and the +1 window is an 8-day bridge rather than a
clean week. Width still grows ~2.0× from +1 to +4, driven by trend uncertainty compounding with the
horizon and by the named field-capacity shocks.
On the **cumulative** cases, the 90 % width is 333 → 729 → 1,209 → **1,760**, i.e. 1,760/11,915 =
**14.8 %** at +4 (the same share as last run, on a larger base). On deaths the cumulative 90 % width
is 232 → 497 → 811 → **1,165** (19.9 % of the +4 median) — proportionally wider than last run's
17.7 %, which is the deliberate consequence of raising ρ.

**Asymmetry.** At +4, cases: median 11,915, lo90 11,234 (−681), hi90 12,994 (+1,079) — a **1.6:1
upside skew** on the cumulative, arising purely from the lognormal in levels plus the fact that a
cumulative series cannot fall. As last run, **no separate one-sided add-on is applied**.

**Implied cumulative crude CFR at +4 by path:** 5439/11234 = **48.42 %**; 5659/11598 = **48.79 %**;
5861/11915 = **49.19 %**; 6115/12298 = **49.72 %**; 6604/12994 = **50.82 %**. All within ±1.3 points
of the observed crude **48.585 %** and far below the resolved-case **64.45 %**.
**Increment** CFRs over the four weeks: 598/1,270 = **47.1 %** (P05), 1,020/1,951 = **52.3 %** (P50),
1,763/3,030 = **58.2 %** (P95). Only the P05 path stays inside the in-repo historical BDBV **25–51 %**
band; the median and upper paths exceed it, which is a deliberate consequence of anchoring on this
outbreak's own realised ratios (0.550 and 0.580 in the two most recent windows) rather than on the
historical band. This is the single most consequential modelling choice in this run and the one most
likely to be wrong.

## 5. What changed from the prior run, and why

1. **The anchor is a Saturday, so `new` at +1 spans an 8-day bridge** (25 Oct – 1 Nov),
   `days_from_anchor` = 8 / 15 / 22 / 29. Last run had a clean 7-day +1.
2. **A fourth consecutive flat case period.** Per-day rates 69.6 → 66.1 → 69.4 → **68.7**. Central
   four-week geometric g moves **0.995 → 0.983**; the level moves **484 → 484/week** (unchanged to
   three figures, now derived from the 13-day mean rather than the last Sunday week).
3. **The death curve stepped up and the ratio path was raised by ~0.055**, from 0.470 → 0.473 to
   **0.530 → 0.515** (§4g). This is the dominant change and reverses the direction of last run's
   revision.
4. **The discriminating diagnostic strengthened sharply.** Samples/day 450 → **510.5 (+13.5 %)**;
   positivity 15.41 % → **13.78 % (−10.6 % relative)**. On a constant denominator the reported count
   fell ~11 % in six days — the strongest decline signal yet, and the reason the median fades after
   +1 even though the reported count is flat.
5. **The provincial composition flipped sign for the fourth consecutive week**: Ituri 1.086 →
   **0.958**, North Kivu 0.951 → **1.137**. North Kivu's growth is the one that survives the
   denominator test (sampling +21.9 % on near-flat positivity).
6. **Detection quality is mixed, not uniformly improving.** Contact follow-up up (80 % → 87–89 %) and
   vaccination scaling (Ituri 1,120 → 1,613; Beni 322 → 600), against surveillance suspended in at
   least one Ituri zone, 28 % of Ituri safe-burial alerts unperformed, 30–39 % screening refusals at
   two Ituri crossings, and recoveries slowing (24.3 → 20.0/day).
7. **Intervals widened at every horizon** (σ 0.175/0.235/0.285/0.335 → **0.180/0.245/0.300/0.350**;
   ρ 0.040–0.061 → **0.055–0.076**) on measured grounds: ensemble dispersion 0.0373 → **0.0481**,
   ratio log-SD 0.0546 → **0.0731**, two independent reproductions rather than three, and an 8-day
   bridge at +1.
8. **Three new field-capacity shocks entered the width (not the median):** the open-ended Ituri
   responder-pay strike suspending surveillance, the MSF Elikya CTE closure on 31 October, and the
   escalation of attacks on responders including a nurse killed at Bafwasende.
9. **One new data pathology, carried openly** (§1a(ii)): SitRep N°160 and the 21 October laboratory
   tally both give 71 national cases while the provincial cumulatives and the CSV give 61, the gap
   being 10 North Kivu cases. I use the CSV.

## 6. Assumptions and where the data were too thin

1. **Reported ≠ true.** Africa CDC puts the true epidemic at ~3× reported and the IHR Emergency
   Committee at 3–4×. §4c argues detection improved again in the anchor period in volume terms while
   deteriorating in some places operationally. This forecasts the *reported confirmed* series only,
   and says nothing about curve-shape change in true incidence, spillover, or under-ascertainment.
2. **The anchor is the processed CSV's own last row**, sourced from the INSP sitrep fallback
   (SitRep N°163) and corroborated to the unit by Reuters' quotation of INSP's Friday figure. No PDF
   in this repo has `downloaded_report: true`, so every INSP value here is a parse or a narrative
   quotation, not a read of the source document.
3. **10-07 and 10-08 remain blank in the CSV** and are reconstructed from SitReps N°146/N°147
   (59 and 58 new cases → 8,787 and 8,845) for the rolling-window series only (§1a(vi)); they affect
   no block sum used for the level and not the anchor.
4. **One disagreement with the series is carried openly** (§1a(ii)): 21 October, CSV 61 against
   sitrep narrative and laboratory 71, traced to North Kivu. I use 61.
5. **No community/intra-CTE death split by province is published**, so the claim that Ituri's death
   surge is partly a lagged census effect rests on the census series and the national split, not on a
   direct provincial computation (§4g). The ratio drift is set correspondingly small (−0.005/week).
6. **CFR mechanism.** Deaths are modelled off same-window cases at 0.530–0.515, not off a lagged
   infection-fatality logic, because 60.3 % of confirmed deaths here are post-mortem community
   confirmations for which death and case confirmation coincide.
7. **Vaccine and therapeutics are in the lower intervals, not the median.** Coverage is
   frontline-worker targeted and small relative to targets (Ituri 1,613; Beni 600 of a 7,105
   sub-target against a 36,070 provincial target; Haut-Uélé 589 at a standstill; Bas-Uélé 1,660 of
   13,202); the in-repo position is that WHO recommends ERVEBO for BVD only within a research
   protocol and that efficacy against BVD in humans is unknown. The Ituri trials (Partners, EBO-PEP,
   Oracle, TUMAINI from 23 October) are research-scale. All contribute to P05–P20 at +3/+4 only.
8. **North Kivu's 19 October restrictions enter the median only at +2…+4**, on the generation-interval
   argument, and only as part of the 0.988/0.978/0.970 fade. The repo records the measures
   qualitatively and the fare increases they caused, but nothing quantifies adherence or effect.
9. **The responder strikes, the partner ban, the MSF CTE closure and the attacks are carried as
   width, not as a median adjustment.** No source quantifies the share of case-finding they remove.
10. **Mobility used qualitatively only.** The mirror is unchanged since 2026-07-27 for a thirteenth
    week. No mobility number enters a DRC-only count forecast.
11. **Too thin for a defensible separate forecast:** province-level series as standalone forecasts
    (Tshopo had 4 cases and Nord-Ubangi 1 in the base block); the suspected series
    (`national_cumulative_suspected_deaths` stops 2026-07-11, `national_cumulative_suspected_cases`
    2026-08-04); any spatial metapopulation forecast, for the mobility reasons above; and **25, 26
    and 27 October**, which are in the past but have no reported value anywhere in this repository
    and are therefore forecast rather than observed. The province decomposition in §4b/§4d informs
    the national median; it is not published as separate rows.
12. **Uganda, France, Germany, Kenya and Nigeria are not forecast here.** Uganda is `ended`; the
    others are exported/medevac records. Cross-border risk belongs to the spillover forecast.

## 7. Self-check

* **Ordering** `lo90 ≤ lo80 ≤ … ≤ lo10 ≤ median ≤ hi10 ≤ … ≤ hi90` holds on all 16 rows (each row is
  monotone in the single latent draw z by construction, and was verified value by value against the
  tables in §4h); all values are **non-negative integers**.
* **`new` covers the bridging interval at +1 and 7 days at +2…+4** — the anchor 2026-10-24 is a
  Saturday, so the +1 window (25 Oct – 1 Nov) is **8 days**; +2 (2–8 Nov), +3 (9–15 Nov) and +4
  (16–22 Nov) are 7 days each; `days_from_anchor` = **8 / 15 / 22 / 29**.
* **Cumulative ≥ anchor everywhere** (minimum 10,375 ≥ 9,964 cases and 5,040 ≥ 4,841 deaths) and
  **non-decreasing across horizons** at every quantile (e.g. lo90 cases 10,375 → 10,694 → 10,979 →
  11,234; hi90 deaths 5,272 → 5,688 → 6,134 → 6,604).
* **`+1` cumulative = anchor + `+1` new at every quantile.** Worked: 9964+411 = 10375;
  9964+490 = 10454; 9964+553 = 10517; 9964+624 = 10588; 9964+744 = 10708; 4841+199 = 5040;
  4841+250 = 5091; 4841+293 = 5134; 4841+343 = 5184; 4841+431 = 5272. And
  `cumulative = anchor + Σ new` holds at every quantile at every horizon: e.g. median cases
  9964+553 = 10517, +478 = 10995, +467 = 11462, +453 = 11915; hi90 cases 9964+744 = 10708,
  +715 = 11423, +765 = 12188, +806 = 12994; lo90 deaths 4841+199 = 5040, +151 = 5191, +132 = 5323,
  +116 = 5439; median deaths 4841+293 = 5134, +251 = 5385, +243 = 5628, +233 = 5861; hi50 deaths
  4841+343 = 5184, +309 = 5493, +311 = 5804, +311 = 6115.
* **Interval widths increase with horizon.** Cases cumulative 90 % width **333 → 729 → 1,209 →
  1,760**; 50 % width **134 → 293 → 484 → 700**. Cases *new* 90 %: 333 → 396 → 480 → 551; 50 %:
  134 → 159 → 191 → 216. Deaths cumulative 90 %: **232 → 497 → 811 → 1,165**; 50 %: 93 → 198 → 320 →
  456. Deaths *new* 90 %: 232 → 265 → 314 → 354; 50 %: 93 → 105 → 122 → 136.
* **16 rows** (2 metrics × 2 types × 4 horizons), `country` = DRC on every row; header matches the
  required schema exactly:
  `forecast_date,anchor_date,days_from_anchor,country,metric,type,horizon,horizon_date,lo90,lo80,lo70,lo60,lo50,lo40,lo30,lo20,lo10,median,hi10,hi20,hi30,hi40,hi50,hi60,hi70,hi80,hi90`.
* **Benchmarks.** Implied Rt (US CDC average interval between cases 10–16 d, mid-point 13 d, from the
  four-week weekly factors of §4h): P05 ≈ **0.74**, P25 ≈ **0.87**, **P50 1.00 at +1 then 0.96**,
  P75 ≈ **1.08**, P95 ≈ **1.27** — the centre at 1 as a four-period plateau requires, the bottom
  inside the 2007 Uganda BDBV post-intervention credible interval (0.17–1.15), the top below the
  2007 pre-control Rt of 1.55 and far below the US CDC R0 of 2.51. Implied cumulative crude CFR at
  +4: 48.42 / 48.79 / 49.19 / 49.72 / 50.82 % against the observed 48.585 %. Both tails are reachable
  within the observed national laboratory throughput of ~510 samples/day (P95 ≈ 22.6 % positivity,
  P05 ≈ 7.1 %).
* Every figure above traces to one of the files listed in §1; the daily chain, the provincial splits,
  the community/intra-CTE death splits and the laboratory positives are each reconciled in §1a; no
  current-outbreak figure is carried from memory or from outside this repository. All arithmetic in
  this file was done by hand; no code was run.
