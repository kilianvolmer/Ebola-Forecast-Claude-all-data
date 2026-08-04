# Four-week numbers forecast — 2026 Bundibugyo (BDBV) outbreak, DR Congo (+ Uganda, closed)

**forecast_date:** 2026-08-04 (from run context; no clock available)
**Output:** `/home/user/Ebola-Forecast-Claude-all-data/forecasts/numbers/2026-08-04.csv`
**Prior companion:** `reasoning/2026-07-28_numbers-forecast.md` / `forecasts/numbers/2026-07-28.csv`
— used as a prior and scored below (§2), not copied.

**Basis:** reported **laboratory-confirmed** cases and **confirmed** deaths only. Suspected/probable
cases and probable deaths are excluded (WHO carries Uganda as 21 cases / 3 deaths including one
probable; I forecast the confirmed 20 / 2, consistent with Africa CDC and the Uganda MoH dashboard).
`national_cumulative_suspected_deaths` stops at 2026-07-11 in the repo, so a suspected-series
forecast is not defensible.

---

## 1. Sources actually read this run

| File | What I took from it |
|---|---|
| `data/processed/DRC_numerical_data_daily.csv` | DRC daily cumulative confirmed cases/deaths/recoveries, 2026-05-14 → **2026-08-02** (the anchor series) |
| `data/processed/DRC_numerical_data_daily_metadata.json` | Provenance (INSP sitreps via INRB-UMIE/BDBV2026-Data); GitHub CSVs end 2026-08-01 (3748 / 1657); the 2026-08-02 row is an INSP-website fallback from **SitRep N°080** (3802 / 1707 / 727 recovered); gap-fallback rows for 12, 14, 21, 24 July |
| `data/processed/uganda/numerical_data_uganda_cases.csv` | Uganda daily new/cumulative confirmed cases, 2026-05-15 → **2026-07-28**; 0 new on all 37 days from 22 June to 28 July |
| `data/processed/uganda/numerical_data_uganda_numerical_values.csv` | Uganda snapshots 2026-07-21 and 2026-07-28, **byte-identical**: 20 confirmed cases, 2 deaths, 18 recoveries, 0 current admissions, 0 active contacts, 821/831 contacts completed 21-day follow-up, 2,482 tested, 5,465 travellers screened, 604 alerts / 594 verified |
| `data/processed/uganda/numerical_data_uganda_metadata.json` | `dashboard_as_of_date 2026-07-28`, "Updated 7 days ago", series end 2026-07-28, latest cumulative 20 |
| `data/spread-summaries/spread_summary.json` | Day-by-day INSP/WHO/Africa CDC narrative to **2 August**; per-day provincial new-case splits; WHO SitRep 11 (data as of 26 July) with the retrospective-reconciliation quantum; Uganda record now `status: "ended"` |
| `data/npi-summaries/npi_summary.json` | **Daily provincial samples-documented and positives, 12 July → 2 August** (the ascertainment check), with new-confirmation-vs-re-sample splits from 31 July; laboratory decentralisation timeline (2 sites → 19 units); **bed capacity and occupancy to 2 August** |
| `data/web_research/effectiveness_summary.json` | Contact tracing `not_working` (follow-up of listed contacts 82% mid-July → **78.3%** on 28 July); WHO X post of 1 August ("largest ever in DRC… week to 30 July highest weekly total so far with **567 cases and 296 deaths**… substantial scale-up needed"); responder-pay episode (payment started 29 July, risk premium halved US$25→12, **Mongbwalu strike/ultimatum 3 August**); 63% of confirmed deaths in the previous two weeks outside treatment centres; US-aid funding shortfalls |
| `data/web_research/other_findings_summary.json` | WHO true burden 2–4× reported; WHO-sourced vs government-sourced cumulative discrepancy for 30 July (3,605/1,587 vs 3,442/1,521); Africa CDC attributing part of the late-July death jump to backlog |
| `data/web_research/acceptance_summary.json` | New resistance wave in **North Kivu** 30 July–1 August (Butembo coffin-opening, Beni ambulance stoned, Crinovic hospital and Zawadi health post burned); pregnant women avoiding facilities (AP, 3–4 August) |
| `data/web_research/flexible_summary.json` | Genomic doubling time 11.7 d (95% HPD 6.8–17.5) with possible deceleration; US CDC R0 2.51 (IQI 2.27–2.82) and the 22 Aug 2026 scenario spreads; WHO stochastic SEIRD 12-week scenarios + Uganda 12-week importation probability 94.2%; "detection ceiling" preprint; **BDBV historical CFR band 25–51%**; WHO DON614 (1 Aug): next IHR Emergency Committee 18 August, WHO monitoring Uganda 42 days from its 28 July end declaration |
| `data/context-summaries/context_summary.json` | Late detection, PHEIC 17 May, funeral/wake amplification, mining and cross-border mobility |
| `data/pharma-summaries/pharma_summary.json` | PARTNERS (MBP134 + remdesivir) and EBO-PEP trials; no deployable BDBV vaccine |
| `data/raw/bdbv2026_mobility_data/README_bdbv2026_mobility_data.md` | Dataset inventory and caveats: IDP matrices end 2025-12-22; March Flowminder in/outflow byte-identical (unusable directionally); short-trip rows not origin-specific; only the April-2026 Flowminder matrix and the May-2026 short-trip cohorts overlap the outbreak |
| `data/raw/bdbv2026_mobility_data/data/cross-border-movements/processed/cross_border__poe_passengers__static.csv` | Mean weekly passengers into Uganda by DRC border health zone (Uganda re-importation tail) |
| `data/processed/outdated_INSP_reports.csv` (globbed) | confirms the processed DRC series is the newest INSP material in repo |

