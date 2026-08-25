# Four-week numbers forecast — 2026 Bundibugyo (BDBV) outbreak, DR Congo (+ Uganda, closed)

**forecast_date:** 2026-08-25 (from run context; no clock available)
**Output:** `/home/user/Ebola-Forecast-Claude-all-data/forecasts/numbers/2026-08-25.csv`
**Prior companions:** `reasoning/2026-08-18_numbers-forecast.md`, `2026-08-11_…`, `2026-08-04_…`,
`2026-07-28_…` — used as priors and scored in §2, not copied.

**The central assumption changes again this run: last week's "re-acceleration" is retracted in
favour of a plateau that is beginning to bend down.** Cases, deaths, laboratory positivity and bed
occupancy all fell together in the week to 22 August, on flat-to-rising test volume — the first time
in this outbreak that the easing signals have been mutually corroborating rather than confounded by
testing. No turning point is *imposed*: the median is a flat-then-gently-declining path, not a
decline, and the upper tail stays wide.

**Basis:** reported **laboratory-confirmed** cases and **confirmed** deaths only. Suspected/probable
excluded (WHO carries Uganda as 21 cases / 3 deaths including one probable; I forecast the confirmed
20 / 2, consistent with Africa CDC and the Uganda MoH dashboard).
`national_cumulative_suspected_deaths` still stops at 2026-07-11 in the repo
(`DRC_numerical_data_daily_metadata.json`), so a suspected-series forecast remains undefensible.

---

## 1. Sources actually read this run

| File | What I took from it |
|---|---|
| `data/processed/DRC_numerical_data_daily.csv` | DRC daily cumulative confirmed cases/deaths/recoveries, 2026-05-14 → **2026-08-22**. Rows 08-18, 08-21 and 08-22 have columns **shifted/mislabelled** (see §1a-ii); the 08-06 row is corrupt and 08-05 blank (carried forward from prior runs) |
| `data/processed/DRC_numerical_data_daily_metadata.json` | Provenance (INSP sitreps via INRB-UMIE/BDBV2026-Data GitHub CSVs). GitHub CSVs run to **2026-08-20** (5375 / 2557 / 1167). `insp_fallback` for **2026-08-22** = SitRep **N°100** (`https://insp.cd/sitrep-n0100-mvebdb-22-08-2026/`, `downloaded_report: false`), grid parse returning only two indicators. `insp_gap_fallbacks` for 08-16 (N°094), 08-18 (N°096), 08-21 (N°099), 08-22 (N°100), each with `grid_indicators_found` listing only cases + recovered — and each with values transposed |
| `data/spread-summaries/spread_summary.json` | Day-by-day INSP/WHO/Africa CDC narrative to **22 August**; DRC record `status: "active"`, `last_confirmed_case_date 2026-08-22`. Quotes every INSP sitrep N°093–N°100 by reporting day with full cumulative cases, deaths and printed CFR; per-day provincial new-case splits for all of 16–22 Aug; **Viadana (Bas-Uélé) newly affected 18 Aug → 56 HZ**; **Mutwanga (North Kivu) newly affected 21 Aug → 57 HZ**. Contains **WHO weekly external situation report 14 (data as of 16 Aug)**. Uganda record `status: "ended"`, `last_confirmed_case_date 2026-06-21`, newest Uganda entry still Africa CDC brief **No. 83 (8 Aug)** |
| `data/npi-summaries/npi_summary.json` | Provincial **samples analysed and positives, daily, to 22 August**; national/provincial **alert cascade to 22 Aug**; **bed capacity, occupancy, saturation, absconding, food-support gaps to 22 Aug** |
| `data/web_research/effectiveness_summary.json` | Contact follow-up: govt X post **20 Aug = 85.5 %** (with 5,375 / 1,167 / 2,557 / 737 in isolation / CFR 47.6 %, an exact match to INSP N°098); AP/Canadian Press **21 Aug: tracing at only 16 % of expected contacts, <10 % of cases from known contacts**; Al Jazeera 24 Aug says tracing improved from 30 % (June) to >85 %; Radio Okapi **19 Aug: WHO deploying 100 additional epidemiologists and 500 community health agents**, Tedros saying the epidemic is evolving faster than response teams; AP/PBS 20 Aug: "spreading faster than it can be tracked" |
| `data/web_research/other_findings_summary.json` | **First Ervebo consignment landed Kinshasa 21 Aug** (16,250 vs 16,520 dose discrepancy; 50,120 expected 21–24 Aug; first instalment of 70,000, Gavi-financed); WHO true burden 2–4× reported |
| `data/web_research/acceptance_summary.json` | **Renewed attack wave 17–19 Aug across three provinces**: machete attack on a swabbing team in Butembo (17 Aug), Ugandan Red Cross convoy attacked in Ituri (17 Aug, two ambulances stoned), two burial volunteers injured in Haut-Uélé (18 Aug), three volunteers attacked in Beni (19 Aug), team wounded and vehicles vandalised at Mungamba, Irumu (19 Aug), **two ambulances burned at Aru** near the Uganda border. RFI 24 Aug: nine Red Cross volunteers injured |
| `data/web_research/flexible_summary.json` | US CDC R0 **2.51** (IQI 2.27–2.82) and the 22 Aug 2026 scenario spreads; **WHO stochastic SEIRD central ≈ 8,210 cases by September 2026** (low ~870, high >66,000), Uganda 12-week importation probability **94.2 %**; "detection ceiling" preprint (Rt 1.28 on 7 Jul; resolved-case CFR 67.3 %); BDBV historical CFR band **25–51 %**; **second IHR Emergency Committee met 18 Aug, PHEIC maintained, recommendations published 24 Aug** |
| `data/pharma-summaries/pharma_summary.json` | INSP N°099 confirms the Minister received **16,520 Ervebo doses at N'djili on 21 Aug**, of 50,120 expected |
| `data/context-summaries/context_summary.json` | Late detection, PHEIC 17 May, funeral/wake amplification, mining and cross-border mobility |
| `data/raw/bdbv2026_mobility_data/README_bdbv2026_mobility_data.md` | Manifest `checked_at` **2026-07-27T00:18:32Z** — **unchanged for a fourth week**; IDP matrices end 2025-12-22; March Flowminder in/outflow files byte-identical (directionally unusable); short-trip origin rows repeat one cohort profile |
| `data/raw/bdbv2026_mobility_data/data/cross-border-movements/processed/cross_border__poe_passengers__static.csv` | Mean weekly passengers into Uganda by DRC border health zone — **used numerically in §7 only**, and materially this week because Mutwanga entered the affected list |
| `data/processed/uganda/numerical_data_uganda_cases.csv` | Uganda daily new/cumulative confirmed, 2026-05-15 → **2026-07-28**; 0 new on all 37 days from 22 June to 28 July |
| `data/processed/uganda/numerical_data_uganda_numerical_values.csv` | Uganda snapshots 21 and 28 July, identical on every field **except `total_persons_tested`, now 3,525 on the 28 July row** (2,482 when read last week) |
| `data/processed/uganda/numerical_data_uganda_metadata.json` | `dashboard_as_of_date 2026-07-28`, **"Updated 28 days ago"** (21 last week), `latest_total_persons_tested 3525` |

