# Present-state underreporting nowcast — 2026 Bundibugyo virus disease outbreak, **DR Congo only**

**forecast_date:** 2026-10-20 (pipeline runtime contract)
**Information cutoff (shared issue time):** 2026-10-20T00:00:00Z
**Output:** `/home/user/Ebola-Forecast-Claude-all-data/forecasts/underreporting/2026-10-20.csv`
**Prior (in-repo, revisited and compared against, not copied):**
`reasoning/2026-10-13_underreporting.md` + `forecasts/underreporting/2026-10-13.csv`
(no `prior_forecasts/` mount this run)

This is a **present-state nowcast keyed to `anchor_date`** of the *permanent* undercount — the share of
true BDBV cases (by symptom onset) and true BDBV deaths (by date of death) up to `anchor_date` that is
**never** reported as a confirmed case / confirmed death, *including* reports that arrive after the
anchor. Reports still pending are **not** underreporting here; reporting delay is the separate
late-reporting task. It is **not** a +1..+4 forecast of counts, regime or spillover, and it has **no**
horizon columns. `country` = `DRC`; Uganda, Kenya, France and Germany are out of scope this run.

All arithmetic below was done by hand and is shown. No scripts or code were run. Operational
biological, laboratory or clinical-protocol detail in any source was deliberately not read into this
analysis; only population-level surveillance quantities are used.

---

## 1. Sources actually read this run (all in-repo)

| File | Used for |
|---|---|
| `data/processed/DRC_numerical_data_daily.csv` | DRC daily cumulative confirmed cases / deaths / recoveries / suspects. Series now runs to **2026-10-18 (9,552 / 4,602)**; recoveries **2,550**, suspects in isolation **937**. Verified directly: the **2026-10-03 row has been back-filled this round** (8,544 / 4,114), which was missing last week; **2026-10-07 and 2026-10-08 still carry blank case/death cells** (recoveries and isolation populated). Suspected-case column still frozen at 2026-08-04 (270), suspected-death column at 2026-07-11 (91), suspects-under-investigation at 2026-08-04 (13,393). |
| `data/processed/DRC_numerical_data_daily_metadata.json` | Provenance (INRB-UMIE/BDBV2026-Data mirror of INSP sitreps). GitHub series `latest_date` **2026-10-16** (9,415 / 4,536 / 2,522 / 916); `insp_fallback` for **2026-10-18** (SitRep **N°157**); `insp_gap_fallbacks` for **2026-10-17** (N°156) and **2026-10-15** (N°154). A `github_parser_conflict` on **2026-10-11** (github 9,066 vs parser 9,065) was resolved to GitHub. The defective 7–8 October parser records ("4" cases / "2" deaths) remain in the metadata and the corresponding CSV cells remain blank, which is the correct handling. |
| `data/spread-summaries/spread_summary.json` | DRC national record (line 1033) with INSP daily narratives **N°150–N°157 (11–18 October)**, each giving the day's new confirmed cases and the community / intra-CTE split of confirmed deaths; provincial records Ituri (line 2061) and North Kivu (line 6245) to 18 October; zone records Bunia (4410), Rwampara (3587), Nizi (8890), Bambu (8207), Mongbwalu (2794), Beni (11449), Butembo (6888), Katwa (7596). **WHO AFRO external situation report 21 (data as of 4 October) is still the latest WHO weekly report in the repo** (lines 16185, 21741, 21762) — no report 22 exists anywhere in `data/`. |
| `data/npi-summaries/npi_summary.json` | National alert cascade 11–18 October (line 903: alerts, verified, validated, investigated, transferred); national contact listing/follow-up 11–18 October (line 2000); Ituri safe-burial alerts, burials and post-mortem swabs 11–18 October (line 2938); North Kivu safe-burial alerts/expected deaths, burials and swabs 11–18 October (line 14821); Ituri community-alert and community-death-alert volumes (line 10716); North Kivu community alerts against the 650/day expectation (line 16516); Ituri IPC ring opening (line 14148); decontamination/ring detail (line 9230); school sensitisation at Biakato (line 11371). |
| `data/context-summaries/context_summary.json` | Daily national and provincial laboratory positivity 11–18 October with the standing institutional reading that **"testing continues to reach only a fraction of the infections occurring"** (line 35810); contact-follow-up narrative with provincial and zone detail (line 5731); alert-investigation gaps in Ituri (line 7981); Ituri and provincial bed occupancy 11–18 October (line 13956); point-of-entry traveller volumes and alert yield (lines 6595, 17339); transfer refusals and discharges against advice (line 10492); North Kivu IPC-kit stockouts (line 9854); Ituri IPC-kit stockouts and burial resistance (lines 2454, 14575, 15908); Ituri ambulance/transport constraints (line 12444); **Ituri's 16 October table carrying 493 confirmed deaths "to be allocated" by health zone, against 223–233 in late August (line 15365)**; health-worker toll, where **WHO's key figures for 4 October (245 health-worker cases, 47 health-worker deaths) remain the latest** (line 672); the **Mongbwalu retrospective record review** — 256 patient records for 1 April–14 May 2026 yielding 57 hospital deaths, plus **45 community deaths (26 CECA 20, 19 Mongbwalu) never previously notified, "indicating substantial under-ascertainment of community deaths"** (line 3889); death-based validation shares 11–13 October (line 19157); provider non-payment and the Bunia strike (line 16607). |
| `data/pharma-summaries/pharma_summary.json` | Case-management capacity at the anchor: Ituri **393 patients at 38% occupancy (17 Oct) and 429 at 41% (18 Oct)**, 45 and 59 critically ill (line 2340); Haut-Uélé 44 patients for 169 beds (26%); Ituri blood stock **16 bags (15 Oct) → "imminent stock-out, 6 bags" (17 Oct) → 103 bags after a 100-bag CNTS delivery (18 Oct)** (line 4022); Bas-Uélé still without a standardised CTE or ambulance (line 7109); **free-of-charge-care medicines distributed in targeted Ituri health zones and the mass antimalarial distribution (AMMA) launched in Bunia, Rwampara, Nyankunde and Mongbwalu** (lines 308, 6850); Tshopo experimental-treatment and post-exposure-prophylaxis counts (line 6824); Musienene CTE began caring for patients 16 October (line 2340). |
| `data/web_research/flexible_summary.json` | Benchmarks, all **unchanged** this round: **WHO Secretariat IHR EC triangulation "3 to 4 times larger"** (line 5213; meeting 18 Aug, report 28 Aug; assessment period 17 May – 12 Aug; `confidence: high`), with mortality treated as the more reliable growth indicator "given higher relative ascertainment of fatal outcomes" (mortality-based Rt 1.55 vs case-based 1.24); pooled BDBV CFR **32.8% (25.8–40.2)** (line 6459); EID 2007 reanalysis adjusted CFR **31.4% (21.8–42.8) pre / 25.1% (16.3–34.6) post** with case under-ascertainment ≈15% (line 7288); scoping-review band **25–51%**; 2025 Sudan-virus mortality-surveillance yield (**21.4%** of cases found through death-alert investigations, line 8147); the "detection ceiling" preprint (line 462); the live Bayesian outbreak-size nowcast record (line 1001) still carries **no numerical output**. |
| `data/web_research/other_findings_summary.json` | **Level benchmark unchanged for a fifth week** (burden-gap record `end_date` still **2026-09-02**, line 351): Africa CDC via AP/ABC (2 Sep) "three times the recorded figure"; 21 Aug "only 30 to 40 percent of cases have been detected"; WHO 2–4× / "more than double". Contact-tracing-coverage record also unchanged (`end_date` 2026-10-12, line 296). New this round: **72 of 97 implementing structures barred from field operations pending financial accreditation** (15–16 Oct, line 4150); the **Nord-Ubangi eighth-province** extension; and a **reporting discrepancy record (line 4351)** in which the North Kivu governor gives **1,252 deaths as of 17 October with a 60% CFR** against a health-ministry epidemiological report for the same date giving an **overall CFR of 48.2%**. |
| `data/web_research/effectiveness_summary.json` | **WHO's 15 October assessment** (line 5496): some zones declining, new flare-ups elsewhere, **no durable fall in transmission at national level**; Ituri >70% of confirmed cases since the start; response challenges listed as **delayed case detection, difficulty tracing contacts, obstacles to accessing care, population mobility, insecurity and hard-to-reach communities**; North Kivu suspect beds nearly full and ambulance transport limited. Also the 72-of-97 accreditation suspension (line 5841); **Wamba (Haut-Uélé) introduced periodic home visits because people feared going to hospital**, with WHO AFRO's regional director saying some deaths occur in communities rather than health centres and that convincing infected people to seek care has been one of the biggest challenges (line 5878); a Beni-Butembo-Lubero health-worker strike notice over PPE and risk allowances; the University of Kisangani suspending clinical internships for 30 days citing insufficient PPE; Tchomia reaching 21 days without a case. The October-divergence and North Kivu records (>70% of cases outside known contacts, at least 60% of deaths outside treatment centres, 23% of expected contacts traced) are **unchanged** at 6–12 October. |
| `data/web_research/acceptance_summary.json` | New mid-October acceptance evidence: a **Nizi health-zone study (WHO-supported, released 15 October)** finding that most patients first suspect malaria (self-medication) or poisoning (traditional healer), so **patients often reach care only when their condition is irreversible**, and that direct contact with bodies during mourning increases risk (line 5310); **denial that the epidemic exists persisting in Lubero (North Kivu) and Panduru chiefdom (Mahagi, Ituri)** on 15–19 October (line 5351); a newsletter synthesis of **refusal of temperature checks in Butembo and patients avoiding hospitals for fear of being sent to a treatment centre** (line 5604); **fear of hospitals and mobile mining populations in Wamba** (line 5455); stigma toward patients, survivors and health workers; the 19 October "Stop Ebola" shutdown day in North Kivu (after the anchor). |
| `data/processed/README_bdbv2026_mobility_data.md` | Mobility mirror unchanged (manifest `checked_at` **2026-07-27T00:18:32Z**, snapshot unchanged since; IDP matrices end 2025-12-22; Flowminder April 2026 matrices; 7 Uganda-bound PoEs). Structural, not observational — supports the *where* of under-observation but cannot quantify a reporting rate. |

