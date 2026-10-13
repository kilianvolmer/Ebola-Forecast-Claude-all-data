# Present-state underreporting nowcast — 2026 Bundibugyo virus disease outbreak, **DR Congo only**

**forecast_date:** 2026-10-13 (pipeline runtime contract)
**Information cutoff (shared issue time):** 2026-10-13T00:00:00Z
**Output:** `/home/user/Ebola-Forecast-Claude-all-data/forecasts/underreporting/2026-10-13.csv`
**Prior (in-repo, used as a prior and compared against, not copied):**
`reasoning/2026-10-06_underreporting_v2.md` + `forecasts/underreporting/2026-10-06_v2.csv`
(no `prior_forecasts/` mount this run)

This is a **present-state nowcast keyed to `anchor_date`** of the *permanent* undercount — the share of
true BDBV cases (by symptom onset) and true BDBV deaths (by date of death) up to `anchor_date` that is
**never** reported as a confirmed case / confirmed death, *including* reports that arrive after the
anchor. Reports still pending are **not** underreporting here; reporting delay is the separate
late-reporting task. It is **not** a +1..+4 forecast of counts, regime or spillover, and it has **no**
horizon columns. `country` = `DRC`; Uganda, France, Germany and Kenya are out of scope this run.

---

## 1. Sources actually read this run (all in-repo)

| File | Used for |
|---|---|
| `data/processed/DRC_numerical_data_daily.csv` | DRC daily cumulative confirmed cases / deaths / recoveries / suspects. Series now runs to **2026-10-10 (8,978 / 4,336)**; recoveries **2,356**, suspects in isolation **945**. Verified directly: **no 2026-10-03 row**, and **blank case/death cells on 2026-10-07 and 2026-10-08** (recoveries and isolation are populated on those two days). Suspected-case column still frozen at 2026-08-04 (270), suspected-death column at 2026-07-11 (91), suspects-under-investigation at 2026-08-04 (13,393). |
| `data/processed/DRC_numerical_data_daily_metadata.json` | Provenance (INRB-UMIE/BDBV2026-Data mirror of INSP sitreps). GitHub series `latest_date` **2026-10-06** (8,728 / 4,205 / 2,269 / 1,066); `insp_fallback` for **2026-10-10** (SitRep **N°149**) and `insp_gap_fallbacks` for **2026-10-09** (N°148) and for 2026-10-07/08 (N°146/N°147). The 10-07 and 10-08 fallback records carry **parser values of "4" cases and "2" deaths**, which are defective; the pipeline recorded the same defect as a `github_parser_conflict` on 1, 4, 5 and 6 October and retained the GitHub value there. On 7–8 October there was no GitHub value, so the cells were left **blank** rather than filled with the defective 4/2. No INSP report **N°142 (3 October)** exists anywhere in the repo, which is why the 3 October row is missing. |
| `data/spread-summaries/spread_summary.json` | DRC national record (line 993) with INSP daily narratives **N°143–N°149 (4–10 October)**, each giving the day's new confirmed cases and the community / intra-CTE split of confirmed deaths; **WHO external situation report 21 (data as of 4 October 2026)** — the first new WHO weekly report in the repo since report 19, report 20 still absent; provincial records (Ituri 1981, North Kivu 6035) and zone records (Bunia 4245, Rwampara 3462, Nizi 8590, Bambu 7937, Mongbwalu 2704, Butembo 6658, Katwa 7331, Beni 11044). |
| `data/npi-summaries/npi_summary.json` | National alert cascade 4–10 October (line 863) plus WHO's week 28 Sep–4 Oct aggregate; national contact listing/follow-up 4–10 October and WHO's weekly aggregate (line 1920); Ituri safe-burial alerts, burials and post-mortem swabs (line 2818); North Kivu safe-burial alerts, burials and swabs (line 14326); laboratory samples and positives by province (line 3666); Ituri IPC ring opening and IPC-kit supply (line 13693); Ituri community-alert and community-death-alert volumes (line 10371); North Kivu community alerts against the stated 650–750/day expectation (line 15916); national patients in isolation and the North Kivu outside-normed-care share (line 5925); point-of-entry traveller volumes and alert yield (line 7661); North Kivu IPC scorecards (line 15303); assault on a decontamination team at CS Boikeni (line 18205). |
| `data/context-summaries/context_summary.json` | Daily national laboratory positivity 25 Sep – 10 October with the standing institutional reading that **"testing continues to reach only a fraction of the infections occurring"** (line 34060); community-death share 6–10 October (line 24891); health-worker cases and deaths, **WHO key figures for 4 October: 245 health-worker cases and 47 health-worker deaths**, Africa CDC 270 infected (266 DRC) and 49 deaths (line 637); the **Mongbwalu retrospective record review** — 256 patient records reviewed for 1 April–14 May 2026 yielding 57 hospital deaths, and a meeting with five health-area nurses surfacing a **further 45 community deaths (26 CECA 20, 19 Mongbwalu) never previously notified, "indicating substantial under-ascertainment of community deaths"** (line 3819); INSP's standing caveats on absconding and on community suspected deaths awaiting reclassification (line 4582); persistent absconding/refusal-of-isolation record (line 10207). |
| `data/pharma-summaries/pharma_summary.json` | Case-management capacity at the anchor: Ituri **1,015 beds** at 30.6–35.5% occupancy with 316–336 patients in isolation on 8–10 October; Bas-Uélé still without a standardised CTE or ambulance on 9 and 10 October; Haut-Uélé's Isiro standardised CTE handed over by WHO (9 October); Bas-Uélé **ERVEBO stock exhausted from 8 October** (1,500 of a 13,202 target, 11.4%); experimental-treatment and post-exposure-prophylaxis counts in Tshopo. |
| `data/web_research/flexible_summary.json` | Benchmarks, all **unchanged** this round: **WHO Secretariat IHR EC triangulation "3 to 4 times larger"** (meeting 18 Aug, report 28 Aug; assessment period 17 May – 12 Aug), with mortality treated as the more reliable growth indicator "given higher relative ascertainment of fatal outcomes" (mortality-based Rt 1.55); pooled BDBV CFR **32.8% (25.8–40.2)**; EID 2007 reanalysis adjusted CFR **31.4% (pre) / 25.1% (post)** with case under-ascertainment ≈15%; scoping-review band **25–51%**; 2025 Sudan-virus mortality-surveillance yield (**21.4%** of cases found through death alerts); the in-repo preprint warning that positivity and testing-volume changes require contextual corroboration; the live Bayesian outbreak-size nowcast record still carries **no numerical output**. |
| `data/web_research/other_findings_summary.json` | **Level benchmark unchanged** (record `end_date` still 2026-09-02): Africa CDC via AP/ABC (2 Sep) "three times the recorded figure"; 21 Aug "only 30 to 40 percent of cases have been detected"; WHO 2–4× / "more than double". Contact-tracing-coverage record **updated to 2026-10-12**: AP/NY1 (7 Oct) Kaseya "only **23 percent** of expected contacts had been traced"; Al Jazeera (11 Oct) **23,741 of 29,535** identified contacts followed up as of 4 October (80.4%); Congo Quotidien (12 Oct) North Kivu **13,021 of 16,510** (79%). Also the early-October totals-discrepancy record: **WHO's 8 October update gives 8,728 / 4,205 / 2,269 as of 6 October** and a weekend WHO report gives **8,787 / 4,242 / 2,292 as of 7 October** — both reproduce the in-repo series exactly. |
| `data/web_research/effectiveness_summary.json` | Contact-tracing-coverage record to **12 October**; the **"October divergence"** record (end 7 Oct): ministry says the peak is behind it, against **Africa CDC (6 Oct): >70% of new cases arise outside known contacts, at least 60% of deaths occur outside treatment centres, only 23% of expected contacts traced**, and MSF calling the response "chaotic"; the **North Kivu** record (end 12 Oct): MSF puts North Kivu at **nearly 40% of newly confirmed cases nationwide, up from 24% at end-August**, and **34% of confirmed patients treated in non-specialised facilities** (28 Sep), with a 58% provincial CFR, 17 of 34 zones affected and >50% of confirmed patients dying in 9 of 17 affected zones. |
| `data/web_research/acceptance_summary.json` | Updated to 11 October: **two bodies seized from the Bunia ISTM treatment centre on 5 October** after police fired warning shots; **youths stoned a rapid-response team at Biakato (8 Oct)**; a body handled outside safe-burial protocol at Mataba (6 Oct); rumours that Beni Ebola and emergency services had closed (6–8 Oct) with the care-seeking risk responders attribute to them; AP/NY1 (7 Oct) and Al Jazeera (11 Oct) reporting families resisting death reporting, refusing sampling and rushing funerals in North Kivu; faith leaders mobilising against denial (9 Oct) as the one favourable item. |
| `data/processed/README_bdbv2026_mobility_data.md` | Mobility mirror unchanged (manifest `checked_at` **2026-07-27**; IDP matrices end 2025-12-22; Flowminder April 2026 matrices; 7 Uganda-bound PoEs). Structural, not observational — supports the *where* of under-observation but cannot quantify a reporting rate. |

