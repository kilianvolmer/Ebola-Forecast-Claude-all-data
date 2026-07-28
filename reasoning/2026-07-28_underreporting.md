# Current underreporting nowcast — 2026 Bundibugyo virus disease outbreak (DR Congo, Uganda)

**forecast_date:** 2026-07-28 (from run context; no clock available)
**Output:** `/home/user/Ebola-Forecast-Claude-all-data/forecasts/underreporting/2026-07-28.csv`
**Prior companion file:** none — globs of `reasoning/**/*` and `forecasts/**/*` returned no files, so this is the first run and no prior was carried forward.

This is a **present-state nowcast keyed to `anchor_date`** of the *permanent* undercount
(cases and deaths that will never enter the confirmed counts). It is **not** a late-reporting
backfill estimate and **not** a 1–4-week forecast of counts. There are no horizon columns.

---

## 1. Sources actually read (all in-repo)

| File | Used for |
|---|---|
| `data/processed/DRC_numerical_data_daily.csv` | DRC daily cumulative confirmed cases/deaths/recoveries, daily validated suspected cases, daily community deaths among them, suspects in isolation/under investigation. Series ends **2026-07-25**. |
| `data/processed/DRC_numerical_data_daily_metadata.json` | Provenance (INRB-UMIE/BDBV2026-Data mirror of INSP sitreps), confirms latest date 2026-07-25 / values 3200 & 1405, INSP SitRep **N°72 of 25-07-2026** as the source document. |
| `data/processed/uganda/numerical_data_uganda_cases.csv` | Uganda daily/cumulative confirmed cases, 2026-05-15 → **2026-07-21**; last new case 2026-06-21. |
| `data/processed/uganda/numerical_data_uganda_numerical_values.csv` | Uganda dashboard snapshot as of 2026-07-21: 20 confirmed, 2 deaths, 18 recoveries, 15 imported / 5 local, 831 contacts listed, 821 completed 21 days, 0 active, 604 alerts / 594 verified, 2,482 persons tested, 5,465 travellers screened. |
| `data/processed/uganda/numerical_data_uganda_metadata.json` | Dashboard as-of date 2026-07-21. |
| `data/context-summaries/context_summary.json` | Surveillance/data-quality, health-system, community-behaviour, security records: detection delay, Mongbwalu retrospective death audit, harmonisation/reclassification history incl. 22 July harmonisation, alert funnel, laboratory backlog and test positivity, community-death share, HCW and zone-level CFRs. |
| `data/spread-summaries/spread_summary.json` | Country record for Uganda (WHO confirmed **+ probable** counts, 42-day countdown), zone-level harmonisation effects, provincial detail. |
| `data/npi-summaries/npi_summary.json` | Contact listing/follow-up series for DRC (to 25 July) and Uganda (to 19 July), laboratory/testing counts, positivity. |
| `data/pharma-summaries/pharma_summary.json` | CTE build-out; Germany medevac record. |
| `data/web_research/other_findings_summary.json` | **WHO true-scale benchmark (2–4× / "more than double")**, contact-tracing denominator discrepancy, unconfirmed local mortality claim in Djugu, ETC arson with 18 untraced absconders. |
| `data/web_research/effectiveness_summary.json` | Contact-tracing shortfall, 4-day test turnaround, burial-capacity gaps, strikes, health-post closures, insecurity, Uganda containment milestone. |
| `data/web_research/acceptance_summary.json` | Safe-burial refusal, treatment-centre avoidance/late presentation (>60% of deaths in community), clandestine burials, Uganda border-market non-compliance. |
| `data/web_research/flexible_summary.json` | **BDBV historical CFR benchmark 25–51%**, "detection ceiling" preprint (37.5% crude / 67.3% resolved CFR), ascertainment-artefact preprint (48.6% positivity), notification-rate-ratio preprint (Uganda 15 imported + 5 secondary), lab-capacity expansion, epiforecasts nowcast existence, Ituri population denominators. |
| `data/raw/bdbv2026_mobility_data/README_bdbv2026_mobility_data.md` | Description of the mobility mirror; coverage/limitation caveats. |
| `data/raw/bdbv2026_mobility_data/data/cross-border-movements/processed/cross_border__poe_passengers__static.csv` | 7 Uganda-bound points of entry, passenger volumes. |
| `data/raw/bdbv2026_mobility_data/data/flowminder_short_trips/processed/flowminder_short_trips__outflow_20260524__static.csv` | D+31 destination shares out of the Bunia/Mongbwalu/Rwampara cohort. |

