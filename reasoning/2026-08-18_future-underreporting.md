# Reporting-delay / backfill nowcast — 2026 Bundibugyo (BDBV) outbreak, DR Congo (+ Uganda contingency)

**forecast_date:** 2026-08-18 (from run context; no clock available)
**current reporting week (cohort assessed):** ISO/epi **week 33 = Mon 2026-08-10 → Sun 2026-08-16**, `current_week_ending = 2026-08-16`
**anchor_date:** **2026-08-15** — INSP SitRep **N°093**, data for the reporting day of 15 August 2026 (`DRC_numerical_data_daily_metadata.json` `insp_fallback`: `post_url .../sitrep-n093-mvebdb-15-08-2026/`, `pdf_url .../SitRep_MVEBDB_093_15_08_2026.pdf`, values `4945 / 2325 / 1040`), corroborated by the INSP narrative in `spread_summary.json` (DRC country record, L678). Uganda shares the anchor date only nominally; its own dashboard is frozen at **2026-07-28** (see §6).
**Horizons:** +1 = 2026-08-23, +2 = 2026-08-30, +3 = 2026-09-06, +4 = 2026-09-13

**What this is.** A nowcast of *recoverable* reporting delay for the most recent occurrence week (cases by symptom-onset week, deaths by week of death). `unreported_this_week` = the fraction of that week's TRUE cases/deaths absent from the week-33 report as it stands at the anchor; `late_report_fraction` = the incremental fraction arriving as late reports in each of the next four weeks; `still_unreported_fraction_+4` = the residual, which is **the bridge to the separately-estimated permanent undercount**, not that estimate itself. This is **not** a four-week count forecast.

**Countries.** **DRC** is the only country with active/ongoing transmission: `spread_summary.json` DRC country record L675–676 gives `status: "active"`, `last_confirmed_case_date: 2026-08-15`; the outbreak now covers **six** provinces (Haut-Uélé, Ituri, North Kivu, South Kivu, Tshopo and **Bas Uélé**, newly affected 12 August), **55 of 151 health zones** and 246 of 3 104 health areas.
**Uganda is included as an explicitly conditional contingency, not as an affected country.** `spread_summary.json` Uganda country record L3054–3055 reads `status: "ended"`, `last_confirmed_case_date: 2026-06-21`; Uganda's MoH declared the outbreak over on **28 July 2026** and Africa CDC briefs **No. 74–83** (30 Jul → 8 Aug) retain Uganda's 20 cases / 2 deaths "only as historical continental totals … not included in DRC operational indicators". Uganda's expected TRUE week-33 cohort is ~0 and its rows are the completeness profile that **would** apply to a fresh undetected importation in that week (§6).
**Excluded as single imported / medevac-only cases with no local transmission:** France (physician evacuated 23 June) and the unnamed European destination of the aid worker medevaced 12 July (`spread_summary.json` DRC record; Africa CDC briefs 14–17 July).

---

## 1. Sources actually read for this run

| File | What was used |
|---|---|
| `data/processed/DRC_numerical_data_daily.csv` | Daily national cumulative series through the row dated **2026-08-15** (4 945 / 2 325 / 1 040); rows 2026-08-12/13/14 carry a **deaths↔recovered column swap** (see integrity note 2) |
| `data/processed/DRC_numerical_data_daily_metadata.json` | GitHub series `latest_date 2026-08-11 = 4 566` cases / `2 128` deaths / `918` recovered; `insp_fallback` for **2026-08-15** (SitRep N°093); gap-fallbacks for 2026-08-12 (N°090), 13 (N°091), 14 (N°092), 15 (N°093), and the mis-parsed 2026-08-06 row |
| `data/spread-summaries/spread_summary.json` | L606–668 `report_history` (INSP files through `2026-08-15_INSP_report.pdf`); **L678 DRC country record** — daily SitRep N°086–093 narratives for reporting days 8 → 15 August with cumulative and 24-hour figures, the Bas Uélé extension of 12 August, the Tshopo health-zone extension of 13 August, and the explicit **omitted-case footnote of 15 August**; L3044–3057 Uganda country record (`ended`) |
| `data/context-summaries/context_summary.json` | L3847 harmonisation / revision / internal-inconsistency history **through 15 August** (Ituri treatment-centre deaths "to be allocated": 84 → 98 → 130); L4441 contact follow-up day by day **through 15 August**; L4865 point-of-entry alert handling **through 15 August**; L6600 laboratory backlog, throughput and turnaround **through 11 August**; L12019 safe-burial and post-mortem-swab coverage **through 15 August**; L16630 INSP/WHO trajectory assessments including the **14 August** indicator statement; L20726 Africa CDC **10 August** contact-identification denominator; L20874 Bas-Uele transmitting no surveillance data; L20906/L20945/L20979 mid-August security, insecurity and stockout entries |
| `data/npi-summaries/npi_summary.json` | L523 alert volumes, verification rates and suspected-case investigation rates for every reporting day **3 → 15 August** |
| `data/web_research/other_findings_summary.json` | L208 WHO reported-vs-true multiplier ("more than double"; "two to four times"); L173 contact-tracing coverage discrepancies **through 15 August**; L693 WHO-vs-government cumulative discrepancies **through 17 August**, including **AP/ABC/NBC 17 August citing WHO for a record weekly total of 579 cases and 304 deaths in the previous week** and a 24-hour increment of 101 cases / 33 deaths |
| `data/web_research/effectiveness_summary.json` | L284 waits >4 days for some test results, patients leaving before diagnosis, MSF "hundreds of samples awaiting analysis"; L1032 community-death share (63 % two weeks to 30 Jul, **67 %** week to 7 Aug, Ituri 74 % on 6 Aug); **L1820 mid-August pay strike closing the Kasenyi (from 12 Aug) and Nizi (from 13 Aug) treatment centres**; L1875 **mass antimalarial distribution launched 14 August** in Bunia/Nyakunde/Mongbwalu/Rwampara to strip malaria fevers out of the suspect pool |
| `data/web_research/acceptance_summary.json` | L908 near-daily assaults on responders and arson in Butembo (Radio Okapi **12 August**), young people handling bodies (Reporter.cd 11 Aug), Bishop's appeal against families retrieving bodies (Radio Okapi **16 August**); L1416 localised improvement in surveillance-team cooperation at Nizi (AP, 15 Aug) alongside the Nizi CTE closure |
| `data/web_research/flexible_summary.json` | L416 "detection ceiling" preprint; L935 epiforecasts nowcast (described; no numeric ascertainment); L2305 **Preprints.org 3 August: laboratory indicators reconstructed from only 68 of 77 expected daily sitreps through 30 July**, identical WHO positivity statements carried forward in reports 12/19/26 July; L2835 medRxiv **12 August** back-calculation (transmission onset 19 April, 16 days before the WHO alert; ascertainment-lag interpretation of the 21 May confirmed-vs-suspected fatality gap) |
| `data/processed/uganda/numerical_data_uganda_metadata.json` | `dashboard_as_of_date: 2026-07-28`, `dashboard_updated_relative: "Updated 21 days ago"`, 20 cases, 2 482 tested |
| `data/processed/uganda/numerical_data_uganda_numerical_values.csv` | Rows for 2026-07-21 and 2026-07-28 byte-identical (20 cases, 2 deaths, 0 contacts, 604 alerts / 594 verified, 2 482 tested, 5 465 screened) |
| `data/raw/bdbv2026_mobility_data/README_bdbv2026_mobility_data.md` | Reviewed in full; manifest `checked_at 2026-07-27T00:18:32Z`, **unchanged since the last three runs and carrying no reporting-timeliness signal** (IDP ends 2025-12-22, Flowminder OD is a Mar/Apr 2026 monthly snapshot, short-trip annexes stop 2026-05-24, PoE volumes are undated static means). Used only for *why* delay is long in border/mining zones — weekly PoE passengers into Uganda: Kamango/Busunga 9 158, Mutwanga/Mpondwe 7 326, Mahagi/Goli 4 150, Aru/Vurra 3 964, Ariwara/Odramacaku 3 137, Boga/Ntoroko 1 846, Binza/Busanza 919 → **30 500/week**; never used to quantify delay |
| `reasoning/2026-08-11_future-underreporting.md`, `forecasts/future_underreporting/2026-08-11.csv` | Prior companion, read as a prior and explicitly revised (§5) |

