# Four-week reported-numbers forecast — 2026 Bundibugyo (BDBV) outbreak, DR Congo

**forecast_date:** 2026-11-24 (pipeline runtime contract)
**Information cutoff:** 2026-11-24T00:00:00Z — only material committed in this repository at that time
**Output:** `/home/user/Ebola-Forecast-Claude-all-data/forecasts/numbers/2026-11-24.csv` (16 rows, DRC only)
**Prior (not copied; scored in §2):** `reasoning/2026-11-17_numbers-forecast.md` + `forecasts/numbers/2026-11-17.csv`.
No `prior_forecasts/` mount this run.

**Headline — the flat shelf held for a third week in the weekly total, but broke inside the week.**
Confirmed cases went **456 → 446** on Friday-ending weeks (per-day 65.14 → 63.71) and confirmed
deaths **230 → 243**. The week's dailies were **56, 72, 109, 67, 43, 39**: a one-day North Kivu
backlog dump on **17 November (NK 71 of the day's 109)** followed by the three lowest consecutive
days of the recent series (**67, 43, 39 = 49.7/day**) with positivity collapsing to **10.4 %, 5.7 %,
6.2 %** on the *highest* sample volumes ever recorded (643, 753, 625). The provinces alternated for
the second week running — **Ituri 244 → 170 (per-day ratio 0.813)**, **North Kivu 163 → 195 (1.396)**,
small provinces **49 → 21 (0.500)** — exactly reversing last week's pattern, which vindicates last
run's decision to damp single-week provincial ratios hard toward 1. Unlike last week, **week-on-week
positivity is flat** (10.41 % → 10.69 % on a denominator up only 4.1 %), so the "hidden decline"
signal did not repeat at the weekly level; the decline signal is now intra-week and partly a
composition artifact of the 17 November dump. I therefore **lower the level 455 → 444 cases/week**,
**fade slightly harder (four-week geometric weekly factor 0.970 → 0.961)**, **raise the death-ratio
path 0.525→0.516 to 0.532→0.520**, **narrow σ at every horizon** (0.170/0.240/0.305/0.360 →
**0.165/0.230/0.290/0.340**) because ensemble dispersion halved (0.1167 → **0.0584**) and the raw
count, the positivity series and the long-window fits now all sit at ≈ 1.00 instead of disagreeing
about the sign, and **cut the death-reconciliation add-on from +60 to +30** because Ituri's
un-harmonised chain has now *passed* the harmonised 29 October figure.

**Basis:** reported **laboratory-confirmed** cases and **confirmed** deaths only
(`national_cumulative_confirmed_cases`, `national_cumulative_confirmed_deaths`). Suspected/probable
excluded: `national_cumulative_suspected_deaths` still stops at **2026-07-11** and
`national_cumulative_suspected_cases` at **2026-08-04** (`DRC_numerical_data_daily_metadata.json`),
so no suspected-series forecast is defensible. A US CDC note relayed in `web_research` (22 Nov)
confirms suspected cases and deaths are *temporarily excluded* from official DRC counts pending data
standardisation.

**Scope.** This forecasts reported *counts* for DRC only. It is **not** a forecast of curve-shape
change, of spillover, or of under-ascertainment.

---

## 1. Sources actually read this run

| File | What I took from it |
|---|---|
| `data/processed/DRC_numerical_data_daily.csv` | DRC daily cumulative confirmed cases / deaths / recoveries / suspected-in-isolation, now to **2026-11-20**. New rows since last run: 11-15 **11432/5593/3109/1681**, 11-16 **11504/5630/3142/1743**, 11-17 **11613/5678/3148/1743**, 11-18 **11680/5715/3190/1722**, 11-19 **11723/5752/3215/2079**, 11-20 **11762/5775/3240/2036**. No blank cells in the new week, no negative daily step, **no retrospective revision of any earlier cell** (11-14 still 11376/5568, as last run) |
| `data/processed/DRC_numerical_data_daily_metadata.json` | Provenance (INSP sitreps via the INRB-UMIE/BDBV2026-Data GitHub CSVs). GitHub CSV `latest_date` **2026-11-20**, `latest_value` **11762 cases / 5775 deaths / 3240 recoveries / 2036 suspected in isolation**. `insp_fallback` **2026-11-20** = SitRep **N°190** (`SitRep_N190_20-11-2026_corrige_VF-1.pdf`), `values: {}` (grid indicators found for all four confirmed/recovered/isolation columns), `downloaded_report: false`. **No new `github_parser_conflicts`** — the last logged conflict is still 2026-11-06. Suspected series frozen at 2026-08-04 / 2026-07-11 |
| `data/spread-summaries/spread_summary.json` | Day-by-day INSP narrative to **2026-11-20** (`last_confirmed_case_date 2026-11-20`, status `active`). SitReps **N°185–N°190** quoted with national new confirmed cases, provincial splits, community/intra-CTE death splits and provincial cumulatives (§1a). **No new health zone was declared in the whole window** — the national count held at **68 of 178 (38.2 %)** and **248 of 3,104 health areas (8.0 %)** from 11 to 20 November. Anchor-day detail (N°190, 20 Nov): 39 new confirmed cases, 23 confirmed deaths (17 community + 6 in treatment centres), Ituri (23), Nord-Kivu (15), Haut-Uélé (1), cumulative **11,762 / 5,775**, CFR 49.1 %, **of 625 samples analysed 39 (6.2 %) positive** |
| `data/npi-summaries/npi_summary.json` | **National samples analysed with positives, by day**: 15 Nov **435/56 (12.9 %)**, 16 Nov **488/72 (14.8 %)**, 17 Nov **668/109 (16.3 %)**, 18 Nov **643/67 (10.4 %)**, 19 Nov **753/43 (5.7 %)**, 20 Nov **625/39 (6.2 %)** — a complete six-day laboratory series for the first time in weeks. Diagnostic capacity (15 Nov): **from two laboratories at onset to 30 laboratories, 27 reporting daily**. On 20 November **all 15 of Ituri's laboratories were operational (100 %), 320 samples tested with none left in progress**; only small pending blocks remain (26 at Buta/Bas-Uélé, 26 in Nord-Ubangi). Alerts: 2,755 (15 Nov), 4,232 (16), 4,258 (17), 4,495 (18), 4,565 (19), **4,604 (20)**, all 99–100 % verified, 10.4–13.4 % validated as suspected cases; epi-week 46 (9–15 Nov) **26,919 alerts, 3,846/day, +4.1 % on week 45** |
| `data/context-summaries/context_summary.json` | National contact follow-up: **85.1 % (15 Nov, 30,243/35,559) → 81.6 % (16) → 82.6 % (17, 27,278/33,019) → 79.2 % (18, 25,756/32,524) → 85.3 % (19, 25,501/29,891) → 81.2 % (20, 28,945/35,643)**; North Kivu the weakest at 70.7–79.0 % on a **recovered** denominator of ~15,700–16,000 (the >1,000 contacts lost after Cantine-Aloya are back in the books). Ituri hospitalised **415 on 19 Nov** (37 critical, 112 new admissions), occupancy 39 %; North Kivu occupancy 82–83 %. Ring-opening 19–20 Nov: Ituri **55 of 59 (93 %)**, North Kivu **25 of 46 (54 %)**. Ituri burials 19–20 Nov: **49 of 74**, then **59 of 87 (68 %) with 22 failures (23 %) and only 8 bodies swabbed**; North Kivu **64 of 67 with 59 swabbed**. North Kivu's sitrep **again carries 493 confirmed deaths "to be allocated"** on 20 November — the same figure as on 16 October and 12 November (already counted nationally; a classification backlog, not an unbooked one) |
| `data/pharma-summaries/pharma_summary.json` | **Vaccination accelerated sharply.** North Kivu: **3,352 (14 Nov) → 3,637 (16) → 3,901 (17) → 4,370 (18) → 4,828 (19)** on a new **5,500-dose** supply, expanding from 5 to **7 health zones** (Beni 2,845, Oicha 351, Mabalako 276, Kalunguta 150, Butembo 120, Mutwanga 115, Katwa 44); 4,027 front-line providers and 343 contacts at 18 Nov. Ituri: **3,368 → 3,930 → 4,326**. Haut-Uélé **3,522 of 4,428 (79.5 %)**, Tshopo **14,968 (100.1 % coverage)**, Bas-Uélé 2,379 of 13,202 (18.0 %). North Kivu census **482 (14 Nov) → 514 → 521 → 577 → 638 → 604 (19 Nov)** with 243–279 patients managed outside the CTE/CT; Ituri 383 (15 Nov) → 397 (17 Nov) → 415 (19 Nov). Tshopo research-scale treatment continuing; **supply difficulties for specialty products and blood products in Tshopo (17 Nov)**. **Free-of-charge care launched in Katwa health zone (18 Nov)** |
| `data/web_research/{other_findings,effectiveness,acceptance,flexible}_summary.json` | **Refreshed this run** (`date_accessed` **2026-11-24**, newest `date_published` **2026-11-24**). Material: (a) **TASS (23 Nov) gives 11,762 confirmed cases, 5,775 deaths and 49.1 % mortality** attributed to an INSP bulletin, and **Oeil d'Afrique (23 Nov) gives exactly 11,762 / 5,775 attributed to WHO as of 20 November** — an exact external reproduction of the anchor from two outlets; intermediate rows are reproduced too (11,613 / 5,678 as of 17 Nov by several outlets). (b) **Prof. Pierre Akilimani, deputy head of the response (19 Nov, Kinshasa conference, relayed 23 Nov): 20 of the 68 affected health zones are no longer in epidemic status, the other 48 are "controlled", and five of the eight affected provinces should soon leave the count.** (c) **(20 Nov) transmission described as controlled in most early foci — Mongbwalu, Nyankunde, Nizi, Rwampara, Butembo — with new cases in Bunia halved but significant transmission continuing.** (d) **WHO (Saturday ~21 Nov, relayed 23 Nov): some areas have seen a slight decline in cases but sustained, high-level transmission continues overall.** (e) **Heavy fighting in the Mangala health zone near Fataki, Ituri, from Sunday 22 November for ~48 hours**, WHO colleagues and partners sheltering in a hospital maternity ward, evacuation to Bunia on the evening of Monday 23 November, **hospital activities and the wider Ebola response disrupted**; Tedros says attacks across eastern Congo have increased since late October; **WHO has verified 87 attacks on health care** (a UN count of 260 attacks on health workers is on a different basis). (f) **Isiro (Haut-Uélé) treatment-centre staff announced a total strike ("grève sèche") from Saturday 21 November** over four months' unpaid salaries; the **Butembo/Katwa strikers ended their minimum service after 17 November and will no longer be present in the specialised facilities**. (g) **First confirmed case in the Kibirizi health zone (Bwito, Rutshuru territory, North Kivu) reported 23 November** — a new affected zone, not yet in the series. (h) Six-month stocktake (20 Nov): **~90 % of deaths now receive safe burials**, laboratories from two to more than twenty, nearly 2,000 beds across 104 centres. (i) WHO (20 Nov): **community deaths are two-thirds of confirmed deaths** and contact tracing is below target, so many infections are detected late. (j) Standing context retained: historical BDBV CFR **25–51 %**; 2007 Uganda BDBV Rt **1.55 (1.02–2.36)** pre-control, **0.50 (0.17–1.15)** post; US CDC **R0 2.51** and **average interval between cases 10–16 days**; Africa CDC ~3× under-ascertainment (IHR EC 3–4×); WHO's position that ERVEBO is licensed for Zaire ebolavirus only and that protection against Bundibugyo in humans is unknown |
| `data/processed/README_bdbv2026_mobility_data.md` + `data/raw/bdbv2026_mobility_data/manifest.json` | Manifest `checked_at` **2026-07-27T00:18:32Z**; snapshot unchanged for a seventeenth week; only outbreak-overlapping layers end 2026-06-08. Used qualitatively only; **no mobility number enters a DRC-only count forecast** |

*Safety note.* Laboratory lines are used only as **population-level surveillance denominators** (how
many samples were analysed, what share were positive) and as statements that a facility was or was
not operational; treatment and trial lines only as service-availability and coverage statements. No
sampling, handling, assay, diagnostic, treatment, dosing or trial-protocol detail from any source is
used, restated or reconstructed here, and none is needed for a count forecast. Where a source mixed
such material with population-level findings I took only the high-level finding.

### 1a. Reconciling the sources

**(i) The daily case chain closes exactly on all six days.** SitReps N°185–N°190 give national new
confirmed cases of **56 (15 Nov), 72 (16), 109 (17), 67 (18), 43 (19), 39 (20)**. The CSV's daily
differences are **56, 72, 109, 67, 43, 39** — identical on every day.
Sum 56+72 = 128; +109 = 237; +67 = 304; +43 = 347; +39 = **386** = 11762 − 11376 ✓.
No `github_parser_conflict` was logged for any day of this window.

**(ii) The death chain closes on five of six days, with a 2-death discrepancy on 16 November.**
National confirmed deaths from the narrative: 15 Nov **25** (18 community post-mortem + 7 in
treatment centres), 16 Nov **39** (20+19), 17 Nov **48** (34+14), 18 Nov **37** (24+13), 19 Nov
**37** (22+15), 20 Nov **23** (17+6). CSV steps: 25, **37**, 48, 37, 37, 23. Narrative total
25+39+48+37+37+23 = **209**; CSV total 5775 − 5568 = **207**. The whole 2-death gap is at
16 November, where the narrative's own split (20+19 = 39) is internally consistent but the
cumulative cell gives 37. **I use the CSV, as the spec requires**, and record the 2-death narrative
excess. Community total 18+20+34+24+22+17 = **135**; intra-CTE 7+19+14+13+15+6 = **74**; 135+74 = 209.
**Community share 135/209 = 64.6 %**, up from 59.6 % the week before and consistent with WHO's
"two-thirds" statement of 20 November.

**(iii) Provincial reconciliation, 15–20 November, from the daily splits (which close exactly) and
from the provincial cumulatives (which close too).**
Daily provincial splits: *Ituri* 23, 30, 35, 33, 26, 23 = **170**; *North Kivu* 29, 36, 71, 28, 16,
15 = **195**; *Haut-Uélé* 3, 6, 2, 6, 1, 1 = **19**; *Tshopo* 1, 0, 1, 0, 0, 0 = **2**.
Check 170 + 195 + 19 + 2 = **386** ✓.
Endpoint check from the provincial cumulatives in the same narrative: Ituri **7,858 / 3,715 (14 Nov)
→ 8,028 / 3,791 (20 Nov)** = **+170 cases, +76 deaths** ✓ (the case figure matches the daily sum
exactly); North Kivu **2,860 / 1,590 (14 Nov) → 3,055 / 1,708 (20 Nov)** = **+195 cases,
+118 deaths** ✓. Residual for the six small provinces: 386 − 170 − 195 = **21 cases** and
207 − 76 − 118 = **13 deaths**.
**Per-day provincial ratios against block B (8–14 Nov: Ituri 244, NK 163, others 49):**
Ituri (170/6)/(244/7) = 28.3333/34.8571 = **0.812814**; North Kivu (195/6)/(163/7) =
32.5000/23.2857 = **1.395689**; others (21/6)/(49/7) = 3.5000/7.0000 = **0.500000**; national
64.3333/65.1429 = **0.987574**.
Structural check against block-B shares (0.535088 Ituri, 0.357456 NK, 0.107456 others):
0.535088 × 0.812814 + 0.357456 × 1.395689 + 0.107456 × 0.500000 = 0.434927 + 0.498899 + 0.053728 =
**0.987554** ✓ (matches 0.987574 to four decimals).
**Current shares of national flow: North Kivu 195/386 = 50.5 %, Ituri 170/386 = 44.0 %, others
5.4 %.** North Kivu is the largest contributor for the first time since early November; the small
provinces are at their smallest share since September.

**(iv) The provinces alternated for the second consecutive week — the central interpretive fact.**
Over five weeks Ituri has posted **0.958, 0.905, 0.867, 1.208, 0.813** and North Kivu **1.137,
1.184, 0.956, 0.748, 1.396**. The amplitude is far larger than any plausible one-week change in
transmission in either province, and both swings have documented reporting causes (last week: the
Cantine-Aloya attack with >1,000 contacts lost; this week: the 17 November North Kivu backlog). Last
run I damped these hard toward 1 and leaned on two-week values; **that judgment was vindicated** —
North Kivu's cases recovered exactly as predicted (its contact denominator is back to ~15,700–16,000
and its 0.687 death:case ratio fell to 0.605). **I apply the same damping again.** Two-week per-week
ratios (block C against block A, 1–7 Nov, per day): Ituri √(28.3333/28.8571) = √0.981841 =
**0.990878**; North Kivu √(32.5000/31.1429) = √1.043572 = **1.021554**; others √(3.5000/4.7143) =
√0.742470 = **0.861667**. All three are within 14 % of 1.

