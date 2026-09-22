# Four-week numbers forecast — 2026 Bundibugyo (BDBV) outbreak, DR Congo (+ Uganda, closed)

**forecast_date:** 2026-09-22 (from run context; no clock available)
**Output:** `/home/user/Ebola-Forecast-Claude-all-data/forecasts/numbers/2026-09-22.csv`
**Prior companion:** `reasoning/2026-09-15_numbers-forecast.md` (+ the seven earlier runs) — used as a
prior and scored in §2, not copied.

**The central call this run is a turn: a declining national curve at roughly −6 %/week on average
over the four weeks, after a −20.8 % observed week.** The 7-day rolling confirmed-case total fell on
every one of the seven days from the 12 September peak — **596 → 572 → 588 → 561 → 533 → 519 → 501 →
472** — and the Saturday-to-Saturday week fell **596 → 472**. The structural reason is the mirror image
of last week's: **North Kivu halved (269 → 133 confirmed cases, −50.6 %) on a laboratory denominator
that grew** (146.5 → 156.4 samples/day) with **positivity collapsing from 24.4 % to 12.1 %**, which is
the signature of a real fall in incidence, not of contracting detection. **Ituri was flat in reported
terms (289 → 298) but on a laboratory denominator 39 % smaller** (305.8 → 187.3 samples/day) with
positivity rising 14.1 % → 22.7 % — the signature of a *constrained* denominator, which is why my
median does not extrapolate the full −21 % forward.

**Reported direction is now broadly agreed across the authoritative in-repo voices, with MSF
dissenting.** Health Minister Kamba (15 Sep) puts **Rt at 0.9, down from 1.2–2.0**; Muyembe (14 Sep,
Bunia) says Ituri's indicators are regressing; **WHO's Tedros (16 Sep)** sees "encouraging signs of
gaining ground in the most affected parts of Ituri" while insisting the epidemic still grows and
kills; the **UN (16 Sep)** says transmission has been gradually slowing since a mid-August peak; and
**WHO external situation report 18 (data as of 13 September) measures a national −6.1 % over 21-day
periods**. Against that, **MSF (19–21 Sep)** says undetected transmission chains are already
established in the main hotspots and that judging the epidemic controlled because treatment centres
receive fewer patients would be a mistake. I follow the counts, which fell; MSF's reading plus the
Ituri laboratory contraction are what keep the upper tail fat.

**Basis:** reported **laboratory-confirmed** cases and **confirmed** deaths only. Suspected/probable
excluded. `national_cumulative_suspected_deaths` still stops at **2026-07-11** and
`national_cumulative_suspected_cases` at **2026-08-04** (`DRC_numerical_data_daily_metadata.json`), so
a suspected-series forecast remains undefensible.

---

## 1. Sources actually read this run

| File | What I took from it |
|---|---|
| `data/processed/DRC_numerical_data_daily.csv` | DRC daily cumulative confirmed cases/deaths/recoveries, 2026-05-14 → **2026-09-18**. Six new rows since last run: 09-13 **7258/3510/1726**, 09-14 **7345/3545/1753**, 09-15 **7404/3577/1776**, 09-16 **7475/3605/1798**, 09-17 **7541/3639**/(blank), 09-18 **7614/3676**/(blank). No negative daily steps, no column-shifted rows |
| `data/processed/DRC_numerical_data_daily_metadata.json` | Provenance (INSP sitreps via the INRB-UMIE/BDBV2026-Data GitHub CSVs). GitHub CSVs `latest_date` **2026-09-16**, `latest_value` **7475 / 3605 / 1798** — matching the combined CSV exactly. `insp_fallback` for **2026-09-18** = SitRep **N°127** (`https://insp.cd/sitrep-n127-mvebdb-18-09-2026/`, PDF `SitRep_MVEBDB_127_18_09_2026.pdf`, `downloaded_report: false`) giving **7614 / 3676**; `insp_gap_fallbacks` adds 09-14 = N°123 → 7345/3545 and 09-17 = N°126 → 7541/3639. **Parse-quality flag repeated:** the 09-17 fallback again emitted `national_cumulative_recovered_cases: "7"` (as the 09-12 one did); the combined CSV correctly drops it (blank) |
| `data/spread-summaries/spread_summary.json` | Day-by-day INSP/WHO narrative now to **2026-09-19** — one day beyond the numeric CSV. DRC record `status: "active"`, `last_confirmed_case_date 2026-09-19`. **INSP SitRep N°128 for the reporting day of 19 September 2026: 58 new confirmed cases nationally, including 13 community deaths confirmed by post-mortem swab together with 10 confirmed intra-CTE deaths, national cumulative 7,672 confirmed cases and 3,699 confirmed deaths (CFR 48.2 %)**; new cases Ituri (38), North Kivu (14), Haut-Uélé (5), Tshopo (1); **63 of 167 affected health zones (37.7 %), 246 of 3,104 health areas (7.9 %), seven provinces**; no new health zone in 24 h. Province records: **Ituri 5,913 / 2,703 (CFR 45.7 %), 28 of 36 health zones (77.8 %); North Kivu 1,402 / 850 (CFR 60.6 %), 16 of 34 health zones.** **WHO external situation report 18 (data as of 13 September) is new: 7,258 / 3,510 across 62 health zones in seven provinces; over 24 Aug–13 Sep 1,674 confirmed cases nationally, −6.1 % on the preceding 1,782; Ituri −25.0 % (1,338 → 1,004), Haut-Uélé −16.7 % (120 → 100), Nord-Kivu +76.1 % (314 → 553), Tshopo 8 → 13, Bas-Uélé 2 → 3, one case in Sud-Ubangi; 49 of the 62 affected health zones (79.0 %) reported ≥ 1 case in that period and 13 (21.0 %) none.** Border zones: **Mutwanga (Mpondwe corridor) active, last confirmed case 2026-09-17**; **Mahagi now `ended`** (27 Jul), **Ariwara `silent`** (17 Aug), Aru active (28 Aug). Uganda record `status: "ended"`, `last_confirmed_case_date 2026-06-21`; Kampala and Wakiso `ended` |
| `data/npi-summaries/npi_summary.json` | **Provincial samples analysed and positives, every day 13–19 September** (the discriminating series, §4c); national **alert cascade daily to 19 September**; contact follow-up daily to 19 September; **Ituri safe-burial pillar: 68 death alerts on 13 Sep rising to 104 on 18 Sep and 99 on 19 Sep, 81 of 97 burials done and 67 of 79 bodies swabbed on 19 Sep, 12 (15.2 %) unswabbed**; points of entry **100 % functional on 16–17 September**, 291,557 travellers on 17 Sep, 97.8 % screened; WHO: 13,709 alerts 7–13 September |
| `data/pharma-summaries/pharma_summary.json` | Daily beds/occupancy/admissions to **19 Sep**. **Ituri 1,015 beds with 472 → 485 → 461 → 442 → 430 → 434 → 439 patients (46.5 → 43.3 % occupancy)**; **North Kivu 332 → 348 → 373 → 376 → 403 → 392 → 376 patients, of whom 218 in standard structures for 228 beds (95.6 %) on 19 Sep** (the province's headline over-saturation was 145.6 % on 13 Sep); Haut-Uélé 136 → 138 beds at 43–56 %. Ituri admissions/exits 19 Sep: 85 in, 74 out including 13 recoveries. Ervebo: **Tshopo 2,810 of 11,703 targeted (24.0 %) by 17 Sep**; **North Kivu received cold-chain equipment on 18 Sep**; **Sud Ubangi acquired 300 doses**; Isiro CTE works suspended |
| `data/context-summaries/context_summary.json` | Contact follow-up and capacity narrative; NK ambulance and referral constraints; the internally inconsistent INSP follow-up denominators (also visible in `npi_summary.json`, §1a) |
| `data/web_research/effectiveness_summary.json` | **15 Sep: Health Minister Roger Kamba — epidemic under control, peak passed, reproduction number down to 0.9 from 1.2–2.0, average daily confirmed cases down from ~120 at the peak to ~80.** **14 Sep: Muyembe in Bunia — Ituri's indicators regressing**, while asking for funding to keep ambulances running and pay health workers. **16 Sep: Radio Okapi — UN humanitarian coordinator Julien Harneis calls it premature to declare the peak passed.** **16 Sep: Africa CDC's Placide Mbala — progress remarkable but uneven, some Ituri zones showing slight increases, the North Kivu curve still ascending; national contact follow-up ~80 % against a 95–100 % target.** **19 Sep: Ervebo vaccination finally launched in the epicentre — Bunia and Mongbwalu health zones, Ituri**, the military governor taking the first dose; 3,771 vaccinated nationally as of 17 September (3,063 Tshopo, 708 Bas-Uélé), i.e. still ~7.5 % of the 50,000 frontline doses. **16 Sep: doctors in several Sud-Ubangi health zones began a "dry strike" suspending all activities**; the **Damas (Djugu, Ituri) stoppage from 13 September** continues from last week. **19–20 Sep: MSF describes Bambu-zone facilities as already under strong pressure and calls for urgent UN/WHO operational scale-up** |
| `data/web_research/other_findings_summary.json` | **20 Sep: MSF (Anthony Kergosien, Bunia) — believing the epidemic is under control would be an error; undetected transmission chains appear already established in the main hotspots.** **16 Sep: WHO's Tedros — encouraging signs of gaining ground in the most affected parts of Ituri, epidemic still grows and kills; North Kivu weekly cases nearly doubling.** **Independent corroboration of the series: PBS News (19 Sep) and Xinhua/The Peninsula (20 Sep) report 7,541 confirmed cases, 3,639 deaths and 1,823 recoveries, CFR 48.3 % — the CSV's 2026-09-17 row to the unit** (the outlets date it "as of Saturday 19 September", a two-day labelling lag). **17 Sep: Uganda has closed the Kasindi crossing with Beni, North Kivu, as part of its Ebola measures** |
| `data/web_research/acceptance_summary.json` | **14 Sep: several community deaths each day in Bule (Djugu, Ituri), teams struggling to secure bodies and sample them.** 20 Sep: **15 patients cured at the Logo treatment centre (Mahagi territory); the Logo health zone currently has neither a confirmed nor a suspected case.** 16 Sep: two women discharged cured from Katwa CTE. 19–21 Sep: first health-worker reactions to the Bunia Ervebo launch mixed rather than enthusiastic. 13 Sep: Uganda's education ministry requires 21 days of supervised quarantine for pupils arriving from DR Congo |
| `data/web_research/flexible_summary.json` | **Scoping review giving a historical BDBV case-fatality range of 25 % to 51 %.** **2007 Uganda BDBV reanalysis (16 Sep 2026): 110 confirmed/probable cases, 37 deaths; Rt 1.55 (95 % CrI 1.02–2.36) before control and 0.50 (0.17–1.15) after; under-ascertainment-adjusted CFR 31.4 % pre-intervention and 25.1 % post.** US CDC branching-process **R0 2.51 (IQI 2.27–2.82)** with average interval between cases 10–16 days; Lancet ID stochastic SEIRD (calibrated to 598 cases at 8 June). **Pathoplexus/LAPIS queried 22 September: still 847 'Bdbv-2026' sequences, latest sample collection date unchanged at 6 September — no new genomes in the week.** UN OCHA FTS queried 22 September: DRC 2026 plan revised requirement **US$2.13 bn**, funded **US$1.058 bn (49.6 %)** |
| `data/raw/bdbv2026_mobility_data/README_bdbv2026_mobility_data.md` | Manifest `checked_at` **2026-07-27T00:18:32Z** — **unchanged for an eighth week**. IDP matrices end 2025-12-22; the March Flowminder inflow/outflow files are byte-identical (directionally unusable); short-trip origin rows repeat one cohort profile. Only the static Uganda PoE vector is used numerically (§7) |
| `data/raw/bdbv2026_mobility_data/data/cross-border-movements/processed/cross_border__poe_passengers__static.csv` | Mean weekly passengers into Uganda by DRC border health zone: Kamango/Busunga 9,158; **Mutwanga/Mpondwe 7,326**; Mahagi/Goli 4,150; Aru/Vurra 3,964; Ariwara/Odramacaku 3,137; Boga/Ntoroko 1,846; Binza/Busanza 919 |
| `data/processed/uganda/numerical_data_uganda_cases.csv` | Uganda daily new/cumulative confirmed, 2026-05-15 → **2026-07-28**; 0 new on all 37 days from 22 June to 28 July |
| `data/processed/uganda/numerical_data_uganda_numerical_values.csv` | Uganda snapshot rows for 2026-07-21 and **2026-07-28**: `cumulative_confirmed_cases 20`, `cumulative_deaths 2`, `recoveries 18`, `imported_cases 15`, `local_cases 5`, `contacts_listed_all_time 831`, `contacts_completed_21_day_follow_up 821`, `active_contacts_under_follow_up 0`, `total_persons_tested 3525` |
| `data/processed/uganda/numerical_data_uganda_metadata.json` | `dashboard_as_of_date 2026-07-28`, **"Updated 56 days ago"** — 28 July + 56 days = **22 September**, consistent to the day with this run date. The dashboard has not refreshed since 28 July |

### 1a. Reconciling disagreeing in-repo sources

**(i) The anchor is one day newer than the numeric CSV, and it closes to the unit against it.**
`spread_summary.json` quotes INSP **SitRep N°128 for the reporting day of 19 September 2026**:
58 new confirmed cases, 13 community deaths confirmed by post-mortem swab + 10 confirmed intra-CTE
deaths, cumulative **7,672 / 3,699**. The CSV's last row (2026-09-18, from SitRep N°127 per the
metadata `insp_fallback`) is **7,614 / 3,676**. 7,614 + 58 = **7,672** ✓ and 3,676 + (13 + 10) =
**3,699** ✓. Both come from the same authority (INSP, the national institute of public health), so the
newer one is used; the CSV row is the immediately preceding link in the same chain. *If a reader
prefers the CSV's own last row as anchor, the whole path shifts back by one day and by 58 cases /
23 deaths — inside the +1 50 % interval either way.*

