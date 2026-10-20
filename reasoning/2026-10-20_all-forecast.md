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
| `data/context-summaries/context_summary.json` | October surveillance/health-system/access entries: 26 active laboratories and >4,700 samples/day capacity as of 2026-10-04; Bas-Uele points of entry 19–20 of 41 functional (46.3–48.8%), 0 of 11 PoEs reinforced, PNHF non-operational, fuel rupture (2026-10-07), contacts suspected concealed (2026-10-07), Dingila community radio down; Haut-Uele 180 km Wamba–Bolebole gap so no ring opened around three cases (2026-10-09), Pawa ETC with no fence/one latrine (2026-10-17), free-care subsidy deficit in the seven most affected zones (2026-10-16/17); Tshopo vaccination data discrepancy of 551 and Bafwasende not reporting for four days (2026-10-16/17/18); Oicha displacement camps (2026-10-15); Carl Becker hospital, North Kivu, 16 confirmed cases incl. one provider (2026-10-15); Ituri inpatient census 377 → 371 → 382 → 418 on 15–18 October; drivers' protest at the Mudzi Bala control point (2026-10-18). |
| `data/npi-summaries/npi_summary.json` | October non-pharmaceutical actions: four safe-and-dignified-burial teams trained at Buta, three activated (2026-10-05); Isiro standardised ETC handed over (2026-10-08); Dakwa security assessment and joint escort (2026-10-09); Wamba ETC latrine works (2026-10-07). |
| `data/pharma-summaries/pharma_summary.json` | Population-level response facts only: Ervebo frontline-provider campaign launched at Beni HGR on 2026-10-16, provincial target 36,070 providers across 15 North Kivu health zones, **322 vaccinated in Beni of a 7,105 sub-target (4.5%) as of 2026-10-18**; free-of-charge care in four Ituri priority zones from 2026-06-29; deployment of case-management and vaccination inputs ongoing. (No clinical, dosing, laboratory or protocol content was taken from this file.) |
| `data/web_research/effectiveness_summary.json` | Topic/direction/confidence records. Key ones used: WHO assessment of 2026-10-15 — "declines in some zones, new flare-ups elsewhere, **no durable fall in transmission at national level**", Ituri >70% of confirmed cases since the start, North Kivu and Haut-Uele still active (`mixed`, med). MSF/AP, 2026-10-05/07/11 — **North Kivu ≈40% of newly confirmed cases, up from 24% at end-August**; North Kivu CFR 58%, highest of the seven affected provinces; 34% of confirmed patients treated in non-specialised facilities; 17 of 34 North Kivu zones affected; **13,021 of 16,510 active contacts followed on 2026-10-12 (79%)** (`not_working`, high). Health minister, 2026-10-15/16 — **72 of 97 implementing structures barred from field operations pending financial accreditation** (`too_early`, med). Kenya imported case cleared port-health screening undetected after crossing two borders (`not_working`, high); Kenya containment `partially_working`. Tchomia 21 days with no confirmed case (2026-10-15); Biena 13 days (2026-10-07); Mahagi ~2 months. Health-worker strike notice in Beni–Butembo–Lubero over PPE and risk allowances (2026-10-18). BRAVO Ervebo effectiveness study launched at the epicentre (`too_early`, high). |
| `data/web_research/flexible_summary.json` | Spillover priors: WHO stochastic SEIRD study (Lancet Infect Dis, 2026-06-25) 12-week **cross-border importation probabilities Uganda 94.2%, South Sudan 69.3%, Rwanda 8.6%, Burundi 2.0%**; 2nd IHR Emergency Committee report (2026-08-28) **BVD readiness self-assessment: CAR 38%, Rep. of Congo 50%, Tanzania 53%, Angola 64%, South Sudan 65%, Zambia 70%, Rwanda 94%; no data for Burundi**, and WHO's statement that after Uganda the risk is highest for **South Sudan**, that four of the 15 highest-risk health zones border Uganda/South Sudan/Rwanda, and that mapped cases understate the true extent of spread. IOM DTM South Sudan Ebola-preparedness flow monitoring round 2 (1–31 Aug 2026, published 2026-09-28): 119,986 movements over eight points, Nimule 58%, arrivals from DRC concentrated in **Ezo, Yambio and Nzara**. IFRC DREF CAR (2026-09-14/15): **17 suspected cases, all laboratory-negative**, operation to 2026-10-31, and explicit concern about Bas-Uele (Buta, Viadana) proximity to Haut-Mbomou/Mbomou/Basse-Kotto. IFRC DREF Burundi (2026-09-02): corridors Bujumbura–Goma, Bujumbura–Kivu, Bujumbura–Entebbe. |
| `data/processed/README_bdbv2026_mobility_data.md` | Cross-border point-of-entry passenger volumes into Uganda (static, Imperial MRC GIDA, report of 2026-05-18): **Kamango/Busunga 1,308/day, Mutwanga/Mpondwe 1,047, Mahagi/Goli 593, Aru/Vurra 566, Ariwara/Odramacaku 448, Boga/Ntoroko 264, Binza/Busanza 131**. Also the explicit caveats: this is the *only* border with volume data (no equivalent for CAR, South Sudan, Rwanda, Burundi, RoC, Tanzania, Zambia, Angola), the IDP matrices end 2025-12-22, and the Flowminder short-trip layers end 2026-06-08. |
| `reasoning/2026-10-13_all-forecast.md`, `forecasts/all/*/2026-10-13.csv` | My own prior for this task (scored in §3). |