**Reconciling disagreeing in-repo sources.** I use INSP (national MoH institute) and WHO over Africa CDC
and news aggregators. Cases reconciled on matching dates:

* **30 July:** WHO-sourced reporting gives 3,605 / 1,587; the DRC government's own communication gives
  3,442 / 1,521 "as of 30 July". The INSP SitRep N°077 value for the *reporting day* 30 July is
  3,605 / 1,587, matching WHO. The 3,442 / 1,521 figure matches the Ministry of Communication X post
  of 30 July explicitly labelled **"as at 28 July"** — i.e. it is a two-day-lagged snapshot, not a
  competing count. I therefore treat 3,442 / 1,521 as the **28 July** value (it fills a missing sitrep
  day, see §4b) and keep INSP/WHO 3,605 / 1,587 for 30 July.
* **2 August:** INSP SitRep N°080 reports 58 new cases and 37 new deaths in 24 h, while the cumulative
  moves 3748→3802 (+54) and 1657→1707 (+50). I use the cumulative series (−4 cases, +13 deaths of
  reconciliation) because it is the quantity being forecast.
* **w/e 26 July:** WHO SitRep 11 gives 839 additional cases and 470 additional deaths since 19 July,
  **of which 272 cases and 174 deaths came from retrospective data reconciliation**. WHO's own X post
  of 1 August states the highest weekly total so far as **567 cases and 296 deaths** = 839−272 and
  470−174. This independently confirms the artifact adjustment used below.

## 2. Scoring the prior (+1 horizon of the 2026-07-28 run)

Prior +1 was 2026-08-02, which is now observed (INSP N°080).

| Quantity | Prior median | Prior lo50–hi50 | Prior lo90–hi90 | **Observed** | Verdict |
|---|---|---|---|---|---|
| DRC cases cumulative | 4,040 | 3,910–4,150 | 3,780–4,340 | **3,802** | inside 90%, below lo50 (near lo90) |
| DRC cases new (8 d) | 840 | 710–950 | 580–1,140 | **602** | inside 90%, below lo50 |
| DRC deaths cumulative | 1,865 | 1,745–1,955 | 1,645–2,110 | **1,707** | inside 90%, below lo50 |
| DRC deaths new (8 d) | 460 | 340–550 | 240–705 | **302** | inside 90%, below lo50 |
| Uganda cases/deaths cum. | 20 / 2 | 20 / 2 | 20–22 / 2–3 | **20 / 2** | median exact |

The prior over-forecast the DRC increment by 840/602 = 1.39× because it carried the observed
1.23–1.38 weekly growth forward at g = 1.18. **The correction this run is to remove the growth term
and centre on a mild decline** (§4d), and to keep the upside tail wider than the downside.

## 3. Frame

* **Weekly reporting week-ending = Sunday. Verified twice.** WHO situation reports are dated "as of"
  31 May, 7/14/21/28 June, 5/12/19/26 July 2026. 2026-01-01 is a Thursday (2024-01-01 Monday; 2024
  leap → 2025-01-01 Wednesday; 2025 = 365 d → 2026-01-01 Thursday). 2 August 2026 is day-of-year
  31+28+31+30+31+30+31+2 = 214; (214−1) mod 7 = 3; Thursday + 3 = **Sunday**. So 26 July and
  2 August are Sundays and the DRC anchor date is itself a week-ending.
