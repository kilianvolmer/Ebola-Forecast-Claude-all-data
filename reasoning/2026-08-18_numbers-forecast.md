# Four-week numbers forecast — 2026 Bundibugyo (BDBV) outbreak, DR Congo (+ Uganda, closed)

**forecast_date:** 2026-08-18 (from run context; no clock available)
**Output:** `/home/user/Ebola-Forecast-Claude-all-data/forecasts/numbers/2026-08-18.csv`
**Prior companions:** `reasoning/2026-08-11_numbers-forecast.md`, `2026-08-04_…`, `2026-07-28_…`
— used as priors and scored in §2, not copied. **The central assumption is changed again this run:
last week's "plateau" is retracted in favour of re-acceleration**, because two further weeks of data
show growth in cases *and* deaths *and* laboratory positivity simultaneously.

**Basis:** reported **laboratory-confirmed** cases and **confirmed** deaths only. Suspected/probable
cases and probable deaths are excluded (WHO carries Uganda as 21 cases / 3 deaths including one
probable; I forecast the confirmed 20 / 2, consistent with Africa CDC and the Uganda MoH dashboard).
`national_cumulative_suspected_deaths` still stops at 2026-07-11 in the repo
(`DRC_numerical_data_daily_metadata.json`), so a suspected-series forecast remains undefensible.

---

## 1. Sources actually read this run

| File | What I took from it |
|---|---|
| `data/processed/DRC_numerical_data_daily.csv` | DRC daily cumulative confirmed cases/deaths/recoveries, 2026-05-14 → **2026-08-15** (4945 / 2325 / 1040). Rows 08-12/13/14 have the deaths and recovered columns **swapped/mislabelled**; the 08-08 row actually carries the 07-Aug reporting day; the 08-06 row is corrupt; 08-05 is blank |
| `data/processed/DRC_numerical_data_daily_metadata.json` | Provenance (INSP sitreps via INRB-UMIE/BDBV2026-Data GitHub CSVs). GitHub CSVs run to **2026-08-11** (4566 / 2128 / 918). `insp_fallback` for **2026-08-15** = SitRep **N°093** (`SitRep_MVEBDB_093_15_08_2026.pdf`, `downloaded_report: false`), values 4945 / 2325 / 1040. `insp_gap_fallbacks` for 08-12 (N°090), 08-13 (N°091), 08-14 (N°092), each with `grid_indicators_found` listing deaths and recovered — and each with the two values transposed (see §1a-ii) |
| `data/spread-summaries/spread_summary.json` | Day-by-day INSP/WHO/Africa CDC narrative to **15 August**; DRC record `status: "active"`, `last_confirmed_case_date 2026-08-15`; per-day provincial new-case splits for every day 8–15 Aug; **Bas-Uélé becomes the 6th affected province on 12 Aug** (Buta HZ); Tshopo HZ newly affected 13 Aug; 55 of 151 health zones. Uganda record `status: "ended"`, `last_confirmed_case_date 2026-06-21`, newest Uganda entry = Africa CDC brief **No. 83 (8 Aug)**. Newest WHO weekly in repo is still **SitRep 12 (data as of 2 Aug)** — no SitRep 13 |
| `data/npi-summaries/npi_summary.json` | National and Ituri **samples analysed and positives, daily, to 15 August**; **alerts** to 15 Aug; **bed capacity, occupancy, admissions, ambulance runs** to 15 Aug; decontamination-worker strike and point-of-entry provider strike (15 Aug) |
| `data/web_research/effectiveness_summary.json` | Contact follow-up 81.3 % (28 Jun) → 78.6 % (9 Jul) → 77.7 % (5 Aug); Radio Okapi 11 Aug puts 84.6 % under monitoring on data to 8 Aug; Outlook India 14 Aug reports >85 % nationally but **Haut-Uélé 58 %**, and quotes **WHO warning that transmission is occurring faster than case detection and isolation**; AP/ABC 15 Aug: **60–70 % of new cases arise outside monitored contacts**; **Kasenyi ETC suspended activities from 12 Aug and Nizi ETC from 13 Aug over months of unpaid bonuses** (AP/ABC 15 Aug: Nizi closed temporarily after >3 months without pay); Butembo-Beni diocese suspends funeral masses with body present from 13 Aug; mass antimalarial campaign in 4 Ituri HZs from 14 Aug |
| `data/web_research/other_findings_summary.json` | WHO true burden **2–4× reported** (STAT/AP 22 Jul); **US$30.5 m UN emergency funding announced 14 Aug** plus 20 further frontline staff (AP/ABC 15 Aug, NBC 17 Aug); EconomieMatin 3 Aug — only ~13,000 of ~130,000 estimated contacts under follow-up; WHO says the outbreak **began in February 2026**, not May |
| `data/web_research/acceptance_summary.json` | Near-daily assaults on responders and arson of health facilities in Butembo (REHDO, 12 Aug; four facilities burned); misinformation; bans on family body-preparation feeding distrust (15 Aug); localised counter-signal of improved cooperation at Nizi |
| `data/web_research/flexible_summary.json` | US CDC R0 **2.51** (IQI 2.27–2.82) and the 22 Aug 2026 scenario spreads; **WHO stochastic SEIRD central scenario ≈ 8,210 cases by September 2026** (low ~870, high >66,000), Uganda 12-week importation probability **94.2 %**; INRB phylodynamic doubling time 11.7 d (early); "detection ceiling" preprint (Rt 1.28 on 7 Jul; resolved-case CFR 67.3 %); **BDBV historical CFR band 25–51 %** (BMC Infect Dis; US CDC MMWR 25–50 %) |
| `data/context-summaries/context_summary.json` | Late detection, PHEIC 17 May, funeral/wake amplification, mining and cross-border mobility |
| `data/pharma-summaries/pharma_summary.json` | No deployable countermeasure; BDBV candidates at Phase I |
| `data/raw/bdbv2026_mobility_data/README_bdbv2026_mobility_data.md` | Inventory and caveats: manifest `checked_at` **2026-07-27** (unchanged this week); IDP matrices end **2025-12-22**; March Flowminder in/outflow files byte-identical (directionally unusable); short-trip origin rows repeat one cohort profile; only the April-2026 Flowminder matrix and the May-2026 short-trip cohorts overlap the outbreak |
| `data/raw/bdbv2026_mobility_data/data/cross-border-movements/processed/cross_border__poe_passengers__static.csv` | Mean weekly passengers into Uganda by DRC border health zone (used for §7 only) |
| `data/processed/uganda/numerical_data_uganda_cases.csv` | Uganda daily new/cumulative confirmed cases, 2026-05-15 → **2026-07-28**; 0 new on all 37 days from 22 June to 28 July |
| `data/processed/uganda/numerical_data_uganda_numerical_values.csv` | Uganda snapshots 2026-07-21 and 2026-07-28, **byte-identical**: 20 confirmed, 2 deaths, 18 recoveries, 0 admissions, 0 active contacts, 821/831 contacts through 21-day follow-up, 2,482 tested, 5,465 travellers screened |
| `data/processed/uganda/numerical_data_uganda_metadata.json` | `dashboard_as_of_date 2026-07-28`, **"Updated 21 days ago"** (was 10 last week) — the dashboard has not refreshed |
| `data/processed/outdated_INSP_reports.csv` (globbed) | confirms the processed DRC series is the newest INSP material in repo |