No external/remembered numbers are used. The one imported benchmark (historical BDBV CFR band)
and the one imported true-scale multiplier (WHO 2–4×) are **labelled as such below**, both taken
from files in this repo, and both treated as uncertain.

---

## 2. Frame: countries in / out, and the anchor

**Included (active or recently active *reported transmission chains* with local cases):**

* **Democratic Republic of the Congo** — active, growing transmission across Ituri, North Kivu,
  South Kivu, Tshopo and Haut-Uele (48 affected health zones/districts in the combined
  DRC–Uganda tally per Africa CDC, 21 July).
* **Uganda** — 20 confirmed cases in Kampala/Wakiso, of which **5 locally acquired**
  (dashboard; WHO reports 6 secondary cases detected during contact follow-up on 19 July, and
  a 21st **probable** case). This is a genuine cross-border transmission chain, not a
  medevac-only import, so it is **in**. At the anchor it is *silent, not active*: last confirmed
  case 2026-06-21, last patient discharged 2026-07-16, 42-day countdown running to ~2026-08-27,
  no end-of-outbreak declaration. The Uganda estimate is therefore the cumulative undercount of
  a closed/silent chain, not of ongoing transmission.

**Excluded, and why (single imported/medevac cases with no secondary transmission):**

* **France** — one imported case; WHO notes (12 and 19 July) the *absence of secondary
  transmission* following it (`context_summary.json`).
* **Germany** — one humanitarian worker infected in Bunia and **medically evacuated** to
  Frankfurt University Hospital (`pharma_summary.json`, `spread_summary.json`).
* **South Africa** — no laboratory-confirmed cases (NICD, 29 June); preparedness only.

**Anchor dates (as-of date of the latest reliable reported counts, per country):**

* **DRC — `anchor_date` = 2026-07-25**: **3,200** cumulative confirmed cases and **1,405**
  confirmed deaths (INSP SitRep N°72, via `DRC_numerical_data_daily.csv` +
  `..._metadata.json`). Independently corroborated by Al Jazeera, 27 July 2026:
  "Ebola infections in DR Congo surge to 3200 with 1405 deaths"
  (`effectiveness_summary.json` source list) — aggregator and national source agree exactly.
* **Uganda — `anchor_date` = 2026-07-21**: **20** confirmed cases and **2** confirmed deaths
  (MoH dashboard as-of 2026-07-21; Africa CDC brief of 21 July gives the identical 20 / 2 /
  18 recoveries / 4 HCW cases / 0 in isolation / 0 contacts). Uganda's series is 4 days older
  than DRC's, so the anchors are kept per-country rather than forced to one date.

**Reconciliation of disagreeing sources on matching dates (rule: WHO / national MoH over aggregators):**

* WHO's crude CFR among confirmed cases (`context_summary.json`): 32.1% → 36.6% (5→12 July) →
  39.9% (19 July). INSP on 19 July: 967 / 2,423 = **39.91%**. Exact agreement → the INSP series
  is the authoritative numerator/denominator basis and is used throughout.
* Africa CDC on 16 July adjusted the national total from 2,180 to 2,181 (Tshopo case) — an
  aggregator-level difference of 1 case, immaterial; INSP values kept.
* Uganda: WHO counts **21 cases (20 confirmed + 1 probable)** and **3 deaths (2 confirmed +
  1 probable)** as of 5 July; Africa CDC and the MoH dashboard count **20 / 2** (confirmed only,
  "all suspected cases in Uganda were reclassified following investigation"). WHO is the more
  authoritative classifier, so WHO's 21 / 3 is used as the *known floor on truth* while the
  *reported confirmed* numerator stays 20 / 2. This single discrepancy is the largest measured
  driver of Uganda's death undercount.

---

## 3. Per-country / per-metric signals, with arithmetic

### 3.A DRC — the observed CFR structure (shared input to both metrics)

1. **Crude CFR at anchor:** 1,405 / 3,200 = **0.4391 → 43.9%**.
2. **Resolved-outcome CFR:** 1,405 / (1,405 + 571) = 1,405 / 1,976 = **0.7110 → 71.1%**
   (1,224 of 3,200 reported cases have no recorded outcome — 38.3%).