**Three data-integrity notes that matter for the arithmetic.**
1. **The daily CSV is off by one day and misses one reporting day around 7–9 August.** The row dated `2026-08-08` carries 4 209 / 1 916, which the INSP narrative attributes to **SitRep N°085, reporting day 7 August**; SitRep N°086 (8 August, **4 294 / 1 960**) has no row at all; and from `2026-08-09` (4 381 = SitRep N°087, reporting day 9 August) the CSV dates again coincide with reporting days. All weekly arithmetic below therefore uses the **INSP sitrep values keyed to reporting day** from `spread_summary.json` L678, not the CSV labels — WHO/INSP over the scraper.
2. **The CSV rows for 12, 13 and 14 August have deaths and recovered swapped.** They read deaths = 634 / 749 / 777 and recovered = 2 184 / 2 214 / 2 272, whereas SitReps N°090–092 give cumulative **deaths** of 2 184 / 2 214 / 2 272 (monotone and bracketed by 2 128 on 11 August and 2 325 on 15 August). The sitrep values are used.
3. **The `2026-08-06` row (cases = 5, deaths = 53, recovered = 3, suspected = 4, isolation = 2) remains a parse artefact**, the "5" and "53" being the province and health-zone counts of SitRep N°084. Discarded, as in the previous run.

---

## 2. Choice of current week, and the truncation evidence

**Week arithmetic.** 2026-01-01 is a Thursday, so ISO week 1 of 2026 runs Mon 2025-12-29 → Sun 2026-01-04 and week *n* starts 2025-12-29 + 7(n−1). Days from 2025-12-29 to 2026-08-10 = 2 (to 31 Dec) + 31 + 28 + 31 + 30 + 31 + 30 + 31 (Jan…Jul) + 10 = 224 = **32 × 7 exactly**, so **2026-08-10 is the Monday that opens week 33** and **2026-08-16 is its Sunday**. 2026-08-15 is therefore a **Saturday** and 2026-08-18 a **Tuesday**. This is the same convention used on 2026-08-11 (week 32, ending 9 Aug) and 2026-08-04 (week 31, ending 2 Aug): the cohort is the most recent **completed** occurrence week.

**The anchor covers 6 of the cohort week's 7 days.** Reports exist for reporting days Mon 10 (N°088), Tue 11 (N°089), Wed 12 (N°090), Thu 13 (N°091), Fri 14 (N°092) and Sat 15 August (N°093). **Sunday 16 August has no report at all** in this repo. One of the seven occurrence days of the cohort week therefore contributes **structurally zero** to the horizon-0 report: the anchor precedes it. This is a material improvement on last run's geometry (5 of 7) and is the single largest driver of the downward revision of `unreported_this_week`.

**The publication lag is confirmed externally.** AP copy carried by ABC News and NBC News on **17 August** still reports "a 24-hour increment of 101 new cases and 33 deaths" attributed to Congolese government data (`other_findings_summary.json` L693) — that is SitRep N°093's own 15 August pair (101 new cases; 33 confirmed community deaths). Two days after the anchor, the newest public national figure is still the 15 August one. Nothing for 16 or 17 August exists in this repo or in the press it summarises.

**No authoritative weekly source covers week 33.** WHO's weekly external situation report series in `spread_summary.json` stops at **report 12, data as of 2 August**. The only trace of a later WHO weekly is second-hand: AP on 17 August cites WHO for "a record weekly total of **579 cases and 304 deaths** in the previous week" — exactly the week-32 (3–9 Aug) increment computed in §3.1 (4 381 − 3 802 = 579; 2 011 − 1 707 = 304). So the authoritative weekly layer reaches only week **32**; week 33 is right-truncated in its entirety, and WHO's standing practice of shading the most recent epidemiological week of its onset curve as incomplete (`context_summary.json` L3847) applies to it a fortiori.

**Named week-33 items still missing or unreconciled** (all from `context_summary.json` L3847, L20874, and `npi_summary.json` L523):
* **Bas Uélé became the sixth affected province on 12 August (Buta health zone) and has transmitted no surveillance data since.** Its alert indicators are carried as "not available" on 12, 13 and 14 August, "so the province's epidemiological picture cannot be monitored from the outset of its involvement".
* **Tshopo stopped reporting alerts on 14 and 15 August** and "remained non-reporting" on 15 August; its point-of-entry data on 13 August still carried the date of 12 August.
* Alerts were recorded in "the six provinces that reported" on 12 August while the alert table lists only five; on 13 and 14 August only **five** and **four** provinces reported respectively; on 15 August again **four**.
* **Ituri treatment-centre deaths awaiting allocation by health zone grew from 84 (12 Aug) to 98 (13 Aug) to 130 (15 Aug)** — a 55 % increase in three days in a pool that is counted nationally but not yet attributed.
* **A confirmed case from Makiso-Kisangani (Tshopo) registered on 14 August was omitted from SitRep N°092's cumulative and added on 15 August** — the only directly measured backfill event of the week (1 case, 0.98 % of that day's cumulative advance of 102).
* **Haut-Uélé transmitted no consolidated contact data on 15 August** because four of its health zones did not report; its follow-up was 61.6 % (14 Aug) and 61.8 % (15 Aug), which INSP attributes to "insufficient internal completeness".
* **The silent health zones of Damas and Kambala were relaunched for regular data reporting on 14 August** — a catch-up that will surface older material in +1/+2.
* An independent reconstruction found only **68 of 77 expected daily national sitreps** retrievable through 30 July (`flexible_summary.json` L2305) — ~12 % missingness in the daily stream itself.

---

## 3. Arithmetic — how big is the delayed stream? (DRC)

### 3.1 Weekly report-date increments (weeks end Sunday; INSP sitrep values by reporting day)

| Epi week | Dates | Cum. cases at week end | Δ cases | Cum. deaths | Δ deaths |
|---|---|---|---|---|---|
| 30 | 20–26 Jul | 3 262 | **839** | 1 437 | **470** |
| 31 | 27 Jul–2 Aug | 3 802 | 540 | 1 707 | 270 |
| 32 | 3–9 Aug | 4 381 | **579** | 2 011 | **304** |
| **33** | **10–16 Aug** | **4 945 (as of Sat 15 Aug)** | **564 in 6 of 7 days** | **2 325** | **314 in 6 of 7 days** |