### 1a. Reconciling disagreeing in-repo sources

**(i) The CSV date labels are now correct from 2026-08-09 onward — and the anchor is clean.**
The spread summary quotes each INSP sitrep by *reporting day*: N°085 → 7 Aug (4,209 / 1,916),
N°086 → 8 Aug (4,294 / 1,960), N°087 → 9 Aug (4,381 / 2,011), N°088 → 10 Aug (4,449 / 2,061),
N°089 → 11 Aug (4,566 / 2,128), N°090 → 12 Aug (4,665 / 2,184), N°091 → 13 Aug (4,727 / 2,214),
N°092 → 14 Aug (4,843 / 2,272), N°093 → **15 Aug (4,945 / 2,325, CFR 47.0 %)**. Every one of these
matches the CSV row bearing the same date **except** the row labelled 2026-08-08, which carries
4209 / 1916 — i.e. the 7-Aug values, exactly as the 2026-08-11 run concluded — while the true 8-Aug
values (4,294 / 1,960) are absent from the CSV. So: **the label offset is confined to one row, and
the anchor 2026-08-15 = 4,945 / 2,325 is directly attested by INSP N°093 and by the CSV.**
Consistency check: 2325/4945 = **47.02 %**, exactly the 47.0 % INSP printed. I use the narrative's
4,294 / 1,960 for 8 August to close the daily chain.

**(ii) The transposed deaths/recovered columns on 08-12, 08-13, 08-14.** The CSV reads
`4665, 634, 2184`, `4727, 749, 2214`, `4843, 777, 2272`. Recoveries were 918 on 11 Aug and 1,040 on
15 Aug, so 2184/2214/2272 cannot be recoveries; and 2128 (11 Aug) → 2325 (15 Aug) brackets them
exactly as deaths. INSP N°090/091/092 in the spread summary print 2,184 / 2,214 / 2,272 as
**confirmed deaths**. The 634 / 749 / 777 series is consistent with `suspected_cases_in_isolation`
(595, 704, 716, 570 on 8–11 Aug), which the grid parser mislabelled. **I use deaths = 2184 / 2214 /
2272**, corroborated by the printed CFRs 46.8 %, 46.8 %, 46.9 % (2184/4665 = 46.82 %,
2214/4727 = 46.84 %, 2272/4843 = 46.91 % ✓).

**(iii) Chain check, 7 → 15 August.** 4209 +85 = 4294 +87 = 4381 +68 = 4449 +117 = 4566 +99 = 4665
+62 = 4727 +116 = 4843 +102 = **4945**. Sum of daily increments 736 = 4945 − 4209 ✓.
Deaths: 1916 +44 = 1960 +51 = 2011 +50 = 2061 +67 = 2128 +56 = 2184 +30 = 2214 +58 = 2272 +53 =
**2325**. Sum 409 = 2325 − 1916 ✓. Provincial splits for the same 8 days sum to Ituri 558, North Kivu
126, Haut-Uélé 49, Tshopo 3, Bas-Uélé 1 = **737**, one more than 736 — exactly the Makiso-Kisangani
case that N°092 omitted and N°093 recovered by a footnote. **The series is arithmetically closed; no
interpolation is used anywhere in the last eight days.**

**(iv) Notification vs cumulative-difference.** INSP printed 118 new on 11 Aug (cumulative +117),
100 on 12 Aug (+99), 58 on 2 Aug (+54, after a −4 North Kivu harmonisation) and 101 on 15 Aug (+102,
with the recovered omission). I use **cumulative differences** throughout; the discrepancies are ≤4.

**(v) Older artifacts carried forward.** w/e 26 July: WHO SitRep 11 gives 839 cases and 470 deaths
since 19 July, **of which 272 cases and 174 deaths from retrospective reconciliation** → adjusted
567 / 296. The 08-05 blank and 08-06 corrupt rows are replaced by INSP N°083 (4,053 / 1,850) and
N°084 (4,120 / 1,887) from the spread summary. **No harmonisation/backlog event is reported anywhere
in 8–15 August** — this week's rise is not a dump.

## 2. Scoring the prior (2026-08-11 run, +1 horizon = 2026-08-16)

The prior's +1 target date (16 Aug) is not observed; 15 Aug is. Adding one day at the observed
last-4-day rate (~95 cases, ~52 deaths) gives ≈ **5,040 cases / ≈2,377 deaths** for 16 August.

