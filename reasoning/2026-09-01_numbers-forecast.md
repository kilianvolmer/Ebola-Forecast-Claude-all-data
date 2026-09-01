# Four-week numbers forecast — 2026 Bundibugyo (BDBV) outbreak, DR Congo (+ Uganda, closed)

**forecast_date:** 2026-09-01 (from run context; no clock available)
**Output:** `/home/user/Ebola-Forecast-Claude-all-data/forecasts/numbers/2026-09-01.csv`
**Prior companions:** `reasoning/2026-08-25_numbers-forecast.md`, `2026-08-18_…`, `2026-08-11_…`,
`2026-08-04_…`, `2026-07-28_…` — used as priors and scored in §2, not copied.

**The central call this run is a gentle but genuine decline.** For the first time in this outbreak
there are **two consecutive falling weeks in confirmed cases and in confirmed deaths simultaneously**
(cases 640 → 563 → 516; deaths 367 → 302 → 270), and for the second consecutive week the laboratory
denominator moved the *wrong way for an artifact*: sample volume flat-to-up while positivity fell.
The median therefore leaves the flat path of the 2026-08-25 run and declines at ≈ −5 %/week. This is
not a declared turning point: the median never falls faster than the multi-week log-linear fit, and
the upper tail is deliberately kept fat because three health zones were newly affected this week,
North Kivu treatment capacity went into 128 % over-saturation, the community-death share *rose*, and
schools reopen on 1 September inside the forecast window.

**Basis:** reported **laboratory-confirmed** cases and **confirmed** deaths only. Suspected/probable
excluded. `national_cumulative_suspected_deaths` still stops at **2026-07-11**
(`DRC_numerical_data_daily_metadata.json`), so a suspected-series forecast remains undefensible.

---

## 1. Sources actually read this run

| File | What I took from it |
|---|---|
| `data/processed/DRC_numerical_data_daily.csv` | DRC daily cumulative confirmed cases/deaths/recoveries, 2026-05-14 → **2026-08-30**. Rows **08-23, 08-27, 08-29, 08-30** are column-shifted/mislabelled and the **08-25 deaths value is wrong** (see §1a-ii); 08-06 corrupt and 08-05 blank as in prior runs |
| `data/processed/DRC_numerical_data_daily_metadata.json` | Provenance (INSP sitreps via the INRB-UMIE/BDBV2026-Data GitHub CSVs). The GitHub CSVs are `downloaded_this_run: true` and run to **2026-08-28** (5945 cases / 2862 deaths / 1327 recovered / 896 in isolation). `insp_fallback` for **2026-08-30** = SitRep **N°108** (`https://insp.cd/sitrep-n108-mvebdb-30-08-2026/`, `downloaded_report: false`) returning only two mislabelled indicators. `insp_gap_fallbacks` add 08-23 (N°101), 08-27 (N°105), 08-29 (N°107), 08-30 (N°108), each with `grid_indicators_found` listing only two indicators — exactly the rows that are transposed |
| `data/spread-summaries/spread_summary.json` | Day-by-day INSP/WHO/Africa CDC narrative to **30 August**. DRC record `status: "active"`, `last_confirmed_case_date 2026-08-30`. Quotes every INSP sitrep **N°101–N°108** by reporting day with cumulative cases, deaths, printed CFR, per-province new-case splits and the community/intra-CTE death split. New health zones: **Ganga (Bas-Uélé) 24 Aug → 58**, **Biena and Manguredjipa (both North Kivu) 26 Aug → 60**; none on 27–30 Aug. Provincial HZ ledger at 30 Aug: Ituri 28/36, North Kivu 15/34, Haut-Uélé 6/13, Tshopo 7/23, South Kivu 1/34, Bas-Uélé 3/11. Ituri provincial cumulative at 30 Aug **5,016 / 2,274 (CFR 45.3 %)**. Newest WHO weekly external situation report in the repo is still **No. 14 (data as of 16 Aug)**. Uganda record `status: "ended"`, `last_confirmed_case_date 2026-06-21` |
| `data/npi-summaries/npi_summary.json` | Provincial **samples analysed and positives, daily** (Ituri/NK/HU/Tshopo/Bas-Uélé) for 16–22 and **26–30 August** (23–25 Aug absent from the summary); national **alert cascade to 30 Aug**; **contact follow-up rate daily to 30 Aug**; bed capacity/occupancy/saturation to 30 Aug; PoE traveller volumes to 30 Aug |
| `data/pharma-summaries/pharma_summary.json` | Daily bed capacity/occupancy and admissions/exits to **30 Aug**; **Ituri 965 → 978 beds from 24 Aug**; **North Kivu 206 → 220 beds but occupancy 87.9 % (23 Aug) → 128.2 % (30 Aug, 282 patients for 220 beds)**; Ervebo first consignment 16,520 of 50,120 doses on 21 Aug; **compassionate vaccination launched in Tshopo with 2,000 Ervebo doses to Makiso-Kisangani, Kabondo, Mangobo (Tshopo) and Buta (Bas-Uélé)**; Matanda (NK) CTE erection works; Isiro (HU) installation works resumed |
| `data/context-summaries/context_summary.json` | Alert counts for **23 Aug (1,539)** and **24 Aug (1,800)** (absent from the npi file); national contact-follow-up series 23–30 Aug; ring-opening and decontamination series 23–30 Aug; the explicit note that the **25 August sitrep is internally inconsistent** (key-messages box 5,656/2,715 vs summary and provincial tables 5,713/2,744); **Ituri carrying 314 (29 Aug) and 329 (30 Aug) confirmed deaths still "to be allocated" to a health zone**; Africa CDC brief numbering for 25–28 Aug is itself inconsistent (No. 99, 104, 101, 102) |
| `data/web_research/effectiveness_summary.json` | **WHO formally declared Uganda's outbreak over (Al Jazeera 26 Aug; Euronews and AFP/Medical Xpress 27 Aug; three different declaration dates across outlets)**; **The Independent (Uganda), 30 Aug: still 20 confirmed cases (15 imported, 5 local), 18 recoveries, 2 deaths**; Uganda supporting treatment/laboratory capacity at **Aru and Kasenyi inside DRC**, two more planned; contact tracing **82.4 % on 29 Aug** (Journal de Kinshasa, 31 Aug) vs the government's 85.5 % on 20 Aug — flat to slightly down; Al Jazeera 31 Aug says tracing is failing and many infections are in unmonitored people; **MSF opened a new treatment centre in Beni (Al Jazeera, 28 Aug)**; Biena and Manguredjipa have fatality well above the national average, attributed to delayed response; burial team attacked at **Mambasa on 29 Aug** |
| `data/web_research/other_findings_summary.json` | **Ervebo campaign actually began 27 August 2026, launched by the Health Minister in Kisangani (Tshopo)** — front-line/health workers, ring approach, >50,000 of 70,000 approved doses received, **20,000 doses reserved for a trial of whether Ervebo protects against Bundibugyo**; first vaccinations administered 30 Aug; **not in the Ituri epicentre**; the reporting discrepancy over what Ervebo is licensed against (Actualite.cd says Zaire+Bundibugyo; AP/PBS and Al Jazeera say Zaire only and WHO says protection against BDBV is unknown); independent case-total corroboration (**Al Jazeera 26 Aug: 5,656/2,715 as of 25 Aug; AP/PBS, Al Jazeera and Radio Okapi 27–28 Aug: 5,713/2,744**); essential-health-service use in Bunia/Mongbwalu/Nizi/Rwampara down ~42 % |
| `data/web_research/acceptance_summary.json` | Attack on a response team **outside Mambasa, Ituri, on Saturday 29 August** (machetes at a funeral site; AP via Local 10 News, 31 Aug); AfricaNews RDC 26 Aug: 13 major incidents since May with no arrest or conviction; Guterres (Radio Okapi 27 Aug): >40 health professionals have died, centres and ambulances attacked; **denialism and refusal to cooperate in named Bunia neighbourhoods (Ndibe, Simbilyabo, part of Lembabo), Radio Okapi 29 Aug**; **school reopening on 1 September confirmed for Ituri despite parents/teachers demanding postponement**; Butembo pupils' committee reports >100 schools with unusable latrines and 70–100 pupils per classroom |
| `data/web_research/flexible_summary.json` | **Second IHR Emergency Committee report (meeting 18 Aug, transmitted 28 Aug): case-based doubling time 52 days and Rt 1.24; mortality-based doubling time 21 days and Rt 1.55; true epidemic size 3–4× reported; growth-rate indicator "very high" at both 17 May and 12 Aug**; WHO stochastic SEIRD central **≈ 8,210 cases by September 2026** (low ~870, high >66,000), Uganda 12-week importation probability **94.2 %**; US CDC R0 **2.51** (IQI 2.27–2.82) and **average interval between cases 10–16 days**; historical BDBV CFR band **25–51 %** (scoping review) / 25–50 % (US CDC MMWR); WHO 100-day statement (24 Aug): 19 laboratories able to process >3,000 samples/day, >1,300 treatment beds, **daily average ~90 confirmed cases over the first three months**; **medRxiv 23 Aug school-reopening "introduction pressure" ≈ 11.0 infected school-age children nationally (probabilistic median 11.17, 2.5–97.5 % 5.56–20.97), top zones Bunia, Rwampara, Nizi, Katwa, Nia-Nia**; DON616 (28 Aug) confirms Ervebo deployment initiated 27 Aug with a randomised trial alongside |
| `data/raw/bdbv2026_mobility_data/README_bdbv2026_mobility_data.md` + `manifest.json` | Manifest `checked_at` **2026-07-27T00:18:32Z** — **unchanged for a fifth week**; IDP matrices end 2025-12-22; the March Flowminder inflow/outflow files are byte-identical (directionally unusable); short-trip origin rows repeat one cohort profile. Only the static Uganda PoE vector is used numerically (§7) |
| `data/raw/bdbv2026_mobility_data/data/cross-border-movements/processed/cross_border__poe_passengers__static.csv` | Mean weekly passengers into Uganda by DRC border health zone: Kamango/Busunga 9,158; Mutwanga/Mpondwe 7,326; Mahagi/Goli 4,150; Aru/Vurra 3,964; Ariwara/Odramacaku 3,137; Boga/Ntoroko 1,846; Binza/Busanza 919 |
| `data/processed/uganda/numerical_data_uganda_cases.csv` | Uganda daily new/cumulative confirmed, 2026-05-15 → **2026-07-28**; 0 new on all 37 days from 22 June to 28 July |
| `data/processed/uganda/numerical_data_uganda_numerical_values.csv` | Uganda snapshots 21 and 28 July, identical on every field except `total_persons_tested` (2,482 → **3,525**); 0 admissions, 0 active contacts, 821/831 contacts through 21-day follow-up, 18 recoveries, 5,465 travellers screened |
| `data/processed/uganda/numerical_data_uganda_metadata.json` | `dashboard_as_of_date 2026-07-28`, **"Updated 35 days ago"** (28 last week), `latest_cumulative_confirmed_cases 20`, `latest_total_persons_tested 3525` — the dashboard has not refreshed since ~28 July |

