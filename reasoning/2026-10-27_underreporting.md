# Present-state underreporting nowcast — 2026 Bundibugyo virus disease outbreak, **DR Congo only**

**forecast_date:** 2026-10-27 (pipeline runtime contract)
**Information cutoff (shared issue time):** 2026-10-27T00:00:00Z
**Output:** `/home/user/Ebola-Forecast-Claude-all-data/forecasts/underreporting/2026-10-27.csv`
**Prior (in-repo, revisited and scored, not copied):**
`reasoning/2026-10-20_underreporting.md` + `forecasts/underreporting/2026-10-20.csv`
(no `prior_forecasts/` mount this run)

This is a **present-state nowcast keyed to `anchor_date`** of the *permanent* undercount — the share of
true BDBV cases (by symptom onset) and true BDBV deaths (by date of death) up to `anchor_date` that is
**never** reported as a confirmed case / confirmed death, *including* reports that arrive after the
anchor. Reports still pending are **not** underreporting here; reporting delay is the separate
late-reporting task. It is **not** a +1..+4 forecast of counts, regime or spillover, and it has **no**
horizon columns. `country` = `DRC`; Uganda, Kenya, Nigeria, France and Germany are out of scope.

All arithmetic below was done by hand and is shown. No scripts or code were run. Operational
biological, laboratory or clinical-protocol detail in any source was deliberately not read into this
analysis; only population-level surveillance quantities are used.

---

## 1. Sources actually read this run (all in-repo)

| File | Used for |
|---|---|
| `data/processed/DRC_numerical_data_daily.csv` | DRC daily cumulative confirmed cases / deaths / recoveries / suspects. Series now runs to **2026-10-24 (9,964 / 4,841)**; recoveries **2,670**, suspects in isolation **1,008**. Six new dated rows since the previous anchor (19–24 October), **with no gaps**. The 7–8 October case/death cells remain blank. Suspected-case column still frozen at 2026-08-04 (270), suspected-death column at 2026-07-11 (91), suspects-under-investigation at 2026-08-04 (13,393). |
| `data/processed/DRC_numerical_data_daily_metadata.json` | Provenance (INRB-UMIE/BDBV2026-Data mirror of INSP sitreps). GitHub series `latest_date` **2026-10-21** (9,765 / 4,727 / 2,618 / 1,091); `insp_fallback` for **2026-10-24** (SitRep **N°163**); `insp_gap_fallbacks` for **2026-10-20** (N°159), **2026-10-22** (N°161) and **2026-10-23** (N°162). No new `github_parser_conflict` this round. The defective 7–8 October parser records ("4" cases / "2" deaths) remain in the metadata and the corresponding CSV cells remain blank, which is the correct handling. |
| `data/spread-summaries/spread_summary.json` | DRC national record (line 1068) with INSP daily narratives **N°158–N°163 (19–24 October)**, each giving the day's new confirmed cases, the community / intra-CTE split of confirmed deaths and the day's national samples analysed and positives; provincial records Ituri (2131) and Nord-Kivu (6420) to 24 October; zone records Bunia (4545), Rwampara (3692), Mongbwalu (2874), Nizi (9150), Bambu (8447), Nyankunde (5377), Butembo (7088), Katwa (7826), Oicha (10800), Beni (11814), Sud-Kivu (9896). **WHO AFRO external situation report 23, data as of 19 October, is new in the repo this round** and is the first independent weekly check since report 21. |
| `data/npi-summaries/npi_summary.json` | National alert cascade 19–24 October (line 938); national contact listing/follow-up 19–24 October (2070); Ituri safe-burial alerts, burials and post-mortem swabs 19–24 October (3043); North Kivu safe-burial alerts/burials/swabs 19–24 October (15261); national and provincial laboratory throughput and positivity 19–24 October (3966); Ituri IPC ring opening 19–24 October (14553); case-holding capacity (5082) and admissions/occupancy (6320); point-of-entry traveller volumes (8191); decontamination (9530); risk-communication completeness (11051). |
| `data/context-summaries/context_summary.json` | Laboratory-positivity record with the standing institutional reading that **"testing continues to reach only a fraction of the infections occurring"** (line 36993); Ituri data-quality record carrying confirmed deaths "to be allocated" by health zone (15585, **last updated at 493 on 16 October — not refreshed this round**); the earlier reconciliation record (4692); health-worker toll, where **WHO's key figures for 4 October (245 health-worker cases, 47 health-worker deaths) are still the latest in the repo** (692); the **Mongbwalu retrospective record review** — 45 community deaths (26 CECA 20, 19 Mongbwalu) "that had not previously been notified, indicating substantial under-ascertainment of community deaths" (3924, unchanged). |
| `data/pharma-summaries/pharma_summary.json` | Case-management capacity at the anchor: Ituri **422 patients hospitalised at 40% occupancy (24 Oct)** after 88 admissions against 76 exits, 397 on 23 Oct, 151 admissions (all suspected cases) against 104 exits on 21 Oct (line 2395); **blood remained insufficient in Ituri on 21, 22 and 24 October**, with blood products insufficient at HGR Katwa in North Kivu (4112); free-of-charge-care medicine distribution continuing in targeted Ituri zones with a **subsidy deficit persisting in the seven most affected Haut-Uélé zones** (323); survivor follow-up reaching only **472 of 717 cured patients (65.8%)** with the Bunia clinic overused and some inputs out of stock (4744). |
| `data/web_research/flexible_summary.json` | Benchmarks, all **unchanged** this round: **WHO Secretariat IHR EC triangulation "3 to 4 times larger"** (line 5280; meeting 18 Aug, report 28 Aug; assessment period 17 May – 12 Aug; `confidence: high`), with mortality treated as the more reliable growth indicator (mortality-based Rt 1.55); pooled BDBV CFR **32.8% (25.8–40.2)** (6526); EID 2007 reanalysis under-ascertainment-adjusted CFR **31.4% (21.8–42.8) pre / 25.1% (16.3–34.6) post** (7355); historical-benchmark band 25–36% (Uganda 2007-08) and 34–58% (DRC 2012) (6553); 2025 Sudan-virus mortality-surveillance yield (**21.4%** of cases found through death-alert investigations, 8243); the "detection ceiling" preprint (478). No new record on outbreak size. |
| `data/web_research/other_findings_summary.json` | **Burden-gap record refreshed for the first time in six weeks** (`end_date` now **2026-10-26**, line 361): on top of the WHO 2–4× / Africa CDC "30 to 40 percent detected" / "three times" items, **Geographical (26 October 2026) reports an anonymous doctor suggesting official case counts could be understated by three to four times, which the magazine itself flags as unverified**. Also the funding-accountability record (4188): **72 of 97 implementing structures still barred from field operations** as of 19–20 October, with INSP disputing Africa CDC's figures but no resolution; the North Kivu governor's death-toll record (4418). |
| `data/web_research/effectiveness_summary.json` | Contact-tracing-coverage record refreshed to **2026-10-26** (line 500): **North Kivu 15,974 of 19,511 active contacts followed on 22 October (≈82%)**, up from 79% mid-October; Radio Okapi (19 Oct) gives 80% national follow-up on ministry data to 17 October; **Geographical (26 Oct): "weak contact tracing means authorities may not know the true scale of the outbreak"**; no new share-of-expected-contacts figure. New operational records: **unlimited responder-pay strike at Nia-Nia (Ituri) from 22–23 October suspending epidemiological surveillance, risk communication and IPC**, with a 48-hour ultimatum at Rwampara (6110); **Katwa PPE stockout, too few treatment beds and withdrawal of support partners** (6148); **Nord-Ubangi, the eighth province, has no treatment centre, and confirmed patients escaped in Nord-Ubangi, Bafwasende (3 of 19 cases) and Alimbongo (3)** (6224); **Katwa surveillance reports a week-on-week fall in deaths outside health facilities, attributed to patients now accepting referral** (6314); Tumaini/MATUMAINI ring-vaccination trial launched at Bunia 23 October (6185). |
| `data/web_research/acceptance_summary.json` | **Two clandestine burials in Rughenda, Butembo (22–23 October), carried out "to escape examination by Ebola response teams"** (line 5735); **confirmed patients absconding in three provinces with community non-cooperation in locating them** (5786); **a "responders are poisoning the water" rumour turning lethal at Bafwasende on 24 October — a nurse killed, a teacher wounded, responders withdrawn under police guard** (5706); Butembo clinicians thanking residents for trusting the centres "while acknowledging that not everyone agrees to go" (5872); church youth mobilisation warning members against resisting prevention measures (5900); survivors asking to be enlisted, citing stigma (5824). |
| `data/processed/README_bdbv2026_mobility_data.md` | Mobility mirror unchanged (manifest `checked_at` **2026-07-27T00:18:32Z**, review date 2026-09-17, snapshot unchanged since). Structural, not observational — supports the *where* of under-observation but cannot quantify a reporting rate. |

