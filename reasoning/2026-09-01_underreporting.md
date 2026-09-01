# Current underreporting nowcast — 2026 Bundibugyo virus disease outbreak (DR Congo, Uganda)

**forecast_date:** 2026-09-01 (from run context; no clock available)
**Output:** `/home/user/Ebola-Forecast-Claude-all-data/forecasts/underreporting/2026-09-01.csv`
**Prior companion:** `reasoning/2026-08-25_underreporting.md` + `forecasts/underreporting/2026-08-25.csv`
(read and used as a prior to compare against, **not** copied; every number below re-derived from the
refreshed repo files).

This is a **present-state nowcast keyed to `anchor_date`** of the *permanent* undercount — cases and
deaths that will never enter the confirmed counts. It is **not** a late-reporting backfill estimate
and **not** a 1–4-week forecast of counts, regime or spillover. There are no horizon columns.

---

## 1. Sources actually read this run (all in-repo)

| File | Used for |
|---|---|
| `data/processed/DRC_numerical_data_daily.csv` | DRC daily cumulative confirmed cases / deaths / recoveries, suspected cases, suspects in isolation and under investigation; series now runs to a row dated **2026-08-30**. |
| `data/processed/DRC_numerical_data_daily_metadata.json` | Provenance (INRB-UMIE/BDBV2026-Data mirror of INSP sitreps); clean GitHub series `latest_date` **2026-08-28** for cases / deaths / recoveries (**5,945 / 2,862 / 1,327**); `insp_fallback` for **2026-08-30** pointing to **SitRep N°108 of 30-08-2026**; gap-fallback records for 2026-08-23, 08-27, 08-29 and 08-30 whose case / death / recovered fields are **column-scrambled** (§2); suspected-case column frozen at 2026-08-04 (270), suspected-death column frozen at 2026-07-11 (91). |
| `data/processed/uganda/numerical_data_uganda_cases.csv` | Uganda daily/cumulative confirmed cases 2026-05-15 → 2026-07-28; last new case 2026-06-21. |
| `data/processed/uganda/numerical_data_uganda_numerical_values.csv` | Uganda dashboard snapshots 2026-07-21 and **2026-07-28**: 20 confirmed, 2 deaths, 18 recoveries, 15 imported / 5 local, 831 contacts listed, 821 completed 21 days, 0 active, 604 alerts / 594 verified, 5,465 travellers screened, **3,525 persons tested**. |
| `data/processed/uganda/numerical_data_uganda_metadata.json` | `dashboard_as_of_date` **2026-07-28**, `dashboard_updated_relative` "**Updated 35 days ago**" (28 July + 35 = 1 September, consistent with this run); `latest_total_persons_tested` **3,525**. |
| `data/spread-summaries/spread_summary.json` | DRC country record (status **active**, `last_confirmed_case_date` **2026-08-30**, INSP N°101–N°108 daily narratives, WHO weekly external situation report 14 with data as of 16 August, Africa CDC briefs to No. 99); Uganda country record (status **ended**, `last_confirmed_case_date` **2026-06-21**, MoH declared over 28 July, WHO SitRep 12 with 20 confirmed + 1 probable / 2 confirmed + 1 probable); France (**ended**), Germany (medevac only); province and zone records (Ituri, North Kivu, Haut-Uélé, Tshopo, Bas-Uélé, South Kivu, Bunia). |
| `data/context-summaries/context_summary.json` | Surveillance/data-quality records to **30 August**: harmonisation and the unallocated-death backlog; contact follow-up and the alert funnel 23–30 August; laboratory throughput/positivity to 25 August; PoE/PoC functionality and reporting completeness 23–30 August; Haut-Uélé reporting record to 30 August; health-worker cohort at 16 August. |
| `data/npi-summaries/npi_summary.json` | Ituri and North Kivu death alerts / post-mortem swabs / safe burials 23–30 August; laboratory sample counts and positives 26–30 August; ring/IPC opening and household decontamination 23–30 August; bed capacity and occupancy 23–30 August; PoE volumes 23–30 August. |
| `data/pharma-summaries/pharma_summary.json` | Bed capacity and admissions/exits 25–30 August (Ituri **978 beds, 53.6% occupancy** at 30 August; **North Kivu over-saturated at 128.2%, 282 patients for 220 beds**; Tshopo 25 beds at 32.0%; Haut-Uélé 120 beds at 36.7% on 29 August); saturated CTEs Bambu, Nizi, Lolwa, Kigonze; **first Ervebo doses actually administered — 20 frontline workers at Buta (Bas-Uélé) on 26 August and 122 at HGR Makiso-Kisangani (Tshopo) on 27 August, 2,000 doses in country**. |
| `data/web_research/other_findings_summary.json` | Level benchmark **Africa CDC's Yap Boum via AP/The Canadian Press News (21 August 2026): "only 30 to 40 percent of cases have been detected"**; the older **WHO 2–4× / "more than double"** (STAT/AP 22 July, Al Jazeera 25 July); contact-tracing-coverage discrepancy (AP 21 August 16% of expected contacts, <10% of cases from known contacts; Al Jazeera 24 August "30% in June to more than 85%"; DRC Ministry of Communication 85.5% on 20 August); AFC/M23 movement controls of 20–22 August; **AP/Local 10 News (31 August): burial team attacked at Mambasa on 29 August, one injured**; **AfricaNews RDC (26 August): Interior Minister's 24 August emergency meeting, 13 major incidents since May, no arrests**. |
| `data/web_research/effectiveness_summary.json` | Contact-tracing record now updated to **31 August** (Journal de Kinshasa: national follow-up **82.4%** for 29 August; Al Jazeera 31 August: tracing "failing", many infections in unmonitored people); **share of deaths outside treatment centres** — 63% (two weeks to 30 July), 67% (week to 7 August), 74% (Ituri snapshot 6 August), AP **97%** for 17 August, RFI/PressAfrik 23 August "**>60% cumulative**"; Uganda containment record (20 confirmed, 15 imported / 5 local, 18 recoveries, remdesivir for all patients). |
| `data/web_research/acceptance_summary.json` | Treatment-centre avoidance and late presentation, updated **27 August** (DW/allAfrica: MSF's Eddy Kambale attributes continued case growth in Bunia to late care-seeking and weak community mobilisation); **persistent resistance in named Bunia neighbourhoods (Radio Okapi via Telegram, 29 August: Ndibe, Simbilyabo, part of Lembabo, plus Miala, Centrale Soleniama, Nizi, Iga-Barrière — "deaths keep occurring in homes in exactly those areas")**; GeoPoll national survey (19 August, 1,497 respondents) 88% stated acceptance of trained burial teams against observed refusals; safe-burial refusal, clandestine burials, absconding. |
| `data/web_research/flexible_summary.json` | **BDBV historical CFR benchmark 25–51%** (BMC Infect Dis scoping review) corroborated by **US CDC MMWR 25–50%**; CFR-measurement-heterogeneity preprint (zone crude CFRs **28.3–68.5%**); detection-ceiling preprint; test-positivity-as-ascertainment preprint (Ituri volume-weighted positivity 32.1% to 30 July); long-run CFR trend preprint (~50%); **ECDC CDTR week 35 (22–28 August): WHO declared the end of Uganda's outbreak on 25 August after 42 days**; WHO IHR Emergency Committee second meeting 18 August, Temporary Recommendations published 24 August; epiforecasts BVDOutbreakSize nowcast (existence only, **still no numerical output in the repo**). |
| `data/raw/bdbv2026_mobility_data/README_bdbv2026_mobility_data.md` | Mobility mirror unchanged (manifest `checked_at` **2026-07-27**) and its coverage limits: IDP matrices end **2025-12-22**; March "inflow" file byte-identical to outflow; short-trip rows not origin-specific; **Kilo dropped in canonicalisation**; 7 Uganda-bound PoEs with **4,357 mean daily / 30,500 mean weekly** passengers; Flowminder D+31 shares Lita 21.55%, Nizi 16.33%, Bambu 11.98%, Nyankunde 6.8%, Tchomia 6.55% (Kilo 7.35% dropped). |

No external or remembered numbers are used. The three imported benchmarks (historical BDBV CFR band;
WHO 2–4× true-scale multiplier; Africa CDC 30–40% detection estimate) are **labelled as such** in
§3, §4 and §10, all taken from files in this repo, and all treated as uncertain.

---

## 2. Frame: countries in / out, and the anchors

**Included:**

* **Democratic Republic of the Congo** — `status: active` in `spread_summary.json`; last confirmed
  case **2026-08-30**; now **60 of 151 health zones (39.7%) and 246 of 3,104 health areas (7.9%)
  across six provinces**. Three new health zones entered during the anchor week: **Ganga (Bas-Uélé)**
  on 24 August and **Biena** and **Manguredjipa** (both North Kivu) on 26 August; no new zone on
  27–30 August. WHO's weekly external situation report 14 (data as of 16 August, the newest WHO
  weekly in the repo) calls it the **largest Bundibugyo virus disease outbreak ever recorded and the
  second-largest Ebola outbreak on record** and states that transmission has not entered a clear
  declining phase.