3. *Cross-check that the repo series is the one the literature used*: on 2026-07-13 the same file
   gives 2,011 cases / 754 deaths / 366 recoveries → crude 754/2,011 = **37.49%** and resolved
   754/1,120 = **67.32%**; the medRxiv "detection ceiling" preprint (17 July) reports exactly
   **37.5% crude and 67.3% resolved**. The repo numerical series and the in-repo literature
   reconcile, so the preprint's interpretation (a flat case count with a rising death-to-case
   ratio = *saturated detection*, not a true plateau) applies to these very numbers.
4. **22 July harmonisation (magnitude of already-known-but-uncounted material):** INSP integrated
   the harmonised Ituri and North Kivu provincial databases in one day: cases 2,536 → 2,905
   (+369 = **+14.55%** on the old base, **12.70%** of the new total) and deaths 1,033 → 1,269
   (+236 = **+22.85%** on the old base, **18.60%** of the new total). INSP footnotes explicitly
   that the jump reflects database integration, not 24-hour notifications.
5. **Censoring-adjusted CFR among *reported* cases (φ_r).** Deaths resolve faster than recoveries,
   so 43.9% is biased low and 71.1% biased high (Africa CDC and INSP both footnote that a
   daily/cumulative ratio underestimates the true ratio). Using a ~10-day death lag and putting
   the earlier case count on the post-harmonisation basis:
   cases(2026-07-15) = 2,124 × (2,905/2,536 = 1.1455) = **2,433**; 1,405 / 2,433 = **0.5775**.
   → **φ_r ≈ 0.575**, bracketed by [0.439, 0.711].

**Expected/true CFR (φ_t) — three candidate references, all in-repo:**

* **(Labelled external benchmark)** Historical BDBV case-fatality range **25%–51%**, from the
  PRISMA-ScR scoping review of 4,379 records / 100 studies (Boatemaa, Osei & Forkuo,
  *BMC Infect Dis*, 9 July 2026) recorded in `data/web_research/flexible_summary.json`
  (`confidence: high`). Treated as uncertain and as an *outbreak-average* band, not a
  setting-specific truth. Given no licensed therapeutic or vaccine for BDBV, >60% of deaths
  occurring before any care, and the PARTNERS trial only beginning to enrol, the upper half of
  the band is the relevant region: φ_t ≈ **0.43** central, 0.35–0.51 range.
* **Best-ascertained in-repo subgroup — health-care workers** (occupationally monitored, so mild
  cases are unlikely to be missed): 112 confirmed HCW cases, 35 deaths, 36 recovered
  (INSP 7–12 July; WHO confirms 112/35 on 12 July). Crude 35/112 = **31.25%**; resolved
  35/71 = **49.30%**; resolution completeness 71/112 = 63.4%, essentially the same as the
  national 1,976/3,200 = 61.8%, so the comparison is apples-to-apples.
* **Best-access urban zone — Bunia** after the 22 July harmonisation: CFR among confirmed
  **25.1–28.2%** (vs Mongbwalu 47.6%, Lita 56.4–57.4%, Mangala 62.3–68.6%, Mandima 54.5–69.2%,
  Mambasa 62.5–80.0%). The 2.5-fold zone spread tracks access/ascertainment, not plausible
  biological severity differences.

**Ratio of death- to case-reporting rates, r_D / r_C = φ_r / φ_t** (the censoring factor cancels
because it applies to both the reported and the true series):

| Reference for φ_t | Arithmetic | r_D / r_C |
|---|---|---|
| Historical band, upper limit 0.51 | 0.575 / 0.51 | **1.13** |
| Historical band, central 0.43 | 0.575 / 0.43 | **1.34** |
| HCW subgroup, crude-to-crude | 0.4391 / 0.3125 | **1.41** |
| HCW subgroup, resolved-to-resolved | 0.7110 / 0.4930 | **1.44** |
| Bunia zone, crude-to-crude | 0.4391 / 0.2665 | **1.65** |
| Historical band, lower region 0.35 | 0.575 / 0.35 | **1.64** |

→ **r_D / r_C ≈ 1.35 central, 1.10–1.65 range.** Direction: **deaths are ascertained better than
cases**, the classic Ebola signature of an elevated apparent CFR driven by missing mild and
moderate survivors (only 571 of 3,200 reported cases are recorded recoveries). WHO says the same
thing mechanistically: it attributes the rise in crude CFR from 32.1% to 39.9% to *delayed
detection, late presentation and the high community-death share*, "rather than to increased
disease severity".

### 3.B DRC — cases