### 1a. Reconciling disagreeing in-repo sources

**(i) The anchor is directly attested and the whole anchor week closes to the unit.**
`spread_summary.json` quotes each INSP sitrep by reporting day:
N°101 → 23 Aug **5,584 / 2,680** (CFR 48.0 %), N°102 → 24 Aug **5,656 / 2,715** (48.0 %),
N°103 → 25 Aug **5,713 / 2,744** (48.0 %), N°104 → 26 Aug **5,794 / 2,786** (48.1 %),
N°105 → 27 Aug **5,863 / 2,824** (48.2 %), N°106 → 28 Aug **5,945 / 2,862** (48.1 %),
N°107 → 29 Aug **6,041 / 2,911** (48.2 %), **N°108 → 30 Aug 6,100 / 2,950 (CFR 48.4 %)**.
Printed-CFR check on every one: 2680/5584 = 47.99 ✓, 2715/5656 = 48.00 ✓, 2744/5713 = 48.03 ✓,
2786/5794 = 48.08 ✓, 2824/5863 = 48.17 ✓, 2862/5945 = 48.14 ✓, 2911/6041 = 48.19 ✓,
**2950/6100 = 48.36 ✓**.
Independent in-repo corroboration: the **GitHub CSVs** (an INSP-derived but separately parsed source)
give 5,945 / 2,862 / 1,327 for 28 Aug; **Al Jazeera (26 Aug)** gives 5,656 / 2,715 for 25 Aug; and
**AP/PBS, Al Jazeera and Radio Okapi (27–28 Aug)** all give 5,713 / 2,744.

**(ii) Four column-shifted CSV rows and one wrong value.**
The CSV reads `2026-08-23, 2680, (blank), 1215`; `2026-08-27, 2824, (blank), 1318`;
`2026-08-29, 2911, (blank), 1366`; `2026-08-30, 39, (blank), 6100`. In each the *cases* column
carries the **deaths** figure (2,680 / 2,824 / 2,911 all sit exactly on the death interpolant), and
for 08-30 the *recovered* column carries the **case** total 6,100 while "39" is that day's **new
confirmed deaths** (2950 − 2911 = 39). The metadata's `grid_indicators_found` lists only two
indicators for exactly these four rows, which is how the parser mislabels them.
Separately, the CSV carries **2,755 deaths on 08-25**, which is wrong: the sitrep prints CFR 48.0 %
(2755/5713 = 48.22 %, 2744/5713 = 48.03 %), the day's death split is 11 community + 18 intra-CTE = 29
(2715 + 29 = **2,744**), and the next day's split (35 + 7 = 42) reconciles only from 2,744
(2744 + 42 = 2,786 ✓). `context_summary.json` independently records that the 25 August report is
internally inconsistent, with the key-messages box repeating the previous day's 5,656 / 2,715. I use
**2,744**, from the more authoritative reading of the sitrep tables.

**(iii) Daily chain, 24 → 30 August, closes to the unit with no interpolation.**
Cases 5584 +72 = 5656 +57 = 5713 +81 = 5794 +69 = 5863 +82 = 5945 +96 = 6041 +59 = **6,100**.
Sum of daily increments 516 = 6100 − 5584 ✓.
Deaths 2680 +35 = 2715 +29 = 2744 +42 = 2786 +38 = 2824 +38 = 2862 +49 = 2911 +39 = **2,950**.
Sum 270 = 2950 − 2680 ✓.
Provincial splits for the same seven days: Ituri 61+34+52+43+66+61+44 = **361**;
North Kivu 7+18+22+13+12+28+8 = **108**; Haut-Uélé 3+5+5+11+4+7+6 = **41**; Tshopo 0+0+2+2+0+0+0 = **4**;
Bas-Uélé 1+0+0+0+0+0+1 = **2**. Sum = 361+108+41+4+2 = **516** ✓.
Community/intra-CTE death splits: community 18+11+35+23+24+41+19 = **171**; intra-CTE 17+18+7+15+14+8+20
= **99**; 171 + 99 = **270** ✓.
**No notification/cumulative discrepancy at all this week** — unlike 17–23 Aug, where the splits summed
to 561 against a cumulative rise of 563 because of the two documented +1 reconciliations (Tshopo
19 Aug, Haut-Uélé 22 Aug).

