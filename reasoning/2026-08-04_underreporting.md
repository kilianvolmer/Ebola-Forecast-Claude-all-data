# Current underreporting nowcast — 2026 Bundibugyo virus disease outbreak (DR Congo, Uganda)

**forecast_date:** 2026-08-04 (from run context; no clock available)
**Output:** `/home/user/Ebola-Forecast-Claude-all-data/forecasts/underreporting/2026-08-04.csv`
**Prior companion:** `reasoning/2026-07-28_underreporting.md` + `forecasts/underreporting/2026-07-28.csv`
(read and used as a prior to compare against, **not** copied; every number below re-derived from the
refreshed repo files).

This is a **present-state nowcast keyed to `anchor_date`** of the *permanent* undercount (cases and
deaths that will never enter the confirmed counts). It is **not** a late-reporting backfill estimate
and **not** a 1–4-week forecast of counts, regime or spillover. There are no horizon columns.

---

## 1. Sources actually read this run (all in-repo)

| File | Used for |
|---|---|
| `data/processed/DRC_numerical_data_daily.csv` | DRC daily cumulative confirmed cases / deaths / recoveries, suspected cases, suspects in isolation, contacts seen. Series now ends **2026-08-02**. |
| `data/processed/DRC_numerical_data_daily_metadata.json` | Provenance (INRB-UMIE/BDBV2026-Data mirror of INSP sitreps); GitHub series ends 2026-08-01 (3,748 / 1,657); INSP fallback for **2026-08-02** = 3,802 / 1,707 / 727, from **SitRep N°080 of 02-08-2026**. |
| `data/processed/uganda/numerical_data_uganda_cases.csv` | Uganda daily/cumulative confirmed cases 2026-05-15 → **2026-07-28**; last new case 2026-06-21, then 37 consecutive zero days. |
| `data/processed/uganda/numerical_data_uganda_numerical_values.csv` | Uganda dashboard snapshots for 2026-07-21 **and 2026-07-28**, identical: 20 confirmed, 2 deaths, 18 recoveries, 15 imported / 5 local, 831 contacts listed, 821 completed 21 days, 0 active, 604 alerts / 594 verified, 2,482 persons tested, 5,465 travellers screened. |
| `data/processed/uganda/numerical_data_uganda_metadata.json` | `dashboard_as_of_date` = **2026-07-28**; `case_series_end` = 2026-07-28. |
| `data/context-summaries/context_summary.json` | Surveillance/data-quality, health-system, community-behaviour records: Mongbwalu retrospective death audit; harmonisation & reclassification history through **2026-08-02**; alert funnel; laboratory throughput and positivity; community-death share; post-mortem swab refusal; frontline-worker CFR; North Kivu vs Ituri CFR; DHIS2-extract completeness. |
| `data/spread-summaries/spread_summary.json` | DRC country record (status **active**, last confirmed case 2026-08-02, INSP N°080 detail); Uganda country record (status **ended**, MoH declared the outbreak over **28 July 2026**; WHO 20 confirmed + 1 probable, 2 confirmed + 1 probable deaths); France (silent, single import, no secondary transmission); Germany (single medevac). |
| `data/npi-summaries/npi_summary.json` | Ituri safe-burial pillar: daily death alerts vs safe burials vs post-mortem swabs to **2026-08-02**, cumulative alert/burial totals, health-zone reporting completeness; points-of-entry activation and traveller screening to 2026-08-02. |
| `data/pharma-summaries/pharma_summary.json` | PARTNERS/EBO-PEP trial scale (**22 participants cumulatively** as of 1 August 2026) — i.e. no population-level therapeutic effect on the true CFR yet. |
| `data/web_research/other_findings_summary.json` | **WHO true-scale benchmark (2–4× / "more than double")**; contact-tracing denominator discrepancy; WHO-vs-government count discrepancy for 30 July; Uganda end-of-outbreak declaration discrepancy; Ituri maternal-mortality doubling; Djugu ">100 local deaths"; ETC arson/absconders; Kigonze camp deaths. |
| `data/web_research/effectiveness_summary.json` | Contact-tracing coverage trend (82% mid-July → **78.3% at 28 July**, government channel); >4-day test turnaround; burial-capacity gaps; health-post closures; insecurity (WHO 1 Aug: week to 30 July highest weekly total, 567 cases / 296 deaths); share of deaths outside treatment centres (**63%** over the two weeks to 30 July); Uganda containment and declaration. |
| `data/web_research/acceptance_summary.json` | Safe-burial refusal; treatment-centre avoidance and late presentation (>60% of deaths in community); clandestine burials; **new Butembo/Beni resistance wave 30 July–1 August** (coffin opened, ambulance stoned, Crinovic hospital and Zawadi health post burned); pregnant women avoiding facilities; Uganda border-market non-compliance; Bunia counter-signal of improving uptake. |
| `data/web_research/flexible_summary.json` | **BDBV historical CFR benchmark 25–51%** (BMC Infect Dis scoping review) corroborated by **US CDC MMWR 25–50%**; CFR-measurement-heterogeneity preprint (zone crude CFRs 28.3–68.5%); "detection ceiling" preprint; ascertainment-artefact preprint; notification-rate-ratio preprint; WHO AFRO two-month capacity statement (>80% of new cases outside contact lists; ~two-thirds of deaths in community); epiforecasts nowcast existence; Ituri population denominators. |
| `data/raw/bdbv2026_mobility_data/README_bdbv2026_mobility_data.md` | Description of the mobility mirror and its coverage limits (IDP matrices end 2025-12-22; March "inflow" file byte-identical to outflow; short-trip rows not origin-specific; Kilo dropped in canonicalisation). |
| `data/raw/bdbv2026_mobility_data/data/cross-border-movements/processed/cross_border__poe_passengers__static.csv` | 7 Uganda-bound points of entry; **4,357 mean daily / 30,500 mean weekly** passengers. |
| `data/raw/bdbv2026_mobility_data/data/flowminder_short_trips/processed/flowminder_short_trips__outflow_20260524__static.csv` | D+31 destination shares out of the Bunia/Mongbwalu/Rwampara cohort (Lita 21.55%, Nizi 16.33%, Bambu 11.98%, Nyankunde 6.8%, Tchomia 6.55%). |

No external or remembered numbers are used. The two imported benchmarks (historical BDBV CFR band;
WHO 2–4× true-scale multiplier) are **labelled as such** in §3 and §6, both taken from files in this
repo, and both treated as uncertain.

---

## 2. Frame: countries in / out, and the anchors

**Included:**

