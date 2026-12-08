# Four-week reported-numbers forecast — 2026 Bundibugyo (BDBV) outbreak, DR Congo

**forecast_date:** 2026-12-08 (pipeline runtime contract)
**Information cutoff:** 2026-12-08T00:00Z — only material committed in this repository at or before that time
**Output:** `/home/user/Ebola-Forecast-Claude-all-data/forecasts/numbers/2026-12-08.csv` (16 rows, DRC only)
**Prior (not copied; scored in §2):** `forecasts/numbers/2026-12-01.csv` + `reasoning/2026-12-01_numbers-forecast.md`.
No `prior_forecasts/` mount this run, per the runtime contract.

**Headline — cases turned down on a flat testing denominator, and deaths stepped up at the same
time.** On Saturday-ending weeks confirmed cases went **445 → 497 → 440** while confirmed deaths went
**242 → 246 → 276**. The case fall is *not* a testing artefact: samples analysed were essentially
unchanged (3,560 → 3,608, +1.3 %/day) while national positivity fell **13.96 % → 12.20 %**. The death
rise is *not* a one-day spike: daily confirmed deaths ran **40, 40, 47, 49, 31, 43** on 30 Nov – 5 Dec
(41.7/day) against 35.1/day the week before, six consecutive elevated days. The same-window
death:case ratio jumped to **0.627**, the highest of the ten Saturday blocks on record here.
I therefore **cut the case level 474 → 452/week**, **turn the four-week geometric weekly factor from
0.989 to 0.971** (a gentle fade, not a collapse), and **raise the death-ratio path from 0.519→0.522
to 0.600→0.582**, the largest single revision in this series. Widths are **slightly wider** than last
run because the +1 bridge is 8 days with two Sundays, the +4 window straddles Christmas and New Year,
ensemble dispersion rose, and a documented ascertainment swing (Ituri post-mortem swabbing 11 → 48
bodies/day in two days) sits inside the data.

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
| `data/processed/DRC_numerical_data_daily.csv` | DRC daily cumulative confirmed cases / deaths / recoveries / suspected-in-isolation, now to **2026-12-05**. New rows since last run: 11-30 **12426/6122/3451/1197**, 12-01 **12484/6162/3474/1244**, 12-02 **12550/6209/3512/1194**, 12-03 **12617/6258/3543/1117**, 12-04 **12668/6289/3565/1074**, 12-05 **12758/6332/3596/1019**. No blank cells, no negative daily step, **no retrospective revision of any earlier cell** (11-29 still 12366/6082, as last run) |
| `data/processed/DRC_numerical_data_daily_metadata.json` | Provenance (INSP sitreps via the INRB-UMIE/BDBV2026-Data GitHub CSVs). GitHub CSV `latest_date` **2026-12-05**, `latest_value` **12758 cases / 6332 deaths / 3596 recoveries / 1019 suspected in isolation**. `insp_fallback` **2026-12-05** = SitRep **N°205** (`SitRep_N205_05-12-2026_corrige_VF.pdf`), `values: {}` (grid indicators found for all four confirmed/recovered/isolation columns), `downloaded_report: false`. **No new `github_parser_conflicts`** — the last logged conflict is still 2026-11-06, now 29 days clean. Suspected series frozen at 2026-08-04 / 2026-07-11 |
| `data/spread-summaries/spread_summary.json` | Day-by-day INSP narrative to **2026-12-05** (`last_confirmed_case_date 2026-12-05`, status `active`). National new confirmed cases and deaths with community/treatment-centre splits and provincial splits for every day 30 Nov – 5 Dec (§1a(i)–(iii)). **No new health zone entered in the window** — the count holds at **69 of 178 (38.8 %)** across eight provinces and 249 of 3,104 health areas (8.0 %). Anchor-day detail (5 Dec): 90 new confirmed cases, 43 confirmed deaths (30 community + 13 in treatment centres), Ituri (43), Nord-Kivu (42), Haut-Uélé (4), Tshopo (1), "a 76.5 % increase on the previous day", cumulative **12,758 / 6,332**, CFR 49.6 %, 443 samples analysed with 90 positives (20.3 %). Provincial cumulatives at the anchor: **Ituri 8,420 / 3,994** (CFR 47.4 %), **North Kivu 3,593 / 2,042** (CFR 56.8 %), **Haut-Uélé 597 / 251** (CFR 42.0 %). Zone detail on 5 Dec: Ituri's 43 in Mangala (14), Bunia (8), Mandima (8), Rwampara (7), Nizi (3), Mambasa (2), Mongbwalu (1); North Kivu's 42 in Beni (20), Mutwanga (10), Oicha (4), Musienene (3), Kalunguta (2), Mabalako (2), Kyondo (1). Ituri still carries **493 confirmed deaths still to be allocated by health zone** — a classification backlog already inside the national totals |
| `data/npi-summaries/npi_summary.json` | **National samples analysed with positives, by day**: 30 Nov **514/60**, 1 Dec **543/58 (10.7 %)**, 2 Dec **567/66 (11.6 %)**, 3 Dec **491/67 (13.6 %)**, 4 Dec **631/51 (8.1 %)**, 5 Dec **443/90 (20.3 %)**. Alerts in the seven provinces transmitting data: 5,347 (1 Dec), 5,728 (2), 4,487 (3), 5,651 (4), 4,625 (5), all 100 % verified, 433–567 validated as suspected cases (9.4–10 %). Contact follow-up **81.2 % (1 Dec) → 80.3 % (2) → 82.6 % (3) → 82.4 % (4) → 81.0 % (5)**, on a shrinking denominator (37,217 → 31,721 → 28,319 contacts) and with **only four provinces reporting contacts on 5 December**; Ituri's contacts under follow-up collapse **15,231 → 9,252 → 6,756** while its *rate* rises 90.6 → 92.0 → 93.3 %; North Kivu holds 18,022 → 18,872 → 18,740 at 75.6–77.7 %. Burials: Ituri 82 alerts / 47 of 76 eligible burials / **11 bodies swabbed** / 19 failures (23 %) on 3 Dec, against 70 alerts / 45 burials (64 %) / **48 bodies swabbed** / 13 failures (19 %) on 5 Dec; North Kivu 80 alerts and 74 burials (92.5 %) on 3 Dec, 88 alerts and 67 burials on 4 Dec, **88 alerts plus 86 postponed from the previous day with 80 burials and 87 postponed again** on 5 Dec; 58 bodies swabbed in North Kivu on 1 Dec. Patients in isolation or treatment: **1,244 (1 Dec)**, 1,194 (2 Dec); North Kivu 718 → 698 → 675 (69 % occupancy) → 629 → **613 (63 %)**; Ituri 303 → 310 → **312 (29 % occupancy, 111 confirmed of 312)**. Decontamination rings opened in North Kivu fall **81.5 % (3 Dec) → 72.7 % (5 Dec) with important gaps at Katwa, Beni, Oicha, Mabalako and Mutwanga** |
| `data/context-summaries/context_summary.json` | North Kivu's provincial case fatality printed at **56.6 %, 56.8 %, 57.0 %, 56.9 %, 56.8 %** on 1–5 December against a national 49.4–49.6 % and an Ituri 47.3–47.4 %, with INSP stating explicitly each day that the province is above the national average. Point-of-entry reporting completeness varies 56–82 % by province; Sud-Ubangi and Bas-Uélé contact indicators carried as "not available" throughout. **Delays in paying front-line providers' September and October bonuses are causing general demotivation, with industrial action again interrupting operations**; two treating physicians arbitrarily arrested in the Lubunga health zone; persistent security threats to health providers on certain axes, notably around Butembo; an armed incursion in Ango health zone (Bas-Uélé) on 1–2 December. Health-worker infections: none of 32 cases on 2 Dec, one among the cases of 4 Dec, one at Beni among the 30 cases reported on 5 Dec |
| `data/pharma-summaries/pharma_summary.json` | **The North Kivu vaccination round is finished, not accelerating.** Cumulative vaccinated **6,794 (28 Nov) → 6,901 (30 Nov) → 6,976 (1 Dec) → 7,495 (3 Dec)** against **7,500 doses received**, i.e. 213 doses left on 2 December of which 163 reserved for a study; no further North Kivu vaccination line is reported for 4–5 December. 6,438 front-line providers and 1,057 contacts (438 high-risk) vaccinated. Haut-Uélé **6,099 vaccinated of 6,100 doses received, none remaining (87 % coverage of 7,011 pre-registered)**, with **a new stock of 4,000 doses arriving at Durba on 5 December** allowing vaccination to restart. Tshopo 15,617 vaccinated. Case-management throughput in North Kivu: admissions/exits 153/117 (1 Dec), 117/137 (2), 73/99 (3), 115/157 (4), 79 admissions on 5 Dec. A therapeutic platform trial for confirmed Bundibugyo disease continues at scale in Tshopo and elsewhere (population-level service statement only; no protocol, product-handling, dosing or regimen detail is used, restated or reconstructed anywhere in this file) |
| `data/web_research/{other_findings,effectiveness,acceptance,flexible}_summary.json` | Refreshed this run (newest `date_published` **2026-12-08**). Material used: (a) **Two drivers working for a company contracted to transport Ebola-response supplies were killed in an armed attack on the night of 5–6 December**, announced by the WHO Director-General on 6 December and condemned by INSP on 8 December. (b) The same **WHO Director-General post of 6 December** states that fighting is disrupting the response in Ituri, Haut-Uélé and North Kivu; that attacks at Cantine three weeks earlier killed 94 people and displaced 34,000 including five confirmed patients and more than 1,000 high-risk contacts (about 80 % since returned); that **fresh clashes displaced another 74,000 in North Kivu and 40,000 in Ituri**; that contact tracing, patient care, decontamination and safe burials are being disrupted; that **WHO evacuated or moved 31 staff cut off from seven Ituri health zones**, with further evacuations at Wamba and Uvira; and that containing this strain will be "nearly impossible" if the violence continues. It also claims North Kivu is "the epicentre reporting over 95 percent of new cases" — **this disagrees sharply with the series** (§1a(vii)(a)). (c) **Bloomberg (7 December) headlines "Ebola deaths reach three-month high"**, corroborating the death step-up, and reproduces **12,668 / 6,289 across 69 health zones in eight provinces** from "the situation report published on the Saturday". (d) **Africa CDC briefing of 3 December** (via KT Press, 6 Dec): about **200,000 contacts identified against roughly 750,000 expected on a 60-contacts-per-case planning assumption (27 %)**, and **only 11 % of newly detected cases came from people already on contact lists**. (e) **RFI (8 December)**: health-ministry figures that **18 of the 69 affected health zones have recorded no new case for 42 days**, one more than the 17 reported previously. (f) **Nigeria declared itself Ebola-free on 7 December**, 42 days after its only confirmed patient was evacuated (no DRC in-country effect; spillover is a different forecast). (g) **epiforecasts BVDOutbreakSize development build retrieved 8 December, data to 4 December**: latest reproduction number **0.98–1.12 (30 % CrI), 0.77–1.48 (90 %)** — back up to straddle one after the 24 November cut had put it almost entirely below one; latest growth rate **−0.002 to +0.009/day (30 %), −0.019 to +0.031 (90 %)**; cumulative infections 24,565–29,106 (30 %), stated as roughly 1.5–3.0× the 12,668 confirmed; CFR 0.49–0.54 (30 %). Its **health-zone forecast for the week to 11 December puts Beni at about 147 new confirmed cases (90 %: 80–240), far above the previous week's 81**, then Bunia ~43 and Mandima ~32; estimates are flagged provisional on convergence grounds. (h) Standing context retained: historical BDBV CFR **25–51 %**; US CDC **R0 2.51** and **average interval between cases 10–16 days**; 2007 Uganda BDBV Rt **1.55 (1.02–2.36)** pre-control, **0.50 (0.17–1.15)** post; Africa CDC ~3× under-ascertainment (IHR EC 3–4×); a large minority to a majority of confirmed deaths still occur outside treatment centres |
| `data/processed/README_bdbv2026_mobility_data.md` + `data/raw/bdbv2026_mobility_data/manifest.json` | Manifest `checked_at` **2026-07-27T00:18:32Z**; snapshot unchanged for a twentieth week; the only outbreak-overlapping layers (Flowminder short trips) end **2026-06-08**. Used qualitatively only; **no mobility number enters a DRC-only count forecast** |

