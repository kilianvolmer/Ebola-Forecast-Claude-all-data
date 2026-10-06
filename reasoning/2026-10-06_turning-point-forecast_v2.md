# Turning-point / regime-change forecast — 2026 Bundibugyo (BDBV) outbreak, DR Congo

**forecast_date:** 2026-10-06 (pipeline runtime contract)
**Information cutoff:** everything committed in this repository at 2026-10-06; no web access.
**Output:** `forecasts/turning_points/2026-10-06.csv` — **40 data rows** = 1 country (DRC) × 2 metrics × 5 events × 4 horizons
**Prior companion:** `reasoning/2026-09-29_turning-point-forecast.md` + `forecasts/turning_points/2026-09-29.csv`
(used as a **prior and as a scoring target, not a template**; 09-22 … 07-28 are the longer series).
No `prior_forecasts/` mount this run — the in-repo 2026-09-29 artefacts are the prior.
Every number below was re-derived by hand from the refreshed repository data.

**Headline of this run — the decline has ended. The curve has turned up, and it has turned up on the
laboratory data as well as on the headline count.**
Last week I wrote that the question had moved from "is the fall real" to "how fast does it flatten". It
flattened and then reversed inside seven days. On the anchor-aligned (Saturday→Friday) cadence the national
count went **375 → 453 confirmed cases (+20.8 %)** and **176 → 228 confirmed deaths (+29.5 %)**. The reversal is
not a testing artefact: across **Ituri and North Kivu, which carry 93.4 % of the week's confirmations, sample
volume *fell* 5.4 % (2 573 → 2 435) while positivity *rose* 4.12 pp (13.25 % → 17.37 %) and confirmations rose
24.0 %.** Ituri rose 22.0 % on flat throughput with positivity up 3.61 pp; North Kivu rose 28.0 % on 11.1 % *less*
testing with positivity up 4.43 pp, gained a newly affected health zone (**Alimbongo**, the national 64th) and
now has **17 of its 34 health zones affected (50.0 %)**. There was **zero retrospective backfill for a seventh
consecutive week**, so none of this is a dump.

But the rise is **not all transmission**. Decomposing the national count by confirmation route:
**community post-mortem confirmations rose 106 → 160 (+50.9 %) while living-case confirmations rose only
269 → 293 (+8.9 %)**. Sixty-nine per cent of the week-over-week increment (54 of 78) is the post-mortem
component — and that component rose in lockstep with a *measured* recovery in burial-team swabbing (North Kivu
swabbed **51 of 51** burial alerts, 100 %, on 2 October, and 43 of 45, 95.6 %, on 30 September; Ituri swabbed 55,
63 and 38 bodies on 30 September, 1 and 2 October). Last week I flagged the unswabbed-body backlog as "a
discrete upward step with no change in mortality". It arrived.

So the forecast pivots again, and for the second time in two weeks the pivot is a reversal.
**`continued_trend` is re-centred from −13 %/week to about +10 %/week**, and the forecast's centre of gravity
moves to **`plateau`**, which is the single largest change component for cases at +1 and for deaths at every
horizon. `peak_decline` now *rises* across horizons (the opposite profile to last week) because against a
curve that has just turned upward, a sustained fall is a genuine regime change whose "clear and sustained"
requirement can only be met with more weeks of data. `reacceleration` *falls* across horizons because its
threshold is now a demanding **≥ 19.7 %/week sustained**, measured against a reference that is already growing.

This file forecasts **the probability that the shape of the reported curve changes** — a regime classification
(`continued_trend` / `plateau` / `peak_decline` / `reacceleration`) at four point-in-time snapshots. It is
**not** a forecast of case or death counts, of spillover, or of under-ascertainment.

---

## 1. Sources actually read in this repository

| Source | Path | What was taken from it |
|---|---|---|
| **INSP daily national series (reference series)** | `data/processed/DRC_numerical_data_daily.csv` | cumulative confirmed cases / deaths / recoveries / isolation, rows **2026-05-14 → 2026-10-02**; the new rows 09-27 … 10-02 |
| INSP series provenance | `data/processed/DRC_numerical_data_daily_metadata.json` | GitHub series `latest_date` **2026-10-02**, `latest_value` **8 442** (cases), **4 080** (deaths), **2 213** (recoveries), **846** (isolation); `insp_fallback` for **SitRep N°141 (01-10-2026)**; the historical `insp_gap_fallbacks`, `parser_preferred_overrides` and `github_parser_conflicts` |
| Spread summaries (INSP / WHO-AFRO / Africa CDC) | `data/spread-summaries/spread_summary.json` | daily national, provincial and health-zone narrative to reporting day **2026-10-02** (SitReps N°136–N°141); DRC `status: "active"`, `last_confirmed_case_date` **2026-10-02**; the daily provincial case splits and community/intra-CTE death splits for 19 Sep – 2 Oct; provincial laboratory volumes and positivity; **Alimbongo (North Kivu) newly affected 2 October → 64 of 167 zones (38.3 %)**, North Kivu **17/34 (50.0 %)**; **WHO external situation report 19, data as of 20 September** (7 733 / 3 732; +475 cases, +222 deaths since ESR 18; Ituri −25.8 %, Bunia −29.5 %, Rwampara −45.3 %, Mongbwalu +79.5 %, North Kivu +72.7 % "continued broad-based intensification", Butembo +35.9 %, Katwa −4.3 %, Haut-Uélé −18.3 %, Dungu newly affected) |
| NPI summaries | `data/npi-summaries/npi_summary.json` | **daily national and provincial laboratory throughput and positivity 26 Sep – 2 Oct**; daily alerts reported / verified / validated 20 Sep – 2 Oct; contact follow-up 30 Sep – 2 Oct with provincial denominators; Ituri and North Kivu safe-burial alerts, burials and bodies swabbed 30 Sep – 2 Oct; bed occupancy and isolation census 1–2 Oct; **"a strike of the teams at Bunia" cutting Ituri ring opening to 53.8 % on 2 October** |
| Pharma summaries | `data/pharma-summaries/pharma_summary.json` | Ituri cumulative vaccinated **731 (29 Sep) → 817 (30 Sep)** with a **temporary ERVEBO stock-out halting Ituri vaccination on 30 September**; Tshopo **4 953 PPL/TPL (42.3 % of target) with ERVEBO stock exhausted**; Bas-Uele 1 071 (8.1 %) → 1 147 (8.7 %), compassionate vaccination starting at Aketi (1 Oct) and Viadana (2 Oct); **vaccination of frontline providers still not started in North Kivu**; daily Ituri / North Kivu admissions, exits and census 29 Sep – 2 Oct |
| Context summaries | `data/context-summaries/context_summary.json` | contact-follow-up series and provincial detail 30 Sep – 2 Oct (**81.3 % on 1 Oct, 73.1 % on 2 Oct**); Ituri burial/swab detail and the attribution of unswabbed bodies to want of inputs and teams at Mandima and to family refusals; **no household, health establishment or school supplied with an IPC/hygiene kit in Ituri on 2 October**; transport insufficiency for the IPC and burial teams of Kilo, Nia-Nia, Mandima, Damas and Fataki; **12 further Congolese health workers recorded as infected within two reporting days to 1 October**, the indicator not reported at all on 2 October; North Kivu CFR **59.1 %** (2 Oct) vs 48.3 % nationally and 46.0 % in Ituri; death-based ascertainment shares of validated suspects (24.9 % on 1 Oct) |
| Web research — effectiveness | `data/web_research/effectiveness_summary.json` | Radio Okapi (27 Sep) health-ministry "globally favourable" framing on data to 22 September; AP via ABC/NBC (28 Sep) — WHO saying the country is "running out of health workers", repeated strikes over delayed pay, **Africa CDC 50 health-worker deaths since 15 May**; Bunia vaccination 135/day against a 300/day target (situation point for 24 Sep); 114 North Kivu patients in substandard structures; Radio Okapi (28 Sep) on Dr Kingombe's death and the Tshopo response gaps; Biena (Lubero) 13 days without a case |
| Web research — acceptance | `data/web_research/acceptance_summary.json` | late-September items added 29 September: the Beni burial clash at Katula cemetery; the Mambasa/Biakato school death and its effect on attendance; three discharges at Mambowa (Biena); circulating misinformation about discharged patients |
| Web research — other findings | `data/web_research/other_findings_summary.json` | funding figures; the CDC/PEPFAR technical-support end date of 30 September 2026 affecting laboratory capacity |
| Web research — flexible | `data/web_research/flexible_summary.json` | the **operational positivity/volume framework (5-pp positivity change, 20 % testing-volume change, both requiring contextual corroboration)**; INRB genomic doubling time **11.7 days (95 % HPD 6.8–17.5)**; US CDC **R0 median 2.51 (IQR 2.27–2.82)**; Pathoplexus re-queried **29 September**: **851** BDBV-2026 sequences, only 12 September-collected; FTS DRC plan **50.6 %** funded against US$2.13 bn (re-queried 29 Sep); ACLED re-queried 29 September; the 30 July forecast-evaluation preprint (21-day horizon ceiling) |
| Mobility mirror + description | `data/raw/bdbv2026_mobility_data/manifest.json`, `data/processed/README_bdbv2026_mobility_data.md` | manifest `checked_at` **2026-07-27T00:18:32Z**, snapshot unchanged; newest layers are the April 2026 Flowminder relocations, the 24 May short-trip annex and the 18 May PoE means — **no mobility layer covers 2026-09 or 2026-10** |

**Reconciliation rule applied.** Cadences are never mixed. The designated series
`data/processed/DRC_numerical_data_daily.csv` is the reference for all counts; the narrative summaries are used
to interpret it and to supply laboratory, alert, burial and bed denominators that the CSV does not carry.
WHO's weekly "as of Sunday" series is used only against Sunday cumulatives. This week that comparison is
available and **exact**: WHO external situation report 19, with data as of 20 September, publishes
**7 733 cumulative confirmed cases and 3 732 confirmed deaths, and +475 cases and +222 deaths since ESR 18** —
identical to the INSP Sunday-aligned week I compute in §4.2 (475 and 222). The two cadences agree to the unit
at their common endpoint, which validates the Sunday weekly series used for the horizons. **No institutional
weekly source covers the anchor week** (ESR 19 stops at 20 September), so corroboration for 26 September –
2 October is INSP's own daily bulletins plus the npi/context extracts of them.

**Data-integrity notes for this run.**

