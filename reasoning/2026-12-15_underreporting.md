# Present-state underreporting nowcast — 2026 Bundibugyo virus disease outbreak, **DR Congo only**

**forecast_date:** 2026-12-15 (pipeline runtime contract)
**Information cutoff (shared issue time):** 2026-12-15T06:08Z
**Output:** `/home/user/Ebola-Forecast-Claude-all-data/forecasts/underreporting/2026-12-15.csv`
**Prior (in-repo, used as a prior and learned from, not copied):**
`reasoning/2026-12-08_underreporting.md` + `forecasts/underreporting/2026-12-08.csv`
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
carried forward (for example "N of M health facilities were operational", "X of Y alerted bodies were
swabbed", "N samples received, M analysed"), and the protocol-like portions were ignored rather than
summarised.

---

## 1. Sources actually read this run (all in-repo)

| File | Used for |
|---|---|
| `data/processed/DRC_numerical_data_daily.csv` | DRC daily cumulative confirmed cases / deaths / recoveries / suspects. Series now runs to **2026-12-12 (13,210 / 6,598)**; recoveries **3,721**, suspects in isolation **1,082**. **Seven new dated rows, 6–12 December, with no gaps.** The 7–8 October case/death cells remain blank. Suspected-case column still frozen at 2026-08-04 (270), suspected-death column at 2026-07-11 (91), suspects-under-investigation at 2026-08-04 (13,393). |
| `data/processed/DRC_numerical_data_daily_metadata.json` | Provenance (INRB-UMIE/BDBV2026-Data mirror of INSP sitreps). GitHub series `latest_date` **2026-12-12** for cases (13,210), deaths (6,598), recoveries (3,721) and suspects in isolation (1,082); `insp_fallback` recorded for 2026-12-12 (SitRep **N°212**, `post_url` `insp.cd/sitrep-n212-mve-bdbv-12-12-2026/`) supplying **no** values. **Seven new `github_parser_conflict` entries, one per day 6–12 December** — and they turn out to be an informative artefact, not a data problem (§2). |
| `data/spread-summaries/spread_summary.json` | DRC national record (line 1328) with INSP daily narratives **N°206–N°212 (6–12 December)**, each giving the day's new confirmed cases by province and the community / intra-CTE split of confirmed deaths; provincial records Ituri (2651), Nord-Kivu (7890), Haut-Uélé (22617); zone records Bunia (5695), Rwampara (4587), Nizi (11210), Mandima (21201), Mambasa (17700), Beni (14549), Katwa (9666), Butembo (8728), Oicha (13175), Kalunguta (26000), Mabalako (27461), Mutwanga (27945), Bambu (10307), Lolwa (22770), Vuhovi (26686), Isiro (25297), Watsa (29252), Mongbwalu (3519). **WHO's weekly external situation report 27 (data as of 15 November) is still the newest WHO weekly in the repo — no report 28 exists here** (searched 25–39; only 25 and 27 appear). The national daily *samples analysed / positivity* line stops at 5 December (443 samples, 90 positive, 20.3%); the laboratory stream for 6–12 December appears only province by province in `npi_summary.json`. |
| `data/npi-summaries/npi_summary.json` | National alert cascade 6–12 December (line 1198); national contact follow-up 6–12 December (2615); Ituri safe-burial alerts, burials and post-mortem swab counts (3848); North Kivu death alerts, burials and swabs (18366); provincial laboratory/sample stream (5041); case-management load (7705); Tshopo burial/swab line (24870); point-of-entry traveller volumes and completeness (10041); IPC ring opening (11655, 17398); RCCE (13391, 20586); IPC scorecards (19638). |
| `data/context-summaries/context_summary.json` | Contact follow-up with provincial detail, 6–12 December (6256); Haut-Uélé point-of-entry and laboratory-coverage collapse (30083); point-of-entry completeness by province (36443); Tshopo and Bas-Uélé laboratory stream (9620); Tshopo burial/swab chain (46053); Bas-Uélé burial gaps and North Kivu backlog (17753); refusals of isolation, transfer, securing and sampling of bodies (37681, 42052); departures from care without medical advice in Ituri (11612); Bas-Uélé unauthorised exits and the escaped positive patient at Viadana (40239); North Kivu treatment-network load (46909); Haut-Uélé community-relay alerting (49959). |
| `data/pharma-summaries/pharma_summary.json` | Case-management and continuity-of-care context only; vaccine and trial lines read as response-capacity context, with trial-operational detail excluded under the safety boundary. |
| `data/web_research/flexible_summary.json` | **epiforecasts `BVDOutbreakSize` NOT refreshed this week** (line 1124): the newest entry remains the development build retrieved 8 December 2026 with **data as of 4 December** — cumulative infections **24,565–29,106 (30% CrI)**, **18,602–38,353 (90%)**, against **12,668** laboratory-confirmed cases; CFR 0.49–0.54 (30%), 0.41–0.62 (90%); latest R 0.98–1.12. Its data cut is now **8 days** behind the anchor, not one. Diagnostics unchanged (joint fit worst R-hat 1.02, lowest bulk ESS 58; exports fit poor, worst R-hat 1.75, lowest bulk ESS 6; "estimates remain provisional"). **WHO Member State briefing deck of 11 November 2026** (line 12406, `apps.who.int/gb/MSPI`, `date_accessed` 2026-11-24, `confidence: high`) **unchanged for a fifth week**: Imperial College WHO Collaborating Centre with INRB, data as of 8 November — national **10,100 observed cumulative cases, 46% of infections detected (45–48%)**, Rt 1.25; Greater Bunia **55% (52–57%)**; Central Ituri **45% (39–51%)**; Haut-Uélé/Nia-Nia **33% (29–36%)**; Nord-Kivu **45% (43–47%)**. Standing: **WHO Secretariat IHR EC "3 to 4 times larger"** (data cut 12 August, unchanged, mortality treated as the more reliable indicator "given higher relative ascertainment of fatal outcomes"); pooled BDBV CFR **32.8% (25.8–40.2)**; EID 2007 reanalysis adjusted CFR **31.4% / 25.1%**. |
| `data/web_research/other_findings_summary.json` | **Community-death-share record UPDATED (5712, `end_date` 2026-12-10):** AP (9 Dec, via WSB-TV) and Benin Web TV (10 Dec) report the **WHO Director-General telling the UN Security Council that six in ten deaths occurred outside treatment centres**, attributed to difficulty finding and treating patients in time. The AP "about one-third" of 15 November remains the uncorrected outlier. **National-toll record UPDATED (6786, `end_date` 2026-12-12):** the wires converged on 13,037 / 6,495 but attribute it to four different release dates, and the WHO DG told the Security Council on 9 December that DRC had "more than 12,700 cases, over 6,300 deaths and about 3,600 recoveries" — ~300 cases and ~190 deaths below the ministry tally published 24–48 hours later. **Explicitly a dating/institutional-lag artefact, not a contested series.** Contact-tracing three-denominator record **unchanged** (6832, 8 Dec): 27% of expected contacts ever identified, 77.7% of listed contacts seen in North Kivu, **11% of new cases from known lists**, >1,000 contacts lost in November. Reuters satellite cemetery record **unchanged** (6351, 29 Nov). Burden-gap record **unchanged** (363, 26 Oct). **119 verified attacks on health care since May** (2160). Presidential address of 14 December (6964): Ituri and North Kivu >94% of cases, **19 health zones past 42 days**, 272 frontline health workers infected. Beni youth bodies call a 16 December shutdown and demand an audit (6936). |
| `data/web_research/effectiveness_summary.json` | **NEW (9036, `end_date` 2026-12-11, `not_working`, `confidence: high`): seven Ituri health zones cut off from humanitarian aid for about two weeks** — health workers could not monitor **1,000 contacts** there and **testing and safe burials were also prevented** (Reuters 10 Dec; Al Jazeera 11 Dec); **only 2 of Nizi's 20 health facilities remain operational**, with about **80% of the population displaced** (WHO's Smallwood, 8 Dec); WHO has relocated or evacuated **more than 30** responders; MSF reports patients unable to reach treatment centres for days. **NEW (8979, 7–9 Dec, `not_working`): Bunia safe-burial teams and drivers struck over more than two months of unpaid wages, leaving seven bodies unburied**, several at the morgue — the first burial-team stoppage recorded in the Ituri provincial capital. **NEW (9118, `end_date` 2026-12-14): the Beni safe-and-dignified-burial pillar's strike over three months of arrears was lifted only on 14 December**, two days after the anchor. **NEW (9064, 10 Dec, `confidence: low`): Mabalako infections reported doubled and deaths tripled in the month after the November attacks**, three health facilities looted and burned, ~1,000 identified contacts among the displaced. **Geographic-contraction record updated (8744, `end_date` 2026-12-10):** WHO DG tells the Security Council that transmission has stopped in the four provinces without violence and continues in the four with it. **NEW (9145, 14 Dec): Haut-Uélé's provincial health chief asks for 24-hour laboratory staffing** because night-arriving samples wait hours — an acknowledged diagnostic bottleneck, not its resolution. Contact-tracing record (606) **unchanged at 8 December**. |
| `data/web_research/acceptance_summary.json` | **NEW (8927, `end_date` 2026-12-14, `falling_acceptance`): Mandima's chief medical officer puts the zone at 781 confirmed cases, 511 deaths and 270 patients alive since 5 June, with more than 300 of the deaths estimated to have occurred in the community**, away from health structures and treatment centres. **NEW (9014, 11 Dec): Katwa's delegate chief physician says patients are still being hidden rather than taken to facilities**; Butembo's representative says his zone's curve is still rising. **NEW (8956, 14 Dec): more than twenty community deaths in a single Kisangani health area (Kisanga 1, Saint Pierre, Makiso-Kisangani) triggered an emergency meeting**, with two confirmed Ebola deaths in one family. **NEW (8899, 14 Dec, `rising_acceptance`): Butembo citizen movements pledge "positive communication" after an MSF-convened meeting** — while a separate movement calls a 16 December shutdown. Standing: IRC survey **85% say mistrust would keep them from seeking care**; Kisangani care-pathway record (malaria/typhoid misattribution, self-medication, unlicensed facilities, non-disclosure of exposure); Mandima **8 of 34 live suspected cases transferred (15 Nov)**; the cited **WHO figure that 86% of Ebola deaths in North Kivu occur in communities**. |
| `data/processed/README_bdbv2026_mobility_data.md` | Mobility mirror **unchanged** (manifest `checked_at` **2026-07-27T00:18:32Z**, review date 2026-09-17, "snapshot unchanged since `checked_at`"). Structural, not observational — supports the *where* of under-observation but cannot quantify a reporting rate. |

