# Current underreporting nowcast — 2026 Bundibugyo virus disease outbreak (DR Congo, Uganda)

**forecast_date:** 2026-08-25 (from run context; no clock available)
**Output:** `/home/user/Ebola-Forecast-Claude-all-data/forecasts/underreporting/2026-08-25.csv`
**Prior companion:** `reasoning/2026-08-18_underreporting.md` + `forecasts/underreporting/2026-08-18.csv`
(read and used as a prior to compare against, **not** copied; every number below re-derived from the
refreshed repo files).

This is a **present-state nowcast keyed to `anchor_date`** of the *permanent* undercount — cases and
deaths that will never enter the confirmed counts. It is **not** a late-reporting backfill estimate
and **not** a 1–4-week forecast of counts, regime or spillover. There are no horizon columns.

---

## 1. Sources actually read this run (all in-repo)

| File | Used for |
|---|---|
| `data/processed/DRC_numerical_data_daily.csv` | DRC daily cumulative confirmed cases / deaths / recoveries, suspected cases, suspects in isolation and under investigation; series now runs to a row dated **2026-08-22**. |
| `data/processed/DRC_numerical_data_daily_metadata.json` | Provenance (INRB-UMIE/BDBV2026-Data mirror of INSP sitreps); clean GitHub series `latest_date` **2026-08-20** for cases / deaths / recoveries (5,375 / 2,557 / 1,167); `insp_fallback` for **2026-08-22** pointing to **SitRep N°0100 of 22-08-2026**; gap-fallback records for 2026-08-16, 08-18, 08-21 and 08-22 whose case / death / recovered fields are **column-scrambled** (see §2); suspected-case column frozen at 2026-08-04, suspected-death column frozen at 2026-07-11 (91). |
| `data/processed/uganda/numerical_data_uganda_cases.csv` | Uganda daily/cumulative confirmed cases 2026-05-15 → 2026-07-28; last new case 2026-06-21. |
| `data/processed/uganda/numerical_data_uganda_numerical_values.csv` | Uganda dashboard snapshots 2026-07-21 and **2026-07-28**: 20 confirmed, 2 deaths, 18 recoveries, 15 imported / 5 local, 831 contacts listed, 821 completed 21 days, 0 active, 604 alerts / 594 verified, 5,465 travellers screened; **persons tested revised 2,482 → 3,525** on the 28 July snapshot. |
| `data/processed/uganda/numerical_data_uganda_metadata.json` | `dashboard_as_of_date` **2026-07-28**, `dashboard_updated_relative` "**Updated 28 days ago**" (consistent with a 2026-08-25 run); `latest_total_persons_tested` **3,525**. |
| `data/spread-summaries/spread_summary.json` | DRC country record (status **active**, last confirmed case **2026-08-22**, INSP N°093–N°0100 and **WHO weekly external situation report 14, data as of 16 August**, Africa CDC brief No. 91); Uganda country record (status **ended**, MoH declared over 28 July 2026, WHO SitRep 12 with 20 confirmed + 1 probable / 2 confirmed + 1 probable); France (**ended**, 43 days clear at 16 August), Germany (medevac); province and zone records (Ituri, North Kivu, Haut-Uélé, Tshopo, Bas-Uélé, South Kivu, Bunia). |
| `data/context-summaries/context_summary.json` | Surveillance/data-quality records to **22 August**: pillar-reporting completeness gaps; alert funnel 16–22 August; contact follow-up 16–22 August; laboratory throughput/positivity 16–22 August; ring/IPC coverage 16–22 August; PoE/PoC functionality 16–22 August; harmonisation and the unallocated-death backlog to 20 August; health-worker cohort at 16 August; Bas-Uélé capacity and resistance 17–22 August; Tshopo logistics 15–20 August; security incidents 19–22 August. |
| `data/npi-summaries/npi_summary.json` | Alert management 21–22 August; contact follow-up 21–22 August; Ituri and North Kivu death alerts / post-mortem swabs / safe burials 16–22 August; laboratory sample counts and positives 21–22 August; bed capacity and occupancy 21–22 August; decontamination/ring coverage 21–22 August; PoE volumes 21–22 August. |
| `data/pharma-summaries/pharma_summary.json` | Bed capacity series 15–22 August (Ituri 991 → **965** beds, occupancy 54.7% at 22 August; North Kivu 206 beds at 81.1–99.5%; Haut-Uélé 130; Tshopo 12–14); WHO's 12 August national capacity assessment (**33 facilities, 1,184 active beds**); PARTNERS trial enrolment continuing across five sites; EBO-PEP continuing; **no vaccination data reported at any date up to the anchor**. |
| `data/web_research/other_findings_summary.json` | **NEW level benchmark: Africa CDC's Yap Boum, via AP/The Canadian Press News (21 August 2026), "only 30 to 40 percent of cases have been detected", i.e. ~3× the known size**; the older **WHO 2–4× / "more than double"**; contact-tracing-coverage discrepancy updated to **20 August** (AP 16% of expected contacts and <10% of cases from known contacts; Al Jazeera 24 August "30% in June to more than 85%"; DRC Ministry of Communication 85.5% on 20 August); WHO-vs-government count discrepancy; Uganda declaration-basis discrepancy; batch-reporting caveat; first **Ervebo consignment 16,250/16,520 doses arriving 21 August**; **AFC/M23 movement controls imposed 20–22 August** after two Lubero travellers tested positive in rebel-held territory; attacks on responders 17–19 August; unresolved Israel alert. |
| `data/web_research/effectiveness_summary.json` | Contact-tracing record (as above) with WHO/Radio Okapi surge of 100 epidemiologists + 500 community health agents, 19 August; **share of deaths outside treatment centres** record — 63% (two weeks to 30 July), 67% (week to 7 August), 74% (Ituri snapshot), **AP 97% for 17 August**, **RFI/PressAfrik 23 August ">60% cumulative"**; >4-day test turnaround and MSF "hundreds of samples awaiting analysis"; burial-capacity gaps; strike closures at Nizi/Kasenyi and pay protests spreading to Kisangani; Aru with no case for two weeks; mass antimalarial distribution from 14 August; 100-day assessment (21,000 community health workers trained, 3,000-bed target); Uganda containment incl. remdesivir for all patients. |
| `data/web_research/acceptance_summary.json` | Safe-burial refusal (updated with Al Jazeera 21 August and Euronews/Red Cross 24 August, two volunteers injured at a Haut-Uélé burial on 18 August); treatment-centre avoidance and late presentation (>60% of deaths in the community before care; families hiding sick relatives at home); clandestine burials; Butembo/Beni resistance; U-Report and Ground Truth Solutions surveys; Uganda border-market non-compliance; residual distrust of Uganda's MoH. |
| `data/web_research/flexible_summary.json` | **BDBV historical CFR benchmark 25–51%** (BMC Infect Dis scoping review) corroborated by **US CDC MMWR 25–50%**; CFR-measurement-heterogeneity preprint (zone crude CFRs 28.3–68.5%); detection-ceiling and ascertainment-artefact preprints; the 12 August medRxiv backcast placing transmission onset at 19 April 2026; long-run CFR trend preprint (~50%); test-positivity-as-ascertainment preprint; epiforecasts BVDOutbreakSize nowcast (existence only, **still no numerical output in the repo**). |
| `data/raw/bdbv2026_mobility_data/README_bdbv2026_mobility_data.md` | Mobility mirror unchanged (manifest `checked_at` 2026-07-27) and its coverage limits: IDP matrices end **2025-12-22**; March "inflow" file byte-identical to outflow; short-trip rows not origin-specific; **Kilo dropped in canonicalisation**; 7 Uganda-bound PoEs with **4,357 mean daily / 30,500 mean weekly** passengers; Flowminder D+31 shares Lita 21.55%, Nizi 16.33%, Bambu 11.98%, Nyankunde 6.8%, Tchomia 6.55% (Kilo 7.35% dropped). |

No external or remembered numbers are used. The three imported benchmarks (historical BDBV CFR band;
WHO 2–4× true-scale multiplier; Africa CDC 30–40% detection estimate) are **labelled as such** in
§3, §4 and §10, all taken from files in this repo, and all treated as uncertain.

---

## 2. Frame: countries in / out, and the anchors

**Included:**