**Level anchor (labelled external benchmark, in-repo):** WHO's own true-scale statements, via
`other_findings_summary.json`: STAT News/AP (22 July 2026) reports **WHO estimating the true
scale at two to four times official figures**; Al Jazeera (25 July 2026) reports the **WHO
Director-General warning actual cases could be "more than double" government figures**. The repo
flags the multiplier as unresolved between the two. Factor 2–4 → reporting_rate **0.25–0.50**.
This is the most authoritative in-repo quantification of case underreporting and sets the centre
of the distribution; the other signals set the tails.

Signals pushing toward / below the low end of that range:

| Signal | Arithmetic / value | Direction, rough magnitude |
|---|---|---|
| Contact-identification denominator (Africa CDC DG via Xinhua, 22 July) | ~**97,000** contacts should have been traced; ~**10,000** identified, 8,500 actively followed → **10.3%**. INSP's own 15,440 listed on 25 July = **15.9%** of 97,000 | Most transmission unobserved; strongly down. Not a direct case-ascertainment ratio (contacts ≠ cases), so used for the low tail, not the median |
| Unknown transmission chains (STAT/AP, 22 July) | ~**80%** of new cases from unknown chains; Africa CDC: >70% of new cases and 60% of new deaths arise in communities | Down: detection is reactive, not chain-based |
| Test positivity, Ituri (INSP, anchor week) | **51.3% on 25 July (115/224)**, 32.9–37.2% on 20–24 July, vs North Kivu 5.2–12.5%, Haut-Uele 25–50%, Uganda 0.89%. Ituri:Uganda ratio ≈ **58:1** | Testing far below need where ~90% of cases are; strongly down |
| Alert funnel, Ituri | Alert **reporting** rate 40% (11 of 25, safe-burial pillar, 15 July); 24-h **investigation** rate 53.8–81.9% on 20–25 July (81.9% of 588 on 25 July). Product 0.40 × 0.82 ≈ **0.33** as a crude per-event detection proxy | Down; supports a 0.20 low tail |
| Contact follow-up of *listed* contacts (INSP, 25 July) | 12,010 / 15,440 = **77.8%** vs the 95% target (Ituri 75.6%, Haut-Uele 64.8%); 10 Ituri zones reported no data on 25 July; >1,400 Ituri contacts unreached in the week to 19 July | Down, moderate |
| Care-seeking / acceptance | "Those who go to the ETC must die" (HumAngle); rumours + fear of isolation deter testing (Euronews, Radio Okapi); ETC arson with **18** suspected patients absconding untraced; INSP footnote on integrating "confirmed cases still in the community and cases of absconding" | Down; mild cases and absconders never confirmed |
| Access / insecurity | ~90% of cases in remote Ituri; M23 control of Goma; ADF; **9 of 12** health posts in the Heritage health area (Djugu) closed 15 July; response-worker strikes (three escalations, 15–25 July) blocking ETC access; a Djugu sector chief reporting **>100 local deaths** not confirmed by authorities | Down; whole sub-areas effectively unsurveyed |
| Displacement/mobility | Ituri ~7 M people with ~13% displaced (SSHAP); >1.15 M IDPs nationally (Africa CDC); IDP matrices in the mirror end **2025-12-22**, so no concurrent displacement layer; Flowminder D+31 shows 21.6% of the Bunia/Mongbwalu/Rwampara cohort in Lita, 16.3% Nizi, 12.0% Bambu (Kilo 7.35% dropped in canonicalisation) — the zones that later show the highest apparent CFRs (Lita 56–57%, Nizi 44–48%) | Down: seeding into the least-observed zones |

Signals pushing **up** (better ascertainment than the pessimists imply): ~1,400 alerts/day
nationally with 85.1% investigated on 25 July; 15,440 contacts under follow-up; laboratory
capacity expanded from ~200–400 tests/day at 2 sites to a network of 10 labs and >2,000 tests/day
(WHO EUL announcement, 2 July) and 16 labs operational by 19 July; systematic post-mortem
swabbing; UNHAS flying samples; Al Jazeera (27 July) noting improved detection is itself finding
extra cases; repeated retrospective harmonisations that keep *adding* previously uncounted cases
(+369 on 22 July; 77 unallocated cases reallocated in the week to 5 July).

**Chosen distribution — DRC cases reporting_rate:** median **0.350**, 50% CI [0.280, 0.440],
90% CI [0.200, 0.580] → factor median **2.86×**, 90% **1.72×–5.00×**. The 90% interval brackets
WHO's stated 2–4× with a lower tail for the detection-ceiling / 10%-contact-identification
reading and an upper tail for the "harmonisation keeps catching up" reading.
Implied true cumulative cases: 3,200 / 0.35 = **≈9,140** (50%: 7,270–11,430; 90%: 5,520–16,000).

