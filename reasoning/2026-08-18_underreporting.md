# Current underreporting nowcast — 2026 Bundibugyo virus disease outbreak (DR Congo, Uganda)

**forecast_date:** 2026-08-18 (from run context; no clock available)
**Output:** `/home/user/Ebola-Forecast-Claude-all-data/forecasts/underreporting/2026-08-18.csv`
**Prior companion:** `reasoning/2026-08-11_underreporting.md` + `forecasts/underreporting/2026-08-11.csv`
(read and used as a prior to compare against, **not** copied; every number below re-derived from the
refreshed repo files).

This is a **present-state nowcast keyed to `anchor_date`** of the *permanent* undercount — cases and
deaths that will never enter the confirmed counts. It is **not** a late-reporting backfill estimate
and **not** a 1–4-week forecast of counts, regime or spillover. There are no horizon columns.

---

## 1. Sources actually read this run (all in-repo)

| File | Used for |
|---|---|
| `data/processed/DRC_numerical_data_daily.csv` | DRC daily cumulative confirmed cases / deaths / recoveries, suspected cases, suspects in isolation and under investigation. Series now runs to a row dated **2026-08-15** carrying 4,945 / 2,325 / 1,040. |
| `data/processed/DRC_numerical_data_daily_metadata.json` | Provenance (INRB-UMIE/BDBV2026-Data mirror of INSP sitreps); GitHub series `latest_date` 2026-08-11 (4,566 / 2,128 / 918); `insp_fallback` for **2026-08-15** pointing to **SitRep N°093 of 15-08-2026** with 4,945 / 2,325 / 1,040; gap-fallback records for 2026-08-12/13/14 whose deaths and recovered fields are **column-scrambled** (see §2). |
| `data/processed/uganda/numerical_data_uganda_cases.csv` | Uganda daily/cumulative confirmed cases 2026-05-15 → 2026-07-28; last new case 2026-06-21. |
| `data/processed/uganda/numerical_data_uganda_numerical_values.csv` | Uganda dashboard snapshots 2026-07-21 and **2026-07-28**, identical: 20 confirmed, 2 deaths, 18 recoveries, 15 imported / 5 local, 831 contacts listed, 821 completed 21 days, 0 active, 604 alerts / 594 verified, 2,482 persons tested, 5,465 travellers screened. |
| `data/processed/uganda/numerical_data_uganda_metadata.json` | `dashboard_as_of_date` **2026-07-28**, `dashboard_updated_relative` "**Updated 21 days ago**" (consistent with a 2026-08-18 run); `latest_total_persons_tested` 2,482. |
| `data/spread-summaries/spread_summary.json` | DRC country record (status **active**, last confirmed case **2026-08-15**, INSP N°086–093 and Africa CDC briefs 83–85 detail, WHO weekly external situation report 12); Uganda country record (status **ended**, MoH declared the outbreak over 28 July 2026, WHO SitRep 12 with 20 confirmed + 1 probable / 2 confirmed + 1 probable); France and Germany records; zone- and province-level records (Bunia, Mongbwalu, Rwampara, Nizi, Katwa, Butembo, Beni, Mangala, Lita, Komanda, Mambasa, South Kivu, North Kivu, Ituri). |
| `data/context-summaries/context_summary.json` | Surveillance/data-quality records: delayed initial detection; alert funnel to **15 August**; laboratory throughput/positivity to 11 August; contact follow-up to **15 August**; harmonisation / internal-inconsistency log to **15 August**; community-death share to **15 August**; safe-burial pillar to **15 August**; Haut-Uélé and Tshopo blind spots to 15 August; health-worker cohort to 5–8 August; treatment-capacity and occupancy to 15 August; PoE and screening-refusal records to 15 August; security records to 15 August. |
| `data/npi-summaries/npi_summary.json` | Alert management 12–15 August; contact follow-up 12–15 August; safe-and-dignified-burial detail 9–15 August; laboratory sample counts and positives **12–15 August**; bed capacity and occupancy 12–15 August; decontamination/ring coverage 12–15 August; PoE activation 15 August. |
| `data/pharma-summaries/pharma_summary.json` | PARTNERS trial 60 participants at 5 August (40 CTE CME, 20 CTE Elikya) and EBO-PEP 41 participants (33 + 8) — still ~1% of confirmed cases, so no population-level effect on the true CFR; Ituri installed capacity 991 beds at 15 August with 55.3% occupancy. |
| `data/web_research/other_findings_summary.json` | **WHO true-scale benchmark (2–4× / "more than double")**; WHO revision of the outbreak start to February 2026; contact-tracing-coverage discrepancy record updated to **15 August** (Radio Okapi 84.6%, Outlook India >85% national / Haut-Uélé 58%, EconomieMatin ~13,000 of ~130,000, AP 60–70% outside monitored contacts, Irish Times >80%); WHO-vs-government count discrepancy updated to **17 August** (AP/NBC citing WHO for a record week of **579 cases and 304 deaths**); Uganda declaration-basis discrepancy; batch-reporting caveat; Ituri maternal mortality doubling; UNICEF −42% health-service use; Djugu ">100 local deaths"; ETC arson with 13–18 untraced absconders; Kigonze camp; Butembo task force of armed non-state actors; unresolved Israel alert. |
| `data/web_research/effectiveness_summary.json` | Contact-tracing coverage record (10-vs-40 contacts per patient; <9% of expected contacts); >4-day test turnaround and MSF "hundreds of samples awaiting analysis"; burial-capacity gaps; share of deaths outside treatment centres (63% two weeks to 30 July, 67% week to 7 August, 74% Ituri snapshot); **mid-August strike closing the Nizi and Kasenyi treatment centres**; Aru zone with no case for two weeks; **mass antimalarial distribution from 14 August to simplify Ebola case detection**; Uganda containment incl. remdesivir for all patients. |
| `data/web_research/acceptance_summary.json` | Safe-burial refusal; treatment-centre avoidance and late presentation (>60% of deaths in the community before care; families hiding sick relatives at home); clandestine burials; Butembo/Beni resistance; fear-driven avoidance of routine services; late presentation and self-medication in Tchomia and **Lubero (12 August)**; U-Report poll (20% disbelief, 57% would present early); Ground Truth Solutions perception survey; Uganda border-market non-compliance; residual distrust of Uganda's MoH. |
| `data/web_research/flexible_summary.json` | **BDBV historical CFR benchmark 25–51%** (BMC Infect Dis scoping review) corroborated by **US CDC MMWR 25–50%**; CFR-measurement-heterogeneity preprint (zone crude CFRs 28.3–68.5%); detection-ceiling and ascertainment-artefact preprints; **new 12 August medRxiv backcast placing transmission onset at 19 April 2026**; long-run CFR trend preprint (~50% recent Ebola CFR); epiforecasts BVDOutbreakSize nowcast (existence only, **no numerical output in the repo**); test-positivity-as-ascertainment preprint; ECDC/Refugees International historical benchmarks. |
| `data/raw/bdbv2026_mobility_data/README_bdbv2026_mobility_data.md` | Mobility mirror and its coverage limits: IDP matrices end **2025-12-22**; March "inflow" file byte-identical to outflow; short-trip rows not origin-specific; **Kilo dropped in canonicalisation**; 7 Uganda-bound PoEs with **4,357 mean daily / 30,500 mean weekly** passengers; Flowminder D+31 shares Lita 21.55%, Nizi 16.33%, Bambu 11.98%, Nyankunde 6.8%, Tchomia 6.55% (Kilo 7.35% dropped). |

No external or remembered numbers are used. The two imported benchmarks (historical BDBV CFR band;
WHO 2–4× true-scale multiplier) are **labelled as such** in §3, §4 and §10, both taken from files in
this repo, and both treated as uncertain.

---

## 2. Frame: countries in / out, and the anchors

**Included:**

