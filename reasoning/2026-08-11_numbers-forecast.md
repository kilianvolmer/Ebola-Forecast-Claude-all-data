# Four-week numbers forecast — 2026 Bundibugyo (BDBV) outbreak, DR Congo (+ Uganda, closed)

**forecast_date:** 2026-08-11 (from run context; no clock available)
**Output:** `/home/user/Ebola-Forecast-Claude-all-data/forecasts/numbers/2026-08-11.csv`
**Prior companions:** `reasoning/2026-08-04_numbers-forecast.md`, `reasoning/2026-07-28_numbers-forecast.md`
— used as priors and scored in §2, not copied. The central assumption is **changed** this run.

**Basis:** reported **laboratory-confirmed** cases and **confirmed** deaths only. Suspected/probable cases
and probable deaths are excluded (WHO carries Uganda as 21 cases / 3 deaths including one probable;
I forecast the confirmed 20 / 2, consistent with Africa CDC and the Uganda MoH dashboard).
`national_cumulative_suspected_deaths` still stops at 2026-07-11 in the repo
(`DRC_numerical_data_daily_metadata.json`), so a suspected-series forecast remains undefensible.

---

## 1. Sources actually read this run

| File | What I took from it |
|---|---|
| `data/processed/DRC_numerical_data_daily.csv` | DRC daily cumulative confirmed cases/deaths/recoveries, 2026-05-14 → last row labelled **2026-08-08** (4209 / 1916 / 828). Rows for 08-05 (cases/deaths blank), 08-06 (corrupt) and 08-07 (absent) |
| `data/processed/DRC_numerical_data_daily_metadata.json` | Provenance (INSP sitreps via INRB-UMIE/BDBV2026-Data GitHub CSVs); `latest_date 2026-08-08`, `latest_value 4209` / `1916` / `828`; `insp_fallback` **needed for date 2026-08-07** from **SitRep N°085** (`SITREP_MVEBDB_085_070826`, `downloaded_report: false`, `values: {}`); gap-fallbacks for 08-05 (only `suspected_cases_under_investigation` = 14673) and 08-06 (from N°084, values 5 / 53 / 3 / 4 / 2 — a parse failure) |
| `data/spread-summaries/spread_summary.json` | Day-by-day INSP/WHO/Africa CDC narrative to **7 August**; DRC record `status: "active"`, `last_confirmed_case_date 2026-08-07`; per-day provincial new-case splits; **WHO SitRep 12 (data as of 2 August)**; Uganda record `status: "ended"`, `last_confirmed_case_date 2026-06-21` |
| `data/npi-summaries/npi_summary.json` | Daily provincial **samples documented and positives to 7 August** (the ascertainment check); **bed capacity, occupancy, admissions/discharges and ambulance runs to 7 August**; laboratory-decentralisation timeline (2 sites → 19 units, proximity labs pending at Rwampara/Fataki/Bambu-mine/Boga/Mambasa); alert volumes and investigation rates to 7 August |
| `data/web_research/effectiveness_summary.json` | Contact-tracing follow-up of **listed** contacts 81.3 % (28 Jun) → 78.6 % (9 Jul) → 78.2 % (26 Jul) → 78.3 % (28 Jul) → **77.7 % (5 Aug)**; 60–80 % of new cases outside known contact lists; ~10 contacts listed per patient in DRC vs >40 in Uganda; responder-pay episode — partial payment from 29 Jul, risk premium halved US$25→12, Mongbwalu blockade 3 Aug, **Bunia protest outside the governor's office 6 Aug with facilities abandoned**; **100-bed ETC inaugurated 4 Aug at Rwankole (Bunia)**, further ETC under construction at Musienene (NK), WHO DG visit 5 Aug |
| `data/web_research/other_findings_summary.json` | WHO true burden 2–4× reported; the WHO-vs-government cumulative discrepancy and its early-August continuation ("by 10 August … about 4,200 cases and more than 1,900 deaths"); Africa CDC attributing part of the late-July death jump to backlog |
| `data/web_research/acceptance_summary.json` | Butembo/Beni resistance wave 30 Jul–1 Aug; ambulance stoned in Beni (3 Aug, from the NPI file); counter-signal of improving treatment-centre uptake in Bunia |
| `data/web_research/flexible_summary.json` | US CDC R0 2.51 (IQI 2.27–2.82) and the 22 Aug 2026 scenario spreads; WHO stochastic SEIRD 12-week scenarios + **Uganda 12-week importation probability 94.2 %**; "detection ceiling" preprint (Rt 1.28 on 7 Jul; plateau 40–52/day 25 Jun–13 Jul; resolved-case CFR 67.3 %); **BDBV historical CFR band 25–51 %** (BMC Infect Dis review; US CDC MMWR 25–50 %); PHEIC/IHR governance timeline |
| `data/context-summaries/context_summary.json` | Late detection, PHEIC 17 May, funeral/wake amplification, mining and cross-border mobility |
| `data/pharma-summaries/pharma_summary.json` | **Phase I only** for BDBV vaccine candidates (UK and Canada, per WHO as of 2 August); ALIMA/MSF/IMC ETC build-out; no deployable countermeasure |
| `data/raw/bdbv2026_mobility_data/README_bdbv2026_mobility_data.md` | Dataset inventory and caveats: IDP matrices end **2025-12-22**; March Flowminder in/outflow files byte-identical (directionally unusable); short-trip origin rows repeat one cohort profile; only the April-2026 Flowminder matrix and the May-2026 short-trip cohorts overlap the outbreak |
| `data/raw/bdbv2026_mobility_data/data/cross-border-movements/processed/cross_border__poe_passengers__static.csv` | Mean weekly passengers into Uganda by DRC border health zone (the Uganda re-importation tail) |
| `data/processed/uganda/numerical_data_uganda_cases.csv` | Uganda daily new/cumulative confirmed cases, 2026-05-15 → **2026-07-28**; 0 new on all 37 days from 22 June to 28 July |
| `data/processed/uganda/numerical_data_uganda_numerical_values.csv` | Uganda snapshots 2026-07-21 and 2026-07-28, **byte-identical**: 20 confirmed, 2 deaths, 18 recoveries, 0 admissions, 0 active contacts, 821/831 contacts through 21-day follow-up, 2,482 tested, 5,465 travellers screened |
| `data/processed/uganda/numerical_data_uganda_metadata.json` | `dashboard_as_of_date 2026-07-28`, **"Updated 10 days ago"**, series end 2026-07-28, latest cumulative 20 |
| `data/processed/outdated_INSP_reports.csv` (globbed) | confirms the processed DRC series is the newest INSP material in repo |

