# Present-state underreporting nowcast — 2026 Bundibugyo virus disease outbreak, **DR Congo only**

**forecast_date:** 2026-12-01 (pipeline runtime contract)
**Information cutoff (shared issue time):** 2026-12-01T00:00:00Z
**Output:** `/home/user/Ebola-Forecast-Claude-all-data/forecasts/underreporting/2026-12-01.csv`
**Prior (in-repo, scored and learned from, not copied):**
`reasoning/2026-11-24_underreporting.md` + `forecasts/underreporting/2026-11-24.csv`
(no `prior_forecasts/` mount this run)

This is a **present-state nowcast keyed to `anchor_date`** of the *permanent* undercount — the share of
true BDBV cases (by symptom onset) and true BDBV deaths (by date of death) up to `anchor_date` that is
**never** reported as a confirmed case / confirmed death, *including* reports that arrive after the
anchor. Reports still pending are **not** underreporting here; reporting delay is the separate
late-reporting task. It is **not** a +1..+4 forecast of counts, regime or spillover, and it has **no**
horizon columns. `country` = `DRC`; Uganda, Kenya, Nigeria and other countries are out of scope.

All arithmetic below was done by hand and is shown. No scripts or code were run. Operational
biological, laboratory or clinical-protocol detail in any source was deliberately not read into this
analysis; only population-level surveillance quantities (counts, coverage shares, completeness rates)
are used. Several in-repo records read this round mix safe public-health context with trial-design,
assay, sample-handling or treatment detail (for example the clinical-trial sections of the WHO Member
State briefing deck); from those **only** the high-level surveillance quantity is carried forward
(e.g. "the laboratory network is larger", "N of M laboratories were functional"), and the
protocol-like portions were ignored rather than summarised.

---

## 1. Sources actually read this run (all in-repo)