* **Democratic Republic of the Congo** — `status: active` in `spread_summary.json`; last confirmed
  case **2026-08-02**; transmission in 51 of 140 health zones across five provinces (Ituri, North
  Kivu, Haut-Uélé, Tshopo, South Kivu), with a first case in Lubero (North Kivu) confirmed on
  2 August. WHO (via its X account, 1 August, data as of 30 July) describes the outbreak as
  intensifying and now the largest ever reported in the country.
* **Uganda** — a genuine cross-border transmission chain (15 imported + 5 locally acquired per the
  MoH dashboard; WHO reports 6 secondary cases detected during contact follow-up), so **not** a
  medevac-only import and therefore **in**, per the run instruction. **Important change since the
  prior run:** Uganda's Ministry of Health **declared the outbreak over on 28 July 2026**
  (`spread_summary.json` status `ended`; Al Jazeera and Xinhua, both 28 July, via
  `other_findings_summary.json` and `effectiveness_summary.json`). The Uganda estimate is therefore
  the **final cumulative undercount of a closed chain**, not the undercount of ongoing transmission.
  It is retained because the run context names Uganda as a currently affected country and because a
  closed chain still has a permanent undercount worth quantifying.

**Excluded, and why (single imported / medevac cases, no secondary transmission):**

* **France** — one imported case (an ALIMA intensive-care physician), `status: silent`; recovered and
  discharged 4 July; all five flight contacts completed 21 days with no secondary transmission
  (WHO to 26 July, `spread_summary.json`).
* **Germany** — one US humanitarian worker infected in Bunia and **medically evacuated** to Frankfurt
  University Hospital; Germany does not appear in WHO's country summary table (`spread_summary.json`).
* **South Africa** — no laboratory-confirmed cases (NICD, 29 June, `flexible_summary.json`);
  preparedness only.

**Anchor dates (as-of date of the latest reliable reported counts, per country):**

* **DRC — `anchor_date` = 2026-08-02**: **3,802** cumulative confirmed cases and **1,707** confirmed
  deaths (INSP SitRep N°080 of 02-08-2026, via `DRC_numerical_data_daily.csv` + its metadata; 727
  recoveries).
* **Uganda — `anchor_date` = 2026-07-28**: **20** confirmed cases and **2** confirmed deaths (MoH
  dashboard `dashboard_as_of_date` 2026-07-28; case series ends 2026-07-28; identical to the
  2026-07-21 snapshot). This is also the date of the end-of-outbreak declaration. The two anchors are
  kept per-country rather than forced to one date.

**Reconciliation where in-repo sources disagree on matching dates (rule: WHO / national MoH over aggregators):**

* **30 July, DRC.** AFP/Medical Xpress (2 Aug), WSWS (3 Aug) and NAN (3 Aug) all cite **WHO** for
  3,605 cases / 1,587 deaths as of 30 July; Al Jazeera (30 July), citing a government update, gives
  3,442 / 1,521, and Al Jazeera (31 July), citing the DRC ministries of communication and public
  health, gives 3,532 / 1,556 (`other_findings_summary.json`). The repo's INSP series gives **exactly
  3,605 / 1,587 for 2026-07-30**, so INSP and WHO agree and the ministry-of-communication figures are
  a lagging channel (their 3,442 / 1,521 corresponds to INSP's 28 July position, between 3,360 on
  27 July and 3,605 on 30 July). **INSP is used throughout.**
* **Uganda counts.** WHO weekly external situation report 11 (data as of 26 July) counts **21 cases
  (20 confirmed + 1 probable)** and **3 deaths (2 confirmed + 1 probable)**, CFR 14.3%; Africa CDC
  and the MoH dashboard count **20 / 2**, CFR 10.0% (`spread_summary.json`). WHO is the more
  authoritative classifier, so WHO's 21 / 3 is used as a **known floor on truth** while the *reported
  confirmed* numerator stays 20 / 2. This single discrepancy remains the largest *measured* driver of
  Uganda's death undercount.
* **Uganda declaration basis.** Al Jazeera (42 days from the 16 June discharge of the last locally
  infected patient) vs Xinhua (an **early** declaration justified by full epidemiological
  characterisation, last discharge 16 July) vs Matooke Republic (countdown would have ended
  ~27 August). Flagged, not resolved; the possibility that the declaration was early is priced into
  Uganda's lower tail, not its median.
* **Contact-tracing coverage.** STAT/AP "<9% of expected contacts" vs Euronews/Al Jazeera/Africanews
  "77–80% of identified contacts" vs Africa CDC's 97,000-expected/10,000-identified split. Different
  denominators; treated as two distinct signals (identification vs follow-up), never averaged.

---

## 3. DRC — shared CFR structure (input to both metrics)

**Observed at the anchor (2026-08-02):**

