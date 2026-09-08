# Current underreporting nowcast — 2026 Bundibugyo virus disease outbreak (DR Congo, Uganda)

**forecast_date:** 2026-09-08 (from run context; no clock available)
**Output:** `/home/user/Ebola-Forecast-Claude-all-data/forecasts/underreporting/2026-09-08.csv`
**Prior companion:** `reasoning/2026-09-01_underreporting.md` + `forecasts/underreporting/2026-09-01.csv`
(read and used as a prior to compare against, **not** copied; every number below re-derived from the
refreshed repo files).

This is a **present-state nowcast keyed to `anchor_date`** of the *permanent* undercount — cases and
deaths that will never enter the confirmed counts. It is **not** a late-reporting backfill estimate
and **not** a 1–4-week forecast of counts, regime or spillover. There are no horizon columns.

---

## 1. Sources actually read this run (all in-repo)

| File | Used for |
|---|---|
| `data/processed/DRC_numerical_data_daily.csv` | DRC daily cumulative confirmed cases / deaths / recoveries and suspects in isolation; series now runs to **2026-09-05** and, unlike the previous two runs, the tail is **clean** (no column scrambling) — see §2. |
| `data/processed/DRC_numerical_data_daily_metadata.json` | Provenance (INRB-UMIE/BDBV2026-Data mirror of INSP sitreps); clean GitHub series `latest_date` **2026-09-05** for cases / deaths / recoveries / suspects-in-isolation (**6,604 / 3,175 / 1,548 / 851**); `insp_fallback` for 2026-09-05 pointing to **SitRep N°114 of 05-09-2026**; the previously flagged 25 August death value is now **2,744** (was 2,755), matching the INSP narrative — that defect is resolved; suspected-case column still frozen at 2026-08-04 (270), suspected-death column still frozen at 2026-07-11 (91), suspects-under-investigation frozen at 2026-08-04 (13,393). |
| `data/processed/uganda/numerical_data_uganda_numerical_values.csv` | Uganda dashboard snapshots 2026-07-21 and 2026-07-28: 20 confirmed, 2 deaths, 18 recoveries, 15 imported / 5 local, 831 contacts listed, 821 completed 21 days, 0 active, 604 alerts / 594 verified, 5,465 travellers screened, **3,525 persons tested**. |
| `data/processed/uganda/numerical_data_uganda_metadata.json` | `dashboard_as_of_date` **2026-07-28**, `dashboard_updated_relative` "**Updated 42 days ago**" (28 July + 42 = 8 September, consistent with this run); `latest_total_persons_tested` 3,525. |
| `data/spread-summaries/spread_summary.json` | DRC country record (status **active**, `last_confirmed_case_date` **2026-09-05**, INSP N°109–N°114 daily narratives, **WHO weekly external situation report 15 with data as of 23 August**); provincial and health-zone records (Ituri, North Kivu, Haut-Uélé, Bas-Uélé, Tshopo, South Kivu; Bunia, Mongbwalu, Rwampara, Nizi, Kilo, Katwa, Butembo, Beni, Kayna…); Uganda record (status **ended**, last confirmed case 2026-06-21, WHO report 15 restating 20 confirmed + 1 probable / 2 confirmed + 1 probable); France (**ended**); Germany (medevac only). |
| `data/context-summaries/context_summary.json` | Surveillance/data-quality records to **5 September**: national alert funnel and contact follow-up 31 Aug–5 Sep; health-worker cohort; unallocated Ituri treatment-centre deaths 354/361/366 on 3/4/5 Sep; PoE completeness and the 5 September screening refusals; provincial reporting blackouts (South Kivu, Haut-Uélé, Bas-Uélé); harmonisation footnotes. |
| `data/npi-summaries/npi_summary.json` | Ituri and North Kivu death alerts / post-mortem swabs / safe burials 31 Aug–5 Sep; provincial laboratory sample counts and positives 31 Aug–5 Sep; Ituri ring opening and household decontamination; bed capacity and occupancy 3–5 Sep. |
| `data/pharma-summaries/pharma_summary.json` | Bed capacity/occupancy (5 Sep: Ituri **510 patients for 978 beds, 52.1%**, 100 admissions and 85 exits; **North Kivu 253 for 220, 115.0%**; Haut-Uélé 65 for 128, 50.8%); **Ervebo vaccination scaled to a cumulative 1,834 people by 3 September (Tshopo 1,375, Bas-Uélé 459) and 486 in Bas-Uélé by 4 September**, target extended to high-risk contacts — but **only in Tshopo and Bas-Uélé**, the two provinces holding <0.5% of the caseload; PARTNERS (60 participants) and EBO-PEP (41 participants) trials. |
| `data/web_research/other_findings_summary.json` | Level benchmark **refreshed**: AP copy carried by **ABC News (2 September 2026)** reports **Africa CDC estimating the true number of cases may be three times the recorded figure**, restating the 21 August "only 30 to 40 percent of cases have been detected"; the older WHO 2–4× / "more than double" (STAT/AP 22 July, Al Jazeera 25 July); the unresolved contact-tracing-coverage discrepancy, now with an intra-Congolese North Kivu version (Radio Okapi 3 Sep 90% vs Actualite.cd 7 Sep 83.3%). |
| `data/web_research/flexible_summary.json` | **New and decisive level benchmark**: the **WHO Secretariat's assessment in the second IHR Emergency Committee meeting report** (meeting 18 August, report transmitted 28 August 2026; assessment period 17 May – 12 August 2026) — "**triangulation across multiple methods and data sources further estimated that the true size of the epidemic is 3 to 4 times larger than reflected by surveillance data**", with case-based Rt 1.24 / doubling 52 d said to *understate* transmission because of low case ascertainment and **deaths treated as the more reliable growth indicator "given higher relative ascertainment of fatal outcomes"** (mortality-based Rt 1.55 / doubling 21 d); `confidence: high`. Also the **BDBV historical CFR benchmark 25–51%** (Boatemaa/Osei/Forkuo, *BMC Infect Dis*, 9 July 2026) corroborated by **US CDC MMWR 25–50%**; the CFR-heterogeneity preprint (zone crude CFRs **28.3–68.5%**); ECDC CDTR week 35 (WHO declared Uganda's outbreak over on 25 August); epiforecasts BVDOutbreakSize nowcast (existence only, **still no numerical output in the repo**). |
| `data/web_research/effectiveness_summary.json` | Community-death share record updated to **4 September** (RFI Telegram 1 and 4 Sep: "more than seven deaths in ten in the preceding week in the community", **42 Ituri bodies untested because families refused sampling**; Congo Quotidien 2 Sep: 43 of 57 deaths of 31 August in the community); contact-tracing record to 4 September (Al Jazeera 2 Sep citing CDC: **up to 80% of new cases outside known contacts**; AP/ABC and NBC 2 Sep: US CDC says containment measures remain below established response targets, "uncontrolled expansion"); treatment/transit capacity to 7 September (Lita re-equipped after running a single ward above 100% occupancy). |
| `data/web_research/acceptance_summary.json` | Isolation refusals **17–21 per day in Ituri, 30 Aug – 4 Sep** (Actualite.cd 7 Sep); post-mortem swab refusals **42 (1 Sep) then ~11, 9, 7** (Actualite.cd and Congo Quotidien 7 Sep); Tshopo community opposition blocked ring opening around confirmed cases 20, 21 and 22; Mambasa teachers asking for classes to be suspended (7 Sep); offsetting positive signal — Rwampara residents now actively supporting the response (Radio Okapi 5 Sep). |
| `data/raw/bdbv2026_mobility_data/README_bdbv2026_mobility_data.md` | Mobility mirror **unchanged** (manifest `checked_at` 2026-07-27): IDP matrices end 2025-12-22; the March "inflow" file is byte-identical to the outflow file; short-trip rows are not origin-specific; **Kilo was dropped in canonicalisation** — and Kilo re-activated at the anchor (first case since 23 August); 7 Uganda-bound PoEs carrying 4,357 mean daily / 30,500 mean weekly passengers. |

No external or remembered numbers are used. The applied benchmarks are labelled where they appear
(§3, §4, §10) and all are taken from files in this repo and treated as uncertain.

---

## 2. Frame: countries in / out, and the anchors

**Included:**

