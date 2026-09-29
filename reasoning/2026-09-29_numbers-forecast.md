# Four-week reported-numbers forecast — 2026 Bundibugyo (BDBV) outbreak, DR Congo

**forecast_date:** 2026-09-29 (pipeline runtime contract)
**Information cutoff:** 2026-09-29T00:00:00Z
**Output:** `/home/user/Ebola-Forecast-Claude-all-data/forecasts/numbers/2026-09-29.csv` (16 rows, DRC only)
**Prior (not copied, scored in §2):** `reasoning/2026-09-22_numbers-forecast.md` and
`forecasts/numbers/2026-09-22.csv`. No `prior_forecasts/` mount this run.

**Headline.** The decline is now confirmed by a second consecutive falling week **and** by the
laboratory denominator in both major provinces, which is the discriminating test that was ambiguous
last week. National confirmed cases fell **596 → 472 → 395** on Saturday-to-Saturday weeks
(−20.8 %, then −16.3 %); the fall happened on a **12 % larger** sample denominator with positivity
dropping **17.9 % → 13.5 %** across Ituri + North Kivu combined. Last week's single caution — Ituri's
contracting laboratory volume — has reversed: Ituri now tests **more** (187.3 → 209.1 samples/day) and
finds **fewer** (22.7 % → 16.5 % positivity). I therefore project continued decline, centred on
**0.890/week** geometric over the four weeks, with **deaths tracking at a slightly raised same-window
ratio (0.505 → 0.490)** because the observed death:case ratio rose 0.475 → 0.511 — the lag signature
of a declining epidemic.

**Basis:** reported **laboratory-confirmed** cases and **confirmed** deaths only
(`national_cumulative_confirmed_cases`, `national_cumulative_confirmed_deaths`). Suspected/probable
excluded: `national_cumulative_suspected_deaths` still stops at **2026-07-11** and
`national_cumulative_suspected_cases` at **2026-08-04**
(`DRC_numerical_data_daily_metadata.json`), so no suspected-series forecast is defensible.

**Scope.** This forecasts reported *counts* for DRC only. It is not a forecast of curve-shape change,
of spillover, or of under-ascertainment. Uganda is `ended` in `spread_summary.json` (last confirmed
case 2026-06-21) and contributes nothing to these 16 rows; other countries enter only through the
separate spillover forecast.

---

## 1. Sources actually read this run

| File | What I took from it |
|---|---|
| `data/processed/DRC_numerical_data_daily.csv` | DRC daily cumulative confirmed cases/deaths/recoveries, 2026-05-14 → **2026-09-26**. Eight new rows since last run: 09-20 **7733/3732**, 09-21 **7773/3759/1935**, 09-22 **7820/3779/1951**, 09-23 **7890/3799**, 09-24 **7946/3833**, 09-25 **7989/3852**, 09-26 **8067/3901**; 09-19 now also carries recoveries **1879**. No negative daily steps. **One regression:** the 2026-09-16 deaths cell, which was 3605 last run, is now **blank** (cases 7475 retained); this affects only one rolling-window point and is handled in §1a(iv) |
| `data/processed/DRC_numerical_data_daily_metadata.json` | Provenance (INSP sitreps via the INRB-UMIE/BDBV2026-Data GitHub CSVs). GitHub CSVs `latest_date` **2026-09-21**, `latest_value` **7773 / 3759 / 1935** — matching the combined CSV exactly. `insp_fallback` for **2026-09-26** = SitRep **N°135** (`https://insp.cd/sitrep-n135-mve-bdbv-26-09-2026/`, PDF `SitRep_MVEBDB_135_26_09_2026.pdf`, `downloaded_report: false`) giving **8067 / 3901**; `insp_gap_fallbacks` adds 09-20 (N°129), 09-22 (N°131), 09-23 (N°132), 09-24 (N°133), 09-25 (N°134). **Parse-quality flags:** the 09-23/09-24/09-25 fallbacks emitted `national_cumulative_recovered_cases` of "70", "56", "43" (daily discharges mis-parsed as cumulative); the combined CSV correctly drops them (blank) |
| `data/spread-summaries/spread_summary.json` | Day-by-day INSP/WHO narrative to **2026-09-26**. DRC record `status: "active"`, `last_confirmed_case_date 2026-09-26`. **SitRep N°135 (26 Sep): 78 new confirmed cases nationally — Ituri 57, North Kivu 17, Haut-Uélé 3, Bas-Uélé 1 — including 34 community deaths confirmed by post-mortem swab; 15 further confirmed deaths in treatment centres (13 Ituri, 1 NK, 1 Haut-Uélé), 49 confirmed deaths for the day; 37 patients declared cured; of 422 new samples analysed, 78 positive (18.5 %); cumulative 8,067 confirmed cases and 3,901 confirmed deaths (CFR 48.4 %), 2,070 recoveries, 773 patients in isolation; no new health zone in 24 h, 63 of 167 health zones (37.7 %) in seven provinces.** Daily national splits for N°129–N°135 (20–26 Sep) used in §1a(ii). Province records: **Ituri 6,155 / 2,834 (CFR 46.0 %), 28 of 36 health zones; North Kivu 1,523 / 906 (CFR 59.5 %), 16 of 34 health zones.** **WHO external situation report 19 (data as of 20 September) is new: 7,733 / 3,732 (CFR 48.3 %), +475 cases and +222 deaths since report 18; Dungu health zone (Haut-Uélé, South Sudan border) newly affected, 63 health zones in seven provinces; over 31 Aug–20 Sep 1,633 confirmed cases nationally, −5.0 % on the preceding 21 days; Ituri −25.8 % (1,255 → 931), Haut-Uélé −18.3 %, Nord-Kivu +72.7 % (341 → 589) with "highest incidence in mid-September before an apparent decline in the most recent days", Tshopo 10 → 20. Health-zone detail: Bunia −29.5 % (376 → 265), Rwampara −45.3 % (190 → 104), Mongbwalu +79.5 % (44 → 79).** Nyankunde last confirmed case 20 Sep; Aru now `silent` (28 Aug); Logo last confirmed case 4 Sep; Uganda `ended` (21 Jun) |
| `data/npi-summaries/npi_summary.json` | **Provincial samples analysed and positives, every day 20–26 September** (the discriminating series, §4c); national alert cascade daily to 26 September; contact follow-up daily to 26 September (**74.7 % on 26 Sep, down from 83.4 % on 23 Sep**, 23,187/31,034); **Ituri safe-burial pillar 20–24 Sep: 78, —, 104, 91, 72 death alerts with 13, 19, 25, 9 bodies unswabbed**; North Kivu burial pillar 50/54/54/40 alerts with a **team attacked at the Katula cemetery, Beni (24 Sep)** and four swab failures on 25 Sep; points of entry 100 % functional 20–24 Sep, 243,796–273,221 travellers/day, 97.5–98.1 % screened |
| `data/pharma-summaries/pharma_summary.json` | Daily beds/occupancy/admissions to **26 Sep**. **Ituri 442 → 432 → 429 → 440 → 394 → 385 → 380 patients for 1,015 beds (43.5 % → 37.4 % occupancy)**, 26 Sep: 73 admissions, 77 exits including 14 recoveries; **North Kivu 316 → 338 → 377 → 369 → 365 → 351 → 328 patients, ETC capacity expanded to 354 beds (63.0 % occupancy on 26 Sep)** with 32.0 % of NK patients still outside standard structures; Haut-Uélé 45–69 patients for 138 beds; Tshopo experimental-treatment cohort 29 confirmed cases (3 MBP134, 26 remdesivir); vaccination pillar 24 Sep: cold-chain freezers being received in North Kivu, 36,070 frontline providers identified |
| `data/context-summaries/context_summary.json` | Response-capacity and contact-tracing narrative; the internally inconsistent INSP follow-up denominators |
| `data/web_research/effectiveness_summary.json` | **27 Sep (data to 22 Sep): health ministry describes a globally favourable national evolution — falling new cases, deaths, positivity and reproduction number — with seven health zones past 42 days without a case**, naming Ituri the epicentre and North Kivu the second focus. **23 Sep: WHO's Marie Roseline Belizaire quantifies the divergence — Ituri −26 %, Haut-Uélé −15 %, North Kivu +73 % over 31 Aug–20 Sep.** **25 Sep (citing WHO): two further health zones reached — Bulu (Sud-Ubangi, CAR border) and Dungu (Haut-Uélé, South Sudan border) — 63 zones in seven provinces.** **23 Sep: response providers in Beni struck from Monday 21 September over 3–4 months of unpaid bonuses, suspending communication, community engagement and psychosocial support.** **28 Sep: WHO says the country is running out of health workers; Africa CDC counts 50 health-worker deaths since 15 May.** **27 Sep: Bunia vaccination running at 135 doses/day against a 300/day target.** **22 Sep: Butembo opened two more ETCs (four in the city); 23 Sep: Kitatumba director describes an inversion toward confirmed rather than suspected patients.** **27 Sep: Biena (Lubero, NK) 13 consecutive days without a confirmed case.** **22 Sep: Rwampara chief medical officer — two deaths in the previous week against about ten a day at onset** |
| `data/web_research/other_findings_summary.json` | **Independent corroboration of the series at four dates: 7,773/3,759 as of 21 Sep (23 Sep); 7,890/3,799 as of 23 Sep (Al Jazeera, 25 Sep, citing WHO); 7,946/3,833 as of 24 Sep (Actualite.cd, 27 Sep); 8,067/3,901 as of 26 Sep (AP copy, 28 Sep, from the health ministry) — all four match the CSV to the unit.** **28 Sep: WHO says the outbreak is on track to surpass the 2014–2016 West Africa epidemic** (Africa CDC comparison: 3,781 cases by week 19 there against 7,840 here). Contact-tracing denominator problem: **about 420,000 contacts should be expected from the confirmed cases but only about 30,000 are listed (~7 %)**. 26 Sep: government approved a new 180-day multisectoral preparedness and response plan. **23 Sep: US announced an additional US$267 m; 25 Sep: World Bank US$175 m mobilised plus a planned US$80 m** |
| `data/web_research/acceptance_summary.json` | 26 Sep: 12 people left the Katwa treatment centre alive (11 cured); 26 Sep: three cured discharged at Mambowa (Biena, NK). **24–25 Sep: a young girl killed by gunfire at the Katula/Rwangoma cemetery, Beni, during a dignified burial; young people tried to open a coffin on 24 Sep.** 25–26 Sep: a pupil's Ebola death in Mambasa territory (Ituri) emptied classrooms; school IPC reinforced. 28 Sep: denial narratives still active in two territories |
| `data/web_research/flexible_summary.json` | Historical BDBV case-fatality range **25 % to 51 %** (scoping review); 2007 Uganda BDBV reanalysis Rt **1.55 (1.02–2.36)** pre-control and **0.50 (0.17–1.15)** post; US CDC branching-process **R0 2.51 (IQI 2.27–2.82)** with **average interval between cases 10–16 days**; rolling-origin forecast-evaluation preprint (30 Jul) showing a Gompertz benchmark with 80 % interval coverage of only 25.9–34.1 % (cases) and 0.0–23.5 % (deaths) — a standing warning against saturating-growth extrapolation and against narrow bands |
| `data/processed/README_bdbv2026_mobility_data.md` | Manifest `checked_at` **2026-07-27T00:18:32Z**, review date 2026-09-17, snapshot **unchanged for a ninth week**. Used qualitatively only; no numerical mobility input enters a DRC-only count forecast |
| `data/processed/uganda/*` | Uganda dashboard frozen at 2026-07-28 (20 confirmed cases, 2 deaths). Recorded for completeness; no Uganda rows are emitted this run |

