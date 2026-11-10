# Present-state underreporting nowcast — 2026 Bundibugyo virus disease outbreak, **DR Congo only**

**forecast_date:** 2026-11-10 (pipeline runtime contract)
**Information cutoff (shared issue time):** 2026-11-10T00:00:00Z
**Output:** `/home/user/Ebola-Forecast-Claude-all-data/forecasts/underreporting/2026-11-10.csv`
**Prior (in-repo, revisited and scored, not copied):**
`reasoning/2026-11-03_underreporting.md` + `forecasts/underreporting/2026-11-03.csv`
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
week's laboratory-supply and treatment notes — only the high-level surveillance-capacity finding is
carried forward and the operational portions are ignored.

---

## 1. Sources actually read this run (all in-repo)

| File | Used for |
|---|---|
| `data/processed/DRC_numerical_data_daily.csv` | DRC daily cumulative confirmed cases / deaths / recoveries / suspects. Series now runs to **2026-11-07 (10,920 / 5,323)**; recoveries **2,940**, suspects in isolation **1,010**. Six new dated rows since the previous anchor (1, 3, 4, 5, 6, 7 November). **There is no 2026-11-02 row at all.** The **30 October death cell, blank last week, is now populated at 5,058** (see §2). The 7–8 October case/death cells remain blank. Suspected-case column still frozen at 2026-08-04 (270), suspected-death column at 2026-07-11 (91), suspects-under-investigation at 2026-08-04 (13,393). |
| `data/processed/DRC_numerical_data_daily_metadata.json` | Provenance (INRB-UMIE/BDBV2026-Data mirror of INSP sitreps). GitHub series `latest_date` **2026-11-06** (10,878 / 5,302 / 2,919 / 1,016); `insp_fallback` **and** `insp_gap_fallback` for **2026-11-07** (SitRep **N°177**, 10,920 / 5,323 / 2,940 / 1,010). New `github_parser_conflict` at **2026-11-06** (cases 10,878 GitHub vs 10,879 parser; recoveries 2,919 vs 2,935; GitHub retained). The 2026-10-30 conflict is now recorded and resolved: **GitHub 5,058 retained over the parser's 5,372**. The defective 7–8 October parser records ("4"/"2") remain. |
| `data/spread-summaries/spread_summary.json` | DRC national record (line 1138) with INSP daily narratives **N°171, N°173–N°177 (1, 3–7 November)**, each giving the day's new confirmed cases, the community / intra-CTE split of confirmed deaths and the day's national samples analysed and positives; and **WHO weekly external situation report 24, data as of 1 November 2026** (10,532 / 5,126; +895 cases and +480 deaths since report 23; 45 of 67 affected zones with a confirmed case in the most recent 21 days; 1,466 cases notified 12 Oct – 1 Nov; 7-day average 67–76/day). Provincial records Ituri (2271), Nord-Kivu (6800), Haut-Uélé (19377) to 7 November; zone records Bunia (4835), Rwampara (3917), Nizi (9705), Butembo (7523) and others. |
| `data/npi-summaries/npi_summary.json` | National alert cascade 1–6 November (line 1003) and WHO's weekly alert aggregate; national contact listing/follow-up 1–6 November (2200); national and provincial laboratory throughput and positivity 1–6 November (4216); Ituri safe-burial alerts, burials and post-mortem swab counts 1–5 November and the national weekly burial-request completion (3228); North Kivu safe-burial alerts, burials, swab counts and IPC ring opening 1–5 November (16016); case-holding admissions/occupancy (6640); point-of-entry traveller volumes (8616); decontamination (10020); risk communication (11601, 17911); WHO's national IPC-ring aggregate (15253). |
| `data/context-summaries/context_summary.json` | Confirmed-death community/intra-CTE record 1–5 November **and WHO report 24's own weekly death decomposition** (27136); contact-follow-up record 1–6 November with Tshopo at **52.0%** and WHO's weekly workload and performance figures (5951); the explicit note that the 6 November follow-up fall is **not comparable** between days (37935); Kasenyi treatment-centre non-reporting 1–5 November (17432); Bafwasende suspension, arson and untraced absconded cases (33056, 31832, 35046); **Tshopo "low remounting of alerts, above all of deaths"** on 6 November (29322); North Kivu saturation and patients held outside the centres (14676, 29641); WHO's weekly isolation-within-24h figures (36093); Ituri IPC ring opening and post-mortem sampling failures 1–5 November (37541); North Kivu ring opening (19703, 10329); laboratory capacity constraints at a high level (9070, 33387); health-worker toll **unchanged at 397 infections / 63 deaths on the data of 25 October 2026** (722); the standing Mongbwalu retrospective record review (3999) and the long-running harmonisation/reconciliation record (4767). |
| `data/pharma-summaries/pharma_summary.json` | Case management at the anchor week: Ituri admissions/discharges and discharges without medical advice 1–6 November (2505); **blood stock-out persisting in Ituri on 3 and 5 November** with 35–37 patients in a critical state (4287); free-care supply notes (343); Bas-Uélé suspected cases isolated in ordinary health facilities for want of a standards-compliant centre (7626); frontline-provider vaccination coverage in North Kivu at **2,266 of a 7,105 sub-target (31.9%)** (7818) — carried only as population-level coverage. |
| `data/web_research/flexible_summary.json` | Benchmarks, **all unchanged — the web-research layer was last refreshed 2026-11-03 and was not updated this run** (every `date_accessed` in `data/web_research/` is 2026-11-03 or earlier). **WHO Secretariat IHR EC "3 to 4 times larger"** (line 5366, `confidence: high`, assessment period 17 May – 12 Aug), with mortality treated as the more reliable growth indicator "given higher relative ascertainment of fatal outcomes"; pooled BDBV CFR **32.8% (25.8–40.2)**; EID 2007 reanalysis adjusted CFR **31.4% / 25.1%**; historical bands 25–36% (Uganda 2007-08) and 34–58% (DRC 2012); the "detection ceiling" preprint; and the **epiforecasts `BVDOutbreakSize`** record (1056), still at the **release of 23 October 2026, data cut-off 20 October 2026** — now 18 days behind the anchor. |
| `data/web_research/other_findings_summary.json` | Burden-gap record **unchanged** (`end_date` **2026-10-26**, line 361): WHO 2–4×, Africa CDC "30 to 40 percent detected" / "three times", Geographical (26 Oct) anonymous-clinician 3–4× flagged unverified. Funding-accountability record **unchanged** (`end_date` **2026-10-20**, line 4227): **72 of 97 implementing structures barred from field operations**, unresolved. |
| `data/web_research/effectiveness_summary.json` | Contact-tracing-coverage record **unchanged** (`end_date` **2026-11-01**, line 547): AP via CBS19/NBC/Manila Times, **about 80% of cases arising outside monitored contacts** against an Africa CDC benchmark of ≥95% from known contacts. |
| `data/web_research/acceptance_summary.json` | **Unchanged** (`end_date` **2026-11-01**, line 221): IRC community-perception survey of 21 October (80 purposive respondents, three North Kivu zones), **85% say mistrust would keep them from seeking care**, burials the top flashpoint (45%), and a cited **WHO figure that 86% of Ebola deaths in North Kivu occur in communities**; Bankoko (Bunia) unconfirmed cluster of **26 deaths in nearly three weeks**; families keeping sick relatives at home in Beni. |
| `data/processed/README_bdbv2026_mobility_data.md` | Mobility mirror unchanged (manifest `checked_at` **2026-07-27T00:18:32Z**). Structural, not observational — supports the *where* of under-observation but cannot quantify a reporting rate. |

Applied external benchmarks are labelled where they appear (§3, §4, §5) and treated as uncertain. No
remembered or off-repo numbers are used.

**Material fact about the evidence base this week:** the web-research layer did **not** refresh, so
*no new external level benchmark entered the repository*. Everything new is the INSP daily stream for
1–7 November plus **WHO external situation report 24 (data as of 1 November)**, which is the first
independent weekly corroboration in two rounds.

---

## 2. Frame and anchor

**`anchor_date` = 2026-11-07** — the latest date on or before the cutoff on which the DRC series
reports cumulative confirmed cases **or** deaths. Verified directly against the CSV tail (note the
absent 2 November row):

```
DRC,2026-10-31,10467,5103,2824,,,980,
DRC,2026-11-01,10532,5126,2834,,,961,
DRC,2026-11-03,10668,5198,2881,,,1056,
DRC,2026-11-04,10741,5230,2888,,,1026,
DRC,2026-11-05,10803,5267,2912,,,1020,
DRC,2026-11-06,10878,5302,2919,,,1016,
DRC,2026-11-07,10920,5323,2940,,,1010,
```

**Anchor values:** **10,920 cumulative confirmed cases** and **5,323 confirmed deaths**
(crude case fatality **48.75%**), from INSP situation report **N°177 for the reporting day of
7 November 2026** (41 new confirmed cases — Ituri 24, North Kivu 12, Haut-Uélé 5, a 42.3% fall on the
previous day — and 21 confirmed deaths = 12 community deaths confirmed by post-mortem swab + 9 deaths
in treatment centres; 41 of 423 samples analysed positive, 9.7%). The series is three days behind the
forecast date; nothing for 8–10 November is in the repo.

