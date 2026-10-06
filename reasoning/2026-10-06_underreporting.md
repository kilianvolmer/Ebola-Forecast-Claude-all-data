# Present-state underreporting nowcast — 2026 Bundibugyo virus disease outbreak, **DR Congo only**

**forecast_date:** 2026-10-06 (pipeline runtime contract)
**Information cutoff:** 2026-10-06T00:00:00Z
**Output:** `/home/user/Ebola-Forecast-Claude-all-data/forecasts/underreporting/2026-10-06.csv`
**Previous estimate (in-repo, compared against and recalibrated, not copied):**
`reasoning/2026-09-29_underreporting.md` + `forecasts/underreporting/2026-09-29.csv`
(no `prior_forecasts/` mount this run)

This is a **present-state nowcast keyed to `anchor_date`** of the *permanent* undercount — the share of
true BDBV cases (by symptom onset) and true BDBV deaths (by date of death) up to `anchor_date` that is
**never** reported as a confirmed case / confirmed death, *including* reports that arrive after the
anchor. Reports still pending are **not** underreporting here; reporting delay is the separate
late-reporting task. It is **not** a +1..+4 forecast of counts, regime or spillover, and it has **no**
horizon columns. `country` = `DRC`; other countries enter only through the spillover forecast.

---

## 1. Sources actually read this run (all in-repo)

| File | Used for |
|---|---|
| `data/processed/DRC_numerical_data_daily.csv` | DRC daily cumulative confirmed cases / deaths / recoveries / suspects. Series now runs to **2026-10-02 (8,442 / 4,080)**. **Recoveries are repaired and populated every day to 2026-10-02 (2,213)** — the 23–26 September blanks of last week have been backfilled (26 Sep = 2,070). Suspected-case column still frozen at 2026-08-04 (270), suspected-death column at 2026-07-11 (91), suspects-under-investigation at 2026-08-04 (13,393). |
| `data/processed/DRC_numerical_data_daily_metadata.json` | Provenance (INRB-UMIE/BDBV2026-Data mirror of INSP sitreps). GitHub `latest_date` for cases, deaths, recoveries and suspects-in-isolation all **2026-10-02** (8,442 / 4,080 / 2,213 / 846), i.e. the series is now carried by the GitHub source rather than by a fallback at the anchor. `insp_fallback` recorded for **2026-10-01** (SitRep **N°141**, `https://insp.cd/sitrep-n141-mve-bdbv-01-10-2026/`), supplying only the two confirmed-count indicators. |
| `data/spread-summaries/spread_summary.json` | National record with the INSP daily narratives **N°136–N°141** (27 September – 2 October), each giving the day's new confirmed cases, the community/intra-CTE split of the day's confirmed deaths, the provincial origin of cases and the day's national laboratory throughput; provincial records (Ituri, North Kivu, Haut-Uélé, Tshopo, Bas-Uélé, Sud Ubangi) with provincial laboratory positives/samples; zone records (Bunia, Rwampara, Nizi, Mongbwalu, Mandima, Komanda, Lita, Mangala, Nyankunde, Bambu, Katwa, Beni, Butembo, Oicha, Kyondo, Masereka, **Alimbongo** …). **No WHO external situation report 20 is present**; report 19 (data as of 20 September) is still the latest WHO weekly, i.e. 12 days stale at the anchor. |
| `data/npi-summaries/npi_summary.json` | Daily national alert cascade 27 September – 2 October; national laboratory samples/positives per day; Ituri safe-burial alerts, burials carried out, bodies swabbed and swab failures; North Kivu safe-burial/swab entries; national contact follow-up; North Kivu community-alert notification against a **revised 650/day** expectation; North Kivu IPC rings and household decontamination; point-of-entry traveller volumes, screening and alert yield; Bas-Uélé and Tshopo death alerts and morgue swabs. |
| `data/context-summaries/context_summary.json` | Surveillance/data-quality, health-system and access records to 2 October: the **post-mortem-detection record** (share of validated suspects that are deaths; community share of confirmed deaths; explicit statement that post-mortem-dominant detection "points to continuing under-ascertainment of living cases"); national and provincial contact-follow-up splits to 2 October; North Kivu patients **outside the standards-compliant network 32.0% (26 Sep) → 28.9% (30 Sep) → 29.2% (1 Oct) → 28.3% (2 Oct)**; the national laboratory-positivity series; alert-verification commentary including the **30 September collapse to 57.9%**; health-worker infections; bodies intercepted at points of control; Bas-Uélé still without a standards-compliant treatment centre and now out of diesel. |
| `data/pharma-summaries/pharma_summary.json` | Case-management capacity 30 September – 2 October: Ituri 378–398 patients in isolation at 37.2–39.2% bed occupancy with 27–31 patients in critical condition; national 842–869 patients in isolation/CTE; the persisting absence of standards-compliant CTEs in Bas-Uélé and at Pawa/Wamba (Haut-Uélé); vaccination records including a **temporary Ervebo stock-out that halted vaccination in Ituri on 30 September** and Bas-Uélé at 1,147 vaccinated (8.7% of its provincial target) on 2 October. |
| `data/web_research/flexible_summary.json` | External benchmarks. **This file was not refreshed this cycle** (latest `date_accessed` anywhere in it is **2026-09-29**), so every benchmark is carried forward unchanged: WHO Secretariat IHR EC **"3 to 4 times larger"** with mortality used as the growth indicator "given higher relative ascertainment of fatal outcomes" (assessment period 17 May – 12 Aug, report 28 Aug, `confidence: high`); its contact indicators (~13 listed contacts per case, ~20% of cases found through listed contacts, ~40% ever linked to a chain); pooled meta-analysed BDBV CFR **32.8% (25.8–40.2)** (Sigfrid et al., EClinicalMedicine, 3 Sep); EID early release (16 Sep) 2007 Uganda reanalysis — adjusted CFR **31.4% (21.8–42.8) pre-** and **25.1% (16.3–34.6) post-intervention**, case under-ascertainment ≈**15% (2.7–31.7%)**; scoping-review band **25–51%**; mortality-surveillance yield benchmark (2025 Sudan virus outbreak, Uganda; *J Epidemiol Glob Health*, 21 Sep): **3 of 14 cases (21.4%)** found through death-alert investigation; the open-source nowcast records still carry **no numerical nowcast output** for this outbreak. |
| `data/web_research/other_findings_summary.json` | **Not refreshed this cycle** (latest `date_accessed` 2026-09-29). Level benchmark record still ends **2026-09-02**: Africa CDC via AP/ABC (2 Sep) "three times the recorded figure"; 21 Aug "only 30 to 40 percent of cases have been detected"; WHO 2–4× / "more than double". Contact-tracing-coverage record still ends **2026-09-24** and still carries **Al Jazeera (25 Sep) citing WHO: ~420,000 contacts should be expected but only ~30,000 are listed (~7%)**. |
| `data/web_research/effectiveness_summary.json`, `data/web_research/acceptance_summary.json` | **Neither refreshed this cycle** (latest `date_accessed` 2026-09-29; acceptance records end 2026-09-28). Carried forward: ministry 78.3% / Actualité.cd 79.2% contact coverage; the two-speed divergence; Ervebo frontline vaccination at 135/day against a 300/day target with protection against BDBV unproven; the fatal Beni burial clash (24 Sep); the Butembo killing after a radio appeal (28 Sep); abscondments from suspected-case structures at Mutwanga (26 Sep). |
| `data/processed/README_bdbv2026_mobility_data.md` | Mobility mirror **unchanged** (manifest `checked_at` 2026-07-27; review date 2026-09-17, snapshot unchanged since): OSRM 519×519 static matrices; IDP matrices end 2025-12-22; Flowminder April 2026 matrices; 7 Uganda-bound PoEs. Structural, not observational — supports the *where* of under-observation but cannot quantify a reporting rate. |