### 1a. Reconciling the sources

**(i) The anchor is the CSV's own last row and it closes to the unit against three independent
voices.** `DRC_numerical_data_daily.csv` 2026-09-26 = **8,067 / 3,901**; the metadata `insp_fallback`
for the same date (SitRep N°135) = **8067 / 3901**; `spread_summary.json`'s quotation of N°135 =
**8,067 confirmed cases and 3,901 confirmed deaths (CFR 48.4 %)**; and AP copy (28 Sep) reports
**8,067 and 3,901 as of 26 September** from the health ministry. Crude CFR 3901/8067 = **48.358 %**,
printed as 48.4 % ✓. Unlike last week, the anchor needs **no** one-day extension beyond the CSV.

**(ii) The whole week closes to the unit, with no dump and no interpolation.**
Cases 7672 +61 = 7733 +40 = 7773 +47 = 7820 +70 = 7890 +56 = 7946 +43 = 7989 +78 = **8,067**.
Sum of daily increments **395** = 8067 − 7672 ✓.
Deaths 3699 +33 = 3732 +27 = 3759 +20 = 3779 +20 = 3799 +34 = 3833 +19 = 3852 +49 = **3,901**.
Sum **202** ✓.
**Provincial splits from the sitrep quotations (20–26 Sep):**
Ituri 34+19+35+31+35+31+57 = **242** → cumulative 5,913 → **6,155** ✓;
North Kivu 23+13+11+31+17+9+17 = **121** → 1,402 → **1,523** ✓;
Haut-Uélé 4+5+0+6+3+3+3 = 24; Tshopo 0+3+0+1+0+0+0 = 4; Bas-Uélé 0+0+0+1+1+0+1 = 3; Sud Ubangi 1.
242 + 121 + 24 + 4 + 3 + 1 = **395** ✓.
Provincial deaths: Ituri 2,703 → 2,834 = **131**; North Kivu 850 → 906 = **56**; residual **15**.
131 + 56 + 15 = **202** ✓.
Community / intra-CTE national death split 20–26 Sep: community 22+14+13+11+23+10+34 = **127**
(62.9 %), intra-CTE **75** (37.1 %); 127 + 75 = 202 ✓ (last week 61.2 % / 38.8 % — essentially flat).
**No harmonisation dump anywhere in the week.**

**(iii) The laboratory positives equal the confirmations, day by day.** Ituri positives from
`npi_summary.json` (34, 19, 35, 31, 35, 31, 57) and North Kivu (23, 13, 11, 31, 17, 9, 17) are
*identical* to the provincial new-case counts in `spread_summary.json`. National: on 26 September
78 positives from 422 samples, matching N°135's 78 new cases ✓. Two independently summarised pillars
agree to the unit, so the case series and the denominator series in §4c are mutually consistent.

**(iv) The 2026-09-16 deaths cell is now blank.** Last run it read 3605 and reconciled exactly
(3577 + 28 = 3605, 3605 + 34 = 3639). Its loss removes one point from the *death* 7-day rolling
series; I interpolate it as **3,608** (midpoint of 3,577 and 3,639) for the single rolling point that
needs it, flag it as an interpolation, and use **no** interpolated value anywhere in the weekly
Saturday-to-Saturday arithmetic (which needs 09-12, 09-19 and 09-26 only, all present).

**(v) WHO report 19 vs INSP daily data — a window difference, not a contradiction.** WHO's 21-day
comparison ends **20 September** and therefore still records North Kivu at **+72.7 %**, while noting
"an apparent decline in the most recent days"; the INSP daily data for 20–26 September is newer and
records NK at 121 cases, down from 133. Where the windows overlap, WHO's **7,733 / 3,732 as of
20 September** is **identical** to the CSV row for 2026-09-20 ✓, and WHO's 63 health zones matches
INSP's 63 ✓.

**(vi) Contested qualitative sources, and how they are treated.** The health ministry (27 Sep, data to
22 Sep) reports falling cases, deaths, positivity and reproduction number; WHO's own regional
epidemiologist quantifies Ituri at −26 %; WHO headquarters simultaneously warns (28 Sep) that the
outbreak is on track to surpass West Africa 2014–16 in total burden — a statement about *cumulative*
size, not about the weekly rate, and therefore not in conflict with a declining weekly curve. Contact
tracing is the weakest link and is treated as a reason for width, not direction: INSP's own
percentages are internally inconsistent across consecutive reports (32,745 → 32,342 → 29,542 → 30,018
→ 31,034 denominators on five consecutive days) and WHO's own expectation of ~420,000 contacts against
~30,000 listed implies that contact-based case-finding covers a small fraction of chains. No
contact-tracing percentage moves any part of the median.

## 2. Scoring the prior run (2026-09-22; its +1 horizon was 2026-09-27)

The prior anchored at 2026-09-19 (7,672 / 3,699) and its +1 was Sunday **27 September**, an 8-day
increment (20–27 Sep). The repo series stops at **26 September**, so I score the 7 observed days and
carry one estimated day.

Observed 20–26 September = **395 cases, 202 deaths**.
Carry for 27 September (Sunday): observed Sunday confirmations were 58 (13 Sep) against a week mean of
67.4/day and 61 (20 Sep) against 67.9/day, ratios 0.861 and 0.898, mean **0.880**; at the week-to-26-Sep
mean of 56.4/day that is ≈ **47 cases**. Sunday deaths were 35 (13 Sep) against 32.0/day and 33
(20 Sep) against 31.7/day, ratios 1.094 and 1.041, mean 1.068; at 28.9/day that is ≈ **28 deaths**.
So the 8-day realisation is ≈ **442 cases** and ≈ **230 deaths**; cumulative ≈ **8,114 / 3,929**.

| Quantity (27 Sep, 8 d) | Prior median | lo50–hi50 | lo90–hi90 | Observed 20–26 Sep + est. 27 Sep | Verdict |
|---|---|---|---|---|---|
| DRC cases new | 520 | 465–580 | 400–680 | 395 + ≈ 47 = **≈ 442** | inside 90 %, **below lo50** (≈ P18) |
| DRC cases cumulative | 8,192 | 8,137–8,252 | 8,072–8,352 | **≈ 8,114** | inside 90 %, below lo50 |
| DRC deaths new | 245 | 215–280 | 185–340 | 202 + ≈ 28 = **≈ 230** | **inside 50 %** (≈ P35) |
| DRC deaths cumulative | 3,944 | 3,914–3,979 | 3,884–4,039 | **≈ 3,929** | **inside 50 %** |

**A recovery from last week's 90 %-interval miss, but the same directional error on cases.**
Nine-round record of the central weekly growth assumption:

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
| 2026-09-22 | 0.96 (+1 week) | **0.837** | **high**, 1.147× |

Five high, four low overall — but the **last two rounds are both high, both in the declining phase**.
The 2026-09-22 run explicitly set its median between the ensemble median and mean to guard against
over-reacting to the last window; the guard was itself the error, because the long-window estimators
in that ensemble were mechanically contaminated by the pre-peak rise. If last week I had simply
carried the last observed ratio (0.792) I would have projected 374 against an observed 395 — a −5 %
error rather than +15 %.