Week 32 day by day (SitReps N°081–087): +72, +99, +80, +67, +89, +85, +87 = **579** ✓ = 4 381 − 3 802. Deaths +44, +50, +49, +37, +29, +44, +51 = **304** ✓. Independently confirmed by WHO via AP (17 Aug): "579 cases and 304 deaths in the previous week".

Week 33 day by day (SitReps N°088–093, cumulative differences with the narrative 24-hour figure in brackets):

| Reporting day | Cum. cases | Δ cases | Cum. deaths | Δ deaths | Narrative note |
|---|---|---|---|---|---|
| Mon 10 Aug (N°088) | 4 449 | +68 | 2 061 | +50 | Haut-Uélé transmitted no data for the day |
| Tue 11 Aug (N°089) | 4 566 | +117 (narrative **118**) | 2 128 | +67 | highest daily confirmations of the outbreak |
| Wed 12 Aug (N°090) | 4 665 | +99 (narrative **100**) | 2 184 | +56 (narrative **53**) | **Bas Uélé newly affected**; Haut-Uélé cumulative harmonised with the provincial team |
| Thu 13 Aug (N°091) | 4 727 | +62 (62) | 2 214 | +30 (30) | Tshopo health zone newly affected (55 of 151) |
| Fri 14 Aug (N°092) | 4 843 | +116 (116) | 2 272 | +58 (58) | Bas-Uele and Tshopo alert data "not available" |
| Sat 15 Aug (N°093) | 4 945 | +102 (narrative **101** + 1 omitted case restored) | 2 325 | +53 (33 community + CTE) | no new health zone |

Sums: 68+117+99+62+116+102 = **564** = 4 945 − 4 381 ✓. 50+67+56+30+58+53 = **314** = 2 325 − 2 011 ✓.
Daily means: **94.0 cases/day** over the 6 observed days (week 32: 579/7 = 82.7) and **52.3 deaths/day** (week 32: 43.4). Scaling the 6 observed days to 7 at a flat rate gives a week-33 report-date increment of ≈ **658 cases and ≈ 366 deaths** — used only for the count context in §3.6, not for the fractions.

**Is the flat scaling of the missing Sunday defensible?** Week 32's Sat + Sun were 85 + 87 = 172 against a Mon–Fri mean of 407/5 = **81.4/day**, i.e. the weekend ran *above* the weekday rate; week 31's Sat + Sun were 74 + 58 = 132 against 81.6/day. There is no systematic weekend deficit, so flat scaling is neutral-to-conservative.

### 3.2 Batch component: a fourth consecutive week with essentially none

**Week 30 (measured by WHO, report 11).** "Of the 839 additional confirmed cases and 470 additional confirmed deaths reported since 19 July, **272 cases and 174 deaths were identified through retrospective data reconciliation (batch reporting)**" (`context_summary.json` L3847). Batch share 272/839 = **32.4 %** of cases, 174/470 = **37.0 %** of deaths.

**Week 31.** WHO report 12 attributes the lower proportional increases (16.6 % cases, 18.8 % deaths — verify: 540/3 262 = 16.55 % ✓, 270/1 437 = 18.79 % ✓) to "the **absence of the large retrospective data reconciliation** that had inflated the previous week's rise". Identified death backfill +31 of 270 = 11.5 %; case backfill −4 of 540 = −0.7 %.

**Week 32.** Prior run: identified batch ≈ 0 for cases, net −2 of 209 for deaths over its 5-day window.

**Week 33.** Scanning L3847 and L678 day by day for 10–15 August, the only traceable retrospective movements are:
* 11 Aug: cumulative +117 against a narrative 118 → **−1 case**.
* 12 Aug: cumulative +99 against a narrative 100 → **−1 case**; cumulative deaths +56 against a narrative 53 → **+3 deaths**, coinciding with the note that "the cumulative figures of Haut-Uele have been harmonised with the provincial management team".
* 15 Aug: **+1 case** restored (the Makiso-Kisangani case omitted from SitRep N°092).
* No provincial database integration, no "harmonised database" footnote of the 22 July kind, no batch-reporting statement anywhere in 10–15 August.

**Identified batch share of the week-33 increment: cases −1/564 = −0.18 %; deaths +3/314 = +0.96 %.** Combining weeks 30–33: cases 272/(839+540+579+564) = 272/2 522 = **10.8 %**; deaths (174+31−2+3)/(470+270+304+314) = 206/1 358 = **15.2 %**; ratio deaths:cases = **1.41**, unchanged across three runs. Deaths still backfill about 1.4× as much as cases.

**The expected harmonisation lump did not arrive.** The three large events fell on 16 June (+1 case / +25 deaths as backlog), the reporting period to 5 July (77 unallocated cases and 10 deaths retrospectively reallocated) and 22 July (+272 / +174 from the integration of the harmonised Ituri and North Kivu databases) — intervals of 19 and 17 days. The prior run projected the next lump for **8–12 August**; weeks 32 and 33 both passed without one (22 July + 24 days = 15 August, still nothing). Two readings are possible and I split the difference: either harmonisation has been absorbed into the routine daily flow (which would shorten the tail), or the reconciliation engine is falling behind and the lump is overdue. The direct evidence favours the second in part: **Ituri treatment-centre deaths awaiting health-zone allocation rose 84 → 98 → 130 between 12 and 15 August**, and two provinces plus (until 14 August) two Ituri health zones were not transmitting at all. Accordingly §3.4 applies a **smaller** lump shift than last run (0.035 for cases, 0.030 for deaths, against 0.05/0.04).

### 3.3 Onset → national-report lag: the pipeline, stage by stage, for week 33

**Front end (alert → verification → investigation), `npi_summary.json` L523.** National alerts recorded and % verified within 24 h:
10 Aug 1 605 → 1 488 = **92.7 %** (four provinces transmitting), 389 validated as suspected (26.1 %); 11 Aug 1 542 → 1 423 = **92.2 %** (five provinces), 324 validated, all investigated; 12 Aug 1 531 → 1 388 = **90.7 %** (six provinces), 328 validated (23.6 %), 286 investigated (87.2 %); 13 Aug 1 679 → 1 630 = **97.1 %** (five provinces), 330 validated (20.2 %), 312 investigated (94.5 %); 14 Aug 1 699 → 1 549 = **91.2 %** (four provinces), 403 validated (26.0 %), 334 investigated (82.9 %); 15 Aug 1 730 → 1 575 = **91.0 %** (four provinces), 380 validated (24.1 %), 306 investigated (80.5 %), 263 transferred (85.9 %).
* **Week-33 mean verification = (92.7 + 92.2 + 90.7 + 97.1 + 91.2 + 91.0)/6 = 554.9/6 = 92.5 %**, against the week-32 mean of **83.0 %** computed last run — a **9.5-point improvement**, the clearest speed gain of the week.
* But the *downstream* step is now the bottleneck and it is deteriorating within the week: investigation of validated suspected cases ran 87.2 → 94.5 → 82.9 → **80.5 %** across 12–15 August; over those four days (286+312+334+306)/(328+330+403+380) = 1 238/1 441 = **85.9 %**.
* Alert volume itself is rising (1 531 → 1 730 over 12–15 Aug) on a **shrinking** reporting base (six provinces → four), so the verification percentage is computed over fewer provinces at the end of the week than at its start.