1. **Cases and deaths close exactly to the unit against the INSP narrative for every day 26 September –
   2 October** (worked in §4.1). **Retrospective additions in the anchor week: 0** — a **seventh consecutive**
   zero-backfill week. The prior run's anchor (8 067 / 3 901 at 26 September) and the 19 and 20 September
   cumulatives are unchanged in the refreshed file.
2. **The two column corruptions flagged last week are repaired.** The CSV's `national_cumulative_recovered_cases`
   and `national_suspected_cases_in_isolation` columns for 2026-09-23/24/25 now carry **1 966 / 2 001 / 2 033**
   and **893 / 848 / 828**, which match the INSP narrative exactly. The blank
   `national_cumulative_confirmed_deaths` cell at 2026-09-16 is also filled (**3 605**). Both secondary
   indicators are therefore usable this run.
3. `national_cumulative_suspected_cases`, `national_cumulative_suspected_deaths` and
   `national_suspected_cases_under_investigation` remain stale (latest 2026-08-04 / 2026-07-11 / 2026-08-04 per
   the metadata) and are **not used**.
4. **The affected-health-zone count rose from 63 to 64 of 167 (38.3 %) on 2 October**, with **Alimbongo (North
   Kivu)** newly affected — the first new zone since 13 September. North Kivu is now at **17 of 34 (50.0 %)**.

**`anchor_date` = 2026-10-02** (Friday; SitRep N°141), the latest date in the reference series carrying either
cumulative value. **Anchor: 8 442 confirmed cases / 4 080 confirmed deaths**; crude cumulative CFR
4 080 / 8 442 = **48.33 %**. The anchor is **4 days stale** relative to `forecast_date`.

---

## 2. Framing

- **Country: DRC only** (`country` = `DRC`), per the launching contract. Uganda, France, Germany, Czechia, the
  United Kingdom, the UAE, Kenya, South Sudan, Rwanda, Burundi and CAR are out of scope; Ituri, North Kivu,
  Haut-Uélé, Tshopo, South Kivu, Bas-Uélé and Sud Ubangi are **provinces, not countries**, and enter only
  through the provincial decomposition in §4.
- **Reporting week-ending = Sunday**, consistent with WHO's weekly external situation reports (verified exactly
  this run, §1); INSP publishes daily (SitRep N°141 for reporting day 2 October).
- **forecast_date** 2026-10-06 is a Tuesday. **Horizons** = the first four Sundays strictly after it:
  **+1 = 2026-10-11, +2 = 2026-10-18, +3 = 2026-10-25, +4 = 2026-11-01.**
- **`days_from_anchor`** from 2026-10-02: 11 − 2 = **9**; then **16 / 23 / 30** (2 Oct → 1 Nov is 29 days left in
  October minus 2, i.e. 29, plus 1 = 30).
- The anchor is a **Friday** while the horizons are Sunday-ending. §4.2 reports the Friday-aligned
  (anchor-aligned), Sunday-aligned and Monday–Friday series; all three agree in sign at the anchor, so the
  two-day offset is immaterial and is stated rather than hidden.
- Each horizon is a **point-in-time snapshot**: the regime at `horizon_date` versus the anchor trajectory, not a
  cumulative "emerged by +k". Probabilities are therefore **not** forced monotone across +1 → +4, and in fact
  `peak_decline` rises while `reacceleration` falls.
- **Generation time for the Rt proxy: Tg = 14 days.** Justified from the repository rather than assumed: the
  INRB genomic fit in `flexible_summary.json` gives an early-phase doubling time of **11.7 days**
  ⇒ r = ln2/11.7 = 0.059243/day; the US CDC branching-process fit gives **R0 median 2.51 (IQR 2.27–2.82)**.
  Tg = 14 d reproduces exp(0.059243 × 14) = exp(0.82940) = **2.29**, and Tg = 15 d gives 2.43 — both inside
  CDC's IQR. Tg = 14 d is therefore the value most consistent with two independent in-repo parameters. Rt
  proxies below are exp(r × 14); with Tg = 15 d they would sit ~3–5 % further from 1.

---

## 3. Scoring the 2026-09-29 forecast, and what I changed

The prior run's horizons were +1 = 2026-10-04, +2 = 10-11, +3 = 10-18, +4 = 10-25. Only **+1** has effectively
arrived, and it is **5 of 7 days observed** (Mon–Fri 28 September – 2 October).

**Setting.** The prior run's anchor Sunday week (w/e 27 Sep) was *projected* at 380–416, central ~390. It
**landed at 383** (8 116 − 7 733) — inside the range, near its lower bound. The prior run's death projection for
the same week was 202–220, central ~204; it **landed at 192**, ten below the lower bound. So the prior run's
short-horizon arithmetic was good for cases and, for the third week running, slightly too high for deaths.

**Cases at +1 — the prior run was wrong.** Its +1 week (w/e 2026-10-04) projects to **~458** (worked in §4.2E).
Under the prior run's own bands (`continued_trend` ḡ ∈ (−0.21, −0.05]; `plateau` (−0.05, +0.05];
`reacceleration` > +0.05; `peak_decline` ≤ −0.21) the realised +1 log change is
ln(458 / 383) = ln(1.19582) = **+0.1788**, i.e. **`reacceleration`**, to which the prior assigned **0.28** — its
second-ranked category. Its modal call was `continued_trend` 0.31.

**Deaths at +1 — the prior run was also wrong, the same way.** Its +1 week projects to **~227** (§4.3). Under its
bands (`continued_trend` ḡ ∈ (−0.20, −0.02]; `plateau` (−0.02, +0.08]; `reacceleration` > +0.08) the realised log
change is ln(227 / 192) = **+0.1675**, i.e. **`reacceleration`**, to which the prior assigned **0.24** against a
modal `continued_trend` of 0.37.

**Why both calls failed.** The prior run re-centred the whole `continued_trend` band on −13 %/week after three
consecutive down weeks with laboratory corroboration. The corroboration was real — positivity genuinely fell
4.45 pp on 12.1 % more testing in the week to 26 September — but the fourth down week never came. The trough was
**375 cases (19–25 September) / 383 (w/e 27 September)**, and the curve turned on 30 September. Two of the exact
hazards the prior run named then fired: the **unswabbed-body backlog resolving as a discrete upward step**
(§4.3) and a **North Kivu re-acceleration** (§4.4).

**The deeper lesson, which I now price.** Hard re-centring of the reference band on three weeks of this series
has failed **twice in two weeks, in opposite directions**: the 09-22 run centred at −5.5 %/week and the week came
in at −19.7 %; the 09-29 run centred at −13 %/week and the week came in at +19.6 %. The series' week-to-week
volatility is large relative to any trend I can estimate from it.

**What I changed as a result.**

1. **Re-centred the reference regime upward**, from −0.13/week to **+0.10/week** for cases (§6). "Now" changed
   again, and the regime labels are relative to "now".
2. **Raised the dispersion rather than the drift.** Process SD from 0.149 to **0.155**/week (recomputed on 13
   complete Sunday weeks, §4.2E) and drift uncertainty from 0.075 to **0.095**/week. This is the direct
   response to two failed re-centrings: I am less willing than last week to assert *which* regime is current,
   and I express that in the spread, not in the mean. The blended drift is therefore close to flat
   (+0.011 to +0.016/week cumulative), far shallower than the observed +0.189/week.
3. **Introduced a new discriminator: the living-case / post-mortem decomposition** (§4.3). Living confirmations
   +8.9 %/week against post-mortem community confirmations +50.9 %/week. This is what stops me from reading the
   headline +20.8 % as the underlying growth rate, and it is the single most consequential new measurement in
   this file.
4. **Did not discount the rise as a testing artefact.** The in-repo operational framework's own test is
   satisfied in the "real rise" direction — two-province volume −5.4 % (well inside the 20 % band), positivity
   +4.12 pp, confirmations +24.0 %. Falling confirmations on a *larger* denominator was the clean evidence of a
   real fall last week; *rising* confirmations on a *smaller* denominator with higher yield is the clean
   evidence of a real rise this week.
5. **Reversed the `peak_decline` profile again**, from 0.17 → 0.08 falling last week to **0.22 → 0.25 rising**
   this week, and **reversed the `reacceleration` profile** from a shallow decay to a steep one (0.21 → 0.12).
   Both are threshold effects against a re-centred band and are stated plainly in §7.
6. **Made `plateau` the modal change component** (cases 0.31 at +1; deaths 0.33–0.34 at every horizon), because
   with a reference regime of only ~+10 %/week and a one-off ascertainment step inside it, "the renewed growth
   stops at roughly today's level" is the most likely single resolution.
7. **Cut the discrete-shock hazard's death component slightly** relative to last week's logic, because the
   swab-catch-up step it was insuring against has now largely fired; what remains is a reconciliation/backfill
   risk and the residual Ituri swab deficit (10–27 bodies unswabbed per day).

---

## 4. DRC — growth read with arithmetic

### 4.1 The daily series closes exactly, so there is no compilation gap and no backfill

Daily new confirmations from the CSV cumulative, reporting days 26 September – 2 October:
8 067 − 7 989 = **78**; 8 116 − 8 067 = **49**; 8 171 − 8 116 = **55**; 8 224 − 8 171 = **53**;
8 300 − 8 224 = **76**; 8 376 − 8 300 = **76**; 8 442 − 8 376 = **66**.
Sum = 78 + 49 + 55 + 53 + 76 + 76 + 66 = **453**; cumulative check 8 442 − 7 989 = **453** ✔.
The INSP narrative matches every one of those days (N°135 "78", N°136 "49", N°137 "55", N°138 "53", N°139 "76",
N°140 "76", N°141 "66"). **Retrospective component of the anchor week: exactly 0 cases (0.0 %)** — seventh
consecutive week.

Daily confirmed deaths, same seven days, from the narrative's community post-mortem + intra-CTE split:
(34+15) = **49**, (18+5) = **23**, (17+13) = **30**, (22+6) = **28**, (28+8) = **36**, (19+5) = **24**,
(22+16) = **38**. Sum **228** = 4 080 − 3 852 ✔, and each day matches the CSV cumulative difference to the unit
(3 901−3 852 = 49; 3 924−3 901 = 23; 3 954−3 924 = 30; 3 982−3 954 = 28; 4 018−3 982 = 36; 4 042−4 018 = 24;
4 080−4 042 = 38). **Community post-mortem deaths 160, intra-CTE deaths 68** over 26 September – 2 October
(160 + 68 = 228 ✔).

