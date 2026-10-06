# Reporting-delay / backfill nowcast — 2026 Bundibugyo (BDBV) outbreak, DR Congo

**forecast_date:** 2026-10-06 (pipeline runtime contract)
**Information cutoff:** 2026-10-06T00:00:00Z — only material published at or before this is used.
**current reporting week (cohort assessed):** ISO/epi **week 40 = Mon 2026-09-28 → Sun 2026-10-04**, so `current_week_ending = 2026-10-04`.
**anchor_date:** **2026-10-02** — the latest date in `data/processed/DRC_numerical_data_daily.csv` (row 135). `anchor` = **8 442 cumulative confirmed cases / 4 080 cumulative confirmed deaths**.
**Horizons:** +1 = 2026-10-11, +2 = 2026-10-18, +3 = 2026-10-25, +4 = 2026-11-01 (= `current_week_ending` + 7k).
**Country:** DRC only. Uganda enters only through the separate spillover forecast.
**Deliverable:** `forecasts/future_underreporting/2026-10-06.csv` — 18 rows (9 per metric), fractions of the **eventually-reported** cohort.

**Week arithmetic (by hand).** 2025-01-01 was a Wednesday and 2025 has 365 days, so 2026-01-01 is a Thursday and ISO week 1 of 2026 = Mon 2025-12-29 → Sun 2026-01-04; week *n* opens on 2025-12-29 + 7(*n*−1). Day-of-year of 28 Sep 2026 (non-leap) = 31+28+31+30+31+30+31+31+28 = **271**. Days from 2025-12-29 to 2026-09-28 = 3 (to 1 Jan) + 270 = **273 = 7 × 39**, so **week 40 opens Mon 2026-09-28 and closes Sun 2026-10-04** ✔. 2026-10-06 is the Tuesday of week 41, and 2026-10-04 is the latest Sunday on or before the forecast date ✔.

**Safety boundary.** Everything below is population-level surveillance aggregation: daily and weekly case/death counts, alert and validation volumes, counts of samples analysed and aggregate positivity percentages, burial-alert and post-mortem-swab counts, contact-follow-up percentages, point-of-entry reporting completeness, laboratory-network size and aggregate daily capacity. Where a repository source mixed these with operational biological, laboratory-method, specimen-handling or clinical-treatment detail, only the high-level epidemiological aggregate was taken and the operational portions were ignored; no such detail is reconstructed, restated or inferred anywhere in this file.

---

## 0. The one definitional change this run — read before comparing with the prior

The five preceding runs measured **horizon 0 against the anchor date**, because no sitrep existed for the cohort week's final day. The task defines horizon 0 as *"reported by `current_week_ending`"*, and states explicitly that *"the week may extend past `anchor_date`"*. This run's anchor (Fri 2 Oct) is **two days** before the week end (Sun 4 Oct), so the old convention would have measured only **5 of the week's 7 reporting days** and inflated the headline by ≈0.09 purely from the calendar.

**I therefore switch to the spec-faithful 7-of-7 reporting-day window** (reports made on Mon 28 Sep … Sun 4 Oct all count towards horizon 0; the last two of those days are projected, not observed). Consequences:

| basis | cases `unreported_this_week` | deaths |
|---|---|---|
| **this run, published (7/7, cutoff 4 Oct)** | **0.808** | **0.867** |
| this run on the prior's 6/7 basis (cutoff 3 Oct) | 0.869 | 0.911 |
| this run on a 5/7 basis (cutoff = anchor, 2 Oct) | 0.918 | 0.945 |
| **prior 2026-09-29, published (6/7)** | **0.866** | **0.907** |
| prior's own 7/7 count-exercise weights for week 39 | 0.804 | 0.860 |

So **like-for-like the profile barely moved** (6/7: 0.866 → 0.869 cases, 0.907 → 0.911 deaths; 7/7: 0.804 → 0.808, 0.860 → 0.867). The fall in the published headline from 0.866 to 0.808 is **almost entirely the convention change**, not a change in surveillance performance. `still_unreported_+4` is geometry-free and is the quantity to compare across runs without adjustment (cases 0.039 → **0.041**; deaths 0.073 → **0.079**).

Arithmetic for the alternative bases, from the CDFs of §4 (windows 5−d and 6−d instead of 7−d):
*cases 6/7* = (1/7)[F(5)+F(4)+F(3)+F(2)+F(1)+F(0)] = (1/7)(0.34082+0.25453+0.16976+0.09595+0.04244+0.013) = 0.91650/7 = 0.13093 → 1 − 0.131 = **0.869**;
*cases 5/7* = (1/7)(0.25453+0.16976+0.09595+0.04244+0.013) = 0.57568/7 = 0.08224 → **0.918**;
*deaths 6/7* = (1/7)(0.23819+0.16975+0.10866+0.06172+0.03129+0.012) = 0.62161/7 = 0.08880 → **0.911**;
*deaths 5/7* = (1/7)(0.16975+0.10866+0.06172+0.03129+0.012) = 0.38342/7 = 0.05477 → **0.945**.

Two unobserved reporting days inside the horizon-0 window are a genuine new source of uncertainty that the prior did not carry; this is reflected in slightly wider S-scenario spacing (§4.4).

---

## 1. Sources actually read for this run

| File | What was used |
|---|---|
| `data/processed/DRC_numerical_data_daily.csv` | Daily national cumulative series **through 2026-10-02** (rows 85–135). **Row 130 (2026-09-27) is now present at 8 116 / 3 924, closing week 39 at 383 / 192.** Rows 131–135 = 28 Sep → 2 Oct |
| `data/processed/DRC_numerical_data_daily_metadata.json` | GitHub series `latest_date 2026-10-02` = 8 442 / 4 080 / 2 213; `insp_fallback` labelled **2026-10-01 (SitRep N°141**, `post_url .../sitrep-n141-mve-bdbv-01-10-2026/`, pdf `SitRep_MVEBDB_141_02_10_2026.pdf`); `insp_parser_preferred_overrides` unchanged (8 and 25 August) |
| `data/spread-summaries/spread_summary.json` | **L953 DRC national record** — narratives for reporting days **27 Sep → 2 Oct** with cumulative, 24-hour, provincial and community-vs-CTE death figures; **L1906** Ituri; **L2619** Mongbwalu; **L3347** Rwampara; **L898–L943 `report_history`**, ending at `date_report 2026-10-03 → 2026-10-01_n141_INSP_report.pdf`; the AfroWHO weekly series at L820/L835/L875 (`2026-08-09` out of order, then `2026-09-13`, then `2026-09-20`) |
| `data/npi-summaries/npi_summary.json` | **L823** alerts, 24-h verification, validation, investigation, transfers for **28 Sep → 2 Oct**; **L3501** provincial laboratory throughput and positivity **28 Sep → 2 Oct** (all five days); **L2693** Ituri safe-burial pillar 28 Sep → 2 Oct; **L13846** North Kivu safe-burial pillar; **L15346** North Kivu community-alert notification 29 Sep → 2 Oct; **L15772** the 2 October Bunia strike; L20759 Bas-Uele burial alerts; L6513 input donations |
| `data/context-summaries/context_summary.json` | **L5521** contact follow-up day by day **27 Sep → 2 Oct**; **L4522** harmonisation / revision / unallocated-deaths history (last reading **408 on 8 September**); **L6320** point-of-entry reporting completeness and screening coverage 30 Sep → 2 Oct; **L8335** laboratory-network size and capacity (WHO, data as of 20 September); **L14650** Ituri "to be allocated" deaths; **L16459** traveller volumes 28 Sep → 2 Oct; **L19911 / L23513** Ituri and North Kivu community-engagement completeness; **L10693** epidemic-curve onset-date completeness; L622 frontline-provider infections |
| `data/web_research/effectiveness_summary.json` | **L2055** US CDC technical support to PEPFAR ending **30 September 2026**, reported as affecting laboratory capacity important for outbreak detection; **L4693** AP (28 Sep) on WHO saying the country is running out of health workers and on repeated strikes over delayed or missing payments; **L4730** Radio Okapi (28 Sep) on Dr Kingombe's death and the Tshopo unions' list of response gaps; **L4789** the 25 September Beni engagement to promote rapid reporting; L1571 Africa CDC's 50 health-worker deaths; L4270 the two-speed framing; L3519 the Damas record |
| `data/web_research/acceptance_summary.json` | **L3780** the 27 September Katula-cemetery account of the Beni burial shooting; L3147 Katwa/Biena discharges; L3927 denial narratives in two territories (28 Sep); L1467 a circulating false claim (recorded, not used) |
| `data/web_research/other_findings_summary.json` | **L325** detection-multiplier record, **explicitly unchanged** (Africa CDC "three times", WHO "two to four times"). **Not used numerically** — it belongs to the separate underreporting task |
| `data/web_research/flexible_summary.json` | Pathoplexus/LAPIS record; corroboration of pipeline length only, **not used to set any number** |
| `data/processed/README_bdbv2026_mobility_data.md` + `data/raw/bdbv2026_mobility_data/` | Manifest `checked_at 2026-07-27T00:18:32Z`, **unchanged for an eleventh run**; carries **no reporting-timeliness signal** and is **never used to quantify delay** |
| `reasoning/2026-09-29_future-underreporting.md`, `forecasts/future_underreporting/2026-09-29.csv` | Prior companion (no `prior_forecasts/` mount); calibrated against in §6 and revised |