1. **Crude CFR:** 1,707 / 3,802 = **0.44897 → 44.90%** (INSP's own stated figure for the day: 44.9%).
2. **Resolved-outcome CFR:** 1,707 / (1,707 + 727) = 1,707 / 2,434 = **0.70131 → 70.13%**;
   3,802 − 2,434 = **1,368 cases (36.0%) have no recorded outcome**.
3. **Provincial CFRs among confirmed cases (INSP, 2 August):** North Kivu **68.8%** (414 cases /
   285 deaths, post-harmonisation), Tshopo 71.4%, Haut-Uélé 55.7%, Ituri **41.7%**, South Kivu 33.3%.
   INSP itself reads the **27-point North Kivu–Ituri gap as the mark of very late detection**, not of
   differing severity.
4. **Trajectory of the crude CFR (WHO weekly):** 32.1% (5 July) → 36.6% (12 July) → 39.9% (19 July)
   → 44.1% (26 July) → 44.9% (INSP, 2 August). WHO attributes the rise to *delayed case detection,
   late presentation and the persistently high community-death share* — **not** to increased severity.
5. **Deaths added per case added in the anchor week:** cases 3,262 → 3,802 = **+540**; deaths
   1,437 → 1,707 = **+270**; ratio 270 / 540 = **50.0%**, above the 44.9% cumulative level, i.e.
   deaths are still accruing faster than cases. WHO (1 August, data to 30 July) reports the week to
   30 July as the highest weekly total so far, **567 cases and 296 deaths** (296/567 = 52.2%).
   This is the "detection ceiling" signature the medRxiv preprint of 17 July described (flat/slower
   case growth with a rising death-to-case ratio ⇒ saturated detection).

**Censoring-adjusted CFR among *reported* cases (φ_r).** Deaths resolve faster than recoveries, so
44.90% is biased low and 70.13% biased high (Africa CDC and INSP both footnote that a ratio computed
on daily/cumulative counts understates the true ratio). With a ~10-day lag between case
confirmation and death registration, and using a lagged denominator that is already on the
post-22-July harmonised basis (no rescaling needed this week, unlike the prior run):

* cases(2026-07-23) = 2,973 → 1,707 / 2,973 = **0.5742**
* 7-day lag: cases(2026-07-26) = 3,262 → 1,707 / 3,262 = 0.5233
* 14-day lag would cross the 22 July harmonisation discontinuity and is not used.

→ **φ_r ≈ 0.575**, bracketed by [0.449, 0.701] and, on defensible lag choices, [0.52, 0.66].

**Expected/true CFR (φ_t) — three references, all in-repo:**

* **(Labelled external benchmark)** Historical BDBV case-fatality range **25%–51%**, from the
  PRISMA-ScR scoping review of 4,379 records / 100 studies (Boatemaa, Osei & Forkuo, *BMC Infect
  Dis*, 9 July 2026) in `data/web_research/flexible_summary.json` (`confidence: high`), **independently
  corroborated in the same record by US CDC MMWR (11 June 2026) citing 25%–50% for the 2007 and 2012
  BDBV outbreaks**. Treated as uncertain and as an outbreak-average band. With no licensed
  therapeutic or vaccine for BDBV, ~63% of confirmed deaths occurring outside treatment centres, and
  the PARTNERS/EBO-PEP trials having enrolled only **22 participants cumulatively by 1 August**
  (`pharma_summary.json`), the **upper half** of the band is the relevant region:
  φ_t ≈ **0.43** central, 0.35–0.51 range.
* **Best-ascertained in-repo subgroup — frontline health personnel, Ituri, 2026-08-02:** 140
  confirmed, **43 deaths**, 71 recovered, 23 still hospitalised (`context_summary.json`).
  Crude 43/140 = **0.3071**; resolved 43/(43+71) = 43/114 = **0.3772**; resolution completeness
  114/140 = **81.4%** against the national 2,434/3,802 = **64.0%** — i.e. this cohort is *more*
  resolved than the national series, so its resolved CFR is the *less* upward-biased of the two.
* **Best-ascertained geography:** Ituri province 41.7% vs North Kivu 68.8%; and, at zone level, the
  medRxiv CFR-heterogeneity preprint (30 July 2026, data through 20 July) reports crude ratios of
  **28.3% to 68.5%** across the 14 zones with ≥20 cases, with greater mapped clinical-facility
  availability associated with lower reported fatality (OR 0.67, 0.48–0.96) and greater distance to
  the nearest hospital with higher reported fatality (1.46, 1.06–2.00), concluding that these ratios
  **index surveillance heterogeneity and ascertainment rather than biological severity**. The 28.3%
  floor is the best-ascertainment reference.

**Ratio of death- to case-reporting rates, r_D / r_C = φ_r / φ_t** (the censoring factor cancels,
because it applies to the reported and the true series alike):

| Reference for φ_t | Arithmetic | r_D / r_C |
|---|---|---|
| Benchmark band, upper limit 0.51 | 0.575 / 0.51 | **1.13** |
| Benchmark band, central 0.43 | 0.575 / 0.43 | **1.34** |
| Frontline-worker cohort, crude-to-crude | 0.4490 / 0.3071 | **1.46** |
| Best-ascertained zone floor, crude-to-crude | 0.4490 / 0.2830 | **1.59** |
| Benchmark band, lower region 0.35 | 0.575 / 0.35 | **1.64** |
| Frontline-worker cohort, resolved-to-resolved | 0.7013 / 0.3772 | **1.86** |

→ **r_D / r_C ≈ 1.40 central, 1.10–1.75 range** (up from 1.35 last week, because the crude CFR rose
44.0 → 44.9% while the best-ascertained cohort's resolved CFR *fell* as its outcomes completed).
Direction: **deaths are ascertained better than cases** — the classic Ebola signature of an elevated
apparent CFR driven by missing mild and moderate survivors (only 727 of 3,802 reported cases are
recorded recoveries against 1,707 deaths). The frontline and best-zone references are held *above*
the chosen central value deliberately: health workers get earlier, better care and are younger, and
low-CFR zones have better access, so part of their lower CFR is real prognosis rather than
completeness.

---

## 4. DRC — cases

**Level anchor (labelled external benchmark, in-repo).** `other_findings_summary.json`: STAT
News/AP (22 July 2026) reports **WHO estimating the true scale at two to four times official
figures**; Al Jazeera (25 July 2026) reports the **WHO Director-General warning actual cases could be
"more than double"** government figures. The repo flags the multiplier as unresolved between the two
and marks the record `confidence: med`. Factor 2–4 → reporting_rate **0.25–0.50**. This remains the
most authoritative in-repo quantification of case underreporting and sets the centre of the
distribution; nothing more recent in the repo supersedes it.

**Signals pointing down (worse ascertainment):**

| Signal | Arithmetic / value at or near the anchor | Direction, magnitude |
|---|---|---|
| Contact-identification denominator (Africa CDC DG via Xinhua, 22 July; repeated by WSWS 3 Aug) | ~**97,000** contacts should have been traced; ~**10,000** identified (10.3%), 8,500 actively followed (8.8%). INSP's own listed base at the anchor = **18,276** = **18.8%** of 97,000 | Most transmission unobserved; strongly down. Contacts ≠ cases, so used for the low tail, not the median |
| Transmission outside known chains | WHO AFRO RD (17 July): **>80% of new cases identified outside known contact lists**; STAT/AP (22 July): ~80% from unknown chains; Africa CDC: >70% of new cases and 60% of new deaths arise in communities | Down: detection is reactive, not chain-based |
| Contact follow-up of *listed* contacts | **79.2% (14,466 / 18,276)** on 2 August vs the 95% operational threshold, down from 80.1% the previous day; 2,062 contacts not seen, **76.5% of them in just three Ituri zones** — Mangala (904 not seen, 43.7% follow-up), Fataki (51.8%) and Bunia (61.8%); North Kivu 74.7% with 152 lost to follow-up and **915 never seen**; Haut-Uélé 66.7%; Tshopo transmitted nothing. **Kambala, Logo and Damas have cumulative cases but no contact listed at all** | Down, moderate — and the trend is adverse (82% mid-July → 78.3% on 28 July → 79.2% now) |
| Alert funnel | 2 August: 1,265 alerts managed, 1,164 investigated within 24 h (**92.0%**) — but Ituri only **81.5% (433/531)** on a provincial table whose internal sums do not balance (9-alert discrepancy), Haut-Uélé presented **no** alert slide and Tshopo **no** deck, so both are excluded from the national total. North Kivu's completeness is **25 of 34 health zones (73.5%)**. Upstream, the safe-burial pillar measured an alert *reporting* rate of only **40% (11 of 25)** in Ituri (15 July). Product 0.40 × 0.92 ≈ **0.37** as a crude per-event detection proxy | Down; supports a ~0.215 low tail |
| Test positivity | Ituri **25.2% (53/210)** on 2 August, 23.1% on 1 August, 27.1% on 31 July, 25.7% on 30 July (peak 51.3% on 25 July); North Kivu **13.6% (18/132)**; Haut-Uélé 1 of 4 samples; South Kivu cumulative 3/296 = 1.0%; Tshopo cumulative 7/51. Uganda 20/2,482 = **0.81%** ⇒ Ituri:Uganda ≈ **31:1** | Still far above any "adequate testing" level ⇒ down; but the halving since 25 July is a genuine improvement (see up-signals) |
| Care-seeking / facility avoidance (newly quantified) | AP via ABC News (3 Aug) / Taipei Times (4 Aug), citing UNFPA: Ituri weekly maternal deaths **3.1 → 5.8**, share of maternal deaths **outside** health centres **9.1% → 17.4%** (25 May–19 July); prenatal registrations at one Bunia clinic **~60/month → ~10/month**; at least **12 attacks on health facilities** since mid-May | Down: direct measurement that people are not reaching facilities, so mild/moderate Ebola cases are not either |
| Acceptance shock at the anchor | New North Kivu resistance wave 30 July–1 August: coffin forced open at Kyaghala (Butembo) with young men handling a suspected Ebola body unprotected; ambulance stoned in Beni's Cité Belge opposing transfer of a suspected patient; **Crinovic hospital and the Zawadi health post burned** in Butembo (Radio Okapi / Congo Quotidien, 3 Aug; Radio Moto, 30 July). Butembo is the provincial epicentre | Down, and *new* since the prior run |
| Responder pay / strikes | Mongbwalu protest dispersed with tear gas and warning shots on 3 August over **three months of unpaid salaries** and a **halving of the daily risk premium from US$25 to US$12** at Elikya, Rwampara and Lita; earlier strike resumption within 24 h of the PM's Ituri visit; AP reports many health workers leaving their posts over non-payment | Down: surveillance labour supply is unstable at the anchor |
| Insecurity / access | ~90% of cases in remote Ituri; M23 control of Goma (and an M23-ordered Goma–Butembo transport suspension); ADF; Makeke point of control not operating for insecurity; OCHA: **76 security incidents, ≥45 injured** since 15 May; nine of twelve health posts closed in Djugu's Heritage health area | Down; whole sub-areas effectively unsurveyed |
| Extension provinces barely covered | Haut-Uélé: **1 of 13** planned laboratories operational, **30.3% (10/33)** of points of entry activated, no alert-management slide on 1–2 August; Tshopo: **21.1% (4/19)** of PoEs, no deck at all on 2 August, non-conforming specimens and samples arriving without investigation forms | Down for ~10% of the affected geography |
| Analysis-base completeness | INSP's own published analyses for 27 July rest on partial DHIS2 extracts: notification-week curve **2,931 of 3,360** cases (87.2%), symptom-onset curve **2,567** (76.4%), age/sex pyramid 2,837, mortality pyramid **864** of confirmed deaths (58.1%) | Down (documentation), and a caution on any zone-level inference |
| Care-avoidance narratives | "Those who go to the ETC must die" (HumAngle); rumours and fear of isolation deter testing; **18** suspected patients absconded untraced after the Mongbwalu ETC arson; up to 10 patients fled Nyakunde in July; INSP footnote on integrating "confirmed cases still in the community and cases of absconding" | Down: mild cases and absconders never confirmed |
| Displacement / mobility | Ituri ~7 M people with ~13% displaced (SSHAP); >1.15 M IDPs nationally; Kigonze site 18,000–20,000 people with ~45 deaths since May of which only **20 confirmed as Ebola**; Flowminder D+31 destination shares Lita 21.55%, Nizi 16.33%, Bambu 11.98% (Kilo 7.35% dropped in canonicalisation) — the least-observed zones; IDP matrices stop **2025-12-22**, so no concurrent displacement layer | Down (structural, not directly quantifiable) |

**Signals pointing up (better ascertainment than the pessimists imply):**

* **Testing is catching up with need.** Ituri apparent positivity fell from **51.3% (25 July)** to
  **25.2% (2 August)** on a similar or larger sample base (224 → 210–290 documented samples/day),
  i.e. more suspects tested per confirmed case.
* **Laboratory network:** 1 → 16 labs by 17 July (WHO AFRO statement) and **19 diagnostic
  laboratories and testing units** operational across Ituri, South Kivu, Tshopo, Haut-Uélé and North
  Kivu plus INRB Kinshasa and Goma by 26 July; six RadiOne machines received for Haut-Uélé; South
  Kivu analysing **94% of samples within a day** of collection.
* **Contact base growing fast:** 15,440 listed on 25 July → **18,276 on 2 August (+18.4% in 8 days)**,
  lifting identified-vs-expected from 15.9% to 18.8%.
* **Re-sampling and active case-finding:** 18 positive re-samplings in Ituri on both 1 and 2 August.
* **Reported counts rising steeply** — WHO's highest weekly total yet (567 cases / 296 deaths to
  30 July) mechanically improves the reporting rate if true incidence is not rising as fast.
* **Retrospective reconciliation keeps adding previously uncounted material**, i.e. the system is
  catching up: WHO quantifies that of the 839 additional cases and 470 additional deaths reported
  between 19 and 26 July, **272 cases (32.4%) and 174 deaths (37.0%) came from retrospective data
  reconciliation (batch reporting)**; Africa CDC (via Al Jazeera, 30 July) attributes the ~50% weekly
  jump in deaths to a backlog; on 2 August North Kivu attached **9 earlier deaths** retrospectively
  and Haut-Uélé raised cumulative deaths 30 → 34.
* **Capacity and policy:** >800 treatment beds, >21,000 community workers trained (WHO AFRO, 17 July);
  free healthcare in Ituri announced at the 31 July council of ministers; a call-and-listening centre
  for community alerts; UNHAS flying samples; Africanews (25 July) reporting rising voluntary
  presentation in Bunia.

**Chosen distribution — DRC cases `reporting_rate`:** median **0.360**, 50% CI **[0.290, 0.450]**,
90% CI **[0.215, 0.580]** → factor median **2.78×**, 90% **1.72×–4.65×**.
The 90% interval brackets WHO's stated 2–4× (0.25–0.50), with a lower tail for the
detection-ceiling / <9%-contact-identification reading and an upper tail for the
"harmonisation keeps catching up" reading. The median is nudged from the prior run's 0.350 to 0.360:
positivity halved, contacts listed grew 18%, labs 16 → 19, and reported counts hit a record week —
against which the new Butembo/Beni acceptance shock, the escalating pay strike, the falling
follow-up rate and the newly quantified facility avoidance argue for only a marginal improvement.
The 90% width is essentially unchanged (0.38 → 0.365 in rate space) because the underlying mechanism
uncertainty has not resolved.
**Implied true cumulative cases:** 3,802 / 0.360 = **≈10,560** (50%: 8,450–13,110;
90%: 6,560–17,680).

---

## 5. DRC — deaths

| Signal | Arithmetic / value | Direction, magnitude |
|---|---|---|
| **Direct in-repo audit of missed deaths** (INSP/AfroWHO, Mongbwalu, 1 Apr–14 May) | Retrospective review of 256 hospital records found **57 hospital deaths**; a meeting with five health-area nurses surfaced **45 further community deaths never notified** → 45/(57+45) = **44.1% unnotified**, reporting rate 57/102 = **0.559** at that time | The single most direct measurement, but from the pre-scale-up phase; anchors the upper-mid region |
| **Post-mortem swab coverage of Ituri death alerts** (burial pillar, daily) | 2 Aug: **60 swabs / 99 death alerts = 60.6%** (81 safe burials, 82%); 1 Aug 34/71 = 47.9%; 30 Jul 42/96 = 43.8%; 26 Jul 47/78 = 60.3%; 25 Jul 40/65 = 61.5%; 23 Jul 49/89 = 55.1%; 14 Jul 37/81 = 45.7% ⇒ mean ≈ **55%**. Cumulative since 20 May: **3,247 alerts / 2,629 safe burials = 81.0%** (to 1 Aug). Only **16 of Ituri's 32 health zones** reported burial data on 2 Aug (13 of 32 = 40.6% on 1 Aug) | Down. Death alerts include non-Ebola deaths, so this is *not* itself the death reporting rate; combined with ~40% alert reporting it gives 0.40 × 0.55 ≈ **0.22** as an extreme low reference only |
| **Post-mortem swab refusal — INSP's #1-ranked challenge every day to 2 August** | Stated impact: "delayed confirmation and **under-estimation of cases**". 2 Aug: **nine refusals** in Ituri (Nia-Nia 5, Mandima 2, Bunia 1, Nyankunde 1); 1 Aug: two refusals at Mandima linked to disbelief that the disease exists, with resistance persisting at Mambasa, Nyankunde, Mandima, Aru and Bambu; six refusals on 26 July | Down: refused swabs become probable-or-discarded, never confirmed |
| Community-death share (channel, not loss) | WHO: **62.8% (186 of 296)** of confirmed deaths in 20–26 July were community deaths; Al Jazeera (30 July): **63%** over the preceding two weeks occurred outside treatment centres; WHO AFRO (17 July): ~two-thirds of deaths in communities among people who never reached a facility. WHO adds that ~**30%** of "community deaths" actually occur in **non-designated health facilities**. At the anchor: 14 of Ituri's 23 confirmed deaths (60.9%) were community deaths, and **209 of North Kivu's 285 cumulative confirmed deaths (73.3%)** occurred in the community | Neutral-to-down: these deaths *are* being swabbed and counted, so the share measures channel, not loss — but every failure of that channel is a permanent loss |
| Where the channel *does* hold | North Kivu swabbed and secured **all 42 bodies notified** on 2 August and all 33 on 1 August; 43 of its community deaths were swabbed with 34 receiving a safe burial (30–31 July) | Up: the loss in North Kivu is upstream of notification, not at the swab |
| Probable deaths excluded from confirmed counts | **56** potential probable cases (unswabbed deaths with an epi link) under validation on 17 June across ten health zones; standing INSP footnote that community suspected deaths are "under in-depth investigation for possible reclassification as non-cases or probable cases" | Down: a standing pool of true deaths outside the confirmed count |
| Unsafe / clandestine burials, burial-capacity gaps | Continued clandestine unsafe burials (CONAFOD via Radio Okapi, 20 July); burial-supply shortages and health zones still without operational burial teams (STAT/AP, 22 July); on 30 July only **54 of 96** Ituri alerts were buried safely, **12 failed and 31 were postponed**; unprotected body handling at Kyaghala (31 July) | Down |
| Harmonisation asymmetry (deaths catch up faster than cases) | 22 July integration: deaths **+22.85%** vs cases +14.55%. WHO week to 26 July: **37.0%** of added deaths vs 32.4% of added cases came from retrospective reconciliation. 2 Aug: North Kivu's cumulative deaths advanced **23** although only 14 were recorded in 24 h (9 attached retrospectively); Haut-Uélé 30 → 34. INSP footnote since 25 May: "deaths among confirmed cases are underestimated because diagnostic confirmation is late" | Down at any instant, and a caution against pushing r_D much above r_C |
| Documentation of deaths | INSP's mortality pyramid covered only **864** of the confirmed deaths on 27 July (58.1% of the then-cumulative 1,487) | Down (documentation, not necessarily ascertainment) |
| CFR structure (§3) | r_D / r_C ≈ **1.40** (1.10–1.75) | Deaths better ascertained than cases, moderately |
| **Bottom-up funnel, calibrated to the observed community share** | Let s = true share of deaths occurring outside designated treatment centres, c = capture there, 0.95 inside. Reporting rate r_D = s·c + (1−s)·0.95, and the *observed* confirmed share outside = s·c / r_D must equal ~0.628. With s = 0.75, c = 0.55 → r_D = 0.75×0.55 + 0.25×0.95 = 0.4125 + 0.2375 = **0.650** and observed share 0.4125/0.650 = 63.5% ✔. With s = 0.85 → c solves 0.85c(1−0.628) = 0.628×0.1425 ⇒ 0.85c = 0.2406, r_D = 0.2406 + 0.1425 = **0.383** and observed share 62.8% ✔ | Identifies r_D only up to s: **0.38–0.65**, central ≈ **0.50** |
| Unquantified local claims | Djugu sector chief reporting **>100 local deaths** not confirmed by authorities (Radio Okapi, 15 July); Kigonze camp ~45 deaths since May with only 20 confirmed as Ebola | Down; informed the lower tail only |

**Chosen distribution — DRC deaths `reporting_rate`:** central taken from the CFR link,
1.40 × 0.360 = **0.504 → 0.500**, cross-checked against the funnel (0.38–0.65, central 0.50) and the
Mongbwalu audit (0.559, early phase) on the high side and the alert/refusal/probable-pool signals on
the low side. Median **0.500**, 50% CI **[0.415, 0.600]**, 90% CI **[0.300, 0.740]** → factor median
**2.00×**, 90% **1.35×–3.33×**.
Raised from the prior run's 0.470 because (a) r_D/r_C rose to 1.40 as the crude CFR rose to 44.9%
while the best-ascertained cohort's resolved CFR fell to 37.7%, (b) the funnel calibrated to the
62.8% observed community share now centres on ~0.50, and (c) North Kivu is swabbing 100% of notified
bodies at the anchor.
**Implied true cumulative deaths:** 1,707 / 0.500 = **≈3,414** (50%: 2,845–4,113;
90%: 2,307–5,690).

**Joint coherence check.** Implied true crude CFR at the anchor = 3,414 / 10,560 = **32.3%**;
un-censoring with the same factor used for the reported series (0.4490 / 0.575 = 0.781) gives an
eventual true CFR of 32.3% / 0.781 = **41.4%** — inside the labelled 25–51% BDBV band and in its
upper half, as the no-therapeutics / late-presentation setting requires. At the joint extremes:
(r_C 0.215, r_D 0.300) → 5,690 / 17,680 = 32.2% crude ≈ 41.2% eventual;
(r_C 0.580, r_D 0.740) → 2,307 / 6,555 = 35.2% crude ≈ 45.1% eventual. Both tails stay inside the
benchmark band, so the two metric distributions are mutually consistent as well as individually
defensible. Implied r_D / r_C = 0.500 / 0.360 = **1.39**, matching the 1.40 target.

---

## 6. Uganda — cases

| Signal | Arithmetic / value | Direction |
|---|---|---|
| **Known probable case excluded from the confirmed count** | WHO weekly SitRep 11 (data as of 26 July): **21 cases = 20 confirmed + 1 probable**. Confirmed-only reporting therefore captures at most 20/21 = **0.952** of cases already known to WHO | Down, small and *measured* |
| Test positivity | 20 confirmed of **2,482** persons tested = **0.806%** at the anchor (1.2% at 1,787 samples on 2 July; 0.89% at 2,242 on 13 July). Compare Ituri 25.2% ⇒ ratio ≈ **31:1** | Up, strong: testing volume far exceeds true burden ⇒ few symptomatic cases missed |
| Alert verification | **594 of 604** alerts verified = **98.3%** | Up, strong |
| Contact tracing closed out | 831 listed / **821 completed** 21 days / **0 active**; WHO (19 July): all **836** identified contacts completed 21 days, during which **6** secondary cases were detected | Up, strong: the chain was reconstructed, not inferred |
| Outcome completeness | 2 deaths + 18 recoveries = **20 of 20** outcomes resolved ⇒ no censoring, no "lost" patients | Up |
| Outbreak now closed | Last confirmed case **2026-06-21** = **37 days** before the anchor; last patient discharged 16 July; MoH **declared the outbreak over on 28 July 2026**; the MoH's own declaration post states the event arose from a *fully documented importation with the source identified, all confirmed cases epidemiologically linked, transmission chains reconstructed and all identified contacts placed in institutional quarantine* | Up: bounds any hidden chain to a small, mild one |
| Observed CFR vs benchmark | 2/20 = **10.0%** (WHO with probables: 3/21 = 14.3%), far *below* the 25–51% BDBV band. Naively φ_r/φ_t = 0.10/0.43 = 0.23 would imply deaths reported ~4× worse than cases | Deliberately down-weighted: N=20 with all outcomes resolved; 15/20 were imported cases detected at screening or contact follow-up and treated early at Mulago; the band derives from community-based, late-presenting outbreaks. The *mechanism* it points at (a fatal case classified probable, not confirmed) is exactly the WHO probable death, so it is carried into the **deaths** row, not the cases row |
| Residual importation leakage | 15 of 20 cases imported from a ~2.8×-undercounted DRC epidemic; **7** official PoEs carrying **4,357 mean daily / 30,500 weekly** passengers into Uganda; border closed from 27 May pushing movement to informal routes; documented **defiance of the border-market closure** at Mpondwe-Lhubiriha (27 May); WHO repeatedly assessing importation risk as high because of "possible informal crossings linked to border closures"; Africa CDC naming Mahagi, Aru and Ariwara as sustaining cross-border risk | Down, moderate: mild imported infections recovering at home in border districts would not appear |
| Declaration-basis discrepancy | Xinhua says the ministry justified an **early** declaration; Al Jazeera says the full 42 days were completed from 16 June; Matooke Republic implied ~27 August. If early, slightly less assurance that no low-grade chain was running | Widens the lower tail, not the median |
| Weak independent corroboration | The medRxiv mobility-network model (25 June) projected containment to **~22 cases and 2 deaths** in Kampala under an agile response — a projection, not an observation, but consistent with a true total near 20–24 | Up, weak |

**Chosen distribution — Uganda cases `reporting_rate`:** median **0.860**, 50% CI **[0.780, 0.925]**,
90% CI **[0.620, 0.965]** → factor median **1.16×**, 90% **1.04×–1.61×**.
Construction: true = 20 confirmed + 1 probable (≈85% likely a true case) + M unpresenting
mild/imported infections, M with median ≈2 and a 95th percentile ≈11.
Nudged up marginally from the prior 0.850 because the chain is now closed and declared over with 37
zero-case days and no new probable added by WHO's 26 July report. **Not set to 1.0**: WHO's own count
already exceeds the confirmed count by one case, so perfect ascertainment is excluded by the data.
**Implied true cases:** 20 / 0.860 = **≈23.3** (90%: 20.7–32.3).

---

## 7. Uganda — deaths

| Signal | Arithmetic / value | Direction |
|---|---|---|
| **Known probable death excluded from the confirmed count** | WHO: **3 deaths = 2 confirmed + 1 probable**, CFR 14.3% — stable across WHO reports from 30 May to the weekly SitRep 11 of 26 July. Africa CDC and the MoH dashboard report 2 (CFR 10.0%). Per the authority rule, WHO's classification governs ⇒ confirmed-only deaths capture **2/3 = 0.667** of the deaths *already known to WHO* | Down, large and **directly measured** — the dominant driver |
| Facility-based fatal cases | Both confirmed deaths occurred in care (the first died 15 May at a Kampala facility and was confirmed post-mortem); Al Jazeera notes both deaths were of people from DR Congo; **no community-death stream was ever reported in Uganda**, in contrast to DRC's 62.8% | Up: no evidence of an unobserved fatal channel |
| Surveillance sensitivity for an unexplained VHF death | 594/604 alerts verified (98.3%); 5,465 travellers screened; four operational laboratories including mobile labs at Bwera (Kasese) and Arua City with <24 h turnaround | Up: an unexplained VHF death in a border district would very likely alert |
| Low observed CFR | 10.0% confirmed-only (14.3% with probables) vs the labelled 25–51% band | Ambiguous; read here as "one fatal case sits in the probable bucket", which is precisely the measured 2/3 shortfall. Allowed to widen the lower tail (a wholly unobserved fatal importation in Ntoroko/Kasese/Bundibugyo) rather than move the median |
| Closure | Outbreak declared over 28 July with cumulative figures retained unchanged in Africa CDC briefs 74–76 (30, 31 July, 1 Aug) as historical totals; no further death added | Up: the count is now final on the reported side |

**Chosen distribution — Uganda deaths `reporting_rate`:** median **0.667** (= 2/3, from the WHO
confirmed+probable count), 50% CI **[0.560, 0.790]**, 90% CI **[0.380, 0.940]** → factor median
**1.50×**, 90% **1.06×–2.63×**. The upper tail (0.940) covers the ~10% chance that the probable death
is ultimately a non-case; the lower tail (0.380, true ≈5.3 deaths) covers an additional undetected
fatal importation in a border district, made slightly less likely than last week by the closure but
not excluded by the possibly-early declaration.
**Implied true deaths:** 2 / 0.667 = **≈3.0** (90%: 2.13–5.26).
**Implied Uganda true CFR** ≈ 3.0 / 23.3 = **12.9%**, still below the BDBV band — justified by the
case mix (early-detected importations, referral-hospital care, no community transmission) rather than
by missing deaths.

---

## 8. Why the countries and the metrics differ

* **DRC ≫ Uganda in both metrics** (2.78× vs 1.16× for cases; 2.00× vs 1.50× for deaths):
  Ituri positivity 25.2% vs Uganda 0.81%; ~9–19% of expected contacts ever identified in DRC vs
  836/836 contacts fully followed in Uganda; ~63% of DRC confirmed deaths occurring outside
  designated treatment centres with post-mortem swab refusal as INSP's daily #1 challenge (nine
  refusals on 2 August) vs both Ugandan deaths occurring in care; and DRC surveillance blackouts from
  M23/ADF insecurity, closed health posts, burned facilities and an escalating responder pay strike,
  with no Ugandan analogue.
