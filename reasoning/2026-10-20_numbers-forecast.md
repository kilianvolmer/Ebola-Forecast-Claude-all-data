# Four-week reported-numbers forecast — 2026 Bundibugyo (BDBV) outbreak, DR Congo

**forecast_date:** 2026-10-20 (pipeline runtime contract)
**Information cutoff:** 2026-10-20T00:00:00Z — everything committed in this repository at that time
**Output:** `/home/user/Ebola-Forecast-Claude-all-data/forecasts/numbers/2026-10-20.csv` (16 rows, DRC only)
**Prior (not copied; scored in §2):** `reasoning/2026-10-13_numbers-forecast.md` and
`forecasts/numbers/2026-10-13.csv`. No `prior_forecasts/` mount this run.

**Headline — a third consecutive flat week, held up by a testing ramp on gently falling
positivity.** Sunday-to-Sunday confirmed-case totals are now **487 → 463 → 486**: three weeks inside a
5 % band with no trend. Over the same period national samples analysed rose **371 → 403 → 450 per
day** while positivity fell **16.84 % → 15.88 % → 15.41 %**, so the flat reported line rests on *more*
testing and *less* positivity — true incidence is, if anything, easing slightly while the reported
count holds. Underneath, the provincial composition reversed again (Ituri **+8.6 %**, North Kivu
**−4.9 %**, the mirror image of last week), confirming that single-week provincial ratios mean-revert
and must be damped hard. I therefore set a **flat median with a gentle late fade**: four-week
geometric growth **≈ 0.995/week**, and I narrow the intervals again (effective σ
**0.175 / 0.235 / 0.285 / 0.335** against last run's 0.185 / 0.25 / 0.315 / 0.38), because the
ten-estimator ensemble dispersion fell again (SD 0.0763 → **0.0373**) and because **three** independent
third-party sources reproduce the series to the unit this run.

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
| `data/processed/DRC_numerical_data_daily.csv` | DRC daily cumulative confirmed cases / deaths / recoveries / in-isolation, to **2026-10-18**. New rows since last run: 10-11 **9066/4381/2389**, 10-12 **9144/4410/2418**, 10-13 **9212/4441/2448**, 10-14 **9277/4478/2486**, 10-15 **9348/4510/2507**, 10-16 **9415/4536/2522**, 10-17 **9455/4561/2530**, 10-18 **9552/4602/2550**. **The 2026-10-03 row is now present** (8544/4114) and equals exactly the value I reconstructed last run from SitRep N°143 — the reconstruction is confirmed. **The case/death cells for 10-07 and 10-08 remain blank** (handled in §1a(ii)). No negative daily steps anywhere |
| `data/processed/DRC_numerical_data_daily_metadata.json` | Provenance (INSP sitreps via the INRB-UMIE/BDBV2026-Data GitHub CSVs). GitHub CSV `latest_date` **2026-10-16**, `latest_value` **9415 / 4536 / 2522**. `insp_fallback` **2026-10-18** = SitRep **N°157**, values **9552 / 4602 / 2550 / 937 in isolation**, `downloaded_report: false`. `insp_gap_fallbacks` also supply **10-15** (N°154, 9348/4510) and **10-17** (N°156, 9455/4561). A new `github_parser_conflicts` entry for **2026-10-11** records GitHub **9066** against parser **9065**, `github_retained` — the source of the single-unit mismatch noted in §1a(iii). Suspected series still frozen at 2026-08-04 / 2026-07-11 |
| `data/spread-summaries/spread_summary.json` | Day-by-day INSP narrative to **2026-10-18** (`last_confirmed_case_date 2026-10-18`, `status: "active"`). SitReps **N°150–N°157** quoted with daily new cases, provincial splits and community/intra-CTE death splits (§1a(i)). Geographic extent: **Wapinda (Nord-Ubangi) newly affected on 16 October makes Nord-Ubangi the eighth affected province** and raises the national count to **66 of 178 health zones (37.1 %)**. Ituri's share of cumulative confirmed cases is **73.2 %** (16–17 Oct), down from 74.1 % on 9 October; Ituri provincial cumulative **6,960 / 3,217** on 18 October with **28 of 36 zones (77.8 %)** affected |
| `data/npi-summaries/npi_summary.json` | **National and provincial samples analysed with positives, every day 11–18 October** (the discriminating series, §4c). Also alerts: **3,320 (16 Oct, five provinces), 2,659 (17 Oct), 3,244 (18 Oct, six provinces)**, with 14.6–17.3 % validated as suspected cases |
| `data/context-summaries/context_summary.json` | Contact follow-up **79.1 % on 16 October (26,216/33,125, six provinces)** and **80.0 % on 17 October (28,144/35,162)**, with **Ituri at 69.9 % then 76.3 %** and North Kivu 81.3–84.1 %, all below the 95 % threshold. Bed occupancy: **Ituri 380 patients / 37.0 % (16 Oct) → 393 / 38.0 % (17 Oct) → 429 / 41.0 % (18 Oct)** with admissions exceeding exits (104 vs 68 on 18 Oct) and 59 critically ill; **North Kivu 471 patients / 85.1 % (17 Oct) → 450 / 87.6 % (18 Oct)**, i.e. effectively saturated, with 20–26 % of its patients cared for outside Ebola treatment/transit structures. Decontamination teams **assaulted in the Butsili and Butanuka health areas of Beni on 18 October**; household decontamination 18.5 % of expected in NK that day |
| `data/pharma-summaries/pharma_summary.json` | Vaccination resumed in Ituri and is now running in both epicentre provinces, but at research/frontline scale: **Ituri cumulative 938 (12 Oct), 1,007 (13 Oct), 1,033 (14 Oct), 1,120 (15 Oct)**; **Haut-Uélé 503 of 1,060 pre-registered**; **Bas-Uélé 1,500 of 13,202 (11.4 %) with provincial stock exhausted**; **North Kivu launched 16 October at Beni HGR, 322 of a 7,105 Beni sub-target (4.5 %) by 18 October against a provincial target of 36,070 in 15 health zones**. Ituri also running EBO-PEP, Partners and Oracle trials and preparing TUMAINI, with 57 persons briefed in Rwampara on a BDBV vaccine trial |
| `data/web_research/{other_findings,effectiveness,acceptance,flexible}_summary.json` | **Refreshed this run** (`date_accessed` 2026-10-20; newest `date_published` 2026-10-19). Used: (a) **three independent reproductions of the series** — AP/PBS 13 Oct **9,066 / 4,381**; Radio Okapi 16 Oct citing WHO's 15 Oct update **9,144 / 4,410**; Radio Okapi 19 Oct citing the Ministry's report as of 17 Oct **9,455 / 4,561 / 2,530 recoveries / 925 hospitalised / 40 new cases / CFR 48.2 % / 80 % contacts followed / 66 health zones in eight provinces**. (b) **WHO's 15 October assessment**: some zones declining while new flare-ups occur elsewhere, **no durable fall in transmission at national level**; NK beds for suspected cases nearly full, ambulance transport limited. (c) **72 of 97 implementing structures barred from field operations** pending financial accreditation (Health Minister, 15–16 Oct) after a joint Africa CDC–government verification left **>US$700 m of ~US$962 m unaccounted for**; no source assesses the operational consequence. (d) **North Kivu's 'Stop Ebola' day, Monday 19 October** — markets, shops, filling stations and schools closed across Beni, Butembo, Oicha, Lubero-centre and Kasindi-Lubiriha, police checkpoints enforcing, public opinion openly divided. (e) **7 confirmed cases in a school setting at Mangina (Beni)**, reported 19 Oct. Standing context retained: historical BDBV CFR range **25–51 %**; 2007 Uganda BDBV Rt **1.55 (1.02–2.36)** pre-control, **0.50 (0.17–1.15)** post; US CDC **R0 2.51** and **average interval between cases 10–16 days**; Africa CDC ~3× under-ascertainment (IHR EC 3–4×) |
| `data/processed/README_bdbv2026_mobility_data.md` + `data/raw/bdbv2026_mobility_data/manifest.json` | Manifest `checked_at` **2026-07-27T00:18:32Z**; snapshot unchanged for a twelfth week. Used qualitatively only; **no mobility number enters a DRC-only count forecast** |

### 1a. Reconciling the sources

**(i) The daily chain closes exactly, 11–18 October.** From SitReps N°150–N°157 in
`spread_summary.json`, new confirmed cases by day were **88, 79, 68, 65, 71, 67, 40, 97** and
confirmed deaths **45, 29, 31, 37, 32, 26, 25, 41**. Case sum = 88+79 = 167; +68 = 235; +65 = 300;
+71 = 371; +67 = 438; +40 = 478; +97 = **575**. Death sum = 45+29 = 74; +31 = 105; +37 = 142;
+32 = 174; +26 = 200; +25 = 225; +41 = **266** = 4602 − 4336 ✓ exactly. The case sum is **575 against
the CSV's 574** (9552 − 8978) — the single-unit difference is the documented 11 October GitHub-vs-parser
conflict (§1a(iii)).

**(ii) The blank 10-07 and 10-08 cells persist.** The CSV still has no case/death value for those two
dates; last run recovered them from SitReps N°146/N°147 as **8,787 / 4,242** and **8,845 / 4,275**.
They are used here **only** to compute the daily 7-day rolling series in §4a; they touch neither the
anchor nor any Sunday-week sum, all of which run off 10-04, 10-11 and 10-18, which are present.

**(iii) One documented unit-level disagreement with the series.** SitRep **N°150** states a cumulative
of **9,065** for 11 October; the CSV carries **9,066** because the metadata's
`github_parser_conflicts` entry for 2026-10-11 resolved GitHub 9066 against parser 9065 as
`github_retained`. **I use the CSV (9,066)** throughout, which is why the provincial splits below sum
to 487 for the week 12–18 October while the CSV difference is 486. The discrepancy is 0.2 % and moves
nothing.

**(iv) The provincial splits close for the last two weeks.**
*12–18 Oct:* Ituri 40+41+31+41+44+27+42 = **266**; North Kivu 27+25+28+22+14+9+48 = **173**;
Haut-Uélé 8+2+5+1+7+2+7 = **32**; Tshopo 4+0+1+7+0+2+0 = **14**; Nord-Ubangi **2**.
266+173+32+14+2 = **487** (CSV 486; see (iii)).
*5–11 Oct:* Ituri 30+33+29+20+47+30+56 = **245**; North Kivu 26+30+26+30+17+25+28 = **182**;
Haut-Uélé 5+0+4+3+1+7+4 = **24**; Tshopo 1+0+0+4+2+2+0 = **9**; Bas-Uélé 0+0+0+1+2+0+0 = **3**.
245+182+24+9+3 = **463** = 9066 − 8603 ✓ exactly.

**(v) The laboratory positives equal the confirmations, day by day.** From `npi_summary.json`:
11 Oct 423 samples / 88 positive, 12 Oct 419/79, 13 Oct 394/68, 14 Oct 506/65, 15 Oct 462/71,
16 Oct 455/65, 17 Oct 411/40, 18 Oct 500/97. Provincial sample totals sum to the national totals on
every day (e.g. 18 Oct: 202 Ituri + 247 NK + 28 HU + 11 Tshopo + 12 Bas-Uélé = **500** ✓; positives
42+48+7 = **97** ✓). The only day on which lab positives differ from reported new cases is
**16 October**, where 44+14+7 = **65** lab positives plus **2 Nord-Ubangi** cases (whose samples appear
in no provincial lab tally) = the reported **67** ✓.

**(vi) Three independent third-party reproductions this run** (two last run): AP via PBS (13 Oct)
**9,066 / 4,381** = CSV 10-11 ✓; Radio Okapi (16 Oct) relaying WHO's 15 Oct update **9,144 / 4,410** =
CSV 10-12 ✓; Radio Okapi (19 Oct) relaying the Ministry's report as of 17 Oct **9,455 / 4,561 /
2,530 / 925** = CSV 10-17 on all four fields ✓. Evidential independence is the best it has been in
this series.

**(vii) Contested sources and how they are treated.** `other_findings_summary.json` documents a
persistent split between WHO-sourced and ministry-sourced totals two days apart, and wire copy
rounding to "at least 9,400 cases" with no as-of date (NBC 18 Oct, Manila Times 19 Oct). Those
rounded figures are **not** used. A provincial governor's "60 percent fatality rate" against the
ministry's 48.2 % for the same date is logged in the repo as an unresolved discrepancy with no stated
geographic scope and is **not** used. Contact-tracing percentages remain irreconcilable (80.0 % of
*listed* contacts vs Africa CDC's 23 % of *expected* contacts) and are used as a reason for **width**,
not direction.

## 2. Scoring the prior run (2026-10-13; its +1 horizon was 2026-10-18 — now fully observed)

The prior anchored at 2026-10-10 (**8,978 / 4,336**) and its +1 was Sunday **18 October**, an 8-day
increment (11–18 Oct). **The whole window is now observed**, with no carry.

Observed 11–18 Oct = **574 cases** (9552 − 8978) and **266 deaths** (4602 − 4336).

| Quantity (18 Oct, 8 d) | Prior median | lo50–hi50 | lo90–hi90 | Observed | Verdict |
|---|---|---|---|---|---|
| DRC cases new | 505 | 446–572 | 373–685 | **574** | just above hi50 (572) → **≈ P76** |
| DRC cases cumulative | 9,483 | 9,424–9,550 | 9,351–9,663 | **9,552** | ≈ P76 |
| DRC deaths new | 247 | 212–288 | 169–361 | **266** | between hi20 (262) and hi30 (270) → **≈ P63** |
| DRC deaths cumulative | 4,583 | 4,548–4,624 | 4,505–4,697 | **4,602** | ≈ P63 |

Worked percentile arithmetic: the prior's case path was 505·e^(0.185 z); 574/505 = 1.13663,
ln = 0.128085, /0.185 = **z = +0.692** → Φ ≈ **0.755**. Its death path was 230·e^(0.23 z) with
median 247; 266/247 = 1.07692, ln = 0.074108, /0.23 = **z = +0.322** → Φ ≈ **0.626**.

**Two rounds in a row inside the 50 % band, and the first consecutive pair in the series.** The
twelve-round record of the central weekly growth assumption:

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
| **2026-10-13** | **1.0043 (first week, on r₀ = 440)** | **1.1415 (on r₀), 1.1573 (on 434)** | **≈ 12 % low** |

**Where exactly the prior went wrong: the level, not the growth rate.** Its structural four-week
geometric g of 0.993 was close to the two-week delivered reality (Sunday-week ratios 0.951 then
1.050, geometric mean **0.999**) — the *rate* call was near-exact. The error was in §4e of the prior,
which set the base level at **r₀ = 440/week** from the 4–10 October window of 434. That window was
mechanically depressed by the 102-case 3 October artifact entering and leaving it; the prior saw this
(it computed a trimmed nine-day level of 448 and a 14-day mean of 455.5) and still chose 440. The
true underlying level was ~480–490. Scaled to seven days, the realised increment was
574 × 7/8 = **502.25**, i.e. **14.1 % above the prior's r₀**.

Its provincial calls were again wrong in offsetting directions: it assumed **Ituri 0.92** and
delivered **1.086**; it assumed **North Kivu 1.09** and delivered **0.951**. That is the third
consecutive round in which the two single-week provincial ratios alternated sign.

Its death-ratio call was **0.489** against a delivered **266/574 = 0.4634** — 5.5 % too high. The
case median being 12 % low and the ratio 5.5 % high is why deaths landed at P63 while cases landed
at P76.

**Four changes made as a result.**
1. **The level is taken from the last observed week, not from a trimmed or artifact-corrected
   figure.** r₀ = **484** against the observed 486 (§4e) — a 0.4 % trim, not a 1.4 % one from an
   artifact-depressed base. The 3 October row is now present in the CSV, so the artifact is resolved
   in the data rather than requiring reconstruction.
2. **Provincial factors are anchored on two-week geometric means**, not on the single-week ratio,
   because the single-week ratios have alternated in three consecutive rounds (§4f). Ituri's
   two-week geometric mean is √(0.855 × 1.086) = **0.964**; North Kivu's is √(1.182 × 0.951) =
   **1.060**.
3. **Intervals narrowed again** from σ 0.185 / 0.25 / 0.315 / 0.38 to **0.175 / 0.235 / 0.285 /
   0.335**, on measured grounds: ensemble dispersion 0.0763 → **0.0373**, three independent
   third-party reproductions, three consecutive stable weekly totals, and a clean 7-day bridge at +1
   instead of an 8-day one.
4. **The death-ratio path is lowered substantially**, from 0.489 → 0.495 to **0.470 → 0.473**,
   because the realised Sunday-week ratio was **0.4547**, the 21-day pooled ratio is **0.4721**, the
   community-death share fell again (64.4 % → **61.1 %**), and the provincial mix shifted *toward*
   Ituri (cumulative CFR 46.2 %) and away from North Kivu — reversing the direction of last run's
   mix argument.

## 3. Frame

* **Day-of-week, re-verified from first principles.** 2024-01-01 was a Monday; 2024 is a leap year
  (366 mod 7 = 2) → 2025-01-01 Wednesday; 2025 = 365 d (mod 7 = 1) → **2026-01-01 Thursday**.
  Day-of-year of 2026-10-18 = 31+28+31+30+31+30+31+31+30+18 = **291**; (291−1) mod 7 = 290 mod 7 = 3;
  Thursday + 3 = **Sunday**, so the anchor is a Sunday ✓. 2026-10-20 has doy 293; 292 mod 7 = 5 →
  **Tuesday** ✓ (forecast_date). Horizon Sundays: 2026-10-25 doy 298, 297 mod 7 = 3 ✓;
  2026-11-01 doy 305, 304 mod 7 = 3 ✓; 2026-11-08 doy 312, 311 mod 7 = 3 ✓; 2026-11-15 doy 319,
  318 mod 7 = 3 ✓. Corroboration: WHO external situation reports carry data "as of" 13 and
  20 September and 4 October (doy 256, 263, 277 — remainder 3 each), all Sundays ✓.
* **Anchor.** `anchor_date` = **2026-10-18**, the latest date on or before the cutoff on which the
  DRC series reports cumulative confirmed cases or deaths (it is the CSV's last row and is complete
  for both metrics). `anchor` = **9,552 confirmed cases** and **4,602 confirmed deaths**. Supporting
  detail at that date: crude CFR 4602/9552 = **48.179 %**, printed as 48.2 % ✓; recoveries **2,550**;
  **937 patients in isolation**; **66 of 178 health zones (37.1 %) in eight provinces**.
* **Horizons** (the first four Sundays strictly after 2026-10-20): **+1 = 2026-10-25,
  +2 = 2026-11-01, +3 = 2026-11-08, +4 = 2026-11-15**, with `days_from_anchor` = **7 / 14 / 21 / 28**.
* **Bridging interval.** Because the anchor is itself a Sunday, **`new` at +1 spans a clean 7 days
  (19–25 October inclusive)** — no bridge adjustment is needed this run, unlike the 8-day and 9-day
  bridges of the last two runs. +2/+3/+4 likewise span 7 days each (26 Oct – 1 Nov, 2–8 Nov,
  9–15 Nov). Note that 19 and 20 October have already occurred in real time but **no value for either
  exists anywhere in this repository**, so they are forecast like the rest.
* **Country.** DRC only. Uganda is `ended` (last confirmed case 2026-06-21); France, Germany and
  Kenya are single exported/medevac records with no in-country chain. Haut-Uélé, Tshopo, Bas-Uélé,
  Sud-Ubangi, **Nord-Ubangi (new, 16 October)** and South Kivu are DRC transmission settings with no
  independent series in the repo and sit inside the national total.

## 4. The arithmetic

### 4a. Weekly-new confirmed

**Sunday-to-Sunday 7-day differences** (the anchor is a Sunday, so these are the natural windows and
they align exactly with the forecast horizons):

| 7 days ending (Sun) | Cases | cases/day | Deaths | deaths/day | death:case |
|---|---|---|---|---|---|
| 2026-09-06 | 6686−6186 = **500** | 71.4 | 3226−3007 = **219** | 31.3 | 0.4380 |
| 2026-09-13 | 7258−6686 = **572** | 81.7 | 3510−3226 = **284** | 40.6 | 0.4965 |
| 2026-09-20 | 7733−7258 = **475** | 67.9 | 3732−3510 = **222** | 31.7 | 0.4674 |
| 2026-09-27 | 8116−7733 = **383** | 54.7 | 3924−3732 = **192** | 27.4 | 0.5013 |
| 2026-10-04 | 8603−8116 = **487** | 69.6 | 4148−3924 = **224** | 32.0 | 0.4600 |
| 2026-10-11 | 9066−8603 = **463** | 66.1 | 4381−4148 = **233** | 33.3 | 0.5032 |
| **2026-10-18** | 9552−9066 = **486** | **69.4** | 4602−4381 = **221** | **31.6** | **0.4547** |

Week-on-week case ratios: 1.144, 0.830, 0.806, 1.272, 0.951, **1.050**.
Week-on-week death ratios: 1.297, 0.782, 0.865, 1.167, 1.040, **0.948**.

**The 7-day rolling case total, day by day** (`cum(t) − cum(t−7)`), 28 September → 18 October
(10-07/10-08 supplied from SitReps N°146/N°147 as in §1a(ii)):

398, 404, 410, 430, 453, 477, 487, 494, **504 (6 Oct)**, 487, 469, 472, **434 (10 Oct)**, 463, 479,
484, 490, **503 (15 Oct)**, 501, 477, 486.

Read: the 434 of 10 October was the artifact trough (the 102 of 3 October leaving the window), not a
real decline. Since then the rolling total has run **463–503** and sits at **486**. Over the three
full Sunday weeks the series has moved 487 → 463 → 486 — **a plateau, not a trend**.

**The 7-day rolling death total**, same period: 213, 224, 224, 223, 224, 233, **235 (9 Oct)**, 222,
233, 232, 236, 236, 235, 221, 225, **221 (18 Oct)** — flat at 221–236 for three weeks.

### 4b. Where the flat national line comes from — the structural decomposition

Both windows are clean 7-day Sunday weeks exactly 7 days apart, so the per-window ratio **is** the
weekly factor (no midpoint correction is needed this run).

| Province | 5–11 Oct | per day | **12–18 Oct** | per day | weekly ratio | share of last 7 d |
|---|---|---|---|---|---|---|
| **Ituri** | **245** | 35.00 | **266** | **38.00** | **1.086** | **54.6 %** |
| **North Kivu** | **182** | 26.00 | **173** | **24.71** | **0.951** | **35.5 %** |
| Haut-Uélé | **24** | 3.43 | **32** | 4.57 | 1.333 | 6.6 % |
| Tshopo | **9** | 1.29 | **14** | 2.00 | 1.556 | 2.9 % |
| Bas-Uélé / Nord-Ubangi | **3** | 0.43 | **2** | 0.29 | 0.667 | 0.4 % |
| **National (prov. sum)** | **463** | 66.14 | **487** | **69.57** | **1.052** | 100 % |

**Read: the composition flipped sign from last week in both major provinces.** Last run measured
Ituri **0.855** and North Kivu **1.182**; this run measures Ituri **1.086** and North Kivu **0.951**.
Two-week geometric means: Ituri √(0.855 × 1.086) = √0.928530 = **0.9636**; North Kivu
√(1.182 × 0.951) = √1.124082 = **1.0602**. Those two numbers — not the single-week ratios — are the
honest estimate of the provincial trends, and they are the inputs to §4f.

The genuine growth signal is in the **small provinces**: Haut-Uélé 24 → 32 and Tshopo 9 → 14, now
9.4 % of the national flow between them, plus Nord-Ubangi entering on 16 October as the eighth
province.

### 4c. Is the plateau real, or a reporting artifact? (the discriminating test)

**Laboratory denominators, read day by day from `npi_summary.json`.**

*National:*

| Window | Samples | Positives | Samples/day | Positivity |
|---|---|---|---|---|
| 27 Sep – 2 Oct (6 d) | 2,227 | 375 | 371.2 | **16.84 %** |
| 4 – 10 Oct (7 d) | 2,824 | 434 | 403.4 | **15.37 %** |
| 5 – 11 Oct (7 d) | 311+523+393+390+431+445+423 = **2,916** | **463** | **416.6** | **15.88 %** |
| **12 – 18 Oct (7 d)** | 419+394+506+462+455+411+500 = **3,147** | **485** | **449.6** | **15.41 %** |

Arithmetic: 419+394 = 813; +506 = 1319; +462 = 1781; +455 = 2236; +411 = 2647; +500 = **3,147**;
3147/7 = **449.57**. Positives 79+68+65+71+65+40+97 = **485**; 485/3147 = **15.411 %**.
(The 485 lab positives vs 487 provincial cases is the two Nord-Ubangi cases of 16 October — §1a(v).)

Decomposition of the national weekly ratio: 449.6/416.6 = **1.0792** (denominator) × 15.411/15.878 =
**0.9706** (positivity) = **1.0475**, against the measured provincial-sum ratio of **1.052** — the
0.4 % residual is the Nord-Ubangi cases. **The flat-to-slightly-rising reported count is entirely a
testing-volume effect; on a constant denominator the count fell ~2.9 % in the week.**

*Ituri:*

| Window | Samples | Positives | Samples/day | Positivity |
|---|---|---|---|---|
| 5 – 11 Oct | 146+221+175+139+218+198+239 = **1,336** | **245** | 190.9 | **18.34 %** |
| **12 – 18 Oct** | 227+196+244+270+155+165+202 = **1,459** | **266** | **208.4** | **18.23 %** |

**Ituri's +8.6 % is pure denominator: samples/day +9.2 % on flat positivity.** On a constant
denominator Ituri was **flat (0.994)**, not growing.

*North Kivu:*

| Window | Samples | Positives | Samples/day | Positivity |
|---|---|---|---|---|
| 5 – 11 Oct | 116+265+180+180+156+220+132 = **1,249** | **182** | 178.4 | **14.57 %** |
| **12 – 18 Oct** | 141+157+216+128+239+185+247 = **1,313** | **173** | **187.6** | **13.18 %** |

**North Kivu fell on both legs' net: samples/day +5.1 % yet reported cases −4.9 %, with positivity
down 9.5 % relative.** On a constant denominator NK fell ~9.5 %.

**Verdict.** For the second consecutive week the configuration is **rising sample volume with falling
positivity on a flat reported count** — the signature of detection gaining slightly on a flat or
gently easing epidemic. The national positivity path is **16.84 % → 15.88 % → 15.41 %**.

**Counter-evidence that stops me projecting a decline.**
1. **Ituri's hospital census is rising fast**: 380 patients / 37.0 % occupancy (16 Oct) → 393 / 38.0 %
   (17 Oct) → **429 / 41.0 %** (18 Oct), with **104 admissions against 68 exits** on 18 October and
   **59 critically ill**. A rising census is a leading indicator against an Ituri decline.
2. **Contact lists are growing**: 33,125 contacts to follow (16 Oct) → **35,162** (17 Oct).
3. **Geography is still expanding**: Wapinda (Nord-Ubangi) on 16 October makes **eight provinces** and
   **66 of 178 zones**; 7 confirmed cases in a school setting at Mangina (Beni), 19 October.
4. **WHO's 15 October assessment**: declines in some zones but **no durable fall in transmission at
   national level**.
5. **North Kivu is at 87.6 % bed occupancy** with 20 % of its patients cared for outside Ebola-equipped
   structures — admission-based detection is capped there, which suppresses rather than inflates its
   count.
6. **The twelve-round record** shows that extrapolating the last window's direction is this
   forecaster's dominant failure mode, in both directions.

**Counter-evidence that stops me projecting renewed growth.**
1. **The positivity/denominator test above**, nationally and in both major provinces, two weeks running.
2. **Community deaths fell again**: 18+20+22+18+18+9+30 = **135 of 221 (61.1 %)** over 12–18 October,
   against 64.4 % the previous week and 70.4 % the week before.
3. **Contact follow-up at 79–80 %** nationally (from 73.1 % on 2 October), with Ituri recovering
   69.9 % → 76.3 % between 16 and 17 October.
4. **Recoveries accelerating**: 2,356 (10 Oct) → **2,550** (18 Oct) = +194 in 8 days = **24.3/day**,
   up from 17.9/day.
5. **North Kivu's provincial restrictions from 19 October** — the 'Stop Ebola' shutdown day across
   Beni, Butembo, Oicha, Lubero-centre and Kasindi-Lubiriha, with gatherings suspended and movement
   with Ituri limited. Any *transmission* effect of such measures arrives after roughly 1.5–2
   generation intervals (US CDC: average interval between cases 10–16 days), i.e. at +3/+4 at the
   earliest, and the repo's own reporting records divided compliance and inconsistent enforcement.
6. **Vaccination cannot be credited.** Cumulative coverage in the two epicentre provinces is
   **Ituri 1,120 (15 Oct)** and **North Kivu 322 of a 7,105 Beni sub-target by 18 October** against a
   provincial target of 36,070; Haut-Uélé 503; Bas-Uélé 1,500 of 13,202 with stock exhausted. It is
   frontline-worker targeted, and the in-repo evidence is that WHO recommends ERVEBO for BVD only
   within a research protocol and that efficacy against BVD in humans is unknown. **No vaccine effect
   enters the median**; it supports P05–P20 at +3/+4 only. The Ituri trials (EBO-PEP, Partners,
   Oracle, TUMAINI preparations; 57 persons briefed at Rwampara) are research-scale and likewise
   excluded from the median.

**A new, genuinely two-sided risk: the partner ban.** On 15–16 October the Health Minister barred
**72 of 97 implementing structures** from field operations pending financial accreditation, after a
joint Africa CDC–government verification traced only ~US$200 m of ~US$962 m. No source in the repo
assesses the operational consequence, and none names the organisations or the share of field activity
they represent. Because the entire flat reported line currently rests on a **testing ramp**
(371 → 403 → 450 samples/day) whose binding constraint is **sample collection in the field**, a
removal of three-quarters of implementing structures is a direct threat to the reported count — and,
separately, a threat to transmission control that would raise it later. This risk is not present in
the historical weekly-ratio series, and it is the single largest reason the +2…+4 intervals are set
above their mechanical widths (§4h).

### 4d. Central growth — an ensemble of ten

All computed here, by hand, from in-repo data.

| # | Framing | g/week |
|---|---|---|
| 1 | Log-linear fit to the 7-day rolling total, **21 days** (28 Sep – 18 Oct), slope +0.0079826/day | **1.057** |
| 2 | Log-linear fit to the 7-day rolling total, **14 days** (5 – 18 Oct), slope +0.0010446/day | **1.007** |
| 3 | Log-linear fit to the 7-day rolling total, **7 days** (12 – 18 Oct), slope +0.0013066/day | **1.009** |
| 4 | Log-linear fit to seven **Sunday** weeks 500, 572, 475, 383, 487, 463, 486, slope −0.0172528/wk | **0.983** |
| 5 | Non-overlapping **14-day blocks**: 870 (21 Sep–4 Oct) → 949 (5–18 Oct), ratio 1.090805 over 2 wk | **1.044** |
| 6 | Last **Sunday-week ratio** 463 → 486 | **1.050** |
| 7 | **Two-week geometric mean** of the last two Sunday-week ratios √(0.950719 × 1.049676) | **0.999** |
| 8 | **Structural**, provincial weekly ratios × current shares (§4b) | **1.066** |
| 9 | Non-overlapping **28-day blocks**: 2,149 (24 Aug–20 Sep) → 1,819 (21 Sep–18 Oct), ratio 0.846440 over 4 wk | **0.959** |
| 10 | **Constant-denominator proxy**: positivity ratio 15.411/15.878 = 0.970588 over exactly 7 d | **0.971** |

Worked arithmetic for #1: n = 21, x = 0…20, x̄ = 10, Σ(x−x̄)² = 2 × 385 = **770**; rolling totals
398, 404, 410, 430, 453, 477, 487, 494, 504, 487, 469, 472, 434, 463, 479, 484, 490, 503, 501, 477,
486, with logs 5.986452, 6.001415, 6.016158, 6.063786, 6.115893, 6.167516, 6.188264, 6.202536,
6.222576, 6.188264, 6.150603, 6.156979, 6.073045, 6.137726, 6.171701, 6.182085, 6.194405, 6.220590,
6.216606, 6.167516, 6.186208. Positive-side Σ(x−x̄)y = **340.126608**, negative-side **333.980039**;
difference **+6.146569**; slope = 6.146569/770 = **+0.00798256**/day; ×7 = +0.0558779 →
g = e^(0.0558779) = **1.0575**.
Worked arithmetic for #2: n = 14, Σ(x−x̄)² = **227.5**; Σ(x−x̄)y = 151.723474 − 151.485830 =
**+0.237644**; slope = +0.00104459/day; ×7 = +0.0073121 → g = **1.0073**.
Worked arithmetic for #3: n = 7, Σ(x−x̄)² = **28**; Σ(x−x̄)y = 37.110262 − 37.073678 = **+0.036584**;
slope = +0.00130657/day; ×7 = +0.009146 → g = **1.0092**.
Worked arithmetic for #4: x̄ = 3, Σ(x−x̄)² = 28; Σ(x−x̄)y = 37.022340 − 37.505417 = **−0.483077**;
slope = −0.01725275/week → g = e^(−0.0172528) = **0.9829**.
Worked arithmetic for #5: 9552 − 8603 = **949**; 8603 − 7733 = **870**; 949/870 = 1.090805;
√1.090805 = **1.04442**.
Worked arithmetic for #8: Ituri 266/245 = 1.085714, NK 173/182 = 0.950549, HU 32/24 = 1.333333,
Tshopo 14/9 = 1.555556, other 2/3 = 0.666667; shares 266/487 = 0.546201, 173/487 = 0.355236,
32/487 = 0.065708, 14/487 = 0.028747, 2/487 = 0.004107. Weighted:
0.593018 + 0.337669 + 0.087611 + 0.044718 + 0.002738 = **1.06575**.
Worked arithmetic for #9: 9552 − 7733 = **1,819**; 7733 − 5584 = **2,149**; 1819/2149 = 0.846440;
ln = −0.166717; /4 = −0.041679 → e^(−0.041679) = **0.95918**.
Worked arithmetic for #10: 15.411/15.878 = **0.970588** over exactly 7 days → g = **0.9706**.

Sorted: 0.959, 0.971, 0.983, 0.999, **1.007, 1.009**, 1.044, 1.050, 1.057, 1.066.
**Median of the ten = 1.008; mean = 1.0145.** Dispersion of the logs: mean +0.0137686,
Σ squared deviations 0.0125386, variance (n−1 = 9) 0.0013932 → **SD = 0.0373 per week**, against
0.0763 last run and 0.1240 the run before. **The estimators now agree that the curve is flat; what
they disagree about is a range of roughly ±4 %/week.**

### 4e. The level, and why there is no truncation correction this run

Daily confirmations 12–18 October: 79, 68, 65, 71, 67, **40**, **97**. The 40/97 pair on 17–18 October
looks like a split across a reporting boundary: together 137 over two days = **68.5/day** against the
week mean of **69.4/day**, so the pair is unremarkable in aggregate and **no trimming is warranted**.
There is also no evidence of right-truncation on the anchor day: 18 October reported the **highest**
count of its week (97, at 19.4 % positivity on 500 samples, the second-highest sample day of the
week). Sunday values over the last three weeks were 59 (4 Oct), 88 (11 Oct), 97 (18 Oct) against week
means of 69.6, 66.1, 69.4 — factors 0.85, 1.33, 1.40, far too volatile to carry explicitly, but with
no downward tilt.

Three readings of the current level: last clean Sunday week **486**, three-week mean
(487+463+486)/3 = **478.7**, last-seven-days mean of the rolling total (479+484+490+503+501+477+486)/7
= **488.6**, 14-day mean 949/2 = **474.5**. I use **r₀ = 484/week (69.1/day)** — the last observed
week trimmed by 0.4 %, acknowledging that 486 sits at the top of the three-week range (463–487).

**This is the explicit correction of last run's error** (§2): no artifact-driven downward level
adjustment is applied, because the 3 October artifact is now resolved in the data (the row is present
and equals the reconstruction) and no comparable artifact is present in the 12–18 October window.

### 4f. Central path for cases

Base week (12–18 Oct): **487** by provincial sum = Ituri **266** (54.6 %), North Kivu **173**
(35.5 %), Haut-Uélé **32** (6.6 %), Tshopo **14** (2.9 %), Bas-Uélé/Nord-Ubangi **2** (0.4 %).
Check: 266 + 173 + 32 + 14 + 2 = 487 ✓.

Weekly factors applied province by province, then the whole path scaled by **484/487 = 0.993840** to
put it on the CSV-consistent level (§4e):

| Block | Ituri (g) | North Kivu (g) | Haut-Uélé (g) | Tshopo (g) | Other (g) | Raw total | **× 0.99384** |
|---|---|---|---|---|---|---|---|
| observed 12–18 Oct | 266.00 | 173.00 | 32.00 | 14.00 | 2.00 | **487** | 484 (level) |
| B1 (19–25 Oct) | 266.00 (1.00) | 174.73 (1.01) | 35.20 (1.10) | 15.68 (1.12) | 2.50 (1.25) | 494.11 | **491.07** |
| B2 (26 Oct–1 Nov) | 263.34 (0.99) | 174.73 (1.00) | 36.96 (1.05) | 16.62 (1.06) | 2.88 (1.15) | 494.53 | **491.48** |
| B3 (2–8 Nov) | 258.07 (0.98) | 172.98 (0.99) | 37.70 (1.02) | 16.95 (1.02) | 3.11 (1.08) | 488.81 | **485.80** |
| B4 (9–15 Nov) | 250.33 (0.97) | 169.52 (0.98) | 37.70 (1.00) | 16.95 (1.00) | 3.20 (1.03) | 477.70 | **474.76** |

Because the anchor is a Sunday, **each block is exactly one horizon window**: B1 = +1, B2 = +2,
B3 = +3, B4 = +4. Rounding, and taking +1 = +2 where the two are within 0.4 of each other:

| Horizon | window | median new cases |
|---|---|---|
| +1 (to 25 Oct) | 19–25 Oct (7 d) | **491** |
| +2 (to 1 Nov) | 26 Oct – 1 Nov (7 d) | **491** |
| +3 (to 8 Nov) | 2–8 Nov (7 d) | **486** |
| +4 (to 15 Nov) | 9–15 Nov (7 d) | **475** |

Cumulative: 9552 + 491 = **10,043**; +491 = **10,534**; +486 = **11,020**; +475 = **11,495**.
**The median crosses 10,000 reported confirmed cases during the +1 week** (9552 + 448 = 10,000, i.e.
around 23 October on the median path).

Implied weekly ratios off r₀ = 484: 491/484 = **1.0145**, 491/491 = **1.0000**, 486/491 = **0.9898**,
475/486 = **0.9774**. Product = 1.0145 × 1.0000 × 0.9898 × 0.9774 = **0.98146**; four-week geometric
mean e^(ln 0.98146 / 4) = e^(−0.004677) = **0.99533** — essentially flat, sitting between the
ensemble median (1.008) and the constant-denominator estimator (0.971).

**The judgment calls, named.**
* **Ituri 1.00 → 0.97.** Ituri's measured single-week ratio is **1.086**, but §4c shows the whole of
  it is denominator (samples/day +9.2 %, positivity flat at 18.2 %), and the two-week geometric mean
  is **0.964**. I set it flat at +1 and fade it 1–3 %/week thereafter — i.e. I damp the measured
  +8.6 % all the way to 0 % at +1. *For flat-to-down:* the constant-denominator reading is 0.994;
  the two-week geometric mean is 0.964; Ituri's cumulative share fell 74.1 % → **73.2 %**; contact
  follow-up in Ituri recovered to 76.3 %. *Against:* the census rose 380 → 393 → **429** with 104
  admissions against 68 exits on 18 October and 59 critically ill; 44 cases at **28.4 % positivity**
  on only 155 samples on 16 October. **If Ituri's measured 1.086 is the truth, the realisation lands
  in the upper half of the band** — this is the largest single source of width.
* **North Kivu 1.01 → 0.98.** NK's measured ratio is **0.951**, but its two-week geometric mean is
  **1.060** and its 18 October day alone was 48 cases (up from 9 on 17 October), so I do not read its
  week as a decline. Holding it ~flat with a mild fade reflects: bed occupancy **87.6 %** capping
  admission-based detection; school clusters at Mangina; decontamination teams assaulted at Beni on
  18 October; against which the 19 October restrictions and the falling positivity (14.57 % →
  13.18 %) argue for the fade at +3/+4.
* **Haut-Uélé 1.10 → 1.00 and Tshopo 1.12 → 1.00.** Measured 1.333 and 1.556 off bases of 32 and 14.
  These are the clearest growth signal in the data (together 9.4 % of the national flow, up from
  7.1 %), but the bases are small and volatile, so both are damped hard toward 1 and faded to 1 by +4.
* **Other (Bas-Uélé/Nord-Ubangi) 1.25 → 1.03.** Nord-Ubangi entered on 16 October with 2 cases in
  Wapinda; a newly seeded province normally grows from near zero. The base is 2, so this moves the
  national total by under 2 cases at any horizon.
* **No turning point is imposed.** The path is a plateau with a late fade; the band spans a resumed
  decline (P05–P25) and renewed growth (P75–P95).

**Benchmark checks.**
(a) Implied Rt with the US CDC-cited **average interval between cases of 10–16 days** (mid-point
13 d): first week r = ln(1.0145)/7 = 0.014396/7 = **0.0020566/day** → Rt = e^(0.0020566 × 13) =
**1.027**; over +2…+4 the geometric weekly factor is (475/491)^(1/3) = e^(−0.011045) = 0.98902 →
r = −0.0015773/day → Rt = **0.980**. The median sits **just above 1 now and just below 1 later** —
the right statement for a three-week plateau, and far below the US CDC R0 of 2.51.
(b) **P05 implies Rt ≈ 0.77** (four-week weekly factor (274/484)^(1/4) = 0.8674), inside the 2007
Uganda BDBV post-intervention credible interval (0.50, 0.17–1.15); **P95 implies Rt ≈ 1.28**
(weekly factor (824/484)^(1/4) = 1.1423), below the 2007 pre-control Rt of 1.55.
(c) Median daily rate runs **70.1/day at +1 to 67.9/day at +4**, against **69.4/day observed** in the
anchor week and 68.4/day over the last three weeks.
(d) Throughput: the median 491/week = 70.1/day implies **15.6 % positivity** at the observed
449.6 samples/day — i.e. the median is "the current testing volume, the current positivity". The
**P95 at +4 of 824/week = 117.7/day** would require ~26 % positivity at the current volume, high but
below observed single-day values (national 20.8 % on 11 October; Ituri 28.4 % on 16 October) and far
inside the network's stated >4,700 samples/day capacity. The **P05 at +4 of 274/week = 39.1/day**
implies ~8.7 % positivity, just below the observed national low of 9.1 % (25 September) — or,
equivalently, a collapse in sample collection of the kind the partner ban could cause. Both tails are
attainable.
(e) At Africa CDC's ~3× under-ascertainment (IHR EC 3–4×) the +4 median cumulative maps to
**≈ 34,500 true cases** (34,500–46,000). Context only; this forecast is of reported counts.

### 4g. Deaths and CFR

Same-window new deaths / new cases on Sunday 7-day windows (§4a): 0.4380, 0.4965, 0.4674, 0.5013,
0.4600, 0.5032, **0.4547**. Seven-week mean **0.4744**.
Trailing 14-day 454/949 = **0.4784**; 21-day 678/1436 = **0.4721**; 28-day 870/1819 = **0.4783**.

Crude cumulative CFR: 48.295 % (10 Oct) → **48.179 % (18 Oct)**, printed as 48.2 % in SitRep N°157 ✓.
Resolved-case CFR: 4602/(4602+2550) = **64.35 %**, down from 64.79 % on 10 October.
Recoveries 2,356 → **2,550** in eight days = **24.3/day**, up from 17.9/day.

**Four forces, and where they now point.**
* **Down — the community-death share fell for a third week.** Community deaths confirmed by
  post-mortem swab were **18+20+22+18+18+9+30 = 135 of 221 (61.1 %)** over 12–18 October, against
  **64.4 %** (4–10 Oct) and **70.4 %** (27 Sep–3 Oct). For community deaths the lag is zero (death
  confirmation *is* case confirmation), so a falling community share mechanically lowers the
  same-window ratio. Intra-CTE deaths were 86 of 221 (38.9 %), up from 35.6 %.
* **Down — the provincial mix reversed direction.** North Kivu's share of confirmed cases fell
  **43.1 % → 35.5 %** while Ituri's rose **48.8 % → 54.6 %**, and Ituri's cumulative CFR is
  3217/6960 = **46.22 %**, *below* the national 48.18 %. The mix argument that pushed the ratio *up*
  last run now pushes it **down**.
* **Down — case management is improving on the margin.** Resolved-case CFR 64.79 % → **64.35 %**;
  recoveries 17.9 → **24.3/day**; Ituri exits 101 (17 Oct) and 68 (18 Oct), NK exits 62 and 95.
* **Up — capacity and governance risk.** NK at **87.6 %** occupancy with 20 % of patients outside
  Ebola-equipped structures; 59 critically ill in Ituri on 18 October; **72 of 97 implementing
  structures barred from field operations** from 15 October, which could degrade case management at
  +2…+4.
* **Neutral — the lag.** On a flat case curve the same-window ratio is approximately unbiased; the
  38.9 % intra-CTE fraction carries a genuine ~one-week lag whose effect on a flat curve is < 0.005.

**Central same-window ratio path 0.470, 0.471, 0.472, 0.473** — just below the 21-day pooled 0.4721
and the seven-week mean 0.4744, above the single realised week 0.4547, with only a token upward drift
for the capacity/governance risk. This is a substantial reduction from last run's 0.489 → 0.495 path
and reverses the direction of its drift argument.

* +1: 0.470 × 491 = 230.77 → **231**; cumulative 4602 + 231 = **4,833**
* +2: 0.471 × 491 = 231.26 → **231**; cumulative **5,064**
* +3: 0.472 × 486 = 229.39 → **229**; cumulative **5,293**
* +4: 0.473 × 475 = 224.68 → **225**; cumulative **5,518**

Implied crude cumulative CFR: 4833/10043 = **48.12 %**, 5064/10534 = **48.07 %**, 5293/11020 =
**48.03 %**, 5518/11495 = **48.00 %** — easing **0.18 points** from the observed 48.179 %, consistent
with a falling same-window ratio, and far below the 64.35 % resolved-case figure. Implied deaths/day
at +1 = 231/7 = **33.0**, against the observed **31.6/day**. Increment CFR over the four weeks
**916/1,943 = 47.1 %**, inside both the in-repo historical BDBV **25–51 %** band and this outbreak's
own observed seven-week weekly range (0.4380–0.5032).

*Lag treatment.* Deaths are modelled off same-window cases rather than lagged cases because **61.1 %
of confirmed deaths in this series are community deaths confirmed by post-mortem swab**, for which
the lag is zero. The remaining 38.9 % carry a real lag, which on a flat curve is negligible in
aggregate.

*Where the data were too thin:* **I could not decompose this week's deaths by province.** The sitreps
give intra-CTE deaths by province on only one of the seven days (18 October: 6 Ituri, 4 North Kivu,
1 Haut-Uélé) and never the community deaths by province, so no provincial death:case ratios are
computable for 12–18 October. The mix argument therefore rests on *cumulative* provincial CFRs
(Ituri 46.22 % against a national 48.18 %) plus the case-share shift, which is weaker evidence than a
direct computation — a further reason the ratio drift is set at only +0.001/week.

### 4h. Intervals — coherent percentile paths and the dependence assumed

**Dependence.** The dominant uncertainty is about the **regime** — whether the testing ramp
(371 → 403 → 450 samples/day) continues, stalls or reverses; whether the removal of 72 of 97
implementing structures cuts sample collection; whether Ituri's rising hospital census converts into
rising confirmations; whether North Kivu's restrictions bite. Regimes persist across weeks;
week-to-week counting noise is small by comparison (491 cases/week implies a Poisson CV of ~4.5 %).
I therefore assume the four weekly increments are **perfectly positively dependent through a single
latent draw**: for a standard normal draw z,

`new(+h) = median(+h) × e^(σ_h z)` with `σ = 0.175, 0.235, 0.285, 0.335`,
`deaths(+h) = new(+h) × ratio(+h)` with `ratio(+h) = median_ratio(+h) × e^(ρ_h z)`,
`ρ = 0.040, 0.047, 0.054, 0.061` (same z — an upside case path is a detection-degraded,
community-death-heavy path and therefore carries a higher death:case ratio).

Each reported percentile is therefore **one internally consistent scenario path** in which a path
that is low at +1 stays low at +2…+4. Consequently `cumulative = anchor + Σ new` holds **exactly at
every percentile**, and in particular the +1 cumulative quantile equals anchor + the matching +1 new
quantile. This is the *widest* coherent choice for the cumulative (perfect dependence maximises the
sum's spread).

**Calibrating the width.** Week-on-week ratios of Sunday-ending 7-day windows (6 ratios): 1.144,
0.830, 0.806, 1.272, 0.951, 1.050. Logs 0.134531, −0.185801, −0.215278, 0.240153, −0.050553,
0.048500; mean −0.0047413; Σ squared deviations 0.1614115; variance (n−1 = 5) 0.0322823 →
**SD = 0.1797 per week**. But two of the six ratios (0.806 and 1.272) are the mechanical shadow of
the 3 October reporting artifact and contribute **65 %** of that sum of squares; excluding that pair
gives SD = **0.1376**. I take a blended realised weekly log-SD of **0.165**.
Trend uncertainty from the ten ensemble g values of §4d: **SD = 0.0373 per week**.
Mechanical combination at horizon h = √(0.165² + (h × 0.0373)²) = **0.169, 0.181, 0.199, 0.222**.

**Delivered spreads: σ = 0.175, 0.235, 0.285, 0.335** at +1…+4 — at +1 marginally *above* the
mechanical value, and at +2…+4 materially above it. At +1 I do not narrow below the mechanical figure
because the 19 October 'Stop Ebola' shutdown falls inside the window and its net effect on reported
counts (suppression on the day, possible catch-up after) is unknown, and because 19–20 October have
occurred but are unreported anywhere in the repo. At +2…+4 I go well above the mechanical value for
three live regime risks that are *not* in the historical ratio series: **the barring of 72 of 97
implementing structures from field operations**, **North Kivu's new movement and gathering
restrictions**, and **continuing geographic expansion into an eighth province**. The rolling-origin
evaluation finding that **21 days, not 28, is the longest routine horizon supportable** is the
explicit reason I do not narrow +3/+4 as far as the mechanical figure.

A one-week 50 % interval at +1 is ×e^(±0.6745 × 0.175) = ×0.8887 to ×1.1253 and a 90 % interval
×e^(±1.645 × 0.175) = ×0.7499 to ×1.3334; on a +1 median of 491 that is **436–553 (50 %)** and
**368–655 (90 %)**.

| Path | +1 increment | implied four-week weekly g | death:case | Scenario |
|---|---|---|---|---|
| **P05** | 368 | 0.867 | 0.4538 → 0.4452 | The testing ramp stalls or reverses — the partner ban removes field capacity; the constant-denominator signal (0.971/week, two-week 0.961) is the truth and now shows through in the reported count; NK's restrictions bite; community-death share keeps falling; zones keep crossing 42 days case-free |
| **P25** | 436 | 0.925 | 0.4612 → 0.4575 | The medium-window estimators (#9 0.959, #10 0.971, #4 0.983) are the trend: a steady ~7 %/week decline resumes once the testing ramp plateaus |
| **P50** | 491 | 0.995 | 0.4700 → 0.4730 | The reported curve stays on its three-week plateau near 475–491/week: Ituri flat then easing, North Kivu flat then easing, Haut-Uélé/Tshopo growing off small bases, Nord-Ubangi seeding |
| **P75** | 553 | 1.070 | 0.4790 → 0.4891 | The short-window and structural estimators (#8 1.066, #1 1.057, #6 1.050, #5 1.044) are closer to right: Ituri's rising census (380 → 429) converts into rising confirmations, Haut-Uélé and Tshopo keep doubling off small bases, NK's Mangina school cluster propagates |
| **P95** | 655 | 1.142 | 0.4895 → 0.5115 | Renewed growth in reported terms: the partner ban degrades control faster than it degrades detection; Beni/Butembo resistance escalates (teams assaulted 18 October); NK bed saturation pushes care outside Ebola structures and post-mortem confirmation rises; **plus a possible retrospective reconciliation** (every documented revision in this series has been upward) |

**Case increments and cumulatives (19 quantiles).** Increment = 491/491/486/475 × e^(σ_h z) with
z = −1.6449, −1.2816, −1.0364, −0.8416, −0.6745, −0.5244, −0.3853, −0.2533, −0.1257, 0, +0.1257,
+0.2533, +0.3853, +0.5244, +0.6745, +0.8416, +1.0364, +1.2816, +1.6449.

| | +1 | +2 | +3 | +4 | cum +1 | cum +2 | cum +3 | cum +4 |
|---|---|---|---|---|---|---|---|---|
| lo90 (P05) | 368 | 334 | 304 | 274 | 9,920 | 10,254 | 10,558 | 10,832 |
| lo80 (P10) | 392 | 363 | 337 | 309 | 9,944 | 10,307 | 10,644 | 10,953 |
| lo70 (P15) | 410 | 385 | 362 | 336 | 9,962 | 10,347 | 10,709 | 11,045 |
| lo60 (P20) | 424 | 403 | 382 | 358 | 9,976 | 10,379 | 10,761 | 11,119 |
| lo50 (P25) | 436 | 419 | 401 | 379 | 9,988 | 10,407 | 10,808 | 11,187 |
| lo40 (P30) | 448 | 434 | 419 | 398 | 10,000 | 10,434 | 10,853 | 11,251 |
| lo30 (P35) | 459 | 448 | 435 | 417 | 10,011 | 10,459 | 10,894 | 11,311 |
| lo20 (P40) | 470 | 463 | 452 | 436 | 10,022 | 10,485 | 10,937 | 11,373 |
| lo10 (P45) | 480 | 477 | 469 | 455 | 10,032 | 10,509 | 10,978 | 11,433 |
| **median** | **491** | **491** | **486** | **475** | **10,043** | **10,534** | **11,020** | **11,495** |
| hi10 (P55) | 502 | 506 | 504 | 495 | 10,054 | 10,560 | 11,064 | 11,559 |
| hi20 (P60) | 513 | 521 | 522 | 517 | 10,065 | 10,586 | 11,108 | 11,625 |
| hi30 (P65) | 525 | 538 | 542 | 540 | 10,077 | 10,615 | 11,157 | 11,697 |
| hi40 (P70) | 538 | 555 | 564 | 566 | 10,090 | 10,645 | 11,209 | 11,775 |
| hi50 (P75) | 553 | 575 | 589 | 595 | 10,105 | 10,680 | 11,269 | 11,864 |
| hi60 (P80) | 569 | 598 | 618 | 630 | 10,121 | 10,719 | 11,337 | 11,967 |
| hi70 (P85) | 589 | 626 | 653 | 672 | 10,141 | 10,767 | 11,420 | 12,092 |
| hi80 (P90) | 614 | 664 | 700 | 730 | 10,166 | 10,830 | 11,530 | 12,260 |
| hi90 (P95) | 655 | 723 | 777 | 824 | 10,207 | 10,930 | 11,707 | 12,531 |

Worked examples: P05 at +1 = 491 × e^(0.175 × −1.6449) = 491 × e^(−0.287858) = 491 × 0.749870 =
368.2 → **368**. P95 at +4 = 475 × e^(0.335 × 1.6449) = 475 × e^(0.551042) = 475 × 1.735061 = 824.2 →
**824**. P75 at +3 = 486 × e^(0.285 × 0.6745) = 486 × e^(0.192233) = 486 × 1.211952 = 589.0 →
**589**. Cumulative check at P95: 9552 + 655 = 10,207; +723 = 10,930; +777 = 11,707; +824 = **12,531** ✓.

**Death increments and cumulatives (19 quantiles)**, each = the matching case path × its ratio path,
i.e. median_deaths(+h) × e^((σ_h+ρ_h) z) with combined exponents **0.215, 0.282, 0.339, 0.396** and
bases 230.77, 231.26, 229.39, 224.68:

| | ratio (+1…+4) | +1 | +2 | +3 | +4 | cum +1 | cum +2 | cum +3 | cum +4 |
|---|---|---|---|---|---|---|---|---|---|
| lo90 (P05) | .4538 .4515 .4484 .4452 | 162 | 145 | 131 | 117 | 4,764 | 4,909 | 5,040 | 5,157 |
| lo80 (P10) | .4566 .4555 .4537 .4518 | 175 | 161 | 149 | 135 | 4,777 | 4,938 | 5,087 | 5,222 |
| lo70 (P15) | .4586 .4583 .4573 .4563 | 185 | 173 | 161 | 149 | 4,787 | 4,960 | 5,121 | 5,270 |
| lo60 (P20) | .4603 .4607 .4603 .4600 | 193 | 182 | 172 | 161 | 4,795 | 4,977 | 5,149 | 5,310 |
| lo50 (P25) | .4616 .4625 .4627 .4629 | 200 | 191 | 183 | 172 | 4,802 | 4,993 | 5,176 | 5,348 |
| lo40 (P30) | .4602 .4639 .4646 .4652 | 206 | 199 | 192 | 183 | 4,808 | 5,007 | 5,199 | 5,382 |
| lo30 (P35) | .4629 .4652 .4663 .4673 | 212 | 207 | 201 | 193 | 4,814 | 5,021 | 5,222 | 5,415 |
| lo20 (P40) | .4651 .4664 .4679 .4693 | 219 | 215 | 211 | 203 | 4,821 | 5,036 | 5,247 | 5,450 |
| lo10 (P45) | .4674 .4677 .4695 .4712 | 225 | 223 | 220 | 214 | 4,827 | 5,050 | 5,270 | 5,484 |
| **median** | **.4700 .4710 .4720 .4730** | **231** | **231** | **229** | **225** | **4,833** | **5,064** | **5,293** | **5,518** |
| hi10 (P55) | .4726 .4743 .4745 .4748 | 237 | 240 | 239 | 236 | 4,839 | 5,079 | 5,318 | 5,554 |
| hi20 (P60) | .4749 .4756 .4785 .4789 | 244 | 248 | 250 | 248 | 4,846 | 5,094 | 5,344 | 5,592 |
| hi30 (P65) | .4777 .4794 .4815 .4848 | 251 | 258 | 261 | 262 | 4,853 | 5,111 | 5,372 | 5,634 |
| hi40 (P70) | .4794 .4826 .4855 .4889 | 258 | 268 | 274 | 277 | 4,860 | 5,128 | 5,402 | 5,679 |
| hi50 (P75) | .4828 .4870 .4890 .4927 | 267 | 280 | 288 | 293 | 4,869 | 5,149 | 5,437 | 5,730 |
| hi60 (P80) | .4868 .4900 .4935 .4987 | 277 | 293 | 305 | 314 | 4,879 | 5,172 | 5,477 | 5,791 |
| hi70 (P85) | .4890 .4952 .4992 .5045 | 288 | 310 | 326 | 339 | 4,890 | 5,200 | 5,526 | 5,865 |
| hi80 (P90) | .4951 .5000 .5057 .5110 | 304 | 332 | 354 | 373 | 4,906 | 5,238 | 5,592 | 5,965 |
| hi90 (P95) | .5023 .5090 .5161 .5231 | 329 | 368 | 401 | 431 | 4,931 | 5,299 | 5,700 | 6,131 |

(The ratio column is the implied increment ratio deaths(+h)/cases(+h) at that quantile, shown to four
places; small non-monotonicities in it are integer-rounding of the two independently rounded
increments, and do not affect the published death figures, which are computed directly from
median_deaths × e^((σ+ρ)z).)

Worked examples: P05 at +1 deaths = 230.77 × e^(0.215 × −1.6449) = 230.77 × e^(−0.353654) =
230.77 × 0.702118 = 162.0 → **162**. P95 at +4 deaths = 224.68 × e^(0.396 × 1.6449) =
224.68 × e^(0.651380) = 224.68 × 1.918180 = 431.0 → **431**. P75 at +2 deaths =
231.26 × e^(0.282 × 0.6745) = 231.26 × e^(0.190209) = 231.26 × 1.209504 = 279.7 → **280**.

The implied increment-ratio band runs **0.445 to 0.523** at +4. Its bottom sits just below the
series' observed seven-week minimum (0.4380, week to 6 September) and its top just above the observed
maximum (0.5032, week to 11 October) but inside this outbreak's full observed weekly range, whose
August maximum was 0.5615 — so the death band is anchored to the series' own realised range rather
than to an external CFR prior. The empirical week-on-week log-SD of the ratio, computed from the
seven Sunday-week ratios 0.4380, 0.4965, 0.4674, 0.5013, 0.4600, 0.5032, 0.4547 (logs −0.825545,
−0.699953, −0.760555, −0.690950, −0.776529, −0.687167, −0.788117; mean −0.746974; Σ squared
deviations 0.017851; variance (n−1 = 6) 0.0029752), is **0.0546**. The band uses 0.040 at +1 rising
to 0.061 at +4 — tighter than the raw ratio volatility at +1 because part of that volatility is
already carried by the case band, and widening with horizon because the provincial mix and the
community-death share are themselves uncertain.

**How the width changes across horizons, and why.** On the **weekly-new increment** the 90 % width as
a share of the median runs 287/491 = **58.5 %**, 389/491 = **79.2 %**, 473/486 = **97.3 %**,
550/475 = **115.8 %** — against last run's 61.8 / 84.6 / 108.3 / 133.4 %, i.e. narrower at every
horizon and most at +4. Three measured reasons: ensemble dispersion fell **0.0763 → 0.0373** (the ten
estimators now span only 0.959–1.066); the realised weekly volatility once the 3 October artifact pair
is removed is **0.138**, against the 0.178–0.189 used in the last two runs; and **three** independent
third-party sources reproduce the series to the unit (§1a(vi)), up from two. Width still grows ~2.0×
from +1 to +4, driven by trend uncertainty compounding with the horizon and by the three named regime
risks.
On the **cumulative**, the 90 % width is 287 → 676 → 1,149 → **1,699**, i.e. 1,699/11,495 = **14.8 %**
at +4 against last run's 16.0 %. On deaths the cumulative 90 % width is 167 → 390 → 660 → **974**
(17.7 % of the +4 median).

**Asymmetry.** At +4, cases: median 11,495, lo90 10,832 (−663), hi90 12,531 (+1,036) — a **1.6:1
upside skew** on the cumulative, arising purely from the lognormal in levels plus the fact that a
cumulative series cannot fall. As last run, **no separate one-sided add-on is applied**.

**Implied cumulative crude CFR at +4 by path:** 5157/10832 = **47.61 %**; 5348/11187 = **47.81 %**;
5518/11495 = **48.00 %**; 5730/11864 = **48.30 %**; 6131/12531 = **48.93 %**. All within ±0.8 points
of the observed crude **48.179 %** and far below the resolved-case **64.35 %**.
**Increment** CFRs over the four weeks: 555/1,280 = **43.4 %** (P05), 746/1,635 = **45.6 %** (P25),
916/1,943 = **47.1 %** (P50), 1,128/2,312 = **48.8 %** (P75), 1,529/2,979 = **51.3 %** (P95).
P05–P75 sit inside the in-repo historical BDBV **25–51 %** band; P95 is marginally above it but well
inside this outbreak's own observed weekly range (maximum 0.5615 in the week to 14 August), which is
the more binding comparator.

## 5. What changed from the prior run, and why

1. **The anchor is now a Sunday, so there is no bridging adjustment.** `days_from_anchor` is a clean
   7 / 14 / 21 / 28, and every `new` window is exactly seven days. This alone removes one source of
   error present in each of the last two runs.
2. **A third consecutive flat week.** Sunday weeks 487 → 463 → **486**. The 434 of 10 October that
   drove last run's low level estimate is now visible as the artifact trough it was. Central
   four-week geometric g moves **0.991 → 0.995**; more importantly the *level* moves
   **440 → 484/week**.
3. **The provincial composition flipped again.** Ituri 0.855 → **1.086**; North Kivu 1.182 →
   **0.951**. I now anchor the provincial factors on two-week geometric means (Ituri 0.964, NK 1.060)
   rather than on single-week ratios.
4. **The discriminating diagnostic repeats last week's reading, more strongly.** Samples/day
   403 → **450 (+11.5 %)**; positivity 15.37 % → 15.88 % → **15.41 %**. Ituri's entire +8.6 % is
   denominator (positivity flat at 18.2 %); North Kivu fell on positivity (14.57 % → 13.18 %) despite
   more testing.
5. **Detection continues to improve modestly**: community share of confirmed deaths **64.4 % →
   61.1 %**; recoveries **17.9 → 24.3/day**; resolved-case CFR **64.79 % → 64.35 %**; contact
   follow-up ~80 % with Ituri recovering to 76.3 %.
6. **The death ratio path was lowered substantially**, from 0.489 → 0.495 to **0.470 → 0.473**,
   because the realised week was 0.4547, the 21-day pooled 0.4721, the community share fell again,
   and the provincial mix moved *toward* lower-CFR Ituri — reversing last run's mix argument.
7. **Intervals narrowed again** (σ 0.185/0.25/0.315/0.38 → **0.175/0.235/0.285/0.335**) on measured
   grounds: ensemble dispersion **0.0763 → 0.0373**, artifact-cleaned realised weekly log-SD
   **0.138**, and three independent third-party reproductions.
8. **Two new, genuinely two-sided risks entered the width (not the median):** the barring of **72 of
   97 implementing structures** from field operations (15–16 Oct), which threatens the testing ramp
   the reported count currently rests on; and **North Kivu's movement/gathering restrictions and the
   19 October shutdown day**, whose reported-count effect (suppression, then possible catch-up) and
   transmission effect (at +3/+4 at the earliest) are both unquantified in the repo.
9. **One new data pathology, resolved**: SitRep N°150's cumulative of 9,065 against the CSV's 9,066
   for 11 October (metadata `github_parser_conflicts`, `github_retained`). I use the CSV; the
   difference is 0.2 % and moves nothing.

## 6. Assumptions and where the data were too thin

1. **Reported ≠ true.** Africa CDC puts the true epidemic at ~3× reported and the IHR Emergency
   Committee at 3–4×; Africa CDC separately puts the share of *expected* contacts ever traced at
   23 %. §4c argues the detection gap narrowed again in the anchor week. This forecasts the
   *reported confirmed* series only, and says nothing about curve-shape change in true incidence,
   spillover, or under-ascertainment.
2. **The anchor is the processed CSV's own last row**, sourced from the INSP sitrep fallback
   (SitRep N°157) and corroborated to the unit by `spread_summary.json`'s quotation of that report.
   No PDF in this repo has `downloaded_report: true`, so every INSP value here is a parse or a
   narrative quotation, not a read of the source document.
3. **10-07 and 10-08 remain blank in the CSV** and are supplied from SitReps N°146/N°147 for the
   rolling-window series only (§1a(ii)); they affect no Sunday-week sum and not the anchor.
4. **One unit-level disagreement with the series is carried openly** (§1a(iii)): the provincial
   splits for 12–18 October sum to 487 while the CSV difference is 486. I use 486 for the level and
   487 for the provincial shares, and state the 0.2 % inconsistency rather than forcing it.
5. **No provincial death decomposition was possible for 12–18 October** (§4g), so the mix effect on
   the death ratio rests on cumulative provincial CFRs and the case-share shift. This is weaker
   evidence than a direct computation, and the ratio drift is set correspondingly small (+0.001/week).
6. **CFR mechanism.** Deaths are modelled off same-window cases at 0.470–0.473, not off a lagged
   infection-fatality logic, because 61.1 % of confirmed deaths here are post-mortem community
   confirmations for which death and case confirmation coincide.
7. **Vaccine and therapeutics are in the lower intervals, not the median.** Coverage is frontline-
   worker targeted and tiny relative to targets (Ituri 1,120; North Kivu 322 of a 7,105 Beni
   sub-target against a 36,070 provincial target; Haut-Uélé 503; Bas-Uélé 1,500 of 13,202 with stock
   exhausted); the in-repo position is that WHO recommends ERVEBO for BVD only within a research
   protocol and that efficacy against BVD in humans is unknown. The Ituri trials are research-scale.
   All contribute to P05–P20 at +3/+4 only.
8. **The 19 October 'Stop Ebola' day and the North Kivu restrictions are carried as width, not as a
   median adjustment.** The repo records the closures qualitatively (markets, shops, schools, filling
   stations closed in five North Kivu towns; divided compliance; inconsistent enforcement) but does
   not record whether response or laboratory activities were affected, and no outlet quantifies
   adherence. I judged a one-day carve-out of the +1 median too speculative to publish.
9. **The partner ban is carried as width, not as a median adjustment.** No source assesses its
   operational consequence, names the organisations, or states their share of field activity.
10. **Mobility used qualitatively only.** The mirror is unchanged since 2026-07-27 for a twelfth week.
    No mobility number enters a DRC-only count forecast.
11. **Too thin for a defensible separate forecast:** province-level series as standalone forecasts
    (Nord-Ubangi has 2 cases, Bas-Uélé 0 and Tshopo 14 in the base week); the suspected series
    (`national_cumulative_suspected_deaths` stops 2026-07-11, `national_cumulative_suspected_cases`
    2026-08-04); any spatial metapopulation forecast, for the mobility reasons above; and **19 and
    20 October**, which are in the past but have no reported value anywhere in this repository and
    are therefore forecast rather than observed. The province decomposition in §4b/§4f informs the
    national median; it is not published as separate rows.
12. **Uganda, France, Germany and Kenya are not forecast here.** Uganda is `ended`; the others are
    single exported/medevac records with no in-country chain. Cross-border risk belongs to the
    spillover forecast.

## 7. Self-check

* **Ordering** `lo90 ≤ lo80 ≤ … ≤ lo10 ≤ median ≤ hi10 ≤ … ≤ hi90` holds on all 16 rows (each row is
  monotone in the single latent draw z by construction, and was verified value by value against the
  tables in §4h); all values are **non-negative integers**.
* **`new` covers 7 days at every horizon** — the anchor 2026-10-18 is a Sunday, so the +1 window
  (19–25 Oct) is a clean seven days, as are +2 (26 Oct – 1 Nov), +3 (2–8 Nov) and +4 (9–15 Nov);
  `days_from_anchor` = **7 / 14 / 21 / 28**.
* **Cumulative ≥ anchor everywhere** (minimum 9,920 ≥ 9,552 cases and 4,764 ≥ 4,602 deaths) and
  **non-decreasing across horizons** at every quantile (e.g. lo90 cases 9,920 → 10,254 → 10,558 →
  10,832; hi90 deaths 4,931 → 5,299 → 5,700 → 6,131).
* **`+1` cumulative = anchor + `+1` new at every quantile.** Worked: 9552+368 = 9920;
  9552+436 = 9988; 9552+491 = 10043; 9552+553 = 10105; 9552+655 = 10207; 4602+162 = 4764;
  4602+200 = 4802; 4602+231 = 4833; 4602+267 = 4869; 4602+329 = 4931. And
  `cumulative = anchor + Σ new` holds at every quantile at every horizon: e.g. median cases
  9552+491 = 10043, +491 = 10534, +486 = 11020, +475 = 11495; hi90 cases 9552+655 = 10207,
  +723 = 10930, +777 = 11707, +824 = 12531; lo90 deaths 4602+162 = 4764, +145 = 4909, +131 = 5040,
  +117 = 5157; median deaths 4602+231 = 4833, +231 = 5064, +229 = 5293, +225 = 5518; hi50 deaths
  4602+267 = 4869, +280 = 5149, +288 = 5437, +293 = 5730.
* **Interval widths increase with horizon.** Cases cumulative 90 % width **287 → 676 → 1,149 →
  1,699**; 50 % width **117 → 273 → 461 → 677**. Cases *new* 90 %: 287 → 389 → 473 → 550; 50 %:
  117 → 156 → 188 → 216. Deaths cumulative 90 %: **167 → 390 → 660 → 974**; 50 %: 67 → 156 → 261 →
  382. Deaths *new* 90 %: 167 → 223 → 270 → 314; 50 %: 67 → 89 → 105 → 121.
* **16 rows** (2 metrics × 2 types × 4 horizons), `country` = DRC on every row; header matches the
  required schema exactly:
  `forecast_date,anchor_date,days_from_anchor,country,metric,type,horizon,horizon_date,lo90,lo80,lo70,lo60,lo50,lo40,lo30,lo20,lo10,median,hi10,hi20,hi30,hi40,hi50,hi60,hi70,hi80,hi90`.
* **Benchmarks.** Implied Rt (US CDC average interval between cases 10–16 d, mid-point 13 d): P05
  ≈ 0.77, P25 ≈ 0.86, **P50 1.03 in the first week then 0.98**, P75 ≈ 1.09, P95 ≈ 1.28 — the centre
  straddling 1 as a three-week plateau requires, the bottom inside the 2007 Uganda BDBV
  post-intervention credible interval (0.17–1.15), the top below the 2007 pre-control Rt of 1.55 and
  far below the US CDC R0 of 2.51. Implied cumulative crude CFR at +4: 47.61 / 47.81 / 48.00 / 48.30 /
  48.93 % against the observed 48.179 %. Both tails are reachable within the observed national
  laboratory throughput of ~450 samples/day (P95 ≈ 26 % positivity, P05 ≈ 8.7 %), against a network
  capacity stated at >4,700 samples/day.
* Every figure above traces to one of the files listed in §1; the daily chain, the provincial splits,
  the community/intra-CTE death splits and the laboratory positives are each reconciled in §1a; no
  current-outbreak figure is carried from memory or from outside this repository. All arithmetic in
  this file was done by hand; no code was run.
