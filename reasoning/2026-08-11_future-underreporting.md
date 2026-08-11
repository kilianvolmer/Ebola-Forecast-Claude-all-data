# Reporting-delay / backfill nowcast — 2026 Bundibugyo (BDBV) outbreak, DR Congo (+ Uganda contingency)

**forecast_date:** 2026-08-11 (from run context; no clock available)
**current reporting week (cohort assessed):** ISO/epi **week 32 = Mon 2026-08-03 → Sun 2026-08-09**, `current_week_ending = 2026-08-09`
**anchor_date:** **2026-08-07** — INSP SitRep **N°085**, data as of 7 August 2026 (`DRC_numerical_data_daily_metadata.json` `insp_fallback`: `post_url .../sitrep-n085-mvebdb-07-08-2026/`, `pdf_url .../SITREP_MVEBDB_085_070826_TK-2.pdf`), corroborated by Africa CDC executive situation brief **No. 82** for reporting date 7 August (`spread_summary.json` DRC record). Uganda shares the anchor via that same Africa CDC brief; Uganda's own dashboard is frozen at **2026-07-28** (see §6).
**Horizons:** +1 = 2026-08-16, +2 = 2026-08-23, +3 = 2026-08-30, +4 = 2026-09-06

**What this is.** A nowcast of *recoverable* reporting delay for the most recent occurrence week (cases by symptom-onset week, deaths by week of death). `unreported_this_week` = the fraction of that week's TRUE cases/deaths absent from the week-32 report as it stands at the anchor; `late_report_fraction` = the incremental fraction arriving as late reports in each of the next four weeks; `still_unreported_fraction_+4` = the residual, which is **the bridge to the separately-estimated permanent undercount**, not that estimate itself. This is **not** a four-week count forecast.

**Countries.** **DRC** is the only country with active/ongoing transmission: `spread_summary.json` DRC country record L620–621 gives `status: "active"`, `last_confirmed_case_date: 2026-08-07`; the outbreak now covers **53 of 140 health zones** and 246 of 3 104 health areas across five provinces.
**Uganda is included as an explicitly conditional contingency, not as an affected country.** `spread_summary.json` Uganda record L2834–2835 reads `status: "ended"`, `last_confirmed_case_date: 2026-06-21`; Uganda's MoH declared the outbreak over on **28 July 2026** and Africa CDC briefs **No. 74–82** (30 Jul → 7 Aug) retain Uganda's 20 cases / 2 deaths "only as historical cumulative totals … not included in DRC operational indicators". WHO's weekly report 12 (data as of 2 Aug) records Kampala's date of last case as 21 June with **42 days elapsed**. Uganda's expected TRUE week-32 cohort is therefore ~0 and its rows are the completeness profile that **would** apply to a fresh undetected importation in that week (§6).
**Excluded as single imported / medevac-only cases with no local transmission:** France (physician evacuated 23 June) and the unnamed European destination of the aid worker medevaced 12 July (`spread_summary.json` DRC record, Africa CDC briefs 14–17 July).

---

## 1. Sources actually read for this run

| File | What was used |
|---|---|
| `data/processed/DRC_numerical_data_daily.csv` | Daily national cumulative confirmed cases/deaths **2026-05-14 → 2026-08-08** (last row 4 209 / 1 916); contact-throughput column |
| `data/processed/DRC_numerical_data_daily_metadata.json` | Latest GitHub series point `2026-08-08 = 4 209` cases / `1 916` deaths; `insp_fallback` for **2026-08-07** (SitRep N°085, values `{}` — no grid parsed); gap-fallbacks for 2026-08-05 (SitRep N°083, contacts only) and 2026-08-06 (SitRep N°084, **mis-parsed**, see note) |
| `data/processed/uganda/numerical_data_uganda_metadata.json` | `dashboard_as_of_date: 2026-07-28`, `dashboard_updated_relative: "Updated 10 days ago"`, 20 cases, 2 482 tested |
| `data/processed/uganda/numerical_data_uganda_numerical_values.csv` | Rows for 2026-07-21 and 2026-07-28 **byte-identical** (20 cases, 2 deaths, 0 contacts, 0 admissions, 604 alerts / 594 verified, 2 482 tested, 5 465 screened) |
| `data/processed/uganda/numerical_data_uganda_cases.csv` | 0 new confirmed cases every day 2026-06-22 → 2026-07-28 |
| `data/context-summaries/context_summary.json` | L3707 harmonisation / revision / internal-inconsistency history **through 6 August**; L4246 contact follow-up **through 7 August**; L5726 alert-investigation timeliness **through 7 August**; L6260 laboratory backlog and turnaround **through 7 August**; L10366 post-mortem swabbing vs death alerts **through 7 August**; L11131 case-documentation completeness (onset / notification / mortality-pyramid denominators) |
| `data/spread-summaries/spread_summary.json` | L620–623 DRC record: SitRep N°081–085 daily notifications 3 → 7 August, WHO weekly report 12 (data as of 2 Aug), Africa CDC briefs No. 79–82; L2829–2837 Uganda record (`ended`) |
| `data/npi-summaries/npi_summary.json` | L478 alert volumes, new-vs-carried-over and %-investigated-within-24 h for 3 → 7 August |
| `data/web_research/other_findings_summary.json` | L159 WHO reported-vs-true multiplier ("more than double"; "two to four times"); L576 WHO-vs-government cumulative discrepancies through 10 August; L691 Africa CDC attributing the ~50 % weekly death-toll rise to an unconfirmed/unrecorded backlog; L1038 **WHO 10 August: outbreak began February 2026, early cases wrongly attributed to malaria and typhoid**; L1075 presidential crisis meeting 5 August |
| `data/web_research/effectiveness_summary.json` | L244 waits >4 days for some test results, patients leaving before diagnosis, MSF "hundreds of samples awaiting analysis"; L281 burial-supply shortages; L923 **Africa CDC DG (Health Policy Watch, 7 Aug): 67 % of the preceding week's deaths in communities**; Radio Okapi 7 Aug: Ituri 35 of 47 deaths in 24 h in the community (74 %) |
| `data/web_research/acceptance_summary.json` | L775 pregnant women avoiding facilities, still reported by AP/PBS on **10 August** |
| `data/web_research/flexible_summary.json` | L377 "detection ceiling" preprint; L1153 forecast-evaluation preprint (surveillance-maturity discontinuity 28 May); L1181 medRxiv 30 July — "same-day co-reporting of cases and deaths was common"; L2229 **Preprints.org 3 August: laboratory indicators reconstructed from only 68 of 77 expected daily sitreps through 30 July**, identical WHO positivity statements carried forward in reports 12/19/26 July; L896 epiforecasts nowcast (described; no numeric ascertainment given) |
| `data/raw/bdbv2026_mobility_data/README_bdbv2026_mobility_data.md` | Reviewed in full; manifest `checked_at 2026-07-27T00:18:32Z`, **unchanged since the prior run and carrying no reporting-timeliness signal** (IDP ends 2025-12-22, Flowminder OD is a Mar/Apr 2026 monthly snapshot, short-trip annexes stop 2026-05-24, PoE volumes are undated static means). Used only for *why* delay is long in border/mining zones — weekly PoE passengers into Uganda: Kamango/Busunga 9 158, Mutwanga/Mpondwe 7 326, Mahagi/Goli 4 150, Aru/Vurra 3 964, Ariwara/Odramacaku 3 137, Boga/Ntoroko 1 846, Binza/Busanza 919 → **30 500/week**; never used to quantify delay |
| `reasoning/2026-08-04_future-underreporting.md`, `forecasts/future_underreporting/2026-08-04.csv` | Prior companion, read as a prior and explicitly revised (§5) |

