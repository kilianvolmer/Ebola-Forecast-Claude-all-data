# Four-week reported-numbers forecast — 2026 Bundibugyo (BDBV) outbreak, DR Congo

**forecast_date:** 2026-11-03 (pipeline runtime contract)
**Information cutoff:** 2026-11-03T00:00:00Z — only material committed in this repository at that time
**Output:** `/home/user/Ebola-Forecast-Claude-all-data/forecasts/numbers/2026-11-03.csv` (16 rows, DRC only)
**Prior (not copied; scored in §2):** `reasoning/2026-10-27_numbers-forecast.md` +
`forecasts/numbers/2026-10-27.csv`. No `prior_forecasts/` mount this run.

**Headline — the reported case curve is still a plateau at ~500/week, the death ratio reverted toward
its pooled value, and a ~314-death retrospective Ituri reconciliation was published once and then
withdrawn.** Reported confirmed cases ran **71.9/day** over 25–31 October against **72.6/day** over
19–25 October and **69.4/day** over 12–18 October — the third flat-to-slightly-rising week. Confirmed
deaths ran **37.4/day** against **40.7/day**, pulling the same-window death:case ratio back from
**0.561** to **0.521**, close to the 21-/28-day pooled **0.515/0.514**. Underneath the flat case line
the laboratory denominator *reversed direction*: samples fell **506.0 → 444.9/day** while positivity
rose **14.62 % → 16.06 %**, so on a constant denominator reported incidence rose ~5 %/week — the
mirror image of last week's signal. I therefore keep a **near-flat median (+1 weekly factor 1.012,
four-week geometric ≈ 0.992/week)**, **lower the death-ratio path slightly from 0.530 → 0.515 to
0.525 → 0.513**, and **narrow σ at every horizon** (0.170/0.225/0.275/0.320 against last run's
0.180/0.245/0.300/0.350) because the measured weekly log-SD fell (0.167 → **0.133**), ensemble
dispersion fell (0.0481 → **0.0417**) and the last run's +1 landed at ≈ P58 (cases) / ≈ P53 (deaths).
Against that, I add a **new, explicit one-sided upper-tail add-on to deaths of up to +300** for the
documented pending Ituri death reconciliation (§4i).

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
| `data/processed/DRC_numerical_data_daily.csv` | DRC daily cumulative confirmed cases / deaths / recoveries / in-isolation, now to **2026-10-31**. New rows since last run: 10-25 **10060/4887/2684**, 10-26 **10141/4928/2708**, 10-27 **10193/4960/2749**, 10-28 **10274/4992/2766**, 10-29 **10351/5026/2788**, 10-30 **10414/(blank)/2803**, 10-31 **10467/5103/2824**. The **10-07 and 10-08 case/death cells remain blank**; the **10-30 death cell is blank** (§1a(ii)); no negative daily steps anywhere |
| `data/processed/DRC_numerical_data_daily_metadata.json` | Provenance (INSP sitreps via the INRB-UMIE/BDBV2026-Data GitHub CSVs). GitHub CSV `latest_date` **2026-10-29**, `latest_value` **10351 / 5026 / 2788 / 1101 in isolation**. `insp_fallback` **2026-10-31** = SitRep **N°170**, values **10467 / 5103 / 2824 / 980**, `downloaded_report: false`. `insp_gap_fallbacks` also supply **10-30** (N°169) with `national_cumulative_confirmed_deaths: "5372"` — the value the combiner dropped (§1a(ii)). Suspected series still frozen at 2026-08-04 / 2026-07-11. A new `github_parser_conflict` is logged for **10-27** (in-isolation 936 vs 36; GitHub retained) |
| `data/spread-summaries/spread_summary.json` | Day-by-day INSP narrative to **2026-10-31** (`last_confirmed_case_date 2026-10-31`, status `active`). SitReps **N°164–N°170** quoted with daily national new cases, provincial splits and community / intra-CTE death splits (§1a(i), §1a(iii)). **67 of 178 health zones affected (37.6 %)**, unchanged on six of the seven days. Records the **data-harmonisation exercise of 29 October 2026** between the national Data Management pillar and Ituri's provincial IMT, affecting 97 % of Ituri's health zones and raising Ituri's cumulative confirmed deaths **3,436 → 3,750** (3,769 in the provincial table) |
| `data/npi-summaries/npi_summary.json` | **National and provincial samples analysed with positives, every day 25–31 October** — the discriminating series (§4c): 25 Oct **479/96 (20.1 %)**, 26 Oct **383/81 (21.4 %)**, 27 Oct **474/52 (11.0 %)**, 28 Oct **488/78 (16.0 %)**, 29 Oct **430/77 (17.9 %)**, 30 Oct **439 at 14.4 %**, 31 Oct **421/53 (12.6 %)**, each with the Ituri / North Kivu split. Also: national alert volumes 1,839–4,203/day; Ituri safe burials 44–66 performed of 68–93 alerts (54–72 %); traveller screening 272,771–318,649/day at 97–98 % screened |
| `data/context-summaries/context_summary.json` | National contact follow-up day by day 25–31 Oct: **81.6 %** (16,205/19,853, five provinces — Africa CDC notes **Ituri transmitted no contact data at all** that day), **84.5 %** (29,528/34,935), **85.4 %**, **87.2 %** (31,489/36,095), **84.5 %** (31,573/37,367), **85.8 %** (32,306/37,674), **86.6 %** (31,621/36,517). Bed occupancy: Ituri 409 → 412 → 359 → 386 → 422 → 401 patients (34–40 %); **North Kivu CTE/CT 87–90 %, with 145–188 patients managed *outside* the Ebola treatment and transit centres**. Also: two frontline providers infected in North Kivu 30 Oct; **a rumour that the response had ended circulating in Bunia on 30 Oct**, requiring a radio denial; Mandima/Mongbwalu point-of-control staff untrained; no ambulance for Mandima's points of control; **Beni laboratory signalling RNA-extraction kit needs on 31 Oct**; 13 of 52 Bas-Uélé discharges without biological confirmation because samples were non-compliant; September provider pay still unpaid in Ituri on 28 Oct; no IPC kit for any decontaminated North Kivu household 29–30 Oct |
| `data/pharma-summaries/pharma_summary.json` | Vaccination still frontline-targeted and small: **Beni (North Kivu) 800 of 7,105 (11.3 %) on 30 Oct → 1,000 (14.1 %) on 31 Oct**, 2,000 further Ervebo doses received, 1 non-serious AEFI; **Bas-Uélé 1,785 of 13,202 (13.5 %)**, vaccination started at Dakwa 27 Oct; **Ituri 1,613 cumulative** (Africa CDC, data of 24 Oct), 31 AEFI of which 5 serious; Haut-Uélé at a standstill on 22 Oct. Case-management context: Ituri 59/94/63/88/117 admissions vs 72/88/99/60/67 exits on 25–29 Oct; **474 of 700 cured patients (67.7 %) followed up**; Buta CTE 50 % built |
| `data/web_research/{other_findings,effectiveness,acceptance,flexible}_summary.json` | Refreshed this run (`date_accessed` 2026-11-03; newest `date_published` **2026-11-02**). Used: (a) **three exact third-party reproductions of the series** (§1a(v)); (b) the **reporting-discrepancy record for 28 Oct – 2 Nov**, which documents the ~350-death spread across outlets for near-identical dates and states that **Bastille Post alone explains the 5,372 figure as a retrospective adjustment between the local data-processing team and the Ituri outbreak-management team, explicitly "not a single-day surge"**; (c) the Bafwasende killing of a nurse (24–26 Oct) corroborated to 2 November by AP/NBC/Manila Times/Business Today, with responders sheltering under police guard; (d) North Kivu's 13 anti-Ebola measures of 19 October (bans on concerts, gatherings, sports, political demonstrations, nightlife; four passengers per vehicle); (e) standing context retained: historical BDBV CFR range **25–51 %**; 2007 Uganda BDBV Rt **1.55 (1.02–2.36)** pre-control, **0.50 (0.17–1.15)** post; US CDC **R0 2.51** and **average interval between cases 10–16 days**; Africa CDC ~3× under-ascertainment (IHR EC 3–4×); WHO's position that ERVEBO is licensed for Zaire ebolavirus only and that protection against Bundibugyo in humans is unknown |
| `data/processed/README_bdbv2026_mobility_data.md` + `data/raw/bdbv2026_mobility_data/manifest.json` | Manifest `checked_at` **2026-07-27T00:18:32Z**; snapshot unchanged for a fourteenth week. Used qualitatively only; **no mobility number enters a DRC-only count forecast** |

### 1a. Reconciling the sources

**(i) The daily case chain closes for six of the seven new days.** SitReps N°164–N°170 give national
new confirmed cases of **96, 81, 52, 78, 77, 63, 53**; the CSV's daily differences are
**96, 81, 52, 81, 77, 63, 53**. Six of seven match exactly; the one disagreement is **28 October**
(sitrep 78, provincial split Ituri 40 + Nord-Kivu 30 + Haut-Uélé 6 + Tshopo 2 = 78, laboratory
positives 78; CSV 81). CSV sum: 96+81 = 177; +52 = 229; +81 = 310; +77 = 387; +63 = 450; +53 =
**503** = 10467 − 9964 ✓. **I use the CSV (503)** throughout, as the spec requires; the 3-case gap is
0.6 % of the week and is recorded rather than forced away.

**(ii) The 30 October death blank is a withdrawn retrospective reconciliation, not missing data.**
`insp_gap_fallbacks` carries SitRep N°169 (30 Oct) with `national_cumulative_confirmed_deaths` =
**5,372**, which would be +346 on 10-29's 5,026 and then −269 on 10-31's 5,103 — non-monotone, so the
combiner blanked the cell. `spread_summary.json` explains it: a **data-harmonisation exercise on
29 October** raised Ituri's cumulative confirmed deaths from **3,436 to 3,750 (+314)**, and the
provincial/zone tables in N°169 carry the harmonised values (e.g. Bunia 1,873 cases / 938 deaths,
CFR 50.1 %) while N°170 reverts to the un-harmonised ones (Bunia 2,007 / 699, CFR 34.8 %). The
national **case** series was not disturbed (10-29 → 10-30 → 10-31 steps of 63 and 53 match the
sitreps exactly). Implied un-harmonised 10-30 cumulative deaths = 5,026 + 32 = **5,058**, consistent
with 10-31's 5,103 (+45). This is carried into the forecast as a **one-sided upper-tail add-on for
deaths** (§4i), not as a median shift.

