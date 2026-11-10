# Four-week reported-numbers forecast — 2026 Bundibugyo (BDBV) outbreak, DR Congo

**forecast_date:** 2026-11-10 (pipeline runtime contract)
**Information cutoff:** 2026-11-10T00:00:00Z — only material committed in this repository at that time
**Output:** `/home/user/Ebola-Forecast-Claude-all-data/forecasts/numbers/2026-11-10.csv` (16 rows, DRC only)
**Prior (not copied; scored in §2):** `reasoning/2026-11-03_numbers-forecast.md` +
`forecasts/numbers/2026-11-03.csv`. No `prior_forecasts/` mount this run.

**Headline — the plateau broke. For the first time since early September the reported confirmed case
curve, the confirmed death curve and the laboratory positivity all fell together, and they fell on a
*larger* testing denominator, so this is the first week whose decline is not explained by a
contraction in sampling.** Reported confirmed cases ran **64.7/day** over 1–7 November against
**71.9/day** over 25–31 October and **72.6/day** over 19–25 October. Confirmed deaths ran
**31.4/day** against **37.4/day** and **40.7/day**. National positivity fell **16.06 % → ~13.7 %**
while samples analysed *rose* **444.9 → ~460.7/day**. Ituri posted its **third** consecutive sub-1
weekly ratio (0.958, 0.905, **0.867**) and **North Kivu's four-week run of growth stopped**
(1.137, 1.184, **0.956**). I therefore **lower the median path substantially** — four-week geometric
weekly factor **0.992 → 0.955**, level **71.0 → 65.4 cases/day** — **lower the death-ratio path
0.525→0.513 to 0.500→0.494**, **widen σ at +2…+4** (ensemble dispersion rose 0.0417 → **0.0571**
because short- and long-window estimators now disagree about the *sign* of growth), and **halve the
Ituri death-reconciliation add-on from +300 to +200** because the pipeline has now explicitly
resolved 30 October to the un-harmonised **5,058** and seven further sitreps have not re-applied the
harmonised figure.

**Basis:** reported **laboratory-confirmed** cases and **confirmed** deaths only
(`national_cumulative_confirmed_cases`, `national_cumulative_confirmed_deaths`). Suspected/probable
excluded: `national_cumulative_suspected_deaths` still stops at **2026-07-11** and
`national_cumulative_suspected_cases` at **2026-08-04**
(`DRC_numerical_data_daily_metadata.json`), so no suspected-series forecast is defensible.

**Scope.** This forecasts reported *counts* for DRC only. It is **not** a forecast of curve-shape
change, of spillover, or of under-ascertainment.

---

## 1. Sources actually read this run

| File | What I took from it |
|---|---|
| `data/processed/DRC_numerical_data_daily.csv` | DRC daily cumulative confirmed cases / deaths / recoveries / in-isolation, now to **2026-11-07**. New rows since last run: 11-01 **10532/5126/2834**, **no 11-02 row at all**, 11-03 **10668/5198/2881**, 11-04 **10741/5230/2888**, 11-05 **10803/5267/2912**, 11-06 **10878/5302/2919**, 11-07 **10920/5323/2940**. The previously blank **10-30 death cell is now filled with 5,058** (§1a(ii)); the 10-07 / 10-08 case and death cells remain blank but are needed nowhere; no negative daily step anywhere in the series |
| `data/processed/DRC_numerical_data_daily_metadata.json` | Provenance (INSP sitreps via the INRB-UMIE/BDBV2026-Data GitHub CSVs). GitHub CSV `latest_date` **2026-11-06**, `latest_value` **10878 / 5302 / 2919 / 1016 in isolation**. `insp_fallback` **2026-11-07** = SitRep **N°177** (`SitRep_MVE_RDC_N177_07-11-2026_final_corrige.pdf`), values **10920 / 5323 / 2940 / 1010**, `downloaded_report: false`. Two new `github_parser_conflicts`: **10-30** (deaths GitHub **5058** vs parser **5372** → *github_retained*) and **11-06** (cases GitHub **10878** vs parser **10879**, recoveries 2919 vs 2935 → *github_retained*). Suspected series still frozen at 2026-08-04 / 2026-07-11 |
| `data/spread-summaries/spread_summary.json` | Day-by-day INSP narrative to **2026-11-07** (`last_confirmed_case_date 2026-11-07`, status `active`). SitReps **N°171, N°173–N°177** quoted with national new cases, provincial splits and community / intra-CTE death splits (§1a(i), §1a(iii), §1a(iv)). **No sitrep exists for 2 November** — a complete one-day reporting gap (§1a(v)). **67 of 178 health zones (37.6 %) affected across eight provinces and 247 of 3,104 health areas (8.0 %)**, unchanged every day of the window and unchanged since 25 October. Provincial cumulatives at 7 Nov: **Ituri 7,614 cases / 3,594 deaths (CFR 47.2 %), 28 of 36 zones**; **North Kivu 2,697 / 1,478 (CFR 54.8 %), 17 of 34 zones**. Still carries the record of the **29 October Ituri harmonisation** (3,436 → 3,750 deaths) in the N°171 narrative |
| `data/npi-summaries/npi_summary.json` | **National samples analysed with positives, by day**: 1 Nov **464/65 (14.0 %)**, 3 Nov **441/62 (14.1 %)**, 4 Nov **526/73 (13.8 %)**, 5 Nov **454/62 (13.7 %)**, 6 Nov **456/76 (16.7 %)**, each with the Ituri / North Kivu / Haut-Uélé / Tshopo / Bas-Uélé split; 7 Nov from the spread narrative, **423/41 (9.7 %)**. Also: laboratory equipment failures — one of five RadiOne machines at Isiro (Haut-Uélé) out of order, two modules of the Kisangani (Tshopo) platform out and that laboratory in pre-stockout of buffer, and the **Buta (Bas-Uélé) laboratory unable to analyse samples at all on 3–4 November because of a generator breakdown**; traveller screening ~276,000/day at 97 % screened with very low alert yields (4–9 alerts/day nationally at points of entry/control) |
| `data/context-summaries/context_summary.json` | National contact follow-up, day by day: **86.6 % (31 Oct) → 84.0 % (1 Nov, 30,362/36,126) → 83.9 % (3 Nov, 33,281/39,667) → 82.7 % (4 Nov, 30,882/37,364) → 82.6 % (5 Nov, 31,419/38,054) → 75.4 % (6 Nov, 24,930/33,053)** — a 7.2-point one-day fall. Africa CDC records the workload rising to an average **36,750 contacts/day over 26 Oct – 1 Nov against 31,040 over 19–25 Oct (+18.4 %)**. North Kivu household decontamination only **70.9 % (100/141) over 26 Oct – 1 Nov** and ring opening 14 of 22 on 1 Nov; Tshopo's follow-up (65–67 %) attributed to a **health-personnel strike** and to assaults on response teams; Ituri bed occupancy **33.8 % (343 patients) on 3 Nov**, down from 401 patients / 38 % on 30 Oct; **North Kivu still managing 145 of 506 patients outside the CTE/CT**; front-line-provider exposure continuing (two of North Kivu's 17 confirmed cases on 5 Nov were front-line providers) |
| `data/pharma-summaries/pharma_summary.json` | **Vaccination scaled up sharply in both epicentres.** North Kivu front-line providers: **1,000 (31 Oct) → 1,967 (4 Nov) → 2,266 (5 Nov) of a 7,105 sub-target (31.9 %)**, across Beni (1,790), Oicha (200), Kalunguta (150), Mabalako (126), with 334 of 2,600 Ervebo doses remaining. Ituri: **1,613 (24 Oct) → 2,829 (4 Nov) → 3,023 (5–7 Nov)**, with 41 non-serious and 5 serious AEFI since the start. Bas-Uélé **2,000 of 13,202 (15.1 %)**; **3,000 Ervebo doses received at the Isiro (Haut-Uélé) EPI antenna**; Tshopo's two vaccination waves showing declining reporting completeness. Case-management context: Ituri 116 admissions vs 96 discharges (6 Nov) and 79 vs 71 (7 Nov); **blood stock-out persisting in Ituri** (monthly need ~4,900 bags) with 35–39 patients in critical condition; the Kasenyi CTE not reporting owing to the health-worker strike |
| `data/web_research/{other_findings,effectiveness,acceptance,flexible}_summary.json` | **Not refreshed this run**: `date_accessed` still **2026-11-03** and newest `date_published` still **2026-11-02**, identical to last run's mount. Standing context retained and re-used: historical BDBV CFR range **25–51 %**; 2007 Uganda BDBV Rt **1.55 (1.02–2.36)** pre-control and **0.50 (0.17–1.15)** post; US CDC **R0 2.51** and **average interval between cases 10–16 days**; Africa CDC ~3× under-ascertainment (IHR EC 3–4×); North Kivu's 13 anti-Ebola measures of 19 October; the "FLAGGED, NOT RESOLVED" reporting-discrepancy record for 28 Oct – 2 Nov including the Bastille Post explanation of the 5,372 figure as a retrospective adjustment, **explicitly "not a single-day surge"**; WHO's position that ERVEBO is licensed for Zaire ebolavirus only and that protection against Bundibugyo in humans is unknown |
| `data/processed/uganda/*` | Uganda unchanged: last rows 2026-07-21 and 2026-07-28, **20 cumulative confirmed cases / 2 deaths**, outbreak declared over 28 July 2026. Not forecast here |
| `data/processed/README_bdbv2026_mobility_data.md` + `data/raw/bdbv2026_mobility_data/manifest.json` | Manifest `checked_at` **2026-07-27T00:18:32Z**; snapshot unchanged for a fifteenth week. Used qualitatively only; **no mobility number enters a DRC-only count forecast** |

### 1a. Reconciling the sources

**(i) The daily case chain closes to within one case on five of six reported days.** SitReps give
national new confirmed cases of **65 (1 Nov), 62 (3 Nov), 73 (4 Nov), 62 (5 Nov), 76 (6 Nov),
41 (7 Nov)**. The CSV's daily differences are **65, (136 across 2–3 Nov), 73, 62, 75, 42**. The only
disagreements are 6 and 7 November and they are the same one-case artefact: the metadata's
`github_parser_conflict` for 11-06 records GitHub **10878** against the parser's **10879**, GitHub
retained, so the CSV's 6 Nov step is 75 rather than 76 and its 7 Nov step 42 rather than 41. **The
week's total is unaffected**, because it is taken from two present cumulative cells:
10920 − 10467 = **453**. Sitrep sum 65 + 74 (implied 2 Nov, §1a(v)) + 62 + 73 + 62 + 76 + 41 =
**453** ✓. I use the CSV throughout, as the spec requires, and record the disagreement rather than
force it away.

