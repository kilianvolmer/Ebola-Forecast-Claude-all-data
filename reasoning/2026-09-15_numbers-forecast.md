# Four-week numbers forecast — 2026 Bundibugyo (BDBV) outbreak, DR Congo (+ Uganda, closed)

**forecast_date:** 2026-09-15 (from run context; no clock available)
**Output:** `/home/user/Ebola-Forecast-Claude-all-data/forecasts/numbers/2026-09-15.csv`
**Prior companions:** `reasoning/2026-09-08_numbers-forecast.md`, `2026-09-01_…`, `2026-08-25_…`,
`2026-08-18_…`, `2026-08-11_…`, `2026-08-04_…`, `2026-07-28_…` — used as priors and scored in §2,
not copied.

**The central call this run is modest continuing growth (~+4 %/week), not the plateau the prior run
projected.** Two clean, complete, artifact-free reporting weeks now sit on top of the 28 August
trough: the 7-day confirmed-case total ran 487 (28 Aug) → **563** (5 Sep) → **596** (12 Sep), and the
daily rolling total has spent seven straight days in the 586–600 band. The structural reason is
unambiguous and is now confirmed by an authoritative source rather than inferred: **WHO external
situation report 17 (data as of 6 September, new in the repo this week) measures Ituri at −18.3 %
and North Kivu at +47.4 % between the two most recent 21-day periods**, and INSP's own daily
provincial splits for 6–12 September put **North Kivu at 269 of 596 national confirmations (45.1 %)
against Ituri's 289 (48.5 %)** — on 11 September North Kivu alone supplied **54.9 %** of the national
total. A declining Ituri plus an exponentially growing North Kivu currently sums to a rising national
curve.

**The direction is now openly contested between the two most authoritative in-repo voices.** After a
technical evaluation on **10 September the Congolese response team and government declared the
epidemic "under control"**, placing the peak in the third week of August and citing ten of the
affected health zones with no case for ≥ 21 days; on **11 September WHO said the outbreak remains
out of control and is on track to surpass the 2014–16 West Africa epidemic**. I follow the counts,
which grew; I widen the band to carry the disagreement.

**Basis:** reported **laboratory-confirmed** cases and **confirmed** deaths only. Suspected/probable
excluded. `national_cumulative_suspected_deaths` still stops at **2026-07-11** and
`national_cumulative_suspected_cases` at **2026-08-04** (`DRC_numerical_data_daily_metadata.json`),
so a suspected-series forecast remains undefensible.

---

## 1. Sources actually read this run