**(iv) Contested qualitative sources.** Contact tracing remains reported in contradictory terms:
INSP's own daily rate ran 83.4, 80.9, 84.6, 82.3, 87.3, 84.4, 82.4, 86.3 % on 23–30 Aug (mean ≈ 84.0 %,
below the 85 % threshold), the government said 85.5 % on 20 Aug, and Al Jazeera (31 Aug) says tracing
is failing with many infections in unmonitored people. These are different denominators and no source
reconciles them. As before I treat the case-origin measure as the one tied to transmission control, so
this stays a **not-working** signal that widens the upper tail rather than moving the median.

## 2. Scoring the prior (2026-08-25 run, +1 horizon = 2026-08-30)

The prior's +1 target date is **exactly the new anchor date**, so this is a clean score.

| Quantity (30 Aug) | Prior median | lo50–hi50 | lo90–hi90 | Observed | Verdict |
|---|---|---|---|---|---|
| DRC cases cumulative | 6,184 | 6,084–6,284 | 5,934–6,514 | **6,100** | **inside 50 %**, 1.4 % below median |
| DRC deaths cumulative | 3,012 | 2,947–3,082 | 2,862–3,262 | **2,950** | **inside 50 %**, at its lower edge |
| DRC cases new (8 d) | 670 | 570–770 | 420–1,000 | 586 | inside 50 % |
| Uganda cases / deaths | 20 / 2 | 20 / 2 | 20–24 / 2–3 | 20 / 2 | median exact |

First fully in-band run of the series. The prior assumed weekly g = 1.00; the data delivered
**0.916**. The five-round record:

| Run | Central weekly g assumed | Delivered | Error direction |
|---|---|---|---|
| 2026-07-28 | strongly rising | slower | 1.39× **high** |
| 2026-08-04 | falling | rising | **low** |
| 2026-08-11 | 0.97 | 1.19 | **low** |
| 2026-08-18 | 1.07 | 0.87 | **high** |
| 2026-08-25 | 1.00 | 0.92 | slightly **high** |

The prior also **over-corrected for right-truncation**: it carried the week 16–22 Aug forward as ~596
rather than the raw 569, and the following week came in at 516 — below both. This run therefore
applies only a **minimal** truncation allowance (§4b), and centres on the multi-week log-linear fit
rather than on the last single week (§4a), which is the discipline that finally worked.

## 3. Frame

* **Weekly reporting week-ending = Sunday. Re-verified from first principles.** 2024-01-01 was a
  Monday; 2024 is a leap year (366 d, 366 mod 7 = 2) → 2025-01-01 Wednesday; 2025 = 365 d (mod 7 = 1)
  → **2026-01-01 Thursday**. Day-of-year of 2026-08-30 = 31+28+31+30+31+30+31+30 = 242;
  (242−1) mod 7 = 241 mod 7 = 3; Thursday + 3 = **Sunday** ✓. Same remainder 3 for 09-06 (doy 249),
  09-13 (256), 09-20 (263) and 09-27 (270) ✓. forecast_date 2026-09-01 is doy 244;
  (244−1) mod 7 = 5 → **Tuesday**. Corroboration: WHO weekly external situation reports 11, 12 and 14
  carry data "as of" 26 July (doy 207, remainder 3), 2 August (214, 3) and 16 August (228, 3) — all
  Sundays ✓.