| Quantity (16 Aug) | Prior median | lo50–hi50 | lo90–hi90 | Implied observed | Verdict |
|---|---|---|---|---|---|
| DRC cases cumulative | 4,899 | 4,789–5,019 | 4,639–5,289 | ≈5,040 | **just above hi50**, inside 90 % |
| DRC deaths cumulative | 2,271 | 2,191–2,366 | 2,096–2,566 | ≈2,377 | **just above hi50**, inside 90 % |
| Uganda cases / deaths | 20 / 2 | 20 / 2 | 20–21 / 2–3 | 20 / 2 | median exact |

The prior median was ~3 % low at +1 — small in level terms, but **directionally wrong**: it assumed
g = 0.97/week and the data delivered g ≈ 1.09–1.19/week. Extrapolated to +4 that error compounds to
roughly −20 %. Together with the 2026-07-28 run (1.39× high, over-extrapolating a rise) and the
2026-08-04/08-11 runs (low, over-extrapolating a fall), the pattern is clear: **this series punishes
single-week extrapolation in both directions.** The correction this run is therefore to centre on the
*four-week* average growth (≈ +9 %/week, §4a) rather than on the latest single week (+19 %), and to
widen the bands.

## 3. Frame

* **Weekly reporting week-ending = Sunday. Re-verified.** WHO external situation reports 11 and 12
  carry data "as of" 26 July and 2 August. Arithmetic: 2024-01-01 was a Monday; 2024 is a leap year
  (366 d) → 2025-01-01 Wednesday; 2025 = 365 d → **2026-01-01 Thursday**. Day-of-year of 2026-08-23 =
  31+28+31+30+31+30+31+23 = 235; (235−1) mod 7 = 3; Thursday + 3 = **Sunday** ✓. Same remainder for
  08-30 (doy 242), 09-06 (249) and 09-13 (256). 2026-08-18 is doy 230; (230−1) mod 7 = 5 →
  **Tuesday**; 2026-08-15 is doy 227; remainder 2 → **Saturday**.
* **Horizons** (the next four Sunday week-endings on/after 2026-08-18): **+1 = 2026-08-23,
  +2 = 2026-08-30, +3 = 2026-09-06, +4 = 2026-09-13.** 2026-08-16 is a Sunday but falls *before*
  forecast_date and is not a horizon. Because the DRC anchor is a Saturday, the +1 increment spans
  **8 days**; +2…+4 are clean 7-day steps. `+0` = anchor_date, so cumulative = anchor + running sum of
  weekly-new by construction, at every percentile.
* **Affected countries with active/ongoing transmission: DRC only.**
  Uganda's Ministry of Health declared its outbreak over on **28 July 2026**; Africa CDC briefs No. 74
  to **No. 83 (8 Aug)** retain 20 / 2 "only as historical cumulative totals … not included in DRC
  operational indicators"; WHO SitRep 12 records the full 42 days elapsed since the last case of
  21 June. Uganda is therefore *closed*, not contained-but-not-closed. I still emit its 16 rows for
  continuity with the three prior runs and because border pressure is live — but explicitly as a
  **closed-episode / reintroduction** forecast (§7): median frozen at the historical cumulative, with
  a non-zero upper tail only.
  Excluded entirely: France, Germany and the unnamed European medevac destination (single
  exported/medevac cases, no in-country chain). South Kivu, Haut-Uélé, Tshopo and now Bas-Uélé are
  real DRC transmission settings but INSP counts the Haut-Uélé/Tshopo importations under Nia-Nia to
  avoid double counting, so they have no independent series and sit inside the national total.
* **Anchors**
  * **DRC — `anchor_date 2026-08-15`: 4,945 confirmed cases, 2,325 confirmed deaths** (INSP SitRep
    N°093; crude CFR **47.02 %** = the 47.0 % printed; 1,040 recoveries).
    `days_from_anchor` 8 / 15 / 22 / 29.
  * **Uganda — `anchor_date 2026-07-28`: 20 confirmed cases, 2 confirmed deaths** (MoH dashboard
    as-of 2026-07-28). The 21 July and 28 July snapshot rows are byte-identical and the metadata now
    says "Updated **21 days ago**" (10 last week), so the dashboard has not refreshed since ~28 July;
    Africa CDC brief No. 83 (8 Aug) independently confirms 20 / 2, and the hazard clock in §7 is
    measured from that last corroborated zero. `days_from_anchor` 26 / 33 / 40 / 47.

## 4. DRC — the arithmetic

### 4a. Weekly-new confirmed at Sunday week-endings (cumulative differences)

| Week ending | Cum. cases | New cases | Cum. deaths | New deaths | deaths/cases |
|---|---|---|---|---|---|
| 2026-07-05 | 1624 | 317 | 521 | 144 | 0.454 |
| 2026-07-12 | 1963 | 339 | 719 | 198 | 0.584 |
| 2026-07-19 | 2423 | 460 | 967 | 248 | 0.539 |
| 2026-07-26 | 3262 | 839 raw → **567 adj** | 1437 | 470 raw → **296 adj** | 0.522 |
| 2026-08-02 | 3802 | **540** | 1707 | **270** | 0.500 |
| 2026-08-09 | 4381 | **579** | 2011 | **304** | 0.525 |
| *(6 of 7 d)* 2026-08-15 | 4945 | **564 in 6 d** | 2325 | **314 in 6 d** | 0.557 |

Checks: 3802−3262 = 540 ✓; 4381−3802 = 579 ✓; 4945−4381 = 564 ✓; 1707−1437 = 270 ✓;
2011−1707 = 304 ✓; 2325−2011 = 314 ✓.

Daily rates at the week-endings: 65.7 (07-19) → 81.0 (07-26 adj) → 77.1 (08-02) → 82.7 (08-09) →
**94.0** (6 d to 08-15). Deaths: 35.4 → 42.3 → 38.6 → 43.4 → **52.3**/day.

Estimating the unobserved 16 August at ~85 (Sundays run slightly low: 62 on 26 Jul, 54 on 2 Aug,
87 on 9 Aug) gives w/e 16 Aug ≈ **649**. The five Sunday weeks then read **460 → 567 → 540 → 579 →
649**, and the four-week geometric growth is (649/460)^(1/4) = 1.4109^0.25 = **1.090/week**, i.e.
**≈ +9 %/week sustained over a month.** This is the single most important number in this run.

