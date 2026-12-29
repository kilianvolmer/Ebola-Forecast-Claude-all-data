# Four-week reported-numbers forecast — 2026 Bundibugyo (BDBV) outbreak, DR Congo

**forecast_date:** 2026-12-29 (pipeline runtime contract)
**Information cutoff:** 2026-12-29T06:16Z — only material committed in this repository at or before that time
**Output:** `/home/user/Ebola-Forecast-Claude-all-data/forecasts/numbers/2026-12-29.csv` (16 rows, DRC only)
**Prior (not copied; scored in §2):** `forecasts/numbers/2026-12-22.csv` + `reasoning/2026-12-22_numbers-forecast.md`.
No `prior_forecasts/` mount this run, per the runtime contract.

**Headline — the notified flow kept falling, but the reported cumulative did not, because a
retrospective reconciliation of +34 cases and +14 deaths entered the national series on 26 December.**
On Saturday-ending weeks the *reported* cumulative differences went **452 → 427 → 445**, while the
*notified* daily flow went **452 → 427 → 411**. On the Mon–Sun blocks that align exactly with my
forecast windows the notified flow went **474 → 438 → 431 → 398**. Structurally **Ituri fell for a
fifth week (133 → 118, ×0.887)** and **North Kivu's three-week growth run has stopped
(287 → 286 notified, ×0.9965)**, so the national notified factor was **411/427 = 0.9625**. The
external model refreshed this run now puts the latest reproduction number at **0.85–1.01 (30 % CrI)** —
the first build with the 30 % interval almost entirely below one. I therefore **steepen the four-week
geometric weekly factor from 0.980 to 0.9655** (path 0.975, 0.968, 0.962, 0.957), **set the level to a
holiday-corrected 408 cases/week** (raw last Mon–Sun week 398, corrected +2.5 % for documented
laboratory and alert-throughput loss on 25–27 December), **raise the death:case path from
0.574→0.562 to 0.598→0.592** (the prior run's downward drift was the wrong call — the realised
Saturday-block ratio came in at 0.609), and **add a reconciliation allowance to the *case* tail for
the first time**, because the 26 December event falsified the prior run's claim that the national case
series has never been disturbed by a harmonisation.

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
| `data/processed/DRC_numerical_data_daily.csv` | DRC daily cumulative confirmed cases / deaths / recoveries / suspected-in-isolation. New rows since last run: 12-19 **13637/6843/3849/909** (last run's blank row now filled, exactly as the narrative had it), 12-20 **13709/6879/3858/946**, 12-21 **13759/6917/3885/890**, 12-22 **13828/6955/3908/929**, 12-23 **13875/6974/3921/909**, 12-24 **13946/7021/3937/874**, 12-25 **14001/7066/3945/846**; then **12-26 with every count column blank except suspected-in-isolation 229**, and **12-27 with cases and deaths blank**, recoveries 3963, suspected-in-isolation 900. No negative daily step and **no retrospective revision of any earlier cell** (12-18 still 13566/6800) |
| `data/processed/DRC_numerical_data_daily_metadata.json` | GitHub CSV `latest_date` **2026-12-25**, `latest_value` **14001 cases / 7066 deaths / 3945 recoveries / 846 in isolation**. Nine new `github_parser_conflicts` (12-19 … 12-25), all `github_retained`, all the same parser field-selection artefact (the PDF parser reads the *daily-new* cell): parser values **71/43 (12-19), 72/36 (12-20), 50/38 (12-21), 69/38 (12-22), 47/19 (12-23), 71/43 (12-24), 55/45 (12-25)**. Every one matches the CSV's own daily increment exactly — the first run in months with **no one-unit divergence anywhere**. `insp_gap_fallbacks` for **2026-12-26** (SitRep **N°226**) carry `..._cases` **"47"** and `..._deaths` **"34"**, and `insp_fallback` for **2026-12-27** (SitRep **N°227**) carries **"59"** and **"26"** — again the daily-new cells, which is why the combined CSV left those four count cells blank |
| `data/spread-summaries/spread_summary.json` | Day-by-day INSP narrative to **2026-12-27** (`last_confirmed_case_date 2026-12-27`, status `active`; report history runs to `date_report 2026-12-28` for the 12-27 PDF). **SitRep N°226 (reporting day 26 December, published 27 December): 47 new confirmed cases, "down 14.5 % from 55 the day before", 34 confirmed deaths (14 community confirmed post-mortem, 20 in treatment centres), cumulative 14,082 confirmed cases and 7,114 confirmed deaths (case fatality 50.5 %)**; all of the day's new cases in **Ituri (10) and North Kivu (37) = 100 %**. **SitRep N°227 (27 December, published 28 December): 59 new confirmed cases, "up 25.5 % from 47 the day before", 26 confirmed deaths (17 community, 9 in treatment centres), cumulative 14,141 / 7,139 (CFR 50.5 %)**; Ituri 12 + North Kivu 46 = **98.3 %** of the day's cases; zone concentration Beni 14, Oicha 8, Katwa 8, Mandima 7, Kalunguta 5, Butembo 4, Mutwanga 4 = **84.7 %**. 69 of 178 affected health zones (38.8 %), 249 of 3,104 health areas (8.0 %), eight provinces. Provincial cumulatives: **Ituri 8,841 / 4,240 (26 Dec) and 8,853 / 4,245 (27 Dec, CFR 48.0 %)**; **North Kivu 4,469 / 2,569 (26 Dec, 31.7 % of the national total) and 4,515 / 2,588 (27 Dec, 31.9 %)**; North Kivu daily chain 4,233 (21 Dec), 4,280, 4,308, 4,358, 4,399 (25 Dec), 4,469, 4,515. Zone cumulatives used: **Beni 1,460 (19 Dec) → 1,595 (26 Dec) → 1,609 / 1,052 (27 Dec)**; Bunia 2,342/872; Katwa 823/539; Oicha 313/133; Butembo 403/255; Mandima 836/413; Rwampara 1,361/542; Lita 405/200; Kyondo 87/39 |
| `data/npi-summaries/npi_summary.json` | **Contact follow-up collapsed through the holiday**: 78.9 % (19 Dec) → **77.4 (20) → 78.6 (21) → 80.9 (22) → 78.9 (23) → 80.2 (24) → 84.5 (25, excluding North Kivu whose data were unavailable) → 80.0 (26, excluding Haut-Uélé) → 71.2 % (27 Dec, 16,400 of 23,018)**, all far below the 95 % threshold. On 27 December **North Kivu fell to 65.4 % (11,362/17,369) with Mutwanga at 30.4 % and Beni at 60.1 %, where 1,107 contacts had never been seen**, amid an influx of 1,137 new contacts. **Alerts notified daily in the reporting provinces fell over the holiday**: 4,553 (20 Dec), 5,649, 5,665, 5,949, 5,362, **4,150 (25 Dec)**, 5,006, **3,953 (27 Dec)** — the 25–27 December mean (4,370) is **19.6 % below** the 20–24 December mean (5,436). Laboratory denominators (population-level surveillance denominators only): North Kivu analysed 236 (20 Dec), 249, …, 287 (25 Dec), 230 (26 Dec), **208 of 238 received with 30 still in progress (27 Dec)**, new-sample positivity 28 %, 18 %, …, 13 %, 17 %, **21 % (27 Dec)**; Ituri received/tested 245 (20 Dec), 241 (21 Dec), 186 (25 Dec), 217 (26 Dec), 186 (27 Dec), new-sample positivity **16.5 %, 8.6 %, 11.9 %, 9.5 %, 9.0 %** against 16.8 % on 19 December. Ituri safe-and-dignified-burial completion 74 %, 64 %, 73 %, 79 %, 70 %, 71 %, 74 % over 20–26 December with 6–15 swab failures a day |
| `data/pharma-summaries/pharma_summary.json` | **The North Kivu vaccination round was resupplied and scaled up sharply, then ran down again.** Doses received in the province rose from 10,500 to **14,500**; persons vaccinated per day **549 (21 Dec), 612 (22), 704 (23), 243 (24), 0 (25, "rupture of financing and of supply"), 834 (26, 777 at Beni and 57 at Katwa), 598 (27, all four health areas of Beni)**; cumulative **11,378 (21 Dec) → 13,771 (26 Dec, 728 doses left) → 14,369 (27 Dec: 11,092 frontline providers and 3,277 contacts of whom 2,073 high-risk, with only 130 doses remaining of 14,500)**. **Ituri: frontline-provider vaccination closed since 24 December after 6,360 vaccinated = 79.5 % of a target of 8,000.** **Haut-Uélé: stopped on a budget over-run at 10,077 = 95 % coverage, no dose remaining.** **Tshopo: 17,366 = 116.1 % of a 14,960 target, 134 of 17,500 doses left.** North Kivu case-management census 20–27 Dec: 564 → 586 → 570 → 613 → 604 → (data unavailable 26 Dec) → **674 patients in beds (205 confirmed, 469 suspected, 29 critical; occupancy 454/562 beds)** with 116–133 admissions a day; national patients in isolation 946 (20 Dec) → **846 (25 Dec)**. (**Population-level service, coverage, dose-availability and census statements only; no protocol, product-handling, dosing, regimen, sampling or assay detail is used, restated or reconstructed anywhere in this file.**) |
| `data/context-summaries/context_summary.json` | Contact-tracing deterioration corroborated day by day (the 23 December denominator jump 26,443 → 31,038 as missing zones returned; the 27 December North Kivu fall to 65.4 %). Point-of-entry completeness in Ituri 100 % (62 of 62 sites, 149,958 passages) on 26 December falling to **75.8 % (47 of 62) on 27 December**; North Kivu declaring only 16 of 23 strategic sites (69.6 %) on 23–24 December. Infected front-line providers unchanged at **180 Ituri / 47 North Kivu / 57 Haut-Uélé / 12 Tshopo / 1 Bas-Uélé for a ninth consecutive day** to 27 December |
| `data/web_research/{other_findings,effectiveness,acceptance,flexible}_summary.json` | Refreshed this run (newest `date_published`/`date_accessed` **2026-12-28/29**). Material used: (a) **external corroboration of the series**: AP copy relayed 26 December gives **7,021 deaths among 13,946 confirmed cases and 3,921 recoveries** — the CSV's 24 December row to the unit — plus "more than 130 attacks on health facilities" and "four provinces at 42 days without a confirmed case". (b) **Insecurity**: CODECO attacked Drodro (Ituri) on **18 and 22 December**, killing eleven civilians and forcing **seven humanitarian organisations to suspend activities**; WHO had recorded **138 attacks on health care as of 18 December**. (c) **Surveillance pay collapse inside the window**: entry and exit screening points around **Beni and Oicha abandoned from about 25 December over unpaid bonuses**; the **Oicha epidemiological-surveillance pillar gave a 72-hour ultimatum** to suspend activities over six months of unpaid risk bonuses; Biena (Lubero) responders eight months unpaid and striking. (d) **A month-long undetected cluster**: Tshopo's provincial health minister **confirmed Ebola on Kisanga island (Makiso-Kisangani) on 26 December after more than 30 community deaths since late November**, with samples from sick people and bodies positive; the governor reports four to five community deaths a day in the preceding week and fierce opposition to response teams. (e) **Acceptance**: observed relaxation of barrier measures in Bunia during the end-of-year festivities; officials in two zones warn holiday gatherings could reverse gains; two safe-burial agents seriously injured at Lwemba on Christmas Day; arson attempt at Butsili (Beni) on 26 December; counter-signals from Butembo (alerts falling, resistance easing). (f) **epiforecasts BVDOutbreakSize refreshed this run** (`flexrun=20261229`, development build, data to **18 December**, 13,566 confirmed): **latest reproduction number 0.85–1.01 (30 % CrI), 0.64–1.33 (90 %) — the first build in which the 30 % interval sits almost entirely below one**; latest growth rate **−0.011 to +0.001/day (30 %)** → weekly **0.926–1.007**; cumulative infections 25,469–30,280 (30 %), ~1.5–2.9× confirmed; CFR 0.49–0.54 (30 %). Provincial R (90 %) at the cut-off: **Ituri 0.52–1.13 with 122 cases in the latest week, Nord-Kivu 0.65–1.48 with 276** — "Nord-Kivu has overtaken Ituri in weekly confirmed cases in this build". Health-zone forecast for the week to 25 December: **Beni ≈ 119 (90 %: 63–203)**, Mutwanga ≈ 38, Katwa ≈ 32. Highest modelled P(R>1): **Katwa 54 %, Kalunguta 53 %, Mutwanga and Oicha 42 %** — all in North Kivu. (g) Standing context retained: historical BDBV CFR **25–51 %**; US CDC **R0 2.51** and **average interval between cases 10–16 days**; 2007 Uganda BDBV Rt **1.55 (1.02–2.36)** pre-control, **0.50 (0.17–1.15)** post; Africa CDC ~3× under-ascertainment |
| `data/processed/README_bdbv2026_mobility_data.md` + `data/raw/bdbv2026_mobility_data/manifest.json` | Manifest `checked_at` **2026-07-27T00:18:32Z**; snapshot unchanged for a twenty-third week; the only outbreak-overlapping layers (Flowminder short trips) end **2026-06-08**. Used qualitatively only; **no mobility number enters a DRC-only count forecast** |

*Safety note.* Laboratory lines are used only as **population-level surveillance denominators** (how
many samples were received/analysed, what share were positive) and as statements that a facility was
or was not operational; burial, swabbing and point-of-entry lines only as surveillance-completeness
counts; vaccination and treatment lines only as coverage, dose-availability, service-availability and
population-level outcome statements. No sampling, handling, assay, diagnostic, treatment, dosing,
prophylaxis or trial-protocol detail from any source is used, restated or reconstructed here, and
none is needed for a count forecast. Where a source mixed such material with population-level
findings I took only the high-level finding and left the rest out.

### 1a. Reconciling the sources

**(i) The daily chains close, and this week they close perfectly.** CSV case differences 19–25
December: 13637−13566 = **71**; 13709−13637 = **72**; 13759−13709 = **50**; 13828−13759 = **69**;
13875−13828 = **47**; 13946−13875 = **71**; 14001−13946 = **55**. The parser values logged in the
seven `github_parser_conflicts` for those days are **71, 72, 50, 69, 47, 71, 55** — identical on every
day. Deaths: 6843−6800 = **43**; 6879−6843 = **36**; 6917−6879 = **38**; 6955−6917 = **38**;
6974−6955 = **19**; 7021−6974 = **47**; 7066−7021 = **45**; parser **43, 36, 38, 38, 19, 47, 45** —
again identical on every day. Last run's one-unit 13 December divergence has not recurred.

**(ii) 26 and 27 December are reported in the narrative but blank in the CSV — and the cumulative
jumps.** SitRep N°226 gives **47 new cases and 34 new deaths on 26 December with cumulative
14,082 / 7,114**; SitRep N°227 gives **59 and 26 on 27 December with cumulative 14,141 / 7,139**.
The daily-new figures reconcile forward (14,082 + 59 = **14,141** ✓) but **not backward from the CSV
anchor**: 14,001 + 47 = 14,048, against the published **14,082** — a gap of **+34 cases**; and
7,066 + 34 = 7,100 against **7,114** — a gap of **+14 deaths**. (On 27 December deaths run one short:
7,114 + 26 = 7,140 against the published 7,139, i.e. **−1**.) So the **net retrospective addition to
the national series on 26 December is +34 cases and +13 deaths.**
*Where it landed.* North Kivu stood at **4,399 / 2,526 on 25 December** and **4,469 / 2,569 on
26 December** — a step of **+70 cases and +43 deaths** against a notified **37 cases and 29 deaths**
(12 community + 17 in treatment centres) that day, i.e. **+33 cases and +14 deaths of reconciliation
in North Kivu alone**. Ituri's chain is clean (8,831 implied on 25 December + 10 = **8,841** on
26 December). The one remaining case is in the small-province residual. **The reconciliation is
essentially a single North Kivu book adjustment**, and 2026-12-26 is the first date on which the
*national case* series — not just deaths — has been retrospectively adjusted in this repository.
**Consequence for the frame:** `anchor_date` is **2026-12-25** (the last date on which the DRC
*series* reports a cumulative value), but **26 and 27 December are already published**, so the first
two of the nine days of the +1 bridging window are a known additive component of
**140 cases (14,141 − 14,001) and 73 deaths (7,139 − 7,066)**, reconciliation included (§4f, §4g).
*Will the series carry 14,141?* Yes on the precedent of exactly one week ago: last run's 19 December
row was blank for the same parser reason and the re-synced CSV now carries **13,637 / 6,843** — the
narrative's cumulative, to the unit. I state the disagreement plainly rather than back-fill the CSV.