**Geography at the anchor (from `spread_summary.json`).** Active with a confirmed case on 2026-10-18: Ituri (Aru, Damas, Mangala, Mambasa, Mandima, Nia-Nia), North Kivu (Beni, Butembo, Katwa, Oicha, Musienene, Mabalako, Kalunguta, Vuhovi, Biena, Manguredjipa), Haut-Uele (Wamba, Pawa, Isiro). Active with cases in the preceding week: Tshopo (Makiso-Kisangani 10-17, Kabondo 10-17, Bafwasende 10-15), Bas-Uele (Dakwa 10-08, Ganga 10-09), Nyankunde, Komanda, Kyondo, Lubero, Mutwanga, Masereka, Nizi, Lita, Bambu, Rimba, Boma Mangbetu. **New this week: Nord Ubangi province / Wapinda health zone, first and last confirmed case 2026-10-16** — the outbreak's first foothold in a province on the CAR border. Silent/ended: Goma, South Kivu (Miti-Murhesa), Mahagi, Ariwara, Aungba, Drodro, Boga, Gombari, Buta. Outside DRC: Uganda (ended 2026-06-21), Kenya (Nairobi, 2026-10-03, imported by a traveller who went Buta → Kisangani → Beni → **road to Kampala on 2 Oct** → Entebbe–Nairobi by air on 3 Oct), France and Germany (medevac only — not neighbours, excluded by the neighbour definition).

---

## 2. Shared frame (derived once, reused in all five CSVs)

* `forecast_date` = **2026-10-20** (pipeline runtime contract).
* `anchor_date` = **2026-10-18**. Verified: line 151 of `DRC_numerical_data_daily.csv` is the last row, `DRC,2026-10-18,9552,4602,...`, with both cumulative confirmed cases and deaths populated. Anchors: **cases 9,552**, **deaths 4,602** — confirmed against the file.
* Horizons = the first four Sundays strictly after 2026-10-20 (a Tuesday): **2026-10-25, 2026-11-01, 2026-11-08, 2026-11-15**. Because the anchor is itself a Sunday, `days_from_anchor` = 7, 14, 21, 28 and every `new` window — including the `+1` bridging window — is a clean 7 days. Verified by counting: 18 Oct + 7 = 25 Oct, +7 = 1 Nov, +7 = 8 Nov, +7 = 15 Nov.
* `current_week_ending` = latest Sunday on or before 2026-10-20 = **2026-10-18** (= anchor_date), so `horizon_week_ending` at +k equals `horizon_date` at +k.
* Neighbour set = DRC's nine land neighbours: **Angola, Burundi, Central African Republic, Republic of the Congo, Rwanda, South Sudan, Tanzania, Uganda, Zambia**. Kenya, France and Germany have had cases but share no land border with DRC, so they are excluded (Kenya's single case is used only as evidence about corridors and screening).
* Intervals everywhere: median plus the central 10%…90% intervals; `loX`/`hiX` = the (50−X/2)th/(50+X/2)th percentiles.