Applied external benchmarks are labelled where they appear (§3, §4, §5) and treated as uncertain. No
remembered or off-repo numbers are used.

---

## 2. Frame and anchor

**`anchor_date` = 2026-10-24** — the latest date on or before the cutoff on which the DRC series
reports cumulative confirmed cases or deaths. Verified directly against the CSV tail:

```
DRC,2026-10-19,9637,4646,2574,,,1029,
DRC,2026-10-20,9704,4687,2595,,,1041,
DRC,2026-10-21,9765,4727,2618,,,1091,
DRC,2026-10-22,9816,4757,2635,,,1130,
DRC,2026-10-23,9876,4803,2646,,,1018,
DRC,2026-10-24,9964,4841,2670,,,1008,
```

**Anchor values:** **9,964 cumulative confirmed cases** and **4,841 confirmed deaths**
(crude case fatality **48.59%**), from INSP situation report **N°163 for the reporting day of
24 October 2026** (88 new confirmed cases — Ituri 44, Nord-Kivu 39, Haut-Uélé 5 — and 38 confirmed
deaths of the day = 26 community deaths confirmed by post-mortem swab (14 Nord-Kivu, 11 Ituri,
1 Haut-Uélé) + 12 intra-CTE deaths (6 Ituri, 6 Nord-Kivu); 512 samples analysed, 88 positive, 17.2%).

**Series-quality reconciliation — the narrative, the CSV and WHO agree except on one day.**

| Date | Sitrep | New confirmed cases | Samples / positives | Community deaths | Intra-CTE deaths | Deaths of day | CSV cumulative |
|---|---|---|---|---|---|---|---|
| 19 Oct | N°158 | 85 | 514 / 85 (16.5%) | 29 | 15 | 44 | 9,637 / 4,646 |
| 20 Oct | N°159 | 67 | 462 / 67 (14.5%) | 23 | 18 | 41 | 9,704 / 4,687 |
| 21 Oct | N°160 | 71 | 580 / 71 (12.3%) | 23 | 18 | 41 | 9,765 / 4,727 |
| 22 Oct | N°161 | 51 | 545 / 51 (9.4%) | 12 | 18 | 30 | 9,816 / 4,757 |
| 23 Oct | N°162 | 60 | 450 / 60 (13.3%) | 31 | 15 | 46 | 9,876 / 4,803 |
| 24 Oct | N°163 | 88 | 512 / 88 (17.2%) | 26 | 12 | 38 | **9,964 / 4,841** |

Summation checks, all by hand:
* **Deaths.** 44+41+41+30+46+38 = **240**; 4,602 + 240 = 4,842 against the CSV's **4,841**. Daily CSV
  increments are 44, 41, **40**, 30, 46, 38 — the single unit of difference sits at **21 October**.
* **Community / intra-CTE.** 29+23+23+12+31+26 = **144**; 15+18+18+18+15+12 = **96**;
  144 + 96 = **240** ✓ (the narrative's own daily totals).
* **Cases.** 85+67+71+51+60+88 = **422**; 9,552 + 422 = 9,974 against the CSV's **9,964**. Daily CSV
  increments are 85, 67, **61**, 51, 60, 88 — again the whole discrepancy is at **21 October**, where
  the narrative says 71 new cases but its own stated cumulative ("9765 confirmed cases and 4727
  confirmed deaths") matches the CSV exactly. SitRep N°160 is therefore internally inconsistent by
  10 cases and 1 death; the **cumulative** figures agree with the series, so the anchor is unaffected.
  Recorded as a disagreement rather than silently reconciled.
* **Laboratory stream.** Daily national positives (85, 67, 71, 51, 60, 88) reproduce the narrative's
  daily new-case counts on **all six days**. The case series remains, in substance, the
  laboratory-positive series.
* **External corroboration of the count base — restored this round.** **WHO external situation
  report 23, data as of 19 October 2026**, gives cumulative national totals of **9,637 confirmed
  cases and 4,646 confirmed deaths (crude CFR 48.2%)** — **exactly** the CSV's 19 October row. The
  independent weekly check, 14 days stale a week ago, is now **5 days** from the anchor and matches to
  the unit.

**Where in-repo sources disagree (rule: WHO / national institute over aggregators).**
* **Counts.** INSP reaches the anchor; WHO report 23 corroborates it five days back to the unit.
* **Level benchmark.** The **WHO Secretariat's 3–4× triangulation** (`confidence: high`, data cut
  12 August) continues to govern over **Africa CDC's 30–40% detected / 3×** (wire-quoted,
  `confidence: med`, last restated 2 September). They intersect on **0.300–0.333**. The burden-gap
  record was **refreshed to 26 October** this round, but only with a **single anonymous clinician's
  3–4×**, which the publishing magazine itself flags as unverified; it adds no new method and no
  interval, but it is evidence that informed observers in the field at the end of October still see
  the same order of undercount.
* **Expected true CFR.** Four literature benchmarks conflict (pooled 32.8% (25.8–40.2); adjusted
  31.4% / 25.1%; Uganda 2007-08 25–36%; DRC 2012 34–58%). None is WHO/MoH, so none takes authority
  precedence; they are triangulated in §3.
* **Contact-tracing coverage** remains four unreconciled measures, never averaged: (a) share of
  *expected* contacts ever identified — **23%** (Africa CDC, 6 Oct) against **~7%** implied by the WHO
  420,000-expectation (25 Sep) and **16%** (AP, 21 Aug); (b) share of *listed* contacts seen (INSP
  **84.61%** over the anchor week; North Kivu **≈82%** on 22 Oct per Actualite.cd; ministry **80%** on
  data to 17 Oct); (c) *depth* of listing (**3.769** contacts per cumulative case at 24 October,
  against WHO's own note of 13); (d) share of cases arising **outside** monitored contacts (**>70%**,
  Africa CDC 6 Oct). Only (b) and (c) were refreshed this round.
* **North Kivu death count — partially resolved this round.** The provincial **governor** had given
  **1,252 deaths as of 17 October** against INSP's provincial **1,156** on the same date (+8.3%). INSP's
  North Kivu series has since reached **1,262 deaths on 24 October** (2,251 cases, 56.06%: 2,251 ×
  0.56064 = 1,262.0). The governor's 17 October figure is therefore matched by the official series
  roughly **six to seven days later**, which is much more consistent with a **lead/lag (delay)** gap
  than with a permanent provincial undercount. I treat the discrepancy as substantially a
  late-reporting phenomenon this week, which is a small **upward** correction to the death-side read
  relative to last week.
* **Alert-cascade completeness.** The number of provinces transmitting alert data moved **6 (19 Oct),
  7 (20 Oct), 5 (21 Oct), 5 (22 Oct), 5 (23 Oct), 4 (24 Oct)** of eight affected provinces, so the
  national cascade denominators below are **understated**, most of all on the anchor day itself.
* **Headline-indicator defects persist.** Suspected-case counter frozen at **270 since 4 August**,
  suspected-death counter at **91 since 11 July**, suspects-under-investigation at **13,393 since
  4 August**; health-worker key figures unchanged since **4 October**; Ituri's "to be allocated"
  death table not refreshed since **16 October (493)**; 7–8 October case/death cells still blank.

---

## 3. Shared CFR structure (input to both metrics)

**Observed at the anchor (2026-10-24).**

1. **Crude CFR:** 4,841 / 9,964. 9,964 × 0.48586 = 4,841.1 ⇒ **48.59%** (48.18% at the previous
   anchor). INSP's own narrative gives 48.6% ✓.
2. **Resolved-outcome CFR:** deaths 4,841, recoveries 2,670 ⇒ resolved **7,511**.
   7,511 × 0.64452 = 4,841.0 ⇒ **64.45%** (64.35% a week ago). Resolution completeness
   7,511 / 9,964 = **75.38%** (9,964 × 0.75381 = 7,511.0), up from 74.87%; cases with no recorded
   outcome 9,964 − 7,511 = **2,453 (24.62%)**.
3. **Increments since the previous anchor (6-day step, 18 Oct → 24 Oct):** cases 9,552 → 9,964 =
   **+412** (68.67/day, against 71.75/day over the previous eight-day window, **−4.3%**); deaths
   4,602 → 4,841 = **+239** (39.83/day against 33.25/day, **+19.8%**); deaths added per case added
   239 / 412 = **58.01%** (412 × 0.58010 = 239.0), against 46.34% a week ago. **Deaths accelerated
   sharply while cases flattened**, which is why the crude and censoring-adjusted CFRs both rose.