* **Democratic Republic of the Congo** — `status: active`; last confirmed case **2026-09-05**;
  **61 of 151 health zones (40.4%)** across six provinces after **Kayna (North Kivu)** became newly
  affected on 4 September (no new zone on 5 September). WHO's newest weekly in the repo is
  **external situation report 15, data as of 23 August 2026**, which gives 5,584 / 2,680 — identical
  to INSP N°101 for the same day, so WHO and INSP agree exactly where they overlap.
* **Uganda** — a genuine cross-border transmission chain (15 imported + 5 locally acquired; WHO
  records 6 secondary cases found during contact follow-up), so **not** medevac-only and therefore
  **in**, per the run instruction. **Caveat carried forward:** `spread_summary.json` carries Uganda
  as `status: ended`; last confirmed case **2026-06-21**; MoH declared it over 28 July; **WHO itself
  declared the end of the outbreak on 25 August** (ECDC CDTR week 35). At the forecast_date it is
  **79 days** since the last confirmed case (21 June → 8 September: 9 + 31 + 31 + 8). The Uganda rows
  are therefore the **final cumulative undercount of a closed chain** and must not be read as a
  statement about current transmission.

**Excluded, and why (single imported / medevac cases, no secondary transmission):**

* **France** — one imported case (ALIMA physician, confirmed 24 June); `status: ended`, discharged
  4 July; WHO report 15 records 50 consecutive days with no case and considers the episode over.
* **Germany** — one US humanitarian worker infected in Bunia and **medically evacuated** to Frankfurt
  University Hospital; `first_case_date` and `last_confirmed_case_date` both `null`; no secondary
  case; the record notes Germany does not appear in WHO's country summary table.
* **South Africa** (no laboratory-confirmed case, preparedness only) and **Israel** (a *suspected*
  imported case, Al Jazeera 11 August, with no reported outcome in any repo file — an unresolved
  alert, not a case). No other country carries a `country` record in `spread_summary.json`.

**Anchor dates (as-of date of the latest reliable reported counts, per country):**

* **DRC — `anchor_date` = 2026-09-05**: **6,604** cumulative confirmed cases and **3,175** confirmed
  deaths (INSP-stated case fatality **48.1%**), from **INSP situation report N°114 for the reporting
  day of 5 September 2026** (82 new confirmed cases — Ituri 49, North Kivu 31, Haut-Uélé 2 — and
  41 confirmed deaths, of which 32 community deaths confirmed by post-mortem swab and 9 inside
  treatment centres).
  *Series-quality reconciliation (all six anchor-week days check out).* The numeric CSV and the INSP
  narrative agree **exactly** on every daily delta:
  31 Aug +86 cases (43 community + 14 CTE = 57 deaths) → 6,186 / 3,007;
  1 Sep +64 (25 + 7 = 32) → 6,250 / 3,039;
  2 Sep +92 (24 + 9 = 33) → 6,342 / 3,072;
  3 Sep +94 (17 + 6 = 23) → 6,436 / 3,095;
  4 Sep +86 (30 + 9 = 39) → 6,522 / 3,134;
  5 Sep +82 (32 + 9 = 41) → 6,604 / 3,175.
  Two summation checks: 86+64+92+94+86+82 = **504** and 6,100 + 504 = **6,604**;
  57+32+33+23+39+41 = **225** and 2,950 + 225 = **3,175**. The GitHub metadata's `latest_date`
  2026-09-05 values (6,604 / 3,175 / 1,548) match. Last week's column-scrambling defect has cleared
  and the 25 August death value has been corrected to 2,744 (2,744 + 42 = 2,786 = 26 August ✓).
* **Uganda — `anchor_date` = 2026-08-23** (advanced from 2026-08-02 last week): **20** confirmed cases
  and **2** confirmed deaths, from **WHO's weekly external situation report 15, data as of
  23 August 2026**, which records 38 consecutive days with no new confirmed case since the last
  patient was discharged on 16 July, all identified contacts closed out, outbreak status
  "controlled", and retains **20 confirmed + 1 probable case and 2 confirmed + 1 probable death
  (21 cases, 3 deaths, CFR 14.3%)** as historical totals. This is the newest *authoritative* as-of
  date for Ugandan counts in the repo; the MoH dashboard remains frozen at 28 July with the identical
  20 / 2 / 18. The two anchors are kept per-country.

**Reconciliation where in-repo sources disagree (rule: WHO / national MoH over aggregators):**

* **DRC counts.** INSP (national institute) is used throughout because it alone reaches the anchor
  date; WHO report 15 (23 August) agrees with INSP N°101 exactly (5,584 / 2,680).
* **Level benchmark.** The **WHO Secretariat's 3–4× triangulation** (IHR EC report, high confidence)
  now governs over **Africa CDC's 30–40% detected** (wire-quoted, med confidence). They overlap on
  0.300–0.333 and Africa CDC's own 2 September restatement ("three times") lands at 0.333. This is
  the single largest change from last week; see §4.
* **Health-worker cohort.** WHO for **23 August**: **155 confirmed infections, 45 deaths** (unchanged
  from 16 August). Africa CDC for 26–28 August gives 174 infections (170 DRC + 4 Uganda) and
  49 deaths, all DRC ⇒ DRC crude 49/170 = 0.28824, essentially the same ratio as WHO's
  45/155 = 0.29032. WHO is used; the agreement of the two crude ratios is reassuring.
* **Community-death share.** INSP's own daily community/CTE split is used (§5). The wire figures
  (RFI Telegram "more than seven in ten", Congo Quotidien 43/57 = 75.4% for 31 August) now agree
  closely with INSP's 76.0% for the anchor week, so there is no conflict to resolve this week — a
  change from the 21 August AP "97%" outlier, which remains set aside.
* **North Kivu contact follow-up.** Radio Okapi (3 Sep) reports the provincial coordination claiming
  90% (>7,400 of 8,300) on data to 2 September; INSP/Actualite.cd give **84.9% (7,674 of 9,034)** for
  2 September and **83.3% (7,910 of 9,491)** for 4 September. The national compilation (INSP) is used.
* **Contact-tracing coverage** remains four unreconciled measures, never averaged: (a) share of
  *expected* contacts ever identified (AP 16% at 21 Aug; EconomieMatin ~13,000 of ~130,000 ≈ 10% at
  3 Aug); (b) share of *listed* contacts seen (INSP 85.7–89.0% across the anchor week); (c) *depth*
  of listing (~10 per patient in DRC vs >40 in Uganda, Kaseya); (d) share of new cases arising
  **outside** monitored contacts (AP 21 Aug: <10% of cases from known contacts; Al Jazeera 2 Sep
  citing CDC: **up to 80% outside known contacts**, i.e. ≤20% from them).

---

## 3. DRC — shared CFR structure (input to both metrics)

**Observed at the anchor (2026-09-05):**