* **DRC: deaths better ascertained than cases** (r_D 0.500 > r_C 0.360, ratio 1.39). Deaths are
  visible events actively swabbed post-mortem (North Kivu swabbed 42 of 42 notified bodies at the
  anchor); mild and moderate survivors never present (727 recoveries against 1,707 deaths among 3,802
  reported cases). Quantified by the elevated apparent CFR: 44.9% crude / 57.5% censoring-adjusted
  against 30.7% crude in the frontline-worker cohort, 28.3% in the best-ascertained zone and the
  25–51% historical band ⇒ r_D/r_C ≈ 1.40.
* **Uganda: deaths *worse* ascertained than cases** (r_D 0.667 < r_C 0.860) — the reverse ordering,
  for a different, mechanical reason: WHO's count contains one probable death that the confirmed
  count omits (1 of 3 deaths = 33%) but only one probable case out of 21 (4.8%), while Uganda's
  living-case ascertainment is demonstrably near-complete (0.81% positivity, 98.3% alert
  verification, all 20 outcomes resolved, all contacts closed out). Small denominators make one
  reclassification worth a third of the death count.

---

## 9. Implied corrected totals (context only — the CSV reports rates and factors)

| Country | Metric | Reported at anchor | Implied true (median) | 50% interval | 90% interval |
|---|---|---|---|---|---|
| DRC (2026-08-02) | cases | 3,802 | ≈10,560 | 8,450 – 13,110 | 6,560 – 17,680 |
| DRC (2026-08-02) | deaths | 1,707 | ≈3,414 | 2,845 – 4,113 | 2,307 – 5,690 |
| Uganda (2026-07-28) | cases | 20 | ≈23.3 | 21.6 – 25.6 | 20.7 – 32.3 |
| Uganda (2026-07-28) | deaths | 2 | ≈3.0 | 2.53 – 3.57 | 2.13 – 5.26 |