### 4b. Rolling 7-day windows — the acceleration, three ways

Daily new cases and deaths, 1–15 August (cumulative differences; 08-05/06 reconstructed from INSP
N°083/084, 08-08 from N°086, 08-12/13/14 deaths from N°090/091/092 per §1a-ii):

| Date | New cases | New deaths | | Date | New cases | New deaths |
|---|---|---|---|---|---|---|
| 1 Aug | 74 | 36 | | 9 Aug | 87 | 51 |
| 2 Aug | 54 | 50 | | 10 Aug | 68 | 50 |
| 3 Aug | 72 | 44 | | 11 Aug | 117 | 67 |
| 4 Aug | 99 | 50 | | 12 Aug | 99 | 56 |
| 5 Aug | 80 | 49 | | 13 Aug | 62 | 30 |
| 6 Aug | 67 | 37 | | 14 Aug | 116 | 58 |
| 7 Aug | 89 | 29 | | 15 Aug | 102 | 53 |
| 8 Aug | 85 | 44 | | | | |

Three consecutive, non-overlapping 7-day windows ending on the anchor:

| Window | New cases | cases/day | New deaths | deaths/day | death:case |
|---|---|---|---|---|---|
| 26 Jul – 1 Aug | 3748−3200 = **548** | 78.3 | 1657−1405 = **252** | 36.0 | 0.460 |
| 2 Aug – 8 Aug | 4294−3748 = **546** | 78.0 | 1960−1657 = **303** | 43.3 | 0.555 |
| 9 Aug – 15 Aug | 4945−4294 = **651** | 93.0 | 2325−1960 = **365** | 52.1 | 0.561 |

Case ratios 0.996 then **1.192**; two-week geometric (651/548)^½ = **1.090/week**.
Death ratios **1.202** then **1.205**; two-week geometric (365/252)^½ = **1.203/week**.

Four-day blocks (a finer, less lumpy read): 31 Jul–3 Aug = 69+74+54+72 = 269 (67.3/day);
4–7 Aug = 99+80+67+89 = 335 (83.8/day); 8–11 Aug = 85+87+68+117 = 357 (89.3/day);
12–15 Aug = 99+62+116+102 = 379 (94.8/day). Ratios 1.245, **1.066, 1.062** per 4 days — the last two
are consistent at ≈ **1.11/week**.

**Three independent framings (Sunday weeks 1.090, rolling 7-day 1.090, 4-day blocks 1.11) agree on
growth of roughly 9–11 %/week. The plateau of the 2026-08-11 run is dead.**

### 4c. Is the rise real, or a testing/reporting artifact? (laboratory + capacity check)

**National laboratory throughput (npi_summary, daily):** 7 Aug 326 samples / 89 positive (27.3 %);
8 Aug 400 / 85 (21.3 %); 9 Aug 405 / 87 (21.5 %); 10 Aug 376 / 78 (20.7 %); 11 Aug 516 / 118
(22.9 %). Volume is clearly up (~326 → ~516/day).

**Ituri alone** (84.8 % of cumulative cases; 75.7 % of the last 8 days' confirmations):

| Window | Samples | Positive results | Samples/day | Positivity |
|---|---|---|---|---|
| 30 Jul – 6 Aug (8 d) | **2,000** (241+238+290+210+275+247+297+202) | **513** | 250.0 | **25.7 %** |
| 12 – 15 Aug (4 d) | **1,157** (249+284+336+288) | **319** (80+57+93+89) | 289.3 | **27.6 %** |

Testing volume **+15.7 %** *and* positivity **up** 25.7 → 27.6 %. That combination cannot be produced
by ascertainment expansion alone — a widening denominator dilutes positivity. **True Ituri incidence
is rising**, which is the exact opposite of last week's read (when volume rose 37.7 % and positivity
fell 36.7 → 25.7 %). The "detection-ceiling" preprint's diagnostic therefore points the other way now.

**Second leg — the death:case ratio is rising, not flat:** 0.460 → 0.555 → 0.561 on the 7-day windows;
0.500 → 0.525 → 0.557 on the Sunday weeks. Under accelerating incidence a same-week ratio should
*fall* (the denominator grows first). Its rise points to worsening outcomes and to detection skewed
toward post-mortem swabbing (all 33 deaths of 15 Aug were community deaths; Ituri confirmations of
14–15 Aug were 31/85 and 30/89 already deceased at sampling).

**Third leg — capacity is expanding, and filling.** Ituri installed beds 845 (11 Aug) → 973 (12 Aug)
→ 985 (13 Aug) → **991 (14–15 Aug)**, with a new Mongbwalu ETC inaugurated 14 August. Occupancy
375/845 = 44.4 % (11 Aug) → 438/973 = 45 % (12 Aug) → 528/985 = **53.6 %** (13 Aug) → 545/991 =
**55.0 %** (14 Aug): occupancy rising *against a growing denominator*. Admissions 52 → 83 → 108 → 88
→ **116** (11–15 Aug). Alerts 1,542 → 1,531 → 1,679 → 1,699 → **1,730**/day, from ~1,290–1,335 in
early August. Site-level saturation persists (Bambu 186 %, Nizi 200 % on 13 Aug; Bambu, Fataki, Nizi,
Aru, Kilo, Logo, Kigonze on 15 Aug).

**Geographic diffusion has resumed and accelerated.** 53 health zones on 7 Aug → **54 on 12 Aug**
with **Bas-Uélé the sixth affected province** (Buta HZ) → **55 on 13 Aug** (Tshopo HZ). Ituri's share
of *cumulative* cases fell 88.9 % (late July) → 85.7 % (12 Aug) → **84.8 %** (14–15 Aug); its share of
the last eight days' confirmations is 75.7 %. Provincial rates over 8–15 Aug: **Ituri 558/8 = 69.8/day**
(vs 56.4/day in the 30 Jul–7 Aug composite, ×1.24 ≈ ×1.18/week), **North Kivu 126/8 = 15.8/day**
(vs 14.0, ≈ ×1.10/week), **Haut-Uélé 49/8 = 6.1/day** (vs 4.6, ≈ ×1.25/week), Tshopo + Bas-Uélé
0.5/day. Growth is **broad-based**, not one province.

