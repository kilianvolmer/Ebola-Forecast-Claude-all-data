# Turning-point / regime-change forecast — 2026 Bundibugyo (BDBV) outbreak, DR Congo

**forecast_date:** 2026-09-29 (pipeline runtime contract)
**Information cutoff:** 2026-09-29T00:00:00Z
**Output:** `forecasts/turning_points/2026-09-29.csv` — **40 data rows** = 1 country (DRC) × 2 metrics × 5 events × 4 horizons
**Prior companion:** `reasoning/2026-09-22_turning-point-forecast.md` + `forecasts/turning_points/2026-09-22.csv`
(used as a **prior and as a scoring target, not a template**; the 09-15 … 07-28 files are the longer series).
No `prior_forecasts/` mount this run — the in-repo 2026-09-22 artefacts are the prior.
Every number below was re-derived from the refreshed repository data.

**Headline of this run — last week's central worry has been resolved, and resolved against itself.**
On 22 September I priced a −21 % week as *possibly* a laboratory-throughput artefact, because Ituri's testing
volume had fallen 38.7 % while its positivity rose 8.58 pp. That hypothesis has now been tested and has
failed: **in the week 20–26 September Ituri's throughput rose 11.6 % (187.3 → 209.1 samples/day) while its
positivity fell 6.20 pp (22.73 % → 16.53 %) and its confirmations fell 18.8 % (298 → 242)**. North Kivu did the
same in miniature (+12.6 % volume, −2.34 pp positivity, −9.0 % cases). **Across the two provinces carrying
91.9 % of the week's confirmations, throughput rose 12.1 % while positivity fell 4.45 pp and confirmations fell
15.8 %** — falling incidence on a larger denominator, which is the clean reading the framework in
`flexible_summary.json` asks for. The national curve is now in a **third consecutive down week** (596 → 472 →
395 on the anchor-aligned cadence) with **zero retrospective backfill for a sixth consecutive week**.

So the forecast pivots. `reacceleration` comes down, `peak_decline` is no longer heavily discounted for shape,
and the **`continued_trend` band is re-centred from −5.5 %/week to −13 %/week** because the reference regime
itself has steepened. The new dominant question is not *is the fall real* but *how fast does it flatten* —
which is why **`plateau` rises from 0.16–0.17 to 0.24–0.33 and becomes the largest single change component from
+2 onward**, and why `peak_decline` now *falls* across horizons (0.17 → 0.08) instead of rising: against a
reference that is already declining ~13 %/week, sustaining ≥ 18.9 %/week for four straight weeks is a
demanding bar. Two live upward hazards keep `reacceleration` material: **Mandima health zone (Ituri) went from
9 to 25 confirmations on 26 September, +177.8 %**, taking the national day to 78 with positivity back to 18.5 %;
and **Beni's response providers struck from 21 September** over three to four months of unpaid bonuses.

This file forecasts **the probability that the shape of the reported curve changes** — a regime classification
(`continued_trend` / `plateau` / `peak_decline` / `reacceleration`) at four point-in-time snapshots. It is
**not** a forecast of case or death counts, of spillover, or of under-ascertainment.

---

## 1. Sources actually read in this repository

| Source | Path | What was taken from it |
|---|---|---|
| **INSP daily national series (reference series)** | `data/processed/DRC_numerical_data_daily.csv` | cumulative confirmed cases / deaths / recoveries / isolation, rows **2026-05-14 → 2026-09-26**; the new rows 09-19 … 09-26 |
| INSP series provenance | `data/processed/DRC_numerical_data_daily_metadata.json` | GitHub series `latest_date` **2026-09-21** / `latest_value` **7 773** (cases), **3 759** (deaths), **1 935** (recoveries), **839** (isolation); `insp_fallback` for **SitRep N°135 (26-09-2026)** with **8 067 / 3 901**; gap fallbacks for N°129 (20 Sep) 7 733/3 732, N°131 (22 Sep) 7 820/3 779, N°132 (23 Sep) 7 890/3 799, N°133 (24 Sep) 7 946/3 833, N°134 (25 Sep) 7 989/3 852; the historical `insp_gap_fallbacks`, `parser_preferred_overrides` and `github_parser_conflicts` |
| Spread summaries (INSP / WHO-AFRO / Africa CDC) | `data/spread-summaries/spread_summary.json` | daily national, provincial and health-zone narrative to reporting day **2026-09-26** (SitReps N°129–N°135); DRC `status: "active"`, `last_confirmed_case_date` **2026-09-26**; Ituri and North Kivu province records (daily cases, deaths, samples, positivity, cumulative totals, affected-zone counts); the Mandima 9 → 25 note; national recoveries and isolation counts; **63 of 167** affected zones on every anchor-week day |
| NPI summaries | `data/npi-summaries/npi_summary.json` | **daily provincial laboratory throughput and positivity 19–26 September**; daily alerts recorded / verified / validated 19–26 September; contact-follow-up numerators and denominators 20–26 September; Ituri safe-burial alerts, burials and body swabbing 19–24 September; national/provincial bed occupancy 20–26 September; WHO's 20 September laboratory-network statement (26 active laboratories, >4 700 samples/day capacity) |
| Pharma summaries | `data/pharma-summaries/pharma_summary.json` | North Kivu vaccination pillar: cold-chain equipment received, **36 070 frontline providers (PPL) identified**, and **vaccination of frontline providers still not started in North Kivu on 24, 25 and 26 September**; PARTNERS (MBP134 / remdesivir) and EBO-PEP (obeldesivir) trial status; Oxford ChAdOx1-BDBV and Moderna mRNA-1469 Phase I status |
| Context summaries | `data/context-summaries/context_summary.json` | daily contact-follow-up series 20–26 September with provincial detail; Ituri hygiene-kit supply **stopping again on 24 September**; INSP listing **"demotivation of response actors linked to unpaid arrears" together with "a weak upward reporting of data"** for Ituri's RCCE pillar on **20 and 21 September**; "weak reporting of ambulance movements" among Ituri's case-management challenges on 26 September; Tshopo front-line-provider infections (11th and 12th confirmed 22 Sep; a doctor died 24 Sep; 6 of 15 isolated patients are responders); point-of-entry detection detail 20–26 September; provincial positivity by day |
| Web research — effectiveness | `data/web_research/effectiveness_summary.json` | **Beni response providers on strike from Monday 21 September** over three to four months of unpaid bonuses, suspending communication, community engagement, psychosocial support and community-relay work, with the health-zone office barricaded; **Damas (Djugu) response suspension from 13 September**; AP (23 Sep) quantifying a **26 % fall in Ituri 31 Aug–20 Sep, a 15 % fall in Haut-Uele and a 73 % rise in North Kivu over three weeks**, with WHO's Belizaire saying the outbreak "remains uncontrolled over a vast area"; Al Jazeera (25 Sep) citing WHO for **868 new cases in Ituri and 567 in North Kivu over 21 days** and 63 zones in seven provinces; **Radio Okapi (27 Sep): the health ministry describing a "globally favourable" national evolution — falling cases, deaths, positivity and reproduction number — with seven zones past 42 days, on data to 22 September**; **Bunia vaccination running at 135 doses/day against a 300/day target (situation point for 24 Sep)**; BRAVO study launched 19 September; two new Butembo/Katwa treatment centres and 114 North Kivu patients in substandard structures; a pupil's Ebola death at Lalia primary school, Mambasa territory; Biena (Lubero) 13 days without a case |
| Web research — acceptance | `data/web_research/acceptance_summary.json` | **fatal clash at an Ebola burial in Beni on 24 September** (one or two deaths, Rwangoma/Katula cemetery); pupils leaving classrooms and parents keeping children home after the Mambasa school death; mixed health-worker sentiment on Ervebo; recoveries/discharges reported at Katwa, Kitatumba and Mambowa |
| Web research — other findings | `data/web_research/other_findings_summary.json` | the four late-September cumulative pairs in circulation (AP 7 773/3 759; Al Jazeera/WHO 7 890/3 799 at 23 Sep; Actualite.cd 7 946/3 833 at 24 Sep; **AP via ABC/NBC 8 067/3 901 at 26 Sep**) — all four matching the INSP series at their own data dates; the PM's "more than 3 300 deaths" UNGA remark, ~500 below the series; US$267 m US assistance (23 Sep), World Bank US$175 m, Canada $36 m; the government's new **180-day multisectoral plan approved 26 September**; contact-listing denominator dispute (~420 000 expected contacts vs ~30 000 listed) |
| Web research — flexible | `data/web_research/flexible_summary.json` | the **operational positivity/volume framework (5-pp positivity change, 20 % testing-volume change, both requiring contextual corroboration)**; INRB genomic doubling time **11.7 days (95 % HPD 6.8–17.5)**; US CDC **R0 median 2.51 (IQR 2.27–2.82)**; health-zone-stratified Rt preprint; Pathoplexus still 847 BDBV-2026 sequences with latest collection **6 September** (re-queried 22 Sep); FTS DRC plan **49.6 %** funded against US$2.13 bn (re-queried 22 Sep); IOM SitRep No. 19 (14–20 Sep); ACAPS thematic report (28 Sep, cut-off 26 Sep); **UN HC statement of 27 September on the Kigonze displacement site in Bunia (~19 000 people) with security incidents since 20 September prompting families to leave**; the 30 July forecast-evaluation preprint (21-day horizon ceiling) |
| Mobility mirror + description | `data/raw/bdbv2026_mobility_data/manifest.json`, `data/processed/README_bdbv2026_mobility_data.md` | manifest `checked_at` **2026-07-27T00:18:32Z**, snapshot unchanged at the 17 September review; newest layers are the April 2026 Flowminder relocations, the 24 May short-trip annex and the 18 May PoE means — **no mobility layer covers 2026-08 or 2026-09** |
| Cross-border PoE volumes | `.../cross-border-movements/processed/cross_border__poe_passengers__static.csv` (via the README inventory) | 7 PoEs, **4 357** mean daily passengers into Uganda — carried only as background; spillover is not this forecast's subject |