**Series-quality reconciliation — the narrative and the CSV, day by day.**

| Date | Sitrep | New confirmed cases | Samples / positives | Community deaths | Intra-CTE deaths | Deaths of day | CSV cumulative |
|---|---|---|---|---|---|---|---|
| 1 Nov | N°171 | 65 | 464 / 65 (14.0%) | 20 | 3 | 23 | 10,532 / 5,126 |
| 2 Nov | **none in repo** | (74, by difference) | — | — | — | (38, by difference) | **row absent** |
| 3 Nov | N°173 | 62 | 441 / 62 (14.1%) | 18 | 16 | 34 | 10,668 / 5,198 |
| 4 Nov | N°174 | 73 | 526 / 73 (13.8%) | 23 | 9 | 32 | 10,741 / 5,230 |
| 5 Nov | N°175 | 62 | 454 / 62 (13.7%) | 22 | 15 | 37 | 10,803 / 5,267 |
| 6 Nov | N°176 | 76 | 456 / 76 (16.7%) | 22 | 13 | 35 | 10,878 / 5,302 |
| 7 Nov | N°177 | 41 | 423 / 41 (9.7%) | 12 | 9 | 21 | **10,920 / 5,323** |

Summation checks, all by hand:
* **Cases — exact once the missing day is imputed.** 65 + 74 + 62 + 73 + 62 + 76 + 41 = **453**;
  10,467 + 453 = **10,920**, the CSV anchor to the unit. The 74 for 2 November is the residual of the
  10,532 → 10,668 step less N°173's 62.
* **Deaths — exact on the same basis.** 23 + 38 + 34 + 32 + 37 + 35 + 21 = **220**;
  5,103 + 220 = **5,323** ✓. The 38 for 2 November is the residual of the 5,126 → 5,198 step less
  N°173's 34, and it is **not decomposable** into community and intra-CTE legs (see §5).
* **Laboratory stream.** Daily national positives (65, 62, 73, 62, 76, 41) reproduce the narrative's
  daily new-case counts on **all six reported days**. The case series remains, in substance, the
  laboratory-positive series.
* **Last week's count-harmonisation anomaly is resolved, and it was a parser artefact.** The CSV now
  carries **5,058 confirmed deaths for 30 October** (GitHub value retained over the parser's 5,372),
  and the sequence **5,026 → 5,058 → 5,103** reproduces the narratives' 32 deaths on 30 October and
  45 on 31 October exactly. SitRep N°169's 5,372 (CFR 51.6%) was therefore a defective table read,
  **not** a revision of the national death count. **The ±5% count-harmonisation band I carried on the
  death anchor last week is withdrawn.** This is the single clearest "the prior was wrong, in a
  knowable direction" item of this round and it is the main reason the death interval narrows (§5).
* **One day is simply missing.** No SitRep N°172 appears anywhere in the repo and the CSV has no
  2 November row. 74 cases and 38 deaths therefore enter the anchor without a dated decomposition.
* **New same-date conflict at 6 November.** GitHub 10,878 cases / 2,919 recoveries against the
  parser's (and N°176's narrative) 10,879 / 2,935; GitHub retained. The series is 1 case below the
  INSP narrative from 6 November onward, which is why N°177 reports "41 new" while the CSV step is 42.
  Recorded as a disagreement; immaterial at this scale.

**Where in-repo sources disagree (rule: WHO / national institute over aggregators).**
* **Counts.** INSP reaches the anchor. **WHO external situation report 24 (data as of 1 November)
  arrived this round** and gives **10,532 confirmed cases and 5,126 confirmed deaths** — *identical*
  to the CSV for 1 November (9,637 + 895 = 10,532; 4,646 + 480 = 5,126, both by hand). The
  independent-verification gap narrows from **12 days to 6 days** and the two sources agree to the
  unit. This is a genuine improvement in series credibility.
* **Level benchmark.** The **WHO Secretariat's 3–4× triangulation** (`confidence: high`, data cut
  12 August, now **87 days** before the anchor) still governs over **Africa CDC's 30–40% detected /
  3×** (`confidence: med`). Against them sits the **epiforecasts** model estimate (data cut 20 October,
  now 18 days behind) implying roughly **1.5–3.4×** for *infections*. Neither was refreshed.
* **Expected true CFR.** Four literature benchmarks conflict (pooled 32.8% (25.8–40.2); adjusted
  31.4% / 25.1%; Uganda 2007-08 25–36%; DRC 2012 34–58%), and the epiforecasts posterior adds a fifth
  (0.46–0.52 at 30% CrI). None is WHO/MoH, so none takes authority precedence; triangulated in §3.
* **Community-death share.** INSP's *confirmed*-death split gives **64.29%** over the anchor week;
  **WHO report 24 independently gives 64.9%** for 26 Oct – 1 Nov against **64.3%** for 19–25 Oct and
  judges that "close to two-thirds of confirmed deaths continue to occur outside treatment
  facilities". The levels agree; WHO's series says the share has been **flat**, which is evidence that
  last week's 66.79% was noise. The IRC-cited **WHO figure of 86%** for *all* North Kivu Ebola deaths
  remains the latent-share check.
* **Contact-tracing coverage** remains unreconciled, never averaged: (a) share of *expected* contacts
  ever identified — 23% (Africa CDC, 6 Oct), ~7% (WHO 420,000-expectation, 25 Sep), 16% (AP, 21 Aug),
  12–18% / 17.7–26.5% (WHO analysis of 13 August data), none refreshed; (b) share of *listed* contacts
  seen (INSP **81.88%** over the anchor week; WHO **85.4%** for 26 Oct – 1 Nov); (c) *depth* of listing
  (**3.523** contacts per cumulative case at 5 November, against WHO's own note of 13 and an operational
  target of 40–60); (d) share of cases arising **outside** monitored contacts — **~80%**, not refreshed.
* **Follow-up comparability.** The repo itself warns that the 6 November fall to 75.4% is **not
  comparable** with 5 November because Sud-Ubangi stopped transmitting contact data and Nord-Ubangi
  fell to no contacts.
* **Alert-cascade completeness.** Provinces transmitting alert data moved **6, 5, 5, 6, 6** of eight on
  the five reported days, so all national cascade denominators below are **floors**.
* **Headline-indicator defects persist.** Suspected-case counter frozen at **270 since 4 August**,
  suspected-death counter at **91 since 11 July**, suspects-under-investigation at **13,393 since
  4 August**; 7–8 October cells still blank; the whole of 2 November missing.

---

## 3. Shared CFR structure (input to both metrics)

**Observed at the anchor (2026-11-07).**

1. **Crude CFR:** 5,323 / 10,920. 10,920 × 0.48745 = 5,322.96 ⇒ **48.75%** (48.75% at the previous
   anchor — unchanged). INSP's own narrative gives 48.7% ✓.
2. **Resolved-outcome CFR:** deaths 5,323, recoveries 2,940 ⇒ resolved **8,263**.
   8,263 × 0.64420 = 5,323.0 ⇒ **64.42%** (64.37% a week ago). Resolution completeness
   8,263 / 10,920 = **75.67%** (10,920 × 0.75668 = 8,262.9), down slightly from 75.73%; cases with no
   recorded outcome 10,920 − 8,263 = **2,657 (24.33%)**.
3. **Increments since the previous anchor (7-day step, 31 Oct → 7 Nov):** cases 10,467 → 10,920 =
   **+453** (64.71/day, against 71.86/day, **−9.9%**); deaths 5,103 → 5,323 = **+220** (31.43/day
   against 37.43/day, **−16.0%**); deaths added per case added 220 / 453 = **48.57%**
   (453 × 0.48565 = 220.0), against 52.09% a week ago. **Both streams decelerated, deaths faster.**
   WHO report 24 corroborates independently: weekly confirmed deaths fell **16.4%**, from 286 in
   19–25 October to 239 in 26 October – 1 November.
4. **Provincial and zone CFRs at the anchor (INSP tables, 7 November):** Ituri
   **7,614 / 3,594 = 47.20%** (7,614 × 0.47200 = 3,593.8); Nord-Kivu **2,697 / 1,478 = 54.80%**
   (2,697 × 0.54800 = 1,477.96), down from 55.75%; best-ascertained large zones
   **Bunia 2,041 / 717 = 35.13%**, **Rwampara 1,219 / 444 = 36.42%**, **Nizi 866 / 318 = 36.72%**.
   Ituri + Nord-Kivu = 10,311 of 10,920 = **94.42%** of the caseload; Ituri alone **69.73%**
   (WHO report 24 gives 70.6% at 1 November, "its relative contribution declining" ✓).

**Censoring-adjusted CFR among *reported* cases (φ_r).** Deaths resolve faster than recoveries, so
48.75% is biased low and 64.42% biased high. Dividing the anchor death count by the case count at
several lags (all case values from the CSV):

