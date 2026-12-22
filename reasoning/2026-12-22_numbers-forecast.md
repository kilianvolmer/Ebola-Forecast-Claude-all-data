# Four-week reported-numbers forecast — 2026 Bundibugyo (BDBV) outbreak, DR Congo

**forecast_date:** 2026-12-22 (pipeline runtime contract)
**Information cutoff:** 2026-12-22T06:10Z — only material committed in this repository at or before that time
**Output:** `/home/user/Ebola-Forecast-Claude-all-data/forecasts/numbers/2026-12-22.csv` (16 rows, DRC only)
**Prior (not copied; scored in §2):** `forecasts/numbers/2026-12-15.csv` + `reasoning/2026-12-15_numbers-forecast.md`.
No `prior_forecasts/` mount this run, per the runtime contract.

**Headline — the series fell again, and the two epicentres have now fully separated.** On
Saturday-ending weeks confirmed cases went **440 → 452 → 427** (week-on-week **0.9447**, against the
0.990 I assumed) and confirmed deaths **276 → 266 → 245**. The same-window death:case ratio fell again,
**0.5885 → 0.5738**. Structurally: **Ituri resumed falling hard (170 → 133, ×0.782)** while
**North Kivu grew for a third week (270 → 287, ×1.063)** and now carries **67.2 %** of national
confirmations. Inside North Kivu the largest zone, **Beni, has itself turned (127 → 113)**, and the
provincial growth is coming from secondary zones (Mutwanga +47 on the week, Musienene, Oicha, Katwa).
I therefore **cut the level 455 → 427 cases/week**, **steepen the four-week geometric weekly factor
from 0.9825 to 0.980** on a path that steepens with horizon (0.990, 0.984, 0.977, 0.969),
**cut the death-ratio path from 0.588→0.576 to 0.574→0.562**, and **narrow the bands**
(σ 0.155/0.218/0.280/0.335 → **0.160 on the unobserved part of +1** / 0.210 / 0.272 / 0.325) because
the prior's +1 landed at ≈P37 on both metrics, the ensemble log-SD fell by 42 %, external wires now
reproduce the anchor row exactly — and because **the first day of the +1 window is already reported**.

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
| `data/processed/DRC_numerical_data_daily.csv` | DRC daily cumulative confirmed cases / deaths / recoveries / suspected-in-isolation. New rows since last run: 12-13 **13278/6635/3729/1102**, 12-14 **13346/6678/3760/1104**, 12-15 **13392/6710/3782/1135**, 12-16 **13445/6741/3790/1135**, 12-17 **13493/6767/3805/1143**, 12-18 **13566/6800/3815/1036**, and a **partially populated 12-19 row: cases and deaths blank**, recoveries 3849, suspected-in-isolation 909. No negative daily step and **no retrospective revision of any earlier cell** (12-12 still 13210/6598) |
| `data/processed/DRC_numerical_data_daily_metadata.json` | GitHub CSV `latest_date` **2026-12-18**, `latest_value` **13566 cases / 6800 deaths / 3815 recoveries / 1036 suspected in isolation**. Seven new `github_parser_conflicts` (12-13 … 12-18), all `github_retained`, all the same parser field-selection artefact (the PDF parser reads the *daily-new* cell): parser values **67/36 (12-13), 68/43 (12-14), 46/32 (12-15), 53/31 (12-16), 48/26 (12-17), 73/33 (12-18)**. Five of the six match the CSV's own daily increment exactly; 12-13 differs by one case and one death (§1a(i)). `insp_fallback` for **2026-12-19** (SitRep **N°219**) carries `national_cumulative_confirmed_cases` **"71"** and `..._deaths` **"43"** — again the daily-new cells, which is why the combined CSV left 12-19's two count columns blank. Suspected series frozen at 2026-08-04 / 2026-07-11 |
| `data/spread-summaries/spread_summary.json` | Day-by-day INSP narrative to **2026-12-19** (`last_confirmed_case_date 2026-12-19`, status `active`; report history runs to `date_report 2026-12-20` for the 12-19 PDF). **SitRep N°219 for reporting day 19 December: 71 new confirmed cases nationally and 43 confirmed deaths (28 community deaths confirmed post-mortem, 15 in treatment centres), bringing the cumulative national total to 13,637 confirmed cases and 6,843 confirmed deaths (case fatality 50.2 %) across eight affected provinces**; 69 of 178 affected health zones (38.8 %) and 249 of 3,104 health areas (8.0 %). Provincial cumulatives at 19 Dec: **Ituri 8,723 / 4,170 (CFR 47.8 %, 28 of 36 health zones)**, **North Kivu 4,150 / 2,373 (CFR 57.2 %, 18 of 34)**. Zone detail 19 Dec: Beni 17, Mutwanga 11, Bunia 8, Mambasa 7, Rwampara 5, Musienene 5, Oicha 5, Mandima 3 = **85.9 % of the day's new cases**; Ituri + North Kivu = **100 % of the day's new cases and 94.4 % of cumulative cases**. Zone cumulative tables used for Beni (1,347 on 12 Dec → 1,460 on 19 Dec) and Mutwanga (215 → 262). Provincial laboratory denominators by day (§4c) |
| `data/npi-summaries/npi_summary.json` | **Contact follow-up collapsed and partly recovered**: 82.0 % (12 Dec) → **79.0 (13) → 74.4 (14) → 74.4 (15) → 74.4 (16) → 73.5 (17) → 77.8 (18) → 78.9 (19)**, all below the 95 % threshold, **no province reaching it**, only four provinces carrying contacts (19 Dec: 6,531 contacts and 87.2 % seen in Ituri). Alerts notified daily in the seven reporting provinces rose through the week: 4,298 (13 Dec), 4,724, 5,793, 4,531, 5,533, 5,361, **5,172 (19 Dec)**, all verified 100 %, ~8–10 % validated as suspected cases. Ituri safe-and-dignified-burial throughput 13–19 Dec: 63/75, 38/43, 66/82, 64/80, 66/82, 56/75, 57/73 burials carried out, with 3–9 swab failures a day |
| `data/pharma-summaries/pharma_summary.json` | **The North Kivu vaccination round has run out of doses.** Daily persons vaccinated: **460 (13 Dec) → 153 (14) → 274 (15) → 34 (16) → 85 (17) → 113 (18) → 188 (19)**; INSP itself flags "**no dose left for the compassionate vaccination in North Kivu**" and "the fall of 87.6 % in the vaccinations on 16 December (34 against 274)"; of the **10,500 doses received in the province only 242 remained on 17 December, and those were reserved for a study**. **Haut-Uélé: 10,077 of 10,602 pre-registered vaccinated = 95 % coverage, 10,100 doses received, none remaining, provincial stock reported exhausted.** **Ituri: cumulative 6,235–6,239 vaccinated = 77.9 % of a target of 8,000.** North Kivu case-management census 13–19 Dec: 679 → 678 → 678 → 684 → 703 → 623 → **578 patients in beds (187 confirmed, 391 suspected, 39 critical)** with 109–186 admissions and 98–191 exits a day; national patients in isolation 1,102 (13 Dec) → 1,135 → 1,135 → 1,143 → 1,036 → **909 (19 Dec)**. Research and therapeutic platforms continue in Ituri, North Kivu and Tshopo (**population-level service and coverage statements only; no protocol, product-handling, dosing or regimen detail is used, restated or reconstructed anywhere in this file**) |
| `data/context-summaries/context_summary.json` | Provincial ascertainment context carried forward; peripheral provinces quiet (four provinces with no transmission, Bas-Uélé 71 days, Sud-Ubangi 88 days, Nord-Ubangi on day 38 of 42) |
| `data/web_research/{other_findings,effectiveness,acceptance,flexible}_summary.json` | Refreshed this run (newest `date_published`/`date_accessed` **2026-12-21/22**). Material used: (a) **Actualité.cd (21 Dec) attributes 13,566 confirmed cases and 6,800 deaths to WHO as of 18 December** — the CSV's anchor row exactly; AP on PBS NewsHour (21 Dec) renders it as "more than 13,500 infected"; the IRC figure of ">6,600 killed, >13,300 infected" (18 Dec) is a lagged restatement. (b) **WHO Director-General mission to DRC, 18–21 December**: transmission has **stopped in the four provinces free of armed conflict** and continues in the other four; **more than 90 % of new infections are in Ituri and North Kivu**; **138 verified attacks on health care as of 16 December, up from 119 on 9 December** (seven deaths, 42 injuries); **November fighting in North Kivu displaced nearly 34,000 people including five confirmed cases and more than 1,000 contacts who could no longer be traced**; renewed call for a six-month humanitarian truce, which the UN Security Council may take up. (c) **Beni morgue saturation**: the general referral hospital morgue, designed for 26 bodies, was holding **98** on 18–20 December, mostly long-unclaimed bodies. (d) **Acceptance**: the ***ville morte* called for Wednesday 16 December was substantially observed in Beni and not observed in Butembo**; on 14 December more than a hundred response contract workers protested in Beni over **seven months of unpaid bonuses**, and on 21 December the health ministry issued a communiqué pledging payment. (e) **epiforecasts BVDOutbreakSize WAS refreshed this run** (`flexrun=20261222`, data to **12 December**, 13,210 confirmed): latest reproduction number **0.92–1.07 (30 % CrI), 0.70–1.38 (90 %)**; latest growth rate **−0.006 to +0.005/day (30 %)** → weekly **0.959–1.036**; cumulative infections 25,429–30,796 (30 %), ~1.5–3.1× confirmed; CFR 0.48–0.54 (30 %). Health-zone forecast for the week to 19 December put **Beni at ~139 (90 %: 72–239)** — scored in §1a(v). (f) Standing context retained: historical BDBV CFR **25–51 %**; US CDC **R0 2.51** and **average interval between cases 10–16 days**; 2007 Uganda BDBV Rt **1.55 (1.02–2.36)** pre-control, **0.50 (0.17–1.15)** post; Africa CDC ~3× under-ascertainment (IHR EC 3–4×) |
| `data/processed/README_bdbv2026_mobility_data.md` + `data/raw/bdbv2026_mobility_data/manifest.json` | Manifest `checked_at` **2026-07-27T00:18:32Z**; snapshot unchanged for a twenty-second week; the only outbreak-overlapping layers (Flowminder short trips) end **2026-06-08**. Used qualitatively only; **no mobility number enters a DRC-only count forecast** |

*Safety note.* Laboratory lines are used only as **population-level surveillance denominators** (how
many samples were received/analysed, what share were positive) and as statements that a facility was
or was not operational; burial and swabbing lines only as surveillance-completeness counts;
vaccination and treatment lines only as coverage, dose-availability, service-availability and
population-level outcome statements. No sampling, handling, assay, diagnostic, treatment, dosing,
prophylaxis or trial-protocol detail from any source is used, restated or reconstructed here, and
none is needed for a count forecast. Where a source mixed such material with population-level
findings I took only the high-level finding and left the rest out.