**Reconciliation rule applied.** Cadences are never mixed. The designated series
`data/processed/DRC_numerical_data_daily.csv` is the reference for all counts; the narrative summaries are used
to interpret it and to supply laboratory, alert, burial and bed denominators that the CSV does not carry.
WHO's weekly "as of Sunday" series is used only against Sunday cumulatives; **no WHO external situation report
in the repository has a data date after 6 September**, so no institutional weekly source covers the anchor
week — the corroboration for 20–26 September is INSP's own daily bulletins plus news reporting.
Wire and ministry figures are *not* used for the series, but this week they **agree with it exactly** at their
own data dates (§9), which is itself evidence.

**Data-integrity notes for this run.**

1. **Cases and deaths close exactly to the unit against the INSP narrative for every day 20–26 September**
   (worked in §4.1). **Retrospective additions in the anchor week: 0** — a **sixth consecutive** zero-backfill
   week. The 18 September (7 614 / 3 676) and 19 September (7 672 / 3 699) cumulatives used in the previous run
   are unchanged in the refreshed file.
2. **The CSV's `national_cumulative_recovered_cases` column is corrupted for 2026-09-23, -24 and -25**, where it
   carries **70, 56 and 43** — exactly the *daily new confirmed cases* of those days. The metadata records the
   same three values as parsed from SitReps N°132/133/134. The narrative gives cumulative recoveries as
   **1 951 (22 Sep), 2 001 (24), 2 033 (25), 2 070 (26)**. Recoveries are therefore read from the narrative and
   used qualitatively only.
3. **The CSV's `national_suspected_cases_in_isolation` column is corrupted for the same three days**, carrying
   **453, 446 and 474** — exactly the *national samples analysed* on those days (446 and 474 appear verbatim in
   the INSP narrative). Patients in isolation are read from the narrative: **821 (20 Sep), 885 (22), 893 (23),
   848 (24), 773 (26)**. One useful side-effect: the corrupted 23 September cell supplies the national
   throughput figure **453**, which reconciles exactly against the provincial breakdown
   (257 + 162 + 26 + 4 + 4 = 453).
4. `national_cumulative_confirmed_deaths` is **blank at 2026-09-16**; no single-day death figure is used for
   that date, and the 13–19 September death total is taken from cumulative differences that span the gap.
5. **The affected-health-zone count was 63 of 167 (37.7 %) on every one of the seven anchor-week days** — no
   newly affected zone for a whole week, the first such week in this series. 8 zones have gone ≥ 42 days
   without a case; 49 of the 63 (77.8 %) reported at least one case in the last 21 days, so 14 (22.2 %) did not.

**`anchor_date` = 2026-09-26** (Saturday; SitRep N°135), the latest date in the reference series carrying
either cumulative value. **Anchor: 8 067 confirmed cases / 3 901 confirmed deaths**; crude cumulative CFR
3 901 / 8 067 = **48.36 %**. The anchor is **3 days stale** relative to `forecast_date`.

---

## 2. Framing

- **Country: DRC only** (`country` = `DRC`), per the launching contract. Uganda, France, Germany, Czechia, the
  United Kingdom, the UAE, Kenya, South Sudan, Rwanda, Burundi and CAR are out of scope this run; Ituri, North
  Kivu, Haut-Uele, Tshopo, South Kivu, Bas-Uele and Sud Ubangi are **provinces, not countries**, and enter only
  through the provincial decomposition in §4.
- **Reporting week-ending = Sunday**, consistent with WHO's weekly external situation reports; INSP publishes
  daily (SitRep N°135 for reporting day 26 September).
- **forecast_date** 2026-09-29 is a Tuesday. **Horizons** = the first four Sundays strictly after it:
  **+1 = 2026-10-04, +2 = 2026-10-11, +3 = 2026-10-18, +4 = 2026-10-25.**
- **`days_from_anchor`** from 2026-09-26: 26 Sep → 30 Sep is 4 days, 30 Sep → 4 Oct is 4 days ⇒ **8**; then
  **15 / 22 / 29**.
- The anchor is a **Saturday** while the horizons are Sunday-ending. §4.2 reports the Sunday-aligned,
  Saturday-aligned (anchor-aligned) and Monday–Friday series; all three agree in sign, so the one-day offset is
  immaterial and is stated rather than hidden.
- Each horizon is a **point-in-time snapshot**: the regime at `horizon_date` versus the anchor trajectory, not a
  cumulative "emerged by +k". Probabilities are therefore **not** forced monotone across +1 → +4, and in fact
  `peak_decline` falls while `plateau` and `continued_trend` rise.
- **Generation time for the Rt proxy: Tg = 14 days.** Justified from the repository rather than assumed: the
  INRB genomic fit in `flexible_summary.json` gives an early-phase doubling time of **11.7 days**
  ⇒ r = ln2/11.7 = 0.059243/day; the US CDC branching-process fit gives **R0 median 2.51**. Tg = 14 d reproduces
  exp(0.059243 × 14) = **2.29**, and Tg = 15 d gives 2.43 — both inside CDC's IQR 2.27–2.82. Tg = 14 d is
  therefore the value most consistent with two independent in-repo parameters. Rt proxies below are
  exp(r × 14); with Tg = 15 d they would sit ~3–5 % further from 1.

---

## 3. Scoring the 2026-09-22 forecast, and what I changed

Only horizon **+1 (2026-09-27)** of the previous run has passed; its Sunday week is six-sevenths observed in
the repository (21–26 September). +2/+3/+4 (2026-10-04 / -11 / -18) have not.

**Setting.** The prior run's anchor Sunday week (w/e 20 Sep) was *projected* at 472–496, central 483. It
**landed at 475** (7 733 − 7 258) — inside the projected range, just below centre. The prior run's death
projection for the same week was 224–240, central 232; it **landed at 222**, two below the lower bound. So the
prior run's short-horizon *arithmetic* was good for cases and slightly pessimistic for deaths.

**Cases at +1 — the prior run was wrong, and wrong in an instructive way.** Under the prior run's own bands
(`continued_trend` ḡ ∈ (−0.12, +0.01]; `plateau` (+0.01, +0.07]; `reacceleration` > +0.07; `peak_decline`
≤ −0.12) the realised +1 log change is ln(390 / 475) = ln(0.82105) = **−0.1972** (the w/e 27 Sep projection is
worked in §4.2E). That is **`peak_decline`**, to which the prior assigned only **0.19** — its third-ranked
category. Its modal calls were `continued_trend` 0.33 and `reacceleration` 0.32, nearly tied.

**Deaths at +1 — the prior run was right.** Under its bands (`continued_trend` ḡ ∈ (−0.145, +0.02];
`peak_decline` ≤ −0.145) the realised log change is ln(204 / 222) = **−0.0846**, i.e. **`continued_trend`**,
the prior's modal call at **0.38**.

**Why the case call failed.** The prior run's entire hedge toward `reacceleration` rested on one hypothesis:
that Ituri's 38.7 % drop in testing volume with positivity up 8.58 pp meant the national fall was a laboratory
artefact that would snap back when arrears were paid. The hypothesis was falsifiable on its own terms, and it
was falsified: Ituri's throughput **rose 11.6 %** and its positivity **fell 6.20 pp** in the following week
(§4.4). A second prior worry — the pending-Ituri-sample-backlog step — did not materialise either.

**What I changed as a result.**

1. **Re-centred the reference regime.** `continued_trend` was centred at −0.055/week last week; it is centred at
   **−0.13/week** now, because the 28-day rate moved from −0.024/week to **−0.145/week** (§4.2). Regime labels
   are relative to "now", and "now" changed.
2. **Cut `reacceleration`** from 0.32 / 0.24 / 0.19 / 0.17 to **0.28 / 0.24 / 0.20 / 0.18**. The cut at +1 is
   deliberate but modest, and the far horizons are held slightly *above* the prior, because **new** upward
   hazards appeared this week that did not exist last week: the Mandima +177.8 % surge of 26 September, the Beni
   strike from 21 September, the Kigonze displacement-site dispersal from 20 September, and Tshopo's
   health-worker cluster.
3. **Relaxed the "clear peak and sustained" shape discount** on `peak_decline` from 0.70 / 0.78 / 0.85 / 0.90 to
   **0.85 / 0.90 / 0.93 / 0.95**: three consecutive down weeks with laboratory corroboration make the shape far
   less ambiguous than one week did.
4. **Cut drift uncertainty** from 0.085 to **0.075**/week (the discriminator resolved) and **raised the case
   process SD** from 0.1353 to **0.149**/week (recomputed on 12 complete Sunday weeks, §4.2E).
5. **Raised `plateau` sharply**, 0.16–0.17 → **0.24–0.33**. With the band re-centred on a steep decline, the
   leading *change* story is no longer "the decline is arrested at a high level" but "the steep decline flattens
   into a long low-level tail" — which is what 49 still-active health zones across five provinces, a North Kivu
   arm falling only 9 %, and a fresh Mandima focus actually look like.
6. **Reversed the sign of the `peak_decline` profile across horizons**: 0.19 → 0.24 rising last week, **0.17 →
   0.08 falling** this week. Mechanically, the threshold scales as −0.21k against a blended drift of only
   −0.065/week, so a four-week *average* steeper than 18.9 %/week is a harder requirement than a one-week one.