Applied external benchmarks are labelled where they appear (§3, §4, §5) and treated as uncertain. No
remembered or off-repo numbers are used. Operational biological/clinical detail in any source was not
read into this analysis; only population-level surveillance quantities are used.

**Material fact about the evidence base this week:** all four `data/web_research/` files stopped at
`date_accessed` 2026-09-29. **Every external benchmark is therefore exactly as stale as last week plus
seven days**, and all genuinely new information in this run is the INSP/national daily reporting of
27 September – 2 October reflected in the spread, NPI, context and pharma summaries. The movement in
this week's estimate is driven entirely by those field indicators.

---

## 2. Frame and anchor

**`anchor_date` = 2026-10-02** — the latest date in `DRC_numerical_data_daily.csv` on or before the
2026-10-06T00:00:00Z cutoff on which cumulative confirmed cases or deaths are reported. (This matches
the derived frame supplied in the runtime contract; verified directly against the CSV, whose last row
is `DRC,2026-10-02,8442,4080,2213,,,846,`.)

**Anchor values:** **8,442 cumulative confirmed cases** and **4,080 confirmed deaths**
(crude case fatality **48.33%**), from **INSP situation report N°141 for the reporting day of
2 October 2026** (66 new confirmed cases, of which 22 community deaths confirmed by post-mortem swab,
plus 16 intra-CTE confirmed deaths = 38 confirmed deaths of the day).

**Series-quality reconciliation — the CSV and the INSP narratives agree exactly on every day of the
anchor week, and the laboratory series reproduces the case series independently.**

| Date | SitRep | New confirmed cases | Community deaths | Intra-CTE deaths | Deaths of day | CSV cumulative | National samples / positives |
|---|---|---|---|---|---|---|---|
| 27 Sep | N°136 | 49 | 18 | 5 | 23 | 8,116 / 3,924 | 270 / 49 |
| 28 Sep | N°137 | 55 | 17 | 13 | 30 | 8,171 / 3,954 | 380 / 55 |
| 29 Sep | N°138 | 53 | 22 | 6 | 28 | 8,224 / 3,982 | 328 / 53 |
| 30 Sep | N°139 | 76 | 28 | 8 | 36 | 8,300 / 4,018 | 474 / 76 |
| 1 Oct | N°140 | 76 | 19 | 5 | 24 | 8,376 / 4,042 | 452 / 76 |
| 2 Oct | N°141 | 66 | 22 | 16 | 38 | **8,442 / 4,080** | 323 / 66 |

Summation checks, all done by hand:
* Cases 49+55+53+76+76+66 = **375**; 8,067 + 375 = **8,442** ✓
* Deaths 23+30+28+36+24+38 = **179**; 3,901 + 179 = **4,080** ✓
* Community 18+17+22+28+19+22 = **126**; intra-CTE 5+13+6+8+5+16 = **53**; 126+53 = **179** ✓
* Laboratory positives 49+55+53+76+76+66 = **375**, identical to the case increments ✓
* Provincial decomposition of the 375: Ituri 27+36+32+43+49+28 = **215**; North Kivu 18+12+17+31+23+33 = **134**; Haut-Uélé 4+5+4+2+3+3 = **21**; Tshopo 0+2+0+0+1+2 = **5**. 215+134+21+5 = **375** ✓
* Provincial cumulatives: Ituri 6,155 + 215 = **6,370** ✓ (N°141 states 6,370 / 2,933); North Kivu 1,523 + 134 = **1,657** ✓ (N°141 states 1,657 / 979)

So the case series, the narrative series, the provincial series and the laboratory series are
mutually consistent across the whole anchor week — a stronger four-way check than was available last
week.

**Where in-repo sources disagree (rule: WHO / national institute over aggregators).**
* **Counts.** INSP is used because it alone reaches the anchor. **WHO external situation report 19
  (data as of 20 September) gives 7,733 / 3,732, identical to the CSV row for 20 September.** There is
  no WHO report 20 in the repo, so WHO's weekly process indicators (alert verification, timely
  isolation, IPC scores, 21-day geography) are **12 days stale at the anchor** and are used only as
  level references, not as trend.
* **Level benchmark.** The **WHO Secretariat's 3–4× triangulation** (`confidence: high`) continues to
  govern over **Africa CDC's 30–40% detected** (wire-quoted, `confidence: med`). They intersect on
  0.300–0.333 and Africa CDC's 2 September restatement lands at 0.333. Both are unchanged this cycle.
* **Expected true CFR.** Three literature benchmarks conflict (pooled 32.8%; adjusted 31.4%/25.1%;
  band 25–51%). None is WHO/MoH, so none takes authority precedence; they are triangulated in §3.
* **Health-worker CFR.** Two in-repo series disagree: WHO's frontline-personnel cohort **47/167 =
  28.14%** (data as of 13 Sep, carried forward) and Africa CDC's continental health-worker tally
  **49 deaths / 266 DRC infections = 18.42%** at 1 October. The Africa CDC death count is explicitly
  described as having "remained unchanged at 49" while infections rose by 12 in two days, so its
  denominator has moved and its numerator has not — a censoring artefact. I use **28.14%** as the
  cohort reference and record 18.42% only as an extreme lower bound on the expected CFR.