Applied external benchmarks are labelled where they appear (§3, §4, §5) and treated as uncertain. No
remembered or off-repo numbers are used. Operational biological/clinical detail in any source was not
read into this analysis; only population-level surveillance quantities are used.

---

## 2. Frame and anchor

**`anchor_date` = 2026-10-10** — the latest date on or before the cutoff on which the DRC series
reports cumulative confirmed cases or deaths. Verified directly against the CSV tail:

```
DRC,2026-10-06,8728,4205,2269,,,1066,
DRC,2026-10-07,,,2292,,,980,
DRC,2026-10-08,,,2320,,,950,
DRC,2026-10-09,8914,4315,2338,,,946,
DRC,2026-10-10,8978,4336,2356,,,945,
```

There is **no 2026-10-03 row**, and 2026-10-07 / 2026-10-08 carry **blank case and death cells**
(recoveries and suspects-in-isolation are populated on those days), exactly as the runtime contract
stated. So the anchor is 10 October, not 8 October.

**Anchor values:** **8,978 cumulative confirmed cases** and **4,336 confirmed deaths**
(crude case fatality **48.30%**), from INSP situation report **N°149 for the reporting day of
10 October 2026** (64 new confirmed cases in Ituri 30, North Kivu 25, Haut-Uélé 7, Tshopo 2; 21
confirmed deaths of the day = 13 community deaths confirmed by post-mortem swab + 8 intra-CTE deaths).

**Series-quality reconciliation — four independent streams agree.**

| Date | Sitrep | New confirmed cases | National lab positives | Community deaths | Intra-CTE deaths | Deaths of day | CSV cumulative |
|---|---|---|---|---|---|---|---|
| 3 Oct | **none (N°142 absent)** | 102 (residual) | — | — | — | 34 (residual) | row missing |
| 4 Oct | N°143 | 59 | 59 | 23 | 11 | 34 | 8,603 / 4,148 |
| 5 Oct | N°144 | 62 | 62 | 20 | 10 | 30 | 8,665 / 4,178 |
| 6 Oct | N°145 | 63 | 63 | 17 | 10 | 27 | 8,728 / 4,205 |
| 7 Oct | N°146 | 59 | 59 | 26 | 11 | 37 | (blank; narrative 8,787 / 4,242) |
| 8 Oct | N°147 | 58 | 58 | 14 | 19 | 33 | (blank; narrative 8,845 / 4,275) |
| 9 Oct | N°148 | 69 | 69 | 30 | 10 | 40 | 8,914 / 4,315 |
| 10 Oct | N°149 | 64 | 64 | 13 | 8 | 21 | **8,978 / 4,336** |

Summation checks, all by hand:
* Cases 4–10 Oct: 59+62+63+59+58+69+64 = **434**; 8,603 + (434 − 59) = 8,603 + 375 = **8,978** ✓.
* Deaths 4–10 Oct: 34+30+27+37+33+40+21 = **222**; 4,148 + (222 − 34) = 4,148 + 188 = **4,336** ✓.
* Community 23+20+17+26+14+30+13 = **143**; intra-CTE 11+10+10+11+19+10+8 = **79**; 143+79 = **222** ✓.
* The daily national laboratory positives (59, 62, 63, 59, 58, 69, 64) reproduce the case increments
  exactly, day for day.
* The two blank CSV days are filled in by the narrative and **independently corroborated by WHO**:
  the WHO update of 8 October gives **8,728 / 4,205 / 2,269 as of 6 October** and a weekend WHO report
  gives **8,787 / 4,242 / 2,292 as of 7 October** — both identical to the INSP narrative and to the
  CSV recoveries column. The anchor count base is therefore corroborated four ways.
* The 2 Oct → 4 Oct gap is **+161 cases / +68 deaths** over two reporting days; with N°143's 59 cases
  and 34 deaths for 4 October, the residual **3 October** day is 102 cases and 34 deaths. The 102 is
  a **lump produced by the missing sitrep**, not a one-day surge, and is treated as such throughout.

**Where in-repo sources disagree (rule: WHO / national institute over aggregators).**
* **Counts.** INSP reaches the anchor; WHO's report 21 stops at 4 October (8,603 / 4,148), where it
  agrees with the CSV exactly. The wire-reported "government" totals for early October (8,300 on
  2 Oct via Al Jazeera, 8,224 as of 29 Sep via Radio Okapi, "more than 8,500" on 7 Oct via AP) run
  **below** the WHO/INSP series by up to ~300; `other_findings_summary.json` flags this as unresolved.
  The INSP/WHO series governs.
* **Level benchmark.** The **WHO Secretariat's 3–4× triangulation** (`confidence: high`) continues to
  govern over **Africa CDC's 30–40% detected** (wire-quoted, `confidence: med`). They intersect on
  0.300–0.333; Africa CDC's 2 September restatement lands at 0.333. **Neither was updated this round**
  (the burden-gap record still ends 2026-09-02).
* **Expected true CFR.** Three literature benchmarks conflict (pooled 32.8%; adjusted 31.4%/25.1%;
  band 25–51%). None is WHO/MoH, so none takes authority precedence; they are triangulated in §3.
* **Contact-tracing coverage** remains four unreconciled measures, never averaged: (a) share of
  *expected* contacts ever identified — **23%** (Africa CDC/Kaseya, 6 Oct) against **~7%** implied by
  the WHO 420,000-expectation quoted on 25 Sep and **16%** (AP, 21 Aug); (b) share of *listed*
  contacts seen (INSP **81.45%** over the anchor week; WHO **78.5%** for 28 Sep–4 Oct); (c) *depth* of
  listing (**3.531** contacts per cumulative case at the last full national day, 9 Oct, against WHO's
  own note of 13); (d) share of cases arising **outside** monitored contacts (**>70%**, Kaseya 6 Oct).
  The (a) measures are mutually inconsistent by a factor of three and are used only directionally.
* **North Kivu's burial denominator changed mid-week.** INSP reported "alerts" on 4, 5 and 8 October
  and "expected deaths (new alerts + carried over)" on 9 and 10 October, so the provincial swab
  coverage series is **not comparable week-on-week**. Both readings are carried in §5.
* **Health-worker toll.** WHO's key figures for 4 October give **245 health-worker cases and 47
  health-worker deaths**; Africa CDC gives 270 infected (266 DRC) and 49 deaths. The death component
  has not moved since mid-September while the case component rose from 167 to 245, so the implied
  cohort CFR (47/245 = **19.18%**; 49/266 = 18.42%) is almost certainly biased low by a stale
  numerator and is used only as a soft lower reference for φ_t, not as a point estimate.
* **Headline-indicator defects persist.** Three of the seven anchor-week days (4, 8 and 10 October)
  had only partial provincial alert reporting — on 10 October **Ituri and Sud-Ubangi transmitted no
  data at all** — so the alert and contact denominators are not homogeneous across the week.

---

## 3. Shared CFR structure (input to both metrics)

**Observed at the anchor (2026-10-10).**

1. **Crude CFR:** 4,336 / 8,978. 8,978 × 0.48296 = 4,336.0 ⇒ **48.30%** (48.33% at the previous anchor).
2. **Resolved-outcome CFR:** deaths 4,336, recoveries 2,356 ⇒ resolved **6,692**.
   6,692 × 0.64793 = 4,336.0 ⇒ **64.79%** (64.83% a week ago). Resolution completeness
   6,692 / 8,978 = **74.54%** (8,978 × 0.74538 = 6,692.0), identical to last week; cases with no
   recorded outcome 8,978 − 6,692 = **2,286 (25.46%)**.
3. **Increments since the previous anchor (8-day step, 2 Oct → 10 Oct):** cases 8,442 → 8,978 =
   **+536** (67.00/day, against 62.50/day over the previous six-day window, **+7.2%**); deaths
   4,080 → 4,336 = **+256** (32.00/day against 29.83/day, **+7.3%**); deaths added per case added
   256 / 536 = **47.76%**, against 47.73% a week ago — flat.
