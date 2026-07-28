# Reporting-delay / backfill nowcast — 2026 Bundibugyo (BDBV) outbreak, DR Congo & Uganda

**forecast_date:** 2026-07-28 (from run context; no clock available)
**current reporting week (cohort assessed):** ISO/epi **week 30 = Mon 2026-07-20 → Sun 2026-07-26**, `current_week_ending = 2026-07-26`
**anchor_date:** **2026-07-25** for DRC (INSP SitRep N°72, data as of 25 July, published 26 July); **2026-07-21** for Uganda (MoH dashboard as-of date)
**Horizons:** +1 = 2026-08-02, +2 = 2026-08-09, +3 = 2026-08-16, +4 = 2026-08-23

**What this is.** A nowcast of *recoverable* reporting delay for the most recent occurrence week (cases defined by symptom-onset week, deaths by week of death). `unreported_this_week` = fraction of that week's TRUE cases/deaths absent from the week-30 report; `late_report_fraction` = incremental fraction arriving as late reports in each of the next four weeks; `still_unreported_fraction_+4` = the residual that is *the bridge to the separately-estimated permanent undercount*. This is **not** a four-week count forecast and **not** the permanent-undercount estimate.

**Countries included.** DRC (active, 48 of 140 health zones affected, cases notified through 25 July) and Uganda. In-repo evidence classifies **Uganda as `status: "silent"`** (`data/spread-summaries/spread_summary.json` L2379–2382: last confirmed case 21 June 2026; 42-day countdown opened 16 July 2026; no declaration of end of outbreak), so its numbers are a **contingency estimate conditional on any true week-30 cases existing** (see §5). **Excluded as single imported/medevac cases with no local transmission:** France (physician evacuated 23 June, discharged 4 July) and Germany (US humanitarian worker medevaced to Frankfurt, WHO data as of 12 July; `spread_summary.json` L9484–9492).

---

## 1. Sources actually read

| File | What was used |
|---|---|
| `data/processed/DRC_numerical_data_daily.csv` | Daily national cumulative confirmed cases/deaths, 2026-05-14 → 2026-07-25; daily validated-suspected and contacts columns |
| `data/processed/DRC_numerical_data_daily_metadata.json` | Latest INSP SitRep N°72 (25-07-2026), latest values 3200 cases / 1405 deaths; gap-fallback values for 21 & 24 July |
| `data/processed/uganda/numerical_data_uganda_metadata.json` | Uganda dashboard as-of **2026-07-21**, 20 cumulative confirmed cases, 2 482 persons tested |
| `data/processed/uganda/numerical_data_uganda_cases.csv` | Uganda daily new/cumulative confirmed cases 2026-05-15 → 2026-07-21 (0 new since 21 June) |
| `data/processed/uganda/numerical_data_uganda_numerical_values.csv` | Uganda 2026-07-21 snapshot: 604 alerts / 594 verified, 0 contacts under follow-up, 2 482 tested, 5 465 travellers screened |
| `data/context-summaries/context_summary.json` | `surveillance_data_quality` entries L3183–3187 (harmonisation/revision history incl. 22 July dump), L5376–5380 (lab backlog & turnaround), L7097–7101 (epi-curve completeness / onset & report-date availability), L9782–9786 (unallocated cases), L3931–3935 (PoE alert timeliness), L15587–15591 (cases outside contact chains), L15558–15562 (community deaths), L13909–13913 (weeks 25–30 curve), L9057–9061 (burial-team insecurity → "under-estimation of cases") |
| `data/spread-summaries/spread_summary.json` | DRC country record L500–508 (daily new-case/new-death notifications 20–25 July; 22 July harmonisation footnote); Uganda record L2374–2382; Germany L9484–9492 |
| `data/npi-summaries/npi_summary.json` | L413 alert volumes and %-investigated-within-24 h for 20–25 July; L950 contacts under follow-up 20–25 July |
| `data/web_research/other_findings_summary.json` | L81–87 WHO reported-vs-true burden multiplier ("more than double"; "two to four times"); L51–57 contact-tracing denominator discrepancy (~97 000 expected vs ~10 000 identified) |
| `data/raw/bdbv2026_mobility_data/README_bdbv2026_mobility_data.md` | Mobility layers reviewed; manifest `checked_at 2026-07-27`. **No reporting-timeliness signal**: IDP series ends 2025-12-22, Flowminder OD is a March/April 2026 monthly snapshot, short-trip annexes stop 2026-05-24, cross-border PoE volumes are static means. Used only to justify *why* delay is long in mining/border zones (Kamango/Busunga 9 158 and Mutwanga/Mpondwe 7 326 weekly PoE passengers), not to quantify delay. |
| `reasoning/` and `forecasts/` | Globbed: **empty** — first run, no prior companion file. |

