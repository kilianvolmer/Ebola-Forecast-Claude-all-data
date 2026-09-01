# Reporting-delay / backfill nowcast — 2026 Bundibugyo (BDBV) outbreak, DR Congo (+ Uganda contingency)

**forecast_date:** 2026-09-01 (from run context; no clock available)
**current reporting week (cohort assessed):** ISO/epi **week 35 = Mon 2026-08-24 → Sun 2026-08-30**, `current_week_ending = 2026-08-30`
**anchor_date:** **2026-08-30** — INSP SitRep **N°108**, data for the reporting day of 30 August 2026 (`DRC_numerical_data_daily_metadata.json` `insp_fallback`: `post_url .../sitrep-n108-mvebdb-30-08-2026/`, `pdf_url .../SitRep_MVEBDB_108_30_08_2026.pdf`, `report_number "108"`), whose narrative values (**6 100 cases / 2 950 deaths**) are given in `spread_summary.json` L763. Uganda shares the anchor date only nominally; its own dashboard is frozen at **2026-07-28** (see §6).
**Horizons:** +1 = 2026-09-06, +2 = 2026-09-13, +3 = 2026-09-20, +4 = 2026-09-27

**What this is.** A nowcast of *recoverable* reporting delay for the most recent completed occurrence week (cases by symptom-onset week, deaths by week of death). `unreported_this_week` = the fraction of that week's TRUE cases/deaths absent from the week-35 report as it stands at the anchor; `late_report_fraction` = the incremental fraction arriving as late reports in each of the next four weeks; `still_unreported_fraction_+4` = the residual, which is **the bridge to the separately-estimated permanent undercount**, not that estimate itself. This is **not** a four-week count forecast.

**Countries.** **DRC** is the only country with active/ongoing transmission: `spread_summary.json` DRC country record L760–761 gives `status: "active"`, `last_confirmed_case_date: 2026-08-30`; the outbreak covers **six** provinces (Ituri, North Kivu, Haut-Uélé, Tshopo, South Kivu, Bas Uélé) and **60 of 151 health zones** (39.7%) after Ganga (Bas Uélé, 24 Aug) and Biena + Manguredjipa (North Kivu, 26 Aug) were added *inside the cohort week*.
**Uganda is included as an explicitly conditional contingency, not as an affected country.** `spread_summary.json` Uganda record L3434–3435 reads `status: "ended"`, `last_confirmed_case_date: 2026-06-21`; Uganda's MoH declared the outbreak over on 28 July 2026 and **WHO formally declared it over on 25–26 August 2026** (`effectiveness_summary.json` L904: Al Jazeera 26 Aug, Euronews/AFP 27 Aug, "about a month after the health ministry's own 28 July declaration"). Uganda's expected TRUE week-35 cohort is ~0 and its rows are the completeness profile that **would** apply to a fresh undetected importation in that week (§6).
**Excluded as single imported / medevac-only cases with no local transmission:** France (physician evacuated 23 June) and the unnamed European destination of the aid worker medevaced 12 July.

---

## 1. Sources actually read for this run