4. **Provincial and zone CFRs at the anchor (INSP tables, 24 October):** Ituri
   **7,179 / 3,355 = 46.73%** (7,179 × 0.46733 = 3,355.0); Nord-Kivu **2,251 / 1,262 = 56.06%**
   (down from 56.43%); best-ascertained large zones **Bunia 1,941 / 661 = 34.05%**,
   **Rwampara 1,183 / 417 = 35.25%**, **Nizi 839 / 306 = 36.47%**, **Bambu 218 / 48 = 22.02%**;
   worst **Katwa 659 cases with 61.1% at 22 Oct**, **Butembo 58.8% at 21 Oct**.
   Ituri + Nord-Kivu = 9,430 of 9,964 = **94.64%** of the caseload; Ituri alone **72.05%**.

**Censoring-adjusted CFR among *reported* cases (φ_r).** Deaths resolve faster than recoveries, so
48.59% is biased low and 64.45% biased high. Dividing the anchor death count by the case count at
several lags (all case values from the CSV; the blank 7–8 October rows no longer fall in the relevant
lag range, so the 10- and 11-day lags are now both available):

* 6-day lag: cases(18 Oct) = 9,552 ⇒ 9,552 × 0.50681 = 4,841.1 ⇒ **0.5068**
* 8-day lag: cases(16 Oct) = 9,415 ⇒ 9,415 × 0.51418 = 4,841.0 ⇒ **0.5142**
* 9-day lag: cases(15 Oct) = 9,348 ⇒ 9,348 × 0.51787 = 4,841.1 ⇒ **0.5179**
* **10-day lag: cases(14 Oct) = 9,277 ⇒ 9,277 × 0.52182 = 4,841.0 ⇒ 0.5218**
* **11-day lag: cases(13 Oct) = 9,212 ⇒ 9,212 × 0.52551 = 4,841.0 ⇒ 0.5255**
* 12-day lag: cases(12 Oct) = 9,144 ⇒ 9,144 × 0.52942 = 4,841.0 ⇒ **0.5294**
* 14-day lag: cases(10 Oct) = 8,978 ⇒ 8,978 × 0.53921 = 4,841.0 ⇒ **0.5392**

→ **φ_r ≈ 0.523 central** (midpoint of the directly observed 10- and 11-day lags, (0.5218 + 0.5255)/2
= 0.52365), **defensible range [0.507, 0.539]** — up from last week's 0.520 because deaths grew
+19.8%/day against cases −4.3%/day over the step.
**This is the allowance for deaths among recent cases that have not yet occurred or been reported** —
it is what keeps reporting delay from being read as underreporting.

**Expected/true CFR (φ_t) — labelled external benchmarks, all in-repo, all uncertain:** adjusted
**31.4% / 25.1%** (EID 2007 reanalysis); pooled **32.8% (25.8–40.2)**; historical bands **25–36%**
(Uganda 2007-08) and **34–58%** (DRC 2012); best-ascertained in-repo subgroup, frontline health
personnel, **47 / 245 = 19.18%** on WHO's 4 October key figures — **still the latest in the repo and
still with a death numerator unmoved since mid-September**, so it is used only as a soft argument that
φ_t is *not* at the top of its band; best-ascertained geographies **Bunia 34.05%**, **Rwampara
35.25%**, **Nizi 36.47%**, **Bambu 22.02%**.

**Chosen φ_t = 0.38 central, 0.28–0.50 — held unchanged for the sixth week.** The week's movements
again roughly cancel. Favourable: Ituri holds **~1,055 beds at 40% occupancy** (422 patients on
24 October, 397 on 23 October), so the epicentre is not capacity-constrained; the Katwa and Matanda
treatment centres are reported accepting referrals from outside their own zone; a ring-vaccination
trial began at Bunia on 23 October (no efficacy claim; cross-immunity against BDBV remains unproven in
every in-repo source, so this is **not** a CFR argument). Adverse: **blood remained insufficient in
Ituri on 21, 22 and 24 October** and blood products insufficient at HGR Katwa; **Katwa reports a PPE
stockout, too few treatment beds and withdrawal of support partners**; the free-care subsidy deficit
persists in Haut-Uélé's seven most affected zones; **72 of 97 implementing structures remain barred
from field operations**; there is still no licensed BDBV therapeutic. The three best-ascertained
Ituri zones all drifted **up** by 0.4–0.7 points (Bunia 33.40 → 34.05, Rwampara 34.53 → 35.25, Nizi
36.03 → 36.47), which argues mildly that φ_t is not below ~0.34 and keeps the uncertainty tilted
slightly **upward**, as last week's Nizi late-presentation finding also implied.

**Ratio of death- to case-reporting rates, r_D / r_C = φ_r / φ_t** (the censoring factor cancels,
because it applies to the reported and the true series alike):

| Reference for φ_t | Arithmetic | r_D / r_C |
|---|---|---|
| Historical upper (DRC 2012 band) 0.50 | 0.523 / 0.50 | **1.046** |
| Meta-analysis CI upper 0.402 | 0.523 / 0.402 | **1.301** |
| **Chosen φ_t 0.38** | 0.523 / 0.38 | **1.376** |
| Best-ascertained large zone (Bunia), crude-to-crude | 0.48586 / 0.34054 | **1.427** |
| Meta-analysis pooled point 0.328 | 0.523 / 0.328 | **1.595** |
| EID adjusted, pre-intervention 0.314 | 0.523 / 0.314 | **1.666** |
| EID adjusted, post-intervention 0.251 | 0.523 / 0.251 | **2.08** |
| Frontline-worker cohort (WHO 4 Oct), crude-to-crude | 0.48586 / 0.19184 | **2.53** (numerator stale) |

→ **r_D / r_C ≈ 1.376 central, 1.05–1.80 range.** Direction: **deaths remain better ascertained than
cases**, corroborated institutionally by the WHO Secretariat's IHR EC assessment, which uses mortality
rather than cases as its growth indicator "given higher relative ascertainment of fatal outcomes".
The ratio is deliberately kept *below* the zone- and cohort-derived values because health workers and
Bunia residents get earlier and better care.

---

## 4. DRC — cases

**Level anchors (labelled external benchmarks, all in-repo).**

1. **WHO Secretariat, second IHR EC meeting report** (meeting 18 Aug, report 28 Aug; assessment
   period 17 May – 12 Aug), `confidence: high`: "the true size of the epidemic is **3 to 4 times
   larger** than reflected by surveillance data" ⇒ reporting_rate **0.250–0.333**.
2. **Africa CDC via AP/ABC News, 2 September**, `confidence: med`: true cases "may be **three times**
   the recorded figure" ⇒ **0.333**.
3. **Africa CDC (Yap Boum) via AP, 21 August**, `confidence: med`: "only **30 to 40 percent** of cases
   have been detected" ⇒ **0.300–0.400**.
4. **WHO, 22–25 July**, `confidence: med`: two to four times / "more than double" ⇒ **0.250–0.500**.
5. **NEW — Geographical, 26 October 2026**, an anonymous clinician putting the undercount at
   **three to four times**, flagged unverified by the publisher ⇒ **0.250–0.333**, very low weight but
   the first *late-October* restatement.

(1), (3) and (5) intersect on **0.300–0.333**; (2) lands at **0.333**. The consensus point remains
**3×**, and it has now been restated, however weakly, five days before the anchor.

**Signals pointing UP (better ascertainment), measured over 19–24 October (6 days).**