### 1a. Reconciling the sources

**(i) The daily chains close.** CSV case differences 13–18 December: 13278−13210 = **68**;
13346−13278 = **68**; 13392−13346 = **46**; 13445−13392 = **53**; 13493−13445 = **48**;
13566−13493 = **73**. The parser values logged in the six `github_parser_conflicts` for those days are
**67, 68, 46, 53, 48, 73** — identical except 13 December, where the parser gives 67 against the CSV's
68. Deaths: 6635−6598 = **37**; 6678−6635 = **43**; 6710−6678 = **32**; 6741−6710 = **31**;
6767−6741 = **26**; 6800−6767 = **33**; parser **36, 43, 32, 31, 26, 33** — again identical except
13 December (36 vs 37). **I use the series**; the one-unit 13 December divergence is noted and is
immaterial (0.2 % of the week).

**(ii) 19 December is reported in the narrative but blank in the CSV.** SitRep N°219 gives **71 new
confirmed cases and 43 confirmed deaths on 19 December, cumulative 13,637 / 6,843**. Arithmetic check:
13,566 + 71 = **13,637** ✓; 6,800 + 43 = **6,843** ✓. The `insp_fallback` block in the metadata carries
the same "71"/"43" in the *cumulative* fields — the parser artefact of §1a(i) — which is why the
combined CSV left those two cells empty on 12-19. **Consequence for the frame:** `anchor_date` is
**2026-12-18** (the last date on which the DRC *series* reports a cumulative value), but the **first
day of the +1 bridging window, 19 December, is already a reported figure** and is carried into the
forecast as a known additive component (§4f, §4g). This is the one place where the series and the
narrative disagree and I state it plainly rather than back-fill the CSV.

**(iii) The week to 19 December, and the provincial reconciliation.** Week 13–19 December:
68+68 = 136; +46 = 182; +53 = 235; +48 = 283; +73 = 356; +71 = **427** = 13,637 − 13,210 ✓.
Deaths 37+43 = 80; +32 = 112; +31 = 143; +26 = 169; +33 = 202; +43 = **245** = 6,843 − 6,598 ✓.
Provincial endpoints: **Ituri 8,590 / 4,089 (12 Dec) → 8,723 / 4,170 (19 Dec) = +133 cases, +81
deaths**; **North Kivu 3,863 / 2,212 → 4,150 / 2,373 = +287 cases, +161 deaths**.
Cases 133 + 287 = 420, leaving **7** for all other provinces; deaths 81 + 161 = 242, leaving **3**.
Both residuals are consistent with the INSP statement that Ituri and North Kivu accounted for 100 %
of the 19 December new cases and 94.4 % of cumulative cases, and with the WHO Director-General's
"more than 90 % of new infections are in Ituri and North Kivu".

**(iv) Structural read: the epicentres have fully separated.** Block D = 6–12 Dec, block E =
13–19 Dec, both exactly 7 days, so no per-day rescaling is needed.

| Province | D: 6–12 Dec | **E: 13–19 Dec** | E/D | share of E | deaths D | deaths E | death:case E |
|---|---|---|---|---|---|---|---|
| **Ituri** | 170 | **133** | **0.7824** | **31.1 %** | 95 | 81 | **0.6090** |
| **North Kivu** | 270 | **287** | **1.0630** | **67.2 %** | 170 | 161 | **0.5610** |
| Others (Haut-Uélé, Tshopo, …) | 12 | **7** | **0.5833** | **1.6 %** | 1 | 3 | 0.4286 |
| **National (series)** | **452** | **427** | **0.9447** | 100 % | **266** | **245** | **0.5738** |

Worked: 133/170 = 0.782353; 287/270 = 1.062963; 7/12 = 0.583333; 427/452 = 0.944690.
Structural identity check against block-D shares (170/452 = 0.376106, 270/452 = 0.597345,
12/452 = 0.026549): 0.376106 × 0.782353 + 0.597345 × 1.062963 + 0.026549 × 0.583333 = 0.294221 +
0.634952 + 0.015487 = **0.944660** ✓ (against 0.944690; the 3-in-100,000 gap is rounding).
**Read: Ituri's floor at ~170/week did not hold** (its weekly ratios are now 0.813, 0.930, 0.868,
0.994, **0.782**) **and North Kivu has grown for a third consecutive week** (1.123, 1.000, 1.067,
**1.063**). But **inside North Kivu the largest zone has turned**: Beni 1,220 (5 Dec) → 1,347
(12 Dec) → 1,460 (19 Dec), i.e. **127 then 113 (×0.890)**. The provincial growth is coming from
secondary zones — **Mutwanga 215 → 262 (+47 in the week, 11 cases and 10 deaths on 19 December
alone)**, plus Musienene, Oicha, Katwa, Kalunguta, Vuhovi, Mabalako, Kyondo. This is spatial spread
within North Kivu, not intensification in Beni.

**(v) Scoring the external model's health-zone call.** The 22 December epiforecasts build (data to
12 December) forecast **Beni ≈ 139 new confirmed cases (90 %: 72–239) for the week to 19 December**.
Realised **113** — inside the interval, at roughly its P30. Its national weekly growth interval
(0.959–1.036 at 30 %) **brackets the realised 0.9447 only at the very bottom**; the realised week was
below the model's central expectation. Both facts point the same way as my own ensemble: **the decline
is real, and the external model is, if anything, a touch high.**

**(vi) External corroboration is exact at the anchor.** Actualité.cd (21 Dec) attributes **13,566
confirmed cases and 6,800 deaths** to WHO "as of 18 December" — the CSV's anchor row, to the unit.
AFP/AP copy of the same pair circulates without an as-of date. The IRC figures of ">6,600 killed,
>13,300 infected" (18 Dec) are a lagged restatement, not a disagreement.

**(vii) Disagreements and gaps, carried openly.**
(a) The one-unit parser/CSV divergence on 13 December (§1a(i)).
(b) **The 19 December row is blank in the series** while the narrative publishes it (§1a(ii)).
(c) **No national samples-analysed total is published in the December narrative** in this repository,
only provincial ones, so the clean national positivity decomposition cannot be run; I substitute the
two provincial denominators, which between them carry **98.4 %** of the week's confirmations (§4c).
(d) The **16 December *ville morte*** was substantially observed in Beni. It is visible in the series
as a two-day dip (16 Dec 53, 17 Dec 48, against six-week Wednesday/Thursday means of 69.7/61.7) with a
rebound (18 Dec 73, 19 Dec 71, against Friday/Saturday means of 59.3/66.0). Net effect on the week:
roughly **−11 cases, ~2.6 %** — inside noise, and the reason I do not push the median lower (§4f).
(e) **Seven months of unpaid bonuses** for Beni response contract workers is an unresolved operational
risk to surveillance completeness inside the window; the 21 December ministerial pledge is a promise,
not a payment.

## 2. Scoring the prior run

### 2a. The 2026-12-15 run's +1 (horizon_date 2026-12-20) — **observed only to 2026-12-19**

The prior run anchored at 2026-12-12 (**13,210 / 6,598**); its +1 was Sunday **20 December**, an
**8-day** window (13–20 December). **The repository stops at 19 December**, so seven of those eight
days are observed and the eighth — Sunday 20 December — is not in this repository at all.

*Observed seven days (13–19 Dec):* **427 cases**, **245 deaths**.
*Eight-day reconstruction:* the missing day is a Sunday. Over the six Sundays 8 November – 13 December
(the current-regime window used throughout, §4b) the Sunday **case** factor is **1.00221**; at the
current rate (427/7 = 61.00/day) that gives 61.1 for 20 December → **≈ 488 cases**. The Sunday
**death** factor is **0.88883**; at 245/7 = 35.00/day that gives 31.1 → **≈ 276 deaths**.

| Quantity (20 Dec, 8 d) | Prior median | lo50–hi50 | lo90–hi90 | **Observed (7 d)** | **Reconstructed (8 d)** | Verdict |
|---|---|---|---|---|---|---|
| DRC cases new | **514** | 463–570 | 398–663 | **427** | **≈ 488** | **5.0 % high**; realisation at the prior's **≈ P37** |
| DRC deaths new | **297** | 256–344 | 207–434 | **245** | **≈ 276** | **7.1 % high**; realisation at the prior's **≈ P37** |

Worked percentile arithmetic on the reconstruction. **Cases:** 488/513.828 = 0.949732; ln =
−0.051587; divided by the prior's +1 exponent 0.155 gives **z = −0.3328** → Φ ≈ **0.370**.
**Deaths:** 276/296.569 = 0.930639; ln = −0.071874; divided by the prior's combined +1 death exponent
0.220 gives **z = −0.3267** → Φ ≈ **0.372**. **Both inside the central 30 % band, both low.**

The decomposition. The prior assumed b₀ = 455/week with a +1 weekly factor of **0.990**
(weekly-equivalent 450.45). The realised Saturday-week level was **427**, so the **level was 6.6 %
high and the factor 4.8 % high**: the realised week-on-week ratio was **427/452 = 0.9447**, not 0.990.
The prior assumed a weekly-equivalent death:case ratio of **0.588**; the realised figure is
245/427 = **0.5738** — **2.5 % high**. All three errors are in the same direction: **under-projecting
the decline**, for the second run running.

### 2b. The twenty-one-round record of the central weekly growth assumption for cases

| Run | Central weekly g assumed (first week) | Delivered | Error direction |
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
| 2026-10-06 | 1.056 | 1.042 | ≈ right |
| 2026-10-13 | 1.0043 | 1.1415 | ≈ 12 % **low** |
| 2026-10-20 | 1.0145 | ≈ 0.989 | ≈ 2 % **high** |
| 2026-10-27 | 1.000 | 1.040 | ≈ 4 % **low** |
| 2026-11-03 | 1.012 | 0.900 | ≈ 11 % **high** |
| 2026-11-10 | 0.970 | 1.007 | ≈ 3.7 % **low** |
| 2026-11-17 | 0.985 | 1.018 | ≈ 3 % **low** |
| 2026-11-24 | 0.975 | 1.053 | ≈ 7 % **low** |
| 2026-12-01 | 1.035 (b₀ = 474/wk) | 0.885 | ≈ 14 % **high** |
| 2026-12-08 | 0.984 (b₀ = 452/wk) | 1.027 | ≈ 4 % **low** |
| **2026-12-15** | **0.990 (b₀ = 455/wk)** | **0.9447** | **≈ 4.8 % high** |

The realised weekly ratios over the last eight weeks are **0.988, 0.901, 1.007, 0.976, 1.117, 0.885,
1.027, 0.945** — geometric mean **0.9783**, i.e. **a 2.2 %/week fade with ±12 % noise**. Twenty-one
rounds in, the lesson is unchanged: *the most recent single week's direction is the worst available
predictor*, and the right central assumption is close to the eight-week geometric mean, not to the
last draw. What is **new** this run is that the ensemble and the structural build now disagree in a
specific, interpretable way (§4d, §4f), and that disagreement — not noise — is what sets the band.