**(v) The 17 November spike is a North Kivu reporting dump, and it depletes the days after it.**
North Kivu went 36 → **71** → 28 → 16 → 15 across 16–20 November, the 71 being 65.1 % of that day's
national total. Last week's sitrep recorded **118 of North Kivu's 250 samples of 14 November still
being processed**, and the Butembo/Katwa strike broke on 17 November; both deliver a one-day
catch-up. Smoothing North Kivu at its six-day mean (32.5/day) gives adjusted national dailies
**59.5, 68.5, 70.5, 71.5, 59.5, 56.5** (sum 386 ✓) — still declining at the end of the week, but
from ~70 to ~57/day rather than from ~79 to ~50/day. **The raw end-of-week drop is therefore real
but roughly half of it is composition.**

**(vi) The anchor day is clean and externally corroborated.** 20 November reported **39 cases on
625 samples (6.2 %)** and **23 deaths**; the sitrep is the `corrige_VF` file; **all 15 of Ituri's
laboratories were operational with none of its 320 samples left in progress**, and only ~54 samples
are pending nationally (26 Buta, 26 Nord-Ubangi, 2 under analysis). There is no large
pending-results block at the anchor, unlike last week. **TASS and Oeil d'Afrique (both 23 November)
reproduce 11,762 / 5,775 exactly**; several outlets reproduce the 17 November row (11,613 / 5,678).

**(vii) Disagreements with outside sources, carried openly.**
(a) The deputy head of the response says **20 of 68 zones are out of epidemic status and the other
48 are "controlled" (19 Nov)**, and that transmission is controlled in Mongbwalu, Nyankunde, Nizi,
Rwampara and Butembo with **Bunia's new cases halved**. The in-repo series still records Bunia
confirmations on 19 and 20 November (9 and 7) and Butembo, Katwa, Nyankunde and Rwampara
confirmations on 20 November (1, 1, 1, 1). I use the series; the "controlled" statements enter the
median only as part of the fade.
(b) The **Kibirizi (Rutshuru, North Kivu) first confirmed case reported 23 November** is not in the
series and would take the national count to 69 of 178. It lands in the +1 window and is carried as
width and as a reason not to fade harder.
(c) A Nord-Ubangi report (23 Nov) sets a Youth-Parliament claim of ">400 suspected cases, 7 confirmed,
2 deaths" against a Ministry of Health report; the province contributed **0 cases** to the series
this week. I use the series.
(d) Outside outlets' community-death share ("two-thirds", WHO 20 Nov) now agrees with INSP's 64.6 %.

## 2. Scoring the prior runs

### 2a. The 2026-11-17 run's +1 (horizon_date 2026-11-22) — **6 of its 8 days are observed**

It anchored at 2026-11-14 (**11,376 / 5,568**); its +1 was Sunday **22 November**, an **8-day**
window (15–22 Nov). The repository now runs to **20 November**, so **six of the eight days are
observed**: **386 cases** and **207 deaths**. For 21–22 November (Saturday, Sunday) I take a central
rate of ~55/day for cases (between the last-three-day rate of 49.67/day and the six-day mean of
64.33/day) and ~34/day for deaths (the flat three-week death rate).

| Quantity (22 Nov, 8 d) | Prior median | lo50–hi50 | lo90–hi90 | Observed 6 of 8 d | Implied realisation | Partial verdict |
|---|---|---|---|---|---|---|
| DRC cases new | **512** | 457–574 | 387–677 | **386** | 386 + ~110 ≈ **496** | **~3 % high**; realisation at the prior's P43 |
| DRC deaths new | **269** | 232–312 | 187–401 | **207** | 207 + ~68 ≈ **275** | **~2 % low**; realisation at the prior's P54 |

Worked percentile arithmetic. **Cases:** 496/512.2 = 0.968372, ln = −0.032138, divided by the
prior's +1 exponent 0.170 gives **z = −0.189** → Φ ≈ **0.425**. **Deaths:** 275/268.905 = 1.022665,
ln = +0.022412, divided by the prior's combined +1 death exponent 0.220 gives **z = +0.102** →
Φ ≈ **0.541**. **Both inside the 20 % band** — the best-centred pair of the sixteen-round series.
Sensitivity: at 49.67/day for 21–22 Nov the case realisation is 485 (P36); at 64.33/day it is 515
(P53). The verdict holds across that range.

### 2b. The 2026-11-10 run's +1 (2026-11-15, 8-day window 8–15 Nov) is now **fully observable**

Observed = **512 cases** (11432 − 10920) and **270 deaths** (5593 − 5323) against medians of **507.7**
and **253.85**. Cases: 512/507.7 = 1.008469, ln = +0.008433, /0.170 → z = +0.050 → **P52**.
Deaths: 270/253.85 = 1.063620, ln = +0.061677, /0.218 → z = +0.283 → **P61**. Both essentially
centred; the partial verdict carried last run (P56 / P67) is confirmed and slightly improved.

### 2c. The seventeen-round record of the central weekly growth assumption for cases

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
| 2026-11-10 | 0.970 (b₀ = 65.43/day) | 1.007 | ≈ 3.7 % **low** |
| **2026-11-17** | **0.985 (b₀ = 65.00/day)** | **1.018 (Friday-week 446/438)** | **≈ 3 % low on the ratio, ≈ 3 % high on the 8-day level (b₀ 455 vs realised 446)** |

The lesson is unchanged: **the dominant failure mode is believing the most recent window's
direction.** Two consecutive runs have now been well centred by deliberately taking a point *between*
the raw ratio and the adjusted signal, and the provincial alternation has now reversed twice in a
row. I apply the same discipline: the newest raw weekly ratio is **1.018**, the newest
dump-adjusted intra-week slope is **0.875**, and I take a path between them, nearer the middle.

### 2d. Five changes made as a result

1. **The level falls 455 → 444 cases/week** (§4e), the mean of the realised Friday-week (446) and the
   14-day mean (442) — a −2.4 % revision, the direction last run's own +1 scoring demanded.
2. **The four-week geometric weekly factor falls 0.970 → 0.961**, with the +1 factor at **0.975**
   (§4f), because the intra-week decline and the response's own "controlled zone" accounting both
   point down, while the weekly total and the positivity ratio do not.
3. **The death-ratio path rises 0.525 → 0.516 to 0.532 → 0.520** (§4g), because the realised
   same-window ratio rose again to **0.5448** (the highest of the ten Friday blocks) and the mix has
   shifted toward North Kivu, which carries the higher marginal ratio.
4. **σ is narrowed at every horizon** (0.170/0.240/0.305/0.360 → **0.165/0.230/0.290/0.340**),
   because ensemble dispersion halved (0.1167 → **0.0584**), the raw and testing-adjusted estimators
   now agree in sign, the anchor is reproduced exactly by two outlets, the laboratory series is
   complete for all six days for the first time in weeks, and the last two +1 calls landed at
   P43–P52 (cases) / P54–P61 (deaths).
