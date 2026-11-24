# Present-state underreporting nowcast — 2026 Bundibugyo virus disease outbreak, **DR Congo only**

**forecast_date:** 2026-11-24 (pipeline runtime contract)
**Information cutoff (shared issue time):** 2026-11-24T00:00:00Z
**Output:** `/home/user/Ebola-Forecast-Claude-all-data/forecasts/underreporting/2026-11-24.csv`
**Prior (in-repo, revisited and scored, not copied):**
`reasoning/2026-11-17_underreporting.md` + `forecasts/underreporting/2026-11-17.csv`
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
are used. Several sources read this week mix safe public-health context with assay, sequencing,
sample-handling or treatment detail; from those only the high-level surveillance-capacity finding
(e.g. "the laboratory network is larger", "turnaround is faster") is carried forward and the
operational portions are ignored.

---

## 1. Sources actually read this run (all in-repo)

| File | Used for |
|---|---|
| `data/processed/DRC_numerical_data_daily.csv` | DRC daily cumulative confirmed cases / deaths / recoveries / suspects. Series now runs to **2026-11-20 (11,762 / 5,775)**; recoveries **3,240**, suspects in isolation **2,036**. **Six new dated rows, 15–20 November, with no gaps.** The 7–8 October case/death cells remain blank. Suspected-case column still frozen at 2026-08-04 (270), suspected-death column at 2026-07-11 (91), suspects-under-investigation at 2026-08-04 (13,393). |
| `data/processed/DRC_numerical_data_daily_metadata.json` | Provenance (INRB-UMIE/BDBV2026-Data mirror of INSP sitreps). GitHub series `latest_date` **2026-11-20** for cases (11,762), deaths (5,775), recoveries (3,240) and suspects in isolation (2,036); `insp_fallback` recorded for 2026-11-20 (SitRep **N°190**, `post_url` `insp.cd/sitrep-n190-mve-bdbv-20-11-2026/`) supplying **no** values, with the three frozen columns listed as missing. **No new `github_parser_conflict` after 2026-11-06** — that remains the last logged conflict (cases 10,878 GitHub vs 10,879 parser; GitHub retained), and the 30 October death conflict stays resolved at **5,058** (GitHub over the parser's 5,372). The defective 7–8 October parser records ("4"/"2") remain. |
| `data/spread-summaries/spread_summary.json` | DRC national record (line 1218) with INSP daily narratives **N°185–N°190 (15–20 November)**, each giving the day's new confirmed cases by province and the community / intra-CTE split of confirmed deaths; and **WHO weekly external situation report 27, data as of 15 November 2026** (68 health zones and 248 health areas in eight provinces, one newly affected zone — Watsa in Haut-Uélé; cumulative **11,432 / 5,593**, crude CFR 48.9%; **442 confirmed cases and 239 confirmed deaths in epidemiological week 46 (9–15 November)**; **48 of 68 affected health zones (70.6%)** with a confirmed case in weeks 44–46). Provincial records Ituri (2431), Nord-Kivu (7265); zone records Bunia (5190), Rwampara (4192), Nizi (10330), Katwa (8886), Butembo (8033), Nyankunde (6072), Mongbwalu (3234), Kilo (10548). |
| `data/npi-summaries/npi_summary.json` | National alert cascade 15–20 November (line 1088); national contact follow-up 15–20 November (2395); national and provincial laboratory throughput and positivity 15–20 November (4606); Ituri safe-burial alerts, burials and post-mortem swab counts 15–20 November (3523); North Kivu safe-burial alerts, burials and swabs 15–20 November (17161); Tshopo burials and swabs (23140); Haut-Uélé burials (24601); Bas-Uélé (25087, 21536); case-holding admissions/occupancy (7160); IPC ring opening (10810, 16303); point-of-entry traveller volumes (9301); IPC scorecards (18378); risk communication (12446, 19216, 20087, 23778); strike effects (21536). |
| `data/context-summaries/context_summary.json` | Confirmed-death community split for 19–20 November with the explicit note that "most deaths continue to occur outside the care network" (27973); burial/swab records 15–20 November including the body **snatched by force from the safe-burial team at Musienene (18 Nov)** and two bodies **buried by their families without securing** at Musienene (15 Nov) (33184, 17153, 15705 — the last saying in terms that "a substantial share of deaths still escapes laboratory ascertainment in Ituri"); the **body of a 14-year-old intercepted at Apinaka with no swab taken (19 Nov)** and a body immobilised all day at Mudzi Bala under family refusal (16 Nov) (10183, 42338); **North Kivu patients cared for in ordinary health establishments outside the treatment/transit network: 263 of 577 (17 Nov), 279 of 638 (18 Nov, 8 confirmed + 271 suspected), 243 of 604 (19 Nov, 5 confirmed + 238 suspected), 240 of 599 (20 Nov)** (30568, 15041); **North Kivu's 20 November table again carrying 493 confirmed deaths as "to be allocated"**, unchanged since 16 October (16510); **only ten of Ituri's 30 new confirmed cases of 16 November were known contacts, i.e. two-thirds arose outside the contact lists** (28012); contact-follow-up rates 19–20 November (6101); provinces transmitting and Haut-Uélé's alert indicators carried as zero on 19–20 November (28963); laboratory backlogs and the stated "absolute necessity" of a second platform in Nord-Ubangi (9320); Avakubi/Butuhe point-of-control closures (44869); the standing **Mongbwalu / CECA-20 retrospective record review — 45 community deaths (26 + 19) never notified, "indicating substantial under-ascertainment of community deaths"** (4034); the long-running harmonisation/reconciliation record (4807). |
| `data/pharma-summaries/pharma_summary.json` | Case management at the anchor week: North Kivu admissions, discharges, discharges against medical advice and patients managed outside the treatment/transit network 15–20 November (2630); recoveries rising to 3,109 by 15 November (+169 on 7 November, 158 of them in week 46); Tshopo supply difficulties (4452); survivor-care follow-up in Bunia (5119). |
| `data/web_research/flexible_summary.json` | **The web-research layer refreshed again** (`date_accessed` = 2026-11-24 on several records). **NEW AND DECISIVE: WHO Member State information-session briefing deck of 11 November 2026** (`apps.who.int/gb/MSPI`, accessed 24 November, `confidence: high`, line 12032) carrying **modelled estimates attributed to the WHO Collaborating Centre at Imperial College London with INRB, data as of 8 November 2026**: national **10,100 observed cumulative cases, 46% of infections detected (45–48%)**, Rt 1.25 (1.09–1.42); Greater Bunia **55% detected (52–57%)**; Central Ituri **45% (39–51%)**; Haut-Uélé and Nia-Nia **33% (29–36%)**; Nord-Kivu **45% (43–47%)**; 51 of 67 zones active. **epiforecasts `BVDOutbreakSize` refreshed** (line 1076): stable summary retrieved 24 November 2026, **data as of 18 November 2026, page last updated 22 November** — cumulative infections to date **20,103–29,059 (60% CrI)**, **16,990–34,648 (90%)**, stated by the page as "roughly 1.5–3.0 times the **11,680** laboratory-confirmed cases in the same data"; CFR 0.46–0.58 (60%), 0.41–0.64 (90%); latest R 0.86–1.16 (60%); **the page states the joint fit fails its convergence checks (worst R-hat 1.12 against 1.05, lowest bulk ESS 17 against 100, one divergent transition) and that the estimates should be treated as provisional.** **WHO Disease Outbreak News of 20 November 2026** (12001): third IHR Emergency Committee met 17 November, **PHEIC continued on 18 November**; updated Temporary Recommendations not yet issued. Standing: **WHO Secretariat IHR EC "3 to 4 times larger"** (5471, `confidence: high`, assessment period 17 May – 12 Aug, **unchanged**, with mortality treated as the more reliable growth indicator "given higher relative ascertainment of fatal outcomes"); pooled BDBV CFR **32.8% (25.8–40.2)** (6717, 869); **EID 2007 reanalysis** (7583): adjusted CFR **31.4% / 25.1%** and case under-ascertainment **~15% (2.7–31.7%)** in that historical outbreak; health-zone funnel-plot analysis (11209); surveillance under epidemic load (11180); Viruses CFR-measurement caution (11152, 1388). |
| `data/web_research/other_findings_summary.json` | Burden-gap record **unchanged** (`end_date` **2026-10-26**, line 363): WHO 2–4×, Africa CDC "30 to 40 percent detected" / "three times", Geographical (26 Oct) anonymous-clinician 3–4× flagged unverified. **Community-death-share record updated to 20 November (5642):** AP (15 Nov) "about one-third"; Africa CDC via Al Jazeera / L'Economiste Maghrebin (15–16 Nov) "over 65 percent"; MSF (12 Nov) "nearly two-thirds … in the past month"; **and now, from the WHO press conference, AFP via Arab News (18 Nov) and CongoQuotidien (20 Nov) reporting WHO saying two-thirds of confirmed deaths occurred outside Ebola treatment centres**, with children >1/4 of cases and 1/3 of deaths — "the higher figure is now the one repeated", the AP one-third figure left flagged but uncorrected. **New data-quality record (6055, 22 Nov):** Contagion Live, citing US CDC figures as of 17 November, states **suspected cases and suspected deaths are temporarily excluded from DRC official counts pending data standardisation and totals are expected to change** (single outlet, `confidence: low`). National-toll discrepancy records for the second half of November (6003) and Nord-Ubangi (6030). |
| `data/web_research/effectiveness_summary.json` | **Safe-burial capacity record updated 20 November (651): CongoQuotidien, drawing on the 15 November joint partner statement, reports that about 90 per cent of deaths now receive safe burials**, with laboratories grown from two to more than twenty and nearly 2,000 beds across 104 treatment and transit centres — no denominator, no as-of date, and the same article puts community deaths at two-thirds of confirmed deaths; direction revised from `not_working` to `mixed`. Standing six-month record (7393, `end_date` 2026-11-16): **Africa CDC 80% of new cases detected outside health surveillance**, Al Jazeera ">80% outside contact lists" and ">65% of deaths in the community", and the note that **43 deaths had already been recorded when the outbreak was announced in mid-May**. **New adverse records:** Mambasa/Nia-Nia closures (7918) — **7 of 17 public health centres in Mambasa-Centre closed, four private posts stopped, the Juhudi centre at PK 51 burned, Bafwakoa closed after an ADF attack**, plus MediaCongo's **Mandima health-zone figures consulted 16 November of 627 cases and 445 deaths (CFR 70.9%)**; Lwemba and Bafwasende total shutdowns driven by threats (7829), with **no resumption reported as of 23 November**; **Wapinda (Nord-Ubangi) described by local actors as abandoned, with no isolation unit and no treatment centre** (7945); a response team **pinned down in an Ituri maternity ward for about 48 hours, 21–23 November** (7789); pay arrears spreading — **Isiro treatment-centre dry strike from 21 November** (7868); contact tracing described as unworkable in ADF-affected areas (7618); intra-action review naming weak contact follow-up (7689); Cantine-Aloya aftermath (6973); terrain and supply-line delays against faster decentralised turnaround (8027). |
| `data/web_research/acceptance_summary.json` | **New:** death threats shutting **every health facility in Lwemba** (7537); **Mambasa civil society saying residents still hide the sick and patients reach the treatment centre late, which it links to a high zone fatality rate** (7794, 22 Nov); the **deputy head of the national response naming mistrust of the health system, alongside population movement, as a continuing brake on identifying cases and tracing contacts (19 Nov)** (7594); a WHO anthropologist's account of a family refusing disinfection, investigation and contact listing (7821); stigma toward safe-burial team members in Beni-Oicha (7767); a spoken-word campaign in Kisangani aimed explicitly at "hiding sick relatives at home" (7631). Standing: Butembo hospital beds ~20% occupied while the morgue exceeded 100% and sometimes 150% (7160); night-time clandestine burials in Butembo (7256); IRC survey — **85% say mistrust would keep them from seeking care**; the cited **WHO figure that 86% of Ebola deaths in North Kivu occur in communities**. **Counter-signals:** Ituri authorities crediting improved adherence (7052) and a Katwa clinician reporting residents "have stopped resisting" (7340). |
| `data/processed/README_bdbv2026_mobility_data.md` | Mobility mirror **unchanged** (manifest `checked_at` **2026-07-27T00:18:32Z**, review date 2026-09-17, "snapshot unchanged since `checked_at`"). Structural, not observational — supports the *where* of under-observation but cannot quantify a reporting rate. |

Applied external benchmarks are labelled where they appear (§3, §4, §5) and treated as uncertain. No
remembered or off-repo numbers are used.

**The material fact about this week's evidence base:** for the first time in this task's history a
**WHO-published, interval-bearing, recent, sub-nationally resolved institutional estimate of case
ascertainment** is in the repository — the 11 November Member State briefing deck's Imperial
College/INRB figure of **46% of infections detected (45–48%)** on data to 8 November. Every previous
round recorded that the only quantitative level estimate was a volunteer model and that the
institutional multiplier was months stale. That is no longer true, and it is the single largest driver
of this week's change.

---

## 2. Frame and anchor

**`anchor_date` = 2026-11-20** — the latest date on or before the cutoff on which the DRC series
reports cumulative confirmed cases **or** deaths. Verified directly against the CSV tail:

```
DRC,2026-11-14,11376,5568,3083,,,1681,
DRC,2026-11-15,11432,5593,3109,,,1681,
DRC,2026-11-16,11504,5630,3142,,,1743,
DRC,2026-11-17,11613,5678,3148,,,1743,
DRC,2026-11-18,11680,5715,3190,,,1722,
DRC,2026-11-19,11723,5752,3215,,,2079,
DRC,2026-11-20,11762,5775,3240,,,2036,
```

**Anchor values:** **11,762 cumulative confirmed cases** and **5,775 confirmed deaths**
(crude case fatality **49.10%**), from INSP situation report **N°190 for the reporting day of
20 November 2026** (39 new confirmed cases — Ituri 23, Nord-Kivu 15, Haut-Uélé 1 — and 23 confirmed
deaths = 17 community deaths + 6 deaths in treatment centres; 39 of 625 samples analysed positive,
6.2%). The series is four days behind the forecast date; nothing for 21–24 November is in it.

**Series-quality reconciliation — the narrative and the CSV, day by day.**

| Date | Sitrep | New confirmed cases | Community deaths | Intra-CTE deaths | Deaths of day | CSV cumulative |
|---|---|---|---|---|---|---|
| 15 Nov | N°185 | 56 | 18 | 7 | 25 | 11,432 / 5,593 |
| 16 Nov | N°186 | 72 | 20 | 19 | 39 | 11,504 / 5,630 |
| 17 Nov | N°187 | 109 | 34 | 14 | 48 | 11,613 / 5,678 |
| 18 Nov | N°188 | 67 | 24 | 13 | 37 | 11,680 / 5,715 |
| 19 Nov | N°189 | 43 | 22 | 15 | 37 | 11,723 / 5,752 |
| 20 Nov | N°190 | 39 | 17 | 6 | 23 | **11,762 / 5,775** |

Summation checks, all by hand:
* **Cases — exact, with no imputation.** 56 + 72 + 109 + 67 + 43 + 39 = **386**
  (56+72 = 128; +109 = 237; +67 = 304; +43 = 347; +39 = 386); 11,376 + 386 = **11,762**, the CSV
  anchor to the unit ✓.
* **Deaths — a 2-death gap, located precisely.** The narrative day-counts sum to
  25 + 39 + 48 + 37 + 37 + 23 = **209** (25+39 = 64; +48 = 112; +37 = 149; +37 = 186; +23 = 209),
  but the cumulative step is 5,775 − 5,568 = **207**. Day by day, 15, 17, 18, 19 and 20 November
  reconcile exactly; **16 November is the single discrepant day** — the narrative states 39 deaths
  (20 community + 19 intra-CTE) while the cumulative advances only 37 (5,593 → 5,630). The gap is
  **2 deaths (0.96% of the week's deaths, 0.03% of the anchor)** and I treat it as a
  sitrep-arithmetic artefact, not a signal. All percentages below that use the decomposition use
  the narrative's own 209-death denominator; using 207 instead moves the community share from
  64.59% to 65.22%, which is inside the noise I already carry.
* **Community / intra-CTE decomposition is complete for all six days.** Community
  18 + 20 + 34 + 24 + 22 + 17 = **135** (18+20 = 38; +34 = 72; +24 = 96; +22 = 118; +17 = 135).
  Intra-CTE 7 + 19 + 14 + 13 + 15 + 6 = **74** (7+19 = 26; +14 = 40; +13 = 53; +15 = 68; +6 = 74).
  135 + 74 = **209** ✓. Second consecutive week at 100% decomposability.
* **Laboratory stream.** On all six days the national daily positives (56, 72, 109, 67, 43, 39)
  reproduce the narrative's daily new-case counts exactly. The case series remains, in substance,
  the laboratory-positive series. This is the **first week of the outbreak with a complete six-of-six
  national laboratory record** at the anchor (last week only 5 of 7 days were covered).
* **No new same-date conflict.** The metadata's last `github_parser_conflict` is 6 November.

**Where in-repo sources disagree (rule: WHO / national institute over aggregators).**
* **Counts.** INSP reaches the anchor. **WHO external situation report 27 (data as of 15 November)**
  gives cumulative **11,432 / 5,593** — *identical* to the CSV for 15 November, and its week-46
  increments (442 cases, 239 deaths, 9–15 November) reproduce the CSV exactly: cases
  11,432 − 10,990 = **442** ✓, deaths 5,593 − 5,354 = **239** ✓. The independent-verification gap is
  **5 days** and the two sources agree to the unit for a third consecutive round.
* **Level benchmark — the authority ordering changed this week.** The **WHO Member State briefing
  deck of 11 November** (Imperial College WHO Collaborating Centre with INRB, data to 8 November,
  `confidence: high`) gives **46% of infections detected (45–48%)**. It now governs over the **WHO
  Secretariat's August "3 to 4 times larger"** (same institution, `confidence: high`, but data cut
  **12 August — 100 days before the anchor**, no interval, no method detail) and over **Africa CDC's
  30–40% detected / 3×** (`confidence: med`). The refreshed **epiforecasts** nowcast (data to
  18 November, two days before the anchor) implies **0.402–0.581 (60% CrI)** for infections, i.e. a
  centre of ≈**0.49**, consistent with the deck.
  **Two WHO figures now conflict** (0.25–0.33 in August against 0.46 in November). I resolve by
  recency and by method transparency in favour of the November figure, but keep the August reading
  alive in the lower tail (§4).
* **A real disagreement between the deck and the series.** The deck reports **10,100 observed
  cumulative cases** as of 8 November against the series' **10,990** for the same date — a shortfall
  of **890 (8.10%)**: 10,990 − 10,100 = 890; 10,990 × 0.0810 = 890.2 ✓. The deck's four named
  operational regions also sum to only 4,140 + 816 + 837 + 2,360 = **8,153**, so they do not cover the
  whole country. Its "observed" object is therefore not the series' confirmed-case total. Noted as
  instructed; it does **not** push the estimate down — read against the series' own numerator, the
  deck's infection estimate (10,100 / 0.46 = **21,957**; 0.46 × 21,957 = 10,100.2 ✓) implies
  10,990 / 21,957 = **50.05%** (21,957 × 0.5005 = 10,989.5 ✓), i.e. *more* optimistic than 46%.
  I use 0.46 at face value, which is the conservative choice.
* **Expected true CFR.** Six literature benchmarks still conflict (pooled 32.8% (25.8–40.2); EID
  adjusted 31.4% / 25.1%; Uganda 2007-08 25–36%; DRC 2012 34–58%; the funnel-plot preprint's observed
  provincial range 33.3–58.5%; and now MediaCongo's Mandima health-zone figure of 445/627 = **70.97%**
  consulted 16 November, at the extreme upper end). The epiforecasts posterior adds a seventh
  (0.46–0.58 at 60% CrI). None is WHO/MoH, so none takes authority precedence; triangulated in §3.
* **Community-death share — the three-way disagreement largely resolved, in the adverse direction
  for last week's reading but in the *corroborating* direction for the measurement.** INSP's own
  *confirmed*-death split gives **64.59%** over the anchor week and **61.89%** over two weeks; the
  **WHO press conference (AFP via Arab News, 18 Nov; CongoQuotidien, 20 Nov) says two-thirds of
  confirmed deaths occurred outside Ebola treatment centres**; Africa CDC says "over 65 percent" and
  MSF "nearly two-thirds". Only AP's "about one-third" (15 Nov) remains an outlier, and the repo's own
  record now says "the higher figure is now the one repeated". **INSP and WHO now agree**, which
  removes last week's damping penalty and makes the share a usable measurement rather than a contested
  one. The IRC-cited **WHO figure of 86%** for *all* North Kivu Ebola deaths remains the latent-share
  check, as does WHO's July finding that **92.3%** of 430 investigated confirmed deaths occurred in the
  community or before admission.
* **Contact-tracing coverage** remains unreconciled, never averaged: (a) share of *expected* contacts
  ever identified — 23% (Africa CDC, 6 Oct), ~7% (WHO 420,000-expectation, 25 Sep), 16% (AP, 21 Aug),
  none refreshed; (b) share of *listed* contacts seen (INSP **82.46%** over the anchor week);
  (c) *depth* of listing (**2.902** contacts per cumulative case this week, against WHO's own note of
  **13** and an operational target of 40–60); (d) share of cases arising **outside** monitored
  contacts — **80%+** (Africa CDC, 15 Nov, unchanged), against which INSP's own one-day Ituri
  measurement of **20 of 30 (66.7%)** on 16 November is the first in-repo national-institute figure for
  this quantity and is *less* adverse.
* **Cascade-denominator completeness.** Provinces transmitting alert data were **6, 6, 6, 7, 6, 6** of
  eight; Haut-Uélé's alert indicators are carried as zero on 19 and 20 November. All national cascade
  denominators below are therefore **floors**, but — unlike last week — the laboratory, alert and
  contact records each cover **all six** anchor-week days.
* **Headline-indicator defects persist, and are now externally attested.** Suspected-case counter
  frozen at **270 since 4 August**, suspected-death counter at **91 since 11 July**,
  suspects-under-investigation at **13,393 since 4 August**; 7–8 October cells still blank. Contagion
  Live (22 Nov), citing US CDC, states that **suspected cases and deaths are temporarily excluded from
  the official counts pending data standardisation and that the totals are expected to change** —
  single outlet, `confidence: low`, but it is the first external explanation of the frozen columns.
  North Kivu's **493 confirmed deaths "to be allocated"** are unchanged since 16 October: they are
  counted nationally, so this is a classification gap, not underreporting.

---

## 3. Shared CFR structure (input to both metrics)

**Observed at the anchor (2026-11-20).**

1. **Crude CFR:** 5,775 / 11,762. 11,762 × 0.49100 = 5,775.1 ⇒ **49.10%** (48.94% at the previous
   anchor). INSP's own narrative gives 49.1% ✓.
2. **Resolved-outcome CFR:** deaths 5,775, recoveries 3,240 ⇒ resolved **9,015**.
   9,015 × 0.64060 = 5,775.0 ⇒ **64.06%** (64.36% a week ago). Resolution completeness
   9,015 / 11,762 = **76.65%** (11,762 × 0.76645 = 9,015.0), up from 76.05%; cases with no recorded
   outcome 11,762 − 9,015 = **2,747 (23.35%)**.
3. **Increments since the previous anchor (6-day step, 14 Nov → 20 Nov):** cases 11,376 → 11,762 =
   **+386** (386/6 = **64.33/day**, against 65.14/day, **−1.2%**); deaths 5,568 → 5,775 = **+207**
   (207/6 = **34.50/day** against 35.00/day, **−1.4%**); deaths added per case added
   207 / 386 = **53.63%** (386 × 0.53627 = 207.0), against 53.73% a week ago. **Cases and deaths
   decelerated in almost exact proportion**, so the level ratio barely moved.
4. **Provincial and zone CFRs at the anchor (INSP tables, 20 November):** Ituri
   **8,028 / 3,791 = 47.22%** (8,028 × 0.47222 = 3,790.9); Nord-Kivu **3,055 / 1,708 = 55.91%**
   (3,055 × 0.55908 = 1,708.0), up from 55.59%; best-ascertained large zones
   **Bunia 2,141 / 772 = 36.06%** (2,141 × 0.36058 = 771.9), **Rwampara 1,244 / 468 = 37.62%**
   (1,244 × 0.37621 = 467.9), **Nizi 895 / 333 = 37.21%** (895 × 0.37207 = 333.0);
   at the other end **Katwa 703 / 442 = 62.87%** and **Butembo 361 / 219 = 60.66%**, with
   **Nyankunde 145 / 47 = 32.41%** the lowest large-ish zone. Ituri + Nord-Kivu = 11,083 of 11,762 =
   **94.23%** of the caseload; Ituri alone **68.25%** (INSP gives 68.3% ✓, WHO report 27 gives 68.9%
   at 15 November).

**Censoring-adjusted CFR among *reported* cases (φ_r).** Deaths resolve faster than recoveries, so
49.10% is biased low and 64.06% biased high. Dividing the anchor death count by the case count at
several lags (all case values from the CSV):

* 6-day lag: cases(14 Nov) = 11,376 ⇒ 11,376 × 0.50765 = 5,775.0 ⇒ **0.5076**
* 7-day lag: cases(13 Nov) = 11,316 ⇒ 11,316 × 0.51034 = 5,775.0 ⇒ **0.5103**
* 8-day lag: cases(12 Nov) = 11,254 ⇒ 11,254 × 0.51315 = 5,775.0 ⇒ **0.5132**
* 9-day lag: cases(11 Nov) = 11,197 ⇒ 11,197 × 0.51576 = 5,774.9 ⇒ **0.5158**
* **10-day lag: cases(10 Nov) = 11,114 ⇒ 11,114 × 0.51962 = 5,775.0 ⇒ 0.5196**
* **11-day lag: cases(9 Nov) = 11,042 ⇒ 11,042 × 0.52300 = 5,775.0 ⇒ 0.5230**
* 13-day lag: cases(7 Nov) = 10,920 ⇒ 10,920 × 0.52885 = 5,775.0 ⇒ **0.5288**
* 14-day lag: cases(6 Nov) = 10,878 ⇒ 10,878 × 0.53089 = 5,775.0 ⇒ **0.5309**

→ **φ_r ≈ 0.521 central** (midpoint of the 10- and 11-day lags, (0.5196 + 0.5230)/2 = 0.5213),
**defensible range [0.508, 0.531]** — up one thousandth from last week's 0.520, because cases and
deaths decelerated almost in step. **This is the allowance for deaths among recent cases that have not
yet occurred or been reported** — it is what keeps reporting delay from being read as underreporting.

**Expected/true CFR (φ_t) — labelled external benchmarks, all in-repo, all uncertain:** adjusted
**31.4% / 25.1%** (EID 2007 reanalysis); pooled **32.8% (25.8–40.2)**; historical bands **25–36%**
(Uganda 2007-08) and **34–58%** (DRC 2012); the funnel-plot preprint's observed provincial range
**33.3% – 58.5%** with Ituri at 38.3%; **Mandima at 70.97%** on data consulted 16 November (single
outlet, extreme); the best-ascertained in-repo subgroup, frontline health personnel, **unchanged** at
Africa CDC's **63 / 397 = 15.87%** (data of 25 October); and the **epiforecasts posterior CFR of
0.46–0.58 (60% CrI), 0.41–0.64 (90%)**.

Un-censoring the best-ascertained zone CFRs with the same factor that applies to the national series,
0.49100 / 0.521 = **0.942418** (call it 0.9424), gives **eventual** zone CFRs of

* Bunia 36.058 / 94.24 = **38.26%** (0.38262 × 0.9424 = 0.360580 ✓)
* Rwampara 37.621 / 94.24 = **39.92%** (0.39921 × 0.9424 = 0.376214 ✓)
* Nizi 37.207 / 94.24 = **39.48%** (0.39481 × 0.9424 = 0.372069 ✓)

Mean **(38.26 + 39.92 + 39.48)/3 = 117.66/3 = 39.22%**, against 39.09% last week — up 0.13 points.
These three zones are where ascertainment is best, so they remain a **floor** on φ_t for a national mix
that also contains Nord-Kivu at 55.91% crude (≈59.3% eventual), Katwa at 62.87% and Mandima at ~71%.
The health-worker cohort sits at 15.9%, so φ_t is not at the top of its band either.

**φ_t raised from 0.395 to 0.396; range held at 0.29–0.55.** The centre moves up only marginally
because (i) the best-ascertained-zone floor rose 39.09% → **39.22%**, (ii) Nord-Kivu's crude CFR rose
55.59% → **55.91%**, and (iii) the new Mandima figure (70.97%) sits far above the national mix. The
upper bound stays at 0.55 to accommodate the epiforecasts posterior. **Caveat, unchanged:** the model's
CFR posterior brackets the observed censoring-adjusted CFR of the reported series (0.521), i.e. the
model essentially *reproduces* the observed CFR rather than inferring a differentially missed mild
tail. It is therefore used only to set the upper bound, not to move the centre.

**Ratio of death- to case-reporting rates, r_D / r_C = φ_r / φ_t** (the censoring factor cancels,
because it applies to the reported and the true series alike):

| Reference for φ_t | Arithmetic | r_D / r_C |
|---|---|---|
| epiforecasts posterior CFR 60% upper 0.58 | 0.521 / 0.58 | **0.898** |
| epiforecasts posterior CFR 60% lower 0.46 | 0.521 / 0.46 | **1.133** |
| Historical upper (DRC 2012 band) 0.50 | 0.521 / 0.50 | **1.042** |
| Meta-analysis CI upper 0.402 | 0.521 / 0.402 | **1.296** |
| **Chosen φ_t 0.396** | 0.521 / 0.396 | **1.316** |
| Best-ascertained large zone (Bunia), crude-to-crude | 0.49100 / 0.36058 | **1.362** |
| Meta-analysis pooled point 0.328 | 0.521 / 0.328 | **1.588** |
| EID adjusted, pre-intervention 0.314 | 0.521 / 0.314 | **1.659** |
| Frontline-worker cohort (Africa CDC 25 Oct), crude-to-crude | 0.49100 / 0.15869 | **3.09** |

→ **r_D / r_C ≈ 1.316 central, 0.90–1.66 range** (1.316 last week; unchanged, because φ_r and φ_t both
moved by one thousandth). Direction: **deaths remain better ascertained than cases**, corroborated
institutionally by the WHO Secretariat's IHR EC assessment, which uses mortality rather than cases as
its growth indicator "given higher relative ascertainment of fatal outcomes". The ratio is deliberately
kept *below* the zone- and cohort-derived values because health workers and Bunia residents get earlier
and better care.

---

## 4. DRC — cases

**Level anchors (labelled external benchmarks, all in-repo).**

1. **WHO Member State briefing deck, 11 November 2026** (Imperial College WHO Collaborating Centre
   with INRB, data as of **8 November 2026**, `confidence: high`): **46% of infections detected
   (45–48%)** nationally ⇒ reporting_rate **0.450–0.480, point 0.46**. Sub-nationally: Greater Bunia
   **0.55 (0.52–0.57)**, Central Ituri **0.45 (0.39–0.51)**, Nord-Kivu **0.45 (0.43–0.47)**,
   Haut-Uélé/Nia-Nia **0.33 (0.29–0.36)**. **12 days** before the anchor.
2. **WHO Secretariat, second IHR EC meeting report**, `confidence: high`: "the true size of the
   epidemic is **3 to 4 times larger** than reflected by surveillance data" ⇒ reporting_rate
   **0.250–0.333**. Data cut 12 August, **100 days** before the anchor
   (12 Aug → 20 Nov = 19 + 30 + 31 + 20 = 100). **Not refreshed.**
3. **Africa CDC via AP/ABC News, 2 September**, `confidence: med`: "**three times**" ⇒ **0.333**.
4. **Africa CDC (Yap Boum) via AP, 21 August**, `confidence: med`: "only **30 to 40 percent** of cases
   have been detected" ⇒ **0.300–0.400**.
5. **Geographical, 26 October**, anonymous clinician, publisher-flagged unverified ⇒ **0.250–0.333**,
   very low weight.
6. **epiforecasts `BVDOutbreakSize`, REFRESHED**, stable summary retrieved 24 November, data as of
   **18 November 2026**: cumulative **infections** of **20,103–29,059 (60% CrI)** and
   **16,990–34,648 (90%)** against **11,680** laboratory-confirmed cases in the same data (the series'
   value for 18 November ✓). Inverting, by hand:
   * 11,680 / 20,103 = **0.5810** (20,103 × 0.5810 = 11,679.8 ✓)
   * 11,680 / 29,059 = **0.4019** (29,059 × 0.4019 = 11,678.8 ✓)
   * 11,680 / 16,990 = **0.6875** (16,990 × 0.6875 = 11,680.6 ✓)
   * 11,680 / 34,648 = **0.3371** (34,648 × 0.3371 = 11,679.8 ✓)
   ⇒ implied reporting rate **0.402–0.581 (60% CrI)**, **0.337–0.688 (90%)**; centre of the 60%
   interval (0.402 + 0.581)/2 = **0.4915**. Multipliers **1.72–2.49 (60%)**, **1.45–2.97 (90%)** — the
   page itself says "roughly 1.5–3.0 times".
   **Stability check:** last release (1 November data) gave a 60% CrI of 0.396–0.584, centre
   **0.490**. On the like-for-like 60%-interval centre the model moved **0.490 → 0.4915**, i.e. **not
   at all**. Last week's 8-point jump did not repeat.
   **New caveat:** the page states the joint fit **fails its convergence checks** (worst R-hat 1.12
   against 1.05, lowest bulk ESS 17 against 100) and that the estimates are provisional.

(1) and (6) now intersect on roughly **0.45–0.49**; (2), (3), (4) and (5) intersect on
**0.300–0.333**. The level evidence has split into a **stale pessimistic cluster** and a **fresh
optimistic cluster**, and the fresh cluster is the better-evidenced one.

**Weighting decision, stated explicitly.**
* **WHO Member State deck (0.46): weight 0.30.** It is WHO-published, `confidence: high`, modelled by
  a WHO Collaborating Centre with the national reference institute, interval-bearing, only 12 days
  behind the anchor, and internally coherent sub-nationally — its ascertainment ordering (Bunia 55% >
  Nord-Kivu/Central Ituri 45% > Haut-Uélé 33%) matches the CFR ordering in the INSP tables (Bunia
  36.1% crude CFR, the lowest of any large zone; Nord-Kivu 55.9%; Haut-Uélé thinly covered). Against a
  larger weight: its "observed cases" object differs from the series by 8.1%; it estimates
  *infections*, not case-definition cases; and it is one briefing slide with no published method.
* **epiforecasts (0.4915): weight 0.15, unchanged.** Now stable across two releases, two days behind
  the anchor, and consistent with the deck — but it is fitted to the same aggregate streams whose
  suspected-case input has been frozen since 4 August, its README states the code was LLM-drafted
  under human review, its denominator is infections, and **it now reports failing its own convergence
  checks**. The convergence failure is a reason not to raise the weight and a reason to widen the
  interval, not a reason to move the centre.
* **Stale institutional consensus (0.333): weight 0.55.** Still the majority weight, because it is the
  only reading with field corroboration (80% of cases arising outside surveillance, refreshed
  15 November) and because the WHO Secretariat has not withdrawn it.

**Signals pointing UP (better ascertainment), measured over the anchor week.**

| Signal | Arithmetic at the anchor week | Direction, magnitude |
|---|---|---|
| **A WHO institutional ascertainment estimate exists for the first time** | WHO Member State deck, 11 November: **46% of infections detected (45–48%)** on data to 8 November, with sub-national detail whose ordering matches the CFR ordering in the series | **Up, strong** — the single largest change of the round |
| **The model-based estimate stabilised and now agrees with the institutional one** | epiforecasts 60%-CrI centre **0.490 → 0.4915** across releases, against the deck's 0.46 | Up, moderate |
| **Record completeness at its best of the outbreak** | All six anchor days present in the series; the national **laboratory** record covers **6 of 6** days (5 of 7 last week); the **alert** record covers 6 of 6; the **contact** record covers 6 of 6; all 209 narrative deaths decomposed | **Up, moderate** |
| **Alert verification and suspect investigation complete on every day** | Verified **24,909 of 24,909 = 100%** on all six days (99.87% last week); validated suspects investigated **2,959 of 2,959 = 100%** (99.84%). Alerts 2,755+4,232+4,258+4,495+4,565+4,604 = **24,909** (2,755+4,232 = 6,987; +4,258 = 11,245; +4,495 = 15,740; +4,565 = 20,305; +4,604 = 24,909); validated 368+529+444+527+518+573 = **2,959** (368+529 = 897; +444 = 1,341; +527 = 1,868; +518 = 2,386; +573 = 2,959) | Up, moderate — the never-tested-suspect channel is shut in the reporting provinces |
| **Alert volume rose again** | **24,909 / 6 = 4,151.5 per day** against 3,893.6 (**+6.6%**) | Up, small |
| **Transfer of validated suspects stabilised** | Transferred 162+263+245+271+283+292 = **1,516 of 2,959 = 51.23%** (2,959 × 0.5123 = 1,515.9), against **50.51%** last week (162+263 = 425; +245 = 670; +271 = 941; +283 = 1,224; +292 = 1,516) | Up, small — last week's sharp fall did not continue |
| **Last week's contact collapse reversed — it was delay, not loss** | Contacts under follow-up **25,864 (14 Nov) → 35,559 (15 Nov)**, +9,695 in a day, and **Ituri 5,298 (14 Nov) → 16,073 (20 Nov)**. The 23.5% one-day loss I penalised last week was a transmission/reporting artefact | **Up, moderate (a correction to the prior)** |
| **Independent weekly corroboration exact for a third round** | **WHO external situation report 27, data as of 15 November**: cumulative 11,432 / 5,593 and week-46 increments 442 / 239, all reproducing the CSV to the unit. Gap to the anchor **5 days** | Up, moderate (model risk stays reduced) |
| **INSP's own case-origin measure is less adverse than Africa CDC's** | **16 November: 10 of Ituri's 30 new confirmed cases were known contacts ⇒ 20 of 30 (66.7%) outside the contact lists**, against Africa CDC's 80%+ | Up, small — one province, one day, but it is the first national-institute figure for this quantity |
| **National safe-burial coverage claim** | CongoQuotidien (20 Nov) from the 15 November joint partner statement: **about 90% of deaths now receive safe burials**; laboratories two → more than twenty; nearly 2,000 beds across 104 centres | Up, small (no denominator, no as-of date) |
| **Decentralised testing turnaround** | WHO via Newsweek (data to 17 Nov): local testing in Mongbwalu now returns results in under an hour; Ituri ran **all 15 of its laboratories (100%)** with **no samples left in progress** on 20 November | Up, small (capacity, not coverage) |

**Signals pointing DOWN (worse ascertainment).**

| Signal | Arithmetic / value at or near the anchor | Direction, magnitude |
|---|---|---|
| **Positivity ticked back up; the series low was not held** | Samples 435+488+668+643+753+625 = **3,612** over six days = **602.0/day** against 578.4 (**+4.1%**); positives 56+72+109+67+43+39 = **386**; positivity **386 / 3,612 = 10.69%** (3,612 × 0.10687 = 386.0), against **10.41%**. Samples per confirmed case 3,612 / 386 = **9.36**, against 9.61 (**−2.6%**). The national series reads 16.05 → 13.78 → 16.06 → 13.71 → 10.41 → **10.69%** | **Flat-to-slightly-down** — the favourable configuration is held but no longer improving |
| **Validation rate of alerts fell again** | Validated **2,959 of 24,909 = 11.88%** (24,909 × 0.1188 = 2,959.2), against **12.55%** | Ambiguous — read as a *wider* net rather than weaker triage, because positivity is roughly flat on higher volume |
| **Contact listing depth fell another 7%** | Mean contacts under follow-up (35,559+35,570+33,019+32,524+29,891+35,643)/6 = 202,206/6 = **33,701.0** against cumulative cases at mid-week (17 Nov) 11,613 ⇒ **2.902 per case** (11,613 × 2.902 = 33,701.0); last week 3.120. Fall **−7.0%** (3.120 × 0.930 = 2.902) | **Down, moderate** — still far below WHO's own note of 13 per case and the 40–60 operational target |
| **Follow-up of listed contacts flat at a poor level and highly volatile** | Seen/under-follow-up 30,243/35,559 (15 Nov, 85.1%), 29,015/35,570 (16, 81.6%), 27,278/33,019 (17, 82.6%), 25,756/32,524 (18, 79.2%), 25,501/29,891 (19, 85.3%), 28,945/35,643 (20, 81.2%). Week total **166,738 / 202,206 = 82.46%** (202,206 × 0.8246 = 166,739), against **82.27%**; Nord-Kivu as low as **70.7%** on 18 November | Flat — neither up nor down materially |
| **The case-origin measure is unchanged at its adverse level** | **Africa CDC, 15 November: 80% of new cases detected outside health surveillance / ">80% arising outside contact lists"**, against the ≥95%-from-known-contacts benchmark; the IHR EC's own figures are starker (only ~20% of cases identified through contact follow-up, ~40% ever linked to a chain) | **Down, strong (standing)** |
| **A territory-wide inventory of closed health structures** | **Mambasa-Centre (Ituri): 7 of 17 health centres closed** (Molokayi, Banane, Bandisende, Pede, Nduye, Malembi, Bongupanda) and **four private posts stopped**; **Juhudi at PK 51 burned**; **Bafwakoa closed after an ADF attack**; **every health facility in Lwemba shut by death threats from 16 November, with no resumption as of 23 November**; **Bafwasende interrupted for more than three weeks**; **Wapinda (Nord-Ubangi) described as having no isolation unit and no treatment centre** | **Down, strong** — the most concrete detection-outage inventory of the outbreak, and unlike earlier rounds it carries counts |
| **Responder security and pay deteriorated further** | A response team **pinned down in an Ituri maternity ward for ~48 hours (21–23 Nov)**; **Isiro treatment-centre dry strike from 21 November** and Mambasa community health workers unpaid; a **dry strike prevented the swabbing of a body intercepted at Pk25 Koteli (Bas-Uélé, 20 Nov)**; the Tchomia strike continued through the week | Down, moderate |
| **Cascade denominators remain partial** | Provinces transmitting **6, 6, 6, 7, 6, 6** of eight; **Haut-Uélé's alert indicators carried as zero on 19 and 20 November**; Ituri's risk-communication completeness **10 of 28 health zones (36%)** on 20 November; Nord-Ubangi/Bas-Uélé laboratory backlogs with an "absolute necessity" for a second platform | Down, moderate |
| **Care-seeking barriers restated by the response's own leadership** | **Deputy head of the national response, 19 November: mistrust of the health system complicates identifying cases and tracing contacts**; Mambasa civil society (22 Nov): **residents still hide the sick and patients reach the treatment centre late**; a family refusing disinfection, investigation and contact listing (WHO anthropologist); standing IRC survey — **85% say mistrust would keep them from seeking care** | **Down, moderate-to-strong** |
| **Detection footprint narrowed** | **48 of 68 affected health zones (70.6%)** reported a confirmed case in weeks 44–46, against **51 of 67 (76.1%)** in the previous WHO report | Ambiguous — read as mildly *down* for ascertainment breadth (fewer affected zones are currently registering cases) while acknowledging it also reflects genuine local control |
| **Prolonged undetected circulation, restated** | AP, 15 November: when the outbreak was announced in mid-May, **43 deaths had already been recorded** | Down (historical, affects the cumulative denominator) |
| **Analysis-base defects persist, now with an external explanation** | Suspected-case counter frozen at **270 since 4 August**, suspected-death counter at **91 since 11 July**; 7–8 October cells blank; **Contagion Live/US CDC (22 Nov): suspected cases and deaths temporarily excluded pending data standardisation, totals expected to change** | Down (documentation / comparability) |

**Counter-signals noted and given low weight.** Ituri provincial authorities credit "greater community
adherence"; a Katwa clinician reports residents "have stopped resisting"; Sud-Ubangi has completed
48 days without a positive case. All are characterisations or local case-count statements, not
measured ascertainment indicators.

**Signals the permitted evidence does not let me assess.** No serosurvey of the affected population
exists anywhere in the repo for this outbreak, so "true cases" means *true symptomatic infections
meeting the case definition*, not true infections. No capture–recapture or line-list-completeness study
for the 2026 outbreak exists in the repo. No in-repo source quantifies the population or caseload
denied detection by the Mambasa/Lwemba/Bafwasende/Wapinda closures, the Isiro or Tchomia strikes, or
the Nord-Ubangi laboratory constraint. No share-of-expected-contacts figure was refreshed. The WHO
deck gives no death-ascertainment figure, so it constrains only the case side.

**Chosen distribution — DRC cases `reporting_rate`:** median **0.399**, 50% CI **[0.336, 0.460]**,
90% CI **[0.262, 0.566]** → factor median **2.51×**, 90% **1.77×–3.82×**.

*Construction, by hand.*

* **Base — three-way weighted blend.**
  0.30 × 0.46 + 0.15 × 0.4915 + 0.55 × 0.333
  = 0.138000 + 0.073725 + 0.183150 = **0.394875**.
  (0.30 × 0.46 = 0.138; 0.15 × 0.4915 = 0.0737250; 0.55 × 0.333 = 0.18315; sum 0.394875.)
  Last week's base was 0.85 × 0.333 + 0.15 × 0.481 = **0.35520**. The entire movement,
  **+0.0397**, is the arrival of the WHO Member State deck plus the switch to the like-for-like
  60%-CrI centre for epiforecasts; the stale institutional inputs did not move.
* **Detection-side term, cumulative.** Running total was **+0.004** (−0.009, +0.008, +0.005 in the
  three preceding rounds). This week the favourable side is record completeness (6 of 6 days on every
  cascade stream), 100% verification, 100% suspect investigation, alert volume **+6.6%**, transfer
  **50.51% → 51.23%**, the exact third WHO weekly check, INSP's own less-adverse Ituri case-origin
  measure, and the reversal of last week's contact collapse; the adverse side is positivity
  **10.41% → 10.69%** with samples per case **9.61 → 9.36**, validation **12.55% → 11.88%**, listing
  depth **−7.0%**, a narrowed 21-day detection footprint (76.1% → 70.6% of affected zones), and — for
  the first time with counts — a **territory-wide inventory of closed health structures**
  (7 of 17 in Mambasa-Centre, four private posts, two burned/abandoned centres, Lwemba shut entirely,
  Bafwasende >3 weeks, Wapinda without any isolation or treatment capacity) together with new
  security and pay shocks. **I score this week at exactly 0.000** and carry the cumulative term
  unchanged at **+0.004**. Scoring it at zero is a judgement that the completeness and cascade gains
  are offset by the first *quantified* inventory of places where detection cannot happen at all.
* **Result.** 0.394875 + 0.004 = **0.398875 ⇒ 0.399** (factor 1/0.399 = 2.5063 ⇒ **2.51×**).

The median therefore moves **up by 0.040**, of which **+0.0397** is the new institutional benchmark and
**0.000** is this week's field indicators. A reader who rejected the WHO deck and kept last week's
construction would sit at 0.85 × 0.333 + 0.15 × 0.4915 + 0.004 = 0.283050 + 0.073725 + 0.004 =
**0.3608** (2.77×); one who adopted the deck at face value would sit at 0.46 + 0.004 = **0.464**
(2.16×). Those two readings sit at about the **lo30** and **hi55** of the distribution below, which is
the intended correspondence.

*Intervals.* The 50% interval **[0.336, 0.460]** runs from just above the 3× consensus point (0.333,
which lands at about the 24th percentile) to the WHO deck's point (0.46, at the 75th). The **90%
interval is [0.262, 0.566]**, absolute width **0.304** against 0.306 last week but relative width
**0.304/0.399 = 0.762** against 0.852 — narrower in relative terms, on (i) a WHO-published
interval-bearing institutional estimate replacing a 100-day-old multiplier with no interval, (ii) two
independent quantitative estimates that now *agree* (0.46 and 0.4915) where they disagreed by a factor
of 1.4 last week, (iii) a third consecutive exact WHO weekly check, and (iv) the first complete
six-of-six anchor-week record on every cascade stream. It is not narrowed further because the deck's
stated 45–48% band is a model credible interval that excludes structural uncertainty (infections vs
case-definition cases, an "observed" denominator 8.1% below the series), because epiforecasts now
reports failing its convergence checks, and because the August WHO triangulation has not been
withdrawn. The lower tail reaches **0.262 (3.82×)**, which keeps the WHO 3× reading comfortably inside
and the 4× reading (0.250) just outside the 5th percentile — deliberate, because a fresher WHO product
now contradicts it. The upper tail reaches **0.566 (1.77×)**, accommodating the epiforecasts 60% upper
(0.581) approximately and the deck's upper (0.48) comfortably; it stops short of the model's own
90% upper (0.688) because that figure is for infections and no field measure supports it.

*Distribution shape, so the ladder is reproducible.* A two-sided lognormal about the median 0.399 with
left scale σ_L = ln(0.399/0.262)/1.6449 = 0.420766/1.6449 = **0.25580** and right scale
σ_R = ln(0.566/0.399)/1.6449 = 0.349541/1.6449 = **0.21250**, evaluated at the standard normal
quantiles z = 0.1257, 0.2533, 0.3853, 0.5244, 0.6745, 0.8416, 1.0364, 1.2816, 1.6449. Worked examples:
lo50 = 0.399 × exp(−0.6745 × 0.25580) = 0.399 × exp(−0.172537) = 0.399 × 0.841530 = **0.336**;
hi50 = 0.399 × exp(0.6745 × 0.21250) = 0.399 × exp(0.143331) = 0.399 × 1.154119 = **0.460**;
hi80 = 0.399 × exp(1.2816 × 0.21250) = 0.399 × exp(0.272340) = 0.399 × 1.313039 = **0.524**.

**Implied true cumulative cases (context only):** 11,762 / 0.399 = **≈29,480**
(0.399 × 29,479 = 11,762.1); 50%: 25,570–35,010 (0.460 × 25,570 = 11,762.2;
0.336 × 35,006 = 11,762.0); 90%: 20,780–44,890 (0.566 × 20,781 = 11,762.0;
0.262 × 44,893 = 11,762.0).

---

## 5. DRC — deaths

| Signal | Arithmetic / value | Direction, magnitude |
|---|---|---|
| **Community-death share rose back to the external level, on a complete week** | INSP daily community/total confirmed deaths, 15–20 Nov: 18/25, 20/39, 34/48, 24/37, 22/37, 17/23 ⇒ **135 / 209 = 64.59%** (209 × 0.64593 = 135.0), against **59.59%**. Two-week INSP: (146+135)/(245+209) = **281 / 454 = 61.89%** (454 × 0.61894 = 281.0). All 209 deaths decomposed | **Down, moderate** — mechanically the largest adverse death-side movement of the week |
| **…and WHO now corroborates it, resolving last week's three-way dispute** | **WHO press conference via AFP/Arab News (18 Nov) and CongoQuotidien (20 Nov): two-thirds of confirmed deaths occurred outside Ebola treatment centres.** Africa CDC ">65%", MSF "nearly two-thirds". Only AP's "about one-third" dissents, and the repo's own record says "the higher figure is now the one repeated". Substituting WHO's 0.6667 for INSP's 0.6459 at unchanged capture moves the funnel's central branch only **0.4270 → 0.4195 (−0.0075)** | **Neutral on level, strongly stabilising on measurement** — last week's −0.021 damping penalty for external disagreement is no longer warranted |
| **Post-mortem swab coverage of alerted deaths rose on comparable days** | Days with a plausible (non-residual) swab total. **Ituri 15–17 Nov:** alerts 88+122+103 = **313**, swabs 64+85+69 = **218** ⇒ **69.65%** (313 × 0.6965 = 218.0), against 56.24% / 66.11% last week. **Nord-Kivu 15, 16, 17, 20 Nov:** alerts 77+78+95+67 = **317**, swabs 47+53+75+59 = **234** ⇒ **73.82%** (317 × 0.7382 = 234.0), against 77.95% on two days. **Combined: 452 of 630 = 71.75%** (630 × 0.7175 = 452.0), against last week's comparable **68.86%** ⇒ ratio **×1.042** | **Up, moderate** |
| **…but three Ituri and two Nord-Kivu days report only residual end-of-day swab counts** | Ituri 18, 19, 20 Nov report "11 bodies swabbed", "10 bodies being swabbed" and "**eight bodies being swabbed at the end of the day**" against 88, 74 and 87 alerts; Nord-Kivu 18 and 19 Nov report "five bodies swabbed" and "two bodies being swabbed" against 84 and 67 alerts. Taken as totals, all-days coverage is Ituri **247/562 = 43.95%**, Nord-Kivu **241/468 = 51.50%**, combined **488/1,030 = 47.38%** ⇒ ratio **×0.783** on last week's comparable 60.49%. INSP's own wording marks these as end-of-day residuals, and a body swabbed the next day is reporting *delay*, which is out of scope here | **Uncertainty, large** — it is the difference between a 4% rise and a 22% fall in measured capture |
| **Burial realisation deteriorated in Ituri, and that measure is not a residual** | Ituri burials/alerts over all six days: (71+92+66+71+49+56) / (88+122+103+88+74+87) = **405 / 562 = 72.06%** (562 × 0.7206 = 405.0), against about 85% on last week's comparable pair. Daily realisation 80.7%, 75%, 64%, 80.7%, 66.2%, 68% | **Down, moderate** — genuine, and the reason the adverse capture convention is set at ×0.90 rather than at 1.00 |
| **Named, countable failures of the burial/swab chain** | **Body of a 14-year-old intercepted at Apinaka (19 Nov) with no swab taken**; a body immobilised all day at Mudzi Bala under family refusal (16 Nov); **two bodies buried by their families without securing at Musienene (15 Nov)**; three bodies not swabbed at Kalunguta and Vuhovi (15 Nov); **a positive body snatched by force from the safe-burial team at Musienene (18 Nov)**; three bodies left unsecured and two neither secured nor swabbed at Mutwanga and Vuhovi (20 Nov); a burial refused at Rungu (17 Nov); **Tshopo carried out one burial from four alerts (19 Nov)** and five swabs from 14 death alerts (16 Nov); a **dry strike prevented the swabbing of a body intercepted at Pk25 Koteli, Bas-Uélé (20 Nov)**; no intercepted body was swabbed at any North Kivu, South Kivu, Tshopo, Haut-Uélé or Bas-Uélé crossing on 19 November | **Down, strong** — these are permanent-loss channels, individually small but recurring daily |
| **The near-complete-capture leg is again not earned — but is better specified than last week** | Nord-Kivu patients cared for in ordinary health establishments **outside** the treatment/transit network: **263 of 577 (45.6%) on 17 Nov, 279 of 638 (43.7%) on 18 Nov, 243 of 604 (40.2%) on 19 Nov, 240 of 599 (40.1%) on 20 Nov**. Crucially the splits given show only **8 of 279** and **5 of 243** of those outside were *confirmed* — the rest suspected. Mambasa holds patients in non-specialised centres for want of beds | **Down, moderate** — but less adverse than last week's undifferentiated reading: confirmed cases are now mostly inside the network, while the suspected ones held outside are exactly those at risk of dying unconfirmed |
| **An external national burial-coverage figure, favourable** | CongoQuotidien (20 Nov) from the 15 November joint partner statement: **about 90% of deaths now receive safe burials**. No denominator and no as-of date, and the same article puts community deaths at two-thirds of confirmed deaths, so it is coverage of *known* deaths, not of all deaths | Up, small |
| **Death-alert share of the alert stream flat** | Death alerts 129+159+125+163+128+194 = **898** of 24,909 (**3.61%**), against 683 of 19,468 (3.51%) | Flat |
| **External benchmark on the latent community share, unchanged** | The IRC release of 21 October cites **a WHO figure that 86% of Ebola deaths in North Kivu occur in communities**. WHO's own July investigation of 430 confirmed deaths found **397 (92.3%)** occurred in the community or before admission | **Down, moderate** — both sit well above the funnel's observed 64.6%, which is why the funnel's latent s lands at 0.82–0.85 |
| **Standing structural evidence, unchanged** | National *suspected deaths* frozen at **91 since 11 July**, with Contagion Live/US CDC now stating they are excluded pending standardisation; the **Mongbwalu / CECA-20 record review** found **45 community deaths (26 + 19) never notified at all**, "indicating substantial under-ascertainment of community deaths"; the **Bankoko (Bunia)** cluster of 26 deaths explicitly not confirmed by health authorities; Butembo's night-time clandestine burials and its morgue running over 100% while hospital beds sat at ~20% | Down — unchanged |
| **Deaths and cases decelerated in step** | Deaths/day **35.00 → 34.50 (−1.4%)** against cases/day **65.14 → 64.33 (−1.2%)**; deaths added per case added **53.73% → 53.63%** | Neutral — φ_r essentially unchanged at 0.521 |
| **CFR structure (§3)** | r_D / r_C ≈ **1.316** (0.90–1.66); WHO's own IHR EC assessment treats deaths as the **more reliably ascertained** stream | Deaths better ascertained than cases, moderately |

**Bottom-up funnel, recalibrated to the observed 64.59% community share.** Let s = true share of deaths
occurring outside designated treatment/transit centres, c = capture there, capture inside = 0.95. Then
r_D = s·c + 0.95(1−s), and the *observed* share outside, s·c / r_D, must equal **0.64593**.

*Last week's implied parameters, re-derived from last week's chosen point* (r_D = 0.446, observed share
0.5959):
s·c = 0.5959 × 0.446 = **0.265771**; 0.95(1−s) = 0.4041 × 0.446 = **0.180229**
⇒ 1−s = 0.180229 / 0.95 = 0.189715 ⇒ **s = 0.810285**, **c = 0.265771 / 0.810285 = 0.327992**
(check 0.810285 × 0.327992 = 0.265770; 0.265770 + 0.180229 = 0.445999 ≈ 0.446 ✓).

*Capture-change conventions this week*, with the reasoning stated:
* **×1.042** — combined all-alert swab coverage on days with a plausible swab total:
  **71.75%** this week against **68.86%** on last week's comparable convention
  (71.75 / 68.86 = 1.0420). This is the best-supported reading.
* **×0.90** — adverse convention. It is *not* set at the mechanical all-days ratio of **0.783**
  (47.38 / 60.49), because that treats INSP's explicitly labelled end-of-day residual swab counts as
  daily totals, and a body swabbed the following day is delay, not permanent loss. It is set below 1.00
  because Ituri's **burial-realisation** rate — which is *not* a residual — fell from about 85% to
  **72.06%**, and because five of the twelve province-days carry no usable swab total at all.
* **×1.00** — flat, the midpoint convention.

Branches on the one-week share (0.64593). From s·c / [0.95(1−s)] = 0.64593 / 0.35407 = **1.82433**
(0.35407 × 1.82433 = 0.645930 ✓) ⇒ s·c = 0.95 × 1.82433 (1−s) = **1.733114 (1−s)**:

* **(b) c × 0.90 = 0.295193:** s = 1.733114 / (0.295193 + 1.733114) = 1.733114 / 2.028307 =
  **0.854463**; r_D = 0.295193 × 0.854463 + 0.95 × 0.145537 = 0.252231 + 0.138260 = **0.3905**
  (check 0.252231 / 0.390491 = 0.6459 ✓).
* **(d) c × 1.00 = 0.327992:** s = 1.733114 / 2.061106 = **0.840866**;
  r_D = 0.327992 × 0.840866 + 0.95 × 0.159134 = 0.275798 + 0.151177 = **0.4270**
  (check 0.275798 / 0.426975 = 0.6459 ✓).
* **(c) c × 1.042 = 0.341768:** s = 1.733114 / 2.074882 = **0.835283**;
  r_D = 0.341768 × 0.835283 + 0.95 × 0.164717 = 0.285473 + 0.156481 = **0.4420**
  (check 0.285473 / 0.441954 = 0.6459 ✓).

**Damping the one-week share with the two-week share (61.89%).** Then
s·c / [0.95(1−s)] = 0.61894 / 0.38106 = **1.62425** (0.38106 × 1.62425 = 0.618899 ✓)
⇒ s·c = 0.95 × 1.62425 (1−s) = **1.543038 (1−s)**:

* **(b″)** c = 0.295193 ⇒ s = 1.543038 / 1.838231 = **0.839417**;
  r_D = 0.247790 + 0.152554 = **0.4003** (check 0.247790 / 0.400344 = 0.6189 ✓)
* **(d″)** c = 0.327992 ⇒ s = 1.543038 / 1.871030 = **0.824703**;
  r_D = 0.270497 + 0.166532 = **0.4370** (check 0.270497 / 0.437029 = 0.6189 ✓)
* **(c″)** c = 0.341768 ⇒ s = 1.543038 / 1.884806 = **0.818680**;
  r_D = 0.279798 + 0.172254 = **0.4521** (check 0.279798 / 0.452052 = 0.6189 ✓)

**Combining the branches by convention, not by count** (as in previous rounds, so that no convention is
out-voted by having more branches):

| Convention | Branches | Mean |
|---|---|---|
| Adverse capture (×0.90) | (b) 0.3905, (b″) 0.4003 | **0.3954** |
| Flat capture (×1.00) | (d) 0.4270, (d″) 0.4370 | **0.4320** |
| Measured clean-day capture (×1.042) | (c) 0.4420, (c″) 0.4521 | **0.44705** |

→ equal weight across the three conventions: (0.3954 + 0.4320 + 0.44705)/3 = 1.27445/3 = **0.4248**.
All branches imply **s ≈ 0.82–0.85** and **c ≈ 0.30–0.34** — community-leg capture of about a third,
consistent with combined all-alert swab coverage of 70–74% times a materially incomplete *alerting* of
community deaths, and with the WHO-cited **86%** latent North Kivu community share and WHO's July
finding that **92.3%** of investigated confirmed deaths occurred in the community or before admission.

**Note on the funnel's direction this week.** Measured swab coverage rose (worth about +0.015 on its
own, branch (c) 0.4420 against last week's chosen 0.446 being nearly flat while the share moved), but
the community share's rise from 59.59% to 64.59% more than cancels it, so the funnel central falls
**0.4403 → 0.4248**.

**Chosen distribution — DRC deaths `reporting_rate`:** median **0.463**, 50% CI **[0.390, 0.549]**,
90% CI **[0.305, 0.700]** → factor median **2.16×**, 90% **1.43×–3.28×**.

*Construction, by hand.* Two independent constructions, as in previous rounds:

* **CFR link:** r_D = (φ_r / φ_t) × r_C = 1.3156 × 0.399 = **0.5249**
  (1.3156 × 0.4 = 0.526240; less 1.3156 × 0.001 = 0.0013156 ⇒ 0.5249244).
* **Funnel, convention-weighted:** **0.4248**.
* **Equal blend:** (0.5249 + 0.4248)/2 = 0.9497/2 = **0.47485**.
* **Community-leg adjustment, −0.012** (last week −0.010). The funnel's inside-capture assumption of
  0.95 is again **not** earned: Nord-Kivu held **40.1–45.6%** of its hospitalised patients outside
  treatment and transit centres across the anchor week; Ituri's burial realisation fell to **72.06%**;
  five of twelve province-days carry no usable swab total; and the week supplied a daily drumbeat of
  named permanent-loss events (Apinaka unswabbed, Musienene snatched and family-buried, Mutwanga and
  Vuhovi unsecured, Tshopo one burial from four alerts, the Koteli strike, no intercepted body swabbed
  at five provinces' crossings on 19 November). Against that, the external claim that ~90% of deaths
  receive safe burials and the fact that WHO now *agrees* with INSP's community share argue the other
  way. I score the net at **−0.012**, slightly larger than last week because the inside-capture leg is
  measurably weaker and because the Mambasa/Lwemba/Bafwasende/Wapinda structural gaps are places where
  a death cannot be alerted at all. I did **not** also apply last week's **−0.021**-equivalent damping
  for external disagreement on the community share, because that disagreement has now resolved in
  INSP's favour.
* **Result.** 0.47485 − 0.012 = **0.46285 ⇒ 0.463** (factor 1/0.463 = 2.1598 ⇒ **2.16×**).

Why the median rose 0.017 despite the funnel falling 0.016: the CFR link rose **0.4726 → 0.5249**
(+0.052) because r_C rose 0.040 at an essentially unchanged φ_r/φ_t, and that outweighs the funnel's
fall and the larger community-leg penalty.

The chosen median implies r_D / r_C = 0.463 / 0.399 = **1.1604** (0.399 × 1.1604 = 0.463000), i.e. an
implied φ_t of 0.521 / 1.1604 = **0.4489** (0.4489 × 1.1604 = 0.520871 ≈ 0.521 ✓). That sits **above**
the pooled meta-analytic CI upper (0.402) and above the best-ascertained-zone eventual floor (0.392),
but comfortably inside the DRC-2012 band (0.34–0.58) and inside the epiforecasts posterior CFR 60%
interval (0.46–0.58, just below its lower bound). **I flag this as the round's chief coherence strain,
and it is worse than last week's (implied φ_t 0.4186).** Its direction: if the pooled meta-analytic CFR
is the better guide to φ_t, the chosen pair under-states deaths' relative ascertainment and the death
median belongs nearer **0.52** — which is between hi30 and hi40 below.

*Intervals.* 90% width **0.395** in absolute terms (0.700 − 0.305), relative width
0.395 / 0.463 = **0.853**, against **0.845** last week — i.e. slightly wider, and deliberately wider
than the case metric's 0.762. The widening rests on four traceable things: (i) **the two constructions
now differ by 0.1001** (0.5249 vs 0.4248) against 0.0323 last week, which is the largest divergence of
the series; (ii) **the capture measurement depends on which days are usable** — the clean-day and
all-days conventions give 71.75% and 47.38%, a span that would move the funnel between roughly 0.447
and 0.36; (iii) the inside-capture assumption of 0.95 is contradicted by 40%+ of Nord-Kivu's
hospitalised patients sitting outside the network; (iv) no in-repo source estimates death ascertainment
directly — the WHO deck covers cases only. What keeps it from being wider: the anchor week is complete,
all 209 narrative deaths are decomposed, WHO report 27 reproduces the death count to the unit, and
INSP's community share is now independently corroborated by WHO. The 50% interval **[0.390, 0.549]**
contains every funnel branch (0.3905–0.4521) and the CFR link (0.5249). The lower tail reaches
**0.305**, accommodating a world in which the Mongbwalu/CECA-20 never-notified deaths, the Butembo
clandestine burials, the Bankoko cluster and the WHO-cited 86%/92.3% latent community shares are
typical of the periphery; the upper tail reaches **0.700**, accommodating the external "90% of deaths
receive safe burials" claim combined with only a modest never-alerted fraction.

*Distribution shape, so the ladder is reproducible.* A two-sided lognormal about the median 0.463 with
σ_L = ln(0.463/0.305)/1.6449 = 0.417517/1.6449 = **0.25383** and
σ_R = ln(0.700/0.463)/1.6449 = 0.413455/1.6449 = **0.25136**, at the same z-grid. Worked examples:
lo50 = 0.463 × exp(−0.6745 × 0.25383) = 0.463 × exp(−0.171191) = 0.463 × 0.842662 = **0.390**;
hi50 = 0.463 × exp(0.6745 × 0.25136) = 0.463 × exp(0.169570) = 0.463 × 1.184796 = **0.549**;
hi90 = 0.463 × exp(1.6449 × 0.25136) = 0.463 × exp(0.413528) = 0.463 × 1.512142 = **0.700**.

**Implied true cumulative deaths (context only):** 5,775 / 0.463 = **≈12,470**
(0.463 × 12,473 = 5,775.0); 50%: 10,520–14,810 (0.549 × 10,519 = 5,774.9;
0.390 × 14,808 = 5,775.1); 90%: 8,250–18,930 (0.700 × 8,250 = 5,775.0;
0.305 × 18,934 = 5,774.9).

---

## 6. Why the two metrics differ

**Deaths remain better ascertained than cases (r_D 0.463 > r_C 0.399, ratio 1.160), but the gap
narrowed sharply this week, and the narrowing is earned from the evidence.**

* **Mechanism.** Deaths are discrete, visible events that trigger a dedicated pillar: across the two
  epicentre provinces **71.75%** of alerted deaths were swabbed on the days with a usable total
  (73.82% in Nord-Kivu), **35.41%** of confirmed deaths occurred inside treatment centres where
  capture is near-complete, and the death-alert stream is where **64.59%** of confirmed deaths are
  found. Mild and moderate survivors, by contrast, never present: at the anchor only **3,240
  recoveries** against **5,775 deaths** among 11,762 reported cases, with **2,747 cases (23.35%)**
  carrying no recorded outcome at all.
* **Quantified by the elevated apparent CFR.** Crude **49.10%** / censoring-adjusted **52.1%** against
  **36.06%** in Bunia, **37.62%** in Rwampara and **37.21%** in Nizi (un-censored: 38.26%, 39.92%,
  39.48%), and against the labelled **32.8% (25.8–40.2)** pooled, **31.4% / 25.1%**
  under-ascertainment-adjusted and **25–36% / 34–58%** historical benchmarks ⇒ r_D/r_C ≈ **1.316**
  before the funnel pulls the chosen value to **1.160**.
* **Independently endorsed in direction.** The WHO Secretariat's IHR EC assessment uses mortality
  rather than cases as its growth indicator precisely because of "higher relative ascertainment of
  fatal outcomes", and its mortality-based Rt (1.55) exceeds its case-based Rt (1.24).
* **Why the gap narrowed, 1.242 → 1.160.** Entirely the case side. The new WHO Member State deck puts
  case ascertainment at 46%, materially above anything the field indicators had supported, while the
  death side's only direct construction (the funnel) *fell* on a rising community-death share. Nothing
  in this week's evidence says deaths are less well ascertained relative to cases than before; the case
  side simply gained a benchmark the death side does not have. **That asymmetry — one metric with a
  fresh institutional estimate, the other without — is the main reason the death interval is wider
  than the case interval this week** (relative 90% widths 0.853 vs 0.762).
* **Bounded on both sides.** The ratio is held far below the zone-derived value (1.362) and the
  frontline-worker value (3.09), because those subgroups get earlier and better care, and it is bounded
  below by the epiforecasts posterior CFR, which — by bracketing the observed CFR — would imply a ratio
  of about **0.90–1.13**. The documented late-presentation pathway (Mambasa's civil society reporting
  that patients arrive late and that residents hide the sick; Butembo's empty beds and over-full
  morgue) is a further reason not to push the ratio higher: part of the excess CFR is real mortality
  caused by patients arriving at an irreversible stage, not missed mild cases.

**Joint coherence check.** Implied true crude CFR at the anchor = 12,473 / 29,479 = **42.31%**
(29,479 × 0.42310 = 12,473.6); un-censoring with the same factor used for the reported series
(0.49100 / 0.521 = 0.9424) gives an eventual true CFR of 42.31 / 94.24 = **44.90%**.
At the 50% bounds: (r_C 0.336, r_D 0.390) → 14,808 / 35,006 = 42.30% crude ≈ **44.89%** eventual;
(0.460, 0.549) → 10,519 / 25,570 = 41.14% ≈ **43.66%**. At the joint extremes: (0.262, 0.305) →
18,934 / 44,893 = 42.18% ≈ **44.76%**; (0.566, 0.700) → 8,250 / 20,781 = 39.70% ≈ **42.13%**.
Every combination sits in a **42.1–44.9%** eventual band — inside the labelled 34–58% DRC-2012 band,
inside the 25–71% span of in-repo zone observations, below the epiforecasts posterior CFR 60%-CrI
lower (0.46), but **above** the pooled meta-analytic CI upper (40.2%) by 2–5 points. Last week the same
check gave 40.9–43.2%. The drift up is the direct arithmetic consequence of raising the case reporting
rate while the death funnel fell, and it is the strain flagged in §5.

---

## 7. Implied corrected totals (context only — the CSV reports rates and factors)

| Metric | Reported at anchor (2026-11-20) | Implied true (median) | 50% interval | 90% interval |
|---|---|---|---|---|
| cases | 11,762 | ≈29,480 | 25,570 – 35,010 | 20,780 – 44,890 |
| deaths | 5,775 | ≈12,470 | 10,520 – 14,810 | 8,250 – 18,930 |

---

## 8. Change versus the 2026-11-17 prior, and how the prior fared

**Prior (2026-11-17, anchor 2026-11-14):** cases median **0.359**, 50% [0.315, 0.411], 90%
[0.236, 0.542]; deaths median **0.446**, 50% [0.379, 0.523], 90% [0.295, 0.672]. Same DRC-only,
19-quantile schema, so the files are directly comparable.

**How the prior's reasoning held up.**
* **The prior's uncertainty #2 — "the institutional multiplier is now 94 days stale … nothing
  published since has restated a multiplier" — was resolved, and against the prior's own level.** A
  WHO Member State briefing deck of 11 November, surfaced this round, gives **46% of infections
  detected (45–48%)** from the Imperial College WHO Collaborating Centre with INRB. The prior's case
  median of 0.359 sits well below it. This is the single reason the case median moves 0.040 this week.
* **The prior's scepticism about epiforecasts' volatility was vindicated in the useful direction.** It
  declined to raise the model's weight after an 8-point one-release jump. The model then **did not move
  again** (60%-CrI centre 0.490 → 0.4915) — but it also now reports **failing its convergence checks**,
  which justifies keeping the weight at 15% rather than raising it.
* **The prior over-read the 23.5% one-day contact collapse as partly permanent.** Contacts under
  follow-up recovered **25,864 → 35,559** the very next day, and Ituri recovered **5,298 → 16,073** by
  the anchor. It was reporting/transmission delay, which is out of scope for this task. I have treated
  the reversal as a favourable correction.
* **The prior was right that the 59.59% community-death share was a low outlier.** It wrote that "the
  INSP one-week number moved and the external level did not" and damped accordingly. The share came
  back to **64.59%**, and **WHO's own press conference now puts it at two-thirds** — so the prior's
  damping was correctly signed, and the damping term is no longer needed.
* **The prior's bet that positivity would keep falling did not pay.** Positivity ticked back up
  **10.41% → 10.69%** and samples per case fell **9.61 → 9.36**. The prior's +0.005 detection-side
  credit for that leg is not repeated; this week's detection term is 0.000.
* **The prior's chief coherence strain (implied true eventual CFR ~41.9% against a pooled CI upper of
  40.2%) worsened to ~44.9%.** It is now a 4.7-point overshoot and I flag it more prominently, with
  its direction and the death median it would imply (≈0.52).
* **The prior's "named but unquantified outages" finally got counts.** Mambasa-Centre **7 of 17 health
  centres closed** plus four private posts, Lwemba shut entirely, Bafwasende >3 weeks, Wapinda with no
  isolation unit or treatment centre.

**What I changed, and why.**
* **Cases 0.359 → 0.399.** Base **0.35520 → 0.394875**, the whole move being the arrival of the WHO
  Member State deck (weight 0.30 at 0.46) and the switch to the like-for-like 60%-CrI centre for
  epiforecasts (weight 0.15 at 0.4915), with the stale institutional consensus retained at weight 0.55
  on 0.333. Cumulative detection-side adjustment held at **+0.004** (this week's increment scored
  **0.000**: record completeness, 100% verification and investigation, +6.6% alerts and the contact
  recovery against positivity ticking up, listing depth −7.0%, a narrowed 21-day footprint and the
  first *counted* inventory of closed health structures).
* **Case 90% interval [0.236, 0.542] → [0.262, 0.566]**, absolute width 0.306 → 0.304, relative width
  0.852 → **0.762** (narrower, on a WHO interval-bearing estimate, two now-agreeing quantitative
  estimates, a third exact weekly check and a complete six-of-six anchor-week record).
* **Deaths 0.446 → 0.463.** Equal blend of the CFR link (**0.5249**, up from 0.4726 purely because
  r_C rose) and the convention-weighted funnel (**0.4248**, down from 0.4403 because the community
  share rose 59.59% → 64.59%) = 0.47485, less a **−0.012** community-leg adjustment (from −0.010).
* **Death 90% interval [0.295, 0.672] → [0.305, 0.700]**, absolute width 0.371 → **0.395**, relative
  width 0.845 → **0.853** — wider, on the 0.100 gap between the two constructions, the clean-day
  vs all-days capture span, the 40%+ of Nord-Kivu patients outside the network, and the absence of any
  direct institutional estimate of death ascertainment.
* **Funnel capture conventions respecified.** Last week's "including/excluding one anomalous day" pair
  is replaced by **×0.90 / ×1.00 / ×1.042**, because this week five of twelve province-days carry
  end-of-day residual swab counts rather than totals. The adverse convention is set at ×0.90 rather
  than the mechanical ×0.783 because residual reporting is delay, and above 1.00 would ignore Ituri's
  genuine burial-realisation fall to 72.06%.
* **φ_r 0.520 → 0.521; φ_t 0.395 → 0.396**, range held at 0.29–0.55. **r_D/r_C 1.316 as the
  reference, 1.160 as implied by the chosen pair** (implied φ_t 0.4489).
* **Anchor advanced** 2026-11-14 → **2026-11-20** (11,376 / 5,568 → 11,762 / 5,775), a six-day step
  with no missing days and a complete death decomposition apart from a located 2-death
  sitrep-arithmetic gap on 16 November.

---

## 9. Main uncertainties

1. **The round turns on one briefing slide.** The WHO Member State deck's 46% (45–48%) is a single
   slide in a governing-bodies information session, with no published method, and its "observed
   cumulative cases" (10,100 at 8 November) is 8.1% below the series for the same date. I gave it
   weight 0.30; weight 0 returns a case median of **0.361**, weight 1.0 gives **0.464**.
2. **Two WHO figures now contradict each other** — "3 to 4 times larger" (12 August, no interval) and
   "46% of infections detected" (8 November, 45–48%). I resolved by recency; a reader who resolved by
   taking the Secretariat's formal IHR report as authoritative would sit near 0.30.
3. **Both quantitative estimates are of *infections*, not case-definition cases.** Since cases are a
   subset of infections, 0.46 and 0.4915 are arguably *floors* for the quantity I am forecasting, which
   would push the case median higher still. I did not apply that adjustment because no in-repo source
   quantifies the asymptomatic or sub-case-definition fraction for BDBV, and because the field
   indicators point the other way.
4. **epiforecasts now reports failing its own convergence checks** (worst R-hat 1.12, lowest bulk ESS
   17, with the exports fit worse). Its implied ascertainment is stable release-on-release, but the
   fit is provisional by the authors' own statement.
5. **The implied true eventual CFR (~44.9%, 42.1–44.9% across combinations) sits 2–5 points above the
   pooled meta-analytic CI upper of 40.2%.** If that pooled figure is the better guide to φ_t, the
   chosen pair under-states deaths' relative ascertainment and the death median belongs nearer 0.52.
   This is the round's largest internal tension and it worsened from last week.
6. **The capture estimate depends on which province-days are usable.** Three Ituri and two Nord-Kivu
   days report end-of-day residual swab counts; treating them as totals moves combined coverage from
   71.75% to 47.38% and the funnel from about 0.447 to about 0.36. My ×0.90/×1.00/×1.042 conventions
   are a judgement about reporting style, not a measurement.
7. **The community-death share is the funnel's dominant input and it moved 5 points in a week**
   (59.59% → 64.59%), with the two-week figure at 61.89% and WHO at two-thirds. The agreement between
   INSP and WHO is new and welcome, but the week-on-week volatility is not resolved.
8. **Backlog versus permanent loss.** Last week's 7,964-contact collapse proved to be delay. The
   >1,000 Cantine-Aloya contacts and three untraced confirmed cases may likewise be partly recovered;
   no in-repo source says whether any have been.
9. **Named outages now have counts but no denominators.** Mambasa-Centre 7 of 17 centres, four private
   posts, Juhudi burned, Bafwakoa closed, Lwemba shut, Bafwasende >3 weeks, Wapinda without isolation
   or treatment capacity, Isiro on dry strike from 21 November. No source gives the population or
   caseload denied detection.
10. **Cascade denominators are 6-day and partial.** Provinces transmitting moved 6–7 of eight, with
    Haut-Uélé's alert indicators carried as zero on 19 and 20 November and Ituri's risk-communication
    completeness at 36%. Every national percentage is a floor.
11. **The funnel is recursively calibrated.** Each week's s and c are re-derived from the *previous*
    week's chosen r_D, so the funnel inherits last week's level. Part of this week's funnel movement is
    that inheritance rather than new information.
12. **Whether "true size of the epidemic" means cases or cases-and-deaths.** The August WHO statement
    is read here as **cases**; its own remark about "higher relative ascertainment of fatal outcomes"
    supports that. The November deck is explicitly about infections detected and says nothing about
    deaths, so the death side rests entirely on the funnel and the CFR link.
13. **φ_r (censoring adjustment).** The 10-to-11-day death-lag choice is coarse; φ_r anywhere in
    [0.508, 0.531] is defensible, which moves r_D/r_C between ~1.28 and ~1.34 at φ_t = 0.396 and hence
    the CFR-linked death level between ~0.512 and ~0.535.
14. **No serology anywhere in the repo for this outbreak.** "True cases" therefore means *true
    symptomatic infections meeting the case definition*.
15. **Count harmonisation.** The suspected-case and suspected-death columns have been frozen since
    4 August and 11 July, and Contagion Live/US CDC (22 November, single outlet, low confidence) states
    they are excluded pending data standardisation with totals expected to change. Nord-Kivu's 493
    "to be allocated" deaths are a classification gap, not underreporting, but they show the line list
    is not fully resolved.
16. **The anchor is four days behind the forecast date.** Nothing for 21–24 November is in the series.
    This does not bias the nowcast (which is keyed to the anchor), but the news layer runs to
    23 November while the operational layer stops at 20 November.
17. **Mobility layers are structural, not observational.** The mirror is unchanged since 2026-07-27.
    They support the *where* of under-observation but cannot quantify a reporting rate.

---

## 10. Self-check performed

* **Range:** `reporting_rate` ∈ (0,1] on both metrics (0.262–0.700); `underreporting_rate` ∈ [0,1)
  (0.300–0.738); `underreporting_factor` ≥ 1 (1.43–3.82). ✔
* **Cross-quantity coherence** — same distribution under monotone transforms, bounds swapped, checked
  on the median and every one of the 18 bounds per metric:
  * **Cases.** 1 − 0.399 = 0.601 ✔; `underreporting_rate` lo90 = 1 − `reporting_rate` hi90 =
    1 − 0.566 = 0.434 ✔; 1 − 0.524 = 0.476, 1 − 0.497 = 0.503, 1 − 0.477 = 0.523, 1 − 0.460 = 0.540,
    1 − 0.446 = 0.554, 1 − 0.433 = 0.567, 1 − 0.421 = 0.579, 1 − 0.410 = 0.590, 1 − 0.386 = 0.614,
    1 − 0.374 = 0.626, 1 − 0.362 = 0.638, 1 − 0.349 = 0.651, 1 − 0.336 = 0.664, 1 − 0.322 = 0.678,
    1 − 0.306 = 0.694, 1 − 0.287 = 0.713, 1 − 0.262 = 0.738 ✔.
    Factors: 1/0.566 = 1.7668→1.77, 1/0.524 = 1.9084→1.91, 1/0.497 = 2.0121→2.01,
    1/0.477 = 2.0964→2.10, 1/0.460 = 2.1739→2.17, 1/0.446 = 2.2422→2.24, 1/0.433 = 2.3095→2.31,
    1/0.421 = 2.3753→2.38, 1/0.410 = 2.4390→2.44, 1/0.399 = 2.5063→2.51, 1/0.386 = 2.5907→2.59,
    1/0.374 = 2.6738→2.67, 1/0.362 = 2.7624→2.76, 1/0.349 = 2.8653→2.87, 1/0.336 = 2.9762→2.98,
    1/0.322 = 3.1056→3.11, 1/0.306 = 3.2680→3.27, 1/0.287 = 3.4843→3.48, 1/0.262 = 3.8168→3.82 ✔.
  * **Deaths.** 1 − 0.463 = 0.537 ✔; 1 − 0.700 = 0.300, 1 − 0.639 = 0.361, 1 − 0.601 = 0.399,
    1 − 0.572 = 0.428, 1 − 0.549 = 0.451, 1 − 0.528 = 0.472, 1 − 0.510 = 0.490, 1 − 0.493 = 0.507,
    1 − 0.478 = 0.522, 1 − 0.448 = 0.552, 1 − 0.434 = 0.566, 1 − 0.420 = 0.580, 1 − 0.405 = 0.595,
    1 − 0.390 = 0.610, 1 − 0.374 = 0.626, 1 − 0.356 = 0.644, 1 − 0.334 = 0.666, 1 − 0.305 = 0.695 ✔.
    Factors: 1/0.700 = 1.4286→1.43, 1/0.639 = 1.5649→1.56, 1/0.601 = 1.6639→1.66,
    1/0.572 = 1.7483→1.75, 1/0.549 = 1.8215→1.82, 1/0.528 = 1.8939→1.89, 1/0.510 = 1.9608→1.96,
    1/0.493 = 2.0284→2.03, 1/0.478 = 2.0921→2.09, 1/0.463 = 2.1598→2.16, 1/0.448 = 2.2321→2.23,
    1/0.434 = 2.3041→2.30, 1/0.420 = 2.3810→2.38, 1/0.405 = 2.4691→2.47, 1/0.390 = 2.5641→2.56,
    1/0.374 = 2.6738→2.67, 1/0.356 = 2.8090→2.81, 1/0.334 = 2.9940→2.99, 1/0.305 = 3.2787→3.28 ✔.
  (All within 3-dp / 2-dp rounding; the upper tail of `reporting_rate` is the lower tail of the other
  two quantities, as required.)
* **Ordering** `lo90 ≤ lo80 ≤ … ≤ lo10 ≤ median ≤ hi10 ≤ … ≤ hi90` verified row by row on all 6 rows. ✔
* **Case/death difference justified from the evidence** (§3, §5, §6): r_D/r_C = 1.160 at the median,
  derived from φ_r/φ_t and cross-checked against the funnel, the swab-coverage data on both
  conventions, the community-death share (INSP 64.59%, WHO two-thirds, Africa CDC >65%, MSF ~two-
  thirds) and the WHO-cited 86% North Kivu community-death figure; the narrowing of the gap is
  attributed explicitly to the case side gaining an institutional benchmark the death side lacks. ✔
* **6 rows** (3 quantities × 2 metrics), `country` = `DRC`, `anchor_date` = 2026-11-20 on every row;
  header exactly
  `forecast_date,anchor_date,country,metric,quantity,lo90,lo80,lo70,lo60,lo50,lo40,lo30,lo20,lo10,median,hi10,hi20,hi30,hi40,hi50,hi60,hi70,hi80,hi90`;
  rates to 3 dp, factors to 2 dp; **no** `horizon` / `days_from_anchor` columns. ✔
* **Every current-outbreak figure traces to a file listed in §1**, and every CSV value traces to the
  construction in §4 and §5 (base blend, detection-side term, funnel branches, convention weighting,
  community-leg adjustment, and the stated two-sided lognormal shape parameters). All arithmetic done
  by hand and shown; **no scripts or code were run**. ✔
