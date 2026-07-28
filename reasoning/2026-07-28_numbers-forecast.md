# Four-week numbers forecast — 2026 Bundibugyo (BDBV) outbreak, DR Congo + Uganda

**forecast_date:** 2026-07-28 (from run context; no clock available)
**Output:** `/home/user/Ebola-Forecast-Claude-all-data/forecasts/numbers/2026-07-28.csv`
**Prior companion:** none — `reasoning/` and `forecasts/` were empty (globbed `forecasts/**/*` and
`reasoning/**/*`, both "No files found"). This is the first run, so there is no prior to update.

**Basis:** reported **laboratory-confirmed** cases and **confirmed** deaths only. Suspected/probable
cases and probable deaths are excluded (WHO carries Uganda as 21 cases / 3 deaths including one
probable; I forecast the confirmed 20 / 2, consistent with Africa CDC and the Uganda MoH dashboard).

---

## 1. Sources actually read

| File | What I took from it |
|---|---|
| `data/processed/DRC_numerical_data_daily.csv` | DRC daily cumulative confirmed cases/deaths, 2026-05-14 → 2026-07-25 (the anchor series) |
| `data/processed/DRC_numerical_data_daily_metadata.json` | Provenance (INSP sitreps via INRB-UMIE/BDBV2026-Data), `latest_date 2026-07-25`, `latest_value 3200` / `1405`; gap-fallback records for 12/14/21/24 July |
| `data/processed/uganda/numerical_data_uganda_cases.csv` | Uganda daily new/cumulative confirmed cases, 2026-05-15 → 2026-07-21 |
| `data/processed/uganda/numerical_data_uganda_numerical_values.csv` | Uganda snapshot 2026-07-21: 20 confirmed cases, 2 deaths, 18 recoveries, 0 current admissions, 0 active contacts, 821/831 contacts completed 21-day follow-up, 2,482 tested |
| `data/processed/uganda/numerical_data_uganda_metadata.json` | Dashboard as-of 2026-07-21 ("Updated 7 days ago"), series end 2026-07-21 |
| `data/processed/outdated_INSP_reports.csv` | Pipeline last ran 2026-07-28T00:26Z → 2026-07-25 really is the newest DRC sitrep in repo |
| `data/spread-summaries/spread_summary.json` | Day-by-day INSP/WHO/Africa CDC narrative to 25 July; the 22 July database-harmonisation note; per-location status (DRC `active`, Uganda `silent`, 48 health zones, 5 provinces) |
| `data/context-summaries/context_summary.json` | Late detection, PHEIC (16/17 May), Africa CDC PHECS (18 May), funeral/wake amplification, staff demoralisation, contact mobility beyond response provinces |
| `data/npi-summaries/npi_summary.json` | Daily **tests analysed and positives by province, 12–25 July** (the key ascertainment check); laboratory decentralisation timeline (1 → 16 labs) |
| `data/pharma-summaries/pharma_summary.json` | PARTNERS therapeutic trial (MBP134 + remdesivir) launched 2 July, 1 patient enrolled by 11 July; EBO-PEP (obeldesivir PEP) launched 13 July; ~800 beds/ETC build-out. No deployable vaccine |
| `data/web_research/effectiveness_summary.json` | Contact tracing `not_working` (confidence high); ~80 % of cases outside contact lists; Elikya/Bunia strikes 15 and 25 July; Djugu health-post closures; insecurity; Uganda containment `working` with 42-day countdown ending ~27 Aug |
| `data/web_research/other_findings_summary.json` | WHO statement that true burden is 2–4× reported; Nyakunde hospital storming (17 July); PM Suminwa visit then renewed strike |
| `data/web_research/acceptance_summary.json` | Denial narratives, treatment-centre avoidance, clandestine burials, arson, resistance in Djugu |
| `data/web_research/flexible_summary.json` | Genomic doubling time 11.7 d (95 % HPD 6.8–17.5); US CDC R0 2.51 (IQI 2.27–2.82) and 22 Aug 2026 scenario spreads; WHO stochastic SEIRD 12-week scenarios + Uganda importation probability 94.2 %/12 wk; "detection ceiling" preprint (Rt 1.28 on 7 July, plateau 40–52/day 25 Jun–13 Jul, resolved-case CFR 67.3 %); BDBV historical CFR band 25–51 % |
| `data/raw/bdbv2026_mobility_data/README_bdbv2026_mobility_data.md` | Dataset inventory, periods, missing-value conventions, caveats (IDP ends 2025-12-22; March Flowminder in/outflow byte-identical → unusable directionally; short-trip rows not origin-specific) |
| `data/raw/bdbv2026_mobility_data/data/cross-border-movements/processed/cross_border__poe_passengers__static.csv` | Mean weekly passengers into Uganda by DRC border health zone (used for the Uganda re-importation tail) |
| `data/raw/bdbv2026_mobility_data/data/flowminder_short_trips/processed/flowminder_short_trips__outflow_20260524__static.csv` | Cohort destination shares out of Bunia/Mongbwalu/Rwampara (Lita 21.55 %, Nizi 16.33 %, Bambu 11.98 % … Mahagi 0.97 %) |