### 1a. Reconciling disagreeing in-repo sources

**(i) The anchor is directly attested and the whole anchor week closes arithmetically.**
The spread summary quotes each INSP sitrep by reporting day:
N°093 → 15 Aug (4,945 / 2,325, CFR 47.0 %), N°094 → 16 Aug (5,021 / 2,378, 47.4 %),
N°095 → 17 Aug (5,105 / 2,420, 47.4 %), N°096 → 18 Aug (5,208 / 2,476, 47.5 %),
N°097 → 19 Aug (5,290 / 2,516, 47.6 %), N°098 → 20 Aug (5,375 / 2,557, 47.6 %),
N°099 → 21 Aug (5,458 / 2,606, 47.7 %), **N°100 → 22 Aug (5,514 / 2,642, CFR 47.9 %)**.
Printed-CFR check on every one: 2378/5021 = 47.36 ✓, 2420/5105 = 47.40 ✓, 2476/5208 = 47.54 ✓,
2516/5290 = 47.56 ✓, 2557/5375 = 47.57 ✓, 2606/5458 = 47.75 ✓, **2642/5514 = 47.91 ✓**.
Independent corroboration: WHO SitRep 14 gives 5,021 / 2,378 for 16 Aug; Africa CDC brief No. 91
gives the same; the DRC Ministry of Communication's 20 August X situation point gives 5,375 / 2,557 /
1,167 / 737 in isolation / CFR 47.6 %, matching INSP N°098 field for field.

**(ii) Column shifts in the CSV for 08-18, 08-21 and 08-22.** The CSV reads
`2026-08-18, 5208, (blank), 2476`; `2026-08-21, 2606, (blank), 5458`; `2026-08-22, 2642, (blank), 1200`.
Recoveries were 1,091 on 17 Aug and 1,152 on 19 Aug, so 2,476 cannot be a recovery figure — and
2,420 → **2,476** → 2,516 is the exact deaths interpolant. For 08-21 the cases column carries 2,606
and the recovered column 5,458: deaths went 2,557 → **2,606** and cases 5,375 → **5,458**, so the two
are simply swapped. For 08-22 the cases column carries **2,642** (deaths: 2,606 → 2,642) and the
recovered column **1,200** (recoveries: 1,167 on 20 Aug → 1,200), leaving the 22 August *case* total
absent from the CSV entirely. **It is supplied by INSP N°100 via the spread summary: 5,514**, and is
confirmed by the printed CFR 47.9 % (2642/5514 = 47.91 %). The metadata's `grid_indicators_found`
for these rows lists only two indicators each, which is exactly how the parser mislabels them.

**(iii) Daily chain, 15 → 22 August, closes to the unit.**
Cases 4945 +76 = 5021 +84 = 5105 +103 = 5208 +82 = 5290 +85 = 5375 +83 = 5458 +56 = **5514**.
Sum of daily increments 569 = 5514 − 4945 ✓.
Deaths 2325 +53 = 2378 +42 = 2420 +56 = 2476 +40 = 2516 +41 = 2557 +49 = 2606 +36 = **2642**.
Sum 317 = 2642 − 2325 ✓.
Provincial splits for the same seven days: Ituri 63+52+82+56+63+62+35 = **413**;
North Kivu 11+26+12+18+17+18+16 = **118**; Haut-Uélé 1+6+8+7+5+3+4 = **34**; Tshopo 1; Bas-Uélé 1.
Sum 567, **+1** for the Tshopo harmonisation of 19 Aug (province 14 → 15) **+1** for the Haut-Uélé
data-correction case of 22 Aug = **569** ✓. **No interpolation is used anywhere in the anchor week.**

**(iv) Notification vs cumulative-difference.** INSP printed 81 new on 19 Aug (cumulative +82, the
extra being the Tshopo retrospective case) and 55 new on 22 Aug (cumulative +56, the extra being the
Haut-Uélé reconciliation case). Every other day matches exactly. I use **cumulative differences**
throughout; the two discrepancies are +1 each and are documented reconciliations, not backlog dumps.

**(v) Contested qualitative sources.** Contact tracing is reported in flatly contradictory terms in
the same week: the DRC government says 85.5 % follow-up on 20 Aug and Al Jazeera says ">85 %, up
from 30 % in June" on 24 Aug, while AP/Canadian Press says **16 % of expected contacts and <10 % of
cases from known contacts** on 21 Aug. These measure different denominators (listed contacts followed
vs expected contacts identified) and no source reconciles them. I take the case-origin measure as the
one tied to transmission control, so this stays a **not-working** signal and widens the upper tail
rather than moving the median.

## 2. Scoring the prior (2026-08-18 run, +1 horizon = 2026-08-23)

The prior's +1 target (23 Aug) is not observed; 22 Aug is. Adding one day at the observed last-4-day
rate (224 cases and 126 deaths over 20–22 Aug → 74.7 cases, 42.0 deaths/day) gives
≈ **5,589 cases / ≈2,684 deaths** for 23 August.

| Quantity (23 Aug) | Prior median | lo50–hi50 | lo90–hi90 | Implied observed | Verdict |
|---|---|---|---|---|---|
| DRC cases cumulative | 5,735 | 5,605–5,845 | 5,465–6,095 | ≈5,589 | **just below lo50**, inside 90 % |
| DRC deaths cumulative | 2,755 | 2,670–2,840 | 2,585–3,040 | ≈2,684 | inside 50 %, low half |
| Uganda cases / deaths | 20 / 2 | 20 / 2 | 20–23 / 2–3 | 20 / 2 | median exact |

The prior median was ~2.6 % high at +1. It assumed g = 1.07/week; the data delivered ≈ 0.87. The
four-round record is now unambiguous:

| Run | Central weekly g assumed | What the next week delivered | Error direction |
|---|---|---|---|
| 2026-07-28 | strongly rising | slower | 1.39× **high** |
| 2026-08-04 | falling | rising | **low** |
| 2026-08-11 | 0.97 (plateau) | 1.19 | **low** |
| 2026-08-18 | 1.07 | 0.87 | **high** |