### 3.C DRC — deaths

| Signal | Arithmetic / value | Direction, rough magnitude |
|---|---|---|
| **Direct in-repo audit of missed deaths** (INSP/AfroWHO, Mongbwalu, 1 Apr–14 May) | Retrospective review of 256 hospital records found **57 hospital deaths**; a meeting with 5 health-area nurses surfaced **45 further community deaths never notified** → 45 / (57+45) = **44.1% of deaths unnotified**, i.e. a reporting rate of 57/102 = **0.559** at that time | The single most direct measurement; anchors the median near 0.45–0.56 |
| Community-death share (detection channel) | WHO: of 430 confirmed deaths investigated to 5 July, **397 (92.3%)** occurred in the community or before admission; INSP 2/4 July: **359 of 392** recorded deaths in the community; 24-h confirmed community deaths late July: 32 of 51 (25 July), 36 of 45 (24 July), 41 of 62 (22 July) | Neutral-to-down: community deaths *are* being swabbed and counted, so this measures channel, not loss — but every failure of that channel is a permanent loss |
| Post-mortem swab refusal | INSP's **#1-ranked challenge every single day** from 27 May to 26 July, stated impact "delayed confirmation and **under-estimation of cases**"; named refusals at Mandima, Aru, Bambu, Rwampara, Nyankunde, Nizi (20–23 July); 3 bodies unswabbed at Butembo (13 July), 2 at Oicha/Beni (14 July), 1 failed swab at Butembo on 21 and 22 July | Down: refused swabs become probable-or-discarded, never confirmed |
| Probable deaths excluded from confirmed counts | **56** potential probable cases (unswabbed deaths with an epi link) under validation on 17 June across 10 health zones; INSP footnotes daily that community suspected deaths are "under in-depth investigation for possible reclassification as non-cases or probable cases" | Down: a standing pool of true deaths outside the confirmed count |
| Unsafe / clandestine burials & burial capacity | Continued clandestine unsafe burials (CONAFOD via Radio Okapi, 20 July); burial-supply shortages and health zones still without operational burial teams (STAT/AP, 22 July); 2 SDBs abandoned in Ituri on 5 July | Down |
| Harmonisation asymmetry | 22 July integration raised deaths by **22.85%** vs cases by 14.55%; 25 deaths added as backlog on 16 June; 10 deaths reallocated in the week to 5 July; INSP footnotes from 25 May that "deaths among confirmed cases are underestimated because diagnostic confirmation is late" | Down, and a caution against pushing r_D too far above r_C |
| CFR structure (§3.A) | r_D / r_C ≈ **1.35** (1.10–1.65) | Deaths better ascertained than cases, moderately |
| Bottom-up funnel check | ~60% community deaths × ~50% of those reaching a reported+swabbed+confirmed endpoint in Ituri + ~40% facility deaths × ~0.9 ⇒ 0.30 + 0.36 = **≈0.66** | Up-weighting counterpoint; ignores wholly unsurveyed areas, probable deaths and undetected fatal cases, so treated as an upper-mid reference |

**Chosen distribution — DRC deaths reporting_rate:** central taken from the CFR link,
1.35 × 0.350 = **0.4725 → 0.470**, cross-checked against the Mongbwalu audit (0.559, pre-scale-up)
and the funnel check (0.66) on the high side and the alert/refusal/probable-pool signals on the
low side. Median **0.470**, 50% CI [0.390, 0.570], 90% CI [0.280, 0.720] → factor median
**2.13×**, 90% **1.39×–3.57×**.
Implied true cumulative deaths: 1,405 / 0.47 = **≈2,990** (50%: 2,465–3,603; 90%: 1,951–5,018).

**Joint coherence check.** Implied true crude CFR at the anchor = 2,990 / 9,140 = **32.7%**;
un-censoring with the same factor used for the reported series (0.4391/0.5775 = 0.760) gives an
eventual true CFR of 32.7% / 0.760 = **43.0%** — inside the 25–51% BDBV band and in its upper
half, as the no-therapeutics / late-presentation setting requires. At the joint extremes:
(r_C 0.20, r_D 0.28) → 5,018/16,000 = 31.4% crude ≈ 41.3% eventual; (r_C 0.58, r_D 0.72) →
1,951/5,517 = 35.4% crude ≈ 46.5% eventual. Both tails stay inside the benchmark band, so the
two metric distributions are mutually consistent as well as individually defensible.