**(iii) The death chain closes exactly.** Community deaths confirmed by post-mortem swab, 25–31 Oct:
**40, 28, 20, 18, 20, 23, 26 = 175**; intra-CTE confirmed deaths **6, 13, 12, 14, 14, 9, 19 = 87**;
175 + 87 = **262** = 5103 − 4841 ✓. Daily totals 46, 41, 32, 32, 34, 32, 45 = 262 ✓.
Community share **175/262 = 66.8 %**, up from 60.3 % (19–24 Oct), 61.1 % (12–18 Oct) and 64.4 %
(4–10 Oct).

**(iv) Provincial splits, 25–31 October (7 d).** Cases: Ituri 32+36+31+40+28+34+32 = **233**;
Nord-Kivu 58+36+16+30+45+25+18 = **228**; Haut-Uélé 0+6+2+6+3+4+3 = **24**;
Tshopo 6+3+3+2+1+0+0 = **15**. Sum **500** (CSV 503; the 28 October residual of §1a(i)).
Deaths: Ituri 15+18+19+11+18+19+28 = **128**; Nord-Kivu 31+21+11+16+15+10+16 = **120**;
Haut-Uélé community 0+2+1+4+1+3+1 = **12**; 128+120+12 = 260 of the national 262, the residual 2
being Haut-Uélé/Tshopo in-care deaths not separately itemised. **Ituri's own same-window death:case
ratio was 128/233 = 0.549** (from 0.630) and **North Kivu's 120/228 = 0.526** (from 0.515).

**(v) Three exact third-party reproductions this run** (two last run), each matching the CSV to the
unit: AP copy in NBC News (31 Oct) and The Manila Times (1 Nov) give **5,026 deaths among 10,351
infections with 2,788 recoveries** = CSV **10-29** on all three fields ✓; Türkiye Today (2 Nov),
citing the US CDC as of 28 October, gives DRC **10,274 / 4,992** = CSV **10-28** ✓; Radio Okapi
(28 Oct), citing ministry data released 25 October, gives **10,060 / 4,887** = CSV **10-25** ✓.

**(vi) Contested material, and how it is treated.** Bastille Post's **5,372 deaths / 51.6 % CFR** and
Business Today's "over 5,000 deaths, more than 10,300 infections, 48.6 % CFR" are **not** used as
level inputs; the first is the withdrawn harmonised figure (§1a(ii)) and the second is a rounded
formulation. The repo's own record flags this episode as **"FLAGGED, NOT RESOLVED"**, and I carry it
forward in that status. The attack-count discrepancy (11 to 260 incidents, by scope) informs **width**
only.

## 2. Scoring the prior runs

### 2a. The 2026-10-27 run (its +1, 2026-11-01, is **not yet fully observable**)

It anchored at 2026-10-24 (**9,964 / 4,841**); its +1 was Sunday **1 November**, an **8-day** window
(25 Oct – 1 Nov). The repository now carries data to **31 October**, so **seven of the eight days are
observed**. Observed 25–31 Oct = **503 cases** and **262 deaths**.

| Quantity (1 Nov, 8 d) | Prior median | lo50–hi50 | lo90–hi90 | Observed 7 of 8 d | Partial verdict |
|---|---|---|---|---|---|
| DRC cases new | 553 | 490–624 | 411–744 | **503** (7 d) | needs 50 on 1 Nov to hit the median; the week's own mean is 71.9/day ⇒ realisation ≈ **570–575** |
| DRC deaths new | 293 | 250–343 | 199–431 | **262** (7 d) | needs 31 on 1 Nov; the week's own mean is 37.4/day ⇒ realisation ≈ **299** |

Worked percentile arithmetic. **Cases:** 573/553 = 1.036166, ln = 0.035528, divided by the prior's
+1 exponent 0.180 gives **z = +0.197** → Φ ≈ **0.58**. **Deaths:** 299/293.09 = 1.020164,
ln = 0.019963, divided by the prior's combined +1 death exponent 0.235 gives **z = +0.085** →
Φ ≈ **0.53**. **Both calls land within half a standard deviation of the median — the best-centred
pair of the series.**

### 2b. The 2026-10-20 run's +1 (2026-11-01, 7-day window 19–25 Oct) is now **fully observable**

Observed = **508 cases** (10060 − 9552) and **285 deaths** (4887 − 4602) against medians of **491**
and **231**. Cases: 508/491 = 1.034623, ln = 0.034040, /0.175 = z = +0.194 → **P58** ✓.
Deaths: 285/231 = 1.233766, ln = 0.210040, /0.215 = z = +0.977 → **P84** — confirming last run's
diagnosis that the 10-20 death-ratio call was ~20 % too low, and vindicating the sharp upward
revision made on 2026-10-27.

### 2c. The fourteen-round record of the central weekly growth assumption for cases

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
| 2026-10-20 | 1.0145 (first week, r₀ = 484) | ≈ 0.989 per-day | ≈ 2 % **high** |
| **2026-10-27** | **1.000 (first week, b₀ = 69.1/day)** | **71.86/day ⇒ 1.040** | **≈ 4 % low — third consecutive good call** |

### 2d. Four changes made as a result

1. **The level is raised from 69.1 to 71.0 cases/day** (§4e). Last run's 69.1 was 4 % low; the three
   most recent non-overlapping Saturday weeks average 70.9/day and every other reading of the level
   sits in 70.0–72.3/day.
2. **The death-ratio path is lowered slightly**, from 0.530 → 0.515 to **0.525 → 0.513** (§4g),
   anchored on the 21-/28-day pooled 0.515/0.514 rather than on either recent extreme (0.561, 0.521).
   Last run's 0.530 at +1 was ~1.7 % above the realised 0.521 — a small, correct-sign adjustment.
3. **σ is narrowed at every horizon** (0.180/0.245/0.300/0.350 → **0.170/0.225/0.275/0.320**) on
   measured grounds: realised weekly log-SD **0.167 → 0.133**, ensemble dispersion
   **0.0481 → 0.0417**, three exact third-party reproductions rather than two, both +1 calls at
   ≈ P53–P58, and the death chain closing exactly.
4. **A new, explicit one-sided add-on for deaths** of up to **+300 cumulative at the 95th percentile**
   (§4i), carrying the documented but withdrawn Ituri reconciliation. This is the first time a
   discrete revision risk has been separated from σ/ρ in this series, and it is the reason the death
   bands are proportionally wider than the case bands despite σ falling.

## 3. Frame

* **Day-of-week, re-verified from first principles.** 2024-01-01 was a Monday; 2024 is a leap year
  (366 mod 7 = 2) → 2025-01-01 Wednesday; 2025 = 365 d (mod 7 = 1) → **2026-01-01 Thursday**.
  Day-of-year of 2026-10-31 = 31+28+31+30+31+30+31+31+30+31 = **304**; (304−1) mod 7 = 303 mod 7 = 2
  (303 = 7×43 + 2); Thursday + 2 = **Saturday**, so the anchor is a Saturday. 2026-11-03 has
  doy 307; 306 mod 7 = 5 (306 = 7×43 + 5); Thursday + 5 = **Tuesday** ✓ (forecast_date). Horizon
  Sundays: 2026-11-08 doy 312, 311 mod 7 = 3 → Sunday ✓; 2026-11-15 doy 319, 318 mod 7 = 3 ✓;
  2026-11-22 doy 326, 325 mod 7 = 3 ✓; 2026-11-29 doy 333, 332 mod 7 = 3 ✓. Corroboration: WHO
  external situation reports carry data "as of" 13 and 20 September and 4 October (doy 256, 263, 277
  — remainder 3 each), all Sundays ✓.
* **Anchor.** `anchor_date` = **2026-10-31**, the latest date on or before the cutoff on which the DRC
  series reports cumulative confirmed cases or deaths (it is the CSV's last row and is complete for
  both metrics; 10-30 is complete for cases but blank for deaths, so it cannot be the anchor for
  deaths and the two metrics are anchored on the same date). `anchor` = **10,467 confirmed cases** and
  **5,103 confirmed deaths**. Supporting detail at that date: crude CFR 5103/10467 = **48.753 %**;
  recoveries **2,824**; **980 patients in isolation**; 67 of 178 health zones affected.
* **Horizons** (the first four Sundays strictly after 2026-11-03): **+1 = 2026-11-08,
  +2 = 2026-11-15, +3 = 2026-11-22, +4 = 2026-11-29**, with `days_from_anchor` = **8 / 15 / 22 / 29**.
* **Bridging interval.** The anchor is a Saturday, so **`new` at +1 spans 8 days (1 November –
  8 November inclusive)** — one day longer than a week. +2/+3/+4 each span exactly 7 days
  (9–15 Nov, 16–22 Nov, 23–29 Nov). Note that 1 and 2 November have already occurred in real time but
  **no value for either exists anywhere in this repository**, so they are forecast like the rest.
  On the median path the series crosses **11,000 reported confirmed cases on about 7 November**
  (10,467 + 7 × 71.85 = 10,970 at 7 Nov; 11,042 at 8 Nov).
* **Country.** DRC only. Uganda is `ended` (last confirmed case 2026-06-21); France, Germany, Kenya
  and Nigeria are exported/medevac records with no DRC in-country effect (the Nigerian index case and
  spouse were evacuated to Switzerland on 26 October). Haut-Uélé, Tshopo, Bas-Uélé, Sud-Ubangi,
  Nord-Ubangi and South Kivu are DRC transmission settings with no independent series in the repo and
  sit inside the national total.

## 4. The arithmetic

### 4a. Weekly-new confirmed

**Sunday-to-Sunday 7-day differences**, and the Saturday-ending blocks that bracket the anchor:

| 7 days ending | Cases | cases/day | Deaths | deaths/day | death:case |
|---|---|---|---|---|---|
| 2026-09-27 (Sun) | 8116−7733 = **383** | 54.7 | 3924−3732 = **192** | 27.4 | 0.5013 |
| 2026-10-04 (Sun) | 8603−8116 = **487** | 69.6 | 4148−3924 = **224** | 32.0 | 0.4600 |
| 2026-10-11 (Sun) | 9066−8603 = **463** | 66.1 | 4381−4148 = **233** | 33.3 | 0.5032 |
| 2026-10-18 (Sun) | 9552−9066 = **486** | 69.4 | 4602−4381 = **221** | 31.6 | 0.4547 |
| 2026-10-25 (Sun) | 10060−9552 = **508** | 72.6 | 4887−4602 = **285** | 40.7 | 0.5610 |
| *2026-10-24 (Sat)* | *9964−9455 = 509* | *72.7* | *4841−4561 = 280* | *40.0* | *0.5501* |
| **2026-10-31 (Sat, base block)** | **10467−9964 = 503** | **71.86** | **5103−4841 = 262** | **37.43** | **0.5209** |

**The seven non-overlapping Saturday-ending weeks** (cum at 09-12, 09-19, 09-26, 10-03, 10-10, 10-17,
10-24, 10-31 = 7200, 7672, 8067, 8544, 8978, 9455, 9964, 10467): **472, 395, 477, 434, 477, 509,
503**. Deaths on the same boundaries (3475, 3699, 3901, 4114, 4336, 4561, 4841, 5103):
**224, 202, 213, 222, 225, 280, 262**.

**The 7-day rolling case total, day by day** (`cum(t) − cum(t−7)`), 16 October → 31 October — every
value computed from CSV cells that are present, so the 10-07/10-08 blanks are not needed anywhere in
this run:

501 (10-16), 477, 486, 493, 492, 488, 468, 461, **509 (10-24)**, 508, 504, 489, 509, 535,
**538 (10-30)**, 503 (10-31).

**Read:** the rolling total ran 461–509 for nine days, stepped to 535/538 on 29–30 October as the
17 October reporting dip (40 cases) left the window, and fell back to 503. There is no backlog dump
and no obvious right-truncation: 31 October reported 53 cases on 421 samples at 12.6 % positivity,
the lowest-volume sample day of the block, and 30 October reported 63 on 439 samples. The two
lowest-count days of the week are its last two, which is the main reason I do not carry the 1.04–1.07
short-window estimators straight into the median.

### 4b. The structural decomposition

Block A = 19–24 Oct (6 d, carried from last run), block B = 25–31 Oct (7 d). Because the blocks differ
in length I compare **per-day** rates; their centres (21.5 Oct, 28 Oct) are 6.5 days apart, so a
per-block ratio is raised to the power 7/6.5 = 1.076923 to put it on a weekly footing.

| Province | A (6 d) | A per day | **B (7 d)** | **B per day** | B/A per day | weekly ratio | share of B |
|---|---|---|---|---|---|---|---|
| **Ituri** | 219 | 36.500 | **233** | **33.286** | 0.9119 | **0.905** | **46.6 %** |
| **North Kivu** | 167 | 27.833 | **228** | **32.571** | 1.1702 | **1.184** | **45.6 %** |
| Haut-Uélé | 21 | 3.500 | **24** | 3.429 | 0.9796 | 0.978 | 4.8 % |
| Tshopo | 4 | 0.667 | **15** | 2.143 | 3.2143 | 3.516 (capped 2.0) | 3.0 % |
| **National (CSV)** | **412** | **68.667** | **503** | **71.857** | **1.0465** | **1.050** | 100 % |

Worked: 33.2857/36.5 = 0.911937, ln = −0.092185, ×1.076923 = −0.099276, e^ = **0.90550**;
32.5714/27.8333 = 1.170227, ln = 0.157199, ×1.076923 = 0.169291, e^ = **1.18447**;
71.857/68.667 = 1.046459, ln = 0.045425, ×1.076923 = 0.048919, e^ = **1.05013**.

**Read: the composition flipped sign again, for the fifth consecutive week** — but this time *both*
provinces moved further in the direction they moved last week. Ituri 0.855 → 1.086 → 0.958 →
**0.905**; North Kivu 1.182 → 0.951 → 1.137 → **1.184**. Two-week geometric means:
Ituri √(0.958 × 0.905) = √0.867 = **0.9311**; North Kivu √(1.137 × 1.184) = √1.346 = **1.1602**.
**This is the first week in which the two-week provincial means point in clearly opposite directions
and the national result is the near-cancellation of a declining Ituri and a growing North Kivu.**
Tshopo re-flared from 4 cases to 15 (Bafwasende/Kisangani area), 3.0 % of national flow; I cap its
ratio at 2.0 in the structural estimator because a 3.5× ratio on 15 cases is not information.

### 4c. Is the plateau real, or a reporting artifact? (the discriminating test)

**Laboratory denominators, read day by day from `npi_summary.json`.**

*National:*

| Window | Samples | Positives | Samples/day | Positivity |
|---|---|---|---|---|
| 12 – 18 Oct (7 d) | 3,147 | 485 | 449.6 | **15.41 %** |
| 19 – 25 Oct (7 d) | 3,063 + 479 = **3,542** | 422 + 96 = **518** | **506.0** | **14.62 %** |
| 26 – 31 Oct (6 d) | 383+474+488+430+439+421 = **2,635** | 81+52+78+77+63+53 = **404** | **439.2** | **15.33 %** |
| **25 – 31 Oct (7 d, base block)** | **3,114** | **500** | **444.9** | **16.06 %** |

Arithmetic: 383+474 = 857; +488 = 1,345; +430 = 1,775; +439 = 2,214; +421 = **2,635**;
2635/6 = **439.17**. 2,635 + 479 = **3,114**; 3114/7 = **444.86**. Positives 404 + 96 = **500**;
500/3114 = **16.056 %**. (The 30 October positive count is not printed; 439 × 0.144 = 63.2 → **63**.)
The 500 laboratory positives against the CSV's 503 cases is the 28 October discrepancy of §1a(i).

Decomposition of the national per-day ratio, 26–31 Oct against 19–25 Oct:
439.17/506.0 = **0.8679** (denominator) × 15.33/14.62 = **1.0486** (positivity) = **0.9101**, against
the CSV per-day ratio 67.83/72.57 = **0.9347** (the residual being the 28 October gap and the
rounding of the 30 October positives).
**On a constant denominator the reported count rose ~4.9 % over 6.5 days — the exact reverse of last
week's −10.6 %.** Converted to a weekly rate: 1.0486^(7/6.5) = e^(0.047424 × 1.076923) =
e^(0.051072) = **1.0524**.

*Ituri:* samples 257+185+238+230+218+206+216 = **1,550** → **221.4/day** (from 248.5), positives 32+36
+31+40+28+34+32 = **233**, positivity **15.03 %** (from 14.69 %). So Ituri's 9.5 %/week per-day decline
is an 11 % fall in sampling against essentially flat positivity — **a denominator effect, not an
epidemiological decline**.
*North Kivu:* samples 189+156+213+239+172+208+167 = **1,344** → **192.0/day** (from 228.7), positives
58+36+16+30+45+25+18 = **228**, positivity **16.96 %** (from 12.90 %). So **North Kivu's 18 %/week
growth happened on 16 % *less* sampling and a 31 % relative jump in positivity — the strongest
genuine-transmission signal in the series this week.**

**Counter-evidence that stops me projecting renewed growth at +1.**
1. The last two days of the base block (63, 53) are its two lowest, and 31 October's 53 is the lowest
   daily count since 17 October's 40.
2. Ituri — 46.6 % of the flow — has now posted **two consecutive sub-1 weekly ratios** (0.958, 0.905).
3. **North Kivu's detection is capacity-capped**: its CTE/CT occupancy ran 87–90 % all week with
   **145–188 patients managed outside the Ebola structures**. Growth there is bumping against beds.
4. **North Kivu's 13 restrictions of 19 October** reach confirmations at roughly 1.5–2 generation
   intervals (US CDC: average interval between cases 10–16 days), i.e. **3–14 November** = +1/+2/+3.
5. **Geographic spread has stalled**: 67 of 178 health zones affected, with "no new health zone
   affected in the country in the last 24 hours" on six of the seven days.
6. Vaccination finally has a foothold in the North Kivu epicentre (Beni 600 → **1,000** of 7,105) and
   in Bas-Uélé (**1,785** of 13,202), with a further 2,000 Ervebo doses received.
7. **The fourteen-round record** (§2c) shows that extrapolating the last window's direction is this
   forecaster's dominant failure mode, in both directions.

**Counter-evidence that stops me projecting a decline at +1.**
1. The constant-denominator signal is now **+5.2 %/week**, and the lab denominator fell 13 % — a
   *supply* contraction (Beni laboratory signalling RNA-extraction kit needs on 31 October;
   13 of 52 Bas-Uélé discharges without confirmation because samples were non-compliant), which
   suppresses the reported count without suppressing transmission.
2. **The community share of confirmed deaths rose to 66.8 %** from 60.3 % — more of the epidemic is
   being found only at death, which is the signature of deteriorating live-case ascertainment.
3. **Contact follow-up deteriorated**: 87.1 % on 24 October → 81.6 / 84.5 / 85.4 / 87.2 / 84.5 / 85.8
   / 86.6 % on 25–31 October, with **Ituri transmitting no contact data at all on 25 October**, and
   the list itself stopped growing (37,552 → 36,517).
4. **North Kivu's two-week geometric case ratio is 1.160**, and its positivity jumped 12.90 % →
   16.96 %.
5. **Tshopo re-flared** (4 → 15 cases) despite the Bafwasende attack.
6. Three Sunday-weeks in a row of growth: 463 → 486 → 508 (+4.6 %/week).

