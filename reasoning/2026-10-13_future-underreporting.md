# Reporting-delay / backfill nowcast — 2026 Bundibugyo (BDBV) outbreak, DR Congo

**forecast_date:** 2026-10-13 (pipeline runtime contract)
**Information cutoff:** 2026-10-13T00:00:00Z. Everything below comes from files in this repository at `/home/user/Ebola-Forecast-Claude-all-data`. No web access. **Every number was computed by hand; no script was written or run.**
**current reporting week (cohort assessed):** ISO/epi **week 41 = Mon 2026-10-05 → Sun 2026-10-11**, so `current_week_ending = 2026-10-11`.
**anchor_date:** **2026-10-10** — the latest date on or before the cutoff on which the DRC series reports cumulative confirmed cases or deaths. `anchor` = **8 978 cumulative confirmed cases / 4 336 cumulative confirmed deaths** (INSP SitRep **N°149**, reporting day 10 October 2026).
**Horizons:** +1 = 2026-10-18, +2 = 2026-10-25, +3 = 2026-11-01, +4 = 2026-11-08.
**Country:** DRC only. Uganda, France and the newly affected Kenya enter only through the separate spillover forecast.

**Week arithmetic (re-derived by hand).** Last run established that 2026-10-06 is a **Tuesday**. 2026-10-06 + 7 = **2026-10-13**, also a Tuesday, so the latest Sunday on or before `forecast_date` is **2026-10-11** and the cohort week is **Mon 2026-10-05 → Sun 2026-10-11** (epi week 41; week 40 was 28 Sep – 4 Oct). Horizon dates: 10-11 + 7 = **10-18**; +14 = **10-25**; +21 = **11-01** (October has 31 days); +28 = **11-08** ✔.

**Safety boundary.** Everything used below is population-level surveillance aggregation: daily and weekly confirmed case and death counts, alert/verification/validation/investigation/transfer volumes, numbers of samples analysed and aggregate positivity percentages, burial-alert and post-mortem-swab *counts*, contact-follow-up percentages, point-of-entry traveller and screening percentages, laboratory-network size and aggregate daily capacity, and report-publication dates. Where a repository source mixed these with operational biological, laboratory-method, specimen-handling or clinical-treatment detail, only the high-level epidemiological aggregate was taken and the operational portions were ignored. No such detail is reconstructed, restated, transformed or inferred anywhere in this file.

---

## 1. Sources actually read for this run

| File | What was used |
|---|---|
| `data/processed/DRC_numerical_data_daily.csv` | Daily national cumulative series. Rows 80–142 read. Last data row 142 = `DRC,2026-10-10,8978,4336,2356,,,945,`. **Row for 2026-10-03 is absent entirely**; rows 139 (2026-10-07) and 140 (2026-10-08) carry **blank** confirmed-case and confirmed-death cells with recovered/isolation populated. Handling in §1.1. |
| `data/processed/DRC_numerical_data_daily_metadata.json` | GitHub series now stops at **`latest_date 2026-10-06` = 8 728 / 4 205**; `insp_fallback` keyed to **2026-10-10**, SitRep **N°149**, `pdf_url .../SitRep_MVEBDB_149_10_10_2026.pdf`; `insp_gap_fallbacks` for **2026-10-09 (N°148, 8 914/4 315)**, **2026-10-08 (N°147, parser values "4"/"2")** and **2026-10-07 (N°146, parser values "4"/"2")**; `github_parser_conflicts` showing the identical "4"/"2" parser sentinel on **2026-10-01, 10-04, 10-05, 10-06** with the GitHub value retained each time; `missing_columns` = suspected cases / suspected deaths / under investigation |
| `data/spread-summaries/spread_summary.json` | **L993 DRC country record** — SitRep **N°143–N°149** national narratives for reporting days 4 → 10 October with cumulative totals, community-vs-CTE death splits and provincial confirmations; **L20852, L20873** WHO AFRO **external situation report 21 (data as of 4 October 2026)**, including the Kenya importation; **L1981** Ituri provincial record; **L900–L983 `report_history`** (INSP items through `date_report 2026-10-11`, and a new **`2026-10-04_afro_who_reports.pdf`**) |
| `data/npi-summaries/npi_summary.json` | **L863** alert → verification → validation → investigation → transfer for reporting days **4–10 October**; **L1920** national contact follow-up, same days; **L2818** Ituri safe-burial alerts, burials and swabs, same days; **L3666** provincial laboratory throughput and positivity, same days; **L14326** North Kivu burials, swabs and carried-over bodies; **L15916** North Kivu community-alert notification; **L10371** Ituri community alerts and feedback; **L7661** point-of-entry volumes and screening; **L5925** isolation occupancy; **L12020** triage/facility assessments; **L18205** assaults on decontamination and burial teams |
| `data/context-summaries/context_summary.json` | **L7796** "The epicentre itself dropped out of the national alert table in October 2026: Ituri's alert indicators are carried as not available for 8 October 2026 and the province transmitted no updated alert or contact data for 10 October 2026"; **L31404** WHO weekly alert workload for 28 Sep – 4 Oct; **L31845** investigation-vs-referral gap; **L5621** contact follow-up day by day 4–10 October; **L34410** 26 active laboratories as of 4 October with >4 700 samples/day capacity; **L8475** laboratory backlog history and the standing "improved turnaround-time data capture" priority; **L4582** harmonisation / revision / batch-reporting history (ends well before October); **L34269** Avakubi and Zunguluka points of control non-functional for insecurity on 9 and 10 October; **L8962 / L10207** admission refusals at Mambasa for lack of places on 9 and 10 October; **L30230** Ituri community-engagement completeness 11 of 28 (39.3%) on 4 October; **L2384 / L9599** IPC-kit stockouts; **L13586** bed occupancy; **L637** health-worker infections |
| `data/web_research/effectiveness_summary.json` | **L464** AP/NY1 (7 October) and Al Jazeera (11 October) contact-tracing items — read, **not used numerically** (they bear on never-reported cases); **L3582** the Damas (Djugu, Ituri) full response suspension from 13 September, **still with no recorded resumption**; L4930 Biena case-free run reset |
| `data/web_research/acceptance_summary.json` | **L452** AP/NY1 (7 October) on North Kivu families resisting reporting deaths or allowing sample collection; **L4242** Telegram (7 October) on the forced removal of the bodies of two Ebola victims from the Bunia treatment centre |
| `data/web_research/other_findings_summary.json` | **L298** detection/contact-tracing multiplier material (read, **not used numerically** — underreporting task); L627 funding items |
| `data/web_research/flexible_summary.json` | Pipeline-length corroboration only; **not used to set any number** |
| `data/processed/README_bdbv2026_mobility_data.md` + `data/raw/bdbv2026_mobility_data/` | Manifest `checked_at 2026-07-27T00:18:32Z`, **unchanged for a twelfth run**; newest layer is an April 2026 relocation matrix. Carries **no reporting-timeliness signal**; used only as background on why delay is long in border health zones. **Never used to quantify delay.** |
| `reasoning/2026-10-06_future-underreporting_v2.md`, `forecasts/future_underreporting/2026-10-06_v2.csv` (and `2026-10-06.csv`) | Prior companion (no `prior_forecasts/` mount this run). The `_v2` pair is treated as the operative prior; calibrated against in §6 and revised |

### 1.1 Data-integrity notes that matter for the arithmetic — the three series gaps, handled explicitly

The runtime contract flagged three irregularities. All three were verified and all three are **ingest artefacts, not surveillance outages**, and none of them loses information for the weekly arithmetic.

1. **2026-10-03 (Saturday) has no row at all**, and `report_history` contains no INSP artefact for that data date (it runs `2026-10-01_n141_INSP_report.pdf` → `2026-10-04_INSP_report.pdf`). The flow is nevertheless captured, because 2026-10-04 carries a *cumulative*: 8 603 / 4 148. The day's increments are recoverable by subtraction once the 4 October day-increment is known (§2.3).
2. **2026-10-07 and 2026-10-08 carry blank confirmed-case and confirmed-death cells.** Cause: the GitHub series stops at **2026-10-06**, and for those two days the only other source was the INSP parser, which returned the sentinel values **"4" cases / "2" deaths**. The metadata shows the *same* sentinel on 2026-10-01, 10-04, 10-05 and 10-06, where the GitHub value was retained instead (`github_parser_conflicts`, `resolution: github_retained`); with no GitHub value for 10-07/10-08 the pipeline left the cells blank rather than ingest the sentinel. The recovered-cases and isolation columns for those days *are* populated (2 292/980 and 2 320/950), so the sitreps exist (N°146 and N°147) and were partially parsed.
3. **The missing values are recoverable exactly and were cross-checked two ways.** The SitRep narratives at `spread_summary.json` L993 give **59 new confirmed cases and 37 confirmed deaths on 7 October** and **58 and 33 on 8 October**, and state "**The country reaches 8,845 cumulative confirmed cases**" at 8 October. Reconstructing: 8 728 + 59 = **8 787** (7 Oct); 8 787 + 58 = **8 845** (8 Oct, matching the narrative to the unit); 8 845 + 69 = **8 914** = the 2026-10-09 row in the series ✔. Deaths: 4 205 + 37 = 4 242; + 33 = 4 275; + 40 = **4 315** = the 10-09 row ✔. **Independent check:** the provincial laboratory lines (`npi_summary.json` L3666) give daily positives of 62, 63, 59, 58, 69, 64 on 5–10 October, which sum to **375** = 8 978 − 8 603, and match the narrative day by day. The three gaps therefore change nothing in §2–§4.
4. **`anchor_date` is unaffected.** The blank rows report neither cases nor deaths, so the latest date reporting either is **2026-10-10** (8 978 / 4 336), which matches `insp_fallback.date` in the metadata and the N°149 PDF name.
5. **The series is still never restated.** Rows 123–142 are strictly increasing on both metrics; no prior-day or prior-week value is revised anywhere in the cumulative layer. This is why §3.4 lists the absence of a revision history as a limitation rather than a measurement.
6. **One external labelling disagreement, recorded not resolved.** Al Jazeera (11 October, `effectiveness_summary.json` L464) reports "as of 4 October" a contact follow-up of 23 741 of 29 535 (80.4%). Those are exactly INSP's **5 October** figures (`npi_summary.json` L1920; `context_summary.json` L5621). The DRC series and INSP day labels are taken as the reference; the one-day mismatch is noted here.
7. **Scraper integrity is otherwise good.** Provincial confirmations sum exactly to the national figure on every day of the cohort week, provincial laboratory positives equal national confirmations on every day, and community + CTE deaths reconcile exactly on every day (§2.3).

