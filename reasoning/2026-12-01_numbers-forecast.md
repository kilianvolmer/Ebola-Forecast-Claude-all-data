# Four-week reported-numbers forecast — 2026 Bundibugyo (BDBV) outbreak, DR Congo

**forecast_date:** 2026-12-01 (pipeline runtime contract)
**Information cutoff:** 2026-12-01T00:00:00Z — only material committed in this repository at that time
**Output:** `/home/user/Ebola-Forecast-Claude-all-data/forecasts/numbers/2026-12-01.csv` (16 rows, DRC only)
**Prior (not copied; scored in §2):** `reasoning/2026-11-24_numbers-forecast.md` + `forecasts/numbers/2026-11-24.csv`.
No `prior_forecasts/` mount this run.

**Headline — the shelf broke upwards, and the break is not a testing artefact.**
On Sunday-ending weeks confirmed cases went **442 → 454 → 480** (per-day 63.14 → 64.86 → 68.57) and
confirmed deaths **239 → 239 → 250**. Crucially the rise came on a **smaller** laboratory
denominator: samples analysed fell **4,239 → 3,669** (605.6 → 524.1/day, −13.5 %) while national
positivity rose **10.71 % → 13.08 %**. Two weeks ago the diagnostic ran the other way (more testing,
collapsing positivity) and I faded the median; the realisation came in at **P69**. The provincial
split is now unambiguous and no longer alternating: **North Kivu 227 → 255 (×1.123, 53.1 % of
national flow)** against **Ituri 199 → 185 (×0.930, 38.5 %)**, with **Beni alone +146 cases and
+89 deaths in nine days**. I therefore **raise the level 444 → 474 cases/week**, **turn the four-week
geometric weekly factor from 0.961 to 0.989** with the **+1 factor above 1** for the first time since
early November, **lower the death-ratio path 0.532→0.520 to 0.519→0.522** (last run's ratio was
~4.6 % too high), **widen σ slightly relative to the mechanical base** because the ensemble's
dispersion rose (0.0584 → **0.0743**) even as the +1 bridge shortened from 9 days to a clean 7, and
**keep the death-reconciliation add-on at +30** in the top quartile only.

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
| `data/processed/DRC_numerical_data_daily.csv` | DRC daily cumulative confirmed cases / deaths / recoveries / suspected-in-isolation, now to **2026-11-29**. New rows since last run: 11-21 **11821/5810/3265/2208**, 11-22 **11886/5832/3282/2124**, 11-23 **11955/5867/3307/1161**, 11-24 **12021/5904/3332/1092**, 11-25 **12089/5943/3349/1248**, 11-26 **12176/5978/3363/1183**, 11-27 **12254/6025/3387/1160**, 11-28 **12318/6056/3406/1222**, 11-29 **12366/6082/3421/1194**. No blank cells, no negative daily step, **no retrospective revision of any earlier cell** (11-20 still 11762/5775, as last run) |
| `data/processed/DRC_numerical_data_daily_metadata.json` | Provenance (INSP sitreps via the INRB-UMIE/BDBV2026-Data GitHub CSVs). GitHub CSV `latest_date` **2026-11-29**, `latest_value` **12366 cases / 6082 deaths / 3421 recoveries / 1194 suspected in isolation**. `insp_fallback` **2026-11-29** = SitRep **N°199** (`SitRep_N199_29-11-2026_corrige_VF.pdf`), `values: {}` (grid indicators found for all four confirmed/recovered/isolation columns), `downloaded_report: false`. **No new `github_parser_conflicts`** — the last logged conflict is still 2026-11-06. Suspected series frozen at 2026-08-04 / 2026-07-11 |
| `data/spread-summaries/spread_summary.json` | Day-by-day INSP narrative to **2026-11-29** (`last_confirmed_case_date 2026-11-29`, status `active`). National new confirmed cases and deaths, with community/intra-CTE splits and provincial splits, for every day 21–29 Nov (§1a(i)–(iii)). **One new health zone entered the series in the window — Kibirizi (Bwito, Rutshuru, North Kivu) — taking the national count to 69 of 178 (38.8 %)**, where it has held since. Anchor-day detail (29 Nov): 48 new confirmed cases, 26 confirmed deaths (14 community + 12 in treatment centres), Ituri (16), Nord-Kivu (31), Tshopo (1), "a 25 % decrease on the previous day", cumulative **12,366 / 6,082**, CFR 49 %. Provincial cumulatives at the anchor: **Ituri 8,265 / 3,904** (CFR 47 %), **North Kivu 3,371 / 1,891** (CFR 56 %); zone level: **Beni 1,112 / 714 (CFR 64 %)**, Rwampara 1,274/486, Bunia 2,210/810, Butembo 369/227, Oicha 186/78, Nizi 910/346, Kyondo 63/28. Ituri carries **280–285 treatment-centre deaths still to be allocated by health zone**, and the **493 confirmed deaths to be allocated** line persists — classification backlogs already inside the national totals |
| `data/npi-summaries/npi_summary.json` | **National samples analysed with positives, by day**: 21 Nov **752/59 (7.8 %)**, 22 Nov **310/65 (17.1 %)**, 23 Nov **505/69 (13.6 %)**, 24 Nov **514/66 (12.4 %)**, 25 Nov **369/68 (13.5 %)**, 26 Nov **750/87 (10.9 %)**, 27 Nov **566/78 (12.1 %)**, 28 Nov **546/64 (11.7 %)**, 29 Nov **419/48 (11.4 %)** — printed positivity, with the explicit qualifier "in the laboratories **transmitting their data**". Alerts: 3,629 (24 Nov), 4,844 (25), 5,004 (26), 4,879 (27), **2,380 (28, only six provinces — North Kivu absent)**, 3,492 (29), all 100 % verified, 263–529 validated as suspected cases (9–12 %). Burial alerts in Ituri 89/74/100/81/76/65 per day on 24–29 Nov against 47/48/69/59/62/60 burials carried out (64–81 %) with **only 5–17 bodies swabbed**; North Kivu 89/77/94/(94+28) alerts against 82/52/92/89 burials with **77 / 1 / all / 79 swabbed**. Patients in isolation or in treatment centres nationally on 26 Nov: **1,183 (North Kivu 625 — 159 confirmed and 466 suspected, 26 critical, 136 new admissions; Ituri 386 — 129 confirmed and 257 suspected, 36 % bed occupancy)** |
| `data/context-summaries/context_summary.json` | National contact follow-up **82.1 % (25 Nov, 38,131/46,424) → 79.2 % (26, 28,109/35,472) → 77.6 % (27, 29,250/37,674) → 74.4 % (28, 34,199/45,944) → 77.8 % (29, 30,216/38,832)** — down from 85.3 %/81.2 % on 19–20 Nov, North Kivu weakest at ~73 %. The contact denominator **lost 10,952 contacts (23 %) on 26 Nov and regained 2,202 on 27 Nov** — a reporting swing, not an epidemiological one. Ituri bed occupancy **31–32 % (22–24 Nov) → 36 % (25–27) → 34 % (28–29)**, 367–395 patients at beds of whom only 129–138 confirmed. **Two of Ituri's 15 laboratories were suspended for insecurity on 25 November**, all 15 functional again by 28 November; Haut-Uélé had only **3 of 13 laboratories functional (23 %)** on 29 November. The **28 November national table covers only six provinces, North Kivu absent altogether**, and the day's 546-sample laboratory total "again covers only the laboratories that transmitted their data" |
| `data/pharma-summaries/pharma_summary.json` | **Vaccination accelerated again.** North Kivu cumulative vaccinated **4,828 (19 Nov) → 5,233 (22) → 5,342 (23–24) → 6,019 (25) → 6,459 (26) → 6,653 (27) → 6,794 (28)**, across 24 health areas of 7 health zones (Beni ~66–70 % of the total), **789 contacts vaccinated of whom 780 in Beni**; dose ledger on 27 Nov: **7,500 received, 6,653 used, 846 remaining**. Ituri **4,326 (17 Nov) → 4,819 (23 Nov)**, with front-line vaccination continuing at Bunia and Mongbwalu. Tshopo **15,228 → 15,964 (101–105 % of its pre-registered target)**; Haut-Uélé **5,474 of 6,386 pre-registered (85.7 %) at 29 Nov**, up from 3,522 of 4,428. One serious adverse event following immunisation notified in North Kivu (25 Nov), good clinical evolution |
| `data/web_research/{other_findings,effectiveness,acceptance,flexible}_summary.json` | Refreshed this run (newest `date_published` **2026-11-30**). Material used: (a) **North Kivu governor's communiqué of 26 November**, relayed 26 and 28 Nov, **suspending mourning wakes, requiem masses and memorial services across all North Kivu health zones**, allowing burials only through dignified and secure burial teams with **no more than 20 family members present**, with strict enforcement requested of response coordination, local and religious authorities and the security services. (b) **MSF (30 Nov): the response is concentrated in some areas at the expense of other hotspots, the North Kivu response is "too slow", Haut-Uélé is "overlooked", and facilities lacking essential supplies are becoming transmission sites.** (c) **Beni Urban Youth Parliament (28 Nov), citing data published 27 Nov on information collected to 25 Nov: Beni health zone had 187 active cases, the highest of North Kivu's 18 affected health zones**, with treatment-centre capacity apparently insufficient. (d) **Attack on the Ngongolio health centre in Beni on Sunday 29 November** — Ebola-treatment-centre staff vehicles chased, the clinic stoned and partly set alight, patients and carers fled, four youths detained. (e) **Security deterioration (30 Nov): at least 44 civilians killed in Ituri by gunmen linked to Islamic State, 66 killed in North Kivu in ADF raids including three health workers; fighting the previous week blocked health teams from reaching some communities and left treatment centres short-staffed; teams were evacuated from the hospital at Akwe/Fataki to Bunia; MONUSCO patrolled Bunia.** (f) **Ebola response activities in Bafwasende territory (Tshopo) suspended since end-October 2026** after violence against health teams. (g) **PARTNERS therapeutic platform trial has now enrolled more than 1,000 patients with 28 days of follow-up each, with a reported ~21 % death rate among participants against roughly 50 % across the wider outbreak; results hoped "before Christmas"** — explicitly not a trial result and not adjusted for the selection that participants reached and were confirmed at a treatment centre. (h) **WHO Emergency Committee met 17 Nov, Temporary Recommendations dated 25 Nov, published 27 Nov; WHO has verified at least 94 attacks on health care** since the PHEIC declaration (a separate OCHA bulletin records 96 attacks Jan–Oct 2026 across 34 health zones in 5 provinces). (i) An **external zone-level forecast for the week to 1 December** puts Beni highest at ~81 new confirmed cases (90 %: 41–155), Bunia ~68 (29–133) and Mandima ~43 (14–100), with 28 of 68 zones at least evens to report a case. (j) **External count corroboration lags the series by two days** (§1a(vi)). (k) Standing context retained: historical BDBV CFR **25–51 %**; 2007 Uganda BDBV Rt **1.55 (1.02–2.36)** pre-control, **0.50 (0.17–1.15)** post; US CDC **R0 2.51** and **average interval between cases 10–16 days**; Africa CDC ~3× under-ascertainment (IHR EC 3–4×); WHO's position that ERVEBO is licensed for Zaire ebolavirus only and that protection against Bundibugyo in humans is unknown |
| `data/processed/README_bdbv2026_mobility_data.md` + `data/raw/bdbv2026_mobility_data/manifest.json` | Manifest `checked_at` **2026-07-27T00:18:32Z**; snapshot unchanged for an eighteenth week; only outbreak-overlapping layers end 2026-06-08. Used qualitatively only; **no mobility number enters a DRC-only count forecast** |

*Safety note.* Laboratory lines are used only as **population-level surveillance denominators** (how
many samples were analysed, what share were positive) and as statements that a facility was or was
not operational; vaccination and treatment lines only as coverage, service-availability and
population-level outcome statements. No sampling, handling, assay, diagnostic, treatment, dosing or
trial-protocol detail from any source is used, restated or reconstructed here, and none is needed for
a count forecast. Where a source mixed such material with population-level findings I took only the
high-level finding and left the rest out.

### 1a. Reconciling the sources

