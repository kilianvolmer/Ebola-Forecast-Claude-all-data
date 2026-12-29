# Present-state underreporting nowcast — 2026 Bundibugyo virus disease outbreak, **DR Congo only**

**forecast_date:** 2026-12-29 (pipeline runtime contract)
**Information cutoff (shared issue time):** 2026-12-29T06:16Z
**Output:** `/home/user/Ebola-Forecast-Claude-all-data/forecasts/underreporting/2026-12-29.csv`
**Prior (in-repo, used as a prior and learned from, not copied):**
`reasoning/2026-12-22_underreporting.md` + `forecasts/underreporting/2026-12-22.csv`
(no `prior_forecasts/` mount this run)

This is a **present-state nowcast keyed to `anchor_date`** of the *permanent* undercount — the share of
true BDBV cases (by symptom onset) and true BDBV deaths (by date of death) up to `anchor_date` that is
**never** reported as a confirmed case / confirmed death, *including* reports that arrive after the
anchor. Reports still pending are **not** underreporting here; reporting delay is the separate
late-reporting task. It is **not** a +1..+4 forecast of counts, regime or spillover, and it has **no**
horizon columns. `country` = `DRC`; Uganda, Kenya, Nigeria and other countries are out of scope.

All arithmetic below was done by hand and is shown. No scripts or code were run. Operational
biological, laboratory or clinical-protocol detail in any source was deliberately not read into this
analysis; only population-level surveillance quantities (counts, coverage shares, completeness rates)
are used. Several in-repo records read this round mix safe public-health context with trial-design,
assay, sample-handling or treatment detail; from those **only** the high-level surveillance quantity is
carried forward (for example "N of M alerted bodies were swabbed", "N samples received, M analysed",
"N of M contacts seen"), and the protocol-like portions were ignored rather than summarised.

---

## 1. Sources actually read this run (all in-repo)