Implied DRC true crude CFR 32.3% (eventual ≈41.4%) — inside the labelled 25–51% BDBV band.

**Change vs the 2026-07-28 prior** (0.350 / 0.470 for DRC cases / deaths; 0.850 / 0.667 for Uganda):
DRC cases 0.350 → **0.360** (small improvement in testing, contact listing and lab coverage, offset
by a new acceptance shock in Butembo/Beni, an escalating pay strike and newly quantified facility
avoidance); DRC deaths 0.470 → **0.500** (r_D/r_C rose to 1.40, and the funnel calibrated to the
observed 62.8% community-death share now centres on ~0.50); Uganda cases 0.850 → **0.860** and
Uganda deaths 0.667 → **0.667** with slightly tightened tails (outbreak declared over 28 July, count
final, no new probable added).

---

## 10. Main uncertainties

1. **The applied benchmarks.** (a) *Historical BDBV CFR 25–51%* — Boatemaa, Osei & Forkuo,
   *BMC Infect Dis*, 9 July 2026, in `data/web_research/flexible_summary.json`, now corroborated in
   the same record by *US CDC MMWR* (11 June 2026) citing 25–50% for the 2007 and 2012 BDBV
   outbreaks. The review notes only 23% of included studies were BDBV-specific and that 42% had
   missing outcome data, so the band is wide and weakly determined. (b) *WHO true scale 2–4× / "more
   than double"* — STAT News/AP 22 July and Al Jazeera 25 July via
   `data/web_research/other_findings_summary.json`, which explicitly flags the multiplier as
   unresolved between the two renderings and marks the record `confidence: med`. It is WHO substance
   reaching the repo through news aggregators, not a WHO document, and it has not been refreshed
   since 25 July even though reported counts have risen 19% since. Both are the dominant sources of
   systematic error here.