**(ii) The whole week closes to the unit, with no dump and no interpolation.**
Cases 7200 +58 = 7258 +87 = 7345 +59 = 7404 +71 = 7475 +66 = 7541 +73 = 7614 +58 = **7,672**.
Sum of daily increments **472** = 7672 − 7200 ✓.
Deaths 3475 +35 = 3510 +35 = 3545 +32 = 3577 +28 = 3605 +34 = 3639 +37 = 3676 +23 = **3,699**.
Sum **224** ✓.
**Provincial splits for the same seven days (from the sitrep quotations):**
Ituri 44+57+35+41+37+46+38 = **298**, matching cumulative 5,615 → **5,913** ✓;
North Kivu 12+21+21+27+20+18+14 = **133**, matching 1,269 → **1,402** ✓;
residual (Haut-Uélé + Tshopo + Bas-Uélé) 2+9+3+3+9+9+6 = **41**.
298 + 133 + 41 = **472** ✓.
Deaths: Ituri 24+21+18+20+19+27+15 = **144** (2,559 → 2,703 ✓); North Kivu 11+11+13+7+9+6+7 = **64**
(786 → 850 ✓); residual **16**. 144 + 64 + 16 = **224** ✓.
Community / intra-CTE national death split 13–19 Sep: community 23+26+16+18+16+25+13 = **137**,
intra-CTE 12+9+16+10+18+12+10 = **87**; 137 + 87 = **224** ✓.
**No harmonisation dump anywhere in the week.**

**(iii) The laboratory positives equal the confirmations, province by province, day by day.** Ituri
positives 44, 57, 35, 41, 37, 46, 38 and North Kivu positives 12, 21, 21, 27, 20, 18, 14 (from
`npi_summary.json`) are *identical* to the provincial new-case counts in `spread_summary.json` for the
same days. Two independently summarised pillars of the same sitreps agree to the unit, so the case
series and the denominator series in §4c are mutually consistent.

**(iv) Third-party corroboration of the level.** PBS News (19 Sep) and Xinhua via The Peninsula
(20 Sep) publish **7,541 / 3,639 / 1,823 recoveries, CFR 48.3 %** — exactly the CSV's 2026-09-17 row
on cases and deaths, with a recoveries figure two days newer than the CSV's last attested 1,798
(2026-09-16). The outlets label it "as of Saturday 19 September", a two-day dating lag; I use the
INSP date, not the outlet date.

**(v) WHO report 18 vs INSP daily data — a window difference, not a contradiction.** WHO's 21-day
comparison ends **13 September** and therefore records North Kivu at **+76.1 %**; the INSP daily data
for **14–19 September** is newer and records North Kivu's halving. Likewise Tedros (16 Sep), Africa
CDC (16 Sep) and MSF (20 Sep) describing North Kivu as rising or "close to half of new confirmed
cases" are all consistent with the week to 12 September (NK was 45.1 % of national confirmations that
week; it is 28.2 % in the week to 19 September). Where the windows overlap, WHO's 7,258 / 3,510 as of
13 September is **identical** to the CSV row for 2026-09-13 ✓, and WHO's 62 affected health zones on
13 September is consistent with INSP's 63 on 19 September.

**(vi) Contested qualitative sources, and how they are treated.** Government/INRB/WHO-DG/UN all
report slowing; **MSF explicitly dissents** ("undetected transmission chains appear already
established"; "believing the epidemic is under control would be an error", 20 Sep). Neither is a
count. I follow the counts (which fell 20.8 % week-on-week) and carry MSF's reading as the P75/P95
scenario. INSP's own contact-follow-up numbers remain internally inconsistent (e.g. 78.6 % on 13 Sep
against 85.6 % weekly average in the same report, and 26,373 vs 27,905 vs 35,158 denominators across
consecutive days), so contact-tracing percentages move no part of the median.

## 2. Scoring the prior (2026-09-15 run, +1 horizon = 2026-09-20)

The prior's +1 target was Sunday 20 September, an 8-day increment (13–20 Sep) from the 12 September
anchor. Observed 13–19 September = **472 cases** and **224 deaths**. The 20 September carry uses the
observed Sunday share: Sunday confirmations were 70 (23 Aug), 59 (30 Aug), 82 (6 Sep) and 58
(13 Sep), i.e. 0.861, 0.784, 0.964 and 0.861 of their week's daily mean, mean ratio **0.868**; the
week to 19 September averaged 472/7 = 67.4/day, so I carry **≈ 58 cases**. Deaths at the week's 0.475
ratio ≈ **28**.

| Quantity (20 Sep, 8 d) | Prior median | lo50–hi50 | lo90–hi90 | Observed 13–19 Sep + est. 20 Sep | Verdict |
|---|---|---|---|---|---|
| DRC cases new | 725 | 665–800 | 575–940 | 472 + ≈ 58 = **≈ 530** | **below lo90** |
| DRC cases cumulative | 7,925 | 7,865–8,000 | 7,775–8,140 | **≈ 7,730** | **below lo90** |
| DRC deaths new | 355 | 310–400 | 265–490 | 224 + ≈ 28 = **≈ 252** | **below lo90** |
| DRC deaths cumulative | 3,830 | 3,785–3,875 | 3,740–3,965 | **≈ 3,727** | **below lo90** |
| Uganda cases / deaths | 20 / 2 | 20 / 2 | 20–22 / 2–3 | 20 / 2 | median exact |

