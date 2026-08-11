# Current underreporting nowcast — 2026 Bundibugyo virus disease outbreak (DR Congo, Uganda)

**forecast_date:** 2026-08-11 (from run context; no clock available)
**Output:** `/home/user/Ebola-Forecast-Claude-all-data/forecasts/underreporting/2026-08-11.csv`
**Prior companion:** `reasoning/2026-08-04_underreporting.md` + `forecasts/underreporting/2026-08-04.csv`
(read and used as a prior to compare against, **not** copied; every number below re-derived from the
refreshed repo files).

This is a **present-state nowcast keyed to `anchor_date`** of the *permanent* undercount — cases and
deaths that will never enter the confirmed counts. It is **not** a late-reporting backfill estimate
and **not** a 1–4-week forecast of counts, regime or spillover. There are no horizon columns.

---

## 1. Sources actually read this run (all in-repo)

| File | Used for |
|---|---|
| `data/processed/DRC_numerical_data_daily.csv` | DRC daily cumulative confirmed cases / deaths / recoveries, suspected cases, suspects in isolation, suspects under investigation. Series tail now carries 4,209 / 1,916 / 828 on the row labelled **2026-08-08**. |
| `data/processed/DRC_numerical_data_daily_metadata.json` | Provenance (INRB-UMIE/BDBV2026-Data mirror of INSP sitreps); GitHub series `latest_date` **2026-08-08**, `latest_value` 4,209 cases / 1,916 deaths / 828 recoveries; INSP fallback record for **2026-08-07** pointing to **SitRep N°085 of 07-08-2026**; gap-fallback record for 2026-08-06 whose parsed values (5 / 53 / 3 / 4 / 2) are a **parse artefact** (see §2). |
| `data/processed/uganda/numerical_data_uganda_cases.csv` | Uganda daily/cumulative confirmed cases 2026-05-15 → **2026-07-28**; last new case 2026-06-21, then 37 consecutive zero days to the end of the series. |
| `data/processed/uganda/numerical_data_uganda_numerical_values.csv` | Uganda dashboard snapshots for 2026-07-21 **and 2026-07-28**, identical: 20 confirmed, 2 deaths, 18 recoveries, 15 imported / 5 local, 831 contacts listed, 821 completed 21 days, 0 active, 604 alerts / 594 verified, 2,482 persons tested, 5,465 travellers screened. |
| `data/processed/uganda/numerical_data_uganda_metadata.json` | `dashboard_as_of_date` = **2026-07-28**, `dashboard_updated_relative` "Updated 10 days ago"; `case_series_end` = 2026-07-28; `latest_total_persons_tested` 2,482. |
| `data/spread-summaries/spread_summary.json` | DRC country record (status **active**, last confirmed case **2026-08-07**, INSP N°081–085 and Africa CDC briefs 77–82 detail, WHO weekly external situation report 12); Uganda country record (status **ended**, MoH declared the outbreak over 28 July 2026, WHO SitRep 12 restating 20 confirmed + 1 probable / 2 confirmed + 1 probable); Wakiso district record (ended). |
| `data/context-summaries/context_summary.json` | Surveillance/data-quality records: Mongbwalu retrospective death audit; alert funnel to **7 August**; laboratory throughput and positivity to **7 August**; contact follow-up to **7 August**; harmonisation / internal-inconsistency log to 6 August; Haut-Uélé blind-spot record to 7 August; delayed initial detection. |
| `data/npi-summaries/npi_summary.json` | Ituri safe-burial pillar (death alerts, safe burials, post-mortem swabs, health-zone reporting completeness) to **7 August**; North Kivu / South Kivu burial pillar to **7 August**; points-of-entry activation and traveller screening to **7 August**; community feedback / rumour handling to 7 August. |
| `data/pharma-summaries/pharma_summary.json` | PARTNERS/EBO-PEP trial scale (22 participants at 1 August → **60 participants at 5 August**, 40 at CTE CME and 20 at CTE Elikya) — i.e. still no population-level therapeutic effect on the true CFR; CTE CME hygienists' strike interrupting admissions on 5 August. |
| `data/web_research/other_findings_summary.json` | **WHO true-scale benchmark (2–4× / "more than double")**; **WHO revision of the outbreak start to February 2026**; contact-tracing denominator discrepancy; WHO-vs-government count discrepancy; Uganda declaration-basis discrepancy; batch-reporting caveat; Ituri maternal-mortality doubling; **UNICEF collapse of routine services in the four hotspots**; Djugu ">100 local deaths"; ETC arson/absconders; Kigonze camp; presidential crisis meeting of 5 August. |
| `data/web_research/effectiveness_summary.json` | Contact-tracing coverage trend and the **10-vs-40 contacts-per-patient** quality comparison (Health Policy Watch, 7 August); >4-day test turnaround and MSF "hundreds of samples awaiting analysis"; burial-capacity gaps; health-facility closures; insecurity; **share of deaths outside treatment centres (63% two weeks to 30 July → 67% week to 7 August → 74% Ituri 24-h snapshot)**; responder-pay strikes to 6 August; Uganda containment incl. remdesivir for all patients. |
| `data/web_research/acceptance_summary.json` | Safe-burial refusal; treatment-centre avoidance and late presentation (>60% of deaths in the community before care); clandestine burials; Butembo/Beni resistance wave; **fear-driven avoidance of routine services (UNICEF, 7 August)**; late presentation and self-medication in Tchomia (61% zone CFR, 4 August); Uganda border-market non-compliance; residual distrust of Uganda's MoH. |
| `data/web_research/flexible_summary.json` | **BDBV historical CFR benchmark 25–51%** (BMC Infect Dis scoping review) corroborated by **US CDC MMWR 25–50%**; CFR-measurement-heterogeneity preprint (zone crude CFRs 28.3–68.5%); detection-ceiling and ascertainment-artefact preprints; long-run CFR trend preprint; epiforecasts BVDOutbreakSize nowcast (existence, no figures in repo); Ituri population denominators. |
| `data/raw/bdbv2026_mobility_data/README_bdbv2026_mobility_data.md` | Description of the mobility mirror and its coverage limits: IDP matrices end **2025-12-22**; March "inflow" file byte-identical to outflow; short-trip rows not origin-specific; **Kilo dropped in canonicalisation**; 7 Uganda-bound PoEs with **4,357 mean daily / 30,500 mean weekly** passengers; Flowminder D+31 shares Lita 21.55%, Nizi 16.33%, Bambu 11.98%, Nyankunde 6.8%, Tchomia 6.55% (Kilo 7.35% dropped). |

No external or remembered numbers are used. The two imported benchmarks (historical BDBV CFR band;
WHO 2–4× true-scale multiplier) are **labelled as such** in §3, §4 and §10, both taken from files in
this repo, and both treated as uncertain.

---

## 2. Frame: countries in / out, and the anchors

**Included:**

* **Democratic Republic of the Congo** — `status: active` in `spread_summary.json`; last confirmed
  case **2026-08-07**; 53 of 140 health zones and 246 of 3,104 health areas across five provinces
  (Ituri 28/36, North Kivu 12/34, Haut-Uélé 6/13, Tshopo 6/23, South Kivu 1/34). WHO's weekly
  external situation report 12 (data as of 2 August) calls it the **largest Bundibugyo virus disease
  outbreak ever recorded and the second largest Ebola outbreak in history**, still in an expansion
  phase.