**Two data-integrity notes that matter for the arithmetic.**
1. **The CSV row dated `2026-08-06` is a parse artefact, not data.** Its values are `cases=5, deaths=53, recovered=3, suspected=4, isolation=2`. The authoritative SitRep N°084 for reporting day 6 August gives **4 120 cases / 1 887 deaths** across **five provinces** and **53 of 140 health zones** (`spread_summary.json` L623). The "5" and "53" are the province and health-zone counts. This row is discarded and the sitrep values used instead — WHO/INSP over the scraper.
2. **The CSV row dated `2026-08-08` carries the reporting day of 7 August.** Value 4 209 / 1 916 = SitRep N°085, whose own URL and filename are dated 07-08-2026, and Africa CDC brief No. 82 for reporting date 7 August. The `2026-08-08` label is a publication-date artefact of the GitHub series (`latest_date: "2026-08-08"`). Anchor is therefore **7 August**, not 8 August. `national_suspected_cases_under_investigation` remains a mislabelled contacts-seen column (14 673 on 5 Aug matches the contact table exactly) and is used only as a throughput indicator.

---

## 2. Choice of current week, and the truncation evidence

**Week arithmetic.** 2026-01-01 is a Thursday, so ISO week 1 of 2026 runs Mon 2025-12-29 → Sun 2026-01-04 and week *n* starts 2025-12-29 + 7(n−1). 2026-08-03 − 2025-12-29 = **217 days = 31 × 7 exactly**, so **2026-08-03 is the Monday that opens week 32** and 2026-08-09 is its Sunday. Day-of-year check: 2026-08-02 is day 214; (214−1) mod 7 = 3; Thursday + 3 = **Sunday** ✓. This also confirms week 31 = 27 Jul → 2 Aug, as used last run and as INSP's own curve label ("weeks 26 to 31") implies.

**The anchor covers only 5 of the cohort week's 7 days.** Reports exist for reporting days Mon 3, Tue 4, Wed 5, Thu 6 and Fri 7 August. **Saturday 8 and Sunday 9 August have no report at all** in this repo — no INSP sitrep, no Africa CDC brief, and the newest news figures retrieved (AP via PBS News and Al Jazeera, **10 August**, "about 4 200 cases and more than 1 900 deaths", `other_findings_summary.json` L576) are still the 7 August pair. Two of the seven occurrence days of the cohort week therefore contribute **structurally zero** to the horizon-0 report: the anchor precedes them. This is a material worsening of geometry against last run (7/7) and against the run before (6/7).

**INSP's own onset curve had not reached week 32 by the 4 August report.** `context_summary.json` L3707 records that every report on the data of 30, 31 July, 1, 2, **3 and 4 August** repeats that "the fluctuations of an epidemic curve showing sustained transmission over **weeks 26 to 31** must be interpreted with caution because of notification delays and the progressive consolidation of the data", and that on 3 August "the most recent period of the curve is explicitly flagged as potentially incomplete". The curve label had not yet rolled over to week 32 on data two days into week 32 — direct evidence that week-32 onsets were essentially absent from the report at that point.

**No authoritative weekly source has yet covered week 32.** WHO's weekly external situation report series stops at **report 12, data as of 2 August** (`spread_summary.json` L623). Report 13 (data as of 9 Aug) is not in the repo. The authoritative weekly layer is right-truncated for the *entire* cohort week. WHO report 12 itself "again shades the most recent epidemiological week of its curve as incomplete because of reporting delays".

**Named week-32 items still missing or unreconciled.**
* **Tshopo transmitted no alert data at all on 4 August and nothing whatever on 7 August**; it "returned no result at all" from its laboratory on 3, 4 and 7 August while receiving and unpacking 12 samples from Bas-Uele (L5726, L6260).
* **Haut-Uele presented no alert table dated 5 August**; its contact follow-up collapsed to **49.9 %** on 4 August (320 of 641) and **50.1 %** on 6–7 August; only **one of its 13 planned laboratories** is operational.
* Ituri's post-mortem-swab reporting covered only **13 of its 32 health zones (40.6 %)** on 3 August and **15 of 32 (46.8 %)** on 4 August (L10366).
* Five Ituri health zones (**Bambu, Damas, Kambala, Kilo, Lolwa**) had **no contact listed at all despite carrying cumulative cases** on 4 August (L4246).
* Africa CDC on **6 August** carried the contacts-under-follow-up figure over from the previous day "because the situation report provided no updated denominator", left health-worker/frontline cases unchanged at 154 "for want of an updated value", and stated that "these data require reconciliation" (L3707).
* INSP on **7 August** lists "incomplete reporting of laboratory results in some provinces — North Kivu, and Tshopo which transmitted no data at all" among its challenges as "limiting biological surveillance and the real-time monitoring of transmission" (L6260).
* An independent reconstruction found only **68 of 77 expected daily national sitreps** were retrievable through 30 July (`flexible_summary.json` L2229) — the daily stream itself has ~12 % missingness.

---

## 3. Arithmetic — how big is the delayed stream? (DRC)

### 3.1 Weekly report-date increments (weeks end Sunday; INSP sitrep values, preferred over the scraper)

| Epi week | Dates | Cum. cases at week end | Δ cases | Cum. deaths | Δ deaths |
|---|---|---|---|---|---|
| 27 | 29 Jun–5 Jul | 1 624 | 317 | 521 | 144 |
| 28 | 6–12 Jul | 1 963 | 339 | 719 | 198 |
| 29 | 13–19 Jul | 2 423 | 460 | 967 | 248 |
| 30 | 20–26 Jul | 3 262 | **839** | 1 437 | **470** |
| 31 | 27 Jul–2 Aug | 3 802 | **540** | 1 707 | **270** |
| **32** | **3–9 Aug** | **4 209 (as of Fri 7 Aug)** | **407 in 5 of 7 days** | **1 916** | **209 in 5 of 7 days** |