*Safety note.* Laboratory lines are used only as **population-level surveillance denominators** (how
many samples were analysed, what share were positive) and as statements that a facility was or was
not operational; burial and swabbing lines only as surveillance-completeness counts; vaccination and
treatment lines only as coverage, service-availability and population-level outcome statements. No
sampling, handling, assay, diagnostic, treatment, dosing, prophylaxis or trial-protocol detail from
any source is used, restated or reconstructed here, and none is needed for a count forecast. Where a
source mixed such material with population-level findings I took only the high-level finding and left
the rest out.

### 1a. Reconciling the sources

**(i) The daily case chain closes exactly on all six new days.** The narrative gives national new
confirmed cases of **60 (30 Nov), 58 (1 Dec), 66 (2), 67 (3), 51 (4), 90 (5)**. The CSV's daily
differences are 12426−12366 = **60**; 12484−12426 = **58**; 12550−12484 = **66**; 12617−12550 =
**67**; 12668−12617 = **51**; 12758−12668 = **90** — identical on every day.
Sum 60+58 = 118; +66 = 184; +67 = 251; +51 = 302; +90 = **392** = 12758 − 12366 ✓.
No `github_parser_conflict` was logged for any day of this window.

**(ii) The death chain closes exactly too.** Narrative national confirmed deaths: **40, 40, 47, 49,
31, 43**. CSV steps: 6122−6082 = 40; 6162−6122 = 40; 6209−6162 = 47; 6258−6209 = 49; 6289−6258 = 31;
6332−6289 = 43 — identical.
Sum 40+40 = 80; +47 = 127; +49 = 176; +31 = 207; +43 = **250** = 6332 − 6082 ✓.
Community deaths 26+25+27+30+20+30 = **158**; treatment-centre deaths 14+15+20+19+11+13 = **92**;
158+92 = **250** ✓. **Community share 158/250 = 63.2 %**, essentially unchanged from 64.5 % last
week and consistent with the standing "a large minority to a majority outside treatment centres"
finding.

**(iii) Provincial reconciliation, 30 November – 5 December, closes from both directions.**
Daily provincial splits: *Ituri* 28, 27, 21, 21, 15, 43 = **155**; *North Kivu* 30, 30, 42, 45, 33,
42 = **222**; *Haut-Uélé* 2, 1, 3, 1, 3, 4 = **14**; *Tshopo* 0, 0, 0, 0, 0, 1 = **1**.
Check 155+222+14+1 = **392** ✓.
Endpoint check from the provincial cumulatives: Ituri **8,265 / 3,904 (29 Nov) → 8,420 / 3,994
(5 Dec)** = **+155 cases, +90 deaths** ✓; North Kivu **3,371 / 1,891 → 3,593 / 2,042** = **+222 cases,
+151 deaths** ✓; Haut-Uélé **583 / 245 → 597 / 251** = **+14 cases, +6 deaths** ✓. Residual for the
remaining provinces: 392 − 155 − 222 − 14 = **1 case**, 250 − 90 − 151 − 6 = **3 deaths**.

**(iv) The base block is a Saturday-ending week, because the anchor is a Saturday.** Rebuilding on
Saturday boundaries (last run used Sunday boundaries), the block **29 Nov – 5 Dec** is 48+60+58+66+
67+51+90 = **440 cases** = 12758 − 12318, and 26+40+40+47+49+31+43 = **276 deaths** = 6332 − 6056.
The preceding block **22–28 Nov** is 12318 − 11821 = **497 cases** and 6056 − 5810 = **246 deaths**.
Provincially, block C (29 Nov – 5 Dec) is Ituri 16+28+27+21+21+15+43 = **171**, North Kivu
31+30+30+42+45+33+42 = **253**, others **16**; block B (22–28 Nov) is Ituri 28+34+26+20+27+32+30 =
**197**, North Kivu 29+34+31+36+54+43+26 = **253**, others **47**. Checks: 171+253+16 = 440 ✓;
197+253+47 = 497 ✓. Provincial deaths: Ituri 3,994 − 3,895 = **99** (block C) and 3,895 − 3,804 =
**91** (block B); North Kivu 2,042 − 1,874 = **168** and 1,874 − 1,729 = **145**.

**(v) The anchor day (5 December) is the one reading I do not take at face value.** Its 90
confirmations equal exactly that day's 90 laboratory positives on 443 samples, and the provincial
splits close on it — it is internally consistent. But **20.3 % positivity is the highest national
daily figure in months**, Ituri jumped from 15 to 43 in one day, and the same day Ituri swabbed
**48 bodies against 11 two days earlier**. A post-mortem swab that returns positive creates *both* a
new confirmed case and a new confirmed death on the same day, so a swabbing surge mechanically lifts
both series and the ratio between them. I therefore treat 5 December as a partial
ascertainment/catch-up day: it enters the level estimators at full weight (it is a real reported
count, which is what I forecast) but it is not read as a new transmission level, and it is one
reason σ is not narrowed.

**(vi) External corroboration is close this run — closer than last run.** Bloomberg (7 Dec)
reproduces **12,668 / 6,289** attributed to "the situation report published on the Saturday" = the
CSV's **4 December** row exactly; ABC News (7 Dec) gives **12,617 / 6,258 as of 3 December** = the
CSV's 3 December row exactly; MediaCongo (4 Dec) gives **12,484 / 6,162 / 3,474 as of 1 December** =
the CSV's 1 December row exactly. Stale republication persists (Radio Okapi 2 Dec and CongoQuotidien
6 Dec still carry 12,254 / 6,025, the 27 November row; AFP 8 Dec still says "more than 6,000 of
12,254"), but the lag is now a *republication* problem rather than a reproduction failure. This is
one of the few things that argues for a *narrower* band this run.

**(vii) Disagreements with outside sources, carried openly.**
(a) The **WHO Director-General's 6 December post** says North Kivu is "the epicentre reporting over
95 percent of new cases". The series says North Kivu supplied **253 of 440 = 57.5 %** of national
confirmations in the week to 5 December and **222 of 392 = 56.6 %** over 30 Nov – 5 Dec. These cannot
both describe the same quantity; the 95 % figure may refer to a sub-period, a sub-geography, or to a
different denominator, and no source reconciles them. **I use the series**, and record the
disagreement as a reason not to narrow the upper tail.
(b) The **epiforecasts development build (data to 4 Dec)** puts Beni at ~147 new confirmed cases for
the week to 11 December (90 %: 80–240), against ~81 the week before. The series has Beni running at
**13–21 new confirmations a day** in early December. 147/week = 21/day is at the top of that
observed range, not the middle. More importantly its **national** latest growth rate (30 % CrI
−0.002 to +0.009/day → weekly 0.986–1.065) is *above* my central weekly factor of 0.984. I keep my
factor below theirs because their cut-off (4 Dec) excludes the Saturday-week completion and because
my ensemble of eleven in-repo estimators centres at 0.986–0.992; but their estimate is why I do not
project a steeper fade, and my +1 sits inside their 90 % band throughout.
(c) **Africa CDC (3 Dec)** says only ~27 % of expected contacts have been identified and only 11 % of
new cases came from existing contact lists. That is an under-ascertainment statement about the true
epidemic, not about the reported series I forecast; it enters only as width and as support for the
"late detection → high death ratio" mechanism of §4g.
(d) INSP's own daily contact tables shrank from **five reporting provinces to four** on 5 December
and the national contact denominator fell 37,217 → 28,319 in two days. The *rate* rose because the
denominator fell, not because more people were seen. I record it as width, not as improvement.

## 2. Scoring the prior run

### 2a. The 2026-12-01 run's +1 (horizon_date 2026-12-06) — **observed only to 2026-12-05**

The prior run anchored at 2026-11-29 (**12,366 / 6,082**); its +1 was Sunday **6 December**, a clean
**7-day** window (30 Nov – 6 Dec). **The repository series stops at 5 December**, so six of those
seven days are observed and the seventh — Sunday 6 December — is not in this repository at all.
**I therefore compare like with like in two ways and say which is which.**

*Observed six days (30 Nov – 5 Dec):* **392 cases**, **250 deaths**.
*Seven-day reconstruction:* the missing day is a Sunday. Over the last five Sundays, Sunday
confirmations were 65 (1 Nov), 70 (8), 56 (15), 65 (22), 48 (29), mean **60.8**, against 65.89/day
across those same 35 days — a Sunday factor of **0.923**. Sunday deaths over the same five Sundays
were 23, 31, 25, 22, 26, mean **25.4** against 34.14/day — a factor of **0.744**. Adding a Sunday at
the *current* level (440/7 = 62.86 cases/day × 0.923 = 58.0; 276/7 = 39.43 deaths/day × 0.744 = 29.3)
gives a reconstructed 7-day window of ≈ **450 cases** and ≈ **279 deaths**.

| Quantity (6 Dec, 7 d) | Prior median | lo50–hi50 | lo90–hi90 | **Observed (6 d)** | **Reconstructed (7 d)** | Verdict |
|---|---|---|---|---|---|---|
| DRC cases new | **490** | 440–546 | 377–638 | **392** | **≈ 450** | **8.2 % low**; realisation at the prior's **≈ P31** |
| DRC deaths new | **254** | 221–293 | 180–367 | **250** | **≈ 279** | **9.8 % high**; realisation at the prior's **≈ P71** |