**Six changes made as a result.**
1. **The ensemble is re-weighted by construction, not by feel.** The four long-window estimators
   (#4, #5, #8, #9 in §4d) average over windows that still contain the rising phase and therefore lag
   any turn by construction. They stay in the ensemble for transparency but the median is now placed
   at the **ensemble mean (0.889)** rather than between mean and median; the ensemble median is 0.854
   and the last observed ratio 0.837, so the median is still a deliberate hedge *upward* against
   over-reaction — just a much smaller one than last week's.
2. **No right-truncation carry.** Last run added +2 % because the anchor day was low. This run's
   anchor day (26 Sep) is the week's **highest** day (78 cases, 34 community deaths, 422 samples), so
   there is nothing to correct for; if anything it is a small upward artifact (§4e).
3. **Death:case ratio raised** from the prior 0.475 → 0.468 path to **0.505 → 0.490**, because the
   observed ratio rose to 0.511 — the lag effect the prior run flagged as a P75/P95 risk has
   materialised in the median.
4. **Increment intervals widened again** at +2..+4 (§4h): effective σ 0.16 / 0.235 / 0.31 / 0.385,
   with an explicit asymmetric upper add-on above P85 for reconciliation and resurgence.
5. **Nineteen quantiles instead of five.** The schema now requires lo90…hi90; each remains a single
   coherent scenario path, so `cumulative = anchor + Σ new` holds at every quantile.
6. **Uganda rows dropped** — the task scope is DRC only this run.

## 3. Frame

* **Weekly reporting week-ending = Sunday. Re-verified from first principles.** 2024-01-01 was a
  Monday; 2024 is a leap year (366 d, 366 mod 7 = 2) → 2025-01-01 Wednesday; 2025 = 365 d (mod 7 = 1)
  → **2026-01-01 Thursday**. Day-of-year of 2026-09-26 = 31+28+31+30+31+30+31+31+26 = **269**;
  (269−1) mod 7 = 268 mod 7 = 2; Thursday + 2 = **Saturday**, so the anchor is a Saturday ✓.
  2026-10-04 has doy 277; (277−1) mod 7 = 276 mod 7 = 3; Thursday + 3 = **Sunday** ✓; the same
  remainder 3 holds for 10-11 (doy 284), 10-18 (291) and 10-25 (298) ✓. forecast_date 2026-09-29 is
  doy 272, (272−1) mod 7 = 5 → **Tuesday** ✓. Corroboration: WHO external situation reports 18 and 19
  carry data "as of" 13 September (doy 256, remainder 3) and 20 September (263, remainder 3) — both
  Sundays ✓.
* **Anchor.** `anchor_date` = **2026-09-26**, the latest date on or before the cutoff on which the DRC
  series reports cumulative confirmed cases or deaths. `anchor` = **8,067 confirmed cases** and
  **3,901 confirmed deaths**. Supporting detail at that date: crude CFR **48.36 %**, recoveries
  **2,070**, 773 patients in isolation, **63 of 167 health zones (37.7 %) in seven provinces**,
  Ituri 6,155/2,834, North Kivu 1,523/906.
* **Horizons** (the first four Sundays strictly after 2026-09-29): **+1 = 2026-10-04,
  +2 = 2026-10-11, +3 = 2026-10-18, +4 = 2026-10-25**, with `days_from_anchor` = **8 / 15 / 22 / 29**.
* **Bridging interval.** `new` at **+1 spans 8 days (27 September – 4 October inclusive)** — one day
  longer than a week, because the anchor is a Saturday. `new` at +2/+3/+4 spans the clean 7 days
  ending on the horizon date (5–11 Oct, 12–18 Oct, 19–25 Oct). Note that 27 September has already
  occurred in real time but **no value for it exists anywhere in this repository**, so it is forecast
  like the rest of the window.
* **Country.** DRC only. `spread_summary.json` carries Uganda as `ended` (last confirmed case
  2026-06-21, MoH declaration 28 July), with Kampala and Wakiso also `ended`; France and Germany are
  single exported/medevac records with no in-country chain. Haut-Uélé, Tshopo, Bas-Uélé, Sud Ubangi
  and South Kivu are DRC transmission settings with no independent series in the repo and sit inside
  the national total.

## 4. The arithmetic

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
| 2026-09-19 | 7672−7200 = **472** | 67.4 | 3699−3475 = **224** | 32.0 | 0.475 |
| **2026-09-26** | 8067−7672 = **395** | **56.4** | 3901−3699 = **202** | **28.9** | **0.511** |

Week-on-week case ratios: 472/596 = **0.792**, then 395/472 = **0.8369**. Two-week geometric mean
√(0.792 × 0.8369) = √0.662824 = **0.8142**.
Death ratios: 224/300 = 0.747, then 202/224 = **0.902**.

**Sunday-to-Sunday cumulative differences** (the reporting week; 27 Sep not yet in the repo):

| Week ending (Sun) | Cases | Deaths |
|---|---|---|
| 2026-08-09 | 4381−3802 = **579** | 2011−1707 = **304** |
| 2026-08-16 | 5021−4381 = **640** | 2378−2011 = **367** |
| 2026-08-23 | 5584−5021 = **563** | 2680−2378 = **302** |
| 2026-08-30 | 6100−5584 = **516** | 2950−2680 = **270** |
| 2026-09-06 | 6686−6100 = **586** | 3226−2950 = **276** |
| 2026-09-13 | 7258−6686 = **572** | 3510−3226 = **284** |
| 2026-09-20 | 7733−7258 = **475** | 3732−3510 = **222** |

**The 7-day rolling case total, day by day** (`cum(t) − cum(t−7)`), from the 9 September peak:

600 (9 Sep), 586, 591, **596 (12 Sep)**, 572, 588, 561, 533, 519, 501, 472 (19 Sep), **475 (20 Sep)**,
428, 416, 415, 405, **375 (25 Sep)**, **395 (26 Sep)**.

Seventeen days below the peak; **−33.8 % off the 596 of 12 September** and −34.2 % off the 9 September
peak of 600. The last point ticks **up** (375 → 395) — see §4e.

The death 7-day rolling total: 300 (12 Sep), 284, 278, 267, 256, 241, 239, 224 (19 Sep), 222, 214,
202, ≈191\*, 194, 176, **202 (26 Sep)** (\*the 23 Sep point uses the interpolated 09-16 value of
3,608, §1a(iv)). Down **−32.7 %** from 12 September, with the same last-day tick up.

### 4b. Where the decline comes from — the structural decomposition

| Province | 7 d to 5 Sep | 7 d to 12 Sep | 7 d to 19 Sep | **7 d to 26 Sep** | last ratio | share of last 7 d |
|---|---|---|---|---|---|---|
| **Ituri** | ≈ 349 | 289 | 298 | **242** | **0.812** | **61.3 %** |
| **North Kivu** | ≈ 203 | 269 | 133 | **121** | **0.910** | **30.6 %** |
| Haut-Uélé + Tshopo + Bas-Uélé + Sud Ubangi | ≈ 34 | 38 | 41 | **32** | 0.780 | 8.1 % |
| **National** | 563 | 596 | 472 | **395** | **0.837** | 100 % |

(Ituri and NK for weeks to 5 and 12 September are the reconstructions carried in earlier runs from the
same INSP quotations; the 19 and 26 September columns are re-derived here from provincial cumulatives
and reconcile to the unit in §1a(ii).)

**WHO external situation report 19 (data as of 20 September), comparing 10–30 August with
31 August – 20 September:**
* **National 1,633 confirmed cases, −5.0 %** → weekly factor 0.95^(1/3) = e^(ln 0.95 / 3) =
  e^(−0.051293/3) = e^(−0.017098) = **0.983/week**.
* **Ituri −25.8 %** (1,255 → 931) → (0.742)^(1/3) = e^(−0.298313/3) = e^(−0.099438) = **0.905/week**.
* **Haut-Uélé −18.3 %** → (0.817)^(1/3) = e^(−0.202091/3) = e^(−0.067364) = **0.935/week**.
* **Nord-Kivu +72.7 %** (341 → 589) → (1.727)^(1/3) = e^(0.546552/3) = e^(0.182184) = **1.200/week**,
  with WHO itself noting the province peaked mid-September and shows "an apparent decline in the most
  recent days".
* Tshopo 10 → 20; two further zones seeded (Bulu, Sud-Ubangi; **Dungu**, Haut-Uélé, on the South
  Sudan border).
* Health-zone detail inside Ituri: **Bunia −29.5 %, Rwampara −45.3 %, but Mongbwalu +79.5 %** — the
  decline is real but uneven.

### 4c. Is the decline real, or a testing/reporting artifact? (the discriminating test)

**Laboratory denominators, read day by day from `npi_summary.json` for 20–26 September and set against
the full seven-day window 13–19 September read last run.**

*Ituri:*

| Window | Samples | Positives | Samples/day | Positivity |
|---|---|---|---|---|
| 7 – 10 Sep | 1,223 | 173 | 305.8 | 14.1 % |
| 13 – 19 Sep | 1,311 | 298 | 187.3 | 22.7 % |
| **20 – 26 Sep** | 116+172+190+257+202+315+212 = **1,464** | 34+19+35+31+35+31+57 = **242** | **209.1** | **16.5 %** |

*North Kivu:*

| Window | Samples | Positives | Samples/day | Positivity |
|---|---|---|---|---|
| 7 – 10 Sep | 586 | 143 | 146.5 | 24.4 % |
| 13 – 19 Sep | 1,095 | 133 | 156.4 | 12.1 % |
| **20 – 26 Sep** | 229+180+130+162+218+135+179 = **1,233** | 23+13+11+31+17+9+17 = **121** | **176.1** | **9.8 %** |

**Both provinces now give the same verdict, and last week's single dissenting reading has reversed.**

* **Ituri: the fall is real, and the reading that kept last week's upper tail fat is dead.** Last week
  Ituri's flat count sat on a denominator that had fallen 38.8 %; this week the denominator **rose
  11.6 %** (187.3 → 209.1 samples/day, reaching 315 on 25 September) and positivity **fell from
  22.7 % to 16.5 %** while reported cases fell 298 → 242 (−18.8 %). Falling positivity on a *growing*
  denominator cannot be manufactured by detection contraction. Corroborated by capacity: Ituri bed
  occupancy **43.3 % → 37.4 %** of 1,015 beds, with 73 admissions against 77 exits on 26 September.
  Corroborated independently by WHO report 19 (Ituri −25.8 % over 21 days) and at zone level by Bunia
  −29.5 % and Rwampara −45.3 %.
* **North Kivu: the fall continues and also survives the denominator test.** Positivity **12.1 % →
  9.8 %** on a denominator up **12.6 %** (156.4 → 176.1 samples/day). Cases 133 → 121. Bed pressure
  resolved: the province ran at 145.6 % of standard capacity on 13 September, 95.6 % on 19 September,
  and by 26 September had **223 patients in 354 ETC beds (63.0 %)** after two new Butembo centres
  opened on 21–22 September. **Biena (Lubero) reached 13 consecutive days without a confirmed case on
  26 September.**
* **Combined Ituri + North Kivu**: positivity **431/2,406 = 17.9 % (13–19 Sep) → 363/2,697 = 13.5 %
  (20–26 Sep)**, a 25 % relative fall on a 12.1 % larger denominator. Nationally on 26 September:
  **78 positives from 422 samples (18.5 %)**; across the whole week **395 from 2,902 samples
  (13.6 %)**.

**Second leg — the surveillance funnel.** Alerts 20–26 September: 1,764, 1,898, 2,806, 2,173, 1,877,
≈1,920, 2,340 ≈ **14,778**, i.e. ~2,111/day against ~2,275/day quoted for 13–19 September — down ~7 %,
against cases down 16 %. Validated suspected cases 318, 359, 449, —, 300, —, 355 against a 13–19
September mean of ~407 — down ~15 %, in line with cases. Points of entry remained 100 % functional
with 243,796–273,221 travellers/day at 97.5–98.1 % screening. **A case count falling faster than the
alert funnel, on a growing laboratory denominator, is signal.**

**Third leg — the detection-ceiling diagnostic is mixed this week.** The signature of saturated
detection is flat cases with a *rising* death:case ratio. Cases fell 16.3 % and the ratio **rose**
0.475 → 0.511. But the community share of confirmed deaths was **flat at 62.9 %** (127/202) against
61.2 % last week, and the resolved-case CFR **eased** 66.62 % → 3901/(3901+2070) = **65.33 %**, with
recoveries up 191 in the week (1,879 → 2,070, 27.3/day). I read the ratio rise as the **lag** effect
of a declining epidemic (this week's deaths resolve from last week's larger cohort) rather than as a
detection ceiling, and carry it in the median (§4g) rather than only in the tail.

**Counter-evidence that keeps the upper tail fat.**
1. **The last observed day is the week's highest** (78 cases, 34 community deaths, Ituri positivity
   26.9 %) and the 7-day rolling total turned **up** on 26 September, 375 → 395 (§4e).