| File | Used for |
|---|---|
| `data/processed/DRC_numerical_data_daily.csv` | DRC daily cumulative confirmed cases / deaths / recoveries / suspects. Series now carries rows to **2026-12-27**. The **last two rows are partially populated**: 2026-12-26 has cases, deaths **and recoveries all blank** (only suspects in isolation, 229); 2026-12-27 has cases and deaths blank (recoveries 3,963, suspects 900). Last fully reported day with a cumulative case **or** death value is **2026-12-25 (14,001 / 7,066)**; recoveries **3,945**, suspects in isolation **846**. **Seven new dated case/death rows, 19–25 December, with no gaps.** The 7–8 October case/death cells remain blank. Suspected-case column still frozen at 2026-08-04 (270), suspected-death column at 2026-07-11 (91), suspects-under-investigation at 2026-08-04 (13,393). |
| `data/processed/DRC_numerical_data_daily_metadata.json` | Provenance (INRB-UMIE/BDBV2026-Data mirror of INSP sitreps). GitHub series `latest_date` **2026-12-25** for cases (14,001), deaths (7,066), recoveries (3,945) and suspects in isolation (846). `insp_fallback` for **2026-12-27** (SitRep **N°227**) parsed cases "59" and deaths "26", and an `insp_gap_fallback` for **2026-12-26** (SitRep **N°226**) parsed "47" and "34" — these are the sitreps' **new-today** cells, not cumulatives, so the pipeline left the 26 and 27 December cumulative cells blank. **Seven further `github_parser_conflict` entries, 19–25 December**, each with a parser value far below the GitHub value; as in previous rounds these are exactly the daily new-case and new-death counts (§2). |
| `data/spread-summaries/spread_summary.json` | DRC national record (line 1403) with INSP daily narratives **N°219–N°227 (19–27 December)**, each giving the day's new confirmed cases by province and the community / intra-CTE split of confirmed deaths; provincial records Ituri (2801), Nord-Kivu (8270), Haut-Uélé (23712); zone records Bunia (6000), Rwampara (4822), Nizi (11765), Mongbwalu (3694), Beni (15289), Butembo (9148) and others. **No WHO weekly external situation report after number 27 (data as of 15 November) exists in the repo** (searched 27–39; only 27 is referenced). |
| `data/npi-summaries/npi_summary.json` | National alert cascade 19–27 December (line 1273); national contact follow-up with provincial detail (2765); Ituri safe-burial alerts, burials and post-mortem swab counts (4073); North Kivu death alerts, burials, swabs and postponement backlog (19201); Tshopo safe-burial/swab line (26130); provincial laboratory/sample stream (5341, used only for the high-level positivity contrast between post-mortem and living-person samples); case-management load (8080); IPC ring opening (12250, 18163); IPC scorecards (20538); RCCE (21556); Tshopo IPC/logistics (25134, 25642). |
| `data/context-summaries/context_summary.json` | Contact-base volatility and scope breaks, 24–27 December (42949); Haut-Uélé/Rungu displacement and follow-up collapse (52585); post-exposure-prophylaxis refusals at Kisanga, 24 December (53929), read only as a refusal/acceptance signal. |
| `data/pharma-summaries/pharma_summary.json` | Case-management and continuity-of-care context only; vaccine and trial lines read as response-capacity context, with trial-operational detail excluded under the safety boundary. |
| `data/web_research/flexible_summary.json` | **epiforecasts `BVDOutbreakSize` RE-RUN** (line 1160, development build retrieved **29 December 2026**, page last updated 22 December, **data as of 18 December 2026**; the stable build still has not been rebuilt since 27 November): cumulative infections **25,469–30,280 (30% CrI)**, **19,996–39,907 (90%)** against **13,566** laboratory-confirmed cases at the cut-off (an exact match to the series' 18 December value); "roughly **1.5–2.9 times**"; CFR 0.49–0.54 (30%), 0.40–0.62 (90%); latest R **0.85–1.01 (30%)**, the first build with the 30% interval almost entirely below one; Nord-Kivu has overtaken Ituri in weekly confirmed cases. Convergence: joint fit passes with warnings (worst R-hat 1.03, lowest bulk ESS **66**, 2 divergences); across all 12 fits the worst R-hat is **1.18 in the DRC onsets fit, which also shows 227 divergences**; "estimates remain provisional". **WHO Member State briefing deck of 11 December 2026 NOT refreshed** (line 12596, `date_accessed` **2026-12-22**, `end_date` 2026-12-02): national **12,000 observed cumulative cases, 34% of infections detected (33–36%)**, alternative national single fit **40% (39–41%)**; Ituri **48% (46–50%)**, Nord-Kivu **25% (23–27%)**, Haut-Uélé **62% (55–68%)**, Tshopo **43% (36–49%)**, Bas-Uélé **26%**; Greater Bunia **46%**, Nord-Kivu (Beni) **27%**, Nord-Kivu (Butembo and rest) **20%**; zones Bunia 46%, Nizi **32% (27–38%)**, Mandima 51%, Mabalako 34%, Mambasa 58%, Rwampara 46%, Nyankunde 74%. Standing: **WHO Secretariat IHR EC "3 to 4 times larger"** (data cut 12 August, unchanged, mortality treated as the more reliable indicator "given higher relative ascertainment of fatal outcomes"); pooled BDBV CFR **32.8% (25.8–40.2)**; EID 2007 reanalysis adjusted CFR **31.4% / 25.1%**. |
| `data/web_research/other_findings_summary.json` | **Independent external corroboration of the series:** AP copy on PBS NewsHour (**26 December**, "tops 7,000 deaths") reports **7,021 deaths among 13,946 confirmed cases and 3,921 recoveries** — an exact match to the CSV row for **24 December** — and AP (**27 December**) reports confirmed cases topping **14,000**, matching the 25 December anchor. Community-death-share record (5805, `end_date` 2026-12-21) **unchanged**: WHO DG's **six in ten**, repeated by Africanews/AP/AFP on 20–21 December; the one-day 70% (9 December) and Mandima's cumulative ~59% bracket it; AP's "about one-third" of 15 November remains uncorrected. Reuters satellite grave-count record (6444, `end_date` 2026-11-29) **unchanged**: Bunia excess deaths **>1,000 in early November, over 50% above the official Bunia Ebola toll of 707**; Mongbwalu largest cemetery alone **25% above the official >350 toll**, plus several hundred further graves across seven other cemeteries. **NEW (7774):** CODECO attacked Drodro on **18 and 22 December**, suspending seven humanitarian organisations; **WHO had recorded 138 attacks on health facilities and personnel as of 18 December**; AP puts it at "more than 130 since May". **NEW (7718):** a further arson attack on the Sainte Josephine Batika medical centre, Butsili (Beni), **26 December**, seven arrests. **NEW (7867, unverified):** Beni teachers' union SYECO says **more than 125 pupils and about ten teachers** have died of Ebola. |
| `data/web_research/effectiveness_summary.json` | **NEW AND IMPORTANT (9942, `end_date` 2026-12-26): detection failure on Kisanga island (Kisangani, Tshopo) — more than 30 community deaths since late November 2026 before Ebola was confirmed there on 26 December**, with the Tshopo governor reporting residents had been reporting **four to five community deaths a day in the preceding week** and response teams meeting "fierce opposition"; the provincial health minister names contact follow-up as the major problem because teams "had not previously been accepted". The record's own qualifier: officials' statements, no case definition, and it is not stated how many of the 30+ were laboratory-confirmed. **NEW (9718, `end_date` 2026-12-28): entry and exit health checkpoints around Beni and Oicha abandoned from about 25 December** because surveillance agents have not been paid; travellers passing without checks; named abandoned posts Mavivi, Oicha and Katsana. **NEW (9745):** Oicha epidemiological-surveillance pillar gave a **72-hour strike ultimatum on 26 December** over six months of unpaid risk bonuses. **NEW (9772):** Biena (Lubero) response agents decided to strike over **eight months** of arrears (27 December). **NEW (9813):** safe-burial operations physically stopped twice in Mambasa, Ituri — **Teturi 18 December** (burial attacked, six health workers wounded, a nearby health centre team stopped its Ebola work) and **Lwemba 25 December** (two burial agents seriously injured). **NEW (9840):** MSF (statement of 22 December) says **nearly two-thirds of Ebola deaths around Butembo occur in communities**, health promotion is underfunded and its community relays are unpaid. **(9414, update 29 Dec):** the 21 December national pay commitment had not been implemented within a week. **(9442):** 11 suspected cases not isolated at Kabondo (18 December). Standing records on contact-tracing coverage (608, **not refreshed**: **11%** of newly detected cases from known contact lists per Africa CDC, 3 December, i.e. **89% outside**; 27% of *expected* contacts ever identified), testing turnaround, burial capacity, facility closures, insecurity limiting surveillance reach, sample transport and share of deaths outside treatment centres. |
| `data/web_research/acceptance_summary.json` | **NEW (9776):** the 26 December Beni arson attempt, with an AP account of a nurse doused in petrol. **NEW (9805):** the Lwemba burial-team attack of 25 December. **NEW (9832):** barrier measures observed to have loosened in Bunia during the end-of-year festivities, 25–27 December (journalistic observation, not a survey). **NEW (9872):** chief medical officers in Nia-Nia and Butembo warn that holiday self-medication may mask symptoms. Standing: **IRC household survey in Beni** (334 households, fieldwork 18–26 November) — **44.7% had delayed or avoided care out of fear of Ebola**, **only 14.4% would call the official alert number**, 51.5% would go straight to a facility without calling, 58.0% avoid places or routes because of insecurity, clinic attendance reported "almost halved" in six months; **85% say mistrust would keep them from seeking care**; the WHO-cited figure that **86% of Ebola deaths in North Kivu occur in communities**; Mandima chief medical officer's 781/511/270 with **>300 community deaths**; Mongbwalu abscondments. |
| `data/processed/README_bdbv2026_mobility_data.md` | Mobility mirror **unchanged** (manifest `checked_at` **2026-07-27T00:18:32Z**, review date 2026-09-17, "snapshot unchanged since `checked_at`"). Structural, not observational — supports the *where* of under-observation but cannot quantify a reporting rate. |

**A note on the level inputs this week.** Only **one** of the two case-side level anchors refreshed.
The **epiforecasts** development build was re-run to an **18 December** data cut and its implied
ascertainment moved **up** (0.4743 → 0.4903). The **WHO Member State deck was not refreshed**: it still
carries a 2 December cut and is now **23 days** behind the anchor. Last round's narrowing of the case
interval was explicitly justified by "both level anchors were refreshed"; half of that justification has
expired, which is one reason the case interval widens slightly this round.

Applied external benchmarks are labelled where they appear (§3, §4, §5) and treated as uncertain. No
remembered or off-repo numbers are used.

---

## 2. Frame and anchor

**`anchor_date` = 2026-12-25** — the latest date on or before the cutoff on which the DRC series
reports cumulative confirmed cases **or** deaths. Verified directly against the CSV tail
(lines 211–220):

```
DRC,2026-12-18,13566,6800,3815,,,1036,
DRC,2026-12-19,13637,6843,3849,,,909,
DRC,2026-12-20,13709,6879,3858,,,946,
DRC,2026-12-21,13759,6917,3885,,,890,
DRC,2026-12-22,13828,6955,3908,,,929,
DRC,2026-12-23,13875,6974,3921,,,909,
DRC,2026-12-24,13946,7021,3937,,,874,
DRC,2026-12-25,14001,7066,3945,,,846,
DRC,2026-12-26,,,,,,229,
DRC,2026-12-27,,,3963,,,900,
```

**Which columns are blank in the last two rows.** The **2026-12-26** row reports neither cumulative
cases nor cumulative deaths nor recoveries (only suspects in isolation, 229, itself an implausible
one-day drop from 846 and treated as a partial figure). The **2026-12-27** row reports neither
cumulative cases nor cumulative deaths (recoveries 3,963, suspects 900). Neither can therefore be the
anchor under the specification. The metadata shows why: the INSP fallbacks for 26 and 27 December
parsed "47"/"34" and "59"/"26", which the N°226 and N°227 narratives confirm are the days' **new**
confirmed cases and deaths, not cumulatives, so the pipeline correctly declined to write them into the
cumulative columns.

**Anchor values:** **14,001 cumulative confirmed cases** and **7,066 confirmed deaths**
(crude case fatality **50.47%**), from INSP situation report **N°225 for the reporting day of
25 December 2026** (55 new confirmed cases notified in **only two provinces**, Ituri 14 and North Kivu
41 — 100% of the day's cases — and 45 confirmed deaths = 25 community + 20 in treatment centres). The
series is four days behind the forecast date. The anchor advanced **seven days** this round
(18 Dec → 25 Dec), so all weekly rates below are over a **seven-day** window and are labelled as such.

**Series-quality reconciliation — the narrative and the CSV, day by day.**

| Date | Sitrep | New confirmed cases | Community deaths | Intra-CTE deaths | Deaths of day | CSV cumulative |
|---|---|---|---|---|---|---|
| 19 Dec | N°219 | 71 | 28 | 15 | 43 | 13,637 / 6,843 |
| 20 Dec | N°220 | 72 | 26 | 10 | 36 | 13,709 / 6,879 |
| 21 Dec | N°221 | 50 | 24 | 14 | 38 | 13,759 / 6,917 |
| 22 Dec | N°222 | 69 | 26 | 12 | 38 | 13,828 / 6,955 |
| 23 Dec | N°223 | 47 | 12 | 7 | 19 | 13,875 / 6,974 |
| 24 Dec | N°224 | 71 | 28 | 15 | 43 | 13,946 / **7,021** |
| 25 Dec | N°225 | 55 | 25 | 20 | 45 | **14,001 / 7,066** |

Summation checks, all by hand:
* **Cases — exact.** 71 + 72 + 50 + 69 + 47 + 71 + 55 = **435**
  (71+72 = 143; +50 = 193; +69 = 262; +47 = 309; +71 = 380; +55 = 435); 13,566 + 435 = **14,001** ✓,
  matching the CSV to the unit on every one of the seven days.
* **Deaths — four units short, on one day.** 43 + 36 + 38 + 38 + 19 + 43 + 45 = **262**
  (43+36 = 79; +38 = 117; +38 = 155; +19 = 174; +43 = 217; +45 = 262); 6,800 + 262 = **7,062**
  against the CSV's **7,066**. The CSV increment for **24 December is 47** (6,974 → 7,021) while
  **both** the narrative (N°224: 43 deaths = 28 community + 15 treatment-centre) and the metadata
  parser give **43**. A **four-death** discrepancy on a single day, 0.057% of cumulative deaths. It is
  logged, not corrected; the CSV remains the reference for the anchor, as the data-discipline rule
  requires.
* **Community / intra-CTE decomposition complete for all seven days.** Community
  28 + 26 + 24 + 26 + 12 + 28 + 25 = **169** (28+26 = 54; +24 = 78; +26 = 104; +12 = 116; +28 = 144;
  +25 = 169). Intra-CTE 15 + 10 + 14 + 12 + 7 + 15 + 20 = **93** (15+10 = 25; +14 = 39; +12 = 51;
  +7 = 58; +15 = 73; +20 = 93). 169 + 93 = **262** ✓. **Seventh consecutive week at 100%
  decomposability.**
* **Second, independent arithmetic reconciliation.** The metadata logs a `github_parser_conflict` on
  each of 19–25 December in which the parser value is far below the GitHub value: cases 71, 72, 50, 69,
  47, 71, 55 and deaths 43, 36, 38, 38, 19, 43, 45 — **exactly the daily new-case and new-death counts**
  in the table. The parser is reading the sitrep's "new today" cell. All seven days' case increments and
  six of the seven death increments are confirmed to the unit by this second path; 24 December is the
  one day where the two paths differ (by four deaths). GitHub was retained in every case, which is
  correct.
* **Independent external reconciliation of the level, exact.** AP copy on PBS NewsHour
  (**26 December 2026**) gives **7,021 deaths among 13,946 confirmed cases and 3,921 recoveries** — an
  exact match to the CSV row for **24 December** on all three streams — and AP of **27 December**
  reports confirmed cases topping **14,000**, consistent with the 25 December anchor of 14,001. A
  Telegram relay of the same wire copy repeats 7,021 / 13,946 / 3,921 and notes **four provinces at 42
  days without a confirmed case**.
* **A post-anchor cross-check.** SitRep N°226 (26 Dec) gives 47 new cases and 34 deaths and N°227
  (27 Dec) 59 and 26. 14,001 + 47 = 14,048; + 59 = 14,107; 7,066 + 34 = 7,100; + 26 = 7,126. These lie
  after the anchor and are **not used** in any computation.

**Where in-repo sources disagree (rule: WHO / national institute over aggregators).**
* **Counts.** INSP reaches the anchor; AP corroborates the 24 December row exactly and the 25 December
  level to the nearest thousand. **WHO external situation report 27 (data as of 15 November) remains
  the newest WHO weekly in the repo**, so the independent-*weekly*-verification gap has widened from 33
  days to **40 days** (15 Nov → 25 Dec). Adverse for model risk; not evidence about ascertainment.
* **A four-unit CSV/narrative death discrepancy on 24 December**, described above. Logged. Its effect
  on the community-death share is immaterial: if all four extra deaths were non-community the share
  would be 169/266 = 63.53%; if all four were community, 173/266 = 65.04%; my narrative-based 64.50%
  sits inside that band.
* **Level benchmark, case side — one anchor refreshed, one went stale.** The **WHO Member State deck
  of 11 December** (Imperial/INRB/WHO, data to **2 December**, accessed 22 December, **not re-accessed
  this round**) gives **34% (33–36%)** with an alternative national single fit at **40% (39–41%)**;
  2 Dec → 25 Dec = **23 days** behind the anchor, up from 16. The **epiforecasts** development build
  (data to **18 December**, 7 days behind the anchor) implies ≈**0.4903**. The **WHO Secretariat's
  August "3 to 4 times larger"** is now **135 days** behind the anchor (12 Aug → 25 Dec = 19 + 30 + 31
  + 30 + 25 = 135) and has not been withdrawn.
* **The deck-versus-series gap, as last round.** The deck reports **12,000 observed cumulative cases**
  as of 2 December against the series' **12,550** for that date — a shortfall of **550 (4.38%)**. Read
  against the series' own numerator the deck's infection estimate (12,000 / 0.34 = 35,294) would imply
  12,550 / 35,294 = **35.56%**, i.e. slightly *more* optimistic than 34%. I use 0.34 at face value, the
  conservative choice, as in previous rounds.
* **The deck's sub-national ordering still does not match the CFR ordering everywhere.** It matches for
  Nord-Kivu (25% detected, crude CFR **57.42%** — the highest provincial CFR) and Haut-Uélé (62%
  detected, crude CFR **41.42%**). It **does not** match for **Nizi**, which the deck puts at **32%
  (27–38%)** while Nizi has the second-lowest CFR of any large zone (**38.74%**). That mismatch is one
  reason the deck does not take the whole weight.
* **Expected true CFR.** Benchmarks still conflict: pooled **32.8% (25.8–40.2)**; EID adjusted
  **31.4% / 25.1%**; Uganda 2007-08 **25–36%**; DRC 2012 **34–58%**; the in-repo zone observations at
  the anchor span roughly **23%–66%** (Bunia 37.23%, Nizi 38.74%, Rwampara 39.74% at one end;
  Beni 65.19%, Butembo ≈63% at the other); and the epiforecasts posterior CFR **0.49–0.54 (30% CrI),
  0.40–0.62 (90%)**. None is WHO/MoH, so none takes authority precedence; triangulated in §3.
* **Community-death share — essentially flat, and still above the external statement.** INSP's own
  *confirmed*-death split gives **64.50%** over the seven anchor days (169/262) and **64.58%** over the
  last thirteen reported days (299/463, 13–25 December); the **WHO Director-General's "six in ten"**
  was repeated by Africanews/AP/AFP on 20–21 December, and **MSF on 22 December** says "nearly
  two-thirds" for the Butembo area. The one-week internal measure sits **4.5 points above** the DG's
  statement and squarely on MSF's. After three volatile weeks (63.2%, 59.0%, 64.7%) the input has
  **steadied at 64.5%** — materially reducing one of last round's stated uncertainties.
* **Contact-tracing coverage** remains unreconciled on **three** denominators and is never averaged:
  (a) share of *expected* contacts ever identified — **27%** (Africa CDC, 3 Dec, on a 60-per-case
  planning assumption); (b) share of *listed* contacts seen (INSP **79.35%** nationally over the anchor
  seven days, or **79.11%** excluding the 25 December day on which North Kivu transmitted nothing);
  (c) share of cases arising **outside** monitored contacts — **89%** (Africa CDC, 3 Dec), unchanged
  and still the most adverse value recorded in this task. Listing *depth* is **2.024** contacts per
  cumulative case this week, against 2.183 last week and WHO's own note of 13 per case.
* **Cascade-denominator completeness still partial.** Seven of eight provinces transmitted alert data
  on six of the seven days (six on 26 December); South Kivu absent throughout. North Kivu transmitted
  **no contact-follow-up data at all on 25 December**, the anchor day. All national cascade
  denominators below are therefore **floors**.
* **Headline-indicator defects persist.** Suspected-case counter frozen at **270 since 4 August**,
  suspected-death counter at **91 since 11 July**, suspects-under-investigation at **13,393 since
  4 August**; 7–8 October cells still blank.

---

## 3. Shared CFR structure (input to both metrics)

**Observed at the anchor (2026-12-25).**

1. **Crude CFR:** 7,066 / 14,001. 14,001 × 0.5 = 7,000.5; 7,066 − 7,000.5 = 65.5;
   65.5 / 14,001 = 0.0046782; 0.5 + 0.0046782 = **0.5046782 ⇒ 50.47%** (50.13% at the previous anchor).
   INSP's own narrative gives 50.5% ✓.
2. **Resolved-outcome CFR:** deaths 7,066, recoveries 3,945 ⇒ resolved **11,011**.
   11,011 × 0.641726 = 7,066.0 ⇒ **64.17%** (64.06% a week ago). Resolution completeness
   11,011 / 14,001 = **78.65%** (14,001 × 0.78645 = 11,011.1), up from 78.25%; cases with no recorded
   outcome 14,001 − 11,011 = **2,990 (21.35%)**.
3. **Increments since the previous anchor (7-day step, 18 Dec → 25 Dec):** cases 13,566 → 14,001 =
   **+435** (435/7 = **62.14/day**, against 59.33/day, **+4.7%**); deaths 6,800 → 7,066 = **+266**
   (266/7 = **38.00/day** against 33.67/day, **+12.9%**); deaths added per case added
   266 / 435 = **61.15%** (435 × 0.6115 = 266.0), against 56.74% a week ago. **Deaths accelerated
   relative to cases, reversing two weeks of the opposite** — mildly *adverse* for case ascertainment
   (fewer non-fatal cases entering the count per death).
4. **Provincial and zone CFRs at the anchor (INSP tables, 25 December):** Ituri
   **8,830 / 4,235 = 47.96%** (8,830 × 0.4796 = 4,234.9; INSP gives 48.0% ✓); Nord-Kivu
   **4,399 / 2,526 = 57.42%** (4,399 × 0.5742 = 2,525.9), up from 57.04%; Haut-Uélé
   **618 / 256 = 41.42%** (618 × 0.4142 = 256.0). Best-ascertained large zones by CFR
   **Bunia 2,337 / 870 = 37.23%** (2,337 × 0.37227 = 870.0), **Nizi 968 / 375 = 38.74%**
   (968 × 0.3874 = 375.0; the zone's table entry was unchanged on 25 December, its last movement being
   24 December), **Rwampara 1,359 / 540 = 39.74%** (1,359 × 0.39735 = 540.0). At the other end
   **Beni 1,580 / 1,030 = 65.19%** (1,580 × 0.6519 = 1,030.0) and **Butembo ≈ 398 / 251 ≈ 63%**.
   Ituri + Nord-Kivu = 8,830 + 4,399 = 13,229 of 14,001 = **94.49%** of the caseload; Ituri alone
   **63.07%** (14,001 × 0.6307 = 8,830.4), down from 64.12% — Nord-Kivu is now **31.42%**
   (14,001 × 0.3142 = 4,399.1), up from 30.25%, and epiforecasts' 18 December build records Nord-Kivu
   **overtaking Ituri in weekly confirmed cases** for the first time.

**Censoring-adjusted CFR among *reported* cases (φ_r).** Deaths resolve faster than recoveries, so
50.47% is biased low and 64.17% biased high. Dividing the anchor death count by the case count at
several lags (all case values from the CSV):

* 6-day lag: cases(19 Dec) = 13,637 ⇒ 13,637 × 0.518149 = 7,066.0 ⇒ **0.5181**
* 7-day lag: cases(18 Dec) = 13,566 ⇒ 13,566 × 0.520859 = 7,066.0 ⇒ **0.5209**
* 8-day lag: cases(17 Dec) = 13,493 ⇒ 13,493 × 0.52368 = 7,066.0 ⇒ **0.5237**
* 9-day lag: cases(16 Dec) = 13,445 ⇒ 13,445 × 0.52554 = 7,065.9 ⇒ **0.5255**
* **10-day lag: cases(15 Dec) = 13,392 ⇒ 13,392 × 0.52763 = 7,066.0 ⇒ 0.52763**
* **11-day lag: cases(14 Dec) = 13,346 ⇒ 13,346 × 0.52945 = 7,066.0 ⇒ 0.52945**
* 13-day lag: cases(12 Dec) = 13,210 ⇒ 13,210 × 0.53490 = 7,066.0 ⇒ **0.5349**
* 14-day lag: cases(11 Dec) = 13,158 ⇒ 13,158 × 0.53700 = 7,065.9 ⇒ **0.5370**

→ **φ_r = 0.5285 central** (midpoint of the 10- and 11-day lags,
(0.52763 + 0.52945)/2 = 1.05708/2 = 0.52854, carried as 0.5285), **defensible range [0.518, 0.537]** —
up 0.0025 from last week's 0.526, consistent with deaths accelerating relative to cases. **This is the
allowance for deaths among recent cases that have not yet occurred or been reported** — it is what
keeps reporting delay from being read as underreporting. The 10–11-day lag convention is unchanged from
previous rounds and is retained for comparability.

**Expected/true CFR (φ_t) — labelled external benchmarks, all in-repo, all uncertain:** adjusted
**31.4% / 25.1%** (EID 2007 reanalysis); pooled **32.8% (25.8–40.2)**; historical bands **25–36%**
(Uganda 2007-08) and **34–58%** (DRC 2012); the best-ascertained in-repo subgroup, frontline health
personnel, **unchanged** at Africa CDC's **63 / 397 = 15.87%** (data of 25 October); and the
**epiforecasts posterior CFR of 0.49–0.54 (30% CrI), 0.40–0.62 (90%)**.

Un-censoring the best-ascertained zone CFRs with the same factor that applies to the national series,
0.5046782 / 0.5285 = **0.954926** (0.5285 × 0.954926 = 0.504678 ✓), gives **eventual** zone CFRs of

* Bunia 0.37227 / 0.954926 = **38.98%** (0.954926 × 0.389842 = 0.372272 ✓)
* Nizi 0.38740 / 0.954926 = **40.57%** (0.954926 × 0.405686 = 0.387400 ✓)
* Rwampara 0.39735 / 0.954926 = **41.61%** (0.954926 × 0.416112 = 0.397351 ✓)

Mean **(38.98 + 40.57 + 41.61)/3 = 121.16/3 = 40.39%**, against 40.27% last week — up 0.12 points.

**φ_t raised 0.404 → 0.405; range held at 0.29–0.55.** Three movements, all upward but small: the
best-ascertained-zone reference rose (40.27% → 40.39%); the national caseload shifted further towards
Nord-Kivu (share 30.25% → 31.42%), which carries the higher CFR; and Nord-Kivu's own provincial CFR
rose (57.04% → 57.42%). I move φ_t by about half the zone-reference move plus a small allowance for the
caseload shift, which is the convention used in earlier rounds. **Caveats, unchanged:** the epiforecasts
CFR posterior brackets the observed censoring-adjusted CFR of the reported series (0.5285), i.e. the
model essentially *reproduces* the observed CFR rather than inferring a differentially missed mild tail,
so it is used only to set the upper bound of the φ_t range, not to move the centre; and the WHO deck
puts **Nizi** — one of the three zones in my φ_t reference — at only **32% detection**, which would make
its low CFR partly an artefact of *under*-ascertainment of deaths rather than good ascertainment of
cases. Both are reasons to keep the φ_t range wide at 0.29–0.55.

**Ratio of death- to case-reporting rates, r_D / r_C = φ_r / φ_t** (the censoring factor cancels,
because it applies to the reported and the true series alike):

| Reference for φ_t | Arithmetic | r_D / r_C |
|---|---|---|
| epiforecasts posterior CFR 30% upper 0.54 | 0.5285 / 0.54 | **0.979** |
| epiforecasts posterior CFR 30% lower 0.49 | 0.5285 / 0.49 | **1.079** |
| Historical upper (DRC 2012 band) 0.50 | 0.5285 / 0.50 | **1.057** |
| Meta-analysis CI upper 0.402 | 0.5285 / 0.402 | **1.315** |
| **Chosen φ_t 0.405** | 0.5285 / 0.405 | **1.305** |
| Best-ascertained large zone (Bunia), crude-to-crude | 0.5046782 / 0.37227 | **1.356** |
| Meta-analysis pooled point 0.328 | 0.5285 / 0.328 | **1.611** |
| EID adjusted, pre-intervention 0.314 | 0.5285 / 0.314 | **1.683** |
| Frontline-worker cohort (Africa CDC 25 Oct), crude-to-crude | 0.5046782 / 0.15869 | **3.18** |

→ **r_D / r_C ≈ 1.305 central, 0.98–1.68 range** (1.302 last week; essentially unchanged). Direction:
**deaths remain better ascertained than cases**, corroborated institutionally by the WHO Secretariat's
IHR EC assessment, which uses mortality rather than cases as its growth indicator "given higher
relative ascertainment of fatal outcomes". The ratio is deliberately kept *below* the zone- and
cohort-derived values because health workers and Bunia residents get earlier and better care.

---

## 4. DRC — cases

**Level anchors (labelled external benchmarks, all in-repo).**

1. **WHO Member State briefing deck, 11 December 2026** (Imperial College WHO Collaborating Centre with
   INRB and WHO, data as of **2 December 2026**, accessed 22 December, **not refreshed this round**):
   **34% of infections detected (33–36%)** nationally ⇒ reporting_rate **0.330–0.360, point 0.34**;
   **alternative national single fit 40% (39–41%)**. Sub-nationally: Ituri **0.48 (0.46–0.50)**,
   Nord-Kivu **0.25 (0.23–0.27)**, Haut-Uélé **0.62 (0.55–0.68)**, Tshopo **0.43 (0.36–0.49)**,
   Bas-Uélé **0.26**; operational regions Greater Bunia **0.46**, Central Ituri **0.42**, Ituri (other)
   **0.57**, Haut-Uélé/Nia-Nia **0.42**, Nord-Kivu (Beni) **0.27**, Nord-Kivu (Butembo and rest)
   **0.20**. **23 days** before the anchor.
2. **WHO Secretariat, second IHR EC meeting report**, `confidence: high`: "the true size of the
   epidemic is **3 to 4 times larger** than reflected by surveillance data" ⇒ reporting_rate
   **0.250–0.333**. Data cut 12 August, **135 days** before the anchor. **Not refreshed, not
   withdrawn.**
3. **Africa CDC via AP/ABC News, 2 September**, `confidence: med`: "**three times**" ⇒ **0.333**.
4. **Africa CDC (Yap Boum) via AP, 21 August**, `confidence: med`: "only **30 to 40 percent** of cases
   have been detected" ⇒ **0.300–0.400**.
5. **Geographical, 26 October**, anonymous clinician, publisher-flagged unverified ⇒ **0.250–0.333**,
   very low weight.
6. **epiforecasts `BVDOutbreakSize`, RE-RUN (development build, retrieved 29 December, data as of
   18 December 2026)**: cumulative **infections** of **25,469–30,280 (30% CrI)** and
   **19,996–39,907 (90%)** against **13,566** laboratory-confirmed cases in the same data (the series'
   value for 18 December ✓). Inverting, by hand:
   * 13,566 / 25,469 = **0.5326** (25,469 × 0.53265 = 13,566.1 ✓)
   * 13,566 / 30,280 = **0.4480** (30,280 × 0.44802 = 13,566.0 ✓)
   * 13,566 / 19,996 = **0.6784** (19,996 × 0.67844 = 13,566.1 ✓)
   * 13,566 / 39,907 = **0.3399** (39,907 × 0.33994 = 13,566.0 ✓)
   ⇒ implied reporting rate **0.448–0.533 (30% CrI)**, **0.340–0.678 (90%)**; centre of the 30%
   interval (0.4480 + 0.5326)/2 = 0.98060/2 = **0.4903**. Multipliers **1.88–2.23 (30%)**,
   **1.47–2.94 (90%)** — the page itself says "roughly 1.5–2.9 times".
   **Stability:** implied centres over the last seven releases 0.490, 0.4915, 0.4914, 0.4755, 0.4755,
   0.4743 and now **0.4903** — a **+0.016 move in one week** with no change of method, which is itself
   evidence of instability. Its data cut is **7 days** behind the anchor.
   **Convergence did not improve:** the joint fit still passes with warnings but its lowest bulk ESS
   fell **99 → 66** (threshold 100) and it now shows 2 divergences; across all 12 fits the worst R-hat
   is **1.18 in the DRC onsets fit, with 227 divergences** — and onsets is the stream most directly
   relevant to case ascertainment. The authors state the estimates remain provisional, and it is a
   development build.

**The clusters remain converged, but one side went stale.** The spread is **0.333–0.490**, and the only
estimate above 0.40 is still a single provisional model. The deck (0.34) and the stale institutional
consensus (0.333) are within 0.7 points of each other, so reweighting between them is nearly
immaterial — a useful property, demonstrated in cross-check 2 below.

**Weighting decision, stated explicitly.**
* **WHO Member State deck (0.34): weight 0.40 → 0.37.** It was **not** refreshed; its data cut has gone
  from 16 to **23 days** behind the anchor, and its sub-national ordering still conflicts with the CFR
  ordering for Nizi (32% detection against the second-lowest large-zone CFR in the series). I shave it
  only modestly because it remains the only WHO-published, interval-bearing, sub-nationally resolved
  estimate, and because its headline is corroborated by the independent institutional consensus.
* **epiforecasts (0.4903): weight held at 0.22.** It was re-run to an 18 December cut whose
  laboratory-confirmed denominator matches the series exactly, which argues for a raise; but its data
  cut is still 7 days behind the anchor, its implied centre moved 0.016 in one week with no change of
  method, its joint-fit bulk ESS fell 99 → 66, and a new poorly converged DRC onsets fit (R-hat 1.18,
  227 divergences) appeared in precisely the stream that drives case ascertainment. Those offset, so
  the weight is held.
* **Stale institutional consensus (0.333): weight 0.38 → 0.41.** It picks up the 0.03 shaved from the
  deck. It was not refreshed either, but it is the reading that this week's field evidence
  corroborates: a month-long undetected community cluster on Kisanga island, the investigation
  shortfall deepening to 77.25%, and the surveillance/screening pillar losing staff to pay arrears.

**Signals pointing UP (better ascertainment), measured over the seven anchor days.**

| Signal | Arithmetic at the anchor window | Direction, magnitude |
|---|---|---|
| **National follow-up of listed contacts improved materially** | Seen/under-follow-up: 20,494/25,986 (19 Dec, 78.9%), 21,343/27,561 (77.4%), 24,137/30,712 (78.6%), 21,385/26,443 (80.9%), 24,486/31,038 (78.9%), 20,980/26,150 (80.2%), 6,502/7,698 (25 Dec, 84.5%, **excluding North Kivu, which transmitted nothing**). Window **139,327 / 175,588 = 79.35%** (175,588 × 0.793488 = 139,327) against **75.62%**; excluding the incomparable 25 December day, **132,825 / 167,890 = 79.11%** | **Up, moderate** |
| **Verification complete on every day** | All transmitting provinces, **100% of alerts verified on all seven days** | Up, small-moderate |
| **The alert net kept pace with a rising epidemic** | Alerts 5,172+4,553+5,649+5,665+5,949+5,362+4,150 = **36,500** (5,172+4,553 = 9,725; +5,649 = 15,374; +5,665 = 21,039; +5,949 = 26,988; +5,362 = 32,350; +4,150 = 36,500) ⇒ **5,214.3/day** against 5,040.0 (**+3.5%**) while cases/day rose 4.7%. Alerts per new confirmed case 36,500/435 = **83.9** against 30,240/356 = 84.9 | Neutral-to-up, small |
| **Geographic contraction continued** | On **25 December only two provinces** notified any confirmed case (Ituri 14, North Kivu 41 — 100% of the day's cases); **four provinces at 42 days** without a confirmed case; Ituri + North Kivu **94.49%** cumulative | Up, small — fewer places to miss cases, but these are low-burden areas |
| **The model anchor was refreshed and moved up** | epiforecasts re-run to an 18 December cut; implied centre 0.4743 → **0.4903** | Up (level input), moderate |

**Signals pointing DOWN (worse ascertainment).**

| Signal | Arithmetic / value at or near the anchor | Direction, magnitude |
|---|---|---|
| **NEW, AND THE STRONGEST DIRECT EVIDENCE YET OF NEVER-CAPTURED CASES: the Kisanga island detection failure** | Kisangani (Tshopo): **more than 30 community deaths since late November 2026**, with Ebola confirmed on the island only on **26 December**; the Tshopo governor reports residents had been reporting **four to five community deaths a day in the preceding week**; response teams "met fierce opposition" when they tried to enter; the provincial health minister names contact follow-up as the major problem because teams "had not previously been accepted". A cluster that ran roughly a month undetected | **Down, strong** — but note Tshopo carries only ~115 of the deck's 12,000 observed cases, so its *national* weight is ~0.8% even if its local reporting rate is very low |
| **The investigation shortfall deepened sharply again** | Validated 447+291+493+462+517+585+291 = **3,086** (447+291 = 738; +493 = 1,231; +462 = 1,693; +517 = 2,210; +585 = 2,795; +291 = 3,086). Investigated 356+249+358+393+394+403+231 = **2,384** (356+249 = 605; +358 = 963; +393 = 1,356; +394 = 1,750; +403 = 2,153; +231 = 2,384). Ratio **2,384 / 3,086 = 77.25%** (3,086 × 0.7725 = 2,383.9) against **82.99%** last week ⇒ **702 validated suspected cases not investigated in seven days, 100.3/day against 83.8/day**. Daily: 79.6%, 85.6%, 72.6%, 85.1%, 76.2%, 68.9%, 79.4%. **Cumulative since 9 December: 335 + 503 + 702 = 1,540** | **Down, strong** |
| **Transfer of validated suspects fell on both denominators** | Transferred 252+135+221+259+232+238+124 = **1,461** (252+135 = 387; +221 = 608; +259 = 867; +232 = 1,099; +238 = 1,337; +124 = 1,461). Against validated 3,086 ⇒ **47.34%** (3,086 × 0.4734 = 1,460.9) against 52.93%; against the 2,384 investigated ⇒ **61.28%** (2,384 × 0.6128 = 1,461.0) against 63.78% | **Down, moderate** |
| **The validation rate tightened further while alerts rose** | Validated 3,086 of 36,500 alerts = **8.46%** against 9.78% — the net widened but caught proportionally fewer suspects | Down, small-moderate |
| **NEW: the surveillance and screening pillar is losing staff to pay arrears, starting at the anchor** | Radio Okapi, 28 December: **entry and exit health checkpoints around Beni and Oicha abandoned from about 25 December** because surveillance agents have not been paid, travellers passing without temperature checks, named abandoned posts Mavivi, Oicha, Katsana; ACP, 26 December: the **Oicha epidemiological-surveillance pillar gave a 72-hour strike ultimatum** over six months of arrears; Radio Okapi, 28 December: **Biena (Lubero) response agents decided to strike** over eight months of arrears; the 21 December national pay commitment was **not implemented within a week** | **Down, strong** — mostly prospective, but the arrears accrued across the window |
| **Deaths accelerated relative to cases** | Deaths added per case added **56.74% → 61.15%** (435 × 0.6115 = 266.0), reversing two weeks of the opposite | **Down, moderate** |
| **Listing depth fell again** | Mean contacts under follow-up over the six comparable days 167,890 / 6 = **27,981.7** against cumulative cases at mid-window (22 Dec, 13,828) ⇒ **2.024 per case** (13,828 × 2.0236 = 27,982.4), against 2.183 last week (**−7.3%**) and against WHO's own note of 13 per case | **Down, moderate** |
| **The contact base broke scope repeatedly inside the window** | 23 → 24 Dec the base fell 31,038 → 26,150 (**−15.7%**) with Ituri's listed contacts down **36.9%** (11,453 → 7,228); on **25 December North Kivu transmitted no follow-up data at all**; on 26 December Haut-Uélé dropped out; **Rungu (Haut-Uélé) fell to 31.3% on 25 December with 110 contacts never seen on the third day of follow-up**, INSP naming armed exactions and displacement | **Down, moderate** |
| **Insecurity, quantified for the first time as a count** | **WHO had recorded 138 attacks on health facilities and personnel as of 18 December**; CODECO attacked **Drodro on 18 and 22 December**, after which **seven humanitarian organisations suspended activities**; a further **arson attack on a Beni medical centre on 26 December** (seven arrests), eleven days after the MSF-centre petrol-bombings | **Down, strong** |
| **Holiday-period behaviour** | Radio Okapi (27 Dec) observes barrier measures loosened in Bunia 25–27 December; chief medical officers in Nia-Nia and Butembo warn that **self-medication over the holidays may mask symptoms** (paracetamol for fever); three suspected cases **escaped** from the Sotexki hospital centre, Kisangani (19 Dec) | Down, small-moderate (observational, not measured) |
| **Case-origin measure unchanged at its worst recorded value** | Africa CDC (3 Dec): **only 11% of newly detected cases came from known contact lists**, i.e. **89% outside**; WHO's 25 November risk assessment ">80% not on contact lists". Not refreshed — no new information, no improvement | Down (level, not change) |
| **The deck's own sub-national picture is far worse where the caseload now is** | Nord-Kivu detection **25% (23–27%)**, Nord-Kivu (Butembo and rest) **20% (18–23%)** — and Nord-Kivu's share of the national caseload rose 30.25% → **31.42%**, with epiforecasts recording Nord-Kivu **overtaking Ituri in weekly confirmed cases** | **Down (level, now in the base)** |
| **Standing care-seeking evidence** | IRC Beni household survey (fieldwork 18–26 November): **44.7% delayed or avoided care**, **only 14.4% would call the alert number**, 51.5% self-present without calling, **85% say mistrust would keep them from seeking care**; MSF (22 Dec) says health promotion around Butembo is underfunded and its **community relays — the people who refer symptomatic residents to care — are unpaid** | **Down, moderate** |
| **Unverified adverse mortality claim** | Beni teachers' union SYECO (26 Dec): **more than 125 pupils and about ten teachers** have died of Ebola; differently scoped from the earlier citizen-movement claim of nearly 200 deaths in 14 days. Unverified; used only as a directional flag, with no numerical weight | Down, very small |
| **Independent weekly verification lapsed further** | No WHO external situation report after **number 27 (data as of 15 November)**; the gap to the anchor widened **33 days → 40 days**, and the Member State deck did **not** refresh this round either | Down, small (model risk, not ascertainment) |
| **Analysis-base defects persist** | Suspected-case counter frozen at **270 since 4 August**, suspected-death counter at **91 since 11 July**; 7–8 October cells blank; **a four-unit CSV/narrative death discrepancy on 24 December** | Down (documentation / comparability) |

**Signals the permitted evidence does not let me assess.** No serosurvey of the affected population
exists anywhere in the repo for this outbreak, so "true cases" means *true symptomatic infections
meeting the case definition*, not true infections. No capture–recapture or line-list-completeness study
for the 2026 outbreak exists in the repo. The Reuters excess-mortality work is a **death** measurement
and was not extended this week; it gives no case-ascertainment figure. **No in-repo source states how
many of the 30+ Kisanga deaths were ever laboratory-confirmed**, nor how many cases the Beni/Oicha
checkpoint abandonment, the Drodro suspensions, the Mambasa attacks or Tshopo's backlog cost the count.
The frozen suspected-case counters mean the "suspected never tested" channel still cannot be sized from
the *series*; it is visible only through the cascade's investigation shortfall and the Kabondo and
Tshopo isolation failures. The IRC survey measures stated intentions in one city, not realised
ascertainment.

**Chosen distribution — DRC cases `reporting_rate`:** median **0.357**, 50% CI **[0.303, 0.418]**,
90% CI **[0.240, 0.525]** → factor median **2.80×**, 90% **1.90×–4.17×**.

*Construction, by hand.*

* **Base — three-way weighted blend.**
  0.37 × 0.34 + 0.22 × 0.4903 + 0.41 × 0.333
  = 0.125800 + 0.107866 + 0.136530 = **0.370196**.
  (0.37 × 0.34 = 0.1258; 0.22 × 0.4903 = 0.107866; 0.41 × 0.333 = 0.13653;
  0.1258 + 0.107866 = 0.233666; + 0.13653 = 0.370196.) Weights sum to 1.00 ✓.
  Last week's base was 0.40 × 0.34 + 0.22 × 0.4743 + 0.38 × 0.333 = **0.366886**. The movement is
  **+0.0033**. Decomposing: holding last week's weights and changing only the epiforecasts value gives
  0.40 × 0.34 + 0.22 × 0.4903 + 0.38 × 0.333 = 0.136 + 0.107866 + 0.126540 = **0.370406**, i.e. the
  **value revision alone is +0.00352**; the reweighting (deck 0.40 → 0.37, consensus 0.38 → 0.41) is
  **−0.00021**, essentially nil — because 0.34 and 0.333 are only 0.007 apart, so moving weight between
  them barely moves anything.
* **Detection-side field term — two components, stated separately.**
  * **Carry-forward of the 3–18 December score (−0.006), discounted for partial absorption.** That term
    was scored last round over the window since the WHO deck's 2 December data cut. The deck did
    **not** refresh, so for the deck (0.37) and the stale consensus (0.41) the 3–18 December evidence
    is still outside the base. But **epiforecasts (0.22) now has an 18 December cut**, so for that
    weight the 3–18 December field evidence is already inside the base. Carry forward
    **−0.006 × (1 − 0.22) = −0.00468 ⇒ −0.005**.
  * **New score for 19–25 December: −0.008.** No component's data cut reaches 25 December, so this
    applies to the full weight. The adverse side contains: the investigation shortfall deepening again
    (82.99% → **77.25%**, 702 validated suspects uninvestigated in seven days, 1,540 since 9 December);
    transfers falling on **both** denominators (52.93% → 47.34%; 63.78% → 61.28%); the validation rate
    tightening (9.78% → 8.46%); **the Kisanga island cluster, >30 community deaths over roughly a month
    before confirmation**; the surveillance/screening pillar abandoning the Beni and Oicha checkpoints
    from ~25 December over pay arrears, with two further surveillance strikes announced; deaths
    accelerating relative to cases (56.74% → 61.15%); listing depth down a further 7.3%; the contact
    base breaking scope on three of seven days; **138 recorded attacks on health care** and the Drodro
    suspensions. The favourable side contains: **national follow-up of listed contacts up 75.62% →
    79.35%**, 100% verification on every day, the alert net keeping pace, and continued geographic
    contraction. I score it at −0.008 — slightly heavier than the −0.006 scored over the previous
    six-day window — because the cascade deteriorated on three separate measures at once and because
    Kisanga is a *demonstrated* month-long detection failure rather than an inferred one. I keep it
    small because (i) part of the investigation shortfall may be same-day pending (delay, which belongs
    to the other task) rather than permanent non-investigation, (ii) the 24–25 December dip is partly a
    holiday artefact, (iii) Tshopo carries under 1% of the national caseload, and (iv) contact follow-up
    genuinely improved.
  * **Total field term = −0.005 − 0.008 = −0.013.**
* **Result.** 0.370196 − 0.013 = **0.357196 ⇒ 0.357** (factor 1/0.357 = 2.80112 ⇒ **2.80×**).

The median therefore moves **down by 0.004**, of which **+0.0033** is the base (entirely the model's
upward revision) and **−0.007** is the heavier field term. The two nearly cancel, which is the right
description of a week in which the only refreshed level anchor moved up while every cascade measure
moved down.

*Three independent cross-checks on the chosen median.*
1. **The deck's own provinces, applied to the current caseload.** 8,830 / 0.48 = **18,395.8**
   (0.48 × 18,396 = 8,830.1); 4,399 / 0.25 = **17,596.0**; 618 / 0.62 = **996.8**; the 154 cases in all
   other provinces (14,001 − 8,830 − 4,399 − 618 = 154) at Tshopo's 0.43 = **358.1**. Total true cases
   18,395.8 + 17,596.0 + 996.8 + 358.1 = **37,346.7**; 14,001 / 37,346.7 = **0.3749**
   (37,346.7 × 0.3749 = 14,001.3 ✓). So the deck's *provincial* fits aggregate to ≈0.375, above its
   *national* fit of 0.34. My 0.357 sits between the two — deliberately.
2. **A reader who rejected the deck entirely** and put its weight on the stale consensus would sit at
   0.78 × 0.333 + 0.22 × 0.4903 − 0.013 = 0.259740 + 0.107866 − 0.013 = **0.354606** (2.82×), within
   0.003 of my median — because the deck and the consensus have converged.
3. **A reader who took the deck's alternative single fit (0.40)** would sit at
   0.37 × 0.40 + 0.22 × 0.4903 + 0.41 × 0.333 − 0.013 = 0.148 + 0.107866 + 0.136530 − 0.013 =
   **0.379396** (2.64×), which lands at about the **hi20** of the ladder below.

*Intervals.* The 50% interval **[0.303, 0.418]** spans from below the WHO deck's headline (0.34, which
lands at about the 29th percentile) to just below the epiforecasts centre (0.4903, at about the 88th).
The **90% interval is [0.240, 0.525]**, absolute width **0.285** against 0.275 last week and relative
width **0.285 / 0.357 = 0.798** against 0.762 — **deliberately a little wider**. Four traceable reasons
for widening: (i) **the WHO deck did not refresh** and is now 23 days behind the anchor, so half of last
round's stated reason for narrowing ("both level anchors were refreshed") has expired; (ii) **the model
moved 0.016 in one week with no change of method**, on top of the deck's 12-point move a month ago —
both anchors have now demonstrated instability; (iii) the model's **DRC onsets fit now fails
convergence (R-hat 1.18, 227 divergences)** and its joint-fit bulk ESS fell 99 → 66, in precisely the
stream that drives case ascertainment; (iv) **Kisanga demonstrates that month-long undetected clusters
exist**, which fattens the lower tail. Three traceable reasons it does not widen further: (i) the deck
(0.34) and the consensus (0.333) remain in close agreement, so 0.78 of the weight is internally
coherent; (ii) the series reconciles **exactly** with the narrative on cases over all seven days and is
corroborated externally by AP on 26 and 27 December; (iii) national contact follow-up genuinely
improved. The lower tail reaches **0.240 (4.17×)**, keeping the WHO 4× reading (0.250) comfortably
inside the 5th percentile and leaving room for the possibility that Nord-Kivu's 25% and Butembo's 20%
are more representative nationally than the deck's national fit — a live possibility now that Nord-Kivu
has overtaken Ituri in weekly cases. The upper tail reaches **0.525 (1.90×)**, just below the
epiforecasts 30% upper (0.5326, which sits at about the 96th percentile); it stops well short of the
model's 90% upper (0.678) because that figure is for infections and no field measure supports it.

*Distribution shape, so the ladder is reproducible.* A two-sided lognormal about the median 0.357 with
left scale σ_L = ln(0.357/0.240)/1.6449 = 0.397097/1.6449 = **0.241411** and right scale
σ_R = ln(0.525/0.357)/1.6449 = 0.385662/1.6449 = **0.234459**, evaluated at the standard normal
quantiles z = 0.1257, 0.2533, 0.3853, 0.5244, 0.6745, 0.8416, 1.0364, 1.2816, 1.6449. Worked examples:
lo50 = 0.357 × exp(−0.6745 × 0.241411) = 0.357 × exp(−0.162832) = 0.357 × 0.849733 = **0.303**;
hi50 = 0.357 × exp(0.6745 × 0.234459) = 0.357 × exp(0.158143) = 0.357 × 1.171334 = **0.418**;
hi80 = 0.357 × exp(1.2816 × 0.234459) = 0.357 × exp(0.300483) = 0.357 × 1.350510 = **0.482**;
lo90 = 0.357 × exp(−1.6449 × 0.241411) = 0.357 × exp(−0.397097) = 0.357 × 0.672269 = **0.240** ✓;
hi90 = 0.357 × exp(1.6449 × 0.234459) = 0.357 × exp(0.385662) = 0.357 × 1.470589 = **0.525** ✓.

**Implied true cumulative cases (context only):** 14,001 / 0.357 = **≈39,220**
(0.357 × 39,218 = 14,000.8); 50%: 33,500–46,210 (0.418 × 33,495 = 14,000.9;
0.303 × 46,209 = 14,001.3); 90%: 26,670–58,340 (0.525 × 26,669 = 14,001.2;
0.240 × 58,338 = 14,001.1). For context, the epiforecasts dev build's own 30% CrI for infections is
25,469–30,280 and its 90% is 19,996–39,907 on an 18 December cut, so my median still sits above its 30%
upper — the consequence of weighting the deck's 34% and the institutional 3× consensus at 0.78
combined. The deck's own national implication is 14,001 / 0.34 = **≈41,180**, above my median.

---

## 5. DRC — deaths

| Signal | Arithmetic / value | Direction, magnitude |
|---|---|---|
| **Community-death share steadied at a high level** | INSP daily community/total confirmed deaths, 19–25 Dec: 28/43, 26/36, 24/38, 26/38, 12/19, 28/43, 25/45 ⇒ **169 / 262 = 64.50%** (262 × 0.645 = 168.99), against **64.68%** last week. Thirteen-day (13–25 Dec): (130+169)/(201+262) = **299 / 463 = 64.58%** (463 × 0.6458 = 298.9). The **WHO DG's "six in ten"** stands and **MSF (22 Dec) says "nearly two-thirds" for the Butembo area** | **Adverse on level, but now STABLE** — after 63.2%, 59.0%, 64.7% the one-week value has settled at 64.5%, removing one of last round's main sources of width |
| **Death alerting fell relative to deaths, while deaths rose** | National death alerts 126+114+145+144+182+193+134 = **1,038** (126+114 = 240; +145 = 385; +144 = 529; +182 = 711; +193 = 904; +134 = 1,038) ⇒ **148.3/day** against 149.0 (**−0.5%**), while confirmed deaths/day rose **12.9%**. Death alerts per confirmed death **1,038 / 262 = 3.962** against **4.448** (**−10.9%**). Death-alert share of all alerts **1,038 / 36,500 = 2.84%** against 2.96% | **Mixed, leaning down** — see the convention note below |
| **Post-mortem swab coverage of alerted deaths fell** | **Ituri (all 7 days):** alerts 73+76+53+81+62+66+51 = **462** (73+76 = 149; +53 = 202; +81 = 283; +62 = 345; +66 = 411; +51 = 462), swabs 62+61+42+58+43+49+42 = **357** (62+61 = 123; +42 = 165; +58 = 223; +43 = 266; +49 = 315; +42 = 357) ⇒ **77.27%** (462 × 0.7727 = 357.0), against 84.21%. **Nord-Kivu (5 of 7 days with a clean received-alert and swab pair — 19, 20, 21, 23, 25 Dec):** alerts 74+76+109+96+78 = **433**, swabs 65+63+88+88+73 = **377** ⇒ **87.07%** (433 × 0.8707 = 377.0), against 89.80%. **Combined: 734 of 895 = 82.01%** (895 × 0.8201 = 734.0), against **86.27%** ⇒ ratio **×0.9506** | **Down, moderate-strong** |
| **Named, countable failures of the swab chain rose sharply in Ituri** | Ituri swab failures **9 (19 Dec), 8 (20), 7 (21), 15 (22), 6 (23), 7 (24), 6 (25) = 58 in seven days (8.3/day)**, against 32 in six days (5.3/day) last week; North Kivu 2 (19 Dec), 6 (21), 5 (22), 4 (25), with **four bodies left unsecured at Musienene on 22 December** | **Down, moderate** — permanent-loss channels, individually small but recurring every single day |
| **Burial realisation rose, but mostly by clearing backlog** | Ituri burials/alerts: (57+56+34+59+49+46+36)/462 = **337 / 462 = 72.94%** (462 × 0.7294 = 337.0), **down** from 80.78%. Nord-Kivu (same 5 days): (77+74+89+140+65)/433 = **445 / 433 = 102.77%**, i.e. above 100% because carried-over alerts were being worked off. **Combined 782 / 895 = 87.37%** (895 × 0.8737 = 782.0), against **82.13%** | Mixed — the headline rise is backlog clearance in North Kivu, against a genuine **fall** in Ituri |
| **NEW: Tshopo's death chain produced almost nothing all week, and the Kisanga cluster is the realised consequence** | **19 Dec: 54 safe-burial alerts (62 to process with carry-over), 14 failures, 48 postponements, and NO post-mortem swab taken at all** because of the inaccessibility of the bodies and the refusal of the families. **20 Dec: 3 alerts, no burial, no swab. 23 Dec: 16 alerts, no burial, no body swabbed, 15 postponed. 24 Dec: 16 alerts plus 72 carried over, 1 burial, 2 swabs, 18 failures, 69 postponed. 26 Dec: 10 alerts plus 80 carried over, no burial, no swab, 17 failures, 73 postponed.** And on **26 December Ebola was confirmed on Kisanga island after more than 30 community deaths since late November**, with residents reporting 4–5 community deaths a day in the preceding week | **Down, strong** — a measured, month-long failure of the post-mortem detection chain in a province whose official cumulative toll is tiny |
| **NEW: the burial pillar was physically stopped twice in Mambasa (Ituri)** | **Teturi, 18 December**: a burial was attacked, six health workers wounded, a private clinic ransacked and two vehicles destroyed, after which the team of a nearby public health centre **stopped its Ebola response work**. **Lwemba, 25 December (the anchor day)**: two safe-and-dignified-burial agents **seriously injured** while taking charge of a body, after residents opposed the intervention | **Down, moderate-strong** |
| **North Kivu's postponement backlog persists near 100 a day** | Alerts postponed to the following day: **101 (19 Dec), 98 (22 Dec, of which 80 at Beni, 82%), 46 (23 Dec), 77 (25 Dec), 76 (26 Dec)**. The received-alert denominator therefore understates the real workload, and the backlog is not clearing | Down, moderate |
| **Post-mortem positivity enrichment WIDENED** | North Kivu, days with both figures: **20 Dec deaths 32% (20 of 63) against new samples from the living 28% (31 of 112)**; **21 Dec deaths 31% (19 of 61) against 18% (20 of 112)**; **25 Dec deaths 30% (17 of 57) against 13% (23 of 178)**. Enrichment ratios **1.147, 1.744, 2.308**, mean ≈**1.73**, against ≈1.45 last week | **Down, moderate-strong** — each unswabbed community death is now an even more disproportionately likely missed confirmed death |
| **The only new direct inside/outside measurement** | INSP, North Kivu, **21 December**: of 109 death alerts received, **44 deaths occurred in the community (40.4% of the alerts)**, implying ~59.6% from health facilities and treatment centres combined. It does **not** separate ordinary health facilities from designated treatment or transit centres, so it cannot refresh the 10.73% figure directly; it does confirm that the majority of *alerted* deaths come from facilities — a compartment the two-compartment funnel cannot represent | Down, moderate (structural) |
| **Independent external measurement of death under-ascertainment, unchanged** | **Reuters satellite grave-count (23 Nov):** Bunia excess deaths **>1,000 in early November, over 50% above the official Bunia Ebola toll of 707** ⇒ if *all* excess were Ebola, Bunia's death reporting rate would be **≈0.707 or lower**, higher to the extent part of the excess is indirect. **Mongbwalu: largest cemetery alone 25% above the official >350 toll (≈437), plus several hundred further graves across seven other cemeteries** ⇒ a Mongbwalu reporting rate of roughly **0.35–0.47**. Not refreshed this week | **Mixed, strong** — anchors the distribution rather than shifting it |
| **Standing structural evidence, unchanged** | National *suspected deaths* frozen at **91 since 11 July**; the **Mongbwalu / CECA-20 record review** found **45 community deaths (26 + 19) never notified at all**; the **Bankoko (Bunia)** cluster of 26 deaths explicitly not confirmed; Butembo's night-time clandestine burials; Reuters' field reporting that many patients were buried without ever being tested; the Mandima chief medical officer's **511 deaths** with **more than 300 (58.7%) in the community**; the IRC-cited **WHO figure that 86% of North Kivu Ebola deaths occur in communities**; WHO's July finding that **92.3%** of 430 investigated confirmed deaths occurred in the community or before admission; the external claim that **~90% of deaths now receive safe burials** (no denominator, no as-of date); **MSF (22 Dec) says the community relays who refer symptomatic residents are unpaid** | Down (net), unchanged |
| **CFR structure (§3)** | r_D / r_C ≈ **1.305** (0.98–1.68); WHO's own IHR EC assessment treats deaths as the **more reliably ascertained** stream | Deaths better ascertained than cases, moderately |

**Bottom-up funnel, recalibrated to the observed 64.50% community share.** Let s = true share of deaths
occurring outside designated treatment/transit centres, c = capture there, capture inside = 0.95. Then
r_D = s·c + 0.95(1−s), and the *observed* share outside, s·c / r_D, must equal **0.6450**.

*Last week's implied parameters, re-derived from last week's chosen point* (r_D = 0.458, observed share
0.6468):
s·c = 0.6468 × 0.458 = **0.2962344**; 0.95(1−s) = 0.3532 × 0.458 = **0.1617656**
⇒ 1−s = 0.1617656 / 0.95 = 0.1702796 ⇒ **s = 0.8297204**, **c = 0.2962344 / 0.8297204 = 0.35703**
(check 0.8297204 × 0.35703 = 0.296234; 0.296234 + 0.161766 = 0.458000 ✓).

*Capture-change conventions this week.* The two legs of community capture, c = P(alerted) ×
P(swabbed | alerted), moved in the **same** direction for the first time in several weeks, both down:
swab coverage **×0.9506**; alerting down. **Neither alerting basis is clean**: confirmed deaths/day rose
12.9%, so the *alerts-per-confirmed-death* basis (×0.8907) has as its denominator the very quantity
being corrected and over-penalises if the rise in confirmed deaths is itself better death ascertainment,
while the *alerts-per-day* basis (×0.9953) ignores that the workload rose. I therefore take the
**geometric mean, ×0.9416** (√(0.9953 × 0.8907) = √0.886513 = 0.94155), the same convention as last
round, and state it here rather than burying it. Three branches:

* **×0.8951** — both legs: swab ×0.9506 × alerting ×0.9416 = 0.895085. The branch I would defend as
  closest to the truth.
* **×0.9506** — measured swab coverage only (second leg).
* **×1.00** — flat, the midpoint convention, carried for continuity with every previous round.

Branches. From s·c / [0.95(1−s)] = 0.6450 / 0.3550 = **1.8169014** (0.3550 × 1.8169014 = 0.645000 ✓)
⇒ s·c = 0.95 × 1.8169014 (1−s) = **1.7260563 (1−s)**, so s = 1.7260563 / (c + 1.7260563):

* **(b) c × 0.895085 = 0.3195722:** s = 1.7260563 / 2.0456285 = **0.843778**;
  r_D = 0.3195722 × 0.843778 + 0.95 × 0.156222 = 0.2696480 + 0.1484109 = **0.4181**
  (check 0.2696480 / 0.4180589 = 0.6450 ✓).
* **(d) c × 1.00 = 0.35703:** s = 1.7260563 / 2.0830863 = **0.8286053**;
  r_D = 0.35703 × 0.8286053 + 0.95 × 0.1713947 = 0.2958370 + 0.1628250 = **0.4587**
  (check 0.2958370 / 0.4586619 = 0.6450 ✓).
* **(c) c × 0.9506 = 0.3393927:** s = 1.7260563 / 2.0654490 = **0.8356809**;
  r_D = 0.3393927 × 0.8356809 + 0.95 × 0.1643191 = 0.2836240 + 0.1561032 = **0.4397**
  (check 0.2836240 / 0.4397272 = 0.6450 ✓).

**Combining the branches by convention, equal weight:**

| Convention | Branch | r_D |
|---|---|---|
| Both legs (swab ×0.9506 × alerting ×0.9416) | (b) | **0.4181** |
| Flat capture (×1.00) | (d) | **0.4587** |
| Measured swab coverage only (×0.9506) | (c) | **0.4397** |

→ (0.4180589 + 0.4586619 + 0.4397272)/3 = 1.3164480/3 = **0.4388**.
All branches imply **s ≈ 0.829–0.844** and **c ≈ 0.320–0.359** — community-leg capture of about a third,
consistent with combined all-alert swab coverage of 82% times a materially incomplete *alerting* of
community deaths, and with the WHO-cited **86%** latent North Kivu community share and WHO's July
**92.3%**.

**Honest note on the funnel's construction, with this round's decomposition.** The funnel is
*recursively calibrated*: s and c are re-derived each week from the previous week's chosen r_D, so part
of its movement is inheritance rather than information. The funnel fell **0.4661 → 0.4388 (−0.0273)**.
Decomposing by hand, on the flat branch:
* **Inheritance ≈ +0.0027, i.e. essentially nil.** Running the flat branch at this week's share but
  with *last* week's inherited c (0.35446) gives s = 1.7260563/2.0805163 = 0.8296288,
  r_D = 0.2940702 + 0.1618526 = **0.4559229**, against **0.4586619** with the new inherited c (0.35703).
  **This is the smallest inheritance term in the series** — last week's was −0.0172 — because last
  week's chosen point sat only 0.0081 below last week's funnel and the observed share barely moved.
* **Observed-share effect ≈ +0.0007, also essentially nil.** Running the flat branch with this week's c
  but *last* week's share 0.6468 reproduces last week's chosen point exactly, **0.4580009**, against
  0.4586619.
* **Capture measurement ≈ −0.0198**, the mean of the three branches' deviation from the flat value
  (0.4388160 − 0.4586619).
* Check: flat-branch change +0.0034 (0.455262 → 0.458662) + branch-spread change −0.0307
  (+0.010865 → −0.019846) = **−0.0273** ✓, matching 0.4661 → 0.4388.

So **this round's funnel fall is almost entirely a measured deterioration of the capture legs**, not
inheritance and not the community share. That is a cleaner, more informative round than last week's, and
it is why I do not net off an inheritance offset against the community-leg adjustment below.

**Chosen distribution — DRC deaths `reporting_rate`:** median **0.440**, 50% CI **[0.368, 0.516]**,
90% CI **[0.285, 0.650]** → factor median **2.27×**, 90% **1.54×–3.51×**.

*Construction, by hand.* Two constructions, equally weighted, as in previous rounds:

* **CFR link:** r_D = (φ_r / φ_t) × r_C = 1.305 × 0.357 = **0.4659** (1.305 × 0.357 = 0.465885).
* **Funnel, convention-weighted:** **0.4388**.
* **Equal blend:** (0.465885 + 0.438816)/2 = 0.904701/2 = **0.4523505**.
* **Community-leg adjustment, −0.012 (restored from −0.010, and why).** The *structural reason* is
  unchanged: the funnel's inside-capture leg assumes near-complete capture over 1 − s ≈ **16–17%** of
  deaths, while the only direct measurements in the repo put **12.5%** (North Kivu, 5 December) and
  **10.73%** (North Kivu, 15–17 December) of managed deaths inside designated centres, with the
  majority in ordinary health establishments — a compartment the two-compartment funnel cannot
  represent and where capture is certainly below 0.95; this week's North Kivu split (21 December,
  44 of 109 death alerts, 40.4%, from the community) is consistent with that but does not separate
  facilities from centres. On top of that, the field evidence **strengthened sharply**: Tshopo took
  **zero post-mortem swabs on three of the seven days** and its backlog grew to 80+ alerts carried over;
  the **Kisanga island cluster (30+ community deaths over roughly a month)** is the realised consequence
  of exactly that failure; the **burial pillar was physically attacked twice in Mambasa**, once on the
  anchor day itself; North Kivu's postponement backlog sits near 100 a day; and **post-mortem positivity
  enrichment widened from ≈1.45 to ≈1.73**. Against that: the Reuters Bunia bound (≲0.707) and the
  external ~90% safe-burial claim stand, combined burial realisation rose (though mostly by backlog
  clearance), and death alerts per day were flat.
  **Why −0.012 rather than the full −0.018 the structural case would support.** Two reasons, both
  arithmetic: (i) **the funnel has already absorbed a −0.0198 measured-capture penalty this round**
  (decomposition above), so applying the full structural adjustment on top would partly double-count
  the same deterioration; (ii) **the coherence strain points the other way** (below). Last week's
  −0.010 was set low because inheritance had absorbed −0.0172 of adjustment; this week inheritance is
  +0.0027, so the offset disappears and the adjustment is restored part of the way.
* **Result.** 0.4523505 − 0.012 = **0.4403505 ⇒ 0.440** (factor 1/0.440 = 2.27273 ⇒ **2.27×**).

The chosen median implies r_D / r_C = 0.440 / 0.357 = **1.23249** (0.357 × 1.23249 = 0.440000), i.e. an
implied φ_t of 0.5285 / 1.23249 = **0.4288** (1.23249 × 0.4288 = 0.528492 ≈ 0.5285 ✓). That sits
**above** the pooled meta-analytic CI upper (0.402) by 2.7 points and above the best-ascertained-zone
eventual reference (0.4039) by 2.5 points, but comfortably inside the DRC-2012 band (0.34–0.58) and
inside the epiforecasts posterior CFR 90% interval (0.40–0.62), just below its 30% interval (0.49–0.54).
**This remains the round's chief coherence strain, and for the first time in six weeks it WIDENED
rather than eased** — 0.4489, 0.4320, 0.4261, 0.4198, 0.4146, **0.4288**. The cause is mechanical: the
funnel fell 0.027 on measured capture deterioration while the case side fell only 0.004, which compresses
the death/case ratio and raises the implied true CFR. Direction of the residual strain: if the pooled
meta-analytic CFR is the better guide to φ_t, the chosen pair under-states deaths' relative ascertainment
and the death median would belong nearer **0.466** (the CFR-link value), which sits between hi20 and
hi30 below. I report this rather than tuning it away, because the week's death-side measurements are
real and the adjustment is already held below its structural case.

*Three sanity checks against external measurements.*
1. **Reuters.** Bunia implies ≲0.707 and Mongbwalu ≈0.35–0.47. Bunia carries 870 of the 7,066 confirmed
   deaths (**12.31%**) and is the best-covered zone. A crude two-group mix — 40% of true deaths in
   Bunia-like settings at 0.70 and 60% in periphery-like settings at 0.42 — gives
   0.40 × 0.70 + 0.60 × 0.42 = 0.280 + 0.252 = **0.532**; a 30/70 mix gives
   0.30 × 0.70 + 0.70 × 0.40 = 0.210 + 0.280 = **0.490**. With the periphery set at 0.35 instead — which
   **Kisanga and Tshopo's zero-swab days support** — the 30/70 mix gives 0.210 + 0.245 = **0.455**. My
   0.440 sits just below all three, the conservative side, consistent with Reuters' own statement that
   its Bunia estimate is conservative.
2. **The WHO deck, applied through the CFR link province by province** (rough, using a flat provincial
   φ_t of 0.40 and each province's own censoring-adjusted CFR of roughly 0.50 in Ituri and 0.60 in
   Nord-Kivu): Ituri r_D ≈ 1.25 × 0.48 = 0.60; Nord-Kivu r_D ≈ 1.50 × 0.25 = 0.375; others ≈ 0.50.
   National r_D = 7,066 / (4,235/0.60 + 2,526/0.375 + 305/0.50)
   = 7,066 / (7,058.3 + 6,736.0 + 610.0) = 7,066 / 14,404.3 = **0.4905**. Above my median, at about the
   **hi50** of the ladder below. A crude check (flat φ_t, reported-death provincial split), not used to
   move the median, but the second check this round pointing upward.
3. **The adverse three-compartment variant.** If the North Kivu alert split is read literally — true
   share inside designated centres = 10.73%, everything else (home *and* ordinary health
   establishments) in the low-capture leg — then r_D = 0.95 × 0.1073 / (1 − 0.6450) = 0.101935 / 0.3550
   = **0.2871**, with c = 0.6450 × 0.2871 / 0.8927 = **0.207**. I still judge this **too harsh**, because
   deaths in ordinary health establishments are far more likely to be alerted and swabbed than deaths at
   home. **Change from last week:** it is now placed essentially **at** the 5th percentile (0.285)
   rather than just outside it, because Kisanga and Tshopo's three zero-swab days make the harsh reading
   materially more credible than it was.

*Intervals.* 90% width **0.365** in absolute terms (0.650 − 0.285), relative width
0.365 / 0.440 = **0.830**, against **0.808** last week — **deliberately a little wider**. Four traceable
reasons for widening: (i) **the two constructions now differ by 0.027** (CFR link 0.4659 vs funnel
0.4388), against 0.0039 last week — by far the widest divergence in recent rounds, and the coherence
strain widened with it; (ii) **Tshopo produced zero post-mortem swabs on three of the seven days** and
**Kisanga demonstrates 30+ community deaths unconfirmed for a month**, which makes the harsh
three-compartment reading more credible and fattens the lower tail; (iii) **North Kivu's swab coverage
is observable on only 5 of 7 days** and its burial denominator is distorted by backlog clearance (>100%
realisation); (iv) the burial pillar was physically stopped twice in Ituri inside the window. Two
traceable reasons it does not widen more: (i) **the community-death share has steadied** (64.68% →
64.50%, thirteen-day 64.58%), removing last round's single biggest source of width; (ii) **funnel
inheritance was negligible this round (+0.0027)**, so the estimate is far less recursive than last
week's. The 50% interval **[0.368, 0.516]** contains every funnel branch (0.4181–0.4587), the CFR link
(0.4659), the deck-based provincial check (0.4905) and the Reuters 30/70 mix at a 0.35 periphery
(0.455). The lower tail reaches **0.285**, accommodating a world in which Mongbwalu-like
under-ascertainment, the CECA-20 never-notified deaths, Kisanga, the Butembo clandestine burials and the
WHO-cited 86%/92.3% latent community shares are typical of the periphery, and placing the 0.287
three-compartment variant at the 5th percentile. The upper tail reaches **0.650**, below the Reuters
Bunia bound (≈0.707) — a national reporting rate at the level of the best-covered zone was never
plausible — but above the Reuters 40/60 mix (0.532) and the deck-based provincial check (0.4905).

*Distribution shape, so the ladder is reproducible.* A two-sided lognormal about the median 0.440 with
σ_L = ln(0.440/0.285)/1.6449 = 0.434285/1.6449 = **0.264019** and
σ_R = ln(0.650/0.440)/1.6449 = 0.390198/1.6449 = **0.237217**, at the same z-grid. Worked examples:
lo50 = 0.440 × exp(−0.6745 × 0.264019) = 0.440 × exp(−0.178081) = 0.440 × 0.836874 = **0.368**;
hi50 = 0.440 × exp(0.6745 × 0.237217) = 0.440 × exp(0.160004) = 0.440 × 1.173516 = **0.516**;
hi80 = 0.440 × exp(1.2816 × 0.237217) = 0.440 × exp(0.304021) = 0.440 × 1.355297 = **0.596**;
lo90 = 0.440 × exp(−1.6449 × 0.264019) = 0.440 × exp(−0.434285) = 0.440 × 0.647728 = **0.285** ✓;
hi90 = 0.440 × exp(1.6449 × 0.237217) = 0.440 × exp(0.390197) = 0.440 × 1.477270 = **0.650** ✓.

**Implied true cumulative deaths (context only):** 7,066 / 0.440 = **≈16,060**
(0.440 × 16,059 = 7,066.0); 50%: 13,700–19,200 (0.516 × 13,695 = 7,066.6;
0.368 × 19,201 = 7,066.0); 90%: 10,870–24,790 (0.650 × 10,871 = 7,066.2;
0.285 × 24,793 = 7,066.0).

---

## 6. Why the two metrics differ

**Deaths remain better ascertained than cases (r_D 0.440 > r_C 0.357, ratio 1.2325), but the gap
NARROWED this week, from 1.2687 — the reverse of last week.**

* **Mechanism.** Deaths are discrete, visible events that trigger a dedicated pillar: across the two
  epicentre provinces **82.01%** of alerted deaths were swabbed on the days with a usable pair
  (87.07% in Nord-Kivu), **87.37%** of alerted deaths received a safe and dignified burial (though the
  North Kivu component is backlog clearance), and the death-alert stream is where **64.50%** of
  confirmed deaths are found. Mild and moderate survivors, by contrast, never present: at the anchor
  only **3,945 recoveries** against **7,066 deaths** among 14,001 reported cases, with **2,990 cases
  (21.35%)** carrying no recorded outcome. The IRC Beni survey puts a number on the case-side
  mechanism: **only 14.4%** would call the alert line and **44.7%** had delayed or avoided care —
  reluctance that applies far more weakly to a death, which a burial team must handle whether or not the
  family called anyone.
* **Quantified by the elevated apparent CFR.** Crude **50.47%** / censoring-adjusted **52.85%** against
  **37.23%** in Bunia, **38.74%** in Nizi and **39.74%** in Rwampara (un-censored: 38.98%, 40.57%,
  41.61%), and against the labelled **32.8% (25.8–40.2)** pooled, **31.4% / 25.1%**
  under-ascertainment-adjusted and **25–36% / 34–58%** historical benchmarks ⇒ r_D/r_C ≈ **1.305**
  before the funnel pulls the chosen value to **1.2325**.
* **Independently endorsed in direction.** The WHO Secretariat's IHR EC assessment uses mortality
  rather than cases as its growth indicator precisely because of "higher relative ascertainment of
  fatal outcomes".
* **The zone-level cross-check still sits ABOVE my chosen ratio.** The Reuters grave-count implies
  Bunia's *death* reporting rate is at most ~0.707, while the WHO deck puts Greater Bunia's *case*
  detection at **0.46 (0.43–0.49)** — a zone-level ratio of about **0.707 / 0.46 = 1.54**, well above my
  national 1.2325 and above the CFR-link bound of 1.305. Direction of the residual strain: deaths may be
  relatively better ascertained than my chosen pair implies.
* **Why the gap narrowed, 1.2687 → 1.2325.** Both sides fell, the **death** side much further this time.
  The death side fell 0.458 → 0.440 on **measured** capture deterioration — swab coverage 86.27% →
  82.01%, death alerts per confirmed death 4.448 → 3.962, Tshopo taking zero swabs on three of seven
  days, two physical attacks on burial teams, post-mortem positivity enrichment widening to 1.73 — while
  the case side fell only 0.361 → 0.357 because the one refreshed level anchor moved **up** and offset
  most of the cascade deterioration. The narrowing is the sum of two independently justified moves, not
  a modelling choice.
* **Bounded on both sides.** The ratio is held far below the zone-derived crude-to-crude value (1.356)
  and the frontline-worker value (3.18), because those subgroups get earlier and better care, and it is
  bounded below by the epiforecasts posterior CFR, which — by bracketing the observed CFR — would imply
  a ratio of about **0.98–1.08**. The documented late-presentation pathway (the WHO DG attributing the
  six-in-ten community deaths to difficulty finding and treating patients in time; the IRC's 44.7%
  delaying or avoiding care; the Nia-Nia and Butembo warnings about holiday self-medication) is a
  further reason not to push the ratio higher: part of the excess CFR is real mortality caused by
  patients arriving at an irreversible stage, not missed mild cases.

**Joint coherence check.** The implied eventual true CFR at any quantile pair is
φ_r × (r_C / r_D) — the censoring factor cancels. At the medians: 0.5285 × (0.357 / 0.440) =
0.5285 × 0.811364 = **42.88%**. Equivalently, implied true cumulative deaths 16,059 over implied true
cumulative cases 39,218 = 40.95% crude, un-censored 0.409480 / 0.954926 = **42.88%** ✓.
At the 50% bounds: (r_C 0.303, r_D 0.368) → 0.5285 × 0.823370 = **43.52%**;
(0.418, 0.516) → 0.5285 × 0.810078 = **42.81%**. At the joint extremes:
(0.240, 0.285) → 0.5285 × 0.842105 = **44.51%**; (0.525, 0.650) → 0.5285 × 0.807692 = **42.69%**.
Every combination sits in a **42.7–44.5%** eventual band — inside the labelled 34–58% DRC-2012 band,
inside the ~23–66% span of in-repo zone observations, below the epiforecasts posterior CFR 30%-CrI
lower (0.49) and inside its 90% interval (0.40–0.62). The band sits **above** the pooled meta-analytic
CI upper (40.2%) by 2.5–4.3 points, against 0.6–2.8 points last week — the strain widened, and §5
states its direction.

---

## 7. Implied corrected totals (context only — the CSV reports rates and factors)

| Metric | Anchor (25 Dec) | Median true | 50% range | 90% range |
|---|---|---|---|---|
| Confirmed cases | 14,001 | ≈39,220 | 33,500 – 46,210 | 26,670 – 58,340 |
| Confirmed deaths | 7,066 | ≈16,060 | 13,700 – 19,200 | 10,870 – 24,790 |

Arithmetic: 0.357 × 39,218 = 14,000.8; 0.418 × 33,495 = 14,000.9; 0.303 × 46,209 = 14,001.3;
0.525 × 26,669 = 14,001.2; 0.240 × 58,338 = 14,001.1. 0.440 × 16,059 = 7,066.0;
0.516 × 13,695 = 7,066.6; 0.368 × 19,201 = 7,066.0; 0.650 × 10,871 = 7,066.2;
0.285 × 24,793 = 7,066.0.

These are **not** forecasts of future reported counts and belong to no other task's output.

---

## 8. Comparison with the prior forecast, and what changed

The prior in-repo estimate (`forecasts/underreporting/2026-12-22.csv`, anchor 2026-12-18) gave case
`reporting_rate` median **0.361** (90% 0.245–0.520) and death median **0.458** (90% 0.300–0.670).
Underreporting is not directly observable, so there is no outturn to score against; what can be done is
to state what the week's evidence did to each component.

* **The prior's top-listed uncertainty — "one of the level anchors moved 12 points in a month" — was
  joined by a second.** The prior worried that the WHO deck was unstable. This week the *other* anchor
  moved: epiforecasts' implied centre went 0.4743 → **0.4903** in one week with no change of method,
  and its DRC onsets fit now fails convergence (R-hat 1.18, 227 divergences). Both level anchors have
  now demonstrated instability, which is why I widened the case interval rather than narrowing it
  again.
* **The deck did not refresh, so I reversed part of last week's re-weighting.** Last week I raised the
  deck from 0.25 to 0.40 explicitly because it had been refreshed to a 16-day-old cut. It is now a
  23-day-old cut, so I shaved it to **0.37** and moved the 0.03 to the stale consensus (0.38 → **0.41**).
  Because 0.34 and 0.333 are only 0.007 apart, this reweighting moved the base by **−0.0002** — the
  decision is defensible precisely because it is nearly costless.
* **I held epiforecasts at 0.22 rather than raising it**, even though its denominator now matches the
  series exactly at 13,566. The reasons are stated in §4: a 0.016 one-week move, joint-fit bulk ESS
  falling 99 → 66, and a new badly converged onsets fit.
* **The prior's second uncertainty — "the investigation shortfall got bigger" — got bigger again, by a
  third.** 503 uninvestigated validated suspects over six days became **702 over seven** (83.8/day →
  **100.3/day**; 1,540 since 9 December), and this time transfers fell on **both** denominators and the
  validation rate tightened as well. I raised the field score from −0.006 to **−0.008** for the new
  window, while carrying forward 78% of the old −0.006 (the share of weight whose data cut still
  pre-dates it).
* **The prior's biggest death-side worry — the volatility of the community-death share — resolved
  favourably.** Three weeks of 63.2%, 59.0%, 64.7% became **64.50%**, with the thirteen-day value at
  64.58% and MSF independently saying "nearly two-thirds" for Butembo on 22 December. That is a genuine
  narrowing argument, and it is why the death interval widened by only 2.2 points of relative width
  despite much worse field evidence.
* **The prior's funnel was two-fifths inheritance; this one is not.** Inheritance fell from **−0.0172**
  (the largest in the series) to **+0.0027** (the smallest). The funnel's fall this round is almost
  entirely the measured capture legs (−0.0198). As a direct consequence I restored the community-leg
  adjustment from **−0.010 to −0.012**: last week's reduction was explicitly arithmetic (avoiding
  double-counting inheritance), and that reason has gone.