### 1a. Reconciling disagreeing in-repo sources

**(i) The date of the 4209 / 1916 figure — the one decision that matters.**
`DRC_numerical_data_daily.csv` labels its last row **2026-08-08**. Two primary-source citations in
`spread_summary.json` place the identical pair on **7 August**: *"INSP's situation report N°085 for the
reporting day of 7 August 2026 records 4,209 cumulative confirmed cases and 1,916 confirmed deaths (case
fatality 45.5 %) … 89 new confirmed cases … Ituri (73), North Kivu (12) and Haut-Uélé (4)"*, and *"Africa
CDC's executive situation brief No. 82, for the reporting date of 7 August 2026, reports 4,209 … 1,916 …
828 recoveries"*. The sitrep filename in the metadata (`SITREP_MVEBDB_085_070826_TK-2.pdf`,
post `sitrep-n085-mvebdb-07-08-2026`) is dated 07/08/2026, and the pipeline's own `insp_fallback` block
was **looking for a 2026-08-07 row** — i.e. the GitHub CSV had none, so its 08-08-labelled row is the only
carrier of N°085. Every other N°0xx maps to its own reporting day (N°080→08-02 = 3802/1707,
N°082→08-04 = 3973/1801), so the 08-08 label is a one-day publication-date offset.
Per the rule "trust the more authoritative source (WHO / national MoH over aggregators)", I take the
**INSP reporting day: anchor_date = 2026-08-07, 4209 cases / 1916 deaths.** Consistency check:
1916/4209 = **45.52 %**, exactly the 45.5 % INSP and Africa CDC printed.
*Sensitivity:* if 08-08 were correct, all `days_from_anchor` fall by 1 and the median increments fall by
about one day (~78 cases, ~40 deaths) — far inside the 50 % band. Nothing else changes.

**(ii) The corrupt 2026-08-06 row.** The CSV carries `5, 53, 3, 4, ., 2` for 08-06; the metadata shows
this came from a grid parse of N°084 and is nonsense (5 cumulative cases against 3973 the day before).
`spread_summary.json` gives the true N°084 values: **4,120 / 1,887 (CFR 45.8 %), 67 new cases**
(Ituri 42, NK 11, HU 13, Tshopo 1), corroborated by Africa CDC brief No. 81. 1887/4120 = 45.80 % ✓.
I discard the CSV row and use 4120 / 1887.

**(iii) The missing 2026-08-05 row.** Cases/deaths are blank in the CSV. N°083 in the spread summary gives
**4,053 / 1,850 (CFR 45.7 %), 80 new cases, 49 deaths**; Africa CDC brief No. 80 gives 4,053 / 1,851 / 793
recoveries. I use INSP's 4,053 / 1,850 (1850/4053 = 45.65 % ≈ the 45.7 % printed; the Africa CDC 1,851 is
a one-unit aggregator difference and is not used).

**(iv) Chain check.** 3874 (+99) = 3973 (+80) = 4053 (+67) = 4120 (+89) = 4209 ✓ — the daily
new-confirmation counts printed in N°081–085 reproduce the cumulative series exactly, so the
reconstruction of 08-05/06/07 is arithmetically closed, not interpolated.

**(v) w/e 26 July artifact (carried forward).** WHO SitRep 11 gives 839 additional cases and 470 deaths
since 19 July, **of which 272 cases and 174 deaths from retrospective data reconciliation**;
839−272 = 567 and 470−174 = 296. Used as the adjusted w/e 26 July values throughout.

**(vi) 28 July (carried forward).** No INSP sitrep; the Ministry of Communication X post of 30 July
labelled "as at 28 July" gives 3,442 / 1,521, which slots exactly between INSP's 27 July (3,360 / 1,487)
and 30 July (3,605 / 1,587). Used only for the daily split, not for any weekly total.

## 2. Scoring the prior (2026-08-04 run, +1 horizon = 2026-08-09)

The prior's +1 target date (09 Aug) is not directly observed; 07 Aug is (4209 / 1916). Interpolating two
days at the observed ~78 cases/day and ~40 deaths/day gives ≈ **4,365 / ≈1,996** for 09 August.