* **Democratic Republic of the Congo** — `status: active` in `spread_summary.json`; last confirmed
  case **2026-08-22**; now **57 of 151 health zones (37.7%) and 246 of 3,104 health areas across six
  provinces** (Ituri 28/36, North Kivu 13/34, Haut-Uélé 6/13, Tshopo 7/23, South Kivu 1/34,
  Bas-Uélé 2/11). Two new health zones entered during the anchor week: **Viadana (Bas-Uélé)** on
  18 August and **Mutwanga (North Kivu)** on 21 August. WHO's weekly external situation report 14
  (data as of 16 August) calls it the **largest Bundibugyo virus disease outbreak ever recorded and
  the second-largest Ebola outbreak on record**, states that **transmission has not entered a clear
  declining phase**, and rates the risk of further internal spread as very high.
* **Uganda** — a genuine cross-border transmission chain (15 imported + 5 locally acquired per the
  MoH dashboard; WHO reports 6 secondary cases detected during contact follow-up), so **not** a
  medevac-only import and therefore **in**, per the run instruction. **Caveat carried forward:**
  Uganda's MoH **declared the outbreak over on 28 July 2026** (`spread_summary.json` status `ended`),
  WHO's report of 2 August records the full 42 days elapsed from 21 June, and WHO's report 14 states
  that at 16 August Uganda had **31 consecutive days without a new confirmed case** since the last
  patient was discharged on 16 July. At the forecast_date it is **65 days** since the last confirmed
  case (21 June → 25 August: 9 + 31 + 25). Uganda therefore has **no ongoing transmission**; the
  estimate below is the **final cumulative undercount of a closed chain**, retained because the run
  context names Uganda as a currently affected country. Readers must not read the Uganda rows as a
  statement about current transmission.

**Excluded, and why (single imported / medevac cases, no secondary transmission):**

* **France** — one imported case (an ALIMA intensive-care physician confirmed 24 June); status now
  **`ended`**: WHO report 14 records 43 consecutive days with no case since the 4 July discharge, all
  five flight contacts cleared, no secondary transmission.
* **Germany** — one US humanitarian worker infected in Bunia and **medically evacuated** to Frankfurt
  University Hospital; the record's own note says Germany does not appear in WHO's country summary
  table, and no secondary case is reported. Its `status: active` flag reflects the recency of the
  single import, not local transmission.
* **South Africa** — no laboratory-confirmed cases (NICD, 29 June, `flexible_summary.json`);
  preparedness only.
* **Israel** — Al Jazeera (11 August) reports a **suspected** imported case placed in isolation with
  results pending; no outlet in the repo reports an outcome. An unresolved alert, not a case.

**Anchor dates (as-of date of the latest reliable reported counts, per country):**