---

## 2. Choice of current week and the truncation evidence

`2026-07-25` is a Saturday (2026-01-01 = Thursday; day-of-year 206; (206−1) mod 7 = 2 → Sat). ISO week 30 of 2026 runs **Mon 20 July → Sun 26 July** (week 1 = Mon 2025-12-29; +203 d = 2026-07-20). This is confirmed in-repo: INSP reports published 21–26 July state "the epidemic curve shows sustained transmission across **weeks 25 to 30**" (`context_summary.json` L13913).

**Right-truncation of the anchor.** The latest data point is 25 July, i.e. 6 of the 7 days of week 30; the 26 July reporting day is not yet in the repo. Own-day notifications 20–25 July (`spread_summary.json` L508) were 50, 63, 97, 68, 102, 125 = **505 cases** (mean 84.2/day) and 32, 34, 62, 40, 45, 51 = **264 deaths** (mean 44.0/day), so the day-7 estimate adds ≈84 cases and ≈44 deaths.

**WHO/INSP both flag the latest week as incomplete.** WHO "marks the most recent epidemiological week in its curve as incomplete because of reporting delays" (`context_summary.json` L3187); every INSP report 13–26 July repeats "recent fluctuations must be interpreted with caution because of notification delays and the progressive consolidation of the data" (same line).

---

## 3. Arithmetic: how big is the delayed stream? (DRC)

### 3.1 Weekly report-date increments (from `DRC_numerical_data_daily.csv`, week ends Sunday)

| Epi week | Dates | Cum. cases at week end | Δ cases | Cum. deaths | Δ deaths |
|---|---|---|---|---|---|
| 25 | 15–21 Jun | 1 048 | 240 | 267 | 75 |
| 26 | 22–28 Jun | 1 307 (WHO as-of 28 Jun) | **259** | 377 | **110** |
| 27 | 29 Jun–5 Jul | 1 624 | **317** | 521 | **144** |
| 28 | 6–12 Jul | 1 963 | **339** | 719 | **198** |
| 29 | 13–19 Jul | 2 423 | **460** | 967 | **248** |
| 30 | 20–25 Jul (6/7 d) | 3 200 | **777** | 1 405 | **438** |