4. **Provincial and zone CFRs at the anchor (INSP tables, 10 October):** Ituri
   **6,639 / 3,074 = 46.30%** (6,639 × 0.46302 = 3,074.0); North Kivu **1,883 / 1,075 = 57.09%**
   (1,883 × 0.5709 = 1,074.9), down from 59.08%; best-ascertained large zones **Bunia
   1,812 / 604 = 33.33%**, **Rwampara 1,131 / 393 = 34.75%**, **Nizi 809 / 290 = 35.85%**,
   **Bambu 214 / 47 = 21.96%**; worst **Beni 442 / 298 = 67.42%**, **Butembo 297 / 185 = 62.29%**,
   **Katwa 623 / 379 = 60.83%**. Ituri + North Kivu = 8,522 of 8,978 = **94.92%** of the caseload.

**Censoring-adjusted CFR among *reported* cases (φ_r).** Deaths resolve faster than recoveries, so
48.30% is biased low and 64.79% biased high. With a ~10-day lag from confirmation to death
registration (cases on 30 September = 8,300):

* 10-day lag: 4,336 / 8,300 → 8,300 × 0.52241 = 4,336.0 ⇒ **0.52241**
* 6-day lag: cases(4 Oct) = 8,603 ⇒ 8,603 × 0.50401 = 4,336.0 ⇒ **0.50401** (7-day not available:
  the 3 October row is missing)
* 12-day lag: cases(28 Sep) = 8,171 ⇒ 8,171 × 0.53066 = 4,336.0 ⇒ **0.53066**
* 14-day lag: cases(26 Sep) = 8,067 ⇒ 8,067 × 0.53750 = 4,336.0 ⇒ **0.53750**

→ **φ_r ≈ 0.522 central, defensible range [0.504, 0.538]** — unchanged from last week's 0.522, because
cases and deaths accelerated together (+7.2% and +7.3% per day respectively).
**This is the allowance for deaths among recent cases that have not yet occurred or been reported** —
it is what keeps reporting delay from being read as underreporting.

**Expected/true CFR (φ_t) — labelled external benchmarks, all in-repo, all uncertain:** adjusted
**31.4% / 25.1%** (EID 2007 reanalysis); pooled **32.8% (25.8–40.2)**; band **25–51%** (scoping
review); best-ascertained in-repo subgroup, frontline health personnel, **47 / 245 = 28.14% → now
19.18%** on WHO's 4 October key figures (and 49 / 266 = 18.42% on Africa CDC's), **but with a death
numerator that has not moved since mid-September**, so the true cohort CFR is higher than 19% and the
figure is used only to argue that φ_t is **not** at the top of its band; best-ascertained geographies
**Bunia 33.33%**, **Rwampara 34.75%**, **Nizi 35.85%**, **Bambu 21.96%**.

**Chosen φ_t = 0.38 central, 0.28–0.50 — held unchanged for the fourth week.** The week's movements
roughly cancel. Favourable: the community-death share fell 70.39% → **64.41%** because deaths *inside*
treatment centres rose 8.83 → **11.29/day (+27.9%)** while community deaths were roughly flat
(21.00 → 20.43/day); Ituri now has **1,015 beds at 30.6–35.5% occupancy**; Haut-Uélé's Isiro
standardised CTE was handed over on 9 October; North Kivu's provincial CFR fell 59.08% → 57.09%.
Adverse: North Kivu's CTE beds ran at **87.2–94.9% occupancy with no beds available at Butembo or
Katwa**, **~31% of its hospitalised patients (148 of ~500) are still cared for outside standardised
structures** (MSF puts the national figure at **34%** on 28 September), WHO reports North Kivu
treatment centres short of health workers and supplies "that contribute to patient deaths", there is
still **no licensed BDBV therapeutic**, and Bas-Uélé's ERVEBO stock was **exhausted from 8 October**
with protection against Bundibugyo unproven in every in-repo source. φ_t = 0.38 sits inside the 25–51%
band and above the adjusted and pooled points, which is where a setting materially worse than the 2007
comparator belongs.

**Ratio of death- to case-reporting rates, r_D / r_C = φ_r / φ_t** (the censoring factor cancels,
because it applies to the reported and the true series alike):

| Reference for φ_t | Arithmetic | r_D / r_C |
|---|---|---|
| Scoping-review upper limit 0.50 | 0.522 / 0.50 | **1.04** |
| Meta-analysis CI upper 0.402 | 0.522 / 0.402 | **1.30** |
| **Chosen φ_t 0.38** | 0.522 / 0.38 | **1.374** |
| Best-ascertained large zone (Bunia), crude-to-crude | 0.48296 / 0.33333 | **1.449** |
| Meta-analysis pooled point 0.328 | 0.522 / 0.328 | **1.59** |
| EID adjusted, pre-intervention 0.314 | 0.522 / 0.314 | **1.66** |
| EID adjusted, post-intervention 0.251 | 0.522 / 0.251 | **2.08** |
| Frontline-worker cohort (WHO 4 Oct), crude-to-crude | 0.48296 / 0.19184 | **2.52** (numerator stale) |

→ **r_D / r_C ≈ 1.37 central, 1.04–1.80 range.** Direction: **deaths remain better ascertained than
cases**, corroborated institutionally by the WHO Secretariat's IHR EC assessment, which uses mortality
rather than cases as its growth indicator "given higher relative ascertainment of fatal outcomes".
The ratio is deliberately kept *below* the zone- and cohort-derived values because health workers and
Bunia residents get earlier and better care.

---

## 4. DRC — cases

**Level anchors (labelled external benchmarks, all in-repo; none updated this round).**

1. **WHO Secretariat, second IHR EC meeting report** (meeting 18 Aug, report 28 Aug; assessment
   period 17 May – 12 Aug), `confidence: high`: "the true size of the epidemic is **3 to 4 times
   larger** than reflected by surveillance data" ⇒ reporting_rate **0.250–0.333**.
2. **Africa CDC via AP/ABC News, 2 September**, `confidence: med`: true cases "may be **three times**
   the recorded figure" ⇒ **0.333**.
3. **Africa CDC (Yap Boum) via AP, 21 August**, `confidence: med`: "only **30 to 40 percent** of cases
   have been detected" ⇒ **0.300–0.400**.
4. **WHO, 22–25 July**, `confidence: med`: two to four times / "more than double" ⇒ **0.250–0.500**.

(1) and (3) intersect on **0.300–0.333**; (2) lands at **0.333**. The consensus point remains **3×**.
The governing source (1) now has a data cut **59 days** before the anchor, over which reported cases
rose from roughly 4,660 (12 Aug) to 8,978 (**+93%**).

**Signals pointing UP (better ascertainment), measured over 4–10 October.**