Where sources disagreed I used INSP (national MoH institute) / WHO over Africa CDC and news
aggregators. Examples reconciled: cumulative confirmed on 12 July — CSV/INSP 1963 cases / 719 deaths
vs the spread narrative's 718 deaths → used 719 (the numeric series); Al Jazeera 27 July reported
"3,200 with 1,405 deaths", i.e. it is echoing the 25 July INSP sitrep, not newer data, so it does
not move the anchor.

## 2. Frame

* **Weekly reporting week-ending = Sunday. Verified:** WHO situation reports are dated "as of"
  31 May, 7, 14, 21, 28 June, 5, 12, 19 July 2026. 2026-01-01 is a Thursday (2025-01-01 was a
  Wednesday, 2025 = 365 days), and 31 May 2026 is day 151 (31+28+31+30+31); (151−1) mod 7 = 3, so
  Thursday + 3 = **Sunday**. All the listed WHO dates are therefore Sundays.
* **Horizons** (next four Sunday week-endings on/after 2026-07-28): +1 = 2026-08-02, +2 = 2026-08-09,
  +3 = 2026-08-16, +4 = 2026-08-23.
* **Affected countries with an open episode:** DRC (`status: active`, cases notified through 25 July)
  and Uganda (`status: silent` — last confirmed case 21 June, 42-day countdown started 16 July, no
  end-of-outbreak declaration, so a contained-but-not-closed chain). Excluded: France and Germany
  (single medevac/exported cases; the Germany record is an evacuated US responder), South Kivu and
  Goma chains (ended), and Tshopo/Haut-Uélé (counted inside the DRC national total).
* **Anchors**
  * DRC — `anchor_date 2026-07-25`: **3,200 confirmed cases, 1,405 confirmed deaths** (INSP SitRep
    N°72; crude CFR 43.9 %). Horizon offsets 8/15/22/29 days.
  * Uganda — `anchor_date 2026-07-21`: **20 confirmed cases, 2 confirmed deaths** (MoH dashboard
    snapshot; Africa CDC brief of 21 July identical). Horizon offsets 12/19/26/33 days.
  * `+0` = anchor_date, so cumulative = anchor + running sum of weekly-new by construction.
* Note the asymmetry: DRC's +1 covers **8 days** from anchor, Uganda's +1 covers **12 days**. All
  increments below are stated for the actual interval length, not a nominal 7 days.

## 3. DRC — growth read (arithmetic)

### 3a. Weekly-new confirmed cases at Sunday week-endings (from the cumulative series)

| Week ending | Cumulative | New that week |
|---|---|---|
| 2026-05-31 | 321 | 321 (since 14 May) |
| 2026-06-07 | 550 | 550 − 321 = **229** |
| 2026-06-14 | 808 | 808 − 550 = **258** |
| 2026-06-21 | 1048 | 1048 − 808 = **240** |
| 2026-06-28 | 1307 (WHO; no INSP row for 26/28 June) | 1307 − 1048 = **259** |
| 2026-07-05 | 1624 | 1624 − 1307 = **317** |
| 2026-07-12 | 1963 | 1963 − 1624 = **339** |
| 2026-07-19 | 2423 | 2423 − 1963 = **460** |
| 2026-07-25 (6 days) | 3200 | 3200 − 2423 = **777** |

Overall 7-week trend, w/e 07 Jun → the 7-day equivalent of the last window:
`(505 × 7/6) / 229 = 589/229 = 2.572`; `2.572^(1/7)`: ln 2.572 = 0.9446, /7 = 0.1349,
e^0.1349 = **1.145 per week** — i.e. a ~14 %/week average over two months (doubling ≈ 4.6 weeks).