2. **Geographic expansion has not stopped.** Two new health zones in the last 21 days — **Bulu**
   (Sud-Ubangi, CAR border) and **Dungu** (Haut-Uélé, South Sudan border) — and **Mongbwalu +79.5 %**
   inside Ituri. Sixty-three zones in seven provinces.
3. **North Kivu remains the volatile leg**: 108 → 203 → 269 → 133 → 121, and WHO's smoothed 21-day
   measure is still **+72.7 %/period (1.200/week)**. Beni and Mabalako supplied the largest single-day
   clusters of the week (Beni 14 on 23 Sep, 12 on 24 Sep; Beni and Mabalako 6 each on 26 Sep).
4. **Industrial action reached the North Kivu epicentre.** Response providers in **Beni struck from
   21 September** over 3–4 months of unpaid bonuses, suspending communication, community engagement and
   psychosocial support; WHO says (28 Sep) the country is running out of health workers; Africa CDC
   counts **50 health-worker deaths**.
5. **Violence against burial teams**: a team attacked at the **Katula cemetery, Beni, on 24 September**
   with a fatal shooting, and four swab failures the next day; in Ituri **13, 19, 25 and 9 bodies went
   unswabbed** on 20, 22, 23 and 24 September. Unswabbed community deaths are unconfirmed cases.
6. **Contact tracing is the weak link and deteriorating**: follow-up 83.4 % (23 Sep) → **74.7 %
   (26 Sep)**, with Tshopo at 34.8 % on 24 September, and WHO's own arithmetic implying ~30,000
   contacts listed against ~420,000 expected.
7. **Every documented revision in this series has been upward**, including a 272-case retrospective
   dump on 22 July (10.7 % of the then-cumulative 2,536).

**Counter-evidence that stops me projecting the full −16.3 % forward.**
1. **Reported counts are cushioned by laboratory expansion.** Reported cases = positivity ×
   samples. Ituri + NK positivity fell 0.754× week-on-week while samples grew 1.121×; the product
   0.845 is the observed case ratio. Sample growth at 12 %/week cannot continue indefinitely, but with
   **US$267 m (US, 23 Sep)**, **US$175 m + US$80 m (World Bank, 25 Sep)** and WHO procuring ~US$1.5 m
   of laboratory supplies, detection capacity will keep expanding for at least the forecast window —
   which makes the *reported* decline shallower than the underlying one.
2. **The within-week pattern is flat, not falling.** Daily cases 20–26 September: 61, 40, 47, 70, 56,
   43, 78. The first three days average 49.3/day on 1,107 samples; the last four average 61.75/day on
   1,795 samples. Positivity is nearly identical across the two halves (13.4 % vs 13.8 %), so the
   week's drop is a *level shift* from the previous week plus a mid-week laboratory dip, not a
   continuing within-week slide.