* **DRC — `anchor_date` = 2026-08-22**: **5,514** cumulative confirmed cases, **2,642** confirmed
  deaths (case fatality 47.9%), **1,200** recoveries. Source: **INSP situation report N°0100 for the
  reporting day of 22 August 2026** (55 new confirmed cases — Ituri 35, North Kivu 16, Haut-Uélé 4 —
  and 36 confirmed deaths of which 23 community deaths confirmed by post-mortem swab and 13 in
  treatment centres; one additional Haut-Uélé case added by data correction and not counted among the
  day's 55), as narrated in `spread_summary.json`, with the same sitrep URL recorded in the
  `insp_fallback` block of `DRC_numerical_data_daily_metadata.json`.
  *Series-quality reconciliation.* The numeric CSV is again column-scrambled at the tail. The
  **2026-08-21** row carries 2,606 in the *cases* column and 5,458 in the *recovered* column; the
  **2026-08-22** row carries 2,642 in the *cases* column and 1,200 in *recovered*; the
  **2026-08-18** row carries 5,208 cases with 2,476 in *recovered*; the **2026-08-16** row carries
  5,021 cases with 1,061 in *recovered* and no death value. The INSP narrative resolves all four:
  21 August = **5,458 / 2,606**; 22 August = **5,514 / 2,642**; 18 August = **5,208 / 2,476**;
  16 August = **5,021 / 2,378** with 1,061 recoveries (WHO independently records cumulative
  recoveries rising 869 on 9 August → **1,061** on 16 August, so the 1,061 is a genuine recovery
  value). The clean GitHub series (metadata `latest_date` 2026-08-20: **5,375 / 2,557 / 1,167**)
  matches the INSP narrative for 20 August exactly, which validates the reconciliation. The
  recoveries value of **1,200** for 22 August rests on a single fallback grid extraction and is used
  only for the resolved-outcome CFR, flagged as such. The earlier **2026-08-06** row (5 / 53 / 3 /
  4 / 2) remains a parse artefact, contradicted by INSP N°084's 4,120 / 1,887, and is excluded as
  before.
* **Uganda — `anchor_date` = 2026-08-02**: **20** confirmed cases and **2** confirmed deaths, from
  **WHO's weekly external situation report 12, data as of 2 August 2026** — still the latest
  *authoritative* as-of date for Ugandan counts in the repo. WHO reports 13 and 14 do not restate
  Uganda's counts (the country is closed and dropped from the country table), so the anchor does not
  move. The same report adds **1 probable case and 1 probable death** (21 cases, 3 deaths,
  CFR 14.3%). The MoH dashboard (as-of 2026-07-28) gives the identical confirmed 20 / 2 with 18
  recoveries, and Africa CDC briefs through **No. 83 (8 August)** restate 20 / 2 unchanged as
  historical continental totals. The two anchors are kept per-country.

**Reconciliation where in-repo sources disagree (rule: WHO / national MoH over aggregators):**

* **DRC counts.** INSP (national institute), WHO and Africa CDC agree exactly where they overlap:
  WHO report 14 and Africa CDC brief No. 91 both give **5,021 / 2,378** for 16 August, identical to
  INSP N°094. **INSP is used throughout** because it alone reaches the anchor date. Al Jazeera
  (24 August) reports "cases top 5,515" against INSP's 5,514 — a one-case rounding/lag difference,
  not a material discrepancy.
* **Community-death share.** AP via The Canadian Press News (21 August) states that **97%** of the
  deaths reported on 17 August occurred outside treatment centres. INSP N°095 for the same day
  records **29 community deaths and 13 deaths in treatment centres** (69.0%). Per the authority rule
  INSP governs; the AP figure is flagged as uncorroborated and is not used. RFI via PressAfrik
  (23 August) gives a cumulative ">60% outside, and often far from, treatment centres", which is
  consistent with the INSP daily series.
* **Contact-tracing coverage.** Four unreconciled measures are treated as distinct signals and never
  averaged: (a) share of *expected* contacts ever identified (AP, **21 August: 16%**; EconomieMatin
  3 August ~13,000 of ~130,000 ≈ 10%; STAT/AP "<9%"); (b) share of *listed* contacts seen (INSP
  **84.4% on 21 August**, 83.4% on 22 August, 85.5% on 20 August; DRC Ministry of Communication
  85.5% on 20 August; Al Jazeera 24 August ">85%, up from 30% in June"); (c) *depth* of listing
  (Kaseya: ~10 contacts per patient in DRC vs >40 in Uganda); (d) share of new cases arising
  **outside** monitored contacts (AP **21 August: less than 10% of cases come from known contacts**
  against a stated 90–95% control benchmark — a sharp worsening from the 60–70%-outside figure of
  mid-August; PBS/AP 20 August "spreading faster than it can be tracked").
* **Health-worker cohort.** WHO's consolidated data as of **16 August**: **155 confirmed infections,
  45 deaths**. Africa CDC's continental indicator for the same day: **158 cases**. WHO is used; the
  3-case divergence is treated as uncertainty, not signal.
* **Outbreak start date.** WHO (10 August) puts the start at February 2026 on genomic evidence; the
  12 August medRxiv backcast places transmission onset at 19 April 2026 (95% HDI 9–27 April) with
  only 4–13 circulating cases at the 5 May alert. As last week, treated as offsetting and priced into
  the tails, not into the median.

---

## 3. DRC — shared CFR structure (input to both metrics)

**Observed at the anchor (2026-08-22):**

1. **Crude CFR:** 2,642 / 5,514. 5,514 × 0.479 = 2,641.21; 2,642 − 2,641.21 = 0.79;
   0.79 / 5,514 = 0.000143 ⇒ **0.479143 → 47.91%** (INSP's own stated figure: 47.9%).
2. **Resolved-outcome CFR:** 2,642 + 1,200 = 3,842 resolved; 3,842 × 0.6876 = 2,641.8;
   0.2 / 3,842 = 0.00005 ⇒ 2,642 / 3,842 = **0.68766 → 68.77%**. Cases with no recorded outcome:
   5,514 − 3,842 = **1,672 (30.32%)**. Resolution completeness 3,842 / 5,514 = **69.68%**
   (up from 68.05% at the previous anchor).
3. **Trajectory of the crude CFR:** 46.6% (11 Aug) → 46.8 → 46.8 → 46.9 → 47.0 (15 Aug) → 47.4 →
   47.4 → 47.5 → 47.6 → 47.6 (20 Aug) → 47.7 → **47.9% (22 Aug)**. Still rising, ~0.13 pp/day, the
   same slope as the previous week. WHO attributes the rise to delayed detection, late presentation
   and the high community-death share — **not** to increased severity.
4. **Deaths added per case added since the previous anchor:** cases 4,945 → 5,514 = **+569**;
   deaths 2,325 → 2,642 = **+317**; 569 × 0.557 = 316.93, 0.07 / 569 = 0.00012 ⇒ 317 / 569 =
   **55.71%**, against 365 / 651 = **56.07%** for the previous week (8–15 August) — essentially flat
   and still far above the 47.9% cumulative level, the "detection ceiling" signature.
5. **WHO 21-day comparison (report 14, 27 July – 16 August):** **1,759** confirmed cases and
   **941** confirmed deaths, i.e. 941 / 1,759 = **53.50%** (1,759 × 0.535 = 941.1); against the
   preceding 21 days 1,759 − 121 = 1,638 cases and 941 − 25 = 916 deaths ⇒ 916 / 1,638 = **55.92%**.
   WHO's stated period-on-period growth is **+7.4% cases and +2.7% deaths**, a marked deceleration
   from report 12's +16.6% / +18.8% week-on-week.
6. **Provincial CFRs (WHO, 16 August):** Ituri **44.1%** (4,257 / 1,878) against North Kivu
   **70.5%** (607 / 428), Haut-Uélé **45.3%** (139 / 63), Tshopo **50.0%** (14 / 7). At zone level,
   **Bunia 31.4%** (1,279 / 402 at 22 August; 1,279 × 0.314 = 401.6). INSP reads such gaps as the
   mark of very late detection, not of differing severity.

**Censoring-adjusted CFR among *reported* cases (φ_r).** Deaths resolve faster than recoveries, so
47.91% is biased low and 68.77% biased high. With a ~10-day lag from confirmation to death
registration (cases on 12 August = 4,665, INSP N°090):

* 10-day lag: 2,642 / 4,665 → 4,665 × 0.566 = 2,640.4; 1.6 / 4,665 = 0.00034 ⇒ **0.5663**.
* 7-day lag: cases(15 Aug) = 4,945 → 2,642 / 4,945 = **0.5343**.
* 12-day lag: cases(10 Aug) = 4,449 → 2,642 / 4,449 = **0.5938**.
* 14-day lag: cases(8 Aug) = 4,294 → 2,642 / 4,294 = **0.6153**.

→ **φ_r ≈ 0.566**, bracketed by [0.479, 0.688] and, on defensible lag choices, **[0.534, 0.615]**.
(Down slightly from 0.574 last week: the case denominator grew faster than the death numerator over
the lag window even as the crude CFR kept rising.)

**Expected/true CFR (φ_t) — four references, all in-repo:**

* **(Labelled external benchmark)** Historical BDBV case-fatality range **25%–51%**, from the
  PRISMA-ScR scoping review of 4,379 records / 100 studies (Boatemaa, Osei & Forkuo, *BMC Infect
  Dis*, 9 July 2026) in `flexible_summary.json` (`confidence: high`), **independently corroborated in
  the same record by US CDC MMWR (11 June 2026) citing 25%–50% for the 2007 and 2012 BDBV
  outbreaks**. Treated as uncertain and as an outbreak-average band. With no licensed therapeutic or
  vaccine for BDBV in use at the anchor (the first Ervebo consignment only reached Kinshasa on
  21 August and `pharma_summary.json` records **no vaccination data at any date**), ~58% of confirmed
  deaths still occurring outside treatment centres, and PARTNERS/EBO-PEP enrolment at roughly 1–2% of
  confirmed cases, the **upper half** of the band is the relevant region: φ_t ≈ **0.43** central,
  0.35–0.51.
* **Best-ascertained in-repo subgroup — frontline health personnel:** WHO (16 August) **155 cases,
  45 deaths**; crude 45 / 155 = **0.29032** (155 × 0.29 = 44.95). The last resolved-outcome split for
  this cohort remains INSP's Ituri register at 5 August (141 cases: 71 recovered, 24 hospitalised,
  43 dead ⇒ resolved 43 / 114 = **0.3772**); no newer resolved breakdown exists in the repo.
* **Best-ascertained geography:** **Bunia**, the largest and best-resourced health zone,
  402 / 1,279 = **0.31431** at the anchor — up from 29.5% at 2 August, so even the best-ascertained
  zone is drifting.
* **Zone floor from the CFR-heterogeneity preprint** (30 July, data through 20 July): crude ratios
  **28.3%–68.5%** across the 14 zones with ≥20 cases, with greater mapped clinical-facility
  availability associated with lower reported fatality (OR 0.67, 0.48–0.96) and greater distance to
  the nearest hospital with higher reported fatality (1.46, 1.06–2.00), concluding that these ratios
  **index surveillance heterogeneity and ascertainment rather than biological severity**. The 28.3%
  floor is the best-ascertainment reference.

**Ratio of death- to case-reporting rates, r_D / r_C = φ_r / φ_t** (the censoring factor cancels,
because it applies to the reported and the true series alike):

| Reference for φ_t | Arithmetic | r_D / r_C |
|---|---|---|
| Benchmark band, upper limit 0.51 | 0.566 / 0.51 | **1.11** |
| Benchmark band, central 0.43 | 0.566 / 0.43 | **1.32** |
| Best-ascertained zone (Bunia), crude-to-crude | 0.47914 / 0.31431 | **1.52** |
| Benchmark band, lower region 0.35 | 0.566 / 0.35 | **1.62** |
| Frontline-worker cohort, crude-to-crude | 0.47914 / 0.29032 | **1.65** |
| Zone floor 0.283 (heterogeneity preprint), crude-to-crude | 0.47914 / 0.28300 | **1.69** |
| Frontline-worker cohort, resolved-to-resolved | 0.68766 / 0.37720 | **1.82** |

→ **r_D / r_C ≈ 1.37 central, 1.11–1.82 range** (down a shade from last week's 1.39, tracking the
fall in φ_r from 0.574 to 0.566). Direction: **deaths are ascertained better than cases** — the
classic Ebola signature of an elevated apparent CFR driven by missing mild and moderate survivors
(1,200 recoveries against 2,642 deaths among 5,514 reported cases, with 1,672 cases carrying no
recorded outcome). The frontline and best-zone references are deliberately held *above* the chosen
central value: health workers get earlier, better care and are younger, and low-CFR zones have better
access, so part of their lower CFR is real prognosis rather than completeness.

---

## 4. DRC — cases

**Level anchors (labelled external benchmarks, both in-repo).**

1. **NEW — Africa CDC, 21 August 2026.** `other_findings_summary.json`: AP copy carried by The
   Canadian Press News quotes **Africa CDC's Yap Boum saying only 30 to 40 per cent of cases have
   been detected**, which the wire says would mean the outbreak "could be three times the currently
   known size". Reporting_rate **0.30–0.40**, midpoint **0.35**, factor ~2.5×–3.3×. This is the most
   recent (one day before the anchor) and most specific quantification in the repo, and the record
   itself notes it is "broadly consistent with, but narrower than, the earlier WHO-attributed range".
2. **WHO, 22–25 July 2026.** STAT News/AP report **WHO estimating the true scale at two to four
   times official figures**; Al Jazeera reports the Director-General warning actual cases could be
   "more than double". Factor 2–4 → reporting_rate **0.25–0.50**. The record is `confidence: med` and
   flags the multiplier as unresolved between the two renderings; it is now a month old, over which
   reported counts have risen **90%** (2,905 on 22 July → 5,514 on 22 August).

The two overlap on **0.30–0.40** and jointly define the interval: the Africa CDC band sets the centre,
the WHO band widens the 50% region, and the signals below set the tails.

**Signals pointing down (worse ascertainment):**

| Signal | Arithmetic / value at or near the anchor | Direction, magnitude |
|---|---|---|
| **NEW — case origin collapsed** | AP/The Canadian Press (**21 August**): **less than 10% of cases are currently coming from known contacts**, against a stated 90–95% benchmark for a controlled outbreak. AP/PBS (20 August): the virus "is spreading faster than it can be tracked, with most new cases occurring outside monitored populations". The mid-August figure was 60–70% *outside* monitored contacts, i.e. 30–40% *from* contacts | Down, strong: the detection channel that finds cases *before* they present has all but stopped contributing |
| **NEW — two more health zones, and a rebel-administered zone** | **Viadana (Bas-Uélé)** newly affected 18 August, **Mutwanga (North Kivu)** 21 August ⇒ **57 of 151 zones**. Africanews/AP (20 August): the **AFC/M23 administration tightened movement controls** after two travellers from government-held Lubero tested positive **in a village under its control**, with a "rebel-established response team" — territory outside INSP's reporting system entirely, which had been declared "Ebola-free" by the same actors in late June | Down: new territory and a parallel, unreported response |
| **NEW — surveillance blackouts inside the reporting system** | On **22 August, eight of Ituri's health zones did not transmit their contact-follow-up data** (the province's contact base collapses from 13,629 on 21 August to 6,940 on 22 August) and no traveller count was available for Bas-Uélé; **Haut-Uélé transmitted no alert data at all on 19 August**; Haut-Uélé, Tshopo and Bas-Uélé are absent from the PoE table on 21–22 August; North Kivu IPC reporting covers **7 of 12 zones** on 19, 20 and 22 August | Down: the denominator itself is missing in patches |
| **NEW — escalating violence against responders** | 17 Aug: burial worker cut with a machete in Butembo; a **Ugandan Red Cross convoy attacked in Ituri** with two ambulances stoned; 18 Aug: two Red Cross volunteers injured at a Haut-Uélé burial; 19 Aug: **SDB team attacked at Kasanga-Tuha (Beni) leaving several injured and one probable death**, three volunteers attacked in Beni, team attacked at Mungamba (Irumu); **two ambulances burned at Aru**; 22 Aug: an Ituri response team **chased with machetes** during an attempted burial in Kilo | Down: sub-areas become effectively unsurveyed |
| Ring/IPC follow-up around confirmed cases remains very low | Ituri: 21/97 (21.6%) on 16 Aug, **7/152 (4.6%) on 17 Aug** (decontamination workers' strike), 19/74 (25.7%) on 18 Aug, 17/52 (32.7%) on 20 Aug, 21/80 (26.0%) on 21 Aug, 14/57 (24.6%) on 22 Aug ⇒ **99 of 512 = 19.3%** for the week, against 63/429 = 14.7% the previous week | Down in level, up in trend: still four of five confirmed cases with no ring opened |
| Contact-identification denominator | AP (21 August): tracing covers **16% of expected contacts**. Measured: INSP's listed base 23,492 on 21 August against EconomieMatin's ~130,000 expected ⇒ **18.1%** — the same order | Strongly down in level (used for the low tail), up in trend from ~10% |
| Contact-list *depth* | 23,492 / 5,458 = **4.30 contacts per confirmed case** (5,458 × 4.3 = 23,469) against Uganda's 831 / 20 = **41.55**, a ratio of **0.104** (was 4.93 and 0.119 last week). Caveat: the numerator is a stock of *active* contacts and the daily case count fell, so part of the decline is mechanical | Down: ~90% of the exposure network is still never enumerated |
| Alert-funnel yield fell | 22 August: **1,164 alerts**, 1,109 (95.3%) verified in the six provinces, **212 (19.1%) validated** as suspected cases, 198 (93.4%) investigated, 123 transferred. 21 August: 1,656 / 1,488 (89.9%) / 345 (23.2%) / 100% investigated / 191 transferred. The validated share has fallen from 24.1% (15 Aug) to 19.1–23.2%. Upstream, the burial pillar measured an Ituri alert *reporting* rate of only **40% (11 of 25)** on 15 July. Product 0.40 × 0.934 ≈ **0.37** as a crude per-event detection proxy | Mixed; supports a ~0.215 low tail |
| Extension-province blind spots | **Haut-Uélé** contact follow-up **56.6% (19 Aug) → 61.6% (20) → 65.2% (21) → 77.9% (22)**, one of 13 planned laboratories, no standard treatment centre in its six affected zones until 52 beds were assigned mid-week, PoE activation 28.9–36.4% with six control points silent for strike and stockout; **Tshopo** 22 of its planned PoEs only 17 activated with 57.1% completeness, 178 motorcycles missing against 200 required (16.0% availability), IPC blocked at Bafwasende for security on 22 August; **Bas-Uélé** contact follow-up 18.6% → 59.5%, no ambulance, no pre-positioned supportive medicines, resistance blocking decontamination at Buta on 21 and 22 August, and on 19 August its single death alert at Likati produced **neither a post-mortem swab nor a safe burial** | Down for the ~16% of the caseload outside Ituri |
| Abscondment from care | **14 patients absconded** from Ituri centres on 21 August; 8 escapes on 15 August | Down, small |
| Care-avoidance and concealment | UNICEF: essential-health-service use in Bunia, Mongbwalu, Nizi and Rwampara fell ~**42%** April→June; AFP fact-check: rumours have "pushed some families to hide sick relatives at home"; MSF: "many people remain home, too frightened to seek treatment"; a **Boma Mangbetu family refused hospitalisation on 20 August** on the grounds of poor care conditions; persistent rumours logged 20–21 August (Ebola tablets "infected" at Katwa, body bag "does not open the way to heaven" at Kyondo, "fabricated by the White man" in Tshopo, "the disease does not exist" at the Ituri/Tshopo/Haut-Uélé points of entry) | Down: the detection pathway for mild and moderate cases stays contracted |
| Point-of-entry screening yields almost nothing | 20 August: **303,830** people passed the monitored crossings, 98.6% screened, and **one** alert notified nationally. 21 August: 318,703 screened at 98.6%, ten alerts. 22 August: 246,466 at 97.6% | Down: mass screening is not a case-finding channel |
| Analysis-base and allocation completeness | Ituri treatment-centre deaths "**to be allocated**" by health zone: 84 (12 Aug) → 98 (13) → 130 (18) → **187 (19)** → **206 (20 Aug)**; a retrospective Tshopo case added on 19 August; a retrospective Haut-Uélé case added on 22 August; the national **suspected-death counter has been frozen at 91 since 11 July** and the suspected-case counter since 4 August | Down (documentation), and a caution on zone-level inference |
| Displacement / mobility | Ituri ~7 M people with ~13% displaced; Flowminder D+31 destination shares Lita 21.55%, Nizi 16.33%, Bambu 11.98%, Nyankunde 6.8%, Tchomia 6.55%, with **Kilo (7.35%) dropped in canonicalisation** — and Kilo is exactly where a burial team was chased with machetes on 22 August; IDP matrices stop **2025-12-22** | Down (structural, not directly quantifiable) |

**Signals pointing up (better ascertainment than the pessimists imply):**

* **Test positivity fell sharply on flat volume.** Ituri 16–22 August: 63/248 (16 Aug), 82/307 (18),
  63/344 (20), 62/389 (21), 35/173 (22) ⇒ **305 / 1,461 = 20.9%** (1,461 × 0.2088 = 305.1) against
  **319 / 1,157 = 27.6%** for 12–15 August, on essentially unchanged throughput (292/day vs 289/day).
  National, WHO for 16 August: **76 / 404 = 18.8%**, against 118/516 = 22.9% on 11 August. Lower
  positivity at constant volume means more tests per case found — the single clearest ascertainment
  improvement of the week.
* **Alerts per confirmed case rose.** Alert flow held at 1,067–1,840/day while daily confirmations
  fell from ~100 to 55–85, so alerts per confirmed case of the day rose from **17.1 (15 Aug)** to
  **20.0 (21 Aug)** and **21.2 (22 Aug)**; verification reached **95.3%** on 22 August, the best of
  the outbreak, and investigation of validated suspects was **100% on 21 August** and 93.4% on
  22 August.
* **Expected-contact coverage improved.** AP's own measure moved from "<9%" (22 July) and ~10%
  (3 August) to **16% (21 August)**; WHO records contacts under follow-up rising **16,183 (9 Aug) →
  19,630 (16 Aug), +21.3%**; INSP's listed base reached 24,332 on 17 August and 23,492 on 21 August.
* **Follow-up of listed contacts held near the national threshold**: 82.2% (16 Aug), 84.1% (17),
  84.0% (18), **85.5% (20)**, 84.4% (21), 83.4% (22, on a truncated base).
* **Isolation capacity is not binding in the epicentre.** WHO's 12 August national assessment:
  **33 operational treatment/transit facilities, 1,184 active beds**. Ituri **965 beds at 54.7%
  occupancy** (528 patients) on 22 August with 94 admissions and no abscondment that day;
  Haut-Uélé went from no standard centre to **130 beds at 55.4%**; Tshopo 14 beds. (North Kivu is the
  exception: 206 beds at 81.1–99.5% all week.)
* **Epidemic deceleration.** WHO report 14: the most recent 21 days carry **+7.4% cases and +2.7%
  deaths** over the preceding 21 days, against +16.6% / +18.8% a fortnight earlier; INSP's daily
  confirmations fell from a record 118 (11 Aug) to 55 (22 Aug). If true incidence is decelerating
  faster than detection, the reporting rate mechanically improves.
* **Response surge announced.** WHO (19 August): **100 additional epidemiologists and 500 community
  health agents** for contact tracing and active case-finding; the 100-day assessment reports
  **21,000 community health workers trained**; **21,000 mass antimalarial doses**-scale campaign
  continuing from 14 August to strip out the fever background. All too recent to show in the anchor.
* **Aru health zone** and seven others (Adja, Ariwara, Boga, Kambala, Goma, Rungu, Lubunga,
  Miti-Murhesa) reported no confirmed case in the 21 days to 16 August.

**Chosen distribution — DRC cases `reporting_rate`:** median **0.355**, 50% CI **[0.290, 0.440]**,
90% CI **[0.215, 0.560]** → factor median **2.82×**, 90% **1.79×–4.65×**.
Construction: the median sits at the midpoint of the fresh Africa CDC band (0.30–0.40 → 0.35),
nudged marginally up for the week's laboratory improvement, and inside the older WHO 2–4× band
(0.25–0.50). The 50% interval brackets the Africa CDC band generously; the lower tail carries the
detection-ceiling / 16%-of-expected-contacts / <10%-of-cases-from-contacts / M23-zone reading and the
upper tail the "positivity is falling and the epidemic is decelerating" reading. The median moves
**down** by 0.005 from last week's 0.360 for one traceable reason — the repo now contains a newer,
narrower and more specific detection estimate from Africa CDC whose midpoint is 0.35 — partly offset
by Ituri positivity falling 27.6% → 20.9% at constant throughput, alerts per case rising 17.1 → 21.2,
expected-contact coverage rising ~10% → 16% and ring coverage 14.7% → 19.3%. Against those, the share
of cases arising from known contacts collapsed to <10%, two new health zones and a rebel-administered
area entered, eight Ituri health zones stopped transmitting contact data, and responder attacks
escalated. The interval is **marginally narrower** than last week (0.345 vs 0.360 in rate space)
because two independent in-repo quantifications now overlap on the median.
**Implied true cumulative cases:** 5,514 / 0.355 = **≈15,530** (50%: 12,530–19,010;
90%: 9,850–25,650).

---

## 5. DRC — deaths

| Signal | Arithmetic / value | Direction, magnitude |
|---|---|---|
| **Direct in-repo audit of missed deaths** (INSP/AfroWHO, Mongbwalu, 1 Apr–14 May) | Retrospective review of 256 hospital records found **57 hospital deaths**; a meeting with five health-area nurses surfaced **45 further community deaths never notified** → 45 / 102 = **44.1% unnotified**, reporting rate 57 / 102 = **0.559** at that time | The single most direct measurement, but from the pre-scale-up phase; anchors the upper-mid region |
| **Community-death share fell again** | INSP daily community/total confirmed deaths, 16–22 August: 30/53, 29/42, 35/56, 23/40, 18/41, 27/49, 23/36 ⇒ **185 / 317 = 58.36%** (317 × 0.5836 = 185.0), against **228 / 362 = 63.0%** for 9–15 August. Decomposed: community deaths **32.6/day → 26.4/day (−19%)**; deaths inside treatment centres **19.1/day → 18.9/day (flat)**; total deaths 51.7/day → 45.3/day (−12.4%) against daily confirmations 93/day → 81.3/day (−12.6%) | **Ambiguous this week.** Unlike last week (facility deaths +54%), the facility stream is flat and the community stream fell — consistent either with fewer community deaths or with fewer of them being captured |
| **Post-mortem swab coverage of Ituri death alerts fell** | 17 Aug 58/85 = 68.2%; 18 Aug 56/103 = 54.4%; 19 Aug 62/82 = 75.6%; 20 Aug 45/82 = 54.9%; 21 Aug 60/93 = 64.5% (60 of 76 bodies actually handled = 78.9%) ⇒ **281 / 445 = 63.1%** (445 × 0.631 = 280.8) against **280 / 403 = 71.8%** for 9–14 August — a fall of **8.6 pp**. Daily swab failures: 15 (17 Aug), 6 (18), 13 (19), 15 (20), 16 (21), **12 (22)** | **Down**, and this is the mechanism that most directly maps to a lower community capture |
| **North Kivu's death channel stayed near-complete** | 18 Aug 53/54 swabbed (98.1%) with 56 safe burials; 20 Aug **44/44 (100%)**; 21 Aug 33/34 with 38 safe burials, one failure from resistance ⇒ **130 / 132 = 98.5%** | Up, locally |
| **Bas-Uélé and Haut-Uélé are the holes** | 19 Aug: the province's **single death alert at Likati general referral hospital produced neither a post-mortem swab nor a safe burial** because of family opposition; 17 Aug: a ring opened at Buta but no burial because **the body had been removed by relatives**; Haut-Uélé, 18 Aug: two Red Cross volunteers injured attempting a burial and two vehicles damaged during their evacuation | Down, locally severe |
| **Post-mortem swab / burial refusal — a standing INSP challenge** | Stated impact: "delayed confirmation and **under-estimation of cases**". Resistance to safe burials logged in Ituri at Nyankunde/Mongbwalu/Komanda/Aru/Nia-Nia (17 Aug), PK51/Bambu/Mangala/Komanda (18), Aru/Bambu/Rwampara/Nia-Nia/Tchomia/Mandima with a burial vehicle **stoned at Mungamba** (19), Bunia/Nizi/Mongbwalu/Fataki/Damas (20), and Bambu/Nyakunde/Rwampara/Aru/Fataki with a team **chased with machetes at Kilo** (22); in North Kivu at Katwa, Butembo, Kalunguta and Beni | Down: refused or unswabbed deaths become probable-or-discarded, never confirmed |
| Probable deaths excluded from confirmed counts | **56** potential probable cases under validation on 17 June across ten health zones; South Kivu carries **2 probable cases** with no location or date; the national cumulative *suspected deaths* series has been frozen at **91 since 11 July** and its GitHub file's `latest_date` is still 2026-07-11 | Down: a standing pool of true deaths outside the confirmed count whose own counter has stopped moving |
| Harmonisation asymmetry and allocation backlog | 22 July integration: deaths **+22.85%** vs cases +14.55%. WHO week to 26 July: **37.0%** of added deaths vs 32.4% of added cases came from retrospective reconciliation. At the anchor, **206 Ituri treatment-centre deaths remain unallocated** by health zone (84 on 12 August, 187 on 19 August) — a backlog growing faster than the caseload. INSP footnote since 25 May: "deaths among confirmed cases are underestimated because diagnostic confirmation is late" | Down at any instant, and a caution against pushing r_D much above r_C |
| CFR structure (§3) | r_D / r_C ≈ **1.37** (1.11–1.82) | Deaths better ascertained than cases, moderately |
| **Bottom-up funnel, recalibrated to the observed 58.4% community share** | Let s = true share of deaths occurring outside designated treatment/transit centres, c = capture there, 0.95 inside. r_D = s·c + (1−s)·0.95, and the *observed* confirmed share outside, s·c / r_D, must equal **0.5836** ⇒ s·c = 1.40154 × 0.95(1−s). **(a) Holding last week's implied community capture c = 0.391 fixed:** 0.391s = 1.33146(1−s) ⇒ 1.72246s = 1.33146 ⇒ s = **0.773**, r_D = 0.391(0.773) + 0.95(0.227) = 0.3022 + 0.2157 = **0.518**. **(b) Holding last week's implied s = 0.805 fixed:** B = 0.95 × 0.195 = 0.18525, A = 1.40154 × 0.18525 = 0.2596 ⇒ c = 0.2596/0.805 = **0.323** (capture *falls* from 0.391), r_D = **0.445** | Identifies r_D only up to one assumption. **Reading (b) has the direct empirical support this week** — Ituri swab coverage fell 71.8% → 63.1% and the facility death stream was flat — so the midpoint (0.518 + 0.445)/2 = **0.481** is taken rather than the constant-capture solution |
| Unquantified local claims | AP (21 August) asserting **97%** of 17 August's deaths were outside treatment centres, against INSP's 69% for the same day; Djugu sector chief reporting **>100 local deaths** not confirmed by authorities; ~100 deaths outside care structures in one week in **Mambasa**; Kigonze camp ~45 deaths since May with only 20 confirmed as Ebola; a **probable death** among those injured in the 19 August Kasanga-Tuha attack | Down; informed the lower tail only |

**Chosen distribution — DRC deaths `reporting_rate`:** median **0.485**, 50% CI **[0.405, 0.580]**,
90% CI **[0.300, 0.720]** → factor median **2.06×**, 90% **1.39×–3.33×**.
Two independent constructions land in the same place: the CFR link gives
1.37 × 0.355 = **0.486**, and the mid-point of the two funnel readings gives **0.481**. Cross-checked
against the Mongbwalu audit (0.559, early phase) on the high side and the refusal / Bas-Uélé /
frozen-probable-pool signals on the low side. Nudged **down** from last week's 0.500 because Ituri's
post-mortem swab coverage of death alerts fell **71.8% → 63.1%** with 12–16 swab failures a day,
because the facility death stream stopped growing (so the community share's fall no longer reads
unambiguously as migration into the near-fully-captured channel), and because the unallocated Ituri
treatment-centre death backlog grew 130 → **206**. Against this, North Kivu swabbed **98.5%** of its
death alerts and the community share itself fell 63.0% → 58.4%. Net a small downward move, and the
interval is left wide because the funnel is not identified without s.
**Implied true cumulative deaths:** 2,642 / 0.485 = **≈5,450** (50%: 4,555–6,525;
90%: 3,670–8,807).

**Joint coherence check.** Implied true crude CFR at the anchor = 5,447 / 15,532 = **35.07%**;
un-censoring with the same factor used for the reported series (0.47914 / 0.5663 = 0.84609) gives an
eventual true CFR of 35.07% / 0.84609 = **41.4%** — inside the labelled 25–51% BDBV band and in its
upper half, as the no-vaccine / no-therapeutic / late-presentation setting requires. At the joint
extremes: (r_C 0.215, r_D 0.300) → 8,807 / 25,646 = 34.3% crude ≈ 40.6% eventual;
(r_C 0.560, r_D 0.720) → 3,669 / 9,846 = 37.3% crude ≈ 44.1% eventual. At the 50% bounds:
(0.290, 0.405) → 34.3% ≈ 40.6%; (0.440, 0.580) → 36.3% ≈ 43.0%. Every combination stays inside the
benchmark band, so the two metric distributions are mutually consistent as well as individually
defensible. Implied r_D / r_C = 0.485 / 0.355 = **1.366**, matching the 1.37 target within rounding.

---

## 6. Uganda — cases

| Signal | Arithmetic / value | Direction |
|---|---|---|
| **Known probable case excluded from the confirmed count** | WHO SitRep 12 (data as of 2 August): **21 cases = 20 confirmed + 1 probable**. Confirmed-only reporting therefore captures at most 20 / 21 = **0.952** of cases already known to WHO | Down, small and *measured* |
| Test positivity, on a **revised and larger** denominator | The MoH dashboard's persons-tested figure for the 28 July snapshot was revised from 2,482 to **3,525**, so positivity is now 20 / 3,525 = **0.5674%** (was 0.806%; 1.2% at 1,787 samples on 2 July; 0.89% at 2,242 on 13 July). Compare DRC national **18.8%** (WHO, 16 August) ⇒ ratio 18.81 / 0.5674 ≈ **33 : 1**, or **37 : 1** against Ituri's 20.9% | Up, strong: testing volume far exceeds true burden ⇒ few symptomatic cases missed |
| Alert verification | **594 of 604** alerts verified = **98.34%** | Up, strong |
| Contact-listing depth | **831 contacts / 20 confirmed = 41.55 per case**; 821 completed 21 days; 0 active; WHO (19 July): all **836** identified contacts completed 21 days, during which **6** secondary cases were detected. Kaseya (7 August) independently endorses ">40 per patient in Uganda" against ~10 in DRC | Up, strong: the chain was reconstructed, not inferred |
| Outcome completeness | 2 deaths + 18 recoveries = **20 of 20** outcomes resolved ⇒ no censoring, no "lost" patients | Up |
| Outbreak closed and staying closed | Last confirmed case **2026-06-21**; MoH declared the outbreak over **28 July**; WHO's 2 August report records the full 42 days elapsed; **WHO report 14 (16 August) records 31 consecutive days with no case since the 16 July discharge and all contacts cleared**; at the forecast_date **65 days** have passed with no reclassification, no new probable and no re-importation reported | Up: bounds any hidden chain to a small, mild one |
| Observed CFR vs benchmark, mechanistically explained | 2 / 20 = **10.0%** (WHO with probables 3 / 21 = 14.3%), far *below* the 25–51% BDBV band. Naively φ_r/φ_t = 0.10 / 0.43 = 0.23 would imply deaths reported ~4× worse than cases. Kaseya (7 August) attributes the DRC–Uganda gap to operational quality and states that **all Ugandan patients received remdesivir**; 15 of 20 cases were imported and detected at screening or contact follow-up and treated at Mulago | Deliberately down-weighted: the low CFR reflects case mix and treatment, not missing deaths. The residual mechanism it points at is exactly the WHO probable death, carried into the **deaths** row |
| Residual importation leakage | 15 of 20 cases imported from a ~2.8×-undercounted DRC epidemic; **7** official PoEs carrying **4,357 mean daily / 30,500 mean weekly** passengers into Uganda; border closed from 27 May pushing movement to informal routes; documented defiance of the border-market closure at Mpondwe-Lhubiriha; WHO (16 August) still names Uganda, South Sudan and the Central African Republic as at particularly high importation risk; a Ugandan clinical team was working at Butembo's Kitatumba treatment centre on 16–18 August | Down, moderate: mild imported infections recovering at home in border districts would not appear |
| Declaration-basis discrepancy | Xinhua says the ministry justified an **early** declaration; Al Jazeera says the full 42 days were completed from 16 June; Matooke Republic implied ~27 August. WHO's 2 August report independently records 42 days elapsed from 21 June, which largely settles it | Widens the lower tail slightly, not the median |
| Data staleness | The MoH dashboard is unchanged in substance since 2026-07-21 and its metadata now reads "**Updated 28 days ago**"; WHO reports 13 and 14 no longer carry a Uganda country row | Neutral on level, but a reason not to tighten much further |

**Chosen distribution — Uganda cases `reporting_rate`:** median **0.875**, 50% CI **[0.805, 0.935]**,
90% CI **[0.665, 0.968]** → factor median **1.14×**, 90% **1.03×–1.50×**.
Construction: true = 20 confirmed + 1 probable (≈85% likely a true case) + M unpresenting
mild/imported infections, with M median ≈ 2 and a 95th percentile ≈ 10; 20 / 0.875 = 22.86 ≈
20 + 0.85 + 2.0. Nudged up marginally from 0.870 and the tails tightened slightly (lower tail
0.650 → 0.665, upper 0.965 → 0.968): **65 days** have now passed since the last confirmed case,
28 days since the declaration with no reversal, WHO independently confirmed the clear interval on
16 August, and the persons-tested denominator was revised **up 42%** (2,482 → 3,525), cutting
positivity to 0.567%. **Not set to 1.0**: WHO's own count already exceeds the confirmed count by one
case, so perfect ascertainment is excluded by the data.
**Implied true cases:** 20 / 0.875 = **≈22.9** (50%: 21.4–24.8; 90%: 20.7–30.1).

---

## 7. Uganda — deaths

| Signal | Arithmetic / value | Direction |
|---|---|---|
| **Known probable death excluded from the confirmed count** | WHO SitRep 12 (data as of 2 August): **3 deaths = 2 confirmed + 1 probable**, CFR 14.3% — stable across every WHO report from 30 May to 2 August. Africa CDC and the MoH dashboard report 2 (CFR 10.0%). Per the authority rule, WHO's classification governs ⇒ confirmed-only deaths capture **2 / 3 = 0.667** of the deaths *already known to WHO* | Down, large and **directly measured** — the dominant driver |
| Facility-based fatal cases | Both confirmed deaths occurred in care (the first died 15 May at a Kampala facility and was confirmed post-mortem); **no community-death stream was ever reported in Uganda**, in contrast to DRC's ~58% | Up: no evidence of an unobserved fatal channel |
| Surveillance sensitivity for an unexplained VHF death | 594 / 604 alerts verified (98.3%); 5,465 travellers screened; four operational laboratories including mobile labs at Bwera (Kasese) and Arua City with <24 h turnaround; 3,525 persons tested for 20 cases | Up: an unexplained VHF death in a border district would very likely alert |
| Low observed CFR | 10.0% confirmed-only (14.3% with probables) vs the labelled 25–51% band; attributed in-repo to case mix and to **remdesivir for all patients** (Kaseya, 7 August), not to missing deaths | Read as "one fatal case sits in the probable bucket", which is precisely the measured 2/3 shortfall. Allowed to widen the lower tail rather than move the median |
| Closure | Cumulative figures retained unchanged in Africa CDC briefs 74–83 (30 July → 8 August) as historical totals; WHO's 2 August report adds no death and reports 13–14 carry no Uganda row; 65 days elapsed at the forecast_date | Up: the count is final on the reported side |

**Chosen distribution — Uganda deaths `reporting_rate`:** median **0.667** (= 2/3, from the WHO
confirmed+probable count), 50% CI **[0.575, 0.800]**, 90% CI **[0.410, 0.948]** → factor median
**1.50×**, 90% **1.05×–2.44×**. The upper tail (0.948) covers the ~10% chance that the probable death
is ultimately a non-case; the lower tail (0.410, true ≈5 deaths) covers an additional undetected
fatal importation in a border district, made less likely by the 65 elapsed days, WHO's 16 August
re-confirmation and the remdesivir explanation for the low CFR, but not excluded. Tails tightened
marginally from [0.400, 0.945].
**Implied true deaths:** 2 / 0.667 = **≈3.0** (50%: 2.50–3.48; 90%: 2.11–4.88).
**Implied Uganda true CFR** ≈ 3.0 / 22.9 = **13.1%**, still below the BDBV band — justified by the
case mix (early-detected importations, referral-hospital care, remdesivir for all patients, no
community transmission) rather than by missing deaths.

---

## 8. Why the countries and the metrics differ

* **DRC ≫ Uganda in both metrics** (2.82× vs 1.14× for cases; 2.06× vs 1.50× for deaths):
  DRC test positivity 18.8% national / 20.9% Ituri vs Uganda 0.567% (33–37 : 1); **4.30** contacts
  listed per case in DRC vs **41.55** in Uganda, and **16%** of *expected* contacts ever identified
  in DRC vs 836/836 contacts fully followed in Uganda; **less than 10%** of DRC cases arising from
  known contacts vs a fully reconstructed Ugandan chain; **58.4%** of DRC confirmed deaths occurring
  outside designated treatment centres with post-mortem swab and burial refusal a standing daily
  challenge (Ituri swabbed only 63.1% of its death alerts, a Bas-Uélé death alert produced neither
  swab nor burial, a team was chased with machetes at Kilo) vs both Ugandan deaths occurring in care;
  a 42% fall in essential-health-service use in the DRC hotspots; ring coverage of 19.3% in Ituri;
  two new health zones and an M23-administered area running a parallel unreported response; and
  escalating attacks on responders — with no Ugandan analogue.
* **DRC: deaths better ascertained than cases** (r_D 0.485 > r_C 0.355, ratio 1.37). Deaths are
  visible events actively swabbed post-mortem (North Kivu 98.5% of death alerts over 18–21 August,
  Ituri 63.1%) and roughly 42% of them now occur inside treatment centres where capture is
  near-complete; mild and moderate survivors never present (1,200 recoveries against 2,642 deaths
  among 5,514 reported cases, with 1,672 cases carrying no recorded outcome at all). Quantified by
  the elevated apparent CFR: 47.9% crude / 56.6% censoring-adjusted against 29.0% crude in the
  frontline-worker cohort, 31.4% in Bunia, 28.3% in the best-ascertained zone of the heterogeneity
  preprint and the labelled 25–51% historical band ⇒ r_D/r_C ≈ 1.37.
* **Uganda: deaths *worse* ascertained than cases** (r_D 0.667 < r_C 0.875) — the reverse ordering,
  for a different, mechanical reason: WHO's count contains one probable death that the confirmed
  count omits (1 of 3 deaths = 33%) but only one probable case out of 21 (4.8%), while Uganda's
  living-case ascertainment is demonstrably near-complete (0.567% positivity, 98.3% alert
  verification, all 20 outcomes resolved, 41.55 contacts listed per case, all contacts closed out).
  Small denominators make one reclassification worth a third of the death count.

---

## 9. Implied corrected totals (context only — the CSV reports rates and factors)

| Country | Metric | Reported at anchor | Implied true (median) | 50% interval | 90% interval |
|---|---|---|---|---|---|
| DRC (2026-08-22) | cases | 5,514 | ≈15,530 | 12,530 – 19,010 | 9,850 – 25,650 |
| DRC (2026-08-22) | deaths | 2,642 | ≈5,450 | 4,555 – 6,525 | 3,670 – 8,807 |
| Uganda (2026-08-02) | cases | 20 | ≈22.9 | 21.4 – 24.8 | 20.7 – 30.1 |
| Uganda (2026-08-02) | deaths | 2 | ≈3.0 | 2.50 – 3.48 | 2.11 – 4.88 |

Implied DRC true crude CFR 35.1% (eventual ≈41.4%) — inside the labelled 25–51% BDBV band.

**Change vs the 2026-08-18 prior** (0.360 / 0.500 for DRC cases / deaths; 0.870 / 0.667 for Uganda):
DRC cases 0.360 → **0.355** (the repo now contains a newer, narrower Africa CDC detection estimate of
30–40% whose midpoint is 0.35; the share of cases from known contacts fell below 10%; two new health
zones and an M23-administered area were added; eight Ituri health zones stopped transmitting contact
data — against Ituri test positivity falling 27.6% → 20.9% at constant throughput, alerts per case
17.1 → 21.2, expected-contact coverage ~10% → 16%, ring coverage 14.7% → 19.3% and a WHO-measured
deceleration to +7.4% cases per 21 days); DRC deaths 0.500 → **0.485** (Ituri post-mortem swab
coverage of death alerts fell 71.8% → 63.1%, the intra-treatment-centre death stream stopped growing
so the fall in the community share from 63.0% to 58.4% no longer reads unambiguously as migration
into the captured channel, and the unallocated Ituri death backlog grew 130 → 206; the funnel
midpoint moves 0.500 → 0.481 and the CFR link to 1.37 × 0.355 = 0.486); Uganda cases 0.870 →
**0.875** with tails tightened to [0.665, 0.968] (65 zero-case days, WHO's 16 August re-confirmation,
persons tested revised up 42% to 3,525 so positivity falls to 0.567%); Uganda deaths **0.667**
unchanged with tails tightened to [0.410, 0.948].

---

## 10. Main uncertainties

1. **The applied benchmarks.** (a) *Historical BDBV CFR 25–51%* — Boatemaa, Osei & Forkuo,
   *BMC Infect Dis*, 9 July 2026, in `data/web_research/flexible_summary.json`, corroborated in the
   same record by *US CDC MMWR* (11 June 2026) citing 25–50% for the 2007 and 2012 BDBV outbreaks.
   The review notes only 23% of included studies were BDBV-specific and 42% had missing outcome data,
   so the band is wide and weakly determined; a separate Research Square preprint suggests recent
   Ebola CFRs around 50%, which if applied would *raise* φ_t and *lower* r_D/r_C. (b) *Africa CDC
   30–40% of cases detected* — Yap Boum via AP/The Canadian Press News, 21 August 2026, in
   `other_findings_summary.json` (`confidence: med`). It is a single quoted figure reaching the repo
   through a wire service, not an Africa CDC document, and no denominator or method is stated.
   (c) *WHO true scale 2–4× / "more than double"* — STAT News/AP 22 July and Al Jazeera 25 July, same
   file, explicitly flagged as unresolved between the two renderings and now a month old. These three
   are the dominant sources of systematic error here.
2. **The two contact-tracing axes point in opposite directions and both moved this week.** AP
   (21 August) reports coverage of *expected* contacts improving to 16% while the share of cases
   arising from *known* contacts fell below 10%; Al Jazeera (24 August) reports tracing "improved
   from 30% in June to more than 85%"; the DRC government reports 85.5%. The repo's own record calls
   the spread "a factor of five on the same metric family" and flags it unresolved. Which axis is
   diagnostic of ascertainment is a judgement, not a measurement.
3. **Backfill vs permanent loss — the largest conceptual risk.** WHO quantified the backfill for the
   week to 26 July (**272 of 839 added cases, 32.4%, and 174 of 470 added deaths, 37.0%**). This
   estimate targets the *never-captured* fraction, but the observable gap at any instant mixes the
   two, and the level anchors are themselves instantaneous reported-vs-true statements. The boundary
   is not observable in this repo.
4. **φ_r (censoring adjustment).** The 10-day death-lag choice is coarse; φ_r anywhere in
   [0.534, 0.615] is defensible, which moves r_D/r_C between ~1.24 and ~1.43 at φ_t = 0.43 and hence
   DRC deaths' median reporting rate between ~0.44 and ~0.51.
5. **Frontline-worker and best-zone CFRs as ascertainment references.** Health workers get earlier and
   better care and are younger, so part of their lower CFR is real prognosis, not completeness; the
   same applies to Bunia. Both therefore *overstate* r_D/r_C to an unknown degree — the reason the
   central value (1.37) sits below the cohort- and zone-implied values (1.52–1.82). The cohort is also
   internally inconsistent in the sources (WHO 155/45 vs Africa CDC 158 at 16 August), and the last
   *resolved-outcome* breakdown for it is from 5 August.
6. **The funnel's identifiability, and which reading to take.** The bottom-up death funnel pins r_D
   only once one of s (true share of deaths outside designated centres) or c (capture there) is
   assumed: constant-c gives r_D 0.518, constant-s gives 0.445. This run takes the midpoint because
   the week's evidence is split — Ituri swab coverage fell (favouring the constant-s / falling-capture
   reading) while North Kivu swabbed 98.5% and the facility death stream held (favouring neither
   strongly). Hence the deliberately wide 90% interval (0.300–0.720).
