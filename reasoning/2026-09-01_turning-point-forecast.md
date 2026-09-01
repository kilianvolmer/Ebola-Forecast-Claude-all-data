# Turning-point / regime-change forecast — 2026 Bundibugyo (BDBV) outbreak, DRC (+ Uganda, closed)

**forecast_date:** 2026-09-01 (from run context; no clock available)
**Output:** `forecasts/turning_points/2026-09-01.csv` (80 data rows = 2 countries × 2 metrics × 5 events × 4 horizons)
**Prior companion:** `reasoning/2026-08-25_turning-point-forecast.md` (newest, used as a prior), with the
2026-08-18 / 08-11 / 08-04 / 07-28 files as the longer series — read and compared against, **not** copied.
Every number below was re-derived from the refreshed repository data.

**Headline change versus the prior run.** The 25 August run read the epidemic as "growth extinguished, one
declining week banked, the turn not yet confirmed". The eight further reporting days now in the repository
**confirm the turn**: a second consecutive declining Sunday-aligned week (**516 confirmed cases in 24–30 August
against 563 in 17–23 August and a peak of 640 in the week to 16 August**), matching declines in deaths
(**270 against 302 and 367**), **zero retrospective additions in the week**, Ituri laboratory positivity down
to **17.8 %**, North Kivu positivity down to **9.1 %**, and this while the alert flow rose **~28 %** and the
contact denominator reached a series high. The salient forecasting question has therefore *changed*: it is no
longer "will the epidemic turn?" but "**will the newly established shallow decline persist, stall, steepen, or
reverse?**" — with schools reopening across Ituri and North Kivu on **1 September**, inside the window.

This file forecasts **the probability that the shape of the reported curve changes** — a regime classification
(`continued_trend` / `plateau` / `peak_decline` / `reacceleration`) at four point-in-time snapshots. It is
**not** a forecast of case or death counts, of spillover, or of under-ascertainment.

---

## 1. Sources actually read in this repository

| Source | Path | What was taken from it |
|---|---|---|
| INSP daily national series (DRC) | `data/processed/DRC_numerical_data_daily.csv` | cumulative confirmed cases / deaths / recoveries and isolation load to the row labelled **2026-08-30**; the column-scrambled 2026-08-23, 08-27, 08-29 and 08-30 rows; the deviant 2026-08-25 death value |
| INSP series provenance | `data/processed/DRC_numerical_data_daily_metadata.json` | GitHub series `latest_date` **2026-08-28** / `latest_value` 5 945 (cases), 2 862 (deaths), 1 327 (recoveries), 896 (isolation); `insp_fallback` for **SitRep N°108 (30-08-2026)**; `insp_gap_fallbacks` for N°101 (23-08), N°105 (27-08), N°107 (29-08) and N°108 (30-08), each with only two grid indicators found and the columns transposed |
| Spread summaries (INSP / WHO-AFRO / Africa CDC) | `data/spread-summaries/spread_summary.json` | the **authoritative daily national and provincial narrative to reporting day 2026-08-30** (SitRep N°101–N°108), with daily new cases, the community/CTE death split, the provincial split, the health-zone count and provincial cumulatives; WHO external situation report **14** (data as of 2026-08-16); Uganda country record `status: "ended"`, `last_confirmed_case_date` 2026-06-21 |
| Uganda MoH dashboard case series | `data/processed/uganda/numerical_data_uganda_cases.csv` | daily new / cumulative confirmed cases 2026-05-15 → **2026-07-28**; zero every day from 2026-06-22 |
| Uganda MoH dashboard snapshot | `data/processed/uganda/numerical_data_uganda_numerical_values.csv` | rows 2026-07-21 and 2026-07-28; **`total_persons_tested` unchanged at 3 525** this week (it moved 2 482 → 3 525 at the last run); 20 cases, 2 deaths, 0 admissions, 0 active contacts, 18 recoveries, 821/831 contacts completed, 5 465 travellers screened |
| Uganda metadata | `data/processed/uganda/numerical_data_uganda_metadata.json` | `dashboard_as_of_date` 2026-07-28, **"Updated 35 days ago"**, `case_series_end` 2026-07-28, 66 rows, `latest_total_persons_tested` 3 525 |
| NPI summaries | `data/npi-summaries/npi_summary.json` | daily alerts recorded / verified / validated-as-suspected **25–30 August**; national daily contact-follow-up numerator and denominator 25–30 August; provincial follow-up; **daily provincial laboratory throughput and positivity 26–30 August**; safe-and-dignified-burial alert counts |
| Pharma summaries | `data/pharma-summaries/pharma_summary.json` | Africa CDC bed occupancy 25–28 August (Ituri 978 beds, North Kivu 206→220 beds); Haut-Uele 120 beds, 44 patients (29 Aug); continuing saturation of Kigonze, Bambu, Nizi and Lolwa on the suspected-case side (30 Aug); **Ervebo vaccination of frontline workers launched at HGR Makiso-Kisangani, 122 people vaccinated**; CTE Matanda construction in North Kivu |
| Context summaries | `data/context-summaries/context_summary.json` | Ituri / North Kivu / Haut-Uele / Bas-Uele laboratory positivity on 25 August; Haut-Uele point-of-control strike for non-payment (five points 25 Aug, six on 30 Aug); Africa CDC calls (27–28 Aug) for discordant data to be reconciled and its own inconsistent brief numbering |
| Web research — flexible | `data/web_research/flexible_summary.json` | **second IHR Emergency Committee report (meeting 18 Aug, report 28 Aug)**: case-based doubling time 52 d and Rt **1.24**, mortality-based doubling time 21 d and Rt **1.55**, true epidemic size **3–4×** reported, growth indicator "very high" at 12 August; contact tracing ~80 % of *listed* contacts but only **13 listed contacts per case**, **~20 %** of cases found through contact follow-up and **~40 %** linked to a chain; 21 laboratories and ~1 000 beds against requirement; WHO forecast of **15 health zones at highest risk of expansion, four bordering Uganda/South Sudan/Rwanda**; **WHO DON616 (28 Aug): Ervebo deployment initiated 27 August** in selected areas including Kisangani with a randomised trial; PARTNERS trial >250 enrolled; hierarchical-Bayesian preprint provincial Rt for the week of 6 August (Ituri 0.91, North Kivu 1.23, Haut-Uele 1.79); Tambe health-zone Rt preprint; US CDC R0 2.51; OCHA/HDX Ebola dataset updated 29 August |
| Web research — acceptance | `data/web_research/acceptance_summary.json` | **schools reopen 1 September** with teachers/parents in Ituri urging postponement (AP/ABC 27 Aug; Radio Okapi 26, 29, 31 Aug); response team attacked at Mambasa **29 August**; continued denial and refusal in the Bunia neighbourhoods of Ndibe, Simbilyabo, Lembabo (Radio Okapi 29 Aug); Ervebo campaign targets frontline/health workers only, no uptake data |
| Web research — effectiveness | `data/web_research/effectiveness_summary.json` | MSF opening a new treatment centre at **Beni** (Al Jazeera 28 Aug), ~400 MSF beds, ~1 400 staff; Uganda supporting Aru and Kasenyi laboratory/treatment capacity in DRC, planning two more; contact-tracing framings still irreconcilable (Journal de Kinshasa 31 Aug: 82.4 % follow-up vs Al Jazeera 31 Aug: "tracing failing"); MONUSCO mobile base at Nia-Nia |
| Web research — other findings | `data/web_research/other_findings_summary.json` | Guterres (27 Aug): **an additional US$1.1 bn urgently needed** against US$2.13 bn; ~US$29 m UK support; wire totals diverging within a single day; **WHO declaration of Uganda Ebola-free dated variously 26, 27 or 28 August**; 13 vs "more than 100" attack counts unreconciled |
| Mobility mirror description | `data/raw/bdbv2026_mobility_data/README_bdbv2026_mobility_data.md`, `manifest.json` | manifest `checked_at` **2026-07-27**; **no mobility layer covers 2026-08 or 2026-09** |
| Cross-border PoE volumes | `.../cross-border-movements/processed/cross_border__poe_passengers__static.csv` | 7 PoEs, **4 357** mean daily passengers into Uganda (Kamango/Busunga 1 308; Mutwanga/Mpondwe 1 047; Mahagi/Goli 593; Aru/Vurra 566; Ariwara/Odramacaku 448; Boga/Ntoroko 264; Binza/Busanza 131) |