1. **Crude CFR:** 3,175 / 6,604. 6,604 × 0.48 = 3,169.92; 3,175 − 3,169.92 = 5.08;
   5.08 / 6,604 = 0.000769 ⇒ **0.480769 → 48.08%** (INSP's stated figure: 48.1%).
2. **Resolved-outcome CFR:** deaths 3,175, recoveries 1,548 ⇒ resolved 4,723.
   4,723 × 0.672 = 3,173.9; 3,175 − 3,173.9 = 1.1; 1.1 / 4,723 = 0.000233 ⇒
   3,175 / 4,723 = **0.672233 → 67.22%** (was 68.06%). Resolution completeness
   4,723 / 6,604 = **71.52%** (6,604 × 0.7152 = 4,723.2), up from 70.80%; cases with no recorded
   outcome 6,604 − 4,723 = **1,881 (28.48%)**.
3. **Trajectory of the crude CFR:** 48.36% (30 Aug) → 48.61 (31) → 48.62 (1 Sep) → 48.44 (2) →
   48.09 (3) → 48.05 (4) → **48.08% (5 Sep)**. Change 48.08 − 48.36 = **−0.28 pp over 6 days =
   −0.047 pp/day**, against **+0.056 pp/day** last week and **+0.13 pp/day** in each of the two weeks
   before that. **The crude CFR has turned down for the first time in the series.**
4. **Deaths added per case added since the previous anchor:** cases 6,100 → 6,604 = **+504**;
   deaths 2,950 → 3,175 = **+225**; 504 × 0.4464 = 224.99 ⇒ 225 / 504 = **44.64%**, against
   52.56% (23–30 Aug), 55.71% (16–22 Aug) and 56.07% (8–15 Aug). Decomposed by province:
   **Ituri 124 / 310 = 40.00%**, **North Kivu 93 / 164 = 56.71%** — the epicentre's marginal
   fatality ratio is falling fast, North Kivu's is not.
   Daily rates: confirmations 73.25/day → **84.0/day (+14.7%)** while confirmed deaths went
   38.5/day → **37.5/day (−2.6%)**. More cases are being found per death — the classic signature of
   improving case ascertainment.
5. **Provincial and zone CFRs at the anchor (INSP tables, 5 September):**
   Ituri **5,326 / 2,398 = 45.02%** (5,326 × 0.4503 = 2,398.3); North Kivu **1,000 / 659 = 65.90%**
   (down from 67.70% at the previous anchor); Haut-Uélé **249 / 105 = 42.17%**; best-ascertained zone
   **Bunia 1,483 / 462 = 31.15%** (1,483 × 0.3115 = 462.0), essentially unchanged from 31.28%.
   Ituri + North Kivu = 6,326 of 6,604 = **95.79%** of the national caseload.

**Censoring-adjusted CFR among *reported* cases (φ_r).** Deaths resolve faster than recoveries, so
48.08% is biased low and 67.22% biased high. With a ~10-day lag from confirmation to death
registration (cases on 26 August = 5,794):

* 10-day lag: 3,175 / 5,794 → 5,794 × 0.548 = 3,175.1 ⇒ **0.54798**.
* 7-day lag: cases(29 Aug) = 6,041 → 6,041 × 0.5256 = 3,175.1 ⇒ **0.52558**.
* 12-day lag: cases(24 Aug) = 5,656 ⇒ 3,175 / 5,656 = **0.56135**.
* 14-day lag: cases(22 Aug) = 5,514 ⇒ 3,175 / 5,514 = **0.57581**.

→ **φ_r ≈ 0.548**, bracketed by [0.481, 0.672] and, on defensible lag choices, **[0.526, 0.576]**.
(Essentially unchanged from 0.549 last week.)

**Expected/true CFR (φ_t) — references, all in-repo:**

* **(Labelled external benchmark)** Historical BDBV case-fatality range **25%–51%**, from the
  PRISMA-ScR scoping review of 4,379 records / 100 studies (Boatemaa, Osei & Forkuo, *BMC Infect
  Dis*, 9 July 2026) in `flexible_summary.json` (`confidence: high`), **corroborated in the same
  record by US CDC MMWR (11 June 2026) citing 25%–50%** for the 2007 and 2012 BDBV outbreaks.
  Treated as uncertain and as an outbreak-average band. **Vaccination has scaled but remains
  irrelevant to the epicentre at the anchor**: `pharma_summary.json` records a cumulative
  **1,834 people vaccinated with Ervebo by 3 September (Tshopo 1,375, Bas-Uélé 459)** and 486 in
  Bas-Uélé by 4 September, all in the two provinces that together hold **fewer than 30 of the 6,604
  confirmed cases**, none in Ituri or North Kivu, and Ervebo is a ZEBOV product repurposed against
  BDBV. With ~76% of confirmed deaths occurring outside treatment centres and PARTNERS/EBO-PEP
  enrolment at ~101 participants (~1.5% of the caseload), the **upper half** of the band is the
  relevant region: φ_t ≈ **0.43** central, 0.35–0.51.
* **Best-ascertained in-repo subgroup — frontline health personnel:** WHO (23 August) **155 cases,
  45 deaths**; crude 45 / 155 = **0.29032** (155 × 0.29032 = 45.00). Africa CDC's larger DRC cohort
  (26–28 August) gives 49 / 170 = **0.28824**. Last resolved-outcome split remains INSP's Ituri
  register at 5 August (141 cases: 71 recovered, 24 hospitalised, 43 dead ⇒ 43 / 114 = **0.37719**).
* **Best-ascertained geography:** **Bunia**, 462 / 1,483 = **0.31153** at the anchor.
* **Zone floor from the CFR-heterogeneity preprint** (data through 20 July): crude ratios
  **28.3%–68.5%** across the 14 zones with ≥20 cases; the authors conclude these ratios **index
  surveillance heterogeneity and ascertainment rather than biological severity**. 28.3% is the
  best-ascertainment reference.

**Ratio of death- to case-reporting rates, r_D / r_C = φ_r / φ_t** (the censoring factor cancels,
because it applies to the reported and the true series alike):

| Reference for φ_t | Arithmetic | r_D / r_C |
|---|---|---|
| Benchmark band, upper limit 0.51 | 0.548 / 0.51 | **1.07** |
| Benchmark band, central 0.43 | 0.548 / 0.43 | **1.27** |
| Best-ascertained zone (Bunia), crude-to-crude | 0.48077 / 0.31153 | **1.54** |
| Benchmark band, lower region 0.35 | 0.548 / 0.35 | **1.57** |
| Frontline-worker cohort (WHO), crude-to-crude | 0.48077 / 0.29032 | **1.66** |
| Frontline-worker cohort (Africa CDC DRC), crude-to-crude | 0.48077 / 0.28824 | **1.67** |
| Zone floor 0.283 (heterogeneity preprint), crude-to-crude | 0.48077 / 0.28300 | **1.70** |
| Frontline-worker cohort, resolved-to-resolved | 0.67223 / 0.37719 | **1.78** |

Holding last week's relative placement above the benchmark-central value
(1.33 / 1.28 = 1.0391) gives 1.2744 × 1.0391 = **1.324**; that is then shaded down for the measured
deterioration in the community death-capture channel (§5: Ituri post-mortem swab coverage of death
alerts 71.4% → **58.6%**), giving **r_D / r_C ≈ 1.30 central, 1.07–1.78 range**. Direction:
**deaths remain ascertained better than cases** — corroborated *institutionally* this run, since the
**WHO Secretariat's IHR EC assessment explicitly treats deaths as "the more reliable growth
indicator given higher relative ascertainment of fatal outcomes"**. The frontline and best-zone
references are deliberately held *above* the chosen central value: health workers get earlier,
better care and are younger, and low-CFR zones have better access, so part of their lower CFR is
real prognosis rather than completeness.

---

## 4. DRC — cases

**Level anchors (labelled external benchmarks, all in-repo).**

1. **WHO Secretariat, second IHR Emergency Committee meeting report (meeting 18 August, report
   transmitted 28 August 2026; assessment period 17 May – 12 August 2026), `flexible_summary.json`,
   `confidence: high`.** "**Triangulation across multiple methods and data sources further estimated
   that the true size of the epidemic is 3 to 4 times larger than reflected by surveillance data.**"
   Factor 3–4 ⇒ reporting_rate **0.250–0.333**, midpoint **0.292**. This is the most authoritative
   quantification in the repo — a WHO Secretariat position, not a wire quotation — and it governs
   over the Africa CDC figure under the authority rule. It was not used as the centre last week.
2. **Africa CDC via AP/ABC News, 2 September 2026** (`other_findings_summary.json`, `confidence:
   med`): the true number of cases "**may be three times the recorded figure**" ⇒ reporting_rate
   **0.333**. Only **3 days before the anchor** — the freshest level statement in the repo.
3. **Africa CDC (Yap Boum) via AP/The Canadian Press News, 21 August 2026** (`confidence: med`):
   "**only 30 to 40 percent of cases have been detected**" ⇒ **0.300–0.400**, midpoint 0.350.
4. **WHO, 22–25 July 2026** (`confidence: med`, unresolved): true scale two to four times official
   figures / "more than double" ⇒ **0.250–0.500**. Now seven weeks old.

(1) and (3) intersect on **0.300–0.333**; (2) lands at **0.333**; (4) contains everything. The
consensus point of the two freshest and the single most authoritative statement is therefore **3×,
i.e. 0.333**.

**Signals pointing up (better ascertainment) — measured over 31 Aug – 5 Sep:**

| Signal | Arithmetic at the anchor week | Direction, magnitude |
|---|---|---|
| **More cases found per death** | Daily confirmations 73.25 → **84.0/day (+14.7%)** while daily confirmed deaths fell 38.5 → **37.5/day (−2.6%)**; marginal case-fatality 52.56% → **44.64%** (225/504); Ituri's marginal ratio **40.00%** (124/310); crude CFR slope turned negative (**−0.047 pp/day**, first decline of the outbreak) | **Up, strong**: this is the cleanest ascertainment signal available and it moved decisively |
| **Ituri positivity flat-to-down at higher throughput** | 49/255 (31 Aug), 39/347 (1 Sep), 60/267 (2), 60/287 (3), 53/341 (4), 49/292 (5) ⇒ **310 / 1,789 = 17.33%** (1,789 × 0.173 = 309.5), against **17.79%** (23–30 Aug), 20.87% (16–22 Aug) and 27.6% (12–15 Aug); throughput 1,789/6 = **298/day** against 281/day | Up, moderate: a fourth consecutive week of falling positivity on rising volume |
| **National contact follow-up improved** | Seen / to-follow: 22,499/25,560 (31 Aug), 16,719/18,784 (1 Sep), 17,910/20,711 (2), 21,678/24,497 (3), 21,909/25,500 (4), 20,459/23,880 (5) ⇒ **121,174 / 138,932 = 87.22%** (138,932 × 0.872 = 121,148.7), against **84.01%** last week and 82.2% on 16 August | Up, moderate |
| **Every validated suspect investigated** | 100% of validated suspected cases investigated on **all six** anchor-week days; 1,220 of 2,265 validated (53.9%) transferred to a transit or treatment centre | Up |
| **Alert verification high on average** | Verified 2,056 + 1,632 + 2,585 + 1,512 + 1,955 + 1,369 = **11,109 of 12,324 = 90.14%** (99.0% on 2 September) | Up, modest |
| **Isolation capacity not binding in the epicentre** | Ituri **510 patients for 978 beds (52.1%)** on 5 September with **100 admissions and 85 exits**; the Lita site re-equipped with six tents separating suspected from confirmed cases after previously running one ward above 100% occupancy | Up: no admission barrier in Ituri |
| **Local acceptance turning in one early epicentre** | Radio Okapi (5 Sep): Rwampara residents have moved from resistance to actively supporting the response and running their own awareness activities | Up, small and local |

**Signals pointing down (worse ascertainment):**

| Signal | Arithmetic / value at or near the anchor | Direction, magnitude |
|---|---|---|
| **North Kivu is outrunning its own testing** | Positives / samples: 32/224, 20/110, 25/110, 25/176, 31/189, 31/96 ⇒ **164 / 905 = 18.12%** (905 × 0.181 = 163.8), against **9.27%** last week — positivity **doubled**. Daily confirmations 12.6 → **27.3/day (+117%)** on throughput up only 136 → 151/day (+11%); 5 September was **31 positives among 96 samples (32.3%)**. Provincial marginal CFR **56.71%** against Ituri's 40.00% | **Down, strong**: the fastest-growing 15% of the caseload is the least-tested |
| **Burden shifting to weaker-surveillance provinces** | WHO report 15 (23 Aug): between the 21-day windows 13 Jul–2 Aug and 3–23 Aug, Ituri's confirmed cases **fell 13.4%** while North Kivu's rose **32.5%** (share of new cases 12.9% → 17.6%) and Haut-Uélé's **more than doubled (+122.2%)**; **Kayna (North Kivu)** newly affected on 4 September, taking the country to **61 of 151 zones (40.4%)**; Kilo recorded its first case since 23 August | Down |
| **Case origin still collapsed** | Al Jazeera (2 Sep), citing CDC: **up to 80% of new cases are occurring outside known contacts**; AP/ABC and NBC (2 Sep): US CDC says containment measures remain **below established response targets** and describes **uncontrolled expansion**, surveillance and tracing weak, "the virus spreading faster than efforts to track it". AP (21 Aug) remains the sharpest number: **<10% of cases from known contacts** against a 90–95% control benchmark | Down, strong |
| **Contact-list depth still eroding** | Listed contacts at the anchor **23,880** for 6,604 confirmed cases = **3.616 per case** (6,604 × 3.616 = 23,880), down from 3.99 last week, against Uganda's 831/20 = **41.55** (ratio **0.087**); against EconomieMatin's ~130,000 expected, 23,880/130,000 = **18.4%**; AP's own measure 16% at 21 August | Down (used for the low tail) |
| **Alert funnel narrowed slightly** | Alerts 2,445 + 1,705 + 2,610 + 1,792 + 2,144 + 1,628 = **12,324** against **504** confirmations ⇒ **24.45 alerts per confirmed case**, down from 26.0; validated 2,265 = 18.38% of alerts (vs 18.24%), **4.49 validated per confirmed case** (vs 4.75) | Down, mild |
| **Ring opening fell back** | Ituri: 16/30 (31 Aug), 19/45 (1 Sep), 18/55 (2), 20/27 (3), 12/41 (4), 18/60 (5) ⇒ **103 / 258 = 39.92%**, against **43.48%** last week; INSP calls 29.0% on 4 September "very incomplete" and blames a shortage of decontamination teams at Fataki, Mangala and Nizi. In **Tshopo**, community opposition prevented the rings around confirmed cases 20, 21 and 22 from being opened at all | Down |
| **Refusal of isolation is now the single most frequent daily obstacle** | Actualite.cd (7 Sep) for 30 Aug – 4 Sep: **17 to 21 refusals of isolation per day in Ituri alone**, across Bunia, Rwampara, Tchomia, Lolwa, Bambu, Fataki and Mandima; Congo Quotidien (2 Sep) records 20 for 31 August; INSP separately logs 21 (2 Sep) and 19 (5 Sep) and a live alert at the Dele point of control (Rwampara) isolated but refusing transfer | Down: confirmed and would-be-confirmed cases exiting the system |
| **Mass screening refusals appear at scale** | 5 September: **2,581 refusals of screening and 2,998 refusals of handwashing in Ituri**, plus **228 screening refusals in Haut-Uélé**, explicitly attributed by INSP to rumours that the water is poisoned and thermoflash devices harmful — on 258,604 recorded movements at 98.2% screening. Only **1 of Ituri's 11 strategic crossings (9.1%)** functioned without interruption on 3 and 4 September; Avakubi non-functional for security | Down |
| **Provincial reporting blackouts** | **South Kivu transmitted no alert data at all on 3 and 5 September**; **Haut-Uélé did not report on 1 and 3 September** (all alert indicators "not available", PoE completeness 55.5%); Bas-Uélé published no PoE completeness indicator on 5 September; Tshopo's contact follow-up swung 59.8% (2 Sep) → 68.1% (3) → 73.9% (4) → 69.6% (5) | Down: the denominator itself is missing in patches |
| **Sub-threshold provinces mask a weak national average** | Actualite.cd (7 Sep): the national 86% on data to 4 September clears the 85% threshold **only because Ituri, holding more than half of all listed contacts, reports 89.8%**; four of the five provinces with data are below threshold (North Kivu 83.3, Tshopo 73.9, Haut-Uélé 72.1, Bas-Uélé 69.7) | Down (interpretation caution) |
| **Analysis-base defects persist** | The national **suspected-death counter is still frozen at 91 since 11 July**, the suspected-case counter at 270 since 4 August and suspects-under-investigation at 13,393 since 4 August; Ituri treatment-centre deaths "to be allocated" by health zone: 329 (30 Aug) → 354 (3 Sep) → 361 (4) → **366 (5 Sep)**, +11.2% while cumulative deaths rose +7.6% | Down (documentation) |
| **Displacement / mobility, structural** | Mobility mirror unchanged since 2026-07-27; IDP matrices stop 2025-12-22; **Kilo (7.35% of Flowminder D+31 destinations) was dropped in canonicalisation** and has just re-activated; 7 Uganda-bound PoEs carry 4,357 daily / 30,500 weekly passengers | Down (not separately priced) |

**Chosen distribution — DRC cases `reporting_rate`:** median **0.335**, 50% CI **[0.280, 0.400]**,
90% CI **[0.215, 0.510]** → factor median **2.99×**, 90% **1.96×–4.65×**.
Construction: the median sits essentially **at the 3× point** on which the WHO Secretariat's upper
bound, Africa CDC's 2 September restatement and the upper end of Africa CDC's 21 August band all
converge, a hair above 1/3 to reflect the measured improvement in Ituri between WHO's 12 August data
cut and the 5 September anchor (positivity 27.6% → 17.3% at rising throughput, follow-up 82.2% →
87.2%, marginal CFR 56.1% → 44.6%). The 50% interval **[0.280, 0.400]** spans the WHO band's interior
and the Africa CDC band's upper half; the lower tail carries the WHO 4× bound together with the
<10%-of-cases-from-known-contacts / 16%-of-expected-contacts / North-Kivu-under-testing /
US-CDC-"uncontrolled-expansion" reading, and the upper tail the "more than double" reading of the
July WHO statement.
The median moves **down** by 0.030 from last week's 0.365 for one dominant and one supporting reason:
(i) the **WHO Secretariat's 3–4× triangulation** (`confidence: high`) is a more authoritative level
benchmark than the Africa CDC 30–40% band that set last week's centre, and it sits *below* it; and
(ii) Africa CDC itself **restated 3× on 2 September**, three days before the anchor, rather than
reaffirming the 40% end of its own band. Field signals were genuinely mixed — Ituri improved
measurably while North Kivu's positivity doubled, contact depth fell to 3.62 per case, ring opening
fell to 39.9%, isolation refusals ran at 17–21/day and 2,809 travellers refused screening on a single
day — so they neither justify holding the old centre nor pushing below the benchmark consensus.
The 90% width in rate space narrows to **0.295** (from 0.345) because two institutions now converge
independently on ~3×, which is the first time the level has been pinned from two directions.
**Implied true cumulative cases:** 6,604 / 0.335 = **≈19,710** (50%: 16,510–23,590;
90%: 12,950–30,720).

---

## 5. DRC — deaths

| Signal | Arithmetic / value | Direction, magnitude |
|---|---|---|
| **Direct in-repo audit of missed deaths** (INSP/AfroWHO, Mongbwalu, 1 Apr–14 May) | Retrospective review of 256 hospital records found **57 hospital deaths**; a meeting with five health-area nurses surfaced **45 further community deaths never notified** → 45 / 102 = **44.1% unnotified**, reporting rate 57 / 102 = **0.559** at that time | The single most direct measurement, but from the pre-scale-up phase; anchors the upper region |
| **Ituri post-mortem swab coverage of death alerts fell sharply** | Swabbed / alerted: 61/93 (31 Aug), 65/126 (1 Sep), 56/91 (2), 48/83 (3), 52/80 (4), 56/104 (5) ⇒ **338 / 577 = 58.58%** (577 × 0.5858 = 338.0), against **71.40%** last week — a fall of **12.8 pp**. Alerts rose 87.4 → **96.2/day** while swabs fell 62.4 → **56.3/day** | **Down, strong**, and this is the mechanism that maps most directly to community capture |
| **Explicit swab refusals multiplied** | Bodies that could not be swabbed because of community resistance: 9 (31 Aug), **42 (1 Sep)**, 11 (2), 9 (3), 7 (4), **30 (5 Sep)** ⇒ **108 in six days**, at Bambu, Fataki, Mandima, Nyankunde, Rwampara, Nia-Nia, Tchomia, Mangala and Kilo. Independently corroborated by RFI's Telegram channel (1 and 4 Sep) and by Actualite.cd / Congo Quotidien (7 Sep) | Down, strong |
| **North Kivu's death channel stayed essentially complete** | 45/46 (3 Sep, 97.8%), 44/44 (4 Sep, 100%), 43/43 (5 Sep, 100%) ⇒ **132 / 133 = 99.25%** on the three fully specified days; 46, 51 and 64 bodies swabbed on 31 Aug, 1 and 2 Sep | Up, locally |
| **Combined swab coverage of alerted deaths** | On the three days both provinces are fully specified: Ituri 156/267 plus North Kivu 132/133 ⇒ **288 / 400 = 72.00%**, against **79.21%** last week — ratio 72.00/79.21 = **0.909** | Down; an upper-bound-style indicator, since deaths never alerted are invisible to it |
| **Community-death share rose sharply** | INSP daily community/total confirmed deaths, 31 Aug–5 Sep: 43/57, 25/32, 24/33, 17/23, 30/39, 32/41 ⇒ **171 / 225 = 76.00%** (225 × 0.76 = 171.0), against **60.71%** last week. Decomposed: community deaths **23.4 → 28.5/day (+22%)**; deaths inside treatment centres **15.1 → 9.0/day (−40%)** | **Ambiguous, and this week the reading is unfavourable.** The share rose because facility deaths collapsed *and* community deaths rose, while the swab success rate fell — i.e. more deaths are occurring outside care, not being captured better there |
| **Corroboration from outside INSP** | RFI Telegram (1 and 4 Sep): "more than seven deaths in ten in the preceding week" in the community; Congo Quotidien (2 Sep) for 31 August: 43 of 57 deaths = **75.4%**; Actualite.cd and Congo Quotidien (6 Sep): the majority of deaths are among people **never identified as contacts and never reached by a health facility** | Down; converges on INSP's 76%, unlike the 21 August AP "97%" outlier |
| **North Kivu beds still over-saturated** | 102.7% (3 Sep) → 107.7% (4) → **115.0% (5 Sep: 253 patients for 220 beds)**, eased from 128.2% on 30 August but still above capacity; Ituri's CME saturated for confirmed cases and Nizi, Lita, Mambasa and Logo for suspected cases on 4 September | Down: fatal cases that cannot be admitted die where capture is partial |
| **Refusal of isolation** | 17–21 per day in Ituri (30 Aug – 4 Sep); a validated live alert at the Magambe-equivalent Dele point of control refused transfer on 2 September; **Tshopo's single safe-burial alert of 5 September could not be executed because of community resistance** | Down |
| **Probable deaths excluded from confirmed counts** | The national cumulative *suspected deaths* series has been **frozen at 91 since 11 July**; South Kivu carries 2 probable cases; INSP's standing footnote since 25 May: "deaths among confirmed cases are underestimated because diagnostic confirmation is late" | Down: a standing pool whose counter has stopped moving |
| **Allocation backlog still growing faster than deaths** | Ituri treatment-centre deaths unallocated by health zone: 329 (30 Aug) → 354 (3 Sep) → 361 (4) → **366 (5 Sep)**, +11.2% while cumulative deaths rose +7.6% (though far slower than last week's +59.7%) | Down at any instant |
| **CFR structure (§3)** | r_D / r_C ≈ **1.30** (1.07–1.78); WHO's own IHR EC assessment treats deaths as the **more reliably ascertained** stream | Deaths better ascertained than cases, moderately |
| **Bottom-up funnel, recalibrated to the observed 76.00% community share** | Let s = true share of deaths occurring outside designated treatment/transit centres, c = capture there, 0.95 inside. r_D = s·c + 0.95(1−s), and the *observed* confirmed share outside, s·c / r_D, must equal **0.7600** ⇒ 0.24 s·c = 0.722 (1−s) ⇒ **s·c = 3.00833 (1−s)**. Last week's chosen point (r_D = 0.495, observed share 0.6071) implies s·c = 0.30051 and 0.95(1−s) = 0.19449 ⇒ **s = 0.7953, c = 0.37787**. **(a) Holding c = 0.37787:** s(0.37787 + 3.00833) = 3.00833 ⇒ s = **0.8884**; r_D = 0.37787 × 0.8884 + 0.95 × 0.1116 = 0.33572 + 0.10601 = **0.4417**. **(b) Holding s = 0.7953:** c = 3.00833 × 0.2047 / 0.7953 = **0.774**, giving r_D = 0.810 — an implausible near-doubling of community capture in one week, flatly contradicted by the 12.8 pp fall in Ituri swab coverage; **rejected**. **(c) c falling with the measured swab coverage (× 0.909 ⇒ c = 0.34349):** s = 3.00833 / 3.35182 = **0.8975**; r_D = 0.34349 × 0.8975 + 0.95 × 0.1025 = 0.30829 + 0.09735 = **0.4056** | Identifies r_D only up to one assumption. This week the empirically supported readings are (a) and (c), bracketing **0.406–0.442**, midpoint **0.424** — the reverse of last week, when rising swab coverage supported the constant-s reading |

**Chosen distribution — DRC deaths `reporting_rate`:** median **0.435**, 50% CI **[0.365, 0.520]**,
90% CI **[0.275, 0.650]** → factor median **2.30×**, 90% **1.54×–3.64×**.
Two independent constructions bracket the choice: the CFR link gives 1.30 × 0.335 = **0.4355**, and
the funnel gives **0.406 (c falling) to 0.442 (c constant)**. The chosen median takes the CFR link,
which sits above the funnel midpoint (0.424) but below the constant-c funnel value (0.442) —
justified because part of the fall in Ituri's swab *success rate* is a denominator effect (death
alerts rose 10% to 96.2/day, itself a capture improvement) rather than pure loss. It implies
r_D / r_C = 0.435 / 0.335 = **1.299**, just below the 1.30 central and comfortably inside the
1.07–1.78 reference range and below every zone- and cohort-derived value. Cross-checked against the
Mongbwalu audit (0.559, early phase) on the high side and the 108 swab refusals / frozen
suspected-death counter / Bas-Uélé and Haut-Uélé blackouts on the low side.
Moved **down** from last week's 0.495 for three traceable reasons: the case rate fell 0.365 → 0.335
(which alone would carry deaths to 0.495 × 0.335/0.365 = 0.454); Ituri's post-mortem swab coverage of
death alerts fell **71.4% → 58.6%** with **108 bodies refused in six days**; and the community-death
share rose to **76.0%** in a way the swab data attribute to more deaths happening outside care rather
than to better capture there. Against that, North Kivu held **99.3%** swab coverage of its alerted
deaths and its bed over-saturation eased 128.2% → 115.0%. The 90% interval width narrows slightly to
0.375 (from 0.415) because the funnel's two admissible readings are now only 0.036 apart, but it
stays wider than the case interval because the level benchmark is a *case*-size statement and the
death rate is reached only through the CFR link and the (unidentified) funnel.
**Implied true cumulative deaths:** 3,175 / 0.435 = **≈7,300** (50%: 6,110–8,700;
90%: 4,885–11,545).

**Joint coherence check.** Implied true crude CFR at the anchor = 7,299 / 19,713 = **37.03%**;
un-censoring with the same factor used for the reported series (0.48077 / 0.548 = 0.87732) gives an
eventual true CFR of 37.03% / 0.87732 = **42.20%** — inside the labelled 25–51% BDBV band and in its
upper half, as the negligible-epicentre-vaccination / no-licensed-therapeutic / late-presentation
setting requires. At the 50% bounds: (r_C 0.280, r_D 0.365) → 36.88% crude ≈ 42.04% eventual;
(0.400, 0.520) → 36.98% ≈ 42.16%. At the joint extremes: (0.215, 0.275) → 37.59% ≈ 42.84%;
(0.510, 0.650) → 37.72% ≈ 43.00%. Every combination stays inside the benchmark band, so the two
metric distributions are mutually consistent as well as individually defensible.

---

## 6. Uganda — cases

| Signal | Arithmetic / value | Direction |
|---|---|---|
| **Known probable case excluded from the confirmed count** | WHO report 15 (data as of 23 August): **21 cases = 20 confirmed + 1 probable**. Confirmed-only reporting therefore captures at most 20 / 21 = **0.952** of cases already known to WHO | Down, small and *measured* |
| Test positivity | 20 / 3,525 = **0.56738% → 0.567%**. Compare DRC Ituri **17.33%** in the anchor week ⇒ ratio 17.33 / 0.56738 = **30.5 : 1**; against DRC's national crude anchor-week positivity the ratio is of the same order | Up, strong: testing volume far exceeds true burden ⇒ few symptomatic cases missed |
| Alert verification | **594 of 604** alerts verified = **98.34%** | Up, strong |
| Contact-listing depth | **831 contacts / 20 confirmed = 41.55 per case**; 821 completed 21 days; 0 active; WHO (19 July): all 836 identified contacts completed 21 days, during which **6** secondary cases were detected. DRC's comparable figure at the anchor is **3.616** ⇒ ratio 0.087 | Up, strong: the chain was reconstructed, not inferred |
| Outcome completeness | 2 deaths + 18 recoveries = **20 of 20** outcomes resolved ⇒ no censoring, no "lost" patients (DRC: 28.5% of cases carry no recorded outcome) | Up |
| **Outbreak closed by three institutions** | Last confirmed case **2026-06-21**; MoH declared it over **28 July**; **WHO declared the end of the outbreak on 25 August** (ECDC CDTR week 35); the IHR Emergency Committee **commended Uganda for rapid control** on 28 August; **WHO report 15 (23 August) records 38 consecutive days with no case and outbreak status "controlled"**. At the forecast_date **79 days** have passed with no reclassification, no new probable and no re-importation anywhere in the repo | Up: bounds any hidden chain to a small, mild one |
| Observed CFR vs benchmark, mechanistically explained | 2 / 20 = **10.0%** (WHO with probables 3 / 21 = 14.3%), far *below* the 25–51% BDBV band. Naively φ_r/φ_t = 0.10 / 0.43 = 0.23 would imply deaths reported ~4× worse than cases. Kaseya (7 August) attributes the DRC–Uganda gap to operational quality and states that **all Ugandan patients received remdesivir**; 15 of 20 cases were imported and detected at screening or contact follow-up | Deliberately down-weighted: the low CFR reflects case mix and treatment, not missing deaths. The residual mechanism it points at is the WHO probable death, carried into the **deaths** row |
| Residual importation leakage | 15 of 20 cases imported from a ~3×-undercounted DRC epidemic; **7** official PoEs carrying **4,357 mean daily / 30,500 mean weekly** passengers into Uganda; border closed from 27 May pushing movement to informal routes; documented defiance of the border-market closure at Mpondwe-Lhubiriha | Down, moderate: mild imported infections recovering at home in border districts would not appear |
| Declaration-basis and last-case-date discrepancies | Xinhua says the ministry justified an early declaration; ECDC dates the last case 21 June while the WHO IHR EC report of 28 August says "no new cases since 16 July" (the discharge date) | Widens the lower tail slightly, not the median |
| Data staleness | The MoH dashboard is unchanged in substance since 2026-07-21 and its metadata now reads "**Updated 42 days ago**"; WHO report 15 restates the totals as *historical* | Neutral on level, but a reason not to tighten much further |

**Chosen distribution — Uganda cases `reporting_rate`:** median **0.885**, 50% CI **[0.820, 0.942]**,
90% CI **[0.690, 0.972]** → factor median **1.13×**, 90% **1.03×–1.45×**.
Construction: true = 20 confirmed + 1 probable (≈85% likely a true case) + M unpresenting
mild/imported infections, with M median ≈ 1.75 and a 95th percentile ≈ 9.0;
20 / 0.885 = 22.60 ≈ 20 + 0.85 + 1.75. Nudged up by 0.005 from 0.880 and the tails tightened
marginally (0.680 → 0.690, 0.970 → 0.972, 0.815 → 0.820, 0.940 → 0.942): the authoritative anchor
advanced from 2 August to **23 August** (WHO report 15 restating the totals as historical with
outbreak status "controlled"), **79** rather than 72 days have now elapsed, and no reclassification,
new probable or re-importation appears anywhere in the refreshed repo.
**Not set to 1.0**: WHO's own count already exceeds the confirmed count by one case, so perfect
ascertainment is excluded by the data.
**Implied true cases:** 20 / 0.885 = **≈22.6** (50%: 21.2–24.4; 90%: 20.6–29.0).

---

## 7. Uganda — deaths

| Signal | Arithmetic / value | Direction |
|---|---|---|
| **Known probable death excluded from the confirmed count** | WHO report 15 (data as of 23 August): **3 deaths = 2 confirmed + 1 probable**, CFR 14.3% — stable across every WHO report from 30 May to 23 August. Africa CDC and the MoH dashboard report 2 (CFR 10.0%). Per the authority rule, WHO's classification governs ⇒ confirmed-only deaths capture **2 / 3 = 0.667** of the deaths *already known to WHO* | Down, large and **directly measured** — the dominant driver |
| Facility-based fatal cases | Both confirmed deaths occurred in care (the first died 15 May at a Kampala facility and was confirmed post-mortem); **no community-death stream was ever reported in Uganda**, in contrast to DRC's 76.0% this week | Up: no evidence of an unobserved fatal channel |
| Surveillance sensitivity for an unexplained VHF death | 594 / 604 alerts verified (98.3%); 5,465 travellers screened; four operational laboratories including mobile labs at Bwera (Kasese) and Arua City with <24 h turnaround; 3,525 persons tested for 20 cases | Up: an unexplained VHF death in a border district would very likely alert |
| Low observed CFR | 10.0% confirmed-only (14.3% with probables) vs the labelled 25–51% band; attributed in-repo to case mix and to **remdesivir for all patients** (Kaseya, 7 August), not to missing deaths | Read as "one fatal case sits in the probable bucket", which is precisely the measured 2/3 shortfall. Allowed to widen the lower tail rather than move the median |
| Closure | WHO report 15 (23 August) retains the totals as historical and adds no death; **WHO declared the outbreak over on 25 August**; 79 days elapsed at the forecast_date | Up: the count is final on the reported side |

**Chosen distribution — Uganda deaths `reporting_rate`:** median **0.667** (= 2/3, from the WHO
confirmed+probable count), 50% CI **[0.585, 0.808]**, 90% CI **[0.430, 0.952]** → factor median
**1.50×**, 90% **1.05×–2.33×**. The upper tail (0.952) covers the ~10% chance that the probable death
is ultimately a non-case; the lower tail (0.430, true ≈4.7 deaths) covers an additional undetected
fatal importation in a border district, made less likely by the 79 elapsed days and WHO's own
25 August end-of-outbreak declaration, but not excluded. Tails tightened marginally from
[0.420, 0.950] for that reason; the median is unchanged because the underlying 2-of-3 measurement is
unchanged.
**Implied true deaths:** 2 / 0.667 = **≈3.0** (50%: 2.48–3.42; 90%: 2.10–4.65).
**Implied Uganda true CFR** ≈ 3.0 / 22.6 = **13.3%**, still below the BDBV band — justified by the
case mix (early-detected importations, referral-hospital care, remdesivir for all patients, no
community transmission) rather than by missing deaths.

---

## 8. Why the countries and the metrics differ

* **DRC ≫ Uganda in both metrics** (2.99× vs 1.13× for cases; 2.30× vs 1.50× for deaths):
  DRC test positivity **17.3% in Ituri and 18.1% in North Kivu** against Uganda's **0.567%**
  (≈30 : 1); **3.62** contacts listed per case in DRC against **41.55** in Uganda, and **16–18%** of
  *expected* contacts ever identified in DRC against 836/836 fully followed in Uganda; **up to 80%**
  of DRC cases arising outside known contacts against a fully reconstructed Ugandan chain; **76.0%**
  of DRC confirmed deaths occurring outside designated treatment centres with **108 bodies refused
  post-mortem swabbing in six days** and Ituri swabbing only **58.6%** of its death alerts, against
  both Ugandan deaths occurring in care; **17–21 refusals of isolation per day** in Ituri and
  **2,809 refusals of screening at the crossings on 5 September**; one of Ituri's eleven strategic
  border crossings functioning without interruption; North Kivu's beds at 115.0% occupancy; South
  Kivu and Haut-Uélé transmitting nothing on some anchor-week days; a newly affected zone (Kayna) —
  with no Ugandan analogue.
* **DRC: deaths better ascertained than cases** (r_D 0.435 > r_C 0.335, ratio 1.30). Deaths are
  visible events actively swabbed post-mortem (North Kivu **99.3%** of alerted deaths, Ituri 58.6%,
  combined 72.0%) and about a quarter of them still occur inside treatment centres where capture is
  near-complete; mild and moderate survivors never present (1,548 recoveries against 3,175 deaths
  among 6,604 reported cases, with 1,881 cases carrying no recorded outcome). Quantified by the
  elevated apparent CFR: 48.1% crude / 54.8% censoring-adjusted against 29.0% crude in the
  frontline-worker cohort, 31.2% in Bunia, 28.3% in the best-ascertained zone of the heterogeneity
  preprint and the labelled 25–51% historical band ⇒ r_D/r_C ≈ 1.27–1.32 central. Independently
  endorsed institutionally: **WHO's IHR EC assessment uses mortality rather than cases as its growth
  indicator precisely because of "higher relative ascertainment of fatal outcomes"**. The gap is
  slightly *narrower* than last week (1.36 → 1.30) because the community death-capture channel
  deteriorated while case-finding improved.
* **Uganda: deaths *worse* ascertained than cases** (r_D 0.667 < r_C 0.885) — the reverse ordering,
  for a different, mechanical reason: WHO's count contains one probable death that the confirmed
  count omits (1 of 3 deaths = 33%) but only one probable case out of 21 (4.8%), while Uganda's
  living-case ascertainment is demonstrably near-complete (0.567% positivity, 98.3% alert
  verification, all 20 outcomes resolved, 41.55 contacts listed per case, all contacts closed out).
  Small denominators make one reclassification worth a third of the death count.

---

## 9. Implied corrected totals (context only — the CSV reports rates and factors)

| Country | Metric | Reported at anchor | Implied true (median) | 50% interval | 90% interval |
|---|---|---|---|---|---|
| DRC (2026-09-05) | cases | 6,604 | ≈19,710 | 16,510 – 23,590 | 12,950 – 30,720 |
| DRC (2026-09-05) | deaths | 3,175 | ≈7,300 | 6,110 – 8,700 | 4,885 – 11,545 |
| Uganda (2026-08-23) | cases | 20 | ≈22.6 | 21.2 – 24.4 | 20.6 – 29.0 |
| Uganda (2026-08-23) | deaths | 2 | ≈3.0 | 2.48 – 3.42 | 2.10 – 4.65 |

Implied DRC true crude CFR 37.0% (eventual ≈42.2%) — inside the labelled 25–51% BDBV band.

**Change vs the 2026-09-01 prior** (0.365 / 0.495 for DRC cases / deaths; 0.880 / 0.667 for Uganda):
DRC cases 0.365 → **0.335** (the **WHO Secretariat's 3–4× triangulation**, `confidence: high`, now
governs the level over the med-confidence Africa CDC 30–40% band, and **Africa CDC itself restated
3× on 2 September**; field signals split, with Ituri improving measurably — positivity 17.8% →
17.3% at 298 samples/day, follow-up 84.0% → 87.2%, marginal CFR 52.6% → 44.6%, the crude CFR turning
down for the first time — against North Kivu's positivity doubling to 18.1% on a caseload growing
117%/week, contacts per case 3.99 → 3.62, ring opening 43.5% → 39.9%, 17–21 isolation refusals/day
and US CDC's 2 September "uncontrolled expansion" assessment); DRC deaths 0.495 → **0.435**
(mechanically pulled by the case move to ~0.454, then further by Ituri's post-mortem swab coverage
falling **71.4% → 58.6%** with **108 refusals in six days** and by the community-death share rising
to **76.0%** for the *unfavourable* reason, so the funnel's admissible readings are now 0.406–0.442
and the constant-s reading is rejected); Uganda cases 0.880 → **0.885** and deaths **0.667**
unchanged, both with marginally tightened tails and the anchor advanced to **2026-08-23** on WHO
weekly report 15.

---

## 10. Main uncertainties

1. **The applied benchmarks.** (a) *WHO Secretariat 3–4× true epidemic size* — IHR Emergency
   Committee meeting report of 28 August 2026 (meeting 18 August; assessment period 17 May –
   12 August), in `data/web_research/flexible_summary.json`, `confidence: high`. It is the most
   authoritative statement in the repo but gives **no method detail beyond "triangulation across
   multiple methods and data sources"**, no interval, and its data cut is **24 days before the
   anchor**, over which reported cases rose from roughly 4,660 (12 Aug) to 6,604 (+42%) and several
   ascertainment indicators improved. (b) *Africa CDC 3× / 30–40% detected* — AP via ABC News,
   2 September, and AP via The Canadian Press, 21 August, both `confidence: med`, single quoted
   figures with no denominator or method. (c) *Historical BDBV CFR 25–51%* — Boatemaa, Osei &
   Forkuo, *BMC Infect Dis*, 9 July 2026, corroborated by *US CDC MMWR* 25–50%; only 23% of included
   studies were BDBV-specific and 42% had missing outcome data. These three are the dominant sources
   of systematic error, and (a) is doing most of the work in this round.
2. **Whether "true size of the epidemic" in the WHO statement means cases or cases-and-deaths.** It
   is read here as **cases**; if it also covered deaths, the DRC death reporting rate would sit near
   0.25–0.33 rather than 0.435, and r_D/r_C would collapse to ~1. Nothing in the repo resolves this,
   but the same report's separate remark that fatal outcomes have "higher relative ascertainment"
   argues for the cases-only reading.
3. **The two contact-tracing axes still point in opposite directions**, and a *third* conflict opened
   this week entirely inside DRC: Radio Okapi (3 Sep) reports North Kivu at 90% follow-up while the
   national compilation gives 83.3% two days later on a denominator 1,200 contacts larger. Which
   axis is diagnostic remains a judgement.
4. **Backfill vs permanent loss — the largest conceptual risk.** This estimate targets the
   *never-captured* fraction, but the observable gap at any instant mixes it with late reporting, and
   the level anchors are themselves instantaneous reported-vs-true statements.
5. **φ_r (censoring adjustment).** The 10-day death-lag choice is coarse; φ_r anywhere in
   [0.526, 0.576] is defensible, which moves r_D/r_C between ~1.22 and ~1.34 at φ_t = 0.43 and hence
   DRC deaths' median reporting rate between ~0.41 and ~0.45.
6. **Frontline-worker and best-zone CFRs as ascertainment references.** Health workers get earlier
   and better care and are younger, so part of their lower CFR is real prognosis, not completeness;
   the same applies to Bunia. Both therefore *overstate* r_D/r_C, which is why the central value
   (1.30) sits below the cohort- and zone-implied values (1.54–1.78).
7. **The funnel's identifiability, and which reading to take.** The bottom-up death funnel pins r_D
   only once one of s or c is assumed: constant-c gives 0.442, c falling with the measured swab
   coverage gives 0.406, and constant-s gives an implausible 0.810 and is rejected. Which of the two
   admissible readings is right depends on how much of the Ituri swab-coverage fall is a
   denominator effect (alerts up 10%) rather than lost capture.
8. **A rising community-death share is genuinely ambiguous.** Last week the swab data supported the
   "captured better" reading; this week they support the "occurring more" reading. The daily series
   remains volatile (73.9% on 3 September to 78.0% on 4 September, 75.4% on 31 August).
9. **North Kivu is the largest single source of directional risk.** Its positivity doubled to 18.1%
   on falling relative test coverage, its marginal CFR is 56.7% against Ituri's 40.0%, its beds are
   at 115.0%, and it acquired a new health zone (Kayna) at the anchor — yet it also swabs ~99% of
   its alerted deaths. If North Kivu's case ascertainment is materially worse than the national
   average implies, the DRC case rate belongs nearer the 0.28 lower-quartile bound.
10. **Uganda's probable case and death.** Uganda's entire death estimate hinges on one WHO-classified
    probable death that Africa CDC and the MoH do not count, on a base of two. If it is discarded as
    a non-case, Uganda's death reporting rate jumps to ≈0.95; that scenario is the 90% upper bound.
    The country's status is `ended` and WHO closed it on 25 August — these rows describe a **closed
    chain**, not current transmission.
11. **No serology anywhere in the repo.** Neither the asymptomatic/subclinical BDBV fraction nor any
    seroprevalence survey appears in these files, so "true cases" here means *true symptomatic
    infections meeting the case definition*, not true infections. A material asymptomatic fraction
    would push both countries' case reporting rates lower than stated.
12. **Residual series-quality defects.** The anchor-week rows of `DRC_numerical_data_daily.csv` are
    clean and independently corroborated by the INSP N°109–N°114 narratives and by two summation
    checks, and the 25 August death value has been corrected — but the suspected-case,
    suspected-death and suspects-under-investigation columns remain frozen at 4 August, 11 July and
    4 August respectively, so no probable/suspected pool can be tracked, and the 6 August row remains
    a parse artefact.
13. **Territory outside the reporting system is not separately priced.** South Kivu transmitted no
    alert data on 3 and 5 September; Haut-Uélé did not report on 1 and 3 September; Bas-Uélé
    published no PoE completeness indicator on 5 September; AFC/M23-administered areas of North Kivu
    run a parallel response. These hold a small share of the reported burden but plausibly a larger
    share of the unreported one.
14. **Mobility layers are structural, not observational.** The mirror is unchanged since 2026-07-27:
    IDP matrices stop at 2025-12-22, the March Flowminder "inflow" file is byte-identical to the
    outflow file, and **Kilo (7.35% of D+31 destinations) was dropped in canonicalisation** — a zone
    that has just re-activated. They support the *where* of under-observation and the scale of the
    Uganda-bound flow (4,357 daily / 30,500 weekly passengers over 7 PoEs) but cannot quantify a
    reporting rate. The epiforecasts BVDOutbreakSize nowcast is described in the repo but **no
    numerical output from it is present**, so it could not be used as an independent check.
15. **Vaccination has scaled but not where it matters.** 1,834 people vaccinated with Ervebo by
    3 September (Tshopo 1,375, Bas-Uélé 459), target extended to high-risk contacts — but none in
    Ituri or North Kivu, which hold 95.8% of the caseload, and Ervebo is a ZEBOV product used
    off-target. The true-CFR benchmark used here is still the no-vaccine one. If ring vaccination
    reaches the epicentre, φ_t will fall and r_D/r_C will rise in future rounds.

---

## 11. Self-check performed

* **Range:** `reporting_rate` ∈ (0,1] on all four (country × metric) distributions (0.215–0.972);
  `underreporting_rate` ∈ [0,1) (0.028–0.785); `underreporting_factor` ≥ 1 (1.03–4.65). ✔
* **Cross-quantity coherence**, all five quantiles per (country, metric):
  * DRC cases: 1−0.335=0.665; 1−0.400=0.600 (lo50); 1−0.280=0.720 (hi50); 1−0.510=0.490 (lo90);
    1−0.215=0.785 (hi90). 1/0.335=2.9851→2.99; 1/0.400=2.5000→2.50 (lo50); 1/0.280=3.5714→3.57
    (hi50); 1/0.510=1.9608→1.96 (lo90); 1/0.215=4.6512→4.65 (hi90). ✔
  * DRC deaths: 1−0.435=0.565; 1−0.520=0.480 (lo50); 1−0.365=0.635 (hi50); 1−0.650=0.350 (lo90);
    1−0.275=0.725 (hi90). 1/0.435=2.2989→2.30; 1/0.520=1.9231→1.92 (lo50); 1/0.365=2.7397→2.74
    (hi50); 1/0.650=1.5385→1.54 (lo90); 1/0.275=3.6364→3.64 (hi90). ✔
  * Uganda cases: 1−0.885=0.115; 1−0.942=0.058 (lo50); 1−0.820=0.180 (hi50); 1−0.972=0.028 (lo90);
    1−0.690=0.310 (hi90). 1/0.885=1.1299→1.13; 1/0.942=1.0616→1.06 (lo50); 1/0.820=1.2195→1.22
    (hi50); 1/0.972=1.0288→1.03 (lo90); 1/0.690=1.4493→1.45 (hi90). ✔
  * Uganda deaths: 1−0.667=0.333; 1−0.808=0.192 (lo50); 1−0.585=0.415 (hi50); 1−0.952=0.048 (lo90);
    1−0.430=0.570 (hi90). 1/0.667=1.4993→1.50; 1/0.808=1.2376→1.24 (lo50); 1/0.585=1.7094→1.71
    (hi50); 1/0.952=1.0504→1.05 (lo90); 1/0.430=2.3256→2.33 (hi90). ✔
    (all within 2-dp / 3-dp rounding; monotone transforms carried through so the upper tail of
    `reporting_rate` is the lower tail of the other two)
* **Ordering** `lo90 ≤ lo50 ≤ median ≤ hi50 ≤ hi90` verified row by row on all 12 rows. ✔
* **Per-country and per-metric differences justified from the data** (§8). ✔
* **6 rows per country** (3 quantities × 2 metrics), 12 rows total; header exactly
  `forecast_date,anchor_date,country,metric,quantity,median,lo50,hi50,lo90,hi90`; rates to 3 dp,
  factors to 2 dp; **no** `horizon` / `days_from_anchor` columns. ✔
* **Every figure traces to a file listed in §1.** ✔
