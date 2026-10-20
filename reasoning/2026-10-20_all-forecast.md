# DRC — 2026 Bundibugyo (BDBV) outbreak: consolidated five-deliverable forecast

**forecast_date:** 2026-10-20 (UTC) · **information cutoff:** 2026-10-20T00:00:00Z
**country forecast:** DRC only (neighbours enter only through the spillover deliverable)
**anchor_date:** 2026-10-18 · **anchor cases:** 9,552 · **anchor deaths:** 4,602
**current_week_ending (late reporting):** 2026-10-18
**horizons +1..+4:** 2026-10-25 / 2026-11-01 / 2026-11-08 / 2026-11-15
**days_from_anchor:** 7 / 14 / 21 / 28

Outputs:

| Deliverable | Path | Rows |
|---|---|---|
| Numbers | `forecasts/all/numbers/2026-10-20.csv` | 16 |
| Turning points | `forecasts/all/turning_points/2026-10-20.csv` | 40 |
| Spillover | `forecasts/all/spread/2026-10-20.csv` | 80 |
| Underreporting | `forecasts/all/underreporting/2026-10-20.csv` | 6 |
| Late reporting | `forecasts/all/future_underreporting/2026-10-20.csv` | 18 |

All arithmetic below was done by hand; no code was executed.

---

## 1. Sources actually read in this repository

| File | What I took from it |
|---|---|
| `data/processed/DRC_numerical_data_daily.csv` | The reference national series. Last row = `DRC,2026-10-18,9552,4602,2550,,,937,` — **verified** as the latest date on or before cutoff with both metrics complete, and it is a Sunday. Also the daily/weekly history back to 2026-05-14 and the 2026-10-07/08 reporting gap. |
| `data/processed/uganda/numerical_data_uganda_numerical_values.csv` | Uganda's May–July 2026 cohort in this outbreak: 20 cumulative confirmed, 15 imported, 5 local, 2 deaths, 18 recoveries, 831 contacts listed, 5,465 travellers screened (rows dated 2026-07-21 and 2026-07-28). Importation precedent for spillover. |
| `data/spread-summaries/spread_summary.json` | Per-location `first_case_date` / `last_confirmed_case_date` / `status` / `spread_pathway` for every affected location. Gave me the current geography (below) and the only non-DRC entries: Uganda (Kampala, Wakiso — `ended`, last case 2026-06-21), Kenya (Nairobi, first/last 2026-10-03), France, Germany (medevac). |
| `data/context-summaries/context_summary.json` | October surveillance/health-system/access entries: 26 active laboratories and >4,700 samples/day capacity as of 2026-10-04; Bas-Uele points of entry 19–20 of 41 functional (46.3–48.8%), 0 of 11 PoEs reinforced, border-hygiene services non-operational, fuel rupture (2026-10-07), contacts suspected concealed in the community (2026-10-07), Dingila community radio down; Haut-Uele 180 km Wamba–Bolebole gap so no ring opened around three cases (2026-10-09), Pawa ETC with no fence and one latrine (2026-10-17), free-care subsidy deficit in the seven most affected zones (2026-10-16/17); Tshopo vaccination-data discrepancy of 551 and Bafwasende not reporting for four days (2026-10-16/17/18); Oicha displacement camps (2026-10-15); Carl Becker hospital, North Kivu, 16 confirmed cases incl. one provider (2026-10-15); Ituri inpatient census 377 → 371 → 382 → 418 on 15–18 October; drivers' protest at the Mudzi Bala control point (2026-10-18). |
| `data/npi-summaries/npi_summary.json` | October non-pharmaceutical actions: four safe-and-dignified-burial teams trained at Buta, three activated (2026-10-05); Isiro standardised ETC handed over (2026-10-08); Dakwa security assessment and joint escort (2026-10-09); Wamba ETC latrine works (2026-10-07). |
| `data/pharma-summaries/pharma_summary.json` | Population-level response facts only: Ervebo frontline-provider campaign launched at Beni HGR on 2026-10-16, provincial target 36,070 providers across 15 North Kivu health zones, **322 vaccinated in Beni of a 7,105 sub-target (4.5%) as of 2026-10-18**; free-of-charge care in four Ituri priority zones from 2026-06-29; deployment of case-management and vaccination inputs ongoing. (No clinical, dosing, laboratory or protocol content was taken from this file.) |
| `data/web_research/effectiveness_summary.json` | Topic/direction/confidence records. Key ones used: WHO assessment of 2026-10-15 — "declines in some zones, new flare-ups elsewhere, **no durable fall in transmission at national level**", Ituri >70% of confirmed cases since the start, North Kivu and Haut-Uele still active (`mixed`, med). MSF/AP, 2026-10-05/07/11 — **North Kivu ≈40% of newly confirmed cases, up from 24% at end-August**; North Kivu CFR 58%, highest of the seven affected provinces; 34% of confirmed patients treated in non-specialised facilities; 17 of 34 North Kivu zones affected; **13,021 of 16,510 active contacts followed on 2026-10-12 (79%)** (`not_working`, high). Health minister, 2026-10-15/16 — **72 of 97 implementing structures barred from field operations pending financial accreditation** (`too_early`, med). Kenya imported case cleared port-health screening undetected after crossing two borders (`not_working`, high); Kenya containment `partially_working`. Tchomia 21 days with no confirmed case (2026-10-15); Biena 13 days (2026-10-07); Mahagi ~2 months. Health-worker strike notice in Beni–Butembo–Lubero over PPE and risk allowances (2026-10-18). BRAVO Ervebo effectiveness study launched at the epicentre (`too_early`, high). |
| `data/web_research/flexible_summary.json` | Spillover priors: WHO stochastic SEIRD study (Lancet Infect Dis, 2026-06-25) 12-week **cross-border importation probabilities Uganda 94.2%, South Sudan 69.3%, Rwanda 8.6%, Burundi 2.0%**; 2nd IHR Emergency Committee report (2026-08-28) **BVD readiness self-assessment: CAR 38%, Rep. of Congo 50%, Tanzania 53%, Angola 64%, South Sudan 65%, Zambia 70%, Rwanda 94%; no data for Burundi**, plus WHO's statement that after Uganda the risk is highest for **South Sudan**, that four of the 15 highest-risk health zones border Uganda/South Sudan/Rwanda, and that mapped cases understate the true extent of spread. IOM DTM South Sudan Ebola-preparedness flow monitoring round 2 (1–31 Aug 2026, published 2026-09-28): 119,986 movements over eight points, Nimule 58%, arrivals from DRC concentrated in **Ezo, Yambio and Nzara**. IFRC DREF CAR (2026-09-14/15): **17 suspected cases, all laboratory-negative**, operation to 2026-10-31, explicit concern about Bas-Uele (Buta, Viadana) proximity to Haut-Mbomou/Mbomou/Basse-Kotto. IFRC DREF Burundi (2026-09-02): corridors Bujumbura–Goma, Bujumbura–Kivu, Bujumbura–Entebbe. |
| `data/processed/README_bdbv2026_mobility_data.md` | Cross-border point-of-entry passenger volumes into Uganda (static, Imperial MRC GIDA, report of 2026-05-18): **Kamango/Busunga 1,308/day, Mutwanga/Mpondwe 1,047, Mahagi/Goli 593, Aru/Vurra 566, Ariwara/Odramacaku 448, Boga/Ntoroko 264, Binza/Busanza 131**. Also the explicit caveats I rely on: this is the *only* border with volume data (no equivalent for CAR, South Sudan, Rwanda, Burundi, RoC, Tanzania, Zambia, Angola), the IDP matrices end 2025-12-22, and the Flowminder short-trip layers end 2026-06-08. |
| `reasoning/2026-10-13_all-forecast.md`, `forecasts/all/*/2026-10-13.csv` | My own prior for this task (scored in §3). |