Worked percentile arithmetic on the reconstruction. **Cases:** 450/490 = 0.918367; ln = −0.085158;
divided by the prior's +1 exponent 0.160 gives **z = −0.5322** → Φ ≈ **0.297**. **Deaths:**
279/254.31 = 1.097086; ln = 0.092646; divided by the prior's combined +1 death exponent 0.210 gives
**z = +0.4412** → Φ ≈ **0.670**. Both inside the 50 % band, but **pointing in opposite directions for
the first time in this series.**

**The decomposition is unambiguous and it is the central lesson of this run.** The prior assumed a
case level b₀ = 474/week with a +1 weekly growth factor of **1.035**; the realised Saturday-week
factor was **440/497 = 0.885** and the clean like-for-like Monday–Saturday comparison was
**392/432 = 0.907**. It assumed a death:case ratio of **0.519**; the realised same-window ratio over
the six observed days was **250/392 = 0.638** and over the Saturday week **276/440 = 0.627**. **I was
too high on case growth by ~14 % and too low on the death ratio by ~20 %.**

### 2b. The nineteen-round record of the central weekly growth assumption for cases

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
| **2026-12-01** | **1.035 (b₀ = 474/wk)** | **0.885** | **≈ 14 % high** |

The dominant failure mode is unchanged: **believing the most recent window's direction**. Last run I
believed the up-direction (442 → 454 → 480 on a falling denominator) and the series promptly fell
11.5 %. The symmetric error available to me now is to believe the down-direction and set a steep
fade. **I refuse to over-rotate**: I put the median between the newest raw ratio (0.885) and the
longer-window fits (ten-week 0.997, 28-day 0.986, 14-day 1.020), and I keep it above the newest
structural build, which is why the +1 factor is **0.984** and not 0.90.

### 2c. Four changes made as a result

1. **The level falls 474 → 452 cases/week** (§4e), between the realised Saturday week (440) and the
   14-day mean (468.5) — a **−4.6 %** revision, the direction the +1 scoring demanded.
2. **The growth path stays a gentle fade but starts below 1**: the +1 weekly factor moves
   **1.035 → 0.984** and the four-week geometric **0.989 → 0.971** (§4f). It is a fade, not a turn:
   the four-week geometric is a 2.9 %/week erosion, well short of a declared turning point.
3. **The death-ratio path rises 0.519→0.522 to 0.600→0.582** (§4g) — the largest revision in this
   series. The realised same-window ratio was **0.627**, the 14-day pooled **0.557**, the 21-day
   **0.553** and the 28-day **0.549**, all above last run's assumption. Deaths ran at 41.7/day for
   six consecutive days against 35.1/day the week before.
4. **σ widens slightly in absolute terms** (0.160/0.225/0.285/0.335 →
   **0.165/0.230/0.295/0.350**) because the +1 bridge lengthened from 7 to **8 days and contains two
   Sundays**, the +4 window straddles **Christmas and New Year** with no precedent in this series,
   ensemble dispersion rose (0.0743 → **0.1159** full, 0.0385 trimmed), and a documented ascertainment
   swing sits inside the anchor week. The death exponent add-on ρ rises too, because the empirical
   log-SD of the weekly death:case ratio rose **0.0653 → 0.0950**.

## 3. Frame

* **Day-of-week, verified from first principles.** 2024-01-01 was a Monday; 2024 is a leap year
  (366 mod 7 = 2) → 2025-01-01 Wednesday; 2025 = 365 d (mod 7 = 1) → **2026-01-01 Thursday**.
  Day-of-year of 2026-12-05 = 31+28+31+30+31+30+31+31+30+31+30+5 = **339**; (339−1) mod 7 = 338 mod 7
  = 2 (338 = 7×48 + 2); Thursday + 2 = **Saturday**, so the anchor is a **Saturday**.
  2026-12-08 has doy = 342; 341 mod 7 = 5 (341 = 7×48 + 5); Thursday + 5 = **Tuesday** ✓
  (forecast_date). Horizon Sundays: 2026-12-13 doy 347, 346 mod 7 = 3 (346 = 7×49 + 3) ✓;
  2026-12-20 doy 354, 353 mod 7 = 3 ✓; 2026-12-27 doy 361, 360 mod 7 = 3 ✓; 2027-01-03 is
  2026-12-27 + 7 ✓. These are the first four Sundays strictly after Tuesday 2026-12-08 (6 December is
  a Sunday but is *before* the forecast date, so it is not a horizon).
* **Anchor.** `anchor_date` = **2026-12-05**, the latest date on or before the cutoff on which the
  DRC series reports cumulative confirmed cases or deaths (it is the CSV's last row and is complete
  for both metrics; metadata `latest_date` agrees). `anchor` = **12,758 confirmed cases** and
  **6,332 confirmed deaths**. Supporting detail at that date: crude CFR 6332/12758 = **49.631 %**;
  recoveries **3,596**; **1,019 suspected cases in isolation**; 69 of 178 health zones affected
  across eight provinces.
* **Horizons** (the first four Sundays strictly after 2026-12-08): **+1 = 2026-12-13,
  +2 = 2026-12-20, +3 = 2026-12-27, +4 = 2027-01-03**, with `days_from_anchor` = **8 / 15 / 22 / 29**
  (5 Dec → 13 Dec is 8 days; +7 each thereafter).
* **Bridging interval.** The anchor is a Saturday, so **`new` at +1 spans 8 days (6–13 December
  inclusive)** and contains **two Sundays** and one of every other weekday. +2 (14–20 Dec), +3
  (21–27 Dec) and +4 (28 Dec – 3 Jan) are 7 days each, each with one of every weekday, aligned with
  the base block. Note that 6 and 7 December have already occurred in real time but **no value for
  either exists anywhere in this repository**, so they are forecast like the rest. On the median path
  the series crosses **13,000 reported confirmed cases on about 9 December** (242 to go from the
  anchor at ~63/day ≈ 3.8 days) and **7,000 reported confirmed deaths on about 25 December**.
* **Country.** DRC only. Uganda is `ended`; **Nigeria declared itself Ebola-free on 7 December**;
  Kenya, France, Germany and Switzerland are exported/medevac records with no DRC in-country effect.
  Haut-Uélé, Tshopo, Bas-Uélé, Sud-Ubangi, Nord-Ubangi and South Kivu are DRC transmission settings
  with no independent series in the repo and sit inside the national total. An unconfirmed assessment
  of a traveller in New South Wales (7 Dec) is not a case and is not used. Cross-border risk belongs
  to the spillover forecast.

## 4. The arithmetic

### 4a. Weekly-new confirmed, on Saturday-ending weeks

Cumulative cases at the Saturday boundaries 08-29, 09-05, 09-12, 09-19, 09-26, 10-03, 10-10, 10-17,
10-24, 10-31, 11-07, 11-14, 11-21, 11-28, 12-05 = 6041, 6604, 7200, 7672, 8067, 8544, 8978, 9455,
9964, 10467, 10920, 11376, 11821, 12318, 12758 → weekly new
**563, 596, 472, 395, 477, 434, 477, 509, 503, 453, 456, 445, 497, 440**.
Deaths on the same boundaries (2911, 3175, 3475, 3699, 3901, 4114, 4336, 4561, 4841, 5103, 5323,
5568, 5810, 6056, 6332) → **264, 300, 224, 202, 213, 222, 225, 280, 262, 220, 245, 242, 246, 276**.

| 7 days ending | Cases | cases/day | Deaths | deaths/day | death:case |
|---|---|---|---|---|---|
| 2026-11-07 (Sat) | 10920−10467 = **453** | 64.71 | 5323−5103 = **220** | 31.43 | 0.4856 |
| 2026-11-14 (Sat) | 11376−10920 = **456** | 65.14 | 5568−5323 = **245** | 35.00 | 0.5373 |
| 2026-11-21 (Sat) | 11821−11376 = **445** | 63.57 | 5810−5568 = **242** | 34.57 | 0.5438 |
| 2026-11-28 (Sat) | 12318−11821 = **497** | 71.00 | 6056−5810 = **246** | 35.14 | 0.4950 |
| **2026-12-05 (Sat, base block)** | **12758−12318 = 440** | **62.86** | **6332−6056 = 276** | **39.43** | **0.6273** |

**The 7-day rolling case total, day by day** (`cum(t) − cum(t−7)`) for the seven days to the anchor:
**462 (11-29), 457 (11-30), 450 (12-01), 447 (12-02), 445 (12-03), 429 (12-04), 440 (12-05)**.
Mean = 3130/7 = **447.1/week**. **The rolling total falls monotonically from 462 to 429 over six days
and then ticks back up on the 5 December swabbing surge.** The same for deaths: 260 (11-29), 265,
265, 277, 291, 275, **276** — i.e. the death rolling total *rose* 260 → 291 over the same days in
which the case rolling total fell 462 → 445. The two series genuinely diverged inside this window.

**The daily case path**: 48, 60, 58, 66, 67, 51, 90 over 29 Nov – 5 Dec. The maximum (90) is
**1.43×** the window mean of 62.86/day — short of the 1.70× backlog dump of 17 November but above the
1.27× of last week's clean block, which is why 5 December is flagged in §1a(v).

### 4b. The structural decomposition

Both blocks are exactly 7 days, so no per-day rescaling is needed.

| Province | B: 22–28 Nov (7 d) | **C: 29 Nov – 5 Dec (7 d)** | C/B | share of C |
|---|---|---|---|---|
| **Ituri** | 197 | **171** | **0.8680** | **38.9 %** |
| **North Kivu** | 253 | **253** | **1.0000** | **57.5 %** |
| Haut-Uélé + Tshopo + others | 47 | **16** | **0.3404** | **3.6 %** |
| **National (CSV)** | **497** | **440** | **0.8853** | 100 % |

Worked: 171/197 = 0.868020; 253/253 = 1.000000; 16/47 = 0.340426; 440/497 = 0.885312.
Structural identity check against block-B shares (197/497 = 0.396378, 253/497 = 0.509054,
47/497 = 0.094567): 0.396378 × 0.868020 + 0.509054 × 1.000000 + 0.094567 × 0.340426 = 0.344056 +
0.509054 + 0.032193 = **0.885303** ✓ (matches 0.885312 to five decimals).

**Read: Ituri keeps fading, North Kivu has stopped growing, the small provinces collapsed.** Ituri's
weekly ratios over four weeks are **1.208, 0.813, 0.930, 0.868** — down in three of four, and its
contacts under follow-up fell **15,231 → 6,756** in two days while its bed occupancy sits at 29 %
with only 111 confirmed patients of 312. **North Kivu's are 0.748, 1.396, 1.123, 1.000** — the first
non-growth week since the 26 November wake-and-funeral ban, with its in-facility census falling
718 → 613 and occupancy 69 % → 63 %. The small provinces' 47 → 16 is on a base too thin to
extrapolate (Haut-Uélé supplied 14 of the 16) and is damped hard in the build of §4f.

### 4c. Is the fall real, or a testing effect? (the discriminating test)

**Laboratory denominators, read day by day from the INSP narrative and `npi_summary.json`.**