7. **Cut death `reacceleration` at +1** from 0.31 to **0.24**, because the composition argument that drove it
   has flipped: last week community post-mortem deaths fell 30.9 %/day while intra-CTE deaths fell only 5.6 % on
   a flat admitted cohort (a swabbing-deficit signature); this week **intra-CTE deaths fell 13.8 % on a 12.8 %
   smaller admitted cohort and community deaths fell only 7.3 %** — in-facility mortality tracking the census,
   which is the credible direction (§4.3).

---

## 4. DRC — growth read with arithmetic

### 4.1 The daily series closes exactly, so there is no compilation gap and no backfill

Daily new confirmations from the CSV cumulative, reporting days 20–26 September:
7 733 − 7 672 = **61**; 7 773 − 7 733 = **40**; 7 820 − 7 773 = **47**; 7 890 − 7 820 = **70**;
7 946 − 7 890 = **56**; 7 989 − 7 946 = **43**; 8 067 − 7 989 = **78**.
Sum = 61 + 40 + 47 + 70 + 56 + 43 + 78 = **395**; cumulative check 8 067 − 7 672 = **395** ✔.
The INSP narrative matches for every one of those seven days (N°129 "61 new confirmed cases", N°130 "40",
N°131 "47", N°132 "70", N°133 "56", N°134 "43", N°135 "78"). **Retrospective component of the anchor week:
exactly 0 cases (0.0 %)** — sixth consecutive week.

Daily confirmed deaths, same seven days, from the narrative's community post-mortem + intra-CTE split:
(22+11) = **33**, (14+13) = **27**, (13+7) = **20**, (11+9) = **20**, (23+11) = **34**, (10+9) = **19**,
(34+15) = **49**. Sum **202** = 3 901 − 3 699 ✔, and each day matches the CSV cumulative difference to the unit
(3 732−3 699 = 33; 3 759−3 732 = 27; 3 779−3 759 = 20; 3 799−3 779 = 20; 3 833−3 799 = 34; 3 852−3 833 = 19;
3 901−3 852 = 49). **Community post-mortem deaths 127, intra-CTE deaths 75** over 20–26 September
(127 + 75 = 202 ✔).

Provincial closure. Ituri daily 34, 19, 35, 31, 35, 31, 57 = **242**; cumulative check 5 913 + 242 = **6 155**,
and the published intermediate cumulatives close exactly (5 947, 5 966, 6 001, 6 032, 6 067, 6 098).
North Kivu daily 23, 13, 11, 31, 17, 9, 17 = **121**; cumulative 1 402 + 121 = **1 523**, with published
intermediates 1 425, 1 438, 1 449, 1 480 ✔. Others = 395 − 242 − 121 = **32**.
**Provincial laboratory positives equal provincial confirmations exactly** (Ituri 242 = 242; North Kivu
121 = 121), so the two data streams are internally consistent.

### 4.2 Cases — a third consecutive down week, agreeing across every alignment

**A. Anchor-aligned 7-day windows (Sunday→Saturday, ending at the anchor).**

| 7-day window | Cumulative at end | New cases | Ratio | log ratio | Cases/day |
|---|---|---|---|---|---|
| 23–29 Aug | 6 041 | 6 041 − 5 514 = **527** | — | — | 75.3 |
| 30 Aug – 5 Sep | 6 604 | 6 604 − 6 041 = **563** | 1.0683 | +0.0661 | 80.4 |
| 6–12 Sep | 7 200 | 7 200 − 6 604 = **596** | 1.0586 | +0.0570 | 85.1 |
| 13–19 Sep | 7 672 | 7 672 − 7 200 = **472** | 0.7919 | −0.2332 | 67.4 |
| **20–26 Sep (anchor)** | **8 067** | 8 067 − 7 672 = **395** | **0.8369** | **−0.1781** | **56.4** |

**B. Monday–Friday alignment** (removes weekend asymmetry entirely).
7–11 Sep: 71+86+99+80+91 = **427**. 14–18 Sep: 87+59+71+66+73 = **356**. 21–25 Sep: 40+47+70+56+43 = **256**.
Ratios 356/427 = 0.8337 (**−16.6 %**) then **256/356 = 0.7191 (−28.1 %)**.

**C. Derived parameters at the anchor (cases).**
- **7-day:** 395/472 = 0.83686 → r = ln(0.83686)/7 = −0.17810/7 = **−0.025443/day**;
  **Rt proxy = exp(−0.025443 × 14) = exp(−0.35620) = 0.70**; **halving time = ln2/0.025443 = 27.2 days**;
  **−16.3 %/week**.
- **14-day separation:** 395/596 = 0.662752 → r = −0.411354/14 = **−0.029382/day**; **Rt proxy = 0.66**;
  halving 23.6 days; **−18.6 %/week**.
- **28-day (14-day blocks):** 13–26 Sep = 8 067 − 7 200 = **867**; 30 Aug – 12 Sep = 7 200 − 6 041 = **1 159**;
  ratio 0.748059 → r = −0.290275/14 = **−0.020734/day**; **Rt proxy = 0.75**; **−13.5 %/week**.
- **Mon–Fri:** r = −0.329755/7 = **−0.047108/day**; **Rt proxy = 0.52**; halving 14.7 days.
- **All four windows agree in sign and now agree in magnitude within a factor of two:** −16.3 % (7-day),
  −18.6 %/week (14-day), −13.5 %/week (28-day), −28.1 % (Mon–Fri). **Rt proxy 0.52–0.75.**

**D. Provincial decomposition (anchor-aligned 7-day windows).**

| Province | 13–19 Sep | 20–26 Sep | Change | Rt proxy (Tg 14 d) | Share of anchor week |
|---|---|---|---|---|---|
| **Ituri** | **298** | **242** | **−18.8 %** | 242/298 = 0.81208 → r = −0.029737/d → **0.66** (halving 23.3 d) | 61.3 % (was 63.1 %) |
| **North Kivu** | **133** | **121** | **−9.0 %** | 121/133 = 0.90977 → r = −0.013509/d → **0.83** (halving 51.3 d) | 30.6 % (was 28.2 %) |
| Haut-Uele / Tshopo / Bas-Uele / Sud-Ubangi | **41** | **32** | −22.0 % | 32/41 = 0.78049 → r = −0.035405/d → **0.61** | 8.1 % |
| **National** | **472** | **395** | **−16.3 %** | **0.70** | 100 % |

Mon–Fri cross-checks agree in sign: Ituri 216 → 151 (**−30.1 %**); North Kivu 107 → 81 (**−24.3 %**).
**Both provinces now decline on both alignments** — the first week in this series in which that is true.

**E. Sunday-aligned weekly incidence (the cadence the horizons use).** The week to 26 July is shown with WHO's
272 retrospective cases stripped, as in every prior run.

| Week ending | Cumulative | New in week | Ratio | log ratio |
|---|---|---|---|---|
| 2026-08-16 | 5 021 | **640 — peak week** | — | — |
| 2026-08-23 | 5 584 | 563 | 0.8797 | −0.1281 |
| 2026-08-30 | 6 100 | 516 | 0.9165 | −0.0872 |
| 2026-09-06 | 6 686 | 586 | 1.1357 | +0.1272 |
| 2026-09-13 | 7 258 | 572 | 0.9761 | −0.0242 |
| **2026-09-20** | **7 733** | **475** | **0.8304** | **−0.1858** |
| *2026-09-27 (6 of 7 days)* | *8 067 at 26 Sep* | *334 in 6 d* | *—* | *—* |

**Projection for w/e 27 September.** Recent Sunday counts: 76 (16 Aug), 70 (23), 59 (30), 82 (6 Sep), 58 (13),
61 (20); mean of the last four = 65.0. Sunday's share of its week ran 11.4 %, 14.0 %, 10.1 %, 12.8 % — mean
12.1 %. Additive method: 334 + 65 = **399**. Proportional method: 334 / (1 − 0.121) = **380**. I take the
midpoint, **~390, range 380–416**. Against 475 that is ratio 0.8211, **log −0.1972, −17.9 %**.

**Weekly log ratios, twelve complete Sunday-aligned weeks:** +0.202, +0.067, +0.305, +0.209, −0.0488, +0.0697,
+0.1002, −0.1281, −0.0872, +0.1272, −0.0242, −0.1858.
Sum = 0.6062, **mean +0.05052/week**. Σy² = 0.274606; Σ(y−ȳ)² = 0.274606 − 12(0.05052)² = 0.243977;
variance = 0.243977/11 = 0.022180 → **SD = 0.1489/week** (I use **0.149**; it is an upper estimate because it
includes the early exponential phase).
Least-squares trend (x = 1…12, x̄ = 6.5): Σ(x−x̄)y = **−4.0098**, Σ(x−x̄)² = **143** → slope
**−0.02804/week²**. Fitted at the anchor week −0.1037 against an observed **−0.1858**, and at the projected week
−0.1317 against a projected **−0.1972** — i.e. the last two weeks sit ~0.07–0.08 *below* an already-negative
and steepening trend.
**Trailing means:** last two complete weeks **−0.1050/week**; last three including the projection
**−0.1357/week**; last four complete **−0.0425/week**; last five complete **−0.0596/week**. The four- and
five-week means are pulled up by the single +0.1272 week to 6 September and are **not** the current regime.

### 4.3 Deaths — falling more slowly than cases, and for a composition reason that is now reassuring