---

## 2. Truncation evidence

### 2.1 The anchor covers 6 of the cohort week's 7 days — one day better than last run

The anchor is **Saturday 10 October**, so only **Sunday 11 October** has to be projected. The measured basis is the **Mon–Sat share of the completed week**, computed by hand from the processed series for the six completed weeks 34–39 (week 40 cannot be used because its Sunday cannot be separated — the 3 October row is missing, §1.1):

| Epi week | Dates | Week cases | Sunday cases | Mon–Sat cases | Mon–Sat share | Week deaths | Sunday deaths | Mon–Sat deaths | Mon–Sat share |
|---|---|---|---|---|---|---|---|---|---|
| 34 | 17–23 Aug | 563 | 5584−5514 = **70** | 493 | 493/563 = **87.567 %** | 302 | 2680−2642 = **38** | 264 | 264/302 = **87.417 %** |
| 35 | 24–30 Aug | 516 | 6100−6041 = **59** | 457 | 457/516 = **88.566 %** | 270 | 2950−2911 = **39** | 231 | 231/270 = **85.556 %** |
| 36 | 31 Aug–6 Sep | 586 | 6686−6604 = **82** | 504 | 504/586 = **86.007 %** | 276 | 3226−3175 = **51** | 225 | 225/276 = **81.522 %** |
| 37 | 7–13 Sep | 572 | 7258−7200 = **58** | 514 | 514/572 = **89.860 %** | 284 | 3510−3475 = **35** | 249 | 249/284 = **87.676 %** |
| 38 | 14–20 Sep | 475 | 7733−7672 = **61** | 414 | 414/475 = **87.158 %** | 222 | 3732−3699 = **33** | 189 | 189/222 = **85.135 %** |
| 39 | 21–27 Sep | 383 | 8116−8067 = **49** | 334 | 334/383 = **87.206 %** | 192 | 3924−3901 = **23** | 169 | 169/192 = **88.021 %** |

Means: cases (87.567+88.566+86.007+89.860+87.158+87.206)/6 = 526.364/6 = **87.727 %**; deaths (87.417+85.556+81.522+87.676+85.135+88.021)/6 = 515.327/6 = **85.888 %**.

**So the anchor holds ≈ 87.7 % of the cohort week's report-date case flow and ≈ 85.9 % of its death flow**, against **72.7 % / 70.2 %** last run (a Friday anchor). The *observed* layer is about **15 points less right-truncated than last run**, and only one day has to be projected rather than two. This is the single biggest change in the quality of the input and is the reason the intervals are narrowed this run (§4.4).

Independent cross-check of the projection, by Sunday ratio to the preceding six-day mean: cases 0.852, 0.775, 0.976, 0.677, 0.884, 0.880 → mean **0.841**; deaths 0.864, 1.013, 1.360, 0.843, 1.048, 0.817 → mean **0.991**. Applied to week 41: 0.841 × (375/6) = 0.841 × 62.5 = **52.6 cases**; 0.991 × (188/6) = 0.991 × 31.33 = **31.0 deaths** — the same answers the share method gives (§2.4). Two independent routes agree.

### 2.2 Week 40 closed, and the prior cohort's realised fill-in

Week 39 ended at 8 116 / 3 924 (27 Sep). Week 40 ended at **8 603 / 4 148** (4 Oct). So **week 40 = 487 cases / 224 deaths**, against the prior run's projection of **449 / 222** — errors of **−7.8 %** on cases and **−0.9 %** on deaths.

