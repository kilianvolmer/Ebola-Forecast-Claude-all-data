# Four-week reported-numbers forecast — 2026 Bundibugyo (BDBV) outbreak, DR Congo

**forecast_date:** 2026-12-15 (pipeline runtime contract)
**Information cutoff:** 2026-12-15T06:08Z — only material committed in this repository at or before that time
**Output:** `/home/user/Ebola-Forecast-Claude-all-data/forecasts/numbers/2026-12-15.csv` (16 rows, DRC only)
**Prior (not copied; scored in §2):** `forecasts/numbers/2026-12-08.csv` + `reasoning/2026-12-08_numbers-forecast.md`.
No `prior_forecasts/` mount this run, per the runtime contract.

**Headline — the fall I projected last week did not happen; the series is a plateau, and the death
ratio has partly mean-reverted.** On Saturday-ending weeks confirmed cases went **497 → 440 → 452**
(week-on-week ratio **1.027**, not the 0.984 I assumed) while confirmed deaths went **246 → 276 →
266**. The same-window death:case ratio fell back from **0.627 to 0.589**. Structurally the two
epicentres have decoupled: **Ituri is flat at 171 → 170 cases/week after a four-week fade**, while
**North Kivu grew 253 → 270 (×1.067)** and now supplies **59.7 %** of national confirmations. I
therefore **raise the level 452 → 455 cases/week**, **flatten the four-week geometric weekly factor
from 0.971 to 0.9825** (a 1.75 %/week fade instead of 2.9 %), **cut the death-ratio path from
0.600→0.582 to 0.588→0.576**, and **narrow the bands slightly** (σ 0.165/0.230/0.295/0.350 →
**0.155/0.218/0.280/0.335**) because the prior's +1 landed at ≈P55 for cases and ≈P52 for deaths,
the recent-regime week-on-week dispersion fell, and all internal chains reconcile exactly.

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
| `data/processed/DRC_numerical_data_daily.csv` | DRC daily cumulative confirmed cases / deaths / recoveries / suspected-in-isolation, now to **2026-12-12**. New rows since last run: 12-06 **12840/6384/3612/970**, 12-07 **12888/6416/3637/1013**, 12-08 **12956/6445/3658/1073**, 12-09 **13037/6495/3671/1082**, 12-10 **13105/6545/3683/1053**, 12-11 **13158/6575/3715/1083**, 12-12 **13210/6598/3721/1082**. No blank cells, no negative daily step, **no retrospective revision of any earlier cell** (12-05 still 12758/6332, as last run) |
| `data/processed/DRC_numerical_data_daily_metadata.json` | Provenance (INSP sitreps via the INRB-UMIE/BDBV2026-Data GitHub CSVs). GitHub CSV `latest_date` **2026-12-12**, `latest_value` **13210 cases / 6598 deaths / 3721 recoveries / 1082 suspected in isolation**. `insp_fallback` 2026-12-12 = SitRep **N°212**. Suspected series frozen at 2026-08-04 / 2026-07-11. **Seven new `github_parser_conflicts` (12-06 … 12-12), all resolved `github_retained`** — and all seven are the *same* parser artefact: the PDF parser picked up the **daily-new** cell instead of the cumulative one (12-06 parser 82/52, 12-07 48/32, 12-08 68/29, 12-09 81/50, 12-10 68/50, 12-11 53/30, 12-12 52/23). Every one of those parser values equals the CSV's own daily increment for that day (§1a(i)), so the "conflicts" are in fact an **independent confirmation of all fourteen daily increments in the anchor week**, not a data disagreement |
| `data/spread-summaries/spread_summary.json` | Day-by-day INSP narrative to **2026-12-12** (`last_confirmed_case_date 2026-12-12`, status `active`). National new confirmed cases and deaths with community/treatment-centre splits and provincial splits for 6–12 Dec (§1a). Cumulative at the anchor: **13,210 confirmed cases and 6,598 confirmed deaths (case fatality 49.9 %)**. Provincial cumulatives at the anchor: **Ituri 8,590 / 4,089 (CFR 47.6 %)**, **North Kivu 3,863 / 2,212 (CFR 57.3 %)**, **Haut-Uélé 608 / 252**. Zone detail on 12 Dec: Ituri 14, North Kivu 35 (Beni 14, Katwa 8, Oicha 6, Butembo 1, …), Haut-Uélé 3 (Watsa 2, Isiro 1); "Ituri and North Kivu alone concentrating 94 %" of the day's confirmations |
| `data/npi-summaries/npi_summary.json` | **North Kivu laboratory throughput by day** (the only province with a complete December denominator series): 6 Dec 264 received / 253 tested (48 positives); 7 Dec 181 received, all analysed (35 positives); 8 Dec 290 received, all analysed (195 from living persons, 73 from deaths, 22 re-samples); 9 Dec 301 received / 299 analysed; 10 Dec 217 received / 210 analysed (positivity 15 % new, 10 % repeat, **20 % on samples from deaths**); 11 Dec 293 received / 259 analysed (16 positives among 169 new samples, 9 %); 12 Dec 306 received / 300 analysed (13 positives among 194 new samples, 6–7 %). Contact follow-up **75.0 % (6 Dec) → 81.2 % (7) → 81.6 % (8) → 83.8 % (9) → 80.0 % (10) → 82.8 % (11) → 82.0 % (12)**, all below the 95 % threshold, North Kivu (78.5 % on 12 Dec) and Haut-Uélé (75.4 %) the weakest and **only four provinces carrying contacts at all** |
| `data/context-summaries/context_summary.json` | Ituri positivity on new samples: **19 of 107 (17.8 %) on 6 Dec, 14 of 58 (24 %) on 10 Dec, 15 of 116 (12.9 %) on 11 Dec** — i.e. a small, volatile Ituri denominator. Laboratory pillar names an explicit **analysis backlog in Ituri** on 6 Dec and pending/non-conforming samples in Bas-Uélé and Tshopo through 12 Dec (Tshopo: 46 samples collected 7–11 Dec for **one** analysed with a valid result). Point-of-entry reporting completeness 29–100 % by province; Haut-Uélé collapsed to **29.4 % on 12 Dec**. Post-mortem ascertainment still leaks: five bodies intercepted at Ituri crossings on 8 Dec with no swab. Front-line-worker infections carried at **272** on 8–12 Dec |
| `data/pharma-summaries/pharma_summary.json` | **The North Kivu vaccination round restarted and is now running hard.** Cumulative vaccinated **7,495 (3 Dec) → 8,019 (9 Dec) → 8,365 (10 Dec) → 9,336 (12 Dec) out of 10,500 doses received**, i.e. ~460/day on 12 Dec, with **124 high-risk contacts** vaccinated that day and 1,163 doses left. Haut-Uélé front-line vaccination at **8,162 of 8,687 pre-registered**. North Kivu case-management throughput: 186 admissions / 159 exits (9 Dec), 137/131 (10), 112/115 (11), 110/119 (12), bed census 679 → 685 → 682 → **673 (177 confirmed, 496 suspected; 26 critically ill)**, occupancy ~79 %. A therapeutic platform for confirmed Bundibugyo disease continues at scale in Tshopo and elsewhere (population-level service statement only; **no protocol, product-handling, dosing or regimen detail is used, restated or reconstructed anywhere in this file**) |
| `data/web_research/{other_findings,effectiveness,acceptance,flexible}_summary.json` | Refreshed this run (newest `date_published`/`date_accessed` **2026-12-15**). Material used: (a) **Reuters (10 Dec), AP (11 Dec), Al Jazeera (11 Dec) and MediaCongo (12 Dec) all carry 13,037 / 6,495** — the CSV's **9 December** row exactly; the wires have converged on one tally, with only the cut-off attribution inconsistent. (b) **WHO Director-General to the UN Security Council, 9 December**: **119 verified attacks on health care since May**, a request (not a decision) for a **six-month humanitarian truce**, and "**six in ten deaths occurred outside treatment centres**". (c) **Acceptance**: a general shutdown (*ville morte*) was called for **Wednesday 16 December** in Beni and Butembo by two youth organisations protesting response management — **inside the +1 window**; as of 15 December no report exists of whether it was observed. Precedent: the 19 October "Stop Ebola" shutdown in North Kivu was widely observed and left **no visible dip** in the national daily series (17 Oct 40, 18 Oct 97, **19 Oct 85**, 20 Oct 67). (d) **President Tshisekedi devoted part of his 14 December state-of-the-nation address to the outbreak**, calling for heightened vigilance. (e) **Gavi Board (10 Dec)**: a further US$50 m from the First Response Fund may be used for vaccine access, on top of the initial US$50 m. (f) **epiforecasts BVDOutbreakSize was NOT refreshed this run** — the newest snapshot is still the development build of **8 December (data to 4 December)**: latest reproduction number **0.98–1.12 (30 % CrI), 0.77–1.48 (90 %)**; latest growth rate **−0.002 to +0.009/day (30 %)** → weekly **0.986–1.065**; cumulative infections 24,565–29,106 (30 %), ~1.5–3.0× confirmed; CFR 0.49–0.54 (30 %). Its health-zone forecast for the week to 11 December put **Beni at ~147 (90 %: 80–240)** — scored in §1a(v). (g) Standing context retained: historical BDBV CFR **25–51 %**; US CDC **R0 2.51** and **average interval between cases 10–16 days**; 2007 Uganda BDBV Rt **1.55 (1.02–2.36)** pre-control, **0.50 (0.17–1.15)** post; Africa CDC ~3× under-ascertainment (IHR EC 3–4×) |
| `data/processed/README_bdbv2026_mobility_data.md` + `data/raw/bdbv2026_mobility_data/manifest.json` | Manifest `checked_at` **2026-07-27T00:18:32Z**; snapshot unchanged for a twenty-first week; the only outbreak-overlapping layers (Flowminder short trips) end **2026-06-08**. Used qualitatively only; **no mobility number enters a DRC-only count forecast** |

*Safety note.* Laboratory lines are used only as **population-level surveillance denominators** (how
many samples were received/analysed, what share were positive) and as statements that a facility was
or was not operational; burial and swabbing lines only as surveillance-completeness counts;
vaccination and treatment lines only as coverage, service-availability and population-level outcome
statements. No sampling, handling, assay, diagnostic, treatment, dosing, prophylaxis or
trial-protocol detail from any source is used, restated or reconstructed here, and none is needed for
a count forecast. Where a source mixed such material with population-level findings I took only the
high-level finding and left the rest out.

