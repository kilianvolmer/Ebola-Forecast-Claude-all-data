# DRC — 2026 Bundibugyo (BDBV) outbreak: consolidated five-deliverable forecast

**forecast_date:** 2026-11-03 (UTC) · **information cutoff:** 2026-11-03T00:00:00Z
**country forecast:** DRC only (neighbours enter only through the spillover deliverable)
**anchor_date:** 2026-10-31 · **anchor cases:** 10,467 · **anchor deaths:** 5,103
**current_week_ending (late reporting):** 2026-11-01
**horizons +1..+4:** 2026-11-08 / 2026-11-15 / 2026-11-22 / 2026-11-29
**days_from_anchor:** 8 / 15 / 22 / 29

| Deliverable | Path | Rows |
|---|---|---|
| Numbers | `forecasts/all/numbers/2026-11-03.csv` | 16 |
| Turning points | `forecasts/all/turning_points/2026-11-03.csv` | 40 |
| Spillover | `forecasts/all/spread/2026-11-03.csv` | 80 |
| Underreporting | `forecasts/all/underreporting/2026-11-03.csv` | 6 |
| Late reporting | `forecasts/all/future_underreporting/2026-11-03.csv` | 18 |

All arithmetic below was done by hand; no code was executed.

---

## 1. Sources actually read in this repository

| File | What I took from it |
|---|---|
| `data/processed/DRC_numerical_data_daily.csv` | The reference national series, now extending to **2026-10-31** (`DRC,2026-10-31,10467,5103,2824,,,980,`). New rows 10-25…10-31; the **10-30 death cell is blank**. Daily history back to 2026-05-14, the 10-07/08 reporting gap, and the suspected-cases-in-isolation column (999 / 936 / 1,052 / 1,101 / 1,002 / 980 on 10-26…10-31; 10-25 blank). |
| `data/processed/DRC_numerical_data_daily_metadata.json` | The provenance of the two newest rows, and the reason the 10-30 death cell is blank: INSP SitRep **N°169 (reporting day 30 Oct)** gives cases 10,414 and deaths **5,372**, while **N°170 (31 Oct)** gives cases 10,467 and deaths **5,103**. A cumulative series cannot fall, so the pipeline dropped the 10-30 death value. See §2.2 — this is the single most important artifact this week. |
| `data/context-summaries/context_summary.json` | Late-October/1-November surveillance, health-system and access entries, all dated: the **retrospective data harmonisation of 29 October** between the national data-management pillar and Ituri's incident-management system, affecting **97% of the province's health zones** and raising Ituri's cumulative deaths from **3,436 to 3,750**, "bringing the national cumulative death total to **5,372**", carried into Africa CDC's 1 November continental brief with a national CFR of **51.6%**; **Tshopo health-personnel strike 27–31 Oct** with aggressions against response teams and contact follow-up at 44.5% → 69.0% → 68.6% → 73.2% → 73.0% (lowest nationally every day); **Tshopo safe burials stopped** 28–29 Oct (0 of 6 bodies swabbed on 28 Oct; 11 burial alerts and no burial on 29 Oct), resuming 31 Oct (5 burials, 1 body swabbed); **Bas-Uele provider strike 29–31 Oct** at Buta, Ganga and Viadana (no ring opened, no safe burial, point-of-control completeness 64% = 14/22, one body swabbed at Ganga); **Bolebole community refusing activation of the river-bank control points and threatening the teams** (28–29 Oct, Pawa/Wamba, no ambulance on the axis); Pawa IPC supervisors refusing to work unpaid (27 Oct); Sud-Ubangi with no IPC-trained personnel and the **lowest national screening coverage (85% vs 97%), 335 of 2,237 travellers refusing screening, 23.4% at Akula** (25 and 30 Oct); Kalunguta CH Tinge, Oicha CH Rapha and CH Maman Muponyaji, Maboya/Matanda, Anuarite and Mukuna — six North Kivu referral facilities evaluated 26–31 Oct with no triage or no emergency service, IPC training at 11.1–56.3% of providers, PPE/blood/oxygen shortfalls and **no absenteeism contingency plan**; Isiro EPI antenna 28-day BCG/syringe stockout; refusals of handwashing/screening newly appearing in North Kivu and Tshopo (31 Oct) against **98% of 272,771 travellers screened nationally**; Kenya 211 isolation beds, 3.3% occupancy, 7 patients on 1 Nov; Nigeria 62 contacts (52 staff of the second facility), 5 symptomatic contacts negative by 1 Nov, first contacts completing 21-day monitoring 31 Oct and the last 7 Nov. |
| `data/spread-summaries/spread_summary.json` | Per-location `first_case_date` / `last_confirmed_case_date` / `status` / `spread_pathway`. DRC national last confirmed **2026-10-31**. Active at or near the anchor: Ituri (Bunia, Rwampara, Mongbwalu, Nizi, Lita, Mangala, Mambasa, Mandima, Rimba — all 10-31; Kilo 10-30; Tchomia 10-29; Bambu 10-28; Nyankunde 10-27; Aru 10-25; Komanda 10-25; Mahagi single case 10-21), North Kivu (Beni, Butembo, Katwa, Oicha, Kalunguta — 10-31; Mutwanga, Masereka 10-29; Lubero, Mabalako, Biena, Alimbongo, Musienene 10-30; Kyondo 10-26), Haut-Uele (Wamba, Isiro 10-31; Pawa, Rungu, Nia-Nia, Lolwa 10-30; Boma Mangbetu 10-26), Tshopo (Makiso-Kisangani 10-29; Kabondo 10-27; Tshopo HZ 10-26; Bafwasende 10-20). **Nord-Ubangi/Wapinda last confirmed 10-19**, with **Yakoma appearing for the first time in SitRep N°167 (28 Oct) with 3 confirmed cases**, taking the province from 1 to 2 of 11 affected zones and 3 to 6 confirmed cases, and the national count to 67 of 178 zones (37.6%). **Bas-Uele still last confirmed 10-09.** Silent/ended: Goma 05-25, South Kivu/Miti-Murhesa 05-29, Ariwara 08-17, Buta 08-12, Boga 08-24, Drodro 09-04, Viadana 09-26, Sud-Ubangi/Bulu 09-22, Dungu 09-18. Outside DRC: Uganda `ended` 06-21; Kenya/Nairobi 9 confirmed, 2 deaths, **no new confirmed case up to 1 November**, all 8 secondary cases detected in quarantine; Nigeria/FCT single imported case (20 Oct); **Switzerland new, 26 October — medical evacuation by air ambulance of Nigeria's index case and her spouse**, no locally acquired case; France and Germany medevac. |
| `data/npi-summaries/npi_summary.json` | Active case search in **Haut-Uele 96 of 108 planned sites (88.9%) on 29 Oct and 50 of 68 (73.5%) on 30 Oct**; **Bas-Uele 77 of 81 structures (95.1%) on 30 Oct**; 150 handwashing kits for Tshopo schools (27–28 Oct); IPC kits to three affected schools of Isiro (30 Oct); US CDC surge staff for screening at Abuja and Lagos airports for three months and Africa CDC support to Nigerian points of entry (26–27 Oct). |
| `data/pharma-summaries/pharma_summary.json` | Population-level response facts only. **Ervebo frontline (PPL) vaccination: Ituri cumulative 2,448 as of 31 Oct** (from 1,613 on 24 Oct); **North Kivu/Beni 800 on 30 Oct then 1,000 on 31 Oct of 7,105 expected (14%)** after receipt of 2,000 doses (2,600 received, 1,600 remaining); **Bas-Uele compassionate vaccination 1,735 → 1,907 of 13,202 targeted (14%)**; **Haut-Uele PPL vaccination stopped from 27 Oct** because the Isiro EPI-antenna generator broke down. Medicines and case-management inputs from Humanitarian Action for Africa and Africa CDC received in North Kivu and delivered to Beni, Mutwanga, Oicha and Walikale (26 Oct), deliveries towards Walikale continuing 27–29 Oct; IPC and safe-burial inputs and tents to Mutwanga; therapeutic milk to the North Kivu nutrition pillar (30 Oct). PARTNERS, EBO-PEP and Oracle trials continuing in Ituri. No clinical, dosing, laboratory or protocol content was taken from this file. |
| `data/web_research/effectiveness_summary.json` | **Turn-of-November contact-tracing read: about 80% of new cases arise outside monitored contact chains** (AP via CBS19 27 Oct, NBC 31 Oct, Manila Times 1 Nov), against an Africa CDC benchmark that ≥95% of cases should come from known contacts; Radio Okapi (28 and 30 Oct) on teams struggling to follow up contacts and a **Presidential Task Force document published 29 October** listing case investigation, contact tracing and movement monitoring among measures to reinforce, and attributing **the rise in Beni, Mabalako and Oicha (North Kivu) partly to cases imported from Mandima (Ituri)**, with the most affected Ituri zones Mandima, Bunia, Rwampara, Nizi and Mambasa and Wamba also recording cases. **Community-death share now diverges three ways**: Africa CDC ≥60% (6 Oct), "at least half" (27 Oct) and **WHO's Dr Patrick Otim, about one third of recorded deaths outside treatment centres, before testing** (31 Oct / 1 Nov). **Strikes and closures (31 Oct / 1 Nov): repeated strikes over delayed pay with some treatment centres closed; Tchomia (Ituri) workers owed four months of wages; in Beni (North Kivu) a lack of fuel and of central-government financing has halted services at some centres, which officials blame for spiralling cases**; Nia-Nia strike over bonuses unpaid since late August (27 Oct). **PPE shortage in private facilities along the Beni–Butembo–Lubero axis (30 Oct)**; two Ituri women with suspected symptoms not transferred for want of an ambulance (28 Oct); surveillance described as lax with most first cases in affected areas confirmed long after onset or after travel (27 Oct); **no new confirmed case at the Mongbwalu treatment centre since 18 October as of 27 Oct (~8 days), 8 suspected under examination**. **Joint DRC–Uganda coordination set up at the Kasindi–Bwera crossing on 29 October** (WHO-led provincial delegation received at Kasindi, Ugandan medical team joining, two transit centres planned at Lubiriha and the crossing), with **a stated objective of reopening the Ugandan border to Congolese travellers once the outbreak is controlled at Kasindi**, and local Kasindi figures of **29 confirmed cases, 16 deaths, 13 patients followed and two confirmed positives who escaped and were lost to follow-up**. Uganda completed 21-day follow-up of the 60 contacts linked to the Kenyan case on 25 October and remains Ebola-free; Uganda's education ministry requires 21 days of supervised quarantine for pupils arriving from DRC. |
| `data/web_research/flexible_summary.json` | **Phylodynamic update posted 25 October 2026** (INRB Kinshasa-led consortium, 838 BDBV genomes to 5 October, 90% from seven Ituri health zones): R = 1.94 (1.57–2.31) before declaration, 1.27 (1.00–1.56) 15 May–15 June, **0.86 (0.73–0.99) for 15 June–27 September**, ~0.70 after 1 August; a log-linear fit to weekly confirmed cases in the seven genome-contributing zones gives **R ≈ 0.8 for the weeks ending 9 Aug–6 Sept and ≈ 0.7 for 13 Sept–11 Oct**; the authors state the estimates describe only the Ituri-sampled virus population, that a second-half-of-September median above 1 is **not established** (29 of 838 genomes), and that **reported cases in Nord-Kivu rose until mid-September and again in the week ending 4 October**. **epiforecasts BVDOutbreakSize release of 2026-10-23 (data cut-off 10-20) unchanged this week**: cumulative infections 14,896–32,793 (90% CrI), ~1.5–3.4× confirmed; latest growth rate 0.001–0.011/day (30%), −0.017 to 0.031 (90%); latest R 1.01–1.15 (30%), 0.93–1.26 (60%), 0.78–1.49 (90%); CFR 0.46–0.52 (30%); province R 90% intervals Ituri 0.71–1.52, Nord-Kivu 0.72–1.58, Haut-Uele 0.6–1.67, Tshopo 0.78–1.88, Bas-Uele 0.63–1.71, Sud-Ubangi 0.62–1.7; data moved cumulative infections only −0.07 prior IQRs. WHO stochastic SEIRD 12-week importation probabilities Uganda 94.2%, South Sudan 69.3%, Rwanda 8.6%, Burundi 2.0%; second IHR EC readiness self-assessments CAR 38%, RoC 50%, Tanzania 53%, Angola 64%, South Sudan 65%, Zambia 70%, Rwanda 94%, no Burundi data; IHR EC case-based doubling 52 days / Rt 1.24, mortality-based 21 days / Rt 1.55, **true epidemic size 3–4× surveillance**; IOM DTM South Sudan flow monitoring Round 3 (Sept 2026, published 10-23) — 131,956 movements, Nimule 54%, **96% of DRC-route inflow from Dungu and 97% of outflow to Dungu**, frequent movers 77% → 57%, 99% Ebola-aware; **IOM multi-country mobility sitrep 24 covering 19–25 October, published 30 October**; **IFRC DREF Republic of the Congo BVD Preparedness MDRCG031, published 27 October — CHF 148,779, 8,000 people targeted, 19 Oct–31 Dec 2026, in Likouala department, trigger met 9 October**; a repo note that Nord-Ubangi borders Bas-Uele directly and flags **Gbadolite and Yakoma along National Road 24 near the CAR border as newly at-risk** and Ango (Bas-Uele) as creating onward crossing risk towards Zemio in Haut-Mbomou (CAR); ECDC/UKHSA confirming the 26 October medical evacuation to Switzerland; MSF Access brief (28 Oct) — Gavi First Response Fund up to US$50m, ICG global Ervebo stockpile target 500,000 doses with **336,260 doses held as of 5 October**; CEPI confirming the **first Tumaini trial participant vaccinated at Bunia on 23 October**. |
| `data/web_research/other_findings_summary.json` | **"Reporting discrepancy: incompatible national tolls at the turn of November 2026, including an unexplained retrospective upward revision"** (28 Oct–2 Nov): Radio Okapi 10,060/4,887 for 25 Oct; US CDC via Turkiye Today 10,274/4,992 for 28 Oct; AP via NBC/Manila Times 10,351 infections and 5,026 deaths on the Saturday with 2,788 recoveries; Al Jazeera/Reuters the toll passing 5,000; **Bastille Post (2 Nov) 5,372 deaths as of the Friday with a CFR of 51.6% and 10,414 confirmed cases as of 30 October, attributing the rise to a retrospective adjustment between the local data-processing team and the Ituri outbreak-management team and stating explicitly that it was not a single-day surge**; Business Today (2 Nov) >5,000 deaths, >10,300 infections, CFR 48.6%. The death figures for near-identical dates span ~350 and the CFRs 48.6–51.6%. Also: CAR tightening border controls (30 Oct). |
| `data/web_research/acceptance_summary.json` | Scanned for new late-October entries; the acceptance record (burial refusal, treatment-centre avoidance, denial narratives, violence against responders) is unchanged in direction and is used qualitatively in §7 and §8. |
| `data/processed/uganda/numerical_data_uganda_numerical_values.csv` | Uganda's May–July 2026 cohort, unchanged since 07-28: **20 cumulative confirmed, 15 imported, 5 local, 2 deaths, 18 recoveries, 831 contacts listed, 5,465 travellers screened**. Importation precedent for spillover. |
| `data/processed/README_bdbv2026_mobility_data.md` | Cross-border point-of-entry passenger volumes into Uganda (static, Imperial MRC GIDA report of 18 May 2026): **Kamango/Busunga 1,308/day, Mutwanga/Mpondwe 1,047, Mahagi/Goli 593, Aru/Vurra 566, Ariwara/Odramacaku 448, Boga/Ntoroko 264, Binza/Busanza 131**. Caveats relied on: this is the only border with volume data; means over an unstated set of 1–4 sitreps with no observation dates; IDP matrices end 2025-12-22; Flowminder short-trip layers end 2026-06-08; the only 2026-concurrent layers are the Flowminder cohort snapshots to 8 June. |
| `reasoning/2026-10-27_all-forecast.md`, `forecasts/all/*/2026-10-27.csv` | My own prior for this task, scored in §3. |