**(iii) The week to 26 December, and the provincial reconciliation.** Notified daily new 20–26
December: 72+50 = 122; +69 = 191; +47 = 238; +71 = 309; +55 = 364; +47 = **411**. Reported cumulative
difference 14,082 − 13,637 = **445** = 411 + 34 ✓. Deaths notified 36+38 = 74; +38 = 112; +19 = 131;
+47 = 178; +45 = 223; +34 = **257**; reported 7,114 − 6,843 = **271** = 257 + 14 ✓.
Provincial endpoints: **Ituri 8,723 / 4,170 (19 Dec) → 8,841 / 4,240 (26 Dec) = +118 cases,
+70 deaths**; **North Kivu 4,150 / 2,373 → 4,469 / 2,569 = +319 reported (+286 notified) cases and
+196 reported (+182 notified) deaths**. Cases 118 + 319 = 437, leaving **8** for all other provinces;
deaths 70 + 196 = 266, leaving **5**. Consistent with INSP's "Ituri and North Kivu = 100 % of the
26 December new cases, 98.3 % of the 27 December new cases, 94.4 % of cumulative cases".

**(iv) Structural read: Ituri still falling, North Kivu's growth run over.** Block E = 13–19 Dec,
block F = 20–26 Dec, both exactly 7 days.

| Province | E: 13–19 Dec | **F: 20–26 Dec (notified)** | F/E | share of F | deaths E | deaths F | death:case F |
|---|---|---|---|---|---|---|---|
| **Ituri** | 133 | **118** | **0.8872** | **28.7 %** | 81 | 70 | **0.5932** |
| **North Kivu** | 287 | **286** | **0.9965** | **69.6 %** | 161 | 182 | **0.6364** |
| Others | 7 | **7** | **1.0000** | **1.7 %** | 3 | 5 | 0.7143 |
| **National (notified)** | **427** | **411** | **0.9625** | 100 % | **245** | **257** | **0.6253** |
| **National (as reported)** | **427** | **445** | **1.0422** | — | **245** | **271** | **0.6090** |

Worked: 118/133 = 0.887218; 286/287 = 0.996516; 411/427 = 0.962529.
Structural identity check against block-E shares (133/427 = 0.311475, 287/427 = 0.672131,
7/427 = 0.016393): 0.311475 × 0.887218 + 0.672131 × 0.996516 + 0.016393 × 1.0 = 0.276345 + 0.669789 +
0.016393 = **0.962527** ✓ (against 0.962529).
**Read: Ituri's decline is now five weeks old** (weekly ratios 0.930, 0.868, 0.994, 0.782, **0.887**)
**and North Kivu's three-week growth run has stopped** (1.123, 1.000, 1.067, 1.063, **0.9965**).
Inside North Kivu, **Beni as reported rose 1,460 → 1,595 (+135 against +113 the week before)** — but
Beni sits inside the province that absorbed the +33 reconciliation, so I do **not** read that rise as
a real re-acceleration; I read it as "flat with a book adjustment on top". The epiforecasts build
agrees that the growth is now in the secondary zones: its highest modelled P(R>1) are **Katwa 54 %,
Kalunguta 53 %, Mutwanga and Oicha 42 %**, and its Beni forecast fell from ~139 to **~119**.

**(v) Scoring the external model's health-zone call.** The 22 December build forecast **Beni ≈ 139
(90 %: 72–239) for the week to 19 December**; realised **113**, inside the interval at ≈ P30. Its
national weekly growth interval (0.959–1.036 at 30 %) bracketed the realised **notified** 0.9625
comfortably, and the realised *reported* 1.0422 near its top. The 29 December build's growth interval
(weekly **0.926–1.007** at 30 %, midpoint ≈ 0.9656) is now essentially **identical to my own
four-week geometric factor of 0.9655** — the first run in which my build and the external model agree
to three decimal places. That agreement is a reason to narrow the trend component, not to widen it.

**(vi) Disagreements and gaps, carried openly.**
(a) **The 26 and 27 December rows are blank in the series** while the narrative publishes them
(§1a(ii)); I use the narrative cumulative and say so.
(b) **The +34 / +13 retrospective step on 26 December is unexplained in this repository.** No INSP
footnote in the December narrative names a cleaning or harmonisation exercise for that date; the only
such footnotes found in `spread_summary.json` are from June–August. I therefore treat it as an
unexplained book adjustment, exclude it from the forward *flow*, and carry it as an explicit tail
allowance (§4i).
(c) **No national samples-analysed total is published in the December narrative** in this repository,
only provincial ones, so the clean national positivity decomposition cannot be run; I substitute the
two provincial denominators, which between them carry **98.3–100 %** of the daily confirmations
(§4c).
(d) **The base week is holiday-affected.** Alert volumes on 25–27 December averaged 4,370 against
5,436 on 20–24 December (−19.6 %); Ituri laboratory receipts fell from 241–245/day to 186–217/day;
North Kivu left **30 of 238 samples in progress on 27 December**. This is why I correct the level
upward by 2.5 % (§4e) and why σ₁ is not cut further.
(e) **Surveillance pay disputes are now operational, not threatened**: Beni and Oicha entry/exit
screening points abandoned from about 25 December; Oicha surveillance pillar on a 72-hour ultimatum;
Biena responders eight months unpaid and striking.
(f) **A month-long undetected Tshopo cluster was confirmed on 26 December** (Kisanga island, >30
community deaths since late November, four to five a day in the preceding week). None of it is in the
national confirmed counts yet — Tshopo notified **zero** confirmed cases in the latest week in the
epiforecasts build, and 26–27 December's new cases were 100 % / 98.3 % Ituri + North Kivu. This is a
genuine, dated upside that sits in the top half of the band and nowhere else.

## 2. Scoring the prior run

### 2a. The 2026-12-22 run's +1 (horizon_date 2026-12-27) — **now fully observed**

The prior run anchored at 2026-12-18 (**13,566 / 6,800**); its +1 was Sunday **27 December**, a
**9-day** window (19–27 December). All nine days are now published.

*Observed:* cumulative on 27 December **14,141 / 7,139**, so **+1 new = 575 cases and 339 deaths**.