| Quantity (09 Aug) | Prior median | lo50–hi50 | lo90–hi90 | Implied observed | Verdict |
|---|---|---|---|---|---|
| DRC cases cumulative | 4,282 | 4,202–4,372 | 4,102–4,602 | ≈4,365 | inside 50 %, near hi50 |
| DRC deaths cumulative | 1,957 | 1,897–2,027 | 1,832–2,202 | ≈1,996 | inside 50 % |
| Uganda cases / deaths | 20 / 2 | 20 / 2 | 20–21 / 2–3 | 20 / 2 | median exact |

The prior median was **~2 % low** — a big improvement on the 2026-07-28 run, which was 1.39× high. The
residual error is one-directional and diagnostic: the prior read one week of falling confirmations in
Ituri as the start of a turn and applied g = 0.92/week. Two further weeks of data show **the fall was a
within-week dip, not a turn** (§4b). **The correction this run is to remove almost all of the decline
term and centre on a plateau (g ≈ 0.97/week).**

## 3. Frame

* **Weekly reporting week-ending = Sunday. Re-verified.** WHO external situation reports 11 and 12 carry
  data "as of" **26 July** and **2 August**. Arithmetic: 2026-01-01 is a Thursday (2024-01-01 Monday;
  2024 leap → 2025-01-01 Wednesday; 2025 = 365 d → 2026-01-01 Thursday). Day-of-year of 2026-08-16 =
  31+28+31+30+31+30+31+16 = 228; (228−1) mod 7 = 3; Thursday + 3 = **Sunday** ✓. Same for 08-23 (doy 235),
  08-30 (doy 242) and 09-06 (doy 249), each giving remainder 3. 2026-08-07 is doy 219; (219−1) mod 7 = 1 →
  **Friday**. 2026-08-11 is doy 223; remainder 5 → **Tuesday**.
* **Horizons** (the next four Sunday week-endings on/after 2026-08-11): **+1 = 2026-08-16,
  +2 = 2026-08-23, +3 = 2026-08-30, +4 = 2026-09-06.** Because the DRC anchor is a Friday, the +1
  increment spans **9 days**; +2…+4 are clean 7-day steps. `+0` = anchor_date, so
  cumulative = anchor + running sum of new by construction.
* **Affected countries with active/ongoing transmission: DRC only.**
  Uganda's Ministry of Health declared its outbreak over on **28 July 2026**; Africa CDC briefs No. 74–82
  (to 7 August) retain 20 / 2 "only as historical cumulative totals … not included in DRC operational
  indicators", and WHO SitRep 12 records 42 days elapsed since the last case of 21 June. Uganda is
  therefore *closed*, not contained-but-not-closed, and strictly fails the "active transmission" test.
  I still emit its 16 rows for continuity with the two prior runs and because border pressure is live —
  but explicitly as a **closed-episode / reintroduction** forecast (§7): median frozen at the historical
  cumulative, with a non-zero upper tail only.
  Excluded entirely: France, Germany and the unnamed European medevac destination (single
  exported/medevac cases, no in-country chain). South Kivu, Haut-Uélé and Tshopo are real DRC
  transmission settings but INSP counts Haut-Uélé/Tshopo cases under Nia-Nia/Ituri to avoid double
  counting, so they have no independent series and sit inside the national total.
* **Anchors**
  * **DRC — `anchor_date 2026-08-07`: 4,209 confirmed cases, 1,916 confirmed deaths** (INSP SitRep
    N°085; Africa CDC brief No. 82; crude CFR **45.52 %** = the 45.5 % printed; 828 recoveries).
    `days_from_anchor` 9 / 16 / 23 / 30.
  * **Uganda — `anchor_date 2026-07-28`: 20 confirmed cases, 2 confirmed deaths** (MoH dashboard
    as-of 2026-07-28). Caveat: the 21 July and 28 July snapshot rows are byte-identical and the metadata
    now says "Updated **10** days ago" (it said 7 last week), so the dashboard has not refreshed since
    ~1 August and the true information date is ~21 July; Africa CDC briefs to 7 August independently
    confirm 20 / 2. `days_from_anchor` 19 / 26 / 33 / 40.

## 4. DRC — the arithmetic

### 4a. Weekly-new confirmed at Sunday week-endings (cumulative differences)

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
| 2026-08-02 | 3802 | 540 | 1707 | 270 |
| *(partial)* 2026-08-07 | 4209 | **407 in 5 d** | 1916 | **209 in 5 d** |

Weekly case growth ratios: 0.713, 1.127, 0.930, 1.079, 1.224, 1.069, 1.357, 1.233, **0.952**.
Daily rates at these week-endings: 65.7 (07-19) → 81.0 (07-26 adj) → 77.1 (08-02) → **81.4** (5 d to 08-07).
Deaths: 35.4 → 42.3 → 38.6 → **41.8**/day.

**So the single week of decline that the prior run leaned on has been reversed.** The last five days ran
*above* the preceding week's rate.

### 4b. Rolling 7-day windows — the plateau, three ways

Daily new cases (cumulative differences; 28–29 July from §1a-vi, deaths for 29+30 July separable only as
a two-day block):

| Date | New cases | New deaths |
|---|---|---|
| 25 Jul | 125 | 51 |
| 26 Jul | 62 | 32 |
| 27 Jul | 98 | 50 |
| 28 Jul | 82 | 34 |
| 29 Jul | 90 | 66 across 29+30 Jul |
| 30 Jul | 73 | (see above) |
| 31 Jul | 69 | 34 |
| 1 Aug | 74 | 36 |
| 2 Aug | 54 (58 notified) | 50 |
| 3 Aug | 72 | 44 |
| 4 Aug | 99 | 50 |
| 5 Aug | 80 | 49 |
| 6 Aug | 67 | 37 |
| 7 Aug | 89 | 29 |