* **A new category of evidence appeared on the death side, and it is the most concrete in the task so
  far.** The **Kisanga island** cluster — 30+ community deaths from late November, confirmed only on
  26 December, in a province whose safe-burial pillar took **zero post-mortem swabs on three of the
  seven anchor days** — is a directly observed, dated instance of deaths that were never captured for a
  month. I used it to move the three-compartment variant from "just outside the 5th percentile" to
  "essentially at it", and as part of the justification for restoring the community-leg adjustment.
* **A new adverse channel opened right at the anchor on the case side.** Beni and Oicha **entry/exit
  screening checkpoints were abandoned from about 25 December** over unpaid bonuses, with two further
  surveillance-pillar strikes announced (Oicha 26 Dec, Biena 27 Dec). This is mostly prospective, so it
  informs the direction of travel more than the present-state median; it is one reason the case lower
  tail reaches 0.240.
* **The gap between the metrics narrowed instead of widening** (1.2687 → 1.2325), and the coherence
  strain widened for the first time in six weeks (implied true CFR 41.46% → 42.88%). Both are
  consequences of the death side falling four times as far as the case side. §5 and §6 state the
  direction of the residual strain rather than tuning it away.
* **The anchor advanced seven days, not six**, so all weekly rates are seven-day rates and are labelled
  as such. The cases stream reconciles **exactly** with the narrative on all seven days (a tighter
  reconciliation than last week); the deaths stream carries a **four-unit** discrepancy on
  24 December.