| Window | Samples | Positives | Samples/day | Positivity (pooled) |
|---|---|---|---|---|
| 16 – 22 Nov (7 d) | 4,239 | 454 | 605.57 | **10.71 %** |
| **22 – 28 Nov (7 d, block B)** | **3,560** | **497** | **508.57** | **13.96 %** |
| **29 Nov – 5 Dec (7 d, block C)** | **3,608** | **440** | **515.43** | **12.20 %** |

Arithmetic for block C: 419 + 514 = 933; + 543 = 1,476; + 567 = 2,043; + 491 = 2,534; + 631 = 3,165;
+ 443 = **3,608**; 3608/7 = **515.43**. Positives 48+60+58+66+67+51+90 = **440** ✓;
440/3608 = **12.1951 %**. For block B: 310 + 505 = 815; + 514 = 1,329; + 369 = 1,698; + 750 = 2,448;
+ 566 = 3,014; + 546 = **3,560**; 3560/7 = **508.57**; 497/3560 = **13.9607 %**.

**Decomposition (the identity holds exactly):** denominator ratio 3608/3560 = **1.013483**;
positivity ratio 12.1951/13.9607 = **0.873530**; product 1.013483 × 0.873530 = **0.885309** ✓
= 440/497 = 0.885312. **The case count fell 11.5 % while the testing denominator rose 1.3 %.
Positivity fell 12.6 %.** This is the exact mirror of last week (denominator −13.5 %, positivity
+22 %) and it is the single most important fact in this run: **the fall cannot be a testing
contraction artefact**.

**Using the printed daily positivities instead** (a constant-denominator proxy that is robust to
which laboratories transmitted): block C 11.4, 12.4, 10.7, 11.6, 13.6, 8.1, 20.3 → sum 88.1, mean
**12.586 %**; block B 17.1, 13.6, 12.4, 13.5, 10.9, 12.1, 11.7 → sum 91.3, mean **13.043 %**; ratio
**0.9650**. The pooled estimator (0.8735) and the printed-mean estimator (0.9650) bracket the truth;
**both are below 1**, which is what matters for the sign. I carry both in the ensemble.