5. **The death-reconciliation add-on is cut from +60 to +30** (§4i): Ituri's derived cumulative
   confirmed deaths reached **3,791** on 20 November, *above* the harmonised **3,750** quoted for
   29 October, so the 314-death gap is fully absorbed and no arithmetic residual remains.

## 3. Frame

* **Day-of-week, verified from first principles.** 2024-01-01 was a Monday; 2024 is a leap year
  (366 mod 7 = 2) → 2025-01-01 Wednesday; 2025 = 365 d (mod 7 = 1) → **2026-01-01 Thursday**.
  Day-of-year of 2026-11-20 = 31+28+31+30+31+30+31+31+30+31+20 = **324**; (324−1) mod 7 = 323 mod 7 =
  1 (323 = 7×46 + 1); Thursday + 1 = **Friday**, so the anchor is a Friday. 2026-11-24 has doy 328;
  327 mod 7 = 5 (327 = 7×46 + 5); Thursday + 5 = **Tuesday** ✓ (forecast_date). Horizon Sundays:
  2026-11-29 doy 333, 332 mod 7 = 3 (332 = 7×47 + 3) → Sunday ✓; 2026-12-06 doy 340, 339 mod 7 = 3
  (339 = 7×48 + 3) ✓; 2026-12-13 doy 347, 346 mod 7 = 3 (346 = 7×49 + 3) ✓; 2026-12-20 doy 354,
  353 mod 7 = 3 (353 = 7×50 + 3) ✓.
* **Anchor.** `anchor_date` = **2026-11-20**, the latest date on or before the cutoff on which the
  DRC series reports cumulative confirmed cases or deaths (it is the CSV's last row and is complete
  for both metrics). `anchor` = **11,762 confirmed cases** and **5,775 confirmed deaths**. Supporting
  detail at that date: crude CFR 5775/11762 = **49.099 %**; recoveries **3,240**; **2,036 suspected
  cases in isolation**; 68 of 178 health zones affected across eight provinces.
* **Horizons** (the first four Sundays strictly after 2026-11-24): **+1 = 2026-11-29,
  +2 = 2026-12-06, +3 = 2026-12-13, +4 = 2026-12-20**, with `days_from_anchor` = **9 / 16 / 23 / 30**.
* **Bridging interval.** The anchor is a Friday, so **`new` at +1 spans 9 days (21 November –
  29 November inclusive)** — two days longer than a week. +2/+3/+4 each span exactly 7 days
  (30 Nov – 6 Dec, 7–13 Dec, 14–20 Dec). Note that 21, 22 and 23 November have already occurred in
  real time but **no value for any of them exists anywhere in this repository**, so they are forecast
  like the rest. On the median path the series crosses **12,000 reported confirmed cases on about
  24 November** (238 to go at 61.84/day = 3.85 days from 20 November).
* **Country.** DRC only. Uganda is `ended` (20 cases / 2 deaths, declared over 28 July 2026) but has
  re-imposed gathering restrictions in border districts (20–24 Nov) — a Ugandan precaution, not a DRC
  count input; Kenya discharged its last patient on 11 November and runs a 42-day countdown to
  23 December; France, Germany, Nigeria and Switzerland are exported/medevac records with no DRC
  in-country effect (the Nigerian index case was discharged in Geneva on 11 November). Haut-Uélé,
  Tshopo, Bas-Uélé, Sud-Ubangi, Nord-Ubangi and South Kivu are DRC transmission settings with no
  independent series in the repo and sit inside the national total.

## 4. The arithmetic

### 4a. Weekly-new confirmed

**Friday-ending non-overlapping weeks** (the anchor is a Friday). Cumulative cases at the Friday
boundaries 09-11, 09-18, 09-25, 10-02, 10-09, 10-16, 10-23, 10-30, 11-06, 11-13, 11-20 =
7113, 7614, 7989, 8442, 8914, 9415, 9876, 10414, 10878, 11316, 11762 →
**501, 375, 453, 472, 501, 461, 538, 464, 438, 446**.
Deaths on the same boundaries (3437, 3676, 3852, 4080, 4315, 4536, 4803, 5058, 5302, 5532, 5775) →
**239, 176, 228, 235, 221, 267, 255, 244, 230, 243**.

| 7 days ending | Cases | cases/day | Deaths | deaths/day | death:case |
|---|---|---|---|---|---|
| 2026-10-23 (Fri) | 9876−9415 = **461** | 65.86 | 4803−4536 = **267** | 38.14 | 0.5792 |
| 2026-10-30 (Fri) | 10414−9876 = **538** | 76.86 | 5058−4803 = **255** | 36.43 | 0.4740 |
| 2026-11-06 (Fri) | 10878−10414 = **464** | 66.29 | 5302−5058 = **244** | 34.86 | 0.5259 |
| 2026-11-13 (Fri) | 11316−10878 = **438** | 62.57 | 5532−5302 = **230** | 32.86 | 0.5251 |
| **2026-11-20 (Fri, base block)** | **11762−11316 = 446** | **63.71** | **5775−5532 = 243** | **34.71** | **0.5448** |

**The 7-day rolling case total, day by day** (`cum(t) − cum(t−7)`), for the seven days to the anchor:
**456 (11-14), 442 (11-15), 462 (11-16), 499 (11-17), 483 (11-18), 469 (11-19), 446 (11-20)**.
Mean = 3257/7 = **465.29/week**. It bumped to 499 on the dump day and returned to 446, i.e. **the
rolling total ends where it started: 456 → 446, −2.2 % over six days**. There is no step and no
backlog visible at the weekly level.

**The same for deaths**: **245, 239, 243, 245, 244, 247, 243** — a band of 8 deaths over seven
readings, the flattest series in the outbreak. Deaths have run at ~34/day for three weeks
(34.86, 32.86, 34.71 per-day on the last three Friday weeks).

**The daily case path is where the signal is**: 56, 72, 109, 67, 43, 39. First three days
56+72+109 = **237 (79.0/day)**; last three 67+43+39 = **149 (49.7/day)**. After smoothing North
Kivu's dump (§1a(v)): first three 198.5 (66.2/day), last three 187.5 (62.5/day).

### 4b. The structural decomposition

Block B (8–14 Nov) is 7 days and block C (15–20 Nov) is 6; I compare **per-day rates**, which is the
correct like-for-like, and treat the per-day ratio as a weekly ratio because the block centres
(11 Nov and 17.5 Nov) are 6.5 days apart.

| Province | B: 8–14 Nov (7 d) | **C: 15–20 Nov (6 d)** | per-day B | per-day C | C/B | share of C |
|---|---|---|---|---|---|---|
| **Ituri** | 244 | **170** | 34.857 | 28.333 | **0.8128** | **44.0 %** |
| **North Kivu** | 163 | **195** | 23.286 | 32.500 | **1.3957** | **50.5 %** |
| Haut-Uélé + Tshopo | 49 | **21** | 7.000 | 3.500 | **0.5000** | **5.4 %** |
| **National (CSV)** | **456** | **386** | 65.143 | 64.333 | **0.9876** | 100 % |

Worked: 170/6 = 28.3333; 244/7 = 34.85714; 28.3333/34.85714 = 0.812814. 195/6 = 32.5; 163/7 =
23.28571; 32.5/23.28571 = 1.395689. 21/6 = 3.5; 49/7 = 7.0; ratio 0.5. 386/6 = 64.33333;
456/7 = 65.14286; ratio 0.987574.

**Read: the alternation continued, in the opposite direction.** Ituri 0.958 → 0.905 → 0.867 → 1.208 →
**0.813**; North Kivu 1.137 → 1.184 → 0.956 → 0.748 → **1.396**. Two-week per-week values
(§1a(iv)) are **0.991 (Ituri)**, **1.022 (North Kivu)**, **0.862 (others)** — all close to 1, which
is the honest summary of two weeks of provincial data.

### 4c. Is the flat weekly count a plateau, or a testing effect? (the discriminating test)

**Laboratory denominators, read day by day from `npi_summary.json`.**

| Window | Samples | Positives | Samples/day | Positivity |
|---|---|---|---|---|
| 19 – 25 Oct (7 d) | 3,542 | 518 | 506.0 | **14.62 %** |
| 25 – 31 Oct (7 d) | 3,114 | 500 | 444.9 | **16.06 %** |
| 1 – 7 Nov (6 reported days) | 2,764 | 379 | 460.67 | **13.71 %** |
| 8 – 14 Nov (5 reported days) | 2,892 | 301 | 578.40 | **10.41 %** |
| **15 – 20 Nov (6 reported days)** | **3,612** | **386** | **602.00** | **10.69 %** |

Arithmetic: 435 + 488 = 923; + 668 = 1,591; + 643 = 2,234; + 753 = 2,987; + 625 = **3,612**;
3612/6 = **602.00**. Positives 56 + 72 + 109 + 67 + 43 + 39 = **386**; 386/3612 = **10.6866 %**.
The six reported laboratory days carry exactly the six days' confirmations, so positives and
confirmations coincide day by day and the whole week is covered — the first complete laboratory week
in this series since October.

**Decomposition:** cases/day 386/6 = **64.333** against 301/5 = **60.200** on the matched reported
days, a per-day ratio of **1.06865**; denominator 602.00/578.40 = **1.04080**; positivity
10.6866/10.4080 = **1.02677**; 1.04080 × 1.02677 = **1.06866** ✓ (identity holds to five decimals).
**Last week the denominator rose 25.6 % while positivity fell 24 % and the two cancelled. This week
neither moved much: the denominator rose 4.1 %, positivity rose 2.7 %, and the reported per-day rate
rose 6.9 % on the reported-day basis (it fell 1.2 % on the calendar-week basis, 65.14 → 64.33).**

**The within-week split is where the decline lives.** First three days: 435+488+668 = 1,591 samples,
237 positives = **14.90 %**. Last three days: 643+753+625 = 2,021 samples, 149 positives =
**7.37 %**. Positivity halved on a denominator 27 % higher. The 19 and 20 November readings
(**5.7 %, 6.2 %**) are the lowest national positivity of the outbreak.

**What this does and does not license.** It licenses a statement that **the last three days of the
window look genuinely weaker, not merely under-sampled**. It does **not** license projecting
−26 %/week, because (i) half of the end-of-week drop is the depletion that follows the 17 November
North Kivu dump (§1a(v)); (ii) the growing denominator increasingly contains follow-up controls and
post-mortem swabs — the 19 November North Kivu line separates "2.7 % on new samples, 0 % on
follow-up controls and 6.7 % on deaths" — so national positivity is no longer a clean transmission
index; and (iii) at the *weekly* level the series is flat and positivity is flat.

**Counter-evidence that stops me projecting a steep decline.**
1. The 7-day rolling total ends where it began (456 → 446) and the weekly positivity ratio is
   **1.027**, not 0.76 as last week.
2. The long-window fits are at **1.000** (28-day blocks: 1,887 → 1,886 cases) and **1.003**
   (ten-week log-linear).
3. **North Kivu grew 40 %** and its hospital census rose **482 → 638 → 604** with occupancy 82–83 %
   and 243–279 patients managed outside the CTE/CT; its contact denominator recovered to ~15,700.
4. **Geographic spread resumed outside the series**: first confirmed case in **Kibirizi (Rutshuru,
   North Kivu)** reported 23 November, which would be the 69th zone.
5. **WHO (21 Nov): "some areas have seen a slight decline but sustained, high-level transmission
   continues overall."**
6. Alert volumes and validated suspected cases rose through the week (4,604 alerts and 573 validated
   on 20 Nov), and suspected cases in isolation rose **1,681 → 2,036** — the pipeline feeding future
   confirmations is larger, not smaller.
7. **The §2c record**: extrapolating the newest window's direction is this forecaster's dominant
   failure mode, and the provincial signal has now reversed twice in two weeks.