### 3b. The 22 July reporting artifact (must be removed before growth is estimated)

Daily reported "new confirmed" vs cumulative differences, 20–25 July:

| Date | Reported new | Cumulative diff |
|---|---|---|
| 20 Jul | 50 | 2473 − 2423 = 50 |
| 21 Jul | 63 | 2536 − 2473 = 63 |
| **22 Jul** | **97** | **2905 − 2536 = 369** |
| 23 Jul | 68 | 2973 − 2905 = 68 |
| 24 Jul | 102 | 3075 − 2973 = 102 |
| 25 Jul | 125 | 3200 − 3075 = 125 |

INSP states the 22 July jump "resulted mainly from the integration of the harmonised Ituri and North
Kivu provincial databases and did not reflect the notifications of the previous 24 hours alone".
Retrospective excess = 369 − 97 = **272 cases**; on deaths, 236 − 62 = **174 deaths**. So the
notification-based 6-day totals are **505 cases** (84.2/day) and **264 deaths** (44.0/day), against
cumulative increments of 777 and 438. Earlier artifacts of the same kind: 28 May backlog clearance
(+85), 17 June DHIS2 cleaning, 5 July reallocation of 77 previously unallocated cases.

### 3c. Independent confirmation of ~83 confirmations/day (laboratory stream)

From the NPI summary's daily provincial laboratory lines, positives 20–25 July:
Ituri 42+46+73+51+87+115 = **414**; North Kivu 8+12+18+15+9+7 = **69**; Haut-Uélé 5+6+2 = **13**;
Tshopo 0. Total **496 over 6 days = 82.7/day** — essentially identical to the 84.2/day notification
rate, and far below the 130/day implied by the raw cumulative jump. This is the strongest single
reason to anchor growth on notifications, not on the cumulative increment.

### 3d. Trailing 7-day notification windows and weekly growth ratios

| Window | Sum of daily new | Per day | Ratio vs previous |
|---|---|---|---|
| 28 Jun – 4 Jul | 33+26+73+54+42+26+33 = 287 | 41.0 | — |
| 5 – 11 Jul | 63+84+51+33+38+43+53 = 365 | 52.1 | 365/287 = **1.272** |
| 12 – 18 Jul | 31+54+62+51+56+86+83 = 423 | 60.4 | 423/365 = **1.159** |
| 19 – 25 Jul | 79+50+63+97+68+102+125 = 584 | 83.4 | 584/423 = **1.381** |

Geometric mean of the three ratios: 1.272 × 1.159 × 1.381 = 2.0359; ln = 0.7110, /3 = 0.2370,
e^0.2370 = **1.267/week** (doubling ≈ 2.9 weeks ≈ 20 days). Weekly-new ratios from §3a give the
same picture: 1.224, 1.069, 1.357, 1.280 → geometric mean **1.228/week**.
Laboratory cross-check: Ituri+NK positives 12–19 Jul = 377+61 = 438 over 7 d = 62.6/day → 82.7/62.6
= **1.32/week**, consistent.

### 3e. Is the recent acceleration real, or is it testing scale-up?

Test **volume** in Ituri was flat while positives rose: 12–19 July 203+229+152+186+211+167+167 =
1,315 over 7 days = 188/day; 20–25 July 113+132+221+155+240+224 = 1,085 over 6 days = 181/day.
Positivity therefore rose from 438-ish/1,315 ≈ 28.7 % (Ituri+NK numerator over Ituri denominators is
approximate) to Ituri-only 414/1085 = **38.2 %**, with 25 July alone at **51.3 %** (115/224). So the
late-July surge in confirmations is **not** a testing artifact — volume is flat, positivity is
rising. That argues the underlying epidemic really is accelerating and that reported cases are
*understating* it (WHO: true burden 2–4×; ~2/3 of deaths in the community; >80 % of new cases
outside contact lists).

But the same numbers impose a **ceiling on the reported series**: at ~180–225 Ituri tests/day and
positivity saturating around 50–55 %, Ituri cannot confirm much more than ~100–120 cases/day without
further laboratory expansion, and Ituri is ~90 % of national cases. We are currently at 69/day in
Ituri (414/6). That is roughly a factor of 1.6–1.8 of headroom, and laboratory decentralisation is
continuing (16 operational units on 19 July, plan for 15–20; new labs at Logo 20–21 July, Mahagi 18
July, Haut-Uélé 21 July, Kasenyi 23–24 July). **Reported** weekly-new can therefore keep rising but
should decelerate relative to the 1.27–1.38 observed, because it is partly capacity-bound.

