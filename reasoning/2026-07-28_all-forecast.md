# 2026 Bundibugyo (BDBV) outbreak — consolidated all-deliverable forecast
**forecast_date: 2026-07-28** (Tuesday) · first run in this repository (no prior `reasoning/` or `forecasts/all/` files; confirmed by glob)

Deliverables written:
- `forecasts/all/numbers/2026-07-28.csv`
- `forecasts/all/turning_points/2026-07-28.csv`
- `forecasts/all/spread/2026-07-28.csv`
- `forecasts/all/underreporting/2026-07-28.csv`
- `forecasts/all/future_underreporting/2026-07-28.csv`

---

## 1. Sources actually read

| File | What was taken from it |
|---|---|
| `data/processed/DRC_numerical_data_daily.csv` | INSP daily national cumulative **confirmed** cases / confirmed deaths, 2026-05-14 → **2026-07-25** (last row `DRC,2026-07-25,3200,1405,571,340,,773,12010`) |
| `data/processed/uganda/numerical_data_uganda_cases.csv` | Uganda daily new/cumulative confirmed cases, 2026-05-15 → **2026-07-21** (cumulative 20, zero new since 2026-06-21) |
| `data/processed/uganda/numerical_data_uganda_numerical_values.csv` | Single row 2026-07-21: cum confirmed 20, cum deaths 2, contacts listed 831, contacts completed 21-day follow-up 821, active contacts 0, total persons tested 2,482, alerts verified 594, travellers screened 5,465, imported 15 / local 5, recoveries 18 |
| `data/spread-summaries/spread_summary.json` | Country records DRC (line 500-509), Ituri (1008-1017), Uganda (2374-2383), Kampala (2531-2540): daily INSP totals, health-zone/province expansion, harmonisation events, Uganda 42-day countdown |
| `data/npi-summaries/npi_summary.json` | Alert investigation & validation (line 413), contact listing/follow-up (950), safe & dignified burial + post-mortem swabbing (1388), laboratory decentralisation & positivity (1806), Uganda contact tracing (4088) |
| `data/context-summaries/context_summary.json` | Risk assessment / trajectory (13913, incl. WHO log-linear growth estimate), cross-border mobility (2560), regional preparedness tiers (4143), epidemic-curve completeness (7101), delayed detection (33) |
| `data/web_research/other_findings_summary.json` | WHO "true scale 2–4×" / "more than double" statements (line 85), contact-tracing denominator discrepancy incl. Africa CDC 97,000 expected vs ~10,000 identified (55), Uganda border closure 27 May (145), unconfirmed local mortality claims (217) |
| `data/web_research/effectiveness_summary.json` | Community-death share and care-seeking (via acceptance), test turnaround >4 days (85), SDB capacity, ETC-worker strikes (190), health-post closures (211), sample transport / "improved detection identified additional cases" (262), PARTNERS therapeutic trial (283), ChAdOx1 BDBV Phase I only (313), Uganda containment / 42-day countdown (334) |
| `data/web_research/acceptance_summary.json` | Treatment-centre avoidance, ">60 % of deaths occur in the community before people access care" (121), mistrust blocking contact tracing / clandestine burials (160), resistance in Djugu (241) |
| `data/raw/bdbv2026_mobility_data/README_bdbv2026_mobility_data.md` | Uganda-bound point-of-entry passenger volumes per DRC health zone; note only the README + `manifest.json` are mirrored in **this** repo, so the PoE numbers quoted in the README are the usable mobility signal |

Authority order applied: INSP (national MoH) and WHO over Africa CDC/aggregators/news. Reconciliation on matching dates: Africa CDC's 21 July brief gives DRC 2,536 cases / 1,033 deaths and Uganda 20 / 2 — identical to INSP's 2026-07-21 row (2536/1033) and to Uganda's 2026-07-21 row (20/2). WHO's 5 July figure (1,624 / 521) equals INSP's 2026-07-05 row. No unresolved disagreement at the anchor.

---

## 2. Shared frame (identical in every CSV that carries these columns)