| Signal | Arithmetic at the anchor week | Direction, magnitude |
|---|---|---|
| **Test positivity fell on *more* tests — last week's adverse signal reversed** | National positives/samples 59/331, 62/311, 63/523, 59/393, 58/390, 69/431, 64/445 ⇒ **434 / 2,824 = 15.37%** (2,824 × 0.15368 = 434.0), against **16.84%** last week, on throughput **403.4/day against 371.2/day (+8.7%)**. **North Kivu 187 / 1,278 = 14.63%** against 15.56%, on throughput **182.6/day against 143.5/day (+27.2%)** — the growth province expanded testing by more than a quarter and positivity still fell. Ituri **212 / 1,243 = 17.05%** against 18.17%, throughput 177.6/day against 197.2 (−9.9%) | **Up, strong.** This is the exact mirror of last week's worst signal, and the improvement is concentrated where transmission has moved |
| **Alert verification recovered fully** | Verified 1,991+3,093+3,035+3,197+1,722+3,059+1,713 = **17,810 of 17,900 = 99.50%** (17,900 × 0.995 = 17,810.5), against **91.01%** last week; 100% on five of seven days | Up, moderate |
| **Every validated suspect was investigated, every day** | Validated 256+498+494+506+270+473+310 = **2,807**; investigated **2,807 ⇒ 100.00%**, against 99.08% last week and WHO's 99.2% for 28 Sep – 4 Oct | Up, small |
| **Alert volume rose again** | 17,900 alerts over seven days = **2,557.1/day against 2,331.2/day (+9.7%)**; WHO independently records 17,005 alerts for 28 Sep – 4 Oct, 2,429/day, **+14.7%** on the preceding week | Up, moderate — but three days (4, 8, 10 Oct) had partial provincial reporting, and **Ituri transmitted nothing on 10 October** |
| **Follow-up of listed contacts improved** | Seen/under-follow-up on the six complete national days: 24,673/30,973, 23,741/29,535, 26,105/31,832, 24,717/30,891, 24,337/29,140, 26,170/31,476 ⇒ **149,743 / 183,847 = 81.45%** (183,847 × 0.8145 = 149,743.4), against **79.08%** last week | Up, small — still far below the 95% threshold, missed on every single day |
| **IPC ring opening around confirmed cases improved again** | Ituri opened/expected: 25/40, 20/40, 20/40, 31/34, 12/23, 22/34, 25/42 ⇒ **155 / 253 = 61.26%** (253 × 0.61265 = 155.0), against **55.40%** last week and 46.53% the week before | Up, moderate — still ~39% of rings never opened |
| **Community death-alert notification rose sharply** | Ituri community actors notified **2,197 community alerts of which 663 deaths** over the six published days = **110.5 death alerts/day**, against **81.5/day** last week (**+35.6%**). North Kivu's community alerts reached **396 of 650 expected (60.9%) on 10 October**, against 26.8–41.4% midweek | **Up, moderate.** Community notification is the channel that finds the cases and deaths the formal system never sees |
| **Africa CDC's own expected-contact measure improved** | Kaseya, 6 October: **23% of expected contacts traced**, against **16%** on 21 August and "less than 9%" in July — same source, same measure, +7 points in seven weeks. He also puts cases arising outside known contacts at **"more than 70%"**, against "up to 80%" on 2 September | Up, moderate but noisy — the WHO 420,000-expectation reading quoted on 25 Sep (~7%) is irreconcilable with this series and neither source publishes its denominator |
| **Independent weekly corroboration restored** | **WHO external situation report 21 (data as of 4 October)** is the first new WHO weekly report in the repo since report 19; its totals (8,603 / 4,148) match the CSV exactly, and WHO-sourced totals for 6 and 7 October (8,728/4,205 and 8,787/4,242) match the INSP narratives exactly. 46 of 64 affected zones reported a case in the last 21 days, **18 did not** (against 14 of 63 in report 19) | Up, small — reduces the model risk that the series itself is drifting |
| **Wider suspect net** | Suspects in isolation **846 (2 Oct) → 1,066 (6 Oct) → 945 (10 Oct)** | Up, small |

**Signals pointing DOWN (worse ascertainment).**

| Signal | Arithmetic / value at or near the anchor | Direction, magnitude |
|---|---|---|
| **Timely transfer of investigated suspects fell back** | Transferred 112+268+256+267+114+219+143 = **1,379 of 2,807 investigated ⇒ 49.13%** (2,807 × 0.49127 = 1,379.0), against **52.95%** last week; WHO calls **"timely isolation and referral the principal weakness of the alert-management cascade" (4 October)** | Down, moderate |
| **The contact-identification gap remains the structural gap** | Africa CDC (6 Oct): **more than 70% of new cases arise outside known contacts**; only **23% of expected contacts ever traced**. WHO's weekly series shows the listing base **shrinking relative to the caseload**: average contacts requiring daily follow-up **31,188 (21–27 Sep) → 30,906 (28 Sep – 4 Oct)** while cumulative cases grew 7%. Listing depth at the last full national day **31,476 / 8,914 = 3.531 contacts per case**, against 3.868 a week ago and WHO's own note of 13 | **Down, strong.** Cases arising outside any list cannot be found before they present |
| **WHO's own weekly follow-up rate drifted down** | **78.5% (28 Sep – 4 Oct) against 79.0% (21–27 Sep)**, "approximately one in five contacts not being reached each day"; INSP's higher 81.45% is computed on days when all provinces transmitted | Down, small |
| **North Kivu now carries ~40% of national incidence with saturated capacity** | MSF (5 Oct): North Kivu at **nearly 40% of newly confirmed cases nationwide, up from 24% at end-August**; 17 of 34 zones affected; **more than half of confirmed patients dying in 9 of 17 affected zones**; CTE bed occupancy **87.2–94.9%** with **no beds available at Butembo or Katwa**; MSF's Butembo coordinator: treatment capacity "stretched to its limit for weeks" | **Down, strong** |
| **Acceptance and security at the community interface deteriorated** | **Two bodies seized from the Bunia ISTM treatment centre on 5 October** after police fired warning shots and used tear gas; **youths stoned a rapid-response team at Biakato on 8 October** (twelve arrested); a **decontamination team was assaulted at CS Boikeni (North Kivu) on 7 October** and freed by security services; burial teams had to be escorted at Paida (Beni); **23 and 26 recorded instances of resistance to safe burials in Ituri on 10 and 9 October**; AP (7 Oct) and Al Jazeera (11 Oct) report families refusing to report deaths or allow sampling and rushing funerals in North Kivu; rumours that Beni Ebola and emergency services had closed (6–8 Oct), which responders explicitly link to care-seeking | Down, moderate |
| **Input stockouts at the detection interface** | **No household, health establishment or school received an IPC kit on any of 5, 6, 7, 8, 9 or 10 October**; North Kivu IPC scorecards averaged **31.6–37.8%**; Bas-Uélé still has **no standardised CTE and no ambulance** on 9 and 10 October | Down, moderate |
| **Point-of-entry alert yield remains negligible** | On 4 October **234,857 travellers** were recorded with 96.8% screened, and the entire national point-of-entry and point-of-control network notified **three** alerts, all in Ituri, of which one became a confirmed case | Down: volume without yield |
| **A confirmed case crossed the whole country undetected** | The Kenyan-confirmed case travelled **Buta (Bas-Uélé) → Kisangani (Tshopo) → Beni (North Kivu) → Kampala → Nairobi**, was sampled in Nairobi on 3 October and confirmed on 5 October. The case itself is out of DRC scope, but it is a documented instance of a symptomatic BDBV case passing through four DRC surveillance perimeters and two borders without being detected | **Down, moderate** — a rare direct observation of the escape mechanism this metric is about |
| **Analysis-base defects persist and one worsened** | Suspected-case counter frozen at **270 since 4 August**, suspected-death counter at **91 since 11 July**, suspects-under-investigation at **13,393 since 4 August**; the health-worker **death** count has not moved while health-worker cases rose 167 → 245; **no sitrep N°142**, so 3 October is a two-day lump (+102 cases); the 7 and 8 October parser outputs were defective (4 cases / 2 deaths) and the cells were left blank; on 10 October **Ituri and Sud-Ubangi transmitted no alert or contact data at all** | Down (documentation / comparability) |
| **The official-versus-independent divergence is unresolved** | The ministry told a press conference on 2 October that "the peak is really behind" it; Africa CDC and MSF on 6–7 October describe tracing failure and a "chaotic" response. `effectiveness_summary.json` records that **no outlet reconciles the two readings**, and no in-repo source quantifies what share of the Ituri decline is real transmission reduction as opposed to reduced detection | Down (widens uncertainty rather than moving the level) |

**Signals the permitted evidence does not let me assess.** No serosurvey of the affected population
exists anywhere in the repo for this outbreak — the only serology record is a 2018 **pre-outbreak,
non-outbreak-area, Zaire-ebolavirus** survey in Kasai-Oriental, which cannot bound the BDBV
asymptomatic fraction here — so "true cases" means *true symptomatic infections meeting the case
definition*, not true infections. No capture–recapture or line-list-completeness study for the 2026
outbreak exists in the repo. The live Bayesian outbreak-size nowcast record still carries **no
numerical output**, so no independent model check was possible. The share of the Ituri decline that is
detection loss is explicitly unquantified in the repo.

**Chosen distribution — DRC cases `reporting_rate`:** median **0.332**, 50% CI **[0.286, 0.382]**,
90% CI **[0.214, 0.490]** → factor median **3.01×**, 90% **2.04×–4.67×**.

*Construction.* The median sits just **below the 3× consensus point** (0.333) on which the WHO
Secretariat's upper bound, Africa CDC's 2 September restatement and the upper end of Africa CDC's
21 August band converge. It moves **up by 0.007** from last week's 0.325 for three traceable reasons.

First, **the positivity signal reversed back**. Last week's downward move rested almost entirely on
positivity rising in both provinces on fewer tests; this week national positivity fell 16.84% →
15.37% on **8.7% more** throughput, and in the growth province North Kivu it fell 15.56% → 14.63% on
**27.2% more** throughput. Falling positivity on rising volume is the configuration that says testing
is catching up with transmission, and it is the single most diagnostic field indicator available.