**Data-integrity notes that matter for the arithmetic.**
1. **Numerical and narrative layers agree exactly on every overlapping day.** CSV rows 2026-09-27 → 2026-10-02 are 8 116/3 924, 8 171/3 954, 8 224/3 982, 8 300/4 018, 8 376/4 042, 8 442/4 080; the narratives at `spread_summary.json` L953 give the identical daily increments (49/23, 55/30, 53/28, 76/36, 76/24, 66/38).
2. **Community + CTE reconciles every day**: 18+5=23, 17+13=30, 22+6=28, 28+8=36, 19+5=24, 22+16=38 ✓.
3. **Provincial confirmations sum exactly to the national daily figure on all five week-40 days**: 36+12+5+2=55 ✓; 32+17+4=53 ✓; 43+31+2=76 ✓; 49+23+3+1=76 ✓; 33+28+3+2=66 ✓.
4. **One labelling inconsistency, with no numerical effect.** The metadata assigns SitRep **N°141** to date 2026-10-01 (post slug `01-10-2026`, PDF filename `…141_02_10_2026.pdf`), while `spread_summary.json` L2619 says *"situation report N°141 for the reporting day of 2 October 2026"*. The confirmed-case/death series used here comes from the GitHub layer, which carries 2026-10-02 directly and matches the 2 October narrative, so no number changes. Recorded as a disagreement with the series' **labelling**, not its values.
5. **No sitrep for reporting day 3 or 4 October exists anywhere in the repo**; `report_history` ends at `date_report 2026-10-03`. The repository snapshot is ≈3 days behind the information cutoff. Saturday 3 Oct and Sunday 4 Oct are therefore **projected**, and they sit inside the horizon-0 window as forecast, not observation.
6. Residual scraper gaps: blank `national_cumulative_suspected_cases`, `…suspected_deaths`, `…under_investigation` on recent rows, matching the metadata's `missing_columns`. Neither affects the series used here.

---

## 2. Truncation evidence

### 2.1 The missing Sunday, measured for a sixth time — and now closed

Sunday **27 September** is present in the processed series (row 130) at **8 116 / 3 924**, i.e. **+49 cases / +23 deaths**, with the matching narrative at `spread_summary.json` L953 ("49 new confirmed cases … 18 community deaths … alongside 5 intra-CTE confirmed deaths (23 confirmed deaths of the day)"). That is the **sixth consecutive Sunday** shown to be **delay, not loss**, and it arrived inside the +1 window exactly as the prior predicted.

| Sunday | Δ cases | Δ deaths | Mon–Sat mean cases | Mon–Sat mean deaths | Sunday ratio (cases) | (deaths) |
|---|---|---|---|---|---|---|
| 23 Aug | +70 | +38 | 82.17 | 44.00 | 0.852 | 0.864 |
| 30 Aug | +59 | +39 | 76.17 | 38.50 | 0.775 | 1.013 |
| 6 Sep | +82 | +51 | 84.00 | 37.50 | 0.976 | 1.360 |
| 13 Sep | +58 | +35 | 85.67 | 41.50 | 0.677 | 0.843 |
| 20 Sep | +61 | +33 | 69.00 | 31.50 | 0.884 | 1.048 |
| **27 Sep** | **+49** | **+23** | (383−49)/6 = 55.67 | (192−23)/6 = 28.17 | **0.880** | **0.817** |

Means over six observations: case ratio 5.044/6 = **0.8407**; death ratio 5.9446/6 = **0.9908**. The **death** ratio is the noisiest statistic in the set (0.817–1.360), which is why §2.2 no longer projects from a Sunday-only ratio (see §6, item 2).

### 2.2 The anchor misses two days, so the weekend is projected from six weeks of weekend shares

Weekend (Sat + Sun) share of the full week's report-date increment, weeks 34–39:

| week | Sat+Sun cases / week | share | Sat+Sun deaths / week | share |
|---|---|---|---|---|
| 34 (17–23 Aug) | (56+70)/563 | 22.38 % | (36+38)/302 | 24.50 % |
| 35 (24–30 Aug) | (96+59)/516 | 30.04 % | (49+39)/270 | 32.59 % |
| 36 (31 Aug–6 Sep) | (82+82)/586 | 27.99 % | (41+51)/276 | 33.33 % |
| 37 (7–13 Sep) | (87+58)/572 | 25.35 % | (38+35)/284 | 25.70 % |
| 38 (14–20 Sep) | (58+61)/475 | 25.05 % | (23+33)/222 | 25.23 % |
| 39 (21–27 Sep) | (78+49)/383 | 33.16 % | (49+23)/192 | 37.50 % |
| **mean** | 163.97/6 | **27.33 %** | 178.85/6 | **29.81 %** |

Weekend ≈ (0.2733/0.7267) = **0.37608 × the Mon–Fri total** for cases, and (0.2981/0.7019) = **0.42471 ×** for deaths.

### 2.3 Week-40 day-by-day increments (the cohort week, 5 of 7 days observed)

| Reporting day | Cum. cases | Δ cases | Cum. deaths | Δ deaths | Community / CTE deaths | Provincial confirmations |
|---|---|---|---|---|---|---|
| Mon 28 Sep | 8 171 | +55 | 3 954 | +30 | 17 / 13 | Ituri 36, NK 12, HU 5, Tshopo 2 |
| Tue 29 Sep | 8 224 | +53 | 3 982 | +28 | 22 / 6 | Ituri 32, NK 17, HU 4 |
| Wed 30 Sep | 8 300 | +76 | 4 018 | +36 | 28 / 8 | Ituri 43, NK 31, HU 2 |
| Thu 1 Oct | 8 376 | +76 | 4 042 | +24 | 19 / 5 | Ituri 49, NK 23, HU 3, Tshopo 1 |
| Fri 2 Oct | 8 442 | +66 | 4 080 | +38 | 22 / 16 | **NK 33**, Ituri 28, HU 3, Tshopo 2 |

Sums: 55+53+76+76+66 = **326** = 8 442 − 8 116 ✓. 30+28+36+24+38 = **156** = 4 080 − 3 924 ✓. Community 108 + CTE 48 = 156 ✓.

**Level and projection.** Week-40 Mon–Fri mean = 326/5 = **65.2 cases/day** against week 39's Mon–Fri 256/5 = 51.2 (**+27.3 %**); deaths 156/5 = **31.2/day** against 120/5 = 24.0 (**+30.0 %**). Applying §2.2: projected weekend ≈ 326 × 0.37608 = **122.6 → 123 cases** and 156 × 0.42471 = **66.3 → 66 deaths**, hence a **projected full week-40 report-date increment ≈ 449 cases / 222 deaths** — cases **+17.2 %** on week 39's 383, deaths **+15.6 %** on 192. *(Used only for the implied-count context in §5; it does not enter the fractions.)*

Weekly increments now read 475 (w38) → 383 (w39) → ≈449 (w40, projected): the report-date series is **re-accelerating** after one falling week. On 2 October **North Kivu overtook Ituri** on daily confirmations for the first time in this stretch (33 vs 28).

### 2.4 Named week-40 items still missing or unreconciled