Week-32 day-by-day, reconstructed from `spread_summary.json` L623 (SitReps N°081–085) and cross-checked against the cumulative series:

| Reporting day | Cum. cases | Δ | Cum. deaths | Δ | INSP's stated new deaths |
|---|---|---|---|---|---|
| Mon 3 Aug (N°081) | 3 874 | +72 | 1 751 | +44 | 44 (30 community swab + 14 CTE) |
| Tue 4 Aug (N°082) | 3 973 | +99 | 1 801 | +50 | **52** stated; cumulative +50 after a **−2** North Kivu correction |
| Wed 5 Aug (N°083) | 4 053 | +80 | 1 850 | +49 | 49 (33 community swab); table shows 1 851 elsewhere |
| Thu 6 Aug (N°084) | 4 120 | +67 | 1 887 | +37 | **15** on the cover, **42** in the key messages |
| Fri 7 Aug (N°085) | 4 209 | +89 | 1 916 | +29 | 29 (21 new + 8 in CTE) |

Sums: 72+99+80+67+89 = **407** = 4 209 − 3 802 ✓. 44+50+49+37+29 = **209** = 1 916 − 1 707 ✓.
Daily means: **81.4 cases/day** (week 31: 540/7 = 77.1) and **41.8 deaths/day** (week 31: 38.6). Scaling the 5 observed days to 7 at a flat rate gives a week-32 report-date increment of ≈ **570 cases and ≈ 293 deaths** — used only for the count context in §3.6, not for the fractions. (No systematic weekend deficit is visible: week 31's Sat+Sun were 74+58 = 132 against a Mon–Fri mean of 81.6/day; week 30's Sat+Sun were 125+62 = 187 against 70.8/day ex-dump.)

### 3.2 Batch component: still near-zero for cases, and now near-zero for deaths too

**Week 30 (measured by WHO, report 11).** "Of the 839 additional confirmed cases and 470 additional confirmed deaths reported since 19 July, **272 cases and 174 deaths were identified through retrospective data reconciliation (batch reporting)**" (L3707). Batch share = 272/839 = **32.4 %** of cases, 174/470 = **37.0 %** of deaths; deaths:cases ratio **1.14**.

**Week 31.** WHO report 12 (data as of 2 Aug) "attributes the markedly lower proportional increases of the week (**16.6 %** in cumulative confirmed cases and **18.8 %** in confirmed deaths) to the **absence of the large retrospective data reconciliation** that had inflated the previous week's rise" (L3707) — WHO's own confirmation of last run's finding. Verify: 540/3 262 = 16.55 % ✓; 270/1 437 = 18.79 % ✓. Identified week-31 death backfill was +11 (27 Jul), +7 (30 Jul), +13 (2 Aug) = **31 of 270 = 11.5 %**; net case backfill **−4 of 540 = −0.7 %**.