Applied external benchmarks are labelled where they appear (§3, §4, §5) and treated as uncertain. No
remembered or off-repo numbers are used.

---

## 2. Frame and anchor

**`anchor_date` = 2026-10-18** — the latest date on or before the cutoff on which the DRC series
reports cumulative confirmed cases or deaths. Verified directly against the CSV tail:

```
DRC,2026-10-13,9212,4441,2448,,,903,
DRC,2026-10-14,9277,4478,2486,,,924,
DRC,2026-10-15,9348,4510,2507,,,916,
DRC,2026-10-16,9415,4536,2522,,,916,
DRC,2026-10-17,9455,4561,2530,,,925,
DRC,2026-10-18,9552,4602,2550,,,937,
```

**Anchor values:** **9,552 cumulative confirmed cases** and **4,602 confirmed deaths**
(crude case fatality **48.18%**), from INSP situation report **N°157 for the reporting day of
18 October 2026** (97 new confirmed cases — North Kivu 48, Ituri 42, Haut-Uélé 7 — and 41 confirmed
deaths of the day = 30 community deaths confirmed by post-mortem swab + 11 intra-CTE deaths, of which
6 in Ituri, 4 in North Kivu and 1 in Haut-Uélé).

**Series-quality reconciliation — the narrative, the CSV and three external sources agree.**

| Date | Sitrep | New confirmed cases | National lab positives | Community deaths | Intra-CTE deaths | Deaths of day | CSV cumulative |
|---|---|---|---|---|---|---|---|
| 11 Oct | N°150 | 88 | 88 | 37 | 8 | 45 | 9,066 / 4,381 |
| 12 Oct | N°151 | 79 | 79 | 18 | 11 | 29 | 9,144 / 4,410 |
| 13 Oct | N°152 | 68 | 68 | 20 | 11 | 31 | 9,212 / 4,441 |
| 14 Oct | N°153 | 65 | 65 | 22 | 15 | 37 | 9,277 / 4,478 |
| 15 Oct | N°154 | 71 | 71 | 18 | 14 | 32 | 9,348 / 4,510 |
| 16 Oct | N°155 | 67 | 65 | 18 | 8 | 26 | 9,415 / 4,536 |
| 17 Oct | N°156 | 40 | 40 | 9 | 16 | 25 | 9,455 / 4,561 |
| 18 Oct | N°157 | 97 | 97 | 30 | 11 | 41 | **9,552 / 4,602** |

Summation checks, all by hand:
* **Deaths.** 45+29+31+37+32+26+25+41 = **266**; 4,336 + 266 = **4,602** ✓, and every daily CSV
  increment matches the narrative exactly (45, 29, 31, 37, 32, 26, 25, 41).
* **Community / intra-CTE.** 37+18+20+22+18+18+9+30 = **172**; 8+11+11+15+14+8+16+11 = **94**;
  172 + 94 = **266** ✓.
* **Cases.** 88+79+68+65+71+67+40+97 = **575**; 8,978 + 575 = 9,553 against the CSV's **9,552**.
  The single unit of difference is at **12 October**, where the CSV increment is 78 and the narrative
  says 79. Negligible, and recorded as a disagreement rather than silently reconciled.
* **Laboratory stream.** Daily national positives (88, 79, 68, 65, 71, 65, 40, 97) reproduce the case
  increments on seven of eight days; only 16 October differs (65 positives against 67 confirmations).
  The case series remains, in substance, the laboratory-positive series.
* **External corroboration of the count base.** Radio Okapi (16 Oct) reports "more than 9,000 cases
  and **4,410** deaths", which is the CSV value for **12 October** exactly. A health-ministry
  epidemiological report with data as of **17 October** gives an **overall case fatality of 48.2%**;
  the CSV gives 4,561 / 9,455, and 9,455 × 0.48239 = 4,561.0 ⇒ **48.24%** — a match to one decimal.

**Where in-repo sources disagree (rule: WHO / national institute over aggregators).**
* **Counts.** INSP reaches the anchor. **WHO's weekly external series did not update this round** —
  report 21 (data to 4 October) is still the latest in the repo, so the independent weekly check is
  now **14 days stale** at the anchor. This widens, rather than moves, the case interval.
* **Level benchmark.** The **WHO Secretariat's 3–4× triangulation** (`confidence: high`) continues to
  govern over **Africa CDC's 30–40% detected** (wire-quoted, `confidence: med`). They intersect on
  0.300–0.333; Africa CDC's 2 September restatement lands at 0.333. **Neither was updated this round**
  (the burden-gap record still ends 2026-09-02, now **47 days** before the anchor; the governing WHO
  data cut of 12 August is **67 days** before it, over which reported cases rose from **4,665** to
  **9,552**, i.e. **+104.8%**).
* **Expected true CFR.** Three literature benchmarks conflict (pooled 32.8%; adjusted 31.4%/25.1%;
  band 25–51%). None is WHO/MoH, so none takes authority precedence; they are triangulated in §3.