* **Horizons** (next four Sunday week-endings on/after 2026-08-04): +1 = 2026-08-09,
  +2 = 2026-08-16, +3 = 2026-08-23, +4 = 2026-08-30.
* **Affected countries with active/ongoing transmission: DRC only.** The spread summary's Uganda
  record is now `status: "ended"`, `last_confirmed_case_date: 2026-06-21`: **Uganda's Ministry of
  Health declared the outbreak over on 28 July 2026** (Africa CDC executive brief No. 71, repeated in
  briefs 74/75/76; Al Jazeera and Xinhua of 28 July; WHO DON614 of 1 August records WHO monitoring
  running 42 days from that declaration). Uganda is therefore *closed*, not merely
  contained-but-not-closed, and strictly falls outside the "active/ongoing transmission" test.
  I nevertheless emit Uganda's 16 rows for continuity with the prior run and because the border risk
  is live — but explicitly as a **closed-episode / reintroduction** forecast (§7): median frozen at
  the historical cumulative, with a non-zero upper tail only.
  Excluded entirely: France and Germany (single exported/medevac cases, no in-country chain);
  South Kivu, Goma and Miti-Murhesa (chains ended, but counted inside the DRC national total);
  Haut-Uélé and Tshopo (real transmission, but INSP still counts their cases under Nia-Nia/Ituri, so
  they are inside the national total and have no independent series).
* **Anchors**
  * **DRC — `anchor_date 2026-08-02`: 3,802 confirmed cases, 1,707 confirmed deaths**
    (INSP SitRep N°080; crude CFR 1707/3802 = **44.90 %**, matching the 44.9 % INSP printed).
    Horizon offsets 7 / 14 / 21 / 28 days — clean weekly steps, unlike last run.
  * **Uganda — `anchor_date 2026-07-28`: 20 confirmed cases, 2 confirmed deaths** (MoH dashboard
    as-of 2026-07-28; Africa CDC briefs to 1 August identical). Caveat: the 21 July and 28 July
    snapshot rows are byte-identical and the dashboard says "Updated 7 days ago", so the true
    information date is ~21 July. Horizon offsets 12 / 19 / 26 / 33 days.
  * `+0` = anchor_date, so cumulative = anchor + running sum of weekly-new by construction.

## 4. DRC — the arithmetic

### 4a. Weekly-new confirmed at Sunday week-endings (from the cumulative series)

| Week ending | Cum. cases | New cases | Cum. deaths | New deaths |
|---|---|---|---|---|
| 2026-05-31 | 321 | 321 | 48 | 48 |
| 2026-06-07 | 550 | 229 | 101 | 53 |
| 2026-06-14 | 808 | 258 | 192 | 91 |
| 2026-06-21 | 1048 | 240 | 267 | 75 |
| 2026-06-28 | 1307 (WHO; no INSP row) | 259 | 377 | 110 |
| 2026-07-05 | 1624 | 317 | 521 | 144 |
| 2026-07-12 | 1963 | 339 | 719 | 198 |
| 2026-07-19 | 2423 | 460 | 967 | 248 |
| 2026-07-26 | 3262 | 839 raw → **567 adj** | 1437 | 470 raw → **296 adj** |
| **2026-08-02** | **3802** | **540** | **1707** | **270** |

Adjustment for w/e 26 July: INSP stated the 22 July jump (cumulative +369 against 97 notified)
"resulted mainly from the integration of the harmonised Ituri and North Kivu provincial databases";
WHO SitRep 11 quantifies the retrospective share as **272 cases / 174 deaths**; 839−272 = 567 and
470−174 = 296, exactly the figures WHO published as the weekly total. Prior artifacts of the same
kind: 28 May backlog clearance (+85), 17 June DHIS2 cleaning, 5 July reallocation of 77 unallocated
cases, 27 July upward harmonisation of +11 North Kivu deaths.

**Weekly case growth ratios:** 1.127, 0.921, 1.079, 1.224, 1.069, 1.357, 1.233, **0.952**.
Last three: 1.357 × 1.233 × 0.952 = 1.5929; ln = 0.4657, /3 = 0.1552, e^0.1552 = **1.168/week**.
Last two: (1.233 × 0.952)^½ = 1.1738^0.5 = **1.083/week**. Last one: **0.952** — the first
week-on-week fall in reported confirmations since the 240-case week ending 21 June.