**Every miss came from trusting the most recent single week.** The correction this run is to centre
on the multi-week log-linear fit (§4a), which currently reads ≈ +2.8 %/week, blended toward the
mechanistically corroborated easing of the last week (§4c) — landing on a **flat median** rather than
either extreme. Bands are held wide at the far horizons for the same reason.

## 3. Frame

* **Weekly reporting week-ending = Sunday. Re-verified.** 2024-01-01 was a Monday; 2024 is a leap
  year (366 d) → 2025-01-01 Wednesday; 2025 = 365 d → **2026-01-01 Thursday**. Day-of-year of
  2026-08-30 = 31+28+31+30+31+30+31+30 = 242; (242−1) mod 7 = 241 mod 7 = 3; Thursday + 3 =
  **Sunday** ✓. Same remainder 3 for 09-06 (doy 249), 09-13 (256) and 09-20 (263) ✓.
  forecast_date 2026-08-25 is doy 237; (237−1) mod 7 = 5 → **Tuesday**. Anchor 2026-08-22 is doy 234;
  (234−1) mod 7 = 233 mod 7 = 2 → **Saturday**. WHO SitReps 11/12/14 carry data "as of" 26 July,
  2 August and 16 August — the first two Sundays, the third a Sunday, consistent.
* **Horizons** (the next four Sunday week-endings on/after 2026-08-25): **+1 = 2026-08-30,
  +2 = 2026-09-06, +3 = 2026-09-13, +4 = 2026-09-20.** 2026-08-23 is a Sunday but falls *before*
  forecast_date and is not a horizon. Because the DRC anchor is a Saturday, the **+1 increment spans
  8 days**; +2…+4 are clean 7-day steps. `+0` = anchor_date, so cumulative = anchor + running sum of
  weekly-new by construction, **at every percentile**.
* **Affected countries with active/ongoing transmission: DRC only.** Uganda's Ministry of Health
  declared its outbreak over on **28 July 2026**; WHO SitRep 12 records the full 42 days elapsed since
  the last case of 21 June; Africa CDC briefs No. 74–**83 (8 Aug)** retain 20 / 2 "only as historical
  cumulative totals … not included in DRC operational indicators". Uganda is *closed*, not
  contained-but-not-closed. I still emit its 16 rows for continuity with the four prior runs and
  because border pressure rose materially this week (§7) — but explicitly as a **closed-episode /
  reintroduction** forecast: median frozen at the historical cumulative, non-zero upper tail only.
  Excluded entirely: France, Germany and the unnamed European medevac destination (single
  exported/medevac cases, no in-country chain). South Kivu, Haut-Uélé, Tshopo and Bas-Uélé are real
  DRC transmission settings but INSP counts the Haut-Uélé/Tshopo importations under Nia-Nia to avoid
  double counting, so they have no independent series and sit inside the national total.
* **Anchors**
  * **DRC — `anchor_date 2026-08-22`: 5,514 confirmed cases, 2,642 confirmed deaths** (INSP SitRep
    N°100; crude CFR **47.91 %** = the 47.9 % printed; 1,200 recoveries; 57 of 151 health zones in
    6 provinces). `days_from_anchor` **8 / 15 / 22 / 29**.
  * **Uganda — `anchor_date 2026-07-28`: 20 confirmed cases, 2 confirmed deaths** (MoH dashboard
    as-of 2026-07-28; metadata "Updated **28 days ago**", so the dashboard has not refreshed since
    ~28 July). Africa CDC brief No. 83 (8 Aug) independently confirms 20 / 2; the hazard clock in §7
    runs from that last corroborated zero. `days_from_anchor` **33 / 40 / 47 / 54**.

## 4. DRC — the arithmetic

### 4a. Weekly-new confirmed (cumulative differences)

**Non-overlapping 7-day windows ending on the anchor:**

| Window | Cases | cases/day | Deaths | deaths/day | death:case |
|---|---|---|---|---|---|
| 26 Jul – 1 Aug | 3748−3200 = **548** | 78.3 | 1657−1405 = **252** | 36.0 | 0.460 |
| 2 Aug – 8 Aug | 4294−3748 = **546** | 78.0 | 1960−1657 = **303** | 43.3 | 0.555 |
| 9 Aug – 15 Aug | 4945−4294 = **651** | 93.0 | 2325−1960 = **365** | 52.1 | 0.561 |
| **16 Aug – 22 Aug** | 5514−4945 = **569** | **81.3** | 2642−2325 = **317** | **45.3** | **0.557** |

Week-on-week ratios: cases 0.996, 1.192, **0.874**; deaths 1.202, 1.205, **0.868**.
Three-week geometric growth, cases: (569/548)^(1/3) = 1.0383^(1/3) = e^(0.03758/3) = **1.0126/week**.
Deaths: (317/252)^(1/3) = 1.2579^(1/3) = e^(0.22951/3) = **1.0795/week**.

**Sunday week-endings:** 460 (07-19) → 567 adj (07-26) → 540 (08-02) → 579 (08-09) → **640 (08-16)**
→ 493 in 6 of 7 days to 22 Aug (82.2/day) → **≈573 estimated for w/e 08-23**.
Checks: 5021−4381 = 640 ✓; 5514−5021 = 493 ✓.

**Log-linear fits (the number I centre on).**
On the four Sunday weeks 540, 579, 640, 573: ln y = 6.2916, 6.3613, 6.4615, 6.3509; ȳ = 6.36633;
Σ(x−x̄)(y−ȳ) = 0.11210 + 0.00252 + 0.04759 − 0.02315 = 0.13906; Σ(x−x̄)² = 5;
slope = 0.027812 → **g = e^0.0278 = 1.0282/week**; fitted level at week 4 = e^(6.36633+0.041718) =
**606**.
On the four 7-day windows 548, 546, 651, 569: ln y = 6.30628, 6.30262, 6.47851, 6.34388; ȳ = 6.35782;
Σ = 0.07731 + 0.02760 + 0.06035 − 0.02091 = 0.14435; slope = 0.028870 → **g = 1.0293/week**;
fitted level = e^(6.35782+0.043305) = **601**.

**Independent WHO check.** SitRep 14 (data to 16 Aug) reports **1,759 cases and 941 deaths in the
21 days 27 Jul – 16 Aug, +7.4 % on cases and +2.7 % on deaths versus the preceding 21 days.**
Weekly-equivalent: cases (1.074)^(1/3) = **1.0241/week**; deaths (1.027)^(1/3) = **1.0089/week**.
(The preceding 21-day block contained the 22 July reconciliation of +272 cases / +174 deaths; net of
it the comparison would be 1759/1366 = 1.288 over three weeks = 1.088/week, which is why I read the
21-day statistic as a *lower* bound on the deceleration, not an upper one.)

