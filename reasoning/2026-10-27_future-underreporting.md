# Reporting-delay / backfill nowcast — 2026 Bundibugyo (BDBV) outbreak, DR Congo

**forecast_date:** 2026-10-27 (pipeline runtime contract)
**Information cutoff:** 2026-10-27T00:00:00Z. Everything below comes from files in this repository at `/home/user/Ebola-Forecast-Claude-all-data`. No web access. **Every number was computed by hand; no script was written or run.**
**current reporting week (cohort assessed):** ISO/epi **week 43 = Mon 2026-10-19 → Sun 2026-10-25**, so `current_week_ending = 2026-10-25`.
**anchor_date:** **2026-10-24** — the latest date on or before the cutoff on which the DRC series reports cumulative confirmed cases or deaths. `anchor` = **9 964 cumulative confirmed cases / 4 841 cumulative confirmed deaths** (INSP SitRep **N°163**, reporting day 24 October 2026).
**Horizons:** +1 = 2026-11-01, +2 = 2026-11-08, +3 = 2026-11-15, +4 = 2026-11-22.
**Country:** DRC only. Uganda, Kenya, France enter only through the separate spillover forecast.

**Week arithmetic (re-derived by hand).** The 2026-10-20 run established 2026-10-18 as a Sunday and 2026-10-20 as a Tuesday. 2026-10-20 + 7 = **2026-10-27**, also a Tuesday; the latest Sunday on or before it is **2026-10-25**, so the cohort week is **Mon 2026-10-19 → Sun 2026-10-25** (epi week 43; week 42 was 12–18 Oct). Horizon dates: 10-25 + 7 = **11-01** (October has 31 days, so 25 + 7 = 32 → 1 November); +14 = **11-08**; +21 = **11-15**; +28 = **11-22** ✔. 2026-10-24 is the Saturday of the cohort week.

**The structural change this run (reversing last run's).** Last run `anchor_date` = `current_week_ending`, so all seven reporting days of the cohort week were observed and nothing had to be projected. **This run the anchor is 2026-10-24 = Saturday, one day short of the cohort week's end**: six of the cohort week's seven reporting days (19–24 October) are observed and **Sunday 25 October is unobserved** — no INSP sitrep for reporting day 25 October appears anywhere in the repository (`report_history` ends at `date_report 2026-10-25` carrying the **24 October** file; a full-text search of `spread_summary.json` and `npi_summary.json` for "25 October 2026" as a reporting day returns nothing). Projection uncertainty is therefore back, and §4.4 widens the bands accordingly, roughly back to the 2026-10-13 level. The central `w0` itself is **not** affected: it is computed from the delay CDF applied to onsets spread over the cohort week, not from the observed increments (which enter only §5's implied counts and the trajectory).

**Safety boundary.** Everything used below is population-level surveillance aggregation: daily and weekly confirmed case and death counts, alert/verification/validation/investigation/transfer volumes, numbers of samples analysed and aggregate positivity percentages, burial-alert and post-mortem-swab *counts*, contact-follow-up percentages, point-of-entry traveller and screening percentages, laboratory-network size and aggregate daily capacity, community-alert notification percentages, and report-publication dates. Where a repository source mixed these with operational biological, laboratory-method, specimen-handling or clinical-treatment detail, only the high-level epidemiological aggregate was taken and the operational portions were ignored. No such detail is retrieved, restated, transformed or inferred anywhere in this file.

---

## 1. Sources actually read for this run

| File | What was used |
|---|---|
| `data/processed/DRC_numerical_data_daily.csv` | Daily national cumulative series. Header row 1 and rows 120–157 read. **Last data row 157 = `DRC,2026-10-24,9964,4841,2670,,,1008,`**; the series now extends seven rows past last run's anchor (10-18 → 10-24). Rows 140 (2026-10-07) and 141 (2026-10-08) **still carry blank confirmed-case and confirmed-death cells**. Handling in §1.1. |
| `data/processed/DRC_numerical_data_daily_metadata.json` | GitHub series now reaches **`latest_date 2026-10-21` = 9 765 / 4 727** (last run 10-16); `insp_fallback` keyed to **2026-10-24**, SitRep **N°163**, `pdf_url .../SitRep_MVEBDB_163_24_10_2026.pdf`; new `insp_gap_fallbacks` for **2026-10-20 (N°159)**, **2026-10-22 (N°161)**, **2026-10-23 (N°162)** and **2026-10-24 (N°163)**, with the old **2026-10-07 (N°146)** / **2026-10-08 (N°147)** entries still carrying the parser sentinel `"4"` / `"2"`; **no new `github_parser_conflicts` after 2026-10-11** |
| `data/spread-summaries/spread_summary.json` | **L1068 DRC national record** — INSP SitRep narratives for reporting days **19 → 24 October** (new-case counts, provincial splits, community-vs-CTE death splits, daily samples analysed and positivity, cumulative totals), and **WHO external situation report 23, data as of 19 October 2026**; **L2131** Ituri and **L6420** Nord-Kivu provincial records for the same days; **L8–L1059 `report_history`** (INSP items with `date_report` running unbroken **2026-10-20 → 2026-10-25**, i.e. D+1 every day; an **AfroWHO** item at `date_report 2026-10-19`) |
| `data/npi-summaries/npi_summary.json` | **L938** alert → verification → validation → investigation → transfer for reporting days **19–24 October**; **L2070** national contact follow-up, same days; **L3043** Ituri safe-burial alerts, burials and post-mortem swabs; **L15261** North Kivu burial alerts, burials, swabs, carried-over alerts and IPC rings; **L3966** provincial laboratory throughput and positivity; **L16343** NK IPC/WASH assessments; **L17031** NK community-alert notification; **L20421/L20924** Tshopo, **L22436** Haut-Uélé, **L24028** Bas-Uélé community alerts |
| `data/context-summaries/context_summary.json` | **L30514/L31601/L33366/L36571** the **Tshopo / Bafwasende** blockages (threats 21 Oct, aggressions and threats 22 Oct, a community relay's house burned at PK 15 on the Buta road 22 Oct, household resistance preventing the investigation around the province's 54th confirmed case on 22 and 23 Oct, four confirmed cases lost to view at Bafwasende on 22 Oct and four refusing hospitalisation on 23 Oct); **L30356** Haut-Uélé resistance (a body not swabbed at Wamba 21 Oct; two safe burials not carried out at all 22 Oct); **L11225/L17594/L12614/L10627** points of entry (traveller volumes, 98 % screened, completeness 94 % on 24 Oct, screening-refusal surges of 30 % at Pluto/Mongbwalu on 23 Oct and 39 % at Nzebi on 24 Oct); **L37494** WHO for **19 October**: 26 active laboratories, combined capacity **over 5 000 samples a day**; **L4692** the harmonisation / revision / batch history (last national batch event 30 July) and the last published onset-date completeness figure (3 066 confirmed cases with vital status and date of symptom onset, 3 August); **L38517** NK community opposition to the Bulongo treatment-centre construction lifted on 22 Oct |
| `data/web_research/effectiveness_summary.json` | **L6112** the **late-October responder-pay dispute in Ituri** — an open-ended "grève sèche" at **Nia-Nia (Mambasa)** from Friday 23 October (Radio Okapi 24 Oct) / Thursday 22 October (Actualité.cd 25 Oct) **suspending all activities in the zone including epidemiological surveillance, risk communication and community engagement and infection prevention and control**, after a first strike on 10–11 October and a suspension from 13–19 October following talks with Africa CDC and WHO that resumed on 22 October because no payment had been made; and **Rwampara (Bunia)**, where on 20 October the field providers' collective gave authorities 48 hours to pay after 77 days without bonuses, with surveillance, risk communication, community engagement and logistics affected and payments to community relays blocked; **L2451** the North Kivu province-wide restriction package and the 19 October "Stop Ebola" day; **L6063** MSF's announced closure of the ~100-bed Elikya treatment centre in Bunia on 31 October; **L6004** the Ania reference health centre (Aru, Ituri) closed about a week; **L6034** Kitsombiro and Kasingiri health centres (Alimbongo, Lubero, NK) closed; **L502** NK contact follow-up ~82 % on 22 October |
| `data/web_research/other_findings_summary.json` | **L4190** the Africa CDC / DRC funding-accountability dispute — **72 of 97 implementing structures barred from operating until they justify their spending** (16 Oct), and INSP's 19–20 October response about fund tracing (no lifting recorded); **L4299** the 19 October "Stop Ebola" day as implemented (markets, small shops, filling stations and schools closed, motorcycle taxis scarce across Beni, Butembo, Oicha, Lubero-centre and Kasindi-Lubiriha; socio-economic activity largely halted); **L4020** external corroboration of the 17 October row; **L363** detection-multiplier material (read, **not used numerically** — underreporting task) |
| `data/web_research/acceptance_summary.json` | **L5737** two **clandestine burials** in the Rughenda quarter of Butembo, one on 22 October buried at night; **L5788** confirmed patients leaving or refusing care in three provinces (Bafwasende: of 19 cases recorded in the health zone, three refusing; three escapes in Alimbongo as of 22 Oct; a patient who tested positive escaped at Wapinda); **L5874/L5826** acceptance material (read, not used numerically) |
| `data/pharma-summaries/pharma_summary.json`, `data/web_research/flexible_summary.json` | Scanned; no reporting-timeliness quantity taken from either. **Not used to set any number.** |
| `data/processed/README_bdbv2026_mobility_data.md` + `data/raw/bdbv2026_mobility_data/` | Manifest `checked_at 2026-07-27T00:18:32Z`, **unchanged for a fourteenth run** (review date 2026-09-17, "snapshot unchanged since `checked_at`"); newest layer is an April 2026 relocation matrix and a 2026-06-08 cohort snapshot. Carries **no reporting-timeliness signal**; **never used to quantify delay**. |
| `reasoning/2026-10-20_future-underreporting.md`, `forecasts/future_underreporting/2026-10-20.csv` | The operative prior (no `prior_forecasts/` mount this run). Calibrated against in §6 and revised. |

### 1.1 Data-integrity notes that matter for the arithmetic