---

## 2. Shared frame (derived once, reused in all five CSVs)

* `forecast_date` = **2026-11-03** (pipeline runtime contract).
* `anchor_date` = **2026-10-31**, the latest date on or before the cutoff on which the series reports either cumulative metric. Both are reported on that row: **cases 10,467**, **deaths 5,103**. (The 10-30 row reports cases 10,414 but has a blank death cell, so 10-31 is the anchor for both and no metric has a staler anchor.) 2026-10-31 is a **Saturday**, as last week's anchor was.
* Horizons = the first four Sundays strictly after 2026-11-03 (a Tuesday): **2026-11-08, 2026-11-15, 2026-11-22, 2026-11-29**; `days_from_anchor` = **8, 15, 22, 29**. The `+1` window is therefore an **8-day bridge** (01–08 Nov inclusive) and `+2..+4` are clean 7-day windows.
* `current_week_ending` = the latest Sunday on or before 2026-11-03 = **2026-11-01**, one day after the anchor; its `horizon_week_ending` values are 11-08, 11-15, 11-22, 11-29 — identical to `horizon_date`.
* Neighbour set = DRC's nine land neighbours: **Angola, Burundi, Central African Republic, Republic of the Congo, Rwanda, South Sudan, Tanzania, Uganda, Zambia**. Kenya, Nigeria, Switzerland, France and Germany share no land border with DRC and are excluded; they are used only as evidence about corridors, screening and post-importation dynamics.
* Intervals everywhere: median plus the central 10%…90% intervals; `loX`/`hiX` = the (50−X/2)th/(50+X/2)th percentiles. Normal z-values used throughout: ±1.645, 1.282, 1.036, 0.842, 0.674, 0.524, 0.385, 0.253, 0.126.

### 2.1 Reported weekly series (Saturday-aligned to the anchor)

Cumulative confirmed cases on consecutive Saturdays: 08-29 6,041 · 09-05 6,604 · 09-12 7,200 · 09-19 7,672 · 09-26 8,067 · 10-03 8,544 · 10-10 8,978 · 10-17 9,455 · 10-24 9,964 · **10-31 10,467**.

**New confirmed cases per Saturday-week:** 563, 596, 472, 395, 477, 434, 477, 509, **503**.

Cumulative confirmed deaths on the same Saturdays: 2,911 · 3,175 · 3,475 · 3,699 · 3,901 · 4,114 · 4,336 · 4,561 · 4,841 · **5,103**.

**New confirmed deaths per Saturday-week:** 264, 300, 224, 202, 213, 222, 225, 280, **262**.

Daily increments inside the anchor week (10-25…10-31): cases 96, 81, 52, 81, 77, 63, 53 = 503; deaths 46, 41, 32, 32, 34, then 77 over the two days 10-30/10-31 (the 10-30 death cell being blank) = 262.

**Growth read.** Log-linear fits to new weekly cases, x = 0…n−1, Σ(x−x̄)² = 17.5 at six weeks and 42 at eight:
* six weeks (09-26…10-31; 395, 477, 434, 477, 509, 503): Σ(x−x̄)(ln y) = +0.748885 → slope **+0.04279/week** (ratio 1.0437);
* four weeks (10-10…10-31): Σ(x−x̄)(ln y) = +0.25379, Σ(x−x̄)² = 5 → slope **+0.05076/week**;
* eight weeks (09-12…10-31): Σ(x−x̄)(ln y) = −0.169395 → slope **−0.00403/week**;
* last three weeks 477 → 509 → 503, last two 509 → 503 (ratio 0.988).

The six- and four-week fits are inflated by starting at the late-September trough of 395. The honest statement is: **the epidemic fell through September, bottomed at 395–434/week in late September, rose to ~509 by 24 October, and has now been flat at ~500–510 for three weeks.** With a BDBV generation interval of ~14 days the six-week fit implies an Rt proxy of 1.0437² ≈ **1.09**; the three-week flat read implies ≈ **1.00–1.03**. Independent corroboration is mixed and informative: epiforecasts (data to 10-20) puts the latest growth at **0.001–0.011/day (30% CrI)** and latest R at **1.01–1.15 (30%)**, while the 25-October phylodynamic update puts Ituri's R at **0.86 (0.73–0.99)** for 15 June–27 September and ≈ **0.7** on a log-linear fit to the seven genome-contributing zones for the weeks ending 13 Sept–11 Oct, with the authors noting Nord-Kivu rose until mid-September and again in the week ending 4 October. The Presidential Task Force review of 29 October makes the same compositional point: the rise in Beni, Mabalako and Oicha is attributed partly to cases imported from Mandima in Ituri. **Ituri declining, North Kivu rising, netting to flat** is the reading that reconciles all three sources with the national series.

Residual scatter around the six-week case fit: fitted intercept 6.033017, residuals −0.054127, +0.091709, −0.045565, +0.006121, +0.028257, −0.026397 → SSR = 0.0149492, σ̂ = √(0.0149492/4) = **0.0611**. Deaths six-week fit: slope = 1.067135/17.5 = **+0.06098/week**; four-week +0.07157; eight-week +0.00634; residuals +0.01214, +0.004181, −0.015408, −0.062967, +0.094744, −0.032685 → SSR = 0.0144119, σ̂ = **0.0600**.