**The worst round of the eight, and a 90 %-interval miss on the low side.** Eight-round record of the
central weekly growth assumption:

| Run | Central weekly g assumed | Delivered | Error direction |
|---|---|---|---|
| 2026-07-28 | strongly rising | slower | 1.39× **high** |
| 2026-08-04 | falling | rising | **low** |
| 2026-08-11 | 0.97 | 1.19 | **low** |
| 2026-08-18 | 1.07 | 0.87 | **high** |
| 2026-08-25 | 1.00 | 0.92 | slightly **high** |
| 2026-09-01 | 0.95 | 1.11 | **low** |
| 2026-09-08 | 0.99 | 1.059 | slightly **low** |
| 2026-09-15 | 1.0385 | **0.792** | badly **high** |

Four low, four high. The failure mode is unchanged — over-reacting to the last one or two windows —
and last week it bit in the *upward* direction: two rising weeks were read as a regime, and the regime
reversed immediately. Two corrections follow. (a) The ensemble of independent growth estimators is
retained and extended to **ten** (§4d), and the median is set between the ensemble median and mean
rather than at the last observed ratio. (b) **Interval widths on the weekly increment are raised
materially** (§4h): the mechanical volatility estimate is now 0.128/week in log space (up from 0.105)
and the cross-estimator trend dispersion is 0.094/week (up from 0.029), because the ensemble now
genuinely spans 0.78 to 1.00. Last week's increment bands were too narrow; this week's are at or
above the mechanical combination at every horizon.

## 3. Frame

* **Weekly reporting week-ending = Sunday. Re-verified from first principles.** 2024-01-01 was a
  Monday; 2024 is a leap year (366 d, 366 mod 7 = 2) → 2025-01-01 Wednesday; 2025 = 365 d (mod 7 = 1)
  → **2026-01-01 Thursday**. Day-of-year of 2026-09-27 = 31+28+31+30+31+30+31+31+27 = 270;
  (270−1) mod 7 = 269 mod 7 = 3; Thursday + 3 = **Sunday** ✓. Same remainder 3 for 10-04 (doy 277),
  10-11 (284) and 10-18 (291) ✓. forecast_date 2026-09-22 is doy 265, (265−1) mod 7 = 264 mod 7 = 5 →
  **Tuesday** ✓ (matches the stated Tuesday cadence); the anchor 2026-09-19 is doy 262, remainder 2 →
  **Saturday**; the CSV's last row 2026-09-18 is doy 261, remainder 1 → **Friday**. Corroboration: WHO
  weekly external situation reports 16, 17 and 18 carry data "as of" 30 August (doy 242, remainder 3),
  6 September (249) and 13 September (256) — all Sundays ✓.
* **Horizons** (the next four Sunday week-endings on/after 2026-09-22): **+1 = 2026-09-27,
  +2 = 2026-10-04, +3 = 2026-10-11, +4 = 2026-10-18.** The DRC anchor 2026-09-19 is a **Saturday**, so
  the **+1 increment spans 8 days** (20–27 Sep) and +2…+4 are clean 7-day steps. `+0` = anchor_date,
  so cumulative = anchor + running sum of weekly-new by construction, **at every percentile**.
* **Affected countries with active/ongoing transmission: DRC only.** The country-level records in
  `spread_summary.json` are DRC (`active`, last confirmed case 2026-09-19), Uganda (`ended`, last
  confirmed case 2026-06-21), France (single medevac case, 24 June) and Germany (medevac, no dates).
  Uganda's MoH declared its outbreak over on 28 July 2026 and its two sub-national records (Kampala,
  Wakiso) are also `ended`. Uganda is *closed*, not contained-but-not-closed. I still emit its 16 rows
  for continuity with the eight prior runs and because a high-volume border corridor remains active
  (§7) — but explicitly as a **closed-episode / reintroduction** forecast: median frozen at the
  historical cumulative, non-zero upper tail only. Excluded entirely: France and Germany (single
  exported/medevac cases in recovered or isolated responders, no in-country chain). Haut-Uélé, Tshopo,
  Bas-Uélé, South Kivu and Sud Ubangi are real DRC transmission settings but have no independent
  series in the repo and sit inside the national total.