---

## 9. Main uncertainties

1. **Both level anchors have now demonstrated instability, and only one refreshed.** The WHO deck moved
   12 points in a month and then did not refresh at all; epiforecasts moved 0.016 in a week with no
   change of method and its onsets fit now fails convergence. The case median rests on two quantities
   that are each moving by more than the week's field evidence would justify. The 90% interval widened
   for this reason.
2. **The investigation shortfall is still ambiguous in kind, and it got bigger again.** 702 validated
   suspected cases were not investigated in seven days (100.3/day, against 83.8/day last week; 1,540
   since 9 December). Whether these are permanently lost or merely pending at the report cut-off cannot
   be resolved from the repo. If they are pending, part of my −0.008 field score belongs to the
   late-reporting task; if they are lost, the case median is too high. The 24–25 December readings are
   also partly a holiday artefact.
3. **No serosurvey, capture–recapture or line-list-completeness study exists in the repo** for this
   outbreak, so no direct measure of case ascertainment exists at all; "true cases" here means true
   symptomatic case-definition cases, not true infections.
4. **The Kisanga cluster cannot be sized.** No in-repo source states how many of the 30+ community
   deaths were ever laboratory-confirmed, over what denominator, or how many cases accompanied them. It
   is strong *qualitative* evidence of a month-long detection failure and weak *quantitative* evidence;
   Tshopo also carries under 1% of the national caseload, which bounds how far it can move a national
   estimate.