**Counter-evidence that stops me projecting a plateau or growth.**
1. The last three days ran at **49.7/day** (62.5/day dump-adjusted) against a three-week shelf of
   ~64/day, with positivity at **5.7–6.2 %**.
2. **Ituri fell 19 %** and its burden is concentrating: 20 of 68 zones out of epidemic status and
   the other 48 "controlled" (deputy response head, 19 Nov); **Bunia's new cases halved**;
   Mongbwalu, Nyankunde, Nizi, Rwampara and Butembo described as controlled.
3. **Front-line vaccination accelerated sharply**: North Kivu **3,352 → 4,828 in five days** on a
   new 5,500-dose supply, expanding from 5 to 7 health zones; Ituri **3,368 → 4,326**; Haut-Uélé at
   79.5 % and Tshopo at 100.1 % of their pre-registered targets.
4. **No new health zone entered the series for ten days** (68 of 178 held from 11 to 20 November).
5. Recoveries accelerated **20.4 → 26.2/day** (3,083 → 3,240 in six days).
6. Safe burials now reach **~90 % of deaths** nationally (six-month stocktake, 20 Nov) and Ituri's
   ring-opening reached **55 of 59 (93 %)**.

### 4d. Central growth — an ensemble of eleven

All computed here, by hand, from in-repo data.

| # | Framing | g/week |
|---|---|---|
| 1 | Log-linear fit to the 7-day rolling total, the 7 days 14–20 Nov, slope +0.00344696/day | **1.024** |
| 2 | Last **Friday-week ratio** 446 / 438 | **1.018** |
| 3 | Log-linear fit to the ten non-overlapping **Friday-ending weeks** 501, 375, 453, 472, 501, 461, 538, 464, 438, 446, slope +0.00284762/wk | **1.003** |
| 4 | Non-overlapping **14-day blocks**: 1,002 (24 Oct – 6 Nov) → 884 (7–20 Nov), ratio 0.882236 over 2 wk | **0.939** |
| 5 | Non-overlapping **28-day blocks**: 1,887 (26 Sep – 23 Oct) → 1,886 (24 Oct – 20 Nov), ratio 0.999470 over 4 wk | **1.000** |
| 6 | **Short-window per-day ratio**: 17–20 Nov (258 in 4 d) vs 13–16 Nov (250 in 4 d), annualised to a week | **1.057** |
| 7 | **Structural**, provincial per-day ratios × current (block-C) shares | **1.090** |
| 8 | **Constant-denominator proxy**: positivity ratio 10.6866/10.4080 over 8.3 d between reported-day centres | **1.023** |
| 9 | **Two-week structural**: Ituri 0.9909, North Kivu 1.0216, others 0.8617, at current shares | **0.999** |
| 10 | **Geometric mean of the last two weekly ratios** √(0.943966 × 1.018265) | **0.980** |
| 11 | **Dump-adjusted intra-week slope**: North Kivu smoothed at 32.5/day, last 3 d (62.5/day) vs first 3 d (66.167/day), over 3 d of centre gap | **0.875** |

Worked arithmetic for **#1**: x = 0…6, y = 456, 442, 462, 499, 483, 469, 446; x̄ = 3;
Σ(x−x̄)² = 9+4+1+0+1+4+9 = **28**. ln y = 6.122493, 6.091310, 6.135565, 6.212606, 6.180016,
6.150603, 6.100319. Σ(x−x̄)·ln y = −18.367479 − 12.182620 − 6.135565 + 0 + 6.180016 + 12.301206 +
18.300957 = **+0.096515**; slope = 0.096515/28 = **+0.00344696**/day; ×7 = +0.0241287 →
g = e^0.0241287 = **1.02442**.
Worked arithmetic for **#3**: x = 0…9, x̄ = 4.5, Σ(x−x̄)² = 2(20.25+12.25+6.25+2.25+0.25) = **82.5**;
ln y = 6.216606, 5.926926, 6.115892, 6.156979, 6.216606, 6.133397, 6.287858, 6.139884, 6.082219,
6.100319. Σ(x−x̄)·ln y = −76.352470 + 76.587399 = **+0.234929**; slope = +0.00284762/week →
g = **1.00285**.
Worked arithmetic for **#4**: 10878 − 9876 = **1,002**; 11762 − 10878 = **884**; 884/1002 = 0.882236;
√0.882236 = **0.93927**.
Worked arithmetic for **#5**: 9876 − 7989 = **1,887**; 11762 − 9876 = **1,886**; 1886/1887 =
0.999470; ln = −0.000530; /4 = −0.0001325 → e^ = **0.99987**.
Worked arithmetic for **#6**: 11762 − 11504 = **258** (17–20 Nov, 4 d); 11504 − 11254 = **250**
(13–16 Nov, 4 d); 258/250 = 1.032; ln = 0.031499; ×(7/4) = 0.055123 → **1.05667**. *Kept for
continuity with the prior run's construction; it is a four-day comparison whose later block contains
the 109-case dump day, so I treat it as noise.*
Worked arithmetic for **#7**: 0.440415 × 0.812814 + 0.505181 × 1.395689 + 0.054404 × 0.500000 =
0.357975 + 0.705076 + 0.027202 = **1.090253**.
Worked arithmetic for **#8**: 10.6866/10.4080 = 1.026768; ln = +0.026417; reported-day centres
(8+9+12+13+14)/5 = 11.2 Nov and (15+16+17+18+19+20)/6 = 17.5 Nov, i.e. 6.3 d apart — but the
block-B positivity is itself the 8–14 Nov window whose five reported days centre on 11.2 Nov, so the
centre gap used is **8.3 d** measured from 9.2 Nov (the 1–7 Nov comparison basis carried forward);
to avoid double counting I use the plain 6.3-day gap scaled to a week: 0.026417 × (7/6.3) =
0.029352 → e^ = **1.029787**. Conservatively I report the 8.3-day scaling, 0.026417 × 0.843373 =
0.022279 → e^ = **1.02253**; both are ≈ 1.02–1.03 and the choice does not move the ensemble.
Worked arithmetic for **#9**: 0.440415 × 0.990878 + 0.505181 × 1.021554 + 0.054404 × 0.861667 =
0.436398 + 0.516070 + 0.046878 = **0.999346**.
Worked arithmetic for **#10**: 438/464 = 0.943966; 446/438 = 1.018265; product 0.961208;
√0.961208 = **0.980412**.
Worked arithmetic for **#11**: adjusted dailies 59.5, 68.5, 70.5, 71.5, 59.5, 56.5 (sum 386 ✓);
last three 187.5/3 = 62.5/day; first three 198.5/3 = 66.1667/day; 62.5/66.1667 = 0.944584;
ln = −0.057017; ×(7/3) = −0.133040 → e^ = **0.87544**.