### 1a. Reconciling the sources

**(i) The daily case chain closes exactly on all seven new days — twice over.** The INSP narrative
gives national new confirmed cases of **82 (6 Dec), 48 (7), 68 (8), 81 (9), 68 (10), 53 (11), 52
(12)**. The CSV's daily differences are 12840−12758 = **82**; 12888−12840 = **48**; 12956−12888 =
**68**; 13037−12956 = **81**; 13105−13037 = **68**; 13158−13105 = **53**; 13210−13158 = **52** —
identical on every day. Sum 82+48 = 130; +68 = 198; +81 = 279; +68 = 347; +53 = 400; +52 = **452** =
13210 − 12758 ✓. The **parser values logged in the seven `github_parser_conflicts` for those same
days are 82, 48, 68, 81, 68, 53, 52** — the identical set, confirming the increments from a second
extraction path.

**(ii) The death chain closes exactly too.** Narrative national confirmed deaths where printed:
**52 (6 Dec), 32 (7), 30 (11), 23 (12)**; CSV steps 6384−6332 = 52; 6416−6384 = 32; 6445−6416 = 29;
6495−6445 = 50; 6545−6495 = 50; 6575−6545 = 30; 6598−6575 = 23. The parser conflict log supplies the
three days the narrative omits: **29 (8 Dec), 50 (9), 50 (10)** — matching the CSV exactly.
Sum 52+32 = 84; +29 = 113; +50 = 163; +50 = 213; +30 = 243; +23 = **266** = 6598 − 6332 ✓.
Community deaths on the four printed days: 36+15+15+14 = 80; treatment-centre deaths 16+17+15+9 =
57; 80+57 = **137** = 52+32+30+23 ✓. **Community share 80/137 = 58.4 %**, consistent with the WHO
Director-General's "six in ten deaths occurred outside treatment centres" (9 December).

**(iii) Provincial reconciliation closes from both directions.** Daily provincial case splits:
*Ituri* 32, 11, 28, 39, 24, 22, 14 = **170**; *North Kivu* 49, 36, 38, 41, (not printed), 29, 35;
*Haut-Uélé* 1, 1, 2, 0, (not printed), 2, 3; *Tshopo* 0, 0, 0, 1, 0, 0, 0 = **1**.
Endpoint check from the provincial cumulatives: Ituri **8,420 / 3,994 (5 Dec) → 8,590 / 4,089
(12 Dec)** = **+170 cases, +95 deaths**; North Kivu **3,593 / 2,042 → 3,863 / 2,212** = **+270 cases,
+170 deaths**; Haut-Uélé **597 / 251 → 608 / 252** = **+11 cases, +1 death**.
Cases: 170 + 270 + 11 + 1 (Tshopo) = **452** ✓ — but the printed daily splits for the five days North
Kivu is itemised sum to 228, leaving 42 for 10 December against the 44 implied by that day's
national 68 minus Ituri's 24, **a one-case residual I cannot allocate** (most likely a province not
named in the day's list). Deaths: 95 + 170 + 1 = **266** ✓ exactly.

**(iv) Structural read: the two epicentres have decoupled.** Block C = 29 Nov – 5 Dec, block D =
6–12 Dec, both exactly 7 days, so no per-day rescaling is needed.

| Province | C: 29 Nov – 5 Dec | **D: 6–12 Dec** | D/C | share of D | deaths C | deaths D | death:case D |
|---|---|---|---|---|---|---|---|
| **Ituri** | 171 | **170** | **0.9942** | **37.6 %** | 99 | 95 | **0.5588** |
| **North Kivu** | 253 | **270** | **1.0672** | **59.7 %** | 168 | 170 | **0.6296** |
| Haut-Uélé + Tshopo + others | 16 | **12** | **0.7500** | **2.7 %** | 3 | 1 | 0.0833 |
| **National (CSV)** | **440** | **452** | **1.0273** | 100 % | **276** | **266** | **0.5885** |

Worked: 170/171 = 0.994152; 270/253 = 1.067194; 12/16 = 0.750000; 452/440 = 1.027273.
Structural identity check against block-C shares (171/440 = 0.388636, 253/440 = 0.575000,
16/440 = 0.036364): 0.388636 × 0.994152 + 0.575000 × 1.067194 + 0.036364 × 0.750000 = 0.386363 +
0.613637 + 0.027273 = **1.027273** ✓ (exact).
**Read: Ituri's four-week fade has stopped at a floor of ~170/week** (its weekly ratios are now
1.208, 0.813, 0.930, 0.868, **0.994**) **and North Kivu has resumed growing** (0.748, 1.396, 1.123,
1.000, **1.067**). The small provinces' 16 → 12 is on a base too thin to extrapolate.

**(v) Scoring the external model's health-zone call.** The 8 December epiforecasts build forecast
**Beni ≈ 147 new confirmed cases (90 %: 80–240) for the week to 11 December**. Beni's cumulative
table entry stands at **1,347 on 12 December**; the province-wide North Kivu week was **270**, of
which the printed Beni days inside it are 14 (12 Dec) against a provincial total of 35 that day —
i.e. Beni is running at roughly 15–20/day, so a week near **110–140**. The external forecast was
therefore **plausible at its lower half and the model's national growth signal (weekly 0.986–1.065)
bracketed the realised 1.027 almost exactly**. That is a point in favour of *not* projecting a steep
fade this run.

**(vi) External corroboration is now exact.** Reuters (10 Dec), AP (11 Dec), Al Jazeera (11 Dec) and
MediaCongo (12 Dec) all reproduce **13,037 / 6,495** = the CSV's **9 December** row exactly. The
stale-republication problem of previous runs has cleared. This argues for the narrower band chosen in
§4h.

**(vii) Disagreements and gaps, carried openly.**
(a) The one-case provincial residual on 10 December (§1a(iii)).
(b) **No national samples-analysed total is published in the December narrative** in this repository,
only provincial ones. I therefore **cannot run the clean national positivity decomposition that was
the discriminating test last run**; I substitute the North Kivu denominator series (§4c), which is
the province carrying 59.7 % of the flow, and flag the loss of the national test explicitly.
(c) **Tshopo collected and received 46 samples over 7–11 December for one analysed with a valid
result**, and Haut-Uélé's point-of-entry reporting completeness collapsed to 29.4 % on 12 December.
Small-province ascertainment is degrading, which is one reason their 16 → 12 is damped, not
extrapolated.
(d) The WHO Director-General's 9 December Security Council statement gives "**more than 12,700
confirmed cases, over 6,300 deaths**" — the AP report of 9 December notes this is roughly 300 cases
and 190 deaths **below** the ministry figure published 24–48 hours later. This is a speaker lag, not
a data disagreement; **I use the series**.

## 2. Scoring the prior run

### 2a. The 2026-12-08 run's +1 (horizon_date 2026-12-13) — **observed only to 2026-12-12**

The prior run anchored at 2026-12-05 (**12,758 / 6,332**); its +1 was Sunday **13 December**, an
**8-day** window (6–13 December). **The repository series stops at 12 December**, so seven of those
eight days are observed and the eighth — Sunday 13 December — is not in this repository at all.

*Observed seven days (6–12 Dec):* **452 cases**, **266 deaths**.
*Eight-day reconstruction:* the missing day is a Sunday. Over the last six Sundays (1 Nov – 6 Dec)
case increments were 65, 70, 56, 65, 48, 82 = **386**, mean **64.33/day**, against 2,743/42 =
**65.31/day** over the same 42 days — a **Sunday case factor of 0.985**. At the current rate
(452/7 = 64.57/day) that gives 63.6 for 13 December → **≈ 515 cases**. Sunday *death* increments over
the same six Sundays were 23, 31, 25, 22, 26, 52 = **179**, mean **29.83/day**, against 1,495/42 =
**35.60/day** — a **Sunday death factor of 0.838**; at 266/7 = 38.00/day that gives 31.8 → **≈ 298
deaths** (I use 299 below, the unrounded 266 + 32.5).

| Quantity (13 Dec, 8 d) | Prior median | lo50–hi50 | lo90–hi90 | **Observed (7 d)** | **Reconstructed (8 d)** | Verdict |
|---|---|---|---|---|---|---|
| DRC cases new | **503** | 450–563 | 384–660 | **452** | **≈ 515** | **2.4 % low**; realisation at the prior's **≈ P56** |
| DRC deaths new | **295** | 252–346 | 201–442 | **266** | **≈ 299** | **1.4 % low**; realisation at the prior's **≈ P52** |

Worked percentile arithmetic on the reconstruction. **Cases:** 515/503.48 = 1.022881; ln = 0.022623;
divided by the prior's +1 exponent 0.165 gives **z = +0.1371** → Φ ≈ **0.555**. **Deaths:**
299/295.148 = 1.013051; ln = 0.012967; divided by the prior's combined +1 death exponent 0.235 gives
**z = +0.0552** → Φ ≈ **0.522**. **Both inside the central 20 % band — the best-centred +1 pair in
this series.**

The decomposition. The prior assumed b₀ = 452/week with a +1 weekly factor of **0.984**
(weekly-equivalent 444.8). The realised Saturday-week level was **452**, so the **level was exactly
right and the factor was 1.6 % low**: the realised week-on-week ratio was **452/440 = 1.027**, not
0.984. The prior assumed a weekly-equivalent death:case ratio of **0.600**; the realised figure is
266/(452) = **0.589** on the observed week and 299/1.1197 ÷ (515/1.1407) = 266.4/451.5 = **0.590** on
the reconstruction — **1.7 % high**. Both errors are small and in the direction of
*over-projecting decline*.

### 2b. The twenty-round record of the central weekly growth assumption for cases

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
| **2026-12-08** | **0.984 (b₀ = 452/wk)** | **1.027** | **≈ 4 % low** |

Twenty rounds in, the lesson is the same and now doubly demonstrated in consecutive weeks: **the
most recent window's direction is the worst available predictor**. Two runs ago I believed an
up-week and the series fell 11.5 %; last run I believed a down-week and it rose 2.7 %. The realised
weekly ratios over the last six weeks are **1.007, 1.018, 0.976, 1.117, 0.885, 1.027** — a plateau
with ±12 % noise and no trend. The right response is **not** to chase 1.027 upward either: it is to
sit very close to one, with a small documented fade, and let the band carry the rest.