* **Contact-tracing coverage** remains four unreconciled measures, never averaged: (a) share of
  *expected* contacts ever identified — **23%** (Africa CDC/Kaseya, 6 Oct) against **~7%** implied by
  the WHO 420,000-expectation quoted on 25 Sep and **16%** (AP, 21 Aug); (b) share of *listed*
  contacts seen (INSP **79.03%** over the anchor week); (c) *depth* of listing (**3.428** contacts per
  cumulative case at 18 October, against WHO's own note of 13); (d) share of cases arising **outside**
  monitored contacts (**>70%**, Kaseya 6 Oct). None of these was refreshed this round.
* **North Kivu death count.** The provincial **governor** states **1,252 deaths as of 17 October** with
  a 60% case fatality; INSP's North Kivu provincial table gives **1,156 deaths of 2,036 cases
  (56.78%)** on the same date (2,036 × 0.5678 = 1,156.0). The governor's figure is **8.3% higher**
  (1,252 / 1,156 = 1.083). The repo explicitly flags the scope as unstated and unresolved, so this is
  used **directionally only**, as a weak additional hint that the confirmed-death series undercounts
  North Kivu.
* **Alert-cascade percentages.** On **13 and 15 October** INSP's stated verification percentages
  (93.8% and 92.9%) do not reproduce from its own counts (3,080/3,140 = 98.09%; 3,421/3,779 = 90.53%).
  All cascade arithmetic below is computed from the **raw counts**, not the stated percentages.
* **Headline-indicator defects persist.** Provincial transmission remained partial: five of eight
  anchor-week days had only five of seven provinces reporting alerts; Ituri's community-engagement
  pillar was transmitted by only **12 of 28 health zones (42.9%) on 11 October** and **10 of 28
  (35.7%) on 12 October**, so Ituri's community-alert volumes below are **understated**.

---

## 3. Shared CFR structure (input to both metrics)

**Observed at the anchor (2026-10-18).**

1. **Crude CFR:** 4,602 / 9,552. 9,552 × 0.48178 = 4,601.96 ⇒ **48.18%** (48.30% at the previous
   anchor). Independently corroborated at 48.2% by the ministry's 17 October epidemiological report.
2. **Resolved-outcome CFR:** deaths 4,602, recoveries 2,550 ⇒ resolved **7,152**.
   7,152 × 0.64346 = 4,602.0 ⇒ **64.35%** (64.79% a week ago). Resolution completeness
   7,152 / 9,552 = **74.87%** (9,552 × 0.74874 = 7,152.0), up from 74.54%; cases with no recorded
   outcome 9,552 − 7,152 = **2,400 (25.13%)**.
3. **Increments since the previous anchor (8-day step, 10 Oct → 18 Oct):** cases 8,978 → 9,552 =
   **+574** (71.75/day, against 67.00/day over the previous eight-day window, **+7.1%**); deaths
   4,336 → 4,602 = **+266** (33.25/day against 32.00/day, **+3.9%**); deaths added per case added
   266 / 574 = **46.34%** (574 × 0.46341 = 266.0), against 47.76% a week ago — cases grew faster than
   deaths this week, which is the reverse of last week.
4. **Provincial and zone CFRs at the anchor (INSP tables, 18 October):** Ituri
   **6,960 / 3,217 = 46.22%** (6,960 × 0.46222 = 3,217.0); North Kivu **2,084 / 1,176 = 56.43%**
   (2,084 × 0.56429 = 1,176.0), down from 57.09%; best-ascertained large zones **Bunia
   1,895 / 633 = 33.40%**, **Rwampara 1,167 / 403 = 34.53%**, **Nizi (17 Oct) 827 / 298 = 36.03%**,
   **Bambu (13 Oct) 216 / 48 = 22.22%**; worst **Beni 524 / 354 = 67.56%**, **Katwa 644 / 393 =
   61.02%**, **Butembo 312 / 188 = 60.26%**. Ituri + North Kivu = 9,044 of 9,552 = **94.68%** of the
   caseload.

**Censoring-adjusted CFR among *reported* cases (φ_r).** Deaths resolve faster than recoveries, so
48.18% is biased low and 64.35% biased high. Dividing the anchor death count by the case count at
several lags (all case values taken from the CSV; 7 and 8 October are blank there, so those two lags
are unavailable):

* 6-day lag: cases(12 Oct) = 9,144 ⇒ 9,144 × 0.50328 = 4,602.0 ⇒ **0.5033**
* 8-day lag: cases(10 Oct) = 8,978 ⇒ 8,978 × 0.51258 = 4,602.0 ⇒ **0.5126**
* 9-day lag: cases(9 Oct) = 8,914 ⇒ 8,914 × 0.51627 = 4,602.0 ⇒ **0.5163**
* 12-day lag: cases(6 Oct) = 8,728 ⇒ 8,728 × 0.52726 = 4,602.0 ⇒ **0.5273**
* 14-day lag: cases(4 Oct) = 8,603 ⇒ 8,603 × 0.53493 = 4,602.0 ⇒ **0.5349**

→ **φ_r ≈ 0.520 central** (the 10-to-11-day region, interpolating between the 9-day 0.5163 and the
12-day 0.5273), **defensible range [0.503, 0.535]** — down marginally from last week's 0.522 because
cases accelerated (+7.1%) faster than deaths (+3.9%) over the step.
**This is the allowance for deaths among recent cases that have not yet occurred or been reported** —
it is what keeps reporting delay from being read as underreporting.

**Expected/true CFR (φ_t) — labelled external benchmarks, all in-repo, all uncertain:** adjusted
**31.4% / 25.1%** (EID 2007 reanalysis); pooled **32.8% (25.8–40.2)**; band **25–51%** (scoping
review); best-ascertained in-repo subgroup, frontline health personnel, **47 / 245 = 19.18%** on WHO's
4 October key figures — **still the latest in the repo and still with a death numerator that has not
moved since mid-September**, so it is used only as a soft argument that φ_t is *not* at the top of its
band; best-ascertained geographies **Bunia 33.40%**, **Rwampara 34.53%**, **Nizi 36.03%**,
**Bambu 22.22%**.

**Chosen φ_t = 0.38 central, 0.28–0.50 — held unchanged for the fifth week.** The week's movements
again roughly cancel. Favourable: Ituri holds **~1,040 beds at 38–41% occupancy** (393 patients on
17 Oct, 429 on 18 Oct), Haut-Uélé at 26% (44 patients for 169 beds), the **Musienene CTE began
receiving patients on 16 October**, North Kivu's provincial CFR fell 57.09% → 56.43%,
free-of-charge-care medicines were distributed in targeted Ituri zones and 100 bags of blood reached
Ituri on 18 October. Adverse: Ituri's blood stock fell to **16 bags (15 Oct)** and then to an
**imminent stock-out with 6 bags (17 Oct)** while 45–59 patients were critically ill; **55.1% (27 of
49) of North Kivu's notified deaths on 14 October and 63.2% (36 of 57) on 15 October occurred in
non-dedicated health-care establishments**; a health-worker strike notice was served in
Beni-Butembo-Lubero over PPE and risk allowances; the University of Kisangani suspended clinical
internships for 30 days citing insufficient PPE; **72 of 97 implementing structures were barred from
field operations** on 15–16 October; and there is still no licensed BDBV therapeutic.
A genuinely new consideration this week cuts **against** reading the whole CFR excess as missed mild
cases: the **Nizi study** documents that most patients self-medicate for malaria or consult a
traditional healer first and **reach care only when their condition is irreversible**. Late
presentation raises the *true* CFR as well as the observed one. I have not moved φ_t on that alone,
but I record it as the reason the φ_t uncertainty is now tilted slightly **upward**, which tilts
r_D/r_C slightly **downward**.

**Ratio of death- to case-reporting rates, r_D / r_C = φ_r / φ_t** (the censoring factor cancels,
because it applies to the reported and the true series alike):

| Reference for φ_t | Arithmetic | r_D / r_C |
|---|---|---|
| Scoping-review upper limit 0.50 | 0.520 / 0.50 | **1.04** |
| Meta-analysis CI upper 0.402 | 0.520 / 0.402 | **1.29** |
| **Chosen φ_t 0.38** | 0.520 / 0.38 | **1.368** |
| Best-ascertained large zone (Bunia), crude-to-crude | 0.48178 / 0.33404 | **1.442** |
| Meta-analysis pooled point 0.328 | 0.520 / 0.328 | **1.585** |
| EID adjusted, pre-intervention 0.314 | 0.520 / 0.314 | **1.656** |
| EID adjusted, post-intervention 0.251 | 0.520 / 0.251 | **2.07** |
| Frontline-worker cohort (WHO 4 Oct), crude-to-crude | 0.48178 / 0.19184 | **2.51** (numerator stale) |

→ **r_D / r_C ≈ 1.368 central, 1.04–1.79 range.** Direction: **deaths remain better ascertained than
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

**Signals pointing UP (better ascertainment), measured over 11–18 October (8 days).**

| Signal | Arithmetic at the anchor week | Direction, magnitude |
|---|---|---|
| **Alert volume rose sharply** | Alerts 2,503+3,098+3,140+4,048+3,779+3,320+2,659+3,244 = **25,791 over 8 days = 3,223.9/day**, against 17,900 over 7 days = 2,557.1/day ⇒ **+26.1%** (3,223.9 / 2,557.1 = 1.2607) | **Up, strong** — but five of eight days had only five of seven provinces reporting |
| **Validated suspected cases rose in proportion** | Validated 334+522+513+612+545+530+458+474 = **3,988 = 498.5/day**, against 2,807 over 7 days = 401.0/day ⇒ **+24.3%** (498.5 / 401.0 = 1.2432) | Up, strong — the net is being cast wider |
| **Testing throughput rose again** | Samples 423+419+394+506+462+455+411+500 = **3,570 = 446.25/day**, against 2,824 over 7 days = 403.4/day ⇒ **+10.6%** (446.25 / 403.43 = 1.1062) | Up, moderate |
| **North Kivu positivity fell on more testing** | NK 13–18 Oct: positives 25+28+22+14+9+48 = **146**; samples 157+216+128+239+185+247 = **1,172** ⇒ **12.46%** (1,172 × 0.1246 = 146.0), against 14.63% last week, on throughput **195.3/day against 182.6/day (+7.0%)** | Up, moderate — in the growth province |
| **North Kivu community-alert notification roughly doubled** | Notified / 650 expected: 266, 435, 469, 561, 263, 266, 372, 562 ⇒ **3,194 / 5,200 = 61.42%** (5,200 × 0.6142 = 3,193.8), against 26.8–41.4% midweek last week with only the final day at 60.9% | **Up, strong** — community notification is the channel that finds what the formal system never sees |
| **Ituri community death-alert notification rose** | Ituri community actors notified **2,635 community alerts of which 1,011 deaths** over the eight days = **126.4 death alerts/day**, against **110.5/day** last week (**+14.4%**), and on a reporting base covering only 36–43% of the province's health zones on two of the days | Up, moderate — and understated |
| **Alert verification stayed high** | Verified 2,503+3,047+3,080+3,988+3,421+3,289+2,651+3,241 = **25,220 of 25,791 = 97.79%** (571 unverified; 571 / 25,791 = 2.21%), against 99.50% last week | Flat-to-slightly-down, small |
| **Malaria removed as a competing diagnosis in the epicentre's core zones** | **Mass antimalarial distribution (AMMA) launched in Bunia, Rwampara, Nyankunde and Mongbwalu**, with free-of-charge-care medicines distributed in the targeted Ituri zones. The Nizi study shows most patients first self-treat for malaria; stripping malaria out of the febrile-illness pool should raise the share of true cases entering the Ebola cascade | Up, small-to-moderate — mechanism clear, effect not yet measurable in the repo |
| **Count base independently corroborated three ways** | Ministry epidemiological report (data to 17 Oct) CFR **48.2%** against the CSV's 4,561 / 9,455 = **48.24%**; Radio Okapi (16 Oct) "more than 9,000 cases and **4,410** deaths" = the CSV's 12 October value exactly; the 3 October gap in the series has been **back-filled** (8,544 / 4,114) | Up, small — reduces model risk that the series itself is drifting |

**Signals pointing DOWN (worse ascertainment).**

| Signal | Arithmetic / value at or near the anchor | Direction, magnitude |
|---|---|---|
| **National positivity rose on more tests, and the rise is in the epicentre** | National positives/samples **573 / 3,570 = 16.05%** (3,570 × 0.1605 = 573.0), against **15.37%** last week, on **+10.6%** throughput. Decomposed: **Ituri 226 / 1,232 = 18.34%** (13–18 Oct) against 17.05%, on throughput **205.3/day against 177.6/day (+15.6%)** — more testing finding a *higher* positive fraction; North Kivu moved the other way (12.46%) | **Down, moderate** — the mirror image of last week's best signal, and it is now the province holding ~73% of the caseload |
| **Follow-up of listed contacts fell** | Seen/under-follow-up: 21,512/27,043, 25,469/32,811, 26,870/32,864, 25,956/33,264, 27,976/35,306, 26,216/33,125, 28,144/35,162, 25,164/32,744 ⇒ **207,307 / 262,319 = 79.03%** (262,319 × 0.79029 = 207,307), against **81.45%** last week; below the 95% threshold on every single day. On 18 October **Ituri stood at 69.9% and Bunia at 26.0% (936 of 3,599)** | **Down, strong** — the epicentre's principal zone saw roughly a quarter of its own listed contacts |
| **Listing depth fell again** | Contacts under follow-up at the anchor 32,744 against 9,552 cumulative cases = **3.428 per case** (9,552 × 3.428 = 32,744), against 3.531 a week ago and 3.868 two weeks ago; WHO's own note is 13 | Down, moderate — the listing base is shrinking relative to the caseload for a third week |
| **IPC ring opening collapsed** | Ituri opened/expected: 8/22, 26/55, 9/49, 20/36, 16/26, 13/41, 27/35, 20/26 ⇒ **139 / 290 = 47.93%** (290 × 0.47931 = 139.0), against **61.26%** last week. INSP's own wording moves from "insufficient" to "very insufficient" (16 Oct) | **Down, strong** — more than half of case rings never opened |
| **Suspect investigation slipped off 100%** | Investigated 334+496+506+612+528+513+450+468 = **3,907 of 3,988 = 97.97%** (81 uninvestigated), against **100.00%** last week. Every single national gap was in **Ituri** (26, 7, 16, 16, 8 and 6 suspects left uninvestigated on 12, 13, 15, 16, 17 and 18 October, named at Rwampara, Nyankunde and Mongbwalu) | Down, moderate |
| **Timely transfer fell again** | Transferred 143+262+317+242+240+271+151+232 = **1,858 of 3,907 investigated ⇒ 47.56%** (3,907 × 0.47556 = 1,858.0), against **49.13%** last week, and as low as **33.6%** on 17 October. WHO still calls timely isolation and referral the principal weakness of the cascade | Down, moderate |
| **Response-capacity shock inside the anchor window** | **72 of 97 implementing structures barred from field operations** pending financial accreditation (announced 15 October, reported 16 October); Ituri's point-of-entry providers unpaid since September, with a **strike affecting the Bunia health zone on 14 October**; a health-worker strike notice in Beni-Butembo-Lubero; the University of Kisangani suspending clinical internships. No in-repo source quantifies what share of field activity the 72 structures represent | **Down, strong but unquantified** — this is the single largest new uncertainty this week |
| **Care-seeking barriers documented explicitly** | **Nizi study (released 15 Oct):** most patients first suspect malaria (self-medication) or poisoning (traditional healer) and reach care only when irreversible. **Wamba** introduced periodic home visits because residents feared going to hospital, with deaths clustered in constantly moving mining populations. **WHO AFRO's regional director**: convincing infected people to seek care has been one of the biggest challenges. Denial that the epidemic exists persists in **Lubero** and **Panduru**; residents in **Butembo** refused temperature checks and avoided hospitals for fear of referral | **Down, moderate** — direct, named, mid-October evidence of the never-presenting mechanism |
| **WHO's own 15 October reading** | Some zones declining, new flare-ups elsewhere, **no durable fall in transmission at national level**; the listed response challenges begin with **delayed case detection** and include **obstacles to accessing care** and **hard-to-reach communities** | Down, moderate |
| **Point-of-entry yield remains negligible, and refusals persist** | 241,651–289,038 travellers recorded daily at 97–98% screening, against **10 alerts (11 Oct), 7 (12 Oct), 9 (13 Oct), 2 (14 Oct), 14 (15 Oct), 4 (16 Oct)** across the whole national network; Ituri transferred **none** of its validated point-of-entry suspects on 13 October and **half** on 16, 17 and 18 October because of refusals | Down: volume without yield |
| **Geographic extension into thin coverage** | The outbreak reached an **eighth province, Nord-Ubangi** (2 confirmed cases on 16 October); WHO report 21 had already listed **18 of 64 affected zones** with no case in 21 days | Down, small — new territory is the least-observed territory |
| **Analysis-base defects persist** | Suspected-case counter frozen at **270 since 4 August**, suspected-death counter at **91 since 11 July**, suspects-under-investigation at **13,393 since 4 August**; health-worker figures unchanged since 4 October; **no WHO weekly report 22**; 7–8 October case/death cells still blank; INSP's own verification percentages for 13 and 15 October do not reproduce from its counts | Down (documentation / comparability) |

**Signals the permitted evidence does not let me assess.** No serosurvey of the affected population
exists anywhere in the repo for this outbreak — the only serology record is a 2018 **pre-outbreak,
non-outbreak-area, Zaire-ebolavirus** survey in Kasai-Oriental, which cannot bound the BDBV
asymptomatic fraction here — so "true cases" means *true symptomatic infections meeting the case
definition*, not true infections. No capture–recapture or line-list-completeness study for the 2026
outbreak exists in the repo. The live Bayesian outbreak-size nowcast record still carries **no
numerical output**, so no independent model check was possible. No in-repo source quantifies the
operational effect of removing 72 of 97 implementing structures from the field.

**Chosen distribution — DRC cases `reporting_rate`:** median **0.329**, 50% CI **[0.282, 0.380]**,
90% CI **[0.209, 0.491]** → factor median **3.04×**, 90% **2.04×–4.78×**.

*Construction.* The median stays just **below the 3× consensus point** (0.333) on which the WHO
Secretariat's upper bound, Africa CDC's 2 September restatement and the upper end of Africa CDC's
21 August band converge. It moves **down by 0.003** from last week's 0.332. The reasoning is that this
week the surveillance system took in **much more raw material** but **converted less of it**:

* **Inputs up a lot.** Alerts +26.1%, validated suspects +24.3%, samples analysed +10.6%, North Kivu
  community alerts from ~27–41% to **61.4%** of the 650/day expectation, Ituri community death alerts
  +14.4%.
* **Conversion steps all down.** Suspect investigation 100.00% → **97.97%** (every gap in Ituri),
  timely transfer 49.13% → **47.56%**, IPC ring opening 61.26% → **47.93%**, listed-contact follow-up
  81.45% → **79.03%**, listing depth 3.531 → **3.428** contacts per case.
* **The diagnostic field indicator reversed where it matters.** National positivity rose 15.37% →
  **16.05%** on 10.6% more testing, and the rise is entirely **Ituri** (17.05% → **18.34%** on 15.6%
  more testing), which holds roughly three-quarters of the cumulative caseload. North Kivu's
  improvement (14.63% → 12.46%) is real but is the smaller share of the denominator.
* **A capacity shock landed inside the window.** 72 of 97 implementing structures barred from field
  operations on 15–16 October, unpaid border-surveillance providers with a strike at Bunia on
  14 October, and strike notices elsewhere.
* **Against all that**, the sheer growth in alert and sample volume, the North Kivu community-alert
  recovery, and the launch of mass antimalarial distribution in the four core Ituri zones are genuine
  upward forces, which is why the move is **−0.003** and not larger.

The move is deliberately small for the same reason as last week: national positivity has now flipped
sign in **four consecutive weeks** (13.61% → 16.84% → 15.37% → 16.05%), and the in-repo preprint on
laboratory indicators warns explicitly that positivity and volume changes require contextual
corroboration before being read as transmission or detection signals.

*Intervals.* The 50% interval **[0.282, 0.380]** spans the interior of the WHO 3–4× band and reaches
into the upper half of Africa CDC's 30–40%. The lower tail carries the WHO 4× bound together with the
23%-of-expected-contacts / >70%-of-cases-outside-contacts reading, the collapse in ring opening, the
Bunia follow-up rate of 26%, and the possibility that the partner suspension degrades detection
materially. The upper tail carries the "more than double" reading of the July WHO statement combined
with the 26% rise in alert volume, the 24% rise in validated suspects, the North Kivu positivity fall
and the antimalarial campaign. 90% width in rate space **0.282**, **slightly wider** than last week's
0.276, because (i) WHO's independent weekly series did **not** update and is now 14 days stale,
(ii) the positivity signal points in opposite directions in the two main provinces, and (iii) the
operational effect of the 72-of-97 suspension is entirely unquantified in the repo.

**Implied true cumulative cases (context only):** 9,552 / 0.329 = **≈29,030**
(50%: 25,140–33,870; 90%: 19,450–45,700).

---

## 5. DRC — deaths

| Signal | Arithmetic / value | Direction, magnitude |
|---|---|---|
| **Ituri post-mortem swab coverage of burial alerts rose for a second week** | Alerts/burials/swabs: 68/55/56 (11 Oct), 113/80/76 (12), 113/79/88 (13), 94/61/64 (14), 102/64/69 (15), 99/59/75 (16), 89/74/65 (17), 76/44/51 (18). Alerts **754**, swabs **544** ⇒ **72.15%** (754 × 0.72148 = 544.0), against **69.60%** last week on the identical convention. On a **new-alert** basis (stripping the 15+5+15+2+14+14 = 65 carried-over alerts: 689 new) coverage is **544 / 689 = 78.95%**, against 75.94% | **Up, moderate** — the mechanism that maps most directly to community capture, and the only clean like-for-like weekly comparison |
| **Ituri burial completion slipped** | Burials carried out **516 / 754 = 68.44%** (754 × 0.68435 = 516.0), against 69.45% last week; 9 to 31 burial failures a day, and **32 recorded resistances to safe burial on 13 October alone** (Bambu, Nia-Nia, Tchomia, Mangala, Mandima), 8 at Mandima on 11 October | Down, small-to-moderate |
| **North Kivu again swabbed every newly alerted death, and the backlog persisted** | Published days: 54 new/57 burials/54 swabs (11 Oct), 59/63/59 (12), 39/39/39 (13), 57/62/57 (15), 59/60/59 (16), 58/55/58 (17), 55/62/55 (18); 14 October published no alert or burial counts. **Swabs = new alerts on every published day: 381 / 381 = 100%**. On the expected-death denominator (new + carried over = 660) coverage is **381 / 660 = 57.73%** (660 × 0.57727 = 381.0) against 58.67%, burials **398 / 660 = 60.30%**, and **40–47 alerts were carried over each day** (48 last week), with **50 burials pending for want of family agreement on 14 October** | **Mixed.** Swabbing of newly notified deaths is complete; the carried-over backlog is a **delay** signal (late-reporting task), except where a backlogged body is ultimately buried unswabbed, which is permanent loss |
| **Combined swab coverage of alerted deaths** | New-alert basis: (544 + 381) / (689 + 381) = **925 / 1,070 = 86.45%** (1,070 × 0.86449 = 925.0), against 82.67% last week. Total/expected-alert basis: **925 / 1,414 = 65.42%** (1,414 × 0.65417 = 925.0), against 65.47% — flat | Up on the new-alert basis; flat on the expected basis; and an upper-bound-style indicator, since deaths never alerted are invisible to it |
| **Community-death share stopped falling, and the favourable decomposition disappeared** | INSP daily community/total confirmed deaths, 11–18 Oct: 37/45, 18/29, 20/31, 22/37, 18/32, 18/26, 9/25, 30/41 ⇒ **172 / 266 = 64.66%** (266 × 0.64662 = 172.0), against **64.41%** last week. Decomposed: community confirmed deaths **20.43 → 21.50/day (+5.2%)**; deaths inside treatment centres **11.29 → 11.75/day (+4.1%)**. Last week the share fell because CTE deaths rose 27.9% while community deaths were flat; **this week both rose at similar rates**, so the share ticked back up. Africa CDC's "at least 60%" (6 Oct) remains consistent | **Flat-to-slightly-down** — and the metric ranged from **36.0% to 82.2%** inside this one week |
| **Community death-alert notification rose in both provinces** | Ituri community actors notified **1,011 community death alerts over eight days (126.4/day)**, against 110.5/day (**+14.4%**), on a reporting base covering only 36–43% of the province's zones on two days. North Kivu's community alerts averaged **3,194 of 5,200 expected (61.4%)**, against 26.8–41.4% midweek last week | **Up, moderate** — for the *ever-reported* target specifically, more deaths entering the alert stream raises the chance of eventual swab confirmation |
| **The death channel still carries roughly a third of case detection** | Of suspected cases validated nationally, those validated among the dead rather than the living: **110 of 334 (32.9%) on 11 Oct, 155 of 522 (29.7%) on 12 Oct, 136 of 513 (26.5%) on 13 Oct**. The in-repo 2025 Sudan-virus benchmark put the analogous yield at **21.4%** | Context: the death stream remains a separate, comparatively productive detection channel, which is why r_D > r_C |
| **Care capacity: epicentre slack, growth province still constrained** | Ituri **~1,040 beds at 33–41% occupancy** (337–429 patients, 30–59 critically ill). North Kivu CTE occupancy **88.2% (11–12 Oct)**, with WHO on 15 October reporting its suspect beds nearly full and ambulance transport limited; **55.1% (27 of 49) of its notified deaths on 14 October and 63.2% (36 of 57) on 15 October occurred in non-dedicated health-care establishments**; its ambulance response capacity stayed at **50% (14 of 28)**. The **Musienene CTE opened on 16 October** | Flat-to-slightly-down — this leg earns the funnel's "capture inside ≈ 0.95" assumption but did not improve |
| **Burial-interface acceptance and inputs stayed poor** | 32 recorded resistances to safe burial in Ituri on 13 October; body-bag refusals at Kyondo and Mutwanga (12 Oct); a refusal at Isiro (11 Oct); **decontamination teams assaulted in the Butsili and Butanuka health areas of Beni**; **no decontaminated household anywhere in North Kivu received an IPC kit on any of 11–18 October**; a rupture of consumables at North Kivu's points of control (17 Oct) | **Down, moderate** |
| **Probable and never-notified deaths excluded from confirmed counts** | The national cumulative *suspected deaths* series has been **frozen at 91 since 11 July**; the in-repo **Mongbwalu record review** found **45 community deaths (26 CECA 20, 19 Mongbwalu) never notified at all**, read in `context_summary.json` as "substantial under-ascertainment of community deaths"; **WHO AFRO's regional director (18 Oct)** states that some deaths occur in communities rather than health centres and that persuading infected people to seek care is one of the response's biggest challenges; **Wamba** reports many deaths in constantly moving mining populations | Down — direct in-repo evidence of the never-reported mechanism |
| **A death-registration pipeline under strain** | Ituri's 16 October table carries **493 confirmed deaths "to be allocated"** to a health zone — deaths that occurred in treatment centres and are still awaiting classification — against **223 and 233** in late August | Mostly a *delay/attribution* signal rather than permanent loss, but it widens uncertainty |
| **An external death count above the series** | The North Kivu **governor** gives **1,252 deaths as of 17 October** against INSP's provincial **1,156** (+8.3%); scope unstated and flagged unresolved in the repo | Down, small — used directionally only |
| **CFR structure (§3)** | r_D / r_C ≈ **1.368** (1.04–1.79); WHO's own IHR EC assessment treats deaths as the **more reliably ascertained** stream | Deaths better ascertained than cases, moderately |

**Bottom-up funnel, recalibrated to the observed 64.66% community share.** Let s = true share of
deaths occurring outside designated treatment/transit centres, c = capture there, capture inside
= 0.95. Then r_D = s·c + 0.95(1−s), and the *observed* share outside, s·c / r_D, must equal **0.6466**:

* s·c = 0.6466 r_D and 0.95(1−s) = 0.3534 r_D ⇒ s·c / [0.95(1−s)] = 0.6466 / 0.3534 = **1.829654**
  (check 0.3534 × 1.829654 = 0.646600 ✓) ⇒ **s·c = 1.738171 (1−s)** (0.95 × 1.829654 = 1.738171).
* Last week's chosen point (r_D = 0.460, observed share 0.6441) implies
  s·c = 0.6441 × 0.460 = **0.296286** and 0.95(1−s) = 0.3559 × 0.460 = **0.163714**
  ⇒ 1−s = 0.172330 ⇒ **s = 0.827670**, **c = 0.296286 / 0.827670 = 0.357982**.
* **(a) Holding c = 0.357982:** s(0.357982 + 1.738171) = 1.738171 ⇒ s = 1.738171 / 2.096153 =
  **0.829223**; r_D = 0.357982 × 0.829223 + 0.95 × 0.170777 = 0.296847 + 0.162238 = **0.4591**
  (check 0.296847 / 0.459085 = 0.6466 ✓).
* **(b) Holding s = 0.827670:** c = 1.738171 × 0.172330 / 0.827670 = 0.299520 / 0.827670 =
  **0.361882**; r_D = 0.299520 + 0.163714 = **0.4632** (check 0.299520 / 0.463234 = 0.6466 ✓).
* **(c) c scaled by the measured change in Ituri swab coverage (72.15 / 69.60 = × 1.036638 ⇒
  c = 0.371098):** s = 1.738171 / (0.371098 + 1.738171) = 1.738171 / 2.109269 = **0.824067**;
  r_D = 0.371098 × 0.824067 + 0.95 × 0.175933 = 0.305809 + 0.167136 = **0.4729**
  (check 0.305809 / 0.472945 = 0.6466 ✓).
* **(d) c scaled by the combined new-alert swab-coverage change (86.45 / 82.67 = × 1.045725 ⇒
  c = 0.374350):** s = 1.738171 / 2.112521 = **0.822802**; r_D = 0.374350 × 0.822802 + 0.95 ×
  0.177198 = 0.308016 + 0.168338 = **0.4764** (check 0.308016 / 0.476354 = 0.6466 ✓).

→ The funnel identifies r_D only up to one assumption, but this week **all four readings cluster
tightly, 0.459–0.476**, where last week they spanned 0.366–0.475. That tightening is itself
informative: it happens because the community-death share barely moved (64.41% → 64.66%), so the
constant-s branch no longer collapses. The two empirically best-supported readings, (a) and (c), give
**0.459–0.473, midpoint 0.466**, against 0.461–0.475 (midpoint 0.468) last week — essentially
unchanged.

**Chosen distribution — DRC deaths `reporting_rate`:** median **0.458**, 50% CI **[0.389, 0.536]**,
90% CI **[0.300, 0.681]** → factor median **2.18×**, 90% **1.47×–3.33×**.

*Construction.* Two independent constructions bracket the choice: the **CFR link** gives
1.3684 × 0.329 = **0.4502**, and the **funnel** gives **0.4591 (c constant) to 0.4729 (c scaled by the
measured Ituri swab-coverage gain)**, midpoint 0.466. The chosen median **0.458** sits between the CFR
link and the funnel's conservative end, deliberately **below** the funnel midpoint, because:

1. the funnel's favourable decomposition evaporated — community deaths rose **+5.2%/day** against CTE
   deaths **+4.1%/day**, where last week it was −2.7% against +27.9%, so the share stopped falling;
2. Ituri's burial completion slipped 69.45% → **68.44%** with 32 recorded resistances on a single day,
   North Kivu carried 40–47 alerts forward every day with 50 burials pending for want of family
   agreement on 14 October, and no IPC kit reached any decontaminated household in North Kivu all
   week; and
3. the majority of North Kivu's *notified* deaths (55.1% on 14 Oct, 63.2% on 15 Oct) occurred in
   **non-dedicated health-care establishments**, i.e. outside the structures where capture is near
   complete — which is exactly the population the funnel's low-capture leg describes.

The chosen median implies r_D / r_C = 0.458 / 0.329 = **1.392** (0.329 × 1.392 = 0.457968), i.e. an
implied φ_t of 0.520 / 1.392 = **0.3736** — marginally *below* the 0.380 central assumption, inside the
stated 0.28–0.50 range, and comfortably below the zone-derived ratio (Bunia 1.442) and the
cohort-derived ratio (2.51). I record this explicitly rather than forcing φ_t.

*Why it falls 0.460 → 0.458 (a small net decrease).* (i) **Up** — Ituri swab coverage of burial alerts
rose 69.60% → **72.15%** on an identical convention for a second consecutive week, combined new-alert
swab coverage rose 82.67% → **86.45%**, North Kivu swabbed **every** newly alerted death, Ituri
community death alerts rose **+14.4%** and North Kivu community alerts reached **61.4%** of
expectation. (ii) **Down** — the community-death share stopped falling and its decomposition turned
neutral, burial completion slipped, the North Kivu burial backlog persisted, the majority of North
Kivu's notified deaths occurred outside dedicated structures, acceptance at the burial interface
stayed poor with teams assaulted at Beni, the suspected-death counter remains frozen at 91 since
11 July, Ituri carries 493 deaths awaiting zone allocation, and a provincial official's death count
sits 8.3% above the series. (iii) **Mechanically down** — r_C fell 0.332 → 0.329 and φ_r fell 0.522 →
0.520, taking the CFR link from 0.4561 to **0.4502**. The net of a modestly positive swab story and a
modestly negative community/burial story, with the CFR link pulling down, is **−0.002**.

*Intervals.* 90% width **0.381** in absolute terms (relative width 0.381 / 0.458 = **0.832**, against
0.389 / 0.460 = 0.846 last week), i.e. **relatively narrower**, because the four funnel readings now
cluster inside 0.459–0.476 instead of spanning 0.366–0.476. It stays **wider than the case interval**
because the level benchmark (3–4×) is a *case*-size statement and the death rate is reached only
through the CFR link and the (non-identified) funnel — there is no direct institutional statement in
the repo about death ascertainment. The lower tail reaches 0.300, which accommodates a world in which
the Mongbwalu-style never-notified community deaths are typical of the whole epidemic; the upper tail
reaches 0.681, which accommodates a world in which the death channel is close to the 86.45% new-alert
swab coverage times a modest never-alerted fraction.

**Implied true cumulative deaths (context only):** 4,602 / 0.458 = **≈10,050**
(50%: 8,590–11,830; 90%: 6,760–15,340).

---

## 6. Why the two metrics differ

**Deaths are better ascertained than cases (r_D 0.458 > r_C 0.329, ratio 1.392), and the difference is
earned from the data, not assumed.**

* **Mechanism.** Deaths are discrete, visible events that trigger a dedicated pillar: **100%** of North
  Kivu's newly alerted deaths and **72.15%** of Ituri's alerted deaths (78.95% of its *new* alerts)
  were swabbed in the anchor week, **35.3%** of confirmed deaths occurred inside treatment centres
  where capture is near-complete, and **26.5–32.9%** of all nationally validated suspected cases were
  validated among the dead. Mild and moderate survivors, by contrast, never present: at the anchor only
  **2,550 recoveries** against **4,602 deaths** among 9,552 reported cases, with **2,400 cases
  (25.13%) carrying no recorded outcome at all**.
* **Quantified by the elevated apparent CFR.** Crude **48.18%** / censoring-adjusted **52.0%**
  against **33.40%** in Bunia, **34.53%** in Rwampara, **36.03%** in Nizi and **22.22%** in Bambu, and
  against the labelled **32.8% (25.8–40.2)** pooled, **31.4% / 25.1%** under-ascertainment-adjusted and
  **25–51%** historical benchmarks ⇒ r_D/r_C ≈ **1.368** before the funnel pulls the chosen value to
  **1.392**.
* **Independently endorsed.** The WHO Secretariat's IHR EC assessment uses mortality rather than
  cases as its growth indicator precisely because of "higher relative ascertainment of fatal
  outcomes", and its mortality-based Rt (1.55) exceeds its case-based Rt (1.24).
* **But the gap is bounded above.** It is held below the zone-derived value (1.442) and far below the
  frontline-worker value (2.51, whose numerator is stale), because those subgroups get earlier and
  better care. It rose only marginally, 1.386 → 1.392, because the swab-coverage gains were offset by
  a community-death share that stopped falling, a burial backlog that persisted, and a suspected-death
  counter frozen since 11 July. The newly documented **late-presentation pathway** (Nizi study) is a
  further reason not to push the ratio higher: part of the excess CFR is real mortality caused by
  patients arriving at an irreversible stage, not missed mild cases.

**Joint coherence check.** Implied true crude CFR at the anchor = 10,048 / 29,033 = **34.61%**
(29,033 × 0.34609 = 10,048.0); un-censoring with the same factor used for the reported series
(0.48178 / 0.520 = 0.92650) gives an eventual true CFR of 34.61% / 0.92650 = **37.36%** — inside the
labelled 25–51% band, above the pooled meta-analytic point (32.8%) and below its CI upper edge
(40.2%), and above the adjusted-CFR benchmarks (25.1–31.4%), which is where a setting with ~65% of
deaths outside care, no licensed therapeutic, a constrained growth-province treatment network and
documented late presentation belongs.
At the 50% bounds: (r_C 0.282, r_D 0.389) → 11,830 / 33,872 = 34.93% crude ≈ **37.70%** eventual;
(0.380, 0.536) → 8,586 / 25,137 = 34.16% ≈ **36.87%**. At the joint extremes: (0.209, 0.300) →
15,340 / 45,703 = 33.56% ≈ **36.22%**; (0.491, 0.681) → 6,758 / 19,454 = 34.74% ≈ **37.49%**. Every
combination stays inside the 25–51% band, so the two metric distributions are mutually consistent as
well as individually defensible.

---

## 7. Implied corrected totals (context only — the CSV reports rates and factors)

| Metric | Reported at anchor (2026-10-18) | Implied true (median) | 50% interval | 90% interval |
|---|---|---|---|---|
| cases | 9,552 | ≈29,030 | 25,140 – 33,870 | 19,450 – 45,700 |
| deaths | 4,602 | ≈10,050 | 8,590 – 11,830 | 6,760 – 15,340 |

---

## 8. Change versus the 2026-10-13 prior, and how the prior fared

**Prior (2026-10-13, anchor 2026-10-10):** cases median **0.332**, 50% [0.286, 0.382], 90%
[0.214, 0.490]; deaths median **0.460**, 50% [0.389, 0.540], 90% [0.299, 0.688]. Same DRC-only,
19-quantile schema, so the files are directly comparable.

**How the prior's reasoning held up.**
* The prior raised the **case** rate 0.325 → 0.332 largely on the positivity reversal (national
  16.84% → 15.37% on 8.7% more testing) and on a fully restored front end of the cascade. **Half of
  that has reversed again.** National positivity rose back to **16.05%** on 10.6% more testing, and the
  rise is concentrated in **Ituri** (17.05% → 18.34%). The cascade's conversion steps — investigation,
  transfer, ring opening, contact follow-up — **all** fell. The prior's own caution that positivity
  "has now flipped sign three weeks running" and should not drive large moves was correct; it has now
  flipped four weeks running, and I have again kept the move small (−0.003).
* The prior flagged the **missing 3 October row** and the blank 7–8 October cells. The **3 October row
  has been back-filled** (8,544 / 4,114) and the two blanks remain. One of the prior's residual series
  defects is therefore resolved; the other is not.
* The prior noted that WHO's weekly report 21 had "restored independent corroboration" and narrowed
  the case interval slightly for that reason. **Report 22 did not arrive**, so report 21 is now 14 days
  stale at the anchor. I have given that width back (90% width 0.276 → 0.282). Corroboration this week
  comes instead from the ministry's 17 October CFR of 48.2% (series: 48.24%) and from Radio Okapi's
  4,410 deaths (series: 12 October exactly).
* The prior's **death** funnel moved +0.045 in one week on a volatile community-share window and the
  prior deliberately held its median **below** the funnel band. That was vindicated: this week the
  community share ticked back up (64.41% → 64.66%) and the funnel settled at 0.459–0.473, essentially
  where it was. Holding below the band avoided chasing a one-week swing in both directions.
* The prior's expectation that North Kivu's "swab every newly alerted death" performance would persist
  was **correct** (381 of 381 this week).
* The prior's level benchmarks were **not** refreshed, as it anticipated; the burden-gap record still
  ends 2 September and the contact-tracing record still ends 12 October.

**What I changed, and why.**
* **Cases 0.332 → 0.329.** Inputs rose a lot (alerts +26.1%, validated suspects +24.3%, samples
  +10.6%, North Kivu community alerts to 61.4% of expectation, Ituri death alerts +14.4%, mass
  antimalarial distribution launched in the four core Ituri zones) but **conversion fell across the
  board** (investigation 100.00% → 97.97%, transfer 49.13% → 47.56%, ring opening 61.26% → 47.93%,
  contact follow-up 81.45% → 79.03%, listing depth 3.531 → 3.428), positivity rose on more testing in
  the province holding three-quarters of the caseload, and **72 of 97 implementing structures were
  barred from field operations** inside the anchor window.
* **Deaths 0.460 → 0.458.** Swab coverage improved again (Ituri 69.60% → 72.15%; combined new-alert
  82.67% → 86.45%; North Kivu 100%), but the community-death share stopped falling and its
  decomposition turned neutral, burial completion slipped, the backlog persisted, the majority of North
  Kivu's notified deaths occurred in non-dedicated facilities, and the CFR link fell to 0.4502 because
  r_C and φ_r both edged down.
* **φ_t held at 0.38** for the fifth week, with the uncertainty now tilted slightly upward because of
  the documented late-presentation pathway; **φ_r 0.522 → 0.520** (cases +7.1%/day against deaths
  +3.9%/day); **r_D/r_C 1.368 as the reference, 1.392 as implied by the chosen pair** (implied
  φ_t 0.3736).
* **Case interval widened slightly** (90% width 0.276 → 0.282) because WHO's weekly series did not
  update, the provincial positivity signals point in opposite directions, and the partner suspension is
  unquantified. **Death interval narrowed in relative terms** (0.846 → 0.832 of the median) because all
  four funnel readings now cluster inside 0.459–0.476.
* **Anchor advanced** 2026-10-10 → **2026-10-18** (8,978 / 4,336 → 9,552 / 4,602), an eight-day step
  with no missing days.

---

## 9. Main uncertainties

1. **The level benchmark is stale and unexplained, for a fifth week.** WHO's 3–4× triangulation has a
   data cut **67 days** before the anchor, over which reported cases rose **104.8%**, and the report
   gives no method detail beyond "triangulation across multiple methods and data sources" and no
   interval. Africa CDC's 3× / 30–40% are single wire quotes with no denominator, last restated on
   2 September. **No level benchmark was updated this round.**
2. **Positivity has now flipped sign four weeks running** (national 13.61% → 16.84% → 15.37% →
   16.05%), and this week the two main provinces moved in **opposite** directions (Ituri 17.05% →
   18.34%; North Kivu 14.63% → 12.46%). The in-repo preprint warns that an indicator behaving this way
   cannot be read as a transmission or detection signal without corroboration. This remains the largest
   single source of instability in the case estimate, in both directions.
3. **The 72-of-97 partner suspension is the largest unquantified risk.** No in-repo source says what
   share of field activity the barred structures represent, whether any service was interrupted, or how
   long the suspension will last. If it materially degrades alert investigation, transfer or burial
   teams, both reporting rates belong lower than the medians chosen here; the chosen intervals are
   widened on the case side partly for this.
4. **Inputs rose while conversion fell.** Alerts +26.1% and validated suspects +24.3% against
   investigation, transfer, ring opening and contact follow-up all down. I have read this as
   approximately neutral-to-slightly-negative. A reader who weights raw detection volume more heavily
   would place the case rate nearer 0.34; one who weights conversion would place it nearer 0.30.
5. **The two expected-contact measures still differ by a factor of three** (Africa CDC 9% → 16% → 23%
   against the ~7% implied by the WHO 420,000-expectation), and neither was refreshed this round.
6. **Whether "true size of the epidemic" means cases or cases-and-deaths.** It is read here as
   **cases**; if it also covered deaths, the death reporting rate would sit near 0.25–0.33 — at or
   below the 5th percentile of the death distribution — and r_D/r_C would collapse to ~1. The same
   report's separate remark about "higher relative ascertainment of fatal outcomes" argues for the
   cases-only reading.
7. **The CFR benchmarks conflict and none has authority precedence.** φ_t = 0.38 is a judgement
   between an adjusted historical cluster at 0.25–0.33 and a 2026 setting worse than the historical
   comparator. At φ_t = 0.328 the death reporting rate implied by the CFR link would be ≈0.522; at
   φ_t = 0.50 it would be ≈0.342. The Nizi late-presentation finding argues that part of the observed
   CFR excess is real mortality, which would push φ_t up and the death rate down.
8. **The frontline-worker benchmark is still broken.** WHO's key figures for 4 October (245 cases,
   47 deaths, 19.18%) have not been updated since, and the death numerator has not moved since
   mid-September. I continue to treat it as stale and use it only as a soft lower reference for φ_t.
