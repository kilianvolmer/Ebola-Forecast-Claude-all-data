# Consolidated all-deliverable forecast — DR Congo, 2026 Bundibugyo (BDBV) outbreak
**forecast_date 2026-12-29 · information cutoff 2026-12-29T06:16Z · repository-only evidence · all arithmetic done by hand**

## 1. Shared frame (derived once, used by all five deliverables)

| Field | Value | How fixed |
|---|---|---|
| `forecast_date` | 2026-12-29 | pipeline runtime contract |
| information cutoff | 2026-12-29T06:16Z | pipeline runtime contract |
| `country` | DRC | spec (neighbours enter only via 3.3) |
| `anchor_date` | **2026-12-25** | latest date ≤ cutoff on which `DRC_numerical_data_daily.csv` reports either cumulative confirmed metric |
| anchor cases | **14 001** | `national_cumulative_confirmed_cases` on 2026-12-25 |
| anchor deaths | **7 066** | `national_cumulative_confirmed_deaths` on 2026-12-25 |
| `current_week_ending` | **2026-12-27** | latest Sunday ≤ forecast_date |
| horizons | +1 2027-01-03 (9 d), +2 2027-01-10 (16 d), +3 2027-01-17 (23 d), +4 2027-01-24 (30 d) | first four Sundays strictly after forecast_date; `days_from_anchor` counted from 2026-12-25 |

`days_from_anchor` arithmetic: 25 Dec → 31 Dec = 6 d, + 3 d = **9**; +7 = **16**; +7 = **23**; +7 = **30**.
`current_week_ending` + 7k reproduces the same four dates, so `horizon_week_ending` ≡ `horizon_date` at each +k, as required.

### Why the anchor is 2026-12-25 and not 2026-12-27
The re-synced series carries rows for 2026-12-26 and 2026-12-27, but on both rows
`national_cumulative_confirmed_cases` and `national_cumulative_confirmed_deaths` are **blank**
(2026-12-26 carries only `national_suspected_cases_in_isolation` = 229; 2026-12-27 carries
`national_cumulative_recovered_cases` = 3 963 and `national_suspected_cases_in_isolation` = 900).
These are missing values, not zeros: the spread summary's DRC country record gives
`last_confirmed_case_date: 2026-12-27`, and the context summary carries INSP reports for both
26 and 27 December describing new confirmations (e.g. North Kivu holding 205 confirmed patients
on 27 December). So confirmations occurred on both days but the two confirmed-count columns were
not populated in this sync. Treating them as reported zeros would corrupt both the anchor and the
recent-trend read; they are instead treated as a **two-day reporting hole inside the +1 bridging
window**, which is where the catch-up will land (see Part 2, §Numbers, and Part 4, §Late reporting).

## 2. Sources actually read in this repository

**Case/death series (reference for all counts)**
- `data/processed/DRC_numerical_data_daily.csv` — header + rows 2026-10-01 → 2026-12-27 read in full.
- `data/processed/uganda/numerical_data_uganda_numerical_values.csv` — Uganda's May–July 2026 episode in this
  outbreak: 20 cumulative confirmed cases, 2 deaths, 15 imported / 5 local, 831 contacts listed,
  5 465 travellers screened (last row 2026-07-28).

**Qualitative summaries**
- `data/context-summaries/context_summary.json` — latest entries (lines 53 690–54 049) and the
  surveillance/laboratory aggregate entry (line 9 945).
- `data/spread-summaries/spread_summary.json` — all `location_level: country` records; the DRC,
  Uganda, Kenya/Nairobi, Nigeria, Switzerland, UK, Germany, France records; all DRC province records;
  the Ariwara (Ituri) health-zone record (tail of file).
- `data/npi-summaries/npi_summary.json` — most recent entries (lines 37 496–37 820).
- `data/pharma-summaries/pharma_summary.json` — the national ERVEBO allocation record (line 9 976),
  the national deployment record (line 11 429) and the two most recent entries (lines 14 250–14 277).
- `data/web_research/other_findings_summary.json` — topic index plus the records on the
  reported-vs-true burden gap, community-death share, the Reuters cemetery analysis, the rebel-held-area
  data divergence, the 14–21 December totals discrepancy and the Kinshasa/Congo-River preparedness plan.
- `data/web_research/effectiveness_summary.json` — topic index plus the Kisanga-island detection-failure
  record, the Beni/Oicha screening-abandonment record and the Kisangani boarding-clearance record.
- `data/web_research/acceptance_summary.json` — topic index plus the IRC Beni household-survey record;
  topic lines for the late-December entries (holiday relaxation in Bunia, Butembo counter-signal,
  Kisanga-island opposition, Beni arson/vandalism).
- `data/processed/README_bdbv2026_mobility_data.md` — read in full (mobility inventory and the
  seven DRC→Uganda point-of-entry passenger volumes).

**Prior forecasts scored (my own, in-repo)**
- `forecasts/all/{numbers,turning_points,spread,underreporting,future_underreporting}/2026-12-22.csv`.
- The three independent 2026-12-29 single-deliverable outputs named in the task were **not** read.

### Safety boundary applied
Several repository records mix population-health context with operational laboratory, sampling,
clinical or product-handling detail (e.g. sample-conformity and platform descriptions in the
laboratory aggregate record, consignment contents in the pharma records, the symptom list and
boarding-clearance procedure in the Kisangani record, prophylaxis-uptake records in Tshopo).
Only the **high-level epidemiological findings** are carried forward here — "a share of suspected
cases ends the day without a laboratory status", "only 3 of Haut-Uélé's 13 laboratories report",
"ERVEBO use for BDBV remains research-only" — and no method, procedure, product-handling or
dose/regimen material is restated, transformed or reconstructed anywhere in this forecast.

## 3. Evidence digest used across all five deliverables

**National series, weekly new confirmed cases (Sunday-ending, by differencing the cumulative column)**

| week ending | cum. cases | new cases | cum. deaths | new deaths |
|---|---|---|---|---|
| 2026-10-04 | 8 603 | — | 4 148 | — |
| 2026-10-11 | 9 066 | 463 | 4 381 | 233 |
| 2026-10-18 | 9 552 | 486 | 4 602 | 221 |
| 2026-10-25 | 10 060 | 508 | 4 887 | 285 |
| 2026-11-01 | 10 532 | 472 | 5 126 | 239 |
| 2026-11-08 | 10 990 | 458 | 5 354 | 228 |
| 2026-11-15 | 11 432 | 442 | 5 593 | 239 |
| 2026-11-22 | 11 886 | 454 | 5 832 | 239 |
| 2026-11-29 | 12 366 | 480 | 6 082 | 250 |
| 2026-12-06 | 12 840 | 474 | 6 384 | 302 |
| 2026-12-13 | 13 278 | 438 | 6 635 | 251 |
| 2026-12-20 | 13 709 | 431 | 6 879 | 244 |
| 2026-12-25 (5 d) | 14 001 | 292 (58.4/d) | 7 066 | 187 (37.4/d) |

Rolling 7-day new cases ending 12-19…12-25: 427, 431, 413, 436, 430, 453, **435** (mean ≈ 432).
Rolling 7-day new deaths over the same dates: 245, 244, 239, 245, 233, 254, **266** (mean ≈ 247).
Reported cumulative CFR among confirmed = 7 066 / 14 001 = **50.5 %**.

**Geography of active transmission (spread summary, status + last confirmed case date)**
- Active: **Ituri** (12-27), **North Kivu** (12-27), **Haut-Uélé** (12-27), **Tshopo** (12-24).
- Ended/quiet: Bas-Uélé (last 10-09), Nord-Ubangi (last 11-10, past its 42-day countdown on 22–23 Dec),
  Sud-Ubangi (09-22), South Kivu (05-29).
- INSP for 19 December: transmission concentrated in Beni (17 new cases), Mutwanga (11), Bunia (8),
  Mambasa (7), Rwampara (5), Musienene (5), Oicha (5), Mandima (3) = 85.9 % of new cases; national
  footprint unchanged at 69 of 178 health zones (38.8 %) in eight provinces.
- Ariwara (Ituri, Aru territory, on the Uganda/South Sudan-facing axis) re-ignited 23 Nov and
  recorded a further confirmed case and a post-mortem-confirmed community death on 19 December.

**New in the last week (all post-2026-12-20, all in-repo)**
1. **Kisanga island, Kisangani (Tshopo)** — Ebola confirmed 26 December after **more than 30 community
   deaths since late November**; the provincial minister released no case figure, the provincial series
   still records no new confirmed case that day; teams met "fierce opposition" and were not accepted;
   over 500 residents have since accepted vaccination. A month-long undetected urban cluster on the
   Congo-River corridor.