* **The unallocated Ituri treatment-centre death pool has no published reading since 408 on 8 September** (`context_summary.json` L4522 runs 84 → 98 → 130 → 187 → 206 → 223 → 233 → 280 → 314 → 329 → 339 → 345 → 354 → 361 → 366 → 387 → **408**, then stops; L14650 repeats the mechanism without a newer figure). **Twenty-eight days dark** (8 Sep → 6 Oct), up from 18 at the last run, for a pool growing at **+21/day** at its last reading and counted in the national death total while attributable to no health zone. The largest identified candidate for a late death lump; its current size is unknown.
* **The weekly WHO layer did not deliver for the cohort's predecessor week.** `report_history` holds AfroWHO items for `2026-08-02, 08-16, 08-23, 09-06`, the out-of-order `2026-08-09`, then `09-13` and `09-20` — **and nothing for 2026-09-27**. Last run the week-38 item had arrived in sequence; the week-39 item has not. Separately, **no AfroWHO item dated 2026-08-30 exists at all** — **37 days** after its data date (30 Aug + 37 = 6 Oct) — and the `2026-08-09` item entered the repository between the `09-06` and `09-13` items, ≈ **33 days** after its data date, longer than this entire horizon.
* **A one-day verification collapse.** On **30 September only 1 556 of 2 688 alerts (57.9 %) were verified within 24 hours** (`npi_summary.json` L823), against ≥96.9 % on the other four days — a **1 132-alert** single-day backlog with no stated cause anywhere in the repo.
* **Industrial action reopened in the provincial capital.** On **2 October** INSP attributes insufficient ring opening in Ituri (**53.8 %, 21 of 39**) partly to **a strike of the teams at Bunia** (`context_summary.json` L15772). AP copy of **28 September** (`effectiveness_summary.json` L4693) reports WHO saying the country is running out of health workers, with **repeated strikes over delayed or missing payments**. The Damas health-zone full suspension from 13 September still has **no recorded resumption** anywhere in the repo.
* **A laboratory-input shock dated to the first day of the cohort week.** `effectiveness_summary.json` L2055 records US CDC technical support to PEPFAR ending **30 September 2026**, *"affecting laboratory capacity that had been important for outbreak detection"*; the source does not quantify the gap.
* **Community-level ascertainment remains structurally incomplete in the epicentre.** Ituri community-engagement completeness covered only **8–9 of its 28 affected health zones (≈29–32 %)** on every day 29 Sep → 2 Oct (`context_summary.json` L19911). North Kivu notified **39.8 %, 42.6 %, 39.4 %** of its 650 expected community alerts on 29 Sep–1 Oct before a jump to **71.7 %** on 2 October (`npi_summary.json` L15346; `context_summary.json` L23513).
* **Tshopo's response was publicly criticised from inside.** Radio Okapi (**28 September**, `effectiveness_summary.json` L4730) reports Dr Victor Kingombe's death at the Kisangani treatment centre and the unions Synamed and Symeco listing response failures in Tshopo including **too few doctors trained for case identification**.
* **The epidemic curve's documentation is nine weeks stale.** The last published figure remains that of 3 August: **3 066** confirmed cases with vital status and date of symptom onset against a cumulative of 3 874 → onset-date coverage **79.1 %**, with *"the most recent week of its symptom-onset curve again … shaded as potentially incomplete"* and fluctuations to be read with caution *"because of notification delays and the progressive consolidation of the data"* (`context_summary.json` L4522, L10693). A case that never receives an onset date never joins any onset week; that structural loss belongs to the never-reported question, not to the recoverable part measured here.
* **South Kivu still transmits no alert data**; INSP's alert tables describe "the six reporting provinces" while the case tables carry **seven affected provinces**.

---

## 3. Arithmetic — how big and how fast is the delayed stream?

### 3.1 Weekly report-date increments (weeks end Sunday)

| Epi week | Dates | Cum. cases at week end | Δ cases | Cum. deaths | Δ deaths |
|---|---|---|---|---|---|
| 30 | 20–26 Jul | 3 262 | 839 | 1 437 | 470 |
| 31 | 27 Jul–2 Aug | 3 802 | 540 | 1 707 | 270 |
| 32 | 3–9 Aug | 4 381 | 579 | 2 011 | 304 |
| 33 | 10–16 Aug | 5 021 | 640 | 2 378 | 367 |
| 34 | 17–23 Aug | 5 584 | 563 | 2 680 | 302 |
| 35 | 24–30 Aug | 6 100 | 516 | 2 950 | 270 |
| 36 | 31 Aug–6 Sep | 6 686 | 586 | 3 226 | 276 |
| 37 | 7–13 Sep | 7 258 | 572 | 3 510 | 284 |
| 38 | 14–20 Sep | 7 733 | 475 | 3 732 | 222 |
| 39 | 21–27 Sep | **8 116** | **383 (complete — closed this run)** | **3 924** | **192 (complete)** |
| **40** | **28 Sep–4 Oct** | **8 442 (as of Fri 2 Oct)** | **326 in 5 of 7 days** | **4 080** | **156 in 5 of 7 days** |

### 3.2 Batch / retrospective component: an eleventh consecutive week with essentially none

Scanning `context_summary.json` L4522 day by day for 28 September – 2 October, **no retrospective case or death reallocation is recorded at all** — no provincial database integration, no harmonised-database footnote of the 22 July kind, no reallocation event. A targeted search for (retrospectiv|harmonis|reallocat|reclassif) within 160 characters of any week-40 date returns only a vaccination-data note (L27611), which is not a case or death movement.

Updated weeks 30–40 identified batch share (week 39 now complete at 383/192; week 40 at its observed 326/156):
*cases* denominator 839+540+579+640+563+516+586+572+475+383+326 = **6 019**; numerator 272 − 4 + 0 − 1 + 2 + 0+0+0+0+0+0 = **269** ⇒ **269/6 019 = 4.469 %**
*deaths* denominator 470+270+304+367+302+270+276+284+222+192+156 = **3 113**; numerator 174 + 31 − 2 + 3 + 0… = **206** ⇒ **206/3 113 = 6.617 %**
**Ratio deaths : cases = 6.617 / 4.469 = 1.481** (1.473 last run, 1.471 before that). Deaths still backfill about **1.48×** as much as cases — the stable anchor for keeping more of the death mass at +2/+3/+4 and for the larger death lump shift.

**The harmonisation lump is now eleven weeks overdue.** The three large events fell on 16 June, the period to 5 July and 22 July (+272 cases / +174 deaths from integration of the harmonised Ituri and North Kivu databases) — intervals of 19 and 17 days. **22 July + 76 days = 6 October**, and nothing has landed, while the visible unreconciled pool has been dark for 28 days.

### 3.3 Onset → national-report lag, stage by stage, for week 40

**Front end (alert → verification → validation → investigation → transfer), `npi_summary.json` L823.**

| Reporting day | Alerts | Verified within 24 h | Validated as suspected | Investigated | Transferred |
|---|---|---|---|---|---|
| 28 Sep | 2 621 | 2 539 (**96.9 %**) | 420 (16.5 %) | 416 (99.0 %) | 241 |
| 29 Sep | 1 971 | 1 971 (**100 %**) | 334 (16.9 %) | 334 (100 %) | 218 |
| 30 Sep | 2 688 | 1 556 (**57.9 %**) | 425 (27.3 %) | 407 (95.8 %) | 213 |
| 1 Oct | 2 402 | 2 393 (**99.6 %**) | 514 (21.5 %) | 514 (100 %) | 255 |
| 2 Oct | 2 493 | 2 492 (**99.9 %**) | 405 (16.3 %) | 405 (100 %) | 207 |

* **Alert volume** = 2 621+1 971+2 688+2 402+2 493 = **12 175 over five days = 2 435.0/day**, against week 39's Mon–Fri 1 898+2 806+2 173+1 877+1 924 = 10 678/5 = 2 135.6 — **+14.0 %**, a wider front-end net.
* **24-h verification: pooled 12 519… recomputed 2 539+1 971+1 556+2 393+2 492 = 10 951 of 12 175 = 89.95 %**, against week 39's Mon–Fri 10 435/10 678 = **97.72 %** — **−7.8 points**, but **entirely driven by 30 September**. Excluding that day: (10 951 − 1 556)/(12 175 − 2 688) = **9 395/9 487 = 99.03 %**, i.e. **+1.3 points** on week 39. Judgement: the stage is flat-to-slightly-better with a one-day failure, not a regime change.
* **Validated as suspected** = 420+334+425+514+405 = **2 098 = 419.6/day**, against week 39's Mon–Fri 1 782/5 = 356.4 (**+17.7 %**); validated share of alerts 2 098/12 175 = **17.23 %** against 1 782/10 678 = 16.69 % (**+0.5 points**).
* **Investigation of validated suspects** = 2 076/2 098 = **98.95 %**, against 1 729/1 782 = 97.03 % (**+1.9 points**); three of five days at 100 %.
* **Transfers** = 1 134 of 2 076 investigated = **54.62 %**, against week 39's 22–25 Sep 705/1 374 = 51.31 % (**+3.3 points**).