* **Democratic Republic of the Congo** — `status: active` in `spread_summary.json`; last confirmed
  case **2026-08-15**; now **55 of 151 health zones and 246 of 3,104 health areas across six
  provinces** (Ituri 28/36, North Kivu 12/34, Haut-Uélé 6/13, Tshopo 7/23, South Kivu 1/34 and the
  newly affected **Bas Uélé 1/11**, added 12 August with a first case in Buta). WHO's weekly external
  situation report 12 (data as of 2 August) calls it the **largest Bundibugyo virus disease outbreak
  ever recorded and the second largest Ebola outbreak in history**, still in an expansion phase.
* **Uganda** — a genuine cross-border transmission chain (15 imported + 5 locally acquired per the
  MoH dashboard; WHO reports 6 secondary cases detected during contact follow-up), so **not** a
  medevac-only import and therefore **in**, per the run instruction. **Caveat carried forward:**
  Uganda's MoH **declared the outbreak over on 28 July 2026** (`spread_summary.json` status `ended`),
  and WHO's report of 2 August records the full 42 days as elapsed from 21 June. As of the
  forecast_date it is **58 days** since the last confirmed case (21 June → 18 August: 9 + 31 + 18).
  Uganda therefore has **no ongoing transmission**; the estimate below is the **final cumulative
  undercount of a closed chain**, retained because the run context names Uganda as a currently
  affected country. Readers must not read the Uganda rows as a statement about current transmission.

**Excluded, and why (single imported / medevac cases, no secondary transmission):**

* **France** — one imported case (an ALIMA intensive-care physician confirmed 24 June),
  `status: silent`; recovered and discharged 4 July; all flight contacts completed 21 days with no
  secondary transmission.
* **Germany** — one US humanitarian worker infected in Bunia and **medically evacuated** to Frankfurt
  University Hospital; the record's own note says Germany does not appear in WHO's country summary
  table, and no secondary case is reported. Its `status: active` flag reflects the recency of the
  single import, not local transmission.
* **South Africa** — no laboratory-confirmed cases (NICD, 29 June, `flexible_summary.json`);
  preparedness only.
* **Israel** — Al Jazeera (11 August) reports a **suspected** imported case placed in isolation with
  results pending; no outlet in the repo reports an outcome. An unresolved alert, not a case.

**Anchor dates (as-of date of the latest reliable reported counts, per country):**

* **DRC — `anchor_date` = 2026-08-15**: **4,945** cumulative confirmed cases, **2,325** confirmed
  deaths (case fatality 47.0%), **1,040** recoveries. Source: **INSP situation report N°093 for the
  reporting day of 15 August 2026** (101 new confirmed cases and 33 confirmed community deaths;
  Ituri 89, North Kivu 8, Haut-Uélé 3, Tshopo 1), as recorded in `spread_summary.json` and in the
  `insp_fallback` block of `DRC_numerical_data_daily_metadata.json` (same three values, same sitrep
  URL). The report's own footnote explains that the cumulative rises by 102 while 101 new cases are
  reported, because one Makiso-Kisangani (Tshopo) case of 14 August had been omitted from N°092.
  *Series-quality reconciliation.* The rows dated **2026-08-12/13/14** in
  `DRC_numerical_data_daily.csv` carry 634 / 749 / 777 in the **deaths** column and 2,184 / 2,214 /
  2,272 in the **recovered** column. This is a **column mis-mapping**: INSP N°090, N°091 and N°092,
  as narrated in `spread_summary.json`, give cumulative **deaths** of 2,184 (12 Aug), 2,214 (13 Aug)
  and 2,272 (14 Aug) — monotone between 2,128 (11 Aug) and 2,325 (15 Aug) — while 634 / 749 / 777
  are below the 918 recoveries of 11 August and above nothing sensible, so they are **not**
  recoveries either and are discarded. Deaths for 12–14 August are taken from the INSP narrative;
  the recoveries series is treated as unusable for 12–14 August and only its 11 August (918) and
  15 August (1,040) values are used (918 + ~30/day × 4 ≈ 1,040, so the endpoint is self-consistent).
  The earlier **2026-08-06** row (5 / 53 / 3 / 4 / 2) remains a parse artefact, contradicted by INSP
  N°084's 4,120 / 1,887, and is excluded as before.
* **Uganda — `anchor_date` = 2026-08-02**: **20** confirmed cases and **2** confirmed deaths, from
  **WHO's weekly external situation report 12, data as of 2 August 2026** — still the latest
  *authoritative* as-of date for Ugandan counts in the repo (no WHO report 13 is present). The same
  report adds **1 probable case and 1 probable death** (21 cases, 3 deaths, CFR 14.3%) and records
  42 days elapsed since 21 June. The MoH dashboard (as-of 2026-07-28) gives the identical confirmed
  20 / 2 with 18 recoveries, and Africa CDC briefs through **No. 83 (reporting date 8 August)**
  restate 20 / 2 unchanged as historical continental totals, so nothing has moved. The two anchors
  are kept per-country.

**Reconciliation where in-repo sources disagree (rule: WHO / national MoH over aggregators):**

* **DRC counts.** INSP (national institute) and Africa CDC agree exactly through brief No. 85
  (10 August: 4,449 / 2,061). WHO's latest cut-off in the repo is 2 August (3,802 / 1,707), earlier
  than the anchor, and it matches INSP exactly on that date. **INSP is used throughout.** AP/NBC of
  17 August attribute the 15 August pair to "Congolese government data" and, in the same story, cite
  WHO for a record week of **579 cases and 304 deaths**; that WHO week reconciles exactly with the
  INSP series for **3–9 August** (4,381 − 3,802 = 579; 2,011 − 1,707 = 304), so the two channels are
  consistent once the as-of dates are aligned. The `other_findings_summary.json` record flags the
  33-death daily increment of 15 August as uncorroborated; INSP's own cumulative implies
  2,325 − 2,272 = **53** deaths that day, of which **33 community deaths** — the "33" is the
  community subset, not the day's total, which resolves the flagged inconsistency.
* **Uganda counts.** WHO SitRep 12 counts **21 cases (20 confirmed + 1 probable)** and **3 deaths
  (2 confirmed + 1 probable)**, CFR 14.3%; Africa CDC and the MoH dashboard count **20 / 2**,
  CFR 10.0%. WHO is the more authoritative classifier, so WHO's 21 / 3 is used as a **known floor on
  truth** while the *reported confirmed* numerator stays 20 / 2. This single discrepancy remains the
  largest *measured* driver of Uganda's death undercount.
* **Contact-tracing coverage.** Four unreconciled measures are treated as distinct signals and never
  averaged: (a) share of *expected* contacts ever identified (Africa CDC ~10,000 of ~97,000, 22 July;
  EconomieMatin ~13,000 of ~130,000, 3 August; STAT/AP "<9%"); (b) share of *listed* contacts seen
  (INSP **85.3% on 15 August**; Radio Okapi 84.6% on data to 8 August; Outlook India >85% national
  with Haut-Uélé 58%); (c) *depth* of listing (Kaseya: ~10 contacts per patient in DRC vs >40 in
  Uganda); (d) share of new cases arising **outside** monitored contacts (AP 60–70% on 15 August;
  Irish Times >80% on 4 August; Mongabay 80% citing WHO).
* **Community-death share.** WHO 62.8% (20–26 July) and a cumulative **55.4% outside designated
  treatment facilities** (2 August, with WHO's own note that ~30% of "community" deaths occur in
  non-designated health facilities); Kaseya 67% (week to 7 August); INSP daily shares for 9–15 August
  66.7 / 62.0 / 74.6 / 52.8 / 46.7 / 65.5 / **62.3%**. The multi-day INSP aggregate is preferred over
  any single-day snapshot (§5).
* **Outbreak start date.** WHO (via Al Jazeera and AP/PBS, 10 August) puts the start at **February
  2026** on genomic evidence; a **12 August medRxiv backcast** (Verheyden & Nzanzu Mudogo) instead
  places transmission onset at **19 April 2026** (95% HDI 9–27 April) with only 4–13 circulating
  cases at the 5 May alert and ~20–38 by the 15 May declaration. These cannot both be right. WHO is
  the more authoritative source, but the preprint is the only *quantified* statement in the repo and
  it implies a far smaller hidden pre-declaration block. Treated as widening the tails, not as moving
  the median (§4).