### 3.D Uganda — cases

| Signal | Arithmetic / value | Direction |
|---|---|---|
| **Known probable case excluded from the confirmed count** | WHO: 21 cases = **20 confirmed + 1 probable** (as of 5 July, unchanged since 30 May). Confirmed-only reporting therefore captures at most 20/21 = **0.952** of cases already known to WHO | Down, small and *measured* |
| Test positivity | 20 confirmed of **2,242** samples = **0.89%** (Africa CDC, 13 July); 20 of 2,482 persons tested = **0.81%** at the anchor. Compare Ituri 51.3% | Up, strong: testing volume far exceeds true burden ⇒ few symptomatic cases missed |
| Alert verification | **594 of 604** alerts verified = **98.3%** | Up, strong |
| Contact tracing closed out | 831 listed / **821 completed** 21 days / **0 active**; WHO (19 July): all **836** identified contacts completed 21 days, during which **6** secondary cases were detected | Up, strong |
| Outcome completeness | 2 deaths + 18 recoveries = **20 of 20** outcomes resolved ⇒ no censoring, no "lost" patients | Up |
| Observed CFR vs benchmark | 2/20 = **10.0%**, far *below* the 25–51% BDBV band. Naively φ_r/φ_t = 0.10/0.43 = 0.23 would imply deaths reported 4× worse than cases | Deliberately down-weighted: N=20 with all outcomes resolved; 15/20 were imported cases detected at screening/contact follow-up and treated early at Mulago; the band derives from community-based, late-presenting outbreaks. The *mechanism* it points at (fatal cases classified as probable rather than confirmed) is exactly what the WHO probable death is — so it is carried into the **deaths** row, not the cases row |
| Residual importation leakage | 15 of 20 cases imported from a 2–4×-undercounted DRC epidemic; **7** official PoEs carrying **4,357 mean daily** (30,500 weekly) passengers into Uganda (448+566+131+264+1,308+593+1,047 = 4,357); border closed from 27 May pushing movement to informal routes; documented **defiance of the border-market closure** at Mpondwe-Lhubiriha (27 May); 4 cross-border exposure clusters in Ntoroko under investigation in May; WHO repeatedly assessing importation risk as high because of "possible informal crossings linked to border closures" | Down, moderate: mild imported infections recovering at home in border districts would not appear |
| Time without a case | Last confirmed case 2026-06-21 (30 days before the anchor); 42-day countdown from 16 July; no linked case among 836 followed contacts | Up: bounds any hidden chain to a small, mild one |

**Chosen distribution — Uganda cases reporting_rate:** median **0.850**, 50% CI [0.770, 0.920],
90% CI [0.600, 0.960] → factor median **1.18×**, 90% **1.04×–1.67×**. Construction: true =
20 confirmed + 1 probable (≈85% likely a true case) + M unpresenting mild/imported infections,
M with median ≈2–3 and a 95th percentile ≈12. Implied true cases 20/0.85 = **≈23.5**
(90%: 20.8–33.3). Not set to 1.0: WHO's own count already exceeds the confirmed count by one case,
so perfect ascertainment is excluded by the data.

### 3.E Uganda — deaths

| Signal | Arithmetic / value | Direction |
|---|---|---|
| **Known probable death excluded from the confirmed count** | WHO: 3 deaths = **2 confirmed + 1 probable** (as of 30 May, 7 June, 14 June, 20–21 June, 28 June, 5 July — stable across six WHO reports). Africa CDC/MoH report 2. Per the authority rule, WHO's classification governs ⇒ confirmed-only deaths capture **2/3 = 0.667** of the deaths *already known to WHO* | Down, large and **directly measured** — the dominant driver |
| Facility-based fatal cases | Both confirmed deaths occurred in care (the first died 15 May at a Kampala facility and was confirmed post-mortem); no community-death cluster ever reported in Uganda | Up: no evidence of an unobserved fatal stream |
| Alerts / surveillance sensitivity | 594/604 alerts verified; 5,465 travellers screened; 2 mobile labs at Bwera and Arua with <24 h turnaround; 4 labs nationally | Up: an unexplained VHF death in a border district would very likely alert |
| Low observed CFR | 10% vs the 25–51% band | Ambiguous; read here as "one fatal case sits in the probable bucket", which is precisely the measured 2/3 shortfall. Allowed to widen the lower tail (a wholly unobserved fatal case in a border district) rather than move the median |

