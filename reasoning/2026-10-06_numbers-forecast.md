# Four-week reported-numbers forecast — 2026 Bundibugyo (BDBV) outbreak, DR Congo

**forecast_date:** 2026-10-06 (pipeline runtime contract)
**Information cutoff:** 2026-10-06T00:00:00Z
**Output:** `/home/user/Ebola-Forecast-Claude-all-data/forecasts/numbers/2026-10-06.csv` (16 rows, DRC only)
**Prior (not copied; scored in §2):** `reasoning/2026-09-29_numbers-forecast.md` and
`forecasts/numbers/2026-09-29.csv`. No `prior_forecasts/` mount this run.

**Headline — the decline has stalled and partly reversed, and the discriminating test now points the
other way.** Last week I concluded the fall was real because positivity was dropping on a *growing*
laboratory denominator. This week the opposite holds: the national 7-day confirmed-case total has
risen on **eight consecutive days**, from a trough of **375 (25 Sep)** to **453 (2 Oct)**, +20.8 %,
while national samples/day **fell** ~10 % and national positivity **rose from 13.6 % to 16.8 %**
(20.4 % on the anchor day). North Kivu is in clear growth (cases/day 17.3 → 22.3, positivity
9.8 % → 15.6 %, 28.4 % on 2 Oct, a newly affected zone Alimbongo, and on 2 October NK out-reported
Ituri for the first time, 33 to 28). Ituri is flat, not falling (34.6 → 35.8 cases/day, positivity
16.5 % → 18.2 %). Response capacity is deteriorating (a team strike in **Bunia**, NK reporting
completeness down to **81.0 %**, contact follow-up **73.1 %**, an ERVEBO stock-out in Ituri on 30 Sep).
I therefore centre on a **plateau**: a four-week geometric growth of **≈0.993/week**, i.e. the current
~453/week level roughly persisting, with deaths tracking at a same-window ratio of **0.482 → 0.490**.

**Basis:** reported **laboratory-confirmed** cases and **confirmed** deaths only
(`national_cumulative_confirmed_cases`, `national_cumulative_confirmed_deaths`). Suspected/probable
excluded: `national_cumulative_suspected_deaths` still stops at **2026-07-11** and
`national_cumulative_suspected_cases` at **2026-08-04** (`DRC_numerical_data_daily_metadata.json`), so
no suspected-series forecast is defensible.

**Scope.** This forecasts reported *counts* for DRC only. It is **not** a forecast of curve-shape
change, of spillover, or of under-ascertainment. Uganda is `ended` in `spread_summary.json` and
contributes nothing to these 16 rows.

---

## 1. Sources actually read this run

| File | What I took from it |
|---|---|
| `data/processed/DRC_numerical_data_daily.csv` | DRC daily cumulative confirmed cases/deaths/recoveries, 2026-05-14 → **2026-10-02**. Six new rows since last run: 09-27 **8116/3924/2088**, 09-28 **8171/3954/2105**, 09-29 **8224/3982/2121**, 09-30 **8300/4018/2162**, 10-01 **8376/4042/2182**, 10-02 **8442/4080/2213**. No negative daily steps. The 2026-09-16 deaths cell (3605), which had regressed to blank last run, is **restored**, so no interpolation is needed anywhere this run |
| `data/processed/DRC_numerical_data_daily_metadata.json` | Provenance (INSP sitreps via the INRB-UMIE/BDBV2026-Data GitHub CSVs). GitHub CSVs `latest_date` **2026-10-02**, `latest_value` **8442 / 4080 / 2213**, isolation **846** — matching the combined CSV exactly, so the anchor row is a direct GitHub value, not a fallback parse. `insp_fallback` is for **2026-10-01** (SitRep **N°141**, `https://insp.cd/sitrep-n141-mve-bdbv-01-10-2026/`, `downloaded_report: false`) with `values: {}` — it added nothing, and the 10-01 row came from GitHub. No new `insp_gap_fallbacks` and no new `github_parser_conflicts` in the forecast-relevant window |
| `data/spread-summaries/spread_summary.json` | Day-by-day INSP/WHO narrative to **2026-10-02**. DRC record `status: "active"`, `last_confirmed_case_date 2026-10-02`. Daily national sitrep lines N°135–N°141 (26 Sep – 2 Oct) with province splits and community/intra-CTE death splits (§1a(ii)); **SitRep N°141 (2 Oct): 66 new confirmed cases — North Kivu 33, Ituri 28, Haut-Uélé 3, Tshopo 2 — including 22 community deaths confirmed by post-mortem swab, plus 16 intra-CTE confirmed deaths (38 confirmed deaths of the day); cumulative 8,442 confirmed cases and 4,080 confirmed deaths (CFR 48.3 %), 2,213 recovered; of 323 samples analysed, 66 positive (20.4 % positivity); one newly affected health zone, Alimbongo in North Kivu (4 confirmed cases including 2 deaths), taking the national count to 64 of 167 health zones (38.3 %) in seven provinces.** Province records: **Ituri 6,370 / 2,933 (CFR 46.0 %), 28 of 36 zones, with a further 493 confirmed deaths still to be allocated by health zone; North Kivu 1,657 / 979 (CFR 59.1 %), 17 of 34 zones (50.0 %) after Alimbongo.** WHO external situation report **19** (data as of 20 Sep) remains the latest WHO weekly in the repo — **no report 20** — so WHO's 21-day measures are unchanged from last run (national −5.0 %, Ituri −25.8 %, Haut-Uélé −18.3 %, Nord-Kivu +72.7 %, Bunia −29.5 %, Rwampara −45.3 %, Nizi −48.6 %, Mongbwalu +79.5 %, Butembo +35.9 %, Katwa −4.3 %) |
| `data/npi-summaries/npi_summary.json` | **National and provincial samples analysed and positives, every day 26 September – 2 October** — the discriminating series (§4c); national alert cascade daily to 2 Oct; contact follow-up daily to 2 Oct (**73.1 % on 2 Oct**, 23,876/32,654, down from 81.3 %); Ituri safe-burial pillar 27 Sep – 2 Oct (87/82/82/76/92/69 alerts with **19, —, 15, —, 27, 10 bodies unswabbed**); points of entry 100 % functional throughout, 245,383–275,103 travellers/day at 97.0–97.9 % screening; IPC ring opening in North Kivu 84.0 % → 60.0 % |
| `data/pharma-summaries/pharma_summary.json` | Daily beds/occupancy/admissions to **2 Oct**. **Ituri 380 → 368 → 381 → 392 → 398 → 394 → 380→378 patients for 1,015 beds (37.2–39.2 % occupancy)**, 31 patients critical on 2 Oct; **North Kivu 328 → 366 → 365 → 360 → 383 → 364 hospitalised, only 261 of them in standards-compliant structures (63.0 % ETC occupancy)**, 79 admissions against 98 exits on 2 Oct. Vaccination: Ituri cumulative **602 (28 Sep) → 731 (29 Sep) → 817 (30 Sep)**, with a **temporary ERVEBO stock-out halting vaccination in Ituri on 30 September**; Bas-Uélé **1,147 vaccinated (8.7 % of a 13,202 target)** by 2 Oct, compassionate vaccination starting at Aketi (1 Oct, 11 people) and Viadana (2 Oct, 13 people) |
| `data/context-summaries/context_summary.json` | **2 Oct: INSP attributes insufficient ring opening in Ituri (53.8 %, 21 of 39) to a want of teams at Komanda, Mangala and Mandima and to a strike of the teams at Bunia** — a strike now in the provincial capital. **2 Oct: national reporting completeness 93.9 % (93/99), Ituri 96.7 %, but North Kivu falling to 81.0 % (17 of 21).** 1 Oct: 12 further Congolese health workers recorded infected within two reporting days, and the indicator was not reported at all on 2 Oct. Continuing unswabbed bodies and no IPC kits to case households in Ituri |
| `data/web_research/effectiveness_summary.json` | 27 Sep (data to 22 Sep): health ministry still describing a "globally favourable" national evolution; 28 Sep: the same two-speed framing persists — national aggregate improving while North Kivu and the newly seeded border zones deteriorate. **30 Sep: US funding reductions reported as affecting laboratory capacity that had been important for outbreak detection** (input-side constraint, not a measured transmission effect). 28 Sep: WHO says the country is running out of health workers, with repeated strikes over delayed pay; Africa CDC counts 50 health-worker deaths. 27 Sep: Bunia vaccination 135 doses/day against a 300/day target. 28 Sep: medical unions list failures in the Tshopo response after Dr Victor Kingombe's death |
| `data/web_research/other_findings_summary.json` | Independent corroboration of the series at four September dates (7,773/3,759 on 21 Sep; 7,890/3,799 on 23 Sep; 7,946/3,833 on 24 Sep; 8,067/3,901 on 26 Sep), all matching the CSV to the unit. WHO's statement that the outbreak is on track to surpass West Africa 2014–16 in cumulative size. Contact-tracing denominator problem (~420,000 contacts expected, ~30,000 listed). New 180-day multisectoral plan approved 26 Sep; US$267 m (US), US$175 m + planned US$80 m (World Bank), C$36 m (Canada) |
| `data/web_research/acceptance_summary.json` | Latest items end 29 Sep: cured discharges at Katwa and Mambowa; the fatal shooting at the Katula cemetery, Beni; a pupil's Ebola death emptying classrooms in Mambasa; denial narratives still active in two territories on 28 Sep; a Butembo political activist beaten to death on 27 Sep |
| `data/web_research/flexible_summary.json` | Historical BDBV case-fatality range **25 %–51 %**; 2007 Uganda BDBV Rt **1.55 (1.02–2.36)** pre-control, **0.50 (0.17–1.15)** post; US CDC branching-process **R0 2.51 (IQI 2.27–2.82)** with **average interval between cases 10–16 days**; the rolling-origin evaluation preprint showing a Gompertz benchmark with 80 % coverage of only 25.9–34.1 % (cases) and 0.0–23.5 % (deaths) — a standing warning against saturating-growth extrapolation and against narrow bands. ACAPS indirect-impact report (28 Sep) and IOM South Sudan flow monitoring (28 Sep) are context only |
| `data/processed/README_bdbv2026_mobility_data.md` | Manifest `checked_at` **2026-07-27T00:18:32Z**, review date 2026-09-17, snapshot **unchanged for a tenth week** (IDP matrices end 2025-12-22; Flowminder March/April 2026). Used qualitatively only; no mobility number enters a DRC-only count forecast |