**Week 32.** Scanning L3707 and L623 day by day for 3–7 August, the *only* traceable retrospective movements are corrections, all small and one of them downward:
* 4 Aug: **−2** deaths (North Kivu's provincial total had exceeded the sum of its health zones by two units on 3 Aug; corrected).
* 5 Aug: the report "compares the day's 80 confirmed cases with **85** the previous day where **99** had been published for that day" — a −14 narrative revision of 4 August's daily count that was *not* pushed through the cumulative.
* 6 Aug: the death count is internally inconsistent (15 on the cover, 42 in the key messages) against a cumulative advance of +37; no retrospective attribution is described.
* No provincial database integration, no "harmonised database" footnote, no batch-reporting statement anywhere in 3–7 August.

**So the identified batch share of the week-32 increment is ≈ 0 for cases and ≈ 0 for deaths (net −2 of 209 = −1.0 %).** Combining weeks 30–32: cases 272/(839+540+407) = 272/1 786 = **15.2 %**; deaths (174+31−2)/(470+270+209) = 203/949 = **21.4 %**; ratio deaths:cases = **1.41**, unchanged from last run. Deaths still backfill about 1.4× as much as cases, consistent with INSP's standing footnote since 25 May that "deaths among confirmed cases are underestimated because diagnostic confirmation is late".

**The next harmonisation lump is due right now.** The three large events fell on 16 June (+1 case / +25 deaths as backlog), the reporting period to 5 July (77 unallocated cases and 10 deaths retrospectively reallocated) and 22 July (+272 / +174 from the integration of the harmonised Ituri and North Kivu databases) — **intervals of 19 and 17 days**. 22 July + 17–21 d = **8–12 August**. That window straddles the two unobserved days of the cohort week and the first days of horizon +1, which is one reason the +1 mass below is large. Africa CDC, quoted by Al Jazeera on 30 July, still attributes the ~50 % week-on-week death rise to "a backlog of cases and deaths that had not yet been confirmed or recorded" (`other_findings_summary.json` L691) — cumulative check: deaths 1 033 (21 Jul) → 1 587 (30 Jul) = **+53.6 %** ✓ — so an unrecorded backlog is still explicitly acknowledged to exist.

### 3.3 Onset → national-report lag: the pipeline, stage by stage, for week 32

**Front end (onset → alert → investigation), `npi_summary.json` L478 / `context_summary.json` L5726.** National alerts managed and % investigated within 24 h:
3 Aug 1 290 (1 271 new + **19** carried over) → 1 062 = **82.3 %**; 4 Aug 1 335 (1 172 new + **163**) → 876 = **65.6 %** (narrative claims 71.2 %); 5 Aug 1 288 (1 281 + 7) → 1 158 = **90.3 %**; 6 Aug 1 141 → 1 070 verified = **93.8 %**; 7 Aug 1 318 recorded in the four provinces that reported, 443 (33.6 %) validated as suspected and only **305 (68.8 %) investigated**.
* week-32 national mean over the four days with a clean table figure = (82.3 + 65.6 + 90.3 + 93.8)/4 = 332.0/4 = **83.0 %**, against a week-31 mean of 84.4 % — flat to slightly worse.
* **The epicentre deteriorated sharply.** Ituri: 61.9 % (344/556) on 3 Aug, **49.0 %** (279/569) on 4 Aug, 76.9 % (352/458) on 5 Aug → mean = 187.8/3 = **62.6 %**, down **13.6 points** from the week-31 mean of 76.2 %. Ituri carries **87.9 % of the last 21 days' cases** (WHO report 12), so the national average understates the damage. Within Ituri on 3 August, Lita validated only **5.6 %** of its 36 alerts against Rwampara's 87.8 % of 77.
* INSP's **own challenge text on 6 August** describes surveillance performance as weak with "an **alert-investigation rate of 27.8 %** compromising early detection and the interruption of transmission chains", on the same day its indicator table shows 93.8 % verification — an unresolved 66-point internal contradiction sitting in the middle of the cohort week.
* Contact follow-up nevertheless improved: 78.4 % (3 Aug), 75.3 % (4 Aug), 77.7 % (5 Aug), **83.7 %** (6 Aug), **83.4 %** (7 Aug) — but on 7 August INSP restates the operational threshold as **85 %**, down from the 95 % used all outbreak (L4246): a target relaxation, not a performance gain.

**Middle (sample → result), `context_summary.json` L6260.** Ituri received 275 samples for 64 positives on 3 Aug (23.3 %), 251 received / 247 tested for 91 positives on 4 Aug (36.8 %), 297 for 70 on 5 Aug; nationally **360 samples analysed on 6 Aug for 67 confirmations** (Ituri positivity 20.8 %, 42/202) and **326 on 7 Aug for 89 confirmations** (overall 27.3 %). North Kivu tested 106 (3 Aug, 1 pending), 98 (4 Aug), 134 (5 Aug). South Kivu keeps **94 % of samples analysed within a day of collection** — the only explicit turnaround statistic in the repo — but with 5–16 examinations pending each day. Against this: Haut-Uele has **1 of 13** planned laboratories operational (solar commissioned 4 Aug); **Tshopo returned no result at all on 3, 4 and 7 August**; STAT/AP (22 July) reports "waits of more than four days for some Ebola test results, with patients leaving facilities before being diagnosed" and MSF describes "hundreds of samples awaiting analysis" (`effectiveness_summary.json` L244); WHO repeats in report 12 that laboratory operations "continue to face **delayed result reporting**, weak data integration and information-management systems". Most tellingly, on **4 August the research pillar began drafting a protocol specifically on the delay in returning laboratory results** (L6260) — the response itself treats result-return delay as an unresolved, unquantified problem.

**Death ascertainment — the one clear improvement, `context_summary.json` L10366.** Ituri performed **55 post-mortem swabs against 78 death alerts on 3 August (70.5 %)** and **63 against 83 on 4 August (75.9 %)** — combined **118/161 = 73.3 %**, against week 31's 94/170 = **55.3 %**. But the denominator is itself partial: only 40.6 % and 46.8 % of Ituri's 32 health zones reported those swabs. Burials continued to fail: Bambu, Nyankunde, Rwampara and Tchomia plus Kalunguta (NK) on 6 Aug; six burials not carried out in Ituri (Aru, Mangala, Mandima), one failure at Kitatumba CTE and one body taken away by the family at Isiro on 7 Aug. "Community resistance to safe and dignified burials and to post-mortem sampling, and insecurity targeting the teams", with the stated impact of "delayed confirmation, **under-estimation of cases** and the continuation of transmission chains around deaths", remains INSP's **first-ranked challenge** on every day of the cohort week.

**Back end (result → national sitrep).** Same/next day for provinces that transmit; but Tshopo transmitted nothing on 4 and 7 August, Haut-Uele had no alert table on 5 August, Africa CDC carried forward two indicators on 6 August for want of updated values, and only 68 of 77 expected daily sitreps through 30 July were retrievable at all (`flexible_summary.json` L2229). On top sits the DHIS2 cleaning/harmonisation drag that produced the 22 July dump.

**Structural reasons the tail is long, and getting longer for cases.**
* **Deaths are increasingly the point of detection.** Africa CDC's DG stated on **7 August** that **67 % of the preceding week's deaths occurred in communities rather than health facilities** (`effectiveness_summary.json` L923), up from the 63 % reported for the two weeks to 30 July; Radio Okapi on 7 August gives Ituri **35 of 47 deaths in 24 h in the community (74.5 %)**. INSP's own daily splits: 30 of 44 community deaths (3 Aug), 37 of 52 (4 Aug, 71.2 %), 33 of 49 (5 Aug). A case whose first contact with surveillance is a post-mortem swab has an onset→report lag equal to its whole clinical course, which lengthens the *case* delay distribution even as death swabbing gets faster.
* WHO AFRO (17 July): >80 % of new cases identified outside known contact lists; WHO (5 July): only 32.4 % of confirmed cases ever detected through contact follow-up.
* Contact follow-up gaps concentrate in the epicentre: 2 475 Ituri contacts not seen on 4 August, ~67 % of them in Mangala (846) and Bunia (810); North Kivu 318 lost to follow-up and 1 095 never seen; Haut-Uele at 49.9 %.
* Care avoidance is measurable in a non-Ebola metric and still being reported on **10 August**: maternal deaths in Ituri occurring outside health centres rose **9.1 % → 17.4 %** between the pre-outbreak baseline and 25 May–19 July; prenatal registrations at one clinic fell from ~60/month to ~10 (`acceptance_summary.json` L775).
* **Geographic expansion continued inside the cohort week**: Gombari (Haut-Uele) and Bafwasende (Tshopo) became affected on 5 August, both "linked to the Niania axis", taking the country from 51 to 53 health zones — an extension INSP itself calls "a geographic diffusion after several days of stability". WHO's standing caution (14 June) is that first cases in newly reporting zones "may reflect previously undetected transmission rather than recent introduction".
* **WHO now dates the outbreak's start to February 2026**, not the 15 May declaration, "based on genomic sequencing, with the WHO regional director for Africa saying some early cases were wrongly attributed to malaria and typhoid" (AP/PBS and Al Jazeera, **10 August**; `other_findings_summary.json` L1038). This is about the historical never-captured pool rather than this week's delay, but it is a direct statement that this surveillance system has misclassified Ebola as malaria at scale.

**Documentation completeness of the curve itself** (`context_summary.json` L3707, L11131). On the data of **3 August** the epidemic curve "rest[s] on only **3 066** confirmed cases with vital status and date of symptom onset recorded and the demographic pyramids on **3 415** cases with age and sex recorded" against a cumulative of 3 874 → onset-date coverage **3 066/3 874 = 79.1 %**, pyramid coverage **88.2 %**. Comparison with 27 July (2 567 / 2 931 / 2 837 / 864 of 3 360 cases and 1 487 deaths): onset coverage **76.4 % → 79.1 %** (+2.7 points), notification coverage 87.2 %, mortality pyramid **58.1 %** (no August update). So documentation is improving slowly while detection in the epicentre is not. A case that never receives an onset date never joins any onset week; that structural loss sits inside the +4 residual here, not in the recoverable part.

**Direct measured onset→report interval anywhere in the repo:** Uganda's last case — onset 15 June, entered Uganda 19 June, isolated 20 June, **reported 21 June = 6 days** — and that was a border detection with <24 h turnaround. DRC's pipeline is slower at every stage; the outbreak's own detection ran signal 5 May → notification 8 May → confirmation 14–15 May.

### 3.4 The delay PMF actually used (DRC)

Onsets are taken as uniform over the 7 days of week 32 (Mon 3 Aug = day 1 … Sun 9 Aug = day 7). A case with onset on day *d* occurs on 2 Aug + *d*. It appears in the horizon-0 report iff its onset→national-report lag *L* ≤ (7 Aug − onset) = **5 − d** days; note that for **d = 6 and d = 7 this is negative**, so those two days contribute exactly zero to horizon 0. Cumulative capture by the end of horizon week +k (cut-off 9 Aug + 7k) uses window **7k + 7 − d**.

From the stage arithmetic above — onset → care-seeking or death ~3–4 d (and increasingly *death*, at 67–74 % of deaths in the community), alert → investigation ~1–2 d (national 83.0 %, **Ituri only 62.6 %** within 24 h), sample → result ~1–2 d (SK 94 % within a day, Ituri proximity labs, but Haut-Uele/Tshopo far worse), result → sitrep ~1 d — I use a lag CDF conditional on eventual report with **median ≈ 8.1 days** for cases (slightly longer than last run's 8.0, because Ituri's front end deteriorated and community-death detection rose):

F(0)=0.010, F(1)=0.035, F(2)=0.085, F(3)=0.155, F(4)=0.240, F(5)=0.325, F(6)=0.410, F(7)=0.490, F(8)=0.560, F(9)=0.620, F(10)=0.670, F(11)=0.710, F(12)=0.745, F(13)=0.775, F(14)=0.800, F(21)=0.900, F(28)=0.950, F(35)=0.972 (linear interpolation between anchors).

* **horizon 0** = (1/7)[F(4)+F(3)+F(2)+F(1)+F(0)+0+0] = (1/7)(0.240+0.155+0.085+0.035+0.010) = 0.525/7 = **0.0750**
* cumulative by +1 = (1/7)[F(13)+F(12)+F(11)+F(10)+F(9)+F(8)+F(7)] = (1/7)(0.775+0.745+0.710+0.670+0.620+0.560+0.490) = 4.570/7 = **0.6529** → incremental +1 = **0.5779**
* cumulative by +2 = (1/7)[F(20)…F(14)] = (1/7)(0.8857+0.8714+0.8571+0.8429+0.8286+0.8143+0.800) = 5.900/7 = **0.8429** → incremental +2 = **0.1900**
* cumulative by +3 = (1/7)[F(27)…F(21)] = (1/7)(0.9429+0.9357+0.9286+0.9214+0.9143+0.9071+0.900) = 6.450/7 = **0.9214** → incremental +3 = **0.0785**
* cumulative by +4 = (1/7)[F(34)…F(28)] = (1/7)(0.9689+0.9657+0.9626+0.9594+0.9563+0.9531+0.950) = 6.716/7 = **0.9595** → incremental +4 = **0.0381**; beyond +4 = **0.0405**

**Calendar effect isolated.** With the same CDF but a 7-of-7-day window (last week's anchor geometry) the horizon-0 share would be (1/7)[F(6)+F(5)+F(4)+F(3)+F(2)+F(1)+F(0)] = 1.260/7 = **0.180**. The two missing reporting days therefore cut on-time capture from 0.180 to **0.075** — a **0.105 absolute (58 % relative) reduction**, and by far the largest single driver of the increase in `unreported_this_week` against last run. It is calendrical, not epidemiological.

Because the late stream still arrives in harmonisation lumps and the next one is due 8–12 August (§3.2) while the epicentre's front end has slowed, I move **0.05** of mass out of +1 into +2 (+0.030), +3 (+0.015) and +4 (+0.005). PMF used, conditional on the case ever being reported:

**Cases (DRC): w = (0.075, 0.528, 0.220, 0.094, 0.043), beyond +4 = 0.040** (Σ = 1.000)

For deaths the same construction with a longer median (**≈ 9.3 d**): the mortality pyramid documents only 58.1 % of deaths; retrospective attribution of deaths among already-confirmed cases runs for weeks (Katwa +14, Haut-Uele 30→34, nine NK "earlier deaths attached retrospectively" in week 31, a −2 NK correction in week 32); 67 % of the week's deaths were community deaths. Partially offsetting: "**same-day co-reporting of cases and deaths was common**" (medRxiv 30 July, `flexible_summary.json` L1181), and Ituri's same-day post-mortem swabbing rose to 73.3 %.
Deaths CDF: F(0)=0.015, F(1)=0.035, F(2)=0.070, F(3)=0.125, F(4)=0.195, F(5)=0.270, F(6)=0.345, F(7)=0.415, F(8)=0.480, F(9)=0.540, F(10)=0.590, F(11)=0.635, F(12)=0.675, F(13)=0.710, F(14)=0.740, F(21)=0.860, F(28)=0.920, F(35)=0.950.
* horizon 0 = (1/7)(0.195+0.125+0.070+0.035+0.015) = 0.440/7 = **0.0629**
* cum +1 = 4.045/7 = **0.5779** → incr **0.5150**; cum +2 = 5.540/7 = **0.7914** → incr **0.2135**; cum +3 = 6.200/7 = **0.8857** → incr **0.0943**; cum +4 = 6.530/7 = **0.9329** → incr **0.0472**; tail **0.0671**
Shifting 0.04 out of +1 into +2 (+0.025), +3 (+0.010), +4 (+0.005) for the lumpiness of retrospective death attribution:

**Deaths (DRC): w = (0.063, 0.475, 0.239, 0.104, 0.052), beyond +4 = 0.067** (Σ = 1.000)

### 3.5 The eventually-reported fraction R (the bridge to permanent undercount)

`other_findings_summary.json` L159: Al Jazeera (25 July) reports the **WHO Director-General warning actual cases could be more than double** government figures; STAT/AP (22 July) reports **WHO estimating the true scale at two to four times** official figures. That brackets the ever-reported case fraction at R ≈ 0.25–0.50. These remain the only reported-vs-true multipliers in the repo.

I use **R_cases = 0.45**, a notch below last run's 0.46. Reasons to hold near the optimistic end: part of the cumulative reported-vs-true gap is *not-yet-reported* rather than never-reported and must not be double-counted here; onset-date documentation improved to 79.1 %; laboratory throughput is high (360 samples on 6 Aug, 326 on 7 Aug); national contact follow-up reached its outbreak best at 83.7 %. Reasons to nudge down rather than up: Ituri's 24-h alert investigation fell to a **62.6 %** weekly mean with a 49.0 % day; the community-death share rose to **67 %**; two new health zones surfaced on 5 August, which usually means previously undetected transmission; five Ituri zones with cumulative cases still list zero contacts; Tshopo and Haut-Uele dropped out of the reporting on several cohort-week days; and WHO on 10 August dated the outbreak's start to February, saying early cases were misattributed to malaria and typhoid.

Deaths are more visible than cases (bodies, death alerts, post-mortem swabbing — Ituri's same-day swab rate up to 73.3 %) but community deaths released unswabbed are permanently lost, and 67 % of the week's deaths were community deaths: **R_deaths = 0.62** (unchanged).

Consistency check via the CFR identity: reported cumulative CFR = 1 916/4 209 = **45.5 %**; implied true CFR = 45.5 % × R_c/R_d = 45.5 % × 0.45/0.62 = **33.0 %** — a plausible BDBV CFR (2007 Uganda ≈ 25 %, 2012 DRC ≈ 36 %), whereas the reported 45.5 % (up from 25.5 % on 21 June) is inflated exactly as expected when the missed cases are the mild and surviving ones.

### 3.6 Mapping the PMF to the reported quantities

`unreported_this_week = 1 − R·w0`; `late_report_+k = R·w_k`; `still_unreported_+k = unreported − Σ_{j≤k} late_+j`; and identically `still_+4 = R·tail + (1−R)`.

**DRC cases (R = 0.45):**
on-time = 0.45 × 0.075 = 0.0338 ⇒ **unreported_this_week = 0.966**
late: +1 = 0.45×0.528 = **0.238**; +2 = 0.45×0.220 = **0.099**; +3 = 0.45×0.094 = **0.042**; +4 = 0.45×0.043 = **0.019** (Σ = 0.398)
still: +1 **0.728**, +2 **0.629**, +3 **0.587**, +4 **0.568**
cross-checks: R·tail + (1−R) = 0.45×0.040 + 0.55 = 0.018 + 0.550 = **0.568** ✓; Σ late + still_+4 = 0.398 + 0.568 = **0.966** ✓

**DRC deaths (R = 0.62):**
on-time = 0.62 × 0.063 = 0.0391 ⇒ **unreported_this_week = 0.961**
late: +1 = **0.295**; +2 = **0.148**; +3 = **0.064**; +4 = **0.032** (Σ = 0.539)
still: +1 **0.666**, +2 **0.518**, +3 **0.454**, +4 **0.422**
cross-checks: 0.62×0.067 + 0.38 = 0.0415 + 0.380 = **0.422** ✓; 0.539 + 0.422 = **0.961** ✓

### Implied counts (context only, not the deliverable)

For the count check I use the *full-week* weights (horizon-0 window 7 days rather than 5), because the observed weekly report-date increment is generated by a whole week of reporting: cases (0.180, 0.423, 0.220, 0.094, 0.043) tail 0.040; deaths (0.151, 0.427, 0.214, 0.094, 0.047) tail 0.067. With a geometric cohort E_v = E_32·g^(v−32), the report-date increment in week 32 equals E_32·Σ_k w_k g^(−k).

* **Cases.** Σ w_k g^(−k) = 0.871 at g = 1.10 and 0.820 at g = 1.15. Against a 7-day-scaled increment of 407 × 7/5 ≈ **570**, E_32 ≈ 570/0.871 ≈ **654** (g = 1.10) to 695 (g = 1.15), and 570 at g = 1.00. So the eventually-reported week-32 case cohort **E_32 ≈ 570–700, centre ≈ 640**. Of these, already in hand at the anchor ≈ 0.075 × 640 ≈ **48**; late arrivals ≈ **+1 338, +2 141, +3 60, +4 28** (Σ ≈ 567). Implied true week-32 cases ≈ 640/0.45 ≈ **1 420**, of which ≈ 0.568 × 1 420 ≈ **810** still missing after +4.
* **Deaths.** Σ w_k g^(−k) = 0.860 at g = 1.10. Against 209 × 7/5 ≈ **293**, E_32 ≈ 293/0.860 ≈ **340**; at g = 1.00, 293. So **E_32 ≈ 290–360, centre ≈ 320**. In hand ≈ 0.063 × 320 ≈ **20**; late ≈ **+1 152, +2 76, +3 33, +4 17** (Σ ≈ 278). Implied true week-32 deaths ≈ 320/0.62 ≈ **515**, residual after +4 ≈ 0.422 × 515 ≈ **217**.
* Sanity: implied true week-32 CFR ≈ 515/1 420 = **36 %** (33–37 % across the E ranges), against the 33.0 % from the CFR identity in §3.5 — consistent within the uncertainty. **Treat all counts as order-of-magnitude; the deliverable is the fractions.**

### Interval construction

Bands are built from five internally coherent "pipeline-speed" scenarios, each a valid (R, w) pair whose weights sum to 1, spanning fast to slow:

| Scenario | R_cases | w (0,+1,+2,+3,+4) | tail | R_deaths | w (0,+1,+2,+3,+4) | tail |
|---|---|---|---|---|---|---|
| fast (hi90 on-time / lo90 still) | 0.60 | 0.105, 0.630, 0.160, 0.060, 0.025 | 0.020 | 0.78 | 0.090, 0.560, 0.190, 0.075, 0.035 | 0.050 |
| fast-50 | 0.52 | 0.088, 0.575, 0.190, 0.077, 0.033 | 0.037 | 0.69 | 0.075, 0.520, 0.215, 0.090, 0.043 | 0.057 |
| median | 0.45 | 0.075, 0.528, 0.220, 0.094, 0.043 | 0.040 | 0.62 | 0.063, 0.475, 0.239, 0.104, 0.052 | 0.067 |
| slow-50 | 0.38 | 0.063, 0.470, 0.250, 0.113, 0.052 | 0.052 | 0.55 | 0.052, 0.425, 0.260, 0.118, 0.060 | 0.085 |
| slow (lo90 on-time / hi90 still) | 0.26 | 0.050, 0.380, 0.300, 0.150, 0.070 | 0.050 | 0.44 | 0.040, 0.340, 0.300, 0.155, 0.080 | 0.085 |

`unreported_this_week` and `still_unreported_+k` bands are read straight off these scenarios, which guarantees `still_unreported` is non-increasing in k **at every quantile column**, not just at the median. `late_report_+k` bands are marginal products of the quantile ranges for R and for w_k separately (cases w1 90 % [0.34, 0.66]; w2 [0.12, 0.34]; w3 [0.045, 0.17]; w4 [0.018, 0.085]; deaths w1 [0.30, 0.60]; w2 [0.16, 0.34]; w3 [0.060, 0.180]; w4 [0.028, 0.095]), because the +1↔+3/+4 trade-off flips direction with pipeline speed and a scenario reading would collapse the +2 band artificially. **Each row's band is therefore a marginal, not a joint scenario**, and `late` and `still` bands are anti-correlated by construction (a faster pipeline means larger `late` and smaller `still`). Coherence is enforced on the medians.

---

## 4. Results

**DRC — cases** (fractions of the week-32 true case cohort):
`unreported_this_week` **0.966** (50 % 0.954–0.976; 90 % 0.937–0.987)
late: +1 0.238, +2 0.099, +3 0.042, +4 0.019 · still: +1 0.728, +2 0.629, +3 0.587, **+4 0.568**

**DRC — deaths:**
`unreported_this_week` **0.961** (50 % 0.948–0.971; 90 % 0.930–0.982)
late: +1 0.295, +2 0.148, +3 0.064, +4 0.032 · still: +1 0.666, +2 0.518, +3 0.454, **+4 0.422**

**Uganda — cases (contingency):** `unreported_this_week` **0.932** (90 % 0.865–0.979); late +1 0.413, +2 0.139, +3 0.045, +4 0.018; still +4 **0.317**
**Uganda — deaths (contingency):** `unreported_this_week` **0.942** (90 % 0.881–0.982); late +1 0.372, +2 0.149, +3 0.053, +4 0.023; still +4 **0.345**

---

## 5. What changed against the 2026-08-04 prior, and why

| | prior (week 31, anchor 2 Aug, 7/7 days) | this run (week 32, anchor 7 Aug, 5/7 days) |
|---|---|---|
| DRC cases `unreported_this_week` | 0.908 | **0.966** |
| DRC deaths `unreported_this_week` | 0.888 | **0.961** |
| DRC cases in-week share w0 | 0.200 | **0.075** |
| DRC cases `still_+4` | 0.554 | **0.568** |
| DRC deaths `still_+4` | 0.411 | **0.422** |
| DRC cases R | 0.46 | **0.45** |
| DRC deaths R | 0.62 | 0.62 |

Traceable reasons for the sharp upward revision of `unreported_this_week`:
1. **Anchor geometry dominates.** The anchor covers **5 of 7** cohort days instead of 7 of 7. Two occurrence days lie *after* the anchor and contribute structurally zero. With an unchanged CDF this alone cuts w0 from 0.180 to 0.075 (§3.4). Nothing epidemiological is needed to explain most of the move — and it is the mirror image of last run's downward revision, which was driven by the opposite calendar shift.
2. **INSP's own curve confirms it.** The onset curve was still labelled "weeks 26 to 31" on the data of 3 and 4 August, i.e. week-32 onsets had barely entered the report.
3. **No weekly authoritative source covers week 32.** WHO's series stops at report 12, data as of 2 August.
4. **The epicentre's front end deteriorated.** Ituri's 24-h alert-investigation mean fell from 76.2 % (week 31) to **62.6 %** (week 32), with a 49.0 % day on 4 August, while Ituri carries 87.9 % of recent cases. National mean 84.4 % → 83.0 %.
5. **Detection is shifting further towards deaths.** Community deaths rose to **67 %** of the week's deaths (Africa CDC DG, 7 Aug) from 63 % (two weeks to 30 July), with Ituri at 74.5 % on 6 August — which lengthens the *case* delay distribution.
6. **R nudged down** 0.46 → 0.45 for cases for the same reasons, plus the 5 August extension to two new health zones and WHO's 10 August restatement of a February start with malaria/typhoid misattribution.

Reasons the revision is not larger, and why `still_+4` moved only ~0.01:
* **No fresh backlog dump surfaced in the cohort week** — identified batch share ≈ 0 for both metrics, and WHO explicitly attributes week 31's lower increases to the *absence* of reconciliation.
* **Death ascertainment improved materially**: Ituri same-day post-mortem swabbing 55.3 % → **73.3 %**.
* **Documentation improved**: onset-date coverage of the curve 76.4 % → **79.1 %**; national contact follow-up reached 83.7 %, its outbreak best.
* Laboratory throughput is high and South Kivu still analyses 94 % of samples within a day.
The net effect is that almost the whole increase sits in horizon 0 and in `late_+1` (0.198 → 0.238 for cases, 0.245 → 0.295 for deaths): the missing mass is **recoverable and will arrive fast**, mostly in the very next report, precisely because the two absent days are absent for calendar rather than surveillance reasons.

---

## 6. Uganda — a contingency profile, not a measurement

**Status.** Outbreak declared over by Uganda's MoH on **28 July 2026**; Africa CDC briefs No. 74–82 (30 July → 7 August) retain Uganda "only as historical cumulative totals for continental reporting … not included in DRC operational indicators", and WHO's report 12 records 42 days elapsed since the 21 June last confirmed case with all 831 contacts having completed follow-up and none under active monitoring. `spread_summary.json` L2835: `status: "ended"`.

**Week-32 data: there is none.** The dashboard's `dashboard_as_of_date` is **2026-07-28** and `dashboard_updated_relative` is "**Updated 10 days ago**" (it was "7 days ago" last run) — the public channel has published nothing for the entire cohort week and is now 10 days stale. The 21 July and 28 July snapshot rows are byte-identical (20 confirmed cases, 2 deaths, **0 contacts under follow-up**, 0 current admissions, 604 alerts / 594 verified = 98.3 %, **2 482 persons tested** — unchanged, so zero additional tests — 5 465 travellers screened); `numerical_data_uganda_cases.csv` shows 0 new confirmed cases every day from 22 June to 28 July. Cumulative positivity 20/2 482 = **0.81 %**. Uganda's expected TRUE week-32 cohort is **<1 case**, and a ratio to a zero denominator is undefined.

**Accordingly the Uganda rows are a conditional profile:** the completeness that would apply *if* an undetected importation had occurred in Uganda during 3–9 August. They are **not** a claim that Uganda has current transmission. The anchor used is Africa CDC brief No. 82 (7 August), the channel through which a re-introduction would in fact first appear, not the frozen dashboard.

**Delay PMF.** Built from Uganda's single measured interval (onset 15 June → reported 21 June = **6 days**, with active border screening), four operational laboratories with mobile units at Bwera and Arua keeping **turnaround under 24 h**, and 98.3 % alert verification — but lengthened to a **median ≈ 7.1 days** because the response has stood down: 0 contacts under follow-up (the channel that found several earlier cases no longer exists), all 831 contacts discharged, the dashboard frozen for 10 days, and residual public distrust recorded after the declaration. Convolving with the same 5-of-7-day anchor geometry: w0 = 0.680/7 = **0.097**, cum +1 = 4.953/7 = 0.708 → incr **0.611**, +2 **0.179**, +3 **0.064**, +4 **0.026**, tail **0.024**. Shifting 0.020 from +1 to +2 for the stood-down posture: **cases w = (0.097, 0.590, 0.199, 0.064, 0.026), tail 0.024** — fast, front-loaded 1–2-week catch-up, the opposite shape from DRC's harmonisation drag. **Deaths w = (0.086, 0.547, 0.219, 0.078, 0.034), tail 0.036** (median ≈ 8.2 d): a fatal case would be confirmed with the death, but 1 of Uganda's 3 deaths in WHO's count is a *probable* death, so classification adds lag.

**R.** An importation would be highly visible (all suspected cases reclassified so only confirmed are reported; 2 482 tests for 20 cases), so **R_cases = 0.70** and **R_deaths = 0.68** — far above DRC's, but reduced from last run's 0.72/0.70 because the dashboard is now 10 days stale, the contact cohort is fully discharged, and the residual risk group is cross-border truckers and informal crossers who may return to DRC before detection (and would then be counted as DRC, never Uganda), against weekly PoE volumes into Uganda of ≈ **30 500 passengers** and WHO's assessment that Uganda remains at high risk of reintroduction along the Ariwara–Aru–Mahagi corridor.

**Resulting values:** cases `unreported_this_week` = 1 − 0.70×0.097 = **0.932**; late +1 0.413, +2 0.139, +3 0.045, +4 0.018 (Σ 0.615); still +1 0.519, +2 0.380, +3 0.335, **+4 0.317** (check 0.70×0.024 + 0.30 = 0.317 ✓). Deaths `unreported_this_week` = 1 − 0.68×0.086 = **0.942**; late +1 0.372, +2 0.149, +3 0.053, +4 0.023 (Σ 0.597); still +1 0.570, +2 0.421, +3 0.368, **+4 0.345** (check 0.68×0.036 + 0.32 = 0.345 ✓). Intervals are much wider than DRC's because the denominator is hypothetical and the post-declaration surveillance posture is untested. **Implied late counts ≈ 0 cases and 0 deaths.**

---

## 7. Uncertainties

* **The anchor gap is the biggest single lever, and it is knowable.** Two of seven cohort days had no report at all when this was written. If the 8–9 August sitreps land as normal, roughly 0.10 of the case cohort's on-time share reappears immediately and `unreported_this_week` should be read nearer 0.90 than 0.97. That is exactly why `late_+1` is so large: this is delay, not loss. Conversely, if those two days were never published (9 of 77 expected daily sitreps were already unretrievable through 30 July, `flexible_summary.json` L2229), the mass shifts further into +1/+2.
* **R dominates the level of the residual.** The 90 % intervals on `unreported_this_week` (DRC cases 0.937–0.987) and above all on the +4 residual (0.412–0.753) are driven mainly by WHO's unresolved 2×–4× range; the 4× end gives on-time capture of ~0.013 and a residual near 0.75.
* **The +1..+4 split is the least certain part of the product.** Harmonisation is calendar-driven and lumpy: the three large events fell 19 and 17 days apart, so the next one plausibly lands 8–12 August (inside the anchor→+1 window) but could slip to +2, moving ~0.05–0.08 between `late_+1` and `late_+2..+4` without changing `unreported_this_week`.
* **Contradictory numbers inside the cohort week.** On 6 August INSP's table gives 93.8 % alert verification while its own challenge text gives a **27.8 %** investigation rate; the cover gives 15 new deaths and the key messages 42 against a cumulative advance of 37; on 5 August 1 850 and 1 851 deaths appear in the same report and the previous day's 99 confirmations are restated as 85. These are not rounding: they mean the report's internal state was not reconciled at publication, and any of them could resolve either way at +1.
* **No line-level onset data.** Onset dates are missing for **20.9 %** of DRC confirmed cases (3 066 of 3 874 on the curve on 3 Aug) and the mortality pyramid covered only **58.1 %** of deaths at its last published count, so the 8–9-day median lag is inferred from pipeline stages plus Uganda's single measured 6-day interval — not from an empirical delay distribution.
* **Confounders in both directions.** Testing scale-up (360 samples nationally on 6 Aug, 326 on 7 Aug) simultaneously accelerates catch-up *and* surfaces older backlog, so late reports at +1..+2 will mix true week-32 cases with pre-week-32 cases. Re-samplings inflate positives without adding cases (Ituri 46 re-samples on 5 Aug), and reclassification can move counts **down** (−2 deaths on 4 Aug; a −14 narrative revision of 4 August's case count on 5 Aug). Pulling the other way: Tshopo transmitted nothing on 4 and 7 August, Haut-Uele had no alert table on 5 August and follow-up near 50 %, five Ituri zones list no contacts despite cumulative cases, Ituri swab reporting covered under half its health zones, and burial-team insecurity remains INSP's first-ranked challenge every day.
* **A plateau that may not be one.** Week 32's 5-day run-rate (81.4 cases/day) is above week 31's (77.1), so the cohort is probably still growing; but a medRxiv preprint argues that a flat case count with a rising death-to-case ratio indicates a **"detection ceiling"** — saturated ascertainment — rather than a turning point (`flexible_summary.json` L377). If that reading is right, `unreported_this_week` sits nearer the upper end of the interval given here.
* **Uganda's denominator.** With the outbreak declared over (42 days elapsed) and an expected true cohort of ~0, the Uganda fractions are a contingency profile for a fresh importation, not a measurement.
* **Distinct from permanent undercount.** `still_unreported_+4` (DRC 0.568 cases / 0.422 deaths; Uganda 0.317 / 0.345) is the **handover point** to the separately-estimated permanent undercount, not itself that estimate. A thin tail (0.040 of eventually-reported cases, 0.067 of deaths) is expected to arrive *after* +4 in later harmonisations and is included inside the +4 residual. WHO's 10 August restatement that the outbreak began in February 2026, with early cases attributed to malaria and typhoid, belongs to that permanent-undercount question and is used here only as evidence about the surveillance system's misclassification propensity — not to set any fraction in this file.