Three consecutive, non-overlapping 7-day windows:

| Window | New cases | New deaths | cases/day | deaths/day | death:case |
|---|---|---|---|---|---|
| 18–24 Jul | 808 raw → **536 adj** | 461 raw → **287 adj** | 76.6 | 41.0 | 0.535 |
| 25–31 Jul | **599** | **267** | 85.6 | 38.1 | 0.446 |
| 1–7 Aug | **535** | **295** | 76.4 | 42.1 | 0.551 |

Checks: 3075−2267 = 808 ✓; 1354−893 = 461 ✓; 3674−3075 = 599 ✓; 1621−1354 = 267 ✓;
4209−3674 = 535 ✓; 1916−1621 = 295 ✓.

**536 → 599 → 535 for cases and 287 → 267 → 295 for deaths is a plateau, not a trend.** Two-week
geometric growth: cases (535/536)^½ = **0.999/week**; deaths (295/287)^½ = **1.014/week**.
Longer, reconstruction-free window: 27 Jul → 7 Aug (12 days) = 4209−3262 = **947 cases (78.9/day)** and
1916−1437 = **479 deaths (39.9/day)**. Two-week comparison of 13-day blocks: 11 Jul→24 Jul = 1149 cases
raw / **877 adj** (67.5/day) versus 25 Jul→7 Aug = 1009 cases (77.6/day) → ×1.15 over 13 days ≈
**×1.08/week**, i.e. mildly *up* on that framing. The three readings bracket flat.

### 4c. Is the plateau real, or a detection ceiling? (laboratory + capacity check)

The in-repo "detection ceiling" preprint argues a flat reported count with a *rising* death:case ratio
indicates saturated detection rather than a true plateau. Both legs of that test fail here.

