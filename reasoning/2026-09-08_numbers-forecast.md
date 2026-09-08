# Four-week numbers forecast — 2026 Bundibugyo (BDBV) outbreak, DR Congo (+ Uganda, closed)

**forecast_date:** 2026-09-08 (from run context; no clock available)
**Output:** `/home/user/Ebola-Forecast-Claude-all-data/forecasts/numbers/2026-09-08.csv`
**Prior companions:** `reasoning/2026-09-01_numbers-forecast.md`, `2026-08-25_…`, `2026-08-18_…`,
`2026-08-11_…`, `2026-08-04_…`, `2026-07-28_…` — used as priors and scored in §2, not copied.

**The central call this run is a plateau, not the decline the prior run projected.** The
2026-09-01 run read two consecutive falling weeks (640 → 563 → 516) as a genuine −5 %/week
downturn. Six further days of data reverse that: the 7-day rolling case total bottomed at **487
on 28 August** and has risen back to **563–577 by 3–5 September**, and the whole of that rebound
is **North Kivu**, which went from 15.4 to **27.3 confirmed cases/day (+77 %)** while Ituri — 80.6 %
of the cumulative burden — stayed **flat at 51.6 → 51.7/day**. The laboratory denominator now
points the *opposite* way from the last two runs: North Kivu positivity **doubled (9.1 % → 18.1 %)
on 17 % fewer samples per day**, reaching 32.3 % on 96 samples on 5 September. So the median goes
back to a near-plateau (≈ −1 %/week averaged over the window, +2 % at +1 easing to −4 % at +4),
and the upper tail is kept fat.

**The one genuinely new easing signal is on deaths, not cases.** Crude cumulative CFR **fell for
the first time in this outbreak** (48.36 % on 30 Aug → 48.08 % on 5 Sep) and the same-week
death:case ratio has run 0.557 → 0.510 → **0.469** on three successive 7-day windows. Ituri is now
confirming mostly *living* cases (223 living vs 87 deceased in six days of laboratory results) with
bed occupancy rising 44.4 % → 52.1 %. Deaths are therefore forecast to stay roughly flat in absolute
terms while cases plateau.

**Basis:** reported **laboratory-confirmed** cases and **confirmed** deaths only. Suspected/probable
excluded. `national_cumulative_suspected_deaths` still stops at **2026-07-11** and
`national_cumulative_suspected_cases` at **2026-08-04** (`DRC_numerical_data_daily_metadata.json`),
so a suspected-series forecast remains undefensible.

---

## 1. Sources actually read this run

