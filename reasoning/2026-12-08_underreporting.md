# Present-state underreporting nowcast — 2026 Bundibugyo virus disease outbreak, **DR Congo only**

**forecast_date:** 2026-12-08 (pipeline runtime contract)
**Information cutoff (shared issue time):** 2026-12-08T00:00:00Z
**Output:** `/home/user/Ebola-Forecast-Claude-all-data/forecasts/underreporting/2026-12-08.csv`
**Prior (in-repo, used as a prior and learned from, not copied):**
`reasoning/2026-12-01_underreporting.md` + `forecasts/underreporting/2026-12-01.csv`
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
assay, sample-handling or treatment detail; from those **only** the high-level surveillance quantity is
carried forward (for example "N of M laboratories were functional", "X of Y alerted bodies were
swabbed"), and the protocol-like portions were ignored rather than summarised.

---

## 1. Sources actually read this run (all in-repo)

| File | Used for |
|---|---|
| `data/processed/DRC_numerical_data_daily.csv` | DRC daily cumulative confirmed cases / deaths / recoveries / suspects. Series now runs to **2026-12-05 (12,758 / 6,332)**; recoveries **3,596**, suspects in isolation **1,019**. **Six new dated rows, 30 November – 5 December, with no gaps.** The 7–8 October case/death cells remain blank. Suspected-case column still frozen at 2026-08-04 (270), suspected-death column at 2026-07-11 (91), suspects-under-investigation at 2026-08-04 (13,393). |
| `data/processed/DRC_numerical_data_daily_metadata.json` | Provenance (INRB-UMIE/BDBV2026-Data mirror of INSP sitreps). GitHub series `latest_date` **2026-12-05** for cases (12,758), deaths (6,332), recoveries (3,596) and suspects in isolation (1,019); `insp_fallback` recorded for 2026-12-05 (SitRep **N°205**, `post_url` `insp.cd/sitrep-n205-mve-bdbv-05-12-2026/`) supplying **no** values, with the three frozen columns listed as missing. **No new `github_parser_conflict` after 2026-11-06** — that remains the last logged conflict. The defective 7–8 October parser records ("4"/"2") remain. |
| `data/spread-summaries/spread_summary.json` | DRC national record (line 1293) with INSP daily narratives **N°200–N°205 (30 November – 5 December)**, each giving the day's new confirmed cases by province, the community / intra-CTE split of confirmed deaths and the day's samples analysed and positivity; provincial records Ituri (2581), Nord-Kivu (7690), Haut-Uélé (22032), Tshopo (22758); zone records Bunia (5530), Rwampara (4457), Nizi (10920), Mangala (16547), Mandima (20661), Mongbwalu (3424), Mambasa (17250), Beni (14179), Oicha (12860), Kyondo (13326), Musienene (19867), Kalunguta (25340), Mabalako (26741), Mutwanga (27195), Isiro (24672), Watsa (28477), Kabondo (25586). **WHO's weekly external situation report 27 (data as of 15 November) is still the newest WHO weekly in the repo — no report 28 exists here** (searched for reports 25–39; only 25 and 27 appear). |
| `data/npi-summaries/npi_summary.json` | National alert cascade 30 November – 5 December (line 1163); national contact follow-up 30 November – 5 December (2545); Ituri safe-burial alerts, burials and post-mortem swab counts (3748); North Kivu death alerts, burials and swabs (17991); national laboratory/sample stream (4906); case-management load (7535); Haut-Uélé and Tshopo burial/swab lines (24310, 25921); point-of-entry traveller volumes (9806); IPC ring opening (11390, 17058); RCCE (13101, 20151, 21421); responder-pay disruption (22551). |
| `data/context-summaries/context_summary.json` | Contact follow-up and the **contact-base collapse of 1–5 December** (6181, 40518); **confirmed-death community/CTE split for each of the six anchor days, and the new North Kivu three-way death-location split for 5 December** (28463); Ituri and North Kivu burial/swab reconciliation (17463, 33839); laboratory coverage including **3 of Haut-Uélé's 13 laboratories functional (23%) on 3 December** and a project to install three further Ituri laboratories (42636); **sample-stream positivity — post-mortem and control samples testing positive far more often than new samples from the living** (41924); **transfer of validated suspects, 1–5 December** (38386); **Bas-Uélé departures from isolation without authorisation and without any laboratory result — 17 exits on 30 November, and 18 of 23 exits on 3 December against only five discharged as non-cases after laboratory analysis** (39478); **Tshopo on 4 December: only 2 of 19 validated suspected cases sampled (11%), no post-mortem swab taken for any notified death alert, none of 12 safe-burial alerts acted on** (45087); alert-table and point-of-entry reporting completeness, including **South Kivu absent and Sud-Ubangi carrying no alert on 30 November** (35828, 39181); Avakubi and Iga-Barriere points of control non-functional (46380); security threats on Butembo axes (40203); arbitrary arrest of two treating physicians in Lubunga (37169); North Kivu ring/household decontamination (46867); Nord-Kivu CFR above the national average on every day of the window (21686); the standing **Mongbwalu / CECA-20 retrospective record review** (4039) and the long-running harmonisation/reconciliation record (4812). |
| `data/pharma-summaries/pharma_summary.json` | Case-management and continuity-of-care context; vaccine-dose stock lines read only as response-capacity context, with trial-operational detail excluded under the safety boundary. |
| `data/web_research/flexible_summary.json` | **epiforecasts `BVDOutbreakSize` refreshed (line 1095): development build of the rendered summary page retrieved 8 December 2026, data as of 4 December 2026** — cumulative infections to date **24,565–29,106 (30% CrI)**, **18,602–38,353 (90%)**, stated by the page as "roughly 1.5–3.0 times the **12,668** laboratory-confirmed cases in the same data"; CFR 0.49–0.54 (30%), 0.41–0.62 (90%); latest R 0.98–1.12 (0.77–1.48). The **stable** build was unchanged, still carrying data to 24 November (22,492–26,813 against 12,021). Diagnostics: joint fit worst R-hat 1.02, lowest bulk ESS 58, no divergences, but across all 12 fits the **exports fit is poor (worst R-hat 1.75, lowest bulk ESS 6, 4 divergences)** and the isolation fit also exceeds thresholds, "so estimates remain provisional". **WHO Member State briefing deck of 11 November 2026** (`apps.who.int/gb/MSPI`, `date_accessed` 2026-11-24, `confidence: high`, line 12267) **unchanged and not refreshed**: Imperial College WHO Collaborating Centre with INRB, data as of 8 November — national **10,100 observed cumulative cases, 46% of infections detected (45–48%)**, Rt 1.25; Greater Bunia **55% (52–57%)**; Central Ituri **45% (39–51%)**; Haut-Uélé/Nia-Nia **33% (29–36%)**; Nord-Kivu **45% (43–47%)**. Standing: **WHO Secretariat IHR EC "3 to 4 times larger"** (data cut 12 August, **unchanged**, with mortality treated as the more reliable growth indicator "given higher relative ascertainment of fatal outcomes"); pooled BDBV CFR **32.8% (25.8–40.2)**; EID 2007 reanalysis adjusted CFR **31.4% / 25.1%**; CFR-measurement heterogeneity caution. |
| `data/web_research/other_findings_summary.json` | **NEW (line 6704, `end_date` 2026-12-08, `confidence: med`): contact-tracing performance on three incompatible denominators.** KT Press (6 Dec), relaying Africa CDC's Dr Wessam Mankoula at a briefing of **3 December**: on a planning assumption of about 60 contacts per confirmed case, ~**750,000** contacts should have been reached, ~**200,000** have been identified (**27%**); **only 11% of newly detected cases came from people already on contact lists** (89% found outside the system); **more than 1,000 contacts lost to follow-up in November alone**. Bloomberg (7 Dec) via The Spokesman-Review: health workers reached **77.7%** of identified contacts in North Kivu against a 95% target. **NEW (6658, `end_date` 2026-12-08, `confidence: high`): national tolls circulating in the first week of December span roughly two weeks of reporting lag, mostly unflagged** — a republication artefact, not a disagreement about the series. Reuters satellite cemetery analysis record **unchanged** (6291, `end_date` 2026-11-29): Bunia excess deaths >1,000 in early November against an official Bunia Ebola toll of 707; Mongbwalu's largest cemetery alone 25% above the official >350 toll, plus several hundred further graves across seven other cemeteries; Muyembe (INRB) called the early discrepancy logical, Yap Boum (Africa CDC) called the findings broadly plausible; Reuters states its Bunia estimate is conservative. Burden-gap record **unchanged** (362, `end_date` 2026-10-26: WHO 2–4×, Africa CDC 30–40% detected / 3×, Geographical's unverified 3–4×). Community-death-share record **unchanged** (5662, `end_date` 2026-11-20). Data-quality record **unchanged** (6135: suspected cases and deaths temporarily excluded pending data standardisation). |
| `data/web_research/effectiveness_summary.json` | **Contact-tracing record updated to 8 December (606, `direction: not_working`)** with the Africa CDC 3 December figures above and a WHO risk assessment of 25 November that **more than 80% of newly reported infections were not on contact lists**. **NEW (8616, `end_date` 2026-12-08, `not_working`): early-December escalation** — WHO DG (6 Dec) says armed conflict is complicating operations in Ituri, Haut-Uélé and North Kivu, that recent clashes forced **74,000 people to flee in North Kivu and 40,000 in Ituri**, which "complicates contact tracing, patient care, decontamination and safe and dignified burials", and that WHO **evacuated or repositioned 31 staff isolated in seven Ituri health zones**, with further evacuations at Wamba and Uvira; Africa CDC recorded **15 security incidents across five provinces in November, three Ebola checkpoints closed and two Ituri laboratories stopped operating**, and **24 Africa CDC responders evacuated from Lita, Nizi, Nyakunde and Mongwalu**, all among the 20 most affected zones. **NEW (8642, `end_date` 2026-12-03): Bloomberg's own analysis of the government situation reports gives 280 confirmed deaths in the seven days through 3 December, the highest weekly toll since early September**, and states explicitly that the figure "is a floor rather than a measure of true mortality". **NEW (8703, `end_date` 2026-12-07, `partially_working`): four provinces past 42 days without a case; 17 (ministry, 7 Dec) or 18 (Africa CDC / RFI) of 69 health zones with no new case for ≥42 days; Ituri and North Kivu account for 94.1% of cases in the last 21 days.** **NEW (8779, `end_date` 2026-12-06): WHO's two stated operational priorities are preventing transmission inside health facilities and shortening the delay between symptom onset and care** — an institutional statement that late presentation is unresolved. |
| `data/web_research/acceptance_summary.json` | **NEW (8536, `end_date` 2026-12-08, `falling_acceptance`): Kisangani care pathway** — early signs mistaken for malaria or typhoid, self-medication, unlicensed facilities chosen because consultations cost less, exposure often not disclosed, and the incident-management system listing difficulties managing community alerts, validating suspected cases, and some reported individuals refusing isolation in Tshopo. **(8282, 15 Nov): Mandima — only 8 of 34 living suspected cases identified on 15 November were moved to the temporary treatment centre**, with named resisting villages. (8509): young people at Munoli-Kasinga forced open a coffin and removed the body bag of a presumed Ebola death. (8469): six-month stocktake — rumours' share of community feedback roughly halved while resistance to treatment centres and safe burials persists. Standing: IRC survey **85% say mistrust would keep them from seeking care**; Reuters field reporting (8182) that many patients were buried without ever being tested and that in Mongbwalu transient miners often had no local relatives to declare their deaths; the cited **WHO figure that 86% of Ebola deaths in North Kivu occur in communities**. |
| `data/processed/README_bdbv2026_mobility_data.md` | Mobility mirror **unchanged** (manifest `checked_at` **2026-07-27T00:18:32Z**, review date 2026-09-17, "snapshot unchanged since `checked_at`"). Structural, not observational — supports the *where* of under-observation but cannot quantify a reporting rate. |

**A cutoff note on the model input.** The epiforecasts record carries `date_published` and
`date_accessed` of **2026-12-08**, i.e. the cutoff date itself, and the figure comes from a
**development** build; the stable build was unchanged at the 24 November cut. I use the development
build because its **data cut (4 December) is one day before the anchor**, but I flag the ambiguity, and
in §4 I state exactly how much the result would move if the stable build (0.4914) were used instead
(+0.003 on the case median). Nothing else in the forecast depends on it.

Applied external benchmarks are labelled where they appear (§3, §4, §5) and treated as uncertain. No
remembered or off-repo numbers are used.

---

## 2. Frame and anchor

**`anchor_date` = 2026-12-05** — the latest date on or before the cutoff on which the DRC series
reports cumulative confirmed cases **or** deaths. Verified directly against the CSV tail
(lines 192–198):

```
DRC,2026-11-29,12366,6082,3421,,,1194,
DRC,2026-11-30,12426,6122,3451,,,1197,
DRC,2026-12-01,12484,6162,3474,,,1244,
DRC,2026-12-02,12550,6209,3512,,,1194,
DRC,2026-12-03,12617,6258,3543,,,1117,
DRC,2026-12-04,12668,6289,3565,,,1074,
DRC,2026-12-05,12758,6332,3596,,,1019,
```

**Anchor values:** **12,758 cumulative confirmed cases** and **6,332 confirmed deaths**
(crude case fatality **49.63%**), from INSP situation report **N°205 for the reporting day of
5 December 2026** (90 new confirmed cases — Ituri 43, Nord-Kivu 42, Haut-Uélé 4, Tshopo 1 — and
43 confirmed deaths = 30 community deaths + 13 deaths in treatment centres; 90 of 443 samples analysed
positive, 20.3%). The series is three days behind the forecast date; nothing for 6–7 December is in it.

**Series-quality reconciliation — the narrative and the CSV, day by day.**

| Date | Sitrep | New confirmed cases | Community deaths | Intra-CTE deaths | Deaths of day | Samples | Positivity | CSV cumulative |
|---|---|---|---|---|---|---|---|---|
| 30 Nov | N°200 | 60 | 26 | 14 | 40 | 514 | 12.4% | 12,426 / 6,122 |
| 1 Dec | N°201 | 58 | 25 | 15 | 40 | 543 | 10.7% | 12,484 / 6,162 |
| 2 Dec | N°202 | 66 | 27 | 20 | 47 | 567 | 11.6% | 12,550 / 6,209 |
| 3 Dec | N°203 | 67 | 30 | 19 | 49 | 491 | 13.6% | 12,617 / 6,258 |
| 4 Dec | N°204 | 51 | 20 | 11 | 31 | 631 | 8.1% | 12,668 / 6,289 |
| 5 Dec | N°205 | 90 | 30 | 13 | 43 | 443 | 20.3% | **12,758 / 6,332** |

Summation checks, all by hand:
* **Cases — exact, no imputation.** 60 + 58 + 66 + 67 + 51 + 90 = **392**
  (60+58 = 118; +66 = 184; +67 = 251; +51 = 302; +90 = 392); 12,366 + 392 = **12,758**, the CSV anchor
  to the unit ✓.
* **Deaths — exact, no gap.** 40 + 40 + 47 + 49 + 31 + 43 = **250**
  (40+40 = 80; +47 = 127; +49 = 176; +31 = 207; +43 = 250); 6,082 + 250 = **6,332** ✓.
  **Second consecutive week reconciling exactly on both streams.**
* **Community / intra-CTE decomposition complete for all six days.** Community
  26 + 25 + 27 + 30 + 20 + 30 = **158** (26+25 = 51; +27 = 78; +30 = 108; +20 = 128; +30 = 158).
  Intra-CTE 14 + 15 + 20 + 19 + 11 + 13 = **92** (14+15 = 29; +20 = 49; +19 = 68; +11 = 79; +13 = 92).
  158 + 92 = **250** ✓. Fourth consecutive week at 100% decomposability.
* **Laboratory stream.** On all six days the national daily positives (60, 58, 66, 67, 51, 90)
  reproduce the narrative's daily new-case counts exactly. The case series remains, in substance, the
  laboratory-positive series.
* **An independent reproduction of the death series.** Bloomberg's own analysis of the government
  situation reports gives **280 confirmed deaths in the seven days through 3 December**. By hand from
  the CSV: 47 + 31 + 26 + 40 + 40 + 47 + 49 = **280** (47+31 = 78; +26 = 104; +40 = 144; +40 = 184;
  +47 = 231; +49 = 280) ✓. An outside party working from the same sitreps lands on the series to the
  unit — a genuine, if narrow, external check on the *arithmetic* of the series (not on its coverage).
* **No new same-date conflict.** The metadata's last `github_parser_conflict` is 6 November.

**Where in-repo sources disagree (rule: WHO / national institute over aggregators).**
* **Counts.** INSP reaches the anchor. **WHO external situation report 27 (data as of 15 November)**
  remains the newest WHO weekly in the repo, so **the independent-verification gap has widened from
  14 days to 20 days**. Adverse for model risk; it is not evidence about ascertainment.
* **A republication artefact, not a disagreement.** The new `other_findings` record (6658) documents
  that early-December national tolls in circulation span roughly two weeks of reporting lag — Radio
  Okapi and CongoQuotidien still carrying 12,254 / 6,025 (27 November) on 2 and 6 December, ABC News
  12,617 / 6,258 (3 December) on 7 December, Bloomberg 12,668 / 6,289 (4 December) on 7 December. Every
  one of those pairs **matches the CSV for its own cut-off date**. The spread is stale republication,
  not a contested series.
* **One substantive conflict with the series.** The WHO Director-General's 6 December statement, as
  relayed, says "**more than 95% of new cases are reported in North Kivu**". The INSP tables for the
  anchor window say otherwise: Nord-Kivu supplied 42 of the 90 new cases on 5 December (46.7%) and the
  health ministry's own 7 December statement puts **Ituri and North Kivu together at 94.1%** of cases
  in the last 21 days. I treat the DG line as a loose paraphrase of the two-province concentration and
  **do not use it**; it is logged here as a disagreement with the series.
* **Level benchmark, case side — authority ordering unchanged but now 27 days stale.** The **WHO
  Member State briefing deck of 11 November** (Imperial/INRB, data to 8 November, `confidence: high`)
  gives **46% of infections detected (45–48%)**; 8 Nov → 5 Dec = **27 days**. **Not refreshed for a
  fourth consecutive week.** The **WHO Secretariat's August "3 to 4 times larger"** is now **115 days**
  behind the anchor (12 Aug → 5 Dec = 19 + 30 + 31 + 30 + 5 = 115) and has not been withdrawn. The
  refreshed **epiforecasts** nowcast (data to 4 December, one day before the anchor) implies a centre
  of ≈**0.4755** for infections (§4).
* **The deck-versus-series gap, unchanged.** The deck reports **10,100 observed cumulative cases** as
  of 8 November against the series' **10,990** for that date — a shortfall of **890 (8.10%)**. Read
  against the series' own numerator, the deck's infection estimate (10,100 / 0.46 = **21,957**) would
  imply 10,990 / 21,957 = **50.05%**, i.e. *more* optimistic than 46%. I use 0.46 at face value, the
  conservative choice.
* **Expected true CFR.** Benchmarks still conflict: pooled **32.8% (25.8–40.2)**; EID adjusted
  **31.4% / 25.1%**; Uganda 2007-08 **25–36%**; DRC 2012 **34–58%**; the in-repo zone observations at
  the anchor span **Kabondo 18.18%** to **Beni 65.74%**; and the epiforecasts posterior CFR
  **0.49–0.54 (30% CrI), 0.41–0.62 (90%)**. None is WHO/MoH, so none takes authority precedence;
  triangulated in §3.
* **Community-death share — stable.** INSP's own *confirmed*-death split gives **63.20%** over the six
  anchor days and **63.91%** over the last fifteen days; WHO's press conference says **two-thirds**;
  Africa CDC's 5 November data (via Reuters) say **more than 60%**; Africa CDC elsewhere ">65%"; MSF
  "nearly two-thirds". Only AP's "about one-third" (15 Nov) remains an outlier. The IRC-cited **WHO
  figure of 86%** for *all* North Kivu Ebola deaths remains the latent-share check, as does WHO's July
  finding that **92.3%** of 430 investigated confirmed deaths occurred in the community or before
  admission.
* **Contact-tracing coverage** remains unreconciled on **three** denominators and is never averaged:
  (a) share of *expected* contacts ever identified — **27%** (Africa CDC, 3 Dec, on a 60-per-case
  planning assumption), against 23% (6 Oct), ~7% (WHO 420,000-expectation, 25 Sep) and 16% (AP,
  21 Aug) on different assumptions; (b) share of *listed* contacts seen (INSP **81.45%** over the
  anchor six days; Bloomberg's 77.7% for North Kivu); (c) share of cases arising **outside** monitored
  contacts — **Africa CDC, 3 December: only 11% of newly detected cases came from known contact
  lists**, i.e. **89% outside**, the most adverse value ever recorded in this task, against "<15%"
  (5 Nov data) and WHO's 25 November risk assessment of ">80% not on contact lists". Listing *depth*
  is **2.832** contacts per cumulative case this week, against WHO's own note of 13 and an operational
  target of 40–60.
* **Cascade-denominator completeness still partial.** On 30 November the national alert table covered
  only **six** of eight provinces (South Kivu absent, Sud-Ubangi's row carrying no alert at all); seven
  provinces transmitted on each of 1–5 December. Sud-Ubangi's and Bas-Uélé's contact indicators are
  carried as "not available" throughout. All national cascade denominators below are therefore
  **floors**.
* **Headline-indicator defects persist.** Suspected-case counter frozen at **270 since 4 August**,
  suspected-death counter at **91 since 11 July**, suspects-under-investigation at **13,393 since
  4 August**; 7–8 October cells still blank; the US CDC / Contagion Live note that suspected streams
  are excluded pending data standardisation stands.

---

## 3. Shared CFR structure (input to both metrics)

**Observed at the anchor (2026-12-05).**

1. **Crude CFR:** 6,332 / 12,758. 12,758 × 0.49631 = 6,332.0 ⇒ **49.63%** (49.18% at the previous
   anchor). INSP's own narrative gives 49.6% ✓.
2. **Resolved-outcome CFR:** deaths 6,332, recoveries 3,596 ⇒ resolved **9,928**.
   9,928 × 0.63780 = 6,332.0 ⇒ **63.78%** (64.00% a week ago). Resolution completeness
   9,928 / 12,758 = **77.82%** (12,758 × 0.77818 = 9,928.0), up from 76.85%; cases with no recorded
   outcome 12,758 − 9,928 = **2,830 (22.18%)**.
3. **Increments since the previous anchor (6-day step, 29 Nov → 5 Dec):** cases 12,366 → 12,758 =
   **+392** (392/6 = **65.33/day**, against 67.11/day, **−2.7%**); deaths 6,082 → 6,332 = **+250**
   (250/6 = **41.67/day** against 34.11/day, **+22.2%**); deaths added per case added
   250 / 392 = **63.78%** (392 × 0.63776 = 250.0), against 50.83% a week ago. **Deaths accelerated
   sharply while cases did not** — the mirror image of last week — which pushes the level ratio up and
   is, on its face, mildly adverse for case ascertainment (fewer non-fatal cases entering the count per
   death). Bloomberg independently calls the week to 3 December a three-month high in confirmed deaths.
4. **Provincial and zone CFRs at the anchor (INSP tables, 5 December):** Ituri
   **8,420 / 3,994 = 47.43%** (8,420 × 0.47435 = 3,994.0, INSP gives 47.4% ✓); Nord-Kivu
   **3,593 / 2,042 = 56.83%** (3,593 × 0.56833 = 2,042.0, INSP gives 56.8% ✓), up from 56.10%;
   Haut-Uélé **597 / 251 = 42.04%**; Tshopo **120 / 38 = 31.67%**. Best-ascertained large zones
   **Bunia 2,241 / 827 = 36.90%** (2,241 × 0.36903 = 827.0, INSP 36.9% ✓),
   **Rwampara 1,300 / 498 = 38.31%** (1,300 × 0.38308 = 498.0, INSP 38.3% ✓),
   **Nizi 922 / 354 = 38.40%** (922 × 0.38395 = 354.0, INSP 38.4% ✓), and the newly prominent
   **Mangala 490 / 188 = 38.37%**. At the other end **Beni 1,220 / 802 = 65.74%**,
   **Mambasa 199 / 114 = 57.29%**, **Kalunguta 142 / 73 = 51.41%**, **Musienene 205 / 105 = 51.22%**,
   **Mongbwalu 759 / 381 = 50.20%**, **Mandima 758 / 369 = 48.68%**; low zones
   **Mutwanga 192 / 72 = 37.50%**, **Mabalako 179 / 65 = 36.31%**, **Watsa 27 / 6 = 22.22%**,
   **Kabondo 33 / 6 = 18.18%**. Ituri + Nord-Kivu = 12,013 of 12,758 = **94.16%** of the caseload
   (which matches the ministry's independently stated 94.1% for the last 21 days); Ituri alone
   **66.00%** (12,758 × 0.66 = 8,420.3), down from 66.84% — Nord-Kivu is now **28.16%**
   (12,758 × 0.28163 = 3,592.9), up from 27.26%.

**Censoring-adjusted CFR among *reported* cases (φ_r).** Deaths resolve faster than recoveries, so
49.63% is biased low and 63.78% biased high. Dividing the anchor death count by the case count at
several lags (all case values from the CSV):

* 6-day lag: cases(29 Nov) = 12,366 ⇒ 12,366 × 0.51205 = 6,332.0 ⇒ **0.5120**
* 7-day lag: cases(28 Nov) = 12,318 ⇒ 12,318 × 0.51404 = 6,332.0 ⇒ **0.5140**
* 8-day lag: cases(27 Nov) = 12,254 ⇒ 12,254 × 0.51673 = 6,332.0 ⇒ **0.5167**
* 9-day lag: cases(26 Nov) = 12,176 ⇒ 12,176 × 0.52004 = 6,332.0 ⇒ **0.5200**
* **10-day lag: cases(25 Nov) = 12,089 ⇒ 12,089 × 0.52378 = 6,332.0 ⇒ 0.5238**
* **11-day lag: cases(24 Nov) = 12,021 ⇒ 12,021 × 0.52674 = 6,332.0 ⇒ 0.5267**
* 13-day lag: cases(22 Nov) = 11,886 ⇒ 11,886 × 0.53273 = 6,332.0 ⇒ **0.5327**
* 14-day lag: cases(21 Nov) = 11,821 ⇒ 11,821 × 0.53566 = 6,332.0 ⇒ **0.5357**

→ **φ_r ≈ 0.525 central** (midpoint of the 10- and 11-day lags, (0.5238 + 0.5267)/2 = 0.52525),
**defensible range [0.512, 0.536]** — up half a hundredth from last week's 0.520, because deaths
accelerated while cases did not. **This is the allowance for deaths among recent cases that have not
yet occurred or been reported** — it is what keeps reporting delay from being read as underreporting.
The 10–11-day lag convention is unchanged from previous rounds and is retained for comparability.

**Expected/true CFR (φ_t) — labelled external benchmarks, all in-repo, all uncertain:** adjusted
**31.4% / 25.1%** (EID 2007 reanalysis); pooled **32.8% (25.8–40.2)**; historical bands **25–36%**
(Uganda 2007-08) and **34–58%** (DRC 2012); the best-ascertained in-repo subgroup, frontline health
personnel, **unchanged** at Africa CDC's **63 / 397 = 15.87%** (data of 25 October); and the
**epiforecasts posterior CFR of 0.49–0.54 (30% CrI), 0.41–0.62 (90%)**.

Un-censoring the best-ascertained zone CFRs with the same factor that applies to the national series,
0.49631 / 0.525 = **0.94536**, gives **eventual** zone CFRs of

* Bunia 0.36903 / 0.94536 = **39.04%** (0.39036 × 0.94536 = 0.369030 ✓)
* Rwampara 0.38308 / 0.94536 = **40.52%** (0.40522 × 0.94536 = 0.383079 ✓)
* Nizi 0.38395 / 0.94536 = **40.61%** (0.40614 × 0.94536 = 0.383949 ✓)

Mean **(39.04 + 40.52 + 40.61)/3 = 120.17/3 = 40.06%**, against 39.76% last week — up 0.30 points,
because all three zones' crude CFRs rose (Bunia 36.65 → 36.90, Rwampara 38.15 → 38.31, Nizi
38.02 → 38.40). Mangala, un-censored, gives 0.38367 / 0.94536 = 40.58%, consistent. These zones are
where ascertainment is best, so they remain the reference level for φ_t in a national mix that also
contains Nord-Kivu at 56.83% crude, Beni at 65.74% and Mambasa at 57.29%. The health-worker cohort
sits at 15.9%, so φ_t is not at the top of its band either.

**φ_t raised from 0.400 to 0.403; range held at 0.29–0.55.** The centre moves up by the same amount as
the best-ascertained-zone reference (39.76% → **40.06%**) while the national caseload shifted further
towards Nord-Kivu (share 27.26% → 28.16%) at a rising provincial CFR (56.10% → 56.83%). The upper bound
stays at 0.55 to accommodate the epiforecasts posterior. **Caveat, unchanged:** the model's CFR
posterior brackets the observed censoring-adjusted CFR of the reported series (0.525), i.e. the model
essentially *reproduces* the observed CFR rather than inferring a differentially missed mild tail. It
is therefore used only to set the upper bound, not to move the centre.

**Ratio of death- to case-reporting rates, r_D / r_C = φ_r / φ_t** (the censoring factor cancels,
because it applies to the reported and the true series alike):

| Reference for φ_t | Arithmetic | r_D / r_C |
|---|---|---|
| epiforecasts posterior CFR 30% upper 0.54 | 0.525 / 0.54 | **0.972** |
| epiforecasts posterior CFR 30% lower 0.49 | 0.525 / 0.49 | **1.071** |
| Historical upper (DRC 2012 band) 0.50 | 0.525 / 0.50 | **1.050** |
| Meta-analysis CI upper 0.402 | 0.525 / 0.402 | **1.306** |
| **Chosen φ_t 0.403** | 0.525 / 0.403 | **1.303** |
| Best-ascertained large zone (Bunia), crude-to-crude | 0.49631 / 0.36903 | **1.345** |
| Meta-analysis pooled point 0.328 | 0.525 / 0.328 | **1.601** |
| EID adjusted, pre-intervention 0.314 | 0.525 / 0.314 | **1.672** |
| Frontline-worker cohort (Africa CDC 25 Oct), crude-to-crude | 0.49631 / 0.15869 | **3.13** |

→ **r_D / r_C ≈ 1.303 central, 0.97–1.67 range** (1.300 last week; essentially unchanged, because φ_r
and φ_t rose together). Direction: **deaths remain better ascertained than cases**, corroborated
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
   Haut-Uélé/Nia-Nia **0.33 (0.29–0.36)**. **27 days** before the anchor; **not refreshed**.
2. **WHO Secretariat, second IHR EC meeting report**, `confidence: high`: "the true size of the
   epidemic is **3 to 4 times larger** than reflected by surveillance data" ⇒ reporting_rate
   **0.250–0.333**. Data cut 12 August, **115 days** before the anchor. **Not refreshed, not
   withdrawn.**
3. **Africa CDC via AP/ABC News, 2 September**, `confidence: med`: "**three times**" ⇒ **0.333**.
4. **Africa CDC (Yap Boum) via AP, 21 August**, `confidence: med`: "only **30 to 40 percent** of cases
   have been detected" ⇒ **0.300–0.400**.
5. **Geographical, 26 October**, anonymous clinician, publisher-flagged unverified ⇒ **0.250–0.333**,
   very low weight.
6. **epiforecasts `BVDOutbreakSize`, REFRESHED (development build, data as of 4 December 2026)**:
   cumulative **infections** of **24,565–29,106 (30% CrI)** and **18,602–38,353 (90%)** against
   **12,668** laboratory-confirmed cases in the same data (the series' value for 4 December ✓).
   Inverting, by hand:
   * 12,668 / 24,565 = **0.5157** (24,565 × 0.5157 = 12,668.1 ✓)
   * 12,668 / 29,106 = **0.4352** (29,106 × 0.4352 = 12,666.9; × 0.43524 = 12,668.1 ✓)
   * 12,668 / 18,602 = **0.6810** (18,602 × 0.6810 = 12,667.9 ✓)
   * 12,668 / 38,353 = **0.3303** (38,353 × 0.3303 = 12,668.0 ✓)
   ⇒ implied reporting rate **0.435–0.516 (30% CrI)**, **0.330–0.681 (90%)**; centre of the 30%
   interval (0.4352 + 0.5157)/2 = 0.95090/2 = **0.47545**. Multipliers **1.94–2.30 (30%)**,
   **1.47–3.03 (90%)** — the page itself says "roughly 1.5–3.0 times".
   **Stability check:** the last four releases imply centres of 0.490, 0.4915, 0.4914 and now
   **0.4755**. **The model has moved for the first time in four releases, and it moved down**
   (−0.016). The 24 November **stable** build is unchanged at 0.4914.
   **Caveat:** the joint fit passes with warnings (worst R-hat 1.02, lowest bulk ESS 58, no
   divergences), but the exports fit is poor (worst R-hat 1.75, lowest bulk ESS 6) and the isolation
   fit exceeds thresholds, so the authors state the estimates remain provisional; and this figure comes
   from a development build published on the cutoff date (see §1).

(1) and (6) now intersect on roughly **0.46–0.48**; (2), (3), (4) and (5) intersect on
**0.300–0.333**. The level evidence remains split into a **stale pessimistic cluster** and a
**fresher optimistic cluster**, and this week the optimistic cluster's model member moved *towards*
the pessimistic one while its institutional member went a fourth week without refresh.

**Weighting decision, stated explicitly (changed from last week).**
* **WHO Member State deck (0.46): weight 0.28 → 0.26.** It is still WHO-published, `confidence: high`,
  interval-bearing, and its sub-national ascertainment ordering (Bunia 55% > Nord-Kivu/Central Ituri
  45% > Haut-Uélé 33%) still matches the CFR ordering in the INSP tables (Bunia 36.9% crude CFR, the
  lowest of any large zone; Nord-Kivu 56.8%; Haut-Uélé thinly covered with 3 of 13 laboratories
  functional). Against it: **27 days stale and a fourth week unrefreshed**, an "observed cases" object
  8.1% below the series, infections rather than case-definition cases, one briefing slide with no
  published method. I shave 0.02 for staleness alone, because nothing contradicts the number itself.
* **epiforecasts (0.4755): weight 0.17 → 0.19.** Its **data cut is now one day before the anchor** —
  the only estimate in the whole evidence base with a near-anchor cut — and its diagnostics are the
  same as last week's. Against it: fitted to aggregate streams whose suspected-case input has been
  frozen since 4 August, LLM-drafted code under human review per its own README, an infections
  denominator, a poor exports sub-fit, and a development-build publication on the cutoff date. The
  raise is small for those reasons.
* **Stale institutional consensus (0.333): weight 0.55, unchanged.** Still the majority weight, because
  it is the only reading with field corroboration — and that corroboration got **worse** again this
  week: Africa CDC's 3 December briefing puts **only 11% of newly detected cases as coming from known
  contact lists**, against "<15%" a month earlier.

**Signals pointing UP (better ascertainment), measured over the six anchor days.**

| Signal | Arithmetic at the anchor window | Direction, magnitude |
|---|---|---|
| **Testing volume stabilised and yield fell — last week's worst adverse item reversed** | Samples 514+543+567+491+631+443 = **3,189** (514+543 = 1,057; +567 = 1,624; +491 = 2,115; +631 = 2,746; +443 = 3,189) ⇒ **531.5/day** against 525.67 (**+1.1%**); positives **392**; positivity **392 / 3,189 = 12.29%** (3,189 × 0.12292 = 392.0) against **12.77%**; samples per confirmed case 3,189 / 392 = **8.14** against 7.83 (**+3.9%**) | **Up, moderate** — the single largest favourable movement of the round |
| **Alert net much broader** | Alerts 5,323+5,347+5,728+4,487+5,651+4,625 = **31,161** (5,323+5,347 = 10,670; +5,728 = 16,398; +4,487 = 20,885; +5,651 = 26,536; +4,625 = 31,161) ⇒ **5,193.5/day** against 3,942.0 (**+31.7%**); **100% verified on all six days**; all validated suspects investigated on all six days | **Up, moderate** |
| **More suspects validated and investigated per day** | Validated 557+531+540+449+567+433 = **3,077** (557+531 = 1,088; +540 = 1,628; +449 = 2,077; +567 = 2,644; +433 = 3,077) ⇒ **512.8/day** against 438.0 (**+17.1%**). Validation *rate* 3,077 / 31,161 = **9.88%** against 11.11% — consistent with a broader, lower-yield net rather than a tighter one | Up, moderate (rate down, volume up) |
| **Transfer of validated suspects up on the window average** | Transferred 287+280+266+228+264+196 = **1,521** (287+280 = 567; +266 = 833; +228 = 1,061; +264 = 1,325; +196 = 1,521) ⇒ **1,521 / 3,077 = 49.43%** (3,077 × 0.4943 = 1,521.0) against **48.38%** | Up, small — but see the adverse column: it falls monotonically within the window |
| **Follow-up of listed contacts up 2.6 points** | Seen/under-follow-up 31,204/38,367 (30 Nov, 81.3%), 32,065/39,496 (1 Dec, 81.2%), 31,048/38,677 (2 Dec, 80.3%), 30,741/37,217 (3 Dec, 82.6%), 26,141/31,721 (4 Dec, 82.4%), 22,933/28,319 (5 Dec, 81.0%). Window **174,132 / 213,797 = 81.45%** (213,797 × 0.8145 = 174,138; × 0.81447 = 174,132 ✓) against **78.87%** | Up, small — and see the adverse column: the base shrank 28% |
| **Share of expected contacts ever identified improved** | Africa CDC, 3 December: ~200,000 of ~750,000 = **27%**, against 23% on 6 October | Up, small — different planning denominators across dates, so weak |
| **Record completeness and an external arithmetic check** | All six days present; cases **and** deaths reconcile to the unit (392, 250); all 250 deaths decomposed; **Bloomberg's independent count of 280 deaths in the week to 3 December reproduces the series exactly** | Up, small-moderate |
| **Geographic contraction** | Ministry (7 Dec): four provinces past 42 days without a case; **17 of 69 health zones with no new case for ≥42 days** (Africa CDC / RFI say 18), 6 more at 21–42 days; Ituri + North Kivu = 94.1% of the last 21 days, which the INSP tables independently confirm (12,013/12,758 = 94.16% cumulative) | Up, small — fewer places to miss cases, but these are low-burden areas |
| **Laboratory build-out** | Project to install three further laboratories in Fataki, Bambu-Mine and Mangala (Ituri), 1 December; Nord-Ubangi received a GeneXpert instrument from INRB | Up, small (capacity, not coverage) |

**Signals pointing DOWN (worse ascertainment).**

| Signal | Arithmetic / value at or near the anchor | Direction, magnitude |
|---|---|---|
| **The case-origin measure deteriorated again and is now the most adverse ever recorded here** | **Africa CDC, 3 December briefing: only 11% of newly detected cases came from people already on contact lists** ⇒ **89% found outside the system**, against "<15%" (5 Nov data) and ">80% outside" earlier; WHO's 25 November risk assessment says ">80% of newly reported infections were not on contact lists"; Africa CDC's own benchmark is ≥95% from known contacts | **Down, strong** |
| **The contact-listing base collapsed inside the anchor window** | Contacts under follow-up fell **39,496 (1 Dec) → 28,319 (5 Dec), −28% in four days**, concentrated in **Ituri (17,568 → 6,756, −62%)** while Ituri's published follow-up rate rose 84.4% → 93.3%, i.e. the rate improved on a shrinking base. Listing depth: mean under follow-up 213,797/6 = **35,632.8**, against cumulative cases at mid-window (2–3 Dec ≈ 12,584) ⇒ **2.832 per case** (12,584 × 2.832 = 35,637.9), against 3.128 last week (**−9.5%**), and against WHO's own note of 13 per case | **Down, strong** |
| **Contacts lost outright** | Africa CDC: **more than 1,000 contacts lost to follow-up in November alone**, and three confirmed cases unlocated | Down, moderate |
| **Early-December security escalation closing detection infrastructure** | Africa CDC: **15 security incidents across five provinces in November, three Ebola checkpoints closed, two Ituri laboratories stopped operating**; **24 Africa CDC responders evacuated from Lita, Nizi, Nyakunde and Mongwalu**, all top-20 affected zones; WHO **evacuated or repositioned 31 staff from seven Ituri health zones**, plus Wamba and Uvira; **~114,000 newly displaced** (74,000 North Kivu, 40,000 Ituri); WHO DG says this complicates contact tracing, care, decontamination and safe burials | **Down, strong** |
| **Transfer of validated suspects falling monotonically within the window** | 287/557 = 51.5% (30 Nov), 280/531 = **52.7%** (1 Dec), 266/540 = **49.3%**, 228/449 = **50.8%**, 264/567 = **46.6%**, 196/433 = **45.3%** (5 Dec). The window average is up, the trajectory is down and ends at the lowest value of the window | Down, moderate |
| **Patients leaving isolation untested, worse than last week** | **Bas-Uélé: 17 exits without authorisation after clinical improvement at Bondo (30 Nov); 18 of the day's 23 exits unauthorised at Bondo and Dakwa on 3 December, against only five discharged as non-cases after laboratory analysis**; 43–47 suspected patients held in ordinary health structures throughout | **Down, moderate** |
| **Peripheral sampling failure** | **Tshopo, 4 December: only 2 of 19 validated suspected cases sampled (11%), no post-mortem swab taken for any notified death alert, and none of 12 safe-burial alerts acted on**; **only 3 of Haut-Uélé's 13 laboratories functional (23%) on 3 December** | Down, moderate |
| **Cascade denominators still partial** | **30 November: six of eight provinces in the alert table — South Kivu absent, Sud-Ubangi's row carrying no alert at all**; Sud-Ubangi's and Bas-Uélé's contact indicators "not available" throughout; point-of-entry reporting completeness **56% South Kivu, 60% Sud-Ubangi, 82% Bas-Uélé and Haut-Uélé (1 Dec); 71% (12 of 17) Haut-Uélé (5 Dec)** | Down, small-moderate |
| **Care-seeking and access barriers restated with new field detail** | **Kisangani (8 Dec): early signs mistaken for malaria or typhoid, self-medication, unlicensed facilities chosen because consultations cost less, exposure often not disclosed, some refusing isolation**; **Mandima: only 8 of 34 living suspected cases transferred (15 Nov)**; Avakubi (Nia-Nia) and Iga-Barriere points of control non-functional on every day of the window; standing IRC survey — **85% say mistrust would keep them from seeking care** | **Down, moderate** |
| **WHO itself names late presentation as an unsolved priority** | WHO's two stated operational priorities (2 Dec) are preventing transmission inside health facilities and **shortening the delay between symptom onset and diagnosis and supportive care**; Ituri recorded **3 of 78 admissions (2 Dec) and 4 of 74 (5 Dec) arriving in an advanced phase** | Down, small (bears on delay as much as detection) |
| **Deaths accelerated relative to cases** | Cases/day 67.11 → **65.33 (−2.7%)** while deaths/day 34.11 → **41.67 (+22.2%)**; deaths added per case added **50.83% → 63.78%** | Down, small — fewer non-fatal cases entering the count per death |
| **Independent weekly verification lapsed further** | No WHO external situation report after **number 27 (data as of 15 November)**; the gap to the anchor widened **14 days → 20 days** | Down, small (model risk, not ascertainment) |
| **Analysis-base defects persist** | Suspected-case counter frozen at **270 since 4 August**, suspected-death counter at **91 since 11 July**; 7–8 October cells blank; suspected streams excluded pending standardisation | Down (documentation / comparability) |

**Signals the permitted evidence does not let me assess.** No serosurvey of the affected population
exists anywhere in the repo for this outbreak, so "true cases" means *true symptomatic infections
meeting the case definition*, not true infections. No capture–recapture or line-list-completeness study
for the 2026 outbreak exists in the repo. The Reuters excess-mortality work is a **death** measurement
and was not extended this week; it gives no case-ascertainment figure. No in-repo source quantifies
the caseload denied detection by the three closed checkpoints, the two stopped Ituri laboratories, the
responder evacuations from Lita/Nizi/Nyakunde/Mongwalu, or the ~114,000 newly displaced. The frozen
suspected-case counters mean the "suspected never tested" channel cannot be sized from the series at
all. The WHO deck gives no death-ascertainment figure, so it constrains only the case side.

**Chosen distribution — DRC cases `reporting_rate`:** median **0.388**, 50% CI **[0.327, 0.447]**,
90% CI **[0.255, 0.548]** → factor median **2.58×**, 90% **1.82×–3.92×**.

*Construction, by hand.*

* **Base — three-way weighted blend.**
  0.26 × 0.46 + 0.19 × 0.4755 + 0.55 × 0.333
  = 0.119600 + 0.090345 + 0.183150 = **0.393095**.
  (0.26 × 0.46 = 0.1196; 0.19 × 0.4755 = 0.0903450; 0.55 × 0.333 = 0.18315; 0.1196 + 0.090345 =
  0.209945; + 0.18315 = 0.393095.)
  Last week's base was 0.28 × 0.46 + 0.17 × 0.4914 + 0.55 × 0.333 = **0.395488**. The net movement is
  **−0.0024**, almost all of it the model moving down (0.4914 → 0.4755) rather than the reweighting.
  *Sensitivity:* using the unchanged **stable** epiforecasts build (0.4914) instead would give
  0.1196 + 0.093366 + 0.18315 = **0.396116**, i.e. **+0.003** on the base and on the median.
* **Detection-side term, cumulative.** Running total was **−0.002** (−0.009, +0.008, +0.005, 0.000,
  −0.006 in the preceding rounds). This week the favourable side is the reversal of last week's worst
  item (testing volume +1.1%/day with positivity down to 12.29% and samples per case up 3.9%), a 31.7%
  broader alert net at 100% verification, 17.1% more suspects validated and investigated, follow-up of
  listed contacts up 2.6 points, the share of expected contacts ever identified up 23% → 27%, a
  complete and externally reproduced record, and 17 of 69 zones past 42 days. The adverse side is the
  case-origin measure falling to **11% from known contact lists**, the **28% four-day collapse of the
  contact base (−62% in Ituri)** with listing depth down 9.5%, **>1,000 contacts lost in November**, a
  **security escalation that closed three checkpoints and two Ituri laboratories and evacuated
  responders from four of the twenty most affected zones**, a transfer rate falling to 45.3% by the
  anchor day, 18 of 23 Bas-Uélé isolation exits unauthorised and untested, Tshopo sampling 11% of its
  validated suspects, and a province missing from the alert table on 30 November.
  **I score this week at −0.003** and carry the cumulative term to **−0.005**. The judgement is
  symmetric to last week's: the favourable items are overwhelmingly about *processing the people who
  already present* (more samples, more alerts, more validations), while the two strongest adverse items
  bear directly on *finding the people who do not present* (case origin, contact base). That asymmetry
  is why a week with a clear testing recovery still nets slightly negative, but only slightly.
* **Result.** 0.393095 − 0.005 = **0.388095 ⇒ 0.388** (factor 1/0.388 = 2.5773 ⇒ **2.58×**).

The median therefore moves **down by 0.005**, of which **−0.0024** is the base (chiefly epiforecasts
moving down) and **−0.0030** is this week's field indicators. A reader who rejected the WHO deck
entirely and put its weight on the stale consensus would sit at
0.81 × 0.333 + 0.19 × 0.4755 − 0.005 = 0.269730 + 0.090345 − 0.005 = **0.3551** (2.82×); one who adopted
the deck at face value would sit at 0.46 − 0.005 = **0.455** (2.20×). Those two readings sit at about
the **lo25** and **hi58** of the distribution below, which is the intended correspondence.

*Intervals.* The 50% interval **[0.327, 0.447]** runs from just below the 3× consensus point (0.333,
which lands at about the 27th percentile) to just above the deck's point (0.46, at about the 74th).
The **90% interval is [0.255, 0.548]**, absolute width **0.293** against 0.297 last week and relative
width **0.293/0.388 = 0.755** against 0.756 — **essentially flat, deliberately**. This round's evidence
moved in both directions at once: a near-anchor model data cut and a second consecutive exactly
reconciling week with an external arithmetic check argue for narrowing, while a fourth week without a
refreshed institutional estimate, a 20-day independent-verification gap, and a security escalation that
closed checkpoints and laboratories argue for widening. I let them offset. The lower tail reaches
**0.255 (3.92×)**, which keeps the WHO 3× reading comfortably inside and the 4× reading (0.250) just
outside the 5th percentile — deliberate, because a fresher WHO product contradicts it. The upper tail
reaches **0.548 (1.82×)**, accommodating the epiforecasts 30% upper (0.5157) and the deck's upper
(0.48) comfortably; it stops short of the model's own 90% upper (0.681) because that figure is for
infections and no field measure supports it.

*Distribution shape, so the ladder is reproducible.* A two-sided lognormal about the median 0.388 with
left scale σ_L = ln(0.388/0.255)/1.6449 = 0.419742/1.6449 = **0.25518** and right scale
σ_R = ln(0.548/0.388)/1.6449 = 0.345270/1.6449 = **0.20990**, evaluated at the standard normal
quantiles z = 0.1257, 0.2533, 0.3853, 0.5244, 0.6745, 0.8416, 1.0364, 1.2816, 1.6449. Worked examples:
lo50 = 0.388 × exp(−0.6745 × 0.25518) = 0.388 × exp(−0.172120) = 0.388 × 0.841878 = **0.327**;
hi50 = 0.388 × exp(0.6745 × 0.20990) = 0.388 × exp(0.141578) = 0.388 × 1.152090 = **0.447**;
hi80 = 0.388 × exp(1.2816 × 0.20990) = 0.388 × exp(0.269008) = 0.388 × 1.308665 = **0.508**;
lo90 = 0.388 × exp(−1.6449 × 0.25518) = 0.388 × exp(−0.419745) = 0.388 × 0.657215 = **0.255** ✓;
hi90 = 0.388 × exp(1.6449 × 0.20990) = 0.388 × exp(0.345269) = 0.388 × 1.412363 = **0.548** ✓.

**Implied true cumulative cases (context only):** 12,758 / 0.388 = **≈32,880**
(0.388 × 32,881 = 12,757.8); 50%: 28,540–39,020 (0.447 × 28,541 = 12,757.8;
0.327 × 39,015 = 12,757.9); 90%: 23,280–50,030 (0.548 × 23,281 = 12,758.0;
0.255 × 50,031 = 12,757.9). For context, the epiforecasts dev build's own 30% CrI for infections is
24,565–29,106 and its 90% is 18,602–38,353, so my median sits above its 30% upper — the direct
consequence of giving the majority weight to the stale institutional 3× consensus, and it is the single
largest open question in this estimate.

---

## 5. DRC — deaths

| Signal | Arithmetic / value | Direction, magnitude |
|---|---|---|
| **NEW STRUCTURAL DATUM: North Kivu's three-way death-location split** | INSP's safe-burial data for **5 December**: of the deaths managed that day **35 (39.8%) occurred in the community, 41 (46.6%) in ordinary health establishments and only 11 (12.5%) in treatment or transit centres**, INSP concluding that "most deaths still occur outside the dedicated treatment network" | **Mixed, strong.** Adverse for the funnel's inside leg: it assumes ~18–20% of deaths occur where capture is near-complete, and the one direct measurement says **12.5%**. Favourable for the outside leg: nearly half of the "outside" deaths are in *institutions*, where alerting is far easier than for a home death |
| **Community-death share flat, and corroborated** | INSP daily community/total confirmed deaths, 30 Nov – 5 Dec: 26/40, 25/40, 27/47, 30/49, 20/31, 30/43 ⇒ **158 / 250 = 63.20%** (250 × 0.632 = 158.0), against **64.50%** last week. Fifteen-day INSP: (198+158)/(307+250) = **356 / 557 = 63.91%** (557 × 0.6391 = 356.0). External: WHO two-thirds, Africa CDC (5 Nov data) >60%, Africa CDC ">65%", MSF "nearly two-thirds" | **Neutral on level, stabilising** — one-week, fifteen-day and external readings agree within ~3 points. Mechanically a *lower* observed community share raises the funnel's r_D |
| **Post-mortem swab coverage of alerted deaths at its measured best** | Days with a plausible (non-residual) swab total. **Ituri 30 Nov, 2, 4, 5 Dec:** alerts 85+92+63+70 = **310**, swabs 65+71+47+48 = **231** ⇒ **74.52%** (310 × 0.7452 = 231.0), against 62.87% last week. **Nord-Kivu 30 Nov, 1, 2, 4 Dec:** alerts 77+68+80+88 = **313**, swabs 69+58+75+76 = **278** ⇒ **88.82%** (313 × 0.8882 = 278.0), against 85.20%. **Combined: 509 of 623 = 81.70%** (623 × 0.817 = 509.0), against last week's comparable **74.33%** ⇒ ratio **×1.099** | **Up, strong** |
| **…and the swab measurement itself is cleaner** | Only **two of twelve** province-days carry no swab figure (North Kivu 3 and 5 Dec) and only two Ituri days look residual (14 swabs against 43 burials on 1 Dec; 11 against 47 on 3 Dec), against six residual and seven absent province-days last week. The mechanical all-days-with-a-figure convention gives Ituri 256/452 = **56.64%**, Nord-Kivu **88.82%**, combined **534/765 = 69.80%** (765 × 0.698 = 534.0) against last week's 44.19% — i.e. **this week the "adverse" convention is not adverse**, so I replace it (see below) | Up, moderate (measurement quality) |
| **BUT death alerting is not keeping pace with mortality** | National death alerts 160+159+170+179+170+154 = **992** (160+159 = 319; +170 = 489; +179 = 668; +170 = 838; +154 = 992), i.e. **165.3/day** against 153.6 (**+7.6%**) — while confirmed deaths rose **+22.2%/day**. Death alerts per confirmed death **992 / 250 = 3.968** against **1,382 / 307 = 4.502** ⇒ **×0.881**. Death-alert share of all alerts **992 / 31,161 = 3.18%** against 3.90% | **Down, moderate.** A proxy, not a measurement — the denominator is the quantity being corrected — but it is the only read available on the *alerting* leg, and it points down |
| **Burial realisation at its best** | Ituri burials/alerts over all six days: (60+43+74+47+54+45)/(85+60+92+82+63+70) = **323 / 452 = 71.46%** (452 × 0.7146 = 323.0), against 70.77%. Nord-Kivu: (74+66+78+74+67+80)/(77+68+80+80+88+88) = **439 / 481 = 91.27%** (481 × 0.9127 = 439.0), against 88.02%. **Combined 762 / 933 = 81.67%** (933 × 0.8167 = 762.0), against **78.33%** | **Up, moderate** — and unlike the swab counts this measure is not a residual |
| **Named, countable failures of the burial/swab chain continue daily** | Ituri swab failures **11 (30 Nov), 11 (2 Dec), 19 = 23% (3 Dec), 13 = 19% (5 Dec)**; Nord-Kivu **one body neither swabbed nor secured after community resistance (1 Dec)**, **two bodies at Kyondo and Mabalako neither secured nor swabbed (4 Dec)**, two swab failures (5 Dec); **Tshopo took no post-mortem swab at all against its notified death alerts on 4 December and acted on none of 12 safe-burial alerts**; Haut-Uélé managed two burials with two swabs on 5 December; young people at Munoli-Kasinga forced open a coffin and removed the body bag | **Down, strong** — permanent-loss channels, individually small but recurring every single day |
| **Post-mortem samples far more often positive than samples from the living** | INSP by stream: **30 Nov Nord-Kivu 10% on 139 new samples, 23% on 57 re-samples, 33% on 49 samples taken from deaths**; **5 Dec Nord-Kivu 13% new, 20% re-samples, 28% from deaths**; Ituri 26.9% on 108 new samples on 5 December | **Down, moderate** — the death stream is strongly enriched for BDBV, so each unswabbed community death is a high-probability missed confirmed death |
| **Security escalation explicitly named as preventing safe burials** | WHO DG (6 Dec): clashes forced 74,000 to flee in North Kivu and 40,000 in Ituri, complicating "contact tracing, patient care, decontamination and **safe and dignified burials**"; 31 WHO staff evacuated from seven Ituri health zones; three Ebola checkpoints closed | **Down, moderate** |
| **Independent external measurement of death under-ascertainment, unchanged** | **Reuters satellite grave-count (23 Nov):** Bunia excess deaths **>1,000 in early November against an official Bunia Ebola toll of 707** ⇒ if *all* excess were Ebola, Bunia's death reporting rate would be **707/1,000 = 0.707**, and higher to the extent part of the excess is indirect. **Mongbwalu: largest cemetery alone 25% above the official >350 toll (≈437), plus several hundred further graves across seven other cemeteries** ⇒ a Mongbwalu reporting rate of roughly **0.35–0.47**. Not refreshed this week | **Mixed, strong** — anchors the distribution rather than shifting it |
| **An external national burial-coverage figure, favourable, unchanged** | CongoQuotidien from the 15 November joint partner statement: **about 90% of deaths now receive safe burials**. No denominator, no as-of date, and it is coverage of *known* deaths | Up, small |
| **External benchmark on the latent community share, unchanged** | The IRC release cites **a WHO figure that 86% of Ebola deaths in North Kivu occur in communities**; WHO's own July investigation of 430 confirmed deaths found **397 (92.3%)** occurred in the community or before admission | **Down, moderate** — both sit well above the funnel's observed 63.2%, which is why the funnel's latent s lands at 0.80–0.82 |
| **Standing structural evidence, unchanged** | National *suspected deaths* frozen at **91 since 11 July**; the **Mongbwalu / CECA-20 record review** found **45 community deaths (26 + 19) never notified at all**; the **Bankoko (Bunia)** cluster of 26 deaths explicitly not confirmed; Butembo's night-time clandestine burials and its morgue over 100% while hospital beds sat at ~20%; Reuters' field reporting that many patients were buried without ever being tested and that Mongbwalu's transient miners often had no local relatives to declare their deaths | Down — unchanged |
| **CFR structure (§3)** | r_D / r_C ≈ **1.303** (0.97–1.67); WHO's own IHR EC assessment treats deaths as the **more reliably ascertained** stream; Bloomberg states explicitly that its 280-death week "is a floor rather than a measure of true mortality" | Deaths better ascertained than cases, moderately |

**Bottom-up funnel, recalibrated to the observed 63.20% community share.** Let s = true share of deaths
occurring outside designated treatment/transit centres, c = capture there, capture inside = 0.95. Then
r_D = s·c + 0.95(1−s), and the *observed* share outside, s·c / r_D, must equal **0.6320**.

*Last week's implied parameters, re-derived from last week's chosen point* (r_D = 0.473, observed share
0.6450):
s·c = 0.6450 × 0.473 = **0.305085**; 0.95(1−s) = 0.3550 × 0.473 = **0.167915**
⇒ 1−s = 0.167915 / 0.95 = 0.176753 ⇒ **s = 0.823247**, **c = 0.305085 / 0.823247 = 0.370582**
(check 0.823247 × 0.370582 = 0.305080; 0.305080 + 0.167915 = 0.472995 ≈ 0.473 ✓).

*Capture-change conventions this week, with the reasoning stated.* Last week's three conventions were
adverse (×0.93, from a mechanically contaminated all-days ratio), flat and measured. **This week the
mechanical all-days ratio is 69.80/44.19 = ×1.58, i.e. not adverse at all**, because the swab reporting
itself improved. Chaining a ratio across two incompatible conventions would be meaningless, so I
replace the adverse branch with one built from the two legs of community capture, c = P(alerted) ×
P(swabbed | alerted):

* **×1.099** — measured clean-day swab coverage: **81.70%** this week against **74.33%** on last week's
  comparable convention (81.70 / 74.33 = 1.09915). This measures only the *second* leg.
* **×0.968** — both legs: swab coverage ×1.099 times the alerting proxy ×0.881 (death alerts per
  confirmed death 3.968 / 4.502 = 0.88146), giving 1.099 × 0.881 = **0.968219**. This is the
  conservative branch and is the one I would defend as closest to the truth.
* **×1.00** — flat, the midpoint convention, carried for continuity with every previous round.

Branches. From s·c / [0.95(1−s)] = 0.6320 / 0.3680 = **1.717391** (0.3680 × 1.717391 = 0.632000 ✓)
⇒ s·c = 0.95 × 1.717391 (1−s) = **1.631521 (1−s)**:

* **(b) c × 0.968 = 0.358723:** s = 1.631521 / (0.358723 + 1.631521) = 1.631521 / 1.990244 =
  **0.819759**; r_D = 0.358723 × 0.819759 + 0.95 × 0.180241 = 0.294066 + 0.171229 = **0.4653**
  (check 0.294066 / 0.465295 = 0.6320 ✓).
* **(d) c × 1.00 = 0.370582:** s = 1.631521 / 2.002103 = **0.814904**;
  r_D = 0.370582 × 0.814904 + 0.95 × 0.185096 = 0.301989 + 0.175841 = **0.4778**
  (check 0.301989 / 0.477830 = 0.6320 ✓).
* **(c) c × 1.099 = 0.407270:** s = 1.631521 / 2.038791 = **0.800239**;
  r_D = 0.407270 × 0.800239 + 0.95 × 0.199761 = 0.325913 + 0.189773 = **0.5157**
  (check 0.325913 / 0.515686 = 0.6320 ✓).

**Combining the branches by convention, equal weight:**

| Convention | Branch | r_D |
|---|---|---|
| Both legs (swab ×1.099 × alerting ×0.881) | (b) | **0.4653** |
| Flat capture (×1.00) | (d) | **0.4778** |
| Measured swab coverage only (×1.099) | (c) | **0.5157** |

→ (0.4653 + 0.4778 + 0.5157)/3 = 1.4588/3 = **0.4863**.
All branches imply **s ≈ 0.80–0.82** and **c ≈ 0.36–0.41** — community-leg capture of about
two-fifths, consistent with combined all-alert swab coverage of 82% times a materially incomplete
*alerting* of community deaths, and with the WHO-cited **86%** latent North Kivu community share and
WHO's July finding that **92.3%** of investigated confirmed deaths occurred in the community or before
admission.

**Honest note on the funnel's construction, with this round's decomposition.** The funnel is
*recursively calibrated*: s and c are re-derived each week from the previous week's chosen r_D, so part
of its movement is inheritance rather than information. The funnel rose **0.4588 → 0.4863** (+0.0275).
Decomposing by hand:
* **Inheritance ≈ +0.0096.** Running the flat branch at this week's share but with *last* week's
  inherited c (0.361437) gives s = 1.631521/(0.361437+1.631521) = 1.631521/1.992958 = 0.818596,
  r_D = 0.295872 + 0.172334 = **0.4682**, against 0.4778 with the new inherited c. The difference is
  pure inheritance from last week's chosen point sitting above last week's funnel.
* **Observed-share effect ≈ +0.0048.** Running the flat branch with this week's c but *last* week's
  share 0.6450 gives s = 1.726056/2.096638 = 0.823245, r_D = 0.305083 + 0.167917 = **0.4730**, against
  0.4778. A lower observed community share mechanically raises r_D.
* **Capture measurement ≈ +0.0085**, the mean of the three branches' deviation from the flat value.
Only the last item is new information about capture. I therefore keep the funnel at **half** the
weight and apply the community-leg adjustment below partly as a damping of the inherited component.

**Chosen distribution — DRC deaths `reporting_rate`:** median **0.478**, 50% CI **[0.409, 0.559]**,
90% CI **[0.326, 0.700]** → factor median **2.09×**, 90% **1.43×–3.07×**.

*Construction, by hand.* Two constructions, equally weighted, as in previous rounds:

* **CFR link:** r_D = (φ_r / φ_t) × r_C = 1.303 × 0.388 = **0.5056** (1.303 × 0.388 = 0.505564).
* **Funnel, convention-weighted:** **0.4863**.
* **Equal blend:** (0.5056 + 0.4863)/2 = 0.9919/2 = **0.49595**.
* **Community-leg adjustment, −0.018** (from −0.012 last week). The funnel's inside-capture structure
  is now **directly contradicted by measurement**: it implies 18–20% of deaths occur inside the
  near-complete-capture network, while INSP's own North Kivu split for 5 December puts only **12.5%**
  of managed deaths in treatment or transit centres. A thinner near-complete leg means a lower r_D for
  any given observed share. Alongside it: **death alerting is not keeping pace with mortality**
  (alerts per confirmed death 4.50 → 3.97) while confirmed deaths rose 22%; **post-mortem positivity
  enrichment persists** (28–33% on death samples against 10–14% on new living samples), so unswabbed
  community deaths are disproportionately real BDBV deaths; **Tshopo swabbed none of its notified
  death alerts on 4 December**; Haut-Uélé runs 3 of 13 laboratories; and WHO names the security
  escalation as preventing safe and dignified burials. Against that: swab coverage of alerted deaths
  reached its measured best (81.70% combined, 88.82% in North Kivu), burial realisation its best
  (81.67%), the swab *measurement* is much cleaner, the North Kivu split also shows **46.6% of managed
  deaths in ordinary health establishments** — institutional settings where alerting is far easier than
  a home death, which partly offsets the thin treatment-centre leg — and the Reuters Bunia bound
  (≳0.71) and the external ~90% safe-burial claim stand. On balance the new adverse structural datum
  outweighs the favourable coverage gains, and the adjustment also damps the funnel's ≈+0.0096
  inheritance. **I set it at −0.018.**
* **Result.** 0.49595 − 0.018 = **0.47795 ⇒ 0.478** (factor 1/0.478 = 2.0921 ⇒ **2.09×**).

The chosen median implies r_D / r_C = 0.478 / 0.388 = **1.2320** (0.388 × 1.2320 = 0.478016), i.e. an
implied φ_t of 0.525 / 1.2320 = **0.4261** (0.4261 × 1.2320 = 0.524955 ≈ 0.525 ✓). That sits **above**
the pooled meta-analytic CI upper (0.402) by 2.4 points and above the best-ascertained-zone eventual
reference (0.4006) by 2.6 points, but comfortably inside the DRC-2012 band (0.34–0.58) and inside the
epiforecasts posterior CFR 90% interval (0.41–0.62), just below its 30% interval (0.49–0.54).
**This remains the round's chief coherence strain, and it eased again** — 0.4489 two weeks ago, 0.4320
last week, **0.4261** now. Direction of the residual strain: if the pooled meta-analytic CFR is the
better guide to φ_t, the chosen pair still slightly under-states deaths' relative ascertainment and the
death median would belong nearer **0.505** (the CFR-link value), which is between hi10 and hi20 below.

*Sanity check against the one external death measurement.* Reuters implies Bunia ≳0.71 and Mongbwalu
≈0.35–0.47. Bunia carries 827 of the 6,332 confirmed deaths (13.06%) and is the best-covered zone;
Mongbwalu (381 deaths) and peripheral zones carry much of the rest. A crude two-group mix — 40% of true
deaths in Bunia-like settings at 0.70 and 60% in periphery-like settings at 0.42 — gives
0.40 × 0.70 + 0.60 × 0.42 = 0.280 + 0.252 = **0.532**, above my median; a 30/70 mix gives
0.30 × 0.70 + 0.70 × 0.40 = 0.210 + 0.280 = **0.490**, close to it. My 0.478 sits just below both,
which is the conservative side and is consistent with Reuters' own statement that its Bunia estimate is
*conservative* (smaller burial sites excluded) — a larger Bunia excess would lower the Bunia reporting
rate.

*Intervals.* 90% width **0.374** in absolute terms (0.700 − 0.326), relative width
0.374 / 0.478 = **0.782**, against **0.803** last week — slightly narrower, and still deliberately wider
than the case metric's 0.755. Four traceable reasons for the small narrowing: (i) **the two
constructions now differ by 0.0193** (0.5056 vs 0.4863) against 0.0521 last week, a further halving;
(ii) **the swab measurement is much cleaner** — ten of twelve province-days carry a usable swab figure
against five of eighteen last week; (iii) **the community-death share is stable** across one-week
(63.20%), fifteen-day (63.91%) and four external readings; (iv) **Bloomberg independently reproduces
the weekly death count from the same sitreps to the unit**, which at least closes off arithmetic error
in the numerator. What keeps it from being narrower: no *institutional* estimate of death ascertainment
exists (the WHO deck covers cases only); the Reuters work is one wire's satellite analysis with
explicit caveats about indirect deaths and excluded burial sites, and the health ministry did not
comment; the inside-capture assumption is now contradicted by INSP's own 12.5% figure; the alerting leg
can only be proxied; and the funnel is partly recursive. The 50% interval **[0.409, 0.559]** contains
every funnel branch (0.4653–0.5157) and the CFR link (0.5056). The lower tail reaches **0.326**,
accommodating a world in which Mongbwalu-like under-ascertainment, the CECA-20 never-notified deaths,
the Butembo clandestine burials, the Bankoko cluster and the WHO-cited 86%/92.3% latent community
shares are typical of the periphery; the upper tail reaches **0.700**, accommodating the Reuters Bunia
bound and the external "90% of deaths receive safe burials" claim applying more widely than the
periphery evidence supports.

*Distribution shape, so the ladder is reproducible.* A two-sided lognormal about the median 0.478 with
σ_L = ln(0.478/0.326)/1.6449 = 0.382713/1.6449 = **0.23267** and
σ_R = ln(0.700/0.478)/1.6449 = 0.381470/1.6449 = **0.23191**, at the same z-grid. Worked examples:
lo50 = 0.478 × exp(−0.6745 × 0.23267) = 0.478 × exp(−0.156936) = 0.478 × 0.854758 = **0.409**;
hi50 = 0.478 × exp(0.6745 × 0.23191) = 0.478 × exp(0.156423) = 0.478 × 1.169321 = **0.559**;
hi90 = 0.478 × exp(1.6449 × 0.23191) = 0.478 × exp(0.381470) = 0.478 × 1.464435 = **0.700** ✓;
lo90 = 0.478 × exp(−1.6449 × 0.23267) = 0.478 × exp(−0.382740) = 0.478 × 0.681989 = **0.326** ✓.

**Implied true cumulative deaths (context only):** 6,332 / 0.478 = **≈13,250**
(0.478 × 13,247 = 6,332.1); 50%: 11,330–15,480 (0.559 × 11,327 = 6,331.8;
0.409 × 15,481 = 6,331.7); 90%: 9,050–19,420 (0.700 × 9,046 = 6,332.2;
0.326 × 19,423 = 6,331.9).

---

## 6. Why the two metrics differ

**Deaths remain better ascertained than cases (r_D 0.478 > r_C 0.388, ratio 1.232), and the gap widened
again from 1.204.**

* **Mechanism.** Deaths are discrete, visible events that trigger a dedicated pillar: across the two
  epicentre provinces **81.70%** of alerted deaths were swabbed on the days with a usable total
  (88.82% in Nord-Kivu), **81.67%** of alerted deaths received a safe and dignified burial, and the
  death-alert stream is where **63.20%** of confirmed deaths are found. Mild and moderate survivors, by
  contrast, never present: at the anchor only **3,596 recoveries** against **6,332 deaths** among
  12,758 reported cases, with **2,830 cases (22.18%)** carrying no recorded outcome.
* **Quantified by the elevated apparent CFR.** Crude **49.63%** / censoring-adjusted **52.5%** against
  **36.90%** in Bunia, **38.31%** in Rwampara, **38.40%** in Nizi and **38.37%** in Mangala
  (un-censored: 39.04%, 40.52%, 40.61%, 40.58%), and against the labelled **32.8% (25.8–40.2)** pooled,
  **31.4% / 25.1%** under-ascertainment-adjusted and **25–36% / 34–58%** historical benchmarks ⇒
  r_D/r_C ≈ **1.303** before the funnel pulls the chosen value to **1.232**.
* **Independently endorsed in direction, and in level for one zone.** The WHO Secretariat's IHR EC
  assessment uses mortality rather than cases as its growth indicator precisely because of "higher
  relative ascertainment of fatal outcomes"; Bloomberg's wire says explicitly that the confirmed-death
  series "is a floor rather than a measure of true mortality". And the Reuters grave-count implies
  Bunia's *death* reporting rate is at least ~0.71 while the WHO deck puts Greater Bunia's *case*
  detection at 0.55 (0.52–0.57) — a zone-level ratio of about **0.71/0.55 = 1.29**, close to my
  national φ_r/φ_t of 1.303 and above my chosen 1.232.
* **Why the gap widened, 1.204 → 1.232.** Both sides moved: the case side fell 0.393 → 0.388 on a case
  origin of 11% from contact lists and a 28% four-day collapse of the contact base, while the death
  side rose 0.473 → 0.478 on measured swab coverage at 81.70% and burial realisation at 81.67%, net of
  a larger community-leg adjustment (−0.012 → −0.018) imposed by the new 12.5%-inside measurement.
  Neither movement is large; the widening is the sum of two small, independently justified moves.
* **Bounded on both sides.** The ratio is held far below the zone-derived crude-to-crude value (1.345)
  and the frontline-worker value (3.13), because those subgroups get earlier and better care, and it is
  bounded below by the epiforecasts posterior CFR, which — by bracketing the observed CFR — would imply
  a ratio of about **0.97–1.07**. The documented late-presentation pathway (WHO naming onset-to-care
  delay as one of its two priorities; Mambasa's civil society reporting that residents hide the sick;
  Kisangani's malaria misattribution and self-medication; Ituri's 3 of 78 and 4 of 74 admissions
  arriving in an advanced phase) is a further reason not to push the ratio higher: part of the excess
  CFR is real mortality caused by patients arriving at an irreversible stage, not missed mild cases.

**Joint coherence check.** Implied true crude CFR at the anchor = 13,247 / 32,881 = **40.29%**
(32,881 × 0.40288 = 13,247.1); un-censoring with the same factor used for the reported series
(0.49631 / 0.525 = 0.94536) gives an eventual true CFR of 0.40288 / 0.94536 = **42.62%**.
At the 50% bounds: (r_C 0.327, r_D 0.409) → 15,481 / 39,015 = 39.68% crude ≈ **41.97%** eventual;
(0.447, 0.559) → 11,327 / 28,541 = 39.69% ≈ **41.98%**. At the joint extremes: (0.255, 0.326) →
19,423 / 50,031 = 38.82% ≈ **41.06%**; (0.548, 0.700) → 9,046 / 23,281 = 38.86% ≈ **41.10%**.
Every combination sits in a **41.1–42.6%** eventual band — inside the labelled 34–58% DRC-2012 band,
inside the 18.2–65.7% span of in-repo zone observations, below the epiforecasts posterior CFR 30%-CrI
lower (0.49) and inside its 90% interval, but **above** the pooled meta-analytic CI upper (40.2%) by
0.9–2.4 points. Last week the same check gave 41.2–43.2%, so the strain **narrowed by about 0.6
points** and is now almost entirely confined to the upper half of the joint distribution.

---

## 7. Implied corrected totals (context only — the CSV reports rates and factors)

| Metric | Anchor (5 Dec) | Median true | 50% range | 90% range |
|---|---|---|---|---|
| Confirmed cases | 12,758 | ≈32,880 | 28,540 – 39,020 | 23,280 – 50,030 |
| Confirmed deaths | 6,332 | ≈13,250 | 11,330 – 15,480 | 9,050 – 19,420 |

Arithmetic: 0.388 × 32,881 = 12,757.8; 0.447 × 28,541 = 12,757.8; 0.327 × 39,015 = 12,757.9;
0.548 × 23,281 = 12,758.0; 0.255 × 50,031 = 12,757.9. 0.478 × 13,247 = 6,332.1;
0.559 × 11,327 = 6,331.8; 0.409 × 15,481 = 6,331.7; 0.700 × 9,046 = 6,332.2;
0.326 × 19,423 = 6,331.9.

These are **not** forecasts of future reported counts and belong to no other task's output.

---

## 8. Comparison with the prior forecast, and what changed

The prior in-repo estimate (`forecasts/underreporting/2026-12-01.csv`, anchor 2026-11-29) gave case
`reporting_rate` median **0.393** (90% 0.258–0.555) and death median **0.473** (90% 0.320–0.700).
Underreporting is not directly observable, so there is no outturn to score against; what can be done is
to state what the week's evidence did to each component.

* **The prior's single largest adverse item reversed.** Last week recorded testing volume down 12.7%
  with positivity rising to 12.77% and samples per case down 16.3%, and scored −0.006 largely on that.
  This week samples/day rose 1.1%, positivity fell to 12.29% and samples per case rose 3.9%. Had that
  been the only change, the case median would have risen.
* **The prior's second adverse item got worse, not better.** The case-origin measure went from "<15%
  from known contact lists" to **11%**, and a new mechanism appeared with it — the contact base itself
  fell 28% in four days (Ituri −62%) and >1,000 contacts were lost in November. That is why the case
  median still fell, by 0.005 rather than by more.
* **A level input moved for the first time in a month.** epiforecasts, stable at an implied 0.490–0.4915
  for three releases, moved to **0.4755** on a 4 December data cut. I passed that through at a slightly
  raised weight (0.17 → 0.19) because its data cut is now one day before the anchor, and shaved the
  deck's weight (0.28 → 0.26) for a fourth week of staleness. Base effect: −0.0024.
* **On deaths, the prior's funnel expected capture to be the main lever, and it was — but a new
  structural measurement cut the other way.** Clean-day swab coverage rose as anticipated (74.33% →
  81.70%) and burial realisation reached 81.67%, but INSP's first three-way death-location split
  (North Kivu, 5 December: **12.5%** of managed deaths inside treatment or transit centres) contradicts
  the funnel's inside leg. **I therefore widened the community-leg adjustment from −0.012 to −0.018**,
  which is the single methodological change of this round, and I **replaced the adverse capture branch**
  (last week's ×0.93, taken from a mechanical all-days ratio that is no longer adverse) with a
  two-leg branch, ×0.968 = swab ×1.099 × alerting ×0.881.
* **I also added an explicit decomposition of the funnel's recursive inheritance** (≈+0.0096 of this
  week's +0.0275 rise), which the prior flagged qualitatively but did not quantify every round. The
  community-leg adjustment is now doing double duty as a damper on that inheritance, and this is stated
  rather than buried.
* **Interval widths.** Case relative 90% width held essentially flat (0.756 → 0.755) because the
  narrowing and widening arguments offset; death relative width narrowed slightly (0.803 → 0.782) on
  converging constructions, a cleaner swab measurement and a stable community share.

---

## 9. Main uncertainties

1. **The case-side level split is unresolved and is the dominant uncertainty.** A WHO briefing deck
   (46%, now 27 days stale) and a provisional independent model (47.6%, one day stale) sit against a
   WHO Secretariat triangulation (25–33%, 115 days stale) and Africa CDC's 30–40%/3× statements, with
   no source reconciling them. My median (0.388) is a weighted compromise that satisfies nobody; the
   90% interval is wide precisely because of this.
2. **The model input's provenance.** The freshest epiforecasts figure is a **development** build
   published on the cutoff date, with a poor exports sub-fit and authors who call the estimates
   provisional. Using the unchanged stable build instead would move the case median to 0.391.
3. **No serosurvey, capture–recapture or line-list-completeness study exists in the repo** for this
   outbreak, so no direct measure of case ascertainment exists at all; "true cases" here means true
   symptomatic case-definition cases, not true infections.
4. **The one independent death measurement covers two places.** Reuters measured Bunia and Mongbwalu by
   satellite and said itself it could not determine whether the undercount extends to the rest of
   eastern Congo. Everything outside those two zones rests on the funnel and the CFR link.
5. **The funnel is recursively calibrated** and its inside-capture assumption (0.95 over ~18–20% of
   deaths) is now contradicted by the only direct measurement (12.5% inside, North Kivu, 5 December).
   The alerting leg can only be proxied by alerts per confirmed death, whose denominator is the quantity
   being corrected.
6. **The security escalation is unquantified for ascertainment.** Three checkpoints closed, two Ituri
   laboratories stopped, 55 responders evacuated from among the most affected zones and ~114,000 newly
   displaced — and no in-repo source states how many cases or deaths that costs. If its effect is
   larger than the modest −0.003 field term I applied, both medians are too high.
7. **The suspected streams are frozen**, so the "suspected case never tested" channel — one of the
   named triangulation signals — cannot be sized from the series at all; it enters only through
   qualitative evidence (Tshopo sampling 11% of validated suspects, Bas-Uélé's unauthorised exits,
   Mandima's 8 of 34).
8. **Independent weekly verification has lapsed for 20 days** (no WHO external situation report after
   number 27), so the series has had no institutional cross-check since 15 November other than
   Bloomberg's arithmetic reproduction of it.

---

## 10. Self-check

* `reporting_rate` ∈ (0,1] on every row: case ladder 0.255 → 0.548, death ladder 0.326 → 0.700 ✓
* `underreporting_rate` ∈ [0,1) on every row: cases 0.452 → 0.745, deaths 0.300 → 0.674 ✓
* `underreporting_factor` ≥ 1 on every row: cases 1.82 → 3.92, deaths 1.43 → 3.07 ✓
* **Transform coherence, median and every bound.** Cases: 1 − 0.388 = 0.612 ✓; 1/0.388 = 2.5773 → 2.58 ✓;
  `underreporting_rate` lo90 = 1 − `reporting_rate` hi90 = 1 − 0.548 = 0.452 ✓;
  `underreporting_factor` hi90 = 1 / `reporting_rate` lo90 = 1/0.255 = 3.9216 → 3.92 ✓;
  `underreporting_factor` lo90 = 1/0.548 = 1.8248 → 1.82 ✓.
  Deaths: 1 − 0.478 = 0.522 ✓; 1/0.478 = 2.0921 → 2.09 ✓; lo90 rate = 1 − 0.700 = 0.300 ✓;
  factor hi90 = 1/0.326 = 3.0675 → 3.07 ✓; factor lo90 = 1/0.700 = 1.4286 → 1.43 ✓.
  Every interior bound was produced by the same two transforms applied to the same `reporting_rate`
  ladder, so the three quantities are one distribution per metric, within rounding (rates to 3 dp,
  factor to 2 dp).
* **Ordering** `lo90 ≤ lo80 ≤ … ≤ median ≤ … ≤ hi90` holds on all six rows (checked term by term) ✓
* **Case/death difference justified** from the elevated apparent CFR, the death pillar's measured swab
  and burial coverage, the post-mortem positivity enrichment, WHO's own IHR EC framing and the
  Reuters/WHO-deck zone-level cross-check (§6) ✓
* **6 rows**, header matches the specification exactly, no `horizon` or `days_from_anchor` columns ✓
* **Every CSV value traceable** to §4 and §5: the two medians, the two 90% intervals, the two σ pairs
  and the z-grid generate the full ladder, with worked examples shown ✓
* **Every current-outbreak figure traces to an in-repo file** read this run, named in §1, with the
  anchor verified directly against `data/processed/DRC_numerical_data_daily.csv` ✓
