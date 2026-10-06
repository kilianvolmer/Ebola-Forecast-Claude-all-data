# Present-state underreporting nowcast — 2026 Bundibugyo virus disease outbreak, **DR Congo only**

**forecast_date:** 2026-10-06 (pipeline runtime contract)
**Information cutoff:** everything committed in this repository at 2026-10-06
**Output:** `/home/user/Ebola-Forecast-Claude-all-data/forecasts/underreporting/2026-10-06.csv`
**Prior (in-repo, used as a prior and compared against, not copied):**
`reasoning/2026-09-29_underreporting.md` + `forecasts/underreporting/2026-09-29.csv`
(no `prior_forecasts/` mount this run)

This is a **present-state nowcast keyed to `anchor_date`** of the *permanent* undercount — the share of
true BDBV cases (by symptom onset) and true BDBV deaths (by date of death) up to `anchor_date` that is
**never** reported as a confirmed case / confirmed death, *including* reports that arrive after the
anchor. Reports still pending are **not** underreporting here; reporting delay is the separate
late-reporting task. It is **not** a +1..+4 forecast of counts, regime or spillover, and it has **no**
horizon columns. `country` = `DRC`; Uganda, France and Germany are out of scope this run.

---

## 1. Sources actually read this run (all in-repo)

| File | Used for |
|---|---|
| `data/processed/DRC_numerical_data_daily.csv` | DRC daily cumulative confirmed cases / deaths / recoveries / suspects; series now runs to **2026-10-02 (8,442 / 4,080)**. Recoveries now populated to the anchor (**2,213**) and the 16 September deaths gap has been **backfilled (3,605)**; suspects-in-isolation populated to 2 Oct (846). Suspected-case column still frozen at 2026-08-04 (270), suspected-death column at 2026-07-11 (91), suspects-under-investigation at 2026-08-04 (13,393). |
| `data/processed/DRC_numerical_data_daily_metadata.json` | Provenance (INRB-UMIE/BDBV2026-Data mirror of INSP sitreps). GitHub series `latest_date` **2026-10-02** for cases (8,442), deaths (4,080), recoveries (2,213) and suspects-in-isolation (846); `insp_fallback` recorded for **2026-10-01** (SitRep **N°141**, `https://insp.cd/sitrep-n141-mve-bdbv-01-10-2026/`) with no grid values needed beyond cases/deaths. The 23–25 September recoveries parse artefacts noted last week are no longer carried in the CSV. |
| `data/spread-summaries/spread_summary.json` | DRC national record (line 953) with INSP daily narratives **N°136–N°141** (27 Sep – 2 Oct), giving each day's new confirmed cases and the community / intra-CTE split of confirmed deaths; provincial records (Ituri line 1906, North Kivu 5840, Haut-Uélé 16252, Tshopo 16778) and zone records (Bunia, Rwampara, Nizi, Nyankunde, Bambu, Mongbwalu, Mandima, Nia-Nia, Lita, Komanda, Katwa, Beni, Butembo, Kalunguta, Mabalako, Kayna, Kyondo, Musienene, Wamba, Rungu, Makiso-Kisangani). Latest WHO AFRO report in this file is **2026-09-20** — **no WHO external situation report 20 exists in the repo**, so WHO's weekly indicators are 12 days stale at the anchor. |
| `data/npi-summaries/npi_summary.json` | National alert cascade 27 Sep – 2 Oct (line 823); national contact listing/follow-up (line 1835); Ituri safe-burial alerts, burials, post-mortem swabs and swab failures (line 2693); North Kivu safe-burial alerts, burials and swabs (line 13846); laboratory samples and positives by province (line 3501); Ituri community-alert volumes (line 10021); North Kivu community alerts against the **650/day** expectation (line 15346); Tshopo, Haut-Uélé and Bas-Uélé community alerts. |
| `data/context-summaries/context_summary.json` | Community-death share and WHO/INSP readings of it (line 24223); patients cared for outside the standards-compliant network in North Kivu (26291); **high laboratory positivity flagged as an operational risk, "indicating that testing is reaching only a fraction of the infections occurring"** (32698); ring opening in Ituri (31782); IPC-kit and safe-burial input stockouts (2324, 13865); bodies intercepted at points of control and swabbed (26462); point-of-entry alert yield (6320); ERVEBO stockout halting epicentre vaccination (32797); **headline-indicator defects in sitreps N°136, N°140 and N°141** (32829). |
| `data/pharma-summaries/pharma_summary.json` | Case-management capacity: national 49 treatment centres/units, **1,535 active beds**, 821 patients (59.1% national occupancy) — carried forward from WHO report 19, **not updated this round**; Ituri daily admissions/exits and bed occupancy 37–39% with 378 patients in isolation on 2 Oct; national patients in isolation 869 (1 Oct) and 846 (2 Oct), matching the CSV; Bas-Uélé still without a standardised CTE or an ambulance on 1 and 2 Oct. |
| `data/web_research/flexible_summary.json` | Benchmarks, all **unchanged** this round: **WHO Secretariat IHR EC triangulation "3 to 4 times larger"** (meeting 18 Aug, report 28 Aug; assessment period 17 May – 12 Aug), with mortality treated as the more reliable growth indicator "given higher relative ascertainment of fatal outcomes" (case-based Rt 1.24 vs mortality-based 1.55); pooled BDBV CFR **32.8% (25.8–40.2)**; EID 2007 reanalysis adjusted CFR **31.4% / 25.1%** with case under-ascertainment ≈15%; scoping-review band **25–51%** corroborated by US CDC MMWR 25–50%; frontline-worker differential CFR; 2025 Sudan-virus mortality-surveillance yield (21.4% of cases found through death alerts); the in-repo preprint warning that **positivity and testing-volume changes require contextual corroboration** before being read as transmission or detection signals; the live Bayesian outbreak-size nowcast record still carries **no numerical output**. |
| `data/web_research/other_findings_summary.json` | **Level benchmark unchanged** (record `end_date` 2026-09-02): Africa CDC via AP/ABC (2 Sep) "three times the recorded figure"; 21 Aug "only 30 to 40 percent of cases have been detected"; WHO 2–4× / "more than double". Contact-tracing-coverage record still ends 2026-09-24 and still carries **Al Jazeera (25 Sep) citing WHO: ~420,000 contacts expected, ~30,000 listed (~7%)**. |
| `data/web_research/effectiveness_summary.json` | Two-speed divergence record to **28 Sep** (unchanged): AP 23 Sep Ituri −26%, Haut-Uélé −15%, North Kivu +73%; Al Jazeera 25 Sep 868 Ituri vs 567 North Kivu cases in 21 days, North Kivu fatality near 60%; ministry's "globally favourable" self-assessment (Radio Okapi 27 Sep) against WHO's Belizaire "uncontrolled over a vast area"; and the standing note that **no outlet quantifies what share of the Ituri decline is real transmission reduction as opposed to reduced detection**. |
| `data/web_research/acceptance_summary.json` | **Unchanged** since the last run (latest `end_date` 2026-09-28): party official beaten to death in Butembo (28 Sep) hours after a radio appeal on Ebola awareness; civil-society and customary leaders in Mambasa and Beni territory publicly appealing to residents to accept that Ebola exists (27–28 Sep). |
| `data/processed/README_bdbv2026_mobility_data.md` | Mobility mirror unchanged (manifest `checked_at` 2026-07-27): OSRM 519×519 static matrices; IDP matrices end 2025-12-22; Flowminder April 2026 matrices; 7 Uganda-bound PoEs. Structural, not observational — supports the *where* of under-observation but cannot quantify a reporting rate. |