Both residual sds have fallen from ~0.086–0.088 a week ago: the reported series has become smoother. I therefore cut one-week observation noise from last week's values to **σ_obs = 0.085 (cases)** and **0.095 (deaths)**, both still above the fitted residual to carry dip/backlog risk.

**Reported death:case ratio, by Saturday-week:** 224/472 = 0.475, 202/395 = 0.511, 213/477 = 0.447, 222/434 = 0.512, 225/477 = 0.472, 280/509 = 0.550, **262/503 = 0.521**. Last two pooled 542/1,012 = **0.536**; last three 767/1,489 = **0.515**; last six 1,404/2,795 = **0.502**. Log-sd of the seven weekly ratios = √(0.030455/6) = **0.0713**. The ratio is still drifting up (six-week pooled 0.494 → 0.502 week-on-week; three-week 0.512 → 0.515).

### 2.2 The reporting artifact that dominates the deaths forecast

INSP SitRep **N°169 (reporting day 30 Oct)** published **5,372** cumulative confirmed deaths; **N°170 (31 Oct)** published **5,103**. The context file explains the 5,372: a **retrospective data-harmonisation exercise carried out on 29 October** between the national data-management pillar and Ituri's incident-management system, affecting **97% of Ituri's health zones** and raising the province's cumulative deaths from **3,436 to 3,750 (+314)**, "bringing the national cumulative death total to 5,372" and (per Africa CDC's 1 November brief) the national CFR to **51.6%**. The arithmetic checks: 5,372 − 314 = 5,058, which sits exactly between the series' 5,026 (10-29) and 5,103 (10-31) at the realised ~32–45 deaths/day; and 5,372/10,414 = 51.59%.

So the **31 October report reverted to the pre-revision basis**, and the processed series — correctly, since cumulative counts cannot fall — carries 5,103 at the anchor with the 10-30 death cell blank. `other_findings_summary.json` logs the same episode as "FLAGGED, NOT RESOLVED" alongside five incompatible national tolls for near-identical dates (4,887 / 4,992 / 5,026 / 5,103 / 5,372), with only Bastille Post explaining it and stating explicitly that it was *not* a single-day surge.

**Disagreement with the series, recorded as required.** Africa CDC (1 Nov) and INSP N°169 give a national confirmed-death total **269 higher** than the reference series at the anchor. I follow the instruction that the processed series is the reference, so `anchor deaths = 5,103`. But I do **not** ignore the revision: it is a documented, quantified, in-repo block of **+314 deaths already identified by the response but not standing in the national series**, and if it is re-applied it will land as a single step inside the forecast window. I therefore carry it as an explicit discrete scenario in §4.4 with cumulative probability **0.12 / 0.20 / 0.26 / 0.30** at +1…+4 (increments 0.12, 0.08, 0.06, 0.04) and magnitude **+314**. Rationale for the level: the exercise is complete and Africa CDC has published it (argues for re-application), but INSP withdrew it within 24 hours and the series it feeds has not carried it (argues against), so a minority-but-material probability is the honest reading. No equivalent case revision exists — 10,414 (10-30) and 10,467 (10-31) are consistent with the daily series (+63 then +53).

No other reporting gap appears in 10-25…10-31. The 10-07/08 gap was cleared by 10-09 and lies outside every window used here.

---

## 3. Scoring my previous forecast (`2026-10-27`, anchor 2026-10-24: 9,964 cases / 4,841 deaths)

The prior's `+1` horizon was **2026-11-01**, for which the series has no row (it ends 10-31). I score against 10-31 plus a one-day extrapolation at the realised late-October rate.

| Quantity | Prior median (90% interval) | Observed | Where it landed |
|---|---|---|---|
| New cases, +1 (8-day window 10-25…11-01) | 568 (461–737) | 503 over seven days; ≈**565** over eight at the realised ~62/day | ≈**49th percentile — essentially exact** |
| Cumulative cases, +1 | 10,532 (10,425–10,701) | 10,467 at 10-31; ≈10,529 extrapolated | ≈49th percentile |
| New deaths, +1 | 288 (225–391) | 262 over seven days; ≈**299** over eight at ~37/day | ln(299/288)/0.14923 = z ≈ 0.25 → ≈**60th percentile** |
| Cumulative deaths, +1 | 5,129 (5,066–5,232) | 5,103 at 10-31; ≈5,140 extrapolated | ≈60th percentile |
| ANY_NEIGHBOUR imported_case, +1 (0.192) | — | No land neighbour reported a confirmed case by 1 Nov; Switzerland (26 Oct) is a medevac destination and not a neighbour | not contradicted |
| Deaths underreporting median 0.520 | — | The 29 Oct Ituri harmonisation identified **+314 deaths** missing from the published series — direct evidence of a large *pending* death pool | prior's **late-reporting** deaths cohort (U = 0.495) was, if anything, low |

**Read.** Cases landed at the median for the second consecutive week — the flat-to-shallow-rise structure is working. **Deaths overshot by far less than before: 87th percentile two weeks ago, ≈60th this week**, after I raised the forward death:case ratio from 0.470 to 0.505. The realised ratio was 0.521, still a touch above 0.505, so the correction was in the right direction but slightly short again.

**Changes made this week as a result.**
1. Baseline **b = 502** (the two-week rate is 506/week, the last week 503, the three-week mean 496); median weekly ratio essentially unchanged at **1.008** (prior 1.009), because the fits disagree in sign and the last three weeks are flat.
2. Observation noise cut: **σ_obs 0.095 → 0.085 (cases)** and **0.105 → 0.095 (deaths)**, following the fall of both fitted residual sds to ~0.060–0.061.
3. Forward death:case ratio raised again, from a flat 0.505 to **0.518 / 0.516 / 0.513 / 0.510**, i.e. at the three-week pooled level (0.515) rather than between it and the six-week pooled.
4. **New this week: the +314 Ituri revision scenario on deaths** (§2.2, §4.4). This is the largest structural change and is why the deaths upper tail widens sharply at hi70–hi90 while the lower half barely moves.
5. Turning-point bands re-centred. Last week the current reported week (509 cases, 280 deaths) sat *above* the fitted baseline, so "net lower than now" was modal and `peak_decline` carried 0.38–0.40 (cases) and 0.49–0.65 (deaths). This week the current week (503 cases, 262 deaths) sits essentially **on** the baseline (b = 502; deaths base 264), so the mass redistributes: cases `peak_decline` 0.28–0.35 and `plateau` 0.39 at +1; deaths `reacceleration` rises to 0.26–0.29 because the revision mass lands there.
6. Underreporting: cases held at 0.325 (no new quantitative ascertainment estimate — the epiforecasts release is unchanged); deaths nudged 0.520 → **0.525** on WHO Otim's lower community-death share (~1/3), partly offset by the Tshopo and Bas-Uele swab-and-burial failures.
7. Late reporting: cases U 0.365 → **0.358** (shallower suspect pool, strong active case search); deaths U 0.495 → **0.515** with a fatter tail, on the harmonisation evidence.
8. Spillover: Uganda 0.115 → **0.118**, CAR 0.048 → **0.052**, RoC 0.015 → **0.018**, South Sudan 0.045 → **0.046**; others unchanged. Reasons in §6.2.

---

## 4. Deliverable 3.1 — Numbers

### 4.1 One joint distribution

Every number comes from a single generative structure, which also generates the turning-point probabilities:

> weekly new reported confirmed cases at a point m weeks ahead of the baseline midpoint = **b · r^m · exp(ε)**, with b = 502, r a scenario-level weekly ratio drawn from a seven-point grid, and ε reporting noise. Deaths = the same r-grid, combined with a forward death:case ratio, **plus a discrete +314 revision event**.

**Handling the 8-day bridge.** b is the weekly rate centred on the week ending 2026-10-31, midpoint 3 days before the anchor = −0.4286 weeks. The `+1` window covers days 1–8 after the anchor (midpoint day 4.5 = +0.6429 weeks); `+2…+4` cover days 9–15, 16–22, 23–29 (midpoints 1.7143, 2.7143, 3.7143 weeks). So **m = 1.0715, 2.1429, 3.1429, 4.1429**, and `+1` additionally carries the **8/7 = 1.14286** day-count factor.

**Scenario grid for r:**

| Scenario | r | weight | ln r | interpretation |
|---|---|---|---|---|
| A | 0.85 | 0.05 | −0.162519 | the September decline resumes and generalises |
| B | 0.91 | 0.12 | −0.094311 | clear national decline (the Ituri R≈0.7–0.86 read becomes national) |
| C | 0.97 | 0.21 | −0.030459 | mild decline; the North Kivu rise is absorbed |
| D | 1.01 | 0.26 | +0.009950 | the current three-week plateau persists |
| E | 1.06 | 0.20 | +0.058269 | the North Kivu/Mandima chain keeps pulling the national total up |
| F | 1.12 | 0.11 | +0.113329 | response disruption bites (Tshopo/Bas-Uele strikes, Beni fuel/financing halt, PPE gaps) |
| G | 1.21 | 0.05 | +0.190620 | a new provincial focus (Nord-Ubangi/Yakoma, Sud-Ubangi, Tshopo) takes off |

Weighted mean ln r = −0.00812595 − 0.01131732 − 0.00639639 + 0.00258700 + 0.01165380 + 0.01246619 + 0.00953100 = **+0.010398** (mean r = 1.0105).
Variance = Σ w(ln r − μ)² = 0.00149500+0.00131568+0.00035055+0.00000005+0.00045834+0.00116543+0.00162400 = **0.00640905** → **sd(ln r) = 0.0801**.
Cumulative weights A 0.05, B 0.17, C 0.38, D 0.64, E 0.84, F 0.95, G 1.00; interpolating at scenario midpoints (C 0.275, D 0.51) gives **median ln r = +0.00823, median r = 1.0083**.