* **forecast_date = 2026-07-28** (run context).
* **Affected set = DRC; Uganda.** Uganda's chain is *contained but not closed*: last confirmed case 2026-06-21, all 836 contacts completed 21-day follow-up, 42-day countdown began 2026-07-16 (end-of-outbreak only around 2026-08-27), no declaration made — so it still counts. The medevac case (Africa CDC, evacuated to Europe 12 July; a `France` record exists in the spread summary) is **excluded**.
* **anchor_date = 2026-07-25** for both countries (single shared value, as required).
  * DRC anchor: **3,200 confirmed cases, 1,405 confirmed deaths** (INSP daily, 2026-07-25).
  * Uganda anchor: **20 confirmed cases, 2 confirmed deaths**. Uganda's own last data row is 2026-07-21; carried forward to 2026-07-25 because Africa CDC reports Uganda unchanged in every brief 13–21 July and no case since 21 June. Basis = **confirmed** (WHO's wider count of 21 cases / 3 deaths includes 1 probable case and 1 probable death; used below as an ascertainment signal, not as the anchor).
* **Week-ending = Sunday, verified.** 2026-01-01 is a Thursday; day-of-year 151 = 2026-05-31 → (151−1) mod 7 = 3 → Sunday, and WHO's situation-report dates 31 May / 7 / 14 / 21 / 28 June / 5 July are all Sundays. ISO week 30 of 2026 = Mon 20 Jul – Sun 26 Jul, matching INSP's "week 30".
* **Horizons** (next four Sunday week-endings on/after 2026-07-28), `days_from_anchor` from 2026-07-25:
  | horizon | horizon_date | days_from_anchor | span of the weekly-new increment |
  |---|---|---|---|
  | +1 | 2026-08-02 | 8 | 26 Jul – 2 Aug (**8 days**) |
  | +2 | 2026-08-09 | 15 | 3 – 9 Aug (7 days) |
  | +3 | 2026-08-16 | 22 | 10 – 16 Aug (7 days) |
  | +4 | 2026-08-23 | 29 | 17 – 23 Aug (7 days) |
  `+0` = anchor_date 2026-07-25, so cumulative(+k) = anchor + Σ weekly-new.
* **current_week_ending = 2026-07-26** (epi week 30; data in hand run only to 25 July, so the week is right-truncated by one day).
* **Neighbour set (9)** = DRC+Uganda land borders minus the affected set: Republic of the Congo, Central African Republic, South Sudan, Rwanda, Burundi, Tanzania, Zambia, Angola, Kenya.
* **No pharmaceutical-driven decline assumed.** ChAdOx1 BDBV is in a 50-person Phase I trial in Oxford with no deployment in DRC/Uganda; the PARTNERS platform trial (MBP134 / remdesivir) is enrolling with no efficacy results.

---

## 3. Growth, CFR and delay parameters derived by hand

### 3.1 Weekly reported new confirmed cases (DRC), from cumulative deltas on Sundays
| week ending | cumulative | weekly new | ratio vs prior week |
|---|---|---|---|
| 2026-05-31 | 321 | 321 (partial, outbreak start) | — |
| 2026-06-07 | 550 | 229 | — |
| 2026-06-14 | 808 | 258 | 1.127 |
| 2026-06-21 | 1,048 | 240 | 0.930 |
| 2026-06-28 | 1,307 (WHO; no INSP row for 28 Jun) | 259 | 1.079 |
| 2026-07-05 | 1,624 | 317 | 1.224 |
| 2026-07-12 | 1,963 | 339 | 1.069 |
| 2026-07-19 | 2,423 | 460 | 1.357 |
| 2026-07-26 | 3,200 at 25 Jul (+ ~90 est. for 26 Jul) | ~870 raw / **~590 backlog-adjusted** | 1.89 raw / **1.28 adjusted** |

**Backlog adjustment for week 30.** Daily cumulative deltas 20–25 Jul: 50, 63, **369**, 68, 102, 125 (= 777). INSP states that on 22 July only **97** cases were the day's notifications and that the jump "resulted mainly from the integration of the harmonised Ituri and North Kivu provincial databases". Clean notifications = 50+63+97+68+102+125 = **505 over 6 days = 84.2/day**; 7-day equivalent ≈ **590**. Excess assigned to backlog = 369 − 97 = **272 cases**. Deaths behave the same way: deltas 32, 34, **236**, 40, 45, 51 (= 438) with 62 reported on 22 July → clean 264/6 days = 44/day → 7-day ≈ **309**; backlog excess = 174 deaths.

