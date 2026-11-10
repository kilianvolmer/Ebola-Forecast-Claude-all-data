# DRC — 2026 Bundibugyo (BDBV) outbreak: consolidated five-deliverable forecast

**forecast_date:** 2026-11-10 (UTC) · **information cutoff:** 2026-11-10T00:00:00Z
**country forecast:** DRC only (neighbours enter only through the spillover deliverable)
**anchor_date:** 2026-11-07 · **anchor cases:** 10,920 · **anchor deaths:** 5,323
**current_week_ending (late reporting):** 2026-11-08
**horizons +1..+4:** 2026-11-15 / 2026-11-22 / 2026-11-29 / 2026-12-06
**days_from_anchor:** 8 / 15 / 22 / 29

| Deliverable | Path | Rows |
|---|---|---|
| Numbers | `forecasts/all/numbers/2026-11-10.csv` | 16 |
| Turning points | `forecasts/all/turning_points/2026-11-10.csv` | 40 |
| Spillover | `forecasts/all/spread/2026-11-10.csv` | 80 |
| Underreporting | `forecasts/all/underreporting/2026-11-10.csv` | 6 |
| Late reporting | `forecasts/all/future_underreporting/2026-11-10.csv` | 18 |

All arithmetic below was done by hand; no code was executed.

---

## 1. Sources actually read in this repository

| File | What I took from it |
|---|---|
| `data/processed/DRC_numerical_data_daily.csv` | The reference national series, now extending to **2026-11-07** (`DRC,2026-11-07,10920,5323,2940,,,1010,`). New rows 11-01, 11-03…11-07; **no row for 2026-11-02**. Daily history back to 2026-05-14 and the `national_suspected_cases_in_isolation` column (961 on 11-01; 1,056 / 1,026 / 1,020 / 1,016 / 1,010 on 11-03…11-07). |
| `data/processed/DRC_numerical_data_daily_metadata.json` | Provenance of the anchor row: the GitHub mirror stops at **2026-11-06 (10,878 / 5,302)** and the 11-07 row comes from the **INSP fallback, SitRep N°177 of 07-11-2026** (10,920 confirmed cases, 5,323 confirmed deaths, 2,940 recovered, 1,010 suspected in isolation). Also: the 11-06 GitHub/parser conflict (cases 10,878 vs 10,879, recovered 2,919 vs 2,935; GitHub retained) and the **2026-10-30 conflict resolved in favour of GitHub's 5,058 deaths over the parser's 5,372** — i.e. the +314 Ituri harmonisation is still *not* in the reference series. |
| `data/spread-summaries/spread_summary.json` | Per-location `first_case_date` / `last_confirmed_case_date` / `status`. DRC national last confirmed **2026-11-07**. Active at the anchor: Ituri (Bunia, Rwampara, Nizi, Lita, Mangala, Mambasa, Mandima 11-07; Mongbwalu, Rimba 11-06; Nyankunde 11-05; **Mahagi 11-04**), North Kivu (Beni, Butembo 11-07; Katwa, Oicha, Kyondo, Mutwanga 11-06; Masereka 11-05), Haut-Uele (Wamba 11-07, Isiro 11-06), Tshopo (province 11-05; Makiso-Kisangani 10-29, Tshopo HZ 10-26, Bafwasende 10-20), **Nord-Ubangi/Yakoma 11-06** (Wapinda still 10-19). Bas-Uele: Dakwa 10-08, silent. Aru 10-25, Komanda 10-25, Tchomia 10-29. Outside DRC: Uganda `ended` 2026-06-21; Kenya last confirmed 10-19; Nigeria single imported case 10-20; Switzerland medevac 10-26. **No location anywhere has a `first_case_date` after 2026-10-26** — no brand-new health zone entered the record this week. |
| `data/context-summaries/context_summary.json` | Dated entries for 1–6 November: **Bas-Uele "dry strike"** of nursing providers across the whole province (1 Nov), with the 4 Nov functionality evaluation finding only **188 of 515 agents present (36.5%)** in the 13 general referral hospitals and 84 of 192 (43.8%) in eight reference health centres (Aketi 20.0%, Poko 27.1%, Titule 27.6%), point-of-entry reporting completeness 45% (1 Nov) → 59% (3 Nov) → 50% (5 Nov), **three post-mortem swabs and no complete safe burial on 3 Nov**; **Tshopo strike continuing 1–5 Nov** with contact follow-up 66.6% / 65.3% / 76.1% / **46.1%** (lowest nationally every day), **seven bodies not swabbed on 3 Nov**, one burial and one swab on 5 Nov, **young people invading the Meteo treatment centre on 4 Nov to seize a body** and attempting the same at Bafwasende on 5 Nov where a community relay's house was burned; **Haut-Uele providers' strike** halting the Magambe point of control 1–5 Nov, a **threat of strike on the province's treatment centres (3 Nov)**, only 9 of 12 points of control reporting, **620 travellers (3.9%) refusing screening, 36% at Bangwene** (5 Nov); **no ring could be opened at Isiro** on 4 and 5 Nov for community resistance (four opened at Pawa); **gunfire by unidentified men preventing all health control at the Iga Barriere point of control, Nizi (Ituri), 1 Nov**; **ADF attack in Baswagha-Madiwe (Beni territory) during the night of 5–6 November causing the flight of patients under observation, among them high-risk Ebola contacts**; Mambasa keeping supplies at the health-zone office for security; Biena/Mambowa referral hospital with its **emergency department closed and 18 agents in quarantine** (5 Nov); vaccine rumours nearly halting routine immunisation at CS Gombe (Boma Mangbetu); travellers refusing handwashing in North Kivu (2.9%) and Tshopo (2.0%) against **97% of 255,806 travellers screened nationally (1 Nov)**; the **29 October Ituri harmonisation** entry unchanged (Ituri deaths 3,436 → 3,750, national total "5,372", Africa CDC CFR 51.6% on 1 Nov). |
| `data/npi-summaries/npi_summary.json` | **Bafwasende response activities still suspended on 5 and 6 November** (since 24 October, after an ETC building was burned), with the health zone's contact-follow-up data unavailable; safe-burial and IPC teams in North Kivu requiring security escorts for every burial and decontamination 31 Oct–5 Nov (Bundji cemetery, Butuhe, Vighole, Manziko), with the threat against the providers of the Butembo-axis points of control persisting; the Biena emergency-department closure; the ADF attack of 5–6 November. |
| `data/pharma-summaries/pharma_summary.json` | Population-level response facts only. **Nord-Ubangi: 500 Ervebo doses received 5 Nov for compassionate vaccination of frontline and second-line providers, planned 9–14 November across the 8 targeted health zones**, with vaccine quantities still insufficient; **3,000 Ervebo doses received at the Isiro EPI antenna**, with fuel lacking for the ultra-cold-chain generator; medicines and case-management inputs delivered to the CTE of Isiro (5 Nov) and to the CTE Meteo and the Kongakonga isolation site in Tshopo (3–5 Nov); routine-immunisation vaccines and inputs delivered to Ituri's health zones (4 Nov); **medicines and IPC inputs lacking at Mandima and Mambasa** (5 Nov), the two largest Ituri foci; **a medical evacuation by private jet from Bunia to the United Kingdom of a confirmed frontline provider coming from Butembo (5 Nov)**. WHO (1 Nov) reports **8,497 people vaccinated across 15 health zones in five provinces under research protocols as of 19 October**, Bas-Uele 1,972 of 13,202 targeted (14.9%) with 500 further doses received 31 Oct, Beni 1,191 of 7,105 frontline workers (16.8%) with 2,600 doses received. No clinical, dosing, laboratory or protocol content was taken from this file. |
| `data/web_research/{effectiveness,flexible,other_findings,acceptance}_summary.json` | **Not refreshed this week**: the newest `date_accessed` / `end_date` anywhere in `data/web_research/` is **2026-11-03**. The quantitative external anchors therefore carry over unchanged and are now 1–3 weeks stale: the **25 October phylodynamic update** (R 0.86, 0.73–0.99 for 15 Jun–27 Sep; ≈0.7 on the log-linear fit to the seven genome-contributing Ituri zones for the weeks ending 13 Sep–11 Oct; Nord-Kivu rising to mid-September and again in the week ending 4 October); the **epiforecasts BVDOutbreakSize release of 2026-10-23** (data cut-off 10-20: cumulative infections 14,896–32,793 at 90% CrI ≈ 1.5–3.4× confirmed, latest growth 0.001–0.011/day at 30%, latest R 1.01–1.15 at 30%, CFR 0.46–0.52 at 30%, every provincial R 90% interval straddling 1); the **second IHR EC** readiness self-assessments (CAR 38%, RoC 50%, Tanzania 53%, Angola 64%, South Sudan 65%, Zambia 70%, Rwanda 94%, no Burundi score) and its **true epidemic size 3–4× surveillance**; WHO's stochastic SEIRD 12-week importation probabilities (Uganda 94.2%, South Sudan 69.3%, Rwanda 8.6%, Burundi 2.0%); **~80% of new cases arising outside monitored contact chains** against Africa CDC's ≥95% benchmark; the three-way community-death divergence (Africa CDC ≥60%, "at least half", WHO Otim ~one third); the **Kasindi cluster (29 confirmed, 16 deaths, two confirmed positives escaped and lost to follow-up)**, the **Kasindi–Bwera joint coordination centre of 29 October** and the closure of the Ugandan border to Congolese travellers; the IFRC DREF for Republic of the Congo in **Likouala** (MDRCG031, 27 Oct); the repo note flagging **Gbadolite and Yakoma on National Road 24 near the CAR border** and Ango (Bas-Uele) towards Zemio; **CAR tightening border controls (30 Oct)**; the IOM DTM South Sudan round (96%/97% of DRC-route traffic to and from Dungu). |
| `data/processed/uganda/numerical_data_uganda_numerical_values.csv` | Uganda's May–July 2026 cohort, unchanged since 2026-07-28: **20 cumulative confirmed, 15 imported, 5 local, 2 deaths, 18 recoveries, 831 contacts listed, 5,465 travellers screened**. The importation precedent used in §6. |
| `data/processed/README_bdbv2026_mobility_data.md` | Cross-border point-of-entry passenger volumes into Uganda (static, Imperial MRC GIDA report of 18 May 2026): **Kamango/Busunga 1,308/day, Mutwanga/Mpondwe 1,047, Mahagi/Goli 593, Aru/Vurra 566, Ariwara/Odramacaku 448, Boga/Ntoroko 264, Binza/Busanza 131**. Caveats relied on unchanged: this is the only border with volume data; unweighted means over an undated set of 1–4 sitreps; IDP matrices end 2025-12-22; Flowminder short-trip cohorts end 2026-06-08, the only 2026-concurrent layer. |
| `reasoning/2026-11-03_all-forecast.md`, `forecasts/all/*/2026-11-03.csv` | My own prior for this task, scored in §3. |