* **Contact-tracing coverage** remains four unreconciled measures, never averaged: (a) share of
  *expected* contacts ever identified (**~7%**, WHO via Al Jazeera 25 Sep, unchanged and stale);
  (b) share of *listed* contacts seen (INSP **79.1%** over 28 Sep – 2 Oct); (c) *depth* of listing
  (**3.868** contacts per case at the anchor against WHO's own note of 13); (d) share of cases arising
  outside monitored contacts (WHO IHR EC: ~20% found through listed contacts, ~40% ever linked).
* **North Kivu bed denominators are again not comparable week-on-week**: standards-compliant capacity
  moved 354 (30 Sep) → ~430 (1 Oct) → ~414 (2 Oct) on the reported occupancy arithmetic. The level
  indicator that *is* comparable is the share of hospitalised patients outside the normed network:
  **32.0% (26 Sep) → 28.9% (30 Sep) → 29.2% (1 Oct) → 28.3% (2 Oct)**.
* **North Kivu's community-alert expectation was revised from 450/day to 650/day**, so this week's
  percentages (20.6%–81.1%) are not comparable with last week's against 450. In absolute terms the
  province notified roughly 134–527 community alerts/day against 79–214 a week earlier, which is the
  comparable reading and is favourable.

---

## 3. Shared CFR structure (input to both metrics)

**Observed at the anchor (2026-10-02).**

1. **Crude CFR:** 4,080 / 8,442. 8,442 × 0.48 = 4,052.16; 4,080 − 4,052.16 = 27.84;
   27.84 / 8,442 = 0.003298 ⇒ **0.483298 → 48.33%** (48.36% at the previous anchor).
2. **Resolved-outcome CFR:** deaths 4,080, recoveries 2,213 ⇒ resolved 6,293.
   6,293 × 0.6483 = 4,079.8 ⇒ **64.83%**, down from 65.95%. Resolution completeness
   6,293 / 8,442 = **74.54%** (8,442 × 0.7454 = 6,292.6), up from 73.27%; cases with no recorded
   outcome 8,442 − 6,293 = **2,149 (25.46%)**, down from 26.73%.
3. **Deaths added per case added since the previous anchor:** cases 8,067 → 8,442 = **+375**;
   deaths 3,901 → 4,080 = **+179**; 179 / 375 = **47.73%** (375 × 0.4773 = 179.0), against 49.67% a
   week ago. Daily rates: confirmations 56.43 → **62.50/day (+10.8%)**; confirmed deaths 28.86 →
   **29.83/day (+3.4%)**. **Both re-accelerated and cases re-accelerated three times faster than
   deaths** — the reverse of the previous week's picture.
4. **Provincial and zone CFRs at the anchor (INSP tables, 2 October):** Ituri
   **6,370 / 2,933 = 46.04%** (6,370 × 0.4604 = 2,932.7); North Kivu **1,657 / 979 = 59.08%**
   (1,657 × 0.5908 = 978.9); best-ascertained large zones **Bunia 1,759 / 574 = 32.63%**,
   **Rwampara 1,104 / 376 = 34.06%**, **Nizi 784 / 281 = 35.84%**; worst
   **Beni 376 / 252 = 67.02%**, **Katwa 579 / 362 = 62.52%**, **Butembo 272 / 174 = 63.97%**.
   Ituri + North Kivu = 8,027 of 8,442 = **95.08%** of the caseload.

**Censoring-adjusted CFR among *reported* cases (φ_r).** Deaths resolve faster than recoveries, so
48.33% is biased low and 64.83% biased high. With a ~10-day lag from confirmation to death
registration (cases on 22 September = 7,820):

* 10-day lag: 4,080 / 7,820 → 7,820 × 0.5217 = 4,079.7 ⇒ **0.52170**
* 7-day lag: cases(25 Sep) = 7,989 ⇒ 7,989 × 0.5107 = 4,079.9 ⇒ **0.51070**
* 12-day lag: cases(20 Sep) = 7,733 ⇒ 7,733 × 0.5276 = 4,079.9 ⇒ **0.52760**
* 14-day lag: cases(18 Sep) = 7,614 ⇒ 7,614 × 0.5358 = 4,079.6 ⇒ **0.53580**

→ **φ_r ≈ 0.522 central, defensible range [0.511, 0.536]** — essentially unchanged from last week's
0.522 despite the re-acceleration, because the lagged denominator moved almost exactly in proportion.
**This is the allowance for deaths among recent cases that have not yet occurred or been reported** —
it is what keeps delay from being read as underreporting.

**Expected/true CFR (φ_t) — labelled external benchmarks, all in-repo, all uncertain, all unchanged
this cycle:** adjusted **31.4% / 25.1%** (EID 2007 reanalysis); pooled **32.8% (25.8–40.2)**
(EClinicalMedicine evidence map); band **25–51%** (scoping review); best-ascertained in-repo
subgroup, WHO frontline health personnel, **47 / 167 = 28.14%** (data as of 13 September, carried
forward, used as a level not a trend); best-ascertained geographies **Bunia 32.63%**,
**Rwampara 34.06%**, **Nizi 35.84%**; extreme lower bound, Africa CDC health-worker tally
**49 / 266 = 18.42%** (numerator frozen, so discounted).

**Chosen φ_t = 0.38 central, 0.28–0.50 — held unchanged for a third week.** The two movements this
week again roughly cancel: care access at the growth focus improved further (North Kivu patients
outside the normed network 32.0% → **28.3%**, standards-compliant capacity up again), which argues for
a lower true CFR; but **70.39% of confirmed deaths in the anchor week occurred outside treatment
centres** (62.87% the week before), there is still **no licensed BDBV therapeutic**, a **temporary
Ervebo stock-out halted Ituri vaccination on 30 September**, and protection against Bundibugyo is
unproven in every in-repo source. The three best-ascertained zone CFRs also drifted *up* slightly
(Bunia 32.00 → 32.63, Rwampara 33.67 → 34.06). φ_t = 0.38 sits inside the 25–51% band and above the
adjusted and pooled points, which is where a setting materially worse than the 2007 comparator belongs.

**Ratio of death- to case-reporting rates, r_D / r_C = φ_r / φ_t** (the censoring factor cancels,
because it applies to the reported and the true series alike):

| Reference for φ_t | Arithmetic | r_D / r_C |
|---|---|---|
| Scoping-review upper limit 0.50 | 0.522 / 0.50 | **1.04** |
| Meta-analysis CI upper 0.402 | 0.522 / 0.402 | **1.30** |
| **Chosen φ_t 0.38** | 0.522 / 0.38 | **1.37** |
| Best-ascertained large zone (Bunia), crude-to-crude | 0.48330 / 0.32632 | **1.48** |
| Meta-analysis pooled point 0.328 | 0.522 / 0.328 | **1.59** |
| EID adjusted, pre-intervention 0.314 | 0.522 / 0.314 | **1.66** |
| WHO frontline-worker cohort (13 Sep), crude-to-crude | 0.48330 / 0.28144 | **1.72** |
| EID adjusted, post-intervention 0.251 | 0.522 / 0.251 | **2.08** |
| Africa CDC health-worker tally (frozen numerator) | 0.48330 / 0.18421 | *2.62 (discounted)* |

→ **r_D / r_C ≈ 1.37 central, 1.04–1.80 range** (unchanged, since both φ_r and φ_t are unchanged).
Direction: **deaths remain better ascertained than cases**, corroborated institutionally by the WHO
Secretariat's IHR EC assessment, which uses mortality rather than cases as its growth indicator
"given higher relative ascertainment of fatal outcomes" and whose case-based Rt (1.24) is described as
understating true transmission while its mortality-based Rt is 1.55. The ratio is deliberately kept
*below* the zone- and cohort-derived values (1.48–1.72) because health workers and Bunia residents get
earlier and better care, a caveat the in-repo literature states itself.

---

## 4. DRC — cases

**Level anchors (labelled external benchmarks, all in-repo; none updated this cycle).**

1. **WHO Secretariat, second IHR EC meeting report** (meeting 18 Aug, report 28 Aug; assessment
   period 17 May – 12 Aug), `confidence: high`: "the true size of the epidemic is **3 to 4 times
   larger** than reflected by surveillance data" ⇒ reporting_rate **0.250–0.333**.
2. **Africa CDC via AP/ABC News, 2 September**, `confidence: med`: true cases "may be **three times**
   the recorded figure" ⇒ **0.333**.
3. **Africa CDC (Yap Boum) via AP, 21 August**, `confidence: med`: "only **30 to 40 percent** of cases
   have been detected" ⇒ **0.300–0.400**.
4. **WHO, 22–25 July**, `confidence: med`: two to four times / "more than double" ⇒ **0.250–0.500**.

(1) and (3) intersect on **0.300–0.333**; (2) lands at **0.333**. The consensus point remains **3×**.
The governing source (1) now has a data cut **51 days** before the anchor, over which reported cases
rose from roughly 4,660 (12 Aug) to 8,442 (**+81%**).

**Signals pointing UP (better ascertainment), measured over 27 September – 2 October.**

| Signal | Arithmetic at the anchor week | Direction, magnitude |
|---|---|---|
| **Alert volume rose and investigation of validated suspects reached near-completeness** | Alerts 1,812+2,621+1,971+2,688+2,402+2,493 = **13,987** over six days = **2,331.2/day**, against 14,782/7 = 2,111.7/day (**+10.4%**). Validated suspects **2,381**, of which investigated 283+416+334+407+514+405 = **2,359 = 99.08%** (2,381 × 0.9908 = 2,359.1), against 96.94% last week; three of the six days at 100% | Up, moderate |
| **Timely transfer of investigated suspects improved for a second week** | Transferred 115+241+218+213+255+207 = **1,249** of 2,359 investigated = **52.95%** (2,359 × 0.5295 = 1,249.1), against 51.09%. Still only about half, and WHO's own 24-hour measure (35.0%, data to 20 Sep) is stale | Up, small |
| **Care capacity at the growth focus kept improving** | North Kivu patients outside the standards-compliant network **32.0% (26 Sep) → 28.9% (30) → 29.2% (1 Oct) → 28.3% (2 Oct)**; standards-compliant capacity 354 → ~414–430 beds; Ituri 378–398 patients in isolation at 37.2–39.2% occupancy of 1,015 beds | Up, moderate |
| **North Kivu community-alert notification rose in absolute terms** | 134 (26 Sep), ~259, ~277, **256 (1 Oct)**, **466 (2 Oct)** against a **revised 650/day** expectation, versus 79–214/day against 450 a week earlier | Up, moderate (percentages not comparable) |
| **Outcome recording repaired and improving** | Recoveries now published every day to the anchor (2,213); resolution completeness **73.27% → 74.54%**; resolved-outcome CFR **65.95% → 64.83%** | Up, small (data quality) |
| **Geographic expansion nearly stalled** | Only **one** newly affected health zone in the week (Alimbongo, North Kivu, 2 Oct); **64 of 167 zones (38.3%)** in seven provinces and 246 of 3,104 health areas (7.9%) affected since the start | Up, small |
| **Point-of-entry network remains fully functional** | All strategic points of entry and control carried **100% functional** in the three reporting provinces; **268,489 travellers** on 2 October with **97.0% screened** | Up, small |

**Signals pointing DOWN (worse ascertainment).**

| Signal | Arithmetic / value at or near the anchor | Direction, magnitude |
|---|---|---|
| **Test positivity rose on *less* testing — last week's decisive upgrade signal reversed** | National positives/samples 375 / 2,227 = **16.84%** (2,227 × 0.1684 = 375.0) against **13.61%** last week, on throughput **371.2/day against 414.6/day (−10.5%)**. Ituri **215 / 1,183 = 18.17%** against 16.53%, throughput 197.2/day against 209.1 (**−5.7%**). North Kivu **134 / 861 = 15.56%** against 9.81%, throughput 143.5/day against 176.1 (**−18.5%**). Meanwhile reported cases rose **+10.8%/day** | **Down, strong.** Rising positivity + falling throughput + rising reported incidence is the signature of detection falling behind transmission — the exact mirror image of the configuration that justified last week's upgrade |
| **Detection has become post-mortem-dominant** | Community share of confirmed deaths **126 / 179 = 70.39%** (179 × 0.7039 = 126.0) against **62.87%**; share of all validated suspects that were deaths **28.7% (30 Sep), 128/514 = 24.9% (1 Oct), 115/405 = 28.4% (2 Oct)**. `context_summary.json` states this explicitly: many infections are "detected post-mortem rather than during illness, which limits opportunities for isolation and care and points to continuing under-ascertainment of living cases" | **Down, strong**, and it is a *case*-specific signal: a case first found as a corpse was by definition never found while alive |
| **Contact follow-up flat nationally and collapsed in the highest-CFR province** | Seen/to-follow 24,717/30,159 (28 Sep), 24,206/30,751 (29), 26,089/32,363 (30), 25,277/31,092 (1 Oct), 23,876/32,654 (2 Oct) ⇒ **124,165 / 157,019 = 79.08%** (157,019 × 0.7908 = 124,170), with 27 September reported as 75.9% without absolutes; against **79.96%** last week. **North Kivu fell to 60.2% (8,793 / 14,595) on 2 October** — "almost two in five contacts went unseen in the province with the highest case fatality". Ituri 82.9% (12,660/15,275) | **Down, strong** |
| **The contact-identification gap is unchanged and still the worst measured** | WHO via Al Jazeera (25 Sep, carried forward): ~**420,000** expected contacts against ~**30,000** listed (~7%). At the anchor, contacts under follow-up **32,654 for 8,442 cases = 3.868 per case** (8,442 × 3.868 = 32,654), against WHO's own note of **13 per case**. Flat (3.847 → 3.868) — no progress | **Down, strong but stale** |
| **Alert verification fell back on a one-day collapse** | Verified 1,779+2,539+1,971+1,556+2,393+2,492 = **12,730 / 13,987 = 91.01%** (13,987 × 0.9101 = 12,728.6), against **96.50%**. The fall is entirely **30 September, when only 1,556 of 2,688 alerts (57.9%) were verified** — the lowest share of the series, leaving over a thousand alerts unverified in a day. Excluding that day the week runs at 11,174 / 11,299 = **98.89%** | Down, moderate — a one-day system failure, not a trend, but an unverified alert is a potentially missed case |
| **Case origin remains the structural gap** | WHO IHR EC (12 Aug data): ~**20%** of cases identified through follow-up of listed contacts, only ~**40%** ever linked to a chain; Al Jazeera/Africa CDC (2 Sep): up to **80%** of new cases outside known contacts. Neither re-measured since | **Down, strong but stale** |
| **Care-seeking outside the system is still visible** | Tshopo had to decontaminate **a church, a reflexology centre (case 45) and the Kawaki clinic (case 44)** after confirmed cases presented there; a validated point-of-entry alert **refused transfer at Mankoko 2 (Mambasa) on 2 October**, so only six of Ituri's seven validated PoE alerts were transferred (85.7%); Bas-Uélé reports **strong persisting resistance to swabbing at Bomea (Buta)** | Down, moderate |
| **Newly affected and under-supported provinces still cannot detect or treat** | **Bas-Uélé** still has no standards-compliant treatment centre and no ambulance; its 16 suspected patients are held in **non-compliant transit centres** at Poko, Ganga, Limba and Buta; chlorine down to 25 kg and **diesel out of stock altogether** (1 Oct). **Pawa and Wamba (Haut-Uélé)** still have no standards-compliant treatment centre. North Kivu point-of-entry reporting completeness fell to **81.0% (17 of 21)** on 2 October | Down, moderate |
| **IPC quality remains poor where transmission is growing** | North Kivu: rings opened 15 of 25 (60.0%) and only **7 of 30 identified households decontaminated (23.3%)** on 2 October; 20 of 27 rings and 7 of 27 households (25.9%) on 28 September; **no household received an IPC kit**; four Butembo scorecard assessments returned a mean of **42%**. WHO's 202-facility assessment (mean 39.5%) is stale | Down, moderate |
| **Health-worker infections accelerating, and the indicator went unreported at the anchor** | Africa CDC: **254 DRC health workers infected (27 and 29 Sep) → 266 (1 Oct)** — 12 in two reporting days — while cumulative health-worker deaths stayed frozen at 49; **the indicator was not reported at all in national situation report N°141 of 2 October** | Down, small (nosocomial amplification plus a reporting gap) |
| **Analysis-base defects persist** | Suspected-case counter frozen at **270 since 4 August**, suspected-death counter at **91 since 11 July**, suspects-under-investigation at **13,393 since 4 August**; North Kivu's standards-compliant bed denominator moved twice inside the week; North Kivu's community-alert expectation was revised 450 → 650 mid-series | Down (documentation / comparability) |
| **Acceptance and security evidence frozen** | `acceptance_summary.json` was not refreshed; the last records are the **fatal Beni burial clash (24 Sep)** and the **Butembo killing after a radio appeal (28 Sep)**. INSP still records resistance at Bambu, Rwampara, Mangala, Fataki and Nizi (Ituri) and refusals in North Kivu and Haut-Uélé through 2 October | Down (unquantified, not separately priced) |

**Signals the permitted evidence does not let me assess.** No serosurvey of the affected population
exists anywhere in the repo, so the asymptomatic/subclinical fraction is unmeasured and "true cases"
here means *true symptomatic infections meeting the case definition*, not true infections. No
capture–recapture or line-list-completeness study for the 2026 outbreak exists in the repo. No
in-repo source quantifies what share of any provincial case trend is real transmission change versus
changed detection. There is **no WHO external situation report 20**, so WHO's independent weekly
verification, timely-isolation, IPC and 21-day-geography indicators could not be updated at all. The
open-source nowcast records still carry **no numerical output** for this outbreak, so no independent
model check was possible.

**Chosen distribution — DRC cases `reporting_rate`:** median **0.320**, 50% CI **[0.275, 0.371]**,
90% CI **[0.205, 0.480]** → factor median **3.13×**, 90% **2.08×–4.88×**.

*Construction.* The median sits just **below the 3× consensus point** (0.333) on which the WHO
Secretariat's upper bound, Africa CDC's 2 September restatement and the upper end of Africa CDC's
21 August band converge. It moves **down by 0.010** from last week's 0.330, which **exactly reverses
last week's upgrade**, because the single measured signal that justified that upgrade has reversed:
Ituri positivity went 16.53% → **18.17%** on **5.7% fewer** tests per day and North Kivu
9.81% → **15.56%** on **18.5% fewer**, while reported cases *re-accelerated* +10.8%/day. Last week the
same pair moved the other way and was read as a real transmission decline; that reading did not
survive a week. Two further case-specific signals pushed the same way: the community share of
confirmed deaths jumped 62.87% → **70.39%**, so the system is increasingly finding people only after
they die, and North Kivu's follow-up of listed contacts collapsed to **60.2%** in the province with the
highest provincial CFR (59.08%). Against that, the alert cascade genuinely improved (volume +10.4%,
investigation 99.08%, transfers 52.95%) and care access at the growth focus improved again, which is
why the median is *not* moved below 0.320: those gains measure how well alerts already raised are
processed, not whether cases enter the alert stream at all.

*Intervals.* The 50% interval **[0.275, 0.371]** spans the interior of the WHO 3–4× band and reaches
into the upper half of Africa CDC's 30–40%. The lower tail carries the WHO 4× bound together with the
~7%-of-expected-contacts and ~20%-of-cases-found-through-contacts readings and the possibility that
the post-mortem-dominant detection pattern implies a much larger living-case gap; the upper tail
(hi90 = 0.480 ≈ 2.08×) carries the "more than double" reading of the July WHO statement combined with
the near-stalled geographic expansion, the improved alert cascade and the improved care access.
90% width in rate space **0.275**, identical to last week — the two most diagnostic field signals
flipped again, so the week delivered a level change but no net gain in information.

**Implied true cumulative cases (context only):** 8,442 / 0.320 = **≈26,380**
(50%: 22,760–30,700; 90%: 17,590–41,180).
Arithmetic: 0.320 × 26,381 = 8,441.9; 0.371 × 22,755 = 8,442.1; 0.275 × 30,698 = 8,442.0;
0.480 × 17,588 = 8,442.2; 0.205 × 41,180 = 8,441.9.

---

## 5. DRC — deaths

| Signal | Arithmetic / value | Direction, magnitude |
|---|---|---|
| **Ituri post-mortem swab coverage of burial alerts fell again** | Swabbed/alerted: 58/82 (28 Sep), 55/82 (29), 55/76 (30), 63/92 (1 Oct), 38/69 (2 Oct) ⇒ **269 / 401 = 67.08%** (401 × 0.6708 = 269.0), against **69.75%** last week. Safe burials actually carried out 58+60+54+57+49 = **278 / 401 = 69.33%**, against 72.69%. Explicit failures: **27 bodies unswabbed on 1 October** and **10 on 2 October**, "for lack of inputs and of teams at Mandima or following refusals by families", with burial teams lacking transport at Kilo, Nia-Nia, Mandima, Damas and Fataki. **No Ituri burial figures were published for 25, 26 or 27 September** | **Down, moderate** — and this is the mechanism that maps most directly to community capture |
| **North Kivu's death channel stayed strong where measured, but its publication became patchy** | 43 of 45 burial alerts swabbed (**95.6%**) on 30 September and **51 of 51 (100%)** on 2 October; but **only 38 of 56 safe burials were carried out (67.9%) on 28 September**, and no alert denominators were published for 27, 29 September or 1 October (39 and 61 burials carried out, 45 bodies swabbed on 29 Sep). Last week the province reported a comparable 300/305 = 98.36% | Up on the days measured; **down on comparability** — a like-for-like weekly combined swab rate cannot be computed this week |
| **Combined swab coverage on the one fully-reported day** | 2 October: Ituri 38/69, North Kivu 51/51, Haut-Uélé 6/7, Bas-Uélé 2/3 ⇒ **97 / 130 = 74.62%** (130 × 0.7462 = 97.0), against a 7-day combined 81.42% last week. Still an upper-bound-style indicator, since deaths never alerted are invisible to it | Down, moderate |
| **Community-death share rose sharply, and the decomposition is adverse on both legs** | INSP daily community/total confirmed deaths, 27 Sep – 2 Oct: 18/23, 17/30, 22/28, 28/36, 19/24, 22/38 ⇒ **126 / 179 = 70.39%**, against **62.87%**. Decomposed: community confirmed deaths **18.14 → 21.00/day (+15.8%)** *and* deaths inside treatment centres **10.71 → 8.83/day (−17.6%)**. Unlike last week, the share rose because community deaths rose **and** CTE deaths fell — both legs adverse. Two-week smoothed share (20 Sep – 2 Oct) = 253/381 = **66.40%** | **Down, strong** |
| **Care capacity at the growth focus improved — the funnel's "capture inside" assumption is better earned** | North Kivu patients outside the standards-compliant network **32.0% → 28.3%**; standards-compliant capacity 354 → ~414–430 beds; Ituri at 37.2–39.2% occupancy of 1,015 beds | **Up, moderate** |
| **Mortality surveillance remains a productive, functioning stream** | Roughly **one validated suspect in four** was a death (28.7% on 30 Sep, 24.9% on 1 Oct, 28.4% on 2 Oct); Haut-Uélé acted on 6 of 7 burial alerts with 6 swabs on 2 October; Tshopo swabbed 4 of 6 bodies admitted to its morgues on 1 October; Ituri intercepted and swabbed a body at Foner Mambasa (30 Sep) and took an intercepted body at Dele (Rwampara) to the morgue for swabbing (1 Oct) | Up, moderate — and the in-repo 2025 Sudan virus benchmark (3 of 14 cases, **21.4%**, found by death alert) supports treating the death channel as a genuinely separate, comparatively productive stream |
| **Burials outright not performed in the peripheral provinces** | Bas-Uélé carried out **no safe and dignified burial at all** on 30 September or 1 October despite five then three bodies, and none on 2 October despite three death alerts (two swabbed); Haut-Uélé managed only three of five burial alerts on one day for resistance | Down, small but structural |
| **Acceptance and security at the burial interface** | Resistance named as a direct cause of unswabbed bodies at Mangala, Fataki (30 Sep) and Nizi (1 Oct); a family had to be stopped by the security pillar from **recovering the body of a confirmed case by force at the Beni general referral hospital morgue (1 Oct)**; strong resistance to swabbing at Bomea (Buta). The 24 September Beni burial clash and the 28 September Butembo killing remain the latest items in `acceptance_summary.json` | Down, moderate |
| **Probable deaths excluded from confirmed counts** | The national cumulative *suspected deaths* series has been **frozen at 91 since 11 July**; INSP's standing footnote since 25 May that "deaths among confirmed cases are underestimated because diagnostic confirmation is late" is unretracted | Down |
| **CFR structure (§3)** | r_D / r_C ≈ **1.37** (1.04–1.80); WHO's own IHR EC assessment treats deaths as the **more reliably ascertained** stream | Deaths better ascertained than cases, moderately |

**Bottom-up funnel, recalibrated to the observed community share.** Let s = true share of deaths
occurring outside designated treatment/transit centres, c = capture there, capture inside = 0.95.
Then r_D = s·c + 0.95(1−s), and the *observed* share outside, s·c / r_D, must equal the measured
community share.

*Starting point.* Last week's chosen point was r_D = 0.455 at an observed share of 0.6287:
s·c = 0.6287 × 0.455 = **0.2860585**; 0.95(1−s) = 0.3713 × 0.455 = **0.1689415**
⇒ 1−s = 0.1689415 / 0.95 = **0.1778332** ⇒ **s = 0.8221668**;
c = 0.2860585 / 0.8221668 = **0.347933** (check 0.8221668 × 0.347933 = 0.286058 ✓).

*On the 7-day share, 0.7039:* 0.7039 / 0.2961 = **2.37724** ⇒ s·c = 2.37724 × 0.95 (1−s) =
**2.258378 (1−s)**.
* **(a) Holding c = 0.347933:** s(0.347933 + 2.258378) = 2.258378 ⇒ s = 2.258378 / 2.606311 =
  **0.866505**; r_D = 0.347933 × 0.866505 + 0.95 × 0.133495 = 0.301483 + 0.126820 = **0.42830**
  (check 0.301483 / 0.428303 = 0.7039 ✓).
* **(b) Holding s = 0.8221668:** c = 2.258378 × 0.1778332 / 0.8221668 = 0.401614 / 0.8221668 =
  **0.488482**; r_D = 0.401614 + 0.168942 = **0.57056**. This requires community capture to have
  *risen by 40%* in a week, which the measured Ituri swab coverage (67.08% against 69.75%) flatly
  contradicts. Retained only as the optimistic bound.
* **(c) c scaled by the measured change in Ituri swab coverage (67.08 / 69.75 = 0.96172 ⇒
  c = 0.334611):** s = 2.258378 / 2.592989 = **0.870956**; r_D = 0.334611 × 0.870956 + 0.95 × 0.129044
  = 0.291432 + 0.122592 = **0.41402** (check 0.291432 / 0.414024 = 0.7039 ✓).

*On the two-week smoothed share, 0.6640* (adopted because the weekly community share has swung
61.69 → 62.87 → 70.39 and the daily values inside this week range 56.7%–79.2%): 0.664 / 0.336 =
**1.97619** ⇒ s·c = **1.877381 (1−s)**.
* **(a′) c = 0.347933:** s = 1.877381 / 2.225314 = **0.843649**;
  r_D = 0.293531 + 0.148533 = **0.44206**.
* **(c′) c = 0.334611:** s = 1.877381 / 2.211992 = **0.848729**;
  r_D = 0.283994 + 0.143708 = **0.42771**.

→ The funnel identifies r_D only up to one assumption. The admissible readings now run
**0.414 – 0.442** (excluding the rejected constant-s reading at 0.571), against **0.444 – 0.469** last
week. The band is both **lower and wider**, and that widening is itself informative.

**CFR link.** r_D = (r_D / r_C) × r_C = 1.3737 × 0.320 = **0.43958** (1.3737 × 0.32 = 0.439584).

**Chosen distribution — DRC deaths `reporting_rate`:** median **0.435**, 50% CI **[0.366, 0.513]**,
90% CI **[0.280, 0.665]** → factor median **2.30×**, 90% **1.50×–3.57×**.

*Construction.* Two independent constructions bracket the choice: the **CFR link** gives **0.4396**,
and the **funnel** gives **0.414 (7-day share, swab coverage falling) to 0.442 (two-week share,
c constant)**. The chosen median **0.435** sits at the two-week funnel midpoint
((0.42771 + 0.44206)/2 = 0.43489), just below the CFR link, and above the 7-day funnel midpoint
((0.41402 + 0.42830)/2 = 0.42116). It implies r_D / r_C = 0.435 / 0.320 = **1.3594**, matching the
1.37 central, comfortably inside the 1.04–1.80 reference range and below every zone- and
cohort-derived value (1.48–1.72).

*Why it falls 0.455 → 0.435.* Four drivers, three of them downward:
(i) **the community-death share jumped** 62.87% → 70.39% with *both* legs adverse (community deaths
+15.8%/day, CTE deaths −17.6%/day), pulling the whole funnel band down from 0.444–0.469 to
0.414–0.442; (ii) **Ituri's measured swab coverage fell again** (69.75% → 67.08%, safe burials
72.69% → 69.33%, with 27 bodies unswabbed on 1 October alone), and North Kivu stopped publishing its
burial denominators on three of six days, so the combined coverage can no longer be computed
like-for-like and the one fully-reported day gives 74.62% against last week's 81.42%;
(iii) **mechanically, r_C fell** 0.330 → 0.320, so the CFR link moves 0.4533 → 0.4396;
(iv) **upward**, the "0.95 capture inside" assumption is better earned again — North Kivu's
normed-care shortfall improved 32.0% → 28.3% exactly where mortality is worst (provincial CFR 59.08%)
— and mortality surveillance remains productive (about a quarter of all validated suspects are deaths;
Haut-Uélé 6/7 and North Kivu 51/51 on the anchor day). The net is a −0.020 move, smaller than the
funnel shift alone would imply.