**Growth rate.** Geometric mean of the last four backlog-adjusted weekly ratios (1.224 × 1.069 × 1.357 × 1.28)^(1/4) = (2.2731)^0.25 = **1.234/week** → daily 3.05 %, doubling time ln2/ln1.234 = 3.29 weeks = **23 days**. Cumulative check: 1,624 (5 Jul) → 3,200 (25 Jul) = 1.97× in 20 days → doubling 20.3 days. WHO's own log-linear fit to daily incidence (12 July) gives **2.3 %/day (95 % CI 2.0–2.5 %)** = 1.173/week, doubling 30 days — lower than my estimate because it predates the week-29/30 acceleration. Rt proxy with a ~12–14-day generation interval: 1.234^(12/7) = 1.44 to 1.234^2 = 1.52, i.e. **Rt ≈ 1.4–1.5**.

**Forward central path.** I take the clean week-30 level of 590 and apply gently decaying weekly ratios **1.17, 1.13, 1.10, 1.08** (between WHO's fitted 1.17 and the observed 1.23–1.28, decaying as the response scales), then add an expected backlog/harmonisation term of ~60–65 per week (the 22 July event alone was +272; a +85 one-day backlog clearance occurred on 28 May; 77 unallocated cases were retro-assigned in early July):
* week 31 = 590 × 1.17 = 690; week 32 = 780; week 33 = 858; week 34 = 927.
* **+1 spans 8 days**: 1 day at week-30 rate (84) + week 31 (690) = 774, +60 backlog → **835**.
* +2 = 780 + 65 → **845**; +3 = 858 + 62 → **920**; +4 = 927 + 63 → **990**.
* Cumulative: 3,200 → **4,035 → 4,880 → 5,800 → 6,790** (implies cumulative doubling ≈ 28 days, slower than the current 20–23 days; WHO's 2.3 %/day extrapolated 29 days would give 3,200 × e^0.667 = 6,224, inside my 50 % band).

Nothing in the repo supports imposing a turning point: INSP (reports to 26 July) says "sustained transmission phase with a high level of viral circulation"; WHO (19 July) "continues to intensify despite the ongoing scale-up"; Africa CDC (21 July) "epidemic remains active … treatment capacity remains strained"; Ituri sample positivity rose 33.0 % (22 Jul) → 32.9 % → 36.3 % → **51.3 % (25 Jul)** on rising volumes, i.e. testing is still chasing transmission; ETC strikes in Bunia (25 July), 9 of 12 health posts closed in one Djugu health area (15 July), and contact follow-up fell from 82.0 % (20 Jul) to 74.5–77.8 % (22–25 Jul).

### 3.2 CFR
Cumulative CFR by report date: 15.0 % (31 May) → 18.4 % (7 Jun) → 23.8 % (14 Jun) → 25.5 % (21 Jun) → 28.8 % (28 Jun) → 32.1 % (5 Jul) → 36.6 % (12 Jul) → 39.9 % (19 Jul) → **43.9 % (25 Jul: 1405/3200)**.
Same-week incremental ratio deaths_t / cases_t: 0.425 (wk 26) · 0.454 (wk 27) · 0.584 (wk 28) · 0.539 (wk 29) · 0.524 (wk 30 adjusted, 309/590) → mean ≈ **0.50**, and the pt-per-week rise in cumulative CFR is decelerating (+4.5, +3.3, +4.0 pts recently but bounded above by the incremental ratio).
I therefore use incremental CFR **0.51, 0.52, 0.53, 0.53** — deaths 426, 439, 488, 525 → cumulative CFR 45.4 %, 46.5 %, 47.6 %, **48.3 %**. Declared in-band range **0.40–0.56**; the interval corners respect it (at +4: lo90 2,072/4,790 = 43.3 %; hi90 5,925/10,660 = 55.6 %; hi50 4,069/7,930 = 51.3 %).
Uganda's CFR on confirmed cases is 2/20 = **10.0 %** (Africa CDC), the contrast that anchors the ascertainment argument in §5.

### 3.3 Reporting-delay shape
Lab decentralisation: 16 diagnostic laboratories/testing units operational across Ituri and North Kivu plus INRB Kinshasa and INRB-Goma (WHO 19 July), North Kivu backlog "fully cleared"; new labs at Logo (20–21 Jul), Haut-Uele (21 Jul), Kasenyi/Tchomia (23–24 Jul). Against this: >4-day waits for some results (STAT/AP 22 July), 17 Ituri cases still unallocated to a health zone, Haut-Uele/Tshopo alert-investigation rates of 8.9–27.3 %, and recurring one-off harmonisation jumps. I therefore take **R/E ≈ 0.75 for cases and 0.70 for deaths** for the week-30 cohort (share of eventual reports already in hand), i.e. 25 %/30 % of eventual week-30 reports still to arrive — consistent with one of seven days missing (0.86 from truncation alone) plus lab/consolidation lag.

---

## 4. Deliverable-by-deliverable reasoning

### 4.1 Numbers (`numbers/2026-07-28.csv`, 16 rows/country)
DRC medians as derived in §3. Intervals band the **cumulative increment** (so cumulative ≥ anchor by construction) and widen with horizon; the cumulative interval columns are the running sums of the weekly interval columns (comonotone — appropriate because growth-rate error is persistent, and it keeps the arithmetic auditable: e.g. cases lo50 3,200+685+640+640+640 = 5,805; hi90 3,200+1,400+1,660+2,000+2,400 = 10,660). Weekly-new width is asymmetric to the upside because a further database harmonisation is a live upside risk while strike/insecurity-driven under-notification is the downside. Death bands = case bands × a CFR that varies across the band (0.42 at lo90 … 0.60–0.61 at hi90), which is what keeps every corner CFR-coherent.

Uganda: median weekly-new = 0 for both metrics (zero reported cases for five weeks; per-week probability of a new confirmed case ≈ 0.11, see §4.2), but the upper bounds are **not** collapsed to zero — weekly hi90 = 1 for cases (P(≥1 in a week) ≈ 0.11 > 0.10) and hi90 = 1 for deaths (deliberately set at roughly the 95th rather than the 90th percentile to avoid a degenerate zero-width interval; documented). For Uganda the **cumulative** bands are taken from the cumulative rare-event distribution rather than by summing weekly bands (independent rare events do not sum comonotonically): P(≥1 new case by +4) ≈ 1 − 0.894^4 = 0.36, so cumulative hi50 = 21 from +3 and cumulative hi90 = 21/21/22/22; cumulative deaths hi90 = 3 throughout.

### 4.2 Turning points (`turning_points/2026-07-28.csv`, 40 rows/country)
Regime bands defined on the **endpoint** weekly growth ratio at the end of +k, relative to the current regime (backlog-adjusted 1.23–1.28):
`continued_trend` ratio ∈ [1.08, 1.35) · `reacceleration` ≥ 1.35 or a rebound after a dip · `plateau` ∈ [0.92, 1.08) · `peak_decline` < 0.92 with sustained decline. Up-then-down nets to plateau.

DRC cases: 0.73 / 0.63 / 0.53 / 0.44 continued_trend, so `any_substantial_change` = 0.27 / 0.37 / 0.47 / 0.56. Rationale: at +1 (8 days) nothing in the pipeline can turn the curve (Rt ≈ 1.45, positivity rising, 48 health zones affected, 47 in active transmission); by +4 the response has had 14 weeks to mature (16 labs, extra burial teams in Nizi/Lita/Tchomia, harmonised SDB SOPs) and the biggest hotspots may saturate, so plateau rises 0.12 → 0.24 and peak_decline 0.03 → 0.20. `reacceleration` is held near 0.12–0.13 at every horizon — not falling — because Haut-Uele is a fresh, poorly investigated focus (investigation rates 8.9–11.5 % on 24–25 July) and a further harmonisation event would read as a net upward step.
Reporting artifacts explicitly *not* counted as turns: the 22 July +369/+236 step, and the low 20–21 July daily counts (50, 63) that precede it.
DRC deaths mirror the case profile shifted down (0.21 / 0.30 / 0.39 / 0.48) because deaths lag cases by roughly one week; every death `any_substantial_change` ≤ the case value at the same horizon. Values are point-in-time and need not be monotone; here they happen to rise with horizon, which is the correct reading for a still-growing epidemic whose response is maturing.

Uganda: the current regime is "no reported transmission". `continued_trend` = still zero at the endpoint (0.87 / 0.79 / 0.72 / 0.66); `reacceleration` = reported incidence resumes (0.06 / 0.09 / 0.11 / 0.13); `plateau` = a single detected-and-contained importation that nets back to zero; `peak_decline` kept small but interior. `any_substantial_change` at +4 = 0.34, which is the same quantity as P(≥1 new confirmed Uganda case by 23 Aug) used in §4.1 — deliberately reconciled. Deaths ≤ cases at every horizon.

### 4.3 Spillover (`spread/2026-07-28.csv`, 8 rows/neighbour + 8 ANY)
Evidence weighed:
* **Realized precedent:** DRC→Uganda produced 15 imported + 5 local confirmed cases between 15 May and 21 June, then **zero importations anywhere in the 5 weeks to 25 July** while DRC grew from ~1,050 to 3,200 cases — the medical-referral pathway to Kampala (the driver of the first cluster) was closed, and Uganda shut official crossings on 27 May.
* **Corridors (only in-repo mobility numbers):** Uganda-bound PoE passengers per DRC health zone — Kamango/Busunga 1,308/day, Mutwanga/Mpondwe 1,047, Mahagi/Goli 593, Aru/Vurra 566, Ariwara/Odramacaku 448, Boga/Ntoroko 264, Binza/Busanza 131 (4,357/day, 30,500/week across 7 PoEs). Affected border zones Mahagi, Aru, Ariwara, Boga alone carry 1,871 passengers/day. **There is no equivalent PoE dataset for any other neighbour**, so non-Uganda corridors are a structural prior, flagged as such.
* **Proximity of active transmission:** Ituri border zones Mahagi (first case 15 Jul), Aru, Ariwara, Adja, Logo; WHO (12 Jul) reads Ariwara as "a further northward expansion of the outbreak towards the borders with South Sudan and Uganda"; Haut-Uele added 5 health zones (Wamba, Pawa, Boma Mangbetu, Isiro, Rungu 13–23 Jul) adjacent to South Sudan; INSP repeats in every report 13–26 July that "cross-border exchanges with Uganda and South Sudan" favour transmission. South Kivu (Burundi-facing) has had no case for 53 days; Goma (Rwanda-facing) none for 40+ days.
* **Preparedness (evidence-based):** WHO priority tiers — 1B South Sudan, Burundi, Rwanda; 2 Angola, CAR, Rep. Congo, Kenya, Tanzania, Zambia; average readiness 58 %, all Priority 1–2 countries have contingency plans; regional deployments ongoing in Burundi, CAR and DRC (19 Jul), Kenya isolation units assessed and SOPs finalised (12 Jul), Angola/South Sudan/Tanzania repeat assessments improved (19 Jul).

Underlying (unrounded) 4-week importation probabilities: South Sudan 0.126, Rwanda 0.060, Burundi 0.041, CAR 0.037, Kenya 0.037, Rep. Congo 0.030, Tanzania 0.025, Zambia 0.012, Angola 0.010; hazard allocated ~18 %/42 %/70 %/100 % of the 4-week total across +1…+4 (back-loaded because DRC incidence grows and border-zone transmission is only weeks old). `local_transmission` = importation × 0.30/0.33/0.36/0.40 (an imported case needs an extra generation to be confirmed; Uganda's realized precedent shows onward transmission does happen, so the conditional probability is material).
Per-country cells are reported at 2 dp with a **0.01 interior floor**; `ANY_NEIGHBOUR = 1 − ∏(1−p_i)` is computed from the *unrounded* values so the aggregate is not inflated by the floor — this is documented rather than hidden. Bounds hold at every horizon: imported max/ANY/Σ = 0.02/0.06/0.10 (+1), 0.05/0.14/0.17 (+2), 0.09/0.24/0.28 (+3), 0.13/0.32/0.39 (+4); local 0.01/0.02/0.09 → 0.05/0.14/0.14. Both events are non-decreasing across +1…+4 and local ≤ imported everywhere.

### 4.4 Underreporting nowcast (`underreporting/2026-07-28.csv`, 6 rows/country)
Signals triangulated into one reporting-rate distribution per country × metric:
1. **Direct authoritative statement:** WHO estimates the true scale at **2–4× official figures** (STAT/AP, 22 July) and the WHO DG says actual cases "could be more than double the government figures" (Al Jazeera, 25 July) → cases reporting rate 0.25–0.50.
2. **Observed vs expected CFR:** observed 43.9 % and still rising, against 10.0 % for Uganda's hospital-detected cases. With cases at 0.38 and deaths at 0.55, implied true burden = 3,200/0.38 = 8,421 cases and 1,405/0.55 = 2,555 deaths → **true CFR ≈ 30 %**, i.e. the observed 44 % is inflated by death-biased ascertainment. This is the internal consistency test that fixes the *gap* between the two metrics.
3. **Community-death share:** ">60 % of deaths occur in the community before people access care" (STAT/AP 22 July); INSP recorded 84.7 % of the 59 deaths of 6 July as community deaths; validated suspected cases on 20–25 July included 102–137 community deaths per day. Deaths are therefore *better* ascertained than cases in DRC, and survivors are the missing group.
4. **Death-ascertainment ceiling:** post-mortem swabs 43 of 68 deaths (22 Jul), 49 of 89 (23 Jul), 40 of 65 (25 Jul) ≈ 60–65 % of managed deaths swabbed; burials performed 91 %, 80 %, 77 % of alerts; burial-alert *reporting* rates of 29.1 % (7 of 24, 5 Jul) and 40 % (11 of 25, 15 Jul); persistent refusal of swabbing and clandestine burials → deaths reporting rate ≈ 0.40×1.0 + 0.60×0.62 ≈ 0.77 as an upper bound, pulled down to a median of **0.55** by unreported deaths that never generate an alert.
5. **Contact-tracing gap:** Africa CDC via Xinhua — ~97,000 contacts should have been traced but only ~10,000 identified and 8,500 followed (≈10 %); INSP's own follow-up 74.5–82.0 % of *listed* contacts on 20–25 July, always below the 95 % target, >1,400 Ituri contacts unreached in the week to 19 July, 8–10 health zones reporting no follow-up data on 24–25 July.
6. **Testing/lab and access:** Ituri positivity 51.3 % on 25 July (a very high positive fraction indicates far more infection than testing captures); >4-day result waits; 9 of 12 health posts closed in the Heritage health area; ETC arson and absconding patients; unconfirmed local claim of >100 deaths in one Djugu health area.

→ **DRC cases reporting_rate 0.380 (0.310–0.460 / 0.240–0.580)**, factor 2.63 (2.17–3.23 / 1.72–4.17) — brackets WHO's 2–4×. **DRC deaths 0.550 (0.470–0.630 / 0.380–0.750)**, factor 1.82.
**Uganda:** 2,482 persons tested for 20 confirmed cases (0.8 % positivity), 836/836 contacts completed 21-day follow-up with 6 secondary cases detected, all suspected cases reclassified after investigation, 5,465 travellers screened, mobile labs at Bwera and Arua → **cases 0.880 (0.800–0.930 / 0.660–0.970)**. WHO's wider count (21 cases incl. 1 probable; 3 deaths incl. 1 probable) implies a confirmed-basis ceiling of 20/21 = 0.95 for cases and 2/3 = 0.67 for deaths, so **Uganda deaths 0.720 (0.640–0.800 / 0.500–0.900)** — the one untested probable death is the visible confirmed-basis gap, and residual risk of unascertained importations along the trucking corridor keeps the median below 1.
**Interpretation note on the "Uganda ≤ DRC" constraint:** I applied it to the **underreporting** quantity (Uganda underreporting_rate 0.120/0.280 ≤ DRC 0.620/0.450, i.e. Uganda's reporting rate is *higher*). A literal reading requiring Uganda's *reporting_rate* ≤ DRC's would contradict every in-repo signal listed above; the ordering is therefore imposed on underreporting and flagged here explicitly.

### 4.5 Late reporting (`future_underreporting/2026-07-28.csv`, 18 rows/country)
Cohort = week ending **2026-07-26** (epi week 30), of which only 20–25 July is in hand.
`unreported_this_week` = 1 − (R/E) × reporting_rate:
* DRC cases: 1 − 0.75 × 0.38 = **0.715**; DRC deaths: 1 − 0.70 × 0.55 = **0.615**.
* Recoverable (backfillable) portion = (1 − R/E) × reporting_rate: cases 0.25 × 0.38 = 0.095, deaths 0.30 × 0.55 = 0.165. I let a small part persist beyond +4, so Σ late_report = **0.085** (cases) and **0.150** (deaths), leaving still_unreported_+4 = 0.630 and 0.465.
* Delay shape: front-loaded (fast lab catch-up in a now-decentralised network, North Kivu backlog cleared) with a dragging consolidation tail — cases 0.045 / 0.022 / 0.011 / 0.007; deaths 0.072 / 0.040 / 0.023 / 0.015. Deaths backfill more (in fraction-of-true terms) because community-death confirmation depends on post-mortem swabs and on the DHIS2 harmonisation cycle that produced the 22 July +174-death step.
* In level terms this says ~600 week-30 cases are visible now and ~800 will eventually be attributed to week 30 — a 33 % upward revision, the same order as the observed 272-case / 174-death harmonisation step.
* Uganda: no cases in the cohort, so the quantities are read as *conditional* fractions (what would be missing were the week to contain true cases) — right-truncation plus care-seeking/testing delay at a country with active PoE screening but no contacts under follow-up: cases 0.300 now, backfilling 0.100 / 0.045 / 0.017 / 0.008 to a residual 0.130; deaths 0.400 now, backfilling 0.060 / 0.028 / 0.015 / 0.007 to 0.290.
* Median identity `still_+k = unreported − Σ_{j≤k} late_j` holds exactly for every series. Interval columns for `still_unreported_fraction` are obtained by scaling the `unreported_this_week` interval by the median ratio still_k/unreported (multiplicative rather than additive), which keeps every value inside [0,1] and non-increasing in k — an additive subtraction would have driven Uganda's lo90 negative.

---

## 5. Cross-deliverable coherence (Step 4)

1. **Numbers ↔ turning points.** The median case path grows at decaying weekly ratios 1.17 → 1.08, i.e. it ends +4 at the boundary between `continued_trend` and `plateau`. That is exactly what the regime table says: continued_trend is still the modal single regime at +4 (0.44) but `any_substantial_change` (0.56) is more likely than not, with plateau 0.24 and peak_decline 0.20 — and peak_decline is held to 0.03 at +1 where the median is unambiguously growing. Death regimes are shifted one horizon later, matching the one-week case→death lag used to set incremental CFR.
2. **Numbers ↔ underreporting.** Cases are far less well reported (0.38) than deaths (0.55), so the case intervals are proportionally wider than the death intervals (+4 90 % width / median: cases (10,660−4,790)/6,790 = 0.86 vs deaths (5,925−2,072)/3,283 = 1.17 in absolute terms but only because deaths inherit both the case-band and CFR-band uncertainty; on the *weekly-new* rows the case band spans 0.30–2.42× the median while the CFR itself is allowed to move only 0.42–0.61). The CFR path (43.9 % → 48.3 %) is precisely the case-vs-death ascertainment gap in §4.4: reported CFR sits above the implied true CFR of ~30 % because deaths are ascertained ~1.4× better than cases (0.55/0.38), and 0.30 × (0.55/0.38) = 0.43 ≈ the observed 43.9 %. The two deliverables are quantitatively locked together by that identity.
3. **Late reporting ↔ underreporting.** still_unreported_+4 ≥ underreporting_rate and of the same order in all four series: DRC cases 0.630 vs 0.620; DRC deaths 0.465 vs 0.450; Uganda cases 0.130 vs 0.120; Uganda deaths 0.290 vs 0.280. The recoverable backfill (0.085 / 0.150 / 0.170 / 0.110) is additional to, and not double-counted in, the permanent undercount — by construction, since `unreported_this_week` was built as (permanent undercount) + (truncation × reporting rate).
4. **Late reporting ↔ numbers.** Because ~28 % of week-30 cases (0.085/0.30 of what will ever be reported) are still to arrive, and because the 22 July harmonisation shows revisions arriving in lumps, the +1/+2 upper bounds carry an explicit backlog allowance (+60–65/week in the median, up to ~1.7× the median at hi90). Symmetrically, the low daily counts of 20–21 July (50, 63) are read as truncation/reporting artifacts, not as a dip — which is why plateau at +1 is only 0.12.
5. **Spillover ↔ the rest.** Same affected set, same anchors, same hotspot read: Ituri (89.0 % of cumulative cases, 92.0 % of new confirmations on 25 July) with newly affected border zones Mahagi/Aru/Ariwara and the fresh Haut-Uele focus. Because the numbers deliverable projects ~3,600 further reported cases (≈9,000 true, given the 2.6× factor) with `reacceleration` held at 0.12–0.13, neighbour importation hazard is back-loaded and rising: ANY_NEIGHBOUR imported 0.06 → 0.32. South Sudan is ranked first precisely because the growth and the new foci are on that flank. Uganda's `reacceleration` probability at +4 (0.34) is the same number as the Uganda-case upper-tail used in the numbers CSV, and it is deliberately larger than any single neighbour's importation probability because Uganda's corridor is the only one with measured passenger volumes and a realized precedent.
6. **No pharmaceutical channel** is used anywhere: the CFR path is driven only by ascertainment and care access, and `peak_decline` growth is attributed to surveillance/IPC/burial scale-up, never to vaccine or therapeutic effect.

---

## 6. Self-check

* Interval ordering `lo90 ≤ lo50 ≤ median ≤ hi50 ≤ hi90` verified row by row in all five CSVs.
* **Numbers:** 16 rows/country (32 total). Cumulative = anchor + Σ weekly-new for medians and for every interval column on DRC (e.g. cases hi50 3,200+1,015+1,090+1,235+1,390 = 7,930 ✓; deaths median 1,405+426+439+488+525 = 3,283 ✓). Cumulative ≥ anchor everywhere. All values non-negative integers. Corner CFRs 43.3–55.6 %, inside the declared 40–56 % band.
* **Turning points:** 40 rows/country (80 total). Each {country, metric, horizon} regime set sums to exactly 1.00 (checked all 16 sets); `any_substantial_change` = plateau + peak_decline + reacceleration exactly; death `any_substantial_change` ≤ case at the same horizon (0.21≤0.27, 0.30≤0.37, 0.39≤0.47, 0.48≤0.56 for DRC; 0.08≤0.13, 0.13≤0.21, 0.18≤0.28, 0.22≤0.34 for Uganda); all probabilities interior (0.01–0.92).
* **Spillover:** 8 rows per neighbour × 9 = 72 plus 8 ANY = 80 rows. Non-decreasing in horizon for both events and every country; local_transmission ≤ imported_case in all 36 country-horizon pairs; ANY bounds max ≤ ANY ≤ Σ hold at all four horizons for both events; no 0.00 or 1.00.
* **Underreporting:** 6 rows/country (12 total). Transforms exact: underreporting_rate = 1 − reporting_rate with quantiles flipped; underreporting_factor = 1/reporting_rate with quantiles flipped (1/0.380 = 2.63, 1/0.460 = 2.17, 1/0.310 = 3.23, 1/0.580 = 1.72, 1/0.240 = 4.17). Rates 3 dp, factors 2 dp. Uganda underreporting < DRC underreporting for both metrics (interpretation flagged in §4.4). No reporting_rate = 1.0.
* **Late reporting:** 18 rows/country (36 total). `unreported_this_week ≈ Σ late_report + still_unreported_+4` exact at the median for all four series (0.715 = 0.085 + 0.630; 0.615 = 0.150 + 0.465; 0.300 = 0.170 + 0.130; 0.400 = 0.110 + 0.290). still_unreported non-increasing in every column of every series; all fractions in [0,1].
* **Shared-frame columns identical across CSVs:** forecast_date 2026-07-28 everywhere; anchor_date 2026-07-25 everywhere; days_from_anchor 8/15/22/29 tied to horizon_date 2026-08-02/09/16/23 in numbers, turning_points and spread; horizon_week_ending in the late-reporting file uses the same four dates; current_week_ending 2026-07-26.
* Every figure above traces to one of the files listed in §1; no outside or remembered numbers were used (no historical BDBV CFR benchmark is invoked — Uganda's own 10.0 % serves as the in-repo comparator).

### Known deviations, stated rather than hidden
1. Uganda's anchor is carried forward 4 days (21 → 25 July) so that `anchor_date` can be identical across every CSV, as the shared frame requires.
2. Uganda's cumulative intervals come from a cumulative rare-event distribution instead of comonotone summation of weekly bands; DRC's come from comonotone summation.
3. Uganda's weekly-new death hi90 = 1 is roughly a 95th percentile, set to avoid a degenerate zero-width interval.
4. Spillover per-country probabilities are floored at 0.01 by the 2-dp format; ANY_NEIGHBOUR is computed from the unrounded values.
5. "Uganda ≤ DRC" is applied to the underreporting quantity, not to reporting_rate (§4.4).
6. DRC's 2026-06-28 weekly point uses WHO's 1,307 because the INSP daily file has no 28 June row.