* **Health-worker cohort.** WHO's 2 August report gives 140 cases / 43 deaths; INSP's Ituri register
  gives 141 (5 August: 71 recovered, 24 hospitalised, 43 dead) against the IPC pillar's 134 of 2,884
  exposed; Africa CDC carried 154 unchanged for 4–7 August and itself states that frontline deaths
  "require reconciliation". The WHO 140 / 43 pair is used and the divergence is treated as
  uncertainty, not signal. No update after 8 August exists in the repo.

---

## 3. DRC — shared CFR structure (input to both metrics)

**Observed at the anchor (2026-08-15):**

1. **Crude CFR:** 2,325 / 4,945. 4,945 × 0.47 = 2,324.15; 2,325 − 2,324.15 = 0.85;
   0.85 / 4,945 = 0.00017 ⇒ **0.47017 → 47.02%** (INSP's own stated figure: 47.0%).
2. **Resolved-outcome CFR:** 2,325 + 1,040 = 3,365 resolved; 3,365 × 0.69 = 2,321.85;
   3.15 / 3,365 = 0.00094 ⇒ 2,325 / 3,365 = **0.69094 → 69.09%**. Cases with no recorded outcome:
   4,945 − 3,365 = **1,580 (31.95%)**. Resolution completeness 3,365 / 4,945 = **68.05%** (up from
   65.2% at the previous anchor).
3. **Trajectory of the crude CFR:** 44.9% (2 Aug) → 45.1 → 45.3 → 45.7 → 45.8 → 45.5 (7 Aug) → 45.6 →
   45.9 → 46.3 → 46.6 (11 Aug) → 46.8 → 46.8 → 46.9 → **47.0% (15 Aug)**. The flattening seen last
   week has reversed; the rise has resumed. WHO attributes the rise to delayed detection, late
   presentation and the high community-death share — **not** to increased severity.
4. **Deaths added per case added since the previous anchor:** cases 4,209 → 4,945 = **+736**;
   deaths 1,916 → 2,325 = **+409**; 736 × 0.55 = 404.8, 4.2 / 736 = 0.0057 ⇒ 409 / 736 =
   **55.57%**, well above the 47.0% cumulative level — deaths still accrue faster than cases, the
   "detection ceiling" signature, and worse than last week's 51.4%.
5. **WHO week 3–9 August (via AP/NBC, 17 August):** +**579** cases and +**304** confirmed deaths,
   described as a record week; 579 × 0.52 = 301.08, 2.92 / 579 = 0.0050 ⇒ 304 / 579 = **52.50%**.
   INSP's own week to 15 August: 4,945 − 4,381 = **564** cases and 2,325 − 2,011 = **314** deaths ⇒
   **55.67%**.
6. **Provincial CFRs (WHO, 2 August):** Ituri **41.7%** (3,317 cases / 1,382 deaths) against North
   Kivu **68.8%** (414 / 285); at zone level Bunia 29.5%, Rwampara 40.2%, Mongbwalu 47.6%,
   Katwa 65.6%, Butembo 79.3%. INSP reads such gaps as the mark of very late detection, not of
   differing severity.

**Censoring-adjusted CFR among *reported* cases (φ_r).** Deaths resolve faster than recoveries, so
47.02% is biased low and 69.09% biased high. With a ~10-day lag from confirmation to death
registration (cases on 5 August = 4,053, INSP N°083):

* 10-day lag: 2,325 / 4,053 → 4,053 × 0.5736 = 2,324.8 ⇒ **0.5736**.
* 7-day lag: cases(8 Aug) = 4,294 → 2,325 / 4,294 = **0.5415**.
* 12-day lag: cases(3 Aug) = 3,874 → 2,325 / 3,874 = **0.6002**.
* 14-day lag: cases(1 Aug) = 3,748 → 2,325 / 3,748 = **0.6203**.

→ **φ_r ≈ 0.574**, bracketed by [0.470, 0.691] and, on defensible lag choices, **[0.54, 0.62]**.
(Up from 0.557 last week: deaths have accelerated relative to the lagged case denominator.)

**Expected/true CFR (φ_t) — three references, all in-repo:**

* **(Labelled external benchmark)** Historical BDBV case-fatality range **25%–51%**, from the
  PRISMA-ScR scoping review of 4,379 records / 100 studies (Boatemaa, Osei & Forkuo, *BMC Infect
  Dis*, 9 July 2026) in `flexible_summary.json` (`confidence: high`), **independently corroborated in
  the same record by US CDC MMWR (11 June 2026) citing 25%–50% for the 2007 and 2012 BDBV
  outbreaks**. Treated as uncertain and as an outbreak-average band. With no licensed therapeutic or
  vaccine for BDBV, ~63% of confirmed deaths still occurring outside treatment centres, and the
  PARTNERS/EBO-PEP trials having enrolled ~60 and ~41 participants (≈2% of confirmed cases combined),
  the **upper half** of the band is the relevant region: φ_t ≈ **0.43** central, 0.35–0.51.
* **Best-ascertained in-repo subgroup — frontline health personnel:** WHO (2 August) **140 cases,
  43 deaths**; crude 43 / 140 = **0.3071**. INSP's Ituri register at 5 August gives 141 with 71
  recovered, 24 hospitalised and 43 dead ⇒ resolved 43 / 114 = **0.3772**, on resolution completeness
  114 / 141 = 80.9% against the national 68.05%, so this cohort's resolved CFR is the *less*
  upward-biased of the two.
* **Best-ascertained geography:** Bunia (the largest and best-resourced zone) **29.5%** at 2 August;
  and, at zone level, the medRxiv CFR-heterogeneity preprint (30 July, data through 20 July) reports
  crude ratios of **28.3% to 68.5%** across the 14 zones with ≥20 cases, with greater mapped
  clinical-facility availability associated with lower reported fatality (OR 0.67, 0.48–0.96) and
  greater distance to the nearest hospital with higher reported fatality (1.46, 1.06–2.00),
  concluding that these ratios **index surveillance heterogeneity and ascertainment rather than
  biological severity**. The 28.3% floor is the best-ascertainment reference.

**Ratio of death- to case-reporting rates, r_D / r_C = φ_r / φ_t** (the censoring factor cancels,
because it applies to the reported and the true series alike):

| Reference for φ_t | Arithmetic | r_D / r_C |
|---|---|---|
| Benchmark band, upper limit 0.51 | 0.574 / 0.51 | **1.13** |
| Benchmark band, central 0.43 | 0.574 / 0.43 | **1.33** |
| Frontline-worker cohort, crude-to-crude | 0.4702 / 0.3071 | **1.53** |
| Benchmark band, lower region 0.35 | 0.574 / 0.35 | **1.64** |
| Best-ascertained zone floor, crude-to-crude | 0.4702 / 0.2830 | **1.66** |
| Frontline-worker cohort, resolved-to-resolved | 0.6909 / 0.3772 | **1.83** |

→ **r_D / r_C ≈ 1.39 central, 1.13–1.83 range** (a shade above last week's 1.38, consistent with the
crude CFR rising 45.5 → 47.0% while φ_r rose 0.557 → 0.574). Direction: **deaths are ascertained
better than cases** — the classic Ebola signature of an elevated apparent CFR driven by missing mild
and moderate survivors (1,040 recoveries against 2,325 deaths among 4,945 reported cases, with 1,580
cases carrying no recorded outcome). The frontline and best-zone references are deliberately held
*above* the chosen central value: health workers get earlier, better care and are younger, and
low-CFR zones have better access, so part of their lower CFR is real prognosis rather than
completeness.

---

## 4. DRC — cases

**Level anchor (labelled external benchmark, in-repo).** `other_findings_summary.json`: STAT
News/AP (22 July 2026) reports **WHO estimating the true scale at two to four times official
figures**; Al Jazeera (25 July 2026) reports the **WHO Director-General warning actual cases could be
"more than double"** government figures. The repo flags the multiplier as unresolved between the two
renderings and marks the record `confidence: med`. Factor 2–4 → reporting_rate **0.25–0.50**. This
remains the most authoritative in-repo quantification and sets the centre of the distribution;
nothing in the mirrored material since supersedes it, although the statement is now ~4 weeks old and
reported counts have risen ~70% since it was made (2,905 on 22 July → 4,945 on 15 August).

**Signals pointing down (worse ascertainment):**

| Signal | Arithmetic / value at or near the anchor | Direction, magnitude |
|---|---|---|
| **NEW — sixth province and further geographic dilution** | **Bas Uélé** newly affected on 12 August (1 case, Buta health zone), taking the outbreak to **55 of 151 health zones** in six provinces; a seventh Tshopo zone added 13 August. INSP's own log records that the report on the data of 12 August "states that alerts were recorded in the six provinces that reported while its alert table lists only five (Bas-Uele absent)", and every Bas-Uélé alert indicator was 'not available' on 13 August | Down: new territory enters the count before any surveillance apparatus exists in it |
| **NEW — ring/IPC follow-up around confirmed cases has collapsed** | Ituri opened only **21 of 171 expected rings (12.3%)** on 15 August, 23 of 115 (20.0%) on 14 August and 19 of 143 (13.3%) on 12 August; 13 sites left undecontaminated beyond 48 hours on 15 August; reasons given include insecurity at Komanda, **refusals at Kilo**, addresses that could not be found, a decontamination workers' strike (13 August) and insufficient inputs at Mandima | Down, strong: the ring is the mechanism by which secondary cases are found *before* they present, and it is reaching one case in five to one in eight |
| **NEW — strikes closed two Ituri treatment centres in the anchor week** | Radio Okapi (14 August): Kasenyi CTE suspended activities from **12 August**, Nizi CTE from **13 August**, over months of unpaid bonuses; AP/ABC (15 August) reports the **Nizi centre temporarily closed** after workers went more than three months without pay. INSP (15 August) adds non-payment of point-of-entry providers in Ituri, North Kivu and Haut-Uélé causing a strike that **deprived six points of control** of staff, and non-payment of police at the Katwa and Kitatumba centres | Down: two admission/confirmation points in the epicentre offline during the anchor week |
| Transmission outside known chains | AP via ABC (**15 August**) again reports **60–70%** of new cases arising in people not being monitored as contacts, "so infections are found only once patients are already symptomatic"; the Irish Times (4 August) gives **>80%**; Mongabay (3 August) cites WHO for 80% | Down; unchanged in level since the previous anchor |
| Contact-identification denominator | EconomieMatin (3 August): ~**13,000** of an estimated **130,000** contacts under follow-up (≈10%); Africa CDC (22 July): ~10,000 of ~97,000 identified (10.3%), 8,500 followed (8.8%). INSP's listed base at the anchor = **24,383** = **18.8%** of 130,000 | Strongly down. Contacts ≠ cases, so used for the low tail, not the median |
| Contact-list *depth* | Kaseya (7 August): DRC lists ~**10 contacts per patient** vs **>40 in Uganda**. Measured at the anchor: 24,383 / 4,945 = **4.93 per case** against Uganda's 831 / 20 = **41.55**, a ratio of **0.119** (up from 17,896 / 4,209 = 4.25, ratio 0.102, last week) | Down in level, up in trend: ~88% of the exposure network is still never enumerated |
| Alert funnel at the anchor | 15 August: **1,730 alerts**, **1,575 (91.0%) verified** in the **four** provinces that reported (Tshopo non-reporting), **380 (24.1%) validated** as suspected cases, **306 (80.5%) investigated**, 263 (85.9%) transferred. Upstream, the burial pillar measured an Ituri alert *reporting* rate of only **40% (11 of 25)** on 15 July. Product 0.40 × 0.805 ≈ **0.32** as a crude per-event detection proxy | Down; supports a ~0.215 low tail |
| Test positivity still far above adequacy | Ituri 12–15 August: 80/249 (32.1%), 57/284 (20.1%), 93/336 (27.7%), 89/288 (**30.9%**) ⇒ **319 / 1,157 = 27.6%**, against 320 / 1,231 = **26.0%** for 2–6 August — essentially flat, marginally worse. National 11 August: 118 of 516 = 22.9%. Uganda 20 / 2,482 = **0.806%** ⇒ DRC : Uganda ≈ **28 : 1** nationally, **38 : 1** for Ituri | Down in level; flat in trend |
| Extension-province blind spots | **Tshopo transmitted no alert data at all** on 13, 14 and 15 August ("remains non-reporting"), its point-of-control network stuck at **7 of 20 sites (35.0%)** with 57.1% completeness, and IPC scorecards of 11.6–12.9%; **Haut-Uélé** recorded just **7 alerts** on 15 August, contact follow-up **61.8% (714/1,156)** — the weakest province — one of 13 planned laboratories operational, no standard treatment centre in any of its six affected zones, hygiene kits at zero across all zones, and an assault on the Apodo head nurse on 15 August; Bas-Uélé alert data 'not available' | Down for the ~15% of affected geography outside Ituri/North Kivu |
| Care-avoidance and concealment | UNICEF (7 August): essential-health-service use in Bunia, Mongbwalu, Nizi and Rwampara fell ~**42%** April→June (≈13% province-wide), assisted deliveries −38%/−30%/−70%, measles dose 1 −69% in Mongbwalu; AFP fact-check: rumours have "pushed some families to hide sick relatives at home"; MSF: "many people remain home, too frightened to seek treatment"; Radio Okapi (11 August) names late presentation as the major obstacle in Ituri; Lubero (12 August) reports self-medication at home | Down: the detection pathway for mild and moderate cases has contracted |
| Community feedback and rumour handling | Only **8 of Ituri's 28 affected health zones and two in North Kivu (19%)** escalated community concerns in the 48 h to 15 August; in North Kivu **all 14 community incidents of 15 August remained unresolved**; 2,187 screening refusals in North Kivu (2.78%) | Down (documentation and trust) |
| Insecurity / governance | Assault on the Apodo head nurse (Gombari, 15 August); burial blocked for security at Epulu/Zunguluka (Mambasa); 17 North Kivu health areas listed as problem zones; **armed non-state actors (Wazalendo/VDP) formally enlisted into the Butembo response on 10 August** with an intention to locate and confine people who handled bodies; near-daily assaults on responders in Butembo | Down; whole sub-areas effectively unsurveyed or policed by non-state actors |
| Analysis-base and allocation completeness | INSP (15 August) again carries **130 confirmed deaths that occurred in Ituri treatment centres as still "to be allocated" by health zone** (84 on 12 August, 98 mid-week); a Makiso case of 14 August was omitted from N°092's cumulative | Down (documentation), and a caution on zone-level inference |
| Displacement / mobility | Ituri ~7 M people with ~13% displaced; Flowminder D+31 destination shares Lita 21.55%, Nizi 16.33%, Bambu 11.98%, Nyankunde 6.8%, Tchomia 6.55%, with **Kilo (7.35%) dropped in canonicalisation** — and Kilo is exactly where ring-opening refusals were recorded on 14–15 August; IDP matrices stop **2025-12-22** | Down (structural, not directly quantifiable) |

**Signals pointing up (better ascertainment than the pessimists imply):**

* **Contact listing expanded faster than the epidemic.** Contacts to be followed rose **17,896
  (7 Aug) → 24,383 (15 Aug) = +36.2%** while cases rose +17.5%; national follow-up reached
  **85.3% (20,791 / 24,383)** on 15 August, back above INSP's 85% threshold (Ituri 89.8%,
  Tshopo 100%, North Kivu 79.0%).