**Why this grid.** Upward mass rests on: the documented North Kivu rise (Beni, Mabalako, Oicha) attributed to importation from Mandima; the Kasindi cluster (29 cases, 16 deaths, 2 escaped positives) in the busiest border town; **a strike-paralysed response in two provinces simultaneously** (Tshopo health personnel 27–31 Oct with assaults on teams and the country's lowest contact follow-up; Bas-Uele providers 29–31 Oct with no safe burials and 64% point-of-control completeness); treatment centres closed over four months of unpaid wages at Tchomia and halted services in Beni for want of fuel and central financing, which local officials themselves blame for spiralling cases; PPE shortages in private facilities along the Beni–Butembo–Lubero axis; six North Kivu referral facilities evaluated 26–31 Oct with no triage or emergency service and no absenteeism plan; **a second Nord-Ubangi health zone (Yakoma, 3 cases)**; Sud-Ubangi with no IPC-trained staff and 15% of travellers refusing screening; epiforecasts' latest R of 1.01–1.15 (30% CrI) with every provincial 90% interval straddling 1. Downward mass rests on: **the phylodynamic R of 0.86 (0.73–0.99) for the established-response period and ≈0.7 on the Ituri case fit for the weeks ending 13 Sept–11 Oct**; Mongbwalu reporting no new confirmed case since 18 October; Nord-Ubangi and Bas-Uele with no confirmed case since 19 and 9 October respectively; active case search at 88.9–95.1% of planned sites in Haut-Uele and Bas-Uele; 26 laboratories and >5,000 samples/day so detection is not supply-limited; a step up in frontline vaccination; medicines, IPC and burial inputs delivered across North Kivu; 98% of 272,771 travellers screened nationally.

**Intervention effects inside the window — assessed, not assumed.** Frontline (PPL) Ervebo vaccination has accelerated: Ituri **1,613 (24 Oct) → 2,448 (31 Oct)**; North Kivu/Beni **600 (20 Oct, with zero stock) → 1,000 (31 Oct)** of 7,105 expected (14%) after 2,000 doses arrived; Bas-Uele compassionate **1,735 → 1,907** of 13,202 (14%); Haut-Uele **stopped from 27 October** on the Isiro generator failure. That is roughly **5,400 frontline people nationally, up ~3,200 in a week**. It is still a health-worker programme, not community ring coverage, against a North Kivu provincial target of 36,070; the global ICG stockpile holds 336,260 doses against a 500,000 target. The Tumaini ring-vaccination platform trial vaccinated its first participant at Bunia on 23 October; PARTNERS, EBO-PEP and Oracle continue. My judgement: **no pharmaceutical effect can bend national incidence within 29 days**, but the faster frontline ramp plausibly trims the nosocomial amplification that has been a repeated driver (Aru's Ania centre, Alimbongo, Katwa) late in the window — one of the reasons C and D carry the most weight rather than E and F. Non-pharmaceutical effects inside the window are **net negative**: two provincial strikes, halted services in Beni, Tchomia arrears, the Bolebole axis unscreened and the teams threatened, Sud-Ubangi's screening refusals; positives (active case search coverage, supply deliveries, school IPC kits, the Kasindi joint coordination centre) are real but small. I therefore model no step change, only the shallow drift already in the data.

### 4.2 Case medians and spread

Medians: `new` = b · (8/7 at +1) · r^m with ln r = 0.00823:
+1: 502 × 1.142857 × e^(0.0088184) = 573.71 × 1.008857 = **578.8 → 579**
+2: 502 × e^(0.0176359) = 502 × 1.017792 = **510.9 → 511**
+3: 502 × e^(0.0258661) = 502 × 1.026204 = **515.2 → 515**
+4: 502 × e^(0.0340961) = 502 × 1.034684 = **519.4 → 519**

On a 7-day-equivalent basis the median path is **506 → 511 → 515 → 519**, i.e. flat-to-very-slightly-rising from the current week's 503.

Log-sd of a single window: s_k = √(m_k²·0.00640905 + σ_obs² + σ_b²) with σ_obs = 0.085 and baseline uncertainty σ_b = 0.040 (sum of the two fixed terms = 0.008825):
s₁ = √(0.0073584+0.008825) = **0.1272**; s₂ = √(0.0294305+0.008825) = **0.1956**; s₃ = √(0.0633105+0.008825) = **0.2686**; s₄ = √(0.1100151+0.008825) = **0.3447**.
Right skew as a two-piece lognormal: σ_down = 0.92·s_k, σ_up = 1.15·s_k (an outbreak that resumes growth can do so faster than it can shrink).

Worked example (cases, +1): σ_d = 0.117037, σ_u = 0.146296. lo90 = 578.8·e^(−1.645×0.117037) = 578.8×0.824876 = 477.4 → **477**; hi90 = 578.8·e^(1.645×0.146296) = 578.8×1.272085 = 736.2 → **736**. The same two lines with s₂, s₃, s₄ produce the +2…+4 rows.

**Interval width across horizons.** The 90% width goes 477–736 (ratio 1.54), 380–740 (1.95), 343–856 (2.50), 308–997 (3.24). It widens because scenario uncertainty in r compounds as m² in the variance (m·sd(ln r) in the sd) while the reporting-noise term stays fixed at one window's worth: at +1 noise dominates (0.094 of 0.127 in sd terms) and by +4 trend uncertainty dominates (0.332 of 0.345).

### 4.3 Cumulative cases

Cumulative = 10,467 + Σ of window counts along each path. Quantiles do not add, so I evaluated the **path sum** scenario by scenario, S_k(r) = 573.71·r^1.0715 + 502·(r^2.1429 + … + r^m_k):

| r | window 1 | window 2 | window 3 | window 4 | S₂ | S₃ | S₄ |
|---|---|---|---|---|---|---|---|
| 0.85 | 481.93 | 354.38 | 301.22 | 256.04 | 836.31 | 1,137.53 | 1,393.57 |
| 0.91 | 518.57 | 410.14 | 373.21 | 339.64 | 928.71 | 1,301.92 | 1,641.56 |
| 0.97 | 555.29 | 470.28 | 456.17 | 442.49 | 1,025.57 | 1,481.74 | 1,924.23 |
| 1.01 | 579.86 | 512.82 | 517.95 | 523.13 | 1,092.68 | 1,610.63 | 2,133.76 |
| 1.06 | 610.67 | 568.77 | 602.89 | 639.07 | 1,179.44 | 1,782.33 | 2,421.40 |
| 1.12 | 647.79 | 639.99 | 716.80 | 802.82 | 1,287.78 | 2,004.58 | 2,807.40 |
| 1.21 | 703.72 | 755.26 | 913.88 | 1,105.78 | 1,458.98 | 2,372.86 | 3,478.64 |

Scenario cumulative-weight midpoints A 0.025, B 0.11, C 0.275, D 0.51, E 0.74, F 0.895, G 0.975 → z = −1.960, −1.227, −0.598, +0.025, +0.643, +1.254, +1.960. Interpolating ln S at z = 0 gives **S₂ = 1,089.5, S₃ = 1,604.5, S₄ = 2,124**, each within 1 of the sum of the window medians (1,089.7 / 1,604.9 / 2,124.3) as it should be for a near-symmetric r distribution.

Scenario log-deviations at z = ±1.645 (interpolated between A–B and F–G) and the noise inflation, with σ_sum = √((σ_obs/√k)² + σ_b²):

| k | scenario dev (−1.645 / +1.645) | sd_scen | σ_sum | total sd | inflation |
|---|---|---|---|---|---|
| 2 | −0.219745 / +0.236036 | 0.138536 | 0.072198 | 0.156221 | **1.1277** |
| 3 | −0.286385 / +0.315616 | 0.182979 | 0.063312 | 0.193621 | **1.0582** |
| 4 | −0.351550 / +0.397217 | 0.227589 | 0.058363 | 0.234952 | **1.0324** |

Example (+2): σ_down = 0.219745×1.1277/1.645 = 0.150602, σ_up = 0.236036×1.1277/1.645 = 0.161806 → lo90 = 1,089.5×e^(−0.247740) = 850.4 → cumulative 10,467+850 = **11,317**; hi90 = 1,089.5×e^(+0.266170) = 1,421.7 → **11,889**.

At **+1 the cumulative quantiles are exactly anchor + the new quantiles** (one window in the sum): 10,467+477 = 10,944 … 10,467+736 = 11,203. Cumulative quantiles are ≥ the anchor everywhere and non-decreasing across horizons at every quantile level (lo90: 10,944 ≤ 11,317 ≤ 11,652 ≤ 11,945; median: 11,046 ≤ 11,557 ≤ 12,072 ≤ 12,591; hi90: 11,203 ≤ 11,889 ≤ 12,708 ≤ 13,668).

### 4.4 Deaths

**Organic medians** are the average of two reads:
* *From the deaths series itself:* base 264 (two-week rate 542/14 = 38.71/day = 271/week; three-week mean 256; last week 262), times r^m with the 8/7 factor at +1 → 304.4 / 268.7 / 270.9 / 273.2.
* *From cases × forward ratio:* 578.8 / 510.9 / 515.2 / 519.4 × 0.518, 0.516, 0.513, 0.510 → 299.8 / 263.6 / 264.3 / 264.9.

Averages: **302.1, 266.2, 267.6, 269.1** (7-day-equivalent at +1: 264.3). The forward ratio sits at the three-week pooled level (0.515), trimmed by 0.008 across the window only because supply deliveries and the frontline-vaccination ramp are real, against capacity evidence that is otherwise net negative.

Deaths carry one extra uncertainty term — the death:case ratio (log-sd **0.07, 0.08, 0.09, 0.10** at +1…+4, against a realised weekly log-sd of 0.0713) — plus σ_obs = 0.095 and σ_b = 0.045:
s₁ = √(0.0073584+0.009025+0.002025+0.0049) = **0.1527**; s₂ = **0.2165**; s₃ = **0.2872**; s₄ = **0.3620**, same two-piece skew (0.92 / 1.15).

**The revision mixture.** On top of the organic lognormal, the window-k reported new deaths receive **+314** with the incremental probabilities **0.12, 0.08, 0.06, 0.04**, and the cumulative count receives +314 with cumulative probability **0.12, 0.20, 0.26, 0.30** (§2.2). Quantiles are read off the mixture CDF F(x) = (1−p)·F_org(x) + p·F_org(x−314).

Worked example (deaths new, +1): organic median 302.1, σ_d = 0.140457, σ_u = 0.175572, p = 0.12.
* lo90: solve 0.88·F_org(x) = 0.05 → F_org = 0.056818 → z = −1.5820 → x = 302.1·e^(−0.222203) = 241.9 → **242**.
* median: 0.88·F_org(x) = 0.50 → F_org = 0.568182 → z = +0.1717 → x = 302.1·e^(0.030146) = 311.3 → **311** (above the organic median 302, because a 12% chance of a +314 step lifts the reported median).
* hi80: 0.88·1 + 0.12·F_org(x−314) = 0.90 → F_org(x−314) = 0.16742 → x−314 = 302.1·e^(−0.135485) = 263.8 → **578**.
* hi90: F_org(x−314) = (0.95−0.88)/0.12 = 0.58333 → x−314 = 302.1·e^(0.036940) = 313.5 → **628**.

That is why the deaths rows show a modest lower half and a sharply fattened hi70–hi90: the distribution is genuinely bimodal, and the gap between hi60 (382) and hi80 (578) at +1 is the revision branch, not a smoothing error. The same construction gives +2 (p = 0.08), +3 (p = 0.06) and +4 (p = 0.04).

**Cumulative deaths** use the same path-sum machinery on the organic death sums (medians S₂ = 568.3, S₃ = 835.9, S₄ = 1,105.0 — the sums of the window medians), with total sds built from the case scenario sd, the ratio term and the pooled reporting term:

| k | sd_scen (cases) | ratio term | σ_sum | total sd | σ_down / σ_up |
|---|---|---|---|---|---|
| 2 | 0.138536 | 0.075 | 0.080855 | 0.177073 | 0.170742 / 0.183401 |
| 3 | 0.182979 | 0.082 | 0.070946 | 0.212692 | 0.202362 / 0.223022 |
| 4 | 0.227589 | 0.088 | 0.065431 | 0.252630 | 0.237218 / 0.268042 |

and then mixed with the **cumulative** revision probability (0.20, 0.26, 0.30). Worked example (+2 cumulative, median): solve 0.80·F_org(s) = 0.50 → F_org = 0.625 → z = +0.3186 → s = 568.3·e^(0.058432) = 602.5 → **5,103 + 602 = 5,705**. Worked example (+2, hi90): solve 0.80·F_org(s) + 0.20·F_org(s−314) = 0.95; at s = 960, 0.80×0.99786 + 0.20×0.7576 = 0.79829 + 0.15152 = 0.94981 → s ≈ 961 → **6,064**.

**Coherence check.** The median cumulative death:case ratio at +4 is 6,314/12,591 = **0.501** against 5,103/10,467 = **0.488** at the anchor. Stripping the revision mass, the organic median would be 5,103+1,105 = 6,208 → 6,208/12,591 = **0.493**, a drift of +0.005 that simply carries forward the observed rise in the *reported* weekly ratio. The published 0.501 sits between the series' 48.8% and Africa CDC's post-harmonisation 51.6%, which is exactly where a forecast that holds the series as reference but prices a 30% chance of the revision landing should sit.

---

## 5. Deliverable 3.2 — Turning points

### 5.1 Current dynamics, per metric, on its own series

* **New confirmed cases.** 596, 472, 395, 477, 434, 477, 509, **503** over the last eight Saturday-weeks. Six-week slope **+0.0428/week** (Rt proxy ≈ 1.09); four-week **+0.0508**; eight-week **−0.0040**; last three weeks 477 → 509 → 503 (flat), last two 0.988. **Regime: a shallow continuing rise off the late-September trough that has flattened over the last three weeks** — mild upward drift, not exponential growth. Corroborated upward by epiforecasts (latest R 1.01–1.15, 30% CrI) and downward by the 25-October phylodynamic update (Ituri R 0.86, 0.73–0.99; ≈0.7 on the seven-zone case fit), with the compositional explanation supplied by the Presidential Task Force: Ituri falling, North Kivu rising on importation from Mandima.
* **New confirmed deaths.** 300, 224, 202, 213, 222, 225, 280, **262**. Six-week slope **+0.0610/week** (Rt proxy ≈ 1.13); four-week **+0.0716**; eight-week **+0.0063**. The last two weeks (280, 262; mean 271) sit well above the early-October level (~222). **Regime: rising, steeper than cases, with the latest week off the 280 peak but still elevated** — and with a documented +314 revision hanging over the reported series. Each metric's regime was read from its own series.

### 5.2 How the regimes follow from the Numbers distribution

Classification is on the **net endpoint change** of the *new*-case (and new-death) curve: R_k = (7-day-equivalent new in the window ending `horizon_date`) ÷ (new in the latest complete observed week, i.e. the Saturday-week ending **2026-10-31**: 503 cases, 262 deaths). The `+1` window is rescaled by 7/8 so the comparison is like-for-like. On every path ln R_k = m_k·ln r + ln(b/current) + ε. This is the identical r-grid used for Numbers; whole paths are classified and their weights summed, not just the median path. Because the scenario distribution of ln r is near-symmetric I evaluate the path weights through its normal summary (mean +0.010398, sd 0.0801), which reproduces the seven-atom answer to two decimals.

Means. Cases: μ_k = m_k(0.010398) + ln(502/503) = m_k(0.010398) − 0.001990 → **+0.00915, +0.02029, +0.03069, +0.04109**. Deaths (organic): μ_k = ln(7-day-equivalent median / 262) → ln(264.3/262), ln(266.2/262), ln(267.6/262), ln(269.1/262) = **+0.00874, +0.01590, +0.02115, +0.02674**.

The key difference from last week: **the current week now sits essentially on the fitted baseline for both metrics** (503 vs b = 502; 262 vs death base 264), so the central expectation is a flat net change rather than last week's net step down. That is why `peak_decline` falls sharply and `plateau` rises for cases.

For classification I damp — but do not remove — pure week-to-week reporting jitter (σ_rep = 0.70·σ_obs = 0.0595 for cases, 0.0665 for deaths, plus σ_b and, for deaths, a ratio term at 70% of the forward value). A regime statement is about the sustained level at the endpoint, not one sitrep's wobble; keeping 70% of the noise still lets reporting artifacts move regimes, as required.
Classification sd: **cases 0.1118, 0.1859, 0.2616, 0.3393; deaths (organic) 0.1273, 0.1975, 0.2715, 0.3484**.

**Bands** (documented judgment call). The current case regime is read as a *shallow continuing rise*, so a sustained net fall or a stall to flat are both turns:
* `plateau`: |ln R_k| < p_k, p_k = 0.045 + 0.012k → ±5.7%, ±6.9%, ±8.1%, ±9.3% (the rise stalls to flat) — widened from last week's 0.04 + 0.012k because the last three observed weeks are themselves flat;
* `continued_trend`: +p_k ≤ ln R_k < τ_k (the current mild rise persists at roughly its pace);
* `reacceleration`: ln R_k ≥ τ_k, τ_k = 0.035k + 0.085 for cases (+12.0%, +15.5%, +19.0%, +22.5%) and 0.040k + 0.095 for deaths (+13.5%, +17.5%, +21.5%, +25.5%) — deaths get a wider band because their current trend is already steeper;
* `peak_decline`: ln R_k ≤ −p_k.

**Deaths carry the revision mass directly.** If the +314 lands in window k, that window's reported new deaths are roughly (264+314)/262 ≈ 2.2× the current week — far beyond any τ — so the incremental revision probability (0.12, 0.08, 0.06, 0.04) goes **entirely into `reacceleration`**, and the organic probabilities are scaled by (1−p_k). This is exactly the case the specification anticipates: the regimes are defined on the reported series, so a reporting artifact can change them.

Worked example (cases, +1): P(reaccel) = P(X ≥ 0.120), z = (0.120−0.00915)/0.1118 = 0.9915 → 1−Φ = 0.1607. P(X ≥ 0.057), z = 0.4280 → 0.3343, so P(continued) = 0.3343 − 0.1607 = 0.1736. P(peak_decline) = Φ((−0.057−0.00915)/0.1118) = Φ(−0.5917) = 0.2770. P(plateau) = 1 − 0.3343 − 0.2770 = 0.3887. Rounded: 0.16 / 0.17 / 0.28 / 0.39.

Worked example (deaths, +1): organic 0.1607 / 0.1917 / 0.3448 / 0.3028 (reaccel / continued / plateau / peak). Mixture with p = 0.12: reaccel = 0.88×0.1607 + 0.12 = **0.2614**; continued = 0.88×0.1917 = 0.1687; plateau = 0.88×0.3448 = 0.3035; peak = 0.88×0.3028 = 0.2665. Rounded: 0.26 / 0.17 / 0.30 / 0.27.

| Metric | Horizon | continued | plateau | peak_decline | reaccel | any_substantial |
|---|---|---|---|---|---|---|
| cases | +1 | 0.17 | 0.39 | 0.28 | 0.16 | 0.83 |
| cases | +2 | 0.16 | 0.29 | 0.32 | 0.23 | 0.84 |
| cases | +3 | 0.15 | 0.24 | 0.34 | 0.27 | 0.85 |
| cases | +4 | 0.15 | 0.21 | 0.35 | 0.29 | 0.85 |
| deaths | +1 | 0.17 | 0.30 | 0.27 | 0.26 | 0.83 |
| deaths | +2 | 0.17 | 0.25 | 0.31 | 0.27 | 0.83 |
| deaths | +3 | 0.16 | 0.22 | 0.34 | 0.28 | 0.84 |
| deaths | +4 | 0.16 | 0.20 | 0.35 | 0.29 | 0.84 |

Reading: `continued_trend` is never modal — a +1–4%/week drift is barely distinguishable from flat at these noise levels, so the band describing it is narrow relative to the predictive spread the Numbers CSV already shows. At +1 `plateau` is modal for cases (0.39), which is the honest statement of a three-week flat series. As k grows the plateau band is overwhelmed by spread and mass flows to both tails, `peak_decline` rising to 0.35 and `reacceleration` to 0.29. For deaths the two tails are close at +1 (0.27 vs 0.26) purely because the revision branch inflates `reacceleration`; without it, deaths `reacceleration` at +1 would be 0.16. Probabilities are point-in-time and need not be monotone (cases `continued_trend` 0.17 → 0.16 → 0.15 → 0.15).

---

## 6. Deliverable 3.3 — Spillover

### 6.1 Structure

For each neighbour I set a **constant weekly importation hazard h** (probability that ≥1 new officially confirmed BDBV case of any origin is reported in that country in a given week) and build the cumulative probability as 1 − (1−h)^k. `local_transmission` is Σ_j P(first importation in week j) × c(k−j) × f, with conditional profile **c(d) = 0.06, 0.15, 0.23, 0.29** for d = 0,1,2,3 weeks after importation and a country factor f for detection speed and containment capacity.

The profile is **unchanged from last week**, and this week's evidence is the reason it stays rather than moving: Kenya's single importation produced **eight secondary cases** (four hospital staff, four family), all detected in quarantine and with **no new confirmed case up to 1 November** — importation into a neighbour can and does generate local transmission, but it is containable; Nigeria's importation, with **62 contacts of whom 52 were staff of the second facility**, has produced **no secondary case** (five symptomatic contacts negative by 1 Nov, first contacts completing monitoring on 31 Oct). The two together bracket c(d) where it is.

### 6.2 Hazards and why — the DRC trajectory near each border enters here directly

| Neighbour | h/week (prior) | f | Rationale tied to §1/§2/§4/§5 |
|---|---|---|---|
| **Uganda** | **0.118** (0.115) | 0.80 | Raised slightly on one concrete, dated fact: **Kasindi — the Congolese side of the Mpondwe/Bwera crossing (1,047 passengers/day) in Beni territory — now reports 29 confirmed cases, 16 deaths and two confirmed positives who escaped and were lost to follow-up** (Radio Moto, 30 Oct). Active transmission now sits *on* the second-busiest crossing, and the busiest (Kamango/Busunga, 1,308/day) lies in the same territory, with Beni, Oicha, Mabalako, Mutwanga, Butembo, Katwa and Kalunguta all confirming on 10-29/10-31 and the Presidential Task Force attributing the Beni/Mabalako/Oicha rise to importation from Mandima. The Lake Albert/Ituri axis is also lit (Tchomia 10-29, Kilo 10-30, Bambu 10-28, Nizi/Lita/Mangala 10-31, Aru 10-25). §4/§5 put national exportation pressure flat-to-rising, so the hazard is held constant across the window rather than tapered. Against this, and why the rise is 3% not 30%: **19 weeks with no confirmed case in Uganda**; all 60 contacts of the Kenyan index case discharged symptom-free on 25 October; a mandatory 21-day quarantine for returnees and 21-day supervised quarantine for pupils arriving from DRC; 31 screening points of entry; and — new this week — **the Ugandan border at Kasindi is closed to Congolese travellers**, its reopening being the stated objective of the joint coordination centre established on 29 October. f stays 0.80: the quarantine regime and the new joint centre with two planned transit centres make an imported infection *more* likely to be formally confirmed and *less* likely to seed community spread. Cumulative: 0.118 / 0.222 / 0.314 / 0.395. (The June SEIRD model's 94.2% over 12 weeks is far above what 19 null weeks support; I continue to weight the empirical record heavily.) |
| **CAR** | **0.052** (0.048) | 1.4 | The largest proportional rise again. **Yakoma appears for the first time in SitRep N°167 (28 Oct) with 3 confirmed cases**, making it the second affected health zone of Nord-Ubangi and taking the province from 3 to 6 confirmed cases; the repo explicitly flags **Gbadolite and Yakoma along National Road 24 near the CAR border as newly at-risk** and Ango (Bas-Uele) as creating onward crossing risk towards Zemio in Haut-Mbomou. CAR has the **lowest readiness score in the set (38%)** and its 17 suspected cases to mid-September were all laboratory-negative, so there is no existing chain. Offsets: Nord-Ubangi's last confirmed case is still **19 October** and Bas-Uele's **9 October**, and **CAR is tightening border controls (30 Oct)**. f = 1.4 because weak detection means a first case is more likely to be found only after onward spread. Cumulative: 0.052 / 0.101 / 0.148 / 0.192. |
| **South Sudan** | **0.046** (0.045) | 1.2 | WHO ranks South Sudan the highest risk after Uganda. Haut-Uele remains actively transmitting (Wamba and Isiro 10-31, Pawa, Rungu, Nia-Nia, Lolwa 10-30, Boma Mangbetu 10-26), with active case search at 88.9% then 73.5% of planned sites. The IOM DTM Round 3 corridor evidence (131,956 movements, Nimule 54%, **96%/97% of DRC-route traffic to and from Dungu**) points at a zone that is itself **silent since 18 September**, and frequent movers on that route fell 77% → 57% with 99% Ebola-aware — which is why the hazard rises by only 0.001. The small rise is for the **Bolebole axis, where the community refuses activation of the river-bank control points and threatens the teams (28–29 Oct)**, leaving movements across a Haut-Uele axis unscreened. Readiness 65%; f = 1.2 for slower confirmation than Uganda. Cumulative: 0.046 / 0.090 / 0.132 / 0.172. |
| **Rep. of the Congo** | **0.018** (0.015) | 1.2 | Raised on two concrete items. **IFRC DREF MDRCG031 (published 27 Oct) opens a BVD preparedness operation in Likouala department — the department that faces DRC across the Ubangi — with the trigger met on 9 October**, i.e. RoC itself has formally judged the risk to have risen. On the DRC side, **two Ubangi-river provinces are now affected** (Nord-Ubangi with 6 cases including Yakoma; Sud-Ubangi "newly affected", with no IPC-trained personnel, the Lisawu health centre at 20%, and **the lowest national screening coverage at 85% with 23.4% of travellers refusing at Akula**), while Tshopo remains active on the main river (Makiso-Kisangani 10-29, Kabondo 10-27) under a health-personnel strike. Readiness 50%. Cumulative: 0.018 / 0.036 / 0.053 / 0.070. |
| **Rwanda** | 0.016 | 0.5 | Readiness 94%, best in the set; the June model gave 8.6% over 12 weeks. The DRC trajectory points *away*: Goma's only case ended 2026-05-25 and South Kivu has been silent since 2026-05-29; the North Kivu hotspots are 250–400 km north, though the Butembo–Goma axis is a real corridor. f = 0.5 — an importation is very likely to be caught before it transmits. Cumulative: 0.016 / 0.032 / 0.047 / 0.062. |
| **Burundi** | 0.011 | 1.0 | Held. Last week's driver — three repatriated bodies notified at Kavimvira/Uvira on 20 October with **0.0% swabbed** at a crossing with no isolation facility — has no successor entry this week, and the IFRC corridors (Bujumbura–Goma, Bujumbura–Kivu) still terminate in parts of DRC with no active transmission. The June model put Burundi at 2.0% over 12 weeks; no readiness score is available. Cumulative: 0.011 / 0.022 / 0.033 / 0.043. |
| **Tanzania** | 0.005 | 1.0 | Lake Tanganyika/Kivu crossings originate in South Kivu, silent since May. Readiness 53%. Cumulative: 0.005 / 0.010 / 0.015 / 0.020. |
| **Zambia** | 0.004 | 0.8 | No transmission in Haut-Katanga/Tanganyika; exposure is air/road via Lubumbashi only. Readiness 70%. Cumulative: 0.004 / 0.008 / 0.012 / 0.016. |
| **Angola** | 0.003 | 0.8 | Farthest from any case; Kongo-Central, Kwango and Kinshasa unaffected. Readiness 64%. Cumulative: 0.003 / 0.006 / 0.009 / 0.012. |

Worked example (Uganda `local_transmission` at +3): first-importation weights p₁ = 0.118, p₂ = 0.104076, p₃ = 0.091795; local = (0.118×0.23 + 0.104076×0.15 + 0.091795×0.06) × 0.80 = (0.027140 + 0.015611 + 0.005508) × 0.80 = 0.048259 × 0.80 = 0.038607 → **0.039**.
Worked example (CAR `local_transmission` at +4): (0.052×0.29 + 0.049296×0.23 + 0.046733×0.15 + 0.044303×0.06) × 1.4 = (0.015080 + 0.011338 + 0.007010 + 0.002658) × 1.4 = 0.036086 × 1.4 = 0.050521 → **0.051**.

### 6.3 ANY_NEIGHBOUR and its dependence assumption

Importation events are **positively correlated** across neighbours, because they share one driver — the size and geographic reach of DRC transmission and the general intensity of cross-border movement. I use a partial-independence rule with correlation discount φ = 0.25:

> ANY = max_i p_i + (1 − φ)·[ (1 − Π_i(1 − p_i)) − max_i p_i ]

which by construction satisfies max_i p_i ≤ ANY ≤ 1 − Π(1−p_i) ≤ min(1, Σ_i p_i).

At +1: Π(1−p_i) = 0.882×0.948×0.954×0.982×0.984×0.989×0.995×0.996×0.997 = 0.753191, so 1−Π = 0.246809; max = 0.118; ANY = 0.118 + 0.75×0.128809 = **0.215**, with Σp = 0.273 as the upper bound. At +4: 1−Π = 0.678061, max = 0.395, ANY = 0.395 + 0.75×0.283061 = **0.607** against Σp = 0.982. The local_transmission ANY values (0.014, 0.046, 0.093, 0.146) use the same rule, with 1−Π computed to second order from Σp and Σp² (e.g. at +4: Σp = 0.187374, Σp² ≈ 0.008168, (Σ²−Σp²)/2 = 0.013471 → 1−Π ≈ 0.173903; ANY = 0.061428 + 0.75×0.112475 = 0.145784).

### 6.4 Drivers I could not assess

No cross-border passenger volumes exist in this repository for any border except Uganda's seven points of entry, and even those are static unweighted means over an undated set of 1–4 sitreps per PoE. The IDP matrices stop on 2025-12-22 and the Flowminder short-trip cohorts stop on 2026-06-08, so no concurrent mobility layer covers late October; the only October-dated corridor evidence is the South Sudan DTM round, the IOM multi-country sitrep 24 and the Kasindi coordination report. I have no post-August readiness re-assessment, no Burundi readiness score, no neighbour-side alert or testing-volume series beyond CAR's 17 negatives and the Kenya/Nigeria contact figures, no data on how far the Kasindi border closure actually suppresses crossings (informal routes are not measured anywhere in the repo), and no resolution of where the Nigeria index case was infected. Those gaps are why the non-Uganda hazards are held at low levels with wide implicit uncertainty rather than differentiated more finely.

---

## 7. Deliverable 3.4 — Underreporting (present-state nowcast to 2026-10-31)

### 7.1 Triangulation into one reporting-rate distribution

1. **Observed versus expected CFR.** Among confirmed cases with a resolved outcome, 5,103 deaths and 2,824 recoveries give 5,103/7,927 = **64.4%**; across all confirmed cases, 5,103/10,467 = **48.8%** (Africa CDC's post-harmonisation figure is 51.6%). BDBV is historically the least lethal ebolavirus (~0.30 pooled). Even allowing that recoveries are reported more slowly than deaths (2,540 confirmed cases at the anchor have no recorded outcome) and that access here is poor, a CFR this high reconciles with a true symptomatic CFR near 0.30 only if a large majority of milder true cases are never confirmed. This remains the dominant quantitative constraint.
2. **WHO's own multiplier.** The second IHR EC report estimates the **true epidemic size at 3–4× surveillance** (reporting rate 0.25–0.33) and treats deaths as better ascertained than cases.
3. **The conflicting in-repo estimate, unchanged this week.** epiforecasts' 23 October release (data to 20 Oct) puts cumulative infections at 14,896–32,793 (90% CrI), ~1.5–3.4× confirmed, centrally ≈2.2× → rr ≈ 0.45. I weight it lightly but not at zero: its own diagnostics report the data moved cumulative infections only **−0.07 prior IQRs**, and its target is *infections* (including subclinical) rather than true symptomatic cases. **No new release arrived this week**, which is the main reason the case figure does not move.
4. **Contact-follow-up gaps, now with a benchmark.** At the turn of November, **about 80% of new cases arise outside monitored contact chains** against an Africa CDC benchmark that ≥95% should come from known contacts; only **23% of expected contacts** had ever been traced as of 6 October. Provincial follow-up of *listed* contacts fell to **44.5–73.0% in Tshopo** across 27–31 October under a health-personnel strike and assaults on teams — the lowest in the country every day.
5. **Suspected cases never tested — assessable and largely excluded.** 26 active laboratories with >5,000 samples/day and a laboratory at Biakato, against ~980–1,100 suspected cases in isolation daily in the anchor week. Testing supply is not the binding constraint; the loss is upstream, among people who never present. Active case search covered 88.9% then 73.5% of planned sites in Haut-Uele and 95.1% of structures in Bas-Uele on 29–30 October, which argues the *case* ascertainment floor is not falling.
6. **Care-seeking and access barriers, all dated inside the anchor fortnight.** Tshopo: **no safe and dignified burial and none of six bodies swabbed on 28 October**, 11 burial alerts with no burial on 29 October, resuming 31 October with five burials and one body swabbed. Bas-Uele: provider strike 29–31 October at Buta, Ganga and Viadana with no ring opened, no safe burial and one body swabbed. Treatment centres closed over unpaid wages, four months of arrears at Tchomia, halted services in Beni for want of fuel and central financing. Two Ituri women with suspected symptoms not transferred for lack of an ambulance. Bolebole community refusing control points and threatening teams. Sud-Ubangi: 15% screening refusal, 23.4% at Akula, lowest national coverage. Six North Kivu referral facilities with no triage/emergency service and 11–56% IPC training. Counterweights: 98% of 272,771 travellers screened nationally; refusals in North Kivu/Tshopo still under 2%; the laboratory network intact.
7. **Deaths outside treatment centres — now a three-way divergence.** Africa CDC ≥60% (6 Oct), "at least half" (27 Oct), and **WHO's Dr Patrick Otim, about one third, before testing** (31 Oct / 1 Nov). The newest and most authoritative figure is the lowest, which argues the death pathway is better ascertained than I assumed; the Tshopo and Bas-Uele swab failures argue the opposite in the newly affected provinces.
8. **Could not assess:** any serosurvey, capture–recapture or line-list ascertainment estimate specific to this outbreak; vital-registration completeness; the national share of community deaths actually swabbed; province-specific ascertainment. The width below is set judgmentally, anchored on items 1–3.

**Resulting single reporting-rate distribution** (ever reported as confirmed ÷ true, by onset for cases and date of death for deaths, up to 2026-10-31), expressed as logit-normal:
* **cases:** median **0.325**, 90% interval **0.205–0.500**. logit(0.325) = −0.730888; σ_down = 0.624342/1.645 = 0.379539, σ_up = 0.730888/1.645 = 0.444308.
* **deaths:** median **0.525**, 90% interval **0.350–0.705**. logit(0.525) = +0.100083; σ_down = 0.719122/1.645 = 0.437156, σ_up = 0.771140/1.645 = 0.468778.

Example quantile: cases hi50 = logistic(−0.730888 + 0.674×0.444308) = logistic(−0.431424) = **0.394**; deaths lo50 = logistic(0.100083 − 0.674×0.437156) = logistic(−0.194560) = **0.452**.

**Internal consistency.** Implied true deaths 5,103/0.525 = **9,720**; implied true cases 10,467/0.325 = **32,206**; implied true CFR 9,720/32,206 = **0.302**, on the historical BDBV benchmark. 32,206 sits just inside epiforecasts' 14,896–32,793 infection interval (upper region, as it should for a *symptomatic* target against an *infection* target), and 1/0.325 = 3.08 sits inside WHO's 3–4× band — so the two conflicting external anchors are both honoured, WHO near the median and epiforecasts in the upper tail.

**Change from my prior** (cases 0.325 unchanged; deaths 0.520 → 0.525, interval 0.345–0.705 → 0.350–0.705). Cases unchanged because no new quantitative ascertainment estimate arrived and the two qualitative forces (active case search at high coverage vs two strike-hit provinces) offset. Deaths nudged up by 0.005 only, on item 7's newest and lowest community-death figure, held to a token move because items 6 and 4 point the other way. **Deliberately excluded from this deliverable: the +314 Ituri harmonisation.** Those deaths have been *identified* by the response and are awaiting publication, so under the specification they are pending reports, not never-reported, and belong to the delay side (§8) and to the Numbers revision scenario (§4.4) — not to the underreporting rate.

**Monotone transforms.** `underreporting_rate` = 1 − reporting_rate with bounds swapped (cases lo90 = 1 − 0.500 = **0.500**, median 0.675, hi90 = 1 − 0.205 = 0.795); `underreporting_factor` = 1/reporting_rate, also swapped (cases lo90 = 1/0.500 = **2.00**, median 1/0.325 = **3.08**, hi90 = 1/0.205 = **4.88**; deaths 1.42 / **1.90** / 2.86).

---

## 8. Deliverable 3.5 — Late reporting (cohort of the week ending 2026-11-01)

### 8.1 Signals weighed

* **Right-truncation magnitude.** Not directly measurable: the national file is organised by report date with no onset or date-of-death column and no line list, so the onset-to-confirmation distribution cannot be observed. I infer it from the standing suspect pool, which **thinned slightly this week**: suspected cases in isolation ran 999 / 936 / 1,052 / 1,101 / 1,002 / 980 on 10-26…10-31 (10-25 blank), averaging ≈**1,012** against ≈1,053 the previous week, with ~72 confirmed cases/day — a pool ≈14 days deep, marginally shallower than last week's ≈15.
* **Delay shape — fast component.** 26 decentralised laboratories, >5,000 samples/day, a laboratory at Biakato inside the Ituri epicentre; the 10-07/08 gap in the national series was fully cleared by 10-09; **active case search covered 88.9% / 73.5% of planned sites in Haut-Uele (29/30 Oct) and 95.1% of Bas-Uele structures (30 Oct)**. This is what makes the `+1` bucket by far the largest.
* **Delay shape — dragged component, materially worse for deaths.** The **29 October Ituri harmonisation found +314 deaths across 97% of the province's health zones that had not reached the published series** — a block equal to ~6% of the national cumulative death total, discovered weeks after the events. That is direct, dated proof of a deep and lumpy death-reporting backlog, and of the fact that its release can be reversed within a day. Alongside it: **Tshopo burials and post-mortem swabbing stopped entirely on 28–29 October** (0 of 6 bodies swabbed; 11 burial alerts, no burial) before partially resuming on 31 October; **Bas-Uele's strike produced no safe burials on 29–30 October and one swabbed body at Ganga**; a community-death alert at Buta had to be relayed by the security pillar on 31 October; the Bolebole axis is unscreened and its teams threatened; Pawa's IPC supervisors refuse to work unpaid.
* **Metric differences.** Deaths of already-confirmed patients report almost immediately, but community deaths need an alert, a post-mortem sample and validation — precisely the chain that failed this week in two provinces. WHO's Otim puts ~one third of recorded deaths outside treatment centres before testing; Africa CDC has said ≥60%. Either way the share is large and the chain is interrupted.
* **A counterweight weighed explicitly.** The case series is unusually smooth (weekly residual sd 0.061) and the suspect pool is shallower, so the *case* cohort's truncation should be a touch smaller than last week's.
* **Could not assess:** the actual delay distribution and its provincial variation; the share of the week's cohort already in isolation at week end; whether the Tshopo and Bas-Uele pay disputes settle inside the horizon window; whether the Ituri harmonisation is re-applied (priced in §4.4 at 0.30 over four weeks, but it concerns earlier cohorts, not this one).

### 8.2 Medians and the scenario identities

| | cases | deaths |
|---|---|---|
| `unreported_this_week` (h 0) | **0.358** | **0.515** |
| `late_report_fraction` +1 | 0.183 | 0.250 |
| +2 | 0.075 | 0.100 |
| +3 | 0.037 | 0.050 |
| +4 | 0.021 | 0.030 |
| `still_unreported_fraction` +1 | 0.175 | 0.265 |
| +2 | 0.100 | 0.165 |
| +3 | 0.063 | 0.115 |
| +4 | 0.042 | 0.085 |

Identities on the scenarios: cases 0.183+0.075+0.037+0.021+0.042 = **0.358** ✔ and still_+k = U − Σ_{j≤k} late_+j (0.358−0.183 = 0.175; 0.175−0.075 = 0.100; 0.100−0.037 = 0.063; 0.063−0.021 = 0.042) ✔. Deaths 0.250+0.100+0.050+0.030+0.085 = **0.515** ✔ with the same recursion (0.515−0.250 = 0.265; 0.265−0.100 = 0.165; 0.165−0.050 = 0.115; 0.115−0.030 = 0.085). Relative to my prior (cases 0.365, deaths 0.495) the case cohort eases on the shallower suspect pool and the strong active case search, while the death cohort rises and its tail fattens on the harmonisation evidence and the two-province burial/swab interruption.

### 8.3 Quantiles

U is logit-normal: cases median 0.358 with 90% interval **0.220–0.535** (logit −0.58392; σ_down 0.414535, σ_up 0.440213); deaths median 0.515 with 90% interval **0.350–0.680** (logit +0.060018; σ_down 0.412801, σ_up 0.421735). The component quantities are generated on the same scenarios by multiplying U's log-deviation from its median by a shape factor growing with k — the additional, partly independent uncertainty about *where in the tail* the recovery lands: for `still_unreported` w_k = 1.10/1.18/1.26/1.34 (cases) and **1.14/1.24/1.34/1.44** (deaths, raised from 1.12/1.20/1.28/1.36 because the harmonisation shows death backlogs can sit for weeks); for `late_report_fraction` v_k = 1.12/1.26/1.38/1.48 (cases) and **1.16/1.32/1.46/1.58** (deaths). A bigger backlog is assumed to come with a longer tail, which is what coupling the shape positively to U encodes.

Worked example (cases, `still_unreported` +2, hi90): U's hi90 deviation is ln(0.535/0.358) = +0.401706; ×1.18 = 0.474013; 0.100×e^0.474013 = 0.100×1.60643 = **0.161**. Worked example (deaths, `late_report` +1, lo90): ln(0.350/0.515) = −0.386060; ×1.16 = −0.447830; 0.250×0.63905 = **0.160**.

Because the shape factors are applied to a common U, the identities hold exactly at the median and only approximately elsewhere — as specified — while at **every** quantile level `still_unreported` is non-increasing in k and ≤ `unreported_this_week`: cases hi90 0.272 ≥ 0.161 ≥ 0.104 ≥ 0.072, all ≤ 0.535; cases lo90 0.102 ≥ 0.056 ≥ 0.034 ≥ 0.022, all ≤ 0.220; deaths hi90 0.364 ≥ 0.233 ≥ 0.167 ≥ 0.127, all ≤ 0.680; deaths lo90 0.171 ≥ 0.102 ≥ 0.069 ≥ 0.049, all ≤ 0.350.

---

## 9. Cross-deliverable coherence

**9.1 Numbers ↔ turning points.** They are the same object. The r-grid in §4.1 generates both the predictive quantiles and the regime weights; §5.2 classifies whole paths through the grid's mean and sd of ln r, not the median path alone, and the deaths revision scenario of §4.4 appears in both — as the hi70–hi90 fattening in the Numbers rows and as the `reacceleration` inflation in the turning-point rows (deaths `reacceleration` would be 0.16 at +1 without it, is 0.26 with it). The link is visible in the numbers: the Numbers median 7-day-equivalent case path (506 → 511 → 515 → 519) starts just above the current week's 503 and drifts up, which is why `plateau` is modal at +1 (0.39) and decays while both tails grow; the cases hi90 at +4 (997 new in a week, ~2× the current 503) is the F/G mass, exactly the 0.29 of `reacceleration` at +4, and the cases lo90 at +4 (308, −39%) is the A/B mass inside the 0.35 of `peak_decline`.

**9.2 Numbers ↔ underreporting.** The Numbers CSV forecasts **reported confirmed** counts, so §7's ascertainment levels (0.325 cases, 0.525 deaths) do not scale them. Ascertainment enters only through *change* over the window, and I **assume ascertainment is stable over the next 29 days**: the laboratory network is consolidated rather than expanding, and the forces that could move it — spread into weak-surveillance provinces (Nord-Ubangi/Yakoma with no ETC; Sud-Ubangi with no IPC capacity; two strike-hit provinces) versus high-coverage active case search and a frontline-vaccination ramp — roughly cancel. The identified risks to that assumption are handled as *transmission and backlog* risks in the F/G scenarios and in §8, not as an ascertainment step. The different ascertainment of the two metrics is kept consistent with the reported death-to-case relationship: the reported cumulative CFR moves from 0.488 to 0.493 (organic) or 0.501 (with revision mass) across the window, which under rr_cases = 0.325 and rr_deaths = 0.525 implies a true CFR of 0.302 at the anchor and 0.305 at +4 — the forecast does not smuggle in a change in true lethality, it carries forward the observed drift in the *reported* weekly ratio plus a priced reporting correction.

**9.3 Late reporting ↔ underreporting.** The two partition the missing reports exactly: §7 covers reports that never arrive, §8 the delay among reports that do; the +314 Ituri block is explicitly assigned to the delay side (and to §4.4), not to §7. The implied share of the 2026-11-01 cohort's *true* cases confirmed by +k is reporting_rate × (1 − still_unreported_+k):

| | +1 | +2 | +3 | +4 | eventual |
|---|---|---|---|---|---|
| cases | 0.325×0.825 = **0.268** | 0.325×0.900 = **0.293** | 0.325×0.937 = **0.305** | 0.325×0.958 = **0.311** | 0.325 |
| deaths | 0.525×0.735 = **0.386** | 0.525×0.835 = **0.438** | 0.525×0.885 = **0.465** | 0.525×0.915 = **0.480** | 0.525 |

These are plausible: a week after the cohort closes, about 27% of its true cases and 39% of its true deaths are on the books; four weeks out, 31% and 48%, with 67.5% and 47.5% never to be confirmed. Nothing exceeds the ever-reported ceiling and both sequences increase in k, as they must.

**9.4 Late reporting ↔ numbers.** The Numbers forecast is of **reported** counts by report date, which at any week include late arrivals from earlier onset cohorts. I assume the ordinary backlog is in **steady state**: each week loses ~36% of its own cases to truncation and recovers a similar share of earlier weeks', so the reported weekly total is an unbiased, lagged image of incidence and no routine backlog bump is added. This is the same assumption that licenses using the raw weekly counts of §2.1 for the growth fit. Two explicit consistency checks. (a) **The one departure from steady state is priced, not ignored**: the +314 Ituri block is an abnormal, already-identified backlog, and it appears in Numbers as the deaths revision scenario (0.12/0.20/0.26/0.30) — it does *not* also inflate §8's cohort, because it belongs to earlier cohorts. (b) If the Tshopo and Bas-Uele strikes and the halted Beni services produce a visible dip in early November, §8's `+2`/`+3` buckets say it should be substantially recovered inside the horizon window, which is why §5's `peak_decline` rises only gradually and the Numbers lower tail is not pushed further down.

**9.5 Spillover ↔ the rest.** Same anchor (2026-10-31), same horizon dates, same hotspot read. The DRC trajectory enters each neighbour's hazard explicitly: **Uganda's** rise is driven entirely by the §1/§6.2 geography — a 29-case, 16-death cluster with two escaped positives at Kasindi, on the crossing the mobility file ranks second by passenger volume, inside the Beni/Mabalako/Oicha rise that §4.1 feeds into scenarios E/F — tempered by the Kasindi border closure and Uganda's 19 null weeks; **CAR's** rise is driven by the same §1 shift that feeds scenario G (a second Nord-Ubangi health zone on the NR24 corridor towards the CAR border), tempered by Nord-Ubangi's 12 case-free days and CAR's border tightening; **RoC's** rise follows the two affected Ubangi provinces plus RoC's own DREF trigger in Likouala; **South Sudan** is nearly flat because the corridor evidence points at Dungu, which is silent — exactly the offset scenario C/D represents; **Rwanda, Burundi and Tanzania** stay low precisely because the zones nearest them (Goma, South Kivu/Miti-Murhesa) are the ones §1 records as ended. Finally, §7's conclusion that roughly two-thirds of true cases are never confirmed is why the hazards are not scaled down for "small" reported numbers: the true number of infectious travellers is about 3× the reported one, and the Kenya, Nigeria and Switzerland events (all from undetected or already-confirmed travellers moving internationally) are the observable consequence.

---

## 10. Self-check

* **Numbers** — 16 rows (2 metrics × 2 types × 4 horizons). Header matches the specification exactly; all values are non-negative integers; interval ordering lo90 ≤ … ≤ median ≤ … ≤ hi90 holds in all 16 rows. Cumulative ≥ anchor (lowest anywhere is 10,944 > 10,467 for cases and 5,345 > 5,103 for deaths) and non-decreasing across horizons at every one of the 19 quantile levels. At **+1, cumulative = anchor + new at every quantile** (cases lo90 10,467+477 = 10,944; deaths hi90 5,103+628 = 5,731).
* **Turning points** — 40 rows. In every metric–horizon block `plateau + peak_decline + reacceleration = any_substantial_change` (cases +1: 0.39+0.28+0.16 = 0.83; +2: 0.29+0.32+0.23 = 0.84; +3: 0.24+0.34+0.27 = 0.85; +4: 0.21+0.35+0.29 = 0.85; deaths +1: 0.30+0.27+0.26 = 0.83; +2: 0.25+0.31+0.27 = 0.83; +3: 0.22+0.34+0.28 = 0.84; +4: 0.20+0.35+0.29 = 0.84) and `continued_trend + any_substantial_change = 1.00` in all eight. Probabilities are 2 dp in [0,1]; regimes are of **new** cases and new deaths, each metric classified from its own series, derived from the Numbers distribution, and non-monotone across horizons.
* **Spillover** — 80 rows (9 neighbours + ANY_NEIGHBOUR, each 2 events × 4 horizons). Probabilities to 3 dp, non-decreasing across +1…+4 for every country–event pair, `local_transmission ≤ imported_case` in every pair, and `max_i p_i ≤ ANY ≤ min(1, Σ_i p_i)` at all four horizons for both events (imported: 0.118 ≤ 0.215 ≤ 0.273; 0.222 ≤ 0.380 ≤ 0.527; 0.314 ≤ 0.508 ≤ 0.763; 0.395 ≤ 0.607 ≤ 0.982; local: 0.006 ≤ 0.014 ≤ 0.016; 0.019 ≤ 0.046 ≤ 0.056; 0.039 ≤ 0.093 ≤ 0.116; 0.061 ≤ 0.146 ≤ 0.187). Values shown as 0.000 mean "below 0.0005", not impossible.
* **Underreporting** — 6 rows (3 quantities × 2 metrics), no horizon columns, keyed to the anchor. Rates to 3 dp, factor to 2 dp. Transforms verified at the median and the bounds (cases 0.325 → 0.675 → 3.08; lo90 of underreporting_rate 0.500 = 1 − hi90 of reporting_rate; lo90 of the factor 2.00 = 1/0.500; deaths 0.525 → 0.475 → 1.90).
* **Late reporting** — 18 rows (9 per metric). Fractions in [0,1] to 3 dp. Scenario identities hold exactly at the medians for both metrics; `still_unreported` is non-increasing in k and ≤ `unreported_this_week` at every one of the 19 quantile levels for both metrics.
* **Shared-frame columns identical across CSVs** — `forecast_date` = 2026-11-03 in all five; `anchor_date` = 2026-10-31 in all five; `days_from_anchor` = 8/15/22/29 in the three CSVs that carry it (numbers, turning_points, spread); `horizon_date` = 2026-11-08/11-15/11-22/11-29 in those three, and `horizon_week_ending` takes the same four dates in the late-reporting CSV with `current_week_ending` = 2026-11-01.
* **Traceability** — every current-outbreak figure quoted above comes from a file listed in §1 that I opened in this run; every CSV value is reproduced by an arithmetic rule stated in §4–§8. The one explicit disagreement between a qualitative source and the reference series (5,372 vs 5,103 cumulative confirmed deaths) is documented in §2.2 and carried as a priced scenario rather than overriding the series.
* **Safety boundary** — only population-level epidemiological and surveillance material was used. Where repository sources mixed safe public-health context with clinical, laboratory, diagnostic or protocol detail, only the high-level population-health finding was taken (e.g. "26 active laboratories, >5,000 samples/day", "2,448 frontline people vaccinated in Ituri as of 31 October", "the Tumaini ring-vaccination platform trial vaccinated its first participant at Bunia on 23 October"), and no operational, diagnostic, treatment, dosing or experimental-design detail was retrieved, restated or reconstructed.