**Middle (sample → result), `npi_summary.json` L3501.** All five days have provincial laboratory lines.
28 Sep Ituri 200→36, NK 140→12, HU 20→5, Tshopo 10→2, BU 10→0 ⇒ **380 / 55** (14.5 %); 29 Sep Ituri 175→32, NK 124→17, HU 21→4, Tshopo 6→0, BU 2→0 ⇒ **328 / 53** (16.2 %); 30 Sep Ituri 209→43, NK 230→31, HU 18→2, Tshopo 10→0, BU 7→0 ⇒ **474 / 76** (16.0 %); 1 Oct Ituri 291→49, NK 142→23, HU 8→3, Tshopo 11→1 ⇒ **452 / 76** (16.8 %); 2 Oct Ituri 171→28, NK 116→33, HU 20→3, Tshopo 9→2, BU 7→0 ⇒ **323 / 66** (20.4 %).
* Five-day totals: 380+328+474+452+323 = **1 957 samples**; positives 55+53+76+76+66 = **326** ⇒ **391.4 samples/day at 326/1 957 = 16.66 % positivity**.
* **This is the week's most important stage change, and it reverses last week's.** Week 39 Mon–Fri ran at 2 085 samples / 256 positives = **417.0/day at 12.28 %**. Week 40 is **−6.1 % on throughput with positivity up 4.38 points**. Fewer specimens taken per case found, at a higher hit rate, is the signature of a **narrowing** net.
* **Specimens per validated suspected case fell 1.170 → 0.933** (1 957/2 098 against 2 085/1 782), i.e. the validation→sampling queue is **rebuilding**: validated suspects up 17.7 % while samples analysed fell 6.1 %.
* **Capacity is still not the binding published constraint, but the input side turned.** WHO (data as of 20 September, `context_summary.json` L8335) records **26 active laboratories** with combined capacity **more than 4 700 samples a day**; week-40 throughput of 391.4/day is **≈ 8.3 %** of that. WHO still lists *"improved turnaround-time data capture"* among the priorities — i.e. turnaround time itself is **not** captured as a metric. Against that, US CDC/PEPFAR technical support ended **30 September** with an unquantified effect on laboratory capacity (`effectiveness_summary.json` L2055).
* **Provincial positives equal the day's national confirmations on all five days** (55, 53, 76, 76, 66). **The result → national-sitrep step therefore has no measurable lag for provinces that transmit**; the delay is upstream, and in the province that transmits nothing (South Kivu).

**Contacts (`context_summary.json` L5521).** National daily follow-up, week 40: **81.95 %** (28 Sep, 24 717/30 159), **78.72 %** (29 Sep, 24 206/30 751), **80.61 %** (30 Sep, 26 089/32 363), **81.30 %** (1 Oct, 25 277/31 092), **73.12 %** (2 Oct, 23 876/32 654).
* Week-40 Mon–Fri mean = 395.70/5 = **79.14 %**, against week 39's Mon–Fri (84.5+78.3+83.4+79.2+77.8)/5 = **80.64 %** — **−1.5 points**, a near-stabilisation after last week's −6.9. INSP states on every day that the rate remains below the required 95 % threshold.
* **The epicentre recovered and the second pole became the weakest.** Ituri ran **84.4 %, 85.3 %, 82.1 %, 83.4 %, 82.9 %** (against 73.2–75.7 % at the end of week 39); **North Kivu was the weakest province on four of five days** (80.1 %, 71.4 %, 79.1 %, 78.5 %, and lowest again on 2 Oct). This matters because North Kivu's share of confirmations is rising (33 of 66 on 2 October).
* Denominator (30 159+30 751+32 363+31 092+32 654)/5 = 157 019/5 = **31 403.8/day**, against week 39's Mon–Fri 31 251.8 (**+0.5 %**) while confirmations rose 27.3 % — contacts listed per daily confirmed case **fell from 610 to 482**, the first fall in this stretch.

**Death ascertainment.**
* **Community-death share of confirmed deaths: week 40 Mon–Fri = 108/156 = 69.23 %**, against week 39's Mon–Fri 71/120 = **59.17 %** — **+10.1 points**. The intra-CTE share (the fastest, same-day-attributable lane) fell from 40.83 % to **30.77 %**.
* **Ituri post-mortem swab coverage of death alerts fell.** 28 Sep 82 alerts (8 carried over), 58 burials (70.7 %), **58 swabbed**, 19 not swabbed; 29 Sep 82 alerts (5 co), 60 burials (73.2 %), **55 swabbed**; 30 Sep 76 alerts (5 co), 54 burials (71.1 %), **55 swabbed**; 1 Oct 92 alerts (4 co), 57 burials (62.0 %), **63 swabbed**, 27 not swabbed; 2 Oct 69 alerts (8 co), 49 burials (71.0 %), **38 swabbed**, 10 not swabbed. Totals: **269 swabbed of 401 death alerts = 67.08 %**, against week 39's 257/365 = **70.4 %** (**−3.3 points**); burial rate 278/401 = **69.33 %** against 261/361 = 72.3 % (**−3.0 points**). Stated reasons: lack of inputs and of teams at Mandima, family refusals, resistance at Bambu, Rwampara, Mangala and Fataki, and a lack of transport at Kilo and Nizi on 2 October.
* **But the Ituri body carry-over queue stopped growing: 8 → 5 → 5 → 4 → 8** (mean 6.0), against week 39's monotone 4 → 8 → 9 → 11.
* **North Kivu swab coverage stays very high and no violent incident against burial teams is recorded in week 40**: 38 burials of 56 alerts on 28 Sep; 61 burials and 45 of 47 alerts swabbed on 29 Sep; 43 of 45 swabbed (95.6 %) on 30 Sep; **51 of 51 alerts buried and all 51 swabbed (100 %) on 2 October**.
* **Pulling the other way:** the unallocated Ituri pool unread for 28 days, and a **seventh** consecutive week with zero identified retrospective death movement.

**Structural notes.**
* **The geographic frontier did not widen for a second consecutive week.** `spread_summary.json` L1906/L2619/L3347 state on every day 28 Sep → 2 Oct that *"no new health zone was affected in the country in the last 24 hours, the national count remaining 63 of 167 affected health zones (37.7 %) across the seven affected provinces."*
* **Point-of-entry reporting completeness improved.** National completeness **93.9 % (93/99) on 2 October** with Tshopo back to **100 % (18/18)** and Ituri at **96.7 % (58/60)**, but **North Kivu down to 81.0 % (17/21)**; screening coverage 97.7 % (30 Sep) and 97.9 % (1 Oct); all strategic points of entry and control of the three reporting provinces carried as 100 % functional (`context_summary.json` L6320). Week 39 ran at 88.6–88.7 %.
* **Traveller volumes rose at the turn of the month** — 264 294 (30 Sep) and 275 103 (1 Oct) screened at points of entry and control, 97.0–97.9 % screened (`context_summary.json` L16459) — a wider, not narrower, passive net.

**Direct measured onset→report intervals anywhere in the repo:** Uganda's last case — symptoms 15 June, entered Uganda 19 June, isolated 20 June, reported 21 June = **6 days** (a border detection with sub-24-hour turnaround). The DRC-side quantification remains the back-calculation of the outbreak's origin (transmission onset 19 April against a WHO alert on 5 May = 16 days; laboratory confirmation 14 May = 25 days). Used only as corroboration that the pipeline is long and as the outer bracket on the median.

### 3.4 What the permitted evidence does NOT let me assess

* **No line-level onset-date data exist in the repo**, and the last published onset-date completeness figure is **3 August** (3 066 of 3 874 = 79.1 %). The onset→report distribution in §4 is **inferred from pipeline stages, not measured**.
* **No test turnaround-time distribution is published.** WHO itself lists "improved turnaround-time data capture" as a priority as of 20 September. The laboratory stage can be bounded only by throughput, positivity, capacity and the fact that provincial positives equal national confirmations same-day.
* **No revision history of past weekly increments exists.** The daily cumulative series is not restated, so I cannot directly measure how much a given *occurrence* week's count grew after the fact. The narrative reconciliation events (§3.2) are the only observable proxy and are a lower bound on true revision.
* **No breakdown of confirmations by occurrence week** is published, so report-date increments are the only weekly quantity available and the occurrence-week cohort size must be inferred (§5).
* **The unallocated Ituri death pool's current size is unknown** (dark since 8 September), so the largest identified candidate for a late death lump cannot be sized.
* **The 30 September verification collapse has no stated cause**, so I cannot tell whether it was a data-transmission failure (no real delay) or an operational one (real delay).
* **The PEPFAR/US-CDC laboratory-support withdrawal is unquantified** in the source, so its effect on turnaround can only be entered as a small directional term.
* **South Kivu and Bas-Uele cannot be assessed for delay**: South Kivu transmits no alert data and appears in no case table; Bas-Uele contributes a handful of samples and two burial alerts.
* **Saturday 3 and Sunday 4 October are not observed** anywhere in the repo, so the last two days of the horizon-0 window are projected.

---

## 4. The delay distribution actually used

**Construction.** Onsets are taken uniform over the 7 days of week 40 (Mon 28 Sep = day 1 … Sun 4 Oct = day 7). A case with onset on day *d* occurs on 27 Sep + *d*. It appears in the horizon-0 report iff its onset→national-report lag *L* ≤ (**4 Oct** − onset) = **7 − d**, i.e. windows 6, 5, 4, 3, 2, 1, 0. Cumulative capture by the end of horizon week +k (cut-off **4 Oct** + 7k) uses the window **7k + 7 − d**. All weights are **conditional on the case/death ever being reported as confirmed**.

**How the medians move week to week.** I model the week-on-week change as a **proportional stretch of the whole delay distribution**: F_new(t) = F_prior(t × m) with m = median_prior / median_new. This preserves the shape established over the preceding runs and makes the single judgement — the new median — the only free parameter. The net stage tables below set that median.

### 4.1 Case lane — net stage arithmetic, week 39 → week 40