* **Alert throughput rose faster than cases.** 1,318 alerts (7 Aug) → **1,730 (15 Aug), +31.3%**;
  alerts per confirmed case of the day 14.8 → **17.1**; verification 93.8% → 91.0% on a much larger
  base; Africa CDC (8–9 August) records **all validated suspected cases investigated**.
* **The two "silent" health zones of Damas and Kambala were relaunched** for regular data
  transmission (coordination pillar, mid-August).
* **Laboratory volume up with flat positivity.** Ituri 246 samples/day (2–6 Aug) → **289/day
  (12–15 Aug), +17%**, matching case growth; national throughput 400–516 samples/day 8–11 August.
* **Isolation capacity is no longer the binding constraint in aggregate.** Ituri installed beds
  845 → **991** (new Kasenyi 80-bed CTE, new Mongbwalu CTE inaugurated 14 August) at **55.3%
  occupancy** on 15 August (236 confirmed on 497 beds, 312 suspected on 494); **116 admissions** in
  Ituri on 15 August, all suspected cases; 30 of 32 ambulances available and 28 of 28 trips
  successful.
* **Reported counts rising fast without a batch reconciliation.** +736 cases in eight days, including
  a record 118 on 11 August; WHO's 3–9 August week (+579 / +304) is the largest of the outbreak.
  These are genuinely new detections, which mechanically improves the reporting rate if true
  incidence is not rising as fast.