| Signal | Arithmetic at the anchor week | Direction, magnitude |
|---|---|---|
| **National positivity fell sharply on much more testing** | Samples 514+462+580+545+450+512 = **3,063 = 510.5/day** against 446.25/day (**+14.4%**: 510.5 / 446.25 = 1.1440); positives 85+67+71+51+60+88 = **422**; positivity **422 / 3,063 = 13.78%** (3,063 × 0.1378 = 422.1), against **16.05%** last week | **Up, strong** — more tests per case found is the cleanest in-repo proxy for a widening net |
| **…and the fall is in the epicentre** | Ituri samples 278+227+272+232+225+257 = **1,491 (248.5/day, +21.0%:** 248.5 / 205.3 = 1.2104); positives 43+37+40+27+28+44 = **219**; **219 / 1,491 = 14.69%** (1,491 × 0.14688 = 219.0) against **18.34%**. Ituri holds **72.05%** of cumulative cases | **Up, strong** — last week this indicator moved the other way, and it was the main reason the case rate fell |
| **Listed-contact follow-up rose for the first time in a month** | Seen/under-follow-up: 24,679/31,725 (19 Oct), 24,017/30,130 (20), 28,615/33,736 (21), 25,005/28,067 (22), 32,023/36,218 (23), 32,697/37,552 (24) ⇒ **167,036 / 197,428 = 84.61%** (197,428 × 0.84607 = 167,038), against **79.03%** last week; daily rates 77.8 → 79.7 → 84.8 → 89.1 → 88.4 → 87.1% | **Up, strong** — still below the 95% threshold on every day, but a 5.6-point weekly gain |
| **Listing depth rose, reversing three weeks of decline** | Contacts under follow-up at the anchor **37,552** against 9,964 cumulative cases = **3.769 per case** (9,964 × 3.769 = 37,554), against 3.428, 3.531 and 3.868 in the three preceding weeks; WHO's own note is 13 | Up, moderate |
| **IPC ring opening recovered strongly** | Ituri opened/expected: 29/38, 21/31, 29/46, 25/41, 24/29, 35/38 ⇒ **163 / 223 = 73.09%** (223 × 0.73094 = 163.0), against **47.93%** last week; the anchor day itself was **35 of 38 (92.1%)** | **Up, strong** — the steepest single-indicator recovery of the week |
| **Timely transfer of validated suspects rose** | Transferred 272+293+255+261+236+237 = **1,554 of 2,892 investigated ⇒ 53.73%** (2,892 × 0.53734 = 1,554.0), against **47.56%** last week | Up, moderate |
| **Alert and validation volume grew again** | Alerts 3,184+3,856+3,210+3,104+4,068+3,023 = **20,445 = 3,407.5/day** against 3,223.9/day (**+5.7%**); validated suspects 556+663+481+451+549+424 = **3,124 = 520.7/day** against 498.5/day (**+4.4%**) | Up, small-to-moderate — on a *shrinking* number of transmitting provinces, so understated |
| **North Kivu contact coverage improved on an external measure** | Actualite.cd, provincial data for 22 October: **15,974 of 19,511 active contacts followed ≈ 82%**, against 79% (12 Oct) and 80% (ministry, 17 Oct) | Up, small |
| **Independent weekly corroboration restored** | **WHO external situation report 23 (data as of 19 October)** gives **9,637 / 4,646, CFR 48.2%** — the CSV's 19 October row to the unit. Report 21 was 14 days stale at the last anchor | Up, small — removes model risk that the series itself is drifting |

**Signals pointing DOWN (worse ascertainment).**

| Signal | Arithmetic / value at or near the anchor | Direction, magnitude |
|---|---|---|
| **Suspect investigation fell sharply** | Investigated 533+656+469+410+449+375 = **2,892 of 3,124 validated = 92.57%** (3,124 × 0.92574 = 2,892.0), against **97.97%** last week. **100 suspected cases left uninvestigated on 23 October** (85 North Kivu, 12 Ituri, 3 Tshopo) and **49 on 24 October** (34 North Kivu, 15 Ituri) | **Down, strong** — an uninvestigated validated suspect is a case that may never be confirmed |
| **Alert verification/classification slipped** | **23 October: only 3,427 of 4,068 alerts verified (84.2%)**, North Kivu carrying **626 unverified of 2,074, including 972 carried over from the previous day**; 20 October left **213 alerts without definitive classification** (210 Nord-Ubangi, 3 Sud-Ubangi). Across the week ≈**854 of 20,445 (4.18%)** unverified or unclassified ⇒ completeness ≈**95.8%**, against 97.79% | Down, moderate |
| **Cascade reporting base narrowed** | Provinces transmitting alert data: **6, 7, 5, 5, 5, 4** of eight affected; on the anchor day only **four**. Transferred suspects were **none of 24** validated in Bas-Uélé (23 Oct), **none of 26** (21 Oct) and **1 of 12** in Tshopo | **Down, moderate** — the national aggregates above are floors, and the newest provinces are the least covered |
| **A surveillance pillar was switched off inside the anchor window** | **Open-ended responder strike at Nia-Nia (Mambasa, Ituri) from 22–23 October**, suspending **epidemiological surveillance, risk communication and IPC** in the zone over ~3 months of unpaid bonuses, with Radio Okapi noting Ebola spreading in health areas on the outskirts of Mambasa centre while the pillars are stopped; a parallel **48-hour ultimatum at Rwampara (Bunia)**, 77 days without bonuses, with payments to community relays blocked | **Down, strong but unquantified** — a named, dated, zone-level detection outage |
| **Response-capacity shock unresolved** | **72 of 97 implementing structures still barred from field operations** (19–20 October), with INSP and Africa CDC disputing the underlying figures and no resolution reported. No in-repo source quantifies what share of field activity they represent | Down, strong but unquantified |
| **Violence drove responders out of a zone on the anchor day** | A **"responders are poisoning the water" rumour turned lethal at Bafwasende on 24 October** — a nurse killed, a teacher wounded, responders withdrawn under police guard | Down, moderate |
| **Confirmed patients escaping, and communities not helping to find them** | **3 of 19 cases escaped at Bafwasende (Tshopo)**, 3 at Alimbongo (North Kivu), 1 at Wapinda (Nord-Ubangi); the Bafwasende chief doctor regrets that the community is not helping responders find them | Down, small for *cases* (these are already confirmed) but it signals the care-seeking environment |
| **Geographic extension into thin coverage** | **Nord-Ubangi, the eighth province, has no Ebola treatment centre**; WHO report 23 lists **66 affected health zones**, of which **16 had no new confirmed case in the 21 days to 19 October**, and reports "escalating insecurity, population displacement and restricted humanitarian access threaten surveillance and response operations" | Down, small-to-moderate |
| **Care-seeking barriers persist** | Butembo clinicians thank residents for trusting the centres **"while acknowledging that not everyone agrees to go"**; church youth mobilisation in Butembo has to warn members **against resisting prevention measures**; survivors report stigma; the **Nizi study** (15 Oct) remains the standing finding that most patients first self-treat for malaria or consult a traditional healer and reach care only when irreversible | Down, moderate |
| **The level benchmark was restated, not relaxed** | **Geographical (26 October)**: an anonymous doctor puts the undercount at **3–4×** and the magazine reports that **"weak contact tracing means authorities may not know the true scale of the outbreak"**. Weak evidence, but it is the only *late-October* read and it does not point to improvement | Down (as a cap on optimism), small |
| **Analysis-base defects persist** | Suspected-case counter frozen at **270 since 4 August**, suspected-death counter at **91 since 11 July**, suspects-under-investigation at **13,393 since 4 August**; health-worker figures unchanged since 4 October; 7–8 October case/death cells still blank; SitRep N°160's daily counts for 21 October do not reconcile with its own cumulative totals (−10 cases, −1 death) | Down (documentation / comparability) |

**Signals the permitted evidence does not let me assess.** No serosurvey of the affected population
exists anywhere in the repo for this outbreak, so "true cases" means *true symptomatic infections
meeting the case definition*, not true infections. No capture–recapture or line-list-completeness
study for the 2026 outbreak exists in the repo. No in-repo source quantifies the operational effect of
removing 72 of 97 implementing structures from the field, of the Nia-Nia pillar suspension, or of the
Bafwasende withdrawal. No share-of-expected-contacts figure was refreshed this round.

**Chosen distribution — DRC cases `reporting_rate`:** median **0.333**, 50% CI **[0.288, 0.382]**,
90% CI **[0.217, 0.489]** → factor median **3.00×**, 90% **2.04×–4.61×**.

*Construction.* The median moves **up by 0.004**, from 0.329 to **exactly the 3× consensus point**
(0.333) on which the WHO Secretariat's upper bound, Africa CDC's 2 September restatement, the upper
end of Africa CDC's 21 August band and the new 26 October restatement all converge. The reasoning is
that this week, for the first time in several, the **detection-side indicators moved together and in
the favourable direction**:

* **Diagnostic yield improved where it matters.** National positivity 16.05% → **13.78%** on **14.4%**
  more throughput, and the improvement is concentrated in **Ituri** (18.34% → **14.69%** on **21.0%**
  more throughput), which holds **72.05%** of cumulative cases. Last week the same indicator moved the
  other way and was the main reason the rate fell; it has now reversed.
* **Three independent cascade steps corroborate it.** Listed-contact follow-up 79.03% → **84.61%**,
  listing depth 3.428 → **3.769** contacts per case, IPC ring opening 47.93% → **73.09%**, timely
  transfer 47.56% → **53.73%**. Last week *all* of these fell; this week *all* of them rose. That
  joint movement is what distinguishes this from a one-indicator positivity wobble, and is why I have
  allowed a move at all given the in-repo preprint's warning that positivity needs corroboration.
* **The external check returned.** WHO report 23 reproduces the series exactly at 19 October.
* **Against all that**, investigation of validated suspects fell 97.97% → **92.57%** with 100 and 49
  suspects left uninvestigated on the last two days, alert verification slipped to 84.2% on
  23 October, the cascade's reporting base narrowed to four of eight provinces on the anchor day, a
  **surveillance pillar was suspended at Nia-Nia from 22–23 October**, responders were **withdrawn
  from Bafwasende on the anchor day after a fatal attack**, the 72-of-97 suspension is unresolved, and
  the only late-October level statement in the repo still says **3–4×**.