**Two-sided risks not in the historical ratio series.** (a) **MSF closed its ~100-bed Elikya ETC in
Bunia on 31 October**, the first day of the +1 window. (b) **September provider pay in Ituri was
still unpaid on 28 October** and the responder-pay disputes of late October are unresolved in the
repo. (c) **A rumour that the response had ended circulated in Bunia on 30 October**, requiring a
radio denial — a direct threat to alert-raising. (d) **Responders at Bafwasende are sheltering under
police guard** after the killing of a nurse. (e) 28 % of Ituri's safe-burial alerts remain
unperformed (66 of 91 on 31 October). All five cut both ways — lower reported counts now, higher
transmission later — and all five are reasons for **width** rather than for a median shift.

### 4d. Central growth — an ensemble of ten

All computed here, by hand, from in-repo data.

| # | Framing | g/week |
|---|---|---|
| 1 | Log-linear fit to the 7-day rolling total, **16 days** (16 – 31 Oct), slope +0.00504723/day | **1.036** |
| 2 | Log-linear fit to the 7-day rolling total, **7 days** (25 – 31 Oct), slope +0.0068136/day | **1.049** |
| 3 | Last **Saturday-week ratio** 503 / 509 | **0.988** |
| 4 | Log-linear fit to seven non-overlapping **Saturday-ending weeks** 472, 395, 477, 434, 477, 509, 503, slope +0.0249254/wk | **1.025** |
| 5 | Non-overlapping **14-day blocks**: 911 (4–17 Oct) → 1,012 (18–31 Oct), ratio 1.110867 over 2 wk | **1.054** |
| 6 | **Per-day block ratio** 26–31 Oct (67.83/day) vs 19–25 Oct (72.57/day) over 6.5 d, annualised to a week | **0.930** |
| 7 | **Structural**, provincial weekly ratios × current shares (§4b, Tshopo capped at 2.0) | **1.069** |
| 8 | Non-overlapping **28-day blocks**: 1,858 (6 Sep–3 Oct) → 1,864 (4–31 Oct), ratio 1.003230 over 4 wk | **1.001** |
| 9 | Last **Sunday-week ratio** 508 / 486 | **1.045** |
| 10 | **Constant-denominator proxy**: positivity ratio 15.33/14.62 = 1.04856 over 6.5 d | **1.052** |

Worked arithmetic for **#1**: n = 16, x = 0…15, x̄ = 7.5, Σ(x−x̄)² = 2 × (0.25+2.25+6.25+12.25+20.25
+30.25+42.25+56.25) = 2 × 170 = **340**. Using the symmetric form
Σ(x−x̄)y = Σ_pairs weight × ln(y_high/y_low) on the rolling totals of §4a:
7.5 × ln(503/501) = 7.5 × 0.0039841 = 0.029881; 6.5 × ln(538/477) = 6.5 × 0.120358 = 0.782327;
5.5 × ln(535/486) = 5.5 × 0.096059 = 0.528325; 4.5 × ln(509/493) = 4.5 × 0.031939 = 0.143726;
3.5 × ln(489/492) = 3.5 × (−0.0061166) = −0.021408; 2.5 × ln(504/488) = 2.5 × 0.032262 = 0.080655;
1.5 × ln(508/468) = 1.5 × 0.082018 = 0.123027; 0.5 × ln(509/461) = 0.5 × 0.099051 = 0.049526.
Sum **+1.716059**; slope = 1.716059/340 = **+0.00504723**/day; ×7 = +0.0353306 → g = **1.03596**.
Worked arithmetic for **#2**: n = 7, Σ(x−x̄)² = **28**; 3 × ln(503/508) = −0.029676;
2 × ln(538/504) = +0.130550; 1 × ln(535/489) = +0.089906; sum **+0.190780**;
slope = 0.0068136/day; ×7 = +0.0476952 → g = **1.04885**.
Worked arithmetic for **#4**: x̄ = 3, Σ(x−x̄)² = 28; 3 × ln(503/472) = 3 × 0.063603 = 0.190809;
2 × ln(509/395) = 2 × 0.253551 = 0.507102; 1 × ln(477/477) = 0; sum **+0.697911**;
slope = +0.0249254/week → g = **1.02524**.
Worked arithmetic for **#5**: 10467 − 9455 = **1,012**; 9455 − 8544 = **911**; 1012/911 = 1.110867;
√1.110867 = **1.05397**.
Worked arithmetic for **#7**: weights 233/500 = 0.4660, 228/500 = 0.4560, 24/500 = 0.0480,
15/500 = 0.0300; weighted sum 0.4660 × 0.9055 + 0.4560 × 1.1845 + 0.0480 × 0.9780 + 0.0300 × 2.000
= 0.421963 + 0.540132 + 0.046944 + 0.060000 = **1.069039**.
Worked arithmetic for **#8**: 10467 − 8603 = **1,864** (4–31 Oct); 8544 − 6686 = **1,858**
(6 Sep–3 Oct); 1864/1858 = 1.003230; ln = 0.0032248; /4 = 0.0008062 → e^ = **1.00081**.
Worked arithmetic for **#10**: 15.33/14.62 = 1.048564 over 6.5 d; ln = 0.047424; ×(7/6.5) = 0.051072
→ g = **1.05240**.