2. **Entry/exit screening abandoned around Beni and Oicha from about 25 December** over six-to-seven
   months of unpaid bonuses (Mavivi, Oicha, Katsana named); travellers passing without temperature
   checks, handwashing stations dry or damaged.
3. **Ituri points of control lost their drinking-water supply at 21 sites on 26 December** (IOM
   contract terminated); 149 958 passages that day, 95.7 % handwashing, 96 % screening.
4. **North Kivu isolation capacity near saturation (27 December)**: 674 patients at beds (205 confirmed,
   469 suspected, 29 critical), 454 of 562 beds occupied, suspect beds 249/273 = 91 %; 132 admissions,
   63 exits of which only two recoveries; in-centre mortality judged high.
5. **Beni general referral hospital morgue saturated** (36 bodies in IPC report 23 Dec; a separate
   record puts 98 bodies against 26 places).
6. **Violence against the response over the holiday**: FARDC elements assaulted a point-of-control team
   in Mambasa (25 Dec) and damaged screening equipment; Butsili health centre vandalised and Masereka
   nurses threatened (26 Dec); two safe-burial agents seriously injured at Lwemba (25 Dec); burial team
   refused to deploy at Banase/Zunguluka (24 Dec).
7. **Partner drawdowns**: MSF reducing treatment-centre staffing in Tshopo; PALM withdrawing from
   Nord-Ubangi; UNICEF SBC mission ended in Nord-Ubangi with a January–March 2027 gap.
8. **Behaviour**: observed relaxation of barrier measures in Bunia over the festive season; officials in
   two zones warning holiday gatherings and self-medication could reverse gains; a counter-signal from
   Butembo (alerts falling, resistance easing) and Beni week-49 "epidemiological stabilisation".
9. **Second epidemic in a hotspot**: anthrax response opened in Mutwanga health zone (21 Dec), splitting
   capacity in a zone that still notifies confirmed Ebola cases and had 57.2 % contact follow-up.
10. **Tshopo control measure**: mandatory health clearance ≥24 h before boarding at Kisangani airport,
    extended to river ports, announced 24 December (announcement only; no compliance data).

**Intervention assessment for the window.** ERVEBO remains allocated to DR Congo (70 000 doses from the
17 August ICG allocation) but SAGE concluded on 19 August that evidence is insufficient for programmatic
use against BDBV and efficacy in humans is unknown, so use stays inside research protocols (Phase 3
trial, BRAVO, frontline workers under separate protocols). Trial read-outs are placed in **early 2027**,
i.e. after this window. The Kisanga-island response did include a vaccination campaign with >500
acceptances, which is a local ring/containment effort, not a population-level immunity change. I therefore
model **no population-level pharmaceutical effect inside +1..+4**, and treat non-pharmaceutical control
as *weakening* over the window (screening abandonment, PoC water loss, partner drawdowns, insecurity),
partly offset by local acceptance gains in Butembo/Beni and the Kisangani boarding rule.

**Drivers I could not assess.** No post-2026-07 mobility layer exists in the mirror (IDP ends 2025-12-22;
Flowminder relocation matrices are March/April 2026; short-trip cohorts end 2026-06-08), so I could not
measure festive-season movement directly. Cross-border passenger volumes exist **only for the seven
DRC→Uganda points of entry**; there is no comparable measurement for South Sudan, CAR, Rwanda, Burundi,
Republic of the Congo, Tanzania, Zambia or Angola. There is no in-repo line list, no onset-date
distribution and no reporting-delay distribution, so late reporting is inferred from truncation and
laboratory-throughput indicators rather than estimated from delay data. No case figure was published for
the Kisanga-island cluster, so its size enters only as an upside term.

## 4. Scoring the prior run (2026-12-22, anchor 2026-12-18 = 13 566 cases / 6 800 deaths)

| deliverable | prior statement | what has since been reported | read |
|---|---|---|---|
| Numbers, cases +1 (to 12-27) | new median 525, cum. median 14 091 (lo90 13 984 – hi90 14 260) | 12-18 → 12-25 = 435 over 7 d (62.1/d); 12-26/12-27 not populated. Extrapolating the two missing days at the observed 7-day rate gives ≈ 14 125 | median was ≈ 0.2 % low; comfortably inside the central 20 % interval. Well calibrated |
| Numbers, deaths +1 | new median 299, cum. median 7 099 | 12-18 → 12-25 = 266 over 7 d (38/d); two days at that rate ⇒ ≈ 7 142 | ran **hot** vs the median, landing near hi30–hi40. Deaths have been under-forecast two weeks running |
| Turning points | cases: continued_trend 0.55 / peak_decline 0.30 at +1 | weekly cases 438 → 431 → 435: a flat plateau, not a continued decline | the decline did **not** steepen; plateau mass was too thin (0.07). Corrected this week by widening the plateau band and lifting plateau/reacceleration mass |
| Spillover | Uganda imported 0.195 by 12-27, ANY 0.318 | no neighbour reported a confirmed BDBV case by the cutoff; Kenya (not a neighbour) declared its outbreak over on 23 December | no event. Uganda has now gone ~27 weeks since its last case despite the largest measured corridor, so I cut the per-week importation hazard |
| Underreporting | cases rate 0.335, deaths rate 0.550 | Kisanga island: >30 community deaths undetected for a month; Tshopo post-mortem swabbing 5 of 14 refused; rebel-area data ≈ 4× national for the same zones | both rates nudged **down** (0.330 / 0.540) |
| Late reporting | cases unreported_this_week 0.410, deaths 0.520 | the 12-26/12-27 confirmed columns were not populated at all — a bigger end-of-week hole than assumed | raised to 0.440 / 0.550 |

**Changes made as a result:** (i) death medians raised relative to a pure continuation of the case trend
and the death/case ratio held at the recently observed 0.60–0.61 rather than the long-run 0.55;
(ii) the turning-point regime bands were re-specified on net change (Part 2, §Turning points) so that a
genuine plateau is a well-populated outcome; (iii) Uganda, South Sudan and CAR importation hazards cut
(CAR most, because its facing provinces have gone quiet); (iv) both reporting rates lowered slightly and
the recent-week unreported fraction raised.

## 5. Cross-deliverable reconciliation (what was changed to make the five agree)

1. **Numbers ↔ turning points.** The regime probabilities are *not* set by judgement: they are integrals
   of the same two-piece-lognormal predictive distribution that produced the Numbers quantiles, taken
   over net-change bands. Every quantile in `numbers/2026-12-29.csv` and every probability in
   `turning_points/2026-12-29.csv` comes from the same (m_k, σ_lo, σ_hi) triples. Arithmetic in Part 2.
2. **Numbers ↔ underreporting.** Numbers forecast *reported* confirmed counts. I assume **ascertainment
   is stable over the four weeks** — i.e. the 0.330/0.540 reporting rates apply at the anchor and are
   unchanged at +4 — so no ascertainment drift is added to the medians. The two forces inside the window
   roughly cancel: screening/PoC degradation and holiday staffing push detection down, while the
   Kisanga-island investigation and the North Kivu post-mortem/alert machinery push it up. The *residual*
   uncertainty about which force wins is carried in the upper tail of Numbers (σ_hi > σ_lo at every
   horizon), not in a shifted median. The reported death-to-case relationship is held at the recently
   observed **0.60** of weekly new deaths to weekly new cases, which is higher than the ratio implied by
   a common ascertainment because deaths are better ascertained than cases (0.540 vs 0.330) — exactly the
   gap the underreporting deliverable states.
3. **Late reporting ↔ underreporting.** The two partition the missing reports. Implied share of the
   cohort's *true* cases reported by +k = reporting_rate × (1 − still_unreported_+k):
   cases 0.330×0.775 = **0.256** (+1), 0.330×0.880 = **0.290** (+2), 0.330×0.935 = **0.309** (+3),
   0.330×0.965 = **0.318** (+4), converging on the 0.330 ceiling;
   deaths 0.540×0.700 = **0.378**, 0.540×0.830 = **0.448**, 0.540×0.902 = **0.487**,
   0.540×0.942 = **0.509**, converging on 0.540. Both are plausible: roughly a quarter of the week's true
   cases and three-eighths of its true deaths are on the books one week out, and essentially all
   recoverable reports have arrived by four weeks.
4. **Late reporting ↔ numbers.** The backlog assumed in 3.5 is the same backlog priced into 3.1. The
   cohort week ending 12-27 has a median 0.440 of cases still unreported at the cutoff, of which 0.215
   (≈ 49 % of the deficit) arrives during the week ending 2027-01-03 — i.e. inside the +1 bridging
   interval. That is why the +1 median (530 over 9 days = 58.9/day) is only ~5 % below the observed
   62.1/day of the last seven days despite two unpopulated days: the two-day hole is assumed to backfill
   within the bridge, with the residual holiday drag being the net 5 %. Had I instead read the 12-26/27
   blanks as a true dip in transmission, the +1 median would have been ~8 % lower and the turning-point
   peak_decline mass correspondingly inflated — Part 2 states this explicitly as a judgement call.