**(ii) The 30 October death blank is now resolved — against the harmonised figure.** Last run the
10-30 death cell was blank because `insp_gap_fallbacks` carried SitRep N°169 with
`national_cumulative_confirmed_deaths` = **5,372**, a non-monotone value. The processed CSV now
carries **5,058** at 10-30 and the metadata logs the resolution explicitly: *10-30, preferred_source
`github`, deaths github **5058** vs parser **5372**, resolution `github_retained`*. That is exactly
the implied un-harmonised value last run derived (5,026 + 32). The chain 5,026 → 5,058 → 5,103 →
5,126 → … → 5,323 is now continuous and monotone with no blank. **Ituri's own cumulative confirmed
deaths stand at 3,594 on 7 November**, still well below the harmonised **3,750** quoted for
29 October — i.e. seven further sitreps have passed without the +314 being re-applied. This is the
single strongest reason to shrink last run's add-on (§4i).

**(iii) The death chain closes exactly for the reported days.** National confirmed deaths:
1 Nov **23** (20 community post-mortem + 3 in treatment centres), 3 Nov **34** (18 + 16), 4 Nov
**32** (23 + 9), 5 Nov **37** (22 + 15), 6 Nov **35** (22 + 13), 7 Nov **21** (12 + 9). CSV steps:
23, (72 across 2–3 Nov), 32, 37, 35, 21 — identical on every reported day. Implied 2 November =
72 − 34 = **38**. Week total 23 + 38 + 34 + 32 + 37 + 35 + 21 = **220** = 5323 − 5103 ✓.
Community share over the six reported days **117 / 182 = 64.3 %**, down from 66.8 % the week before
but still the dominant mode of confirmation.