Second, the front end of the cascade was fully restored: verification 91.01% → **99.50%**,
validated-suspect investigation 99.08% → **100.00%**, alert volume +9.7% (WHO: +14.7%), ring opening
55.40% → **61.26%**, follow-up of listed contacts 79.08% → **81.45%**, Ituri community death alerts
81.5 → **110.5/day**.

Third, **Africa CDC's own expected-contact measure improved 16% → 23%** between 21 August and
6 October, and its case-origin measure eased from "up to 80%" to "more than 70%" outside known
contacts.

The move is deliberately **smaller than a full reversal of last week's −0.005 plus the new evidence**
would support, for four reasons. (i) The in-repo preprint on laboratory indicators warns explicitly
that positivity and volume changes require contextual corroboration before being read as transmission
or detection signals, and this indicator has now flipped sign three weeks running. (ii) Ituri's own
throughput *fell* 9.9%, so the national improvement is a North Kivu story. (iii) Timely transfer fell
52.95% → 49.13% and WHO calls it the cascade's principal weakness. (iv) The structural gap is
unchanged or worse: >70% of cases outside known contacts, listing depth down 3.868 → 3.531, North
Kivu at ~40% of incidence with saturated beds, acceptance visibly deteriorating, IPC kits out all
week, and a confirmed case that crossed four provinces and two borders undetected.

*Intervals.* The 50% interval **[0.286, 0.382]** spans the interior of the WHO 3–4× band and reaches
into the upper half of Africa CDC's 30–40%. The lower tail carries the WHO 4× bound together with the
23%-of-expected-contacts / >70%-of-cases-outside-contacts reading, North Kivu's capacity saturation
and the possibility that the Ituri decline is substantially detection loss; the upper tail carries the
"more than double" reading of the July WHO statement combined with the measured positivity fall on
rising volume, 18 zones silent for 21 days and the restored cascade. 90% width in rate space
**0.276**, **marginally narrower** than last week's 0.279, because WHO's independent weekly series
updated (report 21), because the count base is now corroborated four ways, and because positivity and
cascade volume point the **same** way again rather than in opposite directions.

**Implied true cumulative cases (context only):** 8,978 / 0.332 = **≈27,040**
(50%: 23,500–31,390; 90%: 18,320–41,950).

---

## 5. DRC — deaths

| Signal | Arithmetic / value | Direction, magnitude |
|---|---|---|
| **Ituri post-mortem swab coverage of burial alerts rose** | Alerts/burials/swabs: 94/83/68 (4 Oct), 96/59/65 (5), 100/78/69 (6), 106/78/74 (7), 99/57/62 (8), 91/57/63 (9), 108/70/82 (10). Alerts **694**, swabs **483** ⇒ **69.60%** (694 × 0.69597 = 483.0), against **67.21%** last week on the identical convention. On a **new-alert** basis (stripping the 8–10 carried-over alerts each day: 636 new alerts) swab coverage is **483 / 636 = 75.94%**. Burials carried out **482 / 694 = 69.45%** (694 × 0.69452 = 482.0), against 69.26% — flat; failures attributed to refusals at Bambu, Mambasa, Mangala, Fataki, Mandima, Komanda, Nyankunde, Mongbwalu and Nia-Nia | **Up, moderate** — this is the mechanism that maps most directly to community capture, and it is the only like-for-like weekly comparison available |
| **North Kivu swabbed every newly alerted death, but its burial backlog grew** | Published days: 44 new alerts/45 burials/44 swabs (4 Oct), 45/45/45 (5), 58/56/58 (8), 36 new (87 expected)/50/36 (9), 64 new (101 expected)/53/64 (10). **Swabs = new alerts on every published day: 247/247 = 100%** ("without failure" on 8, 9 and 10 October), against 97.20% last week. But on the *expected-death* denominator (new + carried over) coverage is **247 / 421 = 58.67%**, burial completion fell to **52.5% (10 Oct)** and **48 alerts were carried over to the following day** | **Mixed.** Swabbing of newly notified deaths is complete; the carried-over backlog is a **delay** signal (late-reporting task), except where a backlogged body is ultimately buried unswabbed, which is permanent loss |
| **Combined swab coverage of alerted deaths** | New-alert basis: (483 + 247) / (636 + 247) = **730 / 883 = 82.67%**. Total/expected-alert basis: (483 + 247) / (694 + 421) = **730 / 1,115 = 65.47%**. Neither is comparable with last week's 74.01% raw / 79.45% mix-neutral, because **North Kivu changed its denominator convention mid-week**. The comparable series is Ituri's own: **67.21% → 69.60%, a ratio of 1.0356** | Up on the only comparable basis; and it is an upper-bound-style indicator, since deaths never alerted are invisible to it |
| **Community-death share fell, and the decomposition is favourable** | INSP daily community/total confirmed deaths, 4–10 Oct: 23/34, 20/30, 17/27, 26/37, 14/33, 30/40, 13/21 ⇒ **143 / 222 = 64.41%** (222 × 0.64414 = 143.0), against **70.39%** last week. Decomposed: community confirmed deaths **21.00 → 20.43/day (−2.7%)**; deaths inside treatment centres **8.83 → 11.29/day (+27.9%)**. The share fell because CTE deaths rose in absolute terms while community deaths were flat — i.e. more patients are reaching care before they die. Africa CDC independently puts deaths outside treatment centres at **"at least 60%"** on 6 October, consistent with 64.41% | **Up, moderate** — but the metric ranged from **42.4% to 75.0% inside this one week** |
| **Community death-alert notification rose a lot** | Ituri community actors notified **663 community death alerts over six published days (110.5/day)**, against 81.5/day last week (+35.6%), broadly matching the burial pillar's 694 alerts. North Kivu's community alerts reached 396 of 650 expected (60.9%) on 10 October | **Up, moderate** — for the *ever-reported* target specifically, more deaths entering the alert stream raises the chance of eventual swab confirmation |
| **The death channel carries a third of all case detection** | Of the 399 positives reported with a living/deceased split in Ituri and North Kivu over the week (212 + 187), **138 (34.59%) came from samples of deceased persons** (Ituri 84 of 212, North Kivu 54 of 187). The in-repo 2025 Sudan-virus benchmark put the analogous yield at **21.4%** | Context: the death stream is a genuinely separate, comparatively productive detection channel, which is why r_D > r_C |
| **Care capacity: epicentre slack, growth province saturated** | Ituri **1,015 beds at 30.6–35.5% occupancy** (316–336 patients). North Kivu CTE occupancy **87.2–94.9%**, **148–149 of ~500–523 hospitalised patients (28–31%) outside standardised structures** — essentially flat against 28.3% at the previous anchor; MSF puts the national figure at **34%** (28 Sep); WHO reports North Kivu centres short of staff and supplies "that contribute to patient deaths" | Flat — this is what earns the funnel's "capture inside ≈ 0.95" leg, but it did not improve this week |
| **Burial-interface acceptance clearly deteriorated** | **Two bodies seized from the Bunia ISTM treatment centre (5 Oct)**; a body handled outside safe-burial protocol at Mataba (6 Oct); a decontamination team assaulted at CS Boikeni (7 Oct); a rapid-response team stoned at Biakato (8 Oct); **23–26 recorded instances of resistance to safe burials per day in Ituri (9–10 Oct)**; AP and Al Jazeera report families refusing to report deaths or allow sampling and rushing funerals in North Kivu; **no IPC kits supplied on any of 5–10 October** | **Down, moderate** |
| **Probable and never-notified deaths excluded from confirmed counts** | The national cumulative *suspected deaths* series has been **frozen at 91 since 11 July**; INSP's standing footnote that deaths among confirmed cases are underestimated because confirmation is late is unretracted; and the in-repo **Mongbwalu record review** found **45 community deaths (26 CECA 20, 19 Mongbwalu) that had never been notified**, which `context_summary.json` reads as "substantial under-ascertainment of community deaths" | Down — direct in-repo evidence of the never-reported mechanism, though from an April–May window |
| **CFR structure (§3)** | r_D / r_C ≈ **1.374** (1.04–1.80); WHO's own IHR EC assessment treats deaths as the **more reliably ascertained** stream | Deaths better ascertained than cases, moderately |

**Bottom-up funnel, recalibrated to the observed 64.41% community share.** Let s = true share of
deaths occurring outside designated treatment/transit centres, c = capture there, capture inside
= 0.95. Then r_D = s·c + 0.95(1−s), and the *observed* share outside, s·c / r_D, must equal **0.6441**:

* s·c = 0.6441 r_D and 0.95(1−s) = 0.3559 r_D ⇒ s·c / [0.95(1−s)] = 0.6441/0.3559 = **1.80978**
  ⇒ **s·c = 1.719291 (1−s)**.