**(i) The daily case chain closes exactly on all nine days.** The narrative gives national new
confirmed cases of **59 (21 Nov), 65 (22), 69 (23), 66 (24), 68 (25), 87 (26), 78 (27), 64 (28),
48 (29)**. The CSV's daily differences are **59, 65, 69, 66, 68, 87, 78, 64, 48** — identical on
every day.
Sum 59+65 = 124; +69 = 193; +66 = 259; +68 = 327; +87 = 414; +78 = 492; +64 = 556; +48 = **604**
= 12366 − 11762 ✓. No `github_parser_conflict` was logged for any day of this window.

**(ii) The death chain closes exactly too — unlike last week.** Narrative national confirmed deaths:
**35, 22, 35, 37, 39, 35, 47, 31, 26**. CSV steps: 35, 22, 35, 37, 39, 35, 47, 31, 26 — identical.
Sum 35+22 = 57; +35 = 92; +37 = 129; +39 = 168; +35 = 203; +47 = 250; +31 = 281; +26 = **307**
= 6082 − 5775 ✓. Last week carried a 2-death narrative/CSV gap at 16 November; **this week there is
none**.
Community deaths 23+18+22+18+25+25+32+21+14 = **198**; treatment-centre deaths 12+4+13+19+14+10+15+
10+12 = **109**; 198+109 = **307** ✓. **Community share 198/307 = 64.5 %**, essentially unchanged
from 64.6 % last week and consistent with WHO's standing "two-thirds" statement. On the Sunday week
alone (23–29 Nov) community deaths are 22+18+25+25+32+21+14 = **157** of **250** = **62.8 %**.

**(iii) Provincial reconciliation, 21–29 November, closes from both directions.**
Daily provincial splits: *Ituri* 24, 28, 34, 26, 20, 27, 32, 30, 16 = **237**; *North Kivu* 32, 29,
34, 31, 36, 54, 43, 26, 31 = **316**; *Haut-Uélé* 3, 8, 1, 7, 9, 3, 3, 7, 0 = **41**; *Tshopo* 0, 0,
0, 2, 3, 3, 0, 1, 1 = **10**. Check 237+316+41+10 = **604** ✓.
Endpoint check from the provincial cumulatives: Ituri **8,028 / 3,791 (20 Nov) → 8,265 / 3,904
(29 Nov)** = **+237 cases, +113 deaths** ✓; North Kivu **3,055 / 1,708 → 3,371 / 1,891** =
**+316 cases, +183 deaths** ✓. Residual for the six small provinces: 604 − 237 − 316 = **51 cases**
and 307 − 113 − 183 = **11 deaths**.
**For the Sunday week 23–29 Nov** (the base block, 7 days): Ituri 34+26+20+27+32+30+16 = **185**;
North Kivu 34+31+36+54+43+26+31 = **255**; Haut-Uélé 1+7+9+3+3+7+0 = **30**; Tshopo 0+2+3+3+0+1+1
= **10**. Check 185+255+30+10 = **480** ✓ = 12366 − 11886.
**For the preceding Sunday week 16–22 Nov**: Ituri 30+35+33+26+23+24+28 = **199**; North Kivu
36+71+28+16+15+32+29 = **227**; Haut-Uélé 6+2+6+1+1+3+8 = **27**; Tshopo 0+1+0+0+0+0+0 = **1**.
Check 199+227+27+1 = **454** ✓ = 11886 − 11432.
**Per-week provincial ratios:** Ituri 185/199 = **0.929648**; North Kivu 255/227 = **1.123348**;
others (Haut-Uélé + Tshopo) 40/28 = **1.428571**; national 480/454 = **1.057269**.
Structural check against base-week shares (199/454 = 0.438326, 227/454 = 0.500000, 28/454 =
0.061674): 0.438326 × 0.929648 + 0.500000 × 1.123348 + 0.061674 × 1.428571 = 0.407496 + 0.561674 +
0.088106 = **1.057276** ✓ (matches 1.057269 to five decimals).
**Current shares of national flow: North Kivu 255/480 = 53.1 %, Ituri 185/480 = 38.5 %, others
8.3 %.** North Kivu is now the dominant contributor for a second consecutive week, and Ituri's share
is the lowest of the outbreak's recent record.

**(iv) The provincial alternation has stopped; this is the central interpretive change.** Over the
last three weeks Ituri has posted **1.208, 0.813, 0.930** and North Kivu **0.748, 1.396, 1.123**. The
previous two weeks' swings each had a documented one-off reporting cause (the Cantine-Aloya contact
loss; the 17 November North Kivu backlog dump) and I damped them hard toward 1 — correctly, both
times. **This week has no such cause**: the week's daily maximum (87 on 26 Nov) is only 1.27× the
week's mean of 68.6/day, against 1.70× for the 109-case dump day of 17 November; the daily series
59, 65, 69, 66, 68, 87, 78, 64, 48 has no step; the laboratory series reports every day. I therefore
**damp this week's provincial ratios much less** than the previous two — to 1.08 (North Kivu, from
1.123) and 0.95 (Ituri, from 0.930) in the cross-check build of §4f — and let the national ratio
above 1 enter the median.

**(v) The Sunday alignment removes the day-of-week problem that distorted the last two runs.** The
anchor 2026-11-29 is a **Sunday** and all four horizons are Sundays, so every forecast window is an
exact Monday–Sunday week containing exactly one of each weekday. Sundays are the weakest reporting
day in the recent record (56 on 15 Nov, 65 on 22 Nov, 48 on 29 Nov; mean 56.3 against a 21-day mean
of 1376/21 = 65.5/day, i.e. ~86 %), so **the 48 reported on the anchor day is not evidence of a new
lower level** — it is the Sunday of a week whose total is already counted. Any intra-week slope
estimator that ends on a Sunday is biased down, and I treat it accordingly (§4d #11).

**(vi) The anchor is internally consistent but its outside corroboration lags by two days.**
29 November's 48 confirmations exactly equal that day's 48 laboratory positives on 419 samples, and
the provincial splits and provincial cumulatives both close on it. However, AP copy (Xinhua
29 Nov, The Philadelphia Inquirer 30 Nov) gives **12,254 confirmed cases and 6,025 deaths** attributed
to data "as of Saturday 29 November" and "published Sunday 29 November", while another outlet gives
the same pair attributed to **sitrep N°197 dated 27 November**. 12,254 / 6,025 is exactly the CSV's
**27 November** row. Similarly, 12,021 / 5,904 is reported as "released Thursday 26 November" but is
the CSV's **24 November** row. **I use the series, as the spec requires**, and record that external
reproduction of the anchor is weaker this run than last (when two outlets reproduced 11,762 / 5,775
exactly). This is one reason σ is not narrowed as much as the shorter bridge would otherwise allow.

**(vii) Disagreements with outside sources, carried openly.**
(a) The **external zone-level forecast for the week to 1 December** puts Beni at ~81 cases
(90 %: 41–155). The series has Beni going **966 (20 Nov) → 1,097 (28) → 1,112 (29)**, i.e. **+146 in
nine days ≈ 113 per 7 days** — above that forecast's central value and in its upper half. I use the
series; the disagreement is a reason my national median is above a naive "flat" reading.
(b) The deputy response head's 19 November "20 of 68 zones out of epidemic status, 48 controlled,
Bunia's new cases halved" assessment is now two weeks old and the series records Bunia confirmations
on every day of the anchor week (5 on 29 Nov) and Butembo, Katwa, Nizi, Rwampara, Mongbwalu and
Mambasa confirmations through the window. I use the series.
(c) One outlet (29 Nov) relays an analysis saying the **official death toll may be largely
underestimated in two of the hardest-hit areas**. This repository has no quantification of that
claim and the forecast target is the *reported* series, so it enters only as part of the upper-tail
reconciliation allowance of §4i.
(d) The 28 November national table is missing North Kivu entirely and the day's laboratory total
covers only transmitting laboratories, yet the CSV records a full national step of 64 cases and
31 deaths for that date, and the narrative gives a complete North Kivu provincial line for it. I use
the CSV and record the incompleteness as width.

## 2. Scoring the prior run

### 2a. The 2026-11-24 run's +1 (horizon_date 2026-11-29) — **fully observed**

It anchored at 2026-11-20 (**11,762 / 5,775**); its +1 was Sunday **29 November**, a **9-day** window
(21–29 Nov). The repository now runs to 29 November, so the window is complete: **604 cases** and
**307 deaths**.

| Quantity (29 Nov, 9 d) | Prior median | lo50–hi50 | lo90–hi90 | **Observed** | Verdict |
|---|---|---|---|---|---|
| DRC cases new | **557** | 498–622 | 424–730 | **604** | **7.8 % low**; realisation at the prior's **P69** |
| DRC deaths new | **296** | 255–343 | 206–433 | **307** | **3.7 % low**; realisation at the prior's **P57** |

Worked percentile arithmetic. **Cases:** 604/556.586 = 1.085188; ln = +0.081753; divided by the
prior's +1 exponent 0.165 gives **z = +0.4955** → Φ ≈ **0.690**. **Deaths:** 307/296.104 = 1.036798;
ln = +0.036135; divided by the prior's combined +1 death exponent 0.220 gives **z = +0.1643** →
Φ ≈ **0.565**. Both inside the 50 % band; deaths essentially centred, cases in the upper third.
**The error on cases decomposes cleanly**: the prior's base level b₀ = 63.4286 cases/day against a
realised 604/9 = **67.111/day** (+5.8 %), and the prior's +1 growth factor 0.975 against a realised
(604/9)/(446/7) = 67.111/63.714 = **1.0533** (−7.4 %). **Both components pointed the same way: I was
too low on level and too low on growth.** The death:case ratio assumption was the one piece that was
too high: assumed 0.532, realised **307/604 = 0.50828** (−4.6 %).

### 2b. The eighteen-round record of the central weekly growth assumption for cases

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
| 2026-10-27 | 1.000 (b₀ = 69.1/day) | 1.040 | ≈ 4 % **low** |
| 2026-11-03 | 1.012 (b₀ = 71.0/day) | 0.900 | ≈ 11 % **high** |
| 2026-11-10 | 0.970 (b₀ = 65.43/day) | 1.007 | ≈ 3.7 % **low** |
| 2026-11-17 | 0.985 (b₀ = 65.00/day) | 1.018 | ≈ 3 % **low** |
| **2026-11-24** | **0.975 (b₀ = 63.43/day)** | **1.053** | **≈ 7 % low** |

The dominant failure mode remains **believing the most recent window's direction**, and this run that
failure took its commonest form: I read the three low days at the end of the 15–20 November window
(67, 43, 39, with 5.7–6.2 % positivity) as the start of a decline, damped the level, and the series
promptly ran at 67/day. **Three of the last four runs have been low on growth.** The corrective this
run is not to over-rotate: I put the median **between** the newest raw ratio (1.0573) and the
longer-window fits (ten-week 1.0064, 28-day 0.9956), nearer the former at +1 and crossing below 1 by
+3, with the crossing justified by a dated, province-wide intervention rather than by extrapolation.

### 2c. Four changes made as a result

1. **The level rises 444 → 474 cases/week** (§4e), the mean of the realised clean Sunday-week (480)
   and the 14-day mean (467) — a **+6.8 %** revision, the direction the +1 scoring demanded.
2. **The growth path turns from a fade to a plateau-then-fade**: the +1 weekly factor moves
   **0.975 → 1.035** and the four-week geometric **0.961 → 0.989** (§4f). The +1 factor is above 1
   because the ensemble median and geometric mean are both ≈ **1.04**, because the rise came on a
   *falling* testing denominator, and because the provincial alternation has stopped.
3. **The death-ratio path falls 0.532 → 0.520 to 0.519 → 0.522** (§4g), because the realised
   same-window ratio was **0.50828** over the 9-day window and **0.52083** over the Sunday week,
   below last run's assumption, and because the ten-block mean is **0.5072**.
4. **σ is held near last run's level in absolute terms** (0.165/0.230/0.290/0.340 →
   **0.160/0.225/0.285/0.335**) even though the +1 bridge shortened from 9 days to 7. The small
   absolute narrowing reflects the shorter bridge and a fully reconciling anchor week; the refusal to
   narrow further reflects ensemble dispersion rising **0.0584 → 0.0743**, the laboratory denominator
   falling 13.5 % with explicit reporting-completeness caveats, North Kivu missing from the
   28 November national table, contact follow-up falling to 74–78 % on a denominator that swung by
   11,000 in a day, a major security deterioration, and a brand-new province-wide NPI of unknown
   effect size landing inside the window.