**Reconciliation rule applied.** Cadences are never mixed. WHO weekly "as of Sunday" and the INSP daily
cumulative agree exactly wherever they overlap: 2026-07-26 (3 262 / 1 437), 2026-08-02 (3 802 / 1 707),
2026-08-16 (5 021 / 2 378). The reconstruction below is validated at provincial level too: summing the INSP
daily provincial splits for 17–23 August gives Ituri 398 new cases, and 4 655 (back-derived from the
30 August provincial cumulative of 5 016 less the week's 361) minus **WHO SR14's 4 257 for Ituri at 16 August**
= **398** — an exact match on an independent source. Ministry-of-communication and wire figures are not used
where WHO/INSP covers the same date; `other_findings_summary.json` documents four different case totals
circulating for the same week, which is precisely why they are excluded.

**Data-integrity decisions, all documented.** The combined CSV remains unusable as-is for the newest week:

1. **2026-08-23 row**: `national_cumulative_confirmed_cases` = 2 680, which is the **death** cumulative of
   SitRep N°101; the case cumulative **5 584** is absent from the CSV.
2. **2026-08-27 row**: `national_cumulative_confirmed_cases` = 2 824 (the **death** cumulative of N°105); the
   case cumulative **5 863** is absent.
3. **2026-08-29 row**: `national_cumulative_confirmed_cases` = 2 911 (the **death** cumulative of N°107); the
   case cumulative **6 041** is absent.
4. **2026-08-30 row**: `national_cumulative_confirmed_cases` = **39** — which is in fact the day's *deaths*
   (19 community + 20 intra-CTE) — and `national_cumulative_recovered_cases` = **6 100**, which is the *case*
   cumulative. The metadata's `insp_fallback` block confirms only two grid indicators were found in SitRep
   N°108.
5. **2026-08-25 row**: deaths = 2 755. The INSP narrative gives **2 744** and the day's deaths as 11 community
   + 18 CTE = 29 on a base of 2 715; the next day (2 786) closes on 2 744 + 42. The CSV value is a scrape
   artefact and is not used. (N°103 itself repeated the previous day's totals in its key-messages box, which is
   the likely origin.)
6. Carried forward from earlier runs: 2026-08-21 (cases/recoveries swapped), 2026-08-22 (case cumulative
   absent), 2026-08-18 and 2026-08-16 (deaths blank), 2026-08-12/13/14 (deaths and recoveries transposed),
   2026-08-08 (carries 7 August values), 2026-08-06 (corrupt).

**I therefore take the whole case and death series from the INSP narrative in `spread_summary.json`**, which is
internally consistent, closes to the unit every day, and reconciles to WHO SR14 nationally and provincially.
`anchor_date` = **2026-08-30** (SitRep N°108), which is both the newest reliable reporting day **and a Sunday**,
so the anchor is week-aligned for the first time in this forecast series.

---

## 2. Countries included / excluded

**Included — DRC (active).** Last confirmed cases notified **2026-08-30** (59 new: Ituri 44, North Kivu 8,
Haut-Uele 6, Bas-Uele 1; no confirmation in Tshopo or South Kivu). **60 of 151** health zones across **six**
provinces (Ituri 28/36, North Kivu 15/34, Haut-Uele 6/13, Tshopo, South Kivu, Bas-Uele). Outbreak not closed.
Geographic extension **continued and slightly accelerated inside the anchor week**: 57 zones at 23 August →
**58 on 24 August** (Ganga, Bas-Uele) → **60 on 26 August** (Biena and Manguredjipa, both North Kivu) → 60 on
30 August. Note for the Uganda section: **none of the three new zones is a border zone** (Ganga is in Bas-Uele;
Biena and Manguredjipa are inland Lubero territory).

**Included but FLAGGED — Uganda (formally closed twice over).** `spread_summary.json` records Uganda as
`status: "ended"` with `last_confirmed_case_date` 2026-06-21; the Ministry of Health declared the outbreak over
on 28 July 2026; and `other_findings_summary.json` / `effectiveness_summary.json` now record that **WHO itself
declared Uganda Ebola-free at the end of August 2026** (Al Jazeera 26 Aug; Euronews and AFP 27 Aug; The
Independent (Uganda) 30 Aug; Al Jazeera again 31 Aug saying 28 August — three dates in circulation, two from
one outlet, flagged and not resolved), on the basis of 42 days since the last confirmed imported case was
discharged on 16 July.

Under my own inclusion rule ("active/ongoing transmission, **not formally closed**") Uganda fails on both
counts and would be dropped. I keep it in the CSV, **explicitly flagged**, because (a) the launching task names
Uganda; (b) WHO's own IHR Emergency Committee report of 28 August still names re-introduction into Uganda as
the leading cross-border risk; (c) comparability with the five prior runs; (d) a re-introduction watch is more
informative than silence. **Consumers who require the strict "not formally closed" definition should drop the
40 Uganda rows.** For Uganda the only meaningful regime change is a re-introduction.

**Excluded.**
- **France** — single imported case (physician, confirmed 24 June, recovered, discharged 4 July), no secondary
  transmission. Excluded as a single imported/recovered case.
- **Germany** — imported cases only (a US healthcare worker transferred 18 May, discharged 6 June; a second US
  humanitarian worker medevaced 13 July). No local chain. Excluded.
- **Czechia, United Kingdom, United Arab Emirates** — a transferred contact, a precautionary asymptomatic
  evacuation, and a travel-history alert with no cases. Excluded.
- **Kenya, South Sudan, Rwanda, Burundi, CAR** — preparedness / modelled-importation only, no cases. Excluded.
  (WHO's EC report of 28 August ranks South Sudan as the highest non-Uganda risk and notes CAR was omitted from
  the modelling; still no cases, so still excluded.)
- **Ituri, North Kivu, Haut-Uele, Tshopo, South Kivu, Bas-Uele are provinces, not countries.** South Kivu has
  had no confirmed case since 29 May (`status: "ended"` at province level). Provincial status does not change
  country inclusion.

---

## 3. Framing

- **Reporting week-ending = Sunday**, verified against the newest situation reports: WHO's weekly external
  situation report **14** carries data as of **2026-08-16 (Sunday)**, report 12 as of 2 August, report 11 as of
  26 July, predecessors as of 19 July, 12 July, 5 July, 28 June — all Sundays. INSP publishes daily (SitRep
  N°108 for reporting day 30 August).
- 2026-09-01 is a **Tuesday**; 2026-08-30 is the Sunday immediately before it. **Horizons** — the next four
  Sunday week-endings on/after forecast_date: **+1 = 2026-09-06, +2 = 2026-09-13, +3 = 2026-09-20,
  +4 = 2026-09-27.**
- **Anchors.**
  - **DRC:** `anchor_date` **2026-08-30**, cumulative **6 100 confirmed cases / 2 950 confirmed deaths**
    (INSP SitRep N°108; crude CFR 2 950/6 100 = **48.4 %**; recoveries 1 366 at 29 August, the 30 August value
    not published in the extracted grid). `days_from_anchor` = **7 / 14 / 21 / 28**.
  - **Uganda:** `anchor_date` **2026-07-28**, cumulative **20 confirmed cases / 2 confirmed deaths**, 0 new
    cases, 0 admissions, 0 active contacts, 18 recoveries, **3 525 persons tested** (MoH dashboard as-of date).
    `days_from_anchor` = **40 / 47 / 54 / 61**.
- Each horizon is a **snapshot**: the regime at `horizon_date` versus the anchor trajectory, not a cumulative
  "emerged by +k". Probabilities are therefore **not** forced monotone across +1→+4.

---

## 4. DRC — growth read with arithmetic

### 4.1 The daily series closes exactly, so the week can be measured cleanly

Daily new confirmations from the INSP narrative, reporting days 24–30 August (SitReps N°102–N°108):
72 + 57 + 81 + 69 + 82 + 96 + 59 = **516**. Cumulative check: 6 100 − 5 584 = **516**.
**The retrospective component of the anchor week is exactly 0 cases (0.0 %).** This is the second consecutive
week with essentially no backfill (the 16–22 August week carried 2), against 272 of 839 in the week to 26 July.

Daily confirmed deaths (community swab + intra-CTE), same seven days:
(18+17) + (11+18) + (35+7) + (23+15) + (24+14) + (41+8) + (19+20) = 35 + 29 + 42 + 38 + 38 + 49 + 39 = **270**,
exactly the cumulative move 2 950 − 2 680 = **270**. Community deaths total **171**, intra-CTE **99**.

### 4.2 Cases — a second declining week; the turn is now established but shallow

**A. Sunday-aligned weekly incidence** (the cadence the horizons use; the week to 26 July is shown with WHO's
272 retrospective cases stripped, as in every prior run).

| Week ending | Cumulative | New in week | Ratio | log ratio | Cases/day |
|---|---|---|---|---|---|
| 2026-06-28 | 1 307 | 259 | — | — | 37.0 |
| 2026-07-05 | 1 624 | 317 | 1.224 | +0.202 | 45.3 |
| 2026-07-12 | 1 963 | 339 | 1.069 | +0.067 | 48.4 |
| 2026-07-19 | 2 423 | 460 | 1.357 | +0.305 | 65.7 |
| 2026-07-26 | 3 262 | **567** (839 raw) | 1.233 | +0.209 | 81.0 |
| 2026-08-02 | 3 802 | 540 | 0.952 | −0.049 | 77.1 |
| 2026-08-09 | 4 381 | 579 | 1.072 | +0.070 | 82.7 |
| **2026-08-16** | **5 021** | **640 — peak week** | 1.105 | +0.100 | 91.4 |
| 2026-08-23 | 5 584 | **563** | 0.8797 | **−0.128** | 80.4 |
| **2026-08-30 (anchor)** | **6 100** | **516** | 0.9165 | **−0.087** | **73.7** |

- Latest week: 516/563 = 0.9165 → r = ln(0.9165)/7 = −0.08718/7 = **−0.01245/day**;
  **Rt proxy (Tg ≈ 14 d) = exp(−0.08718×2) = exp(−0.1744) = 0.84**; **halving time = ln2/0.01245 = 55.7 days**.
- Two-week: 516/640 = 0.8063 → r = ln(0.8063)/14 = −0.21536/14 = **−0.01538/day**;
  **Rt proxy = exp(−0.21536) = 0.81**; **halving time = 45.1 days**.
- 21-day blocks: 10–30 Aug = 6 100 − 4 381 = **1 719**; 20 Jul – 9 Aug = 4 381 − 2 423 = **1 958**;
  ratio 0.878 → **−12.2 %** (r = −0.00620/day, Rt proxy 0.92). *Caveat:* the earlier block contains the
  22 July harmonisation dump; stripping WHO's 272 retrospective cases gives 1 686 and a ratio of 1.020
  (**+2.0 %**). The honest statement is that the 21-day measure sits between −12 % and +2 % depending on how the
  July batch is handled, and that both the 7-day and 14-day measures are unambiguously negative.
- Nine weekly log ratios: +0.202, +0.067, +0.305, +0.209, −0.049, +0.070, +0.100, −0.128, −0.087.
  Mean **+0.0766/week**; SD **0.1460/week** (Σ of squared deviations 0.17050, ÷8 = 0.021313).
- Least-squares trend through those nine ratios (x = 1…9, x̄ = 5): Σ(x−x̄)(y−ȳ) = **−2.2900**,
  Σ(x−x̄)² = **60** → slope **−0.03817/week²**, fitted value at the anchor week −0.0761 against an observed
  −0.087. The growth rate has been decaying ~3.8 pp/week² and crossed zero in the week ending 23 August.
- **The peak week is confirmed: the week to 16 August, 640 cases.** Two completed weeks now sit below it, with
  no batch correction in either.

**B. Reporting-day 7-day windows (unaligned, as a robustness check).** 26 Jul–1 Aug **548**; 2–8 Aug **546**;
9–15 Aug **651**; 16–22 Aug **569**; 23–29 Aug **527** (6 041 − 5 514). Ratio 527/569 = 0.926. Same sign, same
order of magnitude, so the read is not an artefact of the Sunday alignment.

**C. Within-week shape — the one genuinely uncomfortable feature.** Daily counts 24–30 August were
72, 57, 81, 69, **82, 96**, 59. The first four days averaged **69.8/day**, the last three **79.0/day**, and
**29 August (96) is the highest daily count since 18 August (103)**. The week is down, but its trajectory is
not; 30 August is a Sunday and Sundays in this series run low (22 August, a Saturday, was 56). This is the main
reason `plateau` is not a small probability.

**D. Provincial decomposition — the decline is now broad-based, unlike last week.**

| Province | 17–23 Aug | 24–30 Aug | Change | Cumulative at 30 Aug |
|---|---|---|---|---|
| Ituri | 48+61+34+52+43+66+61+44 minus 24–30 = **398** | 61+34+52+43+66+61+44 = **361** | **−9.3 %** | 5 016 cases / 2 274 deaths (CFR 45.3 %) |
| North Kivu | **121** | 7+18+22+13+12+28+8 = **108** | **−10.7 %** | 836 / 566 (CFR 67.7 %) |
| Haut-Uele | **41** | 3+5+5+11+4+7+6 = **41** | **0.0 %** | 222 / 97 (CFR 43.7 %) |
| Tshopo | ~1 | 2+2 = **4** | up, tiny | — |
| Bas-Uele | ~2 | 1+1 = **2** | flat, tiny | — |
| **National** | **563** | **516** | **−8.4 %** | **6 100 / 2 950** |

(Ituri's 398 for 17–23 August is validated against WHO SR14's 4 257 provincial cumulative at 16 August — see
§1.) **North Kivu, flat at +1.7 % in the previous week, has now joined the decline**; that is the single most
important change from the last run. Ituri's share of the cumulative continued to erode: 83.6 % (22 Aug) →
82.3 % (29 Aug) → **82.2 %** (30 Aug), i.e. non-Ituri provinces still grow relative to the epicentre.

### 4.3 Deaths — the same turn, one week deeper

| Week ending | Cumulative deaths | New in week | Ratio | log ratio | Deaths/day |
|---|---|---|---|---|---|
| 2026-07-26 | 1 437 | — | — | — | — |
| 2026-08-02 | 1 707 | 270 | — | — | 38.6 |
| 2026-08-09 | 2 011 | 304 | 1.126 | +0.119 | 43.4 |
| **2026-08-16** | **2 378** (WHO SR14) | **367 — peak week** | 1.207 | +0.188 | 52.4 |
| 2026-08-23 | 2 680 | **302** | 0.8229 | **−0.195** | 43.1 |
| **2026-08-30 (anchor)** | **2 950** | **270** | 0.8940 | **−0.112** | **38.6** |

- Latest week: r = ln(0.8940)/7 = −0.11205/7 = **−0.01601/day**; **Rt proxy = exp(−0.2241) = 0.80**;
  **halving time = 43.3 days**.
- Two-week: 270/367 = 0.7357 → r = ln(0.7357)/14 = **−0.02192/day**; **Rt proxy = exp(−0.30693) = 0.74**;
  **halving time = 31.6 days**.
- 21-day: 10–30 Aug = 2 950 − 2 011 = **939**; 20 Jul – 9 Aug = 2 011 − 967 = **1 044**; ratio 0.899 →
  **−10.1 %** (stripping WHO's 174 retrospective July deaths gives 870 and +7.9 % — same two-sided caveat as
  for cases).
- **Crude cumulative CFR:** 47.36 % (16 Aug, 2 378/5 021) → 47.99 % (23 Aug, 2 680/5 584) → **48.36 %**
  (30 Aug, 2 950/6 100). Weekly increment **+0.63 pp then +0.37 pp**, down from +0.9 pp and +1.31 pp in the
  preceding weeks — the CFR increment keeps decelerating.
- **Weekly deaths ÷ weekly cases:** 57.3 % (week to 16 Aug) → 53.6 % (to 23 Aug) → **52.3 %** (to 30 Aug).
- **Community share of confirmed deaths rose:** 171 of 270 = **63.3 %** on 24–30 August against 185 of 317 =
  **58.4 %** on 16–22 August. **This matters structurally.** 171 of the week's 516 new cases (**33.1 %**) were
  community deaths confirmed by post-mortem swab, i.e. simultaneously a new case and a new death; only the 99
  intra-CTE deaths (36.7 %) reflect infections 1–3 weeks earlier. A third of the death series therefore carries
  no lag at all, which is why the death curve turned in the same week as the case curve — and why the death
  turn is **not** independent confirmation of the case turn to the degree a properly lagged series would be.
  The *rise* in the community share is a deterioration in the detection of living cases.
- **Intra-CTE deaths are falling faster than community deaths:** 132 (16–22 Aug) → 99 (24–30 Aug), −25 %,
  against community 185 → 171, −7.6 %. The CTE component still encodes the 640-case peak week, so a further
  mechanical fall in deaths over the next one to two weeks is close to arithmetically committed.
- **Recoveries:** 1 061 (16 Aug) → 1 215 (23 Aug) = 154 in 7 d (22.0/day); 1 215 → 1 366 (29 Aug) = 151 in 6 d
  (**25.2/day**). Rising.

**Read: both metrics have posted two consecutive declining weeks** — cases −12.0 % then −8.4 %, deaths −17.7 %
then −10.6 % — with Rt proxies of 0.84 (cases) and 0.80 (deaths) on the 7-day comparison and 0.81 / 0.74 on the
14-day. **The regime as of the anchor is a shallow, established post-peak decline of roughly 8–12 % per week.**

### 4.4 Leading indicators — is the fall real, or is the pipeline shrinking? (This week: clearly real.)

| Indicator | 16–22 Aug | 24/25–30 Aug | Change |
|---|---|---|---|
| Alerts recorded / day | 1 067, 1 654, 1 840, 1 904, 1 588, 1 656, 1 164 → **1 553.3** | 2 371, 2 026, 2 033, 2 025, 1 830, 1 628 (25–30 Aug; 23–24 Aug not published) → **1 985.5** | **+27.8 %** |
| Validated suspected cases / day | 272, 394, 389, 366, 301, 345, 212 → **325.6** | 390, 431, 400, 395, 320, 258 → **365.7** | **+12.3 %** |
| Confirmed ÷ validated suspected | 569/2 279 = **25.0 %** | 444/2 194 (25–30 Aug) = **20.2 %** | **−4.8 pp** |
| **Ituri laboratory positivity (new samples)** | 17–20 Aug: 253/1 203 = **21.0 %** on 300.8 samples/day | 25–30 Aug: 300/1 686 = **17.8 %** on **281.0** samples/day | **−3.2 pp**; daily: 14.7, 34.2, 14.7, 18.4, 17.8, **14.1 %** |
| North Kivu laboratory positivity | ~13.5–15.0 % on ~130–190 samples/day | 26–30 Aug: 83/911 = **9.1 %** on **182.2** samples/day | **−4.6 pp on more samples** |
| Haut-Uele laboratory positivity | 23.3–53.3 % on 15–30 samples | 26–30 Aug: 33/103 = **32.0 %** | **very high on tiny denominators — under-detected** |
| Contacts to be followed (national) | ~17 100–24 300 | 21 959, 26 850, **28 372**, 25 015, 22 463, 24 330 | **series high 28 372 on 27 Aug** |
| Contact follow-up coverage | 82.9–85.5 % | 84.6, 82.3, 87.3, 84.4, 82.4, 86.3 % | flat ~82–87 % |
| Ituri bed occupancy | 528/965 = 54.7 % (22 Aug) | 488, 549, 522, 552 of **978** = 49.9, 56.1, 53.4, **56.4 %** | flat; Kigonze, Bambu, Nizi, Lolwa still saturated on the suspected side |
| North Kivu bed occupancy | 167/206 = 81.1 % (22 Aug) | 194/206 = 94.2 %, 214/206 = 103.9 %, 232/220 = 105.5 %, **236/220 = 107.3 %** | **back above capacity** |
| National suspected cases in isolation | 730 (15 Aug), 808 (22 Aug) | 792, 770, 843, **896** (28 Aug) | **series high** |
| Affected health zones | 55 → 57 | 57 → 58 → **60** | **+3 in the week** |

Four readings follow.

**First, the two independent discriminators both say the fall is epidemiological, not a surveillance
contraction.** (i) The **alert pipeline expanded 27.8 %** and validated suspected cases 12.3 %, while
confirmations fell 8.4 % — so the confirmed-per-suspected ratio dropped 25.0 % → 20.2 %. A surveillance
collapse produces the opposite pattern (alerts falling faster than confirmations). (ii) **Ituri laboratory
positivity fell 21.0 % → 17.8 %** and **North Kivu 13.5–15.0 % → 9.1 %**, the latter on *rising* throughput
(~182 samples/day against ~130–190 previously). Ituri throughput slipped 300.8 → 281.0 samples/day (−6.6 %),
much less than the 15 % fall in Ituri positivity, so the yield decline is not a testing artefact. The
26 August Ituri reading (52 positives on only 152 samples, 34.2 %) is the one outlier and looks like a
low-throughput day rather than a signal.

**Second, the alert jump itself deserves a caveat.** 1 553 → 1 986 alerts/day is a large step, and it happened
while *fewer* provinces transmitted on some days (five of six on 25, 26, 29 and 30 August; Haut-Uele silent on
25 August, South Kivu on 30 August). Either active case-finding genuinely intensified, or the alert definition
/ compilation changed. Both readings argue against a shrinking pipeline; only the second would weaken the
positivity argument, and it cannot be resolved in-repo. Logged.

**Third, the response has not improved enough to explain the fall — which argues the fall is epidemiological.**
Six Haut-Uele points of control were still on strike for non-payment on 30 August; a response team was attacked
at **Mambasa on 29 August**, five days after the Interior Minister's 24 August "total mobilisation" order;
denial and refusal persist in named Bunia neighbourhoods (Ndibe, Simbilyabo, Lembabo); the IHR Emergency
Committee's own assessment of 12 August put contact tracing at **13 listed contacts per case**, only **~20 %**
of cases found through contact follow-up and **~40 %** linked to any chain; and the UN Secretary-General said
on 27 August that a further **US$1.1 bn** is urgently needed. Ervebo deployment did begin on 27 August — but to
**frontline and health workers in Kisangani (122 people vaccinated)**, in a province with 4 cases in the anchor
week, and the vaccine is licensed for Zaire ebolavirus only. None of this can have caused an 8–12 %/week fall.
The more plausible mechanisms are susceptible depletion in the concentrated Ituri foci and the very large CTE
build-out (978 Ituri beds at ~55 % occupancy, MSF opening a new Beni centre) shortening community infectious
periods.

**Fourth, the counter-signals are concentrated in North Kivu and in the under-observed north.** North Kivu bed
occupancy went 81 % → **107 %** while its confirmations fell 10.7 %, it added **two new health zones** on
26 August, and it recorded **28 cases on 29 August**, its highest daily count of the period. National isolation
load hit a series high of 896. Haut-Uele is flat at 41 cases/week on 32 % laboratory positivity from 103
samples, with its points of control on strike. Tshopo and Bas-Uele contributed 6 cases between them on
essentially no testing. These are exactly the places from which a `reacceleration` could emerge without any
change in true transmission.

---

## 5. DRC — confounders that can mimic (or mask) a turn

1. **Two weeks is still only two weeks.** The weekly log-ratio SD in this series is **0.146**; the observed
   −0.087 is well inside 1 SD of a zero-growth process, and −0.128 is just under 1.4 SD. The series produced a
   −4.8 % week (to 2 August) followed by +7.2 % and +10.5 %. Two consecutive declines are much stronger
   evidence than one, but they are not proof.
2. **WHO's own most recent institutional assessment contradicts the decline.** The second IHR Emergency
   Committee report (meeting 18 August, transmitted **28 August**) rates the growth-rate indicator "**very
   high**" as of 12 August, with a case-based Rt of **1.24** (doubling time 52 days) and a mortality-based Rt of
   **1.55** (doubling time 21 days), and states the true epidemic is **3–4× larger** than reported. WHO SR14
   (data as of 16 August) says transmission "has not entered a clear declining phase". Both cut-offs precede
   the two declining weeks, but they are the most authoritative statements in the repository and I weight them.
3. **Schools reopen on 1 September** across Ituri and North Kivu (AP/ABC 27 Aug; Radio Okapi 26, 29, 31 Aug),
   over the objection of teachers and parents in Ituri and with a Butembo pupils' committee reporting >100
   schools with unusable latrines and 70–100 pupils per classroom. This is a discrete, dated congregation shock
   **inside the forecast window**. With a ~14-day generation time plus reporting delay, any effect lands
   around **+3 and +4** (20 and 27 September), not at +1. It is the single largest upward force in this run.
4. **The under-observed provinces are the most positive.** Haut-Uele returned 32.0 % laboratory positivity on
   103 samples over five days (including 11 of 11 on 27 August); Bas-Uele tested 2–3 samples a day at Buta;
   Tshopo and South Kivu reported no confirmed case at all on several days. Any catch-up here would read as
   `reacceleration` with no change in transmission.
5. **Backlog / harmonisation dumps.** None occurred in the anchor week (cases and deaths both close to the
   unit), but the series has produced two (22 July, +369 in a day; 272 of 839 cases and 174 of 470 deaths in
   the week to 26 July). Africa CDC explicitly called on 27 and 28 August for "discordant or unventilated data"
   to be reconciled quickly, and its own briefs on 25–28 August carry inconsistent report numbers — a queued
   reconciliation is a live possibility.
6. **Death backfill and allocation.** 63.3 % of confirmed deaths are community deaths confirmed post-mortem;
   the intra-CTE component is partly unallocated by health zone. Death-week boundaries are soft in both
   directions, and the *rising* community share means the death series is increasingly a function of
   post-mortem swabbing effort rather than of clinical outcomes.
7. **Ascertainment can move the reported curve in either direction without transmission changing.** The IHR EC
   puts true size at 3–4× reported and cases-from-known-contacts at ~20 %. An improvement in elicitation adds
   cases; a funding-driven contraction subtracts them.
8. **Funding cliff.** Guterres (27 August) says a further **US$1.1 bn** is urgently needed against US$2.13 bn
   raised; the UK added ~US$29 m. A financing interruption inside the window degrades both transmission control
   and ascertainment — a two-sided risk that can produce a false plateau followed by a real re-acceleration.
9. **Ervebo is deployed but almost certainly irrelevant at these horizons.** Deployment began **27 August**
   (WHO DON616) with 122 frontline/health workers vaccinated in Kisangani (Tshopo: 4 cases in the anchor week);
   >50 000 of 70 000 doses received; a randomised trial runs alongside. Ervebo is licensed for Zaire ebolavirus
   only, cross-protection against BDBV is unproven in humans, and ~10 days are needed to protection. Any effect
   is confined to +4 and may be nil.
10. **Geographic diffusion has not stopped and slightly accelerated**: 57 → 58 → **60** health zones inside the
    anchor week, against 55 → 57 in the previous one. WHO's modelling (EC report) identifies **15 health zones
    at highest risk of further expansion in the coming week**.
11. **Sub-national Rt is heterogeneous and partly supercritical.** The in-repo hierarchical-Bayesian preprint
    reports, for the week of 6 August, Ituri Rt **0.91** (0.68–1.24), North Kivu **1.23** (0.87–1.72) and
    Haut-Uele **1.79** (1.24–2.67). A national decline driven by Ituri can coexist with supercritical
    transmission elsewhere — precisely the shape of a plateau or a later re-acceleration.
12. **No mobility layer covers the forecast window.** The manifest's `checked_at` is 2026-07-27; the newest
    layers are April 2026 Flowminder relocations, the 24 May short-trip annex and 18 May PoE means. No
    behavioural signal can corroborate or refute the deceleration, and none covers the school reopening.
13. **Right-truncation and weekday effects.** 30 August is a Sunday, historically a low-reporting day; the week
    to 30 August ends on its weakest day and began after two of its strongest (82 and 96 on 28–29 August).

---

## 6. DRC — regime definitions used, and why they changed this week

**The reference regime has moved.** Through 25 August I anchored on "the growth/high-level expansion that
prevailed to 16 August" and treated the first declining week as *evidence about* the regime. With a second
declining week, a confirmed peak, zero backfill, falling positivity in both major provinces on a rising alert
flow, and the decline now including North Kivu, that framing is no longer tenable. **The reference regime as of
2026-08-30 is an established but shallow post-peak decline of roughly 8–12 % per week, from a peak of 640
cases (w/e 16 August) to 516 cases and 270 deaths in the anchor week.** The labels are therefore:

- `continued_trend` — the shallow post-peak decline persists broadly as it is: the horizon week implies an
  **average weekly log change ḡ ∈ (−0.16, −0.02]**, i.e. a decline of roughly 2–15 % per week. This is the
  "no substantial change" band, centred on the anchor week's −0.087 with a half-width of about 1 SD of the
  weekly noise.
- `peak_decline` — the decline **steepens decisively into a fast, sustained, unambiguous** post-peak fall:
  **ḡ ≤ −0.16** (halving time ≤ ~30 days), i.e. a qualitatively different shape from the present grind, with a
  "clear peak and sustained decline" discount applied (§6.1).
- `plateau` — the decline **stalls**: **ḡ ∈ (−0.02, +0.08)**, incidence levelled off at approximately the
  current level. Also absorbs fall-then-rebound and rise-then-fall-back paths.
- `reacceleration` — a marked upward break: **ḡ ≥ +0.08** (growth resumes at ≳8 %/week), or a discrete step
  (harmonisation dump; detection catch-up in Haut-Uele / Bas-Uele / Tshopo; a school-driven surge; North Kivu
  re-expansion).

**Consequence for comparability, stated plainly.** DRC case `any_substantial_change` falls from the prior run's
0.68–0.70 to **0.53–0.61**. That is *not* a judgement that the outbreak has become less dynamic. It is because
**the change the 25 August run was forecasting has now occurred and become the baseline**. Readers who wish to
retain the old "expansion" reference should read my `continued_trend` mass (0.39–0.47) as "the peak-and-decline
already identified is confirmed and continues", which under the old labelling would sit inside
`peak_decline` + `plateau`; on that convention `any_substantial_change` would be ~0.85–0.95 at every horizon.
The regime label is a description of the curve's shape at the horizon relative to *now*, and "now" has moved.

**For a further turn down (`peak_decline`)**
- Two consecutive declining weeks (−12.0 %, −8.4 % on cases; −17.7 %, −10.6 % on deaths) with **zero
  retrospective additions**; peak week identifiable and now two weeks in the past.
- **Ituri positivity 26.9 % (1–5 Aug) → 21.0 % (17–20 Aug) → 17.8 % (25–30 Aug)** and **North Kivu ~14 % → 9.1 %
  on rising throughput** — the strongest available evidence the fall is epidemiological.
- The decline is now **broad-based**: Ituri −9.3 %, North Kivu −10.7 % (flat last week), Haut-Uele flat.
- Intra-CTE deaths −25 % week-on-week, CFR increment decelerating (+1.31 → +0.9 → +0.63 → +0.37 pp/week),
  weekly deaths ÷ cases 57.3 % → 53.6 % → 52.3 %, recoveries up to 25.2/day.
- Capacity now large relative to incidence: 978 Ituri beds at ~55 %, a new MSF centre at Beni, 21 laboratories
  with BDBV capacity (IHR EC).
- Susceptible depletion in concentrated foci (WHO put 67.4 % of the previous period's cases in six health
  zones); epidemic age 4–6 months at +4 on any of the competing start dates.

**Against a further turn down / for `plateau`**
- **North Kivu bed occupancy 81 % → 107 %**, two new North Kivu health zones on 26 August, 28 cases on
  29 August; national isolation load at a series high of 896.
- **The anchor week's own trajectory rose**: 69.8 cases/day over 24–27 August against 79.0/day over
  28–30 August, with 96 on 29 August.
- **Schools reopen 1 September**, materialising at +3/+4.
- Haut-Uele flat with 32 % positivity on 103 samples and six points of control on strike; Tshopo and Bas-Uele
  effectively unobserved; sub-national Rt supercritical in North Kivu (1.23) and Haut-Uele (1.79) as of 6 Aug.
- The response is degrading, not improving (Mambasa attack 29 Aug; named refusal neighbourhoods in Bunia;
  ~20 % of cases from listed contacts); a decline driven by susceptible depletion in a few foci typically
  flattens into a long tail rather than continuing to accelerate downward.
- The reported US$1.1 bn financing gap.

**For `reacceleration`**
- A queued harmonisation dump (two precedents; Africa CDC asking for discordant data to be reconciled).
- Detection catch-up in Haut-Uele, Bas-Uele or Tshopo, where positivity is 25–100 % on 2–31 samples.
- School reopening on 1 September in the two largest affected provinces.
- North Kivu re-expansion (Biena, Manguredjipa, 107 % occupancy, Butembo/Beni Rt ~1.9–2.0 in the Tambe
  preprint).
- Against all of that: a marked upward break immediately after two declining weeks, with positivity falling in
  both major provinces on a rising alert flow, is the least-supported of the four regimes.

### 6.1 Quantitative sanity check

Model the cumulative log change of weekly incidence from the anchor week to the horizon week,
G_k ~ N(m_k, s_k). Drift m: the anchor week's −0.087 carried forward and damped, with the fitted
−0.03817/week² decay discounted by roughly 60 % (a linear decay in the growth rate cannot persist) and an
upward nudge from +2 onward for the school reopening and North Kivu — weekly increments −0.09, −0.08, −0.06,
−0.05, giving **m = −0.09, −0.17, −0.23, −0.28**. Dispersion: process variance 0.146²/week compounding, plus
drift uncertainty of 0.065/week (the decline is only two weeks old and WHO's own assessment disagrees) —
s_k = √(0.0213k + (0.065k)²) = **0.160, 0.244, 0.319, 0.391**.

Thresholds from §6: `peak_decline` G ≤ −0.16k (−0.16, −0.32, −0.48, −0.64); `continued_trend` upper bound
G ≤ −0.02k (−0.02, −0.04, −0.06, −0.08); `plateau` upper bound G < +0.08k (+0.08, +0.16, +0.24, +0.32).

| +k | m | s | P(G ≤ peak thr) | P(cont) | P(plateau) | P(reacc) |
|---|---|---|---|---|---|---|
| +1 | −0.09 | 0.160 | Φ(−0.438) = 0.331 | 0.669 − 0.331 = 0.339 | 0.856 − 0.669 = 0.187 | 0.144 |
| +2 | −0.17 | 0.244 | Φ(−0.615) = 0.269 | 0.703 − 0.269 = 0.434 | 0.912 − 0.703 = 0.209 | 0.088 |
| +3 | −0.23 | 0.319 | Φ(−0.783) = 0.217 | 0.703 − 0.217 = 0.486 | 0.930 − 0.703 = 0.227 | 0.070 |
| +4 | −0.28 | 0.391 | Φ(−0.921) = 0.179 | 0.696 − 0.179 = 0.517 | 0.938 − 0.696 = 0.242 | 0.062 |

Two adjustments, both documented:

(a) **"Clear peak and sustained" discount** on `peak_decline` — a low endpoint is necessary but not sufficient
for the shape to read as a decisive sustained decline. Factors 0.75 / 0.82 / 0.88 / 0.92 (rising because more
consecutive weeks make the shape unambiguous), residue to `continued_trend`:
peak → 0.248 / 0.221 / 0.191 / 0.164; cont → 0.421 / 0.482 / 0.512 / 0.531.

(b) **Discrete upward-shock hazard**, taken from `continued_trend`, split ⅔ to `reacceleration` and ⅓ to
`plateau`. Components: harmonisation dump ~0.02 (flat); Haut-Uele/Bas-Uele/Tshopo detection catch-up ~0.02
(flat); school reopening 0.00 / 0.02 / 0.05 / 0.06 (lands at +3/+4); North Kivu re-expansion 0.02 / 0.03 /
0.03 / 0.03. Gross 0.06 / 0.09 / 0.12 / 0.13, **halved to 0.030 / 0.045 / 0.060 / 0.065** to avoid double
counting against the Gaussian tail.

| +k | continued_trend | plateau | peak_decline | reacceleration |
|---|---|---|---|---|
| +1 | 0.391 | 0.197 | 0.248 | 0.164 |
| +2 | 0.437 | 0.224 | 0.221 | 0.118 |
| +3 | 0.452 | 0.247 | 0.191 | 0.110 |
| +4 | 0.466 | 0.264 | 0.164 | 0.106 |

Rounded → **DRC cases: 0.39 / 0.20 / 0.25 / 0.16 · 0.44 / 0.22 / 0.22 / 0.12 · 0.45 / 0.25 / 0.19 / 0.11 ·
0.47 / 0.26 / 0.16 / 0.11** (continued_trend / plateau / peak_decline / reacceleration).

**Why `peak_decline` falls across horizons and `plateau` rises.** These are endpoint comparisons on the
*average* weekly rate. One further steep week is easy for noise to deliver; four consecutive weeks averaging
≤ −16 %/week is a demanding requirement, and the forces that would deliver it (a collapsing epidemic) are
opposed at +3/+4 by the school reopening, North Kivu and the funding cliff. Conversely, a long tail levelling
off near the current level becomes more likely the further out one looks. No monotonicity is forced anywhere.

---

## 7. Uganda — read with arithmetic

**Anchor (2026-07-28):** cumulative **20 confirmed cases, 2 confirmed deaths**, 0 new cases, 0 current
admissions, 0 active contacts, 821 of 831 listed contacts having completed 21-day follow-up, 18 recoveries,
**3 525 persons tested**. Outbreak declared over by the Ministry of Health on 2026-07-28, and **declared
Ebola-free by WHO at the end of August 2026** (26, 27 or 28 August depending on outlet) on the 42-day rule
counted from the 16 July discharge of the last confirmed imported case.

- **Cumulative test positivity:** 20/3 525 = **0.567 %** (0.806 % on 2 482 tests two runs ago; 0.89 % on 2 242
  at 13 July; 1.2 % on 1 787 at 2 July) — falling positivity as volume grew.
- **Incidence:** 20 cases 15 May – 21 June, then **0 new cases on every one of the 37 days 22 June – 28 July**
  in the case series, and no case reported anywhere in the repo since. r = 0; observed Rt of the local chain 0;
  doubling/halving time undefined.
- **Clock:** 37 days since the last case at the anchor, **72 days at forecast_date**, **98 days at +4**.
- **Dashboard caveat, and a reversal of last week's positive.** `dashboard_as_of_date` is still 2026-07-28 and
  the metadata now reads **"Updated 35 days ago"**. `total_persons_tested` moved 2 482 → 3 525 between the
  18 and 25 August runs; **this week it did not move at all**. The testing counter is frozen again, so the
  dashboard supplies no fresh negative evidence. The WHO declaration does, and it is stronger.

**Importation pressure (quantified from the repo).**
- `cross_border__poe_passengers__static.csv`: 7 PoEs, **4 357** mean daily passengers into Uganda;
  Kamango/Busunga 1 308; **Mutwanga/Mpondwe 1 047**; Mahagi/Goli 593; Aru/Vurra 566; Ariwara/Odramacaku 448.
  Border-adjacent affected zones (Mahagi, Aru, Ariwara, Mutwanga) carry **2 654 passengers/day**.
- **No new border zone became affected in the anchor week.** The three additions were Ganga (Bas-Uele) and
  Biena and Manguredjipa (inland Lubero, North Kivu) — none appears in the PoE file. This is the main
  difference from the last run, which had to price Mutwanga's addition on 21 August.
- The DRC epidemic is now **10.2×** the size at which the WHO SEIRD model was calibrated (6 100 cases at
  30 August vs 598 at 8 June) and spans six provinces and 60 health zones — but it **declined ~8.4 %** in the
  anchor week and ~19 % over two weeks, which cuts exportation pressure the other way.
- WHO's IHR EC report (28 August) states the risk to States Parties sharing land borders is significant, names
  **re-introduction into Uganda** first, and reports **four of the 15 highest-risk expansion zones** as
  bordering Uganda, South Sudan or Rwanda.
- **Model hazard.** WHO stochastic SEIRD (Lancet ID, 25 June): 12-week Uganda importation probability
  **94.2 %** → weekly hazard 1 − 0.058^(1/12) = 1 − exp(−0.2373) = **0.211/week**.
- **Empirical hazard.** **0 importations detected in the 69 days (9.857 weeks) 22 June – 30 August.** Jeffreys
  Beta(0.5, 0.5): mean weekly hazard 0.5/(9.857 + 1) = **0.046**; 95 % upper bound
  1 − 0.05^(1/9.857) = 1 − exp(−0.30392) = **0.262**.
- **Central estimate ≈ 0.09/week**, between the empirical 0.046 and the modelled 0.211, weighted toward the
  empirical (ten zero weeks with screening, two border mobile laboratories at Bwera and Arua, Uganda operating
  laboratory/treatment support at Aru and Kasenyi inside DRC) and nudged **down** from the prior run's 0.10 for
  the DRC deceleration and the absence of any new border zone.
- **Exposure window.** The last negative observation is now the **WHO Ebola-free declaration of ~27 August**
  (42 clear days, active surveillance), not the 16 August indirect observation used last week. Allowing ~5 days
  from event to confirmation and publication, the unobserved-hazard windows to each horizon are
  **5 / 12 / 19 / 26 days = 0.714 / 1.714 / 2.714 / 3.714 weeks**:
  1 − exp(−0.09 w) = **0.062 / 0.143 / 0.217 / 0.284**.
- **Reporting-visibility / detection discount ≈ 0.60** (covers both non-detection within the horizon and
  reporting lag; a re-introduction after a WHO Ebola-free declaration would be highly newsworthy, but the
  dashboard is frozen and the in-repo detection cascade for this virus has run long): →
  **0.037 / 0.086 / 0.130 / 0.171**, rounded to **0.04 / 0.09 / 0.13 / 0.17**.
- **Conditional on a detected importation**, P(single contained case with no onward spread) ≈ 0.52 →
  `plateau`; P(sustained onward transmission) ≈ 0.35 → `reacceleration`; P(flare that clearly peaks and
  declines inside the window) ≈ 0.13 → `peak_decline`. Uganda's earlier chain did generate secondary
  transmission (5 locally acquired of 20; 4 health-worker infections), but a chain seeded late in the window
  will not yet *look* sustained, so early horizons load onto `plateau` and the mix shifts toward
  `reacceleration` at +3/+4.

**Regime definitions used for Uganda** (necessary because a plateau at exactly zero is indistinguishable from
continued quiescence, and the country is closed):
- `continued_trend` = zero-incidence quiescence persists; the outbreak stays closed.
- `reacceleration` = renewed **sustained** transmission — a re-introduction generating onward cases.
- `plateau` = the curve steps off zero to a very low non-zero level and flattens — a single detected
  re-introduction contained with no onward spread.
- `peak_decline` = a flare that clearly peaks and then declines within the window.

**Uganda deaths.** Confirmed deaths have stood at 2 since Africa CDC's 28 May report — no new death for
~13 weeks. Uganda's outcome mix is 18 recoveries of 20 cases (CFR 10.0 %) against DRC's 48.4 %. A death-regime
change requires a new case *and* survival of the 1–2-week illness-to-death interval, so
P(death change) ≈ P(case change) × ~0.35–0.40. The floor of 0.01 per component is not zero because of a **live
bookkeeping route**: WHO counts Uganda at 21 cases / 3 deaths (including 1 probable) while MoH / Africa CDC
count 20 / 2, and The Independent (30 Aug) publishes a third breakdown (15 imported, 5 local), so a
reconciliation could move the reported death count with no transmission at all.

---

## 8. Probabilities and the reasoning per cell

**DRC, cases** — `continued_trend` **0.39 → 0.44 → 0.45 → 0.47**; aggregate change
**0.61 → 0.56 → 0.55 → 0.53**. `continued_trend` (the shallow post-peak decline persists) is the modal single
regime at every horizon and becomes more likely the further out one looks, because the average weekly rate
averages out single-week noise. `peak_decline` **0.25 → 0.22 → 0.19 → 0.16** is the largest change component at
+1 and +2 — one or two further steep weeks would deliver it and the positivity evidence supports it — but it
requires a *sustained* ≥16 %/week fall, which becomes harder to average out to four weeks and is opposed at
+3/+4 by the school reopening. `plateau` **0.20 → 0.22 → 0.25 → 0.26** rises across horizons: a decline driven
by susceptible depletion in a handful of Ituri foci, against a degrading response, supercritical Rt in North
Kivu and Haut-Uele, a 1 September school reopening and a US$1.1 bn financing gap, most plausibly flattens into
a long high tail. `reacceleration` **0.16 → 0.12 → 0.11 → 0.11** is elevated at +1 mainly by the within-week
trajectory (82 and 96 cases on 28–29 August after 69.8/day earlier in the week) and by the queued-reconciliation
and detection-catch-up hazards, then settles at ~0.11 where the school and North Kivu hazards keep it from
decaying further.

**DRC, deaths** — `continued_trend` **0.45 → 0.49 → 0.50 → 0.51**; aggregate change
**0.55 → 0.51 → 0.50 → 0.49**, below the case figures at every horizon (0.55 ≤ 0.61; 0.51 ≤ 0.56; 0.50 ≤ 0.55;
0.49 ≤ 0.53). `continued_trend` is *higher* than on the case side at every horizon for a mechanical reason:
intra-CTE deaths (99 in the anchor week, down 25 % week-on-week) encode infections from the 640-case peak week,
so a further fall in deaths over the next one to two weeks is close to arithmetically committed, and the
death series is the noisier and more backfilled of the two. `peak_decline` **0.22 → 0.20 → 0.18 → 0.15** sits
just below the case values: the two-week death decline (−26.4 %) is already steeper than the case decline
(−19.4 %), but because **63.3 % of confirmed deaths are community deaths confirmed post-mortem and are
simultaneously new cases**, the death turn is not an independent signal and should not be scored as more
confident than the case turn. `plateau` **0.20 → 0.20 → 0.21 → 0.23**. `reacceleration`
**0.13 → 0.11 → 0.11 → 0.11**, sustained by the *rising* community share of deaths (58.4 % → 63.3 %), North
Kivu's 67.7 % provincial CFR against Ituri's 45.3 %, the unallocated Ituri CTE deaths, and the demonstrated
habit of attaching earlier deaths retrospectively (174 in one week in July).

**Uganda, cases** — `continued_trend` **0.96 → 0.91 → 0.87 → 0.83**; aggregate change
**0.04 → 0.09 → 0.13 → 0.17**, tracking a ~0.09/week re-introduction hazard over unobserved windows of
0.71/1.71/2.71/3.71 weeks, discounted 0.60 for detection and reporting visibility. Within it, `plateau` (a
single contained re-introduction) 0.02 → 0.08 and `reacceleration` (sustained renewed transmission)
0.01 → 0.06, the mix shifting toward `reacceleration` at the far horizons because a chain seeded early has time
to declare itself. `peak_decline` 0.01 → 0.03. **Below the prior run at every overlapping date** (prior:
0.13 for 6 Sep, 0.18 for 13 Sep, 0.22 for 20 Sep; now 0.09 / 0.13 / 0.17), for four reasons: the last negative
observation advanced from 16 to ~27 August with a formal WHO 42-day clearance behind it, shortening the
unobserved window by ~11 days; a tenth consecutive zero week lowered the empirical hazard 0.052 → 0.046; the
DRC epidemic decelerated ~19 % over two weeks; and **none of the three newly affected DRC health zones is a
border zone**. These are *reported*-curve probabilities: the MoH dashboard's as-of date has not moved for
35 days and its testing counter froze again this week, so an unreported re-introduction is a live possibility
this forecast deliberately does not score.

**Uganda, deaths** — `continued_trend` **0.97 → 0.96 → 0.95 → 0.94**; aggregate change
**0.03 → 0.04 → 0.05 → 0.06**, always well below the case values (0.03 ≤ 0.04; 0.04 ≤ 0.09; 0.05 ≤ 0.13;
0.06 ≤ 0.17), reflecting Uganda's 10 % CFR plus the WHO-vs-MoH 3-versus-2 bookkeeping route.

Nothing is set at 0.00 or 1.00.

**Change versus the 2026-08-25 prior, and why.** The prior run put DRC case `any_substantial_change` at
0.68–0.70 with `plateau` modal (0.33–0.36) and `peak_decline` 0.18–0.26, on a reference regime of "expansion
through 16 August". Five facts drive this revision:
(i) **a second consecutive declining week** — 516 cases against 563 and a peak of 640 — with **exactly zero
retrospective additions** (516 = 6 100 − 5 584 to the unit);
(ii) **the decline is now broad-based**: North Kivu joined it at −10.7 % after +1.7 % the week before, and
Ituri fell 9.3 %;
(iii) **the discriminators strengthened decisively** — Ituri positivity 21.0 % → 17.8 %, North Kivu ~14 % →
9.1 % on rising throughput, alerts +27.8 %, validated suspects +12.3 %, confirmed-per-suspect 25.0 % → 20.2 %,
contact denominator at a series high of 28 372;
(iv) **deaths confirmed the same shape** (302 → 270 after 367), with intra-CTE deaths down 25 % and the CFR
increment decelerating to +0.37 pp/week;
(v) **a dated upward shock entered the window** — schools reopen 1 September across Ituri and North Kivu — and
North Kivu bed occupancy returned above 100 % with two new health zones.
Consequently the **reference regime is reset to "shallow post-peak decline"** (§6); `continued_trend` rises
from 0.30–0.32 to 0.39–0.47 and now *means* "the decline continues"; `plateau` is re-specified as "the decline
stalls" and set at 0.20–0.26; `peak_decline` is re-specified as "the decline steepens decisively" at
0.16–0.25; and `reacceleration` is roughly unchanged at 0.11–0.16 with its +3/+4 mass now coming from the
school reopening rather than from Mutwanga. Uganda's aggregate falls at every overlapping date.

---

## 9. Leading indicators to watch before the next run

1. **The week to 6 September on the Sunday-aligned cumulative.** 640 → 563 → **516**. A third week ≤ ~440 would
   establish `peak_decline`; ~470–545 would confirm `continued_trend`; ~500–560 flat would say `plateau`;
   ≥ ~570 would say the two declining weeks were a sawtooth and the expansion is intact.
2. **Ituri and North Kivu laboratory positivity *with* sample throughput.** Ituri 26.9 % on 255/day (1–5 Aug) →
   21.0 % on 301/day (17–20 Aug) → 17.8 % on 281/day (25–30 Aug); North Kivu ~14 % → 9.1 % on 182/day.
   Positivity continuing down on flat-or-rising throughput is the cleanest confirmation; positivity flat while
   throughput falls would say the pipeline, not the epidemic, is contracting.
3. **Whether the alert step is durable.** 1 553/day (16–22 Aug) → 1 986/day (25–30 Aug), but with 1 830 and
   1 628 on the last two days and only five of six provinces transmitting on four of the six days. If alerts
   fall back toward 1 500 while confirmations stay near 500, the confirmed-per-suspect argument weakens.
4. **North Kivu.** 121 → 108 cases/week but occupancy 81 % → 107 %, two new health zones (Biena, Manguredjipa)
   on 26 August, 28 cases on 29 August, provincial CFR 67.7 %, preprint Rt 1.23 (0.87–1.72). Two consecutive
   weeks above ~130 would reopen the `reacceleration` case on its own.
5. **The school reopening of 1 September.** Watch for school-based alerts, any activation of the
   distance-learning fallback, and a case uptick in Bunia, Rwampara, Butembo and Beni from around 15 September.
6. **Haut-Uele, Tshopo and Bas-Uele.** 32 % laboratory positivity on 103 samples, six points of control on
   strike on 30 August, preprint Haut-Uele Rt 1.79. A sudden appearance of these provinces in the data would
   read as `reacceleration` with no transmission change.
7. **Any retrospective reconciliation.** Read WHO's next weekly report and Africa CDC's briefs for a
   "retrospective data reconciliation" figure *before* computing any week-over-week ratio. The anchor week's
   was 0; the week to 26 July's was 272.
8. **Ervebo.** Deployment began 27 August with 122 frontline workers vaccinated in Kisangani; >50 000 of
   70 000 doses received; a randomised trial alongside. Watch for ring vaccination reaching Ituri and North
   Kivu, and for any BDBV efficacy signal — cross-protection remains unproven.
9. **Funding.** Guterres's US$1.1 bn gap (27 August) against US$2.13 bn raised. A financing interruption would
   degrade transmission control and ascertainment simultaneously and could produce a false plateau followed by
   a real re-acceleration.
10. **Uganda**: any new confirmed case; whether the MoH dashboard's as-of date or its testing counter resumes
    moving (frozen at 28 July / 3 525 for 35 days); and any alert at Mutwanga/Mpondwe, Kamango/Busunga,
    Mahagi/Goli, Aru/Vurra or Ariwara/Odramacaku.

## 10. Key uncertainties

- **The turn rests on two weeks.** Weekly log ratios in this series have SD 0.146; −0.087 is inside 1 SD of a
  zero-growth process. The week ends on a Sunday (59 cases) after the two strongest days of the week
  (82 and 96), so the weekly total flatters the decline relative to the within-week trajectory.
- **WHO's own institutional assessment disagrees.** The IHR Emergency Committee report of 28 August rates
  growth "very high" as of 12 August with Rt 1.24 (case-based) to 1.55 (mortality-based), and SR14 says
  transmission "has not entered a clear declining phase". Both cut-offs precede the declining weeks, but no
  in-repo institutional source yet endorses a decline.
- **A dated upward shock sits inside the window.** Schools reopen on 1 September in Ituri and North Kivu over
  the objection of teachers and parents, with >100 Butembo schools reported to have unusable latrines and
  70–100 pupils per classroom. Its effect is unmodellable from the repo and is priced only as a hazard.
- **Detection is estimated at 25–33 % of true incidence** (IHR EC: epidemic 3–4× larger than reported), and
  only ~20 % of cases are found through contact follow-up with 13 listed contacts per case. A fall in
  *reported* cases is a fall in a fraction of an unknown total; this forecast scores the reported curve.
- **The contact-tracing evidence remains irreconcilable in-repo**: 82.4 % follow-up of already-listed contacts
  (Journal de Kinshasa, 31 Aug) against "tracing is failing" (Al Jazeera, 31 Aug) and the EC's ~20 %/~40 %
  figures, on non-comparable denominators.
- **The death series is partly mechanical and getting more so.** The community share of confirmed deaths rose
  to 63.3 %; a third of the death series is simultaneously new cases, so the death turn is not independent
  confirmation of the case turn.
- **The combined CSV is unusable for the newest week** (case cumulatives absent on 23, 27 and 29 August; the
  30 August row carries the day's deaths in the case column and the case cumulative in the recoveries column;
  the 25 August death value 2 755 contradicts the narrative's 2 744). The entire series used here is taken from
  the INSP narrative and cross-checked against WHO SR14 nationally and provincially. **Anyone recomputing from
  `DRC_numerical_data_daily.csv` will get different, wrong numbers.**
- **Bas-Uele, Tshopo and Haut-Uele are effectively unobserved**, and their laboratory positivity (25–100 % on
  2–31 samples) suggests substantial undetected incidence that could surface abruptly.
- **Sub-national Rt is heterogeneous** — Ituri 0.91, North Kivu 1.23, Haut-Uele 1.79 for the week of 6 August
  in the in-repo hierarchical-Bayesian preprint — so a national decline can coexist with supercritical
  transmission and later re-expansion.
- **My +4 horizon exceeds the defensible range identified in-repo.** The 30 July forecast-evaluation preprint
  concludes 21 days, not 28, is the longest routine operational horizon supportable by this outbreak's history.
- **The `continued_trend` / `peak_decline` / `plateau` boundaries are judgement-laden and were re-specified
  this week** because the reference regime moved from "expansion" to "shallow post-peak decline". §6 states the
  alternative anchoring and its consequence (`any_substantial_change` ~0.85–0.95 on the old convention).
- **Uganda's importation hazard is bracketed only loosely** (0.046/week empirical vs 0.211/week modelled, a
  factor of 4.6), its post-declaration surveillance intensity is undocumented, its dashboard has not moved for
  35 days and its testing counter froze again — so the gap between "a re-introduction occurs" and "a
  re-introduction appears in the reported series" is wide and only crudely priced (a 0.60 factor).
- **No mobility data covers the forecast window.** Newest layers: April 2026 relocations, 24 May short-trip
  annex, 18 May PoE means (manifest checked 27 July). Nothing covers August, September or the school reopening.
- The anchor is **2 days stale for the DRC** (the shortest lag of any run in this series) and **35 days stale
  for Uganda** relative to forecast_date.

## 11. Self-check

- `continued_trend + any_substantial_change = 1` at all 16 (country, metric, horizon) cells. Verified exactly:
  DRC cases 0.39+0.61, 0.44+0.56, 0.45+0.55, 0.47+0.53; DRC deaths 0.45+0.55, 0.49+0.51, 0.50+0.50, 0.51+0.49;
  Uganda cases 0.96+0.04, 0.91+0.09, 0.87+0.13, 0.83+0.17; Uganda deaths 0.97+0.03, 0.96+0.04, 0.95+0.05,
  0.94+0.06.
- `any_substantial_change = plateau + peak_decline + reacceleration` at all 16 cells. Verified exactly:
  DRC cases 0.20+0.25+0.16=0.61, 0.22+0.22+0.12=0.56, 0.25+0.19+0.11=0.55, 0.26+0.16+0.11=0.53;
  DRC deaths 0.20+0.22+0.13=0.55, 0.20+0.20+0.11=0.51, 0.21+0.18+0.11=0.50, 0.23+0.15+0.11=0.49;
  Uganda cases 0.02+0.01+0.01=0.04, 0.05+0.02+0.02=0.09, 0.07+0.02+0.04=0.13, 0.08+0.03+0.06=0.17;
  Uganda deaths 0.01+0.01+0.01=0.03, 0.02+0.01+0.01=0.04, 0.03+0.01+0.01=0.05, 0.03+0.01+0.02=0.06.
- All probabilities in [0, 1], two decimals, none equal to 0.00 or 1.00.
- Death regime-change ≤ case regime-change at every horizon: DRC 0.55 ≤ 0.61, 0.51 ≤ 0.56, 0.50 ≤ 0.55,
  0.49 ≤ 0.53; Uganda 0.03 ≤ 0.04, 0.04 ≤ 0.09, 0.05 ≤ 0.13, 0.06 ≤ 0.17. (Each *component* is also ≤ its case
  counterpart at every horizon.)
- 40 rows per country, 80 data rows plus header; header matches the required schema exactly.
- No monotonicity forced: DRC case `peak_decline` falls (0.25, 0.22, 0.19, 0.16) while `plateau` rises
  (0.20, 0.22, 0.25, 0.26) and `reacceleration` falls then flattens (0.16, 0.12, 0.11, 0.11); DRC death
  `plateau` is flat then rises (0.20, 0.20, 0.21, 0.23); Uganda death `peak_decline` is flat at 0.01 throughout.
- Each cell is an endpoint comparison of the regime at `horizon_date` against the anchor trajectory, not a
  cumulative "emerged by +k".
- Every figure traces to a file listed in §1; all arithmetic is shown in §4, §6.1 and §7. The data-integrity
  corrections (case cumulatives absent on 2026-08-23/27/29; the 2026-08-30 row's transposed columns; the
  deviant 2026-08-25 death value; and the carried-forward 08-06, 08-08, 08-12/13/14, 08-16, 08-18, 08-21 and
  08-22 defects) are documented in §1 and are the reason the series used here differs from the CSV's own
  columns.