1. **The series is still never restated downward row-by-row.** Rows 151–157 are strictly increasing on both metrics: cases 9 552 → 9 637 → 9 704 → 9 765 → 9 816 → 9 876 → 9 964; deaths 4 602 → 4 646 → 4 687 → 4 727 → 4 757 → 4 803 → 4 841. No earlier cumulative is revised anywhere.
2. **But the 21 October row carries the first identified retrospective movement since 30 July, and it is NEGATIVE.** INSP's narrative for the reporting day of 21 October reports **71 new confirmed cases** (Ituri 40, Nord-Kivu 27, Haut-Uélé 4 = 71 ✔, and the day's laboratory line gives exactly 71 positives of 580 samples) and **41 confirmed deaths** (23 community + 18 CTE = 41 ✔) — yet the same report's cumulative totals are **9 765 / 4 727**, and the series' 20 October base is 9 704 / 4 687. 9 704 + 71 = 9 775, ten more than 9 765; 4 687 + 41 = 4 728, one more than 4 727. **The 21 October sitrep therefore absorbs a net retrospective correction of −10 cases and −1 death.** Every other cohort day reconciles exactly: 9 552 + 85 = 9 637 ✔, 9 637 + 67 = 9 704 ✔, 9 765 + 51 = 9 816 ✔, 9 816 + 60 = 9 876 ✔, 9 876 + 88 = 9 964 ✔ (and deaths 4 602 + 44 = 4 646 ✔, 4 646 + 41 = 4 687 ✔, 4 727 + 30 = 4 757 ✔, 4 757 + 46 = 4 803 ✔, 4 803 + 38 = 4 841 ✔). **The processed series is the reference per the task spec**, so week 43's observed six-day increment is **412 cases / 239 deaths**, against a narrative day-sum of 422 / 240.
3. **WHO's weekly report supports the INSP parser's 9 065 over GitHub's 9 066 for 11 October.** External situation report 23 (data as of 19 October) gives **9 637 / 4 646** — the series' 19 October row exactly — and says **572 confirmed cases and 265 confirmed deaths were added since report 22**, implying report 22's totals were 9 637 − 572 = **9 065** and 4 646 − 265 = **4 381**. The one-unit conflict recorded last run (`github_parser_conflicts`, 2026-10-11, GitHub 9 066 retained) is therefore resolved *against* the retained value by an independent source. The series remains the reference; the discrepancy is 0.2 % of a week and changes nothing here.
4. **2026-10-07 and 2026-10-08 still carry blank confirmed-case and confirmed-death cells** (parser sentinel `"4"` / `"2"` in `insp_gap_fallbacks`). They lie two weeks outside the cohort and do not enter any week-43 arithmetic.
5. **The weekly WHO lane has returned.** `report_history` carries an **AfroWHO** item at `date_report 2026-10-19`, and external situation report **23** (data as of 19 October) is summarised in `spread_summary.json`. Report **22** itself is still absent as a document but its totals are recoverable from report 23 (note 3). Hit rate over reports 11–23: present 11, 12, 13 (backfilled at 33 days), 14, 15, 17, 18, 19, 21, 23 = **10 of 13 = 76.9 %**, essentially unchanged, but the **recency** of the lane is much improved.
6. **A metadata label slip, harmless.** The gap fallback for 2026-10-23 has `report_number` 162 but `pdf_url .../SITREP_MVEBDB_163_23_10_2026.pdf`; the 24 October entry is N°163 with the matching file. Recorded, not used.
7. **Provincial reconciliation is exact on all six cohort days.** Provincial confirmations sum to the national daily figure every day (19 Oct 43+33+6+2+1 = 85; 20 Oct 37+29+1 = 67; 21 Oct 40+27+4 = 71; 22 Oct 27+20+4 = 51; 23 Oct 29+28+2+1 = 60; 24 Oct 44+39+5 = 88), community + CTE deaths reconcile every day, and **provincial laboratory positives equal the national confirmations on all six days** — including **Nord-Ubangi, which now has its own provincial laboratory line** (4 samples, 1 positive, 19 October), the gap flagged last run.

---

## 2. Truncation evidence

### 2.1 The anchor covers 6 of the cohort week's 7 days — one day projected

| Day | Cum. cases | Δ cases | Cum. deaths | Δ deaths |
|---|---|---|---|---|
| Sun 18 Oct (week-42 close) | 9 552 | — | 4 602 | — |
| Mon 19 Oct | 9 637 | **+85** | 4 646 | **+44** |
| Tue 20 Oct | 9 704 | **+67** | 4 687 | **+41** |
| Wed 21 Oct | 9 765 | **+61** | 4 727 | **+40** |
| Thu 22 Oct | 9 816 | **+51** | 4 757 | **+30** |
| Fri 23 Oct | 9 876 | **+60** | 4 803 | **+46** |
| Sat 24 Oct | 9 964 | **+88** | 4 841 | **+38** |
| Sun 25 Oct | **not reported** | — | **not reported** | — |

Sums: 85+67 = 152; +61 = 213; +51 = 264; +60 = 324; +88 = **412** = 9 964 − 9 552 ✔. Deaths 44+41 = 85; +40 = 125; +30 = 155; +46 = 201; +38 = **239** = 4 841 − 4 602 ✔.

