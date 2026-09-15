# Current underreporting nowcast — 2026 Bundibugyo virus disease outbreak (DR Congo, Uganda)

**forecast_date:** 2026-09-15 (from run context; no clock available)
**Output:** `/home/user/Ebola-Forecast-Claude-all-data/forecasts/underreporting/2026-09-15.csv`
**Prior companion:** `reasoning/2026-09-08_underreporting.md` + `forecasts/underreporting/2026-09-08.csv`
(read and used as a prior to compare against, **not** copied; every number below re-derived from the
refreshed repo files).

This is a **present-state nowcast keyed to `anchor_date`** of the *permanent* undercount — cases and
deaths that will never enter the confirmed counts. It is **not** a late-reporting backfill estimate
and **not** a 1–4-week forecast of counts, regime or spillover. There are no horizon columns.

---

## 1. Sources actually read this run (all in-repo)

| File | Used for |
|---|---|
| `data/processed/DRC_numerical_data_daily.csv` | DRC daily cumulative confirmed cases / deaths / recoveries / suspects in isolation; series now runs to **2026-09-12**. Anchor-week rows are clean and reconcile exactly with the INSP narratives (§2). |
| `data/processed/DRC_numerical_data_daily_metadata.json` | Provenance (INRB-UMIE/BDBV2026-Data mirror of INSP sitreps); clean GitHub series `latest_date` **2026-09-10** (7,022 / 3,398 / 1,671 / 837); `insp_gap_fallbacks` for **2026-09-11** (SitRep N°120: 7,113 / 3,437) and `insp_fallback` for **2026-09-12** (SitRep N°121, `https://insp.cd/sitrep-n121-mvebdb-12-09-2026/`: 7,200 / 3,475). **New defect:** the 12 September fallback carries `national_cumulative_recovered_cases: "7"`, a parse artefact; the combined CSV correctly leaves recoveries blank on 11 and 12 September, so the last reliable recoveries value is **1,671 at 10 September**. Suspected-case column still frozen at 2026-08-04 (270), suspected-death column still frozen at 2026-07-11 (91), suspects-under-investigation frozen at 2026-08-04 (13,393). |
| `data/processed/uganda/numerical_data_uganda_numerical_values.csv` | Uganda dashboard snapshots 2026-07-21 and 2026-07-28: 20 confirmed, 2 deaths, 18 recoveries, 15 imported / 5 local, 831 contacts listed, 821 completed 21 days, 0 active, 604 alerts / 594 verified, 5,465 travellers screened, **3,525 persons tested**. |
| `data/processed/uganda/numerical_data_uganda_metadata.json` | `dashboard_as_of_date` **2026-07-28**, `dashboard_updated_relative` "**Updated 49 days ago**" (28 July + 49 = **15 September**, exactly the forecast_date); `latest_total_persons_tested` 3,525. |
| `data/spread-summaries/spread_summary.json` | DRC country record (status **active**, last confirmed case **2026-09-12**, INSP N°115–N°121 daily narratives, **WHO weekly external situation report 17 with data as of 6 September**); provincial and zone records (Ituri, North Kivu, Haut-Uélé, Bas-Uélé, Tshopo, South Kivu and the **new seventh province, Sud Ubangi**; Bunia, Mongbwalu, Rwampara, Nizi, Bambu, Katwa, Butembo, Beni, Goma…); Uganda record (status **ended**); France (**ended**); Germany (medevac only). |
| `data/context-summaries/context_summary.json` | Surveillance/data-quality records to **12 September**: the national alert funnel 7–12 Sep; Ituri unallocated treatment-centre deaths 366 (5 Sep) → 387 (7) → 408 (8); health-worker cohort (WHO, 6 Sep: **167 infections, 47 deaths**); **Sud Ubangi transmitting no alert data at all on 11 and 12 September**; South Kivu PoEs still without isolation facilities (11 and 12 Sep); Haut-Uélé RCCE stockouts and >2 months of unpaid providers; **North Kivu CREC actors unpaid >3 months and demotivated (12 Sep)**; Bas-Uélé roads impassable, weak transmission of zone reports and a patient escaped from isolation (12 Sep); Buta 23-day health-centre closure; AFC/M23 movement restrictions (WHO 23 Aug); isolation refusals in Ituri to 6 September (19). |
| `data/npi-summaries/npi_summary.json` | Ituri and North Kivu death alerts / post-mortem swabs / safe burials **7–12 September**; Ituri laboratory samples and positives 7–10 September; contact follow-up seen/to-follow 7–12 September; ring opening Ituri and North Kivu 7–12 September; point-of-entry traveller volumes and functionality 11–12 September; bed capacity and occupancy 11–12 September; North Kivu community-alert notification 11–12 September. |
| `data/pharma-summaries/pharma_summary.json` | Bed capacity/occupancy (Ituri **476 patients for 1,015 beds, 46.9%** on 12 Sep with 131 admissions); **WHO as of 6 September: 2,007 people vaccinated with Ervebo across six health zones in three provinces — 1,083 Makiso-Kisangani, 195 Mangobo, 156 Kabondo, 55 Bafwasende (Tshopo), 498 Buta (Bas-Uélé) and just 20 in Gombe (Ituri)**; **SAGE (19 Aug) concluded evidence is insufficient for programmatic Ervebo use against BDBV, WHO recommending use only within a research protocol**; **frontline vaccination in Bunia only *planned to start 15 September*, i.e. after the anchor**; ERVEBO stockout at Buta suspending Bas-Uélé vaccination 5–12 September; PARTNERS (60 participants) and EBO-PEP (41 participants) trials. |
| `data/web_research/flexible_summary.json` | **New φ_t benchmark:** pooled meta-analysed BDBV case-fatality **32.8% (95% CI 25.8–40.2)** from 29 primary studies / 1,593 probable-or-confirmed cases (Sigfrid et al., *EClinicalMedicine*, 3 September 2026; `confidence: high`). Also the earlier **25–51%** scoping-review band (Boatemaa/Osei/Forkuo, *BMC Infect Dis*, 9 July 2026, corroborated by US CDC MMWR 25–50%); historical **2007–08 Uganda ~25–36%** and **2012 DRC Orientale 34–58%** (Olwit et al., *Infection and Drug Resistance*, 3 September 2026); the **WHO Secretariat IHR Emergency Committee 3–4× triangulation** (meeting 18 August, report 28 August; assessment period 17 May – 12 August; `confidence: high`) with mortality treated as the more reliable growth indicator "given higher relative ascertainment of fatal outcomes"; the frontline-worker preprint (Verheyden & Mudogo, 8 Sep: HW CFR 29.1% vs 44.7% nationally on 30 July, RR 0.65, authors attributing the gap to earlier recognition/care access rather than lower severity); the zone CFR-heterogeneity preprint (28.3–68.5%); **IMC SitRep #13 (10 Sep, data to 8 Sep) Ugandan alert cascade**; the epiforecasts/open-source nowcast records (still **no numerical output** in the repo). |
| `data/web_research/other_findings_summary.json` | Level benchmark **unchanged** (record `end_date` 2026-09-02, `date_accessed` 2026-09-08): Africa CDC via AP/ABC News (2 Sep) "true number of cases may be **three times** the recorded figure"; the 21 August "only **30 to 40 percent** of cases have been detected"; the older WHO 2–4× / "more than double". |
| `data/web_research/effectiveness_summary.json` | Community-death-share record (to 6 Sep); contact-tracing-coverage record (to 4 Sep, **up to 80% of new cases outside known contacts**, CDC via Al Jazeera 2 Sep); **new mid-September records**: the official 10 September technical evaluation declaring the epidemic "under control" with the peak placed in the third week of August and **10 of 61 zones ≥21 days without a case**, carried with countervailing indicators including **North Kivu treatment centres at 141.4% occupancy** and a first case in a seventh province; the **Sud-Ubangi index case who crossed two international borders and a third of the country undetected**; **screening checkpoints left unstaffed by a pay strike on the Iga-Barrière–Nizi axis (11 Sep)**; **full suspension of the response in Damas health zone from 13 September** after a four-day ambulance-driver stoppage the previous week; re-infection of the cleared Kayna zone and the North Kivu surge. |
| `data/web_research/acceptance_summary.json` | **Confirmed patient absconded and still at home in Tshopo (10 Sep)**; **community deaths and accusations/attacks against response teams at Bule, Djugu (14 Sep)**; Munzambaye household refusing decontamination (9–10 Sep); the 30 Aug–4 Sep isolation-refusal episode (17–21/day in Ituri); post-mortem sampling refusals (early September); Uganda's 21-day supervised quarantine for pupils arriving from DR Congo. |
| `data/raw/bdbv2026_mobility_data/README_bdbv2026_mobility_data.md` | Mobility mirror **unchanged** (manifest `checked_at` 2026-07-27): IDP matrices end 2025-12-22; the March "inflow" file is byte-identical to the outflow file; short-trip rows are not origin-specific; **Kilo dropped in canonicalisation**; 7 Uganda-bound PoEs carrying **4,357 mean daily / 30,500 mean weekly** passengers (448+566+131+264+1,308+593+1,047 = 4,357; 3,137+3,964+919+1,846+9,158+4,150+7,326 = 30,500). |