| Quantity (27 Dec, 9 d) | Prior median | lo50–hi50 | lo90–hi90 | **Observed** | Verdict |
|---|---|---|---|---|---|
| DRC cases new | **549** | 500–604 | 439–693 | **575** | **4.7 % low**; realisation at the prior's **≈ P63** |
| DRC deaths new | **314** | 276–358 | 230–443 | **339** | **8.0 % low**; realisation at the prior's **≈ P65** |
| DRC cases cumulative | **14,115** | 14,066–14,170 | 14,005–14,259 | **14,141** | ≈ P63 |
| DRC deaths cumulative | **7,114** | 7,076–7,158 | 7,030–7,243 | **7,139** | ≈ P65 |

Worked percentile arithmetic. **Cases:** the prior's +1 was 71 + 478.42 × e^(0.160 z);
(575 − 71)/478.42 = 504/478.42 = 1.053466; ln = 0.052090; /0.160 = **z = 0.3256** → Φ ≈ **0.628**.
**Deaths:** 43 + 270.73 × e^(0.225 z); (339 − 43)/270.73 = 296/270.73 = 1.093342; ln = 0.089243;
/0.225 = **z = 0.3966** → Φ ≈ **0.654**. **Both inside the central 30 % band, both high.**

**The decomposition — and it matters.** Strip the 26 December reconciliation out and the prior's
+1 would have realised **541 cases** (notified 19–27 December: 71+72+50+69+47+71+55+47+59) and
**326 deaths**: cases at **≈ P47**, deaths at **≈ P58**. So:
* **the case model was essentially exact.** The prior assumed b₀ = 427/week with a +1 factor of
  0.990 and a 1 % holiday damping, i.e. a weekly-equivalent 418.5; the realised notified window was
  541 over a 9-day weight of 1.28892 weeks = **419.7/week**, a **0.3 % error**. Twenty-two rounds in,
  that is the best first-week call in the series.
* **the miss on cases is entirely the reconciliation** (+34, i.e. +6.3 % of the median), which the
  prior design deliberately put only in the *death* tail and not in the case tail at all. That design
  choice is now falsified and is changed this run (§4i).
* **the death ratio call was wrong in direction.** The prior assumed a same-window ratio path falling
  0.574 → 0.562; the realised Saturday-block ratio was **271/445 = 0.6090 as reported** and
  **257/411 = 0.6253 notified**. Even on the notified basis the realised +1 deaths (326) sat above the
  prior median. **This is the second consecutive run in which I moved the death ratio in the wrong
  direction** (the 12-15 run assumed 0.588 and realised 0.574; the 12-22 run assumed 0.574 and
  realised 0.609).

### 2b. The twenty-two-round record of the central weekly growth assumption for cases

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
| 2026-10-27 | 1.000 | 1.040 | ≈ 4 % **low** |
| 2026-11-03 | 1.012 | 0.900 | ≈ 11 % **high** |
| 2026-11-10 | 0.970 | 1.007 | ≈ 3.7 % **low** |
| 2026-11-17 | 0.985 | 1.018 | ≈ 3 % **low** |
| 2026-11-24 | 0.975 | 1.053 | ≈ 7 % **low** |
| 2026-12-01 | 1.035 (b₀ = 474/wk) | 0.885 | ≈ 14 % **high** |
| 2026-12-08 | 0.984 (b₀ = 452/wk) | 1.027 | ≈ 4 % **low** |
| 2026-12-15 | 0.990 (b₀ = 455/wk) | 0.9447 | ≈ 4.8 % **high** |
| **2026-12-22** | **0.990 × 0.99 (b₀ = 427/wk)** | **0.9625 notified / 1.0422 reported** | **≈ 0.3 % high on notified; 6 % low on reported** |

The realised **notified** weekly ratios over the last eight Saturday weeks are **0.976, 1.117, 0.885,
1.027, 0.945, 0.963** (and 0.988, 0.901 before them) — geometric mean over the last eight
**0.9765**. The realised **reported** series over the same weeks has a geometric mean of **0.9789**.
The gap between the two is the reconciliation, and it is **about +0.25 %/week on average** — small
enough to leave out of the median, large enough to matter in the tail.

### 2c. Six changes made as a result

1. **The level is set from the Mon–Sun block that aligns exactly with the unobserved part of +1.**
   Mon 21 – Sun 27 December notified = **398**; the unobserved part of +1 is Mon 28 December –
   Sun 3 January, also seven days with one of every weekday. **No day-of-week weighting is needed
   anywhere this run** — the first time that has been true. (Last run needed a 1.28892-week weight.)
2. **A +2.5 % holiday correction to the level** (398 → **408**), because alert volumes fell 19.6 %
   and both provincial laboratory denominators fell 15–25 % on 25–27 December (§4e). Named judgment
   call; the plausible range (398 to the 14-day mean 414.5) moves every case median by ±2 %.
3. **The growth path steepens**: weekly factors **0.975, 0.968, 0.962, 0.957** (four-week geometric
   **0.9655** against last run's 0.980). The *shape* follows the province build (§4f); the *level*
   follows the ensemble median (0.9625) and the refreshed epiforecasts growth interval
   (weekly 0.926–1.007, midpoint 0.9656).
4. **The death-ratio path rises 0.574→0.562 to 0.598→0.592** (§4g), tracking the realised 0.609, the
   forward provincial-mix estimate of 0.599 and the four-block mean 0.5996, with a drift of only
   **−0.002/week** rather than −0.004 — because the last two runs both over-corrected downward and
   because a falling case curve mechanically holds a same-window ratio *up*.
5. **A case reconciliation allowance is introduced for the first time** (R_cases = 40 in the top
   quartile, §4i), since 26 December falsified the prior run's "the national case series has never
   been disturbed by any harmonisation".
6. **σ is held at the +1 horizon and narrowed slightly beyond it** (0.160/0.210/0.272/0.325 →
   **0.160 / 0.205 / 0.262 / 0.312**), because the prior's +1 landed at P63/P65 — inside the central
   30 % band on both metrics — every daily increment now reconciles against a second extraction with
   zero divergences, a wire reproduces the 24 December row exactly, and my build and the external
   model now agree on the growth rate; but **two of nine +1 days are observed, which already shrinks
   the effective +1 spread from 0.160 to 0.118 without touching σ₁**, and the holiday, the pay
   strikes and the Tshopo cluster argue against cutting σ₁ further.

## 3. Frame

* **Day-of-week, verified from first principles.** 2024-01-01 was a Monday; 2024 is a leap year
  (366 mod 7 = 2) → 2025-01-01 Wednesday; 2025 = 365 d (mod 7 = 1) → **2026-01-01 Thursday**.
  Day-of-year of 2026-12-25 = 31+28+31+30+31+30+31+31+30+31+30+25 = **359**; (359−1) mod 7 =
  358 mod 7 = 1 (358 = 7×51 + 1); Thursday + 1 = **Friday**, so the anchor is a **Friday**,
  26 December a **Saturday** and 27 December a **Sunday**. 2026-12-29 has doy = 363;
  362 mod 7 = 5 (362 = 7×51 + 5); Thursday + 5 = **Tuesday** ✓ (forecast_date). First Sunday strictly
  after Tuesday 29 December is **2027-01-03** (27 December is a Sunday but is *before* the forecast
  date, so it is not a horizon); then +7 each.
* **Anchor.** `anchor_date` = **2026-12-25**, the latest date on or before the cutoff on which the
  DRC series reports cumulative confirmed cases or deaths. The CSV's last two rows (2026-12-26,
  2026-12-27) have **both count columns blank** (§1a(ii)), so neither can serve as the anchor;
  metadata `latest_date` for both count files agrees at 2026-12-25. `anchor` = **14,001 confirmed
  cases** and **7,066 confirmed deaths**. Supporting detail at that date: crude CFR 7066/14001 =
  **50.468 %**; recoveries **3,945**; **846 suspected cases in isolation**.
* **Horizons** (the first four Sundays strictly after 2026-12-29): **+1 = 2027-01-03,
  +2 = 2027-01-10, +3 = 2027-01-17, +4 = 2027-01-24**, with `days_from_anchor` = **9 / 16 / 23 / 30**
  (25 Dec → 3 Jan is 6 + 3 = 9 days; +7 each thereafter).
* **Bridging interval.** The anchor is a Friday, so **`new` at +1 spans 9 days (26 December –
  3 January inclusive)**: Sat 26, Sun 27, Mon 28, Tue 29, Wed 30, Thu 31, Fri 1, Sat 2, Sun 3 — one of
  every weekday plus an extra Saturday and an extra Sunday, and containing **New Year's Day**. Of
  those nine days **26 and 27 December are already reported (cumulative 14,141 / 7,139)**; the other
  seven, **Mon 28 December – Sun 3 January, are exactly one weekday-balanced week**, which is why no
  day-of-week weighting enters this run. +2 (4–10 Jan), +3 (11–17 Jan) and +4 (18–24 Jan) are 7 days
  each, each with one of every weekday. Block centres: base (21–27 Dec) **24 Dec**, +1 unobserved
  (28 Dec – 3 Jan) **31 Dec**, +2 **7 Jan**, +3 **14 Jan**, +4 **21 Jan** — exactly 7 days apart
  throughout, so the weekly factors apply with no fractional correction.
  On the median path the series crosses **14,500 reported confirmed cases on about 1 January**
  ((14,500 − 14,141)/56.3 per day ≈ 6.4 days after 27 December) and **15,000 on about 17 January**;
  **7,500 reported confirmed deaths on about 9 January**.
* **Country.** DRC only. Uganda is `ended`; Kenya, France, Germany and Switzerland are
  exported/medevac records with no DRC in-country effect. Four of the eight affected provinces have
  passed 42 days with no new case (AP relay, 26 December) — all inside the national total with no
  independent series in the repo. Cross-border risk belongs to the spillover forecast.

## 4. The arithmetic

### 4a. Weekly-new confirmed, on Saturday-ending and Monday–Sunday weeks

Cumulative cases at the Saturday boundaries 08-29 … 12-26 = 6041, 6604, 7200, 7672, 8067, 8544,
8978, 9455, 9964, 10467, 10920, 11376, 11821, 12318, 12758, 13210, 13637, **14082** → weekly new
**563, 596, 472, 395, 477, 434, 477, 509, 503, 453, 456, 445, 497, 440, 452, 427, 445**.
Deaths on the same boundaries (2911, 3175, 3475, 3699, 3901, 4114, 4336, 4561, 4841, 5103, 5323,
5568, 5810, 6056, 6332, 6598, 6843, **7114**) → **264, 300, 224, 202, 213, 222, 225, 280, 262, 220,
245, 242, 246, 276, 266, 245, 271**.

| 7 days ending | Cases (reported) | Cases (notified) | Deaths (reported) | Deaths (notified) | death:case (reported) |
|---|---|---|---|---|---|
| 2026-11-28 (Sat) | **497** | 497 | **246** | 246 | 0.4950 |
| 2026-12-05 (Sat) | **440** | 440 | **276** | 276 | 0.6273 |
| 2026-12-12 (Sat) | **452** | 452 | **266** | 266 | 0.5885 |
| 2026-12-19 (Sat) | **427** | 427 | **245** | 245 | 0.5738 |
| **2026-12-26 (Sat)** | **445** | **411** | **271** | **257** | **0.6090** |

**Monday–Sunday blocks** (these are the blocks that align with the forecast windows):

| Mon–Sun block | Cases (reported) | Cases (notified) | Deaths (reported) | Deaths (notified) |
|---|---|---|---|---|
| 30 Nov – 6 Dec | 12840 − 12366 = **474** | 474 | 6384 − 6082 = **302** | 302 |
| 7 – 13 Dec | 13278 − 12840 = **438** | 438 | 6635 − 6384 = **251** | 251 |
| 14 – 20 Dec | 13709 − 13278 = **431** | 431 | 6879 − 6635 = **244** | 244 |
| **21 – 27 Dec (base block)** | 14141 − 13709 = **432** | **398** | 7139 − 6879 = **260** | **247** |