* **Anchors**
  * **DRC — `anchor_date 2026-09-19`: 7,672 confirmed cases, 3,699 confirmed deaths** (INSP SitRep
    N°128 as quoted in `spread_summary.json`; crude CFR **3699/7672 = 48.21 %**, matching the report's
    printed 48.2 % ✓; **63 of 167 health zones (37.7 %)** and 246 of 3,104 health areas in seven
    provinces; Ituri 5,913/2,703, North Kivu 1,402/850; recoveries 1,823 at the last attested date of
    17 September). `days_from_anchor` **8 / 15 / 22 / 29**.
  * **Uganda — `anchor_date 2026-07-28`: 20 confirmed cases, 2 confirmed deaths**
    (`numerical_data_uganda_numerical_values.csv`, dashboard as-of 2026-07-28; metadata "Updated
    **56 days ago**", exactly consistent with a 22 September run). `days_from_anchor`
    **61 / 68 / 75 / 82**.

## 4. DRC — the arithmetic

### 4a. Weekly-new confirmed, two ways

**Saturday-to-Saturday 7-day differences** (all observed; the anchor is a Saturday):

| 7 days ending (Sat) | Cases | cases/day | Deaths | deaths/day | death:case |
|---|---|---|---|---|---|
| 2026-08-08 | 4294−3748 = **546** | 78.0 | — | — | — |
| 2026-08-15 | 4945−4294 = **651** | 93.0 | 2325−1960 = **365** | 52.1 | 0.561 |
| 2026-08-22 | 5514−4945 = **569** | 81.3 | 2642−2325 = **317** | 45.3 | 0.557 |
| 2026-08-29 | 6041−5514 = **527** | 75.3 | 2911−2642 = **269** | 38.4 | 0.510 |
| 2026-09-05 | 6604−6041 = **563** | 80.4 | 3175−2911 = **264** | 37.7 | 0.469 |
| 2026-09-12 | 7200−6604 = **596** | 85.1 | 3475−3175 = **300** | 42.9 | 0.503 |
| **2026-09-19** | 7672−7200 = **472** | **67.4** | 3699−3475 = **224** | **32.0** | **0.475** |

**Sunday-to-Sunday cumulative differences** (the reporting week; 20 Sep not yet in the repo):

| Week ending (Sun) | Cases | Deaths | death:case |
|---|---|---|---|
| 2026-08-09 | 4381−3802 = **579** | 2011−1707 = **304** | 0.525 |
| 2026-08-16 | 5021−4381 = **640** | 2378−2011 = **367** | 0.573 |
| 2026-08-23 | 5584−5021 = **563** | 2680−2378 = **302** | 0.536 |
| 2026-08-30 | 6100−5584 = **516** | 2950−2680 = **270** | 0.523 |
| 2026-09-06 | 6686−6100 = **586** | 3226−2950 = **276** | 0.471 |
| 2026-09-13 | 7258−6686 = **572** | 3510−3226 = **284** | 0.497 |

**The 7-day rolling case total, day by day** (`cum(t) − cum(t−7)`):

516 (30 Aug), 530, 537, 548, 573, 577, 563, **586 (6 Sep)**, 571, 593, **600 (9 Sep)**, 586, 591,
**596 (12 Sep)**, 572, 588, 561, 533, 519, 501, **472 (19 Sep)**.

Peak 600 (9 Sep) / 596 (12 Sep); then **seven consecutive falling days** to 472, **−20.8 % off the
12 September level and −21.3 % off the 9 September peak**. That is the first sustained multi-day
decline of the series since the 16–28 August slide, and unlike that one it is corroborated by a
province-level mechanism and by laboratory denominators (§4b, §4c).

The death rolling total fell in lock-step: 300 (12 Sep), 284, 278, 267, 256, 241, 239, **224 (19 Sep)**
— **−25.3 %**, monotone on all seven days.

### 4b. Where the turn comes from — the structural decomposition

| Province | 7 d to 29 Aug | 7 d to 5 Sep | 7 d to 12 Sep | **7 d to 19 Sep** | last ratio | share of last 7 d |
|---|---|---|---|---|---|---|
| **Ituri** | ≈ 361 | ≈ 349 | 289 | **298** | **1.031** | **63.1 %** |
| **North Kivu** | ≈ 108 | ≈ 203 | 269 | **133** | **0.494** | **28.2 %** |
| Haut-Uélé + Tshopo + Bas-Uélé + South Kivu + Sud Ubangi | ≈ 58 | ≈ 34 | 38 | **41** | 1.079 | 8.7 % |
| **National** | 527 | 563 | 596 | **472** | **0.792** | 100 % |

(Ituri and NK values for the two earlier weeks are the Sunday weeks reconstructed in earlier runs
from the same INSP quotations; the 12 Sep and 19 Sep columns are re-derived from the daily sitrep
splits and reconcile to the unit in §1a(ii).)

**WHO external situation report 18 (data as of 13 September), the authoritative independent
measurement, covers the window that ends just before the turn.** Comparing 21-day periods
3–23 August against 24 August–13 September:
* **National 1,782 → 1,674 = −6.1 %** → weekly factor (1674/1782)^(1/3) = e^(ln 0.93940 / 3) =
  e^(−0.062512/3) = e^(−0.020837) = **0.979/week**.
* **Ituri 1,338 → 1,004 = −25.0 %** → (1004/1338)^(1/3) = e^(−0.287183/3) = e^(−0.095728) =
  **0.909/week**.
* **Nord-Kivu 314 → 553 = +76.1 %** → (553/314)^(1/3) = e^(0.566165/3) = e^(0.188722) =
  **1.208/week**.
* **Haut-Uélé 120 → 100 = −16.7 %** → (100/120)^(1/3) = e^(−0.182322/3) = **0.941/week**.
* Tshopo 8 → 13, Bas-Uélé 2 → 3, Sud-Ubangi 1 (its first).
* **49 of 62 affected health zones (79.0 %) reported ≥ 1 case in the last 21 days; 13 (21.0 %)
  reported none.**

So WHO measures Ituri already in decline through 13 September while North Kivu was still surging; the
INSP daily data for 14–19 September then shows North Kivu reversing hard. The national curve is the
sum, and both legs now point down or flat.

### 4c. Is the turn real, or a testing/reporting artifact? (the discriminating test)

**Laboratory denominators, directly read from `npi_summary.json`, day by day for 13–19 September, set
against the last comparable window (7–10 September, read last run):**

*Ituri:*

| Window | Samples | Positives | Samples/day | Positivity |
|---|---|---|---|---|
| 26 – 30 Aug | 1,455 | 266 | 291.0 | 18.3 % |
| 31 Aug – 5 Sep | 1,789 | 310 | 298.2 | 17.3 % |
| 7 – 10 Sep | 1,223 | 173 | 305.8 | 14.1 % |
| **13 – 19 Sep** | 211+203+177+204+165+200+151 = **1,311** | 44+57+35+41+37+46+38 = **298** | **187.3** | **22.7 %** |

*North Kivu:*

| Window | Samples | Positives | Samples/day | Positivity |
|---|---|---|---|---|
| 26 – 30 Aug | 911 | 83 | 182.2 | 9.1 % |
| 31 Aug – 5 Sep | 905 | 164 | 150.8 | 18.1 % |
| 7 – 10 Sep | 586 | 143 | 146.5 | 24.4 % |
| **13 – 19 Sep** | 164+151+160+217+171+116+116 = **1,095** | 12+21+21+27+20+18+14 = **133** | **156.4** | **12.1 %** |

**The two provinces give opposite verdicts, and this is the single most important read of the run.**

* **North Kivu: the fall is real.** Positivity **24.4 % → 12.1 %** — a halving — on a denominator that
  *grew* 146.5 → **156.4** samples/day, touching **217 samples on 16 September**. Absolute positives
  fell from ~36/day (7–10 Sep) to **19/day**. A shrinking positivity on a growing denominator cannot
  be manufactured by detection contraction; it is what a falling incidence looks like. Corroborated by
  capacity: NK's headline over-saturation of **145.6 % on 13 September** resolved to **218 patients in
  228 standard beds (95.6 %) by 19 September**, i.e. the province is no longer over capacity. Daily NK
  positivity was flat inside the week (7.3, 13.9, 13.1, 12.4, 11.7, 15.5, 12.1 %), so this is a level
  shift around 11–13 September rather than a within-week drift — consistent with the early-September
  surge having been, in part, the **detection catch-up** that last week's P05 scenario described
  (NK ring opening doubled 33.3 % → 64.6 % and its contact list grew 21 % in the week to 12 Sep).
* **Ituri: the flat count sits on a contracting denominator, so it is a floor read with caution in
  both directions.** Samples/day fell **305.8 → 187.3 (−38.8 %)** while positivity rose **14.1 % →
  22.7 %**; reported cases were essentially unchanged (289 → 298). Two readings are live and I carry
  both: (a) Ituri's true incidence is falling as WHO measures (−25.0 % per 21 days) and as Muyembe
  states, and the smaller sample volume is triage toward higher-prior specimens — in which case
  reported Ituri cases will follow the denominator down; (b) the laboratory pipeline is constrained
  (the Damas response stoppage from 13 September, the Bule body-sampling failures of 14 September, and
  **12 of 79 bodies unswabbed in Ituri on 19 September**), in which case reported Ituri cases are
  *suppressed* and could rebound when supply resumes. Reading (b) is the main reason the upper tail
  is fat; reading (a) is the main reason the median declines.

**Second leg — the surveillance funnel is not shrinking.** Alerts, directly read: 13–19 September
1,965 + 2,022 + 2,590 + (16 Sep not quoted) + 2,819 + 1,852 + 2,399, i.e. **13,647 over six quoted
days** against WHO's **13,709 for the full seven days 7–13 September** — flat to up. Validated
suspected cases 351, 413, 423, …, 427 on 19 September against a 7–12 September mean of 395 — flat.
Points of entry reached **100 % functional on 16–17 September** with 291,557 travellers screened at
97.8 %. **A shrinking case count on a flat-to-widening alert funnel is signal, not funnel contraction.**

**Third leg — the detection-ceiling diagnostic is reassuring.** The signature of saturated detection
is flat cases with a *rising* death:case ratio. Here cases fell 20.8 % and the ratio fell too,
0.503 → **0.475**. Within that, the **community share of confirmed deaths fell again, 68.3 % →
61.2 %**, while the intra-CTE share rose to **38.8 %** — more deaths occurring among cases already
known and admitted, an ascertainment *improvement*.

**Counter-evidence that keeps the upper tail fat.**
1. **MSF, 19–21 September:** undetected transmission chains appear already established in the main
   hotspots; judging the epidemic controlled because treatment centres receive fewer patients would
   be a mistake; urgent UN/WHO operational scale-up needed. This is the only in-repo voice explicitly
   arguing the reported fall is not a real fall.
2. **Ituri's laboratory denominator fell 38.8 %** while its positivity rose to 22.7 % (§4c) — the
   reported Ituri count is a floor, and Ituri is now **63 % of the national flow**.
3. **Ituri burial alerts rose sharply inside the week**: 68 (13 Sep) → 79 → 83 → … → **104 (18 Sep)**
   → 99 (19 Sep), with 12 of 79 bodies unswabbed on 19 September and daily community deaths reported
   at Bule (14 Sep). Unswabbed community deaths are unconfirmed cases.
4. **Industrial action spread to a second province**: doctors in several Sud-Ubangi health zones began
   a "dry strike" suspending all activities on **16 September**, on top of the Damas (Djugu, Ituri)
   stoppage from 13 September and the earlier Iga-Barriere–Nizi control-point walkout.
5. **Africa CDC (16 Sep):** progress uneven, **some Ituri health zones showing slight increases**;
   **UN humanitarian coordinator (16 Sep):** premature to declare the peak passed.
6. **Every documented revision in this series has been upward**, with a 272-case retrospective dump
   on 22 July (10.7 % of the then-cumulative 2,536); intra-CTE deaths "pending allocation by health
   zone" continue to be reported.
7. **Seven provinces remain affected and 63 health zones** (246 of 3,104 health areas); WHO counts
   49 of 62 zones with at least one case in the last 21 days.

**Counter-evidence that stops me projecting the full −20.8 % forward.**
1. **A single week's −50.6 % in North Kivu will not repeat.** NK's weekly series is 108 → 203 → 269 →
   133; it is the most volatile component of the national total, and its 12.1 % positivity is still
   high in absolute terms.
2. **Ituri's reported count actually rose 3.1 % this week** and Ituri is 63 % of the flow; WHO's own
   smoothed Ituri rate is 0.909/week, not 0.79.
3. **The long-window estimators disagree with the short ones.** The 21-day log-linear fit gives 0.984,
   the Saturday-week fit 0.978, the Sunday-week fit 0.988, the non-overlapping 14-day blocks 0.990 and
   WHO's own national 21-day measure 0.979 (§4d) — all near flat.
4. **The prior eight rounds show over-reaction to the last window is this forecaster's dominant
   failure mode**, and it produced a 90 %-interval miss only last week.
5. **Ervebo reached the epicentre only on 19 September** (Bunia and Mongbwalu), i.e. after the
   observed fall — so the fall is *not* attributable to vaccination, and vaccination cannot be used to
   justify extrapolating it. (Its effect, if any, would appear at +2/+3; cross-protection against
   Bundibugyo remains unproven, and the in-repo meta-analysis of heterologous cross-reactivity is
   binding-antibody evidence only.)

### 4d. Central growth — an ensemble of ten, not a single window

All computed here from in-repo data.

| # | Framing | g/week |
|---|---|---|
| 1 | Log-linear fit to the 7-day rolling total, **21 days** (30 Aug–19 Sep), slope −0.0022413/day | **0.984** |
| 2 | Log-linear fit to the 7-day rolling total, **14 days** (6–19 Sep), slope −0.0144046/day | **0.904** |
| 3 | Log-linear fit to the 7-day rolling total, **7 days** (13–19 Sep), slope −0.0348029/day | **0.784** |
| 4 | Log-linear fit to seven **Saturday** weeks 546, 651, 569, 527, 563, 596, 472, slope −0.0222860/wk | **0.978** |
| 5 | Log-linear fit to six **Sunday** weeks 579, 640, 563, 516, 586, 572, slope −0.0117840/wk | **0.988** |
| 6 | Non-overlapping **14-day blocks**: 1,090 (23 Aug–5 Sep) → 1,068 (6–19 Sep), ratio 0.97982 over 2 wk | **0.990** |
| 7 | Last **Saturday-week ratio** 596 → 472 | **0.792** |
| 8 | **WHO report 18 national 21-day** measure, 1,782 → 1,674 | **0.979** |
| 9 | **Structural, WHO 21-day province rates** × current shares: 0.6314×0.909 + 0.2818×1.208 + 0.0869×0.95 | **0.997** |
| 10 | **Structural, last INSP weekly province ratios** × current shares: 0.6314×1.031 + 0.2818×0.494 + 0.0869×1.079 | **0.884** |

Worked arithmetic for #2: n = 14, x = 0…13, Σ(x−x̄)² = 227.5; the 7-day rolling totals are 586, 571,
593, 600, 586, 591, 596, 572, 588, 561, 533, 519, 501, 472 with logs 6.373334, 6.347371, 6.385209,
6.396930, 6.373334, 6.381830, 6.390255, 6.349120, 6.376739, 6.329712, 6.278518, 6.251904, 6.216606,
6.156984; Σ(x−x̄)(y−ȳ) = 152.884059 − 156.161116 = **−3.277057**; slope = −3.277057/227.5 =
−0.0144046/day; ×7 = −0.100832 → g = e^(−0.100832) = **0.9041**.
Worked arithmetic for #4: logs 6.302619, 6.478508, 6.343866, 6.267187, 6.333270, 6.390255, 6.156984;
x = 0…6, x̄ = 3, Σ(x−x̄)² = 28; Σ(x−x̄)(y−ȳ) = 37.584732 − 38.208739 = **−0.624007**; slope =
−0.0222860/week → g = e^(−0.022286) = **0.9780**.
Worked arithmetic for #9: shares from §4b (63.14 % Ituri, 28.18 % NK, 8.69 % other) × WHO's 21-day
weekly factors: 0.6314 × 0.909 = 0.573943; 0.2818 × 1.208 = 0.340414; 0.0869 × 0.95 = 0.082555;
sum = **0.99691**.

Sorted: 0.784, 0.792, 0.884, 0.904, **0.978, 0.979**, 0.984, 0.988, 0.990, 0.997.
**Median of the ten = 0.9785; mean = 0.9280.** The ensemble is genuinely bimodal — four short-window
estimators clustered near 0.78–0.90 and six long-window/structural ones clustered near 0.98–1.00 —
which is precisely why the increment intervals widen this run (§4h).

### 4e. Right-truncation on the anchor day — quantified, and small

Daily confirmations 13–19 Sep: 58, 87, 59, 71, 66, 73, **58**. Day-of-week values over the last three
weeks: Sat (82, 87, **58**), Sun (59, 82, 58), Mon (86, 71, 87), Tue (64, 86, 59), Wed (92, 99, 71),
Thu (94, 80, 66), Fri (86, 91, 73). The anchor day 19 September is a **Saturday** and its 58 is
**31 % below** the mean of the two preceding Saturdays (84.5) — but the whole week is ~21 % below the
preceding week, so the day-of-week-adjusted shortfall is ~13 %.
Three denominators on 19 September: **alerts 2,399 against a 13–19 Sep quoted mean of 2,275 (+5 %)**
with verification 88.9 %, the week's joint best; **validated suspected cases 427 against a 13–19 Sep
mean of ~407 (+5 %)**, 417 of them (97.7 %) investigated; **Ituri burial pillar 99 death alerts with
67 of 79 bodies swabbed**. Ituri laboratory volume on 19 September was however the week's lowest
(**151 samples**, against a weekly mean of 187), and NK's 116 equalled 18 September's.
I therefore apply a **+2 % truncation carry** to the entering rate — small, and deliberately small,
because over-correcting for truncation is what the 2026-08-25 run got wrong: **r₀ = 472 × 1.02 ≈ 482**
is the level entering the window, and I use **472** in the growth arithmetic, letting the +2 % sit in
the P50→P75 space rather than lifting the median outright.

### 4f. Central path for cases

Level entering the window: **r₀ = 472/week = 67.4/day** — below the 14-day mean (76.3/day) and level
with the last three days (65.7/day). Health Minister Kamba's stated "about 80 confirmed cases a day,
down from about 120 at the peak" (15 Sep) brackets it from above, consistent with a figure quoted a
week before the anchor.

Central weekly growth **0.96, 0.945, 0.93, 0.92** — a shallow decline that steepens slowly as Ituri's
WHO-measured −25 %/21 days works through the 63 % of the flow that Ituri now supplies, while North
Kivu is assumed to *stabilise* near its new level rather than keep halving. Geometric mean over the
four weeks = (0.96 × 0.945 × 0.93 × 0.92)^(1/4) = 0.77620^0.25 = e^(−0.253270/4) = **0.9386/week**,
i.e. between the ensemble median (0.9785) and the ensemble mean (0.9280), and well short of the last
observed ratio (0.792).

The structural path underneath it, which is what fixes the shape:

| Week | Ituri (g) | North Kivu (g) | Other | Total | implied national g |
|---|---|---|---|---|---|
| observed, 7 d to 19 Sep | 298 | 133 | 41 | **472** | — |
| +1 | 277 (0.93) | 145 (1.09) | 40 | 462 | 0.979 |
| +2 | 258 (0.93) | 138 (0.95) | 38 | 434 | 0.939 |
| +3 | 240 (0.93) | 128 (0.93) | 36 | 404 | 0.931 |
| +4 | 223 (0.93) | 109 (0.85) | 34 | 366 | 0.906 |

Ituri's assumed **0.93/week** sits between WHO's smoothed 0.909 and INSP's last observed 1.031, and is
deliberately *not* set at the observed 1.031 because the 1.031 rests on a denominator 39 % smaller.
North Kivu's assumed small rebound then slow decline (133 → 145 → 138 → 128 → 109) treats the −50.6 %
week as an overshoot of a genuine downward level shift: the four-week NK path averages
(109/133)^(1/4) = **0.951/week**, far below the last week's 0.494 and far below WHO's smoothed 1.208.
Four-week geometric mean of the total (366/472)^(1/4) = e^(ln 0.77542/4) = **0.9384** ✓ — the same as
the headline path.

*Why not 0.79 (the last observed ratio):* one week, driven by one volatile province, against six
long-window estimators at 0.978–0.997, an Ituri count that actually rose, and an eight-round record in
which over-reacting to the last window is the dominant error.
*Why not 0.98 (the ensemble median):* the fall was monotone on all seven days, it is corroborated by a
halving of North Kivu positivity on a *larger* denominator, WHO's own 21-day national measure is
already negative (0.979) and its Ituri measure strongly so (0.909), NK is no longer over bed capacity,
and four in-repo authorities (MoH, INRB, WHO-DG, UN) now describe the curve as turning.
**A turning point is imposed only to the extent the data impose it:** the median never declines faster
than the fastest ensemble member (0.784) and never grows.

| Horizon | days | weekly-equivalent rate | increment | implied weekly g |
|---|---|---|---|---|
| +1 (to 27 Sep) | **8** | 472 × 0.96 = 453.1 (64.7/d) | 453.1 × 8/7 = 517.8 → **520** | 0.96 |
| +2 (to 04 Oct) | 7 | 453.1 × 0.945 = 428.2 | **430** | 0.945 |
| +3 (to 11 Oct) | 7 | 428.2 × 0.93 = 398.2 | **400** | 0.93 |
| +4 (to 18 Oct) | 7 | 398.2 × 0.92 = 366.3 | **365** | 0.92 |

Cumulative: 7672 + 520 = **8,192**; +430 = **8,622**; +400 = **9,022**; +365 = **9,387**.

**Benchmark checks.**
(a) Implied Rt with the US CDC-cited **average interval between cases of 10–16 days** (mid-point 13 d):
r = ln(0.96)/7 = −0.0058317/day at +1 → Rt = e^(−0.0058317 × 13) = **0.927**; at +4,
r = ln(0.92)/7 = −0.0119117/day → Rt = e^(−0.154853) = **0.857**. That straddles **Health Minister
Kamba's stated Rt of 0.9 (15 September)** and sits between the 2007 Uganda BDBV reanalysis's
post-intervention Rt of 0.50 (95 % CrI 0.17–1.15) and its pre-control 1.55, and far below the US CDC
R0 of 2.51.
(b) My **P95 path implies Rt ≈ 1.13** and **P05 implies Rt ≈ 0.66** — the top of the band still sits
below the IHR EC's earlier period-average case-based Rt of 1.24, which is appropriate now that four
authorities report a turn; the bottom sits inside the 2007 post-intervention credible interval.
(c) WHO's 100-day statement gives a **daily average of ~90 confirmed cases over the first three
months**; my median runs 64.7 → 52.3/day, i.e. well below it — consistent with a post-peak epidemic.
(d) At Africa CDC's **~3×** under-ascertainment (IHR EC 3–4×), my +4 median maps to **≈ 28,200 true
cases** (28,200–37,500).

### 4g. Deaths and CFR

Same-window new deaths / new cases on 7-day Saturday windows: 0.561, 0.557, 0.510, 0.469, 0.503,
**0.475**; on Sunday weeks 0.573, 0.536, 0.523, 0.471, **0.497**.

Crude cumulative CFR: 47.99 % (23 Aug) → 48.36 % (30 Aug) → 48.25 % (6 Sep) → 48.26 % (12 Sep) →
**48.21 % (19 Sep)** (= the sitrep's printed 48.2 % ✓). The series has been **flat at 48.2–48.4 % for
a month**; it is neither falling nor rising.
Resolved-case CFR: 3605/(3605+1798) = **66.72 %** at 16 September; with the third-party 17 September
triplet, 3639/(3639+1823) = **66.62 %** — still easing slowly from 67.04 % (10 Sep).
Recoveries 1,671 (10 Sep) → 1,726 → 1,753 → 1,776 → 1,798 (16 Sep) → 1,823 (17 Sep), i.e. ~22–27/day,
against Ituri alone recording 13–30 recoveries/day in its CTE exit lines.

**Provincial mix, week to 19 September:** Ituri **144/298 = 0.483** (down from 0.557), North Kivu
**64/133 = 0.481** (up from 0.472), other provinces **16/41 = 0.390**. National check:
0.6314×0.483 + 0.2818×0.481 + 0.0869×0.390 = 0.304966 + 0.135546 + 0.033891 = **0.4744** against the
observed 224/472 = **0.4746** ✓ to three decimals. The two big provinces have converged on ~0.48, so
the mix effect that drove the ratio around in August and early September has largely gone.

Applying the §4f shares at +4 (Ituri 60.9 %, NK 29.8 %, other 9.3 %):
0.609×0.483 + 0.298×0.481 + 0.093×0.390 = 0.294147 + 0.143338 + 0.036270 = **0.4738** — essentially
unchanged.

Central same-window ratio **0.475, 0.472, 0.470, 0.468** — flat with a very slight downward drift,
embedding the continuing shift toward live-case detection (community share of confirmed deaths 76.0 %
→ 68.3 % → **61.2 %**; Ituri bed occupancy 46.5 % → 43.3 % on 1,015 beds; North Kivu out of
over-saturation). It is **not** pushed down further, because the **intra-CTE share rose again to
38.8 %** and those deaths carry a genuine case-to-death lag: in a *declining* epidemic the reported
death:case ratio tends to drift *up*, since this week's deaths resolve from last week's larger case
cohort. The two effects are set to roughly cancel, with the lag risk carried in P75/P95.

* +1: 0.475 × 520 = 247.0 → **245**; cumulative **3,944**
* +2: 0.472 × 430 = 203.0 → **205**; cumulative **4,149**
* +3: 0.470 × 400 = 188.0 → **190**; cumulative **4,339**
* +4: 0.468 × 365 = 170.8 → **170**; cumulative **4,509**

Implied crude cumulative CFR: **48.15 %, 48.12 %, 48.09 %, 48.03 %** — essentially flat against the
observed 48.21 %, and far below the 66.62 % resolved-case figure. Implied deaths/day at +1 =
245/8 = **30.6**, against the observed 32.0/day, i.e. falling in step with cases. Increment CFR over
the four weeks 810/1,715 = **47.2 %**, against the last fortnight's observed
(300+224)/(596+472) = 524/1,068 = **49.1 %** — marginally below, and inside the in-repo historical
BDBV **25–51 %** band.

*Lag treatment.* Deaths are modelled off same-window cases rather than lagged cases because **61 % of
confirmed deaths in this series are still community deaths confirmed by post-mortem swab** — for those
the lag is zero, since death confirmation *is* case confirmation. The intra-CTE share is now 38.8 %
and rising, so the ratio path is allowed to drift rather than being held fixed, and the lag is the
main reason the death upper tail (P75/P95 ratios 0.485→0.50 and 0.50→0.545) is fatter than the case
upper tail in relative terms.

### 4h. Intervals (coherent percentile paths)

Each percentile is a **single internally consistent scenario path**, so `cumulative = anchor + Σ new`
holds exactly at every percentile, not only at the median.

**Calibrating the width.** Week-on-week ratios of Saturday-ending 7-day windows since mid-July (the
week ending 25 July net of its documented +272 retrospective dump, i.e. 584):
548/584 = 0.938; 546/548 = 0.996; 651/546 = 1.192; 569/651 = 0.874; 527/569 = 0.926; 563/527 = 1.068;
596/563 = 1.059; **472/596 = 0.792**. Logs −0.064005, −0.003606, 0.175898, −0.134645, −0.076662,
0.066070, 0.056948, −0.233207; mean −0.026651; Σ squared deviations 0.115368; variance (n−1 = 7)
0.016481 → **SD = 0.1284 per week in log space** (0.1053 last run — the new observation has raised
realised volatility by 22 %).
Separately, the **trend** itself is uncertain: the logs of the ten ensemble g values in §4d are
−0.243347, −0.233194, −0.123300, −0.100927, −0.022245, −0.021223, −0.016129, −0.012073, −0.010050,
−0.003005; mean −0.078549; Σ squared deviations 0.078747; variance (n−1 = 9) 0.008750 → **SD = 0.0935
per week** (0.0294 last run — the ensemble is now genuinely bimodal).
Mechanical combination at horizon h = √(0.1284² + (h × 0.0935)²) gives **0.159, 0.227, 0.309, 0.396**.

**I set the +1 increment spread at σ = 0.16 and let the compounded percentile paths carry the later
horizons.** Measured back off the delivered bands, the effective σ (from ln(hi90/median)/1.645 and
ln(median/lo90)/1.645) is **0.16, 0.24–0.25, 0.33–0.34, 0.42–0.43** at +1…+4 — i.e. at or slightly
**above** the mechanical combination at every horizon. That is the deliberate response to §2: last
week's increment band was too narrow and the observation fell outside it.
A one-week 50 % interval is ×e^(±0.6745 × 0.16) = ×0.898 to ×1.114 and a 90 % interval
×e^(±1.645 × 0.16) = ×0.769 to ×1.301; on a +1 median of 520 that is **467–579 (50 %)** and
**400–677 (90 %)**, which the paths below reproduce as 465–580 and 400–680.

| Path | +1 increment | weekly g (+2…+4) | death:case | Scenario |
|---|---|---|---|---|
| **P05** | 400 | 0.82, 0.80, 0.78 | 0.46→0.42 | The turn is sharper than the median: Ituri's WHO-measured −25 %/21 days generalises and steepens, North Kivu keeps falling from 12.1 % positivity, the Bunia/Mongbwalu Ervebo rings (launched 19 Sep) contribute at +2/+3, Rt is at or below Kamba's 0.9, more zones cross 21 days case-free (13 of 62 already had none in WHO's window; Logo reports no confirmed or suspected case); **and simultaneously** the Ituri laboratory contraction (−38.8 % samples/day), the Damas and Sud-Ubangi strikes and unswabbed community deaths suppress *reported* confirmations further |
| **P25** | 465 | 0.91, 0.89, 0.88 | 0.465→0.45 | The short-window estimators (#2 0.904, #10 0.884) are the true trend: a steady 10–12 %/week decline, the mirror of the 16–28 August slide but sustained |
| **P50** | 520 | 0.945, 0.93, 0.92 | 0.475→0.468 | Shallow, slowly steepening decline, centred between the ensemble median and mean (§4d) with the province structure of §4f |
| **P75** | 580 | 1.00, 0.99, 0.98 | 0.485→0.50 | The long-window estimators (#1 0.984, #4 0.978, #5 0.988, #6 0.990, #8 0.979, #9 0.997) are right and the national curve is flat, not falling: North Kivu's week was an artifact of a sample-composition change and reverts; Ituri's laboratory pipeline is restored and its suppressed cases surface; Africa CDC's "some Ituri zones showing slight increases" generalises; deaths lag up as the larger admitted cohort (38.8 % intra-CTE) resolves |
| **P95** | 680 | ~1.07 plus reconciliation | 0.50→0.545 | **MSF is right**: undetected transmission chains are already established in the main hotspots, the reported fall was a detection artifact of the Ituri laboratory contraction and the strikes, Bambu-type zones with weak infrastructure amplify, Sud-Ubangi and Bas-Uélé establish local transmission, **plus retrospective reconciliation**. Dump sized well inside precedent: the 22 July dump was 272 cases = 10.7 % of the then-cumulative 2,536; here ~110 at +1 and ~40/70/110 thereafter ≈ 330 total = **4.3 %** of 7,672. Intra-CTE deaths pending allocation by health zone make a death reconciliation live |

**Case increments and cumulatives**
P05 400 / 285 / 230 / 180 → 8,072 / 8,357 / 8,587 / 8,767
P25 465 / 370 / 330 / 290 → 8,137 / 8,507 / 8,837 / 9,127
P50 520 / 430 / 400 / 365 → 8,192 / 8,622 / 9,022 / 9,387
P75 580 / 510 / 500 / 490 → 8,252 / 8,762 / 9,262 / 9,752
P95 680 / 640 / 685 / 730 → 8,352 / 8,992 / 9,677 / 10,407

**Death increments and cumulatives**
P05 185 / 125 / 100 / 75 → 3,884 / 4,009 / 4,109 / 4,184
P25 215 / 170 / 150 / 130 → 3,914 / 4,084 / 4,234 / 4,364
P50 245 / 205 / 190 / 170 → 3,944 / 4,149 / 4,339 / 4,509
P75 280 / 250 / 250 / 245 → 3,979 / 4,229 / 4,479 / 4,724
P95 340 / 335 / 365 / 400 → 4,039 / 4,374 / 4,739 / 5,139

**Width bookkeeping, stated plainly.** On the object that is actually being calibrated — the
**weekly-new increment** — the bands are **wider than last run in relative terms at every horizon**:
90 % width as a share of the median runs 280/520 = **53.8 %**, 355/430 = **82.6 %**, 455/400 =
**113.8 %**, 550/365 = **150.7 %**, against last run's 365/725 = 50.3 %, 525/665 = 78.9 %,
725/685 = 105.8 % and 955/695 = 137.4 %. On the **cumulative**, the 90 % width is *narrower* than last
run both absolutely (1,640 vs 2,570 at +4) and relatively (1,640/9,387 = **17.5 %** vs
2,570/9,970 = 25.8 %) — that is arithmetic, not a loosening of caution: the anchor is 472 cases higher
and every projected increment is smaller, so the same increment uncertainty buys a smaller cumulative
spread. I accept the narrower cumulative band because the anchor week closes to the unit on cases,
deaths, provincial splits, community/intra-CTE splits **and** laboratory positives (§1a), WHO report 18
reconciles to the unit with INSP on 13 September, a third party reproduces the 17 September triplet,
and the direction is now agreed by four of the five authoritative voices — the residual uncertainty is
about *how fast*, not *which way*.

**Asymmetry is deliberate.** At +4, cases: median 9,387, lo90 8,767 (−620), hi90 10,407 (+1,020) — a
**1.6:1 upside skew** on the cumulative, despite a declining median, because a cumulative series
cannot fall and retrospective reconciliation is one-sided upward. On the *weekly-new* the skew in log
space is near-symmetric: at +4, ln(180/365) = −0.707 and ln(730/365) = +0.693.

**Implied cumulative crude CFR at +4 by path:** 4184/8767 = **47.72 %**; 4364/9127 = **47.81 %**;
4509/9387 = **48.03 %**; 4724/9752 = **48.44 %**; 5139/10407 = **49.38 %**. All straddle the observed
crude **48.21 %** and sit far below the **66.62 %** resolved-case figure.
**Increment** CFRs over the four weeks: 485/1,095 = **44.3 %** (P05), 665/1,455 = **45.7 %** (P25),
810/1,715 = **47.2 %** (P50), 1,025/2,080 = **49.3 %** (P75), 1,440/2,735 = **52.6 %** (P95).
P05 through P75 all sit **inside** the in-repo historical BDBV **25–51 %** band; only P95 exceeds it,
and only because that path assumes reallocation of intra-CTE deaths pending allocation on top of
post-mortem-enriched confirmation and a lag-driven ratio rise in a shrinking case base.

## 5. What changed from the prior run, and why

1. **Growth → decline.** The 7-day rolling total fell on **all seven days** from 596 (12 Sep) to
   **472 (19 Sep), −20.8 %**, and the death rolling total from 300 to **224, −25.3 %**. Central
   four-week geometric g moves **1.0385 → 0.9386**. On the common horizon date of 11 October the case
   median moves **9,970 → 9,022 (−9.5 %)** and the death median **4,810 → 4,339 (−9.8 %)**.
2. **North Kivu reversed, and the reversal survives the denominator test.** NK confirmations
   **269 → 133 (−50.6 %)** with positivity **24.4 % → 12.1 %** on a *larger* denominator (146.5 →
   156.4 samples/day, peaking at 217 on 16 Sep). Last week NK was 45.1 % of the national flow; it is
   now **28.2 %**. Its bed over-saturation resolved from 145.6 % to 95.6 % of standard capacity.
3. **Ituri is the new caution, not the new engine.** Reported cases rose 3.1 % (289 → 298) but on a
   denominator **38.8 % smaller** (305.8 → 187.3 samples/day) with positivity **14.1 % → 22.7 %**, and
   burial alerts rose 68 → 104 inside the week with 12 of 79 bodies unswabbed on 19 September. Ituri
   is now **63.1 %** of the national flow, so its reporting integrity dominates the forecast.
4. **WHO external situation report 18 (data as of 13 September) is new and measures the national turn
   first**: −6.1 % over 21-day periods, Ituri −25.0 %, Haut-Uélé −16.7 %, Nord-Kivu +76.1 %.
5. **The direction is now agreed by four of five authoritative voices.** MoH (Rt 0.9, peak passed),
   INRB/Muyembe (Ituri regressing), WHO-DG (encouraging signs in Ituri), UN (slowing since a
   mid-August peak) — against **MSF alone** (undetected chains; "believing the epidemic is under
   control would be an error"). Last week it was government vs WHO; this week it is consensus vs MSF.
6. **Ervebo finally reached the epicentre on 19 September** (Bunia and Mongbwalu health zones, Ituri),
   after the observed fall — so it cannot explain the fall, and it is used only to support the P05
   path at +2/+3. National coverage remains 3,771 vaccinated as of 17 September, still ~92 % of the
   50,000 frontline doses unused.
7. **Industrial action spread**: a Sud-Ubangi "dry strike" from 16 September on top of Damas from
   13 September — a reason reported counts could undershoot true incidence, carried in P05 and,
   through the possibility of later catch-up, in P95.
8. **Increment intervals widened.** Realised weekly volatility 0.105 → **0.128** and cross-estimator
   trend dispersion 0.029 → **0.094** in log space; the weekly-new 90 % width as a share of the median
   rises at every horizon (53.8 / 82.6 / 113.8 / 150.7 % against 50.3 / 78.9 / 105.8 / 137.4 %).
9. **Uganda's reintroduction hazard is cut from 12 % to 9 %/week**, because **Uganda closed the
   Kasindi crossing with Beni (17 Sep)** — the Mpondwe corridor, 7,326 mean weekly passengers, the
   single largest active exposure route — **no Ebola case has been recorded at Kasindi since the start
   of September**, **Mahagi is now `ended` and Ariwara `silent`**, and North Kivu's curve turned (§7).

## 6. Assumptions and where the data were too thin

1. **Reported ≠ true.** Africa CDC puts the true epidemic at **~3× reported** and the IHR Emergency
   Committee at 3–4×; the 2007 Uganda BDBV reanalysis estimates substantial under-ascertainment there
   too. This forecasts the *reported confirmed* series only. It says nothing about curve-shape change
   in true incidence, spillover, or under-ascertainment.
2. **The anchor is one day newer than the numeric CSV** and comes from a narrative quotation of INSP
   SitRep N°128 rather than from the processed series. It reconciles to the unit with the CSV's
   2026-09-18 row (§1a(i)) and with the provincial splits (§1a(ii)). No PDF in this repo has
   `downloaded_report: true`, so every INSP value here is a parse or a narrative quotation, not a read
   of the source document.
3. **One parse defect recurs and is contained.** The 2026-09-17 INSP fallback again emitted a
   recovered-cases value of "7" (as the 09-12 one did). The combined CSV drops it, so recoveries are
   used only to 16 September from the CSV and to 17 September from the third-party triplet, and the
   resolved-case CFR is quoted at those dates.
4. **No harmonisation dump is present in 13–19 September** — the provincial splits, the death splits
   and the laboratory positives all sum exactly to the cumulative increments. This week's fall is
   treated as signal. Retrospective reconciliation nonetheless remains a live risk and is carried in
   the P95 path.
5. **Laboratory windows are now a full seven days (13–19 September) for both major provinces**, which
   is a genuine improvement on last run's four-day windows and is what allows the North Kivu verdict
   to be stated firmly. The comparison window (7–10 September) remains four days, so the Ituri
   samples/day comparison 305.8 → 187.3 carries some window-length noise; the direction is, however,
   large and unambiguous. The 16 September alert line is absent from the repo, so the weekly alert
   total is a six-day sum.
6. **CFR mechanism.** Deaths are modelled off same-window cases at 0.468–0.475, not off a lagged
   infection-fatality logic, because 61 % of confirmed deaths here are post-mortem community
   confirmations for which death and case confirmation coincide. The intra-CTE share rose to 38.8 %,
   so a genuine lag is becoming more material; in a declining epidemic that pushes the reported ratio
   *up*, which is why P75/P95 use rising ratios while P05/P25 use falling ones.
7. **Vaccine and therapeutics are in the intervals, not the median.** Ervebo reached Ituri only on
   19 September (Bunia and Mongbwalu), North Kivu had only received cold-chain equipment by 18
   September, Sud Ubangi had acquired 300 doses, and in-repo evidence on cross-protection against
   Bundibugyo is binding-antibody meta-analysis only, with no efficacy result possible for months.
   They contribute to P05 only.
8. **Mobility used qualitatively, with one numerical exception.** The mirror is unchanged since
   2026-07-27 for an **eighth** week: IDP matrices end 2025-12-22; the March Flowminder inflow/outflow
   files are byte-identical (directionally unusable); short-trip origin rows repeat one cohort-level
   profile. Only the static Uganda PoE vector is used numerically, in §7.
9. **Too thin for a defensible separate forecast:** province-level series as standalone forecasts
   (Sud Ubangi reported no alert data on 14 and 16 September and only 42 contacts; Bas-Uélé's totals
   are single digits); the suspected series (`national_cumulative_suspected_deaths` stops 2026-07-11,
   `national_cumulative_suspected_cases` 2026-08-04); and any spatial metapopulation forecast, for the
   mobility reasons above. The province decomposition in §4b/§4f informs the national median; it is
   not published as separate rows.
10. **France and Germany are not forecast:** single exported or medevac cases in recovered or isolated
    responders, no in-country chain (both are `location_level: country` records in
    `spread_summary.json` with a single or no case date).

## 7. Uganda — closed episode, reintroduction tail only

Evidence: **20 confirmed cases and 2 confirmed deaths** since 15 May
(`numerical_data_uganda_numerical_values.csv`, rows 2026-07-21 and 2026-07-28: 15 imported, 5 local,
18 recoveries, 831 contacts listed of whom 821 completed 21-day follow-up and **0 active**, 3,525
persons tested → positivity 20/3,525 = **0.57 %**); **last confirmed case 21 June**; 0 new cases on
every one of the 37 days from 22 June to 28 July in the daily series. Uganda's MoH declared the
outbreak over on 28 July 2026; `spread_summary.json` carries Uganda, Kampala and Wakiso as `ended`.
The dashboard metadata reads "Updated **56 days ago**", so no Uganda situation report arrived this week
either. No in-repo source reports a Uganda case after 21 June, so the hazard clock runs from
**2026-09-19**, the DRC anchor date — **90 days** since the last Ugandan confirmed case (9 in June + 31
July + 31 August + 19 September).

* **Median 0 new cases and 0 new deaths at every horizon; cumulative frozen at 20 / 2.** These rows
  forecast a *reported reintroduction*, not continuing transmission. The forecast basis is
  **confirmed** cases and deaths, so any probable case/death is excluded.
* **Reintroduction pressure fell this week, for the first time in a month.** **Uganda has closed the
  Kasindi crossing with Beni, North Kivu (17 September)** — Kasindi/Mpondwe is the single
  highest-volume active corridor at **7,326 mean weekly passengers**; **no Ebola case has been
  recorded at Kasindi since the start of September (15 September report)**; **Mahagi (4,150 weekly
  crossings) is now `ended`** and **Ariwara (3,137) `silent`**; and North Kivu's own curve halved.
  Summing `cross_border__poe_passengers__static.csv` over the still-**active** affected border zones —
  Mutwanga/Mpondwe 7,326 (last confirmed case 17 Sep, but the crossing is now closed) and Aru/Vurra
  3,964 — gives **11,290 mean weekly crossings out of actively affected health zones**, against 16,273
  a week ago. Against that: Mutwanga is still confirming cases; informal crossings are unaffected by an
  official closure (the outlet reports traders adapting by transferring money remotely rather than
  ceasing trade); and DRC's points of entry, though 100 % functional, screen ~290,000 travellers a day.
* **Hazard arithmetic.** WHO's stochastic SEIRD gives Uganda a 94.2 % importation probability over
  12 weeks → λ = ln(1/0.058)/12 = 0.2373/week → 61 % over four weeks. I discount that heavily against
  Uganda's actual record and set the working hazard of a *reported* confirmed case at **9 %/week**
  (12 % last week; cut for the Kasindi closure, the Mahagi/Ariwara downgrades and the North Kivu turn).
  Consistency check: at 9 %/week, P(0 in 90 days) = 0.91^(90/7) = e^(12.857 × ln 0.91) =
  e^(12.857 × (−0.094311)) = e^(−1.21256) = **0.298** — a 90-day zero run is unsurprising but not
  comfortable, which is the right calibration.
  With d = 8, 15, 22, 29 days from 19 September to the four horizons:
  P(0) = 0.91^(d/7) = **0.898, 0.817, 0.744, 0.677** → P(≥1) = **10.2 %, 18.3 %, 25.6 %, 32.3 %**.
* Therefore **lo90 = lo50 = median = 0** at every horizon (P(0) ≥ 0.677 > 0.25 throughout).
  **hi50 (75th percentile of the cumulative count)** uses a cluster-size distribution
  P(1|≥1) ≈ 0.40, P(2|≥1) ≈ 0.25, P(3|≥1) ≈ 0.15, P(4|≥1) ≈ 0.08 at +1 (small clusters dominate:
  border screening, mobile labs at Bwera and Arua, a rehearsed response, the 21-day pupil quarantine
  and the now-closed Kasindi crossing), with slightly heavier tails at later horizons to allow an early
  cluster to grow.
  +1: P(X = 0) = 0.898 ≥ 0.75 → hi50 = 20.
  +2: P(X = 0) = 0.817 ≥ 0.75 → hi50 = 20.
  +3: P(X = 0) = 0.744 < 0.75; P(X ≤ 1) = 0.744 + 0.256 × 0.40 = **0.846** → hi50 = 21.
  +4: P(X = 0) = 0.677 < 0.75; P(X ≤ 1) = 0.677 + 0.323 × 0.40 = **0.806** → hi50 = 21.
  The P75 path is therefore cumulative **20, 20, 21, 21** → new **0, 0, 1, 0**.
* **hi50 deaths stays 0 / cumulative 2** throughout: P(≥1 death by +4) ≈ 0.323 × ~0.45 ≈ **14.5 %**
  < 25 %.
* **P95 path (marginal 95th percentile of the cumulative at each horizon).**
  +1: (0.95 − 0.898)/0.102 = 0.511; conditional CDF (0.40, 0.65, 0.80, 0.88) → x = 2 → **22**.
  +2: (0.95 − 0.817)/0.183 = 0.727; conditional cum by +2 (0.35, 0.58, 0.73, 0.82) → x = 3 → **23**.
  +3: (0.95 − 0.744)/0.256 = 0.805; conditional cum by +3 (0.32, 0.53, 0.67, 0.77, 0.84, 0.89) →
  x = 5 → **25**.
  +4: (0.95 − 0.677)/0.323 = 0.845; conditional cum by +4 (0.30, 0.50, 0.63, 0.72, 0.79, 0.84, 0.88,
  0.91) → x = 7 → **27**.
  So hi90 cumulative **22, 23, 25, 27** → new **2, 1, 2, 2**.
  hi90 deaths: P(≥1 death) ≈ P(≥1 case) × 0.45 = 0.046, 0.082, 0.115, 0.145. At +1 the strict 95th is
  0 deaths (0.046 < 0.05), but the 0.45 fatal fraction is itself uncertain and a zero-width upper bound
  would understate genuine upside, so I set **hi90 deaths cumulative 3, 3, 4, 4** (new **1, 0, 1, 0**).
  Implied CFR on the hi90 four-week increment 2/7 = **28.6 %**, inside the historical BDBV 25–51 %
  band; at +1, 1/2 = 50.0 %; at +3, 2/5 = 40.0 %. Deaths are deliberately *not* set at the conditional
  95th percentile of the 95th-percentile case path, which would compound two tails.

## 8. Self-check

* Ordering `lo90 ≤ lo50 ≤ median ≤ hi50 ≤ hi90` holds on all 32 rows; all values are **non-negative
  integers**.
* **Intervals widen with horizon.** DRC cases cumulative 90 % width: **280 → 635 → 1,090 → 1,640**;
  50 % width **115 → 255 → 425 → 625**. DRC cases *new* 90 %: 280 → 355 → 455 → 550; 50 %:
  115 → 140 → 170 → 200. DRC deaths cumulative 90 %: **155 → 365 → 630 → 955**; 50 %:
  65 → 145 → 245 → 360. DRC deaths *new* 90 %: 155 → 210 → 265 → 325; 50 %: 65 → 80 → 100 → 115.
  Uganda cumulative 90 % width: cases 2 → 3 → 5 → 7; deaths 1 → 1 → 2 → 2 (non-decreasing); 50 % width
  on cumulative cases 0 → 0 → 1 → 1 (non-decreasing). *Exception noted:* Uganda **new**-case and
  **new**-death 50 %/90 % widths are non-monotone at the unit level (e.g. new cases hi90 2, 1, 2, 2)
  because each percentile is a coherent integer *cumulative* path whose increments need not be
  monotone; the band that matters (cumulative) is monotone.
* **Cumulative ≥ anchor everywhere** (DRC minimum 8,072 ≥ 7,672 cases and 3,884 ≥ 3,699 deaths;
  Uganda 20 / 2), and **cumulative = anchor + Σ new at every percentile**. Worked examples:
  DRC median cases 7672+520 = 8192, +430 = 8622, +400 = 9022, +365 = 9387; DRC hi90 cases
  7672+680 = 8352, +640 = 8992, +685 = 9677, +730 = 10407; DRC lo90 cases 7672+400 = 8072,
  +285 = 8357, +230 = 8587, +180 = 8767; DRC hi50 deaths 3699+280 = 3979, +250 = 4229, +250 = 4479,
  +245 = 4724; DRC lo50 deaths 3699+215 = 3914, +170 = 4084, +150 = 4234, +130 = 4364; Uganda hi90
  cases 20+2 = 22, +1 = 23, +2 = 25, +2 = 27; Uganda hi50 cases 20+0 = 20, +0 = 20, +1 = 21, +0 = 21;
  Uganda hi90 deaths 2+1 = 3, +0 = 3, +1 = 4, +0 = 4.
* **Implied cumulative CFR at +4 by path:** 47.72 / 47.81 / 48.03 / 48.44 / 49.38 % — a band centred on
  the observed crude **48.21 %** and far below the resolved-case **66.62 %**.
  **Increment** CFRs 44.3 / 45.7 / 47.2 / 49.3 / 52.6 %, with P05–P75 all inside the in-repo historical
  BDBV **25–51 %** band and only P95 above it, for the death-reallocation and lag reasons in §4g/§4h —
  and the P50 increment CFR (47.2 %) is marginally **below** the last fortnight's *observed* 49.1 %.
* **Implied Rt across the band** (using the US CDC average interval between cases of 10–16 d,
  mid-point 13 d): P05 ≈ 0.66, P25 ≈ 0.83, P50 0.93 → 0.86, P75 ≈ 0.98, P95 ≈ 1.13 — the centre sits on
  **Health Minister Kamba's stated Rt of 0.9 (15 September)**, the bottom inside the 2007 Uganda BDBV
  post-intervention credible interval (0.17–1.15), and the top below the IHR EC's earlier
  period-average 1.24 and far below R0 2.51.
* **16 rows per country** (2 metrics × 2 types × 4 horizons), **32 rows** total; header matches the
  required schema exactly:
  `forecast_date,anchor_date,days_from_anchor,country,metric,type,horizon,horizon_date,median,lo50,hi50,lo90,hi90`.
* Every figure above traces to one of the files listed in §1; the daily chain, the provincial splits,
  the death splits and the laboratory positives are each reconciled to the unit in §1a, WHO report 18
  reconciles to the unit with INSP on 13 September, a third party reproduces the 17 September triplet,
  and no figure is carried from memory or from outside this repository.