2. **Backfill vs permanent loss — the largest conceptual risk.** WHO now *quantifies* the backfill:
   **272 of 839 added cases (32.4%) and 174 of 470 added deaths (37.0%)** in the week to 26 July came
   from retrospective data reconciliation, not from new events; Africa CDC attributes the ~50% weekly
   rise in deaths to a backlog. This estimate targets the *never-captured* fraction, but the
   observable gap at any instant mixes the two, and the WHO 2–4× anchor is itself an
   instantaneous reported-vs-true statement. If provincial databases keep being integrated (Tshopo's
   Wanie-Rukula is explicitly pending harmonisation), reported counts rise and the true reporting rate
   mechanically improves. The boundary between the two is not observable in this repo.
3. **φ_r (censoring adjustment).** The 10-day death-lag choice is coarse; φ_r anywhere in [0.52, 0.66]
   is defensible, which moves r_D/r_C between ~1.21 and ~1.53 and hence DRC deaths' median reporting
   rate between ~0.44 and ~0.55.
4. **Frontline-worker and best-zone CFRs as ascertainment references.** Health workers get earlier
   and better care and are younger, so part of their lower CFR is real prognosis, not completeness;
   the same applies to low-CFR zones. Both therefore *overstate* r_D/r_C to an unknown degree — the
   reason the central value (1.40) sits below the cohort- and zone-implied values (1.46–1.86). The
   frontline cohort is also internally inconsistent in the source: INSP's Ituri cumulative *fell*
   from 142 to 140 on 2 August in breach of its own non-regression rule, and the IPC pillar's 134
   diverges from the surveillance register's 140–142.