* Last week's chosen point (r_D = 0.440, observed share 0.7039) implies
  s·c = 0.7039 × 0.440 = **0.309716** and 0.95(1−s) = 0.2961 × 0.440 = **0.130284**
  ⇒ 1−s = 0.137141 ⇒ **s = 0.862859**, **c = 0.309716 / 0.862859 = 0.358942**.
* **(a) Holding c = 0.358942:** s(0.358942 + 1.719291) = 1.719291 ⇒ s = 1.719291/2.078233 =
  **0.827285**; r_D = 0.358942 × 0.827285 + 0.95 × 0.172715 = 0.296948 + 0.164079 = **0.4610**
  (check 0.296948/0.461027 = 0.6441 ✓).
* **(b) Holding s = 0.862859:** c = 1.719291 × 0.137141 / 0.862859 = 0.235785/0.862859 = **0.273234**;
  r_D = 0.235785 + 0.130284 = **0.3661** (check 0.235785/0.366069 = 0.6441 ✓). This reading requires
  community capture to have **fallen 24% in one week**, which the measured swab coverage (Ituri up
  67.21% → 69.60%; North Kivu swabbing every new alert) flatly contradicts; it is retained only as
  the lower bound.
* **(c) c scaled by the measured change in Ituri swab coverage (× 1.035560 ⇒ c = 0.371706):**
  s = 1.719291/(0.371706 + 1.719291) = 1.719291/2.090997 = **0.822235**;
  r_D = 0.371706 × 0.822235 + 0.95 × 0.177765 = 0.305630 + 0.168877 = **0.4745**
  (check 0.305630/0.474507 = 0.6441 ✓).

→ The funnel identifies r_D only up to one assumption; the two empirically supported readings sit at
**0.461 – 0.475**, midpoint **0.468**, against **0.419 – 0.428** (midpoint 0.4238) last week. The whole
of that upward move is driven by the community-share fall 70.39% → 64.41%, which is a **seven-day INSP
window** on a metric that ranged from **42.4% to 75.0% within this very week** and from 61.3% to 75.0%
across WHO's weekly series over the past month. It should not be allowed to carry the estimate alone.

**Chosen distribution — DRC deaths `reporting_rate`:** median **0.460**, 50% CI **[0.389, 0.540]**,
90% CI **[0.299, 0.688]** → factor median **2.17×**, 90% **1.45×–3.34×**.

*Construction.* Two independent constructions bracket the choice: the **CFR link** gives
1.3737 × 0.332 = **0.4561**, and the **funnel** gives **0.4610 (c constant) to 0.4745 (c scaled by the
measured Ituri swab-coverage gain)**, midpoint 0.468. The chosen median **0.460** sits between the CFR
link and the funnel's conservative end, deliberately **below** the funnel midpoint, because (i) the
funnel's entire movement this week comes from a volatile seven-day community-share window that swung
42.4%–75.0% inside the week; (ii) acceptance at the burial interface clearly worsened (bodies seized
at Bunia, a team stoned at Biakato, 23–26 resistance instances per day, IPC kits out all week); and
(iii) North Kivu's burial backlog grew to 48 carried-over alerts, with burial completion down to 52.5%
on 10 October — a backlog that converts into permanent loss whenever a body is finally buried
unswabbed.

The chosen median implies r_D / r_C = 0.460 / 0.332 = **1.3855**, i.e. an implied φ_t of
0.522 / 1.3855 = **0.3768** — marginally *below* the 0.380 central assumption, inside the stated
0.28–0.50 range, and comfortably below the zone-derived ratio (Bunia 1.449) and the cohort-derived
ratio. I record this explicitly rather than forcing φ_t; it is the price of letting the funnel pull the
death level up a little, and it is internally consistent with the joint check in §6.

*Why it rises 0.440 → 0.460.* Three drivers, all measured: (i) **up** — the community-death share fell
70.39% → **64.41%** for an unambiguously favourable reason (CTE deaths **+27.9%/day** while community
deaths were flat at −2.7%/day), Ituri swab coverage of burial alerts rose 67.21% → **69.60%** on an
identical convention, North Kivu swabbed **every** newly alerted death without failure, and Ituri
community death alerts rose 81.5 → **110.5/day**; (ii) **mechanically up** — r_C rose 0.325 → 0.332,
taking the CFR link from 0.4465 to 0.4561 at an unchanged r_D/r_C of 1.3737; (iii) **down, holding the
rise back** — bodies seized from a treatment centre, a stoned response team, an assaulted
decontamination team, 23–26 daily refusals of safe burial, no IPC kits for six consecutive days, a
growing North Kivu burial backlog, a suspected-death counter frozen since 11 July, and the in-repo
Mongbwalu finding of 45 community deaths never notified. The net is a 4.5% increase, smaller than the
funnel alone would imply (which would give ~0.468).

*Intervals.* 90% width **0.389** in absolute terms (relative width 0.389/0.460 = **0.846**, against
0.380/0.440 = 0.864 last week), i.e. **relatively narrower**, because the CFR link (0.4561) and the
funnel band (0.4610–0.4745) now **bracket tightly** instead of straddling a gap. It stays **wider than
the case interval** because the level benchmark (3–4×) is a *case*-size statement and the death rate
is reached only through the CFR link and the (non-identified) funnel — there is no direct institutional
statement in the repo about death ascertainment. The lower tail reaches 0.299, which accommodates the
funnel's constant-s reading (0.366) without endorsing it; the upper tail reaches 0.688, which
accommodates a world in which the death channel is close to the 82.67% new-alert swab coverage times a
modest never-alerted fraction.

**Implied true cumulative deaths (context only):** 4,336 / 0.460 = **≈9,425**
(50%: 8,030–11,145; 90%: 6,300–14,500).

---

## 6. Why the two metrics differ

**Deaths are better ascertained than cases (r_D 0.460 > r_C 0.332, ratio 1.386), and the difference is
earned from the data, not assumed.**

* **Mechanism.** Deaths are discrete, visible events that trigger a dedicated pillar: **100%** of North
  Kivu's newly alerted deaths and **69.60%** of Ituri's alerted deaths were swabbed in the anchor week,
  **35.6%** of confirmed deaths occurred inside treatment centres where capture is near-complete, and
  **34.59%** of all laboratory confirmations in the two main provinces came from post-mortem samples.
  Mild and moderate survivors, by contrast, never present: at the anchor only **2,356 recoveries**
  against **4,336 deaths** among 8,978 reported cases, with **2,286 cases (25.46%) carrying no
  recorded outcome at all**.
* **Quantified by the elevated apparent CFR.** Crude **48.30%** / censoring-adjusted **52.24%**
  against **33.33%** in Bunia, **34.75%** in Rwampara, **35.85%** in Nizi and **21.96%** in Bambu, and
  against the labelled **32.8% (25.8–40.2)** pooled, **31.4% / 25.1%** under-ascertainment-adjusted and
  **25–51%** historical benchmarks ⇒ r_D/r_C ≈ **1.374** before the funnel pulls the chosen value to
  **1.386**.
* **Independently endorsed.** The WHO Secretariat's IHR EC assessment uses mortality rather than
  cases as its growth indicator precisely because of "higher relative ascertainment of fatal
  outcomes", and its mortality-based Rt (1.55) exceeds its case-based Rt (1.24).
* **But the gap is bounded above, and it widened only slightly this week.** It is held below the
  zone-derived value (1.449) and far below the frontline-worker value (2.52, whose numerator is
  stale), because those subgroups get earlier and better care. It rose from 1.354 to 1.386 because the
  community-death share fell for a favourable reason and because Ituri's swab coverage and North Kivu's
  per-alert swabbing both improved — but it is held well short of the funnel's 0.468 because the
  suspected-death counter has been frozen at 91 since 11 July, burial refusals ran at 23–26 a day in
  Ituri, bodies were seized from a treatment centre, and the Mongbwalu review documents community
  deaths that were never notified at all.

**Joint coherence check.** Implied true crude CFR at the anchor = 9,425 / 27,040 = **34.86%**;
un-censoring with the same factor used for the reported series (0.48296 / 0.52241 = 0.92449) gives an
eventual true CFR of 34.86% / 0.92449 = **37.70%** — inside the labelled 25–51% band, above the pooled
meta-analytic point (32.8%) and below its CI upper edge (40.2%), and above the adjusted-CFR benchmarks
(25.1–31.4%), which is where a setting with ~64% of deaths outside care, no licensed therapeutic and a
saturated growth-province treatment network belongs.
At the 50% bounds: (r_C 0.286, r_D 0.389) → 11,146/31,392 = 35.51% crude ≈ **38.41%** eventual;
(0.382, 0.540) → 8,030/23,503 = 34.17% ≈ **36.96%**. At the joint extremes: (0.214, 0.299) →
14,502/41,953 = 34.57% ≈ **37.39%**; (0.490, 0.688) → 6,302/18,322 = 34.40% ≈ **37.21%**. Every
combination stays inside the 25–51% band, so the two metric distributions are mutually consistent as
well as individually defensible.