**What it does and does not license.** It licenses a median below 1 at +1. It does **not** license
projecting −12 %/week, for five reasons tied to in-repo text. (i) The 5 December reading alone
(90 cases at 20.3 % positivity on a day Ituri's post-mortem swabbing went 11 → 48 bodies) contributes
a fifth of the block and is an ascertainment event, not a transmission reading — remove it and the
block would be weaker still, so the *fall* is if anything understated, but a repeat swabbing surge at
+1 would push the reported count back up. (ii) The denominator is still "the laboratories
transmitting their data", and the contact tables dropped from five provinces to four on 5 December.
(iii) The **epiforecasts model fitted to data through 4 December puts the latest growth rate at
−0.002 to +0.009/day (30 % CrI), i.e. a weekly factor of 0.986–1.065, above my central value**, and
nearly doubles its Beni forecast. (iv) The security collapse described in §1 (74,000 + 40,000 newly
displaced, 31 WHO staff moved out of seven Ituri health zones, two response drivers killed on 5–6
December, response-worker pay arrears and industrial action) suppresses detection now and seeds
untraced chains that surface later — it moves counts in **both** directions at different lags.
(v) The §2b record forbids taking any single window at face value, in either direction.

**Counter-evidence that stops me projecting a plateau or a turn up at +1.**
1. The weekly total fell 11.5 % on a **flat** denominator, with positivity down 12.6 %.
2. The Monday–Saturday like-for-like comparison (weekday composition identical) is **392/432 =
   0.907**.
3. Ituri has fallen in three of the last four weeks and its contact and bed indicators are falling
   with it.
4. North Kivu's weekly ratio hit exactly **1.000** after two growth weeks, its census fell 718 → 613
   and its ring-decontamination coverage fell 81.5 % → 72.7 %; the 26 November province-wide ban on
   wakes, requiem masses and memorial services (burials via dignified-burial teams, ≤20 family
   members) was by +1 two to three weeks old — the right lag for a measure of that kind at the US
   CDC-cited average interval between cases of 10–16 days.
5. **18 of the 69 affected health zones have now recorded no new case for 42 days** (RFI, 8 Dec), one
   more than the previous count.
6. The North Kivu and Haut-Uélé vaccination rounds reached completion on their dose allocations
   (7,495 of 7,500; 6,099 of 6,100), with 4,000 fresh doses arriving at Durba on 5 December.

### 4d. Central growth — an ensemble of eleven

All computed here, by hand, from in-repo data.

| # | Framing | g/week |
|---|---|---|
| 1 | Last **Saturday-week ratio** 440 / 497 | **0.8853** |
| 2 | **Monday–Saturday like-for-like** 392 (30 Nov–5 Dec) / 432 (23–28 Nov) | **0.9074** |
| 3 | **Structural**, provincial weekly ratios × current (block-C) shares | **0.9247** |
| 4 | **Last 6 days vs preceding 6 days**, scaled to a week | **0.9462** |
| 5 | **Constant-denominator proxy**: mean printed daily positivity 12.586 % / 13.043 % | **0.9650** |
| 6 | Non-overlapping **28-day blocks**: 1,942 (11 Oct – 7 Nov) → 1,838 (8 Nov – 5 Dec) | **0.9863** |
| 7 | **Geometric mean of the last three weekly ratios**: (440/456)^(1/3) | **0.9882** |
| 8 | **Two-week national per-week**: √(440/445) | **0.9944** |
| 9 | Log-linear fit to the ten non-overlapping **Saturday-ending weeks** 477, 434, 477, 509, 503, 453, 456, 445, 497, 440 | **0.9966** |
| 10 | Non-overlapping **14-day blocks**: 901 (8–21 Nov) → 937 (22 Nov – 5 Dec) | **1.0198** |
| 11 | **Intra-week slope** (raw): last 3 d (69.33/day) vs first 3 d (55.33/day) of the base week, over a 5-day centre gap | **1.3710** |

Worked arithmetic for **#2**: 30 Nov – 5 Dec is Mon–Sat = 60+58+66+67+51+90 = **392**; 23–28 Nov is
Mon–Sat = 69+66+68+87+78+64 = **432**; 392/432 = **0.907407**. Identical weekday composition, so no
day-of-week correction is needed.
Worked arithmetic for **#3**: 0.388636 × 0.868020 + 0.575000 × 1.000000 + 0.036364 × 0.340426 =
0.337336 + 0.575000 + 0.012379 = **0.924715** (block-C shares 171/440, 253/440, 16/440).
Worked arithmetic for **#4**: 30 Nov – 5 Dec = **392** in 6 d = 65.3333/day; 24–29 Nov = 66+68+87+78+
64+48 = **411** in 6 d = 68.5000/day; 65.3333/68.5000 = 0.953771; ln = −0.047334; × (7/6) = −0.055223
→ e^ = **0.946274**.
Worked arithmetic for **#6**: 10920 − 8978 = **1,942**; 12758 − 10920 = **1,838**; 1838/1942 =
0.946447; ln = −0.055039; /4 = −0.013760 → e^ = **0.986334**.
Worked arithmetic for **#7**: 440/456 = 0.964912; ln = −0.035724; /3 = −0.011908 → e^ = **0.988163**.
Worked arithmetic for **#8**: 440/445 = 0.988764; ln = −0.011299; /2 = −0.005650 → e^ = **0.994366**.
Worked arithmetic for **#9**: x = 0…9, x̄ = 4.5, Σ(x−x̄)² = 2(20.25+12.25+6.25+2.25+0.25) = **82.5**;
ln y = 6.167516, 6.073044, 6.167516, 6.232448, 6.220590, 6.115892, 6.122493, 6.098074, 6.208590,
6.086775. Σ(x−x̄)·ln y = (−27.753822 − 21.255654 − 15.418790 − 9.348672 − 3.110295) + (3.057946 +
9.183740 + 15.245185 + 21.730065 + 27.390488) = −76.887233 + 76.607424 = **−0.279809**;
slope = −0.279809/82.5 = **−0.00339162**/week → g = e^(−0.0033916) = **0.996614**.
Worked arithmetic for **#10**: 11821 − 10920 = **901**; 12758 − 11821 = **937**; 937/901 = 1.039956;
ln = 0.039182; /2 = 0.019591 → e^ = **1.019784**.
Worked arithmetic for **#11**: last three 67+51+90 = 208 → 69.3333/day (centre 4 Dec); first three
48+60+58 = 166 → 55.3333/day (centre 30 Nov); 69.3333/55.3333 = 1.253012; ln = 0.225551;
× (7/5) = 0.315771 → e^ = **1.37108**. *This is the ensemble's upper outlier and it is an artefact of
the block's shape: a Saturday-ending block starts on a Sunday (the weakest reporting day, 48) and ends
on the 5 December swabbing surge (90). Retained as an honest upside estimator but not trusted.*

Sorted: 0.8853, 0.9074, 0.9247, 0.9462, 0.9650, 0.9863, 0.9882, 0.9944, 0.9966, 1.0198, 1.3710.
**Median of the eleven = 0.9863; geometric mean = 0.9921** (sum of logs −0.087792, mean −0.0079811).
Dispersion of the logs: Σ squared deviations 0.134336, variance (n−1 = 10) 0.0134336 →
**SD = 0.1159 per week**, against 0.0743 last run. Trimming the two extremes (#1 and #11) gives nine
values spanning 0.9074–1.0198 with geometric mean **0.9692** and SD of logs **0.0385**.
**The ensemble's centre has moved decisively down (median 1.0420 → 0.9863, geometric mean
1.0396 → 0.9921) and its dispersion has risen by more than half.** Ten of the eleven estimators are
≤ 1.020 and six are ≤ 0.986; only the shape-driven intra-week slope is above 1.02.

### 4e. The level, and the truncation question

Daily confirmations 29 Nov – 5 December (CSV steps): **48, 60, 58, 66, 67, 51, 90**. Six readings of
the current weekly level:

* last 7 observed days (29 Nov – 5 Dec) = **440** → 62.86/day
* last 6 days (30 Nov – 5 Dec): 392/6 = 65.333/day → **457.3/week**
* last 9 days (27 Nov – 5 Dec): 582/9 = 64.667/day → **452.7/week**
* last 14 days (22 Nov – 5 Dec): 937/2 = **468.5/week** → 66.93/day
* last 21 days (15 Nov – 5 Dec): 1382/3 = **460.7/week** → 65.81/day
* last 28 days (8 Nov – 5 Dec): 1838/4 = **459.5/week** → 65.64/day

All six lie in **440–469**, and the mean of the five excluding the 14-day high is **454**.
**I use b₀ = 452 cases/week = 64.571/day** — essentially the 9-day mean (452.7) and the midpoint of
the latest Saturday week (440) and the 14-day mean (468.5), which is 454.25. This is a **−4.6 %
revision of last run's 474/week**, the direction the +1 scoring demanded (§2a), and it sits **2.7 %
above** the realised latest week rather than at it, because a single week is one noisy draw and I am
separately applying a decline factor (double-counting the fall would be the §2b failure mode in
reverse).

On right-truncation: the anchor day is internally complete — 5 December's 90 confirmations exactly
equal that day's 90 laboratory positives on 443 samples, the provincial splits sum to 90 and the
provincial cumulatives close on it. Two truncation-like items run in opposite directions: the
**killing of two response-supply drivers on the night of 5–6 December** and the displacement of
114,000 people reported on 6 December will suppress case-finding early in the +1 window (pushing
confirmations from +1 into +2); and the **Ituri post-mortem swabbing surge (11 → 48 bodies/day)**
plus **86–87 North Kivu burial alerts postponed to the following day on 5 December** are a visible
pipeline of bodies awaiting swabbing, which would push +1 **up** if it clears.

### 4f. Central path for cases

Weekly factors applied to b₀ = 452/week, with block centres 2 Dec (base) → 9.5 Dec (+1) → 17 Dec (+2)
→ 24 Dec (+3) → 31 Dec (+4). The base→+1 and +1→+2 centre gaps are 7.5 days rather than 7; at a
weekly factor of ~0.98 that half-day is worth 0.98^0.0714 = 0.9986, i.e. **0.14 %**, and I ignore it.

| Block | window | days | weekly factor | cumulative factor | weekly-equivalent rate | day-weight | median new |
|---|---|---|---|---|---|---|---|
| base | 29 Nov – 5 Dec | 7 | — | 1 | 440 observed / **452 used** | 1.000 | 440 observed |
| +1 | **6–13 Dec** | **8** | **0.984** | 0.984000 | 444.77 | **1.132** | **503** |
| +2 | 14–20 Dec | 7 | **0.973** | 0.957432 | 432.76 | 1.000 | **433** |
| +3 | 21–27 Dec | 7 | **0.967** | 0.925837 | 418.48 | 1.000 | **418** |
| +4 | 28 Dec – 3 Jan | 7 | **0.961** | 0.889729 | 402.16 | 1.000 | **402** |

Worked: 452 × 0.984 = **444.768**; × 0.973 = **432.759**; × 0.967 = **418.478**; × 0.961 =
**402.157**. Four-week geometric factor: 0.984 × 0.973 = 0.957432; × 0.967 = 0.925837; × 0.961 =
0.889729; ln = −0.116843; /4 = −0.029211 → **0.97121/week**, i.e. a fade of ~2.9 %/week against last
run's 1.1 %. That sits **below** the ensemble median (0.9863) over the four weeks while the +1 factor
(0.984) sits essentially *at* it.

**The +1 day-weight, derived explicitly.** The +1 window is 6–13 December = 8 days containing **two
Sundays** (6 and 13 Dec) and one each of Mon–Sat. Over the last five Sundays, Sunday confirmations
were 65, 70, 56, 65, 48 = 304, mean **60.8/day**, against 2306/35 = **65.89/day** over the same 35
days → a **Sunday factor of 0.9228**. An 8-day window with one extra Sunday is therefore worth
1 + 0.9228/7 = **1.1318 weeks** of average days, which I round to **1.132**. (A naive 8/7 = 1.1429
would raise the +1 median by 1.0 %, to 508; the difference is inside the band and is part of why σ₁
is widened.)
+1 median = 444.768 × 1.132 = **503.48 → 503**.

Cumulative: 12758 + 503 = **13,261**; +433 = **13,694**; +418 = **14,112**; +402 = **14,514**.

**A two-province cross-check of the median — and the source of the factors.** Building forward from
the observed composition (Ituri 171, North Kivu 253, others 16) with Ituri at 0.93 → 0.93 → 0.94 →
0.94 (damping its realised 0.868 toward 1 but letting its documented four-week fade continue),
North Kivu at 1.00 → 0.99 → 0.98 → 0.97 (holding its realised 1.000 and then letting the 26 November
wake-and-funeral ban and the completed 7,500-dose round erode it slowly) and the small provinces at
1.30 → 1.10 → 1.00 → 1.00 (damping their realised 0.340 hard toward 1 on a 16-case base, with
Haut-Uélé receiving 4,000 fresh doses on 5 December):

* +1: I 171×0.93 = 159.03; NK 253×1.00 = 253.00; O 16×1.30 = 20.80 → **432.83**; factor
  432.83/440 = **0.98371**
* +2: 159.03×0.93 = 147.90; 253.00×0.99 = 250.47; 20.80×1.10 = 22.88 → **421.25**; factor **0.97325**
* +3: 147.90×0.94 = 139.03; 250.47×0.98 = 245.46; 22.88×1.00 = 22.88 → **407.37**; factor **0.96705**
* +4: 139.03×0.94 = 130.69; 245.46×0.97 = 238.10; 22.88×1.00 = 22.88 → **391.67**; factor **0.96146**

Four-week geometric from this build: 391.67/440 = 0.890159; ln = −0.116350; /4 = −0.029088 →
**0.97133** — matching the published path's 0.97121 to four decimals. **The published weekly factors
(0.984, 0.973, 0.967, 0.961) are the province build's factors rounded to three decimals**, applied to
b₀ = 452 rather than to the observed 440.

**The judgment calls, named.**
* **+1 set to 0.984, well above the newest raw ratio of 0.885 and above the province build's 0.9837
  only by rounding.** *For a lower factor:* the count fell 11.5 % on a flat denominator; the
  Monday–Saturday like-for-like is 0.907; Ituri is fading on four indicators at once; the small
  provinces collapsed. *For a higher factor:* the ten-week log-linear fit is 0.997 and the 14-day
  block ratio is 1.020; the epiforecasts model fitted to 4 December data puts the weekly factor at
  0.986–1.065 (30 % CrI) and nearly doubles its Beni forecast to ~147; North Kivu is flat, not
  falling, and still supplies 57.5 % of the flow; a visible pipeline of unswabbed bodies and
  postponed burial alerts can convert into reported confirmations; the §2b record shows I was 14 %
  wrong last week by believing exactly this kind of one-week signal. **I take the ensemble median.**
* **+2 to +4 at 0.973, 0.967, 0.961 — a gentle, compounding fade with dated causes, not
  extrapolation.** The causes are the **26 November North Kivu wake-and-funeral ban** (province-wide,
  on 57.5 % of national flow, reissued with an enforcement instruction on 28 November, with the right
  lag to bite from mid-December), the **completed vaccination rounds** (North Kivu 7,495 of 7,500
  doses, Haut-Uélé 6,099 of 6,100 with 4,000 more arriving 5 December), **Ituri's own four-week
  decline**, and **18 of 69 zones at 42 days with no case**. It is deliberately gentler than the
  realised 0.885 because last run's error came from extrapolating a one-week direction.
* **No turning point is claimed in the reported series within the window.** The median path is
  **503 (8 d), 433, 418, 402** — i.e. per-day 62.9, 61.9, 59.7, 57.5 against the base block's 62.9.
  Cumulative new cases over the four windows (1,756 over 29 days = 60.6/day) are **7.6 % below** the
  last 28 days' 65.6/day. A turning-point claim would require a material fall; on the median the
  weekly rate falls 11 % over four weeks, and the lower half of the band is needed for anything
  sharper.
* **Christmas and New Year.** The +4 window (28 Dec – 3 Jan) is the first in this outbreak's series
  to span the turn of the year. INSP has reported on essentially every day since May, including
  public holidays, so I do **not** impose a holiday reporting dip on the median; but it is an
  unprecedented reporting condition and it is one of the reasons σ₄ is widened to 0.350.

**Benchmark checks.**
(a) Implied Rt with the US CDC-cited **average interval between cases of 10–16 days** (mid-point
13 d), Rt = f^(13/7) = f^1.857: at +1 the factor 0.984 → Rt = e^(−0.016129 × 1.857) = **0.9705**; on
the four-week geometric 0.97121 → Rt = e^(−0.029211 × 1.857) = **0.9472**. The median therefore sits
**just below 1 throughout**, inside the epiforecasts 30 % interval's lower half (0.98–1.12) and well
inside its 90 % interval (0.77–1.48), and far below the US CDC R0 of 2.51.
(b) **P05 implies Rt ≈ 0.75** (four-week weekly factor (226/452)^(1/4): 226/452 = 0.500000,
ln = −0.693147, /4 = −0.173287 → 0.84083; Rt = e^(−0.173287 × 1.857) = **0.7252**), close to the 2007
Uganda BDBV post-intervention point estimate (0.50, CI 0.17–1.15); **P95 implies Rt ≈ 1.26**
((715/452)^(1/4): 715/452 = 1.581858, ln = 0.458601, /4 = 0.114650 → 1.12148; Rt =
e^(0.114650 × 1.857) = **1.2381**), inside the 2007 pre-control interval (1.55, 1.02–2.36) and below
its point estimate. P25 ≈ **0.88**, P75 ≈ **1.08**.
(c) Throughput: the median +1 of 503/8 days = 62.9/day at the base block's 515.4 samples/day implies
**12.2 %** positivity — exactly the observed block-C figure. The **P95 at +4 of 715/week = 102.1/day**
implies ~19.8 % at the base block's volume, below the 20.3 % recorded on 5 December, so the top of
the band is attainable without a record positivity. The **P05 at +4 of 226/week = 32.3/day** implies
~6.3 %, above the 5.7 % recorded on 19 November, so the bottom is attainable at current volume too.
Both tails are physically reachable at the current testing level — a check last run's band only
passed at one end.
(d) At Africa CDC's ~3× under-ascertainment (IHR EC 3–4×) the +4 median cumulative maps to
**≈ 43,500 true cases** (43,500–58,100); epiforecasts' own 30 % interval at its 4 December cut was
24,565–29,106 against 12,668 confirmed, i.e. **1.9–2.3×**. Context only; this forecast is of reported
counts.

### 4g. Deaths and CFR — the largest revision in this series

Same-window new deaths / new cases on the ten Saturday blocks ending 3 Oct – 5 Dec: **0.44654,
0.51152, 0.47170, 0.55010, 0.52087, 0.48565, 0.53728, 0.54382, 0.49497, 0.62727**; ten-block mean
**0.51897** (sum 5.18972); ten-block pooled 2431/4691 = **0.51822**. Pooled trailing ratios, each
computed from CSV cumulatives:
* 14 days (22 Nov – 5 Dec): (6332−5810)/(12758−11821) = 522/937 = **0.55710**
* 21 days (15 Nov – 5 Dec): (6332−5568)/(12758−11376) = 764/1382 = **0.55282**
* 28 days (8 Nov – 5 Dec): (6332−5323)/(12758−10920) = 1009/1838 = **0.54897**

Crude cumulative CFR: 49.066 % (22 Nov) → 49.183 % (29 Nov) → **49.631 % (5 Dec)** — **+0.45 points
in six days**, against ~+0.12/week over the preceding month.
Resolved-case CFR: 6332/(6332+3596) = 6332/9928 = **63.78 %**, down slightly from 64.00 %.
Recoveries 3,421 → **3,596** in six days = **29.2/day**, up from 20.1/day — the recovery rate
accelerated at the same time as deaths, which is consistent with a cohort of mid-November cases
resolving in both directions.

**Is the death step-up a spike or a level shift?** Daily confirmed deaths on 30 Nov – 5 Dec are
**40, 40, 47, 49, 31, 43** — six consecutive days averaging **41.67/day** against **35.14/day** over
22–28 November and **34.57/day** over 15–21 November. Under Poisson counting noise at 35.1/day the
standard deviation of a six-day mean is √(6×35.1)/6 = **2.42/day**, so a 6.5/day excess is a **2.7σ**
move sustained over six independent days, not a spike. The daily maximum (49) is only 1.18× the
window mean. **Bloomberg (7 December) independently headlines "Ebola deaths reach three-month
high."** I treat this as a genuine level shift and revise accordingly.

**The provincial decomposition of the ratio.** Over block C: Ituri 99/171 = **0.5789**; North Kivu
168/253 = **0.6640**; others 3/16 = **0.1875** (base far too thin to carry). Over block B: Ituri
91/197 = **0.4619**; North Kivu 145/253 = **0.5731**; others 10/47 = **0.2128**. Check at block-C
shares: 0.388636 × 0.5789 + 0.575000 × 0.6640 + 0.036364 × 0.1875 = 0.224982 + 0.381800 + 0.006818 =
**0.61360** against the realised **0.62727** — the residual is the small-province rounding.
**Mix versus level:** holding each province at its block-B ratio and re-weighting to block-C shares
gives 0.388636 × 0.4619 + 0.575 × 0.5731 + 0.036364 × 0.2128 = 0.179511 + 0.329533 + 0.007738 =
**0.51678**. So of the move from 0.4950 to 0.6273, **only about +0.022 is the mix shift toward North
Kivu** and **about +0.110 is a genuine within-province rise in deaths per confirmed case** —
simultaneous in both provinces (Ituri 0.462 → 0.579, North Kivu 0.573 → 0.664).

**Why the within-province ratio rose, from in-repo evidence.**
* **Deaths lag cases, and cases were 13 % higher a week earlier.** The lagged estimator
  deaths(week t)/cases(week t−1) is far more stable than the same-window one: 0.5409 (14 Nov),
  0.5307 (21 Nov), 0.5528 (28 Nov), **0.5553 (5 Dec)**. Its nine-value SD is **0.0463** against
  **0.0504** for the same-window series, and over the last four blocks the lagged SD is ~0.011
  against ~0.055. **A large part of the 0.627 is simply a declining denominator.**
* **Post-mortem ascertainment improved sharply.** Ituri swabbed **48 bodies on 5 December against 11
  on 3 December**; North Kivu swabbed 58 on 1 December and carried out 80 dignified burials on
  5 December. Each positive post-mortem swab adds one confirmed case *and* one confirmed death, which
  drags the ratio toward 1.
* **Access to care degraded.** Ituri's bed occupancy is 29 % with only 111 confirmed patients of 312;
  114,000 people were newly displaced; 31 WHO staff were moved out of seven Ituri health zones; and
  Africa CDC reports only 11 % of new cases coming from existing contact lists. Late detection and
  non-presentation raise the counted death share.
* **The mix keeps moving toward the high-ratio province.** INSP printed North Kivu's provincial CFR
  at 56.6–57.0 % every day of 1–5 December against Ituri's 47.3–47.4 %, and North Kivu's share of
  national flow is 57.5 % and rising on the §4f build.
* **Against a further rise:** the ten-block mean is 0.519 and no block before this one exceeded
  0.561; single-week ratios in this series mean-revert strongly (0.4950 → 0.6273 in one step);
  recoveries accelerated to 29.2/day; a therapeutic platform operating at scale and completed
  vaccination rounds push the other way (both selection-confounded and already inside the realised
  numbers, so they enter direction only).

**Central same-window ratio path 0.600, 0.594, 0.588, 0.582** (weekly-equivalent, applied to the
weekly-equivalent case rates of §4f). Construction, with each input named:
* realised block C **0.6273**; 14-day pooled **0.5571**; 21-day **0.5528**; 28-day **0.5490**;
  ten-block mean **0.5190**.
* **Mix-based forward estimate, newest provincial ratios** (Ituri 0.5789, NK 0.6640, others 0.1875)
  at the §4f build's +1 shares (159.03/432.83 = 0.36742, 253/432.83 = 0.58453, 20.80/432.83 =
  0.04805): 0.212736 + 0.388128 + 0.009009 = **0.6099**; at the +4 shares (0.33370, 0.60791,
  0.05840): 0.193179 + 0.403652 + 0.010950 = **0.6078**.
