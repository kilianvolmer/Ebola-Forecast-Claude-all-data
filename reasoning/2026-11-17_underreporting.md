# Present-state underreporting nowcast — 2026 Bundibugyo virus disease outbreak, **DR Congo only**

**forecast_date:** 2026-11-17 (pipeline runtime contract)
**Information cutoff (shared issue time):** 2026-11-17T00:00:00Z
**Output:** `/home/user/Ebola-Forecast-Claude-all-data/forecasts/underreporting/2026-11-17.csv`
**Prior (in-repo, revisited and scored, not copied):**
`reasoning/2026-11-10_underreporting.md` + `forecasts/underreporting/2026-11-10.csv`
(no `prior_forecasts/` mount this run)

This is a **present-state nowcast keyed to `anchor_date`** of the *permanent* undercount — the share of
true BDBV cases (by symptom onset) and true BDBV deaths (by date of death) up to `anchor_date` that is
**never** reported as a confirmed case / confirmed death, *including* reports that arrive after the
anchor. Reports still pending are **not** underreporting here; reporting delay is the separate
late-reporting task. It is **not** a +1..+4 forecast of counts, regime or spillover, and it has **no**
horizon columns. `country` = `DRC`; Uganda, Kenya, Nigeria, France and Germany are out of scope.

All arithmetic below was done by hand and is shown. No scripts or code were run. Operational
biological, laboratory or clinical-protocol detail in any source was deliberately not read into this
analysis; only population-level surveillance quantities (counts, coverage shares, completeness rates)
are used. Where a source mixes safe public-health context with operational detail — for example this
week's laboratory-supply, assay and treatment notes — only the high-level surveillance-capacity
finding is carried forward and the operational portions are ignored.

---

## 1. Sources actually read this run (all in-repo)

| File | Used for |
|---|---|
| `data/processed/DRC_numerical_data_daily.csv` | DRC daily cumulative confirmed cases / deaths / recoveries / suspects. Series now runs to **2026-11-14 (11,376 / 5,568)**; recoveries **3,083**, suspects in isolation **1,681**. **Seven new dated rows, 8–14 November, with no gaps** — the first complete anchor week in three rounds. The 7–8 October case/death cells remain blank. Suspected-case column still frozen at 2026-08-04 (270), suspected-death column at 2026-07-11 (91), suspects-under-investigation at 2026-08-04 (13,393). |
| `data/processed/DRC_numerical_data_daily_metadata.json` | Provenance (INRB-UMIE/BDBV2026-Data mirror of INSP sitreps). GitHub series `latest_date` **2026-11-14** for cases (11,376), deaths (5,568), recoveries (3,083) and suspects in isolation (1,681); `insp_fallback` recorded for 2026-11-14 (SitRep **N°184**) supplying only the three still-frozen columns. **No new `github_parser_conflict` after 2026-11-06** — the last recorded conflict is still 6 November (cases 10,878 GitHub vs 10,879 parser; GitHub retained), and the 30 October death conflict stays resolved at **5,058** (GitHub over the parser's 5,372). The defective 7–8 October parser records ("4"/"2") remain. |
| `data/spread-summaries/spread_summary.json` | DRC national record (line 1178) with INSP daily narratives **N°178–N°184 (8–14 November)**, each giving the day's new confirmed cases by province and the community / intra-CTE split of confirmed deaths; and **WHO external situation report 25, data as of 7 November 2026** (+388 confirmed cases and +197 confirmed deaths since report 24, cumulative 10,920 / 5,323, CFR 48.7%, 67 affected health zones and 247 health areas in eight provinces, **51 of 67 zones (76.1%) with a confirmed case in the most recent 21 days**, 18 Oct – 7 Nov). Provincial records Ituri (2351), Nord-Kivu (7035); zone records Bunia (5020), Rwampara (4062), Nizi (10015), Katwa (8601). |
| `data/npi-summaries/npi_summary.json` | National alert cascade 10–14 November (line 1028); national contact listing/follow-up 8–14 November and **WHO's weekly contact aggregate for 1–7 November** (2270); national and provincial laboratory throughput and positivity 8, 9, 12, 13, 14 November (4361); Ituri safe-burial alerts, burials and post-mortem swab counts 8–14 November (3338); North Kivu safe-burial alerts, burials and swabs 9–14 November (16496); Tshopo safe-burial collapse 8–9 November (22214); Haut-Uélé burials and swabs (23600); case-holding admissions/occupancy (6845); IPC ring opening (10350, 15693); point-of-entry traveller volumes (8901); IPC scorecards (17673, 21916); risk communication (18456, 19286, 22817); logistics (7793). |
| `data/context-summaries/context_summary.json` | Contact-follow-up record 13–14 November with the explicit **non-comparability warning** and the one-day loss of **7,964 contacts (23.5%)** driven by Ituri falling **11,510 → 5,298 (−54%)** (6011, 38702); burial/swab records for 13–14 November including **North Kivu's community / health-establishment / treatment-centre split** (15485, 16888); **Bas-Uélé (Buta): 22 post-mortem swabs but no safe burial at all, attributed to a complete gap of burial teams, "weak upward reporting of community-death alerts" and weak community engagement** (34586); Haut-Uélé burials blocked by community resistance with a body left unswabbed (32070); **North Kivu patients held outside treatment/transit centres: 227 of 554 (41.0%) on 13 November and 153 of 482 (31.7%) on 14 November** (30053, 14831); **Nord-Ubangi: Yakoma laboratory non-operational, 51 samples blocked, no sample taken** (9180); national positivity 12.8% (13 Nov) and 9.5% (14 Nov) with provincial detail (39938); reporting-completeness caveats, including that the national sample totals of 485 and 634 cover only the laboratories that transmitted (34443); insecurity and threats at Bafwasende, Kabondo, Mangobo (35693, 39320); Butuhe point of control non-functional ~7 weeks (39489); an escaped Rungu case replaced in a non-standards-compliant structure (31061); the standing **Mongbwalu/CECA-20 retrospective record review — 45 community deaths (26 + 19) never notified, "indicating substantial under-ascertainment of community deaths"** (4009); the long-running harmonisation/reconciliation record (4777). |
| `data/pharma-summaries/pharma_summary.json` | Case management at the anchor week: admissions/discharges, discharges against medical advice, absconding, the suspension of response activities at Bafwasende and the Buta standardised centre (1227); the long-running isolation/occupancy record (2565); frontline-provider meals and provincial admission detail. |
| `data/web_research/flexible_summary.json` | **The web-research layer DID refresh this run** (many `date_accessed` = 2026-11-17). **epiforecasts `BVDOutbreakSize` refreshed** (line 1067): stable rendered summary retrieved 17 November 2026, **data as of 1 November 2026, last updated 6 November 2026** — cumulative infections to date **20,118–24,013 (30% CrI)**, 18,036–26,620 (60%), **15,569–32,374 (90%)**, against **10,532 laboratory-confirmed cases in the same data**; CFR posterior **0.49–0.55 (30%)**, 0.46–0.58 (60%), **0.40–0.63 (90%)**; latest R 0.97–1.09 (30%), latest growth rate −0.002 to 0.006/day. **WHO Secretariat IHR EC "3 to 4 times larger"** (5402, `confidence: high`, assessment period 17 May – 12 Aug) with mortality treated as the more reliable growth indicator "given higher relative ascertainment of fatal outcomes", and the companion contact-tracing record (5428): ~80% follow-up of listed contacts, **13 listed contacts per case**, only ~20% of cases identified through contact follow-up and ~40% ever linked to a transmission chain. Pooled BDBV CFR **32.8% (25.8–40.2)** (6646, 869); **EID 2007 reanalysis** (7495): adjusted CFR **31.4% / 25.1%** and **case under-ascertainment ~15% (2.7–31.7%)** in that historical outbreak. **New this round:** Research Square preprint 13 Nov (11090) — health-zone funnel-plot analysis of 64 zones to 3 October giving zone-summed CFR **33.3% (South Kivu) to 58.5% (North Kivu, 56.1–60.8)** with **Ituri 38.3% (37.1–39.5)**; Research Square preprint 10 Nov (11061) — surveillance under epidemic load to 31 August, alert volume +81%/30 days with alert-investigation coverage falling (OR 0.50), contact follow-up improving (OR 1.55), laboratory throughput rising (IRR 1.56), positivity falling in Ituri but rising in North Kivu, and testing volume **not** independently explaining short-term case counts; Viruses 6 Oct (11033) cautioning that reported CFRs are vulnerable to outcome delay, incomplete ascertainment and reclassification. |
| `data/web_research/other_findings_summary.json` | Burden-gap record **unchanged** (`end_date` **2026-10-26**, line 363): WHO 2–4×, Africa CDC "30 to 40 percent detected" / "three times", Geographical (26 Oct) anonymous-clinician 3–4× flagged unverified. **New:** community-death-share discrepancy record (5553, `end_date` 2026-11-16) — AP (15 Nov) "about one-third" of deaths in the community; **Al Jazeera and L'Economiste Maghrebin (15–16 Nov) attributing to Africa CDC "over 65 percent"**; **MSF (12 Nov) "nearly two-thirds … in the past month"**; flagged, not resolved. National-toll discrepancy record (5478) listing 11,376 / 5,568 as of 14 November (Outlook India, 16 Nov). |
| `data/web_research/effectiveness_summary.json` | Contact-tracing-coverage record (549, `end_date` 2026-11-01): **~80% of cases arising outside monitored contacts** against an Africa CDC benchmark of ≥95% from known contacts. **New:** six-month record (7256, `end_date` 2026-11-16) — AP via ABC/Medical Xpress and Al Jazeera, **Africa CDC 80% of new cases detected outside health surveillance**, Al Jazeera **">80% outside contact lists" and ">65% of deaths in the community"**, plus the note that **43 deaths had already been recorded when the outbreak was announced in mid-May**; **Cantine-Aloya record (6915, `end_date` 2026-11-16) — attack in Beni territory, three health facilities looted and burned, >1,000 listed contacts cannot be found and three confirmed cases untraced; WHO has verified 81 attacks on health structures**; MSF six-month verdict (7026) — surveillance teams chronically understaffed, some community agents without phone or internet to send alerts, ambulances idle for want of fuel, a significant share of deaths still in communities without prior medical care; response scale-up metrics (7082) — **more than two dozen laboratories handling 500–600 samples a day, ~2,000 beds across 109 transit and treatment centres, 400–500 new cases weekly**; Mambasa capacity (6978); Djugu/Irumu road and bridge collapse 8–9 November (6947); Butembo/Katwa strike over two months' arrears (7200); MSF's single-source claim that nearly three-quarters of Beni patients were infected in a health facility (7053). |
| `data/web_research/acceptance_summary.json` | **New:** Butembo health zone, 5 November (7161) — **hospital bed occupancy ~20% against ~60% before the outbreak while morgue occupancy exceeded 100% and sometimes reached 150% because bodies are brought in from the community**; night-time clandestine burials in Butembo (7256); Lolwa health centre burned 8 November (6976); Mataba: fear keeping residents from facilities, 9 November (7190); home isolation impractical for people who must go out to earn (7102); IRC's 84 documented rumours including "patients taken to treatment centres never return alive" (7077); Beni treatment-centre attack 6 November (7397); Oicha hostility (7303). **Counter-signals:** Ituri authorities crediting improved adherence for the November fall in cases (7053) and a Katwa clinician reporting residents "have stopped resisting" with daily cases falling from ~15 to 2–3 (7340). Standing: IRC survey of 21 October — **85% say mistrust would keep them from seeking care**, and the cited **WHO figure that 86% of Ebola deaths in North Kivu occur in communities**. |
| `data/processed/README_bdbv2026_mobility_data.md` | Mobility mirror unchanged (manifest `checked_at` **2026-07-27T00:18:32Z**, review date 2026-09-17, "snapshot unchanged since `checked_at`"). Structural, not observational — supports the *where* of under-observation but cannot quantify a reporting rate. |

Applied external benchmarks are labelled where they appear (§3, §4, §5) and treated as uncertain. No
remembered or off-repo numbers are used.

**Material fact about the evidence base this week:** unlike the previous two rounds, **the
web-research layer refreshed**, and with it the **only quantitative, interval-bearing level estimate
in the repository** — the epiforecasts nowcast — moved from a 20 October data cut to a **1 November**
data cut. No *institutional* multiplier was refreshed: the WHO 3–4× triangulation still has a data cut
of 12 August, now **94 days** before the anchor.

---

## 2. Frame and anchor

**`anchor_date` = 2026-11-14** — the latest date on or before the cutoff on which the DRC series
reports cumulative confirmed cases **or** deaths. Verified directly against the CSV tail:

```
DRC,2026-11-07,10920,5323,2940,,,1010,
DRC,2026-11-08,10990,5354,2951,,,966,
DRC,2026-11-09,11042,5387,2990,,,651,
DRC,2026-11-10,11114,5433,3031,,,981,
DRC,2026-11-11,11197,5471,3045,,,1676,
DRC,2026-11-12,11254,5505,3054,,,1538,
DRC,2026-11-13,11316,5532,3069,,,1055,
DRC,2026-11-14,11376,5568,3083,,,1681,
```

**Anchor values:** **11,376 cumulative confirmed cases** and **5,568 confirmed deaths**
(crude case fatality **48.94%**), from INSP situation report **N°184 for the reporting day of
14 November 2026** (60 new confirmed cases — Ituri 28, North Kivu 25, Tshopo 5, Haut-Uélé 2 — and
36 confirmed deaths = 14 community deaths confirmed by post-mortem swab + 22 deaths in treatment
centres; 60 of 634 samples analysed positive, 9.5%). The series is three days behind the forecast
date; nothing for 15–17 November is in the repo.

**Series-quality reconciliation — the narrative and the CSV, day by day.**

| Date | Sitrep | New confirmed cases | Community deaths | Intra-CTE deaths | Deaths of day | CSV cumulative |
|---|---|---|---|---|---|---|
| 8 Nov | N°178 | 70 | 22 | 9 | 31 | 10,990 / 5,354 |
| 9 Nov | N°179 | 52 | 19 | 14 | 33 | 11,042 / 5,387 |
| 10 Nov | N°180 | 72 | 30 | 16 | 46 | 11,114 / 5,433 |
| 11 Nov | N°181 | 83 | 28 | 10 | 38 | 11,197 / 5,471 |
| 12 Nov | N°182 | 57 | 19 | 15 | 34 | 11,254 / 5,505 |
| 13 Nov | N°183 | 62 | 14 | 13 | 27 | 11,316 / 5,532 |
| 14 Nov | N°184 | 60 | 14 | 22 | 36 | **11,376 / 5,568** |

Summation checks, all by hand:
* **Cases — exact, with no imputation.** 70 + 52 + 72 + 83 + 57 + 62 + 60 = **456**;
  10,920 + 456 = **11,376**, the CSV anchor to the unit. (70+52 = 122; +72 = 194; +83 = 277;
  +57 = 334; +62 = 396; +60 = 456.)
* **Deaths — exact.** 31 + 33 + 46 + 38 + 34 + 27 + 36 = **245**; 5,323 + 245 = **5,568** ✓.
  (31+33 = 64; +46 = 110; +38 = 148; +34 = 182; +27 = 209; +36 = 245.)
* **Community / intra-CTE decomposition is complete for all seven days.** Community
  22 + 19 + 30 + 28 + 19 + 14 + 14 = **146** (22+19 = 41; +30 = 71; +28 = 99; +19 = 118; +14 = 132;
  +14 = 146). Intra-CTE 9 + 14 + 16 + 10 + 15 + 13 + 22 = **99** (9+14 = 23; +16 = 39; +10 = 49;
  +15 = 64; +13 = 77; +22 = 99). 146 + 99 = **245** ✓. **Last week only 182 of 220 deaths (82.7%)
  were decomposable because 2 November was missing; this week the figure is 245 of 245 (100%).**
* **Laboratory stream.** On the five days with a national laboratory line (8, 9, 12, 13, 14 Nov) the
  daily positives (70, 52, 57, 62, 60) reproduce the narrative's daily new-case counts exactly. The
  case series remains, in substance, the laboratory-positive series.
* **No new same-date conflict.** The metadata's last `github_parser_conflict` is 6 November; nothing
  new was logged for 7–14 November.

**Where in-repo sources disagree (rule: WHO / national institute over aggregators).**
* **Counts.** INSP reaches the anchor. **WHO external situation report 25 (data as of 7 November)**
  gives **+388 confirmed cases and +197 confirmed deaths since report 24**, i.e.
  10,532 + 388 = **10,920** and 5,126 + 197 = **5,323**, both by hand — *identical* to the CSV for
  7 November. The independent-verification gap is **7 days** and the two sources again agree to the
  unit. Outlook India (16 Nov) independently quotes **11,376 / 5,568 as of 14 November**, matching the
  anchor; the other-findings record nonetheless documents five incompatible national tolls circulating
  in the first half of November, mostly explained by differing cut-off dates.
* **Level benchmark.** The **WHO Secretariat's 3–4× triangulation** (`confidence: high`, data cut
  12 August, now **94 days** before the anchor) still governs over **Africa CDC's 30–40% detected /
  3×** (`confidence: med`). Against them sits the **refreshed epiforecasts** estimate (data cut
  1 November, **13 days** behind the anchor) implying roughly **1.5–3.1×** for *infections*.