**A note on the level inputs this week.** Neither level anchor was refreshed. The WHO Member State deck
is now **34 days** behind the anchor and has gone a fifth week without an update; the epiforecasts
nowcast is unchanged, so its data cut has slipped from 1 day behind the anchor to **8 days** behind.
The only level-relevant new material is field evidence, all of it on the pessimistic side.

Applied external benchmarks are labelled where they appear (§3, §4, §5) and treated as uncertain. No
remembered or off-repo numbers are used.

---

## 2. Frame and anchor

**`anchor_date` = 2026-12-12** — the latest date on or before the cutoff on which the DRC series
reports cumulative confirmed cases **or** deaths. Verified directly against the CSV tail
(lines 198–205):

```
DRC,2026-12-05,12758,6332,3596,,,1019,
DRC,2026-12-06,12840,6384,3612,,,970,
DRC,2026-12-07,12888,6416,3637,,,1013,
DRC,2026-12-08,12956,6445,3658,,,1073,
DRC,2026-12-09,13037,6495,3671,,,1082,
DRC,2026-12-10,13105,6545,3683,,,1053,
DRC,2026-12-11,13158,6575,3715,,,1083,
DRC,2026-12-12,13210,6598,3721,,,1082,
```

**Anchor values:** **13,210 cumulative confirmed cases** and **6,598 confirmed deaths**
(crude case fatality **49.95%**), from INSP situation report **N°212 for the reporting day of
12 December 2026** (52 new confirmed cases — North Kivu 35, Ituri 14, Haut-Uélé 3 — and 23 confirmed
deaths = 14 community deaths + 9 deaths in treatment centres, with Ituri and North Kivu concentrating
94.2% of the day's cases). The series is three days behind the forecast date; nothing for 13–14 December
is in it.

**Series-quality reconciliation — the narrative and the CSV, day by day.**

| Date | Sitrep | New confirmed cases | Community deaths | Intra-CTE deaths | Deaths of day | CSV cumulative |
|---|---|---|---|---|---|---|
| 6 Dec | N°206 | 82 | 36 | 16 | 52 | 12,840 / 6,384 |
| 7 Dec | N°207 | 48 | 15 | 17 | 32 | 12,888 / 6,416 |
| 8 Dec | N°208 | 68 | 15 | 14 | 29 | 12,956 / 6,445 |
| 9 Dec | N°209 | 81 | 35 | 15 | 50 | 13,037 / 6,495 |
| 10 Dec | N°210 | 68 | 27 | 23 | 50 | 13,105 / 6,545 |
| 11 Dec | N°211 | 53 | 15 | 15 | 30 | 13,158 / 6,575 |
| 12 Dec | N°212 | 52 | 14 | 9 | 23 | **13,210 / 6,598** |

Summation checks, all by hand:
* **Cases — exact, no imputation.** 82 + 48 + 68 + 81 + 68 + 53 + 52 = **452**
  (82+48 = 130; +68 = 198; +81 = 279; +68 = 347; +53 = 400; +52 = 452);
  12,758 + 452 = **13,210**, the CSV anchor to the unit ✓.
* **Deaths — exact, no gap.** 52 + 32 + 29 + 50 + 50 + 30 + 23 = **266**
  (52+32 = 84; +29 = 113; +50 = 163; +50 = 213; +30 = 243; +23 = 266);
  6,332 + 266 = **6,598** ✓. **Third consecutive week reconciling exactly on both streams.**
* **Community / intra-CTE decomposition complete for all seven days.** Community
  36 + 15 + 15 + 35 + 27 + 15 + 14 = **157** (36+15 = 51; +15 = 66; +35 = 101; +27 = 128; +15 = 143;
  +14 = 157). Intra-CTE 16 + 17 + 14 + 15 + 23 + 15 + 9 = **109** (16+17 = 33; +14 = 47; +15 = 62;
  +23 = 85; +15 = 100; +9 = 109). 157 + 109 = **266** ✓. Fifth consecutive week at 100%
  decomposability.
* **A second, independent arithmetic reconciliation — the "parser conflicts" are an artefact, and a
  useful one.** The metadata logs a `github_parser_conflict` on each of 6–12 December in which the
  parser value is far below the GitHub value: cases 82, 48, 68, 81, 68, 53, 52 and deaths 52, 32, 29,
  50, 50, 30, 23. Those are **exactly the daily new-case and new-death counts** listed in the table
  above, i.e. the parser read the sitrep's "new today" cell instead of the cumulative cell. The
  practical consequence is that on all seven days the GitHub cumulative series' **increments** are
  independently confirmed to the unit by a second extraction path. GitHub was retained in every case,
  which is correct.
* **An independent external reconciliation of the level.** The WHO Director-General told the UN
  Security Council on 9 December that DRC had "more than 12,700 confirmed cases, over 6,300 deaths and
  about 3,600 recoveries". The CSV for 5 December reads 12,758 / 6,332 / 3,596 — i.e. the DG was
  quoting a four-day-old cut, which is exactly what the `other_findings` record says. No disagreement
  about the series.

**Where in-repo sources disagree (rule: WHO / national institute over aggregators).**
* **Counts.** INSP reaches the anchor. **WHO external situation report 27 (data as of 15 November)**
  remains the newest WHO weekly in the repo, so **the independent-verification gap has widened from
  20 days to 27 days**. Adverse for model risk; it is not evidence about ascertainment.
* **A republication/dating artefact, not a disagreement.** Four wires carried 13,037 / 6,495 in the
  same week attributed to four different release dates, and three different cut-offs circulated
  simultaneously (12,550 / 6,209 as of 2 Dec; 12,668 / 6,289 as of 4 Dec; the DG's ">12,700 / >6,300"
  of 9 Dec). **Every one of those pairs matches the CSV for its own cut-off date.**
* **One substantive numerical conflict with the series, new this week.** ACP (14 December) reports
  Mandima's chief medical officer giving **781 confirmed cases, 511 deaths and 270 patients alive**
  since 5 June. INSP's N°212 table for the same zone on 12 December reads **791 confirmed cases and
  393 confirmed deaths (49.7%)**. The officer's arithmetic is internally consistent
  (781 − 270 = 511), which shows he is counting **every non-surviving case as a death**, including
  cases whose outcome INSP has not recorded. The gap is **511 − 393 = 118 deaths, 23.1% of his
  figure**. This is logged as a genuine zone-level disagreement with the series, but it is **ambiguous
  between reporting delay and permanent non-reporting** and is therefore used only qualitatively in
  §5, not as a level input. His companion statement — **more than 300 of the 511 occurred in the
  community (58.7%)** — matches the national community share almost exactly and is used as
  corroboration.
* **Level benchmark, case side — both members of the optimistic cluster are now stale.** The **WHO
  Member State briefing deck of 11 November** (Imperial/INRB, data to 8 November, `confidence: high`)
  gives **46% of infections detected (45–48%)**; 8 Nov → 12 Dec = 22 + 12 = **34 days**, a fifth week
  without refresh. The **WHO Secretariat's August "3 to 4 times larger"** is now **122 days** behind
  the anchor (12 Aug → 12 Dec = 19 + 30 + 31 + 30 + 12 = 122) and has not been withdrawn. The
  **epiforecasts** nowcast was not re-run, so its implied centre of ≈**0.4755** now rests on a
  **4 December** data cut, **8 days** before the anchor.
* **The deck-versus-series gap, unchanged.** The deck reports **10,100 observed cumulative cases** as
  of 8 November against the series' **10,990** for that date — a shortfall of **890 (8.10%)**. Read
  against the series' own numerator the deck's infection estimate (10,100 / 0.46 = 21,957) would imply
  10,990 / 21,957 = **50.05%**, i.e. *more* optimistic than 46%. I use 0.46 at face value, the
  conservative choice.
* **Expected true CFR.** Benchmarks still conflict: pooled **32.8% (25.8–40.2)**; EID adjusted
  **31.4% / 25.1%**; Uganda 2007-08 **25–36%**; DRC 2012 **34–58%**; the in-repo zone observations at
  the anchor span **Watsa 22.58%** to **Katwa 65.67%**; and the epiforecasts posterior CFR
  **0.49–0.54 (30% CrI), 0.41–0.62 (90%)**. None is WHO/MoH, so none takes authority precedence;
  triangulated in §3.
* **Community-death share — converging, and now externally corroborated.** INSP's own *confirmed*-death
  split gives **59.02%** over the seven anchor days and **61.05%** over the last fourteen days; the
  **WHO Director-General told the UN Security Council on 9 December that six in ten deaths occurred
  outside treatment centres**. Africa CDC ">65%", MSF "nearly two-thirds" and WHO's November
  "two-thirds" sit a few points above; AP's "about one-third" (15 Nov) remains the uncorrected outlier.
  The IRC-cited **WHO figure of 86%** for *all* North Kivu Ebola deaths remains the latent-share check,
  as does WHO's July finding that **92.3%** of 430 investigated confirmed deaths occurred in the
  community or before admission.
* **Contact-tracing coverage** remains unreconciled on **three** denominators and is never averaged:
  (a) share of *expected* contacts ever identified — **27%** (Africa CDC, 3 Dec, on a 60-per-case
  planning assumption); (b) share of *listed* contacts seen (INSP **80.91%** over the anchor seven
  days; Bloomberg's 77.7% for North Kivu); (c) share of cases arising **outside** monitored contacts —
  **89%** (Africa CDC, 3 Dec), unchanged and still the most adverse value recorded in this task.
  Listing *depth* is **2.376** contacts per cumulative case this week, against 2.832 last week and
  WHO's own note of 13 per case.
* **Cascade-denominator completeness still partial.** Seven of eight provinces transmitted on all seven
  days (South Kivu absent throughout). Sud-Ubangi's, Nord-Ubangi's and Bas-Uélé's contact indicators
  are carried as "not available" throughout. All national cascade denominators below are therefore
  **floors**.
* **Headline-indicator defects persist.** Suspected-case counter frozen at **270 since 4 August**,
  suspected-death counter at **91 since 11 July**, suspects-under-investigation at **13,393 since
  4 August**; 7–8 October cells still blank; the note that suspected streams are excluded pending data
  standardisation stands.

---

## 3. Shared CFR structure (input to both metrics)

**Observed at the anchor (2026-12-12).**

1. **Crude CFR:** 6,598 / 13,210. 13,210 × 0.5 = 6,605; 6,605 − 6,598 = 7; 7 / 13,210 = 0.00053;
   0.5 − 0.00053 = **0.49947 ⇒ 49.95%** (49.63% at the previous anchor).
2. **Resolved-outcome CFR:** deaths 6,598, recoveries 3,721 ⇒ resolved **10,319**.
   10,319 × 0.6394 = 6,598.0 ⇒ **63.94%** (63.78% a week ago). Resolution completeness
   10,319 / 13,210 = **78.12%** (13,210 × 0.78116 = 10,319.1), up from 77.82%; cases with no recorded
   outcome 13,210 − 10,319 = **2,891 (21.88%)**.
3. **Increments since the previous anchor (7-day step, 5 Dec → 12 Dec):** cases 12,758 → 13,210 =
   **+452** (452/7 = **64.57/day**, against 65.33/day, **−1.2%**); deaths 6,332 → 6,598 = **+266**
   (266/7 = **38.00/day** against 41.67/day, **−8.8%**); deaths added per case added
   266 / 452 = **58.85%** (452 × 0.5885 = 266.0), against 63.78% a week ago. **Deaths decelerated
   relative to cases** — the reverse of last week — which is, on its face, mildly *favourable* for case
   ascertainment (more non-fatal cases entering the count per death).
4. **Provincial and zone CFRs at the anchor (INSP tables, 12 December):** Ituri
   **8,590 / 4,089 = 47.60%** (8,590 × 0.476 = 4,088.8; INSP gives 47.6% ✓); Nord-Kivu
   **3,863 / 2,212 = 57.26%** (3,863 × 0.5726 = 2,212.0), up from 56.83%; Haut-Uélé
   **608 / 252 = 41.45%**. Best-ascertained large zones **Bunia 2,271 / 842 = 37.08%**
   (2,271 × 0.370762 = 842.0), **Rwampara 1,330 / 517 = 38.87%** (1,330 × 0.388722 = 517.0, INSP
   38.9% ✓), **Nizi 942 / 357 = 37.90%** (942 × 0.378981 = 357.0, INSP 37.9% ✓). At the other end
   **Katwa 772 / 507 = 65.67%**, **Beni 1,347 / 880 = 65.33%**, **Butembo 382 / 237 = 62.04%**,
   **Mambasa 216 / 127 = 58.80%**, **Kalunguta 153 / 80 = 52.29%**, **Mandima 791 / 393 = 49.68%**;
   low zones **Oicha 233 / 102 = 43.78%**, **Mutwanga 217 / 92 = 42.40%**,
   **Mabalako 188 / 69 = 36.70%**, **Lolwa 49 / 12 = 24.49%**, **Bambu 222 / 51 = 22.97%**,
   **Watsa 31 / 7 = 22.58%**. Ituri + Nord-Kivu = 8,590 + 3,863 = 12,453 of 13,210 = **94.27%** of the
   caseload (the presidential address of 14 December independently says "over 94%"); Ituri alone
   **65.03%** (13,210 × 0.6503 = 8,590.5), down from 66.00% — Nord-Kivu is now **29.24%**
   (13,210 × 0.29243 = 3,863.0), up from 28.16%.

**Censoring-adjusted CFR among *reported* cases (φ_r).** Deaths resolve faster than recoveries, so
49.95% is biased low and 63.94% biased high. Dividing the anchor death count by the case count at
several lags (all case values from the CSV):

* 6-day lag: cases(6 Dec) = 12,840 ⇒ 12,840 × 0.51386 = 6,597.9 ⇒ **0.5139**
* 7-day lag: cases(5 Dec) = 12,758 ⇒ 12,758 × 0.51716 = 6,598.0 ⇒ **0.5172**
* 8-day lag: cases(4 Dec) = 12,668 ⇒ 12,668 × 0.52084 = 6,598.0 ⇒ **0.5208**
* 9-day lag: cases(3 Dec) = 12,617 ⇒ 12,617 × 0.52295 = 6,598.0 ⇒ **0.5230**
* **10-day lag: cases(2 Dec) = 12,550 ⇒ 12,550 × 0.52574 = 6,598.0 ⇒ 0.5257**
* **11-day lag: cases(1 Dec) = 12,484 ⇒ 12,484 × 0.52852 = 6,598.0 ⇒ 0.5285**
* 13-day lag: cases(29 Nov) = 12,366 ⇒ 12,366 × 0.53356 = 6,598.0 ⇒ **0.5336**
* 14-day lag: cases(28 Nov) = 12,318 ⇒ 12,318 × 0.53564 = 6,598.0 ⇒ **0.5356**

→ **φ_r ≈ 0.527 central** (midpoint of the 10- and 11-day lags, (0.5257 + 0.5285)/2 = 1.0542/2 =
0.5271), **defensible range [0.514, 0.536]** — up 0.002 from last week's 0.525. **This is the
allowance for deaths among recent cases that have not yet occurred or been reported** — it is what
keeps reporting delay from being read as underreporting. The 10–11-day lag convention is unchanged
from previous rounds and is retained for comparability.

**Expected/true CFR (φ_t) — labelled external benchmarks, all in-repo, all uncertain:** adjusted
**31.4% / 25.1%** (EID 2007 reanalysis); pooled **32.8% (25.8–40.2)**; historical bands **25–36%**
(Uganda 2007-08) and **34–58%** (DRC 2012); the best-ascertained in-repo subgroup, frontline health
personnel, **unchanged** at Africa CDC's **63 / 397 = 15.87%** (data of 25 October; the president's
14 December address gives a cumulative 272 health workers infected, a different and smaller object);
and the **epiforecasts posterior CFR of 0.49–0.54 (30% CrI), 0.41–0.62 (90%)**.

Un-censoring the best-ascertained zone CFRs with the same factor that applies to the national series,
0.49947 / 0.527 = **0.94776** (0.527 × 0.94776 = 0.499470 ✓), gives **eventual** zone CFRs of

* Bunia 0.370762 / 0.94776 = **39.12%** (0.94776 × 0.3912 = 0.370764 ✓)
* Rwampara 0.388722 / 0.94776 = **41.01%** (0.94776 × 0.41015 = 0.388724 ✓)
* Nizi 0.378981 / 0.94776 = **39.99%** (0.94776 × 0.39987 = 0.378980 ✓)

Mean **(39.12 + 41.01 + 39.99)/3 = 120.12/3 = 40.04%**, against 40.06% last week — flat. These zones
are where ascertainment is best, so they remain the reference level for φ_t in a national mix that also
contains Nord-Kivu at 57.26% crude, Katwa at 65.67% and Beni at 65.33%. The health-worker cohort sits
at 15.9%, so φ_t is not at the top of its band either.

**φ_t held at 0.403; range held at 0.29–0.55.** Two offsetting movements: the best-ascertained-zone
reference fell marginally (40.06% → 40.04%) while the national caseload shifted further towards
Nord-Kivu (share 28.16% → 29.24%) at a rising provincial CFR (56.83% → 57.26%). The upper bound stays
at 0.55 to accommodate the epiforecasts posterior. **Caveat, unchanged:** the model's CFR posterior
brackets the observed censoring-adjusted CFR of the reported series (0.527), i.e. the model essentially
*reproduces* the observed CFR rather than inferring a differentially missed mild tail. It is therefore
used only to set the upper bound, not to move the centre.

**Ratio of death- to case-reporting rates, r_D / r_C = φ_r / φ_t** (the censoring factor cancels,
because it applies to the reported and the true series alike):

| Reference for φ_t | Arithmetic | r_D / r_C |
|---|---|---|
| epiforecasts posterior CFR 30% upper 0.54 | 0.527 / 0.54 | **0.976** |
| epiforecasts posterior CFR 30% lower 0.49 | 0.527 / 0.49 | **1.076** |
| Historical upper (DRC 2012 band) 0.50 | 0.527 / 0.50 | **1.054** |
| Meta-analysis CI upper 0.402 | 0.527 / 0.402 | **1.311** |
| **Chosen φ_t 0.403** | 0.527 / 0.403 | **1.308** |
| Best-ascertained large zone (Bunia), crude-to-crude | 0.49947 / 0.370762 | **1.347** |
| Meta-analysis pooled point 0.328 | 0.527 / 0.328 | **1.607** |
| EID adjusted, pre-intervention 0.314 | 0.527 / 0.314 | **1.678** |
| Frontline-worker cohort (Africa CDC 25 Oct), crude-to-crude | 0.49947 / 0.15869 | **3.15** |

→ **r_D / r_C ≈ 1.308 central, 0.98–1.68 range** (1.303 last week; essentially unchanged, because φ_r
rose and φ_t held). Direction: **deaths remain better ascertained than cases**, corroborated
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
   Haut-Uélé/Nia-Nia **0.33 (0.29–0.36)**. **34 days** before the anchor; **not refreshed for a fifth
   week**.
2. **WHO Secretariat, second IHR EC meeting report**, `confidence: high`: "the true size of the
   epidemic is **3 to 4 times larger** than reflected by surveillance data" ⇒ reporting_rate
   **0.250–0.333**. Data cut 12 August, **122 days** before the anchor. **Not refreshed, not
   withdrawn.**
3. **Africa CDC via AP/ABC News, 2 September**, `confidence: med`: "**three times**" ⇒ **0.333**.
4. **Africa CDC (Yap Boum) via AP, 21 August**, `confidence: med`: "only **30 to 40 percent** of cases
   have been detected" ⇒ **0.300–0.400**.
5. **Geographical, 26 October**, anonymous clinician, publisher-flagged unverified ⇒ **0.250–0.333**,
   very low weight.
6. **epiforecasts `BVDOutbreakSize`, NOT refreshed (development build, data as of 4 December 2026)**:
   cumulative **infections** of **24,565–29,106 (30% CrI)** and **18,602–38,353 (90%)** against
   **12,668** laboratory-confirmed cases in the same data (the series' value for 4 December ✓).
   Inverting, by hand:
   * 12,668 / 24,565 = **0.5157** (24,565 × 0.5157 = 12,668.1 ✓)
   * 12,668 / 29,106 = **0.4352** (29,106 × 0.43524 = 12,668.1 ✓)
   * 12,668 / 18,602 = **0.6810** (18,602 × 0.6810 = 12,667.9 ✓)
   * 12,668 / 38,353 = **0.3303** (38,353 × 0.3303 = 12,668.0 ✓)
   ⇒ implied reporting rate **0.435–0.516 (30% CrI)**, **0.330–0.681 (90%)**; centre of the 30%
   interval (0.4352 + 0.5157)/2 = 0.95090/2 = **0.47545**. Multipliers **1.94–2.30 (30%)**,
   **1.47–3.03 (90%)** — the page itself says "roughly 1.5–3.0 times".
   **Stability:** implied centres over the last five releases 0.490, 0.4915, 0.4914, 0.4755 and now
   **0.4755 again (no new run)**. Its data cut has slipped to **8 days** behind the anchor.
   **Caveat:** the exports fit is poor (worst R-hat 1.75, lowest bulk ESS 6) and the authors state the
   estimates remain provisional; and it is a development build.

(1) and (6) intersect on roughly **0.46–0.48**; (2), (3), (4) and (5) intersect on **0.300–0.333**.
The level evidence remains split into a **stale pessimistic cluster** and an **increasingly stale
optimistic cluster**. Nothing new arrived on either side this week.

**Weighting decision, stated explicitly (changed from last week).**
* **WHO Member State deck (0.46): weight 0.26 → 0.25.** It is still WHO-published, `confidence: high`,
  interval-bearing, and its sub-national ascertainment ordering (Bunia 55% > Nord-Kivu/Central Ituri
  45% > Haut-Uélé 33%) still matches the CFR ordering in the INSP tables (Bunia 37.1% crude CFR, the
  lowest of any large zone; Nord-Kivu 57.3%; Haut-Uélé thinly covered, laboratory follow-up reaching
  3 of 13 health zones on 9–10 December). Against it: **34 days stale and a fifth week unrefreshed**,
  an "observed cases" object 8.1% below the series, infections rather than case-definition cases, one
  briefing slide with no published method. I shave one further point for staleness alone, because
  nothing contradicts the number itself. I deliberately stop here: indefinite weekly shaving of an
  un-contradicted WHO estimate would be a mechanical drift, not an inference.
* **epiforecasts (0.4755): weight 0.19 → 0.18.** Last week it earned a raise because its data cut was
  one day before the anchor. It was not re-run, so that advantage has decayed to an 8-day lag and the
  raise is given back. Everything else about it is unchanged.
* **Stale institutional consensus (0.333): weight 0.55 → 0.57.** Still the majority weight, and the
  only reading with field corroboration — corroboration that was not contradicted this week and was
  extended by WHO's own Security Council framing that transmission continues precisely where the
  response cannot operate.

**Signals pointing UP (better ascertainment), measured over the seven anchor days.**

| Signal | Arithmetic at the anchor window | Direction, magnitude |
|---|---|---|
| **Deaths decelerated relative to cases — last week's adverse item reversed** | Cases/day 65.33 → **64.57 (−1.2%)**; deaths/day 41.67 → **38.00 (−8.8%)**; deaths added per case added **63.78% → 58.85%** (452 × 0.5885 = 266.0) | **Up, moderate** |
| **Transfer of validated suspects recovered strongly** | Transferred 150+262+385+267+216+275+219 = **1,774** (150+262 = 412; +385 = 797; +267 = 1,064; +216 = 1,280; +275 = 1,555; +219 = 1,774). Against validated 3,388 ⇒ **52.36%** (3,388 × 0.5236 = 1,774.0) against **49.43%** last week; against the 3,053 actually investigated ⇒ **58.11%** | **Up, moderate** — and it ends the window well above the 45.3% trough of 5 December |
| **Testing volume held up and yield fell sharply in the largest-burden province** | North Kivu samples received 264+181+290+301+217+293+306 = **1,852** (264+181 = 445; +290 = 735; +301 = 1,036; +217 = 1,253; +293 = 1,546; +306 = 1,852) ⇒ **264.6/day**; Ituri ≈ 237+189+270+244+206+259+241 = **1,646** ⇒ **235.1/day**; two-province total **499.7/day**. **New-sample positivity in North Kivu fell across the week 19.4% → 23.7% → 15% → 11% → 15% → 9.5% → 6.7%**, aggregating to **143 / 1,071 = 13.35%** | **Up, moderate** — broader, lower-yield net. *Convention caveat:* the national daily sample line stops at 5 December in the repo, so this is a two-province series and is not strictly comparable with last week's national 531.5/day and 12.29% |
| **Record completeness and a second independent arithmetic check** | All seven days present; cases (452) and deaths (266) reconcile to the unit; all 266 deaths decomposed; the metadata's "parser conflict" values for all seven days are **exactly the daily new-case and new-death counts**, independently confirming every increment | **Up, small-moderate** |
| **Geographic contraction continued** | Presidential address, 14 December: **19 health zones with no new confirmed case for at least 42 days** (17 on 7 Dec, 18 on 8 Dec); four provinces past 42 days; Ituri + North Kivu **94.27%** cumulative, which the address independently states as "over 94%" | Up, small — fewer places to miss cases, but these are low-burden areas |
| **Validation rate marginally tighter** | Validated 3,388 of 33,777 alerts = **10.03%** against 9.88% | Up, very small |

**Signals pointing DOWN (worse ascertainment).**

| Signal | Arithmetic / value at or near the anchor | Direction, magnitude |
|---|---|---|
| **NEW: validated suspected cases are no longer all investigated** | For four consecutive weeks every validated suspect was investigated on every day. From **9 December** that stopped: **444 of 566 (78.4%)** on 9 Dec, **370 of 439 (84.3%)** on 10 Dec, **439 of 510 (86.1%)** on 11 Dec, **374 of 447 (83.7%)** on 12 Dec. Window: investigated 361+499+566+444+370+439+374 = **3,053** of validated **3,388** = **90.11%** (3,388 × 0.9011 = 3,052.9) ⇒ **335 validated suspected cases not investigated in one week**. This is the first time the frozen "suspected case never tested" channel has become visible in the cascade | **Down, strong** — with the caveat that part of it may be same-day pending rather than permanent (see §9) |
| **NEW: seven Ituri health zones cut off for about two weeks, with testing itself prevented** | Reuters (10 Dec) / Al Jazeera (11 Dec): fighting cut **seven Ituri health zones** off from humanitarian aid for about two weeks; **1,000 contacts could not be monitored** and **testing and safe burials were prevented**. WHO's Smallwood (8 Dec): violence closed **18 of Nizi's 20 health facilities (only two operational)** and displaced about **80% of the population**. **Nizi is one of the three best-ascertained zones in the entire series (crude CFR 37.9%)** | **Down, strong** |
| **The alert net narrowed faster than the epidemic** | Alerts 4,249+4,400+5,944+4,955+4,593+4,849+4,787 = **33,777** (4,249+4,400 = 8,649; +5,944 = 14,593; +4,955 = 19,548; +4,593 = 24,141; +4,849 = 28,990; +4,787 = 33,777) ⇒ **4,825.3/day** against 5,193.5 (**−7.1%**); validated 3,388 ⇒ **484.0/day** against 512.8 (**−5.6%**) — while cases/day fell only 1.2% | **Down, moderate** |
| **Listing depth fell again** | Mean contacts under follow-up 216,833 / 7 = **30,976.1** against cumulative cases at mid-window (9 Dec, 13,037) ⇒ **2.376 per case** (13,037 × 2.376 = 30,975.9), against 3.128 two weeks ago and 2.832 last week (**−16.1%**), and against WHO's own note of 13 per case. The absolute base has stabilised near 30–31k after the late-November collapse from 39,496, but it is not recovering while the caseload grows | **Down, moderate** |
| **Follow-up of listed contacts slipped** | Seen/under-follow-up 23,316/31,078 (6 Dec, 75.0%), 25,659/31,581 (81.2%), 24,647/30,215 (81.6%), 25,394/30,309 (83.8%), 24,700/30,877 (80.0%), 26,019/31,420 (82.8%), 25,712/31,353 (12 Dec, 82.0%). Window **175,447 / 216,833 = 80.91%** (216,833 × 0.80913 = 175,440) against **81.45%** | Down, small |
| **Haut-Uélé's surveillance reporting collapsed repeatedly** | Point-of-entry completeness **29.4% (5 of 17)** on 7 Dec, **23.5% (4 of 17)** on 9 Dec, recovering to 82.4% on 10–11 Dec, **collapsing again to 29.4% on 12 Dec** with traveller volume about half the previous day's; **laboratory follow-up covering only 3 of the province's 13 health zones (23%)** on 9 and 10 December; on 12 December **only 5% of the day's alerts came from community relays**, with security limiting relay access in Pawa and Boma Mangbetu; the provincial health chief asked on 14 December for 24-hour laboratory staffing because night-arriving samples wait hours | **Down, moderate** |
| **Tshopo's diagnostic chain effectively stopped** | The province **collected and received 46 samples over 7–11 December for a single sample analysed with a valid result**; **eight refusals of isolation on 11 December prevented the transfer of all its validated alerts**; **18 suspected cases were left unisolated on 12 December** because of refusals of isolation and transfer; suspected cases 399 and 401 at Kabondo were not isolated or refused investigation | **Down, moderate-strong** |
| **Bas-Uélé's samples are not reaching analysis** | 36 samples carried in report between the health-zone offices and the laboratory; six new samples received and **none analysed on 11 December**; a **positive patient escaped from Viadana** with status to be clarified; the province's contact indicators remain "not available" | Down, small-moderate |
| **Departures from care without medical advice continue** | Ituri: exits at Nia-Nia (9 Dec); **one confirmed case discharged without medical advice among the province's 78 exits (11 Dec)**; **five suspected cases left CT Jina without medical advice among 64 exits (12 Dec)** | Down, small |
| **Concealment and care-seeking barriers restated by officials** | **Katwa's delegate chief physician (11 Dec): patients are still being hidden instead of being taken to health facilities**; Butembo says its own curve is still rising; **more than twenty community deaths in a single Kisangani health area (14 Dec)** triggered an emergency meeting; standing Kisangani pathway record (malaria/typhoid misattribution, self-medication, unlicensed facilities chosen because consultations cost less, exposure not disclosed); standing IRC survey — **85% say mistrust would keep them from seeking care** | **Down, moderate** |
| **Case-origin measure unchanged at its worst recorded value** | Africa CDC (3 Dec): **only 11% of newly detected cases came from known contact lists**, i.e. **89% outside**; WHO's 25 November risk assessment ">80% not on contact lists"; Africa CDC's own benchmark is ≥95% from known contacts. Not refreshed — so no new information, but no improvement either | Down (level, not change) |
| **Security escalation framed institutionally as the binding constraint** | WHO DG to the UN Security Council (9 Dec): **119 verified attacks on health care since May**; transmission has stopped in the four provinces without violence and continues in the four with it; **Mabalako infections reportedly doubled and deaths tripled** in the month after the November attacks with three facilities looted and burned and ~1,000 identified contacts among the displaced; WHO asked for a six-month humanitarian truce, with the MONUSCO mandate expiring 20 December | **Down, moderate** |
| **Independent weekly verification lapsed further** | No WHO external situation report after **number 27 (data as of 15 November)**; the gap to the anchor widened **20 days → 27 days** | Down, small (model risk, not ascertainment) |
| **Analysis-base defects persist** | Suspected-case counter frozen at **270 since 4 August**, suspected-death counter at **91 since 11 July**; 7–8 October cells blank; suspected streams excluded pending standardisation | Down (documentation / comparability) |

**Signals the permitted evidence does not let me assess.** No serosurvey of the affected population
exists anywhere in the repo for this outbreak, so "true cases" means *true symptomatic infections
meeting the case definition*, not true infections. No capture–recapture or line-list-completeness study
for the 2026 outbreak exists in the repo. The Reuters excess-mortality work is a **death** measurement
and was not extended this week; it gives no case-ascertainment figure. No in-repo source states how
many cases the seven cut-off Ituri zones, Nizi's 18 closed facilities, Haut-Uélé's 23% laboratory
coverage or Tshopo's single analysed sample cost the count. The frozen suspected-case counters mean the
"suspected never tested" channel still cannot be sized from the *series*; this week it is visible only
through the cascade's investigation shortfall. The WHO deck gives no death-ascertainment figure, so it
constrains only the case side.

**Chosen distribution — DRC cases `reporting_rate`:** median **0.380**, 50% CI **[0.319, 0.440]**,
90% CI **[0.248, 0.544]** → factor median **2.63×**, 90% **1.84×–4.03×**.

*Construction, by hand.*

* **Base — three-way weighted blend.**
  0.25 × 0.46 + 0.18 × 0.4755 + 0.57 × 0.333
  = 0.115000 + 0.085590 + 0.189810 = **0.390400**.
  (0.25 × 0.46 = 0.115; 0.18 × 0.4755 = 0.085590; 0.57 × 0.333 = 0.189810;
  0.115 + 0.085590 = 0.200590; + 0.189810 = 0.390400.)
  Last week's base was 0.26 × 0.46 + 0.19 × 0.4755 + 0.55 × 0.333 = **0.393095**. The movement is
  **−0.0027**, entirely reweighting: neither level input changed, but both aged (deck 27 → 34 days,
  model 1 → 8 days behind the anchor).
* **Detection-side term, cumulative.** Running total was **−0.005** (−0.009, +0.008, +0.005, 0.000,
  −0.006, −0.003 in the preceding rounds). This week the favourable side is a real reversal — deaths
  decelerated relative to cases, the transfer rate recovered 49.4% → 52.4%, North Kivu new-sample
  positivity fell from 19.4% to 6.7% across the week on rising volume, the record reconciles exactly
  for a third week with a *second* independent arithmetic check, and 19 zones are past 42 days. The
  adverse side is broader and contains one genuinely new, countable channel: **335 validated suspected
  cases not investigated in a single week** after a month at 100%; **seven Ituri zones with testing
  prevented for two weeks and Nizi down to 2 of 20 facilities**; **Haut-Uélé's laboratory follow-up
  reaching 3 of 13 zones with 5% of alerts from community relays**; **Tshopo analysing one of 46
  samples over five days and leaving 18 suspects unisolated**; a 7.1% narrowing of the alert net while
  cases/day fell only 1.2%; and listing depth down a further 16.1%.
  **I score this week at −0.005** and carry the cumulative term to **−0.010**. The judgement rests on
  the same asymmetry as previous rounds: the favourable items are about *processing and classifying*
  the people who already present, while the strongest adverse items bear on *reaching the people who
  do not*. I hold the score at −0.005 rather than larger because the investigation shortfall could
  partly be same-day pending (delay, which belongs to the other task) rather than permanent
  non-investigation, and because the deaths-to-cases deceleration is a genuine mechanical argument in
  the other direction.
* **Result.** 0.390400 − 0.010 = **0.380400 ⇒ 0.380** (factor 1/0.380 = 2.6316 ⇒ **2.63×**).

The median therefore moves **down by 0.008**, of which **−0.0027** is the base (ageing of both
optimistic inputs) and **−0.005** is this week's field indicators. A reader who rejected the WHO deck
entirely and put its weight on the stale consensus would sit at
0.82 × 0.333 + 0.18 × 0.4755 − 0.010 = 0.273060 + 0.085590 − 0.010 = **0.34865** (2.87×); one who
adopted the deck at face value would sit at 0.46 − 0.010 = **0.450** (2.22×). Those two readings sit at
about the **lo35** and **hi57** of the distribution below, which is the intended correspondence.

*Intervals.* The 50% interval **[0.319, 0.440]** runs from just below the 3× consensus point (0.333,
which lands at about the 33rd percentile) to just below the deck's point (0.46, at about the 78th).
The **90% interval is [0.248, 0.544]**, absolute width **0.296** against 0.293 last week and relative
width **0.296 / 0.380 = 0.779** against 0.755 — **deliberately a little wider**. Four traceable
reasons: (i) **neither level anchor was refreshed**, so the whole optimistic cluster is now stale and
the split that dominates this estimate is no closer to resolution; (ii) the **independent-verification
gap widened to 27 days**; (iii) the new cascade failure is **ambiguous in kind** — permanent
non-investigation or same-day pending — and I cannot resolve it from the repo; (iv) **seven Ituri
zones had testing prevented for two weeks with no in-repo quantification of the cost**. Against those,
a third consecutive exactly-reconciling week with a second independent arithmetic check argues for
narrowing; it is not enough to offset. The lower tail now reaches **0.248 (4.03×)**, which brings the
WHO 4× reading (0.250) just *inside* the 5th percentile for the first time — a deliberate change,
justified by both fresher products going stale while the field evidence worsened. The upper tail
reaches **0.544 (1.84×)**, accommodating the epiforecasts 30% upper (0.5157) and the deck's upper
(0.48) comfortably; it stops short of the model's own 90% upper (0.681) because that figure is for
infections and no field measure supports it.

*Distribution shape, so the ladder is reproducible.* A two-sided lognormal about the median 0.380 with
left scale σ_L = ln(0.380/0.248)/1.6449 = 0.426742/1.6449 = **0.259433** and right scale
σ_R = ln(0.544/0.380)/1.6449 = 0.358778/1.6449 = **0.218115**, evaluated at the standard normal
quantiles z = 0.1257, 0.2533, 0.3853, 0.5244, 0.6745, 0.8416, 1.0364, 1.2816, 1.6449. Worked examples:
lo50 = 0.380 × exp(−0.6745 × 0.259433) = 0.380 × exp(−0.174988) = 0.380 × 0.839468 = **0.319**;
hi50 = 0.380 × exp(0.6745 × 0.218115) = 0.380 × exp(0.147119) = 0.380 × 1.158491 = **0.440**;
hi80 = 0.380 × exp(1.2816 × 0.218115) = 0.380 × exp(0.279536) = 0.380 × 1.322516 = **0.503**;
lo90 = 0.380 × exp(−1.6449 × 0.259433) = 0.380 × exp(−0.426742) = 0.380 × 0.652630 = **0.248** ✓;
hi90 = 0.380 × exp(1.6449 × 0.218115) = 0.380 × exp(0.358778) = 0.380 × 1.431580 = **0.544** ✓.

**Implied true cumulative cases (context only):** 13,210 / 0.380 = **≈34,760**
(0.380 × 34,763 = 13,209.9); 50%: 30,020–41,410 (0.440 × 30,023 = 13,210.1;
0.319 × 41,411 = 13,210.1); 90%: 24,280–53,270 (0.544 × 24,283 = 13,209.9;
0.248 × 53,266 = 13,210.0). For context, the epiforecasts dev build's own 30% CrI for infections is
24,565–29,106 and its 90% is 18,602–38,353 on a 4 December cut, so my median sits above its 30% upper —
the direct consequence of giving the majority weight to the stale institutional 3× consensus, and the
single largest open question in this estimate.

---

## 5. DRC — deaths

| Signal | Arithmetic / value | Direction, magnitude |
|---|---|---|
| **Community-death share fell and is now externally corroborated for the first time** | INSP daily community/total confirmed deaths, 6–12 Dec: 36/52, 15/32, 15/29, 35/50, 27/50, 15/30, 14/23 ⇒ **157 / 266 = 59.02%** (266 × 0.5902 = 157.0), against **63.20%** last week. Fourteen-day: (158+157)/(250+266) = **315 / 516 = 61.05%** (516 × 0.6105 = 315.0). **WHO Director-General to the UN Security Council, 9 December: six in ten deaths occurred outside treatment centres.** Africa CDC ">65%", MSF "nearly two-thirds"; AP's "about one-third" the uncorrected outlier | **Favourable on level, strongly stabilising** — mechanically a *lower* observed community share raises the funnel's r_D, and this is the first week the internal split and a senior external statement agree within a point |
| **Death alerting recovered from last week's dip** | National death alerts 151+138+179+180+143+198+205 = **992**? No: 151+138 = 289; +179 = 468; +180 = 648; +143 = 791; +198 = 989; +205 = **1,194** ⇒ **170.6/day** against 165.3 (**+3.2%**). Death alerts per confirmed death **1,194 / 266 = 4.489** against **3.968** (⇒ **×1.131**) — back to the 4.502 of two weeks ago, so last week's dip was transient. Death-alert share of all alerts **1,194 / 33,777 = 3.54%** against 3.18% | **Up, moderate** — but a proxy whose denominator is the quantity being corrected, and part of the rise is deaths/day falling 8.8% |
| **Post-mortem swab coverage of alerted deaths slipped** | Days with a usable swab total. **Ituri (6 of 7 days; 10 Dec has no burial record):** alerts 77+54+84+108+83+67 = **473**, swabs 63+35+59+79+61+52 = **349** ⇒ **73.78%** (473 × 0.7378 = 348.98), against 74.52%. **Nord-Kivu (6 of 7 days; 8 Dec excluded as residual — 2 swabs against 62 alerts with 8 failures):** alerts 78+84+92+75+80+72 = **481**, swabs 69+77+83+57+68+58 = **412** ⇒ **85.66%** (481 × 0.8566 = 412.0), against 88.82%. **Combined: 761 of 954 = 79.77%** (954 × 0.7977 = 761.0), against **81.70%** ⇒ ratio **×0.9764** | **Down, moderate** |
| **Burial realisation slipped too** | Ituri burials/alerts: (54+39+62+62+67+50)/473 = **334 / 473 = 70.61%** (473 × 0.7061 = 333.99), against 71.46%. Nord-Kivu (all 7 days): (71+69+69+87+62+57+59)/(78+84+62+92+75+80+72) = **474 / 543 = 87.29%** (543 × 0.8729 = 473.99), against 91.27%. **Combined 808 / 1,016 = 79.53%** (1,016 × 0.7953 = 808.0), against **81.67%** | **Down, moderate** |
| **NEW: two safe-burial workforce stoppages inside the anchor fortnight** | **Bunia's safe-burial teams and drivers struck 7–9 December over more than two months of unpaid wages, leaving seven bodies unburied**, several at the morgue — the first such stoppage recorded in the Ituri provincial capital, i.e. in the best-covered zone and the one on which the only external death measurement rests. **Beni's safe-and-dignified-burial pillar struck over three months of arrears and resumed only on 14 December**, two days after the anchor | **Down, strong** |
| **NEW: safe burials explicitly prevented in seven Ituri health zones for about two weeks** | Reuters (10 Dec) / Al Jazeera (11 Dec): fighting cut seven Ituri zones off from humanitarian aid; testing **and safe burials** were prevented there. The zones are not named and no outlet says how many have been reconnected | **Down, strong** |
| **Tshopo's death chain produced almost nothing** | **10 December: 13 safe-burial alerts, no body swabbed and no burial carried out.** **11 December: 17 alerts, all community deaths, one swab and no complete burial.** **12 December: 12 community alerts, three swabs and no complete burial.** | **Down, moderate-strong** |
| **Named, countable failures of the burial/swab chain continue daily** | Ituri swab failures **16 (6 Dec), 7 (7 Dec), 9 (8 Dec), 16 (9 Dec), 8 (11 Dec)**; North Kivu **8 swab failures with two bodies at Musienene neither swabbed nor secured (8 Dec)**, 5 failures (10 Dec), **4 failures with three bodies at Musienene and Kalunguta not secured and the mortuary body bag refused (12 Dec)**; **Bas-Uélé recorded a gap of complete burials in six health zones** (Bili, Ganga, Buta, Koteli, Likati, Viadana) | **Down, strong** — permanent-loss channels, individually small but recurring every single day |
| **Post-mortem samples remain far more often positive than samples from the living** | North Kivu over the seven anchor days: **post-mortem 102 of 451 positive = 22.62%** (82+53+73+57+70+64+52 = 451; 22+13+10+21+14+10+12 = 102) against **new samples from the living 143 of 1,071 = 13.35%** (134+93+195+188+98+169+194 = 1,071; 26+22+30+21+15+16+13 = 143) ⇒ enrichment ratio **1.69**. Narrower than last week's gap but still large | **Down, moderate** — each unswabbed community death remains a disproportionately likely missed confirmed death |
| **NEW: a zone clinician's own death count exceeds the confirmed table by 23%** | Mandima's chief medical officer (ACP, 14 Dec): **781 confirmed cases, 511 deaths, 270 patients alive**, with **more than 300 of the deaths (58.7%) in the community**. INSP's N°212 table for the zone on 12 December: **791 cases, 393 confirmed deaths**. Gap **118 (23.1%)**. The arithmetic 781 − 270 = 511 shows he counts every non-surviving case as dead, so part of the gap is unresolved outcome (delay) rather than permanent loss | **Down, small-moderate**, deliberately discounted for the delay ambiguity. Its community-share figure corroborates the national 59.0% |
| **Independent external measurement of death under-ascertainment, unchanged** | **Reuters satellite grave-count (23 Nov):** Bunia excess deaths **>1,000 in early November against an official Bunia Ebola toll of 707** ⇒ if *all* excess were Ebola, Bunia's death reporting rate would be **707/1,000 = 0.707**, higher to the extent part of the excess is indirect. **Mongbwalu: largest cemetery alone 25% above the official >350 toll (≈437), plus several hundred further graves across seven other cemeteries** ⇒ a Mongbwalu reporting rate of roughly **0.35–0.47**. Not refreshed this week | **Mixed, strong** — anchors the distribution rather than shifting it |
| **Standing structural evidence, unchanged** | National *suspected deaths* frozen at **91 since 11 July**; the **Mongbwalu / CECA-20 record review** found **45 community deaths (26 + 19) never notified at all**; the **Bankoko (Bunia)** cluster of 26 deaths explicitly not confirmed; Butembo's night-time clandestine burials; Reuters' field reporting that many patients were buried without ever being tested and that Mongbwalu's transient miners often had no local relatives to declare their deaths; the IRC-cited **WHO figure that 86% of North Kivu Ebola deaths occur in communities**; WHO's July finding that **92.3%** of 430 investigated confirmed deaths occurred in the community or before admission; the external claim that **~90% of deaths now receive safe burials** (no denominator, no as-of date) | Down (net), unchanged |
| **Structural datum from last week, not contradicted** | INSP's North Kivu three-way split for **5 December**: of the deaths managed that day **35 (39.8%) in the community, 41 (46.6%) in ordinary health establishments and only 11 (12.5%) in treatment or transit centres**. The funnel's inside leg assumes near-complete capture over 1 − s ≈ 21% of deaths; the only direct measurement says 12.5%. No comparable split was published in the 6–12 December window | **Down, standing** |
| **CFR structure (§3)** | r_D / r_C ≈ **1.308** (0.98–1.68); WHO's own IHR EC assessment treats deaths as the **more reliably ascertained** stream | Deaths better ascertained than cases, moderately |

**Bottom-up funnel, recalibrated to the observed 59.02% community share.** Let s = true share of deaths
occurring outside designated treatment/transit centres, c = capture there, capture inside = 0.95. Then
r_D = s·c + 0.95(1−s), and the *observed* share outside, s·c / r_D, must equal **0.5902**.

*Last week's implied parameters, re-derived from last week's chosen point* (r_D = 0.478, observed share
0.6320):
s·c = 0.6320 × 0.478 = **0.302096**; 0.95(1−s) = 0.3680 × 0.478 = **0.175904**
⇒ 1−s = 0.175904 / 0.95 = 0.185162 ⇒ **s = 0.814838**, **c = 0.302096 / 0.814838 = 0.370746**
(check 0.814838 × 0.370746 = 0.302097; 0.302097 + 0.175904 = 0.478001 ≈ 0.478 ✓).

*Capture-change conventions this week.* The two legs of community capture, c = P(alerted) ×
P(swabbed | alerted), moved in opposite directions: swab coverage **×0.9764**; alerting **up**. For the
alerting leg I use the **alerts-per-day** basis (×1.032) rather than alerts-per-confirmed-death
(×1.131), because the latter's denominator is the quantity being corrected and it rose this week partly
because confirmed deaths fell 8.8%. Three branches:

* **×1.0076** — both legs: swab ×0.9764 × alerting ×1.032 = 1.007645. The branch I would defend as
  closest to the truth.
* **×0.9764** — measured swab coverage only (second leg).
* **×1.00** — flat, the midpoint convention, carried for continuity with every previous round.

Branches. From s·c / [0.95(1−s)] = 0.5902 / 0.4098 = **1.440215** (0.4098 × 1.440215 = 0.590200 ✓)
⇒ s·c = 0.95 × 1.440215 (1−s) = **1.368204 (1−s)**, so s = 1.368204 / (c + 1.368204):

* **(b) c × 1.0076 = 0.373564:** s = 1.368204 / 1.741768 = **0.785526**;
  r_D = 0.373564 × 0.785526 + 0.95 × 0.214474 = 0.293449 + 0.203750 = **0.4972**
  (check 0.293449 / 0.497199 = 0.5902 ✓).
* **(d) c × 1.00 = 0.370746:** s = 1.368204 / 1.738950 = **0.786800**;
  r_D = 0.370746 × 0.786800 + 0.95 × 0.213200 = 0.291703 + 0.202540 = **0.4942**
  (check 0.291703 / 0.494243 = 0.5902 ✓).
* **(c) c × 0.9764 = 0.361996:** s = 1.368204 / 1.730200 = **0.790780**;
  r_D = 0.361996 × 0.790780 + 0.95 × 0.209220 = 0.286254 + 0.198759 = **0.4850**
  (check 0.286254 / 0.485013 = 0.5902 ✓).

**Combining the branches by convention, equal weight:**

| Convention | Branch | r_D |
|---|---|---|
| Both legs (swab ×0.9764 × alerting ×1.032) | (b) | **0.4972** |
| Flat capture (×1.00) | (d) | **0.4942** |
| Measured swab coverage only (×0.9764) | (c) | **0.4850** |

→ (0.4972 + 0.4942 + 0.4850)/3 = 1.4764/3 = **0.4921**.
All branches imply **s ≈ 0.786–0.791** and **c ≈ 0.362–0.374** — community-leg capture of a little under
two-fifths, consistent with combined all-alert swab coverage of 80% times a materially incomplete
*alerting* of community deaths, and with the WHO-cited **86%** latent North Kivu community share and
WHO's July **92.3%**.

**Honest note on the funnel's construction, with this round's decomposition.** The funnel is
*recursively calibrated*: s and c are re-derived each week from the previous week's chosen r_D, so part
of its movement can be inheritance rather than information. The funnel rose **0.4863 → 0.4921
(+0.0058)**. Decomposing by hand:
* **Inheritance ≈ +0.00016.** Running the flat branch at this week's share but with *last* week's
  inherited c (0.370582) gives s = 1.368204/1.738786 = 0.786866,
  r_D = 0.291606 + 0.202477 = **0.494083**, against 0.494243 with the new inherited c. **Negligible
  this round** — last week's chosen point sat almost exactly on last week's funnel-plus-adjustment,
  so the re-derived c barely moved (0.370582 → 0.370746). This is the least recursive round so far.
* **Observed-share effect ≈ +0.0163.** Running the flat branch with this week's c but *last* week's
  share 0.6320 gives s = 1.631521/2.002267 = 0.814837, r_D = 0.302096 + 0.175905 = **0.478001**,
  against 0.494243.
* **Capture measurement ≈ −0.0021**, the mean of the three branches' deviation from the flat value
  (0.492133 − 0.494243).
* Check: +0.016443 (flat-branch change) − 0.01061 (branch-spread change, +0.0085 → −0.00211)
  = **+0.005833** ✓.

So the funnel's rise this round is **almost entirely a measured fall in the observed community-death
share**, partly offset by capture turning mildly adverse — not inheritance. That is an unusually clean
round for this construction, and it is why I keep the funnel at its usual half weight rather than
discounting it further.

**Chosen distribution — DRC deaths `reporting_rate`:** median **0.477**, 50% CI **[0.410, 0.557]**,
90% CI **[0.330, 0.695]** → factor median **2.10×**, 90% **1.44×–3.03×**.

*Construction, by hand.* Two constructions, equally weighted, as in previous rounds:

* **CFR link:** r_D = (φ_r / φ_t) × r_C = 1.308 × 0.380 = **0.4970** (1.308 × 0.380 = 0.497040).
* **Funnel, convention-weighted:** **0.4921**.
* **Equal blend:** (0.4970 + 0.4921)/2 = 0.9891/2 = **0.49455**.
* **Community-leg adjustment, −0.018 (held from last week).** The structural reason for it is
  unchanged and uncontradicted: the funnel's inside-capture leg assumes near-complete capture over
  1 − s ≈ 21% of deaths, while the only direct measurement in the repo (North Kivu, 5 December) puts
  **12.5%** of managed deaths in treatment or transit centres. On top of that, this week added
  **two safe-burial workforce stoppages inside the anchor fortnight — Bunia 7–9 December with seven
  bodies left unburied, and Beni resolved only on 14 December**; **safe burials explicitly prevented
  in seven Ituri health zones for about two weeks**; **swab coverage down 81.70% → 79.77%** and
  **burial realisation down 81.67% → 79.53%**, with North Kivu falling on both; **Tshopo taking no
  swab and completing no burial on 10 December and none on 11–12 December either**; **Bas-Uélé short
  of complete burials in six health zones**; continuing refusals of body bags and securing at
  Musienene and Kalunguta; and persistent **post-mortem positivity enrichment (22.62% vs 13.35%,
  ratio 1.69)**, so unswabbed community deaths remain disproportionately real BDBV deaths. Against
  that: **death alerting recovered** (4.489 per confirmed death, back to the level of two weeks ago),
  **the observed community share fell to 59.0% and is corroborated at "six in ten" by the WHO
  Director-General**, the split is complete for a fifth week, and the Reuters Bunia bound (≳0.71) and
  the external ~90% safe-burial claim stand. **I hold the adjustment at −0.018** rather than enlarging
  it: the new adverse items are roughly offset by the alerting recovery and the external corroboration
  of the lower share, and enlarging it would double-penalise a funnel rise that this round came from a
  *measured* quantity rather than from inheritance.
* **Result.** 0.49455 − 0.018 = **0.47655 ⇒ 0.477** (factor 1/0.477 = 2.0964 ⇒ **2.10×**).

The chosen median implies r_D / r_C = 0.477 / 0.380 = **1.2553** (0.380 × 1.2553 = 0.477014), i.e. an
implied φ_t of 0.527 / 1.2553 = **0.4198** (1.2553 × 0.4198 = 0.526975 ≈ 0.527 ✓). That sits **above**
the pooled meta-analytic CI upper (0.402) by 1.8 points and above the best-ascertained-zone eventual
reference (0.4004) by 1.9 points, but comfortably inside the DRC-2012 band (0.34–0.58) and inside the
epiforecasts posterior CFR 90% interval (0.41–0.62), just below its 30% interval (0.49–0.54).
**This remains the round's chief coherence strain, and it eased for a fourth consecutive week** —
0.4489, 0.4320, 0.4261, **0.4198**. Direction of the residual strain: if the pooled meta-analytic CFR
is the better guide to φ_t, the chosen pair still slightly under-states deaths' relative ascertainment
and the death median would belong nearer **0.497** (the CFR-link value), which sits between hi10 and
hi20 below.

*Sanity check against the one external death measurement.* Reuters implies Bunia ≳0.707 and Mongbwalu
≈0.35–0.47. Bunia carries 842 of the 6,598 confirmed deaths (12.76%) and is the best-covered zone;
Mongbwalu and the periphery carry much of the rest. A crude two-group mix — 40% of true deaths in
Bunia-like settings at 0.70 and 60% in periphery-like settings at 0.42 — gives
0.40 × 0.70 + 0.60 × 0.42 = 0.280 + 0.252 = **0.532**, above my median; a 30/70 mix gives
0.30 × 0.70 + 0.70 × 0.40 = 0.210 + 0.280 = **0.490**, close to it. My 0.477 sits just below both,
which is the conservative side and is consistent both with Reuters' own statement that its Bunia
estimate is *conservative* and with the fact that **Bunia's burial teams were on strike for three days
inside the anchor window**, which must have lowered Bunia's own capture in that period.

*Intervals.* 90% width **0.365** in absolute terms (0.695 − 0.330), relative width
0.365 / 0.477 = **0.765**, against **0.782** last week — slightly narrower, and still deliberately wider
than the case metric's 0.779 is… in fact it is now marginally *narrower* than the case metric, which is
a change and is intended: the death side gained two independent corroborations this week while the case
side lost freshness on both its level anchors. Four traceable reasons for the narrowing: (i) **the two
constructions now differ by 0.0049** (0.4970 vs 0.4921) against 0.0193 last week, a near-fourfold
convergence; (ii) **the community-death share is triply corroborated** — INSP one-week 59.02%,
fourteen-day 61.05%, WHO Director-General "six in ten" to the Security Council; (iii) **funnel
inheritance is negligible (+0.00016)**, so the estimate is less recursive than in any previous round;
(iv) **12 of 14 province-days carry a usable swab figure**. What keeps it from being narrower: no
*institutional* estimate of death ascertainment exists anywhere in the repo (the WHO deck covers cases
only); the Reuters work is one wire's satellite analysis with explicit caveats and no ministry comment,
and the Bunia burial stoppage undercuts its headline zone; safe burials were prevented in seven
unnamed Ituri zones for two weeks with no quantification; the inside-capture assumption is still
contradicted by the 12.5% measurement; the alerting leg can only be proxied; and the Mandima clinician's
511-vs-393 gap is unresolved between delay and permanent loss. The 50% interval **[0.410, 0.557]**
contains every funnel branch (0.4850–0.4972) and the CFR link (0.4970). The lower tail reaches
**0.330**, accommodating a world in which Mongbwalu-like under-ascertainment, the CECA-20 never-notified
deaths, the Butembo clandestine burials, the Bankoko cluster and the WHO-cited 86%/92.3% latent
community shares are typical of the periphery; the upper tail reaches **0.695**, which — deliberately,
and changed from last week — now places the Reuters Bunia bound (0.707) just *outside* the 95th
percentile, because a national reporting rate at the level of the best-covered zone was never plausible
and that zone's burial teams stopped work inside the anchor window.

*Distribution shape, so the ladder is reproducible.* A two-sided lognormal about the median 0.477 with
σ_L = ln(0.477/0.330)/1.6449 = 0.368424/1.6449 = **0.223980** and
σ_R = ln(0.695/0.477)/1.6449 = 0.376395/1.6449 = **0.228826**, at the same z-grid. Worked examples:
lo50 = 0.477 × exp(−0.6745 × 0.223980) = 0.477 × exp(−0.151075) = 0.477 × 0.859784 = **0.410**;
hi50 = 0.477 × exp(0.6745 × 0.228826) = 0.477 × exp(0.154343) = 0.477 × 1.166891 = **0.557**;
hi80 = 0.477 × exp(1.2816 × 0.228826) = 0.477 × exp(0.293263) = 0.477 × 1.340795 = **0.640**;
lo90 = 0.477 × exp(−1.6449 × 0.223980) = 0.477 × exp(−0.368424) = 0.477 × 0.691823 = **0.330** ✓;
hi90 = 0.477 × exp(1.6449 × 0.228826) = 0.477 × exp(0.376395) = 0.477 × 1.457022 = **0.695** ✓.

**Implied true cumulative deaths (context only):** 6,598 / 0.477 = **≈13,830**
(0.477 × 13,833 = 6,598.3); 50%: 11,850–16,090 (0.557 × 11,846 = 6,598.2;
0.410 × 16,093 = 6,598.1); 90%: 9,490–19,990 (0.695 × 9,494 = 6,598.3;
0.330 × 19,994 = 6,598.0).

---

## 6. Why the two metrics differ

**Deaths remain better ascertained than cases (r_D 0.477 > r_C 0.380, ratio 1.2553), and the gap widened
again from 1.2320.**

* **Mechanism.** Deaths are discrete, visible events that trigger a dedicated pillar: across the two
  epicentre provinces **79.77%** of alerted deaths were swabbed on the days with a usable total
  (85.66% in Nord-Kivu), **79.53%** of alerted deaths received a safe and dignified burial, and the
  death-alert stream is where **59.02%** of confirmed deaths are found. Mild and moderate survivors, by
  contrast, never present: at the anchor only **3,721 recoveries** against **6,598 deaths** among
  13,210 reported cases, with **2,891 cases (21.88%)** carrying no recorded outcome.
* **Quantified by the elevated apparent CFR.** Crude **49.95%** / censoring-adjusted **52.7%** against
  **37.08%** in Bunia, **38.87%** in Rwampara and **37.90%** in Nizi (un-censored: 39.12%, 41.01%,
  39.99%), and against the labelled **32.8% (25.8–40.2)** pooled, **31.4% / 25.1%**
  under-ascertainment-adjusted and **25–36% / 34–58%** historical benchmarks ⇒ r_D/r_C ≈ **1.308**
  before the funnel pulls the chosen value to **1.2553**.
* **Independently endorsed in direction, and in level for one zone.** The WHO Secretariat's IHR EC
  assessment uses mortality rather than cases as its growth indicator precisely because of "higher
  relative ascertainment of fatal outcomes". And the Reuters grave-count implies Bunia's *death*
  reporting rate is at least ~0.707 while the WHO deck puts Greater Bunia's *case* detection at 0.55
  (0.52–0.57) — a zone-level ratio of about **0.707/0.55 = 1.29**, which brackets my national φ_r/φ_t
  of 1.308 and sits above my chosen 1.2553.
* **Why the gap widened, 1.232 → 1.255.** Both sides moved. The case side fell 0.388 → 0.380 on the
  ageing of both level anchors plus a new cascade failure (335 validated suspects not investigated) and
  two weeks of prevented testing in seven Ituri zones. The death side fell only 0.478 → 0.477, because
  the funnel rose on a measured fall in the observed community-death share (63.2% → 59.0%, corroborated
  at "six in ten" by WHO) almost exactly offsetting falling swab and burial coverage and two burial
  stoppages. Neither movement is large; the widening is the sum of two small, independently justified
  moves.
* **Bounded on both sides.** The ratio is held far below the zone-derived crude-to-crude value (1.347)
  and the frontline-worker value (3.15), because those subgroups get earlier and better care, and it is
  bounded below by the epiforecasts posterior CFR, which — by bracketing the observed CFR — would imply
  a ratio of about **0.98–1.08**. The documented late-presentation pathway (WHO's DG attributing the
  six-in-ten community deaths to "difficulty finding and treating patients in time"; Katwa's officials
  saying patients are still being hidden; Kisangani's malaria misattribution and self-medication) is a
  further reason not to push the ratio higher: part of the excess CFR is real mortality caused by
  patients arriving at an irreversible stage, not missed mild cases.

**Joint coherence check.** Implied true crude CFR at the anchor = 13,833 / 34,763 = **39.79%**
(34,763 × 0.39793 = 13,833.2); un-censoring with the same factor used for the reported series
(0.49947 / 0.527 = 0.94776) gives an eventual true CFR of 0.39793 / 0.94776 = **41.99%**
(0.94776 × 0.4199 = 0.397964 ✓).
At the 50% bounds: (r_C 0.319, r_D 0.410) → 16,093 / 41,411 = 38.86% crude ≈ **41.00%** eventual;
(0.440, 0.557) → 11,846 / 30,023 = 39.46% ≈ **41.63%** eventual. At the joint extremes:
(0.248, 0.330) → 19,994 / 53,266 = 37.54% ≈ **39.61%**; (0.544, 0.695) → 9,494 / 24,283 = 39.10%
≈ **41.25%**.
Every combination sits in a **39.6–42.0%** eventual band — inside the labelled 34–58% DRC-2012 band,
inside the 22.6–65.7% span of in-repo zone observations, below the epiforecasts posterior CFR 30%-CrI
lower (0.49) and inside its 90% interval. The median combination remains **above** the pooled
meta-analytic CI upper (40.2%) by 1.8 points, but the **lower half of the joint distribution now falls
inside it for the first time**. Last week the same check gave 41.1–42.6%, so the strain narrowed by
about 1.0 point at the bottom.

---

## 7. Implied corrected totals (context only — the CSV reports rates and factors)

| Metric | Anchor (12 Dec) | Median true | 50% range | 90% range |
|---|---|---|---|---|
| Confirmed cases | 13,210 | ≈34,760 | 30,020 – 41,410 | 24,280 – 53,270 |
| Confirmed deaths | 6,598 | ≈13,830 | 11,850 – 16,090 | 9,490 – 19,990 |

Arithmetic: 0.380 × 34,763 = 13,209.9; 0.440 × 30,023 = 13,210.1; 0.319 × 41,411 = 13,210.1;
0.544 × 24,283 = 13,209.9; 0.248 × 53,266 = 13,210.0. 0.477 × 13,833 = 6,598.3;
0.557 × 11,846 = 6,598.2; 0.410 × 16,093 = 6,598.1; 0.695 × 9,494 = 6,598.3;
0.330 × 19,994 = 6,598.0.

These are **not** forecasts of future reported counts and belong to no other task's output.

---

## 8. Comparison with the prior forecast, and what changed

The prior in-repo estimate (`forecasts/underreporting/2026-12-08.csv`, anchor 2026-12-05) gave case
`reporting_rate` median **0.388** (90% 0.255–0.548) and death median **0.478** (90% 0.326–0.700).
Underreporting is not directly observable, so there is no outturn to score against; what can be done is
to state what the week's evidence did to each component.

* **The prior's main favourable expectation on the case side did not materialise, and a new adverse
  channel opened.** Last week I scored a modest −0.003 on the view that testing had recovered while
  the "finding people who do not present" indicators had worsened. This week the cascade itself broke
  in a new place: **validated suspected cases stopped being universally investigated on 9 December**
  (78.4%, 84.3%, 86.1%, 83.7% on the four days to the anchor; 335 uninvestigated in the week) after a
  month at 100%. That is the first time the "suspected case never tested" channel has been measurable
  anywhere outside the frozen counters, and it is the single most important new fact of the round.
* **A second new adverse fact with no in-repo quantification.** Seven Ituri health zones were cut off
  for about two weeks with **testing and safe burials prevented**, and Nizi — one of the three
  best-ascertained zones used to set φ_t — is down to **2 of its 20 health facilities** with ~80% of
  the population displaced.
* **Both case-side level anchors aged without refreshing.** The WHO deck went a fifth week unrefreshed
  (34 days behind the anchor) and epiforecasts was not re-run (now 8 days behind). I gave back last
  week's small raise to the model (0.19 → 0.18) and shaved the deck one further point (0.26 → 0.25),
  moving 0.02 of weight to the stale 3× consensus. Base effect: **−0.0027**. I state explicitly in §4
  that I will not keep shaving the deck indefinitely on staleness alone.
* **On deaths, the prior's main uncertainty resolved favourably.** The prior flagged that the community
  share might not be stable and that the funnel was recursive. Both improved: the share fell to
  **59.02%** (fourteen-day 61.05%) and was **independently corroborated at "six in ten" by the WHO
  Director-General at the UN Security Council on 9 December**, and the funnel's inheritance component
  collapsed to **+0.00016**, the smallest in the series. That is why the death median barely moved
  (0.478 → 0.477) despite swab coverage and burial realisation both falling ~2 points.
* **A methodological change on the alerting leg.** Last week I indexed alerting on *alerts per
  confirmed death*. This week that measure (×1.131) is inflated by deaths/day falling 8.8%, so I
  switched the conservative branch to the *alerts-per-day* basis (×1.032). Stated here rather than
  buried, because it changes branch (b) from 0.504 to 0.497.
* **A new interval judgement, in opposite directions for the two metrics.** The case 90% relative width
  widened 0.755 → 0.779 (both level anchors stale, verification gap 27 days, the new cascade failure
  ambiguous between delay and permanent loss). The death 90% relative width narrowed 0.782 → 0.765
  (constructions converged fourfold, the community share triply corroborated, inheritance negligible).
  For the first time the death interval is marginally narrower than the case interval, which reflects
  the week's evidence rather than a change of method.
* **The death upper bound was tightened from 0.700 to 0.695**, deliberately placing the Reuters Bunia
  bound (0.707) just outside the 95th percentile — partly because a national rate at the best zone's
  level was never plausible, and partly because **Bunia's own burial teams were on strike for three
  days inside the anchor window**.

---

## 9. Main uncertainties

1. **The case-side level split is unresolved and is the dominant uncertainty, and it got staler.** A
   WHO briefing deck (46%, 34 days stale, a fifth week unrefreshed) and a provisional independent model
   (47.6%, 8 days stale, not re-run) sit against a WHO Secretariat triangulation (25–33%, 122 days
   stale) and Africa CDC's 30–40%/3× statements, with no source reconciling them. My median (0.380) is
   a weighted compromise that satisfies nobody; the 90% interval is wide precisely because of this, and
   it widened this week because neither side moved.
2. **The new investigation shortfall is ambiguous in kind.** INSP's own phrasing changed on 9 December
   from "validated as suspected cases **and investigated**" to "X of the Y validated alerts were
   investigated". Whether the 335 uninvestigated validated suspects of this week are permanently lost
   or merely pending at the report cut-off cannot be resolved from the repo. If they are pending, part
   of my −0.005 field score belongs to the late-reporting task instead; if they are lost, the case
   median is too high.
3. **No serosurvey, capture–recapture or line-list-completeness study exists in the repo** for this
   outbreak, so no direct measure of case ascertainment exists at all; "true cases" here means true
   symptomatic case-definition cases, not true infections.
4. **The one independent death measurement covers two places and has been undercut.** Reuters measured
   Bunia and Mongbwalu by satellite and said itself it could not determine whether the undercount
   extends to the rest of eastern Congo — and Bunia's burial teams struck 7–9 December, so even that
   zone's capture in the anchor window is uncertain. Everything outside those two zones rests on the
   funnel and the CFR link.
5. **The funnel's inside-capture assumption is still contradicted by the only direct measurement**
   (12.5% of managed North Kivu deaths inside treatment or transit centres on 5 December, against the
   funnel's implied ~21%), and no comparable split was published in the 6–12 December window. The
   alerting leg can only be proxied.
6. **The security situation is unquantified for ascertainment.** Seven Ituri zones cut off for two
   weeks with testing and safe burials prevented, Nizi at 2 of 20 facilities, 119 verified attacks on
   health care since May, Mabalako reportedly doubling and tripling, two burial-pillar strikes, and the
   MONUSCO mandate expiring 20 December — and no in-repo source states how many cases or deaths any of
   it costs. If the effect is larger than the −0.005 field term and the −0.018 community-leg
   adjustment, both medians are too high.
7. **The suspected streams remain frozen in the series**, so the "suspected case never tested" channel
   cannot be sized from the CSV at all; it enters only through the cascade (90.11% investigated),
   Tshopo's one analysed sample of 46 over five days, Bas-Uélé's unanalysed samples and Mandima's
   8 of 34.
8. **Independent weekly verification has lapsed for 27 days** (no WHO external situation report after
   number 27), so the series has had no institutional cross-check since 15 November other than the
   parser's arithmetic reproduction of its own increments.
9. **The Mandima clinician's 511 deaths against INSP's 393** is the first zone-level clinical count in
   the repo to exceed the confirmed table, but his arithmetic shows he counts every non-surviving case
   as dead, so the 118-death gap mixes permanent non-reporting with unresolved outcome. I used it only
   qualitatively; if it is mostly permanent loss, the death median is too high.

---

## 10. Self-check

* `reporting_rate` ∈ (0,1] on every row: case ladder 0.248 → 0.544, death ladder 0.330 → 0.695 ✓
* `underreporting_rate` ∈ [0,1) on every row: cases 0.456 → 0.752, deaths 0.305 → 0.670 ✓
* `underreporting_factor` ≥ 1 on every row: cases 1.84 → 4.03, deaths 1.44 → 3.03 ✓
* **Transform coherence, median and every bound.** Cases: 1 − 0.380 = 0.620 ✓; 1/0.380 = 2.6316 →
  2.63 ✓; `underreporting_rate` lo90 = 1 − `reporting_rate` hi90 = 1 − 0.544 = 0.456 ✓;
  `underreporting_factor` hi90 = 1 / `reporting_rate` lo90 = 1/0.248 = 4.0323 → 4.03 ✓;
  `underreporting_factor` lo90 = 1/0.544 = 1.8382 → 1.84 ✓. Interior spot-check: reporting hi40 = 0.426
  → underreporting lo40 = 0.574 ✓, factor lo40 = 1/0.426 = 2.3474 → 2.35 ✓.
  Deaths: 1 − 0.477 = 0.523 ✓; 1/0.477 = 2.0964 → 2.10 ✓; lo90 rate = 1 − 0.695 = 0.305 ✓;
  factor hi90 = 1/0.330 = 3.0303 → 3.03 ✓; factor lo90 = 1/0.695 = 1.4388 → 1.44 ✓. Interior
  spot-check: reporting lo30 = 0.438 → underreporting hi30 = 0.562 ✓, factor hi30 = 1/0.438 = 2.2831 →
  2.28 ✓.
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