### 1a. Reconciling the sources

**(i) The anchor is the CSV's own last row and it closes to the unit against two independent voices.**
`DRC_numerical_data_daily.csv` 2026-10-02 = **8,442 / 4,080 / 2,213**; the GitHub metadata
`latest_value` for the same date = **8442 / 4080 / 2213**; and `spread_summary.json`'s quotation of
SitRep N°141 = **8,442 confirmed cases and 4,080 confirmed deaths (CFR 48.3 %) with 2,213 people
recovered**. Crude CFR 4080/8442 = **48.330 %**, printed as 48.3 % ✓. No one-day extension is needed.

**(ii) The whole week closes to the unit, with no dump and no interpolation.**
Daily national confirmations from the sitrep quotations, 27 Sep – 2 Oct:
49 (N°136), 55 (N°137), 53 (N°138), 76 (N°139), 76 (N°140), 66 (N°141).
Cases 8067 +49 = 8116 +55 = 8171 +53 = 8224 +76 = 8300 +76 = 8376 +66 = **8,442**;
sum of increments **375** = 8442 − 8067 ✓.
Daily national confirmed deaths from the same lines (community + intra-CTE):
18+5 = 23, 17+13 = 30, 22+6 = 28, 28+8 = 36, 19+5 = 24, 22+16 = 38.
Deaths 3901 +23 = 3924 +30 = 3954 +28 = 3982 +36 = 4018 +24 = 4042 +38 = **4,080**; sum **179** ✓.
**Provincial splits, 27 Sep – 2 Oct:**
Ituri 27+36+32+43+49+28 = **215** → cumulative 6,155 → **6,370** ✓;
North Kivu 18+12+17+31+23+33 = **134** → 1,523 → **1,657** ✓;
Haut-Uélé 4+5+4+2+3+3 = 21; Tshopo 0+2+0+0+1+2 = 5.
215 + 134 + 21 + 5 = **375** ✓.
Provincial deaths: Ituri 2,834 → 2,933 = **99**; North Kivu 906 → 979 = **73**; residual **7**;
99 + 73 + 7 = **179** ✓.
Community / intra-CTE national death split 27 Sep – 2 Oct: community 18+17+22+28+19+22 = **126**
(70.4 %), intra-CTE 5+13+6+8+5+16 = **53** (29.6 %); 126 + 53 = 179 ✓. Last week the split was
62.9 % / 37.1 %, so **the community share of confirmed deaths has risen 7.5 points** — more of the
confirmed-death flow is now post-mortem community confirmation, i.e. deaths that never reached care.
**No harmonisation dump anywhere in the week.**

**(iii) The laboratory positives equal the confirmations, day by day.** National positives from
`npi_summary.json` (78, 49, 55, 53, 76, 76, 66 for 26 Sep – 2 Oct) are *identical* to the national new
confirmations in `spread_summary.json`, and the provincial positives match the provincial new-case
counts to the unit (Ituri 57, 27, 36, 32, 43, 49, 28; North Kivu 17, 18, 12, 17, 31, 23, 33). Two
independently summarised pillars agree, so the case series and the denominator series in §4c are
mutually consistent.