* **Expected true CFR.** Five literature benchmarks now conflict (pooled 32.8% (25.8–40.2); EID
  adjusted 31.4% / 25.1%; Uganda 2007-08 25–36%; DRC 2012 34–58%; the new funnel-plot preprint's
  observed provincial range 33.3–58.5%), and the epiforecasts posterior adds a sixth (0.49–0.55 at
  30% CrI). None is WHO/MoH, so none takes authority precedence; triangulated in §3.
* **Community-death share — a genuine three-way disagreement this week.** INSP's *confirmed*-death
  split gives **59.59%** over the anchor week and **61.59%** over two weeks; **Africa CDC via
  Al Jazeera and L'Economiste Maghrebin (15–16 Nov) says "over 65 percent"**; **MSF (12 Nov) says
  "nearly two-thirds … in the past month"**; **AP (15 Nov) says "about one-third"**. The repo's own
  other-findings record flags this as unresolved. The IRC-cited **WHO figure of 86%** for *all* North
  Kivu Ebola deaths remains the latent-share check, as does WHO's July finding that **92.3%** of 430
  investigated confirmed deaths occurred in the community or before admission.
* **Contact-tracing coverage** remains unreconciled, never averaged: (a) share of *expected* contacts
  ever identified — 23% (Africa CDC, 6 Oct), ~7% (WHO 420,000-expectation, 25 Sep), 16% (AP, 21 Aug),
  none refreshed; (b) share of *listed* contacts seen (INSP **~82%** over the anchor week; WHO
  **80.6%** for 1–7 November, down from 85.3%); (c) *depth* of listing (**~3.1** contacts per
  cumulative case this week, against WHO's own note of **13** and an operational target of 40–60);
  (d) share of cases arising **outside** monitored contacts — **80%+, refreshed 15 November and
  unchanged**.
* **Follow-up comparability.** The repo itself warns that the 13 and 14 November national rates
  (83.8% and 83.1%) are **not comparable**, because contacts under follow-up fell **33,828 → 25,864**
  in a day, a loss of **7,964 (23.5%)**, driven by Ituri falling **11,510 → 5,298 (−54%)**, while
  Sud-Ubangi stopped transmitting.
* **Cascade-denominator completeness.** Provinces transmitting alert data moved **7, 6, 6, 7, 6** of
  eight on the five reported days, and the national laboratory record covers only **5 of the 7**
  anchor-week days (8, 9, 12, 13, 14 November; nothing for 10–11 November) while the alert record
  covers the complementary **10–14 November**. All national cascade denominators below are therefore
  **floors** and are 5-day, not 7-day.
* **Headline-indicator defects persist.** Suspected-case counter frozen at **270 since 4 August**,
  suspected-death counter at **91 since 11 July**, suspects-under-investigation at **13,393 since
  4 August**; 7–8 October cells still blank. The suspects-in-isolation column is newly volatile
  (966, 651, 981, 1,676, 1,538, 1,055, 1,681 across the week), which I treat as a data-quality note,
  not a signal.

---

## 3. Shared CFR structure (input to both metrics)

**Observed at the anchor (2026-11-14).**

1. **Crude CFR:** 5,568 / 11,376. 11,376 × 0.48945 = 5,567.9 ⇒ **48.94%** (48.75% at the previous
   anchor). INSP's own narrative gives 48.9% ✓.
2. **Resolved-outcome CFR:** deaths 5,568, recoveries 3,083 ⇒ resolved **8,651**.
   8,651 × 0.64362 = 5,568.0 ⇒ **64.36%** (64.42% a week ago). Resolution completeness
   8,651 / 11,376 = **76.05%** (11,376 × 0.76046 = 8,651.0), up from 75.67%; cases with no recorded
   outcome 11,376 − 8,651 = **2,725 (23.95%)**.
3. **Increments since the previous anchor (7-day step, 7 Nov → 14 Nov):** cases 10,920 → 11,376 =
   **+456** (65.14/day, against 64.71/day, **+0.7%**); deaths 5,323 → 5,568 = **+245** (35.00/day
   against 31.43/day, **+11.4%**); deaths added per case added 245 / 456 = **53.73%**
   (456 × 0.53728 = 245.0), against 48.57% a week ago. **Deaths re-accelerated faster than cases**, the
   mirror of last week.
4. **Provincial and zone CFRs at the anchor (INSP tables, 14 November):** Ituri
   **7,858 / 3,715 = 47.28%** (7,858 × 0.47277 = 3,714.9); Nord-Kivu **2,860 / 1,590 = 55.59%**
   (2,860 × 0.55594 = 1,590.0), up from 54.80%; best-ascertained large zones
   **Bunia 2,090 / 754 = 36.08%**, **Rwampara 1,232 / 458 = 37.18%**, **Nizi 881 / 327 = 37.12%**;
   Katwa at the other end **696 / 432 = 62.07%**. Ituri + Nord-Kivu = 10,718 of 11,376 = **94.22%** of
   the caseload; Ituri alone **69.07%** (WHO report 25 gives 69.7% at 7 November, "its relative
   contribution declining" ✓).

**Censoring-adjusted CFR among *reported* cases (φ_r).** Deaths resolve faster than recoveries, so
48.94% is biased low and 64.36% biased high. Dividing the anchor death count by the case count at
several lags (all case values from the CSV):

* 6-day lag: cases(8 Nov) = 10,990 ⇒ 10,990 × 0.50664 = 5,567.97 ⇒ **0.5066**
* 7-day lag: cases(7 Nov) = 10,920 ⇒ 10,920 × 0.50989 = 5,568.0 ⇒ **0.5099**
* 8-day lag: cases(6 Nov) = 10,878 ⇒ 10,878 × 0.51186 = 5,568.0 ⇒ **0.5119**
* 9-day lag: cases(5 Nov) = 10,803 ⇒ 10,803 × 0.51541 = 5,568.0 ⇒ **0.5154**
* **10-day lag: cases(4 Nov) = 10,741 ⇒ 10,741 × 0.51839 = 5,568.0 ⇒ 0.5184**
* **11-day lag: cases(3 Nov) = 10,668 ⇒ 10,668 × 0.52193 = 5,567.95 ⇒ 0.5219**
* 13-day lag: cases(1 Nov) = 10,532 ⇒ 10,532 × 0.52867 = 5,568.0 ⇒ **0.5287**
* 14-day lag: cases(31 Oct) = 10,467 ⇒ 10,467 × 0.53195 = 5,568.0 ⇒ **0.5320**

→ **φ_r ≈ 0.520 central** (midpoint of the 10- and 11-day lags, (0.5184 + 0.5219)/2 = 0.52015),
**defensible range [0.507, 0.532]** — **unchanged from last week to three decimal places**, because
deaths and cases re-accelerated roughly in proportion to the existing ratio. **This is the allowance
for deaths among recent cases that have not yet occurred or been reported** — it is what keeps
reporting delay from being read as underreporting.

**Expected/true CFR (φ_t) — labelled external benchmarks, all in-repo, all uncertain:** adjusted
**31.4% / 25.1%** (EID 2007 reanalysis); pooled **32.8% (25.8–40.2)**; historical bands **25–36%**
(Uganda 2007-08) and **34–58%** (DRC 2012); the **new funnel-plot preprint's** observed provincial
range **33.3% – 58.5%** with Ituri at 38.3% on data to 3 October; the best-ascertained in-repo
subgroup, frontline health personnel, **unchanged** at Africa CDC's **63 / 397 = 15.87%** (data of
25 October, not refreshed this round); and the **epiforecasts posterior CFR of 0.49–0.55 (30% CrI),
0.40–0.63 (90%)** — raised from 0.46–0.52 last release.

Un-censoring the best-ascertained zone CFRs with the same factor that applies to the national series,
0.48945 / 0.520 = **0.94125**, gives **eventual** zone CFRs of

* Bunia 36.077 / 94.125 = **38.33%** (0.38333 × 0.94125 = 0.36081 ✓)
* Rwampara 37.175 / 94.125 = **39.50%** (0.39501 × 0.94125 = 0.37182 ✓)
* Nizi 37.117 / 94.125 = **39.43%** (0.39433 × 0.94125 = 0.37117 ✓)

Mean **(38.33 + 39.50 + 39.43)/3 = 117.26/3 = 39.09%**, against 38.50% last week — up 0.59 points.
These three zones are the places where ascertainment is best, so they remain a **floor** on φ_t for a
national mix that also contains North Kivu at 55.59% crude (≈59.1% eventual) and Katwa at 62.07%
crude. The health-worker cohort sits at 15.9%, so φ_t is not at the top of its band either.

**φ_t raised from 0.390 to 0.395; range widened from 0.29–0.52 to 0.29–0.55.** The centre moves up
because (i) the best-ascertained-zone floor rose 38.50% → **39.09%**, (ii) North Kivu's crude CFR rose
54.80% → **55.59%**, lifting the national mix, and (iii) the new funnel-plot preprint independently
documents North Kivu at **58.5% (56.1–60.8)** on an overlapping period. The upper bound is raised to
0.55 to accommodate the epiforecasts posterior's new 30% CrI upper. **Caveat on that benchmark,
unchanged:** the model's CFR posterior brackets the observed censoring-adjusted CFR of the reported
series (0.520), i.e. the model essentially *reproduces* the observed CFR rather than inferring a
differentially missed mild tail. It is therefore used only to set the upper bound, not to move the
centre.

**Ratio of death- to case-reporting rates, r_D / r_C = φ_r / φ_t** (the censoring factor cancels,
because it applies to the reported and the true series alike):

| Reference for φ_t | Arithmetic | r_D / r_C |
|---|---|---|
| epiforecasts posterior CFR upper 0.55 | 0.520 / 0.55 | **0.945** |
| epiforecasts posterior CFR lower 0.49 | 0.520 / 0.49 | **1.061** |
| Historical upper (DRC 2012 band) 0.50 | 0.520 / 0.50 | **1.040** |
| Meta-analysis CI upper 0.402 | 0.520 / 0.402 | **1.294** |
| **Chosen φ_t 0.395** | 0.520 / 0.395 | **1.316** |
| Un-censored best zone (Rwampara) 0.3950 | 0.520 / 0.3950 | **1.316** |
| Best-ascertained large zone (Bunia), crude-to-crude | 0.48945 / 0.36077 | **1.357** |
| Meta-analysis pooled point 0.328 | 0.520 / 0.328 | **1.585** |
| EID adjusted, pre-intervention 0.314 | 0.520 / 0.314 | **1.656** |
| Frontline-worker cohort (Africa CDC 25 Oct), crude-to-crude | 0.48945 / 0.15869 | **3.08** |

→ **r_D / r_C ≈ 1.316 central, 0.95–1.66 range** (1.333 last week; the fall is entirely φ_t's rise).
Direction: **deaths remain better ascertained than cases**, corroborated institutionally by the WHO
Secretariat's IHR EC assessment, which uses mortality rather than cases as its growth indicator
"given higher relative ascertainment of fatal outcomes". The ratio is deliberately kept *below* the
zone- and cohort-derived values because health workers and Bunia residents get earlier and better care.

---

## 4. DRC — cases

**Level anchors (labelled external benchmarks, all in-repo).**

1. **WHO Secretariat, second IHR EC meeting report**, `confidence: high`: "the true size of the
   epidemic is **3 to 4 times larger** than reflected by surveillance data" ⇒ reporting_rate
   **0.250–0.333**. Data cut 12 August, **94 days** before the anchor. **Not refreshed.**
2. **Africa CDC via AP/ABC News, 2 September**, `confidence: med`: "**three times**" ⇒ **0.333**.
3. **Africa CDC (Yap Boum) via AP, 21 August**, `confidence: med`: "only **30 to 40 percent** of cases
   have been detected" ⇒ **0.300–0.400**.
4. **WHO, 22–25 July**, `confidence: med`: two to four times / "more than double" ⇒ **0.250–0.500**.
5. **Geographical, 26 October**, anonymous clinician, publisher-flagged unverified ⇒ **0.250–0.333**,
   very low weight.
6. **epiforecasts `BVDOutbreakSize`, REFRESHED**, stable summary retrieved 17 November, data as of
   **1 November 2026**: cumulative **infections** of **20,118–24,013 (30% CrI)**, 18,036–26,620 (60%),
   **15,569–32,374 (90%)** against **10,532** laboratory-confirmed cases in the same data. Inverting,
   by hand:
   * 10,532 / 24,013 = **0.4386** (24,013 × 0.4386 = 10,532.1 ✓)
   * 10,532 / 20,118 = **0.5235** (20,118 × 0.5235 = 10,531.8 ✓)
   * 10,532 / 26,620 = **0.3956** (26,620 × 0.3956 = 10,530.9 ✓)
   * 10,532 / 18,036 = **0.5839** (18,036 × 0.5839 = 10,531.2 ✓)
   * 10,532 / 32,374 = **0.3253** (32,374 × 0.3253 = 10,530.3 ✓)
   * 10,532 / 15,569 = **0.6765** (15,569 × 0.6765 = 10,532.4 ✓)
   ⇒ implied reporting rate **0.439–0.524 (30% CrI)**, 0.396–0.584 (60%), **0.325–0.677 (90%)**;
   centre of the 30% interval ≈ **0.481**. Multipliers **1.91–2.28 (30%)**, **1.48–3.07 (90%)**.

(1), (3) and (5) intersect on **0.300–0.333**; (2) lands at **0.333**; (6) now centres on **0.481**,
up from 0.444 at the previous release.

**Weighting decision, and why I did not raise it.** The epiforecasts record is the only quantitative,
interval-bearing, continuously-updated level estimate in the repository, WHO's event page links to it,
and it is now **13 days** behind the anchor against **94 days** for the WHO triangulation — all
arguments for a larger weight. Against that: it is fitted to the same aggregate streams whose
suspected-case input has been frozen since 4 August; its README states the code was LLM-drafted under
human review; its denominator is *infections*, not case-definition cases; its "to date" quantity is
right-censored; and, decisively, **its implied ascertainment moved 0.444 → 0.481 in a single release**
while its own infection centre moved only ~1%. Between the 20 October and 1 November cuts, confirmed
cases rose 828 (9,704 → 10,532) while the model's 30%-CrI infection centre rose only about 229
(≈21,837 → ≈22,066) — i.e. on the marginal data the model revised the unreported fraction sharply
down. That is a legitimate posterior update, but 8 points of movement in a week is more volatility
than a *level* benchmark should carry. **I therefore keep the weight at 15%** and use the current
read at face value rather than re-weighting on top of it.

**Signals pointing UP (better ascertainment), measured over the anchor week.**

| Signal | Arithmetic at the anchor week | Direction, magnitude |
|---|---|---|
| **Positivity fell to a series low on sharply rising throughput** | Samples (8, 9, 12, 13, 14 Nov) 614+557+602+485+634 = **2,892** over 5 reported days = **578.4/day** against 460.7/day (**+25.5%**); positives 70+52+57+62+60 = **301**; positivity **301 / 2,892 = 10.41%** (2,892 × 0.10408 = 301.0), against **13.71%**. Samples per confirmed case 2,892/301 = **9.61**, against 7.29 (**+31.8%**). The national series now reads 13.61 → 16.84 → 15.37 → 16.05 → 13.78 → 16.06 → 13.71 → **10.41%** — the **first back-to-back fall** and the lowest value of the outbreak | **Up, strong** — the favourable configuration (many more tests per case found), now sustained for a second week |
| **Investigation of validated suspects stayed essentially complete** | Investigated 562+522+349+612+394 = **2,439 of 2,443 validated = 99.84%** (2,443 × 0.99836 = 2,439.0), against **99.26%**. Only **4** validated suspects left uninvestigated in five days, against 18 last week and 274 the week before | **Up, moderate** — the never-tested-suspect channel is now close to shut in the reporting provinces |
| **Alert verification became complete** | Verified 4,148+4,413+2,390+4,384+4,108 = **19,443 of 19,468 = 99.87%** (19,468 × 0.99872 = 19,443.1), against **98.26%**; three of the five days at exactly 100% | Up, small |
| **Alert volume rose again** | Alerts 4,157+4,429+2,390+4,384+4,108 = **19,468 = 3,893.6/day** against 3,737.8/day (**+4.2%**), and provinces transmitting rose to **7, 6, 6, 7, 6** of eight | Up, small |
| **Independent weekly corroboration exact for a second round** | **WHO external situation report 25, data as of 7 November**: +388 cases and +197 deaths on report 24, reproducing the CSV's 10,920 / 5,323 to the unit. Gap to the anchor **7 days** | **Up, moderate** (model risk stays reduced) |
| **Laboratory network materially larger** | Joint WHO / health-authority briefing, Bunia, 12 November: testing capacity up from **two laboratories to more than two dozen**, handling **500–600 samples a day**; ~**2,000 beds across 109 transit and treatment centres** | Up, moderate — capacity, not coverage; no denominator is given |
| **Detection footprint widened** | **51 of 67 affected health zones (76.1%)** reported a confirmed case in 18 Oct – 7 Nov, against **45 of 67** in the previous WHO report | Ambiguous — read as *up* for ascertainment (the system is registering cases in more zones) while acknowledging it also reflects wider spread |
| **Series completeness restored** | All seven anchor-week days present, all 245 deaths decomposed, no new GitHub/parser conflict after 6 November | Up (series quality), moderate |
| **Model-based level estimate moved up** | epiforecasts implied case reporting rate **0.444 → 0.481** at the 30%-CrI centre | Up — but see the weighting decision above |

**Signals pointing DOWN (worse ascertainment).**

| Signal | Arithmetic / value at or near the anchor | Direction, magnitude |
|---|---|---|
| **Transfer of validated suspects fell sharply** | Transferred 306+267+210+277+172 = **1,232 of 2,439 investigated ⇒ 50.51%** (2,439 × 0.50513 = 1,232.0), against **60.78%** last week; the worst day is 14 November (172 of 394, 43.7%) | **Down, moderate** — a validated suspect who is investigated but not transferred is at risk of never being confirmed |
| **A quantified, named loss of people already inside surveillance** | **Cantine-Aloya (Beni territory), week to 12 November**: armed attack, three health facilities looted and burned, **more than 1,000 listed contacts cannot be found and three confirmed cases have no known whereabouts** (WHO DG via Radio Okapi, Actualite.cd, Xinhua, L'Economiste Maghrebin); Africa CDC speaks of **hundreds of confirmed or suspected patients fleeing**; **WHO has verified 81 attacks on health structures**. No outlet states what share of the active contact list the 1,000+ represents | **Down, strong** — the clearest quantified permanent-loss event of the outbreak to date |
| **Contact listing depth fell ~9%** | Mean contacts under follow-up over the week (38,453+33,900+36,863+38,645+36,990+33,828+25,864)/7 = 244,543/7 = **34,934.7** against cumulative cases at mid-week (11 Nov) 11,197 ⇒ **3.120 per case**; last week 184,264/5 = 36,852.8 against 10,741 ⇒ **3.431**. Fall **−9.1%** (3.431 × 0.909 = 3.119) | **Down, moderate** — still far below WHO's own note of 13 per case and the 40–60 operational target |
| **A 23.5% one-day collapse in contacts under follow-up** | 33,828 (13 Nov) → **25,864 (14 Nov)**, a loss of **7,964**, driven by Ituri **11,510 → 5,298 (−54%)**; the repo explicitly warns the published rates of 83.8% and 83.1% are **not comparable** | **Down, moderate** (part delay, part permanent loss; not separable here) |
| **WHO's own weekly contact performance deteriorated** | WHO, 1–7 November: daily contacts requiring follow-up **35,673** against 34,426 (+3.6%), but follow-up performance **85.3% → 80.6%**, with **75.4% on 6 November and 69.8% on 7 November, the lowest daily performance since mid-October** | Down, moderate |
| **Listed-contact follow-up, INSP, roughly flat at a poor level** | Seen/under-follow-up 30,444/38,453 (8 Nov), 27,012/33,900 (9), 31,528/36,863 (10), ≈31,264/38,645 (11, rate 80.9%), 30,557/36,990 (12), 28,356/33,828 (13), 21,492/25,864 (14). On the six days with explicit numerators, 169,389 / 205,898 = **82.27%** (205,898 × 0.8227 = 169,392), against **81.88%**; Tshopo as low as **49.8%** on 8 November | Flat — neither up nor down materially |
| **The case-origin measure was refreshed and is unchanged** | **Africa CDC, 15 November, via AP (ABC News, Medical Xpress) and Al Jazeera: 80% of new cases detected outside health surveillance / ">80% arising outside contact lists"**, against the ≥95%-from-known-contacts benchmark. The IHR EC's own figures are starker: only ~20% of cases identified through contact follow-up and ~40% ever linked to a chain | **Down, strong (standing)** — this is the single most direct statement in the repo that the system is not where the cases are |
| **Named detection outages persist, several new** | **Bafwasende (Tshopo)** response still suspended, its treatment centre destroyed, patients referred to Niania (Ituri); **Lolwa health centre burned and Fataki response suspended (Ituri, 8 Nov)**; **road collapse and a washed-out bridge strand response vehicles in Djugu and Irumu, 8–9 Nov**; **Yakoma laboratory (Nord-Ubangi) non-operational, 51 samples blocked and no sample taken**; **Tshopo laboratory diesel pre-stock-out, Ebola buffer reagent stock-out and persistent invalid swabs**; **Kasenyi treatment-centre provider strike continuing (9 Nov)**; **Butembo and Katwa centres hit by a strike over two months' salary arrears**; **Butuhe point of control closed ~7 weeks**; **Mambasa resurgence with only 28 beds, patients held in non-specialised health centres** | **Down, strong but unquantified** |
| **MSF's six-month field verdict** | Goma, 12 November: surveillance teams **chronically understaffed** in affected areas; **some community agents have no phone or internet to send alerts**; ambulances idle for want of fuel; surveillance teams in the plans "sometimes impossible to find in the field"; Haut-Uélé "largely neglected". One organisation's claims, two outlets, no denominators | Down, moderate (low weight on specifics, higher on direction) |
| **Validation rate of alerts fell again** | Validated 563+525+349+612+394 = **2,443 of 19,468 alerts = 12.55%** (19,468 × 0.12549 = 2,443.0), against **13.10%** | Ambiguous — read as a *wider* net rather than weaker triage, because positivity fell at the same time |
| **Care-seeking barriers restated and locally quantified** | **Butembo health zone, 5 November: hospital bed occupancy ~20% (against ~60% before the outbreak) while morgue occupancy exceeded 100% and sometimes reached 150%, because bodies are brought in from the community**; night-time clandestine burials in Butembo; Mataba residents avoiding facilities (9 Nov); home isolation impractical for people who must go out to earn; IRC's 84 documented rumours including "patients taken to treatment centres never return alive"; standing IRC survey — **85% say mistrust would keep them from seeking care** | **Down, moderate-to-strong** |
| **Prolonged undetected circulation, restated** | AP, 15 November: when the outbreak was announced in mid-May, **43 deaths had already been recorded**, read by the wire as evidence of prolonged undetected circulation | Down (historical, affects the cumulative denominator) |
| **Analysis-base defects persist** | Suspected-case counter frozen at **270 since 4 August**, suspected-death counter at **91 since 11 July**; 7–8 October cells blank; the national laboratory record covers only 5 of 7 anchor-week days and the alert record a different 5; suspects-in-isolation newly volatile (651 → 1,681 inside one week) | Down (documentation / comparability) |

**Counter-signals noted and given low weight.** Ituri provincial authorities credit "greater community
adherence" for the November fall in positive cases (Radio Okapi, 16 Nov) and a Katwa clinician reports
residents "have stopped resisting" with daily cases falling from ~15 to 2–3 (10 Nov). Both are
authorities'/clinicians' own characterisations with no measured adherence indicator; they are
consistent with the positivity fall but cannot carry weight on their own.

**Signals the permitted evidence does not let me assess.** No serosurvey of the affected population
exists anywhere in the repo for this outbreak, so "true cases" means *true symptomatic infections
meeting the case definition*, not true infections. No capture–recapture or line-list-completeness
study for the 2026 outbreak exists in the repo. No in-repo source quantifies the operational effect of
the Bafwasende suspension, the Kasenyi/Butembo/Katwa strikes, the Yakoma laboratory outage, or the
partner-accreditation suspension. No share-of-expected-contacts figure was refreshed this round.
MSF's claim that nearly three-quarters of Beni patients were infected in a health facility carries no
period, denominator or attribution method, and its net effect on ascertainment is ambiguous
(facility-acquired cases are, if anything, easier to detect), so it is recorded and not scored.

**Chosen distribution — DRC cases `reporting_rate`:** median **0.359**, 50% CI **[0.315, 0.411]**,
90% CI **[0.236, 0.542]** → factor median **2.79×**, 90% **1.85×–4.24×**.

*Construction, by hand.*

* **Base.** Blend the 3× institutional consensus point with the refreshed epiforecasts centre at the
  unchanged 15% weight: 0.85 × 0.333 + 0.15 × 0.481 = 0.28305 + 0.07215 = **0.35520**. The whole of
  this week's base movement (0.34965 → 0.35520, **+0.0056**) is the model refresh; the institutional
  inputs did not move.
* **Detection-side term, cumulative.** Running total was **−0.001** (−0.009 two weeks ago, +0.008 last
  week). This week: positivity **13.71% → 10.41%** on **+25.5%** throughput (a series low, and the
  first back-to-back fall), investigation **99.26% → 99.84%**, verification **98.26% → 99.87%**, alert
  volume **+4.2%** on more reporting provinces, the laboratory network at **>24 laboratories /
  500–600 samples a day**, the WHO weekly check exact again, and a complete anchor-week series —
  against transfer **60.78% → 50.51%**, listing depth **−9.1%**, a **23.5%** one-day collapse in
  contacts under follow-up, WHO's own follow-up performance **85.3% → 80.6%**, the **>1,000 contacts
  and three confirmed cases lost at Cantine-Aloya**, the refreshed **80%-outside-surveillance**
  measure, and the new outages (Yakoma, Lolwa, Fataki, the Ituri roads, Mambasa, the strikes).
  I score this week **net favourable, +0.005** — smaller than last week's +0.008 despite a larger
  testing move, because the adverse side is this week both larger and, for the first time, *quantified*
  (a countable loss of people already inside surveillance). Weight falls on the testing and
  suspect-processing legs because those bear directly on whether a true case ends up
  laboratory-confirmed; the contact and transfer legs bear partly on transmission control and partly
  on future detection.
* **Cumulative adjustment** = −0.001 + 0.005 = **+0.004**.
* **Result.** 0.35520 + 0.004 = **0.35920 ⇒ 0.359** (factor 1/0.359 = 2.7855 ⇒ **2.79×**).

The median therefore moves **up by 0.010**, of which **0.0056** is the model refresh and **0.005** is
measured field indicators. A reader who gave the epiforecasts model 0% weight would sit at
0.333 + 0.004 = **0.337** (2.97×); one who gave it 50% would sit at 0.5 × 0.333 + 0.5 × 0.481 + 0.004 =
**0.411** (2.43×). Those two readings are the lo40 and hi50 of the distribution below, which is the
intended correspondence.

*Intervals.* The 50% interval **[0.315, 0.411]** spans the Africa CDC 30–40% band interior and
contains the WHO/Africa CDC 3× point (0.333). The **90% interval is [0.236, 0.542]**, absolute width
**0.306** against 0.304 last week but relative width **0.306/0.359 = 0.852** against 0.871 — i.e.
marginally narrower in relative terms, on the refreshed model (13 days behind the anchor rather than
18), the second consecutive exact WHO weekly check, and a complete anchor-week series with no missing
day. It is not narrowed further because the two quantitative estimates still disagree materially (WHO
0.250–0.333 against epiforecasts 0.325–0.677 at 90%) and the model itself moved 8 points in one
release. The upper tail reaches **0.542 (1.85×)**, accommodating the model's 30%-CrI upper (0.524) and
the "more than double" reading of the July WHO statement; it stops well short of the model's own 0.677
because that figure is for infections and no field measure supports it. The lower tail holds at
**0.236 (4.24×)**, carrying the WHO 4× bound, the 23%- and ~7%-of-expected-contacts readings, the
80%-of-cases-outside-surveillance measure, the IHR EC's "only ~40% ever linked to a chain", the
Cantine-Aloya losses and the unquantified outages.

**Implied true cumulative cases (context only):** 11,376 / 0.359 = **≈31,690**
(0.359 × 31,688 = 11,376.0); 50%: 27,680–36,110 (0.411 × 27,679 = 11,376.1; 0.315 × 36,114 = 11,375.9);
90%: 20,990–48,200 (0.542 × 20,989 = 11,376.0; 0.236 × 48,203 = 11,375.9).

---

## 5. DRC — deaths

| Signal | Arithmetic / value | Direction, magnitude |
|---|---|---|
| **Community-death share fell sharply, on a complete week** | INSP daily community/total confirmed deaths, 8–14 Nov: 22/31, 19/33, 30/46, 28/38, 19/34, 14/27, 14/36 ⇒ **146 / 245 = 59.59%** (245 × 0.59592 = 146.0), against **64.29%**. Two-week INSP: (117+146)/(182+245) = **263 / 427 = 61.59%** (427 × 0.61593 = 263.0). **All 245 deaths are decomposed, against 82.7% last week** | **Up, moderate** — mechanically the largest favourable death-side movement of the week |
| **…but every external source this week puts the share higher** | **Africa CDC via Al Jazeera and L'Economiste Maghrebin (15–16 Nov): "over 65 percent"**; **MSF (12 Nov): "nearly two-thirds … in the past month"**; AP (15 Nov): "about one-third". The repo flags the three as irreconcilable. At an unchanged capture term, substituting 0.65 for 0.5959 in the funnel gives r_D = 0.4504 instead of 0.4710 — a **−0.021** difference | **Damping factor, adverse direction** — the INSP one-week share is probably the low end of the plausible range |
| **Post-mortem swab coverage of alerted deaths deteriorated in Ituri** | Ituri, days with both an alert denominator and a swab numerator (8, 9, 10, 11, 12, 14 Nov; 13 Nov excluded as internally inconsistent — 13 alerts stated against 67 burials): alerts 77+125+102+79+65+73 = **521**, swabs 59+78+16+58+38+44 = **293** ⇒ **56.24%** (521 × 0.56238 = 293.0), against **65.26%**. On a swabs-per-burial basis (all seven days): swabs 316 of 445 burials = **71.0%**, against **248/254 = 97.6%**. INSP records swab **failures at 18–20% of the body stream** on 9, 13 and 14 November, "attributed to refusals or to intervention constraints" | **Down, strong** |
| **…but the Ituri reading hinges on one day** | 10 November is reported as **102 alerts, 75 burials, and the securing and swabbing of only 16 bodies**. Excluding that day, Ituri's all-alert coverage is 277/419 = **66.11%**, i.e. *flat* against 65.26%. I therefore carry both readings as the funnel's spread and take their midpoint as the centre | Uncertainty, large |
| **North Kivu swab coverage held up** | On the two days with a clean alert denominator and swab count — 13 Nov (68 alerts, 55 bodies handled, six not swabbed ⇒ 49 swabbed) and 14 Nov (59 alerts, 50 swabs, two secured without a swab) — coverage is **99 / 127 = 77.95%**, against **75.89%**. On a burials basis over 10, 12, 13, 14 Nov: 223 swabs / 247 burials = **90.3%**. The 9 and 11 November entries ("four bodies swabbed", "seven swabbed" against 66–71 burials) are implausible as totals and are excluded rather than used | **Up, small** |
| **Two provincial burial pillars failed outright** | **Tshopo, 8 Nov: of 14 alerts only one body was swabbed and one burial carried out, 13 failures attributed to the non-execution of the provincial decree; 9 Nov: 10 alerts, no body swabbed, no burial carried out, 10 failures.** **Bas-Uélé (Buta), 13–14 Nov: 22 post-mortem swabs but no safe and dignified burial at all, INSP attributing the failure to a complete gap of burial teams, to the weak upward reporting of community-death alerts and to weak community engagement.** Haut-Uélé: community resistance blocked burials on 13 and 14 November with a body left unswabbed at Wamba | **Down, moderate** — small provinces, but these are outright permanent-loss channels and the Buta note is the most literal in-repo "missed deaths" statement of the round |
| **The near-complete-capture leg is again not earned** | North Kivu: **227 of 554 hospitalised patients (41.0%) on 13 November and 153 of 482 (31.7%) on 14 November** were cared for in health establishments that are **not** treatment or transit centres; 252 outside on 10 November, 155 on 8 November. Mambasa holds patients in non-specialised centres for want of beds; an escaped Rungu case was replaced in a non-standards-compliant structure | **Down, moderate** — a patient held outside a centre who dies is recorded as a community death, or not at all |
| **A locally measured mortality-displacement signal** | **Butembo health zone, 5 November: hospital bed occupancy ~20% against ~60% before the outbreak, while morgue occupancy exceeded 100% and sometimes reached 150% because bodies are brought in from the community.** Night-time clandestine burials reported in the same zone | **Down, moderate** — people are dying in the community and arriving dead at the facility rather than presenting alive |
| **Death-alert share of the alert stream fell** | Death alerts 150+162+76+167+128 = **683** of 19,468 (**3.51%**), against 793 of 18,689 (**4.24%**) | Down, small — the dedicated death channel is a smaller share of the alert stream |
| **External benchmark on the latent community share, unchanged** | The IRC release of 21 October cites **a WHO figure that 86% of Ebola deaths in North Kivu occur in communities**. WHO's own July investigation of 430 confirmed deaths found **397 (92.3%)** occurred in the community or before admission | **Down, moderate** — both sit well above the funnel's observed 59.6%, which is why the funnel's latent s lands at 0.80–0.83 |
| **Standing structural evidence, unchanged** | National *suspected deaths* frozen at **91 since 11 July**; the in-repo **Mongbwalu / CECA-20 record review** found **45 community deaths (26 + 19) never notified at all**, "indicating substantial under-ascertainment of community deaths"; the **Bankoko (Bunia)** cluster of 26 deaths in nearly three weeks, explicitly not confirmed by health authorities | Down — unchanged |
| **Deaths re-accelerated faster than cases** | Deaths/day **31.43 → 35.00 (+11.4%)** against cases/day **64.71 → 65.14 (+0.7%)**; deaths added per case added **48.57% → 53.73%** | Mixed — φ_r is unchanged at 0.520 because the level ratio did not move |
| **CFR structure (§3)** | r_D / r_C ≈ **1.316** (0.95–1.66); WHO's own IHR EC assessment treats deaths as the **more reliably ascertained** stream | Deaths better ascertained than cases, moderately |

**Bottom-up funnel, recalibrated to the observed 59.59% community share.** Let s = true share of
deaths occurring outside designated treatment/transit centres, c = capture there, capture inside
= 0.95. Then r_D = s·c + 0.95(1−s), and the *observed* share outside, s·c / r_D, must equal **0.5959**:

* s·c = 0.59592 r_D and 0.95(1−s) = 0.40408 r_D ⇒ s·c / [0.95(1−s)] = 0.59592 / 0.40408 = **1.47476**
  (0.40408 × 1.47476 = 0.59591 ✓) ⇒ **s·c = 1.401022 (1−s)** (0.95 × 1.47476 = 1.4010220).
* Last week's chosen point (r_D = 0.453, observed share 0.6429) implies
  s·c = 0.6429 × 0.453 = **0.291234** and 0.95(1−s) = 0.3571 × 0.453 = **0.161766**
  ⇒ 1−s = 0.170280 ⇒ **s = 0.829720**, **c = 0.291234 / 0.829720 = 0.350997**
  (check 0.829720 × 0.350997 = 0.291228; 0.291228 + 0.161766 = 0.452994 ≈ 0.453 ✓).

**Capture-change conventions this week.** Combining the two epicentre provinces on the all-alert basis:
* Including Ituri's 10 November: alerts 521 + 127 = **648**, swabs 293 + 99 = **392** ⇒ **60.49%**
  (648 × 0.60494 = 392.0), against **69.51%** ⇒ ratio **×0.870** (60.49/69.51 = 0.8702).
* Excluding Ituri's 10 November: alerts 419 + 127 = **546**, swabs 277 + 99 = **376** ⇒ **68.86%**
  (546 × 0.68864 = 376.0), against **69.51%** ⇒ ratio **×0.991** (68.86/69.51 = 0.9906).
* **Midpoint ⇒ ×0.930.**

Branches (all checked by recomputing the observed share):

* **(a) Holding c = 0.350997 (capture unchanged):**
  s = 1.401022 / (0.350997 + 1.401022) = 1.401022 / 1.752019 = **0.799661**;
  r_D = 0.350997 × 0.799661 + 0.95 × 0.200339 = 0.280678 + 0.190322 = **0.4710**
  (check 0.280678 / 0.471000 = 0.5959 ✓). This is the branch that isolates the share's fall: it is
  **+0.018** on last week's chosen 0.453.
* **(b) c × 0.870 (all-alert including 10 Nov) ⇒ c = 0.305437:**
  s = 1.401022 / 1.706459 = **0.821011**;
  r_D = 0.305437 × 0.821011 + 0.95 × 0.178989 = 0.250767 + 0.170040 = **0.4208**
  (check 0.250767 / 0.420807 = 0.5959 ✓).
* **(c) c × 0.991 (all-alert excluding 10 Nov) ⇒ c = 0.347698:**
  s = 1.401022 / 1.748720 = **0.801170**;
  r_D = 0.347698 × 0.801170 + 0.95 × 0.198830 = 0.278565 + 0.188889 = **0.4675**
  (check 0.278565 / 0.467454 = 0.5959 ✓).
* **(d) c × 0.930 (midpoint) ⇒ c = 0.326427:**
  s = 1.401022 / 1.727449 = **0.811035**;
  r_D = 0.326427 × 0.811035 + 0.95 × 0.188965 = 0.264744 + 0.179517 = **0.4443**
  (check 0.264744 / 0.444261 = 0.5959 ✓).

**Damping the one-week share with the two-week share (61.59%).** Then
s·c / [0.95(1−s)] = 0.61593 / 0.38407 = **1.60370** (0.38407 × 1.6037 = 0.61593 ✓)
⇒ s·c = 0.95 × 1.60370 (1−s) = **1.523515 (1−s)**:

* **(b″)** c = 0.305437 ⇒ s = 1.523515 / 1.828952 = 0.832999;
  r_D = 0.254429 + 0.158651 = **0.4131** (check 0.254429 / 0.413080 = 0.6159 ✓)
* **(c″)** c = 0.347698 ⇒ s = 1.523515 / 1.871213 = 0.814186;
  r_D = 0.283090 + 0.176523 = **0.4596** (check 0.283090 / 0.459613 = 0.6159 ✓)
* **(d″)** c = 0.326427 ⇒ s = 1.523515 / 1.849942 = 0.823549;
  r_D = 0.268829 + 0.167628 = **0.4365** (check 0.268829 / 0.436457 = 0.6159 ✓)

**Combining the branches by convention, not by count** (as last week, so that no convention is
out-voted by having more branches):

| Convention | Branches | Mean |
|---|---|---|
| All-alert swab coverage, including 10 Nov (×0.870) | (b) 0.4208, (b″) 0.4131 | **0.4170** |
| Midpoint (×0.930) | (d) 0.4443, (d″) 0.4365 | **0.4404** |
| All-alert swab coverage, excluding 10 Nov (×0.991) | (c) 0.4675, (c″) 0.4596 | **0.4636** |

→ equal weight across the three conventions: (0.4170 + 0.4404 + 0.4636)/3 = 1.3210/3 = **0.4403**.
Branch (a) is dropped from the average because it is nearly identical to the ×0.991 convention and
would double-count it. All branches imply **s ≈ 0.80–0.83** and **c ≈ 0.31–0.35** — community-leg
capture of about a third, consistent with combined all-alert swab coverage of 60–69% times a
materially incomplete *alerting* of community deaths, and with the WHO-cited **86%** latent North Kivu
community share and WHO's July finding that **92.3%** of investigated confirmed deaths occurred in the
community or before admission.

**Note on the funnel's direction this week.** The community share's fall (64.29% → 59.59%) is worth
**+0.018** on its own (branch (a) = 0.4710 against last week's chosen 0.453), but the measured
deterioration in post-mortem swab coverage more than cancels it, so the funnel central falls
**0.4566 → 0.4403**.

**Chosen distribution — DRC deaths `reporting_rate`:** median **0.446**, 50% CI **[0.379, 0.523]**,
90% CI **[0.295, 0.672]** → factor median **2.24×**, 90% **1.49×–3.39×**.

*Construction, by hand.* Two independent constructions, as in previous rounds:

* **CFR link:** r_D = (φ_r / φ_t) × r_C = 1.31646 × 0.359 = **0.4726**
  (1.31646 × 0.3 = 0.394938; × 0.05 = 0.065823; × 0.009 = 0.011848; sum 0.472609).
* **Funnel, convention-weighted:** **0.4403**.
* **Equal blend:** (0.4726 + 0.4403)/2 = 0.9129/2 = **0.45645**.
* **Community-leg adjustment, −0.010** (last week −0.008). The funnel's inside-capture assumption of
  0.95 was again **not** earned: North Kivu held **31.7–41.0%** of its hospitalised patients outside
  treatment and transit centres on the anchor's last two days; **Tshopo's burial pillar produced one
  swab from 24 alerts across 8–9 November**; **Bas-Uélé performed 22 swabs and zero burials, with
  INSP naming "weak upward reporting of community-death alerts"**; Haut-Uélé lost burials to
  community resistance; Butembo's morgue ran over capacity while its hospital beds emptied; and
  **every external source this week puts the community-death share above INSP's 59.6%**, which in the
  funnel pushes r_D down by about 0.021 at unchanged capture. I score these at **−0.010**, slightly
  larger than last week.
* **Result.** 0.45645 − 0.010 = **0.44645 ⇒ 0.446** (factor 1/0.446 = 2.2422 ⇒ **2.24×**).

Why the median fell 0.007 rather than rising with the community share: the funnel moved **down** 0.016
(0.4566 → 0.4403) because measured swab coverage fell more than the share did, and the CFR link moved
up only 0.007 (0.4653 → 0.4726) because r_C's rise was partly offset by φ_t's rise. The larger
community-leg penalty did the rest.

The chosen median implies r_D / r_C = 0.446 / 0.359 = **1.24234** (0.359 × 1.24234 = 0.44600), i.e. an
implied φ_t of 0.520 / 1.24234 = **0.4186** (0.4186 × 1.24234 = 0.52005 ✓). That sits **above** the
pooled meta-analytic CI upper (0.402) but comfortably inside the DRC-2012 band (0.34–0.58), above the
best-ascertained-zone eventual floor (0.391, as it must be for a national mix containing North Kivu at
≈59% eventual), and well below the epiforecasts posterior CFR 30%-CrI lower (0.49). The new
funnel-plot preprint's documented provincial spread (33.3–58.5%) makes a true national CFR near 42%
entirely plausible. **I flag this as the round's chief coherence strain and note its direction: if the
pooled meta-analytic CFR is the better guide, the chosen pair under-states deaths' relative
ascertainment and the death median should be nearer 0.46.** That is inside the lo10–hi10 band below.

*Intervals.* 90% width **0.377** in absolute terms (0.672 − 0.295), relative width
0.377 / 0.446 = **0.845**, against **0.819** last week — i.e. **slightly wider**. The widening rests on
three traceable things: (i) **the two constructions now differ by 0.0323** (0.4726 vs 0.4403) against
0.0087 last week; (ii) **the capture change hinges on a single day** — including or excluding Ituri's
10 November moves the funnel from 0.4170 to 0.4636, a span of 0.047; (iii) **the community-death share
is contested three ways in the same week** (INSP 59.6%, Africa CDC >65%, MSF ~66%, AP ~33%). What
keeps it from being wider: the anchor week is complete, all 245 deaths are decomposed, WHO report 25
reproduces the death count to the unit, and no new count-harmonisation anomaly appeared. The 50%
interval **[0.379, 0.523]** contains every funnel branch and the CFR link. The lower tail reaches
**0.295**, accommodating a world in which the Mongbwalu/CECA-20 never-notified deaths, the Butembo
clandestine burials, the Buta alerting gap and the Bankoko cluster are typical of the periphery; the
upper tail reaches **0.672**, accommodating near-complete swabbing of alerted deaths combined with
only a modest never-alerted fraction.

**Implied true cumulative deaths (context only):** 5,568 / 0.446 = **≈12,480**
(0.446 × 12,484 = 5,567.9); 50%: 10,650–14,690 (0.523 × 10,646 = 5,567.9; 0.379 × 14,691 = 5,567.9);
90%: 8,290–18,870 (0.672 × 8,286 = 5,568.2; 0.295 × 18,874 = 5,567.8).

---

## 6. Why the two metrics differ

**Deaths are better ascertained than cases (r_D 0.446 > r_C 0.359, ratio 1.242), and the difference is
earned from the data, not assumed.**

* **Mechanism.** Deaths are discrete, visible events that trigger a dedicated pillar: across the two
  epicentre provinces **60.5–68.9%** of alerted deaths were swabbed in the anchor week (77.9% in North
  Kivu on the two clean days), **40.4%** of confirmed deaths occurred inside treatment centres where
  capture is near-complete, and the death-alert stream is where **59.6%** of confirmed deaths are
  found. Mild and moderate survivors, by contrast, never present: at the anchor only **3,083
  recoveries** against **5,568 deaths** among 11,376 reported cases, with **2,725 cases (23.95%)**
  carrying no recorded outcome at all.
* **Quantified by the elevated apparent CFR.** Crude **48.94%** / censoring-adjusted **52.0%**
  against **36.08%** in Bunia, **37.18%** in Rwampara and **37.12%** in Nizi (un-censored: 38.33%,
  39.50%, 39.43%), and against the labelled **32.8% (25.8–40.2)** pooled, **31.4% / 25.1%**
  under-ascertainment-adjusted and **25–36% / 34–58%** historical benchmarks ⇒ r_D/r_C ≈ **1.316**
  before the funnel pulls the chosen value to **1.242**.
* **Independently endorsed.** The WHO Secretariat's IHR EC assessment uses mortality rather than
  cases as its growth indicator precisely because of "higher relative ascertainment of fatal
  outcomes", and its mortality-based Rt (1.55) exceeds its case-based Rt (1.24).
* **The gap narrowed this week, and is bounded on both sides.** It fell **1.298 → 1.242** because the
  case side improved while the death side's swab coverage deteriorated. It is held far below the
  zone-derived value (1.357) and the frontline-worker value (3.08), because those subgroups get
  earlier and better care, and it is bounded below by the epiforecasts posterior CFR, which — by
  bracketing the observed CFR — would imply a ratio of about **0.95–1.06**. The documented
  late-presentation pathway (Butembo's empty beds and over-full morgue; Mambasa patients waiting in
  non-specialised centres) is a further reason not to push the ratio higher: part of the excess CFR is
  real mortality caused by patients arriving at an irreversible stage, not missed mild cases.

**Joint coherence check.** Implied true crude CFR at the anchor = 12,484 / 31,688 = **39.40%**
(31,688 × 0.39396 = 12,483.8); un-censoring with the same factor used for the reported series
(0.48945 / 0.520 = 0.94125) gives an eventual true CFR of 39.40 / 94.125 = **41.86%**.
At the 50% bounds: (r_C 0.315, r_D 0.379) → 14,691 / 36,114 = 40.68% crude ≈ **43.22%** eventual;
(0.411, 0.523) → 10,646 / 27,679 = 38.46% ≈ **40.86%**. At the joint extremes: (0.236, 0.295) →
18,874 / 48,203 = 39.16% ≈ **41.60%**; (0.542, 0.672) → 8,286 / 20,989 = 39.48% ≈ **41.95%**.
Every combination sits in a **40.9–43.2%** eventual band — inside the labelled 34–58% DRC-2012 band,
inside the 25–58% historical span, below the epiforecasts posterior CFR 30%-CrI lower (0.49), but
**above** the pooled meta-analytic CI upper (40.2%). Last week the same check gave 39.0–41.0%. The
drift is a direct consequence of North Kivu's rising CFR and is the strain flagged in §5.

---

## 7. Implied corrected totals (context only — the CSV reports rates and factors)

| Metric | Reported at anchor (2026-11-14) | Implied true (median) | 50% interval | 90% interval |
|---|---|---|---|---|
| cases | 11,376 | ≈31,690 | 27,680 – 36,110 | 20,990 – 48,200 |
| deaths | 5,568 | ≈12,480 | 10,650 – 14,690 | 8,290 – 18,870 |

---

## 8. Change versus the 2026-11-10 prior, and how the prior fared

**Prior (2026-11-10, anchor 2026-11-07):** cases median **0.349**, 50% [0.305, 0.401], 90%
[0.228, 0.532]; deaths median **0.453**, 50% [0.387, 0.528], 90% [0.304, 0.675]. Same DRC-only,
19-quantile schema, so the files are directly comparable.

**How the prior's reasoning held up.**
* **The prior's main open risk — a stale web-research layer — resolved favourably.** It recorded that
  "no new external level benchmark entered the repository" and that epiforecasts was 18 days stale.
  **The layer refreshed this round and epiforecasts moved to a 1 November data cut**, implying a case
  reporting rate of 0.481 rather than 0.444. The prior's decision to keep the model at 15% weight
  rather than discount it for staleness is vindicated in the sense that the model is now the freshest
  quantitative benchmark in the repo; but the 8-point jump also vindicates its scepticism, and I have
  **again declined to raise the weight** for exactly that reason.
* **The prior's bet on positivity paid off and then some.** It kept the detection-side move to +0.008
  because positivity "has now flipped sign seven weeks running". It did **not** flip an eighth time:
  it fell again, to **10.41%**, the lowest of the outbreak, and on **+25.5%** throughput. The prior's
  named favourable configuration (more tests per case found) is now two weeks old.
* **The prior expected the suspect-investigation gap to stay closed. It did** — 99.26% → 99.84%, with
  only four uninvestigated validated suspects in five days.
* **The prior did not anticipate the transfer leg reversing.** It recorded transfer rising 53.63% →
  60.78% as an up-signal; it fell back to **50.51%**, below the level of two weeks ago. The prior
  over-read one week of that indicator.
* **The prior's treatment of the community-death share as noisy was right, and in the right
  direction.** It wrote that "WHO's independent weekly measure says it has been flat at 64–65% …
  which means my week-on-week moves are mostly noise". The INSP share then fell to **59.59%** while
  Africa CDC and MSF both published **~65%** for the same period — i.e. the INSP one-week number moved
  and the external level did not. I have damped this week's move accordingly.
* **The prior flagged Bafwasende, Kasenyi, Butuhe, Avakubi and the partner suspension as named,
  unquantified outages, and said no in-repo source gave a headcount.** This week one of them finally
  got a number, and it is large: **Cantine-Aloya, >1,000 contacts lost and three confirmed cases
  untraced**, with WHO's count of verified attacks on health structures at **81**.
* **The prior's chief coherence strain (implied true eventual CFR ~40.1%, just below the pooled CI
  upper) reversed and worsened slightly**, to **~41.9%**, because North Kivu's CFR rose and the new
  funnel-plot preprint corroborates that rise. I now flag it explicitly rather than treating it as
  resolved.

**What I changed, and why.**
* **Cases 0.349 → 0.359.** Base 0.34965 → **0.35520** (the epiforecasts refresh alone, at unchanged
  15% weight); cumulative detection-side adjustment −0.001 → **+0.004** on a **+0.005** week. Drivers:
  positivity 13.71% → **10.41%** on **+25.5%** throughput, investigation 99.26% → **99.84%**,
  verification 98.26% → **99.87%**, alerts **+4.2%**, >24 laboratories at 500–600 samples a day, the
  WHO weekly check exact again, a complete anchor-week series — against transfer 60.78% → **50.51%**,
  listing depth **−9.1%**, a **23.5%** one-day contact collapse, WHO follow-up 85.3% → **80.6%**, the
  **Cantine-Aloya** losses and the refreshed **80%-outside-surveillance** measure.
* **Case 90% interval [0.228, 0.532] → [0.236, 0.542]**, absolute width 0.304 → 0.306, relative width
  0.871 → **0.852** (narrower, on the refreshed model and the second exact weekly check).
* **Deaths 0.453 → 0.446.** Equal blend of the CFR link (**0.4726**) and the convention-weighted
  funnel (**0.4403**) = 0.45645, less a **−0.010** community-leg adjustment. The funnel fell despite a
  4.7-point fall in the community share because Ituri's all-alert swab coverage fell 65.26% →
  56.24% (or stayed flat at 66.11% excluding one anomalous day) and swabs per burial fell 97.6% →
  71.0%.
* **Death 90% interval [0.304, 0.675] → [0.295, 0.672]**, absolute width 0.371 → **0.377**, relative
  width 0.819 → **0.845** — wider, on the 0.032 gap between the two constructions, the one-day
  dependence of the capture estimate, and the three-way external disagreement about the community
  share.
* **φ_r held at 0.520** (deaths and cases re-accelerated roughly in proportion). **φ_t raised
  0.390 → 0.395**, range 0.29–0.52 → **0.29–0.55**, on the best-zone eventual floor rising
  38.50% → **39.09%**, North Kivu's crude CFR rising 54.80% → **55.59%**, the new funnel-plot
  preprint's North Kivu 58.5%, and the epiforecasts CFR posterior rising to 0.49–0.55.
  **r_D/r_C 1.316 as the reference, 1.242 as implied by the chosen pair** (implied φ_t 0.4186).
* **Funnel branch set simplified.** The "capture unchanged" branch is dropped from the average because
  this week it is numerically almost identical to the ×0.991 convention and would double-count it; the
  three retained conventions bracket the funnel at 0.4170, 0.4404 and 0.4636.
* **Anchor advanced** 2026-11-07 → **2026-11-14** (10,920 / 5,323 → 11,376 / 5,568), a seven-day step
  with **no missing days and a complete death decomposition**.

---

## 9. Main uncertainties

1. **The only refreshed level benchmark is a model whose implied ascertainment moved 8 points in one
   release.** epiforecasts went 0.444 → 0.481 while its own infection centre moved ~1%, because
   confirmed cases grew 8.5% over the same window. I weighted it 15%; 0% gives a case median of
   **0.337**, 50% gives **0.411**.
2. **The institutional multiplier is now 94 days stale.** The WHO 3–4× triangulation has a data cut of
   12 August, over which reported cases rose from 4,665 to 11,376 (**+143.9%**:
   4,665 × 2.4386 = 11,376.0), and gives no method detail or interval. Nothing published since has
   restated a multiplier — the 15 November six-month coverage carries the 80%-outside-surveillance
   measure but no new factor.
3. **The two quantitative level estimates still disagree by roughly a factor of 1.4** (WHO 0.250–0.333
   against epiforecasts 0.439–0.524 at 30%), and the disagreement has *widened* this week.
4. **Positivity's second consecutive fall could be composition, not ascertainment.** The in-repo
   surveillance-under-load preprint finds positivity falling in Ituri but *rising* in North Kivu, and
   that testing volume does not independently explain short-term case counts once calendar time is
   adjusted for. The anchor week's provincial detail is consistent with that split (Ituri 25.6% on
   13 November against North Kivu 4% for new samples). I let the national fall drive only +0.005.
5. **The community-death share is contested three ways inside one week** — INSP 59.6%, Africa CDC
   ">65%", MSF "nearly two-thirds", AP "about one-third" — and it is the funnel's dominant input.
   Substituting 0.65 for 0.5959 at unchanged capture moves r_D by −0.021.
6. **The capture estimate hinges on a single reported day.** Ituri's 10 November line (102 alerts,
   75 burials, 16 bodies swabbed) is the difference between a 13% fall and a flat reading in combined
   swab coverage, and between funnel values of 0.4170 and 0.4636. My midpoint is a judgement, not a
   measurement.
7. **North Kivu's swab stream is only usable on two days.** The 9 and 11 November entries ("four
   bodies swabbed", "seven swabbed" against 66–71 burials) are implausible as totals; excluding them
   is a judgement that materially helps the death side.
8. **The cascade denominators are 5-day and cover different days.** The national laboratory record
   covers 8, 9, 12, 13, 14 November and the alert record 10–14 November; neither covers the whole
   anchor week, and provinces transmitting moved 6–7 of eight. Every national percentage is a floor.
9. **Backlog versus permanent loss, now with a large named case.** The >1,000 Cantine-Aloya contacts
   and the three untraced confirmed cases may partly be recovered; no in-repo source says whether any
   have been. A contact or case recovered later is reporting *delay*; one never recovered is permanent
   loss. The same ambiguity applies to Ituri's one-day loss of 6,212 contacts under follow-up.
10. **Named, unquantified outages.** Bafwasende's suspension and destroyed centre, the Lolwa arson and
    Fataki suspension, the Yakoma laboratory outage, the Tshopo reagent stock-out, the Kasenyi,
    Butembo and Katwa strikes, the Butuhe closure, and the Djugu/Irumu road and bridge collapse. None
    is given a headcount, a coverage share or a duration anywhere in the repo.
11. **The funnel is recursively calibrated.** Each week's s and c are re-derived from the *previous*
    week's chosen r_D, so the funnel inherits last week's level. Part of this week's funnel movement is
    that inheritance rather than new information.
12. **The implied true eventual CFR (~41.9%, 40.9–43.2% across combinations) sits above the pooled
    meta-analytic CI upper of 40.2%.** If that pooled figure is the better guide to φ_t, the chosen
    pair under-states deaths' relative ascertainment and the death median belongs nearer 0.46 —
    inside the lo10–hi10 band but above the chosen median.
13. **Whether "true size of the epidemic" means cases or cases-and-deaths.** It is read here as
    **cases**; if it also covered deaths, the death reporting rate would sit near 0.25–0.33 — at or
    below the 10th percentile of the death distribution — and r_D/r_C would collapse to ~1. The same
    report's remark about "higher relative ascertainment of fatal outcomes" argues for the cases-only
    reading, as does the epiforecasts CFR posterior, which implies r_D/r_C ≈ 0.95–1.06.
14. **φ_r (censoring adjustment).** The 10-to-11-day death-lag choice is coarse; φ_r anywhere in
    [0.507, 0.532] is defensible, which moves r_D/r_C between ~1.28 and ~1.35 at φ_t = 0.395 and hence
    the CFR-linked death level between ~0.461 and ~0.484.
15. **No serology anywhere in the repo for this outbreak.** "True cases" therefore means *true
    symptomatic infections meeting the case definition*; a material asymptomatic fraction would push
    the case reporting rate lower. The epiforecasts figure is for *infections*, so the two are not
    strictly the same quantity — another reason not to weight it more heavily.
16. **The anchor is three days behind the forecast date.** Nothing for 15–17 November is in the series.
    This does not bias the nowcast (which is keyed to the anchor), but the news layer runs to
    16 November while the operational layer stops at 14 November.
17. **Mobility layers are structural, not observational.** The mirror is unchanged since 2026-07-27.
    They support the *where* of under-observation but cannot quantify a reporting rate.

---

## 10. Self-check performed

* **Range:** `reporting_rate` ∈ (0,1] on both metrics (0.236–0.672); `underreporting_rate` ∈ [0,1)
  (0.328–0.764); `underreporting_factor` ≥ 1 (1.49–4.24). ✔
* **Cross-quantity coherence** — same distribution under monotone transforms, bounds swapped, checked
  on the median and every one of the 18 bounds per metric:
  * **Cases.** 1 − 0.359 = 0.641 ✔; `underreporting_rate` lo90 = 1 − `reporting_rate` hi90 =
    1 − 0.542 = 0.458 ✔; 1 − 0.482 = 0.518, 1 − 0.451 = 0.549, 1 − 0.429 = 0.571, 1 − 0.411 = 0.589,
    1 − 0.398 = 0.602, 1 − 0.386 = 0.614, 1 − 0.376 = 0.624, 1 − 0.367 = 0.633, 1 − 0.351 = 0.649,
    1 − 0.343 = 0.657, 1 − 0.334 = 0.666, 1 − 0.325 = 0.675, 1 − 0.315 = 0.685, 1 − 0.304 = 0.696,
    1 − 0.291 = 0.709, 1 − 0.271 = 0.729, 1 − 0.236 = 0.764 ✔.
    Factors: 1/0.542 = 1.8450→1.85, 1/0.482 = 2.0747→2.07, 1/0.451 = 2.2173→2.22,
    1/0.429 = 2.3310→2.33, 1/0.411 = 2.4331→2.43, 1/0.398 = 2.5126→2.51, 1/0.386 = 2.5907→2.59,
    1/0.376 = 2.6596→2.66, 1/0.367 = 2.7248→2.72, 1/0.359 = 2.7855→2.79, 1/0.351 = 2.8490→2.85,
    1/0.343 = 2.9155→2.92, 1/0.334 = 2.9940→2.99, 1/0.325 = 3.0769→3.08, 1/0.315 = 3.1746→3.17,
    1/0.304 = 3.2895→3.29, 1/0.291 = 3.4364→3.44, 1/0.271 = 3.6900→3.69, 1/0.236 = 4.2373→4.24 ✔.
  * **Deaths.** 1 − 0.446 = 0.554 ✔; 1 − 0.672 = 0.328, 1 − 0.605 = 0.395, 1 − 0.568 = 0.432,
    1 − 0.543 = 0.457, 1 − 0.523 = 0.477, 1 − 0.505 = 0.495, 1 − 0.489 = 0.511, 1 − 0.474 = 0.526,
    1 − 0.460 = 0.540, 1 − 0.433 = 0.567, 1 − 0.420 = 0.580, 1 − 0.406 = 0.594, 1 − 0.393 = 0.607,
    1 − 0.379 = 0.621, 1 − 0.362 = 0.638, 1 − 0.345 = 0.655, 1 − 0.324 = 0.676, 1 − 0.295 = 0.705 ✔.
    Factors: 1/0.672 = 1.4881→1.49, 1/0.605 = 1.6529→1.65, 1/0.568 = 1.7606→1.76,
    1/0.543 = 1.8416→1.84, 1/0.523 = 1.9120→1.91, 1/0.505 = 1.9802→1.98, 1/0.489 = 2.0450→2.05,
    1/0.474 = 2.1097→2.11, 1/0.460 = 2.1739→2.17, 1/0.446 = 2.2422→2.24, 1/0.433 = 2.3095→2.31,
    1/0.420 = 2.3810→2.38, 1/0.406 = 2.4631→2.46, 1/0.393 = 2.5445→2.54, 1/0.379 = 2.6385→2.64,
    1/0.362 = 2.7624→2.76, 1/0.345 = 2.8986→2.90, 1/0.324 = 3.0864→3.09, 1/0.295 = 3.3898→3.39 ✔.
  (All within 3-dp / 2-dp rounding; the upper tail of `reporting_rate` is the lower tail of the other
  two quantities, as required.)
* **Ordering** `lo90 ≤ lo80 ≤ … ≤ lo10 ≤ median ≤ hi10 ≤ … ≤ hi90` verified row by row on all 6 rows. ✔
* **Case/death difference justified from the evidence** (§3, §5, §6): r_D/r_C = 1.242 at the median,
  derived from φ_r/φ_t and cross-checked against the funnel, the swab-coverage data on both
  conventions, the community-death share (INSP, Africa CDC and MSF) and the WHO-cited 86% North Kivu
  community-death figure. ✔
* **6 rows** (3 quantities × 2 metrics), `country` = `DRC`, `anchor_date` = 2026-11-14 on every row;
  header exactly
  `forecast_date,anchor_date,country,metric,quantity,lo90,lo80,lo70,lo60,lo50,lo40,lo30,lo20,lo10,median,hi10,hi20,hi30,hi40,hi50,hi60,hi70,hi80,hi90`;
  rates to 3 dp, factors to 2 dp; **no** `horizon` / `days_from_anchor` columns. ✔
* **Every current-outbreak figure traces to a file listed in §1**, and every CSV value traces to the
  construction in §4 and §5. All arithmetic done by hand and shown; **no scripts or code were run**. ✔