* **Mass antimalarial distribution from 14 August** across Bunia, Nyakunde, Mongbwalu and Rwampara
  targeting >1 million people, explicitly intended to cut the fever background so that Ebola suspects
  are easier to identify (effect not yet measurable).
* **Aru health zone** recorded no new case for about two weeks to 7 August.
* **The February start-date revision is contested in-repo.** The 12 August medRxiv backcast places
  transmission onset at **19 April 2026** with only **4–13** circulating cases at the 5 May alert and
  **~20–38** by the 15 May declaration — implying a *small* absolute pre-declaration block, against
  WHO's unquantified February claim.

**Chosen distribution — DRC cases `reporting_rate`:** median **0.360**, 50% CI **[0.290, 0.450]**,
90% CI **[0.215, 0.575]** → factor median **2.78×**, 90% **1.74×–4.65×**.
The 90% interval brackets WHO's stated 2–4× (0.25–0.50), with a lower tail for the
detection-ceiling / ~10%-of-expected-contacts / February-start reading and an upper tail for the
"surveillance is catching up" reading. The median moves **up** by 0.005 from last week's 0.355 for
two reasons, both traceable: (i) the ~0.005 taken off last week for WHO's February start-date
revision is restored, because the only *quantified* statement in the repo about the pre-declaration
period — the 12 August backcast — implies only tens of hidden cases, not thousands, and the two
sources now offset; (ii) three listing/throughput measures grew faster than the caseload (contacts
+36% vs cases +17.5%, alerts +31%, contacts per case 4.25 → 4.93), and isolation capacity ceased to
bind. Against these, ring coverage of 12–20%, a sixth province with no alert data, Tshopo's continued
blackout and two strike-closed CTEs argue the other way, which is why the move is small and the
interval is essentially unchanged in width (0.360 in rate space).
**Implied true cumulative cases:** 4,945 / 0.360 = **≈13,740** (50%: 10,990–17,050;
90%: 8,600–23,000).

---

## 5. DRC — deaths

| Signal | Arithmetic / value | Direction, magnitude |
|---|---|---|
| **Direct in-repo audit of missed deaths** (INSP/AfroWHO, Mongbwalu, 1 Apr–14 May) | Retrospective review of 256 hospital records found **57 hospital deaths**; a meeting with five health-area nurses surfaced **45 further community deaths never notified** → 45 / 102 = **44.1% unnotified**, reporting rate 57 / 102 = **0.559** at that time | The single most direct measurement, but from the pre-scale-up phase; anchors the upper-mid region |
| **Community-death share fell while intra-CTE deaths rose** | INSP daily community share: 66.7% (9 Aug), 62.0% (10), 74.6% (11), 52.8% (12), 46.7% (13), 65.5% (14), **62.3% (15)** ⇒ aggregate **(34+31+50+28+14+38+33) / (51+50+67+53+30+58+53) = 228 / 362 = 63.0%**, against ~67–70% in the previous anchor window. Decomposed: community deaths ~30/day (3–7 Aug) → ~28/day (12–15 Aug), essentially flat, while deaths **inside** treatment centres rose from ~13/day to **20.3/day (81 over 12–15 Aug)**, i.e. **+54%** — matching Ituri's admissions (88–116/day) and bed expansion (845 → 991 beds) | **Up**: the fatal-case channel is shifting *into* the near-fully-captured facility stream rather than the community stream losing capture |
| **Post-mortem swab coverage of Ituri death alerts** | 9 Aug 77/85 = 90.6%; 10 Aug 52/92 = 56.5%; 11 Aug 42/64 = 65.6%; 13 Aug 40/77 = 51.9%; 14 Aug 69/72 = 95.8% (69/95 = 72.6% including carry-over) ⇒ **280 / 390 = 71.8%** for 9–14 August against **275 / 403 = 68.2%** for 2–7 August. North Kivu 15 Aug: **37 swabs / 39 alerts = 94.9%**, 37 burials, two failures (Beni, Kalunguta) | Up, modest. Death alerts include non-Ebola deaths, so this is *not* itself the death reporting rate |
| **Haut-Uélé is the hole in the death channel** | 15 Aug: **8 death alerts, 6 burials (76.7%), 1 body swabbed (12.5%)**; the single failure is a **body carried off by the community at Tuluba (Isiro) that remains unswabbed**; refusals also at N'sele; the province has no standard treatment centre in any of its six affected zones | Down, locally severe |
| **Post-mortem swab / burial refusal — a standing INSP challenge** | Stated impact: "delayed confirmation and **under-estimation of cases**". 13 Aug: resistance at Rwampara, Nia-Nia and Tchomia, refusals of the burial teams at Komanda; 15 Aug: repeated resistance at Mungamba, a burial blocked for security at Epulu/Zunguluka (Mambasa), two North Kivu failures from community resistance; 10 Aug: **10 failures at Mangala**; 10–11 Aug: a **stockout of protective suits, with insecurity, blocked 10 safe burials at Mangala** | Down: refused or unswabbed deaths become probable-or-discarded, never confirmed |
| Probable deaths excluded from confirmed counts | **56** potential probable cases under validation on 17 June across ten health zones; South Kivu carries **2 probable cases** with no location or date since 4 August; the national cumulative *suspected deaths* series has been frozen at **91 since 11 July** and its GitHub file's `latest_date` is still 2026-07-11 | Down: a standing pool of true deaths outside the confirmed count whose own counter has stopped moving |
| Harmonisation asymmetry and allocation backlog | 22 July integration: deaths **+22.85%** vs cases +14.55%. WHO week to 26 July: **37.0%** of added deaths vs 32.4% of added cases came from retrospective reconciliation. At the anchor, **130 Ituri treatment-centre deaths remain unallocated by health zone** (84 on 12 August), and Haut-Uélé's cumulative figures were re-harmonised on 12 August. INSP footnote since 25 May: "deaths among confirmed cases are underestimated because diagnostic confirmation is late" | Down at any instant, and a caution against pushing r_D much above r_C |
| CFR structure (§3) | r_D / r_C ≈ **1.39** (1.13–1.83) | Deaths better ascertained than cases, moderately |
| **Bottom-up funnel, recalibrated to the observed 63% community share** | Let s = true share of deaths occurring outside designated treatment/transit centres, c = capture there, 0.95 inside. r_D = s·c + (1−s)·0.95, and the *observed* confirmed share outside, s·c / r_D, must equal **0.63**. Inverting: 0.37·r_D = (1−s)·0.95. s = 0.75 → r_D = 0.2375/0.37 = **0.642**; s = 0.80 → **0.514**; s = 0.82 → **0.462**; s = 0.85 → **0.385**. **Holding last week's implied community capture c = 0.391 fixed** and letting the observed share fall from 0.70 to 0.63 solves to s = **0.805** and r_D = 0.95 − 0.559 × 0.805 = **0.500** | Identifies r_D only up to s. The constant-capture solution — the reading most consistent with the rising intra-CTE death stream — gives **r_D ≈ 0.50**; holding s at 0.85 instead gives 0.385 |
| Unquantified local claims | Djugu sector chief reporting **>100 local deaths** not confirmed by authorities (15 July); ~100 deaths outside care structures in one week in **Mambasa** (29 July); Kigonze camp ~45 deaths since May with only 20 confirmed as Ebola; 13–18 untraced ETC absconders | Down; informed the lower tail only |