5. **The funnel's identifiability.** The bottom-up death funnel pins r_D only once the true share of
   deaths occurring outside designated treatment centres is assumed (0.75 → r_D 0.65; 0.85 → r_D
   0.38). The observed 62.8% confirmed share is consistent with both. This is why the DRC deaths 90%
   interval is deliberately wide (0.300–0.740).
6. **Uganda's probable case and death.** Uganda's entire death estimate hinges on one WHO-classified
   probable death that Africa CDC and the MoH do not count, on a base of two. If it is ultimately
   discarded as a non-case, Uganda's death reporting rate jumps to ≈0.95; that scenario is the 90%
   upper bound. Uganda's dashboard has also been static since 2026-07-21, so the anchor's *content*
   is a week older than its *as-of date*.
7. **No serology anywhere in the repo.** Neither the asymptomatic/subclinical BDBV fraction nor any
   seroprevalence survey appears in these files, so "true cases" here means *true symptomatic
   infections meeting the case definition*, not true infections. A material asymptomatic fraction
   would push both countries' case reporting rates lower than stated.
8. **Unquantified local claims.** The Djugu sector chief's ">100 local deaths" (Radio Okapi, 15 July),
   the 18 untraced ETC absconders (YouTube aggregator, 24 May) and the Kigonze camp death figures
   (Xinhua, 6 July) are low-confidence, single-source items; they informed the shape of the lower
   tails but not the medians.