**Chosen distribution — Uganda deaths reporting_rate:** median **0.667** (= 2/3, from the WHO
confirmed+probable count), 50% CI [0.550, 0.780], 90% CI [0.360, 0.930] → factor median
**1.50×**, 90% **1.08×–2.78×**. The upper tail (0.930) covers the ~10–15% chance that the probable
death is ultimately a non-case; the lower tail (0.360, true ≈5.6 deaths) covers an additional
undetected fatal importation in Ntoroko/Kasese/Bundibugyo. Implied true deaths 2/0.667 = **≈3.0**
(90%: 2.15–5.56). Implied Uganda true CFR ≈ 3.0/23.5 = **12.8%**, still below the BDBV band —
justified by the case mix (early-detected importations, referral-hospital care, no community
transmission) rather than by missing deaths.

---

## 4. Why the countries and the metrics differ

* **DRC ≫ Uganda in both metrics** (2.86× vs 1.18× for cases; 2.13× vs 1.50× for deaths):
  Ituri positivity 51.3% vs Uganda 0.89%; 10–16% of expected contacts ever identified in DRC vs
  836/836 contacts fully followed in Uganda; 92.3% of DRC confirmed deaths occurring in the
  community with post-mortem swab refusal as the daily #1 challenge vs both Ugandan deaths
  occurring in care; and DRC surveillance blackouts from M23/ADF insecurity, closed health posts
  and response-worker strikes with no Ugandan analogue.
* **DRC: deaths better ascertained than cases** (r_D 0.470 > r_C 0.350). Deaths are visible events
  actively swabbed post-mortem; mild and moderate survivors never present (571 recoveries against
  1,405 deaths among 3,200 reported cases). Quantified by the elevated apparent CFR: 43.9% crude /
  57.8% censoring-adjusted against 31.3% in the fully-monitored HCW subgroup, 25.1–28.2% in Bunia
  and the 25–51% historical band ⇒ r_D/r_C ≈ 1.35.
* **Uganda: deaths *worse* ascertained than cases** (r_D 0.667 < r_C 0.850) — the reverse ordering,
  and for a different, mechanical reason: WHO's count contains one probable death that the
  confirmed count omits (1 of 3 deaths = 33%) but only one probable case out of 21 (4.8%), while
  Uganda's living-case ascertainment is demonstrably near-complete (0.89% positivity,
  98.3% alert verification, all 20 outcomes resolved). Small denominators make one
  reclassification worth a third of the death count.

## 5. Implied corrected totals (context only — the CSV reports rates and factors)

| Country | Metric | Reported at anchor | Implied true (median) | 90% interval |
|---|---|---|---|---|
| DRC (2026-07-25) | cases | 3,200 | ≈9,140 | 5,520 – 16,000 |
| DRC (2026-07-25) | deaths | 1,405 | ≈2,990 | 1,950 – 5,020 |
| Uganda (2026-07-21) | cases | 20 | ≈23.5 | 20.8 – 33.3 |
| Uganda (2026-07-21) | deaths | 2 | ≈3.0 | 2.2 – 5.6 |

Implied DRC true crude CFR 32.7% (eventual ≈43.0%) — inside the labelled 25–51% BDBV band.

## 6. Main uncertainties

1. **The applied benchmarks.** (a) *Historical BDBV CFR 25–51%* — Boatemaa, Osei & Forkuo,
   *BMC Infect Dis*, 9 July 2026, recorded in `data/web_research/flexible_summary.json`; the same
   record notes only 23% of the reviewed studies were BDBV-specific and that 42% had missing
   outcome data, so the band is wide and weakly determined. (b) *WHO true scale 2–4× / "more than
   double"* — STAT News/AP 22 July and Al Jazeera 25 July via
   `data/web_research/other_findings_summary.json`, which explicitly flags the multiplier as
   unresolved between the two renderings and marks the record `confidence: med`. It is WHO
   substance reaching the repo through news aggregators, not a WHO document. Both are the
   dominant sources of systematic error here.
2. **φ_r (censoring adjustment).** The 10-day death-lag and the 1.1455 harmonisation rescaling are
   coarse; φ_r anywhere in [0.50, 0.65] is defensible, which moves r_D/r_C between ~1.16 and ~1.51
   and hence DRC deaths' median reporting rate between ~0.41 and ~0.53.
