# Present-state underreporting nowcast — 2026 Bundibugyo virus disease outbreak, **DR Congo only**

**forecast_date:** 2026-12-22 (pipeline runtime contract)
**Information cutoff (shared issue time):** 2026-12-22T06:10Z
**Output:** `/home/user/Ebola-Forecast-Claude-all-data/forecasts/underreporting/2026-12-22.csv`
**Prior (in-repo, used as a prior and learned from, not copied):**
`reasoning/2026-12-15_underreporting.md` + `forecasts/underreporting/2026-12-15.csv`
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
| `data/processed/DRC_numerical_data_daily.csv` | DRC daily cumulative confirmed cases / deaths / recoveries / suspects. Series now carries rows to **2026-12-19**, but the 19 December row is **partially populated**: cases and deaths are blank; only recoveries (3,849) and suspects in isolation (909) are filled. Last fully reported day is **2026-12-18 (13,566 / 6,800)**; recoveries **3,815**, suspects in isolation **1,036**. **Six new dated case/death rows, 13–18 December, with no gaps.** The 7–8 October case/death cells remain blank. Suspected-case column still frozen at 2026-08-04 (270), suspected-death column at 2026-07-11 (91), suspects-under-investigation at 2026-08-04 (13,393). |
| `data/processed/DRC_numerical_data_daily_metadata.json` | Provenance (INRB-UMIE/BDBV2026-Data mirror of INSP sitreps). GitHub series `latest_date` **2026-12-18** for cases (13,566), deaths (6,800), recoveries (3,815) and suspects in isolation (1,036). `insp_fallback` for **2026-12-19** (SitRep **N°219**, `post_url` `insp.cd/sitrep-n219-mve-bdbv-19-12-2026/`) parsed cases "71" and deaths "43" — these are the sitrep's **new-today** cells, not cumulatives, so the pipeline left the 19 December cumulative cells blank. **Six further `github_parser_conflict` entries, 13–18 December**, each with a parser value far below the GitHub value; as in previous rounds these are exactly the daily new-case and new-death counts (§2). |
| `data/spread-summaries/spread_summary.json` | DRC national record (line 1363) with INSP daily narratives **N°213–N°219 (13–19 December)**, each giving the day's new confirmed cases by province and the community / intra-CTE split of confirmed deaths; provincial records Ituri (2721), Nord-Kivu (8075), Haut-Uélé (23157), Bas-Uélé (27667), Sud-Ubangi (29064), Nord-Ubangi (29493); zone records Bunia (5845), Rwampara (4707), Nizi (11475), Mongbwalu (3604), Mandima (21716), Beni (14904), Katwa (9901), Butembo (8928), Oicha (13480), Kalunguta (26585), Mabalako (28116), Mutwanga (28630), Musienene (20852), Lolwa (23320), Mangala (17367), Fataki (20234), Kyondo (13981), Masereka (19177), Vuhovi (27291). **No WHO weekly external situation report after number 27 (data as of 15 November) exists in the repo** (searched 28–39; none found). |
| `data/npi-summaries/npi_summary.json` | National alert cascade 13–19 December (line 1233); Ituri safe-burial alerts, burials and post-mortem swab counts (3953); North Kivu death alerts, burials, swabs and three-way origin split (18766); Tshopo burial/swab line (25465); provincial laboratory/sample stream (5181); national contact follow-up with provincial detail (2685); case-management load (7880); point-of-entry traveller volumes and completeness (10281); IPC ring opening (11930, 17763); RCCE (13701, 22336); IPC scorecards (20073); IPC briefing (19335). |
| `data/context-summaries/context_summary.json` | Contacts-under-follow-up base, with provincial detail and day-to-day volatility, 13–18 December (42079); inaccessible-household record for a confirmed case (50134). |
| `data/pharma-summaries/pharma_summary.json` | Case-management and continuity-of-care context only; vaccine and trial lines read as response-capacity context, with trial-operational detail excluded under the safety boundary. |
| `data/web_research/flexible_summary.json` | **TWO MAJOR LEVEL-ANCHOR REFRESHES THIS WEEK.** (a) **NEW WHO Member State briefing deck of 11 December 2026** (line 12478, `apps.who.int/gb/MSPI/pdf_files/2026/12/Item1_11-12.pdf`, `date_accessed` **2026-12-22**, `end_date` 2026-12-02, Imperial College WHO Collaborating Centre with INRB and WHO, **data as of 2 December 2026**): national **12,000 observed cumulative cases, 34% of infections detected (33–36%)**, Rt 0.99 (0.89–1.11); an **alternative national single fit gives 40% (39–41%)**. Provinces: Ituri **48% (46–50%)**, Nord-Kivu **25% (23–27%)**, Haut-Uélé **62% (55–68%)**, Tshopo **43%**, Bas-Uélé **26%**. Operational regions: Greater Bunia **46% (43–49%)**, Central Ituri **42%**, Ituri (other) **57%**, Haut-Uélé/Nia-Nia **42%**, Nord-Kivu (Beni) **27% (25–30%)**, Nord-Kivu (Butembo and rest) **20% (18–23%)** — flagged by the deck itself as "the lowest recent ascertainment". Zones: Bunia 46%, Nizi **32% (27–38%)**, Mandima 51%, Mongbwalu 47%, Mabalako 34%, Mambasa 58%, Rwampara 46%, Nyankunde 74%. The record states explicitly: *"Compared with the 8 November estimates in the same series, national estimated ascertainment has fallen from 46% to 34%"* and *"implies an under-ascertainment multiplier of about 2.9 … now close to the independent epiforecasts nowcast range of 1.5–3.1."* (b) **epiforecasts `BVDOutbreakSize` RE-RUN** (line 1142, development build retrieved **22 December 2026**, **data as of 12 December 2026**, page last updated 15 December; the stable build has not been rebuilt since 27 November): cumulative infections **25,429–30,796 (30% CrI)**, **19,562–40,869 (90%)** against **13,210** laboratory-confirmed cases at the cut-off; CFR 0.48–0.54 (30%), 0.40–0.63 (90%); latest R 0.92–1.07. Convergence improved materially (joint fit worst R-hat 1.03, lowest bulk ESS 99; exports fit R-hat 1.12, bulk ESS 16 — against 1.75 / 6 last week); "estimates remain provisional". Standing: **WHO Secretariat IHR EC "3 to 4 times larger"** (data cut 12 August, unchanged, mortality treated as the more reliable indicator "given higher relative ascertainment of fatal outcomes"); pooled BDBV CFR **32.8% (25.8–40.2)**; EID 2007 reanalysis adjusted CFR **31.4% / 25.1%**. |
| `data/web_research/other_findings_summary.json` | **Community-death-share record UPDATED (5805, `end_date` 2026-12-21):** Africanews with AP and AFP (20 and 21 December) carries the **six-in-ten** figure again, linking it to early-detection and access problems; the record notes no source gives a denominator or a period, and AP's "about one-third" of 15 November remains uncorrected. **National-toll record UPDATED (7286):** **Actualite.cd (21 December 2026) attributes 13,566 confirmed cases and 6,800 deaths to WHO as of 18 December 2026** — an exact external match to the CSV anchor; the same record carries the IRC's "more than 6,600 killed" of 18 December, a rounded-down restatement. **NEW (7131, 16–17 Dec):** petrol-bomb attacks on three Beni health facilities — two on the MSF Ebola treatment centre (the third time in 40 days; 36 patients in care, activities continued) and one burning the Community Epidemic Response Committee office opposite it; four arrests (7411). **NEW (7439, 16 Dec, unverified):** citizen movements claim nearly 200 teachers and pupils died in Butembo and Beni in 14 days, with no official figure or rebuttal. Presidential address of 14 December (7064). Beni youth audit demand (7036). |
| `data/web_research/effectiveness_summary.json` | **NEW (9281, 16 Dec):** ACP relays an Ituri provincial health division report — **4,151 of 4,658 expected contacts seen across ten Ituri health zones, 89.1%, leaving ~507 unseen**; **Mandima alone carries 422 of 2,186 unseen (260 displaced, 91 absent, 48 unseen ≥72 h, 20 never located)**, Rwampara 48 of 1,756, Drodro 31 of 121. The record's own qualifier: the denominator is *expected* contacts and so **excludes contacts never listed at all**. **NEW (9402, `end_date` 2026-12-18):** **11 suspected Ebola cases recorded as not isolated in Kabondo (Kisangani, Tshopo) as of 18 December**, with no stated reason and no denominator. **NEW (9249, 16 Dec):** Beni care-seeking pathway failing — clinic attendance reported almost halved in six months and only 14.4% would use the alert line. **(9194, 15 Dec):** the Beni safe-and-dignified-burial pillar strike over three months of arrears was lifted on 14 December. **(9221, 14 Dec):** Haut-Uélé's provincial health chief asks for 24-hour laboratory staffing. Standing records on contact-tracing coverage (607), testing turnaround (643), burial capacity (711), facility closures (850), insecurity limiting surveillance reach (945), sample transport (982) and share of deaths outside treatment centres (1702). |
| `data/web_research/acceptance_summary.json` | **NEW AND IMPORTANT (9219, `end_date` 2026-12-18, `falling_acceptance`): IRC household survey in Beni, 334 households in five health areas, fieldwork 18–26 November 2026, released 16/18 December — 44.7% had delayed or avoided care out of fear of Ebola (53.8% in Ngongolio); only 14.4% said they would call the official alert number if someone developed symptoms, while 51.5% would go straight to a health facility without calling ahead; 58.0% avoid certain places or routes because of insecurity; clinic attendance at the clinics an IRC executive visited reported "almost halved" versus six months earlier.** The record's own qualifiers: purposive, unweighted, non-representative sample of one city, fieldwork closed three weeks before publication. Also: Beni/Butembo "ville morte" of 16 December (8900); Butembo citizen movements pledging positive communication (8927); Mandima chief medical officer's 781/511/270 with >300 community deaths (8955); >20 community deaths in one Kisangani health area (8984); Kyondo clubs' grievance (9070); Bunia rumour circulation (9380). Standing: IRC survey **85% say mistrust would keep them from seeking care**; Kisangani care-pathway record; the cited **WHO figure that 86% of Ebola deaths in North Kivu occur in communities**. |
| `data/processed/README_bdbv2026_mobility_data.md` | Mobility mirror **unchanged** (manifest `checked_at` **2026-07-27T00:18:32Z**, review date 2026-09-17, "snapshot unchanged since `checked_at`"). Structural, not observational — supports the *where* of under-observation but cannot quantify a reporting rate. |

**A note on the level inputs this week.** For the first time in six weeks **both** case-side level
anchors were refreshed, and they moved **towards each other and towards the pessimistic institutional
consensus**. The WHO deck's national ascertainment fell from **46% to 34%**; epiforecasts was re-run
with a 12 December data cut and better convergence, and its implied centre barely moved. The
long-standing "optimistic cluster versus pessimistic cluster" split that has dominated this estimate
since August has largely closed. That is the single most important fact of this round.

Applied external benchmarks are labelled where they appear (§3, §4, §5) and treated as uncertain. No
remembered or off-repo numbers are used.

---

## 2. Frame and anchor

**`anchor_date` = 2026-12-18** — the latest date on or before the cutoff on which the DRC series
reports cumulative confirmed cases **or** deaths. Verified directly against the CSV tail
(lines 205–212):

```
DRC,2026-12-12,13210,6598,3721,,,1082,
DRC,2026-12-13,13278,6635,3729,,,1102,
DRC,2026-12-14,13346,6678,3760,,,1104,
DRC,2026-12-15,13392,6710,3782,,,1135,
DRC,2026-12-16,13445,6741,3790,,,1135,
DRC,2026-12-17,13493,6767,3805,,,1143,
DRC,2026-12-18,13566,6800,3815,,,1036,
DRC,2026-12-19,,,3849,,,909,
```