**Contacts, `context_summary.json` L4441.** National follow-up: 82.7 % (10 Aug, 13 951/16 862), 82.4 % (11 Aug, 17 085/20 728, North Kivu 60.7 %), 84.2 % (12 Aug, 17 460/20 740), 82.6 % (13 Aug, 18 113/21 926), 83.2 % (14 Aug, 13 987/16 802), **85.3 %** (15 Aug, 20 791/24 383; Ituri 89.8 %, Tshopo 100 %, North Kivu 79.0 %, Haut-Uélé 61.8 % with four zones not reporting). Week-33 mean = (82.7+82.4+84.2+82.6+83.2+85.3)/6 = 500.4/6 = **83.4 %**, against week 32's (78.4+75.3+77.7+83.7+83.4+84.6+86.7)/7 = 569.8/7 = **81.4 %** — a 2-point gain, and the first day above the 85 % operational threshold on 15 August.
**But the denominator is the problem, not the rate.** Africa CDC on **10 August** (`context_summary.json` L20726) states that the 82.7 % figure "reflects only the proportion of the 16 862 currently listed contacts being followed and not the completeness of contact identification, which it expects to be between **78 000 and 118 000** contacts for the 1 958 cases reported in the previous three weeks; each confirmed case currently has about **eight** contacts listed, well below the target of 40 to 60 per case, so the actual contact-tracing rate is in the range of **12 to 18 %** of the expected". AP copy carried by ABC News on **15 August** again puts **60–70 % of new cases outside monitored contacts** (`other_findings_summary.json` L173). A case not on any contact list enters surveillance only through an alert or a death — the slow lanes.