| Stage change, measured (Mon–Fri vs Mon–Fri) | Effect on the case median |
|---|---|
| Alert volume **+14.0 %** (2 135.6 → 2 435.0/day), validated suspects **+17.7 %** (356.4 → 419.6/day), validated share of alerts 16.69 % → 17.23 % — a **wider** front-end net | **−0.08 d** |
| Investigation of validated suspects **97.03 % → 98.95 %**, three of five days at 100 % | **−0.04 d** |
| Transfers of investigated suspects **51.31 % → 54.62 %** | **−0.03 d** |
| National point-of-entry reporting completeness **88.6–88.7 % → 93.9 %**; Tshopo 44.4 % → 100 %; Ituri 96.7 % | **−0.05 d** |
| North Kivu community-alert notification mean **40.2 % → 48.4 %** (71.7 % on 2 Oct) | **−0.04 d** |
| **No new health zone for a second consecutive week** (63/167 held every day) | **−0.03 d** |
| **Contact follow-up in the epicentre recovered**: Ituri 73.2–75.7 % → 82.1–85.3 % | **−0.06 d** |
| 24-h verification **ex-30-Sep 99.03 %** (4 of 5 days ≥ 96.9 %) | **−0.03 d** |
| **Laboratory throughput −6.1 %** (417.0 → 391.4 samples/day) at **positivity +4.38 points** (12.28 % → 16.66 %) — a **narrowing** specimen net | **+0.14 d** |
| **Specimens per validated suspected case 1.170 → 0.933** — the validation→sampling queue is rebuilding | **+0.12 d** |
| **30 September verification collapse** (1 556 of 2 688 = 57.9 %), a 1 132-alert one-day backlog, cause unstated | **+0.05 d** |
| **US CDC/PEPFAR technical support ends 30 September**, reported as affecting laboratory capacity (unquantified) | **+0.04 d** |
| **Strike of the teams at Bunia, 2 October**; ring opening in Ituri 53.8 % (21/39); Damas still with no recorded resumption | **+0.03 d** |
| National contact follow-up **80.64 % → 79.14 %**, with **North Kivu now the weakest province** (71.4–80.1 %) and NK's share of confirmations rising | **+0.06 d** |
| Ituri community-engagement completeness still **8–9 of 28 health zones (≈29–32 %)** | **+0.02 d** |
| **Eleventh** consecutive week with zero identified retrospective movement; **no AfroWHO weekly item for 2026-09-27** at the snapshot | **+0.03 d** |
| **Net** | **+0.13 d** |

Sum: negatives −0.08−0.04−0.03−0.05−0.04−0.03−0.06−0.03 = **−0.36**; positives +0.14+0.12+0.05+0.04+0.03+0.06+0.02+0.03 = **+0.49**. **Net +0.13 d.**
*Judgement stated:* the laboratory stage (throughput down at rising positivity, specimens per validated suspect down 20 %) is the stage that most directly sets **time to confirmation**, so it is weighted above the front-end improvements in alert and validation volume, which govern **which** cases are found more than **how fast**. This is the main judgement call in this table and it is the exact mirror of last run's, where the laboratory widened and contacts deteriorated. The 30 September verification day is entered at only +0.05 d because four of five days ran at ≥96.9 % and the cause is unstated.

**Case median: 6.86 + 0.13 = 6.99 d.** Stretch factor m = 6.86/6.99 = **0.98140**.