**Four framings — Sunday-week fit 1.028, rolling-window fit 1.029, WHO 21-day cases 1.024, WHO 21-day
deaths 1.009 — agree that growth has decayed from ~+9 %/week a fortnight ago to roughly +1 to +3 %/week,
i.e. a plateau at ≈570–610 confirmed cases/week. The re-acceleration read of the 2026-08-18 run is dead.**

### 4b. Right-truncation on the last day — quantified, not assumed

Four-day blocks (finer, less lumpy): 8–11 Aug 85+87+68+117 = 357 (**89.3**/day); 12–15 Aug
99+62+116+102 = 379 (**94.8**); 16–19 Aug 76+84+103+82 = 345 (**86.3**); 20–22 Aug 85+83+56 = 224
(**74.7**).

Day-of-week means over the last three weeks: Sun 72.3, Mon 74.7, Tue 106.3, Wed 87.0, Thu 71.3,
Fri 96.0, Sat 81.0. **22 August (56) is a Saturday against a Saturday mean of 81.0** (85 on 8 Aug,
102 on 15 Aug) — a ~31 % shortfall.

Three independent indicators are simultaneously depressed on 22 August:
* Ituri samples analysed **173**, against 389 on 21 Aug and a 16–21 Aug mean of **306.7** (−44 %);
* national alerts **1,164**, against 1,656 on 21 Aug and a 16–21 Aug mean of **1,691** (−31 %);
* validated suspected cases **212**, against 345 and a 16–21 Aug mean of **347** (−39 %).

Yet Ituri's positivity on 22 Aug (**20.2 %**) was *higher* than on 21 Aug (15.9 %). At the 16–21 Aug
mean volume and the day's own positivity Ituri would have yielded 0.202 × 306.7 = **62** cases, not
35 — a shortfall of ~27. **Volume-adjusted, the week 16–22 Aug is ≈ 569 + 27 = 596**, ratio to the
preceding week 596/651 = **0.916**. That figure — not the raw 569 — is what I carry forward, and it
sits squarely on the two log-linear fits (601, 606).

### 4c. Is the fall real, or a testing/reporting artifact? (the discriminating test)