7. **A falling community-death share is genuinely ambiguous.** It can mean more fatal cases reaching
   care or the community stream being missed rather than swabbed. Last week's decomposition supported
   the first reading (facility deaths +54%); this week it does not (facility deaths flat, community
   deaths −19%, swab coverage −8.6 pp), which is why the death median moved down rather than up. The
   daily series remains volatile (43.9% to 69.0% within the anchor week).
8. **The AP 97%-of-deaths-outside-treatment-centres claim for 17 August** contradicts INSP's own
   29/42 = 69.0% for the same day by 28 percentage points. It was set aside under the authority rule,
   but if it is right about a different, wider denominator (e.g. all suspected deaths rather than
   confirmed), the DRC death reporting rate would sit materially below 0.485.
9. **Uganda's probable case and death.** Uganda's entire death estimate hinges on one WHO-classified
   probable death that Africa CDC and the MoH do not count, on a base of two. If it is ultimately
   discarded as a non-case, Uganda's death reporting rate jumps to ≈0.95; that scenario is the 90%
   upper bound. WHO reports 13 and 14 no longer carry a Uganda row, so the anchor's *content* is more
   than three weeks old, and the country's status is `ended` — these rows describe a closed chain,
   not current transmission. The unexplained upward revision of the persons-tested figure
   (2,482 → 3,525) on a snapshot labelled "as of 28 July" is itself a small data-quality flag.