(WHO's own weekly deltas match the CSV on matching dates: 259 new cases/110 deaths to 28 June, 317/144 to 5 July — WHO/INSP used in preference to Africa CDC where they diverge.)

### 3.2 The 22 July harmonisation dump — the clean measurement of backfill

`context_summary.json` L3187: "A major data harmonisation on 22 July 2026 … INSP integrated the harmonised provincial databases of Ituri and North Kivu, raising cumulative confirmed cases from **2 536 to 2 905** and confirmed deaths from **1 033 to 1 269** in a single day, and footnotes explicitly that the large increases … result mainly from the integration of the harmonised provincial databases and do not reflect only the notifications of the last 24 hours."

Same day INSP's own-day notification was **97 cases / 62 deaths** (`spread_summary.json` L508). Therefore:

* Backfilled cases = (2 905 − 2 536) − 97 = 369 − 97 = **272 cases**
* Backfilled deaths = (1 269 − 1 033) − 62 = 236 − 62 = **174 deaths**

Referenced to the four preceding weeks (26–29), whose reported totals were 259+317+339+460 = **1 375 cases** and 110+144+198+248 = **700 deaths**:

* Late-reported case share = 272 / (1 375 + 272) = 272/1 647 = **16.5 %**
* Late-reported death share = 174 / (700 + 174) = 174/874 = **19.9 %**

Two conclusions carried into the PMF: (i) a substantial late stream exists and arrives **lumpily at ~3–4 weeks**, not smoothly; (ii) **deaths backfill more than cases** (19.9 % vs 16.5 %, a ratio of 1.21), consistent with INSP's standing footnote (from 25 May) that "deaths among confirmed cases are underestimated because diagnostic confirmation is late".

Independent corroboration (weaker, because report-date and onset-date denominators differ in a growing epidemic): INSP states in reports published 13–20 July that "epidemiological **weeks 25 to 29 each exceeded 300 confirmed cases**" (L13913), whereas the *report-date* increments for weeks 25 and 26 were only 240 and 259 — i.e. INSP's own curve for those weeks sits ≥25 % and ≥16 % above the contemporaneous report-date counts.

Smaller earlier backfills confirm this is routine, not a one-off: "one additional case and **25 deaths added as backlog data on 16 June**"; "**77 previously unallocated confirmed cases and ten deaths** retrospectively reallocated to health zones in Ituri" in the week to 5 July; North Kivu revised 44→40 (11 June) then →73 (16 June); Haut-Uele set to 14 (13 July), flagged "under revision" (17 July), revised to 16 cases/10 deaths (18 July), +1 case (25 July) (`context_summary.json` L3187).

### 3.3 Onset → national-report lag (shape of the delay)

Front-end (onset → alert → investigation), current week, `npi_summary.json` L413:
alerts 1 310 / 1 415 / 1 484 / 1 531 / 1 937 / 1 417 on 20–25 July with 84.1 / 87.4 / 79.5 / 79.8 / 83.5 / 85.1 % investigated within 24 h nationally, but **Ituri only 72.8 / 66.7 / 64.0 / 53.8 / 74.0 / 81.9 %** (mean (72.8+66.7+64.0+53.8+74.0+81.9)/6 = 413.2/6 = **68.9 %**, down from 81.9–88.0 % in mid-July). So ~**31 % of Ituri alerts wait >24 h just to be investigated**, and front-end timeliness *deteriorated* during the cohort week as alert volume rose ~25 %.

Middle (sample → result): Ituri is now near-real-time (proximity labs in Komanda, Nizi, Mambasa, Nia-Nia, Logo, Kasenyi; 224 samples analysed on 25 July with 115 positive = 51.3 %); North Kivu's backlog was reported cleared by WHO on 5, 12 and 19 July but INSP still ranked "stock of samples not yet analysed at the North Kivu laboratory and late diagnosis" a main challenge to 12 July, with 30 analyses still in progress on 15 July; the extension provinces remain slow (Haut-Uele: 4 samples awaiting dispatch 17 July, 53 under analysis 18 July, **2 of 10 samples still unanalysed on 25 July**); "installation of proximity laboratories" (Butembo, Mambasa) is still a ranked challenge on 25 July "with the stated impact of **long confirmation delays** and undetected transmission" (`context_summary.json` L5380). WHO repeats on 12 and 19 July that "laboratory operations continue to face **delayed result reporting**, weak data integration and information-management systems".

Back-end (result → national sitrep): INSP carried Haut-Uele's provincial figures "forward unchanged on 14 and 15 July because the provincial report had not arrived", and on 12 July noted that Ituri's health-zone distribution "corresponds to the last consolidated distribution of **10 July**" with the gap being cases accrued since (L3187) — a routine **2-day administrative lag**, plus the DHIS2 cleaning/harmonisation drag that produced the 22 July dump.

Direct observed onset→report interval: Uganda's most recent case (truck driver) had **onset 15 June, entered Uganda 19 June, isolated 20 June, reported 21 June = 6 days** (`spread_summary.json` L2381) — and that was a case detected at the border with <24 h lab turnaround. DRC's pipeline is strictly slower at every stage; detection of the outbreak itself ran signal 5 May → notification 8 May → confirmation 14–15 May (L33).

Structural pressure toward long lags in DRC: only **32.4 %** of confirmed cases were ever detected through contact follow-up, and INSP records **0 of 27** new Ituri cases on 12 July as previously listed contacts, with "cumulatively … about **15–20 %**" attached to a registered contact (L15591); Africa CDC (via Xinhua, 22 July) puts expected contacts at ~97 000 against ~10 000 identified (`other_findings_summary.json` L55). **59.4 % of confirmed deaths between 24 June and 19 July occurred outside treatment centres** and community deaths were 26.7–36.2 % of validated suspected cases each day 20–25 July (L15562) — those cases enter the system only via post-mortem swab, and swabbing of intercepted bodies was reported at 0 % on several days (L3935). Burial-team insecurity is INSP's **first-ranked challenge** in every report 21–26 July "with the stated impact of delayed confirmation, **under-estimation of cases** and disruption of key activities" (L9061).

Onset-date/report-date completeness itself is incomplete: 232/311 suspected and 28/48 confirmed+probable had an onset date (22 May); 481/550 (7 June); **592 of 808 confirmed cases had a date of report (14 June, 73.3 %)** (L7101).

### 3.4 Delay PMF used (DRC)

Onset uniform over the 7 days of week 30; a case with onset on day *d* (Mon = 1) appears in the week-30 report iff lag *L* ≤ 7 − d, so the in-week share is (1/7)·Σ_{d=1..7} F(7−d). With a lag CDF conditional on eventual report having **median ≈9 days** for cases (F(1)=0.02, F(3)=0.10, F(5)=0.22, F(6)=0.29, F(7)=0.36, F(9)=0.50, F(14)=0.74, F(21)=0.88, F(28)=0.94):

* week 0 = (1/7)(0.29+0.22+0.16+0.10+0.05+0.02+0.00) = 0.84/7 = **0.120**
* week +1 = (1/7)(0.41+0.44+0.45+0.46+0.45+0.41+0.36) = 2.98/7 = **0.426**
* week +2 = (1/7)(0.165+0.19+0.225+0.255+0.29+0.34+0.38) = 1.845/7 = **0.264**
* week +3 = (1/7)(0.07+0.08+0.085+0.095+0.11+0.12+0.14) = 0.70/7 = **0.100**
* week +4 = (1/7)(0.030+0.032+0.038+0.044+0.050+0.055+0.060) = 0.309/7 = **0.044**
* beyond +4 = 1 − 0.954 = **0.046**

Because the 22 July evidence shows the late stream arrives in **3–4-week harmonisation lumps** rather than smoothly, mass was shifted from +1/+2 into +3/+4/beyond, giving the PMF actually used (conditional on the case ever being reported):

**Cases (DRC): w = (0.115, 0.375, 0.250, 0.130, 0.075), beyond +4 = 0.055**

For deaths a median lag of ≈10 days and the 1.21× larger dump share give, after the same lumping adjustment:

**Deaths (DRC): w = (0.105, 0.320, 0.260, 0.145, 0.090), beyond +4 = 0.080**

### 3.5 The eventually-reported fraction R (the bridge to permanent undercount)

`other_findings_summary.json` L85: Al Jazeera (25 July) reports the **WHO Director-General warning actual cases could be more than double** government figures; STAT/AP (22 July) reports **WHO estimating the true scale at two to four times** official figures. That brackets the ever-reported case fraction at R ≈ 0.25–0.50. Chosen **R_cases = 0.45** (≈2.2×, the optimistic end), because part of the cumulative reported-vs-true gap in a fast-growing epidemic is *not-yet-reported* rather than never-reported, and I must not double-count that here.

Deaths are more visible than cases (bodies, burials, post-mortem swabbing) but community deaths released unswabbed are lost permanently: **R_deaths = 0.62**. Consistency check: reported CFR = (R_d/R_c)·true CFR ⇒ true CFR = 43.9 % × 0.45/0.62 = **31.9 %**, a plausible BDBV CFR — whereas the reported cumulative CFR of 1 405/3 200 = 43.9 % (up from 25.5 % on 21 June) is inflated exactly as expected when mild/surviving cases are the ones being missed.

---

## 4. Mapping the PMF to the reported quantities (DRC)

`unreported_this_week = 1 − R·w0`; `late_report_+k = R·w_k`; `still_unreported_+k = unreported − Σ_{j≤k} late_+j`.

**DRC cases (R = 0.45):**
on-time = 0.45 × 0.115 = 0.0518 ⇒ **unreported_this_week = 0.948**
late: +1 = 0.45×0.375 = **0.169**; +2 = 0.45×0.250 = **0.113**; +3 = 0.45×0.130 = **0.059**; +4 = 0.45×0.075 = **0.034** (Σ = 0.375)
still: +1 0.779, +2 0.666, +3 0.607, **+4 0.573** (cross-check: R·0.055 + (1−0.45) = 0.025 + 0.550 = 0.575 ✓)

**DRC deaths (R = 0.62):**
on-time = 0.62 × 0.105 = 0.0651 ⇒ **unreported_this_week = 0.935**
late: +1 = **0.198**; +2 = **0.161**; +3 = **0.090**; +4 = **0.056** (Σ = 0.505)
still: +1 0.737, +2 0.576, +3 0.486, **+4 0.430** (cross-check: 0.62×0.080 + 0.38 = 0.050 + 0.380 = 0.430 ✓)

### Implied counts (context only, not the deliverable)

Week-30 notifications ≈ 777 + 84 = **861 cases** and 438 + 44 = **482 deaths** (day-7 imputed at the week's own-day mean). Inverting the convolution notifications = E₀·Σ w_k g^(−k) with weekly growth g ≈ 1.3 (observed own-day case growth 460 → 589 = 1.28):

* cases: Σ = 0.115 + 0.375/1.3 + 0.250/1.69 + 0.130/2.197 + 0.075/2.856 = 0.637 ⇒ eventually-reported week-30 cohort **E₀ ≈ 1 350**; on-time ≈ 155; late ≈ **+1 507, +2 338, +3 176, +4 101** (total ≈ 1 120); implied true cohort ≈ 1 350/0.45 ≈ **3 000**, of which ≈1 720 never reported or reported after +4.
* deaths: Σ = 0.105 + 0.320/1.3 + 0.260/1.69 + 0.145/2.197 + 0.090/2.856 = 0.603 ⇒ **E₀ ≈ 800**; on-time ≈ 84; late ≈ **+1 256, +2 208, +3 116, +4 72** (total ≈ 650); implied true ≈ 1 290.
* These two count paths are mutually inconsistent by ~25 % (they imply a week-30 true CFR of 1 290/3 000 = 43 % against the 32 % from the CFR identity in §3.5), because week-30 death notifications were inflated by the 174-death dump. The **fractions are unaffected**; treat the counts as order-of-magnitude only.

---

## 5. Uganda

Uganda reported **0 confirmed cases in week 30** (cumulative stuck at 20 since 21 June; `numerical_data_uganda_cases.csv`), 0 contacts under follow-up, 604 alerts with 594 verified (98.3 %), and 2 482 persons tested by 21 July vs 2 242 by 13 July (`context_summary.json` L10419) = **240 additional tests in 8 days ≈ 30/day, all negative**; cumulative positivity 0.89 %. Four laboratories with mobile units at Bwera and Arua keep **turnaround under 24 h** (L5380); 5 465 travellers screened. Africa CDC: 42-day countdown opened 16 July, "no new transmission signal" on 21 July.

So Uganda's expected true week-30 cohort is **<1 case**; the fractions below are explicitly **conditional on any true case having occurred**, since a ratio to a zero denominator is undefined. Because zero were in fact reported, on-time capture for week 30 was realised at 0; the median is nevertheless set below 1 to reflect that a symptomatic case entering the alert/POE system early in the week could have been reported in-week.

Delay PMF built from Uganda's own observed **6-day onset→report interval** (case of 21 June) plus the malaria-misdiagnosis delay noted for case 2 (L4480): lag CDF median ≈6 days ⇒ week 0 = (0.52+0.40+0.27+0.16+0.08+0.03+0.00)/7 = 1.46/7 = **0.209**; +1 = 4.05/7 = **0.579**; +2 = 1.110/7 = **0.159**; +3 = 0.227/7 = **0.032**; +4 ≈ **0.012**. Fast, front-loaded catch-up (1–2 weeks), the opposite shape from DRC's 3–4-week harmonisation drag.

Residual at +4 (permanent bridge) set at **0.30 for cases / 0.34 for deaths** — well below DRC's, but not small, because Uganda's residual risk group is cross-border truckers and informal crossers who may return to DRC before detection (and would then be counted as DRC, never Uganda), and because Africa CDC/WHO both keep warning that "sustained mobility keeps cross-border risk high" around Mahagi, Aru and Ariwara.

`unreported_this_week` 0.850 (cases) / 0.880 (deaths); Σ late apportioned by the normalised Uganda PMF (0.741, 0.203, 0.041, 0.015):
cases +1 0.550×0.741 = **0.408**, +2 **0.112**, +3 **0.023**, +4 **0.007**; still +1 0.442, +2 0.330, +3 0.307, **+4 0.300**.
deaths +1 **0.360**, +2 **0.140**, +3 **0.030**, +4 **0.010**; still +1 0.520, +2 0.380, +3 0.350, **+4 0.340**. Uganda deaths are reported essentially with the case (in-hospital, Mulago ETU), so the death profile mirrors the case profile with a small extra lag for probable-case classification (WHO carries 21 cases = 20 confirmed + 1 probable and 3 deaths = 2 confirmed + 1 probable).

---

## 6. Uncertainty

* **R dominates.** The 90 % intervals on `unreported_this_week` (DRC cases 0.895–0.978) and on the +4 residual (0.380–0.760) are driven almost entirely by the WHO 2×–4× range; the 4× end gives unreported = 0.962 and residual = 0.688.
* **PMF shape.** Whether the next harmonisation lands at +1/+2 (as in the 22 July event relative to a 4-week accrual) or at +3/+4 moves ~0.05–0.08 between `late_+1..+2` and `late_+3..+4` without changing `unreported_this_week`. Harmonisation dumps are episodic and calendar-driven, not smooth — the +1..+4 split is the least certain part of this product.
* **Onset vs report date.** No line-level onset data in the repo; onset dates are missing for a documented 12–27 % of DRC cases, so the median 9–10-day lag is inferred from pipeline stages (alert <24 h 68.9 % in Ituri, lab, 2-day provincial consolidation, DHIS2 drag) and from Uganda's single measured 6-day interval, not from an empirical delay distribution.
* **Confounders.** Testing/laboratory scale-up (16 labs operational, 14 000 RadiOne tests, Kasenyi launched 23 July) simultaneously *accelerates* catch-up and *surfaces older backlog*, so late reports in +1..+2 will mix true week-30 cases with pre-week-30 cases; conversely reclassification can move counts **down** (the 13–19 July report-date increment of 460 is 11 lower than the 471 summed daily notifications). Deteriorating Ituri alert investigation (53.8 % on 23 July) and burial-team insecurity push in the other direction.
* **Uganda's denominator.** With an expected true cohort <1 case, Uganda's fractions are a contingency profile, not a measurement; treat them as the completeness that would apply to a fresh undetected importation.
* **Distinct from permanent undercount.** `still_unreported_+4` (DRC 0.573 cases / 0.430 deaths; Uganda 0.300 / 0.340) is the handover point to the separately-estimated permanent undercount, not itself that estimate; a thin tail (0.055 of eventually-reported cases, 0.080 of deaths) is expected to arrive *after* +4 in later harmonisations and is included inside the +4 residual.