| File | What I took from it |
|---|---|
| `data/processed/DRC_numerical_data_daily.csv` | DRC daily cumulative confirmed cases/deaths/recoveries, 2026-05-14 → **2026-09-05**. **The four column-shifted rows and the wrong 08-25 deaths value flagged in the 2026-09-01 run have been repaired**: 08-23 now reads 5584/2680/1215, 08-25 reads 5713/**2744**/1269, 08-27 5863/2824/1318, 08-29 6041/2911/1366, 08-30 6100/2950/**1383**. The September rows 08-31 → 09-05 are clean three-column rows |
| `data/processed/DRC_numerical_data_daily_metadata.json` | Provenance (INSP sitreps via the INRB-UMIE/BDBV2026-Data GitHub CSVs). Cases/deaths/recovered/isolation CSVs are `downloaded_this_run: true` with `latest_date` **2026-09-05** and `latest_value` **6604 / 3175 / 1548 / 851**. `insp_fallback` for 2026-09-05 = SitRep **N°114** (`https://insp.cd/sitrep-n114-mvebdb-06-09-2026/`, PDF `SitRep_MVEBDB_114_05_09_2026.pdf`, `downloaded_report: false`), `grid_indicators_found` listing four indicators — no new mislabelled rows this week. `insp_parser_preferred_overrides` now carries 2026-08-25 = 5713 / 2744, confirming last run's manual reconciliation |
| `data/spread-summaries/spread_summary.json` | Day-by-day INSP/WHO/Africa CDC narrative to **5 September**. DRC record `status: "active"`, `last_confirmed_case_date 2026-09-05`. Quotes every INSP sitrep **N°108–N°114** by reporting day with cumulative cases, deaths, printed CFR, per-province splits and community/intra-CTE death splits. Provincial cumulatives at 5 Sep: **Ituri 5,326 / 2,398 (CFR 45.0 %)**, **North Kivu 1,000 / 659 (CFR 65.9 %, highest of the six provinces)**, **Haut-Uélé 249 / 105 (42.2 %)**. New health zone **Kayna (North Kivu) on 4 September → 61 of 151**; NK now **16/34** zones. **WHO weekly external situation report 15 (data as of 23 Aug)** is new in the repo: Ituri cases **−13.4 %** and deaths −8.8 % between the 21-day periods 13 Jul–2 Aug and 3–23 Aug (share 84.0 % → 75.1 %), **North Kivu cases +32.5 % and deaths +15.1 %** (share 12.9 % → 17.6 %, Katwa 115 → 162 cases). Uganda record `status: "ended"`, `last_confirmed_case_date 2026-06-21`; WHO report 15 gives Uganda **38 consecutive days without a case** as of 23 Aug. Border health zones: **Mutwanga (the Mpondwe corridor) active with a confirmed case on 31 August**, Aru active (28 Aug), Boga active (24 Aug), Ariwara active (17 Aug), Mahagi **silent** (last case 27 Jul) |
| `data/npi-summaries/npi_summary.json` | Provincial **samples analysed, positives and living/deceased split, daily** for 31 Aug–5 Sep; national **alert cascade** daily to 5 Sep; bed capacity/occupancy/admissions to 5 Sep; PoE traveller volumes to 5 Sep; **only 31.8 % of strategic points of entry and control functional overall (9.1 % in Ituri)**; **2,581 refusals of screening and 2,998 refusals of handwashing in Ituri on 5 September**; safe-burial pillar: **104 death alerts, 56 bodies swabbed, 30 bodies not swabbed because of community resistance on 5 Sep** |
| `data/pharma-summaries/pharma_summary.json` | Daily beds/occupancy/admissions to **5 Sep**: Ituri **978 beds, 434 (44.4 %) on 3 Sep → 495 (50.6 %) on 4 Sep → 510 (52.1 %) on 5 Sep**, admissions 53 → 96 → 100; **North Kivu 220 beds in over-saturation: 118.6 % (2 Sep), 102.7 % (3 Sep), 107.7 % (4 Sep), 115.0 % (5 Sep)**; recoveries 1,495 (3 Sep) → 1,516 (4 Sep) → **1,548 (5 Sep)**; Nizi, Bambu, Lita, Mambasa, Mandima saturated for suspected cases and Nizi/Bambu extensions delayed; Matanda CTE and Musienene CT works ongoing; Lita extension delivered 6 tents/12 beds. **Ervebo: 1,834 vaccinated cumulatively (1,375 Tshopo, 459 Bas-Uélé) to 3 Sep, 500 more at Buta on 5 Sep with residual stock zero — nothing in Ituri or North Kivu**, and the pharma record states ERVEBO **should not be used programmatically for BDBV** because evidence of cross-protection is insufficient |
| `data/context-summaries/context_summary.json` | Contact follow-up **86.0 % on 4 Sep (21,909/25,500)** and **85.7 % on 5 Sep (20,459/23,880)**, with **North Kivu 83.3 % (7,910/9,491) then 83.5 % (8,491/10,163)** — the NK contact list *grew by 672 in one day*; **ring opening: Ituri 18 of 60 expected rings (30.0 %), North Kivu 10 of 30 (33.3 %), Haut-Uélé 3 of 3 on 5 Sep**; **30 bodies unswabbed in Ituri on 5 Sep against 7 the previous day**; **78.0 % of the day's confirmed deaths were swab-confirmed community deaths**; reporting completeness 84.6 % overall, South Kivu 55.5 %, Haut-Uélé 55.0 %, Bas-Uélé not reporting on 4 Sep; **Ituri unallocated confirmed deaths 354 (3 Sep), 361 (4 Sep), 366 (5 Sep)**; WHO's explicit caution that the 3.1 % 21-day decline to 23 Aug "does not yet provide clear evidence of declining transmission" |
| `data/web_research/effectiveness_summary.json` | **US CDC: up to 80 % of new cases are occurring outside known contacts** and containment measures remain below the response's established targets, describing uncontrolled expansion (AP via ABC/NBC, 2 Sep); **a new case in Kayna, North Kivu, "an area previously considered cleared"**; RFI (4 Sep): confirmed cases in North Kivu rising; **more than 7 deaths in 10 in the community and 42 Ituri bodies untested because families refused sampling**; national contact follow-up 88 % to 31 Aug vs NK 90 % (2 Sep) vs 83.3 % (4 Sep) — irreconcilable; **US aid cuts hitting laboratory capacity (Sept 2026)**; school reopening implemented as a **three-tier green/orange/red scheme with home-based learning in red zones**; Rwampara reported as having recorded no new cases in the weeks before publication (contested — INSP records Rwampara +7, +7, +6, +5, +3 on 1–5 Sep) |
| `data/web_research/other_findings_summary.json` | **Africa CDC estimates the true number of cases may be ~3× the recorded figure**; WHO funding gap **> US$1 billion**; the **revised multisectoral 180-day plan launched in Kinshasa on 4 September, costed at US$1.3 billion**; wire copy on 2 Sep was running ~2 days behind national reporting; independent corroboration of 6,186/3,007 (31 Aug) and 6,342/3,072 (2 Sep) |
| `data/web_research/acceptance_summary.json` | **Isolation refusals 17–21 per day in Ituri alone, 30 Aug–4 Sep**, plus 19 refusals and one escapee on 5 Sep; **42 bodies blocked from post-mortem swabbing on 1 September**, falling on the following days; **Tshopo: rings around confirmed cases 20, 21 and 22 all unopened** because of community opposition; a body forcibly removed from the Pawa treatment centre (Haut-Uélé, 30 Aug); teachers in **Mambasa petitioning on 5 September for classes to be suspended**; Bunia police banning >1 pupil per motorcycle; CENCO citing stock-outs, demoralised staff and violence |
| `data/web_research/flexible_summary.json` | **WHO stochastic SEIRD: ≈ 8,210 cases by September 2026 central (low ~870, high > 66,000); the authors note the outbreak tracked the central scenario despite intensified response**; Uganda 12-week importation probability **94.2 %**; IHR EC case-based doubling 52 d / Rt **1.24**, mortality-based 21 d / Rt 1.55, true size **3–4×**; US CDC **R0 2.51**, average interval between cases **10–16 days**; historical BDBV CFR band **25–51 %**; WHO 100-day statement: **~90 confirmed cases/day over the first three months**; medRxiv school-reopening "introduction pressure" ≈ **11.0 infected school-age children nationally (2.5–97.5 %: 5.56–20.97)**; INRB/Nextstrain build dated 1 Sep with > 700 BDBV genomes |
| `data/raw/bdbv2026_mobility_data/README_bdbv2026_mobility_data.md` + `manifest.json` | Manifest `checked_at` **2026-07-27T00:18:32Z** — **unchanged for a sixth week**. IDP matrices end 2025-12-22; the March Flowminder inflow/outflow files are byte-identical (directionally unusable); short-trip origin rows repeat one cohort profile. Only the static Uganda PoE vector is used numerically (§7) |
| `data/raw/bdbv2026_mobility_data/data/cross-border-movements/processed/cross_border__poe_passengers__static.csv` | Mean weekly passengers into Uganda by DRC border health zone: Kamango/Busunga 9,158; Mutwanga/Mpondwe 7,326; Mahagi/Goli 4,150; Aru/Vurra 3,964; Ariwara/Odramacaku 3,137; Boga/Ntoroko 1,846; Binza/Busanza 919 |
| `data/processed/uganda/numerical_data_uganda_cases.csv` | Uganda daily new/cumulative confirmed, 2026-05-15 → **2026-07-28**; 0 new on all 37 days from 22 June to 28 July |
| `data/processed/uganda/numerical_data_uganda_numerical_values.csv` | Uganda snapshots 21 and 28 July, identical on every field except `total_persons_tested` (2,482 → 3,525) |
| `data/processed/uganda/numerical_data_uganda_metadata.json` | `dashboard_as_of_date 2026-07-28`, **"Updated 42 days ago"** (35 last week), `latest_cumulative_confirmed_cases 20` — the dashboard has not refreshed since ~28 July |

### 1a. Reconciling disagreeing in-repo sources

**(i) The anchor is directly attested and the whole week closes to the unit.**
`spread_summary.json` quotes each INSP sitrep by reporting day:
N°108 → 30 Aug **6,100 / 2,950** (CFR 48.4 %), N°109 → 31 Aug **6,186 / 3,007** (48.6 %),
N°110 → 1 Sep **6,250 / 3,039** (48.6 %), N°111 → 2 Sep **6,342 / 3,072** (48.4 %),
N°112 → 3 Sep **6,436 / 3,095** (48.1 %), N°113 → 4 Sep **6,522 / 3,134** (48.1 %),
**N°114 → 5 Sep 6,604 / 3,175 (CFR 48.1 %)**.
Printed-CFR check on every one: 2950/6100 = 48.36 ✓, 3007/6186 = 48.61 ✓, 3039/6250 = 48.62 ✓,
3072/6342 = 48.44 ✓, 3095/6436 = 48.09 ✓, 3134/6522 = 48.05 ✓, **3175/6604 = 48.08 ✓**.
Independent in-repo corroboration: the **GitHub CSVs** (INSP-derived but separately parsed) give
6,604 / 3,175 / 1,548 for 5 Sep; and `other_findings_summary.json` records **AP/RFI/allAfrica wire
copy giving 6,342 / 3,072 for 2 September** and **6,186 / 3,007 for 31 August**.

**(ii) Daily chain, 31 Aug → 5 Sep, closes to the unit with no interpolation and no dump.**
Cases 6100 +86 = 6186 +64 = 6250 +92 = 6342 +94 = 6436 +86 = 6522 +82 = **6,604**.
Sum of daily increments **504** = 6604 − 6100 ✓.
Deaths 2950 +57 = 3007 +32 = 3039 +33 = 3072 +23 = 3095 +39 = 3134 +41 = **3,175**. Sum **225** ✓.
Provincial splits for the same six days: Ituri 49+39+60+60+53+49 = **310**;
North Kivu 32+20+25+25+31+31 = **164**; Haut-Uélé 5+4+5+9+2+2 = **27**; Tshopo 0+1+2+0+0+0 = **3**;
Bas-Uélé 0. Sum = 310+164+27+3 = **504** ✓.
Community/intra-CTE death splits: community 43+25+24+17+30+32 = **171**; intra-CTE 14+7+9+6+9+9 =
**54**; 171 + 54 = **225** ✓.
Provincial cumulative cross-check: Ituri 5,016 → **5,326** (+310 ✓); North Kivu 836 → **1,000**
(+164 ✓, NK at 29 Aug = 828 plus 8 on 30 Aug); Haut-Uélé 222 → **249** (+27 ✓).
Ituri + NK + HU = 6,575, leaving 29 for Tshopo + South Kivu + Bas-Uélé, and deaths
2,398 + 659 + 105 = 3,162, leaving 13. **No harmonisation dump anywhere in the week.**

**(iii) The processed CSV is now clean.** Every value used above is present and correctly labelled
in `DRC_numerical_data_daily.csv`; the four transposed rows and the wrong 08-25 death value
documented in the 2026-09-01 run have been corrected upstream, and the metadata's
`insp_parser_preferred_overrides` now records 2026-08-25 = 5,713 / 2,744 explicitly. No manual
repair was needed this run.

**(iv) Contested qualitative sources.** Contact tracing remains reported in irreconcilable terms:
INSP's daily national rate 86.0 % (4 Sep) and 85.7 % (5 Sep); the government 88 % to 31 Aug; North
Kivu's own coordination 90 % on 2 Sep against INSP's 83.3 % on 4 Sep on a *larger* denominator; and
US CDC saying **up to 80 % of new cases occur outside known contacts**. These have different
denominators and no source reconciles them. As before I treat the case-origin measure as the one
tied to transmission control, so this stays a **not-working** signal that widens the upper tail
rather than moving the median. Similarly, `effectiveness_summary.json` reports Rwampara as having
had no new cases "in the weeks before publication", which INSP's own health-zone table contradicts
(+7, +7, +6, +5, +3 on 1–5 Sep, cumulative 985); I follow INSP.

## 2. Scoring the prior (2026-09-01 run, +1 horizon = 2026-09-06)

The prior's +1 target (Sunday 6 Sep) is one day beyond the newest data, so this is a near-clean
score with a one-day carry.

| Quantity (6 Sep) | Prior median | lo50–hi50 | lo90–hi90 | Observed to 5 Sep (+ est. 6 Sep) | Verdict |
|---|---|---|---|---|---|
| DRC cases cumulative | 6,595 | 6,550–6,650 | 6,505–6,830 | 6,604 (+ ≈ 68 → **≈ 6,672**) | just **above hi50**, inside 90 % |
| DRC deaths cumulative | 3,207 | 3,175–3,258 | 3,145–3,405 | 3,175 (+ ≈ 36 → **≈ 3,211**) | **inside 50 %**, ≈ median |
| DRC cases new (7 d) | 495 | 450–550 | 405–730 | 504 in 6 d (≈ 572 in 7) | above hi50 |
| Uganda cases / deaths | 20 / 2 | 20 / 2 | 20–22 / 2–3 | 20 / 2 | median exact |

(The 6 September estimate uses the observed Sunday share of the surrounding week: Sundays have run
11.1 %, 17.7 %, 13.5 %, 14.2 % and 12.9 % of the preceding Mon–Sat total over the five weeks to
30 Aug, mean **13.9 %**; 13.9 % × 504 ≈ **70**, and the last two Sunday values were 70 and 59, so I
carry **≈ 68 cases** and, at the observed Sunday death share of 14.4 % and 16.9 %, **≈ 36 deaths**.
This estimate is used for scoring and for the log-linear fit in §4a only — the anchor itself is the
attested 5 September figure.)

Six-round record of the central weekly growth assumption:

| Run | Central weekly g assumed | Delivered | Error direction |
|---|---|---|---|
| 2026-07-28 | strongly rising | slower | 1.39× **high** |
| 2026-08-04 | falling | rising | **low** |
| 2026-08-11 | 0.97 | 1.19 | **low** |
| 2026-08-18 | 1.07 | 0.87 | **high** |
| 2026-08-25 | 1.00 | 0.92 | slightly **high** |
| 2026-09-01 | 0.95 | ≈ 1.11 | **low** |

Three high, three low — no systematic bias, but a consistent failure mode: **each run over-reacts to
the last one or two weeks.** The 2026-09-01 run extrapolated a two-week fall that had already ended
by the time it was written (the rolling trough was 28 August). This run therefore refuses to
extrapolate the last week's +11 % either, and centres on an **ensemble of seven independent growth
estimates** (§4c) whose median is 0.985/week.

## 3. Frame

* **Weekly reporting week-ending = Sunday. Re-verified from first principles.** 2024-01-01 was a
  Monday; 2024 is a leap year (366 d, 366 mod 7 = 2) → 2025-01-01 Wednesday; 2025 = 365 d (mod 7 = 1)
  → **2026-01-01 Thursday**. Day-of-year of 2026-09-13 = 31+28+31+30+31+30+31+31+13 = 256;
  (256−1) mod 7 = 255 mod 7 = 3; Thursday + 3 = **Sunday** ✓. Same remainder 3 for 09-20 (263),
  09-27 (270) and 10-04 (277) ✓. forecast_date 2026-09-08 is doy 251, (251−1) mod 7 = 5 →
  **Tuesday**; the anchor 2026-09-05 is doy 248, remainder 2 → **Saturday**. Corroboration: WHO
  weekly external situation reports 11, 12, 14 and 15 carry data "as of" 26 July (doy 207,
  remainder 3), 2 August (214), 16 August (228) and 23 August (235) — all Sundays ✓.
* **Horizons** (the next four Sunday week-endings on/after 2026-09-08): **+1 = 2026-09-13,
  +2 = 2026-09-20, +3 = 2026-09-27, +4 = 2026-10-04.** The DRC anchor 2026-09-05 is a **Saturday**
  (the newest INSP sitrep, N°114, carries data as of that date), so the **+1 increment spans 8 days**
  (06–13 Sep) and +2…+4 are clean 7-day steps. `+0` = anchor_date, so cumulative = anchor + running
  sum of weekly-new by construction, **at every percentile**.
* **Affected countries with active/ongoing transmission: DRC only.** The four country-level records
  in `spread_summary.json` are DRC (`active`), Uganda (`ended`), France (single medevac case,
  24 June) and Germany (medevac, no dates). Uganda's MoH declared its outbreak over on 28 July 2026
  and **WHO formally declared it over in the last week of August 2026**; WHO report 15 records 38
  consecutive case-free days as of 23 August. Uganda is *closed*, not contained-but-not-closed.
  I still emit its 16 rows for continuity with the six prior runs and because cross-border exposure
  became **more** live this week (§7) — but explicitly as a **closed-episode / reintroduction**
  forecast: median frozen at the historical cumulative, non-zero upper tail only. Excluded entirely:
  France and Germany (single exported/medevac cases in recovered or isolated responders, no
  in-country chain). Haut-Uélé, Tshopo, Bas-Uélé and South Kivu are real DRC transmission settings
  but have no independent series in the repo and sit inside the national total.
* **Anchors**
  * **DRC — `anchor_date 2026-09-05`: 6,604 confirmed cases, 3,175 confirmed deaths** (INSP SitRep
    N°114; crude CFR **48.08 %** = the 48.1 % printed; 61 of 151 health zones in 6 provinces;
    246 of 3,104 health areas; 1,548 recoveries). `days_from_anchor` **8 / 15 / 22 / 29**.
  * **Uganda — `anchor_date 2026-07-28`: 20 confirmed cases, 2 confirmed deaths** (MoH dashboard
    as-of 2026-07-28; metadata "Updated **42 days ago**"). Corroborated by the WHO end-of-outbreak
    declaration and by WHO report 15. `days_from_anchor` **47 / 54 / 61 / 68**.

## 4. DRC — the arithmetic

### 4a. Weekly-new confirmed, two ways

**Sunday-to-Sunday cumulative differences** (the reporting week):

| Week ending (Sun) | Cases | cases/day | Deaths | deaths/day | death:case |
|---|---|---|---|---|---|
| 2026-08-02 | 3802−3262 = **540** | 77.1 | 1707−1437 = **270** | 38.6 | 0.500 |
| 2026-08-09 | 4381−3802 = **579** | 82.7 | 2011−1707 = **304** | 43.4 | 0.525 |
| 2026-08-16 | 5021−4381 = **640** | 91.4 | 2378−2011 = **367** | 52.4 | 0.573 |
| 2026-08-23 | 5584−5021 = **563** | 80.4 | 2680−2378 = **302** | 43.1 | 0.536 |
| 2026-08-30 | 6100−5584 = **516** | 73.7 | 2950−2680 = **270** | 38.6 | 0.523 |
| 2026-09-06 | 504 in 6 d + est. 68 = **≈ 572** | ≈ 81.7 | 225 + est. 36 = **≈ 261** | ≈ 37.3 | ≈ 0.456 |

**Saturday-to-Saturday 7-day differences** (all observed, no estimate):

| 7 days ending (Sat) | Cases | Deaths | death:case |
|---|---|---|---|
| 2026-08-08 | 4294−3748 = **546** | — | — |
| 2026-08-15 | 4945−4294 = **651** | 2325−1960 = **365** | 0.561 |
| 2026-08-22 | 5514−4945 = **569** | 2642−2325 = **317** | 0.557 |
| 2026-08-29 | 6041−5514 = **527** | 2911−2642 = **269** | 0.510 |
| **2026-09-05** | 6604−6041 = **563** | 3175−2911 = **264** | **0.469** |

**The 7-day rolling case total, day by day** (`cum(t) − cum(t−7)`), is the clearest picture:

640 (16 Aug), 656, 642, 625, 648, 615, 569, 563, 551, 505, 504, 488, **487 (28 Aug)**, 527, 516,
530, 537, 548, 573, **577 (4 Sep)**, 563 (5 Sep).

**Peak 656 on 17 August, trough 487 on 28 August (−26 %), rebound to 563–577 by 3–5 September
(+16 % off the trough).** The decline the prior run projected was real up to 28 August and has since
reversed. This is a V, not a downturn.

### 4b. Where the rebound comes from — the structural decomposition

| Province | 17–23 Aug | 24–30 Aug | 31 Aug – 5 Sep | rate change | share of last 6 d |
|---|---|---|---|---|---|
| **Ituri** | 398 (56.9/d) | 361 (51.6/d) | 310 in 6 d (**51.7/d**) | −9.3 % then **0.0 %** | **61.5 %** |
| **North Kivu** | 121 (17.3/d) | 108 (15.4/d) | 164 in 6 d (**27.3/d**) | −10.7 % then **+77 %** | **32.5 %** |
| Haut-Uélé | 41 (5.9/d) | 41 (5.9/d) | 27 in 6 d (4.5/d) | −24 % | 5.4 % |
| Tshopo | 0 | 4 | 3 | — | 0.6 % |
| Bas-Uélé | 1 | 2 | 0 | — | 0 % |

**The entire national rebound is North Kivu.** Ituri, 80.6 % of the cumulative burden, is flat.

This is exactly what WHO's report 15 (data to 23 Aug) had already found on 21-day windows:
**Ituri −13.4 % and North Kivu +32.5 %**, with NK's share of newly reported cases rising
12.9 % → 17.6 %. Two weeks later NK's share of the *daily* count is **32.5 %**, and on 5 September
NK alone supplied **37.8 %** of national new cases.

### 4c. Is the rebound real, or a testing/reporting artifact? (the discriminating test)

**Laboratory denominators, directly read, comparable multi-day windows:**

*Ituri:*

| Window | Samples | Positives | Samples/day | Positivity |
|---|---|---|---|---|
| 16 – 20 Aug | 1,451 | 316 | 290.2 | **21.8 %** |
| 26 – 30 Aug | 152+292+358+342+311 = **1,455** | 52+43+66+61+44 = **266** | 291.0 | **18.3 %** |
| **31 Aug – 5 Sep** | 255+347+267+287+341+292 = **1,789** | 49+39+60+60+53+49 = **310** | **298.2** | **17.3 %** |

*North Kivu:*

| Window | Samples | Positives | Samples/day | Positivity |
|---|---|---|---|---|
| 16 – 20 Aug | 681 | 84 | 136.2 | **12.3 %** |
| 26 – 30 Aug | 185+185+185+157+199 = **911** | 22+13+12+28+8 = **83** | 182.2 | **9.1 %** |
| **31 Aug – 5 Sep** | 224+110+110+176+189+96 = **905** | 32+20+25+25+31+31 = **164** | **150.8** | **18.1 %** |

**The two provinces are telling opposite stories, and both stories are credible.**

* **Ituri: a genuine, slow easing.** Positivity 21.8 % → 18.3 % → **17.3 %** on a sample volume that
  is *rising* (290 → 291 → 298/day). A widening denominator dilutes positivity, so a fall in
  positivity on a widening denominator cannot be manufactured by ascertainment contraction. Ituri's
  own confirmations are flat and its 21-day WHO comparison is −13.4 %.
* **North Kivu: a genuine escalation, on a denominator that is shrinking.** Positivity
  12.3 % → 9.1 % → **18.1 %** — a doubling — while samples/day fell 182 → 151 (−17 %). On
  5 September NK returned **31 positives from only 96 samples (32.3 %)**. Rising positivity on a
  narrowing denominator is the classic signature of an epidemic outrunning its testing: the reported
  NK count is a **floor**, not a ceiling.

Combined Ituri + North Kivu: samples/day 473.2 (26–30 Aug) → **449.0** (31 Aug–5 Sep, −5.1 %) while
positivity rose **14.75 % → 17.59 %** (+19 % relative) and positives/day rose 69.8 → **79.0**
(+13.2 %). This is the exact mirror image of the signal that moved the median down last week.

**Second leg — the surveillance funnel is flat while confirmations rose.** Alerts, directly read,
six-day windows: 25–30 Aug 2371+2026+2033+2025+1830+1628 = **11,913** → 31 Aug–5 Sep
2445+1705+2610+1792+2144+1628 = **12,324** (**+3.5 %**). Validated suspected cases:
390+431+400+395+320+258 = **2,194** → 454+348+433+345+399+286 = **2,265** (**+3.2 %**).
Confirmations over the same windows rose 444 → **504** (**+13.5 %**), so the **yield per validated
suspected case rose 20.2 % → 22.3 %**. The rebound is not a funnel-widening artifact.

**Third leg — the detection-ceiling diagnostic fires the *other* way.** The signature of saturated
detection is flat cases with a *rising* death:case ratio. Here cases rose and the ratio **fell**
(0.557 → 0.510 → 0.469). That rules out "we are just finding the same epidemic through more corpses".

**Fourth leg — North Kivu's own capacity and geography.** NK bed occupancy has run
128.2 % (30 Aug) → 118.6 % → 102.7 % → 107.7 % → **115.0 % (5 Sep, 253 patients for 220 beds)**;
its contact list grew from 9,491 to 10,163 in a single day; **Kayna, "an area previously considered
cleared", became the 61st affected health zone on 4 September**, taking NK to 16/34; and confirmed
cases were reported on 5 September in Butembo, Katwa, Beni, Kyondo, Masereka and Lubero
simultaneously. NK's provincial CFR is **65.9 %**, the highest of the six provinces, against Ituri's
45.0 %.

**Counter-evidence that stops me projecting NK's +77 % forward, or imposing acceleration.**
1. **Ituri is 80.6 % of the epidemic and is flat-to-easing** on a widening laboratory denominator,
   and WHO's 21-day comparison already had it at −13.4 %.
2. **A +77 % weekly step in one province is not a sustainable rate**; part of it is catch-up after
   NK's own trough (108 in 24–30 Aug), and the province's 5 September sample volume (96) was its
   lowest of the week, so the level is noisy.
3. **Capacity keeps expanding**: Ituri 978 beds with occupancy still only 52.1 %; Lita extension
   delivered (6 tents, 12 beds); Matanda CTE and Musienene CT works ongoing; MSF's Beni centre;
   19 laboratories able to process > 3,000 samples/day.
4. **A revised 180-day national plan was launched on 4 September**, costed at US$1.3 billion, with
   > £50 m of new UK money — inside the window, though its effect on *reported confirmed cases* by
   4 October is at best marginal.
5. **The school reopening was implemented as a tiered scheme** (green/orange/red, with home-based
   learning by worksheet/radio in red zones) rather than the blanket return assumed last week, which
   trims the medRxiv "introduction pressure" of ≈ 11 infected school-age children.

**Counter-evidence that keeps the upper tail fat.**
1. **US CDC: up to 80 % of new cases occur outside known contacts**, and containment measures remain
   below the response's own targets, with "uncontrolled expansion" language (AP, 2 Sep).
2. **Ring opening is failing**: Ituri opened **18 of 60** expected rings (30.0 %) and North Kivu
   **10 of 30** (33.3 %) on 5 September, attributed to insufficient decontamination teams.
3. **Refusals are rising**: **30 bodies unswabbed in Ituri on 5 September against 7 the day before**
   (42 on 1 September); 17–21 isolation refusals per day in Ituri; 2,581 refusals of screening and
   2,998 of handwashing in Ituri on 5 September; a body forcibly removed from the Pawa CTE; Tshopo's
   rings around cases 20, 21 and 22 all unopened.
4. **Points of entry are barely functioning**: only **31.8 % of strategic PoE/PoC operational
   overall, 9.1 % in Ituri**, while 258,604 people passed through them on 5 September alone.
5. **Reporting completeness is patchy**: 84.6 % overall on 5 Sep, South Kivu 55.5 %, Haut-Uélé
   55.0 %, Bas-Uélé not reporting at all on 4 Sep. Haut-Uélé is confirming on 8–37 samples/day.
6. **Every documented revision in this series has been upward**, and a live backlog exists: Ituri's
   unallocated confirmed deaths grew **354 → 361 → 366** on 3–5 September.
7. **US aid cuts are hitting laboratory capacity** (September 2026 reporting), i.e. the denominator
   that is already shrinking in North Kivu.
8. **Africa CDC puts true cases at ~3× reported**; the IHR EC at 3–4×; WHO's stochastic SEIRD
   central is ≈ 8,210 by September with a high scenario > 66,000, and its authors note the outbreak
   **tracked the central scenario despite intensified response**.

### 4d. Central growth — an ensemble, not a single window

Seven independent estimates of the weekly growth factor g, all computed here from in-repo data:

| # | Framing | g/week |
|---|---|---|
| 1 | Log-linear fit to the 7-day rolling total, **21 days** (16 Aug–5 Sep), slope −0.0091016/day | **0.938** |
| 2 | Log-linear fit to the 7-day rolling total, **14 days** (23 Aug–5 Sep), slope +0.0064643/day | **1.046** |
| 3 | Log-linear fit to five **Saturday** weeks 546, 651, 569, 527, 563, slope −0.014999 | **0.985** |
| 4 | Log-linear fit to five **Sunday** weeks 579, 640, 563, 516, ≈572, slope −0.023966 | **0.976** |
| 5 | Non-overlapping **14-day blocks**: 1,220 (9–22 Aug) → 1,090 (23 Aug–5 Sep), ratio 0.893 over 2 wk | **0.945** |
| 6 | Last **Saturday-week ratio** 527 → 563 | **1.068** |
| 7 | **Structural** (province shares × province growth): 0.615×0.97 + 0.325×1.15 + 0.060×0.95 | **1.028** |

Worked arithmetic for #3: ln y = 6.30262, 6.47851, 6.34388, 6.26720, 6.33328; Σ = 31.72549;
ȳ = 6.345098; Σ(x−x̄)² = 10; Σ(x−x̄)(y−ȳ) = 0.084956 − 0.133412 + 0 − 0.077898 − 0.023636 =
**−0.14999**; slope = −0.014999 → g = e^(−0.015) = **0.9851**; fitted level at the last week
= e^(6.345098 − 0.029998) = e^6.315100 = **552**.
Worked arithmetic for #4: ln y = 6.36130, 6.46147, 6.33328, 6.24613, 6.34914; ȳ = 6.350264;
Σ(x−x̄)(y−ȳ) = −0.022072 − 0.111206 + 0 − 0.104134 − 0.002248 = **−0.23966**; slope = −0.023966 →
g = **0.9763**.
Worked arithmetic for #1: n = 21, Σ(x−x̄)² = 770, Σ(x−x̄)(y−ȳ) = −7.00822 → slope = −0.0091016/day
→ ×7 = −0.0637 → g = **0.9383**. Its fitted end-value is 514 against an actual 563 — the residuals
at the last three days are all positive and rising, which is precisely why a single log-linear trend
through the V is misspecified and why I use the ensemble.

**Median of the seven = 0.985; mean = 0.998.** The data support a **plateau**, not a decline and not
a re-acceleration.

### 4e. Right-truncation on the anchor day — quantified, and small

Daily confirmations 31 Aug – 5 Sep: 86, 64, 92, 94, 86, **82**. Day-of-week means over the last three
weeks: Mon (84, 72, 86) 80.7; Tue (103, 57, 64) 74.7; Wed (82, 81, 92) 85.0; Thu (85, 69, 94) 82.7;
Fri (83, 82, 86) 83.7; **Sat (56, 96, 82) 78.0**; Sun (70, 59, —) 64.5. The anchor day 5 September is
a Saturday and its 82 is **5 % above** the Saturday mean, so there is no Saturday shortfall.

Three indicators on 5 September: alerts **1,628** vs a 31 Aug–5 Sep mean of 2,054 (−21 %); validated
suspected cases **286** vs a mean of 378 (−24 %); Ituri samples **292**, close to the 298 mean, at
16.8 % positivity — but **North Kivu samples 96 against a 151 mean (−36 %)**, at 32.3 % positivity.
Only North Kivu shows a depressed laboratory denominator, worth perhaps 5–10 confirmations.
I therefore apply a **+1 %** carry, taking the 7-day rate of 80.4/day to **r₀ ≈ 81.0/day
(≈ 567/week)** — deliberately minimal, because over-correcting for truncation is what the
2026-08-25 run got wrong and the 2026-09-01 run corrected.

### 4f. Central path for cases

Level entering the window: **r₀ ≈ 567/week ≈ 81.0/day** — above the 14-day mean (77.9/day), equal
to the 7-day mean (80.4/day), below the 6-day mean (84.0/day) and below the last three days (87.3/day).

Central weekly growth **1.02, 1.00, 0.98, 0.96** — a slight near-term firmness on North Kivu's
momentum, then a shallow easing as Ituri's decline reasserts itself and NK's surge decelerates.
Geometric mean over the four weeks = (1.02 × 1.00 × 0.98 × 0.96)^(1/4) = 0.959616^0.25 =
e^(−0.041222/4) = **0.9898/week**, i.e. essentially the ensemble median of 0.985.
*Why not 0.95 (last run's call):* the rolling trough was 28 August and the series has risen 16 %
since; North Kivu positivity doubled on a shrinking denominator; the funnel is flat while
confirmations rose 13.5 %; a 61st health zone opened in a "previously cleared" area; and 80 % of new
cases are outside known contacts. *Why not 1.10 (the last week's realised rate):* Ituri, 80.6 % of
the epidemic, is flat with falling positivity on rising volume; NK's +77 % is a one-window step off
its own trough; and every one of the six prior rounds that extrapolated a single window missed.
**No turning point is imposed, and no acceleration is imposed:** the median never grows faster than
the fastest ensemble member (1.068) nor declines faster than the slowest (0.938).

| Horizon | days | weekly-equivalent rate | increment | implied weekly g |
|---|---|---|---|---|
| +1 (to 13 Sep) | **8** | 567 × 1.02 = 578.3 (82.6/d) | 82.6 × 8 = 660.9 → **660** | 1.02 |
| +2 (to 20 Sep) | 7 | 578.3 × 1.00 = 578.3 | **580** | 1.00 |
| +3 (to 27 Sep) | 7 | 578.3 × 0.98 = 566.7 | **565** | 0.98 |
| +4 (to 04 Oct) | 7 | 566.7 × 0.96 = 544.0 | **545** | 0.96 |

Cumulative: 6604 + 660 = **7,264**; +580 = **7,844**; +565 = **8,409**; +545 = **8,954**.

**Benchmark checks.**
(a) The WHO stochastic SEIRD *central* scenario is **≈ 8,210 cases by September 2026**; my median at
27 September is **8,409** and at 20 September **7,844**, so interpolating to 30 September gives
≈ 8,700 — **6 % above** the WHO central, consistent with the same source's observation that the
outbreak has *tracked* the central scenario. Its low (~870) and high (> 66,000) bracket P05 and P95
with room to spare.
(b) Implied Rt: r = ln(1.02)/7 = +0.0028297/day at +1 and ln(0.96)/7 = −0.0058310/day at +4; with the
US CDC-cited **average interval between cases of 10–16 days** (mid-point 13 d), Rt = e^(0.036786) =
**1.04** at +1 and e^(−0.075803) = **0.93** at +4 — a plateau tipping into a mild decline, against
the IHR EC's period-average case-based Rt of 1.24 and R0 2.51. My **P95 path implies Rt ≈ 1.25**,
i.e. the top of my band sits exactly on the IHR EC's period-average regime, and **P05 implies
Rt ≈ 0.75**.
(c) WHO's 100-day statement gives a **daily average of ~90 confirmed cases over the first three
months**; my median runs 82.6 → 77.9/day — still a very large epidemic, marginally below its own
three-month average.
(d) At Africa CDC's **~3×** under-ascertainment, my +4 median maps to **≈ 26,900 true cases**
(3–4× per the IHR EC gives 26,900–35,800).

### 4g. Deaths and CFR — the one clear turn in the data

Same-window new deaths / new cases on 7-day Saturday windows: 0.561, 0.557, 0.510, **0.469**;
on Sunday weeks 0.573, 0.536, 0.523, ≈0.456; on the last six days 225/504 = **0.446**.

Crude cumulative CFR: 44.90 % (2 Aug) → 45.90 % (9 Aug) → 47.36 % (16 Aug) → 47.99 % (23 Aug) →
48.36 % (30 Aug) → **48.08 % (5 Sep)**. Step-ups **+1.00, +1.46, +0.63, +0.37, −0.28 pp/week** —
**the first fall of the outbreak.**
Resolved-case CFR: 3175/(3175+1548) = **67.22 %** (5 Sep), against 68.06 % (29 Aug), 68.77 %
(22 Aug), 69.09 % (15 Aug) — falling steadily.
Recoveries 1,383 (30 Aug) → **1,548** (5 Sep) = 165 in 6 days (**27.5/day**, up from 23.7/day).

**Why the ratio is falling, from the data.** Laboratory results split living vs deceased,
31 Aug–5 Sep: **Ituri 223 living / 87 deceased (28.1 % post-mortem)**; **North Kivu 82 / 82 (50.0 %
post-mortem)**. Ituri bed occupancy rose 44.4 % → **52.1 %** on 978 beds with admissions 53 → 96 →
100. Ituri is now capturing most of its confirmations *alive*. Meanwhile the community share of
confirmed *deaths* actually **rose** (171/270 = 63.3 % in 24–30 Aug → 171/225 = **76.0 %** in
31 Aug–5 Sep, and INSP records 78.0 % on 5 September), so the fall is better ascertainment of living
cases, not better survival.

**Mix check.** Province-weighted expectation for the last six days: 0.615 × (124/310 = 0.400 Ituri) +
0.325 × (93/164 = 0.567 NK) + 0.060 × ≈0.10 = 0.246 + 0.184 + 0.006 = **0.436**, against the observed
national **0.446** ✓. North Kivu's rising share therefore puts a **floor** under the national ratio
even as Ituri's own ratio falls.

Central same-window ratio **0.455, 0.450, 0.445, 0.440** — between the last 7-day observation
(0.469) and the last 6-day observation (0.446), then easing very gently. It decelerates rather than
extrapolating the −0.044/week fall of the last three windows, because (i) North Kivu (0.567) is
gaining share, (ii) the community-death share is *rising* and post-mortem swabbing is being refused
(30 bodies on 5 Sep), which suppresses reported deaths and could reverse, and (iii) 366 unallocated
Ituri treatment-centre deaths are a live reconciliation risk. It stays far above the historical BDBV
**25–51 %** band's midpoint because these reported confirmations remain **death-enriched by
post-mortem swabbing**.

* +1: 0.455 × 660 = 300.3 → **300**; cumulative **3,475**
* +2: 0.450 × 580 = 261.0 → **260**; cumulative **3,735**
* +3: 0.445 × 565 = 251.4 → **250**; cumulative **3,985**
* +4: 0.440 × 545 = 239.8 → **240**; cumulative **4,225**

Implied crude cumulative CFR: **47.84 %, 47.62 %, 47.39 %, 47.19 %** — step-downs of −0.24, −0.22,
−0.23, −0.20 pp from 48.08 %, continuing the observed −0.28 pp turn and staying far below the
67.22 % resolved-case figure. Implied deaths/day at +1 = 300/8 = **37.5**, exactly the observed
37.5/day (6-day) and 37.7/day (7-day) ✓. Increment CFR over the four weeks 1,050/2,350 = **44.7 %**,
**below** the observed last fortnight (269+264)/(527+563) = 533/1,090 = **48.9 %** and inside the
historical BDBV 25–51 % band.

*Lag treatment.* Deaths are modelled off same-window cases rather than lagged cases because
**76–78 % of confirmed deaths in this series are community deaths confirmed by post-mortem swab** —
for those, death confirmation *is* case confirmation and the lag is zero. Only the 22–24 % intra-CTE
component carries a true case-to-death lag, which is why the ratio path is allowed to drift slowly
rather than being held fixed.

### 4h. Intervals (coherent percentile paths)

Each percentile is a **single internally consistent scenario path**, so `cumulative = anchor + Σ new`
holds exactly at every percentile, not only at the median.

**Calibrating the width.** Week-on-week ratios of Saturday-ending 7-day windows since mid-July (the
week ending 25 July net of its documented +272 retrospective dump, i.e. 584): 548/584 = 0.938;
546/548 = 0.996; 651/546 = 1.192; 569/651 = 0.874; 527/569 = 0.926; 563/527 = 1.068.
Logs −0.06400, −0.00366, 0.17564, −0.13466, −0.07687, 0.06578; mean −0.006295; Σ of squared
deviations 0.063091; variance (n−1 = 5) 0.012618 → **SD = 0.1123 per week in log space** (the prior
run's Sunday-week estimate was 0.129, so this is stable).
Separately, the **trend** itself is uncertain: the logs of the seven ensemble g values in §4d are
−0.064, 0.045, −0.015, −0.024, −0.057, 0.066, 0.030; mean −0.0027; Σ squared deviations 0.015375;
variance (n−1 = 6) 0.0025625 → **SD = 0.0506 per week**, and this compounds linearly with horizon.
Combined SD on the log of the increment at horizon h = √(0.12² + (h × 0.0506)²):
**h=1: 0.130; h=2: 0.157; h=3: 0.194; h=4: 0.235.**
A one-week 50 % interval is therefore ×e^(±0.6745 × 0.130) = ×0.916 to ×1.092 and a 90 % interval
×e^(±1.645 × 0.130) = ×0.807 to ×1.238. On a +1 median of 660 that is **605–721 (50 %)** and
**533–817 (90 %)** before adding dump risk on the upside and suppression risk on the downside.

| Path | +1 increment | weekly g (+2…+4) | death:case | Scenario |
|---|---|---|---|---|
| **P05** | 520 | 0.857, 0.846, 0.864 | 0.42→0.36 | The North Kivu step proves a one-week detection catch-up; Ituri's easing generalises as the US$1.3 bn 180-day plan, 978 Ituri beds at 52 % occupancy, the Lita/Matanda/Musienene works and MSF Beni bite; and, simultaneously, refusals (30 bodies unswabbed, 19 isolation refusals), a 9.1 %-functional Ituri PoE network, aid-cut-driven laboratory contraction and Haut-Uélé/Bas-Uélé non-reporting suppress confirmations |
| **P25** | 605 | 0.95, 0.94, 0.93 | 0.44→0.41 | The 21-day rolling fit (0.938/week) is the true trend and the rebound was noise |
| **P50** | 660 | 1.00, 0.98, 0.96 | 0.455→0.440 | Plateau, centred on the ensemble of seven growth estimates (§4d) |
| **P75** | 725 | 1.06, 1.06, 1.05 | 0.48→0.51 | North Kivu's expansion broadens along Beni–Butembo–Katwa–Kayna–Lubero–Kyondo while Ituri stops easing; ring opening stays at 30 %; the tiered school restart still seeds chains that surface at +2/+3 given the 10–16-day interval between cases |
| **P95** | 950 | ~1.13 plus dumps | 0.52→0.58 | Re-acceleration on both flanks with 80 % of cases outside known contacts, NK testing unable to keep up (32.3 % positivity on 96 samples), **plus harmonisation dumps**. Sized on precedent: the 22 July dump was 272 cases = 10.7 % of the then-cumulative 2,536; 8.5 % of 6,604 ≈ 560, split ~150 into +1 and ~130/160/190 across +2…+4, on top of underlying growth of ~1.13/week (Rt ≈ 1.25, the IHR EC's own period average). Ituri's 366 unallocated deaths make a death reconciliation live |

**Case increments and cumulatives**
P05 520 / 390 / 330 / 285 → 7,124 / 7,514 / 7,844 / 8,129
P25 605 / 505 / 475 / 440 → 7,209 / 7,714 / 8,189 / 8,629
P50 660 / 580 / 565 / 545 → 7,264 / 7,844 / 8,409 / 8,954
P75 725 / 675 / 715 / 750 → 7,329 / 8,004 / 8,719 / 9,469
P95 950 / 1,070 / 1,220 / 1,390 → 7,554 / 8,624 / 9,844 / 11,234

**Death increments and cumulatives**
P05 215 / 155 / 125 / 100 → 3,390 / 3,545 / 3,670 / 3,770
P25 265 / 215 / 200 / 180 → 3,440 / 3,655 / 3,855 / 4,035
P50 300 / 260 / 250 / 240 → 3,475 / 3,735 / 3,985 / 4,225
P75 350 / 330 / 355 / 385 → 3,525 / 3,855 / 4,210 / 4,595
P95 495 / 580 / 685 / 805 → 3,670 / 4,250 / 4,935 / 5,740

**Asymmetry is deliberate.** At +4, cases: median 8,954, lo90 8,129 (−825), hi90 11,234 (+2,280) — a
**2.8:1 upside skew**. The absolute 90 % width widens from last run's 2,380 to **3,105**, and that
widening is justified even though the anchor is cleaner than last week's: the *direction* question
has been answered in opposite ways by consecutive weeks, the epidemic has visibly changed its
geographic engine from Ituri to North Kivu mid-window, North Kivu's laboratory denominator is
contracting exactly where cases are rising, ring opening is at 30 %, 80 % of cases are outside known
contacts, and the +1 step is 8 days rather than 7. Reporting *suppression* is real but bounded — a
cumulative series cannot fall.

**Implied cumulative crude CFR at +4 by path:** 3770/8129 = **46.38 %**; 4035/8629 = **46.76 %**;
4225/8954 = **47.19 %**; 4595/9469 = **48.53 %**; 5740/11234 = **51.09 %**. All lie between the
observed crude **48.08 %** and the **67.22 %** resolved-case figure, except that P05–P50 sit
0.9–1.7 pp *below* the current crude — which is the arithmetic consequence of an increment CFR below
the running average, i.e. exactly the turn the data have just made, not an inconsistency.
**Increment** CFRs over the four weeks: 595/1,525 = **39.0 %** (P05), 860/2,025 = **42.5 %** (P25),
1,050/2,350 = **44.7 %** (P50), 1,420/2,865 = **49.6 %** (P75), 2,565/4,830 = **53.1 %** (P95).
P05 through P75 all sit **inside** the historical BDBV **25–51 %** band; only P95 exceeds it, and
only because that path assumes a reallocation of the 366 unallocated Ituri treatment-centre deaths
on top of post-mortem-enriched confirmation. The P50 increment CFR (44.7 %) is **below** the last
fortnight's *observed* 48.9 %.

## 5. What changed from the prior run, and why

1. **The decline is off; the plateau is back.** The 7-day rolling case total troughed at **487 on
   28 August** — before the prior run was written — and has risen to **563–577**. Central g goes
   from 0.95 → 0.94 back to **1.02 → 0.96** (four-week geometric mean 0.990). The +4 case median
   rises from 7,920 (27 Sep) to **8,954 (4 Oct)**; on the common date of 27 September the median
   moves 7,920 → **8,409**, i.e. **+6.2 %**.
2. **The engine of the epidemic changed province.** Ituri is flat (51.6 → 51.7 cases/day) and North
   Kivu is up **+77 %** (15.4 → 27.3/day), taking NK from 21 % to **32.5 %** of national new cases.
   WHO's own report 15 had already measured this on 21-day windows (Ituri −13.4 %, NK +32.5 %).
3. **The laboratory evidence reversed.** Two weeks running, positivity had fallen on a widening
   denominator. This week combined Ituri + NK positivity **rose 14.75 % → 17.59 % on 5 % fewer
   samples per day**, and NK's positivity **doubled on 17 % fewer samples**, reaching 32.3 % on 96
   samples. That is the strongest single reason the median stops declining.
4. **Deaths turned before cases did — the opposite way.** Crude cumulative CFR **fell for the first
   time** (48.36 % → 48.08 %), the same-window death:case ratio ran 0.557 → 0.510 → **0.469**, and
   Ituri's laboratory results are now **72 % living cases**. The death median therefore *falls*
   relative to last week's path (0.520→0.505 becomes 0.455→0.440) even as the case median rises.
5. **Geographic expansion resumed after a pause.** **Kayna (North Kivu), an area "previously
   considered cleared", became the 61st affected health zone on 4 September**; NK is now 16/34.
6. **The school reopening turned out milder than modelled.** It was implemented as a tiered
   green/orange/red scheme with home-based learning in red zones, not a blanket return — so the
   medRxiv introduction-pressure estimate now sits in the intervals rather than pushing the median.
7. **Two new response inputs, both too late to move the median:** the revised **180-day plan
   (US$1.3 bn) launched 4 September** and **> £50 m of new UK money**. Ervebo remains outside the
   epicentres (1,834 + 500 vaccinated, all in Tshopo and Bas-Uélé) and the repo record states it
   **should not be used programmatically for BDBV**; it contributes to P05 only.
8. **A new documented downside on reported deaths:** post-mortem swabbing refusals jumped to
   **30 bodies unswabbed in Ituri on 5 September** (7 the day before, 42 on 1 September). This
   suppresses *reported* confirmed deaths and is one reason the death band is wide on both sides.
9. **The processed CSV is clean again.** The four column-shifted rows and the wrong 08-25 death value
   documented last week have been repaired upstream; no manual reconstruction was needed.
10. **Uganda's reintroduction hazard is raised from 10 % to 11 %/week**, because **Mutwanga — the
    Mpondwe corridor health zone, 7,326 mean weekly crossings into Uganda — recorded a confirmed
    case on 31 August** and North Kivu is the accelerating province (§7).

## 6. Assumptions and where the data were too thin

1. **Reported ≠ true.** Africa CDC puts the true epidemic at **~3× reported** and the IHR Emergency
   Committee at 3–4×. This forecasts the *reported confirmed* series only. It says nothing about
   curve-shape change in true incidence, spillover, or under-ascertainment.
2. **The anchor is directly attested** (INSP N°114, 5 Sep, 6,604 / 3,175, CFR 48.1 % ✓) and is
   cross-checked three ways: the printed CFR reproduces to 0.02 pp; the daily provincial splits sum
   to the increment exactly (504) with no residual; and the GitHub CSV metadata carries the identical
   `latest_value` 6604 / 3175 / 1548. No PDF in this repo has `downloaded_report: true`, so every
   INSP value here is a parse or a narrative quotation, not a read of the source document.
3. **The 6 September Sunday value is an estimate, not data**, and is used only for the Sunday-week
   log-linear fit (#4 of seven) and for scoring the prior. The anchor and every forecast row use the
   attested 5 September figures. The +1 horizon is therefore an **8-day** increment.
4. **No harmonisation dump is reported in 31 August – 5 September** — the provincial splits sum
   exactly to the cumulative increment. This week's rebound is treated as signal. But Ituri's
   **366 unallocated confirmed deaths** (354 → 361 → 366 on 3–5 Sep) are a live reconciliation risk
   carried in the P75/P95 paths.
5. **Laboratory windows are 5 or 6 days, not full weeks**, because 23–25 August lab data are absent
   from the repo. The Ituri comparison is nonetheless near-like-for-like on volume (1,451 / 1,455 /
   1,789 samples at 290 / 291 / 298 per day).
6. **CFR mechanism.** Deaths are modelled off same-window cases at 0.440–0.455, not off a lagged
   infection-fatality logic, because 76–78 % of confirmed deaths here are post-mortem community
   confirmations for which death and case confirmation coincide. If Ituri's shift toward living-case
   detection continues and post-mortem refusals persist, deaths land near lo50; if North Kivu's share
   keeps rising (0.567 ratio) or the 366 unallocated deaths are released, deaths land near hi50/hi90.
7. **Ervebo is in the intervals, not the median.** The repo record states rVSV-ZEBOV **should not be
   used programmatically for Bundibugyo virus disease** because evidence of cross-protection is
   insufficient; the campaign covers **Tshopo and Bas-Uélé only** (1,834 vaccinated to 3 Sep plus
   500 at Buta on 5 Sep, residual stock zero), not Ituri or North Kivu. It contributes to P05 only.
8. **Mobility used qualitatively, with one numerical exception.** The mirror is unchanged since
   2026-07-27 for a **sixth** week: IDP matrices end 2025-12-22; the March Flowminder inflow/outflow
   files are byte-identical (directionally unusable); short-trip origin rows repeat one cohort-level
   profile. Only the static Uganda PoE vector is used numerically, in §7.
9. **Too thin for a defensible separate forecast:** province-level series as standalone forecasts
   (Haut-Uélé confirms on 8–37 samples/day at 5–27 % positivity and its reporting completeness was
   55.0 % on 5 Sep; Bas-Uélé did not report at all on 4 Sep; South Kivu reporting completeness
   55.5 %); the suspected series (`national_cumulative_suspected_deaths` stops 2026-07-11,
   `national_cumulative_suspected_cases` stops 2026-08-04); and any spatial metapopulation forecast,
   for the mobility reasons above. The province decomposition in §4b is used to *inform* the national
   median, not published as separate rows.
10. **France and Germany are not forecast:** single exported or medevac cases in recovered or
    isolated responders, no in-country chain (both are `location_level: country` records in
    `spread_summary.json` with a single or no case date).

## 7. Uganda — closed episode, reintroduction tail only

Evidence: 20 confirmed cases and 2 confirmed deaths since 15 May; **last confirmed case 21 June**;
0 new cases on every one of the 37 days from 22 June to 28 July in the daily series; the 21 and
28 July snapshots identical on every field (0 admissions, 0 active contacts, 821/831 contacts through
21-day follow-up, 18 recoveries, 5,465 travellers screened, 3,525 persons tested → positivity
20/3,525 = **0.57 %**). Uganda's MoH declared the outbreak over on 28 July 2026 and **WHO formally
declared it over in the last week of August 2026**; **WHO external situation report 15 (data as of
23 August) records 38 consecutive days without a new confirmed case** since the last patient was
discharged on 16 July. The dashboard metadata reads "Updated **42 days ago**", so no Uganda situation
report arrived this week either. No in-repo source reports a Uganda case after 21 June, so the hazard
clock runs from **2026-09-05**, the same date as the DRC anchor — **76 days** since the last Ugandan
confirmed case.

* **Median 0 new cases and 0 new deaths at every horizon; cumulative frozen at 20 / 2.** These rows
  forecast a *reported reintroduction*, not continuing transmission.
* **Reintroduction pressure rose this week.** **Mutwanga — the DRC health zone feeding the
  Mpondwe/Kasese crossing, 7,326 mean weekly passengers into Uganda — is active with a confirmed case
  on 31 August 2026** (its first since 21 August), and North Kivu, which contains it along with Beni,
  Butembo, Katwa, Kyondo, Lubero and the newly affected Kayna, is the accelerating province. Summing
  `cross_border__poe_passengers__static.csv` over the currently **active** affected border zones —
  Mutwanga/Mpondwe 7,326, Aru/Vurra 3,964, Ariwara/Odramacaku 3,137 and Boga/Ntoroko 1,846 — gives
  **16,273 mean weekly crossings out of actively affected health zones** (20,423 including
  Mahagi/Goli 4,150, now *silent* with a last case of 27 July). Kamango/Busunga (9,158) and
  Binza/Busanza (919) serve health zones that are **not** affected, so last week's 29,581 figure
  over-counted; the correct like-for-like comparison is **Mutwanga newly added**, i.e. pressure up,
  not down. Against that: Uganda has now gone **76 days** with zero confirmed cases while DRC grew
  from ~1,050 to 6,604; all 831 contacts are closed; mobile labs remain at Bwera and Arua; Uganda is
  supporting treatment and laboratory capacity **inside DRC at Aru and Kasenyi**; and FEWS NET
  records that Uganda **closed its border with DRC** and suspended border-district markets.
* **Hazard arithmetic.** WHO's stochastic SEIRD gives Uganda a 94.2 % importation probability over
  12 weeks → λ = ln(1/0.058)/12 = 2.8473/12 = 0.2373/week → 1 − e^(−4 × 0.2373) = **61 %** over four
  weeks. I discount that heavily against Uganda's actual record and set the working hazard of a
  *reported* confirmed case at **11 %/week** (up from 10 % last week, because Mutwanga activated and
  NK is accelerating; not higher, because the border is closed and the zero run is long).
  Consistency check: at 11 %/week, P(0 in 76 days) = 0.89^(76/7) = e^(10.857 × ln 0.89) =
  e^(−1.26522) = **0.282** — a 76-day zero run is unsurprising but not comfortable, which is the
  right calibration. With d = 8, 15, 22, 29 days from 5 September to the four horizons:
  P(0) = 0.89^(d/7) = **0.875, 0.779, 0.693, 0.617** → P(≥1) = **12.5 %, 22.1 %, 30.7 %, 38.3 %**.
* Therefore **lo90 = lo50 = median = 0** at every horizon (P(0) ≥ 0.617 > 0.25 throughout).
  **hi50 (75th percentile of the cumulative count)** uses a cluster-size distribution
  P(1|≥1) ≈ 0.40, P(2|≥1) ≈ 0.25, P(3|≥1) ≈ 0.15, P(4|≥1) ≈ 0.08 at +1 (small clusters dominate:
  border screening, mobile labs at Bwera/Arua, a rehearsed response, Uganda-run facilities at
  Aru/Kasenyi and a 7-1-7 Early Action Review that met all three timeliness targets — unlike the
  unrecognised Kampala hospital chain of May), with slightly heavier tails at later horizons to allow
  an early cluster to grow.
  +1: P(X = 0) = 0.875 ≥ 0.75 → hi50 = 20.
  +2: P(X = 0) = 0.779 ≥ 0.75 → hi50 = 20.
  +3: P(X = 0) = 0.693 < 0.75; P(X ≤ 1) = 0.693 + 0.307 × 0.40 = **0.816** → hi50 = 21.
  +4: P(X = 0) = 0.617 < 0.75; P(X ≤ 1) = 0.617 + 0.383 × 0.40 = **0.770** → hi50 = 21.
  The P75 path is therefore cumulative **20 → 20, 20, 21, 21** → new **0, 0, 1, 0**.
* **hi50 deaths stays 0 / cumulative 2** throughout: P(≥1 death by +4) ≈ 0.383 × ~0.45 ≈ **17.2 %**
  < 25 %.
* **P95 path (marginal 95th percentile of the cumulative at each horizon).**
  +1: need P(X ≤ x) ≥ 0.95 with P(0) = 0.875 → conditional quantile (0.95 − 0.875)/0.125 = 0.600;
  P(≤1|≥1) = 0.40 < 0.60, P(≤2|≥1) = 0.65 ≥ 0.60 → x = 2 → cumulative **22**.
  +2: (0.95 − 0.779)/0.221 = 0.774; conditional cum by +2 (0.35, 0.58, 0.73, 0.82) → x = 4 → **24**.
  +3: (0.95 − 0.693)/0.307 = 0.837; conditional cum by +3 (0.32, 0.53, 0.67, 0.77, 0.84) → x = 5 →
  **25**.
  +4: (0.95 − 0.617)/0.383 = 0.869; conditional cum by +4 (0.30, 0.50, 0.63, 0.72, 0.79, 0.84, 0.88)
  → x = 7 → **27**.
  So hi90 cumulative **22, 24, 25, 27** → new **2, 2, 1, 2**. The non-monotone "new" row is the
  increment of a marginal-quantile cumulative path, not a separate scenario.
  hi90 deaths: P(≥1 death) ≈ P(≥1 case) × 0.45 = 0.056, 0.099, 0.138, 0.172; 0.056 > 0.05 at +1, so
  the strict 95th already admits one death, and I set **hi90 deaths cumulative 3, 3, 4, 5** (new
  **1, 0, 1, 1**), because the 0.45 fatal fraction is itself uncertain and a zero-width upper bound
  would understate genuine upside. Implied CFR on the hi90 four-week increment 3/7 = **42.9 %**,
  inside the historical BDBV 25–51 % band; at +1, 1/2 = 50.0 %; at +2, 1/4 = 25.0 %; at +3,
  2/5 = 40.0 %. Deaths are deliberately *not* set at the conditional 95th percentile of the
  95th-percentile case path, which would compound two tails.

## 8. Self-check

* Ordering `lo90 ≤ lo50 ≤ median ≤ hi50 ≤ hi90` holds on all 32 rows; all values are **non-negative
  integers**.
* **Intervals widen with horizon.** DRC cases cumulative 90 % width: **430 → 1,110 → 2,000 →
  3,105**; 50 % width **120 → 290 → 530 → 840**. DRC cases *new* 90 %: 430 → 680 → 890 → 1,105;
  50 %: 120 → 170 → 240 → 310. DRC deaths cumulative 90 %: **280 → 705 → 1,265 → 1,970**; 50 %:
  85 → 200 → 355 → 560. DRC deaths *new* 90 %: 280 → 425 → 560 → 705; 50 %: 85 → 115 → 155 → 205.
  Uganda cumulative 90 % width: cases 2 → 4 → 5 → 7; deaths 1 → 1 → 2 → 3 (non-decreasing); 50 %
  width on cumulative cases 0 → 0 → 1 → 1 (non-decreasing). *Exception noted:* Uganda **new**-case
  and **new**-death 50 %/90 % widths are non-monotone at the unit level (e.g. new cases hi90
  2, 2, 1, 2) because each percentile is a coherent integer *cumulative* path whose increments need
  not be monotone; the band that matters (cumulative) is monotone.
* **Cumulative ≥ anchor everywhere** (DRC minimum 7,124 ≥ 6,604 cases and 3,390 ≥ 3,175 deaths;
  Uganda 20 / 2), and **cumulative = anchor + Σ new at every percentile**. Worked examples:
  DRC median cases 6604+660 = 7264, +580 = 7844, +565 = 8409, +545 = 8954; DRC hi90 cases
  6604+950 = 7554, +1070 = 8624, +1220 = 9844, +1390 = 11234; DRC lo90 cases 6604+520 = 7124,
  +390 = 7514, +330 = 7844, +285 = 8129; DRC hi50 deaths 3175+350 = 3525, +330 = 3855, +355 = 4210,
  +385 = 4595; DRC lo50 deaths 3175+265 = 3440, +215 = 3655, +200 = 3855, +180 = 4035; Uganda hi90
  cases 20+2 = 22, +2 = 24, +1 = 25, +2 = 27; Uganda hi50 cases 20+0 = 20, +0 = 20, +1 = 21,
  +0 = 21; Uganda hi90 deaths 2+1 = 3, +0 = 3, +1 = 4, +1 = 5.
* **Implied cumulative CFR at +4 by path:** 46.38 / 46.76 / 47.19 / 48.53 / 51.09 % — a band that
  straddles the observed crude **48.08 %** and sits far below the resolved-case **67.22 %**.
  **Increment** CFRs 39.0 / 42.5 / 44.7 / 49.6 / 53.1 %, with P05–P75 all inside the historical BDBV
  **25–51 %** band and only P95 above it, for the post-mortem-enrichment and death-reallocation
  reasons in §4g/§4h — and the P50 increment CFR (44.7 %) is **below** the last fortnight's
  *observed* 48.9 %.
* **Implied Rt across the band** (using the US CDC average interval between cases of 10–16 d,
  mid-point 13 d): P05 ≈ 0.75, P25 ≈ 0.89, P50 1.04 → 0.93, P75 ≈ 1.11, P95 ≈ 1.25 — the top of the
  band sits on the IHR EC's period-average case-based Rt of 1.24, and all lie well below R0 2.51.
* **16 rows per country** (2 metrics × 2 types × 4 horizons), **32 rows** total; header matches the
  2026-09-01 schema exactly:
  `forecast_date,anchor_date,days_from_anchor,country,metric,type,horizon,horizon_date,median,lo50,hi50,lo90,hi90`.
* Every figure above traces to one of the files listed in §1; the daily chain, the provincial splits,
  the death splits and the laboratory windows are each reconciled to the unit in §1a and §4, and no
  figure is carried from memory or from outside this repository.