### 4b. Daily detail inside the last week — a decline *within* the week

Daily new = cumulative differences. 28 July has no INSP sitrep and is filled from the Ministry of
Communication's 30 July post labelled "as at 28 July" (3,442 / 1,521), which slots exactly between
INSP's 27 July (3,360 / 1,487) and 30 July (3,605 / 1,587); 29 July then follows by subtraction
because SitRep N°077 reports 73 new cases on 30 July (3,605 − 3,442 = 163; 163 − 73 = 90). The
sitrep does not give 30 July's new-death count, so 29 and 30 July deaths are only separable as a
two-day block (1,587 − 1,521 = 66).

| Date | New cases | New deaths |
|---|---|---|
| 26 Jul | 3262−3200 = 62 | 1437−1405 = 32 |
| 27 Jul | 3360−3262 = 98 | 1487−1437 = 50 |
| 28 Jul | 3442−3360 = **82** | 1521−1487 = 34 |
| 29 Jul | 163−73 = **90** | 1587−1521 = 66 across 29+30 Jul |
| 30 Jul | 73 | (see above) |
| 31 Jul | 3674−3605 = 69 | 1621−1587 = 34 |
| 1 Aug | 3748−3674 = 74 | 1657−1621 = 36 |
| 2 Aug | 3802−3748 = 54 (58 notified) | 1707−1657 = 50 |

Week total check (cases): 98+82+90+73+69+74+54 = **540** = 3802 − 3262 ✓.
Week total check (deaths): 50+34+66+34+36+50 = **270** = 1707 − 1437 ✓.

First half of the week (27–29 Jul): 98+82+90 = 270 → **90.0/day**.
Second half (30 Jul–2 Aug): 73+69+74+54 = 270 → **67.5/day**. Ratio **0.75** inside one week.

### 4c. Is the fall real, or a testing/reporting artifact? (laboratory check)

Provincial samples documented and positives, from the NPI summary's daily laboratory lines:

**Ituri** (≈89 % of cumulative cases, per INSP 88.9 %):

| Window | Samples | Positives | Samples/day | Positives/day | Positivity |
|---|---|---|---|---|---|
| 20–26 Jul (7 d) | 113+132+221+155+240+224+186 = **1,271** | 42+46+73+51+87+115+53 = **467** | 181.6 | 66.7 | **36.7 %** |
| 30 Jul–2 Aug (4 d) | 241+238+290+210 = **979** | 62+64+67+53 = **246** | 244.8 | 61.5 | **25.1 %** |

Test **volume rose 34.8 %** (181.6 → 244.8/day) while **positivity fell from 36.7 % to 25.1 %** and
absolute positives fell. That is the mirror image of last week's read (flat volume, rising positivity
to 51.3 % on 25 July) and it rules out both a testing-scale-up artifact and the "detection ceiling"
explanation for a plateau: you cannot get falling positivity on rising volume out of a saturated
detection system. From 31 July the sitreps also split re-samples out, so Ituri's *new* confirmations
are directly readable: **52, 53, 49, 39** on 30 Jul–2 Aug = **48.3/day**, against ~66.7 positives/day
a week earlier.

Third independent corroboration: **Ituri Ebola-treatment-centre occupancy 57.0 % on 2 August**
against 821 beds, versus 103.3 % province-wide on 18 June and site-level saturation (CT Bambu 316 %,
CME Rwampara 157 %) through mid-July. National capacity is now 1,050 beds (Ituri 821, North Kivu 141,
Haut-Uélé 68, Tshopo 20).

**Counter-signal — North Kivu is accelerating.**

| Window | Samples | Positives | Positives/day | Positivity |
|---|---|---|---|---|
| 20–26 Jul (7 d) | 126+122+178+120+139+135+113 = **933** | 8+12+18+15+9+7+8 = **77** | 11.0 | **8.3 %** |
| 27 Jul, 30 Jul–2 Aug (5 d) | 100+147+127+153+132 = **659** | 11+15+12+22+18 = **78** | 15.6 | **11.8 %** |

Positives/day ratio 15.6/11.0 = **1.42/week**, with positivity rising — the opposite direction to
Ituri. Lubero (NK) recorded its first confirmed case on 2 August (51 affected health zones, up from
48 a week ago); NK beds are at 131.9 % occupancy; and the acceptance file records a fresh resistance
wave in Butembo/Beni 30 July–1 August (coffin opened at Kyaghala, ambulance stoned in Cité Belge,
Crinovic hospital and Zawadi health post burned). Haut-Uélé adds 1, 0, 6, 4, 3, 1 new confirmations
on 26 Jul–2 Aug (~2.5/day) with **only 1 of 13 planned laboratories operational** — so HU is
ascertainment-limited and will rise mechanically as its six newly received RadiOne machines are
deployed to Wamba, Boma Mangbetu and Rungu.