**Reporting risks now cut both ways.** Downward: decontamination-worker strike in Ituri (15 Aug);
point-of-entry provider strike depriving **six Haut-Uélé points of control of reporting** (15 Aug);
**Tshopo non-reporting** on 15 Aug; alert data unavailable for Bas-Uélé and Tshopo on 14 Aug;
**Kasenyi ETC stopped 12 Aug and Nizi ETC closed 13 Aug** over months of unpaid bonuses; near-daily
assaults and four burned health facilities in Butembo. Upward: US$30.5 m UN emergency funding
(14 Aug) with 20 additional staff, the new Mongbwalu ETC, expanding lab decentralisation, and WHO's
own statement (14 Aug) that **transmission is running ahead of detection and isolation** — i.e. the
reported series still has ascertainment headroom against a true burden 2–4× larger.

### 4d. Central path for cases

Anchor daily rate **r₀ ≈ 94/day** (last 7 days 93.0, last 4 days 94.8). Central weekly growth
**1.07 at +1, then 1.06, 1.05, 1.04** — that is, growth continues but decelerates, sitting *below*
the last single week (1.19), *below* the two-week and four-week averages (1.09), and well above the
0.97 the prior run used. Reasons for damping below 1.09: part of the last week's step is the
national testing scale-up (326 → 516 samples/day); the funding injection, the new ETC and the extra
staff act with a 2–3 week lag; the Butembo-Beni funeral-mass suspension (13 Aug) removes one
documented amplifier; and the two previous runs both erred by trusting one week. Reasons not to damp
further: positivity is up, occupancy is up, alerts are up, deaths are up 20 %/week for two weeks
running, a sixth province opened, and WHO's mid-August verbal assessment is that detection is losing
the race. **No turning point is imposed; none is supported.**

| Horizon | days | mean daily rate | increment | implied weekly g |
|---|---|---|---|---|
| +1 (to 23 Aug) | 8 | 98.8 | **790** | 1.07 |
| +2 (to 30 Aug) | 7 | 105.0 | **735** | 1.063 |
| +3 (to 06 Sep) | 7 | 110.0 | **770** | 1.048 |
| +4 (to 13 Sep) | 7 | 114.3 | **800** | 1.039 |

(+1 arithmetic: Σ_{k=1..8} 94 × 1.07^(k/7) = 94 × 8.358 = 785.6 → **790**.)

Cumulative: 4945+790 = **5,735**; +735 = **6,470**; +770 = **7,240**; +800 = **8,040**.

**Benchmark checks.** (a) The WHO stochastic SEIRD *central* scenario is **≈8,210 cases by September
2026**; my median at 13 September is **8,040** — within 2 %. Its low scenario (~870 by late June) and
high scenario (>66,000 by September) bracket my P05 and P95 comfortably. (b) US CDC's branching model
put 94 % of simulations below 10,000 *true* cases by 22 August under 70 % isolation, and 65 % at
≥20,000 true cases under 20 % isolation; my 23 August reported median 5,735 maps, at WHO's 2–4×
under-ascertainment, to **11,500–22,900 true** — between the two CDC scenarios, which is where the
operational evidence puts isolation coverage (60–70 % of cases outside monitored contacts; ~13,000 of
~130,000 estimated contacts followed). (c) Implied growth rate r = ln(1.07)/7 = 0.0097/day; with a
BDBV generation time of ~14 days that is Rt ≈ e^0.136 = **1.15**, against the preprint's reconstructed
1.28 on 7 July and R0 2.51 — internally consistent with a still-growing but partially controlled
epidemic.

### 4e. Deaths and CFR

Same-week new deaths / new cases: **0.500** (w/e 2 Aug), **0.525** (w/e 9 Aug), **0.557** (6 d to
15 Aug); on the non-overlapping 7-day windows 0.460, 0.555, 0.561. Mean of the last three Sunday
weeks 0.527; of the last two 0.541; of the last two rolling windows 0.558.

Crude cumulative CFR: 44.05 % (26 Jul) → 44.90 % (2 Aug) → **45.90 %** (9 Aug, 2011/4381) →
**47.02 %** (15 Aug, 2325/4945), i.e. step-ups of +0.85, +1.00, **+1.12 pp/week** — matching every
printed value (46.8 % at 4,665/2,184; 46.9 % at 4,843/2,272; 47.0 % at 4,945/2,325).
Resolved-case CFR: 2325/(2325+1040) = **69.09 %** (15 Aug), 2128/(2128+918) = 69.86 % (11 Aug),
1916/(1916+828) = 69.83 % (7 Aug) — flat and high. Recoveries 828 → 918 → 1,040 (26.5/day).

Central same-week ratio **0.545, 0.540, 0.535, 0.530** — just below the noisy 6-day 0.557, above the
last full week's 0.525, easing very gently because (i) case growth outruns the death lag, (ii) Ituri
beds went 845 → 991 with a new Mongbwalu ETC and admissions at a record 116/day, (iii) US$30.5 m and
20 extra staff arrive inside the window. It stays far above the historical BDBV 25–51 % band because
these reported confirmations are **death-enriched by post-mortem swabbing** (all 33 deaths on 15 Aug
were community deaths; 30 of 89 Ituri confirmations on 15 Aug were deceased at sampling) — and it is
held below a faster rise by the counter-risk that the Kasenyi/Nizi closures push more deaths into
the community.

* +1: 0.545 × 790 = 430.6 → **430**; cumulative **2,755**
* +2: 0.540 × 735 = 396.9 → **395**; cumulative **3,150**
* +3: 0.535 × 770 = 412.0 → **410**; cumulative **3,560**
* +4: 0.530 × 800 = 424.0 → **425**; cumulative **3,985**