### 3f. Central path for cases

Base rate at anchor = 83.4/day notifications, uplifted **7 %** to 89.3/day as the expected value of
future retrospective additions (the only clearly quantified dump, 272 on 22 July, is 8.5 % of the
3,200 cumulative; I do not put a specific dump in the median, only in the upper tail).

Weekly growth factors, deliberately **below** the observed 1.23–1.27 and declining, for the
capacity-ceiling reason in §3e plus response scale-up (800 beds, 21,000 community workers, PARTNERS
and EBO-PEP trials) — but **no turning point is imposed**, because nothing in the data supports one
(48 of 48 health zones bar Miti-Murhesa in active transmission; contact tracing rated
`not_working`; strikes; insecurity):

| Week | g | Daily rate | Days | Increment |
|---|---|---|---|---|
| +1 | 1.18 | 89.3 × 1.18 = 105.4 | 8 | 843 → **840** |
| +2 | 1.15 | 105.4 × 1.15 = 121.2 | 7 | 848 → **850** |
| +3 | 1.12 | 121.2 × 1.12 = 135.8 | 7 | 950 → **950** |
| +4 | 1.09 | 135.8 × 1.09 = 148.0 | 7 | 1036 → **1040** |

Geometric mean g = (1.18×1.15×1.12×1.09)^(1/4) = 1.657^(1/4) = **1.135/week**, i.e. between the
8-week average (1.145) and a full turn. Cumulative: 4,040 / 4,890 / 5,840 / 6,880.
+1 ≈ +2 in the table because +1 covers 8 days at a lower rate and +2 covers 7 days at a higher one.

**Benchmark check.** US CDC's branching model (MMWR, 11 June) put 94 % of simulations below 10,000
**true** cases by 22 August under 70 % isolation, and 65 % at ≥20,000 true cases under 20 %
isolation; the evidence here (>80 % of cases outside contact lists, two-thirds of deaths in the
community) implies isolation coverage near the low end. With WHO's 2–4× under-ascertainment, ~15,000–
20,000 true cases by 23 August maps to ~5,000–7,000 **reported** — bracketing my 6,880 median.
The WHO SEIRD central scenario (990 cases by 12 weeks from 8 June) is already an order out and is
not used.

### 3g. Deaths and CFR (arithmetic)

Crude cumulative CFR, from the same series: 48/321 = 15.0 % (31 May), 101/550 = 18.4 % (7 Jun),
192/808 = 23.8 %, 267/1048 = 25.5 %, 377/1307 = 28.8 %, 521/1624 = 32.1 %, 719/1963 = 36.6 %,
967/2423 = 39.9 %, **1405/3200 = 43.9 %** (25 Jul) — every one matching the CFR WHO/INSP printed.
The steady rise is a detection-composition effect: a large share of confirmations are community
deaths swabbed post-mortem (84.7 % of the 59 deaths on 6 July were community deaths).

Same-week new deaths / new cases:

| Week ending | New deaths | New cases | Ratio |
|---|---|---|---|
| 06-07 | 53 | 229 | 0.231 |
| 06-14 | 91 | 258 | 0.353 |
| 06-21 | 75 | 240 | 0.313 |
| 06-28 | 110 | 259 | 0.425 |
| 07-05 | 144 | 317 | 0.454 |
| 07-12 | 198 | 339 | 0.584 |
| 07-19 | 248 | 460 | 0.539 |
| 20–25 Jul (notifications) | 264 | 505 | 0.523 |

Mean of the last four = (0.454+0.584+0.539+0.523)/4 = **0.525**; last three = 0.549.
One-week-lagged ratios (deaths_t / cases_{t−1}): 198/317 = 0.625, 248/339 = 0.732, 308/460 = 0.670 —
close to the **resolved-case CFR** which is stable and high: 1405/(1405+571) = **71.1 %** on 25 July,
719/(719+333) = 68.3 % on 12 July, 267/(267+112) = 70.4 % on 21 June.

Central choice: same-week ratio **0.55, 0.54, 0.53, 0.52** — just above the last-four mean, easing
slightly as bed capacity (~800), earlier detection and the therapeutic trials bite, but staying far
above the historical BDBV 25–51 % band because reported cases here are death-enriched:

* +1: 0.55 × 840 = 462 → **460**; cumulative 1,865
* +2: 0.54 × 850 = 459 → **460**; cumulative 2,325
* +3: 0.53 × 950 = 504 → **505**; cumulative 2,830
* +4: 0.52 × 1040 = 541 → **540**; cumulative 3,370

Implied crude cumulative CFR: 46.2 %, 47.5 %, 48.5 %, 49.0 % — continuing the observed drift
(36.6 → 39.9 → 43.9) but decelerating, and bounded above by the ~71 % resolved-case CFR.

### 3h. Intervals (coherent percentile paths)

Each percentile is a **single internally consistent scenario path**, so
`cumulative = anchor + Σ weekly-new` holds exactly at every percentile, not just the median.

| Path | base/day | growth g (+1…+4) | deaths ratio |
|---|---|---|---|
| P05 | 76 (notifications only, reporting disruption) | 0.92, 0.86, 0.84, 0.82 | 0.42 |
| P25 | 84 | 1.06, 1.03, 1.00, 0.98 | 0.48 |
| P50 | 89.3 | 1.18, 1.15, 1.12, 1.09 | 0.55→0.52 |
| P75 | 93 | 1.28, 1.24, 1.20, 1.16 | 0.58 |
| P95 | 100 (incl. a further harmonisation dump) | 1.42, 1.38, 1.34, 1.30 | 0.62 |

Interval-widening drivers taken from the qualitative record: repeated database harmonisations and
missing sitrep days (12 June, 26 June, 2 July, 16 July) on the reporting side; response-worker
strikes at Elikya and HGR Bunia (15 and 25 July) and nine health-post closures in Djugu, which can
*suppress* reported counts; M23/ADF insecurity and the Nyakunde storming; and on the upside the
laboratory build-out that could lift the detection ceiling quickly. Implied CFR along the matched
paths runs 43.0 % (P05, +4) to 56.1 % (P95, +4) — all inside the data-supported window between
today's 43.9 % crude and the 68–71 % resolved-case figure.

## 4. Uganda

Evidence: 20 confirmed cases and 2 confirmed deaths since 15 May, **last confirmed case 21 June**
(daily series shows 0 new cases on every one of the 30 days from 22 June to 21 July). Snapshot of
21 July: 0 current admissions, 0 active contacts, 821 of 831 contacts through 21-day follow-up,
18 recoveries, 2,482 tested. Africa CDC: last patient discharged after a second negative test on
16 July, starting the **42-day countdown** that ends about 27 August 2026 — i.e. one week *after* my
+4 horizon, so the episode is still formally open across the whole forecast window.

Empirical weekly-new confirmed cases: w/e 17 May 2, w/e 24 May 2, w/e 31 May 8 (3+2+1+2),
w/e 7 Jun 10 (6+1+3), w/e 14 Jun 0, w/e 21 Jun 1, then **0 for the five weeks to 26 July**.

* **Median 0 new cases and 0 new deaths at every horizon**, cumulative flat at 20 / 2.
* Non-zero upper tail, because re-importation pressure is real and documented, not hypothetical:
  four of the seven Uganda points of entry sit in DRC health zones that now have confirmed cases
  (Mahagi/Goli 4,150 mean weekly passengers, Aru/Vurra 3,964, Ariwara/Odramacaku 3,137,
  Boga/Ntoroko 1,846 = **13,097 weekly crossings out of affected zones**), Mahagi's first case was
  15 July, and Uganda's most recent case was itself a DRC–Uganda truck driver. The WHO stochastic
  SEIRD study put Uganda's 12-week importation probability at 94.2 %; converting to a 4-week window,
  1 − e^(−12λ) = 0.942 → λ = ln(1/0.058)/12 = 2.847/12 = 0.237/week, so
  1 − e^(−4×0.237) = **≈ 61 %** over four weeks. I discount that heavily against Uganda's actual
  record (0 cases in five weeks, mobile labs at Bwera and Arua, 0.89 % test positivity across 2,242
  samples by 13 July, all contacts closed) to a working ~10–13 % per week of a *reported* confirmed
  case, rising slightly with horizon as DRC border-zone incidence grows.