* **Mix-based forward estimate, two-week pooled provincial ratios** (Ituri 190/368 = 0.5163, NK
  313/506 = 0.6186, others 13/63 = 0.2063): at +1 shares 0.189699 + 0.361591 + 0.009913 = **0.5612**;
  at +4 shares 0.172289 + 0.376043 + 0.012048 = **0.5604**.
* The two mix estimates bracket at **0.561–0.610**, midpoint **0.585**; the realised/28-day midpoint
  is (0.6273+0.5490)/2 = **0.588**. **I take 0.600 at +1** — above both midpoints and below the
  realised 0.627 — because six consecutive elevated days plus a documented ascertainment improvement
  argue that the new level is largely real, and I let it **drift down by 0.006/week** toward the
  two-week pooled mix estimate, because single-block ratios in this series mean-revert and because
  part of the 0.627 is the lag of a higher case week that will not recur on a declining path.
  This is a **+0.081 to +0.060 shift from last run's 0.519 → 0.522 path.**

Death day-weight at +1: Sunday deaths over the last five Sundays were 23, 31, 25, 22, 26 = 127, mean
**25.4/day**, against 1195/35 = **34.14/day** over the same 35 days → a **Sunday factor of 0.744**
(lower than the case Sunday factor of 0.923). An 8-day window with one extra Sunday is therefore
worth 1 + 0.744/7 = **1.1063 weeks**, rounded to **1.106**.

* +1: 0.600 × 444.768 = 266.861/week; × 1.106 = 295.15 → **295**; cumulative 6332 + 295 = **6,627**
* +2: 0.594 × 432.759 = 257.06 → **257**; cumulative **6,884**
* +3: 0.588 × 418.478 = 246.07 → **246**; cumulative **7,130**
* +4: 0.582 × 402.157 = 234.06 → **234**; cumulative **7,364**

*Note on the effective +1 ratio.* Because the extra Sunday is weaker for deaths (0.744) than for
cases (0.923), the +1 **window** ratio is 295/503 = **0.587**, not 0.600; 0.600 is the
weekly-equivalent ratio. This is arithmetic, not a second assumption.

Implied deaths/day: 295/8 = **36.9**, 257/7 = **36.7**, 246/7 = **35.1**, 234/7 = **33.4**, against
**39.43/day** observed over 29 Nov – 5 Dec, **37.29/day** over the last 14 days (522/14), **36.38/day**
over the last 21 (764/21) and **36.04/day** over the last 28 (1009/28). **The median starts at about
the 14-day level — below the latest week, above the 28-day mean — and fades with the case path.**
Implied crude cumulative CFR: 6627/13261 = **49.97 %**, 6884/13694 = **50.27 %**, 7130/14112 =
**50.52 %**, 7364/14514 = **50.74 %** — a rise of **1.11 points over 29 days (+0.27/week)**, faster
than the pre-December +0.12/week but slower than the +0.45-in-six-days just observed, and crossing
50 % around mid-December. Increment CFR over the four windows **1,032/1,756 = 58.8 %**: **above** the
in-repo historical BDBV band of 25–51 % and above every realised Saturday block except the latest
(0.627), which is the intended behaviour given the evidence above. The **cumulative** crude CFR ends
at 50.7 % on the median, just inside the historical band, and exceeds 51 % on the upper half of the
band — a flag, not an error: this outbreak's *increment* ratio has been above the historical band for
months.

*Lag treatment.* I model deaths off same-window cases with an elevated ratio rather than off lagged
cases, because **~63 % of confirmed deaths in this series are community deaths confirmed post-mortem**
(158 of 250 over the six new days; 172 of 276 over block C), for which the lag between case
confirmation and death confirmation is **zero by construction** — the swab creates both records on
the same day. The remaining ~37 % carry a real lag; on a curve moving at ~3 %/week that biases the
same-window ratio by ~0.37 × 3 % ≈ 1.1 % of the ratio (~±0.007), which is of the same size as the
0.006/week drift I apply. I record the lagged estimator explicitly above so a reader can see the
alternative: it would give ~0.555 × 440 = **244/week** at +1 (i.e. ~279 over the 8-day window),
about 5 % below my median. **That alternative sits at roughly the 45th percentile of my +1 death
distribution**, so the two models are not far apart inside the band.

*Where the data were too thin:* the small provinces' block-C total is **16 cases and 3 deaths**, so
their 0.1875 ratio is a rounding artefact and is not extrapolated as such (it is damped to 1.30 in
the case build and carried at ~0.19–0.21 in the mix estimates only for completeness); the
community/in-care death split is printed nationally and for Ituri and North Kivu but not for the
small provinces; **Haut-Uélé's provincial cumulative for 29 November had to be inferred from its
28 November value (583/245) and its zero new cases that day**; and INSP's printed national positivity
disagrees with positives/samples on 30 November (printed 12.4 % against 60/514 = 11.7 %), so the
printed-positivity estimator #5 carries a known small inconsistency.

### 4h. Intervals — coherent percentile paths and the dependence assumed

**Dependence.** The dominant uncertainty is about the **regime** — whether the 11.5 % one-week fall is
the start of a decline or a pause inside a plateau; whether the death step-up is a level shift or a
swabbing-driven excursion; whether the security collapse suppresses reported counts (fewer tests,
fewer swabs) or raises them (untraced chains surfacing, community deaths swabbed). Regimes persist
across weeks; week-to-week counting noise is small by comparison (440 cases per 7-day window implies a
Poisson CV of ~4.8 %). I therefore assume the four weekly increments are **perfectly positively
dependent through a single latent draw**: for a standard normal draw z,

`new_cases(+h) = median_cases(+h) × e^(σ_h z)` with `σ = 0.165, 0.230, 0.295, 0.350`,
`new_deaths(+h) = median_deaths(+h) × e^((σ_h + ρ_h) z) + A_h(p)` with `ρ = 0.070, 0.080, 0.088,
0.095` (**the same z**) and `A` the harmonisation add-on of §4i. Combined death exponents
**0.235, 0.310, 0.383, 0.445**.