**Ituri** (≈88–89 % of cases; WHO SitRep 12: 87.9 % of the last 21 days' cases):

| Window | Samples | Positives | Samples/day | Positives/day | Positivity |
|---|---|---|---|---|---|
| 20–26 Jul (7 d) | 113+132+221+155+240+224+186 = **1,271** | 42+46+73+51+87+115+53 = **467** | 181.6 | 66.7 | **36.7 %** |
| 30 Jul–6 Aug (8 d) | 241+238+290+210+275+247+297+202 = **2,000** | 62+64+67+53+64+91+70+42 = **513** | 250.0 | 64.1 | **25.7 %** |

Test volume **+37.7 %** (181.6 → 250.0/day) while positivity fell 36.7 % → 25.7 % and absolute positives
were flat-to-slightly-down. You cannot get falling positivity on sharply rising volume out of a saturated
detection system, so the reported plateau is not a ceiling artifact — if anything true Ituri incidence is
falling and the expanding denominator is holding the reported count up.

Second leg: the death:case ratio is **not** rising — 0.535, 0.446, 0.551 across the three windows (§4b),
mean 0.511, and the Sunday-week series reads 0.539, 0.522, 0.500, 0.514 (§4e). Flat.

Third leg — **capacity is not the binding constraint in the epicentre**. Ituri Ebola-treatment-centre
occupancy: **57.0 % (2 Aug), 56.5 % (3 Aug), 56.2 % (4 Aug), 56 % (5 Aug), 59 % (6 Aug)** of 821–833 beds,
against 103.3 % province-wide on 18 June. Confirmed patients in Ituri isolation are flat: 296, 296, 302,
285, 271 on 1–5 Aug. A 100-bed ETC opened at Rwankole on 4 August. Alert throughput is *rising*
(1,290 alerts on 3 Aug, 1,335 on 4 Aug, 1,288 on 5 Aug, 1,141 on 6 Aug, 1,318 on 7 Aug).
Site-level saturation persists but is local (Nizi 233 %, ISTM 147 %, Bambu 140 %, Logo 150 % on 4 Aug;
Rwampara/ISTM/Nizi on 7 Aug) and North Kivu remains over capacity (131.9–143.3 % of 141 beds).

**Counter-signals — the periphery is growing.**

*North Kivu:*

| Window | Samples | Positives | Positives/day | Positivity |
|---|---|---|---|---|
| 20–26 Jul (7 d) | 126+122+178+120+139+135+113 = **933** | 8+12+18+15+9+7+8 = **77** | 11.0 | **8.3 %** |
| 30 Jul–5 Aug (7 d) | 147+127+153+132+106+98+134 = **897** | 15+12+22+18+14+10+11 = **102** | 14.6 | **11.4 %** |

Positives/day ×1.33 over ~10 days ≈ **×1.22/week** on flat volume with rising positivity — genuine growth,
but from ~14/day against Ituri's ~56/day. Lubero recorded its first case on 2 August; NK provincial CFR is
the highest in the country at 67.0 % (Africa CDC No. 82).

*Haut-Uélé:* positives 6, 4, 4, 1, 2, 4, 7 on 30 Jul–5 Aug = **4.0/day** (from ~2.5/day a fortnight ago),
and its reported confirmations spiked to **13 on 6 August**. Ascertainment is opening mechanically: only
1 of 13 planned labs was operational on 2 August; seven RadiOne devices have since been acquired, the
Wamba machine installed and a WHO-funded solar system commissioned at Isiro on 4 August.

*Geographic diffusion resumed:* 51 health zones on 2 August (Lubero) → **53 on 5 August**
(Gombari, Haut-Uélé and Bafwasende, Tshopo — both on the Niania axis), which INSP itself called
"a geographic diffusion after several days of stability". Tshopo is now receiving samples from
**Bas-Uele**, a sixth province. WHO SitRep 12 (data 2 Aug) describes the outbreak as
**"still in an expansion phase with continued geographic expansion"**.

**Composite by province, 8 days of sitrep splits** (30 Jul, 31 Jul, 1–4 Aug, 6–7 Aug; 5 Aug's 80 has no
published split): Ituri 52+53+49+39+58+85+42+73 = 451 → **56.4/day**; NK 15+12+22+18+12+10+11+12 = 112 →
**14.0/day**; HU 6+4+3+1+2+4+13+4 = 37 → **4.6/day**; Tshopo ~0.1/day. Total **75.0/day** on those 8 days,
against the 12-day all-in rate of 78.9/day.

### 4d. Central path for cases

Base level **76.5 cases/day**, between the 7-day 76.4, the 12-day 78.9 and the 8-day provincial composite
75.0. Trend **g = 0.97/week (−3 %/week)**: a near-plateau, tilted marginally down because the epicentre's
falling positivity on rising volume points to declining true Ituri incidence, but only marginally,
because (i) NK ×1.22/week, HU ×~1.6/week and two newly affected provinces' zones add roughly 5–10
cases/day of offset over four weeks; (ii) Haut-Uélé/Tshopo lab build-out and the five pending Ituri
proximity labs will raise *reported* counts for ascertainment reasons alone; (iii) every documented
revision in this series has been upward (+85 on 28 May, DHIS2 cleaning 17 Jun, +77 on 5 Jul, +272 on
22 Jul, +11 NK deaths on 27 Jul, −2 NK correction on 4 Aug), so the freshest days carry upward revision
risk; (iv) the 2026-07-28 run over-extrapolated a short-run rise and the 2026-08-04 run over-extrapolated
a short-run fall — the lesson is to damp both. **No turning point is imposed; none is now supported.**

| Horizon | days | daily rate | increment | implied weekly g |
|---|---|---|---|---|
| +1 (to 16 Aug) | 9 | 76.7 | **690** | — |
| +2 (to 23 Aug) | 7 | 74.3 | **520** | 0.969 |
| +3 (to 30 Aug) | 7 | 72.1 | **505** | 0.971 |
| +4 (to 06 Sep) | 7 | 70.0 | **490** | 0.970 |

Cumulative: 4209+690 = **4,899**; +520 = **5,419**; +505 = **5,924**; +490 = **6,414**.

**Benchmark check.** US CDC's branching model (MMWR, 11 June) put 94 % of simulations below 10,000 *true*
cases by 22 August under 70 % isolation, and 65 % at ≥20,000 true cases under 20 % isolation. With WHO's
2–4× under-ascertainment, my ~5,900 *reported* at 30 August maps to ~11,800–23,700 true — between the two
CDC scenarios, which is where the operational evidence puts isolation coverage (77.7 % follow-up of
*listed* contacts, <9 % of expected contacts ever traced, 60–80 % of cases outside known chains, ~10
contacts listed per patient against >40 in Uganda). The WHO SEIRD central scenario (990 cases at 12 weeks
from 8 June) is an order of magnitude out and is not used; its high scenario (>66,000 by September) is far
above even my P95. The detection-ceiling preprint's Rt = 1.28 on 7 July is consistent with a decelerating,
now-flat reported curve.

### 4e. Deaths and CFR

Same-week new deaths / new cases at Sunday week-endings:

| Week ending | New deaths | New cases | Ratio |
|---|---|---|---|
| 06-28 | 110 | 259 | 0.425 |
| 07-05 | 144 | 317 | 0.454 |
| 07-12 | 198 | 339 | 0.584 |
| 07-19 | 248 | 460 | 0.539 |
| 07-26 (adj) | 296 | 567 | 0.522 |
| 08-02 | 270 | 540 | 0.500 |
| 08-03→08-07 (5 d) | 209 | 407 | 0.514 |

Mean of last four = (0.539+0.522+0.500+0.514)/4 = 2.075/4 = **0.519**; last three = 1.536/3 = **0.512**;
last two = **0.507**. On the 7-day windows of §4b the same statistic reads 0.535, 0.446, 0.551, mean
**0.511**. Remarkably stable — the death:case ratio has not moved materially in a month.

Crude cumulative CFR from the same series: 15.0 % (31 May), 18.4 %, 23.8 %, 25.5 %, 28.8 %, 32.1 %,
36.6 %, 39.9 %, 44.05 % (26 Jul), 44.90 % (2 Aug), **45.52 % (7 Aug)** — every value matching what
INSP/WHO/Africa CDC printed (45.7 % at 4,053/1,850; 45.8 % at 4,120/1,887; 45.5 % at 4,209/1,916). The
step-ups keep decelerating: +4.2, +3.3, +0.85, **+0.62 pp** (the last over 5 days, ≈ +0.87 pp/week).
Resolved-case CFR is flat and high: 1916/(1916+828) = **69.83 %** (7 Aug), 70.13 % (2 Aug),
71.10 % (25 Jul), 68.35 % (12 Jul).

Central same-week ratio **0.515, 0.510, 0.505, 0.500** — starting just above the last-three mean (0.512)
because deaths lag cases, then easing very gently as the Rwankole 100-bed ETC and ~56 % Ituri occupancy
make more patients reachable by care and recoveries accumulate (727 → 828 recoveries in the 5 days to
7 Aug = 20.2/day). It stays far above the historical BDBV 25–51 % band because these reported
confirmations are death-enriched by post-mortem swabbing: **30 of 44 deaths (66.7 %) on 3 August and
37 of 52 (71.2 %) on 4 August were community deaths confirmed by post-mortem swab**.

* +1: 0.515 × 690 = 355.4 → **355**; cumulative **2,271**
* +2: 0.510 × 520 = 265.2 → **265**; cumulative **2,536**
* +3: 0.505 × 505 = 255.0 → **255**; cumulative **2,791**
* +4: 0.500 × 490 = 245.0 → **245**; cumulative **3,036**

Implied crude cumulative CFR: **46.36 %, 46.80 %, 47.11 %, 47.33 %** — continuing the observed drift
(44.05 → 44.90 → 45.52) but flattening, and bounded far below the 69.83 % resolved-case figure.
Implied deaths/day: 39.4 at +1, against 42.1 observed over 1–7 Aug and 39.9 over the 12 days to 7 Aug.

### 4f. Intervals (coherent percentile paths)

Each percentile is a **single internally consistent scenario path**, so
`cumulative = anchor + Σ new` holds exactly at every percentile, not only at the median.

| Path | +1 increment (9 d, cases/day) | weekly g (+2…+4) | death:case | Scenario |
|---|---|---|---|---|
| **P05** | 430 (47.8) | 0.80, 0.78, 0.76 | 0.42→0.36 | Ituri's own positivity-implied decline generalises immediately **and** reporting degrades: the pay dispute escalates from the 3 Aug Mongbwalu blockade and 6 Aug Bunia walkout into a sustained stoppage, US-aid-driven supply and laboratory cuts bite, NK refusals block evacuation and burial → confirmations suppressed |
| **P25** | 580 (64.4) | 0.90, 0.89, 0.88 | 0.47→0.44 | Clear sustained decline, no reporting shock; NK/HU growth does not offset Ituri |
| **P50** | 690 (76.7) | 0.97, 0.97, 0.97 | 0.515→0.50 | Plateau with a marginal downward tilt (§4d) |
| **P75** | 810 (90.0) | 1.02, 1.01, 1.00 | 0.555→0.58 | Mild re-growth: NK (×1.22/wk), the Haut-Uélé lab build-out, the five pending Ituri proximity labs and the Niania-axis diffusion (Gombari, Bafwasende, Bas-Uele samples) more than offset Ituri |
| **P95** | 1080 (120.0) | 1.14, 1.12, 1.10 | 0.60→0.64 | Re-acceleration along the Niania–Kisangani/Isiro corridors plus one harmonisation dump. Sized on precedent: the 22 July dump was 272 cases (8.5 % of the then-cumulative); ~250 of the 1,080 is such a dump. Also covers the case where the Ituri positivity fall reflects denominator dilution (more low-yield screening swabs) rather than falling incidence |

**Case increments and cumulatives**
P05 430 / 270 / 210 / 160 → 4,639 / 4,909 / 5,119 / 5,279
P25 580 / 405 / 360 / 320 → 4,789 / 5,194 / 5,554 / 5,874
P50 690 / 520 / 505 / 490 → 4,899 / 5,419 / 5,924 / 6,414
P75 810 / 640 / 650 / 650 → 5,019 / 5,659 / 6,309 / 6,959
P95 1,080 / 960 / 1,070 / 1,180 → 5,289 / 6,249 / 7,319 / 8,499

**Death increments and cumulatives**
P05 180 / 110 / 80 / 55 → 2,096 / 2,206 / 2,286 / 2,341
P25 275 / 185 / 160 / 140 → 2,191 / 2,376 / 2,536 / 2,676
P50 355 / 265 / 255 / 245 → 2,271 / 2,536 / 2,791 / 3,036
P75 450 / 365 / 375 / 375 → 2,366 / 2,731 / 3,106 / 3,481
P95 650 / 595 / 675 / 755 → 2,566 / 3,161 / 3,836 / 4,591

**Asymmetry is deliberate**, and slightly *less* asymmetric than the prior run because the median is no
longer a declining path. At +4, cases: median 6,414, lo90 5,279 (−1,135), hi90 8,499 (+2,085). Reasons for
the fat upper tail: retrospective reconciliation has always pushed the series up, never down; WHO's
position of 2 August is still "expansion phase … continued geographic expansion"; true burden is 2–4×
reported, so detection catch-up can add reported cases with no change in transmission; and two new health
zones in two provinces appeared inside 24 hours on 5 August. Reporting *suppression* (strikes, health-post
closures, insecurity) is real but bounded — a cumulative series cannot fall.

**Implied cumulative crude CFR at +4 by path:** 2341/5279 = 44.35 %; 2676/5874 = 45.56 %;
3036/6414 = **47.33 %**; 3481/6959 = 50.02 %; 4591/8499 = 54.02 %. All lie between the observed crude
45.52 % (±1 pp) and the 69.83 % resolved-case figure. **Increment** CFRs over the four weeks run
39.7 % (P05), 45.6 % (P25), 50.8 % (P50), 56.9 % (P75), 62.4 % (P95): P05–P50 sit inside the historical
BDBV 25–51 % band; P75 and P95 exceed it, defensible only because observed same-week ratios have already
reached 0.584 (w/e 12 Jul) and 0.551 (1–7 Aug) in this post-mortem-swab-enriched reported series and the
resolved-case CFR is ~70 %.

## 5. What changed from the prior run, and why

1. **The turn is retracted.** Last week's read was Ituri confirmations −27 % in a week on +35 % testing.
   Two more weeks show Ituri *positives* flat at 66.7 → 64.1/day while samples went 181.6 → 250.0/day; the
   whole-country 7-day windows read 536 → 599 → 535. The −8 %/week median becomes −3 %/week.
2. **The plateau now has a mechanism, and it is not a detection ceiling.** Falling positivity on rising
   volume, a flat death:case ratio, ~56 % Ituri bed occupancy and rising alert throughput all argue the
   epicentre's true incidence is easing while expanding ascertainment holds the reported count level.
3. **Geographic diffusion resumed** (51 → 53 health zones on 5 August; Bas-Uele samples arriving in
   Tshopo), and WHO's 2 August assessment is still "expansion phase". That is why the median is a
   plateau rather than a decline, and why the upper tail stays fat.
4. **Deaths are re-anchored upward.** The prior run had deaths turning faster than cases; the fresh data
   show deaths per 7 days at 287 → 267 → **295** and the death:case ratio flat at ~0.51, so the CFR path
   is 0.515→0.50 rather than 0.52→0.49.

## 6. Assumptions and where the data were too thin

1. **Reported ≠ true.** WHO says true burden is 2–4× reported. This forecasts the *reported confirmed*
   series only. It says nothing about curve-shape change in true incidence, spillover, or
   under-ascertainment.
2. **The anchor date is a judgement (§1a-i).** I place 4,209 / 1,916 on 2026-08-07 per INSP N°085 and
   Africa CDC No. 82, against the processed CSV's 08-08 label. If 08-08 is right, every
   `days_from_anchor` drops by 1 and the medians are ~1 day (~78 cases, ~40 deaths) high — inside the
   50 % band at every horizon. **Largest single date-level risk; immaterial to the intervals.**
3. **Three of the last five daily rows were reconstructed** from the spread summary's citations of INSP
   N°083/084/085 (08-05 blank, 08-06 corrupt, 08-07 absent in the CSV). The reconstruction is closed by
   the printed daily new-case counts (§1a-iv), so the 7-day totals are exact, not interpolated. Only the
   08-06 death split (+37) rests on the difference of two reconstructed cumulatives.
4. **The 22 July dump is treated as a level shift, not signal**, and WHO's 272/174 split is taken at face
   value. If harmonisations resume weekly, the whole path is biased low and the outcome sits in P75–P95.
5. **CFR mechanism.** Deaths are modelled off same-window cases at 0.50–0.515, not off a lagged
   infection-fatality logic, because BDBV confirmations here are two-thirds post-mortem. If ETC-based
   detection starts to dominate (Rwankole 100 beds from 4 Aug, Musienene ETC under construction), the
   ratio falls faster than assumed and deaths land near lo50.
6. **No pharmaceutical effect.** WHO reports (2 August) BDBV vaccine candidates at **Phase I** in the UK
   and Canada only; Ervebo cross-protection goes to WHO's expert panel in early October; PARTNERS
   (MBP134 + remdesivir) and EBO-PEP are trials. Nothing pharmaceutical can bend the reported curve by
   6 September.
7. **Mobility used qualitatively only.** The IDP matrices end 2025-12-22; the March Flowminder
   inflow/outflow files are byte-identical (directionally unusable); short-trip origin rows repeat one
   cohort-level profile. Only the static Uganda point-of-entry vector is used numerically, for §7.
8. **Too thin for a defensible separate forecast:** province-level splits (Haut-Uélé and Tshopo cases are
   counted under Nia-Nia/Ituri, so their series are not independent); the suspected series
   (`national_cumulative_suspected_deaths` stops 2026-07-11); and any spatial metapopulation forecast,
   for the mobility reasons above.
9. **France/Germany/the unnamed medevac destination are not forecast:** single exported or medevac cases
   in recovered or isolated responders, no in-country chain.

## 7. Uganda — closed episode, reintroduction tail only

Evidence: 20 confirmed cases and 2 confirmed deaths since 15 May; **last confirmed case 21 June**; 0 new
cases on every one of the 37 days from 22 June to 28 July in the daily series; the 28 July snapshot
identical to 21 July (0 admissions, 0 active contacts, 821/831 contacts through 21-day follow-up, 18
recoveries, 2,482 tested → 20/2,482 = **0.81 % positivity**). **Uganda MoH declared the outbreak over on
28 July 2026**; WHO SitRep 12 (data 2 Aug) records 42 days elapsed since 21 June with all contacts closed;
Africa CDC briefs No. 74–82 (to 7 August) retain 20 / 2 as historical totals only. The dashboard metadata
now reads "Updated 10 days ago" (7 last week), i.e. it has not refreshed — so **no new Uganda information
arrived this week**, and these rows are unchanged in substance from the prior run.

* **Median 0 new cases and 0 new deaths at every horizon; cumulative frozen at 20 / 2.** These rows
  forecast a *reported reintroduction*, not continuing transmission.
* **Reintroduction pressure is documented, not hypothetical.** Weekly passengers into Uganda through
  points of entry in DRC health zones that now have confirmed cases: Mahagi/Goli 4,150, Aru/Vurra 3,964,
  Ariwara/Odramacaku 3,137, Boga/Ntoroko 1,846 = **13,097**; adding the two North Kivu-side crossings in
  the province that is still growing (Kamango/Busunga 9,158, Mutwanga/Mpondwe 7,326) gives **29,581 weekly
  crossings out of affected provinces**. WHO SitRep 11/12 flag the Ariwara–Aru–Mahagi corridor towards
  West Nile plus the Bunia–Nizi–Mahagi, Bunia–Tchomia (Lake Albert) and Beni–Kasindi routes. Uganda's own
  most recent case was a DRC–Uganda truck driver.
* **Hazard arithmetic.** WHO's stochastic SEIRD gives Uganda a 94.2 % importation probability over 12
  weeks → λ = ln(1/0.058)/12 = 2.8473/12 = 0.2373/week → 1 − e^(−4×0.2373) = **61 %** over four weeks. I
  discount that heavily against Uganda's actual record (0 cases in the 47 days from 21 June to 7 August
  while DRC cases grew from ~1,050 to 4,209, 0.81 % test positivity, all 831 contacts closed, mobile labs
  at Bwera and Arua, a formal end declaration with committed border-district surveillance, and the newest
  DRC diffusion running *west* along the Niania–Kisangani/Isiro axis rather than towards the border) to a
  working **~10 %/week** hazard of a *reported* confirmed case. Measured from the last corroborated zero
  (7 August, Africa CDC No. 82): P(≥1) = 1 − 0.90^(d/7) with d = 9, 16, 23, 30 gives
  **12.7 %, 21.4 %, 29.3 %, 36.3 %** → P(0) = 87.3 %, 78.6 %, 70.7 %, 63.7 %.