* P95 path: one importation in early August plus limited onward transmission at the pace of Uganda's
  May–June chain (20 cases in five weeks) → new cases 2, 2, 3, 3 (cumulative 22, 24, 27, 30) and new
  deaths 1, 1, 1, 2 (cumulative 3, 4, 5, 7). Implied CFR on that path 7/30 = 23 %, against Uganda's
  observed 2/20 = 10 % and the historical BDBV 25–51 % band — deliberately at the pessimistic edge.
* lo90 = lo50 = median = hi50 for every Uganda row because P(0 new cases in the week) clearly exceeds
  0.75; only the 95th percentile is non-zero. For weekly-new deaths the 90 % width is flat at 1 for
  +1…+3 (a strictly correct 95th percentile at +1 is 0: ≈0.12 × ≈0.3 ≈ 0.04); I hold it at 1 rather
  than let the upper bound collapse to zero, and widen to 2 at +4. Cumulative widths do widen
  monotonically (cases 2, 4, 7, 10; deaths 1, 2, 3, 5).

## 5. Key assumptions, and where the data were too thin

1. **The 22 July jump is a level shift, not signal.** If instead the harmonised databases revealed
   genuine ongoing under-reporting that keeps being unwound weekly, the whole DRC path is biased low
   and the true outcome sits in my P75–P95 range. This is the single largest structural risk.
2. **Reported ≠ true.** WHO says true burden is 2–4× reported; Ituri positivity at 38–51 % says the
   same. This forecast is of the *reported confirmed* series only.
3. **Detection ceiling.** I assume laboratory capacity keeps expanding fast enough that reported
   cases are not hard-capped within four weeks, but slowly enough to justify decelerating growth.
   Both directions are live risks and are why the +4 90 % interval spans 4,870–9,940 cases.
4. **CFR mechanism.** Deaths are modelled off same-week cases at 0.52–0.55, not off a lagged
   infection-fatality logic, because BDBV confirmations here are largely death-driven. If ETC-based
   care starts to dominate detection, the ratio falls faster than assumed and deaths land near lo50.
5. **No vaccine effect.** ChAdOx1 BDBV is in Phase I in Oxford (first volunteers dosed, per 27 July
   reporting) with ~620,000 doses stockpiled but **no deployment in DRC or Uganda**; PARTNERS had one
   enrolled patient by 11 July. Nothing pharmaceutical can plausibly bend the reported curve by
   23 August.
6. **Too thin for a defensible separate forecast:** province-level splits (Haut-Uélé and Tshopo cases
   are still counted under Nia-Nia/Ituri to avoid double counting, so their series are not
   independent); suspected-case and probable-death series (`national_cumulative_suspected_deaths`
   stops at 2026-07-11); Tshopo/Haut-Uélé standalone paths; and any spatial/mobility-driven
   metapopulation forecast — the mobility mirror's only 2026-overlapping layers are cohort
   destination *shares* with duplicated origin rows, the IDP matrices end 2025-12-22, and the March
   Flowminder inflow/outflow files are byte-identical, so I used mobility qualitatively (Uganda
   re-importation tail) rather than as a model input.
7. **France and Germany** are not forecast: single exported/medevac cases in recovered or isolated
   responders with no in-country transmission chain.

## 6. Self-check

* Ordering `lo90 ≤ lo50 ≤ median ≤ hi50 ≤ hi90` holds on all 32 rows; all values are non-negative
  integers.
* Intervals widen with horizon. DRC cases 90 % width: 560 → 1,500 → 2,980 → 5,070 (cumulative);
  DRC deaths: 465 → 1,135 → 2,130 → 3,485. Uganda cumulative: cases 2 → 4 → 7 → 10, deaths 1 → 2 → 3 → 5.
* Cumulative ≥ anchor everywhere, and cumulative = anchor + Σ weekly-new **at every percentile**
  (percentiles are coherent scenario paths). E.g. DRC median cases 3200+840 = 4040, +850 = 4890,
  +950 = 5840, +1040 = 6880; DRC hi90 deaths 1405+705 = 2110, +850 = 2960, +1140 = 4100, +1480 = 5580.
* Implied cumulative CFR at +4 by path: 43.0 / 45.6 / 49.0 / 52.3 / 56.1 % — inside the band set by
  the observed crude 43.9 % and resolved-case 71.1 %.
* 16 rows per country (2 metrics × 2 types × 4 horizons), 32 rows total; header matches the spec.
* Every figure above traces to one of the files listed in §1.