*Intervals.* 90% width **0.385**, slightly **wider** than last week's 0.375, because the funnel became
*less* identified, not more: the constant-s reading blew out to 0.571 while the swab-scaled reading
fell to 0.414, and North Kivu's burial denominators went unpublished on half the week. The bounds are
individually traceable: **hi90 = 0.665** is the optimistic CFR-link reading at the EID
post-intervention adjusted CFR (0.522 / 0.251 = 2.0797; 2.0797 × 0.320 = 0.6655), which also brackets
the rejected constant-s funnel reading of 0.571; **lo90 = 0.280** corresponds to r_D / r_C = 0.875,
i.e. the tail case in which the WHO "3–4× true size of the epidemic" statement covers deaths as well
as cases and the community channel misses even more than the funnel implies. The interval stays
**wider than the case interval** because the level benchmark (3–4×) is a *case*-size statement and the
death rate is reached only through the CFR link and the (non-identified) funnel — there is no direct
institutional statement in the repo about death ascertainment.

**Implied true cumulative deaths (context only):** 4,080 / 0.435 = **≈9,380**
(50%: 7,950–11,150; 90%: 6,140–14,570).
Arithmetic: 0.435 × 9,379 = 4,079.9; 0.513 × 7,953 = 4,079.9; 0.366 × 11,148 = 4,080.2;
0.665 × 6,135 = 4,079.8; 0.280 × 14,571 = 4,079.9.