---

## 7. Implied corrected totals (context only — the CSV reports rates and factors)

| Metric | Reported at anchor (2026-10-10) | Implied true (median) | 50% interval | 90% interval |
|---|---|---|---|---|
| cases | 8,978 | ≈27,040 | 23,500 – 31,390 | 18,320 – 41,950 |
| deaths | 4,336 | ≈9,425 | 8,030 – 11,145 | 6,300 – 14,500 |

---

## 8. Change versus the 2026-10-06 prior, and how the prior fared

**Prior (2026-10-06, anchor 2026-10-02).** Two files exist: `2026-10-06.csv` (cases median **0.320**,
deaths **0.435**) and the revised `2026-10-06_v2.csv` (cases **0.325**, 50% [0.280, 0.376], 90%
[0.208, 0.487]; deaths **0.440**, 50% [0.371, 0.518], 90% [0.283, 0.663]). The **v2** is treated as the
operative prior; both use the same DRC-only, 19-quantile schema, so the files are directly comparable.

**How the prior's reasoning held up.**
* The prior cut the **case** rate 0.330 → 0.325 almost entirely on one argument: positivity rising in
  both provinces on fewer tests (national 13.61% → 16.84% on −10.5% throughput; North Kivu 9.81% →
  15.56% on −18.5%), read as detection falling behind transmission. **That argument reversed within
  the week.** National positivity fell to 15.37% on **+8.7%** throughput and North Kivu to 14.63% on
  **+27.2%** throughput. Positivity has now flipped sign in three consecutive weeks, which fully
  vindicates the in-repo preprint's warning that it cannot be read as a transmission or detection
  signal without corroboration — and argues, as the prior itself concluded, for **small** weekly moves.
  I have kept this week's move small (+0.007) for exactly that reason, even though the raw signal
  would support more.
* The prior's reading of the alert-verification collapse (91.01%, driven by a single 57.9% day on
  30 September) as "a one-day failure rather than a trend" was **correct**: verification recovered to
  99.50% this week, with 100% on five of seven days.
* The prior's note that WHO's weekly series was 12 days stale and could not be refreshed has been
  **resolved**: WHO external situation report 21 (data to 4 October) is now in the repo, agrees with
  the CSV exactly, and the WHO updates of 8 and ~11 October reproduce the 6 and 7 October INSP values
  exactly. The prior's extra interval width for "loss of independent corroboration" is no longer
  needed, which is why the case interval narrows slightly.
* The prior's **death** funnel band (0.419–0.428) proved fragile in the direction the prior itself
  warned about: a single week's change in the community share (70.39% → 64.41%) moved the band to
  0.461–0.475, a swing of +0.045. The prior's decision to hold the median (0.440) **above** the funnel
  band rather than tracking it was vindicated — the funnel has now moved back across the prior's
  median from below.
* The prior's contact-tracing reading was partly superseded. It leaned on the ~7%-of-expected-contacts
  figure (WHO via Al Jazeera, 25 Sep). Africa CDC's own series, on its own denominator, now reads
  **16% (21 Aug) → 23% (6 Oct)**, three times higher. The two cannot both be right; I have stopped
  treating the 7% as the governing reading and now carry both, directionally only.

**What I changed, and why.**