**Projecting Sunday 25 October** (needed only for §5's implied counts and for the band widths, not for the fractions). Applying the rule the prior adopted after its own miss — lookback no longer than three weeks, and cross-check against a Mon–Fri projection:
* Sunday shares of the week, cases: week 40 59/487 = **12.1 %**, week 41 88/463 = **19.0 %**, week 42 97/486 = **20.0 %**. Using the two post-break weeks (19.5 %): W₄₃ = 412/0.805 = **511.8**, Sunday ≈ 100. Using all three (17.0 %): W₄₃ = 412/0.830 = **496.4**, Sunday ≈ 84.
* Mon–Fri cross-check: Mon–Fri shares were 326/487 = **66.9 %** (w40), 311/463 = **67.2 %** (w41), 349/486 = **71.8 %** (w42), mean **68.6 %**; week 43's Mon–Fri is 324, giving W₄₃ = 324/0.686 = **472**, Sunday ≈ 60. The two methods disagree because **Saturday 24 October already delivered 88 cases (21.4 % of Mon–Sat)**, the largest Saturday since 3 October, so part of the weekend's usual mass has already landed.
* **Central: W₄₃ ≈ 485 cases (Sunday ≈ 73), range 470–515.**
* Deaths: Sunday shares 15.2 % (w40), 19.3 % (w41), 18.6 % (w42); Mon–Fri shares 156/224 = 69.6 %, 167/233 = 71.7 %, 155/221 = 70.1 %, mean **70.5 %**, and week 43's Mon–Fri is 201 ⇒ W₄₃ = 201/0.705 = **285**, Sunday ≈ 46; an 18 % Sunday share on the Mon–Sat 239 gives 239/0.82 = **291**. **Central: W₄₃ ≈ 285 deaths, range 275–295.**

### 2.2 Narrative cross-check of the cohort week, day by day

INSP SitReps N°158–N°163 (`spread_summary.json` L1068):

| Reporting day | New cases | Provincial confirmations (sum) | Community / CTE deaths | Samples / positives |
|---|---|---|---|---|
| Mon 19 Oct | 85 | Ituri 43, NK 33, HU 6, Tshopo 2, **Nord-Ubangi 1** (= 85 ✔) | 29 / 15 = 44 ✔ | 514 / 85 (16.5 %) |
| Tue 20 Oct | 67 | Ituri 37, NK 29, Tshopo 1 (= 67 ✔) | 23 / 18 = 41 ✔ | 462 / 67 (14.5 %) |
| Wed 21 Oct | 71 | Ituri 40, NK 27, HU 4 (= 71 ✔) | 23 / 18 = 41 (series +40 — §1.1 note 2) | 580 / 71 (12.3 %) |
| Thu 22 Oct | 51 | Ituri 27, NK 20, HU 4 (= 51 ✔) | 12 / 18 = 30 ✔ | 545 / 51 (9.4 %) |
| Fri 23 Oct | 60 | NK 29, Ituri 28, HU 2, Tshopo 1 (= 60 ✔) | 31 / 15 = 46 ✔ | 450 / 60 (13.3 %) |
| Sat 24 Oct | 88 | Ituri 44, NK 39, HU 5 (= 88 ✔) | 26 / 12 = 38 ✔ | 512 / 88 (17.2 %) |

Week-43 community deaths 29+23 = 52; +23 = 75; +12 = 87; +31 = 118; +26 = **144**. CTE deaths 15+18 = 33; +18 = 51; +18 = 69; +15 = 84; +12 = **96**. 144 + 96 = **240** against the series' 239 (the −1 of 21 October).

### 2.3 Named items of the cohort week that bear on delay

* **A responder-pay strike suspending surveillance landed inside the cohort week, in the epicentre province.** At **Nia-Nia (Mambasa, Ituri)** field providers launched an open-ended "grève sèche" from **Friday 23 October** (Radio Okapi, 24 Oct) or **Thursday 22 October** (Actualité.cd, 25 Oct), **suspending all activities in the zone including epidemiological surveillance, risk communication and community engagement and infection prevention and control**; the sequence is a first request on 2 October, an ultimatum on 5 October, a first strike on 10–11 October, a suspension from 13–19 October after talks with Africa CDC and WHO, and resumption on 22 October because no payment had been made. At **Rwampara (Bunia, Ituri)** the field providers' collective gave authorities 48 hours to pay on **20 October** after 77 days without bonuses, with surveillance, risk communication, community engagement and logistics affected and **payments to community relays blocked** (`effectiveness_summary.json` L6112). This is the single most important new slowing signal of the run, and unlike last run's institutional terms it is a *named stoppage of the surveillance function itself*.
* **North Kivu's "Stop Ebola" day fell on Monday 19 October — day 1 of the cohort week.** Markets, small shops, filling stations and schools closed and motorcycle taxis were scarce across Beni, Butembo, Oicha, Lubero-centre and Kasindi-Lubiriha, with socio-economic activity largely halted (`other_findings_summary.json` L4299). The surveillance footprint shows it: **NK notified only 191 of 650 expected community alerts (29.4 %) that day**, against 383, 440, 496, 445 and 445 on 20–24 October.
* **The province-wide NK restriction package ran through the whole cohort week** — one-week ban on travellers from Ituri from 19 October, passenger limits, checkpoints, gathering suspensions, funerals capped at 20 family members, and **public administrations on minimum service for one month** (`effectiveness_summary.json` L2451).
* **The partner suspension is unresolved into a second week.** 72 of 97 implementing structures remain barred from operating until they justify their spending; INSP's 19–20 October response concerns fund tracing, not a lifting (`other_findings_summary.json` L4190).
* **A measured verification backlog appeared in North Kivu.** On **23 October** only 3 427 of 4 068 alerts (84.2 %) were verified, **North Kivu counting 626 unverified alerts out of 2 074, including 972 carried over from the previous day** (`npi_summary.json` L938). This is the first explicitly quantified alert backlog in several runs.
* **The daily INSP lane is unbroken and fast.** `report_history` runs `date_report` **2026-10-20 → 2026-10-25** with no gap (files `2026-10-19_INSP_report.pdf` … `2026-10-24_INSP_report.pdf`), i.e. **D+1 ingest every day for the whole cohort week**. The anchor sits at **D−3** against D−2 last run, purely because the 25 October report had not been published or ingested at the cutoff.
* **The weekly WHO lane returned** with external situation report 23 (data as of 19 October), which reproduces the series' 19 October row exactly and reports that **50 of the 66 affected health zones (75.8 %) had at least one new confirmed case in the 21 days 29 September – 19 October**.
* **Laboratory capacity was raised again.** WHO for 19 October: 26 active laboratories, combined reported capacity **over 5 000 samples a day** (`context_summary.json` L37494), against >4 700 as of 4 October.
* **Named blockages persisted and spread in Tshopo.** Threats against the response teams at Bafwasende on 21 October and aggressions as well as threats on 22 October; a community health relay's house set on fire in the Kenge health area at PK 15 on the Buta road on 22 October; **household resistance preventing the investigation around the province's 54th confirmed case on 22 and 23 October**; four confirmed cases lost to view at Bafwasende on 22 October and four still refusing hospitalisation on 23 October (`context_summary.json` L30514, L31601, L33366, L36571).
* **Post-mortem ascertainment was defeated outright on several occasions.** In Haut-Uélé a body could not be swabbed at Wamba on 21 October and **two safe and dignified burials could not be carried out at all on 22 October** (Boma Mangbetu, Legu). In North Kivu two **clandestine burials** took place in the Rughenda quarter of Butembo, one on 22 October at night (`acceptance_summary.json` L5737).
* **Screening refusals surged at Ituri crossings**: 969 of 3 247 travellers (nearly 30 %) refused screening at Pluto (Mongbwalu) on 23 October and 921 of 2 354 (39 %) at Nzebi on 24 October, with overall traveller volumes of 317 301 (23 Oct) and 313 576 (24 Oct) across six provinces at 98 % screened and point-of-entry reporting completeness 94 % (131 of 140) on 24 October.
* **Treatment capacity is being withdrawn in the +1/+2 windows.** MSF announced on 20 October the closure of its ~100-bed Elikya treatment centre in Bunia on **31 October** (it had treated 572 confirmed cases); the Ania reference health centre in Aru territory has been closed about a week after contaminations inside the facility; Kitsombiro and Kasingiri health centres in Alimbongo (Lubero, NK) remain closed after infections among their personnel.
* **Damas (Djugu, Ituri) still has no recorded resumption** of the response suspended from 13 September (`effectiveness_summary.json` L3698 — resumption was made conditional on payment and no resumption is recorded) — a **seventh** cohort week.
* **One clean community-acceptance gain:** NK's community opposition to the construction of the Bulongo treatment centre (Mutwanga) was lifted on 22 October.
* **No October-dated national harmonisation or batch reallocation appears anywhere.** A full-text search of `context_summary.json` for October-dated harmonisation / reclassification / retrospective-consolidation language returns only a WHO regional-prioritisation revision of 4 October, which is not a case-count event. The only identified movement is the −10 / −1 of 21 October (§1.1 note 2).
* **The epidemic curve's documentation is now twelve weeks stale**: the last published onset-date completeness figure remains 3 August's 3 066 confirmed cases with vital status and date of symptom onset.

### 2.4 Week-level trajectory (bears on the implied counts in §5, not on the fractions)

| Epi week | Dates | Cum. cases at week end | Δ cases | Cum. deaths | Δ deaths |
|---|---|---|---|---|---|
| 40 | 28 Sep–4 Oct | 8 603 | 487 | 4 148 | 224 |
| 41 | 5–11 Oct | 9 066 | 463 | 4 381 | 233 |
| 42 | 12–18 Oct | 9 552 | **486** | 4 602 | **221** |
| 43 | 19–25 Oct | 9 964 *(Sat)* | **412 in 6 days ≈ 485 projected** | 4 841 *(Sat)* | **239 in 6 days ≈ 285 projected** |

Cases: 412/6 = **68.7/day** against week 42's 486/7 = **69.4/day** — flat; the projected week is 485/486 = **0.998**. Deaths: 239/6 = **39.8/day** against 221/7 = **31.6/day** — **+26 %**, and the projected week 285/221 = **1.29**. **g ≈ 1.00 for cases; the death flow jumped.** §5 treats the death jump as partly real and partly retrospective attribution of earlier deaths, and flags it as this run's main internal-consistency problem.

---

## 3. Arithmetic — how big and how fast is the delayed stream?

### 3.1 Batch / retrospective component

No October-dated national reallocation appears in the repository (§2.3); the only identified movement in the cohort week is the **−10 cases / −1 death** absorbed on 21 October (§1.1 note 2). Updated weeks 30–43 identified batch share (numerators from the prior, extended by the new negative term; denominators extended with week 42 = 486/221 and week 43's **observed six-day** 412/239):

**cases** (269 − 10) / (7 129 + 412) = **259 / 7 541 = 3.435 %** (prior run: 269/7 129 = 3.773 %)
**deaths** (206 − 1) / (3 635 + 239) = **205 / 3 874 = 5.292 %** (prior run: 206/3 635 = 5.667 %)
(checks: 7 541 × 0.0344 = 259.4 ✔; 3 874 × 0.0529 = 204.9 ✔)

**Ratio deaths : cases = 5.292 / 3.435 = 1.541** (1.459, 1.471, 1.473, 1.481, 1.490, 1.502 on the six preceding runs) — a **seventh consecutive rise**, though this run the rise comes from dilution rather than from new positive death movement. Deaths still backfill about **1.5×** as much as cases; that is the stable empirical anchor for holding more death mass at +2/+3/+4 and for a larger death lump shift.

**The harmonisation lump is now ninety-four days overdue.** 22 July + 94 days = 24 October (9 days to end-July + 31 August + 30 September + 24 October = 94). Nothing lump-like has landed; the one identified retrospective movement of the inter-run period is small and **negative**, which is evidence that reconciliation is happening continuously in small amounts rather than accumulating — see §4.1 judgement call (iii).

### 3.2 Onset → national-report lag, stage by stage, week 42 → week 43

**Front end (`npi_summary.json` L938).** Cohort week:

| Reporting day | Provinces | Alerts | Verified / classified | Validated as suspected | Investigated | Transferred |
|---|---|---|---|---|---|---|
| 19 Oct | 6 | 3 184 | 3 184 (100.0 %) | 556 (17.5 %) | 533 (95.9 %) | 272 (51.0 %) |
| 20 Oct | 7 | 3 856 | 3 643 (94.5 %; 213 left unclassified, 210 in Nord-Ubangi) | 663 (17.5 %) | 656 (98.9 %) | 293 (44.7 %) |
| 21 Oct | 5 | 3 210 | 3 210 assumed (no unverified reported) | 481 (15.0 %) | 469 (97.5 %) | 255 (54.4 %) |
| 22 Oct | 5 | 3 104 | 3 104 (451 + 2 653 = 3 104 ✔) | 451 (14.5 %) | 410 (90.9 %) | 261 (63.7 %) |
| 23 Oct | 5 | 4 068 | **3 427 (84.2 %)**, NK 626 unverified of 2 074 incl. 972 carried over | 549 (13.5 %) | 449 (81.8 %) | 236 (52.6 %) |
| 24 Oct | 4 | 3 023 | 3 023 (424 + 2 599 = 3 023 ✔) | 424 (14.0 %) | 375 (88.4 %) | 237 (63.2 %) |

Week-43 totals, by hand:
* **Alerts** 3 184+3 856 = 7 040; +3 210 = 10 250; +3 104 = 13 354; +4 068 = 17 422; +3 023 = **20 445**, i.e. **3 407.5/day** against week 42's **3 326.9/day** — **+2.4 %**.
* **Verified / classified** 3 184+3 643 = 6 827; +3 210 = 10 037; +3 104 = 13 141; +3 427 = 16 568; +3 023 = **19 591 of 20 445 = 95.82 %**, against week 42's 22 717/23 288 = **97.55 %** — **−1.7 points**, essentially all of it the 23 October North Kivu backlog.
* **Validated as suspected** 556+663 = 1 219; +481 = 1 700; +451 = 2 151; +549 = 2 700; +424 = **3 124** = **520.7/day** against 522.0/day — flat. Validated **share** 3 124/20 445 = **15.28 %** against **15.69 %** — down 0.4 points; the funnel's selectivity is broadly unchanged.
* **Investigation of validated suspects** 533+656 = 1 189; +469 = 1 658; +410 = 2 068; +449 = 2 517; +375 = **2 892 of 3 124 = 92.57 %**, against week 42's **97.78 %** — **−5.2 points, the largest single conversion-rate move of the week**. 232 validated suspects were not investigated (85 in NK and 12 in Ituri on 23 October; 34 NK and 15 Ituri on 24 October).
* **Transfers** 272+293 = 565; +255 = 820; +261 = 1 081; +236 = 1 317; +237 = **1 554 of 2 892 investigated = 53.73 %**, against week 42's **48.00 %** — **+5.7 points**, the best week for the cascade's named weakest link in several runs.

**Middle (sample → result), `npi_summary.json` L3966 and the national lines at `spread_summary.json` L1068.** All six cohort days have laboratory lines, and provincial positives equal national confirmations every day.
19 Oct: 514 analysed / 85 positive (16.5 %) — Ituri 278→43, NK 199→33, HU 24→6, Tshopo 7→2, **Nord-Ubangi 4→1**, Bas-Uélé 2→0.
20 Oct: 462 / 67 (14.5 %) — Ituri 227→37, NK 209→29, Tshopo 7→1.
21 Oct: 580 / 71 (12.3 %) — Ituri 272→40, NK (Beni+Butembo) 278→27, HU 23→4, Tshopo 5, Bas-Uélé 2.
22 Oct: 545 / 51 (9.4 %) — Ituri 232→27, NK 278→20, HU 21→4, Tshopo 12, Bas-Uélé 2.
23 Oct: 450 / 60 (13.3 %) — Ituri 225→28, NK 179→29, HU 5→2, Tshopo 13→1.
24 Oct: 512 / 88 (17.2 %) — Ituri 257→44, NK 229→39, HU 18→5, Bas-Uélé 8.

* Six-day totals: 514+462 = 976; +580 = 1 556; +545 = 2 101; +450 = 2 551; +512 = **3 063 samples**; positives 85+67 = 152; +71 = 223; +51 = 274; +60 = 334; +88 = **422** ⇒ **510.5 samples/day at 422/3 063 = 13.78 % positivity**, against week 42's **449.6/day at 15.41 %**.
* **Throughput +13.5 % with positivity down 1.63 points** — under the "always pair throughput with positivity" rule this is a **strongly widening net**, the clearest such reading since week 41.
* **Specimens per validated suspected case rose to 3 063/3 124 = 0.980**, against week 42's **0.861** — the validation → sampling queue that was re-accumulating last run has **drained**. This reverses last run's slowing term.
* **Capacity is still far from binding.** WHO for 19 October: 26 active laboratories, combined reported capacity **>5 000 samples a day**; week-43 throughput is 510.5/5 000 = **≈ 10.2 %** of it.
* **The result → national-sitrep step has no measurable lag**: provincial positives equal the day's national confirmations on all six days, including the newly-added Nord-Ubangi line.

**Contacts (`npi_summary.json` L2070).** 19 Oct 24 679/31 725 = 77.8 %; 20 Oct 24 017/30 130 = 79.7 %; 21 Oct 28 615/33 736 = 84.8 %; 22 Oct 25 005/28 067 = 89.1 %; 23 Oct 32 023/36 218 = 88.4 %; 24 Oct 32 697/37 552 = 87.1 %.
* Mean = (77.8+79.7+84.8+89.1+88.4+87.1)/6 = 506.9/6 = **84.48 %**, against week 42's **78.95 %** — **+5.5 points**, the largest clean improvement of the week, though still below the 95 % threshold INSP restates daily.
* Denominator mean = 197 428/6 = **32 904.7** against 33 610.9 (−2.1 %), on five to seven transmitting provinces.
* Press corroboration: Actualité.cd (25 October) citing NK provincial response data for 22 October gives 15 974 of 19 511 active contacts followed, about 82 % — consistent with the national table.

**Community alerts.** North Kivu notification of expected community alerts (`npi_summary.json` L17031): 191/650 = 29.4 % (19 Oct), 383/650 = 58.9 % (20 Oct), 440/650 = 67.7 % (21 Oct), 496/650 = 76.3 % (22 Oct), 445/650 = 68.5 % (23 Oct), 445/650 = 68.5 % (24 Oct). Mean = (29.4+58.9+67.7+76.3+68.5+68.5)/6 = 369.3/6 = **61.55 %**, against week 42's **64.36 %** — **−2.8 points**, entirely attributable to the 19 October shutdown day; the last five days average 68.0 %.

**Death ascertainment.**
* **Community-death share of confirmed deaths fell again: week 43 = 144/240 = 60.00 %**, against **135/221 = 61.09 %** in week 42 and 67.38 % in week 41. The intra-CTE share — the fastest, same-day-attributable lane — rose **38.91 % → 40.00 %**. A third consecutive favourable move, but a small one.
* **Ituri post-mortem swab coverage (`npi_summary.json` L3043).** 19 Oct 115 burial alerts (6 carried over), 85 burials (73.9 %), 86 of 104 bodies swabbed (82.7 %), 21 failed burials; 20 Oct 86 (9), 54 (62.8 %), 53 of 71 (74.6 %), 22 failed; 21 Oct 87, 51 (58.6 %), 50 of 70 (71.4 %), 23 failed, 13 carried over; 22 Oct 76 (13), 47 (61.8 %), swab count not published; 23 Oct 71 (11), 47 (66.2 %), 47 bodies swabbed; 24 Oct 78 (8), 56 (71.8 %), 56 bodies swabbed, 22 of 78 (28.2 %) not carried out, resistance recorded at Bambu, Mangala and Fataki.
 Six-day totals: alerts 115+86 = 201; +87 = 288; +76 = 364; +71 = 435; +78 = **513**; burials 85+54 = 139; +51 = 190; +47 = 237; +47 = 284; +56 = **340**. **Burial coverage = 340/513 = 66.28 %** against week 42's **67.20 %** — essentially flat (−0.9 points). Swabs are published on five of six days: 86+53 = 139; +50 = 189; +47 = 236; +56 = **292** against those days' 437 alerts = **66.82 %**, against week 42's 488/686 = **71.14 %** — **−4.3 points**. The drop sits on 20–21 October (53/86 and 50/87); on **23 and 24 October every body reached was swabbed** (47 of 47, 56 of 56).
* **North Kivu (`npi_summary.json` L15261).** 19 Oct: 53 alerts plus 40 carried over, 48 burials, **52 swabs**, 44 carried over, one body not swabbed; 20 Oct: 67, 53 burials, **66 swabs**, 57 carried over; 21 Oct: 76, 64 burials, **64 swabs**, 45 carried over; 22 Oct: 61, 61 burials, **59 swabs**; 23 Oct: 64, 57 burials, **60 swabs**, IPC rings 29 of 51 (56.9 %); 24 Oct: 61, 53 burials, **61 swabs**, 50 carried over, IPC rings 14 of 22 (63.6 %). **Swabbing met or exceeded burials on five of six days** — the NK death-confirmation lane keeps functioning — but the carried-over body queue (44, 57, 45, …, 50) sits a little above week 42's 40–47.
* **Pulling the other way:** two clandestine burials at Butembo (one at night on 22 October); a body not swabbed at Wamba (HU) on 21 October and two burials not carried out at all on 22 October; the Ituri strike bearing directly on the partner-implemented safe-burial and swabbing teams; and a fourteenth consecutive week with **no positive** retrospective death reallocation.

**Direct measured onset→report intervals anywhere in the repo:** unchanged — Uganda's last case 6 days from symptoms to report; Kenya's imported case 2 days from sampling to reported confirmation; the outbreak-origin back-calculation (transmission onset 19 April, WHO alert 5 May = 16 days, laboratory confirmation 14 May = 25 days). Used only as outer brackets on the median in §4.4; none is representative of a rural Congolese occurrence week.

### 3.3 What the permitted evidence does NOT let me assess

* **No line-level onset-date data exist in the repo**, and the last published onset-date completeness figure is **3 August** (3 066 confirmed cases with vital status and onset date against a cumulative of 3 874 = **79.1 %**), now twelve weeks stale. The onset→report distributions in §4 are **inferred from pipeline stages, not measured**.
* **No test turnaround-time distribution is published.** The laboratory stage can be bounded only by throughput, positivity, specimens-per-suspect, capacity utilisation and the fact that provincial positives equal national confirmations same-day.
* **No revision history of past weekly increments exists.** The cumulative series is never restated row-by-row, so I cannot measure how much a given *occurrence* week's count grew after the fact. The 21 October −10/−1 discrepancy is the only directly observable reconciliation event, and it is a net, not a gross, figure.
* **No breakdown of confirmations by occurrence week** is published, so report-date increments are the only weekly quantity available and the cohort size must be inferred (§5).
* **Sunday 25 October is unobserved**, so one seventh of the cohort week's reporting days is a projection (§2.1), and the two defensible projection methods differ by 40 cases.
* **The surveillance effect of the Ituri strike cannot be sized.** I know it suspends epidemiological surveillance at Nia-Nia from 22/23 October and threatens it at Rwampara from 20 October; I do not know how many teams stopped, in which health areas, or for how long. The same is true of the partner suspension (72 of 97 structures) and NK's minimum-service order.
* **Bafwasende's blocked investigations cannot be sized**, and nor can the two clandestine burials' wider prevalence.
* **Sud-Ubangi, Nord-Ubangi and Bas-Uélé transmit alert data only intermittently** (four to seven provinces across the six days; 210 Nord-Ubangi alerts left unclassified on 20 October), and **South Kivu still appears in no case table** though it now reports point-of-entry traveller volumes.
* **Nothing in this run is a measurement of the cohort's own backfill.** The quantity being forecast — how an *occurrence* week fills in — is never published. Everything here is a stage-based inference.

---

## 4. The delay distribution actually used

**Construction (unchanged in form from the prior).** Onsets (deaths: dates of death) are taken uniform over the 7 days of week 43 (Mon 19 Oct = day 1 … Sun 25 Oct = day 7). A case with onset on day *d* appears in the horizon-0 report iff its onset→national-report lag *L* ≤ (25 Oct − onset) = 7 − *d*, i.e. windows **6, 5, 4, 3, 2, 1, 0**. Cumulative capture by the end of horizon week +k (cut-off 25 Oct + 7k) uses the window **7k + 7 − d**. All weights are **conditional on the case or death ever being reported as confirmed**. Horizon 0 is cut at `current_week_ending` = 2026-10-25, one day past the anchor; the resulting projection uncertainty is carried in the bands (§4.4), not in the central value.

### 4.1 Case lane — net stage arithmetic, week 42 → week 43

| Stage change, measured | Effect on the case median |
|---|---|
| **Laboratory throughput +13.5 %** (449.6 → 510.5 samples/day) at **positivity −1.63 points** (15.41 % → 13.78 %) — a strongly widening net | **−0.10 d** |
| **Specimens per validated suspect 0.861 → 0.980** — the sampling queue that was re-accumulating has drained | **−0.06 d** |
| **Transfers of investigated suspects 48.00 % → 53.73 %** (+5.7 points), the cascade's named weakest link | **−0.05 d** |
| **Contact follow-up 78.95 % → 84.48 %** (+5.5 points) | **−0.04 d** |
| **Nord-Ubangi integrated into the provincial laboratory table** within three days of becoming the eighth affected province, and provincial positives equal national confirmations on all six days | **−0.03 d** |
| **The weekly WHO lane returned** — external situation report 23 (data as of 19 October) is in the repo and reproduces the 19 October row exactly; laboratory capacity raised to >5 000 samples/day at ~10 % utilisation | **−0.03 d** |
| **INSP daily lane unbroken at D+1** for the whole cohort week (2026-10-24 file ingested 2026-10-25) | **−0.02 d** |
| **Ituri responder-pay strike**: open-ended stoppage at Nia-Nia from 22/23 October explicitly suspending epidemiological surveillance, CREC and IPC; Rwampara's 48-hour ultimatum from 20 October with community-relay payments blocked, after a 13–19 October suspension that resumed because no payment was made | **+0.12 d** |
| **Investigation of validated suspects 97.78 % → 92.57 %** — 232 validated suspects not investigated | **+0.08 d** |
| **Verification 97.55 % → 95.82 %**, with North Kivu holding 626 unverified alerts of 2 074 on 23 October **including 972 carried over from the previous day** | **+0.07 d** |
| **Partner suspension unresolved into a second week** (72 of 97 implementing structures still barred) — charged incrementally, not re-charged in full, because measured throughput did not collapse | **+0.04 d** |
| **NK restriction package in force all week**, including the 19 October "Stop Ebola" shutdown day (NK community-alert notification 29.4 % that day) and public administrations on minimum service for a month | **+0.04 d** |
| **Alert-table coverage thinning**: six, seven, five, five, five and four transmitting provinces on 19–24 October, with 213 alerts left unclassified on 20 October (210 in Nord-Ubangi) | **+0.04 d** |
| **Named blockages persisting and spreading**: Bafwasende threats 21 Oct and aggressions 22 Oct, four confirmed cases lost to view there on 22 Oct and four refusing hospitalisation on 23 Oct, household resistance blocking the investigation around Tshopo's 54th confirmed case on 22 and 23 Oct, a relay's house burned at PK 15, screening refusals of 30 % at Pluto and 39 % at Nzebi, Damas unresumed for a seventh week | **+0.05 d** |
| **NK community-alert notification 64.36 % → 61.55 %** | **+0.02 d** |
| **Treatment capacity withdrawn in the +1/+2 windows**: MSF's Elikya (Bunia, ~100 beds) closing 31 October; Ania (Aru) closed; Kitsombiro and Kasingiri (Alimbongo) closed after staff infections | **+0.03 d** |
| **Net** | **+0.16 d** |

Sum: negatives −0.10 − 0.06 − 0.05 − 0.04 − 0.03 − 0.03 − 0.02 = **−0.33**; positives +0.12 + 0.08 + 0.07 + 0.04 + 0.04 + 0.04 + 0.05 + 0.02 + 0.03 = **+0.49**. **Net +0.16 d.**

*Judgement calls stated.*
(i) **The measured indicators are genuinely split this week** — laboratory throughput, the sampling queue, transfers and contact follow-up all improved materially, while investigation and verification deteriorated materially. I resolve it on the slow side because investigation is the stage immediately upstream of sampling (an uninvestigated validated suspect cannot be sampled at all), and because the verification loss comes with an explicitly counted backlog (972 carried-over alerts) rather than a rate alone.
(ii) **The institutional terms carried last run are charged incrementally, not re-charged.** The prior charged +0.12 d for the partner suspension and +0.08 d for the NK restrictions *prospectively*. They are now in force and the realised week-43 volumes show no collapse (alerts +2.4 %, samples +13.5 %, contacts seen +5.5 points, transfers +5.7 points). Re-charging them at full weight would compound a level effect into a rate change, so they are cut to +0.04 d each. The new, named, surveillance-specific stoppage (the Ituri strike) carries +0.12 d instead.
(iii) **The lump shift is raised only slightly** (0.048 → 0.052), despite the strike and the NK alert backlog, because this run produced the **first identified retrospective movement since 30 July and it is small and negative** (−10 cases, −1 death). That is evidence of continuous small reconciliation rather than of an accumulating lump, and it cuts against the "ninety-four days overdue" reading.
(iv) **Ituri's swab-coverage drop is not extrapolated** (it is charged in the death lane at +0.07 d, not more), per the rule the prior adopted after three successive single-province, single-week deteriorations reverted.
(v) **Sensitivity.** A reader who discounted the three institutional terms entirely (strike +0.12, partner suspension +0.04, NK restrictions +0.04 = +0.20 d) would get a net of **−0.04 d**, a case median of ≈ 7.35 d and a case headline near **0.825** instead of 0.837. That is the least robust number in the case lane.

**Case CDF** (median **7.55 d**, last run 7.39 d). Each anchor of the prior CDF is shifted by 0.16 × the local density f(t) = [F(t+1) − F(t−1)]/2 of the prior (F(−1) := 0), exactly the device the prior used.

Prior F: 0.010, 0.034, 0.080, 0.149, 0.229, 0.313, 0.395, 0.472, 0.543, 0.607, 0.660, 0.706, 0.743, 0.775, 0.803 at t = 0…14; F(21) = 0.896, F(28) = 0.946, F(35) = 0.970.
f(0..14) = 0.0170, 0.0350, 0.0575, 0.0745, 0.0820, 0.0830, 0.0795, 0.0740, 0.0675, 0.0585, 0.0495, 0.0415, 0.0345, 0.0300, 0.0207; f(21) = 0.0102; f(28) = 0.0053; f(35) = 0.0034.
(worked: f(4) = (0.313 − 0.149)/2 = 0.0820; f(14) = (F(15) − F(13))/2 with F(15) = 0.803 + (0.896 − 0.803)/7 = 0.8163 ⇒ (0.8163 − 0.775)/2 = 0.0207.)

F(0) = 0.010 − 0.00272 = **0.0073**; F(1) = 0.034 − 0.0056 = **0.0284**; F(2) = 0.080 − 0.0092 = **0.0708**; F(3) = 0.149 − 0.01192 = **0.13708**; F(4) = 0.229 − 0.01312 = **0.21588**; F(5) = 0.313 − 0.01328 = **0.29972**; F(6) = 0.395 − 0.01272 = **0.38228**; F(7) = 0.472 − 0.01184 = **0.46016**; F(8) = 0.543 − 0.0108 = **0.5322**; F(9) = 0.607 − 0.00936 = **0.59764**; F(10) = 0.660 − 0.00792 = **0.65208**; F(11) = 0.706 − 0.00664 = **0.69936**; F(12) = 0.743 − 0.00552 = **0.73748**; F(13) = 0.775 − 0.0048 = **0.7702**; F(14) = 0.803 − 0.00331 = **0.7997**; F(21) = 0.896 − 0.00163 = **0.8944**; F(28) = 0.946 − 0.00085 = **0.9452**; F(35) = 0.970 − 0.00054 = **0.9695**.

Median check: 0.5 lies between F(7) = 0.46016 and F(8) = 0.5322 → 7 + 0.03984/0.07204 = **7.553 d** ✔.
Daily increments 0.021, 0.042, 0.066, 0.079, 0.084, 0.083, 0.078, 0.072, 0.065, 0.054, 0.047, 0.038, 0.033, 0.029 — unimodal with the mode at days 4–5 ✔.

* **horizon 0** = (1/7)[F(6)+F(5)+F(4)+F(3)+F(2)+F(1)+F(0)] = (1/7)(0.38228+0.29972+0.21588+0.13708+0.07080+0.02840+0.00728) = 1.14144/7 = **0.1630629**
* cum by +1 = (1/7)[F(13)…F(7)] = (1/7)(0.7702+0.73748+0.69936+0.65208+0.59764+0.5322+0.46016) = 4.44912/7 = **0.6355886** → incremental +1 = **0.4725257**
* cum by +2 = (1/7)[F(20)…F(14)]; step (0.8944 − 0.7997)/7 = 0.0135286/day gives F(15..20) = 0.8132286, 0.8267571, 0.8402857, 0.8538143, 0.8673429, 0.8808714; sum with F(14) = 5.8820000 ⇒ **0.8402857** → incremental +2 = **0.2046971**
* cum by +3 = (1/7)[F(27)…F(21)]; step (0.9452 − 0.8944)/7 = 0.0072571/day; sum 6.4132000 ⇒ **0.9161714** → incremental +3 = **0.0758857**
* cum by +4 = (1/7)[F(34)…F(28)]; step (0.9695 − 0.9452)/7 = 0.0034714/day; sum 6.6893000 ⇒ **0.9556143** → incremental +4 = **0.0394429**; **beyond +4 = 0.0443857**
* Check: 0.1630629 + 0.4725257 + 0.2046971 + 0.0758857 + 0.0394429 + 0.0443857 = **1.0000000** ✔

**Lump shift.** δ = **0.052** moved out of +1 into the later horizons in proportions (0.55, 0.30, 0.15): +2 (+0.0286), +3 (+0.0156), +4 (+0.0078). Last run 0.048.
*Raised because:* the Ituri strike is an activity-stops-then-restarts-and-discharges mechanism; North Kivu carried 972 unverified alerts into 23 October; 232 validated suspects went uninvestigated; the partner suspension is into a second week; the harmonisation lump is 94 days overdue.
*Held to a small raise because:* the one identified retrospective movement of the week was −10 cases / −1 death, i.e. continuous small reconciliation, not accumulation; the WHO weekly lane returned and corroborated the series exactly; the laboratory queue drained and the network runs at ~10 % of a >5 000/day capacity, so there is ample headroom to absorb catch-up smoothly.

**Cases (DRC): w = (0.163, 0.421, 0.233, 0.091, 0.047), beyond +4 = 0.044**
(unrounded 0.1630629, 0.4205257, 0.2332971, 0.0914857, 0.0472429, 0.0443857; Σ = 1.0000000 ✔ — 0.1630629+0.4205257 = 0.5835886; +0.2332971 = 0.8168857; +0.0914857 = 0.9083714; +0.0472429 = 0.9556143; +0.0443857 = 1.0000000)

### 4.2 Death lane — net stage arithmetic, week 42 → week 43

The death lane inherits the **shared front-end net of +0.16 d** (§4.1) and adds death-specific terms:

| Death-specific change, measured | Effect |
|---|---|
| **Community-death share 61.09 % → 60.00 %** (144 of 240); intra-CTE share **38.91 % → 40.00 %** — a third consecutive shift toward same-day attribution inside treatment centres, but a small one | **−0.04 d** |
| **North Kivu swabbing met or exceeded burials on five of six days** (52/48, 66/53, 64/64, 59/61, 60/57, 61/53) | **−0.05 d** |
| **Deaths-sourced positives reported same-day** in every provincial laboratory line, provincial positives equalling national confirmations on all six days | **−0.02 d** |
| **Ituri swab coverage of burial alerts 71.14 % → 66.82 %** (292 of 437 on the five days with published swab counts), burial coverage 67.20 % → 66.28 %, 21–23 failed burials a day on 19–21 October and 22 of 78 on 24 October, resistance at Bambu, Mangala and Fataki — charged moderately because every body *reached* was swabbed on 23 and 24 October | **+0.07 d** |
| **The Ituri strike bears hardest on the burial and swabbing teams**, which are overwhelmingly partner-implemented, and on the community relays whose payments are blocked | **+0.06 d** |
| **Clandestine burials**: two in the Rughenda quarter of Butembo, one at night on 22 October — bodies leaving the safe-burial system entirely | **+0.04 d** |
| **Haut-Uélé resistance defeated ascertainment**: a body not swabbed at Wamba on 21 October; two safe burials not carried out at all on 22 October | **+0.03 d** |
| **North Kivu's carried-over burial-alert queue 44–57** against week 42's 40–47; IPC rings opened 56.9 % (23 Oct) and 63.6 % (24 Oct) | **+0.03 d** |
| **Fourteenth consecutive week with no positive retrospective death reallocation**; deaths : cases identified-batch ratio up again, 1.502 → **1.541** | **+0.03 d** |
| **Death-specific net** | **+0.13 d** |

Death-specific sum: negatives −0.04 − 0.05 − 0.02 = **−0.11**; positives +0.07 + 0.06 + 0.04 + 0.03 + 0.03 + 0.03 = **+0.26**. Net **+0.13 d**. **Total death-lane shift = +0.16 + 0.13 = +0.29 d.**

*Judgement call stated.* The death lane's measured indicators are, unusually, net-negative this week: the only clean improvements are a 1.1-point shift in the community-death share and NK's swab-vs-burial balance, against a 4.3-point fall in Ituri's swab coverage, two clandestine burials, two burials defeated outright in Haut-Uélé, and a strike aimed squarely at the burial teams. I nonetheless hold the Ituri term at +0.07 d rather than higher, because on the two most recent days every body reached was swabbed and burial coverage was essentially flat — the prior's lesson about extrapolating single-province, single-week deteriorations. A reader who dropped the strike and clandestine-burial terms would get +0.19 d overall and a death headline near **0.886** instead of 0.893.

**Death CDF** (median **9.62 d**, last run 9.33 d). Same device, shift 0.29 × the prior's local density.
Prior F: 0.008, 0.025, 0.052, 0.094, 0.153, 0.221, 0.291, 0.359, 0.423, 0.482, 0.536, 0.585, 0.627, 0.663, 0.696 at t = 0…14; F(21) = 0.831, F(28) = 0.897, F(35) = 0.933.
f(0..14) = 0.0125, 0.0220, 0.0345, 0.0505, 0.0635, 0.0690, 0.0690, 0.0660, 0.0615, 0.0565, 0.0515, 0.0455, 0.0390, 0.0345, 0.0261429; f(21) = 0.0143571; f(28) = 0.0072857; f(35) = 0.0051429.

F(0) = 0.008 − 0.003625 = **0.004375**; F(1) = 0.025 − 0.00638 = **0.01862**; F(2) = 0.052 − 0.010005 = **0.041995**; F(3) = 0.094 − 0.014645 = **0.079355**; F(4) = 0.153 − 0.018415 = **0.134585**; F(5) = 0.221 − 0.02001 = **0.20099**; F(6) = 0.291 − 0.02001 = **0.27099**; F(7) = 0.359 − 0.01914 = **0.33986**; F(8) = 0.423 − 0.017835 = **0.405165**; F(9) = 0.482 − 0.016385 = **0.465615**; F(10) = 0.536 − 0.014935 = **0.521065**; F(11) = 0.585 − 0.013195 = **0.571805**; F(12) = 0.627 − 0.01131 = **0.61569**; F(13) = 0.663 − 0.010005 = **0.652995**; F(14) = 0.696 − 0.0075814 = **0.6884186**; F(21) = 0.831 − 0.0041636 = **0.8268364**; F(28) = 0.897 − 0.0021129 = **0.8948871**; F(35) = 0.933 − 0.0014914 = **0.9315086**.

Median check: 0.5 lies between F(9) = 0.465615 and F(10) = 0.521065 → 9 + 0.034385/0.05545 = **9.620 d** ✔.

* horizon 0 = (1/7)(0.27099+0.20099+0.134585+0.079355+0.041995+0.01862+0.004375) = 0.75091/7 = **0.1072729**
* cum +1 = (1/7)(0.652995+0.61569+0.571805+0.521065+0.465615+0.405165+0.33986) = 3.572195/7 = **0.5103136** → incremental **0.4030407**
* cum +2: step (0.8268364 − 0.6884186)/7 = 0.0197740/day gives F(15..20) = 0.7081926, 0.7279666, 0.7477406, 0.7675146, 0.7872886, 0.8070626; sum with F(14) = 5.2341842 ⇒ **0.7477406** → incremental **0.2374270**
* cum +3: step (0.8948871 − 0.8268364)/7 = 0.0097215/day; sum 5.9920063 ⇒ **0.8560009** → incremental **0.1082603**
* cum +4: step (0.9315086 − 0.8948871)/7 = 0.0052316/day; sum 6.3740733 ⇒ **0.9105819** → incremental **0.0545810**; **beyond +4 = 0.0894181**
* Check: 0.1072729 + 0.4030407 + 0.2374270 + 0.1082603 + 0.0545810 + 0.0894181 = **1.0000000** ✔

**Lump shift (deaths): δ = 0.056** out of +1 into +2 (+0.0308), +3 (+0.0168), +4 (+0.0084) — up from last run's 0.052 for the same reasons as the case lane, and held above the case lane's 0.052 because the deaths : cases identified-batch ratio rose for a seventh consecutive run to **1.541**, because this is a fourteenth week with no positive retrospective death movement, and because the strike, the carried-over NK body queue and the clandestine burials all bear on the post-mortem lane.

**Deaths (DRC): w = (0.107, 0.347, 0.268, 0.125, 0.063), beyond +4 = 0.089**
(unrounded 0.1072729, 0.3470407, 0.2682270, 0.1250603, 0.0629810, 0.0894181; Σ = 1.0000000 ✔ — 0.1072729+0.3470407 = 0.4543136; +0.2682270 = 0.7225406; +0.1250603 = 0.8476009; +0.0629810 = 0.9105819; +0.0894181 = 1.0000000)

### 4.3 Mapping the PMF to the reported quantities (medians)

`unreported_this_week = 1 − w0`; `late_report_+k = w_k`; `still_unreported_+k = 1 − Σ_{j≤k} w_j`; and identically `still_+4 = tail`.

**DRC cases:** 1 − 0.1630629 = **0.837**; late +1 **0.421**, +2 **0.233**, +3 **0.091**, +4 **0.047**; still +1 = 0.8369371 − 0.4205257 = **0.416**, +2 = 0.4164114 − 0.2332971 = **0.183**, +3 = 0.1831143 − 0.0914857 = **0.092**, +4 = 0.0916286 − 0.0472429 = **0.044**.
*Cross-check:* 0.421 + 0.233 + 0.091 + 0.047 + 0.044 = 0.836 against 0.837 — a **0.001 rounding gap**. On the unrounded values 0.4205257 + 0.2332971 + 0.0914857 + 0.0472429 + 0.0443857 = **0.8369371** = `unreported` exactly ✔. Still chain 0.837 → 0.416 → 0.183 → 0.092 → 0.044, non-increasing ✔.

**DRC deaths:** 1 − 0.1072729 = **0.893**; late +1 **0.347**, +2 **0.268**, +3 **0.125**, +4 **0.063**; still +1 = 0.8927271 − 0.3470407 = **0.546**, +2 = 0.5456864 − 0.2682270 = **0.277**, +3 = 0.2774594 − 0.1250603 = **0.152**, +4 = 0.1523991 − 0.0629810 = **0.089**.
*Cross-check:* 0.347 + 0.268 + 0.125 + 0.063 + 0.089 = 0.892 against 0.893 — a 0.001 rounding gap; exact on the unrounded values (0.3470407+0.2682270+0.1250603+0.0629810+0.0894181 = 0.8927271) ✔. Still chain 0.893 → 0.546 → 0.277 → 0.152 → 0.089, non-increasing ✔.

### 4.4 Interval construction and the dependence assumed

Two latent factors, assumed independent of each other.

**Factor S — pipeline speed.** Five internally coherent scenarios, each a valid PMF summing to 1, placed at the 5th / 25th / 50th / 75th / 95th percentiles. Their spread is set by the range of onset→report medians the in-repo evidence permits: at the fast end Uganda's measured 6-day interval and Kenya's 2-day confirmation (both urban, high-attention single-case detections); at the slow end the outbreak-origin back-calculation (16 d to alert, 25 d to laboratory confirmation), the 33-day weekly-report backfill of report 13 and the 51-day absence of report 16. Scenario PMFs are obtained by interpolating the prior run's scenario ladder in median-delay space and applying this run's lump shift.

**The bands are about 6 % wider than last run** for one specific, mechanical reason: the horizon-0 window now contains **one projected reporting day** (Sunday 25 October) instead of none, and §2.1 shows the two defensible projection methods differ by 40 cases (≈ 8 % of the week). That restores the band width roughly to the 2026-10-13 level (0.183 against 0.181 then and 0.172 last run).

| Scenario (cases) | median delay | w0 | w+1 | w+2 | w+3 | w+4 | tail |
|---|---|---|---|---|---|---|---|
| fast (5th) | ≈ 5.3 d | 0.267 | 0.457 | 0.165 | 0.061 | 0.028 | 0.022 |
| fast-50 (25th) | ≈ 6.3 d | 0.220 | 0.444 | 0.194 | 0.074 | 0.037 | 0.031 |
| median | 7.55 d | 0.163 | 0.421 | 0.233 | 0.091 | 0.047 | 0.044 |
| slow-50 (75th) | ≈ 9.0 d | 0.129 | 0.381 | 0.257 | 0.112 | 0.060 | 0.061 |
| slow (95th) | ≈ 11.1 d | 0.084 | 0.331 | 0.282 | 0.136 | 0.077 | 0.090 |

| Scenario (deaths) | median delay | w0 | w+1 | w+2 | w+3 | w+4 | tail |
|---|---|---|---|---|---|---|---|
| fast (5th) | ≈ 6.7 d | 0.203 | 0.413 | 0.196 | 0.086 | 0.046 | 0.056 |
| fast-50 (25th) | ≈ 8.1 d | 0.155 | 0.378 | 0.234 | 0.107 | 0.056 | 0.070 |
| median | 9.62 d | 0.107 | 0.347 | 0.268 | 0.125 | 0.063 | 0.089 |
| slow-50 (75th) | ≈ 11.3 d | 0.089 | 0.297 | 0.276 | 0.142 | 0.078 | 0.118 |
| slow (95th) | ≈ 13.6 d | 0.058 | 0.242 | 0.289 | 0.163 | 0.092 | 0.156 |

Each row sums to 1.000, verified by hand (cases slow: 0.084+0.331 = 0.415; +0.282 = 0.697; +0.136 = 0.833; +0.077 = 0.910; +0.090 = 1.000 ✔. deaths fast: 0.203+0.413 = 0.616; +0.196 = 0.812; +0.086 = 0.898; +0.046 = 0.944; +0.056 = 1.000 ✔).
Along S, `unreported_this_week` and every `still_unreported_+k` move **together and monotonically**, which is what guarantees `still_unreported` is non-increasing in k **at every quantile column**. Along S, `late_report_+1` moves in the **opposite** direction to `late_report_+2..+4`.

Derived S-ladder values (cases): `unreported` 0.733 / 0.780 / 0.837 / 0.871 / 0.916; `still_+1` 0.276 / 0.336 / 0.416 / 0.490 / 0.585; `still_+2` 0.111 / 0.142 / 0.183 / 0.233 / 0.303; `still_+3` 0.050 / 0.068 / 0.092 / 0.121 / 0.167; `still_+4` 0.022 / 0.031 / 0.044 / 0.061 / 0.090.
(deaths): `unreported` 0.797 / 0.845 / 0.893 / 0.911 / 0.942; `still_+1` 0.384 / 0.467 / 0.546 / 0.614 / 0.700; `still_+2` 0.188 / 0.233 / 0.277 / 0.338 / 0.411; `still_+3` 0.102 / 0.126 / 0.152 / 0.196 / 0.248; `still_+4` 0.056 / 0.070 / 0.089 / 0.118 / 0.156.

**Factor L — lump timing.** The timing of a retrospective reconciliation event (the 22 July event alone moved +272 cases / +174 deaths in one step; the lump is now 94 days overdue; the Ituri strike and North Kivu's 972 carried-over alerts are backlog mechanisms). L shifts δ of mass between +1 and (+2, +3, +4) in the proportions (0.55, 0.30, 0.15), **leaving w0 and the tail unchanged**, with **δ = ±0.072 for cases and ±0.082 for deaths** at its 12.5th/87.5th points (probability 0.25 / 0.50 / 0.25 on L−/L0/L+), up only slightly from ±0.070 / ±0.080 last run — the small raise is the counterpart of §4.1 judgement call (iii). Var(L) = 2 × 0.25 × δ² = 0.5δ², so σ_L = δ√0.5: **cases 0.0509117, deaths 0.0579828**. Because L leaves w0 and the tail untouched, it does **not** affect `unreported_this_week` or `still_unreported_+4`. On `still_+k` the L-induced shift is δ (k = 1), 0.45δ (k = 2), 0.15δ (k = 3), 0 (k = 4); on `late_+k` it is δ, 0.55δ, 0.30δ, 0.15δ.

**Assembly.**
* `unreported_this_week` and `still_unreported_+4`: read straight off the S ladder, interpolated between the five anchors **linearly in the standard-normal quantile z** (z = −1.645, −1.282, −1.036, −0.842, −0.674, −0.524, −0.385, −0.253, −0.126, 0, …, +1.645).
* `still_unreported_+1/+2/+3`: the same S ladder, with deviations from the median scaled by the S⊕L variance inflation √(1 + σ²_{L,eff}/σ²_S) — **cases 1.1375, 1.0743, 1.0228**; **deaths 1.1681, 1.0715, 1.0190**.
 (Worked: cases +1, σ_S = (0.585 − 0.276)/3.29 = 0.309/3.29 = 0.0939210; σ_L = 0.0509117; ratio = √(1 + 0.542063²) = √1.293832 = **1.1375**. Deaths +1, σ_S = (0.700 − 0.384)/3.29 = 0.0960486; σ_L = 0.0579828; ratio = √(1 + 0.603683²) = √1.364433 = **1.1681**.)
* `late_report_+k`: **marginal** quantiles, median ± z·σ with σ = √(σ²_S + σ²_{L,eff}).
 (Cases +1: σ_S = (0.457 − 0.331)/3.29 = 0.0382979, σ_{L,eff} = 0.0509117, σ = √(0.00146673 + 0.00259200) = **0.0637082**; +2: 0.0355623 ⊕ 0.0280014 = **0.0452632**; +3: 0.0227964 ⊕ 0.0152735 = **0.0274401**; +4: 0.0148936 ⊕ 0.0076368 = **0.0167374**. Deaths +1: 0.0519757 ⊕ 0.0579828 = **0.0778683**; +2: 0.0282675 ⊕ 0.0318905 = **0.0426151**; +3: 0.0234043 ⊕ 0.0173948 = **0.0291606**; +4: 0.0139818 ⊕ 0.0086974 = **0.0164660**.)

*Worked examples of single CSV cells, so the reader can reproduce any of them.*
**Cases `unreported_this_week`, `lo80`** (10th percentile, z = −1.282): the S anchors at z = −1.645 and z = −0.674 are 0.733 and 0.780, slope = 0.047/0.971 = 0.0484037 per unit z; value = 0.733 + (1.645 − 1.282) × 0.0484037 = 0.733 + 0.017571 = **0.751**.
**Cases `still_unreported_+1`, `hi30`** (65th percentile, z = +0.385): inflated anchors at z = 0 and z = +0.674 are 0.41641 and 0.41641 + 1.1375 × (0.490 − 0.41641) = 0.41641 + 0.083720 = 0.500130, slope = 0.083720/0.674 = 0.1242136; value = 0.41641 + 0.385 × 0.1242136 = 0.41641 + 0.047822 = **0.464**.
**Deaths `late_report_+3`, `hi50`** (75th percentile, z = +0.674): 0.1250603 + 0.674 × 0.0291606 = 0.1250603 + 0.019654 = **0.145**.
**Deaths `still_unreported_+4`, `lo50`** (25th percentile, z = −0.674): read straight off the S ladder = **0.070**.

**Stated dependence.** Within a metric, `unreported` and all `still` rows are perfectly rank-correlated through S; `late_+1` is negatively rank-correlated with them through S and positively through L; `late_+2..+4` are positively correlated with the `still` rows through S. The `late_report` rows are therefore **marginals of the joint, not a single scenario read**, which is why the identity holds only approximately across quantile columns (and why the symmetric-normal treatment of the `late` marginals approximates a mildly skewed true marginal). The two metrics are assumed strongly but not perfectly dependent — they share a front end but differ in the post-mortem lane; each metric's rows are internally coherent.

---

## 5. Implied counts (context only, not the deliverable)

Horizon 0 covers the full cohort week, so the PMF `w` is also the full-week report-week weight set. With a geometric occurrence-week trajectory E_v = E_43·g^(v−43), the report-date increment in week 43 equals E_43·Σ_k w_k g^(−k).

* **Cases.** Σ w_k g^(−k) = 0.163 + 0.421/g + 0.233/g² + 0.091/g³ + 0.047/g⁴ = **1.028** at g = 0.95, **0.955** at g = 1.00, **0.893** at g = 1.05. Against the projected week-43 report-date flow of ≈ 485 (§2.1): E_43 ≈ **472** (g = 0.95), **508** (g = 1.00), **543** (g = 1.05). The case report-date flow is flat (486 → ≈485), so **E_43 ≈ 470–545, centre ≈ 508**.
 In hand by 25 October ≈ 0.163 × 508 ≈ **83**; late arrivals ≈ **+1 214, +2 118, +3 46, +4 24** (Σ ≈ 402), with ≈ **22** after +4. (83 + 214 + 118 + 46 + 24 + 22 = 507 ≈ 508 ✔)
* **Deaths.** Σ w_k g^(−k) = 0.107 + 0.347/g + 0.268/g² + 0.125/g³ + 0.063/g⁴ = **0.992** at g = 0.95, **0.910** at g = 1.00, **0.840** at g = 1.05. Against the projected ≈ 285: E_43 ≈ **287** (g = 0.95), **313** (g = 1.00), **339** (g = 1.05). **E_43 ≈ 285–340, centre ≈ 313.**
 In hand ≈ 0.107 × 313 = **33**; late ≈ **+1 109, +2 84, +3 39, +4 20** (Σ ≈ 252), with ≈ **28** after +4. (33 + 109 + 84 + 39 + 20 + 28 = 313 ✔)
* **Reconciliation check — this run's main internal-consistency problem.** The implied cohort ratio 313/508 = **61.6 %** sits far above the reported cumulative case fatality of **48.6 %** (9 964/4 841 = 48.58 %, SitRep N°163) and above the week-43 report-date ratio 239/412 = 58.0 %. Last run the same check was essentially exact (47.5 % against 48.2 %). The cause is the **death flow's 26 % jump** (31.6 → 39.8 deaths/day) against a flat case flow. Two readings are consistent with the evidence and I cannot separate them: (a) genuine acceleration of mortality in the cohort, or (b) **retrospective attribution** — a material share of the 239 deaths reported 19–24 October belongs to *earlier* occurrence weeks, which inflates the week-43 report-date flow relative to its own cohort and makes E_43 an over-estimate. Reading (b) is the more likely of the two given that community deaths confirmed by post-mortem swab are 60 % of the total and that the Ituri/NK burial queues carried bodies over throughout; it would put the true cohort ratio nearer 50 % and E_43 deaths nearer 255. **Reading (b) is also an argument for exactly the delay shape used here** — a long right tail for deaths — so the fractions are not re-tuned on it, but the implied death counts should be read as an upper bound.
* **Caveat.** Σ w_k g^(−k) is sensitive to g, the two lanes have different g, the Sunday projection carries ±8 % on cases, and the sum ignores inflow from occurrence weeks older than −4. **Treat all counts as order-of-magnitude; the deliverable is the fractions.**

---

## 6. Calibration against the 2026-10-20 prior, and what changed

No `prior_forecasts/` mount this run. `reasoning/2026-10-20_future-underreporting.md` and `forecasts/future_underreporting/2026-10-20.csv` are the operative prior.

| | prior (week 42, anchor 18 Oct, 7 of 7 days observed) | this run (week 43, anchor 24 Oct, **6 of 7** days observed) |
|---|---|---|
| anchor share of the cohort week | 100 % / 100 % (measured) | **6 of 7 days; Sunday 25 Oct projected** |
| cases w0 (conditional) | 0.173 | **0.163** |
| deaths w0 | 0.121 | **0.107** |
| cases `unreported_this_week` | 0.827 | **0.837** |
| deaths `unreported_this_week` | 0.879 | **0.893** |
| cases `still_+4` | 0.044 | **0.044** |
| deaths `still_+4` | 0.088 | **0.089** |
| case delay median | 7.39 d | **7.55 d** |
| death delay median | 9.33 d | **9.62 d** |
| deaths : cases identified-batch ratio | 1.502 | **1.541** |
| lump shift, cases / deaths | 0.048 / 0.052 | **0.052 / 0.056** |
| L half-range, cases / deaths | ±0.070 / ±0.080 | **±0.072 / ±0.082** |
| 90 % width, cases `unreported` | 0.172 | **0.183** |
| 90 % width, deaths `unreported` | 0.141 | **0.145** |

**What the prior got right, now observable.**
1. **The case trajectory call was good.** The prior abandoned the "turning down" reading and adopted g ≈ 1.00, implying a week-43 report-date flow near 485 if occurrence was flat. Observed: 412 over six days, projecting **≈ 485**. The case lane came in essentially on the prior's central expectation.
2. **"The missing Sunday is delay, not loss" holds for a ninth time** — Sunday 18 October was in the series at the prior's anchor, and this run the pattern simply repeats one week later with Sunday 25 October absent at the cutoff while Monday–Saturday are complete and the daily lane runs at D+1.
3. **The hit-rate rule for reporting lanes paid off again.** The prior refused to re-score the weekly WHO lane on its latest absence and charged only +0.04 d on a 9/12 hit rate. Report 23 has since arrived with data as of 19 October and reproduces the series' 19 October row exactly; the lane term is now an **accelerant (−0.03 d)**. **Rule kept.**
4. **The "pair throughput with positivity" rule keeps earning its place**, flagging week 43 as a strongly widening net (+13.5 % throughput at −1.63 points positivity) where week 42 was mildly widening.
5. **The prior's refusal to squeeze the beyond-+4 tail toward zero is vindicated again**: WHO report 22 is still absent as a document 16 days after its data date, and reports 20 and 16 remain absent at 30 and 58 days.
6. **The caution about extrapolating single-province deteriorations was right once more**: North Kivu's body queue, which the prior stopped extrapolating, stayed functional (swabs met or exceeded burials on five of six days) even as its carried-over count drifted up.

**What the prior got wrong or over-read, and what I changed.**
7. **The prior over-weighted the two institutional shocks it could not measure.** It charged +0.12 d (partner suspension) and +0.08 d (NK restrictions) to the case median and +0.14/+0.09 to the death median, flagging them as the dominant uncertainty. Week 43's measured volumes show **no collapse**: alerts +2.4 %, samples +13.5 %, contacts seen +5.5 points, transfers +5.7 points, and NK's community-alert notification recovered to ~68 % after the one-day shutdown. *Change:* both terms are cut to **+0.04 d each**, charged as increments rather than re-charged in full (§4.1 judgement call ii).
8. **The prior forecast a fourteenth "zero-batch" week and a lump that was overdue; what actually appeared was a small NEGATIVE reconciliation.** The 21 October sitrep absorbed **−10 cases and −1 death** relative to its own day's new-case count (§1.1 note 2) — the first identified retrospective movement since 30 July. *Change:* the lump shift and the L half-range are raised only marginally (0.048 → 0.052, 0.052 → 0.056; ±0.070 → ±0.072, ±0.080 → ±0.082) instead of substantially, and §3.1's batch share is now computed with a negative numerator term.
9. **The prior under-called the death flow by about 23 %.** Its §5 implied a week-43 death report flow near 219 on a flat trajectory; the observed six days give 239, projecting **≈ 285**. *Change:* §5 now runs the death lane at a higher g and, more importantly, states explicitly that part of the jump is probably retrospective attribution of earlier deaths — which is itself a reason to keep the death tail long, and is why the death median moves +0.29 d while the case median moves +0.16 d.
10. **The prior assumed the "GitHub series is healthy again" term could be dropped permanently.** The GitHub files now stop at **2026-10-21** and four of the cohort week's six days (20, 22, 23, 24 October) came in through INSP gap fallbacks. *Change:* no term is re-introduced, because the combined series is complete and D+1 through 24 October and the fallback path demonstrably works — but the dependence on the fallback path is recorded here rather than forgotten.
11. **The prior left the 11 October one-unit conflict unresolved.** WHO report 23's "572 cases since report 22" implies report 22 stood at 9 065, supporting the INSP parser over the retained GitHub value. *Change:* recorded in §1.1 note 3; the series remains the reference and no number moves.
12. **New this run and not anticipated by any prior: a strike that stops the surveillance function itself.** The prior's stage table had slots for administrative stoppages of implementing partners but not for field providers suspending epidemiological surveillance outright. *Change:* the Ituri responder strike enters both stage tables as the largest single slowing term (+0.12 d cases, +0.06 d additional in the death lane) and is a principal reason for the raised lump shift, because its mechanism is "activity stops, then restarts and discharges a backlog".

**Net effect.** Both lanes are slower than last week — cases 7.39 → **7.55 d** (headline 0.827 → **0.837**) and deaths 9.33 → **9.62 d** (headline 0.879 → **0.893**). The bands widen about 6 % because one of the cohort week's seven reporting days must again be projected. The gap between the two metrics widens again (0.052 → 0.056 on the headline; 1.94 → 2.07 d on the median), reversing last run's single-week narrowing, driven by the death lane's specific deteriorations (Ituri swab coverage, clandestine burials, Haut-Uélé refusals, a strike aimed at the burial teams).

---

## 7. Uncertainties

* **No empirical delay distribution exists anywhere in the repo.** The 7.55-day case median and 9.62-day death median are inferred from pipeline stages plus three single-case intervals (Uganda 6 days, Kenya 2 days, the outbreak-origin back-calculation 16–25 days), none of which is a rural Congolese occurrence week. Onset dates were missing for **20.9 %** of DRC confirmed cases at the last published count (**3 August**, now twelve weeks stale), and nothing lets me test the uniform-onset-within-week assumption. If onsets skew late in the week, w0 falls and `unreported_this_week` rises.
* **One of the cohort week's seven reporting days is a projection.** The Sunday-share method (19.5 % on the two post-break weeks) and the Mon–Fri-share method (68.6 %) give week totals of 512 and 472 cases respectively — an 8 % spread — because Saturday 24 October already delivered an unusually large 88 cases. This is the reason the bands are 6 % wider than last run; it does not bias the central fractions, which come from the delay CDF.
* **The largest slowing term is unmeasured.** The Ituri responder strike contributes +0.12 d to the case median and +0.18 d in total to the death median, and the repository gives its dates and its stated scope ("all activities in the zone including epidemiological surveillance") but **no measurement of how many teams or health areas stopped, or for how long**. If it was settled within days, the case headline falls to about 0.830 and the death headline to about 0.885; if it spreads across Ituri's coordinations into November, the +2/+3/+4 mass is materially larger than modelled.
* **The death lane's +0.29 d is the least robust number in this file.** It rests on a 4.3-point fall in Ituri's swab coverage that may be a two-day artefact (every body reached was swabbed on 23 and 24 October), on two documented clandestine burials, and on the strike's presumed bite on burial teams. Discounting the strike and clandestine-burial terms gives +0.19 d and a death headline near **0.886**.
* **The implied cohort case fatality does not reconcile this run** (61.6 % implied against 48.6 % reported cumulative), because reported deaths jumped 26 % while reported cases were flat. I cannot separate genuine mortality acceleration from retrospective death attribution, and §5 flags the implied death counts as an upper bound for that reason.
* **The harmonisation lump is ninety-four days overdue** and the only identified retrospective movement since 30 July is −10 cases / −1 death. A single large event landing inside the +1..+4 window would move `late_+k` by several points without changing `unreported_this_week` or `still_+4` — which is exactly the L factor, and why the `late` bands are wider than an S-only read would give.
* **Confounders act in both directions.** A 26-laboratory network at >5 000 samples/day running at ~10 % utilisation, with throughput up 13.5 % and the sampling queue drained, will simultaneously **accelerate catch-up and surface older backlog**, so late reports at +1/+2 will mix true week-43 cases with pre-week-43 cases; the fractions here are conditional on occurrence week and would be biased *low* on `late_+1` if a large share of the +1 inflow belongs to earlier weeks. Pulling the other way: North Kivu's 972 carried-over unverified alerts, 232 validated suspects left uninvestigated, Damas unresumed for a seventh week, Bafwasende's blocked investigations, and treatment-centre closures (Elikya on 31 October, Ania, Kitsombiro, Kasingiri) removing the intra-CTE attribution lane that has been the fastest part of the death pipeline.
* **Geography: coverage of the alert table thinned to four provinces on 24 October.** South Kivu still appears in no case table (though it now reports point-of-entry traveller volumes); 210 Nord-Ubangi alerts were left unclassified on 20 October; Bas-Uélé and Sud-Ubangi transmit intermittently. Occurrences in zones with no channel enter the national count only as reporting matures, possibly after +4.
* **Distinct from permanent undercount.** `still_unreported_+4` (cases **0.044**, deaths **0.089**) is the share of the **eventually-reported** cohort arriving *after* four weeks — very late reports, **not** never-reported cases. The detection-multiplier material in the repository (including the 26 October account of an anonymous doctor suggesting counts could be understated three- to four-fold, which the magazine itself flags as unverified) belongs to the separate underreporting task and is **not** used to set any number in this file.

---

## 8. Self-check

* Every fraction in `forecasts/future_underreporting/2026-10-27.csv` lies strictly in (0, 1); no 0.000 or 1.000 appears. Minimum **0.020** (cases `late_report_+4` lo90), maximum **0.942** (deaths `unreported_this_week` hi90).
* **18 rows + header**; 9 rows per metric (1 + 4 + 4); `country` = `DRC` on every row; header matches the specification exactly, in the order `lo90,lo80,lo70,lo60,lo50,lo40,lo30,lo20,lo10,median,hi10,hi20,hi30,hi40,hi50,hi60,hi70,hi80,hi90`; all fractions to 3 decimal places.
* `forecast_date` = 2026-10-27, `anchor_date` = 2026-10-24, `current_week_ending` = 2026-10-25 on every row.
* `horizon` = `0` on every `unreported_this_week` row and `+1`..`+4` on every other row; `horizon_week_ending` = 2026-10-25 at horizon 0 and 2026-11-01 / 2026-11-08 / 2026-11-15 / 2026-11-22 at +1..+4, matching `current_week_ending` + 7k.
* Median coherence, cases: 0.421 + 0.233 + 0.091 + 0.047 + 0.044 = 0.836 against `unreported` 0.837 — a 0.001 rounding gap, exact on the unrounded values (§4.3). Still chain 0.837 → 0.416 → 0.183 → 0.092 → 0.044 ✔, non-increasing ✔.
* Median coherence, deaths: 0.347 + 0.268 + 0.125 + 0.063 + 0.089 = 0.892 against 0.893 — a 0.001 rounding gap, exact on the unrounded values. Still chain 0.893 → 0.546 → 0.277 → 0.152 → 0.089 ✔, non-increasing ✔.
* `still_unreported` is non-increasing in k and ≤ `unreported_this_week` **at every one of the 19 quantile columns** for both metrics — verified column by column. Cases lo90: 0.733 > 0.257 > 0.106 > 0.049 > 0.022 ✔; cases lo20: 0.816 > 0.382 > 0.167 > 0.083 > 0.039 ✔; cases median: 0.837 > 0.416 > 0.183 > 0.092 > 0.044 ✔; cases hi70: 0.888 > 0.540 > 0.265 > 0.139 > 0.072 ✔; cases hi90: 0.916 > 0.608 > 0.312 > 0.169 > 0.090 ✔; deaths lo90: 0.797 > 0.357 > 0.182 > 0.101 > 0.056 ✔; deaths lo50: 0.845 > 0.454 > 0.230 > 0.125 > 0.070 ✔; deaths median: 0.893 > 0.546 > 0.277 > 0.152 > 0.089 ✔; deaths hi50: 0.911 > 0.625 > 0.342 > 0.197 > 0.118 ✔; deaths hi90: 0.942 > 0.726 > 0.421 > 0.250 > 0.156 ✔. This holds by construction because those bands are read off internally coherent S scenarios with only a monotone variance inflation applied.
* Ordering `lo90 ≤ lo80 ≤ … ≤ lo10 ≤ median ≤ hi10 ≤ … ≤ hi90` holds on all 18 rows — verified row by row.
* Every figure above traces to a file read in this run and listed in §1; every current-outbreak quantity (daily and weekly increments, weekday shares, alert / verification / validation / investigation / transfer volumes, sample counts and positivity, contact-follow-up rates, burial and swab counts, carried-over alert and body counts, community-alert notification rates, report-history dates, laboratory-network size and capacity, point-of-entry volumes and refusal rates) is quoted with its source file and, where the file is a single long line, the line number.
* All arithmetic was done by hand; **no script was written or run**, and no code was executed to produce any forecast value or intermediate quantity.
* Safety boundary respected: only population-level surveillance aggregates were used; no laboratory, specimen-handling, diagnostic, clinical, dosing or experimental-protocol detail is retrieved, restated, transformed or inferred anywhere in this file.