## 3. Frame

* **Day-of-week, verified from first principles.** 2024-01-01 was a Monday; 2024 is a leap year
  (366 mod 7 = 2) → 2025-01-01 Wednesday; 2025 = 365 d (mod 7 = 1) → **2026-01-01 Thursday**.
  Day-of-year of 2026-11-29 = 31+28+31+30+31+30+31+31+30+31+29 = **333**; (333−1) mod 7 = 332 mod 7
  = 3 (332 = 7×47 + 3); Thursday + 3 = **Sunday**, so the anchor is a Sunday. 2026-12-01 has
  doy = 335; 334 mod 7 = 5 (334 = 7×47 + 5); Thursday + 5 = **Tuesday** ✓ (forecast_date).
  Horizon Sundays: 2026-12-06 doy 340, 339 mod 7 = 3 (339 = 7×48 + 3) ✓; 2026-12-13 doy 347,
  346 mod 7 = 3 (346 = 7×49 + 3) ✓; 2026-12-20 doy 354, 353 mod 7 = 3 (353 = 7×50 + 3) ✓;
  2026-12-27 doy 361, 360 mod 7 = 3 (360 = 7×51 + 3) ✓.
* **Anchor.** `anchor_date` = **2026-11-29**, the latest date on or before the cutoff on which the
  DRC series reports cumulative confirmed cases or deaths (it is the CSV's last row and is complete
  for both metrics). `anchor` = **12,366 confirmed cases** and **6,082 confirmed deaths**.
  Supporting detail at that date: crude CFR 6082/12366 = **49.183 %**; recoveries **3,421**;
  **1,194 suspected cases in isolation**; 69 of 178 health zones affected across eight provinces.
* **Horizons** (the first four Sundays strictly after 2026-12-01): **+1 = 2026-12-06,
  +2 = 2026-12-13, +3 = 2026-12-20, +4 = 2026-12-27**, with `days_from_anchor` = **7 / 14 / 21 / 28**.
* **Bridging interval.** The anchor is a Sunday, so **`new` at +1 spans exactly 7 days (30 November –
  6 December inclusive)** — the first run of this series in which the +1 window is a clean week and
  all four windows are Monday–Sunday aligned with the base block. +2 (7–13 Dec), +3 (14–20 Dec) and
  +4 (21–27 Dec) are 7 days each. Note that 30 November and 1 December have already occurred in real
  time but **no value for either exists anywhere in this repository**, so they are forecast like the
  rest. On the median path the series crosses **13,000 reported confirmed cases on about
  9 December** (634 to go from the anchor at ~70/day ≈ 9.1 days).
* **Country.** DRC only. Uganda is `ended` (declared over 28 July 2026); Kenya's 42-day countdown
  from its last discharge on 11 November runs to 23 December; France, Germany, Nigeria and
  Switzerland are exported/medevac records with no DRC in-country effect. Haut-Uélé, Tshopo,
  Bas-Uélé, Sud-Ubangi, Nord-Ubangi and South Kivu are DRC transmission settings with no independent
  series in the repo and sit inside the national total. Cross-border risk belongs to the spillover
  forecast.

## 4. The arithmetic

### 4a. Weekly-new confirmed, on Sunday-ending weeks

The anchor is a Sunday, so I rebuild the weekly series on **Sunday boundaries** (last run used Friday
boundaries). Cumulative cases at the Sunday boundaries 08-30, 09-06, 09-13, 09-20, 09-27, 10-04,
10-11, 10-18, 10-25, 11-01, 11-08, 11-15, 11-22, 11-29 = 6100, 6686, 7258, 7733, 8116, 8603, 9066,
9552, 10060, 10532, 10990, 11432, 11886, 12366 → weekly new
**586, 572, 475, 383, 487, 463, 486, 508, 472, 458, 442, 454, 480**.
Deaths on the same boundaries (2950, 3226, 3510, 3732, 3924, 4148, 4381, 4602, 4887, 5126, 5354,
5593, 5832, 6082) → **276, 284, 222, 192, 224, 233, 221, 285, 239, 228, 239, 239, 250**.

| 7 days ending | Cases | cases/day | Deaths | deaths/day | death:case |
|---|---|---|---|---|---|
| 2026-11-01 (Sun) | 10532−10060 = **472** | 67.43 | 5126−4887 = **239** | 34.14 | 0.5064 |
| 2026-11-08 (Sun) | 10990−10532 = **458** | 65.43 | 5354−5126 = **228** | 32.57 | 0.4978 |
| 2026-11-15 (Sun) | 11432−10990 = **442** | 63.14 | 5593−5354 = **239** | 34.14 | 0.5407 |
| 2026-11-22 (Sun) | 11886−11432 = **454** | 64.86 | 5832−5593 = **239** | 34.14 | 0.5264 |
| **2026-11-29 (Sun, base block)** | **12366−11886 = 480** | **68.57** | **6082−5832 = 250** | **35.71** | **0.5208** |

**The 7-day rolling case total, day by day** (`cum(t) − cum(t−7)`), for the seven days to the anchor:
**451 (11-23), 408 (11-24), 409 (11-25), 453 (11-26), 492 (11-27), 497 (11-28), 480 (11-29)**.
Mean = 3190/7 = **455.71/week**. The dip to 408–409 is the pass-through of the 19–20 November trough
(43, 39) out of the trailing window, and the recovery to 480–497 is its exit. **The rolling total
ends 29 above where it started (451 → 480, +6.4 % over six days).**

**The same for deaths**: 243 (11-23), 242, 244, 231, 255, 266, 250 — a band of 35, wider than last
week's 8, with the low at 231 on 26 November and the high at 266 on 28 November.

**The daily case path**: 59, 65, 69, 66, 68, 87, 78, 64, 48 over 21–29 November. The maximum (87) is
**1.27×** the window mean of 67.1/day, against 1.70× for the 17 November dump day — **no backlog
spike this window**. First three days of the Sunday week 69+66+68 = **203 (67.67/day)**; last three
78+64+48 = **190 (63.33/day)**, but the last of those three is a Sunday (§1a(v)).

### 4b. The structural decomposition

Both blocks are exactly 7 days this run, so no per-day rescaling is needed.

| Province | B: 16–22 Nov (7 d) | **C: 23–29 Nov (7 d)** | C/B | share of C |
|---|---|---|---|---|
| **Ituri** | 199 | **185** | **0.9296** | **38.5 %** |
| **North Kivu** | 227 | **255** | **1.1233** | **53.1 %** |
| Haut-Uélé + Tshopo | 28 | **40** | **1.4286** | **8.3 %** |
| **National (CSV)** | **454** | **480** | **1.0573** | 100 % |

Worked: 185/199 = 0.929648; 255/227 = 1.123348; 40/28 = 1.428571; 480/454 = 1.057269. Structural
identity verified in §1a(iii) to five decimals.

**Read: the two-speed epidemic of September has returned, with North Kivu as the engine.** Ituri has
now fallen in three of the last four weeks; North Kivu has risen in three of the last four and is at
its highest weekly count of the outbreak (255). Beni alone contributed **+146 cases and +89 deaths
in nine days** (966/625 → 1,112/714) and had **187 active cases on 25 November**, the most of North
Kivu's 18 affected zones. The small provinces rose 28 → 40 on a thin base, with Haut-Uélé supplying
30 of the 40 while only **3 of its 13 laboratories were functional** on 29 November.

### 4c. Is the rise real, or a testing effect? (the discriminating test)

**Laboratory denominators, read day by day from `npi_summary.json`.**

| Window | Samples | Positives | Samples/day | Positivity (pooled) |
|---|---|---|---|---|
| 1 – 7 Nov (6 reported days) | 2,764 | 379 | 460.67 | **13.71 %** |
| 8 – 14 Nov (5 reported days) | 2,892 | 301 | 578.40 | **10.41 %** |
| 15 – 20 Nov (6 reported days) | 3,612 | 386 | 602.00 | **10.69 %** |
| **16 – 22 Nov (7 d, base−1)** | **4,239** | **454** | **605.57** | **10.71 %** |
| **23 – 29 Nov (7 d, base block)** | **3,669** | **480** | **524.14** | **13.08 %** |

Arithmetic for the base block: 505 + 514 = 1,019; + 369 = 1,388; + 750 = 2,138; + 566 = 2,704;
+ 546 = 3,250; + 419 = **3,669**; 3669/7 = **524.14**. Positives 69+66+68+87+78+64+48 = **480** ✓;
480/3669 = **13.0826 %**. For the preceding week: 488 + 668 = 1,156; + 643 = 1,799; + 753 = 2,552;
+ 625 = 3,177; + 752 = 3,929; + 310 = **4,239**; 4239/7 = **605.57**; 454/4239 = **10.7101 %**.

**Decomposition (the identity holds exactly):** denominator ratio 524.14/605.57 = **0.865539**;
positivity ratio 13.0826/10.7101 = **1.221518**; product 0.865539 × 1.221518 = **1.057274** ✓
= 480/454 = 1.057269. **The case count rose 5.7 % while the testing denominator fell 13.5 %.
Positivity rose 22.2 %.** This is the exact mirror of two weeks ago (denominator +25.6 %, positivity
−24 %) and it is the single most important fact in this run: **the rise cannot be a testing
scale-up artefact**.

**What it does and does not license.** It licenses a median above 1 at +1. It does **not** license
projecting +22 %/week, for three reasons tied to in-repo text. (i) The denominator is explicitly
"the laboratories **transmitting their data**", and the window contains documented reporting gaps:
two of Ituri's 15 laboratories suspended for insecurity on 25 November, only 3 of Haut-Uélé's 13
functional on 29 November, and **North Kivu absent altogether from the 28 November national table**.
A denominator missing labs while the positives remain complete inflates positivity mechanically.
(ii) INSP's own printed positivity differs from samples/positives on two of the seven days
(22 Nov printed 17.1 % against 65/310 = 21.0 %; 25 Nov printed 13.5 % against 68/369 = 18.4 %),
confirming that the printed sample count is not always the positivity denominator. Using the mean of
the **printed** daily positivities gives 12.23 % (23–29 Nov) against 11.19 % (16–22 Nov), a ratio of
**1.093** rather than 1.222. (iii) The denominator is increasingly diluted by follow-up controls and
post-mortem swabs, so national positivity is no longer a clean transmission index.
**I therefore carry 1.093 as the ensemble's testing-adjusted estimator and 1.222 as its upper
variant, and note that both are above 1 — which is what matters for the sign.**

**Counter-evidence that stops me projecting continued growth.**
1. **A dated, province-wide NPI lands inside the window.** The North Kivu governor's communiqué of
   **26 November** suspends mourning wakes, requiem masses and memorial services across **all** North
   Kivu health zones, restricts burials to dignified and secure burial teams with **≤20 family
   members**, and was reissued with an enforcement instruction on 28 November. Funerary gatherings
   are the classic amplifier in Ebola outbreaks, and this measure applies precisely to the province
   generating 53 % of national flow. At the US CDC-cited **average interval between cases of
   10–16 days**, its effect on *reported* confirmations should begin at +2 and be clearest at +3/+4.
2. **Vaccination accelerated hard in the engine province**: North Kivu 4,828 → **6,794** in nine
   days on a 7,500-dose supply, with **789 contacts vaccinated of whom 780 in Beni**; Ituri
   4,326 → 4,819; Haut-Uélé to 85.7 % of its pre-registered target; Tshopo at 101–105 %.
3. **Ituri is genuinely fading**: 0.930 on the week, bed occupancy 31–36 % with only 129–138
   confirmed patients at beds, and its share of national flow at its lowest of the recent record.
4. **A therapeutic platform trial is now at scale** (>1,000 enrolled with 28 days of follow-up), with
   a reported ~21 % death rate among participants against ~50 % outbreak-wide and results hoped
   before Christmas; the Beni treatment centre reports cures now outnumbering deaths. Both are
   selection-confounded and neither is a published efficacy result, so they enter the death-ratio
   direction only.
5. **The long-window fits are flat**: the ten-week log-linear fit is **1.006**, the 28-day
   non-overlapping block ratio **0.996**.
