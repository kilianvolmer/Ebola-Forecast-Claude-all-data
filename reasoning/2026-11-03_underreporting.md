# Present-state underreporting nowcast — 2026 Bundibugyo virus disease outbreak, **DR Congo only**

**forecast_date:** 2026-11-03 (pipeline runtime contract)
**Information cutoff (shared issue time):** 2026-11-03T00:00:00Z
**Output:** `/home/user/Ebola-Forecast-Claude-all-data/forecasts/underreporting/2026-11-03.csv`
**Prior (in-repo, revisited and scored, not copied):**
`reasoning/2026-10-27_underreporting.md` + `forecasts/underreporting/2026-10-27.csv`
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
are used. Where a source mixes safe public-health context with operational detail — for example the
end-of-October laboratory supply notes — only the high-level surveillance-capacity finding is carried
forward and the operational portions are ignored.

---

## 1. Sources actually read this run (all in-repo)

| File | Used for |
|---|---|
| `data/processed/DRC_numerical_data_daily.csv` | DRC daily cumulative confirmed cases / deaths / recoveries / suspects. Series now runs to **2026-10-31 (10,467 / 5,103)**; recoveries **2,824**, suspects in isolation **980**. Seven new dated rows since the previous anchor (25–31 October). The **30 October death cell is blank**; the 7–8 October case/death cells remain blank. Suspected-case column still frozen at 2026-08-04 (270), suspected-death column at 2026-07-11 (91), suspects-under-investigation at 2026-08-04 (13,393). |
| `data/processed/DRC_numerical_data_daily_metadata.json` | Provenance (INRB-UMIE/BDBV2026-Data mirror of INSP sitreps). GitHub series `latest_date` **2026-10-29** (10,351 / 5,026 / 2,788 / 1,101); `insp_fallback` for **2026-10-31** (SitRep **N°170**, 10,467 / 5,103 / 2,824 / 980); `insp_gap_fallback` for **2026-10-30** (N°169) carrying **10,414 cases and 5,372 deaths**. The 5,372 is non-monotone against the 31 October value of 5,103, which is why the CSV's 30 October death cell is blank — the correct handling (see §2). New `github_parser_conflict` at 2026-10-27 on the isolation column only (936 vs 36, GitHub retained); the defective 7–8 October parser records ("4"/"2") remain. |
| `data/spread-summaries/spread_summary.json` | DRC national record (line 1103) with INSP daily narratives **N°164–N°170 (25–31 October)**, each giving the day's new confirmed cases, the community / intra-CTE split of confirmed deaths and the day's national samples analysed and positives; and the explicit note that the 30 October totals "incorporate a **data-harmonisation exercise carried out on 29 October 2026** between the national Data Management pillar and Ituri's provincial incident management team, which affected reported data for **97% of the province's health zones**". Provincial records Ituri (2201) and Nord-Kivu (6620) to 31 October; zone records Bunia (4695), Rwampara (3807), Mongbwalu (2954), Nizi (9455), Butembo (7323), Katwa (8096), Oicha (11150), Beni (12204), Lita (13759), Mangala (14297), Mambasa (14825), Mandima (17701), Nia-Nia (16333), Kilo (9648), Lolwa (18920), Rimba (15018), Tchomia (15351), Masereka (15707), Musienene (17097). |
| `data/npi-summaries/npi_summary.json` | National alert cascade 25–31 October (line 973); national contact listing/follow-up 25–31 October (2140); national and provincial laboratory throughput and positivity 25–31 October (4101); Ituri safe-burial alerts, burials and post-mortem swabs 26–31 October (3143); North Kivu safe-burial alerts, burials, swabs and IPC ring opening 26–31 October (15696); case-holding admissions/occupancy (6495); point-of-entry traveller volumes (8436); decontamination (9810); risk communication (11361, 17526). |
| `data/context-summaries/context_summary.json` | Ituri ring-opening / decontamination series 27–30 October (36722); Ituri burial-and-swab narrative with **failed post-mortem samples** named as a challenge (2554, 15110, 16463); contact-follow-up narrative with the **Tshopo health-personnel strike and assaults on teams** named as the cause of that province's 68.6–73.2% follow-up (5911); Ituri alert-investigation record (8266); **Bas-Uélé patients discharged without biological confirmation** (8965); treatment-capacity record with the **Kasenyi treatment centre not reporting because of a provider strike on 30 and 31 October** (14466, 17187); Ituri point-of-control **transfer refusals** (10852, 12879); **Bafwasende escapes still unresolved and a treatment-centre building burnt down on 30 October**, Maboya point-of-control hut burnt 29–30 October, Butuhe point closed since 26 September (31249, 34307, 36850, 37827); health-worker toll, where **Africa CDC now gives 397 health-worker infections and 63 health-worker deaths on the data of 25 October 2026** (712); the standing Mongbwalu retrospective record review (3924) and the long-running harmonisation/reconciliation record (4757, 15900). |
| `data/pharma-summaries/pharma_summary.json` | Case management at the anchor: Ituri **385 patients at 37% occupancy (31 Oct)** after 88 admissions against 101 exits, with the **Kasenyi centre not reporting**; North Kivu treatment/transit centres at **84.9–88.0% occupancy** with **145–188 patients held outside the centres**; **blood moved from "insufficient" to an explicit stock-out in Ituri, persisting 28–30 October**; free-care subsidy deficit persisting (338); **discharges without medical advice in Ituri (2 on 28 Oct, 2 on 29 Oct, 5 on 30 Oct)** (2460); blood/continuity-of-care challenges in North Kivu (4217). |
| `data/web_research/flexible_summary.json` | Benchmarks: **WHO Secretariat IHR EC triangulation "3 to 4 times larger"** (line 5366; meeting 18 Aug, report 28 Aug; assessment period 17 May – 12 Aug; `confidence: high`), with mortality treated as the more reliable growth indicator (mortality-based Rt 1.55) "given higher relative ascertainment of fatal outcomes"; pooled BDBV CFR **32.8% (25.8–40.2)** (6612); EID 2007 reanalysis under-ascertainment-adjusted CFR **31.4% / 25.1%**; historical bands 25–36% (Uganda 2007-08) and 34–58% (DRC 2012); the "detection ceiling" preprint (478); and — **new to this analysis** — the **epiforecasts `BVDOutbreakSize` live Bayesian outbreak-size nowcast (1056), release of 23 October 2026, data cut-off 20 October 2026**, which now carries a **numerical** output (see §4). |
| `data/web_research/other_findings_summary.json` | Burden-gap record **unchanged** (`end_date` still **2026-10-26**, line 361): WHO 2–4×, Africa CDC "30 to 40 percent detected" / "three times", and the Geographical (26 Oct) anonymous-clinician 3–4× flagged unverified by the publisher. Funding-accountability record **also unchanged** (`end_date` **2026-10-20**, line 4229): **72 of 97 implementing structures barred from field operations**, INSP disputing Africa CDC's figures, no resolution. |
| `data/web_research/effectiveness_summary.json` | Contact-tracing-coverage record refreshed to **2026-11-01** (line 549): AP via **CBS19 (27 Oct)**, **NBC (31 Oct)** and **The Manila Times (1 Nov)** all report **about 80% of cases arising outside monitored contacts**, against an Africa CDC benchmark of ≥95% of cases coming from known contacts; Radio Okapi (28 Oct) reports teams struggling to follow up contacts; Radio Okapi (30 Oct) reports a **Presidential Task Force document of 29 October** listing case investigation, contact tracing and movement monitoring among the measures to be reinforced. **No new share-of-expected-contacts figure and no new follow-up-of-listed-contacts percentage** in this round. |
| `data/web_research/acceptance_summary.json` | **IRC community-perception survey, 21 October 2026** (line 6224): 80 purposively sampled respondents in three North Kivu health zones; **85% say mistrust of responders would keep them from seeking care**; burials the top flashpoint (45%); and the release cites **a WHO figure that 86% of Ebola deaths in North Kivu occur in communities** as patients delay seeking treatment. **Bankoko (Bunia), Radio Okapi 29 October** (6421): community leaders describe a body handled outside the safe-burial protocol followed by **26 deaths in nearly three weeks to 28 October and more than 100 contacts**, explicitly **not confirmed by health authorities**. Beni: families keeping sick relatives at home and self-medicating (6250). Safe-burial acceptance record refreshed to **2026-11-01** (223): AP (27 Oct, 31 Oct, 1 Nov) reports families resisting release of sick or deceased relatives and that many people do not report symptoms or accept care. Bafwasende lethal rumour record refreshed to **2026-11-02** (5836). North Kivu prevention-rule compliance still weak at Beni–Butembo–Lubero on 29–30 October (6391). |
| `data/processed/README_bdbv2026_mobility_data.md` | Mobility mirror unchanged (manifest `checked_at` **2026-07-27T00:18:32Z**, review date 2026-09-17). Structural, not observational — supports the *where* of under-observation but cannot quantify a reporting rate. |

Applied external benchmarks are labelled where they appear (§3, §4, §5) and treated as uncertain. No
remembered or off-repo numbers are used.

---

## 2. Frame and anchor