The move is therefore **capped at the 3× point** rather than pushed above it: a week of better
conversion does not by itself undo a benchmark that three institutions have put at 3–4× and that was
restated (weakly) five days before the anchor, and the week's gains came with real, named detection
outages. Cases also **flattened (−4.3%/day) while WHO report 23 describes "renewed intensification of
transmission"** over 29 September – 19 October (+10.4% reported cases, +7.5% reported deaths across
21-day windows) — a combination that argues against reading the full positivity fall as ascertainment
gain.

*Intervals.* The 50% interval **[0.288, 0.382]** spans the interior of the WHO 3–4× band and reaches
into the upper half of Africa CDC's 30–40%. The lower tail carries the WHO 4× bound together with the
23%-of-expected-contacts / >70%-of-cases-outside-contacts readings, the uninvestigated-suspect gap,
the Nia-Nia suspension and the possibility that the partner suspension degrades detection materially.
The upper tail carries the "more than double" reading of the July WHO statement combined with the
simultaneous improvement in positivity, follow-up, listing depth, ring opening and transfer. 90% width
in rate space **0.272** (0.489 − 0.217), **narrower** than last week's 0.282, because (i) WHO's
independent weekly series updated and matched the CSV to the unit, and (ii) five cascade indicators
moved coherently rather than in opposite directions. It is not narrowed further because the Nia-Nia
outage, the Bafwasende withdrawal and the 72-of-97 suspension are all entirely unquantified in-repo.

**Implied true cumulative cases (context only):** 9,964 / 0.333 = **≈29,920**
(50%: 26,080–34,600; 90%: 20,380–45,920).

---

## 5. DRC — deaths

| Signal | Arithmetic / value | Direction, magnitude |
|---|---|---|
| **Community-death share fell markedly, with a favourable decomposition** | INSP daily community/total confirmed deaths, 19–24 Oct: 29/44, 23/41, 23/41, 12/30, 31/46, 26/38 ⇒ **144 / 240 = 60.00%**, against **64.66%** last week. Decomposed: community confirmed deaths **21.50 → 24.00/day (+11.6%)**; deaths inside treatment centres **11.75 → 16.00/day (+36.2%)**. Both rose, but deaths inside centres rose three times faster, so the share outside fell. Africa CDC's "at least 60%" (6 Oct) is now exactly met rather than exceeded | **Up, strong** — the single most favourable death-side movement of the week |
| **Independent qualitative corroboration of that shift** | Radio Moto (22 Oct) reports the Katwa health zone surveillance supervisor saying a week-on-week comparison showed **fewer deaths outside health facilities**, attributed to patients now accepting referral to the Katwa and Matanda treatment centres, including from outside their own zone | Up, weak but directly on-mechanism |
| **Ituri post-mortem swab coverage of burial alerts fell, reversing two weeks of gains** | Alerts/burials/swabs: 115/85/86-of-104 (19 Oct), 86/54/53-of-71 (20), 87/51/50-of-70 (21), 76/47/— (22, swabs not published), 71/47/47 (23), 78/56/56 (24). On the five days with swab data: alerts **437**, swabs **292** ⇒ **66.82%** (437 × 0.66819 = 292.0), against **72.15%** last week on the same convention. On a **new-alert** basis (stripping the 6+9+11+8 = 34 carried-over alerts on those days: 403 new) coverage is **292 / 403 = 72.46%**, against 78.95% | **Down, moderate-to-strong** — the mechanism that maps most directly to community capture |
| **Ituri burial completion slipped again** | Burials carried out **340 / 513 = 66.28%** (513 × 0.66277 = 340.0) across all six days, against 68.44%; on the anchor day **22 of 78 (28.2%) could not be carried out**, with **resistance recorded at Bambu, Mangala and Fataki**; 21–23 failed burials a day on 19–21 October | Down, moderate |
| **North Kivu stopped swabbing every newly alerted death, and the backlog persisted** | New alerts/burials/swabs: 53/48/52 (19 Oct, with 40 alerts carried over), 67/53/66 (20), 76/64/64 (21), 61/61/59 (22), 64/57/60 (23), 61/53/61 (24). **Swabs 362 of 382 new alerts = 94.76%** (382 × 0.94764 = 362.0), against **100%** last week; **44, 57, 45 and 50 burials carried over** on 19, 20, 21 and 24 October; bodies unswabbed at Vuhovi (19 Oct) and at Musienene because of family resistance (20 Oct) | **Mixed, slightly down.** Swabbing of newly notified deaths remains near-complete; the carried-over backlog is a **delay** signal (late-reporting task), except where a backlogged body is ultimately buried unswabbed, which is permanent loss |
| **Combined swab coverage of alerted deaths fell** | On the five days with data in both provinces, new-alert basis: (292 + 303) / (403 + 321) = **595 / 724 = 82.18%** (724 × 0.82182 = 595.0), against **86.45%** last week | Down, moderate — and an upper-bound-style indicator, since deaths never alerted are invisible to it |
| **Direct, dated evidence of deaths deliberately hidden** | **Two clandestine burials in the Rughenda quarter of Butembo (one on 22 October in the Misebere health area, buried at night in the Lusovovu cemetery), reported as carried out "to escape examination by Ebola response teams"**, with those responsible unidentified and a security rather than engagement response | **Down, moderate** — the clearest in-repo instance this round of the never-reported-death mechanism |
| **Probable and never-notified deaths excluded from confirmed counts** | The national cumulative *suspected deaths* series has been **frozen at 91 since 11 July**; the in-repo **Mongbwalu record review** found **45 community deaths (26 CECA 20, 19 Mongbwalu) never notified at all**, read in `context_summary.json` as "substantial under-ascertainment of community deaths" | Down — standing structural evidence, unchanged this round |
| **Deaths grew far faster than cases** | Deaths/day 33.25 → **39.83 (+19.8%)** against cases/day 71.75 → **68.67 (−4.3%)**; deaths added per case added 46.34% → **58.01%**. Part of this is the death stream catching up (more deaths surfacing per case), part is genuine severity | **Mixed — up for the death channel specifically**, because it is the fatal stream that is finding more, but it also raises φ_r and therefore r_D/r_C |
| **The death channel still carries roughly a third of case detection** | 24 October: of 424 validated suspected cases nationally, **119 were dead and 305 living (28.1%)**. 19 October: Ituri's 43 positives were 28 living and 15 deaths (34.9%); North Kivu's 33 were 22 living and 11 deaths (33.3%). The in-repo 2025 Sudan-virus benchmark put the analogous yield at **21.4%** | Context: the death stream remains a separate, comparatively productive detection channel, which is why r_D > r_C |
| **A provincial external death count is now explained as delay, not undercount** | The North Kivu **governor's 1,252 deaths as of 17 October** sat 8.3% above INSP's 1,156 for the same date; INSP's provincial series reached **1,262 on 24 October**, i.e. the governor's figure is matched by the official count about **six to seven days later** | **Up, small** — it removes a down-signal I carried last week |
| **Care capacity: epicentre slack, growth province still constrained** | Ituri **~1,055 beds at 40% occupancy** (422 patients, 88 admissions against 76 exits on 24 October). **Katwa (North Kivu) reports a PPE stockout, too few treatment beds and withdrawal of support partners**; blood products insufficient at HGR Katwa; blood insufficient in Ituri on 21, 22 and 24 October | Flat-to-slightly-down — this leg earns the funnel's "capture inside ≈ 0.95" assumption but did not improve |
| **Confirmed patients absconding** | 3 of 19 cases escaped at Bafwasende, 3 at Alimbongo, 1 at Wapinda (a province with **no treatment centre**), with community non-cooperation in locating them | Down, small — an absconded confirmed case who dies in the community may never be registered as a confirmed death |
| **CFR structure (§3)** | r_D / r_C ≈ **1.376** (1.05–1.80); WHO's own IHR EC assessment treats deaths as the **more reliably ascertained** stream | Deaths better ascertained than cases, moderately |

**Bottom-up funnel, recalibrated to the observed 60.00% community share.** Let s = true share of
deaths occurring outside designated treatment/transit centres, c = capture there, capture inside
= 0.95. Then r_D = s·c + 0.95(1−s), and the *observed* share outside, s·c / r_D, must equal **0.6000**:

* s·c = 0.60 r_D and 0.95(1−s) = 0.40 r_D ⇒ s·c / [0.95(1−s)] = 0.60 / 0.40 = **1.50**
  ⇒ **s·c = 1.425 (1−s)** (0.95 × 1.50 = 1.425).