10. **No serology anywhere in the repo.** Neither the asymptomatic/subclinical BDBV fraction nor any
    seroprevalence survey appears in these files, so "true cases" here means *true symptomatic
    infections meeting the case definition*, not true infections. A material asymptomatic fraction
    would push both countries' case reporting rates lower than stated.
11. **Series-quality defects in the primary numeric file.** The 16, 18, 21 and 22 August rows of
    `DRC_numerical_data_daily.csv` are column-scrambled, the 6 August row is a parse artefact, the
    suspected-case and suspected-death columns stopped updating on 4 August and 11 July respectively,
    and the recoveries value for the anchor (1,200) rests on a single fallback grid extraction. Only
    the cases and deaths at the anchor are corroborated by an independent narrative (INSP N°0100 via
    `spread_summary.json`), and only those two are used for levels; the recoveries value affects only
    the resolved-outcome CFR, which is used as a bound, not as the estimator.
12. **Territory outside the reporting system is not separately priced.** The AFC/M23-administered
    areas of North Kivu run their own "response team" and had declared themselves Ebola-free in late
    June, yet two Lubero travellers tested positive in a village under their control around
    20 August. Tshopo, Haut-Uélé and Bas-Uélé also transmit partially or not at all on several days
    of the anchor week. These areas hold a small share of the reported burden but plausibly a larger
    share of the unreported one; the national estimate averages over them.