**Composite read.** Ituri (~89 % of cases) is declining ~25–30 %/week in confirmations on three
independent indicators; North Kivu (~8 %) is rising ~40 %/week from a low base; Haut-Uélé (~2 %) is
rising from near zero with laboratory capacity opening. Summing the last four observed days by
province: Ituri 48.3 + NK 15.6 + HU 2.5 ≈ **66.4/day**, versus the full-week rate of 77.1/day.

### 4d. Central path for cases

I anchor the projected level at **~70 cases/day** — between the trailing-7-day 77.1/day and the
trailing-4-day 67.5/day, leaning to the recent — and then apply a *mild* decline rather than Ituri's
own −25 %/week, for three reasons: (i) the composite includes an accelerating North Kivu and an
ascertainment-expanding Haut-Uélé; (ii) INSP has revised upwards repeatedly (+85 on 28 May, DHIS2 on
17 June, +77 on 5 July, +272 on 22 July, +11 NK deaths on 27 July), so the freshest low days carry
right-truncation/revision risk; (iii) one week of decline in a series with this artifact history is
not enough to extrapolate a steep turn. No turning point is *imposed* — the data now supply one, and
I damp rather than amplify it.

| Week | daily rate | days | increment | implied g |
|---|---|---|---|---|
| +1 (to 09 Aug) | 68.6 | 7 | **480** | 480/540 = 0.889 |
| +2 (to 16 Aug) | 64.3 | 7 | **450** | 0.938 |
| +3 (to 23 Aug) | 60.0 | 7 | **420** | 0.933 |
| +4 (to 30 Aug) | 55.7 | 7 | **390** | 0.929 |

Geometric mean g = (390/540)^(1/4): ln(0.7222) = −0.3254, /4 = −0.0814, e^−0.0814 = **0.922/week**,
i.e. about −8 %/week. Cumulative: **4,282 / 4,732 / 5,152 / 5,542**.

**Benchmark check.** US CDC's branching model (MMWR, 11 June) put 94 % of simulations below 10,000
*true* cases by 22 August under 70 % isolation, and 65 % at ≥20,000 true cases under 20 % isolation.
With WHO's stated 2–4× under-ascertainment, my ~5,150 *reported* at 23 August maps to ~10,000–21,000
true — i.e. between the two CDC scenarios, which is where the operational evidence (78.3 % follow-up
of *listed* contacts, <9 % of expected contacts ever traced, 63 % of deaths outside treatment
centres) puts isolation coverage. The WHO SEIRD central scenario (990 cases at 12 weeks from 8 June)
is already an order of magnitude out and is not used. The genomic doubling time of 11.7 d with
"possible deceleration by early June" is consistent with a decelerating reported curve.

### 4e. Deaths and CFR

Same-week new deaths / new cases:

| Week ending | New deaths | New cases | Ratio |
|---|---|---|---|
| 06-28 | 110 | 259 | 0.425 |
| 07-05 | 144 | 317 | 0.454 |
| 07-12 | 198 | 339 | 0.584 |
| 07-19 | 248 | 460 | 0.539 |
| 07-26 (adj) | 296 | 567 | 0.522 |
| **08-02** | **270** | **540** | **0.500** |

Mean of last four = (0.584+0.539+0.522+0.500)/4 = 2.145/4 = **0.536**; last three = 1.561/3 = **0.520**;
last two = **0.511**. One-week-lagged ratios (deaths_t / cases_{t−1}): 198/317 = 0.625,
248/339 = 0.732, 296/460 = 0.643, **270/567 = 0.476** — the lagged ratio fell hardest, i.e. deaths
are turning slightly *faster* than cases (296 → 270 is ×0.912 versus cases ×0.952).

Crude cumulative CFR from the same series: 15.0 % (31 May), 18.4 %, 23.8 %, 25.5 %, 28.8 %, 32.1 %,
36.6 %, 39.9 %, 1437/3262 = 44.05 % (26 Jul), **1707/3802 = 44.90 %** (2 Aug) — every value matching
what INSP/WHO printed. The step-ups are decelerating: +3.3, +4.2, then **+0.85 pp**.
Resolved-case CFR is flat and high: 1707/(1707+727) = **70.13 %** (2 Aug), 1405/1976 = 71.10 %
(25 Jul), 719/1052 = 68.35 % (12 Jul), 267/379 = 70.45 % (21 Jun).