* Last week's chosen point (r_D = 0.458, observed share 0.6466) implies
  s·c = 0.6466 × 0.458 = **0.296143** and 0.95(1−s) = 0.3534 × 0.458 = **0.161857**
  ⇒ 1−s = 0.170376 ⇒ **s = 0.829624**, **c = 0.296143 / 0.829624 = 0.356955**.
* **(a) Holding c = 0.356955:** s(0.356955 + 1.425) = 1.425 ⇒ s = 1.425 / 1.781955 = **0.799683**;
  r_D = 0.356955 × 0.799683 + 0.95 × 0.200317 = 0.285452 + 0.190301 = **0.4758**
  (check 0.285452 / 0.475753 = 0.6000 ✓).
* **(b) Holding s = 0.829624:** c = 1.425 × 0.170376 / 0.829624 = 0.242786 / 0.829624 = **0.292646**;
  r_D = 0.242786 + 0.161857 = **0.4046** (check 0.242786 / 0.404643 = 0.6000 ✓).
* **(c) c scaled by the measured change in Ituri swab coverage (66.82 / 72.15 = × 0.92613 ⇒
  c = 0.330587):** s = 1.425 / (0.330587 + 1.425) = 1.425 / 1.755587 = **0.811697**;
  r_D = 0.330587 × 0.811697 + 0.95 × 0.188303 = 0.268335 + 0.178888 = **0.4472**
  (check 0.268335 / 0.447223 = 0.6000 ✓).
* **(d) c scaled by the combined new-alert swab-coverage change (82.18 / 86.45 = × 0.950607 ⇒
  c = 0.339324):** s = 1.425 / 1.764324 = **0.807677**; r_D = 0.339324 × 0.807677 + 0.95 ×
  0.192323 = 0.274058 + 0.182707 = **0.4568** (check 0.274058 / 0.456765 = 0.6000 ✓).

→ The funnel identifies r_D only up to one assumption, and this week the four readings **span
0.405–0.476**, wider than last week's 0.459–0.476, because the community share moved 4.7 points. The
two empirically best-supported readings are **(c)** and **(d)** — they are the only ones that use the
*measured* change in community-leg capture rather than assuming it away — and they give
**0.4472–0.4568, midpoint 0.4520**. Both imply that **s fell** (0.830 → ~0.81, fewer deaths occurring
outside centres, the favourable movement) **while c fell** (0.357 → ~0.33–0.34, worse swab coverage of
those that do, the adverse movement), which is exactly what the two primary data streams say.

**Chosen distribution — DRC deaths `reporting_rate`:** median **0.455**, 50% CI **[0.386, 0.533]**,
90% CI **[0.297, 0.678]** → factor median **2.20×**, 90% **1.47×–3.37×**.

*Construction.* Two independent constructions bracket the choice: the **CFR link** gives
1.3763 × 0.333 = **0.4583** (0.333 × 1.3763 = 0.45831), and the **funnel's measured-capture readings**
give **0.4472–0.4568**, midpoint 0.4520. The chosen median **0.455** sits between them, slightly below
the CFR link and slightly above the funnel midpoint, because:

1. the community-death share fell 4.7 points **with the right decomposition** (CTE deaths +36.2%/day
   against community deaths +11.6%/day), corroborated independently by the Katwa supervisor's report
   of patients accepting referral — a genuine shift of deaths into the near-complete-capture leg; and
2. the North Kivu governor's death count, which I carried last week as a down-signal, is now matched
   by the official series six to seven days later, i.e. it was **delay, not permanent undercount**;
3. but community-leg capture itself deteriorated — Ituri swab coverage 72.15% → **66.82%**, combined
   new-alert coverage 86.45% → **82.18%**, North Kivu 100% → **94.76%**, Ituri burial completion
   68.44% → **66.28%** with resistance at three named sites on the anchor day — and
4. there is new, dated, explicit evidence of **deaths deliberately hidden from the response**
   (two clandestine burials at Butembo, 22–23 October), plus confirmed patients absconding in three
   provinces and a suspected-death counter frozen since 11 July.

The chosen median implies r_D / r_C = 0.455 / 0.333 = **1.3664** (0.333 × 1.3664 = 0.45501), i.e. an
implied φ_t of 0.523 / 1.3664 = **0.3828** — marginally *above* the 0.380 central assumption, inside
the stated 0.28–0.50 range, consistent with the best-ascertained Ituri zones drifting up and with the
Nizi late-presentation pathway, and comfortably below the zone-derived ratio (Bunia 1.427) and the
cohort-derived ratio (2.53). I record this explicitly rather than forcing φ_t.

*Why it falls 0.458 → 0.455 (a small net decrease, despite a better community share).* The two
primary death-side streams moved in **opposite** directions this week. The *location* of deaths
improved (share outside centres 64.66% → 60.00%); the *capture* of deaths outside improved nowhere and
fell everywhere measurable (Ituri total-alert swab coverage −5.3 points, combined new-alert coverage
−4.3 points, North Kivu −5.2 points, Ituri burial completion −2.2 points). The funnel readings that
respect both (0.4472, 0.4568) sit **below** last week's best-supported pair (0.459, 0.473). The CFR
link pulls the other way (0.4502 → 0.4583) because r_C rose to 0.333 and φ_r rose to 0.523, but part
of that φ_r rise is itself the death stream catching up on a flat case base, which is a *delay*
phenomenon and should not be banked as permanent ascertainment. Netting a stronger community-share
signal, a resolved North Kivu discrepancy, a clearly weaker swab/burial story and new hidden-burial
evidence gives **−0.003**.

*Intervals.* 90% width **0.381** in absolute terms (0.678 − 0.297), relative width
0.381 / 0.455 = **0.837**, against 0.832 last week — i.e. **marginally wider in relative terms**,
because the four funnel readings now span 0.405–0.476 instead of 0.459–0.476. The 50% interval
**[0.386, 0.533]** contains all four funnel readings. It stays **wider than the case interval**
because the level benchmark (3–4×) is a *case*-size statement and the death rate is reached only
through the CFR link and the (non-identified) funnel — there is no direct institutional statement in
the repo about death ascertainment. The lower tail reaches 0.297, which accommodates a world in which
the Mongbwalu-style never-notified community deaths and the Butembo-style clandestine burials are
typical of the whole epidemic; the upper tail reaches 0.678, which accommodates a world in which the
death channel is close to the 82% combined new-alert swab coverage times a modest never-alerted
fraction.

**Implied true cumulative deaths (context only):** 4,841 / 0.455 = **≈10,640**
(50%: 9,080–12,540; 90%: 7,140–16,300).

---

## 6. Why the two metrics differ

**Deaths are better ascertained than cases (r_D 0.455 > r_C 0.333, ratio 1.366), and the difference is
earned from the data, not assumed.**

* **Mechanism.** Deaths are discrete, visible events that trigger a dedicated pillar: **94.76%** of
  North Kivu's newly alerted deaths and **66.82%** of Ituri's alerted deaths (72.46% of its *new*
  alerts) were swabbed in the anchor week, **40.00%** of confirmed deaths occurred inside treatment
  centres where capture is near-complete, and **28.1%** of all nationally validated suspected cases on
  the anchor day were validated among the dead (119 of 424). Mild and moderate survivors, by contrast,
  never present: at the anchor only **2,670 recoveries** against **4,841 deaths** among 9,964 reported
  cases, with **2,453 cases (24.62%) carrying no recorded outcome at all**.
* **Quantified by the elevated apparent CFR.** Crude **48.59%** / censoring-adjusted **52.3%**
  against **34.05%** in Bunia, **35.25%** in Rwampara, **36.47%** in Nizi and **22.02%** in Bambu, and
  against the labelled **32.8% (25.8–40.2)** pooled, **31.4% / 25.1%** under-ascertainment-adjusted and
  **25–36% / 34–58%** historical benchmarks ⇒ r_D/r_C ≈ **1.376** before the funnel pulls the chosen
  value to **1.366**.
* **Independently endorsed.** The WHO Secretariat's IHR EC assessment uses mortality rather than
  cases as its growth indicator precisely because of "higher relative ascertainment of fatal
  outcomes", and its mortality-based Rt (1.55) exceeds its case-based Rt (1.24).
* **But the gap is bounded above, and narrowed slightly this week.** It is held below the
  zone-derived value (1.427) and far below the frontline-worker value (2.53, whose numerator is
  stale), because those subgroups get earlier and better care. It fell 1.392 → **1.366** because the
  case side had the better week (positivity, follow-up, ring opening, transfer all up) while the death
  side's capture indicators (swab coverage, burial completion) all fell. The documented
  **late-presentation pathway** (Nizi study) and the upward drift of the best-ascertained zone CFRs are
  further reasons not to push the ratio higher: part of the excess CFR is real mortality caused by
  patients arriving at an irreversible stage, not missed mild cases.