| 7-day window (anchor-aligned) | New deaths | Ratio | log ratio | Deaths/day |
|---|---|---|---|---|
| 23–29 Aug | 2 911 − 2 642 = **269** | — | — | 38.4 |
| 30 Aug – 5 Sep | 3 175 − 2 911 = **264** | 0.9814 | −0.0188 | 37.7 |
| 6–12 Sep | 3 475 − 3 175 = **300** | 1.1364 | +0.1278 | 42.9 |
| 13–19 Sep | 3 699 − 3 475 = **224** | 0.7467 | −0.2921 | 32.0 |
| **20–26 Sep (anchor)** | 3 901 − 3 699 = **202** | **0.9018** | **−0.1034** | **28.9** |

- **7-day:** r = −0.103374/7 = **−0.014768/day**; **Rt proxy = exp(−0.206752) = 0.81**; halving 46.9 days;
  **−9.8 %/week**.
- **14-day separation:** 202/300 = 0.673333 → r = −0.395515/14 = **−0.028251/day**; **Rt proxy = 0.67**;
  halving 24.5 days; **−17.9 %/week**.
- **28-day (14-day blocks):** 13–26 Sep = 3 901 − 3 475 = **426**; 30 Aug – 12 Sep = 3 475 − 2 911 = **564**;
  ratio 0.755319 → r = −0.280615/14 = **−0.020044/day**; **Rt proxy = 0.76**; **−13.1 %/week**.
- **Sunday-aligned:** 367 (w/e 16 Aug, peak) → 302 → 270 → 276 → 284 → **222** (w/e 20 Sep) → 169 in six days to
  26 September. Recent Sunday deaths 53, 38, 39, 51, 35, 33 (last four mean 39.5; Sunday share mean 15.0 %):
  additive 169 + 39.5 = 208.5, proportional 169/0.85 = 199 → **central ~204, range 202–220**, i.e.
  204/222 = 0.9189, **log −0.0846, −8.1 %**.
- Sunday-aligned death log ratios: −0.1949, −0.1121, +0.0220, +0.0286, −0.2463 (five complete). Mean
  **−0.1005/week**; Σ(y−ȳ)² = 0.061977 → variance 0.015494 → **empirical SD 0.124/week**. I nonetheless use
  **0.15/week** in the model, because this series has produced a single-week retrospective attachment of
  **174 deaths** and its recent quiet is only five observations long.
- **The lag relationship partially repaired.** Weekly deaths ÷ *previous* week's cases: 51.2 % → 51.2 % →
  **37.6 %** (the break I flagged last week) → **202/472 = 42.8 %** now. Same-week deaths ÷ cases:
  47.5 % → **202/395 = 51.1 %**.
- **Composition flipped into the credible direction.** Community post-mortem deaths **137 → 127 (−7.3 %;
  19.57 → 18.14/day)**; intra-CTE deaths **87 → 75 (−13.8 %; 12.43 → 10.71/day)**. The *in-facility* component —
  the one least dependent on swabbing effort — fell **more** than the community component, and it fell on an
  admitted cohort that shrank by almost exactly the same amount (**national patients in isolation 886 on 19 Sep
  → 773 on 26 Sep, −12.8 %**; **Ituri census 439 → 380, −13.4 %, occupancy 43.3 % → 37.4 %**). In-facility deaths
  per admitted patient are therefore roughly flat: the fall is fewer patients, not better survival and not a
  reporting change. This is the exact opposite of last week's signature and is why the death `reacceleration`
  at +1 comes down from 0.31 to 0.24.
- **But the community component is still ascertainment-limited and getting worse.** Ituri safe-burial alerts
  99 (19 Sep), 78, 98, 104, 91, 72 (24 Sep) — roughly flat; safe-burial completion **82.0 % → 78.2 % → 73.1 % →
  60.4 %**; bodies not swabbed **12 (15.2 %) → 13 → 19 (18.3 %) → 25 swab failures (23 Sep)**, INSP attributing
  them to want of inputs and teams at Fataki, Mandima, Kilo and Nia-Nia and to family refusals. With **62.9 %**
  of this week's confirmed deaths arising from post-mortem swabs, a resolution of that deficit is a discrete
  *upward* step on the death series with no change in mortality.
- **Crude cumulative CFR:** 48.26 % (12 Sep) → 48.21 % (19 Sep) → **48.36 %** (26 Sep). Provincial CFRs stay
  far apart (North Kivu 60.5 % at 22 Sep, "near 60 %" per WHO via Al Jazeera 25 Sep; Ituri 45.8 % at 25 Sep), so
  the national CFR drifts mechanically with the provincial mix.
- **Recoveries** 1 879 (19 Sep) → **2 070** (26 Sep) = 191 in 7 days (**27.3/day**, up from 25.5/day).

### 4.4 Leading indicators — the decisive change is the laboratory data

| Indicator | 13–19 Sep | 20–26 Sep | Change |
|---|---|---|---|
| **Ituri laboratory throughput** | 211, 203, 177, 204, 165, 200, 151 → 1 311/7 = **187.3**/day | 116, 172, 190, 257, 202, 315, 212 → 1 464/7 = **209.1**/day | **+11.6 %** |
| **Ituri laboratory positivity** | 298/1 311 = **22.73 %** | 242/1 464 = **16.53 %** | **−6.20 pp** |
| **North Kivu throughput** | 164, 151, 160, 217, 171, 116, 116 → 1 095/7 = **156.4**/day | 229, 180, 130, 162, 218, 135, 179 → 1 233/7 = **176.1**/day | **+12.6 %** |
| **North Kivu positivity** | 133/1 095 = **12.15 %** | 121/1 233 = **9.81 %** | **−2.34 pp** |
| **Two-province throughput** | 2 406/7 = **343.7**/day | 2 697/7 = **385.3**/day | **+12.1 %** |
| **Two-province positivity** | 431/2 406 = **17.91 %** | 363/2 697 = **13.46 %** | **−4.45 pp** |
| **National throughput** | ≈ 2 556/7 ≈ **365**/day | 395+384+328+453+446+474+422 = 2 902/7 = **414.6**/day | **≈ +13.6 %** |
| **National positivity** | ≈ 472/2 556 ≈ **18.5 %** | 395/2 902 = **13.61 %** | **≈ −4.9 pp** |
| Alerts recorded / day | ~**2 359** (5 days) | 1 764, 1 898, 2 806, 2 173, 1 877, 1 924, 2 340 → 14 782/7 = **2 111.7** | **−10.5 %** |
| Validated suspected cases / day | ~**404** | 318, 359, 449, 353, 300, 321, 355 → 2 455/7 = **350.7** | **−13.2 %** |
| Confirmed ÷ validated suspected | 472/2 828 ≈ **16.69 %** | 395/2 455 = **16.09 %** | −0.6 pp (flat) |
| Samples analysed per validated suspect | 2 556/2 828 ≈ **0.90** | 2 902/2 455 = **1.18** | **+31 %** |
| National contact follow-up | 79.9 % (19 Sep) | 81.4 → 84.5 → 78.3 → 83.4 → 79.2 → 77.8 → **74.7 %** (26 Sep) | **deteriorating** |
| Contacts under follow-up, Ituri | **17 365** (19 Sep) | 19 664 → 17 438 → 16 268 → 16 005 → 13 558 → **12 123** (25 Sep) | **−30.2 %** |
| Contacts under follow-up, North Kivu | **12 981** (19 Sep) | 13 280 → 13 839 → 13 564 → 13 884 → **15 138** (25 Sep) | **+16.6 %** |
| Ituri bed census / occupancy | 439 (19 Sep), 43.3 % | 442, 432, 429, 440, 394, 385, **380** (26 Sep), **37.4 %** | **−13.4 %** |
| National patients in isolation | **886** (19 Sep) | 821, —, 885, 893, 848, —, **773** (26 Sep) | **−12.8 %** |
| Ituri bodies unswabbed | 12 of 79 (**15.2 %**, 19 Sep) | 13 (20 Sep), 19 of 104 (**18.3 %**, 22 Sep), 25 swab failures (23 Sep) | **worsening** |
| Affected health zones | 63 of 167 | **63 of 167 on all seven days** | **no new zone** |

Five readings follow.

**First, the artefact hypothesis has been tested and rejected.** The in-repo operational framework
(`flexible_summary.json`) discriminates with a **5-percentage-point positivity change** and a **20 % testing-
volume change**. Last week Ituri breached both *in the artefact direction* (volume −38.7 %, positivity
+8.58 pp). This week it breaches the positivity threshold **in the reassuring direction** (−6.20 pp) with volume
**up** 11.6 %, comfortably inside the 20 % band; North Kivu moves the same way; and the two-province aggregate
does too (−4.45 pp positivity on +12.1 % volume). **Falling confirmations on a larger denominator with a lower
yield is the cleanest available evidence of falling incidence**, and it is exactly the test I said last week
would settle the question. WHO's 20 September statement that the network has reached **26 active laboratories
with a combined capacity above 4 700 samples/day** means throughput at ~415/day is nowhere near capacity-bound:
the binding constraint is sample collection, not laboratory supply.

**Second, the alert funnel is mildly cautionary and does not overturn the first reading.** Alerts fell 10.5 %
and validated suspects 13.2 %, against confirmations down 16.3 %, so the confirmed-per-validated-suspect ratio
was essentially flat (16.69 % → 16.09 %). A part of the fall in confirmations therefore tracks a narrower
funnel rather than lower incidence. But **samples analysed per validated suspect rose 31 %** — the system is
testing more intensively within a slightly smaller suspect pool — and the 22 and 26 September alert days (2 806
and 2 340) show no collapse in community detection. I read this as a modest haircut on the size of the real
decline, not as a reversal, and it is a principal reason `plateau` carries so much of the change mass.

