# DRC — 2026 Bundibugyo (BDBV) outbreak: consolidated five-deliverable forecast

**forecast_date:** 2026-10-27 (UTC) · **information cutoff:** 2026-10-27T00:00:00Z
**country forecast:** DRC only (neighbours enter only through the spillover deliverable)
**anchor_date:** 2026-10-24 · **anchor cases:** 9,964 · **anchor deaths:** 4,841
**current_week_ending (late reporting):** 2026-10-25
**horizons +1..+4:** 2026-11-01 / 2026-11-08 / 2026-11-15 / 2026-11-22
**days_from_anchor:** 8 / 15 / 22 / 29

Outputs:

| Deliverable | Path | Rows |
|---|---|---|
| Numbers | `forecasts/all/numbers/2026-10-27.csv` | 16 |
| Turning points | `forecasts/all/turning_points/2026-10-27.csv` | 40 |
| Spillover | `forecasts/all/spread/2026-10-27.csv` | 80 |
| Underreporting | `forecasts/all/underreporting/2026-10-27.csv` | 6 |
| Late reporting | `forecasts/all/future_underreporting/2026-10-27.csv` | 18 |

All arithmetic below was done by hand; no code was executed.

---

## 1. Sources actually read in this repository

| File | What I took from it |
|---|---|
| `data/processed/DRC_numerical_data_daily.csv` | The reference national series. Last row = `DRC,2026-10-24,9964,4841,2670,,,1008,` — the latest date on or before the cutoff with both cumulative confirmed metrics populated. Also the full daily history back to 2026-05-14, the 2026-10-07/08 reporting gap, and the suspected-cases-in-isolation column (937 on 10-18 rising to 1,029 / 1,041 / 1,091 / 1,130 / 1,018 / 1,008 on 10-19…10-24). |
| `data/processed/uganda/numerical_data_uganda_numerical_values.csv` | Uganda's May–July 2026 cohort in this outbreak: 20 cumulative confirmed, 15 imported, 5 local, 2 deaths, 18 recoveries, 831 contacts listed, 5,465 travellers screened (rows dated 2026-07-21 / 07-28). Importation precedent for spillover. |
| `data/spread-summaries/spread_summary.json` | Per-location `first_case_date` / `last_confirmed_case_date` / `status` / `spread_pathway`. The week's geographic changes (below), including **Mahagi re-activated with a new first/last case 2026-10-21** after being `ended` since 2026-07-27; **Tchomia active to 2026-10-23** after 21 case-free days; **Mongbwalu active to 2026-10-20** with Rwampara and Bunia active to 2026-10-24 and an explicit pathway note that *"of 15 deaths in a single family from the Mongbwalu health area following a family gathering, 5 occurred in Bunia"*; Nord-Ubangi/Wapinda active to 2026-10-19; Bas-Uele province last confirmed 2026-10-09; and the non-DRC entries Uganda (`ended`, last case 2026-06-21), Kenya (Nairobi, 2026-10-03), **Nigeria / Federal Capital Territory (first and last case 2026-10-20, imported by a woman who travelled from Uganda on 3 October)**, France and Germany (medevac). |
| `data/context-summaries/context_summary.json` | Late-October surveillance, health-system and access entries (all dated, all used below): Nord-Ubangi alert data unusable on 10-20 (210 of 213 unclassified alerts nationally) then usable again on 10-24 (5 alerts, all verified/validated/investigated, 4 transferred) while Bas-Uele, Sud-Ubangi and Tshopo transmitted none; three bodies repatriated from Burundi and Kinshasa notified at Kavimvira/Uvira on 10-20 with **0.0% swabbed**; strike of community-engagement actors in Bunia with Ituri RCCE completeness 13/28 zones (46.4%) on 10-20; Kyaghala hospital 4 of 108 providers trained in IPC; Kitatumba GRH PPE shortage with 15 of 122 providers exposed; Bas-Uele diesel rupture persisting 10-19…10-22, eased by 200 litres on 10-23, 3–5 of 20 control points not reporting on 10-21/23/24 and the lowest national traveller-sensitisation share (88% on 10-23, 91% on 10-24); Isiro ultra-cold-chain generator failure 10-22…10-24 leaving Haut-Uele frontline vaccination "at a standstill"; Ituri Ervebo vaccination suspended 10-19, resumed by 10-24 at a cumulative **1,613** people; North Kivu Ervebo stock exhausted — 472 then **600** vaccinated of a 7,105 zonal target (8.4%) with **zero doses in stock on 10-20** against a provincial target of 36,070; Bulongo (Mutwanga) community resistance to an ETC lifted 10-22; Rungu community reluctance 10-21/22; Pawa school flight and a refused safe burial at Legu 10-22; Wamba — four health establishments closed, Penta-3 coverage 83.8% → 23.9%, TB cure 0%, and **five hidden patients found in the Bakanja health area** on 10-23; Biakato Mayi/Biakato Mines treatment sites unfit (10-23); Bunia survivor follow-up 472 of 717 (65.8%) on 10-23; **Nord-Ubangi has no ETC or isolation facility and its second confirmed case escaped from Wapinda GRH, with a Yakoma family refusing isolation (10-24)**; Bolebole transit centre suspended after a post-death incident (10-24); Katwa GRH with no absenteeism contingency plan (10-24); laboratory capacity now **26 active laboratories and >5,000 samples/day** with the most recent laboratory at Biakato (WHO, 10-19); Kenya — eight secondary cases since the previous report, four hospital staff and four family members, all already quarantined, 45 hospital staff among 135 listed contacts, eight passengers travelled outside Kenya; Nigeria — onset 10-07, care-seeking 10-11, confirmation only 10-20, 44 close contacts, WHO judging the delay to raise concern about undetected exposures. |
| `data/npi-summaries/npi_summary.json` | Late-October non-pharmaceutical actions: infodemic-management training at Beni for the eight hotspot health zones (10-21); media training at Katwa/Butembo (10-22); Bolebole ETC construction continuing but lacking a back-up generator (10-22); suspension of the Bole Bole transit centre (10-24). |
| `data/pharma-summaries/pharma_summary.json` | Population-level response facts only: routine childhood vaccines deployed in Kilo, Damas, Tchomia, Gethy and Boga (10-19); case-management inputs supplied to Butembo, Katwa and Oicha (10-21 and 10-23); a new transit centre operational at Bafwambaya, Nia-Nia (10-22); Bolebole ETC establishment works continuing; Bulongo ETC resistance lifted; adverse-event kits delivered to Mutwanga and Beni (10-22). No clinical, dosing, laboratory or protocol content was taken from this file. |
| `data/web_research/effectiveness_summary.json` | **Uganda's cross-border contact tracing closed out with no secondary infections** — all 60 contacts traced for the Kenyan index case completed 21 days and were discharged; Uganda "remains Ebola-free", Kasese recording no cases (Daily Monitor and Al Jazeera, 10-25) — and in the same records **Uganda imposed a mandatory 21-day quarantine on citizens returning from DRC (10-25)**. Also: unlimited responder "grève sèche" at Nia-Nia from 10-23 suspending epidemiological surveillance, RCCE and IPC, with a 48-hour ultimatum at Rwampara after 77 days without bonuses (10-20…10-25); Katwa PPE stockout, too few beds and partner withdrawal, with >100 cases in three weeks attributed to the zone chief (10-25/26); MSF closing the 100-bed Elikya ETC in Bunia on 10-31 citing sufficient remaining capacity and falling cases in some localities, and >2 weeks with no confirmed case at Nia-Nia (10-20); nosocomial amplification closing the Ania reference health centre in Aru after ~15 new cases including ~10 health workers and family (10-26); two Alimbongo facilities still closed with further infections among quarantined staff, Alimbongo at 19 cases/14 deaths/3 escaped patients within 304 cases for Lubero territory (10-23); Katwa surveillance reporting fewer community deaths week-on-week while three 21-day counters were reset by new cases at Muyisa, Misebere and Kihinga (10-22); Bafwasende with 19 cases, nine deaths and **three escaped positives** (10-25); Tumaini/MATUMAINI ring-vaccination platform trial launched at Bunia 10-23 (`too_early`); 72 of 97 implementing structures barred from field operations pending accreditation (10-15/16); contact tracing — Africa CDC 10-06: only **23% of expected contacts traced**, >70% of new cases outside known contacts, **≥60% of deaths outside treatment centres**; North Kivu 15,974 of 19,511 active contacts followed on 10-22 (**82%**, against 13,021 of 16,510 = 79% on 10-12). |
| `data/web_research/flexible_summary.json` | Spillover and ascertainment priors: WHO stochastic SEIRD 12-week importation probabilities Uganda 94.2%, South Sudan 69.3%, Rwanda 8.6%, Burundi 2.0%; second IHR EC BVD readiness self-assessment CAR 38%, RoC 50%, Tanzania 53%, Angola 64%, South Sudan 65%, Zambia 70%, Rwanda 94%, no data for Burundi; **IOM DTM South Sudan Ebola-preparedness flow monitoring Round 3 (1–30 Sept 2026, published 2026-10-23): 131,956 movements over eight points, Nimule 54% of all counted movements, entries averaging 2,326/day, and on the DRC route 96% of inflow respondents departing from Dungu and 97% of outflow heading there, with daily/weekly frequent movers down from 77% to 57%, 99% Ebola-aware and 98% knowing where to report**; IFRC DREF CAR (17 suspected cases, all laboratory-negative; explicit concern about Bas-Uele proximity to Haut-Mbomou/Mbomou/Basse-Kotto); IFRC DREF Burundi corridors Bujumbura–Goma, Bujumbura–Kivu, Bujumbura–Entebbe; WHO DON622 (2026-10-23) confirming the 2026-08-14 risk assessment still in force — **very high for DRC, high for neighbouring countries, low elsewhere** — and that it "is currently being revised"; second IHR EC report: case-based doubling time 52 days / Rt 1.24, mortality-based doubling 21 days / Rt 1.55, **true epidemic size estimated 3–4× surveillance**, ~13 listed contacts per case, only ~20% of cases found via contact follow-up and ~40% linked to a chain; **epiforecasts BVDOutbreakSize release of 2026-10-23 (data cut-off 2026-10-20): cumulative infections 14,896–32,793 (90% CrI), ~1.5–3.4× laboratory-confirmed cases; latest growth rate 0.001–0.011/day (30% CrI), −0.017 to 0.031 (90%); latest R 1.01–1.15 (30%), 0.93–1.26 (60%), 0.78–1.49 (90%); CFR 0.46–0.52 (30%); province R 90% intervals Ituri 0.71–1.52, Nord-Kivu 0.72–1.58, Haut-Uele 0.6–1.67** — with the authors' own note that the data moved cumulative infections only −0.07 prior IQRs. |
| `data/web_research/other_findings_summary.json` | Reuters/ThePrint (2026-10-26) reporting Congo's public health institute giving **9,964 confirmed cases and a fatality rate of about 48.6% on the Friday** across eight provinces — an independent corroboration of the anchor row (4,841/9,964 = 48.58%); and the five incompatible national totals circulating in the same week. Also the five conflicting accounts of where Nigeria's index patient was infected (Uganda transit after a business trip to eastern Congo / never in DRC and infected in Uganda in September / a Kampala-suburb meeting with relatives returning from DRC / genomic linkage to Kenya's index case / WHO saying the source is unknown), with Africa CDC noting both the Nigerian and Kenyan index cases passed through Entebbe on 3 October. |
| `data/processed/README_bdbv2026_mobility_data.md` | Cross-border point-of-entry passenger volumes into Uganda (static, Imperial MRC GIDA report of 2026-05-18): **Kamango/Busunga 1,308/day, Mutwanga/Mpondwe 1,047, Mahagi/Goli 593, Aru/Vurra 566, Ariwara/Odramacaku 448, Boga/Ntoroko 264, Binza/Busanza 131**. Plus the caveats I rely on: this is the only border with volume data, the IDP matrices end 2025-12-22, and the Flowminder short-trip layers end 2026-06-08. |
| `reasoning/2026-10-20_all-forecast.md`, `forecasts/all/*/2026-10-20.csv` | My own prior for this task (scored in §3). |

**Geography at the anchor (from `spread_summary.json`).** Confirmed case on 2026-10-24: Ituri (Bunia, Rwampara, Nyankunde, Aru, Bambu, Nizi, Lita, Mangala, Mambasa, Mandima), North Kivu (Beni, Butembo, Katwa, Oicha, Kyondo, Kalunguta, Vuhovi, Mabalako, Mutwanga), Haut-Uele (Wamba, Pawa). Confirmed case in the preceding days: Tchomia (10-23), Nia-Nia (10-23), Musienene (10-23), Isiro (10-23), Kabondo (10-23), Komanda (10-22), Rimba (10-22), **Mahagi (10-21)**, Lubero (10-21), Mongbwalu (10-20), Bafwasende (10-20), Tshopo HZ (10-19), Rungu (10-19), Nord-Ubangi/Wapinda (10-19), Makiso-Kisangani (10-17), Boma Mangbetu (10-16), Masereka (10-14), Gety (10-11), Ganga and Bas-Uele province (10-09). Silent/ended: Goma (05-25), South Kivu/Miti-Murhesa (05-29), Ariwara (08-17), Aungba and Gombari (08-20), Buta (08-12), Boga (08-24), Drodro (09-04), Viadana (09-26), Sud-Ubangi/Bulu (09-22), Dungu (09-18). Outside DRC: Uganda `ended` 2026-06-21, Kenya (Nairobi, index 10-03, now with eight secondary cases), **Nigeria (Abuja, confirmed 10-20)**, France and Germany (medevac). Kenya, Nigeria, France and Germany share no land border with DRC and are therefore excluded from the neighbour set by the stated definition; they are used only as evidence about corridors, screening and post-importation dynamics.

**Three geographic movements matter for every deliverable this week.** (i) The epidemic has re-touched the **Lake Albert / Ituri border axis** — Mahagi (593 passengers/day into Uganda) after three months silent, Tchomia after 21 days silent, Aru (566/day) with a nosocomial cluster closing the Ania health centre. (ii) A **family-gathering cluster around Mongbwalu** produced 15 deaths in one family with 5 of them in Bunia, the provincial capital and transport hub — a discrete amplification event that lands in this week's reported deaths. (iii) **Nord-Ubangi** (CAR border) now has three positives including one death, no ETC and an escaped confirmed case, while **Bas-Uele has had no confirmed case since 10-09**, so the CAR-facing risk has shifted west along the Ubangi.

---

## 2. Shared frame (derived once, reused in all five CSVs)

* `forecast_date` = **2026-10-27** (pipeline runtime contract).
* `anchor_date` = **2026-10-24**. The series now extends past last week's anchor; its last row is `DRC,2026-10-24,9964,4841,2670,,,1008,`. There is **no 2026-10-25 or 2026-10-26 row**, so the latest date on or before the cutoff with either cumulative metric reported is 2026-10-24 — a **Saturday**, not a Sunday as last week. Anchors: **cases 9,964**, **deaths 4,841**, both corroborated by Reuters' 2026-10-26 report of the public health institute's 9,964 confirmed cases and ~48.6% fatality rate (4,841/9,964 = 48.58%).
* Horizons = the first four Sundays strictly after 2026-10-27 (a Tuesday): **2026-11-01, 2026-11-08, 2026-11-15, 2026-11-22**. Because the anchor is a Saturday, `days_from_anchor` = **8, 15, 22, 29**, and the `+1` bridging window is **8 days** (25 Oct–1 Nov inclusive) while `+2..+4` are clean 7-day windows. This is handled explicitly in §4.
* `current_week_ending` = the latest Sunday on or before 2026-10-27 = **2026-10-25**, one day after the anchor. Its `horizon_week_ending` values are 11-01, 11-08, 11-15, 11-22 — identical to `horizon_date`.
* Neighbour set = DRC's nine land neighbours: **Angola, Burundi, Central African Republic, Republic of the Congo, Rwanda, South Sudan, Tanzania, Uganda, Zambia**.
* Intervals everywhere: median plus the central 10%…90% intervals; `loX`/`hiX` = the (50−X/2)th/(50+X/2)th percentiles. Normal z-values used throughout: ±1.645, 1.282, 1.036, 0.842, 0.674, 0.524, 0.385, 0.253, 0.126.

### 2.1 Reported weekly series — now Saturday-aligned to the anchor

Because the anchor moved to a Saturday I re-cut the weekly series on Saturdays, so the most recent window ends exactly on the anchor and no partial week is used. Cumulative confirmed cases on consecutive Saturdays: 08-29 6,041 · 09-05 6,604 · 09-12 7,200 · 09-19 7,672 · 09-26 8,067 · 10-03 8,544 · 10-10 8,978 · 10-17 9,455 · 10-24 9,964.

**New confirmed cases per Saturday-week:** 563, 596, 472, 395, 477, 434, 477, **509**.

Cumulative confirmed deaths on the same Saturdays: 2,911 · 3,175 · 3,475 · 3,699 · 3,901 · 4,114 · 4,336 · 4,561 · 4,841.

**New confirmed deaths per Saturday-week:** 264, 300, 224, 202, 213, 222, 225, **280**.

The old Sunday cut is shown for continuity (487, 463, 486 for the weeks ending 10-04, 10-11, 10-18) and is consistent: both alignments agree the series bottomed in late September and has risen since.

**Daily increments inside the anchor week** (10-18…10-24): cases 97, 85, 67, 61, 51, 60, 88 = 509; deaths 41, 44, 41, 40, 30, 46, 38 = 280. The death rise is spread across all seven days (≈40/day against ≈32/day the week before), not a single spike, so it is not a one-day artifact.

**Growth read (current dynamics).** Log-linear fit to the last six Saturday-weeks of cases (x = 0…5 over 09-19…10-24; Σ(x−x̄)² = 17.5; Σ(x−x̄)(ln y) = +0.42415): slope = 0.42415/17.5 = **+0.0242 per week**, weekly ratio exp(0.0242) = **1.0245**. The four-week fit gives +0.0289/week; the eight-week fit (back to 09-05, which includes the 563/596 September peak) gives −0.0224/week. So the honest statement is: **the epidemic fell through September, bottomed around 395–434 new cases a week in late September/early October, and has risen for three consecutive weeks** (434 → 477 → 509). With a BDBV generation interval of about 14 days the six-week fit implies an **Rt proxy = 1.0245² ≈ 1.05**.

Same fit for deaths (Σ(x−x̄)(ln y) = +0.7404): slope = **+0.0423 per week**, ratio 1.0432, Rt proxy ≈ **1.09**.

Independent corroboration: the epiforecasts release of 2026-10-23 (data to 10-20) puts the **latest growth rate at 0.001–0.011 per day (30% CrI)** — +0.7% to +7.9% per week — and the **latest R at 1.01–1.15 (30% CrI), 0.93–1.26 (60%)**. My +2.4%/week case fit sits inside that band, and my Rt proxy of 1.05 sits at its centre. Two independent methods on the same data agree the outbreak is now growing slowly rather than declining.

Residual scatter around the six-week case fit: +0.0882, −0.1141, +0.0502, −0.0685, +0.0018, +0.0424 → SSR = 0.029823, σ̂ = √(0.029823/4) = **0.0864** on the log scale. I use **σ_obs = 0.095** for one week of reported cases (a little above the fitted residual to carry the risk of a late-September-style one-week dip). Deaths-fit residuals: +0.0949, −0.0507, −0.0400, −0.0409, −0.0698, +0.1066 → SSR = 0.031084, σ̂ = **0.0882**; I use **σ_obs = 0.105** for deaths because the 280 week may contain batch-validated community deaths.

**Reported death:case ratio, by Saturday-week:** 224/472 = 0.475, 202/395 = 0.511, 213/477 = 0.447, 222/434 = 0.512, 225/477 = 0.472, **280/509 = 0.550**. Last three weeks pooled: 727/1,420 = **0.512**; last six weeks pooled: 1,366/2,764 = **0.494**. The ratio has drifted up from the ≈0.47 I used last week. Log-sd of the six weekly ratios = **0.074**, which sets the forward ratio uncertainty in §4.4.

**Reporting artifacts noted.** The 2026-10-07/08 gap was fully cleared by 10-09 and is outside every window used here. No new gap appears in 10-19…10-24. The one anomaly is the **death step** (225 → 280). I treat it as **part real and part catch-up**: real because the Mongbwalu family-gathering cluster of 15 deaths (5 in Bunia) is documented in `spread_summary.json` and lands in exactly this period, and because North Kivu and Ituri both report capacity strain; catch-up because Africa CDC puts ≥60% of deaths outside treatment centres, so batch validation of community deaths is a standing feature. **Qualitative sources vs the series:** no disagreement with the anchor counts (Reuters corroborates 9,964/48.6%), but `other_findings_summary.json` records five incompatible national totals circulating in the same week (9,964 vs 9,816 vs ">9,800" vs ">9,700" vs "at least 4,000 deaths") — I use the INSP/Reuters 9,964/4,841 figures, which are the ones the processed series carries.

---

## 3. Scoring my previous forecast (`2026-10-20`, anchor 2026-10-18: 9,552 cases / 4,602 deaths)

The prior's `+1` horizon was 2026-10-25, for which the series has no row; I score against 2026-10-24 and against a one-day extrapolation at the realised ≈69 cases/day and ≈38 deaths/day.

| Quantity | Prior median (90% interval) | Observed | Where it landed |
|---|---|---|---|
| Cumulative cases, +1 (2026-10-25) | 10,025 (9,930–10,179) | 9,964 at 10-24; ≈10,033 extrapolated to 10-25 | ≈52nd percentile — **essentially exact** |
| New cases, +1 | 473 (378–627) | 412 over six days; ≈481 over seven | ≈52nd percentile |
| Cumulative deaths, +1 (2026-10-25) | 4,824 (4,773–4,909) | 4,841 at 10-24; ≈4,879 extrapolated | between hi70 (4,874) and hi80 (4,888), ≈**87th percentile** |
| New deaths, +1 | 222 (171–307) | 239 over six days; ≈277 over seven | ≈87th percentile |
| ANY_NEIGHBOUR imported_case, +1 (0.192) | — | No neighbour reported a confirmed case by 10-25; Uganda's health minister said on 10-25 that Uganda remains Ebola-free | not contradicted |
| Underreporting cases median 0.315 | — | epiforecasts (10-23) implies ≈1/2.2 ≈ 0.45 centrally; WHO IHR EC implies 0.25–0.33 | prior sat at the low end of the new evidence range |

**Read.** The flattening I applied last week fixed the case forecast — it landed at the median after being at the 68th percentile the week before. **Deaths did not: they overshot for a second consecutive week, and by more (69th → 87th percentile).** That is a systematic, identifiable miss: I pinned the forward death:case ratio to the realised 0.470 while the realised ratio kept climbing (0.455 → 0.472 → 0.550).

**Changes made this week as a result.**
1. The central weekly ratio moves from 0.985 (−1.5%/week) to **1.009 (+0.9%/week)**, and the scenario grid's *mean* from 0.981 to **1.011**, matching both the six-week Saturday fit (+2.4%) and the epiforecasts latest growth band, while staying below the raw four-week fit because the eight-week view is flat-to-down.
2. The forward death:case ratio is raised from 0.470 to **0.505** at +1/+2, trimmed only to 0.500/0.495 at +3/+4; the death baseline is raised from 226 to **250/week**. Both now sit between the three-week pooled ratio (0.512) and the six-week pooled ratio (0.494) rather than below both.
3. The death:case-ratio uncertainty term is widened from 0.06–0.09 to **0.07–0.10** per horizon, because the realised ratio's weekly log-sd is 0.074 and the direction of drift is unresolved.
4. Turning-point mass moves decisively: last week `peak_decline` carried 0.18–0.29 for cases; this week it carries 0.38–0.40 for cases and 0.49–0.65 for deaths — not because I expect a turn, but because the classification is *relative to the current week*, and the current week (509 cases, 280 deaths) sits above the fitted level, so "net lower than now" is now the modal outcome at short horizons. See §5.
5. Underreporting for cases is nudged **up** (0.315 → 0.325) and its upper bound widened (0.480 → 0.500) to accommodate the epiforecasts estimate, the first in-repo quantitative ascertainment estimate that disagrees with WHO's 3–4×; deaths are nudged **down** (0.530 → 0.520) on this week's specific death-pathway evidence.
6. Spillover: Uganda's weekly hazard rises 0.105 → 0.115 and CAR's 0.040 → 0.048, with Uganda's post-importation factor *lowered* (0.9 → 0.80) because of the new mandatory 21-day quarantine; the local-transmission conditional profile is raised across the board because Kenya's single importation produced eight secondary cases.

---

## 4. Deliverable 3.1 — Numbers

### 4.1 One joint distribution

Every number comes from a single generative structure, which also generates the turning-point probabilities:

> weekly new reported confirmed cases at a point m weeks ahead of the baseline midpoint = **b · r^m · exp(ε)**, with b = 492, r a scenario-level weekly ratio drawn from a seven-point grid, and ε reporting noise.

**Handling the 8-day bridge.** The baseline b is the weekly rate centred on the week ending 2026-10-24, whose midpoint is 3 days before the anchor = −0.429 weeks. The `+1` window covers days 1–8 after the anchor (midpoint day 4.5 = +0.643 weeks); `+2`…`+4` cover days 9–15, 16–22, 23–29 (midpoints days 12, 19, 26 = 1.714, 2.714, 3.714 weeks). So the growth exponents from the baseline midpoint are **m = 1.071, 2.143, 3.143, 4.143**, and `+1` additionally carries the **8/7 = 1.1429** day-count factor.

**Baseline b = 492.** The last three Saturday-weeks are 477, 434, 509 (mean 473.3); the last two average 493; the 14-day rate to 10-24 is 986/14 = 70.4/day = 493/week; the last single week is 509. I take **b = 492**, i.e. the two-week rate, because the week-to-week residual σ of ≈0.09 makes a single week an unreliable level estimate and the 509 week contains a documented one-off cluster.

**Scenario grid for r:**

| Scenario | r | weight | ln r | interpretation |
|---|---|---|---|---|
| A | 0.84 | 0.05 | −0.17435 | the September decline resumes and generalises |
| B | 0.91 | 0.12 | −0.09431 | clear national decline (MSF's "falling cases in some localities" becomes national) |
| C | 0.97 | 0.21 | −0.03046 | mild decline; the 509 week was mostly noise plus a one-off cluster |
| D | 1.01 | 0.25 | +0.00995 | the current near-flat level persists |
| E | 1.06 | 0.20 | +0.05827 | the three-week rise continues at its observed pace |
| F | 1.12 | 0.12 | +0.11333 | response disruption bites (Nia-Nia strike, accreditation freeze, Katwa PPE stockout) |
| G | 1.22 | 0.05 | +0.19885 | a new provincial focus (Nord-Ubangi, Tshopo) or the Mongbwalu/Bunia chain takes off |

Weighted mean ln r = (0.05)(−0.17435)+(0.12)(−0.09431)+(0.21)(−0.03046)+(0.25)(0.00995)+(0.20)(0.05827)+(0.12)(0.11333)+(0.05)(0.19885) = −0.0087175 − 0.0113172 − 0.0063966 + 0.0024875 + 0.0116540 + 0.0135996 + 0.0099425 = **+0.011252** (mean r = 1.0113).
Variance of ln r = Σ w(ln r − mean)² = 0.0017224+0.0013372+0.0003654+0.0000004+0.0004421+0.0012504+0.0017597 = **0.0068775** → **sd(ln r) = 0.0829**.
Cumulative weights A 0.05, B 0.17, C 0.38, D 0.63, …; interpolating at scenario midpoints the **median r = 1.009**.

**Why this grid.** Upward mass rests on: three consecutive rising weeks (434 → 477 → 509); the death series rising faster still; epiforecasts' latest R of 1.01–1.15 (30% CrI) with province-level R intervals that all straddle 1 (Ituri 0.71–1.52, Nord-Kivu 0.72–1.58, Haut-Uele 0.6–1.67); an unlimited responder strike suspending surveillance, RCCE and IPC at Nia-Nia from 23 October with a parallel ultimatum at Rwampara; Katwa reporting a PPE stockout, too few beds and partner withdrawal with >100 cases in three weeks; nosocomial amplification closing the Ania health centre in Aru (~15 cases) and two Alimbongo facilities still shut; re-ignition at Mahagi and Tchomia and three reset 21-day counters at Muyisa, Misebere and Kihinga; a province (Nord-Ubangi) with confirmed cases and **no isolation capacity at all**, from which a confirmed case has already escaped. Downward mass rests on: Nia-Nia >2 weeks without a confirmed case; MSF closing a 100-bed ETC in Bunia on the stated basis that capacity is sufficient and cases are falling in some localities; Katwa's surveillance pillar reporting fewer community deaths week-on-week; Bas-Uele with no confirmed case since 9 October; 26 laboratories and >5,000 samples/day so detection is not supply-limited; Bulongo community resistance to an ETC lifted; the Isiro ETC expanded to 50 beds and a new transit centre at Bafwambaya.

**Intervention effects inside the window — assessed, not assumed.** I looked for a pharmaceutical effect and conclude it cannot move national incidence within 29 days. Ervebo frontline vaccination stands at **1,613 cumulative in Ituri** (resumed 10-24 after a suspension on 10-19) and **600 of a 7,105 Beni zonal target (8.4%) in North Kivu with zero doses in stock on 10-20**, against a North Kivu provincial target of 36,070 across 15 health zones; Haut-Uele vaccination is **at a standstill** because the Isiro generator has failed and the two ultra-cold-chain units cannot be started (10-22…10-24); Bas-Uele has insufficient vaccine and funds and non-operational ultra-cold-chain units. The Tumaini/MATUMAINI ring-vaccination platform trial launched at Bunia on 23 October is recorded `too_early` and is a trial, not a coverage programme. So roughly 2,200 frontline people are vaccinated nationally — too few, and too concentrated on health workers rather than community contacts, to bend national incidence in four weeks, although it plausibly trims nosocomial amplification late in the window (one reason C/D carry the most weight rather than E/F). Non-pharmaceutical effects inside the window are **negative on balance**: the Nia-Nia/Rwampara strikes, the Bunia community-engagement strike, the Katwa PPE stockout and partner withdrawal, and the 72-of-97 accreditation freeze; positives (Bolebole and Bulongo ETCs, Bafwambaya transit centre, Isiro 50 beds, infodemic training) are real but small and partly offset by the Bolebole transit centre's suspension on 24 October. I therefore model no step change, only the shallow upward drift already in the data.

### 4.2 Case medians and spread

Medians: `new` = b · (8/7 at +1) · r^m with r = 1.009 (ln r = 0.0089599):
+1: 492 × 1.142857 × e^(0.0089599×1.071) = 562.29 × 1.009642 = **567.7 → 568**
+2: 492 × e^(0.0089599×2.143) = 492 × 1.019285 = **501.5 → 501**
+3: 492 × e^(0.0089599×3.143) = 492 × 1.028561 = **506.1 → 506**
+4: 492 × e^(0.0089599×4.143) = 492 × 1.037819 = **510.6 → 511**

Note the shape: `+1` is larger simply because it spans 8 days; on a 7-day-equivalent basis the median path is 497 → 501 → 506 → 511, i.e. a flat-to-very-slightly-rising path that starts just below the current week's 509.

Log-sd of a single horizon window: s_k = √(m_k²·0.0068775 + σ_obs² + σ_b²) with σ_obs = 0.095 and baseline uncertainty σ_b = 0.045:
s₁ = √(0.0078890+0.009025+0.002025) = **0.1376**; s₂ = √(0.0315847+0.011050) = **0.2065**; s₃ = √(0.0679350+0.011050) = **0.2810**; s₄ = √(0.1180534+0.011050) = **0.3593**.
Right skew is applied as a two-piece lognormal: σ_down = 0.92·s_k, σ_up = 1.15·s_k (an outbreak that resumes growth can do so faster than it can shrink).

Worked example (cases, +1): lo90 = 567.7·exp(−1.645×0.12661) = 567.7×0.81198 = 461.0 → **461**; hi90 = 567.7·exp(1.645×0.15826) = 567.7×1.29736 = 736.5 → **737**. The same two lines, with s₂, s₃, s₄, produce the +2…+4 rows.

**Interval width across horizons.** The 90% width goes 461–737 (ratio 1.60), 367–741 (2.02), 331–861 (2.60), 296–1,008 (3.41). It widens because scenario uncertainty in r compounds as m² in the variance (m·sd(ln r) in the sd), while the reporting-noise term stays fixed at one window's worth — at +1 noise dominates (0.095 of 0.138) and by +4 trend uncertainty dominates (0.344 of 0.359).

### 4.3 Cumulative cases

Cumulative = 9,964 + Σ of window counts along each path. Quantiles do not add, so I evaluated the **path sum** scenario by scenario, S_k = 562.29·r^1.071 + 492·(r^2.143 + … + r^m_k), and read its quantiles by interpolating ln S at the scenario cumulative-weight midpoints (A 0.025, B 0.11, C 0.275, D 0.505, E 0.73, F 0.89, G 0.975 → z = −1.960, −1.227, −0.598, +0.0125, +0.613, +1.227, +1.960), then widened for reporting noise, which partially averages across the k windows (σ_sum ≈ √((σ_obs/√k)² + σ_b²)).

Scenario path sums (worked): at r = 0.84, S₂ = 466.52 + 338.58 = 805.10; at r = 1.01, S₂ = 568.31 + 502.60 = 1,070.91; at r = 1.22, S₂ = 695.76 + 753.42 = 1,449.18. Interpolating ln S₂ at z = 0 gives 6.97496 → **S₂ median = 1,069.5**, which matches the sum of the two window medians (568 + 501 = 1,069) as it should for a near-symmetric r distribution. Scenario spread (5–95) = (7.27876 − 6.69097)/3.92 = 0.14995; reporting term √((0.095/√2)² + 0.045²) = 0.08086; total = √(0.022485+0.006538) = 0.17036, so the **inflation on scenario log-deviations is 1.1361**. Example: lo90 deviation −0.23125 × 1.1361 = −0.26273 → 1,069.5 × 0.76898 = 822 → cumulative 9,964 + 822 = **10,786**; hi90 1,069.5 × 1.32007 = 1,412 → **11,376**.
At +3 and +4 the scenario medians are S₃ = 1,575.8 and S₄ = 2,086.9 (again equal to the sums of the window medians) with inflations **1.0623** and **1.0347**.

At **+1 the cumulative quantiles are exactly anchor + the new quantiles** (one window in the sum), e.g. 9,964+461 = 10,425 and 9,964+737 = 10,701. Cumulative quantiles are ≥ the anchor everywhere and non-decreasing across horizons at every quantile level (lo90: 10,425 ≤ 10,786 ≤ 11,108 ≤ 11,388; hi90: 10,701 ≤ 11,376 ≤ 12,194 ≤ 13,160).

### 4.4 Deaths

Two independent reads, now agreeing after last week's miss:
* **From the deaths series itself:** base 250 (two-week rate 505/14 = 36.07/day = 252.5/week; three-week mean 242; last week 280), weekly ratio 1.009 → 288.5 / 254.8 / 257.1 / 259.5 across +1…+4 (with the 8/7 factor at +1).
* **From cases × ratio:** 567.7 / 501.5 / 506.1 / 510.6 × 0.505, 0.505, 0.500, 0.495 → 286.7 / 253.3 / 253.0 / 252.7.

Published medians are the average of the two reads: **288, 254, 255, 256**. The forward ratio of 0.505 sits between the six-week pooled 0.494 and the three-week pooled 0.512, and is trimmed only slightly at +3/+4 because the capacity evidence is genuinely mixed (Isiro expanded to 50 beds, Butembo/Katwa/Oicha resupplied, Bulongo ETC unblocked, Bafwambaya transit centre opened — against a Katwa PPE stockout with too few beds, a province with no ETC at all, 34%-equivalent care outside Ebola-equipped facilities and treatment sites where bodies are decontaminated in the same room as living patients).

Deaths carry one extra uncertainty term — the death:case ratio (log-sd 0.07, 0.08, 0.09, 0.10 at +1…+4, against a realised weekly ratio log-sd of 0.074) — plus a slightly larger observation and baseline noise (σ_obs = 0.105, σ_b = 0.05):
s₁ = √(0.0078890+0.011025+0.0025+0.0049) = **0.1622**; s₂ = **0.2270**; s₃ = **0.2993**; s₄ = **0.3763**, same two-piece skew. Example: lo90(+1) = 287.6·exp(−1.645×0.14923) = 287.6×0.78232 = 225.0 → **225**; hi90 = 287.6×1.35912 = **391**.

Cumulative deaths use the same path-sum machinery on scenario-specific death sums (S₂ median 541.9, S₃ 797.2, S₄ 1,053.4 — again equal to the sums of the window medians) with larger inflations (**1.2314, 1.1249, 1.0807** at +2/+3/+4) because of the ratio term. Medians: 4,841+542 = **5,383**, 4,841+797 = **5,638**, 4,841+1,053 = **5,894**.

**Coherence check:** median cumulative death:case ratio at +4 is 5,894/12,051 = **0.489** versus 4,841/9,964 = **0.486** at the anchor — a very slight rise, which is what a flat-to-rising epidemic with saturated treatment capacity and a recently climbing weekly ratio should produce. I did not build in an improvement because the capacity evidence this week is net negative in North Kivu, the province with the highest provincial CFR.

---

## 5. Deliverable 3.2 — Turning points

### 5.1 Current dynamics, per metric, on its own series

* **New confirmed cases.** 563, 596, 472, 395, 477, 434, 477, **509** over the last eight Saturday-weeks. Six-week log-linear slope **+0.0242/week** (ratio 1.0245, Rt proxy ≈ 1.05); four-week slope +0.0289/week; eight-week slope −0.0224/week. The series bottomed at 395–434 in late September / early October and has risen for three consecutive weeks. **Regime: shallow re-acceleration from a late-September trough — a mild upward drift, not exponential growth.** Corroborated by epiforecasts' latest R of 1.01–1.15 (30% CrI).
* **New confirmed deaths.** 264, 300, 224, 202, 213, 222, 225, **280**. Six-week slope **+0.0423/week** (ratio 1.0432, Rt proxy ≈ 1.09); the last week is 24% above the week before, spread evenly across all seven days. **Regime: rising, steeper than cases, with the current week elevated above its own local level (280 against a three-week mean of 242).** Each metric's regime was read from its own series; they agree in direction and differ in degree.

### 5.2 How the regimes are derived from the Numbers distribution

Classification is on the **net endpoint change** of the *new*-case (and new-death) curve: R_k = (7-day-equivalent new in the window ending `horizon_date`) ÷ (new in the current week), i.e. ÷509 for cases and ÷280 for deaths. The `+1` window is rescaled by 7/8 so the comparison is like-for-like. On every path, ln R_k = m_k·ln r + ln(b/current) + ε. This is the identical r-grid used for Numbers — I classify whole paths and sum their weights, not just the median path. Because the scenario distribution of ln r is near-symmetric, I evaluate the path weights through its normal summary (mean +0.011252, sd 0.0829) rather than by enumerating seven atoms, which gives the same answer to two decimals.

Means: cases μ_k = m_k(0.011252) + ln(492/509) = m_k(0.011252) − 0.033971 → **−0.0219, −0.0099, +0.0014, +0.0126**. Deaths μ_k = m_k(0.011252) + ln(250/280) + ln f_k (f = the small ratio trims 0.9969/0.9973/0.9922/0.9869) = **−0.1044, −0.0919, −0.0858, −0.0799**.

The sign of these means is the key fact: *because the current week sits above the fitted level for both metrics (509 against b = 492; 280 against b = 250), the central expectation on the reported series is a small net step down from now, even though the underlying trend is upward.* For deaths the gap is large (280 vs 250 = −11%), which is why `peak_decline` dominates at +1.

For classification I damp — but do not remove — pure week-to-week reporting jitter (σ_rep = 0.70 σ_obs = 0.0665 for cases, 0.0735 for deaths, plus σ_b and, for deaths, a ratio term at 70% of the forward value). A regime statement is about the sustained level at the endpoint, not about one sitrep's wobble; keeping 70% of the noise still lets reporting artifacts move regimes, as required.
Resulting classification sd: **cases 0.1197, 0.1950, 0.2727, 0.3529; deaths 0.1372, 0.2082, 0.2842, 0.3634**.

**Bands** (documented judgment call). Because the current regime is a *shallow upward drift*, the bands are oriented upward and any sustained net fall is a turn:
* `plateau`: |ln R_k| < p_k, p_k = 0.04 + 0.012k → ±5.2%, ±6.4%, ±7.6%, ±8.8% (the upward drift stalls to flat)
* `continued_trend`: +p_k ≤ ln R_k < τ_k (the current mild rise persists at roughly its pace)
* `reacceleration`: ln R_k ≥ τ_k, τ_k = 0.035k + 0.08 for cases → +11.5%, +15.0%, +18.5%, +22.0%; τ_k = 0.040k + 0.09 for deaths → +13.0%, +17.0%, +21.0%, +25.0% (deaths get a wider band because their current trend is already steeper)
* `peak_decline`: ln R_k ≤ −p_k (a net turn downward from a currently rising curve)

Worked example (cases, +1): P(reacceleration) = P(X ≥ 0.115) with z = (0.115+0.021920)/0.11973 = 1.1436 → 1−Φ = 0.1264. P(X ≥ 0.052), z = 0.6174 → 0.2685, so P(continued_trend) = 0.2685 − 0.1264 = 0.1421. P(peak_decline) = Φ((−0.052+0.021920)/0.11973) = Φ(−0.2512) = 0.4008. P(plateau) = 1 − 0.4008 − 0.2685 = 0.3307. Rounded to 2 dp with the sum forced to 1.00: 0.14 / 0.33 / 0.40 / 0.13.

| Metric | Horizon | continued | plateau | peak_decline | reaccel | any_substantial |
|---|---|---|---|---|---|---|
| cases | +1 | 0.14 | 0.33 | 0.40 | 0.13 | 0.86 |
| cases | +2 | 0.15 | 0.26 | 0.39 | 0.20 | 0.85 |
| cases | +3 | 0.14 | 0.22 | 0.39 | 0.25 | 0.86 |
| cases | +4 | 0.14 | 0.20 | 0.38 | 0.28 | 0.86 |
| deaths | +1 | 0.08 | 0.23 | 0.65 | 0.04 | 0.92 |
| deaths | +2 | 0.12 | 0.22 | 0.55 | 0.11 | 0.88 |
| deaths | +3 | 0.14 | 0.20 | 0.51 | 0.15 | 0.86 |
| deaths | +4 | 0.14 | 0.19 | 0.49 | 0.18 | 0.86 |

Reading: `continued_trend` is never the modal regime — a +2.4%/week drift is barely distinguishable from flat at these noise levels, so the band that describes it is narrow relative to the predictive spread the Numbers CSV already shows. `peak_decline` is large and *does not* mean I expect the epidemic to turn: it means the latest reported week is above the fitted level, so "net lower than this week" is the single most likely endpoint, most strongly for deaths at +1 (0.65) where the 280 sits 12% above the 250 baseline. As k grows the mean path climbs back through the current level, so `peak_decline` falls (deaths 0.65 → 0.49) and `reacceleration` rises (cases 0.13 → 0.28, deaths 0.04 → 0.18). Probabilities are point-in-time and deliberately non-monotone (cases `continued_trend` 0.14 → 0.15 → 0.14 → 0.14).

---

## 6. Deliverable 3.3 — Spillover

### 6.1 Structure

For each neighbour I set a **constant weekly importation hazard h** (probability that ≥1 new officially confirmed BDBV case of any origin is reported in that country in a given week) and build the cumulative probability as 1 − (1−h)^k. `local_transmission` is then Σ_j P(first importation in week j) × c(k−j) × f, with a conditional profile **c(d) = 0.06, 0.15, 0.23, 0.29** for d = 0,1,2,3 weeks after importation and a country factor f for detection speed and containment capacity. **I raised the profile from last week's 0.05/0.13/0.20/0.25**: Kenya's single imported case produced **eight secondary cases, four of them hospital staff**, which is direct, dated evidence from this outbreak that importation into a well-resourced neighbour does generate local transmission. That the eight were all already quarantined (WHO calls the chains "traceable") is why the rise is modest rather than large.

### 6.2 Hazards and why (the DRC trajectory near each border enters here directly)

| Neighbour | h/week | f | Rationale, tied to §1/§2/§4/§5 |
|---|---|---|---|
| **Uganda** | 0.115 (was 0.105) | 0.80 (was 0.9) | Raised on geography. §1 records the epidemic re-touching the Lake Albert / Ituri border axis in the anchor week: **Mahagi confirmed a new case on 2026-10-21** after being `ended` since 27 July (Mahagi/Goli = 593 passengers/day), **Tchomia on 10-23** after 21 case-free days, **Aru on 10-24** (Aru/Vurra 566/day) with nosocomial amplification closing the Ania health centre, and **Bunia on 10-24**, described in `spread_summary.json` as "a commercial and transport hub with substantial population mobility and cross-border movement". The North Kivu cluster on the two busiest crossings — Kamango/Busunga 1,308/day in Beni territory, Mutwanga/Mpondwe 1,047/day — remained active throughout (Beni, Oicha, Mabalako, Kalunguta, Mutwanga, Butembo, Katwa all 10-24). §4/§5 put the national trajectory flat-to-rising rather than declining, so exportation pressure does not fall over the window. The **Nigeria case** adds weight: it travelled from Uganda on 3 October and every available account places an exposure event on Ugandan soil (Swiss authorities say infection in Uganda in September; Uganda says a Kampala-suburb meeting with relatives returning from DRC; Africa CDC notes both the Nigerian and Kenyan index cases passed through Entebbe on 3 October; WHO says the source is unknown), so an exposure in Uganda went unrecognised at the time. Against this: **18 weeks with no confirmed case in Uganda** (last case 2026-06-21) despite continuous exposure; **all 60 contacts traced for the Kenyan index case completed 21 days symptom-free and were discharged on 10-25**; and Uganda **imposed a mandatory 21-day quarantine on citizens returning from DRC on 10-25**. The quarantine is the reason f falls to 0.80: it makes an imported infection *more* likely to be confirmed formally and *less* likely to seed community spread. The June WHO SEIRD model's 94.2% over 12 weeks is far above what 18 null weeks support, so I continue to weight the empirical record heavily: h = 0.115 gives 0.115 / 0.217 / 0.307 / 0.387. |
| **CAR** | 0.048 (was 0.040) | 1.4 | The largest proportional rise. The CAR-facing risk moved west: **Bas-Uele has had no confirmed case since 2026-10-09**, but **Nord-Ubangi now has three positives including one death**, its second confirmed case **escaped from isolation at Wapinda GRH**, a family at Yakoma is refusing isolation, and the province has **neither an ETC nor any isolation facility** (all INSP, 10-24; Actualite.cd, 10-26). Its alert data were unusable on 10-20 and only came back on 10-24. CAR has the **lowest readiness score of all neighbours (38%)** and the DRC-side points of entry nearest it are the ones recorded at 46–49% functional with a non-operational border-hygiene service. 17 CAR suspected cases to mid-September were all laboratory-negative, so there is no evidence of an existing chain. f = 1.4 because weak detection means a first case is more likely to be found only after onward spread. |
| **South Sudan** | 0.045 (unchanged) | 1.2 | WHO ranks South Sudan the highest risk after Uganda. Haut-Uele remains one of the actively transmitting provinces — Wamba and Pawa on 10-24, Isiro 10-23, Rungu 10-19, Boma Mangbetu 10-16. The new **IOM DTM Round 3** (Sept 2026, published 10-23) shows 131,956 movements over eight points with Nimule at 54%, and on the DRC route **96% of inflow respondents departing from Dungu and 97% of outflow heading there** — a single, intense corridor into exactly the province that is still transmitting. Two offsets hold the hazard flat rather than raising it: **Dungu itself is `silent`** (last case 2026-09-18), and the frequent-mover share on the DRC route fell from 77% in August to 57% in September, with 99% Ebola-aware and 98% knowing where to report. Readiness 65%; f = 1.2 for slower confirmation than Uganda. |
| **Rwanda** | 0.016 (unchanged) | 0.5 | Readiness 94%, the best in the set; the June model gave 8.6% over 12 weeks. The DRC trajectory points *away*: Goma's only case ended 2026-05-25 and South Kivu has been silent since 2026-05-29; the North Kivu hotspots (Beni, Butembo, Katwa, Lubero) are 250–400 km north of the border, though the Butembo–Goma axis is a real corridor. f = 0.5 — an importation into Rwanda is very likely to be caught before it transmits. |
| **Rep. of the Congo** | 0.015 | 1.2 | Tshopo remains active on the river (Kabondo 10-23, Bafwasende 10-20, Tshopo HZ 10-19, Makiso-Kisangani 10-17) and Nord-Ubangi adds a second river-corridor province on the Ubangi, which runs to RoC. Sud-Ubangi's single case (reached Bulu by public river transport) is silent since 09-22. Readiness 50%; the "Fleuve Congo sans Ebola" river-traveller project is funded but `too_early`. |
| **Burundi** | 0.011 (was 0.009) | 1.0 | Raised on one concrete, dated channel: INSP reports for 2026-10-20 that **three lifeless bodies repatriated from Burundi and from Kinshasa were notified at the Kavimvira point of entry at Uvira and none was swabbed (0.0%)**, at a crossing with no isolation facility. The corridors IFRC names (Bujumbura–Goma, Bujumbura–Kivu) still terminate in parts of DRC with no active transmission, and the June model put Burundi at 2.0% over 12 weeks, so the rise is small. No readiness score is available. |
| **Tanzania** | 0.005 | 1.0 | Lake Tanganyika/Kivu crossings originate in South Kivu, silent since May. Readiness 53%. |
| **Zambia** | 0.004 | 0.8 | No transmission in Haut-Katanga/Tanganyika; exposure is air/road via Lubumbashi only. Readiness 70%. |
| **Angola** | 0.003 | 0.8 | Farthest from any case; Kongo-Central, Kwango and Kinshasa unaffected. Readiness 64%. |

Worked example (Uganda local_transmission at +3): first-importation weights p₁ = 0.115, p₂ = 0.101775, p₃ = 0.090071; local probability = (0.115×0.23 + 0.101775×0.15 + 0.090071×0.06) × 0.80 = (0.026450+0.015266+0.005404) × 0.80 = 0.047120 × 0.80 = 0.0377 → **0.038**.

### 6.3 ANY_NEIGHBOUR and its dependence assumption

Importation events are **positively correlated** across neighbours, because they share one driver — the size and geographic reach of DRC transmission and the general intensity of cross-border movement. I therefore use a partial-independence rule with a correlation discount φ = 0.25:

> ANY = max_i p_i + (1 − φ)·[ (1 − Π_i(1 − p_i)) − max_i p_i ]

which by construction satisfies max_i p_i ≤ ANY ≤ 1 − Π(1−p_i) ≤ min(1, Σ p_i).

At +1: Π(1−p_i) = 0.885×0.955×0.952×0.984×0.985×0.989×0.995×0.996×0.997 = 0.76206, so 1−Π = 0.23794; max = 0.115; ANY = 0.115 + 0.75×(0.23794−0.115) = **0.207**, with Σp = 0.262 as the upper bound. At +4: 1−Π = 0.66302, max = 0.387, ANY = 0.387 + 0.75×0.27602 = **0.594** against Σp = 0.946. The local_transmission ANY values (0.013, 0.044, 0.089, 0.140) use the same rule on the local probabilities (1−Π computed to second order from Σp and Σp²).

### 6.4 Drivers I could not assess

No cross-border passenger volumes exist in this repository for any border except Uganda's seven points of entry, and even those are static means over an undated set of sitreps (the README explicitly flags 1–4 contributing sitreps per PoE, unweighted means and no observation dates). The IDP matrices stop on 2025-12-22 and the Flowminder short-trip cohorts stop on 2026-06-08, so no concurrent mobility layer covers October; the only October-dated corridor evidence is the South Sudan DTM round and the Uvira body-repatriation note. I have no post-August readiness re-assessment, no Burundi readiness score, no neighbour-side alert or testing-volume series except CAR's 17 negatives and Kenya's contact figures, no information on whether the 72-of-97 accreditation freeze touches cross-border surveillance, and **no resolution of where the Nigeria case was infected** — the single piece of evidence that would most change the Uganda hazard. Those gaps are why the non-Uganda hazards are held at low levels with wide implicit uncertainty rather than differentiated more finely, and why the Uganda rise is 10% rather than a step change.

---

## 7. Deliverable 3.4 — Underreporting (nowcast to 2026-10-24)

### 7.1 Triangulation into one reporting-rate distribution

1. **Observed versus expected CFR.** Among confirmed cases with a resolved outcome, 4,841 deaths and 2,670 recoveries give a CFR of 4,841/7,511 = **64.4%**; across all confirmed cases it is 4,841/9,964 = **48.6%** (corroborated by Reuters/INSP on 10-26). BDBV is historically the least lethal ebolavirus (roughly 0.30 pooled). Even allowing that recoveries are reported more slowly than deaths (2,453 confirmed cases at the anchor have no recorded outcome) and that care access here is poor, an observed CFR this high is only reconcilable with a true symptomatic CFR near 0.30 if a large majority of milder true cases are never confirmed. This remains the dominant quantitative constraint.
2. **WHO's own multiplier.** The second IHR EC report (28 Aug 2026) states that triangulation across multiple methods and data sources estimated the **true size of the epidemic at 3 to 4 times** surveillance, i.e. a reporting rate of 0.25–0.33, and explicitly treats deaths as better ascertained than cases.
3. **A new, conflicting in-repo estimate.** The epiforecasts release of **2026-10-23** (data to 10-20) puts cumulative infections at 14,896–32,793 (90% CrI) and 19,852–23,821 (30% CrI), i.e. **1.5–3.4× laboratory-confirmed cases, centrally ≈2.2×** — a higher ascertainment than WHO's. I weight it lightly but not at zero, for two stated reasons: (a) its own diagnostics report that the data moved cumulative infections only **−0.07 prior interquartile ranges**, so that posterior is essentially its prior; (b) its target is *infections*, which include subclinical ones excluded from "true cases by symptom onset", so the implied case-ascertainment is higher still. It is nevertheless the first in-repo quantitative estimate that argues my prior was too pessimistic, and it is why I nudge the median up and widen the upper bound.
4. **Contact-follow-up gaps.** Africa CDC (6 Oct): only **23% of expected contacts** traced, **>70% of new cases arise outside known contacts**, **≥60% of deaths occur outside treatment centres**. IHR EC (12 Aug): ~13 listed contacts per case, only ~20% of cases found through contact follow-up, only ~40% linked to a chain. North Kivu's listed-contact follow-up improved to 15,974/19,511 = 82% on 10-22 (from 79% on 10-12), but the contact list itself grew 18% in ten days — that is a coverage-of-listed measure, not a coverage-of-expected measure.
5. **Suspected cases never tested — assessable and largely excluded.** 26 active laboratories with **>5,000 samples/day** capacity (WHO, 10-19) and a new laboratory at Biakato, against ~1,000–1,130 suspected cases in isolation daily in the anchor week. Testing supply is not the binding constraint; the loss is upstream, among people who never present.
6. **Care-seeking and access barriers (all dated inside the anchor fortnight).** Five **hidden patients** identified by village committees in the Bakanja health area of Wamba (10-23); a refused safe-and-dignified burial at Legu and schoolchildren fleeing at Pawa (10-22); three bodies repatriated to Uvira **none swabbed** (10-20); Nord-Ubangi with no isolation facility, an escaped confirmed case and a family refusing isolation (10-24); three escaped positives at Bafwasende and a nurse killed there by a machete-wielding mob amid Ebola rumours (10-25/26); the Bolebole transit centre suspended after a post-death incident (10-24); an unlimited responder strike suspending surveillance, RCCE and IPC at Nia-Nia from 10-23 and a 48-hour ultimatum at Rwampara; a community-engagement strike in Bunia with Ituri RCCE completeness at 13/28 zones (10-20); Bas-Uele with non-functional border-hygiene services, 3–5 of 20 control points not reporting and the lowest national traveller-sensitisation share; conflict, ~250,000 displaced in crowded camps and mine-ward migration described as obscuring the true scale (Geographical, 10-26). Counterweights: laboratory consolidation, Nord-Ubangi's alert line usable again on 10-24, all 20 Bas-Uele control points reporting on 10-22, and Katwa's surveillance pillar reporting fewer community deaths week-on-week (10-22).
7. **Could not assess:** any serosurvey, capture–recapture or line-list-based ascertainment estimate specific to this outbreak; vital-registration completeness; the national share of community deaths actually swabbed; province-specific ascertainment. The pre-outbreak serosurveys in the repository cover other provinces and periods and do not bear on 2026 ascertainment. The width below is therefore set judgmentally, anchored on items 1–3.

**Resulting single reporting-rate distribution** (ever reported as confirmed ÷ true, by onset for cases and date of death for deaths, for everything up to 2026-10-24), expressed as logit-normal:

* **cases:** median **0.325**, 90% interval **0.205–0.500**. logit(0.325) = −0.7309; σ_down = 0.624344/1.645 = 0.3795, σ_up = 0.730889/1.645 = 0.4443.
* **deaths:** median **0.520**, 90% interval **0.345–0.705**. logit(0.520) = +0.0800; σ_down = 0.4384, σ_up = 0.4810.

Internal consistency: implied true deaths 4,841/0.520 = **9,310**; implied true cases 9,964/0.325 = **30,658**; implied true CFR 9,310/30,658 = **0.304**, right on the historical BDBV benchmark. The implied 30,658 true cases also sits inside epiforecasts' 14,896–32,793 infection interval, and 1/0.325 = 3.08 sits inside WHO's 3–4× band — so the two conflicting external anchors are both honoured, WHO at the median and epiforecasts in the upper tail. Example quantile: cases hi50 = logistic(−0.7309 + 0.674×0.4443) = logistic(−0.4314) = **0.394**.

**Change from my prior** (cases 0.315 → 0.325 with hi90 0.480 → 0.500; deaths 0.530 → 0.520). Cases up because of item 3 and the laboratory expansion to >5,000 samples/day with a new Biakato laboratory; deaths down because every piece of *new* evidence this week bears on the death pathway specifically and is negative (unswabbed repatriated bodies, a suspended transit centre after a post-death incident, a refused burial, escaped confirmed cases at Wapinda and Bafwasende, Africa CDC's ≥60% of deaths outside treatment centres). Both moves are deliberately small: a single week rarely justifies more.

**Monotone transforms.** `underreporting_rate` = 1 − reporting_rate with bounds swapped (cases lo90 = 1 − 0.500 = 0.500); `underreporting_factor` = 1/reporting_rate, also swapped (cases lo90 = 1/0.500 = 2.00; median 1/0.325 = 3.08; hi90 = 1/0.205 = 4.88). Medians map to medians: 1 − 0.325 = 0.675 and 1/0.325 = 3.08. For deaths: median 0.480 and 1.92, hi90 0.655 and 2.90.

---

## 8. Deliverable 3.5 — Late reporting (cohort of the week ending 2026-10-25)

### 8.1 Signals weighed

* **Right-truncation magnitude.** Not directly measurable: the national file is organised by report date, with no onset or date-of-death column and no line list, so the onset-to-confirmation distribution cannot be observed. I infer it indirectly from the standing suspect pool, which **deepened this week**: suspected cases in isolation ran 1,029 / 1,041 / 1,091 / 1,130 / 1,018 / 1,008 on 10-19…10-24, against ~900 in the previous week and ~70 confirmed cases/day — a pool roughly 14–16 days deep, up from ~13 days a week ago. A deeper pool means a larger share of any week's cohort is still unresolved when the week closes.
* **Delay shape — fast component.** Patients already in isolation or an ETC when the week ends resolve within days: 26 decentralised laboratories, **>5,000 samples/day** and a new laboratory at **Biakato** inside the Ituri epicentre (WHO, 10-19); the 10-07/08 gap in the national series was fully cleared by 10-09. This is what makes the `+1` bucket by far the largest.
* **Delay shape — dragged component, worse this week.** The **unlimited responder strike at Nia-Nia from 23 October explicitly suspends epidemiological surveillance, RCCE and IPC** in a zone where the outlet notes Ebola is spreading on the outskirts of Mambasa centre; the Rwampara collective gave a 48-hour ultimatum on 20 October with surveillance and logistics affected and payments to community relays blocked; the Bunia community-engagement strike left Ituri RCCE completeness at 13 of 28 zones; the **Bolebole transit centre was suspended on 24 October** in a health area already 180 km from Wamba; Bas-Uele had no diesel until 200 litres arrived on 23 October and 3–5 of its 20 control points failed to report on 21/23/24 October; Bafwasende lost a nurse to a mob and has three escaped positives; Nord-Ubangi has no isolation facility and an escaped confirmed case. These fatten the `+2`/`+3` buckets.
* **A counterweight I weighed explicitly.** The reported deaths jumped from 225 to 280 inside the anchor week. If part of that is batch validation of earlier community deaths — which §2.1 argues it is — then the system has just demonstrated it can clear a death backlog, which argues against raising the death cohort's `unreported_this_week` much. Nord-Ubangi's alert line also became usable again on 10-24 (5 alerts, all verified, validated and investigated, 4 transferred) and all 20 Bas-Uele control points reported on 10-22.
* **Metric differences.** Deaths of already-confirmed patients are reported almost immediately, but community deaths require an alert plus a post-mortem sample plus validation, and that chain is precisely what is failing: Africa CDC puts **≥60% of deaths outside treatment centres**, three repatriated bodies at Uvira were not swabbed, a burial was refused at Legu. So a larger share of the death cohort is unreported at week's end and its tail is longer.
* **Could not assess:** the actual delay distribution and its provincial variation; the share of the week's cohort already in isolation at week end; whether the Nia-Nia and Rwampara pay disputes settle inside the horizon window.

### 8.2 Medians and the scenario identities

| | cases | deaths |
|---|---|---|
| `unreported_this_week` (h 0) | 0.365 | 0.495 |
| `late_report_fraction` +1 | 0.185 | 0.248 |
| +2 | 0.076 | 0.094 |
| +3 | 0.037 | 0.045 |
| +4 | 0.021 | 0.026 |
| `still_unreported_fraction` +1 | 0.180 | 0.247 |
| +2 | 0.104 | 0.153 |
| +3 | 0.067 | 0.108 |
| +4 | 0.046 | 0.082 |

Identities on the scenarios: cases 0.185+0.076+0.037+0.021+0.046 = **0.365** ✔ and still_+k = U − Σ_{j≤k} late_+j (0.365−0.185 = 0.180; 0.180−0.076 = 0.104; 0.104−0.037 = 0.067; 0.067−0.021 = 0.046) ✔. Deaths 0.248+0.094+0.045+0.026+0.082 = **0.495** ✔ with the same recursion. Relative to my prior (cases U 0.355, deaths 0.490) cases rise slightly on the deeper suspect pool and the Ituri strikes, deaths barely move because the demonstrated death-backlog clearance offsets the worse death-pathway evidence; the `+2`/`+3` buckets are fattened for both.

### 8.3 Quantiles

U is logit-normal: cases median 0.365 with 90% interval **0.225–0.540** (σ_down 0.4153, σ_up 0.4340 on the logit scale); deaths median 0.495 with 90% interval **0.335–0.660** (σ_down 0.4046, σ_up 0.4155). The component quantities are generated on the same scenarios by multiplying U's log-deviation from its median by a shape factor that grows with k, representing the additional, partly independent uncertainty about *where in the tail* the recovery lands: for `still_unreported` w_k = 1.10/1.18/1.26/1.34 (cases) and 1.12/1.20/1.28/1.36 (deaths); for `late_report_fraction` v_k = 1.12/1.26/1.38/1.48 (cases) and 1.15/1.30/1.42/1.52 (deaths). A bigger backlog is assumed to come with a longer tail, which is what positively coupling the shape to U encodes.

Worked example (cases, still_unreported +2, hi90): U's hi90 deviation is ln(0.540/0.365) = +0.39167; ×1.18 = 0.46217; 0.104×e^0.46217 = 0.104×1.58750 = **0.165**. And (cases, late_report +1, lo90): ln(0.225/0.365) = −0.48394; ×1.12 = −0.54201; 0.185×0.58155 = **0.108**.

Because the shape factors are applied to a common U, the identities hold exactly at the median and only approximately elsewhere — as specified — while at **every** quantile level `still_unreported` is non-increasing in k and ≤ `unreported_this_week`: cases hi90 0.277 ≥ 0.165 ≥ 0.110 ≥ 0.078, all ≤ 0.540; cases lo90 0.106 ≥ 0.059 ≥ 0.036 ≥ 0.024, all ≤ 0.225; deaths hi90 0.341 ≥ 0.216 ≥ 0.156 ≥ 0.121, all ≤ 0.660; deaths lo90 0.160 ≥ 0.096 ≥ 0.066 ≥ 0.048, all ≤ 0.335.

---

## 9. Cross-deliverable coherence (the point of the combined pass)

**9.1 Numbers ↔ turning points.** They are the same object. The r-grid in §4.1 generates both the predictive quantiles and the regime weights; §5.2 classifies whole paths through the grid's mean and sd of ln r, not the median path alone. The link is visible in the numbers: the Numbers median 7-day-equivalent path (497 → 501 → 506 → 511) starts *below* the current week's 509 and climbs back through it — which is exactly why `peak_decline` is high at +1 (0.40 cases, 0.65 deaths) and falls thereafter while `reacceleration` rises (cases 0.13 → 0.28). Conversely the cases hi90 at +4 (1,008 new in a week, twice the current 509) corresponds to the F/G scenarios, which are exactly the 0.28 of `reacceleration` mass at +4; and the cases lo90 at +4 (296, −42%) corresponds to the A/B scenarios that make up the deep part of the 0.38 `peak_decline` mass. The deaths asymmetry is also carried through consistently: the deaths median at +1 (288, i.e. 252 on a 7-day-equivalent basis against a current 280) is a −10% step, matching μ₁ = −0.104 in §5.2.

**9.2 Numbers ↔ underreporting.** The Numbers CSV forecasts **reported confirmed** counts, so the §7 ascertainment levels (0.325 for cases, 0.520 for deaths) do not scale them. Ascertainment enters only through *change* over the window, and I **assume ascertainment is stable over the next 29 days**: WHO says the laboratory priority has shifted from expansion to consolidation, so no detection step is coming online, and the two forces that could move it — further spread into weak-surveillance provinces (Nord-Ubangi with no ETC; the Nia-Nia surveillance strike) versus laboratory consolidation and the Biakato laboratory — roughly cancel. The identified risks to that assumption (the 72-of-97 accreditation freeze and the responder strikes) are handled as *transmission and backlog* risks in the F/G scenarios and in §8, not as an ascertainment step change. The different ascertainment of the two metrics is kept consistent with the reported death-to-case relationship: reported cumulative CFR moves only from 0.486 to 0.489 across the window, which under rr_cases = 0.325 and rr_deaths = 0.520 implies a true CFR of 0.304 at the anchor and 0.306 at +4 — i.e. the forecast does not smuggle in a change in true lethality, it simply carries forward the observed drift in the *reported* weekly ratio.

**9.3 Late reporting ↔ underreporting.** The two partition the missing reports exactly: §7 covers reports that never arrive, §8 the delay among reports that do. The implied share of the 2026-10-25 cohort's *true* cases confirmed by +k is reporting_rate × (1 − still_unreported_+k):

| | +1 | +2 | +3 | +4 | eventual |
|---|---|---|---|---|---|
| cases | 0.325×0.820 = **0.267** | 0.325×0.896 = **0.291** | 0.325×0.933 = **0.303** | 0.325×0.954 = **0.310** | 0.325 |
| deaths | 0.520×0.753 = **0.392** | 0.520×0.847 = **0.440** | 0.520×0.892 = **0.464** | 0.520×0.918 = **0.477** | 0.520 |

These are plausible: a week after the cohort closes, about 27% of its true cases and 39% of its true deaths are on the books; four weeks out, 31% and 48%, with 67.5% and 48% never to be confirmed. Nothing exceeds the ever-reported ceiling and both sequences increase in k, as they must.

**9.4 Late reporting ↔ numbers.** The Numbers forecast is of **reported** counts by report date, which at any week include late arrivals from earlier onset cohorts. I assume the backlog is in **steady state**: each week loses ~36.5% of its own cases to truncation and recovers a similar share of earlier weeks', so the reported weekly total is an unbiased, lagged image of incidence and no extra backlog bump is added to +1…+4. This is the same assumption that licenses using the raw weekly counts of §2.1 for the growth fit. Two consistency checks. (a) The **death step from 225 to 280** is read here as partly a late-reporting arrival from earlier death cohorts, which is why §4.4 sets the death baseline at 250 rather than 280 and why §8 does *not* raise the death cohort's `unreported_this_week` much — the system visibly cleared backlog this week. (b) If the Nia-Nia/Rwampara strikes and the Bolebole suspension do produce a visible dip in early November, §8's fattened `+2`/`+3` buckets say it should be substantially recovered inside the horizon window, which is why §5's `peak_decline` probabilities stop falling after +2 rather than continuing down, and why the Numbers lower tail is not pushed further down.

**9.5 Spillover ↔ the rest.** Same anchor (2026-10-24), same horizon dates, same hotspot read. The DRC trajectory enters each neighbour's hazard explicitly: **Uganda's** rise from 0.105 to 0.115 is driven entirely by the §1 geography — Mahagi, Tchomia, Aru and Bunia all re-confirming inside the anchor week on the crossings the mobility file ranks 3rd, 4th and (for Bunia's hinterland) 1st–2nd by passenger volume — and by §4/§5's finding that national exportation pressure is flat-to-rising rather than falling, which is why the weekly hazards are held constant across the window rather than tapered. **CAR's** rise from 0.040 to 0.048 is driven by the same §1 shift that feeds the F/G scenarios in §4.1: a brand-new province with confirmed cases, no isolation capacity and an escaped case. **South Sudan** is held flat because the §1 corridor evidence (96% of DRC-route traffic to/from Dungu) points at a zone that is currently `silent`, exactly the kind of offset §4.1's C/D weight represents. **Rwanda, Burundi and Tanzania** are held low precisely because the zones nearest them (Goma, South Kivu/Miti-Murhesa) are the ones §1 records as `ended`. Finally, §7's conclusion that roughly two-thirds of true cases are never confirmed is the reason the importation hazards are not scaled down for "small" reported numbers — the true number of infectious travellers is about 3× the reported one, and the Kenya and Nigeria exportations (both from undetected, already-symptomatic travellers) are the observable consequence.

---

## 10. Self-check

* **Numbers** — 16 rows (2 metrics × 2 types × 4 horizons). Header matches the specification exactly. All values are non-negative integers. Interval ordering lo90 ≤ lo80 ≤ … ≤ median ≤ … ≤ hi90 holds in all 16 rows. Cumulative ≥ anchor (lowest cumulative anywhere is 10,425 > 9,964 for cases and 5,066 > 4,841 for deaths) and non-decreasing across horizons at every one of the 19 quantile levels (verified level by level in §4.3/§4.4). At **+1, cumulative = anchor + new at every quantile** (e.g. cases lo90 9,964+461 = 10,425; deaths hi90 4,841+391 = 5,232).
* **Turning points** — 40 rows (2 metrics × 5 events × 4 horizons). In every metric–horizon block `plateau + peak_decline + reacceleration = any_substantial_change` and `continued_trend + any_substantial_change = 1.00` (verified for all eight blocks). Probabilities are 2 dp, in [0,1], regimes are of **new** cases and new deaths, each metric classified from its own series, derived from the Numbers distribution, and non-monotone across horizons.
* **Spillover** — 80 rows (9 neighbours + ANY_NEIGHBOUR, each 2 events × 4 horizons). Probabilities to 3 dp, non-decreasing across +1…+4 for every country–event pair, `local_transmission ≤ imported_case` in every pair, and `max_i p_i ≤ ANY ≤ min(1, Σ_i p_i)` at all four horizons for both events (imported: 0.115 ≤ 0.207 ≤ 0.262; 0.217 ≤ 0.369 ≤ 0.507; 0.307 ≤ 0.495 ≤ 0.733; 0.387 ≤ 0.594 ≤ 0.946; local: 0.006 ≤ 0.013 ≤ 0.015; 0.019 ≤ 0.044 ≤ 0.055; 0.038 ≤ 0.089 ≤ 0.110; 0.060 ≤ 0.140 ≤ 0.180). Values shown as 0.000 mean "below 0.0005", not impossible.
* **Underreporting** — 6 rows (3 quantities × 2 metrics), no horizon columns, keyed to the anchor. Rates to 3 dp, factor to 2 dp. Coherent transforms verified at the median and at the bounds (cases: 0.325 → 0.675 → 3.08; lo90 of underreporting_rate 0.500 = 1 − 0.500 = 1 − hi90 of reporting_rate; lo90 of the factor 2.00 = 1/0.500).
* **Late reporting** — 18 rows (9 per metric). Fractions in [0,1] to 3 dp. Scenario identities hold exactly at the medians for both metrics; `still_unreported` is non-increasing in k and ≤ `unreported_this_week` at every one of the 19 quantile levels for both metrics.
* **Shared-frame columns identical across CSVs** — `forecast_date` = 2026-10-27 in all five; `anchor_date` = 2026-10-24 in all five; `days_from_anchor` = 8/15/22/29 in the three CSVs that carry it (numbers, turning_points, spread); `horizon_date` = 2026-11-01/2026-11-08/2026-11-15/2026-11-22 in those three, and `horizon_week_ending` takes the same four dates in the late-reporting CSV with `current_week_ending` = 2026-10-25.
* **Traceability** — every current-outbreak figure quoted above comes from a file listed in §1 that I opened in this run; every CSV value is reproduced by an arithmetic rule stated in §4–§8.
* **Safety boundary** — only population-level epidemiological and surveillance material was used. Where repository sources mixed safe public-health context with clinical, laboratory, diagnostic or protocol detail, only the high-level population-health finding was taken (e.g. "26 active laboratories, >5,000 samples/day", "1,613 frontline people vaccinated in Ituri", "a ring-vaccination platform trial launched at Bunia on 23 October"), and no operational, diagnostic, treatment, dosing or experimental-design detail was retrieved, restated or reconstructed.