Decomposing week 40: Mon–Fri was 326 cases / 156 deaths (observed at last run's anchor). The 4 October narrative (N°143) records **59 new confirmed cases, of which 23 community deaths confirmed by post-mortem swab, plus 11 CTE deaths = 34 confirmed deaths of the day**. Therefore

* **Saturday 3 October = 487 − 326 − 59 = +102 cases** and **224 − 156 − 34 = +34 deaths**.

**+102 is the largest single-day case increment anywhere in the series since mid-August** (next largest in the read range: +99 on 9 Sep, +96 on 29 Aug). Against week 40's Mon–Fri mean of 326/5 = 65.2/day it is an excess of roughly **+37 cases ≈ 7.6 % of the week's 487**. The deaths on the same day (34) sit right on the Mon–Fri mean of 31.2, so the lump is **case-only**. No INSP artefact for 3 October exists anywhere in the repo, so the event cannot be characterised further — it is recorded here as the first lump-like signal in eleven weeks, and it arrived **inside** the occurrence week rather than as a later revision.

### 2.3 Week-41 day-by-day increments (the cohort week, 6 of 7 days observed)

SitReps N°144–N°149 (`spread_summary.json` L993), cross-checked against the series and against the laboratory lines:

| Reporting day | Cum. cases | Δ cases | Cum. deaths | Δ deaths | Community / CTE deaths | Provincial confirmations |
|---|---|---|---|---|---|---|
| Mon 5 Oct (N°144) | 8 665 | +62 | 4 178 | +30 | 20 / 10 | Ituri 30, NK 26, HU 5, Tshopo 1 |
| Tue 6 Oct (N°145) | 8 728 | +63 | 4 205 | +27 | 17 / 10 | Ituri 33, NK 30 |
| Wed 7 Oct (N°146) | **8 787** (reconstructed) | +59 | **4 242** | +37 | 26 / 11 | Ituri 29, NK 26, HU 4 |
| Thu 8 Oct (N°147) | **8 845** (stated in narrative) | +58 | **4 275** | +33 | 14 / 19 | NK 30, Ituri 20, Tshopo 4, HU 3, BU 1 |
| Fri 9 Oct (N°148) | 8 914 | +69 | 4 315 | +40 | 30 / 10 | Ituri 47, NK 17, Tshopo 2, BU 2, HU 1 |
| Sat 10 Oct (N°149) | 8 978 | +64 | 4 336 | +21 | 13 / 8 | Ituri 30, NK 25, HU 7, Tshopo 2 |

Sums: 62+63+59+58+69+64 = **375** = 8 978 − 8 603 ✓. 30+27+37+33+40+21 = **188** = 4 336 − 4 148 ✓. Community + CTE reconciles every day (20+10=30, 17+10=27, 26+11=37, 14+19=33, 30+10=40, 13+8=21 ✓; community 120, CTE 68, 120+68 = 188 ✓). Provincial confirmations sum exactly to the national daily figure on **all six days** (30+26+5+1=62 ✓; 33+30=63 ✓; 29+26+4=59 ✓; 30+20+4+3+1=58 ✓; 47+17+2+2+1=69 ✓; 30+25+7+2=64 ✓).

**Level.** Week-41 Mon–Fri = 62+63+59+58+69 = **311 cases** against week 40's 326 (**−4.6 %**); deaths 30+27+37+33+40 = **167** against 156 (**+7.1 %**). Mon–Sat 375 cases / 188 deaths.

### 2.4 Projection of the cohort week

Cases: 375 / 0.87727 = **427.5 ≈ 427–428**. (Check: 0.87727 × 427 = 374.60; × 428 = 375.47.)
Deaths: 188 / 0.85888 = **218.9 ≈ 219**. (Check: 0.85888 × 219 = 188.09.)
Implied Sunday-11-October tail ≈ **52–53 cases / 31 deaths**, matching the Sunday-ratio cross-check in §2.1.

So on report date the epidemic is **turning down in cases and flat in deaths**: 427.5 / 487 = **0.878 (−12.2 %)** and 218.9 / 224 = **0.977 (−2.3 %)**. This bears on the implied counts in §5, not on the fractions.

*Calibration of the projection method, six observations in.* Cases: −2.4 %, +2.8 %, −0.8 %, −0.8 %, **−7.8 %** → mean −1.8 %. Deaths: −6.2 %, +3.5 %, −0.5 %, +3.1 %, **−0.9 %** → mean −0.2 %. The large week-40 case miss came from a two-day projection *plus* the exceptional Saturday of §2.2; this run's one-day projection on a six-week share with a tight spread (86.0–89.9 % for cases) is materially better conditioned.

### 2.5 Named week-41 items still missing or unreconciled

* **The epicentre dropped out of the national alert table on two of six days.** `context_summary.json` L7796: "Ituri's alert indicators are carried as not available for 8 October 2026 and the province transmitted no updated alert or contact data for 10 October 2026, so the national alert and contact-follow-up figures of those two days exclude the province holding about three-quarters of the cumulative confirmed cases." INSP's 10 October line names the four reporting provinces explicitly (North Kivu, Haut-Uélé, Bas-Uélé, Tshopo) with "Ituri and Sud-Ubangi not having transmitted updated data". Alert volume on those two days is roughly half the full-coverage days (1 722 and 1 713 against 3 035–3 197). **Crucially, Ituri's laboratory line did transmit on both days** (139 samples/20 positives on 8 Oct; 198/30 on 10 Oct), so the outage is in the **alert/contact** channel, not the confirmation channel.
* **The weekly WHO layer resumed, and quickly.** `report_history` now contains **`2026-10-04_afro_who_reports.pdf`**, positioned between the `date_report 2026-10-06` and `2026-10-07` INSP ingests — i.e. **WHO AFRO external situation report 21 (data as of 4 October 2026) entered the repository about two to three days after its data date**. Last run's reading that "the weekly layer has stalled completely" is therefore **partly falsified** (§6).
* **But report 20 (data as of 27 September) is still entirely absent**, 16 days after its data date, as is the **2026-08-30 item, now 44 days after its data date**, while the 2026-08-09 item is a confirmed **33-day** backfill. The weekly lane delivers the current week fast and silently drops individual weeks.
* **The daily INSP lane is back to D+1 ingest.** `report_history` runs unbroken `date_report` 2026-10-05 → **2026-10-11** (file `2026-10-10_INSP_report.pdf`). The anchor is at **D−3** against **D−4** last run.
* **But the numeric pipeline itself is now the fragile layer**: the GitHub series stopped at 2026-10-06, the parser emits a "4"/"2" sentinel, and two cohort-week rows are blank as a result (§1.1).
* **Referral is the binding cascade failure and it worsened.** Transfers of investigated suspects fell to **1 267 of 2 551 = 49.7 %** (§3.3) and, on 4 October, to 43.8 %. Validated live alerts at Ituri's crossings were **refused admission at Mambasa for lack of places on 9 and 10 October**, leaving a 0.0 % transfer rate on 9 October and 20.0 % on 10 October (`context_summary.json` L8962, L10207).
* **Insecurity closed two more Ituri crossings.** "Avakubi and Zunguluka points of control of Ituri are non-functional because of insecurity" on both **9 and 10 October** (L34269); the North Kivu **Butuhe** crossing has not functioned since the 26 September security incident; the decontamination team was assaulted at CS Boikeni (NK) on **7 October** and the safe-burial team at Bundji (NK) on **9 October** (`npi_summary.json` L18205).
* **A full response stoppage now spans five cohort weeks.** Radio Okapi (`effectiveness_summary.json` L3582): doctors, nurses, hygienists and community health workers in **Damas health zone (Djugu, Ituri)** suspended Ebola response activities from **13 September**, resumption made conditional. **No resumption is recorded anywhere in the repo.**
* **Bodies are queuing in North Kivu, the growing pole.** Carried-over burial alerts: 42 (4 Oct) → 51 (8 Oct) → 37 (9 Oct) → **48 (10 Oct)**, with burial coverage **64.9 % on 9 October and 52.5 % on 10 October** against 100 % on 2 October in week 40 (`npi_summary.json` L14326).
* **No retrospective reallocation anywhere in October.** A full-text search of `context_summary.json`, `npi_summary.json` and `spread_summary.json` for an October-dated harmonisation, reclassification, retrospective-consolidation or batch event returns **nothing** (§3.2). The last such events were 16 June, the period to 5 July and **22 July**.
* **The epidemic curve's documentation is now ten weeks stale.** The last published figure remains that of 3 August: 3 066 confirmed cases with vital status and date of symptom onset against a cumulative of 3 874 → **onset-date coverage 79.1 %**, with "the most recent week of its symptom-onset curve again being shaded as potentially incomplete" (`context_summary.json` L4582).
* **South Kivu continues to appear in no case table**; Sud-Ubangi did not transmit alert data on 10 October; four provinces still transmit no point-of-entry data.

---

## 3. Arithmetic — how big and how fast is the delayed stream?

### 3.1 Weekly report-date increments (weeks end Sunday)

| Epi week | Dates | Cum. cases at week end | Δ cases | Cum. deaths | Δ deaths |
|---|---|---|---|---|---|
| 34 | 17–23 Aug | 5 584 | 563 | 2 680 | 302 |
| 35 | 24–30 Aug | 6 100 | 516 | 2 950 | 270 |
| 36 | 31 Aug–6 Sep | 6 686 | 586 | 3 226 | 276 |
| 37 | 7–13 Sep | 7 258 | 572 | 3 510 | 284 |
| 38 | 14–20 Sep | 7 733 | 475 | 3 732 | 222 |
| 39 | 21–27 Sep | 8 116 | 383 | 3 924 | 192 |
| 40 | 28 Sep–4 Oct | **8 603 (complete — closed this run)** | **487** | **4 148** | **224** |
| **41** | **5–11 Oct** | **8 978 (as of Sat 10 Oct)** | **375 in 6 of 7 days** | **4 336** | **188 in 6 of 7 days** |

### 3.2 Batch / retrospective component: a twelfth consecutive week with essentially none

No October-dated retrospective case or death reallocation appears anywhere in the repository (§2.5). Updated weeks 30–41 identified batch share (numerators unchanged from the prior; denominators extended with the now-complete week 40 = 487/224 and week 41's observed 375/188):

cases (272 − 4 + 0 − 1 + 2 + 0 + 0 + 0 + 0 + 0 + 0 + 0) / (839+540+579+640+563+516+586+572+475+383+487+375)
= **269 / 6 555 = 4.104 %**
(denominator: 839+540 = 1 379; +579 = 1 958; +640 = 2 598; +563 = 3 161; +516 = 3 677; +586 = 4 263; +572 = 4 835; +475 = 5 310; +383 = 5 693; +487 = 6 180; +375 = 6 555)

deaths (174 + 31 − 2 + 3 + 0 + 0 + 0 + 0 + 0 + 0 + 0 + 0) / (470+270+304+367+302+270+276+284+222+192+224+188)
= **206 / 3 369 = 6.115 %**
(denominator: 470+270 = 740; +304 = 1 044; +367 = 1 411; +302 = 1 713; +270 = 1 983; +276 = 2 259; +284 = 2 543; +222 = 2 765; +192 = 2 957; +224 = 3 181; +188 = 3 369)

**Ratio deaths : cases = 6.115 / 4.104 = 1.490** (1.481, 1.473, 1.471, 1.459 on the four preceding runs). Deaths still backfill about **1.49×** as much as cases, and the ratio has now risen for five consecutive runs — the stable anchor for keeping more of the death mass at +2/+3/+4.

**The harmonisation lump is now twelve weeks overdue.** 22 July + 79 days = 9 October, inside the cohort week, and nothing has landed. The one lump-like event of the inter-run period is Saturday 3 October's **+102 cases** (§2.2) — a *within-week* surge, not a revision of an earlier week.

### 3.3 Onset → national-report lag, stage by stage, for week 41

**Front end (`npi_summary.json` L863).**

| Reporting day | Alerts | Verified | Validated as suspected | Investigated | Transferred |
|---|---|---|---|---|---|
| 5 Oct | 3 093 | 3 093 (**100 %**) | 498 (16.1 %) | 498 (100 %) | 268 |
| 6 Oct (six provinces) | 3 035 | 3 035 (**100 %**) | 494 (16.3 %) | 494 (100 %) | 256 (51.8 %) |
| 7 Oct (six provinces) | 3 197 | 3 197 (**100 %**) | 506 (15.8 %) | 506 (100 %) | 267 (52.8 %) |
| 8 Oct (**four provinces, Ituri n/a**) | 1 722 | 1 722 (**100 %**) | 270 (15.6 %) | 270 (100 %) | 114 (42.2 %) |
| 9 Oct (five provinces) | 3 149 | 3 059 (**97.1 %**) | 473 (15.5 %) | 473 (100 %) | 219 (46.3 %) |
| 10 Oct (**four provinces, Ituri n/a**) | 1 713 | 1 713 (**97.6 %** as printed) | 310 (18.5 %) | 310 (100 %) | 143 (46.1 %) |

* **Alert volume** = 3 093+3 035+3 197+1 722+3 149+1 713 = **15 909 over six days = 2 651.5/day**. Week-40 Mon–Sat, from WHO's weekly total less the 4 October day, = 17 005 − 1 991 = **15 014 = 2 502.3/day** → **+6.0 %**. On the three full-coverage days alone the run-rate is ≈ 3 108/day.
* **Verification: pooled 3 093+3 035+3 197+1 722+3 059+1 713 = 15 819 of 15 909 = 99.43 %**, against WHO's **92.5 %** for 28 September – 4 October (`context_summary.json` L31404, which also records the previous week at 96.4 %). **This is the largest clean improvement of the week**, and it holds on the three days with full provincial coverage (100 % on 5, 6 and 7 October). *(Note: the 10 October line prints both "all 1 713 alerts were verified" and "97.6 %"; the internal inconsistency is recorded and the count, not the percentage, is used.)*
* **Validated as suspected** = 498+494+506+270+473+310 = **2 551 = 425.2/day**, against week-40 Mon–Sat 2 857 − 256 = **2 601 = 433.5/day** (**−1.9 %**); validated share of alerts 2 551/15 909 = **16.04 %** against 2 601/15 014 = 17.32 % (**−1.3 points**).
* **Investigation of validated suspects: 2 551 of 2 551 = 100 % on all six days**, against WHO's 99.2 % for week 40.
* **Transfers** = 268+256+267+114+219+143 = **1 267 of 2 551 investigated = 49.67 %**, against WHO's **52.4 %** for week 40 — **−2.7 points**, and INSP/WHO both name timely isolation and referral the principal weakness of the cascade.

**Middle (sample → result), `npi_summary.json` L3666.** All six days have provincial laboratory lines.
5 Oct: Ituri 146 → 30, NK 116 → 26, HU 25 → 5, Tshopo 14 → 1, BU 10 → 0 ⇒ **311 / 62 (19.9 %)**;
6 Oct: Ituri 221 → 33, NK 265 → 30, HU 6 → 0, Tshopo 14 → 0, BU 17 → 0 ⇒ **523 / 63 (12.0 %)**;
7 Oct: Ituri 175 → 29, NK 180 → 26, HU 24 → 4, Tshopo 10 → 0, BU 4 → 0 ⇒ **393 / 59 (15.0 %)**;
8 Oct: Ituri 139 → 20, NK 180 → 30, HU 24 → 3, Tshopo 14 → 4, BU 33 → 1 ⇒ **390 / 58 (14.9 %)**;
9 Oct: Ituri 218 → 47, NK 156 → 17, HU 13 → 1, Tshopo 11 → 2, BU 33 → 2 ⇒ **431 / 69 (16.0 %)**;
10 Oct: Ituri 198 → 30, NK 220 → 25, HU 13 → 7, Tshopo 7 → 2, BU 7 → 0 ⇒ **445 / 64 (14.3 %)**.

* Six-day totals: 311+523+393+390+431+445 = **2 493 samples**; positives 62+63+59+58+69+64 = **375** ⇒ **415.5 samples/day at 375/2 493 = 15.04 % positivity**.
* **This exactly reverses last week's signal.** Week 40 ran at 391.4 samples/day (Mon–Fri) at 16.66 % positivity, or 2 288/6 = 381.3/day at 385/2 288 = 16.83 % across its six observed days. Week 41 is **+6.2 % to +9.0 % on throughput with positivity down 1.6–1.8 points** — more specimens taken per case found, the signature of a **widening** net, under the "always pair throughput with positivity" rule adopted two runs ago.
* **Specimens per validated suspected case rose 0.933 → 0.977** (2 493/2 551 against week 40's Mon–Fri 1 957/2 098; the week-40 six-day figure is 2 288/2 601 = 0.880). The validation→sampling queue is **draining**, not re-accumulating.
* **Capacity is still not the binding constraint.** WHO (data as of 4 October, `context_summary.json` L34410) records **26 active laboratories** with a reported combined capacity of **more than 4 700 samples a day**; week-41 throughput of 415.5/day is **≈ 8.8 % of that capacity**. WHO continues to list **"improved turnaround-time data capture, specimen management and partner reporting"** among its priorities — i.e. turnaround time itself is still not captured as a metric.
* **Provincial positives equal the day's national confirmations on all six days** (62, 63, 59, 58, 69, 64). **The result → national-sitrep step therefore has no measurable lag for provinces that transmit**; the delay is entirely upstream.

**Contacts (`npi_summary.json` L1920; `context_summary.json` L5621).** 80.4 % (5 Oct, 23 741/29 535), 82.0 % (6 Oct, 26 105/31 832), 80.0 % (7 Oct, 24 717/30 891), 83.5 % (8 Oct, 24 337/29 140), 83.1 % (9 Oct, 26 170/31 476), and 81.0 % (10 Oct, 15 672/19 346 — **in the provinces that transmitted only**, Ituri excluded).
* Mean over the five comparable days = (80.4+82.0+80.0+83.5+83.1)/5 = 409.0/5 = **81.80 %**, against week 40's ≈ **79.3 %** (79.14 % Mon–Fri, 79.7 % on 4 Oct) — **+2.5 points**, still far below the 95 % threshold INSP restates daily.
* Denominator mean (5–9 Oct) = (29 535+31 832+30 891+29 140+31 476)/5 = 152 874/5 = **30 574.8**, against 31 403.8 (−2.6 %). Contacts listed per daily confirmed case = 30 574.8 / (311/5 = 62.2) = **491.6**, against week 40's 481.7 — slightly up.
* North Kivu remains the weakest province (76.0 % on 7 October), and Mutwanga (956 contacts) and Makiso-Kisangani transmitted no follow-up report on 7 October.
* The AP/NY1 (6–7 October) "23 % of expected contacts traced" figure bears on the **never-reported** question and is **not** used numerically here.

**Community alerts.** North Kivu notified 201 of 750 expected (**26.8 %**) on 6 October, 269 of 650 (**41.4 %**) on 7 October and 396 of 650 (**60.9 %**) on 10 October (`npi_summary.json` L15916) — mean of the three readings ≈ **43 %**, against week 40's ≈ 48.4 %. Ituri's community-engagement reporting completeness **improved** to **11 of 28 affected health zones (39.3 %)** on 4 October (`context_summary.json` L30230), from 8–9 of 28 (28.6–32.1 %) in week 40.

**Points of entry (`npi_summary.json` L7661).** Traveller volumes 234 857 → 265 528 → 258 907 → 251 836 → 262 474 → 247 706 → 252 382 across 4–10 October with 96–98 % screened, and reporting completeness 94.9 % on 4 October. Counterweights: four provinces transmit no PoE data at all; Butuhe (NK) has not functioned since 26 September; Avakubi and Zunguluka (Ituri) were non-functional for insecurity on 9 and 10 October.

**Death ascertainment.**
* **Community-death share of confirmed deaths fell: week 41 = 120/188 = 63.83 %**, against **131/190 = 68.95 %** across the six observed days of week 40 (and 108/156 = 69.23 % Mon–Fri). The intra-CTE share — the fastest, same-day-attributable lane — rose from 31.05 % to **36.17 %**. This is the largest single death-lane move and it is an **accelerant**, exactly reversing last run's +5.2-point deterioration.
* **Ituri post-mortem swab coverage of death alerts rose.** 5 Oct 96 alerts (6 carried over), 59 burials (61.5 %), **65 swabbed**; 6 Oct 100 (8), 78 (78.0 %), **69**; 7 Oct 106 (8), 78 (73.6 %), **74**, 22 failures; 8 Oct 99 (8), 57 (57.6 %), **62**, 32 failures (32.3 %) linked to refusals at Bambu, Mambasa, Mangala, Fataki and Mandima; 9 Oct 91 (10), 57 (62.6 %), **63**, 26 failures linked to resistance at Komanda, Nyankunde, Mongbwalu, Nia-Nia, Fataki and Mandima; 10 Oct 108 (8), 70 (64.8 %), **82**, 23 failures. Over the six days: **415 swabbed of 600 death alerts = 69.17 %**, against week 40's Mon–Fri 269/401 = 67.08 % (**+2.1 points**). **Burial coverage fell**: 399/600 = **66.50 %** against 69.33 % (**−2.8 points**). Carry-over 6, 8, 8, 8, 10, 8 (mean 8.0) against week 40's 8, 5, 5, 4, 8 (mean 6.0).
* **North Kivu is now the deteriorating death lane** (§2.5): burial coverage 64.9 % (9 Oct) and **52.5 %** (10 Oct), 36 of 87 expected bodies swabbed on 9 October and 64 of 101 on 10 October, with **48 alerts carried to the following day**, in the province WHO measures as the growing pole.
* **Deaths-sourced positives are reported same-day** in the laboratory lines (e.g. 9 Oct Ituri 25 of 47 positives from deaths, NK 5 of 17; 10 Oct Ituri 6 of 30, NK 5 of 25), and provincial positives equal national confirmations on every day — so the confirmation→publication step for deaths has no measurable lag either.
* **Pulling the other way:** a twelfth consecutive zero-batch week; the deaths:cases identified-batch ratio up again to 1.490; the forced removal of the bodies of two Ebola victims from the Bunia treatment centre (7 October, `acceptance_summary.json` L4242); AP/NY1 (7 October, L452) reporting North Kivu families resisting the reporting of deaths and the taking of samples.

**Direct measured onset→report intervals anywhere in the repo:** Uganda's last case — symptoms 15 June, entered Uganda 19 June, isolated 20 June, reported 21 June = **6 days**. Kenya's single imported case — arrived Nairobi 3 October, isolated the same day, samples taken 3 October, **laboratory confirmation reported 5 October = 2 days** (WHO report 21, `spread_summary.json` L20873). The DRC-side quantification remains the back-calculation of the outbreak's origin (transmission onset 19 April against a WHO alert on 5 May = 16 days; laboratory confirmation 14 May = 25 days). These are used only as outer brackets on the median in §4.4: both single-case intervals are urban, high-attention detections and are **not** representative of a rural Congolese occurrence week.

### 3.4 What the permitted evidence does NOT let me assess

* **No line-level onset-date data exist in the repo**, and the last published onset-date completeness figure is **3 August** (3 066 of 3 874 confirmed cases with vital status and onset date = **79.1 %**). The onset→report distributions in §4 are **inferred from pipeline stages, not measured**.
* **No test turnaround-time distribution is published.** WHO still lists "improved turnaround-time data capture" as a priority as of 4 October, i.e. the metric is not captured. The laboratory stage can be bounded only by throughput, positivity, specimens-per-suspect and the fact that provincial positives equal national confirmations same-day.
* **No revision history of past weekly increments exists.** The daily cumulative series is never restated (§1.1 note 5), so I cannot directly measure how much a given *occurrence* week's count grew after the fact. Narrative reconciliation events are the only observable proxy and are a lower bound on true revision.
* **No breakdown of confirmations by occurrence week** is published, so report-date increments are the only weekly quantity available and the occurrence-week cohort size must be inferred (§5).
* **Saturday 3 October cannot be characterised.** The +102-case day is derived arithmetically; no sitrep exists for it, so I cannot tell whether it was a catch-up dump, a provincial integration or genuine same-day incidence.
* **One day of the cohort week is not observed.** Sunday 11 October is projected from six weeks of Mon–Sat shares (§2.1). I cannot test that projection within this run.
* **Ituri's alert and contact channels cannot be assessed for 8 and 10 October**, and South Kivu and Sud-Ubangi cannot be assessed at all.
* **The effect of the end of US CDC technical support to PEPFAR (30 September)** on laboratory capacity still has **no in-repo measurement**. Because the week-41 laboratory indicators moved the *right* way, this term is dropped from the stage table entirely this run rather than carried speculatively.

---

## 4. The delay distribution actually used

**Construction (unchanged in form from the prior).** Onsets (deaths: dates of death) are taken uniform over the 7 days of week 41 (Mon 5 Oct = day 1 … Sun 11 Oct = day 7). A case with onset on day *d* appears in the horizon-0 report iff its onset→national-report lag *L* ≤ (11 Oct − onset) = 7 − *d*, i.e. windows **6, 5, 4, 3, 2, 1, 0**. Cumulative capture by the end of horizon week +k (cut-off 11 Oct + 7k) uses the window **7k + 7 − d**. All weights are **conditional on the case or death ever being reported as confirmed**. Horizon 0 is cut at `current_week_ending`, not at the anchor — the convention argued at length in the prior run's §0 and retained here unchanged, so this run and the last are directly comparable.

### 4.1 Case lane — net stage arithmetic, week 40 → week 41

| Stage change, measured | Effect on the case median |
|---|---|
| **24-h verification pooled 92.5 % → 99.43 %** (15 819 of 15 909), 100 % on all three full-coverage days, no repeat of the 30 September collapse | **−0.10 d** |
| **Laboratory throughput +6.2 to +9.0 %** (391.4 → 415.5 samples/day) at **positivity down 1.6–1.8 points** (16.66 % → 15.04 %) — more specimens taken per case found, a widening net | **−0.12 d** |
| **Specimens per validated suspected case 0.933 → 0.977** — the validation→sampling queue is draining | **−0.06 d** |
| **Alert volume +6.0 %** (2 502.3 → 2 651.5/day), ≈ 3 108/day on full-coverage days | **−0.06 d** |
| **Weekly WHO layer delivered on time** — report 21 (data as of 4 October) in `report_history` ~2–3 days after its data date, against last run's 16-day apparent stall | **−0.05 d** |
| **Daily INSP layer back to D+1 ingest**, anchor at D−3 against D−4, and the cohort week observed 6 of 7 days against 5 of 7 | **−0.04 d** |
| **Contact follow-up 79.3 % → 81.80 %** | **−0.04 d** |
| **Investigation of validated suspects 99.2 % → 100 %** on all six days | **−0.02 d** |
| **Ituri community-engagement completeness 28.6–32.1 % → 39.3 %** (11 of 28 health zones) | **−0.03 d** |
| **Ituri's alert and contact channels dark on 8 and 10 October** — the province holding ~three-quarters of cumulative cases — though its laboratory line transmitted on both days | **+0.10 d** |
| **Transfers of investigated suspects 52.4 % → 49.67 %**, and only 43.8 % on 4 October; referral named the principal cascade weakness | **+0.06 d** |
| **Admission refusals for lack of places** at Mambasa on 9 and 10 October (0.0 % and 20.0 % transfer of Ituri's validated crossing alerts) | **+0.05 d** |
| **Insecurity and suspensions**: Avakubi and Zunguluka closed 9–10 October; Butuhe closed since 26 September; teams assaulted at CS Boikeni (7 Oct) and Bundji (9 Oct); **Damas still suspended, now a fifth cohort week** | **+0.07 d** |
| **Validated share of alerts 17.32 % → 16.04 %**, validations 433.5 → 425.2/day — a slightly narrower validation funnel | **+0.04 d** |
| **North Kivu community-alert notification ≈ 48.4 % → ≈ 43 %** in the growing pole | **+0.04 d** |
| **Peripheral cascades still thin**: Bas-Uélé 93 alerts on 4 October yielding 7 validations and **zero transfers**; 16 of 20 Bas-Uélé and 14 of 15 Haut-Uélé facilities without functional triage on 9 October | **+0.03 d** |
| **The numeric ingest layer itself is now fragile** — GitHub series stopped at 2026-10-06, parser sentinel "4"/"2", two blank cohort-week rows (recoverable, §1.1) | **+0.03 d** |
| **Net** | **−0.10 d** |

Sum: negatives −0.10−0.12−0.06−0.06−0.05−0.04−0.04−0.02−0.03 = **−0.52**; positives +0.10+0.06+0.05+0.07+0.04+0.04+0.03+0.03 = **+0.42**. **Net −0.10 d.**

*Judgement calls stated.* (i) The two largest negatives (verification, laboratory net) bear directly on **time to confirmation** and are weighted above ascertainment-breadth terms, as in the prior. (ii) Ituri's two-day alert outage is scored **+0.10** rather than the +0.20–0.25 a genuine provincial blackout would merit, precisely because the *confirmation* lane kept running: Ituri's samples, positives and case counts are present on both days, and provincial positives still equal national confirmations. (iii) The CDC/PEPFAR term carried at +0.04 last run is **dropped**: it was always speculative and the realised laboratory indicators moved the other way. (iv) The ingest-fragility term (+0.03) is about the repository pipeline, not DRC surveillance, and is deliberately small.

**Case CDF** (median **7.21 d**, last run 7.31 d; each anchor shifted by 0.10 × the local density of the prior CDF): F(0)=0.014, F(1)=0.041, F(2)=0.091, F(3)=0.163, F(4)=0.244, F(5)=0.328, F(6)=0.409, F(7)=0.485, F(8)=0.555, F(9)=0.617, F(10)=0.669, F(11)=0.713, F(12)=0.749, F(13)=0.780, F(14)=0.807, F(21)=0.898, F(28)=0.947, F(35)=0.971 (linear interpolation between anchors).
Median check: 0.5 lies between F(7)=0.485 and F(8)=0.555 → 7 + 0.015/0.070 = **7.21 d** ✔. Daily increments 0.027, 0.050, 0.072, 0.081, 0.084, 0.081, 0.076, 0.070, 0.062, 0.052, 0.044, 0.036, 0.031, 0.027 — unimodal with the mode at days 4–5, as a sum of care-seeking + validation + laboratory stages should be.

* **horizon 0** = (1/7)[F(6)+F(5)+F(4)+F(3)+F(2)+F(1)+F(0)] = (1/7)(0.409+0.328+0.244+0.163+0.091+0.041+0.014) = 1.290/7 = **0.1842857**
* cum by +1 = (1/7)[F(13)+…+F(7)] = (1/7)(0.780+0.749+0.713+0.669+0.617+0.555+0.485) = 4.568/7 = **0.6525714** → incremental +1 = **0.4682857**
* cum by +2 = (1/7)[F(20)…F(14)]; step (0.898−0.807)/7 = 0.013/day gives F(15..20) = 0.820, 0.833, 0.846, 0.859, 0.872, 0.885; sum with F(14)=0.807 is 5.922 ⇒ **0.8460000** → incremental +2 = **0.1934286**
* cum by +3 = (1/7)[F(27)…F(21)]; step (0.947−0.898)/7 = 0.007/day gives 0.898, 0.905, 0.912, 0.919, 0.926, 0.933, 0.940; sum 6.433 ⇒ **0.9190000** → incremental +3 = **0.0730000**
* cum by +4 = (1/7)[F(34)…F(28)]; step (0.971−0.947)/7 = 0.0034286/day gives 0.947, 0.9504286, 0.9538571, 0.9572857, 0.9607143, 0.9641429, 0.9675714; sum 6.7010000 ⇒ **0.9572857** → incremental +4 = **0.0382857**; **beyond +4 = 0.0427143**
* Check: 0.1842857+0.4682857+0.1934286+0.0730000+0.0382857+0.0427143 = **1.0000000** ✔

**Lump shift.** I move **δ = 0.042** out of +1 into the later horizons: +2 (+0.0231), +3 (+0.0126), +4 (+0.0063), in proportions (0.55, 0.30, 0.15). Last run the shift was 0.046.
*Reduced because:* the weekly lane delivered report 21 inside the +1 window; the daily lane is back to D+1; the anchor covers 6 of 7 days; the laboratory and verification stages both improved.
*Still large because:* report 20 is absent at 16 days and the 2026-08-30 item at **44 days**; the 2026-08-09 item took a confirmed **33 days**; a twelfth consecutive week with zero identified batch movement; the harmonisation lump **79 days** overdue; Damas suspended for a fifth week; Ituri's front end dark on two of six days; the +102-case Saturday of 3 October showing that chunky arrivals are still a live mechanism.

**Cases (DRC): w = (0.184, 0.426, 0.217, 0.086, 0.045), beyond +4 = 0.043**
(unrounded 0.1842857, 0.4262857, 0.2165286, 0.0856000, 0.0445857, 0.0427143; Σ = 1.0000000 ✔)

### 4.2 Death lane — net stage arithmetic, week 40 → week 41

| Stage change, measured | Effect on the death median |
|---|---|
| **Community-death share 68.95 % → 63.83 %** (120 of 188); intra-CTE share 31.05 % → **36.17 %** — more deaths attributable same-day inside treatment centres rather than requiring post-mortem swab | **−0.13 d** |
| **Shared front end** (verification 92.5 % → 99.43 %, throughput +6–9 % at positivity −1.6 points, specimens per suspect 0.933 → 0.977, investigation 100 %, weekly layer on time, daily layer at D+1, contact follow-up +2.5 points) | **−0.14 d** |
| **Ituri post-mortem swab coverage of death alerts 67.08 % → 69.17 %** (415 of 600) | **−0.04 d** |
| **Deaths-sourced positives reported same-day** in every provincial laboratory line; provincial positives equal national confirmations on all six days | **−0.03 d** |
| **North Kivu's body queue is now the deteriorating one**: burial coverage 100 % (2 Oct) → 64.9 % (9 Oct) → **52.5 % (10 Oct)**; 36 of 87 and 64 of 101 expected bodies swabbed; carry-over 51 → 37 → **48**, in the growing pole | **+0.12 d** |
| **Shared front-end deteriorations** (Ituri alert/contact channel dark on 8 and 10 October; transfers 52.4 % → 49.67 %; admission refusals at Mambasa on 9–10 October; Avakubi/Zunguluka closed; Damas still suspended; ingest-layer fragility) | **+0.10 d** |
| **Body-handling incidents and resistance**: forced removal of two victims' bodies from the Bunia treatment centre (7 Oct); burial team assaulted at Bundji (9 Oct); decontamination team assaulted at CS Boikeni (7 Oct); AP/NY1 (7 Oct) on North Kivu families resisting the reporting of deaths and the taking of samples | **+0.07 d** |
| **Ituri burial coverage 69.33 % → 66.50 %** (399 of 600), with 32 failures on 8 October and 26 on 9 October linked to resistance across seven named health zones; carry-over mean 6.0 → 8.0 | **+0.05 d** |
| **Zero identified retrospective death movement for a twelfth consecutive week**; deaths : cases identified-batch ratio up again, 1.481 → **1.490** | **+0.05 d** |
| **Net** | **+0.05 d** |

Sum: negatives −0.13−0.14−0.04−0.03 = **−0.34**; positives +0.12+0.10+0.07+0.05+0.05 = **+0.39**. **Net +0.05 d.**

*Judgement call stated.* The death lane is a near-wash this week: a clean 5.1-point improvement in the community-death share and a strong shared front end are almost exactly offset by North Kivu's body queue, which is the mirror image of the Ituri queue that drove the prior two runs. I resolve the near-tie slightly on the slow side because the deteriorating province is the one the epidemic is moving into, and because the batch ratio has risen for a fifth run.

**Death CDF** (median **9.24 d**, last run 9.19 d): F(0)=0.009, F(1)=0.027, F(2)=0.055, F(3)=0.099, F(4)=0.159, F(5)=0.227, F(6)=0.297, F(7)=0.365, F(8)=0.428, F(9)=0.487, F(10)=0.541, F(11)=0.589, F(12)=0.630, F(13)=0.666, F(14)=0.698, F(21)=0.832, F(28)=0.898, F(35)=0.934.
Median check: 0.5 lies between F(9)=0.487 and F(10)=0.541 → 9 + 0.013/0.054 = **9.24 d** ✔.

* horizon 0 = (1/7)(0.297+0.227+0.159+0.099+0.055+0.027+0.009) = 0.873/7 = **0.1247143**
* cum +1 = (1/7)(0.666+0.630+0.589+0.541+0.487+0.428+0.365) = 3.706/7 = **0.5294286** → incremental **0.4047143**
* cum +2: step (0.832−0.698)/7 = 0.0191429/day gives F(15..20) = 0.7171429, 0.7362857, 0.7554286, 0.7745714, 0.7937143, 0.8128571; sum with F(14)=0.698 is 5.2880000 ⇒ **0.7554286** → incremental **0.2260000**
* cum +3: step (0.898−0.832)/7 = 0.0094286/day gives 0.832, 0.8414286, 0.8508571, 0.8602857, 0.8697143, 0.8791429, 0.8885714; sum 6.0220000 ⇒ **0.8602857** → incremental **0.1048571**
* cum +4: step (0.934−0.898)/7 = 0.0051429/day gives 0.898, 0.9031429, 0.9082857, 0.9134286, 0.9185714, 0.9237143, 0.9288571; sum 6.3940000 ⇒ **0.9134286** → incremental **0.0531429**; **beyond +4 = 0.0865714**
* Check: 0.1247143+0.4047143+0.2260000+0.1048571+0.0531429+0.0865714 = **1.0000000** ✔

**Lump shift (deaths): δ = 0.046** out of +1 into +2 (+0.0253), +3 (+0.0138), +4 (+0.0069) — down from last run's 0.050 for the same reasons as the case lane, but held above the case lane's 0.042 because the death-lane batch ratio is 1.49, the North Kivu body queue is accumulating and this is a twelfth zero-batch week.

**Deaths (DRC): w = (0.125, 0.359, 0.251, 0.119, 0.060), beyond +4 = 0.087**
(unrounded 0.1247143, 0.3587143, 0.2513000, 0.1186571, 0.0600429, 0.0865714; Σ = 1.0000000 ✔)

### 4.3 Mapping the PMF to the reported quantities (medians)

`unreported_this_week = 1 − w0`; `late_report_+k = w_k`; `still_unreported_+k = 1 − Σ_{j≤k} w_j`; and identically `still_+4 = tail`.

**DRC cases:** 1 − 0.1842857 = **0.816**; late +1 **0.426**, +2 **0.217**, +3 **0.086**, +4 **0.045**; still +1 = 1 − 0.6105714 = **0.389**, +2 = 0.3894286 − 0.2165286 = **0.173**, +3 = 0.1729 − 0.0856 = **0.087**, +4 = 0.0873 − 0.0445857 = **0.043**.
*Cross-check:* 0.426 + 0.217 + 0.086 + 0.045 + 0.043 = 0.817 against 0.816 — a **0.001 rounding gap**. On the unrounded values 0.4262857+0.2165286+0.0856+0.0445857+0.0427143 = **0.8157143** = `unreported` exactly ✔. Still chain 0.816 → 0.389 → 0.173 → 0.087 → 0.043, non-increasing ✔ (the apparent 0.816 − 0.426 = 0.390 against the reported 0.389 is the same artefact; unrounded 0.8157143 − 0.4262857 = 0.3894286 ✔).

**DRC deaths:** 1 − 0.1247143 = **0.875**; late +1 **0.359**, +2 **0.251**, +3 **0.119**, +4 **0.060**; still +1 = 1 − 0.4834286 = **0.517**, +2 = 0.5165714 − 0.2513 = **0.265**, +3 = 0.2652714 − 0.1186571 = **0.147**, +4 = 0.1466143 − 0.0600429 = **0.087**.
*Cross-check:* 0.359 + 0.251 + 0.119 + 0.060 + 0.087 = 0.876 against 0.875 — again a **0.001 rounding gap**, exact on the unrounded values (0.3587143+0.2513+0.1186571+0.0600429+0.0865714 = **0.8752857**) ✔. Still chain 0.875 → 0.517 → 0.265 → 0.147 → 0.087, non-increasing ✔.

### 4.4 Interval construction and the dependence assumed

Two latent factors, assumed independent of each other.

**Factor S — pipeline speed.** Five internally coherent scenarios, each a valid PMF summing to 1, placed at the 5th / 25th / 50th / 75th / 95th percentiles. Their spread is set by the range of onset→report medians the in-repo evidence permits: at the fast end Uganda's measured 6-day interval and Kenya's 2-day confirmation (both urban, high-attention single-case detections); at the slow end the outbreak-origin back-calculation (16 d to alert, 25 d to laboratory confirmation), the 33-day weekly-report backfill and the 44-day absent weekly item. **The bands are about 10 % narrower than last run**, for two specific reasons: the horizon-0 window now contains **one projected reporting day instead of two**, on a six-week Mon–Sat share whose spread is only 86.0–89.9 % (cases) and 81.5–88.0 % (deaths); and the weekly lane's current-week reliability is now evidenced rather than assumed.

| Scenario (cases) | median delay | w0 | w+1 | w+2 | w+3 | w+4 | tail |
|---|---|---|---|---|---|---|---|
| fast (5th) | ≈ 5.0 d | 0.283 | 0.464 | 0.154 | 0.057 | 0.025 | 0.017 |
| fast-50 (25th) | ≈ 6.1 d | 0.231 | 0.450 | 0.186 | 0.070 | 0.034 | 0.029 |
| median | 7.21 d | 0.184 | 0.426 | 0.217 | 0.086 | 0.045 | 0.043 |
| slow-50 (75th) | ≈ 8.5 d | 0.143 | 0.396 | 0.243 | 0.104 | 0.056 | 0.058 |
| slow (95th) | ≈ 10.4 d | 0.102 | 0.350 | 0.267 | 0.126 | 0.071 | 0.084 |

| Scenario (deaths) | median delay | w0 | w+1 | w+2 | w+3 | w+4 | tail |
|---|---|---|---|---|---|---|---|
| fast (5th) | ≈ 6.5 d | 0.214 | 0.426 | 0.187 | 0.081 | 0.043 | 0.049 |
| fast-50 (25th) | ≈ 7.8 d | 0.167 | 0.393 | 0.223 | 0.101 | 0.052 | 0.064 |
| median | 9.24 d | 0.125 | 0.359 | 0.251 | 0.119 | 0.060 | 0.087 |
| slow-50 (75th) | ≈ 10.75 d | 0.097 | 0.318 | 0.267 | 0.135 | 0.073 | 0.110 |
| slow (95th) | ≈ 13.0 d | 0.066 | 0.265 | 0.280 | 0.155 | 0.087 | 0.147 |

Each row sums to 1.000 (verified by hand; e.g. cases slow 0.102+0.350+0.267+0.126+0.071+0.084 = 1.000 ✔; deaths fast 0.214+0.426+0.187+0.081+0.043+0.049 = 1.000 ✔). Along S, `unreported_this_week` and every `still_unreported_+k` move **together and monotonically**, which is what guarantees `still_unreported` is non-increasing in k **at every quantile column**, not just at the median. Along S, `late_report_+1` moves in the **opposite** direction to `late_report_+2..+4`.

Derived S-ladder values (cases): `unreported` 0.717 / 0.769 / 0.816 / 0.857 / 0.898; `still_+1` 0.253 / 0.319 / 0.389 / 0.461 / 0.548; `still_+2` 0.099 / 0.133 / 0.173 / 0.218 / 0.281; `still_+3` 0.042 / 0.063 / 0.087 / 0.114 / 0.155; `still_+4` 0.017 / 0.029 / 0.043 / 0.058 / 0.084.
(deaths): `unreported` 0.786 / 0.833 / 0.875 / 0.903 / 0.934; `still_+1` 0.360 / 0.440 / 0.517 / 0.585 / 0.669; `still_+2` 0.173 / 0.217 / 0.265 / 0.318 / 0.389; `still_+3` 0.092 / 0.116 / 0.147 / 0.183 / 0.234; `still_+4` 0.049 / 0.064 / 0.087 / 0.110 / 0.147.

**Factor L — lump timing.** The timing of a retrospective reconciliation event (the 22 July event alone moved +272 cases / +174 deaths in one step; the harmonisation lump is now 79 days overdue, report 20 is missing at 16 days and the 30 August item at 44). L shifts δ of mass between +1 and (+2, +3, +4) in the proportions (0.55, 0.30, 0.15), **leaving w0 and the tail unchanged**, with **δ = ±0.065 for cases and ±0.075 for deaths** at its 12.5th/87.5th points (probability 0.25 / 0.50 / 0.25 on L−/L0/L+), down from ±0.07 / ±0.08 last run. Because L leaves w0 and the tail untouched, it does **not** affect `unreported_this_week` or `still_unreported_+4`; it widens `still_unreported_+1/+2/+3` and all four `late_report` rows. Var(L) = 2 × 0.25 × δ² = 0.5δ², so σ_L = δ√0.5: **cases 0.0459621, deaths 0.0530330**. On `still_+k` the L-induced shift is δ (k=1), 0.45δ (k=2), 0.15δ (k=3), 0 (k=4).

**Assembly.**
* `unreported_this_week` and `still_unreported_+4`: read straight off the S ladder, interpolated between the five anchors **linearly in the standard-normal quantile z** (z = −1.645, −1.282, −1.036, −0.842, −0.674, −0.524, −0.385, −0.253, −0.126, 0, …, +1.645).
* `still_unreported_+1/+2/+3`: the same S ladder, with deviations from the median scaled by the S⊕L variance inflation √(1 + σ²_{L,eff}/σ²_S) — **cases 1.124, 1.068, 1.020**; **deaths 1.148, 1.064, 1.017**.
 (Worked example, cases +1: σ_S = (0.548 − 0.253)/3.29 = 0.295/3.29 = 0.0896657; σ_L = 0.0459621; ratio = √(1 + 0.512595²) = √1.262754 = **1.124**. Deaths +1: σ_S = (0.669 − 0.360)/3.29 = 0.0939210; σ_L = 0.0530330; ratio = √(1 + 0.564650²) = √1.318830 = **1.148**.)
* `late_report_+k`: **marginal** quantiles, median ± z·σ with σ = √(σ²_S + σ²_{L,eff}).
 (Cases +1: σ_S = (0.464 − 0.350)/3.29 = 0.0346505, σ_L = 0.0459621, σ = **0.05756**; +2: 0.0343465 ⊕ 0.0252792 = **0.04265**; +3: 0.0209726 ⊕ 0.0137886 = **0.02510**; +4: 0.0139818 ⊕ 0.0068943 = **0.01559**. Deaths +1: 0.0489362 ⊕ 0.0530330 = **0.07216**; +2: 0.0282675 ⊕ 0.0291682 = **0.04062**; +3: 0.0224924 ⊕ 0.0159099 = **0.02755**; +4: 0.0133739 ⊕ 0.0079550 = **0.01556**.)

*Worked examples of single CSV cells, so the reader can reproduce any of them.*
Cases `unreported_this_week`, `lo80` (10th percentile, z = −1.282): the S anchors at z = −1.645 and z = −0.674 are 0.717 and 0.769, slope = (0.769 − 0.717)/(1.645 − 0.674) = 0.052/0.971 = 0.0535530 per unit z; value = 0.717 + (1.645 − 1.282) × 0.0535530 = 0.717 + 0.363 × 0.0535530 = 0.717 + 0.019440 = **0.736**.
Cases `still_unreported_+1`, `hi30` (65th percentile, z = +0.385): inflated anchors at z = 0 and z = +0.674 are 0.389 and 0.389 + 1.124 × (0.461 − 0.389) = 0.389 + 0.080928 = 0.469928, slope = 0.080928/0.674 = 0.1200712; value = 0.389 + 0.385 × 0.1200712 = 0.389 + 0.046227 = **0.435**.
Deaths `late_report_+3`, `hi50` (75th percentile, z = +0.674): 0.119 + 0.674 × 0.02755 = 0.119 + 0.018569 = **0.138**.

**Stated dependence.** Within a metric, `unreported` and all `still` rows are perfectly rank-correlated through S; `late_+1` is negatively rank-correlated with them through S and positively through L; `late_+2..+4` are positively correlated with the `still` rows through S. The `late_report` rows are therefore **marginals of the joint, not a single scenario read**, which is why the identity holds only approximately across quantile columns (and why the symmetric-normal treatment of the `late` marginals is an approximation to a mildly skewed true marginal). The two metrics are assumed strongly but not perfectly dependent — they share a front end but differ in the post-mortem lane; each metric's rows are internally coherent.

---

## 5. Implied counts (context only, not the deliverable)

Horizon 0 covers the full week, so the PMF `w` is also the full-week report-week weight set. With a geometric occurrence-week trajectory E_v = E_41·g^(v−41), the report-date increment in week 41 equals E_41·Σ_k w_k g^(−k). The epidemic is **falling** on report date for cases this week (427.5/487 = 0.878) and flat for deaths (218.9/224 = 0.977), so with **g ≤ 1** the observed increment contains inflow from earlier, *larger* cohorts and Σ w_k g^(−k) ≥ 1 for cases.

* **Cases.** Σ w_k g^(−k) = 0.184 + 0.426/g + 0.217/g² + 0.086/g³ + 0.045/g⁴ = **1.112** at g = 0.90, **1.027** at g = 0.95, **0.958** at g = 1.00. Against a projected 427.5: E_41 ≈ **384** (g = 0.90), **416** (g = 0.95), **446** (g = 1.00). So the eventually-reported week-41 case cohort **E_41 ≈ 385–445, centre ≈ 415** — against the week-40 centre of ~560 estimated last run, i.e. a genuine turn-down. In hand by 11 October ≈ 0.184 × 415 ≈ **76**; late arrivals ≈ **+1 177, +2 90, +3 36, +4 19** (Σ ≈ 322), with ≈ **18** after +4.
* **Deaths.** Σ w_k g^(−k) = **0.994** at g = 0.95, **0.914** at g = 1.00, **0.847** at g = 1.05. Against a projected 218.9: E_41 ≈ **220**, **240**, **258**. So **E_41 ≈ 220–258, centre ≈ 240**. In hand ≈ 0.125 × 240 = **30**; late ≈ **+1 86, +2 60, +3 29, +4 14** (Σ ≈ 189), with ≈ **21** after +4.
* **Caveat.** The implied cohort ratio 240/415 ≈ **57.8 %** sits well above the reported cumulative case fatality of 48.3 % and above the week-41 report-date ratio 218.9/427.5 = 51.2 % — a *worse* reconciliation than last run's 53.6 %, driven by the death lane's longer delay combined with a falling case trajectory. Σ w_k g^(−k) is highly sensitive to g, the two lanes have different g, and the sum ignores inflow from occurrence weeks older than −4 (which in a *falling* epidemic is not negligible and would raise the case estimate relative to the death estimate). **Treat all counts as order-of-magnitude; the deliverable is the fractions.**

---

## 6. Calibration against the 2026-10-06 prior, and what changed

No `prior_forecasts/` mount this run. `reasoning/2026-10-06_future-underreporting_v2.md` and `forecasts/future_underreporting/2026-10-06_v2.csv` are the operative prior (the un-suffixed 2026-10-06 file gave 0.808 cases / 0.867 deaths on the same convention; `_v2` is the later revision and is used here).

| | prior (week 40, anchor 2 Oct, 5 of 7 days observed) | this run (week 41, anchor 10 Oct, 6 of 7 days observed) |
|---|---|---|
| anchor share of the cohort week (cases / deaths) | 72.7 % / 70.2 % | **87.7 % / 85.9 %** |
| cases w0 (conditional) | 0.178 | **0.184** |
| deaths w0 | 0.127 | **0.125** |
| cases `unreported_this_week` | 0.822 | **0.816** |
| deaths `unreported_this_week` | 0.873 | **0.875** |
| cases `still_+4` | 0.043 | **0.043** |
| deaths `still_+4` | 0.086 | **0.087** |
| case delay median | 7.31 d | **7.21 d** |
| death delay median | 9.19 d | **9.24 d** |
| deaths : cases identified-batch ratio | 1.481 | **1.490** |
| lump shift, cases / deaths | 0.046 / 0.050 | **0.042 / 0.046** |
| L half-range, cases / deaths | ±0.07 / ±0.08 | **±0.065 / ±0.075** |
| 90 % width, cases `unreported` | 0.198 | **0.181** |
| 90 % width, deaths `unreported` | 0.160 | **0.148** |

**What the prior got right, now observable.**
1. **The missing Sunday is delay, not loss — confirmed a seventh time.** Sunday 4 October is in the series (8 603/4 148), recovered inside the +1 window, as were the six Sundays before it.
2. **The prior's refusal to read the week-39 fall as a clean decline was right, and week 40 confirmed it dramatically**: 487 cases, the second-largest week of the outbreak on report date, against the 383 of week 39.
3. **The "pair throughput with positivity" rule keeps earning its place.** It flagged week 40 as a narrowing net (+0.12 d) and now flags week 41 as a widening one (−0.12 d), and the two readings are symmetric and mechanical. **Kept unchanged.**
4. **The prior's refusal to squeeze the beyond-+4 tail toward zero is vindicated again.** The 2026-08-30 AfroWHO item is **still entirely absent, 44 days after its data date**, and report 20 (27 September) has now joined it at 16 days.
5. **The death lane's post-mortem-queue mechanism is real**, but it migrated: the Ituri queue the prior tracked has stabilised, and the identical pathology has appeared in North Kivu.

**What the prior got wrong or over-read, and what I changed.**
6. **The prior declared the weekly WHO layer "stalled completely" and raised the lump shift on that basis.** It had not stalled: **external situation report 21 (data as of 4 October) entered the repository within about two to three days of its data date**. The right description is that the weekly lane delivers the *current* week fast and silently drops *individual* weeks (27 September missing at 16 d; 30 August missing at 44 d; 9 August backfilled at 33 d). *Change:* the lump shift falls to 0.042 / 0.046 and the L half-range to ±0.065 / ±0.075, and I no longer treat a single missing weekly item as evidence that the whole lane has failed — in either direction. Two runs ago I over-read two on-time deliveries as a track record; last run I over-read one absence as a stall. The rule I adopt now is: **score the lane on its hit rate over the whole series, not on the most recent one or two observations.**
7. **The prior's Mon–Fri-share projection under-called week 40 by 7.8 % on cases** (449 against 487), because Saturday 3 October delivered **+102 cases**, the largest daily increment in months, and because a two-day projection is intrinsically weak. *Change:* this run projects only one day, on a Mon–Sat share whose six-week spread is 86.0–89.9 %, and the S-ladder spread is narrowed by ~10 % accordingly. I also now report the Sunday-ratio cross-check alongside the share method (§2.1), which agrees to within 0.2 cases.
8. **The prior carried a speculative +0.04 d for the 30 September end of US CDC support to PEPFAR.** The week-41 laboratory indicators (throughput up, positivity down, specimens-per-suspect up, 26 labs at 8.8 % utilisation) moved the opposite way. *Change:* the term is **dropped entirely** rather than carried at a token weight. If a measurement ever appears in the repo it can be reinstated.
9. **The prior treated a provincial reporting outage as a near-total delay signal.** Ituri's alert and contact channels were dark on 8 and 10 October, yet its laboratory line, its sample counts, its positives and its case and death counts all transmitted on both days, and provincial positives still equalled national confirmations. *Change:* front-end outages are now scored separately from confirmation-lane outages, and Ituri's two dark days carry **+0.10 d** rather than the +0.20 or more a blanket reading would give.
10. **The prior did not anticipate that the three series gaps the contract flagged would be fully recoverable.** They are: the 7 and 8 October values follow exactly from the narratives and reconcile to the 9 October cumulative to the unit, and the laboratory lines reproduce every day's confirmations independently. *Change:* §1.1 now documents gap handling explicitly, and the ingest-fragility term enters the stage table at a deliberately small **+0.03 d**, because it is a repository-pipeline problem rather than a DRC surveillance problem.

**Net effect.** The case lane is marginally *faster* than last week (7.31 → 7.21 d) and the headline falls 0.822 → **0.816**; the death lane is marginally *slower* (9.19 → 9.24 d) and the headline rises 0.873 → **0.875**. Both intervals narrow. The two metrics have now diverged for three consecutive runs, and the gap between them (0.059 on the headline, 2.03 d on the median) is the widest of the series.

---

## 7. Uncertainties

* **No empirical delay distribution exists anywhere in the repo.** The 7.21-day case median and 9.24-day death median are inferred from pipeline stages plus three single-case intervals (Uganda 6 days, Kenya 2 days, the outbreak-origin back-calculation 16–25 days), none of which is a rural Congolese occurrence week. Onset dates were missing for **20.9 %** of DRC confirmed cases at the last published count (**3 August**, now ten weeks stale), and nothing lets me test the uniform-onset-within-week assumption. If onsets skew late in the week, w0 falls and `unreported_this_week` rises.
* **One day of the cohort week is projected.** Sunday 11 October is estimated at ≈ 52–53 cases / 31 deaths from six weeks of Mon–Sat shares, cross-checked by the Sunday-ratio method. If Sunday under-delivers, the true `unreported_this_week` is **higher** than 0.816 / 0.875; if a Saturday-3-October-style lump lands, it is lower. This is a smaller contributor to the band width than last run's two-day projection, which is why the bands narrowed.
* **Saturday 3 October is a genuine unexplained event.** +102 cases (against a 65/day Mon–Fri run-rate) with deaths exactly on trend, and **no sitrep in the repo for that day**. If that was a catch-up dump of earlier cohorts, the +1 lane is chunkier than modelled and `late_+1` is understated; if it was true incidence, nothing changes. I cannot discriminate.
* **The week's two strongest stage signals point in opposite directions, and one week cannot settle it.** Verification at 99.4 %, a widening specimen net and a draining sampling queue say confirmation is getting faster; Ituri's front end dark on two of six days, referral down to 49.7 %, admission refusals for lack of beds and two more crossings closed for insecurity say the upstream is getting slower. The net is **−0.10 d** on the case median, and the 90 % band (0.717–0.898 on `unreported`, 0.017–0.084 on the case +4 residual) is what carries the disagreement.
* **The death lane's slight further lengthening rests on one large signal against one large counter-signal.** The community-death share's 5.1-point improvement is clean and large; so is North Kivu's burial coverage falling to 52.5 % with 48 bodies carried over. The +0.05 d net is the least robust number in this file, and a reasonable reader could score it −0.05 d instead, which would move the death headline from 0.875 to about 0.871.
* **The harmonisation lump is twelve weeks overdue.** The last large dump was 22 July (+272 cases / +174 deaths); weeks 31–41 each show an identified batch share of essentially zero. A single such event landing inside the +1..+4 window would move `late_+k` by several points without changing `unreported_this_week` or `still_+4` — which is exactly the L factor, and why the `late` bands are wider than an S-only read would give.
* **Confounders act in both directions.** A 26-laboratory network at >4 700 samples/day running at 8.8 % utilisation, 6 % more alerts and 100 % investigation will simultaneously **accelerate catch-up and surface older backlog**, so late reports at +1/+2 will mix true week-41 cases with pre-week-41 cases; the fractions here are conditional on occurrence week and would be biased *low* on `late_+1` if a large share of the +1 inflow belongs to earlier weeks — a real risk in a week when the report-date flow is falling. Pulling the other way: Damas suspended for a fifth week with no recorded resumption, two Ituri crossings closed for insecurity, and resistance recorded across Bambu, Mambasa, Mangala, Fataki, Mandima, Komanda, Nyankunde, Mongbwalu and Nia-Nia.
* **Geography: two provinces remain structurally invisible and a third went dark intermittently.** South Kivu transmits no alert data and appears in no case table; Sud-Ubangi did not transmit on 10 October; Ituri's alert and contact channels were absent on 8 and 10 October; four provinces transmit no point-of-entry data. Occurrences in zones with no channel enter the national count only as reporting matures, possibly after +4.
* **The repository ingest layer is itself now a source of uncertainty.** The GitHub series stopped at 2026-10-06 and the INSP parser is emitting a "4"/"2" sentinel. This run the damage was fully repairable from the narratives; a future run might not be so lucky, and a silently ingested sentinel would be far worse than a blank.
* **Distinct from permanent undercount.** `still_unreported_+4` (cases **0.043**, deaths **0.087**) is the share of the **eventually-reported** cohort arriving *after* four weeks — very late reports, **not** never-reported cases. The detection-multiplier and contact-tracing-coverage material (Africa CDC's "23 % of expected contacts traced", "more than 70 % of new cases outside known contacts") belongs to the separate underreporting task and is **not** used to set any number in this file.

---

## 8. Self-check

* Every fraction in `forecasts/future_underreporting/2026-10-13.csv` lies strictly in (0, 1); no 0.000 or 1.000 appears. Minimum **0.017** (cases `still_+4` lo90), maximum **0.934** (deaths `unreported` hi90).
* **18 rows + header**; 9 rows per metric (1 + 4 + 4); `country` = `DRC` on every row; header matches the specification exactly, in the order `lo90,lo80,lo70,lo60,lo50,lo40,lo30,lo20,lo10,median,hi10,hi20,hi30,hi40,hi50,hi60,hi70,hi80,hi90`; all fractions to 3 decimal places.
* `forecast_date` = 2026-10-13, `anchor_date` = 2026-10-10, `current_week_ending` = 2026-10-11 on every row.
* `horizon` = `0` on every `unreported_this_week` row and `+1`..`+4` on every other row; `horizon_week_ending` = 2026-10-11 at horizon 0 and 2026-10-18 / 2026-10-25 / 2026-11-01 / 2026-11-08 at +1..+4, matching `current_week_ending` + 7k.
* Median coherence, cases: 0.426 + 0.217 + 0.086 + 0.045 + 0.043 = 0.817 against `unreported` 0.816 — a 0.001 rounding gap, exact on the unrounded values (§4.3). Still chain 0.816 → 0.389 → 0.173 → 0.087 → 0.043 ✔, non-increasing ✔.
* Median coherence, deaths: 0.359 + 0.251 + 0.119 + 0.060 + 0.087 = 0.876 against `unreported` 0.875 — a 0.001 rounding gap, exact on the unrounded values. Still chain 0.875 → 0.517 → 0.265 → 0.147 → 0.087 ✔, non-increasing ✔.
* `still_unreported` is non-increasing in k and ≤ `unreported_this_week` **at every one of the 19 quantile columns** for both metrics — verified column by column. Cases lo90: 0.717 > 0.236 > 0.094 > 0.041 > 0.017 ✔; cases hi90: 0.898 > 0.568 > 0.288 > 0.156 > 0.084 ✔; deaths lo90: 0.786 > 0.337 > 0.167 > 0.091 > 0.049 ✔; deaths hi90: 0.934 > 0.691 > 0.397 > 0.235 > 0.147 ✔. This holds by construction because those bands are read off internally coherent S scenarios with only a monotone variance inflation applied.
* Ordering `lo90 ≤ lo80 ≤ … ≤ lo10 ≤ median ≤ hi10 ≤ … ≤ hi90` holds on all 18 rows — verified row by row.
* Every figure above traces to a file read in this run and listed in §1; every current-outbreak quantity (daily and weekly increments, weekday shares, alert / verification / validation / investigation / transfer volumes, sample counts and positivity, contact-follow-up rates, burial and swab counts, carried-over body counts, report-history dates, laboratory-network size, community-engagement completeness) is quoted with its source file and, where the file is a single long line, the line number.
* All arithmetic was done by hand; **no script was written or run**, and no code was executed to produce any forecast value or intermediate quantity.
* Safety boundary respected: only population-level surveillance aggregates were used; no laboratory, specimen-handling, diagnostic, clinical, dosing or experimental-protocol detail is retrieved, restated, transformed or inferred anywhere in this file.