### 2c. Five changes made as a result

1. **The level falls 455 → 427 cases/week** (§4e) — the realised clean Saturday week, *not* the
   four-window mean (440.0) that the last three runs used. The four window readings are now
   **monotone decreasing** (454.0 at 28 d, 439.7 at 21 d, 439.5 at 14 d, 427 at 7 d), which is what a
   genuinely declining series produces and which makes the multi-window mean a lagging estimator.
   Named judgment call; the alternative (440) would raise every median by ~3 %, about P54.
2. **The growth path steepens with horizon**: weekly factors **0.990, 0.984, 0.977, 0.969**
   (four-week geometric **0.980** against last run's 0.9825). The *shape* follows the province build
   (§4f), in which the national fade accelerates as Ituri keeps shrinking and North Kivu's growth
   decays.
3. **The death-ratio path falls 0.588→0.576 to 0.574→0.562** (§4g), tracking the realised 0.5738 and
   drifting toward the 28-day pooled 0.5688 and the lagged six-week mean 0.5544.
4. **The known 19 December increment (71 cases, 43 deaths) is carried as a certain additive component
   of +1** rather than being forecast (§4f, §4g). This is the first run in which part of the +1 window
   is already reported.
5. **σ narrows** (0.155/0.218/0.280/0.335 → 0.160 on the *unobserved* 8 days of +1, then
   0.210/0.272/0.325) because the +1 pair landed at P37/P37 — inside the central 30 % band — the
   ensemble log-SD fell **0.0796 → 0.0465**, the recent-regime week-on-week log-SD fell
   **0.0787 → 0.0746**, one of nine +1 days is observed, and external wires reproduce the anchor row
   exactly. It does **not** narrow further because **Christmas Day falls inside +1 and New Year's Day
   inside +2, with no precedent in this series**, the series' own 19 December row is blank, response
   workers in Beni are seven months unpaid, and Ituri and North Kivu are moving in opposite
   directions.

## 3. Frame

* **Day-of-week, verified from first principles.** 2024-01-01 was a Monday; 2024 is a leap year
  (366 mod 7 = 2) → 2025-01-01 Wednesday; 2025 = 365 d (mod 7 = 1) → **2026-01-01 Thursday**.
  Day-of-year of 2026-12-18 = 31+28+31+30+31+30+31+31+30+31+30+18 = **352**; (352−1) mod 7 =
  351 mod 7 = 1 (351 = 7×50 + 1); Thursday + 1 = **Friday**, so the anchor is a **Friday** and
  19 December is a **Saturday**. 2026-12-22 has doy = 356; 355 mod 7 = 5 (355 = 7×50 + 5);
  Thursday + 5 = **Tuesday** ✓ (forecast_date). Horizon Sundays: 2026-12-27 doy 361, 360 mod 7 = 3
  (360 = 7×51 + 3) ✓; 2027-01-03 = 2026-12-27 + 7 ✓; 2027-01-10 = +7 ✓; 2027-01-17 = +7 ✓.
  These are the first four Sundays strictly after Tuesday 2026-12-22 (20 December is a Sunday but is
  *before* the forecast date, so it is not a horizon).
* **Anchor.** `anchor_date` = **2026-12-18**, the latest date on or before the cutoff on which the DRC
  series reports cumulative confirmed cases or deaths. The CSV's last row (2026-12-19) has **both
  count columns blank** (§1a(ii)), so it cannot serve as the anchor; metadata `latest_date` for both
  count files agrees at 2026-12-18. `anchor` = **13,566 confirmed cases** and **6,800 confirmed
  deaths**. Supporting detail at that date: crude CFR 6800/13566 = **50.125 %**; recoveries **3,815**;
  **1,036 suspected cases in isolation**.
* **Horizons** (the first four Sundays strictly after 2026-12-22): **+1 = 2026-12-27,
  +2 = 2027-01-03, +3 = 2027-01-10, +4 = 2027-01-17**, with `days_from_anchor` = **9 / 16 / 23 / 30**
  (18 Dec → 27 Dec is 9 days; +7 each thereafter).
* **Bridging interval.** The anchor is a Friday, so **`new` at +1 spans 9 days (19–27 December
  inclusive)**: Sat 19, Sun 20, Mon 21, Tue 22, Wed 23, Thu 24, Fri 25, Sat 26, Sun 27 — one of every
  weekday plus **an extra Saturday and an extra Sunday**, and containing **Christmas Day**. Of those
  nine days **19 December is already reported (71 cases, 43 deaths)**; the other eight are forecast.
  +2 (28 Dec – 3 Jan, containing **New Year's Day**), +3 (4–10 Jan) and +4 (11–17 Jan) are 7 days
  each, each with one of every weekday, aligned with the base block. On the median path the series
  crosses **14,000 reported confirmed cases on about 26 December** ((14,000 − 13,566)/61.0 per day
  ≈ 7.1 days after 18 December) and **7,000 reported confirmed deaths on about 24 December**
  ((7,000 − 6,800)/34.9 ≈ 5.7 days after 18 December).
* **Country.** DRC only. Uganda is `ended`; Kenya, France, Germany and Switzerland are
  exported/medevac records with no DRC in-country effect. South Kivu and Sud-Ubangi have passed
  42 days with no new case and Bas-Uélé is at 71 days, Sud-Ubangi 88, Nord-Ubangi 38 — all inside the
  national total with no independent series in the repo. Cross-border risk belongs to the spillover
  forecast.

## 4. The arithmetic

### 4a. Weekly-new confirmed, on Saturday-ending weeks

Cumulative cases at the Saturday boundaries 08-29, 09-05, 09-12, 09-19, 09-26, 10-03, 10-10, 10-17,
10-24, 10-31, 11-07, 11-14, 11-21, 11-28, 12-05, 12-12, 12-19 = 6041, 6604, 7200, 7672, 8067, 8544,
8978, 9455, 9964, 10467, 10920, 11376, 11821, 12318, 12758, 13210, **13637** → weekly new
**563, 596, 472, 395, 477, 434, 477, 509, 503, 453, 456, 445, 497, 440, 452, 427**.
Deaths on the same boundaries (2911, 3175, 3475, 3699, 3901, 4114, 4336, 4561, 4841, 5103, 5323,
5568, 5810, 6056, 6332, 6598, **6843**) → **264, 300, 224, 202, 213, 222, 225, 280, 262, 220, 245,
242, 246, 276, 266, 245**.

| 7 days ending | Cases | cases/day | Deaths | deaths/day | death:case |
|---|---|---|---|---|---|
| 2026-11-21 (Sat) | 11821−11376 = **445** | 63.57 | 5810−5568 = **242** | 34.57 | 0.5438 |
| 2026-11-28 (Sat) | 12318−11821 = **497** | 71.00 | 6056−5810 = **246** | 35.14 | 0.4950 |
| 2026-12-05 (Sat) | 12758−12318 = **440** | 62.86 | 6332−6056 = **276** | 39.43 | 0.6273 |
| 2026-12-12 (Sat) | 13210−12758 = **452** | 64.57 | 6598−6332 = **266** | 38.00 | 0.5885 |
| **2026-12-19 (Sat, base block)** | **13637−13210 = 427** | **61.00** | **6843−6598 = 245** | **35.00** | **0.5738** |

**The 7-day rolling case total, day by day** (`cum(t) − cum(t−7)`) for the seven days to 19 December:
**438 (12-13), 458 (12-14), 436 (12-15), 408 (12-16), 388 (12-17), 408 (12-18), 427 (12-19)**.
Mean = 2963/7 = **423.3/week**. It fell from 452 to a trough of 388 on 17 December (the *ville morte*
days passing through the window) and recovered to 427 — **a genuine step down, with the trough an
artefact and the endpoint the better reading**. The same for deaths: 251, 262, 265, 246, 222, 225,
**245**; mean 1716/7 = **245.1/week** — i.e. the deaths level is squarely at 245.

**The daily case path**: 68, 68, 46, 53, 48, 73, 71 over 13–19 December. The maximum (73) is
**1.20×** the window mean of 61.00/day — the cleanest block in this series for months (1.27× last
week, 1.43× two weeks ago, 1.70× on 17 November). **There is no backlog dump, testing step or
truncation artefact inside the anchor week.** The within-week shape is *back*-loaded (the block closes
on its two strongest days), the mirror of last week's front-loaded shape, which is why estimator #11
in §4d is now the ensemble's *upper* outlier rather than its lower one.

### 4b. Weekday structure of the base period (needed for the 9-day +1 weight)

Mean daily confirmations by weekday over the six weeks 8 November – 19 December (42 days, every day
present in the CSV, with 19 December taken from the narrative):

| | Sun | Mon | Tue | Wed | Thu | Fri | Sat |
|---|---|---|---|---|---|---|---|
| cases, total over 6 wk | 389 | 369 | 419 | 418 | 370 | 356 | 396 |
| cases, mean/day | **64.833** | 61.500 | 69.833 | 69.667 | 61.667 | 59.333 | **66.000** |

Check: 389+369+419+418+370+356+396 = **2,717** = 13,637 − 10,920 ✓; overall mean 2717/42 = **64.690**.
**Sunday case factor = 64.833/64.690 = 1.00221; Saturday case factor = 66.000/64.690 = 1.02025.**
A 9-day window with one extra Sunday and one extra Saturday is worth 7 + 1.00221 + 1.02025 =
**9.02246 average days** = **1.28892 weeks**; the **eight unobserved days (20–27 Dec)**, which contain
one extra Sunday only, are worth 7 + 1.00221 = **8.00221 days = 1.14317 weeks**.

Deaths over the same 42 days:

| | Sun | Mon | Tue | Wed | Thu | Fri | Sat |
|---|---|---|---|---|---|---|---|
| deaths, total over 6 wk | 193 | 220 | 232 | 242 | 231 | 191 | 211 |
| deaths, mean/day | **32.167** | 36.667 | 38.667 | 40.333 | 38.500 | 31.833 | **35.167** |

Check: 193+220+232+242+231+191+211 = **1,520** = 6,843 − 5,323 ✓; overall mean 1520/42 = **36.190**.
**Sunday death factor = 32.167/36.190 = 0.88883; Saturday death factor = 35.167/36.190 = 0.97173.**
The 9-day death weight is 7 + 0.88883 + 0.97173 = **8.86056 days = 1.26579 weeks**; the **eight
unobserved days** are worth 7 + 0.88883 = **7.88883 days = 1.12698 weeks**.

*Judgment call named.* Last run's six-week Sunday case factor was 0.985 and this run's is 1.002 —
i.e. the Sunday effect is **not stable** and moves by ±8 % between defensible windows. Because the
+1 window has one extra Sunday *and* one extra Saturday, and because 19 December's Saturday value is
already known, the sensitivity of the +1 median to this choice is only about ±1 %. It is nonetheless
one reason σ₁ is not cut further.

### 4c. Is the decline real, or a testing effect? (the two-province test)

**The national samples-analysed total is not published in this repository for any day in December**,
so I run the test provincially. The two provinces below carry **98.4 %** of the week's confirmations.

**North Kivu** (the growing province):

| Day (Dec) | samples received | analysed | new-sample positivity | NK confirmations |
|---|---|---|---|---|
| 13 | 306 | 300 | 7 % (13/194) | — |
| 14 | 260 | 229 | 19 % (25/133) | — |
| 15 | 274 | 273 | 11 % (19/166) | — |
| 16 | 384 | 376 | not printed | — |
| 17 | 275 | 277 | not printed | — |
| 18 | 462 | 435 | 18 % | — |
| 19 | 311 | 292 | 14 % (26/183) | 46 |
| **week** | **2,272** | **2,182** | **pooled 287/2,182 = 13.2 %** | **287** |

Receipts 306+260 = 566; +274 = 840; +384 = 1,224; +275 = 1,499; +462 = 1,961; +311 = **2,272**.
Analysed 300+229 = 529; +273 = 802; +376 = 1,178; +277 = 1,455; +435 = 1,890; +292 = **2,182**.
Against block D's 1,792 analysed and 15.1 % pooled positivity, North Kivu **analysed 21.8 % more
samples** this week at a slightly lower pooled positivity but with **printed new-sample positivity
rising from 6–7 % (12 Dec) to 14–19 % (14, 18, 19 Dec)**. Denominator up *and* positivity up is a
genuine-transmission signature, not a testing artefact. **North Kivu's growth is real.**

**Ituri** (the declining province): 199 samples received on 13 Dec, 228 received and tested on 16 Dec,
244 on 17 Dec, "all tested" on 18 Dec, **231 received and all tested on 19 Dec**. New-sample
positivity **11.2 % (16 Dec), 10.3 % (17 Dec), 11.5 % (18 Dec), 16.8 % (19 Dec)** against **17.8 %
(6 Dec), 24 % (10 Dec), 12.9 % (11 Dec)** a week earlier. Denominator **stable to rising**,
positivity **roughly halved**. **Ituri's decline is real**, with the 19 December rebound a single
day on 95 new samples.

**What this licenses.** A median *below* the current level, with the decline driven by Ituri and
partly offset by North Kivu. It does **not** license projecting national growth, and it does not
license a steep national collapse while North Kivu is still expanding into new zones.

### 4d. Central growth — an ensemble of eleven

All computed here, by hand, from in-repo data.

| # | Framing | g/week |
|---|---|---|
| 1 | Last **Saturday-week ratio** 427 / 452 | **0.9447** |
| 2 | **Two-week national per-week**: √(427/440) | **0.9851** |
| 3 | Non-overlapping **14-day blocks**: 937 (22 Nov – 5 Dec) → 879 (6–19 Dec) | **0.9686** |
| 4 | Non-overlapping **28-day blocks**: 1,857 (25 Oct – 21 Nov) → 1,816 (22 Nov – 19 Dec) | **0.9944** |
| 5 | **Geometric mean of the last three weekly ratios**: (427/497)^(1/3) | **0.9507** |
| 6 | Log-linear fit to the ten non-overlapping **Saturday-ending weeks** 477, 509, 503, 453, 456, 445, 497, 440, 452, 427 | **0.9865** |
| 7 | Non-overlapping **21-day blocks**: 1,398 (8–28 Nov) → 1,319 (29 Nov – 19 Dec) | **0.9808** |
| 8 | **Structural**, provincial weekly ratios × current (block-E) shares | **0.9677** |
| 9 | **Last 6 days vs preceding 6 days**, scaled to a week | **0.9079** |
| 10 | **Monday–Saturday like-for-like** 359 (14–19 Dec) / 370 (7–12 Dec) | **0.9703** |
| 11 | **Intra-week slope** (raw): last 3 d (64.00/day) vs first 3 d (60.667/day) of the base week, over a 4-day centre gap | **1.0981** |

Worked arithmetic for **#2**: 427/440 = 0.970455; ln = −0.029993; /2 = −0.014996 → e^ = **0.985116**.
Worked arithmetic for **#3**: 12758 − 11821 = **937**; 13637 − 12758 = **879**; 879/937 = 0.938100;
ln = −0.063875; /2 = −0.031938 → e^ = **0.968567**.
Worked arithmetic for **#4**: 11821 − 9964 = **1,857**; 13637 − 11821 = **1,816**; 1816/1857 =
0.977921; ln = −0.022326; /4 = −0.005582 → e^ = **0.994434**.
Worked arithmetic for **#5**: 427/497 = 0.859155; ln = −0.151798; /3 = −0.050599 → e^ = **0.950660**.
Worked arithmetic for **#6**: x = 0…9, x̄ = 4.5, Σ(x−x̄)² = 2(20.25+12.25+6.25+2.25+0.25) = **82.5**;
ln y = 6.167516, 6.232448, 6.220590, 6.115892, 6.122493, 6.098074, 6.208590, 6.086775, 6.113682,
6.056784. Σ(x−x̄)·ln y = (−27.753822 − 21.813568 − 15.551475 − 9.173838 − 3.061247) + (3.049037 +
9.312885 + 15.216938 + 21.397887 + 27.255528) = −77.353950 + 76.232275 = **−1.121675**;
slope = −1.121675/82.5 = **−0.0135960**/week → g = e^(−0.013596) = **0.986496**.
Worked arithmetic for **#7**: 12318 − 10920 = **1,398**; 13637 − 12318 = **1,319**; 1319/1398 =
0.943491; ln = −0.058168; /3 = −0.019389 → e^ = **0.980798**.
Worked arithmetic for **#8**: 0.311476 × 0.782353 + 0.672131 × 1.062963 + 0.016393 × 0.583333 =
0.243684 + 0.714456 + 0.009563 = **0.967703** (block-E shares 133/427, 287/427, 7/427).
Worked arithmetic for **#9**: 14–19 Dec = 68+46+53+48+73+71 = **359** in 6 d = 59.8333/day;
8–13 Dec = 68+81+68+53+52+68 = **390** in 6 d = 65.0000/day; 59.8333/65.0000 = 0.920513;
ln = −0.082824; × (7/6) = −0.096628 → e^ = **0.907896**.
Worked arithmetic for **#10**: 14–19 Dec is Mon–Sat = **359**; 7–12 Dec is Mon–Sat = 48+68+81+68+53+52
= **370**; 359/370 = **0.970270**. Identical weekday composition, so no day-of-week correction.
Worked arithmetic for **#11**: last three 48+73+71 = 192 → 64.0000/day (centre 18 Dec); first three
68+68+46 = 182 → 60.6667/day (centre 14 Dec); 64.0000/60.6667 = 1.054945; ln = 0.053477;
× (7/4) = 0.093585 → e^ = **1.098102**. *This is the ensemble's upper outlier and it is an artefact of
the block's shape: a Saturday-ending block that opens across the* ville morte *days and closes on its
two strongest days. Retained as an honest upside estimator but not trusted — the exact mirror of last
run's downside outlier (#11 then 0.790).*

Sorted: 0.9079, 0.9447, 0.9507, 0.9676, 0.9686, 0.9703, 0.9808, 0.9851, 0.9865, 0.9944, 1.0981.
**Median of the eleven = 0.9703; geometric mean = 0.9767** (sum of logs −0.259044, mean −0.023549).
Dispersion of the logs: Σ squared deviations 0.021617, variance (n−1 = 10) 0.0021617 →
**SD = 0.0465 per week**, against 0.0796 last run. Trimming the two extremes (#9 and #11) gives nine
values spanning 0.9447–0.9944 with a much tighter spread still.
**The ensemble's centre fell (median 0.9885 → 0.9703) and its dispersion fell by 42 %.** Nine of the
eleven estimators lie in 0.94–1.00.

### 4e. The level, and the truncation question

Daily confirmations 13–19 December: **68, 68, 46, 53, 48, 73, 71**. Four clean multiples of a week:

* last 7 days (13–19 Dec) = **427** → 61.00/day
* last 14 days (6–19 Dec) = 879/2 = **439.5/week** → 62.79/day
* last 21 days (29 Nov – 19 Dec) = 1319/3 = **439.67/week** → 62.81/day
* last 28 days (22 Nov – 19 Dec) = 1816/4 = **454.0/week** → 64.86/day

Their mean is (427 + 439.5 + 439.667 + 454.0)/4 = 1760.167/4 = **440.04** — but the four readings are
now **monotone decreasing**, which is exactly what a declining series produces and which makes the
mean a *lagging* estimator of the current level. **I use b₀ = 427 cases/week = 61.000/day** — the
realised clean week — a **−6.2 %** revision of last run's 455. *This is the single biggest judgment
call in the run and it is named as such.*

**Robustness check on that call.** Two defensible routes to the +1 weekly-equivalent rate converge:
(a) my route, b₀ = 427 with a +1 factor of 0.990 → **422.73/week**; (b) the lagging-level route,
b₀ = 440.04 with the ensemble median factor 0.9703 → 440.04 × 0.9703 = **426.98/week**. The two differ
by **1.0 %**, well inside the band, so the choice of level estimator and the choice of growth factor
are not separately identified — only their product matters, and both routes give ≈ 423–427/week.

On right-truncation: the anchor day (18 December) is internally complete — its 73 confirmations are
confirmed by the parser's independent extraction, and the following day is published. Two
truncation-like items run in opposite directions: **North Kivu left 27 of 462 samples under analysis
on 18 December and 19 of 311 on 19 December** (a small pipeline that pushes confirmations into the +1
window); and the **Beni morgue holding 98 bodies against a 26 capacity**, mostly long-unclaimed, is an
undated and unquantified pool whose processing would push confirmed *deaths* up. Neither is quantified
well enough to move the median; both widen the upper tail.

### 4f. Central path for cases

Weekly factors applied to b₀ = 427/week, with block centres 16 Dec (base) → 23.5 Dec (the +1
unobserved block 20–27 Dec) → 31 Dec (+2) → 7 Jan (+3) → 14 Jan (+4). The base→+1 centre gap is
7.5 days and the +1→+2 gap 7.5 days rather than 7; at a weekly factor of ~0.98 each half-day is worth
about **0.07–0.12 %**, and I ignore it.

| Block | window | days | weekly factor | cumulative factor | weekly-equivalent rate | treatment |
|---|---|---|---|---|---|---|
| base | 13–19 Dec | 7 | — | 1 | **427 observed and used** | — |
| +1 | **19–27 Dec** | **9** | **0.990** | 0.990000 | 422.73 | **71 observed (19 Dec) + 8 forecast days** |
| +2 | 28 Dec – 3 Jan | 7 | **0.984** | 0.974160 | 415.97 | 7 forecast days |
| +3 | 4–10 Jan | 7 | **0.977** | 0.951754 | 406.40 | 7 forecast days |
| +4 | 11–17 Jan | 7 | **0.969** | 0.922250 | 393.80 | 7 forecast days |

Worked: 427 × 0.990 = **422.730**; × 0.984 = **415.966**; × 0.977 = **406.399**; × 0.969 =
**393.801**. Four-week geometric factor: 0.990 × 0.984 = 0.974160; × 0.977 = 0.951754; × 0.969 =
0.922250; ln = −0.080925; /4 = −0.020231 → **0.97997/week**, i.e. a fade of ~2.0 %/week against last
run's 1.75 %. That sits essentially **at** the eight-week realised geometric mean (0.9783) and
between the ensemble median (0.9703) and the province build (0.9856).

**The +1 median, derived explicitly.**
*Observed part:* **71** cases on 19 December (SitRep N°219, §1a(ii)).
*Forecast part (20–27 Dec, eight days, one extra Sunday):* 422.730 × **1.14317** = **483.25**, then a
**holiday damping of ×0.99** (below) → **478.42**.
+1 median = 71 + 478.42 = **549.42 → 549**.
+2 median = 415.966 × 1.000 × 0.99 (New Year damping) = **411.81 → 412**.
+3 median = 406.399 → **406**. +4 median = 393.801 → **394**. (No damping at +3/+4: any holiday
deficit in +1/+2 partly reappears as catch-up in early January, which is also why the damping is only
1 %.)

Cumulative: 13,566 + 549 = **14,115**; +412 = **14,527**; +406 = **14,933**; +394 = **15,327**.

**A two-province cross-check of the median — and the source of the factors.** Building forward from
the observed composition (Ituri 133, North Kivu 287, others 7) with **Ituri at 0.88 → 0.90 → 0.92 →
0.93** (its two-week geometric is 0.882; I let the decline decelerate as it approaches the floor it
has twice tested), **North Kivu at 1.045 → 1.025 → 1.005 → 0.990** (damping its realised 1.063,
because its largest zone has already turned and because the spatial spread into secondary zones
saturates) and **others at 1.00** throughout (7 cases; four provinces have stopped transmission):

* +1: I 133×0.88 = 117.04; NK 287×1.045 = 272.70 → 299.92; O 7.00 → **423.96**; factor
  423.96/427 = **0.99287**
* +2: 117.04×0.90 = 105.34; 299.92×1.025 = 307.41; 7.00 → **419.75**; factor **0.99008**
* +3: 105.34×0.92 = 96.91; 307.41×1.005 = 308.95; 7.00 → **412.86**; factor **0.98358**
* +4: 96.91×0.93 = 90.13; 308.95×0.990 = 305.86; 7.00 → **402.99**; factor **0.97609**

Four-week geometric from this build: 402.99/427 = 0.943771; ln = −0.057857; /4 = −0.014464 →
**0.98564**. **The published weekly factors (0.990, 0.984, 0.977, 0.969) are the build's shape
(0.993, 0.990, 0.984, 0.976) shifted down by about 0.3–0.7 points per week** toward the eight-week
realised mean and the ensemble, because the build's provincial factors are themselves judgment calls
and the ensemble is the backward-looking discipline on them.

**The judgment calls, named.**
* **+1 set to 0.990, above the newest raw ratio of 0.945 and above the ensemble median of 0.970.**
  *For a higher factor:* the +1 window's first day is already reported at **71**, which is 16 % above
  the week's 61.0/day mean and 7.6 % above the Saturday-adjusted expectation of ~62; North Kivu grew
  6.3 % on a rising denominator with rising positivity and now carries 67.2 % of the flow; the
  province build gives 0.993; the 28-day block ratio is 0.994; epiforecasts' latest growth interval
  (weekly 0.959–1.036) straddles one; the base week lost ~11 cases to the 16 December *ville morte*.
  *For a lower factor:* the raw week-on-week is 0.945; the three-week geometric 0.951; the 14-day
  block ratio 0.969; Ituri's positivity roughly halved; four provinces have stopped transmission.
  **I take a factor between the build and the ensemble, closer to the build at +1 because of the
  observed 19 December reading.**
* **+2 to +4 at 0.984, 0.977, 0.969 — a gently accelerating fade with dated causes.** The causes are
  (i) **Ituri's resumed multi-week decline**, now with a halving of new-sample positivity on a stable
  denominator; (ii) **transmission stopped in four of the eight affected provinces** (WHO
  Director-General, 18–21 December; Bas-Uélé 71 days, Sud-Ubangi 88 days, South Kivu past 42);
  (iii) **Beni, the largest single zone, has turned (127 → 113)**; (iv) **Haut-Uélé front-line
  vaccination at 95 % coverage** and **Ituri at 77.9 % of its 8,000 target**, both population-level
  coverage statements.
  **Explicitly weighed and found not to support a steeper fade:** the **North Kivu vaccination round
  has exhausted its doses** (242 of 10,500 left on 17 December, reserved for a study; daily
  vaccinations down 87.6 % on 16 December), so last run's "the scaled-up North Kivu round bites from
  late December" argument is **withdrawn** — that is the main reason the fade is not steeper than
  2 %/week despite the realised 0.945.
* **Intervention effects, assessed rather than assumed.** Vaccination coverage is now the binding
  constraint rather than the driver: two of three campaigns have run out of doses inside the window.
  Case-management capacity held (North Kivu bed census 579–703, admissions 109–186/day). Contact
  tracing **deteriorated** (82.0 % → 73.5 % → 78.9 %, no province at 95 %, >1,000 contacts lost to
  displacement). Security deteriorated (**138 attacks as of 16 December against 119 on 9 December**).
  On balance the evidence supports a **continuing but modest** reported decline, driven by Ituri and
  by the periphery going quiet, not by a new intervention effect.
* **No turning point is claimed in the reported series within the window.** The median path is
  **549 (9 d), 412, 406, 394** — i.e. per-day 61.0, 58.9, 58.0, 56.3 against the base block's 61.0.
  Cumulative new cases over the four windows (1,761 over 30 days = 58.70/day) are **9.5 % below** the
  last 28 days' 64.86/day. On the median the weekly rate falls 7.7 % over four weeks; anything sharper
  needs the lower half of the band.
* **Christmas, New Year and the 16 December precedent.** +1 contains Christmas Day, +2 New Year's Day.
  INSP has published a situation report on essentially every day since May, including public holidays
  (N°206 … N°219 are consecutive daily), and the two observed shutdown days in this series — 19 October
  and 16 December — produced dips of at most two days followed by rebounds. I therefore impose only a
  **−1 % damping** on the +1 and +2 medians (≈ −5 cases and −4 cases respectively), and rely on σ for
  the rest. If the holidays behave like 16 December, the deficit lands inside the same window and the
  damping is already too large.

**Benchmark checks.**
(a) Implied Rt with the US CDC-cited **average interval between cases of 10–16 days** (mid-point
13 d), Rt = f^(13/7) = f^1.857: at +1 the factor 0.990 → Rt = e^(−0.010050 × 1.857) = **0.9815**; on
the four-week geometric 0.97997 → Rt = e^(−0.020231 × 1.857) = **0.9634**. The median therefore sits
**just below 1 throughout**, inside the 22 December epiforecasts 30 % interval (0.92–1.07) in its
lower half and well inside its 90 % interval (0.70–1.38), and far below the US CDC R0 of 2.51.
(b) Tail Rt, computed from the **published integers** at +4 relative to b₀ = 427 via
g = (new₊₄/427)^(1/4) and Rt = g^1.857:
**P05** 231/427 = 0.540984, ln = −0.614099, /4 = −0.153525 → g = **0.8577**, Rt = **0.752** — close to
the 2007 Uganda BDBV post-intervention point estimate (0.50, CI 0.17–1.15);
**P25** 316/427 = 0.740047, ln = −0.301044, /4 = −0.075261 → g = **0.9275**, Rt = **0.869**;
**P75** 490/427 = 1.147541, ln = 0.137628, /4 = 0.034407 → g = **1.0350**, Rt = **1.066**;
**P95** 672/427 = 1.573770, ln = 0.453534, /4 = 0.113384 → g = **1.1201**, Rt = **1.234** — inside the
2007 pre-control interval (1.55, 1.02–2.36) and below its point estimate.
(c) Throughput, using the two provincial denominators: the median path holds North Kivu near
300/week against the observed 2,182 samples analysed/week, i.e. ~13.7 % positivity, essentially the
observed 13.2 %. The **P95 at +4 of 672/week** implies ~477/week in North Kivu at its current 71 %
share, i.e. ~21.9 % positivity on current volume — above the week's 13.2 % but below the 26 % recorded
on its repeat stream on 19 December, so the top of the band is attainable without a record. The
**P05 at +4 of 231/week** implies ~164/week in North Kivu, ~7.5 % positivity, just above the 6–7 %
printed on 12 December, so the bottom is attainable too.
(d) At Africa CDC's ~3× under-ascertainment (IHR EC 3–4×) the +4 median cumulative maps to
**≈ 46,000 true cases** (46,000–61,300); epiforecasts' own 30 % interval at its 12 December cut was
25,429–30,796 against 13,210 confirmed, i.e. **1.9–2.3×**. Context only; this forecast is of reported
counts.

### 4g. Deaths and CFR — the mean-reversion continues

Same-window new deaths / new cases on the twelve Saturday blocks ending 3 Oct – 19 Dec: **0.44654,
0.51152, 0.47170, 0.55010, 0.52087, 0.48565, 0.53728, 0.54382, 0.49497, 0.62727, 0.58850, 0.57377**.
Twelve-block mean **0.52933** (sum 6.35199).
Pooled trailing ratios, each computed from the cumulatives:
* 7 days (13–19 Dec): 245/427 = **0.57377**
* 14 days (6–19 Dec): (6843−6332)/(13637−12758) = 511/879 = **0.58134**
* 21 days (29 Nov – 19 Dec): 787/1319 = **0.59666**
* 28 days (22 Nov – 19 Dec): 1033/1816 = **0.56883**

Lagged estimator deaths(week t)/cases(week t−1): **0.54084 (14 Nov), 0.53070 (21 Nov), 0.55281
(28 Nov), 0.55533 (5 Dec), 0.60455 (12 Dec), 0.54204 (19 Dec)**; six-value mean **0.55438**. It
remains more stable than the same-window series (spread 0.074 against 0.133).

Crude cumulative CFR: 49.631 % (5 Dec) → 49.947 % (12 Dec) → **50.180 % (19 Dec)** — **+0.23 points
in seven days**, decelerating from +0.32 and +0.45 in the two prior weeks.
Resolved-case CFR: 6843/(6843+3849) = 6843/10692 = **64.00 %**, essentially unchanged from 63.94 %.
Recoveries 3,721 → **3,849** in seven days = **18.3/day**, unchanged from 17.9/day.

**Is the step-up over?** Daily confirmed deaths 13–19 December are **37, 43, 32, 31, 26, 33, 43** —
mean **35.00/day** against **38.00/day** over 6–12 December and **39.43/day** over 29 Nov – 5 Dec. So
the early-December peak has clearly passed. Under Poisson counting noise at 35/day the standard
deviation of a seven-day mean is √(7×35)/7 = **2.24/day**, so the 3.00/day fall from the previous
block is **1.3σ** — suggestive but not decisive on its own; taken with the previous week's fall it is
a two-step decline from 39.4 to 35.0, which is **2.0σ** on the same arithmetic.

**The provincial decomposition of the ratio.** Over block E: Ituri 81/133 = **0.6090**; North Kivu
161/287 = **0.5610**; others 3/7 = **0.4286** (base far too thin to carry). Over block D: Ituri
95/170 = **0.5588**; North Kivu 170/270 = **0.6296**; others 1/12 = **0.0833**. Check at block-E
shares: 0.311476 × 0.6090 + 0.672131 × 0.5610 + 0.016393 × 0.4286 = 0.189689 + 0.377066 + 0.007026 =
**0.573781** against the realised **0.573770** ✓.
**Mix versus level:** holding each province at its block-D ratio and re-weighting to block-E shares
gives 0.311476 × 0.5588 + 0.672131 × 0.6296 + 0.016393 × 0.0833 = 0.174053 + 0.423173 + 0.001366 =
**0.598592**. So of the move from 0.5885 to 0.5738, **about +0.010 is the mix pushing the ratio *up***
(North Kivu carried the higher block-D ratio and gained share) and **about −0.025 is a within-province
fall**. But the two provinces **swapped**: Ituri 0.559 → 0.609 and North Kivu 0.630 → 0.561. At 81 and
161 deaths those single-block provincial ratios have Poisson standard errors of roughly ±0.055 and
±0.038 on the ratio, so **the swap is within noise** and I do **not** read a provincial structural
story into it — I use the two-week pooled provincial ratios as the stable alternative below.

**Why the national ratio continues to ease, from in-repo evidence.**
* **The post-mortem surge of early December has not repeated.** Community deaths were **28 of 43**
  (65 %) on 19 December, consistent with the WHO Director-General's "six in ten deaths occur outside
  treatment centres", repeated nationally on 21 December — the structural driver of a high counted
  ratio is intact but not intensifying.
* **Case management held through the week.** North Kivu admissions ran 109–186/day against 98–191
  exits, and the bed census fell 703 → 623 → 578 as the national isolation census fell 1,143 → 909.
  No collapse of access inside the window.
* **The lagged estimator fell back** from 0.605 to 0.542, i.e. deaths fell relative to the cohort that
  generated them, not only relative to the same week's cases.
* **Against a further fall:** the **Beni morgue is holding 98 bodies against a 26 capacity**, a pool
  of deaths that could enter the confirmed series if processed; **North Kivu's printed provincial CFR
  is 57.2 %** against a national 50.2 % and its share of flow is rising; burial teams were attacked in
  Ituri in the week to 21 December and Ituri's burial completion rate fell to **57 of 73 (78 %)** on
  19 December, so post-mortem ascertainment could rebound either way.

**Central same-window ratio path 0.574, 0.570, 0.566, 0.562** (weekly-equivalent, applied to the
weekly-equivalent case rates of §4f). Construction, with each input named:
* realised block E **0.5738**; 14-day pooled **0.5813**; 21-day **0.5967**; 28-day **0.5688**;
  twelve-block mean **0.5293**; lagged six-mean **0.5544**.
* **Mix-based forward estimate, newest provincial ratios** (Ituri 0.6090, NK 0.5610, others 0.4286)
  at the §4f build's +1 shares (117.04/423.96 = 0.27612, 299.92/423.96 = 0.70742, 7.00/423.96 =
  0.01651): 0.168163 + 0.396849 + 0.007076 = **0.5721**; at the +4 shares (0.22364, 0.75898, 0.01737):
  0.136201 + 0.425771 + 0.007444 = **0.5694**.
* **Mix-based forward estimate, two-week pooled provincial ratios** (Ituri 176/303 = 0.5809, NK
  331/557 = 0.5943, others 4/19 = 0.2105): at +1 shares 0.160382 + 0.420385 + 0.003476 = **0.5842**;
  at +4 shares 0.129899 + 0.451023 + 0.003657 = **0.5846**.
* The two mix estimates bracket at **0.569–0.585** and are essentially **flat across horizons**.
  **I take 0.574 at +1** — the realised block-E value, which sits between the two mix estimates — and
  let it **drift down by 0.004/week** toward the 28-day pooled 0.5688 and the lagged mean 0.5544,
  because single-block ratios in this series mean-revert (they have now mean-reverted downward for
  two consecutive weeks, 0.627 → 0.589 → 0.574) and because the 28-day pooled and the twelve-block
  mean are both below the path. This is a **−0.014 shift from last run's 0.588 → 0.576 path**, the
  direction the +1 scoring demanded.

**The +1 median, derived explicitly.**
*Observed part:* **43** confirmed deaths on 19 December (28 community, 15 in treatment centres).
*Forecast part (20–27 Dec, eight days, one extra Sunday, death weight **1.12698**):*
0.574 × 422.730 = **242.65** weekly-equivalent deaths; × 1.12698 = **273.46**; × 0.99 (holiday
damping, same as cases) = **270.73**.
+1 median deaths = 43 + 270.73 = **313.73 → 314**; cumulative 6,800 + 314 = **7,114**.
* +2: 0.570 × 415.966 = 237.10; × 0.99 = 234.73 → **235**; cumulative **7,349**
* +3: 0.566 × 406.399 = 230.02 → **230**; cumulative **7,579**
* +4: 0.562 × 393.801 = 221.32 → **221**; cumulative **7,800**

*Note on the effective +1 ratio.* The +1 **window** ratio is 314/549 = **0.572**, not 0.574, because
the extra Sunday is much weaker for deaths (0.889) than for cases (1.002) while the observed Saturday
came in strong on both. This is arithmetic, not a second assumption.

Implied deaths/day: 314/9 = **34.9**, 235/7 = **33.6**, 230/7 = **32.9**, 221/7 = **31.6**, against
**35.00/day** observed over 13–19 Dec, **36.50/day** over the last 14 days (511/14), **37.48/day** over
the last 21 (787/21) and **36.89/day** over the last 28 (1033/28). **The median starts at the 7-day
level and fades with the case path.**
Implied crude cumulative CFR: 7114/14115 = **50.40 %**, 7349/14527 = **50.59 %**, 7579/14933 =
**50.75 %**, 7800/15327 = **50.89 %** — a rise of **0.77 points over 30 days (+0.18/week)**, slower
than the +0.23/week just observed. Increment CFR over the four windows **1,000/1,761 = 56.8 %**:
**above** the in-repo historical BDBV band of 25–51 % and above every realised Saturday block except
5 December's 0.627, which is the intended behaviour given the evidence above. The **cumulative** crude
CFR ends at 50.9 % on the median, just inside the historical band, and exceeds 51 % only on the upper
half — a flag, not an error: this outbreak's *increment* ratio has been above the historical band for
months.

*Lag treatment.* I model deaths off same-window cases with an elevated ratio rather than off lagged
cases, because **~65 % of confirmed deaths in this series are community deaths confirmed post-mortem**
(28 of 43 on 19 December; the WHO Director-General's "six in ten", repeated 21 December), for which
the lag between case confirmation and death confirmation is **zero by construction** — the swab
creates both records on the same day. The remaining ~35 % carry a real lag; on a curve moving at
~2.0 %/week that biases the same-window ratio by ~0.35 × 2.0 % ≈ 0.7 % of the ratio (~±0.004), the
same size as the 0.004/week drift I apply. The lagged alternative would give ~0.554 × 427 =
**237/week** at +1, i.e. about 43 + 237 × 1.12698 × 0.99 = **307** over the window, ~2 % below my
median — roughly the **P45** of my +1 death distribution, so the two models are close.

*Where the data were too thin:* the small provinces' block-E total is **7 cases and 3 deaths**, so
their 0.4286 ratio is a rounding artefact and is not extrapolated as such (their case factor is damped
to 1.00 and the ratio enters the mix estimates only for completeness); the Ituri/North Kivu ratio swap
is within Poisson noise and is deliberately *not* given a structural reading; **no national
samples-analysed denominator exists for any December day in this repository**, so the positivity test
could only be run provincially (§4c); and **no value for 20 December exists anywhere in this
repository**, so the prior's +1 could only be scored on a seven-of-eight-day reconstruction (§2a).

### 4h. Intervals — coherent percentile paths and the dependence assumed

**Dependence.** The dominant uncertainty is about the **regime** — whether Ituri's 0.78 week is the
start of a sustained fall or an overshoot; whether North Kivu's spread into Mutwanga, Musienene and
Oicha is a new growth phase or the tail of the Beni wave relocating; whether the exhaustion of
vaccine doses in two provinces shows up inside the window; whether the security collapse
(138 verified attacks, nearly 34,000 displaced, >1,000 contacts lost) suppresses reported counts or
raises them through untraced chains surfacing as community deaths; whether seven months of unpaid
response bonuses in Beni break surveillance. Regimes persist across weeks; week-to-week counting noise
is small by comparison (427 cases per 7-day window implies a Poisson CV of ~4.8 %). I therefore assume
the four weekly increments are **perfectly positively dependent through a single latent draw**: for a
standard normal draw z,

`new_cases(+1) = 71 + 478.42 × e^(0.160 z)` (the 71 is observed and carries no uncertainty)
`new_cases(+h) = median_cases(+h) × e^(σ_h z)` for h = 2,3,4 with `σ = 0.210, 0.272, 0.325`,
`new_deaths(+1) = 43 + 270.73 × e^(0.225 z) + A(p)`,
`new_deaths(+h) = median_deaths(+h) × e^((σ_h + ρ_h) z) + A(p)` with `ρ = 0.075, 0.084, 0.092`
(**the same z**) and `A` the harmonisation add-on of §4i. Combined death exponents **0.225 (on the
unobserved part of +1), 0.285, 0.356, 0.417**.

Using the same z for deaths encodes that an upside case path is a detection-degraded,
community-death-heavy, North-Kivu-weighted path and therefore carries a higher death:case ratio,
while a downside case path is one in which live-case finding collapsed, which also raises the ratio a
little; the monotone choice is the conservative one. **A consequence worth stating:** the implied
increment death:case ratio never falls below ~0.48 even at P05 (111/231 at +4), i.e. this structure
does **not** contain a scenario in which cases fall *and* the death ratio collapses back to its
September level of 0.45. That is a deliberate restriction of the lower tail for deaths, justified by
the lag mechanism and by the ~65 % community-death share, but it is an assumption and it is the one I
would most expect to be wrong.
Each reported percentile is **one internally consistent scenario path** in which a path that is low at
+1 stays low at +2…+4. Consequently `cumulative = anchor + Σ new` holds **exactly at every
percentile**, and in particular the +1 cumulative quantile equals anchor + the matching +1 new
quantile. This is the *widest* coherent choice for the cumulative (perfect dependence maximises the
sum's spread).

**Calibrating the case width.** Week-on-week log ratios of the sixteen non-overlapping Saturday-ending
weeks (563, 596, 472, 395, 477, 434, 477, 509, 503, 453, 456, 445, 497, 440, 452, 427):
+0.056963, −0.233262, −0.178093, +0.188631, −0.094473, +0.094473, +0.064937, −0.011858, −0.104699,
+0.006601, −0.024418, +0.110516, −0.121816, +0.026912, **−0.056876**. Mean −0.018431; Σ squared
deviations 0.184682, variance (n−1 = 14) 0.0131916 → **SD = 0.1149 per week**.
Restricted to the **last eight** ratios (−0.011858, −0.104699, +0.006601, −0.024418, +0.110516,
−0.121816, +0.026912, −0.056876): mean −0.021955, Σ squared deviations 0.038898, variance
(n−1 = 7) 0.0055569 → **SD = 0.0746** (against 0.0787 last run).
I use **s_noise = 0.095**, about 1.27× the recent-regime value and below the full-series value. It is
*unchanged* from last run on a deliberate netting: the daily chain now reconciles against a second
extraction on five of six days and the wires reproduce the anchor row exactly (which argues for less),
while Christmas falls inside +1, New Year inside +2, and the series' own 19 December row is blank
(which argues for more).
Trend uncertainty from the eleven ensemble g values of §4d: SD **0.0465**, down from 0.0796.
I use **s_trend = 0.065**, above the ensemble SD because the ensemble's tightness understates a live
structural disagreement (my ensemble median says 0.970, the province build says 0.986, epiforecasts'
30 % interval runs 0.959–1.036) that the backward-looking estimators cannot see.
Mechanical combination at horizon h = √(0.095² + (h × 0.065)²):
h=1 √(0.009025+0.004225) = **0.1151**; h=2 √(0.009025+0.016900) = **0.1610**;
h=3 √(0.009025+0.038025) = **0.2169**; h=4 √(0.009025+0.067600) = **0.2768**.

**Delivered spreads: 0.160 (on the unobserved eight days of +1), 0.210, 0.272, 0.325** — above the
mechanical value by 1.39×, 1.30×, 1.25×, 1.17×, i.e. **the same inflation discipline as the last five
runs** (1.10–1.39). Because 71 of the +1 median's 549 is certain, the *effective* multiplicative
spread on the +1 window is 0.160 × (478.42/549.42) = **0.139**, so the delivered +1 band is materially
narrower than last run's 0.155 even though the per-day exponent is slightly larger.
Reasons the width is **narrower in absolute terms** than last run (0.155/0.218/0.280/0.335), each tied
to something measured this run: the prior's +1 landed at **P37 on both metrics** — inside the central
30 % band; **ensemble log-SD fell 0.0796 → 0.0465**; **recent-regime week-on-week SD fell
0.0787 → 0.0746**; the anchor week contains **no backlog dump** (daily max 1.20× the mean, the
cleanest in months); the daily increments are confirmed by a second extraction path on five of six
days; the provincial decomposition closes to within the unallocated 7 cases / 3 deaths; **one of the
nine +1 days is already reported**; and **a wire reproduces the anchor row (13,566 / 6,800) exactly**.
Reasons the width is **not cut further**: **Christmas Day falls inside +1 and New Year's Day inside
+2**, reporting conditions with **no precedent in this series**; the **+1 window is 9 days** with an
extra Saturday *and* an extra Sunday, and the Sunday factor is demonstrably unstable (0.985 last run,
1.002 this run); the series' **19 December row is blank** while the narrative publishes it; **no
national samples-analysed denominator exists for December**; **contact follow-up fell to 73.5 %** with
no province at 95 % and more than 1,000 contacts lost to displacement; **Beni response workers are
seven months unpaid** with only a ministerial pledge to date; and **Ituri and North Kivu are moving in
opposite directions**, which is a genuine open regime question.

A 50 % interval at +1 is 71 + 478.42 × e^(±0.6745 × 0.160) = **500–604** and a 90 % interval
71 + 478.42 × e^(±1.645 × 0.160) = **439–693**. Note that "the level is unchanged at 61.0/day and only
the calendar is applied" (427 × 1.28892 = 550) sits essentially at the median; "last week's −5.5 %
repeats" (≈ 71 + 478.42 × 0.955 ≈ 528) sits at about P33; and "the 28-day block ratio 0.994 is the
truth" (≈ 553) sits at about P52.

| Path | +1 increment (9 d) | implied four-week weekly g | implied Rt | death:case at +1 → +4 | Scenario |
|---|---|---|---|---|---|
| **P05** | 439 | 0.858 | 0.75 | 0.524 → 0.481 | Ituri's 0.78 week is the new rate, North Kivu's secondary-zone spread burns out within a fortnight, the four quiet provinces stay quiet, and peripheral ascertainment keeps degrading so that fewer infections are ever confirmed |
| **P25** | 500 | 0.928 | 0.87 | 0.552 → 0.528 | A real but modest decline: the 14-day block ratio (0.969) turns out to be the signal and the +1 strength the noise; deaths follow cases down at a ratio near the 28-day pooled 0.569 |
| **P50** | 549 | 0.980 | 0.96 | 0.572 → 0.561 | A ~2 %/week erosion: Ituri keeps falling but decelerating, North Kivu plateaus then slowly declines as its secondary-zone spread saturates, the periphery stays quiet, deaths run at ~0.57 of cases and crude CFR drifts to ~50.9 % |
| **P75** | 604 | 1.035 | 1.07 | 0.593 → 0.598 *before* the add-on; unchanged with it (A = 0 at p ≤ 0.75) | North Kivu's third growth week is a phase, not noise: Mutwanga, Musienene and Oicha convert as Beni did, the exhaustion of vaccine doses bites, and the Ituri 0.78 week was an overshoot of the *ville morte* fortnight |
| **P95** | 693 | 1.120 | 1.23 | 0.639 → 0.665 *with* the add-on (0.653 without) | Renewed reported growth: displacement from renewed fighting seeds untraced chains that surface as post-mortem confirmations through late December and January, the Beni morgue backlog is processed into the confirmed-death series, surveillance pay disputes degrade live-case finding so the counted ratio rises, and **a fresh data-standardisation exercise adds ~30 to cumulative deaths by +4** |

(The "implied four-week weekly g" and "implied Rt" columns are the values computed in §4f(b) from the
published +4 integers relative to b₀ = 427, with Rt = g^1.857.)

**Case increments and cumulatives (19 quantiles).** +1 increment = 71 + 478.42 × e^(0.160 z);
+2/+3/+4 = 411.81/406.40/393.80 × e^(σ_h z) with z = −1.6449, −1.2816, −1.0364, −0.8416, −0.6745,
−0.5244, −0.3853, −0.2533, −0.1257, 0, +0.1257, +0.2533, +0.3853, +0.5244, +0.6745, +0.8416, +1.0364,
+1.2816, +1.6449.

| | +1 (9 d) | +2 | +3 | +4 | cum +1 | cum +2 | cum +3 | cum +4 |
|---|---|---|---|---|---|---|---|---|
| lo90 (P05) | 439 | 292 | 260 | 231 | 14,005 | 14,297 | 14,557 | 14,788 |
| lo80 (P10) | 461 | 315 | 287 | 260 | 14,027 | 14,342 | 14,629 | 14,889 |
| lo70 (P15) | 476 | 331 | 307 | 281 | 14,042 | 14,373 | 14,680 | 14,961 |
| lo60 (P20) | 489 | 345 | 323 | 300 | 14,055 | 14,400 | 14,723 | 15,023 |
| lo50 (P25) | 500 | 357 | 338 | 316 | 14,066 | 14,423 | 14,761 | 15,077 |
| lo40 (P30) | 511 | 369 | 352 | 332 | 14,077 | 14,446 | 14,798 | 15,130 |
| lo30 (P35) | 521 | 380 | 366 | 347 | 14,087 | 14,467 | 14,833 | 15,180 |
| lo20 (P40) | 530 | 390 | 379 | 363 | 14,096 | 14,486 | 14,865 | 15,228 |
| lo10 (P45) | 540 | 401 | 393 | 378 | 14,106 | 14,507 | 14,900 | 15,278 |
| **median** | **549** | **412** | **406** | **394** | **14,115** | **14,527** | **14,933** | **15,327** |
| hi10 (P55) | 559 | 423 | 421 | 410 | 14,125 | 14,548 | 14,969 | 15,379 |
| hi20 (P60) | 569 | 434 | 435 | 428 | 14,135 | 14,569 | 15,004 | 15,432 |
| hi30 (P65) | 580 | 447 | 451 | 446 | 14,146 | 14,593 | 15,044 | 15,490 |
| hi40 (P70) | 591 | 460 | 469 | 467 | 14,157 | 14,617 | 15,086 | 15,553 |
| hi50 (P75) | 604 | 474 | 488 | 490 | 14,170 | 14,644 | 15,132 | 15,622 |
| hi60 (P80) | 618 | 491 | 511 | 518 | 14,184 | 14,675 | 15,186 | 15,704 |
| hi70 (P85) | 636 | 512 | 539 | 552 | 14,202 | 14,714 | 15,253 | 15,805 |
| hi80 (P90) | 658 | 539 | 576 | 597 | 14,224 | 14,763 | 15,339 | 15,936 |
| hi90 (P95) | 693 | 582 | 636 | 672 | 14,259 | 14,841 | 15,477 | 16,149 |

Worked examples: P05 at +1 = 71 + 478.42 × e^(0.160 × −1.6449) = 71 + 478.42 × e^(−0.263184) =
71 + 478.42 × 0.768607 = 71 + 367.72 = 438.72 → **439**. P95 at +4 = 393.80 × e^(0.325 × 1.6449) =
393.80 × e^(0.534593) = 393.80 × 1.706756 = 672.12 → **672**. P75 at +3 = 406.40 × e^(0.272 × 0.6745)
= 406.40 × e^(0.183464) = 406.40 × 1.201374 = 488.24 → **488**. P25 at +2 = 411.81 ×
e^(0.210 × −0.6745) = 411.81 × e^(−0.141645) = 411.81 × 0.867929 = 357.42 → **357**.
Cumulative check at P95: 13,566 + 693 = 14,259; +582 = 14,841; +636 = 15,477; +672 = **16,149** ✓.
Cumulative check at the median: 13,566 + 549 = 14,115; +412 = 14,527; +406 = 14,933; +394 =
**15,327** ✓.
Cumulative check at P05: 13,566 + 439 = 14,005; +292 = 14,297; +260 = 14,557; +231 = **14,788** ✓.

### 4i. The death-reconciliation add-on — held at +30

Previous runs cut the allowance from +60 to +30 against the possibility that a fresh
data-standardisation exercise adds retrospectively to the national confirmed-death series. This run:

* The national chain **6,598 → 6,843 is continuous, monotone and gap-free**, and the parser's daily
  deaths match the CSV steps on five of six days (one-unit divergence on 13 December, §1a(i)).
* Provincial deaths close to within the 3 unallocated deaths in "other provinces": Ituri +81, North
  Kivu +161 (§1a(iii)).
* Ituri's cumulative confirmed deaths stand at **4,170 on 19 December**, far above the harmonised
  **3,750** quoted for 29 October, so the October gap remains fully absorbed.

The risk is **not zero** and arguably rose this week: the **Beni morgue is holding 98 bodies against a
26 capacity**, mostly long-unclaimed; Ituri's burial completion rate fell to **78 %** on 19 December
with 3–9 swab failures a day all week; North Kivu left 19–27 samples under analysis on each of
18–19 December; and the suspected series remains frozen pending data standardisation, so an exercise
is explicitly outstanding. This outbreak has run four documented harmonisation exercises (June, July,
August, October) and **every documented revision has been upward**. I therefore **hold R = 30** —
purely a fresh-exercise allowance with no identified arithmetic gap behind it — **only in the top
quartile**, applied **only to deaths** (the national *case* series has never been disturbed by any
harmonisation, so no case add-on is made).

**Implementation.** Let `a(p)` = 0 for p ≤ 0.75; 0.20 at p = 0.80; 0.45 at 0.85; 0.72 at 0.90; 1.00
at 0.95; and let one quarter of the add-on accrue in each of the four intervals. Then the add-on to
`new` deaths at **every** horizon is `0.25 × 30 × a(p)` = 7.5 × a(p) = **+0 (≤hi50), +2 (hi60),
+3 (hi70), +5 (hi80), +8 (hi90)**, and the cumulative add-on at p = 0.95 runs **+8, +16, +24, +32**
across +1…+4 (at p = 0.90: +5, +10, +15, +20; at 0.85: +3, +6, +9, +12; at 0.80: +2, +4, +6, +8).
By construction the add-on is non-negative, non-decreasing in p and non-decreasing in h, so all
required orderings survive and `cumulative = anchor + Σ new` still holds exactly at every quantile.

**Death ρ.** The empirical weekly log-SD of the same-window death:case ratio, computed from the ten
Saturday-block ratios 0.47170, 0.55010, 0.52087, 0.48565, 0.53728, 0.54382, 0.49497, 0.62727, 0.58850,
0.57377 (logs −0.751413, −0.597655, −0.652197, −0.722371, −0.621199, −0.609174, −0.703197, −0.466330,
−0.530179, −0.555527; mean −0.620924; Σ squared deviations 0.072156; variance (n−1 = 9) 0.0080173)
is **0.0895** — up slightly from 0.0876 last run. I use ρ = **0.065, 0.075, 0.084, 0.092**. Combined
death exponents: **0.225 (unobserved part of +1), 0.285, 0.356, 0.417**.

**Death increments and cumulatives (19 quantiles)**, with +1 = 43 + 270.73 × e^(0.225 z) + A and
+2/+3/+4 = 234.73/230.02/221.32 × e^((σ_h+ρ_h) z) + A:

| | +1 (9 d) | +2 | +3 | +4 | cum +1 | cum +2 | cum +3 | cum +4 |
|---|---|---|---|---|---|---|---|---|
| lo90 (P05) | 230 | 147 | 128 | 111 | 7,030 | 7,177 | 7,305 | 7,416 |
| lo80 (P10) | 246 | 163 | 146 | 130 | 7,046 | 7,209 | 7,355 | 7,485 |
| lo70 (P15) | 257 | 175 | 159 | 144 | 7,057 | 7,232 | 7,391 | 7,535 |
| lo60 (P20) | 267 | 185 | 170 | 156 | 7,067 | 7,252 | 7,422 | 7,578 |
| lo50 (P25) | 276 | 194 | 181 | 167 | 7,076 | 7,270 | 7,451 | 7,618 |
| lo40 (P30) | 284 | 202 | 191 | 178 | 7,084 | 7,286 | 7,477 | 7,655 |
| lo30 (P35) | 291 | 210 | 201 | 188 | 7,091 | 7,301 | 7,502 | 7,690 |
| lo20 (P40) | 299 | 218 | 210 | 199 | 7,099 | 7,317 | 7,527 | 7,726 |
| lo10 (P45) | 306 | 226 | 220 | 210 | 7,106 | 7,332 | 7,552 | 7,762 |
| **median** | **314** | **235** | **230** | **221** | **7,114** | **7,349** | **7,579** | **7,800** |
| hi10 (P55) | 321 | 243 | 241 | 233 | 7,121 | 7,364 | 7,605 | 7,838 |
| hi20 (P60) | 330 | 252 | 252 | 246 | 7,130 | 7,382 | 7,634 | 7,880 |
| hi30 (P65) | 338 | 262 | 264 | 260 | 7,138 | 7,400 | 7,664 | 7,924 |
| hi40 (P70) | 348 | 273 | 277 | 275 | 7,148 | 7,421 | 7,698 | 7,973 |
| hi50 (P75) | 358 | 284 | 292 | 293 | 7,158 | 7,442 | 7,734 | 8,027 |
| hi60 (P80) | 372 | 300 | 312 | 316 | 7,172 | 7,472 | 7,784 | 8,100 |
| hi70 (P85) | 388 | 318 | 336 | 344 | 7,188 | 7,506 | 7,842 | 8,186 |
| hi80 (P90) | 409 | 343 | 368 | 383 | 7,209 | 7,552 | 7,920 | 8,303 |
| hi90 (P95) | 443 | 383 | 421 | 447 | 7,243 | 7,626 | 8,047 | 8,494 |

Worked examples: P05 at +1 deaths = 43 + 270.73 × e^(0.225 × −1.6449) = 43 + 270.73 × e^(−0.370103)
= 43 + 270.73 × 0.690663 = 43 + 186.98 = 229.98 → **230**. P95 at +4 deaths = 221.32 ×
e^(0.417 × 1.6449) + 8 = 221.32 × e^(0.685923) + 8 = 221.32 × 1.985613 + 8 = 439.46 + 8 = 447.46 →
**447**. P75 at +2 deaths = 234.73 × e^(0.285 × 0.6745) + 0 = 234.73 × e^(0.192233) = 234.73 ×
1.211946 = 284.48 → **284**. P80 at +3 deaths = 230.02 × e^(0.356 × 0.8416) + 2 = 230.02 × 1.349334
+ 2 = 310.37 + 2 = 312.37 → **312**.
Cumulative check at the median: 6,800 + 314 = 7,114; +235 = 7,349; +230 = 7,579; +221 = **7,800** ✓.
Cumulative check at P05: 6,800 + 230 = 7,030; +147 = 7,177; +128 = 7,305; +111 = **7,416** ✓.
Cumulative check at P95: 6,800 + 443 = 7,243; +383 = 7,626; +421 = 8,047; +447 = **8,494** ✓.

The implied increment death:case ratio band at +4 runs **0.481 (P05, 111/231)** to **0.665 (P95,
447/672)**, against this outbreak's realised Saturday-block range of 0.447–0.627; the top exceeds the
realised maximum by 0.038 (0.012 of that from the reconciliation add-on — without it, P95 at +4 would
be 439/672 = 0.653), and the bottom sits just above the realised minimum. The intended reading: the
top of the death band is part detection-degradation, part mix shift toward North Kivu's 57.2 %
provincial CFR, part morgue-backlog processing, part reporting event; the bottom is a
mean-reversion-to-the-lagged-mean path rather than a return to the September ratio.

**How the width changes across horizons, and why.** On the **weekly-new case increment** the 90 %
width as a share of the median runs 254/549 = **46.3 %**, 290/412 = **70.4 %**, 376/406 = **92.6 %**,
441/394 = **111.9 %** — against last run's 51.6 / 73.2 / 95.4 / 116.0 %, i.e. **narrower at every
horizon**, and most sharply at +1 where one of nine days is already reported. On **deaths** the same
widths are 213/314 = **67.8 %**, 236/235 = **100.4 %**, 293/230 = **127.4 %**, 336/221 = **152.0 %** —
wider than cases at every horizon by the ρ term. The widening with horizon is driven almost entirely
by trend uncertainty compounding (s_trend × h dominates s_noise from h = 2 onward): at h = 1 the noise
term is 0.095 against a trend term of 0.065; at h = 4 it is 0.095 against 0.260.

## 5. Self-check

* **Ordering.** Every row is ascending lo90 ≤ lo80 ≤ … ≤ lo10 ≤ median ≤ hi10 ≤ … ≤ hi90, verified
  value by value for all 16 rows. All values are non-negative integers.
* **Window definitions.** `new` at +1 covers the **9-day** bridging interval 19–27 December
  (`days_from_anchor` = 9; one extra Saturday and one extra Sunday; explicit day-weights 1.28892 for
  cases and 1.26579 for deaths on the full window, 1.14317 and 1.12698 on the eight unobserved days);
  `new` at +2/+3/+4 covers the 7 days ending 3 Jan, 10 Jan and 17 Jan respectively
  (`days_from_anchor` = 16, 23, 30).
* **Cumulative coherence.** Every cumulative quantile ≥ anchor (13,566 cases / 6,800 deaths) and
  non-decreasing across horizons; at +1, cumulative = anchor + the matching `new` quantile at **all
  19 quantiles** (e.g. cases P20: 13,566 + 489 = 14,055 ✓; deaths P85: 6,800 + 388 = 7,188 ✓).
* **Row count and header.** 16 rows (2 metrics × 2 types × 4 horizons) plus the exact header line
  required by the specification.
* **Traceability.** Every CSV value is median × e^(exponent × z) (+ the observed 19 December component
  at +1, + the add-on for deaths above hi50), with the medians built in §4f/§4g, the exponents in
  §4h/§4i and the z grid listed in §4h; four worked examples per metric let a reader reproduce any
  cell.
* **Provenance.** Every current-outbreak figure traces to `data/processed/DRC_numerical_data_daily.csv`,
  its metadata JSON, the four INSP-derived summary JSONs, or the four `data/web_research` summary
  JSONs, each named in §1 with the value taken.