Applied external benchmarks are labelled where they appear (§3, §4, §5) and treated as uncertain. No
remembered or off-repo numbers are used. Operational biological/clinical detail in any source was not
read into this analysis; only population-level surveillance quantities are used.

---

## 2. Frame and anchor

**`anchor_date` = 2026-10-02** — the latest date on or before the cutoff on which the DRC series
reports cumulative confirmed cases or deaths (verified directly: the final CSV row is
`DRC,2026-10-02,8442,4080,2213,,,846,` and the metadata gives `latest_date: 2026-10-02` for cases,
deaths, recoveries and suspects-in-isolation).

**Anchor values:** **8,442 cumulative confirmed cases** and **4,080 confirmed deaths**
(crude case fatality **48.33%**), from **INSP situation report N°141 for the reporting day of
2 October 2026** (66 new confirmed cases, of which 22 community deaths confirmed by post-mortem swab,
plus 16 confirmed intra-CTE deaths = 38 confirmed deaths of the day).

**Series-quality reconciliation — the CSV, the INSP narratives and the laboratory series agree
exactly on every day of the anchor week.**

| Date | New confirmed cases (narrative) | Lab positives | Community deaths | Intra-CTE deaths | Deaths of day | CSV cumulative |
|---|---|---|---|---|---|---|
| 27 Sep | 49 | 49 | 18 | 5 | 23 | 8,116 / 3,924 |
| 28 Sep | 55 | 55 | 17 | 13 | 30 | 8,171 / 3,954 |
| 29 Sep | 53 | 53 | 22 | 6 | 28 | 8,224 / 3,982 |
| 30 Sep | 76 | 76 | 28 | 8 | 36 | 8,300 / 4,018 |
| 1 Oct | 76 | 76 | 19 | 5 | 24 | 8,376 / 4,042 |
| 2 Oct | 66 | 66 | 22 | 16 | 38 | **8,442 / 4,080** |

Summation checks: 49+55+53+76+76+66 = **375**, and 8,067 + 375 = **8,442** ✓.
23+30+28+36+24+38 = **179**, and 3,901 + 179 = **4,080** ✓.
Community 18+17+22+28+19+22 = **126**; intra-CTE 5+13+6+8+5+16 = **53**; 126+53 = **179** ✓.
The daily national laboratory positives in `npi_summary.json` (49, 55, 53, 76, 76, 66) sum to **375**
and reproduce the case increments exactly, so three independent series agree across the whole week.
The anchor week is **six days** (27 Sep – 2 Oct), not seven, because the previous anchor was 26 Sep;
all per-day rates below are computed on the correct denominators.

**Where in-repo sources disagree (rule: WHO / national institute over aggregators).**
* **Counts.** INSP is used because it alone reaches the anchor. There is **no WHO external situation
  report 20** in the repo, so the last WHO/INSP overlap remains 20 September (7,733 / 3,732), where
  they agreed exactly. WHO's weekly cascade indicators are therefore **12 days stale** at this anchor.
* **Level benchmark.** The **WHO Secretariat's 3–4× triangulation** (`confidence: high`) continues to
  govern over **Africa CDC's 30–40% detected** (wire-quoted, `confidence: med`). They intersect on
  0.300–0.333 and Africa CDC's 2 September restatement lands at 0.333. Neither was updated this round.
* **Expected true CFR.** Three literature benchmarks conflict (pooled 32.8%; adjusted 31.4%/25.1%;
  band 25–51%). None is WHO/MoH, so none takes authority precedence; they are triangulated in §3.