### 2c. Four changes made as a result

1. **The level rises 452 → 455 cases/week** (§4e), the mean of the 7-, 14-, 21- and 28-day readings
   (452, 446, 463, 458.5) — a **+0.7 %** revision. The level estimator has been stable for three
   runs and needed no real change.
2. **The growth path flattens**: the +1 weekly factor moves **0.984 → 0.990** and the four-week
   geometric **0.971 → 0.9825** (§4f) — a 1.75 %/week fade instead of 2.9 %. Still a fade, with the
   dated causes in §4f, but materially gentler, because last run over-projected decline and because
   North Kivu is growing.
3. **The death-ratio path falls 0.600→0.582 to 0.588→0.576** (§4g). The realised same-window ratio
   mean-reverted 0.627 → **0.589**, exactly as the prior's "single-block ratios mean-revert" note
   predicted; the 28-day pooled is **0.562** and the ten-block mean **0.533**, both below the path,
   so the path keeps a mild downward drift.
4. **σ narrows slightly** (0.165/0.230/0.295/0.350 → **0.155/0.218/0.280/0.335**) because the +1 pair
   landed at P56/P52, the recent-regime week-on-week log-SD fell **0.0861 → 0.0787**, the ensemble
   log-SD fell **0.1159 → 0.0796**, the daily chains now reconcile against *two* independent
   extractions, and four wires reproduce a CSV row exactly. It does **not** narrow further because
   the +1 window is still 8 days with two Sundays, a *ville morte* is called for 16 December inside
   it, +2 contains Christmas Day and +3 the New Year, and the national positivity denominator is
   unavailable this run.

## 3. Frame

* **Day-of-week, verified from first principles.** 2024-01-01 was a Monday; 2024 is a leap year
  (366 mod 7 = 2) → 2025-01-01 Wednesday; 2025 = 365 d (mod 7 = 1) → **2026-01-01 Thursday**.
  Day-of-year of 2026-12-12 = 31+28+31+30+31+30+31+31+30+31+30+12 = **346**; (346−1) mod 7 =
  345 mod 7 = 2 (345 = 7×49 + 2); Thursday + 2 = **Saturday**, so the anchor is a **Saturday**.
  2026-12-15 has doy = 349; 348 mod 7 = 5 (348 = 7×49 + 5); Thursday + 5 = **Tuesday** ✓
  (forecast_date). Horizon Sundays: 2026-12-20 doy 354, 353 mod 7 = 3 (353 = 7×50 + 3) ✓;
  2026-12-27 doy 361, 360 mod 7 = 3 ✓; 2027-01-03 = 2026-12-27 + 7 ✓; 2027-01-10 = +7 ✓.
  These are the first four Sundays strictly after Tuesday 2026-12-15 (13 December is a Sunday but is
  *before* the forecast date, so it is not a horizon).
* **Anchor.** `anchor_date` = **2026-12-12**, the latest date on or before the cutoff on which the
  DRC series reports cumulative confirmed cases or deaths (it is the CSV's last row and is complete
  for both metrics; metadata `latest_date` agrees). `anchor` = **13,210 confirmed cases** and
  **6,598 confirmed deaths**. Supporting detail at that date: crude CFR 6598/13210 = **49.947 %**;
  recoveries **3,721**; **1,082 suspected cases in isolation**; 69 affected health zones across eight
  provinces.
* **Horizons** (the first four Sundays strictly after 2026-12-15): **+1 = 2026-12-20,
  +2 = 2026-12-27, +3 = 2027-01-03, +4 = 2027-01-10**, with `days_from_anchor` = **8 / 15 / 22 / 29**
  (12 Dec → 20 Dec is 8 days; +7 each thereafter).
* **Bridging interval.** The anchor is a Saturday, so **`new` at +1 spans 8 days (13–20 December
  inclusive)** and contains **two Sundays** (13 and 20 Dec) and one of every other weekday. +2
  (21–27 Dec, containing **Christmas Day**), +3 (28 Dec – 3 Jan, containing **New Year's Day**) and
  +4 (4–10 Jan) are 7 days each, each with one of every weekday, aligned with the base block. Note
  that 13 and 14 December have already occurred in real time but **no value for either exists
  anywhere in this repository**, so they are forecast like the rest. On the median path the series
  crosses **14,000 reported confirmed cases on about 25 December** ((14,000 − 13,724)/63.4 per day ≈
  4.4 days after 20 December) and **7,000 reported confirmed deaths on about 23 December**
  ((7,000 − 6,895)/37.0 ≈ 2.8 days after 20 December).
* **Country.** DRC only. Uganda is `ended`; Nigeria declared itself Ebola-free on 7 December; Kenya,
  France, Germany and Switzerland are exported/medevac records with no DRC in-country effect
  (**ECDC's 10 December update adds no new imported case or medical evacuation**). Haut-Uélé,
  Tshopo, Bas-Uélé, Sud-Ubangi, Nord-Ubangi and South Kivu are DRC transmission settings with no
  independent series in the repo and sit inside the national total. Cross-border risk belongs to the
  spillover forecast.

## 4. The arithmetic

### 4a. Weekly-new confirmed, on Saturday-ending weeks

Cumulative cases at the Saturday boundaries 08-29, 09-05, 09-12, 09-19, 09-26, 10-03, 10-10, 10-17,
10-24, 10-31, 11-07, 11-14, 11-21, 11-28, 12-05, 12-12 = 6041, 6604, 7200, 7672, 8067, 8544, 8978,
9455, 9964, 10467, 10920, 11376, 11821, 12318, 12758, 13210 → weekly new
**563, 596, 472, 395, 477, 434, 477, 509, 503, 453, 456, 445, 497, 440, 452**.
Deaths on the same boundaries (2911, 3175, 3475, 3699, 3901, 4114, 4336, 4561, 4841, 5103, 5323,
5568, 5810, 6056, 6332, 6598) → **264, 300, 224, 202, 213, 222, 225, 280, 262, 220, 245, 242, 246,
276, 266**.

| 7 days ending | Cases | cases/day | Deaths | deaths/day | death:case |
|---|---|---|---|---|---|
| 2026-11-14 (Sat) | 11376−10920 = **456** | 65.14 | 5568−5323 = **245** | 35.00 | 0.5373 |
| 2026-11-21 (Sat) | 11821−11376 = **445** | 63.57 | 5810−5568 = **242** | 34.57 | 0.5438 |
| 2026-11-28 (Sat) | 12318−11821 = **497** | 71.00 | 6056−5810 = **246** | 35.14 | 0.4950 |
| 2026-12-05 (Sat) | 12758−12318 = **440** | 62.86 | 6332−6056 = **276** | 39.43 | 0.6273 |
| **2026-12-12 (Sat, base block)** | **13210−12758 = 452** | **64.57** | **6598−6332 = 266** | **38.00** | **0.5885** |

**The 7-day rolling case total, day by day** (`cum(t) − cum(t−7)`) for the seven days to the anchor:
**474 (12-06), 462 (12-07), 464 (12-08), 479 (12-09), 480 (12-10), 443 (12-11), 452 (12-12)**.
Mean = 3254/7 = **464.9/week**. It rose 440 → 480 to mid-week and then fell back, ending at 452 —
a plateau, not a trend. The same for deaths: 288 (12-06), 280, 260, 279, 299, 277, **266** — again
no trend, with the 10 December peak reflecting that day's 20-%-positivity batch of
post-mortem samples in North Kivu.

**The daily case path**: 82, 48, 68, 81, 68, 53, 52 over 6–12 December. The maximum (82) is
**1.27×** the window mean of 64.57/day — a clean block by this series' standards (last week's 5
December reading was 1.43× and the 17 November backlog dump 1.70×). **There is no visible backlog
dump, testing step or truncation artefact inside the anchor week.** The within-week shape is
nevertheless front-loaded, because the Saturday-ending block opens on an unusually strong Sunday
(82, against a six-Sunday mean of 64.3) and closes on an unusually weak Saturday (52, against a
six-Saturday mean of 61.2). That shape is why estimators #4 and #11 in §4d sit far below the rest,
and why I discount them.

### 4b. Weekday structure of the base period (needed for the 8-day +1 weight)

Mean daily confirmations by weekday over the six weeks 1 November – 12 December (42 days; the CSV has
no 11-02 row, so 11-02 and 11-03 are carried as the two-day step 136 split 68/68):

| | Sun | Mon | Tue | Wed | Thu | Fri | Sat |
|---|---|---|---|---|---|---|---|
| cases, total over 6 wk | 386 | 369 | 441 | 438 | 384 | 358 | 367 |
| cases, mean/day | **64.33** | 61.50 | 73.50 | 73.00 | 64.00 | 59.67 | 61.17 |

Check: 386+369+441+438+384+358+367 = **2,743** = 13210 − 10467 ✓; overall mean 2743/42 = **65.31**.
**Sunday case factor = 64.33/65.31 = 0.985.** An 8-day window with one extra Sunday is worth
1 + 0.985/7 = **1.1407 weeks** of average days.
Sunday *death* increments over the same six Sundays: 23, 31, 25, 22, 26, 52 = **179**, mean
**29.83**, against 1,495/42 = **35.595** → **Sunday death factor 0.838**; 8-day death weight
1 + 0.838/7 = **1.1197**.
*Judgment call named.* Last run's five-Sunday estimate was 0.923 and a ten-Sunday estimate running
back to 4 October would give 72.6/66.66 = **1.089** — i.e. the Sunday effect is **not stable**; it
was above average in October and below average in late November. I use the six-week window because it
matches the regime I am forecasting; the alternatives move the +1 case median by −0.8 % (0.923) to
+1.3 % (1.089), well inside the band, and this instability is one reason σ₁ is not cut further.

### 4c. Is the plateau real, or a testing effect? (the test, degraded this run)

**The national samples-analysed total is not published in this repository for any day in December**,
so last run's exact national decomposition (denominator ratio × positivity ratio = case ratio) cannot
be rerun. I state that plainly rather than substitute a reconstructed number.

What is available is **North Kivu's own denominator**, for the province carrying **59.7 %** of
national confirmations:

| Day (Dec) | samples received | analysed | national new cases |
|---|---|---|---|
| 6 | 264 | 253 | 82 |
| 7 | 181 | 181 | 48 |
| 8 | 290 | 290 | 68 |
| 9 | 301 | 299 | 81 |
| 10 | 217 | 210 | 68 |
| 11 | 293 | 259 | 53 |
| 12 | 306 | 300 | 52 |

North Kivu received **1,852** samples over the seven days (264+181 = 445; +290 = 735; +301 = 1,036;
+217 = 1,253; +293 = 1,546; +306 = **1,852**) and analysed **1,792** (253+181 = 434; +290 = 724;
+299 = 1,023; +210 = 1,233; +259 = 1,492; +300 = **1,792**), i.e. **264.6 received/day and 256.0
analysed/day**, with **60 samples (3.2 %) left pending**. Its 270 confirmations on 1,792 analysed
samples is a pooled **15.1 %** positivity. Within the week its printed new-sample positivity falls
**15 % (10 Dec) → 9 % (11 Dec) → 6–7 % (12 Dec)** while the *denominator rises* 210 → 259 → 300: the
province was testing more at the end of the week and finding proportionally less. That is the
opposite of a testing-contraction artefact and it is the single most useful discriminating fact
available this run — but it covers one province and three days, so I weight it as *support for not
projecting growth*, not as evidence of decline.

Against it: Ituri's own denominator is small and volatile (107 new samples on 6 Dec, **58** on
10 Dec, 116 on 11 Dec) and INSP named an **analysis backlog in Ituri** on 6 December; Tshopo
analysed **one** valid result from 46 samples over 7–11 December; Haut-Uélé's point-of-entry
completeness collapsed to 29.4 % on 12 December. So the periphery's ascertainment is degrading while
the two epicentres' is roughly stable.