9. **φ_r (censoring adjustment).** The 10-to-11-day death-lag choice is coarse, and the **blank 7 and
   8 October rows remove the exact 10- and 11-day lag points**; φ_r anywhere in [0.503, 0.535] is
   defensible, which moves r_D/r_C between ~1.32 and ~1.41 at φ_t = 0.38 and hence the CFR-linked
   death level between ~0.435 and ~0.463.
10. **The funnel is not identified.** Constant-c gives 0.4591, constant-s 0.4632, Ituri-scaled c
    0.4729 and combined-scaled c 0.4764. They cluster tightly this week only because the community
    share barely moved; the share itself ranged from **36.0% to 82.2%** inside this one anchor week.
11. **Backlog versus permanent loss.** North Kivu carried 40–47 burial alerts into each following day
    and had 50 burials pending for want of family agreement on 14 October; Ituri carried 2–15. A
    backlogged alert that ends in a swabbed burial is reporting *delay*, which belongs to the
    late-reporting task; one that ends in an unswabbed burial is permanent loss. The repo does not let
    me split them. Likewise Ituri's **493 deaths "to be allocated"** is an attribution backlog, not
    necessarily an undercount.
12. **Is any Ituri decline real?** `effectiveness_summary.json` still records no quantification of how
    much of a zone-level decline is transmission reduction versus reduced detection, and WHO's
    15 October reading explicitly finds **no durable national fall in transmission** while listing
    delayed case detection first among the response's challenges. Ituri's positivity rose this week on
    more testing, which argues that at least part of any apparent slowdown there is not detection
    gain. Day-to-day volatility is extreme at the anchor: **40 confirmations on 17 October against 97
    on 18 October**.