**(iv) Provincial reconciliation, 1–7 November (7 d), from provincial cumulatives.**
*Ituri*: cumulative 7,431 cases / 3,492 deaths on 1 Nov, of which that day contributed 19 cases and
9 deaths ⇒ 31 Oct base **7,412 / 3,483**; 7 Nov cumulative **7,614 / 3,594**. So Ituri
**202 cases, 111 deaths**, against **233 / 128** the week before: ratios **0.867** and **0.867**,
same-window death:case **111/202 = 0.5495** (identical to last week's 0.549).
*North Kivu*: cumulative 2,518 / 1,395 on 1 Nov, of which that day contributed 39 cases and 13
deaths ⇒ 31 Oct base **2,479 / 1,382**; 7 Nov cumulative **2,697 / 1,478**. So North Kivu
**218 cases, 96 deaths**, against **228 / 120**: ratios **0.956** and **0.800**, same-window
death:case **96/218 = 0.4404** (from 0.526).
*Residual*: 453 − 202 − 218 = **33 cases** and 220 − 111 − 96 = **13 deaths** for Haut-Uélé, Tshopo
and Nord-Ubangi, against **42 / 14** the week before. The daily splits for the six reported days give
Haut-Uélé 26, Tshopo 2, Nord-Ubangi 1 = 29, leaving ~4 on the unreported 2 November — consistent.
**Current shares of national flow: Ituri 202/453 = 44.6 %, North Kivu 218/453 = 48.1 %, others
7.3 %.** North Kivu is now the largest contributor of new confirmations for the first time.

**(v) A new reporting pathology: 2 November is missing entirely.** There is no INSP sitrep for
2 November anywhere in `spread_summary.json`, no 2 November row in the processed CSV, and no
2 November laboratory line in `npi_summary.json`. The day is recoverable only as a residual from the
1 Nov → 3 Nov cumulative step (**74 cases, 38 deaths**). This does not bias the weekly totals, which
are endpoint differences, but it is a **completeness warning** and it feeds the width, not the
median.

**(vi) The anchor day itself is anomalously low.** 7 November reported **41 cases on 423 samples
(9.7 % positivity)**, described by INSP as "a 42.3 % decrease on the previous day", and **21 deaths**.
Both are the lowest of the week; 9.7 % is the lowest national positivity since 25 September's 9.1 %.
The sitrep is the `final_corrige` version, so it is not a provisional file. I treat it as a genuine
low day rather than a truncated one — the INSP series has never posted a negative step or a
retrospective downward revision of the national case line — **but I do not let it set the level**
(§4e), and I note that if part of it is a one-day lag the catch-up falls inside the +1 window and
raises, not lowers, the +1 realisation.

**(vii) Contested material, unchanged in status.** The web-research mount was not refreshed, so the
28 Oct – 2 Nov reporting-discrepancy record (the ~350-death spread across outlets, Bastille Post's
5,372 / 51.6 % CFR, Business Today's rounded "over 5,000 deaths") still stands as **"FLAGGED, NOT
RESOLVED"**. I carry it forward in that status and use none of it as a level input. The repository's
own pipeline has now sided against 5,372 (§1a(ii)).

## 2. Scoring the prior runs

### 2a. The 2026-11-03 run's +1 (horizon_date 2026-11-08) — **7 of its 8 days are observed**

It anchored at 2026-10-31 (**10,467 / 5,103**); its +1 was Sunday **8 November**, an **8-day** window
(1–8 Nov). The repository now carries data to **7 November**, so **seven of the eight days are
observed**: **453 cases** and **220 deaths**.

| Quantity (8 Nov, 8 d) | Prior median | lo50–hi50 | lo90–hi90 | Observed 7 of 8 d | Implied realisation | Partial verdict |
|---|---|---|---|---|---|---|
| DRC cases new | **575** | 513–645 | 435–760 | **453** | 453 + ~62 (week mean 64.7/day) ≈ **515** | **~12 % high**; realisation near the prior's P25 |
| DRC deaths new | **302** | 260–361 | 210–508 | **220** | 220 + ~31 ≈ **251** | **~17 % high**; realisation near the prior's P20 |

Worked percentile arithmetic. **Cases:** 515/574.8 = 0.896, ln = −0.109804, divided by the prior's
+1 exponent 0.170 gives **z = −0.646** → Φ ≈ **0.26**. **Deaths:** 251/301.77 = 0.831789,
ln = −0.184053, divided by the prior's combined +1 death exponent 0.220 gives **z = −0.837** →
Φ ≈ **0.20**. Both calls are **inside the 50 % band but on its lower edge** — the first clearly
mis-centred pair since 2026-10-13, and in the direction of *too much* epidemic.

### 2b. The 2026-10-27 run's +1 (2026-11-01, 8-day window 25 Oct – 1 Nov) is now **fully observable**

Observed = **568 cases** (10532 − 9964) and **285 deaths** (5126 − 4841) against medians of **553**
and **293.09**. Cases: 568/553 = 1.027125, ln = 0.026763, /0.180 = z = +0.149 → **P56** ✓.
Deaths: 285/293.09 = 0.972398, ln = −0.027990, /0.235 = z = −0.119 → **P45** ✓. That run was
essentially perfectly centred on both metrics — its "take the level from the data" correction was
right, and last run's further upward revision of the level (69.1 → 71.0/day) was the overshoot.

### 2c. The fifteen-round record of the central weekly growth assumption for cases

| Run | Central weekly g assumed | Delivered | Error direction |
|---|---|---|---|
| 2026-07-28 | strongly rising | slower | 1.39× **high** |
| 2026-08-04 | falling | rising | **low** |
| 2026-08-11 | 0.97 | 1.19 | **low** |
| 2026-08-18 | 1.07 | 0.87 | **high** |
| 2026-08-25 | 1.00 | 0.92 | slightly **high** |
| 2026-09-01 | 0.95 | 1.11 | **low** |
| 2026-09-08 | 0.99 | 1.059 | slightly **low** |
| 2026-09-15 | 1.0385 | 0.792 | badly **high** |
| 2026-09-22 | 0.96 | 0.837 | **high** |
| 2026-09-29 | 0.890 | ≈ 1.17 | badly **low** |
| 2026-10-06 | 1.056 (first week) | 1.042 | ≈ right |
| 2026-10-13 | 1.0043 (first week) | 1.1415 | ≈ 12 % **low** |
| 2026-10-20 | 1.0145 (first week) | ≈ 0.989 | ≈ 2 % **high** |
| 2026-10-27 | 1.000 (first week, b₀ = 69.1/day) | 1.040 | ≈ 4 % **low** |
| **2026-11-03** | **1.012 (first week, b₀ = 71.0/day)** | **0.900 (453/503)** | **≈ 11 % high** |

The record's lesson is unchanged and now cuts the other way: **the dominant failure mode is
believing the most recent window's direction**. Last run read a flat-to-rising signal into a week
that turned down. That is a reason to make this run's downward revision *smaller than the data alone
would imply*, not a reason to refuse it.

### 2d. Five changes made as a result

1. **The level falls from 71.0 to 65.4 cases/day** (§4e). The realised week was 64.7/day and the
   six computable centred 7-day rolling totals average 463.8/week = 66.3/day.
2. **The four-week geometric weekly factor falls from 0.992 to 0.955** (§4f), with the +1 factor at
   **0.97** — deliberately *above* the ensemble median of 0.9575, for the §2c reason.
3. **The death-ratio path falls from 0.525 → 0.513 to 0.500 → 0.494** (§4g), anchored between the
   realised 0.4857 and the 28-day pooled 0.5082.
4. **σ is widened at +2…+4** (0.225/0.275/0.320 → **0.230/0.290/0.345**) and held at +1
   (**0.170**), because ensemble dispersion rose **0.0417 → 0.0571** and the estimators now disagree
   about the sign of growth, while the realised weekly log-SD barely moved (0.133 → **0.129**).
5. **The Ituri death-reconciliation add-on is halved, +300 → +200, and pushed further into the
   upper tail** (§4i), because the pipeline has now resolved 30 October to the un-harmonised 5,058
   and the harmonised Ituri death level has not reappeared in seven subsequent sitreps.

## 3. Frame

* **Day-of-week, re-verified from first principles.** 2024-01-01 was a Monday; 2024 is a leap year
  (366 mod 7 = 2) → 2025-01-01 Wednesday; 2025 = 365 d (mod 7 = 1) → **2026-01-01 Thursday**.
  Day-of-year of 2026-11-07 = 31+28+31+30+31+30+31+31+30+31+7 = **311**; (311−1) mod 7 = 310 mod 7 =
  2 (310 = 7×44 + 2); Thursday + 2 = **Saturday**, so the anchor is a Saturday. 2026-11-10 has
  doy 314; 313 mod 7 = 5 (313 = 7×44 + 5); Thursday + 5 = **Tuesday** ✓ (forecast_date). Horizon
  Sundays: 2026-11-15 doy 319, 318 mod 7 = 3 → Sunday ✓; 2026-11-22 doy 326, 325 mod 7 = 3 ✓;
  2026-11-29 doy 333, 332 mod 7 = 3 ✓; 2026-12-06 doy 340, 339 mod 7 = 3 ✓.
* **Anchor.** `anchor_date` = **2026-11-07**, the latest date on or before the cutoff on which the
  DRC series reports cumulative confirmed cases or deaths (it is the CSV's last row and is complete
  for both metrics). `anchor` = **10,920 confirmed cases** and **5,323 confirmed deaths**. Supporting
  detail at that date: crude CFR 5323/10920 = **48.745 %**; recoveries **2,940**; **1,010 patients in
  isolation**; 67 of 178 health zones affected across eight provinces.
* **Horizons** (the first four Sundays strictly after 2026-11-10): **+1 = 2026-11-15,
  +2 = 2026-11-22, +3 = 2026-11-29, +4 = 2026-12-06**, with `days_from_anchor` = **8 / 15 / 22 / 29**.
* **Bridging interval.** The anchor is a Saturday, so **`new` at +1 spans 8 days (8 November –
  15 November inclusive)** — one day longer than a week. +2/+3/+4 each span exactly 7 days
  (16–22 Nov, 23–29 Nov, 30 Nov – 6 Dec). Note that 8 and 9 November have already occurred in real
  time but **no value for either exists anywhere in this repository**, so they are forecast like the
  rest. On the median path the series crosses **11,000 reported confirmed cases on about
  9 November** (10,920 + 63.5 = 10,983 at 8 Nov; 11,047 at 9 Nov).
* **Country.** DRC only. Uganda is `ended` (last confirmed case 2026-06-21; 20 cases / 2 deaths);
  France, Germany, Kenya and Nigeria are exported/medevac records with no DRC in-country effect.
  Haut-Uélé, Tshopo, Bas-Uélé, Sud-Ubangi, Nord-Ubangi and South Kivu are DRC transmission settings
  with no independent series in the repo and sit inside the national total.

## 4. The arithmetic

### 4a. Weekly-new confirmed

**Saturday-ending non-overlapping weeks** (cumulative cases at 09-12, 09-19, 09-26, 10-03, 10-10,
10-17, 10-24, 10-31, 11-07 = 7200, 7672, 8067, 8544, 8978, 9455, 9964, 10467, 10920):
**472, 395, 477, 434, 477, 509, 503, 453**.
Deaths on the same boundaries (3475, 3699, 3901, 4114, 4336, 4561, 4841, 5103, 5323):
**224, 202, 213, 222, 225, 280, 262, 220**.

| 7 days ending | Cases | cases/day | Deaths | deaths/day | death:case |
|---|---|---|---|---|---|
| 2026-10-10 (Sat) | 8978−8544 = **434** | 62.0 | 4336−4114 = **222** | 31.7 | 0.5115 |
| 2026-10-17 (Sat) | 9455−8978 = **477** | 68.1 | 4561−4336 = **225** | 32.1 | 0.4717 |
| 2026-10-24 (Sat) | 9964−9455 = **509** | 72.7 | 4841−4561 = **280** | 40.0 | 0.5501 |
| 2026-10-31 (Sat) | 10467−9964 = **503** | 71.86 | 5103−4841 = **262** | 37.43 | 0.5209 |
| **2026-11-07 (Sat, base block)** | **10920−10467 = 453** | **64.71** | **5323−5103 = 220** | **31.43** | **0.4857** |

**The 7-day rolling case total, day by day** (`cum(t) − cum(t−7)`), using only present CSV cells —
11-02 is absent so that one value is not computable:

503 (10-31), 472 (11-01), — (11-02), 475 (11-03), 467 (11-04), 452 (11-05), 464 (11-06),
**453 (11-07)**.

**Read:** the rolling total stepped down from 503 to ~472 on the first day of November and has since
oscillated in a narrow **452–475** band. This is a **level shift, not an accelerating collapse**: the
daily counts inside the base block (65, 74, 62, 73, 62, 76/75, 41/42) show no internal downward
trend until the last day. There is no backlog dump. The six computable rolling values average
(472+475+467+452+464+453)/6 = 2783/6 = **463.8/week**.

**The same for deaths**: 262 (10-31), 239 (11-01), — , 238 (11-03), 238 (11-04), 241 (11-05),
244 (11-06), **220 (11-07)**. Deaths sat on a ~238–244 shelf all week and only the last day pulled
the Saturday block to 220.

### 4b. The structural decomposition

Both blocks are 7 days and their centres (28 Oct, 4 Nov) are exactly 7 days apart, so the per-block
ratio **is** the weekly ratio — no exponent adjustment is needed this run (unlike last run's 6.5-day
correction).

| Province | A: 25–31 Oct | **B: 1–7 Nov** | B/A (weekly) | share of B |
|---|---|---|---|---|
| **Ituri** | 233 | **202** | **0.8670** | **44.6 %** |
| **North Kivu** | 228 | **218** | **0.9561** | **48.1 %** |
| Haut-Uélé + Tshopo + N-Ubangi | 42 | **33** | **0.7857** | **7.3 %** |
| **National (CSV)** | **503** | **453** | **0.9006** | 100 % |

Worked: 202/233 = 0.867017; 218/228 = 0.956140; 33/42 = 0.785714; 453/503 = 0.900596.
Structural check: 0.4459 × 0.8670 + 0.4812 × 0.9561 + 0.0728 × 0.7857 = 0.386596 + 0.460075 +
0.057199 = **0.903870** — within 0.4 % of the national ratio, as it must be.

**Read: for the first time in the series both large provinces are below 1 in the same week.**
Ituri 0.958 → 0.905 → **0.867** (three consecutive); two-week geometric √(0.905 × 0.867) = √0.784635
= **0.8858**; three-week (0.958 × 0.905 × 0.867)^(1/3) = 0.751677^(1/3) = e^(−0.285345/3) =
**0.9093**. North Kivu 1.137 → 1.184 → **0.956**; two-week geometric √(1.184 × 0.956) = √1.131904 =
**1.0639**. The small provinces fell 42 → 33, with **documented laboratory failures in all three of
them** (Isiro RadiOne down, Kisangani modules down and in pre-stockout, Buta unable to analyse at all
on 3–4 November because its generator broke) — so I treat their decline as **largely a denominator
effect** and do not extrapolate 0.786.

### 4c. Is the decline real, or a reporting artifact? (the discriminating test)

**Laboratory denominators, read day by day from `npi_summary.json` plus the 7 Nov line from
`spread_summary.json`.**

| Window | Samples | Positives | Samples/day | Positivity |
|---|---|---|---|---|
| 12 – 18 Oct (7 d) | 3,147 | 485 | 449.6 | **15.41 %** |
| 19 – 25 Oct (7 d) | 3,542 | 518 | 506.0 | **14.62 %** |
| 25 – 31 Oct (7 d) | 3,114 | 500 | 444.9 | **16.06 %** |
| **1 – 7 Nov (6 reported days)** | **2,764** | **379** | **460.67** | **13.71 %** |

Arithmetic: 464 + 441 = 905; + 526 = 1,431; + 454 = 1,885; + 456 = 2,341; + 423 = **2,764**;
2764/6 = **460.667**. Positives 65 + 62 + 73 + 62 + 76 + 41 = **379**; 379/2764 = **13.712 %**.
(2 November has no laboratory line at all; the CSV implies 74 cases that day. Adding a
denominator at the week's mean would give 3,224 samples and 453/3224 = **14.05 %** — the conclusion
is identical either way, so I use the six reported days and quote the sensitivity.)

**Decomposition of the national per-day change, 1–7 Nov against 25–31 Oct:**
denominator 460.67/444.9 = **1.0354** × positivity 13.712/16.056 = **0.8540** = **0.8842**, against
the CSV per-day ratio 64.71/71.86 = **0.9005**. The residual is the 2 November denominator gap and
the one-case 6–7 November artefact.
**On a constant denominator the reported count fell ~14.6 %. The denominator went the *other* way:
sampling rose 3.5 %.** This is the opposite configuration to each of the last two weeks, and it is
the single most important new fact of this run: **the fall in reported cases is not bought by a fall
in testing.**

*Ituri:* samples 168 + 202 + 246 + 186 + 327 = 1,129 over the five days with a printed Ituri split
(1, 3, 4, 5, 6 Nov) = **225.8/day** against 221.4/day the week before — **flat-to-up sampling** —
with positives 19 + 23 + 30 + 28 + 47 = 147 ⇒ positivity **13.02 %** against **15.03 %**. So Ituri's
13 %/week decline this week is a **positivity** decline on an unchanged denominator: unlike last
week, it now looks like genuine transmission decline rather than a sampling effect.
*North Kivu:* samples 241 + 202 + 249 + 232 + 298 = 1,222 over the same five days = **244.4/day**
against 192.0/day the week before (**+27 %**), with positives 39 + 36 + 32 + 14 (6 Nov, printed as
"14 newly confirmed cases, positivity 4.7 %") = note the 3 Nov North Kivu positive count is not
printed; using the provincial case splits (39, 36, 36, 32, 24) the five-day positive total is
**167**, giving positivity **13.67 %** against **16.96 %**. **North Kivu's growth stopped on a
sharply larger denominator — the strongest genuine-decline signal in the series this week.**

**Counter-evidence that stops me projecting a steep decline.**
1. **Case-finding is degrading.** Contact follow-up fell 86.6 % → 84.0 → 83.9 → 82.7 → 82.6 →
   **75.4 %** (6 Nov), with the workload up **18.4 %** week on week; North Kivu decontaminated only
   **70.9 %** of identified households over 26 Oct – 1 Nov and opened 14 of 22 rings on 1 Nov.
2. **Laboratory capacity is failing in the periphery** (Isiro, Kisangani, Buta), which mechanically
   suppresses the small-province contribution.
3. **The reporting system itself lost a whole day** (2 November, §1a(v)), and the anchor day is the
   week's lowest on both metrics (§1a(vi)); any part of 7 November's shortfall that is lag lands
   inside the +1 window.
4. **The long-window estimators still say growth** (§4d #3 = 1.015, #5 = 1.022): a single week at
   0.90 does not yet move a 4- or 8-week fit below 1.
5. **The fifteen-round record** (§2c): extrapolating the newest window's direction is this
   forecaster's dominant failure mode, and it has failed in *both* directions.
6. A health-personnel strike in Tshopo and assaults on response teams continue; the Kasenyi CTE is
   not reporting.

**Counter-evidence that stops me projecting a plateau.**
1. The constant-denominator signal is **−14.6 %/week** on **more** sampling.
2. **Ituri has three consecutive sub-1 weeks** and its treatment-centre occupancy fell from 401
   patients / 38 % (30 Oct) to **343 / 33.8 % (3 Nov)** — the census is falling, not just the count.
3. **North Kivu turned over** after four weeks of growth, on a 27 % larger denominator.
4. **The dated intervention argument now bites.** North Kivu's 13 restrictions took effect
   19–20 October; at the US-CDC-cited **10–16-day average interval between cases** their first
   effect on confirmations was due 3–14 November — exactly the observed turn — and their second
   generation falls in +1/+2.
5. **Front-line vaccination more than doubled in North Kivu in five days** (1,000 → 2,266 of 7,105,
   31.9 %) and rose 87 % in Ituri (1,613 → 3,023), with 3,000 further Ervebo doses received at Isiro.
6. **Geographic spread has been stalled for three weeks** at 67 of 178 health zones and 247 of 3,104
   health areas, unchanged on every day of the window.
7. Deaths fell faster than cases (0.840 vs 0.900) and the death shelf (238–244) broke at the end of
   the week.

### 4d. Central growth — an ensemble of ten

All computed here, by hand, from in-repo data.

| # | Framing | g/week |
|---|---|---|
| 1 | Log-linear fit to the 7-day rolling total, the **7 computable days** 31 Oct – 7 Nov, slope −0.012011/day | **0.919** |
| 2 | Last **Saturday-week ratio** 453 / 503 | **0.901** |
| 3 | Log-linear fit to the eight non-overlapping **Saturday-ending weeks** 472, 395, 477, 434, 477, 509, 503, 453, slope +0.014407/wk | **1.015** |
| 4 | Non-overlapping **14-day blocks**: 986 (11–24 Oct) → 956 (25 Oct – 7 Nov), ratio 0.969574 over 2 wk | **0.985** |
| 5 | Non-overlapping **28-day blocks**: 1,778 (13 Sep – 10 Oct) → 1,942 (11 Oct – 7 Nov), ratio 1.092238 over 4 wk | **1.022** |
| 6 | **Short-window per-day ratio**: 4–7 Nov (252 in 4 d = 63.00/day) vs 31 Oct – 3 Nov (254 in 4 d = 63.50/day), annualised to a week | **0.986** |
| 7 | **Structural**, provincial weekly ratios × current shares (§4b) | **0.904** |
| 8 | **Constant-denominator proxy**: positivity ratio 13.712/16.056 over 7.33 d between block centres | **0.860** |
| 9 | **Two-week structural**: Ituri 0.8858, North Kivu 1.0639, others 0.90, at current shares | **0.972** |
| 10 | **Geometric mean of the last two weekly ratios** √(0.988 × 0.900) | **0.943** |

Worked arithmetic for **#1**: x = 0, 1, 3, 4, 5, 6, 7 (11-02 absent), y = 503, 472, 475, 467, 452,
464, 453; x̄ = 26/7 = 3.714286; Σ(x−x̄)² = 13.795918 + 7.367347 + 0.510204 + 0.081633 + 1.653061 +
5.224490 + 10.795918 = **39.428571**. Σ(x−x̄)·ln y = −23.105049 − 16.711800 − 4.402368 + 1.756094 +
7.860448 + 14.034023 + 20.095074 = **−0.473578**; slope = −0.473578/39.428571 = **−0.012011**/day;
×7 = −0.084077 → g = e^(−0.084077) = **0.91936**.
Worked arithmetic for **#3**: x̄ = 3.5, Σ(x−x̄)² = 42; pair form 3.5 × ln(453/472) = −0.143798;
2.5 × ln(503/395) = +0.604265; 1.5 × ln(509/477) = +0.097388; 0.5 × ln(477/434) = +0.047236;
sum **+0.605091**; slope = +0.014407/week → g = **1.01451**.
Worked arithmetic for **#4**: 9964 − 8978 = **986**; 10920 − 9964 = **956**; 956/986 = 0.969574;
√0.969574 = **0.98467**.
Worked arithmetic for **#5**: 8978 − 7200 = **1,778**; 10920 − 8978 = **1,942**; 1942/1778 =
1.092238; ln = 0.088222; /4 = 0.022056 → e^ = **1.02230**.
Worked arithmetic for **#6**: 10920 − 10668 = **252** (4–7 Nov, 4 d); 10668 − 10414 = **254**
(31 Oct – 3 Nov, 4 d); 63.00/63.50 = 0.992126; ln = −0.007905; ×(7/4) = −0.013834 → **0.98626**.
Worked arithmetic for **#8**: 13.712/16.056 = 0.853985; ln = −0.157894; block centres 28 Oct and
(1+3+4+5+6+7)/6 = 4.333 Nov, i.e. 7.333 d apart; ×(7/7.333) = −0.150724 → e^ = **0.86008**.
Worked arithmetic for **#9**: 0.4459 × 0.8858 + 0.4812 × 1.0639 + 0.0728 × 0.90 = 0.394974 +
0.511949 + 0.065520 = **0.972443**.

Sorted: 0.860, 0.901, 0.904, 0.919, 0.943, 0.972, 0.985, 0.986, 1.015, 1.022.
**Median of the ten = (0.943 + 0.972)/2 = 0.9575; geometric mean = 0.9492** (sum of logs
−0.521224, mean −0.0521224).
Dispersion of the logs: Σ squared deviations 0.029375, variance (n−1 = 9) 0.0032639 →
**SD = 0.05713 per week**, against 0.04165 last run and 0.0481 the run before.
**The ensemble has shifted down by about 8 points (median 1.0405 → 0.9575) and its dispersion has
risen by 37 %** — the short-window and structural estimators (0.860–0.919) now disagree in *sign*
with the 4- and 8-week fits (1.015, 1.022). That disagreement is the main reason σ widens at the
longer horizons (§4h).

### 4e. The level, and the truncation question

Daily confirmations 1–7 November (CSV steps, with 2 Nov as the residual): **65, 74, 62, 73, 62, 75,
42**. The spread (42–75) is normal for this series. Six readings of the current weekly level:

* last 7 observed days (1–7 Nov) = **453** → 64.71/day
* mean of the six computable centred 7-day rolling totals = **463.8** → 66.26/day
* last 9 days (30 Oct – 7 Nov): 10920 − 10351 = 569 → 63.22/day → **442.6/week**
* last 14 days (25 Oct – 7 Nov): 956/2 = **478.0/week** → 68.29/day
* last 4 days (4–7 Nov): 252/4 = **63.00/day** → 441.0/week
* last three Saturday weeks (509, 503, 453) mean = **488.3/week** → 69.76/day

The 14-day and 3-week readings are contaminated by the higher October level and the 4- and 9-day
readings by the low anchor day. **I use b₀ = 458 cases/week = 65.43/day**, the midpoint of the
Saturday-block value (453) and the centred rolling mean (463.8); it is within **1.2 %** of both and
**1.1 %** above the realised week. This is a **−7.8 % revision of last run's 71.0/day**, made because
last run's level was ~12 % high against the realisation (§2a).

On right-truncation: the anchor day is internally complete — 7 November's 41 confirmations exactly
equal that day's 41 laboratory positives on 423 samples — so it is a low-volume day, not a partial
one. But it is the week's extreme on both metrics, so I deliberately do **not** let it set b₀, and I
carry the possibility of a one-day catch-up as an upside contribution to the +1 (§4f, §4h).

### 4f. Central path for cases

Weekly factors applied to b₀ = 65.43/day, with block centres 4 Nov (base) → 11.5 Nov (+1) →
19 Nov (+2) → 26 Nov (+3) → 3 Dec (+4). The base-to-+1 centre gap is 7.5 days rather than 7; at a
factor of 0.97 the difference is 0.97^(7.5/7) = 0.9679 against 0.9700, i.e. 0.22 % — absorbed rather
than modelled.

| Block | window | days | weekly factor | daily rate | median new |
|---|---|---|---|---|---|
| base | 1–7 Nov | 7 | — | 64.71 observed / **65.43 used** | 453 observed |
| +1 | 8–15 Nov | **8** | **0.970** | 63.467 | 63.467 × 8 = 507.7 → **508** |
| +2 | 16–22 Nov | 7 | **0.955** | 60.611 | 60.611 × 7 = 424.3 → **424** |
| +3 | 23–29 Nov | 7 | **0.950** | 57.580 | 57.580 × 7 = 403.1 → **403** |
| +4 | 30 Nov – 6 Dec | 7 | **0.945** | 54.413 | 54.413 × 7 = 380.9 → **381** |

Four-week geometric factor: 0.970 × 0.955 = 0.926350; × 0.950 = 0.880033; × 0.945 = 0.831631;
ln = −0.184459; /4 = −0.046115 → **0.95494/week**, i.e. a fade of ~4.5 %/week. That sits just above
the ensemble geometric mean (0.9492) and just below its median (0.9575), and it is **well above**
the four most pessimistic estimators (#8 0.860, #2 0.901, #7 0.904, #1 0.919).

Cumulative: 10920 + 508 = **11,428**; +424 = **11,852**; +403 = **12,255**; +381 = **12,636**.

**The judgment calls, named.**
* **+1 set to 0.970, above the ensemble median of 0.9575 and well above the realised 0.900.** *For a
  steeper fall:* the constant-denominator signal is 0.860; Ituri has three sub-1 weeks and a falling
  treatment-centre census; North Kivu turned over on 27 % more sampling; vaccination more than
  doubled in North Kivu in five days; the 19 October restrictions are now timed into the window;
  spread has been stalled at 67/178 zones for three weeks. *Against:* contact follow-up collapsed to
  75.4 % with an 18 % larger workload; three peripheral laboratories are partly or wholly out of
  action; 2 November is missing entirely and 7 November is the week's extreme, so part of its
  shortfall may land in the +1 window; and the long-window fits are still above 1. **I take a point
  between "flat" and the ensemble, nearer the ensemble**, because for the first time the decline is
  corroborated by the denominator, but the §2c record forbids taking the newest window at face value.
* **The fade at +2…+4 (0.955 → 0.950 → 0.945) rests on dated, identifiable causes rather than on
  extrapolation.** North Kivu's restrictions reach a second generation of confirmations in +1/+2;
  front-line vaccination coverage is compounding in both epicentres; Ituri's two-week ratio is 0.886
  and its bed census is falling. The fade is deliberately *gentle and nearly constant* rather than
  accelerating, because nothing in the data shows acceleration — the November daily counts are a flat
  shelf at ~63–65/day, not a descending ramp.
* **A two-province cross-check of the median.** Taking Ituri at 0.93/week (damping its 0.867 toward 1
  because single-week provincial ratios have alternated repeatedly), North Kivu at 0.96 → 0.95 →
  0.94 → 0.93 (restrictions and vaccination compounding against a still-high bed load) and the small
  provinces at 0.95 flat gives a +1 weighted factor of 0.4459 × 0.93 + 0.4812 × 0.96 + 0.0728 × 0.95
  = 0.414687 + 0.461952 + 0.069160 = **0.9458** — *below* my 0.970. My path is a deliberate blend of
  that build with the "do not believe the newest window" correction.
* **A turning point is now *read from* the data, not imposed.** Two consecutive sub-1 weeks (0.988,
  0.900), both large provinces below 1 in the same week, falling positivity on rising sampling, and a
  falling treatment-centre census are four independent lines pointing the same way. The band still
  spans a return to the October plateau (P75–P95, consistent with #3 1.015 and #5 1.022) and a steep
  resumed decline (P05–P25, consistent with #8 0.860).

**Benchmark checks.**
(a) Implied Rt with the US CDC-cited **average interval between cases of 10–16 days** (mid-point
13 d), Rt = f^(13/7): at +1 the factor is 0.970 → Rt = e^(−0.030459 × 1.857) = **0.945**; on the
four-week geometric 0.95494 → Rt = e^(−0.046115 × 1.857) = **0.918**. The median therefore sits
**just below 1 throughout** — the right statement for an outbreak that has just turned — and far
below the US CDC R0 of 2.51.
(b) **P05 implies Rt ≈ 0.72** (four-week weekly factor (216/458)^(1/4): 216/458 = 0.471616,
ln = −0.751623, /4 = −0.187906 → 0.8287; 0.8287^1.857 = e^(−0.187906 × 1.857) = **0.705**), inside
the 2007 Uganda BDBV post-intervention credible interval (0.50, 0.17–1.15); **P95 implies Rt ≈ 1.21**
((672/458)^(1/4): 672/458 = 1.467249, ln = 0.383472, /4 = 0.095868 → 1.1006; 1.1006^1.857 =
e^(0.095868 × 1.857) = **1.195**), below the 2007 pre-control Rt of 1.55.
(c) Throughput: the median +1 of 63.47/day at the observed 460.67 samples/day implies **13.78 %**
positivity against the observed **13.71 %** — i.e. the median is "current testing volume, current
positivity". The **P95 at +4 of 672/week = 96.0/day** implies ~20.8 % at the current volume, below
the observed national single-day maximum of the last month (21.4 % on 26 October). The **P05 at +4
of 216/week = 30.9/day** implies ~6.7 %, below any national positivity observed in this outbreak —
i.e. the bottom of the band requires either genuine near-elimination of transmission in the two
epicentres or a collapse in sample collection of the kind the Isiro/Kisangani/Buta failures and the
strikes could cause. Both tails are attainable, the lower one only with help from the reporting
system.
(d) At Africa CDC's ~3× under-ascertainment (IHR EC 3–4×) the +4 median cumulative maps to
**≈ 37,900 true cases** (37,900–50,500). Context only; this forecast is of reported counts.

### 4g. Deaths and CFR

Same-window new deaths / new cases on the Saturday blocks: **0.4746, 0.5114, 0.4465, 0.5115, 0.4717,
0.5501, 0.5209, 0.4857**. Pooled trailing ratios, each computed from CSV cumulatives:
* 14 days (25 Oct – 7 Nov): (5323−4841)/(10920−9964) = 482/956 = **0.5042**
* 21 days (18 Oct – 7 Nov): (5323−4561)/(10920−9455) = 762/1465 = **0.5201**
* 28 days (11 Oct – 7 Nov): (5323−4336)/(10920−8978) = 987/1942 = **0.5082**

Crude cumulative CFR: 48.585 % (24 Oct) → 48.753 % (31 Oct) → **48.745 % (7 Nov)** — the first
non-rising week of the outbreak.
Resolved-case CFR: 5323/(5323+2940) = **64.420 %**, essentially unchanged from 64.376 %.
Recoveries 2,824 → **2,940** in seven days = **16.6/day**, *down* from 22.0/day.

**Why the ratio fell, and how far it should go.**
* **It fell to the bottom of its own range, not through it.** 0.4857 is the third-lowest of the eight
  Saturday blocks (0.4465, 0.4717 are lower) and the series has oscillated around ~0.50 all outbreak
  with no trend (eight-block mean 0.4966).
* **The fall is entirely North Kivu.** Ituri's same-window ratio is **0.5495**, identical to last
  week's 0.549. North Kivu's fell **0.526 → 0.4404** — its weekly deaths fell 120 → 96 while its
  cases fell only 228 → 218. North Kivu is the province where front-line vaccination more than
  doubled in five days and where the 19 October restrictions apply.
* **Mix now pushes the national ratio *down*, not up.** North Kivu's share of new confirmations rose
  45.3 % → **48.1 %** and North Kivu now has the *lower* same-window ratio, reversing the mix
  argument that pushed the ratio up in each of the last three runs (its *cumulative* provincial CFR
  of 54.8 % remains above Ituri's 47.2 %, but the marginal week no longer behaves that way).
* **The community share fell slightly** — 117 of 182 reported-day deaths (**64.3 %**) against 66.8 %
  — so the same-window ratio remains close to unbiased (post-mortem community confirmation carries
  zero lag, because death confirmation *is* case confirmation), with the ~36 % intra-CTE fraction
  carrying a real ~one-week lag.
* **On a declining case curve the lagged component biases the same-window ratio *up*, not down.**
  Observing the ratio fall anyway is therefore a conservative signal: the underlying fall is at least
  as large as it looks. I do not, however, project it further down than the data support.
* **Up — capacity and governance.** The Ituri blood stock-out persists (monthly need ~4,900 bags)
  with 35–39 patients in critical condition; the Kasenyi CTE is not reporting owing to the
  health-worker strike; North Kivu still manages 145 of 506 patients outside the CTE/CT; recoveries
  *decelerated* to 16.6/day; peripheral laboratories are failing.
* **Down — response gains.** Front-line vaccination 1,000 → 2,266 in North Kivu and 1,613 → 3,023 in
  Ituri; Ituri occupancy down to 33.8 % with headroom; post-exposure prophylaxis and experimental
  treatment programmes continuing at research scale in Tshopo.

**Central same-window ratio path 0.500, 0.498, 0.496, 0.494.** Construction: the realised 0.4857 and
the 28-day pooled 0.5082 average to **0.4970**; I round to **0.500** at +1 to allow for the mild
mean reversion the series has shown after every low block (0.4465 → 0.5115; 0.4717 → 0.5501) and for
the lag-induced upward bias on a declining curve; then drift down **−0.002/week** as vaccination and
the restrictions compound, but only by 0.002, because the capacity and governance pressures above all
point the other way. This is a **−0.025 to −0.019 shift from last run's 0.525 → 0.513 path**, the
largest single-run revision of the ratio in the series, and it is justified by the fact that the
*provincial* decomposition — not just the national aggregate — moved.

* +1: 0.500 × 507.7 = 253.85 → **254**; cumulative 5323 + 254 = **5,577**
* +2: 0.498 × 424.3 = 211.27 → **211**; cumulative **5,788**
* +3: 0.496 × 403.1 = 199.94 → **200**; cumulative **5,988**
* +4: 0.494 × 380.9 = 188.16 → **188**; cumulative **6,176**

Implied deaths/day: 254/8 = **31.7**, 211/7 = **30.1**, 200/7 = **28.6**, 188/7 = **26.9**, against
**31.4/day** observed over 1–7 November and **37.4/day** over 25–31 October — i.e. the median holds
the current level at +1 and fades with the case curve.
Implied crude cumulative CFR: 5577/11428 = **48.80 %**, 5788/11852 = **48.84 %**, 5988/12255 =
**48.86 %**, 6176/12636 = **48.88 %** — essentially flat against the observed 48.745 %, a much
gentler path than last run's rise of ~0.5 points. Increment CFR over the four weeks
**853/1,716 = 49.7 %**: **inside** the in-repo historical BDBV band of **25–51 %** for the first time
in four runs, and inside this outbreak's own realised weekly range (0.447–0.550).

*Lag treatment.* Deaths are modelled off same-window cases rather than lagged cases because **~64 %
of confirmed deaths in this series are community deaths confirmed by post-mortem swab**, for which
the lag is zero. The remaining ~36 % carry a real lag; on a curve falling ~4.5 %/week that lag would
raise the true same-window ratio by roughly 0.36 × 4.5 % ≈ 1.6 % of the ratio, i.e. ~+0.008 — which
is inside the +0.014 gap between the realised 0.4857 and my 0.500 and is part of why I do not take
0.4857 straight through.

*Where the data were too thin:* **the provincial community/in-care death split is printed for Ituri
and North Kivu but not for the small provinces**, so the provincial death decomposition closes to 207
of the national 220 (§1a(iv)); and **2 November has no provincial, laboratory or community/in-care
split at all**, only an implied national residual.

### 4h. Intervals — coherent percentile paths and the dependence assumed

**Dependence.** The dominant uncertainty is about the **regime** — whether the November turn is a
genuine, sustained decline driven by restrictions and vaccination, or a one-week dip in a reporting
system that has just lost a day, lost 11 points of contact follow-up and lost three peripheral
laboratories. Regimes persist across weeks; week-to-week counting noise is small by comparison
(508 cases per 8-day window implies a Poisson CV of ~4.4 %). I therefore assume the four weekly
increments are **perfectly positively dependent through a single latent draw**: for a standard normal
draw z,

`new_cases(+h) = median_cases(+h) × e^(σ_h z)` with `σ = 0.170, 0.230, 0.290, 0.345`,
`new_deaths(+h) = median_deaths(+h) × e^((σ_h + ρ_h) z) + A_h(p)` with `ρ = 0.048, 0.056, 0.063,
0.070` (same z) and `A` the harmonisation add-on of §4i.

Using the same z for deaths encodes that an upside case path is a detection-degraded,
community-death-heavy path and therefore carries a higher death:case ratio, while a downside case
path is one in which live-case finding collapsed, which also raises the ratio a little; the monotone
choice is the conservative one. Each reported percentile is therefore **one internally consistent
scenario path** in which a path that is low at +1 stays low at +2…+4. Consequently
`cumulative = anchor + Σ new` holds **exactly at every percentile**, and in particular the +1
cumulative quantile equals anchor + the matching +1 new quantile. This is the *widest* coherent
choice for the cumulative (perfect dependence maximises the sum's spread).

**Calibrating the case width.** Week-on-week log ratios of the eight non-overlapping Saturday-ending
weeks (472, 395, 477, 434, 477, 509, 503, 453): −0.178093, +0.188631, −0.094472, +0.094472,
+0.064925, −0.011858, −0.104694. Mean −0.005870; Σ squared deviations 0.100225; variance (n−1 = 6)
0.0167042 → **SD = 0.1293 per week**, essentially unchanged from 0.1333 last run.
Trend uncertainty from the ten ensemble g values of §4d: **SD = 0.05713 per week**.
Mechanical combination at horizon h = √(0.1293² + (h × 0.05713)²) = **0.141, 0.172, 0.214, 0.262**.

**Delivered spreads: σ = 0.170, 0.230, 0.290, 0.345** at +1…+4 — above the mechanical value by
1.21×, 1.34×, 1.35×, 1.32×, i.e. **less inflation than last run** (1.21/1.43/1.50/1.50) even though
three of the four delivered values are larger, because the mechanical value itself rose with the
ensemble dispersion. Reasons the absolute width grows at +2…+4, each tied to something measured this
run: ensemble dispersion **0.0417 → 0.0571**, with the short-window estimators (0.860–0.919) and the
4-/8-week fits (1.015, 1.022) now disagreeing about the sign of growth; a turning point is the point
of maximum model risk, and this one is exactly one week old; contact follow-up fell 11.2 points in
six days; three peripheral laboratories are partly or wholly out of action; and **a whole reporting
day vanished** (2 November). Reasons +1 is held rather than widened: the realised weekly log-SD
barely moved (0.133 → 0.129); the sitrep death chain closes exactly and the case chain to within one
case; and last run's +1, though mis-centred, still landed inside the 50 % band on cases.

A one-week 50 % interval at +1 is ×e^(±0.6745 × 0.170) = ×0.8917 to ×1.1215 and a 90 % interval
×e^(±1.645 × 0.170) = ×0.7561 to ×1.3226; on a +1 median of 508 that is **453–569 (50 %)** and
**384–672 (90 %)**. Note that the 25th percentile, 453, equals the realised 1–7 November total — i.e.
"the 8-day window delivers only as much as the last 7-day window did" is a one-in-four event under
this forecast.

| Path | +1 increment (8 d) | implied four-week weekly g | death:case at +1 → +4 | Scenario |
|---|---|---|---|---|
| **P05** | 384 | 0.829 | 0.461 → 0.440 | The turn is real *and* steep: North Kivu's restrictions and the doubled front-line vaccination hold, Ituri's three-week slide continues, zones start crossing 42 days case-free from the 67/178 that are affected; helped along by a shrinking laboratory network (Isiro, Kisangani, Buta) and the strikes |
| **P25** | 453 | 0.898 | 0.483 → 0.470 | The realised 0.900 weekly ratio simply continues — the structural (#7 0.904), rolling-fit (#1 0.919) and last-week (#2 0.901) estimators are closer to right than my damped median |
| **P50** | 508 | 0.955 | 0.500 → 0.494 | A genuine but gentle decline: the November shelf of ~63–65 cases/day erodes ~4.5 %/week, deaths follow at ~0.50 of cases, crude CFR stays near 48.8 % |
| **P75** | 569 | 1.014 | 0.517 → 0.518 *before* the add-on; unchanged with it (A = 0 at p ≤ 0.75) | The November dip was a reporting dip: contact follow-up at 75 %, a lost reporting day and three failing laboratories hid a plateau that reasserts itself; the 4-/8-week fits (#3 1.015, #5 1.022) are right |
| **P95** | 672 | 1.101 | 0.615 → 0.628 *before* adjustment is 0.540 → 0.554; with the add-on (+50 to `new` at each horizon) as shown | Renewed growth in reported terms — the degraded contact tracing and the strikes degrade control faster than they degrade detection — **plus the Ituri death reconciliation is re-applied in full, adding ~200 to cumulative deaths by +4** |

(The "implied four-week weekly g" column is (new at +4 ÷ 458)^(1/4): P25 302/458 = 0.659389,
ln = −0.416437, /4 = −0.104109 → **0.9012**; P75 481/458 = 1.050218, ln = 0.048998, /4 = 0.012250 →
**1.0123**. P05 uses 216: 216/458 = 0.471616, ln = −0.751623, /4 = −0.187906 → **0.8287**; P95 uses
672: 672/458 = 1.467249, ln = 0.383472, /4 = 0.095868 → **1.1006**.)

**Case increments and cumulatives (19 quantiles).** Increment = 508/424/403/381 (unrounded 507.7,
424.3, 403.1, 380.9) × e^(σ_h z) with z = −1.6449, −1.2816, −1.0364, −0.8416, −0.6745, −0.5244,
−0.3853, −0.2533, −0.1257, 0, +0.1257, +0.2533, +0.3853, +0.5244, +0.6745, +0.8416, +1.0364,
+1.2816, +1.6449.

| | +1 | +2 | +3 | +4 | cum +1 | cum +2 | cum +3 | cum +4 |
|---|---|---|---|---|---|---|---|---|
| lo90 (P05) | 384 | 291 | 250 | 216 | 11,304 | 11,595 | 11,845 | 12,061 |
| lo80 (P10) | 408 | 316 | 278 | 245 | 11,328 | 11,644 | 11,922 | 12,167 |
| lo70 (P15) | 426 | 334 | 298 | 266 | 11,346 | 11,680 | 11,978 | 12,244 |
| lo60 (P20) | 440 | 350 | 316 | 285 | 11,360 | 11,710 | 12,026 | 12,311 |
| lo50 (P25) | 453 | 363 | 331 | 302 | 11,373 | 11,736 | 12,067 | 12,369 |
| lo40 (P30) | 464 | 376 | 346 | 318 | 11,384 | 11,760 | 12,106 | 12,424 |
| lo30 (P35) | 476 | 388 | 360 | 333 | 11,396 | 11,784 | 12,144 | 12,477 |
| lo20 (P40) | 486 | 400 | 375 | 349 | 11,406 | 11,806 | 12,181 | 12,530 |
| lo10 (P45) | 497 | 412 | 389 | 365 | 11,417 | 11,829 | 12,218 | 12,583 |
| **median** | **508** | **424** | **403** | **381** | **11,428** | **11,852** | **12,255** | **12,636** |
| hi10 (P55) | 519 | 437 | 418 | 398 | 11,439 | 11,876 | 12,294 | 12,692 |
| hi20 (P60) | 530 | 450 | 434 | 416 | 11,450 | 11,900 | 12,334 | 12,750 |
| hi30 (P65) | 542 | 464 | 451 | 435 | 11,462 | 11,926 | 12,377 | 12,812 |
| hi40 (P70) | 555 | 479 | 469 | 456 | 11,475 | 11,954 | 12,423 | 12,879 |
| hi50 (P75) | 569 | 496 | 490 | 481 | 11,489 | 11,985 | 12,475 | 12,956 |
| hi60 (P80) | 586 | 515 | 515 | 509 | 11,506 | 12,021 | 12,536 | 13,045 |
| hi70 (P85) | 606 | 539 | 544 | 545 | 11,526 | 12,065 | 12,609 | 13,154 |
| hi80 (P90) | 631 | 570 | 585 | 593 | 11,551 | 12,121 | 12,706 | 13,299 |
| hi90 (P95) | 672 | 619 | 649 | 672 | 11,592 | 12,211 | 12,860 | 13,532 |

Worked examples: P05 at +1 = 507.7 × e^(0.170 × −1.6449) = 507.7 × e^(−0.279633) = 507.7 × 0.756061
= 383.85 → **384**. P95 at +4 = 380.9 × e^(0.345 × 1.6449) = 380.9 × e^(0.567491) = 380.9 × 1.763851
= 671.85 → **672**. P75 at +3 = 403.1 × e^(0.290 × 0.6745) = 403.1 × e^(0.195605) = 403.1 × 1.216046
= 490.19 → **490**. Cumulative check at P95: 10920 + 672 = 11,592; +619 = 12,211; +649 = 12,860;
+672 = **13,532** ✓. Cumulative check at the median: 10920 + 508 = 11,428; +424 = 11,852; +403 =
12,255; +381 = **12,636** ✓.

### 4i. The Ituri death-reconciliation add-on — halved this run

§1a(ii) documents the change in status. Last run the add-on carried a *live* ambiguity: SitRep N°169
(30 October) had published a national confirmed-death cumulative of **5,372** reflecting the
29 October harmonisation that raised Ituri's cumulative confirmed deaths from **3,436 to 3,750
(+314)**, the combiner had blanked the cell, and no later sitrep had resolved it. This run:

* the processed CSV carries **5,058** at 10-30 and the metadata logs *github_retained* against the
  parser's 5,372 — the pipeline has sided with the un-harmonised chain;
* the chain 5,026 → **5,058** → 5,103 → 5,126 → 5,198 → 5,230 → 5,267 → 5,302 → 5,323 is continuous,
  monotone and gap-free;
* **Ituri's own provincial cumulative deaths are 3,594 on 7 November**, i.e. still on the
  un-harmonised track and 156 below the harmonised 3,750 quoted nine days earlier;
* seven further sitreps (N°171, N°173–N°177) have reported Ituri's deaths without re-applying it.

The risk is **not zero** — this outbreak has run documented harmonisation exercises repeatedly (the
June DHIS2 harmonisation, the July Ituri/North Kivu harmonisation, the August Tshopo harmonisation
that added one retrospective case, the October Ituri exercise) and every documented revision has been
**upward** — but it is materially lower than a week ago. I therefore **halve R from 300 to 200**
(the documented +314 discounted for partial re-application and for the fact that ordinary reporting
has absorbed 111 Ituri deaths in the meantime) and **push the onset one step further into the tail**,
applied **only to deaths** — the national *case* series was never disturbed by the harmonisation, so
no case add-on is made.

**Implementation.** Let `a(p)` = 0 for p ≤ 0.75; 0.20 at p = 0.80; 0.45 at 0.85; 0.72 at 0.90; 1.00
at 0.95; and let one quarter of the add-on accrue in each of the four intervals. Then the add-on to
`new` deaths at **every** horizon is `0.25 × 200 × a(p)` = **+0 (hi50), +10 (hi60), +22 (hi70),
+36 (hi80), +50 (hi90)**, and the cumulative add-on at p = 0.95 runs **+50, +100, +150, +200** across
+1…+4 (at p = 0.90: +36, +72, +108, +144; at 0.85: +22, +44, +66, +88; at 0.80: +10, +20, +30, +40).
By construction the add-on is non-negative, non-decreasing in p and non-decreasing in h, so all
required orderings survive and `cumulative = anchor + Σ new` still holds exactly at every quantile.

**Calibration check against an explicit mixture.** Treating re-application as Bernoulli(0.15) over
the four weeks (down from last run's 0.30) with uniform timing (3.75 % per interval) and independent
of z, the marginal P95 of deaths `new` at +4 solves 0.9625·P(base > v) + 0.0375·P(base > v − 300)
= 0.05 with base lognormal (median 188.16, exponent 0.415). At v = 400: ln(400/188.16) = 0.754374,
/0.415 = 1.818 → upper tail 0.0345; ln(100/188.16) = −0.632268, /0.415 = −1.524 → upper tail 0.9362;
total 0.9625 × 0.0345 + 0.0375 × 0.9362 = 0.0332 + 0.0351 = **0.0683**. At v = 440:
ln(440/188.16) = 0.849677, /0.415 = 2.047 → 0.0203; ln(140/188.16) = −0.295742, /0.415 = −0.713 →
0.7621; total 0.9625 × 0.0203 + 0.0375 × 0.7621 = 0.0195 + 0.0286 = **0.0481**. Interpolating, the
mixture P95 is ≈ **434**; my smooth implementation delivers **422**, i.e. about 3 % conservative at
the extreme, against a no-add-on base of **372**. The direction and size of the approximation are the
same as last run's and are recorded rather than corrected.

**Death ρ.** The empirical weekly log-SD of the same-window death:case ratio, computed from the eight
Saturday-block ratios 0.474576, 0.511392, 0.446541, 0.511521, 0.471698, 0.550098, 0.520875, 0.485651
(logs −0.745246, −0.670524, −0.806225, −0.670272, −0.751326, −0.597659, −0.652244, −0.722264; mean
−0.701970; Σ squared deviations 0.030938; variance (n−1 = 7) 0.0044197) is **0.0665** — down from
0.0713 last run. I use ρ = **0.048, 0.056, 0.063, 0.070**. Combined death exponents: **0.218, 0.286,
0.353, 0.415**.

**Death increments and cumulatives (19 quantiles)**, each = median_deaths(+h) × e^((σ_h + ρ_h) z)
plus the add-on, with unrounded bases 253.85, 211.27, 199.94, 188.16:

| | +1 | +2 | +3 | +4 | cum +1 | cum +2 | cum +3 | cum +4 |
|---|---|---|---|---|---|---|---|---|
| lo90 (P05) | 177 | 132 | 112 | 95 | 5,500 | 5,632 | 5,744 | 5,839 |
| lo80 (P10) | 192 | 146 | 127 | 111 | 5,515 | 5,661 | 5,788 | 5,899 |
| lo70 (P15) | 203 | 157 | 139 | 122 | 5,526 | 5,683 | 5,822 | 5,944 |
| lo60 (P20) | 211 | 166 | 149 | 133 | 5,534 | 5,700 | 5,849 | 5,982 |
| lo50 (P25) | 219 | 174 | 158 | 142 | 5,542 | 5,716 | 5,874 | 6,016 |
| lo40 (P30) | 226 | 182 | 166 | 151 | 5,549 | 5,731 | 5,897 | 6,048 |
| lo30 (P35) | 233 | 189 | 175 | 160 | 5,556 | 5,745 | 5,920 | 6,080 |
| lo20 (P40) | 240 | 197 | 183 | 169 | 5,563 | 5,760 | 5,943 | 6,112 |
| lo10 (P45) | 247 | 204 | 191 | 179 | 5,570 | 5,774 | 5,965 | 6,144 |
| **median** | **254** | **211** | **200** | **188** | **5,577** | **5,788** | **5,988** | **6,176** |
| hi10 (P55) | 261 | 219 | 209 | 198 | 5,584 | 5,803 | 6,012 | 6,210 |
| hi20 (P60) | 268 | 227 | 219 | 209 | 5,591 | 5,818 | 6,037 | 6,246 |
| hi30 (P65) | 276 | 236 | 229 | 221 | 5,599 | 5,835 | 6,064 | 6,285 |
| hi40 (P70) | 285 | 245 | 241 | 234 | 5,608 | 5,853 | 6,094 | 6,328 |
| hi50 (P75) | 294 | 256 | 254 | 249 | 5,617 | 5,873 | 6,127 | 6,376 |
| hi60 (P80) | 315 | 279 | 279 | 277 | 5,638 | 5,917 | 6,196 | 6,473 |
| hi70 (P85) | 340 | 306 | 310 | 311 | 5,663 | 5,969 | 6,279 | 6,590 |
| hi80 (P90) | 372 | 341 | 350 | 356 | 5,695 | 6,036 | 6,386 | 6,742 |
| hi90 (P95) | 413 | 388 | 407 | 422 | 5,736 | 6,124 | 6,531 | 6,953 |

Worked examples: P05 at +1 deaths = 253.85 × e^(0.218 × −1.6449) = 253.85 × e^(−0.358588) =
253.85 × 0.698661 = 177.36 → **177**. P95 at +4 deaths = 188.16 × e^(0.415 × 1.6449) + 50 =
188.16 × e^(0.682634) + 50 = 188.16 × 1.979083 + 50 = 372.39 + 50 = 422.39 → **422**. P75 at +2
deaths = 211.27 × e^(0.286 × 0.6745) + 0 = 211.27 × e^(0.192907) = 211.27 × 1.212770 = 256.22 →
**256**. Cumulative check at the median: 5323 + 254 = 5,577; +211 = 5,788; +200 = 5,988; +188 =
**6,176** ✓. Cumulative check at P05: 5323 + 177 = 5,500; +132 = 5,632; +112 = 5,744; +95 =
**5,839** ✓. Cumulative check at P95: 5323 + 413 = 5,736; +388 = 6,124; +407 = 6,531; +422 =
**6,953** ✓.

The implied increment death:case ratio band at +4 runs **0.440 (P05, 95/216)** to **0.628 (P95,
422/672)**, against this outbreak's realised weekly range of 0.447–0.550; the bottom sits a shade
below the realised minimum (a path on which the vaccination and restriction effect on mortality
continues) and the top exceeds the realised maximum **only because of the reconciliation add-on**
(without it, P95 at +4 would be 372/672 = 0.554, essentially the realised maximum). That is the
intended behaviour: the top of the death band is a reporting event, not an epidemiological one.

**How the width changes across horizons, and why.** On the **weekly-new case increment** the 90 %
width as a share of the median runs 288/508 = **56.7 %**, 328/424 = **77.4 %**, 399/403 = **99.0 %**,
456/381 = **119.7 %** — against last run's 56.5 / 75.6 / 93.7 / 110.0 %, i.e. essentially unchanged
at +1 and wider by 2–10 points at +2…+4, for the ensemble-dispersion and turning-point-risk reasons
above. Width grows ~2.1× from +1 to +4.
On the **cumulative cases**, the 90 % width is 288 → 616 → 1,015 → **1,471**, i.e. 1,471/12,636 =
**11.6 %** at +4 (against 13.5 % last run — narrower in relative terms because the median level is
lower and the add-on does not touch cases).
On **deaths new** the 90 % width is 236 → 256 → 295 → **327**, and on **cumulative deaths**
236 → 492 → 787 → **1,114** (**18.0 %** of the +4 median, against 23.0 % last run) — the halving of
the add-on is the main reason this narrowed.

**Asymmetry.** At +4, cases: median 12,636, lo90 12,061 (−575), hi90 13,532 (+896) — a **1.6:1
upside skew** on the cumulative, arising purely from the lognormal in levels plus the fact that a
cumulative series cannot fall. On deaths the skew is **2.3:1** (−337 / +777) because of the add-on.
As in previous runs, **no separate one-sided add-on is applied to cases**.

**Implied cumulative crude CFR at +4 by path:** 5839/12061 = **48.41 %**; 6016/12369 = **48.64 %**;
6176/12636 = **48.88 %**; 6376/12956 = **49.21 %**; 6953/13532 = **51.38 %**, against the observed
48.745 %. **Increment** CFRs over the four weeks: 516/1,141 = **45.2 %** (P05), 853/1,716 =
**49.7 %** (P50), 1,630/2,612 = **62.4 %** (P95; without the add-on 1,430/2,612 = 54.7 %). The P05,
P25 and P50 paths all sit **inside** the in-repo historical BDBV **25–51 %** band — an improvement
on last run, where the median exceeded it — and only the top of the band leaves it, as a reporting
artefact rather than an epidemiological CFR.

## 5. What changed from the prior run, and why

1. **The anchor advances a week to Saturday 2026-11-07 (10,920 / 5,323)**; `new` at +1 is again an
   **8-day bridge** (8–15 Nov), `days_from_anchor` = 8 / 15 / 22 / 29.
2. **The plateau broke.** Per-day case rates 69.4 → 72.6 → 71.9 → **64.7**; per-day death rates
   31.6 → 40.7 → 37.4 → **31.4**. The level moves **497 → 458/week (71.0 → 65.4/day)** and the
   central four-week geometric g moves **0.992 → 0.955**.
3. **The ensemble flipped down and spread out**: median 1.0405 → **0.9575**, geometric mean 1.0241 →
   **0.9492**, dispersion 0.0417 → **0.0571**. The median path is set deliberately *above* the
   ensemble median (+1 factor 0.970 against 0.9575), the mirror image of last run's deliberate
   under-shoot.
4. **The discriminating diagnostic reversed sign again — and this time it corroborates the count.**
   Samples/day 444.9 → **460.7 (+3.5 %)**; positivity 16.06 % → **13.71 % (−14.6 % relative)**. Last
   week's decline hypothesis had to fight a shrinking denominator; this week's does not.
5. **Both large provinces are below 1 in the same week for the first time**: Ituri **0.867** (third
   consecutive, on flat sampling and falling positivity — now a transmission signal, not a
   denominator one) and North Kivu **0.956** (after 1.137 and 1.184, on 27 % *more* sampling).
6. **The death ratio fell to 0.4857** and the ratio path is lowered from **0.525 → 0.513** to
   **0.500 → 0.494**. The fall is entirely North Kivu (0.526 → 0.440); Ituri's is unchanged at 0.549.
7. **σ held at +1 and widened at +2…+4** (0.170/0.225/0.275/0.320 → **0.170/0.230/0.290/0.345**)
   because a one-week-old turning point is the point of maximum model risk and the estimators now
   disagree about the sign; ρ narrowed slightly (0.050–0.072 → **0.048–0.070**).
8. **The Ituri death add-on is halved to +200 and moved into the top quartile only**, because the
   pipeline resolved 10-30 to the un-harmonised **5,058** and the harmonised Ituri level has not
   reappeared in seven sitreps.
9. **Two new data pathologies, carried openly**: **no 2 November sitrep or CSV row exists at all**
   (§1a(v)), and the one-case GitHub/parser conflict at 11-06 shifts the CSV's 6–7 November daily
   steps by one relative to the sitreps (§1a(i)). Neither affects the weekly endpoint differences.
10. **New qualitative shocks carried as width, not median:** contact follow-up down to **75.4 %** on
    6 November with an 18.4 % larger workload; laboratory equipment failures at Isiro, Kisangani and
    Buta (the last unable to analyse any sample on 3–4 November); the persisting Ituri blood
    stock-out; the Tshopo health-personnel strike and the non-reporting Kasenyi CTE.
11. **A new, explicitly favourable item in the median**: front-line vaccination coverage in North
    Kivu went **1,000 → 2,266 of 7,105 (31.9 %)** in five days and in Ituri **1,613 → 3,023**, with
    3,000 further Ervebo doses received at Isiro. This is the first run in which pharmaceutical
    coverage is large enough and fast-moving enough to enter the central fade rather than only the
    lower intervals — though still as a contributory reason, not a quantified effect (§6.8).

## 6. Assumptions and where the data were too thin

1. **Reported ≠ true.** Africa CDC puts the true epidemic at ~3× reported and the IHR Emergency
   Committee at 3–4×. §4c argues that detection *volume* improved this week (+3.5 % sampling) while
   detection *reach* deteriorated (contact follow-up 86.6 % → 75.4 %, three peripheral laboratories
   impaired, a lost reporting day). This forecasts the *reported confirmed* series only, and says
   nothing about curve-shape change in true incidence, spillover, or under-ascertainment.
2. **The anchor is the processed CSV's own last row**, sourced from the INSP sitrep fallback
   (SitRep N°177, the `final_corrige` file). No PDF in this repo has `downloaded_report: true`, so
   every INSP value here is a parse or a narrative quotation, not a read of the source document.
   **The web-research mount was not refreshed this run**, so there are no new third-party
   reproductions of the series to corroborate the November values — the three exact reproductions
   cited last run (AP/NBC, Manila Times, Türkiye Today, Radio Okapi) all pin October dates. This is a
   genuine corroboration gap for the November week and is part of why σ at +1 was not narrowed.
3. **The 10-30 death value is taken as 5,058**, the pipeline's own resolution of the GitHub/parser
   conflict, and the 5,372 harmonised figure is treated as withdrawn (§1a(ii), §4i).
4. **2 November has no record anywhere** (§1a(v)). Its 74 cases and 38 deaths are residuals from the
   1 Nov → 3 Nov cumulative steps; no provincial, laboratory or community/in-care split exists for
   that day, so the week's laboratory positivity is computed on six days and the sensitivity to the
   seventh is quoted (13.71 % vs 14.05 %).
5. **One disagreement with the series is carried openly** (§1a(i)): 6 and 7 November, CSV steps 75
   and 42 against sitrep 76 and 41. I use the CSV, as the spec requires; the weekly total is
   unaffected.
6. **The anchor day is the week's extreme on both metrics** (§1a(vi)). I treat it as genuine but do
   not let it set the level; if part of it is reporting lag, the catch-up lands in the +1 window and
   the realisation moves toward my hi10–hi30.
7. **CFR mechanism.** Deaths are modelled off same-window cases at 0.500–0.494, not off a lagged
   infection-fatality logic, because ~64 % of confirmed deaths here are post-mortem community
   confirmations for which death and case confirmation coincide; the ~36 % lagged fraction is
   quantified at ~+0.008 on the ratio on a 4.5 %/week declining curve (§4g) and is one reason the
   path sits above the realised 0.4857.
8. **Vaccine and therapeutics enter the central fade only qualitatively.** Coverage is
   front-line-worker targeted and still far short of targets (North Kivu 2,266 of 7,105; Ituri 3,023;
   Bas-Uélé 2,000 of 13,202; Tshopo's waves showing falling reporting completeness); the in-repo
   position is that WHO regards ERVEBO as licensed for Zaire ebolavirus only and that efficacy
   against Bundibugyo in humans is unknown, with the Ituri work research-scale. Nothing in the repo
   quantifies a vaccine effect on reported incidence, so it contributes to the *direction* of the
   fade and to P05–P25 at +3/+4, not to a calculated effect size.
9. **North Kivu's 19 October restrictions enter the median at +1…+2 only**, on the
   generation-interval argument (US CDC average interval between cases 10–16 days), and only as part
   of the 0.955/0.950 fade. The repo records the measures but nothing quantifies adherence or effect.
10. **The strikes, the blood stock-out, the laboratory failures, the lost reporting day and the
    collapse in contact follow-up are carried as width, not as a median adjustment.** No source
    quantifies the share of case-finding they remove.
11. **Mobility used qualitatively only.** The mirror is unchanged since 2026-07-27 for a fifteenth
    week; its only outbreak-overlapping layers end 2026-06-08. No mobility number enters a DRC-only
    count forecast.
12. **Too thin for a defensible separate forecast:** province-level series as standalone forecasts
    (Haut-Uélé, Tshopo and Nord-Ubangi together contributed 33 cases in the base block, with
    documented laboratory failures in all three, so their 0.786 ratio is not extrapolated); the
    suspected series (`national_cumulative_suspected_deaths` stops 2026-07-11,
    `national_cumulative_suspected_cases` 2026-08-04); the provincial community/in-care death split
    for the small provinces (the 13-death residual in §1a(iv)); any spatial metapopulation forecast,
    for the mobility reasons above; and **8 and 9 November**, which are in the past but have no
    reported value anywhere in this repository and are therefore forecast rather than observed.
13. **Uganda, France, Germany, Kenya and Nigeria are not forecast here.** Uganda is `ended` (20 cases
    / 2 deaths, declared over 28 July 2026); the others are exported/medevac records. Cross-border
    risk belongs to the spillover forecast.

## 7. Self-check

* **Ordering** `lo90 ≤ lo80 ≤ … ≤ lo10 ≤ median ≤ hi10 ≤ … ≤ hi90` holds on all 16 rows (each case
  row is monotone in the single latent draw z by construction; each death row adds a non-negative,
  non-decreasing-in-p add-on, so monotonicity survives — verified value by value against the tables
  in §4h and §4i); all values are **non-negative integers**.
* **`new` covers the bridging interval at +1 and 7 days at +2…+4** — the anchor 2026-11-07 is a
  Saturday, so the +1 window (8–15 Nov) is **8 days**; +2 (16–22 Nov), +3 (23–29 Nov) and +4
  (30 Nov – 6 Dec) are 7 days each; `days_from_anchor` = **8 / 15 / 22 / 29**.
* **Cumulative ≥ anchor everywhere** (minimum 11,304 ≥ 10,920 cases and 5,500 ≥ 5,323 deaths) and
  **non-decreasing across horizons** at every quantile (e.g. lo90 cases 11,304 → 11,595 → 11,845 →
  12,061; hi90 deaths 5,736 → 6,124 → 6,531 → 6,953).
* **`+1` cumulative = anchor + `+1` new at every quantile.** Worked: 10920+384 = 11304;
  10920+453 = 11373; 10920+508 = 11428; 10920+569 = 11489; 10920+672 = 11592; 5323+177 = 5500;
  5323+219 = 5542; 5323+254 = 5577; 5323+294 = 5617; 5323+413 = 5736. And
  `cumulative = anchor + Σ new` holds at every quantile at every horizon: e.g. median cases
  10920+508 = 11428, +424 = 11852, +403 = 12255, +381 = 12636; hi90 cases 10920+672 = 11592,
  +619 = 12211, +649 = 12860, +672 = 13532; lo90 deaths 5323+177 = 5500, +132 = 5632, +112 = 5744,
  +95 = 5839; median deaths 5323+254 = 5577, +211 = 5788, +200 = 5988, +188 = 6176; hi50 deaths
  5323+294 = 5617, +256 = 5873, +254 = 6127, +249 = 6376.
* **Interval widths increase with horizon.** Cases cumulative 90 % width **288 → 616 → 1,015 →
  1,471**; 50 % width **116 → 249 → 408 → 587**. Cases *new* 90 %: 288 → 328 → 399 → 456; 50 %:
  116 → 133 → 159 → 179. Deaths cumulative 90 %: **236 → 492 → 787 → 1,114**; 50 %: 75 → 157 →
  253 → 360. Deaths *new* 90 %: 236 → 256 → 295 → 327; 50 %: 75 → 82 → 96 → 107.
* **16 rows** (2 metrics × 2 types × 4 horizons), `country` = DRC on every row; header matches the
  required schema exactly:
  `forecast_date,anchor_date,days_from_anchor,country,metric,type,horizon,horizon_date,lo90,lo80,lo70,lo60,lo50,lo40,lo30,lo20,lo10,median,hi10,hi20,hi30,hi40,hi50,hi60,hi70,hi80,hi90`.
* **Benchmarks.** Implied Rt (US CDC average interval between cases 10–16 d, mid-point 13 d, from the
  four-week weekly factors of §4h): P05 ≈ **0.71**, P25 ≈ **0.82**, **P50 0.95 at +1 then 0.92**,
  P75 ≈ **1.02**, P95 ≈ **1.20** — the centre just below 1 as a newly-turned curve requires, the
  bottom inside the 2007 Uganda BDBV post-intervention credible interval (0.17–1.15), the top below
  the 2007 pre-control Rt of 1.55 and far below the US CDC R0 of 2.51. Implied cumulative crude CFR
  at +4: 48.41 / 48.64 / 48.88 / 49.21 / 51.38 % against the observed 48.745 %. The upper case tail
  is reachable within the observed national laboratory throughput of ~461 samples/day (P95 at +4
  ≈ 20.8 % positivity, below the observed single-day maximum of 21.4 %); the lower tail (≈ 6.7 %)
  requires either near-elimination in the epicentres or a collapse in sample collection, and is
  flagged as such.
* Every figure above traces to one of the files listed in §1; the daily chain, the provincial splits,
  the community/intra-CTE death splits and the laboratory positives are each reconciled in §1a; no
  current-outbreak figure is carried from memory or from outside this repository. All arithmetic in
  this file was done by hand; no code was run.
