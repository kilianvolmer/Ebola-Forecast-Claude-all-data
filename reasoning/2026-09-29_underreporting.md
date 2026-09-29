# Present-state underreporting nowcast — 2026 Bundibugyo virus disease outbreak, **DR Congo only**

**forecast_date:** 2026-09-29 (pipeline runtime contract)
**Information cutoff:** 2026-09-29T00:00:00Z
**Output:** `/home/user/Ebola-Forecast-Claude-all-data/forecasts/underreporting/2026-09-29.csv`
**Prior (in-repo, used as a prior and compared against, not copied):**
`reasoning/2026-09-22_underreporting.md` + `forecasts/underreporting/2026-09-22.csv`
(no `prior_forecasts/` mount this run)

This is a **present-state nowcast keyed to `anchor_date`** of the *permanent* undercount — the share of
true BDBV cases (by symptom onset) and true BDBV deaths (by date of death) up to `anchor_date` that is
**never** reported as a confirmed case / confirmed death, *including* reports that arrive after the
anchor. Reports still pending are **not** underreporting here; reporting delay is the separate
late-reporting task. It is **not** a +1..+4 forecast of counts, regime or spillover, and it has **no**
horizon columns. `country` = `DRC`; Uganda, France and Germany are out of scope this run.

---

## 1. Sources actually read this run (all in-repo)