---

## 6. Why the two metrics differ

**Deaths are better ascertained than cases (r_D 0.435 > r_C 0.320, ratio 1.36), and the difference is
earned from the data, not assumed.**

* **Mechanism.** Deaths are discrete, visible events that trigger a dedicated pillar: **100%** of
  North Kivu's alerted deaths, **85.7%** of Haut-Uélé's and **55.1%** of Ituri's were swabbed on the
  anchor day (combined 97/130 = **74.62%**), and roughly **one validated suspect in four** nationally
  is a death. Mild and moderate survivors, by contrast, never present: at the anchor only
  **2,213 recoveries** against **4,080 deaths** among 8,442 reported cases, with **2,149 cases
  (25.46%) carrying no recorded outcome at all**.
* **Quantified by the elevated apparent CFR.** Crude **48.33%** / censoring-adjusted **52.17%**
  against **28.14%** in the WHO frontline-worker cohort, **32.63%** in Bunia, **34.06%** in Rwampara
  and **35.84%** in Nizi, and against the labelled **32.8% (25.8–40.2)** pooled, **31.4% / 25.1%**
  under-ascertainment-adjusted and **25–51%** historical benchmarks ⇒ r_D/r_C ≈ **1.37**.
* **Independently endorsed.** The WHO Secretariat's IHR EC assessment uses mortality rather than
  cases as its growth indicator precisely because of "higher relative ascertainment of fatal
  outcomes", and its case-based Rt (1.24) is described as understating true transmission while its
  mortality-based Rt is 1.55.