3. **Long-window and structural estimators are all near flat** (#4 0.957, #5 0.973, #8 0.983,
   #9 0.998 in §4d), and WHO's own national 21-day measure is only −5.0 %.
4. **Ebola declines have long tails.** With 63 affected zones across seven provinces and new
   seedings, the national curve is a sum of many small local epidemics at different phases; the
   observed two-week 0.814 is unlikely to persist unchanged for four more weeks.
5. **The nine-round record** shows over-reaction to the last window is this forecaster's dominant
   failure mode in *both* directions.
6. **Vaccination cannot yet be credited.** Ervebo reached the epicentre only on 19 September and is
   running at **135 doses/day against a 300/day target in Bunia** (27 Sep); national coverage was
   3,771 as of 17 September, ~7.5 % of the 50,000 frontline doses; North Kivu was still receiving
   cold-chain freezers on 24 September; and cross-protection against Bundibugyo rests on animal data
   only (three of four non-human primates, one ferret study). BDBV-specific vaccines (Oxford ChAdOx1,
   Moderna mRNA) are in Phase I. **No vaccine effect enters the median**; it supports P05–P15 at +3/+4
   only.

### 4d. Central growth — an ensemble of ten

All computed here, by hand, from in-repo data.

| # | Framing | g/week |
|---|---|---|
| 1 | Log-linear fit to the 7-day rolling total, **21 days** (6–26 Sep), slope −0.0245598/day | **0.842** |
| 2 | Log-linear fit to the 7-day rolling total, **14 days** (13–26 Sep), slope −0.0352029/day | **0.782** |
| 3 | Log-linear fit to the 7-day rolling total, **7 days** (20–26 Sep), slope −0.0301600/day | **0.810** |
| 4 | Log-linear fit to eight **Saturday** weeks 546, 651, 569, 527, 563, 596, 472, 395, slope −0.0436739/wk | **0.957** |
| 5 | Log-linear fit to seven **Sunday** weeks 579, 640, 563, 516, 586, 572, 475, slope −0.0278074/wk | **0.973** |
| 6 | Non-overlapping **14-day blocks**: 1,159 (30 Aug–12 Sep) → 867 (13–26 Sep), ratio 0.74805 over 2 wk | **0.865** |
| 7 | Last **Saturday-week ratio** 472 → 395 | **0.837** |
| 8 | **WHO report 19 national 21-day** measure, −5.0 % | **0.983** |
| 9 | **Structural, WHO 21-day province rates** × current shares: 0.6127×0.905 + 0.3063×1.200 + 0.0810×0.94 | **0.998** |
| 10 | **Structural, two-week province geometric ratios** × current shares: 0.6127×0.915 + 0.3063×0.671 + 0.0810×0.918 | **0.840** |

Worked arithmetic for #1: n = 21, x = 0…20, x̄ = 10, Σ(x−x̄)² = 2×385 = 770; the rolling totals are
586, 571, 593, 600, 586, 591, 596, 572, 588, 561, 533, 519, 501, 472, 475, 428, 416, 415, 405, 375,
395 with logs 6.373321, 6.347390, 6.385194, 6.396930, 6.373321, 6.381816, 6.390241, 6.349127,
6.376727, 6.329721, 6.278515, 6.251904, 6.216606, 6.156984, 6.163315, 6.059123, 6.030685, 6.028278,
6.003887, 5.926926, 5.978886; Σ(x−x̄)y = 331.649289 − 350.560308 = **−18.911019**; slope =
−18.911019/770 = −0.0245598/day; ×7 = −0.171919 → g = e^(−0.171919) = **0.8420**.
Worked arithmetic for #2: n = 14, Σ(x−x̄)² = 227.5; Σ(x−x̄)y = 146.824373 − 154.833034 =
**−8.008661**; slope = −0.0352029/day; ×7 = −0.246420 → g = e^(−0.246420) = **0.7816**.
Worked arithmetic for #4: logs 6.302621, 6.478510, 6.343882, 6.267191, 6.333286, 6.390241, 6.156984,
5.978886; x̄ = 3.5, Σ(x−x̄)² = 42; Σ(x−x̄)y = 49.070566 − 50.904868 = **−1.834302**; slope =
−0.0436739/week → g = e^(−0.043674) = **0.9573**.
Worked arithmetic for #6: 7200 − 6041 = 1,159; 8067 − 7200 = 867; 867/1159 = 0.74805; √0.74805 =
**0.8649**.
Worked arithmetic for #9: shares from §4b (61.27 % Ituri, 30.63 % NK, 8.10 % other) × WHO's 21-day
weekly factors: 0.6127 × 0.905 = 0.554494; 0.3063 × 1.200 = 0.367560; 0.0810 × 0.94 = 0.076140;
sum = **0.99819**.
Worked arithmetic for #10: Ituri 242/289 = 0.8374 over two weeks → √ = 0.9151; NK 121/269 = 0.4498 →
√ = 0.6707; other 32/38 = 0.8421 → √ = 0.9177; 0.6127×0.9151 + 0.3063×0.6707 + 0.0810×0.9177 =
0.560683 + 0.205435 + 0.074334 = **0.84045**.

Sorted: 0.782, 0.810, 0.837, 0.840, **0.842, 0.865**, 0.957, 0.973, 0.983, 0.998.
**Median of the ten = 0.8535; mean = 0.8887.** The ensemble is still bimodal — six short-window and
structural estimators at 0.78–0.87 and four long-window ones at 0.96–1.00 — but the bimodality is
now **mechanical**: estimators #4, #5, #8 and #9 all average over windows that still contain the
pre-peak rise (#4 and #5 start on 8 and 9 August; #8 and #9 reach back to 10 August), so they lag any
turn by construction. That is the lesson of §2 and is why the median is placed at the ensemble **mean**
rather than between mean and median.

### 4e. Right-truncation and the last-day tick — quantified, and this time upward

Daily confirmations 20–26 September: 61, 40, 47, 70, 56, 43, **78**. Day-of-week values over the last
three weeks: Sat (87, 58, **78**), Sun (82, 58, 61), Mon (71, 87, 40), Tue (86, 59, 47), Wed (99, 71,
70), Thu (80, 66, 56), Fri (91, 73, 43). The anchor day 26 September is a **Saturday** and its 78 is
**7.6 % above** the mean of the two preceding Saturdays (72.5), while the week as a whole is 16.3 %
below the preceding week — so on a day-of-week-adjusted basis the anchor day runs roughly **29 %
above** the week's own level.

The mechanism is visible: **34 of the 78 confirmations on 26 September were community deaths confirmed
by post-mortem swab**, against 10 on 25 September and a week mean of 18.1. Ituri's positivity on
26 September was **26.9 %**, the week's highest, against 9.8 % the day before on a larger sample.
Post-mortem swab results arrive in batches; the 25th/26th pair averages to 22 community deaths/day,
close to the weekly mean. Alerts on 26 September were 2,340 (second-highest of the week) but
verification was **89.1 %**, the week's *lowest*.

**Conclusion: there is no downward truncation to correct, and a small upward batching artifact in the
anchor day.** I therefore apply **no truncation carry** (last run applied +2 % in the opposite
situation), use **395** as the level entering the window, and note that the ~+20 cases of batching in
the anchor day is one reason the median sits at the ensemble mean rather than above it.

### 4f. Central path for cases

Level entering the window: **r₀ = 395/week = 56.43/day** — below the 14-day mean (62.0/day) and
essentially level with the last four days (61.75/day, but on the week's largest sample volumes).

**Central weekly growth 0.90, 0.89, 0.89, 0.88.** Geometric mean over the four weeks
(0.90 × 0.89 × 0.89 × 0.88)^(1/4): product = 0.90×0.89 = 0.801; ×0.89 = 0.712890; ×0.88 = 0.627343;
ln 0.627343 = −0.466223; /4 = −0.116556; e^(−0.116556) = **0.890/week** — i.e. **essentially the
ensemble mean (0.8887)**, above the ensemble median (0.8535) and above the last observed ratio
(0.837), a deliberate but much smaller upward hedge than last run's.

The structural path underneath it, which is what fixes the shape:

| Week | Ituri (g) | North Kivu (g) | Other | Total | implied national g |
|---|---|---|---|---|---|
| observed, 7 d to 26 Sep | 242 | 121 | 32 | **395** | — |
| +1 (7 d equiv.) | 213 (0.88) | 111 (0.92) | 31 (0.98) | 355 | 0.899 |
| +2 | 185 (0.87) | 102 (0.92) | 30 (0.97) | 317 | 0.893 |
| +3 | 161 (0.87) | 92 (0.90) | 29 (0.96) | 282 | 0.890 |
| +4 | 140 (0.87) | 83 (0.90) | 28 (0.95) | 251 | 0.890 |

Ituri's assumed **0.87–0.88/week** sits between its last observed ratio (0.812) and WHO's smoothed
21-day rate (0.905), and is now supported on both sides: a growing denominator with falling positivity
(§4c) and two big zones measured at −29.5 % (Bunia) and −45.3 % (Rwampara). It is held above 0.812
because Mongbwalu is measured at **+79.5 %** and Africa CDC's earlier "some Ituri zones showing slight
increases" has not been retracted.
North Kivu's assumed **0.90–0.92/week** is essentially at its last ratio (0.910) and far below WHO's
smoothed 1.200; the province is the main upside risk (Beni/Mabalako clusters, the Beni providers'
strike from 21 September, the Katula cemetery violence) and the main downside risk (positivity already
down to 9.8 %, bed pressure resolved, Biena 13 days case-free).
"Other" is held near flat (0.95–0.98) because Haut-Uélé is falling (−18.3 %) but Tshopo is rising
(10 → 20) and two new zones were seeded in the last 21 days.
Four-week geometric mean of the structural total (251/395)^(1/4) = e^(ln 0.635443 / 4) =
e^(−0.113389) = **0.8928** ✓ — the same as the headline path to three decimals.

*Why not 0.837 (the last observed ratio) or 0.814 (the two-week mean):* laboratory expansion cushions
the reported series (§4c counter-point 1), the within-week pattern is flat (counter-point 2), four
independent long-window estimators sit at 0.96–1.00, new zones are still being seeded, and the
nine-round record punishes over-reaction.
*Why not 0.95 or flat:* the decline is now two weeks old, monotone in the rolling total until the
final day, and — decisively — **corroborated by falling positivity on a growing denominator in both
provinces that supply 92 % of the flow**, by falling bed occupancy in both, by WHO's own −5.0 % / −25.8 %
measurements, and by the health ministry's report of falling cases, deaths, positivity and Rt.
**A turning point is not imposed: it is already in the data.** The median never declines faster than
the fastest ensemble member (0.782) and never grows.

| Horizon | days | 7-day block from anchor | increment | implied weekly g |
|---|---|---|---|---|
| +1 (to 4 Oct) | **8** | B1 (27 Sep–3 Oct) = 395 × 0.90 = 355.5, plus one day of B2 (316.4/7 = 45.2) | 400.7 → **400** | 0.90 |
| +2 (to 11 Oct) | 7 | B2 (4–10 Oct) = 355.5 × 0.89 = 316.4, −45.2 +40.2 | 311.4 → **310** | 0.89 |
| +3 (to 18 Oct) | 7 | B3 (11–17 Oct) = 316.4 × 0.89 = 281.6, −40.2 +35.4 | 276.8 → **275** | 0.89 |
| +4 (to 25 Oct) | 7 | B4 (18–24 Oct) = 281.6 × 0.88 = 247.8, −35.4 +31.2 | 243.6 → **245** | 0.88 |

(The one-day carries shift each 7-day block forward to the Sunday-ending horizon window; B5 =
247.8 × 0.88 = 218.1 supplies the 25 October day at 31.2.)

Cumulative: 8067 + 400 = **8,467**; +310 = **8,777**; +275 = **9,052**; +245 = **9,297**.

Consistency check on the implied 7-day-window ratios: 310/(400 × 7/8) = 310/350 = 0.886;
275/310 = 0.887; 245/275 = 0.891 ✓ — all ≈ 0.89.

**Benchmark checks.**
(a) Implied Rt with the US CDC-cited **average interval between cases of 10–16 days** (mid-point 13 d):
at +1, r = ln(0.90)/7 = −0.0150515/day → Rt = e^(−0.0150515 × 13) = e^(−0.195670) = **0.822**; at +4,
r = ln(0.88)/7 = −0.0182619/day → Rt = e^(−0.237405) = **0.789**. That sits just below **the health
minister's stated Rt of 0.9 (15 September)** — appropriate now that the ministry itself reports the
reproduction number falling further (27 September) — inside the 2007 Uganda BDBV post-intervention
credible interval (0.50, 0.17–1.15), and far below the US CDC R0 of 2.51.
(b) **P05 implies Rt ≈ 0.63** (g 0.782) and **P95 ≈ 1.00–1.04** (g 1.001 plus the resurgence add-on) —
the bottom inside the 2007 post-intervention interval, the top below the IHR EC's earlier
period-average case-based Rt of 1.24.
(c) Median daily rate runs **50.0/day at +1 to 35.0/day at +4**, against 56.4/day observed and the
health minister's "about 80 a day" quoted on 15 September (down from ~120 at the peak) — a consistent
post-peak trajectory.
(d) At Africa CDC's ~3× under-ascertainment (IHR EC 3–4×), the +4 median cumulative maps to
**≈ 27,900 true cases** (27,900–37,200). Context only; this forecast is of reported counts.

### 4g. Deaths and CFR

Same-window new deaths / new cases on 7-day Saturday windows: 0.561, 0.557, 0.510, 0.469, 0.503,
0.475, **0.511**. Trailing two-week 426/867 = **0.4913**; trailing four-week 990/2,026 = **0.4886**.

Crude cumulative CFR: 48.25 % (6 Sep) → 48.26 % (12 Sep) → 48.21 % (19 Sep) → **48.36 % (26 Sep)**
(= the sitrep's printed 48.4 % ✓). Flat at 48.2–48.4 % for five weeks.
Resolved-case CFR: 3901/(3901+2070) = **65.33 %**, easing from 66.72 % (16 Sep) and 66.62 % (17 Sep).
Recoveries 1,879 (19 Sep) → 1,935 → 1,951 → **2,070 (26 Sep)**, i.e. **+191 in the week, 27.3/day**,
up from ~22–27/day.

**Provincial mix, week to 26 September:** Ituri **131/242 = 0.541** (up from 0.483), North Kivu
**56/121 = 0.463** (down from 0.481), other **15/32 = 0.469** (up from 0.390). National check:
0.6127×0.541 + 0.3063×0.463 + 0.0810×0.469 = 0.331470 + 0.141817 + 0.037989 = **0.5113** against the
observed 202/395 = **0.5114** ✓ to four decimals.
Applying the §4f shares at +4 (Ituri 55.8 %, NK 33.1 %, other 11.1 %):
0.558×0.541 + 0.331×0.463 + 0.111×0.469 = 0.301878 + 0.153253 + 0.052059 = **0.5072** — the mix shift
toward lower-CFR North Kivu pulls the ratio down by only ~0.4 points over four weeks.

**Central same-window ratio 0.505, 0.500, 0.495, 0.490** — just below the last observed 0.511, just
above the two-week 0.491 and the four-week 0.489, with a slight downward drift. The two forces:
* **Upward — the lag.** In a declining epidemic the reported death:case ratio drifts *up*, because
  this week's intra-CTE deaths resolve from last week's larger case cohort. At −11 %/week with a
  roughly one-week lag the inflation is ~1/0.89 = 1.12. The intra-CTE share is 37.1 % and those deaths
  carry a genuine lag; INSP continues to report intra-CTE deaths "pending allocation by health zone".
* **Downward — case management.** Resolved-case CFR 66.6 % → **65.33 %**; Ituri occupancy 43.3 % →
  37.4 %; recoveries up to 27.3/day; two new Butembo ETCs opened 21–22 September; 37 patients
  declared cured on 26 September alone; Rwampara reports two deaths in a week against ~ten a day at
  onset.

These roughly offset, with the downward force slightly ahead by +4 as the mix shifts to North Kivu.

* +1: 0.505 × 400 = 202.0 → **202**; cumulative **4,103**
* +2: 0.500 × 310 = 155.0 → **155**; cumulative **4,258**
* +3: 0.495 × 275 = 136.1 → **136**; cumulative **4,394**
* +4: 0.490 × 245 = 120.1 → **120**; cumulative **4,514**

Implied crude cumulative CFR: 4103/8467 = **48.46 %**, 4258/8777 = **48.51 %**, 4394/9052 =
**48.54 %**, 4514/9297 = **48.55 %** — drifting up ~0.19 points from the observed 48.36 %, which is
the correct direction for a declining epidemic with a case-to-death lag, and far below the 65.33 %
resolved-case figure. Implied deaths/day at +1 = 202/8 = **25.3**, against the observed 28.9/day,
i.e. falling in step with cases. Increment CFR over the four weeks **613/1,230 = 49.8 %**, against the
last fortnight's observed 426/867 = **49.1 %** and the last week's **51.1 %** — above the fortnight
and below the last week, and at the top of the in-repo historical BDBV **25–51 %** band, where this
outbreak has been throughout.

*Lag treatment.* Deaths are modelled off same-window cases rather than lagged cases because **62.9 %
of confirmed deaths in this series are community deaths confirmed by post-mortem swab** — for those
the lag is zero, since death confirmation *is* case confirmation. The remaining 37.1 % carry a real
lag, which is why the median ratio is set above the four-week trailing mean and why the upper paths
use rising ratios while the lower paths use falling ones.

### 4h. Intervals — coherent percentile paths and the dependence assumed

**Dependence.** The dominant uncertainty is about the **regime** — how fast the decline continues,
whether North Kivu re-accelerates, whether reporting is suppressed by strikes and burial-team violence
or inflated by laboratory expansion and retrospective reconciliation. Regimes persist across weeks;
week-to-week counting noise is small by comparison (395 cases/week implies a Poisson CV of ~5 %).
I therefore assume the four weekly increments are **strongly positively dependent through a single
latent weekly-growth draw**: each reported percentile is one internally consistent scenario path in
which a path that is low at +1 stays low at +2…+4. Formally, for a standard normal draw z,
`new(+1) = 400 × e^(0.16 z)` and `g = 0.885 × e^(0.075 z)` with `new(+h) = new(+1) × (7/8) × g^(h−1)`
for h ≥ 2. Consequently `cumulative = anchor + Σ new` holds **exactly at every percentile**, and in
particular the +1 cumulative quantile equals anchor + the matching +1 new quantile. This is the
*widest* coherent choice for the cumulative (perfect dependence maximises the sum's spread) and is
deliberate given the interval misses in §2.

**Calibrating the width.** Week-on-week ratios of Saturday-ending 7-day windows since mid-July (the
week ending 25 July taken net of its documented +272 retrospective dump, i.e. 584): 0.938, 0.996,
1.192, 0.874, 0.926, 1.068, 1.059, 0.792, **0.837**. Logs −0.064005, −0.003606, 0.175898, −0.134645,
−0.076662, 0.066070, 0.056948, −0.233207, **−0.178093**; sum −0.391302; mean −0.043478; Σ squared
deviations 0.135753; variance (n−1 = 8) 0.016969 → **SD = 0.1303 per week in log space** (0.1284 last
run).
Separately, the **trend** is uncertain: the logs of the ten ensemble g values in §4d are −0.171975,
−0.245900, −0.210721, −0.043952, −0.027371, −0.145026, −0.177930, −0.017146, −0.002002, −0.174353;
mean −0.121638; Σ squared deviations 0.072559; variance (n−1 = 9) 0.008062 → **SD = 0.0898 per week**
(0.0935 last run — marginally less dispersed).
Mechanical combination at horizon h = √(0.1303² + (h × 0.0898)²) = **0.158, 0.222, 0.299, 0.382**.

**Delivered spreads.** σ₁ = **0.16** on the +1 increment (at the mechanical figure, with the extra
allowance for the 8-day bridging window, the community-death batching and the fact that no value for
27 September exists in the repo), and σ_g = **0.075** per subsequent week, giving effective spreads of
**0.16, 0.235, 0.31, 0.385** at +1…+4 — at or above the mechanical combination at every horizon.
A one-week 50 % interval is ×e^(±0.6745 × 0.16) = ×0.898 to ×1.114 and a 90 % interval
×e^(±1.645 × 0.16) = ×0.769 to ×1.301; on a +1 median of 400 that is **359–446 (50 %)** and
**307–520 (90 %)** before the upper add-on, which the paths below reproduce as 360–445 and 305–580.

**Upper add-on above P85.** The symmetric construction puts P95 at a *flat* path (g = 1.001), which
understates two one-sided risks: (a) **retrospective reconciliation** — every documented revision in
this series has been upward and the 22 July dump was 272 cases, 10.7 % of the then-cumulative 2,536;
(b) **a North Kivu / new-zone resurgence** on top of the Beni strike and burial-team violence. I add
**+15/+10/+15/+25 at P90** and **+60/+40/+60/+80 at P95** (P95 total add-on 240 = **3.0 %** of the
8,067 anchor, well inside precedent). The resulting +4 effective σ is **0.385 downward and 0.475
upward** (ln(245/130)/1.645 = 0.385; ln(535/245)/1.645 = 0.475) — deliberately asymmetric.

| Path | +1 increment | weekly g (+2…+4) | death:case | Scenario |
|---|---|---|---|---|
| **P05** | 305 | 0.782 | 0.470 → 0.432 | The decline steepens: Ituri's −25.8 %/21 days generalises and Rwampara-type collapses (−45.3 %) spread, North Kivu keeps falling from 9.8 % positivity and Biena-type zones cross 21 days case-free (seven zones already past 42 days), the Bunia/Mongbwalu Ervebo rings contribute at +3/+4, and case management keeps improving (occupancy 37.4 %, resolved CFR easing) |
| **P25** | 360 | 0.841 | 0.492 → 0.466 | The short-window estimators (#2 0.782, #3 0.810, #7 0.837, #10 0.840) are the true trend: a sustained 15–16 %/week decline, i.e. the last two weeks repeat |
| **P50** | 400 | 0.885 | 0.505 → 0.490 | An ~11 %/week decline, centred on the ensemble mean with the province structure of §4f; laboratory expansion cushions the reported series relative to true incidence |
| **P75** | 445 | 0.931 | 0.521 → 0.520 | The long-window estimators (#4 0.957, #5 0.973, #8 0.983, #9 0.998) are closer to right and the national curve flattens near 350/week: North Kivu re-accelerates from Beni/Mabalako, the newly seeded Bulu and Dungu zones establish local transmission, Mongbwalu-type increases spread inside Ituri, and deaths lag up as the admitted cohort resolves |
| **P95** | 580 | ~1.00 plus resurgence and reconciliation | 0.545 → 0.558 | The reported fall was substantially a detection artifact of the strikes (Beni from 21 Sep, Sud-Ubangi), burial-team violence and unswabbed bodies; undetected chains surface; North Kivu returns to its WHO-measured +72.7 %/period; **plus retrospective reconciliation** of ~240 cases (3.0 % of the anchor) and of intra-CTE deaths pending allocation |

**Case increments and cumulatives (19 quantiles)**

| | +1 | +2 | +3 | +4 | cum +1 | cum +2 | cum +3 | cum +4 |
|---|---|---|---|---|---|---|---|---|
| lo90 (P05) | 305 | 210 | 165 | 130 | 8,372 | 8,582 | 8,747 | 8,877 |
| lo80 (P10) | 325 | 230 | 185 | 150 | 8,392 | 8,622 | 8,807 | 8,957 |
| lo70 (P15) | 340 | 245 | 200 | 165 | 8,407 | 8,652 | 8,852 | 9,017 |
| lo60 (P20) | 350 | 255 | 210 | 175 | 8,417 | 8,672 | 8,882 | 9,057 |
| lo50 (P25) | 360 | 265 | 220 | 185 | 8,427 | 8,692 | 8,912 | 9,097 |
| lo40 (P30) | 370 | 275 | 235 | 200 | 8,437 | 8,712 | 8,947 | 9,147 |
| lo30 (P35) | 375 | 285 | 245 | 210 | 8,442 | 8,727 | 8,972 | 9,182 |
| lo20 (P40) | 385 | 290 | 255 | 220 | 8,452 | 8,742 | 8,997 | 9,217 |
| lo10 (P45) | 390 | 300 | 265 | 230 | 8,457 | 8,757 | 9,022 | 9,252 |
| **median** | **400** | **310** | **275** | **245** | **8,467** | **8,777** | **9,052** | **9,297** |
| hi10 (P55) | 410 | 320 | 285 | 255 | 8,477 | 8,797 | 9,082 | 9,337 |
| hi20 (P60) | 415 | 330 | 295 | 270 | 8,482 | 8,812 | 9,107 | 9,377 |
| hi30 (P65) | 425 | 340 | 310 | 280 | 8,492 | 8,832 | 9,142 | 9,422 |
| hi40 (P70) | 435 | 350 | 325 | 295 | 8,502 | 8,852 | 9,177 | 9,472 |
| hi50 (P75) | 445 | 365 | 340 | 315 | 8,512 | 8,877 | 9,217 | 9,532 |
| hi60 (P80) | 460 | 380 | 355 | 335 | 8,527 | 8,907 | 9,262 | 9,597 |
| hi70 (P85) | 470 | 395 | 380 | 360 | 8,537 | 8,932 | 9,312 | 9,672 |
| hi80 (P90) | 505 | 430 | 425 | 425 | 8,572 | 9,002 | 9,427 | 9,852 |
| hi90 (P95) | 580 | 495 | 515 | 535 | 8,647 | 9,142 | 9,657 | 10,192 |

**Death increments and cumulatives (19 quantiles)**, each = the matching case path × its ratio path:

| | ratio (+1…+4) | +1 | +2 | +3 | +4 | cum +1 | cum +2 | cum +3 | cum +4 |
|---|---|---|---|---|---|---|---|---|---|
| lo90 (P05) | .470 .455 .442 .432 | 143 | 96 | 73 | 56 | 4,044 | 4,140 | 4,213 | 4,269 |
| lo80 (P10) | .478 .465 .453 .443 | 155 | 107 | 84 | 66 | 4,056 | 4,163 | 4,247 | 4,313 |
| lo70 (P15) | .483 .471 .460 .451 | 164 | 115 | 92 | 74 | 4,065 | 4,180 | 4,272 | 4,346 |
| lo60 (P20) | .488 .477 .467 .459 | 171 | 122 | 98 | 80 | 4,072 | 4,194 | 4,292 | 4,372 |
| lo50 (P25) | .492 .482 .473 .466 | 177 | 128 | 104 | 86 | 4,078 | 4,206 | 4,310 | 4,396 |
| lo40 (P30) | .495 .486 .478 .472 | 183 | 134 | 112 | 94 | 4,084 | 4,218 | 4,330 | 4,424 |
| lo30 (P35) | .498 .490 .483 .477 | 187 | 140 | 118 | 100 | 4,088 | 4,228 | 4,346 | 4,446 |
| lo20 (P40) | .499 .493 .487 .481 | 192 | 143 | 124 | 106 | 4,093 | 4,236 | 4,360 | 4,466 |
| lo10 (P45) | .503 .497 .491 .486 | 196 | 149 | 130 | 112 | 4,097 | 4,246 | 4,376 | 4,488 |
| **median** | **.505 .500 .495 .490** | **202** | **155** | **136** | **120** | **4,103** | **4,258** | **4,394** | **4,514** |
| hi10 (P55) | .508 .504 .500 .495 | 208 | 161 | 143 | 126 | 4,109 | 4,270 | 4,413 | 4,539 |
| hi20 (P60) | .511 .508 .505 .500 | 212 | 168 | 149 | 135 | 4,113 | 4,281 | 4,430 | 4,565 |
| hi30 (P65) | .514 .512 .510 .506 | 218 | 174 | 158 | 142 | 4,119 | 4,293 | 4,451 | 4,593 |
| hi40 (P70) | .518 .517 .516 .512 | 225 | 181 | 168 | 151 | 4,126 | 4,307 | 4,475 | 4,626 |
| hi50 (P75) | .521 .521 .521 .520 | 232 | 190 | 177 | 164 | 4,133 | 4,323 | 4,500 | 4,664 |
| hi60 (P80) | .525 .526 .527 .526 | 242 | 200 | 187 | 176 | 4,143 | 4,343 | 4,530 | 4,706 |
| hi70 (P85) | .530 .532 .534 .535 | 249 | 210 | 203 | 193 | 4,150 | 4,360 | 4,563 | 4,756 |
| hi80 (P90) | .537 .541 .545 .548 | 271 | 233 | 232 | 233 | 4,172 | 4,405 | 4,637 | 4,870 |
| hi90 (P95) | .545 .550 .555 .558 | 316 | 272 | 286 | 299 | 4,217 | 4,489 | 4,775 | 5,074 |

The ratio band is capped at **0.558**, just below this outbreak's own observed weekly maximum of
**0.561** (week to 15 August), and floored at **0.432**, below its observed minimum of 0.469 — so the
death band is anchored to the series' own realised range rather than to an external CFR prior. The
empirical week-on-week log-SD of the ratio is 0.0696 (computed from the seven Saturday-week ratios
0.561, 0.557, 0.510, 0.469, 0.503, 0.475, 0.511: logs −0.578082, −0.585236, −0.673345, −0.757153,
−0.687284, −0.744440, −0.671386; mean −0.670989; Σ squared deviations 0.029077; variance 0.004846),
and the band uses ~0.05 at +1, i.e. slightly tighter than the raw ratio volatility because part of
that volatility is already carried by the case band. The realised weekly *death* log-SD is 0.1420
against the case 0.1303 (ratio 1.09), and the delivered death band at +1 is ~0.21 against the case
0.16 (ratio 1.3) — wider than the empirical ratio, deliberately, because of intra-CTE deaths pending
allocation and the lumpiness of post-mortem-swab batching (10 community deaths on 25 Sep, 34 on
26 Sep).

**How the width changes across horizons, and why.** On the **weekly-new increment** the 90 % width as
a share of the median runs 275/400 = **68.8 %**, 285/310 = **91.9 %**, 350/275 = **127.3 %**,
405/245 = **165.3 %** — wider than last run at every horizon (53.8 / 82.6 / 113.8 / 150.7 %). Three
reasons: realised weekly volatility rose again (0.1284 → 0.1303); the +1 window is 8 days and contains
a day (27 September) that has already happened but is unreported anywhere in the repo; and the upper
add-on for reconciliation and resurgence is explicit rather than folded into a single P95 scenario.
On the **cumulative**, the 90 % width is 275 → 560 → 910 → 1,315, i.e. 1,315/9,297 = **14.1 %** at +4
against last run's 17.5 %. That narrowing is arithmetic, not complacency: the anchor is 395 cases
higher and every projected increment is smaller, so the same relative increment uncertainty buys a
smaller cumulative spread. I accept it because the anchor week closes to the unit on cases, deaths,
provincial splits, community/intra-CTE splits **and** laboratory positives (§1a), because WHO report 19
reconciles exactly with INSP on 20 September, because four separate third-party reports reproduce four
separate daily rows of the series to the unit, and because the direction is no longer contested by any
in-repo voice — the residual uncertainty is about *how fast*, not *which way*.

**Asymmetry is deliberate.** At +4, cases: median 9,297, lo90 8,877 (−420), hi90 10,192 (+895) — a
**2.1:1 upside skew** on the cumulative despite a declining median, because a cumulative series cannot
fall and retrospective reconciliation is one-sided upward. On the *weekly-new* the log-space skew is
ln(130/245) = −0.634 against ln(535/245) = +0.781.

**Implied cumulative crude CFR at +4 by path:** 4269/8877 = **48.09 %**; 4396/9097 = **48.32 %**;
4514/9297 = **48.55 %**; 4664/9532 = **48.93 %**; 5074/10192 = **49.78 %**. All within ±1.5 points of
the observed crude **48.36 %** and far below the resolved-case **65.33 %**.
**Increment** CFRs over the four weeks: 368/810 = **45.4 %** (P05), 495/1,030 = **48.1 %** (P25),
613/1,230 = **49.8 %** (P50), 763/1,465 = **52.1 %** (P75), 1,173/2,125 = **55.2 %** (P95). P05–P50
sit inside the in-repo historical BDBV **25–51 %** band; P75 and P95 sit above it, but **inside this
outbreak's own observed weekly range** (0.469–0.561), which is the more binding comparator, and only
the P95 figure exceeds the outbreak's own maximum — justified there by the assumed reallocation of
intra-CTE deaths pending allocation on top of post-mortem-enriched confirmation.

## 5. What changed from the prior run, and why

1. **The decline is confirmed and the one dissenting diagnostic has flipped.** Ituri's laboratory
   denominator, which contracted 38.8 % last week and was the main reason last run's median did not
   extrapolate the fall, **grew 11.6 %** this week while Ituri positivity fell **22.7 % → 16.5 %**.
   Both major provinces now show falling positivity on growing denominators. Central four-week
   geometric g moves **0.9386 → 0.890**.
2. **A second falling week.** 596 → 472 → **395** on Saturday weeks; the rolling 7-day total is 33.8 %
   below its 12 September level. On the common horizon date of 11 October the case median moves
   **8,622 → 8,777** and the death median **4,149 → 4,258** — both *higher* than last run's for the
   same date, because the anchor advanced a week (+395 cases, +202 deaths) by more than the reduction
   in projected increments.
3. **WHO external situation report 19 is new** (data as of 20 September): national −5.0 %, Ituri
   −25.8 %, Haut-Uélé −18.3 %, Nord-Kivu +72.7 %, Bunia −29.5 %, Rwampara −45.3 %, Mongbwalu +79.5 %,
   with two new zones (Bulu, Dungu).
4. **No qualitative voice now disputes the direction.** The health ministry reports falling cases,
   deaths, positivity and Rt (27 Sep); WHO's regional epidemiologist quantifies Ituri at −26 %; WHO
   headquarters' warning (28 Sep) is about the *cumulative* total surpassing West Africa 2014–16, not
   about the weekly rate. Last week MSF dissented explicitly; no comparable in-repo dissent on
   direction appears this week.
5. **The death ratio moved into the median.** Observed same-window death:case rose 0.475 → **0.511**;
   the median ratio path rises from 0.475→0.468 to **0.505→0.490**, and the implied cumulative CFR now
   drifts gently *up* (48.36 % → 48.55 %) rather than gently down.
6. **The right-truncation adjustment was removed and reversed in sign of concern.** The anchor day is
   the week's highest (78 cases, 34 community deaths), a post-mortem-swab batching artifact.
7. **Detection risks concentrated in North Kivu.** The Beni response-provider strike from 21 September,
   the fatal shooting and team attack at the Katula cemetery on 24 September, contact follow-up down
   to 74.7 %, and WHO's statement that the country is running out of health workers — all carried in
   the upper paths, not the median.
8. **Interval widths raised again on the increment** (68.8 / 91.9 / 127.3 / 165.3 % of the median at
   +1…+4, against 53.8 / 82.6 / 113.8 / 150.7 %), with an explicit asymmetric upper add-on above P85.

## 6. Assumptions and where the data were too thin

1. **Reported ≠ true.** Africa CDC puts the true epidemic at ~3× reported and the IHR Emergency
   Committee at 3–4×; WHO's own contact arithmetic (~30,000 listed against ~420,000 expected) implies
   large unobserved chains. This forecasts the *reported confirmed* series only, and says nothing
   about curve-shape change in true incidence, spillover, or under-ascertainment.
2. **The anchor is the processed CSV's own last row**, sourced from INSP SitRep N°135 via the metadata
   fallback. No PDF in this repo has `downloaded_report: true`, so every INSP value here is a parse or
   a narrative quotation, not a read of the source document. It is corroborated to the unit by the
   spread-summary quotation of the same sitrep and by AP copy of 28 September.
3. **Recurring parse defects, contained.** The 09-23/09-24/09-25 fallbacks emitted daily discharge
   counts (70, 56, 43) in the cumulative-recoveries field; the combined CSV drops them, so recoveries
   are used only from attested values (1,879 on 19 Sep, 1,935 on 21 Sep, 1,951 on 22 Sep, 2,070 on
   26 Sep from the sitrep quotation). The **2026-09-16 confirmed-deaths cell has regressed to blank**
   since last run; one rolling-window death point uses an interpolation (3,608) and is flagged; no
   weekly figure depends on it.
4. **No harmonisation dump is present in 20–26 September** — the provincial splits, the death splits
   and the laboratory positives all sum exactly to the cumulative increments. This week's fall is
   treated as signal. Retrospective reconciliation nonetheless remains a live risk and is carried
   explicitly in the P90/P95 add-on.
5. **Laboratory windows are a full seven days for both major provinces in both weeks compared**, which
   is what allows the Ituri verdict to be stated firmly this run (last run's comparison window was
   four days). The national sample total for 13–19 September is not fully quoted in the repo, so the
   national positivity comparison is made on Ituri + North Kivu only, which is 92 % of the flow.
   The 21 and 25 September alert lines and the 21 September Ituri burial line are absent, so those
   weekly sums are six-day sums or estimates and are used only qualitatively.
6. **CFR mechanism.** Deaths are modelled off same-window cases at 0.490–0.505, not off a lagged
   infection-fatality logic, because 62.9 % of confirmed deaths here are post-mortem community
   confirmations for which death and case confirmation coincide. The 37.1 % intra-CTE share carries a
   genuine lag, which pushes the reported ratio up in a declining epidemic; that is now in the median.
7. **Vaccine and therapeutics are in the intervals, not the median.** Ervebo reached Ituri on
   19 September and runs at 135 doses/day against a 300/day target in Bunia; North Kivu was still
   receiving cold-chain freezers on 24 September; in-repo evidence on Ervebo cross-protection against
   Bundibugyo is animal-challenge and binding-antibody evidence only; BDBV-specific candidates
   (Oxford ChAdOx1, Moderna mRNA) are Phase I. The Tshopo experimental-treatment cohort is 29 confirmed
   cases — far too small to move a national count. All contribute to P05–P15 at +3/+4 only.
8. **Mobility used qualitatively only.** The mirror is unchanged since 2026-07-27 for a ninth week
   (IDP matrices end 2025-12-22; the March Flowminder inflow/outflow files are byte-identical;
   short-trip origin rows repeat one cohort profile). No mobility number enters a DRC-only count
   forecast this run.
9. **Too thin for a defensible separate forecast:** province-level series as standalone forecasts
   (Sud Ubangi contributed one case in the week; Bas-Uélé three); the suspected series
   (`national_cumulative_suspected_deaths` stops 2026-07-11, `national_cumulative_suspected_cases`
   2026-08-04); any spatial metapopulation forecast, for the mobility reasons above; and 27 September
   itself, which is in the past but has no reported value anywhere in the repo and is therefore
   forecast rather than observed. The province decomposition in §4b/§4f informs the national median;
   it is not published as separate rows.
10. **Uganda, France and Germany are not forecast here.** Uganda is `ended` with its dashboard frozen
    at 2026-07-28 (20 confirmed cases, 2 deaths); France and Germany are single exported/medevac
    records with no in-country chain. Cross-border risk belongs to the spillover forecast.

## 7. Self-check

* **Ordering** `lo90 ≤ lo80 ≤ … ≤ lo10 ≤ median ≤ hi10 ≤ … ≤ hi90` holds on all 16 rows, verified
  column by column against the tables in §4h; all values are **non-negative integers**.
* **`new` covers the bridging interval at +1 (8 days, 27 Sep – 4 Oct) and 7 days at +2…+4**
  (5–11 Oct, 12–18 Oct, 19–25 Oct); `days_from_anchor` = 8 / 15 / 22 / 29 from 2026-09-26.
* **Cumulative ≥ anchor everywhere** (minimum 8,372 ≥ 8,067 cases and 4,044 ≥ 3,901 deaths) and
  **non-decreasing across horizons** at every quantile (e.g. lo90 cases 8,372 → 8,582 → 8,747 →
  8,877; hi90 deaths 4,217 → 4,489 → 4,775 → 5,074).
* **`+1` cumulative = anchor + `+1` new at every quantile.** Worked: 8067+305 = 8372; 8067+360 = 8427;
  8067+400 = 8467; 8067+445 = 8512; 8067+580 = 8647; 3901+143 = 4044; 3901+177 = 4078;
  3901+202 = 4103; 3901+232 = 4133; 3901+316 = 4217. And `cumulative = anchor + Σ new` holds at every
  quantile at every horizon: e.g. median cases 8067+400 = 8467, +310 = 8777, +275 = 9052, +245 = 9297;
  hi90 cases 8067+580 = 8647, +495 = 9142, +515 = 9657, +535 = 10192; lo90 deaths 3901+143 = 4044,
  +96 = 4140, +73 = 4213, +56 = 4269; median deaths 3901+202 = 4103, +155 = 4258, +136 = 4394,
  +120 = 4514; hi50 deaths 3901+232 = 4133, +190 = 4323, +177 = 4500, +164 = 4664.
* **Interval widths increase with horizon.** Cases cumulative 90 % width **275 → 560 → 910 → 1,315**;
  50 % width **85 → 185 → 305 → 435**. Cases *new* 90 %: 275 → 285 → 350 → 405; 50 %: 85 → 100 →
  120 → 130. Deaths cumulative 90 %: **173 → 349 → 562 → 805**; 50 %: 55 → 117 → 190 → 268.
  Deaths *new* 90 %: 173 → 176 → 213 → 243; 50 %: 55 → 62 → 73 → 78.
* **16 rows** (2 metrics × 2 types × 4 horizons), `country` = DRC on every row; header matches the
  required schema exactly:
  `forecast_date,anchor_date,days_from_anchor,country,metric,type,horizon,horizon_date,lo90,lo80,lo70,lo60,lo50,lo40,lo30,lo20,lo10,median,hi10,hi20,hi30,hi40,hi50,hi60,hi70,hi80,hi90`.
* **Benchmarks.** Implied Rt (US CDC average interval between cases 10–16 d, mid-point 13 d): P05
  ≈ 0.63, P25 ≈ 0.72, P50 0.82 → 0.79, P75 ≈ 0.88, P95 ≈ 1.00–1.04 — the centre just below the health
  minister's stated Rt of 0.9 (15 September, with the ministry reporting further decline on 27
  September), the bottom inside the 2007 Uganda BDBV post-intervention credible interval (0.17–1.15),
  the top below the IHR EC's earlier period-average 1.24 and far below R0 2.51. Implied cumulative
  crude CFR at +4: 48.09 / 48.32 / 48.55 / 48.93 / 49.78 % against the observed 48.36 %.
* Every figure above traces to one of the files listed in §1; the daily chain, the provincial splits,
  the death splits and the laboratory positives are each reconciled to the unit in §1a; WHO report 19
  reconciles exactly with INSP on 20 September; four third-party reports reproduce four daily rows of
  the series to the unit; and no current-outbreak figure is carried from memory or from outside this
  repository. All arithmetic in this file was done by hand; no code was run.