Notified 21–27 December: 50+69 = 119; +47 = 166; +71 = 237; +55 = 292; +47 = 339; +59 = **398**.
Deaths 38+38 = 76; +19 = 95; +47 = 142; +45 = 187; +34 = 221; +26 = **247**.

**The daily case path 21–27 December**: 50, 69, 47, 71, 55, 47, 59. The maximum (71) is **1.25×** the
window mean of 56.86/day — again a clean block, in line with last week's 1.20× and far below the
1.70× of 17 November. **There is no backlog dump, testing step or truncation artefact inside the
notified part of the anchor week**; the only level event is the 26 December book adjustment, which is
identified exactly (§1a(ii)) and handled separately.

### 4b. Why no weekday weighting is needed this run

The base block (Mon 21 – Sun 27 Dec), the unobserved part of +1 (Mon 28 Dec – Sun 3 Jan), +2
(Mon 4 – Sun 10 Jan), +3 (Mon 11 – Sun 17 Jan) and +4 (Mon 18 – Sun 24 Jan) are **all Monday-to-Sunday
weeks with one of every weekday**. The 9-day +1 window has an extra Saturday and an extra Sunday —
but **those two extra days are 26 and 27 December, both already reported**, so their weekday factors
are irrelevant: they enter the forecast as the observed integers 140 and 73, not as modelled days.
Last run's ±8 % instability in the estimated Sunday factor (0.985 one week, 1.002 the next) therefore
contributes **nothing** to this run's +1 median. That is one of the two reasons the effective +1
spread falls to 0.118 (§4h).

### 4c. Is the decline real, or a testing effect? (the two-province test)

**The national samples-analysed total is not published in this repository for any day in December**,
so I run the test provincially. The two provinces carry **98.3–100 %** of the daily confirmations.

**Ituri** (the declining province): samples received/tested **245 (20 Dec), 241 (21 Dec), 186
(25 Dec), 217 (26 Dec), 186 (27 Dec)** against 231–245/day in the week to 21 December. New-sample
positivity **16.8 % (19 Dec), 16.5 % (20), 8.6 % (21), 11.9 % (25), 9.5 % (26), 9.0 % (27)** against
**11.2–17.8 %** a fortnight earlier and **17.8–24 %** in early December. Denominator down ~20 % over
the holiday, positivity down to **~9 %** — i.e. **positivity roughly halved while the denominator fell
only modestly, so Ituri's decline is real and is not a testing artefact**.

**North Kivu** (the plateauing province): analysed **236 (20 Dec), 249 (21), …, 287 (25), 230 (26),
208 of 238 received with 30 in progress (27)**, against 2,182 analysed over the previous week
(~312/day). New-sample positivity **28 % (20 Dec), 18 % (21), 13 % (25), 17 % (26), 21 % (27)**
against a pooled 13.2 % the previous week. **Denominator down ~25 %, positivity up.** The two move in
opposite directions, so North Kivu's flat notified count (286 against 287) understates the underlying
pressure: at the previous week's denominator the same positivity would have produced more
confirmations. **This is the single strongest argument against a steeper national fade**, and it is
why the +1 factor (0.975) sits above the ensemble median (0.9625).

**What this licenses.** A median *below* the current level, driven by Ituri and by the periphery going
quiet, with North Kivu roughly flat and turning down only slowly. It does **not** license projecting
national growth, and it does **not** license a steep collapse while North Kivu is still converting
secondary zones with positivity rising on a shrunken denominator.

### 4d. Central growth — an ensemble of twelve

All computed here, by hand, from in-repo data.

| # | Framing | g/week |
|---|---|---|
| 1 | Last **Mon–Sun ratio, notified**: 398/431 | **0.9234** |
| 2 | Last **Mon–Sun ratio, as reported**: 432/431 | **1.0023** |
| 3 | **Two-week per-week, notified**: √(398/438) | **0.9532** |
| 4 | Non-overlapping **14-day blocks, notified**: 912 (30 Nov–13 Dec) → 829 (14–27 Dec), per week | **0.9534** |
| 5 | Last **Saturday-week ratio, notified**: 411/427 | **0.9625** |
| 6 | Last **Saturday-week ratio, as reported**: 445/427 | **1.0422** |
| 7 | **Geometric mean of the last three Mon–Sun ratios, notified**: (398/474)^(1/3) | **0.9434** |
| 8 | Log-linear fit to the ten non-overlapping **Saturday-ending weeks** 509, 503, 453, 456, 445, 497, 440, 452, 427, 445 | **0.9858** |
| 9 | Non-overlapping **28-day blocks, as reported**: 1,851 (1–28 Nov) → 1,764 (29 Nov–26 Dec) | **0.9880** |
| 10 | **Structural**, provincial weekly ratios × block-E shares | **0.9625** |
| 11 | **Intra-week slope** of the base block: last 3 d (53.667/day) vs first 3 d (55.333/day) over a 4-day centre gap | **0.9479** |
| 12 | **epiforecasts latest growth rate**, 30 % CrI midpoint (−0.005/day) × 7 | **0.9656** |

Worked arithmetic for **#1**: 398/431 = **0.923434**.
Worked arithmetic for **#3**: 398/438 = 0.908676; ln = −0.095766; /2 = −0.047883 → e^ = **0.953246**.
Worked arithmetic for **#4**: 12,840 − 12,366 = 474 and 13,278 − 12,840 = 438, so 30 Nov–13 Dec =
**912**; 431 + 398 = **829**; 829/912 = 0.909000; ln = −0.095409; /2 = −0.047705 → e^ = **0.953416**.
Worked arithmetic for **#5**: 411/427 = **0.962529**.
Worked arithmetic for **#7**: 398/474 = 0.839662; ln = −0.174746; /3 = −0.058249 → e^ = **0.943416**.
Worked arithmetic for **#8**: x = 0…9, x̄ = 4.5, Σ(x−x̄)² = 2(20.25+12.25+6.25+2.25+0.25) = **82.5**;
ln y = 6.232448, 6.220590, 6.115892, 6.122493, 6.098074, 6.208590, 6.086775, 6.113682, 6.056784,
6.098074. Σ(x−x̄)·ln y = (−28.046016 − 21.772065 − 15.289730 − 9.183740 − 3.049037) + (3.104295 +
9.130163 + 15.284205 + 21.198744 + 27.441333) = −77.340588 + 76.158740 = **−1.181848**;
slope = −1.181848/82.5 = **−0.0143254**/week → g = e^(−0.0143254) = **0.985777**.
Worked arithmetic for **#9**: 12,318 − 10,467 = **1,851**; 14,082 − 12,318 = **1,764**; 1764/1851 =
0.953000; ln = −0.048143; /4 = −0.012036 → e^ = **0.988036**.
Worked arithmetic for **#10**: 0.311475 × 0.887218 + 0.672131 × 0.996516 + 0.016393 × 1.0 =
0.276345 + 0.669789 + 0.016393 = **0.962527**.
Worked arithmetic for **#11**: first three 50+69+47 = 166 → 55.3333/day (centre 22 Dec); last three
55+47+59 = 161 → 53.6667/day (centre 26 Dec); 53.6667/55.3333 = 0.969886; ln = −0.030576;
× (7/4) = −0.053508 → e^ = **0.947898**.
Worked arithmetic for **#12**: (−0.011 + 0.001)/2 = −0.005/day; × 7 = −0.035 → e^ = **0.965606**.