* **Cases 0.325 → 0.332.** Positivity reversed favourably in the growth province on 27% more testing;
  verification 91.01% → 99.50%; validated-suspect investigation 99.08% → 100.00%; ring opening 55.40%
  → 61.26%; listed-contact follow-up 79.08% → 81.45%; Ituri community death alerts 81.5 → 110.5/day;
  Africa CDC's expected-contact measure 16% → 23% and its case-origin measure "up to 80%" → ">70%";
  WHO report 21 restored independent corroboration. Held back from rising further by timely transfer
  falling 52.95% → 49.13% (WHO: the cascade's "principal weakness"), listing depth 3.868 → 3.531,
  North Kivu at ~40% of incidence with 87–95% bed occupancy and no beds at Butembo or Katwa,
  deteriorating acceptance, six consecutive days with no IPC kits, and a confirmed case that crossed
  four provinces and two borders undetected.
* **Deaths 0.440 → 0.460.** Community-death share 70.39% → 64.41% with CTE deaths rising 27.9%/day
  and community deaths flat; Ituri swab coverage 67.21% → 69.60% on an identical convention; North
  Kivu swabbing every newly alerted death without failure; Ituri community death alerts +35.6%; and
  r_C rising, which takes the CFR link to 0.4561. Held below the funnel band's midpoint (0.468) by the
  body seizure at Bunia, the stoned team at Biakato, 23–26 daily burial refusals, the growing North
  Kivu burial backlog, the frozen suspected-death counter and the Mongbwalu never-notified deaths.
* **φ_t held at 0.38**; **φ_r held at 0.522** (10-day lag; cases and deaths accelerated together at
  +7.2% and +7.3%); **r_D/r_C 1.3737 as the reference, 1.3855 as implied by the chosen pair**
  (implied φ_t 0.3768).
* **Case interval narrowed slightly** (90% width 0.279 → 0.276) because WHO's weekly series updated
  and the two most diagnostic field signals now point the same way. **Death interval narrowed in
  relative terms** (0.864 → 0.846 of the median) because the CFR link and the funnel now bracket
  tightly rather than straddling a gap; in absolute terms it is wider (0.380 → 0.389) only because the
  median moved up.
* **Anchor advanced** 2026-10-02 → **2026-10-10** (8,442/4,080 → 8,978/4,336), an eight-day step with
  one missing day (3 October) inside it.

---

## 9. Main uncertainties

1. **The level benchmark is stale and unexplained.** WHO's 3–4× triangulation has a data cut
   **59 days** before the anchor, over which reported cases rose 93%, and the report gives no method
   detail beyond "triangulation across multiple methods and data sources" and no interval. Africa
   CDC's 3× / 30–40% are single wire quotes with no denominator, last restated on 2 September. **No
   level benchmark was updated this round.**
2. **Positivity has now flipped sign three weeks running.** National 13.61% → 16.84% → 15.37%; North
   Kivu 9.81% → 15.56% → 14.63%; Ituri 16.53% → 18.17% → 17.05%, each time with large throughput
   swings. The in-repo preprint warns that an indicator behaving this way cannot be read as a
   transmission or detection signal without corroboration. This remains the largest single source of
   instability in the case estimate, in both directions.
3. **The two expected-contact measures differ by a factor of three.** Africa CDC's own series reads
   9% → 16% → 23%; the WHO 420,000-expectation quoted on 25 September implies ~7%. Neither publishes
   its denominator. If the 7% basis is the right one, the case rate belongs nearer the lower quartile.
4. **Whether "true size of the epidemic" means cases or cases-and-deaths.** It is read here as
   **cases**; if it also covered deaths, the death reporting rate would sit near 0.25–0.33 — at or
   below the 5th percentile of the death distribution — and r_D/r_C would collapse to ~1. The same
   report's separate remark about "higher relative ascertainment of fatal outcomes" argues for the
   cases-only reading.
5. **The CFR benchmarks conflict and none has authority precedence.** φ_t = 0.38 is a judgement
   between an adjusted historical cluster at 0.25–0.33 and a 2026 setting worse than the historical
   comparator. At φ_t = 0.328 the death reporting rate implied by the CFR link would be ≈0.528; at
   φ_t = 0.50 it would be ≈0.347.
6. **The frontline-worker benchmark broke this week.** WHO's key figures for 4 October give 245
   health-worker cases against 47 health-worker deaths (19.18%), but the death numerator has not moved
   since mid-September while the case numerator rose from 167. Either health-worker mortality really
   has collapsed (which would pull φ_t down sharply and r_D/r_C up) or the indicator is stale. I have
   assumed the latter and used it only as a soft lower reference.
7. **φ_r (censoring adjustment).** The 10-day death-lag choice is coarse, and the **missing 3 October
   row removes the exact 7-day lag point**; φ_r anywhere in [0.504, 0.538] is defensible, which moves
   r_D/r_C between ~1.33 and ~1.42 at φ_t = 0.38 and hence the CFR-linked death level between ~0.441
   and ~0.471.
8. **The funnel is not identified, and its input is volatile.** Constant-c gives 0.4610,
   swab-coverage-scaled c gives 0.4745 and constant-s gives 0.3661; the choice among them is a
   judgement about whether community capture rose or fell. The community-death share that drives all
   three ranged from **42.4% to 75.0% inside this one anchor week**.
9. **North Kivu changed its burial denominator mid-week.** It reported "alerts" on 4, 5 and 8 October
   and "expected deaths (new + carried over)" on 9 and 10 October, so the combined swab-coverage
   series is not comparable week-on-week; the 100% figure is a *new-alert* measure and the 58.67%
   figure is an *expected-death* measure of the same five days.
10. **Backlog versus permanent loss.** North Kivu carried 37–51 burial alerts over each day and 48
    into 11 October; Ituri carried 8–10. A backlogged alert that ends in a swabbed burial is reporting
    *delay*, which belongs to the late-reporting task; one that ends in an unswabbed burial is
    permanent loss. The repo does not let me split them.
11. **North Kivu is the dominant directional risk.** ~40% of national incidence (up from 24% at
    end-August), 17 of 34 zones affected, provincial CFR 57.09%, CTE occupancy 87–95% with no beds at
    Butembo or Katwa, >50% of confirmed patients dying in 9 of 17 affected zones — yet it swabbed
    every newly alerted death and its testing volume rose 27%. If its *case* ascertainment is
    materially worse than the national average implies, the case rate belongs nearer the 0.286 lower
    quartile.
12. **Is the Ituri decline real?** `effectiveness_summary.json` still records that no outlet
    quantifies what share of any Ituri decline is real transmission reduction as opposed to reduced
    detection, and the ministry's "the peak is really behind us" (2 October) sits unreconciled against
    Africa CDC's and MSF's descriptions of tracing failure and a chaotic response (6–7 October).
    Ituri's own testing throughput fell 9.9% this week.
13. **No serology anywhere in the repo for this outbreak.** The only serosurvey record is a 2018
    **pre-outbreak, non-outbreak-area, Zaire-ebolavirus** study in Kasai-Oriental, which cannot bound
    the BDBV asymptomatic fraction. "True cases" therefore means *true symptomatic infections meeting
    the case definition*; a material asymptomatic fraction would push the case reporting rate lower.
14. **Residual series-quality defects.** Suspected-case, suspected-death and
    suspects-under-investigation columns frozen at 4 Aug, 11 Jul and 4 Aug; **no sitrep N°142**, so
    3 October is a two-day lump of +102 cases and +34 deaths; the 7 and 8 October parser outputs were
    defective (4 cases / 2 deaths) and were correctly left blank; Ituri and Sud-Ubangi transmitted no
    alert or contact data at all on 10 October; three of seven days had partial provincial alert
    reporting. None affects the anchor values, which are corroborated four ways (§2).
15. **Vaccination is not a CFR argument.** Bas-Uélé's ERVEBO stock was exhausted from 8 October at
    1,500 of a 13,202 target (11.4%); Haut-Uélé had used 399 of 500 doses received. Every in-repo
    source states that protection against Bundibugyo is unproven, so φ_t is still the
    no-effective-vaccine value.
16. **Mobility layers are structural, not observational.** The mirror is unchanged since 2026-07-27
    (IDP matrices stop 2025-12-22). They support the *where* of under-observation but cannot quantify
    a reporting rate. The live Bayesian outbreak-size nowcast record still carries no numerical output,
    so no independent model check was possible.

---

## 10. Self-check performed

* **Range:** `reporting_rate` ∈ (0,1] on both metrics (0.214–0.688); `underreporting_rate` ∈ [0,1)
  (0.312–0.786); `underreporting_factor` ≥ 1 (1.45–4.67). ✔
* **Cross-quantity coherence** — same distribution under monotone transforms, bounds swapped, checked
  on the median and every one of the 18 bounds per metric:
  * **Cases.** 1 − 0.332 = 0.668 ✔; `underreporting_rate` lo90 = 1 − `reporting_rate` hi90 =
    1 − 0.490 = 0.510 ✔; 1 − 0.444 = 0.556, 1 − 0.419 = 0.581, 1 − 0.399 = 0.601, 1 − 0.382 = 0.618,
    1 − 0.371 = 0.629, 1 − 0.360 = 0.640, 1 − 0.349 = 0.651, 1 − 0.340 = 0.660, 1 − 0.324 = 0.676,
    1 − 0.316 = 0.684, 1 − 0.308 = 0.692, 1 − 0.297 = 0.703, 1 − 0.286 = 0.714, 1 − 0.273 = 0.727,
    1 − 0.259 = 0.741, 1 − 0.241 = 0.759, 1 − 0.214 = 0.786 ✔.
    Factors: 1/0.490 = 2.0408→2.04, 1/0.444 = 2.2523→2.25, 1/0.419 = 2.3866→2.39,
    1/0.399 = 2.5063→2.51, 1/0.382 = 2.6178→2.62, 1/0.371 = 2.6954→2.70, 1/0.360 = 2.7778→2.78,
    1/0.349 = 2.8653→2.87, 1/0.340 = 2.9412→2.94, 1/0.332 = 3.0120→3.01, 1/0.324 = 3.0864→3.09,
    1/0.316 = 3.1646→3.16, 1/0.308 = 3.2468→3.25, 1/0.297 = 3.3670→3.37, 1/0.286 = 3.4965→3.50,
    1/0.273 = 3.6630→3.66, 1/0.259 = 3.8610→3.86, 1/0.241 = 4.1494→4.15, 1/0.214 = 4.6729→4.67 ✔.
  * **Deaths.** 1 − 0.460 = 0.540 ✔; 1 − 0.688 = 0.312, 1 − 0.623 = 0.377, 1 − 0.587 = 0.413,
    1 − 0.561 = 0.439, 1 − 0.540 = 0.460, 1 − 0.521 = 0.479, 1 − 0.505 = 0.495, 1 − 0.490 = 0.510,
    1 − 0.474 = 0.526, 1 − 0.446 = 0.554, 1 − 0.431 = 0.569, 1 − 0.417 = 0.583, 1 − 0.404 = 0.596,
    1 − 0.389 = 0.611, 1 − 0.373 = 0.627, 1 − 0.354 = 0.646, 1 − 0.332 = 0.668, 1 − 0.299 = 0.701 ✔.
    Factors: 1/0.688 = 1.4535→1.45, 1/0.623 = 1.6051→1.61, 1/0.587 = 1.7036→1.70,
    1/0.561 = 1.7825→1.78, 1/0.540 = 1.8519→1.85, 1/0.521 = 1.9194→1.92, 1/0.505 = 1.9802→1.98,
    1/0.490 = 2.0408→2.04, 1/0.474 = 2.1097→2.11, 1/0.460 = 2.1739→2.17, 1/0.446 = 2.2422→2.24,
    1/0.431 = 2.3202→2.32, 1/0.417 = 2.3981→2.40, 1/0.404 = 2.4752→2.48, 1/0.389 = 2.5707→2.57,
    1/0.373 = 2.6810→2.68, 1/0.354 = 2.8249→2.82, 1/0.332 = 3.0120→3.01, 1/0.299 = 3.3445→3.34 ✔.
  (All within 3-dp / 2-dp rounding; the upper tail of `reporting_rate` is the lower tail of the other
  two quantities, as required.)
* **Ordering** `lo90 ≤ lo80 ≤ … ≤ lo10 ≤ median ≤ hi10 ≤ … ≤ hi90` verified row by row on all 6 rows. ✔
* **Case/death difference justified from the evidence** (§3, §5, §6): r_D/r_C = 1.386 at the median,
  derived from φ_r/φ_t and cross-checked against the funnel, the swab-coverage data and the
  post-mortem share of confirmations. ✔
* **6 rows** (3 quantities × 2 metrics), `country` = `DRC`, `anchor_date` = 2026-10-10 on every row;
  header exactly
  `forecast_date,anchor_date,country,metric,quantity,lo90,lo80,lo70,lo60,lo50,lo40,lo30,lo20,lo10,median,hi10,hi20,hi30,hi40,hi50,hi60,hi70,hi80,hi90`;
  rates to 3 dp, factors to 2 dp; **no** `horizon` / `days_from_anchor` columns. ✔
* **Every current-outbreak figure traces to a file listed in §1**, and every CSV value traces to the
  construction in §4 and §5. All arithmetic done by hand and shown; **no scripts or code were run**. ✔