Provincial closure, anchor week (Ituri, North Kivu, Haut-Uélé, Bas-Uélé, Tshopo):
26 Sep 57/17/3/1/0 = 78; 27 Sep 27/18/4/0/0 = 49; 28 Sep 36/12/5/0/2 = 55; 29 Sep 32/17/4/0/0 = 53;
30 Sep 43/31/2/0/0 = 76; 1 Oct 49/23/3/0/1 = 76; 2 Oct 28/33/3/0/2 = 66.
Totals **Ituri 272, North Kivu 151, Haut-Uélé 24, Bas-Uélé 1, Tshopo 5**; 272+151+24+1+5 = **453** ✔.
**Provincial laboratory positives equal provincial confirmations exactly** on every day for which both are
published (e.g. 2 Oct: Ituri 28 = 28, North Kivu 33 = 33, Haut-Uele 3 = 3), so the two data streams are
internally consistent.

Previous 7 days (19–25 September), reconstructed the same way: 19 Sep 58 (Ituri 38, NK 14, Haut-Uélé 5,
Tshopo 1 — Ituri's 38 from "65.5 % of the day's new cases"); 20 Sep 61 (34/23/4); 21 Sep 40 (19/13/5 + Tshopo 3);
22 Sep 47 (35/11 + Sud Ubangi 1); 23 Sep 70 (31/31/6 + Bas-Uélé 1 + Tshopo 1); 24 Sep 56 (35/17/3 + Bas-Uélé 1);
25 Sep 43 (31/9/3). Totals **Ituri 223, North Kivu 118, Haut-Uélé 26, others 8 = 375** ✔, and
7 989 − 7 614 = **375** ✔. Deaths 23+33+27+20+20+34+19 = **176** = 3 852 − 3 676 ✔, of which community 106 and
intra-CTE 70.

### 4.2 Cases — the three-week decline has reversed, on every short alignment

**A. Anchor-aligned 7-day windows (Saturday→Friday, ending at the anchor).**

| 7-day window | Cumulative at end | New cases | Ratio | log ratio | Cases/day |
|---|---|---|---|---|---|
| 29 Aug – 4 Sep | 6 522 | 6 522 − 5 945 = **577** | — | — | 82.4 |
| 5–11 Sep | 7 113 | 7 113 − 6 522 = **591** | 1.0243 | +0.0240 | 84.4 |
| 12–18 Sep | 7 614 | 7 614 − 7 113 = **501** | 0.8477 | −0.1652 | 71.6 |
| 19–25 Sep | 7 989 | 7 989 − 7 614 = **375** | 0.7485 | −0.2897 | 53.6 |
| **26 Sep – 2 Oct (anchor)** | **8 442** | 8 442 − 7 989 = **453** | **1.2080** | **+0.1890** | **64.7** |

**B. Monday–Friday alignment** (removes weekend asymmetry entirely).
7–11 Sep: 71+86+99+80+91 = **427**. 14–18 Sep: 87+59+71+66+73 = **356**. 21–25 Sep: 40+47+70+56+43 = **256**.
28 Sep – 2 Oct: 55+53+76+76+66 = **326**.
Ratios 0.8337 (−16.6 %), 0.7191 (−28.1 %), then **326/256 = 1.2734 (+27.3 %)**.

**C. Derived parameters at the anchor (cases).**
- **7-day:** 453/375 = 1.20800 → r = ln(1.20800)/7 = +0.188967/7 = **+0.026995/day**;
  **Rt proxy = exp(0.026995 × 14) = exp(0.37793) = 1.46**; **doubling time = ln2/0.026995 = 25.7 days**;
  **+20.8 %/week**.
- **14-day separation:** 453/501 = 0.904192 → r = −0.100714/14 = **−0.0071939/day**; **Rt proxy = 0.90**;
  **−4.9 %/week**.
- **28-day (14-day blocks):** 19 Sep – 2 Oct = 8 442 − 7 614 = **828**; 5–18 Sep = 7 614 − 6 522 = **1 092**;
  ratio 0.758242 → r = −0.276753/14 = **−0.019768/day**; **Rt proxy = 0.76**; **−12.9 %/week**; halving 35.1 days.
- **Mon–Fri:** r = +0.241722/7 = **+0.034532/day**; **Rt proxy = 1.62**; doubling 20.1 days.
- **The alignments now disagree in sign by window length, which is the signature of a turning point**: the
  7-day and Mon–Fri reads are strongly up (+20.8 %, +27.3 %), the 14-day read is mildly down (−4.9 %/week) and
  the 28-day read is still down (−12.9 %/week), because the longer windows still contain the decline.
  **Rt proxy 0.76 (28-day) to 1.62 (Mon–Fri); 1.46 on the 7-day window.**

**D. Provincial decomposition (anchor-aligned 7-day windows, 19–25 Sep vs 26 Sep – 2 Oct).**

| Province | 19–25 Sep | 26 Sep – 2 Oct | Change | Rt proxy (Tg 14 d) | Share of anchor week |
|---|---|---|---|---|---|
| **Ituri** | **223** | **272** | **+22.0 %** | 272/223 = 1.21973 → r = +0.028376/d → **1.49** (doubling 24.4 d) | 60.0 % (was 59.5 %) |
| **North Kivu** | **118** | **151** | **+28.0 %** | 151/118 = 1.27966 → r = +0.035228/d → **1.64** (doubling 19.7 d) | 33.3 % (was 31.5 %) |
| Haut-Uélé | **26** | **24** | −7.7 % | 0.92308 → r = −0.011435/d → **0.85** | 5.3 % |
| Tshopo / Bas-Uélé / Sud-Ubangi | **8** | **6** | −25.0 % | 0.75 → **0.56** (small numbers) | 1.3 % |
| **National** | **375** | **453** | **+20.8 %** | **1.46** | 100 % |

**Both provinces that matter rose, and they rose on both alignments.** Ituri's Mon–Fri went 256-equivalent
151 → 196 (36+32+43+49+28 = 188 for 28 Sep – 2 Oct against 19+35+31+35+31 = 151 for 21–25 Sep, **+24.5 %**);
North Kivu's went 81 → 116 (12+17+31+23+33 against 13+11+31+17+9, **+43.2 %**).

**E. Sunday-aligned weekly incidence (the cadence the horizons use).** The week to 26 July is shown with WHO's
272 retrospective cases stripped, as in every prior run.

| Week ending | Cumulative | New in week | Ratio | log ratio |
|---|---|---|---|---|
| 2026-08-16 | 5 021 | **640 — peak week** | — | — |
| 2026-08-23 | 5 584 | 563 | 0.8797 | −0.1281 |
| 2026-08-30 | 6 100 | 516 | 0.9165 | −0.0872 |
| 2026-09-06 | 6 686 | 586 | 1.1357 | +0.1272 |
| 2026-09-13 | 7 258 | 572 | 0.9761 | −0.0242 |
| 2026-09-20 | 7 733 | **475** (= WHO ESR 19's 475 exactly) | 0.8304 | −0.1858 |
| **2026-09-27** | **8 116** | **383 — trough week** | **0.8063** | **−0.2153** |
| *2026-10-04 (5 of 7 days)* | *8 442 at 2 Oct* | *326 in 5 d* | *—* | *—* |

**Projection for w/e 4 October.** Mon–Fri = **326**.
*Additive method.* Recent Saturday counts 82 (5 Sep), 87 (12), 58 (19), 78 (26) → mean **76.25**; recent Sunday
counts 82 (6 Sep), 58 (13), 61 (20), 49 (27) → mean **62.5**. 326 + 76.25 + 62.5 = **464.75**.
*Proportional method.* Mon–Fri share of its week ran 422/586 = 72.01 %, 427/572 = 74.65 %, 356/475 = 74.95 %,
256/383 = 66.84 % — mean **72.11 %**. 326 / 0.7211 = **452.1**.
I take the midpoint, **~458, range 450–470**. Against 383 that is ratio 1.19582, **log +0.1788, +19.6 %**.

**Weekly log ratios, thirteen complete Sunday-aligned weeks:** +0.202, +0.067, +0.305, +0.209, −0.0488, +0.0697,
+0.1002, −0.1281, −0.0872, +0.1272, −0.0242, −0.1858, −0.2153.
Sum = 0.3909, **mean +0.03007/week**. Σy² = 0.320960; Σ(y−ȳ)² = 0.320960 − 13(0.03007)² = 0.309206;
variance = 0.309206/12 = 0.025767 → **SD = 0.1605/week**. The last six weeks alone give SD 0.125. I use
**0.155/week** — between the two, and above the recent-only estimate because the series has just produced two
consecutive log swings of magnitude ≈ 0.2 in opposite directions (−0.2153 then +0.1788).
**Trailing means:** last two complete weeks **−0.2006/week**; last two including the projection
**−0.0183/week**; last four including the projection **−0.0616/week**; last six including the projection
**−0.0477/week**. So the medium-run average is still *negative* while the most recent observation is strongly
positive — the single most important tension in this forecast.

### 4.3 Deaths — up 29.5 %, but the rise is entirely in the post-mortem component

| 7-day window (anchor-aligned) | New deaths | Ratio | log ratio | Deaths/day |
|---|---|---|---|---|
| 29 Aug – 4 Sep | 3 134 − 2 862 = **272** | — | — | 38.9 |
| 5–11 Sep | 3 437 − 3 134 = **303** | 1.1140 | +0.1080 | 43.3 |
| 12–18 Sep | 3 676 − 3 437 = **239** | 0.7888 | −0.2372 | 34.1 |
| 19–25 Sep | 3 852 − 3 676 = **176** | 0.7364 | −0.3061 | 25.1 |
| **26 Sep – 2 Oct (anchor)** | 4 080 − 3 852 = **228** | **1.2955** | **+0.2589** | **32.6** |

- **7-day:** r = +0.258858/7 = **+0.036980/day**; **Rt proxy = exp(0.51772) = 1.68**; doubling 18.7 days;
  **+29.5 %/week**.
- **14-day separation:** 228/239 = 0.953975 → r = −0.047118/14 = **−0.0033656/day**; **Rt proxy = 0.95**;
  **−2.3 %/week**.
- **28-day (14-day blocks):** 19 Sep – 2 Oct = 4 080 − 3 676 = **404**; 5–18 Sep = 3 676 − 3 134 = **542**;
  ratio 0.745387 → r = −0.293852/14 = **−0.020989/day**; **Rt proxy = 0.75**; **−13.7 %/week**; halving 33.0 days.
- **Sunday-aligned:** 367 (w/e 16 Aug, peak) → 302 → 270 → 276 → 284 → **222** (w/e 20 Sep, = WHO ESR 19's 222
  exactly) → **192** (w/e 27 Sep) → 156 in five days to 2 October.
  *Projection for w/e 4 October.* Recent Saturday deaths 41, 38, 23, 49 → mean **37.75**; recent Sunday deaths
  51, 35, 33, 23 → mean **35.5**. Additive 156 + 37.75 + 35.5 = **229.25**. Mon–Fri share ran 184/276 = 66.67 %,
  211/284 = 74.30 %, 166/222 = 74.77 %, 120/192 = 62.50 % — mean **69.56 %**; proportional 156/0.6956 =
  **224.3**. Central **~227, range 224–229**, i.e. 227/192 = 1.1823, **log +0.1675, +18.2 %**.
- Sunday-aligned death log ratios: −0.1949, −0.1120, +0.0220, +0.0286, −0.2462, −0.1452 (six complete). Mean
  **−0.1080/week**; Σ(y−ȳ)² = 0.063602 → variance 0.012720 → **empirical SD 0.113/week**. I nonetheless use
  **0.155/week** in the model — the same as cases — because this series has produced a single-week retrospective
  attachment of **174 deaths**, and because **70.2 % of this week's confirmed deaths are post-mortem-swab
  derived**, a channel whose weekly throughput has just moved by 50 %.
- **Composition — the decisive measurement.** Community post-mortem deaths **106 → 160 (+50.9 %;
  15.14 → 22.86/day)**; intra-CTE deaths **70 → 68 (−2.9 %; 10.00 → 9.71/day)**. The community share rose
  **60.2 % → 70.2 %**. The *in-facility* component — the one least dependent on swabbing effort — is **flat**,
  and it is flat on an essentially flat admitted cohort (national isolation 828 on 25 Sep → **846** on 2 Oct,
  **+2.2 %**; Ituri census 380 on 26 Sep → **378** on 2 Oct, occupancy 37.4 % → 37.2 %; North Kivu 383 on 1 Oct
  → 364 on 2 Oct at 63.0 % occupancy). **In-facility mortality per admitted patient is therefore flat: the
  entire reported death increase sits in the post-mortem channel.**
- **And that channel measurably improved in the same week.** North Kivu acted on **51 of 51 safe-burial alerts
  (100 %) and swabbed 51 bodies on 2 October**, and swabbed 43 of 45 (95.6 %) on 30 September. Ituri swabbed
  **55 bodies (30 Sep), 63 (1 Oct) and 38 (2 Oct)** — against a previous week in which safe-burial completion
  fell 82.0 % → 60.4 % and 12–25 bodies a day went unswabbed. Ituri still fails on 10–27 bodies a day for want
  of inputs and teams at Mandima and to family refusals, so the catch-up is **partial**.
- **Lag relationship.** Weekly deaths ÷ *previous* week's cases (Sunday cadence): 222/572 = **38.8 %** →
  192/475 = **40.4 %** → 227/383 = **59.3 %**. That last ratio is a clear outlier and is exactly what a
  post-mortem catch-up looks like: deaths attaching to infection cohorts one to three weeks old. Same-week
  deaths ÷ cases (anchor-aligned): 228/453 = **50.3 %**.
- **Crude cumulative CFR:** 48.36 % (26 Sep) → **48.33 %** (2 Oct) — flat. Provincial CFRs stay far apart
  (**North Kivu 59.1 %** on 2 Oct, INSP noting it is above the national average; **Ituri 46.0 %**), so the
  national CFR drifts mechanically with the provincial mix, and North Kivu's share rose from 31.5 % to 33.3 %.
- **Recoveries** 1 864 (18 Sep) → 2 033 (25 Sep) = 169 (24.1/day); 2 033 → **2 213** (2 Oct) = 180 (25.7/day),
  a modest rise.

**The living-case decomposition (new this run, and the reason I do not take +20.8 % as the growth rate).**
Community post-mortem confirmations are themselves new confirmed cases. Subtracting them:

| | 19–25 Sep | 26 Sep – 2 Oct | Change |
|---|---|---|---|
| Total confirmations | 375 | 453 | **+20.8 %** |
| of which community post-mortem | 106 (28.3 %) | 160 (35.3 %) | **+50.9 %** |
| **living-case confirmations** | **269** | **293** | **+8.9 %** |

**69 % of the week-over-week increment (54 of 78) is the post-mortem component.** The living-case component —
the part that cannot be produced by a burial-team catch-up — grew **+8.9 %/week (r = +0.012180/day, Rt proxy
1.18, doubling 56.9 days)**. That is the number I centre the reference regime on, not +20.8 %.

### 4.4 Leading indicators — the surveillance funnel widened, and the laboratory says the rise is real

| Indicator | 19–25 Sep | 26 Sep – 2 Oct | Change |
|---|---|---|---|
| **Ituri laboratory throughput** | 151, 116, 172, 190, 257, 202, 315 → 1 403/7 = **200.4**/day | 212, 137, 200, 175, 209, 291, 171 → 1 395/7 = **199.3**/day | **−0.6 % (flat)** |
| **Ituri laboratory positivity** | 223/1 403 = **15.89 %** | 272/1 395 = **19.50 %** | **+3.61 pp** |
| **North Kivu throughput** | 116, 229, 180, 130, 162, 218, 135 → 1 170/7 = **167.1**/day | 179, 109, 140, 124, 230, 142, 116 → 1 040/7 = **148.6**/day | **−11.1 %** |
| **North Kivu positivity** | 118/1 170 = **10.09 %** | 151/1 040 = **14.52 %** | **+4.43 pp** |
| **Two-province throughput** | 2 573/7 = **367.6**/day | 2 435/7 = **347.9**/day | **−5.4 %** |
| **Two-province positivity** | 341/2 573 = **13.25 %** | 423/2 435 = **17.37 %** | **+4.12 pp** |
| **Two-province confirmations** | **341** | **423** | **+24.0 %** |
| National throughput (one-day window overlap) | 2 902/7 = **414.6**/day (20–26 Sep) | 422, ≈267, 380, 328, 474, 452, 323 → ≈2 646/7 = **378.0**/day | **≈ −8.8 %** |
| National positivity | 395/2 902 = **13.61 %** (20–26 Sep) | 453/2 646 = **17.12 %** | **≈ +3.5 pp** |
| Alerts reported / day (one-day overlap) | 14 782/7 = **2 111.7** (20–26 Sep) | 2 340, 1 812, 2 621, 1 971, 2 688, 2 402, 2 493 → 16 327/7 = **2 332.4** | **+10.5 %** |
| Validated suspected cases / day | 2 455/7 = **350.7** (20–26 Sep) | 355, 283, 420, 334, 425, 514, 405 → 2 736/7 = **390.9** | **+11.4 %** |
| Confirmed ÷ validated suspected | 395/2 455 = **16.09 %** | 453/2 736 = **16.56 %** | +0.5 pp (flat) |
| National contact follow-up | 74.7 % (26 Sep) | 80.6 % (30 Sep) → **81.3 %** (1 Oct) → **73.1 %** (2 Oct) | volatile, still far below 95 % |
| Contacts under follow-up, Ituri | 12 123 (25 Sep) | 14 577 (30 Sep) → **14 591** (1 Oct) | **+20 %** |
| Contacts under follow-up, North Kivu | 15 138 (25 Sep) | 14 665 (30 Sep) → **14 480** (1 Oct) | −4 % |
| Ituri bed census / occupancy | 380 (26 Sep), 37.4 % | 392, 398, 394, **378** (2 Oct), **37.2 %** | **flat** |
| North Kivu hospitalised | — | 383 (1 Oct) → **364** (2 Oct), 63.0 % occupancy | high, flat |
| National patients in isolation | 828 (25 Sep), 773 (26 Sep) | 817, 759, 851, 842, 869, **846** (2 Oct) | **+2.2 % vs 25 Sep; the decline has stopped** |
| Ituri bodies swabbed / unswabbed | 12–25 unswabbed/day, completion 82.0 % → 60.4 % | 55 swabbed (30 Sep), 63 swabbed / 27 unswabbed (1 Oct), 38 swabbed / 10 unswabbed (2 Oct) | **catch-up, still partial** |
| North Kivu safe-burial swabbing | — | 43 of 45 alerts (95.6 %, 30 Sep); **51 of 51 (100 %), 51 bodies swabbed (2 Oct)** | **step improvement** |
| Affected health zones | 63 of 167 | **64 of 167 (38.3 %) from 2 Oct** — Alimbongo (North Kivu) | **first new zone since 13 Sep** |
| North Kivu zones affected | 16 of 34 (47.1 %, 19 Sep) | **17 of 34 (50.0 %)** | widening |

Five readings follow.

**First, the rise is not a testing artefact, and the in-repo framework says so on its own terms.** The
operational framework in `flexible_summary.json` discriminates with a **5-percentage-point positivity change**
and a **20 % testing-volume change**, both requiring contextual corroboration. Across the two provinces carrying
93.4 % of the week's confirmations, **volume fell 5.4 %** (comfortably inside the 20 % band, so no scale-up to
blame) while **positivity rose 4.12 pp** (just under the 5-pp bar, but in the unambiguous direction) and
**confirmations rose 24.0 %**. Rising confirmations on a *smaller* denominator with a *higher* yield cannot be
produced by testing more. This is the mirror image of last week's clean falling-incidence signal and it points
the other way.

**Second, part of the rise is funnel widening and a burial-swab catch-up, and that part cannot repeat.** Alerts
rose 10.5 % and validated suspects 11.4 % while the confirmed-per-validated-suspect ratio stayed flat
(16.09 % → 16.56 %), so roughly half the headline rise tracks a wider surveillance funnel at constant yield. And
**69 % of the week-over-week increment in confirmations is the post-mortem component** (§4.3), which rose in the
same week that North Kivu reached 100 % burial-alert swabbing and Ituri's daily swab counts recovered. Both of
these are level shifts, not growth rates. This is why the blended drift (§6.1) is centred near +1 %/week rather
than anywhere near the observed +19 %.

**Third, North Kivu is now the engine and it is structurally worse than Ituri.** WHO ESR 19 (data to
20 September) describes "continued broad-based intensification" with confirmed cases **+72.7 % (341 → 589)**
between 21-day windows, Butembo +35.9 % and Katwa −4.3 %. This week the province rose **28.0 % on 11.1 % less
testing**, gained **Alimbongo** (the first new health zone nationally since 13 September), reached **17 of 34
zones (50.0 %)**, held **364–383 hospitalised patients at 63 % occupancy** with 114 in substandard structures as
of 24 September, carries a **59.1 % case fatality**, ran contact follow-up at **78.5 %** on 1 October, and has
**still not started frontline-provider vaccination** against 36 070 identified providers. Ituri is two-speed —
WHO ESR 19 gives Bunia −29.5 % and Rwampara −45.3 % against **Mongbwalu +79.5 %**, and INSP flagged Mandima
9 → 25 (+177.8 %) on 26 September — but it still rose 22.0 % this week on flat throughput.

**Fourth, response capacity deteriorated inside the anchor week in named, dated ways.** INSP attributes Ituri's
ring opening falling to **53.8 % (21 of 39)** on 2 October to a lack of teams at Komanda, Mangala and Mandima
**and to "a strike of the teams at Bunia"** — industrial action has reached the provincial capital. **No
household, health establishment or school in Ituri received an IPC or hygiene kit at all on 2 October.**
Transport is insufficient for the IPC and burial teams of Kilo, Nia-Nia, Mandima, Damas and Fataki. Contact
follow-up fell from 81.3 % to **73.1 %** in one day on a rising denominator (31 092 → 32 654 contacts). AP via
ABC/NBC (28 September) reports WHO saying the country is "running out of health workers", with repeated strikes
over delayed pay and **50 health-worker deaths since 15 May** per Africa CDC; the context summary records **12
further Congolese health workers infected within two reporting days to 1 October**, and the indicator was not
reported at all on 2 October.

**Fifth, no intervention can plausibly bend the curve inside the forecast window, and one supply event cuts the
other way.** Ituri's cumulative vaccinated reached only **817 by 30 September**, and a **temporary ERVEBO
stock-out halted Ituri vaccination on 30 September**; **Tshopo's ERVEBO stock is exhausted** at 4 953 PPL/TPL
(42.3 % of target); Bas-Uele stands at 1 147 (8.7 %) with compassionate vaccination only just starting at Aketi
(1 Oct) and Viadana (2 Oct); **North Kivu has not started**. Efficacy against Bundibugyo is explicitly unproven.
Separately, CDC technical support to PEPFAR programmes — described in the repository as having been important
for outbreak detection laboratory capacity — was **due to end on 30 September 2026**, inside the anchor week;
no quantification of the resulting gap is available, so I carry it as an uncertainty, not as a driver. **I credit
no pharmaceutical or non-pharmaceutical intervention with a measurable incidence effect inside +1 … +4.**

---

## 5. Confounders that can mimic (or mask) the turn

1. **The post-mortem swab catch-up is the dominant confounder this week** (§4.3): +50.9 % community post-mortem
   confirmations against +8.9 % living-case confirmations, coinciding with North Kivu reaching 100 % burial-alert
   swabbing and Ituri's swab counts recovering. It raises *both* series with no change in transmission, and it
   is a one-off level shift. Priced by centring the drift's growth scenario on ~+11 %/week rather than +20.8 %.
2. **Funnel widening.** Alerts +10.5 %, validated suspects +11.4 %, confirmed-per-validated flat. Roughly half
   the headline rise is a wider funnel at constant yield.
3. **But not a testing artefact.** Two-province volume −5.4 % with positivity +4.12 pp and confirmations +24.0 %.
   The rise survives the in-repo discriminator.
4. **Backfill: none in the anchor week** — seventh consecutive zero-backfill week, with every day closing to the
   unit against the narrative. The series nonetheless has two case-dump precedents (22 July, +369 in a day;
   272 of 839 retrospective in the week to 26 July) and one death reconciliation (**174 deaths** attached
   retrospectively in a single July week). A dump remains live as a discrete upward hazard.
5. **Named response disruption, now in Bunia.** The 2 October "strike of the teams at Bunia" cutting ring
   opening to 53.8 %; zero IPC/hygiene kits in Ituri that day; team and transport shortages at Komanda, Mangala,
   Mandima, Kilo, Nia-Nia, Damas and Fataki. Settlement of arrears is a **reporting** event first and an
   epidemiological one second, so it is an upward hazard for the reported series either way.
6. **Contact tracing is not in a configuration that terminates an epidemic.** 73.1 % on 2 October against a 95 %
   threshold, North Kivu weakest, on a rising denominator. It degrades control and detection simultaneously.
7. **Mean reversion is the empirical norm here, in both directions.** Sunday-aligned weekly counts:
   640, 563, 516, **586**, 572, 475, 383, ~458. The series has produced a +13.6 % week after a two-week fall
   (September) and now a +19.6 % week after a two-week fall. Equally, every large up-week in this series has so
   far been followed by a smaller one. The most recent observation is the least reliable guide.
8. **Authoritative sources lag and conflict.** The newest institutional weekly (WHO ESR 19) has a data date of
   **20 September** and matches the INSP series exactly, but describes a *national* picture dominated by Ituri's
   −25.8 %. The health ministry (Radio Okapi, 27 September, data to 22 September) called the national evolution
   "globally favourable — falling cases, deaths, positivity and reproduction number". Both predate the turn.
   **No in-repo institutional source has assessed anything after 20 September**; everything after is INSP's daily
   bulletins.
9. **Amplification settings remain live.** Mandima/Mambasa (the Lalia/Biakato school death, pupils withdrawn);
   Mongbwalu +79.5 % per WHO; Tshopo's health-worker cluster and Dr Kingombe's death on 24 September; Bas-Uele
   still without a standards-compliant treatment centre or ambulance, holding 16 suspected patients in
   non-compliant isolation; Sud-Ubangi and Dungu (bordering South Sudan).
10. **Right-truncation and weekday effects.** The anchor is a **Friday**; the Sunday that closes the horizon
    cadence (4 October) is not in the repository, and w/e 4 October is projected from 5 of 7 days by two methods
    bracketing **452–465** for cases and **224–229** for deaths. All three alignments are reported.
11. **Ascertainment remains biased downward by an unknown, variable amount.** The IHR Emergency Committee has
    put true size at 3–4× reported; 70.2 % of this week's confirmed deaths are post-mortem-swab-derived, and
    Ituri still fails to swab 10–27 bodies a day.
12. **No mobility layer covers the forecast window.** Manifest `checked_at` **2026-07-27**; newest layers April
    2026 relocations, 24 May short-trip annex, 18 May PoE means. Nothing corroborates the provincial pattern
    behaviourally. (Points of entry do show 268 489–275 103 travellers recorded daily across Ituri, North Kivu
    and Tshopo, but these are screening denominators, not a mobility series.)
13. **Genomic surveillance is stale.** Pathoplexus (re-queried 29 September) holds 851 BDBV-2026 sequences, of
    which only **12** are September-collected; the four additions since 15 September are August specimens. No
    independent check on transmission intensity is available for the anchor week.
14. **A laboratory-capacity input may have changed inside the anchor week.** CDC technical support to PEPFAR
    programmes was due to end **30 September 2026**, with the repository noting it had been important for
    outbreak-detection laboratory capacity. No quantification exists, so it enters only as an uncertainty — but
    it is one mechanism by which North Kivu's 11.1 % throughput fall could be supply-side rather than demand-side.

---

## 6. Regime definitions used, and the balance of forces

**Reference regime as of 2026-10-02: a reversal from decline to renewed growth, one week old, of which roughly
two-fifths is a one-off ascertainment step** — **453 confirmed cases and 228 confirmed deaths in the 7 days to
2 October**; cases **+20.8 % week-over-week (Rt proxy 1.46)** but **−4.9 %/week over 14 days (Rt 0.90)** and
**−12.9 %/week over 28 days (Rt 0.76)**; deaths **+29.5 % week-over-week (Rt 1.68)**, **−2.3 %/week over 14 days**
and **−13.7 %/week over 28 days**; **living-case confirmations +8.9 %/week (Rt proxy 1.18)**; **Ituri +22.0 %
(Rt 1.49) on flat throughput with positivity up 3.61 pp, North Kivu +28.0 % (Rt 1.64) on 11.1 % less testing with
positivity up 4.43 pp.**

**I take the current (reference) rate of the reported case curve to be ≈ +10 %/week** — above the living-case
rate (+8.9 %) because deaths lag and the death channel is now feeding the case count, and far below the headline
(+20.8 %) because 69 % of the increment is a non-repeatable post-mortem catch-up.

Labels (ḡ = *average* weekly log change of weekly incidence from the anchor Sunday week, w/e 2026-10-04
≈ 458 cases and ≈ 227 deaths, to the horizon week):

**Cases** — band centred on ḡ₀ = +0.10/week, `continued_trend` width 0.16 ≈ 1.03 SD of the weekly noise
(SD 0.155), the same band-to-noise ratio the previous runs used:
- `continued_trend` — the one-week-old renewed-growth regime persists: **ḡ ∈ (+0.02, +0.18]**, i.e. between
  +2.0 % and +19.7 % per week. This brackets both the living-case rate (+0.085) and the headline anchor-week rate
  (+0.189 at its very top), which is deliberate: a simple continuation of what was just observed must not be
  classified as a change.
- `plateau` — the renewed growth **stops**; incidence levels off at approximately today's level:
  **ḡ ∈ (−0.06, +0.02]**. Also absorbs rise-then-fall-back and fall-then-rebound paths that net to approximately
  no change.
- `peak_decline` — the anchor week is a **peak**, followed by a **clear and sustained** decline:
  **ḡ ≤ −0.06** (≥ 5.8 %/week, halving ≤ 11.9 weeks), with a "clear peak and sustained" shape discount (§6.1a).
- `reacceleration` — a substantial upward break on top of an already-rising curve: **ḡ > +0.18** (≥ +19.7 %/week
  sustained, doubling ≤ 3.9 weeks), or a discrete step (a North Kivu zone-level expansion; a Mandima/Mongbwalu
  focus expansion; a harmonisation or compilation dump; a further swab/arrears catch-up; a Tshopo / Bas-Uélé /
  Sud-Ubangi / Dungu chain).

**Note on convention, and on how it changed.** Last week the reference regime was a decline, so `peak_decline`
meant "the decline deepens" and `plateau` meant "the decline flattens". **This week the reference regime is
growth**, so the ordering flips: `peak_decline` (lowest) < `plateau` (≈ 0) < `continued_trend` (current growth)
< `reacceleration` (highest). Readers comparing week to week must compare the **bands**, not only the
probabilities: a `peak_decline` of 0.22 this week against 0.17 last week is a change of threshold *and* of
meaning, not a continuous quantity.

**A note on the shape discount, and why it is asymmetric.** `peak_decline` is the only one of the four regimes
whose definition contains an explicit **shape** requirement ("a clear peak followed by sustained decline").
At +1 only one week separates the anchor from the horizon, so "sustained" cannot be established at all, and a
large share of the Gaussian mass below the threshold is single-week noise in a series with SD 0.155. I therefore
discount `peak_decline` by **0.65 / 0.78 / 0.86 / 0.90** at +1 … +4 and return the residue to **`plateau`** (not
to `continued_trend`, because an endpoint dip that is not a clear sustained turn reads as "levelled off" against
a rising reference). `reacceleration` carries no such discount: its definition requires only "a substantial
upward change", and the task instructs that reporting artefacts which change the regime of the reported series
are to be priced, not discounted.

**Deaths** — the same structure with **wider** bands (`continued_trend` width 0.18) because the death series is
noisier and more ascertainment-driven — 70.2 % post-mortem-swab-derived this week — so a larger move is required
before it counts as a regime change rather than measurement noise: `continued_trend` ḡ ∈ (+0.02, +0.20];
`plateau` (−0.08, +0.02]; `reacceleration` > +0.20; `peak_decline` ≤ −0.08.

**Balance of forces.**

*For `reacceleration` and for the rise being real at all* — **positivity rose 4.12 pp across the two provinces
carrying 93.4 % of cases while throughput fell 5.4 %**, which no testing story explains; both provinces rose on
both the 7-day and the Mon–Fri alignments; the alert funnel widened 10.5 % with a flat confirmation yield;
national isolation load stopped falling (773 → 846); **Alimbongo is the first new health zone since
13 September** and North Kivu is now at 50 % of its zones; WHO ESR 19 already described North Kivu as showing
"continued broad-based intensification" (+72.7 %) and Mongbwalu +79.5 %; the Bunia team strike cut Ituri ring
opening to 53.8 %; contact follow-up is 73.1 %; frontline vaccination has not started in North Kivu and was
stock-out-halted in Ituri on 30 September.

*For `continued_trend`* — the 7-day, Mon–Fri and Sunday-projected reads all sit inside or at the top of the band,
as does the living-case rate (+8.9 %); the band is 1.03 SD wide, so a single week's realisation has a good chance
of landing inside it; averaging over more weeks damps single-week noise, which is why `continued_trend` rises
across horizons.

*For `plateau`* — this is the largest change component at +1 for cases and at every horizon for deaths, and it is
carried by arithmetic rather than by doubt: **69 % of the week's increment is a one-off post-mortem catch-up**
(North Kivu went to 100 % burial-alert swabbing — there is no further headroom), **half the remainder tracks an
11 % wider alert funnel at constant yield**, intra-CTE deaths are flat on a flat census, Ituri's bed occupancy is
flat at 37 %, and the 14- and 28-day windows are still *negative* (−4.9 % and −12.9 %/week). A curve whose
underlying living-case growth is +8.9 %/week and whose headline has just been inflated by a non-repeatable step
is the textbook setup for levelling off.

*For `peak_decline`* — the medium-run average is still negative (last four Sunday weeks including the projection,
**−0.0616/week**); WHO ESR 19 records Ituri −25.8 %, Bunia −29.5 %, Rwampara −45.3 % and Haut-Uélé −18.3 % over
21-day windows; Ituri's two largest zones are both falling; the epidemic is 4.7 months old at the anchor and
5.7 at +4; capacity and financing improved materially in September (two new Butembo/Katwa centres, the 180-day
multisectoral plan, US$267 m + US$175 m + Canada $36 m); and this series mean-reverts, so a +19.6 % week is as
likely to be followed by a fall as the −21.5 % week before it was to be followed by a rise.

### 6.1 Quantitative model (cases)

Model the cumulative log change of weekly incidence from the anchor Sunday week (w/e 4 Oct, ~458) to the
horizon week, G_k ~ N(m_k, s_k²).

**Drift — a weighted blend of three scenarios:**
- **(A) the renewed growth is real and continues at ~+11 %/week** (between the living-case +8.9 % and the
  headline +20.8 %): G = +0.11, +0.22, +0.33, +0.44. Weight **0.34**. *Rests on:* positivity up 4.12 pp on 5.4 %
  less testing, both provinces up on both alignments, Alimbongo and North Kivu at 50 % of zones, WHO ESR 19's
  "broad-based intensification", the Bunia strike, contact follow-up at 73.1 %, no vaccination in North Kivu.
- **(B) the rise levels off** — the post-mortem catch-up is spent, the funnel stops widening, and the curve runs
  flat at ~450–470/week: G = 0, 0, 0, 0. Weight **0.38**. *Rests on:* 69 % of the increment being a one-off step,
  North Kivu already at 100 % burial-alert swabbing, flat intra-CTE deaths on a flat census, flat Ituri bed
  occupancy, the +0.5 pp (flat) confirmed-per-validated ratio.
- **(C) the September decline resumes** once the catch-up clears: G = −0.08, −0.17, −0.26, −0.35
  (≈ −9 %/week after an initial step down). Weight **0.28**. *Rests on:* the 28-day rate of −12.9 %/week, WHO
  ESR 19's Ituri −25.8 % / Bunia −29.5 % / Rwampara −45.3 % / Haut-Uélé −18.3 %, the four-week trailing mean of
  −0.0616/week, the series' demonstrated mean reversion, and the epidemic's age.

m₁ = 0.34(+0.11) + 0.38(0) + 0.28(−0.08) = 0.0374 − 0.0224 = **+0.0150**
m₂ = 0.34(+0.22) + 0.38(0) + 0.28(−0.17) = 0.0748 − 0.0476 = **+0.0272**
m₃ = 0.34(+0.33) + 0.38(0) + 0.28(−0.26) = 0.1122 − 0.0728 = **+0.0394**
m₄ = 0.34(+0.44) + 0.38(0) + 0.28(−0.35) = 0.1496 − 0.0980 = **+0.0516**

**Dispersion:** process variance 0.155² = 0.024025 per week compounding, plus drift uncertainty **0.095/week**
(raised from 0.075 last week because two successive hard re-centrings have failed, §3).
s_k = √(0.024025k + (0.095k)²):
s₁ = √(0.024025 + 0.009025) = √0.033050 = **0.18180**; s₂ = √(0.048050 + 0.036100) = √0.084150 = **0.29009**;
s₃ = √(0.072075 + 0.081225) = √0.153300 = **0.39153**; s₄ = √(0.096100 + 0.144400) = √0.240500 = **0.49041**.

**Thresholds:** `reacceleration` G > +0.18k (+0.18, +0.36, +0.54, +0.72); `continued_trend` lower bound
G > +0.02k (+0.02, +0.04, +0.06, +0.08); `peak_decline` G ≤ −0.06k (−0.06, −0.12, −0.18, −0.24).

| +k | m | s | z_reacc | P(reacc) | P(G ≤ +0.02k) | P(plateau) | z_peak | P(peak, raw) | P(cont) |
|---|---|---|---|---|---|---|---|---|---|
| +1 | +0.0150 | 0.18180 | 0.9076 | 1−Φ = **0.1821** | Φ(0.0275) = 0.5110 | 0.5110 − 0.3400 = **0.1710** | −0.4125 | Φ = **0.3400** | 0.8180 − 0.5110 = **0.3070** |
| +2 | +0.0272 | 0.29009 | 1.1472 | **0.1257** | Φ(0.0441) = 0.5176 | 0.5176 − 0.3059 = **0.2117** | −0.5074 | **0.3059** | **0.3568** |
| +3 | +0.0394 | 0.39153 | 1.2785 | **0.1005** | Φ(0.0526) = 0.5210 | 0.5210 − 0.2876 = **0.2334** | −0.5604 | **0.2876** | **0.3785** |
| +4 | +0.0516 | 0.49041 | 1.3629 | **0.0865** | Φ(0.0579) = 0.5231 | 0.5231 − 0.2761 = **0.2470** | −0.5946 | **0.2761** | **0.3904** |

Two adjustments, both documented:

**(a) "Clear peak and sustained" shape discount** on `peak_decline`, **0.65 / 0.78 / 0.86 / 0.90**, residue to
**`plateau`** (rationale in §6; the discount is steep at +1 because a one-week endpoint dip cannot establish a
sustained turn in a series with weekly SD 0.155, and relaxes as more weeks accumulate):
peak → **0.2210 / 0.2386 / 0.2473 / 0.2485**; plateau → 0.2900 / 0.2790 / 0.2737 / 0.2747.

**(b) Discrete upward-shock hazard**, taken from `continued_trend`, split ⅔ to `reacceleration` and ⅓ to
`plateau`. Components (each traced to §4.4/§5): North Kivu zone-level expansion beyond Alimbongo
**0.03 / 0.03 / 0.03 / 0.02**; Mandima–Mongbwalu–Mambasa focus expansion **0.02** flat; response-disruption
or arrears-settlement reporting catch-up (Bunia strike, zero IPC kits, Ituri's residual 10–27 unswabbed
bodies/day) **0.02 / 0.03 / 0.02 / 0.02**; harmonisation or compilation dump **0.02** flat; Tshopo / Bas-Uélé /
Sud-Ubangi / Dungu chain **0.01 / 0.02 / 0.02 / 0.02**. Gross **0.10 / 0.12 / 0.11 / 0.10**, **halved to
0.05 / 0.06 / 0.055 / 0.05** to avoid double-counting against an already-fat Gaussian upper tail.

| +k | continued_trend | plateau | peak_decline | reacceleration | sum |
|---|---|---|---|---|---|
| +1 | 0.3070 − 0.050 = **0.2570** | 0.2900 + 0.0167 = **0.3066** | **0.2210** | 0.1821 + 0.0333 = **0.2154** | 1.0000 |
| +2 | 0.3568 − 0.060 = **0.2968** | 0.2790 + 0.0200 = **0.2990** | **0.2386** | 0.1257 + 0.0400 = **0.1657** | 1.0000 |
| +3 | 0.3785 − 0.055 = **0.3235** | 0.2737 + 0.0183 = **0.2920** | **0.2473** | 0.1005 + 0.0367 = **0.1372** | 1.0000 |
| +4 | 0.3904 − 0.050 = **0.3404** | 0.2747 + 0.0167 = **0.2914** | **0.2485** | 0.0865 + 0.0333 = **0.1198** | 1.0000 |

Rounded to two decimals by the largest-remainder rule (so each horizon sums to exactly 1.00):
**DRC cases: 0.26 / 0.31 / 0.22 / 0.21 · 0.30 / 0.30 / 0.24 / 0.16 · 0.32 / 0.29 / 0.25 / 0.14 ·
0.34 / 0.29 / 0.25 / 0.12** (continued_trend / plateau / peak_decline / reacceleration).
`any_substantial_change` = **0.74 / 0.70 / 0.68 / 0.66**.

### 6.2 Quantitative model (deaths)

Same structure. **Drift:** the death curve is tied to the case curve, because (i) deaths lag cases by one to two
weeks so the case rebound will feed the death series inside the window (upward), while (ii) the post-mortem
catch-up that produced +29.5 % this week is spent at the North Kivu margin (downward), and these roughly cancel:
m_deaths = 0.90 × m_cases at +1 and 0.95 × m_cases thereafter →
**m = +0.0135, +0.0258, +0.0374, +0.0490**.
**Dispersion:** process SD **0.155/week** (recent empirical 0.113, held far higher for death-reconciliation risk —
174 deaths were once attached retrospectively in a single July week — and because 70.2 % of confirmed deaths are
post-mortem-derived on a channel whose throughput just moved 50 %), drift uncertainty 0.095/week → the same
s_k = **0.18180, 0.29009, 0.39153, 0.49041**.
**Thresholds:** `reacceleration` G > +0.20k; `continued_trend` lower G > +0.02k; `peak_decline` G ≤ −0.08k.

| +k | m | s | z_reacc | P(reacc) | P(G ≤ +0.02k) | P(plateau) | z_peak | P(peak, raw) | P(cont) |
|---|---|---|---|---|---|---|---|---|---|
| +1 | +0.0135 | 0.18180 | 1.0259 | **0.1525** | Φ(0.0358) = 0.5143 | 0.5143 − 0.3035 = **0.2107** | −0.5143 | **0.3035** | **0.3333** |
| +2 | +0.0258 | 0.29009 | 1.2898 | **0.0986** | Φ(0.0488) = 0.5195 | 0.5195 − 0.2609 = **0.2586** | −0.6406 | **0.2609** | **0.3820** |
| +3 | +0.0374 | 0.39153 | 1.4369 | **0.0754** | Φ(0.0576) = 0.5230 | 0.5230 − 0.2393 = **0.2837** | −0.7086 | **0.2393** | **0.4016** |
| +4 | +0.0490 | 0.49041 | 1.5313 | **0.0629** | Φ(0.0632) = 0.5252 | 0.5252 − 0.2259 = **0.2993** | −0.7525 | **0.2259** | **0.4120** |

Adjustments:
**(a)** the same shape discount 0.65 / 0.78 / 0.86 / 0.90, residue to `plateau` → peak
**0.1973 / 0.2035 / 0.2058 / 0.2033**; plateau 0.3170 / 0.3160 / 0.3172 / 0.3219.
**(b)** a discrete upward-shock hazard of **0.050 / 0.060 / 0.050 / 0.045**, split ⅔ / ⅓, covering: a death
reconciliation or backfill (the 174-death precedent); the **residual** unswabbed-body deficit in Ituri (10–27
bodies/day on 1–2 October, attributed to want of inputs and teams at Mandima and to family refusals) and the
ring-opening collapse to 53.8 % under the Bunia strike; North Kivu's **59.1 %** case fatality on a footprint that
has just widened to 17 of 34 zones; and the one-to-two-week lag by which the case rebound reaches the death
series.
**(c)** `peak_decline` and `reacceleration` are **capped at their case counterparts** at every horizon — the death
series is the more ascertainment-dependent of the two and should not carry more confidence in a decisive
sustained decline, or in a decisive break upward, than the case series does. **Neither cap binds this run**
(deaths peak 0.197–0.206 vs cases 0.221–0.249; deaths reacc 0.093–0.186 vs cases 0.120–0.215). `plateau` is
deliberately *not* capped: it is larger than the case `plateau` because the death bands are wider, which is the
intended consequence of the noisier series, not an inconsistency.

| +k | continued_trend | plateau | peak_decline | reacceleration | sum |
|---|---|---|---|---|---|
| +1 | 0.3333 − 0.050 = **0.2833** | 0.3170 + 0.0167 = **0.3336** | **0.1973** | 0.1525 + 0.0333 = **0.1858** | 1.0000 |
| +2 | 0.3820 − 0.060 = **0.3220** | 0.3160 + 0.0200 = **0.3360** | **0.2035** | 0.0986 + 0.0400 = **0.1386** | 1.0000 |
| +3 | 0.4016 − 0.050 = **0.3516** | 0.3172 + 0.0167 = **0.3339** | **0.2058** | 0.0754 + 0.0333 = **0.1087** | 1.0000 |
| +4 | 0.4120 − 0.045 = **0.3670** | 0.3219 + 0.0150 = **0.3369** | **0.2033** | 0.0629 + 0.0300 = **0.0929** | 1.0000 |

Rounded (largest remainder):
**DRC deaths: 0.28 / 0.33 / 0.20 / 0.19 · 0.32 / 0.34 / 0.20 / 0.14 · 0.35 / 0.33 / 0.21 / 0.11 ·
0.37 / 0.34 / 0.20 / 0.09**. `any_substantial_change` = **0.72 / 0.68 / 0.65 / 0.63**.

---

## 7. Probabilities and the reasoning per cell

**DRC, cases** — `continued_trend` **0.26 → 0.30 → 0.32 → 0.34**; aggregate change **0.74 → 0.70 → 0.68 → 0.66**.
The aggregate is higher than last week's 0.69 → 0.59 for one reason: the reference regime is **one week old**,
so the probability that the regime at the horizon differs substantially from the regime now is genuinely larger
than it was after three consistent weeks.
`plateau` **0.31 → 0.30 → 0.29 → 0.29** is the modal single outcome at +1 and the largest change component at
every horizon. It is carried by arithmetic: **69 % of the week-over-week increment is a one-off post-mortem
catch-up** that has no headroom left in North Kivu (100 % of burial alerts swabbed on 2 October); roughly half
the remainder tracks an 11 % wider alert funnel at a flat confirmation yield; intra-CTE deaths are flat on a flat
admitted cohort; Ituri's bed occupancy is flat at 37 %; and the 14- and 28-day windows are still negative.
`peak_decline` **0.22 → 0.24 → 0.25 → 0.25** *rises* — the reverse of last week, and a threshold effect stated
plainly: against a reference that is now *rising*, any sustained fall of ≥ 5.8 %/week is a genuine peak-and-turn,
and the "clear and sustained" discount that suppresses it at +1 (0.65) relaxes to 0.90 by +4 as four weeks of
data become capable of establishing the shape. It is supported by WHO ESR 19's Ituri −25.8 %, Bunia −29.5 %,
Rwampara −45.3 % and Haut-Uélé −18.3 %, by the −0.0616/week four-week trailing mean, and by this series'
demonstrated mean reversion.
`reacceleration` **0.21 → 0.16 → 0.14 → 0.12** *falls* steeply. It is the second-largest change component at +1 —
carried by North Kivu (+28.0 % on 11.1 % less testing, Alimbongo, 17 of 34 zones, 59.1 % CFR, no vaccination),
by Ituri's Mandima/Mongbwalu foci, by the Bunia team strike and the 53.8 % ring opening, and by the
compilation-dump precedent — but it decays because a **four-week average of ≥ 19.7 %/week** on top of an
already-rising curve (458 → ~940 by 1 November) requires a sustained acceleration, not a one-week catch-up.
`continued_trend` rises across horizons because averaging over more weeks damps single-week noise.

**DRC, deaths** — `continued_trend` **0.28 → 0.32 → 0.35 → 0.37**; aggregate change **0.72 → 0.68 → 0.65 →
0.63**, below the case figures at every horizon (0.72 ≤ 0.74; 0.68 ≤ 0.70; 0.65 ≤ 0.68; 0.63 ≤ 0.66), with
`peak_decline` and `reacceleration` each also below their case counterparts.
`plateau` **0.33 → 0.34 → 0.33 → 0.34** is the modal single outcome at every horizon — the direct consequence of
the composition read: **the entire reported death increase sits in the post-mortem channel while intra-CTE
deaths are flat on a flat census**, so once the swab catch-up is spent the reported death curve has little
momentum of its own. It exceeds the case `plateau` because the death bands are wider (width 0.18 vs 0.16), which
is the intended consequence of a series that is 70.2 % post-mortem-derived.
`reacceleration` **0.19 → 0.14 → 0.11 → 0.09** is cut hard from last week's 0.24 → 0.12 profile at the long end,
because the ascertainment step it was insuring against has now largely fired. What keeps it at 0.19 at +1 is the
residual Ituri swab deficit (10–27 bodies/day), the ring-opening collapse under the Bunia strike, North Kivu's
59.1 % case fatality on a widening footprint, the 174-death reconciliation precedent, and the one-to-two-week
lag by which the case rebound reaches the death series.
`peak_decline` **0.20 → 0.20 → 0.21 → 0.20** is deliberately non-monotone and flat: the relaxing shape discount
pushes it up while the widening Gaussian pushes the raw probability down, and the two nearly cancel.

Nothing is set at 0.00 or 1.00.

---

## 8. Leading indicators to watch before the next run

1. **The week to 4 October on the Sunday cadence, read first.** 640 → 563 → 516 → 586 → 572 → 475 → 383 →
   projected **~458 (range 450–470)**. A completed value **below 430** means the 5-day projection overstated and
   the turn is weaker than this file assumes; **above 480** means it understated. Then for w/e 11 October:
   ≥ ~545 would establish `reacceleration`; ~465–545 `continued_trend`; ~430–465 `plateau`; ≤ ~430 would start
   to make `peak_decline` live.
2. **The living-case / post-mortem split — the discriminator this file turns on.** Living confirmations
   269 → **293** (+8.9 %); community post-mortem confirmations 106 → **160** (+50.9 %). If the post-mortem count
   holds near 160/week while living confirmations keep rising, the growth is real; if post-mortem falls back
   toward 110–120 and living confirmations flatten, this was a catch-up and `plateau` was right.
3. **North Kivu — now the engine.** 118 → **151** cases/week (+28.0 %, Rt proxy 1.64, doubling 19.7 days);
   positivity 10.09 % → **14.52 %** on **11.1 % less** testing; **Alimbongo** newly affected, **17 of 34 zones**;
   59.1 % CFR; 364–383 hospitalised at 63 % occupancy; contact follow-up 78.5 %; **PPL vaccination not started**.
   Watch Beni, Butembo, Katwa, Mabalako, Oicha, Kalunguta, Lubero, Musienene and Alimbongo, and whether the
   throughput fall is supply-side (the 30 September PEPFAR technical-support end date) or demand-side.
4. **National and two-province positivity on falling volume.** Two-province 13.25 % → **17.37 %** on 367.6 →
   347.9 samples/day. A further rise above ~20 % on stable volume would confirm re-acceleration; a fall back
   below ~13 % would say the step was an ascertainment artefact.
5. **Burial-alert swabbing, which has no headroom left in North Kivu.** NK 51 of 51 alerts swabbed (100 %) on
   2 October; Ituri 38 of 69 alerts with 10 unswabbed on 2 October and 27 unswabbed on 1 October. If Ituri
   closes its residual deficit, expect another one-off upward step in both series.
6. **The arrears/strike file, read as a reporting event first.** The 2 October **"strike of the teams at Bunia"**
   cutting Ituri ring opening to 53.8 %; zero IPC/hygiene kits in Ituri that day; team shortages at Komanda,
   Mangala and Mandima; transport shortages at Kilo, Nia-Nia, Mandima, Damas and Fataki. Settlement should be
   expected to *raise* counts before it lowers them.
7. **Contact follow-up and its denominator.** 81.3 % (1 Oct, 25 277/31 092) → **73.1 %** (2 Oct, 23 876/32 654)
   against a 95 % threshold. A rising denominator with a falling rate is the configuration that produces a long
   multi-focal tail.
8. **Bed census and isolation load — the least reporting-dependent indicators available.** National isolation
   828 (25 Sep) → **846** (2 Oct); Ituri 380 → **378** at 37.2 %; North Kivu 364–383 at 63.0 %. If the national
   census climbs through ~900 the rise is real; if it falls back below ~780 the headline overstated it.
9. **Any retrospective reconciliation.** Seven consecutive zero-backfill weeks. Read the next WHO external
   situation report (ESR 20, data as of 27 September, is not yet in the repository) and Africa CDC's briefs for a
   "retrospective data reconciliation" figure **before** computing any week-over-week ratio.
10. **New geography.** 64 of 167 zones from 2 October (Alimbongo the first addition since 13 September). Watch
    North Kivu's remaining 17 unaffected zones, Dungu (bordering South Sudan), Sud-Ubangi, Bas-Uélé (still with
    no standards-compliant treatment centre or ambulance, holding 16 suspected patients in non-compliant
    isolation) and Tshopo's health-worker cluster.