**Third, contact tracing is deteriorating and is the clearest downside risk to the decline holding.** National
follow-up fell from 84.5 % (21 Sep) to **74.7 %** (26 Sep), with **Ituri the weakest province of all at 75.7 %**
on 25 September. Ituri's contacts under follow-up fell 30 % — consistent with fewer cases generating fewer
contacts, but also with weaker listing — while **North Kivu's rose 16.6 % even as its confirmations fell 9 %**,
a dissonance worth watching (last week the North Kivu dissonance was its hospital census). Al Jazeera citing
WHO on 25 September puts expected contacts at ~420 000 against ~30 000 listed (≈ 7 %). Contact tracing is the
mechanism that converts a declining curve into a terminated one; at these levels it will not.

**Fourth, two named upward hazards are live inside +1/+2, and one of them is already in the anchor week.**
(i) **Mandima (Ituri)** went from **9 to 25 confirmations on 26 September, +177.8 %**, which INSP itself
flags as "a marked rise in confirmed-case notification in the province, concentrated in Mandima"; that single
day took the national count to **78** and national positivity back to **18.5 %** from 9.1 %, with Ituri at
26.9 %. The adjacent Mambasa axis produced a pupil's Ebola death at Lalia primary school, with pupils leaving
classrooms and parents withdrawing children. (ii) **Beni's response providers struck from Monday 21 September**
over three to four months of unpaid bonuses, barricading the health-zone office and suspending communication,
community engagement, psychosocial support and community-relay work; a **fatal clash at an Ebola burial in
Beni on 24 September** compounds it. Note that the Beni strike hit community-engagement functions rather than
the laboratory — consistent with North Kivu throughput *rising* through the week — so its effect is on
transmission control first and ascertainment second. In Ituri, INSP still lists **"demotivation of response
actors linked to unpaid arrears" with "a weak upward reporting of data"** (20 and 21 September) and hygiene-kit
supply **stopped again on 24 September**.

**Fifth, the interventions that could bend the curve inside the window are thin, and I credit none of them
with a measurable incidence effect.** Ervebo frontline vaccination is running in Bunia and Mongbwalu at
**135 doses/day against a 300/day target**, and in **North Kivu it had still not started on 24, 25 or 26
September** against **36 070 identified frontline providers**; efficacy against Bundibugyo is explicitly
unproven and the BRAVO study cannot produce a result for months. What *has* arrived is **capacity and money**:
two new Butembo/Katwa treatment centres (Matanda 21 Sep, ITAV 80 beds 20 Sep) raising North Kivu's
standards-compliant beds to 308 — though 114 North Kivu patients were still in substandard structures on
24 September — plus **US$267 m of US assistance (23 Sep), World Bank US$175 m, Canada $36 m and a new 180-day
multisectoral plan approved on 26 September**. Money that settles arrears is **double-edged for this forecast**:
it improves control *and* restores reporting completeness, and the second effect can look like
`reacceleration` with no change in transmission at all.

---

## 5. Confounders that can mimic (or mask) the turn

1. **The funnel confounder replaces the throughput confounder.** Testing volume is up and positivity is down,
   but alerts (−10.5 %) and validated suspects (−13.2 %) are down too. Part of the reported fall is a narrower
   surveillance funnel. This is priced by keeping the blended drift (−0.065/week) well shallower than the
   observed rate (−0.15 to −0.18/week).
2. **Contact-tracing collapse.** 84.5 % → 74.7 % in five days, Ituri weakest; ~7 % of expected contacts ever
   listed. Degrades control and detection simultaneously — the classic mechanism for a false plateau followed by
   a real re-acceleration.
3. **Named industrial action, now in North Kivu as well as Ituri.** Beni strike from 21 September; Damas (Djugu)
   suspension since 13 September; INSP's standing "demotivation … linked to unpaid arrears" entries for Ituri on
   20–21 September. Settlement is a **reporting** event first and an epidemiological one second.
4. **The death series' community component is 62.9 % of confirmed deaths and its swab pipeline is degrading**
   (18.3 % of bodies unswabbed on 22 September; 25 swab failures on 23 September; safe-burial completion
   82.0 % → 60.4 %). A resolution would produce an upward step with no change in mortality — which is why the
   death `reacceleration` is held at 0.24 at +1 despite the reassuring composition read.
5. **One good week is one good week, and this series has falsified a turn before.** Weekly log-ratio SD is
   **0.149**; the observed anchor-week −0.178 is 1.19 SD and the Sunday-aligned −0.197 is 1.32 SD from zero.
   The apparent peak in the week to 16 August was followed by **+13.6 %** in the week to 6 September.
6. **Mean reversion is the empirical norm here.** Sunday-aligned weekly counts: 640, 563, 516, **586**, 572,
   475, ~390. Every previous two-week fall in this series (640 → 563 → 516) was followed by a bounce.
7. **Authoritative sources still diverge, though less than last week.** The health ministry (Radio Okapi,
   27 Sep, data to 22 Sep) calls the national evolution "globally favourable — falling cases, deaths, positivity
   and reproduction number", with seven zones past 42 days. WHO's Belizaire (via AP, 23 Sep) says cases and
   deaths are "falling in some provinces and rising in others" and the outbreak "remains uncontrolled over a
   vast area"; AP quantifies **−26 % in Ituri and −15 % in Haut-Uele between 31 August and 20 September against
   +73 % in North Kivu over three weeks**. MSF (20 Sep) maintains that undetected chains are already established
   in the main hotspots. **The AP "+73 % North Kivu" figure is a lagged three-week window ending 20 September
   and is not inconsistent with the −9.0 % I measure for 20–26 September**; I use the INSP daily series and flag
   the framing conflict rather than adjudicating it.
8. **Backlog / harmonisation dumps.** None in the anchor week (cases and deaths both close to the unit), but the
   series has produced two case dumps (22 July, +369 in a day; 272 of 839 in the week to 26 July) and one death
   reconciliation (174 deaths attached retrospectively in a single July week).
9. **Amplification settings are live.** The **Kigonze displacement site in Bunia (~19 000 people) has had
   security incidents since 20 September prompting families to leave** — dispersal from a dense site is a
   seeding mechanism. The Lalia/Biakato school death in Mambasa; **Tshopo's health-worker cluster** (11th and
   12th providers confirmed 22 Sep, a doctor died 24 Sep, 6 of 15 isolated patients are responders, the DHKis
   facility recommended for provisional closure); **Sud-Ubangi** with a further confirmed case on 22 September
   that INSP says requires reinforced response, and the Bulu zone newly reached.
10. **Right-truncation and weekday effects.** The anchor is a **Saturday**; the Sunday that closes the horizon
    cadence (27 September) is not in the repository, and the week to 27 September is projected from six of seven
    days by two methods that bracket 380–399. All three alignments are reported and agree in sign.
11. **Ascertainment remains biased downward by an unknown, variable amount.** The IHR Emergency Committee has
    put true size at 3–4× reported; the death series is 62.9 % post-mortem-swab-dependent.
12. **No mobility layer covers the forecast window.** Manifest `checked_at` **2026-07-27**, snapshot unchanged
    at the 17 September review; newest layers April 2026 relocations, 24 May short-trip annex, 18 May PoE means.
    Nothing corroborates or refutes the provincial decline behaviourally.
13. **No institutional weekly source covers the anchor week.** The newest WHO external situation report in the
    repository still has a data date of **6 September**; the newest genomic collection date in Pathoplexus is
    also **6 September** (re-queried 22 September, still 847 sequences).

---

## 6. Regime definitions used, and the balance of forces

**Reference regime as of 2026-09-26: a decline of roughly −13 % to −18 % per week, established over three
consecutive weeks and corroborated by the laboratory data** — **395 confirmed cases and 202 confirmed deaths in
the 7 days to 26 September**; cases **−16.3 % week-over-week (Rt proxy 0.70)**, **−18.6 %/week over 14 days
(Rt 0.66)** and **−13.5 %/week over 28 days (Rt 0.75)**; deaths **−9.8 % week-over-week (Rt 0.81)**,
**−17.9 %/week over 14 days** and **−13.1 %/week over 28 days**; **Ituri −18.8 % (Rt 0.66) on 11.6 % more
testing and 6.20 pp less positivity, North Kivu −9.0 % (Rt 0.83) on 12.6 % more testing.**

Labels (ḡ = *average* weekly log change of weekly incidence from the anchor Sunday week, w/e 2026-09-27
≈ 390 cases and ≈ 204 deaths, to the horizon week):

**Cases** — centred on ḡ₀ = −0.13/week, band width 0.16 ≈ 1.07 SD of the weekly noise (SD 0.149):
- `continued_trend` — the established steep decline persists: **ḡ ∈ (−0.21, −0.05]**, i.e. between −18.9 % and
  −4.9 % per week. This brackets the 7-day (−0.178), 14-day (−0.206/week), 28-day (−0.145/week), Sunday-aligned
  projected (−0.197) and three-week mean (−0.136) reads.
- `plateau` — the decline **flattens into a long low-level tail** or is arrested outright:
  **ḡ ∈ (−0.05, +0.05]**. Against a −13 %/week baseline this is a substantial change of regime. Also absorbs
  fall-then-rebound and rise-then-fall-back paths that net to approximately no change.
- `reacceleration` — a substantial upward break: **ḡ > +0.05** (renewed sustained growth ≳ 5 %/week), or a
  discrete step (a Mandima/Mambasa focus expansion; an arrears-settlement reporting catch-up; a North Kivu
  Beni–Butembo–Katwa re-acceleration; a harmonisation dump; a Tshopo / Bas-Uele / Sud-Ubangi detection catch-up;
  dispersal from the Kigonze site).
- `peak_decline` — a **decisively steeper, clearly sustained** post-peak fall: **ḡ ≤ −0.21** (≥ 18.9 %/week,
  halving ≤ 23 days), with a "clear peak and sustained" shape discount (§6.1a).