**`anchor_date` = 2026-10-31** — the latest date on or before the cutoff on which the DRC series
reports cumulative confirmed cases **or** deaths. Verified directly against the CSV tail:

```
DRC,2026-10-25,10060,4887,2684,,,,
DRC,2026-10-26,10141,4928,2708,,,999,
DRC,2026-10-27,10193,4960,2749,,,936,
DRC,2026-10-28,10274,4992,2766,,,1052,
DRC,2026-10-29,10351,5026,2788,,,1101,
DRC,2026-10-30,10414,,2803,,,1002,
DRC,2026-10-31,10467,5103,2824,,,980,
```

**Anchor values:** **10,467 cumulative confirmed cases** and **5,103 confirmed deaths**
(crude case fatality **48.75%**), from INSP situation report **N°170 for the reporting day of
31 October 2026** (53 new confirmed cases — Ituri 32, Nord-Kivu 18, Haut-Uélé 3 — and 45 confirmed
deaths of the day = 26 community deaths confirmed by post-mortem swab (Ituri 13, Nord-Kivu 12,
Haut-Uélé 1) + 19 deaths of confirmed cases in treatment centres (Ituri 15, Nord-Kivu 4); 53 of 421
samples analysed positive, 12.6%).

**Series-quality reconciliation — the narrative and the CSV, day by day.**

| Date | Sitrep | New confirmed cases | Samples / positives | Community deaths | Intra-CTE deaths | Deaths of day | CSV cumulative |
|---|---|---|---|---|---|---|---|
| 25 Oct | N°164 | 96 | 479 / 96 (20.1%) | 40 | 6 | 46 | 10,060 / 4,887 |
| 26 Oct | N°165 | 81 | 383 / 81 (21.4%) | 28 | 13 | 41 | 10,141 / 4,928 |
| 27 Oct | N°166 | 52 | 474 / 52 (11.0%) | 20 | 12 | 32 | 10,193 / 4,960 |
| 28 Oct | N°167 | 78 | 488 / 78 (16.0%) | 18 | 14 | 32 | 10,274 / 4,992 |
| 29 Oct | N°168 | 77 | 430 / 77 (17.9%) | 20 | 14 | 34 | 10,351 / 5,026 |
| 30 Oct | N°169 | 63 | 439 / 63 (14.4%) | 23 | 9 | 32 | 10,414 / **blank** |
| 31 Oct | N°170 | 53 | 421 / 53 (12.6%) | 26 | 19 | 45 | **10,467 / 5,103** |

Summation checks, all by hand:
* **Deaths — exact.** 46+41+32+32+34+32+45 = **262**; 4,841 + 262 = **5,103**, the CSV anchor to the
  unit. The community/intra-CTE decomposition also closes: 40+28+20+18+20+23+26 = **175** and
  6+13+12+14+14+9+19 = **87**; 175 + 87 = **262** ✓.
* **Cases — off by 3 at one day.** 96+81+52+78+77+63+53 = **500**; 9,964 + 500 = 10,464 against the
  CSV's **10,467**. Daily CSV increments are 96, 81, 52, **81**, 77, 63, 53 — the whole difference
  sits at **28 October**, where N°167's narrative says 78 new cases but its own stated cumulative
  (10 274) matches the CSV exactly. Recorded as a disagreement rather than silently reconciled; the
  anchor is unaffected.
* **Laboratory stream.** Daily national positives (96, 81, 52, 78, 77, 63, 53) reproduce the
  narrative's daily new-case counts on **all seven days**. The case series remains, in substance, the
  laboratory-positive series.
* **The 30 October death blank is correct, and it is a count-harmonisation event, not a data loss.**
  SitRep **N°169** published **10,414 confirmed cases and 5,372 confirmed deaths (CFR 51.6%)**,
  stating that these totals "incorporate a data-harmonisation exercise carried out on 29 October 2026
  … which affected reported data for 97% of the province's health zones" in Ituri. SitRep **N°170**
  then gives **5,103** for the following day — a *fall* of 269 deaths (5.3%) that cannot be a
  cumulative series. The harmonised zone entries confirm the instability: Bunia stood at **1,990/686
  (34.5%)** on 29 Oct, **1,873/938 (50.1%)** on 30 Oct and **2,007/699 (34.8%)** on 31 Oct; Nizi
  **846/308 (36.4%) → 846/494 (58.4%) → 853/312 (36.6%)**; Mongbwalu **695/368 (52.9%) → 722/348
  (48.2%)**. The 31 October report therefore reverts to the 29 October trajectory for deaths while
  carrying the harmonisation's case additions. Dropping the 30 October death cell and keeping the
  case cell (10,414, which sits monotonically between 10,351 and 10,467) is the right handling.
  **I treat this as a count-harmonisation uncertainty band of roughly ±5% on the death anchor, not as
  evidence of 269 additional true deaths**, and carry it into the death interval rather than the
  median.

**Where in-repo sources disagree (rule: WHO / national institute over aggregators).**
* **Counts.** INSP reaches the anchor. **No new WHO weekly external situation report appears in the
  repo this round**; the most recent independent weekly check remains report 23 (data as of
  19 October, 9,637 / 4,646), now **12 days** behind the anchor. That is a widening, not a closing,
  of the independent-verification gap.
* **Level benchmark.** The **WHO Secretariat's 3–4× triangulation** (`confidence: high`, data cut
  12 August) still governs over **Africa CDC's 30–40% detected / 3×** (`confidence: med`). They
  intersect on **0.300–0.333**. Against them now sits a **quantitative model estimate** (epiforecasts,
  data cut 20 October) implying roughly **1.5–3.4×** for *infections* — materially less undercount.
  These are triangulated in §4 and are the main reason the case interval widens this week.
* **Expected true CFR.** Four literature benchmarks conflict (pooled 32.8% (25.8–40.2); adjusted
  31.4% / 25.1%; Uganda 2007-08 25–36%; DRC 2012 34–58%). None is WHO/MoH, so none takes authority
  precedence; they are triangulated in §3.