**Middle (sample → result), `context_summary.json` L6600.** Nationally 400 samples analysed on 8 August for 85 confirmations (21.3 %), **405** on 9 August (87, 21.5 %), **376** on 10 August (78, 20.7 %; Ituri's 63 positives including 10 re-samples) and **516 on 11 August for 118 confirmations (22.9 %)** — the largest single-day throughput recorded in this repo, on the same day as the outbreak's highest confirmation count. Laboratory throughput for 12–15 August is **not summarised anywhere in the repo**, which is itself a reporting-completeness signal. Against the scale-up: INSP lists "incomplete reporting of laboratory results" in Haut-Uélé and Tshopo (which transmitted no data at all on 8 August) among its challenges; Haut-Uélé has **1 of 13** planned laboratories operational; STAT/AP (22 July) reports "waits of more than four days for some Ebola test results, with patients leaving facilities before being diagnosed" and MSF "hundreds of samples awaiting analysis" (`effectiveness_summary.json` L284); Africa CDC keeps "laboratory turnaround" among the capacities to be surged on 9 and 10 August; and the research pillar has been drafting a protocol specifically on the delay in returning laboratory results since 4 August.

**Death ascertainment, `context_summary.json` L12019.** Ituri post-mortem swabs against death alerts: **50 of 88 (56.8 %)** on 12 August, **40 of 77 (51.9 %)** on 13 August, **69 of 72 same-day alerts** on 14 August (69 of 95 including 23 carried over = 72.6 %). Combined over 12–14 August on same-day alerts, (50+40+69)/(88+77+72) = 159/237 = **67.1 %**, against week 32's (55+63+53+44)/(78+83+69+74) = 215/304 = **70.7 %** — essentially flat, slightly worse. Burials: Ituri 70/88 (79.5 %) on 12 Aug, 50/77 (65 %) on 13 Aug, 76 of 95 (80 %) on 14 Aug. North Kivu swabbed all 49 alerts on 12 August and 52 of 62 on 14 August, 37 of 51 on 15 August with two failures from community resistance at Beni and Kalunguta. Haut-Uélé left **two bodies in the community for want of sampling on 14 August** and one body was carried off unswabbed at Isiro on 15 August. Nationally **33 community deaths were confirmed by swab on 15 August (30 Ituri, 3 North Kivu)**.
**The community-death share fell.** INSP's daily splits for week 33: 28 of 53 (12 Aug), 14 of 30 (13 Aug), 38 of 58 (14 Aug), 33 of 53 (15 Aug) → **113/194 = 58.2 %**, against Africa CDC's **67 %** for the week to 7 August and 63 % for the two weeks to 30 July (`effectiveness_summary.json` L1032). More fatal cases are now dying inside treatment centres, i.e. they were detected alive. That **shortens the case delay distribution** even though it does little for the death distribution.

**Back end (result → national sitrep).** Same/next day for provinces that transmit — but Bas-Uele has never transmitted, Tshopo dropped out on 14–15 August, Haut-Uélé sent no consolidated contact data on 15 August, and only 68 of 77 expected daily sitreps through 30 July were retrievable at all. On top sits the DHIS2 cleaning/harmonisation drag whose backlog is visibly growing (130 unallocated Ituri CTE deaths on 15 August).

**Structural reasons the tail is long, some of them new this week.**
* **Two Ituri treatment centres stopped work inside the cohort week.** Radio Okapi (14 Aug) and AP/ABC News (15 Aug): Kasenyi suspended activities from **12 August** and Nizi from **13 August** over several months of unpaid bonuses, the Nizi centre "closed temporarily" (`effectiveness_summary.json` L1820). Ituri carries ~85 % of cumulative cases (84.8 % on 14 and 15 August).
* **Geographic expansion continued inside the cohort week**: Bas Uélé (Buta) became the sixth affected province on 12 August and Tshopo health zone the 55th affected zone on 13 August. WHO's standing caution is that first cases in newly reporting zones "may reflect previously undetected transmission rather than recent introduction".
* **Body handling by families before response teams arrive** is recurrent in Butembo: Reporter.cd (11 Aug) on young people handling bodies and coffins in Kyaghala and Mizebere; Radio Okapi (12 Aug) on near-daily assaults and four health facilities burned; the Bishop of Butembo-Beni's public appeal on **16 August** (`acceptance_summary.json` L908). A body buried by the family is never swabbed and its case is never confirmed.
* **Growing insecurity at Baego (Bafwasende, Tshopo) on 15 August**, and non-payment of police assigned to the Katwa and Kitatumba centres on 12–15 August (`context_summary.json` L20906, L20945).
* Pulling the other way: the **mass antimalarial distribution launched on 14 August** across Bunia, Nyakunde, Mongbwalu and Rwampara, explicitly intended to cut fever presentations so that "facilities can identify Ebola suspects more easily" (`effectiveness_summary.json` L1875) — too late to affect the cohort week, plausibly a +2/+3 accelerant; and the **relaunch of the silent Damas and Kambala health zones for regular reporting on 14 August**.

**Documentation completeness of the curve itself.** The last published figure remains that of **3 August**: the epidemic curve rested on only **3 066** confirmed cases with vital status and date of symptom onset against a cumulative of 3 874 → onset-date coverage **79.1 %**, demographic pyramids on 3 415 (**88.2 %**) (`context_summary.json` L3847). No mid-August update exists in the repo. A case that never receives an onset date never joins any onset week; that structural loss sits inside the +4 residual, not in the recoverable part.

**Direct measured onset→report interval anywhere in the repo:** Uganda's last case — onset 15 June, entered Uganda 19 June, isolated 20 June, **reported 21 June = 6 days** — and that was a border detection with <24 h turnaround. The only DRC-side quantification of detection lag is the medRxiv back-calculation of **12 August** (`flexible_summary.json` L2835), which puts transmission onset at 19 April against a WHO alert on 5 May (16 days) and laboratory confirmation on 14 May (25 days), and reads the 21 May confirmed-vs-suspected fatality gap (10.8 % vs 23.6 %, p = 0.008) as "evidence of ascertainment lag". That is an outbreak-origin statement, not a current weekly delay, and is used here only as corroboration that the pipeline is long.

### 3.4 The delay PMF actually used (DRC)

Onsets are taken as uniform over the 7 days of week 33 (Mon 10 Aug = day 1 … Sun 16 Aug = day 7). A case with onset on day *d* occurs on 9 Aug + *d*. It appears in the horizon-0 report iff its onset→national-report lag *L* ≤ (15 Aug − onset) = **6 − d** days; for **d = 7 this is negative**, so Sunday 16 August contributes exactly zero to horizon 0. Cumulative capture by the end of horizon week +k (cut-off 16 Aug + 7k) uses the window **7k + 7 − d**.

From the stage arithmetic above — onset → care-seeking or death ~3–4 d (with 58.2 % of the week's deaths still community deaths), alert → verification ~1 d (national **92.5 %** within 24 h, up from 83.0 %), validated suspect → investigation ~1–2 d and worsening (85.9 %, ending the week at 80.5 %), sample → result ~1–2 d at high and rising throughput (516 samples on 11 Aug) but with Haut-Uélé/Tshopo/Bas-Uele gaps, result → sitrep ~1 d for provinces that transmit — I shift the whole case CDF about **0.3 d earlier** than last run, to a median of **≈ 6.8 days** (last run's CDF implied 7.1 d):

F(0)=0.012, F(1)=0.042, F(2)=0.098, F(3)=0.175, F(4)=0.263, F(5)=0.350, F(6)=0.436, F(7)=0.514, F(8)=0.583, F(9)=0.642, F(10)=0.692, F(11)=0.732, F(12)=0.766, F(13)=0.795, F(14)=0.820, F(21)=0.910, F(28)=0.955, F(35)=0.975 (linear interpolation between anchors).
Median check: 0.5 falls between F(6)=0.436 and F(7)=0.514 → 6 + 0.064/0.078 = **6.82 d**.

* **horizon 0** = (1/7)[F(5)+F(4)+F(3)+F(2)+F(1)+F(0)+0] = (1/7)(0.350+0.263+0.175+0.098+0.042+0.012) = 0.940/7 = **0.1343**
* cumulative by +1 = (1/7)[F(13)+F(12)+F(11)+F(10)+F(9)+F(8)+F(7)] = (1/7)(0.795+0.766+0.732+0.692+0.642+0.583+0.514) = 4.724/7 = **0.6749** → incremental +1 = **0.5406**
* cumulative by +2 = (1/7)[F(20)…F(14)] = (1/7)(0.8971+0.8843+0.8714+0.8586+0.8457+0.8329+0.8200) = 6.010/7 = **0.8586** → incremental +2 = **0.1837**
* cumulative by +3 = (1/7)[F(27)…F(21)] = (1/7)(0.9486+0.9421+0.9357+0.9293+0.9229+0.9164+0.9100) = 6.505/7 = **0.9293** → incremental +3 = **0.0707**
* cumulative by +4 = (1/7)[F(34)…F(28)] = (1/7)(0.9721+0.9693+0.9664+0.9636+0.9607+0.9579+0.9550) = 6.745/7 = **0.9636** → incremental +4 = **0.0343**; beyond +4 = **0.0364**

**Calendar effect isolated.** With the same CDF and last run's 5-of-7-day anchor window the horizon-0 share would be (1/7)[F(4)+F(3)+F(2)+F(1)+F(0)] = 0.590/7 = **0.0843**; with a full 7-of-7 window it would be (1/7)[F(6)+…+F(0)] = 1.376/7 = **0.1966**. The single recovered reporting day (6/7 instead of 5/7) therefore raises on-time capture from 0.084 to **0.134**, an absolute gain of **0.050**, and is the largest single driver of the fall in `unreported_this_week` from 0.966 to 0.938. It is calendrical, not epidemiological.

Because the reconciliation engine is visibly behind (unallocated Ituri CTE deaths 84 → 130 in three days; Bas-Uele and Tshopo not transmitting; Damas and Kambala only relaunched on 14 August) but no harmonisation lump has actually landed for four weeks, I move a **smaller** mass than last run out of +1 into the later horizons: **0.035** → +2 (+0.020), +3 (+0.010), +4 (+0.005). PMF used, conditional on the case ever being reported:

**Cases (DRC): w = (0.134, 0.506, 0.204, 0.081, 0.039), beyond +4 = 0.036** (Σ = 1.000)

For deaths the same construction with a longer median (**≈ 8.1 d**, against last run's implied 8.3 d): retrospective attribution of deaths runs for weeks (Katwa +14, Haut-Uélé 30→34, nine North Kivu "earlier deaths attached retrospectively" in week 31, −2 in week 32, **+3 in week 33**); the pool of Ituri treatment-centre deaths awaiting allocation grew 84 → 130 inside the cohort week; the last published mortality pyramid covered only 58.1 % of deaths. Partially offsetting: "same-day co-reporting of cases and deaths was common" (medRxiv 30 July, `flexible_summary.json`), North Kivu swabbed 49 of 49 notified bodies on 12 August, and the community-death share fell to 58.2 %.
Deaths CDF: F(0)=0.016, F(1)=0.038, F(2)=0.076, F(3)=0.134, F(4)=0.206, F(5)=0.283, F(6)=0.359, F(7)=0.429, F(8)=0.494, F(9)=0.553, F(10)=0.603, F(11)=0.647, F(12)=0.686, F(13)=0.720, F(14)=0.750, F(21)=0.868, F(28)=0.925, F(35)=0.953. Median: 8 + 0.006/0.059 = **8.10 d**.
* horizon 0 = (1/7)(0.283+0.206+0.134+0.076+0.038+0.016) = 0.753/7 = **0.1076**
* cum +1 = 4.132/7 = **0.5903** → incr **0.4827**; cum +2 = 5.604/7 = **0.8006** → incr **0.2103**; cum +3 = 6.247/7 = **0.8924** → incr **0.0919**; cum +4 = 6.559/7 = **0.9370** → incr **0.0446**; tail **0.0630**
Shifting 0.030 out of +1 into +2 (+0.018), +3 (+0.008), +4 (+0.004) for the lumpiness of retrospective death attribution:

**Deaths (DRC): w = (0.108, 0.452, 0.228, 0.100, 0.049), beyond +4 = 0.063** (Σ = 1.000)

### 3.5 The eventually-reported fraction R (the bridge to permanent undercount)

`other_findings_summary.json` L208: Al Jazeera (25 July) reports the **WHO Director-General warning actual cases could be more than double** government figures; STAT/AP (22 July) reports **WHO estimating the true scale at two to four times** official figures. That brackets the ever-reported case fraction at R ≈ 0.25–0.50. **No newer multiplier appears anywhere in the repo**, including in the 14–18 August material.

I use **R_cases = 0.46**, a notch above last run's 0.45. Reasons to nudge up: national alert verification 83.0 % → **92.5 %**; contact follow-up 81.4 % → **83.4 %**, crossing the 85 % threshold on 15 August; the community-death share falling from 67 % to **58.2 %** (more cases reaching treatment centres alive, hence detected as cases); record laboratory throughput (516 samples on 11 August, four consecutive days at 376–516); the relaunch of the silent Damas and Kambala health zones on 14 August; the mass antimalarial campaign from 14 August aimed at making Ebola suspects easier to pick out. Reasons not to go further: contact **identification** is only **12–18 %** of the expected denominator and 60–70 % of new cases arise outside monitored contacts; a sixth province (Bas Uélé) joined the outbreak on 12 August and has never transmitted surveillance data; Tshopo dropped out on 14–15 August and Haut-Uélé's follow-up sits near 62 % with four zones silent; two Ituri treatment centres shut over unpaid staff on 12–13 August in the province holding ~85 % of cases; and families in Butembo are still retrieving and burying bodies before response teams arrive.

Deaths are more visible than cases (bodies, death alerts, post-mortem swabbing) but community deaths released unswabbed are permanently lost: **R_deaths = 0.63** (last run 0.62), the small increase reflecting the fall in the community-death share and North Kivu's 100 % swabbing of notified bodies on 12 August, tempered by Haut-Uélé leaving bodies unsampled on 14 and 15 August.

Consistency check via the CFR identity: reported cumulative CFR = 2 325/4 945 = **47.0 %**; implied true CFR = 47.0 % × R_c/R_d = 47.0 % × 0.46/0.63 = **34.3 %** — plausible for BDBV (2007 Uganda ≈ 25 %, 2012 DRC ≈ 36 %), whereas the reported 47.0 % (up from 25.5 % on 21 June) is inflated exactly as expected when the missed cases are the mild and surviving ones.

### 3.6 Mapping the PMF to the reported quantities

`unreported_this_week = 1 − R·w0`; `late_report_+k = R·w_k`; `still_unreported_+k = unreported − Σ_{j≤k} late_+j`; and identically `still_+4 = R·tail + (1−R)`.

**DRC cases (R = 0.46):**
on-time = 0.46 × 0.134 = 0.0616 ⇒ **unreported_this_week = 0.938**
late: +1 = 0.46×0.506 = **0.233**; +2 = 0.46×0.204 = **0.094**; +3 = 0.46×0.081 = **0.037**; +4 = 0.46×0.039 = **0.018** (Σ = 0.382)
still: +1 **0.705**, +2 **0.611**, +3 **0.574**, +4 **0.556**
cross-checks: R·tail + (1−R) = 0.46×0.036 + 0.54 = 0.0166 + 0.540 = **0.557** ≈ 0.556 ✓ (rounding); Σ late + still_+4 = 0.382 + 0.556 = **0.938** ✓

**DRC deaths (R = 0.63):**
on-time = 0.63 × 0.108 = 0.0680 ⇒ **unreported_this_week = 0.932**
late: +1 = **0.285**; +2 = **0.144**; +3 = **0.063**; +4 = **0.031** (Σ = 0.523)
still: +1 **0.647**, +2 **0.503**, +3 **0.440**, +4 **0.409**
cross-checks: 0.63×0.063 + 0.37 = 0.0397 + 0.370 = **0.410** ≈ 0.409 ✓; 0.523 + 0.409 = **0.932** ✓

### Implied counts (context only, not the deliverable)

For the count check I use the *full-week* weights (horizon-0 window 7 days rather than 6), because the observed weekly report-date increment is generated by a whole week of reporting: cases (0.197, 0.443, 0.204, 0.081, 0.039) tail 0.036; deaths (0.159, 0.401, 0.228, 0.100, 0.049) tail 0.063. With a geometric cohort E_v = E_33·g^(v−33), the report-date increment in week 33 equals E_33·Σ_k w_k g^(−k).

* **Cases.** Σ w_k g^(−k) = 0.964 at g = 1.00, 0.856 at g = 1.10 and 0.812 at g = 1.15. The observed week-32 → week-33 growth in report-date increments is 658/579 = **1.136**, so g ≈ 1.10–1.15 is the relevant range. Against a 7-day-scaled increment of 564 × 7/6 ≈ **658**, E_33 ≈ 658/0.856 ≈ **769** (g = 1.10) to 810 (g = 1.15), and 683 at g = 1.00. So the eventually-reported week-33 case cohort **E_33 ≈ 680–810, centre ≈ 780**. Of these, already in hand at the anchor ≈ 0.134 × 780 ≈ **105**; late arrivals ≈ **+1 395, +2 159, +3 63, +4 30** (Σ ≈ 647), with ≈ 28 after +4. Implied true week-33 cases ≈ 780/0.46 ≈ **1 700**, of which ≈ 0.556 × 1 700 ≈ **945** still missing after +4.
* **Deaths.** Σ w_k g^(−k) = 0.937 at g = 1.00 and 0.821 at g = 1.10. Against 314 × 7/6 ≈ **366**, E_33 ≈ 366/0.821 ≈ **446** (g = 1.10) and 391 at g = 1.00. So **E_33 ≈ 390–450, centre ≈ 420**. In hand ≈ 0.108 × 420 ≈ **45**; late ≈ **+1 190, +2 96, +3 42, +4 21** (Σ ≈ 349), with ≈ 26 after +4. Implied true week-33 deaths ≈ 420/0.63 ≈ **670**, residual after +4 ≈ 0.409 × 670 ≈ **274**.
* Sanity: implied true week-33 cohort CFR ≈ 670/1 700 = **39 %**, against the **34 %** from the cumulative CFR identity in §3.5. The two differ by about five points because the week-33 report-date CFR (366/658 = 55.6 %) is far above the cumulative 47.0 %; both lie inside the plausible BDBV range. **Treat all counts as order-of-magnitude; the deliverable is the fractions.**

### Interval construction

Bands are built from five internally coherent "pipeline-speed" scenarios, each a valid (R, w) pair whose weights sum to 1, spanning fast to slow:

| Scenario | R_cases | w (0,+1,+2,+3,+4) | tail | R_deaths | w (0,+1,+2,+3,+4) | tail |
|---|---|---|---|---|---|---|
| fast (hi90 on-time / lo90 still) | 0.60 | 0.185, 0.590, 0.145, 0.050, 0.015 | 0.015 | 0.78 | 0.155, 0.545, 0.180, 0.065, 0.030 | 0.025 |
| fast-50 | 0.53 | 0.158, 0.552, 0.180, 0.065, 0.025 | 0.020 | 0.70 | 0.131, 0.495, 0.207, 0.083, 0.040 | 0.044 |
| median | 0.46 | 0.134, 0.506, 0.204, 0.081, 0.039 | 0.036 | 0.63 | 0.108, 0.452, 0.228, 0.100, 0.049 | 0.063 |
| slow-50 | 0.39 | 0.112, 0.455, 0.230, 0.100, 0.052 | 0.051 | 0.56 | 0.090, 0.405, 0.250, 0.115, 0.058 | 0.082 |
| slow (lo90 on-time / hi90 still) | 0.27 | 0.090, 0.380, 0.290, 0.150, 0.070 | 0.020 | 0.45 | 0.070, 0.330, 0.300, 0.160, 0.085 | 0.055 |

`unreported_this_week` and `still_unreported_+k` bands are read straight off these scenarios, which guarantees `still_unreported` is non-increasing in k **at every quantile column**, not just at the median. `late_report_+k` bands are marginal products of the quantile ranges for R and for w_k separately (cases w1 90 % [0.34, 0.63], w2 [0.11, 0.32], w3 [0.040, 0.165], w4 [0.015, 0.080]; deaths w1 [0.30, 0.58], w2 [0.16, 0.32], w3 [0.055, 0.170], w4 [0.025, 0.090]), because the +1↔+3/+4 trade-off flips direction with pipeline speed and a scenario reading would collapse the +2 band artificially. **Each late-report row's band is therefore a marginal, not a joint scenario**, and `late` and `still` bands are anti-correlated by construction (a faster pipeline means larger `late` and smaller `still`). Coherence is enforced exactly on the rounded medians.

---

## 4. Results

**DRC — cases** (fractions of the week-33 true case cohort):
`unreported_this_week` **0.938** (50 % 0.916–0.956; 90 % 0.889–0.976)
late: +1 0.233, +2 0.094, +3 0.037, +4 0.018 · still: +1 0.705, +2 0.611, +3 0.574, **+4 0.556**

**DRC — deaths:**
`unreported_this_week` **0.932** (50 % 0.908–0.950; 90 % 0.879–0.969)
late: +1 0.285, +2 0.144, +3 0.063, +4 0.031 · still: +1 0.647, +2 0.503, +3 0.440, **+4 0.409**

**Uganda — cases (contingency):** `unreported_this_week` **0.901** (90 % 0.817–0.964); late +1 0.350, +2 0.153, +3 0.044, +4 0.017; still +4 **0.337**
**Uganda — deaths (contingency):** `unreported_this_week` **0.914** (90 % 0.838–0.970); late +1 0.327, +2 0.154, +3 0.051, +4 0.021; still +4 **0.361**

---

## 5. What changed against the 2026-08-11 prior, and why

| | prior (week 32, anchor 7 Aug, 5/7 days) | this run (week 33, anchor 15 Aug, 6/7 days) |
|---|---|---|
| DRC cases `unreported_this_week` | 0.966 | **0.938** |
| DRC deaths `unreported_this_week` | 0.961 | **0.932** |
| DRC cases in-week share w0 | 0.075 | **0.134** |
| DRC cases `still_+4` | 0.568 | **0.556** |
| DRC deaths `still_+4` | 0.422 | **0.409** |
| DRC cases R | 0.45 | **0.46** |
| DRC deaths R | 0.62 | **0.63** |
| case delay median | 7.1 d | **6.8 d** |

Traceable reasons for the downward revision of `unreported_this_week`:
1. **Anchor geometry.** The anchor covers **6 of 7** cohort days instead of 5 of 7. With an unchanged CDF this alone raises w0 from 0.084 to 0.134 (§3.4) — 0.050 of the 0.028 fall in `unreported`, i.e. more than the whole move, partly offset by the lump reallocation.
2. **The front end genuinely accelerated.** National alert verification within 24 h rose from a week-32 mean of **83.0 %** to **92.5 %**; national contact follow-up from 81.4 % to 83.4 %, exceeding the 85 % threshold on 15 August for the first time.
3. **Detection shifted back towards the living.** The community share of confirmed deaths fell from **67 %** (week to 7 Aug, Africa CDC DG) to **58.2 %** (113/194, 12–15 Aug INSP splits), which shortens the *case* delay distribution because fewer cases are first seen as corpses.
4. **Laboratory throughput is at record levels** — 400, 405, 376 and 516 samples analysed on 8–11 August, the last being the highest single-day figure in the repo and coinciding with the outbreak's highest daily confirmation count (118).
5. **R nudged up** 0.45 → 0.46 (cases) and 0.62 → 0.63 (deaths) for the same reasons, plus the relaunch of the silent Damas and Kambala health zones on 14 August.

Reasons the revision is not larger, and why `still_+4` moved only ~0.01:
* **Two provinces stopped transmitting inside the cohort week.** Bas Uélé (affected from 12 August) has never sent alert data; Tshopo sent none on 14 or 15 August; only four of six provinces reported alerts on three of the six days.
* **Investigation of validated suspected cases deteriorated within the week**, 94.5 % (13 Aug) → 82.9 % (14 Aug) → **80.5 %** (15 Aug), on a rising alert volume.
* **The reconciliation backlog is growing**: Ituri treatment-centre deaths awaiting health-zone allocation went 84 → 98 → **130** between 12 and 15 August.
* **Two Ituri treatment centres closed over unpaid staff** (Kasenyi 12 Aug, Nizi 13 Aug) in the province carrying ~85 % of cases.
* **Contact identification remains the binding constraint**: ~8 contacts per case against a 40–60 target, i.e. 12–18 % of the expected denominator (Africa CDC, 10 Aug), with 60–70 % of new cases still arising outside monitored contacts (AP, 15 Aug).
* Post-mortem swab coverage of Ituri death alerts was flat to slightly worse (70.7 % → 67.1 %).

Net effect: the missing mass fell by about 0.03 and shifted marginally earlier, but the level remains extreme because six of seven cohort days were only just observed and the *eventually-reported* fraction R is still bounded by WHO's unresolved 2×–4× statement.

---

## 6. Uganda — a contingency profile, not a measurement

**Status.** Outbreak declared over by Uganda's MoH on **28 July 2026**; `spread_summary.json` L3055 `status: "ended"`, last confirmed case 21 June 2026. Africa CDC briefs **No. 74–83** (30 July → 8 August) retain Uganda "only as a historical continental total … excluded from DRC operational indicators", and WHO's report 12 (data as of 2 Aug) records Kampala's date of last case as 21 June with the full **42 days elapsed**, all 831 contacts having completed follow-up.

**Week-33 data: there is none.** `numerical_data_uganda_metadata.json` gives `dashboard_as_of_date: 2026-07-28` and `dashboard_updated_relative: "Updated 21 days ago"` (it was "10 days ago" last run) — the public channel has published nothing for the entire cohort week and is now three weeks stale. The 21 July and 28 July snapshot rows are byte-identical (20 confirmed cases, 2 deaths, **0 contacts under follow-up**, 0 current admissions, 604 alerts / 594 verified = 98.3 %, **2 482 persons tested** — unchanged, so zero additional tests — 5 465 travellers screened); cumulative positivity 20/2 482 = **0.81 %**. Uganda's expected TRUE week-33 cohort is **<1 case**, and a ratio to a zero denominator is undefined.

**Accordingly the Uganda rows are a conditional profile:** the completeness that would apply *if* an undetected importation had occurred in Uganda during 10–16 August. They are **not** a claim that Uganda has current transmission.

**Delay PMF.** Built from Uganda's single measured interval (onset 15 June → reported 21 June = **6 days**, with active border screening), four operational laboratories with mobile units at Bwera and Arua keeping **turnaround under 24 h**, and 98.3 % alert verification — but lengthened to a median of **≈ 6.9 days** (cases) because the response has stood down further than last run: 0 contacts under follow-up, all 831 discharged, the dashboard now **21 days** stale. Convolving with the same 6-of-7-day anchor geometry: w0 = 1.023/7 = **0.146**, cum +1 = 4.728/7 = 0.675 → incr **0.529**, +2 **0.210**, +3 **0.065**, +4 **0.025**, tail **0.024**. Shifting 0.015 from +1 to +2 (a re-introduction would surface first through the Africa CDC/WHO channel, not the frozen dashboard): **cases w = (0.146, 0.515, 0.225, 0.065, 0.025), tail 0.024** — fast, front-loaded 1–2-week catch-up, the opposite shape from DRC's harmonisation drag. **Deaths w = (0.130, 0.495, 0.234, 0.077, 0.032), tail 0.032** (median ≈ 7.5 d): a fatal case would be confirmed with the death, but 1 of Uganda's 3 deaths in WHO's count is a *probable* death, so classification adds lag.

**R.** An importation would be highly visible (all suspected cases reclassified so only confirmed are reported; 2 482 tests for 20 cases), so **R_cases = 0.68** and **R_deaths = 0.66** — far above DRC's, but reduced from last run's 0.70/0.68 because the dashboard is now 21 days stale, the contact cohort has been fully discharged for over a month, and the residual risk group is cross-border truckers and informal crossers who may return to DRC before detection (and would then be counted as DRC, never Uganda), against weekly PoE volumes into Uganda of ≈ **30 500 passengers** and WHO's assessment that Uganda remains at high risk of reintroduction along the Ariwara–Aru–Mahagi corridor.

**Resulting values:** cases `unreported_this_week` = 1 − 0.68×0.146 = **0.901**; late +1 0.350, +2 0.153, +3 0.044, +4 0.017 (Σ 0.564); still +1 0.551, +2 0.398, +3 0.354, **+4 0.337** (check 0.68×0.024 + 0.32 = 0.336 ≈ 0.337 ✓). Deaths `unreported_this_week` = 1 − 0.66×0.130 = **0.914**; late +1 0.327, +2 0.154, +3 0.051, +4 0.021 (Σ 0.553); still +1 0.587, +2 0.433, +3 0.382, **+4 0.361** (check 0.66×0.032 + 0.34 = 0.361 ✓). Intervals are much wider than DRC's because the denominator is hypothetical and the post-declaration surveillance posture is untested. **Implied late counts ≈ 0 cases and 0 deaths.**

---

## 7. Uncertainties

* **The single missing anchor day is knowable and matters.** One of seven cohort days (Sunday 16 August) had no report at all when this was written. If the 16 August sitrep lands as normal, roughly 0.06 of the case cohort's on-time share reappears immediately and `unreported_this_week` should be read nearer 0.90 than 0.94. That is why `late_+1` is large: this is delay, not loss. Conversely, if it was never published (9 of 77 expected daily sitreps were already unretrievable through 30 July), the mass shifts into +1/+2.
* **R dominates the level of the residual.** The 90 % intervals on `unreported_this_week` (DRC cases 0.889–0.976) and above all on the +4 residual (0.409–0.735) are driven mainly by WHO's unresolved 2×–4× range; the 4× end gives on-time capture of ~0.034 and a residual near 0.74. No newer multiplier appeared in the 12–18 August material.
* **The harmonisation lump is now four weeks overdue, and its timing is the least certain part of the product.** The last large dump was 22 July; weeks 31, 32 and 33 each show an identified batch share of essentially zero, while the visible unreconciled pool grows (Ituri treatment-centre deaths awaiting allocation 84 → 130 in three days). If a lump lands in the +1 window, `late_+1` could be 0.05–0.10 larger and `late_+3/+4` correspondingly smaller, without changing `unreported_this_week`.
* **Two provinces are dark and one is new.** Bas Uélé joined the outbreak on 12 August and has transmitted no surveillance data since; Tshopo stopped reporting alerts on 14–15 August. Their week-33 occurrences enter the national count only when their reporting starts, which may be after +4 — this is the main mechanism pushing DRC mass beyond the four-week horizon.
* **Contradictory numbers inside the cohort week.** On 12 August the report claims alerts were recorded in six provinces while its table lists five; the same day's cumulative deaths advance by 56 against a narrative 53; on 11 and 12 August the cumulative case advance is one below the narrative figure; and on 15 August a 14 August case had to be restored to the cumulative. These are small in magnitude but show the report's internal state was not reconciled at publication.
* **No line-level onset data, and the last completeness figure is twelve days old.** Onset dates were missing for **20.9 %** of DRC confirmed cases at the last published count (3 066 of 3 874 on the curve on 3 August), and the mortality pyramid covered only 58.1 % of deaths; no mid-August update exists in the repo. The 6.8-day case median and 8.1-day death median are inferred from pipeline stages plus Uganda's single measured 6-day interval, not from an empirical delay distribution.
* **Confounders in both directions.** Testing scale-up (516 samples on 11 August) simultaneously accelerates catch-up *and* surfaces older backlog, so late reports at +1..+2 will mix true week-33 cases with pre-week-33 cases; the 14 August mass antimalarial campaign and the relaunch of the Damas and Kambala silent zones will do the same at +1..+3. Re-samplings inflate positives without adding cases (Ituri's 118 confirmations on 11 August include 21 re-samples on the laboratory side). Pulling the other way: the Kasenyi and Nizi treatment-centre closures over unpaid staff (12 and 13 August), near-daily assaults and arson in Butembo, families retrieving bodies before response teams arrive, and Haut-Uélé leaving bodies unsampled on 14 and 15 August.
* **A plateau that may not be one.** Week 33's 6-day run-rate (94.0 cases/day) is well above week 32's (82.7), so the cohort is still growing; the "detection ceiling" preprint (`flexible_summary.json` L416) nevertheless argues that a flat case count with a rising death-to-case ratio indicates saturated ascertainment rather than a turning point. If that reading applies here, `unreported_this_week` sits nearer the upper end of the interval.
* **Uganda's denominator.** With the outbreak declared over, the dashboard 21 days stale and an expected true cohort of ~0, the Uganda fractions are a contingency profile for a fresh importation, not a measurement.
* **Distinct from permanent undercount.** `still_unreported_+4` (DRC 0.556 cases / 0.409 deaths; Uganda 0.337 / 0.361) is the **handover point** to the separately-estimated permanent undercount, not itself that estimate. A thin tail (0.036 of eventually-reported cases, 0.063 of deaths) is expected to arrive *after* +4 in later harmonisations and is included inside the +4 residual. The medRxiv back-calculation of 12 August (transmission onset 19 April, 16 days before the WHO alert) and WHO's earlier restatement that the outbreak began in February 2026 with cases misattributed to malaria and typhoid belong to that permanent-undercount question and are used here only as evidence about the surveillance system's misclassification propensity — not to set any fraction in this file.