6. **The §2b record**: extrapolating the newest window's direction is this forecaster's dominant
   failure mode in *both* directions.

**Counter-evidence that stops me projecting a plateau or a turn down at +1.**
1. The weekly total has risen two weeks running (442 → 454 → 480) on a **falling** denominator.
2. **North Kivu's engine is accelerating, not cooling**: Beni +146/9 d, 187 active cases, 625
   patients in isolation or treatment in the province on 26 November against 604 on 19 November, and
   **MSF (30 Nov) calling the North Kivu response "too slow"** and Haut-Uélé "overlooked".
3. **Geographic spread resumed inside the series**: Kibirizi (Rutshuru) took the count to **69 of
   178**, and North Kivu now has 18 affected zones.
4. **Case-finding is degrading**: contact follow-up 74–78 % against an 85 % level ten days earlier,
   on a denominator that lost 23 % in a day; Ituri swabbing only **5–17 of 59–69 bodies** buried per
   day; the response suspended in Bafwasende since end-October.
5. **Security deteriorated sharply**: at least 44 civilians killed in Ituri and 66 in North Kivu
   including three health workers; health teams blocked and evacuated to Bunia; the **Ngongolio
   health centre in Beni stoned and partly burned on 29 November** after treatment-centre staff
   visited. Attacks suppress detection in the short run and seed untraced chains in the medium run —
   they widen the band in both directions rather than moving the median.
6. **The alert pipeline grew**: 4,844–5,004 alerts/day on full-reporting days against 4,232–4,604 the
   week before, with 489–529 validated as suspected cases.

### 4d. Central growth — an ensemble of eleven

All computed here, by hand, from in-repo data.

| # | Framing | g/week |
|---|---|---|
| 1 | Log-linear fit to the 7-day rolling total, the 7 days 23–29 Nov, slope +0.02737/day | **1.211** |
| 2 | Last **Sunday-week ratio** 480 / 454 | **1.0573** |
| 3 | Log-linear fit to the ten non-overlapping **Sunday-ending weeks** 383, 487, 463, 486, 508, 472, 458, 442, 454, 480, slope +0.0064058/wk | **1.0064** |
| 4 | Non-overlapping **14-day blocks**: 900 (2–15 Nov) → 934 (16–29 Nov), ratio 1.037778 over 2 wk | **1.0187** |
| 5 | Non-overlapping **28-day blocks**: 1,867 (5 Oct – 1 Nov) → 1,834 (2–29 Nov), ratio 0.982324 over 4 wk | **0.9956** |
| 6 | **Short-window per-day ratio**: 26–29 Nov (277 in 4 d) vs 22–25 Nov (268 in 4 d), scaled to a week | **1.0595** |
| 7 | **Structural**, provincial weekly ratios × current (block-C) shares | **1.0741** |
| 8 | **Constant-denominator proxy**: mean printed daily positivity 12.23 % / 11.19 % | **1.093** |
| 9 | **Two-week national per-week**: √(480/442) | **1.0421** |
| 10 | **Geometric mean of the last three weekly ratios**: (480/458)^(1/3) | **1.0158** |
| 11 | **Intra-week slope** (raw): last 3 d (63.33/day) vs first 3 d (67.67/day) of the base week, over a 4-day centre gap | **0.891** |

Worked arithmetic for **#1**: x = 0…6, y = 451, 408, 409, 453, 492, 497, 480; x̄ = 3;
Σ(x−x̄)² = 9+4+1+0+1+4+9 = **28**. ln y = 6.111468, 6.011268, 6.013716, 6.115892, 6.198479,
6.208590, 6.173786. Σ(x−x̄)·ln y = (−18.334404 − 12.022536 − 6.013716) + (6.198479 + 12.417180 +
18.521358) = −36.370656 + 37.137017 = **+0.766361**; slope = 0.766361/28 = **+0.0273700**/day;
×7 = +0.191590 → g = e^0.191590 = **1.21117**. *This is the ensemble's upper outlier: the window
straddles the 19–20 November trough and so measures its exit as growth. Retained but not trusted.*
Worked arithmetic for **#3**: x = 0…9, x̄ = 4.5, Σ(x−x̄)² = 2(20.25+12.25+6.25+2.25+0.25) = **82.5**;
ln y = 5.948038, 6.188264, 6.137727, 6.186209, 6.230481, 6.156979, 6.126869, 6.091310, 6.118097,
6.173786. Σ(x−x̄)·ln y = −76.163968 + 76.692446 = **+0.528478**; slope = +0.0064058/week →
g = e^0.0064058 = **1.00643**.
Worked arithmetic for **#4**: 11432 − 10532 = **900**; 12366 − 11432 = **934**; 934/900 = 1.037778;
ln = 0.037078; /2 = 0.018539 → e^ = **1.01871**.
Worked arithmetic for **#5**: 10532 − 8665 = **1,867**; 12366 − 10532 = **1,834**; 1834/1867 =
0.982324; ln = −0.017835; /4 = −0.004459 → e^ = **0.99555**.
Worked arithmetic for **#6**: 12366 − 12089 = **277** (26–29 Nov, 4 d); 12089 − 11821 = **268**
(22–25 Nov, 4 d); 277/268 = 1.033582; ln = 0.033031; ×(7/4) = 0.057804 → **1.05951**.
Worked arithmetic for **#7**: 0.385417 × 0.929648 + 0.531250 × 1.123348 + 0.083333 × 1.428571 =
0.358284 + 0.596779 + 0.119048 = **1.074111**.
Worked arithmetic for **#8**: printed daily positivity 23–29 Nov 13.6, 12.4, 13.5, 10.9, 12.1, 11.7,
11.4 → sum 85.6, mean **12.229 %**; 16–22 Nov 14.8, 16.3, 10.4, 5.7, 6.2, 7.8, 17.1 → sum 78.3,
mean **11.186 %**; ratio **1.0932**. (Pooled-sample variant: 13.0826/10.7101 = **1.2215**.)
Worked arithmetic for **#9**: 480/442 = 1.085973; ln = 0.082479; /2 = 0.041240 → e^ = **1.04210**.
Worked arithmetic for **#10**: 480/458 = 1.048035; ln = 0.046922; /3 = 0.015641 → e^ = **1.01576**.
Worked arithmetic for **#11**: last three 78+64+48 = 190 → 63.3333/day (centre 28 Nov); first three
69+66+68 = 203 → 67.6667/day (centre 24 Nov); 63.3333/67.6667 = 0.935961; ln = −0.066195;
×(7/4) = −0.115841 → e^ = **0.89062**. *Sunday-adjusted variant*: inflating the 48 of 29 November by
the Sundays-to-week-mean ratio of the last three weeks (56/63.14 = 0.887, 65/64.86 = 1.002,
48/68.57 = 0.700; mean 0.863; 48/0.863 = 55.6) gives last three 197.6 → 65.87/day and
65.87/67.67 = 0.97340; ln = −0.026955; ×1.75 = −0.047171 → **0.9539**. I keep the raw 0.891 in the
ensemble as a genuine downside estimator and record the adjusted value here.

Sorted: 0.891, 0.996, 1.006, 1.016, 1.019, 1.042, 1.057, 1.060, 1.074, 1.093, 1.211.
**Median of the eleven = 1.042; geometric mean = 1.0396** (sum of logs +0.427384, mean +0.038853).
Dispersion of the logs: Σ squared deviations 0.055181, variance (n−1 = 10) 0.0055181 →
**SD = 0.0743 per week**, against 0.0584 last run. Trimming the two extremes (#1 and #11) gives nine
values spanning 0.996–1.093 with geometric mean **1.0398** and SD of logs **0.0318**.
**The ensemble's centre has moved up decisively (median 1.0030 → 1.0420, geometric mean
0.9992 → 1.0396) and its dispersion has risen by a quarter.** Ten of the eleven estimators are
≥ 0.996 and eight are ≥ 1.016; only the raw intra-week slope (which ends on a Sunday) is below 0.99.

### 4e. The level, and the truncation question

Daily confirmations 21–29 November (CSV steps): **59, 65, 69, 66, 68, 87, 78, 64, 48**. Seven
readings of the current weekly level:

* last 7 observed days (23–29 Nov) = **480** → 68.57/day
* last 9 days (21–29 Nov): 604/9 = 67.111/day → **469.8/week**
* last 14 days (16–29 Nov): 934/2 = **467/week** → 66.71/day
* last 21 days (9–29 Nov): 1376/3 = **458.7/week** → 65.52/day
* last 4 days (26–29 Nov): 277/4 = 69.25/day → **484.8/week**
* last 3 days (27–29 Nov): 190/3 = 63.33/day → **443.3/week** (contains the Sunday)
* mean of the seven centred 7-day rolling totals = **455.7/week** → 65.1/day

Six of the seven lie in **443–485**, centred on ~467; only the 21-day and rolling-mean readings sit
below 460 and both are weighted by the 19–20 November trough. **I use b₀ = 474 cases/week =
67.7143/day** — the mean of the clean Sunday-week (480) and the 14-day mean (467), 1.25 % below the
latest week and 1.5 % above the 14-day mean. This is a **+6.8 % revision of last run's 444/week**,
the direction the +1 scoring demanded (§2a).

On right-truncation: the anchor day is internally complete — 29 November's 48 confirmations exactly
equal that day's 48 laboratory positives on 419 samples, and the provincial splits and cumulatives
close on it. But the anchor day is a **Sunday**, the weakest reporting day (§1a(v)), which is why
I do not read its 48 as a level. There are two truncation-like items running in opposite directions:
the Ngongolio health-centre attack of 29 November and the Ituri/North Kivu massacres reported on
30 November will suppress case-finding early in the +1 window (pushing confirmations from +1 to +2);
and the laboratory denominator is below its recent norm with named absent reporters, so a
completeness recovery would push +1 up.

### 4f. Central path for cases

Weekly factors applied to b₀ = 474/week, with block centres 26 Nov (base) → 3 Dec (+1) → 10 Dec (+2)
→ 17 Dec (+3) → 24 Dec (+4). All gaps are exactly 7 days, so no centre-gap correction is needed —
the first time in this series that is true.

| Block | window | days | weekly factor | cumulative factor | weekly rate | median new |
|---|---|---|---|---|---|---|
| base | 23–29 Nov | 7 | — | 1 | 480 observed / **474 used** | 480 observed |
| +1 | 30 Nov – 6 Dec | **7** | **1.035** | 1.035000 | 490.6 | **490** |
| +2 | 7–13 Dec | 7 | **0.997** | 1.031895 | 489.1 | **489** |
| +3 | 14–20 Dec | 7 | **0.973** | 1.004034 | 475.9 | **476** |
| +4 | 21–27 Dec | 7 | **0.954** | 0.957849 | 454.0 | **454** |

Four-week geometric factor: 1.035 × 0.997 = 1.031895; × 0.973 = 1.004034; × 0.954 = 0.957848;
ln = −0.043062; /4 = −0.010766 → **0.98929/week**, i.e. a fade of ~1.1 %/week against last run's
3.9 %. That sits **below** both the ensemble median (1.042) and its geometric mean (1.040) over the
four weeks, while the +1 factor (1.035) sits just below the ensemble centre.

Cumulative: 12366 + 490 = **12,856**; +489 = **13,345**; +476 = **13,821**; +454 = **14,275**.

**A two-province cross-check of the median.** Building forward from the observed composition
(Ituri 185, North Kivu 255, others 40) with Ituri at 0.95 → 0.95 → 0.94 → 0.94 (damping its realised
0.930 toward 1 but allowing its documented fade to continue), North Kivu at 1.08 → 1.03 → 0.99 →
0.96 (damping its realised 1.123 modestly, then letting the 26 November wake/funeral ban and the
7,500-dose vaccination round bite with a 1–2 week lag) and the small provinces at 1.05 → 1.00 →
0.98 → 0.96 (Haut-Uélé growing against only 3 of 13 laboratories functional):

* +1: I 185×0.95 = 175.75; NK 255×1.08 = 275.40; O 40×1.05 = 42.00 → **493.15**; factor
  493.15/480 = **1.02740**