* 6-day lag: cases(1 Nov) = 10,532 ⇒ 10,532 × 0.50541 = 5,322.98 ⇒ **0.5054**
* 7-day lag: cases(31 Oct) = 10,467 ⇒ 10,467 × 0.50855 = 5,322.99 ⇒ **0.5086**
* 8-day lag: cases(30 Oct) = 10,414 ⇒ 10,414 × 0.51114 = 5,323.0 ⇒ **0.5111**
* 9-day lag: cases(29 Oct) = 10,351 ⇒ 10,351 × 0.51425 = 5,323.0 ⇒ **0.5143**
* **10-day lag: cases(28 Oct) = 10,274 ⇒ 10,274 × 0.51810 = 5,322.96 ⇒ 0.5181**
* **11-day lag: cases(27 Oct) = 10,193 ⇒ 10,193 × 0.52222 = 5,323.0 ⇒ 0.5222**
* 12-day lag: cases(26 Oct) = 10,141 ⇒ 10,141 × 0.52490 = 5,323.0 ⇒ **0.5249**
* 14-day lag: cases(24 Oct) = 9,964 ⇒ 9,964 × 0.53422 = 5,322.98 ⇒ **0.5342**

→ **φ_r ≈ 0.520 central** (midpoint of the 10- and 11-day lags, (0.5181 + 0.5222)/2 = 0.52016),
**defensible range [0.505, 0.534]**, down from 0.524 last week — the expected consequence of deaths
decelerating faster than cases. **This is the allowance for deaths among recent cases that have not
yet occurred or been reported** — it is what keeps reporting delay from being read as underreporting.

**Expected/true CFR (φ_t) — labelled external benchmarks, all in-repo, all uncertain:** adjusted
**31.4% / 25.1%** (EID 2007 reanalysis); pooled **32.8% (25.8–40.2)**; historical bands **25–36%**
(Uganda 2007-08) and **34–58%** (DRC 2012); best-ascertained in-repo subgroup, frontline health
personnel — **unchanged** at Africa CDC's **63 / 397 = 15.87%** on the data of 25 October; and the
**epiforecasts posterior CFR of 0.46–0.52 (30% CrI), 0.38–0.60 (90%)**.

Un-censoring the best-ascertained zone CFRs with the same factor that applies to the national series,
0.48745 / 0.520 = **0.93740**, gives **eventual** zone CFRs of

* Bunia 35.13 / 93.740 = **37.48%** (0.37476 × 0.93740 = 0.35133 ✓)
* Rwampara 36.42 / 93.740 = **38.85%** (0.38852 × 0.93740 = 0.36420 ✓)
* Nizi 36.72 / 93.740 = **39.17%** (0.39172 × 0.93740 = 0.36722 ✓)

Mean **(37.48 + 38.85 + 39.17)/3 = 115.50/3 = 38.50%**, against 38.48% last week — flat. These three
zones are the places where ascertainment is best, so they remain a **floor** on φ_t for a national mix
that also contains North Kivu at 54.80% crude (≈58.5% eventual). The health-worker cohort sits at
15.9%, so φ_t is not at the top of its band either.

**φ_t held at 0.390 central; range widened at the top from 0.29–0.50 to 0.29–0.52.** The centre is
unchanged because the zone floors were flat and North Kivu's crude CFR actually fell (55.75% →
54.80%), which lowers the national mix slightly and offsets Ituri's small rise. The upper bound is
raised to 0.52 to accommodate the epiforecasts posterior, which I had not previously used as a φ_t
benchmark. **Important caveat on that benchmark:** the model's CFR posterior (0.46–0.52 at 30% CrI)
sits almost exactly on the observed censoring-adjusted CFR of the reported series (0.520), i.e. the
model essentially *reproduces* the observed CFR rather than inferring a differentially missed mild
tail. It therefore carries little independent information about φ_t and is used only to set the upper
bound, not to move the centre.

**Ratio of death- to case-reporting rates, r_D / r_C = φ_r / φ_t** (the censoring factor cancels,
because it applies to the reported and the true series alike):

| Reference for φ_t | Arithmetic | r_D / r_C |
|---|---|---|
| epiforecasts posterior CFR upper 0.52 | 0.520 / 0.52 | **1.000** |
| Historical upper (DRC 2012 band) 0.50 | 0.520 / 0.50 | **1.040** |
| Meta-analysis CI upper 0.402 | 0.520 / 0.402 | **1.294** |
| **Chosen φ_t 0.390** | 0.520 / 0.390 | **1.333** |
| Un-censored best zone (Nizi) 0.3917 | 0.520 / 0.3917 | **1.328** |
| Best-ascertained large zone (Bunia), crude-to-crude | 0.48745 / 0.35131 | **1.388** |
| Meta-analysis pooled point 0.328 | 0.520 / 0.328 | **1.585** |
| EID adjusted, pre-intervention 0.314 | 0.520 / 0.314 | **1.656** |
| Frontline-worker cohort (Africa CDC 25 Oct), crude-to-crude | 0.48745 / 0.15869 | **3.07** |