11. **Vaccination and its supply.** Ituri cumulative **817** by 30 September with a **temporary ERVEBO stock-out
    halting vaccination that day**; Tshopo **4 953 (42.3 %) with stock exhausted**; Bas-Uele **1 147 (8.7 %)**;
    **North Kivu not started** against 36 070 identified providers. Efficacy against Bundibugyo remains unproven
    and no measurable incidence effect is credited inside the window.

## 9. Key uncertainties

- **The single biggest judgement in this file is the drift blend 0.34 / 0.38 / 0.28** and the decision to centre
  the `continued_trend` band at **+0.10/week** rather than at the observed **+0.189/week**. That decision rests
  entirely on the living-case / post-mortem decomposition (§4.3). If that decomposition is wrong — if the
  post-mortem rise reflects a genuine surge in community mortality rather than better swabbing — then the
  reference rate is closer to +20 %/week, `plateau` is too high and `reacceleration` too low.
- **Two successive hard re-centrings of this band have failed**, in opposite directions, in two weeks. I have
  responded by widening the dispersion (process SD 0.149 → 0.155, drift uncertainty 0.075 → 0.095) rather than by
  chasing the mean, but there is no guarantee that one week of up-data is a better guide than the three weeks of
  down-data it overturned.
- **The anchor week's rise is one week old and partly funnel-driven.** Alerts +10.5 % and validated suspects
  +11.4 % at a flat confirmation yield would alone produce ~+11 % more confirmations with no change in incidence.