5. **The funnel's two-compartment structure is still contradicted by the only direct measurements.**
   North Kivu's death-alert origin splits put **10.73%** (15–17 December) in treatment or transit
   centres against the funnel's implied ~16–17% inside, with the majority in ordinary health
   establishments; the one new split this week (21 December, 44 of 109 community) does not separate
   facilities from centres. A literal three-compartment reading would put r_D at **0.287**. I placed it
   at the 5th percentile, but if it is closer to the truth the death median is materially too high.
6. **The coherence strain widened for the first time in six weeks.** The chosen pair implies an
   eventual true CFR of **42.88%**, 2.7 points above the pooled meta-analytic CI upper. If the pooled
   CFR is the better guide to φ_t, the death median belongs nearer **0.466**, between hi20 and hi30.
7. **The one independent death measurement covers two places and was not refreshed.** Reuters measured
   Bunia and Mongbwalu by satellite and said itself it could not determine whether the undercount
   extends to the rest of eastern Congo. Everything outside those two zones rests on the funnel and the
   CFR link.
8. **The security and pay situation is unquantified for ascertainment.** **138 recorded attacks on
   health facilities and personnel as of 18 December**; CODECO attacks on Drodro suspending seven
   humanitarian organisations; two burial-team attacks in Mambasa; a further Beni arson attempt on
   26 December; and the surveillance pillar itself abandoning the Beni and Oicha checkpoints from
   ~25 December over six-to-eight months of arrears, with MSF reporting that the community relays who
   refer symptomatic residents are unpaid. No in-repo source states how many cases or deaths any of it
   costs. If the effect is larger than the −0.013 field term and the −0.012 community-leg adjustment,
   both medians are too high.