Sorted: 0.930, 0.988, 1.001, 1.025, **1.036, 1.045**, 1.049, 1.052, 1.054, 1.069.
**Median of the ten = 1.0405; geometric mean = 1.0241** (sum of logs +0.238289, mean +0.0238289).
Dispersion of the logs: Σ squared deviations 0.0156106, variance (n−1 = 9) 0.00173451 →
**SD = 0.04165 per week**, against 0.0481 last run and 0.0373 the run before.
**The ensemble has shifted up by about 4 points from last run (median 0.9965 → 1.0405) and tightened
slightly.** Three of the ten (#1, #4, #5) are mechanically flattered by the 17 October reporting dip
leaving their comparison windows; but the seven estimators that are clean of it (0.930, 0.988, 1.001,
1.045, 1.049, 1.052, 1.069) have a median of **1.045**, so the contamination argument does not rescue
a declining median.

### 4e. The level, and the truncation question

Daily confirmations 25–31 October: **96, 81, 52, 81, 77, 63, 53**. The spread (52–96) is normal for
this series and no single day dominates. There is no evidence of right-truncation at the anchor in the
usual sense (a partially reported final day): 31 October's 53 confirmations exactly equal that day's
53 laboratory positives on 421 samples, so the day is internally complete, just low-volume.

Five readings of the current weekly level:
* last 7 observed days (25–31 Oct) = **503** → 71.86/day
* last 13 days (19–31 Oct): 10467 − 9552 = 915 → 70.38/day → **492.7/week**
* last 14 days (18–31 Oct): 1,012/2 = **506.0/week** → 72.29/day
* last 20 days (12–31 Oct): 10467 − 9066 = 1,401 → 70.05/day → **490.4/week**
* last three Saturday weeks (477, 509, 503) mean = **496.3/week** → 70.90/day

All five lie in **70.0–72.3 cases/day**. I use **b₀ = 71.0 cases/day = 497.0/week**, which is within
1.3 % of every one of the five and equals the three-week Saturday-block mean to two figures. This is a
**+2.7 % revision of last run's 69.1/day**, made because last run's level was 4 % low against the
realisation (§2a) and because the correction "take the level from the data, not from an
artifact-adjusted figure" has now been validated twice.

### 4f. Central path for cases

Weekly factors applied to b₀ = 71.0/day, with block centres 28 Oct (base) → 4.5 Nov (+1) → 12 Nov (+2)
→ 19 Nov (+3) → 26 Nov (+4). The base-to-+1 centre gap is 7.5 days rather than 7; at a factor of 1.012
the difference is 1.012^(7.5/7) = 1.0129 against 1.0120, i.e. 0.09 % — absorbed rather than modelled.

| Block | window | days | weekly factor | daily rate | median new |
|---|---|---|---|---|---|
| base | 25–31 Oct | 7 | — | 71.86 observed / **71.00 used** | 503 observed |
| +1 | 1–8 Nov | **8** | **1.012** | 71.852 | 71.852 × 8 = 574.8 → **575** |
| +2 | 9–15 Nov | 7 | **0.996** | 71.565 | 71.565 × 7 = 501.0 → **501** |
| +3 | 16–22 Nov | 7 | **0.985** | 70.491 | 70.491 × 7 = 493.4 → **493** |
| +4 | 23–29 Nov | 7 | **0.974** | 68.658 | 68.658 × 7 = 480.6 → **481** |

Four-week geometric factor: 1.012 × 0.996 = 1.007952; × 0.985 = 0.992833; × 0.974 = 0.967019;
ln = −0.033537; /4 = −0.008384 → **0.99165/week**, i.e. a fade of ~0.8 %/week. That sits **below** the
ensemble geometric mean (1.024) and median (1.040) and **above** the two most pessimistic estimators
(#6 0.930, #3 0.988). It is a **plateau, not a turning point**.

Cumulative: 10467 + 575 = **11,042**; +501 = **11,543**; +493 = **12,036**; +481 = **12,517**.

**The judgment calls, named.**
* **+1 set to 1.012, well below the ensemble median of 1.040.** *For more growth:* the ensemble median
  is 1.040; the clean-estimator median is 1.045; the constant-denominator signal is 1.052; North
  Kivu's two-week ratio is 1.160 on a 31 % relative jump in positivity; the community death share rose
  to 66.8 %; contact follow-up fell. *Against:* the base block's last two days are its lowest; Ituri
  (46.6 % of the flow) has two sub-1 weeks; North Kivu's beds are 87–90 % full with 145–188 patients
  already outside the CTE/CT; geographic spread has stalled at 67/178 zones. **I take a point between
  "flat" and the ensemble, nearer to flat**, because the fourteen-round record says the single
  largest error source is believing the most recent window's direction.
* **The fade at +2…+4 (0.996 → 0.985 → 0.974) rests on dated, identifiable causes.** North Kivu's 13
  restrictions took effect 19–20 October; at a 10–16-day average interval between cases their first
  transmission effect on confirmations is due 3–14 November (+1/+2/+3). Beni vaccination went
  600 → 1,000 in ten days with 2,000 more doses received. Ituri's own two-week ratio is 0.931.
  Recoveries accelerated (20.0 → 22.0/day). **The fade is deliberately gentler than last run's**
  (four-week geometric 0.983 → **0.992**) because the ensemble moved up, not down.
* **A two-province cross-check of the median.** Taking Ituri at 0.96/week (damping its two-week 0.931
  toward 1, because the single-week provincial ratios have alternated in five consecutive rounds) and
  North Kivu at 1.08 → 1.02 → 0.97 → 0.93 (growth decelerating as the restrictions and bed saturation
  bite), with the small provinces flat at 42/week, gives weekly totals of 511.9 → 507.9 → 490.8 →
  464.5, i.e. factors **1.018, 0.992, 0.966, 0.946** — a higher +1 and a steeper fade than my chosen
  path. My path is a deliberate blend of that build with the flat/plateau reading.
* **No turning point is imposed.** The path is a plateau with a gentle late fade; the band spans a
  sharp resumed decline (P05–P20, consistent with #6's 0.930 and a lab-supply collapse) and renewed
  growth (P75–P95, consistent with #7's 1.069 and North Kivu's 1.160).

**Benchmark checks.**
(a) Implied Rt with the US CDC-cited **average interval between cases of 10–16 days** (mid-point
13 d), Rt = f^(13/7): at +1 the factor is 1.012 → Rt = e^(0.011929 × 1.857) = **1.022**; over +2…+4 the
geometric weekly factor is (0.996 × 0.985 × 0.974)^(1/3) = e^(−0.045477/3) = 0.98496 → Rt =
e^(−0.015275 × 1.857) = **0.972**. The median therefore sits **just above 1 now and just below 1
later** — the right statement for a plateau, and far below the US CDC R0 of 2.51.
(b) **P05 implies Rt ≈ 0.77** (four-week weekly factor (284/497)^(1/4) = 0.8694 → 0.8694^1.857 =
0.771), inside the 2007 Uganda BDBV post-intervention credible interval (0.50, 0.17–1.15);
**P95 implies Rt ≈ 1.26** ((813/497)^(1/4) = 1.1309 → 1.257), below the 2007 pre-control Rt of 1.55.
(c) Throughput: the median +1 of 71.85/day at the observed 444.9 samples/day implies **16.15 %**
positivity against the observed **16.06 %** — i.e. the median is "current testing volume, current
positivity". The **P95 at +4 of 813/week = 116.1/day** implies ~26.1 % at the current volume, above
the observed national single-day maximum of the last fortnight (21.4 % on 26 October) but below
Ituri's 28.4 % on 16 October. The **P05 at +4 of 284/week = 40.6/day** implies ~9.1 %, exactly the
observed national low (9.1 % on 25 September; 9.4 % on 22 October) — or, equivalently, a collapse in
sample collection of the kind the Beni reagent shortage and the pay disputes could cause. Both tails
are attainable.
(d) At Africa CDC's ~3× under-ascertainment (IHR EC 3–4×) the +4 median cumulative maps to
**≈ 37,600 true cases** (37,600–50,100). Context only; this forecast is of reported counts.

### 4g. Deaths and CFR

Same-window new deaths / new cases on the Saturday blocks: **0.4746, 0.5114, 0.4465, 0.5115, 0.4717,
0.5501, 0.5209**. On the Sunday blocks the last four are 0.4600, 0.5032, 0.4547, **0.5610**.
Pooled trailing ratios, each computed from CSV cumulatives:
* 14 days (18–31 Oct): (5103−4561)/(10467−9455) = 542/1012 = **0.5356**
* 21 days (11–31 Oct): (5103−4336)/(10467−8978) = 767/1489 = **0.5151**
* 28 days (4–31 Oct): (5103−4114)/(10467−8544) = 989/1923 = **0.5143**

Crude cumulative CFR: 48.179 % (18 Oct) → 48.585 % (24 Oct) → **48.753 % (31 Oct)**.
Resolved-case CFR: 5103/(5103+2824) = **64.376 %**, essentially unchanged from 64.45 %.
Recoveries 2,670 → **2,824** in seven days = **22.0/day**, up from 20.0/day.

**Why the ratio came back down, and how much further it should go.**
* **It reverted, it did not collapse.** Daily deaths ran 46, 41, 32, 32, 34, 32, 45 against a
  prior-week mean of 40.7 and a two-weeks-ago mean of 31.6. The 0.521 of the base block is within
  0.006 of the 21-day and 28-day pooled values (0.5151, 0.5143), which is where I anchor.
* **Ituri's surge unwound as predicted; North Kivu's did not.** Ituri's own same-window ratio fell
  **0.630 → 0.549**; North Kivu's rose slightly **0.515 → 0.526**. Last run attributed part of Ituri's
  0.630 to a lagged hospital-census effect (census 380 → 499 → 422); the census has since run
  409/412/359/386/422/401, i.e. flat, and the ratio came back. That mechanism is now spent.
* **The community share rose, which holds the ratio up.** Community deaths confirmed by post-mortem
  swab were **175 of 262 (66.8 %)**, against 60.3 %, 61.1 % and 64.4 % in the three preceding windows.
  A rising post-mortem share means a larger zero-lag component — the same-window ratio is therefore
  *more* nearly unbiased than before, and it means live-case ascertainment is losing ground.
* **The provincial mix keeps shifting toward the higher-CFR province.** North Kivu's share of new
  confirmed cases rose **40.5 % → 45.6 %**, and North Kivu's cumulative provincial CFR has run ~9
  points above Ituri's all month. A 5-point mix shift is worth roughly **+0.005** on the national ratio.
* **Up — capacity and governance.** MSF's ~100-bed Elikya ETC in Bunia closed on 31 October; North
  Kivu is managing 145–188 patients outside its Ebola structures at 87–90 % occupancy; no decontaminated
  North Kivu household received an IPC kit on 29 or 30 October; two frontline providers were infected
  in North Kivu on 30 October; the Beni laboratory signalled RNA-extraction kit needs on 31 October.
* **Down — response gains.** Recoveries accelerated 20.0 → 22.0/day; Beni frontline vaccination
  600 → 1,000 with 2,000 further doses in hand; Bas-Uélé 1,785 of 13,202; contact follow-up, while
  down on the week, is still far above the ~80 % of mid-October; Ituri bed occupancy has headroom
  (34–40 %).
* **Neutral — the lag.** With 66.8 % of confirmed deaths being post-mortem community confirmations
  (zero lag, since death confirmation *is* case confirmation), the same-window ratio is approximately
  unbiased on a flat case curve; the 33.2 % intra-CTE fraction carries a genuine ~one-week lag whose
  effect on a near-flat curve is < 0.01.

**Central same-window ratio path 0.525, 0.521, 0.517, 0.513.** Construction: start from the 21-/28-day
pooled **0.515** (0.5151 and 0.5143, which already absorb one week at 0.472, one at 0.550 and one at
0.521), add **+0.005** for the continued North Kivu mix shift and **+0.005** for the rise in the
community-death share, giving **0.525** at +1; then drift down **−0.004/week** as the Ituri census
effect stays spent, recoveries accelerate and frontline vaccination accumulates — but only by
0.004/week, because the capacity and governance pressures listed above all point the other way. This
is a **−0.005 to −0.002 shift from last run's 0.530 → 0.515 path**: a small, correct-sign correction
rather than the large reversal of the previous two runs.

* +1: 0.525 × 574.8 = 301.77 → **302**; cumulative 5103 + 302 = **5,405**
* +2: 0.521 × 501.0 = 261.00 → **261**; cumulative **5,666**
* +3: 0.517 × 493.4 = 255.09 → **255**; cumulative **5,921**
* +4: 0.513 × 480.6 = 246.55 → **247**; cumulative **6,168**

Implied deaths/day: 302/8 = **37.8**, 261/7 = **37.3**, 255/7 = **36.4**, 247/7 = **35.3**, against
**37.4/day** observed over 25–31 October and **40.7/day** over 19–25 October — i.e. the median holds
the current level and fades slowly.
Implied crude cumulative CFR: 5405/11042 = **48.95 %**, 5666/11543 = **49.09 %**, 5921/12036 =
**49.19 %**, 6168/12517 = **49.28 %** — rising ~0.5 points from the observed 48.753 %, the necessary
consequence of a same-window ratio above the cumulative CFR, and still far below the 64.38 %
resolved-case figure. Increment CFR over the four weeks **1,065/2,050 = 52.0 %**: above the in-repo
historical BDBV band of **25–51 %**, but inside this outbreak's own realised weekly range
(0.447–0.561). I flag the exceedance explicitly rather than cap the median at 51 %, because the
outbreak's own series is the binding comparator and the last three weeks delivered 0.472, 0.550, 0.521.

*Lag treatment.* Deaths are modelled off same-window cases rather than lagged cases because **66.8 %
of confirmed deaths in this series are community deaths confirmed by post-mortem swab**, for which the
lag is zero. The remaining 33.2 % carry a real lag, negligible in aggregate on a near-flat curve.

*Where the data were too thin:* **the community/intra-CTE death split by province is reported for the
two large provinces but not consistently for the small ones** (the Haut-Uélé and Tshopo in-care deaths
account for the 2-death residual in §1a(iv)), so the provincial ratio decomposition closes to 260 of
262 rather than exactly.

### 4h. Intervals — coherent percentile paths and the dependence assumed

**Dependence.** The dominant uncertainty is about the **regime** — whether North Kivu's genuine growth
continues or is capped by its beds and its 19 October restrictions; whether the laboratory denominator
recovers from 445/day or contracts further on reagent shortages; whether Ituri's two-week decline is
transmission or sampling; whether the Ituri death reconciliation is re-applied. Regimes persist across
weeks; week-to-week counting noise is small by comparison (575 cases/week implies a Poisson CV of
~4.2 %). I therefore assume the four weekly increments are **perfectly positively dependent through a
single latent draw**: for a standard normal draw z,

`new_cases(+h) = median_cases(+h) × e^(σ_h z)` with `σ = 0.170, 0.225, 0.275, 0.320`,
`new_deaths(+h) = median_deaths(+h) × e^((σ_h + ρ_h) z) + A_h(p)` with `ρ = 0.050, 0.058, 0.065,
0.072` (same z) and `A` the harmonisation add-on of §4i.

Using the same z for deaths encodes that an upside case path is a detection-degraded,
community-death-heavy path and therefore carries a higher death:case ratio, while a downside case path
is one where live-case finding collapsed, which also raises the ratio a little; the monotone choice is
the conservative one. Each reported percentile is therefore **one internally consistent scenario path**
in which a path that is low at +1 stays low at +2…+4. Consequently `cumulative = anchor + Σ new` holds
**exactly at every percentile**, and in particular the +1 cumulative quantile equals anchor + the
matching +1 new quantile. This is the *widest* coherent choice for the cumulative (perfect dependence
maximises the sum's spread).

**Calibrating the case width.** Week-on-week log ratios of the seven non-overlapping Saturday-ending
weeks (472, 395, 477, 434, 477, 509, 503): −0.178093, +0.188631, −0.094472, +0.094472, +0.064931,
−0.011858. Mean +0.0106018; Σ squared deviations 0.0888309; variance (n−1 = 5) 0.0177662 →
**SD = 0.1333 per week**, down from 0.1671 last run (the 3 October artifact pair is ageing out of the
window).
Trend uncertainty from the ten ensemble g values of §4d: **SD = 0.04165 per week**.
Mechanical combination at horizon h = √(0.1333² + (h × 0.04165)²) = **0.140, 0.157, 0.183, 0.213**.

**Delivered spreads: σ = 0.170, 0.225, 0.275, 0.320** at +1…+4 — above the mechanical value at every
horizon by 1.21×, 1.43×, 1.50×, 1.50×, but **below last run's 0.180/0.245/0.300/0.350 at every
horizon**. Reasons for narrowing, each tied to something measured this run: realised weekly log-SD
**0.167 → 0.133**; ensemble dispersion **0.0481 → 0.0417**; **three** exact third-party reproductions
rather than two (§1a(v)); the sitrep death chain closing to the unit and the case chain closing on six
of seven days; and last run's +1 landing at ≈ P58 / ≈ P53. Reasons the inflation over the mechanical
value is kept: the +1 window is an **8-day bridge** and two of its days are already past with no value
in the repo; the laboratory denominator swung 506 → 445/day inside one week and Beni is short of
extraction kits; the MSF Elikya ETC closed on the first day of the window; a "the response has ended"
rumour required a radio denial in Bunia; responders at Bafwasende are under police guard; and the repo
itself logs the turn-of-November national tolls as an unresolved discrepancy spanning ~350 deaths.

A one-week 50 % interval at +1 is ×e^(±0.6745 × 0.170) = ×0.8917 to ×1.1215 and a 90 % interval
×e^(±1.645 × 0.170) = ×0.7561 to ×1.3226; on a +1 median of 575 that is **513–645 (50 %)** and
**435–760 (90 %)**.

| Path | +1 increment (8 d) | implied four-week weekly g | death:case at +1 → +4 | Scenario |
|---|---|---|---|---|
| **P05** | 435 | 0.869 | 0.483 → 0.454 | The lab denominator keeps contracting (Beni reagent shortage, non-compliant samples, unpaid providers) and the reported count follows it down; North Kivu's 19 October restrictions bite hard and its bed cap holds the count flat; Ituri's two-week 0.931 continues; zones keep crossing 42 days case-free at 67/178 |
| **P25** | 513 | 0.939 | 0.507 → 0.488 | The medium-window estimators (#3 0.988, #8 1.001) are closer to right and a steady ~6 %/week decline resumes once North Kivu's restrictions reach confirmations |
| **P50** | 575 | 0.992 | 0.525 → 0.513 | The reported curve stays on its plateau near 480–500/week: Ituri easing, North Kivu growing then capped and restricted, Haut-Uélé and Tshopo small and noisy, deaths running ~35–38/day |
| **P75** | 645 | 1.046 | 0.543 → 0.539 *before* the add-on; 0.560 → 0.557 with it (+11 to `new` at each horizon) | The ensemble median (1.040) and the structural estimator (1.069) are closer to right: North Kivu's genuine growth (+31 % relative positivity on 16 % less sampling) continues, Tshopo's re-flare spreads, the lab denominator recovers to ~500/day |
| **P95** | 760 | 1.131 | 0.570 → 0.578 *before* the add-on; 0.668 → 0.670 with it (+75 to `new` at each horizon) | Renewed growth in reported terms: the strikes, the ETC closure and the rumour wave degrade control faster than they degrade detection; the community death share keeps rising; **plus the Ituri death reconciliation is re-applied in full, adding ~300 to cumulative deaths by +4** |

(The "implied four-week weekly g" column is (new at +4 ÷ 497)^(1/4): e.g. P25 387/497 = 0.778672,
ln = −0.250121, /4 = −0.062530 → **0.9394**; P75 596/497 = 1.199195, ln = 0.181651, /4 = 0.045413 →
**1.0465**. The P05/P95 values use 284 and 813: 284/497 = 0.571429, ln = −0.559616, /4 = −0.139904 →
**0.8694**; 813/497 = 1.635815, ln = 0.492170, /4 = 0.123043 → **1.1309**.)

**Case increments and cumulatives (19 quantiles).** Increment = 575/501/493/481 (unrounded 574.8,
501.0, 493.4, 480.6) × e^(σ_h z) with z = −1.6449, −1.2816, −1.0364, −0.8416, −0.6745, −0.5244,
−0.3853, −0.2533, −0.1257, 0, +0.1257, +0.2533, +0.3853, +0.5244, +0.6745, +0.8416, +1.0364, +1.2816,
+1.6449.

| | +1 | +2 | +3 | +4 | cum +1 | cum +2 | cum +3 | cum +4 |
|---|---|---|---|---|---|---|---|---|
| lo90 (P05) | 435 | 346 | 314 | 284 | 10,902 | 11,248 | 11,562 | 11,846 |
| lo80 (P10) | 462 | 375 | 347 | 319 | 10,929 | 11,304 | 11,651 | 11,970 |
| lo70 (P15) | 482 | 397 | 371 | 345 | 10,949 | 11,346 | 11,717 | 12,062 |
| lo60 (P20) | 498 | 414 | 391 | 367 | 10,965 | 11,379 | 11,770 | 12,137 |
| lo50 (P25) | 513 | 430 | 410 | 387 | 10,980 | 11,410 | 11,820 | 12,207 |
| lo40 (P30) | 526 | 445 | 427 | 406 | 10,993 | 11,438 | 11,865 | 12,271 |
| lo30 (P35) | 538 | 459 | 444 | 425 | 11,005 | 11,464 | 11,908 | 12,333 |
| lo20 (P40) | 551 | 473 | 460 | 443 | 11,018 | 11,491 | 11,951 | 12,394 |
| lo10 (P45) | 563 | 487 | 477 | 462 | 11,030 | 11,517 | 11,994 | 12,456 |
| **median** | **575** | **501** | **493** | **481** | **11,042** | **11,543** | **12,036** | **12,517** |
| hi10 (P55) | 587 | 515 | 511 | 500 | 11,054 | 11,569 | 12,080 | 12,580 |
| hi20 (P60) | 600 | 530 | 529 | 521 | 11,067 | 11,597 | 12,126 | 12,647 |
| hi30 (P65) | 614 | 546 | 549 | 544 | 11,081 | 11,627 | 12,176 | 12,720 |
| hi40 (P70) | 628 | 564 | 570 | 568 | 11,095 | 11,659 | 12,229 | 12,797 |
| hi50 (P75) | 645 | 583 | 594 | 596 | 11,112 | 11,695 | 12,289 | 12,885 |
| hi60 (P80) | 663 | 605 | 622 | 629 | 11,130 | 11,735 | 12,357 | 12,986 |
| hi70 (P85) | 685 | 633 | 656 | 670 | 11,152 | 11,785 | 12,441 | 13,111 |
| hi80 (P90) | 715 | 668 | 702 | 724 | 11,182 | 11,850 | 12,552 | 13,276 |
| hi90 (P95) | 760 | 725 | 776 | 813 | 11,227 | 11,952 | 12,728 | 13,541 |

Worked examples: P05 at +1 = 574.8 × e^(0.170 × −1.6449) = 574.8 × e^(−0.279633) = 574.8 × 0.756061 =
434.6 → **435**. P95 at +4 = 480.6 × e^(0.320 × 1.6449) = 480.6 × e^(0.526368) = 480.6 × 1.692763 =
813.4 → **813**. P75 at +3 = 493.4 × e^(0.275 × 0.6745) = 493.4 × e^(0.185488) = 493.4 × 1.203805 =
593.9 → **594**. Cumulative check at P95: 10467 + 760 = 11,227; +725 = 11,952; +776 = 12,728;
+813 = **13,541** ✓. Cumulative check at the median: 10467 + 575 = 11,042; +501 = 11,543; +493 =
12,036; +481 = **12,517** ✓.

### 4i. The Ituri death-reconciliation add-on — the new feature this run

§1a(ii) documents a quantified, published-then-withdrawn upward revision: SitRep N°169 (30 October)
carried a national confirmed-death cumulative of **5,372** reflecting the 29 October harmonisation that
raised Ituri's cumulative confirmed deaths from **3,436 to 3,750 (+314)**; SitRep N°170 (31 October)
reverted to **5,103**, and the processed CSV blanks 10-30. Bastille Post, the only outlet that explains
the figure, attributes it to a retrospective adjustment between the local data-processing team and the
Ituri outbreak-management team and states explicitly that it was **not a single-day surge**. Every
documented revision in this series has been upward.

I therefore carry a **one-sided upper-tail add-on, R = 300** (the documented +314, rounded down to
allow for partial re-application), applied **only to deaths** — the national *case* series was not
disturbed by the harmonisation, so no case add-on is made.

**Implementation.** Let `a(p)` = 0 for p ≤ 0.70; 0.15 at p = 0.75; 0.35 at 0.80; 0.55 at 0.85; 0.78 at
0.90; 1.00 at 0.95; and let one quarter of the add-on accrue in each of the four intervals. Then the
add-on to `new` deaths at **every** horizon is `0.25 × 300 × a(p)` = **+11 (hi50), +26 (hi60),
+41 (hi70), +59 (hi80), +75 (hi90)**, and the cumulative add-on at p = 0.95 runs **+75, +150, +225,
+300** across +1…+4 (at p = 0.90: +59, +118, +177, +236; at p = 0.85: +41, +82, +123, +164; at
p = 0.80: +26, +52, +78, +104; at p = 0.75: +11, +22, +33, +44). By construction the add-on is
non-negative, non-decreasing in p and non-decreasing in h, so all required orderings survive and
`cumulative = anchor + Σ new` still holds exactly at every quantile.

**Calibration check against an explicit mixture.** Treating the revision as Bernoulli(0.30) over the
four weeks with uniform timing (7.5 % per interval) and independent of z, the marginal P95 of deaths
`new` at +4 solves 0.925·P(base > v) + 0.075·P(base > v − 300) = 0.05 with base lognormal
(median 246.55, exponent 0.392). At v = 580: ln(580/246.55) = 0.855462, /0.392 = 2.182 → upper tail
0.0146; ln(280/246.55) = 0.127224, /0.392 = 0.325 → upper tail 0.3728; total
0.925 × 0.0146 + 0.075 × 0.3728 = 0.0135 + 0.0280 = **0.0414**. At v = 555: 0.925 × 0.0192 +
0.075 × 0.4657 = 0.0178 + 0.0349 = **0.0527**. Interpolating, the mixture P95 is ≈ **560**; my smooth
implementation delivers **545**, i.e. about 3 % conservative at the extreme, against a no-add-on base
of **470**. The smooth version is also conservative in the P70–P90 band (where the mixture would carry
the full +300 by +4 and mine carries +165 to +236); that under-statement is recorded as a known
approximation rather than corrected.

**Death ρ.** The empirical weekly log-SD of the same-window death:case ratio, computed from the seven
Saturday-block ratios 0.474576, 0.511392, 0.446541, 0.511521, 0.471698, 0.550098, 0.520875
(logs −0.745246, −0.670524, −0.806225, −0.670272, −0.751326, −0.597659, −0.652244; mean −0.699071;
Σ squared deviations 0.0304662; variance (n−1 = 6) 0.0050777) is **0.0713** — essentially unchanged
from 0.0731 last run. I use ρ = **0.050, 0.058, 0.065, 0.072**, slightly below last run's 0.055–0.076
because the discrete revision risk that previously had to live inside ρ is now carried explicitly by
the add-on. Combined death exponents: **0.220, 0.283, 0.340, 0.392**.

**Death increments and cumulatives (19 quantiles)**, each = median_deaths(+h) × e^((σ_h + ρ_h) z) plus
the add-on, with unrounded bases 301.77, 261.00, 255.09, 246.55:

| | +1 | +2 | +3 | +4 | cum +1 | cum +2 | cum +3 | cum +4 |
|---|---|---|---|---|---|---|---|---|
| lo90 (P05) | 210 | 164 | 146 | 129 | 5,313 | 5,477 | 5,623 | 5,752 |
| lo80 (P10) | 228 | 182 | 165 | 149 | 5,331 | 5,513 | 5,678 | 5,827 |
| lo70 (P15) | 240 | 195 | 179 | 164 | 5,343 | 5,538 | 5,717 | 5,881 |
| lo60 (P20) | 251 | 206 | 192 | 177 | 5,354 | 5,560 | 5,752 | 5,929 |
| lo50 (P25) | 260 | 216 | 203 | 189 | 5,363 | 5,579 | 5,782 | 5,971 |
| lo40 (P30) | 269 | 225 | 213 | 201 | 5,372 | 5,597 | 5,810 | 6,011 |
| lo30 (P35) | 277 | 234 | 224 | 212 | 5,380 | 5,614 | 5,838 | 6,050 |
| lo20 (P40) | 285 | 243 | 234 | 223 | 5,388 | 5,631 | 5,865 | 6,088 |
| lo10 (P45) | 294 | 252 | 244 | 235 | 5,397 | 5,649 | 5,893 | 6,128 |
| **median** | **302** | **261** | **255** | **247** | **5,405** | **5,666** | **5,921** | **6,168** |
| hi10 (P55) | 310 | 270 | 266 | 259 | 5,413 | 5,683 | 5,949 | 6,208 |
| hi20 (P60) | 319 | 280 | 278 | 272 | 5,422 | 5,702 | 5,980 | 6,252 |
| hi30 (P65) | 328 | 291 | 291 | 287 | 5,431 | 5,722 | 6,013 | 6,300 |
| hi40 (P70) | 339 | 303 | 305 | 303 | 5,442 | 5,745 | 6,050 | 6,353 |
| hi50 (P75) | 361 | 327 | 332 | 332 | 5,464 | 5,791 | 6,123 | 6,455 |
| hi60 (P80) | 389 | 357 | 366 | 369 | 5,492 | 5,849 | 6,215 | 6,584 |
| hi70 (P85) | 420 | 391 | 404 | 411 | 5,523 | 5,914 | 6,318 | 6,729 |
| hi80 (P90) | 459 | 434 | 453 | 466 | 5,562 | 5,996 | 6,449 | 6,915 |
| hi90 (P95) | 508 | 491 | 521 | 545 | 5,611 | 6,102 | 6,623 | 7,168 |

Worked examples: P05 at +1 deaths = 301.77 × e^(0.220 × −1.6449) = 301.77 × e^(−0.361878) =
301.77 × 0.696368 = 210.1 → **210**. P95 at +4 deaths = 246.55 × e^(0.392 × 1.6449) + 75 =
246.55 × e^(0.644801) + 75 = 246.55 × 1.905608 + 75 = 469.9 + 75 = 544.9 → **545**. P75 at +2 deaths =
261.00 × e^(0.283 × 0.6745) + 11 = 261.00 × e^(0.190884) + 11 = 261.00 × 1.210327 + 11 = 315.9 + 11 =
326.9 → **327**. Cumulative check at the median: 5103 + 302 = 5,405; +261 = 5,666; +255 = 5,921;
+247 = **6,168** ✓. Cumulative check at P05: 5103 + 210 = 5,313; +164 = 5,477; +146 = 5,623;
+129 = **5,752** ✓. Cumulative check at P95: 5103 + 508 = 5,611; +491 = 6,102; +521 = 6,623;
+545 = **7,168** ✓.

The implied increment death:case ratio band at +4 runs **0.454 (P05, 129/284)** to **0.670 (P95,
545/813)**, against this outbreak's realised weekly range of 0.447–0.561; the top of the band exceeds
the realised maximum **only because of the reconciliation add-on** (without it, P95 at +4 would be
470/813 = 0.578, just above the realised maximum). That is the intended behaviour: the top of the
death band is a reporting event, not an epidemiological one.

**How the width changes across horizons, and why.** On the **weekly-new case increment** the 90 %
width as a share of the median runs 325/575 = **56.5 %**, 379/501 = **75.6 %**, 462/493 = **93.7 %**,
529/481 = **110.0 %** — against last run's 60.2 / 82.8 / 102.8 / 121.6 %, i.e. narrower at every
horizon by 4–12 points, for the measured reasons above. Width still grows ~1.9× from +1 to +4, driven
by trend uncertainty compounding with the horizon.
On the **cumulative cases**, the 90 % width is 325 → 704 → 1,166 → **1,695**, i.e. 1,695/12,517 =
**13.5 %** at +4 (against 14.8 % last run).
On **deaths new** the 90 % width is 298 → 327 → 375 → **416**, and on **cumulative deaths**
298 → 625 → 1,000 → **1,416** (**23.0 %** of the +4 median, against 19.9 % last run) — the only
quantity that widened, and it widened entirely because of the add-on.

**Asymmetry.** At +4, cases: median 12,517, lo90 11,846 (−671), hi90 13,541 (+1,024) — a **1.5:1
upside skew** on the cumulative, arising purely from the lognormal in levels plus the fact that a
cumulative series cannot fall. On deaths the skew is **2.4:1** (−416 / +1,000) because of the add-on.
As in previous runs, **no separate one-sided add-on is applied to cases**.

**Implied cumulative crude CFR at +4 by path:** 5752/11846 = **48.56 %**; 5971/12207 = **48.91 %**;
6168/12517 = **49.28 %**; 6455/12885 = **50.10 %**; 7168/13541 = **52.94 %**. The upper paths bracket
the **51.6 %** that Bastille Post quoted on the harmonised figures — an independent consistency check
on the add-on's size. **Increment** CFRs over the four weeks: 649/1,379 = **47.1 %** (P05),
1,065/2,050 = **52.0 %** (P50), 2,065/3,074 = **67.2 %** (P95). Only the P05 path stays inside the
in-repo historical BDBV **25–51 %** band; the median exceeds it by 1 point and the P95 path is a
reporting artefact rather than an epidemiological CFR. This is a deliberate consequence of anchoring
on this outbreak's own realised ratios rather than on the historical band.

## 5. What changed from the prior run, and why

1. **The anchor advances a week to Saturday 2026-10-31 (10,467 / 5,103)**; `new` at +1 is again an
   **8-day bridge** (1–8 Nov), `days_from_anchor` = 8 / 15 / 22 / 29.
2. **A fifth consecutive flat-to-slightly-rising case period.** Per-day rates 66.1 → 69.4 → 72.6 →
   **71.9**. The level moves **484 → 497/week (69.1 → 71.0/day)** and the central four-week geometric
   g moves **0.983 → 0.992**.
3. **The ensemble flipped up**: median 0.9965 → **1.0405**, geometric mean 0.9953 → **1.0241**, with
   dispersion falling 0.0481 → **0.0417**. The median path is deliberately set well below the
   ensemble (+1 factor 1.012 against 1.040).
4. **The discriminating diagnostic reversed sign.** Samples/day 506.0 → **444.9 (−13.2 %)**; positivity
   14.62 % → **16.06 % (+9.9 % relative)**. On a constant denominator the reported count *rose*
   ~5 %/week, where last week it fell ~11 %. This is why the median no longer fades as fast.
5. **The provincial composition split cleanly for the first time**: Ituri **0.905** (two-week 0.931,
   on 11 % less sampling and flat positivity — a denominator effect), North Kivu **1.184** (two-week
   1.160, on 16 % less sampling and a 31 % relative positivity jump — genuine transmission). The
   national plateau is the arithmetic cancellation of the two.
6. **The death ratio reverted to its pooled value** (0.550 → 0.521 against 21-/28-day pooled 0.515)
   and the ratio path is lowered slightly, **0.530 → 0.515** becoming **0.525 → 0.513**. Ituri's
   0.630 unwound to 0.549 as last run predicted; North Kivu's edged up to 0.526.
7. **Intervals narrowed on cases at every horizon** (σ 0.180/0.245/0.300/0.350 →
   **0.170/0.225/0.275/0.320**; ρ 0.055–0.076 → **0.050–0.072**) on measured grounds: realised weekly
   log-SD 0.167 → **0.133**, ensemble dispersion 0.0481 → **0.0417**, three exact third-party
   reproductions rather than two, and both of last run's +1 calls landing at ≈ P53–P58.
8. **A new, explicitly separated one-sided death add-on of up to +300** (§4i) for the documented,
   published-then-withdrawn Ituri reconciliation. This is the single most consequential new modelling
   choice this run.
9. **New qualitative shocks carried as width, not median:** the MSF Elikya ETC closure on 31 October,
   the "response has ended" rumour in Bunia on 30 October, the Beni laboratory's RNA-extraction kit
   shortage on 31 October, 13 of 52 Bas-Uélé discharges without biological confirmation, and North
   Kivu managing 145–188 patients outside its Ebola structures at 87–90 % occupancy.
10. **One new data pathology, carried openly** (§1a(i)): 28 October, CSV 81 against sitrep narrative,
    provincial split and laboratory tally all giving 78. I use 81.

## 6. Assumptions and where the data were too thin

1. **Reported ≠ true.** Africa CDC puts the true epidemic at ~3× reported and the IHR Emergency
   Committee at 3–4×. §4c argues detection deteriorated in volume terms this week (−13 % sampling,
   contact follow-up down, community death share up to 66.8 %) while the reported count stayed flat.
   This forecasts the *reported confirmed* series only, and says nothing about curve-shape change in
   true incidence, spillover, or under-ascertainment.
2. **The anchor is the processed CSV's own last row**, sourced from the INSP sitrep fallback
   (SitRep N°170) and corroborated by three independent third-party reproductions of nearby dates
   (§1a(v)). No PDF in this repo has `downloaded_report: true`, so every INSP value here is a parse or
   a narrative quotation, not a read of the source document.
3. **The 10-30 death blank is treated as a withdrawn reconciliation, not as missing data** (§1a(ii)).
   The implied un-harmonised value (5,058) is used nowhere in the level; it is quoted only to show that
   10-29 → 10-31 is internally consistent at ~38 deaths/day.
4. **10-07 and 10-08 remain blank in the CSV** but, unlike last run, are **not needed anywhere**: every
   rolling-window value in §4a and every block boundary in §4d/§4e is a present CSV cell.
5. **One disagreement with the series is carried openly** (§1a(i)): 28 October, CSV 81 against sitrep
   narrative/provincial split/laboratory all giving 78. I use 81, as the spec requires.
6. **CFR mechanism.** Deaths are modelled off same-window cases at 0.525–0.513, not off a lagged
   infection-fatality logic, because 66.8 % of confirmed deaths here are post-mortem community
   confirmations for which death and case confirmation coincide.
7. **The reconciliation add-on is a judgement, not a measurement.** The repo documents the amount
   (+314) and the mechanism but not the probability or timing of re-application. I assume ~30 % over
   four weeks with uniform timing and implement it smoothly (§4i); the implementation is conservative
   in the P70–P90 band relative to the explicit mixture, which is stated rather than corrected. If the
   reconciliation is re-applied in full inside the window, the realised cumulative deaths will sit near
   my hi80–hi90; if it is abandoned, near my median.
8. **Vaccine and therapeutics are in the lower intervals, not the median.** Coverage is
   frontline-worker targeted and small relative to targets (Beni 1,000 of a 7,105 sub-target;
   Bas-Uélé 1,785 of 13,202; Ituri 1,613; Haut-Uélé at a standstill); the in-repo position is that
   WHO regards ERVEBO as licensed for Zaire ebolavirus only and that efficacy against Bundibugyo in
   humans is unknown, with the Ituri studies research-scale. All contribute to P05–P25 at +3/+4 only.
9. **North Kivu's 19 October restrictions enter the median only at +1…+3**, on the
   generation-interval argument, and only as part of the 0.996/0.985/0.974 fade. The repo records the
   measures and their economic effects qualitatively but nothing quantifies adherence or effect.
10. **The strikes, the unpaid September providers, the MSF CTE closure, the rumour wave and the
    attacks are carried as width, not as a median adjustment.** No source quantifies the share of
    case-finding they remove.
11. **Mobility used qualitatively only.** The mirror is unchanged since 2026-07-27 for a fourteenth
    week; its only outbreak-overlapping layers end 2026-06-08. No mobility number enters a DRC-only
    count forecast.
12. **Too thin for a defensible separate forecast:** province-level series as standalone forecasts
    (Haut-Uélé had 24 cases and Tshopo 15 in the base block, and Tshopo's 3.5× ratio had to be capped);
    the suspected series (`national_cumulative_suspected_deaths` stops 2026-07-11,
    `national_cumulative_suspected_cases` 2026-08-04); the provincial community/in-care death split for
    the small provinces (the 2-death residual in §1a(iv)); any spatial metapopulation forecast, for the
    mobility reasons above; and **1 and 2 November**, which are in the past but have no reported value
    anywhere in this repository and are therefore forecast rather than observed.
13. **Uganda, France, Germany, Kenya and Nigeria are not forecast here.** Uganda is `ended`; the others
    are exported/medevac records (the Nigerian index case and spouse were evacuated to Switzerland on
    26 October). Cross-border risk belongs to the spillover forecast.

## 7. Self-check

* **Ordering** `lo90 ≤ lo80 ≤ … ≤ lo10 ≤ median ≤ hi10 ≤ … ≤ hi90` holds on all 16 rows (each case row
  is monotone in the single latent draw z by construction; each death row adds a non-negative,
  non-decreasing-in-p add-on, so monotonicity survives — verified value by value against the tables in
  §4h and §4i); all values are **non-negative integers**.
* **`new` covers the bridging interval at +1 and 7 days at +2…+4** — the anchor 2026-10-31 is a
  Saturday, so the +1 window (1–8 Nov) is **8 days**; +2 (9–15 Nov), +3 (16–22 Nov) and +4
  (23–29 Nov) are 7 days each; `days_from_anchor` = **8 / 15 / 22 / 29**.
* **Cumulative ≥ anchor everywhere** (minimum 10,902 ≥ 10,467 cases and 5,313 ≥ 5,103 deaths) and
  **non-decreasing across horizons** at every quantile (e.g. lo90 cases 10,902 → 11,248 → 11,562 →
  11,846; hi90 deaths 5,611 → 6,102 → 6,623 → 7,168).
* **`+1` cumulative = anchor + `+1` new at every quantile.** Worked: 10467+435 = 10902;
  10467+513 = 10980; 10467+575 = 11042; 10467+645 = 11112; 10467+760 = 11227; 5103+210 = 5313;
  5103+260 = 5363; 5103+302 = 5405; 5103+361 = 5464; 5103+508 = 5611. And
  `cumulative = anchor + Σ new` holds at every quantile at every horizon: e.g. median cases
  10467+575 = 11042, +501 = 11543, +493 = 12036, +481 = 12517; hi90 cases 10467+760 = 11227,
  +725 = 11952, +776 = 12728, +813 = 13541; lo90 deaths 5103+210 = 5313, +164 = 5477, +146 = 5623,
  +129 = 5752; median deaths 5103+302 = 5405, +261 = 5666, +255 = 5921, +247 = 6168; hi50 deaths
  5103+361 = 5464, +327 = 5791, +332 = 6123, +332 = 6455.
* **Interval widths increase with horizon.** Cases cumulative 90 % width **325 → 704 → 1,166 →
  1,695**; 50 % width **132 → 285 → 469 → 678**. Cases *new* 90 %: 325 → 379 → 462 → 529; 50 %:
  132 → 153 → 184 → 209. Deaths cumulative 90 %: **298 → 625 → 1,000 → 1,416**; 50 %: 101 → 212 →
  341 → 484. Deaths *new* 90 %: 298 → 327 → 375 → 416; 50 %: 101 → 111 → 129 → 143.
* **16 rows** (2 metrics × 2 types × 4 horizons), `country` = DRC on every row; header matches the
  required schema exactly:
  `forecast_date,anchor_date,days_from_anchor,country,metric,type,horizon,horizon_date,lo90,lo80,lo70,lo60,lo50,lo40,lo30,lo20,lo10,median,hi10,hi20,hi30,hi40,hi50,hi60,hi70,hi80,hi90`.
* **Benchmarks.** Implied Rt (US CDC average interval between cases 10–16 d, mid-point 13 d, from the
  four-week weekly factors of §4h): P05 ≈ **0.77**, P25 ≈ **0.89**, **P50 1.02 at +1 then 0.97**,
  P75 ≈ **1.09**, P95 ≈ **1.26** — the centre at ~1 as a plateau requires, the bottom inside the 2007
  Uganda BDBV post-intervention credible interval (0.17–1.15), the top below the 2007 pre-control Rt
  of 1.55 and far below the US CDC R0 of 2.51. Implied cumulative crude CFR at +4: 48.56 / 48.91 /
  49.28 / 50.10 / 52.94 % against the observed 48.753 %, with the upper paths bracketing the 51.6 %
  quoted on the harmonised figures. Both case tails are reachable within the observed national
  laboratory throughput of ~445 samples/day (P95 ≈ 26.1 % positivity, P05 ≈ 9.1 %).
* Every figure above traces to one of the files listed in §1; the daily chain, the provincial splits,
  the community/intra-CTE death splits and the laboratory positives are each reconciled in §1a; no
  current-outbreak figure is carried from memory or from outside this repository. All arithmetic in
  this file was done by hand; no code was run.