**Case CDF** (F_new(t) = F_prior(0.98140 t); linear interpolation between the prior's anchors at t = 0…14, 21, 28, 35):
F(0)=0.01300, F(1)=0.04244, F(2)=0.09595, F(3)=0.16976, F(4)=0.25453, F(5)=0.34082, F(6)=0.42451, F(7)=0.50098, F(8)=0.56973, F(9)=0.62912, F(10)=0.67889, F(11)=0.72061, F(12)=0.75619, F(13)=0.78599, F(14)=0.81075, F(15)=0.82617, F(16)=0.83865, F(17)=0.85113, F(18)=0.86360, F(19)=0.87608, F(20)=0.88856, F(21)=0.90104, F(22)=0.90988, F(23)=0.91633, F(24)=0.92278, F(25)=0.92923, F(26)=0.93568, F(27)=0.94213, F(28)=0.94858, F(29)=0.95345, F(30)=0.95653, F(31)=0.95962, F(32)=0.96270, F(33)=0.96579, F(34)=0.96887.
*Worked example:* t = 4 → 0.98140 × 4 = 3.9256 → F_prior(3) + 0.9256 × (F_prior(4) − F_prior(3)) = 0.174 + 0.9256 × 0.087 = 0.174 + 0.08053 = **0.25453** ✓.
*Median check:* F(7) = 0.50098, F(6) = 0.42451 ⇒ median = 6 + (0.5 − 0.42451)/0.07647 = 6 + 0.987 = **6.99 d** ✓.

* **horizon 0** = (1/7)[F(6)+F(5)+F(4)+F(3)+F(2)+F(1)+F(0)] = (1/7)(0.42451+0.34082+0.25453+0.16976+0.09595+0.04244+0.01300) = 1.34101/7 = **0.191573**
* cum by +1 = (1/7)[F(13)+…+F(7)] = (1/7)(0.78599+0.75619+0.72061+0.67889+0.62912+0.56973+0.50098) = 4.64151/7 = **0.663073** → raw incremental +1 = **0.471500**
* cum by +2 = (1/7)[F(20)…F(14)] = (1/7)(0.88856+0.87608+0.86360+0.85113+0.83865+0.82617+0.81075) = 5.95494/7 = **0.850706** → raw +2 = **0.187633**
* cum by +3 = (1/7)[F(27)…F(21)] = (1/7)(0.94213+0.93568+0.92923+0.92278+0.91633+0.90988+0.90104) = 6.45707/7 = **0.922439** → raw +3 = **0.071733**
* cum by +4 = (1/7)[F(34)…F(28)] = (1/7)(0.96887+0.96579+0.96270+0.95962+0.95653+0.95345+0.94858) = 6.71554/7 = **0.959363** → raw +4 = **0.036924**; **beyond +4 = 0.040637**

**Lump shift (cases): 0.0445**, moved out of +1 into +2 (+0.0245), +3 (+0.0125), +4 (+0.0075) — proportions ≈ (55 %, 28 %, 17 %). Slightly larger than last run's 0.038.
*For a larger shift:* an eleventh consecutive week with zero identified batch movement; the harmonisation lump 76 days overdue; the unallocated Ituri death pool dark for **28** days (18 last run); the **still-absent 2026-08-30** weekly report (37 days) and the confirmed **33-day** 2026-08-09 backfill; **no AfroWHO item for 2026-09-27** where last week's arrived in sequence; the Bunia strike; Damas still unresumed.
*Against:* point-of-entry completeness up to 93.9 %; North Kivu community alerts up; investigation at 98.95 %; no new health zone; Ituri contact follow-up recovered.

**Cases (DRC): w = (0.192, 0.427, 0.212, 0.084, 0.044), beyond +4 = 0.041**
(unrounded 0.191573, 0.427000, 0.212133, 0.084233, 0.044424, 0.040637; Σ = 1.000000 ✓)

### 4.2 Death lane — net stage arithmetic, week 39 → week 40

| Stage change, measured | Effect on the death median |
|---|---|
| **Community-death share 59.17 % → 69.23 %** (+10.1 pts); intra-CTE share 40.83 % → 30.77 % — far more deaths needing post-mortem ascertainment rather than same-day intra-CTE attribution | **+0.18 d** |
| Ituri post-mortem swab coverage of death alerts **70.4 % → 67.08 %**; burial rate 72.3 % → 69.33 % | **+0.09 d** |
| Ituri non-swab reasons persist: lack of inputs and of teams at Mandima, family refusals, resistance at Bambu, Rwampara, Mangala, Fataki, no transport at Kilo/Nizi (2 Oct); 19 and 27 bodies unswabbed on 28 Sep and 1 Oct | **+0.04 d** |
| **Unallocated Ituri treatment-centre deaths unobserved for 28 days** (last 408 on 8 September, then growing at +21/day) | **+0.14 d** |
| Zero identified retrospective death movement for a **seventh** consecutive week | **+0.05 d** |
| Shared middle: laboratory throughput **−6.1 %** at positivity **+4.38 points** — a narrowing specimen net | **+0.07 d** |
| Bunia strike (2 Oct); Tshopo response gaps publicly listed after Dr Kingombe's death (28 Sep) | **+0.03 d** |
| **Ituri body carry-over queue stopped growing: 8 → 5 → 5 → 4 → 8** (mean 6.0) against week 39's monotone 4 → 8 → 9 → 11 | **−0.10 d** |
| **North Kivu swab coverage ~96–100 %, 51/51 with no failure on 2 October, and no violent incident against burial teams recorded all week** (week 39 had the Beni cemetery attack) | **−0.07 d** |
| Shared front end: validations +17.7 %, investigation 98.95 %, point-of-entry completeness 93.9 %, NK community alerts up | **−0.08 d** |
| Ituri contact follow-up recovered to 82–85 % | **−0.03 d** |
| **Net** | **+0.32 d** |

Sum: positives 0.18+0.09+0.04+0.14+0.05+0.07+0.03 = **+0.60**; negatives −0.10−0.07−0.08−0.03 = **−0.28**. **Net +0.32 d.**

**Death median: 8.67 + 0.32 = 8.99 d.** Stretch factor m = 8.67/8.99 = **0.964405**.

**Death CDF** (F_new(t) = F_prior(0.964405 t)):
F(0)=0.01200, F(1)=0.03129, F(2)=0.06172, F(3)=0.10866, F(4)=0.16975, F(5)=0.23819, F(6)=0.30920, F(7)=0.37756, F(8)=0.44149, F(9)=0.50078, F(10)=0.55478, F(11)=0.60138, F(12)=0.64191, F(13)=0.67834, F(14)=0.71055, F(15)=0.73439, F(16)=0.75175, F(17)=0.76911, F(18)=0.78647, F(19)=0.80383, F(20)=0.82119, F(21)=0.83855, F(22)=0.85389, F(23)=0.86229, F(24)=0.87070, F(25)=0.87910, F(26)=0.88751, F(27)=0.89591, F(28)=0.90432, F(29)=0.91272, F(30)=0.91726, F(31)=0.92167, F(32)=0.92608, F(33)=0.93049, F(34)=0.93490.
*Worked example:* t = 9 → 0.964405 × 9 = 8.679645 → F_prior(8) + 0.679645 × (F_prior(9) − F_prior(8)) = 0.460 + 0.679645 × 0.060 = 0.460 + 0.040779 = **0.50078** ✓, so the median sits at **8.99 d** ✓.

* **horizon 0** = (1/7)(0.30920+0.23819+0.16975+0.10866+0.06172+0.03129+0.01200) = 0.93081/7 = **0.132973**
* cum +1 = (1/7)(0.67834+0.64191+0.60138+0.55478+0.50078+0.44149+0.37756) = 3.79624/7 = **0.542320** → raw +1 = **0.409347**
* cum +2 = (1/7)(0.82119+0.80383+0.78647+0.76911+0.75175+0.73439+0.71055) = 5.37729/7 = **0.768184** → raw +2 = **0.225864**
* cum +3 = (1/7)(0.89591+0.88751+0.87910+0.87070+0.86229+0.85389+0.83855) = 6.08795/7 = **0.869707** → raw +3 = **0.101523**
* cum +4 = (1/7)(0.93490+0.93049+0.92608+0.92167+0.91726+0.91272+0.90432) = 6.44744/7 = **0.921063** → raw +4 = **0.051356**; **beyond +4 = 0.078937**

**Lump shift (deaths): 0.046**, moved out of +1 into +2 (+0.025), +3 (+0.014), +4 (+0.007) — marginally more than last run's 0.044, because the unallocated pool has now been dark for 28 days rather than 18 and the community-death share jumped 10 points. The 1.48 deaths : cases batch ratio (§3.2) is what keeps the death shift above the case shift in relative terms.

**Deaths (DRC): w = (0.133, 0.363, 0.251, 0.116, 0.058), beyond +4 = 0.079**
(unrounded 0.132973, 0.363347, 0.250864, 0.115523, 0.058356, 0.078937; Σ = 1.000000 ✓)

### 4.3 Mapping the PMF to the reported quantities (medians)

`unreported_this_week = 1 − w0`; `late_report_+k = w_k`; `still_unreported_+k = 1 − Σ_{j≤k} w_j`; and identically `still_+4 = tail`.

**DRC cases:** 1 − 0.191573 = **0.808**; late +1 **0.427**, +2 **0.212**, +3 **0.084**, +4 **0.044**; still +1 = 1 − 0.618573 = **0.381**, +2 = 1 − 0.830706 = **0.169**, +3 = 1 − 0.914939 = **0.085**, +4 = 1 − 0.959363 = **0.041**.
*Cross-check:* 0.427 + 0.212 + 0.084 + 0.044 + 0.041 = **0.808** ✓ exactly. Still chain 0.808 − 0.427 = 0.381 ✓; 0.381 − 0.212 = 0.169 ✓; 0.169 − 0.084 = 0.085 ✓; 0.085 − 0.044 = 0.041 ✓.
*(The lump split was chosen as (0.0245, 0.0125, 0.0075) precisely so that the rounded medians satisfy the identity exactly rather than to within rounding.)*

**DRC deaths:** 1 − 0.132973 = **0.867**; late +1 **0.363**, +2 **0.251**, +3 **0.116**, +4 **0.058**; still +1 = 1 − 0.496320 = **0.504**, +2 = 1 − 0.747184 = **0.253**, +3 = 1 − 0.862707 = **0.137**, +4 = 1 − 0.921063 = **0.079**.
*Cross-check:* 0.363 + 0.251 + 0.116 + 0.058 + 0.079 = **0.867** ✓ exactly. Still chain 0.867 → 0.504 → 0.253 → 0.137 → 0.079 ✓.

### 4.4 Interval construction and the dependence assumed

Two latent factors, assumed independent of each other.

**Factor S — pipeline speed.** Five internally coherent scenarios, each a valid PMF summing to 1, placed at the 5th/25th/50th/75th/95th percentiles. Each is the **same 7/7 window construction applied to the base CDF stretched by r = 6.99/M (cases) or 8.99/M (deaths)**, with the survival function continued beyond the last anchor at the base's measured tail decay (cases: S(34)/S(28) = 0.03113/0.05142 over 6 days ⇒ 8.03 %/day; deaths: 0.06510/0.09568 ⇒ 6.42 %/day), and the same lump shift applied. The spread is set by the range of onset→report medians the in-repo evidence permits: Uganda's single measured 6-day interval at the fast end; the outbreak-origin back-calculation (16 d to alert, 25 d to laboratory confirmation) and the 33-day weekly-report backfill at the slow end. **It is widened slightly on last run** because two of the seven horizon-0 reporting days are unobserved this week.

| Scenario (cases) | median delay | w0 | w+1 | w+2 | w+3 | w+4 | tail |
|---|---|---|---|---|---|---|---|
| fast (5th) | 4.5 d | 0.316 | 0.459 | 0.141 | 0.051 | 0.022 | 0.010 |
| fast-50 (25th) | ≈ 5.6 d | 0.244 | 0.448 | 0.172 | 0.064 | 0.030 | 0.021 |
| **median** | **6.99 d** | **0.192** | **0.427** | **0.212** | **0.084** | **0.044** | **0.041** |
| slow-50 (75th) | ≈ 8.6 d | 0.151 | 0.375 | 0.242 | 0.104 | 0.054 | 0.062 |
| slow (95th) | 10.8 d | 0.110 | 0.300 | 0.285 | 0.129 | 0.065 | 0.111 |

| Scenario (deaths) | median delay | w0 | w+1 | w+2 | w+3 | w+4 | tail |
|---|---|---|---|---|---|---|---|
| fast (5th) | 6.0 d | 0.227 | 0.442 | 0.191 | 0.074 | 0.036 | 0.030 |
| fast-50 (25th) | ≈ 7.4 d | 0.174 | 0.410 | 0.219 | 0.093 | 0.045 | 0.052 |
| **median** | **8.99 d** | **0.133** | **0.363** | **0.251** | **0.116** | **0.058** | **0.079** |
| slow-50 (75th) | ≈ 10.9 d | 0.101 | 0.303 | 0.270 | 0.133 | 0.071 | 0.120 |
| slow (95th) | 13.6 d | 0.075 | 0.227 | 0.283 | 0.156 | 0.088 | 0.171 |

The 5th and 95th rows are computed in full (35 CDF evaluations each); the 25th/75th rows are the linear-in-z reading of the same ladder and are shown for interpretation only. Each row sums to 1.000 ✓. Along S, `unreported_this_week` and every `still_unreported_+k` move **together and monotonically**, which is what guarantees `still_unreported` is non-increasing in k **at every quantile column**. Along S, `late_report_+1` moves in the **opposite** direction to `late_report_+2..+4`: a slower pipeline shifts mass out of +1 into +2/+3/+4 (and a much faster pipeline shifts it into w0, so `late_+1` peaks at intermediate speed — hence its strongly left-skewed band).

**Factor L — lump timing.** The timing of a retrospective reconciliation event (the 22 July event alone moved +272 cases / +174 deaths in one step; the lump is 76 days overdue and the unallocated Ituri pool is dark). L shifts δ of mass between +1 and (+2, +3, +4) in proportions (0.55, 0.30, 0.15), **leaving w0 and the tail unchanged**, with δ = ±0.065 for cases and ±0.070 for deaths at its 12.5th/87.5th points (probability 0.25 / 0.50 / 0.25 on L−/L0/L+). So σ_L = 0.065 × √0.5 = **0.04596** (cases) and 0.070 × √0.5 = **0.04950** (deaths). Because L leaves w0 and the tail untouched, it does **not** affect `unreported_this_week` or `still_unreported_+4`; it widens `still_unreported_+1/+2/+3` (by δ, 0.45δ, 0.15δ) and all four `late_report` rows (by δ, 0.55δ, 0.30δ, 0.15δ).

**Assembly.** For every quantity Q and quantile z:
> **Q(z) = median + D_S(z) + z·σ_L(Q)**, where D_S(z) = (q05_S − median)·(|z|/1.645) for z < 0 and (q95_S − median)·(z/1.645) for z > 0.

This keeps the genuine **asymmetry** of the S ladder (the fast and slow tails are not equidistant from the median) and adds L's **symmetric** widening on top. σ_L = 0 for `unreported_this_week` and `still_unreported_+4`. z values used: ±1.6449, ±1.2816, ±1.0364, ±0.8416, ±0.6745, ±0.5244, ±0.3853, ±0.2533, ±0.1257, giving |z|/1.645 = 1.0000, 0.77909, 0.63003, 0.51161, 0.41003, 0.31879, 0.23422, 0.15398, 0.07642.

*Worked example (cases `unreported_this_week`, lo50 = 25th percentile):* q05_S = 1 − 0.31641 = 0.68359, median 0.808427, so D_S = −0.124837 at |z|/1.645 = 1; at the 25th percentile |z|/1.645 = 0.41003 ⇒ D_S = −0.051188; σ_L = 0 ⇒ Q = 0.808427 − 0.051188 = 0.757239 → **0.757** ✓ (CSV row 2, column `lo50`).
*Worked example (deaths `late_report_+1`, hi50 = 75th percentile):* median 0.36335, q95_S (the **fast** scenario, since late_+1 falls as the pipeline slows) = 0.44210 ⇒ D_S at 0.41003 = +0.032290; σ_L term = +0.6745 × 0.04950 = +0.033388 ⇒ Q = 0.429028 → **0.429** ✓.

**Stated dependence.** Within a metric, `unreported_this_week` and all `still_unreported` rows are perfectly rank-correlated through S; `late_+1` is negatively rank-correlated with them through S and positively through L; `late_+2..+4` are positively correlated with the `still` rows through S. The `late_report` rows are therefore **marginals of the joint, not a single scenario read**, which is why the additive identity holds exactly at the median and only approximately across the other quantile columns. The two metrics are assumed strongly but not perfectly dependent; each metric's nine rows are internally coherent.

---

## 5. Implied counts (context only, not the deliverable)

Because horizon 0 now spans all seven reporting days, the same weight vectors serve for the count exercise. With a geometric occurrence-week trajectory E_v = E_40·g^(v−40), the report-date increment in week 40 equals E_40·Σ_k w_k g^(−k). With **g > 1** (the week is growing) the observed increment contains *less* inflow from earlier, smaller cohorts, so Σ w_k g^(−k) < 1.

* **Cases.** Projected week-40 report-date increment ≈ **449** (§2.3), growth on week 39 = 449/383 = **1.172**. Σ w_k g^(−k) = 0.1916 + 0.4270/g + 0.2121/g² + 0.0842/g³ + 0.0444/g⁴ = **1.0289** at g = 0.95, **0.9593** at g = 1.00, **0.8999** at g = 1.05, **0.8487** at g = 1.10. Against 449: E_40 ≈ **436** (g = 0.95), **468** (1.00), **499** (1.05), **529** (1.10). So the eventually-reported week-40 case cohort **E_40 ≈ 435–530, centre ≈ 480**. In hand by 4 October ≈ 0.192 × 480 ≈ **92**; late arrivals ≈ **+1 205, +2 102, +3 40, +4 21** (Σ ≈ 368), with ≈ **20** after +4.
* **Deaths.** Projected ≈ **222**, growth 222/192 = **1.156**. Σ w_k g^(−k) = 0.1330 + 0.3634/g + 0.2509/g² + 0.1155/g³ + 0.0584/g⁴ = **1.0001** at g = 0.95, **0.9212** at g = 1.00, **0.8545** at g = 1.05. Against 222: E_40 ≈ **222**, **241**, **260**. So **E_40 ≈ 220–260, centre ≈ 240**. In hand ≈ 0.133 × 240 ≈ **32**; late ≈ **+1 87, +2 60, +3 28, +4 14** (Σ ≈ 189), with ≈ **19** after +4.
* **Coherence check.** The implied cohort ratio 240/480 = **50.0 %** sits close to the reported cumulative case fatality 4 080/8 442 = **48.3 %** and to the week-40 report-date ratio 222/449 = **49.4 %**. That is a marked improvement on last run's 58 % artefact, and it happens because the two lanes' g are now similar (1.172 vs 1.156) rather than divergent. **Treat all counts as order-of-magnitude; the deliverable is the fractions.** The counts also ignore inflow from occurrence weeks older than −4.

---

## 6. Calibration against the 2026-09-29 prior, and what changed

No `prior_forecasts/` mount this run; `reasoning/2026-09-29_future-underreporting.md` and `forecasts/future_underreporting/2026-09-29.csv` are used as the prior.

| | prior (week 39, anchor 26 Sep, 6/7) | this run (week 40, anchor 2 Oct, 7/7) | this run on the prior's 6/7 basis |
|---|---|---|---|
| cases `unreported_this_week` | 0.866 | **0.808** | 0.869 |
| deaths `unreported_this_week` | 0.907 | **0.867** | 0.911 |
| cases `still_+4` (geometry-free) | 0.039 | **0.041** | 0.041 |
| deaths `still_+4` (geometry-free) | 0.073 | **0.079** | 0.079 |
| case delay median | 6.86 d | **6.99 d** | — |
| death delay median | 8.67 d | **8.99 d** | — |
| deaths : cases batch ratio | 1.473 | **1.481** | — |
| lump shift, cases / deaths | 0.038 / 0.044 | **0.0445 / 0.046** | — |

**What the prior got right, now observable.**
1. **The missing Sunday is delay, not loss — confirmed a sixth time.** Sunday 27 September (+49 cases, +23 deaths) is now in the processed series (row 130) and recovered inside the +1 window, exactly as forecast.
2. **The prior's zero-batch reading held for an eleventh week**, and its warning that the beyond-+4 tail must stay non-trivial is reinforced: the **2026-08-30 AfroWHO item is still entirely absent, 37 days after its data date**.
3. **The prior's insistence that the week-39 fall was not a clean epidemiological decline is borne out.** Week 40 Mon–Fri is **+27.3 % on cases and +30.0 % on deaths** over week 39 Mon–Fri, with North Kivu overtaking Ituri on 2 October — the redistribution the prior flagged (WHO: Ituri −25.8 %, Nord-Kivu +72.7 % over 31 Aug – 20 Sep) continuing.

**What the prior got wrong or over-read, and what I changed.**
4. **The projection method.** The prior projected week 39 at **380 / 198** from a Sunday-only ratio; realised **383 / 192** — errors **−0.78 %** on cases but **+3.1 %** on deaths, because the realised Sunday death ratio (0.817) fell far below the then five-week mean (1.026). *Change:* §2.2 now projects the missing days from the **weekend (Sat+Sun) share of the week averaged over six weeks**, which is both more robust and necessary now that the anchor misses two days rather than one.
5. **The prior expected the testing widening to persist.** It reversed inside one week: throughput **−6.1 %** to 391.4 samples/day with positivity **+4.38 points** to 16.66 %, and specimens per validated suspect down from 1.170 to 0.933. *Change:* the laboratory term flipped from −0.14 d to **+0.14 d** and a new +0.12 d term was added for the rebuilding validation→sampling queue. The pairing rule adopted last run (never read a throughput move without its positivity change) did its job and is kept.
6. **The prior made the contact-follow-up collapse the largest case-lane drag (+0.18 d).** It stabilised at −1.5 points, and the **epicentre recovered** (Ituri 73–76 % → 82–85 %) while **North Kivu became the weakest province**. *Change:* the contacts term fell to **+0.06 d** and is now justified by *where* the weakness sits (the province whose share of confirmations is rising) rather than by the national level.
7. **The prior rested the front-end acceleration on the 24-h verification jump to 96.2 %.** That held on four of five days (ex-30-Sep 99.03 %) but was broken by a single unexplained 57.9 % day. *Change:* the verification term is split — a small negative for the four good days and a separate **+0.05 d** for the one-day 1 132-alert backlog — instead of being carried as one number.
8. **The prior recorded two consecutive on-time weekly WHO deliveries and used that to hold the lump shift down.** This week there is **no AfroWHO item for data as of 27 September**. *Change:* the lump shift rose (cases 0.038 → 0.0445; deaths 0.044 → 0.046) and the beyond-+4 tails rose with the medians (cases 0.039 → 0.041; deaths 0.073 → 0.079).
9. **The prior called the death lane "the one that has deteriorated" and expected the community-death share to be the thing to watch.** It was right, and the deterioration continued: the share jumped **59.2 % → 69.2 %** and the pool blackout went 18 → 28 days, so the death median lengthened again, 8.67 → **8.99 d**. The two genuinely improving death signals (the Ituri carry-over queue stopped growing; North Kivu swabbed 51 of 51 with no violent incident all week) are what kept the net to +0.32 d rather than more.
10. **Convention.** As set out in §0, horizon 0 is now measured against `current_week_ending` rather than against the anchor. This is the single largest change in the published numbers and it is a definitional correction, not a finding.

---

## 7. Uncertainties

* **The headline level still depends on anchor geometry — but now only through the two projected days, not through the window definition.** Under the corrected convention the week-to-week comparison is clean (7/7: 0.804 → 0.808 cases, 0.860 → 0.867 deaths). The residual geometric risk is that Saturday 3 and Sunday 4 October are **forecast, not observed**; if the weekend share of week 40 lands at the week-39 extreme (33.2 % of cases) rather than the six-week mean (27.3 %), the §5 counts move ~8 % but the fractions do not — the fractions depend on the delay CDF, not on the realised weekend split. **`still_unreported_+4` remains the geometry-free quantity.**
* **No empirical delay distribution exists anywhere in the repo.** The 6.99-day case median and 8.99-day death median are inferred from pipeline stages plus Uganda's single measured 6-day interval and the outbreak-origin back-calculation. Onset dates were missing for **20.9 %** of DRC confirmed cases at the last published count (3 August) and no later update exists. Nothing lets me test the uniform-onset-within-week assumption; if onsets skew late in the week, w0 falls and `unreported_this_week` rises.
* **The week's two strongest stage signals point in opposite directions, and one week cannot discriminate.** A wider front end (alerts +14.0 %, validations +17.7 %, investigation 98.95 %, point-of-entry completeness 93.9 %) says more people are entering the pipeline sooner. A narrowing laboratory stage (throughput −6.1 % at positivity +4.38 points, specimens per validated suspect 1.17 → 0.93) says the bottleneck moved downstream, where it costs time directly. The net is +0.13 d on the case median — nearly a wash — and the 90 % band (cases 0.684–0.890 on `unreported`, 0.010–0.111 on the +4 residual) is what carries the disagreement.
* **A front end that widens while the laboratory narrows is exactly the configuration that produces a queue.** If the specimens-per-suspect ratio stays below 1.0 for another week, the case median should be revised up further; if it rebounds, this week's +0.26 d of laboratory terms was noise. This is the single most important thing to re-measure next run.
* **The 30 September verification collapse is unexplained.** 1 132 alerts unverified within 24 hours on one day, with ≥96.9 % on the four surrounding days and no stated cause. If it was a transmission failure, it costs no real delay and the case median is ~0.05 d too long; if operational, it is correctly priced.
* **The lump is 76 days overdue and the visible pool has been dark for 28 days.** Ituri's unallocated treatment-centre deaths were last published at **408 on 8 September** while growing at +21/day, and **no value exists for 9 September – 2 October anywhere in the repo**. If a lump lands in the +1 window, `late_+1` could be 0.05–0.10 larger and `late_+3/+4` correspondingly smaller, **without changing `unreported_this_week` or `still_+4`** — which is precisely the L factor in §4.4 and why the `late` bands are wider than an S-only read would give.
* **A 37-day-absent weekly report and a confirmed 33-day backfill set the floor on the beyond-+4 tail.** No AfroWHO item dated 2026-08-30 exists at all, the 2026-08-09 item arrived around 11 September, and the 2026-09-27 item has not arrived. That is why the case tail is held at 0.041 and the death tail at 0.079 rather than being squeezed toward zero.
* **The death lane's further lengthening rests on a mixed set of signals.** The +10.1-point community-share jump is large, real and the dominant term; the 28-day pool blackout is the second. Against them, the Ituri carry-over queue flattened and North Kivu swabbed 51 of 51 with no violent incident. **+0.32 d is the least robust number in this file**, and a reversal of the community share next week would undo most of it.
* **Industrial action is a live and widening mechanism.** A strike in **Bunia**, the provincial capital, cut Ituri ring opening to 53.8 % on 2 October; AP reports **repeated strikes over delayed or missing payments** nationally; **Damas has no recorded resumption** since 13 September. None of these is quantified as a delay, so each is entered as a small term.
* **An input-side shock arrived on the cohort week's first day.** US CDC technical support to PEPFAR ended **30 September 2026** with a reported effect on laboratory capacity that the source does not quantify. It is consistent with the observed throughput fall but cannot be shown to have caused it; it is priced at only +0.04 d for that reason.
* **Geography: the frontier held, but two provinces remain structurally invisible.** No new health zone for a second consecutive week (63/167 held every day) is a genuine improvement. But **South Kivu transmits no alert data at all**, and North Kivu's point-of-entry completeness fell to 81.0 % just as it became the leading province for confirmations. Occurrences in zones with no channel enter the national count only as reporting matures, possibly after +4.
* **Confounders act in both directions.** A 26-laboratory network with >4 700 samples/day of headroom, 99 % ex-outlier verification and rising traveller screening will simultaneously **accelerate catch-up and surface older backlog**, so late reports at +1/+2 will mix true week-40 cases with pre-week-40 cases; the fractions here are conditional on occurrence week and would be biased *low* on `late_+1` if a large share of the +1 inflow belongs to earlier weeks.
* **Scraper integrity is good this run.** Every value 27 September – 2 October matches the sitrep narratives; all five week-40 days' provincial confirmations sum exactly to the national figure; all six days' community + CTE deaths reconcile exactly; provincial laboratory positives equal national confirmations on all five days. The residual issues are blank suspected-case columns and the N°141 date-labelling inconsistency (§1, note 4).
* **Distinct from permanent undercount.** `still_unreported_+4` (cases **0.041**, deaths **0.079**) is the share of the **eventually-reported** cohort arriving *after* four weeks — very late reports, **not** never-reported cases. The detection-multiplier material (Africa CDC "three times", WHO "two to four times") belongs to the separate underreporting task and is **not** used to set any number in this file.

---

## 8. Self-check

* Every fraction in `forecasts/future_underreporting/2026-10-06.csv` lies strictly in (0, 1); no 0.000 or 1.000 appears.
* **18 rows + header**; 9 rows per metric (1 + 4 + 4); `country` = `DRC` on every row; header matches the specification exactly, in the order `lo90,lo80,lo70,lo60,lo50,lo40,lo30,lo20,lo10,median,hi10,hi20,hi30,hi40,hi50,hi60,hi70,hi80,hi90`.
* `horizon` = `0` on every `unreported_this_week` row and `+1`..`+4` on every other row; `horizon_week_ending` = 2026-10-04 at horizon 0 and 2026-10-11 / 2026-10-18 / 2026-10-25 / 2026-11-01 at +1..+4, matching `current_week_ending` + 7k.
* `forecast_date` = 2026-10-06, `anchor_date` = 2026-10-02, `current_week_ending` = 2026-10-04 on all 18 rows.
* **Median coherence, cases:** 0.427 + 0.212 + 0.084 + 0.044 + 0.041 = **0.808** = `unreported` ✓ exactly. Still chain 0.808 → 0.381 → 0.169 → 0.085 → 0.041, each step equal to the preceding `still` minus the corresponding `late` ✓, non-increasing ✓.
* **Median coherence, deaths:** 0.363 + 0.251 + 0.116 + 0.058 + 0.079 = **0.867** = `unreported` ✓ exactly. Still chain 0.867 → 0.504 → 0.253 → 0.137 → 0.079 ✓, non-increasing ✓.
* `still_unreported` is non-increasing in k and ≤ `unreported_this_week` **at every one of the 19 quantile columns** for both metrics — verified column by column; e.g. cases lo90 0.684 > 0.149 > 0.049 > 0.021 > 0.010; cases hi90 0.890 > 0.665 > 0.339 > 0.188 > 0.111; deaths lo90 0.773 > 0.250 > 0.103 > 0.053 > 0.030; deaths hi90 0.925 > 0.779 > 0.452 > 0.271 > 0.171. This holds by construction because those bands are read off internally coherent S scenarios with only monotone, k-decreasing L widening applied.
* Ordering `lo90 ≤ lo80 ≤ … ≤ lo10 ≤ median ≤ hi10 ≤ … ≤ hi90` holds on all 18 rows — verified row by row; every row is strictly ascending.
* Every figure above traces to a file read in this run and listed in §1; every current-outbreak quantity (increments, Sunday and weekend shares, alert and validation volumes, sample counts and positivity, contact-follow-up rates, burial and swab counts, point-of-entry completeness, report-history dates, laboratory-network size) is quoted with its source file and, where the file is a single long line, the line number.
* All arithmetic was done by hand; **no script was written or run**.