**Note on convention.** Because the reference regime is *already* a decline, `peak_decline` here means "the
decline deepens into a decisive collapse", not "a peak has occurred" — the peak occurred in the week to
16 August. Readers who prefer an "is the epidemic still expanding?" convention should read `continued_trend` as
"the current steep decline persists", `plateau` as "the decline stops or flattens to near-zero", and
`peak_decline` as "the decline accelerates". This is the same convention as the 2026-09-22 run, with the band
centre moved from −0.055 to −0.13.

**Deaths** — centred on ḡ₀ ≈ −0.11/week, with **wider** bands (0.18) because the death series is noisier and
more ascertainment-driven, so a larger move is required before it counts as a regime change rather than
measurement noise: `continued_trend` ḡ ∈ (−0.20, −0.02]; `plateau` (−0.02, +0.08]; `reacceleration` > +0.08;
`peak_decline` ≤ −0.20.

**Balance of forces.**

*For `peak_decline` (and for the decline being real at all)* — **positivity fell 4.45 pp across the two
provinces carrying 91.9 % of cases while throughput rose 12.1 %**, the single cleanest discriminator available
and the exact test I nominated last week; both provinces fell on both the 7-day and the Mon–Fri alignments for
the first time; Ituri's bed census fell 13.4 % and national isolation load 12.8 %; recoveries rose to 27.3/day;
**no new health zone was affected on any of the seven days**, 8 zones are past 42 days and 14 of 63 reported
nothing in 21 days; the anchor week sits ~0.08 below an already-negative and steepening trend (slope
−0.0280/week²); the ministry, AP's Ituri and Haut-Uele figures and the epidemic's age (4.5 months at the
anchor, 5.5 at +4) all point the same way; capacity and financing improved materially in the week.

*For `continued_trend`* — the 7-day, 14-day, 28-day and Sunday-aligned reads all sit **inside** the band, as
does the three-week mean; the series' weekly SD (0.149) means a single −0.18 week is only 1.19 SD and is not yet
evidence of a steeper regime; averaging over more weeks damps single-week noise, which is why `continued_trend`
rises across horizons.

*For `plateau`* — this is the largest change component from +2 onward, and it is carried by structure rather
than by doubt: **North Kivu is falling only 9 %/week (Rt proxy 0.83, halving 51 days)** and holds 30.6 % of the
week; **49 of 63 affected zones still reported a case in the last 21 days**; Butembo's Kitatumba director
reports ~10 confirmed cases/day in that health zone alone; Mandima has just tripled; contact tracing is at
74.7 % and covers ~7 % of expected contacts; alerts and validated suspects fell 10–13 %, so part of the measured
fall is funnel narrowing that cannot repeat indefinitely. Ebola outbreaks of this size rarely decline
monotonically to zero; they develop long multi-focal tails, and that is what the provincial structure now looks
like.

*For `reacceleration`* — the 26 September day itself (78 cases, positivity 18.5 %, Mandima +177.8 %); the Beni
strike from 21 September and the Damas suspension since 13 September, with INSP's own "weak upward reporting of
data" entries; the arrears-settlement catch-up risk created by US$267 m + US$175 m + the new 180-day plan;
the Kigonze dispersal; Tshopo's health-worker cluster and Sud-Ubangi's new chain; MSF's standing claim that
undetected chains are already established; and the precedent of the mid-August false turn.

### 6.1 Quantitative model (cases)

Model the cumulative log change of weekly incidence from the anchor Sunday week (w/e 27 Sep, ~390) to the
horizon week, G_k ~ N(m_k, s_k²).

**Drift — a weighted blend of three scenarios:**
- **(A) the decline is real and continues at the current rate** (~−13 %/week, ḡ = −0.14):
  G = −0.14, −0.28, −0.42, −0.56. Weight **0.47**. *Rests on:* the positivity/throughput reversal, the falling
  census and isolation load, three consecutive down weeks, six weeks of zero backfill, no new health zone.
- **(B) the decline flattens into a long tail** (a further fall then ~−3 %/week):
  G = −0.05, −0.08, −0.11, −0.14. Weight **0.35**. *Rests on:* North Kivu at only −9 %/week, 49 zones still
  active, the 10–13 % narrowing of the alert funnel, contact follow-up at 74.7 %, Mandima, Tshopo, Sud-Ubangi.
- **(C) rebound / reporting catch-up** (partial bounce then ~+6 %/week):
  G = +0.06, +0.12, +0.18, +0.24. Weight **0.18**. *Rests on:* arrears settlement restoring both control and
  reporting, the Beni and Damas stoppages, the 26 September Mandima spike, the Kigonze dispersal, and the
  mid-August precedent.

m₁ = 0.47(−0.14) + 0.35(−0.05) + 0.18(+0.06) = −0.0658 − 0.0175 + 0.0108 = **−0.0725**
m₂ = 0.47(−0.28) + 0.35(−0.08) + 0.18(+0.12) = −0.1316 − 0.0280 + 0.0216 = **−0.1380**
m₃ = 0.47(−0.42) + 0.35(−0.11) + 0.18(+0.18) = −0.1974 − 0.0385 + 0.0324 = **−0.2035**
m₄ = 0.47(−0.56) + 0.35(−0.14) + 0.18(+0.24) = −0.2520 − 0.0490 + 0.0432 = **−0.2690**

**Dispersion:** process variance 0.149² = 0.022201 per week compounding, plus drift uncertainty **0.075/week**
(lowered from 0.085 last week because the positivity discriminator resolved, held high because of the
26 September spike and the live strike file). s_k = √(0.022201k + (0.075k)²):
s₁ = √0.027826 = **0.16681**; s₂ = √0.066902 = **0.25866**; s₃ = √0.117228 = **0.34239**;
s₄ = √0.178804 = **0.42285**.

**Thresholds:** `reacceleration` G > +0.05k (+0.05, +0.10, +0.15, +0.20); `continued_trend` upper bound
G ≤ −0.05k; `peak_decline` G ≤ −0.21k (−0.21, −0.42, −0.63, −0.84).

| +k | m | s | z_reacc | P(reacc) | P(G ≤ −0.05k) | P(plateau) | z_peak | P(peak, raw) | P(cont) |
|---|---|---|---|---|---|---|---|---|---|
| +1 | −0.0725 | 0.16681 | 0.7344 | 1−Φ = **0.2313** | Φ(0.1349) = 0.5537 | 0.4463 − 0.2313 = **0.2150** | −0.8243 | Φ = **0.2049** | 0.5537 − 0.2049 = **0.3488** |
| +2 | −0.1380 | 0.25866 | 0.9201 | **0.1788** | Φ(0.1469) = 0.5584 | 0.4416 − 0.1788 = **0.2628** | −1.0902 | **0.1379** | **0.4206** |
| +3 | −0.2035 | 0.34239 | 1.0324 | **0.1509** | Φ(0.1563) = 0.5621 | 0.4379 − 0.1509 = **0.2870** | −1.2457 | **0.1064** | **0.4557** |
| +4 | −0.2690 | 0.42285 | 1.1091 | **0.1337** | Φ(0.1632) = 0.5648 | 0.4352 − 0.1337 = **0.3015** | −1.3504 | **0.0884** | **0.4764** |

Two adjustments, both documented:

**(a) "Clear peak and sustained" shape discount** on `peak_decline`, **relaxed to 0.85 / 0.90 / 0.93 / 0.95**
(from 0.70 / 0.78 / 0.85 / 0.90 last week) because three consecutive laboratory-corroborated down weeks make the
shape far less ambiguous; residue to `continued_trend`:
peak → **0.1742 / 0.1241 / 0.0990 / 0.0840**; cont → 0.3795 / 0.4343 / 0.4631 / 0.4808.

**(b) Discrete upward-shock hazard**, taken from `continued_trend`, split ⅔ to `reacceleration` and ⅓ to
`plateau`. Components (each traced to §4.4/§5): Mandima–Mambasa focus expansion **0.04 / 0.04 / 0.03 / 0.03**;
arrears settlement → reporting and swab catch-up **0.03 / 0.04 / 0.03 / 0.03**; North Kivu Beni–Butembo–Katwa
re-acceleration **0.03 / 0.03 / 0.03 / 0.02**; harmonisation/compilation dump **0.02** flat; Tshopo /
Bas-Uele / Sud-Ubangi detection catch-up or new chain **0.02** flat; Kigonze displacement-site dispersal
**0.01 / 0.02 / 0.02 / 0.02**. Gross **0.15 / 0.17 / 0.15 / 0.14**, **halved to 0.075 / 0.085 / 0.075 / 0.070**
to avoid double-counting against an already-fat Gaussian upper tail.

| +k | continued_trend | plateau | peak_decline | reacceleration | sum |
|---|---|---|---|---|---|
| +1 | 0.3795 − 0.075 = **0.3045** | 0.2150 + 0.025 = **0.2400** | **0.1742** | 0.2313 + 0.050 = **0.2813** | 1.0000 |
| +2 | 0.4343 − 0.085 = **0.3493** | 0.2628 + 0.0283 = **0.2912** | **0.1241** | 0.1788 + 0.0567 = **0.2354** | 1.0000 |
| +3 | 0.4631 − 0.075 = **0.3881** | 0.2870 + 0.025 = **0.3120** | **0.0990** | 0.1509 + 0.050 = **0.2009** | 1.0000 |
| +4 | 0.4808 − 0.070 = **0.4108** | 0.3015 + 0.0233 = **0.3248** | **0.0840** | 0.1337 + 0.0467 = **0.1803** | 1.0000 |