* **Uganda** — a genuine cross-border transmission chain (15 imported + 5 locally acquired per the
  MoH dashboard; WHO reports 6 secondary cases detected during contact follow-up), so **not** a
  medevac-only import and therefore **in**, per the run instruction. **Caveat carried forward from
  the prior run:** Uganda's Ministry of Health **declared the outbreak over on 28 July 2026**
  (`spread_summary.json` status `ended`), and WHO's report of 2 August records the full 42 days as
  elapsed. Uganda therefore has **no ongoing transmission**; the estimate below is the **final
  cumulative undercount of a closed chain**, not the undercount of live transmission. It is retained
  because the run context names Uganda as a currently affected country and because a closed chain
  still has a permanent undercount worth quantifying. Readers should not read the Uganda rows as a
  statement about current transmission.

**Excluded, and why (single imported / medevac cases, no secondary transmission):**

* **France** — one imported case (an ALIMA intensive-care physician), `status: silent`; recovered and
  discharged 4 July; all five flight contacts completed 21 days with no secondary transmission.
* **Germany** — one US humanitarian worker infected in Bunia and **medically evacuated** to Frankfurt
  University Hospital; Germany does not appear in WHO's country summary table.
* **South Africa** — no laboratory-confirmed cases (NICD, 29 June, `flexible_summary.json`);
  preparedness only.

**Anchor dates (as-of date of the latest reliable reported counts, per country):**

* **DRC — `anchor_date` = 2026-08-07**: **4,209** cumulative confirmed cases, **1,916** confirmed
  deaths, **828** recoveries. Source: **INSP situation report N°085 for the reporting day of
  7 August 2026** (89 new confirmed cases; Ituri 73, North Kivu 12, Haut-Uélé 4; case fatality
  45.5%), independently restated by **Africa CDC executive situation brief No. 82 for the reporting
  date of 7 August 2026** (4,209 / 1,916 / 828; provincial case fatality 33.3% South Kivu to 67.0%
  North Kivu). Both via `spread_summary.json`.
  *Date-label reconciliation.* The GitHub-derived series in `DRC_numerical_data_daily.csv` carries
  4,209 / 1,916 / 828 on a row dated **2026-08-08**, and the metadata's `insp_fallback` record for
  **2026-08-07** points at SitRep N°085 of 07-08-2026 — i.e. a one-day
  publication-date-versus-reporting-day label offset in the upstream file. INSP's and Africa CDC's
  **reporting-day** dating (7 August) is used, per the rule that the more authoritative source wins.
  The row dated **2026-08-06** in the same CSV (5 cases / 53 deaths / 3 recoveries / 4 suspected /
  2 in isolation) is a **parse artefact**: it is non-monotonic in a cumulative series and is
  contradicted by INSP N°084's 4,120 / 1,887 for that reporting day. Excluded. The row dated
  2026-08-05 is blank for the confirmed columns; INSP N°083 gives 4,053 / 1,850.
* **Uganda — `anchor_date` = 2026-08-02**: **20** confirmed cases and **2** confirmed deaths, from
  **WHO's weekly external situation report 12, data as of 2 August 2026** — the latest *authoritative*
  as-of date for the Ugandan counts. The same report adds **1 probable case and 1 probable death**
  (21 cases, 3 deaths, CFR 14.3%) and records 42 days elapsed since the last confirmed case
  (21 June). The MoH dashboard (`dashboard_as_of_date` 2026-07-28) gives the identical confirmed
  20 / 2 with 18 recoveries, and Africa CDC briefs 74–82 (30 July → 7 August) restate 20 / 2
  unchanged as historical totals, so nothing has moved. The two anchors are kept per-country.

**Reconciliation where in-repo sources disagree (rule: WHO / national MoH over aggregators):**

* **DRC counts.** INSP (national institute) and Africa CDC agree exactly at the anchor
  (4,209 / 1,916). WHO's latest cut-off is 2 August (3,802 / 1,707), earlier than the anchor, and it
  matches INSP exactly on that date. **INSP is used throughout.** Earlier in the series the DRC
  Ministry of Communication's channel ran behind INSP (3,442 / 1,521 published as at 28 July, which
  is INSP's 28 July position interpolated between 3,360 on 27 July and 3,605 on 30 July); that
  lagging channel is not used for levels, only for the contact-follow-up percentages it publishes.
* **Uganda counts.** WHO SitRep 12 counts **21 cases (20 confirmed + 1 probable)** and **3 deaths
  (2 confirmed + 1 probable)**, CFR 14.3%; Africa CDC and the MoH dashboard count **20 / 2**,
  CFR 10.0%. WHO is the more authoritative classifier, so WHO's 21 / 3 is used as a **known floor on
  truth** while the *reported confirmed* numerator stays 20 / 2. This single discrepancy remains the
  largest *measured* driver of Uganda's death undercount.
* **Uganda declaration basis.** Al Jazeera (42 days from the 16 June discharge of the last locally
  infected patient) vs Xinhua (an **early** declaration justified by full epidemiological
  characterisation, last discharge 16 July) vs Matooke Republic (countdown would have ended
  ~27 August). WHO's 2 August report independently records the full 42 days as elapsed from 21 June,
  which largely settles the substance; the residual possibility that the declaration pre-empted the
  window is priced into Uganda's lower tail, not its median.
* **Contact-tracing coverage.** Three unreconciled measures are treated as three distinct signals and
  never averaged: (a) share of *expected* contacts ever identified (Africa CDC ~10,000 of ~97,000;
  STAT/AP "<9%"); (b) share of *listed* contacts seen in 24 h (INSP 83.4% at 7 August); (c) *depth*
  of listing (Kaseya: ~10 contacts per patient in DRC vs >40 in Uganda).
* **Community-death share.** WHO 62.8% (20–26 July), Al Jazeera 63% (two weeks to 30 July),
  Kaseya 67% (week to 7 August), Radio Okapi 74.5% (Ituri, 24-h snapshot as at 6 August), INSP N°085
  72.4% (21 of 29 deaths outside treatment centres, 7 August). Used as a rising trend, with the
  multi-week WHO/Kaseya figures preferred over the single-day snapshot.
* **Health-worker cohort.** WHO's own report of 2 August is internally inconsistent (140 health-worker
  cases with 43 deaths on the cover, 123 infections and 37 deaths repeated unchanged in the IPC
  narrative), INSP's Ituri register gives 140–142 against the IPC pillar's 134, and Africa CDC
  carried 154 forward unchanged on 6 August for want of an update. The WHO 140 / 43 pair is used and
  the divergence is treated as uncertainty, not as signal.

---

## 3. DRC — shared CFR structure (input to both metrics)

**Observed at the anchor (2026-08-07):**