→ **r_D / r_C ≈ 1.333 central, 1.00–1.66 range** (1.344 last week; the fall is entirely φ_r's).
Direction: **deaths remain better ascertained than cases**, corroborated institutionally by the WHO
Secretariat's IHR EC assessment, which uses mortality rather than cases as its growth indicator
"given higher relative ascertainment of fatal outcomes". The ratio is deliberately kept *below* the
zone- and cohort-derived values because health workers and Bunia residents get earlier and better care.

---

## 4. DRC — cases

**Level anchors (labelled external benchmarks, all in-repo, none refreshed this round).**

1. **WHO Secretariat, second IHR EC meeting report**, `confidence: high`: "the true size of the
   epidemic is **3 to 4 times larger** than reflected by surveillance data" ⇒ reporting_rate
   **0.250–0.333**. Data cut 12 August, **87 days** before the anchor.
2. **Africa CDC via AP/ABC News, 2 September**, `confidence: med`: "**three times**" ⇒ **0.333**.
3. **Africa CDC (Yap Boum) via AP, 21 August**, `confidence: med`: "only **30 to 40 percent** of cases
   have been detected" ⇒ **0.300–0.400**.
4. **WHO, 22–25 July**, `confidence: med`: two to four times / "more than double" ⇒ **0.250–0.500**.
5. **Geographical, 26 October**, anonymous clinician, publisher-flagged unverified ⇒ **0.250–0.333**,
   very low weight.
6. **epiforecasts `BVDOutbreakSize`**, release 23 October, data cut-off 20 October: cumulative
   **infections** of 19,852–23,821 (30% CrI), 14,896–32,793 (90%), "roughly **1.5–3.4 times** the
   laboratory-confirmed cases by the cut-off". Confirmed cases at that cut-off were **9,704**, so by
   hand 19,852 / 9,704 = **2.046**, 23,821 / 9,704 = **2.455**, 14,896 / 9,704 = **1.535**,
   32,793 / 9,704 = **3.379** ✓. Inverting: implied reporting rate **0.408–0.489 (30% CrI)** and
   **0.296–0.651 (90%)**, centre of the 30% interval ≈ **0.444**.

(1), (3) and (5) intersect on **0.300–0.333**; (2) lands at **0.333**; (6) centres on **0.444**.
I retain last week's **15% weight on (6)**: it is quantitative, independent and WHO-linked, but it is
fitted to the same aggregate streams whose suspected-case input has been frozen since 4 August, its
README states the code was LLM-drafted under human review, its denominator is *infections* rather than
case-definition cases, and its "to date" quantity is right-censored. It is also now 18 days stale,
against 87 days for the WHO triangulation, so the relative staleness argument has not changed enough
to re-weight.

**Signals pointing UP (better ascertainment), measured over the anchor week.**

| Signal | Arithmetic at the anchor week | Direction, magnitude |
|---|---|---|
| **Positivity fell sharply on *rising* throughput** | Samples 464+441+526+454+456+423 = **2,764** over 6 reported days = **460.7/day** against 444.9/day (**+3.6%**); positives 65+62+73+62+76+41 = **379**; positivity **379 / 2,764 = 13.71%** (2,764 × 0.13712 = 379.0), against **16.06%**. Ituri: samples 168+202+246+186+327 = **1,129 (225.8/day)**, positives 19+23+30+28+47 = **147** ⇒ **13.02%**, against 15.03%. North Kivu: 1,222 samples, 157 positives ⇒ **12.85%**, with **4.7% on 6 November** | **Up, strong** — this is exactly the favourable configuration (more tests per case found) and the mirror image of last week's adverse one |
| **Investigation of validated suspects became near-complete** | Investigated 337+502+539+546+506 = **2,430 of 2,448 validated = 99.26%** (2,448 × 0.99265 = 2,430.0), against **92.07%**. Only **18** validated suspects left uninvestigated all week (5 on 1 Nov, 13 on 5 Nov), against **274** last week | **Up, strong** — an uninvestigated validated suspect is a case that may never be confirmed, and that channel has nearly closed |
| **Transfer of validated suspects improved markedly** | Transferred 197+227+280+280+493 = **1,477 of 2,430 investigated ⇒ 60.78%** (2,430 × 0.60782 = 1,477.0), against **53.63%**; on 6 November alone **493 of 506 (97.4%)**, which INSP contrasts explicitly with "about half … on the preceding days" | **Up, moderate** |
| **Alert volume rose, with independent corroboration** | Alerts 2,758+3,898+3,972+3,885+4,176 = **18,689 = 3,737.8/day** against 3,373.3/day (**+10.8%**). WHO report 24 independently: **24,532 alerts in 26 Oct – 1 Nov, 3,505/day, +10.1%** on the preceding week, verification 98.7% | **Up, moderate** |
| **Independent weekly corroboration restored and exact** | **WHO external situation report 24, data as of 1 November**: 10,532 / 5,126, identical to the CSV. Gap to the anchor **6 days**, against 12 days last week | **Up, moderate** (model risk reduced) |
| **Listing depth improved** | Contacts under follow-up 38,054 at 5 November against 10,803 cumulative cases = **3.523 per case** (10,803 × 3.5226 = 38,054), against 3.489. WHO: average daily contacts **36,750** in 26 Oct – 1 Nov against **31,040** in 19–25 Oct (**+18.4%**) while cumulative cases rose ~4.7%, i.e. depth up ~13% | Up, small — still far below WHO's own note of 13 per case and the 40–60 operational target |
| **The death channel's share of case-finding fell** | Deaths added per case added **52.09% → 48.57%**; deaths/day −16.0% against cases/day −9.9% | Up, small — the case stream is finding relatively more of the non-fatal end |
| **Last week's death-anchor harmonisation scare was a parser artefact** | 30 October now 5,058 in the series, reproducing the narrative's 32 deaths of the day exactly | Up (series quality), moderate |

**Signals pointing DOWN (worse ascertainment).**

| Signal | Arithmetic / value at or near the anchor | Direction, magnitude |
|---|---|---|
| **Listed-contact follow-up fell** | Seen/under-follow-up: 30,362/36,126 (1 Nov), 33,281/39,667 (3), 30,882/37,364 (4), 31,419/38,054 (5), 24,930/33,053 (6) ⇒ **150,874 / 184,264 = 81.88%**, against **85.34%**. Excluding the 6 November day that the repo itself flags as non-comparable: 125,944 / 151,211 = **83.29%**, still below last week. Tshopo **52.0%** on 6 November; North Kivu 73.4–78.8% | **Down, moderate** |
| **Ituri IPC ring opening fell back** | Opened/expected: 16/37 (1 Nov), 22/22 (4), 15/29 (5) ⇒ **53 / 88 = 60.23%**, against **78.91%** last week. North Kivu 14/22, 9/15, 18/27, 9/16, 17/20 ⇒ 67/100 = 67.0% | **Down, moderate** |
| **Timeliness of isolation slipped** | WHO, 26 Oct – 1 Nov: of 3,550 validated suspects, 3,378 (95.2%) investigated but only **1,793 (53.1%)** isolated and transferred within 24 hours, against **54.9%** the preceding week (48.0% in mid-October) | Down, small |
| **Alert verification eased** | Verified 2,755+3,898+3,972+3,883+3,855 = **18,363 of 18,689 = 98.26%**, against **98.64%**; the whole shortfall is **6 November (92.3%)** | Down, small |
| **The case-origin measure is unchanged and bad** | **~80% of cases arise outside monitored contacts** (AP via CBS19/NBC/Manila Times, not refreshed), against Africa CDC's ≥95%-from-known-contacts benchmark | Down, moderate (standing) |
| **Named detection outages persist, one worse** | **Bafwasende (Tshopo)**: response activities **stopped for insecurity**, the health zone's **data unavailable** on 5 and 6 November, a community health relay's house burnt down, the two absconded confirmed cases still untraced, a group attempting to recover a body; **Tshopo**: "a low remounting of alerts, above all of deaths" (6 Nov), lowest contact follow-up in the country; **Kasenyi treatment centre** still transmitting no case-management data on 1, 3 and 5 November because of a provider strike (provincial completeness 27 of 28 structures); **Butuhe point of control closed since 26 September**; **Avakubi point of control non-functional for insecurity**; Bas-Uélé point-of-entry reporting completeness **45–55%**; Nord-Ubangi and Sud-Ubangi transmitting no alert or laboratory data on some days; **72 of 97 implementing structures still barred from field operations** (unresolved at 20 October) | **Down, strong but unquantified** |
| **Laboratory capacity strain at the periphery** | WHO and INSP report equipment outages and a consumable stock-out affecting the **Kisangani (Tshopo)** laboratory and one machine at **Isiro (Haut-Uélé)** (high-level capacity finding only; operational detail deliberately not carried). Against this, 26 laboratories reported results during the WHO week | Down, small-to-moderate |
| **Care-seeking and transfer refusals** | Tshopo's confirmed case no. 84 **refusing hospitalisation for 12 days** (6 Nov); North Kivu reporting resistance to investigation, to isolation or transfer and to contact follow-up (6 Nov); **4,906 Ituri travellers (3.3%) refused screening** on 5 November, with refusal rates of 24–49% at four crossings; **7 discharges without medical advice** in Ituri over the week; **23 Ituri admissions at an advanced stage** over four reported days; Bas-Uélé isolating 36–47 suspected cases in ordinary health facilities for want of a standards-compliant centre | Down, moderate |
| **Care-seeking barriers restated (standing, not refreshed)** | IRC survey (21 Oct, 80 purposive respondents): **85% say mistrust of responders would keep them from seeking care**; AP: "many people do not report symptoms or accept care"; Beni families keeping sick relatives at home | Down, moderate (low weight on the number, higher on the direction) |
| **Validation rate of alerts fell** | Validated 342+502+539+559+506 = **2,448 of 18,689 alerts = 13.10%**, against **14.64%** | Ambiguous — read as a *wider* net rather than weaker triage, because positivity fell at the same time |
| **Analysis-base defects persist, plus a new one** | Suspected-case counter frozen at **270 since 4 August**, suspected-death counter at **91 since 11 July**; 7–8 October cells blank; **the whole of 2 November is missing** (74 cases and 38 deaths enter the anchor undated); new 6 November GitHub/parser conflict | Down (documentation / comparability) |
| **The epicentre dropped out of parts of the cascade** | Provinces transmitting alert data: **6, 5, 5, 6, 6** of eight; Nord-Ubangi and Sud-Ubangi intermittently silent. Every national cascade percentage above is a floor | Down, small |

**Signals the permitted evidence does not let me assess.** No serosurvey of the affected population
exists anywhere in the repo for this outbreak, so "true cases" means *true symptomatic infections
meeting the case definition*, not true infections. No capture–recapture or line-list-completeness
study for the 2026 outbreak exists in the repo. No in-repo source quantifies the operational effect of
removing 72 of 97 implementing structures from the field, of the Bafwasende suspension, of the Kasenyi
strike, or of the Tshopo health-personnel strike. No share-of-expected-contacts figure and no
case-origin figure were refreshed this round.

**Chosen distribution — DRC cases `reporting_rate`:** median **0.349**, 50% CI **[0.305, 0.401]**,
90% CI **[0.228, 0.532]** → factor median **2.87×**, 90% **1.88×–4.39×**.

*Construction, by hand.*

* **Base (unchanged).** Blend the 3× institutional consensus point with the epiforecasts centre at 15%
  weight: 0.85 × 0.333 + 0.15 × 0.444 = 0.28305 + 0.06660 = **0.34965**. Neither input moved this week.
* **Detection-side term, cumulative.** Last week I scored the week's cascade movements **−0.009**. This
  week they reverse: positivity **16.06% → 13.71%** on **+3.6%** throughput (the configuration I said
  last week would be the favourable one), investigation **92.07% → 99.26%** with uninvestigated
  validated suspects falling **274 → 18**, transfer **53.63% → 60.78%**, alert volume **+10.8%**
  (independently corroborated at +10.1%), listing depth up ~13%, and the independent weekly check
  restored and exact — against listed-contact follow-up **85.34% → 81.88%**, Ituri ring opening
  **78.91% → 60.23%**, isolation-within-24h **54.9% → 53.1%**, verification **98.64% → 98.26%**, and
  the Bafwasende/Tshopo/Kasenyi outages. I score this week **net favourable, +0.008**. The weight falls
  on the suspect-processing and testing legs because those bear directly on *whether a true case ends
  up laboratory-confirmed*, whereas follow-up and ring opening bear more on transmission control. The
  magnitude is deliberately the same scale as last week's adverse move, and slightly smaller, because
  national positivity has now flipped sign **seven weeks running** (13.61 → 16.84 → 15.37 → 16.05 →
  13.78 → 16.06 → 13.71%) and the in-repo preprint warns against reading it alone.
* **Cumulative adjustment** = −0.009 + 0.008 = **−0.001**.
* **Result.** 0.34965 − 0.001 = **0.34865 ⇒ 0.349** (factor 1/0.349 = 2.8653 ⇒ **2.87×**).

The median therefore moves **up by 0.009**, entirely on measured field indicators, with no change in
the external benchmarks. A reader who gave the epiforecasts model 0% weight would sit at
0.333 − 0.001 = **0.332** (3.01×); one who gave it 50% would sit at **0.388** (2.58×).

*Intervals.* The 50% interval **[0.305, 0.401]** still spans the WHO 3–4× interior and the interior of
Africa CDC's 30–40%. The **90% interval is [0.228, 0.532]**, absolute width **0.304** against 0.298
last week but relative width **0.871** against 0.877 — i.e. essentially unchanged, marginally narrower
in relative terms because the independent weekly check returned and agreed to the unit, and wider in
absolute terms only because the median rose. The two quantitative estimates in the repository still
disagree materially (WHO 0.250–0.333 against epiforecasts 0.296–0.651 at 90%), and that disagreement
is what the width carries. The upper tail reaches **0.532 (1.88×)**, accommodating the model's central
range and the "more than double" reading of the July WHO statement; it stops well short of the model's
own 0.651 because that figure is for infections and no field measure supports it. The lower tail holds
at **0.228 (4.39×)**, carrying the WHO 4× bound, the 23%- and ~7%-of-expected-contacts readings, the
~80%-of-cases-outside-contacts measure, the never-tested-suspect channel and the unquantified outages.

**Implied true cumulative cases (context only):** 10,920 / 0.349 = **≈31,290**
(50%: 27,230–35,800; 90%: 20,530–47,900).

---

## 5. DRC — deaths

| Signal | Arithmetic / value | Direction, magnitude |
|---|---|---|
| **Community-death share fell back, and WHO says it has been flat all along** | INSP daily community/total confirmed deaths, 1–7 Nov: 20/23, 18/34, 23/32, 22/37, 22/35, 12/21 ⇒ **117 / 182 = 64.29%** (182 × 0.64286 = 117.0), against **66.79%** last week. **WHO report 24 independently**: community share **64.9%** in 26 Oct – 1 Nov against **64.3%** in 19–25 Oct, community deaths 184 → 155 (−15.8%) and treatment-facility deaths 102 → 84 (−17.6%). Two-week INSP: (175+117)/(262+182) = **292 / 444 = 65.77%** | **Up, moderate** — and the WHO series is direct evidence that last week's 66.79% was noise, not a shift |
| **…but part of the level is still a reporting artefact** | The **Kasenyi treatment centre transmitted no case-management data on 1, 3 and 5 November** because of a provider strike, so the intra-CTE leg remains **understated** and the community share biased **up**. If anything the true share is below 64.29%, which pushes r_D **higher**, not lower | Damping factor, favourable direction |
| **The 2 November gap leaves 38 deaths undecomposed** | No SitRep N°172 in the repo; the day's 38 confirmed deaths enter the anchor with no community/intra-CTE split, so the 64.29% is computed on 182 of the week's 220 deaths (82.7%) | Uncertainty, not direction |
| **Post-mortem swab coverage of alerted deaths: up on one convention, flat on the other** | Ituri (1, 3, 4, 5 Nov) alerts 73+115+90+102 = **380**, swabs 49+75+49+75 = **248** ⇒ **65.26%** (380 × 0.65263 = 248.0), against 63.34%. North Kivu (1, 3, 4 Nov) alerts 72+81+100 = **253**, swabs 70+53+69 = **192** ⇒ **75.89%**, against 75.51%. Combined all-alert **440/633 = 69.51%** against **69.12%** — **flat (×1.006)**. On the new-alert basis (stripping Ituri's 11+6+16+15 = 48 and North Kivu's 22+25 = 47 carried-over alerts): Ituri **248/332 = 74.70%** (against 69.73%), North Kivu **192/206 = 93.20%** (against 82.15%), combined **440/538 = 81.78%** against **75.67%** — **up (×1.081)** | **Mixed** — the new-alert improvement is partly a carried-over-count effect (47 stripped this week against 36 last week), so I treat the capture change as the **midpoint, ×1.043**, and carry both conventions as the funnel's spread |
| **The permanent-loss channel persists and is slightly worse per day** | Ituri post-mortem sampling failures: **11 (1 Nov)**, **22 (4 Nov)**, **16 (5 Nov)** = 49 over three reported days ⇒ **16.3/day**, against ~13.75/day last week. On 5 November Ituri swabbed **75 of 84** bodies | **Down, moderate** — a death that is alerted, buried and never classified is permanent loss, not delay |
| **Burial completion: Ituri flat, national down** | Ituri burials carried out **254 / 380 = 66.84%** (380 × 0.66842 = 254.0), against 67.01%. North Kivu 187 / 253 = 73.91% on the three days with denominators. **WHO national weekly: 1,060 of 1,216 requests (87.2%) completed in 26 Oct – 1 Nov against 1,150 of 1,274 (90.3%) the preceding week, with 63 refusals**; on 1 November only **117 of 203 (57.6%)** completed nationally with 80 carried forward | **Down, small-to-moderate** |
| **The near-complete-capture leg deteriorated** | North Kivu treatment and transit centres: **77.0% occupancy (1 Nov)**, **94.6% — 401 of 424 beds — with 233 of 634 patients (36.8%) held outside the centres (3 Nov)**, **90.8% with 184 of 578 outside (5 Nov)**, against 84.9–88.0% with 145–188 outside last week. Ituri at 33.6–34% with ~340–355 patients, but a **blood stock-out persisting on 3 and 5 November** with 35–37 patients in a critical state; national 918 of 1,828 beds (50.2%) occupied on 1 November | **Down, moderate** — a patient held outside a centre who dies is recorded as a community death, or not at all |
| **A named death-alert weakness appeared** | **Tshopo, 6 November: INSP lists "a low remounting of alerts, above all of deaths" first among the province's case-management challenges**, the province notifying 124 alerts of which five were validated. Bafwasende's activities are stopped and its data unavailable; a group attempted to recover a body there on 5 November | **Down, small** (small province, but it is the most literal in-repo "missed deaths" statement of the round) |
| **External benchmark on the latent community share, unchanged** | The IRC release of 21 October cites **a WHO figure that 86% of Ebola deaths in North Kivu occur in communities**. WHO's own July investigation of 430 confirmed deaths found **397 (92.3%)** occurred in the community or before admission | **Down, moderate** — both sit well above the funnel's observed 64.3%, which is why the funnel's latent s lands at 0.82–0.84 |
| **Standing structural evidence, unchanged** | National *suspected deaths* frozen at **91 since 11 July**; the in-repo **Mongbwalu record review** found **45 community deaths never notified at all** (read as "substantial under-ascertainment of community deaths"); clandestine burials at Rughenda, Butembo; the **Bankoko (Bunia)** cluster of **26 deaths in nearly three weeks**, explicitly not confirmed by health authorities | Down — unchanged |
| **Count-harmonisation uncertainty withdrawn** | The 30 October death cell now reads **5,058**, and 5,026 → 5,058 → 5,103 reproduces the narratives' 32 and 45 deaths of the day exactly. SitRep N°169's 5,372 was a parser artefact | **Interval narrowing** — the ±5% band on the death anchor is removed |
| **Deaths decelerated faster than cases** | Deaths/day **37.43 → 31.43 (−16.0%)** against cases/day **71.86 → 64.71 (−9.9%)**; deaths added per case added **52.09% → 48.57%**. WHO independently: weekly deaths −16.4% | Mixed — mechanically lowers φ_r (0.524 → 0.520) and so the CFR-linked r_D |
| **The death channel still carries much of case detection** | Across the week the daily alert stream contained **105+191+163+170+164 = 793 death alerts** of 18,689 (**4.24%**, against 3.99% last week), but **117 of the week's 182 decomposed confirmed deaths (64.3%)** were found through post-mortem swabbing of community deaths | Context: the death stream remains a separate, comparatively productive detection channel, which is why r_D > r_C |
| **CFR structure (§3)** | r_D / r_C ≈ **1.333** (1.00–1.66); WHO's own IHR EC assessment treats deaths as the **more reliably ascertained** stream | Deaths better ascertained than cases, moderately |

**Bottom-up funnel, recalibrated to the observed 64.29% community share.** Let s = true share of
deaths occurring outside designated treatment/transit centres, c = capture there, capture inside
= 0.95. Then r_D = s·c + 0.95(1−s), and the *observed* share outside, s·c / r_D, must equal **0.6429**:

* s·c = 0.6429 r_D and 0.95(1−s) = 0.3571 r_D ⇒ s·c / [0.95(1−s)] = 0.6429 / 0.3571 = **1.80034**
  ⇒ **s·c = 1.710323 (1−s)** (0.95 × 1.80034 = 1.7103230).
* Last week's chosen point (r_D = 0.435, observed share 0.6679) implies
  s·c = 0.6679 × 0.435 = **0.290537** and 0.95(1−s) = 0.3321 × 0.435 = **0.144464**
  ⇒ 1−s = 0.152067 ⇒ **s = 0.847933**, **c = 0.290537 / 0.847933 = 0.342643**.

Branches (all checked by recomputing the observed share):

* **(a) Holding c = 0.342643:** s = 1.710323 / (0.342643 + 1.710323) = 1.710323 / 2.052966 = **0.833097**;
  r_D = 0.342643 × 0.833097 + 0.95 × 0.166903 = 0.285455 + 0.158558 = **0.4440**
  (check 0.285455 / 0.444013 = 0.6429 ✓).
* **(b) Holding s = 0.847933:** c = 1.710323 × 0.152067 / 0.847933 = 0.260084 / 0.847933 = **0.306727**;
  r_D = 0.260084 + 0.144464 = **0.4045** (check 0.260084 / 0.404548 = 0.6429 ✓). Kept only as a
  lower bound: it requires community capture to have *fallen* by a tenth, which the swab data
  contradict on both conventions.
* **(c) c scaled by the Ituri new-alert swab-coverage change (74.70 / 69.73 = ×1.07127 ⇒ c = 0.367065):**
  s = 1.710323 / 2.077388 = **0.823304**;
  r_D = 0.367065 × 0.823304 + 0.95 × 0.176696 = 0.302207 + 0.167861 = **0.4701**
  (check 0.302207 / 0.470068 = 0.6429 ✓).
* **(d) c scaled by the combined new-alert change (81.78 / 75.67 = ×1.08074 ⇒ c = 0.370311):**
  s = 1.710323 / 2.080634 = **0.822020**;
  r_D = 0.370311 × 0.822020 + 0.95 × 0.177980 = 0.304408 + 0.169081 = **0.4735**
  (check 0.304408 / 0.473489 = 0.6429 ✓).
* **(e) c scaled by the midpoint of the two conventions (×1.0432 ⇒ c = 0.357445):**
  s = 1.710323 / 2.067768 = **0.827135**;
  r_D = 0.357445 × 0.827135 + 0.95 × 0.172865 = 0.295670 + 0.164222 = **0.4599**
  (check 0.295670 / 0.459892 = 0.6429 ✓).
* **(f) c scaled by the all-alert change (69.51 / 69.12 = ×1.0056 ⇒ c = 0.344562):**
  s = 1.710323 / 2.054885 = **0.832319**;
  r_D = 0.344562 × 0.832319 + 0.95 × 0.167681 = 0.286792 + 0.159297 = **0.4461**
  (check 0.286792 / 0.446089 = 0.6429 ✓).

**Damping the one-week share with the two-week share (65.77%).** Then
s·c / [0.95(1−s)] = 0.6577 / 0.3423 = **1.92142** ⇒ s·c = 0.95 × 1.92142 (1−s) = **1.825349 (1−s)**:

* **(c″)** c = 0.367065 ⇒ s = 1.825349 / 2.192414 = 0.832584;
  r_D = 0.305614 + 0.159045 = **0.4647**
* **(d″)** c = 0.370311 ⇒ s = 1.825349 / 2.195660 = 0.831353;
  r_D = 0.307851 + 0.160215 = **0.4681**
* **(e″)** c = 0.357445 ⇒ s = 1.825349 / 2.182794 = 0.836253;
  r_D = 0.298915 + 0.155560 = **0.4545**
* **(f″)** c = 0.344562 ⇒ s = 1.825349 / 2.169911 = 0.841209;
  r_D = 0.289849 + 0.150851 = **0.4407**

**Combining the branches by convention, not by count** (so that the four new-alert branches do not
outvote the two all-alert ones):

| Convention | Branches | Mean |
|---|---|---|
| All-alert swab coverage (×1.006) | (f) 0.4461, (f″) 0.4407 | **0.4434** |
| Midpoint (×1.043) | (e) 0.4599, (e″) 0.4545 | **0.4572** |
| New-alert swab coverage (×1.081) | (c) 0.4701, (d) 0.4735, (c″) 0.4647, (d″) 0.4681 | **0.4691** |

→ equal weight across the three conventions: (0.4434 + 0.4572 + 0.4691)/3 = 1.3697/3 = **0.4566**.
All branches imply **s ≈ 0.82–0.84** and **c ≈ 0.31–0.37** — community-leg capture of about a third,
consistent with combined new-alert swab coverage of ~82% times a materially incomplete alerting of
community deaths, and with the WHO-cited **86%** latent North Kivu community share and WHO's July
finding that **92.3%** of investigated confirmed deaths occurred in the community or before admission.

**Chosen distribution — DRC deaths `reporting_rate`:** median **0.453**, 50% CI **[0.387, 0.528]**,
90% CI **[0.304, 0.675]** → factor median **2.21×**, 90% **1.48×–3.29×**.

*Construction, by hand.* Two independent constructions, as last week:

* **CFR link:** r_D = (φ_r / φ_t) × r_C = 1.33333 × 0.349 = **0.4653** (0.349 × 1.33333 = 0.465332).
* **Funnel, convention-weighted:** **0.4566**.
* **Equal blend:** (0.4653 + 0.4566)/2 = 0.9219/2 = **0.46095**.
* **Community-leg adjustment, −0.008.** The funnel's inside-capture assumption of 0.95 was *not*
  earned this week: North Kivu's centres ran at **90.8–94.6%** with **184–233 patients held outside
  them**, Ituri carried a **blood stock-out** with 35–37 critical patients, Ituri post-mortem sampling
  failures rose to **~16/day**, national burial-request completion fell **90.3% → 87.2%**, Tshopo
  explicitly reports weak remounting of death alerts, and Bafwasende is shut. I score these at the
  same scale as the case-side term, **−0.008**.
* **Result.** 0.46095 − 0.008 = **0.45295 ⇒ 0.453** (factor 1/0.453 = 2.2075 ⇒ **2.21×**).

Why the median rose 0.018 rather than staying put: the funnel moved up 0.043 (0.4139 → 0.4566) because
the community share fell 2.5 points and capture did not fall, and the CFR link moved up 0.009
(0.4568 → 0.4653) because r_C rose more than φ_r fell. Why it did not rise further: the −0.008 above,
plus the fact that the community share's fall is partly offset by the Kasenyi non-reporting (which
biases the share up, so some of the "fall" is a return toward a truer, lower level — favourable — but
also means the measured series is noisy in both directions).