- **North Kivu's throughput fell 11.1 % in the same week its positivity rose 4.43 pp.** That is the "real rise"
  signature — but it is also what a laboratory supply constraint looks like, and the CDC/PEPFAR technical-support
  end date of **30 September 2026** falls inside the anchor week with no quantification of the resulting gap.
  I cannot separate these two readings from in-repo data.
- **No in-repo institutional source has assessed anything after 20 September.** WHO ESR 19 is the newest and
  matches the INSP series exactly at its data date — strong validation of the cadence, no information about the
  turn. The newest genomic collection month in Pathoplexus is September with only 12 sequences. Everything about
  26 September – 2 October rests on INSP's own daily bulletins.
- **Death ascertainment is 70.2 % post-mortem-derived and its throughput just moved 50 %.** A fall in *reported*
  deaths over the next four weeks could be a fall in mortality, a fall in swabbing, or the unwinding of a
  catch-up; the three are not separable in the reported series. The IHR Emergency Committee has put the true
  epidemic at 3–4× reported.
- **The regime boundaries moved again and their meaning inverted.** `continued_trend` was re-centred from
  −0.13/week to **+0.10**/week; `plateau` was redefined from "the decline flattens" to "**the renewed growth
  stops**"; `peak_decline` from "the decline deepens to ≥ 18.9 %/week" to "**the anchor week is a peak and is
  followed by ≥ 5.8 %/week sustained decline**"; `reacceleration` from "> +5 %/week" to "**> +19.7 %/week**".
  Week-to-week comparison of the probabilities alone is meaningless.