**Chosen distribution — DRC deaths `reporting_rate`:** median **0.500**, 50% CI **[0.415, 0.600]**,
90% CI **[0.305, 0.740]** → factor median **2.00×**, 90% **1.35×–3.28×**.
Two independent constructions land in the same place: the CFR link gives
1.39 × 0.360 = **0.500**, and the constant-community-capture funnel gives **0.4998**. Cross-checked
against the Mongbwalu audit (0.559, early phase) on the high side and the
refusal / Haut-Uélé / frozen-probable-pool signals on the low side. Nudged **up** from last week's
0.490 because the community-death share fell 67–70% → **63.0%** with the intra-treatment-centre death
stream rising **+54%** on expanded bed capacity — a genuine migration of fatal cases into the channel
where capture is near-complete — and because Ituri's post-mortem swab coverage rose 68.2% → **71.8%**
with North Kivu at 94.9%. Against this, Haut-Uélé swabbed 1 of 8 death alerts, a body was carried off
unswabbed at Tuluba, and 130 Ituri treatment-centre deaths remain unallocated. Net a small upward
move, and the interval is left wide because the funnel is not identified without s.
**Implied true cumulative deaths:** 2,325 / 0.500 = **≈4,650** (50%: 3,875–5,600;
90%: 3,140–7,620).

**Joint coherence check.** Implied true crude CFR at the anchor = 4,650 / 13,736 = **33.9%**;
un-censoring with the same factor used for the reported series (0.4702 / 0.5736 = 0.8198) gives an
eventual true CFR of 33.85% / 0.8198 = **41.3%** — inside the labelled 25–51% BDBV band and in its
upper half, as the no-therapeutics / late-presentation setting requires. At the joint extremes:
(r_C 0.215, r_D 0.305) → 7,623 / 23,000 = 33.1% crude ≈ 40.4% eventual;
(r_C 0.575, r_D 0.740) → 3,142 / 8,600 = 36.5% crude ≈ 44.6% eventual. Both tails stay inside the
benchmark band, so the two metric distributions are mutually consistent as well as individually
defensible. Implied r_D / r_C = 0.500 / 0.360 = **1.389**, matching the 1.39 target.

---

## 6. Uganda — cases

| Signal | Arithmetic / value | Direction |
|---|---|---|
| **Known probable case excluded from the confirmed count** | WHO SitRep 12 (data as of 2 August): **21 cases = 20 confirmed + 1 probable**. Confirmed-only reporting therefore captures at most 20 / 21 = **0.952** of cases already known to WHO | Down, small and *measured* |
| Test positivity | 20 confirmed of **2,482** persons tested = **0.806%** at the anchor (1.2% at 1,787 samples on 2 July; 0.89% at 2,242 on 13 July). Compare DRC national 22.9% (11 August) ⇒ ratio ≈ **28 : 1**, or 38 : 1 against Ituri's 30.9% | Up, strong: testing volume far exceeds true burden ⇒ few symptomatic cases missed |
| Alert verification | **594 of 604** alerts verified = **98.34%** | Up, strong |
| Contact-listing depth | **831 contacts / 20 confirmed = 41.55 per case**; 821 completed 21 days; 0 active; WHO (19 July): all **836** identified contacts completed 21 days, during which **6** secondary cases were detected. Kaseya (7 August) independently endorses ">40 per patient in Uganda" against ~10 in DRC | Up, strong: the chain was reconstructed, not inferred |
| Outcome completeness | 2 deaths + 18 recoveries = **20 of 20** outcomes resolved ⇒ no censoring, no "lost" patients | Up |
| Outbreak closed and staying closed | Last confirmed case **2026-06-21**; MoH declared the outbreak over **28 July**; WHO's 2 August report records the full 42 days elapsed; at the forecast_date **58 days** have passed with no reclassification, no new probable and no re-importation reported | Up: bounds any hidden chain to a small, mild one |
| Observed CFR vs benchmark, mechanistically explained | 2 / 20 = **10.0%** (WHO with probables 3 / 21 = 14.3%), far *below* the 25–51% BDBV band. Naively φ_r/φ_t = 0.10 / 0.43 = 0.23 would imply deaths reported ~4× worse than cases. Kaseya (7 August) attributes the DRC–Uganda gap to operational quality and states that **all Ugandan patients received remdesivir**; 15 of 20 cases were imported and detected at screening or contact follow-up and treated at Mulago | Deliberately down-weighted: the low CFR reflects case mix and treatment, not missing deaths. The residual mechanism it points at is exactly the WHO probable death, carried into the **deaths** row |
| Residual importation leakage | 15 of 20 cases imported from a ~2.8×-undercounted DRC epidemic; **7** official PoEs carrying **4,357 mean daily / 30,500 mean weekly** passengers into Uganda; border closed from 27 May pushing movement to informal routes; documented defiance of the border-market closure at Mpondwe-Lhubiriha; WHO repeatedly assessing importation risk as high because of "possible informal crossings linked to border closures"; Africa CDC naming Mahagi, Aru and Ariwara as sustaining cross-border risk | Down, moderate: mild imported infections recovering at home in border districts would not appear |
| Declaration-basis discrepancy | Xinhua says the ministry justified an **early** declaration; Al Jazeera says the full 42 days were completed from 16 June; Matooke Republic implied ~27 August. WHO's 2 August report independently records 42 days elapsed from 21 June, which largely settles it | Widens the lower tail slightly, not the median |
| Data staleness | The MoH dashboard is unchanged since 2026-07-21 and its metadata now reads "**Updated 21 days ago**"; no WHO report 13 is in the repo | Neutral on level, but a reason not to tighten much further |

**Chosen distribution — Uganda cases `reporting_rate`:** median **0.870**, 50% CI **[0.795, 0.930]**,
90% CI **[0.650, 0.965]** → factor median **1.15×**, 90% **1.04×–1.54×**.
Construction: true = 20 confirmed + 1 probable (≈85% likely a true case) + M unpresenting
mild/imported infections, with M median ≈ 2 and a 95th percentile ≈ 9–10; 20 / 0.870 = 23.0 ≈
20 + 0.85 + 2.1. Nudged up marginally from 0.865 and the lower tail tightened from 0.635 to 0.650:
**58 days** have now passed since the last confirmed case with no reclassification and no new
probable, and 21 days since the declaration with no reversal. **Not set to 1.0**: WHO's own count
already exceeds the confirmed count by one case, so perfect ascertainment is excluded by the data.
**Implied true cases:** 20 / 0.870 = **≈23.0** (50%: 21.5–25.2; 90%: 20.7–30.8).

---

## 7. Uganda — deaths