The chosen median implies r_D / r_C = 0.453 / 0.349 = **1.29799** (0.349 × 1.298 = 0.45300), i.e. an
implied φ_t of 0.520 / 1.298 = **0.4006**. That is above the 0.390 central assumption but now sits
**just below the pooled meta-analytic CI upper (0.402)** and well inside the DRC-2012 band (0.34–0.58)
— a clear improvement on last week's implied 0.4096, which sat above that CI upper. **Last week's
chief coherence strain has eased.**

*Intervals.* 90% width **0.371** in absolute terms (0.675 − 0.304), relative width
0.371 / 0.453 = **0.819**, against **0.885** last week — i.e. **narrower in both absolute and relative
terms**. The narrowing rests on three things, each traceable: (i) the **count-harmonisation band is
withdrawn** because the 30 October cell resolved cleanly to 5,058; (ii) the **independent weekly check
returned and agrees to the unit** (WHO report 24, 5,126 deaths at 1 November); (iii) the **two
constructions now differ by 0.0087** (0.4653 vs 0.4566) instead of 0.043. What keeps it wide: the
funnel still spans **0.4407–0.4735** across conventions and windows, the community share ranged
**52.9%–87.0%** inside this one week, 38 of the week's 220 deaths are undecomposed because 2 November
is missing, and the suspected-death counter has been frozen since 11 July. The 50% interval
**[0.387, 0.528]** contains every funnel branch and the CFR link. The lower tail reaches **0.304**,
which accommodates a world in which the Mongbwalu never-notified deaths, the Butembo clandestine
burials and the Bankoko cluster are typical of the periphery; the upper tail reaches **0.675**, which
accommodates near-complete swabbing of alerted deaths combined with only a modest never-alerted
fraction.