Sorted: 0.9234, 0.9434, 0.9479, 0.9532, 0.9534, 0.9625, 0.9625, 0.9656, 0.9858, 0.9880, 1.0023,
1.0422.
**Median of the twelve = (0.962527 + 0.962529)/2 = 0.9625; geometric mean = 0.9687** (sum of logs
−0.381104, mean −0.0317587).
Dispersion of the logs: Σ squared deviations 0.0112661, variance (n−1 = 11) 0.00102419 →
**SD = 0.0320 per week**, against 0.0465 last run. Nine of the twelve lie in 0.92–0.97; the two
"as reported" estimators (#2, #6) are the only ones above 0.99 other than the two long-window fits,
and the gap between them and the notified estimators **is precisely the 26 December reconciliation**.

### 4e. The level, and the holiday correction

Nested windows of **notified** flow ending 27 December:

* last 7 days (21–27 Dec) = **398** → 56.857/day
* last 14 days (14–27 Dec) = 431 + 398 = 829 → **414.5/week** → 59.214/day
* last 21 days (7–27 Dec) = 438 + 431 + 398 = 1,267 → **422.33/week** → 60.333/day
* last 28 days (30 Nov–27 Dec) = 474 + 1,267 = 1,741 → **435.25/week** → 62.179/day

Monotone decreasing as the window shortens — exactly what a declining series produces, and exactly why
the four-window mean (1,670.08/4 = **417.52**) is a *lagging* estimator of the current level.

**But the shortest window is holiday-contaminated**, which was not true last run. Three in-repo
measurements of the contamination, all from §1: alert volumes averaged **4,370 on 25–27 December
against 5,436 on 20–24 December (−19.6 %)**; Ituri laboratory receipts fell from **241–245/day to
186–217/day**; North Kivu analysed **208 of 238 received on 27 December with 30 still in progress**.
A naive proportional correction (≈ 20 % throughput loss over ≈ 2.5 of 7 days ≈ 7 % of the week) is too
aggressive, because confirmations are not proportional to throughput — backlogs catch up inside the
next window, and part of the fall in alerts reflects genuinely fewer cases. **I take a 2.5 %
correction: b₀ = 398 × 1.025 = 407.95 ≈ 408 cases/week = 58.29/day**, with the base-block centre at
24 December. *This is the single biggest judgment call in the run and it is named as such.* The
defensible range is **398 (no correction) to 414.5 (the 14-day mean)**; the ends move every case
median by **−2.4 % / +1.6 %**, i.e. about P45 to P54 of my own +1 distribution.

**Robustness check.** Two routes to the +1 weekly-equivalent rate converge: (a) my route,
b₀ = 408 with a +1 factor of 0.975 → **397.80/week**; (b) the "no correction, ensemble median"
route, b₀ = 398 with 0.9625 → **383.08/week**; (c) the "lagging level, ensemble median" route,
b₀ = 417.52 with 0.9625 → **401.86/week**. My route sits between (b) and (c) and within 1 % of (c).

On right-truncation: the anchor day (25 December) is internally complete — its 55 confirmations are
confirmed by the parser's independent extraction, and two further days are published. Two
truncation-like items run the same way: **North Kivu left 30 of 238 samples under analysis on
27 December** and **7 of 237 on 26 December**, a pipeline that pushes confirmations into the +1
window; and the **Tshopo/Kisanga cluster** (>30 community deaths since late November, confirmed
26 December) is an undated and unquantified pool whose confirmation would add to both metrics.
Neither is quantified well enough to move the median; both widen the upper tail.

### 4f. Central path for cases

Weekly factors applied to b₀ = 408/week, with block centres 24 Dec (base) → 31 Dec (+1 unobserved) →
7 Jan (+2) → 14 Jan (+3) → 21 Jan (+4), all exactly 7 days apart.

| Block | window | days | weekly factor | cumulative factor | weekly-equivalent rate | treatment |
|---|---|---|---|---|---|---|
| base | 21–27 Dec | 7 | — | 1 | **398 observed, 408 holiday-corrected** | — |
| +1 | **26 Dec – 3 Jan** | **9** | **0.975** | 0.975000 | 397.80 | **140 cases observed (26–27 Dec) + 7 forecast days** |
| +2 | 4–10 Jan | 7 | **0.968** | 0.943800 | 385.07 | 7 forecast days |
| +3 | 11–17 Jan | 7 | **0.962** | 0.907936 | 370.44 | 7 forecast days |
| +4 | 18–24 Jan | 7 | **0.957** | 0.868894 | 354.51 | 7 forecast days |

Worked: 408 × 0.975 = **397.80**; × 0.968 = **385.07**; × 0.962 = **370.44**; × 0.957 = **354.51**.
Four-week geometric factor: 0.975 × 0.968 = 0.943800; × 0.962 = 0.907936; × 0.957 = 0.868894;
ln = −0.140522; /4 = −0.035131 → **0.96548/week**, i.e. a fade of ~3.45 %/week against last run's
2.0 %. That sits **between the ensemble median (0.9625) and geometric mean (0.9687)** and is
**within 0.001 of the refreshed epiforecasts growth-rate midpoint (0.9656)**.

**The +1 median, derived explicitly.**
*Observed part:* **140** cases, the published cumulative change 14,141 − 14,001 over 26–27 December
(SitRep N°226 and N°227, §1a(ii)) — which includes the +34 book adjustment of 26 December.
*Forecast part (Mon 28 Dec – Sun 3 Jan, seven days, one of every weekday, no weighting needed):*
397.80 × 1.000 = 397.80, then a **New Year damping of ×0.99** (below) → **393.82**.
+1 median = 140 + 393.82 = **533.82 → 534**.
+2 median = 385.07 → **385**. +3 median = 370.44 → **370**. +4 median = 354.51 → **355**.
(No damping at +2…+4: any holiday deficit in +1 partly reappears as catch-up in the +2 week, which is
also why the damping is only 1 %.)

Cumulative: 14,001 + 534 = **14,535**; +385 = **14,920**; +370 = **15,290**; +355 = **15,645**.

**A two-province cross-check of the median — and the source of the factors.** Building forward from
the observed notified composition of 20–26 December (Ituri 118, North Kivu 286, others 7) with
**Ituri at 0.89 → 0.90 → 0.91 → 0.92** (its four-week geometric is 0.8795 and its two-week geometric
0.8331; I let the decline decelerate as it approaches the floor it has now tested three times),
**North Kivu at 0.995 → 0.985 → 0.975 → 0.965** (a gentle turn, because its growth stopped this week
and its largest zone is flat, but its new-sample positivity rose on a shrunken denominator and four
of its secondary zones carry modelled P(R>1) of 42–54 %), and **others at 1.00** throughout:

* +1: I 118×0.89 = 105.02; NK 286×0.995 = 284.57; O 7.00 → **396.59**; factor 396.59/411 = **0.96494**
* +2: 105.02×0.90 = 94.52; 284.57×0.985 = 280.30; 7.00 → **381.82**; factor **0.96276**
* +3: 94.52×0.91 = 86.01; 280.30×0.975 = 273.29; 7.00 → **366.30**; factor **0.95935**
* +4: 86.01×0.92 = 79.13; 273.29×0.965 = 263.72; 7.00 → **349.85**; factor **0.95509**

Four-week geometric from this build: 349.85/411 = 0.851217; ln = −0.161088; /4 = −0.040272 →
**0.96053**. **The published weekly factors (0.975, 0.968, 0.962, 0.957) are the build's shape
(0.965, 0.963, 0.959, 0.955) shifted up by about 0.2–1.0 points per week** toward the ensemble
geometric mean and the long-window fits, because the build's provincial factors are themselves
judgment calls and because the build is fitted to the *notified* base while the target is the
*reported* series, which has run about 0.25 %/week above notified.

**The judgment calls, named.**
* **+1 set to 0.975, above the ensemble median of 0.9625 and well below the raw reported 1.0422.**
  *For a higher factor:* North Kivu's new-sample positivity rose to **21 % on 27 December** on a
  denominator down a quarter; **30 of 238 samples were still in progress** on 27 December;
  27 December's 59 cases were 25.5 % above 26 December's 47; the base week lost ~20 % of its alert
  volume to the holiday; the four long-window estimators (#2, #6, #8, #9) all sit at 0.986–1.042; a
  **newly confirmed Tshopo cluster** sits outside the current flow entirely.
  *For a lower factor:* the notified week-on-week is 0.9234; the three-week geometric 0.9434; the
  14-day block ratio 0.9534; Ituri's positivity roughly halved to ~9 %; **four of eight provinces are
  past 42 days**; the epiforecasts 30 % Rt interval is now **almost entirely below one** for the first
  time; North Kivu's Beni vaccination round put **~3,540 people including ~1,000 high-risk contacts**
  through in the seven days to 27 December.
  **I take a factor above both the ensemble and the build at +1, closer to the build thereafter.**
* **+2 to +4 at 0.968, 0.962, 0.957 — a gently accelerating fade with dated causes.** The causes are
  (i) **Ituri's five-week decline**, now with new-sample positivity halved to ~9 % on a denominator
  down only ~20 %; (ii) **four of the eight affected provinces past 42 days** (AP relay, 26 December);
  (iii) **North Kivu's three-week growth run ended** (287 → 286 notified); (iv) **the Beni
  vaccination round scaled to 549–834 persons/day over 21–27 December**, reaching 14,369 cumulative
  including 2,073 high-risk contacts, with a plausible effect on confirmations from mid-January;
  (v) the external model's latest Rt 30 % interval (0.85–1.01) sitting below one.
  **Explicitly weighed and found not to support a steeper fade:** the **North Kivu vaccination round
  is again down to 130 doses of 14,500** with the pillar flagging "a rupture of financing and of
  supply", and **Ituri's frontline round closed on 24 December at 79.5 % of target** and
  **Haut-Uélé's on a budget over-run** — so two and a half of the four provincial rounds are
  stock-out or closed inside the window; **contact follow-up fell to 71.2 % nationally and 65.4 % in
  North Kivu on 27 December**, with Mutwanga at 30.4 % and 1,107 Beni contacts never seen;
  **screening points around Beni and Oicha were abandoned from about 25 December over unpaid
  bonuses** and the Oicha surveillance pillar issued a 72-hour suspension ultimatum; **138 verified
  attacks on health care as of 18 December** and CODECO attacks on Drodro on 18 and 22 December that
  suspended seven humanitarian organisations.
* **Intervention effects, assessed rather than assumed.** The evidence supports a **real but modest**
  pharmaceutical contribution in North Kivu in the back half of the window (a genuine Beni ring/
  frontline scale-up, ~3,540 doses in seven days, 2,073 cumulative high-risk contacts) and
  essentially none elsewhere (Ituri closed, Haut-Uélé stopped, Tshopo already at 116 % of target).
  Non-pharmaceutical performance **deteriorated** on every measured axis — contact tracing, points of
  entry, burial completion, responder pay, security. On balance the evidence supports a continuing
  reported decline driven by Ituri and by the periphery going quiet, with the intervention effect a
  secondary and partly offset contributor.
* **No turning point is imposed.** The median path is **534 (9 d, of which 140 observed), 385, 370,
  355** — i.e. per-day 59.3, 55.0, 52.9, 50.7 against the base block's 56.9 notified / 61.7
  holiday-corrected. Cumulative new cases over the four windows (1,644 over 30 days = 54.80/day) are
  **11.9 % below** the last 28 days' 62.18/day notified. Anything sharper needs the lower half of the
  band.
* **New Year, and the 16 and 25–26 December precedents.** +1 contains New Year's Eve and New Year's
  Day. INSP has published a situation report on essentially every day since May, including Christmas
  Day (N°225) and Boxing Day (N°226), and the three observed shutdown/holiday episodes in this series
  — 19 October, 16 December and 24–26 December — produced dips of at most two days followed by
  rebounds (27 December was 25.5 % above 26 December). I therefore impose only a **−1 % damping** on
  the +1 median (≈ −4 cases) and rely on σ for the rest.

**Benchmark checks.**
(a) Implied Rt with the US CDC-cited **average interval between cases of 10–16 days** (mid-point
13 d), Rt = g^(13/7) = g^1.857: at +1 the factor 0.975 → Rt = e^(−0.025318 × 1.857) = **0.9541**; on
the four-week geometric 0.96548 → Rt = e^(−0.035131 × 1.857) = **0.9374**. The median therefore sits
**below 1 throughout**, squarely inside the 29 December epiforecasts 30 % interval (0.85–1.01), well
inside its 90 % interval (0.64–1.33), and far below the US CDC R0 of 2.51.
(b) Tail Rt, computed from the **published integers** at +4 relative to b₀ = 408 via
g = (new₊₄/408)^(1/4) and Rt = g^1.857:
**P05** 212/408 = 0.519608, ln = −0.654928, /4 = −0.163732 → g = **0.8490**, Rt = **0.738** — close to
the 2007 Uganda BDBV post-intervention point estimate (0.50, CI 0.17–1.15);
**P25** 287/408 = 0.703431, ln = −0.351731, /4 = −0.087933 → g = **0.9158**, Rt = **0.849**;
**P50** 355/408 = 0.870098, ln = −0.139150, /4 = −0.034788 → g = **0.9658**, Rt = **0.937**;
**P75** 438/408 = 1.073529, ln = 0.070955, /4 = 0.017739 → g = **1.0179**, Rt = **1.034**;
**P95** 602/408 = 1.475490, ln = 0.389137, /4 = 0.097284 → g = **1.1022**, Rt = **1.198** — inside the
2007 pre-control interval (1.55, 1.02–2.36) and below its point estimate, and inside the
epiforecasts 90 % interval (0.64–1.33).
(c) Throughput, using the two provincial denominators: on the median path North Kivu runs near
266/week at +4 (≈75 % share), i.e. ~38/day against 208–287 samples analysed/day — roughly 13–18 %
new-sample positivity, essentially the observed 13–21 %. The **P95 at +4 of 602/week** implies
~450/week in North Kivu, ~64/day, i.e. ~25–30 % positivity on current volume — above the week's level
but **below the 28 % recorded on 20 December**, so the top of the band is attainable without a record.
The **P05 at +4 of 212/week** implies ~159/week in North Kivu, ~11 % positivity, just below the 13 %
of 25 December, so the bottom is attainable too.
(d) At the epiforecasts 30 % multiplier (1.5–2.9×) the +4 median cumulative of 15,645 maps to
**≈ 23,500–45,400 true infections**. Context only; this forecast is of reported counts.

### 4g. Deaths and CFR — the mean-reversion runs the other way this week

Same-window new deaths / new cases on the twelve Saturday blocks ending 10 Oct – 26 Dec: **0.51152,
0.47170, 0.55010, 0.52087, 0.48565, 0.53728, 0.54382, 0.49497, 0.62727, 0.58850, 0.57377, 0.60899**.
Eight-block mean (7 Nov – 26 Dec) **0.55753** (sum 4.46025).
Four-block mean (5 Dec – 26 Dec) **0.59963**.
Pooled trailing ratios, each computed from the cumulatives ending 27 December:
* 7 days (21–27 Dec): 260/432 = **0.60185** (notified 247/398 = 0.62060)
* 14 days (14–27 Dec): (7139−6635)/(14141−13278) = 504/863 = **0.58401**
* 21 days (7–27 Dec): 755/1,301 = **0.58033**
* 28 days (30 Nov–27 Dec): 1,057/1,775 = **0.59549**

Lagged estimator deaths(week t)/cases(week t−1) on Saturday blocks: **0.53070 (14 Nov), 0.55281
(21 Nov), 0.55533 (28 Nov), 0.60455 (5 Dec), 0.54204 (12 Dec)… ** reindexed to the newest six:
242/456 = 0.53070, 246/445 = 0.55281, 276/497 = 0.55533, 266/440 = 0.60455, 245/452 = 0.54204,
271/427 = **0.63466**; six-value mean **0.57001**.

Crude cumulative CFR: 49.947 % (12 Dec) → 50.180 % (19 Dec) → 50.518 % (26 Dec) → **50.484 %
(27 Dec)** — **+0.34 points in seven days**, re-accelerating from +0.23.
Resolved-case CFR: 7,139/(7,139+3,963) = 7,139/11,102 = **64.30 %**, up from 64.00 %.
Recoveries 3,849 → **3,963** in eight days = **14.3/day**, down from 18.3/day.

**Is the step-down over?** Daily confirmed deaths 21–27 December are **38, 38, 19, 47, 45, 34, 26** —
mean **35.29/day** against **34.86/day** over 14–20 December and **35.00/day** over 13–19 December. So
the deaths level has been **flat at ~35/day for three weeks** after the early-December peak of
39.4/day, while the case level fell. That is the whole story of the ratio.

**The provincial decomposition of the ratio.** Over block F (notified): Ituri 70/118 = **0.5932**;
North Kivu 182/286 = **0.6364**; others 5/7. Over block E: Ituri 81/133 = **0.6090**; North Kivu
161/287 = **0.5610**. Two-week pooled, which is the stable alternative: **Ituri 151/251 = 0.60159**;
**North Kivu 343/573 = 0.59860**. The two provinces have converged on ≈ 0.60, so the mix no longer
matters much — and at 70 and 182 deaths the single-block provincial ratios carry Poisson standard
errors of roughly ±0.060 and ±0.040 on the ratio, so I do **not** read the week-to-week swap as
structural.

**Forward mix estimate, two-week pooled provincial ratios** (Ituri 0.60159, NK 0.59860, others 0.60):
* at the §4f build's **+1 shares** (105.02/396.59 = 0.26481, 284.57/396.59 = 0.71753,
  7.00/396.59 = 0.01765): 0.159308 + 0.429513 + 0.010590 = **0.59941**
* at its **+4 shares** (79.13/349.85 = 0.22618, 263.72/349.85 = 0.75381, 7.00/349.85 = 0.02001):
  0.136068 + 0.451231 + 0.012006 = **0.59931**

i.e. **flat at 0.599 across horizons**.

**Why the national ratio stays high, from in-repo evidence.**
* **Community deaths confirmed post-mortem remain the majority**: 17 of 26 (65 %) on 27 December,
  14 of 34 (41 %) on 26 December, 25 of 45 (56 %) on 25 December, 28 of 43 (65 %) on 19 December —
  an eight-day mean near 57 %. The structural driver of a high counted ratio is intact.
* **Live-case finding is deteriorating faster than death ascertainment.** Contact follow-up fell to
  **71.2 % nationally and 65.4 % in North Kivu** on 27 December, with **1,107 Beni contacts never
  seen** and Mutwanga at 30.4 %; **entry and exit screening around Beni and Oicha was abandoned from
  about 25 December**; Ituri point-of-entry completeness fell from 100 % to 75.8 % on 27 December.
  Fewer live cases found at the same death flow mechanically raises the counted ratio.
* **North Kivu carries the higher provincial CFR and the rising share of flow**: 2,588/4,515 =
  **57.3 %** against Ituri's 4,245/8,853 = **48.0 %**, and North Kivu took **78.0 %** of the
  27 December new cases.
* **A falling case curve mechanically holds the same-window ratio up.** With ~43 % of confirmed deaths
  carrying a real lag and the curve falling at ~3.45 %/week, the upward bias on a same-window ratio is
  roughly 0.43 × 3.45 % ≈ 1.5 % of the ratio ≈ **+0.009** — larger than the drift I apply.
* **Against a further rise:** the 14- and 21-day pooled ratios (0.584, 0.580) and the lagged mean
  (0.570) all sit below 0.599; recoveries continue at 14/day; North Kivu case-management capacity held
  (674 in beds on 27 December, occupancy 454/562, 116–133 admissions a day), so there is no collapse
  of access inside the window.

**Central same-window ratio path 0.598, 0.596, 0.594, 0.592** (weekly-equivalent, applied to the
weekly-equivalent case rates of §4f). Construction, with each input named: I take **0.598 at +1** —
the forward provincial-mix estimate (0.599) and the four-block mean (0.5996), which bracket the
realised reported 0.6090 from below and the 14/21-day pooled 0.584/0.580 from above — and let it
**drift down by only 0.002/week** toward the 28-day pooled 0.5955 and the lagged mean 0.5700. This is
a **+0.024 to +0.030 shift from last run's 0.574 → 0.562 path**, the direction the +1 scoring
demanded, and the drift is **halved** because the last two runs both over-corrected downward.

**The +1 median, derived explicitly.**
*Observed part:* **73** confirmed deaths, the published cumulative change 7,139 − 7,066 over
26–27 December (34 then 26 notified, plus the +13 net book adjustment).
*Forecast part (Mon 28 Dec – Sun 3 Jan, seven days):* 0.598 × 393.82 (the damped +1 case rate) =
**235.50**.
+1 median deaths = 73 + 235.50 = **308.50 → 309**; cumulative 7,066 + 309 = **7,375**.
* +2: 0.596 × 385.07 = 229.50 → **230**; cumulative **7,605**
* +3: 0.594 × 370.44 = 220.04 → **220**; cumulative **7,825**
* +4: 0.592 × 354.51 = 209.87 → **210**; cumulative **8,035**

*Note on the effective +1 ratio.* The +1 **window** ratio is 309/534 = **0.579**, not 0.598, because
26–27 December came in with a low death:case ratio (73/140 = 0.521, the 26 December day being
34 deaths on 47 cases and the 27th 26 on 59). This is arithmetic, not a second assumption.

Implied deaths/day: 309/9 = **34.3**, 230/7 = **32.9**, 220/7 = **31.4**, 210/7 = **30.0**, against
**35.29/day** observed over 21–27 Dec notified, **36.0/day** over the last 14 days (504/14),
**35.95/day** over the last 21 (755/21) and **37.75/day** over the last 28 (1,057/28). **The median
starts just below the 7-day level and fades with the case path.**
Implied crude cumulative CFR: 7375/14535 = **50.74 %**, 7605/14920 = **50.97 %**, 7825/15290 =
**51.18 %**, 8035/15645 = **51.36 %** — a rise of **0.88 points over 30 days (+0.20/week)**, slower
than the +0.34/week just observed. Increment CFR over the four windows **969/1,644 = 58.9 %**:
**above** the in-repo historical BDBV band of 25–51 % and above every realised Saturday block except
5 December's 0.627, which is the intended behaviour given the evidence above. The **cumulative** crude
CFR crosses 51 % on the median at about +3 — a flag, not an error: this outbreak's *increment* ratio
has been above the historical band for four months.

*Lag treatment.* I model deaths off same-window cases with an elevated ratio rather than off lagged
cases, because **a majority of confirmed deaths in this series are community deaths confirmed
post-mortem** (17 of 26 on 27 December; ~57 % over the last eight days), for which the lag between
case confirmation and death confirmation is **zero by construction** — the same record creates both.
The remaining ~43 % carry a real lag, which biases the same-window ratio upward by ~0.009 on a curve
moving at 3.45 %/week — the same size as four weeks of my drift, and in the opposite direction, so
the two roughly cancel. The lagged alternative would give ~0.570 × 408 × 0.975 = **226.7/week** at +1,
i.e. about 73 + 226.7 × 0.99 = **297** over the window, ~4 % below my median — roughly the **P40** of
my +1 death distribution, so the two models are close and my choice is the slightly higher one.

*Where the data were too thin:* the small provinces' block-F total is **7 cases and 5 deaths**, so
their 0.714 ratio is a rounding artefact and is not extrapolated as such (their case factor is damped
to 1.00 and their ratio is set to 0.60 in the mix estimates for completeness); the Ituri/North Kivu
ratio swap between blocks E and F is within Poisson noise and is deliberately *not* given a structural
reading; **no national samples-analysed denominator exists for any December day in this repository**,
so the positivity test could only be run provincially (§4c); **the +34/+13 book adjustment of
26 December is unexplained in this repository**, so its recurrence rate can only be estimated from
the observed spacing of such events (one in the nine weeks since the October exercise), which is thin;
and **the Tshopo/Kisanga cluster is reported only as officials' statements with no case definition
and no statement of how many of the >30 deaths were laboratory-confirmed**, so it enters only as an
upper-tail widener and not as a median component.

### 4h. Intervals — coherent percentile paths and the dependence assumed

**Dependence.** The dominant uncertainty is about the **regime** — whether Ituri's five-week decline
continues or floors; whether North Kivu's flat week is a genuine turn or a holiday-throughput artefact
masking a still-growing secondary-zone wave (its new-sample positivity rose to 21 % on a denominator
down a quarter); whether the near-exhaustion of North Kivu's 14,500 doses and the closure of the
Ituri and Haut-Uélé rounds show up inside the window; whether the collapse of contact tracing to
65 % in North Kivu, the abandonment of Beni/Oicha screening points over unpaid bonuses and the Oicha
surveillance ultimatum suppress reported counts or raise them through untraced chains surfacing as
post-mortem confirmations; whether the Tshopo/Kisanga cluster converts into confirmations; and
whether another book adjustment lands. Regimes persist across weeks; week-to-week counting noise is
small by comparison (398 cases per 7-day window implies a Poisson CV of ~5.0 %). I therefore assume
the four weekly increments are **perfectly positively dependent through a single latent draw**: for a
standard normal draw z,

`new_cases(+1) = 140 + 393.82 × e^(0.160 z) + A_c(p)` (the 140 is observed and carries no uncertainty)
`new_cases(+h) = median_cases(+h) × e^(σ_h z) + A_c(p)` for h = 2,3,4 with `σ = 0.205, 0.262, 0.312`,
`new_deaths(+1) = 73 + 235.50 × e^(0.225 z) + A_d(p)`,
`new_deaths(+h) = median_deaths(+h) × e^((σ_h + ρ_h) z) + A_d(p)` with **the same z** and
`ρ = 0.075, 0.083, 0.090`, and `A_c`, `A_d` the reconciliation add-ons of §4i.
Combined death exponents **0.225 (on the unobserved week of +1), 0.280, 0.345, 0.402**.

Using the same z for deaths encodes that an upside case path is a detection-degraded,
community-death-heavy, North-Kivu-weighted path and therefore carries a higher death:case ratio,
while a downside case path is one in which live-case finding collapsed, which also raises the ratio a
little; the monotone choice is the conservative one. **A consequence worth stating:** the implied
increment death:case ratio never falls below ~0.51 even at P05 (108/212 at +4), i.e. this structure
does **not** contain a scenario in which cases fall *and* the death ratio collapses back to its
October level of 0.47–0.49. That is a deliberate restriction of the lower tail for deaths, justified
by the lag mechanism and by the ~57 % community-death share, but it is an assumption and it is the one
I would most expect to be wrong.
Each reported percentile is **one internally consistent scenario path** in which a path that is low at
+1 stays low at +2…+4. Consequently `cumulative = anchor + Σ new` holds **exactly at every
percentile**, and in particular the +1 cumulative quantile equals anchor + the matching +1 new
quantile. This is the *widest* coherent choice for the cumulative (perfect dependence maximises the
sum's spread).

**Calibrating the case width.** Week-on-week log ratios of the seventeen non-overlapping
Saturday-ending weeks (563, 596, 472, 395, 477, 434, 477, 509, 503, 453, 456, 445, 497, 440, 452, 427,
445): +0.056963, −0.233262, −0.178093, +0.188631, −0.094473, +0.094473, +0.064937, −0.011858,
−0.104699, +0.006601, −0.024418, +0.110516, −0.121816, +0.026912, −0.056876, **+0.041294**.
Mean −0.235168/16 = −0.014698.
Restricted to the **last eight** ratios (−0.104699, +0.006601, −0.024418, +0.110516, −0.121816,
+0.026912, −0.056876, +0.041294): mean −0.122486/8 = −0.015311, Σ squared deviations 0.0424436,
variance (n−1 = 7) 0.0060634 → **SD = 0.0779** (against 0.0746 last run).
I use **s_noise = 0.100**, about 1.28× the recent-regime value. It is **raised from 0.095** on a
deliberate netting: against it, every daily increment now reconciles against a second extraction with
**zero divergences** and a wire reproduces the 24 December row exactly; for it, New Year falls inside
+1, the base week lost ~20 % of its alert volume, the series' own 26 and 27 December rows are blank,
two surveillance pillars are on strike or ultimatum, and **the 26 December book adjustment showed that
the reported series can move 8 % of a week in a day for reasons not explained anywhere in this
repository**.
Trend uncertainty from the twelve ensemble g values of §4d: SD **0.0320**, down from 0.0465.
I use **s_trend = 0.060** (down from 0.065), above the ensemble SD because the ensemble's tightness
understates the live structural disagreement between the notified reading (0.9234–0.9625) and the
reported reading (1.0023–1.0422) that the backward-looking estimators cannot resolve.
Mechanical combination at horizon h = √(0.100² + (h × 0.060)²):
h=1 √(0.010000+0.003600) = **0.1166**; h=2 √(0.010000+0.014400) = **0.1562**;
h=3 √(0.010000+0.032400) = **0.2059**; h=4 √(0.010000+0.057600) = **0.2600**.

**Delivered spreads: 0.160 (on the unobserved week of +1), 0.205, 0.262, 0.312** — above the
mechanical value by 1.37×, 1.31×, 1.27×, 1.20×, i.e. **the same inflation discipline as the last six
runs** (1.10–1.39). Because 140 of the +1 median's 534 is certain, the *effective* multiplicative
spread on the +1 window is 0.160 × (393.82/533.82) = **0.118**, materially narrower than last run's
effective 0.139 even at an unchanged σ₁.
Reasons the width is **narrower than last run** (0.160/0.210/0.272/0.325), each tied to something
measured this run: the prior's +1 landed at **P63 on cases and P65 on deaths** — inside the central
30 % band on both; **ensemble log-SD fell 0.0465 → 0.0320**; **two of nine +1 days are already
reported**, and they are the two days whose weekday factors were least stable; the base block and all
four forecast blocks are **weekday-identical**, removing the day-of-week term entirely; the daily
increments are confirmed by a second extraction path on **seven of seven days with no divergence**; a
wire reproduces the 24 December row exactly; the provincial decomposition closes to within the
unallocated 8 cases / 5 deaths; and **my build and the refreshed epiforecasts growth interval now
agree to within 0.001/week**.
Reasons the width is **not cut further**: **New Year's Eve and New Year's Day fall inside +1**, with
Christmas the only precedent and it one week old; **the 26 December reconciliation is unexplained and
moved the reported week by 8 %**; **contact follow-up fell to 71.2 % nationally and 65.4 % in North
Kivu**, with Mutwanga at 30.4 % and 1,107 Beni contacts never seen; **Beni and Oicha screening points
were abandoned from about 25 December** and the Oicha surveillance pillar is on a 72-hour ultimatum;
**North Kivu has 130 doses left of 14,500** while Ituri's and Haut-Uélé's rounds are closed;
**a month-long undetected Tshopo cluster was confirmed on 26 December with >30 community deaths**;
**138 verified attacks on health care** with CODECO attacks on Drodro suspending seven humanitarian
organisations; and **Ituri and North Kivu are still moving on different trajectories**.

A 50 % interval at +1 is 140 + 393.82 × e^(±0.6745 × 0.160) = **494–579** and a 90 % interval
140 + 393.82 × e^(±1.645 × 0.160) = **443–662** (before the case add-on, which lifts the top to 662).
Note that "the notified level is unchanged at 398/week and only the calendar applies" (140 + 398 =
538) sits at about P52; "last week's notified −7.7 % repeats" (≈ 140 + 367 = 507) sits at about P27;
and "the reported series repeats its 1.0023 Mon–Sun ratio" (≈ 140 + 433 = 573) sits at about P74.

| Path | +1 increment (9 d) | implied four-week weekly g | implied Rt | death:case at +1 → +4 | Scenario |
|---|---|---|---|---|---|
| **P05** | 443 | 0.849 | 0.74 | 0.533 → 0.509 | Ituri's 0.887 week understates a faster fall, North Kivu's secondary-zone spread burns out within a fortnight, the four quiet provinces stay quiet, and the holiday collapse in alerts and screening persists into January so fewer infections are ever confirmed |
| **P25** | 494 | 0.916 | 0.85 | 0.557 → 0.557 | A real decline at the notified rate: the 14-day block ratio (0.953) turns out to be the signal and the 27 December rebound the noise; deaths follow cases down at a ratio near the 21-day pooled 0.580 |
| **P50** | 534 | 0.966 | 0.94 | 0.579 → 0.592 | A ~3.5 %/week erosion: Ituri keeps falling but decelerating, North Kivu turns slowly as the Beni vaccination round bites and its secondary-zone spread saturates, the periphery stays quiet, deaths run at ~0.59 of cases and crude CFR drifts to ~51.4 % |
| **P75** | 579 | 1.018 | 1.03 | 0.599 → 0.628 *before* the add-ons; unchanged with them (A = 0 at p ≤ 0.75) | North Kivu's flat week was a holiday-throughput artefact: its 21 % new-sample positivity on a shrunken denominator is the truth, Katwa, Kalunguta, Oicha and Mutwanga convert as Beni did, the dose stock-out bites, and Ituri's 0.887 week was a holiday overshoot |
| **P95** | 662 | 1.102 | 1.20 | 0.638 → 0.689 *with* the add-ons (0.687 without) | Renewed reported growth: the Tshopo/Kisanga cluster converts into confirmations through January, abandoned screening points and striking surveillance pillars in Beni and Oicha let untraced chains surface as post-mortem confirmations, the Beni morgue backlog is processed into the confirmed-death series, and **a second book adjustment adds ~40 cases and ~30 deaths to the cumulative by +4** |

(The "implied four-week weekly g" and "implied Rt" columns are the values computed in §4f(b) from the
published +4 integers relative to b₀ = 408, with Rt = g^1.857.)

**Case increments and cumulatives (19 quantiles).** +1 increment = 140 + 393.82 × e^(0.160 z) + A_c;
+2/+3/+4 = 385.07/370.44/354.51 × e^(σ_h z) + A_c, with z = −1.6449, −1.2816, −1.0364, −0.8416,
−0.6745, −0.5244, −0.3853, −0.2533, −0.1257, 0, +0.1257, +0.2533, +0.3853, +0.5244, +0.6745, +0.8416,
+1.0364, +1.2816, +1.6449.

| | +1 (9 d) | +2 | +3 | +4 | cum +1 | cum +2 | cum +3 | cum +4 |
|---|---|---|---|---|---|---|---|---|
| lo90 (P05) | 443 | 275 | 241 | 212 | 14,444 | 14,719 | 14,960 | 15,172 |
| lo80 (P10) | 461 | 296 | 265 | 238 | 14,462 | 14,758 | 15,023 | 15,261 |
| lo70 (P15) | 474 | 311 | 282 | 257 | 14,475 | 14,786 | 15,068 | 15,325 |
| lo60 (P20) | 484 | 324 | 297 | 273 | 14,485 | 14,809 | 15,106 | 15,379 |
| lo50 (P25) | 494 | 335 | 310 | 287 | 14,495 | 14,830 | 15,140 | 15,427 |
| lo40 (P30) | 502 | 346 | 323 | 301 | 14,503 | 14,849 | 15,172 | 15,473 |
| lo30 (P35) | 510 | 356 | 335 | 314 | 14,511 | 14,867 | 15,202 | 15,516 |
| lo20 (P40) | 518 | 366 | 347 | 328 | 14,519 | 14,885 | 15,232 | 15,560 |
| lo10 (P45) | 526 | 375 | 358 | 341 | 14,527 | 14,902 | 15,260 | 15,601 |
| **median** | **534** | **385** | **370** | **355** | **14,535** | **14,920** | **15,290** | **15,645** |
| hi10 (P55) | 542 | 395 | 383 | 369 | 14,543 | 14,938 | 15,321 | 15,690 |
| hi20 (P60) | 550 | 406 | 396 | 384 | 14,551 | 14,957 | 15,353 | 15,737 |
| hi30 (P65) | 559 | 417 | 410 | 400 | 14,560 | 14,977 | 15,387 | 15,787 |
| hi40 (P70) | 568 | 429 | 425 | 418 | 14,569 | 14,998 | 15,423 | 15,841 |
| hi50 (P75) | 579 | 442 | 442 | 438 | 14,580 | 15,022 | 15,464 | 15,902 |
| hi60 (P80) | 593 | 460 | 464 | 463 | 14,594 | 15,054 | 15,518 | 15,981 |
| hi70 (P85) | 610 | 481 | 491 | 495 | 14,611 | 15,092 | 15,583 | 16,078 |
| hi80 (P90) | 630 | 508 | 525 | 536 | 14,631 | 15,139 | 15,664 | 16,200 |
| hi90 (P95) | 662 | 549 | 580 | 602 | 14,663 | 15,212 | 15,792 | 16,394 |

Worked examples: P05 at +1 = 140 + 393.82 × e^(0.160 × −1.6449) = 140 + 393.82 × e^(−0.263184) =
140 + 393.82 × 0.768607 = 140 + 302.69 = 442.69 → **443**. P95 at +4 = 354.51 × e^(0.312 × 1.6449)
+ 10 = 354.51 × e^(0.513209) + 10 = 354.51 × 1.670644 + 10 = 592.26 + 10 = 602.26 → **602**.
P75 at +3 = 370.44 × e^(0.262 × 0.6745) = 370.44 × e^(0.176719) = 370.44 × 1.193298 = 442.05 →
**442**. P25 at +2 = 385.07 × e^(0.205 × −0.6745) = 385.07 × e^(−0.138273) = 385.07 × 0.870865 =
335.34 → **335**.
Cumulative check at P95: 14,001 + 662 = 14,663; +549 = 15,212; +580 = 15,792; +602 = **16,394** ✓.
Cumulative check at the median: 14,001 + 534 = 14,535; +385 = 14,920; +370 = 15,290; +355 =
**15,645** ✓.
Cumulative check at P05: 14,001 + 443 = 14,444; +275 = 14,719; +241 = 14,960; +212 = **15,172** ✓.
**Floor check against what is already known:** the +1 cumulative lo90 of 14,444 exceeds the published
27 December figure of **14,141** by 303, i.e. the P05 path still requires 43.3 cases/day over
28 December – 3 January against 56.9/day observed in the base week — a 24 % step down, which is the
intended reading of a P05 under a holiday-plus-strike reporting collapse.

### 4i. The reconciliation add-ons — deaths held at +30, **cases introduced at +40**

Previous runs carried an allowance of +30 against the possibility that a fresh data-standardisation
exercise adds retrospectively to the national confirmed-**death** series, and no allowance at all for
cases, on the stated ground that the national case series had never been disturbed. **26 December
falsified that ground**: the reported case cumulative stepped +34 above the notified chain and the
death cumulative +14 (net +13), essentially all of it inside North Kivu (§1a(ii)). This run:

* The national chain **6,843 → 7,139 and 13,637 → 14,141 is monotone and gap-free**, and the parser's
  daily values match the CSV steps on **all seven** days 19–25 December.
* Provincial deaths close to within the 5 unallocated deaths in "other provinces": Ituri +70, North
  Kivu +196 (§1a(iii)).
* But the risk is **demonstrated, not hypothetical**, and arguably rose this week: the **suspected
  series remains frozen** at 2026-08-04 / 2026-07-11 pending data standardisation, so an exercise is
  explicitly outstanding; the **Tshopo/Kisanga cluster** carries >30 community deaths from late
  November that are not yet in the national confirmed series; **North Kivu left 30 of 238 samples in
  progress** on 27 December; burial completion in Ituri ran 64–79 % all week with 6–15 swab failures
  a day. This outbreak has now run **five documented upward adjustments** (June, July, August,
  October, December) and **every one has been upward**.

I therefore set **R_deaths = 30** (unchanged) and **R_cases = 40** (new, slightly above the +34 just
observed because exercise sizes vary), **only in the top quartile**, with one quarter accruing in each
of the four intervals.

**Implementation.** Let `a(p)` = 0 for p ≤ 0.75; 0.20 at p = 0.80; 0.45 at 0.85; 0.72 at 0.90; 1.00
at 0.95. Then the add-on to `new` at **every** horizon is `0.25 × R × a(p)`, rounded to integers:
* **cases** (0.25 × 40 = 10): **+0 (≤hi50), +2 (hi60), +5 (hi70), +7 (hi80), +10 (hi90)**
* **deaths** (0.25 × 30 = 7.5): **+0 (≤hi50), +2 (hi60), +3 (hi70), +5 (hi80), +8 (hi90)**
Cumulative add-ons across +1…+4 at p = 0.95: cases **+10, +20, +30, +40**; deaths **+8, +16, +24,
+32**. By construction both add-ons are non-negative, non-decreasing in p and non-decreasing in h, so
all required orderings survive and `cumulative = anchor + Σ new` still holds exactly at every
quantile. *Caveat named:* because one exercise has just happened, a second inside the +1 week is
unlikely; applying a flat quarter per interval therefore slightly over-weights +1 and under-weights
+4. The effect is ≤ 10 cases at the P95 of +1 and is accepted for coherence.

**Death ρ.** The empirical weekly log-SD of the same-window death:case ratio, computed from the ten
Saturday-block ratios 0.550098, 0.520875, 0.485651, 0.537281, 0.543820, 0.494970, 0.627273, 0.588496,
0.573770, 0.608989 (logs −0.597659, −0.652252, −0.722369, −0.621233, −0.609133, −0.703162, −0.466391,
−0.530182, −0.555527, −0.495948; mean −0.595386; Σ squared deviations 0.0642042; variance (n−1 = 9)
0.0071338) is **0.0845** — down from 0.0895 last run. I use ρ = **0.065, 0.075, 0.083, 0.090**.
Combined death exponents: **0.225 (unobserved week of +1), 0.280, 0.345, 0.402**.

**Death increments and cumulatives (19 quantiles)**, with +1 = 73 + 235.50 × e^(0.225 z) + A_d and
+2/+3/+4 = 229.50/220.04/209.87 × e^((σ_h+ρ_h) z) + A_d:

| | +1 (9 d) | +2 | +3 | +4 | cum +1 | cum +2 | cum +3 | cum +4 |
|---|---|---|---|---|---|---|---|---|
| lo90 (P05) | 236 | 145 | 125 | 108 | 7,302 | 7,447 | 7,572 | 7,680 |
| lo80 (P10) | 250 | 160 | 141 | 125 | 7,316 | 7,476 | 7,617 | 7,742 |
| lo70 (P15) | 260 | 172 | 154 | 138 | 7,326 | 7,498 | 7,652 | 7,790 |
| lo60 (P20) | 268 | 181 | 165 | 150 | 7,334 | 7,515 | 7,680 | 7,830 |
| lo50 (P25) | 275 | 190 | 174 | 160 | 7,341 | 7,531 | 7,705 | 7,865 |
| lo40 (P30) | 282 | 198 | 184 | 170 | 7,348 | 7,546 | 7,730 | 7,900 |
| lo30 (P35) | 289 | 206 | 193 | 180 | 7,355 | 7,561 | 7,754 | 7,934 |
| lo20 (P40) | 295 | 214 | 202 | 190 | 7,361 | 7,575 | 7,777 | 7,967 |
| lo10 (P45) | 302 | 222 | 211 | 200 | 7,368 | 7,590 | 7,801 | 8,001 |
| **median** | **309** | **230** | **220** | **210** | **7,375** | **7,605** | **7,825** | **8,035** |
| hi10 (P55) | 315 | 238 | 230 | 221 | 7,381 | 7,619 | 7,849 | 8,070 |
| hi20 (P60) | 322 | 246 | 240 | 232 | 7,388 | 7,634 | 7,874 | 8,106 |
| hi30 (P65) | 330 | 256 | 251 | 245 | 7,396 | 7,652 | 7,903 | 8,148 |
| hi40 (P70) | 338 | 266 | 264 | 259 | 7,404 | 7,670 | 7,934 | 8,193 |
| hi50 (P75) | 347 | 277 | 278 | 275 | 7,413 | 7,690 | 7,968 | 8,243 |
| hi60 (P80) | 360 | 292 | 296 | 296 | 7,426 | 7,718 | 8,014 | 8,310 |
| hi70 (P85) | 373 | 310 | 318 | 321 | 7,439 | 7,749 | 8,067 | 8,388 |
| hi80 (P90) | 392 | 334 | 347 | 356 | 7,458 | 7,792 | 8,139 | 8,495 |
| hi90 (P95) | 422 | 372 | 396 | 415 | 7,488 | 7,860 | 8,256 | 8,671 |

Worked examples: P05 at +1 deaths = 73 + 235.50 × e^(0.225 × −1.6449) = 73 + 235.50 × e^(−0.370103)
= 73 + 235.50 × 0.690663 = 73 + 162.65 = 235.65 → **236**. P95 at +4 deaths = 209.87 ×
e^(0.402 × 1.6449) + 8 = 209.87 × e^(0.661250) + 8 = 209.87 × 1.937192 + 8 = 406.56 + 8 = 414.56 →
**415**. P75 at +2 deaths = 229.50 × e^(0.280 × 0.6745) + 0 = 229.50 × e^(0.188860) = 229.50 ×
1.207871 = 277.21 → **277**. P80 at +3 deaths = 220.04 × e^(0.345 × 0.8416) + 2 = 220.04 × 1.336905
+ 2 = 294.15 + 2 = 296.15 → **296**.
Cumulative check at the median: 7,066 + 309 = 7,375; +230 = 7,605; +220 = 7,825; +210 = **8,035** ✓.
Cumulative check at P05: 7,066 + 236 = 7,302; +145 = 7,447; +125 = 7,572; +108 = **7,680** ✓.
Cumulative check at P95: 7,066 + 422 = 7,488; +372 = 7,860; +396 = 8,256; +415 = **8,671** ✓.
**Floor check:** the +1 cumulative lo90 of 7,302 exceeds the published 27 December figure of **7,139**
by 163, i.e. 23.3 deaths/day over 28 December – 3 January against 35.3/day in the base week.

The implied increment death:case ratio band at +4 runs **0.509 (P05, 108/212)** to **0.689 (P95,
415/602)**, against this outbreak's realised Saturday-block range of 0.447–0.627; the top exceeds the
realised maximum by 0.062 (0.002 of that from the add-ons — without them, P95 at +4 would be
407/592 = 0.687), and the bottom sits well above the realised minimum. The intended reading: the top
of the death band is part detection-degradation (abandoned screening points, 65 % contact follow-up in
North Kivu), part mix shift toward North Kivu's 57.3 % provincial CFR, part Tshopo-cluster and
morgue-backlog processing, part reporting event; the bottom is a mean-reversion-to-the-lagged-mean
path rather than a return to the October ratio.

**How the width changes across horizons, and why.** On the **weekly-new case increment** the 90 %
width as a share of the median runs 219/534 = **41.0 %**, 274/385 = **71.2 %**, 339/370 = **91.6 %**,
390/355 = **109.9 %** — against last run's 46.3 / 70.4 / 92.6 / 111.9 %, i.e. **sharply narrower at
+1** (two of nine days observed and no weekday term) and marginally narrower at +3/+4. On **deaths**
the same widths are 186/309 = **60.2 %**, 227/230 = **98.7 %**, 271/220 = **123.2 %**,
307/210 = **146.2 %** — wider than cases at every horizon by the ρ term, and narrower than last run's
67.8 / 100.4 / 127.4 / 152.0 % at every horizon. The widening with horizon is driven almost entirely
by trend uncertainty compounding (s_trend × h dominates s_noise from h = 2 onward): at h = 1 the noise
term is 0.100 against a trend term of 0.060; at h = 4 it is 0.100 against 0.240.

## 5. Self-check

* **Ordering.** Every row is ascending lo90 ≤ lo80 ≤ … ≤ lo10 ≤ median ≤ hi10 ≤ … ≤ hi90, verified
  value by value for all 16 rows. All values are non-negative integers.
* **Window definitions.** `new` at +1 covers the **9-day** bridging interval 26 December – 3 January
  (`days_from_anchor` = 9), of which 26–27 December are observed (140 cases / 73 deaths) and the
  remaining **Mon 28 December – Sun 3 January is exactly one weekday-balanced week**, so no
  day-of-week weighting is applied anywhere; `new` at +2/+3/+4 covers the 7 days ending 10, 17 and
  24 January respectively (`days_from_anchor` = 16, 23, 30), each Monday–Sunday and weekday-identical
  to the base block.
* **Cumulative coherence.** Every cumulative quantile ≥ anchor (14,001 cases / 7,066 deaths) and
  non-decreasing across horizons; at +1, cumulative = anchor + the matching `new` quantile at **all
  19 quantiles** (e.g. cases P20: 14,001 + 484 = 14,485 ✓; deaths P85: 7,066 + 373 = 7,439 ✓). Every
  +1 cumulative quantile also exceeds the already-published 27 December values (14,141 / 7,139).
* **Row count and header.** 16 rows (2 metrics × 2 types × 4 horizons) plus the exact header line
  required by the specification.
* **Traceability.** Every CSV value is median × e^(exponent × z) (+ the observed 26–27 December
  component at +1, + the reconciliation add-on above hi50), with the medians built in §4f/§4g, the
  exponents in §4h/§4i and the z grid listed in §4h; four worked examples per metric let a reader
  reproduce any cell.
* **Provenance.** Every current-outbreak figure traces to `data/processed/DRC_numerical_data_daily.csv`,
  its metadata JSON, the four INSP-derived summary JSONs, or the four `data/web_research` summary
  JSONs, each named in §1 with the value taken.