Implied crude cumulative CFR: **48.04 %, 48.69 %, 49.17 %, 49.56 %** — continuing the observed drift
(44.05 → 44.90 → 45.90 → 47.02) at a decelerating pace (+1.02, +0.65, +0.48, +0.39 pp) and bounded
far below the 69.09 % resolved-case figure. Implied deaths/day 53.8 at +1, against 52.1 observed over
9–15 Aug.

### 4f. Intervals (coherent percentile paths)

Each percentile is a **single internally consistent scenario path**, so
`cumulative = anchor + Σ new` holds exactly at every percentile, not only at the median.

| Path | +1 increment (8 d, cases/day) | weekly g (+2…+4) | death:case | Scenario |
|---|---|---|---|---|
| **P05** | 520 (65.0) | 0.88, 0.82, 0.82 | 0.50→0.41 | The August rise proves to be testing-driven catch-up and turns sharply; simultaneously the strike wave generalises (decontamination workers, PoE providers, Kasenyi/Nizi ETCs, Tshopo non-reporting, six Haut-Uélé control points already off-line) and suppresses confirmations |
| **P25** | 660 (82.5) | 0.99, 0.90, 0.90 | 0.52→0.49 | Growth stops at once; the funding injection, new beds and the Butembo funeral-mass suspension bite fast; NK/HU growth does not offset an easing Ituri |
| **P50** | 790 (98.8) | 1.06, 1.05, 1.04 | 0.545→0.53 | Decelerating growth (§4d) |
| **P75** | 900 (112.5) | 1.09, 1.09, 1.10 | 0.57→0.60 | The observed ~11 %/week persists with no deceleration; capacity strained, Nizi/Kasenyi stay shut, Haut-Uélé (58 % contact coverage) and Bas-Uélé open up |
| **P95** | 1,150 (143.8) | 1.04, 1.17, 1.18 | 0.62→0.65 | Re-acceleration along the Niania–Kisangani/Isiro and Bas-Uélé corridors **plus one harmonisation dump**. Sized on precedent: the 22 July dump was 272 cases (8.5 % of the then-cumulative); ~250 of the +1 increment is such a dump, which is why the +2 growth factor dips before resuming |

**Case increments and cumulatives**
P05 520 / 400 / 330 / 270 → 5,465 / 5,865 / 6,195 / 6,465
P25 660 / 570 / 510 / 460 → 5,605 / 6,175 / 6,685 / 7,145
P50 790 / 735 / 770 / 800 → 5,735 / 6,470 / 7,240 / 8,040
P75 900 / 860 / 940 / 1,030 → 5,845 / 6,705 / 7,645 / 8,675
P95 1,150 / 1,200 / 1,400 / 1,650 → 6,095 / 7,295 / 8,695 / 10,345

**Death increments and cumulatives**
P05 260 / 190 / 145 / 110 → 2,585 / 2,775 / 2,920 / 3,030
P25 345 / 290 / 255 / 225 → 2,670 / 2,960 / 3,215 / 3,440
P50 430 / 395 / 410 / 425 → 2,755 / 3,150 / 3,560 / 3,985
P75 515 / 500 / 555 / 620 → 2,840 / 3,340 / 3,895 / 4,515
P95 715 / 755 / 895 / 1,075 → 3,040 / 3,795 / 4,690 / 5,765