* **Contact-tracing coverage** remains four unreconciled measures, never averaged: (a) share of
  *expected* contacts ever identified (**~7%**, WHO via Al Jazeera 25 Sep); (b) share of *listed*
  contacts seen (INSP **79.08%** across the anchor week); (c) *depth* of listing (**3.868** per case at
  the anchor against WHO's own note of 13); (d) share of cases arising outside monitored contacts
  (WHO IHR EC: ~20% found through listed contacts, ~40% ever linked to a chain).
* **North Kivu bed denominators moved again.** INSP reports 261 patients inside normed structures at
  **63.0% occupancy** on 2 October, which implies a normed capacity of about **414 beds**
  (261 / 0.630 = 414.3), up from 354 on 24–26 September and 228 on 19 September. Occupancy percentages
  are therefore **not comparable week-on-week**; the comparable level indicator is the share of
  hospitalised patients cared for **outside** the normed network: **32.0% (26 Sep) → 28.9% (30 Sep) →
  29.2% (1 Oct) → 28.3% (2 Oct)**.
* **Headline-indicator defects, newly recorded.** The cumulative number of infected health-care workers
  was **not reported at all in sitrep N°141 (2 Oct)**; the count of active health zones was absent from
  N°136 (27 Sep) and N°140 (1 Oct), so Africa CDC carries forward 56 active zones from N°138; and the
  provincial point-of-entry traveller components of N°136 do not reconcile with the global total in the
  same report. None of these affects the anchor case/death values, which are corroborated three ways.

---

## 3. Shared CFR structure (input to both metrics)

**Observed at the anchor (2026-10-02).**

1. **Crude CFR:** 4,080 / 8,442. 8,442 × 0.4833 = 4,080.0 ⇒ **48.33%** (48.36% at the previous anchor).
2. **Resolved-outcome CFR:** deaths 4,080, recoveries 2,213 ⇒ resolved 6,293.
   6,293 × 0.6483 = 4,079.8 ⇒ **64.83%** (65.95% a week ago). Resolution completeness
   6,293 / 8,442 = **74.54%** (8,442 × 0.7454 = 6,292.7), up from 73.27%; cases with no recorded
   outcome 8,442 − 6,293 = **2,149 (25.46%)**.
3. **Deaths added per case added since the previous anchor:** cases 8,067 → 8,442 = **+375**;
   deaths 3,901 → 4,080 = **+179**; 179 / 375 = **47.73%**, against 49.67% a week ago.
   Daily rates: confirmations 56.43 → **62.50/day (+10.8%)**; confirmed deaths 28.86 → **29.83/day
   (+3.4%)**. **Reported incidence re-accelerated this week**, reversing three weeks of deceleration.
4. **Provincial and zone CFRs at the anchor (INSP tables, 2 October):** Ituri
   **6,370 / 2,933 = 46.04%** (6,370 × 0.4604 = 2,932.7); North Kivu **1,657 / 979 = 59.08%**
   (1,657 × 0.5908 = 978.9); best-ascertained large zones **Bunia 1,759 / 574 = 32.63%**,
   **Rwampara 1,104 / 376 = 34.06%**, **Nizi 784 / 281 = 35.84%**, **Nyankunde 130 / 37 = 28.46%**,
   **Bambu 203 / 46 = 22.66%**; worst **Beni 376 / 252 = 67.02%**, **Butembo 272 / 174 = 63.97%**,
   **Katwa 579 / 362 = 62.52%**. Ituri + North Kivu = 8,027 of 8,442 = **95.08%** of the caseload.

**Censoring-adjusted CFR among *reported* cases (φ_r).** Deaths resolve faster than recoveries, so
48.33% is biased low and 64.83% biased high. With a ~10-day lag from confirmation to death
registration (cases on 22 September = 7,820):

* 10-day lag: 4,080 / 7,820 → 7,820 × 0.52174 = 4,080.0 ⇒ **0.52174**
* 7-day lag: cases(25 Sep) = 7,989 ⇒ 7,989 × 0.51071 = 4,080.1 ⇒ **0.51071**
* 12-day lag: cases(20 Sep) = 7,733 ⇒ 7,733 × 0.52761 = 4,080.0 ⇒ **0.52761**
* 14-day lag: cases(18 Sep) = 7,614 ⇒ 7,614 × 0.53585 = 4,079.9 ⇒ **0.53585**

→ **φ_r ≈ 0.522 central, defensible range [0.511, 0.536]** — essentially unchanged from last week's
0.522 despite the re-acceleration, because cases and deaths accelerated roughly together.
**This is the allowance for deaths among recent cases that have not yet occurred or been reported** —
it is what keeps reporting delay from being read as underreporting.

**Expected/true CFR (φ_t) — labelled external benchmarks, all in-repo, all uncertain, all unchanged
this round:** adjusted **31.4% / 25.1%** (EID 2007 reanalysis); pooled **32.8% (25.8–40.2)**;
band **25–51%** (scoping review, corroborated by US CDC MMWR 25–50%); best-ascertained in-repo
subgroup, frontline health personnel, **47 / 167 = 28.14%** (WHO, data as of 13 September — carried
forward, and **not updated at all in sitrep N°141**, so used as a reference level, not a trend);
best-ascertained geographies **Bunia 32.63%**, **Rwampara 34.06%**, **Nizi 35.84%**.

**Chosen φ_t = 0.38 central, 0.28–0.50 — held unchanged for the third week.** Two things moved and
roughly cancel: care access at the growth focus improved again (North Kivu's share of hospitalised
patients outside the normed network 32.0% → **28.3%**, normed capacity ~354 → ~414 beds), which argues
for a lower true CFR; but **70.39% of confirmed deaths in the anchor week occurred outside treatment
centres** (up from 62.87%), there is still **no licensed BDBV therapeutic**, and an **ERVEBO stock-out
halted epicentre vaccination and the efficacy study in Ituri on 30 September–1 October** after only
817 cumulative vaccinations there, with protection against Bundibugyo explicitly unproven in every
in-repo source. φ_t = 0.38 sits inside the 25–51% band and above the adjusted and pooled points, which
is where a setting materially worse than the 2007 comparator belongs.

**Ratio of death- to case-reporting rates, r_D / r_C = φ_r / φ_t** (the censoring factor cancels,
because it applies to the reported and the true series alike):

| Reference for φ_t | Arithmetic | r_D / r_C |
|---|---|---|
| Scoping-review upper limit 0.50 | 0.522 / 0.50 | **1.04** |
| Meta-analysis CI upper 0.402 | 0.522 / 0.402 | **1.30** |
| **Chosen φ_t 0.38** | 0.522 / 0.38 | **1.37** |
| Best-ascertained large zone (Bunia), crude-to-crude | 0.48333 / 0.32633 | **1.48** |
| Meta-analysis pooled point 0.328 | 0.522 / 0.328 | **1.59** |
| EID adjusted, pre-intervention 0.314 | 0.522 / 0.314 | **1.66** |
| Frontline-worker cohort (WHO 13 Sep), crude-to-crude | 0.48333 / 0.28144 | **1.72** |
| EID adjusted, post-intervention 0.251 | 0.522 / 0.251 | **2.08** |

→ **r_D / r_C ≈ 1.37 central, 1.04–1.80 range.** Direction: **deaths remain better ascertained than
cases**, corroborated institutionally by the WHO Secretariat's IHR EC assessment, which uses mortality
rather than cases as its growth indicator "given higher relative ascertainment of fatal outcomes".
The ratio is deliberately kept *below* the zone- and cohort-derived values (1.48–1.72) because health
workers and Bunia residents get earlier and better care, a caveat the in-repo frontline-worker
literature states itself.

---

## 4. DRC — cases

**Level anchors (labelled external benchmarks, all in-repo; none updated this round).**

1. **WHO Secretariat, second IHR EC meeting report** (meeting 18 Aug, report 28 Aug; assessment
   period 17 May – 12 Aug), `confidence: high`: "the true size of the epidemic is **3 to 4 times
   larger** than reflected by surveillance data" ⇒ reporting_rate **0.250–0.333**.
2. **Africa CDC via AP/ABC News, 2 September**, `confidence: med`: true cases "may be **three times**
   the recorded figure" ⇒ **0.333**.
3. **Africa CDC (Yap Boum) via AP, 21 August**, `confidence: med`: "only **30 to 40 percent** of cases
   have been detected" ⇒ **0.300–0.400**.
4. **WHO, 22–25 July**, `confidence: med`: two to four times / "more than double" ⇒ **0.250–0.500**.

(1) and (3) intersect on **0.300–0.333**; (2) lands at **0.333**. The consensus point remains **3×**.
The governing source (1) now has a data cut **51 days** before the anchor, over which reported cases
rose from roughly 4,660 (12 Aug) to 8,442 (**+81%**).

**Signals pointing UP (better ascertainment), measured over 27 September – 2 October.**

| Signal | Arithmetic at the anchor week | Direction, magnitude |
|---|---|---|
| **Alert volume rose and almost every validated suspect is investigated** | Alerts 1,812 + 2,621 + 1,971 + 2,688 + 2,402 + 2,493 = **13,987**, i.e. **2,331.2/day against 2,111.7/day** last week (**+10.4%**). Validated suspects 283+420+334+425+514+405 = **2,381**; investigated 283+416+334+407+514+405 = **2,359** ⇒ **99.08%** (2,381 × 0.9908 = 2,359.1), up from 96.94% | Up, moderate |
| **Timely transfer of investigated suspects improved** | Transferred 115+241+218+213+255+207 = **1,249** of 2,359 investigated ⇒ **52.95%** (2,359 × 0.5295 = 1,249.1), against 51.09% last week and WHO's 35.0% within 24 h for 14–20 Sep | Up, small |
| **Community-alert notification rose sharply in absolute terms** | North Kivu community alerts **259 (29 Sep), 277 (30), 256 (1 Oct), 466 (2 Oct)**, against 79–214 the previous week — roughly double, even though the stated expectation rose from 450 to **650/day**, so the *ratios* (39.8%, 42.6%, 39.4%, 71.7%) understate the gain. Ituri community actors notified **498, 304, 163, 170, 259, 389 = 1,783 alerts, of which 489 deaths** (81.5 death alerts/day) | **Up, moderate.** Community notification is the channel that finds the cases and deaths the formal system never sees |
| **Contact listing depth stopped falling** | Contacts under follow-up at the anchor **32,654 for 8,442 cases = 3.868 per case** (8,442 × 3.868 = 32,653.7), against 3.847 a week ago | Up, marginal |
| **IPC ring opening around confirmed cases improved** | Ituri rings opened/expected: 23/37, 14/33, 19/34, 23/41, 18/29, 21/39 ⇒ **118 / 213 = 55.40%** (213 × 0.554 = 118.0), against **47 / 101 = 46.53%** for 22–24 September. Decontamination around the rings actually opened stayed near-complete (70/76 households and 12/13 facilities on 2 Oct) | Up, small — still ~45% of rings never opened |
| **Care capacity kept expanding where mortality is worst** | North Kivu: share of hospitalised patients outside the standards-compliant network **32.0% (26 Sep) → 28.9% (30) → 29.2% (1 Oct) → 28.3% (2 Oct)**; 261 of 364 patients inside normed structures at 63.0% occupancy, implying ~414 normed beds against 354 a week earlier | Up, moderate — repairs the §5 funnel's "capture inside" leg |
| **Geographic contraction still on the record** | WHO report 19 (data to 20 Sep): national 21-day confirmed cases 1,633, −5.0%; **Ituri −25.8%**, Haut-Uélé −18.3%; 14 of 63 affected zones silent for 21 days. AP (23 Sep) Ituri −26%, Haut-Uélé −15%. Ministry (data to 22 Sep): seven zones past 42 days | Up, but **12 days stale** and not re-measured this week |

**Signals pointing DOWN (worse ascertainment).**

| Signal | Arithmetic / value at or near the anchor | Direction, magnitude |
|---|---|---|
| **Test positivity rose on *fewer* tests while cases accelerated — last week's best signal reversed** | National positives/samples 49/270, 55/380, 53/328, 76/474, 76/452, 66/323 ⇒ **375 / 2,227 = 16.84%** (2,227 × 0.1684 = 375.0), against **13.61%** last week, on throughput **371.2/day against 414.6/day (−10.5%)**. Ituri **215 / 1,183 = 18.17%** against 16.53%, throughput 197.2/day against 209.1 (−5.7%). **North Kivu 134 / 861 = 15.56%** against 9.81%, throughput 143.5/day against 176.1 (**−18.5%**). Meanwhile confirmations went 56.4 → **62.5/day**. `context_summary.json` records the in-repo institutional reading directly: high positivity is "flagged as an operational risk, indicating that **testing is reaching only a fraction of the infections occurring and that the epidemiological picture understates transmission**" | **Down, strong.** This is the single most adverse movement of the week and the exact mirror image of the signal that moved last week's median up |
| **Alert verification fell back** | Verified 1,779+2,539+1,971+1,556+2,393+2,492 = **12,730 of 13,987 = 91.01%** (13,987 × 0.9101 = 12,728.6), against **96.50%** last week; driven by a **57.9% (1,556/2,688) collapse on 30 September**, with 99.6–99.9% on 1–2 October | Down, moderate — one-day failure rather than a trend, but unexplained in the source |
| **The contact-identification gap is unchanged and remains the worst measure in the repo** | WHO via Al Jazeera (25 Sep): **~420,000 contacts should be expected from the confirmed cases but only ~30,000 are listed — on the order of 7%**. Not re-measured. At the anchor, **3.868** contacts listed per case against WHO's own note of **13** | **Down, strong.** Cases arising outside any list cannot be found before they present |
| **Follow-up of listed contacts stayed below target and collapsed in the growth province** | Seen/to-follow (five days with absolute figures): 24,717/30,159 (28 Sep), 24,206/30,751 (29), 26,089/32,363 (30), 25,277/31,092 (1 Oct), 23,876/32,654 (2 Oct) ⇒ **124,165 / 157,019 = 79.08%** (157,019 × 0.7908 = 124,170), against **79.96%** last week; 27 September was reported as a rate only (**75.9%**). **North Kivu fell to 60.2% (8,793/14,595) on 2 October**; no province followed up all of its contacts on any day; the 95% target was missed every day | Down, moderate (flat level, adverse provincial composition) |
| **Case origin remains the structural gap** | WHO IHR EC (12 Aug data): ~**20%** of cases identified through follow-up of listed contacts and only ~**40%** ever linked to a chain of transmission; Al Jazeera/CDC (2 Sep): up to **80%** of new cases outside known contacts. Neither re-measured since | Down, strong but stale |
| **North Kivu now carries half the daily caseload** | 33 of the 66 confirmed cases of 2 October (**50.0%**) were North Kivu's; the province took **134 of the week's 375 laboratory positives (35.7%)** against 30.6% last week, with a provincial CFR of **59.08%** and positivity up from 9.81% to 15.56% on 18.5% fewer tests — the classic signature of detection falling behind transmission | **Down, strong** |
| **Acceptance and security at the community interface** | A party official **beaten to death in Butembo (27–28 Sep)** hours after a radio appeal on Ebola awareness; civil-society and customary leaders in **Mambasa and Beni territory publicly appealing to residents to stop denying that Ebola exists (27–28 Sep)**; a **strike of the IPC teams at Bunia on 2 October** cited by INSP as a reason rings were not opened; teams lacking transport at Kilo, Nia-Nia, Mandima, Damas and Fataki every day | Down, moderate |
| **Input stockouts at the detection interface** | **No household, health establishment or school received an IPC kit at all on 1 or 2 October**; safe-burial inputs lacking at Mandima throughout; Bas-Uélé still has **no standardised CTE and no ambulance** on 1 and 2 October | Down, moderate |
| **Point-of-entry alert yield is negligible** | On 27 September the entire national point-of-entry and point-of-control network notified **one** alert (in Ituri), and no lifeless body was intercepted anywhere, against traveller volumes in the hundreds of thousands | Down: volume without yield |
| **Analysis-base defects persist and one worsened** | Suspected-case counter frozen at **270 since 4 August**, suspected-death counter at **91 since 11 July**, suspects-under-investigation at **13,393 since 4 August**; the **cumulative infected-health-worker count was not reported at all in sitrep N°141**; the active-health-zone count was missing from N°136 and N°140; N°136's point-of-entry traveller components do not reconcile with its own global total; North Kivu's normed-bed denominator moved again | Down (documentation / comparability) |
| **WHO's independent weekly series did not advance** | The newest WHO AFRO material in the repo is **external situation report 19, data as of 20 September** — no report 20. Every WHO cascade indicator (84.8% verification, 99.5% validated-suspect investigation, 35.0% timely isolation, 86.5% safe-burial coverage, 32,292 contacts/day) is now **12 days old** at the anchor and could not be refreshed | Down (loss of independent corroboration, widens uncertainty rather than moving the level) |

**Signals the permitted evidence does not let me assess.** No serosurvey of the affected population
exists anywhere in the repo for this outbreak — the only serology record is a 2018 **pre-outbreak,
non-outbreak-area, Zaire-ebolavirus** survey in Kasai-Oriental, which cannot bound the BDBV
asymptomatic fraction here — so "true cases" means *true symptomatic infections meeting the case
definition*, not true infections. No capture–recapture or line-list-completeness study for the 2026
outbreak exists in the repo. No in-repo source quantifies what share of the Ituri decline is real
transmission reduction versus reduced detection (`effectiveness_summary.json` states this explicitly).
The live Bayesian outbreak-size nowcast record still carries **no numerical output**, so no independent
model check was possible.

**Chosen distribution — DRC cases `reporting_rate`:** median **0.325**, 50% CI **[0.280, 0.376]**,
90% CI **[0.208, 0.487]** → factor median **3.08×**, 90% **2.05×–4.81×**.

*Construction.* The median sits just **below the 3× consensus point** (0.333) on which the WHO
Secretariat's upper bound, Africa CDC's 2 September restatement and the upper end of Africa CDC's
21 August band converge. It moves **down by 0.005** from last week's 0.330 for one dominant, measured
reason: **the positivity signal reversed**. Last week's upward move rested almost entirely on Ituri
positivity falling 22.41% → 16.53% on 8.2% more tests per day, with North Kivu 12.16% → 9.81%. This
week positivity rose in both provinces on **fewer** tests (national 13.61% → 16.84% on −10.5%
throughput; North Kivu 9.81% → 15.56% on −18.5%) while confirmations re-accelerated 56.4 → 62.5/day —
the configuration that says detection is not keeping pace, and the one `context_summary.json` itself
labels as testing "reaching only a fraction of the infections occurring". Alert verification also fell
96.50% → 91.01%.

The move is deliberately **small** rather than a full reversal of last week's, for three traceable
reasons. First, the in-repo preprint on laboratory indicators warns explicitly that positivity and
volume changes require contextual corroboration before being read as transmission or detection
signals; a single week in either direction should not swing the level. Second, the front end of the
cascade genuinely improved: alert volume +10.4%, validated-suspect investigation 96.94% → 99.08%,
transfer 51.09% → 52.95%, ring opening 46.5% → 55.4%, and community-alert notification roughly doubled
in North Kivu in absolute terms. Third, the care-access indicator at the growth focus improved again
(28.3% outside the normed network). The net is a modest shading down, not a regime change.

*Intervals.* The 50% interval **[0.280, 0.376]** spans the interior of the WHO 3–4× band and reaches
into the upper half of Africa CDC's 30–40%. The lower tail carries the WHO 4× bound together with the
~7%-of-expected-contacts / ~20%-of-cases-found-through-contacts reading, North Kivu's deteriorating
detection and the possibility that the Ituri decline is substantially detection loss; the upper tail
carries the "more than double" reading of the July WHO statement combined with the measured Ituri
contraction, the 14 zones with no case in 21 days and the improved cascade volumes. 90% width in rate
space **0.279**, **marginally wider** than last week's 0.275, because the two most diagnostic field
signals (positivity and cascade volume) now point in *opposite* directions again and because WHO's
independent weekly series did not update.

**Implied true cumulative cases (context only):** 8,442 / 0.325 = **≈25,975**
(50%: 22,450–30,150; 90%: 17,330–40,590).

---

## 5. DRC — deaths

| Signal | Arithmetic / value | Direction, magnitude |
|---|---|---|
| **Ituri post-mortem swab coverage of burial alerts fell further** | Alerts/burials/swabs: 87/60/59 (27 Sep), 82/58/58 (28), 82/60/55 (29), 76/54/55 (30), 92/57/63 (1 Oct), 69/49/38 (2 Oct). Alerts **488**, swabs **328** ⇒ **67.21%** (488 × 0.6721 = 328.0), against **69.75%** last week. Burials carried out **338 / 488 = 69.26%** (488 × 0.6926 = 338.0), against 72.69%. Unswabbed bodies: 19, 19, 15, —, **27**, 10, attributed to lack of inputs and teams at Mandima or to refusals by families | **Down, moderate** — this is the mechanism that maps most directly to community capture |
| **North Kivu's death channel stayed near-complete but reported on fewer days** | Swabs/alerts where both published: 45/47 (29 Sep), 43/45 (30), 51/51 (2 Oct) ⇒ **139 / 143 = 97.20%** (143 × 0.9720 = 139.0), against 98.36% last week. No swab/alert figures were published for 27, 28 September or 1 October | Down, small; and reporting completeness itself worsened |
| **Combined swab coverage of alerted deaths** | Raw: 328 + 139 = **467 / 631 = 74.01%** (631 × 0.7401 = 467.0) against 81.42% — but the raw fall is **mostly a mix artefact**, because Ituri's weight rose from 443/748 = 59.2% to 488/631 = 77.3% when North Kivu published fewer days. Holding **last week's weights**: 0.592 × 0.6721 + 0.408 × 0.9720 = 0.39788 + 0.39658 = **0.79446 → 79.45%**, i.e. a mix-neutral ratio of **79.45 / 81.42 = 0.9758** | Down, small (−2.4% mix-neutral); and it is an upper-bound-style indicator, since deaths never alerted are invisible to it |
| **Community-death share rose sharply, and the decomposition is clearly adverse** | INSP daily community/total confirmed deaths, 27 Sep – 2 Oct: 18/23, 17/30, 22/28, 28/36, 19/24, 22/38 ⇒ **126 / 179 = 70.39%** (179 × 0.7039 = 126.0), against **62.87%** last week. Decomposed: community confirmed deaths **18.14 → 21.00/day (+15.8%)**; deaths inside treatment centres **10.71 → 8.83/day (−17.6%)**. The share rose because community deaths rose in absolute terms *and* CTE deaths fell — the configuration WHO reads as patients dying before they can be referred | **Down, moderate-to-strong** |
| **Community death-alert notification rose a lot in absolute terms** | Ituri community actors notified **489 community death alerts over the six days (81.5/day)**, matching the burial pillar's 488 alerts almost exactly; North Kivu's total community alerts roughly doubled (259–466/day against 79–214) | **Up, moderate** — for the *ever-reported* target specifically, more deaths entering the alert stream raises the chance of eventual swab confirmation |
| **Care capacity at the growth focus improved again** | North Kivu's share of hospitalised patients outside the standards-compliant network **32.0% → 28.3%**, with 261 of 364 patients inside normed structures and an implied normed capacity of ~414 beds (up from 354). Ituri ran at 37–39% bed occupancy with 378 patients in isolation on 2 October | **Up, moderate** — this is what earns the funnel's "capture inside ≈ 0.95" leg |
| **Bodies intercepted at control points were swabbed this week** | 30 Sep: a lifeless body from the Mandima general referral hospital was **intercepted and swabbed** at the Foner Mambasa point of control. 1 Oct: a lifeless body intercepted at the Dele point of control (Rwampara) was **taken to the morgue for swabbing** | **Up, small** — reverses last week's recurrent failures (three bodies buried unswabbed on 23–24 Sep) |
| **Burial-interface inputs and acceptance** | No IPC kit supplied to any household, health establishment or school on 1 or 2 October; safe-burial inputs lacking and teams without transport at Kilo, Nia-Nia, Mandima, Damas and Fataki; resistance persisting at Bambu, Rwampara, Mangala and Fataki on 2 October; the Butembo killing of 27–28 September | Down, moderate |
| **Probable deaths excluded from confirmed counts** | The national cumulative *suspected deaths* series has been **frozen at 91 since 11 July**; INSP's standing footnote that deaths among confirmed cases are underestimated because diagnostic confirmation is late is unretracted | Down |
| **Labelled external benchmark on the yield of death-based detection** | 2025 Sudan virus outbreak, Uganda (*J Epidemiol Glob Health*, 21 Sep 2026): of 14 cases, **3 (21.4%)** were identified through death-alert investigations and 112 of 534 contacts (21%) came from death investigations | Supports treating the death channel as a genuinely separate, comparatively productive detection stream — but on a 14-case urban outbreak, so it bounds nothing here |
| **CFR structure (§3)** | r_D / r_C ≈ **1.37** (1.04–1.80); WHO's own IHR EC assessment treats deaths as the **more reliably ascertained** stream | Deaths better ascertained than cases, moderately |

**Bottom-up funnel, recalibrated to the observed 70.39% community share.** Let s = true share of
deaths occurring outside designated treatment/transit centres, c = capture there, capture inside
= 0.95. Then r_D = s·c + 0.95(1−s), and the *observed* share outside, s·c / r_D, must equal **0.7039**:

* s·c = 0.7039 r_D and 0.95(1−s) = 0.2961 r_D ⇒ s·c / [0.95(1−s)] = 0.7039/0.2961 = **2.37724**
  ⇒ **s·c = 2.258378 (1−s)**.
* Last week's chosen point (r_D = 0.455, observed share 0.6287) implies
  s·c = 0.6287 × 0.455 = **0.2860585** and 0.95(1−s) = 0.3713 × 0.455 = **0.1689415**
  ⇒ 1−s = 0.177833 ⇒ **s = 0.822167**, **c = 0.2860585 / 0.822167 = 0.347933**.
* **(a) Holding c = 0.347933:** s(0.347933 + 2.258378) = 2.258378 ⇒ s = 2.258378/2.606311 =
  **0.866504**; r_D = 0.347933 × 0.866504 + 0.95 × 0.133496 = 0.301485 + 0.126821 = **0.4283**
  (check 0.301485/0.428307 = 0.7039 ✓).
* **(b) Holding s = 0.822167:** c = 2.258378 × 0.177833 / 0.822167 = 0.401614/0.822167 = **0.48846**;
  r_D = 0.401596 + 0.168941 = **0.5705** (check 0.401596/0.570537 = 0.7039 ✓). This reading requires
  community capture to have **risen 40%** in one week, which the measured swab coverage (down 2.4%
  mix-neutral) flatly contradicts; it is retained only as the upper bound.
* **(c) c scaled by the mix-neutral measured change in combined swab coverage (× 0.9758 ⇒ c =
  0.339510):** s = 2.258378/(0.339510 + 2.258378) = 2.258378/2.597888 = **0.869317**;
  r_D = 0.339510 × 0.869317 + 0.95 × 0.130683 = 0.295142 + 0.124149 = **0.4193**
  (check 0.295142/0.419291 = 0.7039 ✓).

→ The funnel identifies r_D only up to one assumption; the two empirically supported readings sit at
**0.419 – 0.428**, midpoint **0.4238**, against **0.444 – 0.469** (midpoint 0.4565) last week. The whole
of that downward move is driven by the community-share jump 62.87% → 70.39%, which is a **six-day INSP
window** on a metric that has oscillated between 61.3% and 75.0% in WHO's own weekly series over the
past month (75.0% for 31 Aug–6 Sep, 68.0% for 7–13 Sep, 61.3% for 14–20 Sep) and that ranged from
57.9% to 78.3% *within* this anchor week. It should not be allowed to carry the estimate on its own.

**Chosen distribution — DRC deaths `reporting_rate`:** median **0.440**, 50% CI **[0.371, 0.518]**,
90% CI **[0.283, 0.663]** → factor median **2.27×**, 90% **1.51×–3.53×**.

*Construction.* Two independent constructions bracket the choice: the **CFR link** gives
1.3737 × 0.325 = **0.4465**, and the **funnel** gives **0.419 (swab coverage falling) to 0.428
(c constant)**, midpoint 0.4238. The chosen median **0.440** sits between them, shaded towards the CFR
link because (i) the funnel's entire movement this week comes from a volatile six-day community-share
window and (ii) the one funnel input that *is* directly measured — community-death *alerting* — moved
**favourably** (Ituri 81.5 community death alerts/day; North Kivu community alerts roughly doubled),
which bears specifically on the *ever-reported* target this task defines.

The chosen median implies r_D / r_C = 0.440 / 0.325 = **1.3538**, i.e. an implied φ_t of
0.522 / 1.3538 = **0.3856** — marginally above the 0.380 central assumption, inside the stated
0.28–0.50 range, and comfortably below every zone- and cohort-derived ratio (1.48–1.72). I record this
explicitly rather than forcing φ_t: it is the price of letting the funnel pull the death level down
a little, and it is internally consistent with the joint check in §6.

*Why it falls 0.455 → 0.440.* Three drivers, all measured: (i) **down** — the community-death share
rose 62.87% → **70.39%** for an unambiguously adverse reason (community deaths +15.8%/day while CTE
deaths fell 17.6%/day), Ituri swab coverage of burial alerts fell 69.75% → **67.21%**, Ituri burial
coverage fell 72.69% → **69.26%**, up to 27 bodies a day went unswabbed, and no IPC kits at all were
supplied on 1–2 October; (ii) **up** — community death-alert notification rose sharply, intercepted
bodies at control points were swabbed on 30 September and 1 October, and the "capture inside"
assumption is better earned than ever (North Kivu outside-normed 32.0% → 28.3%, normed beds ~354 →
~414); (iii) **mechanically down** — r_C fell 0.330 → 0.325, taking the CFR link from 0.4533 to 0.4465
at an unchanged r_D/r_C of 1.3737. The net is a 3.3% reduction, smaller than the funnel alone would
imply (which would give ~0.424).

*Intervals.* 90% width **0.380**, slightly wider than last week's 0.375, because the two constructions
now **straddle** the chosen median (CFR link 0.4465 above, funnel 0.4238 below) rather than clustering
around it, and because North Kivu stopped publishing swab/alert figures on half the days of the week.
It stays **wider than the case interval** because the level benchmark (3–4×) is a *case*-size
statement and the death rate is reached only through the CFR link and the (non-identified) funnel —
there is no direct institutional statement in the repo about death ascertainment. The upper tail
reaches 0.663, which accommodates the funnel's constant-s reading (0.5705) without endorsing it.

**Implied true cumulative deaths (context only):** 4,080 / 0.440 = **≈9,275**
(50%: 7,880–11,000; 90%: 6,150–14,420).

---

## 6. Why the two metrics differ

**Deaths are better ascertained than cases (r_D 0.440 > r_C 0.325, ratio 1.35), and the difference is
earned from the data, not assumed.**

* **Mechanism.** Deaths are discrete, visible events that trigger a dedicated pillar: **97.20%** of
  North Kivu's alerted deaths and **67.21%** of Ituri's were swabbed in the anchor week, and
  **29.6%** of confirmed deaths occurred inside treatment centres where capture is near-complete.
  Mild and moderate survivors, by contrast, never present: at the anchor only **2,213 recoveries**
  against **4,080 deaths** among 8,442 reported cases, with **2,149 cases (25.46%) carrying no
  recorded outcome at all**.
* **Quantified by the elevated apparent CFR.** Crude **48.33%** / censoring-adjusted **52.17%**
  against **28.14%** in the frontline-worker cohort, **32.63%** in Bunia, **34.06%** in Rwampara and
  **35.84%** in Nizi, and against the labelled **32.8% (25.8–40.2)** pooled, **31.4% / 25.1%**
  under-ascertainment-adjusted and **25–51%** historical benchmarks ⇒ r_D/r_C ≈ **1.37** before the
  funnel pulls the chosen value to **1.35**.
* **Independently endorsed.** The WHO Secretariat's IHR EC assessment uses mortality rather than
  cases as its growth indicator precisely because of "higher relative ascertainment of fatal
  outcomes", and its case-based Rt (1.24) is described as understating true transmission while its
  mortality-based Rt is 1.55.
* **But the gap is bounded above, and narrowed this week.** It is held below the zone- and
  cohort-derived values (1.48–1.72) because those subgroups get earlier and better care, and it fell
  from 1.38 to 1.35 because **70.39%** of confirmed deaths now occur outside treatment centres, Ituri
  swabs only two thirds of its alerted deaths, the suspected-death counter has been frozen at 91 since
  11 July, and burial inputs ran out at Mandima through the whole week.

**Joint coherence check.** Implied true crude CFR at the anchor = 9,272.7 / 25,975.4 = **35.70%**;
un-censoring with the same factor used for the reported series (0.48333 / 0.52174 = 0.92639) gives an
eventual true CFR of 35.70% / 0.92639 = **38.54%** — inside the labelled 25–51% band, above the pooled
meta-analytic point (32.8%) and below its CI upper edge (40.2%), and above the adjusted-CFR benchmarks
(25.1–31.4%), which is where a setting with 70% of deaths outside care, no licensed therapeutic and an
epicentre vaccination stock-out belongs.
At the 50% bounds: (r_C 0.280, r_D 0.371) → 36.48% crude ≈ **39.38%** eventual;
(0.376, 0.518) → 35.08% ≈ **37.87%**. At the joint extremes: (0.208, 0.283) → 35.52% ≈ **38.34%**;
(0.487, 0.663) → 35.50% ≈ **38.32%**. Every combination stays inside the 25–51% band, so the two
metric distributions are mutually consistent as well as individually defensible.

---

## 7. Implied corrected totals (context only — the CSV reports rates and factors)

| Metric | Reported at anchor (2026-10-02) | Implied true (median) | 50% interval | 90% interval |
|---|---|---|---|---|
| cases | 8,442 | ≈25,975 | 22,450 – 30,150 | 17,330 – 40,590 |
| deaths | 4,080 | ≈9,275 | 7,880 – 11,000 | 6,150 – 14,420 |

---

## 8. Change versus the 2026-09-29 prior, and how the prior fared

**Prior (2026-09-29, anchor 2026-09-26):** cases `reporting_rate` median **0.330**
(50% [0.285, 0.381], 90% [0.215, 0.490]); deaths **0.455** (50% [0.386, 0.533], 90% [0.300, 0.675]).
Same DRC-only, 19-quantile schema, so the files are directly comparable.

**How the prior's reasoning held up.**
* The prior raised the **case** rate 0.320 → 0.330 almost entirely on one argument: Ituri positivity
  falling 22.41% → 16.53% on 8.2% more tests per day, with North Kivu 12.16% → 9.81%, read as a real
  transmission decline rather than detection loss. **That argument did not survive the following
  week.** Positivity rose again in both provinces on *fewer* tests (national 13.61% → 16.84% on −10.5%
  throughput; North Kivu 9.81% → 15.56% on −18.5%) and confirmations re-accelerated 56.4 → 62.5/day.
  Two consecutive weeks of opposite readings on the same indicator vindicate the in-repo preprint's
  warning that positivity and volume changes require contextual corroboration — and argue for smaller
  weekly moves and slightly wider intervals, which is what I have done.
* The prior's other upward arguments **did** hold: alert verification stayed high on 1–2 October
  (99.6%, 99.9%), validated-suspect investigation rose again (96.94% → 99.08%), North Kivu's
  normed-care shortfall kept falling (42.0% → 32.0% → 28.3%), and the Mandima backlog reading was
  supported — Mandima notified cases on five of six days this week with no single-day spike, which is
  what a discharged backlog looks like afterwards.
* The prior's **death** level (0.455) was reproduced almost exactly by the CFR link this week
  (0.4465) but is now above the funnel's admissible band (0.419–0.428), which moved down with the
  community-share jump. The prior's note that the funnel readings had "collapsed to a 0.025-wide band"
  proved fragile: a single week's change in the community share reopened a 0.023 gap *between*
  methods rather than within one.

**What I changed, and why.**

* **Cases 0.330 → 0.325.** The positivity reversal (national 13.61% → 16.84% on 10.5% fewer tests;
  North Kivu 9.81% → 15.56% on 18.5% fewer), alert verification 96.50% → 91.01%, confirmations
  re-accelerating to 62.5/day, North Kivu taking 50% of the anchor-day caseload at a 59.08% provincial
  CFR, and the in-repo institutional reading that high positivity means "testing is reaching only a
  fraction of the infections occurring". Held from falling further by the improved front end: alert
  volume +10.4%, investigation 96.94% → 99.08%, transfer 51.09% → 52.95%, ring opening 46.5% → 55.4%,
  community alerts roughly doubled in North Kivu, normed-care shortfall 32.0% → 28.3%.
* **Deaths 0.455 → 0.440.** Community-death share 62.87% → 70.39% with community deaths rising
  (+15.8%/day) and CTE deaths falling (−17.6%/day); Ituri swab coverage 69.75% → 67.21% and burial
  coverage 72.69% → 69.26%; mix-neutral combined swab coverage ×0.9758; and r_C falling, which takes
  the CFR link to 0.4465. Held above the funnel band by the sharp rise in community death *alerting*,
  the swabbing of intercepted bodies on 30 September and 1 October, and the further improvement in
  normed care capacity.
* **φ_t held at 0.38**; **φ_r held at 0.522** (10-day lag; cases and deaths accelerated together);
  **r_D/r_C 1.3737 as the reference, 1.3538 as implied by the chosen pair** (implied φ_t 0.3856).
* **Intervals widened marginally** (cases 90% width 0.275 → 0.279; deaths 0.375 → 0.380) because the
  two most diagnostic field signals point in opposite directions again, because the CFR link and the
  funnel now straddle rather than cluster for deaths, and because **no WHO external situation report 20
  exists in the repo**, so the independent weekly check is 12 days stale.
* **Anchor advanced** 2026-09-26 → **2026-10-02** (8,067/3,901 → 8,442/4,080), a six-day step.

---

## 9. Main uncertainties

1. **The level benchmark is stale and unexplained.** WHO's 3–4× triangulation has a data cut
   **51 days** before the anchor, over which reported cases rose 81%, and the report gives no method
   detail beyond "triangulation across multiple methods and data sources" and no interval. Africa
   CDC's 3× / 30–40% are single wire quotes with no denominator, last restated on 2 September.
2. **WHO's weekly series did not advance this round.** Report 19 (data to 20 September) is still the
   newest; every independent cascade, burial-coverage and contact-workload indicator is 12 days old at
   the anchor, so this week's picture rests almost entirely on INSP's own daily reporting.
3. **Whether "true size of the epidemic" means cases or cases-and-deaths.** It is read here as
   **cases**; if it also covered deaths, the death reporting rate would sit near 0.25–0.33 — at or
   below the 5th percentile of the death distribution — and r_D/r_C would collapse to ~1. The same
   report's separate remark about "higher relative ascertainment of fatal outcomes" argues for the
   cases-only reading.
4. **The CFR benchmarks conflict and none has authority precedence.** φ_t = 0.38 is a judgement
   between an adjusted historical cluster at 0.25–0.33 and a 2026 setting worse than the historical
   comparator. At φ_t = 0.328 the death reporting rate implied by the CFR link would be ≈0.517; at
   φ_t = 0.50 it would be ≈0.339.
5. **φ_r (censoring adjustment).** The 10-day death-lag choice is coarse; φ_r anywhere in
   [0.511, 0.536] is defensible, which moves r_D/r_C between ~1.34 and ~1.41 at φ_t = 0.38 and hence
   the CFR-linked death level between ~0.437 and ~0.458.
6. **Positivity has now flipped sign two weeks running.** Ituri went 14.15% → 22.41% → 16.53% →
   18.17%, North Kivu 12.16% → 9.81% → 15.56%, each time with large throughput swings. The in-repo
   preprint on laboratory indicators warns that an indicator behaving this way cannot be read as a
   transmission or detection signal without corroboration. This is the largest single source of
   instability in the case estimate, in both directions.
7. **Is the Ituri decline real?** Not re-measured since WHO's 20 September cut. `effectiveness_summary.json`
   still records that **no outlet quantifies what share of the Ituri decline is real transmission
   reduction as opposed to reduced detection**, and MSF's 20 September statement about established
   undetected chains has not been retracted.
8. **The funnel is not identified, and its input is volatile.** Constant-c gives 0.4283,
   swab-coverage-scaled c gives 0.4193 and constant-s gives 0.5705; the choice among them is a
   judgement about whether community capture rose or fell. The community-death share that drives all
   three ranged from **57.9% to 78.3% inside this one anchor week** and from 61.3% to 75.0% across
   WHO's last four weekly windows.
9. **North Kivu's death channel went partly dark.** Swab/alert figures were published on only three of
   the six anchor-week days, so the 97.20% is a three-day estimate; the mix-neutral combined coverage
   (79.45%) is a reweighting, not a measurement.
10. **North Kivu is the dominant directional risk.** 50% of the anchor-day caseload, 35.7% of the
    week's laboratory positives (up from 30.6%), provincial CFR **59.08%**, positivity up from 9.81%
    to 15.56% on 18.5% fewer tests, contact follow-up down to 60.2% on 2 October — yet it swabs ~97%
    of its alerted deaths and its normed-care shortfall improved. If its *case* ascertainment is
    materially worse than the national average implies, the case rate belongs nearer the 0.280 lower
    quartile.
11. **The contact system's two denominators have never been reconciled** — ~7% of expected contacts
    ever listed against ~79% of listed contacts followed — and the gap is a factor of eleven on the
    same metric family. The 7% figure is a single wire quote of a WHO expectation whose basis is not
    published.
12. **Backfill versus permanent loss** is the largest conceptual risk: this estimate targets the
    *never-captured* fraction, but the observable gap at any instant mixes it with late reporting, and
    the level anchors are themselves instantaneous reported-vs-true statements. This week's CSV itself
    demonstrates backfill — the 16 September deaths gap and the 23–26 September recoveries have been
    filled in since the last run.
13. **No serology anywhere in the repo for this outbreak.** The only serosurvey record is a 2018
    **pre-outbreak, non-outbreak-area, Zaire-ebolavirus** study in Kasai-Oriental, which cannot bound
    the BDBV asymptomatic fraction. "True cases" therefore means *true symptomatic infections meeting
    the case definition*; a material asymptomatic fraction would push the case reporting rate lower.
14. **Residual series-quality defects.** Suspected-case, suspected-death and
    suspects-under-investigation columns frozen at 4 Aug, 11 Jul and 4 Aug; the infected-health-worker
    count absent from sitrep N°141; the active-health-zone count absent from N°136 and N°140; N°136's
    point-of-entry traveller components not reconciling with its own global total; North Kivu's normed
    bed denominator moved again. None affects the anchor values, which are corroborated three ways (§2).
15. **Vaccination is not a CFR argument and briefly went backwards.** An ERVEBO stock-out halted
    epicentre vaccination and the cross-immunity study in Ituri on 30 September–1 October after 817
    cumulative vaccinations there; stock-outs also recurred in Bas-Uélé and persisted in Tshopo. Every
    in-repo source states that protection against Bundibugyo is unproven, so φ_t is still the
    no-effective-vaccine value.
16. **Mobility layers are structural, not observational.** The mirror is unchanged since 2026-07-27
    (IDP matrices stop 2025-12-22). They support the *where* of under-observation but cannot quantify
    a reporting rate. The live Bayesian outbreak-size nowcast record still carries no numerical output,
    so no independent model check was possible.

---

## 10. Self-check performed

* **Range:** `reporting_rate` ∈ (0,1] on both metrics (0.208–0.663); `underreporting_rate` ∈ [0,1)
  (0.337–0.792); `underreporting_factor` ≥ 1 (1.51–4.81). ✔
* **Cross-quantity coherence** — same distribution under monotone transforms, bounds swapped, checked
  on the median and every one of the 18 bounds per metric:
  * **Cases.** 1 − 0.325 = 0.675 ✔; `underreporting_rate` lo90 = 1 − `reporting_rate` hi90 =
    1 − 0.487 = 0.513 ✔; 1 − 0.435 = 0.565, 1 − 0.410 = 0.590, 1 − 0.391 = 0.609, 1 − 0.376 = 0.624,
    1 − 0.363 = 0.637, 1 − 0.352 = 0.648, 1 − 0.342 = 0.658, 1 − 0.333 = 0.667, 1 − 0.317 = 0.683,
    1 − 0.309 = 0.691, 1 − 0.301 = 0.699, 1 − 0.291 = 0.709, 1 − 0.280 = 0.720, 1 − 0.267 = 0.733,
    1 − 0.253 = 0.747, 1 − 0.235 = 0.765, 1 − 0.208 = 0.792 ✔.
    Factors: 1/0.487 = 2.0534→2.05, 1/0.435 = 2.2989→2.30, 1/0.410 = 2.4390→2.44,
    1/0.391 = 2.5575→2.56, 1/0.376 = 2.6596→2.66, 1/0.363 = 2.7548→2.75, 1/0.352 = 2.8409→2.84,
    1/0.342 = 2.9240→2.92, 1/0.333 = 3.0030→3.00, 1/0.325 = 3.0769→3.08, 1/0.317 = 3.1546→3.15,
    1/0.309 = 3.2362→3.24, 1/0.301 = 3.3223→3.32, 1/0.291 = 3.4364→3.44, 1/0.280 = 3.5714→3.57,
    1/0.267 = 3.7453→3.75, 1/0.253 = 3.9526→3.95, 1/0.235 = 4.2553→4.26, 1/0.208 = 4.8077→4.81 ✔.
  * **Deaths.** 1 − 0.440 = 0.560 ✔; 1 − 0.663 = 0.337, 1 − 0.599 = 0.401, 1 − 0.564 = 0.436,
    1 − 0.539 = 0.461, 1 − 0.518 = 0.482, 1 − 0.500 = 0.500, 1 − 0.484 = 0.516, 1 − 0.469 = 0.531,
    1 − 0.454 = 0.546, 1 − 0.426 = 0.574, 1 − 0.412 = 0.588, 1 − 0.398 = 0.602, 1 − 0.385 = 0.615,
    1 − 0.371 = 0.629, 1 − 0.355 = 0.645, 1 − 0.337 = 0.663, 1 − 0.315 = 0.685, 1 − 0.283 = 0.717 ✔.
    Factors: 1/0.663 = 1.5083→1.51, 1/0.599 = 1.6695→1.67, 1/0.564 = 1.7730→1.77,
    1/0.539 = 1.8553→1.86, 1/0.518 = 1.9305→1.93, 1/0.500 = 2.0000→2.00, 1/0.484 = 2.0661→2.07,
    1/0.469 = 2.1322→2.13, 1/0.454 = 2.2026→2.20, 1/0.440 = 2.2727→2.27, 1/0.426 = 2.3474→2.35,
    1/0.412 = 2.4272→2.43, 1/0.398 = 2.5126→2.51, 1/0.385 = 2.5974→2.60, 1/0.371 = 2.6954→2.70,
    1/0.355 = 2.8169→2.82, 1/0.337 = 2.9674→2.97, 1/0.315 = 3.1746→3.17, 1/0.283 = 3.5336→3.53 ✔.
  (All within 3-dp / 2-dp rounding; the upper tail of `reporting_rate` is the lower tail of the other
  two quantities, as required.)
* **Ordering** `lo90 ≤ lo80 ≤ … ≤ lo10 ≤ median ≤ hi10 ≤ … ≤ hi90` verified row by row on all 6 rows. ✔
* **Case/death difference justified from the evidence** (§3, §5, §6): r_D/r_C = 1.354 at the median,
  derived from φ_r/φ_t and cross-checked against the funnel and the swab-coverage data. ✔
* **6 rows** (3 quantities × 2 metrics), `country` = `DRC`, `anchor_date` = 2026-10-02 on every row;
  header exactly
  `forecast_date,anchor_date,country,metric,quantity,lo90,lo80,lo70,lo60,lo50,lo40,lo30,lo20,lo10,median,hi10,hi20,hi30,hi40,hi50,hi60,hi70,hi80,hi90`;
  rates to 3 dp, factors to 2 dp; **no** `horizon` / `days_from_anchor` columns. ✔
* **Every current-outbreak figure traces to a file listed in §1**, and every CSV value traces to the
  construction in §4 and §5. All arithmetic done by hand and shown; no scripts or code were run. ✔