---

## 2. Shared frame (derived once, reused in all five CSVs)

* `forecast_date` = **2026-11-10** (pipeline runtime contract; a Tuesday).
* `anchor_date` = **2026-11-07**, the latest date on or before the cutoff on which the series reports either cumulative metric. Both appear on that row: **cases 10,920**, **deaths 5,323**, matching the contract and the metadata's INSP SitRep N°177 fallback. 2026-11-07 is a **Saturday**, as the last three anchors have been, so the weekly series stays Saturday-aligned.
* Horizons = the first four Sundays strictly after 2026-11-10: **2026-11-15, 2026-11-22, 2026-11-29, 2026-12-06**; `days_from_anchor` = **8, 15, 22, 29**. `+1` is an **8-day bridge** (08–15 Nov inclusive); `+2..+4` are clean 7-day windows.
* `current_week_ending` = the latest Sunday on or before 2026-11-10 = **2026-11-08**, one day after the anchor; its `horizon_week_ending` values are 11-15, 11-22, 11-29, 12-06 — identical to `horizon_date`.
* Neighbour set = DRC's nine land neighbours: **Angola, Burundi, Central African Republic, Republic of the Congo, Rwanda, South Sudan, Tanzania, Uganda, Zambia**. Kenya, Nigeria, Switzerland and the United Kingdom (this week's Bunia→UK medevac) share no land border with DRC and are excluded; they are used only as evidence about corridors, screening and post-importation dynamics.
* Intervals everywhere: median plus the central 10%…90% intervals; `loX`/`hiX` = the (50−X/2)th/(50+X/2)th percentiles. Normal z-values used throughout: ±1.645, 1.282, 1.036, 0.842, 0.674, 0.524, 0.385, 0.253, 0.126.

### 2.1 Reported weekly series (Saturday-aligned to the anchor)

Cumulative confirmed cases on consecutive Saturdays: 09-05 6,604 · 09-12 7,200 · 09-19 7,672 · 09-26 8,067 · 10-03 8,544 · 10-10 8,978 · 10-17 9,455 · 10-24 9,964 · 10-31 10,467 · **11-07 10,920**.

**New confirmed cases per Saturday-week:** 596, 472, 395, 477, 434, 477, 509, 503, **453**.

Cumulative confirmed deaths on the same Saturdays: 3,175 · 3,475 · 3,699 · 3,901 · 4,114 · 4,336 · 4,561 · 4,841 · 5,103 · **5,323**.

**New confirmed deaths per Saturday-week:** 300, 224, 202, 213, 222, 225, 280, 262, **220**.

Daily increments inside the anchor week: 11-01→11-03 **+136 cases / +72 deaths over two days** (no 11-02 row), then +73/+32, +62/+37, +75/+35, **+42/+21** on 11-07. Total 453 / 220. The 11-07 pair is the lowest daily increment of the week, but single days of 40–53 cases occur regularly (10-17 +40, 10-27 +52, 10-31 +53), so I treat it as ordinary day-of-report noise rather than a diagnosed truncation.

**Growth read — cases.** Log-linear fits to new weekly cases, x = 0…n−1:
* six weeks (10-03…11-07; 477, 434, 477, 509, 503, 453), Σ(x−x̄)² = 17.5, Σ(x−x̄)·ln y = **+0.124723** → slope **+0.00713/week** (ratio 1.00715);
* four weeks (10-17…11-07; 477, 509, 503, 453), Σ(x−x̄)² = 5, Σ(x−x̄)·ln y = **−0.083365** → slope **−0.01667/week** (ratio 0.98347);
* eight weeks (09-19…11-07), Σ(x−x̄)² = 42, Σ = **+0.605088** → slope **+0.01441/week** (inflated by the late-September trough of 395);
* last two weeks 503 → 453, ratio **0.9006**.

The honest statement: **the epidemic has been on a plateau of ~450–510 reported confirmed cases a week since late September, and the most recent week is the lowest of the last five.** The six-week fit says +0.7%/week, the four-week fit −1.7%/week; the central read is a flat series with a shallow downward tilt of roughly **−0.6%/week**. With a BDBV generation interval of ~14 days that is an Rt proxy of e^(2×(−0.006)) ≈ **0.99**; doubling/halving time exceeds 40 weeks on either fit, while the last two weeks alone would imply a halving time of ln0.5/ln0.90 ≈ 6.6 weeks. External corroboration is stale but still split: epiforecasts (data to 10-20) put the latest R at 1.01–1.15 (30% CrI); the 25-October phylodynamic update put Ituri at 0.86 (0.73–0.99) and ≈0.7 on the seven-zone case fit. **Ituri declining, North Kivu holding up, netting to flat-to-slightly-down** remains the reading that reconciles all three with the national series.

**Growth read — deaths.** Six weeks (10-03…11-07; 213, 222, 225, 280, 262, 220): Σ(x−x̄)·ln y = **+0.438687** → slope **+0.02507/week**. Four weeks (225, 280, 262, 220): Σ = **−0.066930** → slope **−0.01339/week**. Eight weeks (09-19…11-07): Σ = **+1.004088** → slope **+0.02391/week**. Last week is **−16%** on the week before. Deaths are noisier than cases and the same flat-with-a-recent-drop description applies, with a larger spike/trough amplitude.

**Residual scatter.** Cases six-week fit: intercept 6.145017, residuals +0.022499, −0.079099, +0.008245, +0.066050, +0.047065, −0.064760 → SSR = 0.017603, σ̂ = √(0.017603/4) = **0.0663** (last week 0.0611). Deaths six-week fit: intercept 5.400135, residuals −0.038843, −0.022526, −0.034171, +0.159451, +0.067938, −0.131847 → SSR = 0.050609, σ̂ = **0.1125** (last week 0.0600). The death series has become markedly noisier. I therefore **raise** one-week observation noise from last week's values to **σ_obs = 0.090 (cases, from 0.085)** and **0.115 (deaths, from 0.095)**, the latter now matching its fitted residual.

**Reported death:case ratio, by Saturday-week:** 213/477 = 0.4465, 222/434 = 0.5115, 225/477 = 0.4717, 280/509 = 0.5501, 262/503 = 0.5209, **220/453 = 0.4857**. Last two pooled 482/956 = **0.5042**; last three 762/1,465 = **0.5201**; last six 1,422/2,853 = **0.4984**. Log-sd of the six weekly ratios = √(0.028072/5) = **0.0749**. Last week's forward ratio (0.518) overshot; the series shows **no trend**, only mean reversion around ≈0.50.

### 2.2 Reporting artifacts carried into the forecast