| File | Used for |
|---|---|
| `data/processed/DRC_numerical_data_daily.csv` | DRC daily cumulative confirmed cases / deaths / recoveries / suspects; series now runs to **2026-09-26 (8,067 / 3,901)**. Recoveries last populated **2026-09-22 (1,951)**; 23–26 Sep carry blank recoveries. Deaths blank on 2026-09-16. Suspected-case column frozen at 2026-08-04 (270), suspected-death column frozen at 2026-07-11 (91), suspects-under-investigation frozen at 2026-08-04 (13,393). |
| `data/processed/DRC_numerical_data_daily_metadata.json` | Provenance (INRB-UMIE/BDBV2026-Data mirror of INSP sitreps). GitHub series `latest_date` **2026-09-21** (7,773 / 3,759 / 1,935 / 839); `insp_fallback` for **2026-09-26** (SitRep **N°135**, `https://insp.cd/sitrep-n135-mve-bdbv-26-09-2026/`: 8,067 / 3,901) plus gap fallbacks for 20, 22, 23, 24 and 25 September (N°129, 131, 132, 133, 134). **Defect carried forward:** the 23/24/25 September fallbacks carry `national_cumulative_recovered_cases` of "70", "56" and "43" — daily, not cumulative, values, i.e. parse artefacts; the combined CSV correctly leaves recoveries blank on those days. |
| `data/spread-summaries/spread_summary.json` | DRC national record with the INSP daily narratives N°129–N°135 (the community-death / intra-CTE split of every day's confirmed deaths) and **WHO external situation report 19, data as of 20 September**; provincial records (Ituri, North Kivu, Haut-Uélé, Tshopo, Bas-Uélé, South Kivu, Sud Ubangi); zone records (Bunia, Rwampara, Nizi, Mongbwalu, **Mandima**, Kilo, Lita, Katwa, Beni, Mabalako, Oicha, Kalunguta, Mutwanga, Wamba, Pawa, Viadana, Goma, Miti-Murhesa …). |
| `data/npi-summaries/npi_summary.json` | Daily national alert cascade 20–26 Sep; Ituri safe-burial alerts / post-mortem swabs / swab failures 20–24 Sep; North Kivu safe-burial alerts / swabs 20–26 Sep; laboratory samples and positives by province 20–26 Sep; national contact follow-up 20–26 Sep; North Kivu IPC rings, household decontamination and IPC-kit provision; point-of-entry traveller volumes and alert yield; bed capacity and occupancy; North Kivu community-alert notification against the 450/day expectation; the **Paida/Katula cemetery attack on a safe-burial team (24 Sep)**. |
| `data/context-summaries/context_summary.json` | Surveillance/data-quality, health-system and access records to 26 September: health-worker infections; **North Kivu standards-compliant bed capacity 228 → 308 (21 Sep) → 354 (24 Sep)** and the falling share of patients outside the normed network; national contact-follow-up series 20–26 Sep with provincial splits; **bodies intercepted at points of entry/control left unswabbed (23 and 24 Sep)**; **a validated live alert that escaped at Poipo and a confirmed case released from CH Soccer (Nyankunde) with staff complicity (24 Sep)**; Bas-Uélé still without a treatment centre; WHO week-to-20-Sep IPC assessment (mean facility score 39.5%). |
| `data/pharma-summaries/pharma_summary.json` | Case-management capacity 20–26 Sep: 49 treatment centres/units, 1,535 active beds, 821 patients (national occupancy 59.1%) on 20 Sep; Ituri 1,015 beds at 37.9–43.5% occupancy; North Kivu capacity rise and the "care remains partially outside the standards" challenge on 26 Sep. |
| `data/web_research/flexible_summary.json` | Benchmarks (all **unchanged** this round): EID early release (16 Sep) 2007 Uganda reanalysis — under-ascertainment-adjusted CFR **31.4% (21.8–42.8) pre-** and **25.1% (16.3–34.6) post-intervention**, case under-ascertainment ≈**15% (2.7–31.7%)**; pooled meta-analysed BDBV CFR **32.8% (25.8–40.2)** (Sigfrid et al., 3 Sep); scoping-review band **25–51%**; **WHO Secretariat IHR EC triangulation "3 to 4 times larger"** (meeting 18 Aug, report 28 Aug; assessment period 17 May – 12 Aug) with mortality treated as the more reliable growth indicator "given higher relative ascertainment of fatal outcomes"; the same report's contact indicators (~13 listed contacts per case, ~20% of cases found through listed contacts, ~40% ever linked to a chain). **New this round:** peer-reviewed benchmark on the **yield of mortality surveillance** (2025 Sudan virus outbreak, Uganda; *J Epidemiol Glob Health*, 21 Sep 2026): 3 of 14 cases (**21.4%**) identified through death-alert investigations and 112 of 534 contacts (21%) found that way. |
| `data/web_research/other_findings_summary.json` | **Level benchmark unchanged** (record `end_date` 2026-09-02): Africa CDC via AP/ABC (2 Sep) "three times the recorded figure"; 21 Aug "only 30 to 40 percent of cases have been detected"; WHO 2–4× / "more than double". Contact-tracing-coverage record now runs to **2026-09-24** and adds **Al Jazeera (25 Sep) citing WHO: ~420,000 contacts should be expected from the confirmed cases but only ~30,000 are listed (~7%)**. |
| `data/web_research/effectiveness_summary.json` | Contact-tracing record to 24 Sep (ministry 78.3% on data to 22 Sep; Actualité.cd 79.2% on data to 24 Sep, Tshopo 34.8%); the two-speed divergence record to **28 Sep** (AP/Noovo 23 Sep: Ituri −26%, Haut-Uélé −15%, North Kivu +73%; Al Jazeera 25 Sep: 868 new Ituri cases and 567 North Kivu cases over 21 days, North Kivu fatality near 60%; Radio Okapi 27 Sep: ministry calls the national evolution "globally favourable"); Ervebo frontline vaccination to 24 Sep (**135 vaccinations/day at Bunia against a 300/day target**, protection against BDBV unproven). |
| `data/web_research/acceptance_summary.json` | **Fatal clash at an Ebola burial in Beni, 24 Sep** (crowd tried to open the coffin, police fired, one-to-two deaths); **party official beaten to death in Butembo after a radio appeal on Ebola awareness (28 Sep)**; denial persisting in named Bunia neighbourhoods (22 Sep) while Rwampara improves; **people leaving suspected-case management structures in Mutwanga (26 Sep)**; civil-society appeals in Mambasa/Beni for residents to accept that Ebola exists (28 Sep). |
| `data/processed/README_bdbv2026_mobility_data.md` | Mobility mirror **unchanged** (manifest `checked_at` 2026-07-27): OSRM 519×519 static matrices; IDP matrices end 2025-12-22; Flowminder April 2026 matrices; 7 Uganda-bound PoEs. Structural, not observational — supports the *where* of under-observation but cannot quantify a reporting rate. |

Applied external benchmarks are labelled where they appear (§3, §4, §5) and treated as uncertain. No
remembered or off-repo numbers are used. Operational biological/clinical detail in any source was not
read into this analysis; only population-level surveillance quantities are used.

---

## 2. Frame and anchor

**`anchor_date` = 2026-09-26** — the latest date on or before the cutoff on which the DRC series
reports cumulative confirmed cases or deaths.

**Anchor values:** **8,067 cumulative confirmed cases** and **3,901 confirmed deaths**
(crude case fatality **48.36%**), from **INSP situation report N°135 for the reporting day of
26 September 2026** (78 new confirmed cases, of which 34 community deaths confirmed by post-mortem
swab, plus 15 confirmed intra-CTE deaths = 49 confirmed deaths of the day).

**Series-quality reconciliation — the CSV and the INSP narratives agree exactly on every day of the
anchor week.**

| Date | New confirmed cases (narrative) | Community deaths | Intra-CTE deaths | Deaths of day | CSV cumulative |
|---|---|---|---|---|---|
| 20 Sep | 61 | 22 | 11 | 33 | 7,733 / 3,732 |
| 21 Sep | 40 | 14 | 13 | 27 | 7,773 / 3,759 |
| 22 Sep | 47 | 13 | 7 | 20 | 7,820 / 3,779 |
| 23 Sep | 70 | 11 | 9 | 20 | 7,890 / 3,799 |
| 24 Sep | 56 | 23 | 11 | 34 | 7,946 / 3,833 |
| 25 Sep | 43 | 10 | 9 | 19 | 7,989 / 3,852 |
| 26 Sep | 78 | 34 | 15 | 49 | **8,067 / 3,901** |

Summation checks: 61+40+47+70+56+43+78 = **395**, and 7,672 + 395 = **8,067** ✓.
33+27+20+20+34+19+49 = **202**, and 3,699 + 202 = **3,901** ✓.
Community 22+14+13+11+23+10+34 = **127**; intra-CTE 11+13+7+9+11+9+15 = **75**; 127+75 = **202** ✓.
A third, independent check: the daily national laboratory positives reported in
`npi_summary.json` for 20–26 September (61, 40, 47, 70, 56, 43, 78) sum to **395** and reproduce the
daily case increments exactly, so the case series, the narrative series and the laboratory series are
mutually consistent across the whole anchor week.

**Where in-repo sources disagree (rule: WHO / national institute over aggregators).**
* **Counts.** INSP is used because it alone reaches the anchor. **WHO external situation report 19
  (data as of 20 September) gives 7,733 / 3,732, identical to the CSV row for 20 September**, so WHO
  and INSP agree exactly where they overlap.
* **Level benchmark.** The **WHO Secretariat's 3–4× triangulation** (`confidence: high`) continues to
  govern over **Africa CDC's 30–40% detected** (wire-quoted, `confidence: med`). They intersect on
  0.300–0.333 and Africa CDC's 2 September restatement lands at 0.333.
* **Expected true CFR.** Three literature benchmarks conflict (pooled 32.8%; adjusted 31.4%/25.1%;
  band 25–51%). None is WHO/MoH, so none takes authority precedence; they are triangulated in §3.
* **Contact-tracing coverage** remains four unreconciled measures, never averaged: (a) share of
  *expected* contacts ever identified (**~7%**, WHO via Al Jazeera 25 Sep — 30,000 of ~420,000);
  (b) share of *listed* contacts seen (INSP **79.96%** across the anchor week); (c) *depth* of listing
  (**3.847** per case at the anchor against WHO's own note of 13); (d) share of cases arising outside
  monitored contacts (WHO IHR EC: ~20% found through listed contacts, ~40% ever linked to a chain).
* **North Kivu bed occupancy** is again **not comparable week-on-week**: the standards-compliant
  denominator moved **228 → 308 (21 Sep) → 354 (24 Sep)**, so falling occupancy percentages mix a
  real capacity gain with a denominator change. The *level* indicator that is comparable is the share
  of hospitalised patients cared for outside the normed network: **42.0% (19 Sep) → 25.7% (22) →
  31.2% (24, 25) → 32.0% (26)**.
* **"Globally favourable" national evolution** (ministry, data to 22 Sep, via Radio Okapi 27 Sep) is
  recorded as an official self-assessment and is not used to move the level; the same
  `effectiveness_summary.json` record carries WHO's Belizaire saying the outbreak "remains
  uncontrolled over a vast area".

---

## 3. Shared CFR structure (input to both metrics)

**Observed at the anchor (2026-09-26).**

1. **Crude CFR:** 3,901 / 8,067. 8,067 × 0.48 = 3,872.16; 3,901 − 3,872.16 = 28.84;
   28.84 / 8,067 = 0.003575 ⇒ **0.483575 → 48.36%** (48.28% at the previous anchor).
2. **Resolved-outcome CFR** (last day with recoveries, 22 September): deaths 3,779, recoveries 1,951
   ⇒ resolved 5,730. 5,730 × 0.6595 = 3,779.0 ⇒ **65.95%**. Resolution completeness
   5,730 / 7,820 = **73.27%** (7,820 × 0.7327 = 5,729.7), up from 72.28%; cases with no recorded
   outcome 7,820 − 5,730 = **2,090 (26.73%)**.
3. **Deaths added per case added since the previous anchor:** cases 7,614 → 8,067 = **+453**;
   deaths 3,676 → 3,901 = **+225**; 225 / 453 = **49.67%** (453 × 0.4967 = 225.0), against 48.55% a
   week ago. Over the seven anchor-week days alone: 202 / 395 = **51.14%**.
   Daily rates: confirmations 69.0 → **56.4/day (−18.2%)**; confirmed deaths 33.5 → **28.9/day
   (−13.9%)**. Deaths are now decelerating **more slowly** than cases.
4. **Provincial and zone CFRs at the anchor (INSP tables, 26 September):** Ituri
   **6,155 / 2,834 = 46.04%** (6,155 × 0.4604 = 2,833.8); North Kivu **1,523 / 906 = 59.49%**
   (1,523 × 0.5949 = 906.0); best-ascertained large zone **Bunia 1,697 / 543 = 32.00%**;
   **Rwampara 1,078 / 363 = 33.67%**; **Nizi 771 / 277 = 35.93%**; **Katwa 555 / 353 = 63.60%**;
   **Beni 329 / 220 = 66.87%**. Ituri + North Kivu = 7,678 of 8,067 = **95.18%** of the caseload.

**Censoring-adjusted CFR among *reported* cases (φ_r).** Deaths resolve faster than recoveries, so
48.36% is biased low and 65.95% biased high. With a ~10-day lag from confirmation to death
registration (cases on 16 September = 7,475):

* 10-day lag: 3,901 / 7,475 → 7,475 × 0.5219 = 3,901.2 ⇒ **0.52190**
* 7-day lag: cases(19 Sep) = 7,672 ⇒ 7,672 × 0.5085 = 3,901.2 ⇒ **0.50848**
* 12-day lag: cases(14 Sep) = 7,345 ⇒ 7,345 × 0.5311 = 3,900.9 ⇒ **0.53112**
* 14-day lag: cases(12 Sep) = 7,200 ⇒ **0.54181**

→ **φ_r ≈ 0.522** central, defensible range **[0.508, 0.542]**. Down from last week's 0.537 for a
purely mechanical reason: reported incidence decelerated again, so the lagged denominator is closer
to the current one. **This is the allowance for deaths among recent cases that have not yet occurred
or been reported** — it is what keeps delay from being read as underreporting.

**Expected/true CFR (φ_t) — labelled external benchmarks, all in-repo, all uncertain, all unchanged
this round:** adjusted **31.4% / 25.1%** (EID 2007 reanalysis); pooled **32.8% (25.8–40.2)**;
band **25–51%** (scoping review, corroborated by US CDC MMWR 25–50%); best-ascertained in-repo
subgroup, frontline health personnel, **47 / 167 = 28.14%** (WHO, data as of 13 September — carried
forward unchanged in report 19, so used as a reference level, not a trend); best-ascertained
geographies **Bunia 32.00%**, **Rwampara 33.67%**, **Nizi 35.93%**.

**Chosen φ_t = 0.38 central, 0.28–0.50 — held unchanged from last week.** Two things moved and
roughly cancel: care access at the growth focus improved (North Kivu standards-compliant beds
228 → 354; patients outside the normed network 42.0% → 32.0%), which argues for a lower true CFR;
but **62.87% of confirmed deaths in the anchor week still occurred outside treatment centres**,
there is still **no licensed BDBV therapeutic**, and epicentre vaccination is running at **135
vaccinations/day against a 300/day target** with protection against Bundibugyo explicitly unproven
in every in-repo source. φ_t = 0.38 sits inside the 25–51% band and above the adjusted and pooled
points, which is where a setting materially worse than the 2007 comparator belongs.

**Ratio of death- to case-reporting rates, r_D / r_C = φ_r / φ_t** (the censoring factor cancels,
because it applies to the reported and the true series alike):

| Reference for φ_t | Arithmetic | r_D / r_C |
|---|---|---|
| Scoping-review upper limit 0.50 | 0.522 / 0.50 | **1.04** |
| Meta-analysis CI upper 0.402 | 0.522 / 0.402 | **1.30** |
| **Chosen φ_t 0.38** | 0.522 / 0.38 | **1.37** |
| Best-ascertained large zone (Bunia), crude-to-crude | 0.48357 / 0.32000 | **1.51** |
| Meta-analysis pooled point 0.328 | 0.522 / 0.328 | **1.59** |
| EID adjusted, pre-intervention 0.314 | 0.522 / 0.314 | **1.66** |
| Frontline-worker cohort (WHO 13 Sep), crude-to-crude | 0.48357 / 0.28144 | **1.72** |
| EID adjusted, post-intervention 0.251 | 0.522 / 0.251 | **2.08** |

→ **r_D / r_C ≈ 1.37 central, 1.04–1.80 range.** Direction: **deaths remain better ascertained than
cases**, corroborated institutionally by the WHO Secretariat's IHR EC assessment, which uses
mortality rather than cases as its growth indicator "given higher relative ascertainment of fatal
outcomes". The ratio falls from 1.41 to 1.37 for one traceable reason only — φ_r fell 0.537 → 0.522
with the deceleration of reported incidence, while φ_t was held. It is deliberately kept *below* the
zone- and cohort-derived values (1.51–1.72) because health workers and Bunia residents get earlier
and better care, a caveat the in-repo frontline-worker literature states itself.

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
The governing source (1) now has a data cut **45 days** before the anchor, over which reported cases
rose from roughly 4,660 (12 Aug) to 8,067 (**+73%**).

**Signals pointing UP (better ascertainment), measured over 20–26 September.**

| Signal | Arithmetic at the anchor week | Direction, magnitude |
|---|---|---|
| **Test positivity fell sharply on *more* testing — last week's worst signal reversed** | Ituri positives/samples: 34/116, 19/172, 35/190, 31/257, 35/202, 31/315, 57/212 ⇒ **242 / 1,464 = 16.53%** (1,464 × 0.1653 = 242.0), against **22.41%** last week; throughput **209.1/day** against 193.3 (**+8.2%**). North Kivu **121 / 1,233 = 9.81%** against 12.16%, throughput 176.1/day against 163.2 (+7.9%). National **395 / 2,902 = 13.61%** | **Up, strong.** Reported cases fell 18.2%/day while positivity fell ~6 pp on ~8% *more* tests. That is the signature of a real transmission decline, not of a detection-driven fall — the opposite of what the same indicator said a week ago |
| **Alert verification recovered to the highest level of the outbreak** | Alerts 1,764 + 1,898 + 2,806 + 2,173 + 1,877 + 1,924 + 2,340 = **14,782**; verified 1,746 + 1,872 + 2,687 + 2,133 + 1,851 + 1,892 + 2,084 = **14,265** ⇒ **96.50%** (14,782 × 0.9650 = 14,264.6), against **82.95%** last week. WHO independently: **84.8% (13,285/15,668)** for 14–20 September, up from 82.9% | **Up, strong** |
| **Alert volume rose and validated suspects are essentially all investigated** | WHO: **15,668** alerts for 14–20 Sep, avg **2,238/day, +14.3%**; **3,667 of 3,687 validated suspects (99.5%) investigated**, up from 95.6%. INSP over 20–26 Sep: **2,380 / 2,455 = 96.94%** | Up, moderate |
| **Care capacity expanded where mortality is worst** | North Kivu standards-compliant beds **228 → 308 (21 Sep, Matanda ETC opened and ITAV handed over) → 354 (24 Sep)**; occupancy 91.2% → 63.0%; share of hospitalised patients outside the normed network **42.0% → 32.0%**. National: 49 treatment centres/units, **1,535 active beds**, 821 patients (59.1%) on 20 Sep | Up, moderate — and it repairs the funnel assumption used in §5 |
| **A previously input-starved zone began discharging its backlog** | **Mandima (Ituri)**, repeatedly listed for swab failures "for lack of inputs and teams", notified **25 confirmed cases on 26 September against 9 the previous day (+177.8%)**, of which **20 were community deaths**, i.e. **43.9% of Ituri's new cases and 74.1% of its community deaths of the day** | **Up, moderate.** Direct in-repo evidence that cases and deaths *were* being missed there and are now being captured — which is exactly what raises the *ever-reported* share |
| **Geographic contraction confirmed independently** | WHO report 19 (data to 20 Sep): national 21-day confirmed cases **1,633, −5.0%**; **Ituri −25.8%**, Haut-Uélé −18.3%; **14 of 63 affected zones (22.2%) reported no new confirmed case** in 31 Aug – 20 Sep, against 13 of 62 (21.0%) a week earlier. AP (23 Sep) quantifies Ituri −26% and Haut-Uélé −15% | Up, moderate |
| **Point-of-entry network fully functional** | All strategic points of entry and control **100% functional** on 20–26 September; **243,796–273,221 travellers/day** with **97.5–98.1% screened** | Up, small |
| **Official national assessment** | Ministry (data to 22 Sep, via Radio Okapi 27 Sep): falling cases, deaths, positivity and reproduction number, **seven zones past 42 days** without a case | Up, but a self-assessment; **not used to move the level** |

**Signals pointing DOWN (worse ascertainment).**

| Signal | Arithmetic / value at or near the anchor | Direction, magnitude |
|---|---|---|
| **The contact-identification gap is the worst yet measured** | WHO via Al Jazeera (25 Sep): **~420,000 contacts should be expected from the confirmed cases but only ~30,000 are listed — on the order of 7%**. At the anchor, contacts under follow-up **31,034 for 8,067 cases = 3.847 per case** (8,067 × 3.847 = 31,033.7), **down** from 4.011, against WHO's own note of **13 per case** | **Down, strong.** Cases arising outside any list cannot be found before they present |
| **Contact follow-up of listed contacts deteriorated materially** | Seen/to-follow: 27,281/33,520 (20 Sep), 26,707/31,612 (21), 25,652/32,745 (22), 26,980/32,342 (23), 23,392/29,542 (24), 23,364/30,018 (25), 23,187/31,034 (26) ⇒ **176,563 / 220,813 = 79.96%** (220,813 × 0.7996 = 176,562), against **86.53%** last week, and falling monotonically at the week's end (83.4 → 79.2 → 77.8 → **74.7%**). **No province followed up all of its contacts on any day**; Tshopo fell to **34.8%** (24 Sep). WHO (14–20 Sep): workload **+22.4%**, average **32,292** contacts/day, coverage below the ≥95% target with persistent gaps in Ituri and North Kivu | **Down, strong** |
| **Timely isolation of investigated suspects collapsed** | WHO (14–20 Sep): only **1,284 of 3,667 investigated suspects (35.0%) isolated and transferred within 24 hours, down sharply from 50.4%** — "the widening gap … remaining a critical weakness of the alert-management cascade". INSP over 20–26 Sep: transferred **1,216 of 2,380 investigated = 51.09%**, so about half of investigated suspects are still never moved into a structure | **Down, strong** |
| **Case origin remains the structural gap** | WHO IHR EC (12 Aug data): ~**20%** of cases identified through follow-up of listed contacts and only ~**40%** ever linked to a chain of transmission; Al Jazeera/CDC (2 Sep): up to **80%** of new cases outside known contacts. Neither re-measured since | **Down, strong but stale** |
| **North Kivu still notifies about a third to a half of its expected community alerts, while carrying the growth** | 79/450 (20 Sep, **17.6%**), 139/450 (21, 30.9%), 214/450 (23, 47.6%), 189/450 (24, 42.0%). Meanwhile WHO report 19 puts North Kivu at **+72.7% cases (341 → 589)** between 21-day windows, 36.1% of newly reported cases (from 19.8%) and a provincial CFR of **59.5%** | **Down, strong** |
| **Acceptance and security at the community interface deteriorated** | **Fatal clash at a Beni burial on 24 September** (crowd tried to open the coffin; police fired; one-to-two deaths); a **safe-burial team attacked at the Paida/Katula cemetery** the same day; **4 swab failures at Beni on 25 September "following the incident of the previous day"**; a **ruling-party official beaten to death in Butembo (28 Sep) hours after a radio broadcast urging Ebola awareness**; denial persisting in named Bunia neighbourhoods (22 Sep); **people leaving suspected-case management structures in Mutwanga (26 Sep)**; a validated live alert that **escaped at Poipo** and a confirmed case **released from CH Soccer, Nyankunde, with staff complicity** (24 Sep) | **Down, moderate**, and concentrated in the growth province |
| **IPC quality in facilities is poor** | WHO (week to 20 Sep): **509 assessments across 202 facilities, mean score 39.5%**, 144 facilities below 50%, only **seven** at or above 80%. No IPC kit at all supplied to case households in North Kivu on **23 Sep (0/15), 25 Sep (0/14) and 26 Sep (0/7)**; household decontamination 42.9%, 37.9%, 29.3%, 35.7%, 35.0%, 31.8% of identified households on 20–26 Sep | Down, moderate |
| **Newly affected and under-supported zones still cannot detect** | Bas-Uélé: **no treatment centre**, patients held in **non-compliant transit centres** at Ganga, Poko, Limba and Buta through 26 Sep; only **16 of 41 point-of-control sites activated (39%)** and **none of its 11 points of entry reinforced** (22 Sep); stock down to 25 kg of chlorine and 120 L of fuel (24 Sep). Ituri lists insufficiency of mobility for point-of-entry work at Rwampara, Nizi and Bunia and for burial/IPC teams at Kilo, Nia-Nia, Mandima and Fataki on every day 22–26 Sep | Down, moderate |
| **Point-of-entry alert yield is negligible** | Against ~245,000–273,000 travellers screened per day, the whole network notified **3 alerts (20 Sep)** … **4 alerts (26 Sep)**; on 26 September only **one of Ituri's two validated live suspects was transferred (50.0%)** after a refusal at the Mabakese point of control | Down: volume without yield |
| **Analysis-base defects persist** | Suspected-case counter frozen at **270 since 4 August**, suspected-death counter at **91 since 11 July**, suspects-under-investigation at **13,393 since 4 August**; deaths blank in the CSV for **16 September**; the 23/24/25 September metadata recoveries fallbacks (70 / 56 / 43) are daily-value parse artefacts, correctly dropped from the CSV; North Kivu's bed denominator changed twice inside the anchor week | Down (documentation / comparability) |
| **Territory outside the system, displacement, mobility** | North Kivu still reports **no security support at its Butembo-axis control points**, with providers threatened and alerts handled late by the alert cells (25–26 Sep); mobility mirror unchanged since 2026-07-27 (IDP matrices stop 2025-12-22) | Down (not separately priced) |

**Signals the permitted evidence does not let me assess.** No serosurvey of the affected population
exists anywhere in the repo, so the asymptomatic/subclinical fraction is unmeasured and "true cases"
here means *true symptomatic infections meeting the case definition*, not true infections. No
capture–recapture or line-list-completeness study for the 2026 outbreak exists in the repo. No
in-repo source quantifies what share of the Ituri decline is real transmission reduction versus
reduced detection (`effectiveness_summary.json` states this explicitly). The open-source nowcast
records still carry **no numerical output** for this outbreak, so no independent model check was
possible.

**Chosen distribution — DRC cases `reporting_rate`:** median **0.330**, 50% CI **[0.285, 0.381]**,
90% CI **[0.215, 0.490]** → factor median **3.03×**, 90% **2.04×–4.65×**.

*Construction.* The median sits essentially **on the 3× consensus point** (0.333) on which the WHO
Secretariat's upper bound, Africa CDC's 2 September restatement and the upper end of Africa CDC's
21 August band converge, shaded very slightly below it. It moves **up by 0.010** from last week's
0.320 for one dominant, measured reason: the two signals that drove last week's downward shading have
**reversed**. Ituri positivity went **22.41% → 16.53% on 8.2% more tests per day** (and North Kivu
12.16% → 9.81% on 7.9% more), while reported cases fell 18.2%/day — last week the same pair moved in
the opposite directions and was read as detection loss. Alert verification recovered
**82.95% → 96.50%**, validated-suspect investigation reached 99.5% (WHO), and a previously
input-starved zone (Mandima) discharged a visible backlog of missed community cases. Against that,
the contact system got worse on every axis: follow-up of listed contacts **86.53% → 79.96%**,
contacts per case 4.011 → **3.847**, timely isolation **50.4% → 35.0%**, and WHO's own
contact-identification statement is now the most adverse in the repo (**~7% of expected contacts ever
listed**). Because the contact system is what finds cases *before* they present, that keeps the
median below the 3× point and prevents a larger upward move.

*Intervals.* The 50% interval **[0.285, 0.381]** spans the interior of the WHO 3–4× band and reaches
into the upper half of Africa CDC's 30–40%. The lower tail carries the WHO 4× bound together with the
~7%-of-expected-contacts / ~20%-of-cases-found-through-contacts reading and the possibility that the
Ituri decline is substantially detection loss; the upper tail carries the "more than double" reading
of the July WHO statement combined with the measured positivity fall, the Ituri contraction and the
14 zones with no case in 21 days. 90% width in rate space **0.275**, marginally narrower than last
week's 0.285, because for the first time in three weeks the two most diagnostic field signals point
the *same* way as the institutional level statement rather than against it.

**Implied true cumulative cases (context only):** 8,067 / 0.330 = **≈24,450**
(50%: 21,170–28,310; 90%: 16,460–37,520).

---

## 5. DRC — deaths

| Signal | Arithmetic / value | Direction, magnitude |
|---|---|---|
| **Ituri post-mortem swab coverage of burial alerts slipped** | Swabbed/alerted: 52/78 (20 Sep), 68/98 (21), 71/104 (22), 66/91 (23), 52/72 (24) ⇒ **309 / 443 = 69.75%** (443 × 0.6975 = 309.0), against **71.26%** last week. Swab failures: 13 (20 Sep), 19 = 18.3% of alerts (22), 25 (23), 9 (24), attributed to lack of inputs and teams at Fataki and Mandima and to refusals by families. **No Ituri burial/swab figures were published for 25 or 26 September** | **Down, small-to-moderate** — and this is the mechanism that maps most directly to community capture |
| **North Kivu's death channel stayed near-complete** | 50/50 (20 Sep), 52/52 (21), 54/54 (22), 55/55 (23), 50/54 (25), 39/40 (26) ⇒ **300 / 305 = 98.36%** (305 × 0.9836 = 300.0), against 97.09%; the four failures on 25 September were at Beni "following the incident of the previous day" | Up, flat-high |
| **Combined swab coverage of alerted deaths** | Ituri 309/443 plus North Kivu 300/305 ⇒ **609 / 748 = 81.42%** (748 × 0.8142 = 609.0), against **82.92%** last week — ratio 81.42/82.92 = **0.98191** | Down, small; and it is an upper-bound-style indicator, since deaths never alerted are invisible to it |
| **Community-death share rose slightly, and the decomposition is neutral-to-adverse** | INSP daily community/total confirmed deaths, 20–26 Sep: 22/33, 14/27, 13/20, 11/20, 23/34, 10/19, 34/49 ⇒ **127 / 202 = 62.87%** (202 × 0.6287 = 127.0), against **61.69%** last week. Decomposed: community confirmed deaths **20.67 → 18.14/day (−12.2%)**; deaths inside treatment centres **12.83 → 10.71/day (−16.5%)**. The share rose because CTE deaths fell *faster*, not because community capture improved | **Down, small** |
| **Care capacity at the growth focus improved — the funnel's "capture inside" assumption is better earned** | North Kivu standards-compliant beds **228 → 308 (21 Sep) → 354 (24 Sep)**; occupancy 91.2% → 63.0%; share of hospitalised patients outside the normed network **42.0% (19 Sep) → 25.7% (22) → 31.2% (24–25) → 32.0% (26)**; Ituri at 37.9–43.5% of 1,015 beds with 34–39 patients in critical condition | **Up, moderate** — directly repairs the assumption that was violated last week |
| **Bodies at control points still escape the swab** | 23 Sep: the single alert at Ituri's Kasenyi point of entry was **a lifeless body intercepted en route from Kampala to the Nyakasanza morgue in Bunia; the burial was carried out but the body was not swabbed**. 24 Sep: of nine point-of-entry alerts, **two lifeless bodies intercepted at Mudzibala (Bunia) and Sans Plainte (Ariwara) were not swabbed — none of Ituri's intercepted bodies was swabbed that day** | Down, small but recurrent |
| **Burial-interface security and acceptance worsened** | Safe-burial team **attacked at the Paida/Katula cemetery (Beni) on 24 September** during the burial of a confirmed case, with warning shots, the vehicle stoned and a death among the population; the same episode reported by Radio Okapi as a **fatal clash with one-to-two deaths**; four swab failures at Beni the next day. Ituri safe-burial coverage of alerts also fell: 61+76+76+55+54 = **322 / 443 = 72.69%**, against 81.44% | **Down, moderate** |
| **Abscondment and leakage from care** | A validated live alert **escaped before transfer at Poipo (Mongbwalu)** and a confirmed case had to be **recovered with security support from CH Soccer, Nyankunde, after being released with the complicity of the nursing staff** (24 Sep); **people leaving suspected-case management structures in Mutwanga** prompted a movement-point mapping (26 Sep) | Down, small |
| **Probable deaths excluded from confirmed counts** | The national cumulative *suspected deaths* series has been **frozen at 91 since 11 July**; INSP's standing footnote since 25 May that "deaths among confirmed cases are underestimated because diagnostic confirmation is late" is unretracted | Down |
| **A previously missed community-death stock is being captured late** | **Mandima notified 20 community deaths on 26 September alone — 74.1% of Ituri's community deaths of the day — after 9 cases the previous day** | **Up, moderate**, for the *ever-reported* target specifically: these are deaths the instantaneous picture had missed and the cumulative count now contains |
| **Labelled external benchmark on the yield of death-based detection** | 2025 Sudan virus outbreak, Uganda (*J Epidemiol Glob Health*, 21 Sep 2026): of 14 cases, **3 (21.4%) were identified through death-alert investigations** and 112 of 534 contacts (21%) came from death investigations, with post-mortem notification-to-confirmation typically within 24–48 h | Supports treating the death channel as a genuinely separate, comparatively productive detection stream — but on a 14-case urban outbreak, so it bounds nothing here |
| **CFR structure (§3)** | r_D / r_C ≈ **1.37** (1.04–1.80); WHO's own IHR EC assessment treats deaths as the **more reliably ascertained** stream | Deaths better ascertained than cases, moderately |

**Bottom-up funnel, recalibrated to the observed 62.87% community share.** Let s = true share of
deaths occurring outside designated treatment/transit centres, c = capture there, capture inside
= 0.95. Then r_D = s·c + 0.95(1−s), and the *observed* share outside, s·c / r_D, must equal **0.6287**:

* s·c = 0.6287 r_D and 0.95(1−s) = 0.3713 r_D ⇒ s·c / [0.95(1−s)] = 0.6287/0.3713 = **1.69323**
  ⇒ **s·c = 1.608569 (1−s)**.
* Last week's chosen point (r_D = 0.455, observed share 0.6169) implies
  s·c = 0.6169 × 0.455 = **0.280690** and 0.95(1−s) = 0.3831 × 0.455 = **0.174311**
  ⇒ 1−s = 0.183485 ⇒ **s = 0.816515**, **c = 0.280690 / 0.816515 = 0.343760**.
* **(a) Holding c = 0.343760:** s(0.343760 + 1.608569) = 1.608569 ⇒ s = 1.608569/1.952329 =
  **0.823872**; r_D = 0.343760 × 0.823872 + 0.95 × 0.176128 = 0.283213 + 0.167322 = **0.4505**
  (check 0.283213/0.450535 = 0.6286 ✓).
* **(b) Holding s = 0.816515:** c = 1.608569 × 0.183485 / 0.816515 = 0.295148/0.816515 =
  **0.361457**; r_D = 0.295136 + 0.174311 = **0.4694** (check 0.295136/0.469447 = 0.6287 ✓). This
  reading requires community capture to have *risen* by 5%, which the measured swab coverage
  (81.42% vs 82.92%) does not support.
* **(c) c scaled by the measured change in combined swab coverage (× 0.98191 ⇒ c = 0.337541):**
  s = 1.608569/1.946110 = **0.826556**; r_D = 0.278996 + 0.164772 = **0.4438**
  (check 0.278996/0.443768 = 0.6287 ✓).

→ The funnel identifies r_D only up to one assumption; the three readings now cluster tightly at
**0.444 – 0.469**, midpoint **0.4565**, with the empirically best-supported reading (c falling with
measured swab coverage) at the bottom of that range. Last week the same construction gave
0.474–0.500 — the tightening is itself informative.

**Chosen distribution — DRC deaths `reporting_rate`:** median **0.455**, 50% CI **[0.386, 0.533]**,
90% CI **[0.300, 0.675]** → factor median **2.20×**, 90% **1.48×–3.33×**.

*Construction.* Two independent constructions bracket the choice: the **CFR link** gives
1.3737 × 0.330 = **0.4533**, and the **funnel** gives **0.444 (swab coverage falling) to 0.469
(s constant)**. The chosen median **0.455** sits between them, just above the CFR link and just below
the funnel midpoint. It implies r_D / r_C = 0.455 / 0.330 = **1.3788**, matching the 1.37 central,
comfortably inside the 1.04–1.80 reference range and below every zone- and cohort-derived value
(1.51–1.72).

*Why it is unchanged at 0.455 despite several moving parts.* Four things moved and largely cancel:
(i) **downward** — Ituri swab coverage of burial alerts fell 71.26% → 69.75% and combined coverage
82.92% → 81.42%, the community-death share rose 61.69% → 62.87% for an unfavourable reason (CTE
deaths fell faster than community deaths), intercepted bodies went unswabbed on 23 and 24 September,
and the burial interface in Beni turned violent; (ii) **upward** — the "0.95 capture inside"
assumption is far better earned than a week ago, with North Kivu's standards-compliant beds rising
228 → 354 and the share of patients outside the normed network falling 42.0% → 32.0% exactly where
mortality is worst (provincial CFR 59.5%), and Mandima's 20 community deaths on 26 September are
direct evidence of late capture of previously missed deaths; (iii) **mechanically downward** —
r_D/r_C fell 1.41 → 1.37 with φ_r; (iv) **mechanically upward** — r_C rose 0.320 → 0.330. The
products 1.41 × 0.320 = 0.4512 and 1.3737 × 0.330 = 0.4533 differ by 0.002, so the level genuinely
did not move.

*Intervals.* 90% width **0.375**, marginally tighter than last week's 0.385, because the funnel's
admissible readings collapsed from a 0.026-wide band to a 0.025-wide band *and* because the inside-capture
leg is now supported rather than contradicted by the bed data. It stays **wider than the case
interval** because the level benchmark (3–4×) is a *case*-size statement and the death rate is
reached only through the CFR link and the (non-identified) funnel — there is no direct institutional
statement in the repo about death ascertainment.

**Implied true cumulative deaths (context only):** 3,901 / 0.455 = **≈8,575**
(50%: 7,320–10,110; 90%: 5,780–13,000).

---

## 6. Why the two metrics differ

**Deaths are better ascertained than cases (r_D 0.455 > r_C 0.330, ratio 1.38), and the difference is
earned from the data, not assumed.**

* **Mechanism.** Deaths are discrete, visible events that trigger a dedicated pillar: **98.36%** of
  North Kivu's alerted deaths and **69.75%** of Ituri's were swabbed in the anchor week (combined
  **81.42%**), and **37.1%** of confirmed deaths now occur inside treatment centres where capture is
  near-complete. Mild and moderate survivors, by contrast, never present: at 22 September only
  **1,951 recoveries** against **3,779 deaths** among 7,820 reported cases, with **2,090 cases
  (26.73%) carrying no recorded outcome at all**.
* **Quantified by the elevated apparent CFR.** Crude **48.36%** / censoring-adjusted **52.19%**
  against **28.14%** in the frontline-worker cohort, **32.00%** in Bunia, **33.67%** in Rwampara and
  **35.93%** in Nizi, and against the labelled **32.8% (25.8–40.2)** pooled, **31.4% / 25.1%**
  under-ascertainment-adjusted and **25–51%** historical benchmarks ⇒ r_D/r_C ≈ **1.37**.
* **Independently endorsed.** The WHO Secretariat's IHR EC assessment uses mortality rather than
  cases as its growth indicator precisely because of "higher relative ascertainment of fatal
  outcomes", and its case-based Rt (1.24) is described as understating true transmission while its
  mortality-based Rt is 1.55.
* **But the gap is bounded above.** It is deliberately held below the zone- and cohort-derived values
  (1.51–1.72) because those subgroups get earlier and better care, and below the funnel's optimistic
  reading because **62.87%** of confirmed deaths still occur outside treatment centres, intercepted
  bodies are still buried unswabbed, the suspected-death counter has been frozen at 91 since 11 July,
  and the burial interface in Beni turned violent inside the anchor week.

**Joint coherence check.** Implied true crude CFR at the anchor = 8,575 / 24,450 = **35.07%**;
un-censoring with the same factor used for the reported series (0.48357 / 0.52190 = 0.92638) gives an
eventual true CFR of 35.07% / 0.92638 = **37.86%** — inside the labelled 25–51% band, above the
pooled meta-analytic point (32.8%) and below its CI upper edge (40.2%), and above the
adjusted-CFR benchmarks (25.1–31.4%), which is where a setting with 63% of deaths outside care, no
licensed therapeutic and epicentre vaccination at 45% of its daily target belongs.
At the 50% bounds: (r_C 0.285, r_D 0.386) → 35.70% crude ≈ **38.54%** eventual;
(0.381, 0.533) → 34.57% ≈ **37.31%**. At the joint extremes: (0.215, 0.300) → 34.66% ≈ **37.41%**;
(0.490, 0.675) → 35.10% ≈ **37.89%**. Every combination stays inside the 25–51% band, so the two
metric distributions are mutually consistent as well as individually defensible.

---

## 7. Implied corrected totals (context only — the CSV reports rates and factors)

| Metric | Reported at anchor (2026-09-26) | Implied true (median) | 50% interval | 90% interval |
|---|---|---|---|---|
| cases | 8,067 | ≈24,450 | 21,170 – 28,310 | 16,460 – 37,520 |
| deaths | 3,901 | ≈8,575 | 7,320 – 10,110 | 5,780 – 13,000 |

---

## 8. Change versus the 2026-09-22 prior, and how the prior fared

**Prior (2026-09-22, anchor 2026-09-18):** cases `reporting_rate` median **0.320**
(50% [0.265, 0.385], 90% [0.200, 0.485]); deaths **0.455** (50% [0.385, 0.545], 90% [0.295, 0.680]).
That run also carried Uganda rows and used a 5-quantile schema
(`median,lo50,hi50,lo90,hi90`); this run is **DRC-only** and uses the **full 19-quantile schema**, so
the files are not row-comparable — only the underlying distributions are.

**How the prior's reasoning held up.** The prior shaded the case rate down by 0.010 on two arguments:
(i) Ituri test positivity rising 14.15% → 22.41% on 36.8% fewer tests per day, read as detection loss;
and (ii) MSF stating (20 Sep) that undetected chains were already established in the main hotspots.
Argument (i) **did not survive the following week**: Ituri positivity fell back to **16.53%** on
**8.2% more** tests per day, and North Kivu's fell 12.16% → 9.81% on 7.9% more, so the 13–18 September
positivity spike now looks like a one-week throughput artefact rather than a detection collapse — the
in-repo preprint on laboratory indicators warns explicitly that positivity and volume changes require
contextual corroboration before being read as transmission or detection signals. Argument (ii) is
unfalsified and unretracted, and is retained. The prior's *death* level (0.455) held up well: the
funnel readings have since converged onto 0.444–0.469 around it, and the CFR link independently
reproduces 0.4533.

**What I changed, and why.**

* **Cases 0.320 → 0.330.** Reversal of the positivity signal on higher throughput (Ituri
  22.41% → 16.53%, North Kivu 12.16% → 9.81%, national 13.61%); alert verification 82.95% → **96.50%**
  and WHO's own verification 82.9% → 84.8%; validated-suspect investigation 95.6% → **99.5%**;
  North Kivu's normed-care shortfall 42.0% → 32.0%; the Mandima backlog discharge (25 cases, 20
  community deaths on 26 Sep); WHO report 19 measuring Ituri −25.8% and 14 of 63 zones silent for
  21 days. Held **below** the 3× consensus point by the contact system, which worsened on every axis:
  follow-up 86.53% → **79.96%**, contacts per case 4.011 → **3.847**, timely isolation
  50.4% → **35.0%**, and WHO's ~**7% of expected contacts ever listed**.
* **Deaths 0.455 unchanged.** The downward moves (Ituri swab coverage 71.26% → 69.75%, combined
  82.92% → 81.42%, community share 61.69% → 62.87% for an unfavourable reason, unswabbed intercepted
  bodies, the Beni burial clash) are offset by the upward ones (North Kivu beds 228 → 354, patients
  outside the normed network 42.0% → 32.0%, Mandima's late capture of 20 community deaths), and the
  two arithmetic drivers cancel (r_D/r_C 1.41 → 1.37 against r_C 0.320 → 0.330: 0.4512 → 0.4533).
* **φ_t held at 0.38**; **φ_r 0.537 → 0.522** (deceleration of reported incidence, 10-day lag);
  **r_D/r_C 1.41 → 1.37**.
* **Intervals narrowed marginally** (cases 90% width 0.285 → 0.275; deaths 0.385 → 0.375) because the
  field signals and the institutional level statement now point the same way for cases, and because
  the funnel's admissible readings collapsed for deaths.
* **Anchor advanced** 2026-09-18 → **2026-09-26** (7,614/3,676 → 8,067/3,901).

---

## 9. Main uncertainties

1. **The level benchmark is stale and unexplained.** WHO's 3–4× triangulation has a data cut
   **45 days** before the anchor, over which reported cases rose 73%, and the report gives no method
   detail beyond "triangulation across multiple methods and data sources" and no interval. Africa
   CDC's 3× / 30–40% are single wire quotes with no denominator, last restated on 2 September.
2. **Whether "true size of the epidemic" means cases or cases-and-deaths.** It is read here as
   **cases**; if it also covered deaths, the death reporting rate would sit near 0.25–0.33 and
   r_D/r_C would collapse to ~1. The same report's separate remark about "higher relative
   ascertainment of fatal outcomes" argues for the cases-only reading.
3. **The CFR benchmarks conflict and none has authority precedence.** φ_t = 0.38 is a judgement
   between an adjusted historical cluster at 0.25–0.33 and a 2026 setting worse than the historical
   comparator. At φ_t = 0.328 the death reporting rate would be ≈0.525; at φ_t = 0.50 it would be
   ≈0.345.
4. **φ_r (censoring adjustment).** The 10-day death-lag choice is coarse; φ_r anywhere in
   [0.508, 0.542] is defensible, which moves r_D/r_C between ~1.34 and ~1.43 at φ_t = 0.38 and hence
   the death median between ~0.442 and ~0.472.
5. **Is the Ituri decline real?** This remains the single largest question. This week it looks
   materially more real than last week (positivity down on more tests, WHO measuring −25.8% over
   21 days, 14 silent zones), but `effectiveness_summary.json` still records that **no outlet
   quantifies what share of the Ituri decline is real transmission reduction as opposed to reduced
   detection**, and MSF's 20 September statement about established undetected chains has not been
   retracted.
6. **The 26 September spike is ambiguous.** 78 cases and 49 deaths on one day, with Mandima alone
   contributing 25 cases and 20 community deaths (+177.8% on the previous day), could be a genuine
   local flare or a reporting catch-up. Read here as catch-up (which *raises* the ever-reported
   share), but the repo does not settle it. A flare reading would lower the case rate.
7. **The contact system's two denominators have never been reconciled** — ~7% of expected contacts
   ever listed against ~80% of listed contacts followed — and the gap is now a factor of eleven on
   the same metric family. The 7% figure is a single wire quote of a WHO expectation whose basis
   (~52 expected contacts per case) is not published.
8. **The funnel is not identified.** Constant-c gives 0.4505, swab-coverage-scaled c gives 0.4438 and
   constant-s gives 0.4694; the choice among them is a judgement about whether community capture rose
   or fell, and the measured swab coverage (down 1.5 pp) and the bed data (up) disagree.
9. **Ituri published no burial/swab figures for 25 or 26 September**, so the Ituri swab-coverage
   estimate rests on five of seven days; North Kivu's 24 September entry is narrative only.
10. **North Kivu is the dominant directional risk.** Cases +72.7% between 21-day windows, provincial
    CFR **59.49%**, 17.6–47.6% of expected community alerts notified, a fatal burial clash and an
    attack on a burial team inside the anchor week, no security support at the Butembo-axis control
    points — yet it swabs 98.4% of its alerted deaths and its normed-care shortfall improved. If its
    *case* ascertainment is materially worse than the national average implies, the case rate belongs
    nearer the 0.285 lower quartile.
11. **Backfill versus permanent loss** is the largest conceptual risk: this estimate targets the
    *never-captured* fraction, but the observable gap at any instant mixes it with late reporting, and
    the level anchors are themselves instantaneous reported-vs-true statements. The Mandima episode is
    a concrete example of the two being confounded.
12. **No serology anywhere in the repo.** Neither the asymptomatic/subclinical BDBV fraction nor any
    outbreak seroprevalence survey appears in these files, so "true cases" means *true symptomatic
    infections meeting the case definition*. A material asymptomatic fraction would push the case
    reporting rate lower than stated.
13. **Residual series-quality defects.** Suspected-case, suspected-death and suspects-under-investigation
    columns frozen at 4 Aug, 11 Jul and 4 Aug; deaths blank on 16 September; the 23–25 September
    metadata recoveries fallbacks are parse artefacts; North Kivu's bed denominator changed twice
    inside the anchor week. None of these affects the anchor values, all of which are independently
    corroborated three ways (§2).
14. **Vaccination is not yet a CFR argument.** Epicentre vaccination began 19 September at
    **135 doses/day against a 300/day target**, roughly 7.5% of the 50,000 frontline doses had been
    administered three weeks after the national launch, and every in-repo source states that
    protection against Bundibugyo is unproven. φ_t is therefore still the no-effective-vaccine value.
15. **Mobility layers are structural, not observational.** The mirror is unchanged since 2026-07-27
    (IDP matrices stop 2025-12-22). They support the *where* of under-observation but cannot quantify
    a reporting rate. The open-source nowcast records carry no numerical output for this outbreak, so
    no independent model check was possible.

---

## 10. Self-check performed

* **Range:** `reporting_rate` ∈ (0,1] on both metrics (0.215–0.675); `underreporting_rate` ∈ [0,1)
  (0.325–0.785); `underreporting_factor` ≥ 1 (1.48–4.65). ✔
* **Cross-quantity coherence** — same distribution under monotone transforms, bounds swapped, checked
  on the median and every one of the 18 bounds per metric:
  * **Cases.** 1 − 0.330 = 0.670 ✔; lo90 of rate 1 − hi90 of reporting 0.490 = 0.510 ✔;
    1 − 0.440 = 0.560, 1 − 0.415 = 0.585, 1 − 0.396 = 0.604, 1 − 0.381 = 0.619, 1 − 0.368 = 0.632,
    1 − 0.357 = 0.643, 1 − 0.347 = 0.653, 1 − 0.338 = 0.662, 1 − 0.322 = 0.678, 1 − 0.314 = 0.686,
    1 − 0.306 = 0.694, 1 − 0.296 = 0.704, 1 − 0.285 = 0.715, 1 − 0.272 = 0.728, 1 − 0.258 = 0.742,
    1 − 0.240 = 0.760, 1 − 0.215 = 0.785 ✔.
    Factors: 1/0.490 = 2.0408→2.04, 1/0.440 = 2.2727→2.27, 1/0.415 = 2.4096→2.41,
    1/0.396 = 2.5253→2.53, 1/0.381 = 2.6247→2.62, 1/0.368 = 2.7174→2.72, 1/0.357 = 2.8011→2.80,
    1/0.347 = 2.8818→2.88, 1/0.338 = 2.9586→2.96, 1/0.330 = 3.0303→3.03, 1/0.322 = 3.1056→3.11,
    1/0.314 = 3.1847→3.18, 1/0.306 = 3.2680→3.27, 1/0.296 = 3.3784→3.38, 1/0.285 = 3.5088→3.51,
    1/0.272 = 3.6765→3.68, 1/0.258 = 3.8760→3.88, 1/0.240 = 4.1667→4.17, 1/0.215 = 4.6512→4.65 ✔.
  * **Deaths.** 1 − 0.455 = 0.545 ✔; 1 − 0.675 = 0.325, 1 − 0.614 = 0.386, 1 − 0.579 = 0.421,
    1 − 0.554 = 0.446, 1 − 0.533 = 0.467, 1 − 0.515 = 0.485, 1 − 0.499 = 0.501, 1 − 0.484 = 0.516,
    1 − 0.469 = 0.531, 1 − 0.441 = 0.559, 1 − 0.427 = 0.573, 1 − 0.413 = 0.587, 1 − 0.400 = 0.600,
    1 − 0.386 = 0.614, 1 − 0.370 = 0.630, 1 − 0.352 = 0.648, 1 − 0.330 = 0.670, 1 − 0.300 = 0.700 ✔.
    Factors: 1/0.675 = 1.4815→1.48, 1/0.614 = 1.6287→1.63, 1/0.579 = 1.7271→1.73,
    1/0.554 = 1.8051→1.81, 1/0.533 = 1.8762→1.88, 1/0.515 = 1.9417→1.94, 1/0.499 = 2.0040→2.00,
    1/0.484 = 2.0661→2.07, 1/0.469 = 2.1322→2.13, 1/0.455 = 2.1978→2.20, 1/0.441 = 2.2676→2.27,
    1/0.427 = 2.3419→2.34, 1/0.413 = 2.4213→2.42, 1/0.400 = 2.5000→2.50, 1/0.386 = 2.5907→2.59,
    1/0.370 = 2.7027→2.70, 1/0.352 = 2.8409→2.84, 1/0.330 = 3.0303→3.03, 1/0.300 = 3.3333→3.33 ✔.
  (All within 3-dp / 2-dp rounding; the upper tail of `reporting_rate` is the lower tail of the other
  two quantities, as required.)
* **Ordering** `lo90 ≤ lo80 ≤ … ≤ lo10 ≤ median ≤ hi10 ≤ … ≤ hi90` verified row by row on all 6 rows. ✔
* **Case/death difference justified from the evidence** (§3, §5, §6): r_D/r_C = 1.38 at the median,
  derived from φ_r/φ_t and cross-checked against the funnel and the swab-coverage data. ✔
* **6 rows** (3 quantities × 2 metrics), `country` = `DRC`, `anchor_date` = 2026-09-26 on every row;
  header exactly
  `forecast_date,anchor_date,country,metric,quantity,lo90,lo80,lo70,lo60,lo50,lo40,lo30,lo20,lo10,median,hi10,hi20,hi30,hi40,hi50,hi60,hi70,hi80,hi90`;
  rates to 3 dp, factors to 2 dp; **no** `horizon` / `days_from_anchor` columns. ✔
* **Every current-outbreak figure traces to a file listed in §1**, and every CSV value traces to the
  construction in §4 and §5. All arithmetic done by hand and shown. ✔