Central choice: same-week ratio **0.52, 0.51, 0.50, 0.49** — starting just above the last-three mean
(0.520) because deaths lag cases so the ratio to a shrinking case count should not fall immediately,
then easing as 1,050 beds and 57 % Ituri occupancy mean more patients are reachable by care. It stays
far above the historical BDBV 25–51 % band because reported confirmations here are death-enriched
(post-mortem swabbing; 63 % of confirmed deaths in the two weeks to 30 July occurred outside
treatment centres).

* +1: 0.52 × 480 = 249.6 → **250**; cumulative 1,957
* +2: 0.51 × 450 = 229.5 → **230**; cumulative 2,187
* +3: 0.50 × 420 = **210**; cumulative 2,397
* +4: 0.49 × 390 = 191 → **190**; cumulative 2,587

Implied crude cumulative CFR: 45.7 %, 46.2 %, 46.5 %, **46.7 %** — continuing the observed drift
(44.05 → 44.90) but flattening, and bounded above by the ~70 % resolved-case figure.

### 4f. Intervals (coherent percentile paths)

Each percentile is a **single internally consistent scenario path**, so
`cumulative = anchor + Σ weekly-new` holds exactly at every percentile, not just the median.

| Path | +1 increment (cases/day) | weekly g (+2…+4) | deaths ratio | Scenario |
|---|---|---|---|---|
| **P05** | 300 (42.9) | 0.78, 0.76, 0.75 | 0.42 | Ituri's −25 %/week continues *and* reporting degrades: the Mongbwalu 24-h strike ultimatum of 3 August escalates, risk premium halved US$25→12, US-aid-driven supply and laboratory cuts, NK refusals blocking evacuation/burial → confirmations suppressed |
| **P25** | 400 (57.1) | 0.88, 0.87, 0.86 | 0.47 | Clear, sustained decline; no reporting shock |
| **P50** | 480 (68.6) | 0.94, 0.93, 0.93 | 0.52→0.49 | Ituri decline damped by NK/HU growth and revision risk |
| **P75** | 570 (81.4) | 1.00, 0.99, 0.98 | 0.56 | Plateau: NK (×1.42/week) and the Haut-Uélé lab build-out fully offset Ituri |
| **P95** | 800 (114) | 1.12, 1.10, 1.08 | 0.62 | Re-acceleration plus a further harmonisation dump. Sized on precedent: the 22 July dump was 272 cases = 8.5 % of the then-cumulative; ~150 of the 800 is such a dump. Also covers the case where the apparent Ituri fall was a within-week reporting dip |

Increments and cumulatives (cases): P05 300/235/175/130 → 4,102/4,337/4,512/4,642;
P25 400/350/305/260 → 4,202/4,552/4,857/5,117; P50 480/450/420/390 → 4,282/4,732/5,152/5,542;
P75 570/570/565/555 → 4,372/4,942/5,507/6,062; P95 800/895/985/1,065 →
4,602/5,497/6,482/7,547.

Deaths: P05 125/100/75/55 → 1,832/1,932/2,007/2,062; P25 190/165/145/120 →
1,897/2,062/2,207/2,327; P50 250/230/210/190 → 1,957/2,187/2,397/2,587;
P75 320/320/315/310 → 2,027/2,347/2,662/2,972; P95 495/555/610/660 →
2,202/2,757/3,367/4,027.

**Asymmetry is deliberate.** The 90 % band is wider above the median than below at every horizon
(+4: median 5,542, lo90 4,642 = −900, hi90 7,547 = +2,005). Reasons: retrospective reconciliation
has always pushed the series *up*, never down; WHO's position of 1 August is still "intensifying…
substantial scale-up needed"; and true burden is 2–4× reported, so a detection catch-up can add
reported cases without any change in transmission. Reporting *suppression* (strikes, health-post
closures, insecurity) is real but bounded — a cumulative series cannot fall.

**Implied cumulative crude CFR at +4 by path:** 2062/4642 = 44.4 %; 2327/5117 = 45.5 %;
2587/5542 = 46.7 %; 2972/6062 = 49.0 %; 4027/7547 = 53.4 %. All sit between the observed crude
44.90 % and the 70.13 % resolved-case figure. The *increment* CFRs run 42.3 % (P05) to 61.9 % (P95):
P05–P75 lie inside the historical BDBV 25–51 % band; P95 exceeds it, which is defensible only because
observed same-week ratios have already reached 0.584 and lagged ratios 0.63–0.73 in this
death-enriched reported series.