| File | What was used |
|---|---|
| `data/processed/DRC_numerical_data_daily.csv` | Daily national cumulative series through the row dated **2026-08-30**; rows 2026-08-21, 23, 25, 27, 29 and 30 carry **column mis-assignments** (integrity note 1) |
| `data/processed/DRC_numerical_data_daily_metadata.json` | GitHub series `latest_date 2026-08-28 = 5 945` cases / `2 862` deaths / `1 327` recovered; `insp_fallback` for **2026-08-30** (SitRep N°108); new gap-fallbacks for 2026-08-23 (N°101), 27 (N°105), 29 (N°107) and 30 (N°108) |
| `data/spread-summaries/spread_summary.json` | L690–753 `report_history` (INSP files through `2026-08-30_INSP_report.pdf`, each dated **D+1**; the last item is `date_report 2026-08-31 → 2026-08-30_INSP_report.pdf`); **L763 DRC country record** — daily SitRep N°101–N°108 narratives for reporting days 23 → 30 August with cumulative, 24-hour and community-vs-CTE death figures, the Ganga (24 Aug) and Biena/Manguredjipa (26 Aug) extensions, and the **25 August internal inconsistency** (key messages repeat the previous day's 5 656 / 2 715 against 5 713 / 2 744 in the tables); L1526 Ituri record (unallocated treatment-centre deaths 280 → 285); L15152 Biena record (first case = a community death confirmed by post-mortem swab); L3429–3437 Uganda record (`ended`); **WHO weekly external situation report 14, data as of 16 August, remains the newest weekly layer in the repo** — no report 15 or 16 exists anywhere in `data/` |
| `data/context-summaries/context_summary.json` | **L4097** harmonisation / revision / internal-inconsistency history **through 30 August** (Ituri treatment-centre deaths "to be allocated": 84 → 98 → 130 → 187 → 206 → 223 → 233 → **280 → 314 → 329**; the 25 August internal inconsistency; Africa CDC's 27–28 August call to reconcile "discordant or 'unventilated' data"; Africa CDC brief numbering/provenance broken 25–28 August); **L4821** contact follow-up and alert handling day by day **through 30 August**; L5365 point-of-entry completeness **through 30 August**; L7210 laboratory throughput and positivity (incl. the 25 August line); L11453 bed occupancy; L11947/L13080 Ituri and North Kivu safe-burial and post-mortem-swab coverage; L12732 Ituri unallocated-death record; L13608 strike/non-payment record; L22375/L22915/L24009 assaults on decontamination, burial and PoE teams |
| `data/npi-summaries/npi_summary.json` | L618 alert volumes, verification, validation and investigation for reporting days **25 → 30 August**; L1400 contact follow-up **23 → 30 August**; L2063 Ituri safe-burial pillar; L2676 laboratory throughput **26 → 30 August**; L3652/L4555 bed occupancy and saturation |
| `data/web_research/other_findings_summary.json` | **L257 the detection estimate — AP via The Canadian Press News, 21 August 2026, Africa CDC's Yap Boum: "only 30 to 40 percent of cases have been detected"** (unchanged this week; no newer agency figure in the repo), alongside the older WHO "more than double" / "two to four times"; L212 the unresolved contact-tracing coverage/detection discrepancy, now spanning a factor of five |
| `data/web_research/effectiveness_summary.json` | L904 the **WHO end-of-outbreak declaration for Uganda (25–26 August)** and the 30 August Uganda MoH summary (20 cases, 15 imported / 5 local, 18 recoveries, 2 deaths; WHO recommending surveillance, rapid alert investigation and testing capacity rather than border closure); L1569 MSF opening a new Beni treatment centre (28 Aug); L2570 the Ervebo campaign launched 27 August in Kisangani with first doses administered by 30 August; L2786 MONUSCO mobile base at Nia-Nia and the 24 August governors' mobilisation order |
| `data/web_research/acceptance_summary.json` | L156/L660/L1869 the violence record (13 major incidents since May with no arrest; 12 Red Cross volunteers injured in 11 incidents; UN SG on 27 August citing >40 health professionals dead); **L2286/L2386 Radio Okapi 29 August, "community resistance complicates the Ebola response in Ituri"**, naming Bunia's Ndibe, Simbilyabo and Lembabo and the peripheral localities of Miala, Centrale Soleniama, Nizi and Iga-Barrière |
| `data/web_research/flexible_summary.json` | L425 the "detection ceiling" preprint (flat cases + rising death-to-case ratio read as saturated ascertainment); **L1185 WHO 24 August — laboratory capacity now 19 laboratories able to process >3 000 samples a day, >1 300 treatment beds**; L3462 WHO 24 August daily average ~90 confirmed cases over the first three months; L3742/L3800 the two Verheyden/Mudogo preprints (22–23 August) |
| `data/processed/uganda/numerical_data_uganda_metadata.json` | `dashboard_as_of_date: 2026-07-28`, `dashboard_updated_relative: "Updated 35 days ago"`, 20 cases, `latest_total_persons_tested: "3525"` — **unchanged from last week: the +1 043 testing-denominator revision did not repeat** |
| `data/processed/uganda/numerical_data_uganda_numerical_values.csv`, `..._cases.csv` | 2026-07-21 row 2 482 tested; 2026-07-28 row 3 525 tested; daily case series ends 2026-07-28 at 0 new / 20 cumulative |
| `data/raw/bdbv2026_mobility_data/README_bdbv2026_mobility_data.md` | Reviewed in full; manifest `checked_at 2026-07-27T00:18:32Z`, **unchanged for a sixth run and carrying no reporting-timeliness signal** (IDP ends 2025-12-22, Flowminder OD is a Mar/Apr 2026 snapshot, short-trip annexes stop 2026-05-24, PoE volumes are undated static means). Used only for *why* delay is long in border zones — weekly PoE passengers into Uganda: Kamango/Busunga 9 158, Mutwanga/Mpondwe 7 326, Mahagi/Goli 4 150, Aru/Vurra 3 964, Ariwara/Odramacaku 3 137, Boga/Ntoroko 1 846, Binza/Busanza 919 → **30 500/week**. Never used to quantify delay. |
| `reasoning/2026-08-25_future-underreporting.md`, `forecasts/future_underreporting/2026-08-25.csv` | Prior companion, read as a prior, calibrated against (§5) and explicitly revised |

**Two data-integrity notes that matter for the arithmetic.**
1. **The daily CSV's cumulative-cases column remains contaminated on five of the eight days in and around the cohort week.** Rows `2026-08-23` (2 680 / — / 1 215), `2026-08-27` (2 824 / — / 1 318) and `2026-08-29` (2 911 / — / 1 366) put the **deaths** figure in the cases column and leave deaths blank; row `2026-08-21` still swaps cases and deaths (2 606 / — / 5 458); row `2026-08-30` reads cases = **39** and recovered = **6 100**, i.e. the true cumulative case count 6 100 has been written into the *recovered* column and "39" (the day's new deaths, or the 39.7% affected-zone share) into the cases column. The metadata confirms the mis-mapping (`insp_fallback` 2026-08-30 lists only `national_cumulative_confirmed_cases: "39"` and `national_cumulative_recovered_cases: "6100"`). **All weekly arithmetic below uses the INSP sitrep values keyed to reporting day from `spread_summary.json` L763** — WHO/INSP over the scraper. A consumer reading the CSV columns literally computes a week-35 case increment of −5 906.
2. **The 25 August deaths value in the CSV (2 755) is not reconcilable.** `spread_summary.json` L763 and `context_summary.json` L4097 both give **2 744** for the tables of SitRep N°103 (with the key-messages box wrongly repeating 24 August's 5 656 / 2 715). The chain 2 715 (+29 = 11 community + 18 CTE) → 2 744 (+42 = 35 + 7) → 2 786 closes exactly; the chain through 2 755 does not. **2 744 is used**; the weekly total (270) is unaffected either way.

---

## 2. Choice of current week, and the truncation evidence

**Week arithmetic.** 2026-08-10 is the Monday opening ISO week 33 (days from 2025-12-29 to 2026-08-10 = 224 = 32 × 7). Hence week 34 = 17–23 Aug and **week 35 = Mon 2026-08-24 → Sun 2026-08-30**. Week 36 (31 Aug – 6 Sep) has at most two elapsed days at the forecast date and no data in the repo, so week 35 is the most recent **completed** occurrence week.

**The single largest change this run: the anchor covers 7 of the cohort week's 7 days.** `spread_summary.json` L714–753 lists an INSP file for every reporting day from 23 to 30 August (N°101–N°108), each carrying `date_report = D+1`; the last item is `date_report 2026-08-31 → 2026-08-30_INSP_report.pdf`. The four previous runs all had a **6-of-7** anchor with a structurally missing Sunday that contributed exactly zero to horizon 0. **This week there is no missing day.** With the same delay CDF, the horizon-0 share rises by (1/7)·F(6) ≈ 0.431/7 = **+0.062** of the eventually-reported cohort — and that calendar effect, not any change in the delay distribution, is the dominant driver of the fall in `unreported_this_week` (§5).

**The Sunday-was-delay-not-loss prediction is confirmed twice over.** The prior run wrote that Sunday 23 August's absence was delay, and forecast a week-34 report-date increment of ≈ 560 cases / 308 deaths from six observed days. **SitRep N°101 for 23 August was published on 24 August with +70 cases and +38 deaths**, giving an actual week-34 increment of **563 cases / 302 deaths** — errors of −0.5 % and +2.0 %. Sunday 30 August (N°108) likewise landed on time with +59 cases and +39 deaths. Two consecutive weeks of on-time Sunday publication is the reason the horizon-0 window is taken as the full seven days rather than hedged.

**The authoritative weekly layer is now two weeks stale.** WHO's weekly external situation report **14, data as of 16 August**, remains the newest weekly document anywhere in `data/` (a search for "situation report 15/16/17/18/19" returns nothing). Its measured right-truncation still stands as the one direct observation of how incomplete a week's own headline is: it states "**564 confirmed cases and 314 confirmed deaths were notified in the last 7 days**" while its own cumulative implies a 10–16 August increment of 5 021 − 4 381 = **640** cases and 2 378 − 2 011 = **367** deaths — a shortfall of exactly the 16 August daily increment (76 / 53). **Measured right-truncation of the authoritative weekly layer: 76/640 = 11.9 % of cases and 53/367 = 14.4 % of deaths.** Weeks 34 and 35 have no weekly source at all.

**Named week-35 items still missing or unreconciled** (from `context_summary.json` L4097, L4821, L5365, L11947, L13080, L13608 and `npi_summary.json` L618):
* **Ituri treatment-centre deaths awaiting allocation by health zone rose from 233 (22 Aug) to 280 (25 Aug), 285 (26 Aug), 314 (29 Aug) and 329 (30 Aug)** — **+96 inside the cohort week (+41 %)**, a pool counted in the national death total but not attributed to any health zone, and now 329 of Ituri's 2 274 cumulative deaths (14.5 %).
* **The 25 August report is internally inconsistent** (key messages 5 656 / 2 715 against tables 5 713 / 2 744) and marks **Haut-Uélé "not available" on every indicator of the alert table**.
* **Alert data were transmitted by only five of the six affected provinces on 25, 26, 29 and 30 August** (Haut-Uélé mostly absent).
* **11 Ituri health zones did not transmit contact-follow-up data on 24 August** (six on 23 August); Haut-Uélé reported no contact data at all on 25 August.
* Point-of-entry completeness: only **1 of Ituri's 11 strategic crossings (9.09 %) functioned without interruption on every day of the week**; Avakubi non-functional for security reasons on 26–29 August; five to six Haut-Uélé points of control (Dusu, Apodo, Aungba, PK6/PK10 Niangara-Poko, Gossamu, Salisa) on strike for want of remuneration throughout; provincial PoE completeness on 30 August — **Haut-Uélé 36 %, Bas-Uélé 55 %, South Kivu 55.5 %**; only 7 of Tshopo's 20 planned points of control activated.
* **Three health zones joined the outbreak inside the cohort week**: Ganga (Bas Uélé) on 24 August and **Biena and Manguredjipa (North Kivu) on 26 August**, taking the count 57 → 60 of 151. **Biena's first case was a community death confirmed by post-mortem swab** — the signature of previously undetected transmission.
* **No laboratory throughput is summarised anywhere in the repo for 24 August**, and no national alert table for 24 August in `npi_summary.json` (it is recovered from `context_summary.json` L4821).
* **North Kivu bed capacity was exceeded every day of the week**, reaching **128.2 % on 30 August (282 patients for 220 beds)**, with suspected cases from Butembo, Masereka, Vuhovi and Kalunguta isolated in facilities that are not treatment centres.
* **Africa CDC's own briefs for 25–28 August carry inconsistent report numbers (No. 99, 104, 101, 102) and cite DRC sitreps No. 103, 104, 104 and 106**, so their daily figures cannot be traced; Africa CDC itself calls on 27–28 August for "discordant or 'unventilated' data to be reconciled quickly".
* An earlier independent reconstruction found only **68 of 77 expected daily national sitreps** retrievable through 30 July (`flexible_summary.json` L2352) — ~12 % missingness in the daily stream itself.

---

## 3. Arithmetic — how big is the delayed stream? (DRC)

### 3.1 Weekly report-date increments (weeks end Sunday; INSP sitrep values by reporting day)

| Epi week | Dates | Cum. cases at week end | Δ cases | Cum. deaths | Δ deaths |
|---|---|---|---|---|---|
| 30 | 20–26 Jul | 3 262 | 839 | 1 437 | 470 |
| 31 | 27 Jul–2 Aug | 3 802 | 540 | 1 707 | 270 |
| 32 | 3–9 Aug | 4 381 | 579 | 2 011 | 304 |
| 33 | 10–16 Aug | 5 021 | 640 | 2 378 | 367 |
| 34 | 17–23 Aug | **5 584** | **563** (complete) | **2 680** | **302** (complete) |
| **35** | **24–30 Aug** | **6 100 (as of Sun 30 Aug)** | **516 in 7 of 7 days** | **2 950** | **270 in 7 of 7 days** |

Week 35 day by day (SitReps N°102–N°108):

| Reporting day | Cum. cases | Δ cases | Cum. deaths | Δ deaths | Community / CTE deaths | Narrative note |
|---|---|---|---|---|---|---|
| Mon 24 Aug (N°102) | 5 656 | +72 | 2 715 | +35 | 18 / 17 | Ituri 61, NK 7, HU 3, BU 1; **Ganga (Bas Uélé) newly affected → 58 zones**; 11 Ituri zones did not transmit contact data |
| Tue 25 Aug (N°103) | 5 713 | +57 | **2 744** | +29 | 11 / 18 | Ituri 34, NK 18, HU 5; **key messages repeat 24 Aug's totals**; Haut-Uélé "not available" on every alert indicator |
| Wed 26 Aug (N°104) | 5 794 | +81 | 2 786 | +42 | 35 / 7 | Ituri 52, NK 22, HU 5, Tshopo 2; **Biena and Manguredjipa (NK) newly affected → 60 zones** |
| Thu 27 Aug (N°105) | 5 863 | +69 | 2 824 | +38 | 23 / 15 | Ituri 43, NK 13, HU 11, Tshopo 2 |
| Fri 28 Aug (N°106) | 5 945 | +82 | 2 862 | +38 | 24 / 14 | Ituri 66, NK 12, HU 4; NK beds 107.3 % |
| Sat 29 Aug (N°107) | 6 041 | +96 | 2 911 | +49 | 41 / 8 | Ituri 61, NK 28, HU 7; five provinces transmitted alerts |
| Sun 30 Aug (N°108) | 6 100 | +59 | 2 950 | +39 | 19 / 20 | Ituri 44, NK 8, HU 6, BU 1; 20 refusals of isolation in Ituri; 9 bodies unswabbable |

Sums: 72+57+81+69+82+96+59 = **516** = 6 100 − 5 584 ✓. 35+29+42+38+38+49+39 = **270** = 2 950 − 2 680 ✓ (community + CTE reconciles day by day: 18+17=35 ✓, 11+18=29 ✓, 35+7=42 ✓, 23+15=38 ✓, 24+14=38 ✓, 41+8=49 ✓, 19+20=39 ✓).

**A second consecutive fall in the report-date flow.** 516/563 = **0.917** for cases and 270/302 = **0.894** for deaths, after week 34's 563/640 = 0.880 and 302/367 = 0.823. Week-35 mean 73.7 cases/day against week 34's 80.4 and week 33's 91.4. Whether this is transmission or ascertainment is unresolved (§7); the falling laboratory positivity in §3.3 argues against the pure detection-ceiling reading.

### 3.2 Batch component: a sixth consecutive week with essentially none

**Week 30 (measured by WHO, report 11).** "Of the 839 additional confirmed cases and 470 additional confirmed deaths reported since 19 July, **272 cases and 174 deaths were identified through retrospective data reconciliation (batch reporting)**" (`context_summary.json` L4097). Batch share 272/839 = **32.4 %** of cases, 174/470 = **37.0 %** of deaths.
**Week 31.** WHO report 12 attributes the lower proportional increases to "the absence of the large retrospective data reconciliation"; identified death backfill +31 of 270, case backfill −4 of 540.
**Week 32.** Identified batch ≈ 0 for cases, −2 of 304 for deaths.
**Week 33.** Net −1 case, +3 deaths.
**Week 34.** +1 case (Tshopo harmonisation, 19 Aug) and +1 case (Haut-Uélé data correction, 22 Aug); no retrospective death movement.
**Week 35.** Scanning L763 and L4097 day by day for 24–30 August, **no retrospective case or death movement is recorded at all**. No provincial database integration, no "harmonised database" footnote of the 22 July kind, no reallocation event.

**Identified batch share of the week-35 increment: cases 0/516 = 0.00 %; deaths 0/270 = 0.00 %.** Combining weeks 30–35: cases (272 − 4 + 0 − 1 + 2 + 0)/(839+540+579+640+563+516) = 269/3 677 = **7.32 %**; deaths (174 + 31 − 2 + 3 + 0 + 0)/(470+270+304+367+302+270) = 206/1 983 = **10.39 %**; **ratio deaths : cases = 10.39/7.32 = 1.42**, against 1.41 in each of the previous three runs. Deaths still backfill about 1.4× as much as cases — the single most stable quantity in this series, and the anchor for the R_deaths/R_cases ratio in §3.5.

**The harmonisation lump is now six weeks overdue while the visible unreconciled pool accelerates.** The three large events fell on 16 June, the period to 5 July, and 22 July (+272 / +174 from the integration of the harmonised Ituri and North Kivu databases) — intervals of 19 and 17 days. 22 July + **39 days** = 30 August, still nothing. Meanwhile the Ituri treatment-centre death pool awaiting allocation went **233 (22 Aug) → 280 (25 Aug) → 285 (26 Aug) → 314 (29 Aug) → 329 (30 Aug)**, and Africa CDC explicitly asked on 27–28 August for "discordant or 'unventilated' data to be reconciled quickly". §3.4 therefore applies a slightly **larger** lump shift than last run (0.045 for cases, 0.040 for deaths, against 0.040/0.035).

### 3.3 Onset → national-report lag: the pipeline, stage by stage, for week 35

**Front end (alert → verification → validation → investigation).** National alerts recorded / verified within 24 h / validated as suspected / investigated (`npi_summary.json` L618 for 25–30 Aug; `context_summary.json` L4821 for 23–24 Aug):
23 Aug 1 539 → 1 337 = 86.9 %, 277 validated, 275 investigated (99.3 %); **24 Aug 1 800 → 1 663 = 92.4 %, 311 validated, all 311 investigated (100 %)**; 25 Aug 2 371 → 2 174 = 91.7 % (five provinces, Haut-Uélé silent), 390 validated, all investigated (100 %), 204 transferred; 26 Aug 2 026 → 1 678 = 82.8 % (five provinces), 431 validated, all investigated (100 %), 200 transferred; 27 Aug 2 033 → 1 755 = 86.3 % (six provinces), 400 validated, all investigated (100 %), 213 transferred; 28 Aug 2 025 → 1 639 = 80.9 % (six provinces), 395 validated, all investigated (100 %); 29 Aug 1 830 → 1 416 = 77.4 % (five provinces), 320 validated, all investigated (100 %), 181 transferred; 30 Aug 1 628 → 1 541 = 94.7 % (five provinces), 258 validated, all investigated (100 %), 133 transferred.

* **Week-35 alert volume = 1 800+2 371+2 026+2 033+2 025+1 830+1 628 = 13 713 (1 959/day)** against week 34's 1 654+1 840+1 904+1 588+1 656+1 164+1 539 = 11 345 (1 621/day) — **+20.9 %**. This is the largest week-on-week jump in alert throughput in the series and is consistent with the WHO surge of 100 epidemiologists and 500 community health agents announced 18–19 August now being operational, and with the 24 August governors' mobilisation order.
* **24-h verification, week-35 mean of daily rates = (92.4+91.7+82.8+86.3+80.9+77.4+94.7)/7 = 606.2/7 = 86.6 %** (pooled 11 866/13 713 = 86.5 %), against the week-34 seven-day mean of (74.9+88.9+92.0+84.4+89.9+95.3+86.9)/7 = 612.3/7 = **87.5 %** — a 0.9-point slip, i.e. essentially flat.
* **Investigation of validated suspected cases reached 100.0 % on all seven days (2 505 of 2 505)**, against week 34's 2 063/2 284 = **90.3 %**. This is the clearest pipeline acceleration of the week and removes a roughly one-day queue for the ~10 % of validated suspects that previously waited.
* Validated share of alerts fell to 2 505/13 713 = **18.3 %** from 2 284/11 345 = 20.1 % — a wider net, not a narrower one.

**Contacts (`context_summary.json` L4821, `npi_summary.json` L1400).** National follow-up: 80.9 % (24 Aug, 19 495/24 106), 84.6 % (25 Aug, 18 574/21 959), 82.3 % (26 Aug, 22 091/26 850), **87.3 % (27 Aug, 24 769/28 372)**, 84.4 % (28 Aug, 21 109/25 015), 82.4 % (29 Aug, 18 520/22 463), 86.3 % (30 Aug, 21 002/24 330). Week-35 mean = 588.2/7 = **84.0 %**, against week 34's (84.1+84.0+82.9+85.5+84.4+83.4+83.4)/7 = **84.0 %** — exactly flat.
**But the denominator moved, and that is the real signal.** Mean contacts-to-follow rose from 151 730/7 = **21 676** in week 34 to 173 095/7 = **24 728** in week 35 — **+14.1 %**, with a single-day peak of 28 372 on 27 August. More contacts are being listed. Against that, Africa CDC (`context_summary.json` L21870, AP 21 Aug at `other_findings_summary.json` L212) still puts the contact-tracing rate at **16 % of expected contacts** with **less than 10 % of cases arising from known contacts**, and ~10 contacts listed per case against a 40–60 target; Al Jazeera (24 Aug) reports the opposite ("30 % in June to more than 85 %"). The discrepancy is unresolved and spans a factor of five; the INSP denominator movement is used, the wire percentages are not.

**Middle (sample → result), `context_summary.json` L7210 and `npi_summary.json` L2676.** New samples analysed and positives:
25 Aug Ituri 231 → 34 (14.7 %), NK 178 → 18 (10.1 %), HU 18 → 5 (27.8 %), BU 3 → 0 ⇒ **430 / 57**; 26 Aug Ituri 152 → 52 (34.2 %), NK 185 → 22 (11.9 %), HU 21 → 5 (23.8 %), Tshopo 12 → 2 ⇒ **370 / 81**; 27 Aug Ituri 292 → 43 (14.7 %), NK 185 → 13 (7.0 %), HU 11 → 11 (100 %), Tshopo 8 → 2, BU 2 → 0 ⇒ **498 / 69**; 28 Aug Ituri 358 → 66 (18.4 %), NK 185 → 12 (6.5 %), HU 23 → 4 (17.4 %), Tshopo 5 → 0, BU 2 → 0 ⇒ **573 / 82**; 29 Aug Ituri 342 → 61 (17.8 %), NK 157 → 28 (17.8 %), HU 31 → 7 (22.6 %), Tshopo 6 → 0, BU 1 → 0 ⇒ **537 / 96**; 30 Aug Ituri 311 → 44 (14.1 %), NK 199 → 8 (4.0 %), HU 17 → 6 (35.2 %), BU 1 → 1, Tshopo 2 → 0 ⇒ **530 / 59**.
* **Mean throughput 25–30 Aug = 2 938/6 = 489.7 samples/day**, against week 34's (487+425+422+477)/4 = **452.8** — up **8.2 %**.
* **Mean positivity = 444/2 938 = 15.1 %**, against week 34's 353/1 811 = 19.5 % and week 33's 368/1 697 = 21.7 % — a **third consecutive weekly fall**. More testing per case found is direct evidence that the testing net is widening faster than the epidemic, and it argues against the pure "detection ceiling" reading of the flat case count.
* **The provincial positives sum exactly to the day's national confirmations** on 25 Aug (34+18+5 = 57 ✓), 26 Aug (52+22+5+2 = 81 ✓), 27 Aug (43+13+11+2 = 69 ✓), 28 Aug (66+12+4 = 82 ✓), 29 Aug (61+28+7 = 96 ✓) and 30 Aug (44+8+6+1 = 59 ✓). **The result → national-sitrep step therefore has no measurable lag for provinces that transmit, on six of seven days**; the delay is entirely upstream and in the provinces that do not transmit.
* WHO on 24 August (`flexible_summary.json` L1185) reports **19 laboratories able to process more than 3 000 samples a day**. Observed throughput of ~490/day is **~16 % of stated capacity**, so laboratory capacity is not the binding constraint — specimen collection and transport are. WHO's 16 August finding of "operational gaps … in specimen transport, the timely return of results, laboratory reporting and data integration" is still the newest WHO statement on the point.

**Death ascertainment.** Community deaths confirmed by post-mortem swab, week 35: 18/35, 11/29, 35/42, 23/38, 24/38, 41/49, 19/39 → **171/270 = 63.3 %**, against week 34's (29+35+23+18+27+23+16)/302 = 171/302 = **56.6 %** — a **6.7-point rise**. Ituri post-mortem swab coverage of death alerts (`context_summary.json` L11947, L13080): 71 of 86 (82.6 %) on 25 Aug, 65 of 87 (74.7 %) on 26 Aug, 66 of 98 (67.3 %) on 27 Aug, **48 of 83 (57.8 %) on 30 Aug with nine bodies unswabbable because of community resistance** — mean 250/354 = 70.6 % but falling steeply within the week, against 62 of 83 (74.7 %) with 16 swab failures on 23 August and 67.1 % in week 33.
Three week-35 facts push the death lane the wrong way: the **329 unallocated Ituri CTE deaths** on 30 August; the assault record inside the cohort week — a **Red Cross team assaulted at Isiro on 23 August while decontaminating the household of a positive death**, response teams assaulted at **Isiro and Pawa (Haut-Uélé) on 24 August**, a safe-burial team member killed in a road accident at Bambu and two others assaulted at **Rwampara (Makabo) on 24 August**, resistance to body collection in Haut-Uélé on 30 August, and a **body released by security before swabbing at the Magambe point of control (26 Aug, repeated 28–30 Aug)**; and the **20 refusals of isolation recorded in Ituri on 30 August**. Radio Okapi's 29 August report on community resistance in Bunia (Ndibe, Simbilyabo, Lembabo, Miala, Centrale Soleniama, Nizi, Iga-Barrière) names the affected localities.

**Structural reasons the tail is long, some of them new this week.**
* **Three health zones joined inside the cohort week**, one of them (Biena) through a community death confirmed by post-mortem swab. WHO's standing caution is that first cases in newly reporting zones "may reflect previously undetected transmission rather than recent introduction"; their week-35 occurrences enter the national count only as their reporting matures.
* **North Kivu treatment capacity was exceeded every day**, peaking at 128.2 % on 30 August, with suspected cases held outside treatment centres — a documented route to unswabbed deaths.
* **Payment strikes persist**: five to six Haut-Uélé points of control out of operation all week; demotivation of South Kivu and Haut-Uélé actors; Nia-Nia community relays unpaid.
* Pulling the other way: the **Ervebo campaign launched 27 August in Kisangani with first doses administered by 30 August** (ring definition is itself a case-finding channel); **MSF opened a new Beni treatment centre on 28 August**; **MONUSCO deployed a mobile operational base at Nia-Nia** to secure treatment centres and teams; and the 24 August governors' mobilisation order instructed police to protect health workers, ambulances and facilities. These are +1/+2/+3 accelerants that will also surface older backlog.

**Documentation completeness of the curve itself.** The last published figure remains that of **3 August**: the epidemic curve rested on only **3 066** confirmed cases with vital status and date of symptom onset against a cumulative of 3 874 → onset-date coverage **79.1 %**; the demographic pyramids on 3 415 (**88.2 %**) (`context_summary.json` L4097). No later update exists in the repo — now four weeks stale. A case that never receives an onset date never joins any onset week; that structural loss sits inside the +4 residual, not in the recoverable part.

**Direct measured onset→report interval anywhere in the repo:** Uganda's last case — onset 15 June, entered Uganda 19 June, isolated 20 June, **reported 21 June = 6 days** — a border detection with <24 h turnaround. The DRC-side quantification remains the medRxiv back-calculation of 12 August: transmission onset 19 April against a WHO alert on 5 May (16 days) and laboratory confirmation on 14 May (25 days). Used only as corroboration that the pipeline is long.

### 3.4 The delay PMF actually used (DRC)

Onsets are taken as uniform over the 7 days of week 35 (Mon 24 Aug = day 1 … Sun 30 Aug = day 7). A case with onset on day *d* occurs on 23 Aug + *d*. It appears in the horizon-0 report iff its onset→national-report lag *L* ≤ (30 Aug − onset) = **7 − d**, i.e. windows 6, 5, 4, 3, 2, 1, **0** — every day of the cohort week contributes something, unlike the four previous runs. Cumulative capture by the end of horizon week +k (cut-off 30 Aug + 7k) uses the window **7k + 7 − d**.

From the stage arithmetic above — onset → care-seeking or death ~3–4 d (63.3 % of the week's deaths still community deaths, up 6.7 points), alert → verification ~1 d and essentially flat (87.5 % → 86.6 %), validated suspect → investigation now **same-day** (90.3 % → **100 %**), sample → result ~1–2 d at 8.2 % higher throughput and sharply lower positivity (489.7/day at 15.1 %), result → sitrep **same day** for provinces that transmit (verified exactly on six of seven days) — the net is a marginal speed-up at the middle stages offset by a slower front end. Quantified: the investigation step contributes roughly −0.10 d (a ~1-day queue removed for the ~10 % previously waiting), the laboratory step ~−0.05 d, while the 2.7-point rise in the share of the week's *cases* first ascertained at death (171/516 = 33.1 % against 171/563 = 30.4 % in week 34) at ~+5 d for that subgroup contributes about **+0.14 d**, and the verification slip ~+0.02 d. Net ≈ 0.00. I therefore shift the case CDF **0.07 d faster** than last run, to a median of **≈ 6.90 days** (last run 6.99 d) — a deliberately small move, because the measured stage changes nearly cancel:

F(0)=0.012, F(1)=0.041, F(2)=0.096, F(3)=0.172, F(4)=0.259, F(5)=0.346, F(6)=0.431, F(7)=0.508, F(8)=0.577, F(9)=0.635, F(10)=0.686, F(11)=0.727, F(12)=0.761, F(13)=0.791, F(14)=0.816, F(21)=0.907, F(28)=0.953, F(35)=0.974 (linear interpolation between anchors).
Median check: 0.5 falls between F(6)=0.431 and F(7)=0.508 → 6 + 0.069/0.077 = **6.90 d**.

* **horizon 0** = (1/7)[F(6)+F(5)+F(4)+F(3)+F(2)+F(1)+F(0)] = (1/7)(0.431+0.346+0.259+0.172+0.096+0.041+0.012) = 1.357/7 = **0.1939**
* cumulative by +1 = (1/7)[F(13)+F(12)+F(11)+F(10)+F(9)+F(8)+F(7)] = (1/7)(0.791+0.761+0.727+0.686+0.635+0.577+0.508) = 4.685/7 = **0.6693** → incremental +1 = **0.4754**
* cumulative by +2 = (1/7)[F(20)…F(14)] = (1/7)(0.894+0.881+0.868+0.855+0.842+0.829+0.816) = 5.985/7 = **0.8550** → incremental +2 = **0.1857**
* cumulative by +3 = (1/7)[F(27)…F(21)] = (1/7)(0.94643+0.93986+0.93329+0.92671+0.92014+0.91357+0.907) = 6.487/7 = **0.9267** → incremental +3 = **0.0717**
* cumulative by +4 = (1/7)[F(34)…F(28)] = (1/7)(0.971+0.968+0.965+0.962+0.959+0.956+0.953) = 6.734/7 = **0.9620** → incremental +4 = **0.0353**; beyond +4 = **0.0380**

**Calendar effect isolated.** With the prior run's 6-of-7-day anchor geometry the horizon-0 share on this same CDF would be (1/7)[F(5)+F(4)+F(3)+F(2)+F(1)+F(0)+0] = 0.926/7 = **0.1323**. The seventh reporting day is therefore worth **+0.0616** of on-time capture — and it is by far the largest single component of the change from the prior run (§5).

Because the reconciliation engine is visibly further behind (unallocated Ituri CTE deaths 233 → 329 in eight days; no batch movement for a sixth week; Africa CDC asking for unventilated data to be reconciled), I move **0.045** out of +1 into the later horizons: +2 (+0.025), +3 (+0.013), +4 (+0.007). PMF used, conditional on the case ever being reported:

**Cases (DRC): w = (0.194, 0.430, 0.211, 0.085, 0.042), beyond +4 = 0.038** (Σ = 1.000)

For deaths the same construction with a longer median (**≈ 8.36 d**, against last run's 8.32 d): retrospective attribution of deaths runs for weeks (Katwa +14, Haut-Uélé 30→34, nine North Kivu deaths attached retrospectively in week 31, −2 in week 32, +3 in week 33, **0 in weeks 34 and 35**); the pool of Ituri treatment-centre deaths awaiting allocation grew 233 → 329 inside the cohort week; the community-death share rose to 63.3 %; Ituri post-mortem swab coverage fell to 57.8 % on the anchor day with nine bodies unswabbable; burial and decontamination teams were assaulted on 23 and 24 August. Partially offsetting: safe-burial volumes stayed high (82, 78, 77, 62 burials on 25, 26, 27, 30 August) and the deaths chain reconciles exactly day by day.
Deaths CDF: F(0)=0.015, F(1)=0.036, F(2)=0.071, F(3)=0.127, F(4)=0.196, F(5)=0.271, F(6)=0.346, F(7)=0.415, F(8)=0.479, F(9)=0.538, F(10)=0.589, F(11)=0.633, F(12)=0.672, F(13)=0.706, F(14)=0.737, F(21)=0.858, F(28)=0.917, F(35)=0.947. Median: 8 + 0.021/0.059 = **8.36 d**.
* horizon 0 = (1/7)(0.346+0.271+0.196+0.127+0.071+0.036+0.015) = 1.062/7 = **0.1517**
* cum +1 = 4.032/7 = **0.5760** → incr **0.4243**; cum +2 = 5.522/7 = **0.7889** → incr **0.2129**; cum +3 = 6.183/7 = **0.8833** → incr **0.0944**; cum +4 = 6.509/7 = **0.9299** → incr **0.0466**; tail **0.0701**
Shifting 0.040 out of +1 into +2 (+0.023), +3 (+0.011), +4 (+0.006) for the lumpiness of retrospective death attribution and the 329-death unallocated pool:

**Deaths (DRC): w = (0.152, 0.384, 0.236, 0.105, 0.053), beyond +4 = 0.070** (Σ = 1.000)

### 3.5 The eventually-reported fraction R (the bridge to permanent undercount)

The binding evidence is unchanged: `other_findings_summary.json` **L257**, AP via **The Canadian Press News, 21 August 2026**, quoting **Africa CDC's Yap Boum: only 30 to 40 per cent of cases have been detected**, which the wire says would mean the outbreak could be three times the currently known size. No newer agency-attributed detection figure appeared in the repo this week. It remains consistent with, and narrower than, WHO's earlier bracket (Al Jazeera 25 July, "more than double"; STAT/AP 22 July, "two to four times", i.e. R ∈ [0.25, 0.50]).

I use **R_cases = 0.40**, at the top of Boum's band and **up from 0.38** last run. The move is small and rests on three measured week-on-week changes inside the repo, all pointing the same way: (i) laboratory **positivity fell for a third consecutive week, 21.7 % → 19.5 % → 15.1 %**, at throughput up 8.2 % — the defining signature of a widening net rather than a saturating one; (ii) **alert volume rose 20.9 %** and **100 % of validated suspected cases were investigated on every day of the week** (against 90.3 %); (iii) the **contact denominator rose 14.1 %** to a mean 24 728. Boum's figure is in any case a *cumulative-to-date* detection share and therefore includes the essentially undetected February–May period, whereas the week-35 cohort is observed by a materially larger machine (19 laboratories, >3 000 samples/day capacity, >1 300 beds, WHO 24 August). Reasons not to go above the band: contact **identification** is still ~16 % of expected with <10 % of cases arising from known contacts (AP 21 Aug); the community-death share **rose** to 63.3 %; Ituri post-mortem swab coverage fell to 57.8 % on the anchor day; Haut-Uélé was silent on alerts on four of seven days; only 1 of Ituri's 11 strategic crossings functioned without interruption; and two of the three new zones were seeded via a community death.

Deaths are more visible than cases (bodies, death alerts, post-mortem swabbing) but community deaths released unswabbed are permanently lost, and RFI/PressAfrik (23 Aug) puts more than 60 % of all deaths as having occurred outside treatment centres — corroborated this week by INSP's own 63.3 %. I set **R_deaths = 0.57**, preserving the ratio R_d/R_c = **1.42**, which matches the independently measured deaths : cases retrospective-backfill ratio of **1.42** across weeks 30–35 (§3.2) — the one quantity in this series that has not moved in four runs.

Consistency check via the CFR identity: reported cumulative CFR = 2 950/6 100 = **48.4 %**; implied true CFR = 48.4 % × R_c/R_d = 48.4 % × 0.40/0.57 = **33.9 %** — squarely inside the BDBV benchmark range (2007 Uganda ≈ 25 %, 2012 DRC ≈ 36 %), whereas the reported 48.4 % (up from 25.5 % on 21 June) is inflated exactly as expected when the missed cases are the mild and surviving ones.

### 3.6 Mapping the PMF to the reported quantities

`unreported_this_week = 1 − R·w0`; `late_report_+k = R·w_k`; `still_unreported_+k = unreported − Σ_{j≤k} late_+j`; and identically `still_+4 = R·tail + (1−R)`.

**DRC cases (R = 0.40):**
on-time = 0.40 × 0.194 = 0.0776 ⇒ **unreported_this_week = 0.922**
late: +1 = 0.40×0.430 = **0.172**; +2 = 0.40×0.211 = **0.084**; +3 = 0.40×0.085 = **0.034**; +4 = 0.40×0.042 = **0.017** (Σ = 0.307)
still: +1 **0.750**, +2 **0.666**, +3 **0.632**, +4 **0.615**
cross-checks: R·tail + (1−R) = 0.40×0.038 + 0.60 = 0.0152 + 0.600 = **0.615** ✓; Σ late + still_+4 = 0.307 + 0.615 = **0.922** ✓

**DRC deaths (R = 0.57):**
on-time = 0.57 × 0.152 = 0.0866 ⇒ **unreported_this_week = 0.913**
late: +1 = **0.219**; +2 = **0.135**; +3 = **0.060**; +4 = **0.030** (Σ = 0.444)
still: +1 **0.694**, +2 **0.559**, +3 **0.499**, +4 **0.469**
cross-checks: 0.57×0.070 + 0.43 = 0.0399 + 0.430 = **0.470** ≈ 0.469 ✓ (rounding); 0.444 + 0.469 = **0.913** ✓

**Decomposition of the change from the 2026-08-25 run.**
* Cases: last run 0.951. Holding R at 0.38 and keeping last run's 6-of-7 geometry with this run's CDF gives 1 − 0.38×0.1323 = **0.950** (−0.001 from the marginally faster shape). Adding the seventh reporting day (w0 0.1323 → 0.1939) gives 1 − 0.38×0.194 = **0.926** (−0.024, the calendar). Moving R to 0.40 gives **0.922** (−0.004 from R). **About 83 % of the move is the fact that Sunday 30 August was reported.**
* Deaths: last run 0.944. Shape alone → 0.944; the seventh day (w0 0.1035 → 0.1517) at R = 0.54 → **0.918**; R to 0.57 → **0.913**.
* The `still_+4` moves (cases 0.634 → 0.615, deaths 0.496 → 0.469) are almost entirely R, since `still_+4 ≈ (1 − R) + R·tail`; the calendar does not touch them.

### Implied counts (context only, not the deliverable)

Because the horizon-0 window is already the full seven days this run, no separate "full-week" weight set is needed — the same PMF generates the observed weekly report-date increment. With a geometric cohort E_v = E_35·g^(v−35), the report-date increment in week 35 equals E_35·Σ_k w_k g^(−k).

* **Cases.** Σ w_k g^(−k) = 0.962 at g = 1.00, **1.031** at g = 0.95 and **1.078** at g = 0.92. The observed week-34 → week-35 growth in report-date increments is 516/563 = **0.917**, so g ≈ 0.92 is the relevant central value. Against 516, E_35 ≈ 516/1.078 ≈ **479** (g = 0.92), 500 (g = 0.95) and 536 (g = 1.00). So the eventually-reported week-35 case cohort **E_35 ≈ 480–535, centre ≈ 500**. Of these, already in hand at the anchor ≈ 0.194 × 500 ≈ **97**; late arrivals ≈ **+1 215, +2 106, +3 43, +4 21** (Σ ≈ 385), with ≈ 19 after +4. Implied true week-35 cases ≈ 500/0.40 ≈ **1 250**, of which ≈ 0.615 × 1 250 ≈ **770** still missing after +4.
* **Deaths.** Σ w_k g^(−k) = 0.930 at g = 1.00, 1.005 at g = 0.95 and **1.095** at g = 0.90; observed growth 270/302 = 0.894. Against 270, E_35 ≈ **247** (g = 0.90), 269 (g = 0.95), 290 (g = 1.00). So **E_35 ≈ 245–290, centre ≈ 265**. In hand ≈ 0.152 × 265 ≈ **40**; late ≈ **+1 102, +2 63, +3 28, +4 14** (Σ ≈ 207), with ≈ 19 after +4. Implied true week-35 deaths ≈ 265/0.57 ≈ **465**, residual after +4 ≈ 0.469 × 465 ≈ **218**.
* Sanity: implied true week-35 cohort CFR ≈ 465/1 250 = **37.2 %**, against the **33.9 %** from the cumulative CFR identity in §3.5. They differ by about three points because the week-35 report-date CFR (270/516 = 52.3 %) is above the cumulative 48.4 %; both lie inside the plausible BDBV range. **Treat all counts as order-of-magnitude; the deliverable is the fractions.**

### Interval construction

Bands are built from five internally coherent "pipeline-speed" scenarios, each a valid (R, w) pair whose weights sum to 1, spanning fast to slow. The R ranges are set by the intersection of Boum's 30–40 % with WHO's 2×–4×, widened for the current-week-versus-cumulative difference, for the measured ascertainment improvement, and for the uncertainty in the estimate itself.

| Scenario | R_cases | w (0,+1,+2,+3,+4) | tail | R_deaths | w (0,+1,+2,+3,+4) | tail |
|---|---|---|---|---|---|---|
| fast (hi90 on-time / lo90 still) | 0.55 | 0.256, 0.545, 0.126, 0.043, 0.015 | 0.015 | 0.78 | 0.205, 0.510, 0.160, 0.058, 0.032 | 0.035 |
| fast-50 | 0.46 | 0.222, 0.492, 0.170, 0.062, 0.029 | 0.025 | 0.65 | 0.176, 0.448, 0.208, 0.078, 0.040 | 0.050 |
| median | 0.40 | 0.194, 0.430, 0.211, 0.085, 0.042 | 0.038 | 0.57 | 0.152, 0.384, 0.236, 0.105, 0.053 | 0.070 |
| slow-50 | 0.34 | 0.166, 0.385, 0.238, 0.107, 0.053 | 0.051 | 0.48 | 0.128, 0.340, 0.258, 0.124, 0.062 | 0.088 |
| slow (lo90 on-time / hi90 still) | 0.26 | 0.132, 0.330, 0.278, 0.140, 0.070 | 0.050 | 0.37 | 0.100, 0.288, 0.294, 0.152, 0.085 | 0.081 |

R_deaths in each scenario is R_cases × 1.42, the measured weeks 30–35 backfill ratio (capped at 0.78 in the fast scenario).

`unreported_this_week` and `still_unreported_+k` bands are read straight off these scenarios, which guarantees `still_unreported` is non-increasing in k **at every quantile column**, not just at the median. `late_report_+k` bands are marginal products of the quantile ranges for R and for w_k separately (cases w1 90 % [0.330, 0.545], w2 [0.126, 0.278], w3 [0.043, 0.140], w4 [0.015, 0.070]; deaths w1 [0.288, 0.510], w2 [0.160, 0.294], w3 [0.058, 0.152], w4 [0.032, 0.085]), because the +1↔+3/+4 trade-off flips direction with pipeline speed and a scenario reading would collapse the +2/+3/+4 bands artificially. **Each late-report row's band is therefore a marginal, not a joint scenario**, and `late` and `still` bands are anti-correlated by construction. Coherence is enforced exactly on the rounded medians.

---

## 4. Results

**DRC — cases** (fractions of the week-35 true case cohort):
`unreported_this_week` **0.922** (50 % 0.898–0.944; 90 % 0.859–0.966)
late: +1 0.172, +2 0.084, +3 0.034, +4 0.017 · still: +1 0.750, +2 0.666, +3 0.632, **+4 0.615**

**DRC — deaths:**
`unreported_this_week` **0.913** (50 % 0.886–0.939; 90 % 0.840–0.963)
late: +1 0.219, +2 0.135, +3 0.060, +4 0.030 · still: +1 0.694, +2 0.559, +3 0.499, **+4 0.469**

**Uganda — cases (contingency):** `unreported_this_week` **0.859** (90 % 0.766–0.942); late +1 0.319, +2 0.146, +3 0.041, +4 0.016; still +4 **0.337**
**Uganda — deaths (contingency):** `unreported_this_week` **0.875** (90 % 0.793–0.949); late +1 0.296, +2 0.149, +3 0.048, +4 0.018; still +4 **0.364**

---

## 5. Calibration against the 2026-08-25 prior, and what changed

| | prior (week 34, anchor 22 Aug, 6/7 days) | this run (week 35, anchor 30 Aug, **7/7 days**) |
|---|---|---|
| DRC cases `unreported_this_week` | 0.951 | **0.922** |
| DRC deaths `unreported_this_week` | 0.944 | **0.913** |
| DRC cases in-week share w0 | 0.129 | **0.194** |
| DRC cases `still_+4` | 0.634 | **0.615** |
| DRC deaths `still_+4` | 0.496 | **0.469** |
| DRC cases R | 0.38 | **0.40** |
| DRC deaths R | 0.54 | **0.57** |
| case delay median | 6.99 d | **6.90 d** |

**What the prior got right, now observable.**
1. **The missing Sunday was delay, not loss — again.** The prior's central expectation was that ≈ 0.06 of the case cohort's on-time share would reappear immediately when the 23 August sitrep landed. **SitRep N°101 for 23 August was published on 24 August with +70 cases and +38 deaths**, and SitRep N°108 for Sunday 30 August landed on 31 August with +59 / +39. Two consecutive on-time Sundays is why this run takes the full 7-day horizon-0 window.
2. **The 7-day scaling of the anchor week was almost exact.** The prior predicted a week-34 report-date increment of ≈ 560 cases / 308 deaths from six observed days using a calibrated Sunday ratio of 0.81. Actual: **563 / 302** — cases within **0.5 %**, deaths within **2.0 %**. (The realised Sunday ratios were 70/82.2 = 0.85 for cases and 38/44.0 = 0.86 for deaths.)
3. **The harmonisation lump did not arrive**, as the prior's central reading allowed. Identified batch in week 35 is **0 cases of 516 and 0 deaths of 270** — the sixth consecutive week at essentially zero. The prior's alternative reading, that the reconciliation engine is falling behind, is now strongly supported: the unallocated Ituri CTE death pool went 233 → 329 (+41 %) inside the cohort week and Africa CDC formally asked for unventilated data to be reconciled.
4. **The deaths : cases backfill ratio held at 1.42** with week 35 added (1.41 in each of the previous three runs).

**Why `unreported_this_week` fell.** Almost entirely the calendar (§3.6 decomposition): the seventh reporting day is worth **0.062** of the eventually-reported cohort's on-time share, i.e. **−0.024** on `unreported_this_week` for cases and **−0.026** for deaths. R contributed a further −0.004 (cases) and −0.005 (deaths), and the delay *shape* almost nothing (median 6.99 → 6.90 d). **This is a completeness-of-the-anchor effect, not a claim that DRC surveillance suddenly improved by three points.**

**Traceable reasons the pipeline is marginally faster.**
* **Investigation of validated suspected cases reached 100 % on all seven days** (2 505/2 505), against 90.3 % in week 34.
* **Alert volume rose 20.9 %** to 1 959/day — the largest jump in the series, consistent with the WHO surge and the 24 August governors' mobilisation.
* **Laboratory throughput rose 8.2 % at sharply falling positivity** (19.5 % → 15.1 %), and provincial positives reconcile exactly with national daily confirmations on **six of seven days**.
* **The contacts-to-follow denominator rose 14.1 %** to a mean 24 728, peaking at 28 372 on 27 August.
* Ervebo vaccination began 27 August (Kisangani) and MSF opened a Beni treatment centre on 28 August.

**Traceable reasons it is not faster still.**
* **24-h alert verification slipped 87.5 % → 86.6 %**, with 77.4 % on 29 August and 80.9 % on 28 August; only five of six provinces transmitted alerts on four of seven days.
* **The community-death share rose 56.6 % → 63.3 %**, and Ituri post-mortem swab coverage fell within the week from 82.6 % to **57.8 %** with nine bodies unswabbable on the anchor day.
* **The unallocated Ituri treatment-centre death pool grew 233 → 329.**
* **11 Ituri health zones did not transmit contact data on 24 August**; Haut-Uélé reported none on 25 August and was "not available" on every alert indicator that day.
* **North Kivu beds were over-saturated all week (128.2 % on 30 August)** and Haut-Uélé's PoE strike continued.
* **Three new health zones inside the cohort week**, one seeded by a community death.

---

## 6. Uganda — a contingency profile, not a measurement

**Status.** Outbreak declared over by Uganda's MoH on 28 July 2026 and **by WHO on 25–26 August 2026** (`effectiveness_summary.json` L904); `spread_summary.json` L3435 `status: "ended"`, last confirmed case 21 June 2026. The most recent Uganda item in the repo (30 August) gives 20 confirmed cases — 15 imported from DR Congo and five acquired locally — with 18 recoveries and two deaths, and reports **WHO recommending proportionate measures rather than closing the DR Congo border: surveillance, rapid investigation of alerts, testing capacity, infection prevention and control**.

**Week-35 data: there is none, and this week the archive did not move either.** `numerical_data_uganda_metadata.json` gives `dashboard_as_of_date: 2026-07-28` and `dashboard_updated_relative: "Updated 35 days ago"` (28 days last run); `numerical_data_uganda_cases.csv` ends 2026-07-28 at 0 new / 20 cumulative; `total_persons_tested` remains **3 525**, i.e. **the +1 043 (+42.0 %) upward revision to a fixed as-of date observed between the 2026-08-18 and 2026-08-25 scrapes did not repeat**. That single event remains the only directly measured backfill in Uganda's channel, and it says two things: (i) the channel does backfill, on a roughly four-week lag; (ii) what backfills is the *testing denominator*, not the case count — 1 043 additional tests returned zero positives, cutting cumulative positivity from 20/2 482 = 0.81 % to 20/3 525 = **0.57 %**. Uganda's expected TRUE week-35 cohort remains **<1 case**, and a ratio to a zero denominator is undefined.

**Accordingly the Uganda rows are a conditional profile:** the completeness that would apply *if* an undetected importation had occurred in Uganda during 24–30 August. They are **not** a claim that Uganda has current transmission.

**Delay PMF.** Built from Uganda's single measured interval (onset 15 June → reported 21 June = **6 days**, with active border screening), four operational laboratories with mobile units at Bwera and Arua keeping turnaround under 24 h, and 98.3 % alert verification (594 of 604), with the **same 7-of-7-day anchor geometry as DRC**: cases CDF F(0)=0.019, F(1)=0.052, F(2)=0.110, F(3)=0.188, F(4)=0.278, F(5)=0.367, F(6)=0.445, F(7)=0.520, F(8)=0.590, F(9)=0.653, F(10)=0.708, F(11)=0.755, F(12)=0.794, F(13)=0.827, F(14)=0.855, F(21)=0.940, F(28)=0.970, F(35)=0.983 (median 6 + 0.055/0.075 = **6.73 d**). Raw weights (0.208, 0.484, 0.199, 0.061, 0.023), tail 0.025; **0.015 shifted from +1 to +2** because a re-introduction would surface first through the Africa CDC/WHO channel, not the frozen dashboard ⇒ **cases w = (0.208, 0.469, 0.214, 0.061, 0.023), tail 0.025** — fast, front-loaded 1–2-week catch-up, the opposite shape from DRC's harmonisation drag.
**Deaths** use a slightly longer median (**7.31 d**) because 1 of Uganda's 3 WHO-counted deaths is a *probable* death, so classification adds lag: raw (0.189, 0.461, 0.214, 0.073, 0.028) tail 0.035, with 0.012 shifted from +1 to +2 ⇒ **deaths w = (0.189, 0.449, 0.226, 0.073, 0.028), tail 0.035**.

**R.** An importation would be highly visible (all suspected cases reclassified so only confirmed are reported; **3 525 tests for 20 cases**), so **R_cases = 0.68** and **R_deaths = 0.66** — unchanged from the last two runs on a net of two offsetting moves: the dashboard is now **35 days** stale and the contact cohort has been fully discharged for seven weeks (down), but WHO's formal end-of-outbreak process on 25–26 August came with an explicit recommendation to maintain surveillance, rapid alert investigation and testing capacity rather than close the border (up). The residual risk group remains cross-border truckers and informal crossers who may return to DRC before detection (and would then be counted as DRC, never Uganda), against weekly PoE volumes into Uganda of ≈ **30 500 passengers**; Mutwanga (the DRC-side zone of the second-busiest crossing, 7 326 passengers/week) has been an affected health zone since 21 August.

**Resulting values:** cases `unreported_this_week` = 1 − 0.68×0.208 = **0.859**; late +1 0.319, +2 0.146, +3 0.041, +4 0.016 (Σ 0.522); still +1 0.540, +2 0.394, +3 0.353, **+4 0.337** (check 0.68×0.025 + 0.32 = 0.337 ✓). Deaths `unreported_this_week` = 1 − 0.66×0.189 = **0.875**; late +1 0.296, +2 0.149, +3 0.048, +4 0.018 (Σ 0.511); still +1 0.579, +2 0.430, +3 0.382, **+4 0.364** (check 0.66×0.035 + 0.34 = 0.363 ≈ 0.364, rounding). Intervals are much wider than DRC's because the denominator is hypothetical and the post-declaration surveillance posture is untested. **Implied late counts ≈ 0 cases and 0 deaths.**

---

## 7. Uncertainties

* **The headline move is a calendar artefact, and it could reverse next week.** 83 % of the fall in `unreported_this_week` for cases comes from the seventh reporting day existing. If the week-36 anchor again misses a Sunday, `unreported_this_week` will mechanically return to ≈ 0.95 with no change whatever in surveillance quality. Consumers should read the level as "on-time completeness of a fully reported week" and compare across runs only after adjusting for anchor geometry (the isolated calendar term is +0.062 of w0 for cases, +0.048 for deaths).
* **R still dominates the product, and it rests on one wire quote.** The 0.38 → 0.40 revision is small, but the level rests on a single AP sentence attributing "only 30 to 40 percent of cases have been detected" to Africa CDC's Yap Boum (21 August), now eleven days old, second-hand, undated as to its own reference period and without method. If it refers to the cumulative outbreak and current-week ascertainment is genuinely better, the true R for week 35 could be nearer 0.50 and `unreported_this_week` nearer 0.90; if the detection-ceiling reading is right, R could be nearer 0.30 and `still_+4` nearer 0.71. The 90 % band (0.859–0.966 on `unreported`, 0.458–0.753 on the +4 residual) spans both.
* **The harmonisation lump is now six weeks overdue and its timing is the least certain part of the product.** The last large dump was 22 July (+272 cases / +174 deaths); weeks 31–35 each show an identified batch share of essentially zero while the visible unreconciled pool accelerates (Ituri treatment-centre deaths awaiting allocation 233 → 329 in eight days) and Africa CDC formally asks for reconciliation. If a lump lands in the +1 window, `late_+1` could be 0.05–0.10 larger and `late_+3/+4` correspondingly smaller, without changing `unreported_this_week`.
* **Is the two-week fall real?** The report-date flow fell 640 → 563 → 516 cases and 367 → 302 → 270 deaths. Three readings compete: genuine deceleration; ascertainment strain (Haut-Uélé silent on alerts on four days, 11 Ituri zones dark on contacts on 24 August, one functioning strategic crossing in Ituri); or the detection ceiling of `flexible_summary.json` L425. **The falling laboratory positivity (21.7 % → 19.5 % → 15.1 %) at rising throughput argues against the ceiling reading**, which predicts positivity should rise as detection saturates. Under the strain reading `unreported_this_week` sits nearer the upper end of the interval.
* **The death lane deteriorated on every measurable axis this week.** Community-death share 56.6 % → 63.3 %; Ituri post-mortem swab coverage 82.6 % → 57.8 % across the week with nine unswabbable bodies on the anchor day; 329 unallocated Ituri treatment-centre deaths; zero identified retrospective death movement for a second week; teams assaulted at Isiro (23, 24 Aug), Pawa (24 Aug) and Rwampara (24 Aug); a body released by security before swabbing at Magambe (26 Aug, repeated 28–30 Aug); 20 refusals of isolation in Ituri on 30 August. This is why the deaths PMF keeps more mass at +2/+3/+4 than the cases PMF despite the deaths' higher R.
* **Two provinces are weak and three health zones are new.** Haut-Uélé transmitted no alert data on four of seven days and has five to six points of control on strike; Bas-Uélé's contact follow-up is the national floor at ~60 %; Ganga (24 Aug) and Biena and Manguredjipa (26 Aug) joined inside the cohort week, Biena via a community death. Their week-35 occurrences enter the national count only as their reporting matures, possibly after +4 — the main mechanism pushing DRC mass beyond the four-week horizon.
* **No line-level onset data, and the last completeness figure is four weeks old.** Onset dates were missing for **20.9 %** of DRC confirmed cases at the last published count (3 066 of 3 874 on the curve on 3 August); no later update exists in the repo. The 6.90-day case median and 8.36-day death median are inferred from pipeline stages plus Uganda's single measured 6-day interval, not from an empirical delay distribution.
* **Confounders in both directions.** The WHO surge, the Ervebo campaign begun 27 August, the new MSF Beni centre and the MONUSCO base at Nia-Nia will simultaneously accelerate catch-up *and* surface older backlog at +1..+3, so late reports will mix true week-35 cases with pre-week-35 cases. Re-samplings inflate positives without adding cases. Pulling the other way: North Kivu beds at 128.2 %, the Haut-Uélé strike, and the Radio Okapi report of 29 August on community resistance in and around Bunia.
* **Scraper integrity.** The processed daily CSV mis-assigns columns on 21, 23, 27, 29 and 30 August and puts the cumulative case total for the anchor day (6 100) in the *recovered* column; the 25 August deaths value (2 755) does not reconcile with either neighbour and 2 744 is used instead. Every figure here is taken from the INSP sitrep narratives via `spread_summary.json` L763 and `context_summary.json` L4097.
* **Uganda's denominator.** With the outbreak declared over by both MoH and WHO, the dashboard 35 days stale and an expected true cohort of ~0, the Uganda fractions are a contingency profile for a fresh importation, not a measurement. The only measured movement remains the +1 043 retrospective revision of the testing denominator, which did not repeat this week.
* **Distinct from permanent undercount.** `still_unreported_+4` (DRC 0.615 cases / 0.469 deaths; Uganda 0.337 / 0.364) is the **handover point** to the separately-estimated permanent undercount, not itself that estimate. A thin tail (0.038 of eventually-reported cases, 0.070 of deaths) is expected to arrive *after* +4 in later harmonisations and is included inside the +4 residual. The medRxiv back-calculation of 12 August (transmission onset 19 April, 16 days before the WHO alert) and WHO's restatement that the outbreak began in February 2026 with cases misattributed to malaria and typhoid belong to that permanent-undercount question and are used here only as evidence about the surveillance system's misclassification propensity — not to set any fraction in this file.