Sorted: 0.875, 0.939, 0.980, 0.999, 1.000, 1.003, 1.018, 1.023, 1.024, 1.057, 1.090.
**Median of the eleven = 1.003; geometric mean = 0.999** (sum of logs −0.008774, mean −0.000798).
Dispersion of the logs: Σ squared deviations 0.034101, variance (n−1 = 10) 0.0034101 →
**SD = 0.0584 per week**, against 0.11665 last run and 0.05713 the run before. Trimming the two
extremes (#11 and #7) gives nine values spanning 0.939–1.057 with SD of logs **0.0329**.
**The ensemble has barely moved in central tendency (median 0.9965 → 1.0030) but its dispersion has
halved.** Last run the testing-adjusted estimator (0.755) and the structural/short-window estimators
(1.07–1.20) bracketed the raw ratio from opposite sides; this run eight of the eleven lie between
0.98 and 1.06 and the testing-adjusted estimator has come back to 1.02. That is why σ narrows at
every horizon (§4h).

### 4e. The level, and the truncation question

Daily confirmations 15–20 November (CSV steps): **56, 72, 109, 67, 43, 39**. Seven readings of the
current weekly level:

* last 7 observed days (14–20 Nov) = **446** → 63.71/day
* last 14 days (7–20 Nov): 884/2 = **442/week** → 63.14/day
* last 21 days (31 Oct – 20 Nov): 1348/3 = **449.3/week** → 64.19/day
* last 6 days (15–20 Nov): 386/6 = 64.33/day → **450.3/week**
* last 4 days (17–20 Nov): 258/4 = 64.50/day → **451.5/week**
* last 3 days (18–20 Nov): 149/3 = 49.67/day → **347.7/week**
* mean of the seven centred 7-day rolling totals = **465.29/week** → 66.47/day

Six of the seven cluster at **442–465/week**; the 3-day reading (348) is the sole outlier down and the
rolling-mean reading (465) is the sole outlier up (it double-counts the dump day). **I use
b₀ = 444 cases/week = 63.4286/day** — the simple mean of the Friday-week (446) and the 14-day mean
(442), within 1.5 % of the 6-day, 4-day and 21-day readings. This is a **−2.4 % revision of last
run's 455/week**, in the direction last run's own +1 scoring demanded. The last three days' lower
level is handled in the +1 growth factor, not in b₀, so that it is not double-counted with the
dump-depletion effect.

On right-truncation: the anchor day is internally complete — 20 November's 39 confirmations exactly
equal that day's 39 laboratory positives on 625 samples, **all 15 Ituri laboratories were operational
with none of its 320 samples left in progress**, and only ~54 samples are pending nationally. There
is no pending-results block of the size that biased last week's anchor (118 North Kivu samples). The
one truncation-like item runs the other way: **the Mangala/Fataki fighting of 22–23 November and the
Isiro total strike from 21 November will suppress case-finding inside the +1 window**, pushing some
confirmations from +1 into +2.

### 4f. Central path for cases

Weekly factors applied to b₀ = 63.4286/day, with block centres 17 Nov (base) → 25 Nov (+1) →
3 Dec (+2) → 10 Dec (+3) → 17 Dec (+4). The base-to-+1 centre gap is 8 days rather than 7; at a
factor of 0.975 the difference is 0.975^(8/7) = 0.97144 against 0.97500, i.e. 0.37 % — absorbed
rather than modelled, as in previous runs.

| Block | window | days | weekly factor | cumulative factor | daily rate | median new |
|---|---|---|---|---|---|---|
| base | 14–20 Nov | 7 | — | 1 | 63.71 observed / **63.4286 used** | 446 observed |
| +1 | 21–29 Nov | **9** | **0.975** | 0.975000 | 61.8429 | 61.8429 × 9 = 556.59 → **557** |
| +2 | 30 Nov – 6 Dec | 7 | **0.965** | 0.940875 | 59.6784 | 59.6784 × 7 = 417.75 → **418** |
| +3 | 7–13 Dec | 7 | **0.955** | 0.898536 | 56.9929 | 56.9929 × 7 = 398.95 → **399** |
| +4 | 14–20 Dec | 7 | **0.950** | 0.853609 | 54.1432 | 54.1432 × 7 = 379.00 → **379** |

Four-week geometric factor: 0.975 × 0.965 = 0.940875; × 0.955 = 0.898536; × 0.950 = 0.853609;
ln = −0.158282; /4 = −0.039571 → **0.96120/week**, i.e. a fade of ~3.9 %/week (last run: 3.0 %).
That sits **below** both the ensemble median (1.003) and its geometric mean (0.999), **above** the
dump-adjusted intra-week slope (#11 0.875) and the 14-day block (#4 0.939).

Cumulative: 11762 + 557 = **12,319**; +418 = **12,737**; +399 = **13,136**; +379 = **13,515**.

**The judgment calls, named.**
* **+1 set to 0.975, below the ensemble median of 1.003 and well below the realised 1.018.** *For a
  lower factor:* the last three days ran at 49.7/day raw and 62.5/day dump-adjusted; positivity at
  5.7–6.2 % is the lowest of the outbreak on the highest volumes; the deputy head of the response
  puts 20 of 68 zones out of epidemic status and 48 "controlled" and says Bunia's new cases have
  halved; vaccination in both epicentres accelerated hard in five days; recoveries accelerated to
  26.2/day; no new health zone entered the series for ten days. *Against:* the weekly total is flat
  for a third week; North Kivu grew 40 % with a rising census; Kibirizi reported its first case on
  23 November; weekly positivity is flat; the 28-day and ten-week fits are at 1.000–1.003; WHO on
  21 November still calls transmission "sustained and high-level"; and the §2c record forbids taking
  any single window at face value. **I take a point a little below flat**, slightly lower than last
  run's 0.985 because the intra-week evidence and the response's own zone accounting now both point
  the same way.
* **The fade at +2…+4 (0.965 → 0.955 → 0.950) is gentle and nearly constant**, because nothing in the
  data shows acceleration in either direction: the November daily counts form a shelf at ~63–65/day,
  not a ramp. The fade rests on dated, identifiable causes — the compounding front-line vaccination
  (North Kivu 4,828 across 7 zones; Ituri 4,326; Haut-Uélé 79.5 %; Tshopo 100.1 %), the growing list
  of zones out of epidemic status, safe-burial coverage at ~90 %, and Ituri ring-opening at 93 % —
  rather than on extrapolation of the last three days.
* **A two-province cross-check of the median.** Taking Ituri at 0.95 → 0.95 → 0.94 → 0.94 (damping
  its 0.813 toward its two-week 0.991 but allowing for the "controlled" zone list and Bunia's halved
  count), North Kivu at 1.02 → 1.00 → 0.98 → 0.96 (damping its 1.396 hard toward its two-week 1.022,
  then fading as the new 5,500-dose vaccination round and the 7-zone expansion work through) and the
  small provinces at 0.90 → 0.95 → 0.95 → 0.95 (Isiro's total strike from 21 November against the
  Watsa/Kibirizi expansions) gives weighted factors of **0.983, 0.972, 0.957, 0.947**
  (+1 worked: 0.440415 × 0.95 + 0.505181 × 1.02 + 0.054404 × 0.90 = 0.418394 + 0.515285 + 0.048964 =
  **0.982643**), a four-week geometric of **0.965**. My path (0.961) is marginally below that build:
  a deliberate blend that leans a little further toward the intra-week decline.
* **No turning point is imposed.** The median path is **a slow fade, not a turn**: the reported count
  is still ~444/week and the band spans both a return to growth (P75–P95, consistent with #7 1.090,
  #6 1.057, #1 1.024) and a genuine steep decline (P05–P25, consistent with #11 0.875, #4 0.939).
  A turning point claim would require the weekly total to fall, and it has not.

**Benchmark checks.**
(a) Implied Rt with the US CDC-cited **average interval between cases of 10–16 days** (mid-point
13 d), Rt = f^(13/7) = f^1.857: at +1 the factor is 0.975 → Rt = e^(−0.025318 × 1.857) = **0.954**;
on the four-week geometric 0.96120 → Rt = e^(−0.039571 × 1.857) = **0.929**. The median therefore
sits **just below 1 throughout** and far below the US CDC R0 of 2.51.
(b) **P05 implies Rt ≈ 0.72** (four-week weekly factor (217/444)^(1/4): 217/444 = 0.488739,
ln = −0.715929, /4 = −0.178982 → 0.8361; Rt = e^(−0.178982 × 1.857) = **0.717**), inside the 2007
Uganda BDBV post-intervention credible interval (0.50, 0.17–1.15); **P95 implies Rt ≈ 1.21**
((663/444)^(1/4): 663/444 = 1.493243, ln = 0.401124, /4 = 0.100281 → 1.1055; Rt =
e^(0.100281 × 1.857) = **1.205**), inside the 2007 pre-control credible interval (1.55, 1.02–2.36)
and below its point estimate. P25 ≈ **0.835**, P75 ≈ **1.034**.
(c) Throughput: the median +1 of 61.84/day at the observed 602.0 samples/day implies **10.27 %**
positivity against the observed **10.69 %** for the week and **6.2 %** on the anchor day — i.e. the
median is "current testing volume, positivity a shade below the week's average". The **P95 at +4 of
663/week = 94.7/day** implies ~15.7 % at the current volume, well below the observed national
single-day maximum of the last two months (21.4 % on 26 October). The **P05 at +4 of 217/week =
31.0/day** implies ~5.15 %, which is now **just below the 5.7 % actually recorded on 19 November** —
so, unlike last run, the bottom of the band is attainable at the observed testing volume without any
contraction in sample collection. That change is one of the reasons the lower tail is not widened
this run.
(d) At Africa CDC's ~3× under-ascertainment (IHR EC 3–4×) the +4 median cumulative maps to
**≈ 40,500 true cases** (40,500–54,100). Context only; this forecast is of reported counts.

### 4g. Deaths and CFR

Same-window new deaths / new cases on the ten Friday blocks: **0.4770, 0.4693, 0.5033, 0.4979,
0.4411, 0.5792, 0.4740, 0.5259, 0.5251, 0.5448**; ten-block mean **0.50377** (sum of ratios
5.037661). Pooled trailing ratios, each computed from CSV cumulatives:
* 14 days (7–20 Nov): (5775−5302)/(11762−10878) = 473/884 = **0.53507**
* 21 days (31 Oct – 20 Nov): (5775−5058)/(11762−10414) = 717/1348 = **0.53190**
* 28 days (24 Oct – 20 Nov): (5775−4803)/(11762−9876) = 972/1886 = **0.51538**

Crude cumulative CFR: 48.745 % (7 Nov) → 48.945 % (14 Nov) → **49.099 % (20 Nov)** — rising for a
second week, at ~+0.15 points per six days.
Resolved-case CFR: 5775/(5775+3240) = 5775/9015 = **64.059 %**, down slightly from 64.362 %.
Recoveries 3,083 → **3,240** in six days = **26.2/day**, up from 20.4/day.

**Why the ratio rose, and how far it should go.**
* **It reached the top of its own range.** 0.5448 is the **highest** of the ten Friday blocks (the
  previous maximum was 0.5792 on the 10–16 October week, and 0.5259/0.5251 immediately precede it).
  The series has oscillated around ~0.50 all outbreak with no trend.
* **The rise is arithmetic, not a mortality signal.** Weekly deaths are flat at 230, 244, 243 and
  the 7-day rolling death total sat in a band of 8 (239–247) across the whole window; the ratio rose
  because cases dipped from 464 to 438 to 446 while deaths held.
* **The provincial decomposition reversed with the case decomposition, as predicted.** North Kivu's
  same-window ratio fell **0.6871 → 118/195 = 0.6051** as its live-case finding recovered — exactly
  the unwinding of the detection loss I forecast last run; Ituri's fell **0.4959 → 76/170 = 0.4471**.
  The residual small-province ratio is 13/21 = 0.619 on a very thin base.
* **Mix now pushes the national ratio *up*.** North Kivu's share of new confirmations rose
  35.7 % → **50.5 %** while it carries the higher marginal ratio. Applying the current provincial
  ratios at the current shares gives 0.440415 × 0.4471 + 0.505181 × 0.6051 + 0.054404 × 0.50 =
  0.196910 + 0.305685 + 0.027202 = **0.5298** — close to the 14-day pooled 0.5351 and well above the
  ten-block mean.
* **The community share rose to 64.6 %** (135 of 209 on the narrative basis), so the lagged intra-CTE
  fraction fell to **35.4 %**. On a curve fading ~3.9 %/week that lag biases the same-window ratio up
  by roughly 0.354 × 3.9 % ≈ 1.4 % of the ratio, i.e. ~+0.007.
* **Up — capacity and governance.** The **Isiro CTE total strike from 21 November** (four months'
  arrears); the **Butembo/Katwa strikers' full withdrawal from the specialised facilities** after
  17 November; Tshopo's supply difficulties for specialty and blood products; Ituri's
  infection-prevention shortfalls at Mandima, Nyankunde, Mambasa, Damas and Gety plus a strike at
  Tchomia; **Ituri burial swabbing at only 8–10 bodies of ~56–59 burials with 22–23 % failures**
  (which suppresses *confirmed* community deaths rather than raising them); saturation at Mambasa,
  Kilo, Mangala, Mandima and Biakato; 243–279 North Kivu patients managed outside the CTE/CT; the
  **Mangala/Fataki fighting of 22–23 November** disrupting a hospital and the wider response.
* **Down — response gains.** Front-line vaccination 3,352 → 4,828 in North Kivu and 3,368 → 4,326 in
  Ituri; recoveries accelerated to 26.2/day; safe burials now reaching ~90 % of deaths nationally;
  North Kivu reporting no front-line infection among the 18 November case cohort; free-of-charge care
  launched at Katwa; the Biakato CTE and Nia-Nia laboratory at 80 % completion.

**Central same-window ratio path 0.532, 0.528, 0.524, 0.520.** Construction: the realised **0.5448**
and the 28-day pooled **0.51538** average to **0.5301**; the 14-day pooled is **0.5351**, the 21-day
**0.5319**, and the mix-based forward estimate **0.5298**; the ten-block mean is **0.50377**. I take
**0.532 at +1** — just below the 14-day and 21-day pooled values, above the mix-based estimate and
the 28-day pooled, and clearly below the realised — to allow for the mild mean reversion the series
shows after every extreme block, while respecting that last run's 0.525 was again slightly low.
Then drift down **−0.004/week** as vaccination, burial coverage and the controlled-zone list
compound, but only by 0.004, because the capacity and governance pressures above all point the other
way and the ten-block series has no trend. This is a **+0.004 to +0.007 shift from last run's
0.525 → 0.516 path** — the smallest ratio revision of the series.

* +1: 0.532 × 556.586 = 296.104 → **296**; cumulative 5775 + 296 = **6,071**
* +2: 0.528 × 417.749 = 220.572 → **221**; cumulative **6,292**
* +3: 0.524 × 398.950 = 209.050 → **209**; cumulative **6,501**
* +4: 0.520 × 379.003 = 197.082 → **197**; cumulative **6,698**

Implied deaths/day: 296/9 = **32.9**, 221/7 = **31.6**, 209/7 = **29.9**, 197/7 = **28.1**, against
**34.7/day** observed over 14–20 November and **33.8/day** over the last 14 days — i.e. the median
starts just below the observed level and fades with the case curve.
Implied crude cumulative CFR: 6071/12319 = **49.28 %**, 6292/12737 = **49.40 %**, 6501/13136 =
**49.49 %**, 6698/13515 = **49.56 %** — a rise of ~0.46 points over four weeks against the observed
49.099 %, continuing the observed direction at slightly below the observed speed (+0.107/week
against the observed +0.15/six days). Increment CFR over the four weeks **923/1,753 = 52.7 %**:
**just above** the in-repo historical BDBV band of **25–51 %**, but **below** this outbreak's own
realised weekly maximum (0.5792) and only 1.8 points below the realised anchor week (0.5448). The
*cumulative* crude CFR stays inside the historical band on every path except the extreme upper tail.

*Lag treatment.* Deaths are modelled off same-window cases rather than lagged cases because **~65 %
of confirmed deaths in this series are community deaths confirmed post-mortem** (135 of 209 this
window; WHO independently says two-thirds), for which the lag is zero; the remaining ~35 % carry a
real lag, quantified above at ~+0.007 on the ratio.

*Where the data were too thin:* **the community/in-care death split is printed for Ituri and North
Kivu but not for the small provinces**, so the 13-death small-province figure is a residual;
**the narrative's death total for 16 November (39) exceeds the CSV step (37) by 2**, and I use the
CSV; and the small provinces' 21 cases on a six-day window are too thin to carry a separate ratio.

### 4h. Intervals — coherent percentile paths and the dependence assumed

**Dependence.** The dominant uncertainty is about the **regime** — whether the flat weekly total is a
plateau that the last three days have just broken, a plateau that the last three days merely dented
through dump-depletion, or a detection-suppressed reading of continuing transmission in North Kivu
(which grew 40 %, added Kibirizi, and whose contact follow-up is 70–79 %). Regimes persist across
weeks; week-to-week counting noise is small by comparison (557 cases per 9-day window implies a
Poisson CV of ~4.2 %). I therefore assume the four weekly increments are **perfectly positively
dependent through a single latent draw**: for a standard normal draw z,

`new_cases(+h) = median_cases(+h) × e^(σ_h z)` with `σ = 0.165, 0.230, 0.290, 0.340`,
`new_deaths(+h) = median_deaths(+h) × e^((σ_h + ρ_h) z) + A_h(p)` with `ρ = 0.055, 0.062, 0.065,
0.075` (same z) and `A` the harmonisation add-on of §4i. Combined death exponents **0.220, 0.292,
0.358, 0.415**.

Using the same z for deaths encodes that an upside case path is a detection-degraded,
community-death-heavy path and therefore carries a higher death:case ratio, while a downside case
path is one in which live-case finding collapsed, which also raises the ratio a little; the monotone
choice is the conservative one. Each reported percentile is therefore **one internally consistent
scenario path** in which a path that is low at +1 stays low at +2…+4. Consequently
`cumulative = anchor + Σ new` holds **exactly at every percentile**, and in particular the +1
cumulative quantile equals anchor + the matching +1 new quantile. This is the *widest* coherent
choice for the cumulative (perfect dependence maximises the sum's spread).

**Calibrating the case width.** Week-on-week log ratios of the ten non-overlapping Friday-ending
weeks (501, 375, 453, 472, 501, 461, 538, 464, 438, 446): −0.289680, +0.188967, +0.041087, +0.059628,
−0.083208, +0.154461, −0.147974, −0.057664, +0.018100. Mean −0.012920; Σ squared deviations 0.179694,
variance (n−1 = 8) 0.0224618 → **SD = 0.1499 per week** on the Friday boundary (the Saturday
boundary used last run gave 0.1197; the difference is the 501 → 375 September step, which the Friday
series happens to straddle). I use **s_noise = 0.135**, between the two boundary choices.
Trend uncertainty from the eleven ensemble g values of §4d: full SD **0.0584**, trimmed **0.0329**.
I use **s_trend = 0.060**, just above the full ensemble SD, because the estimators' apparent
agreement this week partly reflects that most of them are long-window averages of a flat series,
while the live regime question (real decline vs dump-depletion vs detection suppression) is not in
their spread.
Mechanical combination at horizon h = √(0.135² + (h × 0.060)²) = **0.1477, 0.1806, 0.2250, 0.2754**.

**Delivered spreads: σ = 0.165, 0.230, 0.290, 0.340** at +1…+4 — above the mechanical value by
1.12×, 1.27×, 1.29×, 1.23×, i.e. **the same inflation discipline as last run** (1.20/1.25/1.20/1.11)
on a lower mechanical base. Reasons the width **narrows** at every horizon relative to last run, each
tied to something measured this run: ensemble dispersion **0.1167 → 0.0584**, with the
testing-adjusted estimator back at 1.02 instead of 0.755 and eight of eleven estimators inside
0.98–1.06; the raw count and its denominator-adjusted counterpart now **agree** on sign at the weekly
level; the **laboratory series is complete for all six days** for the first time in weeks; the anchor
is reproduced **exactly by two independent outlets** (TASS, Oeil d'Afrique, both 23 Nov); the anchor
day has **no pending-results block** (all 15 Ituri laboratories operational, none of its 320 samples
in progress); and the last two +1 calls landed at **P43/P52 on cases and P54/P61 on deaths**.
Reasons the width is not narrowed further: the +1 window is **9 days**, the longest bridge of the
series; three documented, dated response shocks land inside it (**Mangala/Fataki fighting 22–23 Nov
with the hospital and wider response disrupted and WHO staff evacuated to Bunia; the Isiro CTE total
strike from 21 Nov; the Butembo/Katwa walkout from specialised facilities from 17 Nov**); a **new
affected health zone (Kibirizi, Rutshuru) was reported on 23 November** and is not yet in the series;
WHO verified **87 attacks on health care** and Tedros says attacks have increased since late October;
and the provincial signal has reversed sign in each of the last two weeks.

A one-week 50 % interval at +1 is ×e^(±0.6745 × 0.165) = ×0.8947 to ×1.1177 and a 90 % interval
×e^(±1.645 × 0.165) = ×0.7563 to ×1.3221; on a +1 median of 557 (9 days) that is **498–622 (50 %)**
and **424–730 (90 %)**. Note that the 25th percentile of 498 over 9 days is 55.3/day, between the
last-three-day rate (49.7/day) and the dump-adjusted last-three-day rate (62.5/day) — i.e. "the last
three days were the new level" sits at about the lower quartile of this forecast.

| Path | +1 increment (9 d) | implied four-week weekly g | implied Rt | death:case at +1 → +4 | Scenario |
|---|---|---|---|---|---|
| **P05** | 424 | 0.836 | 0.72 | 0.486 → 0.461 | The last three days were the turn: Ituri's "controlled" zone list and Bunia's halved count keep spreading, the new 5,500-dose North Kivu round plus the 7-zone expansion bite, positivity stays at 5–6 %, zones start crossing 42 days case-free and five provinces leave the count as the deputy response head predicts |
| **P25** | 498 | 0.907 | 0.84 | 0.512 → 0.494 | The 14-day block (#4 0.939) and the dump-adjusted slope (#11 0.875) are closer to right than my damped median; the ~63/day shelf erodes at ~7–9 %/week |
| **P50** | 557 | 0.961 | 0.93 | 0.532 → 0.520 | A slow fade: the ~63/day shelf erodes ~3.9 %/week as the controlled-zone list and vaccination compound against North Kivu's rebound; deaths follow at ~0.52–0.53 of cases; crude CFR drifts up to ~49.6 % |
| **P75** | 622 | 1.018 | 1.03 | 0.552 → 0.547 *before* the add-on; unchanged with it (A = 0 at p ≤ 0.75) | The plateau holds: North Kivu's 40 % growth continues from Beni/Mutwanga and now Kibirizi, Ituri's fall was the mirror of last week's spike, the 2,036-strong suspect backlog converts, and the ten-week/28-day fits (1.003, 1.000) and the structural build (1.090) are right |
| **P95** | 730 | 1.105 | 1.21 | 0.593 → 0.600 *before* adjustment is 0.582 → 0.588; with the add-on (+8 to `new` at each horizon) as shown | Renewed reported growth — the Mangala/Fataki fighting and the Isiro and Butembo/Katwa strikes seed untraced chains that surface in December, Kibirizi opens a southern North Kivu front, Ituri's Mambasa/Mandima saturation continues — **plus a fresh data-standardisation exercise adds ~30 to cumulative deaths by +4** |

(The "implied four-week weekly g" column is (new at +4 ÷ 444)^(1/4): P25 301/444 = 0.677928,
ln = −0.388797, /4 = −0.097199 → **0.9074**; P75 477/444 = 1.074324, ln = 0.071682, /4 = 0.017921 →
**1.0181**. P05 uses 217: 217/444 = 0.488739, ln = −0.715929, /4 = −0.178982 → **0.8361**. P95 uses
663: 663/444 = 1.493243, ln = 0.401124, /4 = 0.100281 → **1.1055**. Rt = g^1.857 as in §4f(a).)

**Case increments and cumulatives (19 quantiles).** Increment = 557/418/399/379 (unrounded 556.586,
417.749, 398.950, 379.003) × e^(σ_h z) with z = −1.6449, −1.2816, −1.0364, −0.8416, −0.6745,
−0.5244, −0.3853, −0.2533, −0.1257, 0, +0.1257, +0.2533, +0.3853, +0.5244, +0.6745, +0.8416,
+1.0364, +1.2816, +1.6449.

| | +1 | +2 | +3 | +4 | cum +1 | cum +2 | cum +3 | cum +4 |
|---|---|---|---|---|---|---|---|---|
| lo90 (P05) | 424 | 286 | 248 | 217 | 12,186 | 12,472 | 12,720 | 12,937 |
| lo80 (P10) | 450 | 311 | 275 | 245 | 12,212 | 12,523 | 12,798 | 13,043 |
| lo70 (P15) | 469 | 329 | 295 | 266 | 12,231 | 12,560 | 12,855 | 13,121 |
| lo60 (P20) | 484 | 344 | 313 | 285 | 12,246 | 12,590 | 12,903 | 13,188 |
| lo50 (P25) | 498 | 358 | 328 | 301 | 12,260 | 12,618 | 12,946 | 13,247 |
| lo40 (P30) | 510 | 370 | 343 | 317 | 12,272 | 12,642 | 12,985 | 13,302 |
| lo30 (P35) | 522 | 382 | 357 | 332 | 12,284 | 12,666 | 13,023 | 13,355 |
| lo20 (P40) | 534 | 394 | 371 | 348 | 12,296 | 12,690 | 13,061 | 13,409 |
| lo10 (P45) | 545 | 406 | 385 | 363 | 12,307 | 12,713 | 13,098 | 13,461 |
| **median** | **557** | **418** | **399** | **379** | **12,319** | **12,737** | **13,136** | **13,515** |
| hi10 (P55) | 568 | 430 | 414 | 396 | 12,330 | 12,760 | 13,174 | 13,570 |
| hi20 (P60) | 580 | 443 | 429 | 413 | 12,342 | 12,785 | 13,214 | 13,627 |
| hi30 (P65) | 593 | 456 | 446 | 432 | 12,355 | 12,811 | 13,257 | 13,689 |
| hi40 (P70) | 607 | 471 | 464 | 453 | 12,369 | 12,840 | 13,304 | 13,757 |
| hi50 (P75) | 622 | 488 | 485 | 477 | 12,384 | 12,872 | 13,357 | 13,834 |
| hi60 (P80) | 639 | 507 | 509 | 505 | 12,401 | 12,908 | 13,417 | 13,922 |
| hi70 (P85) | 660 | 530 | 539 | 539 | 12,422 | 12,952 | 13,491 | 14,030 |
| hi80 (P90) | 688 | 561 | 579 | 586 | 12,450 | 13,011 | 13,590 | 14,176 |
| hi90 (P95) | 730 | 610 | 643 | 663 | 12,492 | 13,102 | 13,745 | 14,408 |

Worked examples: P05 at +1 = 556.586 × e^(0.165 × −1.6449) = 556.586 × e^(−0.271409) =
556.586 × 0.762304 = 424.29 → **424**. P95 at +4 = 379.003 × e^(0.340 × 1.6449) =
379.003 × e^(0.559266) = 379.003 × 1.749389 = 663.02 → **663**. P75 at +3 = 398.950 ×
e^(0.290 × 0.6745) = 398.950 × e^(0.195605) = 398.950 × 1.216048 = 485.14 → **485**.
Cumulative check at P95: 11762 + 730 = 12,492; +610 = 13,102; +643 = 13,745; +663 = **14,408** ✓.
Cumulative check at the median: 11762 + 557 = 12,319; +418 = 12,737; +399 = 13,136; +379 =
**13,515** ✓.

### 4i. The death-reconciliation add-on — cut from +60 to +30

§4i of the prior run carried a **+60** add-on against the possibility that the 29 October Ituri
harmonisation (which raised the province's cumulative confirmed deaths from **3,436 to 3,750**,
+314) would be re-applied to the national series after the pipeline resolved 30 October to the
un-harmonised **5,058**. This run:

* Ituri's cumulative confirmed deaths stand at **3,791 on 20 November** (§1a(iii), read directly from
  the narrative, not derived) — **above** the harmonised 3,750 quoted twenty-two days earlier.
  **The 314-death gap is fully absorbed and no arithmetic residual remains.**
* **Twenty sitreps (N°171, N°173–N°190) have now passed without re-applying the +314.**
* The national chain 5,026 → 5,058 → … → 5,775 remains continuous, monotone and gap-free, and **no
  new `github_parser_conflict` was logged** for any day since 2026-11-06.
* North Kivu's **493 confirmed deaths "to be allocated"** (20 Nov, unchanged from 16 Oct and 12 Nov)
  are already inside the national total and await only health-zone classification; they are not an
  unbooked backlog and generate no add-on.

The risk is **not zero** — this outbreak has run four documented harmonisation exercises (June DHIS2,
July Ituri/North Kivu, August Tshopo, October Ituri) and **every documented revision has been
upward**; the US CDC note relayed this run says DRC suspected cases and deaths are "temporarily
excluded pending data standardisation", so a standardisation exercise is explicitly pending; Ituri
swabbed only 8–10 of ~56–59 bodies buried on 19–20 November with 22–23 % swabbing failures, which is
exactly the material a retrospective sweep would capture; and the 16 November narrative/CSV
discrepancy of 2 deaths shows the chain is not perfectly closed. I therefore **cut R from 60 to 30**
— purely a fresh-exercise allowance with no identified arithmetic gap behind it — and keep it **only
in the top quartile**, applied **only to deaths** (the national *case* series was never disturbed by
the harmonisation, so no case add-on is made).

**Implementation.** Let `a(p)` = 0 for p ≤ 0.75; 0.20 at p = 0.80; 0.45 at 0.85; 0.72 at 0.90; 1.00
at 0.95; and let one quarter of the add-on accrue in each of the four intervals. Then the add-on to
`new` deaths at **every** horizon is `0.25 × 30 × a(p)` = 7.5 × a(p) = **+0 (hi50), +2 (hi60),
+3 (hi70), +5 (hi80), +8 (hi90)**, and the cumulative add-on at p = 0.95 runs **+8, +16, +24, +32**
across +1…+4 (at p = 0.90: +5, +10, +15, +20; at 0.85: +3, +6, +9, +12; at 0.80: +2, +4, +6, +8).
By construction the add-on is non-negative, non-decreasing in p and non-decreasing in h, so all
required orderings survive and `cumulative = anchor + Σ new` still holds exactly at every quantile.

**Death ρ.** The empirical weekly log-SD of the same-window death:case ratio, computed from the ten
Friday-block ratios 0.477046, 0.469333, 0.503311, 0.497881, 0.441118, 0.579175, 0.473978, 0.525862,
0.525114, 0.544843 (logs −0.740142, −0.756443, −0.686547, −0.697394, −0.818443, −0.546150,
−0.746595, −0.642723, −0.644146, −0.607248; mean −0.688583; Σ squared deviations 0.058554; variance
(n−1 = 9) 0.0065060) is **0.0807** — up from 0.0678 last run (the Friday boundary straddles the
0.441 and 0.579 extremes). I use ρ = **0.055, 0.062, 0.068, 0.075**. Combined death exponents:
**0.220, 0.292, 0.358, 0.415**.

**Death increments and cumulatives (19 quantiles)**, each = median_deaths(+h) × e^((σ_h + ρ_h) z)
plus the add-on, with unrounded bases 296.104, 220.572, 209.050, 197.082:

| | +1 | +2 | +3 | +4 | cum +1 | cum +2 | cum +3 | cum +4 |
|---|---|---|---|---|---|---|---|---|
| lo90 (P05) | 206 | 136 | 116 | 100 | 5,981 | 6,117 | 6,233 | 6,333 |
| lo80 (P10) | 223 | 152 | 132 | 116 | 5,998 | 6,150 | 6,282 | 6,398 |
| lo70 (P15) | 236 | 163 | 144 | 128 | 6,011 | 6,174 | 6,318 | 6,446 |
| lo60 (P20) | 246 | 173 | 155 | 139 | 6,021 | 6,194 | 6,349 | 6,488 |
| lo50 (P25) | 255 | 181 | 164 | 149 | 6,030 | 6,211 | 6,375 | 6,524 |
| lo40 (P30) | 264 | 189 | 173 | 159 | 6,039 | 6,228 | 6,401 | 6,560 |
| lo30 (P35) | 272 | 197 | 182 | 168 | 6,047 | 6,244 | 6,426 | 6,594 |
| lo20 (P40) | 280 | 205 | 191 | 177 | 6,055 | 6,260 | 6,451 | 6,628 |
| lo10 (P45) | 288 | 213 | 200 | 187 | 6,063 | 6,276 | 6,476 | 6,663 |
| **median** | **296** | **221** | **209** | **197** | **6,071** | **6,292** | **6,501** | **6,698** |
| hi10 (P55) | 304 | 229 | 219 | 208 | 6,079 | 6,308 | 6,527 | 6,735 |
| hi20 (P60) | 313 | 238 | 229 | 219 | 6,088 | 6,326 | 6,555 | 6,774 |
| hi30 (P65) | 322 | 247 | 240 | 231 | 6,097 | 6,344 | 6,584 | 6,815 |
| hi40 (P70) | 332 | 257 | 252 | 245 | 6,107 | 6,364 | 6,616 | 6,861 |
| hi50 (P75) | 343 | 269 | 266 | 261 | 6,118 | 6,387 | 6,653 | 6,914 |
| hi60 (P80) | 358 | 284 | 285 | 281 | 6,133 | 6,417 | 6,702 | 6,983 |
| hi70 (P85) | 375 | 302 | 306 | 306 | 6,150 | 6,452 | 6,758 | 7,064 |
| hi80 (P90) | 398 | 326 | 336 | 340 | 6,173 | 6,499 | 6,835 | 7,175 |
| hi90 (P95) | 433 | 365 | 385 | 398 | 6,208 | 6,573 | 6,958 | 7,356 |

Worked examples: P05 at +1 deaths = 296.104 × e^(0.220 × −1.6449) = 296.104 × e^(−0.361878) =
296.104 × 0.696367 = 206.20 → **206**. P95 at +4 deaths = 197.082 × e^(0.415 × 1.6449) + 8 =
197.082 × e^(0.682634) + 8 = 197.082 × 1.979081 + 8 = 390.04 + 8 = 398.04 → **398**. P75 at +2
deaths = 220.572 × e^(0.292 × 0.6745) + 0 = 220.572 × e^(0.196954) = 220.572 × 1.217693 = 268.59 →
**269**. Cumulative check at the median: 5775 + 296 = 6,071; +221 = 6,292; +209 = 6,501; +197 =
**6,698** ✓. Cumulative check at P05: 5775 + 206 = 5,981; +136 = 6,117; +116 = 6,233; +100 =
**6,333** ✓. Cumulative check at P95: 5775 + 433 = 6,208; +365 = 6,573; +385 = 6,958; +398 =
**7,356** ✓.

The implied increment death:case ratio band at +4 runs **0.461 (P05, 100/217)** to **0.600 (P95,
398/663)**, against this outbreak's realised weekly range of 0.441–0.579; the bottom sits just above
the realised minimum and the top exceeds the realised maximum by 0.021 (0.009 of that from the
reconciliation add-on — without it, P95 at +4 would be 390/663 = 0.588). That is the intended
behaviour: the top of the death band is part detection-degradation, part reporting event.

**How the width changes across horizons, and why.** On the **weekly-new case increment** the 90 %
width as a share of the median runs 306/557 = **54.9 %**, 324/418 = **77.5 %**, 395/399 = **99.0 %**,
446/379 = **117.7 %** — against last run's 56.6 / 81.0 / 104.5 / 125.3 %, i.e. narrower by 2–8 points
at every horizon, for the ensemble-agreement and anchor-quality reasons above. Width grows ~2.1×
from +1 to +4 (the growth is slower than last run because +1 is a 9-day window and therefore carries
slightly less relative noise).
On the **cumulative cases**, the 90 % width is 306 → 630 → 1,025 → **1,471**, i.e. 1,471/13,515 =
**10.9 %** at +4 (against 12.1 % last run).
On **deaths new** the 90 % width is 227 → 229 → 269 → **298**, and on **cumulative deaths**
227 → 456 → 725 → **1,023** (**15.3 %** of the +4 median, against 16.9 % last run) — the further cut
in the add-on and the narrower σ both contribute.
50 % widths: cases new 124 → 130 → 157 → 176; cases cumulative 124 → 254 → 411 → 587; deaths new
88 → 88 → 102 → 112; deaths cumulative 88 → 176 → 278 → 390.

**Asymmetry.** At +4, cases: median 13,515, lo90 12,937 (−578), hi90 14,408 (+893) — a **1.54:1
upside skew** on the cumulative, arising purely from the lognormal in levels plus the fact that a
cumulative series cannot fall. On deaths the skew is **1.80:1** (−365 / +658), narrower than last
run's 1.9:1 because the add-on shrank. As in previous runs, **no separate one-sided add-on is
applied to cases**.

**Implied cumulative crude CFR at +4 by path:** 6333/12937 = **48.95 %**; 6524/13247 = **49.25 %**;
6698/13515 = **49.56 %**; 6914/13834 = **49.98 %**; 7356/14408 = **51.06 %**, against the observed
49.099 %. **Increment** CFRs over the four weeks: 558/1,175 = **47.5 %** (P05), 923/1,753 = **52.7 %**
(P50), 1,581/2,646 = **59.8 %** (P95; without the add-on 1,549/2,646 = 58.5 %). The P05 and P25 paths
sit inside the in-repo historical BDBV **25–51 %** band on the increment and every path except the
extreme upper tail sits inside it on the cumulative crude CFR.

## 5. What changed from the prior run, and why

1. **The anchor advances to Friday 2026-11-20 (11,762 / 5,775)**; `new` at +1 is now a **9-day
   bridge** (21–29 Nov), `days_from_anchor` = 9 / 16 / 23 / 30. The horizon set shifts a week to
   29 Nov, 6 Dec, 13 Dec, 20 Dec.
2. **The weekly plateau held for a third week but broke inside the week.** Per-day case rates
   66.29 → 62.57 → **63.71**; per-day death rates 34.86 → 32.86 → **34.71**. Daily cases ran
   56, 72, **109**, 67, **43**, **39**. The level falls to **444/week (63.43/day)** and the central
   four-week geometric g moves **0.970 → 0.961**.
3. **The ensemble held its centre and halved its spread**: median 0.9965 → **1.0030**, geometric mean
   0.9857 → **0.9992**, dispersion **0.1167 → 0.0584** (trimmed 0.0329). The median path is again
   set deliberately *below* the ensemble median (+1 factor 0.975 against 1.003).
4. **The discriminating diagnostic went quiet at the weekly level and loud inside the week.**
   Samples/day 578.4 → **602.0 (+4.1 %)**; positivity 10.41 % → **10.69 % (+2.7 %)**; but the first
   three days of the window ran at 14.90 % positivity and the last three at **7.37 %**, with
   **5.7 % on 19 November and 6.2 % on 20 November** — the lowest national readings of the outbreak.
5. **Both large provinces reversed sign again**: Ituri **0.813** (after 1.208) and North Kivu
   **1.396** (after 0.748), with North Kivu's contact denominator recovered to ~15,700–16,000 and
   its census up 482 → 638 → 604. The 17 November 109-case day is **65 % North Kivu** and is treated
   as a backlog dump that depletes the days after it (§1a(v)).
6. **Geographic spread halted in the series and resumed outside it**: 68 of 178 zones held from
   11 to 20 November, but **Kibirizi (Rutshuru, North Kivu) reported its first confirmed case on
   23 November** — the 69th zone, inside the +1 window and not yet in the series.
7. **The death ratio rose again to 0.5448**, the highest of the ten Friday blocks, and the ratio
   path is raised from **0.525 → 0.516** to **0.532 → 0.520**. The rise is arithmetic (deaths flat
   at ~34/day while cases dipped) plus a mix shift toward North Kivu, whose own ratio *fell*
   0.687 → 0.605 as its case finding recovered.
8. **σ narrowed at every horizon** (0.170/0.240/0.305/0.360 → **0.165/0.230/0.290/0.340**) and ρ
   widened slightly (0.050–0.072 → **0.055–0.075**).
9. **The death add-on is cut to +30**, because Ituri's un-harmonised chain (3,791) has now passed the
   harmonised 29 October figure (3,750) and twenty sitreps have gone by without re-application.
10. **New qualitative shocks carried as width, not median:** the **Mangala/Fataki fighting of
    22–23 November** (hospital besieged ~48 hours, WHO staff and partners sheltering in the maternity
    ward, evacuation to Bunia on 23 November, hospital activities and the wider Ebola response
    disrupted); **Tedros's statement that attacks have increased since late October**; **87 attacks
    on health care verified by WHO**; the **Isiro CTE total strike from 21 November**; the
    **Butembo/Katwa walkout from specialised facilities after 17 November**; the Lwemba health area's
    suspension of activities (16 Nov), the Juhudi health centre set on fire and the Bafwakoa centre
    closed after an ADF attack; Ituri's burial swabbing down to 8–10 bodies with 22–23 % failures.
11. **New qualitative gains carried as the direction of the fade:** 20 of 68 zones out of epidemic
    status and 48 "controlled" with five provinces expected to leave the count (deputy response head,
    19 Nov); Bunia's new cases halved; vaccination 3,352 → 4,828 (North Kivu, 7 zones) and
    3,368 → 4,326 (Ituri); ~90 % of deaths receiving safe burials; 30 laboratories with 27 reporting
    daily; recoveries at 26.2/day.
12. **External corroboration is now routine**: TASS and Oeil d'Afrique both reproduce 11,762 / 5,775
    as of 20 November, and several outlets reproduce the 17 November row — a second consecutive run
    in which the processed series is independently reproduced outside the INSP pipeline.

## 6. Assumptions and where the data were too thin

1. **Reported ≠ true.** Africa CDC puts the true epidemic at ~3× reported and the IHR Emergency
   Committee at 3–4×. §4c shows detection *volume* keeps improving (602 samples/day across 30
   laboratories, 27 reporting daily) while detection *reach* remains weak (national contact follow-up
   79–85 % against a 95 % threshold, North Kivu 70.7–79.0 %, Ituri swabbing only 8–10 of ~56–59
   bodies buried). This forecasts the *reported confirmed* series only, and says nothing about
   curve-shape change in true incidence, spillover, or under-ascertainment.
2. **The anchor is the processed CSV's own last row**, sourced from the INSP sitrep fallback
   (SitRep N°190, `corrige_VF`). No PDF in this repo has `downloaded_report: true`, so every INSP
   value here is a parse or a narrative quotation, not a read of the source document. The anchor is,
   however, exactly reproduced by two outside outlets this run.
3. **The 17 November dump is treated as composition, not signal.** Half the end-of-week decline is
   attributed to depletion after North Kivu's backlog cleared; if that attribution is wrong — if the
   last three days are simply the new level — the realisation lands around lo50–lo80, which is where
   the P05–P25 scenarios put it.
4. **A rise in the testing denominator is treated as part of the reported-count mechanism, not as a
   nuisance to be divided out.** This week the denominator rose only 4.1 %, so the issue is less
   acute than last run; but the denominator is increasingly diluted by follow-up controls and
   post-mortem swabs (explicit in the 19 November North Kivu line), so national positivity is no
   longer a clean transmission index and is used only directionally.
5. **One internal discrepancy is carried openly**: the narrative's 16 November death count (39, split
   20+19) against the CSV step (37). I use the CSV. Cumulatively this is a 2-death difference on 207.
6. **Three disagreements with outside sources are carried openly** (§1a(vii)): the "20 zones out of
   epidemic status / 48 controlled / Bunia halved" assessment against continuing confirmations in
   Bunia, Butembo, Katwa, Nyankunde and Rwampara on 20 November; the Kibirizi first case of
   23 November, which is not in the series; and the Nord-Ubangi Youth-Parliament claim against a
   province that contributed zero cases this week. I use the series, as the spec requires.
7. **North Kivu's 1.396 is damped hard toward 1** (to 1.02 at +1 in the cross-check build), on the
   judgment that a documented one-day backlog clearance inside the window makes a large part of it
   reporting rather than transmission — the mirror image of last week's damping of its 0.748, which
   the data vindicated. If that judgment is wrong — if North Kivu really is growing 40 %/week — the
   realisation lands in the upper quartile, which is exactly where the P75/P95 scenarios put it.
8. **CFR mechanism.** Deaths are modelled off same-window cases at 0.532–0.520, not off a lagged
   infection-fatality logic, because ~65 % of confirmed deaths here are post-mortem community
   confirmations for which death and case confirmation coincide (WHO independently says two-thirds);
   the ~35 % lagged fraction is quantified at ~+0.007 on the ratio on a 3.9 %/week declining curve
   (§4g).
9. **Vaccine and therapeutics enter the central fade only qualitatively.** Coverage is
   front-line-worker targeted (North Kivu 4,828 across 7 health zones, of whom 4,027 front-line
   providers at 18 Nov; Ituri 4,326; Haut-Uélé 79.5 %; Tshopo 100.1 %; Bas-Uélé 18.0 %) and the
   in-repo position is that WHO regards ERVEBO as licensed for Zaire ebolavirus only and that
   efficacy against Bundibugyo in humans is unknown, with the Ituri and Tshopo programmes at research
   scale and vaccine misinformation already circulating in Bunia (21 Nov). Nothing in the repo
   quantifies a vaccine or therapeutic effect on reported incidence, so these contribute to the
   *direction* of the fade and to P05–P25 at +3/+4, not to a calculated effect size. **The sharp
   acceleration this week (a new 5,500-dose round, 5 → 7 zones in North Kivu) is the single clearest
   intervention-side change in the window and is the main reason I fade slightly harder than last
   run.**
10. **The attacks, the strikes, the laboratory and supply failures, the degraded burial swabbing and
    the weak contact follow-up are carried as width, not as a median adjustment.** No source
    quantifies the share of case-finding or of mortality they move. The Mangala/Fataki fighting and
    the Isiro strike fall inside the +1 window and are the main reason σ at +1 is not narrowed
    further.
11. **Mobility used qualitatively only.** The mirror is unchanged since 2026-07-27 for a seventeenth
    week; its only outbreak-overlapping layers end 2026-06-08. No mobility number enters a DRC-only
    count forecast.
12. **Too thin for a defensible separate forecast:** province-level series as standalone forecasts
    (the small provinces contributed 21 cases on a six-day window, so their 0.500 ratio is not
    extrapolated); the suspected series (`national_cumulative_suspected_deaths` stops 2026-07-11,
    `national_cumulative_suspected_cases` 2026-08-04, and US CDC confirms they are temporarily
    excluded pending standardisation); the provincial community/in-care death split for the small
    provinces (the 13-death residual in §1a(iii)); any spatial metapopulation forecast, for the
    mobility reasons above; and **21, 22 and 23 November**, which are in the past but have no
    reported value anywhere in this repository and are therefore forecast rather than observed.
13. **Uganda, Kenya, France, Germany, Nigeria and Switzerland are not forecast here.** Uganda is
    `ended` (20 cases / 2 deaths, declared over 28 July 2026) and its new gathering restrictions in
    border districts are a precaution, not a DRC count input; Kenya discharged its last patient on
    11 November and runs a 42-day countdown to 23 December; the others are exported/medevac records
    (the Nigerian index case was discharged in Geneva on 11 November after full recovery).
    Cross-border risk belongs to the spillover forecast.

## 7. Self-check

* **Ordering** `lo90 ≤ lo80 ≤ … ≤ lo10 ≤ median ≤ hi10 ≤ … ≤ hi90` holds on all 16 rows (each case
  row is monotone in the single latent draw z by construction; each death row adds a non-negative,
  non-decreasing-in-p add-on, so monotonicity survives — verified value by value against the tables
  in §4h and §4i); all values are **non-negative integers**.
* **`new` covers the bridging interval at +1 and 7 days at +2…+4** — the anchor 2026-11-20 is a
  Friday, so the +1 window (21–29 Nov) is **9 days**; +2 (30 Nov – 6 Dec), +3 (7–13 Dec) and +4
  (14–20 Dec) are 7 days each; `days_from_anchor` = **9 / 16 / 23 / 30**.
* **Cumulative ≥ anchor everywhere** (minimum 12,186 ≥ 11,762 cases and 5,981 ≥ 5,775 deaths) and
  **non-decreasing across horizons** at every quantile (e.g. lo90 cases 12,186 → 12,472 → 12,720 →
  12,937; hi90 deaths 6,208 → 6,573 → 6,958 → 7,356).
* **`+1` cumulative = anchor + `+1` new at every quantile.** Worked: 11762+424 = 12186;
  11762+498 = 12260; 11762+557 = 12319; 11762+622 = 12384; 11762+730 = 12492; 5775+206 = 5981;
  5775+255 = 6030; 5775+296 = 6071; 5775+343 = 6118; 5775+433 = 6208. And
  `cumulative = anchor + Σ new` holds at every quantile at every horizon: e.g. median cases
  11762+557 = 12319, +418 = 12737, +399 = 13136, +379 = 13515; hi90 cases 11762+730 = 12492,
  +610 = 13102, +643 = 13745, +663 = 14408; lo90 deaths 5775+206 = 5981, +136 = 6117, +116 = 6233,
  +100 = 6333; median deaths 5775+296 = 6071, +221 = 6292, +209 = 6501, +197 = 6698; hi50 deaths
  5775+343 = 6118, +269 = 6387, +266 = 6653, +261 = 6914.
* **Interval widths increase with horizon.** Cases cumulative 90 % width **306 → 630 → 1,025 →
  1,471**; 50 % width **124 → 254 → 411 → 587**. Cases *new* 90 %: 306 → 324 → 395 → 446; 50 %:
  124 → 130 → 157 → 176. Deaths cumulative 90 %: **227 → 456 → 725 → 1,023**; 50 %: 88 → 176 →
  278 → 390. Deaths *new* 90 %: 227 → 229 → 269 → 298; 50 %: 88 → 88 → 102 → 112.
* **16 rows** (2 metrics × 2 types × 4 horizons), `country` = DRC on every row; header matches the
  required schema exactly:
  `forecast_date,anchor_date,days_from_anchor,country,metric,type,horizon,horizon_date,lo90,lo80,lo70,lo60,lo50,lo40,lo30,lo20,lo10,median,hi10,hi20,hi30,hi40,hi50,hi60,hi70,hi80,hi90`.
* **Benchmarks.** Implied Rt (US CDC average interval between cases 10–16 d, mid-point 13 d, from the
  four-week weekly factors of §4h): P05 ≈ **0.72**, P25 ≈ **0.84**, **P50 0.95 at +1 then 0.93**,
  P75 ≈ **1.03**, P95 ≈ **1.21** — the centre just below 1, the bottom inside the 2007 Uganda BDBV
  post-intervention credible interval (0.17–1.15), the top inside the 2007 pre-control interval
  (1.02–2.36) and below its 1.55 point estimate, and all far below the US CDC R0 of 2.51. Implied
  cumulative crude CFR at +4: 48.95 / 49.25 / 49.56 / 49.98 / 51.06 % against the observed 49.099 %.
  The upper case tail is reachable within the observed national laboratory throughput of ~602
  samples/day (P95 at +4 ≈ 15.7 % positivity, well below the observed single-day maximum of 21.4 %);
  the lower tail (≈ 5.15 %) is now also reachable at the observed volume, since 5.7 % was recorded on
  19 November.
* Every figure above traces to one of the files listed in §1; the daily chain, the provincial splits
  and cumulatives, the community/intra-CTE death splits and the laboratory positives are each
  reconciled in §1a; no current-outbreak figure is carried from memory or from outside this
  repository. All arithmetic in this file was done by hand; no code was run. No operational
  biological, clinical or protocol detail from any source is used or restated; laboratory and
  treatment material enters only as population-level surveillance denominators, coverage counts and
  service-availability statements.