5. **Spillover ↔ the rest.** Spillover uses the same anchor and the same hotspot read. Each neighbour's
   hazard is scaled by (a) whether DRC transmission is currently active in the provinces facing it and
   (b) the measured or inferred corridor volume. Uganda faces Ituri + North Kivu, both active on 12-27,
   and carries all seven measured points of entry (4 357 passengers/day), with Mutwanga (1 047/day,
   11 recent new cases) and Kamango/Beni (1 308/day, 17 recent new cases) the two busiest crossings
   sitting on the two busiest hotspots — so Uganda dominates. South Sudan faces Haut-Uélé (active 12-27)
   and Aru/Ariwara (confirmed case 19 Dec) but has no measured corridor. CAR and Republic of the Congo
   face Bas-Uélé/Nord-Ubangi/Sud-Ubangi, all now quiet, so their hazards were cut sharply relative to
   last week. Because the Numbers trajectory is flat rather than growing (3.1) and the turning-point
   distribution puts roughly equal mass on further decline and on rebound (3.2), the exportation pressure
   driving every neighbour's hazard is held **constant across +1..+4** rather than escalated; the
   cumulative probabilities therefore rise linearly-in-hazard, not convexly.

## 6. Deliverable 3.1 — Numbers (`forecasts/all/numbers/2026-12-29.csv`, 16 rows)

### 6.1 Current dynamics read off the series

Weekly new confirmed **cases** over the last five Sunday weeks: 480, 474, 438, 431, and a 7-day
rolling value of 435 to 12-25. Over the four completed weeks the geometric decline is
`(431/480)^(1/3) = 0.8979^(1/3) = 0.9648`, i.e. **−3.5 %/week**, but the last three readings
(438, 431, 435) are flat. The eight rolling 7-day values ending 12-18…12-25 are 408, 427, 431, 413,
436, 430, 453, 435 — scatter of about ±5 % around ≈ 432 with no slope. I therefore read the case
curve as **a plateau at ≈ 430–435/week that arrived after a mild decline from ≈ 480 in late November**,
and take the central trend forward at **−2 %/week**, between the four-week slope (−3.5 %) and the
three-week slope (≈ 0 %).

Doubling/halving-time equivalent: at −2 %/week the halving time is `ln2/0.0202 ≈ 34 weeks`;
the implied Rt proxy, using a ≈ 2-week generation interval, is
`exp(−0.0202 × 2) ≈ 0.96`. The epidemic is just below replacement on the reported series.

Weekly new confirmed **deaths**: 250, 302, 251, 244, with a 7-day rolling value of **266** to 12-25
(the previous 7-day window, to 12-18, was only 225). Over twelve weeks: 233, 221, 285, 239, 228, 239,
239, 250, 302, 251, 244, 266 — a flat series with high noise and, if anything, a very slight upward
drift (`ln(266/233)/11 = +0.012/week`). Week-to-week log-change SD is ≈ 0.09 for deaths against
≈ 0.046 for cases, so deaths are about twice as noisy. The deaths curve is therefore **flat to
slightly rising, noisier than cases, and lagging them**; smoothing the last two 7-day windows and the
last two Sunday weeks (225, 266, 251, 244) gives a current level of ≈ **255/week**, which is the
baseline used throughout.

Ratio of weekly new deaths to weekly new cases over the last 7 days: 266/435 = **0.61**; over the last
four Sunday weeks: (250+302+251+244)/(480+474+438+431) = 1 047/1 823 = **0.574**. I carry **0.60**
forward (nearer the recent value, because the mix is shifting toward post-mortem-confirmed community
deaths — the national share of confirmed deaths occurring outside treatment centres is reported at
about six in ten — and because North Kivu in-centre mortality is described as high while only two of
63 exits on 27 December were recoveries).

### 6.2 Medians

**Cases.** +1 covers 9 days (2026-12-26 → 2027-01-03) and must absorb the two unpopulated days.
Recent rate 62.1/day. Holiday drag (festive staffing, abandoned Beni/Oicha screening posts, PoC water
loss, burial-team and PoC incidents) against catch-up of the 12-26/27 hole and a possible first block of
Kisangani confirmations: net **58.9/day × 9 = 530**.
+2..+4 are clean 7-day weeks at −2 %/week off a 430/week base, plus the small festive-transmission
upside already inside the right tail: **420, 412, 404**.
7-day-equivalent of +1 = 530 × 7/9 = **412**, so the four medians read 412, 420, 412, 404 — a reported
dip in the bridging window, a rebound to trend, then the gentle decline. This shape is deliberate: the
+1 dip is a *reporting* artefact, not a transmission signal.

**Deaths.** +1 = 9 days at 36.7/day = **330** (7-day-equivalent 257, i.e. essentially flat on the 255
baseline — the recent uptick to 266 is assumed to be partly post-mortem catch-up and not fully
sustained). +2..+4 at −2 %/week off 255: **252, 247, 242**.
Death/case ratio of the medians: 330/530 = 0.62 (+1), 252/420 = 0.60, 247/412 = 0.60, 242/404 = 0.60 —
locked to the 0.60 chosen above, which is the explicit Numbers↔underreporting consistency condition.

### 6.3 Interval construction and why widths change with horizon

Each weekly new count is a **two-piece lognormal**: `N_k(p) = m_k · exp(z_p σ_lo)` for p < 0.5 and
`m_k · exp(z_p σ_hi)` for p > 0.5, with σ_hi > σ_lo because the upside risks are fatter than the
downside ones (festive-gathering seeding visible from +3, an unquantified Kisangani block, a North Kivu
laboratory backlog of 26–38 samples that can arrive as a lump, 91 %-occupied suspect beds) whereas the
downside is bounded by the fact that 69 health zones are notifying and the response is not being
withdrawn.

| horizon | cases σ_lo | cases σ_hi | deaths σ_lo | deaths σ_hi |
|---|---|---|---|---|
| +1 | 0.12 | 0.16 | 0.14 | 0.18 |
| +2 | 0.17 | 0.23 | 0.19 | 0.25 |
| +3 | 0.22 | 0.30 | 0.24 | 0.32 |
| +4 | 0.27 | 0.37 | 0.29 | 0.39 |

Rationale: the one-week observation noise measured on the series is σ ≈ 0.046 (cases) and ≈ 0.09
(deaths). +1 is inflated well above that (0.12/0.16) because of the two-day reporting hole and the
holiday calendar — the dominant uncertainty at +1 is *how much of the backlog lands inside the bridge*,
not how many infections occur. From +2 the width grows by roughly 0.05 of log-sd per week, which is
trend (not observation) uncertainty compounding: by +4 the 90 % interval for weekly new cases spans
259–742, i.e. the window is wide enough to contain both a −7 %/week decline and a +10 %/week rebound.
Deaths carry ≈ 0.02 more log-sd than cases at every horizon, matching their measured excess noise.

z-values used: 5th −1.645, 10th −1.282, 15th −1.036, 20th −0.842, 25th −0.674, 30th −0.524,
35th −0.385, 40th −0.253, 45th −0.126, 55th +0.126 … 95th +1.645.

Worked example (cases, +1, lo90): `530 × exp(−1.645 × 0.12) = 530 × exp(−0.1974) = 530 × 0.8209 = 435`.
Worked example (cases, +4, hi90): `404 × exp(1.645 × 0.37) = 404 × exp(0.60865) = 404 × 1.838 = 742`.
Worked example (deaths, +2, median−hi50): `252 × exp(0.674 × 0.25) = 252 × 1.18353 = 298`.

### 6.4 From `new` to `cumulative` — one joint distribution

Cumulative = anchor + Σ new **on every path**, but quantiles do not add. I build the distribution of the
running total `T_k = Σ_{j≤k} N_j` directly. The paths are driven mostly by a shared trend factor, so the
log-sd of `T_k` is the m-weighted average of the per-week log-sds, multiplied by a correlation factor
ρ_k < 1 that reflects the independent week-specific component (ρ = 0.93 at k = 2, 0.92 at k = 3,
0.91 at k = 4; ρ = 1 at k = 1 by definition).

**Cases.**
- T₁ = N₁: m = 530, σ = (0.12, 0.16). Hence **cumulative at +1 = 14 001 + N₁ at every quantile**, which
  is the identity the self-check requires (e.g. lo90 14 001 + 435 = 14 436; hi90 14 001 + 690 = 14 691).
- T₂: m = 530 + 420 = **950**; σ_lo = (530·0.12 + 420·0.17)/950 × 0.93 = (63.6+71.4)/950 × 0.93
  = 0.1421 × 0.93 = **0.132**; σ_hi = (84.8+96.6)/950 × 0.93 = 0.1909 × 0.93 = **0.178**.