**Ituri (83.6 % of cumulative cases; 72.6 % of the anchor week's confirmations):**

| Window | Samples | New-case positives | Samples/day | Positivity |
|---|---|---|---|---|
| 12 – 15 Aug (4 d) | 249+284+336+288 = **1,157** | 67+41+85+89 = **282** | 289.3 | **24.4 %** |
| 16 – 22 Aug (7 d) | 248+287+307+265+344+389+173 = **2,013** | 63+52+82+56+63+62+35 = **413** | 287.6 | **20.5 %** |
| 16 – 21 Aug (6 d, ex-truncation) | **1,840** | **378** | **306.7** | **20.5 %** |

**National:**

| Window | Samples | Positives | Samples/day | Positivity |
|---|---|---|---|---|
| 6 – 11 Aug | 360+326+400+405+376+516 = **2,383** | 67+89+85+87+78+118 = **524** | 397.2 | **22.0 %** |
| 16 – 22 Aug | 404+~499+425+422+477+517+327 = **3,071** | 76+84+103+81+85+83+55 = **567** | 438.7 | **18.5 %** |

(16 Aug = 404 samples / 76 positive / 18.8 % is printed independently by WHO SitRep 14 ✓. The 17 Aug
Haut-Uélé sample count is not given; ~12 assumed, affecting the national total by 0.4 %.)

**Testing volume rose (Ituri +6.0 % ex-truncation; national +10.4 %) while positivity fell
(Ituri −16 %; national −16 %).** A widening denominator dilutes positivity, so a fall in positivity
*on a widening denominator* cannot be produced by ascertainment contraction — the only mechanisms
left are lower true incidence or a shift toward lower-yield testing. This is the mirror image of the
2026-08-18 run's finding (volume +15.7 % *and* positivity 25.7 → 27.6 %), and it is why the direction
flips this week.

**The detection-ceiling diagnostic does not fire.** The preprint's signature of saturated detection is
*flat cases with a rising death:case ratio*. This week cases and deaths fell together (−12.6 %,
−13.2 %) and the same-week ratio is **flat**: 0.555, 0.561, **0.557** on the last three 7-day windows.

**Second leg — occupancy is falling against a near-constant bed count.** Ituri 545/991 = **55.0 %**
(14 Aug) → **447/965 = 46.3 %** (18 Aug). Installed capacity kept expanding through the week: a new
60-bed building at the Mongbwalu ETC opened 16 Aug; Haut-Uélé went from 84 to **130 beds** on 18 Aug
(52 beds allocated at Wamba and Isiro GRHs plus a fitted-out pavilion).

**Third leg — the alert pipeline held while confirmations fell.** Alerts 9–15 Aug
1426+1605+1542+1531+1679+1699+1730 = **11,212**; 16–22 Aug 1067+1654+1840+1904+1588+1656+1164 =
**10,873** (−3.0 %). Validated suspected cases 2,396 → **2,279** (−4.9 %). Confirmations fell 12.6 %
against a 3–5 % fall in the surveillance funnel — so the drop is not a surveillance collapse.

**Fourth leg — community-death share is easing.** Community deaths confirmed by post-mortem swab as a
share of the day's confirmed deaths: 12–15 Aug 28/53, 14/30, 38/58, 33/33 = 113/174 = **64.9 %**;
16–22 Aug 30+29+35+23+18+27+23 = 185 of 317 = **58.4 %**. More decedents are being found inside the
system rather than only in the community.

**Counter-evidence that stops me imposing a turning point.**
1. **Geographic expansion has not stopped: two more health zones this week.** Viadana (Bas-Uélé)
   18 Aug → 56 HZ; **Mutwanga (North Kivu) 21 Aug → 57 HZ**. Bas-Uélé now has 2/11 zones.
2. **North Kivu is not easing.** 116 cases (9–15 Aug) → **118** (16–22 Aug), and its laboratory
   positivity *rose* from ~6.0–7.6 % (15–16 Aug) to **11.4–15.8 %** (17–22 Aug). Ituri's share of
   cumulative cases fell 84.8 % → **83.6 %**, i.e. the epidemic is redistributing, not just shrinking.
3. **Haut-Uélé runs 23–53 % positivity on tiny volumes** (8–30 samples/day), transmitted no data on
   19 Aug, and had confirmed-case beds at Wamba 400 % and Isiro 216 % on 17 Aug (still 120 %/140 % on
   22 Aug). Its 34 cases this week are almost certainly an undercount.
4. **Renewed violence, 17–19 Aug, in three provinces**: swab team machetted in Butembo, Red Cross
   convoy attacked in Ituri, volunteers injured in Haut-Uélé and Beni, health-zone vehicles vandalised
   at Mungamba, **two ambulances burned at Aru**; nine volunteers injured in total (RFI, 24 Aug).
5. **Care is degrading at the margin**: 14 patients absconded on 21 Aug (10 at Sota for lack of food);
   25 patients across five ETCs received no food support on 22 Aug; four ambulances out of order
   (Bambu, Bunia, Mongbwalu, Nizi); Nizi, Bambu, Kilo, Logo and Kigonze still saturated.
6. **WHO SitRep 14 states explicitly that transmission "has not entered a clear declining phase"**,
   that the risk of further geographic spread within the country is very high, and (Radio Okapi,
   19 Aug) that the epidemic is evolving faster than the response teams.
7. **Every documented revision in this series has been upward, never downward** (+85 on 28 May, DHIS2
   cleaning 17 Jun, +77 on 5 Jul, +272 on 22 Jul, +11 NK deaths 27 Jul, +1 on 15 Aug, +1 Tshopo
   19 Aug, +1 Haut-Uélé 22 Aug).

### 4d. Central path for cases

Level entering the window: **r₀ ≈ 585 cases/week ≈ 83.6/day** — above the raw last week (569,
depressed by the 22 Aug truncation), below the two log-linear fits (601, 606, pulled up by the
elevated 9–15 Aug week), and just below the volume-adjusted 596.

Central weekly growth **1.00 at +1, then 0.98, 0.97, 0.96** — a plateau that begins to bend down.
*Why 1.00 and not +2.8 %:* positivity is down on rising volume, occupancy is down on constant beds,
deaths are down 13 %, and the alert funnel held — four corroborating easing signals where last week
there were none. *Why 1.00 and not −12.6 %:* one week is exactly what has burned the last four runs;
two new health zones opened; North Kivu is flat-to-up with rising positivity; violence resumed; and
the 22 Aug print is demonstrably truncated. *Why the gentle 0.98 → 0.96 decay:* capacity keeps
expanding (Mongbwalu +60 beds, Haut-Uélé 84 → 130), **100 additional epidemiologists and 500 community
health agents deployed from 19 Aug**, the US$30.5 m injection is now three weeks old and acting, and
the first 16,520 Ervebo doses landed 21 Aug. **No turning point is imposed; the median never turns
sharply.**

| Horizon | days | mean daily rate | increment | implied weekly g |
|---|---|---|---|---|
| +1 (to 30 Aug) | 8 | 83.6 | **670** | 1.00 |
| +2 (to 06 Sep) | 7 | 82.1 | **575** | 0.98 |
| +3 (to 13 Sep) | 7 | 79.3 | **555** | 0.97 |
| +4 (to 20 Sep) | 7 | 76.4 | **535** | 0.96 |

(+1 arithmetic: 83.6 × 8 = 668.8 → **670**. +2: 585 × 0.98 = 573.3 → **575**. +3: 573.3 × 0.97 =
556.1 → **555**. +4: 556.1 × 0.96 = 533.9 → **535**.)

Cumulative: 5514 + 670 = **6,184**; +575 = **6,759**; +555 = **7,314**; +535 = **7,849**.

**Benchmark checks.** (a) The WHO stochastic SEIRD *central* scenario is **≈8,210 cases by September
2026**; my median at 20 September is 7,849, and extrapolating two further weeks at ~525/week gives
~8,900 by early October — within ~10 % of the WHO central for end-September, and its low (~870) and
high (>66,000) scenarios bracket P05 and P95 comfortably. (b) Implied growth r = ln(1.00)/7 = 0 at
+1 and ln(0.96)/7 = −0.00583/day at +4; with a BDBV generation time of ~14 days that is **Rt ≈ 1.00
at +1 and e^(−0.0816) ≈ 0.92 at +4**, against the preprint's reconstructed 1.28 on 7 July and R0
2.51 — a coherent continued fall in Rt under an intensifying response, and short of a declared
decline. (c) My +1 median maps, at WHO's 2–4× under-ascertainment, to 12,400–24,700 *true* cases —
still between US CDC's 70 %-isolation and 20 %-isolation branching scenarios, which is where the
operational evidence (<10 % of cases from known contacts; 16 % of expected contacts traced) puts it.

### 4e. Deaths and CFR

Same-week new deaths / new cases on the non-overlapping 7-day windows: 0.460, **0.555, 0.561, 0.557**
— the last three are remarkably stable (mean **0.5577**). On Sunday weeks: 0.500 (08-02), 0.525
(08-09), 0.573 (08-16).

Crude cumulative CFR: 44.05 % (26 Jul) → 44.90 % (2 Aug) → 45.90 % (9 Aug) → **47.36 %** (16 Aug,
2378/5021) → **47.91 %** (22 Aug, 2642/5514). Step-ups **+0.85, +1.00, +1.46 pp/week, then +0.55 pp
in 6 days (≈ +0.64 pp/week)** — clearly decelerating.
Resolved-case CFR: 2642/(2642+1200) = **68.77 %** (22 Aug), against 69.09 % (15 Aug) and 69.86 %
(11 Aug) — slowly falling. Recoveries 1,040 → **1,200** = 160 in 7 days (22.9/day).

Central same-week ratio **0.550, 0.545, 0.540, 0.535** — just below the observed 0.557, easing very
gently because (i) beds are up and occupancy down (55.0 % → 46.3 %), (ii) the community-death share
fell 64.9 % → 58.4 %, (iii) 100 epidemiologists and 500 CHWs arrive inside the window. It stays far
above the historical BDBV 25–51 % band because these reported confirmations remain **death-enriched by
post-mortem swabbing** (185 of the week's 317 confirmed deaths were community deaths confirmed by
swab), and it is held from falling faster by absconding patients, food-support gaps, four broken
ambulances and the renewed attack wave.

* +1: 0.550 × 670 = 368.5 → **370**; cumulative **3,012**
* +2: 0.545 × 575 = 313.4 → **315**; cumulative **3,327**
* +3: 0.540 × 555 = 299.7 → **300**; cumulative **3,627**
* +4: 0.535 × 535 = 286.2 → **285**; cumulative **3,912**

Implied crude cumulative CFR: **48.71 %, 49.22 %, 49.59 %, 49.84 %** — step-ups from 47.91 % of
+0.80, +0.51, +0.37, +0.25 pp, continuing the observed deceleration (+1.46 → +0.64 pp) and bounded far
below the 68.77 % resolved-case figure. Implied deaths/day at +1 = 370/8 = **46.3**, against 45.3
observed over 16–22 Aug ✓.

### 4f. Intervals (coherent percentile paths)

Each percentile is a **single internally consistent scenario path**, so `cumulative = anchor + Σ new`
holds exactly at every percentile, not only at the median.

| Path | +1 increment (8 d, cases/day) | weekly g (+2…+4) | death:case | Scenario |
|---|---|---|---|---|
| **P05** | 420 (52.5) | 0.80, 0.78, 0.75 | 0.52→0.44 | The easing is real *and* accelerates as the Ervebo ring campaign, the 100 epidemiologists and the 500 CHWs bite; simultaneously the 17–19 Aug attack wave generalises (nine volunteers injured, ambulances burned at Aru, Haut-Uélé already non-reporting on 19 Aug) and suppresses confirmations |
| **P25** | 570 (71.3) | 0.93, 0.91, 0.90 | 0.535→0.505 | Modest continued decline: Ituri keeps easing at the observed pace, North Kivu and Haut-Uélé flatten rather than grow |
| **P50** | 670 (83.6) | 0.98, 0.97, 0.96 | 0.550→0.535 | Plateau bending gently down (§4d) |
| **P75** | 770 (96.3) | 1.03, 1.04, 1.04 | 0.57→0.59 | The multi-week +2.8 %/week trend reasserts and the last week proves to have been a reporting dip; Mutwanga, Viadana and Haut-Uélé (58 % contact coverage) open up while Ituri merely flattens |
| **P95** | 1,000 (125.0) | ~1.10–1.15 plus dumps | 0.62→0.65 | Re-acceleration along the Beni–Mutwanga/Kasindi and Niania–Kisangani/Isiro–Buta corridors **plus harmonisation dumps**. Sized on precedent: the 22 July dump was 272 cases = 8.5 % of the then-cumulative; 8.5 % of 5,514 ≈ 470, split ~250 into +1 and ~200 into +3 |

**Case increments and cumulatives**
P05 420 / 295 / 230 / 175 → 5,934 / 6,229 / 6,459 / 6,634
P25 570 / 465 / 425 / 385 → 6,084 / 6,549 / 6,974 / 7,359
P50 670 / 575 / 555 / 535 → 6,184 / 6,759 / 7,314 / 7,849
P75 770 / 695 / 725 / 755 → 6,284 / 6,979 / 7,704 / 8,459
P95 1,000 / 1,100 / 1,250 / 1,400 → 6,514 / 7,614 / 8,864 / 10,264

**Death increments and cumulatives**
P05 220 / 150 / 110 / 80 → 2,862 / 3,012 / 3,122 / 3,202
P25 305 / 245 / 220 / 195 → 2,947 / 3,192 / 3,412 / 3,607
P50 370 / 315 / 300 / 285 → 3,012 / 3,327 / 3,627 / 3,912
P75 440 / 405 / 420 / 445 → 3,082 / 3,487 / 3,907 / 4,352
P95 620 / 695 / 800 / 910 → 3,262 / 3,957 / 4,757 / 5,667

**Asymmetry is deliberate and remains wide.** At +4, cases: median 7,849, lo90 6,634 (−1,215),
hi90 10,264 (+2,415) — a 2.0:1 upside skew. The bands are held at roughly last week's width (90 %
cumulative-case width 3,630 at +4 vs 3,880 last run, from a base 12 % higher) despite a fresher and
fully attested anchor, because (i) the direction question is genuinely open for the first time —
four corroborating easing signals against seven documented counter-signals, (ii) the last four runs
mis-called the direction in alternating directions, (iii) two large opposite-signed operational shocks
are live (Ervebo + 100 epidemiologists + 500 CHWs versus a three-province attack wave and ETC
degradation), and (iv) every revision in this series has pushed up, never down. Reporting
*suppression* is real but bounded — a cumulative series cannot fall.