1. **No 2026-11-02 row.** The 11-01→11-03 step of +136 cases / +72 deaths spans two days. This affects only the within-week daily read, not the Saturday-week totals used for every fit above.
2. **The +314 Ituri harmonisation is still unapplied.** The 29 October exercise (97% of Ituri's health zones; provincial deaths 3,436 → 3,750; "national cumulative death total 5,372") remains in `context_summary.json` and in Africa CDC's 1 November brief, but the metadata shows the pipeline again preferring GitHub's 5,058 over the parser's 5,372 for 10-30, and the series then ran organically 5,103 (10-31) → 5,323 (11-07). **Nine days have passed without re-application.** Africa CDC's published basis is therefore now ~314 above the reference series at the anchor (5,323 + 314 = 5,637 vs 5,323). Recorded as the required disagreement with the series: I keep the series as reference and price the revision as a discrete scenario, but at **lower probability than last week** — cumulative 0.06 / 0.11 / 0.15 / 0.18 at +1…+4 (incremental 0.06, 0.05, 0.04, 0.03), down from 0.12 / 0.20 / 0.26 / 0.30, because each null week lowers the hazard that the block lands inside a four-week window.
3. **Surveillance degradation in three provinces.** Bafwasende's response has been suspended since 24 October with contact-follow-up data explicitly unavailable; Bas-Uele's point-of-entry reporting ran 45–59% complete and its hospitals at 36.5% staffing; Haut-Uele reported 9 of 12 points of control. These provinces are small contributors to the national confirmed count (Bas-Uele silent since 10-08, Tshopo's zones last confirmed 10-20…11-05), so they cannot by themselves explain the −50 case fall, but they widen its interpretation: part of the dip may be reporting rather than transmission, which is priced as upside in the scenario grid and as a larger `unreported_this_week` in §8.

---

## 3. Scoring my previous forecast (`2026-11-03`, anchor 2026-10-31: 10,467 cases / 5,103 deaths)

The prior's `+1` horizon was **2026-11-08**, for which the series has no row (it ends 11-07). I score against 11-07 plus a one-day extrapolation at the realised early-November rate (≈65 cases/day, ≈31 deaths/day).

| Quantity | Prior median (90% interval) | Observed | Where it landed |
|---|---|---|---|
| New cases, +1 (8-day window 11-01…11-08) | 579 (477–736) | **453** over seven days; ≈**518** over eight at ≈65/day | ln(518/579) = −0.1114; /σ_down 0.1170 → z ≈ −0.95 → ≈**17th percentile** |
| Cumulative cases, +1 | 11,046 (10,944–11,203) | 10,920 at 11-07; ≈10,985 extrapolated | ≈17th percentile |
| New deaths, +1 (8 days) | 311 (242–628) | **220** over seven days; ≈**251** over eight at ≈31/day | below the organic median; on the mixture CDF ≈**8th percentile** |
| Cumulative deaths, +1 | 5,414 (5,345–5,731) | 5,323 at 11-07; ≈5,354 extrapolated | ≈8th percentile |
| Deaths **+314 revision**, cumulative P = 0.12 at +1 | — | Not applied; the series ran organically and the metadata again retained GitHub's 5,058 for 10-30 | the 88% branch realised |
| ANY_NEIGHBOUR imported_case, +1 (0.215) | — | No land neighbour reported a confirmed case by 11-07; the only new export was a **medevac to the United Kingdom (5 Nov)**, not a neighbour | not contradicted |
| Cases underreporting median 0.325 | — | No new quantitative ascertainment estimate (web research not refreshed); qualitative evidence worsened (two provinces' care provision paralysed) | nudged down |
| Late reporting cases U = 0.358 | — | Suspect pool deepened from ≈14.1 to ≈15.7 days of confirmations | nudged up |

**Read.** Both metrics came in **low**: cases at roughly the 17th percentile and deaths at roughly the 8th. That is the first clear miss on the low side after two weeks of near-median case calls, and it is driven by one structural error — **the baseline was carried too high**. Last week's b = 502 sat on a three-week flat stretch (477, 509, 503); the realised week was 453. The deaths miss is larger still, because the prior compounded a high baseline (264/week) with a forward death:case ratio of 0.518 when the realised ratio was 0.4857.

**Changes made this week as a result.**
1. **Baseline cut and shrunk toward the latest week**: cases **b = 466** (0.5 × last week 453 + 0.3 × two-week mean 478 + 0.2 × four-week mean 485.5 = 467.0 → 466), deaths **d = 233** (0.40 × 220 + 0.35 × 241 + 0.25 × 246.75 = 234.0, rounded down given the deaths series' larger noise).
2. **Scenario grid re-centred below 1**: mean r = 0.9942, median r = 0.9922 (last week 1.0105 / 1.0083), reflecting the negative four-week slope and the two-week fall, while keeping real upside weight for the strike/security deterioration.
3. **Forward death:case ratio cut from 0.518–0.510 to a flat 0.501**, between the two-week pooled 0.5042 and the six-week pooled 0.4984, because the ratio shows mean reversion and no trend.
4. **Observation noise raised, not cut**: cases 0.085 → **0.090**, deaths 0.095 → **0.115**, following the rise of both fitted residual sds (0.0663 and 0.1125) and the active reporting disruption in three provinces.
5. **Revision probability cut** from 0.12/0.20/0.26/0.30 to **0.06/0.11/0.15/0.18** after nine null days (§2.2).
6. **Turning-point bands re-signed.** Last week the current regime was read as a shallow *rise*, so `continued_trend` sat above the plateau band. This week it is a plateau with a shallow *downward* tilt, so `continued_trend` sits just below it and `reacceleration` becomes the "the reported count bounces back above 453" branch — which is why `reacceleration` is now much larger (cases 0.34–0.38, deaths 0.43–0.48) and `peak_decline` much smaller at +1.
7. **Underreporting** nudged down on both metrics (cases 0.325 → 0.320, deaths 0.525 → 0.520) on the Bas-Uele/Tshopo care-and-swabbing paralysis, with no offsetting new quantitative estimate.
8. **Late reporting** raised on both (cases 0.358 → 0.372 on the deeper suspect pool, deaths 0.515 → 0.525 on the continuing post-mortem-swab failures and the still-unpublished +314 block).
9. **Spillover** raised for Uganda (0.118 → 0.124), CAR (0.052 → 0.056), South Sudan (0.046 → 0.049) and RoC (0.018 → 0.019); the rest unchanged. Reasons in §6.2.

---

## 4. Deliverable 3.1 — Numbers

### 4.1 One joint distribution

Every number comes from a single generative structure, which also generates the turning-point probabilities:

> weekly new reported confirmed cases at a point m weeks ahead of the baseline midpoint = **b · r^m · exp(ε)**, with b = 466, r a scenario-level weekly ratio drawn from a seven-point grid, and ε reporting noise. Deaths = the same r-grid combined with a forward death:case ratio, **plus a discrete +314 revision event**.

**Handling the 8-day bridge.** b is the weekly rate centred on the week ending 2026-11-07, midpoint 3 days before the anchor = −0.4286 weeks. The `+1` window covers days 1–8 after the anchor (midpoint day 4.5 = +0.6429 weeks); `+2…+4` cover days 9–15, 16–22, 23–29 (midpoints 1.7143, 2.7143, 3.7143 weeks). So **m = 1.0715, 2.1429, 3.1429, 4.1429**, and `+1` additionally carries the **8/7 = 1.142857** day-count factor.

**Scenario grid for r:**

| Scenario | r | weight | ln r | interpretation |
|---|---|---|---|---|
| A | 0.84 | 0.06 | −0.174353 | the two-week fall generalises and accelerates |
| B | 0.90 | 0.14 | −0.105361 | clear national decline (the Ituri R ≈ 0.7–0.86 read becomes national) |
| C | 0.96 | 0.22 | −0.040822 | mild decline continues |
| D | 1.00 | 0.25 | 0 | the plateau persists at the new, slightly lower level |
| E | 1.05 | 0.18 | +0.048790 | the dip was reporting noise; the plateau resumes with a mild rise |
| F | 1.11 | 0.10 | +0.104360 | the strike/security disruption bites and suppressed reporting flushes back |
| G | 1.20 | 0.05 | +0.182322 | a new provincial focus or a large backlog release |

Weighted mean ln r = −0.01046118 − 0.01475054 − 0.00898084 + 0 + 0.00878220 + 0.01043600 + 0.00911610 = **−0.005858** (mean r = 0.99416).
Variance = Σ w(ln r − μ)² = 0.00170340 + 0.00138614 + 0.00026884 + 0.00000858 + 0.00053748 + 0.00121480 + 0.00177060 = **0.00688984** → **sd(ln r) = 0.0830**.
Cumulative weights A 0.06, B 0.20, C 0.42, D 0.67, E 0.85, F 0.95, G 1.00; interpolating at scenario midpoints (C 0.31, D 0.545) gives **median ln r = −0.007817, median r = 0.99221**.

**Why this grid.** Downward mass rests on: the negative four-week slope (−1.67%/week) and the −10% last week; the 25-October phylodynamic R of 0.86 (0.73–0.99) for the established-response period and ≈0.7 on the Ituri seven-zone case fit; Bas-Uele silent since 9 October and Nord-Ubangi/Wapinda since 19 October; vaccination widening (Nord-Ubangi's first 500 doses for 8 health zones from 9 November, 3,000 doses at the Isiro antenna, 8,497 vaccinated nationally under research protocols to 19 October); medicines and case-management inputs delivered to the Isiro and Meteo treatment centres and the Kongakonga isolation site; 97% of 255,806 travellers screened nationally. Upward mass rests on: **two provinces whose care provision is paralysed by strikes** (Bas-Uele "dry strike", 36.5% of referral-hospital staff present; Tshopo's strike into its tenth day with services and vaccination sessions cancelled) and a **third now threatened** (Haut-Uele, a strike threat on its treatment centres from 3 November); **Bafwasende's response suspended for a third week**; **attempts to seize bodies from a treatment centre (Kabondo 4 Nov) and at Bafwasende (5 Nov)**; **an ADF attack scattering high-risk contacts from an observation centre in Beni territory on 5–6 November**; **gunfire closing the Iga Barriere control point in Nizi, inside the Ituri epicentre**; **no ring openable at Isiro for two days**; medicines and IPC inputs lacking at Mandima and Mambasa, the two largest Ituri foci; epiforecasts' latest R of 1.01–1.15 (30% CrI) with every provincial interval straddling 1; and the mechanical point that if part of last week's −50 was reporting loss in the strike-hit provinces, the reported count rebounds when they catch up. The grid is deliberately only mildly skewed down (mean r 0.994): one low week after four flat ones is weak evidence.

**Intervention effects inside the window — assessed, not assumed.** Vaccination continues to widen rather than deepen: Bas-Uele 1,972 of 13,202 targeted (14.9%), Beni 1,191 of 7,105 frontline workers (16.8%), 8,497 nationally across 15 health zones in five provinces to 19 October, and Nord-Ubangi's first 500 doses arriving 5 November for a 9–14 November round in 8 health zones — but the Isiro antenna cannot run its ultra-cold chain for want of generator fuel. My judgement is unchanged: **no pharmaceutical effect can bend national incidence inside 29 days**, though a widening frontline programme plausibly trims nosocomial amplification late in the window — one reason C and D carry the most weight rather than A and B. Non-pharmaceutical effects inside the window are **net negative** and, this week, more clearly so than last: three provinces with industrial action touching case management, a suspended health zone, armed interference with contact observation and with a control point in the epicentre. Positives (supply deliveries, routine-immunisation inputs to Ituri, the Bolebole dialogue of 5 November, 97% screening coverage) are real but small. I therefore model no step change, only the shallow drift already in the data, with the disruption expressed as weight on E/F/G.

### 4.2 Case medians and spread

Medians: `new` = b · (8/7 at +1) · r^m with ln r = −0.007817:
+1: 466 × 1.142857 × e^(1.0715×−0.007817) = 532.571 × 0.991659 = **528.13 → 528**
+2: 466 × e^(−0.016751) = 466 × 0.983388 = **458.26 → 458**
+3: 466 × e^(−0.024567) = 466 × 0.975732 = **454.69 → 455**
+4: 466 × e^(−0.032384) = 466 × 0.968135 = **451.15 → 451**

On a 7-day-equivalent basis the median path is **462 → 458 → 455 → 451**: essentially flat, a touch above the current week's 453 at +1 (because b = 466 > 453) and slightly below it thereafter.

Log-sd of a single window: s_k = √(m_k²·0.00688984 + σ_obs² + σ_b²) with σ_obs = 0.090 and baseline uncertainty σ_b = 0.042 (the two fixed terms sum to 0.009864):
s₁ = √(0.00791041 + 0.009864) = **0.13332**; s₂ = √(0.03163793 + 0.009864) = **0.20372**; s₃ = √(0.06805725 + 0.009864) = **0.27914**; s₄ = √(0.11825511 + 0.009864) = **0.35794**.
Right skew as a two-piece lognormal: σ_down = 0.92·s_k, σ_up = 1.15·s_k (an outbreak that resumes growth can do so faster than it can shrink).

Worked example (cases, +1): σ_d = 0.122655, σ_u = 0.153319. lo90 = 528.13·e^(−1.645×0.122655) = 528.13 × 0.817292 = 431.6 → **432**; hi90 = 528.13·e^(1.645×0.153319) = 528.13 × 1.286873 = 679.6 → **680**. The same two lines with s₂, s₃, s₄ produce the +2…+4 rows.

**Interval width across horizons.** The 90% width goes 432–680 (ratio 1.57), 337–674 (2.00), 298–771 (2.59), 262–888 (3.39). It widens because scenario uncertainty in r compounds as m² in the variance (m·sd(ln r) in the sd) while the reporting-noise term stays fixed at one window's worth: at +1 noise contributes 0.0993 of the 0.1333 total sd, and by +4 trend uncertainty contributes 0.3438 of 0.3579.

### 4.3 Cumulative cases

Cumulative = 10,920 + Σ of window counts along each path. Quantiles do not add, so I evaluated the **path sum** scenario by scenario, S_k(r) = 532.571·r^1.0715 + 466·(r^2.1429 + … + r^m_k):

| r | window 1 | window 2 | window 3 | window 4 | S₂ | S₃ | S₄ |
|---|---|---|---|---|---|---|---|
| 0.84 | 441.82 | 320.72 | 269.39 | 226.28 | 762.54 | 1,031.93 | 1,258.21 |
| 0.90 | 475.72 | 371.82 | 334.64 | 301.15 | 847.54 | 1,182.18 | 1,483.33 |
| 0.96 | 509.78 | 426.97 | 409.89 | 393.49 | 936.75 | 1,346.64 | 1,740.13 |
| 1.00 | 532.57 | 466.00 | 466.00 | 466.00 | 998.57 | 1,464.57 | 1,930.57 |
| 1.05 | 561.15 | 517.36 | 543.22 | 570.39 | 1,078.51 | 1,621.73 | 2,192.12 |
| 1.11 | 595.59 | 582.79 | 646.91 | 718.06 | 1,178.38 | 1,825.29 | 2,543.35 |
| 1.20 | 647.47 | 688.75 | 826.48 | 991.80 | 1,336.22 | 2,162.70 | 3,154.50 |

Scenario cumulative-weight midpoints A 0.03, B 0.13, C 0.31, D 0.545, E 0.76, F 0.90, G 0.975 → z = −1.881, −1.126, −0.496, +0.113, +0.706, +1.282, +1.960. Interpolating ln S at z = 0 gives S₂ = 986.8, S₃ = 1,441.4, S₄ = 1,893.7, each within 1.5 of the sum of the window medians (986.39 / 1,441.08 / 1,892.23), as it should be for a near-symmetric r distribution; I use the exact sums of the window medians.

Scenario log-deviations at z = ±1.645 (interpolated A–B and F–G) and the noise inflation, with σ_sum = √((σ_obs/√k)² + σ_b²):

| k | scenario dev (−1.645 / +1.645) | sd_scen | σ_sum | total sd | inflation |
|---|---|---|---|---|---|
| 2 | −0.224392 / +0.245156 | 0.142720 | 0.076250 | 0.161812 | **1.13378** |
| 3 | −0.291559 / +0.327127 | 0.188051 | 0.066813 | 0.199567 | **1.06124** |
| 4 | −0.356588 / +0.410968 | 0.233300 | 0.061555 | 0.241284 | **1.03422** |

Example (+2): σ_down = 0.224392 × 1.13378/1.645 = 0.154655, σ_up = 0.245156 × 1.13378/1.645 = 0.168968 → lo90 = 986.39 × e^(−0.254408) = 764.8 → cumulative 10,920 + 765 = **11,685**; hi90 = 986.39 × e^(+0.277952) = 1,302.5 → **12,222**.

At **+1 the cumulative quantiles are exactly anchor + the new quantiles** (one window in the sum): 10,920 + 432 = 11,352 … 10,920 + 680 = 11,600. Cumulative quantiles are ≥ the anchor everywhere and non-decreasing across horizons at every quantile level (lo90: 11,352 ≤ 11,685 ≤ 11,978 ≤ 12,228; median: 11,448 ≤ 11,906 ≤ 12,361 ≤ 12,812; hi90: 11,600 ≤ 12,222 ≤ 12,959 ≤ 13,814).

### 4.4 Deaths

**Organic medians** are the average of two reads:
* *From the deaths series itself:* base d = 233 (last week 220; two-week mean 241; four-week mean 246.75), times r^m with the 8/7 factor at +1 → 264.07 / 229.13 / 227.35 / 225.58.
* *From cases × forward ratio:* 528.13 / 458.26 / 454.69 / 451.15 × **0.501** (flat) → 264.59 / 229.59 / 227.80 / 226.03.

Averages: **264.33, 229.36, 227.58, 225.81** (7-day-equivalent at +1: 231.3). The flat 0.501 sits between the two-week pooled 0.5042 and the six-week pooled 0.4984; the ratio has shown mean reversion, not drift, across six weeks (0.4465 … 0.5501 … 0.4857), so no trend is imposed and the variation is carried by the ratio uncertainty term instead.

Deaths carry one extra uncertainty term — the death:case ratio (log-sd **0.075, 0.085, 0.095, 0.105** at +1…+4, against a realised weekly log-sd of 0.0749) — plus σ_obs = 0.115 and σ_b = 0.046:
s₁ = √(0.00791041 + 0.00859625 + 0.00275625) = **0.16993**; s₂ = **0.23282**; s₃ = **0.30401**; s₄ = **0.38029**, same two-piece skew (0.92 / 1.15).

**The revision mixture.** On top of the organic lognormal, window-k reported new deaths receive **+314** with incremental probabilities **0.06, 0.05, 0.04, 0.03**, and the cumulative count receives +314 with cumulative probability **0.06, 0.11, 0.15, 0.18** (§2.2). Quantiles are read off the mixture CDF F(x) = (1−p)·F_org(x) + p·F_org(x−314).

Worked example (deaths new, +1): organic median 264.33, σ_d = 0.156337, σ_u = 0.195421, p = 0.06.
* lo90: solve 0.94·F_org(x) = 0.05 → F_org = 0.053191 → z = −1.6152 → x = 264.33·e^(−0.252471) = 205.4 → **205**.
* median: 0.94·F_org(x) = 0.50 → F_org = 0.531915 → z = +0.0801 → x = 264.33·e^(0.015649) = 268.5 → **269** (above the organic 264, because a 6% chance of a +314 step lifts the reported median).
* hi80: F_org = 0.90/0.94 = 0.957447 → z = 1.72185 → x = 264.33·e^(0.336467) = 370.1 → **370** (still organic, since 0.90 < 0.94).
* hi90: 0.94 + 0.06·F_org(x−314) = 0.95 → F_org(x−314) ≈ 0.1686 → x − 314 = 264.33·e^(−0.150053) = 227.5 → **542**.

That is why the deaths rows show an ordinary lower half and a single sharp step at hi90: the distribution is genuinely bimodal, and with p cut to 0.06 only the top 6% is the revision branch (last week, at p = 0.12, the step appeared already at hi80). The same construction gives +2 (p = 0.05, hi90 ≈ 478), +3 (p = 0.04, hi90 ≈ 482) and +4 (p = 0.03, hi90 ≈ 510), each solved numerically on the mixture CDF.

**Cumulative deaths** use the same path-sum machinery on the organic death sums (medians S₂ = 493.69, S₃ = 721.27, S₄ = 947.08 — the sums of the window medians), with total sds built from the case scenario sd, a ratio term for the sum (0.078 / 0.085 / 0.092) and the pooled reporting term σ_sum = √((0.115/√k)² + 0.046²):

| k | sd_scen (cases) | ratio term | σ_sum | total sd | σ_down / σ_up |
|---|---|---|---|---|---|
| 2 | 0.142720 | 0.078 | 0.093429 | 0.187569 | 0.179280 / 0.195861 |
| 3 | 0.188051 | 0.085 | 0.080771 | 0.221612 | 0.208869 / 0.234355 |
| 4 | 0.233300 | 0.092 | 0.073634 | 0.261372 | 0.242841 / 0.279877 |

(The down/up split reuses the asymmetry ratio of the corresponding cumulative-case rows: 0.9558/1.0442, 0.9425/1.0575, 0.9291/1.0708.) These are then mixed with the **cumulative** revision probability (0.11, 0.15, 0.18). Worked example (+2 median): solve 0.89·F_org(s) + 0.11·F_org(s−314) = 0.50; at s = 509, ln(509/493.69) = 0.030534, z = +0.1559, Φ = 0.56194, and F_org(195) ≈ 0.0018, giving 0.89 × 0.56194 + 0.11 × 0.0018 ≈ 0.500 → **5,323 + 509 = 5,832**. Worked example (+2 hi90): at s = 828, F_org(828) = 0.99569 and F_org(514) = 0.5776 → 0.886 + 0.064 = 0.950 → **6,151**.

**Coherence check.** The median cumulative death:case ratio at +4 is 6,331/12,812 = **0.4942** against 5,323/10,920 = **0.4874** at the anchor. Stripping the revision mass, the organic median would be 5,323 + 947 = 6,270 → 6,270/12,812 = **0.4894**, a drift of +0.002 that simply carries the flat forward ratio through a slowly falling case path. The published 0.4942 sits between the series' 48.74% and Africa CDC's post-harmonisation 51.6%, which is where a forecast that holds the series as reference while pricing an 18% chance of the revision landing should sit.

---

## 5. Deliverable 3.2 — Turning points

### 5.1 Current dynamics, per metric, on its own series

* **New confirmed cases.** 472, 395, 477, 434, 477, 509, 503, **453** over the last eight Saturday-weeks. Six-week slope **+0.0071/week**; four-week **−0.0167/week**; eight-week **+0.0144/week**; last two weeks ratio **0.9006**. Rt proxy from the central (−0.006/week) read with a 14-day generation interval: **≈0.99**; doubling time is effectively infinite on the six-week fit. **Regime: a plateau at ~450–510/week with a shallow downward tilt, and the lowest week of the last five just recorded** — not a demonstrated turn, because a −10% week is well inside the historical week-to-week scatter (+21%, −16%, −9%, +10% all occurred in the last eight weeks) and the fitted residual sd is 0.0663.
* **New confirmed deaths.** 224, 202, 213, 222, 225, 280, 262, **220**. Six-week slope **+0.0251/week**; four-week **−0.0134/week**; eight-week **+0.0239/week**; last week −16%. Fitted residual sd **0.1125**, nearly twice the cases'. **Regime: the same plateau, noisier, with a 280 spike three weeks ago and a 220 trough now** — and with a documented, still-unpublished +314 block hanging over the reported series. Each metric's regime was read from its own series.

### 5.2 How the regimes follow from the Numbers distribution

Classification is on the **net endpoint change** of the *new*-case (and new-death) curve: R_k = (7-day-equivalent new in the window ending `horizon_date`) ÷ (new in the latest complete observed week, the Saturday-week ending **2026-11-07**: 453 cases, 220 deaths). The `+1` window is rescaled by 7/8 so the comparison is like-for-like. On every path ln R_k = m_k·ln r + ln(b/current) + ε — the identical r-grid used for Numbers; whole paths are classified and their weights summed, not the median path alone. Because the scenario distribution of ln r is near-symmetric I evaluate the path weights through its normal summary (mean −0.005858, sd 0.0830), which reproduces the seven-atom answer to two decimals.

Means. Cases: μ_k = m_k(−0.005858) + ln(466/453) = m_k(−0.005858) + 0.028294 → **+0.02202, +0.01574, +0.00988, +0.00403**. Deaths: μ_k = ln(7-day-equivalent organic median / 220) + m_k(mean − median ln r) → ln(231.3/220) + 0.002099 = **+0.05219**, ln(229.36/220) + 0.004198 = **+0.04587**, ln(227.58/220) + 0.006157 = **+0.04003**, ln(225.81/220) + 0.008116 = **+0.03418**.

The structural change from last week: the current week now sits **below** the fitted baseline for both metrics (453 vs b = 466; 220 vs d = 233), so the central expectation is a small net *rise* relative to the latest observation even though the trend is flat-to-down. That is why `reacceleration` — defined on the reported series against the latest reported week — becomes the largest single regime for both metrics, and `peak_decline` collapses at +1.

For classification I damp — but do not remove — pure week-to-week reporting jitter (σ_rep = 0.70·σ_obs = 0.063 for cases, 0.0805 for deaths, plus σ_b and, for deaths, a ratio term at 70% of the forward value). A regime statement is about the sustained level at the endpoint, not one sitrep's wobble; keeping 70% of the noise still lets reporting artifacts move regimes, as required.
Classification sd: **cases 0.11681, 0.19332, 0.27164, 0.35212; deaths (organic) 0.13879, 0.20922, 0.28474, 0.36367**.

**Bands** (documented judgment call). The current regime is a plateau with a shallow downward tilt, so:
* `plateau`: |ln R_k| < p_k, p_k = 0.055 + 0.015k → ±7.0%, ±8.5%, ±10.0%, ±11.5% (the level stays essentially where it is now) — widened from last week's 0.045 + 0.012k because the reference week (453) is itself a low observation and σ_obs was raised;
* `continued_trend`: −τ_k ≤ ln R_k < −p_k, τ_k = 0.105 + 0.040k → −14.5%, −18.5%, −22.5%, −26.5% (the current shallow decline persists at roughly the pace the last two weeks suggest);
* `peak_decline`: ln R_k < −τ_k (a decisively steeper, sustained fall than the current drift);
* `reacceleration`: ln R_k ≥ +p_k (net upward / rebound above the current reported level).

Worked example (cases, +1): P(reaccel) = P(X ≥ 0.070) = 1 − Φ((0.070 − 0.02202)/0.11681) = 1 − Φ(0.4108) = **0.3406**. P(X ≥ −0.070) = 1 − Φ(−0.7878) = 0.78457, so P(plateau) = 0.78457 − 0.34059 = **0.4440**. P(X ≥ −0.145) = 1 − Φ(−1.4299) = 0.92362, so P(continued) = 0.92362 − 0.78457 = **0.1391**; P(peak_decline) = **0.0764**. Rounded: 0.34 / 0.44 / 0.14 / 0.08.

Worked example (deaths, +1): organic 0.44895 / 0.36172 / 0.11164 / 0.07769 (reaccel / plateau / continued / peak). Mixture with the incremental revision probability p = 0.06, which lands entirely in `reacceleration` because (233 + 314)/220 ≈ 2.5× the current week, far beyond any band: reaccel = 0.94 × 0.44895 + 0.06 = **0.4820**; plateau = 0.94 × 0.36172 = **0.3400**; continued = 0.94 × 0.11164 = **0.1049**; peak = 0.94 × 0.07769 = **0.0730**. Rounded (the 0.01 rounding residual allocated to `continued_trend` so the four sum to 1.00): 0.48 / 0.34 / 0.11 / 0.07.

| Metric | Horizon | continued | plateau | peak_decline | reaccel | any_substantial |
|---|---|---|---|---|---|---|
| cases | +1 | 0.14 | 0.44 | 0.08 | 0.34 | 0.86 |
| cases | +2 | 0.15 | 0.34 | 0.15 | 0.36 | 0.85 |
| cases | +3 | 0.15 | 0.29 | 0.19 | 0.37 | 0.85 |
| cases | +4 | 0.15 | 0.25 | 0.22 | 0.38 | 0.85 |
| deaths | +1 | 0.11 | 0.34 | 0.07 | 0.48 | 0.89 |
| deaths | +2 | 0.12 | 0.29 | 0.13 | 0.46 | 0.88 |
| deaths | +3 | 0.13 | 0.26 | 0.17 | 0.44 | 0.87 |
| deaths | +4 | 0.13 | 0.24 | 0.20 | 0.43 | 0.87 |

Reading: `continued_trend` is never modal — a −0.6%/week drift is barely distinguishable from flat at these noise levels, so the band describing it is narrow relative to the predictive spread the Numbers CSV already shows. At +1 `plateau` is modal for cases (0.44), the honest statement of a five-week flat series. `reacceleration` is large and nearly flat across horizons (0.34 → 0.38 for cases) because it is measured against a reference week sitting ~3% below the fitted baseline: a simple return to the recent level already counts as a net rise. For deaths it is larger still (0.43–0.48), partly for the same reason (220 sits 6% below d = 233) and partly because the revision branch adds 0.03–0.06 directly — without it, deaths `reacceleration` at +1 would be 0.45. As k grows the plateau band is overwhelmed by spread and mass flows to both tails, `peak_decline` rising from 0.08 to 0.22 (cases) and 0.07 to 0.20 (deaths). Probabilities are point-in-time and need not be monotone (cases `continued_trend` 0.14 → 0.15 → 0.15 → 0.15; deaths `reacceleration` falls 0.48 → 0.43).

---

## 6. Deliverable 3.3 — Spillover

### 6.1 Structure

For each neighbour I set a **constant weekly importation hazard h** (probability that ≥1 new officially confirmed BDBV case of any origin is reported in that country in a given week) and build the cumulative probability as 1 − (1−h)^k. `local_transmission` is Σ_j P(first importation in week j) × c(k−j) × f, with conditional profile **c(d) = 0.06, 0.15, 0.23, 0.29** for d = 0,1,2,3 weeks after importation, and a country factor f for detection speed and containment capacity.

The profile is **unchanged** for a third week, and the reason it stays is that its two calibrating events are both still static: Kenya's single importation produced eight secondary cases, all detected in quarantine, with **no new confirmed case since 19 October**; Nigeria's importation, with 62 contacts of whom 52 were staff of the second facility, produced **no secondary case** and its last contacts completed monitoring on 7 November. The two bracket c(d) where it is.

### 6.2 Hazards and why — the DRC trajectory near each border enters here directly

| Neighbour | h/week (prior) | f | Rationale tied to §1/§2/§4/§5 |
|---|---|---|---|
| **Uganda** | **0.124** (0.118) | 0.80 | Raised on two dated facts. (i) **Mahagi is confirming again — last confirmed 2026-11-04**, after the earlier Mahagi episode ended on 27 July and a single new case appeared on 21 October; Mahagi/Goli is the **third-busiest crossing in the mobility file (593 passengers/day)** and faces Uganda across Lake Albert. (ii) **An ADF attack in the Baswagha-Madiwe grouping of Beni territory during the night of 5–6 November caused patients under observation — including high-risk Ebola contacts — to flee**, i.e. untracked exposed people inside the territory that contains **Kamango/Busunga (1,308/day) and Mutwanga/Mpondwe (1,047/day)**, with Beni and Butembo confirming on 11-07 and Oicha, Katwa, Kyondo and Mutwanga on 11-06, and the Kasindi cluster (29 confirmed, 16 deaths, two confirmed positives lost to follow-up) sitting on the crossing itself. §4/§5 put national exportation pressure flat-to-slightly-falling, so the hazard is held constant across the window rather than tapered. Against this, and why the rise is 5% not 50%: **20 weeks with no confirmed case in Uganda**; the Ugandan border at Kasindi closed to Congolese travellers; the joint coordination centre of 29 October with two planned transit centres; a mandatory 21-day quarantine for returnees and supervised quarantine for pupils arriving from DRC; 31 screening points of entry. f stays 0.80: the quarantine regime makes an imported infection *more* likely to be formally confirmed and *less* likely to seed community spread. Cumulative: 0.124 / 0.233 / 0.328 / 0.411. (The June SEIRD model's 94.2% over 12 weeks is far above what 20 null weeks support; I continue to weight the empirical record heavily.) |
| **CAR** | **0.056** (0.052) | 1.4 | **Yakoma is no longer a one-off**: it entered the record in SitRep N°167 (28 Oct) with 3 cases and is **still confirming on 2026-11-06**, making a sustained second focus in Nord-Ubangi on the National Road 24 corridor the repo explicitly flags as newly at-risk towards the CAR border, while Wapinda remains silent since 19 October. Alongside it, **Bas-Uele's detection has collapsed** under the dry strike — point-of-entry reporting completeness 45–59%, only 36.5% of referral-hospital staff present, three post-mortem swabs and no complete safe burial on 3 November — on the axis (Ango) that creates onward crossing risk towards Zemio in Haut-Mbomou. CAR has the **lowest readiness score in the set (38%)** and no existing chain (its 17 suspected cases to mid-September were all laboratory-negative). Offsets: **CAR tightening border controls (30 Oct)**; Bas-Uele itself silent since 9 October. f = 1.4 because weak detection means a first case is more likely to be found only after onward spread. Cumulative: 0.056 / 0.109 / 0.159 / 0.206. |
| **South Sudan** | **0.049** (0.046) | 1.2 | WHO ranks South Sudan the highest risk after Uganda. Haut-Uele is still actively transmitting (**Wamba 11-07, Isiro 11-06**) and its screening perimeter has deteriorated: the **providers' strike has halted the Magambe point of control 1–5 November**, only **9 of 12 points of control reported**, **620 travellers (3.9%) refused screening with 36% refusing at Bangwene**, **no ring could be opened at Isiro** on 4–5 November for community resistance, and the Bolebole axis threat persisted through 5 November (partly offset by the dialogue obtained that day). Against this, the only October corridor evidence (IOM DTM Round 3: 131,956 movements, Nimule 54%, **96%/97% of DRC-route traffic to and from Dungu**) points at a zone that has been **silent since 18 September**, with frequent movers down from 77% to 57% and 99% Ebola-aware — which is why the hazard rises by only 0.003. Readiness 65%; f = 1.2 for slower confirmation than Uganda. Cumulative: 0.049 / 0.096 / 0.140 / 0.182. |
| **Rep. of the Congo** | **0.019** (0.018) | 1.2 | A small raise on the same Yakoma fact: **two Ubangi-river provinces now affected**, with Nord-Ubangi's second zone still confirming on 6 November, against Sud-Ubangi's standing weaknesses (no IPC-trained personnel, lowest national screening coverage at 85%, 23.4% refusing at Akula) and Tshopo active on the main river at provincial level to 5 November while its main treatment centre was invaded on 4 November. RoC itself has formally judged the risk raised: **IFRC DREF MDRCG031 (27 Oct) opens a BVD preparedness operation in Likouala**, the department facing DRC across the Ubangi, trigger met 9 October. Readiness 50%. Cumulative: 0.019 / 0.038 / 0.056 / 0.074. |
| **Rwanda** | 0.016 (held) | 0.5 | Readiness 94%, best in the set; the June model gave 8.6% over 12 weeks. The DRC trajectory points *away*: Goma's only case ended 2026-05-25 and South Kivu has been silent since 2026-05-29; the North Kivu hotspots are 250–400 km north, though the Butembo–Goma axis is a real corridor and the Butembo-axis control points were under threat through 5 November. f = 0.5 — an importation is very likely to be caught before it transmits. Cumulative: 0.016 / 0.032 / 0.047 / 0.062. |
| **Burundi** | 0.011 (held) | 1.0 | Held for a second week. The October driver (three repatriated bodies notified at Kavimvira/Uvira with 0.0% swabbed) still has no successor entry, and the IFRC corridors (Bujumbura–Goma, Bujumbura–Kivu) terminate in parts of DRC with no active transmission. The June model put Burundi at 2.0% over 12 weeks; no readiness score is available. Cumulative: 0.011 / 0.022 / 0.033 / 0.043. |
| **Tanzania** | 0.005 (held) | 1.0 | Lake Tanganyika/Kivu crossings originate in South Kivu, silent since May. Readiness 53%. Cumulative: 0.005 / 0.010 / 0.015 / 0.020. |
| **Zambia** | 0.004 (held) | 0.8 | No transmission in Haut-Katanga/Tanganyika; exposure is air/road via Lubumbashi only. Readiness 70%. Cumulative: 0.004 / 0.008 / 0.012 / 0.016. |
| **Angola** | 0.003 (held) | 0.8 | Farthest from any case; Kongo-Central, Kwango and Kinshasa unaffected. Readiness 64%. Cumulative: 0.003 / 0.006 / 0.009 / 0.012. |

Worked example (Uganda `local_transmission` at +3): first-importation weights p₁ = 0.124, p₂ = 0.108624, p₃ = 0.095155; local = (0.124×0.23 + 0.108624×0.15 + 0.095155×0.06) × 0.80 = (0.028520 + 0.016294 + 0.005709) × 0.80 = 0.050523 × 0.80 = 0.040418 → **0.040**.
Worked example (CAR `local_transmission` at +4): (0.056×0.29 + 0.052864×0.23 + 0.049904×0.15 + 0.047109×0.06) × 1.4 = (0.016240 + 0.012159 + 0.007486 + 0.002827) × 1.4 = 0.038711 × 1.4 = 0.054195 → **0.054**.

### 6.3 ANY_NEIGHBOUR and its dependence assumption

Importation events are **positively correlated** across neighbours, because they share one driver — the size and geographic reach of DRC transmission and the general intensity of cross-border movement. I use a partial-independence rule with correlation discount φ = 0.25:

> ANY = max_i p_i + (1 − φ)·[ (1 − Π_i(1 − p_i)) − max_i p_i ]

which by construction satisfies max_i p_i ≤ ANY ≤ 1 − Π(1−p_i) ≤ min(1, Σ_i p_i).

At +1: Π(1−h_i) = 0.876 × 0.944 × 0.951 × 0.981 × 0.984 × 0.989 × 0.995 × 0.996 × 0.997 = **0.741813**, so 1 − Π = 0.258187; max = 0.124; ANY = 0.124 + 0.75 × 0.134187 = **0.225**, with Σp = 0.287 as the upper bound. Because every p_{i,k} = 1 − (1−h_i)^k, the product at horizon k is simply 0.741813^k: 0.550286, 0.408210, 0.302815 → 1 − Π = 0.449714, 0.591790, 0.697185, giving ANY = 0.233 + 0.75 × 0.216714 = **0.396**, 0.328 + 0.75 × 0.263790 = **0.526**, 0.411 + 0.75 × 0.286185 = **0.626**, against Σp = 0.554, 0.799 and 1.026 (capped at 1).
The local_transmission ANY values (0.014, 0.049, 0.097, 0.153) use the same rule, with 1 − Π computed to second order from Σp and Σp² (e.g. at +4: Σp = 0.197034, Σp² = 0.009115, (Σp² of the sum − Σp²)/2 = 0.014854 → 1 − Π ≈ 0.182180; ANY = 0.064175 + 0.75 × 0.118005 = 0.152679).

### 6.4 Drivers I could not assess

No cross-border passenger volumes exist in this repository for any border except Uganda's seven points of entry, and even those are static unweighted means over an undated set of 1–4 sitreps per PoE. The IDP matrices stop on 2025-12-22 and the Flowminder short-trip cohorts on 2026-06-08, so no concurrent mobility layer covers November; **and because `data/web_research/` was not refreshed this week, there is no November-dated corridor evidence at all** — the newest are the South Sudan DTM round, the IOM multi-country sitrep 24 (19–25 October) and the 29–30 October Kasindi reports. I have no post-August readiness re-assessment, no Burundi readiness score, no neighbour-side alert or testing-volume series beyond CAR's 17 negatives and the Kenya/Nigeria contact figures, no measurement of how far the Kasindi closure suppresses informal crossings, and no resolution of where Nigeria's index case was infected. Those gaps are why the non-Uganda hazards are held at low levels with wide implicit uncertainty rather than differentiated more finely, and why this week's moves are small (+0.001 to +0.006) despite real new in-country evidence.

---

## 7. Deliverable 3.4 — Underreporting (present-state nowcast to 2026-11-07)

### 7.1 Triangulation into one reporting-rate distribution

1. **Observed versus expected CFR.** Among confirmed cases with a resolved outcome, 5,323 deaths and 2,940 recoveries give 5,323/8,263 = **64.4%**; across all confirmed cases, 5,323/10,920 = **48.7%** (Africa CDC's post-harmonisation figure is 51.6%). BDBV is historically the least lethal ebolavirus (~0.30 pooled). Even allowing that recoveries report more slowly than deaths (2,657 confirmed cases at the anchor have no recorded outcome) and that access here is poor, a CFR this high reconciles with a true symptomatic CFR near 0.30 only if a large majority of milder true cases are never confirmed. This remains the dominant quantitative constraint.
2. **WHO's own multiplier.** The second IHR EC report estimates the **true epidemic size at 3–4× surveillance** (reporting rate 0.25–0.33) and treats deaths as better ascertained than cases.
3. **The conflicting in-repo estimate, now three weeks old.** epiforecasts' 23 October release (data to 20 Oct) puts cumulative infections at 14,896–32,793 (90% CrI) against 9,704 confirmed — a ratio of **1.54–3.38×**. Rescaled to the anchor's 10,920 confirmed, that is 16,800–36,900 infections. I weight it lightly: its target is *infections* (including subclinical) rather than true symptomatic cases, and **no new release arrived** (web research unrefreshed), so it cannot speak to November.
4. **Contact-follow-up gaps, with a benchmark.** About **80% of new cases arise outside monitored contact chains** against Africa CDC's ≥95% benchmark; only 23% of expected contacts had ever been traced as of 6 October. Provincial follow-up of *listed* contacts in Tshopo ran **66.6% / 65.3% / 76.1% / 46.1%** across 1–5 November, the lowest nationally every day, and **Bafwasende's contact-follow-up data are simply unavailable** because the response has been suspended since 24 October.
5. **Suspected cases never tested — assessable and largely excluded.** 26 active laboratories with >5,000 samples/day and a laboratory at Biakato, against **961–1,056 suspected cases in isolation daily** in the anchor week. Testing supply is not the binding constraint; the loss is upstream, among people who never present.
6. **Care-seeking and access barriers, all dated inside the anchor week.** Bas-Uele: a province-wide **dry strike** with only 188 of 515 referral-hospital agents present (36.5%) and care provision described as paralysed on 5 November. Tshopo: the strike continuing with a decline in the use of curative services, IMCI, antenatal care, maternity and vaccination, a treatment centre invaded on 4 November, response activities suspended at Bafwasende. Haut-Uele: the Magambe control point halted, a strike threat on treatment centres, 3.9% of travellers refusing screening (36% at Bangwene), no ring openable at Isiro, a family opposing a confirmed patient's transfer at Bolebole. North Kivu: Biena's emergency department closed with 18 agents in quarantine; facility evaluations finding 11–25% IPC training, PPE and blood shortfalls, falling attendance. Ituri: medicines and IPC inputs lacking at Mandima and Mambasa; supplies not pushed to Mambasa's periphery for security; gunfire closing the Nizi control point. Counterweights: **97% of 255,806 travellers screened nationally**, the laboratory network intact, supply deliveries to several treatment centres.
7. **Deaths outside treatment centres — unchanged three-way divergence.** Africa CDC ≥60% (6 Oct), "at least half" (27 Oct), WHO's Dr Patrick Otim ~one third (31 Oct / 1 Nov). No new figure this week. What *is* new is further direct evidence that the post-mortem chain is failing: **seven bodies unswabbed in Tshopo on 3 November**, one swab on 5 November; **three post-mortem swabs in the whole of Bas-Uele on 3 November with no complete safe burial**; and two attempts to seize bodies (Kabondo 4 Nov, Bafwasende 5 Nov), which remove deaths from laboratory ascertainment **permanently**, not merely late.
8. **Could not assess:** any serosurvey, capture–recapture or line-list ascertainment estimate specific to this outbreak; vital-registration completeness; the national share of community deaths actually swabbed; province-specific ascertainment. The interval width below is judgmental, anchored on items 1–3.

**Resulting single reporting-rate distribution** (ever reported as confirmed ÷ true, by onset for cases and date of death for deaths, up to 2026-11-07), expressed as logit-normal:
* **cases:** median **0.320**, 90% interval **0.200–0.495**. logit(0.320) = −0.753772; σ_down = 0.632522/1.645 = 0.384512, σ_up = 0.733771/1.645 = 0.446061.
* **deaths:** median **0.520**, 90% interval **0.345–0.700**. logit(0.520) = +0.080043; σ_down = 0.721344/1.645 = 0.438507, σ_up = 0.767255/1.645 = 0.466416.

Example quantile: cases hi50 = logistic(−0.753772 + 0.674 × 0.446061) = logistic(−0.453127) = **0.389**; deaths lo50 = logistic(0.080043 − 0.674 × 0.438507) = logistic(−0.215511) = **0.446**.

**Internal consistency.** Implied true deaths 5,323/0.520 = **10,237**; implied true cases 10,920/0.320 = **34,125**; implied true CFR 10,237/34,125 = **0.300**, exactly the historical BDBV benchmark. 1/0.320 = 3.13 sits inside WHO's 3–4× band, and 34,125 sits at roughly the 85th percentile of epiforecasts' rescaled 16,800–36,900 *infection* interval — appropriate, since a symptomatic target should sit below an infection target but these two external anchors genuinely disagree and the compromise should favour neither entirely.

**Change from my prior** (cases 0.325 → 0.320, interval 0.205–0.500 → 0.200–0.495; deaths 0.525 → 0.520, interval 0.350–0.705 → 0.345–0.700). Both moves are a single 0.005 step down, deliberately small: the *quantitative* anchors (items 1–3) are unchanged, and only the qualitative access evidence moved, in one direction — two provinces whose care delivery, not merely contact tracing, is now paralysed, plus two permanent losses of bodies to ascertainment. **Deliberately excluded from this deliverable: the +314 Ituri harmonisation.** Those deaths have been *identified* by the response and await publication, so under the specification they are pending reports, not never-reported, and belong to the delay side (§8) and to the Numbers revision scenario (§4.4).

**Monotone transforms.** `underreporting_rate` = 1 − reporting_rate with bounds swapped (cases lo90 = 1 − 0.495 = **0.505**, median **0.680**, hi90 = 1 − 0.200 = **0.800**; deaths 0.300 / **0.480** / 0.655); `underreporting_factor` = 1/reporting_rate, also swapped (cases lo90 = 1/0.495 = **2.02**, median 1/0.320 = **3.13**, hi90 = 1/0.200 = **5.00**; deaths 1.43 / **1.92** / 2.90).

---

## 8. Deliverable 3.5 — Late reporting (cohort of the week ending 2026-11-08)

### 8.1 Signals weighed

* **Right-truncation magnitude.** Not directly measurable: the national file is organised by report date with no onset or date-of-death column and no line list, so the onset-to-confirmation distribution cannot be observed. I infer it from the standing suspect pool, which **deepened this week**: suspected cases in isolation ran 961 / — / 1,056 / 1,026 / 1,020 / 1,016 / 1,010 on 11-01…11-07 (no 11-02 row), averaging ≈**1,015** against ≈64.7 confirmed cases/day — a pool ≈**15.7 days deep**, against ≈14.1 days a week ago (≈1,012 against ≈71.9/day). A deeper pool at a lower confirmation rate is the clearest single signal that this week's cohort is more truncated than last week's.
* **Delay shape — fast component.** 26 decentralised laboratories, >5,000 samples/day, a laboratory at Biakato inside the Ituri epicentre; medical inputs delivered to the CTE Meteo and the Kongakonga isolation site (3–5 Nov) and to the CTE of Isiro (5 Nov). This is what still makes the `+1` bucket by far the largest. But the fast component is **weaker than last week in three provinces**: Bafwasende's data are unavailable, Bas-Uele's points of entry reported 45–59% complete with hospitals at 36.5% staffing, Haut-Uele reported 9 of 12 control points.
* **Delay shape — dragged component, materially worse for deaths.** The 29 October Ituri harmonisation found **+314 deaths** across 97% of the province's health zones that had not reached the published series, and **nine days later it still has not been published** — direct, dated proof of a deep, lumpy and slow death-reporting backlog. Alongside it: **seven bodies unswabbed in Tshopo on 3 November** and a single swab on 5 November; **three post-mortem swabs in all of Bas-Uele on 3 November with no complete safe burial**; every North Kivu burial and decontamination requiring a security escort; the Butembo-axis control-point threat.
* **Metric differences.** Deaths of already-confirmed patients report almost immediately, but community deaths need an alert, a post-mortem sample and validation — precisely the chain interrupted in two provinces. WHO's Otim puts ~one third of recorded deaths outside treatment centres before testing; Africa CDC has said ≥60%. Either way the share is large and the chain is interrupted.
* **A counterweight weighed explicitly.** The case series remains comparatively smooth (fitted weekly residual sd 0.0663) and Ituri/North Kivu — which supply most confirmations — are not strike-affected, so the case cohort's truncation should rise only modestly, not step.
* **Could not assess:** the actual delay distribution and its provincial variation; the share of the week's cohort already in isolation at week end; whether the Bas-Uele, Tshopo and Haut-Uele pay disputes settle inside the horizon window; whether the Ituri harmonisation is re-applied (priced in §4.4 at 0.18 over four weeks, but it concerns earlier cohorts, not this one).

### 8.2 Medians and the scenario identities

| | cases | deaths |
|---|---|---|
| `unreported_this_week` (h 0) | **0.372** | **0.525** |
| `late_report_fraction` +1 | 0.190 | 0.252 |
| +2 | 0.079 | 0.103 |
| +3 | 0.039 | 0.052 |
| +4 | 0.022 | 0.031 |
| `still_unreported_fraction` +1 | 0.182 | 0.273 |
| +2 | 0.103 | 0.170 |
| +3 | 0.064 | 0.118 |
| +4 | 0.042 | 0.087 |

Identities on the scenarios: cases 0.190 + 0.079 + 0.039 + 0.022 + 0.042 = **0.372** ✔ and still_+k = U − Σ_{j≤k} late_+j (0.372 − 0.190 = 0.182; 0.182 − 0.079 = 0.103; 0.103 − 0.039 = 0.064; 0.064 − 0.022 = 0.042) ✔. Deaths 0.252 + 0.103 + 0.052 + 0.031 + 0.087 = **0.525** ✔ with the same recursion (0.525 − 0.252 = 0.273; 0.273 − 0.103 = 0.170; 0.170 − 0.052 = 0.118; 0.118 − 0.031 = 0.087) ✔. Relative to my prior (cases 0.358, deaths 0.515) the case cohort rises on the deeper suspect pool (15.7 vs 14.1 days) and the three-province reporting degradation, and the death cohort rises on the still-unpublished harmonisation block and the continuing post-mortem-swab failures.

### 8.3 Quantiles

U is logit-normal: cases median 0.372 with 90% interval **0.230–0.550** (logit −0.523664; σ_down 0.416319, σ_up 0.440325); deaths median 0.525 with 90% interval **0.355–0.690** (logit +0.100083; σ_down 0.423841, σ_up 0.425554). The component quantities are generated on the same scenarios by multiplying each one's median by exp(shape × ln(U_q/U_median)) — the shape factor encoding the additional, partly independent uncertainty about *where in the tail* the recovery lands: for `still_unreported` w_k = 1.10/1.18/1.26/1.34 (cases) and 1.14/1.24/1.34/1.44 (deaths); for `late_report_fraction` v_k = 1.12/1.26/1.38/1.48 (cases) and 1.16/1.32/1.46/1.58 (deaths). Both sets are unchanged from last week — the fast/dragged structure has not changed, only its level. A bigger backlog is assumed to come with a longer tail, which is what coupling the shape positively to U encodes.

Worked example (cases, `still_unreported` +2, hi90): U's hi90 deviation is ln(0.550/0.372) = +0.390875; × 1.18 = 0.461233; 0.103 × e^0.461233 = 0.103 × 1.586085 = **0.163**. Worked example (deaths, `late_report` +1, lo90): ln(0.355/0.525) = −0.391321; × 1.16 = −0.453932; 0.252 × 0.635143 = **0.160**.

Because the shape factors are applied to a common U, the identities hold exactly at the median and only approximately elsewhere — as specified — while at **every** quantile level `still_unreported` is non-increasing in k and ≤ `unreported_this_week`: cases hi90 0.280 ≥ 0.163 ≥ 0.105 ≥ 0.071, all ≤ 0.550; cases lo90 0.107 ≥ 0.058 ≥ 0.035 ≥ 0.022, all ≤ 0.230; deaths hi90 0.373 ≥ 0.239 ≥ 0.170 ≥ 0.129, all ≤ 0.690; deaths lo90 0.175 ≥ 0.105 ≥ 0.070 ≥ 0.050, all ≤ 0.355.

---

## 9. Cross-deliverable coherence

**9.1 Numbers ↔ turning points.** They are the same object. The r-grid in §4.1 generates both the predictive quantiles and the regime weights; §5.2 classifies whole paths through the grid's mean and sd of ln r, not the median path alone, and the deaths revision scenario of §4.4 appears in both — as the hi90 step in the Numbers rows and as the `reacceleration` inflation in the turning-point rows (deaths `reacceleration` would be 0.45 at +1 without it, is 0.48 with it). The link is visible in the numbers: the Numbers median 7-day-equivalent case path (462 → 458 → 455 → 451) begins just **above** the current week's 453 and drifts below it, which is exactly why `plateau` is modal at +1 (0.44) while `reacceleration` (0.34) still exceeds `peak_decline` (0.08) — a return to the five-week average is a *rise* against this week's reference. The cases hi90 at +4 (888 new in a week, ~1.96× the current 453) is the F/G mass, matching the 0.38 of `reacceleration` at +4; the cases lo90 at +4 (262, −42%) is the A/B mass inside the 0.22 of `peak_decline`.

**9.2 Numbers ↔ underreporting.** The Numbers CSV forecasts **reported confirmed** counts, so §7's ascertainment levels (0.320 cases, 0.520 deaths) do not scale them. Ascertainment enters only through *change* over the window, and I **assume ascertainment is stable over the next 29 days**: the laboratory network is consolidated rather than expanding, and the forces that could move it — three strike-affected provinces and a suspended health zone versus continuing supply deliveries, widening frontline vaccination and 97% traveller screening — roughly cancel at national level, because the degraded provinces contribute few of the national confirmations (Bas-Uele silent since 9 October; Tshopo's zones last confirmed 20 October–5 November). The identified risks to that assumption are handled as *transmission and backlog* risks in the E/F/G scenarios and in §8, not as an ascertainment step. The different ascertainment of the two metrics is kept consistent with the reported death-to-case relationship: the reported cumulative CFR moves from 0.4874 to 0.4894 (organic) or 0.4942 (with revision mass) across the window, which under rr_cases = 0.320 and rr_deaths = 0.520 implies a true CFR of 0.300 at the anchor and (6,270/0.520)/(12,812/0.320) = 12,058/40,038 = **0.301** at +4 — the forecast does not smuggle in a change in true lethality; it carries a flat reported ratio plus a priced reporting correction.

**9.3 Late reporting ↔ underreporting.** The two partition the missing reports exactly: §7 covers reports that never arrive, §8 the delay among reports that do. The +314 Ituri block is explicitly assigned to the delay side (and to §4.4); the two bodies seized from response custody are assigned to §7, since those deaths will never be laboratory-ascertained. The implied share of the 2026-11-08 cohort's *true* cases confirmed by +k is reporting_rate × (1 − still_unreported_+k):

| | +1 | +2 | +3 | +4 | eventual |
|---|---|---|---|---|---|
| cases | 0.320 × 0.818 = **0.262** | 0.320 × 0.897 = **0.287** | 0.320 × 0.936 = **0.300** | 0.320 × 0.958 = **0.307** | 0.320 |
| deaths | 0.520 × 0.727 = **0.378** | 0.520 × 0.830 = **0.432** | 0.520 × 0.882 = **0.459** | 0.520 × 0.913 = **0.475** | 0.520 |

These are plausible: a week after the cohort closes, about 26% of its true cases and 38% of its true deaths are on the books; four weeks out, 31% and 48%, with 68.0% and 48.0% never to be confirmed. Nothing exceeds the ever-reported ceiling and both sequences increase in k, as they must. Both are marginally lower than last week's (0.268 / 0.386 at +1) — the combined effect of a slightly lower ascertainment ceiling and a slightly slower backfill, which is the consistent reading of a week in which three provinces' reporting machinery degraded.

**9.4 Late reporting ↔ numbers.** The Numbers forecast is of **reported** counts by report date, which at any week include late arrivals from earlier onset cohorts. I assume the ordinary backlog is in **steady state**: each week loses ~37% of its own cases to truncation and recovers a similar share of earlier weeks', so the reported weekly total is an unbiased, lagged image of incidence and no routine backlog bump is added. This is the same assumption that licenses using the raw weekly counts of §2.1 for the growth fits. Three explicit consistency checks. (a) **The one departure from steady state is priced, not ignored**: the +314 Ituri block is an abnormal, already-identified backlog and appears in Numbers as the deaths revision scenario (0.06/0.11/0.15/0.18); it does *not* also inflate §8's cohort, because it belongs to earlier cohorts. (b) **This week's dip is read through §8, not against it**: if part of the fall from 503 to 453 is reporting loss in Bas-Uele, Tshopo and Haut-Uele, §8's larger `unreported_this_week` (0.372) says that loss is mostly recoverable, with 0.190 of the cohort arriving in the week ending 15 November — which is precisely why the baseline was set at b = 466 rather than at 453, why scenarios E/F carry 0.28 of the weight, and why `reacceleration` rather than `peak_decline` is the larger tail at +1. (c) Conversely, if the strikes harden further, §8's `+2`/`+3` buckets shrink and the realised counts land in the A/B region — which is the 0.20 of scenario weight below r = 0.96.

**9.5 Spillover ↔ the rest.** Same anchor (2026-11-07), same horizon dates, same hotspot read. The DRC trajectory enters each neighbour's hazard explicitly: **Uganda's** rise is driven entirely by the §1 geography — Mahagi confirming again on the third-busiest crossing and high-risk contacts scattered by an armed attack inside the territory holding the two busiest crossings — which is the same North Kivu/Ituri border activity that feeds §4's E/F scenarios, tempered by Uganda's 20 null weeks and the Kasindi closure. **CAR's** rise follows Yakoma's sustained confirmations on the NR24 corridor plus Bas-Uele's collapsed detection, the same evidence that puts weight on scenario G (a new provincial focus) in §4. **South Sudan's** rise follows Haut-Uele still confirming (Wamba 11-07, Isiro 11-06) while its screening perimeter degrades under the providers' strike — the same strike that §4 counts as upside risk and §8 counts as slower backfill — offset by Dungu's silence, which is what the C/D scenarios represent. **RoC's** small rise follows the two affected Ubangi provinces plus its own DREF trigger in Likouala. **Rwanda, Burundi and Tanzania** stay low precisely because the zones nearest them (Goma, South Kivu/Miti-Murhesa) are the ones §1 records as ended. Finally, §7's conclusion that roughly two-thirds of true cases are never confirmed is why the hazards are not scaled down for "small" reported numbers: the true number of infectious travellers is about 3× the reported one, and the Kenya, Nigeria, Switzerland and now United Kingdom events are the observable consequence of that — the 5 November Bunia→UK medevac being this week's reminder that confirmed patients move internationally even while land-border transmission stays unobserved.

---

## 10. Self-check

* **Numbers** — 16 rows (2 metrics × 2 types × 4 horizons). Header matches the specification exactly; all values are non-negative integers; interval ordering lo90 ≤ … ≤ median ≤ … ≤ hi90 holds in all 16 rows. Cumulative ≥ anchor (lowest anywhere is 11,352 > 10,920 for cases and 5,528 > 5,323 for deaths) and non-decreasing across horizons at every one of the 19 quantile levels. At **+1, cumulative = anchor + new at every quantile** (cases lo90 10,920 + 432 = 11,352; deaths hi90 5,323 + 542 = 5,865).
* **Turning points** — 40 rows. In every metric–horizon block `plateau + peak_decline + reacceleration = any_substantial_change` (cases +1: 0.44+0.08+0.34 = 0.86; +2: 0.34+0.15+0.36 = 0.85; +3: 0.29+0.19+0.37 = 0.85; +4: 0.25+0.22+0.38 = 0.85; deaths +1: 0.34+0.07+0.48 = 0.89; +2: 0.29+0.13+0.46 = 0.88; +3: 0.26+0.17+0.44 = 0.87; +4: 0.24+0.20+0.43 = 0.87) and `continued_trend + any_substantial_change = 1.00` in all eight. Probabilities are 2 dp in [0,1]; regimes are of **new** cases and new deaths, each metric classified from its own series, derived from the Numbers distribution, and non-monotone across horizons.
* **Spillover** — 80 rows (9 neighbours + ANY_NEIGHBOUR, each 2 events × 4 horizons). Probabilities to 3 dp, non-decreasing across +1…+4 for every country–event pair, `local_transmission ≤ imported_case` in every pair, and `max_i p_i ≤ ANY ≤ min(1, Σ_i p_i)` at all four horizons for both events (imported: 0.124 ≤ 0.225 ≤ 0.287; 0.233 ≤ 0.396 ≤ 0.554; 0.328 ≤ 0.526 ≤ 0.799; 0.411 ≤ 0.626 ≤ 1.000; local: 0.006 ≤ 0.014 ≤ 0.017; 0.020 ≤ 0.049 ≤ 0.059; 0.040 ≤ 0.097 ≤ 0.122; 0.064 ≤ 0.153 ≤ 0.197). Values shown as 0.000 mean "below 0.0005", not impossible.
* **Underreporting** — 6 rows (3 quantities × 2 metrics), no horizon columns, keyed to the anchor. Rates to 3 dp, factor to 2 dp. Transforms verified at the median and the bounds (cases 0.320 → 0.680 → 3.13; lo90 of underreporting_rate 0.505 = 1 − hi90 of reporting_rate 0.495; lo90 of the factor 2.02 = 1/0.495; deaths 0.520 → 0.480 → 1.92).
* **Late reporting** — 18 rows (9 per metric). Fractions in [0,1] to 3 dp. Scenario identities hold exactly at the medians for both metrics; `still_unreported` is non-increasing in k and ≤ `unreported_this_week` at every one of the 19 quantile levels for both metrics.
* **Shared-frame columns identical across CSVs** — `forecast_date` = 2026-11-10 in all five; `anchor_date` = 2026-11-07 in all five; `days_from_anchor` = 8/15/22/29 in the three CSVs that carry it (numbers, turning_points, spread); `horizon_date` = 2026-11-15/11-22/11-29/12-06 in those three, and `horizon_week_ending` takes the same four dates in the late-reporting CSV with `current_week_ending` = 2026-11-08 and horizon 0 pinned to 2026-11-08.
* **Traceability** — every current-outbreak figure quoted above comes from a file listed in §1 that I opened in this run; every CSV value is reproduced by an arithmetic rule stated in §4–§8. The one explicit disagreement between a qualitative source and the reference series (Africa CDC's 5,372-basis national death total versus the series' 5,323 at the anchor) is documented in §2.2 and carried as a priced scenario rather than overriding the series. The staleness of `data/web_research/` (nothing newer than 2026-11-03) is flagged wherever an external estimate is used.
* **Safety boundary** — only population-level epidemiological and surveillance material was used. Where repository sources mixed safe public-health context with clinical, laboratory, diagnostic or protocol detail, only the high-level population-health finding was taken (e.g. "26 active laboratories, >5,000 samples/day", "8,497 people vaccinated across 15 health zones in five provinces as of 19 October", "500 Ervebo doses received in Nord-Ubangi for a round planned 9–14 November"), and no operational, diagnostic, treatment, dosing, sampling or experimental-design detail was retrieved, restated or reconstructed.