**Implied true cumulative deaths (context only):** 5,323 / 0.453 = **≈11,750**
(50%: 10,080–13,760; 90%: 7,890–17,510).

---

## 6. Why the two metrics differ

**Deaths are better ascertained than cases (r_D 0.453 > r_C 0.349, ratio 1.298), and the difference is
earned from the data, not assumed.**

* **Mechanism.** Deaths are discrete, visible events that trigger a dedicated pillar: **81.8%** of
  newly alerted deaths across the two epicentre provinces were swabbed in the anchor week (69.5% of
  all alerts including carried-over ones), **35.7%** of decomposed confirmed deaths occurred inside
  treatment centres where capture is near-complete, and the death-alert stream is where **64.3%** of
  confirmed deaths are found. Mild and moderate survivors, by contrast, never present: at the anchor
  only **2,940 recoveries** against **5,323 deaths** among 10,920 reported cases, with **2,657 cases
  (24.33%) carrying no recorded outcome at all**.
* **Quantified by the elevated apparent CFR.** Crude **48.75%** / censoring-adjusted **52.0%**
  against **35.13%** in Bunia, **36.42%** in Rwampara and **36.72%** in Nizi (un-censored: 37.48%,
  38.85%, 39.17%), and against the labelled **32.8% (25.8–40.2)** pooled, **31.4% / 25.1%**
  under-ascertainment-adjusted and **25–36% / 34–58%** historical benchmarks ⇒ r_D/r_C ≈ **1.333**
  before the funnel pulls the chosen value to **1.298**.