**Implied cumulative crude CFR at +4 by path:** 3202/6634 = **48.27 %**; 3607/7359 = **49.01 %**;
3912/7849 = **49.84 %**; 4352/8459 = **51.45 %**; 5667/10264 = **55.21 %**. All lie between the
observed crude 47.91 % and the 68.77 % resolved-case figure. **Increment** CFRs over the four weeks:
560/1120 = **50.0 %** (P05), 965/1845 = **52.3 %** (P25), 1270/2335 = **54.4 %** (P50),
1710/2945 = **58.1 %** (P75), 3025/4750 = **63.7 %** (P95). P05 sits inside the historical BDBV
25–51 % band; P25 and above exceed it, defensible only because the *observed* same-week ratio has run
0.555–0.561 for three consecutive weeks in this post-mortem-enriched reported series. The P50
increment CFR (54.4 %) is **below** the last fortnight's observed 682/1220 = **55.9 %**.

## 5. What changed from the prior run, and why

1. **The re-acceleration is retracted; the median is now a plateau bending gently down.** 7-day
   windows 548 → 546 → 651 → **569**; Sunday weeks 540 → 579 → 640 → ~573; 4-day blocks 89.3 → 94.8
   → 86.3 → 74.7/day. Log-linear growth over four weeks is now **+2.8 %/week** (was +9.0 %), and WHO's
   own 21-day comparison gives **+2.4 %/week on cases and +0.9 % on deaths**. Central g goes from
   1.07 → 1.04 to **1.00 → 0.96**; the +4 case median falls from 8,040 (13 Sep) to 7,849 (20 Sep),
   i.e. ~9 % lower on a horizon one week further out.
2. **The epicentre is easing, and this time the lab agrees.** Last week's key evidence for growth was
   Ituri positivity *rising* on rising volume. It has reversed: samples 289.3 → 306.7/day (ex the
   truncated 22nd) while positivity fell **24.4 % → 20.5 %**; nationally 397 → 439 samples/day with
   positivity **22.0 % → 18.5 %**. Occupancy fell 55.0 % → 46.3 % against a constant bed count.
3. **Deaths turned with cases, and the ratio is flat.** 252 → 303 → 365 → **317** per 7 days; the
   same-week death:case ratio 0.555, 0.561, **0.557**. Because the ratio is flat rather than rising,
   the detection-ceiling explanation for the fall does not apply. The CFR path is trimmed from
   0.545→0.53 to **0.550→0.535** (essentially unchanged in level, now on a smaller base).
4. **Geographic expansion continued at the same rate as last week** — Viadana (Bas-Uélé) 18 Aug and
   **Mutwanga (North Kivu) 21 Aug**, two new health zones, taking the total to 57 of 151. North Kivu's
   weekly count was flat (116 → 118) with positivity *up* from ~6–7.6 % to 11.4–15.8 %. This is the
   single strongest reason the median plateaus rather than declines.
