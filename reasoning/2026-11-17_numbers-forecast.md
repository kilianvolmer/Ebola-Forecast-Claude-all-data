# Four-week reported-numbers forecast — 2026 Bundibugyo (BDBV) outbreak, DR Congo

**forecast_date:** 2026-11-17 (pipeline runtime contract)
**Information cutoff:** 2026-11-17T00:00:00Z — only material committed in this repository at that time
**Output:** `/home/user/Ebola-Forecast-Claude-all-data/forecasts/numbers/2026-11-17.csv` (16 rows, DRC only)
**Prior (not copied; scored in §2):** `reasoning/2026-11-10_numbers-forecast.md` + `forecasts/numbers/2026-11-10.csv`.
No `prior_forecasts/` mount this run.

**Headline — the turn I called last week did not continue in the reported count. Confirmed cases went
453 → 456 (a flat two-week shelf at ~455/week), confirmed deaths went 220 → 245 (up 11.4 %), and the
whole of the "decline" is now visible only in positivity, which fell 13.71 % → 10.41 % on a sampling
denominator that rose ~25.6 % (460.7 → 578.4 samples/day).** The provincial composition flipped:
Ituri **202 → 244 (+20.8 %)**, North Kivu **218 → 163 (−25.2 %)**, the small provinces **33 → 49
(+48.5 %)**, and a new health zone (**Watsa, Haut-Uélé**) was declared affected on 11 November, taking
the national count off its three-week plateau to **68 of 178**. North Kivu's fall is confounded by a
documented surveillance loss — the Beni-territory attack at Cantine-Aloya (three health facilities
burned, **>1,000 contacts lost to follow-up, three confirmed cases untraceable**) plus a new CTE
providers' strike at Butembo and Katwa. I therefore **raise the median path** (four-week geometric
weekly factor **0.955 → 0.970**, level 458 → **455 cases/week**), **raise the death-ratio path
0.500→0.494 to 0.525→0.516**, **widen σ at +2…+4** (ensemble dispersion doubled, 0.0571 → **0.1167**,
because the testing-adjusted estimator (0.755) and the short-window/structural estimators
(1.07–1.20) now point in opposite directions), and **cut the Ituri death-reconciliation add-on from
+200 to +60** because ordinary reporting has now absorbed nearly all of the 314-death gap.

**Basis:** reported **laboratory-confirmed** cases and **confirmed** deaths only
(`national_cumulative_confirmed_cases`, `national_cumulative_confirmed_deaths`). Suspected/probable
excluded: `national_cumulative_suspected_deaths` still stops at **2026-07-11** and
`national_cumulative_suspected_cases` at **2026-08-04** (`DRC_numerical_data_daily_metadata.json`),
so no suspected-series forecast is defensible.

**Scope.** This forecasts reported *counts* for DRC only. It is **not** a forecast of curve-shape
change, of spillover, or of under-ascertainment.

---

## 1. Sources actually read this run