9. **The suspected streams remain frozen in the series** (cases 270 since 4 August, deaths 91 since
   11 July), so the "suspected case never tested" channel cannot be sized from the CSV at all; it enters
   only through the cascade (77.25% investigated), the 11 un-isolated suspects at Kabondo and the three
   abscondments from the Sotexki centre on 19 December.
10. **Independent weekly verification has lapsed for 40 days** (no WHO external situation report after
    number 27), and this round the Member State deck did not refresh either — so no WHO product moved
    at all. The exact AP match to the 24 December row and the "tops 14,000" of 27 December partly
    offset this on the *counts*, but not on ascertainment.
11. **A four-unit CSV/narrative death discrepancy appeared on 24 December.** Immaterial in size (0.057%
    of cumulative deaths, and it shifts the community-death share by at most ±0.6 points) but worth
    watching as a sign that the extraction chain is not reconciling perfectly on the deaths stream.

---

## 10. Self-check

* `reporting_rate` ∈ (0,1] on every row: case ladder 0.240 → 0.525, death ladder 0.285 → 0.650 ✓
* `underreporting_rate` ∈ [0,1) on every row: cases 0.475 → 0.760, deaths 0.350 → 0.715 ✓
* `underreporting_factor` ≥ 1 on every row: cases 1.90 → 4.17, deaths 1.54 → 3.51 ✓
* **Transform coherence, median and every bound.** Cases: 1 − 0.357 = 0.643 ✓; 1/0.357 = 2.80112 →
  2.80 ✓; `underreporting_rate` lo90 = 1 − `reporting_rate` hi90 = 1 − 0.525 = 0.475 ✓;
  `underreporting_factor` hi90 = 1 / `reporting_rate` lo90 = 1/0.240 = 4.16667 → 4.17 ✓;
  `underreporting_factor` lo90 = 1/0.525 = 1.90476 → 1.90 ✓. Interior spot-checks: reporting hi40 =
  0.404 → underreporting lo40 = 0.596 ✓, factor lo40 = 1/0.404 = 2.47525 → 2.48 ✓; reporting lo30 =
  0.325 → underreporting hi30 = 0.675 ✓, factor hi30 = 1/0.325 = 3.07692 → 3.08 ✓.
  Deaths: 1 − 0.440 = 0.560 ✓; 1/0.440 = 2.27273 → 2.27 ✓; lo90 rate = 1 − 0.650 = 0.350 ✓;
  factor hi90 = 1/0.285 = 3.50877 → 3.51 ✓; factor lo90 = 1/0.650 = 1.53846 → 1.54 ✓. Interior
  spot-checks: reporting hi70 = 0.563 → underreporting lo70 = 0.437 ✓, factor lo70 = 1/0.563 = 1.77620
  → 1.78 ✓; reporting lo60 = 0.352 → underreporting hi60 = 0.648 ✓, factor hi60 = 1/0.352 = 2.84091 →
  2.84 ✓.
  Every interior bound was produced by the same two transforms applied to the same `reporting_rate`
  ladder, so the three quantities are one distribution per metric, within rounding (rates to 3 dp,
  factor to 2 dp).
* **Ordering** `lo90 ≤ lo80 ≤ … ≤ median ≤ … ≤ hi90` holds on all six rows (checked term by term) ✓
* **Case/death difference justified** from the elevated apparent CFR, the death pillar's measured swab
  (82.01%) and burial (87.37%) coverage, the post-mortem positivity enrichment (≈1.73), the IRC
  care-seeking survey and the Beni/Oicha screening collapse on the case side, WHO's own IHR EC framing
  and the Reuters/WHO-deck zone-level cross-check (§6) ✓
* **6 rows**, header matches the specification exactly, no `horizon` or `days_from_anchor` columns ✓
* **Every CSV value traceable** to §4 and §5: the two medians, the two 90% intervals, the two σ pairs
  and the z-grid generate the full ladder, with worked examples shown ✓
* **Every current-outbreak figure traces to an in-repo file** read this run, named in §1, with the
  anchor verified directly against `data/processed/DRC_numerical_data_daily.csv` and corroborated
  externally by AP/PBS NewsHour (26 and 27 December) in `other_findings_summary.json` ✓