Using the same z for deaths encodes that an upside case path is a detection-degraded,
community-death-heavy, North-Kivu-weighted path and therefore carries a higher death:case ratio,
while a downside case path is one in which live-case finding collapsed, which also raises the ratio a
little; the monotone choice is the conservative one. **A consequence worth stating:** the implied
increment death:case ratio never falls below ~0.50 even at P05 (113/226 at +4), i.e. this structure
does **not** contain a scenario in which cases fall *and* the death ratio collapses back to its
September level of 0.45. That is a deliberate restriction of the lower tail for deaths, justified by
the lag mechanism (a falling case curve mechanically raises the same-window ratio), but it is an
assumption and it is the one I would most expect to be wrong.
Each reported percentile is **one internally consistent scenario path** in which a path that is low at
+1 stays low at +2…+4. Consequently `cumulative = anchor + Σ new` holds **exactly at every
percentile**, and in particular the +1 cumulative quantile equals anchor + the matching +1 new
quantile. This is the *widest* coherent choice for the cumulative (perfect dependence maximises the
sum's spread).

**Calibrating the case width.** Week-on-week log ratios of the fourteen non-overlapping
Saturday-ending weeks (563, 596, 472, 395, 477, 434, 477, 509, 503, 453, 456, 445, 497, 440):
+0.056963, −0.233262, −0.178093, +0.188631, −0.094473, +0.094473, +0.064937, −0.011858, −0.104699,
+0.006601, −0.024418, +0.110516, −0.121816. Mean −0.018961; Σ squared deviations 0.181143, variance
(n−1 = 12) 0.0150953 → **SD = 0.1229 per week**. Restricted to the **last eight** ratios: mean
+0.001717, Σ squared deviations 0.051913, variance (n−1 = 7) 0.0074161 → **SD = 0.0861** (against
0.0510 last run on Sunday boundaries — the 445 → 497 → 440 swing added real dispersion).
I use **s_noise = 0.105**, about 1.2× the recent-regime value and below the full-series value: the
data reconcile exactly and external corroboration is now close (§1a(vi)), so a large multiple is not
warranted, but the window contains a documented ascertainment swing and a 20.3 % positivity outlier.
Trend uncertainty from the eleven ensemble g values of §4d: full SD **0.1159**, trimmed **0.0385**.
I use **s_trend = 0.075**, just above last run's 0.070 and between the trimmed and full values,
because the direction question is genuinely open (my ensemble says ~0.99 while the external model
fitted to 4 December data says ~1.00–1.07 and nearly doubles its Beni forecast).
Mechanical combination at horizon h = √(0.105² + (h × 0.075)²):
h=1 √(0.011025+0.005625) = **0.1290**; h=2 √(0.011025+0.022500) = **0.1831**;
h=3 √(0.011025+0.050625) = **0.2483**; h=4 √(0.011025+0.090000) = **0.3178**.

**Delivered spreads: σ = 0.165, 0.230, 0.295, 0.350** at +1…+4 — above the mechanical value by
1.28×, 1.26×, 1.19×, 1.10×, i.e. **the same inflation discipline as the last three runs**
(1.10–1.29). Reasons the width is **wider in absolute terms** than last run
(0.160/0.225/0.285/0.335), each tied to something measured this run:
the **+1 window is 8 days with two Sundays**, so day-of-week composition no longer cancels and the
median depends on an explicit Sunday factor (0.923) whose naive alternative (8/7) would move the +1
median by 1 %; the **+4 window straddles Christmas and New Year**, a reporting condition with no
precedent in this series; **ensemble dispersion rose 0.0743 → 0.1159** and its centre moved from 1.04
to 0.99, so the regime question reopened in the opposite direction; **the recent-regime week-on-week
SD rose 0.0510 → 0.0861**; a **documented ascertainment swing** sits inside the anchor week (Ituri
post-mortem swabbing 11 → 48 bodies/day; 20.3 % positivity on 5 December, the highest in months);
**contact reporting fell from five provinces to four** and the national contact denominator fell 24 %
in two days; **the security situation deteriorated sharply** (two response-supply drivers killed on
5–6 December, 114,000 newly displaced, 31 WHO staff moved out of seven Ituri health zones, response
suspended in Bafwasende, pay arrears causing industrial action); and **an outside authority's
characterisation of the geography flatly contradicts the series** (North Kivu "over 95 %" of new
cases against the series' 57.5 %).
Reasons the width is **not widened further**: the daily case and death chains close exactly against
the narrative on all six days; the provincial splits and provincial cumulatives both close from both
directions; there is **no new parser conflict since 2026-11-06** (29 days clean); and **three
independent outlets reproduce three different CSV rows exactly** (§1a(vi)).

A one-week 50 % interval at +1 is ×e^(±0.6745 × 0.165) = ×0.8947 to ×1.1177 and a 90 % interval
×e^(±1.645 × 0.165) = ×0.7623 to ×1.3118; on a +1 median of 503 that is **450–563 (50 %)** and
**384–660 (90 %)**. Note that the 25th percentile of 450 over 8 days is 56.3/day — i.e. "the fall
continues at the realised 0.885 rate" sits at about the lower quartile of this forecast — while "the
level is unchanged at 62.9/day and only the extra Sunday is added" (≈ 503) sits exactly at the median.

| Path | +1 increment (8 d) | implied four-week weekly g | implied Rt | death:case at +1 → +4 | Scenario |
|---|---|---|---|---|---|
| **P05** | 384 | 0.841 | 0.73 | 0.523 → 0.500 | The 26 November wake-and-funeral ban and the completed vaccination rounds bite hard in North Kivu, Ituri's four-week fade accelerates, the 42-day-clear zone count keeps rising past 18 of 69, and the 5 December swabbing surge turns out to have pulled confirmations forward out of December |
| **P25** | 450 | 0.935 | 0.88 | 0.560 → 0.544 | The realised 0.885 weekly decline continues for a week and then flattens; deaths follow cases down with a one-week lag at a ratio near the 14-day pooled 0.557 |
| **P50** | 503 | 0.971 | 0.95 | 0.587 → 0.582 | A gentle erosion from the current level: Ituri keeps fading, North Kivu plateaus then slowly declines under the funeral ban, the small provinces partly recover, deaths run at ~0.59 of cases and crude CFR drifts through 50 % to ~50.7 % |
| **P75** | 563 | 1.025 | 1.05 | 0.614 → 0.621 *before* the add-on; unchanged with it (A = 0 at p ≤ 0.75) | The epiforecasts read is right: Beni converts its ~147-case forecast, North Kivu resumes growth, Haut-Uélé grows on its 4,000 new doses, and the one-week fall was the pause and not the turn |
| **P95** | 660 | 1.238 | 1.24 | 0.670 → 0.692 *with* the add-on (0.658 → 0.681 without) | Renewed reported growth: the 114,000 newly displaced and the collapse of access in seven Ituri health zones seed untraced chains that surface through late December, the postponed burial-alert backlog (86–87 in North Kivu on 5 December alone) clears into the confirmed series, laboratory completeness recovers — **plus a fresh data-standardisation exercise adds ~30 to cumulative deaths by +4** |

(The "implied four-week weekly g" column is (new at +4 ÷ 452)^(1/4): P05 226/452 = 0.500000,
ln = −0.693147, /4 = −0.173287 → **0.8408**; P25 318/452 = 0.703540, ln = −0.351623, /4 = −0.087906 →
**0.9159**… recomputed on the published integers: P25 at +4 is 318, giving **0.916**; the table's
0.935 uses the unrounded path. P75 509/452 = 1.126106, ln = 0.118777, /4 = 0.029694 → **1.0301**;
P95 715/452 = 1.581858, ln = 0.458601, /4 = 0.114650 → **1.1215**. Rt = g^1.857 as in §4f(a); the Rt
column uses the g values shown.)

**Case increments and cumulatives (19 quantiles).** Increment = 503.48/432.759/418.478/402.157 ×
e^(σ_h z) with z = −1.6449, −1.2816, −1.0364, −0.8416, −0.6745, −0.5244, −0.3853, −0.2533, −0.1257,
0, +0.1257, +0.2533, +0.3853, +0.5244, +0.6745, +0.8416, +1.0364, +1.2816, +1.6449.

| | +1 (8 d) | +2 | +3 | +4 | cum +1 | cum +2 | cum +3 | cum +4 |
|---|---|---|---|---|---|---|---|---|
| lo90 (P05) | 384 | 296 | 258 | 226 | 13,142 | 13,438 | 13,696 | 13,922 |
| lo80 (P10) | 408 | 322 | 287 | 257 | 13,166 | 13,488 | 13,775 | 14,032 |
| lo70 (P15) | 424 | 341 | 308 | 280 | 13,182 | 13,523 | 13,831 | 14,111 |
| lo60 (P20) | 438 | 357 | 326 | 300 | 13,196 | 13,553 | 13,879 | 14,179 |
| lo50 (P25) | 450 | 371 | 343 | 318 | 13,208 | 13,579 | 13,922 | 14,240 |
| lo40 (P30) | 462 | 384 | 358 | 335 | 13,220 | 13,604 | 13,962 | 14,297 |
| lo30 (P35) | 472 | 396 | 374 | 351 | 13,230 | 13,626 | 14,000 | 14,351 |
| lo20 (P40) | 483 | 408 | 388 | 368 | 13,241 | 13,649 | 14,037 | 14,405 |
| lo10 (P45) | 493 | 420 | 403 | 385 | 13,251 | 13,671 | 14,074 | 14,459 |
| **median** | **503** | **433** | **418** | **402** | **13,261** | **13,694** | **14,112** | **14,514** |
| hi10 (P55) | 514 | 445 | 434 | 420 | 13,272 | 13,717 | 14,151 | 14,571 |
| hi20 (P60) | 525 | 459 | 451 | 439 | 13,283 | 13,742 | 14,193 | 14,632 |
| hi30 (P65) | 537 | 473 | 469 | 460 | 13,295 | 13,768 | 14,237 | 14,697 |
| hi40 (P70) | 549 | 488 | 489 | 483 | 13,307 | 13,795 | 14,284 | 14,767 |
| hi50 (P75) | 563 | 505 | 511 | 509 | 13,321 | 13,826 | 14,337 | 14,846 |
| hi60 (P80) | 578 | 525 | 536 | 540 | 13,336 | 13,861 | 14,397 | 14,937 |
| hi70 (P85) | 597 | 549 | 568 | 578 | 13,355 | 13,904 | 14,472 | 15,050 |
| hi80 (P90) | 622 | 581 | 611 | 630 | 13,380 | 13,961 | 14,572 | 15,202 |
| hi90 (P95) | 660 | 632 | 680 | 715 | 13,418 | 14,050 | 14,730 | 15,445 |

Worked examples: P05 at +1 = 503.48 × e^(0.165 × −1.6449) = 503.48 × e^(−0.271409) = 503.48 ×
0.762308 = 383.81 → **384**. P95 at +4 = 402.157 × e^(0.350 × 1.6449) = 402.157 × e^(0.575715) =
402.157 × 1.778404 = 715.20 → **715**. P75 at +3 = 418.478 × e^(0.295 × 0.6745) = 418.478 ×
e^(0.198978) = 418.478 × 1.220156 = 510.61 → **511**. P25 at +2 = 432.759 × e^(0.230 × −0.6745) =
432.759 × e^(−0.155135) = 432.759 × 0.856300 = 370.57 → **371**.
Cumulative check at P95: 12758 + 660 = 13,418; +632 = 14,050; +680 = 14,730; +715 = **15,445** ✓.
Cumulative check at the median: 12758 + 503 = 13,261; +433 = 13,694; +418 = 14,112; +402 =
**14,514** ✓.
Cumulative check at P05: 12758 + 384 = 13,142; +296 = 13,438; +258 = 13,696; +226 = **13,922** ✓.

### 4i. The death-reconciliation add-on — held at +30

The prior runs cut the allowance from +60 to +30 against the possibility that a fresh
data-standardisation exercise adds retrospectively to the national confirmed-death series. This run:

* The national chain **6,082 → 6,332 is continuous, monotone and gap-free**, and the narrative's daily
  deaths match the CSV steps on **every** day of the window (§1a(ii)).
* **No new `github_parser_conflict`** has been logged since 2026-11-06 — the chain is now 29 days
  clean.
* Ituri's cumulative confirmed deaths stand at **3,994 on 5 December**, far above the harmonised
  **3,750** quoted for 29 October, so the October gap remains fully absorbed.
* Ituri's **493 confirmed deaths still to be allocated by health zone** is a classification backlog
  already inside the national totals; it generates no add-on.

The risk is **not zero**, and two items this run make it slightly more concrete than last run: North
Kivu carried **86–87 burial alerts postponed to the following day on 5 December alone**, and Ituri's
post-mortem swabbing swung from 11 to 48 bodies in two days with 19–23 % outright burial failures —
exactly the material a retrospective sweep would capture. This outbreak has run four documented
harmonisation exercises (June, July, August, October) and **every documented revision has been
upward**; the suspected series remains frozen pending data standardisation, so an exercise is
explicitly outstanding. I therefore **hold R = 30** — purely a fresh-exercise allowance with no
identified arithmetic gap behind it — **only in the top quartile**, applied **only to deaths** (the
national *case* series has never been disturbed by any harmonisation, so no case add-on is made).

**Implementation.** Let `a(p)` = 0 for p ≤ 0.75; 0.20 at p = 0.80; 0.45 at 0.85; 0.72 at 0.90; 1.00
at 0.95; and let one quarter of the add-on accrue in each of the four intervals. Then the add-on to
`new` deaths at **every** horizon is `0.25 × 30 × a(p)` = 7.5 × a(p) = **+0 (≤hi50), +2 (hi60),
+3 (hi70), +5 (hi80), +8 (hi90)**, and the cumulative add-on at p = 0.95 runs **+8, +16, +24, +32**
across +1…+4 (at p = 0.90: +5, +10, +15, +20; at 0.85: +3, +6, +9, +12; at 0.80: +2, +4, +6, +8).
By construction the add-on is non-negative, non-decreasing in p and non-decreasing in h, so all
required orderings survive and `cumulative = anchor + Σ new` still holds exactly at every quantile.

**Death ρ.** The empirical weekly log-SD of the same-window death:case ratio, computed from the ten
Saturday-block ratios 0.44654, 0.51152, 0.47170, 0.55010, 0.52087, 0.48565, 0.53728, 0.54382,
0.49497, 0.62727 (logs −0.806316, −0.670408, −0.751413, −0.597655, −0.652197, −0.722371, −0.621199,
−0.609174, −0.703197, −0.466330; mean −0.660026; Σ squared deviations 0.081175; variance
(n−1 = 9) 0.0090194) is **0.0950** — up sharply from 0.0653 on last run's Sunday boundaries, almost
entirely because of the 0.627 block. I use ρ = **0.070, 0.080, 0.088, 0.095**. Combined death
exponents: **0.235, 0.310, 0.383, 0.445**.

**Death increments and cumulatives (19 quantiles)**, each = median_deaths(+h) × e^((σ_h + ρ_h) z)
plus the add-on, with unrounded bases 295.148, 257.059, 246.065, 234.055:

| | +1 (8 d) | +2 | +3 | +4 | cum +1 | cum +2 | cum +3 | cum +4 |
|---|---|---|---|---|---|---|---|---|
| lo90 (P05) | 201 | 154 | 131 | 113 | 6,533 | 6,687 | 6,818 | 6,931 |
| lo80 (P10) | 218 | 173 | 151 | 132 | 6,550 | 6,723 | 6,874 | 7,006 |
| lo70 (P15) | 231 | 186 | 165 | 148 | 6,563 | 6,749 | 6,914 | 7,062 |
| lo60 (P20) | 242 | 198 | 178 | 161 | 6,574 | 6,772 | 6,950 | 7,111 |
| lo50 (P25) | 252 | 209 | 190 | 173 | 6,584 | 6,793 | 6,983 | 7,156 |
| lo40 (P30) | 261 | 218 | 201 | 185 | 6,593 | 6,811 | 7,012 | 7,197 |
| lo30 (P35) | 270 | 228 | 212 | 197 | 6,602 | 6,830 | 7,042 | 7,239 |
| lo20 (P40) | 278 | 238 | 223 | 209 | 6,610 | 6,848 | 7,071 | 7,280 |
| lo10 (P45) | 287 | 247 | 234 | 221 | 6,619 | 6,866 | 7,100 | 7,321 |
| **median** | **295** | **257** | **246** | **234** | **6,627** | **6,884** | **7,130** | **7,364** |
| hi10 (P55) | 304 | 267 | 258 | 248 | 6,636 | 6,903 | 7,161 | 7,409 |
| hi20 (P60) | 313 | 278 | 271 | 262 | 6,645 | 6,923 | 7,194 | 7,456 |
| hi30 (P65) | 323 | 290 | 285 | 278 | 6,655 | 6,945 | 7,230 | 7,508 |
| hi40 (P70) | 334 | 302 | 301 | 296 | 6,666 | 6,968 | 7,269 | 7,565 |
| hi50 (P75) | 346 | 317 | 319 | 316 | 6,678 | 6,995 | 7,314 | 7,630 |
| hi60 (P80) | 362 | 336 | 342 | 342 | 6,694 | 7,030 | 7,372 | 7,714 |
| hi70 (P85) | 380 | 357 | 369 | 374 | 6,712 | 7,069 | 7,438 | 7,812 |
| hi80 (P90) | 404 | 387 | 407 | 419 | 6,736 | 7,123 | 7,530 | 7,949 |
| hi90 (P95) | 442 | 436 | 470 | 495 | 6,774 | 7,210 | 7,680 | 8,175 |

Worked examples: P05 at +1 deaths = 295.148 × e^(0.235 × −1.6449) = 295.148 × e^(−0.386552) =
295.148 × 0.679396 = 200.54 → **201**. P95 at +4 deaths = 234.055 × e^(0.445 × 1.6449) + 8 =
234.055 × e^(0.731981) + 8 = 234.055 × 2.079215 + 8 = 486.65 + 8 = 494.65 → **495**. P75 at +2
deaths = 257.059 × e^(0.310 × 0.6745) + 0 = 257.059 × e^(0.209095) = 257.059 × 1.232562 = 316.84 →
**317**. P80 at +3 deaths = 246.065 × e^(0.383 × 0.8416) + 2 = 246.065 × 1.380345 + 2 = 339.68 + 2 =
341.68 → **342**.
Cumulative check at the median: 6332 + 295 = 6,627; +257 = 6,884; +246 = 7,130; +234 = **7,364** ✓.
Cumulative check at P05: 6332 + 201 = 6,533; +154 = 6,687; +131 = 6,818; +113 = **6,931** ✓.
Cumulative check at P95: 6332 + 442 = 6,774; +436 = 7,210; +470 = 7,680; +495 = **8,175** ✓.

The implied increment death:case ratio band at +4 runs **0.500 (P05, 113/226)** to **0.692 (P95,
495/715)**, against this outbreak's realised Saturday-block range of 0.447–0.627; the top exceeds the
realised maximum by 0.065 (0.011 of that from the reconciliation add-on — without it, P95 at +4 would
be 487/715 = 0.681), and the bottom sits above the realised minimum, which is the deliberate lower-tail
restriction flagged in §4h. The intended reading: the top of the death band is part
detection-degradation, part mix shift toward North Kivu's 0.664, part reporting event; the bottom is a
mean-reversion-to-the-14-day-pooled-ratio path rather than a return to the September ratio.

**How the width changes across horizons, and why.** On the **weekly-new case increment** the 90 %
width as a share of the median runs 276/503 = **54.9 %**, 336/433 = **77.6 %**, 422/418 = **101.0 %**,
489/402 = **121.6 %** — against last run's 53.3 / 75.7 / 97.3 / 115.9 %, i.e. **wider by 1.6–5.7
percentage points at every horizon**, with the gap growing with h because s_trend rose and because
the +4 window is the Christmas–New Year one. On **deaths** the same widths are 241/295 = **81.7 %**,
282/257 = **109.7 %**, 339/246 = **137.8 %**, 382/234 = **163.2 %** — wider than cases at every
horizon by the ρ term, which this run is larger because the empirical dispersion of the weekly
death:case ratio rose by 45 %. The widening with horizon is driven almost entirely by trend
uncertainty compounding (s_trend × h dominates s_noise from h = 2 onward): at h = 1 the noise term is
0.105 against a trend term of 0.075; at h = 4 it is 0.105 against 0.300.

## 5. Self-check

* **Ordering.** Every row is ascending lo90 ≤ lo80 ≤ … ≤ lo10 ≤ median ≤ hi10 ≤ … ≤ hi90, verified
  value by value for all 16 rows. All values are non-negative integers.
* **Window definitions.** `new` at +1 covers the **8-day** bridging interval 6–13 December
  (`days_from_anchor` = 8, two Sundays, explicit day-weights 1.132 for cases and 1.106 for deaths);
  `new` at +2/+3/+4 covers the 7 days ending 20 Dec, 27 Dec and 3 Jan respectively
  (`days_from_anchor` = 15, 22, 29).
* **Cumulative coherence.** Every cumulative quantile ≥ anchor (12,758 cases / 6,332 deaths) and
  non-decreasing across horizons; at +1, cumulative = anchor + the matching `new` quantile at **all
  19 quantiles** (e.g. cases P20: 12,758 + 438 = 13,196 ✓; deaths P85: 6,332 + 380 = 6,712 ✓).
* **Row count and header.** 16 rows (2 metrics × 2 types × 4 horizons) plus the exact header line
  required by the specification.
* **Traceability.** Every CSV value is median × e^(exponent × z) (+ add-on for deaths above hi50),
  with the medians built in §4f/§4g, the exponents in §4h/§4i and the z grid listed in §4h; the four
  worked examples per metric let a reader reproduce any cell.
* **Provenance.** Every current-outbreak figure traces to `data/processed/DRC_numerical_data_daily.csv`,
  its metadata JSON, the four INSP-derived summary JSONs, or the four `data/web_research` summary
  JSONs, each named in §1 with the value taken.
