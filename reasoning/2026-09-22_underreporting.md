# Current underreporting nowcast — 2026 Bundibugyo virus disease outbreak (DR Congo, Uganda)

**forecast_date:** 2026-09-22 (from run context; no clock available)
**Output:** `/home/user/Ebola-Forecast-Claude-all-data/forecasts/underreporting/2026-09-22.csv`
**Prior companion:** `reasoning/2026-09-15_underreporting.md` + `forecasts/underreporting/2026-09-15.csv`
(read and used as a prior to compare against, **not** copied; every number below re-derived from the
refreshed repo files).

This is a **present-state nowcast keyed to `anchor_date`** of the *permanent* undercount — cases and
deaths that will never enter the confirmed counts. It is **not** a late-reporting backfill estimate
and **not** a 1–4-week forecast of counts, regime or spillover. There are no horizon columns.

---

## 1. Sources actually read this run (all in-repo)

| File | Used for |
|---|---|
| `data/processed/DRC_numerical_data_daily.csv` | DRC daily cumulative confirmed cases / deaths / recoveries / suspects; series now runs to **2026-09-18** (7,614 / 3,676). Recoveries last populated **2026-09-16 (1,798)**; 17 and 18 September carry blank recoveries. Suspected-case column still frozen at 2026-08-04 (270), suspected-death column still frozen at 2026-07-11 (91), suspects-under-investigation frozen at 2026-08-04 (13,393). |
| `data/processed/DRC_numerical_data_daily_metadata.json` | Provenance (INRB-UMIE/BDBV2026-Data mirror of INSP sitreps); clean GitHub series `latest_date` **2026-09-16** (7,475 / 3,605 / 1,798 / 905); `insp_fallback` for **2026-09-18** (SitRep N°127, `https://insp.cd/sitrep-n127-mvebdb-18-09-2026/`: 7,614 / 3,676) and gap fallbacks for 2026-09-17 (N°126: 7,541 / 3,639) and 2026-09-14 (N°123: 7,345 / 3,545). **Defect carried forward:** the 17 September fallback again carries `national_cumulative_recovered_cases: "7"`, a parse artefact; the combined CSV correctly leaves recoveries blank on 17 and 18 September. |
| `data/processed/uganda/numerical_data_uganda_numerical_values.csv` | Uganda dashboard snapshots 2026-07-21 and 2026-07-28: 20 confirmed, 2 deaths, 18 recoveries, 15 imported / 5 local, 831 contacts listed, 821 completed 21 days, 0 active, 604 alerts / 594 verified, 5,465 travellers screened, **3,525 persons tested**. |
| `data/processed/uganda/numerical_data_uganda_metadata.json` | `dashboard_as_of_date` **2026-07-28**, `dashboard_updated_relative` "**Updated 56 days ago**" (28 July + 56 = **22 September**, exactly the forecast_date); `latest_total_persons_tested` 3,525. |
| `data/spread-summaries/spread_summary.json` | DRC country record (status **active**, last confirmed case **2026-09-19**, INSP N°122–N°128 daily narratives with the community/CTE split of every day's confirmed deaths, **WHO weekly external situation report 18 with data as of 13 September**); provincial and zone records (Ituri, North Kivu, Haut-Uélé, Tshopo, Bas-Uélé, South Kivu, Sud Ubangi; Bunia, Mongbwalu, Rwampara, Nizi, Bambu, Nyankunde, Komanda, Nia-Nia, Lita, Mangala, Katwa, Butembo, Beni, Musienene, Oicha, Kalunguta…); Uganda record (status **ended**, last confirmed case **2026-06-21**); France (**ended**); Germany (medevac only). |
| `data/context-summaries/context_summary.json` | Surveillance/data-quality, health-system and access records to **19 September**: health-worker cohort (WHO, data as of 13 Sep: **167 infections, 47 deaths**, unchanged from report 17); North Kivu bed pressure and the mid-week redefinition of its occupancy denominator; Ituri ring opening and decontamination; point-of-entry completeness and functionality; contact-follow-up daily series and its completeness-driven collapses; unswabbed bodies intercepted at points of control; Ituri RCCE pillar "demotivation linked to unpaid arrears", "weak upward reporting of data in several health zones" and "absence of numerical data on the interventions carried out around cases" (16–19 Sep); Bas-Uélé still without treatment/transit centre or ambulance and still searching for never-seen contacts at day 35 (Buta); Tshopo absconded confirmed case still at home on 19 September. |
| `data/npi-summaries/npi_summary.json` | Daily alert cascade 13–19 September; Ituri and North Kivu death alerts / post-mortem swabs / safe burials 13–19 September; laboratory samples and positives by province 13–19 September; national contact follow-up 13–19 September; Ituri and Haut-Uélé ring opening; household and health-facility decontamination; point-of-entry traveller volumes, screening shares and alert yield; bed capacity and occupancy by province; North Kivu community-alert notification against the 450/day expectation. |
| `data/pharma-summaries/pharma_summary.json` (via the case-management and IPC records read above) | Bed capacity/occupancy by province; treatment-centre saturation. |
| `data/web_research/flexible_summary.json` | **New benchmark this round:** EID early release (16 September 2026, October issue) reanalysis of the **2007 Uganda BDBV outbreak** — under-ascertainment-adjusted case fatality **31.4% (95% CrI 21.8–42.8) pre-intervention** and **25.1% (16.3–34.6) post-intervention**, with **case under-ascertainment ≈15% (2.7–31.7%)**, i.e. ~20 missed cases of 110; `confidence: high`. Retained benchmarks: pooled meta-analysed BDBV case fatality **32.8% (95% CI 25.8–40.2)** (Sigfrid et al., *EClinicalMedicine*, 3 September 2026, 29 studies / 1,593 cases, `confidence: high`); the **25–51%** scoping-review band (Boatemaa/Osei/Forkuo, *BMC Infect Dis*, 9 July 2026, corroborated by US CDC MMWR 25–50%); historical **2007–08 Uganda ~25–36%** and **2012 DRC Orientale 34–58%** (Olwit et al., narrative review); the **WHO Secretariat IHR Emergency Committee 3–4× triangulation** (meeting 18 August, report 28 August; assessment period 17 May – 12 August; `confidence: high`) with mortality treated as the more reliable growth indicator "given higher relative ascertainment of fatal outcomes"; the same report's contact-tracing indicators (**~13 listed contacts per case; only ~20% of cases identified through follow-up of listed contacts; only ~40% ever linked to a chain of transmission**); IMC SitRep #13 (10 Sep, data to 8 Sep) Ugandan alert cascade; the open-source nowcast records (still **no numerical output** for this outbreak). |
| `data/web_research/other_findings_summary.json` | Level benchmark **unchanged** (record `end_date` 2026-09-02): Africa CDC via AP/ABC News (2 Sep) "true number of cases may be **three times** the recorded figure"; the 21 August "only **30 to 40 percent** of cases have been detected"; the older WHO 2–4× / "more than double". Contact-tracing-coverage discrepancy record (`end_date` 2026-09-04) with its four unreconciled denominators. |
| `data/web_research/effectiveness_summary.json` | **New mid/late-September records:** Actualite.cd (20 Sep) relaying **MSF: "undetected transmission chains appear already established in the main epidemic hotspots"**, and that judging the epidemic controlled because treatment centres receive fewer patients "would be a mistake"; MSF also puts **North Kivu at close to half of new confirmed cases with positivity risen sharply**; the mid-September divergence record (WHO/AP/Al Jazeera 16 Sep: encouraging signs in Ituri, North Kivu weekly cases ~100 → >200, "no outlet quantifies what share of the Ituri decline is real transmission reduction as opposed to reduced detection"); the official "under control / peak passed" record updated to 16 September (Minister Kamba 15 Sep: **Rt 0.9**, daily cases ~120 → ~80, daily deaths ~50 → ~30, six zones past 42 days and four more past 21 days) against the UN humanitarian coordinator calling that **premature** and Africa CDC's Mbala calling progress **uneven**; **contact-tracing coverage record updated to 16 September — Africa CDC (Mbala) puts national follow-up at ~80% against a 95–100% target, "no measurable improvement in roughly seven weeks"**; health-system fragility in newly affected zones (Bambu, Itebero). |
| `data/web_research/acceptance_summary.json` | Muyembe's Bunia press conference (14–16 Sep) claiming improved adherence, earlier detection and fewer attacks — recorded as a **responder self-report**, `confidence: low` — including his statement that **positivity stood at 20–25% on 100 samples**; MSF to Butembo's Youth Parliament (16 Sep) still naming **community resistance and treatment-centre myths as the principal obstacles**; Ervebo epicentre launch in Bunia 19 September. |
| `data/raw/bdbv2026_mobility_data/README_bdbv2026_mobility_data.md` and `data/cross-border-movements/processed/cross_border__poe_passengers__static.csv` | Mobility mirror **unchanged** (manifest `checked_at` 2026-07-27): IDP matrices end 2025-12-22; the March "inflow" file is byte-identical to the outflow file; short-trip rows are not origin-specific; **Kilo dropped in canonicalisation**; 7 Uganda-bound PoEs carrying **4,357 mean daily / 30,500 mean weekly** passengers (448+566+131+264+1,308+593+1,047 = 4,357; 3,137+3,964+919+1,846+9,158+4,150+7,326 = 30,500). |

No external or remembered numbers are used. The applied benchmarks are labelled where they appear
(§3, §4, §10) and all are taken from files in this repo and treated as uncertain.

---

## 2. Frame: countries in / out, and the anchors

**Included:**

* **Democratic Republic of the Congo** — `status: active`; last confirmed case **2026-09-19**;
  **63 of 167 health zones (37.7%)** after **Dungu (Haut-Uélé)** was added on 18 September (62 of 167
  the day before). Seven affected provinces; six have active transmission (South Kivu does not).
* **Uganda** — a genuine cross-border transmission chain (15 imported + 5 locally acquired; WHO
  records 6 secondary cases found during contact follow-up), so **not** medevac-only and therefore
  **in**, per the run instruction. **Caveat carried forward:** `spread_summary.json` carries Uganda
  as `status: ended`; last confirmed case **2026-06-21**; MoH declared it over 28 July; **WHO
  declared the end of the outbreak on 25 August**, and WHO external situation report 17 (data as of
  6 September) lists Uganda's outbreak status as **ended**. WHO's report 18 (data to 13 September)
  contains **no Uganda entry at all** in the repo. At the forecast_date it is **93 days** since the
  last confirmed case (21 June → 22 September: 9 + 31 + 31 + 22). The Uganda rows are the **final
  cumulative undercount of a closed chain** and must not be read as a statement about current
  transmission.

**Excluded, and why (single imported / medevac cases, no secondary transmission):**

* **France** — one imported case (ALIMA physician, confirmed 24 June); `status: ended`, discharged
  4 July.
* **Germany** — one US humanitarian worker infected in Bunia and **medically evacuated** to Frankfurt;
  `first_case_date` and `last_confirmed_case_date` both `null`; no secondary case; the record notes
  Germany does not appear in WHO's country summary table.
* **South Africa** (no laboratory-confirmed case, preparedness only) and **Israel** (a *suspected*
  imported case, Al Jazeera 11 August, no reported outcome in any repo file — an unresolved alert,
  not a case).

**Anchor dates (as-of date of the latest reliable reported counts, per country):**

* **DRC — `anchor_date` = 2026-09-18**: **7,614** cumulative confirmed cases and **3,676** confirmed
  deaths (crude case fatality 48.28%), from **INSP situation report N°127 for the reporting day of
  18 September 2026** (73 new confirmed cases; 25 community deaths confirmed by post-mortem swab plus
  12 confirmed intra-CTE deaths = 37 confirmed deaths). This is the last date present in the numeric
  series `DRC_numerical_data_daily.csv`, and the CSV, the metadata fallback and the INSP narrative in
  `spread_summary.json` agree exactly on it.
  *Series-quality reconciliation (all six anchor-week days check out).* The numeric CSV and the INSP
  narratives agree **exactly** on every daily delta:
  13 Sep +58 cases (23 community + 12 CTE = 35 deaths) → 7,258 / 3,510;
  14 Sep +87 (26 + 9 = 35) → 7,345 / 3,545;
  15 Sep +59 (16 + 16 = 32) → 7,404 / 3,577;
  16 Sep +71 (18 + 10 = 28) → 7,475 / 3,605;
  17 Sep +66 (16 + 18 = 34) → 7,541 / 3,639;
  18 Sep +73 (25 + 12 = 37) → 7,614 / 3,676.
  Two summation checks: 58+87+59+71+66+73 = **414** and 7,200 + 414 = **7,614**;
  35+35+32+28+34+37 = **201** and 3,475 + 201 = **3,676**. The GitHub metadata's `latest_date`
  2026-09-16 values (7,475 / 3,605 / 1,798) match the CSV exactly.
  *Post-anchor corroboration (not used as the anchor):* INSP N°128 for 19 September gives 7,672 /
  3,699 (+58 / +23), again consistent.
* **Uganda — `anchor_date` = 2026-09-06** (unchanged): **20** confirmed cases and **2** confirmed
  deaths, from **WHO's weekly external situation report 17, data as of 6 September 2026**, which
  lists Uganda's outbreak status as **ended**, records no new confirmed case and no new confirmed
  death in the last seven days and retains **20 confirmed + 1 probable case and 2 confirmed + 1
  probable death (21 cases, 3 deaths, CFR 14.3%)** as historical totals. This remains the newest
  *authoritative* as-of date for Ugandan counts in the repo: WHO report 18 does not cover Uganda and
  the MoH dashboard is still frozen at 28 July with the identical 20 / 2 / 18. The two anchors are
  kept per-country.

**Reconciliation where in-repo sources disagree (rule: WHO / national MoH over aggregators):**

* **DRC counts.** INSP (national institute) is used throughout because it alone reaches the anchor
  date; **WHO external situation report 18 (data as of 13 September) gives 7,258 / 3,510, identical
  to the CSV row for 13 September**, so WHO and INSP agree exactly where they overlap.
* **Level benchmark.** The **WHO Secretariat's 3–4× triangulation** (IHR EC report, `confidence:
  high`) continues to govern over **Africa CDC's 30–40% detected** (wire-quoted, `confidence: med`).
  They overlap on 0.300–0.333 and Africa CDC's 2 September restatement lands at 0.333.
* **Expected true CFR (φ_t).** Three literature benchmarks now exist and conflict: the pooled
  meta-analysis **32.8% (25.8–40.2)**, the new **under-ascertainment-adjusted 31.4% / 25.1%** from
  the 2007 reanalysis, and the scoping-review band **25–51%**. All are literature, none is WHO/MoH,
  so none takes authority precedence; they are triangulated in §3 rather than ranked.
* **Health-worker cohort.** WHO for **13 September**: **167 confirmed infections, 47 deaths**
  ⇒ crude 47/167 = **0.28144** (167 × 0.2814 = 46.99) — identical to the 6 September figure, i.e.
  WHO carried it forward unchanged; used as an ascertainment reference, not as a trend.
* **Community-death share.** INSP's own daily community/CTE split is used (§5). The
  `effectiveness_summary.json` community-death record has not been updated past 4 September.
* **Contact-tracing coverage** remains four unreconciled measures, never averaged: (a) share of
  *expected* contacts ever identified (AP 16% at 21 Aug); (b) share of *listed* contacts seen (INSP
  **86.53%** across the anchor week; Africa CDC ~80% on 16 Sep); (c) *depth* of listing (**13 per
  case**, WHO IHR EC; ~10 in DRC vs >40 in Uganda, Kaseya); (d) share of cases arising **outside**
  monitored contacts (WHO IHR EC: only ~20% found through listed contacts and ~40% ever linked to a
  chain; Al Jazeera/CDC 2 Sep: up to 80% outside known contacts).
* **North Kivu bed occupancy** is **not comparable week-on-week**: INSP reported 139.0% (11 Sep),
  150.0% (12), 145.6% (13) and 152.6% (14) on one denominator, then switched from 15 September to
  occupancy of **standards-compliant beds only** — 94.7% (15), 96.9% (16), 95.2% (17), 98.2% (18),
  95.6% (19) — while separately reporting that **42.0% of the 376 hospitalised patients were cared
  for outside the normed network** on 19 September. The underlying pressure did not fall; the
  denominator changed.
* **"Peak passed" claim.** The Minister's 15 September indicators are recorded in
  `effectiveness_summary.json` as an **official assessment**, and the same record carries the UN
  humanitarian coordinator calling it premature and Africa CDC calling progress uneven. It is not
  used to move the level.

---

## 3. DRC — shared CFR structure (input to both metrics)

**Observed at the anchor (2026-09-18):**

1. **Crude CFR:** 3,676 / 7,614. 7,614 × 0.48 = 3,654.72; 3,676 − 3,654.72 = 21.28;
   21.28 / 7,614 = 0.002795 ⇒ **0.482795 → 48.28%** (INSP prints 48.3%).
2. **Resolved-outcome CFR** (last day with recoveries, 16 September): deaths 3,605, recoveries 1,798
   ⇒ resolved 5,403. 5,403 × 0.667 = 3,603.80; 3,605 − 3,603.80 = 1.20; 1.20 / 5,403 = 0.000222 ⇒
   **0.667222 → 66.72%**. Resolution completeness 5,403 / 7,475 = **72.28%** (7,475 × 0.7228 =
   5,403.0), up from 72.19%; cases with no recorded outcome 7,475 − 5,403 = **2,072 (27.72%)**.
3. **Trajectory of the crude CFR:** 48.264 (12 Sep) → 48.36 (13) → 48.26 (14) → 48.31 (15) →
   48.23 (16) → 48.26 (17) → **48.28% (18 Sep)**. Change 48.280 − 48.264 = **+0.016 pp over 6 days**.
   **Flat for a second week.**
4. **Deaths added per case added since the previous anchor:** cases 7,200 → 7,614 = **+414**;
   deaths 3,475 → 3,676 = **+201**; 414 × 0.4855 = 200.99 ⇒ 201 / 414 = **48.55%**, against
   **48.44%** (12 Sep), 44.64% (5 Sep) and 52.56% (30 Aug). Daily rates: confirmations 85.7 →
   **69.0/day (−19.5%)**, confirmed deaths 41.5 → **33.5/day (−19.3%)**. Cases and deaths fell
   almost exactly in proportion, so the marginal ascertainment signature is unchanged.
5. **Provincial and zone CFRs at the anchor (INSP tables, 18 September):**
   Ituri **5,875 / 2,688 = 45.75%** (5,875 × 0.4575 = 2,687.8); North Kivu **1,388 / 843 = 60.73%**
   (1,388 × 0.6073 = 842.9), down from 61.94%; best-ascertained large zone **Bunia 1,646 / 513 =
   31.17%** (1,646 × 0.3117 = 513.1); lowest zone **Bambu 187 / 39 = 20.86%**; Nyankunde
   **126 / 36 = 28.57%**; Rwampara **1,043 / 352 = 33.75%**. Ituri + North Kivu = 7,263 of 7,614 =
   **95.39%** of the caseload.

**Censoring-adjusted CFR among *reported* cases (φ_r).** Deaths resolve faster than recoveries, so
48.28% is biased low and 66.72% biased high. With a ~10-day lag from confirmation to death
registration (cases on 8 September = 6,843):

* 10-day lag: 3,676 / 6,843 → 6,843 × 0.5372 = 3,676.1 ⇒ **0.53720**.
* 7-day lag: cases(11 Sep) = 7,113 ⇒ 7,113 × 0.5168 = 3,676.0 ⇒ **0.51680**.
* 12-day lag: cases(6 Sep) = 6,686 ⇒ 3,676 / 6,686 = **0.54980**.
* 14-day lag: cases(4 Sep) = 6,522 ⇒ 3,676 / 6,522 = **0.56363**.

→ **φ_r ≈ 0.537**, bracketed by [0.483, 0.667] and, on defensible lag choices, **[0.517, 0.564]**.
Slightly below last week's 0.548 for a mechanical reason: reported incidence decelerated, so the
lagged denominator is closer to the current one.

**Expected/true CFR (φ_t) — references, all in-repo and all labelled as uncertain:**

* **(Labelled external benchmark, NEW and decisive this round)** **Under-ascertainment-adjusted BDBV
  case fatality 31.4% (95% CrI 21.8–42.8) before control measures and 25.1% (16.3–34.6) after**, from
  the *Emerging Infectious Diseases* early release of **16 September 2026** reanalysing the 2007
  Uganda outbreak (110 confirmed/probable cases, 37 deaths, digitised line list), which also
  estimates **case under-ascertainment at ≈15% (2.7–31.7%)** in that outbreak. `confidence: high`.
  This is the first *ascertainment-adjusted* CFR in the repo — conceptually the right object for φ_t
  — and it sits **below** the pooled crude benchmark.
* **(Labelled external benchmark)** **Pooled meta-analysed BDBV case fatality 32.8% (95% CI
  25.8–40.2)** (Sigfrid et al., *EClinicalMedicine*, 3 September 2026; 29 studies / 1,593 cases).
  This is a pooled *crude* CFR of reported cases, so it is itself an upper-leaning estimate of a true
  CFR.
* **(Labelled external benchmark)** Historical BDBV case-fatality range **25%–51%** (Boatemaa, Osei
  & Forkuo, *BMC Infect Dis*, 9 July 2026), corroborated by **US CDC MMWR 25%–50%**; outbreak-specific
  anchors **2007–08 Uganda ≈ 25–36%** and **2012 Orientale, DRC 34–58%** (Olwit et al., narrative
  review).
* **Best-ascertained in-repo subgroup — frontline health personnel:** WHO (data as of 13 September)
  **167 infections, 47 deaths**; crude 47 / 167 = **0.28144**. The 8 September medRxiv preprint
  (Verheyden & Mudogo) states the lower health-worker mortality **"likely reflects earlier
  recognition or care access rather than lower severity"** — an in-repo warning that this cohort
  *overstates* the ascertainment differential.
* **Best-ascertained geographies:** **Bunia** 513 / 1,646 = **0.31166**; **Bambu** 39 / 187 =
  **0.20856**; **Nyankunde** 36 / 126 = **0.28571** at the anchor.

**Chosen φ_t = 0.38 central, 0.28–0.50** (last week 0.40, 0.30–0.51). The new adjusted-CFR benchmark
(0.314 pre-intervention, 0.251 post-intervention) and the pooled 0.328 now cluster the *historical*
true-CFR evidence in the high 20s to low 30s, which pulls φ_t down. It is nevertheless held well
**above** that cluster because the 2026 DRC setting is materially worse than the historical one:
**61.69% of confirmed deaths at this anchor occurred outside treatment centres**, there is **no
licensed BDBV therapeutic**, **SAGE (19 August) found the evidence insufficient for programmatic
Ervebo use**, and **frontline vaccination at the Ituri epicentre was only launched on 19 September —
after the anchor**, while North Kivu was carrying 376–403 patients against **228 standards-compliant
beds**. φ_t = 0.38 sits inside the 25–51% band, above the pooled point and its CI upper edge is not
exceeded by much.

**Ratio of death- to case-reporting rates, r_D / r_C = φ_r / φ_t** (the censoring factor cancels,
because it applies to the reported and the true series alike):

| Reference for φ_t | Arithmetic | r_D / r_C |
|---|---|---|
| Scoping-review upper limit 0.50 | 0.537 / 0.50 | **1.07** |
| Last week's central 0.40 | 0.537 / 0.40 | **1.34** |
| Meta-analysis CI upper 0.402 | 0.537 / 0.402 | **1.34** |
| **Chosen φ_t 0.38** | 0.537 / 0.38 | **1.41** |
| Best-ascertained large zone (Bunia), crude-to-crude | 0.48280 / 0.31166 | **1.55** |
| Meta-analysis pooled point 0.328 | 0.537 / 0.328 | **1.64** |
| EID adjusted, pre-intervention 0.314 | 0.537 / 0.314 | **1.71** |
| Frontline-worker cohort (WHO 13 Sep), crude-to-crude | 0.48280 / 0.28144 | **1.72** |
| EID adjusted, post-intervention 0.251 | 0.537 / 0.251 | **2.14** |

→ **r_D / r_C ≈ 1.41 central, 1.07–1.85 range.** Direction: **deaths remain ascertained better than
cases** — corroborated institutionally, since the **WHO Secretariat's IHR EC assessment explicitly
treats deaths as "the more reliable growth indicator given higher relative ascertainment of fatal
outcomes"**. The ratio rises from 1.36 to 1.41 for one traceable reason: the new adjusted-CFR
benchmark pulls φ_t from 0.40 to 0.38 (φ_r also fell slightly, 0.548 → 0.537, which pushes the other
way). It is deliberately held *below* the cohort- and zone-derived values (1.55–1.72) because health
workers and Bunia residents get earlier and better care — a caveat the frontline-worker preprint
itself states.

---

## 4. DRC — cases

**Level anchors (labelled external benchmarks, all in-repo; unchanged this round).**

1. **WHO Secretariat, second IHR Emergency Committee meeting report** (meeting 18 August, report
   28 August 2026; assessment period 17 May – 12 August), `flexible_summary.json`, `confidence:
   high`: "**the true size of the epidemic is 3 to 4 times larger than reflected by surveillance
   data**" ⇒ reporting_rate **0.250–0.333**, midpoint 0.292.
2. **Africa CDC via AP/ABC News, 2 September 2026** (`confidence: med`): true cases "**may be three
   times the recorded figure**" ⇒ **0.333**.
3. **Africa CDC (Yap Boum) via AP, 21 August 2026** (`confidence: med`): "**only 30 to 40 percent of
   cases have been detected**" ⇒ **0.300–0.400**.
4. **WHO, 22–25 July 2026** (`confidence: med`): two to four times / "more than double" ⇒
   **0.250–0.500**.

(1) and (3) intersect on **0.300–0.333**; (2) lands at **0.333**. The consensus point remains **3×,
i.e. 0.333**. Nothing in this week's web-research files updates the multiplier; the governing source
(1) now has a data cut **37 days** before the anchor.

**Signals pointing up (better ascertainment) — measured over 13–18 September:**

| Signal | Arithmetic at the anchor week | Direction, magnitude |
|---|---|---|
| **Alert verification recovered slightly** | Alerts 1,965 (13 Sep), 2,022 (14), 2,590 (15), 2,222 (16), 2,819 (17), 1,852 (18) = **13,470**; verified 1,766 + 1,568 + 1,963 + 1,922 + 2,507 + 1,447 = **11,173** ⇒ **82.95%** (13,470 × 0.8295 = 11,172.4), against **81.74%** last week. WHO independently gives **82.9% (11,366/13,709)** for 7–13 September, down from 89.4% | Up, small — and still ~7 pp below early September |
| **Ring opening in Ituri improved sharply** | 25/61 (13 Sep, 41.0%), 21/57 (14, 36.8%), 26/42 (15, 61.9%), 29/41 (17, 70.7%) ⇒ **101 / 201 = 50.25%** (201 × 0.5025 = 101.0), against **33.57%** last week (no ring figures published for 16 and 18 September) | **Up, moderate** |
| **Contact-list depth improved again** | Contacts under follow-up at the anchor **30,541** for 7,614 confirmed cases = **4.011 per case** (7,614 × 4.0112 = 30,541.3), up from 3.724 — but still far below WHO's own note of **13 per case** and Uganda's 41.55 | Up, small |
| **Sud Ubangi entered the reporting system** | The seventh province transmitted **no indicator at all** last week. This week it reports contact follow-up 41.0% (14–16 Sep), 73.5% (17 Sep) and **100% (42/42) on 18 and 19 September**, and appears in the national alert cascade on 13, 15, 17 and 18 September | **Up, moderate** |
| **Point-of-entry network fully restored** | All strategic points of entry and control **100% functional** on 16–19 September (Haut-Uélé at 54.0% on 14–15 September); ~**281,000–292,000** travellers per day with **97.0–97.9% screened**; report completeness 93.9% (17 Sep), 92.1% (18), 96.2% (19) | Up, moderate |
| **Geographic contraction confirmed independently** | WHO report 18 (data to 13 Sep): national 21-day confirmed cases **1,674, −6.1%** on the preceding 21 days; **Ituri −25.0% (1,338 → 1,004)**; Haut-Uélé −16.7%; **13 of 62 affected zones (21.0%) reported no new confirmed case** in 24 Aug – 13 Sep; INSP (13 Sep) lists **seven zones at ~42 days** without a case | Up, moderate |
| **Official assessment of a passed peak** | Minister Kamba (15 Sep): **Rt 0.9** (from 1.2–2.0), daily cases ~120 → ~80, daily deaths ~50 → ~30, six zones past 42 days and four more past 21 days | Up, but **not independently verified**; not used to move the level |

**Signals pointing down (worse ascertainment):**

| Signal | Arithmetic / value at or near the anchor | Direction, magnitude |
|---|---|---|
| **Epicentre test positivity rose sharply while throughput collapsed** | Ituri positives/samples: 44/211 (13 Sep), 57/203 (14), 35/177 (15), 41/204 (16), 37/165 (17), 46/200 (18) ⇒ **260 / 1,160 = 22.41%** (1,160 × 0.2241 = 259.96), against **14.15%** (7–10 Sep), 17.33% (31 Aug–5 Sep) and 17.79% (23–30 Aug). Throughput **193.3/day** against 305.8/day = **−36.8%**. North Kivu, reporting again this week, adds 119/979 = **12.16%**; combined Ituri+NK **379 / 2,139 = 17.72%**. Corroborated from outside the sitreps: Muyembe (14–16 Sep) "positivity between 20 and 25 percent on 100 samples"; MSF (20 Sep) "positivity rates in North Kivu have risen sharply in recent days" | **Down, strong.** Reported cases fell 19.5%/day while the fraction of tests returning positive rose ~8 pp on a third fewer tests — the classic signature of a detection-driven, not transmission-driven, fall |
| **An operational agency states undetected chains exist now** | Actualite.cd (20 Sep): MSF's Bunia emergency coordinator says **"undetected transmission chains appear already established in the main epidemic hotspots"** and that judging the epidemic controlled because treatment centres receive fewer patients "would be a mistake"; MSF (19–20 Sep) also calls for urgent UN/WHO scale-up because it cannot alone cover the multiplication of foci, with particular concern for remote areas | **Down, strong** (first explicit in-repo statement of *current* undetected chains; `confidence: med`, single organisation) |
| **Half of investigated suspects are still never isolated** | Transferred to a transit or treatment centre: 189 + 207 + 185 + 202 + 183 = **966 of 1,959 investigated = 49.31%** (1,959 × 0.4931 = 966.0) over 13–16 and 18 September, against 49.85% last week. WHO for 7–13 September: **1,370 of 2,720 (50.4%)** isolated, down from 53.2%, **and only 95.6% of validated suspects investigated, down from 100%** | Down |
| **Contact follow-up slipped and is completeness-driven** | Seen/to-follow: 21,935/27,905 (13 Sep), 31,389/35,158 (14), 28,065/32,094 (15), 26,181/29,873 (16), 27,842/31,902 (17), 26,803/30,541 (18) ⇒ **162,215 / 187,473 = 86.53%**, against **87.37%** last week, with single-day collapses to **78.6% (13 Sep)** and **79.9% (19 Sep)** that INSP attributes explicitly to falling reporting completeness. Africa CDC (16 Sep): national follow-up **~80% against a 95–100% target**, "no measurable improvement in roughly seven weeks" | Down, moderate |
| **Case origin remains the structural gap** | WHO IHR EC (12 Aug data): **~13 listed contacts per case**, only **~20% of cases identified through follow-up of listed contacts** and only **~40% ever linked to a chain of transmission**; Al Jazeera/CDC (2 Sep): **up to 80% of new cases outside known contacts**. Neither re-measured since | **Down, strong but stale** |
| **North Kivu notifies barely half its expected community alerts, while driving the epidemic** | 320/450 (13 Sep), 214/450 (14), 201/450 (15), 157/450 (16), 272/450 (17), 300/450 (18) ⇒ **1,464 / 2,700 = 54.22%** (2,700 × 0.5422 = 1,463.9). Meanwhile WHO report 18 puts North Kivu at **+76.1% cases (314 → 553)** and **+40.4% deaths (213 → 299)** between 21-day windows, its highest incidence of the outbreak, **33.0% of new national cases** (MSF on 20 Sep: "close to half") | **Down, strong** |
| **North Kivu care capacity is overrun** | 376–403 patients hospitalised against **228 standards-compliant beds**; **42.0% of the 376 hospitalised patients cared for outside the normed network** (19 Sep); **no bed at all available at Butembo or Katwa** on every reported day 12–19 September; household decontamination reached only 21.4% (14 Sep), 47.6% (15), 30.6% (16), 22.4% (17) and 33.3% (18) of identified case households, with **no IPC kit at all distributed to case households on 13 and 18 September** | **Down, strong** |
| **Pay arrears keep removing surveillance functions** | INSP lists **demotivation of Ituri's response actors linked to unpaid arrears** together with **"weak upward reporting of data in several health zones"** and an **"absence of numerical data on the interventions carried out around cases"** for 16, 17, 18 and 19 September; the **decontamination teams of Nizi health zone were on strike over non-payment on 14 September**; a doctors' "dry strike" is recorded in Sud-Ubangi as the province enters the outbreak | Down |
| **Newly affected and under-supported zones cannot detect** | MSF (19–20 Sep) on Bambu: chronic underfunding, staff shortages and weak referral capacity *before* the epidemic arrived; Itebero without medicines or partner support (16 Sep); **Bas-Uélé still has neither a treatment/transit centre nor an ambulance** and was still searching for never-seen contacts at **day 35 (Buta)** and day 23 (Ganga, Poko, Viadana) on 18 September | Down |
| **Point-of-entry alert yield is negligible** | Against ~281,000–292,000 travellers screened per day, the whole national PoE network notified **4 alerts (14 Sep), 2 (15), 3 (16), 5 (17), 6 (18)**; validated live alerts refused transfer at Ituri control points on 14 September (0 of 1 transferred) and again on 16 September | Down: screening volume without detection yield |
| **Count-harmonisation** | The affected-zone count moved **62 → 63 of 167** (Dungu, Haut-Uélé, 18 September) and **North Kivu's bed-occupancy denominator was redefined mid-week** (152.6% on 14 September to 94.7% on 15 September on a standards-compliant-beds basis), so neither series is comparable across the week | Down (documentation) |
| **Analysis-base defects persist** | Suspected-case counter frozen at 270 since 4 August, suspected-death counter at **91 since 11 July**, suspects-under-investigation at 13,393 since 4 August; the 17 September validated-suspect figure (**1,329** against 351–427 on every other day) is an unexplained outlier; the 17 September metadata fallback again carries a bogus recoveries value of 7; Ituri treatment-centre deaths "to be allocated" by health zone were last reported at **408 (8 September)** with no mid-September update | Down (documentation) |
| **Territory outside the system, displacement, mobility** | AFC/M23 movement restrictions on travel to and from Ebola-affected government-controlled areas (WHO 23 Aug); North Kivu receives **no security support at its Butembo-axis control points, where providers are threatened**; Ebola reached the **70,000-person Plaine de Savo displacement site** (13 Sep); mobility mirror unchanged since 2026-07-27 with **Kilo (7.35% of Flowminder D+31 destinations) dropped in canonicalisation** and 7 Uganda-bound PoEs carrying 4,357 daily / 30,500 weekly passengers | Down (not separately priced) |

**Chosen distribution — DRC cases `reporting_rate`:** median **0.320**, 50% CI **[0.265, 0.385]**,
90% CI **[0.200, 0.485]** → factor median **3.13×**, 90% **2.06×–5.00×**.
Construction: the median sits **just below the 3× consensus point** (0.333) on which the WHO
Secretariat's upper bound, Africa CDC's 2 September restatement and the upper end of Africa CDC's
21 August band converge. It moves **down by 0.010** from last week's 0.330 because the two most
diagnostic signals both moved against: **Ituri positivity rose 14.15% → 22.41% on 36.8% fewer tests
per day while reported cases fell 19.5% per day**, and an operational agency working in the epicentre
now states in terms that **undetected transmission chains are already established in the main
hotspots**, explicitly warning that falling treatment-centre admissions must not be read as control.
Against that, ring opening rose 33.6% → 50.3%, alert verification recovered 81.7% → 83.0%, contacts
per case rose 3.72 → 4.01, Sud Ubangi began transmitting data and WHO independently measured a 25%
fall in Ituri's 21-day case count. Those are real but are mostly *process* improvements in the
province where activity is contracting, not detection gains in North Kivu where the epidemic is now
growing and which notifies only **54.2%** of its expected community alerts and holds 42% of its
patients outside the normed care network.
The 50% interval **[0.265, 0.385]** spans the WHO band's interior and the Africa CDC band's upper
half; the lower tail carries the WHO 4× bound together with the ~20%-of-cases-found-through-contacts
/ 16%-of-expected-contacts / MSF-undetected-chains reading, and the upper tail the "more than double"
reading of the July WHO statement combined with the Ituri contraction, Rt 0.9 and the 13 zones with
no case in 21 days. 90% width in rate space **0.285**, essentially unchanged from 0.290, because the
level is still pinned independently from two institutions while the field evidence has become more
internally contradictory rather than more precise.
**Implied true cumulative cases:** 7,614 / 0.320 = **≈23,790** (50%: 19,780–28,730;
90%: 15,700–38,070).

---

## 5. DRC — deaths

| Signal | Arithmetic / value | Direction, magnitude |
|---|---|---|
| **Ituri post-mortem swab coverage of death alerts rose again** | Swabbed/alerted: 54/68 (13 Sep), 54/79 (14), 61/83 (15), 69/104 (18) ⇒ **238 / 334 = 71.26%** (334 × 0.7126 = 238.0), against **66.92%** last week — a rise of **4.3 pp**. Safe burials 65 + 61 + 66 + 80 = **272 / 334 = 81.44%**, against 80.64%. No alert/swab figures were published for Ituri on **16 and 17 September** (RCCE-support figures only) | **Up, moderate**, and this is the mechanism that maps most directly to community capture |
| **North Kivu's death channel stayed near-complete** | 51/56 (13 Sep), 58/58 (15, 100%), 56/56 (16, 100%), 60/61 (17, 98.4%), 42/44 (18, 95.5%) ⇒ **267 / 275 = 97.09%** (275 × 0.9709 = 267.0), against 96.96%; the single 17 September failure was community resistance at Katwa (Vihole health area) | Up, flat-high |
| **Combined swab coverage of alerted deaths** | Ituri 238/334 plus North Kivu 267/275 ⇒ **505 / 609 = 82.92%** (609 × 0.8292 = 505.0), against **77.66%** last week — ratio 82.92/77.66 = **1.0677** | Up; an upper-bound-style indicator, since deaths never alerted are invisible to it |
| **Community-death share fell again, and the decomposition is favourable** | INSP daily community/total confirmed deaths, 13–18 Sep: 23/35, 26/35, 16/32, 18/28, 16/34, 25/37 ⇒ **124 / 201 = 61.69%** (201 × 0.6169 = 124.0), against **68.27%** last week. Decomposed: community confirmed deaths **28.33 → 20.67/day (−27.0%)**; deaths inside treatment centres **13.17 → 12.83/day (−2.6%)**. Death alerts were essentially flat (Ituri 88.7 → 83.5/day; North Kivu 49.3 → 55.0/day; combined ≈138 → ≈138.5), and a *higher* share of them was swabbed — so fewer community bodies tested positive on more testing, which reads as a genuine fall in community BDBV mortality rather than a fall in capture | **Up, moderate** |
| **North Kivu's care network cannot hold its fatal cases** | 376–403 patients hospitalised against **228 standards-compliant beds**; **42.0% of the 376 hospitalised cared for outside the normed network** (19 Sep); **no bed at Butembo or Katwa** on any reported day 12–19 September; province CFR **60.73%** against Ituri's 45.75%, with confirmed deaths **+40.4%** between 21-day windows and **36.0% of new national deaths** | **Down, strong**: fatal cases that cannot be admitted to a standards-compliant structure die where capture is partial, in the province where mortality is growing fastest. This directly violates the funnel's "capture inside ≈ 0.95" |
| **Bodies at control points escape the swab** | Of five bodies intercepted at Ituri points of control on 12 September only **two (40%)** were swabbed (three of six, 50%, nationally); a body intercepted at Uguro (Mahagi) on 14 September was validated as an alert but **not swabbed**, only half the province's intercepted bodies being swabbed that day | Down |
| **Refusals and input shortages continue to block swabbing** | Nine bodies unswabbed on 13 September (Mandima, want of inputs and teams; elsewhere family refusal); **10 bodies unswabbed at Fataki and Mandima on 15 September**; **12 of 79 bodies (15.2%) unswabbed on 19 September**; Haut-Uélé lists refusals of swabbing by certain families among its 18 September challenges | Down |
| **Abscondment** | The confirmed patient who escaped the Tshopo treatment centre (the province's 20th case) was **still at home on 19 September** | Down, small |
| **Probable deaths excluded from confirmed counts** | The national cumulative *suspected deaths* series has been **frozen at 91 since 11 July**; INSP's standing footnote since 25 May: "deaths among confirmed cases are underestimated because diagnostic confirmation is late"; **two community deaths in Sud-Ubangi on 18 September had their samples sent to the INRB with results awaited** | Down |
| **Allocation backlog unmeasured** | Ituri treatment-centre deaths unallocated by health zone were last reported at **408 (8 September)**; no mid-September value appears in any repo file | Down at any instant (documentation / uncertainty) |
| **CFR structure (§3)** | r_D / r_C ≈ **1.41** (1.07–1.85); WHO's own IHR EC assessment treats deaths as the **more reliably ascertained** stream | Deaths better ascertained than cases, moderately |
| **Bottom-up funnel, recalibrated to the observed 61.69% community share** | Let s = true share of deaths occurring outside designated treatment/transit centres, c = capture there, 0.95 inside. r_D = s·c + 0.95(1−s), and the *observed* confirmed share outside, s·c / r_D, must equal **0.6169** ⇒ 0.3831 s·c = 0.6169 × 0.95 (1−s) = 0.586055(1−s) ⇒ **s·c = 1.529771 (1−s)**. Last week's chosen point (r_D = 0.450, observed share 0.6827) implies s·c = 0.307215 and 0.95(1−s) = 0.142785 ⇒ **s = 0.84970, c = 0.361556**. **(a) Holding c = 0.361556:** s(0.361556 + 1.529771) = 1.529771 ⇒ s = **0.80883**; r_D = 0.361556 × 0.80883 + 0.95 × 0.19117 = 0.292438 + 0.181612 = **0.4741** (check 0.292438/0.474050 = 0.6169 ✓). **(b) Holding s = 0.84970:** c = 1.529771 × 0.1503/0.8497 = **0.270595**, giving r_D = 0.229925 + 0.142785 = **0.3727** — it requires community capture to have *fallen* by a quarter in one week, flatly contradicted by the 4.3 pp rise in Ituri swab coverage and North Kivu's 97.1%; **rejected**. **(c) c rising with the measured combined swab coverage (× 1.0677 ⇒ c = 0.386033):** s = 1.529771/1.915804 = **0.79850**; r_D = 0.308247 + 0.191425 = **0.4997** | Identifies r_D only up to one assumption. The empirically supported readings are (a) and (c), bracketing **0.474–0.500**, midpoint **0.487** |

**Chosen distribution — DRC deaths `reporting_rate`:** median **0.455**, 50% CI **[0.385, 0.545]**,
90% CI **[0.295, 0.680]** → factor median **2.20×**, 90% **1.47×–3.39×**.
Two independent constructions bracket the choice: the CFR link gives 1.41 × 0.320 = **0.4512**, and
the funnel gives **0.474 (c constant) to 0.500 (c rising with measured swab coverage)**. The chosen
median takes the **CFR link**, sitting *below* the funnel's lower admissible reading rather than at
the funnel midpoint (0.487), because four measured facts argue the funnel's optimistic geometry is
not earned: **North Kivu holds 376–403 patients against 228 standards-compliant beds with 42% cared
for outside the normed network and no bed at Butembo or Katwa**, which violates the "0.95 capture
inside" assumption exactly where mortality is growing fastest (deaths +40.4%, provincial CFR 60.7%);
**bodies intercepted at control points are swabbed only 40–50% of the time**; the **suspected-death
counter is still frozen at 91 since 11 July**; and the **Ituri allocation backlog has no mid-September
value at all**. It implies r_D / r_C = 0.455 / 0.320 = **1.4219**, matching the 1.41 central and
comfortably inside the 1.07–1.85 reference range and below every zone- and cohort-derived value
(1.55–1.72).
Moved **up** from last week's 0.450 for three traceable reasons: (i) **Ituri's post-mortem swab
coverage of death alerts rose 66.9% → 71.3%** and the combined Ituri+North Kivu coverage
77.7% → 82.9%; (ii) the **community-death share fell 68.3% → 61.7% for the favourable reason** —
community confirmed deaths fell 27% per day while death alerts stayed flat and a higher share of them
was swabbed; and (iii) the new adjusted-CFR benchmark lifts r_D/r_C from 1.36 to 1.41. Against that,
the case rate fell 0.330 → 0.320 (which alone would carry deaths to 0.450 × 0.320/0.330 = 0.4364) and
North Kivu's care overflow worsened. The 90% interval width (**0.385**) is essentially unchanged and
stays wider than the case interval because the level benchmark is a *case*-size statement and the
death rate is reached only through the CFR link and the (unidentified) funnel.
**Implied true cumulative deaths:** 3,676 / 0.455 = **≈8,080** (50%: 6,745–9,548;
90%: 5,406–12,461).

**Joint coherence check.** Implied true crude CFR at the anchor = 8,080 / 23,790 = **33.96%**;
un-censoring with the same factor used for the reported series (0.48280 / 0.537 = 0.89907) gives an
eventual true CFR of 33.96% / 0.89907 = **37.77%** — inside the labelled 25–51% band, above the
pooled meta-analytic point (32.8%) and just below its CI upper edge (40.2%), and above the
adjusted-CFR benchmarks (25.1–31.4%), which is where a setting with no epicentre vaccination at the
anchor, no licensed therapeutic and 62% of deaths outside care requires it to be. At the 50% bounds:
(r_C 0.265, r_D 0.385) → 33.23% crude ≈ 36.96% eventual; (0.385, 0.545) → 34.10% ≈ 37.93%. At the
joint extremes: (0.200, 0.295) → 32.73% ≈ 36.41%; (0.485, 0.680) → 34.44% ≈ 38.30%. Every combination
stays inside the 25–51% band, so the two metric distributions are mutually consistent as well as
individually defensible.

---

## 6. Uganda — cases

| Signal | Arithmetic / value | Direction |
|---|---|---|
| **Known probable case excluded from the confirmed count** | WHO report 17 (data as of 6 September): **21 cases = 20 confirmed + 1 probable**. Confirmed-only reporting therefore captures at most 20 / 21 = **0.952** of cases already known to WHO | Down, small and *measured* |
| Test positivity | 20 / 3,525 = **0.56738% → 0.567%** (3,525 × 0.005674 = 20.0). Compare DRC Ituri **22.41%** in the anchor week ⇒ ratio 22.41 / 0.56738 = **39.5 : 1**, up from 24.9 : 1 last week | Up, strong: testing volume far exceeds true burden ⇒ few symptomatic cases missed |
| Alert verification | **594 of 604** alerts verified = **98.34%** (DRC anchor week: 82.95%) | Up, strong |
| Contact-listing depth | **831 contacts / 20 confirmed = 41.55 per case**; 821 completed 21 days; 0 active; WHO (19 July): all 836 identified contacts completed 21 days, during which **6** secondary cases were detected. DRC's comparable figure at the anchor is **4.011** ⇒ ratio 0.0965; WHO's IHR EC benchmark for DRC is 13 per case | Up, strong: the chain was reconstructed, not inferred |
| Outcome completeness | 2 deaths + 18 recoveries = **20 of 20** outcomes resolved ⇒ no censoring, no "lost" patients (DRC: 27.72% of cases carry no recorded outcome) | Up |
| **A live alert cascade still running with no new confirmation** | International Medical Corps SitRep #13 (10 September, data to 8 September): through a partner across **Bundibugyo, Kampala and Ntoroko**, 369 people trained in community-based surveillance, **2,665 screened at points of entry and 1,022 at bus stations**, **daily monitoring of 1,399 contacts**, **254 alerts from village health teams, 94 alerts meeting the Ebola case definition and 31 samples collected** — and no new confirmed case | **Up, strong**: bounds any hidden chain to a small, mild one |
| **Outbreak closed by three institutions** | Last confirmed case **2026-06-21**; MoH declared it over **28 July**; **WHO declared the end of the outbreak on 25 August**; **WHO report 17 (6 September) lists status "ended"**; WHO report 18 (13 September) carries no Uganda entry at all. At the forecast_date **93 days** have passed with no reclassification, no new probable and no re-importation anywhere in the repo; Uganda is additionally running a **21-day supervised quarantine for pupils arriving from DR Congo** (13 September) | Up |
| Observed CFR vs benchmark, mechanistically explained | 2 / 20 = **10.0%** (WHO with probables 3 / 21 = 14.3%), far *below* the pooled 32.8% (25.8–40.2), the adjusted 25.1–31.4% and the 25–51% band. Naively φ_r/φ_t = 0.10 / 0.38 = 0.26 would imply deaths reported ~4× worse than cases. Kaseya (7 August) attributes the DRC–Uganda gap to operational quality and states that **all Ugandan patients received remdesivir**; 15 of 20 cases were imported and detected at screening or contact follow-up | Deliberately down-weighted: the low CFR reflects case mix and treatment, not missing deaths. The residual mechanism it points at is the WHO probable death, carried into the **deaths** row |
| Residual importation leakage | 15 of 20 cases imported from a ~3×-undercounted DRC epidemic; **7** official PoEs carrying **4,357 mean daily / 30,500 mean weekly** passengers into Uganda; border closed from 27 May pushing movement to informal routes; documented defiance of the border-market closure at Mpondwe-Lhubiriha | Down, moderate: mild imported infections recovering at home in border districts would not appear |
| Declaration-basis and last-case-date discrepancies | ECDC dates the last case 21 June while the WHO IHR EC report of 28 August says "no new cases since 16 July" (the discharge date) | Widens the lower tail slightly, not the median |
| Data staleness | The MoH dashboard is unchanged in substance since 2026-07-21 and its metadata now reads "**Updated 56 days ago**"; WHO report 17 restates the totals as *historical* and report 18 does not mention Uganda | Neutral on level, but a reason not to tighten much further |

**Chosen distribution — Uganda cases `reporting_rate`:** median **0.895**, 50% CI **[0.835, 0.948]**,
90% CI **[0.710, 0.975]** → factor median **1.12×**, 90% **1.03×–1.41×**.
Construction: true = 20 confirmed + 1 probable (≈85% likely a true case) + M unpresenting
mild/imported infections, with M median ≈ 1.5 and a 95th percentile ≈ 7.3;
20 / 0.895 = 22.35 ≈ 20 + 0.85 + 1.50, and 20 / 0.710 = 28.17 ≈ 20 + 0.85 + 7.32.
Nudged up by 0.005 from 0.890 and the tails tightened marginally (0.700 → 0.710, 0.974 → 0.975,
0.828 → 0.835, 0.945 → 0.948): **93** rather than 86 days have now elapsed since the last confirmed
case with no reclassification anywhere in the repo, while the evidence base (WHO report 17, the IMC
cascade to 8 September) is otherwise unchanged.
**Not set to 1.0**: WHO's own count already exceeds the confirmed count by one case, so perfect
ascertainment is excluded by the data.
**Implied true cases:** 20 / 0.895 = **≈22.3** (50%: 21.1–24.0; 90%: 20.5–28.2).

---

## 7. Uganda — deaths

| Signal | Arithmetic / value | Direction |
|---|---|---|
| **Known probable death excluded from the confirmed count** | WHO report 17 (data as of 6 September): **3 deaths = 2 confirmed + 1 probable**, CFR 14.3% — stable across every WHO report from 30 May to 6 September. Africa CDC and the MoH dashboard report 2 (CFR 10.0%). Per the authority rule, WHO's classification governs ⇒ confirmed-only deaths capture **2 / 3 = 0.667** of the deaths *already known to WHO* | Down, large and **directly measured** — the dominant driver |
| Facility-based fatal cases | Both confirmed deaths occurred in care (the first died 15 May at a Kampala facility and was confirmed post-mortem); **no community-death stream was ever reported in Uganda**, against DRC's **61.69%** this week | Up: no evidence of an unobserved fatal channel |
| Surveillance sensitivity for an unexplained VHF death | 594 / 604 alerts verified (98.3%); 5,465 travellers screened; four operational laboratories including mobile labs at Bwera (Kasese) and Arua City with <24 h turnaround; 3,525 persons tested for 20 cases; and the IMC partner cascade still processing **94 case-definition alerts and 31 samples** in the border districts to 8 September | Up: an unexplained VHF death in a border district would very likely alert |
| Low observed CFR | 10.0% confirmed-only (14.3% with probables) vs the pooled 32.8% and the adjusted 25.1–31.4%; attributed in-repo to case mix and to **remdesivir for all patients** (Kaseya, 7 August), not to missing deaths | Read as "one fatal case sits in the probable bucket", which is precisely the measured 2/3 shortfall. Allowed to widen the lower tail rather than move the median |
| Closure | **WHO report 17 (6 September) lists the outbreak as ended** and adds no death; WHO declared it over on 25 August; **93 days** elapsed at the forecast_date | Up: the count is final on the reported side |

**Chosen distribution — Uganda deaths `reporting_rate`:** median **0.667** (= 2/3, from the WHO
confirmed+probable count), 50% CI **[0.592, 0.816]**, 90% CI **[0.450, 0.960]** → factor median
**1.50×**, 90% **1.04×–2.22×**. The upper tail (0.960) covers the ~10% chance that the probable death
is ultimately a non-case; the lower tail (0.450, true ≈ 4.4 deaths) covers an additional undetected
fatal importation in a border district, made less likely by the 93 elapsed days, WHO's 25 August
end-of-outbreak declaration, report 17's "ended" status and the still-running IMC alert cascade, but
not excluded. Tails tightened marginally from [0.440, 0.957] for that reason; the median is unchanged
because the underlying 2-of-3 measurement is unchanged.
**Implied true deaths:** 2 / 0.667 = **≈3.0** (50%: 2.45–3.38; 90%: 2.08–4.44).
**Implied Uganda true CFR** ≈ 3.0 / 22.3 = **13.5%**, still below the pooled and adjusted bands —
justified by the case mix (early-detected importations, referral-hospital care, remdesivir for all
patients, no community transmission) rather than by missing deaths.

---

## 8. Why the countries and the metrics differ

* **DRC ≫ Uganda in both metrics** (3.13× vs 1.12× for cases; 2.20× vs 1.50× for deaths):
  DRC test positivity **22.41% in Ituri** against Uganda's **0.567%** (≈40 : 1); **4.011** contacts
  listed per case in DRC (WHO's own figure: 13) against **41.55** in Uganda, and **16%** of *expected*
  contacts ever identified in DRC against 836/836 fully followed in Uganda; **only ~20% of DRC cases
  found through listed contacts and ~40% ever linked to a chain** (WHO IHR EC) against a fully
  reconstructed Ugandan chain; **61.69%** of DRC confirmed deaths occurring outside designated
  treatment centres, with Ituri swabbing **71.3%** of its death alerts and 101 of 201 rings (50.3%)
  opened, against both Ugandan deaths occurring in care; alert verification **82.95%** in DRC against
  **98.3%** in Uganda; **49.3%** of investigated suspects isolated; North Kivu holding 376–403
  patients against 228 standards-compliant beds and notifying **54.2%** of expected community alerts;
  an operational agency stating that **undetected chains are already established in the main
  hotspots**; and pay arrears removing screening, decontamination and community-engagement functions
  — with no Ugandan analogue.
* **DRC: deaths better ascertained than cases** (r_D 0.455 > r_C 0.320, ratio 1.42). Deaths are
  visible events actively swabbed post-mortem (North Kivu **97.1%** of alerted deaths, Ituri 71.3%,
  combined **82.9%**) and about 38% of them now occur inside treatment centres where capture is
  higher; mild and moderate survivors never present (1,798 recoveries against 3,605 deaths among
  7,475 reported cases at 16 September, with 2,072 cases carrying no recorded outcome). Quantified by
  the elevated apparent CFR: **48.28% crude / 53.72% censoring-adjusted** against **28.14%** in the
  frontline-worker cohort, **31.17%** in Bunia, **20.86%** in Bambu, and the labelled **32.8%
  (25.8–40.2)** pooled, **31.4% / 25.1%** under-ascertainment-adjusted and **25–51%** historical
  benchmarks ⇒ r_D/r_C ≈ 1.41 central. Independently endorsed institutionally: **WHO's IHR EC
  assessment uses mortality rather than cases as its growth indicator precisely because of "higher
  relative ascertainment of fatal outcomes"**. The gap is *wider* than last week (1.36 → 1.41)
  because the new adjusted-CFR benchmark lowers the expected true CFR, and because the death-capture
  channel improved while the case-detection signal deteriorated.
* **Uganda: deaths *worse* ascertained than cases** (r_D 0.667 < r_C 0.895) — the reverse ordering,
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
| DRC (2026-09-18) | cases | 7,614 | ≈23,790 | 19,780 – 28,730 | 15,700 – 38,070 |
| DRC (2026-09-18) | deaths | 3,676 | ≈8,080 | 6,745 – 9,548 | 5,406 – 12,461 |
| Uganda (2026-09-06) | cases | 20 | ≈22.3 | 21.1 – 24.0 | 20.5 – 28.2 |
| Uganda (2026-09-06) | deaths | 2 | ≈3.0 | 2.45 – 3.38 | 2.08 – 4.44 |

Implied DRC true crude CFR 33.96% (eventual ≈37.77%) — inside the labelled 25–51% band, above the
pooled 32.8% point and below its 40.2% CI upper bound.

**Change vs the 2026-09-15 prior** (0.330 / 0.450 for DRC cases / deaths; 0.890 / 0.667 for Uganda):
DRC cases 0.330 → **0.320** (level benchmarks unchanged at the 3× consensus; the downward shading
reflects Ituri positivity rising 14.2% → 22.4% on 36.8% fewer tests per day while reported cases fell
19.5% per day, MSF stating that undetected chains are already established in the main hotspots, North
Kivu notifying 54.2% of expected community alerts while holding 42% of its patients outside the
normed network, isolation of investigated suspects stuck at 49.3% and contact follow-up slipping to
86.5% with completeness-driven one-day collapses — against ring opening 33.6% → 50.3%, alert
verification 81.7% → 83.0%, contacts per case 3.72 → 4.01, Sud Ubangi entering the reporting system
and WHO measuring a 25.0% fall in Ituri's 21-day case count);
DRC deaths 0.450 → **0.455** (Ituri swab coverage of death alerts 66.9% → 71.3%, combined coverage
77.7% → 82.9%, the community-death share falling 68.3% → 61.7% because community confirmed deaths
fell 27%/day on flat alert volumes and higher swab coverage, and the new adjusted-CFR benchmark
lifting r_D/r_C 1.36 → 1.41 — partly offset by the 0.010 fall in the case rate and by North Kivu's
care overflow); Uganda cases 0.890 → **0.895** and deaths **0.667** unchanged, both with marginally
tightened tails on 93 rather than 86 elapsed days. The DRC anchor advances from 2026-09-12 to
**2026-09-18**; Uganda's stays at **2026-09-06** because WHO report 18 does not cover Uganda.

---

## 10. Main uncertainties

1. **The applied benchmarks.** (a) *WHO Secretariat 3–4× true epidemic size* — IHR Emergency
   Committee meeting report of 28 August 2026 (meeting 18 August; assessment period 17 May –
   12 August), `flexible_summary.json`, `confidence: high`. Most authoritative statement in the repo
   but **no method detail beyond "triangulation across multiple methods and data sources"**, no
   interval, and its data cut is now **37 days** before the anchor, over which reported cases rose
   from roughly 4,660 (12 Aug) to 7,614 (+63%). (b) *Africa CDC 3× / 30–40% detected* — AP wire,
   2 September and 21 August, both `confidence: med`, single quoted figures with no denominator or
   method, and **not updated for three weeks**. (c) *Under-ascertainment-adjusted BDBV CFR
   31.4% / 25.1%* — EID early release, 16 September 2026, `confidence: high`, but derived from a
   **110-case, single-district, 2007 outbreak** with a digitised line list; its own under-ascertainment
   estimate (~15%) is an order of magnitude smaller than anything plausible here, which is a warning
   that the setting does not transfer. (d) *Pooled BDBV CFR 32.8% (25.8–40.2)* — Sigfrid et al.,
   96.6% observational studies, pooling historical outbreaks of very different size and care context.
   (e) *Scoping-review band 25–51%*. These are the dominant sources of systematic error; (a) sets the
   case level and the new (c) is what moved φ_t this round.
2. **The CFR benchmarks conflict and none has authority precedence.** φ_t = 0.38 is a judgement
   between an adjusted historical cluster at 0.25–0.33 and a 2026 setting far worse than the
   historical one. At φ_t = 0.328 the DRC death reporting rate would be ≈0.52; at φ_t = 0.50 it would
   be ≈0.34.
3. **Whether "true size of the epidemic" in the WHO statement means cases or cases-and-deaths.** It
   is read here as **cases**; if it also covered deaths, the DRC death reporting rate would sit near
   0.25–0.33 rather than 0.455, and r_D/r_C would collapse to ~1. The same report's separate remark
   that fatal outcomes have "higher relative ascertainment" argues for the cases-only reading.
4. **Is the Ituri decline real?** This is the single largest question in this round. WHO measures a
   25.0% fall in Ituri's 21-day case count and INSP/MoH report Rt 0.9, but **Ituri's test positivity
   rose from 14.2% to 22.4% on 36.8% fewer samples per day**, MSF states that undetected chains are
   already established in the main hotspots, and `effectiveness_summary.json` records explicitly that
   **no outlet quantifies what share of the Ituri decline is real transmission reduction as opposed
   to reduced detection**. The case median is placed on the assumption that a material but minority
   share of the decline is detection loss; if it is mostly detection loss, 0.265 (the lower quartile)
   or below is the right level.
5. **Why testing volume fell.** Nothing in the repo explains the 36.8% fall in Ituri sample
   throughput — fewer suspects, fewer teams, reagent supply, or pay arrears are all consistent with
   the recorded strikes, stock-outs and "weak upward reporting of data in several health zones", but
   none is quantified.
6. **The case-origin measure is stale.** "Up to 80% of new cases outside known contacts" (2 Sep) and
   WHO's "~20% found through listed contacts / ~40% ever linked to a chain" (12 Aug data) are the
   most control-relevant numbers and neither has been re-measured; the follow-up-of-listed-contacts
   measure (86.5%) points the other way and the two have never been reconciled by any source.
7. **Backfill vs permanent loss — the largest conceptual risk.** This estimate targets the
   *never-captured* fraction, but the observable gap at any instant mixes it with late reporting, and
   the level anchors are themselves instantaneous reported-vs-true statements.
8. **φ_r (censoring adjustment).** The 10-day death-lag choice is coarse; φ_r anywhere in
   [0.517, 0.564] is defensible, which moves r_D/r_C between ~1.36 and ~1.48 at φ_t = 0.38 and hence
   DRC deaths' median reporting rate between ~0.435 and ~0.475.
9. **The funnel's identifiability, and which reading to take.** Constant-c gives 0.474, c rising with
   measured swab coverage gives 0.500, and constant-s gives an implausible 0.373 and is rejected. The
   chosen 0.455 sits *below* both admissible readings, on the CFR link, because North Kivu's care
   overflow (42% of patients outside the normed network, no bed at Butembo or Katwa) directly
   undermines the funnel's "0.95 capture inside" assumption in the growth province.
10. **The community-death share is genuinely ambiguous, and its decomposition drives the death
    estimate.** This week community confirmed deaths fell 27%/day while death alerts were flat and
    swab coverage rose, which reads as better relative capture; but Ituri published no death-alert or
    swab figures at all on **16 and 17 September**, so the Ituri swab-coverage estimate rests on four
    of six days.
11. **North Kivu is now the dominant directional risk.** Cases +76.1% and deaths +40.4% between
    21-day windows, its highest incidence of the outbreak, provincial CFR 60.7% against Ituri's
    45.8%, 376–403 patients for 228 standards-compliant beds, 54.2% of expected community alerts
    notified, household decontamination at 21–48%, no security support at its Butembo-axis control
    points — yet it swabs 97.1% of its alerted deaths. If its *case* ascertainment is materially
    worse than the national average implies, the DRC case rate belongs nearer the 0.265 lower quartile.
12. **Sud Ubangi and the fluvial corridor remain barely measured.** The seventh province now reports
    contact follow-up (100% of 42 contacts on 18–19 September) but its two community deaths of
    18 September were still awaiting INRB results at the anchor.
13. **Uganda's probable case and death.** Uganda's entire death estimate hinges on one
    WHO-classified probable death that Africa CDC and the MoH do not count, on a base of two. If it
    is discarded as a non-case, Uganda's death reporting rate jumps to ≈0.95; that scenario is the
    90% upper bound. The country's status is `ended`, WHO closed it on 25 August and WHO report 18
    does not mention it — these rows describe a **closed chain**, not current transmission.
14. **No serology anywhere in the repo.** Neither the asymptomatic/subclinical BDBV fraction nor any
    outbreak seroprevalence survey appears in these files, so "true cases" here means *true
    symptomatic infections meeting the case definition*, not true infections. A material asymptomatic
    fraction would push both countries' case reporting rates lower than stated.
15. **Residual series-quality defects and harmonisation breaks.** The anchor-week rows of
    `DRC_numerical_data_daily.csv` are clean and independently corroborated by the INSP N°122–N°128
    narratives and by two summation checks — but the metadata's 17 September fallback again carries a
    bogus recoveries value of 7 (correctly dropped from the CSV), the suspected-case, suspected-death
    and suspects-under-investigation columns remain frozen at 4 August, 11 July and 4 August, the
    validated-suspect count for 17 September (1,329) is an unexplained outlier, the affected-zone
    count moved 62 → 63 and **North Kivu's bed-occupancy denominator was redefined mid-week**, so
    several series are not comparable across the anchor week.
16. **The "peak passed / under control" claim remains an official self-assessment.** Recorded in
    `effectiveness_summary.json` as `direction: mixed`, `confidence: med`, and contested within the
    same record by the UN humanitarian coordinator ("premature", "progress fragile", "exponential in
    North Kivu") and by Africa CDC ("uneven"). It is not used to move the level.
17. **Mobility layers are structural, not observational.** The mirror is unchanged since 2026-07-27:
    IDP matrices stop at 2025-12-22, the March Flowminder "inflow" file is byte-identical to the
    outflow file, and **Kilo (7.35% of D+31 destinations) was dropped in canonicalisation**. They
    support the *where* of under-observation and the scale of the Uganda-bound flow (4,357 daily /
    30,500 weekly passengers over 7 PoEs) but cannot quantify a reporting rate. The open-source
    nowcast records carry **no numerical output** for this outbreak, so they could not be used as an
    independent check.
18. **Vaccination reached the epicentre only after the anchor.** The frontline-worker campaign was
    officially launched at the Grand Laboratoire in Bunia on **19 September**, one day after the
    anchor; the true-CFR benchmark used here is still the no-vaccine one.

---

## 11. Self-check performed

* **Range:** `reporting_rate` ∈ (0,1] on all four (country × metric) distributions (0.200–0.975);
  `underreporting_rate` ∈ [0,1) (0.025–0.800); `underreporting_factor` ≥ 1 (1.03–5.00). ✔
* **Cross-quantity coherence**, all five quantiles per (country, metric):
  * DRC cases: 1−0.320=0.680; 1−0.385=0.615 (lo50); 1−0.265=0.735 (hi50); 1−0.485=0.515 (lo90);
    1−0.200=0.800 (hi90). 1/0.320=3.1250→3.13; 1/0.385=2.5974→2.60 (lo50); 1/0.265=3.7736→3.77
    (hi50); 1/0.485=2.0619→2.06 (lo90); 1/0.200=5.0000→5.00 (hi90). ✔
  * DRC deaths: 1−0.455=0.545; 1−0.545=0.455 (lo50); 1−0.385=0.615 (hi50); 1−0.680=0.320 (lo90);
    1−0.295=0.705 (hi90). 1/0.455=2.1978→2.20; 1/0.545=1.8349→1.83 (lo50); 1/0.385=2.5974→2.60
    (hi50); 1/0.680=1.4706→1.47 (lo90); 1/0.295=3.3898→3.39 (hi90). ✔
  * Uganda cases: 1−0.895=0.105; 1−0.948=0.052 (lo50); 1−0.835=0.165 (hi50); 1−0.975=0.025 (lo90);
    1−0.710=0.290 (hi90). 1/0.895=1.1173→1.12; 1/0.948=1.0549→1.05 (lo50); 1/0.835=1.1976→1.20
    (hi50); 1/0.975=1.0256→1.03 (lo90); 1/0.710=1.4085→1.41 (hi90). ✔
  * Uganda deaths: 1−0.667=0.333; 1−0.816=0.184 (lo50); 1−0.592=0.408 (hi50); 1−0.960=0.040 (lo90);
    1−0.450=0.550 (hi90). 1/0.667=1.4993→1.50; 1/0.816=1.2255→1.23 (lo50); 1/0.592=1.6892→1.69
    (hi50); 1/0.960=1.0417→1.04 (lo90); 1/0.450=2.2222→2.22 (hi90). ✔
    (all within 2-dp / 3-dp rounding; monotone transforms carried through so the upper tail of
    `reporting_rate` is the lower tail of the other two)
* **Ordering** `lo90 ≤ lo50 ≤ median ≤ hi50 ≤ hi90` verified row by row on all 12 rows. ✔
* **Per-country and per-metric differences justified from the data** (§8). ✔
* **6 rows per country** (3 quantities × 2 metrics), 12 rows total; header exactly
  `forecast_date,anchor_date,country,metric,quantity,median,lo50,hi50,lo90,hi90`; rates to 3 dp,
  factors to 2 dp; **no** `horizon` / `days_from_anchor` columns. ✔
* **Every figure traces to a file listed in §1.** ✔