13. **Mobility layers are structural, not observational, for ascertainment.** The mirror is unchanged
    since 2026-07-27: IDP matrices stop at 2025-12-22, the March Flowminder "inflow" file is
    byte-identical to the outflow file, the short-trip matrices repeat one cohort-level profile per
    origin, and Kilo (7.35% at D+31) was dropped in canonicalisation — the same Kilo where a burial
    team was chased with machetes on 22 August. They support the *where* of under-observation and the
    scale of the Uganda-bound flow (4,357 daily / 30,500 weekly passengers over 7 PoEs) but cannot
    quantify a reporting rate. The epiforecasts BVDOutbreakSize Bayesian nowcast is described in the
    repo but **no numerical output from it is present**, so it could not be used as an independent
    check.
14. **Vaccination has begun but not at the anchor.** The first Ervebo consignment (16,250 or 16,520
    doses, sources differ) reached Kinshasa on 21 August and `pharma_summary.json` records no
    vaccination data at any date, so the true-CFR benchmark used here is the no-vaccine one. If ring
    vaccination scales, φ_t will fall and r_D/r_C will rise in future rounds.

---

## 11. Self-check performed

* **Range:** `reporting_rate` ∈ (0,1] on all four (country × metric) distributions (0.215–0.968);
  `underreporting_rate` ∈ [0,1) (0.032–0.785); `underreporting_factor` ≥ 1 (1.03–4.65). ✔