**(iv) The one in-repo disagreement, and how it is treated.** The health ministry's "globally
favourable evolution" (27 Sep) rests on data **to 22 September** and WHO's 21-day measures end
**20 September**; both therefore pre-date the entire rebound documented here. Where windows overlap the
sources agree exactly (WHO's 7,733 / 3,732 as of 20 Sep is identical to the CSV row for 2026-09-20).
I treat the ministry/WHO statements as correct for their windows and the INSP daily series as the
newer evidence, and I note the disagreement rather than suppress it: **a reader comparing this
forecast with the 27 September ministry statement will see opposite directions, and the reason is a
ten-day difference in data cut-off.**

**(v) A reporting caution that cuts one way.** North Kivu's reporting completeness fell to **81.0 %
(17 of 21)** on 2 October against 96.7 % in Ituri. A completeness catch-up would *add* cases to NK,
not remove them, so this is an upside risk carried in the upper paths, not a reason to discount the
observed rise.

## 2. Scoring the prior run (2026-09-29; its +1 horizon was 2026-10-04)

The prior anchored at 2026-09-26 (8,067 / 3,901) and its +1 was Sunday **4 October**, an 8-day
increment (27 Sep – 4 Oct). The repo series stops at **2 October**, so I score the 6 observed days and
carry two estimated days.

Observed 27 Sep – 2 Oct = **375 cases, 179 deaths**.
Carry for 3 October (Sat) and 4 October (Sun). Day-of-week indices computed in §4e from the last three
weeks are Sat **1.174** and Sun **0.885** of the daily mean. At the latest 7-day level of 453/week
(64.7/day) that is 76 and 57 ≈ **133 cases**; at the latest death:case ratio of ~0.49, ≈ **65 deaths**.
So the 8-day realisation is ≈ **508 cases** and ≈ **244 deaths**; cumulative ≈ **8,575 / 4,145**.

| Quantity (4 Oct, 8 d) | Prior median | lo50–hi50 | lo90–hi90 | Observed 27 Sep – 2 Oct + est. 3–4 Oct | Verdict |
|---|---|---|---|---|---|
| DRC cases new | 400 | 360–445 | 305–580 | 375 + ≈ 133 = **≈ 508** | inside 90 %, but **above hi80 (505)** — about **P90** |
| DRC cases cumulative | 8,467 | 8,427–8,512 | 8,372–8,647 | **≈ 8,575** | ≈ P90 |
| DRC deaths new | 202 | 177–232 | 143–316 | 179 + ≈ 65 = **≈ 244** | inside 90 %, above hi50 — about **P81** |
| DRC deaths cumulative | 4,103 | 4,078–4,133 | 4,044–4,217 | **≈ 4,145** | ≈ P81 |

**A clear under-forecast on cases, and the first one in the declining phase.** Ten-round record of the
central weekly growth assumption:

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
| 2026-09-22 | 0.96 | 0.837 | **high**, 1.147× |
| **2026-09-29** | **0.890** | **≈ 1.13** (7-day-equivalent 509 × 7/8 = 445 against the 395 anchor week) | **low**, 0.79× |

Five high, five low. The instructive point is not the sign but the **mechanism**: in every single miss,
the error came from extrapolating the most recent one-week ratio as if it were the trend. Last run I
set the median at the ensemble *mean* (0.889) precisely to avoid over-reacting to a 0.837 — but the
ensemble itself was dominated by estimators fitted through a trough. The 395 of the week to
26 September, and especially the 375 rolling minimum of 25 September, were a **local minimum produced
in part by a mid-week laboratory dip**, not a new level.

**Five changes made as a result.**
1. **The level, not the last ratio, is the primary object.** I now set the central path as "the latest
   complete 7-day window persists" and derive the implied g from that, rather than compounding a
   single estimated ratio. The four-week median total (1,945 cases over 30 days = **64.8/day**) is
   almost exactly the observed last-7-day rate (**64.7/day**).
2. **The ensemble is enlarged to eleven and explicitly split by window length** (§4d), with the median
   placed between the ensemble median (0.983) and mean (1.003) rather than at either, because the
   short-window members now all read the same rebound and the long-window members all read the same
   pre-trough decline. Neither cluster is trustworthy alone.
3. **Interval widths raised substantially.** Realised weekly log-SD of 7-day windows rose
   **0.1303 → 0.1773**; ensemble trend SD rose **0.0898 → 0.1136**. Delivered effective σ goes
   **0.16/0.235/0.31/0.385 → 0.19/0.235/0.315/0.415**, and the cumulative 90 % width at +4 goes from
   14.1 % to **20.6 %** of the median.
4. **The death:case ratio is set on a clean non-overlapping window** (0.477 over 27 Sep – 2 Oct)
   rather than on a 7-day window contaminated by the 26 September post-mortem batch (0.503), and then
   nudged up for the North Kivu mix shift: **0.482 → 0.490**, replacing last run's 0.505 → 0.490.
5. **The upper add-on is retained but trimmed** (§4h): the symmetric σ is now wide enough that a large
   add-on would push P95 implausibly far above the outbreak's own historical peak daily rate.

## 3. Frame

* **Weekly reporting week-ending = Sunday. Re-verified from first principles.** 2024-01-01 was a
  Monday; 2024 is a leap year (366 d, 366 mod 7 = 2) → 2025-01-01 Wednesday; 2025 = 365 d (mod 7 = 1)
  → **2026-01-01 Thursday**. Day-of-year of 2026-10-02 = 31+28+31+30+31+30+31+31+30+2 = **275**;
  (275−1) mod 7 = 274 mod 7 = 1; Thursday + 1 = **Friday**, so the anchor is a **Friday**.
  2026-10-11 has doy 284; (284−1) mod 7 = 283 mod 7 = 3; Thursday + 3 = **Sunday** ✓; the same
  remainder 3 holds for 10-18 (doy 291), 10-25 (298) and 11-01 (305) ✓. forecast_date 2026-10-06 is
  doy 279, (279−1) mod 7 = 5 → **Tuesday** ✓. Corroboration: WHO external situation reports 18 and 19
  carry data "as of" 13 September (doy 256, remainder 3) and 20 September (263, remainder 3) — both
  Sundays ✓.
* **Anchor.** `anchor_date` = **2026-10-02**, the latest date in the DRC series on or before the
  cutoff. `anchor` = **8,442 confirmed cases** and **4,080 confirmed deaths**. Supporting detail at
  that date: crude CFR **48.33 %**, recoveries **2,213**, 846 patients in isolation, **64 of 167
  health zones (38.3 %) in seven provinces**, Ituri 6,370/2,933, North Kivu 1,657/979.
* **Horizons** (the first four Sundays strictly after 2026-10-06): **+1 = 2026-10-11,
  +2 = 2026-10-18, +3 = 2026-10-25, +4 = 2026-11-01**, with `days_from_anchor` = **9 / 16 / 23 / 30**.
* **Bridging interval.** `new` at **+1 spans 9 days (3 October – 11 October inclusive)** — two days
  longer than a week, because the anchor is a Friday and the forecast date is a Tuesday. `new` at
  +2/+3/+4 spans the clean 7 days ending on the horizon date (12–18 Oct, 19–25 Oct, 26 Oct – 1 Nov).
  Note that 3–5 October have already occurred in real time but **no value for them exists anywhere in
  this repository**, so they are forecast like the rest of the window.
* **Country.** DRC only. `spread_summary.json` carries Uganda as `ended`; France and Germany are
  single exported/medevac records with no in-country chain. Haut-Uélé, Tshopo, Bas-Uélé, Sud Ubangi
  and South Kivu are DRC transmission settings with no independent series and sit inside the national
  total.

## 4. The arithmetic

### 4a. Weekly-new confirmed, two ways

**Friday-to-Friday 7-day differences** (all observed; the anchor is a Friday, so these are the
windows that end exactly at the anchor):

| 7 days ending (Fri) | Cases | cases/day | Deaths | deaths/day | death:case |
|---|---|---|---|---|---|
| 2026-08-14 | 4843−4209 = **634** | 90.6 | 2272−1916 = **356** | 50.9 | 0.562 |
| 2026-08-21 | 5458−4843 = **615** | 87.9 | 2606−2272 = **334** | 47.7 | 0.543 |
| 2026-08-28 | 5945−5458 = **487** | 69.6 | 2862−2606 = **256** | 36.6 | 0.526 |
| 2026-09-04 | 6522−5945 = **577** | 82.4 | 3134−2862 = **272** | 38.9 | 0.471 |
| 2026-09-11 | 7113−6522 = **591** | 84.4 | 3437−3134 = **303** | 43.3 | 0.513 |
| 2026-09-18 | 7614−7113 = **501** | 71.6 | 3676−3437 = **239** | 34.1 | 0.477 |
| 2026-09-25 | 7989−7614 = **375** | 53.6 | 3852−3676 = **176** | 25.1 | 0.469 |
| **2026-10-02** | 8442−7989 = **453** | **64.7** | 4080−3852 = **228** | **32.6** | **0.503** |

Week-on-week case ratios: 501/591 = 0.848, 375/501 = **0.749**, then 453/375 = **1.208**.
Death ratios: 239/303 = 0.789, 176/239 = 0.736, then 228/176 = **1.295**.

**Sunday-to-Sunday cumulative differences** (the reporting week; 4 Oct not yet in the repo):

| Week ending (Sun) | Cases | Deaths |
|---|---|---|
| 2026-08-30 | 6100−5584 = **516** | 2950−2680 = **270** |
| 2026-09-06 | 6686−6100 = **586** | 3226−2950 = **276** |
| 2026-09-13 | 7258−6686 = **572** | 3510−3226 = **284** |
| 2026-09-20 | 7733−7258 = **475** | 3732−3510 = **222** |
| 2026-09-27 | 8116−7733 = **383** | 3924−3732 = **192** |

**The 7-day rolling case total, day by day** (`cum(t) − cum(t−7)`), from the 12 September peak:

596 (12 Sep), 572, 588, 561, 533, 519, 501 (18 Sep), 472, 475, 428, 416, 415, 405, **375 (25 Sep)**,
395, 383, 398, 404, 410, 430, **453 (2 Oct)**.

The trough is **375 on 25 September**; the series has risen on **eight of the last nine days** and is
**+20.8 %** off the trough, though still **−24.0 %** below the 12 September peak of 596.

The death 7-day rolling total: 300 (12 Sep), 284, 278, 267, 256, 241, 239 (18 Sep), 224, 222, 214,
202, 191, 194, **176 (25 Sep)**, 202, 192, 195, 203, 219, 209, **228 (2 Oct)** — the same trough on
25 September and the same rebound, **+29.5 %**.

### 4b. Where the rebound comes from — the structural decomposition

Non-overlapping comparison, because the windows differ in length (7 days to 26 Sep, 6 days to 2 Oct):

| Province | 7 d to 26 Sep (cases/day) | 6 d, 27 Sep – 2 Oct (cases/day) | daily-rate ratio | share of last 7 d |
|---|---|---|---|---|
| **Ituri** | 242 → **34.6** | 215 → **35.8** | **1.035** | 60.0 % |
| **North Kivu** | 121 → **17.3** | 134 → **22.3** | **1.292** | 33.3 % |
| Haut-Uélé + Tshopo + Bas-Uélé + Sud Ubangi | 32 → **4.57** | 26 → **4.33** | 0.948 | 6.6 % |
| **National** | 395 → **56.4** | 375 → **62.5** | **1.108** | 100 % |

(Shares in the last column are from the clean 7-day window ending at the anchor: Ituri 6,370 − 6,098 =
**272**, North Kivu 1,657 − 1,506 = **151**, other 453 − 272 − 151 = **30**; 272/453 = 60.0 %,
151/453 = 33.3 %, 30/453 = 6.6 %. North Kivu's share has risen from 30.6 % to 33.3 % in one week and
its daily rate by 29 %.)

**The rebound is North-Kivu-led but not North-Kivu-only.** Ituri stopped falling (+3.5 % on the daily
rate after −18.8 % the week before); the smaller provinces are flat. On 2 October **North Kivu
reported more confirmed cases than Ituri for the first time in the outbreak (33 against 28)**, and the
province crossed into its **17th of 34 health zones** with Alimbongo.

WHO external situation report 19 (data as of 20 September) is unchanged from last run and is now
13 days stale; its national −5.0 %/21 days and Ituri −25.8 %/21 days measure a window that ends before
the trough, and its Nord-Kivu **+72.7 %/21 days** now looks like the measure that aged best.

### 4c. Is the rebound real, or a testing/reporting artifact? (the discriminating test)

**Laboratory denominators, read day by day from `npi_summary.json` for 26 September – 2 October and
set against the 20–26 September window read last run.**

*National (new this run — last run could only compare Ituri + North Kivu):*

| Window | Samples | Positives | Samples/day | Positivity |
|---|---|---|---|---|
| 20 – 26 Sep (7 d) | 2,902 | 395 | 414.6 | **13.6 %** |
| **27 Sep – 2 Oct (6 d)** | 270+380+328+474+452+323 = **2,227** | 49+55+53+76+76+66 = **375** | **371.2** | **16.8 %** |

*Ituri:*

| Window | Samples | Positives | Samples/day | Positivity |
|---|---|---|---|---|
| 13 – 19 Sep | 1,311 | 298 | 187.3 | 22.7 % |
| 20 – 26 Sep | 1,464 | 242 | 209.1 | 16.5 % |
| **27 Sep – 2 Oct** | 137+200+175+209+291+171 = **1,183** | 27+36+32+43+49+28 = **215** | **197.2** | **18.2 %** |

*North Kivu:*

| Window | Samples | Positives | Samples/day | Positivity |
|---|---|---|---|---|
| 13 – 19 Sep | 1,095 | 133 | 156.4 | 12.1 % |
| 20 – 26 Sep | 1,233 | 121 | 176.1 | 9.8 % |
| **27 Sep – 2 Oct** | 109+140+124+230+142+116 = **861** | 18+12+17+31+23+33 = **134** | **143.5** | **15.6 %** |

**The verdict reverses last week's.** Last week positivity fell on a growing denominator, which cannot
be manufactured by detection contraction, so I called the fall real. This week **positivity rises on a
shrinking denominator in both major provinces and nationally**: national samples/day −10.5 % with
positivity +23.7 %; Ituri −5.7 % / +10.3 %; North Kivu **−18.5 % / +59 %**. Reported cases =
positivity × samples; here positivity is doing all the work and more. A rising positive fraction on
fewer tests is the signature of **transmission outrunning detection**, not of detection expansion.
The single-day extremes point the same way: 2 October national positivity **20.4 %** (the highest
since mid-September) and North Kivu **28.4 %** on only 116 samples.

**Second leg — the surveillance funnel.** Alerts 27 Sep – 2 Oct: 1,812, 2,621, 1,971, —, 2,402,
2,493; verification 98.2–99.9 % (against 89.1 % on 26 Sep). Validated suspected cases 283, 420, 334,
—, 514, 405 — the 514 of 1 October is the highest in the record I have read, and transfers to transit
or treatment centres ran 115, 241, 218, —, 255, 207. **The funnel is widening at the same time as
positivity rises**, which is consistent with more true cases, not with a reporting artifact.

**Third leg — the detection-ceiling diagnostic now reads "ceiling".** The community share of confirmed
deaths rose **62.9 % → 70.4 %**: more than seven in ten confirmed deaths in the last week were people
confirmed post-mortem in the community, who by definition were never captured alive by surveillance.
Ituri continued to leave bodies unswabbed (19 on 27 Sep, 15 on 29 Sep, **27 on 1 Oct**, 10 on 2 Oct)
for want of inputs and teams or because of refusals; each unswabbed death is an unconfirmed case.
Contact follow-up fell to **73.1 % on 2 October**. North Kivu's own reporting completeness fell to
**81.0 %**.

**Fourth leg — response capacity is deteriorating, which cuts both ways.**
* **A strike of the teams at Bunia** on 2 October, cited by INSP as a direct cause of Ituri's ring
  opening falling to 53.8 % (21 of 39) — the Ituri capital now joins Beni (strike from 21 September)
  and the Haut-Uélé points of control (on strike since mid-August).
* A **temporary ERVEBO stock-out halted vaccination in Ituri on 30 September**.
* **US funding reductions reported on 30 September as affecting laboratory capacity** that had been
  important for outbreak detection — a plausible proximate cause of the falling sample volumes.
* 12 further health-worker infections in two reporting days to 1 October, and the indicator not
  reported at all on 2 October; Africa CDC's count of 50 health-worker deaths; WHO's statement that
  the country is running out of health workers.

Lower detection capacity **suppresses** the reported count while **raising** true transmission; the
net effect on the reported series is ambiguous in the short run and upward in the medium run, which is
one reason the median is a plateau rather than a renewed rise, and why the upper tail is fat.

**Counter-evidence that stops me projecting the full +20.8 % forward.**
1. **One week is one week, and this forecaster's dominant failure is extrapolating it** (§2).
2. **Ituri's large zones are measurably down** on WHO's 21-day frame — Bunia −29.5 %, Rwampara
   −45.3 %, Nizi −48.6 % — and nothing in the daily data contradicts those specific zone measurements;
   Ituri's rebound is a flattening, not a rise (+3.5 % on the daily rate).
3. **Bed pressure has not re-tightened.** Ituri ran 37.2–39.2 % of 1,015 beds all week and ended on
   378 patients after 74 admissions against 90 exits; North Kivu's standards-compliant occupancy was
   **63.0 % on three of the last four days** after the Butembo expansion, with 364 hospitalised on
   2 October after 79 admissions against 98 exits. A genuine explosive resurgence would show here
   first, and does not yet.
4. **Recoveries are running at 23.8/day** (2,070 → 2,213 in six days) and the resolved-case CFR eased
   **65.33 % → 64.83 %**.
5. **Long-window estimators are all still below 1.0** (#1 0.867, #5 0.945, #6 0.871, #8 0.983 in §4d),
   and the 3-week block comparison is 0.940.
6. **Vaccination cannot be credited, but neither can it be blamed.** Ituri's cumulative was 817 doses
   on 30 September against a provincial caseload of 6,293; Bas-Uélé 1,147 (8.7 % of target); Bunia was
   running 135 doses/day against a 300/day target; in-repo evidence on Ervebo cross-protection against
   Bundibugyo is animal-challenge evidence only, and BDBV-specific candidates (Oxford ChAdOx1, Moderna
   mRNA) are Phase I. **No vaccine effect enters the median**; it supports P05–P15 at +3/+4 only.

### 4d. Central growth — an ensemble of eleven

All computed here, by hand, from in-repo data. Arithmetic for the fits is given below the table.

| # | Framing | window | g/week |
|---|---|---|---|
| 1 | Log-linear fit to the 7-day rolling total, **21 days** (12 Sep – 2 Oct), slope −0.0204635/day | long | **0.867** |
| 2 | Log-linear fit to the 7-day rolling total, **14 days** (19 Sep – 2 Oct), slope −0.0055940/day | medium | **0.962** |
| 3 | Log-linear fit to the 7-day rolling total, **7 days** (26 Sep – 2 Oct), slope +0.0240080/day | short | **1.183** |
| 4 | Log-linear fit to five **Friday** weeks 577, 591, 501, 375, 453, slope −0.09387/wk | medium | **0.910** |
| 5 | Log-linear fit to eight **Friday** weeks 634, 615, 487, 577, 591, 501, 375, 453, slope −0.0561617/wk | long | **0.945** |
| 6 | Non-overlapping **14-day blocks**: 1,092 (5–18 Sep) → 828 (19 Sep – 2 Oct), ratio 0.758242 over 2 wk | medium | **0.871** |
| 7 | Last **Friday-week ratio** 375 → 453 | short | **1.208** |
| 8 | **WHO report 19 national 21-day** measure, −5.0 % (data to 20 Sep) | long, stale | **0.983** |
| 9 | **Structural, WHO 21-day province rates** × current shares: 0.600×0.905 + 0.333×1.200 + 0.066×0.94 | long, stale | **1.005** |
| 10 | **Structural, last-week province daily-rate ratios** × current shares: 0.600×1.035 + 0.333×1.292 + 0.066×0.948 | short | **1.114** |
| 11 | **Structural, two-week province geometric ratios** × current shares: 0.600×0.955 + 0.333×1.066 + 0.066×0.855 | medium | **0.985** |

Worked arithmetic for **#1**: n = 21, x = 0…20, x̄ = 10, Σ(x−x̄)² = 2×385 = 770. Rolling totals 596,
572, 588, 561, 533, 519, 501, 472, 475, 428, 416, 415, 405, 375, 395, 383, 398, 404, 410, 430, 453;
logs 6.390241, 6.349139, 6.376727, 6.329721, 6.278521, 6.251904, 6.216606, 6.156979, 6.163315,
6.059123, 6.030685, 6.028278, 6.003887, 5.926926, 5.978886, 5.948035, 5.986452, 6.001415, 6.016157,
6.063785, 6.115892; Σy = **128.672674**; Σxy = **1270.969863**; Σ(x−x̄)(y−ȳ) = 1270.969863 −
10×128.672674 = **−15.756877**; slope = −15.756877/770 = −0.0204635/day; ×7 = −0.143245 →
g = e^(−0.143245) = **0.8665**.
Worked arithmetic for **#2**: n = 14, x̄ = 6.5, Σ(x−x̄)² = 227.5; Σy = 84.479815; Σxy = 547.846162;
Σ(x−x̄)(y−ȳ) = 547.846162 − 6.5×84.479815 = **−1.272636**; slope = −0.0055940/day; ×7 = −0.039158 →
g = **0.9616**.
Worked arithmetic for **#3**: n = 7, x̄ = 3, Σ(x−x̄)² = 28; Σy = 42.110622; Σxy = 127.004089;
Σ(x−x̄)(y−ȳ) = 127.004089 − 3×42.110622 = **+0.672223**; slope = +0.0240080/day; ×7 = +0.168056 →
g = **1.1830**.
Worked arithmetic for **#4**: logs 6.357842, 6.381816, 6.216606, 5.926926, 6.115892; x̄ = 2,
Σ(x−x̄)² = 10; Σ(x−x̄)(y−ȳ) = −0.9387; slope = −0.09387/wk → g = e^(−0.09387) = **0.9104**.
Worked arithmetic for **#5**: logs 6.452049, 6.421622, 6.188264, 6.357842, 6.381816, 6.216606,
5.926926, 6.115892; x̄ = 3.5, Σ(x−x̄)² = 42; Σy = 50.061017; Σxy = 172.854770; Σ(x−x̄)(y−ȳ) =
172.854770 − 3.5×50.061017 = **−2.358790**; slope = −0.0561617/wk → g = **0.9454**.
Worked arithmetic for **#6**: 7614 − 6522 = 1,092; 8442 − 7614 = 828; 828/1092 = 0.758242;
√0.758242 = **0.8708**.
Worked arithmetic for **#11**: Ituri 7-day totals 298 (to 19 Sep) → 242 → 272, so 272/298 = 0.9128,
√ = **0.9554**; North Kivu 133 → 121 → 151, so 151/133 = 1.1353, √ = **1.0655**; other 41 → 32 → 30,
so 30/41 = 0.7317, √ = **0.8554**; 0.600×0.9554 + 0.333×1.0655 + 0.066×0.8554 = 0.573240 + 0.354812 +
0.056456 = **0.98451**.

Sorted: 0.867, 0.871, **0.910, 0.945, 0.962, 0.983**, 0.985, 1.005, 1.114, 1.183, 1.208.
**Median of the eleven = 0.983; mean = 1.003.**

The ensemble is bimodal again, but the poles have swapped places. The three short-window members
(#3 1.183, #7 1.208, #10 1.114) are all measuring the *same* eight-day rebound off the same trough and
are therefore nearly one observation, not three. The four long/stale members (#1 0.867, #5 0.945,
#8 0.983, #9 1.005) all average through the pre-trough decline and lag any turn by construction, and
#8/#9 rest on data that stop on 20 September. The medium-window members (#2 0.962, #4 0.910, #6 0.871,
#11 0.985) straddle the turn. **This is exactly the configuration in which placing the median at
either pole has failed before**, which is why it is placed between the ensemble median and mean.

### 4e. Right-truncation and day-of-week — quantified, and neutral this time

Daily confirmations by day of week over the last three weeks:

| | Sun | Mon | Tue | Wed | Thu | Fri | Sat |
|---|---|---|---|---|---|---|---|
| 13–19 Sep | 58 | 87 | 59 | 71 | 66 | 73 | 58 |
| 20–26 Sep | 61 | 40 | 47 | 70 | 56 | 43 | 78 |
| 27 Sep – 2 Oct | 49 | 55 | 53 | 76 | 76 | 66 | — |
| **mean** | 56.0 | 60.7 | 53.0 | 72.3 | 66.0 | 60.7 | 74.3 |
| **index** (÷ 63.3) | 0.885 | 0.959 | 0.837 | **1.142** | 1.042 | 0.959 | **1.174** |

Sum of the seven means = 443, consistent with the recent weekly level. The anchor day (2 October,
Friday) produced 66 against a Friday mean of 60.7 — **8.7 % above**, i.e. slightly high but
unremarkable, and in line with the week's own elevated level. **There is no downward truncation to
correct and no large upward batch**: the 22 community-death confirmations of 2 October are close to
the week's mean of 21, unlike the 34-vs-18 spike on 26 September that distorted last week's anchor.

Two cross-checks on the entering level:
* Last 7 days (a complete week, no day-of-week bias): **453**.
* Last 6 days (27 Sep – 2 Oct, day-of-week weights summing to 5.824 of 7): 375 × 7/5.824 = **450.7**.
* Last 3 days (Wed/Thu/Fri, weights 1.142+1.042+0.959 = 3.143 of 7): 218 × 7/3.143 = **485.5**.

I take **453/week (64.7/day)** as the level entering the window and let the +1 growth factor carry the
mild upward momentum in the last three days, rather than adopting the 485 implied by three days.

### 4f. Central path for cases

Level entering the window: **r₀ = 453/week = 64.7/day**.

**Structural central path**, which is what fixes the shape (7-day blocks):

| Block | Ituri (g) | North Kivu (g) | Other (g) | Total | implied national g |
|---|---|---|---|---|---|
| observed, 7 d to 2 Oct | 272 | 151 | 30 | **453** | — |
| B1 (3–9 Oct) | 261 (0.96) | 169 (1.12) | 29 (0.98) | 460 | 1.015 |
| B2 (10–16 Oct) | 251 (0.96) | 183 (1.08) | 29 (0.98) | 462 | 1.005 |
| B3 (17–23 Oct) | 238 (0.95) | 192 (1.05) | 28 (0.98) | 457 | 0.991 |
| B4 (24–30 Oct) | 226 (0.95) | 196 (1.02) | 28 (0.98) | 446 | 0.975 |
| B5 (31 Oct – 6 Nov) | 215 (0.95) | 196 (1.00) | 27 (0.98) | 428 | 0.960 |

*Ituri at 0.95–0.96/week.* Its last observed daily-rate ratio is **1.035** and its two-week geometric
**0.955**; WHO's 21-day rate is 0.905 but ends 20 September. Positivity is rising (16.5 % → 18.2 %)
and the Bunia team strike plus 27 unswabbed bodies on 1 October argue that the reported figure is, if
anything, suppressed. Against that, Bunia −29.5 %, Rwampara −45.3 % and Nizi −48.6 % are real
zone-level declines and bed occupancy is stable at 37–39 %. A slow decline of 4–5 %/week is the
compromise — above last run's 0.87–0.88, which the data refuted.

*North Kivu at 1.12 → 1.00.* Its last observed daily-rate ratio is **1.292** and its two-week
geometric **1.066**; WHO's 21-day rate is **1.200**. The province added Alimbongo, reached 17 of 34
zones, ran 28.4 % positivity on the last day, and out-reported Ituri on 2 October. But 1.29/week
cannot persist: the province is already at 63 % ETC occupancy with 103 patients outside standard
structures, and its reporting completeness (81.0 %) is itself a ceiling. I decelerate it to flat by
the fourth week.

*Other at 0.98.* Haut-Uélé steady at ~3.5/day, Tshopo sporadic, Bas-Uélé and Sud Ubangi near zero, but
two new border zones were seeded in the last month and Bas-Uélé still has no standards-compliant
treatment centre.

**Headline central growth.** Four-week geometric of the structural total: (446/453)^(1/4) =
e^(ln 0.98455 / 4) = e^(−0.015570/4) = e^(−0.003893) = **0.9961/week**. The delivered median path
(below) works out at **0.993/week**, i.e. between the ensemble median (0.983) and mean (1.003) and
well inside the medium-window cluster.

**Mapping 7-day blocks onto the horizon windows** (the anchor is a Friday, the horizons are Sundays,
so every window straddles two blocks):

| Horizon | window | days | composition | increment |
|---|---|---|---|---|
| +1 (to 11 Oct) | 3–11 Oct | **9** | all of B1 (3–9 Oct) = 460, plus 2 days of B2 at 462/7 = 66.0/day = 132 | 592 → **590** |
| +2 (to 18 Oct) | 12–18 Oct | 7 | 5 days of B2 (330.0) + 2 days of B3 at 65.3/day (130.6) | 460.6 → **460** |
| +3 (to 25 Oct) | 19–25 Oct | 7 | 5 days of B3 (326.5) + 2 days of B4 at 63.7/day (127.4) | 453.9 → **455** |
| +4 (to 1 Nov) | 26 Oct – 1 Nov | 7 | 5 days of B4 (318.5) + 2 days of B5 at 61.1/day (122.2) | 440.7 → **440** |

Cumulative: 8442 + 590 = **9,032**; +460 = **9,492**; +455 = **9,947**; +440 = **10,387**.

Consistency check on the implied 7-day-window ratios: the +1 seven-day equivalent is
590 × 7/9 = **458.9**, so 458.9/453 = **1.013**; 460/458.9 = **1.002**; 455/460 = **0.989**;
440/455 = **0.967**. Four-week geometric (440/453)^(1/4) = e^(−0.029121/4) = **0.9927** ✓.

**Independent day-of-week check on the +1 median.** The nine days 3–11 October are Sat, Sun, Mon, Tue,
Wed, Thu, Fri, Sat, Sun with indices 1.174 + 0.885 + 0.959 + 0.837 + 1.142 + 1.042 + 0.959 + 1.174 +
0.885 = **9.057** day-equivalents = 1.294 weeks; at ~459/week that is **594**, against my 590 ✓.

**The four-week median total is 590 + 460 + 455 + 440 = 1,945 cases over 30 days = 64.8/day, against
the observed last-7-day rate of 64.7/day.** That is the forecast in one sentence: *the current level
persists for a month, with North Kivu's growth almost exactly offsetting Ituri's decline.*

*Why not 1.15–1.21 (the short-window members):* those three members are one observation; the rebound
starts from a trough that was partly a laboratory dip; Ituri's big zones are measurably down; bed
pressure has not re-tightened; and extrapolating the last ratio is precisely this forecaster's
documented failure mode in both directions (§2).
*Why not 0.87–0.91 (the long/medium members):* the decline is contradicted by rising positivity on a
falling denominator in **both** provinces that supply 93 % of the flow, by a widening alert funnel,
by a rising community share of confirmed deaths, by a new health zone, by NK out-reporting Ituri, and
by a response that is visibly losing capacity (Bunia strike, ERVEBO stock-out, laboratory funding
cuts, health-worker depletion). **A turning point is not imposed in either direction: the data
currently support a plateau.**

**Benchmark checks.**
(a) Implied Rt with the US CDC-cited **average interval between cases of 10–16 days** (mid-point
13 d): at +1, r = ln(1.013)/7 = +0.0018451/day → Rt = e^(0.0018451 × 13) = **1.024**; at +4,
r = ln(0.967)/7 = −0.0047951/day → Rt = e^(−0.062336) = **0.940**. A plateau means Rt ≈ 1, which sits
above the health minister's stated 0.9 (15 September, data to mid-September), inside the 2007 Uganda
BDBV post-intervention credible interval (0.50, 0.17–1.15), below the IHR EC's earlier period-average
1.24, and far below the US CDC R0 of 2.51.
(b) **P05 implies Rt ≈ 0.86** and **P95 ≈ 1.12** on the same interval — both inside the 2007
post-intervention interval and below 1.24.
(c) Median daily rate runs **65.6/day at +1 to 62.9/day at +4**, against 64.7/day observed, 85/day at
the mid-September peak and the health minister's "about 80 a day" of 15 September.
(d) At Africa CDC's ~3× under-ascertainment (IHR EC 3–4×), the +4 median cumulative maps to
**≈ 31,200 true cases** (31,200–41,500). Context only; this forecast is of reported counts.

### 4g. Deaths and CFR

Same-window new deaths / new cases on 7-day Friday windows: 0.562, 0.543, 0.526, 0.471, 0.513, 0.477,
0.469, **0.503**. Trailing two-week 404/828 = **0.4879**; trailing four-week 946/1,920 = **0.4927**;
five-week mean of the ratios **0.4866**.

The 0.503 of the last 7-day window is inflated by 26 September (49 deaths on 78 cases = 0.628, the
post-mortem batch identified last run). On the clean non-overlapping window 27 September – 2 October
the ratio is **179/375 = 0.477**, and that is the figure I anchor on.

Crude cumulative CFR: 48.26 % (12 Sep) → 48.21 % (19 Sep) → 48.36 % (26 Sep) → **48.33 % (2 Oct)**
(= the sitrep's printed 48.3 % ✓). Flat at 48.2–48.4 % for six weeks.
Resolved-case CFR: 4080/(4080+2213) = 4080/6293 = **64.83 %**, easing from 65.33 % (26 Sep).
Recoveries 2,070 (26 Sep) → **2,213 (2 Oct)**, i.e. **+143 in six days, 23.8/day**.

**Provincial mix, 27 September – 2 October:** Ituri **99/215 = 0.460**, North Kivu **73/134 = 0.545**,
other **7/26 = 0.269**. National check: 0.573×0.460 + 0.357×0.545 + 0.069×0.269 = 0.263580 + 0.194565
+ 0.018561 = **0.4767** against the observed 179/375 = **0.4773** ✓.
Applying the §4f block-4 shares (Ituri 226/446 = 50.4 %, NK 196/446 = 43.9 %, other 28/446 = 6.3 %):
0.504×0.460 + 0.439×0.545 + 0.063×0.269 = 0.231840 + 0.239255 + 0.016947 = **0.4880** — **the mix
shift toward higher-CFR North Kivu pulls the national ratio UP by ~1.1 points over four weeks**, the
opposite of last run, because North Kivu has overtaken Ituri on death:case (0.545 against 0.460) as
well as on growth.

**Central same-window ratio 0.482, 0.485, 0.488, 0.490** — just above the clean last-window 0.477, at
the two-week trailing 0.488 by +2, and just below the four-week trailing 0.493 throughout. The three
forces:
* **Upward — the North Kivu mix** (above): +1.1 points over four weeks, the dominant term.
* **Upward — the community-death share**, which rose 62.9 % → **70.4 %**. For a post-mortem
  confirmation the case and the death are the same event, so a rising community share mechanically
  raises the reported death:case ratio. Unswabbed bodies (19, 15, 27, 10 on four of the six days) cap
  how far it can go.
* **Downward — case management.** Resolved-case CFR 65.33 % → 64.83 %; recoveries 23.8/day; Ituri
  occupancy stable at 37–39 % with 90 and 98 exits on the last two days; North Kivu's standards-
  compliant share up to 261 of 364.
* **Neutral — the lag.** In a plateau there is no systematic lag inflation or deflation, unlike last
  run's declining regime.

* +1: 0.482 × 590 = 284.4 → **284**; cumulative **4,364**
* +2: 0.485 × 460 = 223.1 → **223**; cumulative **4,587**
* +3: 0.488 × 455 = 222.0 → **222**; cumulative **4,809**
* +4: 0.490 × 440 = 215.6 → **216**; cumulative **5,025**

Implied crude cumulative CFR: 4364/9032 = **48.32 %**, 4587/9492 = **48.33 %**, 4809/9947 = **48.35 %**,
5025/10387 = **48.38 %** — essentially flat on the observed 48.33 %, which is the right behaviour for
a plateau, and far below the 64.83 % resolved-case figure. Implied deaths/day at +1 = 284/9 = **31.6**
against the observed 32.6/day. Increment CFR over the four weeks **945/1,945 = 48.6 %**, against the
last fortnight's 48.8 % and the last four weeks' 49.3 % — inside the in-repo historical BDBV **25–51 %**
band, where this outbreak has sat throughout.

*Lag treatment.* Deaths are modelled off same-window cases rather than lagged cases because **70.4 %
of confirmed deaths in this series are now community deaths confirmed by post-mortem swab** — for
those the lag is zero, since death confirmation *is* case confirmation. The remaining 29.6 % carry a
real lag, which is small in a plateau and is carried in the band rather than the median.

### 4h. Intervals — coherent percentile paths and the dependence assumed

**Dependence.** The dominant uncertainty is about the **regime** — whether North Kivu's acceleration
continues or burns out, whether Ituri resumes falling, whether detection capacity collapses further
under strikes and funding cuts (suppressing the reported count) or is restored (inflating it). Regimes
persist across weeks; week-to-week counting noise is small by comparison (453 cases/week implies a
Poisson CV of ~4.7 %). I therefore assume the four weekly increments are **comonotonic through a
single latent regime draw**: for a standard normal z,

```
new(+1) = 590 × e^(0.19  z)      new(+2) = 460 × e^(0.235 z)
new(+3) = 455 × e^(0.315 z)      new(+4) = 440 × e^(0.415 z)
deaths(+h) = new(+h) × ratio(+h), ratio(+h) = base(h) × e^(σr(h) z),
   base = 0.482, 0.485, 0.488, 0.490 and σr = 0.045, 0.055, 0.065, 0.075
```

Every reported percentile is therefore **one internally consistent scenario path** in which a path low
at +1 stays low at +2…+4 and carries a correspondingly lower death ratio. Because each increment is
monotone increasing in z, the sum is too, so `cumulative = anchor + Σ new` holds **exactly at every
percentile**, and in particular the +1 cumulative quantile equals anchor + the matching +1 new
quantile. This is the *widest* coherent choice for the cumulative (perfect dependence maximises the
sum's spread) and is deliberate given the +1 interval near-miss in §2.

**Calibrating the width.** Week-on-week ratios of Friday-ending 7-day windows since the week ending
31 July (the week to 24 July taken net of its documented +272 retrospective dump, i.e. 536): 1.1175,
0.8932, 1.1850, 0.9700, 0.7919, 1.1848, 1.0243, 0.8477, 0.7485, **1.2080**. Logs 0.111090,
−0.112924, 0.169899, −0.030459, −0.233285, 0.169730, 0.024004, −0.165220, −0.289684, 0.188934; sum
−0.167915; mean −0.016792; Σ squared deviations 0.282782; variance (n−1 = 9) 0.0314202 →
**SD = 0.1773 per week in log space** (0.1303 last run — a 36 % increase, driven by the consecutive
0.749 and 1.208).
Separately, the **trend** is uncertain: the logs of the eleven ensemble g values in §4d are −0.142700,
−0.138097, −0.094311, −0.056570, −0.038740, −0.017146, −0.015114, 0.004988, 0.107931, 0.168049,
0.188934; mean −0.002980; Σ squared deviations 0.129065; variance (n−1 = 10) 0.0129065 →
**SD = 0.1136 per week** (0.0898 last run).
Mechanical combination at horizon h = √(0.1773² + (h × 0.1136)²) = **0.211, 0.288, 0.384, 0.488**.

**Delivered spreads.** σ₁ = **0.19** on the +1 increment — slightly below the mechanical 0.211 because
the +1 window is **9 days**, 28 % longer than a week, which averages more days and lowers the relative
variance of the total; and σ_g ≈ **0.125** per subsequent week, giving effective spreads of
**0.19, 0.235, 0.315, 0.415** at +1…+4. A one-week 50 % interval at σ = 0.19 is ×e^(±0.6745×0.19) =
×0.880 to ×1.137 and a 90 % interval ×e^(±1.645×0.19) = ×0.732 to ×1.367; on a +1 median of 590 that
is **519–671 (50 %)** and **432–806 (90 %)** before the upper add-on.

**Upper add-on above P85.** The symmetric construction understates three one-sided risks:
(a) **retrospective reconciliation** — every documented revision in this series has been upward and the
22 July dump was 272 cases, 10.7 % of the then-cumulative 2,536; (b) **reporting-completeness
catch-up** in North Kivu, which stood at 81.0 % on the anchor day; (c) **detection restoration** — at
20.4 % national and 28.4 % North Kivu positivity, any recovery of sample volume converts almost
one-for-one into reported cases. I add **+20/+20/+25/+30 at P90** and **+60/+60/+70/+70 at P95** (P95
total add-on 260 = **3.1 %** of the 8,442 anchor, well inside precedent). The resulting +4 effective σ
is **0.415 downward and 0.464 upward** (ln(440/222)/1.645 = 0.416; ln(941/440)/1.645 = 0.463) —
deliberately asymmetric.

| Path | +1 increment | implied weekly g | death:case | Scenario |
|---|---|---|---|---|
| **P05 (lo90)** | 432 | ~0.87 | 0.448 → 0.433 | The rebound was noise: North Kivu's acceleration burns out as it did in Biena (13 days case-free), Ituri resumes the Bunia/Rwampara/Nizi collapse, the new 180-day plan and the US$267 m / US$175 m money reach the field, and zones keep crossing 42 days case-free |
| **P25 (lo50)** | 519 | ~0.94 | 0.468 → 0.466 | The medium-window estimators (#2 0.962, #4 0.910, #6 0.871, #11 0.985) are the true trend: a shallow 5–6 %/week decline resumes after a one-week pause |
| **P50 (median)** | 590 | ~0.99 | 0.482 → 0.490 | **Plateau at ~455/week**: Ituri declines 4–5 %/week, North Kivu grows 12 % then decelerates to flat, the smaller provinces are flat; detection capacity neither collapses nor is restored |
| **P75 (hi50)** | 671 | ~1.05 | 0.497 → 0.515 | North Kivu's +29 %/week daily rate persists for two more weeks and Alimbongo/Mutwanga-type seeding continues; Ituri stays flat under the Bunia strike; deaths lag up as the community share keeps rising |
| **P95 (hi90)** | 866 | ~1.12 plus reconciliation | 0.519 → 0.554 | A genuine second wave: North Kivu returns to its WHO-measured +72.7 %/period, Mongbwalu-type increases spread inside Ituri, the strikes and the laboratory funding cuts first suppress and then release a backlog, **plus retrospective reconciliation** of ~260 cases (3.1 % of the anchor) and of the 493 Ituri deaths still pending allocation by health zone |

**Case increments and cumulatives (19 quantiles)**

| | +1 | +2 | +3 | +4 | cum +1 | cum +2 | cum +3 | cum +4 |
|---|---|---|---|---|---|---|---|---|
| lo90 (P05) | 432 | 312 | 271 | 222 | 8,874 | 9,186 | 9,457 | 9,679 |
| lo80 (P10) | 462 | 340 | 304 | 258 | 8,904 | 9,244 | 9,548 | 9,806 |
| lo70 (P15) | 485 | 361 | 328 | 286 | 8,927 | 9,288 | 9,616 | 9,902 |
| lo60 (P20) | 503 | 377 | 349 | 310 | 8,945 | 9,322 | 9,671 | 9,981 |
| lo50 (P25) | 519 | 393 | 368 | 333 | 8,961 | 9,354 | 9,722 | 10,055 |
| lo40 (P30) | 534 | 407 | 386 | 354 | 8,976 | 9,383 | 9,769 | 10,123 |
| lo30 (P35) | 548 | 420 | 403 | 375 | 8,990 | 9,410 | 9,813 | 10,188 |
| lo20 (P40) | 562 | 433 | 420 | 396 | 9,004 | 9,437 | 9,857 | 10,253 |
| lo10 (P45) | 576 | 447 | 437 | 418 | 9,018 | 9,465 | 9,902 | 10,320 |
| **median** | **590** | **460** | **455** | **440** | **9,032** | **9,492** | **9,947** | **10,387** |
| hi10 (P55) | 604 | 474 | 473 | 464 | 9,046 | 9,520 | 9,993 | 10,457 |
| hi20 (P60) | 619 | 488 | 493 | 489 | 9,061 | 9,549 | 10,042 | 10,531 |
| hi30 (P65) | 635 | 504 | 514 | 516 | 9,077 | 9,581 | 10,095 | 10,611 |
| hi40 (P70) | 652 | 520 | 537 | 547 | 9,094 | 9,614 | 10,151 | 10,698 |
| hi50 (P75) | 671 | 539 | 563 | 582 | 9,113 | 9,652 | 10,215 | 10,797 |
| hi60 (P80) | 692 | 561 | 593 | 624 | 9,134 | 9,695 | 10,288 | 10,912 |
| hi70 (P85) | 718 | 587 | 631 | 677 | 9,160 | 9,747 | 10,378 | 11,055 |
| hi80 (P90) | 773 | 642 | 706 | 779 | 9,215 | 9,857 | 10,563 | 11,342 |
| hi90 (P95) | 866 | 737 | 834 | 941 | 9,308 | 10,045 | 10,879 | 11,820 |

**Death increments and cumulatives (19 quantiles)**, each = the matching case path × its ratio path:

| | ratio (+1…+4) | +1 | +2 | +3 | +4 | cum +1 | cum +2 | cum +3 | cum +4 |
|---|---|---|---|---|---|---|---|---|---|
| lo90 (P05) | .448 .443 .439 .433 | 193 | 138 | 119 | 96 | 4,273 | 4,411 | 4,530 | 4,626 |
| lo80 (P10) | .455 .452 .449 .445 | 210 | 154 | 136 | 115 | 4,290 | 4,444 | 4,580 | 4,695 |
| lo70 (P15) | .460 .458 .456 .453 | 223 | 165 | 150 | 130 | 4,303 | 4,468 | 4,618 | 4,748 |
| lo60 (P20) | .464 .463 .462 .460 | 233 | 175 | 161 | 143 | 4,313 | 4,488 | 4,649 | 4,792 |
| lo50 (P25) | .468 .467 .467 .466 | 243 | 184 | 172 | 155 | 4,323 | 4,507 | 4,679 | 4,834 |
| lo40 (P30) | .471 .471 .472 .471 | 251 | 192 | 182 | 167 | 4,331 | 4,523 | 4,705 | 4,872 |
| lo30 (P35) | .474 .475 .476 .476 | 260 | 199 | 192 | 178 | 4,340 | 4,539 | 4,731 | 4,909 |
| lo20 (P40) | .477 .478 .480 .481 | 268 | 207 | 202 | 190 | 4,348 | 4,555 | 4,757 | 4,947 |
| lo10 (P45) | .479 .482 .484 .485 | 276 | 215 | 212 | 203 | 4,356 | 4,571 | 4,783 | 4,986 |
| **median** | **.482 .485 .488 .490** | **284** | **223** | **222** | **216** | **4,364** | **4,587** | **4,809** | **5,025** |
| hi10 (P55) | .485 .488 .492 .495 | 293 | 231 | 233 | 230 | 4,373 | 4,604 | 4,837 | 5,067 |
| hi20 (P60) | .488 .492 .496 .499 | 302 | 240 | 245 | 244 | 4,382 | 4,622 | 4,867 | 5,111 |
| hi30 (P65) | .490 .495 .500 .504 | 311 | 250 | 257 | 260 | 4,391 | 4,641 | 4,898 | 5,158 |
| hi40 (P70) | .494 .499 .505 .510 | 322 | 260 | 271 | 279 | 4,402 | 4,662 | 4,933 | 5,212 |
| hi50 (P75) | .497 .503 .510 .515 | 333 | 271 | 287 | 300 | 4,413 | 4,684 | 4,971 | 5,271 |
| hi60 (P80) | .501 .508 .515 .522 | 346 | 285 | 306 | 326 | 4,426 | 4,711 | 5,017 | 5,343 |
| hi70 (P85) | .505 .513 .522 .530 | 363 | 301 | 329 | 358 | 4,443 | 4,744 | 5,073 | 5,431 |
| hi80 (P90) | .511 .520 .530 .539 | 395 | 334 | 375 | 420 | 4,475 | 4,809 | 5,184 | 5,604 |
| hi90 (P95) | .519 .531 .543 .554 | 450 | 391 | 453 | 522 | 4,530 | 4,921 | 5,374 | 5,896 |

The ratio band spans **0.433 to 0.554**, inside this outbreak's own realised weekly range
(0.469–0.562 on Friday windows, with 0.561 on the Saturday window to 15 August) at the top and just
below it at the bottom — so the death band is anchored to the series' own realised range rather than
to an external CFR prior. The empirical week-on-week log-SD of the ratio is **0.0410** (from the five
Friday-week ratios 0.471, 0.513, 0.477, 0.469, 0.503: logs −0.752880, −0.667437, −0.740225, −0.757137,
−0.687122; mean −0.720960; Σ squared deviations 0.006709; variance (n−1 = 4) 0.0016773), and the band
uses 0.045 at +1 rising to 0.075 at +4 — at or above the raw ratio volatility, because of the Ituri
deaths pending allocation by health zone (493 on 2 October) and the lumpiness of post-mortem-swab
batching (10 community deaths on 25 Sep against 34 on 26 Sep).

**How the width changes across horizons, and why.** On the **weekly-new increment** the 90 % width as
a share of the median runs 434/590 = **73.6 %**, 425/460 = **92.4 %**, 563/455 = **123.7 %**,
719/440 = **163.4 %** — comparable to last run at +1/+2 and slightly wider at +3/+4 relative to the
median, but much wider in absolute terms at every horizon because the median itself is higher. The
three drivers of the increase: realised weekly volatility rose 0.1303 → **0.1773**; ensemble trend
dispersion rose 0.0898 → **0.1136**; and the +1 window is **9 days** containing three days
(3–5 October) that have already happened but are unreported anywhere in the repo.
On the **cumulative**, the 90 % width is 434 → 859 → 1,422 → 2,141, i.e. 2,141/10,387 = **20.6 %** at
+4 against last run's 14.1 %. That widening is deliberate: the direction of the curve is now contested
by the data themselves (short-window estimators at 1.11–1.21, long-window at 0.87–0.99), the
discriminating laboratory test has flipped sign in one week, and the prior run's +1 realisation landed
at about P90.

**Asymmetry is deliberate.** At +4, cases: median 10,387, lo90 9,679 (−708), hi90 11,820 (+1,433) — a
**2.0:1 upside skew** on the cumulative, because a cumulative series cannot fall, retrospective
reconciliation is one-sided upward, and the two reporting defects on the anchor day (NK completeness
81.0 %, 10 unswabbed Ituri bodies) both imply undercount rather than overcount. On the *weekly-new*
the log-space skew at +4 is ln(222/440) = −0.684 against ln(941/440) = +0.760.

**Implied cumulative crude CFR at +4 by path:** 4626/9679 = **47.79 %**; 4834/10055 = **48.08 %**;
5025/10387 = **48.38 %**; 5271/10797 = **48.82 %**; 5896/11820 = **49.88 %**. All within 1.6 points of
the observed crude **48.33 %** and far below the resolved-case **64.83 %**.
**Increment** CFRs over the four weeks: 546/1,237 = **44.1 %** (P05), 754/1,613 = **46.7 %** (P25),
945/1,945 = **48.6 %** (P50), 1,191/2,355 = **50.6 %** (P75), 1,816/3,378 = **53.8 %** (P95). P05–P75
sit inside the in-repo historical BDBV **25–51 %** band; only P95 exceeds it, and it remains inside
this outbreak's own observed weekly maximum region, justified there by the assumed reallocation of
the 493 Ituri deaths pending allocation on top of post-mortem-enriched confirmation.

## 5. What changed from the prior run, and why

1. **The decline stalled and reversed, and the discriminating laboratory test flipped.** Last run:
   positivity falling on a growing denominator → the fall is real. This run: **positivity rising on a
   shrinking denominator** in both major provinces and nationally (13.6 % → 16.8 %; samples/day
   414.6 → 371.2). Central four-week geometric g moves **0.890 → 0.993**.
2. **North Kivu is now the leading edge.** Cases/day 17.3 → 22.3 (+29 %), positivity 9.8 % → 15.6 %
   (28.4 % on 2 Oct), a newly affected zone (**Alimbongo**, 17 of 34 zones), and on 2 October **NK
   out-reported Ituri for the first time (33 v 28)**. NK's share of the national flow is 33.3 %.
3. **Ituri stopped falling** (daily rate 34.6 → 35.8, +3.5 %) with positivity up 16.5 % → 18.2 %,
   against last run's assumed 0.87–0.88/week. Its assumed growth moves to **0.95–0.96/week**.
4. **Response capacity is visibly degrading**, and all of it is new this week: a **team strike at
   Bunia** cutting Ituri ring opening to 53.8 %; **NK reporting completeness 81.0 %**; contact
   follow-up **73.1 %**; a **temporary ERVEBO stock-out in Ituri on 30 September**; **US funding
   reductions reported on 30 September as affecting laboratory capacity**; 12 more health-worker
   infections in two days.
5. **The community share of confirmed deaths rose 62.9 % → 70.4 %**, and the death ratio basis moved
   to the clean non-overlapping window (0.477) rather than the batch-contaminated 7-day window
   (0.503). The median ratio path moves from 0.505→0.490 to **0.482→0.490**, now rising rather than
   falling across horizons, because the North Kivu mix shift (NK 0.545 v Ituri 0.460) dominates.
6. **No new WHO weekly.** Report 19 (data to 20 September) is still the latest in the repo, so its
   21-day measures are now 13 days stale and are explicitly down-weighted in the ensemble.
7. **Intervals widened on the evidence, not on feel**: realised weekly log-SD 0.1303 → **0.1773**,
   ensemble trend SD 0.0898 → **0.1136**, delivered effective σ 0.19/0.235/0.315/0.415, cumulative
   90 % width at +4 14.1 % → **20.6 %** of the median.
8. **On the common horizon dates** the medians move sharply up: at 11 October the case median goes
   **8,777 → 9,032** and the death median **4,258 → 4,364**; at 18 October **9,052 → 9,492** and
   **4,394 → 4,587**; at 25 October **9,297 → 9,947** and **4,514 → 4,809**. Roughly half of each move
   is the advancing anchor (+375 cases, +179 deaths in six days) and half is the higher projected
   level.

## 6. Assumptions and where the data were too thin

1. **Reported ≠ true.** Africa CDC puts the true epidemic at ~3× reported and the IHR Emergency
   Committee at 3–4×; WHO's own contact arithmetic (~30,000 listed against ~420,000 expected) implies
   large unobserved chains, and this week's rising positivity on falling test volume implies the gap
   is widening. This forecasts the *reported confirmed* series only, and says nothing about
   curve-shape change in true incidence, spillover, or under-ascertainment.
2. **The anchor is the processed CSV's own last row**, taken from the INRB-UMIE GitHub CSVs (not a
   fallback parse this week), and corroborated to the unit by the `spread_summary.json` quotation of
   INSP SitRep N°141. No PDF in this repo has `downloaded_report: true`, so every INSP value here is a
   parse or a narrative quotation, not a read of the source document.
3. **No harmonisation dump is present in 27 September – 2 October** — the provincial splits, the
   community/intra-CTE death splits and the laboratory positives all sum exactly to the cumulative
   increments (§1a(ii)–(iii)). This week's rise is treated as signal. Retrospective reconciliation
   remains a live risk and is carried explicitly in the P90/P95 add-on.
4. **The laboratory comparison is 6 days against 7.** The 27 September national sample total is not
   quoted in the repo for the national line (only the provincial splits, totalling 270), so the
   national denominator for 27 September is taken from the provincial sum; all comparisons in §4c are
   made on daily rates and positivity, not on raw totals, so the unequal window lengths do not bias
   them. The 28 September Ituri burial line and the 30 September alert line are absent, so those
   weekly sums are six-day sums and are used only qualitatively.
5. **CFR mechanism.** Deaths are modelled off same-window cases at 0.482–0.490, not off a lagged
   infection-fatality logic, because 70.4 % of confirmed deaths here are post-mortem community
   confirmations for which death and case confirmation coincide. The 29.6 % intra-CTE share carries a
   genuine lag, which is near-neutral in a plateau and is carried in the band.
6. **Vaccine and therapeutics are in the intervals, not the median.** Ituri's cumulative Ervebo
   doses were 817 on 30 September against a provincial caseload of 6,293, with a stock-out that day;
   Bas-Uélé reached 1,147 (8.7 % of a 13,202 target); Bunia ran 135 doses/day against a 300/day
   target; in-repo evidence on Ervebo cross-protection against Bundibugyo is animal-challenge evidence
   only; BDBV-specific candidates are Phase I. All contribute to P05–P15 at +3/+4 only.
7. **Mobility used qualitatively only.** The mirror is unchanged since 2026-07-27 for a tenth week
   (IDP matrices end 2025-12-22; Flowminder covers March–April 2026). No mobility number enters a
   DRC-only count forecast.
8. **Known in-repo disagreement, stated not suppressed.** The health ministry (27 Sep, data to 22 Sep)
   and WHO report 19 (data to 20 Sep) both describe a declining national curve; the INSP daily series
   through 2 October does not. The two are reconciled by their cut-offs, and where the windows overlap
   the numbers are identical, but a reader should know that the newest *narrative* assessment in this
   repository points the opposite way to the newest *numbers*.
9. **Too thin for a defensible separate forecast:** province-level series as standalone forecasts
   (Sud Ubangi and Bas-Uélé contributed zero confirmed cases in the last six days); the suspected
   series (`national_cumulative_suspected_deaths` stops 2026-07-11,
   `national_cumulative_suspected_cases` 2026-08-04); any spatial metapopulation forecast, for the
   mobility reasons above; and 3–5 October themselves, which are in the past but have no reported
   value anywhere in the repo and are therefore forecast rather than observed. The province
   decomposition in §4b/§4f informs the national median; it is not published as separate rows.
10. **Uganda, France and Germany are not forecast here.** Uganda is `ended` with its dashboard frozen
    at 2026-07-28; France and Germany are single exported/medevac records with no in-country chain.
    Cross-border risk belongs to the spillover forecast.

## 7. Self-check

* **Ordering** `lo90 ≤ lo80 ≤ … ≤ lo10 ≤ median ≤ hi10 ≤ … ≤ hi90` holds on all 16 rows, verified
  column by column against the tables in §4h; all values are **non-negative integers**.
* **`new` covers the bridging interval at +1 (9 days, 3–11 Oct) and 7 days at +2…+4** (12–18 Oct,
  19–25 Oct, 26 Oct – 1 Nov); `days_from_anchor` = **9 / 16 / 23 / 30** from 2026-10-02.
* **Cumulative ≥ anchor everywhere** (minimum 8,874 ≥ 8,442 cases and 4,273 ≥ 4,080 deaths) and
  **non-decreasing across horizons** at every quantile (e.g. lo90 cases 8,874 → 9,186 → 9,457 →
  9,679; hi90 deaths 4,530 → 4,921 → 5,374 → 5,896).
* **`+1` cumulative = anchor + `+1` new at every quantile.** Worked: 8442+432 = 8874; 8442+519 = 8961;
  8442+590 = 9032; 8442+671 = 9113; 8442+866 = 9308; 4080+193 = 4273; 4080+243 = 4323;
  4080+284 = 4364; 4080+333 = 4413; 4080+450 = 4530. And `cumulative = anchor + Σ new` holds at every
  quantile at every horizon: e.g. median cases 8442+590 = 9032, +460 = 9492, +455 = 9947, +440 = 10387;
  hi90 cases 8442+866 = 9308, +737 = 10045, +834 = 10879, +941 = 11820; lo90 deaths 4080+193 = 4273,
  +138 = 4411, +119 = 4530, +96 = 4626; median deaths 4080+284 = 4364, +223 = 4587, +222 = 4809,
  +216 = 5025; hi50 deaths 4080+333 = 4413, +271 = 4684, +287 = 4971, +300 = 5271.
* **Interval widths increase with horizon.** Cases cumulative 90 % width **434 → 859 → 1,422 → 2,141**;
  50 % width **152 → 298 → 493 → 742**. Cases *new* 90 %: 434 → 425 → 563 → 719; 50 %: 152 → 146 →
  195 → 249 (the +2 figures sit marginally below +1 only because +1 spans 9 days and +2 spans 7;
  per-day they rise). Deaths cumulative 90 %: **257 → 510 → 844 → 1,270**; 50 %: 90 → 177 → 292 → 437.
* **16 rows** (2 metrics × 2 types × 4 horizons), `country` = DRC on every row; header matches the
  required schema exactly:
  `forecast_date,anchor_date,days_from_anchor,country,metric,type,horizon,horizon_date,lo90,lo80,lo70,lo60,lo50,lo40,lo30,lo20,lo10,median,hi10,hi20,hi30,hi40,hi50,hi60,hi70,hi80,hi90`.
* **Benchmarks.** Implied Rt (US CDC average interval between cases 10–16 d, mid-point 13 d): P05
  ≈ 0.86, P25 ≈ 0.92, P50 1.02 → 0.94, P75 ≈ 1.06, P95 ≈ 1.12 — the centre at the plateau value of 1,
  the whole band inside the 2007 Uganda BDBV post-intervention credible interval (0.17–1.15), the top
  below the IHR EC's earlier period-average 1.24 and far below R0 2.51. Implied cumulative crude CFR
  at +4: 47.79 / 48.08 / 48.38 / 48.82 / 49.88 % against the observed 48.33 %.
* Every figure above traces to one of the files listed in §1; the daily chain, the provincial splits,
  the death splits and the laboratory positives are each reconciled to the unit in §1a; no
  current-outbreak figure is carried from memory or from outside this repository. All arithmetic in
  this file was done by hand; no code was run.