**Joint coherence check.** Implied true crude CFR at the anchor = 10,640 / 29,922 = **35.56%**
(29,922 × 0.35560 = 10,640.3); un-censoring with the same factor used for the reported series
(0.48586 / 0.523 = 0.92898) gives an eventual true CFR of 35.56% / 0.92898 = **38.28%** — inside the
labelled 25–51% historical range, above the pooled meta-analytic point (32.8%) and below its CI upper
edge (40.2%), and above the adjusted-CFR benchmarks (25.1–31.4%), which is where a setting with 60% of
deaths outside care, no licensed therapeutic, persistent blood shortages, a PPE-short growth province
and documented late presentation belongs.
At the 50% bounds: (r_C 0.288, r_D 0.386) → 12,541 / 34,597 = 36.25% crude ≈ **39.02%** eventual;
(0.382, 0.533) → 9,083 / 26,083 = 34.82% ≈ **37.48%**. At the joint extremes: (0.217, 0.297) →
16,300 / 45,917 = 35.50% ≈ **38.21%**; (0.489, 0.678) → 7,140 / 20,376 = 35.04% ≈ **37.72%**. Every
combination stays inside the 25–51% band, so the two metric distributions are mutually consistent as
well as individually defensible.

---

## 7. Implied corrected totals (context only — the CSV reports rates and factors)

| Metric | Reported at anchor (2026-10-24) | Implied true (median) | 50% interval | 90% interval |
|---|---|---|---|---|
| cases | 9,964 | ≈29,920 | 26,080 – 34,600 | 20,380 – 45,920 |
| deaths | 4,841 | ≈10,640 | 9,080 – 12,540 | 7,140 – 16,300 |

---

## 8. Change versus the 2026-10-20 prior, and how the prior fared

**Prior (2026-10-20, anchor 2026-10-18):** cases median **0.329**, 50% [0.282, 0.380], 90%
[0.209, 0.491]; deaths median **0.458**, 50% [0.389, 0.536], 90% [0.300, 0.681]. Same DRC-only,
19-quantile schema, so the files are directly comparable.

**How the prior's reasoning held up.**
* The prior cut the **case** rate 0.332 → 0.329 mainly because national positivity rose on more
  testing (15.37% → 16.05%, driven by Ituri 17.05% → 18.34%) and because every conversion step fell.
  **Both halves of that reversed this week**: positivity fell to **13.78%** (Ituri **14.69%**) on
  14.4% more testing, and investigation aside, every conversion step rose. The prior's explicit
  caution that positivity "has now flipped sign four weeks running" and should not drive large moves
  was correct — it has now flipped a fifth time — and I have again kept the move small (+0.004), and
  have required the positivity signal to be corroborated by four other indicators before acting on it.
* The prior noted that **WHO's weekly report 22 had not arrived** and widened the case interval by
  0.006 for that reason. **Report 23 has now arrived** (data as of 19 October) and reproduces the CSV
  exactly (9,637 / 4,646). I have taken that width back and a little more (0.282 → **0.272**).
* The prior treated the **North Kivu governor's 1,252 deaths** as a weak down-signal of provincial
  death undercount. The official series reached **1,262 on 24 October**, so the gap closed in about a
  week: the signal was **delay, not permanent loss**. I have removed it from the down column and
  recorded it as a small up-signal.
* The prior's **death** funnel clustered tightly at 0.459–0.476 only because the community share
  barely moved, and it warned the share "ranged from 36.0% to 82.2% inside this one week". The share
  then moved **4.7 points in six days**, and the funnel spread re-opened to 0.405–0.476 exactly as the
  prior implied it could. Holding the death median below the funnel band again proved right.
* The prior's expectation that North Kivu would keep swabbing **every** newly alerted death was
  **wrong this week** (94.76%, not 100%), and the prior's two-week run of improving Ituri swab
  coverage **reversed** (72.15% → 66.82%). I have let that drive the death side down.
* The prior flagged the **72-of-97 partner suspension** as the largest unquantified risk. It is still
  unresolved at 19–20 October and still unquantified; two further named outages (Nia-Nia pillar
  suspension, Bafwasende withdrawal) arrived this week.
* The prior expected the level benchmarks not to refresh. The burden-gap record **did** refresh, to
  26 October, but only with an anonymous, publisher-flagged 3–4× claim — consistent with, not an
  update to, the governing WHO/Africa CDC numbers.

**What I changed, and why.**
* **Cases 0.329 → 0.333.** National positivity 16.05% → 13.78% on +14.4% throughput, Ituri 18.34% →
  14.69% on +21.0%, listed-contact follow-up 79.03% → 84.61%, listing depth 3.428 → 3.769, Ituri ring
  opening 47.93% → 73.09%, transfer 47.56% → 53.73%, alerts +5.7%, validated suspects +4.4%, and the
  WHO weekly check restored. Capped at the 3× consensus point because investigation fell to 92.57%,
  verification to ~95.8%, the cascade base narrowed to four provinces on the anchor day, a surveillance
  pillar was suspended at Nia-Nia, responders were withdrawn from Bafwasende on the anchor day, the
  partner suspension is unresolved, and the only late-October level statement still says 3–4×.
* **Deaths 0.458 → 0.455.** Community share 64.66% → 60.00% with CTE deaths rising three times faster
  than community deaths, plus the resolved North Kivu governor discrepancy — both up; against Ituri
  swab coverage 72.15% → 66.82%, combined new-alert coverage 86.45% → 82.18%, North Kivu 100% →
  94.76%, Ituri burial completion 68.44% → 66.28%, two clandestine burials at Butembo expressly to
  evade examination, and absconded confirmed patients in three provinces. The funnel's
  measured-capture readings fell from 0.459–0.473 to 0.447–0.457; the CFR link rose to 0.4583; the
  chosen point sits between them.
* **φ_t held at 0.38** for the sixth week, uncertainty still tilted slightly upward (late
  presentation; best-ascertained zone CFRs drifting up 0.4–0.7 points). **φ_r 0.520 → 0.523** (deaths
  +19.8%/day against cases −4.3%/day), now read off the **directly observed** 10- and 11-day lags
  rather than interpolated across the old blank rows. **r_D/r_C 1.376 as the reference, 1.366 as
  implied by the chosen pair** (implied φ_t 0.3828).
* **Case interval narrowed** (90% width 0.282 → **0.272**) because the independent weekly series
  updated and matched, and because five cascade indicators moved coherently. **Death interval held in
  absolute width (0.381) and so widened marginally in relative terms** (0.832 → 0.837 of the median)
  because the funnel spread re-opened.
* **Anchor advanced** 2026-10-18 → **2026-10-24** (9,552 / 4,602 → 9,964 / 4,841), a six-day step with
  no missing days.

---

## 9. Main uncertainties

1. **The level benchmark remains weakly sourced.** WHO's 3–4× triangulation has a data cut **73 days**
   before the anchor, over which reported cases rose from **4,665** to **9,964** (+113.6%: 4,665 ×
   2.1359 = 9,964.0), and the report gives no method detail beyond "triangulation across multiple
   methods and data sources" and no interval. Africa CDC's 3× / 30–40% are single wire quotes. The
   only late-October restatement is an **anonymous clinician** whose publisher flags the claim as
   unverified. I have pinned the case median to the 3× point largely because nothing better exists.
2. **Positivity has now flipped sign five weeks running** (national 13.61% → 16.84% → 15.37% → 16.05%
   → 13.78%). The in-repo preprint warns that an indicator behaving this way cannot be read as a
   transmission or detection signal without corroboration. This week it *was* corroborated by four
   other indicators, which is why I acted on it; a reader who discounts it entirely would hold the
   case rate at 0.329.
3. **Cases flattened while WHO reports "renewed intensification".** Reported cases fell to 68.67/day
   in the anchor window, while WHO report 23 shows +10.4% confirmed cases and +7.5% confirmed deaths
   across consecutive 21-day windows to 19 October. If true incidence is still rising while reported
   cases flatten, part of the positivity fall is *not* ascertainment gain and the case median belongs
   lower. This is the single largest interpretive risk in the case estimate.
4. **Three named, unquantified detection outages.** The Nia-Nia surveillance/RCCE/IPC suspension from
   22–23 October, the Bafwasende withdrawal after a fatal attack on 24 October, and the unresolved
   72-of-97 partner suspension. No in-repo source gives a headcount, a coverage share or a duration
   for any of them. All three fall at or immediately before the anchor.
5. **Inputs rose while investigation fell.** Alerts +5.7% and validated suspects +4.4%, but
   investigation 97.97% → 92.57% with 100 and 49 suspects left uninvestigated on 23 and 24 October,
   most of them in North Kivu. A validated suspect never investigated is the most direct in-repo
   measure of a case that may never be confirmed.