| File | Used for |
|---|---|
| `data/processed/DRC_numerical_data_daily.csv` | DRC daily cumulative confirmed cases / deaths / recoveries / suspects. Series now runs to **2026-11-29 (12,366 / 6,082)**; recoveries **3,421**, suspects in isolation **1,194**. **Nine new dated rows, 21–29 November, with no gaps.** The 7–8 October case/death cells remain blank. Suspected-case column still frozen at 2026-08-04 (270), suspected-death column at 2026-07-11 (91), suspects-under-investigation at 2026-08-04 (13,393). |
| `data/processed/DRC_numerical_data_daily_metadata.json` | Provenance (INRB-UMIE/BDBV2026-Data mirror of INSP sitreps). GitHub series `latest_date` **2026-11-29** for cases (12,366), deaths (6,082), recoveries (3,421) and suspects in isolation (1,194); `insp_fallback` recorded for 2026-11-29 (SitRep **N°199**, `post_url` `insp.cd/sitrep-n199-mve-bdbv-29-11-2026/`) supplying **no** values, with the three frozen columns listed as missing. **No new `github_parser_conflict` after 2026-11-06** — that remains the last logged conflict (cases 10,878 GitHub vs 10,879 parser; GitHub retained). The defective 7–8 October parser records ("4"/"2") remain. |
| `data/spread-summaries/spread_summary.json` | DRC national record (line 1263) with INSP daily narratives **N°191–N°199 (21–29 November)**, each giving the day's new confirmed cases by province, the community / intra-CTE split of confirmed deaths and the day's samples analysed and positivity; provincial records Ituri (2521), Nord-Kivu (7515), Tshopo (22258); zone records Bunia (5385), Rwampara (4342), Nizi (10685), Beni (13864), Butembo (8313), Oicha (12595), Kyondo (13041), Mambasa (16880), Mandima (20201), Masereka (17872), Kalunguta (24805), Mabalako (26166), Mutwanga (26590), Kabondo (25046). **WHO's weekly external situation report 27 (data as of 15 November) is still the newest WHO weekly in the repo — no report 28 exists here** (searched for "report 28" and for any "data as of 2x November"; nothing). |
| `data/npi-summaries/npi_summary.json` | National alert cascade 21–29 November (line 1133); national contact follow-up 21–29 November (2485); Ituri safe-burial alerts, burials and post-mortem swab counts 21–29 November (3658); North Kivu safe-burial alerts, burials and swabs 21–29 November (17661); North Kivu IPC ring opening (11160); North Kivu IPC supply (8393); point-of-entry traveller volumes (9606); risk communication (12841). |
| `data/context-summaries/context_summary.json` | Contact-follow-up rates and the 26 November contact collapse and recovery (6151, 40098); **confirmed-death community split for 27 November — "32 of the day's 47 confirmed deaths (68.1%) as community deaths … so detection and care continue to come too late"** (28273); burial/swab records 21–29 November including **four bodies neither swabbed nor secured after refusal of the body bag at Kalunguta and Musienene (21 Nov)**, **three unsecured and two neither secured nor swabbed at Mutwanga and Vuhovi (23 Nov)**, **three failures at Musienene, Mutwanga and Kalunguta (27 Nov)** and **one body neither swabbed nor secured (29 Nov)** (33599, 15900, 17363); **Haut-Uélé families withdrawing consent to post-mortem sampling (29 Nov) and refusals of swabbing (31624, 33000)**; **post-mortem ascertainment failing completely at Haut-Uélé's crossings on 29 November and "none of the lifeless bodies" swabbed on 21 November** (7170); **North Kivu patients cared for outside standards-compliant treatment/transit structures: 219 of 597 (21 Nov, 3 confirmed + 216 suspected), 145 of 519 (22 Nov, 3 + 142), 261 of 679 (25 Nov, 3 + 258)** (30923, 45288); **a Beni workshop recommending closure of private facilities that "sequester suspected patients"** (28642); **Bas-Uélé departures from isolation without authorisation and without any laboratory result — 9 of 21 exits (24 Nov), 2 of 4 (25 Nov), 3 of 16 (27 Nov)** (39123); **four patients escaped in Haut-Uélé (22 Nov)** (31956); **laboratory coverage — only 3 of Haut-Uélé's 13 laboratories operational (23.1%) on 21, 22 and 25 November; Ituri's Nizi laboratory lost to insecurity on 24 November and Nizi + Lita on 25 November; all 15 Ituri laboratories functional again on 28 November** (9420, 42146); **sample-stream positivity — post-mortem and control samples testing positive far more often than new samples from the living** (41449); **Bafwasende response suspended after threats and the assassination of a community health relay** (34583); Avakubi and Iga Barriere points of control non-functional throughout (44797, 45775); strikes obstructing post-mortem swabbing at Pk25 Koteli (45519); point-of-entry/alert-table reporting completeness, including **North Kivu absent altogether from the national alert table on 28 November** (35558, 27338); the standing **Mongbwalu / CECA-20 retrospective record review — 45 community deaths (26 + 19) never notified, "indicating substantial under-ascertainment of community deaths"** (4039); the long-running harmonisation/reconciliation record (4812). |
| `data/pharma-summaries/pharma_summary.json` | North Kivu case-management load 21–29 November (2685); Ituri continuity-of-care activities (363). |
| `data/web_research/flexible_summary.json` | **epiforecasts `BVDOutbreakSize` refreshed** (line 1085): stable summary retrieved **1 December 2026**, **data as of 24 November 2026, page last updated 27 November** — cumulative infections to date **22,492–26,813 (30% CrI)**, **17,228–36,013 (90%)**, stated by the page as "roughly 1.4–3.0 times the **12,021** laboratory-confirmed cases in the same data"; CFR 0.49–0.55 (30%), 0.40–0.63 (90%); latest R 0.92–1.05 (30%); **convergence improved — the joint fit now passes with warnings (worst R-hat 1.02, lowest bulk ESS 60 against 100, no divergent transitions), against last week's outright failure, though the isolation (94 divergences), cases (23) and exports fits remain provisional.** **WHO Member State briefing deck of 11 November 2026** (`apps.who.int/gb/MSPI`, `date_accessed` 2026-11-24, `confidence: high`, line 12174) **unchanged and not refreshed**: Imperial College WHO Collaborating Centre with INRB, data as of 8 November — national **10,100 observed cumulative cases, 46% of infections detected (45–48%)**, Rt 1.25; Greater Bunia **55% (52–57%)**; Central Ituri **45% (39–51%)**; Haut-Uélé/Nia-Nia **33% (29–36%)**; Nord-Kivu **45% (43–47%)**. (Two further records sourced to the same deck cover clinical-trial operations and PRSEAH; the trial record is operational clinical/experimental detail and was **excluded** under the safety boundary, the PRSEAH record is not an ascertainment measure.) WHO DON of 20 November (12143): PHEIC continued on 18 November. Standing: **WHO Secretariat IHR EC "3 to 4 times larger"** (data cut 12 August, **unchanged**, with mortality treated as the more reliable growth indicator "given higher relative ascertainment of fatal outcomes"); pooled BDBV CFR **32.8% (25.8–40.2)** (869); EID 2007 reanalysis adjusted CFR **31.4% / 25.1%** with case under-ascertainment ~15% (2.7–31.7%) in that historical outbreak; CFR-measurement heterogeneity caution (1397). |
| `data/web_research/other_findings_summary.json` | **NEW AND DECISIVE FOR THE DEATH SIDE (line 6262, `end_date` 2026-11-29, `confidence: med`): Reuters satellite cemetery analysis of excess deaths.** Reuters via The Business Standard (23 Nov) and Daily Maverick (29 Nov): comparing 2026 with the preceding epidemic-free year at **Bunia's three main cemeteries** and **Mongbwalu's main burial site** — Nyamurongo averaging 2.4 new graves/day before the outbreak, above 9/day in June, 4.5/day in early November; **excess deaths >580 by late June against <200 official Bunia Ebola deaths in July; about 950 by September, roughly double the official tally; >1,000 in early November, over 50% above the official Bunia Ebola toll of 707**. **Mongbwalu: excess at the largest cemetery alone 25% above the official toll of >350 by August, with workers and officials identifying several hundred further graves across seven other cemeteries said to hold Ebola victims; a health-ministry sitrep for Mongbwalu recorded 100 unexplained deaths in the six weeks before the outbreak was declared.** Responses as reported: the health ministry did not comment; **Muyembe (INRB) called the early discrepancy logical given late detection** and said excess-mortality estimates should be confirmed by cause-of-death inquiry; **Yap Boum (Africa CDC) called the findings broadly plausible**, noting excess mortality is often highest early in an outbreak. Caveats as reported: not all excess deaths are necessarily Ebola (some may be indirect), the Bunia estimate is **conservative** because smaller burial sites were excluded, and Reuters could not determine whether the undercount extends to the rest of eastern Congo. Burden-gap record **unchanged** (`end_date` 2026-10-26, line 363: WHO 2–4×, Africa CDC 30–40% detected / 3×, Geographical's unverified 3–4×). Community-death-share record **unchanged** (`end_date` 2026-11-20, line 5643): WHO press conference two-thirds, Africa CDC ">65%", MSF "nearly two-thirds", AP's "about one-third" still flagged. Data-quality record **unchanged** (6106): Contagion Live / US CDC — suspected cases and deaths temporarily excluded pending data standardisation, totals expected to change (single outlet, `confidence: low`). **New (6224, 25 Nov, `confidence: low`):** private clinics in Butembo/Katwa say **they lose their fee when a patient is transferred to a treatment centre** — a provider-side financial disincentive in the referral pathway. |
| `data/web_research/effectiveness_summary.json` | **New (8290, `end_date` 2026-11-29, `direction: not_working`):** the effectiveness read of the Reuters analysis — "surveillance is not only missing contacts but missing deaths outright, so measured incidence and measured case fatality are both floors rather than estimates"; **WHO's Olivier Le Polain quoted saying evidence continues to be found that a proportion of cases and deaths were never detected**, and the wire recalling WHO's July 2–4× statement and that under-detection is likely worse in remote, hard-to-reach areas. **Contact-tracing record updated to 25 November (569): Africa CDC data from 5 November show fewer than 15 per cent of new confirmed cases came from known contact lists and more than 60 per cent of deaths still occurring outside health facilities**; CongoQuotidien (25 Nov), citing a Council of Ministers briefing of 20 November, gives an overall contact follow-up rate of 82.6%. Safe-burial capacity record **unchanged** (673): ~90 per cent of deaths said to receive safe burials, no denominator, no as-of date. Standing adverse records: Mambasa/Nia-Nia closures (8047), Lwemba and Bafwasende shutdowns (7958), Wapinda abandoned (8074), response team pinned down in an Ituri maternity ward (7908), Isiro dry strike (7997), contact tracing unworkable in ADF-affected areas (7728), MSF's six-month verdict (7155). **New:** **Mandima (Ituri) still has no standard treatment centre despite about 710 confirmed cases (8419, 29 Nov)**; Beni isolation capacity questioned (8389); Butembo/Katwa favourable trend and community-based burial teams in eight health areas (8217, 25 Nov). |
| `data/web_research/acceptance_summary.json` | **New (8162, 23 Nov, `confidence: med`): the Reuters field reporting behind the cemetery analysis — many people feared going to health facilities and turned to traditional healers; many patients were buried without ever being tested; in Mongbwalu transient miners often had no local relatives to declare their deaths, with a town registrar saying he did not even know the names of the dead; some burials remain unreported.** **New adverse:** attempted arson of the Ngongolio health centre at Beni minutes after treatment-centre staff visited (7973, 29 Nov); safe-burial team vehicles stoned at Isiro (8028, 28 Nov); Bafwasende residents still questioning whether Ebola exists locally (8107). **Counter-signals:** Beni treatment centre reports most patients now arriving early (8055, 30 Nov, single outlet, no figures); Kisangani support demonstration (8134). Standing: deputy response head on mistrust (7606); Mambasa civil society — residents hide the sick, patients arrive late (7816); IRC survey **85% say mistrust would keep them from seeking care**; the cited **WHO figure that 86% of Ebola deaths in North Kivu occur in communities**. |
| `data/processed/README_bdbv2026_mobility_data.md` | Mobility mirror **unchanged** (manifest `checked_at` **2026-07-27T00:18:32Z**, review date 2026-09-17, "snapshot unchanged since `checked_at`"). Structural, not observational — supports the *where* of under-observation but cannot quantify a reporting rate. |

Applied external benchmarks are labelled where they appear (§3, §4, §5) and treated as uncertain. No
remembered or off-repo numbers are used.

**The material fact about this week's evidence base:** for the first time in this task's history the
repository contains an **independent quantitative measurement of death under-ascertainment for this
outbreak** — Reuters' satellite grave-counting at Bunia and Mongbwalu. Every previous round recorded
that no capture–recapture, serosurvey or independent mortality check existed anywhere in the repo.
That is now partly false on the death side, and it is the largest single change of the round. The
case-side level evidence, by contrast, did **not** move: the WHO Member State deck was not refreshed
and epiforecasts' implied centre is unchanged to four decimal places.

---

## 2. Frame and anchor

**`anchor_date` = 2026-11-29** — the latest date on or before the cutoff on which the DRC series
reports cumulative confirmed cases **or** deaths. Verified directly against the CSV tail:

```
DRC,2026-11-21,11821,5810,3265,,,2208,
DRC,2026-11-22,11886,5832,3282,,,2124,
DRC,2026-11-23,11955,5867,3307,,,1161,
DRC,2026-11-24,12021,5904,3332,,,1092,
DRC,2026-11-25,12089,5943,3349,,,1248,
DRC,2026-11-26,12176,5978,3363,,,1183,
DRC,2026-11-27,12254,6025,3387,,,1160,
DRC,2026-11-28,12318,6056,3406,,,1222,
DRC,2026-11-29,12366,6082,3421,,,1194,
```

**Anchor values:** **12,366 cumulative confirmed cases** and **6,082 confirmed deaths**
(crude case fatality **49.18%**), from INSP situation report **N°199 for the reporting day of
29 November 2026** (48 new confirmed cases — Nord-Kivu 31, Ituri 16, Tshopo 1 — and 26 confirmed
deaths = 14 community deaths + 12 deaths in treatment centres; 48 of 419 samples analysed positive,
11.4%). The series is two days behind the forecast date; nothing for 30 November is in it.

**Series-quality reconciliation — the narrative and the CSV, day by day.**

| Date | Sitrep | New confirmed cases | Community deaths | Intra-CTE deaths | Deaths of day | Samples | Positivity | CSV cumulative |
|---|---|---|---|---|---|---|---|---|
| 21 Nov | N°191 | 59 | 23 | 12 | 35 | 752 | 7.8% | 11,821 / 5,810 |
| 22 Nov | N°192 | 65 | 18 | 4 | 22 | 310 | 17.1% | 11,886 / 5,832 |
| 23 Nov | N°193 | 69 | 22 | 13 | 35 | 505 | 13.6% | 11,955 / 5,867 |
| 24 Nov | N°194 | 66 | 18 | 19 | 37 | 514 | 12.4% | 12,021 / 5,904 |
| 25 Nov | N°195 | 68 | 25 | 14 | 39 | 369 | 13.5% | 12,089 / 5,943 |
| 26 Nov | N°196 | 87 | 25 | 10 | 35 | 750 | 10.9% | 12,176 / 5,978 |
| 27 Nov | N°197 | 78 | 32 | 15 | 47 | 566 | 12.1% | 12,254 / 6,025 |
| 28 Nov | N°198 | 64 | 21 | 10 | 31 | 546 | 11.7% | 12,318 / 6,056 |
| 29 Nov | N°199 | 48 | 14 | 12 | 26 | 419 | 11.4% | **12,366 / 6,082** |

Summation checks, all by hand:
* **Cases — exact, with no imputation.** 59 + 65 + 69 + 66 + 68 + 87 + 78 + 64 + 48 = **604**
  (59+65 = 124; +69 = 193; +66 = 259; +68 = 327; +87 = 414; +78 = 492; +64 = 556; +48 = 604);
  11,762 + 604 = **12,366**, the CSV anchor to the unit ✓.
* **Deaths — exact, with no gap this week.** 35 + 22 + 35 + 37 + 39 + 35 + 47 + 31 + 26 = **307**
  (35+22 = 57; +35 = 92; +37 = 129; +39 = 168; +35 = 203; +47 = 250; +31 = 281; +26 = 307);
  5,775 + 307 = **6,082** ✓. Last week carried a located 2-death sitrep-arithmetic gap on 16 November;
  **this week reconciles exactly on both streams**, the first such week in this task's record.
* **Community / intra-CTE decomposition is complete for all nine days.** Community
  23 + 18 + 22 + 18 + 25 + 25 + 32 + 21 + 14 = **198** (23+18 = 41; +22 = 63; +18 = 81; +25 = 106;
  +25 = 131; +32 = 163; +21 = 184; +14 = 198). Intra-CTE 12 + 4 + 13 + 19 + 14 + 10 + 15 + 10 + 12 =
  **109** (12+4 = 16; +13 = 29; +19 = 48; +14 = 62; +10 = 72; +15 = 87; +10 = 97; +12 = 109).
  198 + 109 = **307** ✓. Third consecutive week at 100% decomposability.
* **Laboratory stream.** On all nine days the national daily positives (59, 65, 69, 66, 68, 87, 78,
  64, 48) reproduce the narrative's daily new-case counts exactly. The case series remains, in
  substance, the laboratory-positive series.
* **No new same-date conflict.** The metadata's last `github_parser_conflict` is 6 November.

**Where in-repo sources disagree (rule: WHO / national institute over aggregators).**
* **Counts.** INSP reaches the anchor. **WHO external situation report 27 (data as of 15 November)**
  gave cumulative 11,432 / 5,593, *identical* to the CSV for that date, and remains the newest WHO
  weekly in the repo. **The independent-verification gap has therefore widened from 5 days to
  14 days.** Noted as mildly adverse for model risk; it is not evidence about ascertainment.
* **Level benchmark, case side — the authority ordering is unchanged but is now 21 days stale.** The
  **WHO Member State briefing deck of 11 November** (Imperial/INRB, data to 8 November,
  `confidence: high`) gives **46% of infections detected (45–48%)**; 8 Nov → 29 Nov = **21 days**. It
  was **not refreshed** this round. The **WHO Secretariat's August "3 to 4 times larger"** is now
  **109 days** behind the anchor (12 Aug → 29 Nov = 19 + 30 + 31 + 29 = 109) and has not been
  withdrawn — indeed the Reuters wire of 23 November recalls it, and **WHO's own Olivier Le Polain is
  quoted in the same piece saying evidence continues to be found that a proportion of cases and deaths
  were never detected**, without endorsing 46%. The refreshed **epiforecasts** nowcast (data to
  24 November, five days before the anchor) implies a centre of ≈**0.491** for infections (§4).
* **A real disagreement between the deck and the series, unchanged.** The deck reports **10,100
  observed cumulative cases** as of 8 November against the series' **10,990** for the same date — a
  shortfall of **890 (8.10%)**: 10,990 − 10,100 = 890; 10,990 × 0.0810 = 890.2 ✓. Read against the
  series' own numerator, the deck's infection estimate (10,100 / 0.46 = **21,957**) would imply
  10,990 / 21,957 = **50.05%**, i.e. *more* optimistic than 46%. I use 0.46 at face value, which is
  the conservative choice.
* **Expected true CFR.** Benchmarks still conflict: pooled **32.8% (25.8–40.2)**; EID adjusted
  **31.4% / 25.1%**; Uganda 2007-08 **25–36%**; DRC 2012 **34–58%**; the funnel-plot preprint's
  observed provincial range **33.3–58.5%**; the in-repo zone observations now span
  **Kabondo 18.75%** to **Beni 64.21%**; and the epiforecasts posterior CFR **0.49–0.55 (30% CrI),
  0.40–0.63 (90%)**. None is WHO/MoH, so none takes authority precedence; triangulated in §3.
* **Community-death share — now the most stable input in the model.** INSP's own *confirmed*-death
  split gives **64.50%** over the nine anchor days and **64.53%** over the last fifteen days; INSP's
  own narrative for 27 November states **68.1%** for that day; WHO's press conference says
  **two-thirds**; Africa CDC's 5 November data (via Reuters) say **more than 60%**; Africa CDC
  elsewhere ">65%"; MSF "nearly two-thirds". Only AP's "about one-third" (15 Nov) remains an outlier
  and the repo's own record says "the higher figure is now the one repeated". The IRC-cited **WHO
  figure of 86%** for *all* North Kivu Ebola deaths remains the latent-share check, as does WHO's July
  finding that **92.3%** of 430 investigated confirmed deaths occurred in the community or before
  admission.
* **Contact-tracing coverage** remains unreconciled, never averaged: (a) share of *expected* contacts
  ever identified — 23% (Africa CDC, 6 Oct), ~7% (WHO 420,000-expectation, 25 Sep), 16% (AP, 21 Aug),
  none refreshed; (b) share of *listed* contacts seen (INSP **78.87%** over the anchor nine days;
  CongoQuotidien/Council of Ministers 82.6% for 20 Nov); (c) *depth* of listing (**3.128** contacts
  per cumulative case this week, against WHO's own note of **13** and an operational target of 40–60);
  (d) share of cases arising **outside** monitored contacts — **Africa CDC data of 5 November: fewer
  than 15% of new confirmed cases came from known contact lists**, i.e. **>85% outside**, which is
  *more* adverse than the standing "80%+".
* **Cascade-denominator completeness improved but is still partial.** Provinces transmitting alert
  data were **7, 7, 7, 7, 7, 7, 7, 6, 7** of eight (against 6–7 last week); **North Kivu is absent
  altogether from the national alert table of 28 November**, the day it notified 26 of the 64
  confirmed cases. Sud-Ubangi's contact indicators are repeatedly carried as "not available". All
  national cascade denominators below are therefore **floors**.
* **Headline-indicator defects persist.** Suspected-case counter frozen at **270 since 4 August**,
  suspected-death counter at **91 since 11 July**, suspects-under-investigation at **13,393 since
  4 August**; 7–8 October cells still blank; Contagion Live / US CDC (22 Nov) states the suspected
  streams are temporarily excluded pending data standardisation (single outlet, `confidence: low`).

---

## 3. Shared CFR structure (input to both metrics)

**Observed at the anchor (2026-11-29).**

1. **Crude CFR:** 6,082 / 12,366. 12,366 × 0.49183 = 6,081.97 ⇒ **49.18%** (49.10% at the previous
   anchor). INSP's own narrative gives 49.2% ✓.
2. **Resolved-outcome CFR:** deaths 6,082, recoveries 3,421 ⇒ resolved **9,503**.
   9,503 × 0.64000 = 6,081.9 ⇒ **64.00%** (64.06% a week ago). Resolution completeness
   9,503 / 12,366 = **76.85%** (12,366 × 0.76854 = 9,503.0), up from 76.65%; cases with no recorded
   outcome 12,366 − 9,503 = **2,863 (23.15%)**.
3. **Increments since the previous anchor (9-day step, 20 Nov → 29 Nov):** cases 11,762 → 12,366 =
   **+604** (604/9 = **67.11/day**, against 64.33/day, **+4.3%**); deaths 5,775 → 6,082 = **+307**
   (307/9 = **34.11/day** against 34.50/day, **−1.1%**); deaths added per case added
   307 / 604 = **50.83%** (604 × 0.50828 = 307.0), against 53.63% a week ago. **Cases accelerated
   while deaths did not**, which pushes the level ratio down slightly and is, on its face, mildly
   favourable for case ascertainment (more non-fatal cases entering the count per death).
4. **Provincial and zone CFRs at the anchor (INSP tables, 29 November):** Ituri
   **8,265 / 3,904 = 47.23%** (8,265 × 0.47235 = 3,904.0, INSP gives 47.2% ✓); Nord-Kivu
   **3,371 / 1,891 = 56.10%** (3,371 × 0.56096 = 1,891.0, INSP gives 56.1% ✓), up from 55.91%;
   Tshopo **119 / 35 = 29.41%**; best-ascertained large zones **Bunia 2,210 / 810 = 36.65%**
   (2,210 × 0.36652 = 810.0, INSP 36.7% ✓), **Rwampara 1,274 / 486 = 38.15%**
   (1,274 × 0.38148 = 486.0, INSP 38.1% ✓), **Nizi 910 / 346 = 38.02%** (910 × 0.38022 = 346.0,
   INSP 38.0% ✓); at the other end **Beni 1,112 / 714 = 64.21%**, **Butembo 369 / 227 = 61.52%**,
   **Mambasa 186 / 104 = 55.91%**; small/low zones **Masereka 68 / 22 = 32.35%**,
   **Mabalako 168 / 58 = 34.52%**, **Mutwanga 165 / 60 = 36.36%**, **Kabondo 32 / 6 = 18.75%**.
   Ituri + Nord-Kivu = 11,636 of 12,366 = **94.10%** of the caseload; Ituri alone **66.84%**
   (8,265 / 12,366; 12,366 × 0.66835 = 8,264.8), down from 68.25% — Nord-Kivu is now **27.26%**
   and supplied 64.6% of the day's new cases on 29 November.

**Censoring-adjusted CFR among *reported* cases (φ_r).** Deaths resolve faster than recoveries, so
49.18% is biased low and 64.00% biased high. Dividing the anchor death count by the case count at
several lags (all case values from the CSV):

* 6-day lag: cases(23 Nov) = 11,955 ⇒ 11,955 × 0.50874 = 6,082.0 ⇒ **0.5087**
* 7-day lag: cases(22 Nov) = 11,886 ⇒ 11,886 × 0.51170 = 6,082.1 ⇒ **0.5117**
* 8-day lag: cases(21 Nov) = 11,821 ⇒ 11,821 × 0.51451 = 6,081.9 ⇒ **0.5145**
* 9-day lag: cases(20 Nov) = 11,762 ⇒ 11,762 × 0.51709 = 6,082.0 ⇒ **0.5171**
* **10-day lag: cases(19 Nov) = 11,723 ⇒ 11,723 × 0.51881 = 6,082.0 ⇒ 0.5188**
* **11-day lag: cases(18 Nov) = 11,680 ⇒ 11,680 × 0.52072 = 6,082.0 ⇒ 0.5207**
* 13-day lag: cases(16 Nov) = 11,504 ⇒ 11,504 × 0.52869 = 6,082.1 ⇒ **0.5287**
* 14-day lag: cases(15 Nov) = 11,432 ⇒ 11,432 × 0.53202 = 6,082.1 ⇒ **0.5320**

→ **φ_r ≈ 0.520 central** (midpoint of the 10- and 11-day lags, (0.5188 + 0.5207)/2 = 0.51975),
**defensible range [0.509, 0.532]** — down one thousandth from last week's 0.521, because cases
accelerated while deaths did not. **This is the allowance for deaths among recent cases that have not
yet occurred or been reported** — it is what keeps reporting delay from being read as underreporting.

**Expected/true CFR (φ_t) — labelled external benchmarks, all in-repo, all uncertain:** adjusted
**31.4% / 25.1%** (EID 2007 reanalysis); pooled **32.8% (25.8–40.2)**; historical bands **25–36%**
(Uganda 2007-08) and **34–58%** (DRC 2012); the funnel-plot preprint's observed provincial range
**33.3% – 58.5%**; the best-ascertained in-repo subgroup, frontline health personnel, **unchanged** at
Africa CDC's **63 / 397 = 15.87%** (data of 25 October); and the **epiforecasts posterior CFR of
0.49–0.55 (30% CrI), 0.40–0.63 (90%)**.

Un-censoring the best-ascertained zone CFRs with the same factor that applies to the national series,
0.49183 / 0.520 = **0.945827** (call it 0.9458), gives **eventual** zone CFRs of

* Bunia 36.652 / 94.58 = **38.75%** (0.38752 × 0.9458 = 0.366516 ✓)
* Rwampara 38.148 / 94.58 = **40.34%** (0.40334 × 0.9458 = 0.381479 ✓)
* Nizi 38.022 / 94.58 = **40.20%** (0.40201 × 0.9458 = 0.380221 ✓)

Mean **(38.75 + 40.34 + 40.20)/3 = 119.29/3 = 39.76%**, against 39.22% last week — up 0.54 points,
because all three zones' crude CFRs rose (Bunia 36.06 → 36.65, Rwampara 37.62 → 38.15, Nizi
37.21 → 38.02). These three zones are where ascertainment is best, so they remain a **floor** on φ_t
for a national mix that also contains Nord-Kivu at 56.10% crude, Beni at 64.21% and Butembo at 61.52%.
The health-worker cohort sits at 15.9%, so φ_t is not at the top of its band either.

**φ_t raised from 0.396 to 0.400; range held at 0.29–0.55.** The centre moves up because the
best-ascertained-zone floor rose 39.22% → **39.76%** and Nord-Kivu's crude CFR rose 55.91% → **56.10%**
while the national caseload shifted towards Nord-Kivu (share 25.98% → 27.26%). The upper bound stays
at 0.55 to accommodate the epiforecasts posterior. **Caveat, unchanged:** the model's CFR posterior
brackets the observed censoring-adjusted CFR of the reported series (0.520), i.e. the model
essentially *reproduces* the observed CFR rather than inferring a differentially missed mild tail. It
is therefore used only to set the upper bound, not to move the centre.

**Ratio of death- to case-reporting rates, r_D / r_C = φ_r / φ_t** (the censoring factor cancels,
because it applies to the reported and the true series alike):

| Reference for φ_t | Arithmetic | r_D / r_C |
|---|---|---|
| epiforecasts posterior CFR 30% upper 0.55 | 0.520 / 0.55 | **0.945** |
| epiforecasts posterior CFR 30% lower 0.49 | 0.520 / 0.49 | **1.061** |
| Historical upper (DRC 2012 band) 0.50 | 0.520 / 0.50 | **1.040** |
| Meta-analysis CI upper 0.402 | 0.520 / 0.402 | **1.294** |
| **Chosen φ_t 0.400** | 0.520 / 0.400 | **1.300** |
| Best-ascertained large zone (Bunia), crude-to-crude | 0.49183 / 0.36652 | **1.342** |
| Meta-analysis pooled point 0.328 | 0.520 / 0.328 | **1.585** |
| EID adjusted, pre-intervention 0.314 | 0.520 / 0.314 | **1.656** |
| Frontline-worker cohort (Africa CDC 25 Oct), crude-to-crude | 0.49183 / 0.15869 | **3.10** |

→ **r_D / r_C ≈ 1.300 central, 0.94–1.66 range** (1.316 last week; down because φ_t rose). Direction:
**deaths remain better ascertained than cases**, corroborated institutionally by the WHO Secretariat's
IHR EC assessment, which uses mortality rather than cases as its growth indicator "given higher
relative ascertainment of fatal outcomes". The ratio is deliberately kept *below* the zone- and
cohort-derived values because health workers and Bunia residents get earlier and better care.

---

## 4. DRC — cases

**Level anchors (labelled external benchmarks, all in-repo).**

1. **WHO Member State briefing deck, 11 November 2026** (Imperial College WHO Collaborating Centre
   with INRB, data as of **8 November 2026**, `confidence: high`): **46% of infections detected
   (45–48%)** nationally ⇒ reporting_rate **0.450–0.480, point 0.46**. Sub-nationally: Greater Bunia
   **0.55 (0.52–0.57)**, Central Ituri **0.45 (0.39–0.51)**, Nord-Kivu **0.45 (0.43–0.47)**,
   Haut-Uélé/Nia-Nia **0.33 (0.29–0.36)**. **21 days** before the anchor; **not refreshed**.
2. **WHO Secretariat, second IHR EC meeting report**, `confidence: high`: "the true size of the
   epidemic is **3 to 4 times larger** than reflected by surveillance data" ⇒ reporting_rate
   **0.250–0.333**. Data cut 12 August, **109 days** before the anchor. **Not refreshed, and recalled
   approvingly by Reuters on 23 November alongside a WHO official's statement that cases and deaths
   continue to be found never to have been detected.**
3. **Africa CDC via AP/ABC News, 2 September**, `confidence: med`: "**three times**" ⇒ **0.333**.
4. **Africa CDC (Yap Boum) via AP, 21 August**, `confidence: med`: "only **30 to 40 percent** of cases
   have been detected" ⇒ **0.300–0.400**.
5. **Geographical, 26 October**, anonymous clinician, publisher-flagged unverified ⇒ **0.250–0.333**,
   very low weight.
6. **epiforecasts `BVDOutbreakSize`, REFRESHED**, stable summary retrieved 1 December, data as of
   **24 November 2026**: cumulative **infections** of **22,492–26,813 (30% CrI)** and
   **17,228–36,013 (90%)** against **12,021** laboratory-confirmed cases in the same data (the series'
   value for 24 November ✓). Inverting, by hand:
   * 12,021 / 22,492 = **0.5345** (22,492 × 0.5345 = 12,021.0 ✓)
   * 12,021 / 26,813 = **0.4483** (26,813 × 0.4483 = 12,019.3; × 0.44834 = 12,020.4 ✓)
   * 12,021 / 17,228 = **0.6978** (17,228 × 0.6978 = 12,021.7 ✓)
   * 12,021 / 36,013 = **0.3338** (36,013 × 0.3338 = 12,021.1 ✓)
   ⇒ implied reporting rate **0.448–0.534 (30% CrI)**, **0.334–0.698 (90%)**; centre of the 30%
   interval (0.4483 + 0.5345)/2 = **0.4914**. Multipliers **1.87–2.23 (30%)**, **1.43–3.00 (90%)** —
   the page itself says "roughly 1.4–3.0 times".
   **Stability check:** last release (18 November data) gave a 60%-CrI centre of **0.4915**. This
   release's 30%-CrI centre is **0.4914**. Both are centres about the posterior median, so they are
   like-for-like to the extent that matters here, and the model **has not moved at all** for three
   consecutive releases (0.490, 0.4915, 0.4914).
   **Caveat improved, not removed:** the page now reports the joint fit **passing with warnings**
   (worst R-hat 1.02 against 1.05, lowest bulk ESS 60 against 100, no divergent transitions), against
   last week's outright failure; but the isolation fit (94 divergences), the cases fit (23) and the
   exports fit (lowest ESS 27 bulk, 19 tail) keep the estimates provisional by the authors' own
   statement.

(1) and (6) intersect on roughly **0.46–0.49**; (2), (3), (4) and (5) intersect on **0.300–0.333**.
The level evidence remains split into a **stale pessimistic cluster** and a **fresher optimistic
cluster**, and this week the pessimistic cluster gained a qualitative WHO restatement
(Le Polain, 23 Nov) while the optimistic cluster's institutional member went 21 days without refresh.

**Weighting decision, stated explicitly (changed from last week).**
* **WHO Member State deck (0.46): weight 0.30 → 0.28.** It is still WHO-published, `confidence: high`,
  interval-bearing, and its sub-national ascertainment ordering (Bunia 55% > Nord-Kivu/Central Ituri
  45% > Haut-Uélé 33%) still matches the CFR ordering in the INSP tables (Bunia 36.7% crude CFR, the
  lowest of any large zone; Nord-Kivu 56.1%; Haut-Uélé thinly covered). Against it: it is now **21 days
  stale and was not refreshed**, its "observed cases" object differs from the series by 8.1%, it
  estimates *infections* rather than case-definition cases, it is one briefing slide with no published
  method, and a WHO official speaking publicly on 23 November restated continuing non-detection
  without reaffirming 46%. I shave the weight by 0.02 rather than more, because nothing contradicts
  the number itself.
* **epiforecasts (0.4914): weight 0.15 → 0.17.** Three stable releases, five days behind the anchor,
  consistent with the deck, and **its convergence diagnostics moved from "fails" to "passes with
  warnings"** — the specific reason I declined to raise its weight last week has been addressed. It
  remains fitted to the same aggregate streams whose suspected-case input has been frozen since
  4 August, its README states the code was LLM-drafted under human review, its denominator is
  infections, and three sub-fits still exceed divergence thresholds, so the raise is small.
* **Stale institutional consensus (0.333): weight 0.55, unchanged.** Still the majority weight,
  because it is the only reading with field corroboration — and that corroboration got **worse** this
  week: Africa CDC's 5 November data put **fewer than 15% of new confirmed cases as coming from known
  contact lists**, against ">80% outside" previously.

**Signals pointing UP (better ascertainment), measured over the nine anchor days.**

| Signal | Arithmetic at the anchor window | Direction, magnitude |
|---|---|---|
| **Record completeness at its best of the outbreak** | All nine days present in the series; cases **and** deaths reconcile to the unit against the narrative (604 and 307) with **no residual gap** — the first such week; all 307 deaths decomposed into community / intra-CTE; the national laboratory record covers **9 of 9** days | **Up, moderate** |
| **Cascade denominators broader** | Provinces transmitting alert data **7 of 8 on eight of nine days** (6–7 of 8 last week); alerts verified **35,478 of 35,478 = 100%** on all nine days; all validated suspects investigated on all nine days. Alerts 2,931+3,580+4,739+3,629+4,844+5,004+4,879+2,380+3,492 = **35,478** (2,931+3,580 = 6,511; +4,739 = 11,250; +3,629 = 14,879; +4,844 = 19,723; +5,004 = 24,727; +4,879 = 29,606; +2,380 = 31,986; +3,492 = 35,478) | Up, moderate |
| **Contact listing depth recovered, reversing last week's fall** | Mean contacts under follow-up (36,324+32,645+31,924+35,105+46,424+35,472+37,674+45,944+38,832)/9 = 340,344/9 = **37,816.0**; against cumulative cases at mid-window (25 Nov) 12,089 ⇒ **3.128 per case** (12,089 × 3.128 = 37,814.4); last week 2.902, so **+7.8%** | **Up, moderate** — but still far below WHO's own note of 13 per case and the 40–60 operational target |
| **Cases accelerated relative to deaths** | Cases/day 64.33 → **67.11 (+4.3%)** while deaths/day 34.50 → **34.11 (−1.1%)**; deaths added per case added **53.63% → 50.83%** | Up, small — more non-fatal cases are entering the count per death |
| **Epicentre laboratory capacity restored** | All **15 of 15** Ituri laboratories functional on 28 November, after Nizi was lost to insecurity on 24 November and Nizi + Lita on 25 November | Up, small (capacity, not coverage) |
| **Model diagnostics improved** | epiforecasts joint fit moved from failing its convergence checks to **passing with warnings** (R-hat 1.12 → 1.02; bulk ESS 17 → 60; divergences 1 → 0) at an unchanged implied centre (0.4915 → 0.4914) | Up, small (reduces model risk, not the level) |
| **Localised acceptance counter-signals** | Beni treatment centre reports most patients now arriving early (30 Nov); Butembo trains community-based burial teams in eight health areas; Kisangani support demonstration; Tshopo breaks 7 of 7 notified resistances (27 Nov) | Up, small — characterisations, no figures |

**Signals pointing DOWN (worse ascertainment).**

| Signal | Arithmetic / value at or near the anchor | Direction, magnitude |
|---|---|---|
| **Testing volume fell sharply while positivity rose** | Samples 752+310+505+514+369+750+566+546+419 = **4,731** over nine days (752+310 = 1,062; +505 = 1,567; +514 = 2,081; +369 = 2,450; +750 = 3,200; +566 = 3,766; +546 = 4,312; +419 = 4,731) ⇒ **525.67/day** against 602.0 (**−12.7%**); positives **604**; positivity **604 / 4,731 = 12.77%** (4,731 × 0.12767 = 604.0) against **10.69%**; samples per confirmed case 4,731 / 604 = **7.83** against 9.36 (**−16.3%**) | **Down, strong** — the single largest adverse quantitative movement of the round. A rising yield on a shrinking sample volume in a non-shrinking epidemic means testing, not transmission, is the binding constraint |
| **The case-origin measure deteriorated and is now the most adverse ever recorded here** | **Africa CDC data of 5 November (via Reuters, 23 Nov): fewer than 15% of new confirmed cases came from known contact lists** ⇒ **>85% arise outside**, against the standing ">80%" and the ≥95%-from-known-contacts benchmark | **Down, strong** |
| **Alert volume and triage yield both fell** | Alerts **35,478 / 9 = 3,942.0 per day** against 4,151.5 (**−5.0%**); validated **3,942 of 35,478 = 11.11%** (35,478 × 0.1111 = 3,941.6) against **11.88%**. Validated: 360+433+562+446+489+518+529+263+342 = **3,942** (360+433 = 793; +562 = 1,355; +446 = 1,801; +489 = 2,290; +518 = 2,808; +529 = 3,337; +263 = 3,600; +342 = 3,942) | Down, moderate |
| **Transfer of validated suspects fell again** | Transferred 163+196+242+224+278+261+249+115+179 = **1,907 of 3,942 = 48.38%** (3,942 × 0.4838 = 1,907.1), against **51.23%** (163+196 = 359; +242 = 601; +224 = 825; +278 = 1,103; +261 = 1,364; +249 = 1,613; +115 = 1,728; +179 = 1,907) | Down, moderate — validated suspects increasingly are not reaching a structure where they would be tested |
| **Follow-up of listed contacts fell 3.6 points** | Seen/under-follow-up 29,200/36,324 (21 Nov, 80.4%), 24,696/32,645 (22, 75.7%), 24,760/31,924 (23, 77.6%), 29,867/35,105 (24, 85.1%), 38,131/46,424 (25, 82.1%), 28,109/35,472 (26, 79.2%), 29,250/37,674 (27, 77.6%), 34,199/45,944 (28, 74.4%), 30,216/38,832 (29, 77.8%). Window total **268,428 / 340,344 = 78.87%** (340,344 × 0.7887 = 268,429), against **82.46%**; **North Kivu as low as 67.8%** on 25 November and below 74% on five of nine days | **Down, moderate** |
| **A whole province dropped out of the alert cascade for a day** | **North Kivu is absent altogether from the national alert table of 28 November**, carrying blank or zero values, on a day when it notified 26 of the 64 confirmed cases; Sud-Ubangi's contact indicators are "not available" on most days; South Kivu's point-of-entry completeness is **56% (5 of 9)** | Down, moderate |
| **Laboratory coverage outside the epicentre is thin and intermittent** | **Only 3 of Haut-Uélé's 13 laboratories operational (23.1%)** on 21, 22 and 25 November; Nord-Ubangi carrying samples unanalysed in health zones (21 at Yakoma and Wapinda on 26 Nov); Bas-Uélé's laboratory line internally inconsistent; results delayed by the withdrawal of a dedicated vehicle | Down, moderate |
| **Patients leaving isolation before their status is known** | **Bas-Uélé: 9 of 21 exits (24 Nov), 2 of 4 (25 Nov) and 3 of 16 (27 Nov) were departures without authorisation and without any laboratory result**; **four patients escaped in Haut-Uélé (22 Nov)**; Ituri recorded 5 of 53 (25 Nov) and 3 of 92 (27 Nov) discharges against medical advice. These are suspects who may never be confirmed | **Down, moderate** |
| **Structural detection outages persist and extend** | **Mandima (Ituri) still has no standard treatment centre despite about 710 confirmed cases (29 Nov)**; **Bafwasende response remains suspended after threats and the assassination of a community health relay (22 Nov)**; Avakubi (Nia-Nia) and Iga Barriere points of control non-functional on every day of the window; Mambasa-Centre's 7-of-17 closures, Lwemba's total shutdown and Wapinda's absence of any isolation or treatment capacity all stand unreversed | **Down, strong** |
| **Provider-side disincentive in the referral pathway** | Private clinics in Butembo/Katwa say **they lose their fee when a patient is transferred to a treatment centre** (25 Nov); a Beni workshop recommends **closing private facilities that "sequester" suspected patients** (28 Nov) | Down, small-to-moderate (single outlet / one workshop, but a named mechanism) |
| **Care-seeking barriers restated, with a new independent account** | **Reuters field reporting (23 Nov): many people feared going to health facilities and turned to traditional healers; many patients were buried without ever being tested; in Mongbwalu transient miners often had no local relatives to declare their deaths**; Ituri travellers still refuse screening over rumours that the water carries the virus and over stigma (27, 29 Nov); standing IRC survey — **85% say mistrust would keep them from seeking care** | **Down, moderate-to-strong** |
| **Insecurity worsened** | **More than 100 killed in late-November attacks across Ituri and North Kivu, with response teams evacuated**; attempted arson of a Beni health centre minutes after treatment-centre staff visited (29 Nov); army clashes in Djugu from 22 November; a response vehicle stoned in Haut-Uélé (29 Nov) | Down, moderate |
| **Independent weekly verification lapsed** | No WHO external situation report after **number 27 (data as of 15 November)**; the gap to the anchor widened **5 days → 14 days** | Down, small (model risk, not ascertainment) |
| **Analysis-base defects persist** | Suspected-case counter frozen at **270 since 4 August**, suspected-death counter at **91 since 11 July**; 7–8 October cells blank; Contagion Live/US CDC: suspected streams excluded pending standardisation, totals expected to change | Down (documentation / comparability) |

**Signals the permitted evidence does not let me assess.** No serosurvey of the affected population
exists anywhere in the repo for this outbreak, so "true cases" means *true symptomatic infections
meeting the case definition*, not true infections. No capture–recapture or line-list-completeness
study for the 2026 outbreak exists in the repo. The Reuters excess-mortality work is a **death**
measurement; it does not give a case-ascertainment figure. No in-repo source quantifies the population
or caseload denied detection by the Mambasa / Lwemba / Bafwasende / Wapinda / Mandima gaps, by the
Avakubi and Iga Barriere closures, or by the Haut-Uélé and Nord-Ubangi laboratory constraints. No
share-of-expected-contacts figure was refreshed. The WHO deck gives no death-ascertainment figure, so
it constrains only the case side.

**Chosen distribution — DRC cases `reporting_rate`:** median **0.393**, 50% CI **[0.331, 0.453]**,
90% CI **[0.258, 0.555]** → factor median **2.54×**, 90% **1.80×–3.88×**.

*Construction, by hand.*

* **Base — three-way weighted blend.**
  0.28 × 0.46 + 0.17 × 0.4914 + 0.55 × 0.333
  = 0.128800 + 0.083538 + 0.183150 = **0.395488**.
  (0.28 × 0.46 = 0.1288; 0.17 × 0.4914 = 0.0835380; 0.55 × 0.333 = 0.18315; sum 0.395488.)
  Last week's base was 0.30 × 0.46 + 0.15 × 0.4915 + 0.55 × 0.333 = **0.394875**. The net movement is
  **+0.0006** — i.e. **the level evidence did not move**; the small reweighting between the deck and
  the model almost exactly cancels.
* **Detection-side term, cumulative.** Running total was **+0.004** (−0.009, +0.008, +0.005, 0.000 in
  the preceding rounds). This week the favourable side is record completeness (nine of nine days,
  both streams reconciling exactly), broader cascade denominators, 100% verification and
  investigation, listing depth **+7.8%**, cases accelerating relative to deaths, and restored Ituri
  laboratory capacity; the adverse side is testing volume **−12.7%** with positivity **10.69% →
  12.77%** and samples per case **9.36 → 7.83 (−16.3%)**, alerts **−5.0%**, validation **11.88% →
  11.11%**, transfer **51.23% → 48.38%**, contact follow-up **82.46% → 78.87%**, a case-origin measure
  that worsened to **<15% from known contact lists**, a province missing from the national alert table
  for a day, patients leaving isolation untested in two provinces, Mandima without a treatment centre
  at ~710 cases, and a new wave of lethal insecurity. **I score this week at −0.006** and carry the
  cumulative term to **−0.002**. The judgement is that the testing-volume fall and the case-origin
  deterioration are first-order for ascertainment, while the completeness and listing-depth gains are
  about the *recording* of what is already found.
* **Result.** 0.395488 − 0.002 = **0.393488 ⇒ 0.393** (factor 1/0.393 = 2.5445 ⇒ **2.54×**).

The median therefore moves **down by 0.006**, of which **+0.0006** is the base and **−0.0062** is this
week's field indicators (the cumulative detection term moving +0.004 → −0.002). A reader who rejected
the WHO deck entirely and put its weight on the stale consensus would sit at
0.83 × 0.333 + 0.17 × 0.4914 − 0.002 = 0.276390 + 0.083538 − 0.002 = **0.3579** (2.79×); one who
adopted the deck at face value would sit at 0.46 − 0.002 = **0.458** (2.18×). Those two readings sit
at about the **lo25** and **hi55** of the distribution below, which is the intended correspondence.

*Intervals.* The 50% interval **[0.331, 0.453]** runs from just below the 3× consensus point (0.333,
which lands at about the 26th percentile) to just above the deck's point (0.46, at about the 73rd).
The **90% interval is [0.258, 0.555]**, absolute width **0.297** against 0.304 last week and relative
width **0.297/0.393 = 0.756** against 0.762 — marginally narrower, on (i) epiforecasts moving from
failing to passing its convergence checks at an unchanged centre, (ii) a third consecutive stable
model release, and (iii) a complete nine-of-nine anchor-window record with both streams reconciling
exactly. It is not narrowed further because the deck is now 21 days stale and unrefreshed, because its
stated 45–48% band is a model credible interval that excludes structural uncertainty (infections vs
case-definition cases, an "observed" denominator 8.1% below the series), because the August WHO
triangulation has not been withdrawn and was recalled on 23 November, and because the field indicators
moved adversely. The lower tail reaches **0.258 (3.88×)**, which keeps the WHO 3× reading comfortably
inside and the 4× reading (0.250) just outside the 5th percentile — deliberate, because a fresher WHO
product contradicts it. The upper tail reaches **0.555 (1.80×)**, accommodating the epiforecasts 30%
upper (0.534) and the deck's upper (0.48) comfortably; it stops short of the model's own 90% upper
(0.698) because that figure is for infections and no field measure supports it.

*Distribution shape, so the ladder is reproducible.* A two-sided lognormal about the median 0.393 with
left scale σ_L = ln(0.393/0.258)/1.6449 = 0.420850/1.6449 = **0.25585** and right scale
σ_R = ln(0.555/0.393)/1.6449 = 0.345158/1.6449 = **0.20984**, evaluated at the standard normal
quantiles z = 0.1257, 0.2533, 0.3853, 0.5244, 0.6745, 0.8416, 1.0364, 1.2816, 1.6449. Worked examples:
lo50 = 0.393 × exp(−0.6745 × 0.25585) = 0.393 × exp(−0.172572) = 0.393 × 0.841498 = **0.331**;
hi50 = 0.393 × exp(0.6745 × 0.20984) = 0.393 × exp(0.141537) = 0.393 × 1.152043 = **0.453**;
hi80 = 0.393 × exp(1.2816 × 0.20984) = 0.393 × exp(0.268931) = 0.393 × 1.308565 = **0.514**;
lo90 = 0.393 × exp(−1.6449 × 0.25585) = 0.393 × exp(−0.420849) = 0.393 × 0.656490 = **0.258** ✓.

**Implied true cumulative cases (context only):** 12,366 / 0.393 = **≈31,470**
(0.393 × 31,466 = 12,366.1); 50%: 27,300–37,360 (0.453 × 27,298 = 12,366.0;
0.331 × 37,360 = 12,366.2); 90%: 22,280–47,930 (0.555 × 22,281 = 12,366.0;
0.258 × 47,930 = 12,366.0).

---

## 5. DRC — deaths

| Signal | Arithmetic / value | Direction, magnitude |
|---|---|---|
| **An independent quantitative measurement of death under-ascertainment now exists** | **Reuters satellite grave-count (23 Nov):** Bunia excess deaths **>1,000 in early November against an official Bunia Ebola toll of 707** — i.e. if *all* excess were Ebola, Bunia's death reporting rate would be **707/1,000 = 0.707**, and higher to the extent that part of the excess is indirect (Reuters says some may be). Earlier points: >580 excess by late June vs <200 official in July; ~950 by September, "roughly double". **Mongbwalu: the largest cemetery alone 25% above the official >350 toll by August (≈437), plus several hundred further graves across seven other cemeteries said by workers and officials to hold Ebola victims** — implying a Mongbwalu reporting rate of roughly **0.35–0.47** on the reported magnitudes. Muyembe (INRB) called the early discrepancy logical; Yap Boum (Africa CDC) called the findings broadly plausible | **Mixed, strong** — the best-ascertained zone sits *above* my funnel's national level; the periphery sits *below* it. Net effect: it anchors the distribution rather than shifting it, and it rules out the extreme lower tail for well-covered areas |
| **Community-death share flat and now triply corroborated** | INSP daily community/total confirmed deaths, 21–29 Nov: 23/35, 18/22, 22/35, 18/37, 25/39, 25/35, 32/47, 21/31, 14/26 ⇒ **198 / 307 = 64.50%** (307 × 0.64495 = 198.0), against **64.59%** last week. Fifteen-day INSP: (135+198)/(209+307) = **333 / 516 = 64.53%** (516 × 0.64535 = 333.0). INSP's own narrative for 27 Nov gives **68.1%**. External: WHO two-thirds, Africa CDC (5 Nov data) >60%, Africa CDC ">65%", MSF "nearly two-thirds" | **Neutral on level, strongly stabilising** — one-week, two-week and external readings now agree to within ~2 points, so no damping term is needed and the two-week branch adds nothing (using 0.6453 instead of 0.6450 moves the funnel by <0.001) |
| **Post-mortem swab coverage of alerted deaths rose on comparable days** | Days with a plausible (non-residual) swab total. **Ituri 21, 23, 28 Nov:** alerts 78+83+76 = **237**, swabs 51+42+56 = **149** ⇒ **62.87%** (237 × 0.6287 = 149.0). **Nord-Kivu 22, 24, 27 Nov:** alerts 67+89+94 = **250**, swabs 57+77+79 = **213** ⇒ **85.20%** (250 × 0.852 = 213.0). **Combined: 362 of 487 = 74.33%** (487 × 0.7433 = 362.0), against last week's comparable **71.75%** ⇒ ratio **×1.036** | **Up, moderate** |
| **…but six of eighteen province-days still report only residual end-of-day swab counts** | Ituri 25, 26, 27 Nov report nine, 17 and five bodies swabbed against 74, 100 and 81 alerts (and 48, 69 and 59 burials); Nord-Kivu 21 and 25 Nov report five and one body swabbed against 84 and 77 alerts; Ituri 22, 24, 29 Nov and Nord-Kivu 23, 26, 28, 29 Nov give no swab figure at all. Taking every reported swab figure as a day total gives Ituri **180/492 = 36.59%**, Nord-Kivu **219/411 = 53.28%**, combined **399/1,030 = 44.19%** (1,030 × 0.4419 = 455.2 — note the combined denominator here is the 903 alert-days that carry a swab figure: **399/903 = 44.19%**, 903 × 0.4419 = 399.0) ⇒ ratio **×0.93** on last week's comparable 47.38% (44.19/47.38 = 0.9327) | **Uncertainty, large** — it is the difference between a 3.6% rise and a 6.7% fall in measured capture. The span is, however, **much narrower than last week's** (×0.783 to ×1.042) |
| **Burial realisation is the strongest it has been** | Ituri burials/alerts over all nine days: (56+71+51+47+48+69+59+62+60)/(78+93+83+89+74+100+81+76+65) = **523 / 739 = 70.77%** (739 × 0.7077 = 523.0), against 72.06% last week — flat. Nord-Kivu on the seven days with both figures: (72+58+82+52+92+89+62)/(84+67+89+77+94+94+71) = **507 / 576 = 88.02%** (576 × 0.8802 = 507.0). **Combined 1,030 / 1,315 = 78.33%** (1,315 × 0.7833 = 1,030.0) | **Up, moderate** — and unlike the swab counts this measure is not a residual |
| **Named, countable failures of the burial/swab chain continue daily** | **Four bodies neither swabbed nor secured after refusal of the body bag at Kalunguta and Musienene, plus two swab failures at Mutwanga and Vuhovi (21 Nov)**; one swab failure (22 Nov); **three bodies unsecured at Kalunguta/Musienene and two neither secured nor swabbed at Mutwanga/Vuhovi (23 Nov)**; **17 securing failures in Ituri (25 Nov)**; **18 failures in Ituri (27 Nov)**; **three Nord-Kivu failures from body-bag refusal at Musienene, Mutwanga and Kalunguta (27 Nov)**; **one body neither swabbed nor secured (29 Nov)**; one Wamba body unswabbed on family resistance (23 Nov); a Haut-Uélé burial failed for team mobility (22 Nov); **a dry strike at Pk25 Koteli obstructing post-mortem swabbing (21 Nov)**; **none of the lifeless bodies intercepted on 21 November was swabbed**; **post-mortem ascertainment failed completely at Haut-Uélé's crossings on 29 November**; **Haut-Uélé families withdrawing consent to post-mortem sampling after initially agreeing (29 Nov)** | **Down, strong** — permanent-loss channels, individually small but recurring every single day |
| **Post-mortem samples are far more often positive than samples from the living** | INSP by stream: 24 Nov Nord-Kivu **13% new, 25% control re-samples, 28% post-mortem**; 25 Nov **14% new, 32% re-samples, 34% post-mortem**; 27 Nov Nord-Kivu overall 21.9% (73/333) = **14.3% on 217 new samples, 44.7% on 38 re-samples**; Ituri 18–20% on new samples on several days | **Down, moderate (new signal)** — the death stream is strongly enriched for BDBV, so each unswabbed community death is a high-probability missed confirmed death |
| **The near-complete-capture leg is again not earned** | North Kivu patients cared for in establishments **outside** the standards-compliant treatment/transit network: **219 of 597 (36.7%) on 21 Nov, 145 of 519 (27.9%) on 22 Nov, 261 of 679 (38.4%) on 25 Nov**. Crucially the splits show only **3 of 219**, **3 of 145** and **3 of 261** of those outside were *confirmed* — the rest suspected. A Beni workshop recommends closing **private facilities that "sequester" suspected patients** | **Down, moderate** — confirmed cases are mostly inside the network, while the suspected ones held outside are exactly those at risk of dying unconfirmed |
| **An external national burial-coverage figure, favourable, unchanged** | CongoQuotidien from the 15 November joint partner statement: **about 90% of deaths now receive safe burials**. No denominator and no as-of date, and the same article puts community deaths at two-thirds of confirmed deaths, so it is coverage of *known* deaths | Up, small |
| **Death-alert share of the alert stream flat** | Death alerts 142+207+160+165+160+177+207+108+56 = **1,382** of 35,478 (**3.90%**), against 898 of 24,909 (3.61%) | Flat-to-slightly-up |
| **External benchmark on the latent community share, unchanged** | The IRC release of 21 October cites **a WHO figure that 86% of Ebola deaths in North Kivu occur in communities**. WHO's own July investigation of 430 confirmed deaths found **397 (92.3%)** occurred in the community or before admission | **Down, moderate** — both sit well above the funnel's observed 64.5%, which is why the funnel's latent s lands at 0.82–0.84 |
| **Standing structural evidence, unchanged** | National *suspected deaths* frozen at **91 since 11 July**; the **Mongbwalu / CECA-20 record review** found **45 community deaths (26 + 19) never notified at all**, "indicating substantial under-ascertainment of community deaths"; the **Bankoko (Bunia)** cluster of 26 deaths explicitly not confirmed; Butembo's night-time clandestine burials and its morgue over 100% while hospital beds sat at ~20% | Down — unchanged |
| **Deaths flat while cases accelerated** | Deaths/day **34.50 → 34.11 (−1.1%)** against cases/day **64.33 → 67.11 (+4.3%)**; deaths added per case added **53.63% → 50.83%** | Neutral for the funnel; it is why φ_r fell to 0.520 and φ_t rose to 0.400 |
| **CFR structure (§3)** | r_D / r_C ≈ **1.300** (0.94–1.66); WHO's own IHR EC assessment treats deaths as the **more reliably ascertained** stream | Deaths better ascertained than cases, moderately |

**Bottom-up funnel, recalibrated to the observed 64.50% community share.** Let s = true share of deaths
occurring outside designated treatment/transit centres, c = capture there, capture inside = 0.95. Then
r_D = s·c + 0.95(1−s), and the *observed* share outside, s·c / r_D, must equal **0.6450**.

*Last week's implied parameters, re-derived from last week's chosen point* (r_D = 0.463, observed share
0.64593):
s·c = 0.64593 × 0.463 = **0.299066**; 0.95(1−s) = 0.35407 × 0.463 = **0.163934**
⇒ 1−s = 0.163934 / 0.95 = 0.172562 ⇒ **s = 0.827438**, **c = 0.299066 / 0.827438 = 0.361437**
(check 0.827438 × 0.361437 = 0.299067; 0.299067 + 0.163934 = 0.463001 ≈ 0.463 ✓).

*Capture-change conventions this week*, with the reasoning stated:
* **×1.036** — combined all-alert swab coverage on days with a plausible swab total:
  **74.33%** this week against **71.75%** on last week's comparable convention (74.33 / 71.75 = 1.0360).
  This is the best-supported reading.
* **×0.93** — adverse convention, taken directly from the mechanical all-days ratio
  (44.19 / 47.38 = 0.9327). Unlike last week I do **not** need to override this convention: because
  more Ituri and Nord-Kivu days carried usable swab figures, the mechanical ratio is no longer extreme
  (last week it was ×0.783, which treated explicitly labelled end-of-day residuals as totals).
* **×1.00** — flat, the midpoint convention.

Branches. From s·c / [0.95(1−s)] = 0.6450 / 0.3550 = **1.816901** (0.3550 × 1.816901 = 0.645000 ✓)
⇒ s·c = 0.95 × 1.816901 (1−s) = **1.726056 (1−s)**:

* **(b) c × 0.93 = 0.336136:** s = 1.726056 / (0.336136 + 1.726056) = 1.726056 / 2.062192 =
  **0.836985**; r_D = 0.336136 × 0.836985 + 0.95 × 0.163015 = 0.281341 + 0.154864 = **0.4362**
  (check 0.281341 / 0.436205 = 0.6450 ✓).
* **(d) c × 1.00 = 0.361437:** s = 1.726056 / 2.087493 = **0.826856**;
  r_D = 0.361437 × 0.826856 + 0.95 × 0.173144 = 0.298856 + 0.164487 = **0.4633**
  (check 0.298856 / 0.463343 = 0.6450 ✓).
* **(c) c × 1.036 = 0.374448:** s = 1.726056 / 2.100504 = **0.821734**;
  r_D = 0.374448 × 0.821734 + 0.95 × 0.178266 = 0.307696 + 0.169352 = **0.4770**
  (check 0.307696 / 0.477048 = 0.6450 ✓).

**No separate two-week-damped branch is needed this round.** The fifteen-day share is 64.53% against
the nine-day 64.50%; substituting it in branch (d) gives
0.6453/0.3547 = 1.819284; × 0.95 = 1.728320; s = 1.728320/2.089757 = 0.827041;
r_D = 0.298923 + 0.164311 = **0.4632**, i.e. **0.0001 away** from the undamped value. Last week the
two branches differed by ~0.010.

**Combining the branches by convention, equal weight:**

| Convention | Branch | r_D |
|---|---|---|
| Adverse capture (×0.93) | (b) | **0.4362** |
| Flat capture (×1.00) | (d) | **0.4633** |
| Measured clean-day capture (×1.036) | (c) | **0.4770** |

→ (0.4362 + 0.4633 + 0.4770)/3 = 1.3765/3 = **0.4588**.
All branches imply **s ≈ 0.82–0.84** and **c ≈ 0.34–0.37** — community-leg capture of about a third,
consistent with combined all-alert swab coverage of 74% times a materially incomplete *alerting* of
community deaths, and with the WHO-cited **86%** latent North Kivu community share and WHO's July
finding that **92.3%** of investigated confirmed deaths occurred in the community or before admission.

**Honest note on the funnel's construction.** The funnel is *recursively calibrated*: s and c are
re-derived each week from the previous week's chosen r_D. When the observed community share is flat —
as it is this week (64.59% → 64.50%) — branch (d) returns almost exactly last week's chosen r_D by
construction, and the funnel's movement is therefore almost entirely the measured capture change
(×0.93 / ×1.00 / ×1.036). The funnel rose **0.4248 → 0.4588** this round for two reasons that must be
distinguished: **(i) about +0.022 is inheritance** — last week's funnel inherited r_D = 0.446 from the
week before at an observed share of 0.5959, giving c = 0.328, whereas this week it inherits r_D = 0.463
at a share of 0.64593, giving c = 0.3614; **(ii) about +0.012 is the genuine capture measurement**, a
narrower and less adverse convention span (×0.93…×1.036 against ×0.90…×1.042 with a mechanical ×0.783
lurking). Only (ii) is new information. I therefore do not let the funnel carry more than half the
weight below.

**Chosen distribution — DRC deaths `reporting_rate`:** median **0.473**, 50% CI **[0.403, 0.555]**,
90% CI **[0.320, 0.700]** → factor median **2.11×**, 90% **1.43×–3.13×**.

*Construction, by hand.* Two constructions, equally weighted, as in previous rounds:

* **CFR link:** r_D = (φ_r / φ_t) × r_C = 1.300 × 0.393 = **0.5109**
  (1.3 × 0.393 = 0.5109).
* **Funnel, convention-weighted:** **0.4588**.
* **Equal blend:** (0.5109 + 0.4588)/2 = 0.9697/2 = **0.48485**.
* **Community-leg adjustment, −0.012** (unchanged from last week). The funnel's inside-capture
  assumption of 0.95 is again **not** earned: Nord-Kivu held **27.9–38.4%** of its hospitalised
  patients outside standards-compliant structures across the window; six of eighteen province-days
  carry only residual swab counts and seven carry none; the window supplied a daily drumbeat of named
  permanent-loss events (four bodies unsecured and unswabbed at Kalunguta/Musienene, 17 and 18 Ituri
  securing failures, the Koteli strike, no intercepted body swabbed on 21 November, Haut-Uélé's
  crossings failing completely on 29 November, families withdrawing consent after agreeing); and the
  **post-mortem positivity enrichment (28–34% against 13–14% on living samples)** is a new signal that
  unswabbed community deaths are disproportionately real BDBV deaths. Against that, the Reuters Bunia
  arithmetic implies a death reporting rate of **at least ~0.71 in the best-ascertained zone**, burial
  realisation reached **78.3%** combined, the external ~90% safe-burial claim stands, and INSP, WHO,
  Africa CDC and MSF now agree on the community share. I judge the new adverse and new favourable
  items to offset, and hold the adjustment at **−0.012**.
* **Result.** 0.48485 − 0.012 = **0.47285 ⇒ 0.473** (factor 1/0.473 = 2.1142 ⇒ **2.11×**).

The chosen median implies r_D / r_C = 0.473 / 0.393 = **1.2036** (0.393 × 1.2036 = 0.473015), i.e. an
implied φ_t of 0.520 / 1.2036 = **0.4320** (0.4320 × 1.2036 = 0.519955 ≈ 0.520 ✓). That sits **above**
the pooled meta-analytic CI upper (0.402) and above the best-ascertained-zone eventual floor (0.3976),
but comfortably inside the DRC-2012 band (0.34–0.58) and inside the epiforecasts posterior CFR 90%
interval (0.40–0.63), just below its 30% interval (0.49–0.55). **This is still the round's chief
coherence strain, but it eased markedly** — last week's implied φ_t was 0.4489, a 4.7-point overshoot
of the pooled CI upper; this week it is 0.4320, a 3.0-point overshoot. Direction of the residual
strain: if the pooled meta-analytic CFR is the better guide to φ_t, the chosen pair still slightly
under-states deaths' relative ascertainment and the death median would belong nearer **0.51**, which
is between hi20 and hi30 below.

*Sanity check against the one external death measurement.* Reuters implies Bunia ≳0.71 and Mongbwalu
≈0.35–0.47. Bunia carries 810 of the 6,082 confirmed deaths (13.3%) and is the best-covered zone;
Mongbwalu-like peripheral zones carry much of the rest. A crude two-group mix — 40% of true deaths in
Bunia-like settings at 0.70 and 60% in periphery-like settings at 0.42 — gives
0.40 × 0.70 + 0.60 × 0.42 = 0.280 + 0.252 = **0.532**, above my median; a 30/70 mix gives
0.30 × 0.70 + 0.70 × 0.40 = 0.210 + 0.280 = **0.490**, close to it. My 0.473 sits just below both,
which is the conservative side and is consistent with Reuters' own statement that its Bunia estimate
is *conservative* (smaller burial sites excluded) — a larger Bunia excess would lower the Bunia
reporting rate.

*Intervals.* 90% width **0.380** in absolute terms (0.700 − 0.320), relative width
0.380 / 0.473 = **0.803**, against **0.853** last week — narrower, and still deliberately wider than
the case metric's 0.756. Four traceable reasons for the narrowing: (i) **the two constructions now
differ by 0.0521** (0.5109 vs 0.4588) against 0.1001 last week, a halving; (ii) **the capture-convention
span narrowed** from ×0.783–×1.042 to ×0.93–×1.036; (iii) **the community-death share is now stable
across one-week (64.50%), fifteen-day (64.53%) and four external readings**, where last week it had
moved five points in seven days; (iv) **an independent external measurement of death ascertainment now
exists for the first time**, and it brackets rather than contradicts the chosen level. What keeps it
from being narrower: no *institutional* estimate of death ascertainment exists (the WHO deck covers
cases only); the Reuters work is one wire's satellite analysis with explicit caveats about indirect
deaths and excluded burial sites, and the health ministry did not comment; the inside-capture
assumption of 0.95 is contradicted by 28–38% of Nord-Kivu's hospitalised patients sitting outside the
network; and the funnel is partly recursive. The 50% interval **[0.403, 0.555]** contains every funnel
branch (0.4362–0.4770) and the CFR link (0.5109). The lower tail reaches **0.320**, accommodating a
world in which Mongbwalu-like under-ascertainment, the CECA-20 never-notified deaths, the Butembo
clandestine burials, the Bankoko cluster and the WHO-cited 86%/92.3% latent community shares are
typical of the periphery; the upper tail reaches **0.700**, accommodating the Reuters Bunia bound and
the external "90% of deaths receive safe burials" claim applying more widely than the periphery
evidence suggests.

*Distribution shape, so the ladder is reproducible.* A two-sided lognormal about the median 0.473 with
σ_L = ln(0.473/0.320)/1.6449 = 0.390775/1.6449 = **0.23757** and
σ_R = ln(0.700/0.473)/1.6449 = 0.391985/1.6449 = **0.23830**, at the same z-grid. Worked examples:
lo50 = 0.473 × exp(−0.6745 × 0.23757) = 0.473 × exp(−0.160241) = 0.473 × 0.851939 = **0.403**;
hi50 = 0.473 × exp(0.6745 × 0.23830) = 0.473 × exp(0.160733) = 0.473 × 1.174372 = **0.555**;
hi90 = 0.473 × exp(1.6449 × 0.23830) = 0.473 × exp(0.391979) = 0.473 × 1.479907 = **0.700** ✓;
lo90 = 0.473 × exp(−1.6449 × 0.23757) = 0.473 × exp(−0.390777) = 0.473 × 0.676532 = **0.320** ✓.

**Implied true cumulative deaths (context only):** 6,082 / 0.473 = **≈12,860**
(0.473 × 12,858 = 6,081.8); 50%: 10,960–15,090 (0.555 × 10,958 = 6,081.7;
0.403 × 15,092 = 6,082.1); 90%: 8,690–19,010 (0.700 × 8,689 = 6,082.3;
0.320 × 19,006 = 6,081.9).

---

## 6. Why the two metrics differ

**Deaths remain better ascertained than cases (r_D 0.473 > r_C 0.393, ratio 1.204), and the gap widened
back from last week's 1.160.**

* **Mechanism.** Deaths are discrete, visible events that trigger a dedicated pillar: across the two
  epicentre provinces **74.33%** of alerted deaths were swabbed on the days with a usable total
  (85.20% in Nord-Kivu), **78.33%** of alerted deaths received a safe and dignified burial,
  **35.50%** of confirmed deaths occurred inside treatment centres where capture is near-complete, and
  the death-alert stream is where **64.50%** of confirmed deaths are found. Mild and moderate
  survivors, by contrast, never present: at the anchor only **3,421 recoveries** against **6,082
  deaths** among 12,366 reported cases, with **2,863 cases (23.15%)** carrying no recorded outcome.
* **Quantified by the elevated apparent CFR.** Crude **49.18%** / censoring-adjusted **52.0%** against
  **36.65%** in Bunia, **38.15%** in Rwampara and **38.02%** in Nizi (un-censored: 38.75%, 40.34%,
  40.20%), and against the labelled **32.8% (25.8–40.2)** pooled, **31.4% / 25.1%**
  under-ascertainment-adjusted and **25–36% / 34–58%** historical benchmarks ⇒ r_D/r_C ≈ **1.300**
  before the funnel pulls the chosen value to **1.204**.
* **Independently endorsed in direction, and now in level for one zone.** The WHO Secretariat's IHR EC
  assessment uses mortality rather than cases as its growth indicator precisely because of "higher
  relative ascertainment of fatal outcomes". And the Reuters grave-count implies Bunia's *death*
  reporting rate is at least ~0.71 while the WHO deck puts Greater Bunia's *case* detection at 0.55
  (0.52–0.57) — a zone-level ratio of about **0.71/0.55 = 1.29**, strikingly close to my national
  φ_r/φ_t of 1.300 and above my chosen 1.204. That is the first time the two metrics have been
  measured in the same place by independent means, and it supports the direction and roughly the
  magnitude of the gap.
* **Why the gap widened, 1.160 → 1.204.** Both sides moved: the case side fell 0.399 → 0.393 on
  adverse field indicators (testing volume −12.7%, case origin worsening to <15% from contact lists)
  while the death side rose 0.463 → 0.473 on a funnel that gained from measured capture and on the new
  external Bunia bound. Neither movement is large; the widening is the sum of two small, independently
  justified moves rather than a single re-reading.
* **Bounded on both sides.** The ratio is held far below the zone-derived crude-to-crude value (1.342)
  and the frontline-worker value (3.10), because those subgroups get earlier and better care, and it
  is bounded below by the epiforecasts posterior CFR, which — by bracketing the observed CFR — would
  imply a ratio of about **0.94–1.06**. The documented late-presentation pathway (Mambasa's civil
  society reporting that patients arrive late and that residents hide the sick; Butembo's empty beds
  and over-full morgue; Ituri's 5 of 93 admissions on 27 November arriving in an advanced phase) is a
  further reason not to push the ratio higher: part of the excess CFR is real mortality caused by
  patients arriving at an irreversible stage, not missed mild cases.

**Joint coherence check.** Implied true crude CFR at the anchor = 12,858 / 31,466 = **40.86%**
(31,466 × 0.40863 = 12,857.0); un-censoring with the same factor used for the reported series
(0.49183 / 0.520 = 0.9458) gives an eventual true CFR of 40.86 / 94.58 = **43.20%**.
At the 50% bounds: (r_C 0.331, r_D 0.403) → 15,092 / 37,360 = 40.40% crude ≈ **42.72%** eventual;
(0.453, 0.555) → 10,958 / 27,298 = 40.14% ≈ **42.44%**. At the joint extremes: (0.258, 0.320) →
19,006 / 47,930 = 39.65% ≈ **41.92%**; (0.555, 0.700) → 8,689 / 22,281 = 38.99% ≈ **41.23%**.
Every combination sits in a **41.2–43.2%** eventual band — inside the labelled 34–58% DRC-2012 band,
inside the 18.8–64.2% span of in-repo zone observations, below the epiforecasts posterior CFR 30%-CrI
lower (0.49) and inside its 90% interval, but **above** the pooled meta-analytic CI upper (40.2%) by
1–3 points. Last week the same check gave 42.1–44.9%, so the strain **narrowed by about 1.7 points**.

---

## 7. Implied corrected totals (context only — the CSV reports rates and factors)

| Metric | Reported at anchor (2026-11-29) | Implied true (median) | 50% interval | 90% interval |
|---|---|---|---|---|
| cases | 12,366 | ≈31,470 | 27,300 – 37,360 | 22,280 – 47,930 |
| deaths | 6,082 | ≈12,860 | 10,960 – 15,090 | 8,690 – 19,010 |

---

## 8. Change versus the 2026-11-24 prior, and how the prior fared

**Prior (2026-11-24, anchor 2026-11-20):** cases median **0.399**, 50% [0.336, 0.460], 90%
[0.262, 0.566]; deaths median **0.463**, 50% [0.390, 0.549], 90% [0.305, 0.700]. Same DRC-only,
19-quantile schema, so the files are directly comparable.

**How the prior's reasoning held up.**
* **The prior's uncertainty #4 — "epiforecasts now reports failing its own convergence checks" — was
  resolved favourably.** The 27 November build **passes with warnings** (R-hat 1.12 → 1.02, bulk ESS
  17 → 60, divergences 1 → 0). The prior's decision to hold the model's weight at 0.15 rather than cut
  it was correct; I raise it to 0.17 now that the stated defect is gone.
* **The prior's bet that the model's implied level was stable was vindicated.** 0.490 → 0.4915 →
  0.4914 across three releases, with the interval width changing but the centre not moving.
* **The prior's uncertainty #1 — "the round turns on one briefing slide" — proved live.** The deck was
  **not refreshed** and is now 21 days stale, and a WHO official restated continuing non-detection on
  23 November without reaffirming 46%. I have trimmed the deck's weight 0.30 → 0.28 in response.
* **The prior's uncertainty #7 — community-share volatility — resolved in the prior's favour.** The
  share came in at **64.50%** against the prior's 64.59%, and the fifteen-day figure at **64.53%**.
  The prior's decision to drop the previous week's damping penalty was correct, and this week the
  two-week branch is redundant.
* **The prior's uncertainty #6 — "the capture estimate depends on which province-days are usable" —
  eased.** More days carried usable swab totals, so the mechanical all-days ratio (×0.93) is no longer
  extreme and no override was needed.
* **The prior's chief coherence strain (implied true eventual CFR ~44.9% against a pooled CI upper of
  40.2%) narrowed to ~43.2%**, a 3.0-point overshoot rather than 4.7.
* **The prior's uncertainty #11 — "the funnel is recursively calibrated" — bit hard this week.** With
  the community share flat, the funnel's flat branch returned almost exactly last week's chosen r_D.
  I have decomposed the funnel's +0.034 movement into inheritance (+0.022) and genuine capture
  measurement (+0.012), and I rely only on the latter.
* **The prior's uncertainty #14 — "no serology, no independent check anywhere in the repo" — was
  partly overtaken.** Reuters' satellite grave-count is now in the repo and is the first independent
  quantitative measurement of death under-ascertainment for this outbreak. It brackets rather than
  overturns the prior's death level.
* **The prior's +0.000 detection-side score for last week was too generous in hindsight on one leg.**
  It noted positivity ticking up 10.41% → 10.69% and samples per case falling 9.61 → 9.36 as "the
  favourable configuration held but no longer improving". Both deteriorated much further this week
  (12.77%, 7.83), so the direction was real and I now score the leg explicitly negative.

**What I changed, and why.**
* **Cases 0.399 → 0.393.** Base **0.394875 → 0.395488** (deck 0.30 → 0.28 at 0.46; epiforecasts
  0.15 → 0.17 at 0.4914; consensus unchanged at 0.55 on 0.333), i.e. the level evidence moved +0.0006
  — essentially nothing. The whole move is the detection-side term, scored **−0.006** this week and
  carried cumulatively **+0.004 → −0.002**, on testing volume −12.7% with positivity 10.69% → 12.77%
  and samples per case −16.3%, a case-origin measure worsening to **<15% from known contact lists**,
  alerts −5.0%, validation 11.88% → 11.11%, transfer 51.23% → 48.38%, contact follow-up 82.46% →
  78.87%, a province missing from the national alert table, patients leaving isolation untested, and
  a new wave of lethal insecurity — against record completeness, broader cascade denominators,
  listing depth +7.8% and restored Ituri laboratory capacity.
* **Case 90% interval [0.262, 0.566] → [0.258, 0.555]**, absolute width 0.304 → 0.297, relative width
  0.762 → **0.756** (marginally narrower, on the model's resolved convergence failure and a third
  stable release, offset by the deck going 21 days without refresh).
* **Deaths 0.463 → 0.473.** Equal blend of the CFR link (**0.5109**, down from 0.5249 because φ_t rose
  to 0.400 and r_C fell) and the convention-weighted funnel (**0.4588**, up from 0.4248, of which only
  about +0.012 is new capture information) = 0.48485, less an unchanged **−0.012** community-leg
  adjustment.
* **Death 90% interval [0.305, 0.700] → [0.320, 0.700]**, absolute width 0.395 → **0.380**, relative
  width 0.853 → **0.803** — narrower, on the halving of the gap between the two constructions
  (0.1001 → 0.0521), the narrowed capture-convention span, a community share now stable across one-,
  two-week and four external readings, and the arrival of the first independent external measurement
  of death ascertainment. The upper bound is held at 0.700 because the Reuters Bunia bound (≳0.71 in
  the best zone) supports it; the lower bound is lifted to 0.320 because the same analysis makes an
  across-the-board reporting rate below one third hard to sustain.
* **Funnel capture conventions respecified.** ×0.90 / ×1.00 / ×1.042 → **×0.93 / ×1.00 / ×1.036**, the
  adverse leg now taken straight from the mechanical all-days ratio with no override needed.
  The two-week-damped branch is dropped this round as redundant (it moves r_D by <0.001).
* **φ_r 0.521 → 0.520; φ_t 0.396 → 0.400**, range held at 0.29–0.55. **r_D/r_C 1.300 as the
  reference, 1.204 as implied by the chosen pair** (implied φ_t 0.4320, against 0.4489 last week).
* **Anchor advanced** 2026-11-20 → **2026-11-29** (11,762 / 5,775 → 12,366 / 6,082), a nine-day step
  with no missing days and, for the first time, an exact reconciliation on both the case and the death
  stream.

---

## 9. Main uncertainties

1. **The case round still turns on one unrefreshed briefing slide.** The WHO Member State deck's 46%
   (45–48%) is a single slide with no published method, now 21 days behind the anchor, whose "observed
   cumulative cases" (10,100 at 8 November) is 8.1% below the series. I gave it weight 0.28; weight 0
   returns a case median of **0.358**, weight 1.0 gives **0.458**.
2. **Two WHO positions still contradict each other** — "3 to 4 times larger" (12 August, no interval)
   and "46% of infections detected" (8 November, 45–48%) — and on 23 November a WHO official restated
   continuing non-detection without reaffirming either. A reader who resolved by taking the
   Secretariat's formal IHR report as authoritative would sit near 0.30.
3. **Both quantitative case estimates are of *infections*, not case-definition cases.** Since cases are
   a subset of infections, 0.46 and 0.4914 are arguably *floors* for the quantity forecast here, which
   would push the case median higher. I did not apply that adjustment because no in-repo source
   quantifies the asymptomatic or sub-case-definition fraction for BDBV, and because the field
   indicators point the other way.
4. **The Reuters excess-mortality work is one wire's satellite analysis.** It is the only independent
   quantitative check in the repo, and it rests on grave counts, not cause of death: Reuters itself
   says some excess may be indirect, that its Bunia estimate is conservative because smaller sites
   were excluded, and that it cannot say whether the undercount extends beyond those two places. The
   health ministry did not comment; INRB called the early discrepancy "logical"; Africa CDC called it
   "broadly plausible". I used it to bracket the death distribution, not to set its centre.
5. **Bunia and Mongbwalu point in opposite directions.** Bunia implies a death reporting rate ≳0.71;
   Mongbwalu, read on the same wire's magnitudes, implies ≈0.35–0.47. The national value depends
   entirely on the mix, which nothing in the repo quantifies.
6. **The funnel is recursively calibrated and this week was largely inheritance.** With the community
   share flat, about two-thirds of the funnel's +0.034 movement is last week's chosen level
   re-expressed, not new information. I decomposed it in §5 and leaned on the CFR link accordingly.
7. **The implied true eventual CFR (~43.2%, 41.2–43.2% across combinations) still sits 1–3 points
   above the pooled meta-analytic CI upper of 40.2%.** If that pooled figure is the better guide to
   φ_t, the chosen pair under-states deaths' relative ascertainment and the death median belongs
   nearer 0.51. The strain eased from last week but did not disappear.
8. **The capture estimate still depends on which province-days are usable.** Six of eighteen
   province-days report residual end-of-day swab counts and seven give none; the clean-day and
   all-days conventions give 74.33% and 44.19%. My ×0.93/×1.00/×1.036 conventions are a judgement
   about reporting style, not a measurement.
9. **The testing-volume fall is ambiguous in sign for *true* ascertainment.** Samples per confirmed
   case fell 16.3%. I read this as a tightening net (adverse); a reader could instead read it as better
   targeting of a thinner but more accurate alert stream, in which case the case median belongs nearer
   0.40. Nothing in the repo distinguishes these.
10. **Independent weekly verification lapsed.** No WHO external situation report after number 27 (data
    as of 15 November); the verification gap widened 5 → 14 days, so the anchor week's counts have no
    external check at all.
11. **Named outages still have counts but no denominators.** Mandima without a treatment centre at
    ~710 cases, Mambasa-Centre 7 of 17 centres, Lwemba shut, Bafwasende suspended after an
    assassination, Wapinda without isolation or treatment capacity, Avakubi and Iga Barriere closed
    throughout. No source gives the population or caseload denied detection.
12. **Cascade denominators are partial.** Seven of eight provinces transmitted on eight of nine days,
    but **North Kivu contributed nothing to the national alert table on 28 November** and Sud-Ubangi's
    contact indicators are repeatedly "not available". Every national percentage is a floor.
13. **Whether "true size of the epidemic" means cases or cases-and-deaths.** The August WHO statement
    is read here as **cases**; its own remark about "higher relative ascertainment of fatal outcomes"
    supports that. The November deck is explicitly about infections detected and says nothing about
    deaths, so the death side rests on the funnel, the CFR link and now the Reuters bracket.
14. **φ_r (censoring adjustment).** The 10-to-11-day death-lag choice is coarse; φ_r anywhere in
    [0.509, 0.532] is defensible, which moves r_D/r_C between ~1.27 and ~1.33 at φ_t = 0.400 and hence
    the CFR-linked death level between ~0.500 and ~0.523.
15. **No serology anywhere in the repo for this outbreak.** "True cases" therefore means *true
    symptomatic infections meeting the case definition*.
16. **Count harmonisation.** Suspected-case and suspected-death columns frozen since 4 August and
    11 July, with Contagion Live/US CDC (single outlet, low confidence) stating they are excluded
    pending standardisation and totals expected to change.
17. **The anchor is two days behind the forecast date.** Nothing for 30 November is in the series.
    This does not bias the nowcast (which is keyed to the anchor), but the news layer runs to
    30 November while the operational layer stops at 29 November.
18. **Mobility layers are structural, not observational.** The mirror is unchanged since 2026-07-27.
    They support the *where* of under-observation but cannot quantify a reporting rate.

---

## 10. Self-check performed

* **Range:** `reporting_rate` ∈ (0,1] on both metrics (0.258–0.700); `underreporting_rate` ∈ [0,1)
  (0.300–0.742); `underreporting_factor` ≥ 1 (1.43–3.88). ✔
* **Cross-quantity coherence** — same distribution under monotone transforms, bounds swapped, checked
  on the median and every one of the 18 bounds per metric:
  * **Cases.** 1 − 0.393 = 0.607 ✔; `underreporting_rate` lo90 = 1 − `reporting_rate` hi90 =
    1 − 0.555 = 0.445 ✔; 1 − 0.514 = 0.486, 1 − 0.488 = 0.512, 1 − 0.469 = 0.531, 1 − 0.453 = 0.547,
    1 − 0.439 = 0.561, 1 − 0.426 = 0.574, 1 − 0.414 = 0.586, 1 − 0.404 = 0.596, 1 − 0.381 = 0.619,
    1 − 0.368 = 0.632, 1 − 0.356 = 0.644, 1 − 0.344 = 0.656, 1 − 0.331 = 0.669, 1 − 0.317 = 0.683,
    1 − 0.301 = 0.699, 1 − 0.283 = 0.717, 1 − 0.258 = 0.742 ✔.
    Factors: 1/0.555 = 1.8018→1.80, 1/0.514 = 1.9455→1.95, 1/0.488 = 2.0492→2.05,
    1/0.469 = 2.1322→2.13, 1/0.453 = 2.2075→2.21, 1/0.439 = 2.2779→2.28, 1/0.426 = 2.3474→2.35,
    1/0.414 = 2.4155→2.42, 1/0.404 = 2.4752→2.48, 1/0.393 = 2.5445→2.54, 1/0.381 = 2.6247→2.62,
    1/0.368 = 2.7174→2.72, 1/0.356 = 2.8090→2.81, 1/0.344 = 2.9070→2.91, 1/0.331 = 3.0211→3.02,
    1/0.317 = 3.1546→3.15, 1/0.301 = 3.3223→3.32, 1/0.283 = 3.5336→3.53, 1/0.258 = 3.8760→3.88 ✔.
  * **Deaths.** 1 − 0.473 = 0.527 ✔; 1 − 0.700 = 0.300, 1 − 0.642 = 0.358, 1 − 0.606 = 0.394,
    1 − 0.578 = 0.422, 1 − 0.555 = 0.445, 1 − 0.536 = 0.464, 1 − 0.518 = 0.482, 1 − 0.502 = 0.498,
    1 − 0.487 = 0.513, 1 − 0.459 = 0.541, 1 − 0.445 = 0.555, 1 − 0.432 = 0.568, 1 − 0.418 = 0.582,
    1 − 0.403 = 0.597, 1 − 0.387 = 0.613, 1 − 0.370 = 0.630, 1 − 0.349 = 0.651, 1 − 0.320 = 0.680 ✔.
    Factors: 1/0.700 = 1.4286→1.43, 1/0.642 = 1.5576→1.56, 1/0.606 = 1.6502→1.65,
    1/0.578 = 1.7301→1.73, 1/0.555 = 1.8018→1.80, 1/0.536 = 1.8657→1.87, 1/0.518 = 1.9305→1.93,
    1/0.502 = 1.9920→1.99, 1/0.487 = 2.0534→2.05, 1/0.473 = 2.1142→2.11, 1/0.459 = 2.1786→2.18,
    1/0.445 = 2.2472→2.25, 1/0.432 = 2.3148→2.31, 1/0.418 = 2.3923→2.39, 1/0.403 = 2.4814→2.48,
    1/0.387 = 2.5840→2.58, 1/0.370 = 2.7027→2.70, 1/0.349 = 2.8653→2.87, 1/0.320 = 3.1250→3.13 ✔.
  (All within 3-dp / 2-dp rounding; the upper tail of `reporting_rate` is the lower tail of the other
  two quantities, as required.)
* **Ordering** `lo90 ≤ lo80 ≤ … ≤ lo10 ≤ median ≤ hi10 ≤ … ≤ hi90` verified row by row on all 6 rows. ✔
* **Case/death difference justified from the evidence** (§3, §5, §6): r_D/r_C = 1.204 at the median,
  derived from φ_r/φ_t = 1.300 and cross-checked against the funnel, the swab-coverage data on both
  conventions, the burial-realisation measure (78.33%), the community-death share (INSP 64.50% one
  week and 64.53% over fifteen days, WHO two-thirds, Africa CDC >60–65%, MSF ~two-thirds), the
  WHO-cited 86% North Kivu community-death figure, and — new this round — the Reuters zone-level
  excess-mortality bound for Bunia (≳0.71 death reporting against the WHO deck's 0.55 case detection
  in the same place, a zone-level ratio of ~1.29). ✔
* **6 rows** (3 quantities × 2 metrics), `country` = `DRC`, `anchor_date` = 2026-11-29 on every row;
  header exactly
  `forecast_date,anchor_date,country,metric,quantity,lo90,lo80,lo70,lo60,lo50,lo40,lo30,lo20,lo10,median,hi10,hi20,hi30,hi40,hi50,hi60,hi70,hi80,hi90`;
  rates to 3 dp, factors to 2 dp; **no** `horizon` / `days_from_anchor` columns. ✔
* **Every current-outbreak figure traces to a file listed in §1**, and every CSV value traces to the
  construction in §4 and §5 (base blend, detection-side term, funnel branches, convention weighting,
  community-leg adjustment, and the stated two-sided lognormal shape parameters). All arithmetic done
  by hand and shown; **no scripts or code were run**. ✔
* **Safety boundary observed.** The clinical-trial record sourced to the WHO Member State deck, and
  all laboratory-method, sample-handling, diagnostic-procedure and treatment content encountered in
  the npi, pharma and flexible summaries, were excluded. Only population-level surveillance quantities
  (alert, swab, burial, contact, sample and bed *counts and coverage shares*) were used. ✔