13. **No serology anywhere in the repo for this outbreak.** The only serosurvey record is a 2018
    **pre-outbreak, non-outbreak-area, Zaire-ebolavirus** study in Kasai-Oriental, which cannot bound
    the BDBV asymptomatic fraction. "True cases" therefore means *true symptomatic infections meeting
    the case definition*; a material asymptomatic fraction would push the case reporting rate lower.
14. **Residual series-quality defects.** Suspected-case, suspected-death and
    suspects-under-investigation columns frozen at 4 Aug, 11 Jul and 4 Aug; 7–8 October case/death
    cells still blank; a one-case discrepancy at 12 October between the narrative (79) and the CSV
    (78); INSP's own stated verification percentages for 13 and 15 October do not reproduce from its
    counts; five of eight days had only five of seven provinces reporting alerts; Ituri's
    community-engagement pillar was transmitted by only 36–43% of its health zones on two days. None
    affects the anchor values, which are corroborated three ways (§2).
15. **Vaccination is not a CFR argument.** An Ervebo frontline campaign was launched at Beni on
    16 October and Ituri's cumulative frontline vaccinations reached 1,260 by 17 October, but every
    in-repo source states that protection against Bundibugyo is unproven and INSP repeats daily that
    the cross-immunity study remains suspended, so φ_t is still the no-effective-vaccine value.