5. **The operational picture split again, differently.** New on the response side: 16,520 Ervebo doses
   landed 21 Aug (of 50,120 expected 21–24 Aug, first instalment of 70,000, Gavi-financed);
   100 epidemiologists and 500 CHWs deployed from 19 Aug; Haut-Uélé beds 84 → 130; Mongbwalu +60 beds.
   New on the risk side: a three-province attack wave 17–19 Aug with nine Red Cross volunteers injured
   and ambulances burned at Aru; patients absconding for lack of food; four ambulances out of order;
   AP reporting tracing at 16 % of expected contacts and <10 % of cases from known contacts.
6. **A one-day truncation is quantified rather than assumed.** 22 August is depressed ~31–44 % on
   samples, alerts and validations simultaneously while Ituri positivity *rose*, implying ~27 missing
   confirmations. The week is carried forward as ~596, not 569.

## 6. Assumptions and where the data were too thin

1. **Reported ≠ true.** WHO puts true burden at 2–4× reported. This forecasts the *reported confirmed*
   series only. It says nothing about curve-shape change in true incidence, spillover, or
   under-ascertainment.
2. **The anchor is directly attested** (INSP N°100, 22 Aug, 5,514 / 2,642, CFR 47.9 % ✓) but the
   22 August *case* total is **absent from the processed CSV** and is taken from the spread summary's
   quotation of that sitrep. If that quotation is wrong, the whole level shifts. It is cross-checked
   three ways: the printed CFR reproduces to 0.01 pp; the daily provincial splits sum to the increment
   including both documented +1 reconciliations; and the 08-21 value (5,458) reconciles with the
   GitHub CSV's last clean row (5,375 on 08-20).
3. **Three column-shifted CSV rows** (08-18, 08-21, 08-22) are resolved against the printed CFRs and
   the surrounding series (§1a-ii). No PDF in this repo has `downloaded_report: true`, so every INSP
   value here is a parse or a narrative quotation, not a read of the source document.
4. **No harmonisation dump is reported in 16–22 August** — only two documented +1 single-case
   reconciliations (Tshopo 19 Aug, Haut-Uélé 22 Aug). This week's fall is therefore treated as signal,
   not as the absence of a prior week's dump.
5. **The Sunday 23 August value is estimated (~80), not observed.** It affects only the Sunday-week
   growth statistic in §4a, not any forecast row. Using the plain 6-day rate instead gives a slightly
   *weaker* growth read.
6. **CFR mechanism.** Deaths are modelled off same-window cases at 0.535–0.550, not off a lagged
   infection-fatality logic, because BDBV confirmations here are largely post-mortem (58.4 % of the
   week's confirmed deaths). If the capacity expansion keeps pulling deaths inside ETCs the ratio
   falls faster than assumed and deaths land near lo50; if the attack wave and food-support failures
   push more deaths back into the community, deaths land near hi50.
7. **Ervebo is in the intervals, not the median.** rVSV-ZEBOV (Ervebo) is licensed against *Zaire*
   ebolavirus; cross-protection against Bundibugyo is not established, and only 16,520 of 50,120
   expected doses had landed in Kinshasa by 22 August, with distribution to Ituri not yet reported.
   Even under a best case (ring vaccination from late August, ~10 days to protection) the effect on
   *reported confirmed cases* by 20 September is marginal. It contributes to the P05 path only.
8. **Mobility used qualitatively, with one numerical exception.** The mirror is unchanged since
   2026-07-27 for a fourth week: IDP matrices end 2025-12-22; the March Flowminder inflow/outflow files
   are byte-identical (directionally unusable); short-trip origin rows repeat one cohort-level profile.
   Only the static Uganda point-of-entry vector is used numerically, in §7 — and it matters this week
   because Mutwanga entered the affected list.
9. **Too thin for a defensible separate forecast:** province-level series (Haut-Uélé, Tshopo and
   Bas-Uélé cases are attached to Nia-Nia/Ituri and are not independent; Haut-Uélé's 8–30 samples/day
   at 23–53 % positivity is an undercount of unknown size); the suspected series
   (`national_cumulative_suspected_deaths` stops 2026-07-11); and any spatial metapopulation forecast,
   for the mobility reasons above.
10. **France/Germany/the unnamed medevac destination are not forecast:** single exported or medevac
    cases in recovered or isolated responders, no in-country chain.

## 7. Uganda — closed episode, reintroduction tail only

Evidence: 20 confirmed cases and 2 confirmed deaths since 15 May; **last confirmed case 21 June**;
0 new cases on every one of the 37 days from 22 June to 28 July in the daily series; the 21 and
28 July snapshots identical on every field (0 admissions, 0 active contacts, 821/831 contacts through
21-day follow-up, 18 recoveries, 5,465 travellers screened). **Uganda MoH declared the outbreak over
on 28 July 2026**; WHO SitRep 12 (data 2 Aug) records the full 42 days elapsed; Africa CDC briefs
No. 74–**83 (to 8 Aug)** retain 20 / 2 as historical totals only. The dashboard metadata now reads
"Updated **28 days ago**" — no Uganda situation report arrived this week, so the last corroborated
zero remains **8 August** and the hazard clock runs from there.

**One new Uganda datum did arrive:** `total_persons_tested` on the 28 July snapshot row has been
refreshed from 2,482 to **3,525** — 1,043 more people tested with the confirmed count still at 20, so
positivity falls from 0.81 % to **20/3,525 = 0.57 %**.

* **Median 0 new cases and 0 new deaths at every horizon; cumulative frozen at 20 / 2.** These rows
  forecast a *reported reintroduction*, not continuing transmission.
* **Reintroduction pressure rose materially this week, and it is traceable.** INSP N°099 records
  **Mutwanga (North Kivu) as newly affected on 21 August** — the 57th health zone. Mutwanga hosts the
  **Mpondwe** point of entry, which `cross_border__poe_passengers__static.csv` puts at **7,326 mean
  weekly passengers** into Uganda, the second-busiest crossing in the file after Kamango/Busunga
  (9,158). Before 21 August Mutwanga was not on the affected list; confirmed transmission is now
  sitting on one of the two busiest Uganda land corridors in the repo. Adding the Ituri-side crossings
  in affected zones — Mahagi/Goli 4,150, Aru/Vurra 3,964, Ariwara/Odramacaku 3,137, Boga/Ntoroko
  1,846 — plus Kamango/Busunga 9,158 gives **29,581 weekly crossings out of affected health zones**.
  Two ambulances were burned at **Aru** (Vurra PoE) around 19 August, degrading control there.
  North Kivu is also the one province not easing (116 → 118 cases; positivity 6–7.6 % → 11.4–15.8 %).
* **Against that:** DRC national incidence is flat-to-easing; Uganda has now gone **62 days**
  (21 June → 22 August) with zero confirmed cases while DRC grew from ~1,050 to 5,514; positivity fell
  to 0.57 % on 1,043 extra tests; all 831 contacts closed; mobile labs at Bwera and Arua; a formal end
  declaration; and 97.4 % traveller screening at the Ituri/NK points of entry.
* **Hazard arithmetic.** WHO's stochastic SEIRD gives Uganda a 94.2 % importation probability over
  12 weeks → λ = ln(1/0.058)/12 = 2.8473/12 = 0.2373/week → 1 − e^(−4×0.2373) = **61 %** over four
  weeks. I discount that against Uganda's actual record, but **raise the working hazard from ~10 % to
  ~12 %/week** of a *reported* confirmed case, specifically because of Mutwanga/Mpondwe and the Aru
  degradation. Consistency check: at 12 %/week, P(0 in 62 days) = 0.88^(62/7) = e^(−0.12783×8.857) =
  e^(−1.1322) = **0.32** — a 62-day zero run is unsurprising but not comfortable, which is the right
  calibration. Measured from 8 August, with d = 22, 29, 36, 43 days to the four horizons:
  P(0) = 0.88^(d/7) = **0.669, 0.589, 0.518, 0.456** → P(≥1) = **33.1 %, 41.1 %, 48.2 %, 54.4 %**.
* Therefore **lo90 = lo50 = median = 0** at every horizon (P(0) ≥ 0.456 > 0.25 throughout).
  **hi50 (75th percentile of the cumulative count)** uses a cluster-size distribution
  P(1|≥1) ≈ 0.4, P(2|≥1) ≈ 0.25, P(3|≥1) ≈ 0.15, P(4|≥1) ≈ 0.08 — small clusters dominate because
  Uganda now has border screening, mobile labs at Bwera/Arua and a rehearsed response, unlike the
  unrecognised Kampala hospital chain of May.
  +1: P(X ≤ 1) = 0.669 + 0.331×0.4 = **0.801** ≥ 0.75 → hi50 = 1.
  +2: P(X ≤ 1) = 0.589 + 0.411×0.4 = **0.753** ≥ 0.75 → hi50 = 1 (marginal, documented).
  +3: P(X ≤ 1) = 0.711 < 0.75; P(X ≤ 2) = 0.711 + 0.482×0.25 = **0.832** → hi50 = 2.
  +4: P(X ≤ 1) = 0.674; P(X ≤ 2) = 0.674 + 0.544×0.25 = **0.810** → hi50 = 2.
  The P75 path is therefore cumulative **20 → 21, 21, 22, 22** → new **1, 0, 1, 0**.
* **hi50 deaths stays 0 / cumulative 2** throughout: P(≥1 death by +4) ≈ 0.544 × ~0.45 ≈ **24.5 %**
  < 25 %. Marginal, and documented as such.
* **P95 path.** At +1, P(X ≤ 3) = 0.669 + 0.331×0.80 = 0.934 < 0.95 while P(X ≤ 4) = 0.669 +
  0.331×0.88 = **0.960** ≥ 0.95 → hi90 = 4 at +1. The coherent path is an importation in the +1 window
  with onward transmission damped well below Uganda's own May–June chain (which ran 20 cases in
  5 weeks ≈ 4/week, largest single day 6 on 2 June): new cases **4, 4, 4, 5** → cumulative
  **24, 28, 32, 37**. New deaths **1, 1, 1, 2** → cumulative **3, 4, 5, 7**; implied CFR on the
  4-week increment 5/17 = **29.4 %**, inside the historical BDBV 25–51 % band. Deaths are deliberately
  *not* set at the conditional 95th percentile of the 95th-percentile case path, which would compound
  two tails.