| Signal | Arithmetic / value | Direction |
|---|---|---|
| **Known probable death excluded from the confirmed count** | WHO SitRep 12 (data as of 2 August): **3 deaths = 2 confirmed + 1 probable**, CFR 14.3% — stable across every WHO report from 30 May to 2 August. Africa CDC and the MoH dashboard report 2 (CFR 10.0%). Per the authority rule, WHO's classification governs ⇒ confirmed-only deaths capture **2 / 3 = 0.667** of the deaths *already known to WHO* | Down, large and **directly measured** — the dominant driver |
| Facility-based fatal cases | Both confirmed deaths occurred in care (the first died 15 May at a Kampala facility and was confirmed post-mortem); **no community-death stream was ever reported in Uganda**, in contrast to DRC's ~63% | Up: no evidence of an unobserved fatal channel |
| Surveillance sensitivity for an unexplained VHF death | 594 / 604 alerts verified (98.3%); 5,465 travellers screened; four operational laboratories including mobile labs at Bwera (Kasese) and Arua City with <24 h turnaround | Up: an unexplained VHF death in a border district would very likely alert |
| Low observed CFR | 10.0% confirmed-only (14.3% with probables) vs the labelled 25–51% band; attributed in-repo to case mix and to **remdesivir for all patients** (Kaseya, 7 August), not to missing deaths | Read as "one fatal case sits in the probable bucket", which is precisely the measured 2/3 shortfall. Allowed to widen the lower tail rather than move the median |
| Closure | Cumulative figures retained unchanged in Africa CDC briefs 74–83 (30 July → 8 August) as historical totals; WHO's 2 August report adds no death; 58 days elapsed at the forecast_date | Up: the count is final on the reported side |

**Chosen distribution — Uganda deaths `reporting_rate`:** median **0.667** (= 2/3, from the WHO
confirmed+probable count), 50% CI **[0.570, 0.795]**, 90% CI **[0.400, 0.945]** → factor median
**1.50×**, 90% **1.06×–2.50×**. The upper tail (0.945) covers the ~10% chance that the probable death
is ultimately a non-case; the lower tail (0.400, true ≈5 deaths) covers an additional undetected
fatal importation in a border district, made less likely by the 58 elapsed days and by the remdesivir
explanation for the low CFR, but not excluded.
**Implied true deaths:** 2 / 0.667 = **≈3.0** (50%: 2.52–3.51; 90%: 2.12–5.00).
**Implied Uganda true CFR** ≈ 3.0 / 23.0 = **13.0%**, still below the BDBV band — justified by the
case mix (early-detected importations, referral-hospital care, remdesivir for all patients, no
community transmission) rather than by missing deaths.

---

## 8. Why the countries and the metrics differ

* **DRC ≫ Uganda in both metrics** (2.78× vs 1.15× for cases; 2.00× vs 1.50× for deaths):
  DRC test positivity 22.9% national / 30.9% Ituri vs Uganda 0.806% (28–38 : 1); **4.93** contacts
  listed per case in DRC vs **41.55** in Uganda, and ~10–19% of *expected* contacts ever identified
  in DRC vs 836/836 contacts fully followed in Uganda; 60–70% of DRC cases arising outside monitored
  contacts vs a fully reconstructed Ugandan chain; **63%** of DRC confirmed deaths occurring outside
  designated treatment centres with post-mortem swab and burial refusal a standing daily challenge
  (a body carried off unswabbed at Tuluba on the anchor date) vs both Ugandan deaths occurring in
  care; a 42% fall in essential-health-service use in the DRC hotspots; ring coverage of 12–20% in
  Ituri; a sixth province added with no alert data and Tshopo non-reporting; and two Ituri treatment
  centres closed by pay strikes during the anchor week — with no Ugandan analogue.
* **DRC: deaths better ascertained than cases** (r_D 0.500 > r_C 0.360, ratio 1.39). Deaths are
  visible events actively swabbed post-mortem (Ituri 71.8% of death alerts swabbed over 9–14 August,
  North Kivu 94.9% at the anchor) and are increasingly occurring inside treatment centres (+54% in
  the intra-CTE death stream) where capture is near-complete; mild and moderate survivors never
  present (1,040 recoveries against 2,325 deaths among 4,945 reported cases, with 1,580 cases
  carrying no recorded outcome at all). Quantified by the elevated apparent CFR: 47.0% crude / 57.4%
  censoring-adjusted against 30.7% crude in the frontline-worker cohort, 29.5% in Bunia, 28.3% in the
  best-ascertained zone of the heterogeneity preprint and the labelled 25–51% historical band ⇒
  r_D/r_C ≈ 1.39.
* **Uganda: deaths *worse* ascertained than cases** (r_D 0.667 < r_C 0.870) — the reverse ordering,
  for a different, mechanical reason: WHO's count contains one probable death that the confirmed
  count omits (1 of 3 deaths = 33%) but only one probable case out of 21 (4.8%), while Uganda's
  living-case ascertainment is demonstrably near-complete (0.806% positivity, 98.3% alert
  verification, all 20 outcomes resolved, 41.55 contacts listed per case, all contacts closed out).
  Small denominators make one reclassification worth a third of the death count.

---

## 9. Implied corrected totals (context only — the CSV reports rates and factors)

| Country | Metric | Reported at anchor | Implied true (median) | 50% interval | 90% interval |
|---|---|---|---|---|---|
| DRC (2026-08-15) | cases | 4,945 | ≈13,740 | 10,990 – 17,050 | 8,600 – 23,000 |
| DRC (2026-08-15) | deaths | 2,325 | ≈4,650 | 3,875 – 5,600 | 3,140 – 7,620 |
| Uganda (2026-08-02) | cases | 20 | ≈23.0 | 21.5 – 25.2 | 20.7 – 30.8 |
| Uganda (2026-08-02) | deaths | 2 | ≈3.0 | 2.52 – 3.51 | 2.12 – 5.00 |

Implied DRC true crude CFR 33.9% (eventual ≈41.3%) — inside the labelled 25–51% BDBV band.

**Change vs the 2026-08-11 prior** (0.355 / 0.490 for DRC cases / deaths; 0.865 / 0.667 for Uganda):
DRC cases 0.355 → **0.360** (the February-start deduction is restored because the repo's only
quantified backcast, 12 August, places onset on 19 April with tens rather than thousands of hidden
cases; contact listing +36%, alerts +31% and lab volume +17% all outgrew the +17.5% case growth, and
bed capacity ceased to bind — against ring coverage of 12–20%, a sixth province and two strike-closed
CTEs); DRC deaths 0.490 → **0.500** (the community-death share fell 67–70% → 63.0% while
intra-treatment-centre deaths rose 54%, which in the constant-capture funnel raises r_D from ~0.475
to ~0.500, and Ituri swab coverage rose 68.2% → 71.8%); Uganda cases 0.865 → **0.870** with the lower
tail tightened to 0.650 (58 zero-case days, 21 days since the declaration, no reclassification);
Uganda deaths **0.667** unchanged with the lower tail tightened 0.390 → 0.400.

---

## 10. Main uncertainties

1. **The applied benchmarks.** (a) *Historical BDBV CFR 25–51%* — Boatemaa, Osei & Forkuo,
   *BMC Infect Dis*, 9 July 2026, in `data/web_research/flexible_summary.json`, corroborated in the
   same record by *US CDC MMWR* (11 June 2026) citing 25–50% for the 2007 and 2012 BDBV outbreaks.
   The review notes only 23% of included studies were BDBV-specific and that 42% had missing outcome
   data, so the band is wide and weakly determined; a separate Research Square preprint (25 July)
   suggests recent Ebola CFRs around 50% overall, which if applied would *raise* φ_t and *lower*
   r_D/r_C. Kaseya's 7 August statement that this outbreak's severity is "unprecedented" and that
   Africa CDC intends to study possible viral change points the same way. (b) *WHO true scale
   2–4× / "more than double"* — STAT News/AP 22 July and Al Jazeera 25 July via
   `other_findings_summary.json`, which explicitly flags the multiplier as unresolved and marks the
   record `confidence: med`. It is WHO substance reaching the repo through news aggregators, not a
   WHO document, and it has not been refreshed since 25 July even though reported counts have risen
   ~70% since. Both are the dominant sources of systematic error here.
2. **The start-date conflict is unresolved and material.** WHO (10 August) says February 2026 on
   genomic evidence; the 12 August medRxiv backcast says 19 April 2026 (95% HDI 9–27 April) with 4–13
   cases at the 5 May alert. The first implies a large never-counted early block; the second implies a
   negligible one. WHO is more authoritative, the preprint is the only quantification. This run treats
   them as offsetting and prices the disagreement into the tails; a resolution either way would move
   the DRC case median materially.