16. **Mobility layers are structural, not observational.** The mirror is unchanged since 2026-07-27
    (IDP matrices stop 2025-12-22). They support the *where* of under-observation but cannot quantify
    a reporting rate. The live Bayesian outbreak-size nowcast record still carries no numerical output,
    so no independent model check was possible.

---

## 10. Self-check performed

* **Range:** `reporting_rate` ∈ (0,1] on both metrics (0.209–0.681); `underreporting_rate` ∈ [0,1)
  (0.319–0.791); `underreporting_factor` ≥ 1 (1.47–4.78). ✔
* **Cross-quantity coherence** — same distribution under monotone transforms, bounds swapped, checked
  on the median and every one of the 18 bounds per metric:
  * **Cases.** 1 − 0.329 = 0.671 ✔; `underreporting_rate` lo90 = 1 − `reporting_rate` hi90 =
    1 − 0.491 = 0.509 ✔; 1 − 0.444 = 0.556, 1 − 0.418 = 0.582, 1 − 0.397 = 0.603, 1 − 0.380 = 0.620,
    1 − 0.368 = 0.632, 1 − 0.357 = 0.643, 1 − 0.346 = 0.654, 1 − 0.337 = 0.663, 1 − 0.321 = 0.679,
    1 − 0.313 = 0.687, 1 − 0.305 = 0.695, 1 − 0.294 = 0.706, 1 − 0.282 = 0.718, 1 − 0.270 = 0.730,
    1 − 0.256 = 0.744, 1 − 0.237 = 0.763, 1 − 0.209 = 0.791 ✔.
    Factors: 1/0.491 = 2.0367→2.04, 1/0.444 = 2.2523→2.25, 1/0.418 = 2.3923→2.39,
    1/0.397 = 2.5189→2.52, 1/0.380 = 2.6316→2.63, 1/0.368 = 2.7174→2.72, 1/0.357 = 2.8011→2.80,
    1/0.346 = 2.8902→2.89, 1/0.337 = 2.9674→2.97, 1/0.329 = 3.0395→3.04, 1/0.321 = 3.1153→3.12,
    1/0.313 = 3.1949→3.19, 1/0.305 = 3.2787→3.28, 1/0.294 = 3.4014→3.40, 1/0.282 = 3.5461→3.55,
    1/0.270 = 3.7037→3.70, 1/0.256 = 3.9063→3.91, 1/0.237 = 4.2194→4.22, 1/0.209 = 4.7847→4.78 ✔.
  * **Deaths.** 1 − 0.458 = 0.542 ✔; 1 − 0.681 = 0.319, 1 − 0.616 = 0.384, 1 − 0.581 = 0.419,
    1 − 0.556 = 0.444, 1 − 0.536 = 0.464, 1 − 0.518 = 0.482, 1 − 0.502 = 0.498, 1 − 0.487 = 0.513,
    1 − 0.472 = 0.528, 1 − 0.444 = 0.556, 1 − 0.430 = 0.570, 1 − 0.416 = 0.584, 1 − 0.403 = 0.597,
    1 − 0.389 = 0.611, 1 − 0.372 = 0.628, 1 − 0.354 = 0.646, 1 − 0.333 = 0.667, 1 − 0.300 = 0.700 ✔.
    Factors: 1/0.681 = 1.4684→1.47, 1/0.616 = 1.6234→1.62, 1/0.581 = 1.7212→1.72,
    1/0.556 = 1.7986→1.80, 1/0.536 = 1.8657→1.87, 1/0.518 = 1.9305→1.93, 1/0.502 = 1.9920→1.99,
    1/0.487 = 2.0534→2.05, 1/0.472 = 2.1186→2.12, 1/0.458 = 2.1834→2.18, 1/0.444 = 2.2523→2.25,
    1/0.430 = 2.3256→2.33, 1/0.416 = 2.4038→2.40, 1/0.403 = 2.4814→2.48, 1/0.389 = 2.5707→2.57,
    1/0.372 = 2.6882→2.69, 1/0.354 = 2.8249→2.82, 1/0.333 = 3.0030→3.00, 1/0.300 = 3.3333→3.33 ✔.
  (All within 3-dp / 2-dp rounding; the upper tail of `reporting_rate` is the lower tail of the other
  two quantities, as required.)
* **Ordering** `lo90 ≤ lo80 ≤ … ≤ lo10 ≤ median ≤ hi10 ≤ … ≤ hi90` verified row by row on all 6 rows. ✔
* **Case/death difference justified from the evidence** (§3, §5, §6): r_D/r_C = 1.392 at the median,
  derived from φ_r/φ_t and cross-checked against the funnel, the swab-coverage data and the
  death-stream share of validated suspects. ✔
* **6 rows** (3 quantities × 2 metrics), `country` = `DRC`, `anchor_date` = 2026-10-18 on every row;
  header exactly
  `forecast_date,anchor_date,country,metric,quantity,lo90,lo80,lo70,lo60,lo50,lo40,lo30,lo20,lo10,median,hi10,hi20,hi30,hi40,hi50,hi60,hi70,hi80,hi90`;
  rates to 3 dp, factors to 2 dp; **no** `horizon` / `days_from_anchor` columns. ✔
* **Every current-outbreak figure traces to a file listed in §1**, and every CSV value traces to the
  construction in §4 and §5. All arithmetic done by hand and shown; **no scripts or code were run**. ✔