* Therefore lo90 = lo50 = median = 0 at every horizon. **hi50 (75th percentile) is 0 at +1 and +2**
  (P(0) > 0.75) but must be ≥ 1 at +3 and +4 (P(0) = 0.707 and 0.637 < 0.75); with
  P(exactly 1 | ≥1) ≈ 0.4 from Uganda's own record, P(X ≤ 1) ≈ 0.82 and 0.78 ≥ 0.75, so **hi50 = 1 case**
  from +3. The P75 path is therefore cumulative 20, 20, 21, 21 → new 0, 0, 1, 0. This is borderline: at a
  7 %/week hazard hi50 would still be 1 at +4; at 6 %/week it would be 0. Documented as a judgement.
* **hi50 deaths stays 0 / cumulative 2** throughout: P(≥1 death by +4) ≈ 0.363 × ~0.5 ≈ 18 % < 25 %.
  The P75 path therefore implies 0 deaths on 1 case, entirely consistent with Uganda's observed
  2/20 = 10 % CFR.
* **P95 path:** one importation in mid-to-late August with limited onward transmission at the pace of
  Uganda's own May–June chain (20 cases in 5 weeks ≈ 4/week; largest single day 6 on 2 June): new cases
  1, 2, 3, 3 → cumulative **21, 23, 26, 29**; new deaths 1, 1, 1, 1 → cumulative **3, 4, 5, 6**. Implied
  CFR on the 4-week increment 4/9 = **44.4 %**, inside the historical BDBV 25–51 % band and far above
  Uganda's observed 10 % — deliberately pessimistic, as a 95th percentile should be. The strictly correct
  95th percentile for *deaths* at +1 is 0 (≈0.127 importation × ≈0.5 fatality ≈ 6 %); I hold it at 1
  rather than let the upper bound collapse to a zero-width interval, and note that Uganda's own index case
  was itself a death, so 1 case / 1 death at +1 matches the observed historical pattern.