**What this licenses.** A median essentially *at* the current level with a small fade. It does **not**
license projecting growth from the 1.027 week (one noisy draw, §2b), and it does not license a steep
decline either.

### 4d. Central growth — an ensemble of eleven

All computed here, by hand, from in-repo data.

| # | Framing | g/week |
|---|---|---|
| 1 | Last **Saturday-week ratio** 452 / 440 | **1.0273** |
| 2 | **Monday–Saturday like-for-like** 370 (7–12 Dec) / 392 (30 Nov–5 Dec) | **0.9439** |
| 3 | **Structural**, provincial weekly ratios × current (block-D) shares | **1.0313** |
| 4 | **Last 6 days vs preceding 6 days**, scaled to a week | **0.8772** |
| 5 | Non-overlapping **14-day blocks**: 942 (15–28 Nov) → 892 (29 Nov – 12 Dec) | **0.9731** |
| 6 | Non-overlapping **28-day blocks**: 1,921 (18 Oct – 14 Nov) → 1,834 (15 Nov – 12 Dec) | **0.9885** |
| 7 | **Geometric mean of the last three weekly ratios**: (452/445)^(1/3) | **1.0052** |
| 8 | **Two-week national per-week**: √(452/497) | **0.9537** |
| 9 | Log-linear fit to the ten non-overlapping **Saturday-ending weeks** 434, 477, 509, 503, 453, 456, 445, 497, 440, 452 | **0.9959** |
| 10 | Non-overlapping **21-day blocks**: 1,354 (1–21 Nov) → 1,389 (22 Nov – 12 Dec) | **1.0085** |
| 11 | **Intra-week slope** (raw): last 3 d (57.67/day) vs first 3 d (66.00/day) of the base week, over a 4-day centre gap | **0.7896** |

Worked arithmetic for **#2**: 7–12 Dec is Mon–Sat = 48+68+81+68+53+52 = **370**; 30 Nov–5 Dec is
Mon–Sat = 60+58+66+67+51+90 = **392**; 370/392 = **0.943878**. Identical weekday composition, so no
day-of-week correction is needed.
Worked arithmetic for **#3**: 0.376106 × 0.994152 + 0.597345 × 1.067194 + 0.026549 × 0.750000 =
0.373906 + 0.637486 + 0.019912 = **1.031304** (block-D shares 170/452, 270/452, 12/452).
Worked arithmetic for **#4**: 7–12 Dec = **370** in 6 d = 61.6667/day; 1–6 Dec = 58+66+67+51+90+82 =
**414** in 6 d = 69.0000/day; 61.6667/69.0000 = 0.893720; ln = −0.112341; × (7/6) = −0.131064 →
e^ = **0.877167**.
Worked arithmetic for **#5**: 12318 − 11376 = **942**; 13210 − 12318 = **892**; 892/942 = 0.946921;
ln = −0.054530; /2 = −0.027265 → e^ = **0.973104**.
Worked arithmetic for **#6**: 11376 − 9455 = **1,921**; 13210 − 11376 = **1,834**; 1834/1921 =
0.954711; ln = −0.046353; /4 = −0.011588 → e^ = **0.988479**.
Worked arithmetic for **#7**: 452/445 = 1.015730; ln = 0.015608; /3 = 0.005203 → e^ = **1.005217**.
Worked arithmetic for **#8**: 452/497 = 0.909457; ln = −0.094900; /2 = −0.047450 → e^ = **0.953658**.
Worked arithmetic for **#9**: x = 0…9, x̄ = 4.5, Σ(x−x̄)² = 2(20.25+12.25+6.25+2.25+0.25) = **82.5**;
ln y = 6.073045, 6.167516, 6.232448, 6.220590, 6.115892, 6.122493, 6.098074, 6.208590, 6.086775,
6.113682. Σ(x−x̄)·ln y = (−27.328703 − 21.586306 − 15.581120 − 9.330885 − 3.057946) + (3.061247 +
9.147111 + 15.521475 + 21.303713 + 27.511569) = −76.884960 + 76.545115 = **−0.339845**;
slope = −0.339845/82.5 = **−0.00411933**/week → g = e^(−0.0041193) = **0.995889**.
Worked arithmetic for **#10**: 11821 − 10467 = **1,354**; 13210 − 11821 = **1,389**; 1389/1354 =
1.025849; ln = 0.025520; /3 = 0.008507 → e^ = **1.008543**.
Worked arithmetic for **#11**: last three 68+53+52 = 173 → 57.6667/day (centre 11 Dec); first three
82+48+68 = 198 → 66.0000/day (centre 7 Dec); 57.6667/66.0000 = 0.873742; ln = −0.134958;
× (7/4) = −0.236177 → e^ = **0.789646**. *This is the ensemble's lower outlier and it is an artefact
of the block's shape: a Saturday-ending block opens on the strongest Sunday of the last six weeks
(82) and closes on one of the weakest Saturdays (52). Retained as an honest downside estimator but
not trusted — this is the exact mirror of last run's upside outlier, #11 then being 1.371.*