- T₃: m = **1 362**; σ_lo = (135+90.64)/1 362 × 0.92 = 0.1657 × 0.92 = **0.1524**;
  σ_hi = (181.4+123.6)/1 362 × 0.92 = 0.2239 × 0.92 = **0.206**.
- T₄: m = **1 766**; σ_lo = (225.64+109.08)/1 766 × 0.91 = 0.1895 × 0.91 = **0.1725**;
  σ_hi = (305+149.48)/1 766 × 0.91 = 0.2573 × 0.91 = **0.234**.
Example: cumulative cases +3, lo90 = 14 001 + 1 362 × exp(−1.645 × 0.1524) = 14 001 + 1 362 × 0.77824
= 14 001 + 1 060 = **15 061**.

**Deaths.** T₁ m = 330, σ = (0.14, 0.18); T₂ m = **582**, σ = (0.1504, 0.1956);
T₃ m = **829**, σ = (0.1702, 0.2236); T₄ m = **1 071**, σ = (0.1899, 0.2513) — same weighting rule.
Example: cumulative deaths +4, hi90 = 7 066 + 1 071 × exp(1.645 × 0.2513) = 7 066 + 1 071 × 1.51191
= 7 066 + 1 619 = **8 685**.

Note the deliberate consequence: the `cumulative` 90 % interval is **narrower** than the sum of the
`new` 90 % intervals (e.g. at +4, Σ of the new hi90s = 690+613+675+742 = 2 720, whereas the cumulative
hi90 increment is 2 595), because a path that runs hot in one week is not certain to run hot in all four.
Conversely the cumulative interval is wider than any single week's, because trend error accumulates.

**Self-check performed.** 16 rows. Every row ascending lo90 ≤ … ≤ hi90. All cumulative values ≥ anchor
(14 001 / 7 066). Cumulative non-decreasing across horizons at every quantile (cases lo90:
14 436 < 14 766 < 15 061 < 15 331; hi90: 14 691 < 15 274 < 15 912 < 16 596; deaths lo90:
7 328 < 7 520 < 7 693 < 7 850; hi90: 7 510 < 7 869 < 8 263 < 8 685). +1 cumulative = anchor + +1 new at
all 19 quantiles. All values non-negative integers.

### 6.5 Backlog / testing / truncation artefacts explicitly handled
- The 12-26 and 12-27 confirmed-count blanks are treated as a reporting hole backfilling inside +1
  (see Part 1 §1 and §5.4). **Judgement call**, resting on the spread summary's DRC
  `last_confirmed_case_date = 2026-12-27` and on INSP reporting for both days.
- North Kivu carried 26 unanalysed samples on 23 December and 38 on 24 December, then cleared to 2 on
  25 December — a small, routinely-clearing backlog, priced into σ_hi at +1, not into the median.
- Haut-Uélé has reported from only 3 of its 13 laboratories (23.1 %) every day since 21 December; Tshopo
  sampled 10 of 35 suspects (29 %) on 22 December and 6 of 24 on 16 December. These are **persistent**
  gaps, so they belong to underreporting (3.4), not to a within-window change in the counts.
- Tshopo's provincial figures still record no new confirmed case for 27 December despite the 26 December
  Kisanga-island confirmation, so a Kisangani block is an identified upside that has not yet entered the
  national series: it is in the right tail at +1..+2 and in the reacceleration mass at +3..+4.

## 7. Deliverable 3.2 — Turning points (`forecasts/all/turning_points/2026-12-29.csv`, 40 rows)

### 7.1 Regime definition (net change at the endpoint, per the spec)
Let `b` be the current weekly level of the metric's **new** counts and `R_k = L_k / b` the *net* ratio at
the end of horizon +k, where `L_k` is the week-k new count (for +1, the 9-day count rescaled to seven
days, `N₁ × 7/9`, so that the four horizons are measured on one scale). The four regimes partition the
real line in `R_k`:

| regime | band in R_k | meaning |
|---|---|---|
| `peak_decline` | R_k < 0.82 | net fall of more than 18 % — a decisive turn down, ≈ −5 %/week sustained at +4 |
| `continued_trend` | 0.82 ≤ R_k < 0.97 | the current slow decline simply continues (net fall 3–18 %) |
| `plateau` | 0.97 ≤ R_k < 1.05 | net change near zero — the decline has stopped |
| `reacceleration` | R_k ≥ 1.05 | net rise of more than 5 % |

Baselines: cases **b = 435** (the 7-day new-case count ending on the anchor date);
deaths **b = 255** (smoothed over 225/266 rolling and 251/244 Sunday weeks, as derived in §6.1).
The thresholds in counts are therefore cases 356.7 / 421.95 / 456.75 and deaths 209.1 / 247.35 / 267.75,
multiplied by 9/7 for the +1 bridging count: cases 458.6 / 542.5 / 587.25, deaths 268.8 / 318.0 / 344.25.

The bands do **not** scale with k. That is a judgement call: it keeps "a substantial change in dynamics"
a fixed, interpretable amount of net movement at every horizon, and it is compatible with the
continued-trend path (R = 0.98, 0.96, 0.945, 0.925 at −2 %/week), which stays inside the
continued-trend band throughout +1..+4. **Change from last week:** the previous run used narrower
implicit bands that gave plateau only 0.04–0.10; the observed outcome (438 → 431 → 435, a textbook
plateau) showed that band was too thin, so the near-zero band was widened to a full 8 points of net
change and the continued-trend band set at 15 points.