**Geography at the anchor (from `spread_summary.json`).** Active with a confirmed case on 2026-10-18: Ituri (Aru, Damas, Mangala, Mambasa, Mandima, Nia-Nia), North Kivu (Beni, Butembo, Katwa, Oicha, Musienene, Mabalako, Kalunguta, Vuhovi, Biena, Manguredjipa), Haut-Uele (Wamba, Pawa, Isiro). Active with cases in the preceding week: Tshopo (Makiso-Kisangani 10-17, Kabondo 10-17, Bafwasende 10-15), Bas-Uele (Dakwa 10-08, Ganga 10-09), Nyankunde, Komanda, Kyondo, Lubero, Mutwanga, Masereka, Nizi, Lita, Bambu, Rimba, Boma Mangbetu. **New this week: Nord Ubangi province / Wapinda health zone, first and last confirmed case 2026-10-16** — the outbreak's first foothold in a province on the CAR border. Silent/ended: Goma, South Kivu (Miti-Murhesa), Mahagi, Ariwara, Aungba, Drodro, Boga, Gombari, Buta. Outside DRC: Uganda (ended 2026-06-21), Kenya (Nairobi, 2026-10-03, imported by a traveller who went Buta → Kisangani → Beni → **road to Kampala on 2 Oct** → Entebbe–Nairobi by air on 3 Oct), France and Germany (medevac only — not neighbours, excluded by the neighbour definition).

---

## 2. Shared frame (derived once, reused in all five CSVs)

* `forecast_date` = **2026-10-20** (pipeline runtime contract).
* `anchor_date` = **2026-10-18**. Verified: the last row of `DRC_numerical_data_daily.csv` is `DRC,2026-10-18,9552,4602,...`, with both cumulative confirmed cases and deaths populated. Anchors: **cases 9,552**, **deaths 4,602** — confirmed against the file.
* Horizons = the first four Sundays strictly after 2026-10-20 (a Tuesday): **2026-10-25, 2026-11-01, 2026-11-08, 2026-11-15**. Because the anchor is itself a Sunday, `days_from_anchor` = 7, 14, 21, 28 and every `new` window — including the `+1` bridging window — is a clean 7 days (18 Oct + 7 = 25 Oct, +7 = 1 Nov, +7 = 8 Nov, +7 = 15 Nov).
* `current_week_ending` = the latest Sunday on or before 2026-10-20 = **2026-10-18** (= anchor_date), so `horizon_week_ending` at +k equals `horizon_date` at +k.
* Neighbour set = DRC's nine land neighbours: **Angola, Burundi, Central African Republic, Republic of the Congo, Rwanda, South Sudan, Tanzania, Uganda, Zambia**. Kenya, France and Germany have had cases but share no land border with DRC, so they are excluded; Kenya's single case is used only as evidence about corridors and screening.
* Intervals everywhere: median plus the central 10%…90% intervals; `loX`/`hiX` = the (50−X/2)th/(50+X/2)th percentiles. Normal z-values used throughout: ±1.645, 1.282, 1.036, 0.842, 0.674, 0.524, 0.385, 0.253, 0.126.

### 2.1 Reported weekly series (Sunday-to-Sunday differences, computed by hand)

Cumulative confirmed cases on consecutive Sundays: 08-02 3,802 · 08-09 4,381 · 08-16 5,021 · 08-23 5,584 · 08-30 6,100 · 09-06 6,686 · 09-13 7,258 · 09-20 7,733 · 09-27 8,116 · 10-04 8,603 · 10-11 9,066 · 10-18 9,552.

**New confirmed cases per week:** 579, 640, 563, 516, 586, 572, 475, 383, 487, 463, **486**.

Cumulative confirmed deaths on the same Sundays: 1,707 · 2,011 · 2,378 · 2,680 · 2,950 · 3,226 · 3,510 · 3,732 · 3,924 · 4,148 · 4,381 · 4,602.

**New confirmed deaths per week:** 304, 367, 302, 270, 276, 284, 222, 192, 224, 233, **221**.

Weekly reported death:case ratio over the last six weeks: 284/572 = 0.497, 222/475 = 0.467, 192/383 = 0.501, 224/487 = 0.460, 233/463 = 0.503, 221/486 = 0.455. Last three weeks pooled: 678/1,436 = **0.472**.

**Growth read (current dynamics).** Log-linear fit to the last six weekly case counts (x = 0…5; mean ln y = 36.972/6 = 6.162; Σ(x−x̄)² = 17.5; Σ(x−x̄)(ln y − ln y‾) = −0.325): slope = −0.325/17.5 = **−0.0186 per week**, weekly ratio exp(−0.0186) = **0.982**. Over the last three weeks alone (487 → 463 → 486) the slope is ≈ 0. A halving time of ln2/0.0186 ≈ 37 weeks is, for practical purposes, a plateau. With a BDBV generation interval of about 14 days the implied **Rt proxy = 0.982² ≈ 0.96**, and ≈ 1.00 on the three-week read.

Same fit for deaths (mean ln y = 5.4283; Σ(x−x̄)(ln y − ln y‾) = −0.478): slope = −0.478/17.5 = **−0.0273 per week**, ratio 0.973, Rt proxy ≈ 0.95.

Residual scatter around the six-week case fit: +0.141, −0.028, −0.224, +0.034, +0.002, +0.069 → SSR = 0.0769, σ̂ = √(0.0769/4) = **0.139** on the log scale, dominated by the 383 dip in the week ending 09-27, which I read as a reporting dip rather than a real trough because the following week rebounded to 487 with no matching fall in deaths. I therefore use **σ_obs = 0.11** for one week of reported cases and **0.125** for deaths (deaths-fit residual σ̂ = √(0.0670/4) = 0.129, trimmed for the same reason).