* +2: 175.75×0.95 = 166.96; 275.40×1.03 = 283.66; 42.00×1.00 = 42.00 → **492.63**; factor **0.99894**
* +3: 166.96×0.94 = 156.94; 283.66×0.99 = 280.83; 42.00×0.98 = 41.16 → **478.93**; factor **0.97220**
* +4: 156.94×0.94 = 147.53; 280.83×0.96 = 269.59; 41.16×0.96 = 39.51 → **456.63**; factor **0.95344**

Four-week geometric from this build: (456.63/480)^(1/4): 456.63/480 = 0.951313; ln = −0.049911;
/4 = −0.012478 → **0.98760**. Rescaled to b₀ = 474 (×0.9875) the build gives 487.0, 486.4, 472.9,
450.9. **My published median (490, 489, 476, 454) is the average of the build on base 480 and the
build on base 474**, rounded: (493.15+487.0)/2 = 490.1; (492.63+486.4)/2 = 489.5; (478.93+472.9)/2
= 475.9; (456.63+450.9)/2 = 453.8.

**The judgment calls, named.**
* **+1 set to 1.035, below the ensemble median of 1.042 and below the realised 1.057.** *For a higher
  factor:* the count rose on a falling denominator; positivity rose 22 % pooled and 9 % on the
  printed daily means; North Kivu grew 12 % with Beni at 187 active cases and MSF calling the
  response too slow; Kibirizi joined the series; the alert pipeline grew. *For a lower factor:* the
  denominator fall is partly reporting incompleteness, which inflates positivity; the ten-week and
  28-day fits are at 1.006 and 0.996; the raw intra-week slope is 0.891; the §2b record forbids
  taking any single window at face value, in either direction. **I take a point just below the
  ensemble centre**, which is also just above the province build's 1.027.
* **+2 set to 0.997 — the turn, imposed only because the data support a dated cause.** I do not
  impose a turning point on extrapolation. The cause is the **North Kivu governor's communiqué of
  26 November** banning wakes, requiem masses and memorial services province-wide and capping burial
  attendance at 20, with enforcement reiterated on 28 November, in the province supplying 53 % of
  national flow — plus the 7,500-dose vaccination round that took North Kivu from 4,828 to 6,794 in
  nine days with 780 contacts vaccinated in Beni. At the US CDC-cited average interval between cases
  of 10–16 days, a measure taken on 26 November cannot plausibly move reported confirmations before
  about 6–12 December, i.e. from +2. The +2 factor is therefore set at flat, not down.
* **+3 and +4 at 0.973 and 0.954 — a gentle, compounding fade, not a collapse.** The fade rests on
  identifiable, dated causes (the funeral ban, the vaccination round, Ituri's own three-week decline,
  Ituri's falling bed occupancy, a therapeutic trial at scale) rather than on extrapolation of any
  recent window. It is deliberately gentler than last run's 0.955/0.950 because last run's fade was
  wrong by 7 % in one week.
* **No turning point is claimed in the reported series within the window.** The median path is
  **490, 489, 476, 454** — a plateau at the current level followed by a slow erosion. Cumulative new
  cases over the four weeks (1,909) exceed four times the current weekly level (1,896). A turning
  point claim would require the weekly total to fall materially, and on the median it falls only 5 %
  by +4.

**Benchmark checks.**
(a) Implied Rt with the US CDC-cited **average interval between cases of 10–16 days** (mid-point
13 d), Rt = f^(13/7) = f^1.857: at +1 the factor is 1.035 → Rt = e^(0.034401 × 1.857) = **1.066**;
on the four-week geometric 0.98929 → Rt = e^(−0.010766 × 1.857) = **0.980**. The median therefore
sits **just above 1 at +1 and just below 1 over the four weeks**, and far below the US CDC R0 of
2.51.
(b) **P05 implies Rt ≈ 0.76** (four-week weekly factor (262/474)^(1/4): 262/474 = 0.552743,
ln = −0.592866, /4 = −0.148217 → 0.86225; Rt = e^(−0.148217 × 1.857) = **0.759**), inside the 2007
Uganda BDBV post-intervention credible interval (0.50, 0.17–1.15); **P95 implies Rt ≈ 1.27**
((788/474)^(1/4): 788/474 = 1.662447, ln = 0.508293, /4 = 0.127073 → 1.13550; Rt =
e^(0.127073 × 1.857) = **1.266**), inside the 2007 pre-control credible interval (1.55, 1.02–2.36)
and below its point estimate. P25 ≈ **0.88**, P75 ≈ **1.09**.
(c) Throughput: the median +1 of 490/week = 70.0/day at the base week's 524.1 samples/day implies
**13.4 %** positivity, a shade above the observed 13.08 %; at the preceding week's 605.6 samples/day
it implies **11.6 %**. The **P95 at +4 of 788/week = 112.6/day** implies ~21.5 % at the base week's
volume — essentially the observed national single-day maximum of the last two months (21.4 % on
26 October) — or ~18.6 % if testing volume recovers to 605/day, so the top of the band requires
either near-record positivity or a denominator recovery. The **P05 at +4 of 262/week = 37.4/day**
implies ~7.1 %, above the 5.7 % recorded on 19 November, so the bottom of the band is attainable at
the current volume.
(d) At Africa CDC's ~3× under-ascertainment (IHR EC 3–4×) the +4 median cumulative maps to
**≈ 42,800 true cases** (42,800–57,100). Context only; this forecast is of reported counts.

### 4g. Deaths and CFR

Same-window new deaths / new cases on the ten Sunday blocks ending 27 Sep – 29 Nov: **0.50131,
0.45996, 0.50324, 0.45473, 0.56102, 0.50636, 0.49782, 0.54072, 0.52643, 0.52083**; ten-block mean
**0.507242** (sum 5.07242). Pooled trailing ratios, each computed from CSV cumulatives:
* 14 days (16–29 Nov): (6082−5593)/(12366−11432) = 489/934 = **0.52356**
* 21 days (9–29 Nov): (6082−5354)/(12366−10990) = 728/1376 = **0.52907**
* 28 days (2–29 Nov): (6082−5126)/(12366−10532) = 956/1834 = **0.52126**

Crude cumulative CFR: 48.924 % (15 Nov) → 49.066 % (22 Nov) → **49.183 % (29 Nov)** — rising for a
fourth week, at ~+0.12 points/week.
Resolved-case CFR: 6082/(6082+3421) = 6082/9503 = **64.00 %**, essentially flat on 64.06 %.
Recoveries 3,240 → **3,421** in nine days = **20.1/day**, down from 26.2/day — the recovery rate
decelerated even as cases rose.

**The provincial decomposition of the ratio.** Over the 9-day window: Ituri 113/237 = **0.4768**;
North Kivu 183/316 = **0.5791**; small provinces 11/51 = **0.2157** (thin base). Over the Sunday week,
Ituri's deaths are 3,904 − 3,815 = **89** on 185 cases = **0.4811**; the national residual leaves
North Kivu + others at 161 on 295, and with the small provinces at ~0.22 (≈9 deaths on 40 cases)
North Kivu sits at ≈152/255 = **0.596**. Check at current shares: 0.385417 × 0.481 + 0.531250 ×
0.596 + 0.083333 × 0.220 = 0.185386 + 0.316625 + 0.018333 = **0.5203** ✓ against the realised
**0.5208**.

**Where the ratio should go.**
* **Mix pushes it up.** On the province build of §4f, North Kivu's share of national flow goes
  53.1 % → 55.8 % (+1) → 59.0 % (+4) while it carries the highest marginal ratio (≈0.596; Beni's
  zone CFR is 64 %, North Kivu's provincial CFR 56 % against Ituri's 47 %). Applying the current
  provincial ratios at the build's shares gives **0.5230 at +1** (0.356384×0.481 + 0.558451×0.596 +
  0.085165×0.220 = 0.171421 + 0.332837 + 0.018736) and **0.5263 at +4** (0.323070×0.481 +
  0.590391×0.596 + 0.086532×0.220).
* **Ascertainment of community deaths pushes it both ways.** North Kivu swabs nearly every body it
  buries (77 of 89, 92 of 94 with swabbing, 79 of 89), so its community deaths are being *confirmed*
  — which raises counted deaths. Ituri swabs only **5–17 of 59–69** bodies buried per day with
  18–22 % outright burial failures, which *suppresses* counted Ituri community deaths. Net effect on
  the national ratio is roughly neutral and already in the realised figure.
* **Treatment and vaccination push it down, weakly.** The PARTNERS platform trial has now enrolled
  >1,000 patients with ~21 % reported participant mortality against ~50 % outbreak-wide (a
  selection-confounded comparison, not an efficacy result), and the Beni treatment centre reports
  cures outnumbering deaths with a fallen rate since the response began. But ~63–65 % of confirmed
  deaths in this series are community deaths confirmed post-mortem, which never reach any of that
  care; and ~1,000 enrolments against 12,366 cumulative confirmed cases is ~8 % of the denominator,
  with the effect already embedded in the realised ratio rather than arriving as a step.
* **Last run's path was too high.** 0.532 assumed against 0.50828 realised over the 9-day window.

**Central same-window ratio path 0.519, 0.520, 0.521, 0.522.** Construction: the realised Sunday-week
**0.52083** and the 9-day **0.50828** average to **0.5146**; the 14-day pooled is **0.52356**, the
21-day **0.52907**, the 28-day **0.52126**; the ten-block mean is **0.50724**; the mix-based forward
estimate runs **0.5230 → 0.5263**. I take **0.519 at +1** — just below the realised Sunday-week and
the 14/21/28-day pooled values, above the 9-day realisation and the ten-block mean — and let it drift
up by only **+0.001/week**, because the mix shift toward North Kivu argues up while the treatment
scale-up and Ituri's degraded swabbing argue down, and because the ten-block series has no trend.
This is a **−0.013 to +0.002 shift from last run's 0.532 → 0.520 path**.

* +1: 0.519 × 490 = 254.31 → **254**; cumulative 6082 + 254 = **6,336**
* +2: 0.520 × 489 = 254.28 → **254**; cumulative **6,590**
* +3: 0.521 × 476 = 247.996 → **248**; cumulative **6,838**
* +4: 0.522 × 454 = 236.988 → **237**; cumulative **7,075**

Implied deaths/day: 254/7 = **36.3**, 254/7 = **36.3**, 248/7 = **35.4**, 237/7 = **33.9**, against
**35.71/day** observed over 23–29 November, **34.93/day** over the last 14 days (489/14) and
**34.67/day** over the last 21 (728/21) — i.e. the median starts just above the observed level,
tracking the case path, and fades with it.
Implied crude cumulative CFR: 6336/12856 = **49.28 %**, 6590/13345 = **49.38 %**, 6838/13821 =
**49.48 %**, 7075/14275 = **49.56 %** — a rise of ~0.38 points over four weeks against the observed
49.183 %, continuing the observed direction (+0.12/week) at slightly below the observed speed
(+0.095/week). Increment CFR over the four weeks **993/1,909 = 52.0 %**: just above the in-repo
historical BDBV band of **25–51 %**, but below this outbreak's own realised Sunday-week maximum
(0.561) and 1.2 points above the realised anchor week (0.521). The *cumulative* crude CFR stays
inside the historical band on every path except the extreme upper tail.

*Lag treatment.* Deaths are modelled off same-window cases rather than lagged cases because
**~63–65 % of confirmed deaths in this series are community deaths confirmed post-mortem** (157 of
250 on the Sunday week, 198 of 307 over nine days), for which the lag between case confirmation and
death confirmation is zero. The remaining ~36 % carry a real lag; on a curve moving at ~±3 %/week
that biases the same-window ratio by ~0.36 × 3 % ≈ 1 % of the ratio (~±0.005), which is inside the
+0.001/week drift.

*Where the data were too thin:* **the community/in-care death split is printed for Ituri and North
Kivu but not for the small provinces**, so the 11-death small-province figure over nine days is a
residual and its 0.216 ratio is not extrapolated as such; **North Kivu's Sunday-week death total is
derived as a national residual** rather than read directly (the provincial cumulative for 22 November
is not quoted in the narrative), so the 0.596 figure carries the small provinces' assumption inside
it; and the small provinces' 40 cases on a seven-day window are too thin to carry a separate ratio.

### 4h. Intervals — coherent percentile paths and the dependence assumed