Sorted: 0.7896, 0.8772, 0.9439, 0.9537, 0.9731, 0.9885, 0.9959, 1.0052, 1.0085, 1.0273, 1.0313.
**Median of the eleven = 0.9885; geometric mean = 0.9604** (sum of logs −0.443971, mean −0.040361).
Dispersion of the logs: Σ squared deviations 0.063293, variance (n−1 = 10) 0.0063293 →
**SD = 0.0796 per week**, against 0.1159 last run. Trimming the two extremes (#11 and #3) gives nine
values spanning 0.8772–1.0273 with geometric mean **0.9738** and SD of logs **0.0476**.
**The ensemble's centre is essentially unchanged (median 0.9863 → 0.9885) and its dispersion has
fallen by a third.** Seven of the eleven estimators lie in 0.95–1.04.

### 4e. The level, and the truncation question

Daily confirmations 6–12 December (CSV steps): **82, 48, 68, 81, 68, 53, 52**. Six readings of the
current weekly level:

* last 7 observed days (6–12 Dec) = **452** → 64.57/day
* last 6 days (7–12 Dec): 370/6 = 61.667/day → **431.7/week**
* last 9 days (4–12 Dec): 593/9 = 65.889/day → **461.2/week**
* last 14 days (29 Nov – 12 Dec): 892/2 = **446.0/week** → 63.71/day
* last 21 days (22 Nov – 12 Dec): 1389/3 = **463.0/week** → 66.14/day
* last 28 days (15 Nov – 12 Dec): 1834/4 = **458.5/week** → 65.50/day

The four clean multiples of a week (452, 446, 463, 458.5) have mean (452+446+463+458.5)/4 =
1819.5/4 = **454.875**. **I use b₀ = 455 cases/week = 65.000/day** — a **+0.7 %** revision of last
run's 452/week. The level estimator has now been within ±1 % for three consecutive runs, which is
why it carries no inflation this time.

On right-truncation: the anchor day is internally complete — 12 December's 52 confirmations close
against the provincial splits (Ituri 14 + North Kivu 35 + Haut-Uélé 3 = 52) and against the parser's
independent extraction. Two truncation-like items run in opposite directions: **North Kivu left six
of 306 samples under analysis on 12 December and 34 of 293 on 11 December** (a small pipeline that
would push confirmations from 12 December into the +1 window); and **Ituri's named analysis backlog**
plus **Tshopo's 46-samples-for-one-result** are a larger, undated pipeline whose clearance would push
+1 **up**. Neither is quantified well enough to move the median; both widen σ₁.

### 4f. Central path for cases

Weekly factors applied to b₀ = 455/week, with block centres 9 Dec (base) → 16.5 Dec (+1) → 24 Dec
(+2) → 31 Dec (+3) → 7 Jan (+4). The base→+1 and +1→+2 centre gaps are 7.5 days rather than 7; at a
weekly factor of ~0.99 that half-day is worth 0.99^0.0714 = 0.99928, i.e. **0.07 %**, and I ignore it.

| Block | window | days | weekly factor | cumulative factor | weekly-equivalent rate | day-weight | median new |
|---|---|---|---|---|---|---|---|
| base | 6–12 Dec | 7 | — | 1 | 452 observed / **455 used** | 1.000 | 452 observed |
| +1 | **13–20 Dec** | **8** | **0.990** | 0.990000 | 450.45 | **1.1407** | **514** |
| +2 | 21–27 Dec | 7 | **0.985** | 0.975150 | 443.69 | 1.000 | **444** |
| +3 | 28 Dec – 3 Jan | 7 | **0.980** | 0.955647 | 434.82 | 1.000 | **435** |
| +4 | 4–10 Jan | 7 | **0.975** | 0.931756 | 423.95 | 1.000 | **424** |

Worked: 455 × 0.990 = **450.450**; × 0.985 = **443.693**; × 0.980 = **434.819**; × 0.975 =
**423.948**. Four-week geometric factor: 0.990 × 0.985 = 0.975150; × 0.980 = 0.955647; × 0.975 =
0.931756; ln = −0.070685; /4 = −0.017671 → **0.98248/week**, i.e. a fade of ~1.75 %/week against last
run's 2.9 %. That sits just **below** the ensemble median (0.9885) over the four weeks while the +1
factor (0.990) sits essentially *at* it.

**The +1 day-weight, derived explicitly** (§4b): the window is 13–20 December = 8 days containing
**two Sundays** and one each of Mon–Sat; the seven weekday factors sum to 7 by construction, so the
window is worth 7 + 0.985 = **7.985 average days** = 7.985/7 = **1.1407 weeks**.
+1 median = 450.450 × 1.1407 = **513.83 → 514**.

Cumulative: 13210 + 514 = **13,724**; +444 = **14,168**; +435 = **14,603**; +424 = **15,027**.

**A two-province cross-check of the median — and the source of the factors.** Building forward from
the observed composition (Ituri 170, North Kivu 270, others 12) with Ituri at 0.96 → 0.97 → 0.97 →
0.97 (its four-week fade flattened to 0.994 last week, so I damp it back toward, but not to, 1),
North Kivu at 1.01 → 1.00 → 0.98 → 0.97 (damping its realised 1.067 hard, then letting the scaled-up
vaccination round and the Beni/Katwa ring work erode it) and the small provinces at 1.05 → 1.00 →
1.00 → 1.00 (damped toward 1 on a 12-case base with visibly degrading ascertainment):

* +1: I 170×0.96 = 163.20; NK 270×1.01 = 272.70; O 12×1.05 = 12.60 → **448.50**; factor
  448.50/452 = **0.99226**
* +2: 163.20×0.97 = 158.30; 272.70×1.00 = 272.70; 12.60×1.00 = 12.60 → **443.60**; factor **0.98908**
* +3: 158.30×0.97 = 153.55; 272.70×0.98 = 267.25; 12.60 → **433.40**; factor **0.97701**
* +4: 153.55×0.97 = 148.94; 267.25×0.97 = 259.23; 12.60 → **420.77**; factor **0.97086**

Four-week geometric from this build: 420.77/452 = 0.930907; ln = −0.071574; /4 = −0.017894 →
**0.98227** — matching the published path's **0.98248** to three decimals. **The published weekly
factors (0.990, 0.985, 0.980, 0.975) are a smoothed version of the province build's
(0.992, 0.989, 0.977, 0.971)**, applied to b₀ = 455 rather than to the observed 452.

**The judgment calls, named.**
* **+1 set to 0.990, below the newest raw ratio of 1.027 and at the ensemble median.** *For a higher
  factor:* North Kivu grew 6.7 % and supplies 59.7 % of the flow; the structural build is 1.031; the
  21-day block ratio is 1.009; the external model's weekly interval (0.986–1.065) brackets 1.027 and
  its Beni call was broadly right. *For a lower factor:* the 14-day block ratio is 0.973; the
  two-week per-week is 0.954; North Kivu's own new-sample positivity fell 15 % → 9 % → 6–7 % across
  10–12 December on a *rising* denominator; the ten-week log-linear fit is 0.996. **I take the
  ensemble median.**
* **+2 to +4 at 0.985, 0.980, 0.975 — a gentle, compounding fade with dated causes, not
  extrapolation.** The causes are (i) the **North Kivu vaccination round restarted and scaled**
  (7,495 on 3 Dec → **9,336 of 10,500 doses on 12 Dec**, ~460/day, with 124 high-risk contacts on
  12 December alone), biting from roughly ten days later at the US CDC-cited average interval between
  cases of 10–16 days — i.e. from late December, inside +2/+3/+4; (ii) **Haut-Uélé front-line
  vaccination at 8,162 of 8,687 pre-registered**; (iii) **Ituri's own multi-week decline** from
  ~250/week in early November to 170/week; (iv) **18 of the 69 affected health zones at 42 days with
  no new case** (health-ministry figures via RFI, 8 December, carried forward from last run);
  (v) **Gavi's additional US$50 m for vaccine access** (10 December), which supports continuity of
  supply rather than an immediate epidemiological effect. It is deliberately gentler than last run
  because last run over-projected decline by 4 %.
* **No turning point is claimed in the reported series within the window.** The median path is
  **514 (8 d), 444, 435, 424** — i.e. per-day 64.3, 63.4, 62.1, 60.6 against the base block's 64.6.
  Cumulative new cases over the four windows (1,817 over 29 days = 62.66/day) are **4.3 % below** the
  last 28 days' 65.50/day. A turning-point claim would require a material fall; on the median the
  weekly rate falls 6.7 % over four weeks, and the lower half of the band is needed for anything
  sharper.
* **Christmas, New Year and the 16 December *ville morte*.** +2 contains Christmas Day, +3 New
  Year's Day, and +1 contains the shutdown called for Wednesday 16 December in Beni and Butembo. INSP
  has reported on essentially every day since May, including public holidays, and the 19 October
  "Stop Ebola" shutdown — widely observed in North Kivu — left **no visible dip** in the national
  daily series (17 Oct 40, 18 Oct 97, **19 Oct 85**, 20 Oct 67). I therefore impose **no** holiday or
  shutdown dip on the median; all three are reasons σ is not cut further.

**Benchmark checks.**
(a) Implied Rt with the US CDC-cited **average interval between cases of 10–16 days** (mid-point
13 d), Rt = f^(13/7) = f^1.857: at +1 the factor 0.990 → Rt = e^(−0.010050 × 1.857) = **0.9815**; on
the four-week geometric 0.98248 → Rt = e^(−0.017671 × 1.857) = **0.9677**. The median therefore sits
**just below 1 throughout**, inside the epiforecasts 30 % interval (0.98–1.12) at its very bottom and
well inside its 90 % interval (0.77–1.48), and far below the US CDC R0 of 2.51.
(b) Tail Rt, computed from the **published integers** at +4 relative to b₀ = 455 via
g = (new₊₄/455)^(1/4) and Rt = g^1.857:
**P05** 244/455 = 0.536264, ln = −0.623278, /4 = −0.155820 → g = **0.8557**, Rt =
e^(−0.155820 × 1.857) = **0.749** — close to the 2007 Uganda BDBV post-intervention point estimate
(0.50, CI 0.17–1.15);
**P25** 338/455 = 0.742857, ln = −0.297252, /4 = −0.074313 → g = **0.9284**, Rt = **0.871**;
**P75** 531/455 = 1.167033, ln = 0.154434, /4 = 0.038609 → g = **1.0394**, Rt = **1.074**;
**P95** 736/455 = 1.617582, ln = 0.480911, /4 = 0.120228 → g = **1.1278**, Rt = **1.250** — inside
the 2007 pre-control interval (1.55, 1.02–2.36) and below its point estimate.
(c) Throughput, using North Kivu's denominator as the only December one available: the median path
holds North Kivu near 270/week against ~256 samples analysed/day = 1,792/week, i.e. ~15 % positivity,
exactly the observed block-D figure. The **P95 at +4 of 736/week** implies a national ~105/day, which
at North Kivu's current 59.7 % share and its current analysed volume would need ~24 % provincial
positivity — above the week's 15 % but below the 20 % recorded on its 10 December post-mortem batch,
so the top of the band is attainable without a record. The **P05 at +4 of 244/week = 34.9/day**
implies ~8 % provincial positivity, above the 6–7 % printed on 12 December, so the bottom is
attainable at current volume too.
(d) At Africa CDC's ~3× under-ascertainment (IHR EC 3–4×) the +4 median cumulative maps to
**≈ 45,100 true cases** (45,100–60,100); epiforecasts' own 30 % interval at its 4 December cut was
24,565–29,106 against 12,668 confirmed, i.e. **1.9–2.3×**. Context only; this forecast is of reported
counts.

### 4g. Deaths and CFR — a partial mean-reversion

Same-window new deaths / new cases on the eleven Saturday blocks ending 3 Oct – 12 Dec: **0.44654,
0.51152, 0.47170, 0.55010, 0.52087, 0.48565, 0.53728, 0.54382, 0.49497, 0.62727, 0.58850**.
Ten-block (10-10 … 12-12) mean **0.533168** (sum 5.33168); ten-block pooled 2484/4666 = **0.532362**.
Pooled trailing ratios, each computed from CSV cumulatives:
* 7 days (6–12 Dec): 266/452 = **0.58850**
* 14 days (29 Nov – 12 Dec): (6598−6056)/(13210−12318) = 542/892 = **0.60762**
* 21 days (22 Nov – 12 Dec): (6598−5810)/(13210−11821) = 788/1389 = **0.56732**
* 28 days (15 Nov – 12 Dec): (6598−5568)/(13210−11376) = 1030/1834 = **0.56161**

Lagged estimator deaths(week t)/cases(week t−1): **0.54084 (14 Nov), 0.53070 (21 Nov), 0.55281
(28 Nov), 0.55533 (5 Dec), 0.60455 (12 Dec)**; five-value mean **0.556846**. It remains far more
stable than the same-window series (its five-value spread is 0.074 against 0.133).

Crude cumulative CFR: 49.183 % (29 Nov) → 49.631 % (5 Dec) → **49.947 % (12 Dec)** — **+0.32 points
in seven days**, slower than the +0.45-in-six-days of last run but still above the ~+0.12/week of
October–November.
Resolved-case CFR: 6598/(6598+3721) = 6598/10319 = **63.94 %**, essentially unchanged from 63.78 %.
Recoveries 3,596 → **3,721** in seven days = **17.9/day**, down from 29.2/day — the recovery pulse of
early December has passed.

**Is the step-up over?** Daily confirmed deaths on 6–12 December are **52, 32, 29, 50, 50, 30, 23** —
mean **38.00/day** against **39.43/day** over 29 Nov – 5 Dec and **35.14/day** over 22–28 November.
So the level has eased slightly from the early-December peak but remains above the November level.
Under Poisson counting noise at 38/day the standard deviation of a seven-day mean is √(7×38)/7 =
**2.33/day**, so the 1.43/day fall from the previous block is **0.6σ** — noise, not a turn. **The
same-window ratio, however, moved materially: 0.627 → 0.589.**

**The provincial decomposition of the ratio.** Over block D: Ituri 95/170 = **0.5588**; North Kivu
170/270 = **0.6296**; others 1/12 = **0.0833** (base far too thin to carry). Over block C: Ituri
99/171 = **0.5789**; North Kivu 168/253 = **0.6640**; others 3/16 = **0.1875**. Check at block-D
shares: 0.376106 × 0.5588 + 0.597345 × 0.6296 + 0.026549 × 0.0833 = 0.210168 + 0.376069 + 0.002212 =
**0.588449** against the realised **0.588496** ✓.
**Mix versus level:** holding each province at its block-C ratio and re-weighting to block-D shares
gives 0.376106 × 0.5789 + 0.597345 × 0.6640 + 0.026549 × 0.1875 = 0.217728 + 0.396637 + 0.004978 =
**0.619343**. So of the move from 0.6273 to 0.5885, **about −0.008 is the mix** (the national mix
actually pushed the ratio *up*, toward high-ratio North Kivu) and **about −0.031 is a genuine
within-province fall** — simultaneous in both provinces (Ituri 0.579 → 0.559, North Kivu 0.664 →
0.630).

**Why the within-province ratio eased, from in-repo evidence.**
* **The lagged denominator rose.** Deaths lag cases, and the week before this one was *lower* (440)
  than the week before that (497), which is why the same-window ratio spiked to 0.627 on 5 December.
  With cases back at 452 the mechanical support for a high same-window ratio has partly gone. The
  lagged estimator, by contrast, *rose* to 0.605 — i.e. deaths did not fall relative to the cohort
  that generated them.
* **The post-mortem swabbing surge of 5 December did not repeat at that scale.** Ituri's confirmed
  deaths fell 99 → 95 and its community share fell with it (one community death among four on
  12 December). North Kivu's 10 December batch still showed **20 % positivity on samples from
  deaths** against 15 % on samples from living persons, so post-mortem ascertainment remains the
  high-yield stream, but it was not surging.
* **Case management held up.** North Kivu's bed census ran 679 → 685 → 682 → **673** with
  occupancy ~79 % and 110–186 admissions/day — no collapse of access inside the window.
* **Against a further fall:** the WHO Director-General put **six in ten deaths outside treatment
  centres** on 9 December, i.e. the structural driver of a high counted ratio is intact; contact
  follow-up is still ~82 % with only four provinces carrying contacts; North Kivu's printed
  provincial CFR is **57.3 %** against a national 49.9 % and its share of flow is rising.

**Central same-window ratio path 0.588, 0.584, 0.580, 0.576** (weekly-equivalent, applied to the
weekly-equivalent case rates of §4f). Construction, with each input named:
* realised block D **0.5885**; 14-day pooled **0.6076**; 21-day **0.5673**; 28-day **0.5616**;
  ten-block mean **0.5332**; lagged five-mean **0.5568**.
* **Mix-based forward estimate, newest provincial ratios** (Ituri 0.5588, NK 0.6296, others 0.0833)
  at the §4f build's +1 shares (163.20/448.50 = 0.36388, 272.70/448.50 = 0.60803, 12.60/448.50 =
  0.02809): 0.203348 + 0.382854 + 0.002341 = **0.5885**; at the +4 shares (0.35397, 0.61608,
  0.02994): 0.197807 + 0.387922 + 0.002495 = **0.5882**.