| File | What I took from it |
|---|---|
| `data/processed/DRC_numerical_data_daily.csv` | DRC daily cumulative confirmed cases/deaths/recoveries, 2026-05-14 → **2026-09-12**. Seven new rows since last run: 09-06 6686/3226/1563, 09-07 6757/3267/1590, 09-08 6843/3310/1611, 09-09 6942/3349/1647, 09-10 7022/3398/1671, 09-11 7113/3437/(blank), 09-12 **7200/3475**/(blank). No column-shifted rows, no negative daily steps |
| `data/processed/DRC_numerical_data_daily_metadata.json` | Provenance (INSP sitreps via the INRB-UMIE/BDBV2026-Data GitHub CSVs). GitHub CSVs `latest_date` **2026-09-10**, `latest_value` **7022 / 3398 / 1671**. `insp_fallback` for **2026-09-12** = SitRep **N°121** (`https://insp.cd/sitrep-n121-mvebdb-12-09-2026/`, PDF `SitRep_MVEBDB_121_12_09_2026.pdf`, `downloaded_report: false`) giving **7200 / 3475**; `insp_gap_fallbacks` adds 2026-09-11 = N°120 → **7113 / 3437**. **Parse-quality flag:** the 09-12 fallback also emitted `national_cumulative_recovered_cases: "7"`, which is impossible against 1,671 on 10 Sep; the combined CSV correctly drops it (blank). Cases and deaths for 09-11/09-12 are independently corroborated (§1a) and are retained |
| `data/spread-summaries/spread_summary.json` | Day-by-day INSP/WHO/Africa CDC narrative to **12 September**. DRC record `status: "active"`, `last_confirmed_case_date 2026-09-12`. Quotes INSP sitreps **N°115–N°121** by reporting day with national and per-province new cases, community/intra-CTE death splits and cumulatives. **67 affected health zones (37.1 %) and 246 of 3,104 health areas across seven provinces** at 12 Sep (61 and six provinces a week earlier). **Ituri 5,615 / 2,559; North Kivu 1,269 / 786** at 12 Sep. **New seventh province Sud Ubangi via Bulu health zone on 10 September** (`spread_pathway`: a 23-year-old man who left South Kivu on 10 July 2026). **WHO external situation report 17 (data as of 6 Sep)** is new: DRC **6,686 / 3,226, CFR 48.3 %**, "586 confirmed cases and 276 confirmed deaths more than in report 16"; **Ituri 80.2 % of cumulative cases (from 82.2 %), −18.3 % over 21-day periods 1,356 (27 Jul–16 Aug) → 1,108 (17 Aug–6 Sep)**; **North Kivu highest incidence since the start, +47.4 %, 293 → 432**; Butembo and Katwa "strong resurgence"; Bunia, Nizi, Mangala, Bambu, Komanda, Lita and Mandima "renewed or increasing transmission" inside a declining Ituri; **nine health zones nationally with no case in the most recent 21 days**. Border zones: **Mutwanga (the Mpondwe corridor) active with `last_confirmed_case_date 2026-09-12`**, Aru active (28 Aug), Boga active (24 Aug), Ariwara active (17 Aug), **Mahagi `silent`** (27 Jul). Uganda record `status: "ended"`, `last_confirmed_case_date 2026-06-21`; WHO report 17 lists Uganda ended with 20 confirmed cases + 1 probable and 2 confirmed + 1 probable deaths |
| `data/npi-summaries/npi_summary.json` | Provincial **samples analysed and positives, daily, 7–10 September**; national **alert cascade daily to 12 September**; **points of entry: "all strategic points remaining functional (100 %)" on 11 and 12 September** (31.8 % a week earlier), 269,580 and 260,928 travellers, PoE reporting completeness 88.9 % then 90.6 %; **ring opening North Kivu 31 of 49 (63.3 %) on 11 Sep and 31 of 48 (64.6 %) on 12 Sep**, Ituri **36.6 % then 42.4 %**, Haut-Uélé 100 % then 83 %; safe-burial pillar Ituri **92 death alerts, 74 burials (80.4 %), 63 bodies swabbed on 12 Sep**; NK burial pillar 47 of 48 burials and 44 bodies swabbed on 11 Sep |
| `data/pharma-summaries/pharma_summary.json` | Daily beds/occupancy/admissions to **12 Sep**. National **1,366 active beds, 819 occupied by confirmed cases (62.0 %) on 6 Sep, capacity expected to reach 1,898 by mid-September and 3,000 by end-October**. **Ituri beds 978 → 983 → 989 → 1,005 → 1,007 → 1,015 with occupancy 48.4 → 47.9 → 46.2 → 43.3 → 43.9 → 46.9 %** (52.1 % on 5 Sep) — capacity rising, occupancy falling. **North Kivu 220 beds with 254 → 287 → 291 → 311 → 317 → 342 patients, i.e. 115.5 → 130.5 → 132.2 → 141.4 → 139.0 → 150.0 % occupancy, 49 % of patients cared for outside Ebola treatment centres and no bed available at Butembo or Katwa on 12 September**. Ervebo: Tshopo **2,153 of 11,703 targeted (18.4 %) vaccinated by 11 Sep**, 3,000 of 11,000 doses received, Bas-Uélé stock rupture at Buta; **Ituri vaccinator training completed 12 September with PPL vaccination not yet started**. PARTNERS (MBP134/remdesivir) and EBO-PEP (obeldesivir) trials continuing |
| `data/context-summaries/context_summary.json` | Contact follow-up **88.0 % national on 12 Sep** (the same report's surveillance section gives 91.3 %, 24,476/26,816 — flagged internally inconsistent), with **Ituri 88.7 % (13,230/14,920) and North Kivu 87.6 % (10,780/12,310)**; the NK contact list grew **10,163 → 12,310 (+21 %)** in a week. North Kivu over-saturation 139.0 % then 150.0 %, no beds, three ambulance constraints. Ituri patient transfers only 42.4 % then 51.5 % completed. Of five bodies intercepted at Ituri points of control on 12 Sep, **three passed with no swab document (40 % compliance)**. Sud Ubangi transmitted no alert data; Bas-Uélé no logistics data, case-management completeness 38 % |
| `data/web_research/effectiveness_summary.json` | **10 September: the response team and government declare the epidemic "under control"**, peak placed at the start of the third week of August, ten of the affected zones ≥ 21 days case-free (Radio Okapi 11 Sep, RFI 12–13 Sep); Prime Minister Suminwa calling for reinforced vigilance at the 98th cabinet council (13 Sep). **Response-worker strikes: Damas health zone (Djugu, Ituri) suspended response activities from Monday 13 September over three months of unpaid hazard bonuses, interrupting patient care, contact tracing and safe burials; control-point agents on the Iga-Barriere–Nizi axis stopped work (11 Sep)**. **Three confirmed cases at the Plaine de Savo displacement site (Djugu), evacuated to Fataki (13 Sep)**. **14 bodies could not be sampled in Ituri on 10 September for want of supplies and teams.** WHO estimates **5,000 additional health workers needed** (13 Sep). Sud Ubangi case itinerary: South Kivu → Rwanda → Uganda → Ituri → Tshopo → Mongala → Sud Ubangi; **38 contacts quarantined, local transmission not confirmed** |
| `data/web_research/other_findings_summary.json` | **11 September: WHO says the outbreak remains out of control and is on track to surpass the 2014–16 West Africa epidemic** — set directly against the government's "under control". Independent corroboration of the series: government **7,022 / 3,398 as of 10 September**, WHO **6,757 / 3,267 as of 7 September**, and a **European agency figure of 7,200** — all three match the CSV exactly. UN OCHA FTS (queried 15 Sep): DRC 2026 plan revised requirements **US$2.13 bn**, funded **US$1.05 bn (49.4 %)**. Teachers' unions suspended their strike, classes resuming. US bars boarding for anyone in DRC in the previous 21 days |
| `data/web_research/acceptance_summary.json` | **Four confirmed cases in two Bunia schools on 11 September** (three pupils at Complexe Scolaire Ebenezer, one of whom died), with classes continuing in the affected schools. **Plaine de Savo holds more than 70,000 displaced people with insufficient handwashing devices.** Community deaths "again" complicating the response in Bule (Djugu), teams struggling to secure bodies and sample them (14 Sep). A confirmed patient who escaped a Tshopo treatment centre was still at home per the 10 September bulletin. **Uganda's education ministry now requires 21 days of supervised quarantine for pupils arriving from DR Congo** (13 Sep) |
| `data/web_research/flexible_summary.json` | An in-repo analysis notes that **as of 16 August cumulative DRC cases still followed exponential growth with a 23.34-day doubling time, whose extrapolation implied 10,042 cases by 8 September** against an actual 6,843 — a 47 % overshoot, i.e. growth has decelerated hard since mid-August. Pathoplexus BDBV dataset **905 entries (LAPIS queried 15 Sep)**. EU Health Task Force down to a single expert since 18 August. Uganda–South Sudan cross-border health security agreement signed 7 September. WHO stochastic SEIRD (carried from earlier): ≈ 8,210 cases by September central, low ~870, high > 66,000; IHR EC case-based Rt **1.24**, true size 3–4×; US CDC **R0 2.51**, average interval between cases **10–16 days**; historical BDBV CFR band **25–51 %**; WHO 100-day statement ~90 confirmed cases/day over the first three months |
| `data/raw/bdbv2026_mobility_data/README_bdbv2026_mobility_data.md` + `manifest.json` | Manifest `checked_at` **2026-07-27T00:18:32Z** — **unchanged for a seventh week**. IDP matrices end 2025-12-22; March Flowminder inflow/outflow files byte-identical (directionally unusable); short-trip origin rows repeat one cohort profile. Only the static Uganda PoE vector is used numerically (§7) |
| `data/raw/bdbv2026_mobility_data/data/cross-border-movements/processed/cross_border__poe_passengers__static.csv` | Mean weekly passengers into Uganda by DRC border health zone: Kamango/Busunga 9,158; **Mutwanga/Mpondwe 7,326**; Mahagi/Goli 4,150; Aru/Vurra 3,964; Ariwara/Odramacaku 3,137; Boga/Ntoroko 1,846; Binza/Busanza 919 |
| `data/processed/uganda/numerical_data_uganda_cases.csv` | Uganda daily new/cumulative confirmed, 2026-05-15 → **2026-07-28**; 0 new on all 37 days from 22 June to 28 July |
| `data/processed/uganda/numerical_data_uganda_metadata.json` | `dashboard_as_of_date 2026-07-28`, **"Updated 49 days ago"** (42 last week — consistent to the day with a 2026-09-15 run date), `latest_cumulative_confirmed_cases 20`, `latest_total_persons_tested 3525`. The dashboard has not refreshed since 28 July |

### 1a. Reconciling disagreeing in-repo sources

**(i) The anchor is triple-attested.**
`spread_summary.json` quotes INSP SitRep **N°121 for the reporting day of 12 September 2026: 87 new
confirmed cases nationally, including 28 community deaths confirmed by post-mortem swab together
with 10 confirmed intra-CTE deaths, national cumulative 7,200 confirmed cases and 3,475 confirmed
deaths**. `DRC_numerical_data_daily_metadata.json` carries the same 7200/3475 from the same sitrep
URL. `other_findings_summary.json` records a European agency independently publishing **7,200** for
the same week, alongside the government's 7,022/3,398 for 10 September and WHO's 6,757/3,267 for
7 September — both of which match the CSV rows for those dates exactly. Crude CFR 3475/7200 =
**48.26 %**.

**(ii) The whole week closes to the unit, with no dump and no interpolation.**
Cases 6604 +82 = 6686 +71 = 6757 +86 = 6843 +99 = 6942 +80 = 7022 +91 = 7113 +87 = **7,200**.
Sum of daily increments **596** = 7200 − 6604 ✓.
Deaths 3175 +51 = 3226 +41 = 3267 +43 = 3310 +39 = 3349 +49 = 3398 +39 = 3437 +38 = **3,475**.
Sum **300** ✓.
**Provincial splits for the same seven days (from the sitrep quotations):**
Ituri 39+41+55+47+30+33+44 = **289**, matching cumulative 5,326 → **5,615** ✓;
North Kivu 39+27+27+46+43+50+37 = **269**, matching 1,000 → **1,269** ✓;
residual (Haut-Uélé + Tshopo + Bas-Uélé + South Kivu + Sud Ubangi) 4+3+4+6+7+8+6 = **38**.
289 + 269 + 38 = **596** ✓.
Deaths: Ituri 28+24+31+20+23+9+26 = **161** (2,398 → 2,559 ✓); North Kivu 22+16+12+16+21+28+12 =
**127** (659 → 786 ✓); residual **12**. 161 + 127 + 12 = **300** ✓.
Community/intra-CTE national death splits 7–12 Sep: community 31+19+29+31+32+28 = **170**,
intra-CTE 10+24+10+18+7+10 = **79**; 170 + 79 = 249 = the 7–12 Sep death total (300 − 51 on 6 Sep) ✓.
**No harmonisation dump anywhere in the week.**

**(iii) WHO report 17 reconciles exactly with INSP on the matching date.** WHO's 6 September figures
(**6,686 / 3,226, CFR 48.3 %**) are identical to the CSV row for 2026-09-06, and its stated weekly
deltas ("586 cases and 276 deaths more than report 16") reproduce 6686 − 6100 = 586 and
3226 − 2950 = 276 against report 16's 30 August. Two independent parsing chains agree to the unit, so
no reconciliation rule was needed.

**(iv) One parse-quality flag, contained.** The 2026-09-12 INSP fallback emitted a recovered-cases
value of "7" (impossible against 1,671 on 10 September). The combined CSV drops it, so no recovery
figure is used for 11–12 September and the resolved-case CFR in §4g is computed at **10 September**,
the last attested recovery date. The cases/deaths from the same parse are retained because they are
corroborated three ways in (i) and close to the unit in (ii).

**(v) Contested qualitative sources, and how they are treated.**
*Direction:* the government declared the epidemic **"under control" and past its peak on 10 September**
while **WHO called it out of control on 11 September**. Neither is a count; I follow the counts (which
rose 5.9 % week-on-week) and carry the disagreement in the interval width — the "under control" reading
is the explicit P05/P25 scenario and the WHO reading the P75/P95 scenario.
*Contact tracing:* the 12 September INSP report is **internally inconsistent** — cover page 88.0 %,
surveillance section 91.3 % (24,476/26,816). Both are follow-up-of-listed-contacts measures with
different denominators; neither is the transmission-control measure, so neither moves the median.
*Ituri health-zone heterogeneity:* WHO report 17's province-level **−18.3 %** coexists with "renewed
or increasing transmission" in seven named Ituri zones. I use the province aggregate for the
structural projection and the heterogeneity as an upside-tail justification.

## 2. Scoring the prior (2026-09-08 run, +1 horizon = 2026-09-13)

The prior's +1 target (Sunday 13 Sep, an 8-day increment from the 5 September anchor) is one day
beyond the newest data.

Observed 6–12 September = **596 cases** and **300 deaths**. The 13 September carry uses the observed
Sunday share: Sunday confirmations were 70 (23 Aug), 59 (30 Aug) and 82 (6 Sep), mean 70.3, and the
level has risen ~6 %, so I carry **≈ 78 cases**; Sunday deaths were 38 (30 Aug) and 51 (6 Sep), and at
the week's 0.503 ratio ≈ **39 deaths**.

| Quantity (13 Sep, 8 d) | Prior median | lo50–hi50 | lo90–hi90 | Observed 6–12 Sep + est. 13 Sep | Verdict |
|---|---|---|---|---|---|
| DRC cases new | 660 | 605–725 | 520–950 | 596 + ≈ 78 = **≈ 674** | **inside 50 %**, ~60th pct |
| DRC cases cumulative | 7,264 | 7,209–7,329 | 7,124–7,554 | **≈ 7,278** | **inside 50 %** |
| DRC deaths new | 300 | 265–350 | 215–495 | 300 + ≈ 39 = **≈ 339** | **inside 50 %**, ~70th pct |
| DRC deaths cumulative | 3,475 | 3,440–3,525 | 3,390–3,670 | **≈ 3,514** | **inside 50 %** |
| Uganda cases / deaths | 20 / 2 | 20 / 2 | 20–22 / 2–3 | 20 / 2 | median exact |

The best-calibrated round of the seven. Seven-round record of the central weekly growth assumption:

| Run | Central weekly g assumed | Delivered | Error direction |
|---|---|---|---|
| 2026-07-28 | strongly rising | slower | 1.39× **high** |
| 2026-08-04 | falling | rising | **low** |
| 2026-08-11 | 0.97 | 1.19 | **low** |
| 2026-08-18 | 1.07 | 0.87 | **high** |
| 2026-08-25 | 1.00 | 0.92 | slightly **high** |
| 2026-09-01 | 0.95 | 1.11 | **low** |
| 2026-09-08 | 0.99 | 1.059 | slightly **low** |

Four low, three high. The persistent failure mode is over-reacting to the last one or two windows;
the correction adopted last run — an **ensemble of independent growth estimators** rather than a
single window — worked, and is retained and extended to **nine** estimators (§4d). This run therefore
does **not** extrapolate North Kivu's +41 %/week, and does **not** adopt the government's peak claim.

## 3. Frame

* **Weekly reporting week-ending = Sunday. Re-verified from first principles.** 2024-01-01 was a
  Monday; 2024 is a leap year (366 d, 366 mod 7 = 2) → 2025-01-01 Wednesday; 2025 = 365 d (mod 7 = 1)
  → **2026-01-01 Thursday**. Day-of-year of 2026-09-20 = 31+28+31+30+31+30+31+31+20 = 263;
  (263−1) mod 7 = 262 mod 7 = 3; Thursday + 3 = **Sunday** ✓. Same remainder 3 for 09-27 (270),
  10-04 (277) and 10-11 (284 → 283 mod 7 = 3) ✓. forecast_date 2026-09-15 is doy 258,
  (258−1) mod 7 = 257 mod 7 = 5 → **Tuesday** ✓ (matches the stated Tuesday cadence); the anchor
  2026-09-12 is doy 255, remainder 2 → **Saturday**. Corroboration: WHO weekly external situation
  reports 15, 16 and 17 carry data "as of" 23 August (doy 235, remainder 3), 30 August (242) and
  6 September (249) — all Sundays ✓.
* **Horizons** (the next four Sunday week-endings on/after 2026-09-15): **+1 = 2026-09-20,
  +2 = 2026-09-27, +3 = 2026-10-04, +4 = 2026-10-11.** The DRC anchor 2026-09-12 is a **Saturday**
  (the newest INSP sitrep, N°121, carries data as of that date), so the **+1 increment spans 8 days**
  (13–20 Sep) and +2…+4 are clean 7-day steps. `+0` = anchor_date, so cumulative = anchor + running
  sum of weekly-new by construction, **at every percentile**.
* **Affected countries with active/ongoing transmission: DRC only.** The country-level records in
  `spread_summary.json` are DRC (`active`, last confirmed case 2026-09-12), Uganda (`ended`, last
  confirmed case 2026-06-21), France (single medevac case, 24 June) and Germany (medevac, no dates).
  Uganda's MoH declared its outbreak over on 28 July 2026 and **WHO external situation report 17
  (data as of 6 September) again lists Uganda's status as ended with no new confirmed case or death
  in the last seven days**. Uganda is *closed*, not contained-but-not-closed. I still emit its 16 rows
  for continuity with the seven prior runs and because cross-border exposure rose again this week
  (§7) — but explicitly as a **closed-episode / reintroduction** forecast: median frozen at the
  historical cumulative, non-zero upper tail only. Excluded entirely: France and Germany (single
  exported/medevac cases in recovered or isolated responders, no in-country chain). Haut-Uélé,
  Tshopo, Bas-Uélé, South Kivu and the newly affected Sud Ubangi are real DRC transmission settings
  but have no independent series in the repo and sit inside the national total.
* **Anchors**
  * **DRC — `anchor_date 2026-09-12`: 7,200 confirmed cases, 3,475 confirmed deaths** (INSP SitRep
    N°121; crude CFR **48.26 %**; **67 of 167 health zones (37.1 %) in seven provinces**; 246 of
    3,104 health areas; recoveries 1,671 at the last attested date of 10 September).
    `days_from_anchor` **8 / 15 / 22 / 29**.
  * **Uganda — `anchor_date 2026-07-28`: 20 confirmed cases, 2 confirmed deaths** (MoH dashboard
    as-of 2026-07-28; metadata "Updated **49 days ago**", consistent to the day with a 15 September
    run). Corroborated by WHO report 17. `days_from_anchor` **54 / 61 / 68 / 75**.

## 4. DRC — the arithmetic

### 4a. Weekly-new confirmed, two ways

**Saturday-to-Saturday 7-day differences** (all observed, no estimate; the anchor is a Saturday):

| 7 days ending (Sat) | Cases | cases/day | Deaths | deaths/day | death:case |
|---|---|---|---|---|---|
| 2026-08-08 | 4294−3748 = **546** | 78.0 | — | — | — |
| 2026-08-15 | 4945−4294 = **651** | 93.0 | 2325−1960 = **365** | 52.1 | 0.561 |
| 2026-08-22 | 5514−4945 = **569** | 81.3 | 2642−2325 = **317** | 45.3 | 0.557 |
| 2026-08-29 | 6041−5514 = **527** | 75.3 | 2911−2642 = **269** | 38.4 | 0.510 |
| 2026-09-05 | 6604−6041 = **563** | 80.4 | 3175−2911 = **264** | 37.7 | 0.469 |
| **2026-09-12** | 7200−6604 = **596** | **85.1** | 3475−3175 = **300** | **42.9** | **0.503** |

**Sunday-to-Sunday cumulative differences** (the reporting week, now fully observed to 6 Sep):

| Week ending (Sun) | Cases | Deaths | death:case |
|---|---|---|---|
| 2026-08-09 | 4381−3802 = **579** | 2011−1707 = **304** | 0.525 |
| 2026-08-16 | 5021−4381 = **640** | 2378−2011 = **367** | 0.573 |
| 2026-08-23 | 5584−5021 = **563** | 2680−2378 = **302** | 0.536 |
| 2026-08-30 | 6100−5584 = **516** | 2950−2680 = **270** | 0.523 |
| 2026-09-06 | 6686−6100 = **586** | 3226−2950 = **276** | 0.471 |

(The 6 September Sunday week is exactly WHO report 17's stated delta of 586 cases and 276 deaths ✓.)

**The 7-day rolling case total, day by day** (`cum(t) − cum(t−7)`):

640 (16 Aug), 656, 642, 625, 648, 615, 569, 563, 551, 505, 504, 488, **487 (28 Aug)**, 527, 516,
530, 537, 548, 573, 577, 563, **586 (6 Sep)**, 571, 593, **600 (9 Sep)**, 586, 591, **596 (12 Sep)**.

Peak 656 (17 Aug), trough **487 (28 Aug, −26 %)**, and then **fifteen consecutive days above the
trough**, the last seven of them in a tight 586–600 band (**+22 % off the trough**). The V is
confirmed and the recovery has held for two full weeks, which is what distinguishes this run from the
prior one: last week the rebound was six days old and could still have been noise.

### 4b. Where the growth comes from — the structural decomposition

| Province | 7 d to 29 Aug | 7 d to 5 Sep | **7 d to 12 Sep** | rate change | share of last 7 d |
|---|---|---|---|---|---|
| **Ituri** | ≈ 361 (51.6/d) | ≈ 349 (49.9/d) | **289 (41.3/d)** | −3 % then **−17 %** | **48.5 %** |
| **North Kivu** | ≈ 108 (15.4/d) | ≈ 203 (29.0/d) | **269 (38.4/d)** | +88 % then **+33 %** | **45.1 %** |
| Haut-Uélé + Tshopo + Bas-Uélé + South Kivu + Sud Ubangi | ≈ 58 | ≈ 34 | **38** | +12 % | 6.4 % |

(Ituri and North Kivu weekly values for the two earlier weeks are the Sunday weeks reconstructed in
last run's §4b from the same INSP quotations: Ituri 361 and 349, North Kivu 108 and 203.)

**The independent WHO measurement agrees and is the more authoritative version of the same fact.**
WHO external situation report 17 (data as of 6 September), comparing 21-day periods 27 Jul–16 Aug
against 17 Aug–6 Sep:
* **Ituri 1,356 → 1,108 = −18.3 %** over three weeks → weekly factor (1108/1356)^(1/3) =
  e^(ln 0.81711 / 3) = e^(−0.20199/3) = e^(−0.067330) = **0.935/week**.
* **North Kivu 293 → 432 = +47.4 %** over three weeks → (432/293)^(1/3) = e^(0.38808/3) =
  e^(0.129360) = **1.138/week**; NK has "reached its highest incidence since the start of the
  outbreak" and passed 1,000 cumulative cases.
* Ituri's share of cumulative cases fell **82.2 % → 80.2 %** (and is **5,615/7,200 = 78.0 %** at the
  12 September anchor).

So Ituri is genuinely and measurably declining and North Kivu is genuinely and measurably growing;
the national curve is the sum, and because North Kivu has reached **45 % of national new cases**,
the sum is currently rising.

### 4c. Is the pattern real, or a testing/reporting artifact? (the discriminating test)

**Laboratory denominators, directly read, comparable multi-day windows:**

*Ituri:*

| Window | Samples | Positives | Samples/day | Positivity |
|---|---|---|---|---|
| 26 – 30 Aug | 1,455 | 266 | 291.0 | 18.3 % |
| 31 Aug – 5 Sep | 1,789 | 310 | 298.2 | 17.3 % |
| **7 – 10 Sep** | 279+338+312+294 = **1,223** | 41+55+47+30 = **173** | **305.8** | **14.1 %** |

*North Kivu:*

| Window | Samples | Positives | Samples/day | Positivity |
|---|---|---|---|---|
| 26 – 30 Aug | 911 | 83 | 182.2 | 9.1 % |
| 31 Aug – 5 Sep | 905 | 164 | 150.8 | 18.1 % |
| **7 – 10 Sep** | 174+137+139+136 = **586** | 27+27+46+43 = **143** | **146.5** | **24.4 %** |

**Both provincial stories survive the denominator test, and they point opposite ways.**

* **Ituri: a real, accelerating easing.** Positivity **18.3 % → 17.3 % → 14.1 %** on a sample volume
  that keeps *rising* (291 → 298 → **306**/day). A widening denominator dilutes positivity, so a fall
  in positivity on a widening denominator cannot be manufactured by ascertainment contraction. This
  is the same direction as WHO's −18.3 % and as Ituri's falling bed occupancy (52.1 % on 5 Sep →
  43.3–46.9 % on 10–12 Sep) on a *rising* bed count (978 → 1,015).
* **North Kivu: a real escalation, on a flat denominator.** Positivity **9.1 % → 18.1 % → 24.4 %** — a
  near-tripling in a fortnight — while samples/day sat at 182 → 151 → **147**. On 9 September NK
  returned 46 positives from 139 samples (**33.1 %**) and on 10 September 43 from 136 (**31.6 %**).
  Rising positivity on a flat-to-shrinking denominator is the signature of an epidemic outrunning its
  testing: **the reported North Kivu count is a floor, not a ceiling.** Corroborated by capacity:
  NK's 220 beds held **342 patients (150.0 %) on 12 September with no bed available at Butembo or
  Katwa and 49 % of patients cared for outside treatment centres**, and its contact list grew
  10,163 → **12,310 (+21 %)** in a week.

**Second leg — the surveillance funnel is flat while confirmations rose slightly.** Alerts, directly
read, six-day windows: 31 Aug–5 Sep 2445+1705+2610+1792+2144+1628 = **12,324** → 7–12 Sep
1508+2140+1941+2254+1923+1978 = **11,744** (**−4.7 %**). Validated suspected cases: 454+348+433+345+
399+286 = **2,265** → 329+408+386+429+372+445 = **2,369** (**+4.6 %**). Confirmations over the same
windows 504 → **514** (**+2.0 %**), so the **yield per validated suspected case was essentially
unchanged, 22.3 % → 21.7 %**. The week's growth is not a funnel-widening artifact — but neither is it
a testing-driven inflation.

**Third leg — the detection-ceiling diagnostic is neutral-to-reassuring.** The signature of saturated
detection is flat cases with a *rising* death:case ratio. Here cases rose 5.9 % and the ratio rose
only from 0.469 to 0.503, still well below the 0.557–0.561 of mid-August. Within that, the
**community share of confirmed deaths fell from 76.0 % (31 Aug–5 Sep) to 68.3 % (7–12 Sep)** while
the intra-CTE share rose to 31.7 % — i.e. more deaths are now occurring among cases already known and
admitted, which is an ascertainment *improvement*, not a collapse.

**Fourth leg — response indicators improved sharply this week, which argues against the upper tail.**
Points of entry went from **31.8 % of strategic points functional (5 Sep) to 100 % on 11 and
12 September**, with PoE reporting completeness 88.9 % → 90.6 %. **North Kivu ring opening more than
doubled, 10 of 30 (33.3 %) → 31 of 49 (63.3 %) and 31 of 48 (64.6 %)**; Ituri 30.0 % → 36.6 % →
42.4 %; Haut-Uélé 100 % then 83 %. Ituri's safe-burial swab failures fell (30 bodies unswabbed on
5 Sep → 63 of 74 burials swabbed on 12 Sep). National bed capacity is **1,366 with a stated path to
1,898 by mid-September and 3,000 by end-October**.

**Counter-evidence that keeps the upper tail fat.**
1. **WHO's 11 September verdict that the outbreak remains out of control and is on track to surpass
   the 2014–16 West Africa epidemic**, against the government's same-week "under control".
2. **A seventh province, Sud Ubangi, opened on 10 September** via a traveller who crossed two
   international borders and five provinces; 38 contacts quarantined, and the province transmitted
   **no alert data at all** on 11–12 September.
3. **Three confirmed cases at the Plaine de Savo displacement site (>70,000 displaced people) on
   13 September**, with insufficient handwashing devices — a classic amplifier that would surface at
   +2/+3 given the 10–16-day interval between cases.
4. **Four confirmed cases in two Bunia schools on 11 September**, one fatal, with classes continuing
   in the affected schools.
5. **Response-worker strikes**: the Damas health zone suspended patient care, contact tracing and
   safe burials from 13 September over three months of unpaid hazard bonuses, and control-point
   agents on the Iga-Barriere–Nizi axis walked out. WHO says **5,000 additional health workers** are
   needed; the appeal is **49.4 % funded**.
6. **Affected health zones jumped 61 → 67 in one week** (+6, against +1 the week before), across
   seven provinces; Butembo and Katwa in "strong resurgence"; Bunia, Nizi, Mangala, Bambu, Komanda,
   Lita and Mandima in "renewed or increasing transmission" inside a declining Ituri.
7. **North Kivu's reported count is testing-capped** at ~147 samples/day; the true figure is higher,
   and any lab expansion there converts directly into reported cases.
8. **Every documented revision in this series has been upward**, with a 272-case retrospective dump
   on 22 July (10.7 % of the then-cumulative), and intra-CTE deaths "pending allocation by health
   zone" are still being reported (21 such on 8 September).
9. **Africa CDC puts true cases at ~3× reported**; the IHR EC at 3–4×; WHO's stochastic SEIRD central
   is ≈ 8,210 by September with a high scenario > 66,000.

**Counter-evidence that stops me projecting North Kivu's +33 %/week forward.**
1. Ituri is still **78 % of the cumulative burden and 48.5 % of the weekly flow, and is declining on
   a widening laboratory denominator** with WHO's own −18.3 % behind it.
2. NK's weekly ratios are already decelerating: **+88 % then +33 %**, and WHO's smoothed 21-day
   estimate is only **+13.8 %/week**.
3. NK's reported count is hard-capped by ~147 samples/day: even at a 45 % positivity ceiling that is
   ~66/day ≈ 460/week, which my median only approaches at +4.
4. Response indicators improved materially this week (PoE 100 %, NK rings 64 %, contact follow-up
   88 %, Ituri capacity 1,015 beds at 47 % occupancy).
5. **Ten of the affected health zones have gone ≥ 21 days with no case** (government, 10 Sep) and WHO
   independently counts **nine health zones with no case in the most recent 21 days**.
6. The in-repo exponential extrapolation from 16 August (23.34-day doubling) implied **10,042 cases
   by 8 September** against an actual **6,843** — a 47 % overshoot. Pure exponential growth has
   already broken down decisively.

### 4d. Central growth — an ensemble of nine, not a single window

All computed here from in-repo data.

| # | Framing | g/week |
|---|---|---|
| 1 | Log-linear fit to the 7-day rolling total, **21 days** (23 Aug–12 Sep), slope +0.0084382/day | **1.061** |
| 2 | Log-linear fit to the 7-day rolling total, **14 days** (30 Aug–12 Sep), slope +0.0102720/day | **1.075** |
| 3 | Log-linear fit to the 7-day rolling total, **7 days** (6–12 Sep), slope +0.0038486/day | **1.027** |
| 4 | Log-linear fit to six **Saturday** weeks 546, 651, 569, 527, 563, 596, slope −0.0021195 | **0.998** |
| 5 | Log-linear fit to five **Sunday** weeks 579, 640, 563, 516, 586, slope −0.0191248 | **0.981** |
| 6 | Non-overlapping **14-day blocks**: 1,020 (16–29 Aug) → 1,100 (30 Aug–12 Sep), ratio 1.0784 over 2 wk | **1.039** |
| 7 | Last **Saturday-week ratio** 563 → 596 | **1.059** |
| 8 | **Structural, WHO 21-day province rates**: 0.485×0.935 + 0.451×1.138 + 0.064×1.05 | **1.034** |
| 9 | **Structural, INSP weekly province rates** (§4f path, four-week geometric mean) | **1.043** |

Worked arithmetic for #2: n = 14, x = 0…13, Σ(x−x̄)² = 227.5; ln y = 6.24611, 6.27288, 6.28600,
6.30626, 6.35088, 6.35784, 6.33327, 6.37335, 6.34739, 6.38522, 6.39693, 6.37335, 6.38184, 6.39026;
Σ = 88.80158, ȳ = 6.342970; Σ(x−x̄)(y−ȳ) = **2.33689**; slope = 2.33689/227.5 = 0.0102720/day;
×7 = 0.071904 → g = e^0.071904 = **1.0745**.
Worked arithmetic for #4: ln y = 6.30262, 6.47851, 6.34387, 6.26720, 6.33327, 6.39026; Σ = 38.11573,
ȳ = 6.352622; Σ(x−x̄)² = 17.5; Σ(x−x̄)(y−ȳ) = 0.125008 − 0.188831 + 0.004375 − 0.042711 − 0.029028 +
0.094095 = **−0.037092**; slope = −0.0021195 → g = e^(−0.0021195) = **0.9979**. (This estimator is
dragged down by the 651 mid-August peak; it is retained deliberately as a hedge against over-reacting
to the last two windows.)
Worked arithmetic for #8: shares from §4b (48.5 % Ituri, 45.1 % NK, 6.4 % other) × WHO's 21-day
weekly factors: 0.485 × 0.935 = 0.45348; 0.451 × 1.138 = 0.51324; 0.064 × 1.05 = 0.06720;
sum = **1.0339**.

Sorted: 0.981, 0.998, 1.027, 1.034, **1.039**, 1.043, 1.059, 1.061, 1.075.
**Median of the nine = 1.0385; mean = 1.0352.** The data support **modest continuing growth of about
+4 %/week**, not a plateau, not a decline and not a re-acceleration.

### 4e. Right-truncation on the anchor day — quantified, and nil

Daily confirmations 6–12 Sep: 82, 71, 86, 99, 80, 91, **87**. Day-of-week values over the last three
weeks: Sat (96, 82, **87**), Sun (70, 59, 82), Mon (72, 86, 71), Tue (57, 64, 86), Wed (81, 92, 99),
Thu (69, 94, 80), Fri (82, 86, 91). The anchor day 12 September is a **Saturday** and its 87 is **2 %
below** the mean of the two preceding Saturdays (89) — immaterial.
Three denominators on 12 September: **alerts 1,978 against a 7–12 Sep mean of 1,957 (+1 %)**;
**validated suspected cases 445, the highest of the week against a mean of 395 (+13 %)**; verification
rate 91.1 %, the week's best; Ituri burial pillar 92 death alerts with 63 of 74 bodies swabbed. There
is **no depressed denominator on the anchor day**, so I apply a **0 %** truncation carry and take
**r₀ = 596/week = 85.1/day** exactly as observed. (Over-correcting for truncation is what the
2026-08-25 run got wrong; under-correcting is cheap here because the anchor day is clean.)

### 4f. Central path for cases

Level entering the window: **r₀ = 596/week = 85.1/day** — above the 14-day mean (78.6/day), equal to
the last 7-day mean (85.1/day) and just below the last three days (86.0/day).

Central weekly growth **1.065, 1.050, 1.030, 1.010** — near-term firmness on North Kivu's momentum,
then a steady deceleration as NK's testing cap binds, its response indicators improve and Ituri's
measured decline continues to erode the base. Geometric mean over the four weeks =
(1.065 × 1.050 × 1.030 × 1.010)^(1/4) = 1.16332^0.25 = e^(0.151249/4) = **1.0385/week**, i.e. exactly
the ensemble median of §4d.

The structural path underneath it (estimator #9), which is what fixes the shape:

| Week | Ituri (g) | North Kivu (g) | Other | Total | implied national g |
|---|---|---|---|---|---|
| observed, 7 d to 12 Sep | 289 | 269 | 38 | **596** | — |
| +1 | 263 (0.91) | 336 (1.25) | 40 | 639 | 1.072 |
| +2 | 245 (0.93) | 390 (1.16) | 42 | 677 | 1.059 |
| +3 | 230 (0.94) | 425 (1.09) | 44 | 699 | 1.032 |
| +4 | 219 (0.95) | 442 (1.04) | 45 | 706 | 1.010 |

Ituri's assumed 0.91–0.95 sits between WHO's smoothed 0.935 and the last observed weekly ratio
(289 / 349 = 0.828, an 8-day-lagged Sunday-to-Saturday comparison). North Kivu's assumed 1.25 → 1.04
sits between WHO's smoothed 1.138 and INSP's last observed 1.33, decelerating to respect the
~460/week testing cap computed in §4c. Four-week geometric mean (706/596)^(1/4) = **1.043**.

*Why not 0.99 (last run's call):* the rebound has now held for fifteen consecutive days, the
7-day total rose a second consecutive week (563 → 596), North Kivu positivity rose again on a flat
denominator (18.1 % → 24.4 %), a seventh province opened, and affected health zones went 61 → 67.
*Why not 1.07 (the 14-day fit, or the last two weeks' realised 1.06):* Ituri is 78 % of the
cumulative burden and is declining on a widening denominator with WHO's own −18.3 % behind it; NK's
own weekly ratio already halved (+88 % → +33 %); NK's reported count is testing-capped near
460/week; PoE functionality went to 100 %, NK ring opening to 64 % and contact follow-up to 88 %;
nine to ten zones are ≥ 21 days case-free; and the 23.34-day-doubling extrapolation from mid-August
already overshot the 8 September actual by 47 %.
**No turning point is imposed and no acceleration is imposed:** the median never grows faster than
the fastest ensemble member (1.075) nor declines below the slowest (0.981).

| Horizon | days | weekly-equivalent rate | increment | implied weekly g |
|---|---|---|---|---|
| +1 (to 20 Sep) | **8** | 596 × 1.065 = 634.7 (90.7/d) | 90.7 × 8 = 725.4 → **725** | 1.065 |
| +2 (to 27 Sep) | 7 | 634.7 × 1.050 = 666.5 | **665** | 1.050 |
| +3 (to 04 Oct) | 7 | 666.5 × 1.030 = 686.5 | **685** | 1.030 |
| +4 (to 11 Oct) | 7 | 686.5 × 1.010 = 693.3 | **695** | 1.010 |

Cumulative: 7200 + 725 = **7,925**; +665 = **8,590**; +685 = **9,275**; +695 = **9,970**.

**Benchmark checks.**
(a) The WHO stochastic SEIRD *central* scenario is **≈ 8,210 cases by September 2026**; my median
crosses 8,210 around **24 September**, so the outbreak is still tracking that central scenario almost
exactly — as the same source observed it had been doing. Its low (~870) and high (> 66,000) bracket
P05 and P95 with room to spare.
(b) Implied Rt: r = ln(1.065)/7 = +0.0089964/day at +1 and ln(1.010)/7 = +0.0014215/day at +4; with
the US CDC-cited **average interval between cases of 10–16 days** (mid-point 13 d),
Rt = e^(0.116953) = **1.12** at +1 and e^(0.018479) = **1.02** at +4 — sustained but fading
transmission, against the IHR EC's period-average case-based Rt of 1.24 and R0 2.51. My **P95 path
implies Rt ≈ 1.26**, i.e. the top of my band sits on the IHR EC's own period-average regime, and
**P05 implies Rt ≈ 0.80**.
(c) WHO's 100-day statement gives a **daily average of ~90 confirmed cases over the first three
months**; my median runs 90.7 → 99.0/day, i.e. at to modestly above its own three-month average —
consistent with North Kivu at "its highest incidence since the start of the outbreak".
(d) At Africa CDC's **~3×** under-ascertainment, my +4 median maps to **≈ 29,900 true cases**
(3–4× per the IHR EC gives 29,900–39,900).

### 4g. Deaths and CFR

Same-window new deaths / new cases on 7-day Saturday windows: 0.561, 0.557, 0.510, 0.469, **0.503**;
on Sunday weeks 0.573, 0.536, 0.523, **0.471**.

Crude cumulative CFR: 47.36 % (16 Aug) → 47.99 % (23 Aug) → 48.36 % (30 Aug) → 48.08 % (5 Sep) →
48.25 % (6 Sep, = WHO's printed 48.3 % ✓) → **48.26 % (12 Sep)**. Last run's "first fall of the
outbreak" did **not** continue; the series has **flattened at ~48.1–48.3 %** rather than turning.
Resolved-case CFR at the last attested recovery date: 3398/(3398+1671) = **67.04 %** (10 Sep), against
67.22 % (5 Sep), 68.06 % (29 Aug), 68.77 % (22 Aug) — still easing, but slowly.
Recoveries 1,548 (5 Sep) → 1,671 (10 Sep) = 123 in 5 days (**24.6/day**, down from 27.5/day).

**Provincial mix is now the whole story on deaths.** For the week 6–12 September:
Ituri **161/289 = 0.557** (up from 124/310 = 0.400 in 31 Aug–5 Sep), North Kivu **127/269 = 0.472**
(down from 93/164 = 0.567), other provinces **12/38 = 0.316**. National check:
0.485×0.557 + 0.451×0.472 + 0.064×0.316 = 0.27015 + 0.21287 + 0.02022 = **0.5032** against the
observed **0.5034** ✓ to three decimals.

Direction of travel: **North Kivu, whose ratio fell to 0.472, is gaining share fast**; Ituri, whose
ratio rose, is losing share. Applying the §4f shares:
at +2 (Ituri 36.2 %, NK 57.6 %, other 6.2 %): 0.362×0.557 + 0.576×0.472 + 0.062×0.32 = **0.493**;
at +4 (Ituri 31.0 %, NK 62.6 %, other 6.4 %): 0.310×0.550 + 0.626×0.470 + 0.064×0.32 = **0.485**.

Central same-window ratio **0.490, 0.485, 0.480, 0.478** — just below the pure mix arithmetic,
embedding a small further improvement in live-case ascertainment (Ituri bed occupancy down to 43–47 %
on 1,015 beds; NK ring opening doubled; national contact follow-up 88 %; the community share of
confirmed deaths down 76.0 % → 68.3 %). It is **not** extrapolated down along last run's −0.044/week
path, because that fall reversed. It stays far above the historical BDBV **25–51 %** band's midpoint
because these reported confirmations remain **death-enriched by post-mortem swabbing** (68 % of
confirmed deaths are still community deaths confirmed by swab).

* +1: 0.490 × 725 = 355.3 → **355**; cumulative **3,830**
* +2: 0.485 × 665 = 322.5 → **320**; cumulative **4,150**
* +3: 0.480 × 685 = 328.8 → **330**; cumulative **4,480**
* +4: 0.478 × 695 = 332.2 → **330**; cumulative **4,810**

Implied crude cumulative CFR: **48.33 %, 48.31 %, 48.30 %, 48.24 %** — essentially flat against the
observed 48.26 %, and far below the 67.04 % resolved-case figure. Implied deaths/day at +1 =
355/8 = **44.4**, against the observed 42.9/day, i.e. rising in step with cases. Increment CFR over
the four weeks 1,335/2,770 = **48.2 %**, against the last fortnight's observed
(264+300)/(563+596) = 564/1,159 = **48.7 %** ✓, and inside the historical BDBV 25–51 % band.

*Lag treatment.* Deaths are modelled off same-window cases rather than lagged cases because **68 % of
confirmed deaths in this series are community deaths confirmed by post-mortem swab** — for those,
death confirmation *is* case confirmation and the lag is zero. The intra-CTE share, which does carry
a true case-to-death lag, **rose from 22–24 % to 31.7 %** this week, so the ratio path is allowed to
drift slowly rather than being held fixed, and the lag is a live reason the ratio could tick up again
(carried in P75/P95) as this week's larger admitted cohort resolves.

### 4h. Intervals (coherent percentile paths)

Each percentile is a **single internally consistent scenario path**, so `cumulative = anchor + Σ new`
holds exactly at every percentile, not only at the median.

**Calibrating the width.** Week-on-week ratios of Saturday-ending 7-day windows since mid-July (the
week ending 25 July net of its documented +272 retrospective dump, i.e. 584):
548/584 = 0.938; 546/548 = 0.996; 651/546 = 1.192; 569/651 = 0.874; 527/569 = 0.926; 563/527 = 1.068;
596/563 = 1.059. Logs −0.063608, −0.003657, 0.175893, −0.134645, −0.076680, 0.066070, 0.056948;
mean 0.002903; Σ squared deviations 0.066556; variance (n−1 = 6) 0.011093 → **SD = 0.1053 per week in
log space** (0.1123 last run — the series is getting marginally less volatile).
Separately, the **trend** itself is uncertain: the logs of the nine ensemble g values in §4d are
−0.019183, −0.002002, 0.026639, 0.033337, 0.037779, 0.042100, 0.057325, 0.059212, 0.072321; mean
0.034170; Σ squared deviations 0.006907; variance (n−1 = 8) 0.000863 → **SD = 0.0294 per week**.
Mechanical combination at horizon h = √(0.1053² + (h × 0.0294)²) gives 0.109, 0.121, 0.137, 0.158.

**I deliberately use wider values than the mechanical estimate: 0.14, 0.17, 0.20, 0.235.** The
mechanical figure is a within-regime statistic and this week the *regime* is contested in a way it
has not been before: the government declared the epidemic **under control and past its peak** on
10 September while WHO called it **out of control and on track to surpass West Africa 2014–16** on
11 September; a seventh province opened through a traveller who crossed two international borders; a
>70,000-person displacement site and two Bunia schools produced confirmed clusters; and response
workers in at least two Ituri settings went on strike. Retaining roughly last run's widths is also
supported by calibration: the prior +1 observation landed near the 60th percentile of that run's
band, so there is no evidence the bands were too wide.
A one-week 50 % interval is therefore ×e^(±0.6745 × 0.14) = ×0.910 to ×1.099 and a 90 % interval
×e^(±1.645 × 0.14) = ×0.794 to ×1.259. On a +1 median of 725 that is **660–797 (50 %)** and
**576–913 (90 %)** before adding dump risk on the upside.

| Path | +1 increment | weekly g (+2…+4) | death:case | Scenario |
|---|---|---|---|---|
| **P05** | 575 | 0.86, 0.85, 0.85 | 0.46→0.40 | The government's 10 September reading is right: the peak was the third week of August, North Kivu's surge was a one-off detection catch-up as its rings went 33 %→64 % and its contact list grew 21 %, Ituri's WHO-measured −18.3 % generalises, ten to eleven zones pass 21 days case-free, capacity reaches 1,898 then 3,000 beds; **and simultaneously** the Damas/Iga-Barriere strikes, supply shortages (14 bodies unswabbed on 10 Sep), Sud Ubangi's and Bas-Uélé's non-reporting and aid-cut-driven laboratory contraction suppress confirmations |
| **P25** | 665 | 0.97, 0.95, 0.94 | 0.47→0.44 | The two flat estimators (#4 0.998 and #5 0.981) are the true trend and the last fortnight's +6 % was the tail of the rebound, not a new regime |
| **P50** | 725 | 1.050, 1.030, 1.010 | 0.490→0.478 | Modest continuing growth, centred on the ensemble of nine (§4d) with the province structure of §4f |
| **P75** | 800 | 1.12, 1.10, 1.08 | 0.500→0.515 | North Kivu keeps its INSP-measured pace because laboratory capacity there expands, Ituri's decline stalls in the seven zones WHO names as having renewed or increasing transmission (Bunia, Nizi, Mangala, Bambu, Komanda, Lita, Mandima), and the Plaine de Savo (>70,000 IDP) and Bunia-school clusters surface at +2/+3 given the 10–16-day interval between cases; strikes degrade contact tracing |
| **P95** | 940 | ~1.13 plus reconciliation | 0.52→0.56 | WHO's "out of control, on track to surpass West Africa 2014–16" is right: NK doubles roughly every 10 days as it did in early September, Sud Ubangi and Bas-Uélé establish local transmission, Plaine de Savo produces a large cluster, **plus retrospective reconciliation**. Dump sized well inside precedent: the 22 July dump was 272 cases = 10.7 % of the then-cumulative 2,536; here ~120 at +1 and ~30/45/85 thereafter ≈ 280 total = **3.9 %** of 7,200. Intra-CTE deaths "pending allocation by health zone" make a death reconciliation live |

**Case increments and cumulatives**
P05 575 / 435 / 370 / 315 → 7,775 / 8,210 / 8,580 / 8,895
P25 665 / 565 / 535 / 505 → 7,865 / 8,430 / 8,965 / 9,470
P50 725 / 665 / 685 / 695 → 7,925 / 8,590 / 9,275 / 9,970
P75 800 / 785 / 865 / 930 → 8,000 / 8,785 / 9,650 / 10,580
P95 940 / 960 / 1,095 / 1,270 → 8,140 / 9,100 / 10,195 / 11,465

**Death increments and cumulatives**
P05 265 / 190 / 155 / 125 → 3,740 / 3,930 / 4,085 / 4,210
P25 310 / 260 / 240 / 220 → 3,785 / 4,045 / 4,285 / 4,505
P50 355 / 320 / 330 / 330 → 3,830 / 4,150 / 4,480 / 4,810
P75 400 / 395 / 440 / 480 → 3,875 / 4,270 / 4,710 / 5,190
P95 490 / 520 / 600 / 710 → 3,965 / 4,485 / 5,085 / 5,795

**Asymmetry is deliberate.** At +4, cases: median 9,970, lo90 8,895 (−1,075), hi90 11,465 (+1,495) — a
**1.4:1 upside skew**, less skewed than last run's 2.8:1 because the median itself has moved up onto
a growth path, so the upside no longer has to carry the whole "growth continues" scenario. The
absolute 90 % width at +4 narrows slightly, 3,105 → **2,570**, which is justified: the anchor week is
clean and closes to the unit, two independent parsing chains agree, WHO and INSP agree to the unit on
6 September, and the province-level direction is now measured by WHO rather than inferred from six
days of data. Reporting *suppression* is real but bounded — a cumulative series cannot fall.

**Implied cumulative crude CFR at +4 by path:** 4210/8895 = **47.33 %**; 4505/9470 = **47.57 %**;
4810/9970 = **48.24 %**; 5190/10580 = **49.05 %**; 5795/11465 = **50.55 %**. All straddle the observed
crude **48.26 %** and sit far below the **67.04 %** resolved-case figure.
**Increment** CFRs over the four weeks: 735/1,695 = **43.4 %** (P05), 1,030/2,270 = **45.4 %** (P25),
1,335/2,770 = **48.2 %** (P50), 1,715/3,380 = **50.7 %** (P75), 2,320/4,265 = **54.4 %** (P95).
P05 through P75 all sit **inside** the historical BDBV **25–51 %** band; only P95 exceeds it, and only
because that path assumes reallocation of the intra-CTE deaths pending allocation on top of
post-mortem-enriched confirmation. The P50 increment CFR (48.2 %) is marginally **below** the last
fortnight's *observed* 48.7 %.

## 5. What changed from the prior run, and why

1. **Plateau → modest growth.** The rebound off the 28 August trough has now held for **fifteen
   consecutive days** and delivered a **second** consecutive rising week (563 → 596, +5.9 %). Central
   four-week geometric g moves 0.990 → **1.0385**. On the common horizon date of 4 October the case
   median moves **8,954 → 9,275 (+3.6 %)**.
2. **North Kivu is now co-equal with Ituri as the engine — and WHO has measured it.** NK supplied
   **269 of 596 (45.1 %)** national confirmations this week and **54.9 % on 11 September alone**;
   WHO report 17 records NK at **+47.4 %** and Ituri at **−18.3 %** over 21-day periods, with NK at
   "its highest incidence since the start of the outbreak". Last run this was an inference from six
   days of INSP splits; it is now an authoritative measurement.
3. **The laboratory evidence sharpened in both directions.** Ituri positivity fell again,
   17.3 % → **14.1 %**, on *rising* volume (298 → 306/day) — the clearest easing signal of the
   outbreak. North Kivu positivity rose again, 18.1 % → **24.4 %**, on a flat denominator (151 →
   147/day), touching 33.1 % on 9 September.
4. **The death turn reversed.** Crude cumulative CFR stopped falling (48.08 % → 48.25 % → **48.26 %**)
   and the same-window death:case ratio went 0.469 → **0.503**. The death median therefore rises
   relative to last week's path (0.455→0.440 becomes 0.490→0.478). Within that, the **community share
   of confirmed deaths fell 76.0 % → 68.3 %** and the intra-CTE share rose to 31.7 %.
5. **A seventh province and six more health zones.** **Sud Ubangi** joined on 10 September through a
   23-year-old traveller (South Kivu → Rwanda → Uganda → Ituri → Tshopo → Mongala → Sud Ubangi),
   38 contacts quarantined, local transmission not yet confirmed; affected health zones went
   **61 → 67**.
6. **Response indicators improved sharply — the strongest such week of the series.** Points of entry
   went **31.8 % → 100 % functional**; North Kivu ring opening **33.3 % → 64.6 %**; Ituri ring opening
   30.0 % → 42.4 %; national contact follow-up to 88.0 %; Ituri beds 978 → 1,015 with occupancy
   falling to 43–47 %; national capacity path to 1,898 then 3,000 beds. This is the main reason the
   median decelerates to 1.010/week by +4 rather than compounding.
7. **North Kivu's care system broke down even as its surveillance improved.** 220 beds held **342
   patients (150.0 %) on 12 September**, with **no bed available at Butembo or Katwa** and **49 % of
   patients cared for outside Ebola treatment centres**.
8. **The direction is now formally contested.** Government: "under control", peak in the third week
   of August, ten zones ≥ 21 days case-free (10 Sep). WHO: "out of control", on track to surpass West
   Africa 2014–16 (11 Sep). Both are in-repo; both are represented as named percentile scenarios.
9. **New downside on reported counts from industrial action**, not from epidemiology: the Damas
   health zone suspended care, contact tracing and burials from 13 September over three months of
   unpaid hazard bonuses, and Iga-Barriere–Nizi control-point agents walked out.
10. **Uganda's reintroduction hazard is raised from 11 % to 12 %/week** because **Mutwanga — the
    Mpondwe corridor health zone, 7,326 mean weekly crossings into Uganda — is now confirming cases
    on the anchor day itself** (`last_confirmed_case_date 2026-09-12`, against a single case on
    31 August last week) and because the Sud Ubangi case demonstrated a symptomatic traveller
    transiting Uganda undetected (§7).

## 6. Assumptions and where the data were too thin

1. **Reported ≠ true.** Africa CDC puts the true epidemic at **~3× reported** and the IHR Emergency
   Committee at 3–4×. This forecasts the *reported confirmed* series only. It says nothing about
   curve-shape change in true incidence, spillover, or under-ascertainment.
2. **The anchor is triple-attested** (INSP N°121; the metadata's own fallback record; a European
   agency figure of 7,200 relayed in `other_findings_summary.json`) and the week closes to the unit
   on cases, deaths, provincial splits and community/intra-CTE death splits (§1a). No PDF in this
   repo has `downloaded_report: true`, so every INSP value here is a parse or a narrative quotation,
   not a read of the source document.
3. **One parse defect is contained.** The 2026-09-12 fallback's recovered-cases value ("7") is
   impossible and is dropped by the combined CSV; recoveries are therefore used only to 10 September,
   and the resolved-case CFR is quoted at that date. Cases and deaths from the same parse are
   retained on the strength of the three-way corroboration.
4. **No harmonisation dump is present in 6–12 September** — the provincial and death splits sum
   exactly to the cumulative increments. This week's growth is treated as signal. But intra-CTE
   deaths "pending allocation by health zone" (21 reported on 8 September alone) remain a live
   reconciliation risk, carried in the P75/P95 paths.
5. **Laboratory windows are four days (7–10 September)**, because 6, 11 and 12 September provincial
   laboratory lines are absent from the repo. The comparison is nonetheless near-like-for-like on
   volume for Ituri (291 → 298 → 306 samples/day) and for North Kivu (182 → 151 → 147).
6. **CFR mechanism.** Deaths are modelled off same-window cases at 0.478–0.490, not off a lagged
   infection-fatality logic, because 68 % of confirmed deaths here are post-mortem community
   confirmations for which death and case confirmation coincide. The intra-CTE share rose to 31.7 %
   this week, so a genuine lag is becoming more material; if this week's larger admitted cohort
   resolves badly, deaths land near hi50/hi90, and if Ituri's shift toward live-case detection
   resumes, near lo50.
7. **Vaccine and therapeutics are in the intervals, not the median.** Ervebo coverage remains outside
   the epicentres (Tshopo 2,153 of 11,703 targeted; Bas-Uélé in stock rupture at Buta; **Ituri
   vaccinator training only completed on 12 September with PPL vaccination not yet begun**), and
   in-repo reporting states the licensed vaccine's protection against Bundibugyo virus is unproven —
   one outlet says it is ineffective, WHO says it is unknown, with a phase 3 trial only in
   October/November. PARTNERS and EBO-PEP are trials, not programmatic coverage. They contribute to
   P05 only.
8. **Mobility used qualitatively, with one numerical exception.** The mirror is unchanged since
   2026-07-27 for a **seventh** week: IDP matrices end 2025-12-22; the March Flowminder inflow/outflow
   files are byte-identical (directionally unusable); short-trip origin rows repeat one cohort-level
   profile. Only the static Uganda PoE vector is used numerically, in §7.
9. **Too thin for a defensible separate forecast:** province-level series as standalone forecasts
   (**Sud Ubangi transmitted no alert data at all on 11–12 September**; Bas-Uélé transmitted no
   logistics data and its case-management completeness was 38 %; Haut-Uélé's PoE reporting
   completeness was 54.5 % and South Kivu's 55.5 %); the suspected series
   (`national_cumulative_suspected_deaths` stops 2026-07-11, `national_cumulative_suspected_cases`
   stops 2026-08-04); and any spatial metapopulation forecast, for the mobility reasons above. The
   province decomposition in §4b/§4f is used to *inform* the national median, not published as
   separate rows.
10. **France and Germany are not forecast:** single exported or medevac cases in recovered or
    isolated responders, no in-country chain (both are `location_level: country` records in
    `spread_summary.json` with a single or no case date).

## 7. Uganda — closed episode, reintroduction tail only

Evidence: 20 confirmed cases and 2 confirmed deaths since 15 May; **last confirmed case 21 June**;
0 new cases on every one of the 37 days from 22 June to 28 July in the daily series; total persons
tested 3,525 → positivity 20/3,525 = **0.57 %**. Uganda's MoH declared the outbreak over on 28 July
2026 and **WHO external situation report 17 (data as of 6 September) again lists Uganda's status as
ended, with no new confirmed case and no new confirmed death in the last seven days and cumulative
totals unchanged at 20 confirmed cases and 2 confirmed deaths plus 1 probable case and 1 probable
death (21 cases, 3 deaths, CFR 14.3 %)**. The dashboard metadata reads "Updated **49 days ago**", so
no Uganda situation report arrived this week either. No in-repo source reports a Uganda case after
21 June, so the hazard clock runs from **2026-09-12**, the DRC anchor date — **83 days** since the
last Ugandan confirmed case (9 in June + 31 July + 31 August + 12 September).

* **Median 0 new cases and 0 new deaths at every horizon; cumulative frozen at 20 / 2.** These rows
  forecast a *reported reintroduction*, not continuing transmission. The forecast basis is
  **confirmed** cases and deaths, so the WHO probable case/death are excluded.
* **Reintroduction pressure rose again this week.** **Mutwanga — the DRC health zone feeding the
  Mpondwe/Kasese crossing, 7,326 mean weekly passengers into Uganda — now carries
  `last_confirmed_case_date 2026-09-12`**, i.e. it is confirming cases on the anchor day itself
  (against a single case on 31 August a week ago), and it sits inside North Kivu, the province
  growing at +47.4 % per 21 days with Butembo, Katwa and Beni all confirming on 12 September. Summing
  `cross_border__poe_passengers__static.csv` over the currently **active** affected border zones —
  Mutwanga/Mpondwe 7,326, Aru/Vurra 3,964, Ariwara/Odramacaku 3,137 and Boga/Ntoroko 1,846 — gives
  **16,273 mean weekly crossings out of actively affected health zones**; Mahagi/Goli (4,150) is
  `silent` (last case 27 July), and Kamango/Busunga (9,158) and Binza/Busanza (919) serve health
  zones with no record in `spread_summary.json`. Separately, the **Sud Ubangi index case is direct
  in-repo evidence of permeability**: a symptomatic traveller crossed Rwanda *and Uganda* and five
  DRC provinces before being confirmed.
  Against that: Uganda has now gone **83 days** with zero confirmed cases while DRC grew from ~1,050
  to 7,200; all 831 contacts are closed; mobile labs remain at Bwera and Arua; **Uganda's education
  ministry now requires 21 days of supervised quarantine with a final medical assessment for pupils
  arriving from DR Congo (13 Sep)**; Uganda and South Sudan signed a cross-border health security
  agreement on 7 September; and DRC's strategic points of entry went to **100 % functional** on
  11–12 September.
* **Hazard arithmetic.** WHO's stochastic SEIRD gives Uganda a 94.2 % importation probability over
  12 weeks → λ = ln(1/0.058)/12 = 2.8473/12 = 0.2373/week → 1 − e^(−4 × 0.2373) = **61 %** over four
  weeks. I discount that heavily against Uganda's actual record and set the working hazard of a
  *reported* confirmed case at **12 %/week** (11 % last week; raised for Mutwanga's activation on the
  anchor day and the demonstrated transit permeability, not further because the border regime
  tightened and the zero run lengthened).
  Consistency check: at 12 %/week, P(0 in 83 days) = 0.88^(83/7) = e^(11.857 × ln 0.88) =
  e^(11.857 × (−0.127833)) = e^(−1.51552) = **0.220** — an 83-day zero run is unsurprising but not
  comfortable, which is the right calibration (if anything the hazard is generous, which is the
  conservative direction for an upper tail).
  With d = 8, 15, 22, 29 days from 12 September to the four horizons:
  P(0) = 0.88^(d/7) = **0.864, 0.760, 0.669, 0.589** → P(≥1) = **13.6 %, 24.0 %, 33.1 %, 41.1 %**.
* Therefore **lo90 = lo50 = median = 0** at every horizon (P(0) ≥ 0.589 > 0.25 throughout).
  **hi50 (75th percentile of the cumulative count)** uses a cluster-size distribution
  P(1|≥1) ≈ 0.40, P(2|≥1) ≈ 0.25, P(3|≥1) ≈ 0.15, P(4|≥1) ≈ 0.08 at +1 (small clusters dominate:
  border screening, mobile labs at Bwera/Arua, a rehearsed response, the new 21-day pupil quarantine,
  and a 7-1-7 Early Action Review that met all three timeliness targets — unlike the unrecognised
  Kampala hospital chain of May), with slightly heavier tails at later horizons to allow an early
  cluster to grow.
  +1: P(X = 0) = 0.864 ≥ 0.75 → hi50 = 20.
  +2: P(X = 0) = 0.760 ≥ 0.75 → hi50 = 20.
  +3: P(X = 0) = 0.669 < 0.75; P(X ≤ 1) = 0.669 + 0.331 × 0.40 = **0.802** → hi50 = 21.
  +4: P(X = 0) = 0.589 < 0.75; P(X ≤ 1) = 0.589 + 0.411 × 0.40 = **0.753** → hi50 = 21.
  The P75 path is therefore cumulative **20 → 20, 20, 21, 21** → new **0, 0, 1, 0**.
* **hi50 deaths stays 0 / cumulative 2** throughout: P(≥1 death by +4) ≈ 0.411 × ~0.45 ≈ **18.5 %**
  < 25 %.
* **P95 path (marginal 95th percentile of the cumulative at each horizon).**
  +1: need P(X ≤ x) ≥ 0.95 with P(0) = 0.864 → conditional quantile (0.95 − 0.864)/0.136 = 0.632;
  P(≤1|≥1) = 0.40 < 0.632, P(≤2|≥1) = 0.65 ≥ 0.632 → x = 2 → cumulative **22**.
  +2: (0.95 − 0.760)/0.240 = 0.791; conditional cum by +2 (0.35, 0.58, 0.73, 0.82) → x = 4 → **24**.
  +3: (0.95 − 0.669)/0.331 = 0.849; conditional cum by +3 (0.32, 0.53, 0.67, 0.77, 0.84, 0.89) →
  x = 6 → **26**.
  +4: (0.95 − 0.589)/0.411 = 0.878; conditional cum by +4 (0.30, 0.50, 0.63, 0.72, 0.79, 0.84, 0.88,
  0.91) → x = 7 → **27**.
  So hi90 cumulative **22, 24, 26, 27** → new **2, 2, 2, 1**. The non-monotone "new" row is the
  increment of a marginal-quantile cumulative path, not a separate scenario.
  hi90 deaths: P(≥1 death) ≈ P(≥1 case) × 0.45 = 0.061, 0.108, 0.149, 0.185; 0.061 > 0.05 at +1, so
  the strict 95th already admits one death, and I set **hi90 deaths cumulative 3, 3, 4, 5** (new
  **1, 0, 1, 1**), because the 0.45 fatal fraction is itself uncertain and a zero-width upper bound
  would understate genuine upside. Implied CFR on the hi90 four-week increment 3/7 = **42.9 %**,
  inside the historical BDBV 25–51 % band; at +1, 1/2 = 50.0 %; at +2, 1/4 = 25.0 %; at +3,
  2/6 = 33.3 %. Deaths are deliberately *not* set at the conditional 95th percentile of the
  95th-percentile case path, which would compound two tails.

## 8. Self-check

* Ordering `lo90 ≤ lo50 ≤ median ≤ hi50 ≤ hi90` holds on all 32 rows; all values are **non-negative
  integers**.
* **Intervals widen with horizon.** DRC cases cumulative 90 % width: **365 → 890 → 1,615 → 2,570**;
  50 % width **135 → 355 → 685 → 1,110**. DRC cases *new* 90 %: 365 → 525 → 725 → 955; 50 %:
  135 → 220 → 330 → 425. DRC deaths cumulative 90 %: **225 → 555 → 1,000 → 1,585**; 50 %:
  90 → 225 → 425 → 685. DRC deaths *new* 90 %: 225 → 330 → 445 → 585; 50 %: 90 → 135 → 200 → 260.
  Uganda cumulative 90 % width: cases 2 → 4 → 6 → 7; deaths 1 → 1 → 2 → 3 (non-decreasing); 50 %
  width on cumulative cases 0 → 0 → 1 → 1 (non-decreasing). *Exception noted:* Uganda **new**-case
  and **new**-death 50 %/90 % widths are non-monotone at the unit level (e.g. new cases hi90
  2, 2, 2, 1) because each percentile is a coherent integer *cumulative* path whose increments need
  not be monotone; the band that matters (cumulative) is monotone.
* **Cumulative ≥ anchor everywhere** (DRC minimum 7,775 ≥ 7,200 cases and 3,740 ≥ 3,475 deaths;
  Uganda 20 / 2), and **cumulative = anchor + Σ new at every percentile**. Worked examples:
  DRC median cases 7200+725 = 7925, +665 = 8590, +685 = 9275, +695 = 9970; DRC hi90 cases
  7200+940 = 8140, +960 = 9100, +1095 = 10195, +1270 = 11465; DRC lo90 cases 7200+575 = 7775,
  +435 = 8210, +370 = 8580, +315 = 8895; DRC hi50 deaths 3475+400 = 3875, +395 = 4270, +440 = 4710,
  +480 = 5190; DRC lo50 deaths 3475+310 = 3785, +260 = 4045, +240 = 4285, +220 = 4505; Uganda hi90
  cases 20+2 = 22, +2 = 24, +2 = 26, +1 = 27; Uganda hi50 cases 20+0 = 20, +0 = 20, +1 = 21,
  +0 = 21; Uganda hi90 deaths 2+1 = 3, +0 = 3, +1 = 4, +1 = 5.
* **Implied cumulative CFR at +4 by path:** 47.33 / 47.57 / 48.24 / 49.05 / 50.55 % — a band centred
  on the observed crude **48.26 %** and far below the resolved-case **67.04 %**.
  **Increment** CFRs 43.4 / 45.4 / 48.2 / 50.7 / 54.4 %, with P05–P75 all inside the historical BDBV
  **25–51 %** band and only P95 above it, for the post-mortem-enrichment and death-reallocation
  reasons in §4g/§4h — and the P50 increment CFR (48.2 %) is marginally **below** the last
  fortnight's *observed* 48.7 %.
* **Implied Rt across the band** (using the US CDC average interval between cases of 10–16 d,
  mid-point 13 d): P05 ≈ 0.80, P25 ≈ 0.93, P50 1.12 → 1.02, P75 ≈ 1.18, P95 ≈ 1.26 — the top of the
  band sits on the IHR EC's period-average case-based Rt of 1.24, and all lie well below R0 2.51.
* **16 rows per country** (2 metrics × 2 types × 4 horizons), **32 rows** total; header matches the
  2026-09-08 schema exactly:
  `forecast_date,anchor_date,days_from_anchor,country,metric,type,horizon,horizon_date,median,lo50,hi50,lo90,hi90`.
* Every figure above traces to one of the files listed in §1; the daily chain, the provincial splits,
  the death splits and the laboratory windows are each reconciled to the unit in §1a and §4, WHO
  report 17 reconciles to the unit with INSP on 6 September, and no figure is carried from memory or
  from outside this repository.