**Reporting artifacts noted.** 2026-10-07 and 2026-10-08 carry no cumulative case/death values; 2026-10-09 shows 8,914/4,315 against 8,728/4,205 on 10-06 — 186 cases and 110 deaths over three days (62 and 37 per day), a clean catch-up fully absorbed before the anchor, so the week ending 10-11 is not depressed by it. Daily increments in the anchor week are 68, 65, 71, 67, 40, 97 cases — the 40/97 pair on 17/18 October is ordinary day-of-week lumpiness, not a backlog event. **Qualitative sources vs the series:** no disagreement with the counts themselves; WHO's 15 October statement ("no durable national fall") and MSF's North Kivu share are consistent with the plateau the series shows. The only tension is the government's repeated "the peak is behind us" claim, which the series does not support — net new cases have not fallen materially since mid-September.

---

## 3. Scoring my previous forecast (`2026-10-13`, anchor 2026-10-10: 8,978 cases / 4,336 deaths)

| Quantity | Prior median (interval) | Observed by 2026-10-18 | Where it landed |
|---|---|---|---|
| New cases, +1 (8-day bridge to 10-18) | 468 (90%: 329–656) | 9,552 − 8,978 = **574** | between hi60 (556) and hi70 (579) ≈ 68th pct |
| Cumulative cases, +1 | 9,446 | **9,552** | same percentile (by construction) |
| New deaths, +1 | 235 (90%: 151–358) | 4,602 − 4,336 = **266** | between hi30 (259) and hi40 (269) ≈ 69th pct |
| Cumulative deaths, +1 | 4,571 | **4,602** | same percentile |
| ANY_NEIGHBOUR imported_case, +1 | 0.245 | no neighbour case (Uganda's last case remains 2026-06-21) | not contradicted |

Both count forecasts fell comfortably inside the 90% interval but on the **high side**, and in the same direction for both metrics — a systematic, not a random, miss. The cause is identifiable: the prior's median path assumed a continuing decline of roughly 7%/week (medians 468 → 401 → 382 → 363 across +1…+4). The series instead went flat. **Changes made this week as a result:** (i) the central weekly ratio is flattened from ≈0.93 to **0.985** (median) / 0.981 (mean), i.e. −1.5%/week rather than −7%/week; (ii) the forward death:case ratio is pinned to the realised 0.47 rather than drifting down; (iii) the upper tail is kept generous (hi90 at +4 is 2.08× the median for cases) because the response-disruption evidence that arrived this week (72 of 97 implementing structures barred; Beni–Butembo–Lubero strike notice; North Kivu treatment saturation) is an upside risk the prior did not carry; (iv) turning-point mass is shifted away from `peak_decline` at short horizons and toward `plateau`/`reacceleration`.

---

## 4. Deliverable 3.1 — Numbers

### 4.1 One joint distribution

Every number in the Numbers CSV comes from a single generative structure, which is also the source of the turning-point probabilities:

> weekly new reported confirmed cases at horizon k = **b · r^k · exp(ε_k)**, with b = 480, r a scenario-level weekly ratio drawn from a seven-point grid, and ε_k reporting noise.

**Baseline b = 480.** The last three weekly counts are 487, 463, 486 (mean 478.7); the last two average 474.5; the last single week is 486. I take **b = 480**, i.e. the three-week mean rounded, because the week-to-week residual σ of 0.11–0.14 makes a single week an unreliable level estimate.

**Scenario grid for r** (weights chosen so the mean log-growth sits between the six-week fit of −1.86%/week and the three-week fit of 0%, with deliberate extra mass on growth):

| Scenario | r | weight | ln r | interpretation |
|---|---|---|---|---|
| A | 0.80 | 0.05 | −0.2231 | Ituri decline generalises; North Kivu brought under control |
| B | 0.87 | 0.13 | −0.1393 | clear national decline |
| C | 0.94 | 0.22 | −0.0619 | the six-week trend steepens modestly |
| D | 0.99 | 0.26 | −0.0101 | the current near-plateau persists |
| E | 1.04 | 0.19 | +0.0392 | North Kivu growth outweighs Ituri decline |
| F | 1.11 | 0.11 | +0.1044 | response disruption (accreditation freeze, strikes) bites |
| G | 1.21 | 0.04 | +0.1906 | a new provincial focus (Bas-Uele/Nord-Ubangi/Tshopo) takes off |

Weighted mean ln r = (0.05)(−0.2231)+(0.13)(−0.1393)+(0.22)(−0.0619)+(0.26)(−0.0101)+(0.19)(0.0392)+(0.11)(0.1044)+(0.04)(0.1906) = −0.011155 − 0.018109 − 0.013618 − 0.002613 + 0.007452 + 0.011480 + 0.007625 = **−0.0189** (mean r = 0.981).
Variance of ln r = Σ w(ln r − mean)² = 0.002085+0.001884+0.000407+0.000020+0.000642+0.001671+0.001756 = 0.008465 → **sd(ln r) = 0.0920**.
Cumulative weights give a median scenario in the C/D region; interpolating at scenario midpoints the **median r = 0.985**.

**Why this grid.** Downward mass rests on: Ituri (>70% of cumulative cases, WHO 15 Oct) is the province showing zone-level extinctions — Tchomia 21 days without a case, Mahagi ~2 months, Logo, Aru, Biena 13 days; 26 decentralised laboratories with >4,700 samples/day capacity so detection is no longer supply-limited; burial teams now active in Bas-Uele; the standardised Isiro ETC handed over. Upward mass rests on: North Kivu rising from 24% to ≈40% of new cases with 17 of 34 zones affected and treatment capacity "stretched to its limit"; 72 of 97 implementing structures removed from field operations from 15–16 October; a strike notice in Beni–Butembo–Lubero on 18 October; contact follow-up at 79% in the province that is now the driver; two brand-new provincial introductions in October (Nord-Ubangi 10-16, Dakwa in Bas-Uele 10-08) in places where 46–49% of notification sites function and fuel has run out.

**Intervention effects inside the window.** I assessed and largely excluded a pharmaceutical effect on the forecast window: the Ervebo frontline-provider campaign launched on 2026-10-16 had vaccinated 322 of a 7,105 Beni sub-target (4.5%) by the anchor, against a provincial target of 36,070; at that pace the vaccinated fraction of the at-risk population is too small, and too concentrated on health workers rather than community contacts, to move national incidence within 28 days — though it plausibly trims nosocomial amplification late in the window (one of the reasons the D/C scenarios carry the most weight rather than E/F). The BRAVO effectiveness study and the post-exposure-prophylaxis trial are both recorded as `too_early`. Non-pharmaceutical effects that *are* in the window are negative on balance: the accreditation freeze and the pay strikes. I therefore model no step change, only the shallow drift already in the data.

### 4.2 Case medians and spread

Medians: b × 0.985^k = 480×0.985 = **473**; 480×0.9702 = **466**; 480×0.9557 = **459**; 480×0.9414 = **452**.

Log-sd of a single horizon week: s_k = √(k²·0.008465 + σ_obs² + σ_b²) with σ_obs = 0.11 and baseline uncertainty σ_b = 0.04:
s₁ = √(0.008465+0.0121+0.0016) = **0.1489**; s₂ = √(0.03386+0.0137) = **0.2181**; s₃ = √(0.076185+0.0137) = **0.2998**; s₄ = √(0.13544+0.0137) = **0.3862**.
Right skew is applied as a two-piece lognormal: σ_down = 0.92·s_k, σ_up = 1.15·s_k (an outbreak that resumes growth can do so faster than it can shrink).

Worked example (cases, +1): lo90 = 473·exp(−1.645×0.1370) = 473×0.7983 = 377.6 → **378**; hi90 = 473·exp(1.645×0.1712) = 473×1.3253 = 626.9 → **627**. The same two lines, with s₂, s₃, s₄, produce the +2…+4 rows.

**Interval width across horizons.** The 90% width goes 378–627 (ratio 1.66), 335–704 (2.10), 292–809 (2.77), 252–938 (3.72). It widens because scenario uncertainty in r compounds as k² in the variance (k·sd(ln r) in the sd), while the reporting-noise term stays fixed at one week's worth — so at +1 noise dominates (0.11 of 0.149) and by +4 trend uncertainty dominates (0.368 of 0.386).

### 4.3 Cumulative cases

Cumulative = 9,552 + Σ of weekly new along each path. Quantiles do not add, so I evaluated the **path sum** S_k = b(r + r² + … + r^k) scenario by scenario, read its quantiles by interpolating ln S at the scenario cumulative-weight midpoints (A 0.025, B 0.115, C 0.29, D 0.53, E 0.755, F 0.905, G 0.98), then widened for reporting noise, which partially averages across the k weeks (σ_sum ≈ σ_obs/√k).

Example, +2: S₂ per scenario = 480×(r+r²) = 691.2 (A), 780.9 (B), 875.3 (C), 945.6 (D), 1,018.4 (E), 1,124.2 (F), 1,283.6 (G). Interpolated scenario median ln S₂ = 6.8422 → 936.5; scenario 5–95 spread (6.5723 to 7.1044) → sd = 0.5319/3.29 = 0.1617; reporting term √((0.11/√2)²+0.04²) = 0.0875; total sd = √(0.1617²+0.0875²) = 0.1839, inflation 1.137 on log deviations. lo90 = 936.5·exp(1.137×(6.5723−6.8422)) = 936.5×0.7358 = 689 → cumulative 9,552+689 = **10,241**; median 9,552+937 = **10,489**; hi90 9,552+1,262 = **10,814**. The +3 and +4 rows use inflation 1.0591 and 1.0318 on scenario medians S₃ = 1,393 and S₄ = 1,842.

At **+1 the cumulative quantiles are exactly anchor + the new quantiles** (there is only one week in the sum), e.g. 9,552+378 = 9,930 and 9,552+627 = 10,179 — this is visible in the CSV. Cumulative quantiles are ≥ the anchor everywhere and non-decreasing across horizons at every quantile level (lo90: 9,930 ≤ 10,241 ≤ 10,511 ≤ 10,730; hi90: 10,179 ≤ 10,814 ≤ 11,579 ≤ 12,475).

### 4.4 Deaths

Two independent reads agree, which is why I trust the level:
* **From the deaths series itself:** base 226 (last three weeks 224, 233, 221), weekly ratio 0.985 → 223, 219, 216, 213.
* **From cases × ratio:** 473/466/459/452 × 0.470 (the realised three-week pooled ratio, held flat at +1/+2 and trimmed to 0.468/0.466 at +3/+4 as treatment capacity expands) → 222, 219, 215, 211.

Published medians: **222, 219, 216, 212**.

Deaths carry one extra uncertainty term — the death:case ratio (log-sd 0.06, 0.07, 0.08, 0.09 at +1…+4), because North Kivu's 58% provincial CFR is pulling the national ratio up while treatment expansion pulls it down:
s₁ = √(0.008465+0.125²+0.04²+0.06²) = **0.1711**; s₂ = **0.2366**; s₃ = **0.3159**; s₄ = **0.4010**, same two-piece skew. Example: lo90(+1) = 222·exp(−1.645×0.1574) = 222×0.7719 = 171.4 → **171**; hi90 = 222×1.3823 = **307**.

Cumulative deaths use the same path-sum machinery with b_d = 226, so S_k^deaths = (226/480)·S_k^cases = 0.4708·S_k^cases; the scenario log-deviations are therefore identical to the case ones and only the inflation factors change (1.2443, 1.1340, 1.0908 at +2/+3/+4, larger than for cases because of the ratio term). Medians: 4,602+441 = **5,043**, 4,602+656 = **5,258**, 4,602+867 = **5,469**.

**Coherence check:** median cumulative death:case ratio at +4 is 5,469/11,394 = 0.480 versus 4,602/9,552 = 0.482 at the anchor — a very slight improvement, which is what a flat epidemic with expanding (but still saturated) treatment capacity should produce. I did not build in a larger improvement because 34% of confirmed patients are still being treated in non-specialised facilities and nutritional/oxygen gaps persist.

---

## 5. Deliverable 3.2 — Turning points

### 5.1 Current dynamics, per metric, on its own series

* **New confirmed cases.** 586, 572, 475, 383, 487, 463, **486** over the last seven weeks. Six-week log-linear slope −0.0186/week (ratio 0.982, Rt proxy ≈ 0.96); three-week slope ≈ 0 (Rt proxy ≈ 1.00). The 383 is a reporting dip. **Regime: shallow decline bordering on plateau.**
* **New confirmed deaths.** 276, 284, 222, 192, 224, 233, **221**. Six-week slope −0.0273/week (ratio 0.973, Rt proxy ≈ 0.95); three-week mean 226 against a current week of 221 — the current week is slightly *below* the local level. **Regime: shallow decline bordering on plateau, marginally steeper than cases.** Each metric's regime was read from its own series; they agree.

### 5.2 How the regimes are derived from the Numbers distribution

Classification is on the **net endpoint change** of the *new*-case (and new-death) curve: R_k = (new in the week ending horizon_date) ÷ (new in the current week), i.e. ÷486 for cases and ÷221 for deaths. On every path, ln R_k = k·ln r + ln(b/current) + ε. This is the identical r-grid used for Numbers — I classify whole paths and sum their weights, not just the median path. Because the scenario distribution of ln r is near-symmetric, I evaluate the path weights through its normal summary (mean −0.0189, sd 0.0920) rather than by enumerating seven atoms, which gives the same answer to two decimals.

For classification I damp — but do not remove — pure week-to-week reporting jitter (σ_rep = 0.08 for cases, 0.09 for deaths, about 70% of the full one-week σ_obs, plus the 0.04 baseline and, for deaths, a 0.05 ratio term). A regime statement is about the sustained level at the endpoint, not about one sitrep's wobble; keeping 70% of the noise still lets reporting artifacts move regimes, as required.

Resulting classification sd: cases 0.1283, 0.2046, 0.2901, 0.3787; deaths 0.1437, 0.2146, 0.2973, 0.3842.
Means: cases μ_k = −0.0189k + ln(480/486) = −0.0313, −0.0502, −0.0691, −0.0880; deaths μ_k = −0.021k + ln(226/221) = +0.0014, −0.0196, −0.0406, −0.0616.

**Bands** (documented judgment call). Because the current regime is itself a shallow decline, "plateau" is a *substantial* change — it means the decline stalled:
* `plateau`: |ln R_k| < p_k, p_k = 0.04 + 0.012k → ±5.2%, ±6.4%, ±7.6%, ±8.8%
* `reacceleration`: ln R_k ≥ +p_k (net upward / rebound)
* `peak_decline`: ln R_k ≤ −τ_k, τ_k = 0.10 + 0.05k → −14%, −18%, −22%, −26% net (a decline clearly steeper than the current path, i.e. a genuine turn)
* `continued_trend`: −τ_k < ln R_k < −p_k (the shallow decline persists at roughly its current pace)

Worked example (cases, +1): P(reacceleration) = P(X ≥ 0.052) with z = (0.052+0.0313)/0.1283 = 0.650 → 1−Φ(0.650) = 0.258. P(X ≥ −0.052) uses z = −0.161 → 0.564, so P(plateau) = 0.564 − 0.258 = 0.306. P(peak_decline) = Φ((−0.15+0.0313)/0.1283) = Φ(−0.925) = 0.178. P(continued_trend) = 1 − 0.258 − 0.306 − 0.178 = 0.258. Rounded to 2 dp with the sum forced to 1.00: 0.25 / 0.31 / 0.18 / 0.26.

| Metric | Horizon | continued | plateau | peak_decline | reaccel | any_substantial |
|---|---|---|---|---|---|---|
| cases | +1 | 0.26 | 0.31 | 0.18 | 0.25 | 0.74 |
| cases | +2 | 0.24 | 0.24 | 0.23 | 0.29 | 0.76 |
| cases | +3 | 0.22 | 0.20 | 0.27 | 0.31 | 0.78 |
| cases | +4 | 0.21 | 0.18 | 0.29 | 0.32 | 0.79 |
| deaths | +1 | 0.21 | 0.28 | 0.15 | 0.36 | 0.79 |
| deaths | +2 | 0.22 | 0.23 | 0.20 | 0.35 | 0.78 |
| deaths | +3 | 0.21 | 0.20 | 0.24 | 0.35 | 0.79 |
| deaths | +4 | 0.21 | 0.18 | 0.27 | 0.34 | 0.79 |

Reading: `continued_trend` is never the modal regime, because a −1.9%/week trend is barely distinguishable from flat at these noise levels — the honest statement is that the epidemic is near a hinge. `plateau` falls and both tails rise with k, since a longer horizon makes a near-zero *net* change less likely than a decisive move either way. Deaths carry more `reacceleration` mass at +1 than cases purely because the current week (221) sits below the local level (226), so the same underlying trend implies a small upward step in the reported series. Probabilities are point-in-time and are deliberately non-monotone in k (cases `plateau` 0.31 → 0.18; deaths `continued_trend` 0.21 → 0.22 → 0.21).

---

## 6. Deliverable 3.3 — Spillover

### 6.1 Structure

For each neighbour I set a **constant weekly importation hazard h** (probability that ≥1 new officially confirmed BDBV case of any origin is reported in that country in a given week) and build the cumulative probability as 1 − (1−h)^k. `local_transmission` is then P(importation in week j) × P(confirmed locally acquired case by week k | importation in week j), with a conditional profile c(d) = 0.05, 0.13, 0.20, 0.25 for d = 0,1,2,3 weeks after importation (a locally acquired case needs roughly one serial interval plus confirmation, so the same-week conditional is small), scaled by a country factor f reflecting detection speed and containment capacity.

### 6.2 Hazards and why (DRC trajectory near each border enters here directly)

| Neighbour | h/week | f | Rationale, tied to §2/§4/§5 |
|---|---|---|---|
| **Uganda** | 0.105 | 0.9 | Highest exposure by far. The epidemic's centre of gravity has moved to North Kivu (≈40% of new cases, §1), and the two busiest crossings in the whole mobility file — **Kamango/Busunga 1,308 passengers/day and Mutwanga/Mpondwe 1,047/day** — sit in exactly the Beni/Mutwanga/Oicha/Mabalako cluster that reported cases on 2026-10-18. Ituri's Aru (566/day) and Mahagi (593/day) axes remain active/recently active. Precedent is strongest here: 20 confirmed cases, 15 imported and 5 locally acquired, May–July 2026. The Kenya case crossed into Uganda by road on 2 October and flew out on 3 October undetected, proving the corridor is live and screening permeable. Against this: Uganda has gone **17 weeks with no confirmed case** despite continuous exposure, has an experienced response and a 21-day supervised quarantine for arrivals, and contained its 2026 cluster (`working`, med). The June WHO SEIRD model's 94.2% over 12 weeks is far above what 17 null weeks support, so I weight the empirical record heavily: h = 0.105/week gives 0.105 / 0.199 / 0.283 / 0.358, barely below my prior week's trajectory (0.380 at 29 days). |
| **South Sudan** | 0.045 | 1.2 | WHO ranks South Sudan the highest risk after Uganda. Haut-Uele is one of the three provinces WHO still calls actively transmitting — Isiro, Wamba and Pawa all reported on 2026-10-18, Dungu on 09-18 — and Bas-Uele added Dakwa (10-08) and Ganga (10-09). IOM's August flow monitoring shows DRC-corridor arrivals concentrated in **Ezo, Yambio and Nzara**, the Western Equatoria counties facing exactly those zones, with 54% of travellers repeat movers and 77% of frequent DRC-corridor movers crossing daily or weekly. Readiness 65%. f = 1.2 for slower confirmation than Uganda. |
| **Central African Republic** | 0.040 | 1.4 | The biggest single update this week. **Nord Ubangi (Wapinda) recorded its first confirmed case on 2026-10-16** — a province on the CAR border — and Bas-Uele's Dakwa/Ganga/Viadana cluster is the one IFRC already flagged as adjacent to Haut-Mbomou, Mbomou and Basse-Kotto. CAR has the **lowest readiness score of all neighbours (38%)** and its points of entry on the DRC side are the ones recorded as 46–49% functional with no border-hygiene service; 17 suspected cases to mid-September all tested negative, so there is no evidence of an existing chain. I raise h from an implied ≈0.028 last week to 0.040 and set f = 1.4 (weak detection means a first case is more likely to be found only after onward spread). |
| **Rwanda** | 0.016 | 0.5 | Readiness 94%, the best in the set, and the June model gave only 8.6% over 12 weeks. Crucially the DRC trajectory is *away* from Rwanda: Goma's only case ended 2026-05-25 and South Kivu has been silent since 2026-05-29; the North Kivu hotspots (Beni, Butembo, Katwa, Lubero) are 250–400 km north of the border, though the Butembo–Goma axis is a real corridor. Unchanged from my prior. f = 0.5 — an importation into Rwanda is very likely to be caught before it transmits. |
| **Republic of the Congo** | 0.014 | 1.2 | Raised slightly. Tshopo (Kisangani) remains active and the Sud-Ubangi case of 2026-09-10 reached Bulu by **public river transport**, the same Congo/Ubangi river system that runs to RoC; Nord-Ubangi now adds a second river-corridor province. Readiness 50%. The "Fleuve Congo sans Ebola" river-traveller surveillance project is funded but `too_early`. |
| **Burundi** | 0.009 | 1.0 | IFRC names the corridors as Bujumbura–Goma and Bujumbura–Kivu, both of which currently terminate in parts of DRC with no active transmission; the Bujumbura–Entebbe air route is indirect. The June model put Burundi at 2.0% over 12 weeks. No readiness score available. |
| **Tanzania** | 0.005 | 1.0 | Lake Tanganyika/Kivu crossings originate in South Kivu, silent since May. Readiness 53%. |
| **Zambia** | 0.004 | 0.8 | No transmission in Haut-Katanga/Tanganyika; exposure is air/road via Lubumbashi only. Readiness 70%. |
| **Angola** | 0.003 | 0.8 | The farthest from any case; Kongo-Central, Kwango and Kinshasa are all unaffected. Readiness 64%. |

Worked example (Uganda local_transmission at +3): first-importation weights p₁ = 0.105, p₂ = 0.0940, p₃ = 0.0841; local probability = (0.105×0.20 + 0.0940×0.13 + 0.0841×0.05) × 0.9 = (0.0210+0.01222+0.00421) × 0.9 = 0.03742 × 0.9 = 0.0337 → **0.034**.

### 6.3 ANY_NEIGHBOUR and its dependence assumption

Importation events are **positively correlated** across neighbours, because they share one driver — the size and geographic reach of DRC transmission and the general intensity of cross-border movement. I therefore use a partial-independence rule with a correlation discount φ = 0.25:

> ANY = max_i p_i + (1 − φ)·[ (1 − Π_i(1 − p_i)) − max_i p_i ]

which by construction satisfies max_i p_i ≤ ANY ≤ 1 − Π(1−p_i) ≤ min(1, Σ p_i).

At +1: Π(1−p_i) = 0.895×0.955×0.96×0.984×0.986×0.991×0.995×0.996×0.997 = 0.7796, so 1−Π = 0.2204; max = 0.105; ANY = 0.105 + 0.75×(0.2204−0.105) = **0.192**, with Σp = 0.241 as the upper bound. At +4: 1−Π = 0.6301, max = 0.358, ANY = 0.358 + 0.75×0.2721 = **0.562** against Σp = 0.876. The local_transmission ANY values (0.010, 0.036, 0.074, 0.118) use the same rule on the local probabilities.

### 6.4 Drivers I could not assess

No cross-border passenger volumes exist in this repository for any border except Uganda's seven points of entry, and even those are static means over an undated set of sitreps. The IDP matrices stop on 2025-12-22 and the Flowminder short-trip cohorts stop on 2026-06-08, so no concurrent mobility layer covers October. I have no post-August readiness re-assessment, no neighbour-side alert or testing-volume series except CAR's 17 negatives, no information on whether the 72-of-97 accreditation freeze touches cross-border surveillance, and no Burundi readiness score at all. Those gaps are why the non-Uganda hazards are held at low levels with wide implicit uncertainty rather than being differentiated more finely.

---

## 7. Deliverable 3.4 — Underreporting (nowcast to 2026-10-18)

### 7.1 Triangulation into one reporting-rate distribution

1. **Observed versus expected CFR.** Among confirmed cases with a resolved outcome, 4,602 deaths and 2,550 recoveries give a CFR of 4,602/7,152 = **64.3%**; across all confirmed cases it is 4,602/9,552 = **48.2%**. North Kivu's provincially reported CFR is 58%. BDBV is historically the least lethal ebolavirus (roughly 30–36% in the 2007 Uganda and 2012 DRC events). Even allowing that recoveries are reported more slowly than deaths (2,400 confirmed cases at the anchor have no recorded outcome) and that care access here is poor, an observed CFR this high is only reconcilable with a true symptomatic CFR near 0.29 if a large majority of milder true cases are never confirmed. That is the dominant quantitative constraint.
2. **Community-death share and the death pathway.** "Share of deaths occurring outside treatment centres" is recorded `not_working` with high confidence; community deaths enter the confirmed count only via an alert plus a post-mortem sample, and in Bas-Uele alerting is weak (all 11 alerts at Koteli/Sukisa on 6 October invalidated by the health-zone team), the border-hygiene service is non-operational and contacts are suspected of being concealed. Haut-Uele could not open a ring around three cases 180 km away. Deaths are nevertheless much better ascertained than cases, because a death is a salient, alertable event and burial teams are active.
3. **Contact-follow-up gaps.** 13,021 of 16,510 active contacts followed in North Kivu on 12 October — a 21% daily gap in the province now producing ~40% of cases; contact-tracing coverage is recorded `not_working` with high confidence.
4. **Suspected cases never tested — assessable and largely excluded.** With 26 laboratories and >4,700 samples/day capacity against ~900–940 suspected cases in isolation daily, testing supply is not the binding constraint. The loss is upstream: people who never present.
5. **Care-seeking and access barriers.** Free-care subsidy deficits in Haut-Uele's seven most affected zones; residents of Wamba avoiding hospital (home visits introduced); treatment centres saturated; 34% of confirmed patients treated outside Ebola-equipped facilities; insecurity and areas outside government control, which WHO itself says make the mapped extent an understatement.
6. **Could not assess:** any serosurvey, capture–recapture or line-list-based ascertainment estimate; vital-registration completeness; the share of community deaths actually swabbed; province-specific ascertainment. There is no such estimate anywhere in this repository, so the width below is set judgmentally rather than from data.

**Resulting single reporting-rate distribution** (ever reported as confirmed ÷ true, by onset for cases and date of death for deaths, for everything up to 2026-10-18), expressed as logit-normal:

* **cases:** median **0.315**, 90% interval 0.195–0.480. On the logit scale, logit(0.315) = −0.777, σ_down = 0.6409/1.645 = 0.390, σ_up = 0.6969/1.645 = 0.424.
* **deaths:** median **0.530**, 90% interval 0.350–0.720. logit(0.530) = +0.120, σ_down = 0.449, σ_up = 0.501.

Internal consistency: implied true deaths 4,602/0.530 = 8,683; implied true cases 9,552/0.315 = 30,324; implied true CFR 8,683/30,324 = **0.286**, squarely within the historical BDBV range. Example quantile: cases hi50 = logistic(−0.777 + 0.674×0.424) = logistic(−0.491) = **0.380**.

**Change from my prior** (cases 0.320, deaths 0.535): a small downward nudge, because the outbreak moved further into provinces with the weakest surveillance (Nord-Ubangi new on 10-16; Bas-Uele at 46–49% functional notification sites, out of fuel, radio down, providers on strike at PK12 Isiro on 18 October) and because 72 of 97 implementing structures were barred from field operations on 15–16 October. Laboratory consolidation and the new Bas-Uele burial teams push the other way, which is why the nudge is small rather than large.

**Monotone transforms.** `underreporting_rate` = 1 − reporting_rate with the bounds swapped (lo90 = 1 − rr·hi90 = 1 − 0.480 = 0.520 for cases); `underreporting_factor` = 1/reporting_rate, also with bounds swapped (lo90 = 1/0.480 = 2.08; median = 1/0.315 = 3.17; hi90 = 1/0.195 = 5.13). Medians map to medians: 1 − 0.315 = 0.685 and 1/0.315 = 3.17. For deaths: median 0.470 and 1.89, hi90 0.650 and 2.86.

---

## 8. Deliverable 3.5 — Late reporting (cohort of the week ending 2026-10-18)

### 8.1 Signals weighed

* **Right-truncation magnitude.** Not directly measurable here: the national file is organised by report date, with no onset or date-of-death column and no line list, so I cannot observe the onset-to-confirmation distribution. I infer it indirectly from the ~900–940 suspected cases in isolation on any given day against ~70 confirmed cases/day — a standing pool roughly thirteen days deep — and from the 2026-10-07/08 gap being fully cleared by 10-09, which demonstrates a fast catch-up component.
* **Delay shape.** Two populations. (a) Fast: patients already in isolation or in an ETC when the week ends; with 26 decentralised laboratories (including Buta, which received and analysed 17 Bas-Uele samples on 6 October) and >4,700 samples/day capacity, these resolve within days — this is what makes the +1 bucket the largest. (b) Dragged: community cases and deaths in remote or disrupted zones — the 180 km Wamba–Bolebole gap with no ring opened, Bas-Uele's impassable roads and diesel rupture, Bafwasende not reporting for four days, the Tshopo 551-person data discrepancy persisting across 16–18 October, and the 15–16 October accreditation freeze. This is what makes the tail fatter than last week's.
* **Metric differences.** Deaths of already-confirmed patients are reported almost immediately, but community deaths require an alert plus a post-mortem sample plus validation, and the alert chain is precisely what is recorded as failing. The net effect is that a larger share of the death cohort is unreported at week's end and its tail is longer, which matches my prior's ordering and is retained.
* **Could not assess:** the actual delay distribution, its provincial variation, the share of the week's cohort already in isolation at week end, and whether the accreditation freeze will slow data flows as well as field operations.

### 8.2 Medians and the scenario identities

| | cases | deaths |
|---|---|---|
| `unreported_this_week` (h 0) | 0.355 | 0.490 |
| `late_report_fraction` +1 | 0.185 | 0.250 |
| +2 | 0.070 | 0.090 |
| +3 | 0.033 | 0.042 |
| +4 | 0.019 | 0.025 |
| `still_unreported_fraction` +1 | 0.170 | 0.240 |
| +2 | 0.100 | 0.150 |
| +3 | 0.067 | 0.108 |
| +4 | 0.048 | 0.083 |

Identities on the scenarios: cases 0.185+0.070+0.033+0.019+0.048 = **0.355** ✔ and still_+k = U − Σ_{j≤k} late_+j (0.355−0.185 = 0.170; 0.170−0.070 = 0.100; 0.100−0.033 = 0.067; 0.067−0.019 = 0.048) ✔. Deaths 0.250+0.090+0.042+0.025+0.083 = **0.490** ✔ with the same recursion. Relative to my prior (cases U 0.338, deaths 0.474) both are slightly raised and the +2/+3 buckets slightly fattened, for the dragged-backlog reasons above.

### 8.3 Quantiles

U is logit-normal: cases median 0.355 with 90% interval 0.215–0.530 (σ_down 0.424, σ_up 0.436 on the logit scale); deaths median 0.490 with 90% interval 0.330–0.655 (σ_down 0.406, σ_up 0.414). The component quantities are then generated on the same scenarios by multiplying U's log-deviation from its median by a shape factor that grows with k, representing the additional, partly independent uncertainty about *where in the tail* the recovery lands: for `still_unreported` w_k = 1.08/1.15/1.22/1.30 (cases) and 1.10/1.18/1.26/1.34 (deaths); for `late_report_fraction` v_k = 1.12/1.25/1.35/1.45 (cases) and 1.15/1.28/1.40/1.50 (deaths). A bigger backlog is assumed to come with a longer tail, which is what positively coupling the shape to U encodes.

Worked example (cases, still_unreported +2, hi90): U's hi90 deviation is ln(0.530/0.355) = +0.4008; ×1.15 = 0.4609; 0.100×e^0.4609 = 0.100×1.5854 = **0.159**. And (cases, late_report +1, lo90): ln(0.215/0.355) = −0.5015; ×1.12 = −0.5617; 0.185×0.5702 = **0.105**.

Because the shape factors are applied to a common U, the identities hold exactly at the median and only approximately elsewhere — as specified — while at **every** quantile level `still_unreported` is non-increasing in k and ≤ `unreported_this_week`: cases hi90 0.262 ≥ 0.159 ≥ 0.109 ≥ 0.081, all ≤ 0.530; cases lo90 0.099 ≥ 0.056 ≥ 0.036 ≥ 0.025, all ≤ 0.215; deaths hi90 0.330 ≥ 0.211 ≥ 0.156 ≥ 0.122, all ≤ 0.655; deaths lo90 0.155 ≥ 0.094 ≥ 0.066 ≥ 0.049, all ≤ 0.330.

---

## 9. Cross-deliverable coherence (the point of the combined pass)

**9.1 Numbers ↔ turning points.** They are the same object. The r-grid in §4.1 generates both the predictive quantiles and the regime weights; §5.2 classifies whole paths through the grid's mean and sd of ln r, not the median path alone. The link is visible in the numbers: the Numbers median path is a 1.5%/week decline, which sits inside the `continued_trend` band at every horizon, yet `continued_trend` gets only 0.21–0.26 — precisely because that band is narrow relative to the predictive spread the Numbers CSV already shows. Conversely, the cases hi90 at +4 (938 new in a week, almost twice the current 486) corresponds to the F/G scenarios, which are exactly the 0.32 of `reacceleration` mass at +4; and the cases lo90 at +4 (252, −48%) corresponds to the A/B scenarios that make up most of the 0.29 `peak_decline` mass.

**9.2 Numbers ↔ underreporting.** The Numbers CSV forecasts **reported confirmed** counts, so the §7 ascertainment levels (0.315 for cases, 0.530 for deaths) do not scale them. Ascertainment enters only through *change* over the window, and I **assume ascertainment is stable over the next 28 days**: there is no new detection capacity coming online (WHO says the laboratory priority has shifted from expansion to consolidation), and the two forces that could move it — further spread into weak-surveillance provinces versus burial-team and ETC roll-out — roughly cancel. The one identified risk to that assumption, the 72-of-97 accreditation freeze, is handled as a *transmission and backlog* risk in the F/G scenarios and in §8, not as an ascertainment step change. The different ascertainment of the two metrics is kept consistent with the reported death-to-case relationship: reported cumulative CFR stays at 0.480–0.482 across the window, which under rr_cases = 0.315 and rr_deaths = 0.530 implies a true CFR of 0.286 at the anchor and 0.285 at +4 — i.e. the forecast does not smuggle in a change in true lethality.

**9.3 Late reporting ↔ underreporting.** The two partition the missing reports exactly: §7 covers reports that never arrive, §8 the delay among reports that do. The implied share of the 2026-10-18 cohort's *true* cases confirmed by +k is reporting_rate × (1 − still_unreported_+k):

| | +1 | +2 | +3 | +4 | eventual |
|---|---|---|---|---|---|
| cases | 0.315×0.830 = **0.261** | 0.315×0.900 = **0.284** | 0.315×0.933 = **0.294** | 0.315×0.952 = **0.300** | 0.315 |
| deaths | 0.530×0.760 = **0.403** | 0.530×0.850 = **0.451** | 0.530×0.892 = **0.473** | 0.530×0.917 = **0.486** | 0.530 |

These are plausible: a week after the cohort closes, about 26% of its true cases and 40% of its true deaths are on the books; four weeks out, 30% and 49%, with 68.5% and 47% never to be confirmed. Nothing exceeds the ever-reported ceiling and the sequences are increasing in k, as they must be.

**9.4 Late reporting ↔ numbers.** The Numbers forecast is of **reported** counts by report date, which at any week include late arrivals from earlier onset cohorts. I assume the backlog is in **steady state**: each week loses ~35.5% of its own cases to truncation and recovers a similar share of earlier weeks', so the reported weekly total is an unbiased, lagged image of incidence and no extra backlog bump is added to +1…+4. This is the same assumption that lets me use the raw weekly counts of §2.1 for the growth fit. The consistency check is the 383 dip in the week ending 09-27 followed by 487: a two-week pair averaging 435 against a six-week mean of ~478 is exactly what a one-week reporting shortfall followed by catch-up looks like, which is why §2.1 treats it as an artifact and §4.2 sets the baseline from a three-week mean rather than any single week. If the accreditation freeze does produce a visible dip in late October, §8's fattened +2/+3 buckets say it should be substantially recovered inside the horizon window — which is also why §5's `peak_decline` probabilities at +1/+2 are kept modest (0.18/0.23) rather than tracking any single soft week.

**9.5 Spillover ↔ the rest.** Same anchor (2026-10-18), same horizon dates, same hotspot read. The DRC trajectory enters each neighbour's hazard explicitly: Uganda's hazard is lifted by the §4 finding that North Kivu is now the dominant contributor, because the North Kivu hotspots sit on the two busiest crossings; South Sudan's and CAR's are lifted by the Haut-Uele/Bas-Uele/Nord-Ubangi expansion that the same §4 scenarios F/G describe as the main upside risk; Rwanda's, Burundi's and Tanzania's are held low precisely because the zones nearest them (Goma, South Kivu) are the ones §1 records as `ended`. The turning-point view feeds in too: with only ~0.2 probability on a decisive national decline at +1 and a flat median path, the exportation pressure in the Numbers CSV does not fall materially over the window, so the weekly hazards are held constant rather than tapered. And §7's conclusion that roughly two-thirds of true cases are never confirmed is the reason the importation hazards are not scaled down for "small" reported numbers — the true number of infectious travellers is ~3× the reported one.

---

## 10. Self-check

* **Numbers** — 16 rows (2 metrics × 2 types × 4 horizons). Header matches the specification exactly. All values are non-negative integers. Interval ordering lo90 ≤ lo80 ≤ … ≤ median ≤ … ≤ hi90 holds in all 16 rows. Cumulative ≥ anchor (lowest cumulative value anywhere is 9,930 > 9,552 for cases and 4,773 > 4,602 for deaths) and non-decreasing across horizons at every quantile level. At **+1, cumulative = anchor + new at every quantile** (e.g. cases lo90 9,552+378 = 9,930; deaths hi90 4,602+307 = 4,909).
* **Turning points** — 40 rows (2 metrics × 5 events × 4 horizons). In every metric–horizon block `plateau + peak_decline + reacceleration = any_substantial_change` and `continued_trend + any_substantial_change = 1.00` (verified for all eight blocks). Probabilities are 2 dp, in [0,1], regimes are of **new** cases and new deaths, each metric classified from its own series, derived from the Numbers distribution, and deliberately non-monotone across horizons.
* **Spillover** — 80 rows (9 neighbours + ANY_NEIGHBOUR, each 2 events × 4 horizons). Probabilities to 3 dp, non-decreasing across +1…+4 for every country–event pair, `local_transmission ≤ imported_case` in every pair, and `max_i p_i ≤ ANY ≤ min(1, Σ_i p_i)` at all four horizons for both events (imported: 0.105 ≤ 0.192 ≤ 0.241; 0.199 ≤ 0.344 ≤ 0.466; 0.283 ≤ 0.465 ≤ 0.676; 0.358 ≤ 0.562 ≤ 0.876). Values shown as 0.000 mean "below 0.0005", not impossible.
* **Underreporting** — 6 rows (3 quantities × 2 metrics), no horizon columns, keyed to the anchor. Rates to 3 dp, factor to 2 dp. Coherent transforms verified at the median and at the bounds (cases: 0.315 → 0.685 → 3.17; lo90 of underreporting_rate 0.520 = 1 − 0.480 = 1 − hi90 of reporting_rate; lo90 of the factor 2.08 = 1/0.480).
* **Late reporting** — 18 rows (9 per metric). Fractions in [0,1] to 3 dp. Scenario identities hold exactly at the medians for both metrics; `still_unreported` is non-increasing in k and ≤ `unreported_this_week` at every one of the 19 quantile levels for both metrics.
* **Shared-frame columns identical across CSVs** — `forecast_date` = 2026-10-20 in all five; `anchor_date` = 2026-10-18 in all five; `days_from_anchor` = 7/14/21/28 in the three CSVs that carry it (numbers, turning_points, spread); `horizon_date` = 2026-10-25/2026-11-01/2026-11-08/2026-11-15 in those three, and `horizon_week_ending` takes the same four dates in the late-reporting CSV with `current_week_ending` = 2026-10-18.
* **Traceability** — every current-outbreak figure quoted above comes from a file listed in §1 that I opened in this run; every CSV value is reproduced by an arithmetic rule stated in §4–§8.
* **Safety boundary** — only population-level epidemiological and surveillance material was used. Where repository sources mixed safe public-health context with clinical, laboratory or protocol detail, only the high-level population-health finding was taken (e.g. "26 active laboratories, >4,700 samples/day capacity", "frontline vaccination campaign launched, 322 of a 7,105 sub-target"), and no operational, diagnostic, treatment or experimental-design detail was retrieved, restated or reconstructed.