9. **Extension-province blind spots are not separately priced.** Haut-Uélé (1 of 13 labs, 30.3% of
   PoEs, no alert slide on 1–2 August) and Tshopo (21.1% of PoEs, no deck on 2 August) are excluded
   from national alert denominators on the anchor date. They hold a small share of the reported
   burden but plausibly a larger share of the unreported one; the national estimate averages over
   them.
10. **Mobility layers are structural, not observational, for ascertainment.** The IDP matrices stop at
    2025-12-22, the March Flowminder "inflow" file is byte-identical to the outflow file, the
    short-trip matrices repeat one cohort-level profile per origin, and Kilo (7.35% at D+31) was
    dropped in canonicalisation. They support the *where* of under-observation (outflow into
    Lita/Nizi/Bambu/Kilo) but cannot quantify a reporting rate.

---

## 11. Self-check performed

* **Range:** `reporting_rate` ∈ (0,1] on all four (country × metric) distributions (0.215–0.965);
  `underreporting_rate` ∈ [0,1) (0.035–0.785); `underreporting_factor` ≥ 1 (1.04–4.65). ✔
* **Cross-quantity coherence**, all five quantiles per (country, metric):
  * DRC cases: 1−0.360=0.640; 1−0.290=0.710 (hi50); 1−0.450=0.550 (lo50); 1−0.215=0.785 (hi90);
    1−0.580=0.420 (lo90). 1/0.360=2.7778→2.78; 1/0.450=2.2222→2.22 (lo50); 1/0.290=3.4483→3.45
    (hi50); 1/0.580=1.7241→1.72 (lo90); 1/0.215=4.6512→4.65 (hi90). ✔
  * DRC deaths: 1−0.500=0.500; 1−0.415=0.585 (hi50); 1−0.600=0.400 (lo50); 1−0.300=0.700 (hi90);
    1−0.740=0.260 (lo90). 1/0.500=2.00; 1/0.600=1.6667→1.67 (lo50); 1/0.415=2.4096→2.41 (hi50);
    1/0.740=1.3514→1.35 (lo90); 1/0.300=3.3333→3.33 (hi90). ✔
  * Uganda cases: 1−0.860=0.140; 1−0.780=0.220 (hi50); 1−0.925=0.075 (lo50); 1−0.620=0.380 (hi90);
    1−0.965=0.035 (lo90). 1/0.860=1.1628→1.16; 1/0.925=1.0811→1.08 (lo50); 1/0.780=1.2821→1.28
    (hi50); 1/0.965=1.0363→1.04 (lo90); 1/0.620=1.6129→1.61 (hi90). ✔
  * Uganda deaths: 1−0.667=0.333; 1−0.560=0.440 (hi50); 1−0.790=0.210 (lo50); 1−0.380=0.620 (hi90);
    1−0.940=0.060 (lo90). 1/0.667=1.4993→1.50; 1/0.790=1.2658→1.27 (lo50); 1/0.560=1.7857→1.79
    (hi50); 1/0.940=1.0638→1.06 (lo90); 1/0.380=2.6316→2.63 (hi90). ✔ (all within 2-dp / 3-dp rounding)
* **Ordering** `lo90 ≤ lo50 ≤ median ≤ hi50 ≤ hi90` verified row by row on all 12 rows. ✔
* **Per-country and per-metric differences justified from the data** (§8). ✔
* **6 rows per country** (3 quantities × 2 metrics), 12 rows total; header exactly
  `forecast_date,anchor_date,country,metric,quantity,median,lo50,hi50,lo90,hi90`; rates to 3 dp,
  factors to 2 dp; **no** `horizon` / `days_from_anchor` columns. ✔
* **Every figure traces to a file listed in §1.** ✔