### 2.1 Reported weekly series (Sunday-to-Sunday differences, computed by hand)

Cumulative confirmed cases on consecutive Sundays: 08-02 3,802 · 08-09 4,381 · 08-16 5,021 · 08-23 5,584 · 08-30 6,100 · 09-06 6,686 · 09-13 7,258 · 09-20 7,733 · 09-27 8,116 · 10-04 8,603 · 10-11 9,066 · 10-18 9,552.

**New confirmed cases per week:** 579, 640, 563, 516, 586, 572, 475, 383, 487, 463, **486**.

Cumulative confirmed deaths on the same Sundays: 1,707 · 2,011 · 2,378 · 2,680 · 2,950 · 3,226 · 3,510 · 3,732 · 3,924 · 4,148 · 4,381 · 4,602.

**New confirmed deaths per week:** 304, 367, 302, 270, 276, 284, 222, 192, 224, 233, **221**.

Weekly reported death:case ratio over the last six weeks: 284/572 = 0.497, 222/475 = 0.467, 192/383 = 0.501, 224/487 = 0.460, 233/463 = 0.503, 221/486 = 0.455. Last three weeks pooled: 678/1,436 = **0.472**.

**Growth read.** Log-linear fit to the last six weekly case counts (x = 0…5, mean ln = 36.972/6 = 6.162, Σ(x−x̄)² = 17.5, Σ(x−x̄)(ln y − ln y‾) = −0.325): slope = −0.325/17.5 = **−0.0186 per week**, i.e. a weekly ratio of exp(−0.0186) = **0.982**. Over the last three weeks alone (487 → 463 → 486) the slope is ≈ 0. Doubling/halving time at −1.86%/week is a halving time of ln2/0.0186 ≈ 37 weeks — i.e. essentially a plateau. With a BDBV generation interval of about 14 days, the implied **Rt proxy = 0.982² ≈ 0.96**, and ≈1.00 on the three-week read.

Same fit for deaths (mean ln = 5.4283, Σ(x−x̄)(ln y − ln y‾) = −0.478): slope = −0.478/17.5 = **−0.0273 per week**, ratio 0.973.

Residual scatter around the six-week case fit: +0.141, −0.028, −0.224, +0.034, +0.002, +0.069 → SSR = 0.0769, σ̂ = √(0.0769/4) = **0.139** on the log scale, dominated by the 383 dip in the week ending 09-27 (which I read as a reporting dip, not a real trough, because the following week rebounded to 487 with no corresponding fall in deaths). I use **σ_obs = 0.11** for cases and **0.125** for deaths as the one-week reported-count noise.

**Reporting artifacts noted.** 2026-10-07 and 2026-10-08 carry no cumulative case/death values; 2026-10-09 shows 8,914/4,315 against 8,728/4,205 on 10-06, i.e. 186 cases and 110 deaths over three days (62 and 37 per day) — a clean catch-up, fully absorbed before the anchor, so the week ending 10-11 is not depressed by it. Daily increments in the anchor week are 68, 65, 71, 67, 40, 97 (cases) — the 40/97 pair on 17/18 October is ordinary day-of-week lumpiness, not a backlog event.