No external or remembered numbers are used. The applied benchmarks are labelled where they appear
(§3, §4, §10) and all are taken from files in this repo and treated as uncertain.

---

## 2. Frame: countries in / out, and the anchors

**Included:**

* **Democratic Republic of the Congo** — `status: active`; last confirmed case **2026-09-12**;
  **62 of 167 health zones (37.1%)** after **Sud Ubangi (Bulu health zone)** became the **seventh
  affected province** on 10 September. Note the zone denominator was **harmonised from 151 to 167**
  this week, so week-on-week zone-coverage comparisons are not like-for-like.
* **Uganda** — a genuine cross-border transmission chain (15 imported + 5 locally acquired; WHO
  records 6 secondary cases found during contact follow-up), so **not** medevac-only and therefore
  **in**, per the run instruction. **Caveat carried forward:** `spread_summary.json` carries Uganda
  as `status: ended`; last confirmed case **2026-06-21**; MoH declared it over 28 July; **WHO
  declared the end of the outbreak on 25 August**, and WHO external situation report 17 (data as of
  6 September) lists Uganda's outbreak status as **ended**. At the forecast_date it is **86 days**
  since the last confirmed case (21 June → 15 September: 9 + 31 + 31 + 15). The Uganda rows are the
  **final cumulative undercount of a closed chain** and must not be read as a statement about
  current transmission.

**Excluded, and why (single imported / medevac cases, no secondary transmission):**

* **France** — one imported case (ALIMA physician, confirmed 24 June); `status: ended`, discharged
  4 July; WHO considers the episode over.
* **Germany** — one US humanitarian worker infected in Bunia and **medically evacuated** to Frankfurt
  University Hospital; `first_case_date` and `last_confirmed_case_date` both `null`; no secondary
  case; the record notes Germany does not appear in WHO's country summary table.
* **South Africa** (no laboratory-confirmed case, preparedness only) and **Israel** (a *suspected*
  imported case, Al Jazeera 11 August, no reported outcome in any repo file — an unresolved alert,
  not a case). No other country carries a `country` record in `spread_summary.json`.

**Anchor dates (as-of date of the latest reliable reported counts, per country):**

* **DRC — `anchor_date` = 2026-09-12**: **7,200** cumulative confirmed cases and **3,475** confirmed
  deaths (crude case fatality 48.26%), from **INSP situation report N°121 for the reporting day of
  12 September 2026** (87 new confirmed cases; 28 community deaths confirmed by post-mortem swab plus
  10 confirmed intra-CTE deaths = 38 confirmed deaths).
  *Series-quality reconciliation (all six anchor-week days check out).* The numeric CSV and the INSP
  narratives agree **exactly** on every daily delta:
  7 Sep +71 cases (31 community + 10 CTE = 41 deaths) → 6,757 / 3,267;
  8 Sep +86 (19 + 24 = 43) → 6,843 / 3,310;
  9 Sep +99 (29 + 10 = 39) → 6,942 / 3,349;
  10 Sep +80 (31 + 18 = 49) → 7,022 / 3,398;
  11 Sep +91 (32 + 7 = 39) → 7,113 / 3,437;
  12 Sep +87 (28 + 10 = 38) → 7,200 / 3,475.
  Two summation checks: 71+86+99+80+91+87 = **514** and 6,686 + 514 = **7,200**;
  41+43+39+49+39+38 = **249** and 3,226 + 249 = **3,475**. The GitHub metadata's `latest_date`
  2026-09-10 values (7,022 / 3,398 / 1,671) match the CSV exactly.
* **Uganda — `anchor_date` = 2026-09-06** (advanced from 2026-08-23 last week): **20** confirmed
  cases and **2** confirmed deaths, from **WHO's weekly external situation report 17, data as of
  6 September 2026**, which lists Uganda's outbreak status as **ended**, records no new confirmed
  case and no new confirmed death in the last seven days and retains **20 confirmed + 1 probable
  case and 2 confirmed + 1 probable death (21 cases, 3 deaths, CFR 14.3%)** as historical totals.
  This is the newest *authoritative* as-of date for Ugandan counts in the repo; the MoH dashboard
  remains frozen at 28 July with the identical 20 / 2 / 18. The two anchors are kept per-country.

**Reconciliation where in-repo sources disagree (rule: WHO / national MoH over aggregators):**

* **DRC counts.** INSP (national institute) is used throughout because it alone reaches the anchor
  date; **WHO external situation report 17 (data as of 6 September) gives 6,686 / 3,226, identical
  to the CSV row for 6 September**, so WHO and INSP agree exactly where they overlap.