6. **The cascade's provincial base narrowed to four of eight provinces on the anchor day.** Every
   national cascade percentage above is computed on a moving, incomplete denominator and is a floor.
7. **The two expected-contact measures still differ by a factor of three** (Africa CDC 23% against the
   ~7% implied by the WHO 420,000-expectation), and neither was refreshed this round; only the
   follow-up-of-listed-contacts measure moved.
8. **Whether "true size of the epidemic" means cases or cases-and-deaths.** It is read here as
   **cases**; if it also covered deaths, the death reporting rate would sit near 0.25–0.33 — at or
   below the 5th percentile of the death distribution — and r_D/r_C would collapse to ~1. The same
   report's separate remark about "higher relative ascertainment of fatal outcomes" argues for the
   cases-only reading.
9. **The CFR benchmarks conflict and none has authority precedence.** φ_t = 0.38 is a judgement
   between an adjusted historical cluster at 0.25–0.33 and a 2026 setting worse than the historical
   comparator. At φ_t = 0.328 the death reporting rate implied by the CFR link would be ≈0.531; at
   φ_t = 0.50 it would be ≈0.348.
10. **The frontline-worker benchmark is still broken.** WHO's key figures for 4 October (245 cases,
    47 deaths, 19.18%) have not been updated since, and the death numerator has not moved since
    mid-September. Used only as a soft lower reference for φ_t.
11. **φ_r (censoring adjustment).** The 10-to-11-day death-lag choice is coarse; φ_r anywhere in
    [0.507, 0.539] is defensible, which moves r_D/r_C between ~1.33 and ~1.42 at φ_t = 0.38 and hence
    the CFR-linked death level between ~0.444 and ~0.473. The sharp rise in deaths-per-case-added
    (46.3% → 58.0%) may partly be the death stream clearing a backlog, which would mean φ_r is
    temporarily overstated.
12. **The funnel is not identified, and its spread re-opened.** Constant-c gives 0.4758, constant-s
    0.4046, Ituri-scaled c 0.4472 and combined-scaled c 0.4568. I weight the last two because they use
    measured capture, but the choice between branches is a judgement, not a measurement.
13. **Backlog versus permanent loss.** North Kivu carried 44–57 burial alerts into each following day
    and 50 into 25 October; Ituri carried 6–13. A backlogged alert that ends in a swabbed burial is
    reporting *delay*, which belongs to the late-reporting task; one that ends in an unswabbed burial
    is permanent loss. The repo does not let me split them. Likewise Ituri's **493 deaths "to be
    allocated"** (last reported 16 October, not refreshed) is an attribution backlog.
14. **Is any decline real?** Day-to-day volatility remains extreme at the anchor: **51 confirmations
    on 22 October against 88 on 24 October**; national positivity ranged **9.4% to 17.2%** inside the
    same six days; the community-death share ranged **40.0% (22 Oct) to 67.4% (23 Oct)**.
15. **No serology anywhere in the repo for this outbreak.** "True cases" therefore means *true
    symptomatic infections meeting the case definition*; a material asymptomatic fraction would push
    the case reporting rate lower.
16. **Residual series-quality defects.** Suspected-case, suspected-death and
    suspects-under-investigation columns frozen at 4 Aug, 11 Jul and 4 Aug; 7–8 October case/death
    cells still blank; SitRep N°160 (21 October) is internally inconsistent by 10 cases and 1 death
    against its own cumulative totals, which the CSV follows. None affects the anchor values, which
    WHO report 23 corroborates to the unit five days back.
17. **Mobility layers are structural, not observational.** The mirror is unchanged since 2026-07-27.
    They support the *where* of under-observation but cannot quantify a reporting rate. No in-repo
    Bayesian outbreak-size nowcast carries a numerical output, so no independent model check was
    possible.

---

## 10. Self-check performed

* **Range:** `reporting_rate` ∈ (0,1] on both metrics (0.217–0.678); `underreporting_rate` ∈ [0,1)
  (0.322–0.783); `underreporting_factor` ≥ 1 (1.47–4.61). ✔
* **Cross-quantity coherence** — same distribution under monotone transforms, bounds swapped, checked
  on the median and every one of the 18 bounds per metric:
  * **Cases.** 1 − 0.333 = 0.667 ✔; `underreporting_rate` lo90 = 1 − `reporting_rate` hi90 =
    1 − 0.489 = 0.511 ✔; 1 − 0.444 = 0.556, 1 − 0.419 = 0.581, 1 − 0.399 = 0.601, 1 − 0.382 = 0.618,
    1 − 0.371 = 0.629, 1 − 0.360 = 0.640, 1 − 0.349 = 0.651, 1 − 0.341 = 0.659, 1 − 0.325 = 0.675,
    1 − 0.318 = 0.682, 1 − 0.310 = 0.690, 1 − 0.299 = 0.701, 1 − 0.288 = 0.712, 1 − 0.276 = 0.724,
    1 − 0.263 = 0.737, 1 − 0.244 = 0.756, 1 − 0.217 = 0.783 ✔.
    Factors: 1/0.489 = 2.0450→2.04, 1/0.444 = 2.2523→2.25, 1/0.419 = 2.3866→2.39,
    1/0.399 = 2.5063→2.51, 1/0.382 = 2.6178→2.62, 1/0.371 = 2.6954→2.70, 1/0.360 = 2.7778→2.78,
    1/0.349 = 2.8653→2.87, 1/0.341 = 2.9326→2.93, 1/0.333 = 3.0030→3.00, 1/0.325 = 3.0769→3.08,
    1/0.318 = 3.1447→3.14, 1/0.310 = 3.2258→3.23, 1/0.299 = 3.3445→3.34, 1/0.288 = 3.4722→3.47,
    1/0.276 = 3.6232→3.62, 1/0.263 = 3.8023→3.80, 1/0.244 = 4.0984→4.10, 1/0.217 = 4.6083→4.61 ✔.
  * **Deaths.** 1 − 0.455 = 0.545 ✔; 1 − 0.678 = 0.322, 1 − 0.613 = 0.387, 1 − 0.578 = 0.422,
    1 − 0.553 = 0.447, 1 − 0.533 = 0.467, 1 − 0.515 = 0.485, 1 − 0.499 = 0.501, 1 − 0.484 = 0.516,
    1 − 0.469 = 0.531, 1 − 0.441 = 0.559, 1 − 0.427 = 0.573, 1 − 0.413 = 0.587, 1 − 0.400 = 0.600,
    1 − 0.386 = 0.614, 1 − 0.369 = 0.631, 1 − 0.351 = 0.649, 1 − 0.330 = 0.670, 1 − 0.297 = 0.703 ✔.
    Factors: 1/0.678 = 1.4749→1.47, 1/0.613 = 1.6313→1.63, 1/0.578 = 1.7301→1.73,
    1/0.553 = 1.8083→1.81, 1/0.533 = 1.8762→1.88, 1/0.515 = 1.9417→1.94, 1/0.499 = 2.0040→2.00,
    1/0.484 = 2.0661→2.07, 1/0.469 = 2.1322→2.13, 1/0.455 = 2.1978→2.20, 1/0.441 = 2.2676→2.27,
    1/0.427 = 2.3419→2.34, 1/0.413 = 2.4213→2.42, 1/0.400 = 2.5000→2.50, 1/0.386 = 2.5907→2.59,
    1/0.369 = 2.7100→2.71, 1/0.351 = 2.8490→2.85, 1/0.330 = 3.0303→3.03, 1/0.297 = 3.3670→3.37 ✔.
  (All within 3-dp / 2-dp rounding; the upper tail of `reporting_rate` is the lower tail of the other
  two quantities, as required.)
* **Ordering** `lo90 ≤ lo80 ≤ … ≤ lo10 ≤ median ≤ hi10 ≤ … ≤ hi90` verified row by row on all 6 rows. ✔
* **Case/death difference justified from the evidence** (§3, §5, §6): r_D/r_C = 1.366 at the median,
  derived from φ_r/φ_t and cross-checked against the funnel, the swab-coverage data, the
  community-death share and the death-stream share of validated suspects. ✔
* **6 rows** (3 quantities × 2 metrics), `country` = `DRC`, `anchor_date` = 2026-10-24 on every row;
  header exactly
  `forecast_date,anchor_date,country,metric,quantity,lo90,lo80,lo70,lo60,lo50,lo40,lo30,lo20,lo10,median,hi10,hi20,hi30,hi40,hi50,hi60,hi70,hi80,hi90`;
  rates to 3 dp, factors to 2 dp; **no** `horizon` / `days_from_anchor` columns. ✔
* **Every current-outbreak figure traces to a file listed in §1**, and every CSV value traces to the
  construction in §4 and §5. All arithmetic done by hand and shown; **no scripts or code were run**. ✔