- **The `plateau` / `continued_trend` boundary is intrinsically weak this week.** With a reference rate of only
  ~+10 %/week and a weekly SD of 0.155, "the growth continues" and "the growth stops" are separated by less than
  two-thirds of one standard deviation. I set the boundary at ḡ = +0.02 and state that the split between those
  two cells (0.26/0.31 at +1) is the least robust part of the output; their **sum**, 0.57, is far more stable
  than either component.
- **My +4 horizon exceeds the defensible range identified in-repo.** The 30 July forecast-evaluation preprint
  concludes 21 days, not 28, is the longest routine operational horizon supportable by this outbreak's history,
  and separately shows official-trend extrapolation degrading sharply at phase transitions — which is exactly
  where this outbreak sits, for the fourth consecutive week.
- **No mobility data covers the forecast window** (manifest checked 2026-07-27), so nothing corroborates the
  provincial pattern behaviourally.
- The anchor is **4 days stale** relative to `forecast_date`, and the Sunday that closes the anchor cadence
  (4 October) is not in the repository; both weekly endpoints are projections from 5 of 7 days.

## 10. Self-check

- `continued_trend + any_substantial_change = 1` at all 8 (metric, horizon) cells. Verified exactly:
  cases 0.26+0.74, 0.30+0.70, 0.32+0.68, 0.34+0.66; deaths 0.28+0.72, 0.32+0.68, 0.35+0.65, 0.37+0.63.