* **Independently endorsed.** The WHO Secretariat's IHR EC assessment uses mortality rather than
  cases as its growth indicator precisely because of "higher relative ascertainment of fatal
  outcomes", and its mortality-based Rt (1.55) exceeds its case-based Rt (1.24).
* **The gap widened slightly this week, and is bounded above.** It rose **1.279 → 1.298** because the
  death side recovered more than the case side. It is held far below the zone-derived value (1.388)
  and the frontline-worker value (3.07), because those subgroups get earlier and better care, and it
  is bounded below by the epiforecasts posterior, which — by reproducing the observed CFR — would
  imply a ratio of about **1.0**. The documented **late-presentation pathway** (23 Ituri admissions at
  an advanced stage in four days) and the continued upward drift of the best-ascertained zone CFRs are
  further reasons not to push the ratio higher: part of the excess CFR is real mortality caused by
  patients arriving at an irreversible stage, not missed mild cases.

**Joint coherence check.** Implied true crude CFR at the anchor = 11,750 / 31,290 = **37.55%**
(31,290 × 0.37550 = 11,749.4); un-censoring with the same factor used for the reported series
(0.48745 / 0.520 = 0.93740) gives an eventual true CFR of 37.55 / 93.740 = **40.06%**.
At the 50% bounds: (r_C 0.305, r_D 0.387) → 13,755 / 35,803 = 38.42% crude ≈ **40.99%** eventual;
(0.401, 0.528) → 10,081 / 27,232 = 37.02% ≈ **39.49%**. At the joint extremes: (0.228, 0.304) →
17,510 / 47,895 = 36.56% ≈ **39.00%**; (0.532, 0.675) → 7,886 / 20,526 = 38.42% ≈ **40.99%**.
Every combination now sits in a **39.0–41.0%** eventual band — inside the labelled 34–58% DRC-2012
band, inside the 25–58% historical span, and **straddling rather than sitting above** the pooled
meta-analytic CI upper (40.2%). Last week the same check gave 39.9–42.5%.

---

## 7. Implied corrected totals (context only — the CSV reports rates and factors)

| Metric | Reported at anchor (2026-11-07) | Implied true (median) | 50% interval | 90% interval |
|---|---|---|---|---|
| cases | 10,920 | ≈31,290 | 27,230 – 35,800 | 20,530 – 47,900 |
| deaths | 5,323 | ≈11,750 | 10,080 – 13,760 | 7,890 – 17,510 |

---

## 8. Change versus the 2026-11-03 prior, and how the prior fared

**Prior (2026-11-03, anchor 2026-10-31):** cases median **0.340**, 50% [0.297, 0.391], 90%
[0.222, 0.520]; deaths median **0.435**, 50% [0.366, 0.513], 90% [0.280, 0.665]. Same DRC-only,
19-quantile schema, so the files are directly comparable.

**How the prior's reasoning held up.**
* **The prior's biggest error was treating the 30 October death anomaly as real uncertainty.** It
  carried "a count-harmonisation uncertainty band of roughly ±5% on the death anchor" and widened the
  death interval on that account. The series now populates 30 October at **5,058**, exactly
  +32 as the narrative says, and the metadata records SitRep N°169's 5,372 as a **parser value
  rejected in favour of GitHub's**. There was no 269-death event. The band is withdrawn and the death
  interval narrows.
* **The prior over-reacted to one week of the community-death share.** It read 60.00% → 66.79% as "the
  single most adverse death-side movement of the week" and cut the death median 0.455 → 0.435.
  **WHO report 24 now shows the share was essentially flat (64.3% → 64.9%) across the same period**,
  and the INSP week fell back to 64.29%. The prior's own warning that the share "ranged from 56.3% to
  87.0% inside one week" was the right framing and should have damped the move more than it did.
* **The prior's caution on positivity was vindicated.** It kept the detection-side move to −0.009
  because positivity "has now flipped sign six weeks running". It flipped a **seventh** time, to
  13.71% — and this time on *rising* throughput, which is the favourable configuration the prior
  explicitly named. I have again kept the move small (+0.008).
* **The prior flagged the lapsed WHO weekly check as model risk.** **Report 24 arrived** (data as of
  1 November) and reproduces the national series to the unit. Part of last week's widening is
  taken back.
* **The prior expected contact follow-up to keep improving.** It **fell**, 85.34% → 81.88%, with
  Tshopo at 52.0% and the repo itself flagging the 6 November figure as non-comparable.
* **The prior expected the suspect-investigation gap to persist.** It **closed almost entirely**:
  uninvestigated validated suspects fell from 274 to 18 in the week, and transfer rose 53.6% → 60.8%.
  This was the prior's most clearly superseded adverse signal.