**Dependence.** The dominant uncertainty is about the **regime** — whether North Kivu's acceleration
(Beni +146/9 d, 187 active cases, a stoned health centre, a "too slow" response) continues, whether
the 26 November wake/funeral ban and the 7,500-dose vaccination round actually bend it, and whether
the falling laboratory denominator is real throughput loss or reporting incompleteness. Regimes
persist across weeks; week-to-week counting noise is small by comparison (490 cases per 7-day window
implies a Poisson CV of ~4.5 %). I therefore assume the four weekly increments are **perfectly
positively dependent through a single latent draw**: for a standard normal draw z,

`new_cases(+h) = median_cases(+h) × e^(σ_h z)` with `σ = 0.160, 0.225, 0.285, 0.335`,
`new_deaths(+h) = median_deaths(+h) × e^((σ_h + ρ_h) z) + A_h(p)` with `ρ = 0.050, 0.058, 0.064,
0.070` (**the same z**) and `A` the harmonisation add-on of §4i. Combined death exponents
**0.210, 0.283, 0.349, 0.405**.

Using the same z for deaths encodes that an upside case path is a detection-degraded,
community-death-heavy, North-Kivu-weighted path and therefore carries a higher death:case ratio,
while a downside case path is one in which live-case finding collapsed, which also raises the ratio
a little; the monotone choice is the conservative one. Each reported percentile is therefore **one
internally consistent scenario path** in which a path that is low at +1 stays low at +2…+4.
Consequently `cumulative = anchor + Σ new` holds **exactly at every percentile**, and in particular
the +1 cumulative quantile equals anchor + the matching +1 new quantile. This is the *widest*
coherent choice for the cumulative (perfect dependence maximises the sum's spread).

**Calibrating the case width.** Week-on-week log ratios of the thirteen non-overlapping Sunday-ending
weeks (586, 572, 475, 383, 487, 463, 486, 508, 472, 458, 442, 454, 480): −0.024182, −0.185824,
−0.215280, +0.240229, −0.050539, +0.048480, +0.044275, −0.073502, −0.030109, −0.035558, +0.026787,
+0.055701. Mean −0.016627; Σ squared deviations 0.1541118, variance (n−1 = 11) 0.0140102 →
**SD = 0.1184 per week**. Restricted to the **last eight** ratios (the post-September regime):
mean −0.001808, Σ squared deviations 0.0182323, variance (n−1 = 7) 0.0026046 → **SD = 0.0510**.
I use **s_noise = 0.105**, roughly twice the recent-regime value and well below the full-series
value, because the recent quiet is partly the quiet of a plateau that has just ended and because the
window contains documented reporting-completeness failures (North Kivu absent from the 28 November
table; two Ituri laboratories suspended; 3 of 13 Haut-Uélé laboratories functional).
Trend uncertainty from the eleven ensemble g values of §4d: full SD **0.0743**, trimmed **0.0318**.
I use **s_trend = 0.070**, just below the full ensemble SD.
Mechanical combination at horizon h = √(0.105² + (h × 0.070)²):
h=1 √(0.011025+0.004900) = **0.1262**; h=2 √(0.011025+0.019600) = **0.1750**;
h=3 √(0.011025+0.044100) = **0.2348**; h=4 √(0.011025+0.078400) = **0.2990**.

**Delivered spreads: σ = 0.160, 0.225, 0.285, 0.335** at +1…+4 — above the mechanical value by
1.27×, 1.29×, 1.21×, 1.12×, i.e. **the same inflation discipline as the last two runs**
(1.12–1.29). Reasons the width is **slightly narrower in absolute terms** than last run
(0.165/0.230/0.290/0.340): the **+1 window is a clean 7 days** rather than a 9-day bridge, and all
four windows are Monday–Sunday aligned with the base block, so day-of-week composition cancels
exactly for the first time in this series; the anchor week reconciles **perfectly** (daily cases =
laboratory positives on all seven days; narrative deaths = CSV steps on all nine days; provincial
splits and provincial cumulatives both close; no narrative/CSV discrepancy, unlike last week's
2-death gap); and there is no backlog spike in the window (daily maximum 1.27× the mean).
Reasons the width is **not narrowed further**, each tied to something measured this run: ensemble
dispersion rose **0.0584 → 0.0743** and its centre moved from 1.00 to 1.04, so the regime question
is open again; the laboratory denominator fell 13.5 % with named absent reporters and INSP's printed
positivity disagrees with samples/positives on two of seven days; contact follow-up fell to 74–78 %
on a denominator that lost 23 % in a day; **external count corroboration now lags the series by two
days** (§1a(vi)) instead of reproducing the anchor exactly; a **brand-new province-wide NPI of
unknown effect size** (the 26 November wake/funeral ban) lands inside the window; and the security
situation deteriorated sharply (44 killed in Ituri, 66 in North Kivu including three health workers,
a health centre stoned and burned in Beni on 29 November, response suspended in Bafwasende,
94 attacks on health care verified by WHO).

A one-week 50 % interval at +1 is ×e^(±0.6745 × 0.160) = ×0.8977 to ×1.1140 and a 90 % interval
×e^(±1.645 × 0.160) = ×0.7686 to ×1.3011; on a +1 median of 490 that is **440–546 (50 %)** and
**377–638 (90 %)**. Note that the 25th percentile of 440 over 7 days is 62.9/day — i.e. "the last
three days of November were the new level" sits at about the lower quartile of this forecast, and
"the 14-day mean was the level and nothing changed" (467) sits at about P38.

| Path | +1 increment (7 d) | implied four-week weekly g | implied Rt | death:case at +1 → +4 | Scenario |
|---|---|---|---|---|---|
| **P05** | 377 | 0.862 | 0.76 | 0.477 → 0.466 | The 26 November wake and funeral ban works fast and hard in North Kivu, the 7,500-dose round and the 780 Beni contact vaccinations close the Beni chains, Ituri's three-week fade continues, and the falling laboratory denominator turns out to have been real throughput that is not recovered |
| **P25** | 440 | 0.935 | 0.88 | 0.502 → 0.497 | The last three days of November were the level, not the week; the funeral ban bites from mid-December; the plateau resumes at ~63/day and then erodes |
| **P50** | 490 | 0.989 | 0.98 | 0.519 → 0.522 | A plateau at the new, higher level then a slow erosion: North Kivu grows once more before the funeral ban and vaccination round bite at +2/+3, Ituri keeps fading, deaths follow at ~0.52 of cases, crude CFR drifts to ~49.6 % |
| **P75** | 546 | 1.047 | 1.09 | 0.536 → 0.547 *before* the add-on; unchanged with it (A = 0 at p ≤ 0.75) | North Kivu's acceleration is real and continues: Beni's 187 active cases convert, Kibirizi opens a southern front, Butembo/Katwa surge, Haut-Uélé grows on 3 working laboratories, and the ban is announced but not enforced |
| **P95** | 638 | 1.136 | 1.27 | 0.575 → 0.595 *before* adjustment is 0.566 → 0.585; with the add-on (+8 to `new` at each horizon) as shown | Renewed reported growth: the massacres and the Ngongolio attack seed untraced chains that surface through December, laboratory reporting completeness recovers and reveals a larger true level, Haut-Uélé is "overlooked" as MSF says — **plus a fresh data-standardisation exercise adds ~30 to cumulative deaths by +4** |

(The "implied four-week weekly g" column is (new at +4 ÷ 474)^(1/4): P25 362/474 = 0.763713,
ln = −0.269668, /4 = −0.067417 → **0.9348**; P75 569/474 = 1.200422, ln = 0.182673, /4 = 0.045668 →
**1.0467**. P05 uses 262: 262/474 = 0.552743, ln = −0.592866, /4 = −0.148217 → **0.8623**. P95 uses
788: 788/474 = 1.662447, ln = 0.508293, /4 = 0.127073 → **1.1355**. Rt = g^1.857 as in §4f(a).)

**Case increments and cumulatives (19 quantiles).** Increment = 490/489/476/454 × e^(σ_h z) with
z = −1.6449, −1.2816, −1.0364, −0.8416, −0.6745, −0.5244, −0.3853, −0.2533, −0.1257, 0, +0.1257,
+0.2533, +0.3853, +0.5244, +0.6745, +0.8416, +1.0364, +1.2816, +1.6449.

| | +1 | +2 | +3 | +4 | cum +1 | cum +2 | cum +3 | cum +4 |
|---|---|---|---|---|---|---|---|---|
| lo90 (P05) | 377 | 338 | 298 | 262 | 12,743 | 13,081 | 13,379 | 13,641 |
| lo80 (P10) | 399 | 367 | 330 | 296 | 12,765 | 13,132 | 13,462 | 13,758 |
| lo70 (P15) | 415 | 387 | 354 | 321 | 12,781 | 13,168 | 13,522 | 13,843 |
| lo60 (P20) | 428 | 405 | 374 | 342 | 12,794 | 13,199 | 13,573 | 13,915 |
| lo50 (P25) | 440 | 420 | 393 | 362 | 12,806 | 13,226 | 13,619 | 13,981 |
| lo40 (P30) | 451 | 435 | 410 | 381 | 12,817 | 13,252 | 13,662 | 14,043 |
| lo30 (P35) | 461 | 448 | 426 | 399 | 12,827 | 13,275 | 13,701 | 14,100 |
| lo20 (P40) | 471 | 462 | 443 | 417 | 12,837 | 13,299 | 13,742 | 14,159 |
| lo10 (P45) | 480 | 475 | 459 | 435 | 12,846 | 13,321 | 13,780 | 14,215 |
| **median** | **490** | **489** | **476** | **454** | **12,856** | **13,345** | **13,821** | **14,275** |
| hi10 (P55) | 500 | 503 | 493 | 474 | 12,866 | 13,369 | 13,862 | 14,336 |
| hi20 (P60) | 510 | 518 | 512 | 494 | 12,876 | 13,394 | 13,906 | 14,400 |
| hi30 (P65) | 521 | 533 | 531 | 517 | 12,887 | 13,420 | 13,951 | 14,468 |
| hi40 (P70) | 533 | 550 | 553 | 541 | 12,899 | 13,449 | 14,002 | 14,543 |
| hi50 (P75) | 546 | 569 | 577 | 569 | 12,912 | 13,481 | 14,058 | 14,627 |
| hi60 (P80) | 561 | 591 | 605 | 602 | 12,927 | 13,518 | 14,123 | 14,725 |
| hi70 (P85) | 578 | 617 | 640 | 642 | 12,944 | 13,561 | 14,201 | 14,843 |
| hi80 (P90) | 602 | 652 | 686 | 697 | 12,968 | 13,620 | 14,306 | 15,003 |
| hi90 (P95) | 638 | 708 | 761 | 788 | 13,004 | 13,712 | 14,473 | 15,261 |

Worked examples: P05 at +1 = 490 × e^(0.160 × −1.6449) = 490 × e^(−0.263184) = 490 × 0.768602 =
376.61 → **377**. P95 at +4 = 454 × e^(0.335 × 1.6449) = 454 × e^(0.551042) = 454 × 1.735061 =
787.72 → **788**. P75 at +3 = 476 × e^(0.285 × 0.6745) = 476 × e^(0.192233) = 476 × 1.211952 =
576.89 → **577**. P25 at +2 = 489 × e^(0.225 × −0.6745) = 489 × e^(−0.151763) = 489 × 0.859192 =
420.15 → **420**.
Cumulative check at P95: 12366 + 638 = 13,004; +708 = 13,712; +761 = 14,473; +788 = **15,261** ✓.
Cumulative check at the median: 12366 + 490 = 12,856; +489 = 13,345; +476 = 13,821; +454 =
**14,275** ✓.

### 4i. The death-reconciliation add-on — held at +30

The prior run cut the add-on from +60 to +30 against the possibility that a fresh data-standardisation
exercise adds retrospectively to the national confirmed-death series. This run:

* The national chain **5,775 → 6,082 is continuous, monotone and gap-free**, and for the first time
  in several runs the narrative's daily deaths match the CSV steps on **every** day of the window
  (§1a(ii)).
* Ituri's cumulative confirmed deaths stand at **3,904 on 29 November**, far above the harmonised
  **3,750** quoted for 29 October, so the October 314-death gap remains fully absorbed.
* **No new `github_parser_conflict`** has been logged since 2026-11-06 — the chain is now 23 days
  clean.
* Ituri's **280–285 treatment-centre deaths "to be allocated to health zones"** and the standing
  **493 confirmed deaths to be allocated** are health-zone classification backlogs that are already
  inside the national totals; they generate no add-on.

The risk is **not zero**: this outbreak has run four documented harmonisation exercises (June DHIS2,
July Ituri/North Kivu, August Tshopo, October Ituri) and **every documented revision has been
upward**; the suspected series remains frozen pending data standardisation, so an exercise is
explicitly outstanding; Ituri swabbed only **5–17 of 59–69** bodies buried per day with 18–22 %
burial failures, which is exactly the material a retrospective sweep would capture; and one outside
source (29 Nov) relays an analysis saying the official death toll may be largely underestimated in
two of the hardest-hit areas. I therefore **hold R = 30** — purely a fresh-exercise allowance with no
identified arithmetic gap behind it — **only in the top quartile**, applied **only to deaths** (the
national *case* series was never disturbed by any harmonisation, so no case add-on is made).

**Implementation.** Let `a(p)` = 0 for p ≤ 0.75; 0.20 at p = 0.80; 0.45 at 0.85; 0.72 at 0.90; 1.00
at 0.95; and let one quarter of the add-on accrue in each of the four intervals. Then the add-on to
`new` deaths at **every** horizon is `0.25 × 30 × a(p)` = 7.5 × a(p) = **+0 (≤hi50), +2 (hi60),
+3 (hi70), +5 (hi80), +8 (hi90)**, and the cumulative add-on at p = 0.95 runs **+8, +16, +24, +32**
across +1…+4 (at p = 0.90: +5, +10, +15, +20; at 0.85: +3, +6, +9, +12; at 0.80: +2, +4, +6, +8).
By construction the add-on is non-negative, non-decreasing in p and non-decreasing in h, so all
required orderings survive and `cumulative = anchor + Σ new` still holds exactly at every quantile.

**Death ρ.** The empirical weekly log-SD of the same-window death:case ratio, computed from the ten
Sunday-block ratios 0.50131, 0.45996, 0.50324, 0.45473, 0.56102, 0.50636, 0.49782, 0.54072, 0.52643,
0.52083 (logs −0.690530, −0.776616, −0.686688, −0.788052, −0.577999, −0.680507, −0.697517,
−0.614854, −0.641637, −0.652331; mean −0.680673; Σ squared deviations 0.0383537; variance
(n−1 = 9) 0.00426152) is **0.0653** — down from 0.0807 on the Friday boundary last run. I use
ρ = **0.050, 0.058, 0.064, 0.070**. Combined death exponents: **0.210, 0.283, 0.349, 0.405**.

**Death increments and cumulatives (19 quantiles)**, each = median_deaths(+h) × e^((σ_h + ρ_h) z)
plus the add-on, with unrounded bases 254.31, 254.28, 247.996, 236.988:

| | +1 | +2 | +3 | +4 | cum +1 | cum +2 | cum +3 | cum +4 |
|---|---|---|---|---|---|---|---|---|
| lo90 (P05) | 180 | 160 | 140 | 122 | 6,262 | 6,422 | 6,562 | 6,684 |
| lo80 (P10) | 194 | 177 | 159 | 141 | 6,276 | 6,453 | 6,612 | 6,753 |
| lo70 (P15) | 205 | 190 | 173 | 156 | 6,287 | 6,477 | 6,650 | 6,806 |
| lo60 (P20) | 213 | 200 | 185 | 169 | 6,295 | 6,495 | 6,680 | 6,849 |
| lo50 (P25) | 221 | 210 | 196 | 180 | 6,303 | 6,513 | 6,709 | 6,889 |
| lo40 (P30) | 228 | 219 | 207 | 192 | 6,310 | 6,529 | 6,736 | 6,928 |
| lo30 (P35) | 235 | 228 | 217 | 203 | 6,317 | 6,545 | 6,762 | 6,965 |
| lo20 (P40) | 241 | 237 | 227 | 214 | 6,323 | 6,560 | 6,787 | 7,001 |
| lo10 (P45) | 248 | 245 | 237 | 225 | 6,330 | 6,575 | 6,812 | 7,037 |
| **median** | **254** | **254** | **248** | **237** | **6,336** | **6,590** | **6,838** | **7,075** |
| hi10 (P55) | 261 | 263 | 259 | 249 | 6,343 | 6,606 | 6,865 | 7,114 |
| hi20 (P60) | 268 | 273 | 271 | 263 | 6,350 | 6,623 | 6,894 | 7,157 |
| hi30 (P65) | 276 | 284 | 284 | 277 | 6,358 | 6,642 | 6,926 | 7,203 |
| hi40 (P70) | 284 | 295 | 298 | 293 | 6,366 | 6,661 | 6,959 | 7,252 |
| hi50 (P75) | 293 | 308 | 314 | 311 | 6,375 | 6,683 | 6,997 | 7,308 |
| hi60 (P80) | 305 | 325 | 335 | 335 | 6,387 | 6,712 | 7,047 | 7,382 |
| hi70 (P85) | 319 | 344 | 359 | 364 | 6,401 | 6,745 | 7,104 | 7,468 |
| hi80 (P90) | 338 | 370 | 393 | 403 | 6,420 | 6,790 | 7,183 | 7,586 |
| hi90 (P95) | 367 | 413 | 448 | 469 | 6,449 | 6,862 | 7,310 | 7,779 |

Worked examples: P05 at +1 deaths = 254.31 × e^(0.210 × −1.6449) = 254.31 × e^(−0.345429) =
254.31 × 0.707916 = 180.03 → **180**. P95 at +4 deaths = 236.988 × e^(0.405 × 1.6449) + 8 =
236.988 × e^(0.666185) + 8 = 236.988 × 1.946800 + 8 = 461.37 + 8 = 469.37 → **469**. P75 at +2
deaths = 254.28 × e^(0.283 × 0.6745) + 0 = 254.28 × e^(0.190884) = 254.28 × 1.210319 = 307.76 →
**308**. P80 at +3 deaths = 247.996 × e^(0.349 × 0.8416) + 2 = 247.996 × 1.341405 + 2 = 332.66 + 2 =
334.66 → **335**.
Cumulative check at the median: 6082 + 254 = 6,336; +254 = 6,590; +248 = 6,838; +237 = **7,075** ✓.
Cumulative check at P05: 6082 + 180 = 6,262; +160 = 6,422; +140 = 6,562; +122 = **6,684** ✓.
Cumulative check at P95: 6082 + 367 = 6,449; +413 = 6,862; +448 = 7,310; +469 = **7,779** ✓.

The implied increment death:case ratio band at +4 runs **0.466 (P05, 122/262)** to **0.595 (P95,
469/788)**, against this outbreak's realised Sunday-week range of 0.455–0.561; the bottom sits just
above the realised minimum and the top exceeds the realised maximum by 0.034 (0.010 of that from the
reconciliation add-on — without it, P95 at +4 would be 461/788 = 0.585). That is the intended
behaviour: the top of the death band is part detection-degradation, part mix shift toward North
Kivu's 0.596, part reporting event.

**How the width changes across horizons, and why.** On the **weekly-new case increment** the 90 %
width as a share of the median runs 261/490 = **53.3 %**, 370/489 = **75.7 %**, 463/476 = **97.3 %**,
526/454 = **115.9 %** — against last run's 54.9 / 77.5 / 99.0 / 117.7 %, i.e. narrower by 1.5–2
points at every horizon, entirely attributable to the clean 7-day +1 window and the perfectly
reconciling anchor week; the regime uncertainty itself is *wider* than last run and is what stops
the narrowing going further. Width grows ~2.0× from +1 to +4.
On the **cumulative cases**, the 90 % width is 261 → 631 → 1,094 → **1,620**, i.e. 1,620/14,275 =
**11.3 %** at +4 (against 10.9 % last run — the cumulative band is relatively wider this run because
the trend component is larger).
On **deaths new** the 90 % width is 187 → 253 → 308 → **347**, and on **cumulative deaths**
187 → 440 → 748 → **1,095** (**15.5 %** of the +4 median, against 15.3 % last run).
50 % widths: cases new 106 → 149 → 184 → 207; cases cumulative 106 → 255 → 439 → 646; deaths new
72 → 98 → 118 → 131; deaths cumulative 72 → 170 → 288 → 419.

**Asymmetry.** At +4, cases: median 14,275, lo90 13,641 (−634), hi90 15,261 (+986) — a **1.56:1
upside skew** on the cumulative, arising purely from the lognormal in levels plus the fact that a
cumulative series cannot fall. On deaths the skew is **1.80:1** (−391 / +704). As in previous runs,
**no separate one-sided add-on is applied to cases**.

**Implied cumulative crude CFR at +4 by path:** 6684/13641 = **49.00 %**; 6889/13981 = **49.27 %**;
7075/14275 = **49.56 %**; 7308/14627 = **49.96 %**; 7779/15261 = **50.97 %**, against the observed
49.183 %. **Increment** CFRs over the four weeks: 602/1,175 = **51.2 %** (P05), 993/1,909 =
**52.0 %** (P50), 1,697/2,895 = **58.6 %** (P95; without the add-on 1,665/2,895 = 57.5 %). Every path
except the extreme upper tail sits inside the in-repo historical BDBV **25–51 %** band on the
cumulative crude CFR.

## 5. What changed from the prior run, and why

1. **The anchor advances to Sunday 2026-11-29 (12,366 / 6,082)**; `new` at +1 is now an exact
   **7-day week** (30 Nov – 6 Dec), `days_from_anchor` = 7 / 14 / 21 / 28, and **all four windows
   are Monday–Sunday aligned with the base block** — the first clean alignment of this series. The
   horizon set shifts a week to 6, 13, 20 and 27 December.
2. **The weekly plateau broke upwards.** Sunday-week cases 458 → 442 → 454 → **480** (per-day
   65.43 → 63.14 → 64.86 → **68.57**); deaths 228 → 239 → 239 → **250** (32.57 → 34.14 → 34.14 →
   **35.71**/day). The level rises to **474/week (67.71/day)** and the central four-week geometric g
   moves **0.961 → 0.989**, with the **+1 factor above 1 (1.035)** for the first time since early
   November.
3. **The discriminating diagnostic reversed and now points up.** Samples/day 605.6 → **524.1
   (−13.5 %)**; pooled positivity 10.71 % → **13.08 % (+22.2 %)**; mean printed daily positivity
   11.19 % → **12.23 % (+9.3 %)**. The case rise therefore cannot be a testing artefact.
4. **The ensemble's centre moved up and its spread widened**: median 1.0030 → **1.0420**, geometric
   mean 0.9992 → **1.0396**, dispersion 0.0584 → **0.0743** (trimmed 0.0318). Ten of eleven
   estimators are ≥ 0.996.
5. **The provincial alternation stopped.** Ituri **0.930** (after 1.208, 0.813) and North Kivu
   **1.123** (after 0.748, 1.396), with **no backlog spike in the window** (daily maximum 1.27× the
   mean, against 1.70× for the 17 November dump). I therefore damp much less than in the last two
   runs. North Kivu is now **53.1 % of national flow**, Ituri 38.5 %.
6. **Beni is the engine**: 966/625 (20 Nov) → **1,112/714 (29 Nov)**, +146 cases and +89 deaths in
   nine days, **187 active cases on 25 November** — the most of North Kivu's 18 affected zones — and
   a zone CFR of 64 %.
7. **Geographic spread resumed inside the series**: Kibirizi (Bwito, Rutshuru, North Kivu) entered,
   taking the national count to **69 of 178**, where it has held since.
8. **The death ratio fell to 0.5208** on the Sunday week (0.50828 over the 9-day window), and the
   ratio path is lowered from **0.532 → 0.520** to **0.519 → 0.522**, now very slightly rising
   because the mix is shifting toward North Kivu's 0.596.
9. **σ is shaved at every horizon** (0.165/0.230/0.290/0.340 → **0.160/0.225/0.285/0.335**) on the
   strength of the clean 7-day bridge and a perfectly reconciling anchor week, but **not reduced
   further**, because the regime question re-opened upward and the reporting infrastructure
   degraded.
10. **A dated, province-wide NPI is the reason the median turns at +2 rather than at +1**: the North
    Kivu governor's communiqué of **26 November** suspending wakes, requiem masses and memorial
    services across all North Kivu health zones and capping burial attendance at 20, reissued with an
    enforcement instruction on 28 November. At the US CDC-cited 10–16 day average interval between
    cases this cannot move reported confirmations before ~6–12 December.
11. **New qualitative shocks carried as width, not median:** at least **44 civilians killed in Ituri**
    and **66 in North Kivu including three health workers** (30 Nov); fighting blocking health teams
    and leaving treatment centres short-staffed, with evacuation to Bunia; the **Ngongolio health
    centre in Beni stoned and partly burned on 29 November** after treatment-centre staff visited;
    **Bafwasende (Tshopo) response suspended since end-October**; **two Ituri laboratories suspended
    for insecurity on 25 November**; only **3 of 13 Haut-Uélé laboratories functional on
    29 November**; **North Kivu absent from the 28 November national table**; contact follow-up down
    to 74–78 % on a denominator that swung by 11,000 in a day; **94 attacks on health care verified
    by WHO**.
12. **New qualitative gains carried as the direction of the fade:** North Kivu vaccination
    4,828 → **6,794** in nine days with 780 contacts vaccinated in Beni; Ituri 4,326 → 4,819;
    Haut-Uélé to 85.7 % and Tshopo to 101–105 % of target; Ituri's bed occupancy down to 31–36 %
    with only 129–138 confirmed patients at beds; the **PARTNERS platform trial past 1,000
    enrolments** with results hoped before Christmas; the Beni treatment centre reporting cures
    outnumbering deaths.
13. **External corroboration weakened**: AP/Xinhua reproduce **12,254 / 6,025** with 29–30 November
    as-of dates, but that pair is the series' **27 November** row; a two-day lag is now visible in
    two independent places. The series remains the reference.

## 6. Assumptions and where the data were too thin

1. **Reported ≠ true.** Africa CDC puts the true epidemic at ~3× reported and the IHR Emergency
   Committee at 3–4×. §4c shows detection *volume* fell 13.5 % this week while detection *reach*
   also weakened (national contact follow-up 74–78 % against a 95 % threshold, North Kivu ~73 %,
   Ituri swabbing only 5–17 of 59–69 bodies buried). This forecasts the *reported confirmed* series
   only, and says nothing about curve-shape change in true incidence, spillover, or
   under-ascertainment.
2. **The anchor is the processed CSV's own last row**, sourced from the INSP sitrep fallback
   (SitRep N°199, `corrige_VF`). No PDF in this repo has `downloaded_report: true`, so every INSP
   value here is a parse or a narrative quotation, not a read of the source document. Unlike last
   run, no outside outlet reproduces the anchor pair exactly; the two that try reproduce the
   27 November row with a 29/30 November label.
3. **The falling laboratory denominator is treated as partly real and partly reporting.** If it is
   entirely real throughput loss, the true positivity rise is smaller than 22 % and the median is too
   high; if it is entirely reporting incompleteness, the reported counts themselves are
   under-complete and the median is too low. Both are inside the band, and the asymmetry is why
   s_noise is set at 0.105 rather than at the recent-regime 0.051.
4. **The 26 November North Kivu wake/funeral ban is assumed to have a real but unquantified effect,
   beginning at +2.** No source in this repository quantifies it. If it is not enforced — and the
   same province recorded burial refusals at Musienene, Mutwanga and Kalunguta on 27 November and a
   community resistance on 29 November — the realisation lands in the upper half, which is where the
   P75/P95 scenarios put it. If it works quickly, the realisation lands at P05–P25.
5. **North Kivu's 1.123 is damped only mildly (to 1.08 at +1 in the cross-check build)**, on the
   judgment that this week's rise has no documented one-off reporting cause, unlike the last two
   weeks' swings. If that judgment is wrong — if part of the 255 is a catch-up after the 19–20
   November trough — the realisation lands in the lower quartile.
6. **Three disagreements with outside sources are carried openly** (§1a(vii)): the external
   zone-level forecast's central Beni figure (~81/week) against the series' ~113/week; the two-week-
   old "20 zones out of epidemic status / Bunia halved" assessment against continuing Bunia,
   Butembo, Katwa, Nizi, Rwampara, Mongbwalu and Mambasa confirmations; and the 29 November relay
   that the official death toll may be largely underestimated in two hard-hit areas. I use the
   series, as the spec requires.
7. **CFR mechanism.** Deaths are modelled off same-window cases at 0.519–0.522, not off a lagged
   infection-fatality logic, because ~63–65 % of confirmed deaths here are post-mortem community
   confirmations for which death and case confirmation coincide; the ~36 % lagged fraction is
   quantified at ~±0.005 on the ratio on a curve moving at ~±3 %/week (§4g).
8. **Vaccine and therapeutics enter the central fade only qualitatively.** Coverage is
   front-line-worker and contact targeted (North Kivu 6,794 across 7 health zones and 24 health
   areas, of whom 5,980 front-line providers and 789 contacts at 28 Nov; Ituri 4,819; Haut-Uélé
   85.7 %; Tshopo 101–105 %), and the in-repo position is that WHO regards ERVEBO as licensed for
   Zaire ebolavirus only and that efficacy against Bundibugyo in humans is unknown. The therapeutic
   platform trial's reported participant mortality (~21 % against ~50 % outbreak-wide) is explicitly
   **not** an efficacy result and is confounded by the selection that participants reached a
   treatment centre; no efficacy estimate exists in this repository. **Nothing here quantifies an
   intervention effect on reported incidence**, so these contribute to the *direction* of the fade
   at +2…+4 and to the P05–P25 scenarios, not to a calculated effect size. The one intervention I
   let move the median's *shape* is the 26 November funeral/wake ban, because it is dated,
   province-wide, and applies to the province generating 53 % of flow — and even there the effect is
   expressed as "the factor stops rising" rather than as a quantified reduction.
9. **The attacks, the massacres, the health-centre arson, the laboratory suspensions, the suspended
   Bafwasende response and the weak contact follow-up are carried as width, not as a median
   adjustment.** No source quantifies the share of case-finding or of mortality they move. They are
   the main reason σ at +1 is not narrowed further despite the clean 7-day window.
10. **Mobility used qualitatively only.** The mirror is unchanged since 2026-07-27 for an eighteenth
    week; its only outbreak-overlapping layers end 2026-06-08. No mobility number enters a DRC-only
    count forecast.
11. **Too thin for a defensible separate forecast:** province-level series as standalone forecasts
    (the small provinces contributed 40 cases on a seven-day window, so their 1.4286 ratio is damped
    to ~1.0 and not extrapolated); the suspected series
    (`national_cumulative_suspected_deaths` stops 2026-07-11, `national_cumulative_suspected_cases`
    2026-08-04); the provincial community/in-care death split for the small provinces (the 11-death
    residual in §1a(iii)); North Kivu's Sunday-week death total, which is a national residual rather
    than a read value; any spatial metapopulation forecast, for the mobility reasons above; and
    **30 November and 1 December**, which are in the past but have no reported value anywhere in this
    repository and are therefore forecast rather than observed.
12. **Uganda, Kenya, France, Germany, Nigeria and Switzerland are not forecast here.** Uganda is
    `ended` (declared over 28 July 2026); Kenya runs a 42-day countdown to 23 December; the others
    are exported/medevac records. Cross-border risk belongs to the spillover forecast.

## 7. Self-check

* **Ordering** `lo90 ≤ lo80 ≤ … ≤ lo10 ≤ median ≤ hi10 ≤ … ≤ hi90` holds on all 16 rows (each case
  row is monotone in the single latent draw z by construction; each death row adds a non-negative,
  non-decreasing-in-p add-on, so monotonicity survives — verified value by value against the tables
  in §4h and §4i, e.g. deaths new +4: 122 ≤ 141 ≤ 156 ≤ 169 ≤ 180 ≤ 192 ≤ 203 ≤ 214 ≤ 225 ≤ 237 ≤
  249 ≤ 263 ≤ 277 ≤ 293 ≤ 311 ≤ 335 ≤ 364 ≤ 403 ≤ 469); all values are **non-negative integers**.
* **`new` covers the bridging interval at +1 and 7 days at +2…+4** — the anchor 2026-11-29 is a
  Sunday, so the +1 window (30 Nov – 6 Dec) is **exactly 7 days**; +2 (7–13 Dec), +3 (14–20 Dec) and
  +4 (21–27 Dec) are 7 days each; `days_from_anchor` = **7 / 14 / 21 / 28**.
* **Cumulative ≥ anchor everywhere** (minimum 12,743 ≥ 12,366 cases and 6,262 ≥ 6,082 deaths) and
  **non-decreasing across horizons** at every quantile (e.g. lo90 cases 12,743 → 13,081 → 13,379 →
  13,641; hi90 deaths 6,449 → 6,862 → 7,310 → 7,779).
* **`+1` cumulative = anchor + `+1` new at every quantile.** Worked: 12366+377 = **12,743**;
  12366+440 = 12,806; 12366+490 = 12,856; 12366+546 = 12,912; 12366+638 = 13,004;
  6082+180 = 6,262; 6082+221 = 6,303; 6082+254 = 6,336; 6082+293 = 6,375; 6082+367 = 6,449.
  And `cumulative = anchor + Σ new` holds at every quantile at every horizon: e.g. median cases
  12366+490 = 12856, +489 = 13345, +476 = 13821, +454 = 14275; hi90 cases 12366+638 = 13004,
  +708 = 13712, +761 = 14473, +788 = 15261; lo90 deaths 6082+180 = 6262, +160 = 6422, +140 = 6562,
  +122 = 6684; median deaths 6082+254 = 6336, +254 = 6590, +248 = 6838, +237 = 7075; hi50 deaths
  6082+293 = 6375, +308 = 6683, +314 = 6997, +311 = 7308.
* **Interval widths increase with horizon.** Cases cumulative 90 % width **261 → 631 → 1,094 →
  1,620**; 50 % width **106 → 255 → 439 → 646**. Cases *new* 90 %: 261 → 370 → 463 → 526; 50 %:
  106 → 149 → 184 → 207. Deaths cumulative 90 %: **187 → 440 → 748 → 1,095**; 50 %: 72 → 170 →
  288 → 419. Deaths *new* 90 %: 187 → 253 → 308 → 347; 50 %: 72 → 98 → 118 → 131.
* **16 rows** (2 metrics × 2 types × 4 horizons), `country` = DRC on every row; header matches the
  required schema exactly:
  `forecast_date,anchor_date,days_from_anchor,country,metric,type,horizon,horizon_date,lo90,lo80,lo70,lo60,lo50,lo40,lo30,lo20,lo10,median,hi10,hi20,hi30,hi40,hi50,hi60,hi70,hi80,hi90`.
* **Benchmarks.** Implied Rt (US CDC average interval between cases 10–16 d, mid-point 13 d, from the
  four-week weekly factors of §4h): P05 ≈ **0.76**, P25 ≈ **0.88**, **P50 1.07 at +1 then 0.98 over
  four weeks**, P75 ≈ **1.09**, P95 ≈ **1.27** — the centre straddling 1, the bottom inside the 2007
  Uganda BDBV post-intervention credible interval (0.17–1.15), the top inside the 2007 pre-control
  interval (1.02–2.36) and below its 1.55 point estimate, and all far below the US CDC R0 of 2.51.
  Implied cumulative crude CFR at +4: 49.00 / 49.27 / 49.56 / 49.96 / 50.97 % against the observed
  49.183 %. The upper case tail requires positivity near the observed national single-day maximum
  (~21.5 % at the base week's 524 samples/day, against 21.4 % recorded on 26 October) or a recovery
  in testing volume; the lower tail (~7.1 %) is comfortably reachable at the current volume.
* Every figure above traces to one of the files listed in §1; the daily chain, the provincial splits
  and cumulatives, the community/intra-CTE death splits and the laboratory positives are each
  reconciled in §1a; no current-outbreak figure is carried from memory or from outside this
  repository. All arithmetic in this file was done by hand; no code was run. No operational
  biological, clinical or protocol detail from any source is used or restated; laboratory, vaccine
  and treatment material enters only as population-level surveillance denominators, coverage counts,
  service-availability statements and aggregate outcome comparisons.