## 8. Self-check

* Ordering `lo90 ≤ lo50 ≤ median ≤ hi50 ≤ hi90` holds on all 32 rows; all values are **non-negative
  integers**.
* **Intervals widen with horizon.** DRC cases cumulative 90 % width: **580 → 1,385 → 2,405 → 3,630**;
  50 % width **200 → 430 → 730 → 1,100**. DRC cases *new* 90 %: 580 → 805 → 1,020 → 1,225; 50 %:
  200 → 230 → 300 → 370. DRC deaths cumulative 90 %: **400 → 945 → 1,635 → 2,465**; 50 %: 135 → 295 →
  495 → 745. DRC deaths *new* 90 %: 400 → 545 → 690 → 830; 50 %: 135 → 160 → 200 → 250. Uganda
  cumulative 90 % width: cases 4 → 8 → 12 → 17; deaths 1 → 2 → 3 → 5; 50 % width on cumulative cases
  1 → 1 → 2 → 2 (non-decreasing). *Exception noted:* Uganda **new**-case 50 % widths run 1, 0, 1, 0
  because the hi50 path is a coherent integer path that adds one case at +1 and one at +3; the band
  that matters (cumulative) is monotone.
* **Cumulative ≥ anchor everywhere** (DRC minimum 5,934 ≥ 5,514 cases and 2,862 ≥ 2,642 deaths;
  Uganda 20 / 2), and **cumulative = anchor + Σ new at every percentile**. Worked examples:
  DRC median cases 5514+670 = 6184, +575 = 6759, +555 = 7314, +535 = 7849; DRC hi90 deaths
  2642+620 = 3262, +695 = 3957, +800 = 4757, +910 = 5667; DRC lo90 cases 5514+420 = 5934, +295 = 6229,
  +230 = 6459, +175 = 6634; DRC hi50 cases 5514+770 = 6284, +695 = 6979, +725 = 7704, +755 = 8459;
  Uganda hi90 cases 20+4 = 24, +4 = 28, +4 = 32, +5 = 37; Uganda hi50 cases 20+1 = 21, +0 = 21,
  +1 = 22, +0 = 22.
* **Implied cumulative CFR at +4 by path:** 48.27 / 49.01 / 49.84 / 51.45 / 55.21 % — all inside the
  band set by the observed crude **47.91 %** and the resolved-case **68.77 %**. Increment CFRs
  50.0–63.7 %, with P05 inside the historical BDBV 25–51 % band and P25 upward above it for the
  post-mortem-enrichment reason in §4e — and the P50 increment CFR (54.4 %) is **below** the last
  fortnight's *observed* 55.9 %.
* **16 rows per country** (2 metrics × 2 types × 4 horizons), **32 rows** total; header matches the
  2026-08-18 schema exactly: `forecast_date,anchor_date,days_from_anchor,country,metric,type,horizon,horizon_date,median,lo50,hi50,lo90,hi90`.
* Every figure above traces to one of the files listed in §1; the three column-shifted rows and the
  one CSV-absent case total are itemised in §1a with their primary-source citations, and no figure is
  carried from memory or from outside this repository.