Rounded to two decimals by the largest-remainder rule (so each horizon sums to exactly 1.00):
**DRC cases: 0.31 / 0.24 / 0.17 / 0.28 · 0.35 / 0.29 / 0.12 / 0.24 · 0.39 / 0.31 / 0.10 / 0.20 ·
0.41 / 0.33 / 0.08 / 0.18** (continued_trend / plateau / peak_decline / reacceleration).
`any_substantial_change` = **0.69 / 0.65 / 0.61 / 0.59**.

### 6.2 Quantitative model (deaths)

Same structure. **Drift:** deaths lag cases, and the death curve is running shallower than the case curve
(−9.8 % vs −16.3 % on 7 days) because its community component is swab-limited; but the composition read is now
credible (§4.3), so the death path is tied to the case path rather than de-coupled as last week:
m_deaths = 0.85 × m_cases at +1 and 0.90 × m_cases thereafter →
**m = −0.062, −0.124, −0.183, −0.242**.
**Dispersion:** process SD **0.15/week** (recent empirical 0.124, held higher for death-reconciliation risk —
174 deaths were once attached retrospectively in a single July week), drift uncertainty 0.075/week →
s_k = √(0.0225k + (0.075k)²) = **0.16771, 0.25981, 0.34370, 0.42426**.
**Thresholds:** `reacceleration` G > +0.08k; `continued_trend` upper G ≤ −0.02k; `peak_decline` G ≤ −0.20k.

| +k | m | s | z_reacc | P(reacc) | P(G ≤ −0.02k) | P(plateau) | z_peak | P(peak, raw) | P(cont) |
|---|---|---|---|---|---|---|---|---|---|
| +1 | −0.062 | 0.16771 | 0.8467 | **0.1986** | Φ(0.2504) = 0.5987 | 0.4013 − 0.1986 = **0.2027** | −0.8228 | **0.2053** | **0.3934** |
| +2 | −0.124 | 0.25981 | 1.0931 | **0.1372** | Φ(0.3233) = 0.6268 | 0.3732 − 0.1372 = **0.2360** | −1.0623 | **0.1441** | **0.4827** |
| +3 | −0.183 | 0.34370 | 1.2307 | **0.1092** | Φ(0.3579) = 0.6398 | 0.3602 − 0.1092 = **0.2510** | −1.2133 | **0.1125** | **0.5273** |
| +4 | −0.242 | 0.42426 | 1.3247 | **0.0927** | Φ(0.3818) = 0.6487 | 0.3513 − 0.0927 = **0.2587** | −1.3152 | **0.0942** | **0.5545** |

Adjustments:
**(a)** the same shape discount 0.85 / 0.90 / 0.93 / 0.95 with residue to `continued_trend` → peak
**0.1745 / 0.1297 / 0.1046 / 0.0895**; cont 0.4242 / 0.4971 / 0.5352 / 0.5592.
**(b)** a discrete upward-shock hazard of **0.055 / 0.060 / 0.050 / 0.045**, split ⅔ / ⅓, covering: death
reconciliation/backfill; resolution of the unswabbed-body backlog (18.3 % of bodies unswabbed on 22 September,
25 swab failures on 23 September, safe-burial completion 82.0 % → 60.4 %); the 27 community deaths Ituri
recorded on 26 September in the Mandima surge; North Kivu's ~60 % CFR on a still-active Beni–Butembo–Katwa axis;
and the one-to-two-week lag by which any case rebound reaches the death series.
**(c)** **`plateau`, `peak_decline` and `reacceleration` each capped at their case counterparts** at every
horizon, the excess returned to `continued_trend` — because the death series is the more ascertainment-dependent
of the two (62.9 % post-mortem-swab-derived) and should not carry more confidence in a decisive sustained
decline than the case series does. The cap bound on `peak_decline` at all four horizons (by 0.0004, 0.0056,
0.0056 and 0.0055).

| +k | continued_trend | plateau | peak_decline | reacceleration | sum |
|---|---|---|---|---|---|
| +1 | **0.3696** | **0.2210** | **0.1742** (capped) | **0.2353** | 1.0000 |
| +2 | **0.4427** | **0.2560** | **0.1241** (capped) | **0.1772** | 1.0000 |
| +3 | **0.4908** | **0.2677** | **0.0990** (capped) | **0.1425** | 1.0000 |
| +4 | **0.5197** | **0.2737** | **0.0840** (capped) | **0.1227** | 1.0000 |

Rounded (largest remainder; at +4 the extra 0.01 goes to `plateau` rather than `peak_decline` so that the
death `peak_decline` does not round above the case `peak_decline`):
**DRC deaths: 0.37 / 0.22 / 0.17 / 0.24 · 0.44 / 0.26 / 0.12 / 0.18 · 0.49 / 0.27 / 0.10 / 0.14 ·
0.52 / 0.28 / 0.08 / 0.12**. `any_substantial_change` = **0.63 / 0.56 / 0.51 / 0.48**.

---

## 7. Probabilities and the reasoning per cell

**DRC, cases** — `continued_trend` **0.31 → 0.35 → 0.39 → 0.41**; aggregate change **0.69 → 0.65 → 0.61 →
0.59**. The change mass is split asymmetrically and the split *rotates* across horizons.
`plateau` **0.24 → 0.29 → 0.31 → 0.33** is the largest single change component from +2 and rises throughout: it
is the natural resolution of a steep decline meeting a multi-focal residue — North Kivu falling only 9 %/week
with 30.6 % of the week, 49 of 63 zones still reporting, Mandima tripling, contact follow-up at 74.7 %, and a
10–13 % narrowing of the alert funnel that cannot repeat indefinitely.
`reacceleration` **0.28 → 0.24 → 0.20 → 0.18** stays the second-largest component at +1: it is carried by the
26 September day itself (78 cases, positivity 18.5 %, Mandima +177.8 %), by the Beni strike from 21 September
and the Damas suspension since 13 September with INSP's own "weak upward reporting of data", by the
arrears-settlement catch-up that US$267 m + US$175 m + the new 180-day plan make more likely, by the Kigonze
dispersal and by Tshopo's health-worker cluster. It decays across horizons because a *four-week average* of
≥ +5 %/week requires a sustained reversal, not a one-week catch-up.
`peak_decline` **0.17 → 0.12 → 0.10 → 0.08** *falls* — the reverse of last week. This is a threshold effect and
is stated plainly: against a reference that is already declining ~13 %/week, `peak_decline` now requires an
*average* ≥ 18.9 %/week, and sustaining that for four consecutive weeks (390 → ~168 by 25 October) is a harder
requirement each week out. It is **not** a statement that the decline is less likely to be real — that
probability rose sharply this week, and it shows up in the re-centred `continued_trend` band, not in
`peak_decline`.
`continued_trend` is modal at every horizon and rises because averaging over more weeks damps single-week noise.

**DRC, deaths** — `continued_trend` **0.37 → 0.44 → 0.49 → 0.52**; aggregate change **0.63 → 0.56 → 0.51 →
0.48**, below the case figures at every horizon (0.63 ≤ 0.69; 0.56 ≤ 0.65; 0.51 ≤ 0.61; 0.48 ≤ 0.59) with every
component also ≤ its case counterpart.
`reacceleration` **0.24 → 0.18 → 0.14 → 0.12** is the largest change component at +1, but is cut from last
week's 0.31 because the composition argument reversed: intra-CTE deaths fell 13.8 % on a 12.8 % smaller admitted
cohort, so in-facility mortality per patient is flat and the fall is fewer patients, not worse counting. What
keeps it at 0.24 is that **62.9 % of confirmed deaths are still post-mortem confirmations** while Ituri's
swabbing deteriorated through the week (18.3 % unswabbed on 22 September, 25 swab failures on 23 September,
safe-burial completion 82.0 % → 60.4 %) — a resolution is a mechanical upward step.
`plateau` **0.22 → 0.26 → 0.27 → 0.28** mirrors the case logic one lag later.
`peak_decline` **0.17 → 0.12 → 0.10 → 0.08** is capped at its case counterpart at every horizon, for the reason
in §6.2c.

Nothing is set at 0.00 or 1.00.

---

## 8. Leading indicators to watch before the next run

1. **National and Ituri positivity on rising volume — the metric that settled this week's question.**
   National 18.5 % (13–19 Sep) → **13.6 %** (20–26 Sep) on throughput 365 → 415/day; Ituri 22.73 % → **16.53 %**
   on 187 → 209/day. A further fall below ~11 % nationally on ≥ 400 samples/day would confirm the decline; a
   return above ~18 % on stable volume — the level 26 September printed — would say `reacceleration` was right.
2. **Mandima and the Mambasa axis, before anything else.** 9 → **25** confirmations on 26 September (+177.8 %),
   with a pupil's death at Lalia primary school. Watch Mandima, Mambasa, Nia-Nia and Lolwa daily counts and
   whether Ituri's 26 September positivity of 26.9 % persists.
3. **The week to 4 October on the Sunday cadence.** 640 → 563 → 516 → 586 → 572 → 475 → ~390 (projected).
   Read the completed week to 27 September first: it should land at **380–416**; a value **above 440** means the
   six-day projection understated and the turn has stalled. Then for w/e 4 October: ≥ ~410 would establish
   `reacceleration`; ~310–410 `plateau`; ~270–330 `continued_trend`; ≤ ~265 would make `peak_decline` modal.
4. **North Kivu — the slow arm.** 133 → **121** cases/week (only −9.0 %, Rt proxy 0.83, halving 51 days);
   positivity 12.15 % → 9.81 % on 176 samples/day; contacts under follow-up **rising** 12 981 → 15 138 while
   confirmations fell; Butembo reporting ~10 confirmed cases/day in one health zone; 114 patients in substandard
   structures. Watch Beni, Butembo, Katwa, Mabalako, Oicha and Kalunguta, and whether the new Matanda and ITAV
   centres relieve the 98 % occupancy.