1. **Crude CFR:** 1,916 / 4,209. 4,209 × 0.45 = 1,894.05; 1,916 − 1,894.05 = 21.95;
   21.95 / 4,209 = 0.00521 ⇒ **0.45521 → 45.52%** (INSP's own stated figure for the day: 45.5%).
2. **Resolved-outcome CFR:** 1,916 + 828 = 2,744 resolved; 1,916 / 2,744 = **0.69825 → 69.83%**.
   Cases with no recorded outcome: 4,209 − 2,744 = **1,465 (34.8%)**. Resolution completeness
   2,744 / 4,209 = **65.2%**.
3. **Provincial CFRs at the anchor (Africa CDC brief No. 82):** **33.3% in South Kivu to 67.0% in
   North Kivu**. INSP reads such gaps as the mark of very late detection, not of differing severity.
4. **Trajectory of the crude CFR:** 32.1% (5 July) → 36.6% (12 July) → 39.9% (19 July) → 44.1%
   (26 July) → 44.9% (2 August) → 45.1% (3 Aug) → 45.3% (4 Aug) → 45.7% (5 Aug) → 45.8% (6 Aug) →
   **45.5% (7 Aug)**. The rise has flattened and turned down marginally in the last two days. WHO
   attributes the rise to delayed detection, late presentation and the high community-death share —
   **not** to increased severity.
5. **Deaths added per case added since the previous anchor:** cases 3,802 → 4,209 = **+407**;
   deaths 1,707 → 1,916 = **+209**; 209 / 407 = **51.4%**, still above the 45.5% cumulative level, so
   deaths continue to accrue faster than cases — the "detection ceiling" signature.
6. **WHO week to 2 August:** +540 cases (16.6%) and +270 confirmed deaths (18.8%); 270 / 540 = 50.0%.
   WHO explicitly attributes the *lower* proportional increase to the **absence** of the large
   retrospective reconciliation that inflated the week to 26 July — i.e. these were mostly genuinely
   new detections.

**Censoring-adjusted CFR among *reported* cases (φ_r).** Deaths resolve faster than recoveries, so
45.52% is biased low and 69.83% biased high (both INSP and Africa CDC footnote that a ratio computed
on cumulative counts understates the true ratio). With a ~10-day lag from confirmation to death
registration:

* 10-day lag: cases(2026-07-28) is missing from the series; interpolating INSP 3,360 (27 Jul) →
  3,605 (30 Jul) at 81.7/day gives ≈ **3,442** — exactly the figure the DRC Ministry of Communication
  published as at 28 July, so the interpolation is corroborated. 1,916 / 3,442 = **0.5567**.
* 7-day lag: cases(31 Jul) = 3,674 → 1,916 / 3,674 = **0.5215**.
* 12-day lag: cases(26 Jul) = 3,262 → 1,916 / 3,262 = **0.5874**.
* 14-day lag: cases(24 Jul) = 3,075 → 1,916 / 3,075 = **0.6231**.

→ **φ_r ≈ 0.557**, bracketed by [0.455, 0.698] and, on defensible lag choices, **[0.52, 0.62]**.
(Down from 0.575 last week: case accrual is now steady, so the lagged denominator has caught up.)

**Expected/true CFR (φ_t) — three references, all in-repo:**

* **(Labelled external benchmark)** Historical BDBV case-fatality range **25%–51%**, from the
  PRISMA-ScR scoping review of 4,379 records / 100 studies (Boatemaa, Osei & Forkuo, *BMC Infect
  Dis*, 9 July 2026) in `flexible_summary.json` (`confidence: high`), **independently corroborated in
  the same record by US CDC MMWR (11 June 2026) citing 25%–50% for the 2007 and 2012 BDBV
  outbreaks**. Treated as uncertain and as an outbreak-average band. With no licensed therapeutic or
  vaccine for BDBV, ~70% of confirmed deaths now occurring outside treatment centres, and the
  PARTNERS/EBO-PEP trials having enrolled only **60 participants by 5 August** (1.4% of confirmed
  cases), the **upper half** of the band is the relevant region: φ_t ≈ **0.43** central, 0.35–0.51.
* **Best-ascertained in-repo subgroup — frontline health personnel:** WHO's report of 2 August gives
  **140 health-worker cases with 43 deaths**. Crude 43 / 140 = **0.3071**. INSP's 2 August outcome
  breakdown adds 71 recoveries ⇒ resolved 43 / 114 = **0.3772**, on resolution completeness
  114 / 140 = **81.4%** against the national 65.2% — so this cohort's resolved CFR is the *less*
  upward-biased of the two.
* **Best-ascertained geography:** South Kivu 33.3% vs North Kivu 67.0% at the anchor; and, at zone
  level, the medRxiv CFR-heterogeneity preprint (30 July 2026, data through 20 July) reports crude
  ratios of **28.3% to 68.5%** across the 14 zones with ≥20 cases, with greater mapped
  clinical-facility availability associated with lower reported fatality (OR 0.67, 0.48–0.96) and
  greater distance to the nearest hospital with higher reported fatality (1.46, 1.06–2.00),
  concluding that these ratios **index surveillance heterogeneity and ascertainment rather than
  biological severity**. The 28.3% floor is the best-ascertainment reference.

**Ratio of death- to case-reporting rates, r_D / r_C = φ_r / φ_t** (the censoring factor cancels,
because it applies to the reported and the true series alike):

| Reference for φ_t | Arithmetic | r_D / r_C |
|---|---|---|
| Benchmark band, upper limit 0.51 | 0.557 / 0.51 | **1.09** |
| Benchmark band, central 0.43 | 0.557 / 0.43 | **1.30** |
| Frontline-worker cohort, crude-to-crude | 0.4552 / 0.3071 | **1.48** |
| Benchmark band, lower region 0.35 | 0.557 / 0.35 | **1.59** |
| Best-ascertained zone floor, crude-to-crude | 0.4552 / 0.2830 | **1.61** |
| Frontline-worker cohort, resolved-to-resolved | 0.6983 / 0.3772 | **1.85** |

→ **r_D / r_C ≈ 1.38 central, 1.10–1.75 range** (marginally below last week's 1.40: the crude CFR
rose only 44.9 → 45.5% while φ_r fell 0.575 → 0.557 as the lagged denominator caught up).
Direction: **deaths are ascertained better than cases** — the classic Ebola signature of an elevated
apparent CFR driven by missing mild and moderate survivors (only 828 of 4,209 reported cases are
recorded recoveries against 1,916 deaths). The frontline and best-zone references are held *above*
the chosen central value deliberately: health workers get earlier, better care and are younger, and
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
nothing more recent in the repo supersedes it (the WHO/Africa CDC leadership mission of 4–6 August
and the presidential meeting of 5 August produced calls to scale up, not a revised multiplier).

**Signals pointing down (worse ascertainment):**

| Signal | Arithmetic / value at or near the anchor | Direction, magnitude |
|---|---|---|
| **NEW — outbreak start revised to February 2026** | WHO, via Al Jazeera and AP/PBS (both 10 August 2026), states on genomic evidence that the outbreak began in **February 2026**, not around the 15 May declaration, the WHO Regional Director for Africa saying some early cases were wrongly attributed to malaria and typhoid. That is ~3.5 months of pre-declaration transmission against the ~6 weeks (1 April cluster) previously documented. Neither outlet gives a revised count | Down, structurally important: it enlarges the *cumulative* true denominator with a block of never-counted early cases. The single most consequential new item this week |
| **NEW — care-seeking collapse, directly measured** | UNICEF via Africanews and Radio Okapi (both 7 August 2026): use of essential health services in the four hotspots (Bunia, Mongbwalu, Nizi, Rwampara) fell **~42%** April→June 2026 against **~13%** province-wide; assisted deliveries −38% Bunia, −30% Rwampara, **−70% Nizi**; first antenatal consultations −28%; measles dose 1 in Mongbwalu −69%; one health centre from ~500 patients/month to near zero | Down, strong: the pathway by which mild and moderate Ebola cases would be detected has contracted by roughly two-fifths in the epicentre |
| **NEW — contact-list *depth*, not just coverage** | Health Policy Watch (7 August 2026), Africa CDC DG Kaseya: DRC lists on average **~10 contacts per patient** against **>40 per patient in Uganda**, and "contact lists do not mean anything because they are not accurate". Uganda's own numbers corroborate the comparator: 831 contacts / 20 confirmed = **41.6 per case**. Ratio 10 / 41.6 = **0.24** | Down: a quality (not coverage) measure implying roughly three-quarters of the exposure network is never enumerated |
| Contact-identification denominator | Africa CDC DG (22 July, repeated 3 Aug): ~**97,000** contacts should have been traced, ~**10,000** identified (10.3%), 8,500 actively followed (8.8%). INSP's listed base at the anchor = **17,896** = **18.4%** of 97,000; per case that is 17,896 / 4,209 = **4.25** contacts under follow-up | Strongly down. Contacts ≠ cases, so used for the low tail, not the median |
| Transmission outside known chains | AP/ABC (5 Aug), Euronews (5 Aug), Al Jazeera (6 Aug) and PBS (10 Aug) all report **60–70%** of new cases arising outside monitored contacts (Kaseya), mostly in remote localities where rebel conflict and mining movement limit access; Mongabay (3 Aug) cites WHO for **80%** | Down, though 60–70% is *better* than the >80% cited in mid-July — a genuine but partial improvement |
| Alert funnel at the anchor | 7 August: **1,318 alerts** recorded in the four provinces that reported (**Tshopo transmitted nothing**), **443 (33.6%) validated** as suspected cases, only **305 (68.8%) investigated**, 198 transferred; INSP itself describes surveillance performance as weak. 6 August: 1,141 alerts, 1,070 verified within 24 h (93.8%) — yet INSP's own attached challenge states an **alert-investigation rate of 27.8% compromising early detection**, an unreconciled internal contradiction. Upstream, the burial pillar measured an Ituri alert *reporting* rate of only **40% (11 of 25)** on 15 July. Product 0.40 × 0.688 ≈ **0.28** as a crude per-event detection proxy | Down; supports a ~0.21 low tail |
| Test positivity still far above adequacy | National **27.3%** on 7 August (89 positives of 326 samples analysed); 6 August 360 samples for 67 confirmations (18.6%), Ituri **20.8% (42/202)**; Ituri 23.3% (3 Aug), 36.8% (4 Aug). Uganda 20 / 2,482 = **0.806%** ⇒ DRC : Uganda ≈ **34 : 1** | Down in level; but see up-signals for the trend |
| Extension-province blind spots | Haut-Uélé: **1 of 13** planned laboratories operational, only **10 of 38** points of entry/control (26.3%) on 7 August, contact follow-up **50.1%**, **none of the nine PoE alerts of 7 August validated, isolated or referred**, stockouts of inputs, PPE and water, non-payment of providers, and denial of EVD with opposition to safe burial at Isiro. Tshopo: **no alert data at all** on 7 August and no laboratory result | Down for the ~11% of affected geography outside Ituri/North Kivu |
| Reporting completeness of the operational pillars | Ituri burial data from only **10 of 29 health zones (34%)** on 7 August (13–16 of 32 through early August); North Kivu burial reporting **5 of 11 health zones** on 7 August; in Ituri only **1 of 18 strategic points of entry (5.6%)** operated without interruption on 7 August | Down (documentation), and a caution on any zone-level inference |
| Responder pay / strikes escalating | Mongbwalu general referral hospital blockaded 3 August over **three months of unpaid salaries** with the daily risk premium **halved from US$25 to US$12** at Elikya, Rwampara and Lita; CTE CME hygienists' strike on 5 August **interrupted or slowed admissions**; **dozens of health workers, including nurses caring for Ebola patients, protested outside the Bunia governor's office on 6 August and abandoned several health facilities**; Al Jazeera reports recurring walkouts since mid-July | Down, and worse than at the previous anchor |
| Insecurity / access | ~90% of cases in remote Ituri; M23 control of Goma; Al Jazeera (10 August) lists rebel-group threats, limited access, surveillance constraints, PPE shortages and displaced populations without clean water; AP/PBS (18 July) reports staff leaving remote communities and care halted at Nyakunde after an attack | Down; whole sub-areas effectively unsurveyed |
| Care-avoidance narratives | Tchomia's zone medical director attributes a **61% local CFR (as at 2 August)** primarily to very late presentation plus deaths in the community before any diagnosis (Radio Okapi, 4 August); "those who go to the ETC must die"; MSF's deputy director of operations says the scale and severity remain unknown with **hundreds of samples awaiting analysis** and "many people remain home, too frightened to seek treatment"; INSP footnote on integrating "confirmed cases still in the community and cases of absconding" | Down: mild cases and absconders never confirmed |
| Analysis-base completeness | INSP's epidemic curve for 3 August rests on **3,066 of 3,874** confirmed cases with vital status and onset date (79.1%) and its demographic pyramids on 3,415 (88.2%); the most recent period is explicitly flagged as potentially incomplete | Down (documentation) |
| Displacement / mobility | Ituri ~7 M people with ~13% displaced; Flowminder D+31 destination shares Lita 21.55%, Nizi 16.33%, Bambu 11.98%, Nyankunde 6.8%, Tchomia 6.55%, with **Kilo (7.35%) dropped in canonicalisation** — the least-observed zones; IDP matrices stop **2025-12-22**, so there is no concurrent displacement layer | Down (structural, not directly quantifiable) |

**Signals pointing up (better ascertainment than the pessimists imply):**

* **Testing is catching up with need.** Ituri apparent positivity fell from **51.3% (25 July)** to
  **25.2% (2 August)** to **20.8% (6 August)** on larger sample volumes (224 → 202–297 documented
  samples/day), i.e. more suspects tested per confirmed case.
* **Contact follow-up of listed contacts recovered.** **83.4% (14,923 of 17,896)** on 7 August, the
  best since mid-July, against 79.2% on 2 August and a trough of 75.3% on 4 August; Ituri **88.8%**.
  (Two caveats: INSP restated its operational threshold as **85%**, down from 95%; and the
  government's own channel published 77.7% for 5 August.)
* **Post-mortem swab coverage of Ituri death alerts improved.** 7 August 44 / 74 (59.5%);
  2–7 August aggregate **275 swabs / 403 death alerts = 68.2%**, against a ~55% mean in the previous
  anchor window. Cumulative since 20 May: **2,914 safe burials / 3,583 alerts = 81.3%** (to 5 Aug).
* **Reported counts rising fast without batch reconciliation.** +407 cases and +209 deaths in the five
  days to the anchor (~81 cases/day); WHO explicitly attributes the week to 2 August's smaller
  proportional rise to the **absence** of retrospective reconciliation, so these are genuinely new
  detections — which mechanically improves the reporting rate if true incidence is not rising as fast.
* **Laboratory network.** 19 diagnostic laboratories and testing units operational across five
  provinces plus INRB Kinshasa and Goma (WHO, 26 July); South Kivu analysing **94% of samples within
  a day**; Haut-Uélé's Isiro laboratory solar system installed and commissioned (4 August) and six
  RadiOne machines received for Wamba, Boma Mangbetu and Rungu.
* **Policy and capacity.** Presidential crisis meeting of 5 August with the WHO and Africa CDC
  Directors-General agreeing free healthcare, stabilisation of the essential health workforce, a
  village-centred response and digitalisation; >1,000 frontline workers trained in IPC (WHO,
  2 August); back pay begun for some of the >12,000 Ituri responders.
* **Retrospective reconciliation keeps adding previously uncounted material** (North Kivu ±
  corrections on 2–4 August, Haut-Uélé deaths 30 → 34 on 2 August), i.e. the system is catching up.

**Chosen distribution — DRC cases `reporting_rate`:** median **0.355**, 50% CI **[0.285, 0.445]**,
90% CI **[0.210, 0.570]** → factor median **2.82×**, 90% **1.75×–4.76×**.
The 90% interval brackets WHO's stated 2–4× (0.25–0.50), with a lower tail for the
detection-ceiling / <9%-contact-identification / February-start reading and an upper tail for the
"harmonisation keeps catching up" reading. The median is nudged **down** from the prior run's 0.360
because the two genuinely new items both enlarge the true denominator — the **February start-date
revision** (a longer unobserved pre-declaration period) and **UNICEF's −42% health-service use in the
hotspots** — reinforced by Kaseya's 10-vs-40 contacts-per-patient indictment and the escalating
strikes; against these, the operational gains (Ituri positivity 25.2 → 20.8%, follow-up 79.2 → 83.4%,
swab coverage ~55 → ~68%, record non-batch case accrual) are real but incremental. Net a small
downward move. The 90% width is essentially unchanged (0.365 → 0.360 in rate space) because the
underlying mechanism uncertainty has not resolved.
**Implied true cumulative cases:** 4,209 / 0.355 = **≈11,860** (50%: 9,460–14,770;
90%: 7,380–20,040).

---

## 5. DRC — deaths

| Signal | Arithmetic / value | Direction, magnitude |
|---|---|---|
| **Direct in-repo audit of missed deaths** (INSP/AfroWHO, Mongbwalu, 1 Apr–14 May) | Retrospective review of 256 hospital records found **57 hospital deaths**; a meeting with five health-area nurses surfaced **45 further community deaths never notified** → 45 / (57+45) = **44.1% unnotified**, reporting rate 57 / 102 = **0.559** at that time | The single most direct measurement, but from the pre-scale-up phase; anchors the upper-mid region |
| **Post-mortem swab coverage of Ituri death alerts** (burial pillar, daily) | 7 Aug: **44 swabs / 74 death alerts = 59.5%** (56 safe burials, 76%); 5 Aug 53/69 = 76.8%; 4 Aug 63/83 = 75.9%; 3 Aug 55/78 = 70.5%; 2 Aug 60/99 = 60.6%; 1 Aug 34/71 = 47.9% ⇒ 2–7 Aug aggregate **275/403 = 68.2%**. Cumulative since 20 May: **3,583 alerts / 2,914 safe burials = 81.3%** (to 5 Aug). Reporting completeness only **10 of 29 Ituri health zones (34%)** on 7 Aug | Improved, but death alerts include non-Ebola deaths so this is *not* itself the death reporting rate; combined with the ~40% Ituri alert *reporting* rate it gives 0.40 × 0.68 ≈ **0.27** as an extreme low reference only |
| **Post-mortem swab / burial refusal — INSP's #1-ranked challenge every day** | Stated impact: "delayed confirmation and **under-estimation of cases**". 7 Aug: **six safe burials not carried out at Aru, Mangala and Mandima** because of community resistance; 6 Aug failures at Bambu, Nyankunde, Rwampara and Tchomia; **denial of EVD and opposition to safe burial at Isiro (Haut-Uélé) on 7 Aug**; nine refusals on 2 Aug (Nia-Nia 5, Mandima 2, Bunia 1, Nyankunde 1) | Down: refused swabs become probable-or-discarded, never confirmed |
| **Community-death share rising** | Kaseya via Health Policy Watch (7 Aug): **67% of deaths in the preceding week occurred in communities**, up from Al Jazeera's **63%** for the two weeks to 30 July and WHO's **62.8% (186 of 296)** for 20–26 July. INSP N°085 (7 Aug): of 29 confirmed deaths, **21 outside treatment centres and 8 in treatment centres = 72.4%**; N°083 (5 Aug) 33 of 49 = 67.3%; N°082 (4 Aug) 37 of 52 = 71.2%; N°081 (3 Aug) 30 of 44 = 68.2%. Radio Okapi (7 Aug, Ituri as at 6 Aug): **35 of 47 deaths in 24 h in the community (74.5%)** | Adverse move since the previous anchor: the fatal-case channel is shifting further away from facilities, exactly where capture is weakest |
| Where the channel *does* hold | North Kivu on 7 Aug: **42 safe burials and 44 bodies sampled and secured**, one failure at the Kitatumba ETC, six security escorts; 6 Aug 46 burials / 43 swabbed. Cumulative to 5 Aug: 269 community deaths given a safe burial and 440 post-mortem samples | Up: the loss in North Kivu is upstream of notification, not at the swab — but its burial reporting covered only **5 of 11 health zones** on 7 Aug |
| Probable deaths excluded from confirmed counts | **56** potential probable cases (unswabbed deaths with an epi link) under validation on 17 June across ten health zones; standing INSP footnote that community suspected deaths are "under in-depth investigation for possible reclassification as non-cases or probable cases"; the national cumulative *suspected deaths* series in the processed data has been frozen at **91 since 11 July** | Down: a standing pool of true deaths outside the confirmed count, and its own counter has stopped moving |
| Unsafe / clandestine burials, burial-capacity gaps | Continued clandestine unsafe burials (CONAFOD via Radio Okapi, 20 July); burial-supply shortages and health zones still without operational burial teams (STAT/AP, 22 July); 5 Aug: 60 burials of 69 alerts with **five failures and 11 postponed**, Nyankunde and Tchomia carrying out none of the burials reported | Down |
| Harmonisation asymmetry (deaths catch up faster than cases) | 22 July integration: deaths **+22.85%** vs cases +14.55%. WHO week to 26 July: **37.0%** of added deaths vs 32.4% of added cases came from retrospective reconciliation. 2 Aug: North Kivu's cumulative deaths advanced 23 although only 14 were recorded in 24 h (nine attached retrospectively); Haut-Uélé 30 → 34. 4 Aug: the national death cumulative advanced by only 50 against 52 recorded because a North Kivu provincial total had exceeded its health-zone sum by two. 6 Aug: the report announces **15 new confirmed deaths on its cover and 42 in its key messages**. INSP footnote since 25 May: "deaths among confirmed cases are underestimated because diagnostic confirmation is late" | Down at any instant, and a caution against pushing r_D much above r_C |
| Documentation of deaths | INSP's 3 August curve rests on 3,066 of 3,874 cases with vital status (79.1%) | Down (documentation, not necessarily ascertainment) |
| CFR structure (§3) | r_D / r_C ≈ **1.38** (1.10–1.75) | Deaths better ascertained than cases, moderately |
| **Bottom-up funnel, recalibrated to the observed ~70% community share** | Let s = true share of deaths occurring outside designated treatment/transit centres, c = capture there, 0.95 inside. r_D = s·c + (1−s)·0.95, and the *observed* confirmed share outside, s·c / r_D, must equal ≈0.70. Inverting: 0.30·r_D = (1−s)·0.95. s = 0.75 → r_D = 0.2375/0.30 = **0.792** (c = 0.739); s = 0.82 → r_D = 0.171/0.30 = **0.570** (c = 0.487); s = 0.85 → r_D = 0.1425/0.30 = **0.475** (c = 0.391); s = 0.88 → r_D = 0.114/0.30 = **0.380** (c = 0.302); s = 0.90 → r_D = **0.317** (c = 0.246) | Identifies r_D only up to s. Given UNICEF's −42% facility use, ">60% of deaths in the community before accessing care" and the 63→67→74% series, s ≈ 0.82–0.88 is the defensible core ⇒ r_D ≈ **0.38–0.57, central ≈ 0.475** |
| Unquantified local claims | Djugu sector chief reporting **>100 local deaths** not confirmed by authorities (Radio Okapi, 15 July); ~100 people dead of Ebola outside care structures in one week in **Mambasa** (press-review account citing Radio Okapi, 29 July) — a zone not usually named as an epicentre; Kigonze camp ~45 deaths since May with only 20 confirmed as Ebola | Down; informed the lower tail only |

**Chosen distribution — DRC deaths `reporting_rate`:** central taken from the CFR link,
1.38 × 0.355 = **0.4899 → 0.490**, cross-checked against the recalibrated funnel (0.38–0.57, central
0.475) and against the Mongbwalu audit (0.559, early phase) on the high side and the
alert/refusal/probable-pool signals on the low side. Median **0.490**, 50% CI **[0.405, 0.590]**,
90% CI **[0.295, 0.730]** → factor median **2.04×**, 90% **1.37×–3.39×**.
Nudged **down** from the prior run's 0.500: the community-death share rose from 62.8% to ~70%, which
in the funnel pushes the central r_D from ~0.50 to ~0.475 for the same true outside-share, and Ituri's
burial reporting completeness fell to 34% of health zones — against which the improvement in
post-mortem swab coverage (~55% → ~68%) and North Kivu's 44 swabs for 42 burials at the anchor argue
the other way. Net a small downward move, smaller than for cases.
**Implied true cumulative deaths:** 1,916 / 0.490 = **≈3,910** (50%: 3,250–4,730;
90%: 2,625–6,495).

**Joint coherence check.** Implied true crude CFR at the anchor = 3,910 / 11,860 = **33.0%**;
un-censoring with the same factor used for the reported series (0.4552 / 0.557 = 0.817) gives an
eventual true CFR of 33.0% / 0.817 = **40.4%** — inside the labelled 25–51% BDBV band and in its
upper half, as the no-therapeutics / late-presentation setting requires. At the joint extremes:
(r_C 0.210, r_D 0.295) → 6,495 / 20,040 = 32.4% crude ≈ 39.7% eventual;
(r_C 0.570, r_D 0.730) → 2,625 / 7,384 = 35.6% crude ≈ 43.5% eventual. Both tails stay inside the
benchmark band, so the two metric distributions are mutually consistent as well as individually
defensible. Implied r_D / r_C = 0.490 / 0.355 = **1.380**, matching the 1.38 target exactly.

---

## 6. Uganda — cases

| Signal | Arithmetic / value | Direction |
|---|---|---|
| **Known probable case excluded from the confirmed count** | WHO weekly SitRep 12 (data as of 2 August): **21 cases = 20 confirmed + 1 probable**. Confirmed-only reporting therefore captures at most 20 / 21 = **0.952** of cases already known to WHO | Down, small and *measured* |
| Test positivity | 20 confirmed of **2,482** persons tested = **0.806%** at the anchor (1.2% at 1,787 samples on 2 July; 0.89% at 2,242 on 13 July). Compare DRC national 27.3% ⇒ ratio ≈ **34 : 1** | Up, strong: testing volume far exceeds true burden ⇒ few symptomatic cases missed |
| Alert verification | **594 of 604** alerts verified = **98.3%** | Up, strong |
| **NEW — contact-listing depth independently endorsed** | Health Policy Watch (7 August), Kaseya: Uganda averaged **>40 contacts listed per patient** against ~10 in DRC. Uganda's own figures corroborate: **831 contacts / 20 confirmed = 41.6 per case**; 821 completed 21 days; 0 active; WHO (19 July): all **836** identified contacts completed 21 days, during which **6** secondary cases were detected | Up, strong: the chain was reconstructed, not inferred, and an external authority now says so |
| Outcome completeness | 2 deaths + 18 recoveries = **20 of 20** outcomes resolved ⇒ no censoring, no "lost" patients | Up |
| Outbreak closed | Last confirmed case **2026-06-21** = **42 days** before the anchor by WHO's own count; last patient discharged 16 July; MoH **declared the outbreak over on 28 July 2026**; the MoH's declaration states the event arose from a *fully documented importation with the source identified, all confirmed cases epidemiologically linked, transmission chains reconstructed and all identified contacts placed in institutional quarantine* | Up: bounds any hidden chain to a small, mild one |
| Observed CFR vs benchmark, now mechanistically explained | 2 / 20 = **10.0%** (WHO with probables 3 / 21 = 14.3%), far *below* the 25–51% BDBV band. Naively φ_r/φ_t = 0.10 / 0.43 = 0.23 would imply deaths reported ~4× worse than cases. **NEW:** Kaseya (7 August) attributes the DRC–Uganda CFR gap to operational quality and states that **all Ugandan patients received remdesivir**; 15 of 20 cases were imported and detected at screening or contact follow-up and treated at Mulago | Deliberately down-weighted, and now with an in-repo causal account: the low CFR reflects case mix and treatment, not missing deaths. The residual mechanism it points at (a fatal case classified probable, not confirmed) is exactly the WHO probable death, so it is carried into the **deaths** row, not the cases row |
| Residual importation leakage | 15 of 20 cases imported from a ~2.8×-undercounted DRC epidemic; **7** official PoEs carrying **4,357 mean daily / 30,500 mean weekly** passengers into Uganda (Ariwara/Odramacaku 448 daily, Aru/Vurra 566, Binza/Busanza 131, Boga/Ntoroko 264, Kamango/Busunga 1,308, Mahagi/Goli 593, Mutwanga/Mpondwe 1,047); border closed from 27 May pushing movement to informal routes; documented **defiance of the border-market closure** at Mpondwe-Lhubiriha; WHO repeatedly assessing importation risk as high because of "possible informal crossings linked to border closures"; Africa CDC naming Mahagi, Aru and Ariwara as sustaining cross-border risk | Down, moderate: mild imported infections recovering at home in border districts would not appear |
| Declaration-basis discrepancy | Xinhua says the ministry justified an **early** declaration; Al Jazeera says the full 42 days were completed from 16 June; Matooke Republic implied ~27 August. WHO's 2 August report independently records 42 days elapsed from 21 June, which largely settles it | Widens the lower tail slightly, not the median |
| Weak independent corroboration | The medRxiv mobility-network model (25 June) projected containment to **~22 cases and 2 deaths** in Kampala under an agile response — a projection, not an observation, but consistent with a true total near 20–24 | Up, weak |
| Residual distrust | MoH declaration-post replies include an accusation of "crying wolf" to attract donor money (`acceptance_summary.json`, `confidence: low`) | Neutral for the historic count; relevant only to a future re-importation |

**Chosen distribution — Uganda cases `reporting_rate`:** median **0.865**, 50% CI **[0.790, 0.930]**,
90% CI **[0.635, 0.965]** → factor median **1.16×**, 90% **1.04×–1.57×**.
Construction: true = 20 confirmed + 1 probable (≈85% likely a true case) + M unpresenting
mild/imported infections, with M median ≈ 2 and a 95th percentile ≈ 10.
Nudged up marginally from the prior 0.860 and the lower tail tightened from 0.620 to 0.635: 47 days
have now passed since the last confirmed case with no reclassification and no new probable added in
WHO's 2 August report, and Kaseya's 7 August statement provides the first *external* endorsement of
the depth of Uganda's contact listing (>40 per patient). **Not set to 1.0**: WHO's own count already
exceeds the confirmed count by one case, so perfect ascertainment is excluded by the data.
**Implied true cases:** 20 / 0.865 = **≈23.1** (90%: 20.7–31.5).

---

## 7. Uganda — deaths

| Signal | Arithmetic / value | Direction |
|---|---|---|
| **Known probable death excluded from the confirmed count** | WHO SitRep 12 (data as of 2 August): **3 deaths = 2 confirmed + 1 probable**, CFR 14.3% — stable across every WHO report from 30 May to 2 August. Africa CDC and the MoH dashboard report 2 (CFR 10.0%). Per the authority rule, WHO's classification governs ⇒ confirmed-only deaths capture **2 / 3 = 0.667** of the deaths *already known to WHO* | Down, large and **directly measured** — the dominant driver |
| Facility-based fatal cases | Both confirmed deaths occurred in care (the first died 15 May at a Kampala facility and was confirmed post-mortem); Al Jazeera notes both deaths were of people from DR Congo; **no community-death stream was ever reported in Uganda**, in contrast to DRC's ~70% | Up: no evidence of an unobserved fatal channel |
| Surveillance sensitivity for an unexplained VHF death | 594 / 604 alerts verified (98.3%); 5,465 travellers screened; four operational laboratories including mobile labs at Bwera (Kasese) and Arua City with <24 h turnaround | Up: an unexplained VHF death in a border district would very likely alert |
| Low observed CFR | 10.0% confirmed-only (14.3% with probables) vs the labelled 25–51% band. The gap is now attributed in-repo to case mix and to **remdesivir for all patients** (Kaseya, 7 August), not to missing deaths | Read here as "one fatal case sits in the probable bucket", which is precisely the measured 2/3 shortfall. Allowed to widen the lower tail (a wholly unobserved fatal importation in Ntoroko/Kasese/Bundibugyo) rather than move the median |
| Closure | Outbreak declared over 28 July with cumulative figures retained unchanged in Africa CDC briefs 74–82 (30 July → 7 August) as historical totals; WHO's 2 August report adds no death | Up: the count is final on the reported side |

**Chosen distribution — Uganda deaths `reporting_rate`:** median **0.667** (= 2/3, from the WHO
confirmed+probable count), 50% CI **[0.565, 0.795]**, 90% CI **[0.390, 0.945]** → factor median
**1.50×**, 90% **1.06×–2.56×**. The upper tail (0.945) covers the ~10% chance that the probable death
is ultimately a non-case; the lower tail (0.390, true ≈5.1 deaths) covers an additional undetected
fatal importation in a border district, made less likely than last week by WHO's own confirmation of
the completed 42 days and by the remdesivir explanation for the low CFR, but not excluded.
**Implied true deaths:** 2 / 0.667 = **≈3.0** (90%: 2.12–5.13).
**Implied Uganda true CFR** ≈ 3.0 / 23.1 = **13.0%**, still below the BDBV band — justified by the
case mix (early-detected importations, referral-hospital care, remdesivir for all patients, no
community transmission) rather than by missing deaths.

---

## 8. Why the countries and the metrics differ

* **DRC ≫ Uganda in both metrics** (2.82× vs 1.16× for cases; 2.04× vs 1.50× for deaths):
  DRC national test positivity 27.3% vs Uganda 0.806% (≈34:1); ~10 contacts listed per patient in DRC
  vs >40 in Uganda, and ~10–18% of *expected* contacts ever identified in DRC vs 836/836 contacts
  fully followed in Uganda; ~70% of DRC confirmed deaths occurring outside designated treatment
  centres with post-mortem swab/burial refusal as INSP's daily #1 challenge (six burials blocked at
  Aru, Mangala and Mandima on the anchor date) vs both Ugandan deaths occurring in care; a 42% fall in
  essential-health-service use in the DRC hotspots; and DRC surveillance blackouts from M23/ADF
  insecurity, closed and burned health posts, a Tshopo reporting blackout on the anchor date and an
  escalating responder pay strike that emptied several Bunia facilities on 6 August — with no Ugandan
  analogue.
* **DRC: deaths better ascertained than cases** (r_D 0.490 > r_C 0.355, ratio 1.38). Deaths are
  visible events actively swabbed post-mortem (North Kivu sampled and secured 44 bodies for 42
  burials at the anchor; Ituri's swab coverage of death alerts averaged 68.2% over 2–7 August); mild
  and moderate survivors never present (828 recoveries against 1,916 deaths among 4,209 reported
  cases, with 1,465 cases carrying no recorded outcome at all). Quantified by the elevated apparent
  CFR: 45.5% crude / 55.7% censoring-adjusted against 30.7% crude in the frontline-worker cohort,
  28.3% in the best-ascertained zone and the labelled 25–51% historical band ⇒ r_D/r_C ≈ 1.38.
* **Uganda: deaths *worse* ascertained than cases** (r_D 0.667 < r_C 0.865) — the reverse ordering,
  for a different, mechanical reason: WHO's count contains one probable death that the confirmed
  count omits (1 of 3 deaths = 33%) but only one probable case out of 21 (4.8%), while Uganda's
  living-case ascertainment is demonstrably near-complete (0.806% positivity, 98.3% alert
  verification, all 20 outcomes resolved, 41.6 contacts listed per case, all contacts closed out).
  Small denominators make one reclassification worth a third of the death count.

---

## 9. Implied corrected totals (context only — the CSV reports rates and factors)

| Country | Metric | Reported at anchor | Implied true (median) | 50% interval | 90% interval |
|---|---|---|---|---|---|
| DRC (2026-08-07) | cases | 4,209 | ≈11,860 | 9,460 – 14,770 | 7,380 – 20,040 |
| DRC (2026-08-07) | deaths | 1,916 | ≈3,910 | 3,250 – 4,730 | 2,625 – 6,495 |
| Uganda (2026-08-02) | cases | 20 | ≈23.1 | 21.5 – 25.3 | 20.7 – 31.5 |
| Uganda (2026-08-02) | deaths | 2 | ≈3.0 | 2.52 – 3.54 | 2.12 – 5.13 |

Implied DRC true crude CFR 33.0% (eventual ≈40.4%) — inside the labelled 25–51% BDBV band.

**Change vs the 2026-08-04 prior** (0.360 / 0.500 for DRC cases / deaths; 0.860 / 0.667 for Uganda):
DRC cases 0.360 → **0.355** (WHO's revision of the outbreak start to February 2026, UNICEF's −42%
health-service use in the hotspots and Kaseya's 10-vs-40 contacts-per-patient finding outweigh the
improvements in positivity, follow-up and swab coverage); DRC deaths 0.500 → **0.490** (the
community-death share rose 62.8% → ~70%, which lowers the funnel's central r_D, and Ituri's burial
reporting completeness fell to 34% of health zones, partly offset by swab coverage rising to ~68%);
Uganda cases 0.860 → **0.865** with a tightened lower tail (47 zero-case days, no new probable, and
external endorsement of contact-listing depth); Uganda deaths 0.667 → **0.667** with slightly
tightened tails (WHO's own confirmation of the completed 42 days; remdesivir explains the low CFR).

---

## 10. Main uncertainties

1. **The applied benchmarks.** (a) *Historical BDBV CFR 25–51%* — Boatemaa, Osei & Forkuo,
   *BMC Infect Dis*, 9 July 2026, in `data/web_research/flexible_summary.json`, corroborated in the
   same record by *US CDC MMWR* (11 June 2026) citing 25–50% for the 2007 and 2012 BDBV outbreaks.
   The review notes only 23% of included studies were BDBV-specific and that 42% had missing outcome
   data, so the band is wide and weakly determined; a separate Research Square preprint (25 July)
   suggests recent Ebola CFRs around 50% overall, which if applied would *raise* φ_t and *lower*
   r_D/r_C. (b) *WHO true scale 2–4× / "more than double"* — STAT News/AP 22 July and Al Jazeera
   25 July via `other_findings_summary.json`, which explicitly flags the multiplier as unresolved
   between the two renderings and marks the record `confidence: med`. It is WHO substance reaching
   the repo through news aggregators, not a WHO document, and it has not been refreshed since 25 July
   even though reported counts have risen 37% since 24 July. Both are the dominant sources of
   systematic error here.
2. **The February start-date revision is unquantified.** WHO's statement (via Al Jazeera and AP/PBS,
   10 August) that the outbreak began in February 2026 rather than mid-May materially lengthens the
   unobserved period, but neither outlet gives a revised case count, an exact February date, or an
   estimate of how many infections went unrecorded. It therefore moved the median only modestly
   (−0.005 in rate space) when a fuller quantification might justify much more. This is the largest
   *directional* risk in the DRC case estimate.
3. **Backfill vs permanent loss — the largest conceptual risk.** WHO quantifies the backfill for the
   week to 26 July (**272 of 839 added cases, 32.4%, and 174 of 470 added deaths, 37.0%**, from
   retrospective reconciliation) and states that the week to 2 August had **no** such large
   reconciliation. This estimate targets the *never-captured* fraction, but the observable gap at any
   instant mixes the two, and the WHO 2–4× anchor is itself an instantaneous reported-vs-true
   statement. The boundary is not observable in this repo.
4. **φ_r (censoring adjustment).** The 10-day death-lag choice is coarse and, at the anchor, requires
   interpolating the missing 28 July case value (3,442, corroborated by the government channel).
   φ_r anywhere in [0.52, 0.62] is defensible, which moves r_D/r_C between ~1.21 and ~1.44 and hence
   DRC deaths' median reporting rate between ~0.43 and ~0.51.
5. **Frontline-worker and best-zone CFRs as ascertainment references.** Health workers get earlier and
   better care and are younger, so part of their lower CFR is real prognosis, not completeness; the
   same applies to low-CFR zones. Both therefore *overstate* r_D/r_C to an unknown degree — the reason
   the central value (1.38) sits below the cohort- and zone-implied values (1.48–1.85). The cohort is
   also internally inconsistent in the sources: WHO's own 2 August report gives 140 cases / 43 deaths
   on its cover but repeats 123 infections / 37 deaths in its IPC narrative; INSP's Ituri register
   gives 140–142 against the IPC pillar's 134; Africa CDC carried 154 forward unchanged on 6 August.
6. **The funnel's identifiability.** The bottom-up death funnel pins r_D only once the true share of
   deaths occurring outside designated treatment centres is assumed (s = 0.75 → r_D 0.79; s = 0.85 →
   0.475; s = 0.90 → 0.317). The observed ~70% confirmed share is consistent with all of them, and a
   *rising* observed share is genuinely ambiguous — it can mean the swab channel is working better or
   that deaths are moving further out of reach. This is why the DRC deaths 90% interval is
   deliberately wide (0.295–0.730).
7. **Uganda's probable case and death.** Uganda's entire death estimate hinges on one WHO-classified
   probable death that Africa CDC and the MoH do not count, on a base of two. If it is ultimately
   discarded as a non-case, Uganda's death reporting rate jumps to ≈0.95; that scenario is the 90%
   upper bound. Uganda's dashboard has also been static since 2026-07-21 (metadata: "Updated 10 days
   ago"), so the anchor's *content* is older than its as-of date, and the country's status is
   `ended` — these rows describe a closed chain, not current transmission.
8. **No serology anywhere in the repo.** Neither the asymptomatic/subclinical BDBV fraction nor any
   seroprevalence survey appears in these files, so "true cases" here means *true symptomatic
   infections meeting the case definition*, not true infections. A material asymptomatic fraction
   would push both countries' case reporting rates lower than stated.
9. **Unquantified local claims.** The Djugu sector chief's ">100 local deaths" (Radio Okapi, 15 July),
   the ~100 deaths outside care structures in one week in Mambasa (press-review account citing Radio
   Okapi, 29 July), the 18 untraced ETC absconders and the Kigonze camp death figures are
   low-confidence, single-source items; they informed the shape of the lower tails but not the medians.
10. **Extension-province blind spots are not separately priced.** Haut-Uélé (1 of 13 labs, 10 of 38
    PoEs, contact follow-up 50.1%, no PoE alert ever validated) and Tshopo (no alert or laboratory
    data at all on the anchor date) hold a small share of the reported burden but plausibly a larger
    share of the unreported one; the national estimate averages over them.
11. **Internal inconsistency in the anchor-date source itself.** INSP N°085's own alert figures are
    hard to reconcile (1,318 alerts, 443 validated, 305 investigated), the previous day's report gives
    a 93.8% verification rate alongside a 27.8% investigation rate in the attached challenge, and its
    death narrative for the anchor ("29 deaths, 21 new and 8 in treatment centres") is terse. The
    cumulative levels (4,209 / 1,916 / 828) are corroborated by Africa CDC and are treated as solid;
    the process indicators are treated as indicative only.
12. **Mobility layers are structural, not observational, for ascertainment.** The IDP matrices stop at
    2025-12-22, the March Flowminder "inflow" file is byte-identical to the outflow file, the
    short-trip matrices repeat one cohort-level profile per origin, and Kilo (7.35% at D+31) was
    dropped in canonicalisation. They support the *where* of under-observation (outflow into
    Lita/Nizi/Bambu/Kilo) and the scale of the Uganda-bound flow (4,357 daily / 30,500 weekly
    passengers over 7 PoEs) but cannot quantify a reporting rate. The epiforecasts BVDOutbreakSize
    Bayesian nowcast is described in the repo but **no numerical output from it is present**, so it
    could not be used as an independent check.

---

## 11. Self-check performed

* **Range:** `reporting_rate` ∈ (0,1] on all four (country × metric) distributions (0.210–0.965);
  `underreporting_rate` ∈ [0,1) (0.035–0.790); `underreporting_factor` ≥ 1 (1.04–4.76). ✔
* **Cross-quantity coherence**, all five quantiles per (country, metric):
  * DRC cases: 1−0.355=0.645; 1−0.445=0.555 (lo50); 1−0.285=0.715 (hi50); 1−0.570=0.430 (lo90);
    1−0.210=0.790 (hi90). 1/0.355=2.8169→2.82; 1/0.445=2.2472→2.25 (lo50); 1/0.285=3.5088→3.51
    (hi50); 1/0.570=1.7544→1.75 (lo90); 1/0.210=4.7619→4.76 (hi90). ✔
  * DRC deaths: 1−0.490=0.510; 1−0.590=0.410 (lo50); 1−0.405=0.595 (hi50); 1−0.730=0.270 (lo90);
    1−0.295=0.705 (hi90). 1/0.490=2.0408→2.04; 1/0.590=1.6949→1.69 (lo50); 1/0.405=2.4691→2.47
    (hi50); 1/0.730=1.3699→1.37 (lo90); 1/0.295=3.3898→3.39 (hi90). ✔
  * Uganda cases: 1−0.865=0.135; 1−0.930=0.070 (lo50); 1−0.790=0.210 (hi50); 1−0.965=0.035 (lo90);
    1−0.635=0.365 (hi90). 1/0.865=1.1561→1.16; 1/0.930=1.0753→1.08 (lo50); 1/0.790=1.2658→1.27
    (hi50); 1/0.965=1.0363→1.04 (lo90); 1/0.635=1.5748→1.57 (hi90). ✔
  * Uganda deaths: 1−0.667=0.333; 1−0.795=0.205 (lo50); 1−0.565=0.435 (hi50); 1−0.945=0.055 (lo90);
    1−0.390=0.610 (hi90). 1/0.667=1.4993→1.50; 1/0.795=1.2579→1.26 (lo50); 1/0.565=1.7699→1.77
    (hi50); 1/0.945=1.0582→1.06 (lo90); 1/0.390=2.5641→2.56 (hi90). ✔
    (all within 2-dp / 3-dp rounding; monotone transforms carried through so the upper tail of
    `reporting_rate` is the lower tail of the other two)
* **Ordering** `lo90 ≤ lo50 ≤ median ≤ hi50 ≤ hi90` verified row by row on all 12 rows. ✔
* **Per-country and per-metric differences justified from the data** (§8). ✔
* **6 rows per country** (3 quantities × 2 metrics), 12 rows total; header exactly
  `forecast_date,anchor_date,country,metric,quantity,median,lo50,hi50,lo90,hi90`; rates to 3 dp,
  factors to 2 dp; **no** `horizon` / `days_from_anchor` columns. ✔
* **Every figure traces to a file listed in §1.** ✔