* **But the gap narrowed slightly this week and is bounded above.** Both metrics fell, deaths by more
  (0.455 → 0.435 against cases 0.330 → 0.320), so the ratio eased 1.38 → 1.36. It is held below the
  zone- and cohort-derived values (1.48–1.72) because those subgroups get earlier and better care, and
  below the funnel's optimistic reading because **70.39%** of confirmed deaths now occur outside
  treatment centres, 27 bodies went unswabbed in Ituri on a single day, Bas-Uélé performed no safe
  burial at all on three consecutive days, and the suspected-death counter has been frozen at 91 since
  11 July.

**Joint coherence check.** Implied true crude CFR at the anchor = 9,379 / 26,381 = **35.55%**
(26,381 × 0.3555 = 9,378.5); un-censoring with the same factor used for the reported series
(0.483298 / 0.52170 = 0.92640) gives an eventual true CFR of 0.3555 / 0.92640 = **38.37%** — inside
the labelled 25–51% band, above the pooled meta-analytic point (32.8%) and below its CI upper edge
(40.2%), and above the adjusted-CFR benchmarks (25.1–31.4%), which is where a setting with 70% of
deaths outside care, no licensed therapeutic and an epicentre vaccine stock-out belongs.
At the 50% bounds: (r_C 0.275, r_D 0.366) → 11,148 / 30,698 = 36.32% crude ≈ **39.21%** eventual;
(0.371, 0.513) → 7,953 / 22,755 = 34.95% ≈ **37.73%**. At the joint extremes:
(0.205, 0.280) → 14,571 / 41,180 = 35.38% ≈ **38.19%**;
(0.480, 0.665) → 6,135 / 17,588 = 34.88% ≈ **37.65%**. Every combination stays inside the 25–51%
band, so the two metric distributions are mutually consistent as well as individually defensible.