The **2026-12-19 row reports neither cumulative cases nor cumulative deaths** (both cells blank; only
recoveries 3,849 and suspects in isolation 909 are filled), so it cannot be the anchor under the
specification. The metadata shows why: the INSP fallback for 19 December parsed "71" and "43", which
the N°219 narrative confirms are the day's **new** confirmed cases and deaths, not cumulatives, so the
pipeline correctly declined to write them into the cumulative columns.

**Anchor values:** **13,566 cumulative confirmed cases** and **6,800 confirmed deaths**
(crude case fatality **50.13%**), from INSP situation report **N°218 for the reporting day of
18 December 2026** (73 new confirmed cases — North Kivu 53, Ituri 19, Haut-Uélé 1 — and 33 confirmed
deaths = 22 community deaths confirmed by post-mortem swab + 11 deaths in treatment centres, with Ituri
and North Kivu accounting for 98.6% of the day's cases). The series is four days behind the forecast
date. The anchor advanced **six days** this round (12 Dec → 18 Dec), so all weekly rates below are over
a **six-day** window and are labelled as such.

**Series-quality reconciliation — the narrative and the CSV, day by day.**

| Date | Sitrep | New confirmed cases | Community deaths | Intra-CTE deaths | Deaths of day | CSV cumulative |
|---|---|---|---|---|---|---|
| 13 Dec | N°213 | 67 | 29 | 7 | 36 | 13,278 / 6,635 |
| 14 Dec | N°214 | 68 | 26 | 17 | 43 | 13,346 / 6,678 |
| 15 Dec | N°215 | 46 | 19 | 13 | 32 | 13,392 / 6,710 |
| 16 Dec | N°216 | 53 | 20 | 11 | 31 | 13,445 / 6,741 |
| 17 Dec | N°217 | 48 | 14 | 12 | 26 | 13,493 / 6,767 |
| 18 Dec | N°218 | 73 | 22 | 11 | 33 | **13,566 / 6,800** |

Summation checks, all by hand:
* **Cases — one unit short.** 67 + 68 + 46 + 53 + 48 + 73 = **355**
  (67+68 = 135; +46 = 181; +53 = 234; +48 = 282; +73 = 355); 13,210 + 355 = 13,565 against the CSV's
  **13,566**. The CSV increment for 13 December is **68** (13,210 → 13,278) while the narrative and the
  parser both give **67**. A **one-case** discrepancy on a single day.
* **Deaths — one unit short, same day.** 36 + 43 + 32 + 31 + 26 + 33 = **201**
  (36+43 = 79; +32 = 111; +31 = 142; +26 = 168; +33 = 201); 6,598 + 201 = 6,799 against the CSV's
  **6,800**. The CSV increment for 13 December is **37** against the narrative's 36. A **one-death**
  discrepancy on the same day. **This is the first week since early November in which the narrative and
  the CSV do not reconcile exactly**; the gap is one unit on each stream on one day and is immaterial
  to the estimate (0.007% of cases, 0.015% of deaths). It is logged, not corrected.
* **Community / intra-CTE decomposition complete for all six days.** Community
  29 + 26 + 19 + 20 + 14 + 22 = **130** (29+26 = 55; +19 = 74; +20 = 94; +14 = 108; +22 = 130).
  Intra-CTE 7 + 17 + 13 + 11 + 12 + 11 = **71** (7+17 = 24; +13 = 37; +11 = 48; +12 = 60; +11 = 71).
  130 + 71 = **201** ✓. **Sixth consecutive week at 100% decomposability.**
* **Second, independent arithmetic reconciliation.** The metadata logs a `github_parser_conflict` on
  each of 13–18 December in which the parser value is far below the GitHub value: cases 67, 68, 46, 53,
  48, 73 and deaths 36, 43, 32, 31, 26, 33 — **exactly the daily new-case and new-death counts** in the
  table. The parser is reading the sitrep's "new today" cell. Five of the six days' increments are
  confirmed to the unit by this second path; 13 December is the one day where the two paths differ by
  one unit on each stream. GitHub was retained in every case, which is correct.
* **Independent external reconciliation of the level, exact.** **Actualite.cd (21 December 2026)
  attributes 13,566 confirmed cases and 6,800 deaths to WHO as of 18 December 2026** — an exact match
  to the anchor. The IRC's "more than 6,600 killed" of 18 December is a rounded-down restatement of the
  same series and is not a disagreement.
* **A post-anchor cross-check.** SitRep **N°219** (19 December) gives 71 new cases and 43 deaths and
  states cumulative **13,637 / 6,843**. 13,566 + 71 = 13,637 ✓ and 6,800 + 43 = 6,843 ✓, so the
  narrative and the series are fully consistent at the next step; only the CSV's cumulative cells for
  that day are blank. The 19 December split is 28 community / 15 treatment-centre deaths (65.1%
  community), consistent with the anchor-window share below but **not used** in any computation, since
  it lies after the anchor.

**Where in-repo sources disagree (rule: WHO / national institute over aggregators).**
* **Counts.** INSP reaches the anchor; Actualite.cd corroborates it exactly. **WHO external situation
  report 27 (data as of 15 November) remains the newest WHO weekly in the repo**, so the
  independent-*weekly*-verification gap has widened from 27 days to **33 days**. Adverse for model
  risk; not evidence about ascertainment. Partly offset this week by the refreshed WHO Member State
  deck, which is a different and fresher WHO product.
* **A one-unit CSV/narrative discrepancy on 13 December**, described above. Logged.
* **Level benchmark, case side — the split has largely closed.** The **WHO Member State deck of
  11 December** (Imperial/INRB/WHO, data to **2 December**, accessed 22 December) gives **34%
  (33–36%)**, with an alternative national single fit at **40% (39–41%)**; 2 Dec → 18 Dec = **16 days**
  behind the anchor, the freshest this product has been in this task. The **epiforecasts** development
  build (data to **12 December**, 6 days behind the anchor) implies ≈**0.4743**. The **WHO Secretariat's
  August "3 to 4 times larger"** is now **128 days** behind the anchor (12 Aug → 18 Dec = 19 + 30 + 31
  + 30 + 18 = 128) and has not been withdrawn. The deck's own record states the 34% figure implies a
  multiplier of about **2.9**, "now close to the independent epiforecasts nowcast range of 1.5–3.1".
* **The deck-versus-series gap, smaller than before.** The deck reports **12,000 observed cumulative
  cases** as of 2 December against the series' **12,550** for that date — a shortfall of **550
  (4.38%)**, against 8.10% on the previous deck. Read against the series' own numerator the deck's
  infection estimate (12,000 / 0.34 = 35,294) would imply 12,550 / 35,294 = **35.56%**, i.e. slightly
  *more* optimistic than 34%. I use 0.34 at face value, the conservative choice, exactly as I used 0.46
  at face value in previous rounds.
* **The deck's sub-national ordering no longer matches the CFR ordering everywhere.** It matches for
  Nord-Kivu (25% detected, crude CFR 57.0% — the highest provincial CFR) and Haut-Uélé (62% detected,
  crude CFR 41.4%). It **does not** match for **Nizi**, which the deck puts at **32% (27–38%)** while
  Nizi has the third-lowest CFR of any large zone (38.4%). Bunia sits mid-table in the deck (46%) with
  the lowest CFR of any large zone (37.2%). The correspondence that justified a high weight on the
  previous deck is therefore **weaker** this round, which is one reason I do not give the new deck the
  whole weight.
* **Expected true CFR.** Benchmarks still conflict: pooled **32.8% (25.8–40.2)**; EID adjusted
  **31.4% / 25.1%**; Uganda 2007-08 **25–36%**; DRC 2012 **34–58%**; the in-repo zone observations at
  the anchor span **Lolwa 23.5%** to **Butembo 61.1%**; and the epiforecasts posterior CFR
  **0.48–0.54 (30% CrI), 0.40–0.63 (90%)**. None is WHO/MoH, so none takes authority precedence;
  triangulated in §3.
* **Community-death share — up sharply this week, and above the external statement.** INSP's own
  *confirmed*-death split gives **64.68%** over the six anchor days and **61.46%** over the last
  fourteen days; the **WHO Director-General's "six in ten"** was repeated by Africanews/AP/AFP on
  20–21 December. The one-week internal measure now sits **4.7 points above** the external statement,
  having sat one point below it last week. Africa CDC ">65%", MSF "nearly two-thirds" and WHO's
  November "two-thirds" bracket the new value; AP's "about one-third" (15 Nov) remains the uncorrected
  outlier. The IRC-cited **WHO figure of 86%** for *all* North Kivu Ebola deaths remains the latent-share
  check, as does WHO's July finding that **92.3%** of 430 investigated confirmed deaths occurred in the
  community or before admission.
* **Contact-tracing coverage** remains unreconciled on **three** denominators and is never averaged:
  (a) share of *expected* contacts ever identified — **27%** (Africa CDC, 3 Dec, on a 60-per-case
  planning assumption); (b) share of *listed* contacts seen (INSP **75.62%** nationally over the anchor
  six days; ACP's Ituri-only **89.1%** of 4,658 *expected* contacts on 16 December, a different and
  narrower denominator that the record itself says excludes contacts never listed); (c) share of cases
  arising **outside** monitored contacts — **89%** (Africa CDC, 3 Dec), unchanged and still the most
  adverse value recorded in this task. Listing *depth* is **2.183** contacts per cumulative case this
  week, against 2.376 last week and WHO's own note of 13 per case.
* **Cascade-denominator completeness still partial.** Seven of eight provinces transmitted on all six
  days (South Kivu absent throughout; it is also past 42 days). Sud-Ubangi's, Nord-Ubangi's and
  Bas-Uélé's contact indicators are carried at zero or "not available". All national cascade
  denominators below are therefore **floors**.
* **Headline-indicator defects persist.** Suspected-case counter frozen at **270 since 4 August**,
  suspected-death counter at **91 since 11 July**, suspects-under-investigation at **13,393 since
  4 August**; 7–8 October cells still blank; the note that suspected streams are excluded pending data
  standardisation stands.

---

## 3. Shared CFR structure (input to both metrics)

**Observed at the anchor (2026-12-18).**

1. **Crude CFR:** 6,800 / 13,566. 13,566 × 0.5 = 6,783; 6,800 − 6,783 = 17; 17 / 13,566 = 0.0012531;
   0.5 + 0.0012531 = **0.5012531 ⇒ 50.13%** (49.95% at the previous anchor). Check
   13,566 × 0.0012531 = 17.00 ✓.
2. **Resolved-outcome CFR:** deaths 6,800, recoveries 3,815 ⇒ resolved **10,615**.
   10,615 × 0.640603 = 6,800.0 ⇒ **64.06%** (63.94% a week ago). Resolution completeness
   10,615 / 13,566 = **78.25%** (13,566 × 0.782469 = 10,615.1), up from 78.12%; cases with no recorded
   outcome 13,566 − 10,615 = **2,951 (21.75%)**.
3. **Increments since the previous anchor (6-day step, 12 Dec → 18 Dec):** cases 13,210 → 13,566 =
   **+356** (356/6 = **59.33/day**, against 64.57/day, **−8.1%**); deaths 6,598 → 6,800 = **+202**
   (202/6 = **33.67/day** against 38.00/day, **−11.4%**); deaths added per case added
   202 / 356 = **56.74%** (356 × 0.56742 = 202.0), against 58.85% a week ago. **Deaths decelerated
   relative to cases for a second consecutive week** — mildly *favourable* for case ascertainment (more
   non-fatal cases entering the count per death).
4. **Provincial and zone CFRs at the anchor (INSP tables, 18 December):** Ituri
   **8,698 / 4,159 = 47.82%** (INSP gives 47.8% ✓); Nord-Kivu **4,104 / 2,341 = 57.04%**
   (4,104 × 0.570414 = 2,341.0; INSP 57.0% ✓), down from 57.26%; Haut-Uélé **614 / 254 = 41.37%**
   (INSP 41.4% ✓). Best-ascertained large zones by CFR **Bunia 2,294 / 853 = 37.18%**
   (2,294 × 0.371839 = 853.0), **Nizi 951 / 365 = 38.38%** (951 × 0.383806 = 365.0; INSP 38.4% ✓; the
   zone's table entry is unchanged on 18 December and reads 952 / 365 on 19 December),
   **Rwampara 1,347 / 533 = 39.57%** (1,347 × 0.395694 = 533.0). At the other end **Butembo
   393 / 240 = 61.07%**, **Katwa 797 / 521 = 65.37%**, **Beni 1,443 / 948 = 65.70%**, **Mongbwalu
   772 / 389 = 50.39%**, **Musienene 226 / 114 = 50.44%**, **Mandima 811 / 401 = 49.45%**; low zones
   **Oicha 258 / 116 = 44.96%**, **Kalunguta 170 / 82 = 48.24%**, **Mutwanga 251 / 108 = 43.03%**,
   **Mangala 512 / 205 = 40.04%**, **Mabalako 200 / 75 = 37.50%**, **Kyondo 82 / 31 = 37.80%**,
   **Vuhovi 82 / 29 = 35.37%**, **Fataki 100 / 33 = 33.00%**, **Masereka 83 / 25 = 30.12%**,
   **Lolwa 51 / 12 = 23.53%**. Ituri + Nord-Kivu = 8,698 + 4,104 = 12,802 of 13,566 = **94.37%** of the
   caseload; Ituri alone **64.12%** (13,566 × 0.641162 = 8,698.0), down from 65.03% — Nord-Kivu is now
   **30.25%** (13,566 × 0.302521 = 4,104.0), up from 29.24%.

**Censoring-adjusted CFR among *reported* cases (φ_r).** Deaths resolve faster than recoveries, so
50.13% is biased low and 64.06% biased high. Dividing the anchor death count by the case count at
several lags (all case values from the CSV):

* 6-day lag: cases(12 Dec) = 13,210 ⇒ 13,210 × 0.51476 = 6,800.0 ⇒ **0.5148**
* 7-day lag: cases(11 Dec) = 13,158 ⇒ 13,158 × 0.51680 = 6,800.1 ⇒ **0.5168**
* 8-day lag: cases(10 Dec) = 13,105 ⇒ 13,105 × 0.51889 = 6,800.1 ⇒ **0.5189**
* 9-day lag: cases(9 Dec) = 13,037 ⇒ 13,037 × 0.52159 = 6,800.0 ⇒ **0.5216**
* **10-day lag: cases(8 Dec) = 12,956 ⇒ 12,956 × 0.524854 = 6,800.0 ⇒ 0.52485**
* **11-day lag: cases(7 Dec) = 12,888 ⇒ 12,888 × 0.527623 = 6,800.0 ⇒ 0.52762**
* 13-day lag: cases(5 Dec) = 12,758 ⇒ 12,758 × 0.53301 = 6,800.1 ⇒ **0.5330**
* 14-day lag: cases(4 Dec) = 12,668 ⇒ 12,668 × 0.53679 = 6,800.1 ⇒ **0.5368**

→ **φ_r ≈ 0.526 central** (midpoint of the 10- and 11-day lags, (0.52485 + 0.52762)/2 = 1.05247/2 =
0.526235), **defensible range [0.515, 0.537]** — down 0.001 from last week's 0.527. **This is the
allowance for deaths among recent cases that have not yet occurred or been reported** — it is what
keeps reporting delay from being read as underreporting. The 10–11-day lag convention is unchanged
from previous rounds and is retained for comparability.

**Expected/true CFR (φ_t) — labelled external benchmarks, all in-repo, all uncertain:** adjusted
**31.4% / 25.1%** (EID 2007 reanalysis); pooled **32.8% (25.8–40.2)**; historical bands **25–36%**
(Uganda 2007-08) and **34–58%** (DRC 2012); the best-ascertained in-repo subgroup, frontline health
personnel, **unchanged** at Africa CDC's **63 / 397 = 15.87%** (data of 25 October); and the
**epiforecasts posterior CFR of 0.48–0.54 (30% CrI), 0.40–0.63 (90%)**.

Un-censoring the best-ascertained zone CFRs with the same factor that applies to the national series,
0.5012531 / 0.526 = **0.952953** (0.526 × 0.952953 = 0.501253 ✓), gives **eventual** zone CFRs of

* Bunia 0.371839 / 0.952953 = **39.02%** (0.952953 × 0.390197 = 0.371838 ✓)
* Rwampara 0.395694 / 0.952953 = **41.52%** (0.952953 × 0.415229 = 0.395695 ✓)
* Nizi 0.383806 / 0.952953 = **40.28%** (0.952953 × 0.402755 = 0.383807 ✓)

Mean **(39.02 + 41.52 + 40.28)/3 = 120.82/3 = 40.27%**, against 40.04% last week — up 0.23 points.

**φ_t raised 0.403 → 0.404; range held at 0.29–0.55.** Three movements, two upward: the
best-ascertained-zone reference rose (40.04% → 40.27%); the national caseload shifted further towards
Nord-Kivu (share 29.24% → 30.25%), which carries the higher CFR; against which Nord-Kivu's own
provincial CFR eased (57.26% → 57.04%). I move φ_t by about half the zone-reference move, which is the
convention used in earlier rounds. **Caveat, unchanged:** the epiforecasts CFR posterior brackets the
observed censoring-adjusted CFR of the reported series (0.526), i.e. the model essentially *reproduces*
the observed CFR rather than inferring a differentially missed mild tail. It is therefore used only to
set the upper bound of the φ_t range, not to move the centre. A new caveat this round: the WHO deck now
puts **Nizi** — one of the three zones in my φ_t reference — at only **32% detection**, which would make
its low CFR partly an artefact of *under*-ascertainment of deaths rather than good ascertainment of
cases. That argues the zone reference may be a touch too low as a φ_t estimate; it is one reason I keep
the φ_t range wide at 0.29–0.55.

**Ratio of death- to case-reporting rates, r_D / r_C = φ_r / φ_t** (the censoring factor cancels,
because it applies to the reported and the true series alike):

| Reference for φ_t | Arithmetic | r_D / r_C |
|---|---|---|
| epiforecasts posterior CFR 30% upper 0.54 | 0.526 / 0.54 | **0.974** |
| epiforecasts posterior CFR 30% lower 0.48 | 0.526 / 0.48 | **1.096** |
| Historical upper (DRC 2012 band) 0.50 | 0.526 / 0.50 | **1.052** |
| Meta-analysis CI upper 0.402 | 0.526 / 0.402 | **1.308** |
| **Chosen φ_t 0.404** | 0.526 / 0.404 | **1.302** |
| Best-ascertained large zone (Bunia), crude-to-crude | 0.5012531 / 0.371839 | **1.348** |
| Meta-analysis pooled point 0.328 | 0.526 / 0.328 | **1.604** |
| EID adjusted, pre-intervention 0.314 | 0.526 / 0.314 | **1.675** |
| Frontline-worker cohort (Africa CDC 25 Oct), crude-to-crude | 0.5012531 / 0.15869 | **3.16** |

→ **r_D / r_C ≈ 1.302 central, 0.97–1.68 range** (1.308 last week; essentially unchanged). Direction:
**deaths remain better ascertained than cases**, corroborated institutionally by the WHO Secretariat's
IHR EC assessment, which uses mortality rather than cases as its growth indicator "given higher
relative ascertainment of fatal outcomes". The ratio is deliberately kept *below* the zone- and
cohort-derived values because health workers and Bunia residents get earlier and better care.

---

## 4. DRC — cases

**Level anchors (labelled external benchmarks, all in-repo).**

1. **WHO Member State briefing deck, 11 December 2026** (Imperial College WHO Collaborating Centre with
   INRB and WHO, data as of **2 December 2026**, accessed 22 December): **34% of infections detected
   (33–36%)** nationally ⇒ reporting_rate **0.330–0.360, point 0.34**; **alternative national single
   fit 40% (39–41%)**. Sub-nationally: Ituri **0.48 (0.46–0.50)**, Nord-Kivu **0.25 (0.23–0.27)**,
   Haut-Uélé **0.62 (0.55–0.68)**, Tshopo **0.43**, Bas-Uélé **0.26**; operational regions Greater
   Bunia **0.46**, Central Ituri **0.42**, Ituri (other) **0.57**, Haut-Uélé/Nia-Nia **0.42**,
   Nord-Kivu (Beni) **0.27**, Nord-Kivu (Butembo and rest) **0.20**. **16 days** before the anchor.
   **Down from 46% on the 8 November cut in the same series.**
2. **WHO Secretariat, second IHR EC meeting report**, `confidence: high`: "the true size of the
   epidemic is **3 to 4 times larger** than reflected by surveillance data" ⇒ reporting_rate
   **0.250–0.333**. Data cut 12 August, **128 days** before the anchor. **Not refreshed, not
   withdrawn.**
3. **Africa CDC via AP/ABC News, 2 September**, `confidence: med`: "**three times**" ⇒ **0.333**.
4. **Africa CDC (Yap Boum) via AP, 21 August**, `confidence: med`: "only **30 to 40 percent** of cases
   have been detected" ⇒ **0.300–0.400**.
5. **Geographical, 26 October**, anonymous clinician, publisher-flagged unverified ⇒ **0.250–0.333**,
   very low weight.
6. **epiforecasts `BVDOutbreakSize`, RE-RUN (development build, data as of 12 December 2026)**:
   cumulative **infections** of **25,429–30,796 (30% CrI)** and **19,562–40,869 (90%)** against
   **13,210** laboratory-confirmed cases in the same data (the series' value for 12 December ✓).
   Inverting, by hand:
   * 13,210 / 25,429 = **0.5195** (25,429 × 0.519485 = 13,210.0 ✓)
   * 13,210 / 30,796 = **0.4290** (30,796 × 0.428951 = 13,210.0 ✓)
   * 13,210 / 19,562 = **0.6753** (19,562 × 0.675286 = 13,210.0 ✓)
   * 13,210 / 40,869 = **0.3232** (40,869 × 0.323227 = 13,209.9 ✓)
   ⇒ implied reporting rate **0.429–0.520 (30% CrI)**, **0.323–0.675 (90%)**; centre of the 30%
   interval (0.4290 + 0.5195)/2 = 0.94850/2 = **0.47425**. Multipliers **1.92–2.33 (30%)**,
   **1.48–3.09 (90%)** — the page itself says "roughly 1.5–3.1 times".
   **Stability:** implied centres over the last six releases 0.490, 0.4915, 0.4914, 0.4755, 0.4755 and
   now **0.4743**. Its data cut is **6 days** behind the anchor, the freshest since late November.
   **Convergence improved materially:** joint fit worst R-hat 1.03 and lowest bulk ESS 99 (against a
   100 threshold); exports fit R-hat 1.12, bulk ESS 16 (against 1.75 and 6 last week). The authors
   still state the estimates remain provisional, and it is a development build.

**The clusters have converged.** Last week (1)+(6) intersected on ≈0.46–0.48 against (2)–(5) on
0.300–0.333. This week (1) sits at **0.34** — inside the old pessimistic cluster — while (6) sits at
**0.474**. The remaining spread is **0.333–0.474**, and the only estimate above 0.40 is a single
provisional model. The deck's own record states the 34% figure is "now close to the independent
epiforecasts nowcast range of 1.5–3.1".

**Weighting decision, stated explicitly (changed substantially from last week).**
* **WHO Member State deck (0.34): weight 0.25 → 0.40.** Reasons for the large raise: it was refreshed,
  its data cut is now **16 days** rather than 34 days behind the anchor, it remains the only
  WHO-published, interval-bearing, sub-nationally resolved estimate, its "observed cases" object is now
  only 4.38% below the series (was 8.10%), and it has moved *into* agreement with the field evidence and
  the institutional consensus rather than against it. Reasons I stop at 0.40 rather than going higher:
  the same series moved **12 points in one month** (46% → 34%), which is itself evidence that the
  quantity is not stably estimated; the deck offers two national fits (34% and 40%) six points apart
  and I take only the lower; it is one briefing slide with no published method; and its sub-national
  ordering **no longer matches** the CFR ordering for Nizi (32% detection against the third-lowest
  zone CFR in the series).
* **epiforecasts (0.4743): weight 0.18 → 0.22.** It was re-run, its data cut improved from 8 days to
  6 days behind the anchor, and its convergence diagnostics improved markedly on both the joint and the
  exports fits. It is now the only estimate materially above 0.40, so its weight also carries the
  upside of this distribution.
* **Stale institutional consensus (0.333): weight 0.57 → 0.38.** Not because it was contradicted — it
  was **corroborated**, by the deck moving down to 0.34 — but because the fresh WHO deck now *carries*
  the pessimistic reading with a 2 December data cut, and leaving the majority weight on a 128-day-old
  statement as well would double-count the same view.

**Signals pointing UP (better ascertainment), measured over the six anchor days.**

| Signal | Arithmetic at the anchor window | Direction, magnitude |
|---|---|---|
| **The alert net widened while the epidemic shrank** | Alerts 4,298+4,724+5,793+4,531+5,533+5,361 = **30,240** (4,298+4,724 = 9,022; +5,793 = 14,815; +4,531 = 19,346; +5,533 = 24,879; +5,361 = 30,240) ⇒ **5,040.0/day** against 4,825.3 (**+4.4%**) while cases/day fell **8.1%**. Reverses last week's single most adverse cascade item | **Up, moderate** |
| **Verification complete on every day** | All seven transmitting provinces, **100% of alerts verified on all six days** (against 93.8%–97.1% in earlier windows) | Up, small-moderate |
| **Transfer of validated suspects improved on both denominators** | Transferred 202+242+284+277+261+299 = **1,565** (202+242 = 444; +284 = 728; +277 = 1,005; +261 = 1,266; +299 = 1,565). Against validated 2,957 ⇒ **52.93%** (2,957 × 0.5293 = 1,565.1) against 52.36%; against the 2,454 actually investigated ⇒ **63.78%** (2,454 × 0.6378 = 1,565.1) against 58.11% | **Up, moderate** |
| **Deaths decelerated relative to cases for a second week** | Deaths added per case added **58.85% → 56.74%** (356 × 0.56742 = 202.0) | **Up, moderate** |
| **Ituri contact follow-up measured high on its own denominator** | ACP, 16 December, from the Ituri provincial health division: **4,151 of 4,658 expected contacts seen across ten health zones = 89.1%**, 507 unseen | Up, small — see the matching DOWN row; the denominator excludes contacts never listed |
| **Geographic contraction continued** | Bas-Uélé **70 days** since its last confirmed case (9 October); Sud-Ubangi **87 days** (22 September); Nord-Ubangi on day 37 of 42; South Kivu absent throughout; on 16 and 17 December **only two provinces** notified any confirmed case. Ituri + North Kivu **94.37%** cumulative | Up, small — fewer places to miss cases, but these are low-burden areas |
| **Both level anchors refreshed, and the model's convergence improved** | Deck 34 days stale → 16 days; epiforecasts 8 days → 6 days, joint R-hat 1.02→1.03 with ESS 58→99 and exports R-hat 1.75→1.12 | Up (evidence quality, not ascertainment itself) |

**Signals pointing DOWN (worse ascertainment).**

| Signal | Arithmetic / value at or near the anchor | Direction, magnitude |
|---|---|---|
| **The investigation shortfall deepened sharply** | Validated 435+473+556+492+459+542 = **2,957** (435+473 = 908; +556 = 1,464; +492 = 1,956; +459 = 2,415; +542 = 2,957). Investigated 369+358+434+478+379+436 = **2,454** (369+358 = 727; +434 = 1,161; +478 = 1,639; +379 = 2,018; +436 = 2,454). Ratio **2,454 / 2,957 = 82.99%** (2,957 × 0.8299 = 2,454.0) against **90.11%** last week ⇒ **503 validated suspected cases not investigated in six days, 83.8/day against 47.9/day**. Daily: 84.8%, 75.7%, 78.1%, 97.2%, 82.6%, 80.4% | **Down, strong** |
| **The validation rate tightened while alerts rose** | Validated 2,957 of 30,240 alerts = **9.78%** against 10.03% — the net widened but caught proportionally fewer suspects | Down, small |
| **NEW: the first quantified care-seeking measurement in the repo, and it is bad** | IRC household survey, Beni, 334 households in five health areas, fieldwork 18–26 November: **44.7% had delayed or avoided care out of fear of Ebola** (53.8% in Ngongolio); **only 14.4% would call the official alert number**, while **51.5% would go straight to a health facility without calling ahead**; **58.0% avoid places or routes because of insecurity**; clinic attendance at the clinics visited reported **"almost halved"** in six months. Qualifiers in the record: purposive, unweighted, non-representative, one city, fieldwork closed three weeks before release | **Down, strong** — the alert-line figure describes a care pathway that largely bypasses the surveillance system even among those who do seek care |
| **National follow-up of listed contacts fell further** | Seen/under-follow-up: 25,399/32,169 (13 Dec, 79.0%), 21,460/28,842 (74.4%), 23,713/31,873 (74.4%), 23,009/30,910 (74.4%), 18,410/25,055 (73.5%), 20,669/26,575 (18 Dec, 77.8%). Window **132,660 / 175,424 = 75.62%** (175,424 × 0.756225 = 132,660) against **80.91%**. North Kivu ran at 65.6–70.2% and concentrated **84% of the contacts not seen**; **Beni saw only 32% of its contacts (2,059 of 6,465) on 17 December** | **Down, strong** |
| **Listing depth fell again** | Mean contacts under follow-up 175,424 / 6 = **29,237.3** against cumulative cases at mid-window (15 Dec, 13,392) ⇒ **2.183 per case** (13,392 × 2.18319 = 29,237.1), against 2.376 last week (**−8.1%**) and against WHO's own note of 13 per case. The base also swung violently day to day (32,169 → 28,842 → 31,873 → 30,910 → 25,055 → 26,575) | **Down, moderate** |
| **The Ituri 89.1% is concentrated loss, not broad success** | Of the 507 unseen, **Mandima carries 422 of 2,186 (19.3% of its own list)** — 260 displaced, 91 absent, 48 unseen ≥72 h, **20 never located**; Drodro 31 of 121 (25.6%). The denominator is *expected* contacts and excludes contacts never listed at all | Down, moderate |
| **NEW: the Beni treatment centre was fire-bombed inside the anchor window** | MSF, 17 December: on the night of **16–17 December** petrol-bomb attacks hit **two MSF Ebola treatment-centre targets and a supported health centre**; Congolese reporting adds a state transit/treatment centre at Kanzuli-nzuli and the **Community Epidemic Response Committee office opposite the MSF centre, deliberately set alight and partly burned**; **third time the same centre has been targeted in 40 days**; four arrests. Beni is the single largest zone in the model's forecasts and the deck puts Nord-Kivu (Beni) detection at **27%** | **Down, strong** |
| **Tshopo's isolation chain failing at a measurable scale** | **11 suspected cases recorded as not isolated in Kabondo (Kisangani) as of 18 December**; refusals of isolation and of transfer "persisted in Tshopo (12 suspected cases not isolated)" in the national cascade narrative for 16 December | **Down, moderate** |
| **The WHO deck's own sub-national picture is far worse where the caseload now is** | Nord-Kivu detection **25% (23–27%)**, Nord-Kivu (Butembo and rest) **20% (18–23%)**, flagged by the deck as "the lowest recent ascertainment and the highest lower 95% bound of Rt" — and Nord-Kivu's share of the national caseload rose 29.24% → **30.25%** | **Down (level, now in the base)** |
| **Case-origin measure unchanged at its worst recorded value** | Africa CDC (3 Dec): **only 11% of newly detected cases came from known contact lists**, i.e. **89% outside**; WHO's 25 November risk assessment ">80% not on contact lists". Not refreshed — no new information, no improvement | Down (level, not change) |
| **Concealment and access barriers restated** | **A confirmed case's household on 15 December lay in an inaccessible zone and could not be reached by the response**; Beni/Butembo "ville morte" of 16 December; the Kyondo grievance over suspended sports; standing Kisangani pathway record (malaria/typhoid misattribution, self-medication, unlicensed facilities, non-disclosure of exposure); standing IRC survey — **85% say mistrust would keep them from seeking care** | **Down, moderate** |
| **Unverified adverse mortality claim** | Citizen movements (16 Dec): nearly **200 teachers and pupils** died in Butembo and Beni in 14 days, with no official figure or rebuttal reported. Unverified; used only as a directional flag, with no numerical weight | Down, very small |
| **Independent weekly verification lapsed further** | No WHO external situation report after **number 27 (data as of 15 November)**; the gap to the anchor widened **27 days → 33 days**. Partly offset by the refreshed Member State deck | Down, small (model risk, not ascertainment) |
| **Analysis-base defects persist** | Suspected-case counter frozen at **270 since 4 August**, suspected-death counter at **91 since 11 July**; 7–8 October cells blank; **a one-unit CSV/narrative discrepancy appeared on 13 December**, the first in six weeks | Down (documentation / comparability) |

**Signals the permitted evidence does not let me assess.** No serosurvey of the affected population
exists anywhere in the repo for this outbreak, so "true cases" means *true symptomatic infections
meeting the case definition*, not true infections. No capture–recapture or line-list-completeness study
for the 2026 outbreak exists in the repo. The Reuters excess-mortality work is a **death** measurement
and was not extended this week; it gives no case-ascertainment figure. No in-repo source states how many
cases the Beni attacks, Tshopo's 11 un-isolated suspects, Mandima's 422 unseen contacts or the earlier
Ituri access cut-off cost the count. The frozen suspected-case counters mean the "suspected never
tested" channel still cannot be sized from the *series*; it is visible only through the cascade's
investigation shortfall and the Kabondo and Tshopo isolation failures. The IRC survey measures stated
intentions in one city, not realised ascertainment.

**Chosen distribution — DRC cases `reporting_rate`:** median **0.361**, 50% CI **[0.308, 0.419]**,
90% CI **[0.245, 0.520]** → factor median **2.77×**, 90% **1.92×–4.08×**.

*Construction, by hand.*

* **Base — three-way weighted blend.**
  0.40 × 0.34 + 0.22 × 0.4743 + 0.38 × 0.333
  = 0.136000 + 0.104346 + 0.126540 = **0.366886**.
  (0.40 × 0.34 = 0.136; 0.22 × 0.4743 = 0.104346; 0.38 × 0.333 = 0.126540;
  0.136 + 0.104346 = 0.240346; + 0.126540 = 0.366886.) Weights sum to 1.00 ✓.
  Last week's base was 0.25 × 0.46 + 0.18 × 0.4755 + 0.57 × 0.333 = **0.390400**. The movement is
  **−0.0235**, of which essentially all is the **deck's own revision from 0.46 to 0.34**: holding last
  week's weights and changing only the deck value would give
  0.25 × 0.34 + 0.18 × 0.4755 + 0.57 × 0.333 = 0.085 + 0.085590 + 0.189810 = **0.360400**, i.e. the
  value revision alone is **−0.030**, and the reweighting towards the (now fresher, but still lowest)
  deck and the (slightly higher) model gives back **+0.0065**.
* **Detection-side term — reset, and the reset is stated.** The cumulative field term stood at
  **−0.010**, built up week by week to express the judgement that the field indicators were worse than
  the then-current 46% level anchor implied. **That judgement has now been confirmed and absorbed into
  the base**: WHO's own estimate came down to 34%. Continuing to carry the whole historic term against
  the new base would double-count the same evidence. I therefore **reset the field term and re-score it
  over the window since the deck's data cut only, 3–18 December**.
  Over that window the adverse side contains: the investigation shortfall, which opened on 9 December
  and **deepened** (90.11% → 82.99%; **838 validated suspects uninvestigated since 9 December**,
  335 + 503); national follow-up of listed contacts down 80.91% → **75.62%** with **North Kivu at
  65.6–70.2%** and **Beni at 32% on 17 December**; listing depth down a further 8.1%; **the 16–17
  December fire-bombing of the Beni treatment centre**, the third attack on it in 40 days; **11
  un-isolated suspected cases at Kabondo**; and the earlier Ituri access cut-off with testing
  prevented. The favourable side contains: the alert net widening 4.4% while cases/day fell 8.1%,
  100% verification on every day, transfers up on both denominators, deaths decelerating relative to
  cases for a second week, and continued geographic contraction. The IRC Beni survey is **not** counted
  here, because its fieldwork (18–26 November) pre-dates the deck's data cut and is better read as
  corroboration of the level the deck now reports than as a post-cut change.
  **I score the 3–18 December window at −0.006.** The judgement rests on the same asymmetry as previous
  rounds: the favourable items are about *processing and classifying* the people who already present,
  while the strongest adverse items bear on *reaching the people who do not*. I keep it small because
  part of the investigation shortfall may be same-day pending (delay, which belongs to the other task)
  rather than permanent non-investigation, and because the alert-net and transfer movements are genuine
  mechanical arguments in the other direction.
* **Result.** 0.366886 − 0.006 = **0.360886 ⇒ 0.361** (factor 1/0.361 = 2.7701 ⇒ **2.77×**).

The median therefore moves **down by 0.019**, of which **−0.0235** is the base (overwhelmingly WHO's
own downward revision) and **+0.0045** is the net of resetting the historic field term (+0.010) and
re-scoring the post-cut window (−0.006).

*Three independent cross-checks on the chosen median.*
1. **The deck's own provinces, applied to the current caseload.** 8,698 / 0.48 = 18,120.8;
   4,104 / 0.25 = 16,416.0; 614 / 0.62 = 990.3; the ~150 cases in all other provinces at Tshopo's 0.43
   = 348.8. Total true cases **35,876**; 13,566 / 35,876 = **0.3781** (35,876 × 0.378136 = 13,566.0 ✓).
   So the deck's *provincial* fits aggregate to ≈0.378, above its *national* fit of 0.34. My 0.361 sits
   between the two — deliberately.
2. **A reader who rejected the deck entirely** and put its weight on the stale consensus would sit at
   0.78 × 0.333 + 0.22 × 0.4743 − 0.006 = 0.259740 + 0.104346 − 0.006 = **0.35809** (2.79×), almost
   exactly my median — because the deck has converged on the consensus. That is the clearest single
   illustration of why this round's uncertainty is lower than last round's.
3. **A reader who took the deck's alternative single fit (0.40)** would sit at
   0.40 × 0.40 + 0.22 × 0.4743 + 0.38 × 0.333 − 0.006 = 0.160 + 0.104346 + 0.126540 − 0.006 =
   **0.384886** (2.60×), which lands at about the **hi30** of the ladder below.

*Intervals.* The 50% interval **[0.308, 0.419]** spans from below the WHO deck's headline (0.34, which
lands at about the 30th percentile) to just below the epiforecasts centre (0.474, at about the 83rd).
The **90% interval is [0.245, 0.520]**, absolute width **0.275** against 0.296 last week and relative
width **0.275 / 0.361 = 0.762** against 0.779 — **deliberately a little narrower**. Four traceable
reasons for narrowing: (i) **both level anchors were refreshed**, and the 0.333-versus-0.46 split that
drove the width for four months has closed to 0.333-versus-0.474; (ii) the deck's data cut improved
from 34 to **16 days** and the model's from 8 to **6 days**; (iii) the model's convergence improved on
both the joint and exports fits; (iv) the deck's record itself states the two independent approaches are
"now close". Four traceable reasons it does not narrow further: (i) the **same WHO series moved 12
points in one month**, which is direct evidence of estimation instability; (ii) the deck's own two
national fits differ by **6 points** (34% and 40%); (iii) the deck's sub-national ordering no longer
matches the CFR ordering for Nizi; (iv) the investigation shortfall remains **ambiguous in kind**
between permanent non-investigation and same-day pending, and no in-repo source quantifies the cost of
the December security events. The lower tail reaches **0.245 (4.08×)**, keeping the WHO 4× reading
(0.250) inside the 5th percentile and leaving room for the possibility that Nord-Kivu's 25% and
Butembo's 20% are more representative nationally than the deck's national fit. The upper tail reaches
**0.520 (1.92×)**, placing the epiforecasts 30% upper (0.5195) exactly at the 95th percentile; it stops
well short of the model's 90% upper (0.675) because that figure is for infections and no field measure
supports it.

*Distribution shape, so the ladder is reproducible.* A two-sided lognormal about the median 0.361 with
left scale σ_L = ln(0.361/0.245)/1.6449 = 0.387620/1.6449 = **0.235650** and right scale
σ_R = ln(0.520/0.361)/1.6449 = 0.364951/1.6449 = **0.221868**, evaluated at the standard normal
quantiles z = 0.1257, 0.2533, 0.3853, 0.5244, 0.6745, 0.8416, 1.0364, 1.2816, 1.6449. Worked examples:
lo50 = 0.361 × exp(−0.6745 × 0.235650) = 0.361 × exp(−0.158946) = 0.361 × 0.853043 = **0.308**;
hi50 = 0.361 × exp(0.6745 × 0.221868) = 0.361 × exp(0.149650) = 0.361 × 1.161427 = **0.419**;
hi80 = 0.361 × exp(1.2816 × 0.221868) = 0.361 × exp(0.284346) = 0.361 × 1.328893 = **0.480**;
lo90 = 0.361 × exp(−1.6449 × 0.235650) = 0.361 × exp(−0.387620) = 0.361 × 0.678670 = **0.245** ✓;
hi90 = 0.361 × exp(1.6449 × 0.221868) = 0.361 × exp(0.364951) = 0.361 × 1.440443 = **0.520** ✓.

**Implied true cumulative cases (context only):** 13,566 / 0.361 = **≈37,580**
(0.361 × 37,579 = 13,566.0); 50%: 32,380–44,050 (0.419 × 32,377 = 13,566.0;
0.308 × 44,045 = 13,565.9); 90%: 26,090–55,370 (0.520 × 26,088 = 13,565.8;
0.245 × 55,371 = 13,565.9). For context, the epiforecasts dev build's own 30% CrI for infections is
25,429–30,796 and its 90% is 19,562–40,869 on a 12 December cut, so my median still sits above its 30%
upper — the consequence of weighting the deck's 34% and the institutional 3× consensus at 0.78
combined. The deck's own national implication is 13,566 / 0.34 = **39,900**, above my median.

---

## 5. DRC — deaths

| Signal | Arithmetic / value | Direction, magnitude |
|---|---|---|
| **Community-death share jumped back up, and now sits above the external statement** | INSP daily community/total confirmed deaths, 13–18 Dec: 29/36, 26/43, 19/32, 20/31, 14/26, 22/33 ⇒ **130 / 201 = 64.68%** (201 × 0.6468 = 130.0), against **59.02%** last week. Fourteen-day: (157+130)/(266+201) = **287 / 467 = 61.46%** (467 × 0.6146 = 287.0), essentially flat against last week's 61.05%. The **WHO DG's "six in ten"** was repeated by Africanews/AP/AFP on 20–21 December, so the one-week internal measure is now **4.7 points above** the external statement | **Adverse on level, and volatile** — mechanically a *higher* observed community share lowers the funnel's r_D; the three successive one-week values 63.2%, 59.0%, 64.7% show the input is noisy |
| **Death alerting fell, but roughly in step with deaths** | National death alerts 171+118+160+166+134+145 = **894** (171+118 = 289; +160 = 449; +166 = 615; +134 = 749; +145 = 894) ⇒ **149.0/day** against 170.6 (**−12.7%**), while confirmed deaths/day fell **11.4%**. Death alerts per confirmed death **894 / 201 = 4.448** against **4.489** (**−0.9%**). Death-alert share of all alerts **894 / 30,240 = 2.96%** against 3.54% | **Mixed** — per-day sharply down, per-death flat; see the convention note below |
| **Post-mortem swab coverage of alerted deaths improved markedly** | **Ituri (all 6 days):** alerts 75+43+82+80+82+75 = **437** (75+43 = 118; +82 = 200; +80 = 280; +82 = 362; +75 = 437), swabs 68+38+62+69+68+63 = **368** (68+38 = 106; +62 = 168; +69 = 237; +68 = 305; +63 = 368) ⇒ **84.21%** (437 × 0.8421 = 368.0), against 73.78%. **Nord-Kivu (3 of 6 days with a usable swab total — 13, 16, 17 Dec):** alerts 85+87+83 = **255**, swabs 76+78+75 = **229** ⇒ **89.80%** (255 × 0.898 = 229.0), against 85.66%. **Combined: 597 of 692 = 86.27%** (692 × 0.8627 = 597.0), against **79.77%** ⇒ ratio **×1.0815** | **Up, moderate-strong** |
| **Burial realisation improved in Ituri, slipped in North Kivu** | Ituri burials/alerts: (63+38+66+64+66+56)/437 = **353 / 437 = 80.78%** (437 × 0.8078 = 353.0), against 70.61%. Nord-Kivu (5 days with burial counts — 13, 15, 16, 17, 18 Dec): (70+45+91+57+78)/(85+63+87+83+90) = **341 / 408 = 83.58%** (408 × 0.8358 = 341.0), against 87.29%. **Combined 694 / 845 = 82.13%** (845 × 0.8213 = 694.0), against **79.53%** | **Up, small-moderate** |
| **Both burial-pillar strikes ended, but one ran inside the anchor window** | The **Beni safe-and-dignified-burial pillar strike over three months of arrears was lifted on 14 December**; INSP records on **14 and 15 December** that burial activities in North Kivu were "disrupted at Beni by the strike of the providers", so two of the six anchor days carried a degraded Beni burial chain. The Bunia stoppage of 7–9 December is now closed | Mixed — resolution favourable, two degraded days inside the window |
| **A THIRD direct measurement of the inside/outside split, and it is adverse** | INSP's North Kivu death-alert origin split on three days: **15 Dec 27 community / 26 health-care establishments / 10 treatment or transit centres (of 63)**; **16 Dec 31 / 52 / 4 (of 87)**; **17 Dec 23 / 49 / 11 (of 83)**. Totals **81 / 127 / 25 of 233** ⇒ community **34.76%**, ordinary health establishments **54.51%**, **treatment or transit centres only 10.73%** (233 × 0.1073 = 25.0). The funnel's inside leg assumes near-complete capture over 1 − s ≈ **16–18%** of deaths; the only direct measurements say **12.5%** (5 Dec) and now **10.73%** (15–17 Dec) | **Down, moderate-strong** — and the 54.5% in ordinary health establishments is a compartment the two-compartment funnel cannot represent |
| **Tshopo's death chain still produces almost nothing** | **14 Dec: 11 community burial alerts (5 Makiso, 3 Tshopo, 3 Kabondo), no swab and no safe burial carried out**, morgue blockages unresolved. **16 Dec: three alerts.** **18 Dec: 12 alerts plus 8 carried over, no safe burial carried out, one post-mortem swab at Kabondo, 11 swab failures, 8 alerts postponed** | **Down, moderate-strong** |
| **North Kivu's postponement backlog persists near 100 a day** | Alerts postponed to the following day: **78 (13 Dec), 99 (15 Dec), 96 (16 Dec), 110 (17 Dec)**, with 108 carried into 19 December. The received-alert denominator therefore understates the real workload, and the backlog is not clearing | Down, moderate |
| **Named, countable failures of the burial/swab chain continue daily** | Ituri swab failures **5 (13 Dec), 3 (14 Dec), 9 (15 Dec), 3 (16 Dec), 3 (17 Dec), 9 (18 Dec)**; North Kivu **2 failures with two bodies unswabbed at Musienene and Vuhovi and two not secured at Kalunguta (13 Dec)**, **one body not secured at Kalunguta after refusal of the body bag (14 Dec)**, 2 failures (17 Dec) | **Down, moderate** — permanent-loss channels, individually small but recurring every single day |
| **Post-mortem samples remain more often positive than samples from the living** | North Kivu, days with both figures: **14 Dec deaths 26% (14 of 54) against new samples from the living 19% (25 of 133)**; **15 Dec deaths 17% (8 of 46) against 11% (19 of 166)**; **18 Dec deaths 26% against new samples 18%**. Enrichment ratios **1.37, 1.55, 1.44**, mean ≈**1.45**, against 1.69 last week | **Down, moderate** — narrower but still material: each unswabbed community death remains a disproportionately likely missed confirmed death |
| **NEW: the Beni treatment centre fire-bombed inside the anchor window** | MSF, 16–17 December: two arson attacks on the MSF Ebola treatment centre and one on a supported health centre; the state transit/treatment centre at Kanzuli-nzuli and the Community Epidemic Response Committee office also targeted, the latter partly burned. Beni carries **948 of the 6,800 confirmed deaths (13.9%)** and the highest zone CFR of the large zones (65.7%) | **Down, moderate** |
| **Independent external measurement of death under-ascertainment, unchanged** | **Reuters satellite grave-count (23 Nov):** Bunia excess deaths **>1,000 in early November against an official Bunia Ebola toll of 707** ⇒ if *all* excess were Ebola, Bunia's death reporting rate would be **707/1,000 = 0.707**, higher to the extent part of the excess is indirect. **Mongbwalu: largest cemetery alone 25% above the official >350 toll (≈437), plus several hundred further graves across seven other cemeteries** ⇒ a Mongbwalu reporting rate of roughly **0.35–0.47**. Not refreshed this week | **Mixed, strong** — anchors the distribution rather than shifting it |
| **Standing structural evidence, unchanged** | National *suspected deaths* frozen at **91 since 11 July**; the **Mongbwalu / CECA-20 record review** found **45 community deaths (26 + 19) never notified at all**; the **Bankoko (Bunia)** cluster of 26 deaths explicitly not confirmed; Butembo's night-time clandestine burials; Reuters' field reporting that many patients were buried without ever being tested and that Mongbwalu's transient miners often had no local relatives to declare their deaths; the Mandima chief medical officer's **511 deaths against INSP's 401 at the anchor** with **more than 300 (58.7%) in the community**; the IRC-cited **WHO figure that 86% of North Kivu Ebola deaths occur in communities**; WHO's July finding that **92.3%** of 430 investigated confirmed deaths occurred in the community or before admission; the external claim that **~90% of deaths now receive safe burials** (no denominator, no as-of date) | Down (net), unchanged |
| **CFR structure (§3)** | r_D / r_C ≈ **1.302** (0.97–1.68); WHO's own IHR EC assessment treats deaths as the **more reliably ascertained** stream | Deaths better ascertained than cases, moderately |

**Bottom-up funnel, recalibrated to the observed 64.68% community share.** Let s = true share of deaths
occurring outside designated treatment/transit centres, c = capture there, capture inside = 0.95. Then
r_D = s·c + 0.95(1−s), and the *observed* share outside, s·c / r_D, must equal **0.6468**.

*Last week's implied parameters, re-derived from last week's chosen point* (r_D = 0.477, observed share
0.5902):
s·c = 0.5902 × 0.477 = **0.281525**; 0.95(1−s) = 0.4098 × 0.477 = **0.195475**
⇒ 1−s = 0.195475 / 0.95 = 0.205763 ⇒ **s = 0.794237**, **c = 0.281525 / 0.794237 = 0.35446**
(check 0.794237 × 0.35446 = 0.281525; 0.281525 + 0.195475 = 0.477000 ✓).

*Capture-change conventions this week.* The two legs of community capture, c = P(alerted) ×
P(swabbed | alerted), again moved in opposite directions: swab coverage **×1.0815**; alerting **down**.
**Neither alerting basis is clean this week**: deaths/day fell 11.4%, so the *alerts-per-day* basis
(×0.8734) penalises the leg for a real fall in deaths, while the *alerts-per-confirmed-death* basis
(×0.9909) has as its denominator the very quantity being corrected. I therefore take the **geometric
mean, ×0.930** (√(0.8734 × 0.9909) = √0.865452 = 0.9303), and state it here rather than burying it.
Three branches:

* **×1.0058** — both legs: swab ×1.0815 × alerting ×0.930 = 1.005795. The branch I would defend as
  closest to the truth.
* **×1.0815** — measured swab coverage only (second leg).
* **×1.00** — flat, the midpoint convention, carried for continuity with every previous round.

Branches. From s·c / [0.95(1−s)] = 0.6468 / 0.3532 = **1.831257** (0.3532 × 1.831257 = 0.646800 ✓)
⇒ s·c = 0.95 × 1.831257 (1−s) = **1.739694 (1−s)**, so s = 1.739694 / (c + 1.739694):

* **(b) c × 1.0058 = 0.356514:** s = 1.739694 / 2.096208 = **0.829924**;
  r_D = 0.356514 × 0.829924 + 0.95 × 0.170076 = 0.295879 + 0.161572 = **0.4575**
  (check 0.295879 / 0.457451 = 0.6468 ✓).
* **(d) c × 1.00 = 0.354460:** s = 1.739694 / 2.094154 = **0.830738**;
  r_D = 0.354460 × 0.830738 + 0.95 × 0.169262 = 0.294463 + 0.160799 = **0.4553**
  (check 0.294463 / 0.455262 = 0.6468 ✓).
* **(c) c × 1.0815 = 0.383349:** s = 1.739694 / 2.123043 = **0.819434**;
  r_D = 0.383349 × 0.819434 + 0.95 × 0.180566 = 0.314129 + 0.171538 = **0.4857**
  (check 0.314129 / 0.485667 = 0.6468 ✓).

**Combining the branches by convention, equal weight:**

| Convention | Branch | r_D |
|---|---|---|
| Both legs (swab ×1.0815 × alerting ×0.930) | (b) | **0.4575** |
| Flat capture (×1.00) | (d) | **0.4553** |
| Measured swab coverage only (×1.0815) | (c) | **0.4857** |

→ (0.457451 + 0.455262 + 0.485667)/3 = 1.398380/3 = **0.4661**.
All branches imply **s ≈ 0.819–0.831** and **c ≈ 0.354–0.383** — community-leg capture of a little under
two-fifths, consistent with combined all-alert swab coverage of 86% times a materially incomplete
*alerting* of community deaths, and with the WHO-cited **86%** latent North Kivu community share and
WHO's July **92.3%**.

**Honest note on the funnel's construction, with this round's decomposition.** The funnel is
*recursively calibrated*: s and c are re-derived each week from the previous week's chosen r_D, so part
of its movement is inheritance rather than information. The funnel fell **0.4921 → 0.4661 (−0.0260)**.
Decomposing by hand, on the flat branch:
* **Inheritance ≈ −0.0172.** Running the flat branch at this week's share but with *last* week's
  inherited c (0.370746) gives s = 1.739694/2.110440 = 0.824328,
  r_D = 0.305619 + 0.166888 = **0.472507**, against 0.455262 with the new inherited c (0.354460).
  **This is the largest inheritance term in the series**, because last week's chosen point (0.477) sat
  0.0151 *below* last week's funnel (0.4921) — the −0.018 community-leg adjustment — so re-deriving c
  from the chosen point pulled c down from 0.3707 to 0.3545. **Roughly half of last week's explicit
  adjustment has been absorbed into this week's funnel.**
* **Observed-share effect ≈ −0.0217.** Running the flat branch with this week's c but *last* week's
  share 0.5902 reproduces last week's chosen point exactly, 0.477000, against 0.455262.
* **Capture measurement ≈ +0.0109**, the mean of the three branches' deviation from the flat value
  (0.466127 − 0.455262).
* Check: flat-branch change −0.038981 (0.494243 → 0.455262) + branch-spread change +0.012975
  (−0.00211 → +0.010865) = **−0.026006** ✓, matching 0.4921 → 0.4661.

So this round's funnel fall is **about two-fifths inheritance and three-fifths a measured rise in the
observed community-death share**, partly offset by genuinely improved swab coverage. The large
inheritance term is the reason I reduce the explicit community-leg adjustment below (double-counting
would otherwise occur).

**Chosen distribution — DRC deaths `reporting_rate`:** median **0.458**, 50% CI **[0.385, 0.535]**,
90% CI **[0.300, 0.670]** → factor median **2.18×**, 90% **1.49×–3.33×**.

*Construction, by hand.* Two constructions, equally weighted, as in previous rounds:

* **CFR link:** r_D = (φ_r / φ_t) × r_C = 1.302 × 0.361 = **0.4700** (1.302 × 0.361 = 0.470022).
* **Funnel, convention-weighted:** **0.4661**.
* **Equal blend:** (0.4700 + 0.4661)/2 = 0.9361/2 = **0.46805**.
* **Community-leg adjustment, −0.010 (reduced from −0.018, and why).** The *structural reason* for the
  adjustment is unchanged and was **strengthened** this week: the funnel's inside-capture leg assumes
  near-complete capture over 1 − s ≈ **17%** of deaths, while the only direct measurements in the repo
  put **12.5%** (North Kivu, 5 December) and now **10.73%** (North Kivu, 15–17 December, 25 of 233
  death alerts from treatment or transit centres) of managed deaths inside designated centres — and a
  further **54.5%** in ordinary health establishments, a compartment the two-compartment funnel cannot
  represent and where capture is certainly below 0.95. On top of that, Tshopo completed no safe burial
  on 14, 16 or 18 December, North Kivu's postponement backlog sits near 100 a day, Beni's burial chain
  was degraded by the provider strike on 14–15 December, the Beni treatment centre was fire-bombed on
  16–17 December, and post-mortem positivity enrichment persists at ≈1.45. Against that: **swab
  coverage rose 79.77% → 86.27% and burial realisation 79.53% → 82.13%**, both burial-pillar strikes
  are now resolved, death alerts per confirmed death are flat, and the Reuters Bunia bound (≳0.71) and
  the external ~90% safe-burial claim stand. **The reduction from −0.018 to −0.010 is not a change of
  view**: it is because **roughly −0.0172 of adjustment has already been inherited into the funnel this
  round** (decomposition above), which is **−0.0086 in the half-weighted blend**. Applying −0.018 again
  on top would double-count almost exactly that amount. −0.010 keeps the net structural penalty close
  to where it has been.
* **Result.** 0.46805 − 0.010 = **0.45805 ⇒ 0.458** (factor 1/0.458 = 2.1834 ⇒ **2.18×**).

The chosen median implies r_D / r_C = 0.458 / 0.361 = **1.2687** (0.361 × 1.2687 = 0.458000), i.e. an
implied φ_t of 0.526 / 1.2687 = **0.4146** (1.2687 × 0.4146 = 0.526003 ≈ 0.526 ✓). That sits **above**
the pooled meta-analytic CI upper (0.402) by 1.3 points and above the best-ascertained-zone eventual
reference (0.4027) by 1.2 points, but comfortably inside the DRC-2012 band (0.34–0.58) and inside the
epiforecasts posterior CFR 90% interval (0.40–0.63), just below its 30% interval (0.48–0.54).
**This remains the round's chief coherence strain, and it eased for a fifth consecutive week** —
0.4489, 0.4320, 0.4261, 0.4198, **0.4146**. Direction of the residual strain: if the pooled
meta-analytic CFR is the better guide to φ_t, the chosen pair still slightly under-states deaths'
relative ascertainment and the death median would belong nearer **0.470** (the CFR-link value), which
sits between hi10 and hi20 below.

*Three sanity checks against external measurements.*
1. **Reuters.** Bunia implies ≳0.707 and Mongbwalu ≈0.35–0.47. Bunia carries 853 of the 6,800 confirmed
   deaths (12.54%) and is the best-covered zone. A crude two-group mix — 40% of true deaths in
   Bunia-like settings at 0.70 and 60% in periphery-like settings at 0.42 — gives
   0.40 × 0.70 + 0.60 × 0.42 = 0.280 + 0.252 = **0.532**; a 30/70 mix gives
   0.30 × 0.70 + 0.70 × 0.40 = 0.210 + 0.280 = **0.490**. My 0.458 sits below both, the conservative
   side, consistent with Reuters' own statement that its Bunia estimate is conservative.
2. **The new WHO deck, applied through the CFR link province by province** (rough, using a flat
   provincial φ_t of 0.40 and each province's own censoring-adjusted CFR of roughly 0.50 in Ituri and
   0.60 in Nord-Kivu): Ituri r_D ≈ 1.25 × 0.48 = 0.60; Nord-Kivu r_D ≈ 1.50 × 0.25 = 0.375; others
   ≈ 0.50. National r_D = 6,800 / (4,159/0.60 + 2,341/0.375 + 300/0.50)
   = 6,800 / (6,931.7 + 6,242.7 + 600) = 6,800 / 13,774.4 = **0.494**. Above my median, at about the
   **hi40** of the ladder below. This is a crude check (flat φ_t, reported-death provincial split) and
   is not used to move the median, but it is the second check this round pointing upward.
3. **The adverse three-compartment variant.** If the North Kivu alert split is read literally — true
   share inside designated centres = 10.73%, everything else (home *and* ordinary health
   establishments) in the low-capture leg — then r_D = 0.95 × 0.1073 / (1 − 0.6468) = 0.101935 / 0.3532
   = **0.2886**, with c = 0.6468 × 0.2886 / 0.8927 = **0.209**. I judge this **too harsh**, because
   deaths in ordinary health establishments are far more likely to be alerted and swabbed than deaths at
   home, and the alert stream itself shows 54.5% coming from those establishments. It is placed **just
   outside the 5th percentile** of the distribution below, which is the intended correspondence.

*Intervals.* 90% width **0.370** in absolute terms (0.670 − 0.300), relative width
0.370 / 0.458 = **0.808**, against **0.765** last week — **deliberately wider**, and now wider than the
case metric for the first time since mid-November, which is the reverse of last week and reflects the
week's evidence rather than a change of method. Four traceable reasons for widening: (i) **the observed
community-death share jumped 5.7 points in one week** (63.2% → 59.0% → 64.7%), showing the funnel's
single most important input is noisy at a one-week resolution, and the one-week value now sits 4.7
points above the WHO DG's "six in ten"; (ii) **funnel inheritance was the largest in the series
(−0.0172)**, so the estimate is more recursive this round than last; (iii) **the three-compartment
reading of the North Kivu alert split implies r_D as low as 0.289**, a genuinely measured adverse
variant that must sit near the lower tail; (iv) **North Kivu's swab coverage is observable on only 3 of
6 days** and its burial denominator is distorted by a ~100-a-day postponement backlog. Against those,
the two constructions differ by only 0.0039 (0.4700 vs 0.4661) — a tighter convergence than last
week's 0.0049 — and swab and burial coverage both rose on measured data; that argues for narrowing and
is why the widening is 4 points of relative width rather than more. The 50% interval
**[0.385, 0.535]** contains every funnel branch (0.4553–0.4857), the CFR link (0.4700), the 14-day-share
funnel variant (0.4674, computed as a sensitivity: with share 0.6146 the flat branch gives
s = 1.514984/1.869444 = 0.810392 and r_D = 0.287251 + 0.180128 = 0.467379) and the Reuters 30/70 mix
(0.490). The lower tail reaches **0.300**, accommodating a world in which Mongbwalu-like
under-ascertainment, the CECA-20 never-notified deaths, the Butembo clandestine burials, the Bankoko
cluster and the WHO-cited 86%/92.3% latent community shares are typical of the periphery, and leaving
the 0.289 three-compartment variant just outside. The upper tail reaches **0.670**, below the Reuters
Bunia bound (0.707) — a national reporting rate at the level of the best-covered zone was never
plausible — but above the Reuters 40/60 mix (0.532) and the deck-based provincial check (0.494).

*Distribution shape, so the ladder is reproducible.* A two-sided lognormal about the median 0.458 with
σ_L = ln(0.458/0.300)/1.6449 = 0.423087/1.6449 = **0.257213** and
σ_R = ln(0.670/0.458)/1.6449 = 0.380409/1.6449 = **0.231265**, at the same z-grid. Worked examples:
lo50 = 0.458 × exp(−0.6745 × 0.257213) = 0.458 × exp(−0.173490) = 0.458 × 0.840726 = **0.385**;
hi50 = 0.458 × exp(0.6745 × 0.231265) = 0.458 × exp(0.155988) = 0.458 × 1.168811 = **0.535**;
hi80 = 0.458 × exp(1.2816 × 0.231265) = 0.458 × exp(0.296389) = 0.458 × 1.345994 = **0.616**;
lo90 = 0.458 × exp(−1.6449 × 0.257213) = 0.458 × exp(−0.423087) = 0.458 × 0.655022 = **0.300** ✓;
hi90 = 0.458 × exp(1.6449 × 0.231265) = 0.458 × exp(0.380409) = 0.458 × 1.462882 = **0.670** ✓.

**Implied true cumulative deaths (context only):** 6,800 / 0.458 = **≈14,850**
(0.458 × 14,847 = 6,799.9); 50%: 12,710–17,660 (0.535 × 12,710 = 6,799.9;
0.385 × 17,662 = 6,799.9); 90%: 10,150–22,670 (0.670 × 10,149 = 6,799.8;
0.300 × 22,667 = 6,800.1).

---

## 6. Why the two metrics differ

**Deaths remain better ascertained than cases (r_D 0.458 > r_C 0.361, ratio 1.2687), and the gap widened
slightly again from 1.2553.**

* **Mechanism.** Deaths are discrete, visible events that trigger a dedicated pillar: across the two
  epicentre provinces **86.27%** of alerted deaths were swabbed on the days with a usable total
  (89.80% in Nord-Kivu), **82.13%** of alerted deaths received a safe and dignified burial, and the
  death-alert stream is where **64.68%** of confirmed deaths are found. Mild and moderate survivors, by
  contrast, never present: at the anchor only **3,815 recoveries** against **6,800 deaths** among
  13,566 reported cases, with **2,951 cases (21.75%)** carrying no recorded outcome. The IRC Beni
  survey puts a number on the case-side mechanism for the first time: **only 14.4%** would call the
  alert line and **44.7%** had delayed or avoided care — reluctance that applies far more weakly to a
  death, which a burial team must handle whether or not the family called anyone.
* **Quantified by the elevated apparent CFR.** Crude **50.13%** / censoring-adjusted **52.6%** against
  **37.18%** in Bunia, **38.38%** in Nizi and **39.57%** in Rwampara (un-censored: 39.02%, 40.28%,
  41.52%), and against the labelled **32.8% (25.8–40.2)** pooled, **31.4% / 25.1%**
  under-ascertainment-adjusted and **25–36% / 34–58%** historical benchmarks ⇒ r_D/r_C ≈ **1.302**
  before the funnel pulls the chosen value to **1.2687**.
* **Independently endorsed in direction.** The WHO Secretariat's IHR EC assessment uses mortality
  rather than cases as its growth indicator precisely because of "higher relative ascertainment of
  fatal outcomes".
* **The zone-level cross-check now sits ABOVE my chosen ratio — a change this week.** The Reuters
  grave-count implies Bunia's *death* reporting rate is at least ~0.707, while the new WHO deck puts
  Greater Bunia's *case* detection at **0.46 (0.43–0.49)**, down from 0.55 — a zone-level ratio of
  about **0.707 / 0.46 = 1.54**, well above my national 1.2687 and above the CFR-link bound of 1.302.
  Last week the same check gave 1.29 and bracketed my ratio from above and below; now it points
  **upward only**. Direction of the residual strain: deaths may be relatively better ascertained than
  my chosen pair implies.
* **Why the gap widened, 1.2553 → 1.2687.** Both sides fell, the case side further. The case side fell
  0.380 → 0.361 almost entirely on WHO's own downward revision of national ascertainment from 46% to
  34%. The death side fell 0.477 → 0.458, because the funnel fell on a measured rise in the observed
  community-death share and on the inheritance of last week's adjustment, only partly offset by
  genuinely improved swab and burial coverage. The widening is the sum of two independently justified
  moves, not a modelling choice.
* **Bounded on both sides.** The ratio is held far below the zone-derived crude-to-crude value (1.348)
  and the frontline-worker value (3.16), because those subgroups get earlier and better care, and it is
  bounded below by the epiforecasts posterior CFR, which — by bracketing the observed CFR — would imply
  a ratio of about **0.97–1.10**. The documented late-presentation pathway (the WHO DG attributing the
  six-in-ten community deaths to difficulty finding and treating patients in time; the IRC's 44.7%
  delaying or avoiding care; Kisangani's malaria misattribution and self-medication) is a further reason
  not to push the ratio higher: part of the excess CFR is real mortality caused by patients arriving at
  an irreversible stage, not missed mild cases.

**Joint coherence check.** The implied eventual true CFR at any quantile pair is
φ_r × (r_C / r_D) — the censoring factor cancels. At the medians: 0.526 × (0.361 / 0.458) =
0.526 × 0.788210 = **41.46%**. Equivalently, implied true cumulative deaths 14,847 over implied true
cumulative cases 37,579 = 39.51% crude, un-censored 0.395088 / 0.952953 = **41.46%** ✓.
At the 50% bounds: (r_C 0.308, r_D 0.385) → 0.526 × 0.800000 = **42.08%**;
(0.419, 0.535) → 0.526 × 0.783178 = **41.20%**. At the joint extremes:
(0.245, 0.300) → 0.526 × 0.816667 = **42.96%**; (0.520, 0.670) → 0.526 × 0.776119 = **40.82%**.
Every combination sits in a **40.8–43.0%** eventual band — inside the labelled 34–58% DRC-2012 band,
inside the 23.5–65.7% span of in-repo zone observations, below the epiforecasts posterior CFR 30%-CrI
lower (0.48) and inside its 90% interval (0.40–0.63). The median combination remains **above** the
pooled meta-analytic CI upper (40.2%) by 1.3 points, down from 1.8 points last week; the lower end of
the band (40.82%) now sits only 0.6 points above it.

---

## 7. Implied corrected totals (context only — the CSV reports rates and factors)

| Metric | Anchor (18 Dec) | Median true | 50% range | 90% range |
|---|---|---|---|---|
| Confirmed cases | 13,566 | ≈37,580 | 32,380 – 44,050 | 26,090 – 55,370 |
| Confirmed deaths | 6,800 | ≈14,850 | 12,710 – 17,660 | 10,150 – 22,670 |

Arithmetic: 0.361 × 37,579 = 13,566.0; 0.419 × 32,377 = 13,566.0; 0.308 × 44,045 = 13,565.9;
0.520 × 26,088 = 13,565.8; 0.245 × 55,371 = 13,565.9. 0.458 × 14,847 = 6,799.9;
0.535 × 12,710 = 6,799.9; 0.385 × 17,662 = 6,799.9; 0.670 × 10,149 = 6,799.8;
0.300 × 22,667 = 6,800.1.

These are **not** forecasts of future reported counts and belong to no other task's output.

---

## 8. Comparison with the prior forecast, and what changed

The prior in-repo estimate (`forecasts/underreporting/2026-12-15.csv`, anchor 2026-12-12) gave case
`reporting_rate` median **0.380** (90% 0.248–0.544) and death median **0.477** (90% 0.330–0.695).
Underreporting is not directly observable, so there is no outturn to score against; what can be done is
to state what the week's evidence did to each component.

* **The prior's single largest stated uncertainty resolved — against the prior's median.** Last week's
  §9 opened with: "The case-side level split is unresolved and is the dominant uncertainty, and it got
  staler. A WHO briefing deck (46%, 34 days stale, a fifth week unrefreshed) … sits against a WHO
  Secretariat triangulation (25–33%) … with no source reconciling them." **This week the deck itself
  reconciled them, by moving to 34% (33–36%).** The in-repo record states the revision explicitly and
  computes the new multiplier as about 2.9. The prior's choice to keep the majority weight on the
  stale institutional 3× consensus is, in retrospect, the call that held up; the prior's residual 0.25
  weight on 0.46 is the part that did not.
* **I raised the deck's weight sharply (0.25 → 0.40) rather than keeping it low.** Last week I wrote
  that I would "not keep shaving the deck indefinitely on staleness alone". The deck is now 16 days
  rather than 34 days behind the anchor and has moved towards the field evidence, so the staleness
  argument has gone and the weight goes up. I stop at 0.40 because the same series moved 12 points in
  one month and because its own two national fits differ by 6 points.
* **I raised epiforecasts (0.18 → 0.22)** because it was re-run to a 12 December cut with materially
  better convergence (exports fit R-hat 1.75 → 1.12, bulk ESS 6 → 16; joint bulk ESS 58 → 99).
* **I cut the stale consensus (0.57 → 0.38)** — not because it was contradicted but because it was
  corroborated by a fresher product that now carries the same view, and leaving the majority weight on
  both would double-count.
* **I reset the cumulative detection-side field term, and said so.** The term stood at −0.010 and
  existed to express "the field is worse than the 46% anchor implies". That view is now inside the
  base. Carrying the term forward unchanged would double-count. I re-scored only the window since the
  deck's data cut (3–18 December) and arrived at **−0.006**.
* **A new adverse channel was quantified for the first time.** The IRC Beni household survey (44.7%
  delaying or avoiding care; **14.4% would call the alert line**; 51.5% self-presenting without calling)
  is the first measured care-seeking datum in the repo. Because its fieldwork closed on 26 November,
  before the deck's 2 December cut, I treat it as corroboration of the level the deck now reports
  rather than as a post-cut deterioration — but it is the best available explanation of *why* the deck
  came down.
* **On deaths, the prior's main favourable development reversed.** The prior leaned on a community-death
  share that had fallen to 59.02% and been corroborated at "six in ten". This week the one-week share
  rose to **64.68%**, 4.7 points *above* the external statement, while the fourteen-day share held at
  61.46%. I did not switch to the fourteen-day basis — that would have been choosing the convention
  that gives the higher answer — but I widened the death interval to reflect the demonstrated
  volatility and reported the fourteen-day variant (0.4674) as a sensitivity inside the 50% interval.
* **A methodological change on the alerting leg, stated rather than buried.** Last week I switched from
  the alerts-per-confirmed-death basis to alerts-per-day because deaths were falling. This week deaths
  fell 11.4% and death alerts fell 12.7%, so the per-day basis now over-penalises and the per-death
  basis under-penalises. I take the **geometric mean (×0.930)**. This changes branch (b) from 0.4341
  (per-day basis) to **0.4575**.
* **I cut the community-leg adjustment from −0.018 to −0.010, and the reason is arithmetic, not a change
  of view.** The funnel's inheritance term this round was **−0.0172**, the largest in the series,
  because last week's chosen point sat 0.0151 below last week's funnel. Roughly half of last week's
  adjustment is therefore already inside this week's funnel; applying it again in full would
  double-count. The structural evidence for the adjustment actually **strengthened**: the North Kivu
  death-alert origin split now gives a third measurement, **25 of 233 (10.73%)** from treatment or
  transit centres, against the funnel's implied ~17%.
* **Interval judgements moved in opposite directions, again, and the reverse of last week.** The case
  90% relative width narrowed 0.779 → **0.762** (both anchors refreshed, the clusters converged, model
  convergence improved). The death 90% relative width widened 0.765 → **0.808** (community share
  volatile and now above the external statement; largest-ever inheritance term; a measured
  three-compartment variant at 0.289; North Kivu swab coverage observable on only half the days).
* **The anchor advanced six days, not seven**, because the 19 December row carries no cumulative case
  or death value. All weekly rates this round are six-day rates and are labelled as such.

---

## 9. Main uncertainties

1. **The level anchors converged, but one of them moved 12 points in a month.** The WHO deck going from
   46% to 34% in four weeks is the strongest single input this round *and* direct evidence that the
   quantity is not stably estimated. If the next deck moves as far again, in either direction, my
   median will be wrong by roughly the same amount. The 90% interval narrowed only modestly for this
   reason.
2. **The investigation shortfall is still ambiguous in kind, and it got bigger.** 503 validated
   suspected cases were not investigated in six days (83.8/day, against 47.9/day last week; 838 since
   9 December). Whether these are permanently lost or merely pending at the report cut-off cannot be
   resolved from the repo. If they are pending, part of my −0.006 field score belongs to the
   late-reporting task; if they are lost, the case median is too high.
3. **No serosurvey, capture–recapture or line-list-completeness study exists in the repo** for this
   outbreak, so no direct measure of case ascertainment exists at all; "true cases" here means true
   symptomatic case-definition cases, not true infections.
4. **The community-death share is volatile at the resolution I use it.** Three successive one-week
   values: 63.2%, 59.0%, 64.7%. The fourteen-day value is much steadier (61.0%, 61.5%) and would give
   r_D ≈ 0.467 rather than 0.455 on the flat branch. I kept the one-week convention for comparability
   and widened the interval instead, but a reader who preferred the fourteen-day basis would sit about
   0.009 higher on the death median.
5. **The funnel's two-compartment structure is contradicted by the only direct measurement, and the
   contradiction is now three-fold.** North Kivu's death-alert origin split puts **10.73%** (25 of 233,
   15–17 December) in treatment or transit centres and **54.51%** in ordinary health establishments,
   against the funnel's implied ~17% inside. A literal three-compartment reading would put r_D at
   **0.289**. I judged that too harsh and placed it just outside the 5th percentile, but if it is
   closer to the truth the death median is materially too high.
6. **The one independent death measurement covers two places and was not refreshed.** Reuters measured
   Bunia and Mongbwalu by satellite and said itself it could not determine whether the undercount
   extends to the rest of eastern Congo. Everything outside those two zones rests on the funnel and the
   CFR link.
7. **The security situation is unquantified for ascertainment.** The Beni treatment centre was
   fire-bombed on 16–17 December for the third time in 40 days, a response-committee office was burned,
   Nord-Kivu's detection is estimated at 25% with Butembo-and-rest at 20%, Beni saw only 32% of its
   contacts on 17 December, Mandima has 422 unseen contacts of which 260 are displaced and 20 were
   never located — and no in-repo source states how many cases or deaths any of it costs. If the effect
   is larger than the −0.006 field term and the −0.010 community-leg adjustment, both medians are too
   high.
8. **The suspected streams remain frozen in the series**, so the "suspected case never tested" channel
   cannot be sized from the CSV at all; it enters only through the cascade (82.99% investigated),
   Tshopo's 12 un-isolated suspects on 16 December and the 11 at Kabondo on 18 December.
9. **Independent weekly verification has lapsed for 33 days** (no WHO external situation report after
   number 27), though the refreshed Member State deck and the exact Actualite.cd match to the anchor
   partly offset this.
10. **A one-unit CSV/narrative discrepancy appeared on 13 December** on both streams, the first in six
    weeks. Immaterial in size (0.007% of cases) but worth watching as a sign that the extraction chain
    is no longer reconciling perfectly.

---

## 10. Self-check

* `reporting_rate` ∈ (0,1] on every row: case ladder 0.245 → 0.520, death ladder 0.300 → 0.670 ✓
* `underreporting_rate` ∈ [0,1) on every row: cases 0.480 → 0.755, deaths 0.330 → 0.700 ✓
* `underreporting_factor` ≥ 1 on every row: cases 1.92 → 4.08, deaths 1.49 → 3.33 ✓
* **Transform coherence, median and every bound.** Cases: 1 − 0.361 = 0.639 ✓; 1/0.361 = 2.7701 →
  2.77 ✓; `underreporting_rate` lo90 = 1 − `reporting_rate` hi90 = 1 − 0.520 = 0.480 ✓;
  `underreporting_factor` hi90 = 1 / `reporting_rate` lo90 = 1/0.245 = 4.0816 → 4.08 ✓;
  `underreporting_factor` lo90 = 1/0.520 = 1.9231 → 1.92 ✓. Interior spot-check: reporting hi40 = 0.406
  → underreporting lo40 = 0.594 ✓, factor lo40 = 1/0.406 = 2.4631 → 2.46 ✓.
  Deaths: 1 − 0.458 = 0.542 ✓; 1/0.458 = 2.1834 → 2.18 ✓; lo90 rate = 1 − 0.670 = 0.330 ✓;
  factor hi90 = 1/0.300 = 3.3333 → 3.33 ✓; factor lo90 = 1/0.670 = 1.4925 → 1.49 ✓. Interior
  spot-check: reporting lo30 = 0.415 → underreporting hi30 = 0.585 ✓, factor hi30 = 1/0.415 = 2.4096 →
  2.41 ✓.
  Every interior bound was produced by the same two transforms applied to the same `reporting_rate`
  ladder, so the three quantities are one distribution per metric, within rounding (rates to 3 dp,
  factor to 2 dp).
* **Ordering** `lo90 ≤ lo80 ≤ … ≤ median ≤ … ≤ hi90` holds on all six rows (checked term by term) ✓
* **Case/death difference justified** from the elevated apparent CFR, the death pillar's measured swab
  (86.27%) and burial (82.13%) coverage, the post-mortem positivity enrichment (≈1.45), the IRC
  care-seeking survey on the case side, WHO's own IHR EC framing and the Reuters/WHO-deck zone-level
  cross-check (§6) ✓
* **6 rows**, header matches the specification exactly, no `horizon` or `days_from_anchor` columns ✓
* **Every CSV value traceable** to §4 and §5: the two medians, the two 90% intervals, the two σ pairs
  and the z-grid generate the full ladder, with worked examples shown ✓
* **Every current-outbreak figure traces to an in-repo file** read this run, named in §1, with the
  anchor verified directly against `data/processed/DRC_numerical_data_daily.csv` and corroborated
  exactly by Actualite.cd (21 December) in `other_findings_summary.json` ✓