* **Uganda** — a genuine cross-border transmission chain (15 imported + 5 locally acquired per the
  MoH dashboard; WHO reports 6 secondary cases detected during contact follow-up), so **not** a
  medevac-only import and therefore **in**, per the run instruction. **Caveat carried forward and
  strengthened:** `spread_summary.json` carries Uganda as `status: ended` with
  `last_confirmed_case_date` **2026-06-21**; the MoH declared the outbreak over on 28 July 2026; and
  `flexible_summary.json` now records **ECDC's Communicable Disease Threats Report for week 35
  (22–28 August 2026) stating that on 25 August WHO declared the end of the outbreak** after 42 days
  without a confirmed case. At the forecast_date it is **72 days** since the last confirmed case
  (21 June → 1 September: 9 + 31 + 31 + 1). Uganda therefore has **no ongoing transmission**; the
  estimate below is the **final cumulative undercount of a closed chain**, retained because the run
  context names Uganda as a currently affected country. The Uganda rows must not be read as a
  statement about current transmission.

**Excluded, and why (single imported / medevac cases, no secondary transmission):**

* **France** — one imported case (ALIMA intensive-care physician confirmed 24 June); `status: ended`,
  discharged 4 July, all five flight contacts cleared, no secondary transmission.
* **Germany** — one US humanitarian worker infected in Bunia and **medically evacuated** to Frankfurt
  University Hospital; `first_case_date` and `last_confirmed_case_date` are both `null` and the
  record notes Germany does not appear in WHO's country summary table. No secondary case.
* **South Africa** — no laboratory-confirmed cases (NICD, 29 June); preparedness only.
* **Israel** — a **suspected** imported case in isolation (Al Jazeera, 11 August) with no reported
  outcome in any repo file. An unresolved alert, not a case.

**Anchor dates (as-of date of the latest reliable reported counts, per country):**