---

## 7. Implied corrected totals (context only — the CSV reports rates and factors)

| Metric | Reported at anchor (2026-10-02) | Implied true (median) | 50% interval | 90% interval |
|---|---|---|---|---|
| cases | 8,442 | ≈26,380 | 22,760 – 30,700 | 17,590 – 41,180 |
| deaths | 4,080 | ≈9,380 | 7,950 – 11,150 | 6,140 – 14,570 |

---

## 8. Change versus the 2026-09-29 estimate, and how that estimate fared

**Previous (2026-09-29, anchor 2026-09-26):** cases `reporting_rate` median **0.330**
(50% [0.285, 0.381], 90% [0.215, 0.490]); deaths **0.455** (50% [0.386, 0.533], 90% [0.300, 0.675]).
Same schema and same country scope as this run, so the two files are directly row-comparable.

**How its reasoning held up.** Underreporting is not directly observable, so the test is whether the
arguments survived a week of new data.

* The **decisive argument for last week's case upgrade did not survive.** It rested on Ituri
  positivity falling 22.41% → 16.53% on 8.2% *more* tests per day, read as a real transmission decline
  rather than detection loss. This week Ituri positivity went back up to **18.17% on 5.7% fewer** tests
  per day, North Kivu went 9.81% → **15.56% on 18.5% fewer**, and reported cases **re-accelerated
  +10.8%/day**. Over three weeks the same indicator has now said "detection loss", "real decline" and
  "detection loss" in succession, which is exactly what the in-repo laboratory-indicator source warns
  about: positivity and volume changes require contextual corroboration before being read as
  transmission or detection signals. **Recalibration: I now treat a single week of positivity movement
  as weak evidence and require it to be corroborated by the incidence direction before moving the
  level. Here it is corroborated — and in the adverse direction.**
* Last week's reading of the **26 September Mandima spike as reporting catch-up rather than a flare**
  is supported: Mandima notified 11 cases (28 Sep), 6 (29), 1 (30), 14 (1 Oct) and 4 (2 Oct) —
  lumpy, not a sustained new focus.
* Last week's **death level (0.455) was too high.** Its support was a funnel band of 0.444–0.469 built
  on a 62.87% community share; that share moved to 70.39% (two-week 66.40%) and the band moved to
  0.414–0.442, below the chosen point. The level had to come down.
* Last week's judgement that **North Kivu was the dominant directional risk** was correct: its
  contact follow-up collapsed to 60.2% and its test positivity rose 9.81% → 15.56% on sharply reduced
  testing, while it supplied 33 of the anchor day's 66 cases and gained a new affected health zone.

**What I changed, and why.**

* **Cases 0.330 → 0.320**, reversing last week's upgrade in full. Drivers: positivity up on fewer
  tests in both main provinces with incidence re-accelerating; the community share of confirmed deaths
  up 62.87% → 70.39%, i.e. detection has become post-mortem-dominant, which `context_summary.json`
  itself reads as pointing to under-ascertainment of living cases; North Kivu contact follow-up down to
  60.2%; alert verification down 96.50% → 91.01% on the 30 September collapse. Held **at** 0.320 and
  not lower by the genuine cascade gains (alerts +10.4%/day, investigation 99.08%, transfers 52.95%)
  and by continued improvement in normed-care access at the growth focus.
* **Deaths 0.455 → 0.435.** The funnel band fell from 0.444–0.469 to 0.414–0.442 on the community-share
  jump and the Ituri swab-coverage fall; the CFR link fell 0.4533 → 0.4396 with r_C; partly offset by
  better-earned inside-capture and a still-productive mortality-surveillance stream.
* **φ_t held at 0.38; φ_r held at 0.522** (10-day lag; the lagged denominator moved in proportion with
  the re-acceleration); **r_D/r_C held at 1.37**, realised ratio 1.36.
* **Interval widths:** cases held at 0.275 (90%) — the diagnostic signals flipped again, so no net
  information gain; deaths **widened** 0.375 → 0.385 because the funnel became less identified and
  North Kivu stopped publishing burial denominators on half the week.
* **Anchor advanced** 2026-09-26 → **2026-10-02** (8,067/3,901 → 8,442/4,080).
* **Methodological change:** the funnel is now run on **both** the 7-day and a **two-week smoothed**
  community share, and the median is set from the smoothed version, because the weekly share has
  proved volatile (61.69 → 62.87 → 70.39, with daily values this week from 56.7% to 79.2%). This is
  the same lesson as the positivity recalibration applied to the death side.

---

## 9. Main uncertainties

1. **The entire external evidence base is frozen.** All four `data/web_research/` files stopped at
   `date_accessed` 2026-09-29, and there is no WHO external situation report 20. The governing level
   benchmark (WHO 3–4×) has a data cut **51 days** before the anchor, over which reported cases rose
   81%, and the report gives no method detail beyond "triangulation across multiple methods and data
   sources" and no interval. This week's movement rests entirely on national daily reporting.
2. **Whether "true size of the epidemic" means cases or cases-and-deaths.** It is read here as
   **cases**; if it also covered deaths, the death reporting rate would sit near 0.25–0.33 and
   r_D/r_C would collapse to ~1. The same report's separate remark about "higher relative
   ascertainment of fatal outcomes" argues for the cases-only reading. This is priced into the death
   lo90 of 0.280.
3. **The CFR benchmarks conflict and none has authority precedence.** φ_t = 0.38 is a judgement
   between an adjusted historical cluster at 0.25–0.33 and a 2026 setting worse than the historical
   comparator. At φ_t = 0.328 the death reporting rate would be ≈0.509; at φ_t = 0.50 it would be
   ≈0.334.
4. **φ_r (censoring adjustment).** The 10-day death-lag choice is coarse; φ_r anywhere in
   [0.511, 0.536] is defensible, which moves r_D/r_C between ~1.34 and ~1.41 at φ_t = 0.38 and hence
   the death median between ~0.430 and ~0.451.
5. **Is the community-share jump real?** 70.39% over six days against 62.87% over the previous seven,
   with daily values from 56.7% to 79.2%, on only 179 deaths. The two-week smoothed value (66.40%) is
   used for the median precisely because the weekly figure may be noise; if the 70.39% reading is real
   and persists, the death median belongs nearer 0.421.
6. **The funnel is not identified, and less so than last week.** Constant-c on the 7-day share gives
   0.4283, swab-coverage-scaled c gives 0.4140, constant-s gives 0.5706; on the smoothed share the
   first two give 0.4421 and 0.4277. The choice among them is a judgement about whether community
   capture rose or fell, and the measured Ituri swab coverage (down 2.7 pp) and the North Kivu bed data
   (up) still disagree.