- `any_substantial_change = plateau + peak_decline + reacceleration` at all 8 cells. Verified exactly:
  cases 0.31+0.22+0.21 = 0.74; 0.30+0.24+0.16 = 0.70; 0.29+0.25+0.14 = 0.68; 0.29+0.25+0.12 = 0.66;
  deaths 0.33+0.20+0.19 = 0.72; 0.34+0.20+0.14 = 0.68; 0.33+0.21+0.11 = 0.65; 0.34+0.20+0.09 = 0.63.
- All probabilities in [0, 1], two decimals, none equal to 0.00 or 1.00.
- Death regime-change ≤ case regime-change at every horizon (0.72 ≤ 0.74; 0.68 ≤ 0.70; 0.65 ≤ 0.68;
  0.63 ≤ 0.66), with `peak_decline` and `reacceleration` each ≤ their case counterparts (§6.2c); `plateau` is
  intentionally larger, for the documented band-width reason.
- **40 data rows** plus header; header matches the required schema exactly:
  `forecast_date,anchor_date,days_from_anchor,country,metric,event,horizon,horizon_date,probability`.
  `country` = `DRC` on every row; `metric` ∈ {cases, deaths}; `event` ∈ the five required values;
  `horizon` ∈ {+1, +2, +3, +4}; `horizon_date` ∈ {2026-10-11, 2026-10-18, 2026-10-25, 2026-11-01};
  `anchor_date` = 2026-10-02 on every row; `days_from_anchor` = 9 / 16 / 23 / 30.