* **DRC — `anchor_date` = 2026-08-30**: **6,100** cumulative confirmed cases, **2,950** confirmed
  deaths (case fatality 48.4% as stated by INSP), from **INSP situation report N°108 for the
  reporting day of 30 August 2026** (59 new confirmed cases — Ituri 44, North Kivu 8, Haut-Uélé 6,
  Bas-Uélé 1 — and 39 confirmed deaths, of which 19 community deaths confirmed by post-mortem swab
  and 20 inside treatment centres), narrated in `spread_summary.json` with the same sitrep URL
  recorded in the `insp_fallback` block of `DRC_numerical_data_daily_metadata.json`.
  *Series-quality reconciliation.* The numeric CSV is again column-scrambled at the tail. The
  **2026-08-30** row carries **39** in the *cases* column and **6,100** in the *recovered* column;
  39 is exactly the day's death count (19 + 20) and 6,100 is the cumulative case count. The
  **2026-08-29** row carries 2,911 in *cases* (the day's cumulative deaths) and 1,366 in *recovered*;
  the **2026-08-27** row carries 2,824 in *cases*; the **2026-08-23** row carries 2,680 in *cases*.
  The INSP narrative resolves all four: 23 Aug = **5,584 / 2,680**; 27 Aug = **5,863 / 2,824**;
  29 Aug = **6,041 / 2,911**; 30 Aug = **6,100 / 2,950**. Two independent arithmetic checks confirm
  the reconciliation: the eight daily new-case counts of 23–30 August (70 + 72 + 57 + 81 + 69 + 82 +
  96 + 59) sum to **586** and 5,514 + 586 = **6,100**; the eight daily death counts (38 + 35 + 29 +
  42 + 38 + 38 + 49 + 39) sum to **308** and 2,642 + 308 = **2,950**. The clean GitHub series
  (metadata `latest_date` 2026-08-28: **5,945 / 2,862 / 1,327**) matches the N°106 narrative for
  28 August exactly, which validates the chain. Two residual defects are noted and not used: the CSV
  gives **2,755** deaths for 25 August where the INSP narrative gives **2,744** (and 2,744 + 42 =
  2,786 reconciles with 26 August, 2,755 does not); and no cumulative recoveries value is extractable
  for 30 August, so the resolved-outcome CFR below is computed on the **matched 29 August** pair.
  The earlier **2026-08-06** row (5 / 53 / 3 / 4 / 2) remains a parse artefact and is excluded.
* **Uganda — `anchor_date` = 2026-08-02**: **20** confirmed cases and **2** confirmed deaths, from
  **WHO's weekly external situation report 12, data as of 2 August 2026** — still the latest
  *authoritative* as-of date for Ugandan counts in the repo (WHO reports 13 and 14 carry no Uganda
  row; Africa CDC briefs through **No. 83, 8 August**, restate 20 / 2 / 18 unchanged as historical
  continental totals; the MoH dashboard is as-of 28 July with the identical 20 / 2 / 18). The same
  WHO report adds **1 probable case and 1 probable death** (21 cases, 3 deaths, CFR 14.3%). The two
  anchors are kept per-country.

**Reconciliation where in-repo sources disagree (rule: WHO / national MoH over aggregators):**

* **DRC counts.** INSP (national institute) is used throughout because it alone reaches the anchor
  date; where WHO and Africa CDC overlap they agree exactly (WHO report 14 and Africa CDC brief
  No. 91 both give 5,021 / 2,378 for 16 August, identical to INSP N°094). Africa CDC's own briefs of
  25–28 August carry **inconsistent report numbers (No. 99, No. 104, No. 101, No. 102)** citing DRC
  sitreps No. 103, 104, 104 and 106, so `context_summary.json` warns their provenance "cannot be
  traced reliably" — a further reason to use INSP directly.
* **Community-death share.** AP via The Canadian Press News (21 August) claims **97%** of the deaths
  of 17 August were outside treatment centres; INSP N°095 for the same day records 29 community and
  13 treatment-centre deaths (69.0%). Per the authority rule INSP governs; the AP figure is flagged
  and not used. RFI/PressAfrik (23 August) gives a cumulative ">60% outside", consistent with INSP.
* **Contact-tracing coverage.** Four unreconciled measures, treated as distinct signals and never
  averaged: (a) share of *expected* contacts ever identified (AP **16%** at 21 August; EconomieMatin
  ~13,000 of ~130,000 ≈ 10% at 3 August); (b) share of *listed* contacts seen (INSP 80.9–87.3% across
  23–30 August; Journal de Kinshasa **82.4%** for 29 August; Al Jazeera 24 August ">85%, up from 30%
  in June"); (c) *depth* of listing (Kaseya: ~10 contacts per patient in DRC vs >40 in Uganda);
  (d) share of new cases arising **outside** monitored contacts (AP 21 August: **less than 10% of
  cases come from known contacts** against a 90–95% control benchmark; Al Jazeera 31 August restates
  the failure qualitatively without a number).
* **Health-worker cohort.** WHO's consolidated data as of **16 August**: **155 confirmed infections,
  45 deaths**; Africa CDC's continental indicator for the same day gives 158 cases. WHO is used; the
  3-case divergence is treated as uncertainty. **No newer cohort figure exists in the repo.**
* **Uganda's last-case date.** ECDC CDTR week 35 says "no new cases since 21 June"; the WHO IHR
  Emergency Committee report of 28 August says "no new cases detected since 16 July" (the discharge
  date). `spread_summary.json` uses 21 June, which is the confirmation date and is used here.

---

## 3. DRC — shared CFR structure (input to both metrics)

**Observed at the anchor (2026-08-30):**

1. **Crude CFR:** 2,950 / 6,100. 6,100 × 0.4836 = 2,949.96; 2,950 − 2,949.96 = 0.04;
   0.04 / 6,100 = 0.0000066 ⇒ **0.483607 → 48.36%** (INSP's stated figure: 48.4%).
2. **Resolved-outcome CFR (matched pair, 29 August):** deaths 2,911, recoveries 1,366 ⇒ resolved
   4,277. 4,277 × 0.68 = 2,908.36; 2,911 − 2,908.36 = 2.64; 2.64 / 4,277 = 0.000617 ⇒
   2,911 / 4,277 = **0.680617 → 68.06%**. Resolution completeness 4,277 / 6,041 = **70.80%**
   (6,041 × 0.708 = 4,277.0), up from 69.68% at the previous anchor; cases with no recorded outcome
   6,041 − 4,277 = **1,764 (29.20%)**.
3. **Trajectory of the crude CFR:** 47.91% (22 Aug) → 48.0 (24) → 48.0 (25) → 48.1 (26) → 48.2 (27)
   → 48.1 (28) → 48.2 (29) → **48.36% (30 Aug)**. Rise of 48.36 − 47.91 = **0.45 pp over 8 days =
   0.056 pp/day**, against **0.13 pp/day** in each of the two preceding weeks — the slope has more
   than halved. WHO attributes the underlying rise to delayed detection, late presentation and the
   high community-death share, **not** to increased severity.
4. **Deaths added per case added since the previous anchor:** cases 5,514 → 6,100 = **+586**;
   deaths 2,642 → 2,950 = **+308**; 586 × 0.5256 = 308.0 ⇒ 308 / 586 = **52.56%**, against
   317 / 569 = **55.71%** for 16–22 August and 365 / 651 = **56.07%** for 8–15 August. The marginal
   fatality ratio is **falling for the first time in three weeks** — the clearest single sign that
   the "detection ceiling" is easing.
5. **Provincial and zone CFRs at the anchor (INSP health-zone / provincial tables, 30 August):**
   Ituri **5,016 / 2,274 = 45.33%** (5,016 × 0.4533 = 2,273.75); North Kivu **836 / 566 = 67.70%**
   (836 × 0.677 = 565.97); best-ascertained zone **Bunia 1,397 / 437 = 31.28%** (1,397 × 0.3128 =
   436.98), essentially unchanged from 31.43% at the previous anchor. Ituri + North Kivu = 5,852 of
   6,100 = 95.9% of the national caseload. INSP and the CFR-heterogeneity preprint both read such
   gaps as the mark of very late detection, not of differing severity.

**Censoring-adjusted CFR among *reported* cases (φ_r).** Deaths resolve faster than recoveries, so
48.36% is biased low and 68.06% biased high. With a ~10-day lag from confirmation to death
registration (cases on 20 August = 5,375, clean GitHub series):

* 10-day lag: 2,950 / 5,375 → 5,375 × 0.5488 = 2,949.8 ⇒ **0.54884**.
* 7-day lag: cases(23 Aug) = 5,584 → 5,584 × 0.5283 = 2,950.0 ⇒ **0.52830**.
* 12-day lag: cases(18 Aug) = 5,208 → 5,208 × 0.5664 = 2,949.8 ⇒ **0.56644**.
* 14-day lag: cases(16 Aug) = 5,021 → 5,021 × 0.5875 = 2,949.8 ⇒ **0.58753**.

→ **φ_r ≈ 0.549**, bracketed by [0.484, 0.681] and, on defensible lag choices, **[0.528, 0.588]**.
(Down from 0.566 last week and 0.574 the week before, tracking the fall in the marginal CFR.)

**Expected/true CFR (φ_t) — four references, all in-repo:**

* **(Labelled external benchmark)** Historical BDBV case-fatality range **25%–51%**, from the
  PRISMA-ScR scoping review of 4,379 records / 100 studies (Boatemaa, Osei & Forkuo, *BMC Infect
  Dis*, 9 July 2026) in `flexible_summary.json` (`confidence: high`), **independently corroborated in
  the same record by US CDC MMWR (11 June 2026) citing 25%–50% for the 2007 and 2012 BDBV
  outbreaks**. Treated as uncertain and as an outbreak-average band. Vaccination has now *begun* but
  is negligible at the anchor — `pharma_summary.json` records only **20 frontline workers vaccinated
  at Buta on 26 August and 122 at HGR Makiso-Kisangani on 27 August** out of 2,000 doses in country,
  i.e. **142 people ≈ 2.3% of the confirmed caseload and none of them patients** — so the no-vaccine
  reading still applies. With ~61% of confirmed deaths still occurring outside treatment centres and
  PARTNERS/EBO-PEP enrolment at roughly 1–2% of confirmed cases, the **upper half** of the band is
  the relevant region: φ_t ≈ **0.43** central, 0.35–0.51.
* **Best-ascertained in-repo subgroup — frontline health personnel:** WHO (16 August) **155 cases,
  45 deaths**; crude 45 / 155 = **0.29032** (155 × 0.29032 = 45.00). No newer cohort figure exists;
  the last resolved-outcome split remains INSP's Ituri register at 5 August (141 cases: 71 recovered,
  24 hospitalised, 43 dead ⇒ resolved 43 / 114 = **0.37719**).
* **Best-ascertained geography:** **Bunia**, 437 / 1,397 = **0.31281** at the anchor.
* **Zone floor from the CFR-heterogeneity preprint** (30 July, data through 20 July): crude ratios
  **28.3%–68.5%** across the 14 zones with ≥20 cases, with greater clinical-facility availability
  associated with lower reported fatality (OR 0.67, 0.48–0.96) and greater distance to hospital with
  higher reported fatality (1.46, 1.06–2.00); the authors conclude these ratios **index surveillance
  heterogeneity and ascertainment rather than biological severity**. The 28.3% floor is the
  best-ascertainment reference.

**Ratio of death- to case-reporting rates, r_D / r_C = φ_r / φ_t** (the censoring factor cancels,
because it applies to the reported and the true series alike):

| Reference for φ_t | Arithmetic | r_D / r_C |
|---|---|---|
| Benchmark band, upper limit 0.51 | 0.549 / 0.51 | **1.08** |
| Benchmark band, central 0.43 | 0.549 / 0.43 | **1.28** |
| Best-ascertained zone (Bunia), crude-to-crude | 0.48361 / 0.31281 | **1.55** |
| Benchmark band, lower region 0.35 | 0.549 / 0.35 | **1.57** |
| Frontline-worker cohort, crude-to-crude | 0.48361 / 0.29032 | **1.67** |
| Zone floor 0.283 (heterogeneity preprint), crude-to-crude | 0.48361 / 0.28300 | **1.71** |
| Frontline-worker cohort, resolved-to-resolved | 0.68062 / 0.37719 | **1.80** |

→ **r_D / r_C ≈ 1.33 central, 1.08–1.80 range** (down from 1.37 last week, entirely because φ_r fell
0.566 → 0.549; the same relative placement above the benchmark-central value is kept:
1.28 × (1.37 / 1.32) = 1.33). Direction: **deaths are ascertained better than cases** — the classic
Ebola signature of an elevated apparent CFR driven by missing mild and moderate survivors (1,366
recoveries against 2,911 deaths among 6,041 reported cases at 29 August, with 1,764 cases carrying no
recorded outcome). The frontline and best-zone references are deliberately held *above* the chosen
central value: health workers get earlier, better care and are younger, and low-CFR zones have better
access, so part of their lower CFR is real prognosis rather than completeness.

---

## 4. DRC — cases

**Level anchors (labelled external benchmarks, both in-repo; neither refreshed this week).**

1. **Africa CDC, 21 August 2026.** `other_findings_summary.json`: AP copy carried by The Canadian
   Press News quotes **Africa CDC's Yap Boum saying only 30 to 40 per cent of cases have been
   detected**, which the wire says would mean the outbreak "could be three times the currently known
   size". Reporting_rate **0.30–0.40**, midpoint **0.35**, factor ~2.5×–3.3×. Still the most specific
   quantification in the repo, but it is now **9 days before the anchor**, over which reported cases
   have risen 6,100 / 5,514 = **+10.6%**.
2. **WHO, 22–25 July 2026.** STAT News/AP report **WHO estimating the true scale at two to four times
   official figures**; Al Jazeera reports the Director-General warning actual cases could be "more
   than double". Factor 2–4 → reporting_rate **0.25–0.50**. `confidence: med`, unresolved between the
   two renderings, and now nearly six weeks old.

The two overlap on **0.30–0.40** and jointly define the interval: the Africa CDC band sets the
centre, the WHO band widens the 50% region, and the signals below set the tails and the small
week-on-week move.

**Signals pointing up (better ascertainment) — this week's dominant movement:**

| Signal | Arithmetic at the anchor week (23–30 August) | Direction, magnitude |
|---|---|---|
| **Ituri test positivity fell again on comparable throughput** | Days with both numerator and denominator: 34/231 (25 Aug), 52/152 (26), 43/292 (27), 66/358 (28), 61/342 (29), 44/311 (30) ⇒ **300 / 1,686 = 17.79%** (1,686 × 0.178 = 300.1), against **305 / 1,461 = 20.87%** for 16–22 August and 27.6% for 12–15 August. Throughput 1,686/6 = **281/day** against 1,461/5 = 292/day. North Kivu **101 / 1,089 = 9.27%** | **Up, strong and now a three-week trend**: 27.6% → 20.9% → 17.8% at roughly constant volume means steadily more tests per case found |
| **Alerts per confirmed case rose sharply** | Alerts 23–30 Aug: 1,539 + 1,800 + 2,371 + 2,026 + 2,033 + 2,025 + 1,830 + 1,628 = **15,252** against **586** confirmations ⇒ **26.0 alerts per confirmed case**, against 10,873 / 569 = **19.1** for 16–22 August | Up, strong: the net is being cast much wider per case found |
| **Validated share of alerts fell while investigation reached 100%** | Validated 277 + 311 + 390 + 431 + 400 + 395 + 320 + 258 = **2,782 of 15,252 = 18.24%**, against 2,279 / 10,873 = **20.96%** the previous week; **every day of the week investigated 100% of validated suspects** except 23 August (275/277 = 99.3%); 1,455 transferred to a transit or treatment centre (52.3% of validated) | Up: lower yield per alert with complete investigation is the signature of a widening, not a saturating, funnel |
| **Ring/IPC opening around confirmed cases more than doubled** | Ituri: 18/79 (23 Aug), 23/59 (24), 21/101 (25), 31/50 (26), 27/52 (27), 29/33 (28), 33/45 (29), 18/41 (30) ⇒ **200 / 460 = 43.48%** (460 × 0.4348 = 200.0), against **99 / 512 = 19.34%** for 16–22 August | Up, strong: still not universal, but the response now reaches around two of five confirmed cases |
| **Household decontamination coverage high** | Ituri: 165/173 (95.3%) on 25 Aug, 65/68 (95.6%) on 26, 123/141 (87.2%) on 27, 122/182 (67.0%) on 28, 117/144 (81.3%) on 29, 94/120 (78.3%) on 30 | Up: the field footprint around identified cases is real |
| **Marginal case-fatality fell for the first time in three weeks** | 308 / 586 = **52.56%** against 55.71% and 56.07% in the two preceding weeks; crude-CFR slope halved from 0.13 to **0.056 pp/day** | Up: the detection-ceiling signature is easing |
| **Contact base grew while follow-up held** | Contacts to follow 22,015 → 24,106 → 21,959 → 26,850 → **28,372 (27 Aug)** → 25,015 → 22,463 → 24,330; seen 163,921 of 195,110 = **84.01%** for the week, essentially flat on 84% the previous week | Up on volume, flat on quality |
| **Isolation capacity not binding in the epicentre** | Ituri **978 beds at 53.6% occupancy (524 patients)** on 30 August with 75 admissions; 117 admissions and 119 exits on 29 August | Up: no admission barrier in Ituri |
| **Geographic expansion stalled** | Three new zones early in the week (Ganga 24 Aug, Biena and Manguredjipa 26 Aug) and then **no new health zone on 27, 28, 29 or 30 August**, the count static at 60 of 151 | Mildly up |

**Signals pointing down (worse ascertainment):**

| Signal | Arithmetic / value at or near the anchor | Direction, magnitude |
|---|---|---|
| **Case origin still collapsed** | AP/The Canadian Press (21 August): **less than 10% of cases are coming from known contacts** against a 90–95% control benchmark — still the latest quantification. Al Jazeera (**31 August**) restates that "many infections are occurring among people who were not being monitored" without a number | Down, strong: the channel that finds cases *before* they present still contributes almost nothing |
| **Contact-identification denominator** | INSP's listed base at the anchor **24,330** against EconomieMatin's ~130,000 expected ⇒ **18.7%**; AP's own measure **16%** at 21 August | Strongly down in level (used for the low tail) |
| **Contact-list depth** | 24,330 / 6,100 = **3.99 contacts per confirmed case** against Uganda's 831 / 20 = **41.55**, a ratio of **0.096** (was 4.30 and 0.104 last week). Caveat: the numerator is a stock of *active* contacts | Down: ~90% of the exposure network is still never enumerated |
| **Surveillance blackouts inside the reporting system** | **Six** Ituri health zones did not transmit contact-follow-up data on 23 August and **eleven** on 24 August; **Haut-Uélé transmitted no surveillance data at all on 25 August** (marked "not available" on every alert indicator, no follow-up rate computable); alerts were recorded in only **five of the six** affected provinces on 25, 26, 29 and 30 August; Haut-Uélé follow-up 75.2 → 64.3 → n/a → 61.0 → 84.0 → 78.6 → 57.4 → **68.5%**; Bas-Uélé 53.8 → 56.8 → 48.2 → 56.2 → 60.4 → 60.9 → 62.6 → **63.3%** | Down: the denominator itself is missing in patches |
| **Point-of-entry network partly blind, yield negligible** | National PoE report completeness 81.8% (23 Aug), 80.1% (24), 81.9% (25), 83.2% (26), 89.5% (27), 84.8% (28), 80.8% (29), **83.7% (30)**, with Bas-Uélé as low as 22.2% and Haut-Uélé 36%; **only 1 of Ituri's 11 strategic crossings (9.09%) functioned without interruption on every single day of the week**; five to six Haut-Uélé points of control shut by a strike of unremunerated providers all week. On 30 August **254,483 people passed the monitored crossings, 98.2% screened, 10 alerts** ⇒ one alert per ~25,400 travellers | Down: mass screening is not a case-finding channel |
| **Violence against responders escalated again** | **29 August: an Ebola response team was attacked on the outskirts of Mambasa while answering a call to secure a body — young men with machetes stormed the funeral site, the team fled, one member injured** (AP/Local 10 News, 31 August); 24 August: a burial-team member killed in a road accident in Bambu and two others assaulted at Rwampara (Makabo); the road to the Bundji cemetery (Beni) impassable and the Avakubi point of control non-functional for security all week; the Interior Minister convened the six affected governors on **24 August**, AfricaNews RDC counting **13 major incidents since May with no arrest or conviction** | Down: sub-areas become effectively unsurveyed |
| **Care-avoidance and concealment, restated for the epicentre** | **DW/allAfrica (27 August): MSF's Eddy Kambale attributes continued case growth in Bunia to people seeking care late and to weak community mobilisation.** Radio Okapi (29 August) names Ndibe, Simbilyabo and part of Lembabo in Bunia plus Miala, Centrale Soleniama, Nizi and Iga-Barrière as areas where residents still deny the disease and **"deaths keep occurring in homes in exactly those areas"**. GeoPoll's national survey (19 August) shows 88% stated acceptance of trained burial teams against the observed refusals — the gap is itself the signal | Down: the detection pathway for mild and moderate cases stays contracted |
| **North Kivu treatment capacity over-saturated** | CTE/CT occupancy **103.9% (26 Aug) → 105.5% (27) → 107.3% (28) → 128.2% (30 Aug: 282 patients for 220 beds)**; Ituri's CTEs at Bambu, Nizi, Lolwa and the Kigonze transit centre saturated | Down for North Kivu: suspected cases cannot all be admitted |
| **Extension-province under-testing** | Haut-Uélé positivity 27.8% (25 Aug), 100% (27, 11 of 11), 17.4% (28), 22.6% (29), **35.2% (30)** on 11–31 samples/day; Bas-Uélé 1–3 samples/day; Tshopo 2–8/day. Very high positivity on tiny denominators is the classic under-testing signature | Down for the ~4% of the caseload outside Ituri and North Kivu |
| **Analysis-base and allocation completeness deteriorating** | Ituri treatment-centre deaths "**to be allocated**" by health zone: 206 (20 Aug) → **280 (25 Aug)** → **314 (29 Aug)** → **329 (30 Aug)**; the national **suspected-death counter frozen at 91 since 11 July** and the suspected-case counter frozen at 270 since 4 August; Africa CDC's briefs of 25–28 August carry inconsistent report numbers and untraceable sitrep provenance | Down (documentation), and a caution on zone-level inference |
| **Territory outside the reporting system** | AFC/M23 tightened movement controls on 20–22 August after two Lubero travellers tested positive **in a village under its control**, running a "rebel-established response team" — territory outside INSP's system entirely, having declared itself Ebola-free in late June | Down (not separately priced) |
| **Displacement / mobility** | Ituri ~7 M people with ~13% displaced; Flowminder D+31 destination shares Lita 21.55%, Nizi 16.33%, Bambu 11.98%, Nyankunde 6.8%, Tchomia 6.55%, with **Kilo (7.35%) dropped in canonicalisation**; IDP matrices stop **2025-12-22** | Down (structural, not directly quantifiable) |

**Chosen distribution — DRC cases `reporting_rate`:** median **0.365**, 50% CI **[0.300, 0.450]**,
90% CI **[0.225, 0.570]** → factor median **2.74×**, 90% **1.75×–4.44×**.
Construction: the median sits marginally above the midpoint of the Africa CDC band (0.30–0.40 → 0.35)
and inside the older WHO 2–4× band (0.25–0.50). The 50% interval brackets the Africa CDC band
generously; the lower tail carries the <10%-of-cases-from-known-contacts / 16%-of-expected-contacts /
M23-zone / Mambasa-attack reading and the upper tail the "positivity is falling for the third week
running, alerts per case up 36%, rings more than doubled" reading. The median moves **up** by 0.010
from last week's 0.355 for five traceable, measured reasons — Ituri positivity 20.87% → **17.79%** at
comparable throughput, alerts per confirmed case 19.1 → **26.0**, ring opening 19.3% → **43.5%**,
investigation of validated suspects at **100%** on seven of eight days, and the marginal
case-fatality ratio falling 55.7% → **52.6%** with the crude-CFR slope halving to 0.056 pp/day.
Against those, the level benchmark has not been refreshed, the case-origin measure is unchanged at
<10%, three new health zones were added, six then eleven Ituri zones stopped transmitting contact
data, Haut-Uélé went dark on 25 August, North Kivu's beds are over-saturated and a response team was
driven off a body at Mambasa on 29 August. The interval width in rate space is held at **0.345**
(identical to last week) because no new level quantification arrived to justify tightening.
**Implied true cumulative cases:** 6,100 / 0.365 = **≈16,710** (50%: 13,560–20,330;
90%: 10,700–27,110).

---

## 5. DRC — deaths

| Signal | Arithmetic / value | Direction, magnitude |
|---|---|---|
| **Direct in-repo audit of missed deaths** (INSP/AfroWHO, Mongbwalu, 1 Apr–14 May) | Retrospective review of 256 hospital records found **57 hospital deaths**; a meeting with five health-area nurses surfaced **45 further community deaths never notified** → 45 / 102 = **44.1% unnotified**, reporting rate 57 / 102 = **0.559** at that time | The single most direct measurement, but from the pre-scale-up phase; anchors the upper-mid region |
| **Ituri post-mortem swab coverage of death alerts rose sharply** | Days with both numbers: 62/83 (23 Aug), 71/86 (25), 65/87 (26), 66/98 (27), 48/83 (30) ⇒ **312 / 437 = 71.40%** (437 × 0.714 = 312.0), against **281 / 445 = 63.15%** for 16–22 August — a gain of **+8.3 pp**. On 30 August nine bodies could not be swabbed because of community resistance | **Up**, and this is the mechanism that maps most directly to community capture |
| **North Kivu's death channel stayed essentially complete** | 36/36 (23 Aug), 44/44 (24), 36/37 (25), 37/37 of the day's alerts (26), 52/52 (27) ⇒ **168 / 169 = 99.41%** on the four fully specified days; 56 bodies swabbed and 53 safe burials on 30 August | Up, locally |
| **Combined swab coverage of alerted deaths** | Ituri 312/437 plus North Kivu 168/169 ⇒ **480 / 606 = 79.21%** (606 × 0.792 = 479.95) of *alerted* deaths swabbed across the two provinces holding 95.9% of the caseload | Up; an upper-bound-style indicator, since deaths never alerted are invisible to it |
| **Community-death share rose** | INSP daily community/total confirmed deaths, 23–30 August: 16/38, 18/35, 11/29, 35/42, 23/38, 24/38, 41/49, 19/39 ⇒ **187 / 308 = 60.71%** (308 × 0.6071 = 187.0), against **185 / 317 = 58.36%** for 16–22 August. Decomposed: community deaths **26.4/day → 23.4/day (−11.6%)**; deaths inside treatment centres **18.9/day → 15.1/day (−19.8%)**; total deaths 45.3 → 38.5/day (−15.0%) against daily confirmations 81.3 → 73.3/day (−9.9%) | **Ambiguous but readable this week.** Both streams fell; the *facility* stream fell faster, so the observed community share rose. Coupled with the 8.3 pp rise in Ituri swab coverage, the natural reading is that community deaths are being **captured better**, not occurring more |
| **Bas-Uélé and Haut-Uélé remain the holes** | Bas-Uélé contact follow-up 48.2–63.3% all week and PoE reporting completeness as low as 22.2%; Haut-Uélé transmitted **no surveillance data at all on 25 August**, PoE completeness collapsed to **36% (4 of 11 reports) on 30 August**, and its live suspected case validated at the Magambe point of control **refused transfer** on 29 August. At the crossings, of three bodies intercepted on 25 August only one (33.3%) was swabbed, and the single body intercepted on 26 August at Magambe was **released by the security before it could be swabbed (0%)** | Down, locally severe |
| **Post-mortem swab / burial refusal — a standing INSP challenge** | Stated impact: "delayed confirmation and **under-estimation of cases**". Refusals of sampling (Nia-Nia) and of swab (Alimasi) persisted 24–26 August; resistance to safe burials logged at Bambu, Nyankunde, Mangala, Aru, Bunia, Tchomia (23 Aug), Elake/Lolwa (28 Aug) and Bambu, Fataki, Mandima (30 Aug); a team **chased with machetes at Mambasa on 29 August** while securing a body; in North Kivu resistance at Katwa, Butembo, Kalunguta and Beni with the Bundji cemetery road impassable | Down: refused or unswabbed deaths become probable-or-discarded, never confirmed |
| **Probable deaths excluded from confirmed counts** | **56** potential probable cases under validation on 17 June across ten health zones; South Kivu carries 2 probable cases; the national cumulative *suspected deaths* series has been frozen at **91 since 11 July** | Down: a standing pool of true deaths outside the confirmed count whose counter has stopped moving |
| **Allocation backlog growing faster than the caseload** | Ituri treatment-centre deaths unallocated by health zone: 206 (20 Aug) → 280 (25) → 314 (29) → **329 (30 Aug)**, i.e. +59.7% while cumulative deaths rose 2,557 → 2,950 (+15.4%). INSP footnote since 25 May: "deaths among confirmed cases are underestimated because diagnostic confirmation is late" | Down at any instant, and a caution against pushing r_D much above r_C |
| **North Kivu bed over-saturation** | 128.2% occupancy (282 patients for 220 beds) on 30 August, after 103.9–107.3% on 26–28 August | Down: fatal cases that cannot be admitted die in the community, where capture is partial |
| **CFR structure (§3)** | r_D / r_C ≈ **1.33** (1.08–1.80) | Deaths better ascertained than cases, moderately |
| **Bottom-up funnel, recalibrated to the observed 60.71% community share** | Let s = true share of deaths occurring outside designated treatment/transit centres, c = capture there, 0.95 inside. r_D = s·c + 0.95(1−s), and the *observed* confirmed share outside, s·c / r_D, must equal **0.6071** ⇒ s·c (1 − 0.6071) = 0.6071 × 0.95 (1−s) ⇒ s·c × 0.3929 = 0.576745 (1−s) ⇒ **s·c = 1.46792 (1−s)**. Last week's chosen point (r_D = 0.485, observed share 0.5836) implies s·c = 0.283046 and 0.95(1−s) = 0.201954 ⇒ **s = 0.787, c = 0.359**. **(a) Holding c = 0.359 fixed:** 0.359s = 1.46792(1−s) ⇒ 1.82692 s = 1.46792 ⇒ s = **0.8035**; r_D = 0.359 × 0.8035 + 0.95 × 0.1965 = 0.28845 + 0.18669 = **0.475**. **(b) Holding s = 0.787 fixed:** s·c = 1.46792 × 0.213 = 0.31267 ⇒ c = **0.397** (capture *rises* from 0.359); r_D = 0.31267 + 0.95 × 0.213 = **0.515** | Identifies r_D only up to one assumption. **Reading (b) has the direct empirical support this week** — Ituri swab coverage rose 63.1% → 71.4% and North Kivu held 99.4%, i.e. community capture measurably improved, which is exactly what (b) posits. Midpoint (0.475 + 0.515)/2 = **0.495**, tilted toward (b) but not all the way, because North Kivu's over-saturation plausibly raised true s as well |
| **Unquantified local claims** | AP (21 August) asserting **97%** of 17 August's deaths were outside treatment centres, against INSP's 69% for the same day; ~100 deaths outside care structures in one week in Mambasa; Kigonze camp ~45 deaths since May with only 20 confirmed as Ebola; Radio Okapi (29 August) "deaths keep occurring in homes" in named Bunia neighbourhoods | Down; informed the lower tail only |

**Chosen distribution — DRC deaths `reporting_rate`:** median **0.495**, 50% CI **[0.415, 0.590]**,
90% CI **[0.315, 0.730]** → factor median **2.02×**, 90% **1.37×–3.17×**.
Two independent constructions bracket the choice tightly: the CFR link gives 1.33 × 0.365 =
**0.4855**, and the funnel gives **0.475 (constant-c) to 0.515 (constant-s)** with a midpoint of
**0.495**. The chosen median takes the funnel midpoint, which sits 0.010 above the CFR link and
implies r_D / r_C = 0.495 / 0.365 = **1.356** — above the 1.33 central but comfortably inside the
1.08–1.80 reference range and below every zone- and cohort-derived value. Cross-checked against the
Mongbwalu audit (0.559, early phase) on the high side and the refusal / Bas-Uélé / frozen-probable /
allocation-backlog signals on the low side. Nudged **up** from last week's 0.485 because Ituri's
post-mortem swab coverage of death alerts rose **63.1% → 71.4%**, North Kivu swabbed **99.4%** of its
alerted deaths, and the two together swabbed **79.2%** of alerted deaths across 95.9% of the
caseload. Against this, the unallocated Ituri treatment-centre death backlog grew 206 → **329**,
North Kivu's beds went to **128.2%** occupancy, and bodies were released unswabbed at the crossings
on 25 and 26 August. The interval is only marginally narrowed (width 0.415 vs 0.420) because the
funnel is still not identified without s.
**Implied true cumulative deaths:** 2,950 / 0.495 = **≈5,960** (50%: 5,000–7,110;
90%: 4,040–9,365).

**Joint coherence check.** Implied true crude CFR at the anchor = 5,960 / 16,712 = **35.66%**;
un-censoring with the same factor used for the reported series (0.48361 / 0.54884 = 0.88116) gives an
eventual true CFR of 35.66% / 0.88116 = **40.5%** — inside the labelled 25–51% BDBV band and in its
upper half, as the negligible-vaccination / no-licensed-therapeutic / late-presentation setting
requires. At the joint extremes: (r_C 0.225, r_D 0.315) → 9,365 / 27,111 = 34.54% crude ≈ 39.2%
eventual; (r_C 0.570, r_D 0.730) → 4,041 / 10,702 = 37.76% crude ≈ 42.9% eventual. At the 50% bounds:
(0.300, 0.415) → 34.96% ≈ 39.7%; (0.450, 0.590) → 36.88% ≈ 41.9%. Every combination stays inside the
benchmark band, so the two metric distributions are mutually consistent as well as individually
defensible.

---

## 6. Uganda — cases

| Signal | Arithmetic / value | Direction |
|---|---|---|
| **Known probable case excluded from the confirmed count** | WHO SitRep 12 (data as of 2 August): **21 cases = 20 confirmed + 1 probable**. Confirmed-only reporting therefore captures at most 20 / 21 = **0.952** of cases already known to WHO | Down, small and *measured* |
| Test positivity | 20 / 3,525 = **0.56738% → 0.567%**. Compare DRC Ituri **17.79%** at the anchor week ⇒ ratio 17.79 / 0.56738 = **31 : 1**, or **33 : 1** against WHO's national 18.8% for 16 August | Up, strong: testing volume far exceeds true burden ⇒ few symptomatic cases missed |
| Alert verification | **594 of 604** alerts verified = **98.34%** | Up, strong |
| Contact-listing depth | **831 contacts / 20 confirmed = 41.55 per case**; 821 completed 21 days; 0 active; WHO (19 July): all **836** identified contacts completed 21 days, during which **6** secondary cases were detected. Kaseya (7 August) independently endorses ">40 per patient in Uganda" against ~10 in DRC. DRC's comparable figure at the anchor is **3.99** | Up, strong: the chain was reconstructed, not inferred |
| Outcome completeness | 2 deaths + 18 recoveries = **20 of 20** outcomes resolved ⇒ no censoring, no "lost" patients | Up |
| **Outbreak closed, and now closed by WHO too** | Last confirmed case **2026-06-21**; MoH declared over **28 July**; WHO's 2 August report records the full 42 days elapsed; WHO report 14 (16 August) records 31 consecutive days with no case; **ECDC's CDTR for week 35 (22–28 August) records that WHO itself declared the end of the outbreak on 25 August 2026**; the WHO IHR Emergency Committee report of **28 August** commends Uganda for rapid control. At the forecast_date **72 days** have passed with no reclassification, no new probable and no re-importation | Up: bounds any hidden chain to a small, mild one; one more independent institutional confirmation than last week |
| Observed CFR vs benchmark, mechanistically explained | 2 / 20 = **10.0%** (WHO with probables 3 / 21 = 14.3%), far *below* the 25–51% BDBV band. Naively φ_r/φ_t = 0.10 / 0.43 = 0.23 would imply deaths reported ~4× worse than cases. Kaseya (7 August) attributes the DRC–Uganda gap to operational quality and states that **all Ugandan patients received remdesivir**; 15 of 20 cases were imported and detected at screening or contact follow-up | Deliberately down-weighted: the low CFR reflects case mix and treatment, not missing deaths. The residual mechanism it points at is the WHO probable death, carried into the **deaths** row |
| Residual importation leakage | 15 of 20 cases imported from a ~2.7×-undercounted DRC epidemic; **7** official PoEs carrying **4,357 mean daily / 30,500 mean weekly** passengers into Uganda; border closed from 27 May pushing movement to informal routes; documented defiance of the border-market closure at Mpondwe-Lhubiriha; WHO (16 August) still names Uganda among the countries at particularly high importation risk | Down, moderate: mild imported infections recovering at home in border districts would not appear |
| Declaration-basis and last-case-date discrepancies | Xinhua says the ministry justified an early declaration; ECDC dates the last case 21 June while the WHO IHR EC report of 28 August says "no new cases since 16 July" (the discharge date) | Widens the lower tail slightly, not the median |
| Data staleness | The MoH dashboard is unchanged in substance since 2026-07-21 and its metadata now reads "**Updated 35 days ago**"; WHO reports 13 and 14 carry no Uganda row; Africa CDC last restated the totals in brief No. 83 (8 August) | Neutral on level, but a reason not to tighten much further |

**Chosen distribution — Uganda cases `reporting_rate`:** median **0.880**, 50% CI **[0.815, 0.940]**,
90% CI **[0.680, 0.970]** → factor median **1.14×**, 90% **1.03×–1.47×**.
Construction: true = 20 confirmed + 1 probable (≈85% likely a true case) + M unpresenting
mild/imported infections, with M median ≈ 1.9 and a 95th percentile ≈ 9.4; 20 / 0.880 = 22.73 ≈
20 + 0.85 + 1.88. Nudged up by 0.005 from 0.875 and the tails tightened marginally
(0.665 → 0.680, 0.968 → 0.970): **72 days** have now passed since the last confirmed case, **WHO
itself declared the outbreak over on 25 August** (ECDC CDTR week 35) and the IHR Emergency Committee
commended the control on 28 August, so a third independent institution has now closed the chain.
**Not set to 1.0**: WHO's own count already exceeds the confirmed count by one case, so perfect
ascertainment is excluded by the data.
**Implied true cases:** 20 / 0.880 = **≈22.7** (50%: 21.3–24.5; 90%: 20.6–29.4).

---

## 7. Uganda — deaths

| Signal | Arithmetic / value | Direction |
|---|---|---|
| **Known probable death excluded from the confirmed count** | WHO SitRep 12 (data as of 2 August): **3 deaths = 2 confirmed + 1 probable**, CFR 14.3% — stable across every WHO report from 30 May to 2 August. Africa CDC and the MoH dashboard report 2 (CFR 10.0%). Per the authority rule, WHO's classification governs ⇒ confirmed-only deaths capture **2 / 3 = 0.667** of the deaths *already known to WHO* | Down, large and **directly measured** — the dominant driver |
| Facility-based fatal cases | Both confirmed deaths occurred in care (the first died 15 May at a Kampala facility and was confirmed post-mortem); **no community-death stream was ever reported in Uganda**, in contrast to DRC's 60.7% this week | Up: no evidence of an unobserved fatal channel |
| Surveillance sensitivity for an unexplained VHF death | 594 / 604 alerts verified (98.3%); 5,465 travellers screened; four operational laboratories including mobile labs at Bwera (Kasese) and Arua City with <24 h turnaround; 3,525 persons tested for 20 cases | Up: an unexplained VHF death in a border district would very likely alert |
| Low observed CFR | 10.0% confirmed-only (14.3% with probables) vs the labelled 25–51% band; attributed in-repo to case mix and to **remdesivir for all patients** (Kaseya, 7 August), not to missing deaths | Read as "one fatal case sits in the probable bucket", which is precisely the measured 2/3 shortfall. Allowed to widen the lower tail rather than move the median |
| Closure | Cumulative figures retained unchanged in Africa CDC briefs 74–83 (30 July → 8 August) as historical totals; WHO's 2 August report adds no death; **WHO declared the outbreak over on 25 August** (ECDC CDTR week 35); 72 days elapsed at the forecast_date | Up: the count is final on the reported side |

**Chosen distribution — Uganda deaths `reporting_rate`:** median **0.667** (= 2/3, from the WHO
confirmed+probable count), 50% CI **[0.580, 0.805]**, 90% CI **[0.420, 0.950]** → factor median
**1.50×**, 90% **1.05×–2.38×**. The upper tail (0.950) covers the ~10% chance that the probable death
is ultimately a non-case; the lower tail (0.420, true ≈4.8 deaths) covers an additional undetected
fatal importation in a border district, made less likely by the 72 elapsed days and WHO's own
25 August end-of-outbreak declaration, but not excluded. Tails tightened marginally from
[0.410, 0.948] for that reason; the median is unchanged because the underlying 2-of-3 measurement is
unchanged.
**Implied true deaths:** 2 / 0.667 = **≈3.0** (50%: 2.48–3.45; 90%: 2.11–4.76).
**Implied Uganda true CFR** ≈ 3.0 / 22.7 = **13.2%**, still below the BDBV band — justified by the
case mix (early-detected importations, referral-hospital care, remdesivir for all patients, no
community transmission) rather than by missing deaths.

---

## 8. Why the countries and the metrics differ

* **DRC ≫ Uganda in both metrics** (2.74× vs 1.14× for cases; 2.02× vs 1.50× for deaths):
  DRC test positivity 17.8% in Ituri and 9.3% in North Kivu against Uganda's **0.567%** (31–33 : 1);
  **3.99** contacts listed per case in DRC against **41.55** in Uganda, and **16–19%** of *expected*
  contacts ever identified in DRC against 836/836 fully followed in Uganda; **less than 10%** of DRC
  cases arising from known contacts against a fully reconstructed Ugandan chain; **60.7%** of DRC
  confirmed deaths occurring outside designated treatment centres with swab and burial refusal a
  standing daily challenge (Ituri swabbed 71.4% of its death alerts, a team was driven off a body at
  Mambasa on 29 August, bodies were released unswabbed at two crossings) against both Ugandan deaths
  occurring in care; one of Ituri's eleven strategic border crossings functioning without
  interruption on every day of the anchor week; North Kivu's treatment beds at 128.2% occupancy;
  three new health zones and an M23-administered area running a parallel unreported response — with
  no Ugandan analogue.
* **DRC: deaths better ascertained than cases** (r_D 0.495 > r_C 0.365, ratio 1.36). Deaths are
  visible events actively swabbed post-mortem (North Kivu 99.4% of alerted deaths over 23–27 August,
  Ituri 71.4%, combined 79.2%) and about 39% of them now occur inside treatment centres where capture
  is near-complete; mild and moderate survivors never present (1,366 recoveries against 2,911 deaths
  among 6,041 reported cases at 29 August, with 1,764 cases carrying no recorded outcome). Quantified
  by the elevated apparent CFR: 48.4% crude / 54.9% censoring-adjusted against 29.0% crude in the
  frontline-worker cohort, 31.3% in Bunia, 28.3% in the best-ascertained zone of the heterogeneity
  preprint and the labelled 25–51% historical band ⇒ r_D/r_C ≈ 1.33 central.
* **Uganda: deaths *worse* ascertained than cases** (r_D 0.667 < r_C 0.880) — the reverse ordering,
  for a different, mechanical reason: WHO's count contains one probable death that the confirmed
  count omits (1 of 3 deaths = 33%) but only one probable case out of 21 (4.8%), while Uganda's
  living-case ascertainment is demonstrably near-complete (0.567% positivity, 98.3% alert
  verification, all 20 outcomes resolved, 41.55 contacts listed per case, all contacts closed out).
  Small denominators make one reclassification worth a third of the death count.

---

## 9. Implied corrected totals (context only — the CSV reports rates and factors)

| Country | Metric | Reported at anchor | Implied true (median) | 50% interval | 90% interval |
|---|---|---|---|---|---|
| DRC (2026-08-30) | cases | 6,100 | ≈16,710 | 13,560 – 20,330 | 10,700 – 27,110 |
| DRC (2026-08-30) | deaths | 2,950 | ≈5,960 | 5,000 – 7,110 | 4,040 – 9,365 |
| Uganda (2026-08-02) | cases | 20 | ≈22.7 | 21.3 – 24.5 | 20.6 – 29.4 |
| Uganda (2026-08-02) | deaths | 2 | ≈3.0 | 2.48 – 3.45 | 2.11 – 4.76 |

Implied DRC true crude CFR 35.7% (eventual ≈40.5%) — inside the labelled 25–51% BDBV band.

**Change vs the 2026-08-25 prior** (0.355 / 0.485 for DRC cases / deaths; 0.875 / 0.667 for Uganda):
DRC cases 0.355 → **0.365** (Ituri positivity 20.87% → 17.79% at comparable throughput, alerts per
confirmed case 19.1 → 26.0, ring opening 19.3% → 43.5%, validated suspects investigated at 100% on
seven of eight days, marginal CFR 55.7% → 52.6% with the crude-CFR slope halving to 0.056 pp/day —
against an unrefreshed level benchmark, an unchanged <10% of cases from known contacts, three new
health zones, six then eleven Ituri zones failing to transmit contact data, Haut-Uélé dark on
25 August, North Kivu beds at 128.2% and the 29 August Mambasa attack); DRC deaths 0.485 → **0.495**
(Ituri post-mortem swab coverage of death alerts 63.1% → 71.4%, North Kivu 99.4%, combined 79.2%, so
the funnel's constant-s reading — rising community capture c 0.359 → 0.397 — is the empirically
supported one and the funnel midpoint moves 0.481 → 0.495, while the CFR link gives 1.33 × 0.365 =
0.486; offset by the unallocated Ituri death backlog growing 206 → 329 and North Kivu's
over-saturation); Uganda cases 0.875 → **0.880** with tails tightened to [0.680, 0.970] (72 zero-case
days; WHO itself declared the outbreak over on 25 August per ECDC CDTR week 35; IHR EC commendation
28 August); Uganda deaths **0.667** unchanged with tails tightened to [0.420, 0.950].

---

## 10. Main uncertainties

1. **The applied benchmarks.** (a) *Historical BDBV CFR 25–51%* — Boatemaa, Osei & Forkuo,
   *BMC Infect Dis*, 9 July 2026, in `data/web_research/flexible_summary.json`, corroborated in the
   same record by *US CDC MMWR* (11 June 2026) citing 25–50%. The review notes only 23% of included
   studies were BDBV-specific and 42% had missing outcome data, so the band is wide and weakly
   determined; a separate Research Square preprint suggests recent Ebola CFRs around 50%, which if
   applied would *raise* φ_t and *lower* r_D/r_C. (b) *Africa CDC 30–40% of cases detected* — Yap
   Boum via AP/The Canadian Press News, 21 August 2026, `other_findings_summary.json`
   (`confidence: med`). A single quoted figure reaching the repo through a wire service, with no
   denominator or method stated, and **now nine days older than the anchor**. (c) *WHO true scale
   2–4× / "more than double"* — STAT News/AP 22 July and Al Jazeera 25 July, explicitly flagged as
   unresolved and now nearly six weeks old. These three are the dominant sources of systematic error.
2. **No WHO weekly report newer than 16 August exists in the repo.** Report 14 is the latest, so the
   WHO 21-day comparison, the provincial breakdown and the health-worker cohort (155 / 45) are all
   two weeks stale relative to the anchor. The frontline-worker CFR reference is therefore frozen.
3. **The two contact-tracing axes still point in opposite directions.** AP (21 August) reports 16% of
   *expected* contacts covered while <10% of cases come from *known* contacts; INSP/Journal de
   Kinshasa report 82.4–87.3% of *listed* contacts seen; Al Jazeera (24 August) reports improvement
   from 30% to >85% and then (31 August) that tracing is failing. The repo's own record calls the
   spread "a factor of five on the same metric family". Which axis is diagnostic is a judgement.
4. **Backfill vs permanent loss — the largest conceptual risk.** WHO quantified the backfill for the
   week to 26 July (272 of 839 added cases, 32.4%; 174 of 470 added deaths, 37.0%). This estimate
   targets the *never-captured* fraction, but the observable gap at any instant mixes the two, and
   the level anchors are themselves instantaneous reported-vs-true statements.
5. **φ_r (censoring adjustment).** The 10-day death-lag choice is coarse; φ_r anywhere in
   [0.528, 0.588] is defensible, which moves r_D/r_C between ~1.23 and ~1.37 at φ_t = 0.43 and hence
   DRC deaths' median reporting rate between ~0.45 and ~0.50.
6. **Frontline-worker and best-zone CFRs as ascertainment references.** Health workers get earlier
   and better care and are younger, so part of their lower CFR is real prognosis, not completeness;
   the same applies to Bunia. Both therefore *overstate* r_D/r_C, which is why the central value
   (1.33) sits below the cohort- and zone-implied values (1.55–1.80).
7. **The funnel's identifiability, and which reading to take.** The bottom-up death funnel pins r_D
   only once one of s or c is assumed: constant-c gives 0.475, constant-s gives 0.515. This run takes
   the midpoint, leaning on the measured 8.3 pp rise in Ituri swab coverage as evidence for rising c;
   but North Kivu's 128.2% bed occupancy plausibly raised true s at the same time, which would pull
   r_D back toward 0.475. Hence the deliberately wide 90% interval (0.315–0.730).
8. **A rising community-death share is genuinely ambiguous.** It can mean fewer fatal cases reaching
   care or more community deaths being swabbed rather than missed. This week the swab data support
   the second reading; the daily series remains volatile (37.9% on 25 August to 83.7% on 29 August).
9. **The AP 97%-of-deaths-outside-treatment-centres claim for 17 August** contradicts INSP's 69% for
   the same day by 28 percentage points. It was set aside under the authority rule, but if it is
   right about a wider denominator, the DRC death reporting rate would sit materially below 0.495.
10. **Uganda's probable case and death.** Uganda's entire death estimate hinges on one WHO-classified
    probable death that Africa CDC and the MoH do not count, on a base of two. If it is discarded as
    a non-case, Uganda's death reporting rate jumps to ≈0.95; that scenario is the 90% upper bound.
    The country's status is `ended` and WHO closed it on 25 August — these rows describe a **closed
    chain**, not current transmission. The unexplained upward revision of persons tested
    (2,482 → 3,525) on a snapshot labelled "as of 28 July" remains a small data-quality flag.
11. **No serology anywhere in the repo.** Neither the asymptomatic/subclinical BDBV fraction nor any
    seroprevalence survey appears in these files, so "true cases" here means *true symptomatic
    infections meeting the case definition*, not true infections. A material asymptomatic fraction
    would push both countries' case reporting rates lower than stated.
12. **Series-quality defects in the primary numeric file.** The 23, 27, 29 and 30 August rows of
    `DRC_numerical_data_daily.csv` are column-scrambled, the 6 August row is a parse artefact, the
    25 August death value (2,755) contradicts the INSP narrative (2,744) and fails the +42 check to
    26 August, no cumulative recoveries value is extractable for 30 August, and the suspected-case
    and suspected-death columns stopped updating on 4 August and 11 July. Only the cases and deaths
    at the anchor are corroborated by an independent narrative (INSP N°108 via `spread_summary.json`)
    and by two summation checks, and only those two are used for levels.
13. **Territory outside the reporting system is not separately priced.** The AFC/M23-administered
    areas of North Kivu run their own response team; Haut-Uélé transmitted nothing on 25 August;
    Bas-Uélé's PoE completeness fell to 22.2%. These areas hold a small share of the reported burden
    but plausibly a larger share of the unreported one.
14. **Mobility layers are structural, not observational.** The mirror is unchanged since 2026-07-27:
    IDP matrices stop at 2025-12-22, the March Flowminder "inflow" file is byte-identical to the
    outflow file, short-trip matrices repeat one cohort-level profile per origin, and Kilo (7.35% at
    D+31) was dropped in canonicalisation. They support the *where* of under-observation and the
    scale of the Uganda-bound flow (4,357 daily / 30,500 weekly passengers over 7 PoEs) but cannot
    quantify a reporting rate. The epiforecasts BVDOutbreakSize nowcast is described in the repo but
    **no numerical output from it is present**, so it could not be used as an independent check.
15. **Vaccination has begun but is negligible at the anchor.** 20 frontline workers at Buta
    (26 August) and 122 at Makiso-Kisangani (27 August), from 2,000 doses in country, none of them
    patients. The true-CFR benchmark used here is still the no-vaccine one. If ring vaccination
    scales, φ_t will fall and r_D/r_C will rise in future rounds.

---

## 11. Self-check performed

* **Range:** `reporting_rate` ∈ (0,1] on all four (country × metric) distributions (0.225–0.970);
  `underreporting_rate` ∈ [0,1) (0.030–0.775); `underreporting_factor` ≥ 1 (1.03–4.44). ✔
* **Cross-quantity coherence**, all five quantiles per (country, metric):
  * DRC cases: 1−0.365=0.635; 1−0.450=0.550 (lo50); 1−0.300=0.700 (hi50); 1−0.570=0.430 (lo90);
    1−0.225=0.775 (hi90). 1/0.365=2.7397→2.74; 1/0.450=2.2222→2.22 (lo50); 1/0.300=3.3333→3.33
    (hi50); 1/0.570=1.7544→1.75 (lo90); 1/0.225=4.4444→4.44 (hi90). ✔
  * DRC deaths: 1−0.495=0.505; 1−0.590=0.410 (lo50); 1−0.415=0.585 (hi50); 1−0.730=0.270 (lo90);
    1−0.315=0.685 (hi90). 1/0.495=2.0202→2.02; 1/0.590=1.6949→1.69 (lo50); 1/0.415=2.4096→2.41
    (hi50); 1/0.730=1.3699→1.37 (lo90); 1/0.315=3.1746→3.17 (hi90). ✔
  * Uganda cases: 1−0.880=0.120; 1−0.940=0.060 (lo50); 1−0.815=0.185 (hi50); 1−0.970=0.030 (lo90);
    1−0.680=0.320 (hi90). 1/0.880=1.1364→1.14; 1/0.940=1.0638→1.06 (lo50); 1/0.815=1.2270→1.23
    (hi50); 1/0.970=1.0309→1.03 (lo90); 1/0.680=1.4706→1.47 (hi90). ✔
  * Uganda deaths: 1−0.667=0.333; 1−0.805=0.195 (lo50); 1−0.580=0.420 (hi50); 1−0.950=0.050 (lo90);
    1−0.420=0.580 (hi90). 1/0.667=1.4993→1.50; 1/0.805=1.2422→1.24 (lo50); 1/0.580=1.7241→1.72
    (hi50); 1/0.950=1.0526→1.05 (lo90); 1/0.420=2.3810→2.38 (hi90). ✔
    (all within 2-dp / 3-dp rounding; monotone transforms carried through so the upper tail of
    `reporting_rate` is the lower tail of the other two)
* **Ordering** `lo90 ≤ lo50 ≤ median ≤ hi50 ≤ hi90` verified row by row on all 12 rows. ✔
* **Per-country and per-metric differences justified from the data** (§8). ✔
* **6 rows per country** (3 quantities × 2 metrics), 12 rows total; header exactly
  `forecast_date,anchor_date,country,metric,quantity,median,lo50,hi50,lo90,hi90`; rates to 3 dp,
  factors to 2 dp; **no** `horizon` / `days_from_anchor` columns. ✔
* **Every figure traces to a file listed in §1.** ✔