7. **North Kivu stopped publishing burial denominators** on 27, 29 September and 1 October, so no
   like-for-like weekly combined swab coverage exists; the anchor-day figure (74.62%) rests on one day.
   Ituri published nothing for 25–27 September either.
8. **The 30 September alert-verification collapse (57.9%, over 1,100 alerts unverified in a day)** is
   unexplained in the repo. If it is a data artefact it should be ignored; if it is a real one-day
   system failure it is a discrete batch of potentially missed cases. It is priced only as a moderate
   downward signal.
9. **The contact system's two denominators have never been reconciled** — ~7% of expected contacts
   ever listed against ~79% of listed contacts followed — and the gap is a factor of eleven on the same
   metric family. The 7% figure is a single wire quote of a WHO expectation whose basis (~50 expected
   contacts per case) is not published, and it has not been restated since 25 September.
10. **North Kivu remains the dominant directional risk.** Provincial CFR **59.08%**, contact follow-up
    **60.2%** on the anchor day, positivity up to 15.56% on 18.5% less testing, a new affected health
    zone (Alimbongo), only 23.3% of identified case households decontaminated and no IPC kits supplied
    — yet it swabbed 51 of 51 alerted deaths on the anchor day and its normed-care shortfall improved
    again. If its *case* ascertainment is materially worse than the national average implies, the case
    rate belongs nearer the 0.275 lower quartile.
11. **Backfill versus permanent loss** remains the largest conceptual risk: this estimate targets the
    *never-captured* fraction, but the observable gap at any instant mixes it with late reporting, and
    the level anchors are themselves instantaneous reported-vs-true statements.
12. **No serology anywhere in the repo.** Neither the asymptomatic/subclinical BDBV fraction nor any
    outbreak seroprevalence survey appears in these files, so "true cases" means *true symptomatic
    infections meeting the case definition*. A material asymptomatic fraction would push the case
    reporting rate lower than stated.
13. **Residual series-quality defects.** Suspected-case, suspected-death and
    suspects-under-investigation columns frozen at 4 Aug, 11 Jul and 4 Aug; North Kivu's bed
    denominator moved twice and its community-alert expectation was revised 450 → 650 inside the week;
    the health-worker indicator was not reported at all in sitrep N°141. None of these affects the
    anchor values, which are independently corroborated four ways (§2).
14. **Vaccination is still not a CFR argument.** Frontline vaccination runs well below target, a
    **temporary Ervebo stock-out halted vaccination in Ituri on 30 September**, Bas-Uélé stands at
    8.7% of its provincial target, and every in-repo source states that protection against Bundibugyo
    is unproven. φ_t is therefore still the no-effective-vaccine value.
15. **Mobility layers are structural, not observational.** The mirror is unchanged since 2026-07-27
    (IDP matrices stop 2025-12-22). They support the *where* of under-observation but cannot quantify
    a reporting rate. The open-source nowcast records carry no numerical output for this outbreak, so
    no independent model check was possible.

---

## 10. Self-check performed

* **Range:** `reporting_rate` ∈ (0,1] on both metrics (0.205–0.665); `underreporting_rate` ∈ [0,1)
  (0.335–0.795); `underreporting_factor` ≥ 1 (1.50–4.88). ✔
* **Cross-quantity coherence** — same distribution under monotone transforms, bounds swapped, checked
  on the median and every one of the 18 bounds per metric:
  * **Cases.** 1 − 0.320 = 0.680 ✔; `underreporting_rate` lo90 = 1 − `reporting_rate` hi90 =
    1 − 0.480 = 0.520 ✔; 1 − 0.430 = 0.570, 1 − 0.405 = 0.595, 1 − 0.386 = 0.614, 1 − 0.371 = 0.629,
    1 − 0.358 = 0.642, 1 − 0.347 = 0.653, 1 − 0.337 = 0.663, 1 − 0.328 = 0.672, 1 − 0.312 = 0.688,
    1 − 0.304 = 0.696, 1 − 0.296 = 0.704, 1 − 0.286 = 0.714, 1 − 0.275 = 0.725, 1 − 0.262 = 0.738,
    1 − 0.248 = 0.752, 1 − 0.230 = 0.770, 1 − 0.205 = 0.795 ✔.
    Factors: 1/0.480 = 2.0833→2.08, 1/0.430 = 2.3256→2.33, 1/0.405 = 2.4691→2.47,
    1/0.386 = 2.5907→2.59, 1/0.371 = 2.6954→2.70, 1/0.358 = 2.7933→2.79, 1/0.347 = 2.8818→2.88,
    1/0.337 = 2.9674→2.97, 1/0.328 = 3.0488→3.05, 1/0.320 = 3.1250→3.13, 1/0.312 = 3.2051→3.21,
    1/0.304 = 3.2895→3.29, 1/0.296 = 3.3784→3.38, 1/0.286 = 3.4965→3.50, 1/0.275 = 3.6364→3.64,
    1/0.262 = 3.8168→3.82, 1/0.248 = 4.0323→4.03, 1/0.230 = 4.3478→4.35, 1/0.205 = 4.8780→4.88 ✔.
  * **Deaths.** 1 − 0.435 = 0.565 ✔; 1 − 0.665 = 0.335, 1 − 0.598 = 0.402, 1 − 0.560 = 0.440,
    1 − 0.534 = 0.466, 1 − 0.513 = 0.487, 1 − 0.495 = 0.505, 1 − 0.479 = 0.521, 1 − 0.464 = 0.536,
    1 − 0.449 = 0.551, 1 − 0.421 = 0.579, 1 − 0.408 = 0.592, 1 − 0.394 = 0.606, 1 − 0.381 = 0.619,
    1 − 0.366 = 0.634, 1 − 0.350 = 0.650, 1 − 0.332 = 0.668, 1 − 0.310 = 0.690, 1 − 0.280 = 0.720 ✔.
    Factors: 1/0.665 = 1.5038→1.50, 1/0.598 = 1.6722→1.67, 1/0.560 = 1.7857→1.79,
    1/0.534 = 1.8727→1.87, 1/0.513 = 1.9493→1.95, 1/0.495 = 2.0202→2.02, 1/0.479 = 2.0877→2.09,
    1/0.464 = 2.1552→2.16, 1/0.449 = 2.2272→2.23, 1/0.435 = 2.2989→2.30, 1/0.421 = 2.3753→2.38,
    1/0.408 = 2.4510→2.45, 1/0.394 = 2.5381→2.54, 1/0.381 = 2.6247→2.62, 1/0.366 = 2.7322→2.73,
    1/0.350 = 2.8571→2.86, 1/0.332 = 3.0120→3.01, 1/0.310 = 3.2258→3.23, 1/0.280 = 3.5714→3.57 ✔.
  (All within 3-dp / 2-dp rounding; the upper tail of `reporting_rate` is the lower tail of the other
  two quantities, as required.)
* **Ordering** `lo90 ≤ lo80 ≤ … ≤ lo10 ≤ median ≤ hi10 ≤ … ≤ hi90` verified row by row on all 6 rows. ✔
* **Case/death difference justified from the evidence** (§3, §5, §6): r_D/r_C = 1.36 at the median,
  derived from φ_r/φ_t and cross-checked against the two funnel variants and the swab-coverage data. ✔
* **6 rows** (3 quantities × 2 metrics), `country` = `DRC`, `anchor_date` = 2026-10-02 on every row;
  header exactly
  `forecast_date,anchor_date,country,metric,quantity,lo90,lo80,lo70,lo60,lo50,lo40,lo30,lo20,lo10,median,hi10,hi20,hi30,hi40,hi50,hi60,hi70,hi80,hi90`;
  rates to 3 dp, factors to 2 dp; **no** `horizon` / `days_from_anchor` columns. ✔
* **Every current-outbreak figure traces to a file listed in §1**, and every CSV value traces to the
  construction in §4 and §5. All arithmetic done by hand and shown; no script was written or run. ✔