## 5. Why I did not simply extrapolate Ituri's turn

The single strongest argument for a much lower path is that Ituri's confirmations fell ~27 % in a week
while its testing rose 35 % — three-indicator corroboration (volume, positivity, bed occupancy). The
reasons I damped it to −8 %/week rather than −25 %/week:

1. **Composition.** North Kivu positives/day rose ×1.42 with rising positivity, Lubero is newly
   affected, and Haut-Uélé has only 1 of 13 planned laboratories running — its reported counts will
   rise for ascertainment reasons alone as six RadiOne machines are deployed.
2. **Revision asymmetry.** Every documented reconciliation in this series has been upward, and the
   two freshest weekdays (1–2 August) are the ones most exposed to it.
3. **Two missing sitrep days** (28, 29 July) had to be reconstructed; the second half of the week
   whose fall drives the signal is only four days long.
4. **The prior run's error was in the same direction as an over-reaction would be** — it extrapolated
   a short-run trend and came out 1.39× high. Extrapolating the opposite short-run trend risks a
   symmetric error.

## 6. Assumptions and where the data were too thin

1. **Reported ≠ true.** WHO says true burden is 2–4× reported. This forecasts the *reported confirmed*
   series only. It says nothing about curve-shape change in true incidence, spillover, or
   under-ascertainment.
2. **The 22 July dump is treated as a level shift, not signal**, and WHO's 272/174 split is taken at
   face value. If harmonisations keep unwinding weekly, the whole path is biased low and the outcome
   sits in P75–P95. Largest single structural risk.
3. **28 July is reconstructed** from a government communication labelled "as at 28 July", not from an
   INSP sitrep. Only §4b's daily split depends on it; the weekly totals in §4a come from cumulative
   differences and are unaffected.
4. **CFR mechanism.** Deaths are modelled off same-week cases at 0.49–0.52, not off a lagged
   infection-fatality logic, because BDBV confirmations here are largely death-driven. With cases now
   falling, this is conservative in the *upward* direction for deaths at +1 (deaths lag), and the ratio
   could fall faster than assumed if ETC-based detection starts to dominate — in which case deaths land
   near lo50.
5. **No pharmaceutical effect.** ChAdOx1 BDBV is Phase I in Oxford (first volunteer dosed in the week
   to 2 August, ~620,000 doses stockpiled) with **no deployment** in DRC; Ervebo cross-protection goes
   to WHO's expert panel only in early October; PARTNERS and EBO-PEP are trials. Nothing pharmaceutical
   can bend the reported curve by 30 August.
6. **Mobility used qualitatively only.** The IDP matrices end 2025-12-22; the March Flowminder
   inflow/outflow files are byte-identical (directionally unusable); short-trip rows repeat one
   cohort-level profile across origins. Only the static Uganda point-of-entry vector was used
   numerically, for the Uganda tail.