- **No monotonicity forced.** Case `peak_decline` **rises** (0.22, 0.24, 0.25, 0.25) while `reacceleration`
  **falls** (0.21, 0.16, 0.14, 0.12), `plateau` falls slightly (0.31, 0.30, 0.29, 0.29) and `continued_trend`
  rises (0.26, 0.30, 0.32, 0.34). Death `peak_decline` is **non-monotone** (0.20, 0.20, 0.21, 0.20).
- Each cell is an **endpoint comparison** of the regime at `horizon_date` against the anchor trajectory, not a
  cumulative "emerged by +k".
- Every figure traces to a file listed in §1; all arithmetic is shown in §4, §6.1 and §6.2. The daily cumulative
  differences were checked to the unit against the INSP narrative for every day 2026-09-19 → 2026-10-02; the
  provincial daily splits were checked to sum to the national daily count on every day of both comparison weeks
  (anchor week 272+151+24+1+5 = 453 = 8 442 − 7 989; previous week 223+118+26+8 = 375 = 7 989 − 7 614); the
  community + intra-CTE death splits were checked to sum to each day's CSV cumulative difference and to the week
  totals (160+68 = 228 = 4 080 − 3 852; 106+70 = 176 = 3 852 − 3 676); the national daily sample totals were
  checked to equal the sum of their provincial parts (28 Sep: 200+140+20+10+10 = 380 ✔; 29 Sep:
  175+124+21+6+2 = 328 ✔; 30 Sep: 209+230+18+10+7 = 474 ✔; 1 Oct: 291+142+8+11 = 452 ✔); and the Sunday-aligned
  weeks to 20 September were checked against **WHO external situation report 19 (475 cases, 222 deaths,
  7 733 / 3 732)**, which they match exactly.