5. **The arrears/strike file, read as a reporting event first.** Beni from 21 September; Damas since
   13 September; INSP's "demotivation … linked to unpaid arrears" with "weak upward reporting of data" on 20 and
   21 September; hygiene kits stopping again on 24 September; against US$267 m + US$175 m + Canada $36 m and the
   180-day plan approved 26 September. Settlement should be expected to *raise* counts before it lowers them.
6. **Contact follow-up.** 84.5 % (21 Sep) → **74.7 %** (26 Sep), Ituri weakest at 75.7 %; ~30 000 listed against
   ~420 000 expected. A fall below ~70 % would materially raise the `plateau` and `reacceleration` weights.
7. **The community post-mortem death component and Ituri swabbing.** 127 community deaths (18.1/day) against
   75 intra-CTE (10.7/day); safe-burial completion 82.0 % → 60.4 %; 25 swab failures on 23 September. If burial
   alerts hold near 90–100/day while confirmed community deaths keep falling, the death decline is partly a
   swabbing deficit and will be restored as a step.
8. **Bed census and isolation load.** Ituri 439 → **380** (occupancy 43.3 % → 37.4 %); national isolation
   886 → **773**. These are the least reporting-dependent load indicators available; continued decline is the
   strongest possible corroboration.
9. **Vaccination reaching the second epicentre.** Bunia at **135 doses/day against a 300/day target**; North
   Kivu **not started** on 24–26 September against **36 070 identified frontline providers**. Efficacy against
   Bundibugyo remains unproven; watch doses in Ituri/North Kivu and any early BRAVO signal.
10. **Any retrospective reconciliation.** Six consecutive zero-backfill weeks. Read the next WHO external
    situation report (the newest in repo still has a 6 September data date) and Africa CDC's briefs for a
    "retrospective data reconciliation" figure **before** computing any week-over-week ratio.
11. **New geography.** 63 of 167 zones unchanged for a full week; 8 past 42 days; 14 of 63 silent for 21 days.
    Watch Sud-Ubangi (Bulu, Gwaka), Bas-Uele (still no compliant treatment or transit centre and no ambulance),
    Tshopo's health-worker cluster, and the Kigonze displacement site in Bunia.

## 9. Key uncertainties

- **The question has moved from "is the fall real" to "how fast does it flatten", and the second question is
  harder.** The positivity/throughput reversal is strong evidence on the first. It says nothing about whether
  the decline continues at −13 %/week, decays to −3 %/week, or stalls. My drift blend (0.47 / 0.35 / 0.18) is
  the single most consequential judgement in this file and is a judgement, not a measurement.
- **The alert funnel narrowed 10–13 % in the same week.** If that narrowing is surveillance fatigue rather than
  falling community signal, some of the measured decline is not incidence. This is why I do not push the blended
  drift anywhere near the observed −0.15 to −0.18/week.
- **Contact tracing at 74.7 % and falling, covering ~7 % of expected contacts, is not a configuration that
  terminates an epidemic.** A decline driven by depletion and behaviour change in mature foci while new foci
  (Mandima, Tshopo, Sud-Ubangi) open is exactly the shape that produces a long tail.
- **North Kivu and Ituri have now swapped roles twice in three weeks.** Ituri +3.1 % then −18.8 %; North Kivu
  −50.6 % then −9.0 %. Provincial reads at this granularity are unstable, and the national aggregate is their
  weighted sum on moving weights (Ituri's share of the two provinces' samples 54.5 % → 54.3 %; of national cases
  63.1 % → 61.3 %).
- **26 September is a one-day observation carrying a lot of weight in this file.** 78 cases, positivity 18.5 %,
  Mandima +177.8 %, 34 community deaths. It could be a genuine focus expansion, a clearance of a few days'
  samples, or day-of-week noise — **Saturdays in this series have run 56 (22 Aug), 96 (29 Aug), 82 (5 Sep),
  87 (12 Sep), 58 (19 Sep) and now 78**, so 78 is squarely inside the Saturday range and is *not* by itself
  anomalous. I have priced it into the discrete shock hazard rather than into the drift.
- **Death ascertainment is deteriorating in Ituri's burial pipeline while the death count falls** — 62.9 %
  post-mortem-derived, 18.3 % of bodies unswabbed on 22 September, 25 swab failures on 23 September. A fall in
  *reported* deaths remains a movement in an unknown fraction of an unknown total; the IHR EC has put the true
  epidemic at 3–4× reported.
- **No in-repo institutional source has assessed anything after 6 September.** The newest WHO external
  situation report and the newest genomic collection date both stop there. Everything after is INSP's daily
  bulletins plus news reporting graded medium confidence. The one strong corroboration is that four independent
  late-September wire and ministry tallies (7 773/3 759; 7 890/3 799 at 23 Sep; 7 946/3 833 at 24 Sep;
  **8 067/3 901 at 26 Sep**) all match the INSP series exactly at their own data dates — a marked improvement on
  last week, when the same exercise produced mutually inconsistent pairs. (The PM's UNGA remark of "more than
  3 300 deaths" on 23 September is ~500 below the series; it is a speech, not a surveillance figure, and is not
  used.)
- **My +4 horizon exceeds the defensible range identified in-repo.** The 30 July forecast-evaluation preprint
  concludes 21 days, not 28, is the longest routine operational horizon supportable by this outbreak's history,
  and separately shows official-trend extrapolation degrading sharply at phase transitions — which is exactly
  where this outbreak sits, for the third consecutive week.
- **The regime boundaries are judgement-laden and moved again this week.** The `continued_trend` band was
  re-centred from −0.055 to **−0.13**/week and widened from 0.13 to 0.16; `plateau` was redefined from "the
  decline is arrested" to "the decline flattens into a long tail or is arrested"; `peak_decline` was raised from
  "≥ 11.3 %/week sustained" to "**≥ 18.9 %/week sustained**". Readers comparing week to week must compare the
  bands, not only the probabilities: **a 0.08 `peak_decline` this week against 0.24 last week is a change of
  threshold, not a loss of confidence in the decline.**
- **No mobility data covers the forecast window** (manifest checked 2026-07-27; newest layers April 2026
  relocations, 24 May short-trip annex, 18 May PoE means), so nothing corroborates the provincial pattern
  behaviourally.
- **Recoveries and the isolation-load column in the reference CSV are unusable for 2026-09-23/24/25**
  (§1 notes 2–3), so those two secondary indicators are read from the narrative rather than the series.
- The anchor is **3 days stale** relative to `forecast_date`, and the Sunday that closes the anchor cadence
  (27 September) is not in the repository.

## 10. Self-check

- `continued_trend + any_substantial_change = 1` at all 8 (metric, horizon) cells. Verified exactly:
  cases 0.31+0.69, 0.35+0.65, 0.39+0.61, 0.41+0.59; deaths 0.37+0.63, 0.44+0.56, 0.49+0.51, 0.52+0.48.
- `any_substantial_change = plateau + peak_decline + reacceleration` at all 8 cells. Verified exactly:
  cases 0.24+0.17+0.28 = 0.69; 0.29+0.12+0.24 = 0.65; 0.31+0.10+0.20 = 0.61; 0.33+0.08+0.18 = 0.59;
  deaths 0.22+0.17+0.24 = 0.63; 0.26+0.12+0.18 = 0.56; 0.27+0.10+0.14 = 0.51; 0.28+0.08+0.12 = 0.48.
- All probabilities in [0, 1], two decimals, none equal to 0.00 or 1.00.
- Death regime-change ≤ case regime-change at every horizon (0.63 ≤ 0.69; 0.56 ≤ 0.65; 0.51 ≤ 0.61;
  0.48 ≤ 0.59), and **each component is also ≤ its case counterpart at every horizon** (§6.2c).
- **40 data rows** plus header; header matches the required schema exactly:
  `forecast_date,anchor_date,days_from_anchor,country,metric,event,horizon,horizon_date,probability`.
  `country` = `DRC` on every row; `metric` ∈ {cases, deaths}; `event` ∈ the five required values;
  `horizon` ∈ {+1, +2, +3, +4}; `horizon_date` ∈ {2026-10-04, 2026-10-11, 2026-10-18, 2026-10-25};
  `anchor_date` = 2026-09-26 on every row; `days_from_anchor` = 8 / 15 / 22 / 29.
- **No monotonicity forced.** Case `peak_decline` falls (0.17, 0.12, 0.10, 0.08) while `plateau` rises
  (0.24, 0.29, 0.31, 0.33), `reacceleration` falls (0.28, 0.24, 0.20, 0.18) and `continued_trend` rises
  (0.31, 0.35, 0.39, 0.41). The same pattern holds for deaths.
- Each cell is an **endpoint comparison** of the regime at `horizon_date` against the anchor trajectory, not a
  cumulative "emerged by +k".
- Every figure traces to a file listed in §1; all arithmetic is shown in §4, §6.1 and §6.2. The daily cumulative
  differences were checked to the unit against the INSP narrative for every day 2026-09-20 → 2026-09-26, the
  provincial weekly totals were checked against the published provincial cumulatives (Ituri 242, North Kivu 121,
  others 32, sum 395 = 8 067 − 7 672), the provincial laboratory positives were checked to equal the provincial
  confirmations exactly (Ituri 242 = 242; North Kivu 121 = 121), and the national daily sample totals were
  checked to equal the sum of their provincial parts (23 Sep: 257+162+26+4+4 = 453 ✔; 24 Sep:
  202+218+12+8+5+1 = 446 ✔; 25 Sep: 315+135+10+13+1 = 474 ✔).