* **Contact-tracing coverage** remains unreconciled, never averaged: (a) share of *expected* contacts
  ever identified — **23%** (Africa CDC, 6 Oct), **~7%** implied by the WHO 420,000-expectation
  (25 Sep), **16%** (AP, 21 Aug), none refreshed; (b) share of *listed* contacts seen (INSP **85.34%**
  over the anchor week); (c) *depth* of listing (**3.489** contacts per cumulative case at 31 October,
  against WHO's own note of 13); (d) share of cases arising **outside** monitored contacts — **now
  ~80%** on AP/Africa CDC copy of 27 and 31 October and 1 November, **worse** than the ">70%" of
  early October.
* **Community-death share.** INSP's *confirmed*-death split gives **66.79%** outside treatment centres
  over the anchor week; the IRC release of 21 October cites **a WHO figure of 86%** for North Kivu.
  These measure different things (confirmed deaths actually counted vs all Ebola deaths) and both are
  used in §5 — the first as the funnel's observed share, the second as a check on the latent share.
* **Alert-cascade completeness.** Provinces transmitting alert data moved **5, 6, 5, 6, 5, 6, 5** of
  eight affected, so all national cascade denominators below are **floors**. On **25 October the
  epicentre itself (Ituri) transmitted no alert data**, and Nord-Ubangi transmitted none all week.
* **Headline-indicator defects persist.** Suspected-case counter frozen at **270 since 4 August**,
  suspected-death counter at **91 since 11 July**, suspects-under-investigation at **13,393 since
  4 August**; 7–8 October case/death cells still blank; 25 October isolation cell blank.

---

## 3. Shared CFR structure (input to both metrics)

**Observed at the anchor (2026-10-31).**

1. **Crude CFR:** 5,103 / 10,467. 10,467 × 0.48753 = 5,103.0 ⇒ **48.75%** (48.59% at the previous
   anchor). INSP's own narrative gives 48.8% ✓.
2. **Resolved-outcome CFR:** deaths 5,103, recoveries 2,824 ⇒ resolved **7,927**.
   7,927 × 0.64375 = 5,103.0 ⇒ **64.37%** (64.45% a week ago). Resolution completeness
   7,927 / 10,467 = **75.73%** (10,467 × 0.75733 = 7,927.0), up from 75.38%; cases with no recorded
   outcome 10,467 − 7,927 = **2,540 (24.27%)**.
3. **Increments since the previous anchor (7-day step, 24 Oct → 31 Oct):** cases 9,964 → 10,467 =
   **+503** (71.86/day, against 68.67/day over the previous six-day window, **+4.6%**); deaths
   4,841 → 5,103 = **+262** (37.43/day against 39.83/day, **−6.0%**); deaths added per case added
   262 / 503 = **52.09%** (503 × 0.52087 = 262.0), against 58.01% a week ago. **The pattern reversed:
   cases re-accelerated while deaths decelerated.**
4. **Provincial and zone CFRs at the anchor (INSP tables, 31 October):** Ituri
   **7,412 / 3,483 = 47.00%** (7,412 × 0.46999 = 3,483.0); Nord-Kivu **2,479 / 1,382 = 55.75%**
   (down from 56.06%); best-ascertained large zones **Bunia 2,007 / 699 = 34.83%**,
   **Rwampara 1,203 / 433 = 35.99%**, **Nizi 853 / 312 = 36.58%**; worst **Katwa 677 / 415 = 61.30%**,
   **Butembo 343 / 200 = 58.31%**, **Nia-Nia 70.4% (30 Oct)**, **Beni 66.2% (29 Oct)**.
   Ituri + Nord-Kivu = 9,891 of 10,467 = **94.50%** of the caseload; Ituri alone **70.81%**
   (INSP's own narrative gives 70.8% ✓).

**Censoring-adjusted CFR among *reported* cases (φ_r).** Deaths resolve faster than recoveries, so
48.75% is biased low and 64.37% biased high. Dividing the anchor death count by the case count at
several lags (all case values from the CSV):

* 6-day lag: cases(25 Oct) = 10,060 ⇒ 10,060 × 0.50726 = 5,103.0 ⇒ **0.5073**
* 7-day lag: cases(24 Oct) = 9,964 ⇒ 9,964 × 0.51214 = 5,103.0 ⇒ **0.5121**
* 8-day lag: cases(23 Oct) = 9,876 ⇒ 9,876 × 0.51670 = 5,103.0 ⇒ **0.5167**
* 9-day lag: cases(22 Oct) = 9,816 ⇒ 9,816 × 0.51986 = 5,103.0 ⇒ **0.5199**
* **10-day lag: cases(21 Oct) = 9,765 ⇒ 9,765 × 0.52258 = 5,103.0 ⇒ 0.5226**
* **11-day lag: cases(20 Oct) = 9,704 ⇒ 9,704 × 0.52587 = 5,103.0 ⇒ 0.5259**
* 12-day lag: cases(19 Oct) = 9,637 ⇒ 9,637 × 0.52952 = 5,103.0 ⇒ **0.5295**
* 14-day lag: cases(17 Oct) = 9,455 ⇒ 9,455 × 0.53971 = 5,103.0 ⇒ **0.5397**

→ **φ_r ≈ 0.524 central** (midpoint of the 10- and 11-day lags, (0.5226 + 0.5259)/2 = 0.52425),
**defensible range [0.507, 0.540]** — essentially unchanged from last week's 0.523, which is
reassuring given that the daily case and death streams moved in opposite directions.
**This is the allowance for deaths among recent cases that have not yet occurred or been reported** —
it is what keeps reporting delay from being read as underreporting.

**Expected/true CFR (φ_t) — labelled external benchmarks, all in-repo, all uncertain:** adjusted
**31.4% / 25.1%** (EID 2007 reanalysis); pooled **32.8% (25.8–40.2)**; historical bands **25–36%**
(Uganda 2007-08) and **34–58%** (DRC 2012); best-ascertained in-repo subgroup, frontline health
personnel — **refreshed this week** to Africa CDC's figures on the data of 25 October,
**63 / 397 = 15.87%** continentally (389 of the 397 in DRC), against WHO's stale 4 October
47 / 245 = 19.18%; best-ascertained geographies **Bunia 34.83%**, **Rwampara 35.99%**, **Nizi 36.58%**.

**φ_t raised to 0.390 central (from 0.380), range 0.29–0.50.** The reason is a calculation I had not
done before: the best-ascertained zone CFRs are *crude* and therefore censoring-biased low by the same
factor as the national series, 0.48753 / 0.524 = **0.93041**. Un-censoring them gives **eventual**
zone CFRs of

* Bunia 34.83 / 0.93041 = **37.44%**
* Rwampara 35.99 / 0.93041 = **38.68%**
* Nizi 36.58 / 0.93041 = **39.32%**

These three zones are the places where ascertainment is best, so they are a **floor** on φ_t for a
national mix that also contains North Kivu at 55.75% crude (≈59.9% eventual). They have now drifted up
for four consecutive weeks (Bunia 33.40 → 34.05 → 34.83 crude). Against that, the health-worker
cohort sits at 15.9%, so φ_t is not at the top of its band either. Adverse case-management movements
this week support the upward drift: **blood moved from "insufficient" to an explicit stock-out in
Ituri, persisting 28–30 October**; **North Kivu's treatment and transit centres ran at 84.9–88.0%
occupancy with 145–188 patients held outside them**; **the Kasenyi treatment centre stopped reporting
on 30–31 October because of a provider strike**; the free-care subsidy deficit persists; 72 of 97
implementing structures remain barred from the field; there is still no licensed BDBV therapeutic.
Favourable: Ituri itself holds ~1,040 beds at 37–40% occupancy, so the epicentre is not
capacity-constrained.

**Ratio of death- to case-reporting rates, r_D / r_C = φ_r / φ_t** (the censoring factor cancels,
because it applies to the reported and the true series alike):

| Reference for φ_t | Arithmetic | r_D / r_C |
|---|---|---|
| Historical upper (DRC 2012 band) 0.50 | 0.524 / 0.50 | **1.048** |
| Meta-analysis CI upper 0.402 | 0.524 / 0.402 | **1.303** |
| **Chosen φ_t 0.390** | 0.524 / 0.390 | **1.344** |
| Un-censored best zone (Nizi) 0.3932 | 0.524 / 0.3932 | **1.333** |
| Best-ascertained large zone (Bunia), crude-to-crude | 0.48753 / 0.34828 | **1.400** |
| Meta-analysis pooled point 0.328 | 0.524 / 0.328 | **1.598** |
| EID adjusted, pre-intervention 0.314 | 0.524 / 0.314 | **1.669** |
| Frontline-worker cohort (Africa CDC 25 Oct), crude-to-crude | 0.48753 / 0.15869 | **3.07** |

→ **r_D / r_C ≈ 1.344 central, 1.05–1.70 range** (down from 1.376 last week, because φ_t rose).
Direction: **deaths remain better ascertained than cases**, corroborated institutionally by the WHO
Secretariat's IHR EC assessment, which uses mortality rather than cases as its growth indicator
"given higher relative ascertainment of fatal outcomes". The ratio is deliberately kept *below* the
zone- and cohort-derived values because health workers and Bunia residents get earlier and better care.

---

## 4. DRC — cases

**Level anchors (labelled external benchmarks, all in-repo).**

1. **WHO Secretariat, second IHR EC meeting report** (meeting 18 Aug, report 28 Aug; assessment
   period 17 May – 12 Aug), `confidence: high`: "the true size of the epidemic is **3 to 4 times
   larger** than reflected by surveillance data" ⇒ reporting_rate **0.250–0.333**.
2. **Africa CDC via AP/ABC News, 2 September**, `confidence: med`: "**three times**" ⇒ **0.333**.
3. **Africa CDC (Yap Boum) via AP, 21 August**, `confidence: med`: "only **30 to 40 percent** of cases
   have been detected" ⇒ **0.300–0.400**.
4. **WHO, 22–25 July**, `confidence: med`: two to four times / "more than double" ⇒ **0.250–0.500**.
5. **Geographical, 26 October 2026**, anonymous clinician, publisher-flagged unverified ⇒
   **0.250–0.333**, very low weight. **Not refreshed this round.**
6. **NEW TO THIS ANALYSIS — epiforecasts `BVDOutbreakSize`, release of 23 October 2026, data cut-off
   20 October 2026.** A live Bayesian renewal-process model jointly fitting DRC suspected cases,
   deaths, laboratory-confirmed cases and Uganda exportations, linked from WHO's own event page as an
   external outbreak-size estimation report. It estimates cumulative **infections** to date of
   **19,852–23,821 (30% CrI)**, **17,752–26,643 (60%)** and **14,896–32,793 (90%)**, which the authors
   describe as "roughly **1.5–3.4 times** the laboratory-confirmed cases by the cut-off". Confirmed
   cases at that cut-off were **9,704**, so by hand: 19,852 / 9,704 = **2.046**, 23,821 / 9,704 =
   **2.455**, 14,896 / 9,704 = **1.535**, 32,793 / 9,704 = **3.379** ✓ (reproducing the authors'
   1.5–3.4). Inverting, the implied **reporting rate is 0.408–0.489 (30% CrI)** and **0.296–0.651
   (90%)**, centre of the 30% interval ≈ **0.444**.

   *Why it matters, and why it does not simply overturn (1)–(3).* It is the **first quantitative,
   independent, model-based estimate of outbreak size in the repository**, and its data cut is
   **nine weeks more recent** than the WHO triangulation's. Its denominator is **infections**, which
   should be *larger* than symptomatic case-definition cases, so if anything the implied case
   reporting rate is a **lower** bound on what this model says. Against that: the model is fitted to
   the same aggregate surveillance streams whose suspected-case input has been **frozen at 270 since
   4 August**, so its capacity to infer cases entirely outside surveillance is structurally limited;
   its README states the code was initially drafted by a language model and then reviewed under human
   oversight; and the "infections to date" quantity is right-censored, mixing permanent undercount
   with reports not yet made. I therefore give it **meaningful but minority weight** — enough to move
   the median a little and to lengthen the upper tail, not enough to displace three institutional
   statements.

(1), (3) and (5) intersect on **0.300–0.333**; (2) lands at **0.333**; (6) centres on **0.444**.

**Signals pointing UP (better ascertainment), measured over 25–31 October (7 days).**

| Signal | Arithmetic at the anchor week | Direction, magnitude |
|---|---|---|
| **A quantitative model estimate appeared, and it is more optimistic than the institutional benchmarks** | epiforecasts, data cut 20 Oct: 1.5–3.4× infections ⇒ reporting rate 0.296–0.651 (90%), 0.408–0.489 (30%) | **Up, moderate** — see the weighting argument above |
| **Alert verification/classification recovered strongly** | Unverified or unclassified alerts: 0 (25 Oct, all 1,839 classified), 0 (26), **266** (27: 171 North Kivu, 95 Ituri), 0 (28), **17** (29), 0 (30), **37** (31) ⇒ 320 of 23,613 = **1.36%** ⇒ completeness **98.64%**, against **95.8%** last week | **Up, strong** |
| **Listed-contact follow-up rose again** | Seen/under-follow-up: 16,205/19,853 (25 Oct, Ituri absent), 29,528/34,935 (26), 32,930/38,538 (27), 31,489/36,095 (28), 31,573/37,367 (29), 32,306/37,674 (30), 31,621/36,517 (31) ⇒ **205,652 / 240,979 = 85.34%** (240,979 × 0.85340 = 205,652), against **84.61%** last week; daily 81.6 → 84.5 → 85.4 → 87.2 → 84.5 → 85.8 → 86.6% | Up, small — still below the 95% threshold every day |
| **Ituri IPC ring opening improved** | Ituri opened/expected on the four days reported: 28/34 (27 Oct), 27/35 (28), 31/35 (29), 15/24 (30) ⇒ **101 / 128 = 78.91%**, against **73.09%** last week | Up, moderate |
| **Reported cases re-accelerated while deaths decelerated** | Cases 68.67 → **71.86/day (+4.6%)**; deaths 39.83 → **37.43/day (−6.0%)**; deaths added per case added 58.01% → **52.09%** | Up, moderate — the case stream is finding relatively more of the non-fatal end |
| **Positivity improved *within* the week** | First three days (25–27 Oct) 229 positives of 1,336 samples = **17.14%**; last three days (29–31 Oct) 193 of 1,290 = **14.96%**; the anchor day itself **12.6%**, the lowest since 22 October | Up, small — the weekly average is adverse (below) but the trajectory into the anchor is favourable |
| **Transfer of validated suspects held** | Transferred 111+293+320+285+266+212+220 = **1,707 of 3,183 investigated ⇒ 53.63%** (3,183 × 0.53629 = 1,707.0), against **53.73%** | Flat |

**Signals pointing DOWN (worse ascertainment).**

| Signal | Arithmetic / value at or near the anchor | Direction, magnitude |
|---|---|---|
| **National positivity rose on *less* testing** | Samples 479+383+474+488+430+439+421 = **3,114 = 444.9/day** against 510.5/day (**−12.8%**); positives 96+81+52+78+77+63+53 = **500**; positivity **500 / 3,114 = 16.06%** (3,114 × 0.16057 = 500.0), against **13.78%** last week. Ituri: samples 257+185+238+230+218+206+216 = **1,550 (221.4/day, −10.9%)**, positives 32+36+31+40+28+34+32 = **233** ⇒ **15.03%**, against 14.69%. Ituri holds **70.81%** of cumulative cases | **Down, strong** — fewer tests per case found is the cleanest in-repo proxy for a narrowing net, and it reverses last week's move |
| **Listing depth fell sharply, giving back the previous week's gain** | Contacts under follow-up at the anchor **36,517** against 10,467 cumulative cases = **3.489 per case** (10,467 × 3.489 = 36,519), against 3.769 a week ago; WHO's own note is 13 | **Down, moderate** |
| **The case-origin measure deteriorated** | AP via CBS19 (27 Oct), NBC (31 Oct) and The Manila Times (1 Nov): **about 80% of cases arise outside monitored contacts**, against Africa CDC's ≥95%-from-known-contacts benchmark. Early October the same measure was ">70%" | **Down, moderate** — this is the measure tied to transmission control, and it moved the wrong way |
| **Validated suspects left uninvestigated, concentrated on two days** | Investigated 142+557+614+601+409+366+494 = **3,183 of 3,457 validated = 92.07%** (3,457 × 0.92074 = 3,183.0), against **92.57%**. **107 uninvestigated on 25 October** (100 North Kivu, 5 Haut-Uélé, 2 Tshopo) and **99 on 30 October** (86 North Kivu, 8 Tshopo, 3 Haut-Uélé, 2 Ituri); 274 across the week | **Down, moderate** — an uninvestigated validated suspect is a case that may never be confirmed |
| **Direct, dated evidence of suspects never classified by laboratory** | Bas-Uélé: **13 of 52 patients discharged on 28 October** and **30 of 75 on 29 October** left the health establishments **without biological confirmation** because their samples were not usable, which INSP's own framing reads as "a substantial share of the province's suspected cases is never classified by laboratory" | **Down, moderate** — the most literal in-repo instance of the never-tested mechanism this round |
| **Alert and validation volume fell** | Alerts 1,839+4,203+3,990+3,743+2,790+3,802+3,246 = **23,613 = 3,373.3/day** against 3,407.5/day (**−1.0%**); validated suspects 249+581+632+611+413+465+506 = **3,457 = 493.9/day** against 520.7/day (**−5.1%**) | Down, small |
| **The epicentre dropped out of the national cascade for a day** | Provinces transmitting alert data: **5, 6, 5, 6, 5, 6, 5** of eight; on **25 October Ituri transmitted no alert data at all** and Nord-Ubangi transmitted none all week. Every national cascade percentage above is a floor | **Down, moderate** |
| **Named detection outages at or just before the anchor** | **Tshopo**: INSP attributes that province's 68.6–73.2% contact follow-up to a **strike of the health personnel and assaults on the teams**; **a building of the Bafwasende treatment centre was burnt down on 30 October** and the two escaped confirmed cases were still unfound; **a hut of the Maboya point of control was burnt down in the night of 29–30 October**; the **Butuhe point of control has been closed since 26 September**; **Kasenyi treatment centre transmitted no case-management data on 30 and 31 October** because of a provider strike; **non-payment of Ituri point-of-control providers for September** remains unresolved; **72 of 97 implementing structures remain barred from field operations** | **Down, strong but unquantified** |
| **Validated suspects refusing or unable to be transferred** | Ituri points of control: **3 of 4 validated live alerts refused transfer on 30 October** (all at Bela, Mandima), so only 1 of 4 (25%) reached a treatment centre; **2 of 3 not transferred on 28 October** for want of an ambulance and because of a refusal; Mandima still has no ambulance on 31 October. In care: **5 discharges without medical advice in Ituri on 30 October**, 2 on 28 and 2 on 29 | Down, small-to-moderate |
| **Care-seeking barriers restated with a measurement** | IRC community-perception survey (21 Oct, 80 purposive respondents, three North Kivu zones): **85% say mistrust of responders would keep them from seeking care**; about half report eroded trust; burials the top flashpoint (45%). Radio Okapi (29 Oct): Beni families keeping sick relatives at home and self-medicating. AP (27 Oct, 31 Oct, 1 Nov): "many people do not report symptoms or accept care" | **Down, moderate** (survey is small and purposive, so low weight on the number, higher on the direction) |
| **Laboratory capacity strain at the periphery** | INSP for 31 October reports supply shortages and equipment outages at the **Beni (North Kivu)** and **Kisangani (Tshopo)** laboratories, and a pre-stockout at the Haut-Uélé laboratory on 29 October (high-level capacity finding only; operational detail deliberately not carried) | Down, small-to-moderate |
| **Independent weekly corroboration lapsed** | **No new WHO external situation report in the repo.** Report 23 (data as of 19 October) is now **12 days** behind the anchor, against 5 days a week ago | Down (model risk), small |
| **Analysis-base defects persist, plus a new one** | Suspected-case counter frozen at **270 since 4 August**, suspected-death counter at **91 since 11 July**; 7–8 October cells blank; N°167 (28 October) is internally inconsistent by 3 cases; and the **29 October Ituri harmonisation** produced a one-day national death total 269 higher (5.3%) than the next day's | Down (documentation / comparability) |

**Signals the permitted evidence does not let me assess.** No serosurvey of the affected population
exists anywhere in the repo for this outbreak, so "true cases" means *true symptomatic infections
meeting the case definition*, not true infections. No capture–recapture or line-list-completeness
study for the 2026 outbreak exists in the repo. No in-repo source quantifies the operational effect of
removing 72 of 97 implementing structures from the field, of the Tshopo strike, of the Kasenyi strike,
or of the Bafwasende and Maboya attacks. No share-of-expected-contacts figure was refreshed this round.

**Chosen distribution — DRC cases `reporting_rate`:** median **0.340**, 50% CI **[0.297, 0.391]**,
90% CI **[0.222, 0.520]** → factor median **2.94×**, 90% **1.92×–4.50×**.

*Construction, by hand.* Start from last week's median, **0.333**, the 3× consensus point.

* **Model term.** Blend the consensus point with the epiforecasts centre (0.444) at 15% weight:
  0.85 × 0.333 + 0.15 × 0.444 = 0.28305 + 0.06660 = **0.34965**. The 15% reflects that the model is
  recent, quantitative, independent and WHO-linked, but is fitted on a surveillance stream whose
  suspected-case input is frozen, is LLM-drafted under human review, and measures infections with a
  right-censored "to date" denominator.
* **Detection-side term.** Net the week's measured cascade movements. Up: verification completeness
  95.8% → **98.64%**, listed-contact follow-up 84.61% → **85.34%**, Ituri ring opening 73.09% →
  **78.91%**, within-week positivity falling to 12.6% on the anchor day. Down: national positivity
  13.78% → **16.06%** on **12.8% less** throughput, listing depth 3.769 → **3.489**, investigation
  92.57% → **92.07%** with 206 suspects left uninvestigated on two days, alerts −1.0% and validated
  suspects −5.1%, the epicentre absent from the cascade on 25 October, the case-origin measure
  deteriorating from ">70%" to **~80%** outside monitored contacts, Bas-Uélé discharges without
  laboratory classification, and five named outages. I score this **net adverse by about −0.009**,
  roughly twice the magnitude of the +0.004 I allowed last week for the mirror-image positivity move,
  because this week the positivity deterioration comes with *falling* throughput and is accompanied by
  a worse case-origin measure, whereas last week's improvement came with rising throughput.
* **Result.** 0.34965 − 0.009 = **0.34065 ⇒ 0.340** (factor 1/0.340 = 2.9412 ⇒ **2.94×**).

The median therefore moves **up by 0.007**, entirely because a new quantitative estimate entered the
repository, and **against** a week in which the field indicators were on balance worse. I record that
explicitly: without the model term the median would have fallen to about **0.324** (3.09×).

*Intervals.* The 50% interval **[0.297, 0.391]** still spans the WHO 3–4× interior and the interior of
Africa CDC's 30–40%. The **90% interval widens from 0.272 to 0.298** (0.520 − 0.222), the first
widening in three weeks, because the repository now contains **two quantitative estimates that
materially disagree**: WHO's 3–4× triangulation (0.250–0.333) and epiforecasts' 1.5–3.4× on infections
(0.296–0.651 at 90%). The upper tail reaches **0.520 (1.92×)**, which accommodates the model's central
range together with the "more than double" reading of the July WHO statement; it stops well short of
the model's own 0.651 because that figure is for infections and because no field measure supports it.
The lower tail holds at **0.222 (4.50×)**, carrying the WHO 4× bound, the 23%-of-expected-contacts and
~80%-of-cases-outside-contacts readings, the uninvestigated-suspect and never-classified-suspect gaps,
and the five unquantified outages.

**Implied true cumulative cases (context only):** 10,467 / 0.340 = **≈30,790**
(50%: 26,770–35,240; 90%: 20,130–47,150).

---

## 5. DRC — deaths

| Signal | Arithmetic / value | Direction, magnitude |
|---|---|---|
| **Community-death share rose sharply, with an unfavourable decomposition** | INSP daily community/total confirmed deaths, 25–31 Oct: 40/46, 28/41, 20/32, 18/32, 20/34, 23/32, 26/45 ⇒ **175 / 262 = 66.79%**, against **60.00%** last week. Decomposed: community confirmed deaths **24.00 → 25.00/day (+4.2%)**; deaths inside treatment centres **16.00 → 12.43/day (−22.3%)**. Deaths moved **out of** the near-complete-capture leg | **Down, strong** — the single most adverse death-side movement of the week, and a straight reversal of last week's favourable move |
| **…but part of it is a reporting artefact** | The **Kasenyi treatment centre transmitted no case-management data on 30 and 31 October** because of a provider strike, "leaving the province's case-management reporting complete[ness]" short. Intra-CTE deaths are therefore **understated** on the last two days, which biases the community share **up** | Damping factor — reason not to take the funnel's move at face value |
| **Combined post-mortem swab coverage of alerted deaths fell** | Ituri (26–31 Oct) alerts 84+72+93+68+83+91 = **491**, swabs 40+58+58+40+56+59 = **311** ⇒ **63.34%** (491 × 0.63340 = 311.0), against 66.82%. North Kivu alerts 108+89+71+47+51+79 = **445**, swabs 55+57+67+47+51+59 = **336** ⇒ **75.51%**. On the nearest like-for-like (new-alert) basis — stripping Ituri's 23+12+10 = 45 postponed alerts and North Kivu's 36 carried over on 28 Oct — Ituri **311/446 = 69.73%** (against 72.46%) and North Kivu **336/409 = 82.15%** (against 94.76%), combined **647/855 = 75.67%** against **82.18%**, a ratio of **0.9208** | **Down, strong** — the mechanism that maps most directly to community capture |
| **A permanent-loss channel is now explicitly counted** | Ituri reports **failed post-mortem samples** among its daily challenges: **16 (17%) on 28 October**, **13 on 29**, **13 on 30**, **13 (16.7%) on 31** — about **55 alerted deaths sampled but not classifiable in four days** — plus **3 in North Kivu on 27 October** (Lubero, Mutwanga). On 31 October Ituri swabbed **59 of 78 bodies** | **Down, moderate** — a death that is alerted, buried and never classified is permanent loss, not delay |
| **Burial completion: Ituri slightly better, North Kivu's backlog large and growing** | Ituri burials carried out **329 / 491 = 67.01%** (491 × 0.67007 = 329.0), against 66.28%; resistance recorded at Bambu, Mangala and Mandima (26 Oct). North Kivu postponed **37, 40, 40, 42 and 48** burials on successive days, **38 of the 48 at Beni on the anchor day** | Mixed — Ituri up slightly, North Kivu's backlog is a delay signal except where a backlogged body is ultimately buried unswabbed |
| **An external benchmark says the latent community share is higher than the funnel assumes** | The IRC release of 21 October cites **a WHO figure that 86% of Ebola deaths in North Kivu occur in communities**. Solving the funnel directly at s = 0.86 and the observed 66.79% gives r_D = 0.95 × 0.14 / 0.3321 = 0.133 / 0.3321 = **0.4005** and c = 0.6679 × 0.4005 / 0.86 = **0.3110** — almost exactly funnel branch (d) below | **Down, moderate** — independent corroboration of the funnel's lower readings |
| **Dated evidence of a death cluster outside the confirmed count** | Radio Okapi (29 Oct): community leaders in **Bankoko (Bunia)** describe a body handled outside the safe-burial protocol after a death at a private facility, followed by **26 deaths in nearly three weeks to 28 October and more than 100 contacts**. **Explicitly not confirmed by health authorities**; the Bunia chief medical officer did not confirm it. One outlet, low confidence | Down, small (weight held low because unconfirmed) |
| **Standing structural evidence, unchanged** | National *suspected deaths* frozen at **91 since 11 July**; the in-repo **Mongbwalu record review** found **45 community deaths never notified at all**, read as "substantial under-ascertainment of community deaths"; two clandestine burials at Rughenda, Butembo (22–23 Oct) carried out to evade examination | Down — unchanged |
| **Count harmonisation moved the death total by 5.3% in one day** | The 29 October Ituri harmonisation, affecting **97% of the province's health zones**, produced a 30 October national total of **5,372 deaths (CFR 51.6%)** which the next report replaced with **5,103 (48.8%)**. Zone-level entries swung correspondingly (Bunia 686 → 938 → 699 deaths; Nizi 308 → 494 → 312) | **Uncertainty, not direction** — carried into the interval |
| **Deaths decelerated while cases accelerated** | Deaths/day 39.83 → **37.43 (−6.0%)** against cases/day 68.67 → **71.86 (+4.6%)**; deaths added per case added 58.01% → **52.09%** | **Mixed — slightly down for the death channel's relative productivity** |
| **The death channel still carries a large share of case detection** | Across 25–31 October the daily alert stream contained **75, 155, 151, 159, 106, 144, 153 = 943 death alerts** of 23,613 alerts (4.0%), but **175 of the week's 262 confirmed deaths (66.8%)** were found through post-mortem swabbing of community deaths. The in-repo 2025 Sudan-virus benchmark put the analogous mortality-surveillance yield at **21.4%** | Context: the death stream remains a separate, comparatively productive detection channel, which is why r_D > r_C |
| **Care capacity: epicentre slack, growth province saturated** | Ituri **385 patients at 37% occupancy (31 Oct)**, 88 admissions against 101 exits, Kasenyi not reporting. North Kivu treatment/transit centres **84.9–88.0% occupied**, with **145–188 patients held outside the centres**; blood stock-out in Ituri 28–30 October; blood absent at North Kivu continuity-of-care | Flat-to-down — this leg earns the funnel's "capture inside ≈ 0.95" assumption but did not improve |
| **CFR structure (§3)** | r_D / r_C ≈ **1.344** (1.05–1.70); WHO's own IHR EC assessment treats deaths as the **more reliably ascertained** stream | Deaths better ascertained than cases, moderately |

**Bottom-up funnel, recalibrated to the observed 66.79% community share.** Let s = true share of
deaths occurring outside designated treatment/transit centres, c = capture there, capture inside
= 0.95. Then r_D = s·c + 0.95(1−s), and the *observed* share outside, s·c / r_D, must equal **0.6679**:

* s·c = 0.6679 r_D and 0.95(1−s) = 0.3321 r_D ⇒ s·c / [0.95(1−s)] = 0.6679 / 0.3321 = **2.0111**
  ⇒ **s·c = 1.91055 (1−s)** (0.95 × 2.0111 = 1.910545).
* Last week's chosen point (r_D = 0.455, observed share 0.6000) implies
  s·c = 0.6000 × 0.455 = **0.27300** and 0.95(1−s) = 0.4000 × 0.455 = **0.18200**
  ⇒ 1−s = 0.191579 ⇒ **s = 0.808421**, **c = 0.27300 / 0.808421 = 0.337688**.
* **(a) Holding c = 0.337688:** s(0.337688 + 1.91055) = 1.91055 ⇒ s = 1.91055 / 2.248238 = **0.849838**;
  r_D = 0.337688 × 0.849838 + 0.95 × 0.150162 = 0.286996 + 0.142654 = **0.4297**
  (check 0.286996 / 0.429650 = 0.6680 ✓).
* **(b) Holding s = 0.808421:** c = 1.91055 × 0.191579 / 0.808421 = 0.366022 / 0.808421 = **0.452763**;
  r_D = 0.366022 + 0.182000 = **0.5480** (check 0.366022 / 0.548022 = 0.6679 ✓). This branch requires
  community capture to have *improved* by a third in a week, which every measured indicator
  contradicts; it is kept only as an upper bound.
* **(c) c scaled by the measured change in Ituri new-alert swab coverage (69.73 / 72.46 = × 0.96232 ⇒
  c = 0.324963):** s = 1.91055 / 2.235513 = **0.854644**;
  r_D = 0.324963 × 0.854644 + 0.95 × 0.145356 = 0.277729 + 0.138088 = **0.4158**
  (check 0.277729 / 0.415817 = 0.6679 ✓).
* **(d) c scaled by the combined new-alert swab-coverage change (75.67 / 82.18 = × 0.92080 ⇒
  c = 0.310942):** s = 1.91055 / 2.221492 = **0.860033**;
  r_D = 0.310942 × 0.860033 + 0.95 × 0.139967 = 0.267425 + 0.132969 = **0.4004**
  (check 0.267425 / 0.400394 = 0.6679 ✓).

**Damping the one-week community-share jump.** The share is volatile — it ranged from **56.3%
(28 Oct)** to **87.0% (25 Oct)** inside this week — and the last two days are biased up by the Kasenyi
non-reporting. Re-running (c) and (d) on the **two-week** share, (144 + 175)/(240 + 262) =
**319 / 502 = 63.55%**: then s·c / [0.95(1−s)] = 0.6355 / 0.3645 = 1.74348 ⇒ s·c = 1.65631(1−s), and

* **(c″)** c = 0.324963 ⇒ s = 1.65631 / 1.981273 = 0.835982;
  r_D = 0.271660 + 0.155817 = **0.4275**
* **(d″)** c = 0.310942 ⇒ s = 1.65631 / 1.967252 = 0.841925;
  r_D = 0.261790 + 0.150171 = **0.4120**

→ The four **measured-capture** readings (c), (d), (c″), (d″) span **0.4004–0.4275**, midpoint
(0.4004 + 0.4158 + 0.4120 + 0.4275)/4 = 1.6557 / 4 = **0.4139**. All four imply **s ≈ 0.84–0.86**,
which is exactly where the WHO-cited North Kivu figure of **86%** sits, and **c ≈ 0.31–0.33**, i.e.
community-leg capture of about a third — consistent with combined new-alert swab coverage of 75.7%
times a materially incomplete alerting of community deaths.

**Chosen distribution — DRC deaths `reporting_rate`:** median **0.435**, 50% CI **[0.366, 0.513]**,
90% CI **[0.280, 0.665]** → factor median **2.30×**, 90% **1.50×–3.57×**.

*Construction, by hand.* Two independent constructions bracket the choice:

* **CFR link:** r_D = (φ_r / φ_t) × r_C = 1.34359 × 0.340 = **0.4568** (0.340 × 1.34359 = 0.456821).
* **Funnel, measured-capture branches:** **0.4139** (midpoint of 0.4004, 0.4158, 0.4120, 0.4275).

A 50/50 blend gives (0.4568 + 0.4139)/2 = 0.86070/2 = **0.43535 ⇒ 0.435**. I use an equal blend, the
same rule that reproduced last week's 0.455 from that week's pair (0.458, 0.452), so the **−0.020
move is methodological, not discretionary**: the funnel fell ~0.04 while the CFR link stayed flat
(r_C rose 0.333 → 0.340 but φ_t rose 0.380 → 0.390, almost exactly offsetting).

Why I did not go lower, given that the funnel alone says 0.414:
1. the community-share jump is partly an artefact of **Kasenyi not reporting** on the last two days,
   which mechanically suppresses the intra-CTE leg;
2. the swab-coverage comparison is partly a **convention** effect — last week's North Kivu figure was
   explicitly "new alerts", this week's record mostly says "alerts" without that qualifier, and
   North Kivu swabbed **47 of 47** and **51 of 51** newly alerted deaths on 29 and 30 October;
3. the death stream decelerated while cases accelerated, so part of last week's apparent death-side
   strength was the stream clearing a backlog — a *delay* phenomenon that should not now be re-read as
   permanent loss in the other direction.

Why I did not stay higher:
1. **Every measured community-leg indicator fell**: combined new-alert swab coverage 82.18% →
   **75.67%**, Ituri 72.46% → **69.73%**, North Kivu 94.76% → **82.15%**;
2. a **permanent-loss channel is now explicitly counted** — about 55 failed post-mortem samples in
   Ituri in four days, ~17% of bodies sampled;
3. the **WHO-cited 86% community-death share for North Kivu** independently reproduces the funnel's
   lower branch almost exactly (0.4005);
4. new dated evidence of deaths outside the count (**Bankoko, 26 deaths in three weeks, unconfirmed**)
   on top of the standing Mongbwalu and Butembo findings, and a suspected-death counter frozen since
   11 July.

The chosen median implies r_D / r_C = 0.435 / 0.340 = **1.27941** (0.340 × 1.27941 = 0.435), i.e. an
implied φ_t of 0.524 / 1.27941 = **0.4096**. That is **above** the 0.390 central assumption though
inside the stated 0.29–0.50 range, and above the pooled meta-analytic CI upper (0.402) while inside
the DRC-2012 band (0.34–0.58). I record this rather than forcing φ_t: a national mix that is 23.7%
North Kivu (55.75% crude CFR, ≈59.9% eventual), has an explicit blood stock-out in the epicentre, runs
its growth province's centres at 85–88% occupancy with up to 188 patients held outside them, has no
licensed therapeutic and sends two-thirds of its confirmed deaths through the community channel can
plausibly carry a true eventual CFR near 41%. It is nonetheless the **largest coherence strain in this
forecast** and is listed first in §9.

*Intervals.* 90% width **0.385** in absolute terms (0.665 − 0.280), relative width
0.385 / 0.435 = **0.885**, against **0.837** last week — i.e. **wider in both absolute and relative
terms**, because (i) the two constructions now disagree by 0.043 instead of 0.006, (ii) the funnel's
four branches span 0.400–0.548 on the single-week share, and (iii) the 29 October harmonisation
showed the death anchor itself can move 5.3% in a day. The 50% interval **[0.366, 0.513]** contains
all four measured-capture funnel readings and the CFR link. The lower tail reaches **0.280**, which
accommodates a world in which the Mongbwalu-style never-notified deaths, the Butembo clandestine
burials and the Bankoko cluster are typical; the upper tail reaches **0.665**, which accommodates
funnel branch (b) (0.548) plus a world in which the community channel is close to the 82% North Kivu
new-alert swab coverage times a modest never-alerted fraction.

**Implied true cumulative deaths (context only):** 5,103 / 0.435 = **≈11,730**
(50%: 9,950–13,940; 90%: 7,670–18,225).

---

## 6. Why the two metrics differ

**Deaths are better ascertained than cases (r_D 0.435 > r_C 0.340, ratio 1.279), and the difference is
earned from the data, not assumed.**

* **Mechanism.** Deaths are discrete, visible events that trigger a dedicated pillar: **75.67%** of
  newly alerted deaths across the two epicentre provinces were swabbed in the anchor week,
  **33.21%** of confirmed deaths occurred inside treatment centres where capture is near-complete, and
  the death-alert stream is where two-thirds of confirmed deaths are found. Mild and moderate
  survivors, by contrast, never present: at the anchor only **2,824 recoveries** against **5,103
  deaths** among 10,467 reported cases, with **2,540 cases (24.27%) carrying no recorded outcome at
  all**.
* **Quantified by the elevated apparent CFR.** Crude **48.75%** / censoring-adjusted **52.4%**
  against **34.83%** in Bunia, **35.99%** in Rwampara and **36.58%** in Nizi (un-censored: 37.44%,
  38.68%, 39.32%), and against the labelled **32.8% (25.8–40.2)** pooled, **31.4% / 25.1%**
  under-ascertainment-adjusted and **25–36% / 34–58%** historical benchmarks ⇒ r_D/r_C ≈ **1.344**
  before the funnel pulls the chosen value to **1.279**.
* **Independently endorsed.** The WHO Secretariat's IHR EC assessment uses mortality rather than
  cases as its growth indicator precisely because of "higher relative ascertainment of fatal
  outcomes", and its mortality-based Rt (1.55) exceeds its case-based Rt (1.24).
* **But the gap narrowed again this week, and is bounded above.** It fell **1.366 → 1.279** because
  the case side gained a new quantitative benchmark while every death-side capture indicator fell. It
  is held far below the zone-derived value (1.400) and the frontline-worker value (3.07), because
  those subgroups get earlier and better care. The documented **late-presentation pathway** (Nizi
  study) and the continued upward drift of the best-ascertained zone CFRs are further reasons not to
  push the ratio higher: part of the excess CFR is real mortality caused by patients arriving at an
  irreversible stage, not missed mild cases.

**Joint coherence check.** Implied true crude CFR at the anchor = 11,731 / 30,785 = **38.11%**
(30,785 × 0.38106 = 11,731.0); un-censoring with the same factor used for the reported series
(0.48753 / 0.524 = 0.93041) gives an eventual true CFR of 38.11% / 0.93041 = **40.96%**.
At the 50% bounds: (r_C 0.297, r_D 0.366) → 13,943 / 35,242 = 39.56% crude ≈ **42.52%** eventual;
(0.391, 0.513) → 9,947 / 26,770 = 37.16% ≈ **39.94%**. At the joint extremes: (0.222, 0.280) →
18,225 / 47,149 = 38.65% ≈ **41.54%**; (0.520, 0.665) → 7,674 / 20,129 = 38.12% ≈ **40.97%**.
Every combination sits inside the labelled **34–58%** DRC-2012 band and inside the overall 25–58%
historical span, but **all of them sit at or just above the pooled meta-analytic CI upper (40.2%)**,
which is one band higher than last week's 37.5–39.0%. That is the direct consequence of the death
side falling faster than the case side, and it is flagged as the chief uncertainty.

---

## 7. Implied corrected totals (context only — the CSV reports rates and factors)

| Metric | Reported at anchor (2026-10-31) | Implied true (median) | 50% interval | 90% interval |
|---|---|---|---|---|
| cases | 10,467 | ≈30,790 | 26,770 – 35,240 | 20,130 – 47,150 |
| deaths | 5,103 | ≈11,730 | 9,950 – 13,940 | 7,670 – 18,225 |

---

## 8. Change versus the 2026-10-27 prior, and how the prior fared

**Prior (2026-10-27, anchor 2026-10-24):** cases median **0.333**, 50% [0.288, 0.382], 90%
[0.217, 0.489]; deaths median **0.455**, 50% [0.386, 0.533], 90% [0.297, 0.678]. Same DRC-only,
19-quantile schema, so the files are directly comparable.

**How the prior's reasoning held up.**
* The prior raised the **case** rate 0.329 → 0.333 chiefly because national positivity fell to 13.78%
  on 14.4% more testing, with four cascade indicators corroborating. **The positivity half reversed**:
  it rose to **16.06%** on **12.8% less** testing, and listing depth gave back its gain
  (3.769 → 3.489). The prior's own caution that positivity "has now flipped sign five weeks running"
  and should not drive large moves was correct — it has now flipped a sixth time — and I have again
  kept the detection-side move small (−0.009). The other three indicators (verification, follow-up,
  ring opening) did hold up and improved further.
* The prior's main stated blind spot was that **"no in-repo Bayesian outbreak-size nowcast carries a
  numerical output, so no independent model check was possible."** That is **no longer true**: the
  epiforecasts record now carries a full posterior summary (release 23 October, data cut 20 October).
  It implies **less** undercount than the institutional benchmarks the prior relied on. This is the
  single largest change in the evidence base this week and the only reason the case median rose.
* The prior noted that **WHO report 23 had restored the independent weekly check**. **No report 24
  arrived**; the check is 12 days stale again, and I have taken part of last week's narrowing back.
* The prior read the death side's community share fall (64.66% → 60.00%) as "a genuine shift of deaths
  into the near-complete-capture leg", corroborated by the Katwa supervisor. **That reversed hard**:
  the share went to **66.79%**, intra-CTE deaths fell 22.3%/day, and the prior's own warning that the
  share "ranged from 36.0% to 82.2% inside one week" proved to be the right framing. Holding the
  death median *below* the funnel band last week was right; this week the funnel is below the CFR
  link and I have had to split the difference instead.
* The prior expected North Kivu's near-complete swabbing of newly alerted deaths to be the stable
  element. **It fell further** (94.76% → 82.15% on the nearest like-for-like basis), and Ituri fell
  again (72.46% → 69.73%).
* The prior flagged the **72-of-97 partner suspension** as the largest unquantified risk. It is still
  unresolved at 20 October and still unquantified; four further named outages arrived this week
  (Tshopo strike, Kasenyi strike, Bafwasende arson, Maboya arson).
* The prior did not anticipate a **count-harmonisation event**. One occurred on 29 October covering
  97% of Ituri's health zones, moving the national death total by 269 (5.3%) for one day.

**What I changed, and why.**
* **Cases 0.333 → 0.340.** A 15%-weight blend with the epiforecasts centre (0.444) gives 0.34965;
  the week's net-adverse detection movement (positivity up on less testing, listing depth down,
  case-origin measure to ~80% outside contacts, Bas-Uélé suspects never classified, epicentre absent
  from the cascade on 25 October, five named outages, against better verification, follow-up and ring
  opening) takes −0.009, giving **0.340**. Without the model the median would have **fallen** to 0.324.
* **Case 90% interval widened 0.272 → 0.298** (to [0.222, 0.520]) because two quantitative estimates
  now disagree materially and because the WHO weekly check lapsed.
* **Deaths 0.455 → 0.435.** Equal blend of the CFR link (0.4568) and the funnel's measured-capture
  midpoint (0.4139). Driven by the community share 60.00% → **66.79%** with intra-CTE deaths falling
  22.3%/day, combined new-alert swab coverage 82.18% → **75.67%**, ~55 failed post-mortem samples in
  Ituri in four days, the WHO-cited 86% North Kivu community-death share reproducing the funnel's
  lower branch, and the unconfirmed Bankoko cluster — damped by the Kasenyi non-reporting artefact and
  the North Kivu alert-convention change.
* **Death 90% interval widened 0.381 → 0.385 absolute, 0.837 → 0.885 relative**, because the two
  constructions disagree by 0.043 and because the harmonisation showed the anchor itself can move 5.3%.
* **φ_t raised 0.380 → 0.390** (range 0.28–0.50 → 0.29–0.50), on the new calculation that the
  best-ascertained zones' **un-censored** CFRs are 37.4–39.3% and have drifted up four weeks running,
  plus the Ituri blood stock-out and North Kivu's saturated centres. **φ_r 0.523 → 0.524.**
  **r_D/r_C 1.344 as the reference, 1.279 as implied by the chosen pair** (implied φ_t 0.4096).
* **Anchor advanced** 2026-10-24 → **2026-10-31** (9,964 / 4,841 → 10,467 / 5,103), a seven-day step
  with the 30 October death cell blank by design.

---

## 9. Main uncertainties

1. **The implied true eventual CFR is now ~41%, above the pooled meta-analytic CI upper (40.2%).**
   This is the direct consequence of the death reporting rate falling faster than the case rate. It is
   inside the DRC-2012 band (34–58%) and defensible for a setting with an epicentre blood stock-out, a
   saturated growth province, no licensed therapeutic and two-thirds of confirmed deaths arising
   outside care — but if the true φ_t is really ~0.36, the death reporting rate implied by the CFR
   link would be 0.524/0.36 × 0.340 = **0.495**, near the 72nd percentile of my death distribution.
2. **The two quantitative level estimates disagree by about a factor of 1.4.** WHO's 3–4×
   triangulation has a data cut **80 days** before the anchor, over which reported cases rose from
   4,665 to 10,467 (+124.4%: 4,665 × 2.2437 = 10,467.0), and gives no method detail or interval.
   epiforecasts is recent and quantitative but fitted to the same aggregate streams, with a frozen
   suspected-case input, an LLM-drafted codebase under human review, and an infections-to-date
   denominator that mixes permanent undercount with pending reports. I weighted it 15%; a reader who
   weighted it 0% would hold the case median at ~0.324, one who weighted it 50% would be at ~0.380.
3. **Positivity has now flipped sign six weeks running** (13.61 → 16.84 → 15.37 → 16.05 → 13.78 →
   16.06%). The in-repo preprint warns that an indicator behaving this way cannot be read as a
   transmission or detection signal without corroboration. This week it was *contradicted* by
   verification, follow-up and ring opening, which is why the move was kept to −0.009.
4. **The community-death share is the funnel's dominant input and it is extremely volatile.** It
   ranged **56.3%–87.0%** inside this one week and moved 6.8 points on the weekly average. The
   Kasenyi non-reporting biases the last two days upward by an unknown amount.
5. **The North Kivu swab denominator changed convention.** Last week's record said "new alerts"
   (382, 100% swabbed); this week's mostly says "alerts" (445, 75.5% swabbed). My like-for-like
   adjustment (stripping the 36 explicitly carried over on 28 October) is a judgement, not a
   measurement; if the true new-alert denominator is materially smaller, the death side belongs higher.
6. **Five named, unquantified detection outages.** The Tshopo health-personnel strike and assaults on
   teams, the Kasenyi treatment-centre strike (30–31 October), the Bafwasende treatment-centre arson
   (30 October), the Maboya point-of-control arson (29–30 October) and the unresolved 72-of-97 partner
   suspension. No in-repo source gives a headcount, a coverage share or a duration for any of them.
7. **The 29 October Ituri harmonisation is unexplained.** It affected 97% of the province's health
   zones, moved the national death total by +269 for one day, and was then reversed. Whether the
   underlying reconciliation added or removed true deaths from the eventual count is not stated
   anywhere in the repo.
8. **The epicentre dropped out of the alert cascade on 25 October** and Nord-Ubangi all week. Every
   national cascade percentage in §4 is a floor on a moving denominator.
9. **The two expected-contact measures still differ by a factor of three** (Africa CDC 23% against the
   ~7% implied by the WHO 420,000-expectation), and neither was refreshed; the only refreshed
   contact-side measure is the **case-origin** one, and it worsened to ~80%.
10. **Whether "true size of the epidemic" means cases or cases-and-deaths.** It is read here as
    **cases**; if it also covered deaths, the death reporting rate would sit near 0.25–0.33 — at or
    below the 10th percentile of the death distribution — and r_D/r_C would collapse to ~1. The same
    report's remark about "higher relative ascertainment of fatal outcomes" argues for the cases-only
    reading.
11. **φ_r (censoring adjustment).** The 10-to-11-day death-lag choice is coarse; φ_r anywhere in
    [0.507, 0.540] is defensible, which moves r_D/r_C between ~1.30 and ~1.38 at φ_t = 0.390 and hence
    the CFR-linked death level between ~0.442 and ~0.471.
12. **The funnel is not identified.** Constant-c gives 0.4297, constant-s 0.5480, Ituri-scaled c
    0.4158, combined-scaled c 0.4004, and the two-week-damped versions 0.4275 and 0.4120. I weight the
    measured-capture branches, but the choice between branches is a judgement, not a measurement.
13. **Backlog versus permanent loss.** North Kivu postponed 37–48 burials into each following day and
    Ituri 10–23. A backlogged alert that ends in a swabbed burial is reporting *delay*, which belongs
    to the late-reporting task; one that ends unswabbed, or whose sample fails, is permanent loss. The
    ~55 failed Ituri samples in four days are the only part of this the repo lets me count.
14. **The Bankoko cluster is unverified.** 26 deaths in three weeks reported by community leaders and
    explicitly not confirmed by the Bunia health zone. If real and typical of the periphery, the death
    reporting rate belongs in the lower quarter of my distribution; I have given it low weight.
15. **No serology anywhere in the repo for this outbreak.** "True cases" therefore means *true
    symptomatic infections meeting the case definition*; a material asymptomatic fraction would push
    the case reporting rate lower. The epiforecasts figure, by contrast, is for *infections*, so the
    two are not strictly the same quantity — another reason not to weight it more heavily.
16. **No independent weekly external check this round.** WHO report 23 (data as of 19 October) is
    12 days behind the anchor; nothing in the repo verifies the 25–31 October rows against a second
    source.
17. **Mobility layers are structural, not observational.** The mirror is unchanged since 2026-07-27.
    They support the *where* of under-observation but cannot quantify a reporting rate.

---

## 10. Self-check performed

* **Range:** `reporting_rate` ∈ (0,1] on both metrics (0.222–0.665); `underreporting_rate` ∈ [0,1)
  (0.335–0.778); `underreporting_factor` ≥ 1 (1.50–4.50). ✔
* **Cross-quantity coherence** — same distribution under monotone transforms, bounds swapped, checked
  on the median and every one of the 18 bounds per metric:
  * **Cases.** 1 − 0.340 = 0.660 ✔; `underreporting_rate` lo90 = 1 − `reporting_rate` hi90 =
    1 − 0.520 = 0.480 ✔; 1 − 0.462 = 0.538, 1 − 0.431 = 0.569, 1 − 0.409 = 0.591, 1 − 0.391 = 0.609,
    1 − 0.378 = 0.622, 1 − 0.367 = 0.633, 1 − 0.357 = 0.643, 1 − 0.348 = 0.652, 1 − 0.332 = 0.668,
    1 − 0.324 = 0.676, 1 − 0.316 = 0.684, 1 − 0.307 = 0.693, 1 − 0.297 = 0.703, 1 − 0.286 = 0.714,
    1 − 0.273 = 0.727, 1 − 0.254 = 0.746, 1 − 0.222 = 0.778 ✔.
    Factors: 1/0.520 = 1.9231→1.92, 1/0.462 = 2.1645→2.16, 1/0.431 = 2.3202→2.32,
    1/0.409 = 2.4450→2.44, 1/0.391 = 2.5575→2.56, 1/0.378 = 2.6455→2.65, 1/0.367 = 2.7248→2.72,
    1/0.357 = 2.8011→2.80, 1/0.348 = 2.8736→2.87, 1/0.340 = 2.9412→2.94, 1/0.332 = 3.0120→3.01,
    1/0.324 = 3.0864→3.09, 1/0.316 = 3.1646→3.16, 1/0.307 = 3.2573→3.26, 1/0.297 = 3.3670→3.37,
    1/0.286 = 3.4965→3.50, 1/0.273 = 3.6630→3.66, 1/0.254 = 3.9370→3.94, 1/0.222 = 4.5045→4.50 ✔.
  * **Deaths.** 1 − 0.435 = 0.565 ✔; 1 − 0.665 = 0.335, 1 − 0.595 = 0.405, 1 − 0.558 = 0.442,
    1 − 0.533 = 0.467, 1 − 0.513 = 0.487, 1 − 0.495 = 0.505, 1 − 0.479 = 0.521, 1 − 0.464 = 0.536,
    1 − 0.449 = 0.551, 1 − 0.421 = 0.579, 1 − 0.408 = 0.592, 1 − 0.394 = 0.606, 1 − 0.380 = 0.620,
    1 − 0.366 = 0.634, 1 − 0.349 = 0.651, 1 − 0.331 = 0.669, 1 − 0.311 = 0.689, 1 − 0.280 = 0.720 ✔.
    Factors: 1/0.665 = 1.5038→1.50, 1/0.595 = 1.6807→1.68, 1/0.558 = 1.7921→1.79,
    1/0.533 = 1.8762→1.88, 1/0.513 = 1.9493→1.95, 1/0.495 = 2.0202→2.02, 1/0.479 = 2.0877→2.09,
    1/0.464 = 2.1552→2.16, 1/0.449 = 2.2272→2.23, 1/0.435 = 2.2989→2.30, 1/0.421 = 2.3753→2.38,
    1/0.408 = 2.4510→2.45, 1/0.394 = 2.5381→2.54, 1/0.380 = 2.6316→2.63, 1/0.366 = 2.7322→2.73,
    1/0.349 = 2.8653→2.87, 1/0.331 = 3.0211→3.02, 1/0.311 = 3.2154→3.22, 1/0.280 = 3.5714→3.57 ✔.
  (All within 3-dp / 2-dp rounding; the upper tail of `reporting_rate` is the lower tail of the other
  two quantities, as required.)
* **Ordering** `lo90 ≤ lo80 ≤ … ≤ lo10 ≤ median ≤ hi10 ≤ … ≤ hi90` verified row by row on all 6 rows. ✔
* **Case/death difference justified from the evidence** (§3, §5, §6): r_D/r_C = 1.279 at the median,
  derived from φ_r/φ_t and cross-checked against the funnel, the swab-coverage data, the
  community-death share and the WHO-cited 86% North Kivu community-death figure. ✔
* **6 rows** (3 quantities × 2 metrics), `country` = `DRC`, `anchor_date` = 2026-10-31 on every row;
  header exactly
  `forecast_date,anchor_date,country,metric,quantity,lo90,lo80,lo70,lo60,lo50,lo40,lo30,lo20,lo10,median,hi10,hi20,hi30,hi40,hi50,hi60,hi70,hi80,hi90`;
  rates to 3 dp, factors to 2 dp; **no** `horizon` / `days_from_anchor` columns. ✔
* **Every current-outbreak figure traces to a file listed in §1**, and every CSV value traces to the
  construction in §4 and §5. All arithmetic done by hand and shown; **no scripts or code were run**. ✔