| File | What I took from it |
|---|---|
| `data/processed/DRC_numerical_data_daily.csv` | DRC daily cumulative confirmed cases / deaths / recoveries / suspected-in-isolation, now to **2026-11-14**. New rows since last run: 11-08 **10990/5354/2951/966**, 11-09 **11042/5387/2990/651**, 11-10 **11114/5433/3031/981**, 11-11 **11197/5471/3045/1676**, 11-12 **11254/5505/3054/1538**, 11-13 **11316/5532/3069/1055**, 11-14 **11376/5568/3083/1681**. No blank cells in the new week, no negative daily step, no retrospective revision of any earlier November cell |
| `data/processed/DRC_numerical_data_daily_metadata.json` | Provenance (INSP sitreps via the INRB-UMIE/BDBV2026-Data GitHub CSVs). GitHub CSV `latest_date` **2026-11-14**, `latest_value` **11376 cases / 5568 deaths / 3083 recoveries / 1681 suspected in isolation**. `insp_fallback` **2026-11-14** = SitRep **N°184** (`SitRep_N184_14-11-2026_VF.pdf`), `values: {}` (grid indicators found for all four confirmed/recovered/isolation columns), `downloaded_report: false`. **No new `github_parser_conflicts` this run** — the last logged conflict is still 2026-11-06. Suspected series still frozen at 2026-08-04 / 2026-07-11 |
| `data/spread-summaries/spread_summary.json` | Day-by-day INSP narrative to **2026-11-14** (`last_confirmed_case_date 2026-11-14`, status `active`). SitReps **N°178–N°184** quoted with national new confirmed cases, provincial splits and community/intra-CTE death splits (§1a(i)–(iii)). **A new health zone — Watsa, in Haut-Uélé — was declared affected on 11 November, taking the national count from 67 to 68 of 178 (38.2 %)**, the first change in three weeks; it then held at 68 to 14 November |
| `data/npi-summaries/npi_summary.json` | **National samples analysed with positives, by day**: 8 Nov **614/70 (11.4 %)**, 9 Nov **557/52 (9.3 %)**, 12 Nov **602/57 (9.5 %)**, 13 Nov **485/62 (12.8 %)**, 14 Nov **634/60 (9.5 %)**; **no laboratory line exists for 10 or 11 November**. Also: the Tshopo laboratory in pre-stock-out of diesel and stock-out of buffer reagent (8 Nov); **Nord-Ubangi's Yakoma laboratory non-operational, blocking 51 pending samples, with no sample taken at all in the province on 14 November**; 118 of North Kivu's 250 samples of 14 November still being processed; alert volumes 4,157 (10 Nov), 4,429 (11 Nov), 2,390 (12 Nov), 4,384 (13 Nov), 4,108 (14 Nov) at 99–100 % verified; ring-opening in North Kivu 2/17, 2/—, 12/31, 7/21, 8/30 over 10–14 Nov |
| `data/context-summaries/context_summary.json` | National contact follow-up: **79.x % (8 Nov, 30,444/38,453) → 79.x % (9 Nov, 27,012/33,900) → 85.5 % (10 Nov, 31,528/36,863) → 80.x % (11 Nov, 31,255/38,645) → 82.6 % (12 Nov, 30,557/36,990) → 83.8 % (13 Nov, 28,356/33,828) → 83.1 % (14 Nov, 21,492/25,864)** — a partial recovery from last week's 75.4 % trough, but on a **contact denominator that collapsed from 38,645 to 25,864 in three days**. Ituri bed census **364 (9 Nov) → 376 (10 Nov) → 413 (12 Nov) → 419 (13 Nov)** — *rising*, reversing last week's fall from 401 to 343. North Kivu 554 → **482** hospitalised on 14 Nov with **153 patients managed outside the CTE/CT**. Burial performance in Ituri fell to **59 % with 20 % swabbing failures** on 13–14 Nov; Tshopo completed 1 of 14 and then 0 of 10 burial alerts, attributed to non-execution of a provincial decree |
| `data/pharma-summaries/pharma_summary.json` | **Vaccination continued to scale.** North Kivu: **2,266 (5 Nov) → 2,795 (12 Nov) → 3,061 (13 Nov) → 3,352 (14 Nov)**, of whom 3,235 front-line providers and 117 contacts, across Beni, Oicha, Mabalako, Kalunguta and Mutwanga. Ituri: **3,023 → 3,346 (9 Nov) → 3,368**, with Ervebo front-line vaccination continuing with MSF support. Haut-Uélé received 50 units of blood product from Kinshasa (11 Nov). Research-scale programmes continuing in Ituri (TUMAINI / Partners / EBO-PEP / Oracle / EBOPALU) and in Tshopo (cumulative cases given an experimental treatment 679 → 696 → **709**; post-exposure prophylaxis 612 → 614). **Ituri blood stock-out persisting** with 32–38 critical patients; Kasenyi CTE providers still on strike; a new CTE launched at Mambasa (12 Nov) |
| `data/web_research/{other_findings,effectiveness,acceptance,flexible}_summary.json` | **Refreshed this run** (`date_accessed` **2026-11-17**, newest `date_published` **2026-11-16**). New, material: (a) **Outlook India (16 Nov) gives 11,376 confirmed infections and 5,568 deaths as of 14 November across 68 health zones in eight provinces** — an exact external reproduction of the anchor; Al Jazeera (11 Nov) / Africanews (12 Nov) gave 11,042 / 5,387, matching the CSV's 9 November row; Al Jazeera (15 Nov) and L'Economiste Maghrebin (16 Nov) gave ">11,200 / >5,500". (b) **The Beni-territory attack at Cantine-Aloya**: 66 civilians killed including three health workers, three health facilities looted and burned, **more than 1,000 listed contacts cannot be found and three confirmed cases have no known whereabouts** (WHO DG via Radio Okapi 12 Nov, Actualite.cd 14–15 Nov, Xinhua 13 Nov, L'Economiste 16 Nov); a Beni CTE attacked 6 Nov and three Mabalako health centres burned 5–6 Nov; a Lolwa (Ituri) health centre set on fire on Sunday 8 Nov. (c) **WHO has verified 81 attacks on health structures in six months** (Africa CDC counts 31 security incidents on a different basis). (d) **Africa CDC (15 Nov): the outbreak is "still not under control" after six months.** (e) **WHO emergency programme director (16 Nov): Mongbwalu, Nyankunde, Nizi, Rwampara and Butembo "brought under control", transmission still high in Bunia though new cases declining, "progress real but fragile", with up to 500 new cases still reported weekly.** (f) Response incident manager (12 Nov): testing capacity now "more than two dozen laboratories handling 500 to 600 samples a day", ~2,000 beds across 109 centres; **Tshopo said to have gone >42 days without a case** — which disagrees with the in-repo INSP series (§1a(iv)). (g) MSF (12 Nov): unpaid/untrained responders, idle ambulances; **in Beni health zone nearly three-quarters of patients reportedly acquired infection in a health facility**. (h) New strike at Butembo and Katwa CTEs over two months' arrears (15 Nov); Health Minister tells the National Assembly (11 Nov) strikes are slowing the response and the state will pay responders directly. (i) Standing context retained: historical BDBV CFR **25–51 %**; 2007 Uganda BDBV Rt **1.55 (1.02–2.36)** pre-control, **0.50 (0.17–1.15)** post; US CDC **R0 2.51** and **average interval between cases 10–16 days**; Africa CDC ~3× under-ascertainment (IHR EC 3–4×); WHO's position that ERVEBO is licensed for Zaire ebolavirus only and that protection against Bundibugyo in humans is unknown |
| `data/processed/README_bdbv2026_mobility_data.md` + `data/raw/bdbv2026_mobility_data/manifest.json` | Manifest `checked_at` **2026-07-27T00:18:32Z**; snapshot unchanged for a sixteenth week; only outbreak-overlapping layers end 2026-06-08. Used qualitatively only; **no mobility number enters a DRC-only count forecast** |

*Safety note.* Laboratory lines are used only as **population-level surveillance denominators** (how
many samples were analysed, what share were positive) and as a statement that a facility was or was
not operational. No sampling, handling, assay, treatment or trial-protocol detail from any source is
used, restated or reconstructed here, and none is needed for a count forecast.

### 1a. Reconciling the sources

**(i) The daily case chain closes exactly on all seven days — the cleanest week of the outbreak.**
SitReps N°178–N°184 give national new confirmed cases of **70 (8 Nov), 52 (9), 72 (10), 83 (11),
57 (12), 62 (13), 60 (14)**. The CSV's daily differences are **70, 52, 72, 83, 57, 62, 60** —
identical on every day. Sum 70+52 = 122; +72 = 194; +83 = 277; +57 = 334; +62 = 396; +60 = **456**
= 11376 − 10920 ✓. No `github_parser_conflict` was logged for any day of this window.

**(ii) The death chain closes exactly too.** National confirmed deaths: 8 Nov **31** (22 community
post-mortem + 9 in treatment centres), 9 Nov **33** (19+14), 10 Nov **46** (30+16), 11 Nov **38**
(28+10), 12 Nov **34** (19+15), 13 Nov **27** (14+13), 14 Nov **36** (14+22). CSV steps: 31, 33, 46,
38, 34, 27, 36 — identical. Sum 31+33 = 64; +46 = 110; +38 = 148; +34 = 182; +27 = 209; +36 = **245**
= 5568 − 5323 ✓. Community total 22+19+30+28+19+14+14 = **146**; intra-CTE 9+14+16+10+15+13+22 =
**99**; 146+99 = 245 ✓. **Community share 146/245 = 59.6 %**, down from 64.3 % the week before: a
larger fraction of confirmed deaths now carries a real reporting lag.

**(iii) Provincial reconciliation, 8–14 November, from the daily splits (which close exactly).**
*Ituri*: 40, 30, 44, 37, 25, 40, 28 = **244 cases**; deaths (15+4), (10+5), (20+7), (9+3), (5+12),
(7+6), (6+12) = 19+15+27+12+17+13+18 = **121**.
*North Kivu*: 23, 17, 24, 41, 26, 7, 25 = **163 cases**; deaths (6+4), (8+9), (9+9), (17+7), (13+3),
(5+6), (8+8) = 10+17+18+24+16+11+16 = **112**.
*Haut-Uélé*: 5, 5, 3, 5, 4, 13, 2 = **37**. *Tshopo*: 2, 0, 0, 0, 2, 2, 5 = **11**. *Nord-Ubangi*:
0, 0, 1, 0, 0, 0, 0 = **1**. Small-province total **49**.
Check 244 + 163 + 49 = **456** ✓; deaths 121 + 112 = 233, leaving **12** for the small provinces
(the narrative does not print their community/in-care split, so the 12 is a residual).
**Weekly provincial ratios against 1–7 November (Ituri 202, NK 218, others 33):** Ituri
244/202 = **1.2079**; North Kivu 163/218 = **0.7477**; others 49/33 = **1.4848**; national
456/453 = **1.0066**. Structural check against block-A shares: 0.44592 × 1.2079 + 0.48124 × 0.74771 +
0.07285 × 1.48485 = 0.538628 + 0.359832 + 0.108171 = **1.006631** = 456/453 ✓.
**Current shares of national flow: Ituri 244/456 = 53.5 %, North Kivu 163/456 = 35.7 %, others
10.7 %.** Ituri is the largest contributor again; the small provinces are at their largest share of
the outbreak to date.

**(iv) Two disagreements with outside sources, carried openly.**
(a) The response incident manager is reported (press conference 12 Nov, via Radio Okapi 13 Nov) as
saying **Tshopo has gone more than 42 days without a case**; the in-repo INSP series records Tshopo
confirmations on **8, 12, 13 and 14 November (2, 2, 2, 5)**. I use the series, as the spec requires,
and note that the quotation may refer to a particular zone rather than the province.
(b) On the community share of deaths the outside sources disagree among themselves — Africa CDC via
Al Jazeera/L'Economiste "over 65 %", MSF "nearly two-thirds", AP "about one-third" — against the
in-repo INSP figure of **59.6 %** for this week. I use INSP.

**(v) Reporting pathologies this week.** **No laboratory line exists for 10 or 11 November** (the two
highest-case days of the week, 72 and 83), so the week's positivity is computed on five days (§4c).
**Nord-Ubangi took no sample at all on 14 November** (Yakoma laboratory non-operational, 51 samples
blocked) and **118 of North Kivu's 250 samples of 14 November were still being processed** — a
pending-results carry-over that lands inside the +1 window and biases the anchor week *down*, not up.
Unlike last week there is **no missing sitrep day and no missing CSV row**.

**(vi) The anchor day is unremarkable.** 14 November reported **60 cases on 634 samples (9.5 %)** and
**36 deaths**; the daily spread across the week (52–83 cases) is normal for this series. There is no
evidence of right-truncation at the anchor, and the sitrep is the `VF` file.

**(vii) External corroboration restored.** Last run flagged a corroboration gap: no third-party
reproduction of the November values existed in the repo. This run **Outlook India (16 Nov) reproduces
the anchor exactly (11,376 / 5,568 as of 14 November, 68 health zones, eight provinces)** and Al
Jazeera/Africanews reproduce the 9 November row (11,042 / 5,387). That gap is closed, and it is one
reason σ at +1 is held rather than widened.

## 2. Scoring the prior runs

### 2a. The 2026-11-10 run's +1 (horizon_date 2026-11-15) — **7 of its 8 days are observed**

It anchored at 2026-11-07 (**10,920 / 5,323**); its +1 was Sunday **15 November**, an **8-day** window
(8–15 Nov). The repository now runs to **14 November**, so **seven of the eight days are observed**:
**456 cases** and **245 deaths**.

| Quantity (15 Nov, 8 d) | Prior median | lo50–hi50 | lo90–hi90 | Observed 7 of 8 d | Implied realisation | Partial verdict |
|---|---|---|---|---|---|---|
| DRC cases new | **508** | 453–569 | 384–672 | **456** | 456 + ~65 (week mean 65.14/day) ≈ **521** | **~2.6 % low**; realisation at the prior's P56 |
| DRC deaths new | **254** | 219–294 | 177–413 | **245** | 245 + ~35 (week mean 35.0/day) ≈ **280** | **~10 % low**; realisation at the prior's P67 |

Worked percentile arithmetic. **Cases:** 521.1/507.7 = 1.026394, ln = +0.026052, divided by the
prior's +1 exponent 0.170 gives **z = +0.153** → Φ ≈ **0.56**. **Deaths:** 280.0/253.85 = 1.103014,
ln = +0.098050, divided by the prior's combined +1 death exponent 0.218 gives **z = +0.450** →
Φ ≈ **0.67**. **Both inside the 50 % band**; cases essentially perfectly centred — the best-centred
case call since 2026-10-27 — deaths in the upper half of it.

### 2b. The 2026-11-03 run's +1 (2026-11-08, 8-day window 1–8 Nov) is now **fully observable**

Observed = **523 cases** (10990 − 10467) and **251 deaths** (5354 − 5103) against medians of **574.8**
and **301.77**. Cases: 523/574.8 = 0.909882, ln = −0.094409, /0.170 → z = −0.555 → **P29**.
Deaths: 251/301.77 = 0.831789, ln = −0.184053, /0.220 → z = −0.837 → **P20**. Confirms the partial
verdict carried last run: that run was ~11 % high on cases and ~17 % high on deaths, both still
inside the 50 % band but on its lower edge.

### 2c. The sixteen-round record of the central weekly growth assumption for cases

| Run | Central weekly g assumed (first week) | Delivered | Error direction |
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
| 2026-10-06 | 1.056 | 1.042 | ≈ right |
| 2026-10-13 | 1.0043 | 1.1415 | ≈ 12 % **low** |
| 2026-10-20 | 1.0145 | ≈ 0.989 | ≈ 2 % **high** |
| 2026-10-27 | 1.000 (b₀ = 69.1/day) | 1.040 | ≈ 4 % **low** |
| 2026-11-03 | 1.012 (b₀ = 71.0/day) | 0.900 | ≈ 11 % **high** |
| **2026-11-10** | **0.970 (b₀ = 65.43/day)** | **1.007 (456/453)** | **≈ 3.7 % low — the closest call of the series** |

The record's lesson is unchanged and was **vindicated** last run: the dominant failure mode is
believing the most recent window's direction, and last run's deliberate damping (0.970 chosen against
an ensemble median of 0.9575 and a realised 0.900) was exactly the right correction. **I apply the
same damping again, now in the other direction**: the newest window's raw ratio is 1.007 and its
testing-adjusted ratio 0.755, and I take a path well inside both.

### 2d. Six changes made as a result

1. **The level is held, essentially unchanged: 458 → 455 cases/week** (§4e). The series has now sat
   on a flat ~455/week shelf for two full weeks.
2. **The four-week geometric weekly factor rises 0.955 → 0.970**, with the +1 factor at **0.985**
   (§4f), because the decline I projected did not appear in the reported count.
3. **The death-ratio path rises from 0.500 → 0.494 to 0.525 → 0.516** (§4g), because the realised
   same-window ratio rebounded to **0.5373** and last run's death median was ~10 % low.
4. **σ is widened at +2…+4** (0.230/0.290/0.345 → **0.240/0.305/0.360**) and held at +1
   (**0.170**), because ensemble dispersion doubled (0.0571 → **0.1167**) while the +1 call was well
   centred and the anchor is now externally corroborated.
5. **The Ituri death-reconciliation add-on is cut from +200 to +60** (§4i): Ituri's derived cumulative
   confirmed deaths reached ≈ **3,715** on 14 November against the harmonised **3,750** quoted for
   29 October, so ordinary reporting has absorbed all but ~35 of the 314-death gap.
6. **North Kivu's one-week fall is treated as partly a detection loss, not as transmission signal**
   (§4b, §4f), because of the Cantine-Aloya attack, the >1,000 lost contacts, the three untraceable
   confirmed cases and the new Butembo/Katwa CTE strike. Its 0.748 is damped hard toward 1.

## 3. Frame

* **Day-of-week, verified from first principles.** 2024-01-01 was a Monday; 2024 is a leap year
  (366 mod 7 = 2) → 2025-01-01 Wednesday; 2025 = 365 d (mod 7 = 1) → **2026-01-01 Thursday**.
  Day-of-year of 2026-11-14 = 31+28+31+30+31+30+31+31+30+31+14 = **318**; (318−1) mod 7 = 317 mod 7 =
  2 (317 = 7×45 + 2); Thursday + 2 = **Saturday**, so the anchor is a Saturday. 2026-11-17 has
  doy 321; 320 mod 7 = 5 (320 = 7×45 + 5); Thursday + 5 = **Tuesday** ✓ (forecast_date). Horizon
  Sundays: 2026-11-22 doy 326, 325 mod 7 = 3 (325 = 7×46 + 3) → Sunday ✓; 2026-11-29 doy 333,
  332 mod 7 = 3 ✓; 2026-12-06 doy 340, 339 mod 7 = 3 ✓; 2026-12-13 doy 347, 346 mod 7 = 3 ✓.
* **Anchor.** `anchor_date` = **2026-11-14**, the latest date on or before the cutoff on which the
  DRC series reports cumulative confirmed cases or deaths (it is the CSV's last row and is complete
  for both metrics). `anchor` = **11,376 confirmed cases** and **5,568 confirmed deaths**. Supporting
  detail at that date: crude CFR 5568/11376 = **48.945 %**; recoveries **3,083**; **1,681 suspected
  cases in isolation**; 68 of 178 health zones affected across eight provinces.
* **Horizons** (the first four Sundays strictly after 2026-11-17): **+1 = 2026-11-22,
  +2 = 2026-11-29, +3 = 2026-12-06, +4 = 2026-12-13**, with `days_from_anchor` = **8 / 15 / 22 / 29**.
* **Bridging interval.** The anchor is a Saturday, so **`new` at +1 spans 8 days (15 November –
  22 November inclusive)** — one day longer than a week. +2/+3/+4 each span exactly 7 days
  (23–29 Nov, 30 Nov – 6 Dec, 7–13 Dec). Note that 15 and 16 November have already occurred in real
  time but **no value for either exists anywhere in this repository**, so they are forecast like the
  rest. On the median path the series crosses **12,000 reported confirmed cases on about
  24 November** (11,888 at 22 Nov; +62.4/day in the +2 block; 112/62.4 = 1.8 days).
* **Country.** DRC only. Uganda is `ended` (20 cases / 2 deaths, declared over 28 July 2026); Kenya
  discharged its last patient on 11 November and began a 42-day countdown to 23 December; France,
  Germany and Nigeria are exported/medevac records with no DRC in-country effect. Haut-Uélé, Tshopo,
  Bas-Uélé, Sud-Ubangi, Nord-Ubangi and South Kivu are DRC transmission settings with no independent
  series in the repo and sit inside the national total.

## 4. The arithmetic

### 4a. Weekly-new confirmed

**Saturday-ending non-overlapping weeks** (cumulative cases at 09-12, 09-19, 09-26, 10-03, 10-10,
10-17, 10-24, 10-31, 11-07, 11-14 = 7200, 7672, 8067, 8544, 8978, 9455, 9964, 10467, 10920, 11376):
**472, 395, 477, 434, 477, 509, 503, 453, 456**.
Deaths on the same boundaries (3475, 3699, 3901, 4114, 4336, 4561, 4841, 5103, 5323, 5568):
**224, 202, 213, 222, 225, 280, 262, 220, 245**.

| 7 days ending | Cases | cases/day | Deaths | deaths/day | death:case |
|---|---|---|---|---|---|
| 2026-10-17 (Sat) | 9455−8978 = **477** | 68.1 | 4561−4336 = **225** | 32.1 | 0.4717 |
| 2026-10-24 (Sat) | 9964−9455 = **509** | 72.7 | 4841−4561 = **280** | 40.0 | 0.5501 |
| 2026-10-31 (Sat) | 10467−9964 = **503** | 71.86 | 5103−4841 = **262** | 37.43 | 0.5209 |
| 2026-11-07 (Sat) | 10920−10467 = **453** | 64.71 | 5323−5103 = **220** | 31.43 | 0.4857 |
| **2026-11-14 (Sat, base block)** | **11376−10920 = 456** | **65.14** | **5568−5323 = 245** | **35.00** | **0.5373** |

**The 7-day rolling case total, day by day** (`cum(t) − cum(t−7)`) — 11-02 is absent from the series
so the value for 11-09 is not computable:

453 (11-07), 458 (11-08), — (11-09), 446 (11-10), 456 (11-11), 451 (11-12), 438 (11-13),
**456 (11-14)**.

**Read: a flat shelf.** Eight consecutive readings lie in a **438–458** band with no internal trend;
the daily counts (70, 52, 72, 83, 57, 62, 60) show no descending ramp. There is no backlog dump and
no step. The six computable rolling values average (458+446+456+451+438+456)/6 = 2705/6 =
**450.83/week**.

**The same for deaths**: 220 (11-07), 228 (11-08), — , 235 (11-10), 241 (11-11), 238 (11-12),
230 (11-13), **245 (11-14)**. The death shelf **rose** from ~220 to ~240 across the week.

### 4b. The structural decomposition

Both blocks are 7 days and their centres (4 Nov, 11 Nov) are exactly 7 days apart, so the per-block
ratio **is** the weekly ratio; no exponent adjustment is needed.

| Province | A: 1–7 Nov | **B: 8–14 Nov** | B/A (weekly) | share of B |
|---|---|---|---|---|
| **Ituri** | 202 | **244** | **1.2079** | **53.5 %** |
| **North Kivu** | 218 | **163** | **0.7477** | **35.7 %** |
| Haut-Uélé + Tshopo + N-Ubangi | 33 | **49** | **1.4848** | **10.7 %** |
| **National (CSV)** | **453** | **456** | **1.0066** | 100 % |

Worked: 244/202 = 1.207921; 163/218 = 0.747706; 49/33 = 1.484848; 456/453 = 1.006623.

**Read: the provincial signal reversed sign in both large provinces in one week.** Ituri
0.958 → 0.905 → 0.867 → **1.208**; two-week 244/233 = 1.047210, per week √1.047210 = **1.0233**.
North Kivu 1.137 → 1.184 → 0.956 → **0.748**; two-week 163/228 = 0.714912, per week √0.714912 =
**0.8455**. Small provinces 0.786 → **1.485**; two-week 49/42 = 1.166667, per week √1.166667 =
**1.0801**.

**This alternation is the central interpretive fact of the run.** Over four weeks Ituri has posted
0.958, 0.905, 0.867, 1.208 and North Kivu 1.137, 1.184, 0.956, 0.748 — both series oscillate with
amplitude far larger than any plausible one-week change in transmission, and both have documented
reporting causes. I therefore **damp single-week provincial ratios hard toward 1** and lean on the
two-week values.

For North Kivu specifically, the repository documents a concrete detection loss inside the window:
the Beni-territory attack at Cantine-Aloya with three health facilities looted and burned, **more
than 1,000 listed contacts lost to follow-up and three confirmed cases untraceable**; a Beni CTE
attacked on 6 November and three Mabalako health centres burned on 5–6 November; 118 of North Kivu's
250 samples of 14 November still unprocessed; and a new CTE providers' strike at Butembo and Katwa
from 15 November. Against that, a Katwa clinician is quoted (10 Nov) saying daily new cases there
fell from ~15 to 2–3 and residents "have stopped resisting", and WHO (16 Nov) lists Butembo among
zones "brought under control". **Both readings are live; the width carries the disagreement.**

### 4c. Is the flat count a plateau in transmission, or a testing effect? (the discriminating test)

**Laboratory denominators, read day by day from `npi_summary.json`.**

| Window | Samples | Positives | Samples/day | Positivity |
|---|---|---|---|---|
| 19 – 25 Oct (7 d) | 3,542 | 518 | 506.0 | **14.62 %** |
| 25 – 31 Oct (7 d) | 3,114 | 500 | 444.9 | **16.06 %** |
| 1 – 7 Nov (6 reported days) | 2,764 | 379 | 460.67 | **13.71 %** |
| **8 – 14 Nov (5 reported days)** | **2,892** | **301** | **578.40** | **10.41 %** |

Arithmetic: 614 + 557 = 1,171; + 602 = 1,773; + 485 = 2,258; + 634 = **2,892**; 2892/5 = **578.40**.
Positives 70 + 52 + 57 + 62 + 60 = **301**; 301/2892 = **10.408 %**. (The five reported laboratory
days carry exactly 301 confirmations in the case series — 70, 52, 57, 62, 60 — so positives and
confirmations coincide day by day. **10 and 11 November have no laboratory line at all** and carried
72 and 83 cases. Imputing their denominator at the week's mean would give 2892 + 1156.8 = 4,048.8
samples and 456/4048.8 = **11.26 %** — the conclusion is identical either way, and I quote both.)

**Decomposition on the matched reported days:** cases/day 301/5 = **60.20** against 379/6 = **63.17**,
a per-day ratio of **0.9530**; denominator 578.40/460.67 = **1.2556**; positivity 10.408/13.712 =
**0.7591**; 1.2556 × 0.7591 = **0.9531** ✓ (identity holds to four decimals).
**On a constant denominator the reported count fell ~24 %. The denominator rose ~25.6 %, and the two
almost exactly cancelled: the national count moved 453 → 456.** This is corroborated outside the
sitreps: the response's own 12 November press conference describes testing capacity as "more than two
dozen laboratories handling 500 to 600 samples a day", up from two laboratories at the start.

**What this does and does not license.** It licenses a statement that *underlying transmission is
probably falling*. It does **not** license projecting the reported count down at 0.755/week, because
(i) this forecast is of reported counts and the denominator is part of the reported count's
mechanism; (ii) a 25 %/week expansion of sampling cannot continue indefinitely, so the two effects
will stop cancelling, but which way they stop cancelling depends on whether capacity plateaus (count
falls with positivity) or keeps rising (count holds); and (iii) the denominator is itself fragile —
Nord-Ubangi took no sample at all on 14 November, Tshopo's laboratory is in stock-out, and 118 of
North Kivu's 250 samples of the anchor day were unprocessed.

**Counter-evidence that stops me projecting a steep decline.**
1. The raw count is **flat for two weeks** (453, 456), and the eight-day rolling shelf (438–458) has
   no internal slope.
2. **Ituri grew 21 %** and its treatment-centre census **rose** from 343 patients (3 Nov) to 364, 376,
   413, **419** (13 Nov) — reversing one of last week's main "genuine decline" arguments. Radio Okapi
   (12 Nov) reports cases rising for about three weeks in Mambasa territory.
3. **Geographic spread resumed**: Watsa (Haut-Uélé) newly affected on 11 November, 67 → **68 of 178**
   zones, after three static weeks; the small provinces grew 48 % and are now 10.7 % of national flow.
4. The long-window fits are still above 1 (#3 1.009, #5 1.019).
5. **Africa CDC's own verdict on 15 November is that the outbreak is "still not under control"**, and
   WHO (16 Nov) calls progress "real but fragile and not enough, with up to 500 new cases still
   reported weekly".
6. **The §2c record**: extrapolating the newest window's direction is this forecaster's dominant
   failure mode, and it failed in the *downward* direction only one week ago.
7. Suspected cases in isolation jumped **1,010 → 1,681**, i.e. the suspect pipeline feeding future
   confirmations is larger, not smaller.

**Counter-evidence that stops me projecting a plateau or growth.**
1. The constant-denominator signal is **−24 %/week**, the second consecutive week of falling
   positivity (16.06 → 13.71 → **10.41 %**).
2. North Kivu's two-week per-week ratio is **0.8455** and WHO lists Butembo as brought under control;
   a Katwa clinician reports daily cases down from ~15 to 2–3.
3. **Front-line vaccination keeps compounding**: North Kivu 2,266 → **3,352** in nine days (of whom
   3,235 front-line providers), Ituri 3,023 → **3,368**.
4. WHO (16 Nov) lists Mongbwalu, Nyankunde, Nizi and Rwampara as brought under control and says new
   cases in Bunia are declining; Ituri's provincial authorities attribute falls in several zones to
   community adherence and earlier reporting.
5. Recoveries accelerated **16.6 → 20.4/day** (2,940 → 3,083).
6. Tshopo and parts of Bas-Uélé are reported at >42 and >30 days without a case (with the caveat at
   §1a(iv)).

### 4d. Central growth — an ensemble of ten

All computed here, by hand, from in-repo data.

| # | Framing | g/week |
|---|---|---|
| 1 | Log-linear fit to the 7-day rolling total, the **7 computable days** 7–14 Nov, slope −0.0019718/day | **0.986** |
| 2 | Last **Saturday-week ratio** 456 / 453 | **1.007** |
| 3 | Log-linear fit to the nine non-overlapping **Saturday-ending weeks** 472, 395, 477, 434, 477, 509, 503, 453, 456, slope +0.0089771/wk | **1.009** |
| 4 | Non-overlapping **14-day blocks**: 1,012 (18–31 Oct) → 909 (1–14 Nov), ratio 0.898221 over 2 wk | **0.948** |
| 5 | Non-overlapping **28-day blocks**: 1,783 (20 Sep – 17 Oct) → 1,921 (18 Oct – 14 Nov), ratio 1.077398 over 4 wk | **1.019** |
| 6 | **Short-window per-day ratio**: 11–14 Nov (262 in 4 d) vs 7–10 Nov (236 in 4 d), annualised to a week | **1.201** |
| 7 | **Structural**, provincial weekly ratios × current (block-B) shares | **1.073** |
| 8 | **Constant-denominator proxy**: positivity ratio 10.408/13.712 over 6.867 d between reported-day centres | **0.755** |
| 9 | **Two-week structural**: Ituri 1.0233, North Kivu 0.8455, others 1.0801, at current shares | **0.966** |
| 10 | **Geometric mean of the last two weekly ratios** √(0.900596 × 1.006623) | **0.952** |

Worked arithmetic for **#1**: x = 0, 1, 3, 4, 5, 6, 7 (11-09 absent), y = 453, 458, 446, 456, 451,
438, 456; x̄ = 26/7 = 3.714286; Σ(x−x̄)² = 13.795918 + 7.367347 + 0.510204 + 0.081633 + 1.653061 +
5.224490 + 10.795918 = **39.428571**. ln y = 6.1158925, 6.1268696, 6.1003195, 6.1224932, 6.1114677,
6.0822235, 6.1224932. Σ(x−x̄)·ln y = −22.7161721 − 16.6300749 − 4.3573711 + 1.7492837 + 7.8576013 +
13.9022249 + 20.1167633 = **−0.0777449**; slope = −0.0777449/39.428571 = **−0.0019718**/day; ×7 =
−0.0138026 → g = e^(−0.0138026) = **0.98629**.
Worked arithmetic for **#3**: x = 0…8, x̄ = 4, Σ(x−x̄)² = 60; Σ(x−x̄)·ln y = (−4)(6.1569792) +
(−3)(5.9788862) + (−2)(6.1675169) + (−1)(6.0730454) + 0 + (1)(6.2324483) + (2)(6.2205906) +
(3)(6.1158925) + (4)(6.1224932) = −60.9726546 + 61.5112798 = **+0.5386252**; slope = +0.0089771/week
→ g = **1.00902**.
Worked arithmetic for **#4**: 10467 − 9455 = **1,012**; 11376 − 10467 = **909**; 909/1012 = 0.898221;
√0.898221 = **0.94775**.
Worked arithmetic for **#5**: 9455 − 7672 = **1,783**; 11376 − 9455 = **1,921**; 1921/1783 =
1.077398; ln = 0.0745477; /4 = 0.0186369 → e^ = **1.01881**.
Worked arithmetic for **#6**: 11376 − 11114 = **262** (11–14 Nov, 4 d); 11114 − 10878 = **236**
(7–10 Nov, 4 d); 262/236 = 1.110169; ln = 0.104524; ×(7/4) = 0.182917 → **1.20071**. *This estimator
is kept for continuity with the prior run's construction but is a four-day comparison whose earlier
block contains the anomalously low 7 November (42 cases); it is the ensemble's upper outlier and I
treat it as noise.*
Worked arithmetic for **#7**: 0.53509 × 1.2079 + 0.35746 × 0.74771 + 0.10746 × 1.48485 = 0.646336 +
0.267278 + 0.159562 = **1.073176**.
Worked arithmetic for **#8**: 10.408/13.712 = 0.759044; ln = −0.275741; reported-day centres
(1+3+4+5+6+7)/6 = 4.333 Nov and (8+9+12+13+14)/5 = 11.2 Nov, i.e. 6.867 d apart; ×(7/6.867) =
−0.281083 → e^ = **0.75503**.
Worked arithmetic for **#9**: 0.53509 × 1.0233 + 0.35746 × 0.8455 + 0.10746 × 1.0801 = 0.547557 +
0.302233 + 0.116071 = **0.965861**.
Worked arithmetic for **#10**: 0.900596 × 1.006623 = 0.906559; √0.906559 = **0.952134**.

Sorted: 0.755, 0.948, 0.952, 0.966, 0.986, 1.007, 1.009, 1.019, 1.073, 1.201.
**Median of the ten = (0.986 + 1.007)/2 = 0.9965; geometric mean = 0.9857** (sum of logs −0.1445043,
mean −0.0144504).
Dispersion of the logs: Σ squared deviations 0.1224712, variance (n−1 = 9) 0.0136079 →
**SD = 0.11665 per week**, against 0.05713 last run and 0.04165 the run before. Trimming the two
extremes (#8 and #6) gives eight values spanning 0.948–1.073 with SD of logs **0.04119**.
**The ensemble has shifted up by about 4 points (median 0.9575 → 0.9965) and its dispersion has
doubled** — the testing-adjusted estimator (0.755) and the short-window/structural estimators
(1.073, 1.201) now bracket the raw ratio from both sides. That disagreement is the main reason σ
widens at the longer horizons (§4h); the trimmed SD is why it widens by ~5 points rather than by a
factor of two.

### 4e. The level, and the truncation question

Daily confirmations 8–14 November (CSV steps): **70, 52, 72, 83, 57, 62, 60**. Six readings of the
current weekly level:

* last 7 observed days (8–14 Nov) = **456** → 65.14/day
* mean of the six computable centred 7-day rolling totals = **450.83** → 64.40/day
* last 14 days (1–14 Nov): 909/2 = **454.5/week** → 64.93/day
* last 4 days (11–14 Nov): 262/4 = 65.50/day → **458.5/week**
* last 9 days (6–14 Nov): 11376 − 10803 = 573 → 63.67/day → **445.7/week**
* last three Saturday weeks (503, 453, 456) mean = **470.67/week** → 67.24/day

Only the three-week reading is contaminated (by the higher October level). **I use b₀ = 455
cases/week = 65.00/day**, between the Saturday-block value (456), the 14-day mean (454.5) and the
centred rolling mean (450.83); it is within **1 %** of all three. This is a **−0.7 % revision of last
run's 458/week** — the smallest level revision in the series, because the level has genuinely stopped
moving.

On right-truncation: the anchor day is internally complete — 14 November's 60 confirmations exactly
equal that day's 60 laboratory positives on 634 samples — and it is not an extreme of the week. The
one truncation-like item is the **118 unprocessed North Kivu samples of 14 November and the
51 blocked Nord-Ubangi samples**, which push a small number of confirmations into the +1 window and
bias the +1 realisation **up**, not down.

### 4f. Central path for cases

Weekly factors applied to b₀ = 65.00/day, with block centres 11 Nov (base) → 18.5 Nov (+1) →
26 Nov (+2) → 3 Dec (+3) → 10 Dec (+4). The base-to-+1 centre gap is 7.5 days rather than 7; at a
factor of 0.985 the difference is 0.985^(7.5/7) = 0.98393 against 0.98500, i.e. 0.11 % — absorbed
rather than modelled.

| Block | window | days | weekly factor | daily rate | median new |
|---|---|---|---|---|---|
| base | 8–14 Nov | 7 | — | 65.14 observed / **65.00 used** | 456 observed |
| +1 | 15–22 Nov | **8** | **0.985** | 64.025 | 64.025 × 8 = 512.2 → **512** |
| +2 | 23–29 Nov | 7 | **0.975** | 62.4244 | 62.4244 × 7 = 436.97 → **437** |
| +3 | 30 Nov – 6 Dec | 7 | **0.965** | 60.2395 | 60.2395 × 7 = 421.68 → **422** |
| +4 | 7–13 Dec | 7 | **0.955** | 57.5287 | 57.5287 × 7 = 402.70 → **403** |

Four-week geometric factor: 0.985 × 0.975 = 0.960375; × 0.965 = 0.926762; × 0.955 = 0.885058;
ln = −0.1221025; /4 = −0.0305256 → **0.96993/week**, i.e. a fade of ~3 %/week. That sits below both
the ensemble median (0.9965) and its geometric mean (0.9857), and well above the testing-adjusted
estimator (#8 0.755) and the 14-day block (#4 0.948).

Cumulative: 11376 + 512 = **11,888**; +437 = **12,325**; +422 = **12,747**; +403 = **13,150**.

**The judgment calls, named.**
* **+1 set to 0.985, below the ensemble median of 0.9965 and well below the realised 1.007.** *For a
  lower factor:* positivity has now fallen two weeks running on a rising denominator (−24 % this
  week); North Kivu's two-week ratio is 0.846; vaccination coverage in both epicentres keeps
  compounding; WHO names five previously hot zones as brought under control. *Against:* the raw count
  is flat; Ituri grew 21 % with a rising bed census; a new health zone was declared; the suspect
  pipeline grew from 1,010 to 1,681; Africa CDC says the outbreak is not under control; unprocessed
  samples from the anchor day land in +1. **I take a point just below flat**, because the
  denominator-adjusted evidence is real but the §2c record forbids taking any single window — raw or
  adjusted — at face value.
* **The fade at +2…+4 (0.975 → 0.965 → 0.955) is gentle and nearly constant**, because nothing in the
  data shows acceleration in either direction: the November daily counts are a flat shelf at
  ~63–65/day, not a ramp. The fade rests on dated, identifiable causes — North Kivu's 19 October
  restrictions reaching later generations, front-line vaccination coverage compounding (NK 3,352;
  Ituri 3,368), and two consecutive weeks of falling positivity — rather than on extrapolation.
* **A two-province cross-check of the median.** Taking Ituri at 1.02 → 1.00 → 0.98 → 0.96 (damping
  its 1.208 hard toward its two-week 1.023, then fading as WHO's "brought under control" zones work
  through), North Kivu at 0.88 → 0.90 → 0.92 → 0.93 (damping its 0.748 toward 1, because the
  Cantine-Aloya detection loss and the Butembo/Katwa strike mean part of its fall is reporting and
  will partly reverse) and the small provinces at 1.15 → 1.10 → 1.05 → 1.00 (Watsa newly affected,
  but Nord-Ubangi's laboratory is down) gives weighted factors of **0.984, 0.981, 0.972, 0.958**
  (+1 worked: 0.53509 × 1.02 + 0.35746 × 0.88 + 0.10746 × 1.15 = 0.545792 + 0.314565 + 0.123579 =
  **0.983936**), a four-week geometric of **0.974**. My path (0.970) is marginally below that build
  and well above the testing-adjusted signal: a deliberate blend.
* **No turning point is imposed, and none is now claimed.** Last run I read a turning point from the
  data; this week the reported count did not follow it. The median path is therefore **a slow fade,
  not a turn**, and the band spans both a return to growth (P75–P95, consistent with #3 1.009,
  #5 1.019, #7 1.073) and a genuine steep decline (P05–P25, consistent with #8 0.755, #4 0.948).

**Benchmark checks.**
(a) Implied Rt with the US CDC-cited **average interval between cases of 10–16 days** (mid-point
13 d), Rt = f^(13/7) = f^1.857: at +1 the factor is 0.985 → Rt = e^(−0.015114 × 1.857) = **0.972**;
on the four-week geometric 0.96993 → Rt = e^(−0.0305256 × 1.857) = **0.945**. The median therefore
sits **just below 1 throughout** and far below the US CDC R0 of 2.51.
(b) **P05 implies Rt ≈ 0.72** (four-week weekly factor (223/455)^(1/4): 223/455 = 0.490110,
ln = −0.713126, /4 = −0.178282 → 0.8367; Rt = e^(−0.178282 × 1.857) = **0.718**), inside the 2007
Uganda BDBV post-intervention credible interval (0.50, 0.17–1.15); **P95 implies Rt ≈ 1.24**
((728/455)^(1/4): 728/455 = 1.600000, ln = 0.470004, /4 = 0.117501 → 1.1247; Rt =
e^(0.117501 × 1.857) = **1.244**), inside the 2007 pre-control credible interval (1.55, 1.02–2.36)
and below its point estimate.
(c) Throughput: the median +1 of 64.03/day at the observed 578.4 samples/day implies **11.07 %**
positivity against the observed **10.41 %** — i.e. the median is "current testing volume, positivity
a shade above current". The **P95 at +4 of 728/week = 104.0/day** implies ~18.0 % at the current
volume, below the observed national single-day maximum of the last two months (21.4 % on 26 October).
The **P05 at +4 of 223/week = 31.9/day** implies ~5.5 %, below any national positivity observed in
this outbreak — i.e. the bottom of the band requires either genuine near-elimination in the two
epicentres or a contraction in sample collection of the kind the Yakoma, Tshopo and Butembo/Katwa
failures could cause. Both tails are attainable; the lower one needs help from the reporting system.
(d) At Africa CDC's ~3× under-ascertainment (IHR EC 3–4×) the +4 median cumulative maps to
**≈ 39,500 true cases** (39,500–52,600). Context only; this forecast is of reported counts.

### 4g. Deaths and CFR

Same-window new deaths / new cases on the Saturday blocks: **0.4746, 0.5114, 0.4465, 0.5115, 0.4717,
0.5501, 0.5209, 0.4857, 0.5373**; nine-block mean **0.5011**. Pooled trailing ratios, each computed
from CSV cumulatives:
* 14 days (1–14 Nov): (5568−5103)/(11376−10467) = 465/909 = **0.5116**
* 21 days (25 Oct – 14 Nov): (5568−4841)/(11376−9964) = 727/1412 = **0.5149**
* 28 days (18 Oct – 14 Nov): (5568−4561)/(11376−9455) = 1007/1921 = **0.5242**

Crude cumulative CFR: 48.753 % (31 Oct) → 48.745 % (7 Nov) → **48.945 % (14 Nov)** — the one-week
pause is over and the crude CFR resumed rising.
Resolved-case CFR: 5568/(5568+3083) = **64.362 %**, essentially unchanged from 64.420 %.
Recoveries 2,940 → **3,083** in seven days = **20.4/day**, *up* from 16.6/day.

**Why the ratio rose, and how far it should go.**
* **It bounced back to the top of its own range.** 0.5373 is the second-highest of the nine Saturday
  blocks (only 0.5501 is higher); the series has oscillated around ~0.50 all outbreak with no trend,
  and every low block has been followed by a higher one (0.4465 → 0.5115; 0.4717 → 0.5501;
  **0.4857 → 0.5373**). Last run I projected 0.500 and the realisation was 0.5373.
* **The provincial decomposition reversed with the case decomposition.** Ituri's same-window ratio
  fell **0.5495 → 121/244 = 0.4959**; North Kivu's rose **0.4404 → 112/163 = 0.6871** (its cases fell
  25 % while its deaths rose 17 %). The small provinces are at 12/49 = 0.2449.
* **North Kivu's 0.687 is the signature of a detection loss, not of worsening care.** When live-case
  finding is disrupted — burned facilities, >1,000 lost contacts, three untraceable confirmed cases,
  a CTE strike — deaths (which are confirmed post-mortem and therefore hard to miss) hold up while
  live confirmations fall. That mechanism will partly unwind as North Kivu's case count recovers,
  which is why the central ratio path sits **below** this week's realisation.
* **Mix now pushes the national ratio *down* slightly.** North Kivu's share of new confirmations fell
  48.1 % → **35.7 %** while it carries the higher marginal ratio, so the same provincial ratios
  applied to next week's shares give a slightly lower national ratio.
* **The community share fell to 59.6 %** (146 of 245) from 64.3 %, so the lagged intra-CTE fraction
  rose to **40.4 %**. On a curve fading ~3 %/week that lag biases the same-window ratio up by roughly
  0.404 × 3 % ≈ 1.2 % of the ratio, i.e. ~+0.006 — small, and part of why I do not project the ratio
  back down to the nine-block mean.
* **Up — capacity and governance.** Ituri's blood stock-out persists with 32–38 critical patients;
  burial performance in Ituri fell to 59 % with 20 % swabbing failures; Tshopo completed 1 of 14 and
  then 0 of 10 burial alerts; North Kivu still manages 153 of its patients outside the CTE/CT; MSF
  reports unpaid and untrained responders and idle ambulances, and that in Beni health zone nearly
  three-quarters of patients reportedly acquired infection in a health facility.
* **Down — response gains.** Front-line vaccination 2,266 → 3,352 in North Kivu and 3,023 → 3,368 in
  Ituri; recoveries accelerated to 20.4/day; a new CTE launched at Mambasa; Haut-Uélé received blood
  product; research-scale treatment and post-exposure programmes continuing in Tshopo and Ituri.

**Central same-window ratio path 0.525, 0.522, 0.519, 0.516.** Construction: the realised **0.5373**
and the 28-day pooled **0.5242** average to **0.5308**; the nine-block mean is **0.5011**; I take
**0.525** at +1 — above the 28-day pooled, below the realised — to allow for the mild mean reversion
the series shows after every extreme block and for the partial unwinding of North Kivu's detection
loss, while respecting that last run's 0.500 was ~7 % too low. Then drift down **−0.003/week** as
vaccination and the controlled-zone list compound, but only by 0.003, because the capacity and
governance pressures above all point the other way and the nine-block series has no trend. This is a
**+0.022 to +0.025 shift from last run's 0.500 → 0.494 path**, in the opposite direction to last
run's revision and of similar size.

* +1: 0.525 × 512.2 = 268.905 → **269**; cumulative 5568 + 269 = **5,837**
* +2: 0.522 × 436.97 = 228.098 → **228**; cumulative **6,065**
* +3: 0.519 × 421.68 = 218.852 → **219**; cumulative **6,284**
* +4: 0.516 × 402.70 = 207.793 → **208**; cumulative **6,492**

Implied deaths/day: 269/8 = **33.6**, 228/7 = **32.6**, 219/7 = **31.3**, 208/7 = **29.7**, against
**35.0/day** observed over 8–14 November and **31.4/day** over 1–7 November — i.e. the median sits
between the last two weeks at +1 and fades with the case curve.
Implied crude cumulative CFR: 5837/11888 = **49.10 %**, 6065/12325 = **49.21 %**, 6284/12747 =
**49.30 %**, 6492/13150 = **49.37 %** — a rise of ~0.4 points over four weeks against the observed
48.945 %, continuing the observed direction at roughly the observed speed. Increment CFR over the
four weeks **924/1,774 = 52.1 %**: **just above** the in-repo historical BDBV band of **25–51 %**, but
**inside** this outbreak's own realised weekly range (0.4465–0.5501) and only 1.1 points above the
realised anchor week. The *cumulative* crude CFR stays inside the historical band on every path
except the extreme upper tail.

*Lag treatment.* Deaths are modelled off same-window cases rather than lagged cases because **~60 %
of confirmed deaths in this series are community deaths confirmed post-mortem**, for which the lag is
zero; the remaining ~40 % carry a real lag, quantified above at ~+0.006 on the ratio.

*Where the data were too thin:* **the community/in-care death split is printed for Ituri and North
Kivu but not for the small provinces**, so the provincial death decomposition closes to 233 of the
national 245 (§1a(iii)); **no provincial cumulative case or death figure is quoted in the narrative
for 8–14 November**, so Ituri's and North Kivu's weekly totals here are built from the daily splits
(which sum exactly to the national total) rather than from endpoint differences; and **10 and
11 November have no laboratory line at all**.

### 4h. Intervals — coherent percentile paths and the dependence assumed

**Dependence.** The dominant uncertainty is about the **regime** — whether the flat reported count is
a plateau in transmission held up by a growing testing denominator, a genuine decline masked by that
denominator, or a detection-suppressed reading of continuing growth in Ituri and the small provinces.
Regimes persist across weeks; week-to-week counting noise is small by comparison (512 cases per
8-day window implies a Poisson CV of ~4.4 %). I therefore assume the four weekly increments are
**perfectly positively dependent through a single latent draw**: for a standard normal draw z,

`new_cases(+h) = median_cases(+h) × e^(σ_h z)` with `σ = 0.170, 0.240, 0.305, 0.360`,
`new_deaths(+h) = median_deaths(+h) × e^((σ_h + ρ_h) z) + A_h(p)` with `ρ = 0.050, 0.058, 0.065,
0.072` (same z) and `A` the harmonisation add-on of §4i.

Using the same z for deaths encodes that an upside case path is a detection-degraded,
community-death-heavy path and therefore carries a higher death:case ratio, while a downside case
path is one in which live-case finding collapsed, which also raises the ratio a little; the monotone
choice is the conservative one. Each reported percentile is therefore **one internally consistent
scenario path** in which a path that is low at +1 stays low at +2…+4. Consequently
`cumulative = anchor + Σ new` holds **exactly at every percentile**, and in particular the +1
cumulative quantile equals anchor + the matching +1 new quantile. This is the *widest* coherent
choice for the cumulative (perfect dependence maximises the sum's spread).

**Calibrating the case width.** Week-on-week log ratios of the nine non-overlapping Saturday-ending
weeks (472, 395, 477, 434, 477, 509, 503, 453, 456): −0.178093, +0.188631, −0.094472, +0.094472,
+0.064925, −0.011858, −0.104694, +0.006601. Mean −0.004311; Σ squared deviations 0.100361, variance
(n−1 = 7) 0.0143373 → **SD = 0.1197 per week**, down slightly from 0.1293 last run.
Trend uncertainty from the ten ensemble g values of §4d: full SD **0.11665**, trimmed (drop the two
extremes) **0.04119**. I use **s_trend = 0.075**, between the two, because the two extremes are
genuinely informative about regime risk but are each built on a single noisy comparison.
Mechanical combination at horizon h = √(0.1197² + (h × 0.075)²) = **0.141, 0.192, 0.255, 0.323**.

**Delivered spreads: σ = 0.170, 0.240, 0.305, 0.360** at +1…+4 — above the mechanical value by
1.20×, 1.25×, 1.20×, 1.11×, i.e. **less inflation than last run** (1.21/1.34/1.35/1.32) even though
three of the four delivered values are larger, because the mechanical value itself rose with the
ensemble dispersion. Reasons the absolute width grows at +2…+4, each tied to something measured this
run: ensemble dispersion **0.0571 → 0.1167**, with the testing-adjusted estimator (0.755) and the
structural/short-window estimators (1.073, 1.201) now on opposite sides of the raw ratio; the
reported count and its denominator-adjusted counterpart disagree about the *sign* of change; a new
health zone was declared after three static weeks; **>1,000 contacts and three confirmed cases were
lost to follow-up in North Kivu**; a new CTE strike began at Butembo and Katwa on 15 November, inside
the +1 window; and one provincial laboratory (Yakoma) is non-operational. Reasons +1 is held at 0.170
rather than widened: the realised weekly log-SD fell (0.1293 → 0.1197); the sitrep case and death
chains close **exactly** on all seven days for the first time; the anchor is reproduced exactly by an
outside outlet (§1a(vii)); and last run's +1 landed at P56 on cases and P67 on deaths.

A one-week 50 % interval at +1 is ×e^(±0.6745 × 0.170) = ×0.8917 to ×1.1215 and a 90 % interval
×e^(±1.645 × 0.170) = ×0.7561 to ×1.3226; on a +1 median of 512 that is **457–574 (50 %)** and
**387–677 (90 %)**. Note that the 25th percentile, 457, is almost exactly the realised 8–14 November
total of 456 — i.e. "the 8-day window delivers only as much as the last 7-day window did" is a
one-in-four event under this forecast.

| Path | +1 increment (8 d) | implied four-week weekly g | death:case at +1 → +4 | Scenario |
|---|---|---|---|---|
| **P05** | 387 | 0.837 | 0.483 → 0.457 | The denominator-adjusted signal (#8 0.755) is the true one and it shows through in the reported count: Ituri's spike was a one-week catch-up, North Kivu's fall was real, vaccination and the "brought under control" zones hold, zones begin crossing 42 days case-free; helped by any contraction in the laboratory network (Yakoma, Tshopo) and by the strikes |
| **P25** | 457 | 0.921 | 0.508 → 0.490 | The two-week structural view (#9 0.966) and the 14-day block (#4 0.948) are closer to right than my damped median; the flat shelf erodes at ~5–8 %/week once sampling stops expanding |
| **P50** | 512 | 0.970 | 0.525 → 0.516 | A slow fade: the ~65 cases/day shelf erodes ~3 %/week as positivity keeps falling faster than testing expands; deaths follow at ~0.52 of cases; crude CFR drifts up to ~49.4 % |
| **P75** | 574 | 1.031 | 0.544 → 0.542 *before* the add-on; unchanged with it (A = 0 at p ≤ 0.75) | The plateau holds or firms: Ituri's 21 % growth and the Mambasa/Bunia foci continue, the small provinces keep expanding from Watsa, testing capacity keeps rising and converts the suspect backlog (1,681 in isolation) into confirmations; the 4-/8-week fits (#3 1.009, #5 1.019) and the structural build (#7 1.073) are right |
| **P95** | 677 | 1.125 | 0.592 → 0.602 *before* adjustment is 0.570 → 0.582; with the add-on (+15 to `new` at each horizon) as shown | Renewed reported growth — the lost contacts seed untraced chains that surface in Beni and Mabalako, Ituri's rise continues, the small provinces compound — **plus a fresh data-harmonisation exercise adds ~60 to cumulative deaths by +4** |

(The "implied four-week weekly g" column is (new at +4 ÷ 455)^(1/4): P25 316/455 = 0.694505,
ln = −0.364357, /4 = −0.091089 → **0.9129**; P75 513/455 = 1.127473, ln = 0.119976, /4 = 0.029994 →
**1.0305**. P05 uses 223: 223/455 = 0.490110, ln = −0.713126, /4 = −0.178282 → **0.8367**; P95 uses
728: 728/455 = 1.600000, ln = 0.470004, /4 = 0.117501 → **1.1247**.)

**Case increments and cumulatives (19 quantiles).** Increment = 512/437/422/403 (unrounded 512.2,
436.97, 421.68, 402.70) × e^(σ_h z) with z = −1.6449, −1.2816, −1.0364, −0.8416, −0.6745, −0.5244,
−0.3853, −0.2533, −0.1257, 0, +0.1257, +0.2533, +0.3853, +0.5244, +0.6745, +0.8416, +1.0364,
+1.2816, +1.6449.

| | +1 | +2 | +3 | +4 | cum +1 | cum +2 | cum +3 | cum +4 |
|---|---|---|---|---|---|---|---|---|
| lo90 (P05) | 387 | 294 | 255 | 223 | 11,763 | 12,057 | 12,312 | 12,535 |
| lo80 (P10) | 412 | 321 | 285 | 254 | 11,788 | 12,109 | 12,394 | 12,648 |
| lo70 (P15) | 429 | 341 | 307 | 277 | 11,805 | 12,146 | 12,453 | 12,730 |
| lo60 (P20) | 444 | 357 | 326 | 297 | 11,820 | 12,177 | 12,503 | 12,800 |
| lo50 (P25) | 457 | 372 | 343 | 316 | 11,833 | 12,205 | 12,548 | 12,864 |
| lo40 (P30) | 469 | 385 | 359 | 333 | 11,845 | 12,230 | 12,589 | 12,922 |
| lo30 (P35) | 480 | 398 | 375 | 351 | 11,856 | 12,254 | 12,629 | 12,980 |
| lo20 (P40) | 491 | 411 | 390 | 368 | 11,867 | 12,278 | 12,668 | 13,036 |
| lo10 (P45) | 501 | 424 | 406 | 385 | 11,877 | 12,301 | 12,707 | 13,092 |
| **median** | **512** | **437** | **422** | **403** | **11,888** | **12,325** | **12,747** | **13,150** |
| hi10 (P55) | 523 | 450 | 438 | 421 | 11,899 | 12,349 | 12,787 | 13,208 |
| hi20 (P60) | 535 | 464 | 456 | 441 | 11,911 | 12,375 | 12,831 | 13,272 |
| hi30 (P65) | 547 | 479 | 474 | 463 | 11,923 | 12,402 | 12,876 | 13,339 |
| hi40 (P70) | 560 | 496 | 495 | 486 | 11,936 | 12,432 | 12,927 | 13,413 |
| hi50 (P75) | 574 | 514 | 518 | 513 | 11,950 | 12,464 | 12,982 | 13,495 |
| hi60 (P80) | 591 | 535 | 545 | 545 | 11,967 | 12,502 | 13,047 | 13,592 |
| hi70 (P85) | 611 | 560 | 578 | 585 | 11,987 | 12,547 | 13,125 | 13,710 |
| hi80 (P90) | 637 | 594 | 623 | 639 | 12,013 | 12,607 | 13,230 | 13,869 |
| hi90 (P95) | 677 | 648 | 696 | 728 | 12,053 | 12,701 | 13,397 | 14,125 |

Worked examples: P05 at +1 = 512.2 × e^(0.170 × −1.6449) = 512.2 × e^(−0.279633) = 512.2 × 0.756061
= 387.25 → **387**. P95 at +4 = 402.70 × e^(0.360 × 1.6449) = 402.70 × e^(0.592164) =
402.70 × 1.807895 = 728.04 → **728**. P75 at +3 = 421.68 × e^(0.305 × 0.6745) = 421.68 × e^(0.205723)
= 421.68 × 1.228412 = 517.98 → **518**. Cumulative check at P95: 11376 + 677 = 12,053; +648 = 12,701;
+696 = 13,397; +728 = **14,125** ✓. Cumulative check at the median: 11376 + 512 = 11,888; +437 =
12,325; +422 = 12,747; +403 = **13,150** ✓.

### 4i. The Ituri death-reconciliation add-on — cut from +200 to +60

§4i of the prior run carried a **+200** add-on against the possibility that the 29 October Ituri
harmonisation (which raised the province's cumulative confirmed deaths from **3,436 to 3,750**,
+314) would be re-applied to the national series after the pipeline resolved 30 October to the
un-harmonised **5,058**. This run:

* Ituri's cumulative confirmed deaths stood at **3,594 on 7 November** (prior run, from the
  narrative). The daily splits for 8–14 November add **121** (§1a(iii)), so the derived cumulative is
  **≈ 3,715 on 14 November** — within **~35** of the harmonised 3,750 quoted sixteen days earlier.
  Ordinary reporting has absorbed essentially the whole gap.
* **Fourteen further sitreps (N°171, N°173–N°184) have now passed without re-applying the +314.**
* The national chain 5,026 → 5,058 → … → 5,568 remains continuous, monotone and gap-free, and **no
  new `github_parser_conflict` was logged** for any day since 2026-11-06.

The risk is **not zero** — this outbreak has run four documented harmonisation exercises (June DHIS2,
July Ituri/North Kivu, August Tshopo, October Ituri) and **every documented revision has been
upward**; and the repository now documents large numbers of community deaths outside the system
(Africa CDC "over 65 %", MSF "nearly two-thirds") plus >1,000 lost contacts, which is exactly the
material a future retrospective sweep would capture. I therefore **cut R from 200 to 60** — the
~35-death arithmetic residual plus a small allowance for a fresh exercise — and keep it **only in the
top quartile**, applied **only to deaths** (the national *case* series was never disturbed by the
harmonisation, so no case add-on is made).

**Implementation.** Let `a(p)` = 0 for p ≤ 0.75; 0.20 at p = 0.80; 0.45 at 0.85; 0.72 at 0.90; 1.00
at 0.95; and let one quarter of the add-on accrue in each of the four intervals. Then the add-on to
`new` deaths at **every** horizon is `0.25 × 60 × a(p)` = **+0 (hi50), +3 (hi60), +7 (hi70),
+11 (hi80), +15 (hi90)**, and the cumulative add-on at p = 0.95 runs **+15, +30, +45, +60** across
+1…+4 (at p = 0.90: +11, +22, +33, +44; at 0.85: +7, +14, +21, +28; at 0.80: +3, +6, +9, +12).
By construction the add-on is non-negative, non-decreasing in p and non-decreasing in h, so all
required orderings survive and `cumulative = anchor + Σ new` still holds exactly at every quantile.

**Death ρ.** The empirical weekly log-SD of the same-window death:case ratio, computed from the nine
Saturday-block ratios 0.474576, 0.511392, 0.446541, 0.511521, 0.471698, 0.550098, 0.520875, 0.485651,
0.537281 (logs −0.745246, −0.670524, −0.806225, −0.670272, −0.751326, −0.597659, −0.652244,
−0.722264, −0.621227; mean −0.693000; Σ squared deviations 0.036732; variance (n−1 = 8) 0.0045915)
is **0.0678** — up from 0.0665 last run. I use ρ = **0.050, 0.058, 0.065, 0.072**. Combined death
exponents: **0.220, 0.298, 0.370, 0.432**.

**Death increments and cumulatives (19 quantiles)**, each = median_deaths(+h) × e^((σ_h + ρ_h) z)
plus the add-on, with unrounded bases 268.905, 228.098, 218.852, 207.793:

| | +1 | +2 | +3 | +4 | cum +1 | cum +2 | cum +3 | cum +4 |
|---|---|---|---|---|---|---|---|---|
| lo90 (P05) | 187 | 140 | 119 | 102 | 5,755 | 5,895 | 6,014 | 6,116 |
| lo80 (P10) | 203 | 156 | 136 | 119 | 5,771 | 5,927 | 6,063 | 6,182 |
| lo70 (P15) | 214 | 167 | 149 | 133 | 5,782 | 5,949 | 6,098 | 6,231 |
| lo60 (P20) | 223 | 177 | 160 | 144 | 5,791 | 5,968 | 6,128 | 6,272 |
| lo50 (P25) | 232 | 187 | 171 | 155 | 5,800 | 5,987 | 6,158 | 6,313 |
| lo40 (P30) | 240 | 195 | 180 | 166 | 5,808 | 6,003 | 6,183 | 6,349 |
| lo30 (P35) | 247 | 203 | 190 | 176 | 5,815 | 6,018 | 6,208 | 6,384 |
| lo20 (P40) | 254 | 212 | 199 | 186 | 5,822 | 6,034 | 6,233 | 6,419 |
| lo10 (P45) | 262 | 220 | 209 | 197 | 5,830 | 6,050 | 6,259 | 6,456 |
| **median** | **269** | **228** | **219** | **208** | **5,837** | **6,065** | **6,284** | **6,492** |
| hi10 (P55) | 276 | 237 | 229 | 219 | 5,844 | 6,081 | 6,310 | 6,529 |
| hi20 (P60) | 284 | 246 | 240 | 232 | 5,852 | 6,098 | 6,338 | 6,570 |
| hi30 (P65) | 293 | 256 | 252 | 245 | 5,861 | 6,117 | 6,369 | 6,614 |
| hi40 (P70) | 302 | 267 | 266 | 261 | 5,870 | 6,137 | 6,403 | 6,664 |
| hi50 (P75) | 312 | 279 | 281 | 278 | 5,880 | 6,159 | 6,440 | 6,718 |
| hi60 (P80) | 327 | 296 | 302 | 302 | 5,895 | 6,191 | 6,493 | 6,795 |
| hi70 (P85) | 345 | 318 | 328 | 332 | 5,913 | 6,231 | 6,559 | 6,891 |
| hi80 (P90) | 367 | 345 | 363 | 372 | 5,935 | 6,280 | 6,643 | 7,015 |
| hi90 (P95) | 401 | 387 | 417 | 438 | 5,969 | 6,356 | 6,773 | 7,211 |

Worked examples: P05 at +1 deaths = 268.905 × e^(0.220 × −1.6449) = 268.905 × e^(−0.361878) =
268.905 × 0.696367 = 187.25 → **187**. P95 at +4 deaths = 207.793 × e^(0.432 × 1.6449) + 15 =
207.793 × e^(0.710597) + 15 = 207.793 × 2.035205 + 15 = 422.90 + 15 = 437.90 → **438**. P75 at +2
deaths = 228.098 × e^(0.298 × 0.6745) + 0 = 228.098 × e^(0.201001) = 228.098 × 1.222626 = 278.88 →
**279**. Cumulative check at the median: 5568 + 269 = 5,837; +228 = 6,065; +219 = 6,284; +208 =
**6,492** ✓. Cumulative check at P05: 5568 + 187 = 5,755; +140 = 5,895; +119 = 6,014; +102 =
**6,116** ✓. Cumulative check at P95: 5568 + 401 = 5,969; +387 = 6,356; +417 = 6,773; +438 =
**7,211** ✓.

The implied increment death:case ratio band at +4 runs **0.457 (P05, 102/223)** to **0.602 (P95,
438/728)**, against this outbreak's realised weekly range of 0.447–0.550; the bottom sits just above
the realised minimum and the top exceeds the realised maximum — by 0.032 from the lognormal spread
and by a further 0.020 from the reconciliation add-on (without it, P95 at +4 would be 423/728 =
0.581). That is the intended behaviour: the top of the death band is part detection-degradation, part
reporting event.

**How the width changes across horizons, and why.** On the **weekly-new case increment** the 90 %
width as a share of the median runs 290/512 = **56.6 %**, 354/437 = **81.0 %**, 441/422 = **104.5 %**,
505/403 = **125.3 %** — against last run's 56.7 / 77.4 / 99.0 / 119.7 %, i.e. essentially unchanged
at +1 and wider by 4–6 points at +2…+4, for the ensemble-dispersion and detection-risk reasons above.
Width grows ~2.2× from +1 to +4.
On the **cumulative cases**, the 90 % width is 290 → 644 → 1,085 → **1,590**, i.e. 1,590/13,150 =
**12.1 %** at +4 (against 11.6 % last run).
On **deaths new** the 90 % width is 214 → 247 → 298 → **336**, and on **cumulative deaths**
214 → 461 → 759 → **1,095** (**16.9 %** of the +4 median, against 18.0 % last run) — the further cut
in the add-on is the main reason this narrowed despite the wider σ.

**Asymmetry.** At +4, cases: median 13,150, lo90 12,535 (−615), hi90 14,125 (+975) — a **1.6:1
upside skew** on the cumulative, arising purely from the lognormal in levels plus the fact that a
cumulative series cannot fall. On deaths the skew is **1.9:1** (−376 / +719), narrower than last
run's 2.3:1 because the add-on shrank. As in previous runs, **no separate one-sided add-on is applied
to cases**.

**Implied cumulative crude CFR at +4 by path:** 6116/12535 = **48.79 %**; 6313/12864 = **49.08 %**;
6492/13150 = **49.37 %**; 6718/13495 = **49.78 %**; 7211/14125 = **51.05 %**, against the observed
48.945 %. **Increment** CFRs over the four weeks: 548/1,159 = **47.3 %** (P05), 924/1,774 = **52.1 %**
(P50), 1,643/2,749 = **59.8 %** (P95; without the add-on 1,583/2,749 = 57.6 %). The P05 and P25 paths
sit inside the in-repo historical BDBV **25–51 %** band on the increment and every path except the
extreme upper tail sits inside it on the cumulative crude CFR.

## 5. What changed from the prior run, and why

1. **The anchor advances a week to Saturday 2026-11-14 (11,376 / 5,568)**; `new` at +1 is again an
   **8-day bridge** (15–22 Nov), `days_from_anchor` = 8 / 15 / 22 / 29.
2. **The plateau did not break.** Per-day case rates 72.6 → 71.9 → 64.7 → **65.1**; per-day death
   rates 40.7 → 37.4 → 31.4 → **35.0**. The level holds at **455/week (65.0/day)** and the central
   four-week geometric g moves **0.955 → 0.970**.
3. **The ensemble moved up and spread out**: median 0.9575 → **0.9965**, geometric mean 0.9492 →
   **0.9857**, dispersion 0.0571 → **0.1167** (trimmed 0.0412). The median path is set deliberately
   *below* the ensemble median (+1 factor 0.985 against 0.9965), the mirror image of last run.
4. **The discriminating diagnostic went further in one direction while the count went the other.**
   Samples/day 460.7 → **578.4 (+25.6 %)**; positivity 13.71 % → **10.41 % (−24 % relative)**; count
   +0.7 %. The two almost exactly cancel, and the decomposition closes to four decimals (§4c).
5. **Both large provinces reversed sign in the same week**: Ituri **1.208** (after three sub-1 weeks,
   with a rising bed census 343 → 419 and cases rising in Mambasa) and North Kivu **0.748** (after
   1.137, 1.184, 0.956, and with a documented surveillance loss: >1,000 contacts and three confirmed
   cases untraceable after the Cantine-Aloya attack).
6. **Geographic spread resumed**: Watsa (Haut-Uélé) newly affected 11 November, 67 → **68 of 178**;
   the small provinces grew 33 → 49 and now carry 10.7 % of national flow.
7. **The death ratio rebounded to 0.5373** and the ratio path is raised from **0.500 → 0.494** to
   **0.525 → 0.516**. The rise is entirely North Kivu (0.440 → 0.687); Ituri's fell (0.549 → 0.496).
8. **σ held at +1 and widened at +2…+4** (0.170/0.230/0.290/0.345 → **0.170/0.240/0.305/0.360**)
   because the ensemble dispersion doubled and the raw and adjusted signals disagree about the sign;
   ρ widened slightly (0.048–0.070 → **0.050–0.072**).
9. **The Ituri death add-on is cut to +60**, because the un-harmonised chain has now absorbed all but
   ~35 of the 314-death gap and fourteen sitreps have passed without re-application.
10. **New qualitative shocks carried as width, not median:** the Cantine-Aloya attack and its
    >1,000 lost contacts and three untraceable confirmed cases; a Beni CTE attacked and three
    Mabalako health centres burned (5–6 Nov); a Lolwa health centre set on fire (8 Nov); **81 attacks
    on health structures verified by WHO in six months**; a new CTE providers' strike at Butembo and
    Katwa from 15 November; the Yakoma laboratory non-operational with 51 blocked samples; Ituri
    burial performance down to 59 % with 20 % swabbing failures; MSF's report that nearly
    three-quarters of Beni patients reportedly acquired infection in a health facility.
11. **External corroboration restored** (§1a(vii)): Outlook India reproduces the anchor exactly and
    Al Jazeera/Africanews reproduce the 9 November row. This is the first run since early November in
    which the processed series is independently reproduced outside the INSP pipeline, and it is one
    reason σ at +1 was held rather than widened.

## 6. Assumptions and where the data were too thin

1. **Reported ≠ true.** Africa CDC puts the true epidemic at ~3× reported and the IHR Emergency
   Committee at 3–4×. §4c shows detection *volume* improved sharply this week (+25.6 % sampling,
   corroborated by the response's own "500 to 600 samples a day") while detection *reach* deteriorated
   in North Kivu (>1,000 contacts lost, three confirmed cases untraceable, facilities burned). This
   forecasts the *reported confirmed* series only, and says nothing about curve-shape change in true
   incidence, spillover, or under-ascertainment.
2. **The anchor is the processed CSV's own last row**, sourced from the INSP sitrep fallback
   (SitRep N°184). No PDF in this repo has `downloaded_report: true`, so every INSP value here is a
   parse or a narrative quotation, not a read of the source document. The anchor is, however, exactly
   reproduced by an outside outlet this run.
3. **A rise in the testing denominator is treated as part of the reported-count mechanism, not as a
   nuisance to be divided out.** The median path therefore sits far above the constant-denominator
   estimator (#8 0.755). If sampling plateaus at ~578/day while positivity keeps falling, the
   realisation moves toward lo50–lo80; if capacity keeps rising and converts the 1,681-strong suspect
   backlog, it moves toward hi50–hi80.
4. **10 and 11 November have no laboratory line**, and they are the two highest-case days of the
   week, so the week's positivity is computed on five days (10.41 %) with the imputed seven-day
   sensitivity quoted (11.26 %). The conclusion is unchanged either way.
5. **Two disagreements with outside sources are carried openly** (§1a(iv)): the "Tshopo >42 days
   without a case" statement against four Tshopo confirmations in the series, and the three different
   community-death shares (over 65 % / nearly two-thirds / about one-third) against INSP's 59.6 %.
   I use the series and INSP, as the spec requires.
6. **North Kivu's 0.748 is damped hard toward 1** on the judgment that a documented, dated
   surveillance loss inside the window makes a large part of it detection rather than transmission.
   If that judgment is wrong — if North Kivu really did fall 25 % — the realisation lands in the
   lower quartile, which is exactly where the P05/P25 scenarios put it.
7. **CFR mechanism.** Deaths are modelled off same-window cases at 0.525–0.516, not off a lagged
   infection-fatality logic, because ~60 % of confirmed deaths here are post-mortem community
   confirmations for which death and case confirmation coincide; the ~40 % lagged fraction is
   quantified at ~+0.006 on the ratio on a 3 %/week declining curve (§4g).
8. **Vaccine and therapeutics enter the central fade only qualitatively.** Coverage is
   front-line-worker targeted (North Kivu 3,352 of whom 3,235 front-line providers; Ituri 3,368) and
   still short of targets; the in-repo position is that WHO regards ERVEBO as licensed for Zaire
   ebolavirus only and that efficacy against Bundibugyo in humans is unknown, with the Ituri and
   Tshopo programmes at research scale. Nothing in the repo quantifies a vaccine or therapeutic effect
   on reported incidence, so these contribute to the *direction* of the fade and to P05–P25 at +3/+4,
   not to a calculated effect size. **Outlook India (16 Nov) records Wellcome warning that financing
   and procurement must be settled before trial results arrive** — i.e. no near-term change in
   coverage is implied by the repo.
9. **North Kivu's 19 October restrictions and WHO's "brought under control" list (Mongbwalu,
   Nyankunde, Nizi, Rwampara, Butembo) enter the median only as part of the 0.975/0.965/0.955 fade.**
   The repo records the measures and the assessment but nothing quantifies adherence or effect.
10. **The attacks, the strikes, the blood stock-out, the laboratory failures, the lost contacts and
    the degraded burial performance are carried as width, not as a median adjustment.** No source
    quantifies the share of case-finding or of mortality they move.
11. **Mobility used qualitatively only.** The mirror is unchanged since 2026-07-27 for a sixteenth
    week; its only outbreak-overlapping layers end 2026-06-08. No mobility number enters a DRC-only
    count forecast.
12. **Too thin for a defensible separate forecast:** province-level series as standalone forecasts
    (the small provinces contributed 49 cases on a week in which one of their three laboratories was
    non-operational, so their 1.485 ratio is not extrapolated); the suspected series
    (`national_cumulative_suspected_deaths` stops 2026-07-11, `national_cumulative_suspected_cases`
    2026-08-04); the provincial community/in-care death split for the small provinces (the 12-death
    residual in §1a(iii)); the provincial *cumulative* case and death levels for 8–14 November, which
    the narrative does not quote; any spatial metapopulation forecast, for the mobility reasons above;
    and **15 and 16 November**, which are in the past but have no reported value anywhere in this
    repository and are therefore forecast rather than observed.
13. **Uganda, Kenya, France, Germany and Nigeria are not forecast here.** Uganda is `ended` (20 cases
    / 2 deaths, declared over 28 July 2026); Kenya discharged its last patient on 11 November and runs
    a 42-day countdown to 23 December; the others are exported/medevac records. Cross-border risk
    belongs to the spillover forecast.

## 7. Self-check

* **Ordering** `lo90 ≤ lo80 ≤ … ≤ lo10 ≤ median ≤ hi10 ≤ … ≤ hi90` holds on all 16 rows (each case
  row is monotone in the single latent draw z by construction; each death row adds a non-negative,
  non-decreasing-in-p add-on, so monotonicity survives — verified value by value against the tables
  in §4h and §4i); all values are **non-negative integers**.
* **`new` covers the bridging interval at +1 and 7 days at +2…+4** — the anchor 2026-11-14 is a
  Saturday, so the +1 window (15–22 Nov) is **8 days**; +2 (23–29 Nov), +3 (30 Nov – 6 Dec) and +4
  (7–13 Dec) are 7 days each; `days_from_anchor` = **8 / 15 / 22 / 29**.
* **Cumulative ≥ anchor everywhere** (minimum 11,763 ≥ 11,376 cases and 5,755 ≥ 5,568 deaths) and
  **non-decreasing across horizons** at every quantile (e.g. lo90 cases 11,763 → 12,057 → 12,312 →
  12,535; hi90 deaths 5,969 → 6,356 → 6,773 → 7,211).
* **`+1` cumulative = anchor + `+1` new at every quantile.** Worked: 11376+387 = 11763;
  11376+457 = 11833; 11376+512 = 11888; 11376+574 = 11950; 11376+677 = 12053; 5568+187 = 5755;
  5568+232 = 5800; 5568+269 = 5837; 5568+312 = 5880; 5568+401 = 5969. And
  `cumulative = anchor + Σ new` holds at every quantile at every horizon: e.g. median cases
  11376+512 = 11888, +437 = 12325, +422 = 12747, +403 = 13150; hi90 cases 11376+677 = 12053,
  +648 = 12701, +696 = 13397, +728 = 14125; lo90 deaths 5568+187 = 5755, +140 = 5895, +119 = 6014,
  +102 = 6116; median deaths 5568+269 = 5837, +228 = 6065, +219 = 6284, +208 = 6492; hi50 deaths
  5568+312 = 5880, +279 = 6159, +281 = 6440, +278 = 6718.
* **Interval widths increase with horizon.** Cases cumulative 90 % width **290 → 644 → 1,085 →
  1,590**; 50 % width **117 → 259 → 434 → 631**. Cases *new* 90 %: 290 → 354 → 441 → 505; 50 %:
  117 → 142 → 175 → 197. Deaths cumulative 90 %: **214 → 461 → 759 → 1,095**; 50 %: 80 → 172 →
  282 → 405. Deaths *new* 90 %: 214 → 247 → 298 → 336; 50 %: 80 → 92 → 110 → 123.
* **16 rows** (2 metrics × 2 types × 4 horizons), `country` = DRC on every row; header matches the
  required schema exactly:
  `forecast_date,anchor_date,days_from_anchor,country,metric,type,horizon,horizon_date,lo90,lo80,lo70,lo60,lo50,lo40,lo30,lo20,lo10,median,hi10,hi20,hi30,hi40,hi50,hi60,hi70,hi80,hi90`.
* **Benchmarks.** Implied Rt (US CDC average interval between cases 10–16 d, mid-point 13 d, from the
  four-week weekly factors of §4h): P05 ≈ **0.72**, P25 ≈ **0.85**, **P50 0.97 at +1 then 0.95**,
  P75 ≈ **1.06**, P95 ≈ **1.24** — the centre just below 1, the bottom inside the 2007 Uganda BDBV
  post-intervention credible interval (0.17–1.15), the top inside the 2007 pre-control interval
  (1.02–2.36) and below its 1.55 point estimate, and all far below the US CDC R0 of 2.51. Implied
  cumulative crude CFR at +4: 48.79 / 49.08 / 49.37 / 49.78 / 51.05 % against the observed 48.945 %.
  The upper case tail is reachable within the observed national laboratory throughput of ~578
  samples/day (P95 at +4 ≈ 18.0 % positivity, below the observed single-day maximum of 21.4 %); the
  lower tail (≈ 5.5 %) requires either near-elimination in the epicentres or a contraction in sample
  collection, and is flagged as such.
* Every figure above traces to one of the files listed in §1; the daily chain, the provincial splits,
  the community/intra-CTE death splits and the laboratory positives are each reconciled in §1a; no
  current-outbreak figure is carried from memory or from outside this repository. All arithmetic in
  this file was done by hand; no code was run. No operational biological, clinical or protocol detail
  from any source is used or restated; laboratory and treatment material enters only as
  population-level surveillance denominators and service-availability statements.