7. **Too thin for a defensible separate forecast:** province-level splits (Haut-Uélé and Tshopo cases
   are counted under Nia-Nia/Ituri to avoid double counting, so their series are not independent — and
   Tshopo's Wanie-Rukula is explicitly "pending harmonisation" and outside the totals); the suspected
   series (`national_cumulative_suspected_deaths` stops 2026-07-11); and any spatial metapopulation
   forecast, for the mobility reasons above.
8. **France/Germany not forecast:** single exported/medevac cases in recovered or isolated responders,
   no in-country chain.

## 7. Uganda — closed episode, reintroduction tail only

Evidence: 20 confirmed cases and 2 confirmed deaths since 15 May; **last confirmed case 21 June**;
0 new cases on every one of the 37 days from 22 June to 28 July in the daily series; snapshot of
28 July identical to 21 July (0 admissions, 0 active contacts, 821/831 contacts through 21-day
follow-up, 18 recoveries, 2,482 tested → 20/2,482 = 0.81 % positivity). **Uganda MoH declared the
outbreak over on 28 July 2026**; WHO DON614 (1 August) records WHO monitoring for 42 days from that
date. (An in-repo discrepancy is noted but changes no number: Xinhua reports the ministry justifying
an *early* declaration on the grounds transmission was interrupted, while Al Jazeera says the 42 days
were completed from a 16 June discharge.)

* **Median 0 new cases and 0 new deaths at every horizon; cumulative frozen at 20 / 2.** These rows
  forecast a *reported reintroduction*, not continuing transmission.
* **Reintroduction pressure is documented, not hypothetical.** Weekly passengers into Uganda through
  points of entry in DRC health zones that now have confirmed cases: Mahagi/Goli 4,150, Aru/Vurra
  3,964, Ariwara/Odramacaku 3,137, Boga/Ntoroko 1,846 = **13,097**; adding the two North Kivu-side
  crossings, now the accelerating province (Kamango/Busunga 9,158, Mutwanga/Mpondwe 7,326) gives
  **29,581 weekly crossings out of affected provinces**. WHO SitRep 11 flags the Ariwara–Aru–Mahagi
  corridor towards West Nile plus the Bunia–Nizi–Mahagi, Bunia–Tchomia (Lake Albert) and Beni–Kasindi
  routes. Uganda's own most recent case was a DRC–Uganda truck driver.
* **Hazard arithmetic.** WHO's stochastic SEIRD gives Uganda a 94.2 % importation probability over
  12 weeks → λ = ln(1/0.058)/12 = 2.8473/12 = 0.2373/week → 1 − e^(−4×0.2373) = **61 %** over four
  weeks. I discount that heavily against Uganda's actual record (0 cases in six weeks while DRC cases
  grew ~6×, 0.81 % test positivity, all contacts closed, mobile labs at Bwera and Arua, formal
  declaration with committed border-district surveillance) to a working **~10 %/week** of a *reported*
  confirmed case. Then P(0 cases in the 12 days to 9 Aug) = 0.90^(12/7) = e^(1.714 × ln 0.90) = 0.835,
  so the 25th, 50th, 75th and even 90th percentiles are all 0 and only the 95th can be non-zero. By
  +4 (33 days) P(≥1) = 1 − 0.90^(33/7) = **39 %**, so the tail must be materially non-zero there.
* **P95 path:** one importation in mid-August with limited onward transmission at the pace of Uganda's
  own May–June chain (20 cases in 5 weeks ≈ 4/week): new cases 1, 2, 2, 3 → cumulative 21, 23, 25, 28;
  new deaths 1, 1, 1, 1 → cumulative 3, 4, 5, 6. Implied CFR on the increment 4/8 = **50 %**, at the
  top of the historical BDBV 25–51 % band and far above Uganda's observed 2/20 = 10 % — deliberately
  pessimistic, as a 95th percentile should be.
* lo90 = lo50 = median = hi50 = 0 on every Uganda new-count row because P(0) > 0.75 throughout. The
  strictly correct 95th percentile for *deaths* at +1 is 0 (≈0.165 importation × ≈0.4 fatality ≈ 0.07);
  I hold it at 1 rather than let the upper bound collapse to zero and give a zero-width interval.
  Cumulative widths widen monotonically: cases 1, 3, 5, 8; deaths 1, 2, 3, 4.

## 8. Self-check

* Ordering `lo90 ≤ lo50 ≤ median ≤ hi50 ≤ hi90` holds on all 32 rows; all values are non-negative
  integers.
* Intervals widen with horizon. DRC cases 90 % width (cumulative): 500 → 1,160 → 1,970 → 2,905;
  50 % width 170 → 390 → 650 → 945. DRC deaths 90 %: 370 → 825 → 1,360 → 1,965; 50 %: 130 → 285 →
  455 → 645. Uganda cumulative: cases 1 → 3 → 5 → 8; deaths 1 → 2 → 3 → 4.
* Cumulative ≥ anchor everywhere (DRC minimum 4,102 ≥ 3,802 cases and 1,832 ≥ 1,707 deaths; Uganda
  20 / 2), and cumulative = anchor + Σ weekly-new **at every percentile**, because the percentiles are
  coherent scenario paths. E.g. DRC median cases 3802+480 = 4282, +450 = 4732, +420 = 5152,
  +390 = 5542; DRC hi90 deaths 1707+495 = 2202, +555 = 2757, +610 = 3367, +660 = 4027.
* Implied cumulative CFR at +4 by path: 44.4 / 45.5 / 46.7 / 49.0 / 53.4 % — all inside the band set
  by the observed crude 44.90 % and the resolved-case 70.13 %.
* 16 rows per country (2 metrics × 2 types × 4 horizons), 32 rows total; header matches the spec
  exactly.
* Every figure above traces to one of the files listed in §1.