* **Cross-quantity coherence**, all five quantiles per (country, metric):
  * DRC cases: 1−0.355=0.645; 1−0.440=0.560 (lo50); 1−0.290=0.710 (hi50); 1−0.560=0.440 (lo90);
    1−0.215=0.785 (hi90). 1/0.355=2.8169→2.82; 1/0.440=2.2727→2.27 (lo50); 1/0.290=3.4483→3.45
    (hi50); 1/0.560=1.7857→1.79 (lo90); 1/0.215=4.6512→4.65 (hi90). ✔
  * DRC deaths: 1−0.485=0.515; 1−0.580=0.420 (lo50); 1−0.405=0.595 (hi50); 1−0.720=0.280 (lo90);
    1−0.300=0.700 (hi90). 1/0.485=2.0619→2.06; 1/0.580=1.7241→1.72 (lo50); 1/0.405=2.4691→2.47
    (hi50); 1/0.720=1.3889→1.39 (lo90); 1/0.300=3.3333→3.33 (hi90). ✔
  * Uganda cases: 1−0.875=0.125; 1−0.935=0.065 (lo50); 1−0.805=0.195 (hi50); 1−0.968=0.032 (lo90);
    1−0.665=0.335 (hi90). 1/0.875=1.1429→1.14; 1/0.935=1.0695→1.07 (lo50); 1/0.805=1.2422→1.24
    (hi50); 1/0.968=1.0331→1.03 (lo90); 1/0.665=1.5038→1.50 (hi90). ✔
  * Uganda deaths: 1−0.667=0.333; 1−0.800=0.200 (lo50); 1−0.575=0.425 (hi50); 1−0.948=0.052 (lo90);
    1−0.410=0.590 (hi90). 1/0.667=1.4993→1.50; 1/0.800=1.2500→1.25 (lo50); 1/0.575=1.7391→1.74
    (hi50); 1/0.948=1.0549→1.05 (lo90); 1/0.410=2.4390→2.44 (hi90). ✔
    (all within 2-dp / 3-dp rounding; monotone transforms carried through so the upper tail of
    `reporting_rate` is the lower tail of the other two)
* **Ordering** `lo90 ≤ lo50 ≤ median ≤ hi50 ≤ hi90` verified row by row on all 12 rows. ✔
* **Per-country and per-metric differences justified from the data** (§8). ✔
* **6 rows per country** (3 quantities × 2 metrics), 12 rows total; header exactly
  `forecast_date,anchor_date,country,metric,quantity,median,lo50,hi50,lo90,hi90`; rates to 3 dp,
  factors to 2 dp; **no** `horizon` / `days_from_anchor` columns. ✔
* **Every figure traces to a file listed in §1.** ✔