* **Horizons** (the next four Sunday week-endings on/after 2026-09-01): **+1 = 2026-09-06,
  +2 = 2026-09-13, +3 = 2026-09-20, +4 = 2026-09-27.** The DRC anchor 2026-08-30 is itself a Sunday,
  so **all four increments are clean 7-day steps** (unlike last run's 8-day +1). `+0` = anchor_date, so
  cumulative = anchor + running sum of weekly-new by construction, **at every percentile**.
* **Affected countries with active/ongoing transmission: DRC only.** Uganda's Ministry of Health
  declared its outbreak over on 28 July 2026 and **WHO formally declared it over in the last week of
  August 2026** (Al Jazeera 26 Aug; Euronews and AFP 27 Aug). The Independent (Uganda), 30 Aug, still
  gives 20 / 2. Uganda is *closed*, not contained-but-not-closed. I still emit its 16 rows for
  continuity with the five prior runs and because cross-border exposure remains live (§7) — but
  explicitly as a **closed-episode / reintroduction** forecast: median frozen at the historical
  cumulative, non-zero upper tail only. Excluded entirely: France, Germany and the unnamed European
  medevac destination (single exported/medevac cases, no in-country chain). Haut-Uélé, Tshopo,
  Bas-Uélé and South Kivu are real DRC transmission settings but have no independent series in the
  repo and sit inside the national total.
* **Anchors**
  * **DRC — `anchor_date 2026-08-30`: 6,100 confirmed cases, 2,950 confirmed deaths** (INSP SitRep
    N°108; crude CFR **48.36 %** = the 48.4 % printed; 60 of 151 health zones in 6 provinces; 246 of
    3,104 health areas). `days_from_anchor` **7 / 14 / 21 / 28**.
  * **Uganda — `anchor_date 2026-07-28`: 20 confirmed cases, 2 confirmed deaths** (MoH dashboard
    as-of 2026-07-28; metadata "Updated **35 days ago**"). Corroborated by The Independent (Uganda)
    on 30 August 2026 and by the WHO end-of-outbreak declaration. `days_from_anchor`
    **40 / 47 / 54 / 61**.

## 4. DRC — the arithmetic

### 4a. Weekly-new confirmed (Sunday-to-Sunday cumulative differences)

| Week ending (Sun) | Cases | cases/day | Deaths | deaths/day | death:case |
|---|---|---|---|---|---|
| 2026-08-02 | 3802−3262 = **540** | 77.1 | 1707−1437 = **270** | 38.6 | 0.500 |
| 2026-08-09 | 4381−3802 = **579** | 82.7 | 2011−1707 = **304** | 43.4 | 0.525 |
| 2026-08-16 | 5021−4381 = **640** | 91.4 | 2378−2011 = **367** | 52.4 | 0.573 |
| 2026-08-23 | 5584−5021 = **563** | 80.4 | 2680−2378 = **302** | 43.1 | 0.536 |
| **2026-08-30** | 6100−5584 = **516** | **73.7** | 2950−2680 = **270** | **38.6** | **0.523** |

Week-on-week ratios, cases: 1.072, 1.105, **0.880, 0.916**; deaths: 1.126, 1.207, **0.823, 0.894**.
Two-week geometric mean, cases: √(0.880 × 0.916) = √0.80608 = **0.8978/week**.

**Log-linear fits (the numbers I centre on).**
*Four Sunday weeks 579, 640, 563, 516*, x = 0…3: ln y = 6.36130, 6.46147, 6.33328, 6.24613;
ȳ = 6.350545; Σ(x−x̄)² = 5;
Σ(x−x̄)(y−ȳ) = −0.016133 − 0.055463 − 0.008633 − 0.156623 = **−0.236852**;
slope = −0.047370 → **g = e^(−0.04737) = 0.9537/week**; fitted level at the last week
= e^(6.350545 − 0.071055) = e^6.279490 = **533**.
*Five Sunday weeks 540, 579, 640, 563, 516*, x = 0…4: ȳ = 6.338750; Σ(x−x̄)² = 10;
Σ(x−x̄)(y−ȳ) = +0.09436 − 0.02255 + 0 − 0.00547 − 0.18524 = **−0.11890**;
slope = −0.011890 → **g = 0.9882/week**; fitted level = e^(6.338750 − 0.023780) = **553**.
*Deaths, four weeks 304, 367, 302, 270*: ln y = 5.71703, 5.90536, 5.71043, 5.59842; ȳ = 5.732810;
Σ(x−x̄)(y−ȳ) = 0.02367 − 0.086275 − 0.011190 − 0.201585 = **−0.27538**; slope = −0.055076 →
**g = 0.9464/week**.

**Four framings — two-week realised 0.898, four-week case fit 0.954, four-week death fit 0.946,
five-week case fit 0.988 — agree on a decline of roughly −1 to −10 %/week, centred near −5 %.**
The 2026-08-25 run's plateau read is superseded by a shallow decline; nothing supports a steep one.

### 4b. Right-truncation on the last day — quantified, and small this week

Daily confirmations 24–30 Aug: 72, 57, 81, 69, 82, 96, **59**. Day-of-week means over the last three
weeks: Sun (76, 70, 59) **68.3**; Mon (68, 84, 72) 74.7; Tue (117, 103, 57) 92.3; Wed (99, 82, 81)
87.3; Thu (62, 85, 69) 72.0; Fri (116, 83, 82) 93.7; Sat (102, 56, 96) 84.7. Overall daily mean over
10–30 Aug = (6100 − 4381)/21 = **81.9**. **Sunday is intrinsically the lowest reporting day
(83 % of the mean), and 59 is 86 % of the Sunday mean** — a mild shortfall, and one that largely
cancels because I use Sunday-to-Sunday windows throughout.

Three indicators on 30 August:
* national alerts **1,628** vs a 25–30 Aug mean of 1,986 (−18 %);
* validated suspected cases **258** vs a 25–30 Aug mean of 366 (−29 %);
* but **Ituri samples analysed 311**, *above* the 26–30 Aug mean of 291, at a positivity of **14.1 %**
  (the week's lowest), and **North Kivu samples 199**, the week's highest, at **4.0 %** positivity.

So the laboratory denominator on 30 August was **not** depressed — the low count is low yield, not low
testing. I therefore carry the week forward at **≈ 520**, i.e. the raw 516 nudged 0.8 % toward the
four-week fitted 533, rather than the +27 (+4.7 %) adjustment the prior run applied and which the data
subsequently contradicted.

### 4c. Is the fall real, or a testing/reporting artifact? (the discriminating test)

**Ituri (82.2 % of cumulative cases; 70.0 % of the anchor week's confirmations).** Comparable
five-day laboratory windows (23–25 Aug lab data are absent from the repo, so I use 16–20 vs 26–30):

| Window | Samples | New-case positives | Samples/day | Positivity |
|---|---|---|---|---|
| 16 – 20 Aug | 248+287+307+265+344 = **1,451** | 63+52+82+56+63 = **316** | 290.2 | **21.8 %** |
| 26 – 30 Aug | 152+292+358+342+311 = **1,455** | 52+43+66+61+44 = **266** | 291.0 | **18.3 %** |

**North Kivu:**

| Window | Samples | Positives | Samples/day | Positivity |
|---|---|---|---|---|
| 16 – 20 Aug | 144+192+101+127+117 = **681** | 11+26+12+18+17 = **84** | 136.2 | **12.3 %** |
| 26 – 30 Aug | 185+185+185+157+199 = **911** | 22+13+12+28+8 = **83** | 182.2 | **9.1 %** |

**Combined Ituri + North Kivu: samples 2,132 → 2,366 (+11.0 %) while positivity fell 18.8 % → 14.8 %
(−21 % relative) and positives fell 400 → 349 (−12.8 %).** A widening denominator dilutes positivity,
so a fall in positivity *on a widening denominator* cannot be produced by ascertainment contraction.
This is the second consecutive week in which the lab data point the same way, and it is the single
strongest reason the median now declines rather than plateaus.

**Second leg — the surveillance funnel widened while confirmations fell.** Directly-read six-day
comparisons (23–24 Aug alerts come from `context_summary.json`): alerts 18–23 Aug
1840+1904+1588+1656+1164+1539 = **9,691** → 25–30 Aug 2371+2026+2033+2025+1830+1628 = **11,913**
(**+22.9 %**); validated suspected cases 389+366+301+345+212+277 = **1,890** → 390+431+400+395+320+258
= **2,194** (**+16.1 %**). Confirmations fell 8.3 % against a 16–23 % *rise* in the funnel. The fall is
therefore not a surveillance collapse.

**Third leg — the detection-ceiling diagnostic does not fire.** The signature of saturated detection
is flat cases with a *rising* death:case ratio. Here cases and deaths fell together (−8.3 %, −10.6 %)
and the same-week ratio is flat-to-down: 0.573, 0.536, **0.523**.

**Fourth leg — Ituri, the epicentre, is easing on its own numbers.** Provincial weekly confirmations
398 (17–23 Aug) → **361** (24–30 Aug), −9.3 %; Ituri's share of the national cumulative 84.8 %
(16 Aug) → 83.6 % (22 Aug) → **82.2 %** (30 Aug); bed capacity up 965 → 978 with occupancy flat at
53–57 %.

**Counter-evidence that stops me imposing a steeper decline or a turning point.**
1. **Three more health zones this week**: Ganga (Bas-Uélé) 24 Aug → 58; **Biena and Manguredjipa (both
   North Kivu) 26 Aug → 60 of 151**. North Kivu went 13/34 → **15/34** affected zones. Effectiveness
   reporting says fatality in the two new zones is well above the national average, attributed to
   delayed response.
2. **North Kivu treatment capacity has gone into over-saturation**: occupancy 87.9 % (23 Aug) → 94.2 %
   (25 Aug) → 103.9 % (26 Aug) → 105.5 % (27 Aug) → 107.3 % (28 Aug) → **128.2 % (30 Aug, 282 patients
   for 220 beds)**, with suspected cases isolated in facilities that are not treatment centres. NK
   admissions rose through the week (32, 53, 69, 89, 75, …, 75).
3. **The community-death share rose**: community deaths confirmed by post-mortem swab were
   171 of 302 = **56.6 %** in 17–23 Aug and 171 of 270 = **63.3 %** in 24–30 Aug. More decedents are
   again being found only in the community — the opposite of last week's easing signal.
4. **Haut-Uélé is flat at 41 cases both weeks on tiny volumes** (11–31 samples/day) with positivity of
   **100 % on 27 Aug**, 35.2 % on 30 Aug, 22.6 % on 29 Aug — an undercount of unknown size — and it
   still has no standards-compliant CTE at Isiro or Wamba.
5. **Tshopo re-activated** (0 cases 17–23 Aug → 4 cases 24–30 Aug) and Bas-Uélé went 1 → 2.
6. **Schools reopen on 1 September**, inside the window, in Ituri and North Kivu, over the objection of
   parents and teachers; the medRxiv 23 Aug framework puts national "introduction pressure" at
   **≈ 11 infected school-age children (2.5–97.5 %: 5.6–21.0)** with Bunia, Rwampara, Nizi, Katwa and
   Nia-Nia ranked highest. With a 10–16 day interval between cases this would surface in confirmations
   at **+3/+4**, which is where I widen most.
7. **Violence and denialism continue**: response team attacked at Mambasa on **29 August**; 13 major
   incidents since May with no arrest or conviction; named Bunia neighbourhoods refusing cooperation;
   >40 health professionals dead per Guterres.
8. **Contact tracing is flat to down** (INSP daily 80.9–87.3 %, mean ≈ 84.0 %, below the 85 %
   threshold; 82.4 % on 29 Aug vs the government's 85.5 % on 20 Aug), and Bas-Uélé (48–63 %) and
   Haut-Uélé (57–79 %) are far below.
9. **Every documented revision in this series has been upward, never downward**, and a live backlog
   exists: Ituri carried **314 (29 Aug) and 329 (30 Aug) confirmed deaths still awaiting allocation**
   to a health zone, and Africa CDC has called for discordant data to be reconciled quickly.
10. **The IHR Emergency Committee assessed the growth-rate indicator as "very high" as recently as
    12 August** and maintained the PHEIC, with case-based Rt 1.24 and mortality-based Rt 1.55 over
    17 May–12 August.

### 4d. Central path for cases

Level entering the window: **r₀ ≈ 520 cases/week ≈ 74.3/day** (§4b) — just above the observed 516,
below the four-week fitted 533 and the five-week fitted 553.

Central weekly growth **0.95, 0.95, 0.94, 0.94** — a shallow decline that steepens marginally.
*Why 0.95 and not 0.90:* one-and-a-bit weeks of realised −10 % is exactly the kind of single-window
signal that produced four of the five prior misses; three new health zones opened; NK capacity is
128 % over-saturated with rising admissions; the community-death share rose; Tshopo re-activated; and
schools reopen on day 1 of the window. *Why 0.95 and not 1.00:* positivity fell 21 % on an 11 % wider
denominator for the second consecutive week, the surveillance funnel widened 16–23 % while
confirmations fell, deaths fell with cases and the death:case ratio is flat, and Ituri is easing on
its own provincial numbers. *Why the mild 0.94 at +3/+4:* capacity keeps expanding (Ituri 965 → 978
beds, NK 206 → 220, Matanda CTE erection, Isiro works resumed, a new MSF centre at Beni), 19
laboratories now process >3,000 samples/day, and the Ervebo campaign — though outside the epicentre
and of unproven cross-protection — starts inside the window. **No turning point is imposed: the median
never declines faster than the four-week log-linear fit of 0.954.**

| Horizon | days | mean daily rate | increment | implied weekly g |
|---|---|---|---|---|
| +1 (to 06 Sep) | 7 | 70.7 | **495** | 0.95 |
| +2 (to 13 Sep) | 7 | 67.1 | **470** | 0.95 |
| +3 (to 20 Sep) | 7 | 63.0 | **440** | 0.94 |
| +4 (to 27 Sep) | 7 | 59.3 | **415** | 0.94 |

(Arithmetic: 520 × 0.95 = 494.0 → **495**. 494.0 × 0.95 = 469.3 → **470**. 469.3 × 0.94 = 441.1 →
**440**. 441.1 × 0.94 = 414.6 → **415**.)

Cumulative: 6100 + 495 = **6,595**; +470 = **7,065**; +440 = **7,505**; +415 = **7,920**.

**Benchmark checks.**
(a) The WHO stochastic SEIRD *central* scenario is **≈ 8,210 cases by September 2026**; my median at
27 September is **7,920**, i.e. **3.5 % below** the WHO central, and its low (~870) and high (>66,000)
scenarios bracket P05 and P95 with room to spare.
(b) Implied Rt: r = ln(0.95)/7 = −0.0073276/day at +1 and ln(0.94)/7 = −0.0088398/day at +4; with the
US CDC-cited **average interval between cases of 10–16 days** (mid-point 13 d), Rt ≈ e^(−0.09526) =
**0.91** at +1 and e^(−0.11492) = **0.89** at +4 — a modest sustained decline, against the IHR EC's
period-average case-based Rt of 1.24 (17 May–12 Aug) and R0 2.51. My **P75 path implies Rt ≈ 1.04 and
P95 ≈ 1.25**, so the upper half of my interval spans exactly the WHO/IHR-EC period-average regime.
(c) WHO's 100-day statement gives a **daily average of ~90 confirmed cases over the first three
months**; my median runs 70.7 → 59.3/day, i.e. a clearly easing but still very large epidemic.
(d) At the IHR EC's **3–4× under-ascertainment**, my +4 median maps to **23,800–31,700 true cases**.

### 4e. Deaths and CFR

Same-week new deaths / new cases on the Sunday weeks: 0.500, 0.525, 0.573, 0.536, **0.523** — mean of
the last three **0.544**, of the last two **0.530**.

Crude cumulative CFR: 44.90 % (2 Aug) → 45.90 % (9 Aug) → 47.36 % (16 Aug) → 47.99 % (23 Aug) →
**48.36 %** (30 Aug). Step-ups **+1.00, +1.46, +0.63, +0.37 pp/week** — clearly decelerating.
Resolved-case CFR: 2911/(2911+1366) = **68.06 %** (29 Aug; the 30 Aug recovery total is absent from
the CSV), against 68.77 % (22 Aug) and 69.09 % (15 Aug) — slowly falling.
Recoveries 1,200 (22 Aug) → **1,366** (29 Aug) = 166 in 7 days (23.7/day).

Central same-week ratio **0.520, 0.515, 0.510, 0.505** — just below the observed 0.523, easing very
gently because (i) installed beds rose in Ituri (965 → 978), North Kivu (206 → 220) and via the new MSF
centre at Beni, (ii) Ervebo is being given to front-line and health workers from 27 August, and (iii)
19 laboratories now turn samples round faster. It stays far above the historical BDBV **25–51 %** band
because these reported confirmations are **death-enriched by post-mortem swabbing** (171 of the week's
270 confirmed deaths were community deaths confirmed by swab), and it is held from falling faster by
the *rising* community-death share, NK's 128 % over-saturation, the Mambasa attack and Bunia denialism.

* +1: 0.520 × 495 = 257.4 → **257**; cumulative **3,207**
* +2: 0.515 × 470 = 242.1 → **242**; cumulative **3,449**
* +3: 0.510 × 440 = 224.4 → **224**; cumulative **3,673**
* +4: 0.505 × 415 = 209.6 → **210**; cumulative **3,883**

Implied crude cumulative CFR: **48.63 %, 48.82 %, 48.94 %, 49.03 %** — step-ups from 48.36 % of
+0.27, +0.19, +0.12, +0.09 pp, continuing the observed deceleration (+1.46 → +0.63 → +0.37 pp) and
bounded far below the 68.06 % resolved-case figure. Implied deaths/day at +1 = 257/7 = **36.7**,
against 38.6 observed over 24–30 Aug ✓. Increment CFR over the four weeks 933/1,820 = **51.3 %**,
**below** the observed last fortnight (302+270)/(563+516) = 572/1,079 = **53.0 %**.

### 4f. Intervals (coherent percentile paths)

Each percentile is a **single internally consistent scenario path**, so `cumulative = anchor + Σ new`
holds exactly at every percentile, not only at the median.

**Calibrating the width.** Clean week-on-week ratios since mid-July (the 20–26 July week net of its
documented +272 retrospective dump): 1.233, 0.952, 1.072, 1.105, 0.880, 0.916. Log values 0.2094,
−0.0492, 0.0695, 0.0998, −0.1278, −0.0878; mean 0.01898; Σ of squared deviations 0.08294; variance
(n−1 = 5) 0.016588 → **SD = 0.129 per week in log space**. A one-week 50 % interval is therefore
×e^(±0.6745 × 0.129) = ×0.917 to ×1.091, and a 90 % interval ×0.809 to ×1.236. On a +1 median of 495
that is 454–540 (50 %) and 400–612 (90 %) before adding dump risk on the upside.

| Path | +1 increment | weekly g (+2…+4) | death:case | Scenario |
|---|---|---|---|---|
| **P05** | 405 | 0.80, 0.80, 0.81 | 0.48→0.42 | The decline accelerates as Ituri's easing generalises to North Kivu and the response scale-up (19 labs, >1,300 beds, MSF Beni, Ervebo for HCWs) bites; and, simultaneously, the Mambasa-type attacks and Haut-Uélé/Bas-Uélé non-reporting suppress confirmations |
| **P25** | 450 | 0.91, 0.90, 0.91 | 0.50→0.47 | The realised two-week pace (0.898/week) continues without further steepening |
| **P50** | 495 | 0.95, 0.94, 0.94 | 0.520→0.505 | Shallow decline, centred on the four-week log-linear fit (§4d) |
| **P75** | 550 | 1.02, 1.03, 1.03 | 0.56→0.59 | The two falling weeks prove partly a reporting dip; NK (128 % over-saturated, two new zones), Haut-Uélé, Tshopo and Bas-Uélé offset Ituri's easing; the 1 September school reopening seeds new chains that surface at +3/+4 |
| **P95** | 730 | ~1.13–1.15 plus dumps | 0.62→0.66 | Re-acceleration along the Beni–Butembo–Biena/Manguredjipa and Nia-Nia–Kisangani/Isiro–Buta corridors, school-reopening amplification, **plus harmonisation dumps**. Sized on precedent: the 22 July dump was 272 cases = 8.5 % of the then-cumulative; 8.5 % of 6,100 ≈ 520, split ~150 into +1 and ~370 across +2…+4, on top of underlying growth of ~1.10/week. Ituri's 329 unallocated deaths make a reconciliation live |

**Case increments and cumulatives**
P05 405 / 325 / 260 / 210 → 6,505 / 6,830 / 7,090 / 7,300
P25 450 / 410 / 370 / 340 → 6,550 / 6,960 / 7,330 / 7,670
P50 495 / 470 / 440 / 415 → 6,595 / 7,065 / 7,505 / 7,920
P75 550 / 560 / 575 / 590 → 6,650 / 7,210 / 7,785 / 8,375
P95 730 / 830 / 950 / 1,070 → 6,830 / 7,660 / 8,610 / 9,680

**Death increments and cumulatives**
P05 195 / 150 / 115 / 90 → 3,145 / 3,295 / 3,410 / 3,500
P25 225 / 200 / 180 / 160 → 3,175 / 3,375 / 3,555 / 3,715
P50 257 / 242 / 224 / 210 → 3,207 / 3,449 / 3,673 / 3,883
P75 308 / 320 / 335 / 350 → 3,258 / 3,578 / 3,913 / 4,263
P95 455 / 525 / 620 / 705 → 3,405 / 3,930 / 4,550 / 5,255

**Asymmetry is deliberate.** At +4, cases: median 7,920, lo90 7,300 (−620), hi90 9,680 (+1,760) — a
2.8:1 upside skew, wider than last run's 2.0:1 in *relative* terms even though the absolute 90 % width
narrows from 3,630 to 2,380. The narrowing is justified: the anchor is fully attested and internally
consistent to the unit, the direction question has now been answered the same way for two consecutive
weeks by four independent indicator families, and the +1 step is 7 days rather than 8. The residual
skew reflects (i) three new health zones and NK over-saturation, (ii) the 1 September school
reopening, (iii) a live 329-death allocation backlog and an unbroken record of upward-only revisions,
and (iv) my own record of under-calling growth in two of five prior rounds. Reporting *suppression*
is real but bounded — a cumulative series cannot fall.

**Implied cumulative crude CFR at +4 by path:** 3500/7300 = **47.95 %**; 3715/7670 = **48.44 %**;
3883/7920 = **49.03 %**; 4263/8375 = **50.90 %**; 5255/9680 = **54.29 %**. All lie between the observed
crude **48.36 %** and the 68.06 % resolved-case figure (P05 dips 0.4 pp below the current crude, which
is the arithmetic consequence of an increment CFR below the running average, not an inconsistency).
**Increment** CFRs over the four weeks: 550/1,200 = **45.8 %** (P05), 765/1,570 = **48.7 %** (P25),
933/1,820 = **51.3 %** (P50), 1,313/2,275 = **57.7 %** (P75), 2,305/3,580 = **64.4 %** (P95). P05 and
P25 sit inside the historical BDBV **25–51 %** band; P50 is at its top edge; P75 and P95 exceed it,
defensible only because the *observed* same-week ratio has run 0.523–0.573 for four consecutive weeks
in this post-mortem-enriched reported series. The P50 increment CFR (51.3 %) is **below** the last
fortnight's observed 53.0 %.

## 5. What changed from the prior run, and why

1. **The plateau becomes a shallow decline.** Sunday weeks 640 → 563 → **516**; deaths 367 → 302 →
   **270**. The four-week log-linear fit moved from +2.8 %/week to **−4.6 %/week** on cases and
   **−5.4 %** on deaths. Central g goes from 1.00 → 0.96 to **0.95 → 0.94**; the +4 case median falls
   from 7,849 (20 Sep) to **7,920 (27 Sep)** — i.e. essentially flat in level on a horizon one week
   further out, which is what a decline looks like in cumulative terms.
2. **The laboratory evidence repeated itself.** Last week Ituri positivity fell on flat-to-rising
   volume; this week Ituri + North Kivu positivity fell **18.8 % → 14.8 %** on volume **+11.0 %**.
   Two independent weeks pointing the same way is what moved the median off the plateau.
3. **The surveillance funnel widened while confirmations fell** — alerts **+22.9 %**, validated
   suspected cases **+16.1 %** on directly-read six-day windows. This rules out the "surveillance
   collapse" explanation more cleanly than last week, when the funnel was flat.
4. **Two easing signals from last week reversed.** The community-death share went **58.4 % → 56.6 %
   → 63.3 %** (back up), and Ituri bed occupancy stopped falling (flat at 53–57 % on 978 beds instead
   of 55.0 % → 46.3 %). North Kivu, previously "flat", is now **128.2 % over-saturated** with two new
   health zones and rising admissions, even though its confirmed weekly count fell 121 → 108.
5. **Geographic expansion accelerated then stopped.** Three new zones in four days (Ganga 24 Aug;
   Biena and Manguredjipa 26 Aug) taking the total 57 → **60 of 151**, then **none on 27–30 August**.
6. **Vaccination actually started** — 27 August, Kisangani, front-line/health workers, 2,000 doses to
   Tshopo/Bas-Uélé, >50,000 of 70,000 doses received, 20,000 reserved for a BDBV-protection trial. It
   is **outside the Ituri epicentre**, uses a vaccine of unproven cross-protection against Bundibugyo,
   and first doses were only administered on 30 August. It contributes to P05, not to the median.
7. **A new dated upside risk inside the window:** schools reopen **1 September** in Ituri and North
   Kivu against parent/teacher objections, with a repo-traceable "introduction pressure" estimate of
   ≈ 11 infected school-age children nationally. This is why the +3/+4 upper tail widens fastest.
8. **Uganda closed formally.** WHO declared the Ugandan outbreak over in the last week of August; The
   Independent (Uganda) on 30 August still gives 20 / 2. The Uganda rows become a pure reintroduction
   tail and the working hazard is cut from 12 %/week to 10 %/week (§7).
9. **Truncation handling corrected.** The prior run's +4.7 % truncation uplift proved wrong; this run
   applies +0.8 %, because on 30 August the *laboratory* denominator was normal-to-high even though
   alerts and validations dipped.

## 6. Assumptions and where the data were too thin

1. **Reported ≠ true.** The IHR Emergency Committee's own triangulation puts the true epidemic at
   **3–4× reported** (revised up from the 2–4× carried last week). This forecasts the *reported
   confirmed* series only. It says nothing about curve-shape change in true incidence, spillover, or
   under-ascertainment.
2. **The anchor is directly attested** (INSP N°108, 30 Aug, 6,100 / 2,950, CFR 48.4 % ✓) but the
   30 August *case* total is mislabelled in the processed CSV and is taken from the spread summary's
   quotation of that sitrep. It is cross-checked three ways: the printed CFR reproduces to 0.04 pp;
   the daily provincial splits sum to the increment exactly; and the 28 August value (5,945 / 2,862)
   comes independently from the GitHub CSVs.
3. **Four column-shifted CSV rows** (08-23, 08-27, 08-29, 08-30) and **one wrong value** (08-25 deaths
   2,755 instead of 2,744) are resolved against the printed CFRs, the daily death splits and the
   surrounding series (§1a-ii). No PDF in this repo has `downloaded_report: true`, so every INSP value
   here is a parse or a narrative quotation, not a read of the source document.
4. **No harmonisation dump is reported in 24–30 August** — the provincial splits sum exactly to the
   cumulative increment with no residual. This week's fall is therefore treated as signal. But Ituri's
   **329 unallocated confirmed deaths** are a live reconciliation risk carried in the P75/P95 paths.
5. **Laboratory data for 23–25 August are absent from the repo**, so the positivity comparison uses
   16–20 vs 26–30 August five-day windows rather than full weeks. Both windows have near-identical
   Ituri volume (1,451 vs 1,455 samples), which is why I prefer them.
6. **CFR mechanism.** Deaths are modelled off same-window cases at 0.505–0.520, not off a lagged
   infection-fatality logic, because BDBV confirmations here are largely post-mortem (63.3 % of the
   week's confirmed deaths). If capacity expansion pulls more deaths inside ETCs, deaths land near
   lo50; if the rising community-death share and NK over-saturation persist, deaths land near hi50.
7. **Ervebo is in the intervals, not the median.** rVSV-ZEBOV is licensed against *Zaire* ebolavirus;
   cross-protection against Bundibugyo is explicitly unproven (WHO), the campaign began 27 August in
   **Tshopo and Bas-Uélé, not Ituri**, only 2,000 doses were designated there, and first doses were
   administered on 30 August. Even under a best case the effect on *reported confirmed cases* by
   27 September is marginal. It contributes to the P05 path only.
8. **Mobility used qualitatively, with one numerical exception.** The mirror is unchanged since
   2026-07-27 for a **fifth** week: IDP matrices end 2025-12-22; the March Flowminder inflow/outflow
   files are byte-identical (directionally unusable); short-trip origin rows repeat one cohort-level
   profile. Only the static Uganda PoE vector is used numerically, in §7.
9. **Too thin for a defensible separate forecast:** province-level series (Haut-Uélé, Tshopo and
   Bas-Uélé cases are attached to the Nia-Nia axis and have no independent series; Haut-Uélé's
   11–31 samples/day at 17–100 % positivity is an undercount of unknown size); the suspected series
   (`national_cumulative_suspected_deaths` stops 2026-07-11, `national_cumulative_suspected_cases`
   stops 2026-08-04); and any spatial metapopulation forecast, for the mobility reasons above.
10. **France/Germany/the unnamed medevac destination are not forecast:** single exported or medevac
    cases in recovered or isolated responders, no in-country chain.

## 7. Uganda — closed episode, reintroduction tail only

Evidence: 20 confirmed cases and 2 confirmed deaths since 15 May; **last confirmed case 21 June**;
0 new cases on every one of the 37 days from 22 June to 28 July in the daily series; the 21 and
28 July snapshots identical on every field (0 admissions, 0 active contacts, 821/831 contacts through
21-day follow-up, 18 recoveries, 5,465 travellers screened, 3,525 persons tested → positivity
20/3,525 = **0.57 %**). Uganda's MoH declared the outbreak over on 28 July 2026 and **WHO formally
declared it over in the last week of August 2026**. **The Independent (Uganda), 30 August 2026, still
gives 20 confirmed cases (15 imported, 5 local), 18 recoveries and 2 deaths** — this is the latest
corroborated Uganda zero and the hazard clock runs from **2026-08-30**, the same date as the DRC
anchor. The dashboard metadata reads "Updated **35 days ago**", so no Uganda situation report arrived
this week.

* **Median 0 new cases and 0 new deaths at every horizon; cumulative frozen at 20 / 2.** These rows
  forecast a *reported reintroduction*, not continuing transmission.
* **Reintroduction pressure eased slightly this week.** The three health zones newly affected in DRC
  (Ganga in Bas-Uélé; Biena and Manguredjipa in North Kivu) are **inland, none of them a
  point-of-entry zone**. The affected border zones are unchanged from last week: adding
  `cross_border__poe_passengers__static.csv` over Mutwanga/Mpondwe 7,326, Kamango/Busunga 9,158,
  Mahagi/Goli 4,150, Aru/Vurra 3,964, Ariwara/Odramacaku 3,137 and Boga/Ntoroko 1,846 gives
  **29,581 mean weekly crossings out of affected health zones**, the same as last week. Against that,
  DRC national incidence fell for a second week, Uganda has now gone **70 days** (21 June →
  30 August) with zero confirmed cases while DRC grew from ~1,050 to 6,100, all 831 contacts are
  closed, mobile labs remain at Bwera and Arua, and Uganda is now supporting treatment and laboratory
  capacity **inside DRC at Aru and Kasenyi**, with two more centres planned.
* **Hazard arithmetic.** WHO's stochastic SEIRD gives Uganda a 94.2 % importation probability over
  12 weeks → λ = ln(1/0.058)/12 = 2.8473/12 = 0.2373/week → 1 − e^(−4 × 0.2373) = **61 %** over four
  weeks. I discount that heavily against Uganda's actual record and **cut the working hazard from
  12 % to 10 %/week** of a *reported* confirmed case, because DRC incidence declined for a second week
  and no new border health zone was affected. Consistency check: at 10 %/week,
  P(0 in 70 days) = 0.90^10 = **0.349** — a 70-day zero run is unsurprising but not comfortable, which
  is the right calibration. With d = 7, 14, 21, 28 days from 30 August to the four horizons:
  P(0) = 0.90^(d/7) = **0.900, 0.810, 0.729, 0.656** → P(≥1) = **10.0 %, 19.0 %, 27.1 %, 34.4 %**.
* Therefore **lo90 = lo50 = median = 0** at every horizon (P(0) ≥ 0.656 > 0.25 throughout).
  **hi50 (75th percentile of the cumulative count)** uses a cluster-size distribution
  P(1|≥1) ≈ 0.40, P(2|≥1) ≈ 0.25, P(3|≥1) ≈ 0.15, P(4|≥1) ≈ 0.08 at +1 (small clusters dominate:
  border screening, mobile labs at Bwera/Arua, a rehearsed response and now Uganda-run facilities at
  Aru/Kasenyi, unlike the unrecognised Kampala hospital chain of May), with slightly heavier tails at
  later horizons to allow an early cluster to grow.
  +1: P(X = 0) = 0.900 ≥ 0.75 → hi50 = 20.
  +2: P(X = 0) = 0.810 ≥ 0.75 → hi50 = 20.
  +3: P(X = 0) = 0.729 < 0.75; P(X ≤ 1) = 0.729 + 0.271 × 0.40 = **0.837** → hi50 = 21.
  +4: P(X = 0) = 0.656 < 0.75; P(X ≤ 1) = 0.656 + 0.344 × 0.40 = **0.794** → hi50 = 21.
  The P75 path is therefore cumulative **20 → 20, 20, 21, 21** → new **0, 0, 1, 0**.
* **hi50 deaths stays 0 / cumulative 2** throughout: P(≥1 death by +4) ≈ 0.344 × ~0.45 ≈ **15.5 %**
  < 25 %.
* **P95 path (marginal 95th percentile of the cumulative at each horizon).**
  +1: need P(X ≤ x) ≥ 0.95 with P(0) = 0.900 → conditional quantile (0.95 − 0.900)/0.100 = 0.50;
  P(≤1|≥1) = 0.40 < 0.50, P(≤2|≥1) = 0.65 ≥ 0.50 → x = 2 → cumulative **22**.
  +2: (0.95 − 0.810)/0.190 = 0.737; conditional cum by +2 (0.35, 0.58, 0.73, 0.82) → x = 4 → **24**.
  +3: (0.95 − 0.729)/0.271 = 0.816; conditional cum by +3 (0.32, 0.53, 0.67, 0.77, 0.84) → x = 5 →
  **25**.
  +4: (0.95 − 0.656)/0.344 = 0.855; conditional cum by +4 (0.30, 0.50, 0.63, 0.72, 0.79, 0.84, 0.88)
  → x = 7 → **27**.
  So hi90 cumulative **22, 24, 25, 27** → new **2, 2, 1, 2**. The declining "new" row is the increment
  of a marginal-quantile cumulative path, not a separate scenario.
  hi90 deaths: P(≥1 death) ≈ P(≥1 case) × 0.45 = 0.045, 0.086, 0.122, 0.155 → the strict 95th at +1
  is 0 additional deaths (P(0) = 0.955), but I set **hi90 deaths cumulative 3, 3, 4, 5** (new
  **1, 0, 1, 1**) because that boundary is marginal (4.5 % vs 5 %), the 0.45 fatal-fraction is itself
  uncertain, and a zero-width upper bound would understate genuine upside. Implied CFR on the hi90
  four-week increment 3/7 = **42.9 %**, inside the historical BDBV 25–51 % band; at +2, 1/4 = 25.0 %;
  at +3, 2/5 = 40.0 %. Deaths are deliberately *not* set at the conditional 95th percentile of the
  95th-percentile case path, which would compound two tails.

## 8. Self-check

* Ordering `lo90 ≤ lo50 ≤ median ≤ hi50 ≤ hi90` holds on all 32 rows; all values are **non-negative
  integers**.
* **Intervals widen with horizon.** DRC cases cumulative 90 % width: **325 → 830 → 1,520 → 2,380**;
  50 % width **100 → 250 → 455 → 705**. DRC cases *new* 90 %: 325 → 505 → 690 → 860; 50 %:
  100 → 150 → 205 → 250. DRC deaths cumulative 90 %: **260 → 635 → 1,140 → 1,755**; 50 %:
  83 → 203 → 358 → 548. DRC deaths *new* 90 %: 260 → 375 → 505 → 615; 50 %: 83 → 120 → 155 → 190.
  Uganda cumulative 90 % width: cases 2 → 4 → 5 → 7; deaths 1 → 1 → 2 → 3 (non-decreasing); 50 % width
  on cumulative cases 0 → 0 → 1 → 1 (non-decreasing). *Exception noted:* Uganda **new**-case and
  **new**-death 50 %/90 % widths are non-monotone at the unit level (e.g. new cases hi90 2, 2, 1, 2)
  because each percentile is a coherent integer *cumulative* path whose increments need not be
  monotone; the band that matters (cumulative) is monotone.
* **Cumulative ≥ anchor everywhere** (DRC minimum 6,505 ≥ 6,100 cases and 3,145 ≥ 2,950 deaths;
  Uganda 20 / 2), and **cumulative = anchor + Σ new at every percentile**. Worked examples:
  DRC median cases 6100+495 = 6595, +470 = 7065, +440 = 7505, +415 = 7920; DRC hi90 deaths
  2950+455 = 3405, +525 = 3930, +620 = 4550, +705 = 5255; DRC lo90 cases 6100+405 = 6505, +325 = 6830,
  +260 = 7090, +210 = 7300; DRC hi50 cases 6100+550 = 6650, +560 = 7210, +575 = 7785, +590 = 8375;
  DRC lo50 deaths 2950+225 = 3175, +200 = 3375, +180 = 3555, +160 = 3715; Uganda hi90 cases
  20+2 = 22, +2 = 24, +1 = 25, +2 = 27; Uganda hi50 cases 20+0 = 20, +0 = 20, +1 = 21, +0 = 21;
  Uganda hi90 deaths 2+1 = 3, +0 = 3, +1 = 4, +1 = 5.
* **Implied cumulative CFR at +4 by path:** 47.95 / 48.44 / 49.03 / 50.90 / 54.29 % — all inside the
  band set by the observed crude **48.36 %** and the resolved-case **68.06 %**. Increment CFRs
  45.8–64.4 %, with P05 and P25 inside the historical BDBV 25–51 % band, P50 at its top edge, and
  P75/P95 above it for the post-mortem-enrichment reason in §4e — and the P50 increment CFR (51.3 %)
  is **below** the last fortnight's *observed* 53.0 %.
* **16 rows per country** (2 metrics × 2 types × 4 horizons), **32 rows** total; header matches the
  2026-08-25 schema exactly:
  `forecast_date,anchor_date,days_from_anchor,country,metric,type,horizon,horizon_date,median,lo50,hi50,lo90,hi90`.
* Every figure above traces to one of the files listed in §1; the four column-shifted rows and the one
  wrong CSV value are itemised in §1a with their primary-source citations, and no figure is carried
  from memory or from outside this repository.