* **Mix-based forward estimate, two-week pooled provincial ratios** (Ituri 194/341 = 0.5689, NK
  338/523 = 0.6463, others 4/28 = 0.1429): at +1 shares 0.207019 + 0.392972 + 0.004013 = **0.6040**;
  at +4 shares 0.201379 + 0.398147 + 0.004277 = **0.6038**.
* The two mix estimates bracket at **0.588–0.604** and are **flat across horizons**, because the mix
  shift toward North Kivu offsets the within-province easing. **I take 0.588 at +1** — the realised
  block-D value, which coincides with the newest-ratio mix estimate to four decimals — and let it
  **drift down by 0.004/week** toward the 28-day pooled 0.562 and the lagged mean 0.557, because
  single-block ratios in this series mean-revert and because the 21- and 28-day pooled figures are
  both below the path. This is a **−0.012 to −0.006 shift from last run's 0.600 → 0.582 path**, the
  direction the +1 scoring demanded.

Death day-weight at +1 (§4b): **1.1197** (Sunday death factor 0.838, lower than the case Sunday
factor of 0.985, because Sundays are consistently weak for confirmed-death reporting).

* +1: 0.588 × 450.450 = 264.865/week; × 1.1197 = 296.57 → **297**; cumulative 6598 + 297 = **6,895**
* +2: 0.584 × 443.693 = 259.117 → **259**; cumulative **7,154**
* +3: 0.580 × 434.819 = 252.195 → **252**; cumulative **7,406**
* +4: 0.576 × 423.948 = 244.194 → **244**; cumulative **7,650**

*Note on the effective +1 ratio.* Because the extra Sunday is weaker for deaths (0.838) than for
cases (0.985), the +1 **window** ratio is 297/514 = **0.578**, not 0.588; 0.588 is the
weekly-equivalent ratio. This is arithmetic, not a second assumption.

Implied deaths/day: 297/8 = **37.1**, 259/7 = **37.0**, 252/7 = **36.0**, 244/7 = **34.9**, against
**38.00/day** observed over 6–12 Dec, **38.71/day** over the last 14 days (542/14), **37.52/day**
over the last 21 (788/21) and **36.79/day** over the last 28 (1030/28). **The median starts just
below the 28-day level and fades with the case path.**
Implied crude cumulative CFR: 6895/13724 = **50.24 %**, 7154/14168 = **50.49 %**, 7406/14603 =
**50.72 %**, 7650/15027 = **50.91 %** — a rise of **0.96 points over 29 days (+0.23/week)**, slower
than the +0.32/week just observed and crossing 50 % in the +1 window. Increment CFR over the four
windows **1,052/1,817 = 57.9 %**: **above** the in-repo historical BDBV band of 25–51 % and above
every realised Saturday block except 5 December's 0.627, which is the intended behaviour given the
evidence above. The **cumulative** crude CFR ends at 50.9 % on the median, just inside the historical
band, and exceeds 51 % on the upper half — a flag, not an error: this outbreak's *increment* ratio
has been above the historical band for months.