## 8. Self-check

* Ordering `lo90 ≤ lo50 ≤ median ≤ hi50 ≤ hi90` holds on all 32 rows; all values are non-negative
  integers.
* **Intervals widen with horizon.** DRC cases cumulative 90 % width: 650 → 1,340 → 2,200 → 3,220;
  50 % width 230 → 465 → 755 → 1,085. DRC cases *new* 90 %: 650 → 690 → 860 → 1,020; 50 %: 230 → 235 →
  290 → 330. DRC deaths cumulative 90 %: 470 → 955 → 1,550 → 2,250; 50 %: 175 → 355 → 570 → 805. DRC
  deaths *new* 90 %: 470 → 485 → 595 → 700; 50 %: 175 → 180 → 215 → 235. Uganda cumulative 90 %: cases
  1 → 3 → 6 → 9; deaths 1 → 2 → 3 → 4 (50 % width on cases 0 → 0 → 1 → 1, non-decreasing).
* **Cumulative ≥ anchor everywhere** (DRC minimum 4,639 ≥ 4,209 cases and 2,096 ≥ 1,916 deaths; Uganda
  20 / 2), and **cumulative = anchor + Σ new at every percentile**, because the percentiles are coherent
  scenario paths. Worked examples: DRC median cases 4209+690 = 4899, +520 = 5419, +505 = 5924, +490 = 6414;
  DRC hi90 deaths 1916+650 = 2566, +595 = 3161, +675 = 3836, +755 = 4591; Uganda hi90 cases 20+1 = 21,
  +2 = 23, +3 = 26, +3 = 29; Uganda hi50 cases 20+0 = 20, +0 = 20, +1 = 21, +0 = 21.
* **Implied cumulative CFR at +4 by path:** 44.35 / 45.56 / 47.33 / 50.02 / 54.02 % — all inside the band
  set by the observed crude 45.52 % and the resolved-case 69.83 %. Increment CFRs 39.7–62.4 %, with
  P05–P50 inside the historical BDBV 25–51 % band and P75/P95 above it for the post-mortem-enrichment
  reason given in §4f.
* 16 rows per country (2 metrics × 2 types × 4 horizons), **32 rows** total; header matches the spec
  exactly.
* Every figure above traces to one of the files listed in §1; the three reconstructed daily rows and the
  one discarded corrupt row are itemised in §1a with their primary-source citations.