* **Level benchmark.** The **WHO Secretariat's 3–4× triangulation** (IHR EC report, `confidence:
  high`) continues to govern over **Africa CDC's 30–40% detected** (wire-quoted, `confidence: med`).
  They overlap on 0.300–0.333 and Africa CDC's 2 September restatement lands at 0.333.
* **Expected true CFR (φ_t).** Two literature benchmarks now conflict: the pooled meta-analysis
  **32.8% (25.8–40.2)** and the scoping-review band **25–51%**. Both are literature, neither is
  WHO/MoH, so neither takes authority precedence; they are triangulated in §3 rather than ranked.
* **Health-worker cohort.** WHO for **6 September**: **167 confirmed infections, 47 deaths**
  ⇒ crude 47/167 = **0.28144** (167 × 0.2814 = 46.99). Africa CDC for 26–28 August gave 174
  infections (170 DRC + 4 Uganda) and 49 deaths ⇒ 49/170 = 0.28824. WHO is used; the two crude
  ratios agree closely.
* **Community-death share.** INSP's own daily community/CTE split is used (§5). No newer wire figure
  contradicts it this week; the AP "97%" single-day outlier of 17 August remains set aside.
* **Contact-tracing coverage** remains four unreconciled measures, never averaged: (a) share of
  *expected* contacts ever identified (AP 16% at 21 Aug); (b) share of *listed* contacts seen (INSP
  **87.37%** across the anchor week); (c) *depth* of listing (~10 per patient in DRC vs >40 in
  Uganda, Kaseya); (d) share of new cases arising **outside** monitored contacts (Al Jazeera 2 Sep
  citing CDC: **up to 80%**). Measure (d) has not been re-measured since 2 September.
* **"Peak passed" claim.** The 10 September Kinshasa technical evaluation and the government's
  "under control" framing (Radio Okapi 11 Sep, Actualite.cd 12 Sep, AFP 13 Sep) are recorded in
  `effectiveness_summary.json` as an **official assessment, not an independent evaluation**, and the
  same records carry the countervailing indicators. It is not used to move the level.

---

## 3. DRC — shared CFR structure (input to both metrics)

**Observed at the anchor (2026-09-12):**

1. **Crude CFR:** 3,475 / 7,200. 7,200 × 0.4826 = 3,474.72; 3,475 − 3,474.72 = 0.28;
   0.28 / 7,200 = 0.0000389 ⇒ **0.482639 → 48.26%**.
2. **Resolved-outcome CFR** (last day with recoveries, 10 September): deaths 3,398, recoveries 1,671
   ⇒ resolved 5,069. 5,069 × 0.67 = 3,396.23; 3,398 − 3,396.23 = 1.77; 1.77 / 5,069 = 0.000349 ⇒
   **0.670349 → 67.03%**. Resolution completeness 5,069 / 7,022 = **72.19%** (7,022 × 0.7219 =
   5,069.2), up from 71.52%; cases with no recorded outcome 7,022 − 5,069 = **1,953 (27.81%)**.
3. **Trajectory of the crude CFR:** 48.250 (6 Sep) → 48.350 (7) → 48.371 (8) → 48.243 (9) →
   48.391 (10) → 48.320 (11) → **48.264% (12 Sep)**. Change 48.264 − 48.250 = **+0.014 pp over
   6 days = +0.002 pp/day**, against **−0.047 pp/day** last week. **Last week's first-ever decline
   did not persist; the crude CFR is flat.**
4. **Deaths added per case added since the previous anchor:** cases 6,686 → 7,200 = **+514**;
   deaths 3,226 → 3,475 = **+249**; 514 × 0.4844 = 248.98 ⇒ 249 / 514 = **48.44%**, against
   **44.64%** (31 Aug–5 Sep), 52.56% (23–30 Aug) and 55.71% (16–22 Aug). Decomposed by province:
   **Ituri 133 / 250 = 53.20%** (was 40.00%), **North Kivu 105 / 230 = 45.65%** (was 56.71%) — the
   two provinces have **swapped places**. Daily rates: confirmations 84.0 → **85.7/day (+2.0%)**,
   confirmed deaths 37.5 → **41.5/day (+10.7%)**. Fewer cases found per death — the reverse of last
   week's ascertainment signature.
5. **Provincial and zone CFRs at the anchor (INSP tables, 12 September):**
   Ituri **5,615 / 2,559 = 45.58%** (5,615 × 0.4557 = 2,558.7); North Kivu **1,269 / 786 = 61.94%**
   (1,269 × 0.6194 = 786.0), down from 65.90%; best-ascertained zone **Bunia 1,564 / 495 = 31.65%**
   (1,564 × 0.3165 = 494.99). Ituri + North Kivu = 6,884 of 7,200 = **95.61%** of the caseload.

**Censoring-adjusted CFR among *reported* cases (φ_r).** Deaths resolve faster than recoveries, so
48.26% is biased low and 67.03% biased high. With a ~10-day lag from confirmation to death
registration (cases on 2 September = 6,342):

* 10-day lag: 3,475 / 6,342 → 6,342 × 0.5479 = 3,474.8 ⇒ **0.54793**.
* 7-day lag: cases(5 Sep) = 6,604 ⇒ 6,604 × 0.5262 = 3,475.0 ⇒ **0.52620**.
* 12-day lag: cases(31 Aug) = 6,186 ⇒ 3,475 / 6,186 = **0.56175**.
* 14-day lag: cases(29 Aug) = 6,041 ⇒ 3,475 / 6,041 = **0.57524**.

→ **φ_r ≈ 0.548**, bracketed by [0.483, 0.670] and, on defensible lag choices, **[0.526, 0.575]**.
(Essentially unchanged from 0.548 last week — the censoring structure is stable.)

**Expected/true CFR (φ_t) — references, all in-repo and all labelled as uncertain:**

* **(Labelled external benchmark, NEW and decisive this round)** **Pooled meta-analysed BDBV case
  fatality 32.8% (95% CI 25.8–40.2)**, from the Rapid Research Needs Appraisal of 29 primary studies
  covering 1,593 probable or confirmed BVD cases (Sigfrid, Spasenoska, O'Dwyer, de Swart, Harriss,
  Mendy, Villanueva, Henschke & Norton, *EClinicalMedicine*, 3 September 2026), in
  `flexible_summary.json`, `confidence: high`. This is the first *pooled point estimate with an
  interval* in the repo; it supersedes nothing but it materially narrows the plausible region and
  sits **below** the 0.43 central value used last week.
* **(Labelled external benchmark)** Historical BDBV case-fatality range **25%–51%** (Boatemaa, Osei
  & Forkuo, *BMC Infect Dis*, 9 July 2026), corroborated by **US CDC MMWR 25%–50%**.
* **(Labelled external benchmark)** Outbreak-specific historical anchors: **2007–08 Bundibugyo
  District, Uganda ≈ 25–36%**; **2012 Orientale Province, DRC 34–58%** (Olwit, Ombongi, Ataryeba,
  Nantongo & Shamim, *Infection and Drug Resistance*, 3 September 2026, explicitly a narrative
  review).
* **Best-ascertained in-repo subgroup — frontline health personnel:** WHO (6 September) **167
  infections, 47 deaths**; crude 47 / 167 = **0.28144**. The 8 September medRxiv preprint
  (Verheyden & Mudogo) gives HW CFR **29.1% vs 44.7%** nationally on 30 July (RR 0.65, 95% CI
  0.51–0.84) and states the lower mortality **"likely reflects earlier recognition or care access
  rather than lower severity"** — an in-repo warning that this cohort *overstates* the ascertainment
  differential.
* **Best-ascertained geography:** **Bunia**, 495 / 1,564 = **0.31650** at the anchor.
* **Zone floor from the CFR-heterogeneity preprint** (data through 20 July): crude zone ratios
  **28.3%–68.5%**, which the authors conclude index **surveillance heterogeneity and ascertainment
  rather than biological severity**.

**Chosen φ_t = 0.40 central, 0.30–0.51.** The pooled 0.328 is the single best historical point
estimate, but it averages small, largely facility-based historical outbreaks. At this anchor
**68.27% of confirmed deaths occurred outside treatment centres**, there is **no licensed BDBV
therapeutic**, **SAGE (19 August) found the evidence insufficient for programmatic Ervebo use** and
recommended research-protocol use only, and **only 20 of the 2,007 people vaccinated by 6 September
were in Ituri**, with Bunia frontline vaccination **planned to start 15 September — after the
anchor**. φ_t is therefore placed above the pooled point, inside the 25–51% band and inside the
2012-DRC range, but well below last week's 0.43.

**Ratio of death- to case-reporting rates, r_D / r_C = φ_r / φ_t** (the censoring factor cancels,
because it applies to the reported and the true series alike):

| Reference for φ_t | Arithmetic | r_D / r_C |
|---|---|---|
| Scoping-review upper limit 0.51 | 0.548 / 0.51 | **1.07** |
| Last week's central 0.43 | 0.548 / 0.43 | **1.27** |
| Meta-analysis CI upper 0.402 | 0.548 / 0.402 | **1.36** |
| **Chosen φ_t 0.40** | 0.548 / 0.40 | **1.37** |
| Best-ascertained zone (Bunia), crude-to-crude | 0.48264 / 0.31650 | **1.52** |
| Meta-analysis pooled point 0.328 | 0.548 / 0.328 | **1.67** |
| Zone floor 0.283 (heterogeneity preprint), crude-to-crude | 0.48264 / 0.28300 | **1.71** |
| Frontline-worker cohort (WHO 6 Sep), crude-to-crude | 0.48264 / 0.28144 | **1.71** |
| Meta-analysis CI lower 0.258 | 0.548 / 0.258 | **2.12** |

→ **r_D / r_C ≈ 1.36 central, 1.08–1.83 range.** Direction: **deaths remain ascertained better than
cases** — corroborated institutionally, since the **WHO Secretariat's IHR EC assessment explicitly
treats deaths as "the more reliable growth indicator given higher relative ascertainment of fatal
outcomes"**. The ratio rises from last week's 1.30 for one traceable reason: the new pooled
meta-analytic CFR benchmark pulls φ_t down from 0.43 to 0.40. It is deliberately held *below* the
cohort- and zone-derived values (1.52–1.71) because health workers and Bunia residents get earlier
and better care — a caveat the frontline-worker preprint itself states.

---

## 4. DRC — cases

**Level anchors (labelled external benchmarks, all in-repo; unchanged this round).**

1. **WHO Secretariat, second IHR Emergency Committee meeting report** (meeting 18 August, report
   transmitted 28 August 2026; assessment period 17 May – 12 August), `flexible_summary.json`,
   `confidence: high`: "**the true size of the epidemic is 3 to 4 times larger than reflected by
   surveillance data**" ⇒ reporting_rate **0.250–0.333**, midpoint 0.292.
2. **Africa CDC via AP/ABC News, 2 September 2026** (`confidence: med`): true cases "**may be three
   times the recorded figure**" ⇒ **0.333**.
3. **Africa CDC (Yap Boum) via AP, 21 August 2026** (`confidence: med`): "**only 30 to 40 percent of
   cases have been detected**" ⇒ **0.300–0.400**.
4. **WHO, 22–25 July 2026** (`confidence: med`): two to four times / "more than double" ⇒
   **0.250–0.500**.

(1) and (3) intersect on **0.300–0.333**; (2) lands at **0.333**. The consensus point remains **3×,
i.e. 0.333**. Nothing in this week's web-research files updates the multiplier.

**Signals pointing up (better ascertainment) — measured over 7–12 September:**

| Signal | Arithmetic at the anchor week | Direction, magnitude |
|---|---|---|
| **Ituri positivity fell again at higher throughput** | Positives/samples: 41/279 (7 Sep), 55/338 (8), 47/312 (9), 30/294 (10) ⇒ **173 / 1,223 = 14.15%** (1,223 × 0.1414 = 172.9), against **17.33%** (31 Aug–5 Sep), 17.79% (23–30 Aug) and 20.87% (16–22 Aug); throughput 1,223/4 = **305.8/day** against 298/day | **Up, moderate–strong**: a fifth consecutive weekly fall in positivity on rising volume |
| **Point-of-entry network restored** | 11 Sep: 269,580 travellers, **97.7% screened**, **all strategic points functional (100%)**, PoE reporting completeness 88.9% (104/117); 12 Sep: 260,928 travellers, 97.9% screened, 100% functional, completeness 90.6% (106/117) | **Up, moderate**: against only **1 of Ituri's 11 strategic crossings** uninterrupted on 3–4 September |
| **National contact follow-up held** | Seen/to-follow: 21,359/24,719 (7 Sep), 21,723/25,108 (8), 19,945/23,630 (9), 25,117/28,672 (10), 23,416/26,763 (11), 24,476/26,816 (12) ⇒ **136,036 / 155,708 = 87.37%** (155,708 × 0.8736 = 136,026.5), against **87.22%** last week | Up, small |
| **Contact-list depth improved slightly** | Listed contacts at the anchor **26,816** for 7,200 confirmed cases = **3.724 per case** (7,200 × 3.7244 = 26,815.7), up from 3.616 | Up, small |
| **Every validated suspect investigated** | 100% of validated suspected cases investigated on **all six** anchor-week days; **2,369** validated in the week = **4.61 per confirmed case** (vs 4.49) | Up, small |
| **Isolation capacity not binding in Ituri** | **476 patients for 1,015 beds (46.9%)** on 12 September with **131 admissions** against 88 exits | Up: no admission barrier in the epicentre |
| **Geographic contraction in the old epicentre** | WHO report 17 (data to 6 Sep): Ituri's share of newly reported cases fell **77.1% → 66.5%** between the two most recent 21-day windows and its confirmed deaths fell 671 → 548; Mongbwalu, a previously prominent hotspot, is declining; **9 of 61 zones** reported no confirmed case in 17 Aug – 6 Sep | Up, moderate |
| **Official assessment of a passed peak** | 10 September Kinshasa technical evaluation; **10 of 61 affected zones with no new case for ≥21 days** (Actualite.cd 12 Sep, AFP 13 Sep) | Up, but **not independently verified**; not used to move the level |

**Signals pointing down (worse ascertainment):**

| Signal | Arithmetic / value at or near the anchor | Direction, magnitude |
|---|---|---|
| **Alert verification collapsed** | Alerts 1,508 (7 Sep), 2,140 (8), 1,941 (9), 2,254 (10), 1,923 (11), 1,978 (12) = **11,744**; verified 1,240 + 1,389 + 1,666 + 1,846 + 1,658 + 1,801 = **9,600** ⇒ **81.74%** (11,744 × 0.8174 = 9,599.5), against **90.14%** last week and WHO's 89.4% for 31 Aug–6 Sep. On **8 September only 64.9%** of alerts were verified — more than a third unverified in a single day | **Down, strong** |
| **A seventh, silent province** | **Sud Ubangi** affected from 10 September (Bulu health zone); **all of its alert indicators are carried as "not available" on both 11 and 12 September**, contact listing around its first confirmed case still under way, and it appears in none of the PoE, IPC, case-management, RCCE or logistics sections | **Down, strong**: an entire province outside the reporting system |
| **The Sud-Ubangi index case was never intercepted** | Actualite.cd (14 Sep) and AP/NBC (11 Sep): a 23-year-old left Kamanyola (South Kivu) on 10 July, travelled through Rwanda and Uganda, re-entered via Ituri, passed Bunia, Kisangani and Lisala, arrived 3 September and died 5 September, becoming symptomatic on the river leg — **two international borders, several provinces and a river route crossed without interception** | Down, strong: direct evidence on screening reach |
| **Marginal case-fatality rose again** | 249/514 = **48.44%** against 44.64% last week; **Ituri's marginal ratio jumped 40.0% → 53.2%**; daily confirmed deaths +10.7% against confirmations +2.0%; the crude CFR's first-ever decline reversed to flat | **Down, moderate–strong**: the cleanest ascertainment signal moved against |
| **Half of investigated suspects are never isolated** | Transferred to a transit or treatment centre: 154 + 229 + 205 + 192 + 204 + 197 = **1,181 of 2,369 = 49.85%** (2,369 × 0.4985 = 1,180.9), down from 53.9%; WHO for 31 Aug–6 Sep: **1,319 of 2,480 (53.2%)** isolated despite 100% investigation | Down |
| **Ring opening in Ituri fell further** | 25/70 (7 Sep), 15/59 (8), 24/77 (9), 25/83 (10), 26/71 (11), 28/66 (12) ⇒ **143 / 426 = 33.57%**, against **39.92%** last week and 43.48% the week before. North Kivu is better at 31/49 (63%) and 31/48 (64%) | Down |
| **North Kivu notifies under half its expected community alerts** | **241 of 450 (53.6%)** on 11 September and **174 of 450 (38.7%)** on 12 September — in the province that reported the largest share of new confirmed cases on 11 September | **Down, strong** |
| **The laboratory denominator is itself missing** | **No North Kivu sample/positivity figures at all for 7–12 September**, and none for Ituri on **11–12 September**, in any repo file — the positivity signal covers four of six anchor-week days and one of the two epicentre provinces | Down (uncertainty, not level) |
| **Pay strikes are removing surveillance functions** | Screening checkpoints on the **Iga-Barrière–Nizi axis** left unstaffed from the start of the week (Actualite.cd 11 Sep); **response vehicle and ambulance drivers struck for four days** in the week before 13 September; **North Kivu CREC actors unpaid >3 months and demotivated** (INSP, 12 Sep); Haut-Uélé providers unpaid >2 months with a total stockout of RCCE materials (9–11 Sep); the whole response in **Damas health zone suspended from 13 September** (Radio Okapi and Congo Quotidien 14 Sep — one day after the anchor) | Down |
| **Newly affected provinces are structurally weak** | Bas-Uélé: impassable roads, **weak transmission of reports from the health zones**, demotivated CREC actors, a **23-day closure of the Rubi Lisanga reference health centre**, and a patient who **escaped from isolation on 12 September** (1 of 2 exits); Haut-Uélé: persistent refusal of enumeration at Tely, "the sick are shut in under the tents" rumour at Isiro | Down |
| **Case origin still collapsed (stale)** | Al Jazeera (2 Sep) citing CDC: **up to 80% of new cases outside known contacts**; AP (21 Aug): **16% of expected contacts** ever identified and **<10% of cases from known contacts** against a 90–95% control benchmark; US CDC "uncontrolled expansion". **Not re-measured since 2 September** | Down, strong but stale |
| **Count-harmonisation** | The affected-zone denominator changed from **151 to 167** (62 of 167 = 37.1%), so zone-coverage series are not comparable across weeks | Down (documentation) |
| **Analysis-base defects persist** | Suspected-case counter frozen at 270 since 4 August, suspected-death counter at **91 since 11 July**, suspects-under-investigation at 13,393 since 4 August; Ituri treatment-centre deaths "to be allocated" by health zone 366 (5 Sep) → **387 (7 Sep) → 408 (8 Sep)**, **+11.5% in three days** against +3.5% in cumulative Ituri deaths | Down (documentation) |
| **Territory outside the system** | **AFC/M23 movement restrictions** on travel to and from Ebola-affected government-controlled areas (WHO 23 Aug, operational implications still being assessed); **South Kivu's Kavimvira, Kalundu Port SNCC and Baraka points of entry still have no isolation facility** (11 and 12 Sep) | Down |
| **Displacement / mobility, structural** | Mobility mirror unchanged since 2026-07-27; IDP matrices stop 2025-12-22; **Kilo (7.35% of Flowminder D+31 destinations) dropped in canonicalisation**; 7 Uganda-bound PoEs carry 4,357 daily / 30,500 weekly passengers | Down (not separately priced) |

**Chosen distribution — DRC cases `reporting_rate`:** median **0.330**, 50% CI **[0.275, 0.395]**,
90% CI **[0.210, 0.500]** → factor median **3.03×**, 90% **2.00×–4.76×**.
Construction: the median sits **at the 3× consensus point** on which the WHO Secretariat's upper
bound, Africa CDC's 2 September restatement and the upper end of Africa CDC's 21 August band all
converge. It moves **down by 0.005** from last week's 0.335 because the field signals net slightly
negative: Ituri's positivity kept falling and the PoE network was fully restored, but **alert
verification fell 90.1% → 81.7%** (64.9% on one day), a **seventh province opened and transmits
nothing**, its index case crossed two borders undetected, **ring opening fell 39.9% → 33.6%**, only
**49.9%** of investigated suspects were isolated, **North Kivu notified 38.7–53.6%** of its expected
community alerts, and the **marginal case-fatality rose back to 48.4%** — undoing last week's single
cleanest "up" signal. That is not enough to leave the benchmark consensus, but it removes the small
upward shading applied last week.
The 50% interval **[0.275, 0.395]** spans the WHO band's interior and the Africa CDC band's upper
half; the lower tail carries the WHO 4× bound together with the <10%-of-cases-from-known-contacts /
16%-of-expected-contacts / Sud-Ubangi-blackout / US-CDC-"uncontrolled-expansion" reading, and the
upper tail the "more than double" reading of the July WHO statement combined with the falling
positivity and the official passed-peak assessment. 90% width in rate space **0.290**, essentially
unchanged from 0.295, because the level is still pinned independently from two institutions.
**Implied true cumulative cases:** 7,200 / 0.330 = **≈21,820** (50%: 18,230–26,180;
90%: 14,400–34,290).

---

## 5. DRC — deaths

| Signal | Arithmetic / value | Direction, magnitude |
|---|---|---|
| **Ituri post-mortem swab coverage of death alerts rose sharply** | Swabbed/alerted: 67/92 (7 Sep), 51/75 (8), 65/96 (9), 54/95 (10), 56/82 (11), 63/92 (12) ⇒ **356 / 532 = 66.92%** (532 × 0.6692 = 356.0), against **58.58%** last week — a rise of **8.3 pp**. Alerts fell 96.2 → **88.7/day** while swabs rose 56.3 → **59.3/day**; safe burials 429/532 = **80.64%** | **Up, strong**, and this is the mechanism that maps most directly to community capture |
| **North Kivu's death channel stayed near-complete** | 51/51 (7 Sep, 100%), 42/42 (8, 100%), 40/40 (9, 100%), 51/54 (10), 44/48 (11), 59/61 (12) ⇒ **287 / 296 = 96.96%** (296 × 0.9696 = 287.0) over all six days, with the **9 failures all at Kalunguta and Vuhovi** | Up, locally, with a small logistics-driven slippage |
| **Combined swab coverage of alerted deaths** | Ituri 356/532 plus North Kivu 287/296 ⇒ **643 / 828 = 77.66%** (828 × 0.7766 = 643.0), against **72.00%** last week — ratio 77.66/72.00 = **1.0786** | Up; an upper-bound-style indicator, since deaths never alerted are invisible to it |
| **The binding constraint shifted from refusal to logistics** | Last week: **108 bodies refused in six days**. This week INSP attributes the unswabbed bodies mainly to **lack of teams and of inputs** — 14 unswabbed at Fataki and Mandima on 10 September, 9 swab failures at Fataki and Mandima on 12 September, 8 North Kivu bodies unswabbed at Kalunguta and Vuhovi for lack of transport on 7 September — alongside persisting resistance at Bunia, Nizi, Nia-Nia, Aru, Nyankunde, Mambasa, Rwampara, Bambu and Komanda | Ambiguous in kind, **up in level**: coverage rose despite the shift |
| **Community-death share fell for the favourable reason** | INSP daily community/total confirmed deaths, 7–12 Sep: 31/41, 19/43, 29/39, 31/49, 32/39, 28/38 ⇒ **170 / 249 = 68.27%** (249 × 0.6827 = 169.99), against **76.00%** last week. Decomposed: community deaths **28.5 → 28.3/day (flat)**; deaths inside treatment centres **9.0 → 13.2/day (+47%)**. The share fell because **more deaths are being captured inside care**, not because fewer are occurring outside — the reverse of last week's reading, and consistent with the rise in swab coverage and with Ituri's 131 admissions on 12 September | **Up, moderate** |
| **North Kivu beds are worse over-saturated than a week ago** | Actualite.cd (12 Sep), relaying the countervailing indicators to the "under control" claim: **North Kivu treatment centres at 141.4% occupancy**, against 115.0% on 5 September and 128.2% on 30 August. Ituri by contrast is at **46.9%** (476/1,015) on 12 September | **Down, strong**: fatal cases that cannot be admitted die where capture is partial, in the fastest-growing province |
| **Abscondments and refusals continue** | A **confirmed patient absconded and was still at home in Tshopo** on 10 September; a patient **escaped from isolation in Bas-Uélé** on 12 September; last measured isolation refusals **19/day in Ituri on 6 September** (WHO), 17–21/day over 30 Aug – 4 Sep; a Munzambaye household refused decontamination on 9 and 10 September | Down |
| **Uncounted community deaths at a newly visible locality** | Radio Okapi and Congo Quotidien (14 Sep): **several deaths occur in the community each day in Bule health zone (Djugu, Ituri)**, with teams struggling to secure bodies, take samples and organise safe burials, and **response staff accused and attacked**; no count given | Down, local and unquantified |
| **Probable deaths excluded from confirmed counts** | The national cumulative *suspected deaths* series has been **frozen at 91 since 11 July**; INSP's standing footnote since 25 May: "deaths among confirmed cases are underestimated because diagnostic confirmation is late"; **Sud Ubangi's first case died on 5 September and the province transmits no data** | Down |
| **Allocation backlog growing faster than deaths** | Ituri treatment-centre deaths unallocated by health zone: 366 (5 Sep) → **387 (7 Sep) → 408 (8 Sep)**, **+11.5% in three days** while cumulative Ituri deaths rose 2,398 → 2,481 = **+3.5%** | Down at any instant (documentation) |
| **CFR structure (§3)** | r_D / r_C ≈ **1.36** (1.08–1.83); WHO's own IHR EC assessment treats deaths as the **more reliably ascertained** stream | Deaths better ascertained than cases, moderately |
| **Bottom-up funnel, recalibrated to the observed 68.27% community share** | Let s = true share of deaths occurring outside designated treatment/transit centres, c = capture there, 0.95 inside. r_D = s·c + 0.95(1−s), and the *observed* confirmed share outside, s·c / r_D, must equal **0.6827** ⇒ 0.3173 s·c = 0.6827 × 0.95 (1−s) = 0.648565(1−s) ⇒ **s·c = 2.04402 (1−s)**. Last week's chosen point (r_D = 0.435, observed share 0.7600) implies s·c = 0.33060 and 0.95(1−s) = 0.10440 ⇒ **s = 0.89011, c = 0.37141**. **(a) Holding c = 0.37141:** s(0.37141 + 2.04402) = 2.04402 ⇒ s = **0.84624**; r_D = 0.37141 × 0.84624 + 0.95 × 0.15376 = 0.31430 + 0.14607 = **0.4604** (check: 0.31430/0.46037 = 0.6827 ✓). **(b) Holding s = 0.89011:** c = 2.04402 × 0.10989/0.89011 = **0.25235**, giving r_D = 0.25235 × 0.89011 + 0.95 × 0.10989 = **0.3290** — it requires community capture to have *fallen* by a third in one week, flatly contradicted by the 8.3 pp rise in Ituri swab coverage and North Kivu's 97.0%; **rejected**. **(c) c rising with the measured combined swab coverage (× 1.0786 ⇒ c = 0.40060):** s = 2.04402/2.44462 = **0.83613**; r_D = 0.40060 × 0.83613 + 0.95 × 0.16387 = 0.33495 + 0.15568 = **0.4906** | Identifies r_D only up to one assumption. The empirically supported readings are (a) and (c), bracketing **0.460–0.491**, midpoint **0.476** |

**Chosen distribution — DRC deaths `reporting_rate`:** median **0.450**, 50% CI **[0.380, 0.535]**,
90% CI **[0.290, 0.670]** → factor median **2.22×**, 90% **1.49×–3.45×**.
Two independent constructions bracket the choice: the CFR link gives 1.36 × 0.330 = **0.4488**, and
the funnel gives **0.460 (c constant) to 0.491 (c rising with measured swab coverage)**. The chosen
median takes the **CFR link**, sitting just *below* the funnel's lower admissible reading rather
than at the funnel midpoint (0.476), because four measured facts argue the funnel's optimistic
geometry is not fully earned: **North Kivu's treatment centres at 141.4% occupancy** violate the
"0.95 capture inside" assumption exactly where the epidemic is growing fastest; the **Ituri
allocation backlog grew 11.5% in three days**; the **suspected-death counter is still frozen at 91
since 11 July**; and **Sud Ubangi — whose first case died — transmits nothing**, while Bule reports
uncounted daily community deaths. It implies r_D / r_C = 0.450 / 0.330 = **1.3636**, matching the
1.36 central and comfortably inside the 1.08–1.83 reference range and below every zone- and
cohort-derived value (1.52–1.71).
Moved **up** from last week's 0.435 for three traceable reasons: (i) the new **pooled meta-analytic
BDBV CFR benchmark 32.8% (25.8–40.2)** pulls φ_t from 0.43 to 0.40 and hence r_D/r_C from 1.30 to
1.36; (ii) **Ituri's post-mortem swab coverage of death alerts rose 58.6% → 66.9%** and the combined
Ituri+North Kivu coverage 72.0% → 77.7%; and (iii) the **community-death share fell 76.0% → 68.3%
for the favourable reason** — facility deaths rose 47% per day while community deaths stayed flat.
Against that, the case rate fell 0.335 → 0.330 (which alone would carry deaths to
0.435 × 0.330/0.335 = 0.4285) and North Kivu's bed over-saturation worsened to 141.4%. The 90%
interval widens slightly to **0.380** (from 0.375) because the funnel's admissible readings and the
CFR link now disagree by 0.04 in the same direction, and it stays wider than the case interval
because the level benchmark is a *case*-size statement and the death rate is reached only through
the CFR link and the (unidentified) funnel.
**Implied true cumulative deaths:** 3,475 / 0.450 = **≈7,720** (50%: 6,495–9,145;
90%: 5,190–11,980).

**Joint coherence check.** Implied true crude CFR at the anchor = 7,722 / 21,818 = **35.39%**;
un-censoring with the same factor used for the reported series (0.48264 / 0.548 = 0.88073) gives an
eventual true CFR of 35.39% / 0.88073 = **40.19%** — inside the labelled 25–51% band and sitting
almost exactly on the **upper bound of the pooled meta-analysis 95% CI (40.2%)**, which is where the
no-epicentre-vaccination / no-licensed-therapeutic / 68%-of-deaths-outside-care setting requires it
to be. At the 50% bounds: (r_C 0.275, r_D 0.380) → 34.93% crude ≈ 39.66% eventual;
(0.395, 0.535) → 35.63% ≈ 40.46%. At the joint extremes: (0.210, 0.290) → 34.95% ≈ 39.68%;
(0.500, 0.670) → 36.02% ≈ 40.90%. Every combination stays inside the 25–51% band and straddles the
pooled 32.8% point's upper CI, so the two metric distributions are mutually consistent as well as
individually defensible.

---

## 6. Uganda — cases

| Signal | Arithmetic / value | Direction |
|---|---|---|
| **Known probable case excluded from the confirmed count** | WHO report 17 (data as of 6 September): **21 cases = 20 confirmed + 1 probable**. Confirmed-only reporting therefore captures at most 20 / 21 = **0.952** of cases already known to WHO | Down, small and *measured* |
| Test positivity | 20 / 3,525 = **0.56738% → 0.567%**. Compare DRC Ituri **14.15%** in the anchor week ⇒ ratio 14.15 / 0.56738 = **24.9 : 1** | Up, strong: testing volume far exceeds true burden ⇒ few symptomatic cases missed |
| Alert verification | **594 of 604** alerts verified = **98.34%** (DRC anchor week: 81.74%) | Up, strong |
| Contact-listing depth | **831 contacts / 20 confirmed = 41.55 per case**; 821 completed 21 days; 0 active; WHO (19 July): all 836 identified contacts completed 21 days, during which **6** secondary cases were detected. DRC's comparable figure at the anchor is **3.724** ⇒ ratio 0.0896 | Up, strong: the chain was reconstructed, not inferred |
| Outcome completeness | 2 deaths + 18 recoveries = **20 of 20** outcomes resolved ⇒ no censoring, no "lost" patients (DRC: 27.8% of cases carry no recorded outcome) | Up |
| **A live alert cascade still running with no new confirmation** | International Medical Corps SitRep #13 (10 September, data to 8 September), `flexible_summary.json`: through a partner across **Bundibugyo, Kampala and Ntoroko**, 369 people trained in community-based surveillance, **2,665 screened at points of entry and 1,022 at bus stations**, **daily monitoring of 1,399 contacts**, **254 alerts from village health teams, 94 alerts meeting the Ebola case definition and 31 samples collected** — and no new confirmed case | **Up, new and strong**: bounds any hidden chain to a small, mild one |
| **Outbreak closed by three institutions** | Last confirmed case **2026-06-21**; MoH declared it over **28 July**; **WHO declared the end of the outbreak on 25 August**; the IHR EC commended Uganda for rapid control on 28 August; **WHO report 17 (6 September) lists status "ended"** with no new case or death in the last seven days. At the forecast_date **86 days** have passed with no reclassification, no new probable and no re-importation anywhere in the repo; Uganda is additionally running a **21-day supervised quarantine for pupils arriving from DR Congo** | Up |
| Observed CFR vs benchmark, mechanistically explained | 2 / 20 = **10.0%** (WHO with probables 3 / 21 = 14.3%), far *below* the pooled 32.8% (25.8–40.2) and the 25–51% band. Naively φ_r/φ_t = 0.10 / 0.40 = 0.25 would imply deaths reported ~4× worse than cases. Kaseya (7 August) attributes the DRC–Uganda gap to operational quality and states that **all Ugandan patients received remdesivir**; 15 of 20 cases were imported and detected at screening or contact follow-up | Deliberately down-weighted: the low CFR reflects case mix and treatment, not missing deaths. The residual mechanism it points at is the WHO probable death, carried into the **deaths** row |
| Residual importation leakage | 15 of 20 cases imported from a ~3×-undercounted DRC epidemic; **7** official PoEs carrying **4,357 mean daily / 30,500 mean weekly** passengers into Uganda; border closed from 27 May pushing movement to informal routes; documented defiance of the border-market closure at Mpondwe-Lhubiriha | Down, moderate: mild imported infections recovering at home in border districts would not appear |
| Declaration-basis and last-case-date discrepancies | ECDC dates the last case 21 June while the WHO IHR EC report of 28 August says "no new cases since 16 July" (the discharge date) | Widens the lower tail slightly, not the median |
| Data staleness | The MoH dashboard is unchanged in substance since 2026-07-21 and its metadata now reads "**Updated 49 days ago**"; WHO report 17 restates the totals as *historical* | Neutral on level, but a reason not to tighten much further |

**Chosen distribution — Uganda cases `reporting_rate`:** median **0.890**, 50% CI **[0.828, 0.945]**,
90% CI **[0.700, 0.974]** → factor median **1.12×**, 90% **1.03×–1.43×**.
Construction: true = 20 confirmed + 1 probable (≈85% likely a true case) + M unpresenting
mild/imported infections, with M median ≈ 1.6 and a 95th percentile ≈ 7.7;
20 / 0.890 = 22.47 ≈ 20 + 0.85 + 1.62, and 20 / 0.700 = 28.57 ≈ 20 + 0.85 + 7.72.
Nudged up by 0.005 from 0.885 and the tails tightened marginally (0.690 → 0.700, 0.972 → 0.974,
0.820 → 0.828, 0.942 → 0.945): the authoritative anchor advanced from 23 August to **6 September**
(WHO report 17 listing the status as "ended"), **86** rather than 79 days have elapsed, and the IMC
cascade shows **94 case-definition alerts and 31 samples processed in the border districts to
8 September with no new confirmation**.
**Not set to 1.0**: WHO's own count already exceeds the confirmed count by one case, so perfect
ascertainment is excluded by the data.
**Implied true cases:** 20 / 0.890 = **≈22.5** (50%: 21.2–24.2; 90%: 20.5–28.6).

---

## 7. Uganda — deaths

| Signal | Arithmetic / value | Direction |
|---|---|---|
| **Known probable death excluded from the confirmed count** | WHO report 17 (data as of 6 September): **3 deaths = 2 confirmed + 1 probable**, CFR 14.3% — stable across every WHO report from 30 May to 6 September. Africa CDC and the MoH dashboard report 2 (CFR 10.0%). Per the authority rule, WHO's classification governs ⇒ confirmed-only deaths capture **2 / 3 = 0.667** of the deaths *already known to WHO* | Down, large and **directly measured** — the dominant driver |
| Facility-based fatal cases | Both confirmed deaths occurred in care (the first died 15 May at a Kampala facility and was confirmed post-mortem); **no community-death stream was ever reported in Uganda**, against DRC's **68.27%** this week | Up: no evidence of an unobserved fatal channel |
| Surveillance sensitivity for an unexplained VHF death | 594 / 604 alerts verified (98.3%); 5,465 travellers screened; four operational laboratories including mobile labs at Bwera (Kasese) and Arua City with <24 h turnaround; 3,525 persons tested for 20 cases; and the IMC partner cascade still processing **94 case-definition alerts and 31 samples** in the border districts to 8 September | Up: an unexplained VHF death in a border district would very likely alert |
| Low observed CFR | 10.0% confirmed-only (14.3% with probables) vs the pooled 32.8% (25.8–40.2); attributed in-repo to case mix and to **remdesivir for all patients** (Kaseya, 7 August), not to missing deaths | Read as "one fatal case sits in the probable bucket", which is precisely the measured 2/3 shortfall. Allowed to widen the lower tail rather than move the median |
| Closure | **WHO report 17 (6 September) lists the outbreak as ended** and adds no death; WHO declared it over on 25 August; 86 days elapsed at the forecast_date | Up: the count is final on the reported side |

**Chosen distribution — Uganda deaths `reporting_rate`:** median **0.667** (= 2/3, from the WHO
confirmed+probable count), 50% CI **[0.588, 0.812]**, 90% CI **[0.440, 0.957]** → factor median
**1.50×**, 90% **1.04×–2.27×**. The upper tail (0.957) covers the ~10% chance that the probable death
is ultimately a non-case; the lower tail (0.440, true ≈ 4.5 deaths) covers an additional undetected
fatal importation in a border district, made less likely by the 86 elapsed days, WHO's 25 August
end-of-outbreak declaration, report 17's "ended" status and the still-running IMC alert cascade, but
not excluded. Tails tightened marginally from [0.430, 0.952] for that reason; the median is
unchanged because the underlying 2-of-3 measurement is unchanged.
**Implied true deaths:** 2 / 0.667 = **≈3.0** (50%: 2.46–3.40; 90%: 2.09–4.55).
**Implied Uganda true CFR** ≈ 3.0 / 22.5 = **13.3%**, still below the pooled 25.8–40.2% band —
justified by the case mix (early-detected importations, referral-hospital care, remdesivir for all
patients, no community transmission) rather than by missing deaths.

---

## 8. Why the countries and the metrics differ

* **DRC ≫ Uganda in both metrics** (3.03× vs 1.12× for cases; 2.22× vs 1.50× for deaths):
  DRC test positivity **14.15% in Ituri** against Uganda's **0.567%** (≈25 : 1); **3.724** contacts
  listed per case in DRC against **41.55** in Uganda, and **16%** of *expected* contacts ever
  identified in DRC against 836/836 fully followed in Uganda; **up to 80%** of DRC cases arising
  outside known contacts against a fully reconstructed Ugandan chain; **68.3%** of DRC confirmed
  deaths occurring outside designated treatment centres, with Ituri swabbing **66.9%** of its death
  alerts and 143 of 426 rings (33.6%) opened, against both Ugandan deaths occurring in care;
  alert verification **81.7%** in DRC against **98.3%** in Uganda; **49.9%** of investigated
  suspects isolated; North Kivu treatment centres at **141.4%** occupancy and notifying **38.7–53.6%**
  of expected community alerts; a **seventh province transmitting no data at all**, whose index case
  crossed two international borders undetected; three concurrent pay strikes removing screening,
  ambulance and community-engagement functions — with no Ugandan analogue.
* **DRC: deaths better ascertained than cases** (r_D 0.450 > r_C 0.330, ratio 1.36). Deaths are
  visible events actively swabbed post-mortem (North Kivu **97.0%** of alerted deaths, Ituri 66.9%,
  combined **77.7%**) and about a third of them now occur inside treatment centres where capture is
  near-complete (facility deaths up 47% per day); mild and moderate survivors never present (1,671
  recoveries against 3,398 deaths among 7,022 reported cases at 10 September, with 1,953 cases
  carrying no recorded outcome). Quantified by the elevated apparent CFR: **48.26% crude / 54.79%
  censoring-adjusted** against **28.14%** in the frontline-worker cohort, **31.65%** in Bunia,
  **28.3%** in the best-ascertained zone of the heterogeneity preprint, and the labelled **32.8%
  (25.8–40.2)** pooled and **25–51%** historical benchmarks ⇒ r_D/r_C ≈ 1.36 central. Independently
  endorsed institutionally: **WHO's IHR EC assessment uses mortality rather than cases as its growth
  indicator precisely because of "higher relative ascertainment of fatal outcomes"**. The gap is
  *wider* than last week (1.30 → 1.36) because the new pooled CFR benchmark lowers the expected true
  CFR, and because the community death-capture channel improved while case-finding signals split.
* **Uganda: deaths *worse* ascertained than cases** (r_D 0.667 < r_C 0.890) — the reverse ordering,
  for a different, mechanical reason: WHO's count contains one probable death that the confirmed
  count omits (1 of 3 deaths = 33%) but only one probable case out of 21 (4.8%), while Uganda's
  living-case ascertainment is demonstrably near-complete (0.567% positivity, 98.3% alert
  verification, all 20 outcomes resolved, 41.55 contacts listed per case, all contacts closed out,
  and an alert cascade still running to 8 September). Small denominators make one reclassification
  worth a third of the death count.

---

## 9. Implied corrected totals (context only — the CSV reports rates and factors)

| Country | Metric | Reported at anchor | Implied true (median) | 50% interval | 90% interval |
|---|---|---|---|---|---|
| DRC (2026-09-12) | cases | 7,200 | ≈21,820 | 18,230 – 26,180 | 14,400 – 34,290 |
| DRC (2026-09-12) | deaths | 3,475 | ≈7,720 | 6,495 – 9,145 | 5,190 – 11,980 |
| Uganda (2026-09-06) | cases | 20 | ≈22.5 | 21.2 – 24.2 | 20.5 – 28.6 |
| Uganda (2026-09-06) | deaths | 2 | ≈3.0 | 2.46 – 3.40 | 2.09 – 4.55 |

Implied DRC true crude CFR 35.4% (eventual ≈40.2%) — inside the labelled 25–51% band and on the
upper bound of the pooled 25.8–40.2% CI.

**Change vs the 2026-09-08 prior** (0.335 / 0.435 for DRC cases / deaths; 0.885 / 0.667 for Uganda):
DRC cases 0.335 → **0.330** (level benchmarks unchanged at the 3× consensus; the small downward
shading reflects a net-negative field week — alert verification 90.1% → 81.7%, a seventh province
transmitting nothing whose index case crossed two borders undetected, ring opening 39.9% → 33.6%,
only 49.9% of investigated suspects isolated, North Kivu notifying 38.7–53.6% of expected community
alerts, and the marginal case-fatality back up to 48.4% — against Ituri positivity 17.3% → 14.2%,
restored 100% PoE functionality, follow-up held at 87.4% and contacts per case 3.62 → 3.72);
DRC deaths 0.435 → **0.450** (the new pooled meta-analytic BDBV CFR benchmark **32.8% (25.8–40.2)**
lowers φ_t 0.43 → 0.40 and lifts r_D/r_C 1.30 → 1.36; Ituri swab coverage of death alerts
58.6% → 66.9% and combined coverage 72.0% → 77.7%; the community-death share fell 76.0% → 68.3%
because facility deaths rose 47%/day while community deaths stayed flat — partly offset by North
Kivu's beds at 141.4% and the Ituri allocation backlog at 408); Uganda cases 0.885 → **0.890** and
deaths **0.667** unchanged, both with marginally tightened tails and the anchor advanced to
**2026-09-06** on WHO weekly report 17.

---

## 10. Main uncertainties

1. **The applied benchmarks.** (a) *WHO Secretariat 3–4× true epidemic size* — IHR Emergency
   Committee meeting report of 28 August 2026 (meeting 18 August; assessment period 17 May –
   12 August), `flexible_summary.json`, `confidence: high`. Most authoritative statement in the repo
   but **no method detail beyond "triangulation across multiple methods and data sources"**, no
   interval, and its data cut is now **31 days before the anchor**, over which reported cases rose
   from roughly 4,660 (12 Aug) to 7,200 (+55%). (b) *Africa CDC 3× / 30–40% detected* — AP wire,
   2 September and 21 August, both `confidence: med`, single quoted figures with no denominator or
   method, and **not updated this week**. (c) *Pooled BDBV CFR 32.8% (95% CI 25.8–40.2)* — Sigfrid
   et al., *EClinicalMedicine*, 3 September 2026, `confidence: high`, 29 studies / 1,593 cases; it
   is a Rapid Research Needs Appraisal, 96.6% of its studies are observational and it pools
   historical outbreaks of very different size and care context. (d) *Scoping-review band 25–51%* —
   Boatemaa et al., *BMC Infect Dis*, 9 July 2026, corroborated by US CDC MMWR 25–50%. These four
   are the dominant sources of systematic error; (a) sets the case level and the new (c) is what
   moved the death level this round.
2. **The two CFR benchmarks conflict and neither has authority precedence.** 0.43 (last week) lies
   outside the pooled 95% CI; 0.328 (the pooled point) lies below every zone- and cohort-derived
   reference. φ_t = 0.40 is a judgement between them. At φ_t = 0.328 the DRC death reporting rate
   would be ≈0.55; at φ_t = 0.51 it would be ≈0.355.
3. **Whether "true size of the epidemic" in the WHO statement means cases or cases-and-deaths.** It
   is read here as **cases**; if it also covered deaths, the DRC death reporting rate would sit near
   0.25–0.33 rather than 0.450, and r_D/r_C would collapse to ~1. The same report's separate remark
   that fatal outcomes have "higher relative ascertainment" argues for the cases-only reading.
4. **The case-origin measure has not been re-measured since 2 September.** "Up to 80% of new cases
   outside known contacts" is the single most control-relevant number and it is now 10 days stale at
   the anchor; the follow-up-of-listed-contacts measure (87.4%) points the other way and the two
   have never been reconciled by any source in the repo.
5. **The laboratory denominator is partly missing this week.** No North Kivu sample or positivity
   figures at all for 7–12 September, and none for Ituri on 11–12 September. The positivity
   improvement (17.3% → 14.2%) therefore rests on four of six days in one of the two epicentre
   provinces.
6. **Backfill vs permanent loss — the largest conceptual risk.** This estimate targets the
   *never-captured* fraction, but the observable gap at any instant mixes it with late reporting,
   and the level anchors are themselves instantaneous reported-vs-true statements.
7. **φ_r (censoring adjustment).** The 10-day death-lag choice is coarse; φ_r anywhere in
   [0.526, 0.575] is defensible, which moves r_D/r_C between ~1.32 and ~1.44 at φ_t = 0.40 and hence
   DRC deaths' median reporting rate between ~0.435 and ~0.475.
8. **Frontline-worker and best-zone CFRs as ascertainment references.** The 8 September preprint
   states explicitly that the lower health-worker mortality "likely reflects earlier recognition or
   care access rather than lower severity", so 1.71 overstates the differential; the same applies to
   Bunia at 1.52. This is why the central value (1.36) sits below both.
9. **The funnel's identifiability, and which reading to take.** The bottom-up death funnel pins r_D
   only once one of s or c is assumed: constant-c gives 0.460, c rising with measured swab coverage
   gives 0.491, and constant-s gives an implausible 0.329 and is rejected. The chosen 0.450 sits
   *below* both admissible readings, on the CFR link, because North Kivu's 141.4% bed occupancy
   directly undermines the funnel's "0.95 capture inside" assumption in the growth province.
10. **The community-death share is genuinely ambiguous, and it flipped again.** Last week the swab
    data supported the "occurring more" reading of a rising share; this week they support the
    "captured better" reading of a falling one, because facility deaths rose 47%/day while community
    deaths stayed flat. The daily series remains volatile (75.6% on 7 September, 44.2% on
    8 September, 82.1% on 11 September).
11. **North Kivu remains the largest single source of directional risk.** Its cumulative CFR is
    61.9% against Ituri's 45.6%, its treatment centres are at 141.4% occupancy, it notified only
    38.7–53.6% of its expected community alerts on 11 and 12 September, its CREC actors are unpaid
    for more than three months, it produced no laboratory data at all this week, and it reported the
    largest share of new confirmed cases on 11 September — yet it also swabs 97% of its alerted
    deaths. If its case ascertainment is materially worse than the national average implies, the DRC
    case rate belongs nearer the 0.275 lower-quartile bound.
12. **Sud Ubangi and the fluvial corridor are entirely unmeasured.** The seventh province transmits
    no alert indicator at all, its first case died before confirmation, and INSP's own key messages
    on 11 and 12 September call for preparedness to be strengthened across the Fluvial Corridor and
    other at-risk provinces. Nothing in the repo quantifies what is being missed there.
13. **Uganda's probable case and death.** Uganda's entire death estimate hinges on one
    WHO-classified probable death that Africa CDC and the MoH do not count, on a base of two. If it
    is discarded as a non-case, Uganda's death reporting rate jumps to ≈0.95; that scenario is the
    90% upper bound. The country's status is `ended` and WHO closed it on 25 August — these rows
    describe a **closed chain**, not current transmission.
14. **No serology anywhere in the repo.** Neither the asymptomatic/subclinical BDBV fraction nor any
    outbreak seroprevalence survey appears in these files, so "true cases" here means *true
    symptomatic infections meeting the case definition*, not true infections. A material
    asymptomatic fraction would push both countries' case reporting rates lower than stated.
15. **Residual series-quality defects.** The anchor-week rows of `DRC_numerical_data_daily.csv` are
    clean and independently corroborated by the INSP N°115–N°121 narratives, by two summation checks
    and by WHO report 17's exact agreement on 6 September — but the metadata's 12 September fallback
    carries a bogus recoveries value of 7 (correctly dropped from the CSV), the suspected-case,
    suspected-death and suspects-under-investigation columns remain frozen at 4 August, 11 July and
    4 August, and the affected-zone denominator was **harmonised from 151 to 167** this week, so no
    probable/suspected pool can be tracked and zone-coverage series are not comparable across weeks.
16. **The "peak passed / under control" claim is an official self-assessment.** Recorded in
    `effectiveness_summary.json` as `direction: mixed`, `confidence: med`, relayed by several
    outlets that attach their own caveats and that carry the countervailing indicators in the same
    reports. It is not used to move the level; if it is correct, both reporting rates will drift
    upward in later rounds as the denominator stops outrunning the response.
17. **Mobility layers are structural, not observational.** The mirror is unchanged since 2026-07-27:
    IDP matrices stop at 2025-12-22, the March Flowminder "inflow" file is byte-identical to the
    outflow file, and **Kilo (7.35% of D+31 destinations) was dropped in canonicalisation**. They
    support the *where* of under-observation and the scale of the Uganda-bound flow (4,357 daily /
    30,500 weekly passengers over 7 PoEs) but cannot quantify a reporting rate. The open-source
    nowcast records (Nyman, 8 September; the biosecurity feed) are described in the repo but carry
    **no numerical output for this outbreak**, so they could not be used as an independent check.
18. **Vaccination still has not reached the epicentre at the anchor.** 2,007 people vaccinated with
    Ervebo by 6 September, of whom **only 20 in Ituri (Gombe)**; Bunia frontline vaccination was
    *planned to start on 15 September*, after the anchor; Bas-Uélé's programme was suspended by an
    ERVEBO stockout from 5 to at least 12 September; and SAGE found the evidence insufficient for
    programmatic use. The true-CFR benchmark used here is still the no-vaccine one.
19. **Workforce stoppages are removing surveillance functions right at the anchor.** Screening
    checkpoints on the Iga-Barrière–Nizi axis unstaffed from the start of the anchor week, a
    four-day ambulance-driver stoppage in the same week, and the complete suspension of the response
    in Damas health zone from 13 September (one day after the anchor). Their effect on the anchor
    counts is partly inside and partly outside the window.

---

## 11. Self-check performed

* **Range:** `reporting_rate` ∈ (0,1] on all four (country × metric) distributions (0.210–0.974);
  `underreporting_rate` ∈ [0,1) (0.026–0.790); `underreporting_factor` ≥ 1 (1.03–4.76). ✔
* **Cross-quantity coherence**, all five quantiles per (country, metric):
  * DRC cases: 1−0.330=0.670; 1−0.395=0.605 (lo50); 1−0.275=0.725 (hi50); 1−0.500=0.500 (lo90);
    1−0.210=0.790 (hi90). 1/0.330=3.0303→3.03; 1/0.395=2.5316→2.53 (lo50); 1/0.275=3.6364→3.64
    (hi50); 1/0.500=2.0000→2.00 (lo90); 1/0.210=4.7619→4.76 (hi90). ✔
  * DRC deaths: 1−0.450=0.550; 1−0.535=0.465 (lo50); 1−0.380=0.620 (hi50); 1−0.670=0.330 (lo90);
    1−0.290=0.710 (hi90). 1/0.450=2.2222→2.22; 1/0.535=1.8692→1.87 (lo50); 1/0.380=2.6316→2.63
    (hi50); 1/0.670=1.4925→1.49 (lo90); 1/0.290=3.4483→3.45 (hi90). ✔
  * Uganda cases: 1−0.890=0.110; 1−0.945=0.055 (lo50); 1−0.828=0.172 (hi50); 1−0.974=0.026 (lo90);
    1−0.700=0.300 (hi90). 1/0.890=1.1236→1.12; 1/0.945=1.0582→1.06 (lo50); 1/0.828=1.2077→1.21
    (hi50); 1/0.974=1.0267→1.03 (lo90); 1/0.700=1.4286→1.43 (hi90). ✔
  * Uganda deaths: 1−0.667=0.333; 1−0.812=0.188 (lo50); 1−0.588=0.412 (hi50); 1−0.957=0.043 (lo90);
    1−0.440=0.560 (hi90). 1/0.667=1.4993→1.50; 1/0.812=1.2315→1.23 (lo50); 1/0.588=1.7007→1.70
    (hi50); 1/0.957=1.0449→1.04 (lo90); 1/0.440=2.2727→2.27 (hi90). ✔
    (all within 2-dp / 3-dp rounding; monotone transforms carried through so the upper tail of
    `reporting_rate` is the lower tail of the other two)
* **Ordering** `lo90 ≤ lo50 ≤ median ≤ hi50 ≤ hi90` verified row by row on all 12 rows. ✔
* **Per-country and per-metric differences justified from the data** (§8). ✔
* **6 rows per country** (3 quantities × 2 metrics), 12 rows total; header exactly
  `forecast_date,anchor_date,country,metric,quantity,median,lo50,hi50,lo90,hi90`; rates to 3 dp,
  factors to 2 dp; **no** `horizon` / `days_from_anchor` columns. ✔
* **Every figure traces to a file listed in §1.** ✔