*Lag treatment.* I model deaths off same-window cases with an elevated ratio rather than off lagged
cases, because **~58–63 % of confirmed deaths in this series are community deaths confirmed
post-mortem** (80 of 137 over the four printed days this week; the WHO Director-General's "six in
ten" on 9 December), for which the lag between case confirmation and death confirmation is **zero by
construction** — the swab creates both records on the same day. The remaining ~40 % carry a real lag;
on a curve moving at ~1.75 %/week that biases the same-window ratio by ~0.40 × 1.75 % ≈ 0.7 % of the
ratio (~±0.004), the same size as the 0.004/week drift I apply. The lagged alternative would give
~0.557 × 452 = **252/week** at +1 (≈ 282 over the 8-day window with the 0.838 Sunday weight), about
5 % below my median — roughly the **P45** of my +1 death distribution, so the two models are close.

*Where the data were too thin:* the small provinces' block-D total is **12 cases and 1 death**, so
their 0.0833 ratio is a rounding artefact and is not extrapolated as such (it is damped to 1.05 in
the case build and carried at ~0.08–0.14 in the mix estimates only for completeness); the
community/in-care death split is printed for only four of the seven days; **North Kivu's 10 December
case count had to be inferred as 44 minus the unallocated residual** (§1a(iii)); and **no national
samples-analysed denominator exists for any December day in this repository**, so the positivity
decomposition that discriminated testing effects from transmission effects last run could only be run
provincially (§4c).

### 4h. Intervals — coherent percentile paths and the dependence assumed

**Dependence.** The dominant uncertainty is about the **regime** — whether Ituri's floor at ~170/week
holds or resumes falling; whether North Kivu's 1.067 is the start of a third growth phase or noise
around a plateau; whether the scaled-up vaccination round and the Beni/Katwa ring work bite inside
the window; whether the security collapse (119 verified attacks, displacement, a *ville morte*)
suppresses reported counts or raises them through untraced chains surfacing as community deaths.
Regimes persist across weeks; week-to-week counting noise is small by comparison (452 cases per
7-day window implies a Poisson CV of ~4.7 %). I therefore assume the four weekly increments are
**perfectly positively dependent through a single latent draw**: for a standard normal draw z,

`new_cases(+h) = median_cases(+h) × e^(σ_h z)` with `σ = 0.155, 0.218, 0.280, 0.335`,
`new_deaths(+h) = median_deaths(+h) × e^((σ_h + ρ_h) z) + A_h(p)` with `ρ = 0.065, 0.075, 0.083,
0.090` (**the same z**) and `A` the harmonisation add-on of §4i. Combined death exponents
**0.220, 0.293, 0.363, 0.425**.

Using the same z for deaths encodes that an upside case path is a detection-degraded,
community-death-heavy, North-Kivu-weighted path and therefore carries a higher death:case ratio,
while a downside case path is one in which live-case finding collapsed, which also raises the ratio a
little; the monotone choice is the conservative one. **A consequence worth stating:** the implied
increment death:case ratio never falls below ~0.49 even at P05 (121/244 at +4), i.e. this structure
does **not** contain a scenario in which cases fall *and* the death ratio collapses back to its
September level of 0.45. That is a deliberate restriction of the lower tail for deaths, justified by
the lag mechanism and by the six-in-ten community-death share, but it is an assumption and it is the
one I would most expect to be wrong.
Each reported percentile is **one internally consistent scenario path** in which a path that is low at
+1 stays low at +2…+4. Consequently `cumulative = anchor + Σ new` holds **exactly at every
percentile**, and in particular the +1 cumulative quantile equals anchor + the matching +1 new
quantile. This is the *widest* coherent choice for the cumulative (perfect dependence maximises the
sum's spread).

**Calibrating the case width.** Week-on-week log ratios of the fifteen non-overlapping
Saturday-ending weeks (563, 596, 472, 395, 477, 434, 477, 509, 503, 453, 456, 445, 497, 440, 452):
+0.056963, −0.233262, −0.178093, +0.188631, −0.094473, +0.094473, +0.064937, −0.011858, −0.104699,
+0.006601, −0.024418, +0.110516, −0.121816, +0.026912. Mean −0.015685; Σ squared deviations 0.183099,
variance (n−1 = 13) 0.0140845 → **SD = 0.1187 per week**.
Restricted to the **last eight** ratios (+0.064937, −0.011858, −0.104699, +0.006601, −0.024418,
+0.110516, −0.121816, +0.026912): mean −0.006728, Σ squared deviations 0.043374, variance
(n−1 = 7) 0.0061963 → **SD = 0.0787** (against 0.0861 last run — the 1.027 ratio sits near the mean
and pulled the recent-regime dispersion down).
I use **s_noise = 0.095**, about 1.2× the recent-regime value and below the full-series value: the
chains reconcile against two independent extractions and external wires reproduce a CSV row exactly,
so a large multiple is not warranted, but the national testing denominator is missing this run.
Trend uncertainty from the eleven ensemble g values of §4d: full SD **0.0796**, trimmed **0.0476**.
I use **s_trend = 0.070**, just below last run's 0.075 and between the trimmed and full values,
because the ensemble tightened but the direction question is still open (my ensemble says 0.989 while
the external model fitted to 4 December data says 0.986–1.065 and the realised week was 1.027).
Mechanical combination at horizon h = √(0.095² + (h × 0.070)²):
h=1 √(0.009025+0.004900) = **0.1180**; h=2 √(0.009025+0.019600) = **0.1692**;
h=3 √(0.009025+0.044100) = **0.2305**; h=4 √(0.009025+0.078400) = **0.2957**.

**Delivered spreads: σ = 0.155, 0.218, 0.280, 0.335** at +1…+4 — above the mechanical value by
1.31×, 1.29×, 1.21×, 1.13×, i.e. **the same inflation discipline as the last four runs**
(1.10–1.31). Reasons the width is **narrower in absolute terms** than last run
(0.165/0.225/0.295/0.350), each tied to something measured this run:
the prior's +1 landed at **P56 (cases) and P52 (deaths)**, the best-centred pair in this series;
**recent-regime week-on-week SD fell 0.0861 → 0.0787** and **ensemble log-SD fell 0.1159 → 0.0796**;
the anchor week contains **no backlog dump** (daily max 1.27× the mean, against 1.43× last run and
1.70× on 17 November); **all fourteen daily increments are confirmed by a second, independent
extraction path** (the parser values in the conflict log, §1a(i)–(ii)); the provincial decomposition
closes exactly for deaths and to within one case; and **four wires reproduce the 9 December row
exactly**.
Reasons the width is **not cut further**: the **+1 window is 8 days with two Sundays** and the Sunday
factor is demonstrably unstable (0.923 / 0.985 / 1.089 on three defensible windows, §4b); a
***ville morte* is called for 16 December in Beni and Butembo**, inside +1, with no report yet of
whether it was observed; **+2 contains Christmas Day and +3 New Year's Day**, reporting conditions
with no precedent in this series; **no national samples-analysed denominator exists for December**, so
the testing-artefact test is degraded to one province; peripheral ascertainment is visibly degrading
(Tshopo one valid result from 46 samples; Haut-Uélé point-of-entry completeness 29.4 %); the security
picture is worse (**119 verified attacks since May**, a six-month humanitarian truce requested but
not agreed); and **Ituri and North Kivu are now moving in opposite directions**, which is a genuine
open regime question.

A 50 % interval at +1 is ×e^(±0.6745 × 0.155) = ×0.9007 to ×1.1102 and a 90 % interval
×e^(±1.645 × 0.155) = ×0.7749 to ×1.2904; on a +1 median of 514 that is **463–570 (50 %)** and
**398–663 (90 %)**. Note that "the level is unchanged at 64.57/day and only the extra Sunday is
added" (≈ 516) sits essentially at the median, while "last week's +2.7 % repeats" (≈ 528) sits at
about P57 and "the 14-day block ratio 0.973 is the truth" (≈ 505) sits at about P46.

| Path | +1 increment (8 d) | implied four-week weekly g | implied Rt | death:case at +1 → +4 | Scenario |
|---|---|---|---|---|---|
| **P05** | 398 | 0.856 | 0.75 | 0.520 → 0.496 | Ituri resumes falling from its 170/week floor, the scaled-up North Kivu vaccination round plus the Beni/Katwa ring cut transmission inside the window, the 42-day-clear zone count rises past 18 of 69, and peripheral ascertainment keeps degrading so that fewer infections are ever confirmed |
| **P25** | 463 | 0.928 | 0.87 | 0.553 → 0.541 | A real but modest decline: the 14-day block ratio (0.973) turns out to be the signal and the 1.027 week the noise; deaths follow cases down at a ratio near the 28-day pooled 0.562 |
| **P50** | 514 | 0.982 | 0.97 | 0.578 → 0.576 | A gentle erosion from the current plateau: Ituri holds its floor, North Kivu plateaus then slowly declines under the vaccination round, the small provinces stay thin, deaths run at ~0.58 of cases and crude CFR drifts through 50 % to ~50.9 % |
| **P75** | 570 | 1.039 | 1.07 | 0.603 → 0.612 *before* the add-on; unchanged with it (A = 0 at p ≤ 0.75) | North Kivu's 1.067 is a third growth phase, not noise: Beni and Katwa convert, the external model's upper 30 % bound (weekly 1.065) is right, and the Ituri floor turns out to be a reporting floor rather than an epidemiological one |
| **P95** | 663 | 1.128 | 1.25 | 0.654 → 0.678 *with* the add-on (0.643 → 0.667 without) | Renewed reported growth: the Ituri analysis backlog and the Tshopo/Bas-Uélé pending-sample pipeline clear into the confirmed series, displacement from renewed fighting seeds untraced chains that surface as post-mortem confirmations through late December and the New Year, and **a fresh data-standardisation exercise adds ~30 to cumulative deaths by +4** |

(The "implied four-week weekly g" and "implied Rt" columns are the values computed in §4f(b) from the
published +4 integers relative to b₀ = 455, with Rt = g^1.857.)

**Case increments and cumulatives (19 quantiles).** Increment = 513.83/443.69/434.82/423.95 ×
e^(σ_h z) with z = −1.6449, −1.2816, −1.0364, −0.8416, −0.6745, −0.5244, −0.3853, −0.2533, −0.1257,
0, +0.1257, +0.2533, +0.3853, +0.5244, +0.6745, +0.8416, +1.0364, +1.2816, +1.6449.

| | +1 (8 d) | +2 | +3 | +4 | cum +1 | cum +2 | cum +3 | cum +4 |
|---|---|---|---|---|---|---|---|---|
| lo90 (P05) | 398 | 310 | 274 | 244 | 13,608 | 13,918 | 14,192 | 14,436 |
| lo80 (P10) | 421 | 336 | 304 | 276 | 13,631 | 13,967 | 14,271 | 14,547 |
| lo70 (P15) | 438 | 354 | 325 | 300 | 13,648 | 14,002 | 14,327 | 14,627 |
| lo60 (P20) | 451 | 369 | 344 | 320 | 13,661 | 14,030 | 14,374 | 14,694 |
| lo50 (P25) | 463 | 383 | 360 | 338 | 13,673 | 14,056 | 14,416 | 14,754 |
| lo40 (P30) | 474 | 396 | 375 | 356 | 13,684 | 14,080 | 14,455 | 14,811 |
| lo30 (P35) | 484 | 408 | 390 | 373 | 13,694 | 14,102 | 14,492 | 14,865 |
| lo20 (P40) | 494 | 420 | 405 | 389 | 13,704 | 14,124 | 14,529 | 14,918 |
| lo10 (P45) | 504 | 432 | 420 | 406 | 13,714 | 14,146 | 14,566 | 14,972 |
| **median** | **514** | **444** | **435** | **424** | **13,724** | **14,168** | **14,603** | **15,027** |
| hi10 (P55) | 524 | 456 | 450 | 442 | 13,734 | 14,190 | 14,640 | 15,082 |
| hi20 (P60) | 534 | 469 | 467 | 461 | 13,744 | 14,213 | 14,680 | 15,141 |
| hi30 (P65) | 545 | 483 | 484 | 482 | 13,755 | 14,238 | 14,722 | 15,204 |
| hi40 (P70) | 557 | 497 | 504 | 505 | 13,767 | 14,264 | 14,768 | 15,273 |
| hi50 (P75) | 570 | 514 | 525 | 531 | 13,780 | 14,294 | 14,819 | 15,350 |
| hi60 (P80) | 585 | 533 | 550 | 562 | 13,795 | 14,328 | 14,878 | 15,440 |
| hi70 (P85) | 603 | 556 | 581 | 600 | 13,813 | 14,369 | 14,950 | 15,550 |
| hi80 (P90) | 627 | 587 | 623 | 651 | 13,837 | 14,424 | 15,047 | 15,698 |
| hi90 (P95) | 663 | 635 | 689 | 736 | 13,873 | 14,508 | 15,197 | 15,933 |

Worked examples: P05 at +1 = 513.828 × e^(0.155 × −1.6449) = 513.828 × e^(−0.254960) = 513.828 ×
0.774947 = 398.18 → **398**. P95 at +4 = 423.948 × e^(0.335 × 1.6449) = 423.948 × e^(0.551042) =
423.948 × 1.735061 = 735.57 → **736**. P75 at +3 = 434.819 × e^(0.280 × 0.6745) = 434.819 ×
e^(0.188860) = 434.819 × 1.207871 = 525.21 → **525**. P25 at +2 = 443.693 × e^(0.218 × −0.6745) =
443.693 × e^(−0.147041) = 443.693 × 0.863258 = 383.03 → **383**.
Cumulative check at P95: 13210 + 663 = 13,873; +635 = 14,508; +689 = 15,197; +736 = **15,933** ✓.
Cumulative check at the median: 13210 + 514 = 13,724; +444 = 14,168; +435 = 14,603; +424 =
**15,027** ✓.
Cumulative check at P05: 13210 + 398 = 13,608; +310 = 13,918; +274 = 14,192; +244 = **14,436** ✓.

### 4i. The death-reconciliation add-on — held at +30

The prior runs cut the allowance from +60 to +30 against the possibility that a fresh
data-standardisation exercise adds retrospectively to the national confirmed-death series. This run:

* The national chain **6,332 → 6,598 is continuous, monotone and gap-free**, and the narrative's or
  parser's daily deaths match the CSV steps on **every** day of the window (§1a(ii)).
* The seven new `github_parser_conflicts` are **a parser field-selection artefact, not a data
  disagreement** — every parser value equals that day's daily increment.
* Provincial deaths close **exactly**: Ituri +95, North Kivu +170, Haut-Uélé +1 = 266.
* Ituri's cumulative confirmed deaths stand at **4,089 on 12 December**, far above the harmonised
  **3,750** quoted for 29 October, so the October gap remains fully absorbed.

The risk is **not zero**: Ituri still releases bodies at its crossings unswabbed (five on
8 December), North Kivu left 6–34 samples under analysis on each of 11–12 December, and the suspected
series remains frozen pending data standardisation, so an exercise is explicitly outstanding. This
outbreak has run four documented harmonisation exercises (June, July, August, October) and **every
documented revision has been upward**. I therefore **hold R = 30** — purely a fresh-exercise allowance
with no identified arithmetic gap behind it — **only in the top quartile**, applied **only to deaths**
(the national *case* series has never been disturbed by any harmonisation, so no case add-on is made).

**Implementation.** Let `a(p)` = 0 for p ≤ 0.75; 0.20 at p = 0.80; 0.45 at 0.85; 0.72 at 0.90; 1.00
at 0.95; and let one quarter of the add-on accrue in each of the four intervals. Then the add-on to
`new` deaths at **every** horizon is `0.25 × 30 × a(p)` = 7.5 × a(p) = **+0 (≤hi50), +2 (hi60),
+3 (hi70), +5 (hi80), +8 (hi90)**, and the cumulative add-on at p = 0.95 runs **+8, +16, +24, +32**
across +1…+4 (at p = 0.90: +5, +10, +15, +20; at 0.85: +3, +6, +9, +12; at 0.80: +2, +4, +6, +8).
By construction the add-on is non-negative, non-decreasing in p and non-decreasing in h, so all
required orderings survive and `cumulative = anchor + Σ new` still holds exactly at every quantile.

**Death ρ.** The empirical weekly log-SD of the same-window death:case ratio, computed from the ten
Saturday-block ratios 0.51152, 0.47170, 0.55010, 0.52087, 0.48565, 0.53728, 0.54382, 0.49497,
0.62727, 0.58850 (logs −0.670408, −0.751413, −0.597655, −0.652197, −0.722371, −0.621199, −0.609174,
−0.703197, −0.466330, −0.530179; mean −0.632412; Σ squared deviations 0.069009; variance
(n−1 = 9) 0.0076677) is **0.0876** — down from 0.0950 last run, because 0.589 sits much nearer the
block mean than 0.627 did. I use ρ = **0.065, 0.075, 0.083, 0.090**. Combined death exponents:
**0.220, 0.293, 0.363, 0.425**.

**Death increments and cumulatives (19 quantiles)**, each = median_deaths(+h) × e^((σ_h + ρ_h) z)
plus the add-on, with unrounded bases 296.569, 259.117, 252.195, 244.194:

| | +1 (8 d) | +2 | +3 | +4 | cum +1 | cum +2 | cum +3 | cum +4 |
|---|---|---|---|---|---|---|---|---|
| lo90 (P05) | 207 | 160 | 139 | 121 | 6,805 | 6,965 | 7,104 | 7,225 |
| lo80 (P10) | 224 | 177 | 158 | 142 | 6,822 | 6,999 | 7,157 | 7,299 |
| lo70 (P15) | 236 | 191 | 173 | 157 | 6,834 | 7,025 | 7,198 | 7,355 |
| lo60 (P20) | 246 | 202 | 186 | 171 | 6,844 | 7,046 | 7,232 | 7,403 |
| lo50 (P25) | 256 | 213 | 197 | 183 | 6,854 | 7,067 | 7,264 | 7,447 |
| lo40 (P30) | 264 | 222 | 208 | 195 | 6,862 | 7,084 | 7,292 | 7,487 |
| lo30 (P35) | 272 | 231 | 219 | 207 | 6,870 | 7,101 | 7,320 | 7,527 |
| lo20 (P40) | 280 | 241 | 230 | 219 | 6,878 | 7,119 | 7,349 | 7,568 |
| lo10 (P45) | 288 | 250 | 241 | 231 | 6,886 | 7,136 | 7,377 | 7,608 |
| **median** | **297** | **259** | **252** | **244** | **6,895** | **7,154** | **7,406** | **7,650** |
| hi10 (P55) | 305 | 269 | 264 | 258 | 6,903 | 7,172 | 7,436 | 7,694 |
| hi20 (P60) | 314 | 279 | 276 | 272 | 6,912 | 7,191 | 7,467 | 7,739 |
| hi30 (P65) | 323 | 290 | 290 | 288 | 6,921 | 7,211 | 7,501 | 7,789 |
| hi40 (P70) | 333 | 302 | 305 | 305 | 6,931 | 7,233 | 7,538 | 7,843 |
| hi50 (P75) | 344 | 316 | 322 | 325 | 6,942 | 7,258 | 7,580 | 7,905 |
| hi60 (P80) | 359 | 334 | 344 | 351 | 6,957 | 7,291 | 7,635 | 7,986 |
| hi70 (P85) | 376 | 354 | 370 | 382 | 6,974 | 7,328 | 7,698 | 8,080 |
| hi80 (P90) | 398 | 382 | 407 | 426 | 6,996 | 7,378 | 7,785 | 8,211 |
| hi90 (P95) | 434 | 428 | 466 | 499 | 7,032 | 7,460 | 7,926 | 8,425 |

Worked examples: P05 at +1 deaths = 296.569 × e^(0.220 × −1.6449) = 296.569 × e^(−0.361878) =
296.569 × 0.696367 = 206.51 → **207**. P95 at +4 deaths = 244.194 × e^(0.425 × 1.6449) + 8 =
244.194 × e^(0.699083) + 8 = 244.194 × 2.011910 + 8 = 491.30 + 8 = 499.30 → **499**. P75 at +2
deaths = 259.117 × e^(0.293 × 0.6745) + 0 = 259.117 × e^(0.197629) = 259.117 × 1.218518 = 315.74 →
**316**. P80 at +3 deaths = 252.195 × e^(0.363 × 0.8416) + 2 = 252.195 × 1.357305 + 2 = 342.31 + 2 =
344.31 → **344**.
Cumulative check at the median: 6598 + 297 = 6,895; +259 = 7,154; +252 = 7,406; +244 = **7,650** ✓.
Cumulative check at P05: 6598 + 207 = 6,805; +160 = 6,965; +139 = 7,104; +121 = **7,225** ✓.
Cumulative check at P95: 6598 + 434 = 7,032; +428 = 7,460; +466 = 7,926; +499 = **8,425** ✓.

The implied increment death:case ratio band at +4 runs **0.496 (P05, 121/244)** to **0.678 (P95,
499/736)**, against this outbreak's realised Saturday-block range of 0.447–0.627; the top exceeds the
realised maximum by 0.051 (0.011 of that from the reconciliation add-on — without it, P95 at +4 would
be 491/736 = 0.667), and the bottom sits above the realised minimum, which is the deliberate
lower-tail restriction flagged above. The intended reading: the top of the death band is part
detection-degradation, part mix shift toward North Kivu's 0.630, part reporting event; the bottom is a
mean-reversion-to-the-28-day-pooled-ratio path rather than a return to the September ratio.

**How the width changes across horizons, and why.** On the **weekly-new case increment** the 90 %
width as a share of the median runs 265/514 = **51.6 %**, 325/444 = **73.2 %**, 415/435 = **95.4 %**,
492/424 = **116.0 %** — against last run's 54.9 / 77.6 / 101.0 / 121.6 %, i.e. **narrower by 3.3–5.6
percentage points at every horizon**, with the gap roughly constant because both s_noise and s_trend
fell. On **deaths** the same widths are 227/297 = **76.4 %**, 268/259 = **103.5 %**, 327/252 =
**129.8 %**, 378/244 = **154.9 %** — wider than cases at every horizon by the ρ term, which is
smaller this run because the empirical dispersion of the weekly death:case ratio fell 8 %. The
widening with horizon is driven almost entirely by trend uncertainty compounding (s_trend × h
dominates s_noise from h = 2 onward): at h = 1 the noise term is 0.095 against a trend term of 0.070;
at h = 4 it is 0.095 against 0.280.

## 5. Self-check

* **Ordering.** Every row is ascending lo90 ≤ lo80 ≤ … ≤ lo10 ≤ median ≤ hi10 ≤ … ≤ hi90, verified
  value by value for all 16 rows. All values are non-negative integers.
* **Window definitions.** `new` at +1 covers the **8-day** bridging interval 13–20 December
  (`days_from_anchor` = 8, two Sundays, explicit day-weights 1.1407 for cases and 1.1197 for deaths);
  `new` at +2/+3/+4 covers the 7 days ending 27 Dec, 3 Jan and 10 Jan respectively
  (`days_from_anchor` = 15, 22, 29).
* **Cumulative coherence.** Every cumulative quantile ≥ anchor (13,210 cases / 6,598 deaths) and
  non-decreasing across horizons; at +1, cumulative = anchor + the matching `new` quantile at **all
  19 quantiles** (e.g. cases P20: 13,210 + 451 = 13,661 ✓; deaths P85: 6,598 + 376 = 6,974 ✓).
* **Row count and header.** 16 rows (2 metrics × 2 types × 4 horizons) plus the exact header line
  required by the specification.
* **Traceability.** Every CSV value is median × e^(exponent × z) (+ add-on for deaths above hi50),
  with the medians built in §4f/§4g, the exponents in §4h/§4i and the z grid listed in §4h; four
  worked examples per metric let a reader reproduce any cell.
* **Provenance.** Every current-outbreak figure traces to `data/processed/DRC_numerical_data_daily.csv`,
  its metadata JSON, the four INSP-derived summary JSONs, or the four `data/web_research` summary
  JSONs, each named in §1 with the value taken.