### 7.2 Probabilities are integrals of the Numbers distribution
For each metric and horizon I evaluate the **same** two-piece lognormal used in §6.3 at the three
thresholds. Because the regimes are defined on the endpoint (not on the path's extremes), the marginal
distribution of `N_k` is sufficient — no path classification beyond the endpoint is needed, which is
exactly how the spec defines the regimes. Probabilities are **not** read off the median: each is the
mass of the predictive distribution falling in a band, so all four bands are populated.

`P(N_k < x) = Φ(ln(x/m_k)/σ_lo)` for x < m_k and `Φ(ln(x/m_k)/σ_hi)` for x > m_k.

**Cases.**

| +k | m_k | P(<τ_peak) | P(<τ_plateau) | P(<τ_reaccel) | peak | continued | plateau | reaccel |
|---|---|---|---|---|---|---|---|---|
| +1 | 530 | Φ(ln(458.6/530)/0.12)=Φ(−1.206)=0.114 | Φ(ln(542.5/530)/0.16)=Φ(0.146)=0.558 | Φ(ln(587.25/530)/0.16)=Φ(0.641)=0.739 | 0.11 | 0.44 | 0.18 | 0.27 |
| +2 | 420 | Φ(ln(356.7/420)/0.17)=Φ(−0.961)=0.168 | Φ(ln(421.95/420)/0.23)=Φ(0.020)=0.508 | Φ(ln(456.75/420)/0.23)=Φ(0.365)=0.642 | 0.17 | 0.34 | 0.13 | 0.36 |
| +3 | 412 | Φ(ln(356.7/412)/0.22)=Φ(−0.655)=0.256 | Φ(ln(421.95/412)/0.30)=Φ(0.080)=0.532 | Φ(ln(456.75/412)/0.30)=Φ(0.344)=0.634 | 0.26 | 0.27 | 0.10 | 0.37 |
| +4 | 404 | Φ(ln(356.7/404)/0.27)=Φ(−0.461)=0.322 | Φ(ln(421.95/404)/0.37)=Φ(0.117)=0.547 | Φ(ln(456.75/404)/0.37)=Φ(0.332)=0.630 | 0.33 | 0.22 | 0.08 | 0.37 |

**Deaths.**

| +k | m_k | P(<τ_peak) | P(<τ_plateau) | P(<τ_reaccel) | peak | continued | plateau | reaccel |
|---|---|---|---|---|---|---|---|---|
| +1 | 330 | Φ(ln(268.8/330)/0.14)=Φ(−1.465)=0.072 | Φ(ln(318/330)/0.14)=Φ(−0.265)=0.396 | Φ(ln(344.25/330)/0.18)=Φ(0.235)=0.593 | 0.07 | 0.32 | 0.20 | 0.41 |
| +2 | 252 | Φ(ln(209.1/252)/0.19)=Φ(−0.982)=0.163 | Φ(ln(247.35/252)/0.19)=Φ(−0.098)=0.461 | Φ(ln(267.75/252)/0.25)=Φ(0.243)=0.596 | 0.16 | 0.30 | 0.13 | 0.41 |
| +3 | 247 | Φ(ln(209.1/247)/0.24)=Φ(−0.694)=0.244 | Φ(ln(247.35/247)/0.32)=Φ(0.004)=0.502 | Φ(ln(267.75/247)/0.32)=Φ(0.252)=0.600 | 0.24 | 0.26 | 0.10 | 0.40 |
| +4 | 242 | Φ(ln(209.1/242)/0.29)=Φ(−0.504)=0.307 | Φ(ln(247.35/242)/0.39)=Φ(0.056)=0.522 | Φ(ln(267.75/242)/0.39)=Φ(0.259)=0.602 | 0.31 | 0.21 | 0.08 | 0.40 |

Rounding to two decimals was reconciled so each metric-horizon block sums to exactly 1.00; the largest
single rounding adjustment is 0.008 (cases +4 peak_decline 0.322 → 0.33, cases +1 reacceleration
0.261 → 0.27, deaths +2 reacceleration 0.404 → 0.41, deaths +4 continued 0.215 → 0.21).

`any_substantial_change` is written as plateau + peak_decline + reacceleration, so
`continued_trend + any_substantial_change = 1.00` on all 8 blocks by construction.

### 7.3 Reading the result
- **Cases.** continued_trend falls 0.44 → 0.22 across the horizons — correct behaviour, because a fixed
  net-change band becomes harder to occupy as the predictive distribution widens. The interesting shape
  is the **bimodality** at +3/+4: peak_decline 0.26→0.33 and reacceleration 0.37 simultaneously. That is
  the honest state of this outbreak at the turn of the year: the case curve is poised between a response
  that has flattened it (Butembo alerts falling, Beni week-49 stabilisation, free care in 14 Ituri zones)
  and a set of concrete destabilisers that bite with a 2–4-week lag (festive gatherings and relaxed
  barrier measures in Bunia, screening posts abandoned at Beni/Oicha from 25 December, a month-long
  undetected urban cluster on Kisanga island, 91 %-full suspect beds, partner drawdowns, a second
  epidemic in Mutwanga). The holiday gatherings of 25 December–1 January reach the reported series
  precisely at +3/+4, which is why reacceleration peaks there.
- **Deaths.** reacceleration is high and flat (0.40–0.41) at every horizon, and continued_trend is lower
  than for cases at +1 (0.32 vs 0.44). This is **not** a different view of transmission: it follows
  mechanically from the deaths series itself, which is flat-to-slightly-rising rather than declining, so
  its median R_k sits near 1.00 at +1 and the upper band is close by. It is also the lagged echo of the
  case plateau: deaths from the late-November/early-December case cohort are still arriving, in-centre
  mortality is described as high, only 2 of 63 exits on 27 December were recoveries, and post-mortem
  confirmations of community deaths are a growing share of the metric. Non-monotonicity across horizons
  is permitted and does occur (deaths reacceleration 0.41, 0.41, 0.40, 0.40; cases plateau 0.18 at +1
  then 0.13/0.10/0.08).
- **Reporting artefacts can move the regime, as the spec notes.** The single largest determinant of the
  +1 case classification is whether the 12-26/12-27 hole backfills inside the bridge. If it did not, the
  +1 count would land near 460–480 and the classification would flip from continued_trend/plateau to
  peak_decline. That scenario is inside my distribution (P(N₁ < 458.6) = 0.114 ≈ the peak_decline mass),
  which is why peak_decline at +1 is 0.11 rather than ~0.03.

## 8. Deliverable 3.3 — Spillover (`forecasts/all/spread/2026-12-29.csv`, 80 rows)

### 8.1 Neighbour set and what is excluded
The nine land-border neighbours of DR Congo: **Angola, Burundi, Central African Republic, Republic of
the Congo, Rwanda, South Sudan, Tanzania, Uganda, Zambia**, plus the synthetic `ANY_NEIGHBOUR` row.

Countries that have reported BDBV in this outbreak but are **not** neighbours are excluded by the spec:
**Kenya** (9 confirmed cases, 2 deaths, Nairobi, imported 3 October via Kampala, last confirmed case
19 October; declared over on 23 December after a 42-day countdown), **Nigeria** (1 case, 20 October,
silent), **France** (1 case, 24 June, ended), and the medical-evacuation receiving countries
**Germany, Switzerland, United Kingdom**. They are not scored, but the Kenya chain is used as evidence
below: one imported case produced eight secondary infections, all among already-quarantined contacts.

### 8.2 Event definitions as applied
- `imported_case` — ≥1 **new** officially confirmed BDBV case of any origin reported in that country
  after the information cutoff (2026-12-29T06:16Z) and by `horizon_date`. The "new" is binding for
  Uganda: its 20 cases of May–June 2026 do **not** count; a fresh confirmation is required.
- `local_transmission` — ≥1 confirmed case acquired within the country in the same window.

### 8.3 Hazard model and the time axis
Each neighbour is given a constant weekly hazard λ_i of a first new confirmed case, and
`P_i(+k) = 1 − exp(−λ_i · t_k)` with t measured **from the cutoff**, not from the anchor:
t₁ = 5 d = 0.714 wk, t₂ = 12 d = 1.714 wk, t₃ = 19 d = 2.714 wk, t₄ = 26 d = 3.714 wk.
A constant hazard is the right choice here because the Numbers forecast is a plateau, not growth
(§6.2), and the turning-point distribution is near-symmetric between further decline and rebound
(§7.3) — there is no basis for an escalating exportation pressure inside four weeks.

### 8.4 Setting λ per neighbour

| neighbour | facing DRC provinces and their status at the anchor | corridor evidence | λ (per week) |
|---|---|---|---|
| **Uganda** | Ituri (active 12-27) and North Kivu (active 12-27) — the two provinces carrying 85.9 % of new cases | all seven measured points of entry are DRC→Uganda, 4 357 passengers/day: Kamango/Busunga 1 308, Mutwanga/Mpondwe 1 047, Mahagi/Goli 593, Aru/Vurra 566, Ariwara/Odramacaku 448, Boga/Ntoroko 264, Binza/Busanza 131. Mutwanga (11 recent new cases) and Beni/Kamango (17) are the two busiest crossings *and* the two busiest hotspots. Precedent: 15 imported cases May–June, including a truck driver on the DRC–Uganda route; the Kenya index case transited Kampala undetected in October | **0.090** |
| **South Sudan** | Haut-Uélé (active 12-27) and Ituri's Aru/Ariwara axis (confirmed case and post-mortem-confirmed death 19 December) | no measured corridor; Aru/Ariwara and the Aba–Faradje axis are the land routes. Weaker detection in-country lowers the probability of a *reported* case | **0.045** |
| **Rwanda** | North Kivu, but the active zones (Beni, Mutwanga, Oicha, Musienene, Mabalako) are in the north; Goma is the crossing | Lubero-territory zones (Kayna, Kibirizi, Alimbongo, Biena, Manguredjipa) appear in the spread record, i.e. the southern edge of transmission. Reuters reports rebel-run response data recording ~4× the cases the national tally shows for those areas (44 vs 11 cases; 44 cases/24 deaths against 11/7), so chains may sit closer to Goma than published figures imply | **0.022** |
| **Central African Republic** | Bas-Uélé (last confirmed 10-09) and Nord-Ubangi (last confirmed 11-10, past its 42-day countdown on 22–23 December) — both now quiet | residual risk only: INSP reports bodies arriving in Nord-Ubangi unalerted from Bas-Uélé and Tshopo, and PALM/UNICEF withdrawing from Nord-Ubangi as the caseload falls | **0.012** |
| **Republic of the Congo** | faces Équateur/Kinshasa, no cases there | the Congo-River corridor from Kisangani is now an explicit NGO watchlist concern and a US$28 m Kinshasa preparedness plan exists; Kisangani imposed boarding health clearance on 24 December, extended to river ports. But any river-borne seeding reaches Kinshasa long before it reaches Brazzaville as a *confirmed* case | **0.010** |
| **Burundi** | via Uvira/South Kivu, where the outbreak ended on 29 May 2026 | no active transmission facing the border | **0.009** |
| **Tanzania** | Lake Tanganyika / Kalemie (Tanganyika province) — no cases | long lake crossing, no transmission at the origin | **0.004** |
| **Zambia** | Haut-Katanga / Haut-Lomami — no cases | no transmission at the origin | **0.003** |
| **Angola** | Kongo-Central / Kwango / Lunda border — no cases | farthest from all four active provinces | **0.0025** |

**Direction of change from the 2026-12-22 run, and why.** Uganda cut from an implied λ ≈ 0.17 to 0.090:
despite the largest corridor in the region and a DRC epidemic running at ~430 confirmed cases a week,
Uganda has recorded no confirmed case since 21 June — about 27 weeks of observed zero, which is strong
evidence that the border closure, the Bwera/Arua laboratory posture, the 21-day quarantine for arrivals
and Uganda's criminalisation of irregular crossing are holding. Offsetting that, and the reason λ is not
cut further, is the collapse of DRC-side screening at Beni and Oicha from about 25 December. South Sudan
cut from ≈ 0.07 to 0.045 and **CAR cut hardest** (≈ 0.056 → 0.012) because its two facing provinces have
now both gone quiet — Nord-Ubangi passed day 42 of its countdown during the week. Rwanda held roughly
flat, with the rebel-held-area data divergence as the new upward consideration.

### 8.5 Worked probabilities (imported_case)
`P = 1 − exp(−λ t)`; e.g. Uganda +3: `1 − exp(−0.090 × 2.714) = 1 − exp(−0.2443) = 1 − 0.7833 = 0.217`.
South Sudan +4: `1 − exp(−0.045 × 3.714) = 1 − exp(−0.1671) = 0.154`.
CAR +2: `1 − exp(−0.012 × 1.714) = 1 − exp(−0.02057) = 0.020`.
Angola +1: `1 − exp(−0.0025 × 0.714) = 1 − exp(−0.001784) = 0.002`.

| neighbour | +1 | +2 | +3 | +4 |
|---|---|---|---|---|
| Uganda | 0.062 | 0.143 | 0.217 | 0.284 |
| South Sudan | 0.032 | 0.074 | 0.115 | 0.154 |
| Rwanda | 0.016 | 0.037 | 0.058 | 0.078 |
| Central African Republic | 0.009 | 0.020 | 0.032 | 0.044 |
| Republic of the Congo | 0.007 | 0.017 | 0.027 | 0.036 |
| Burundi | 0.006 | 0.015 | 0.024 | 0.033 |
| Tanzania | 0.003 | 0.007 | 0.011 | 0.015 |
| Zambia | 0.002 | 0.005 | 0.008 | 0.011 |
| Angola | 0.002 | 0.004 | 0.007 | 0.009 |

### 8.6 local_transmission
`local_i(+k) = imported_i(+k) × f_k`, where f_k is the probability that, conditional on at least one
importation having been confirmed by the horizon, at least one **locally acquired** case is also
confirmed by the same date. f rises with k because onward transmission needs roughly a serial interval
plus a confirmation delay, so an importation confirmed near the horizon cannot yet have produced a
reported secondary case.

- Strong-detection / strong-containment neighbours (**Uganda, Rwanda, Tanzania**):
  f = **0.03, 0.08, 0.14, 0.19**. Evidence: Uganda's own 2026 episode produced 5 local cases from 15
  importations and was closed out at 42 days; Uganda's cross-border tracing of the Kenyan index case
  closed with no secondary infections; Kenya traced all 135 contacts with none lost to follow-up.
- Weaker-capacity neighbours (**South Sudan, CAR, Republic of the Congo, Burundi, Zambia, Angola**):
  f = **0.04, 0.10, 0.17, 0.23**. Higher onward-transmission risk, partly offset by lower probability
  that a locally-acquired case is *confirmed and reported* inside the window.

Worked: Uganda +4 local = 0.284 × 0.19 = **0.054**; South Sudan +3 local = 0.115 × 0.17 = **0.020**;
Rwanda +4 = 0.078 × 0.19 = **0.015**; CAR +4 = 0.044 × 0.23 = **0.010**; Angola +1 = 0.002 × 0.04 =
0.00008 → **0.000** at three decimals.

Note the counterweight that keeps these low even where f is high: Kenya's eight secondary cases all
occurred among contacts who were **already in quarantine** when they developed symptoms, which is the
modal outcome when an importation is detected at all.

### 8.7 `ANY_NEIGHBOUR` and the dependence assumption
Importations into different neighbours share a common driver — the size of the DRC epidemic, the state
of DRC-side exit screening, and festive-season movement — so the events are **positively dependent**.
Positive dependence *reduces* P(at least one) below the independence value. I therefore take

`ANY = max_i p_i + 0.85 × (1 − Π_i(1 − p_i) − max_i p_i)`,

i.e. a 15 % shrinkage from the independence value toward the largest single probability. The 0.85 is a
judgement call; it is the only free parameter here and it is applied identically at all four horizons and
to both events, so the ANY series inherits the monotonicity of its inputs.

**imported_case, +4.** Π(1−p) = 0.716 × 0.846 × 0.922 × 0.956 × 0.964 × 0.967 × 0.985 × 0.989 × 0.991.
Stepwise: 0.60574 → 0.55849 → 0.53392 → 0.51470 → 0.49771 → 0.49024 → 0.48485 → 0.48049.
Independence value = 1 − 0.48049 = 0.5195; max = 0.284.
ANY = 0.284 + 0.85 × (0.5195 − 0.284) = 0.284 + 0.85 × 0.2355 = 0.284 + 0.2002 = **0.484**.
Same arithmetic gives **0.122, 0.265, 0.386** at +1, +2, +3 (independence values 0.132, 0.286, 0.415).

**local_transmission.** Using the unrounded per-country products: sums 0.0048 / 0.0275 / 0.0763 / 0.1376,
independence 0.0047 / 0.0271 / 0.0735 / 0.1326, maxima 0.0019 / 0.0114 / 0.0304 / 0.0540, giving
ANY = **0.004, 0.025, 0.067, 0.121**.

**Bounds check** (`max_i p_i ≤ ANY ≤ min(1, Σ_i p_i)`):
imported +4: 0.284 ≤ 0.484 ≤ 0.664 ✓ (and +1 0.062 ≤ 0.122 ≤ 0.139; +2 0.143 ≤ 0.265 ≤ 0.301;
+3 0.217 ≤ 0.386 ≤ 0.459). local +4: 0.054 ≤ 0.121 ≤ 0.138 ✓.
`local ≤ imported` holds for every country and horizon, and for ANY (0.004 ≤ 0.122, 0.025 ≤ 0.265,
0.067 ≤ 0.386, 0.121 ≤ 0.484). All series non-decreasing across +1..+4. 80 rows.

### 8.8 How the DRC trajectory near each border enters the numbers
This is the explicit Spillover ↔ Numbers/Turning-points link:
- The Numbers median is a **plateau at ~430 cases/week**, so exportation pressure is treated as constant,
  which is why λ is constant and the cumulative curves are concave rather than convex.
- The turning-point distribution puts 0.37 on reacceleration at +3/+4 for cases. Had I let λ track that
  upside, Uganda's +4 would rise by roughly a fifth; I did not, because a reacceleration beginning at +3
  would not change the *number of confirmed exportations* within the same four weeks — the transmission
  increase and the border-crossing-plus-confirmation delay both sit beyond the horizon. The possibility
  is instead noted as the main reason these probabilities would be revised up next week.
- The province-level read is what separates the neighbours: Uganda and South Sudan face provinces that
  were still confirming cases on 2026-12-27; CAR, Republic of the Congo, Burundi, Tanzania, Zambia and
  Angola face provinces with no active transmission. That single fact explains most of the ten-to-one
  spread between Uganda and Angola, with corridor volume explaining the rest.

### 8.9 Spillover drivers I could not assess
(i) No post-June-2026 mobility data exist in the mirror, so festive-season cross-border movement is
unmeasured. (ii) Passenger volumes exist only for the Uganda border; every other neighbour's corridor
weight is a qualitative judgement. (iii) No in-repo data on current entry screening *inside* the
neighbour countries except Uganda (Bwera/Arua laboratories, 21-day supervised quarantine for pupils
arriving from DRC, criminalisation of irregular crossing), so differences in neighbours' detection
capacity are modelled crudely through the two f-schedules. (iv) The size of the Kisanga-island cluster
is unpublished, so its contribution to Congo-River-corridor risk is unquantified. (v) Rebel-held
territory in North Kivu runs a parallel surveillance system whose data are not public and are reported
to be ~4× the national figures for the same areas; the true distance between active chains and the
Rwandan border is therefore uncertain.

## 9. Deliverable 3.4 — Underreporting nowcast (`forecasts/all/underreporting/2026-12-29.csv`, 6 rows)

Present-state quantity, keyed to `anchor_date` 2026-12-25, no horizons. It is the share of **true** cases
(by symptom onset) and deaths (by date of death) up to the anchor that is **never** reported as confirmed.
Reports still pending belong to deliverable 3.5, not here.

### 9.1 Signals triangulated — cases

| signal | reading | direction |
|---|---|---|
| Agency statements on the reported-vs-true gap | WHO DG (July): actual cases "more than double" official; WHO via wire (July): true scale **2–4×**; Africa CDC (Yap Boum, August): **only 30–40 % of cases detected**, i.e. ~3×; Africa CDC restated **~3×** in September; a clinician quoted in late October suggested 3–4×, flagged by the publisher as unverified | reporting rate 0.25–0.50, centre ≈ 0.33 |
| Parallel surveillance in rebel-held North Kivu | rebel-run response recorded **44 cases and 24 deaths** against **11 cases and 7 deaths** in the national figures for the same areas; the higher figures appear in a 13 December situation report, two WHO staff validated them, and they were still absent from national statistics ~3 weeks later | ≈ 4× in those zones; small absolute volume, so it pulls the national rate down only a little |
| Care-seeking | IRC household survey, 334 households in five Beni health areas, fieldwork 18–26 November: **44.7 % had delayed or avoided care out of fear of Ebola** (53.8 % in Ngongolio); only **14.4 %** would call the official alert number; 51.5 % would self-present without calling; 58.0 % avoid places or routes because of insecurity. Non-probability, unweighted sample | strongly down |
| Suspected cases never tested | Tshopo: **10 of 35** suspects sampled on 22 December (29 %), **6 of 24** on 16 December, 8 of 31 on 13 December (26 %); **87 % of Tshopo's validated alerts are not isolated** (24 December). Bas-Uélé: 13 of 26 samples non-conforming on 21 December, 6 of 20 haemolysed on 25 December, 2 of 5 non-conforming on 27 December, so suspected cases repeatedly "end the day without a laboratory status" | down |
| Surveillance footprint | Haut-Uélé has reported from only **3 of its 13 laboratories (23.1 %)** every day from 21 to 27 December; Sud-Ubangi has only **46.6 %** of its points of entry and control activated; Ituri community-engagement reporting covers 11 of 28 health zones (39 %) | down |
| Detection failure, concrete | **Kisanga island, Kisangani**: more than 30 community deaths from late November before Ebola was confirmed on **26 December**; four to five community deaths a day reported by residents in the preceding week; teams met fierce opposition; no case figure released, and the provincial series still showed no new confirmed case on 27 December | down |
| Counterweights | Ituri tested **all** samples received with none pending on 16, 17, 18, 19, 22, 24 and 25 December and ran 15/15 laboratories on 20 November; national throughput is several hundred samples a day with 16–19 % positivity on new samples in the hotspots; Ituri carried 722–746 community alerts a day, 185–370 of them deaths; 40 of 40 suspected-case transfers supported on 22 December; free care launched across 14 of Ituri's 36 health zones | up |

**Resulting distribution.** Median reporting rate **0.330** (factor 3.03), two-piece lognormal on the
rate with σ_lo = 0.30, σ_hi = 0.25 (the upper side is tighter because the rate is bounded by 1 and
because no source argues for detection much above 50 %).
Worked: lo90 = 0.330 × exp(−1.645 × 0.30) = 0.330 × 0.61041 = **0.201**;
hi90 = 0.330 × exp(1.645 × 0.25) = 0.330 × 1.50867 = **0.498**;
median−lo50 = 0.330 × exp(−0.674 × 0.30) = 0.330 × 0.81693 = **0.270**.
This is a touch below last week's 0.335, the shift driven by the Kisanga-island detection failure and
the confirmed parallel-surveillance divergence.

### 9.2 Signals triangulated — deaths

| signal | reading | direction |
|---|---|---|
| Observed vs expected CFR | reported cumulative CFR among confirmed = 7 066/14 001 = **50.5 %**; provincial CFRs reported through the outbreak run 53–59 % in North Kivu. A true BDBV CFR in this setting plausibly sits near 30 % — see the coherence check in §9.4. A reported CFR far above the plausible true CFR means **deaths are ascertained much better than cases**, which is the central evidence here | rate well above the case rate |
| Community-death share | about **six in ten** confirmed deaths occur outside treatment centres (WHO DG to the Security Council, 9 December; repeated 20–21 December). Crucially these are **confirmed** deaths, i.e. community deaths *are* being captured by post-mortem swabbing. A single-day national bulletin for 9 December gave 35 of 50 confirmed deaths in the community (70 %); Mandima health zone estimates >300 of its 511 deaths in the community (≈ 59 %) | partly up (ascertainment machinery works), partly down (these are the deaths most at risk of being missed) |
| Post-mortem swabbing failures | Tshopo: only **5 of 14** post-mortem swabs carried out on 22 December because of family refusals; Ituri points of entry on 24 December: of six alerts, one lifeless body intercepted and **none swabbed**; a burial team refused to deploy at Banase/Zunguluka for insecurity; bodies arrive in Nord-Ubangi **unalerted** from Bas-Uélé and Tshopo | down |
| Independent mortality measurement | Reuters satellite analysis of new graves: Bunia excess deaths **>1 000 in early November against an official Bunia Ebola toll of 707** (≈ 50 % above); Mongbwalu excess at the largest cemetery alone 25 % above the official toll of 350+, with several hundred further graves identified across seven other cemeteries. Caveats as reported: not all excess deaths are Ebola, some are indirect, the Bunia estimate excludes smaller sites, and the health ministry did not comment | down; implies roughly rate ≈ 0.5–0.65 in the epicentre if most excess were Ebola |
| Unverified community claims | >20 community deaths in one Kisangani health area (14 December); Beni teachers' union reporting 125+ pupil and ~10 teacher deaths; citizen movements claiming ~200 teacher/pupil deaths in 14 days — none officially confirmed or rebutted | down, but low weight (unverified) |
| Capacity signals | Beni general referral hospital morgue holding 98 bodies against 26 places, requiring national support to decongest; North Kivu recording only 2 recoveries among 63 exits on 27 December | these deaths are *inside* the system and are counted |

**Resulting distribution.** Median reporting rate **0.540** (factor 1.85), σ_lo = 0.22, σ_hi = 0.17.
Worked: lo90 = 0.540 × exp(−1.645 × 0.22) = 0.540 × 0.69629 = **0.376**;
hi90 = 0.540 × exp(1.645 × 0.17) = 0.540 × 1.32268 = **0.714**.
Slightly below last week's 0.550, for the same two reasons as the case rate plus the Tshopo
post-mortem-refusal figures.

### 9.3 Coherent transforms
`underreporting_rate = 1 − reporting_rate` and `underreporting_factor = 1/reporting_rate` are **monotone
transforms applied quantile by quantile with the bounds swapped**, exactly as the spec requires:
- cases: `underreporting_rate` lo90 = 1 − 0.498 = **0.502**; hi90 = 1 − 0.201 = **0.799**;
  median = 1 − 0.330 = **0.670**. `underreporting_factor` lo90 = 1/0.498 = **2.01**;
  hi90 = 1/0.201 = **4.98**; median = 1/0.330 = **3.03**.
- deaths: `underreporting_rate` lo90 = 1 − 0.714 = **0.286**; hi90 = 1 − 0.376 = **0.624**;
  median **0.460**. `underreporting_factor` lo90 = 1/0.714 = **1.40**; hi90 = 1/0.376 = **2.66**;
  median **1.85**.
Medians map to medians; every row ascends lo90 → hi90. 6 rows.

### 9.4 Coherence check on the implied true CFR
True cases ≈ 14 001/0.330 = **42 400**; true deaths ≈ 7 066/0.540 = **13 090**;
implied true CFR = 13 090/42 400 = **30.9 %**. That is a plausible BDBV case-fatality in a setting with
late presentation and constrained care, and it is far below the reported 50.5 % precisely because cases
are missed at roughly 1.6× the rate of deaths (3.03 vs 1.85). This check is what pins the *relative*
position of the two rates; the absolute level is pinned by the agency 2–4×/30–40 % statements.

### 9.5 What I could not assess
No in-repo serosurvey, capture-recapture study or death-registration denominator. The Reuters cemetery
work covers two Ituri localities only and cannot be extrapolated to North Kivu, Tshopo or Haut-Uélé.
No source states a denominator or period for the "six in ten community deaths" figure, so it cannot be
read as a trend. Contact-follow-up completeness is reported patchily (Mutwanga 57.2 % on 21 December)
and no national series exists in this repository, so the contact-tracing gap enters qualitatively only.

## 10. Deliverable 3.5 — Late reporting (`forecasts/all/future_underreporting/2026-12-29.csv`, 18 rows)

Cohort: cases by symptom onset, and deaths by date of death, occurring in the **7 days ending
2026-12-27**, restricted to those that will *eventually* be reported as confirmed. Never-reported
cases and deaths are in 3.4 and are excluded here by construction.

### 10.1 Right-truncation magnitude at the cutoff
Only 2–9 days have elapsed since each day of the cohort week. The pathway to a confirmed report is
onset → alert/care-seeking → sampling → analysis → entry into the national count. Three in-repo signals
size the truncation:
1. **The series itself is visibly truncated**: the confirmed-count columns for 2026-12-26 and 2026-12-27
   are blank, i.e. the last two days of the cohort week contribute **zero** confirmed reports so far.
2. **Care-seeking delay is long and the alert channel is bypassed**: 44.7 % of Beni households delayed or
   avoided care, only 14.4 % would call the alert number; Mambasa civil society reports residents still
   hide the sick and patients reach treatment centres late; 87 % of Tshopo's validated alerts are not
   isolated.
3. **Laboratory catch-up is fast where it matters but uneven elsewhere**: Ituri analysed all samples with
   none pending on 22, 24 and 25 December; North Kivu carried 26 pending on 23 December and 38 on
   24 December, then cleared to 2 on 25 December; Bas-Uélé and Haut-Uélé drag (23.1 % of Haut-Uélé
   laboratories reporting; Bas-Uélé carrying samples over repeatedly).

Reading these together: the hotspot laboratories recover within days, so the delay distribution is
**front-loaded** — about half the deficit arrives in the first week — but with a thin tail from the
weak-laboratory provinces and from the holiday staffing trough. The previous run put
`unreported_this_week` at 0.410 (cases) / 0.520 (deaths) for the week ending 12-20; this week the
end-of-week hole is objectively larger (two wholly unpopulated days rather than a partial dip), so I
raise it to **0.440 / 0.550**.

### 10.2 Metric differences
Deaths are more truncated than cases at the same age of cohort, for reasons visible in the records:
about six in ten confirmed deaths occur in the community and require a **post-mortem swab**, which adds
a step and is being refused (5 of 14 attempted in Tshopo on 22 December; none of the intercepted body
swabbed at Ituri points of entry on 24 December); the Beni morgue is saturated, so bodies are held
before safe burial; and deaths among already-confirmed cases are only recorded once the facility
reports. Against that, deaths inside treatment centres are reported promptly. Net: a larger initial
deficit (0.550 vs 0.440) and a slightly slower tail.

### 10.3 Scenario-level identities and the medians
On **every** scenario the two identities hold exactly:
`unreported_this_week = Σ_k late_report_+k + still_unreported_+4` and
`still_unreported_+k = unreported_this_week − Σ_{j≤k} late_report_+j`.
The medians below satisfy them exactly; after the quantiles are formed by scaling each quantity
separately, the identities hold only approximately away from the median, which is expected and is why
the spec only requires them on the scenarios.

**Cases** (U = 0.440): late +1 **0.215**, +2 **0.105**, +3 **0.055**, +4 **0.030**, never-in-4-weeks
**0.035**. Sum = 0.215 + 0.105 + 0.055 + 0.030 + 0.035 = 0.440 ✓.
still_unreported: +1 = 0.440 − 0.215 = **0.225**; +2 = 0.225 − 0.105 = **0.120**;
+3 = 0.120 − 0.055 = **0.065**; +4 = 0.065 − 0.030 = **0.035** ✓.
So 49 % of the deficit clears in week 1, 73 % by week 2, 85 % by week 3, 92 % by week 4.

**Deaths** (U = 0.550): late +1 **0.250**, +2 **0.130**, +3 **0.072**, +4 **0.040**, residual **0.058**.
Sum = 0.550 ✓. still_unreported: **0.300, 0.170, 0.098, 0.058** ✓.
45 % clears in week 1, 69 % by week 2, 82 % by week 3, 89 % by week 4 — the slower tail described above.

### 10.4 Quantiles
Each quantity is given its own two-piece lognormal around its median, with σ growing as the quantity
shrinks (small residual fractions are proportionally more uncertain):

| quantity | cases σ_lo/σ_hi | deaths σ_lo/σ_hi |
|---|---|---|
| unreported_this_week | 0.18 / 0.17 | 0.17 / 0.14 |
| late_report +1 / +2 / +3 / +4 | 0.21/0.20, 0.24/0.23, 0.27/0.26, 0.30/0.29 | 0.20/0.19, 0.23/0.22, 0.26/0.25, 0.29/0.28 |
| still_unreported +1 / +2 / +3 / +4 | 0.22/0.21, 0.25/0.24, 0.28/0.27, 0.31/0.30 | 0.20/0.19, 0.23/0.22, 0.26/0.25, 0.29/0.28 |

Worked: cases `unreported_this_week` lo90 = 0.440 × exp(−1.645 × 0.18) = 0.440 × 0.74370 = **0.327**;
hi90 = 0.440 × exp(1.645 × 0.17) = 0.440 × 1.32268 = **0.582**.
Cases `still_unreported_+2` hi50 = 0.120 × exp(0.674 × 0.24) = 0.120 × 1.17558 = **0.141**.
Deaths `late_report_+1` lo90 = 0.250 × exp(−1.645 × 0.20) = 0.250 × 0.71963 = **0.180**.

Because every quantity is scaled by z-values from the same table, `still_unreported` is **non-increasing
in k at every quantile level** (cases lo90 0.157 > 0.080 > 0.041 > 0.021; cases hi90
0.318 > 0.178 > 0.101 > 0.057; deaths lo90 0.216 > 0.116 > 0.064 > 0.036; deaths hi90
0.410 > 0.244 > 0.148 > 0.092) and is **≤ `unreported_this_week`** at every level (cases hi90
0.318 ≤ 0.582; deaths hi90 0.410 ≤ 0.692). All fractions lie in [0, 1]. 18 rows (9 per metric).

### 10.5 Signals I could not assess
No line list, no onset-to-report or death-to-report delay distribution, and no historical revision
history for this series exist in the repository, so the delay *shape* is inferred from laboratory
pending-sample counts and from the structure of the truncation rather than estimated. I could not
separate the share of the deficit attributable to the holiday calendar from the share attributable to
the Beni/Oicha screening withdrawal. The size of the Kisanga-island cohort is unpublished, so whether
its confirmations will land as a lump inside +1/+2 or spread further is unknown — this is the single
largest source of uncertainty in the upper tail of `late_report_fraction` at +1 and +2.

## 11. Cross-deliverable coherence — final statement

1. **Numbers ↔ turning points.** Identical (m_k, σ_lo, σ_hi) triples generate the 16 Numbers rows and the
   40 turning-point rows; the probabilities are band integrals of that distribution, not judgements
   layered on top. A reader can reconstruct any turning-point probability from the Numbers medians and
   the σ table in §6.3 using the thresholds in §7.1.
2. **Numbers ↔ underreporting.** Ascertainment is assumed **stable** across the window, so no drift term
   enters the Numbers medians; the uncertainty about whether detection degrades (screening withdrawal,
   holiday staffing) or improves (Kisangani investigation, post-mortem machinery) is carried as the
   asymmetry σ_hi > σ_lo. The reported death/case relationship is held at 0.60 of weekly new deaths to
   weekly new cases — higher than a common-ascertainment value would give — precisely because the
   underreporting deliverable says deaths are ascertained at 0.540 against 0.330 for cases.
3. **Late reporting ↔ underreporting.** They partition the missing reports: 3.4 is what never arrives,
   3.5 is the delay among what does. Implied share of the cohort's true cases on the books:
   0.256 → 0.290 → 0.309 → 0.318 (ceiling 0.330); for deaths 0.378 → 0.448 → 0.487 → 0.509
   (ceiling 0.540). Both converge from below without crossing their ceiling. Plausible.
4. **Late reporting ↔ numbers.** The same backlog is priced in both. The 0.215 of the cases cohort that
   arrives during the week ending 2027-01-03 is inside the +1 bridging interval and is the reason the +1
   median (58.9 cases/day over nine days) sits only ~5 % below the observed 62.1/day despite two
   unpopulated days. The recent "dip" in the series is read as truncation, not as transmission — and the
   alternative reading is explicitly priced as the +1 peak_decline mass (0.11).
5. **Spillover ↔ the rest.** Same anchor, same hotspot read. Constant per-week hazards, justified by the
   plateau trajectory in 3.1 and the near-symmetric regime distribution in 3.2. Uganda dominates because
   it faces the two provinces that were still confirming cases on 2026-12-27 and carries all seven
   measured corridors; CAR and Republic of the Congo were cut hardest because their facing provinces
   have gone quiet.

**One-paragraph story.** At the anchor of 25 December 2026 the DRC outbreak stands at 14 001 confirmed
cases and 7 066 confirmed deaths, with reported new cases on a plateau near 430–435 a week after a mild
autumn decline, and confirmed deaths flat-to-slightly-rising near 255 a week. I forecast a reported
plateau drifting down about 2 % a week, with the +1 window distorted by a two-day reporting hole that I
expect to backfill; the regime probabilities that fall out of that same distribution are genuinely
bimodal at three and four weeks, with roughly a third of the mass on a decisive decline and roughly
0.37–0.40 on rebound driven by festive gatherings, abandoned screening posts at Beni and Oicha, and a
month-long undetected urban cluster on Kisanga island. About two-thirds of true cases and a little under
half of true deaths are never confirmed, and about 44 % of the current week's eventual case reports and
55 % of its death reports have yet to arrive, roughly half of each landing within the following week.
Cross-border risk remains concentrated on Uganda (0.284 for a new confirmed importation by 24 January)
and, at half that level, South Sudan, with a 0.484 chance that at least one neighbour reports one.