3. **Backfill vs permanent loss.** The 22 July harmonisation (+369 cases, +236 deaths) proves that
   part of the gap is *late reporting*, which this nowcast is not supposed to price. Two Kisangani
   PCR-positives and Haut-Uele suspects held outside official totals pending INRB certification are
   further backfill-in-waiting. If more provincial databases are integrated, the reported counts
   rise and the true reporting rate mechanically improves; the estimate here is of the residual
   *never-captured* fraction, and the boundary between the two is not observable in this repo.
4. **HCW and Bunia as ascertainment references.** HCWs get earlier and better care and are younger,
   so part of their lower CFR is real prognosis, not completeness; Bunia's low CFR partly reflects
   access to care. Both therefore *overstate* r_D/r_C to an unknown degree — the reason the central
   value (1.35) sits below the HCW- and Bunia-implied values (1.41–1.65).
5. **Uganda's probable case/death.** The entire Uganda death estimate hinges on one WHO-classified
   probable death that Africa CDC and the MoH dashboard do not count, on a base of two. If it is
   ultimately discarded as a non-case, Uganda's death reporting rate jumps to ≈0.95; that scenario
   is the 90% upper bound.
6. **No serology anywhere in the repo.** Neither the asymptomatic/subclinical BDBV fraction nor any
   seroprevalence survey appears in these files, so "true cases" here means *true symptomatic
   infections meeting the case definition*, not true infections. A material asymptomatic fraction
   would push both countries' case reporting rates lower than stated.
7. **Unquantified local claims.** The Djugu sector chief's ">100 local deaths" (Radio Okapi, 15 July)
   and the 18 untraced ETC absconders (YouTube aggregator, 24 May) are low-confidence, single-source
   items; they informed the shape of the lower tails but not the medians.
8. **Mobility layers are structural, not observational, for ascertainment.** The IDP matrices stop at
   2025-12-22, the March Flowminder "inflow" file is byte-identical to the outflow file, and the
   short-trip matrices repeat one cohort-level profile per origin. They support the *where* of
   under-observation (outflow into Lita/Nizi/Bambu/Kilo) but cannot quantify a reporting rate.

## 7. Self-check performed

* Range: `reporting_rate` ∈ (0,1] on all 4 rows (0.200–0.960); `underreporting_rate` ∈ [0,1)
  (0.040–0.800); `underreporting_factor` ≥ 1 (1.04–5.00). ✔
* Cross-quantity coherence per (country, metric), all five quantiles:
  * DRC cases: 1−0.350=0.650, 1−0.280=0.720(hi50), 1−0.440=0.560(lo50), 1−0.200=0.800(hi90),
    1−0.580=0.420(lo90); 1/0.350=2.857→2.86, 1/0.440=2.273→2.27, 1/0.280=3.571→3.57,
    1/0.580=1.724→1.72, 1/0.200=5.00. ✔
  * DRC deaths: 1−0.470=0.530, 1−0.390=0.610, 1−0.570=0.430, 1−0.280=0.720, 1−0.720=0.280;
    1/0.470=2.128→2.13, 1/0.570=1.754→1.75, 1/0.390=2.564→2.56, 1/0.720=1.389→1.39,
    1/0.280=3.571→3.57. ✔
  * Uganda cases: 1−0.850=0.150, 1−0.770=0.230, 1−0.920=0.080, 1−0.600=0.400, 1−0.960=0.040;
    1/0.850=1.176→1.18, 1/0.920=1.087→1.09, 1/0.770=1.299→1.30, 1/0.960=1.042→1.04,
    1/0.600=1.667→1.67. ✔
  * Uganda deaths: 1−0.667=0.333, 1−0.550=0.450, 1−0.780=0.220, 1−0.360=0.640, 1−0.930=0.070;
    1/0.667=1.499→1.50, 1/0.780=1.282→1.28, 1/0.550=1.818→1.82, 1/0.930=1.075→1.08,
    1/0.360=2.778→2.78. ✔ (all within 2-dp / 3-dp rounding)
* Ordering `lo90 ≤ lo50 ≤ median ≤ hi50 ≤ hi90` holds on all 12 rows (verified row by row). ✔
* 6 rows per country (3 quantities × 2 metrics), 12 rows total; header exactly
  `forecast_date,anchor_date,country,metric,quantity,median,lo50,hi50,lo90,hi90`; rates to 3 dp,
  factors to 2 dp; no `horizon` / `days_from_anchor` columns. ✔
* Per-country and per-metric differences justified from the data (§4). ✔
* Every figure traces to a file listed in §1. ✔