3. **Backfill vs permanent loss — the largest conceptual risk.** WHO quantifies the backfill for the
   week to 26 July (**272 of 839 added cases, 32.4%, and 174 of 470 added deaths, 37.0%**). This
   estimate targets the *never-captured* fraction, but the observable gap at any instant mixes the
   two, and the WHO 2–4× anchor is itself an instantaneous reported-vs-true statement. The boundary
   is not observable in this repo.
4. **φ_r (censoring adjustment).** The 10-day death-lag choice is coarse; φ_r anywhere in
   [0.54, 0.62] is defensible, which moves r_D/r_C between ~1.26 and ~1.44 at φ_t = 0.43 and hence
   DRC deaths' median reporting rate between ~0.45 and ~0.52.
5. **Frontline-worker and best-zone CFRs as ascertainment references.** Health workers get earlier and
   better care and are younger, so part of their lower CFR is real prognosis, not completeness; the
   same applies to low-CFR zones. Both therefore *overstate* r_D/r_C to an unknown degree — the reason
   the central value (1.39) sits below the cohort- and zone-implied values (1.53–1.83). The cohort is
   also internally inconsistent in the sources (WHO 140/43, INSP register 141–142, IPC pillar 134,
   Africa CDC 154 with its own note that frontline deaths "require reconciliation") and has not been
   updated in the repo since 8 August.
6. **The funnel's identifiability.** The bottom-up death funnel pins r_D only once the true share of
   deaths occurring outside designated treatment centres is assumed (s = 0.75 → r_D 0.64; s = 0.80 →
   0.51; s = 0.85 → 0.385). This run resolves it by holding last week's implied community capture
   (c = 0.391) fixed and letting the observed share fall, which is the reading supported by the +54%
   rise in intra-treatment-centre deaths and the bed expansion — but the alternative reading (s
   unchanged, community capture worse) would give r_D ≈ 0.385. Hence the deliberately wide 90%
   interval (0.305–0.740).
7. **A falling community-death share is genuinely ambiguous.** It can mean that more fatal cases are
   reaching care (good for ascertainment) or that the community stream is being missed rather than
   swabbed. The decomposition in §5 (community deaths flat in absolute terms, facility deaths up 54%,
   Ituri swab coverage up, admissions up, beds up) supports the first reading, but the daily series is
   volatile (46.7% to 74.6% within one week) and four days is a short window.
8. **Uganda's probable case and death.** Uganda's entire death estimate hinges on one WHO-classified
   probable death that Africa CDC and the MoH do not count, on a base of two. If it is ultimately
   discarded as a non-case, Uganda's death reporting rate jumps to ≈0.95; that scenario is the 90%
   upper bound. Uganda's dashboard has also been static since 2026-07-21 ("Updated 21 days ago") and
   no WHO report later than 2 August is in the repo, so the anchor's *content* is three weeks old, and
   the country's status is `ended` — these rows describe a closed chain, not current transmission.
9. **No serology anywhere in the repo.** Neither the asymptomatic/subclinical BDBV fraction nor any
   seroprevalence survey appears in these files, so "true cases" here means *true symptomatic
   infections meeting the case definition*, not true infections. A material asymptomatic fraction
   would push both countries' case reporting rates lower than stated.
10. **Series-quality defects in the primary numeric file.** The 12–14 August rows of
    `DRC_numerical_data_daily.csv` are column-scrambled (deaths and recoveries), the 6 August row is a
    parse artefact, the suspected-case and suspected-death columns stopped updating on 4 August and
    11 July respectively, and the recoveries value for the anchor rests on a single fallback grid
    extraction. Only the cases and deaths at the anchor are corroborated by an independent narrative
    (INSP N°093 via `spread_summary.json`), and only those two are used for levels.
11. **Extension-province blind spots are not separately priced.** Tshopo (no alert data at all on 13,
    14 or 15 August; 7 of 20 control points), Haut-Uélé (1 of 13 labs, 61.8% contact follow-up, 1 of 8
    death alerts swabbed, no standard treatment centre) and the new Bas-Uélé (alert data 'not
    available') hold a small share of the reported burden but plausibly a larger share of the
    unreported one; the national estimate averages over them.
12. **Mobility layers are structural, not observational, for ascertainment.** The IDP matrices stop at
    2025-12-22, the March Flowminder "inflow" file is byte-identical to the outflow file, the
    short-trip matrices repeat one cohort-level profile per origin, and Kilo (7.35% at D+31) was
    dropped in canonicalisation — the same Kilo where ring-opening refusals were recorded on 14–15
    August. They support the *where* of under-observation and the scale of the Uganda-bound flow
    (4,357 daily / 30,500 weekly passengers over 7 PoEs) but cannot quantify a reporting rate. The
    epiforecasts BVDOutbreakSize Bayesian nowcast is described in the repo but **no numerical output
    from it is present**, so it could not be used as an independent check.

---

## 11. Self-check performed

* **Range:** `reporting_rate` ∈ (0,1] on all four (country × metric) distributions (0.215–0.965);
  `underreporting_rate` ∈ [0,1) (0.035–0.785); `underreporting_factor` ≥ 1 (1.04–4.65). ✔
* **Cross-quantity coherence**, all five quantiles per (country, metric):
  * DRC cases: 1−0.360=0.640; 1−0.450=0.550 (lo50); 1−0.290=0.710 (hi50); 1−0.575=0.425 (lo90);
    1−0.215=0.785 (hi90). 1/0.360=2.7778→2.78; 1/0.450=2.2222→2.22 (lo50); 1/0.290=3.4483→3.45
    (hi50); 1/0.575=1.7391→1.74 (lo90); 1/0.215=4.6512→4.65 (hi90). ✔
  * DRC deaths: 1−0.500=0.500; 1−0.600=0.400 (lo50); 1−0.415=0.585 (hi50); 1−0.740=0.260 (lo90);
    1−0.305=0.695 (hi90). 1/0.500=2.0000→2.00; 1/0.600=1.6667→1.67 (lo50); 1/0.415=2.4096→2.41
    (hi50); 1/0.740=1.3514→1.35 (lo90); 1/0.305=3.2787→3.28 (hi90). ✔
  * Uganda cases: 1−0.870=0.130; 1−0.930=0.070 (lo50); 1−0.795=0.205 (hi50); 1−0.965=0.035 (lo90);
    1−0.650=0.350 (hi90). 1/0.870=1.1494→1.15; 1/0.930=1.0753→1.08 (lo50); 1/0.795=1.2579→1.26
    (hi50); 1/0.965=1.0363→1.04 (lo90); 1/0.650=1.5385→1.54 (hi90). ✔
  * Uganda deaths: 1−0.667=0.333; 1−0.795=0.205 (lo50); 1−0.570=0.430 (hi50); 1−0.945=0.055 (lo90);
    1−0.400=0.600 (hi90). 1/0.667=1.4993→1.50; 1/0.795=1.2579→1.26 (lo50); 1/0.570=1.7544→1.75
    (hi50); 1/0.945=1.0582→1.06 (lo90); 1/0.400=2.5000→2.50 (hi90). ✔
    (all within 2-dp / 3-dp rounding; monotone transforms carried through so the upper tail of
    `reporting_rate` is the lower tail of the other two)
* **Ordering** `lo90 ≤ lo50 ≤ median ≤ hi50 ≤ hi90` verified row by row on all 12 rows. ✔
* **Per-country and per-metric differences justified from the data** (§8). ✔
* **6 rows per country** (3 quantities × 2 metrics), 12 rows total; header exactly
  `forecast_date,anchor_date,country,metric,quantity,median,lo50,hi50,lo90,hi90`; rates to 3 dp,
  factors to 2 dp; **no** `horizon` / `days_from_anchor` columns. ✔
* **Every figure traces to a file listed in §1.** ✔