* **The prior listed five named unquantified detection outages.** Four persist; **Bafwasende has
  worsened** (activities stopped, data unavailable, a relay's house burnt down) and Tshopo now
  explicitly reports weak remounting of *death* alerts. None is quantified anywhere in the repo.
* **The prior flagged the implied true eventual CFR (~41%, above the pooled CI upper) as its chief
  coherence strain.** That has eased to **~40.1%**.

**What I changed, and why.**
* **Cases 0.340 → 0.349.** Same base (0.34965 from the 15%-weight epiforecasts blend); the cumulative
  detection-side adjustment moves from −0.009 to **−0.001** as this week's +0.008 largely cancels last
  week's −0.009. Drivers: positivity 16.06% → **13.71%** on **+3.6%** throughput, investigation
  92.07% → **99.26%**, transfer 53.63% → **60.78%**, alerts **+10.8%** with independent corroboration,
  listing depth +13%, independent weekly check restored — against follow-up 85.34% → **81.88%**, Ituri
  ring opening 78.91% → **60.23%**, isolation-within-24h 54.9% → **53.1%**, and the standing outages.
* **Case 90% interval [0.222, 0.520] → [0.228, 0.532]**, absolute width 0.298 → 0.304, relative width
  0.877 → **0.871** (marginally narrower, on the restored weekly check).
* **Deaths 0.435 → 0.453.** Equal blend of the CFR link (**0.4653**) and the convention-weighted funnel
  (**0.4566**) = 0.46095, less a **−0.008** community-leg adjustment for North Kivu's saturated
  centres with 184–233 patients held outside them, the Ituri blood stock-out, ~16 failed post-mortem
  samples a day, national burial-request completion 90.3% → 87.2%, Tshopo's weak death-alert stream
  and the Bafwasende shutdown.
* **Death 90% interval [0.280, 0.665] → [0.304, 0.675]**, absolute width 0.385 → **0.371**, relative
  width 0.885 → **0.819** — the first narrowing in three weeks, on the withdrawn harmonisation band,
  the restored and exactly-agreeing weekly check, and the two constructions converging from a 0.043
  gap to a 0.009 gap.
* **Funnel method refined.** Branches are now combined **by convention** (all-alert, midpoint,
  new-alert) rather than by simple count, because this week the new-alert improvement is partly a
  carried-over-count artefact and would otherwise have outvoted the flat all-alert reading 4 to 2.
* **φ_r 0.524 → 0.520** (deaths decelerated faster than cases). **φ_t centre held at 0.390**, range
  widened 0.29–0.50 → **0.29–0.52** to admit the epiforecasts posterior CFR as an upper bound, with
  the explicit caveat that that posterior merely reproduces the observed CFR.
  **r_D/r_C 1.333 as the reference, 1.298 as implied by the chosen pair** (implied φ_t 0.4006).
* **Anchor advanced** 2026-10-31 → **2026-11-07** (10,467 / 5,103 → 10,920 / 5,323), a seven-day step
  containing one wholly missing day (2 November).

---

## 9. Main uncertainties

1. **No new external level benchmark entered the repository this week.** The whole web-research layer
   was last accessed **2026-11-03** and did not refresh. The WHO 3–4× triangulation now has a data cut
   **87 days** before the anchor, over which reported cases rose from 4,665 to 10,920 (+134.1%:
   4,665 × 2.3409 = 10,920.3), and gives no method detail or interval. Everything that moved the
   median this week is a field indicator, not a level estimate.
2. **The two quantitative level estimates still disagree by about a factor of 1.4** and neither moved.
   epiforecasts is now 18 days stale, fitted to the same aggregate streams, with a frozen
   suspected-case input, an LLM-drafted codebase under human review, and an infections-to-date
   denominator. I weighted it 15%; 0% gives a case median of ~0.332, 50% gives ~0.388.
3. **Positivity has now flipped sign seven weeks running** (13.61 → 16.84 → 15.37 → 16.05 → 13.78 →
   16.06 → 13.71%). This week it was *corroborated* by investigation, transfer and alert volume, which
   is why I let it drive a +0.008 move; but the in-repo preprint's warning stands.
4. **The community-death share is the funnel's dominant input and remains volatile.** It ranged
   **52.9%–87.0%** inside this one week. WHO's independent weekly measure says it has been flat at
   64–65% for a fortnight, which is reassuring about the *level* but means my week-on-week moves are
   mostly noise. The Kasenyi non-reporting continues to bias the measured share upward by an unknown
   amount, in the direction that would raise r_D.
5. **The swab-coverage conventions disagree.** All-alert coverage was flat (69.12% → 69.51%) while
   new-alert coverage rose 8% — and the difference is driven by 47 carried-over alerts stripped this
   week against 36 last week. My midpoint treatment is a judgement, not a measurement; the two
   conventions bracket the funnel at 0.4434 and 0.4691.
6. **The whole of 2 November is missing** from the repository. Its 74 cases and 38 deaths enter the
   anchor by difference and cannot be decomposed, so the community-share denominator covers only
   182 of the week's 220 deaths (82.7%).
7. **Named, unquantified detection outages.** Bafwasende's suspension and arson, the Tshopo
   health-personnel strike and threats, the Kasenyi treatment-centre strike, the Butuhe and Avakubi
   point-of-control closures, and the unresolved 72-of-97 partner suspension. No in-repo source gives
   a headcount, a coverage share or a duration for any of them.
8. **The funnel is recursively calibrated.** Each week's s and c are re-derived from the *previous*
   week's chosen r_D, so the funnel inherits last week's level. Because last week's chosen r_D (0.435)
   was itself a blend sitting above the funnel's own reading, this week's funnel starts from a
   slightly higher c (0.3426) than last week's funnel-implied c (0.311–0.325). Part of this week's
   funnel rise is that inheritance rather than new information.
9. **The two expected-contact measures still differ by a factor of three** (Africa CDC 23% against the
   ~7% implied by the WHO 420,000-expectation), and neither was refreshed; nor was the **case-origin**
   measure (~80% of cases outside monitored contacts), which is now 9 days stale.
10. **Whether "true size of the epidemic" means cases or cases-and-deaths.** It is read here as
    **cases**; if it also covered deaths, the death reporting rate would sit near 0.25–0.33 — at or
    below the 10th percentile of the death distribution — and r_D/r_C would collapse to ~1. The same
    report's remark about "higher relative ascertainment of fatal outcomes" argues for the cases-only
    reading. The epiforecasts posterior, by reproducing the observed CFR, also implies r_D/r_C ≈ 1.
11. **φ_r (censoring adjustment).** The 10-to-11-day death-lag choice is coarse; φ_r anywhere in
    [0.505, 0.534] is defensible, which moves r_D/r_C between ~1.29 and ~1.37 at φ_t = 0.390 and hence
    the CFR-linked death level between ~0.452 and ~0.478.
12. **Backlog versus permanent loss.** Ituri carried over 6–16 burial alerts a day and North Kivu
    22–25. A backlogged alert that ends in a swabbed burial is reporting *delay*, which belongs to the
    late-reporting task; one that ends unswabbed, or whose sample fails, is permanent loss. The ~49
    failed Ituri samplings in three days are the only part of this the repo lets me count.
13. **The Bankoko cluster is unverified** and was not revisited this round. 26 deaths in three weeks
    reported by community leaders and explicitly not confirmed by the Bunia health zone. If real and
    typical of the periphery, the death reporting rate belongs in the lower quarter of my distribution.
14. **No serology anywhere in the repo for this outbreak.** "True cases" therefore means *true
    symptomatic infections meeting the case definition*; a material asymptomatic fraction would push
    the case reporting rate lower. The epiforecasts figure is for *infections*, so the two are not
    strictly the same quantity — another reason not to weight it more heavily.
15. **The anchor is three days behind the forecast date.** Nothing for 8–10 November is in the repo.
    This does not bias the nowcast (which is keyed to the anchor) but it means the most recent field
    indicators are 4 days old (the qualitative streams stop at 6 November).
16. **Mobility layers are structural, not observational.** The mirror is unchanged since 2026-07-27.
    They support the *where* of under-observation but cannot quantify a reporting rate.

---

## 10. Self-check performed

* **Range:** `reporting_rate` ∈ (0,1] on both metrics (0.228–0.675); `underreporting_rate` ∈ [0,1)
  (0.325–0.772); `underreporting_factor` ≥ 1 (1.48–4.39). ✔
* **Cross-quantity coherence** — same distribution under monotone transforms, bounds swapped, checked
  on the median and every one of the 18 bounds per metric:
  * **Cases.** 1 − 0.349 = 0.651 ✔; `underreporting_rate` lo90 = 1 − `reporting_rate` hi90 =
    1 − 0.532 = 0.468 ✔; 1 − 0.472 = 0.528, 1 − 0.441 = 0.559, 1 − 0.419 = 0.581, 1 − 0.401 = 0.599,
    1 − 0.388 = 0.612, 1 − 0.376 = 0.624, 1 − 0.366 = 0.634, 1 − 0.357 = 0.643, 1 − 0.341 = 0.659,
    1 − 0.333 = 0.667, 1 − 0.324 = 0.676, 1 − 0.315 = 0.685, 1 − 0.305 = 0.695, 1 − 0.294 = 0.706,
    1 − 0.281 = 0.719, 1 − 0.261 = 0.739, 1 − 0.228 = 0.772 ✔.
    Factors: 1/0.532 = 1.8797→1.88, 1/0.472 = 2.1186→2.12, 1/0.441 = 2.2676→2.27,
    1/0.419 = 2.3866→2.39, 1/0.401 = 2.4938→2.49, 1/0.388 = 2.5773→2.58, 1/0.376 = 2.6596→2.66,
    1/0.366 = 2.7322→2.73, 1/0.357 = 2.8011→2.80, 1/0.349 = 2.8653→2.87, 1/0.341 = 2.9326→2.93,
    1/0.333 = 3.0030→3.00, 1/0.324 = 3.0864→3.09, 1/0.315 = 3.1746→3.17, 1/0.305 = 3.2787→3.28,
    1/0.294 = 3.4014→3.40, 1/0.281 = 3.5587→3.56, 1/0.261 = 3.8314→3.83, 1/0.228 = 4.3860→4.39 ✔.
  * **Deaths.** 1 − 0.453 = 0.547 ✔; 1 − 0.675 = 0.325, 1 − 0.607 = 0.393, 1 − 0.572 = 0.428,
    1 − 0.547 = 0.453, 1 − 0.528 = 0.472, 1 − 0.511 = 0.489, 1 − 0.495 = 0.505, 1 − 0.481 = 0.519,
    1 − 0.467 = 0.533, 1 − 0.439 = 0.561, 1 − 0.427 = 0.573, 1 − 0.413 = 0.587, 1 − 0.400 = 0.600,
    1 − 0.387 = 0.613, 1 − 0.370 = 0.630, 1 − 0.353 = 0.647, 1 − 0.333 = 0.667, 1 − 0.304 = 0.696 ✔.
    Factors: 1/0.675 = 1.4815→1.48, 1/0.607 = 1.6474→1.65, 1/0.572 = 1.7483→1.75,
    1/0.547 = 1.8282→1.83, 1/0.528 = 1.8939→1.89, 1/0.511 = 1.9569→1.96, 1/0.495 = 2.0202→2.02,
    1/0.481 = 2.0790→2.08, 1/0.467 = 2.1413→2.14, 1/0.453 = 2.2075→2.21, 1/0.439 = 2.2779→2.28,
    1/0.427 = 2.3419→2.34, 1/0.413 = 2.4213→2.42, 1/0.400 = 2.5000→2.50, 1/0.387 = 2.5840→2.58,
    1/0.370 = 2.7027→2.70, 1/0.353 = 2.8329→2.83, 1/0.333 = 3.0030→3.00, 1/0.304 = 3.2895→3.29 ✔.
  (All within 3-dp / 2-dp rounding; the upper tail of `reporting_rate` is the lower tail of the other
  two quantities, as required.)
* **Ordering** `lo90 ≤ lo80 ≤ … ≤ lo10 ≤ median ≤ hi10 ≤ … ≤ hi90` verified row by row on all 6 rows. ✔
* **Case/death difference justified from the evidence** (§3, §5, §6): r_D/r_C = 1.298 at the median,
  derived from φ_r/φ_t and cross-checked against the funnel, the swab-coverage data on both
  conventions, the community-death share (INSP **and** WHO report 24) and the WHO-cited 86% North Kivu
  community-death figure. ✔
* **6 rows** (3 quantities × 2 metrics), `country` = `DRC`, `anchor_date` = 2026-11-07 on every row;
  header exactly
  `forecast_date,anchor_date,country,metric,quantity,lo90,lo80,lo70,lo60,lo50,lo40,lo30,lo20,lo10,median,hi10,hi20,hi30,hi40,hi50,hi60,hi70,hi80,hi90`;
  rates to 3 dp, factors to 2 dp; **no** `horizon` / `days_from_anchor` columns. ✔
* **Every current-outbreak figure traces to a file listed in §1**, and every CSV value traces to the
  construction in §4 and §5. All arithmetic done by hand and shown; **no scripts or code were run**. ✔