**Asymmetry is deliberate and wider than last run.** At +4, cases: median 8,040, lo90 6,465 (−1,575),
hi90 10,345 (+2,305). The bands are ~20 % wider than the 2026-08-11 run at every horizon because
(i) the last two runs both mis-called the direction, (ii) two large, opposite-signed operational
shocks are live simultaneously (a US$30.5 m scale-up versus a spreading pay strike that has already
closed two ETCs and silenced two provinces' reporting), and (iii) every documented revision in this
series has pushed *up*, never down (+85 on 28 May, DHIS2 cleaning 17 Jun, +77 on 5 Jul, +272 on
22 Jul, +11 NK deaths on 27 Jul, +1 on 15 Aug). Reporting *suppression* is real but bounded — a
cumulative series cannot fall.

**Implied cumulative crude CFR at +4 by path:** 3030/6465 = 46.87 %; 3440/7145 = 48.14 %;
3985/8040 = **49.56 %**; 4515/8675 = 52.05 %; 5765/10345 = 55.73 %. All lie between the observed
crude 47.02 % (−0.2 pp at worst) and the 69.09 % resolved-case figure. **Increment** CFRs over the
four weeks run 46.4 % (P05), 50.7 % (P25), **53.6 %** (P50), 58.7 % (P75), 63.7 % (P95): P05 and P25
sit inside the historical BDBV 25–51 % band; P50 and above exceed it, defensible only because the
*observed* same-week ratio has already run 0.555 and 0.561 in the last two 7-day windows of this
post-mortem-enriched reported series, and the resolved-case CFR is ~69 %. The P50 increment CFR is in
fact **below** the last fortnight's observed 668/1197 = 55.8 %.

## 5. What changed from the prior run, and why

1. **The plateau is retracted; the median is now a growth path.** 7-day windows 548 → 546 → **651**;
   Sunday weeks 540 → 579 → ~649; 4-day blocks 83.8 → 89.3 → 94.8/day. Four-week geometric growth
   **1.090/week**. The central g goes from 0.97 to 1.07 → 1.04.
2. **The epicentre is not easing.** Last week's key evidence was Ituri positivity falling on rising
   volume. It has reversed: samples 250 → 289/day *and* positivity 25.7 → 27.6 %. Occupancy is
   rising (44.4 % → 55.0 %) against a bed count that grew from 845 to 991, and admissions hit a
   record 116 on 15 August.
3. **Deaths are the strongest signal.** 252 → 303 → 365 per 7 days: **+20 %/week twice in a row**,
   with the same-week death:case ratio rising 0.500 → 0.525 → 0.557 and crude CFR stepping
   +0.85, +1.00, +1.12 pp/week. The CFR path is raised from 0.515→0.50 to 0.545→0.53.
4. **Geographic expansion resumed at province level** — Bas-Uélé is the sixth affected province
   (12 Aug), Tshopo HZ the 55th health zone (13 Aug), and Ituri's share of cumulative cases has
   fallen to 84.8 % while its share of new confirmations is 75.7 %.
5. **The operational picture split in two.** A US$30.5 m UN injection and 20 extra staff (14 Aug) and
   a new Mongbwalu ETC on one side; ETC closures at Kasenyi (12 Aug) and Nizi (13 Aug) over unpaid
   bonuses, a decontamination strike, a PoE-provider strike silencing six Haut-Uélé control points,
   Tshopo non-reporting and near-daily arson in Butembo on the other. Both are in the intervals, which
   are ~20 % wider than last week's.

## 6. Assumptions and where the data were too thin

1. **Reported ≠ true.** WHO puts true burden at 2–4× reported and now dates the outbreak's start to
   February 2026. This forecasts the *reported confirmed* series only. It says nothing about
   curve-shape change in true incidence, spillover, or under-ascertainment.
2. **The anchor is directly attested** (INSP N°093, 15 Aug, 4,945 / 2,325, CFR 47.0 % ✓), so — unlike
   the last three runs — there is no anchor-date judgement call. The residual data risks are the
   transposed 08-12/13/14 death column (resolved against the printed CFRs, §1a-ii) and the missing
   08-08 row (filled from INSP N°086 / Africa CDC No. 83).
3. **No harmonisation event is reported in 8–15 August**, so this week's rise is treated as signal.
   If a reconciliation dump has been silently folded into the 11 and 14 August spikes (117 and 116),
   the median is biased high and the outcome sits toward P25.
4. **The Sunday 16 August value is estimated (~85), not observed.** It affects only the four-week
   growth statistic in §4a, not any forecast row; using the plain 6-day rate instead gives
   +13.7 %/week rather than +12 %, i.e. a slightly *stronger* growth read.
5. **CFR mechanism.** Deaths are modelled off same-window cases at 0.53–0.545, not off a lagged
   infection-fatality logic, because BDBV confirmations here are largely post-mortem. If the funding
   injection restores ETC throughput quickly the ratio falls faster than assumed and deaths land near
   lo50; if the Kasenyi/Nizi closures spread, deaths land near hi50.
6. **No pharmaceutical effect.** BDBV vaccine candidates are Phase I (first Oxford ChAdOx1 volunteer
   dosed 24 July in Ituri); a WHO-proposed Ervebo phase-3 ring/individually-randomised trial was only
   being submitted to DRC regulators in mid-August, with results "months" away. Nothing pharmaceutical
   can bend the reported curve by 13 September.
7. **Mobility used qualitatively only.** The mirror is unchanged since 2026-07-27: IDP matrices end
   2025-12-22; the March Flowminder inflow/outflow files are byte-identical (directionally unusable);
   short-trip origin rows repeat one cohort-level profile. Only the static Uganda point-of-entry
   vector is used numerically, in §7.
8. **Too thin for a defensible separate forecast:** province-level series (Haut-Uélé, Tshopo and
   Bas-Uélé cases are attached to Nia-Nia/Ituri, so they are not independent); the suspected series
   (`national_cumulative_suspected_deaths` stops 2026-07-11); and any spatial metapopulation forecast,
   for the mobility reasons above.
9. **France/Germany/the unnamed medevac destination are not forecast:** single exported or medevac
   cases in recovered or isolated responders, no in-country chain.

## 7. Uganda — closed episode, reintroduction tail only

Evidence: 20 confirmed cases and 2 confirmed deaths since 15 May; **last confirmed case 21 June**;
0 new cases on every one of the 37 days from 22 June to 28 July in the daily series; the 28 July
snapshot identical to 21 July (0 admissions, 0 active contacts, 821/831 contacts through 21-day
follow-up, 18 recoveries, 2,482 tested → 20/2,482 = **0.81 % positivity**). **Uganda MoH declared the
outbreak over on 28 July 2026**; WHO SitRep 12 (data 2 Aug) records the full 42 days elapsed; Africa
CDC briefs No. 74–**83** (to 8 August) retain 20 / 2 as historical totals only. The dashboard metadata
now reads "Updated **21 days ago**", so **no new Uganda information arrived this week** — the last
corroborated zero is Africa CDC No. 83 for 8 August, and the hazard clock runs from there.

* **Median 0 new cases and 0 new deaths at every horizon; cumulative frozen at 20 / 2.** These rows
  forecast a *reported reintroduction*, not continuing transmission.
* **Reintroduction pressure is documented, not hypothetical.** Weekly passengers into Uganda through
  points of entry in DRC health zones with confirmed cases: Mahagi/Goli 4,150, Aru/Vurra 3,964,
  Ariwara/Odramacaku 3,137, Boga/Ntoroko 1,846 = **13,097**; adding the two North Kivu-side crossings
  (Kamango/Busunga 9,158, Mutwanga/Mpondwe 7,326) gives **29,581 weekly crossings out of affected
  provinces**. WHO SitRep 11/12 flag the Ariwara–Aru–Mahagi corridor towards West Nile plus the
  Bunia–Nizi–Mahagi, Bunia–Tchomia (Lake Albert) and Beni–Kasindi routes; Uganda's own last case was a
  DRC–Uganda truck driver.
* **Hazard arithmetic.** WHO's stochastic SEIRD gives Uganda a 94.2 % importation probability over
  12 weeks → λ = ln(1/0.058)/12 = 2.8473/12 = 0.2373/week → 1 − e^(−4×0.2373) = **61 %** over four
  weeks. I discount that heavily against Uganda's actual record — **0 confirmed cases in the 55 days
  from 21 June to 15 August while DRC cases grew from ~1,050 to 4,945** — plus 0.81 % test positivity,
  all 831 contacts closed, mobile labs at Bwera and Arua, a formal end declaration, 97.4 % traveller
  screening at the Ituri/NK points of entry (221,313 travellers checked on 14 Aug alone), and the fact
  that the newest DRC expansion (Bas-Uélé, Tshopo, Haut-Uélé) runs *west*, away from the border. I hold
  the working hazard at **~10 %/week** of a *reported* confirmed case — unchanged from last week
  despite DRC's larger epidemic, because these two forces roughly offset. Consistency check: at
  10 %/week, P(0 in 55 days) = 0.90^(55/7) = **0.44**, so Uganda's observed zero run is unsurprising.
  Measured from 8 August: P(0) = 0.90^(d/7) with d = 15, 22, 30, 37 gives
  **79.8 %, 71.8 %, 63.7 %, 57.3 %** → P(≥1) = 20.2 %, 28.2 %, 36.3 %, 42.7 %.
* Therefore lo90 = lo50 = median = 0 at every horizon. **hi50 (75th percentile)** is 0 at +1
  (P(0) = 0.798 > 0.75). At +2, P(0) = 0.718 < 0.75; with P(exactly 1 | ≥1) ≈ 0.4 from Uganda's own
  record, P(X ≤ 1) = 0.718 + 0.282×0.4 = 0.831 ≥ 0.75 → **hi50 = 1 case from +2**. At +3,
  P(X ≤ 1) = 0.637 + 0.363×0.4 = 0.782 ≥ 0.75 → still 1. At +4, P(X ≤ 1) = 0.573 + 0.427×0.4 = 0.744,
  marginally below 0.75, and P(X ≤ 2) = 0.851 → **hi50 = 2 at +4**. The P75 path is therefore
  cumulative 20, 21, 21, 22 → new 0, 1, 0, 1. The +4 step is borderline and is documented as a
  judgement.
* **hi50 deaths stays 0 / cumulative 2** throughout: P(≥1 death by +4) ≈ 0.427 × ~0.5 ≈ 21 % < 25 %.
  Two cases with no death is entirely consistent with Uganda's observed 2/20 = 10 % CFR.
* **P95 path.** With a cluster-size distribution of P(1|≥1) ≈ 0.4, P(2|≥1) ≈ 0.25, P(3|≥1) ≈ 0.15,
  the 95th percentile at +1 is 3 cases (P(X ≤ 3) = 0.798 + 0.202×0.8 = 0.960 ≥ 0.95). The path is
  therefore an importation in late August with onward transmission at the pace of Uganda's own
  May–June chain (20 cases in 5 weeks ≈ 4/week; largest single day 6 on 2 June): new cases
  **3, 3, 4, 4** → cumulative **23, 26, 30, 34**; new deaths **1, 1, 1, 1** → cumulative **3, 4, 5, 6**.
  Implied CFR on the 4-week increment 4/14 = **28.6 %**, inside the historical BDBV 25–51 % band. The
  deaths tail is checked independently: P(0 deaths by +4) ≈ 0.74, P(X ≤ 2) ≈ 0.935, P(X ≤ 3) ≈ 0.955,
  so a +4 cumulative of 5–6 is the right order for a 95th percentile.

## 8. Self-check

* Ordering `lo90 ≤ lo50 ≤ median ≤ hi50 ≤ hi90` holds on all 32 rows; all values are non-negative
  integers.
* **Intervals widen with horizon.** DRC cases cumulative 90 % width: 630 → 1,430 → 2,500 → 3,880;
  50 % width 240 → 530 → 960 → 1,530. DRC cases *new* 90 %: 630 → 800 → 1,070 → 1,380; 50 %: 240 →
  290 → 430 → 570. DRC deaths cumulative 90 %: 455 → 1,020 → 1,770 → 2,735; 50 %: 170 → 380 → 680 →
  1,075. DRC deaths *new* 90 %: 455 → 565 → 750 → 965; 50 %: 170 → 210 → 300 → 395. Uganda cumulative
  90 % width: cases 3 → 6 → 10 → 14; deaths 1 → 2 → 3 → 4; 50 % width on cumulative cases 0 → 1 → 1 → 2
  (non-decreasing). *Exception noted:* Uganda **new**-case 50 % widths run 0, 1, 0, 1 because the
  hi50 path is a coherent integer path that adds one case at +2 and one at +4; the band that matters
  (cumulative) is monotone.
* **Cumulative ≥ anchor everywhere** (DRC minimum 5,465 ≥ 4,945 cases and 2,585 ≥ 2,325 deaths;
  Uganda 20 / 2), and **cumulative = anchor + Σ new at every percentile**. Worked examples: DRC median
  cases 4945+790 = 5735, +735 = 6470, +770 = 7240, +800 = 8040; DRC hi90 deaths 2325+715 = 3040,
  +755 = 3795, +895 = 4690, +1075 = 5765; DRC lo90 cases 4945+520 = 5465, +400 = 5865, +330 = 6195,
  +270 = 6465; Uganda hi90 cases 20+3 = 23, +3 = 26, +4 = 30, +4 = 34; Uganda hi50 cases 20+0 = 20,
  +1 = 21, +0 = 21, +1 = 22.
* **Implied cumulative CFR at +4 by path:** 46.87 / 48.14 / 49.56 / 52.05 / 55.73 % — all inside the
  band set by the observed crude 47.02 % and the resolved-case 69.09 %. Increment CFRs 46.4–63.7 %,
  with P05/P25 inside the historical BDBV 25–51 % band and P50 upward above it for the
  post-mortem-enrichment reason in §4f — and the P50 increment CFR (53.6 %) is below the last
  fortnight's *observed* 55.8 %.
* 16 rows per country (2 metrics × 2 types × 4 horizons), **32 rows** total; header matches the spec
  exactly.
* Every figure above traces to one of the files listed in §1; the one discarded corrupt row, the two
  transposed columns and the one missing row are itemised in §1a with their primary-source citations.
