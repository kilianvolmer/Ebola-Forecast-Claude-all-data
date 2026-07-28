# Cross-border spillover forecast — BDBV 2026 (DRC + Uganda) → land-border neighbours

**forecast_date:** 2026-07-28 (from run context; no clock available)
**anchor:** DRC national cumulative **3,200 laboratory-confirmed cases / 1,405 confirmed deaths (CFR 43.9%)**, **anchor_date = 2026-07-25**
**source_countries:** `DRC;Uganda`
**Output CSV:** `/home/user/Ebola-Forecast-Claude-all-data/forecasts/spread/2026-07-28.csv` (80 rows = 9 neighbours × 2 events × 4 horizons + 8 `ANY_NEIGHBOUR` rows)
**Prior companion file:** none — `Glob` on `reasoning/**/*.md` and `forecasts/**/*.csv` returned no files. This is the first run; no prior to update.

---

## 1. Sources actually read in this repository

| File | What was taken from it |
|---|---|
| `data/processed/DRC_numerical_data_daily.csv` | DRC daily cumulative series 2026-05-14 → **2026-07-25**: 3,200 confirmed cases, 1,405 confirmed deaths, 571 recovered, 773 suspected in isolation, 12,010 under investigation |
| `data/processed/DRC_numerical_data_daily_metadata.json` | Confirms latest INSP SitRep N°72, data date 2026-07-25, values 3200 / 1405 (provenance: INRB-UMIE/BDBV2026-Data mirror of insp.cd) |
| `data/processed/uganda/numerical_data_uganda_cases.csv` | Uganda daily series 2026-05-15 → **2026-07-21**: cumulative 20 confirmed; **last new confirmed case 2026-06-21**; zero new cases on all 30 subsequent reporting days |
| `data/processed/uganda/numerical_data_uganda_numerical_values.csv` | Uganda snapshot 2026-07-21: 20 confirmed, 2 deaths, 18 recoveries, **0 current admissions, 0 active contacts under follow-up**, **15 imported / 5 local cases**, 831 contacts listed and all completing 21-day follow-up, 5,465 travellers screened, 2,105 inbound / 1,714 outbound travellers |
| `data/processed/uganda/numerical_data_uganda_metadata.json` | Uganda dashboard as-of 2026-07-21 |
| `data/spread-summaries/spread_summary.json` | Per-location spread records: DRC country record (48/140 health zones affected in 5 provinces, 47 active, as of 2026-07-25); Uganda country record (**status "silent"**, 42-day countdown began 2026-07-16); border health zones **Mahagi** (first case 2026-07-15, 3 cases by 2026-07-25, on the Uganda border, Goli crossing), **Ariwara** (first case 2026-07-11, 7 cases, WHO: "northward expansion … towards the borders with South Sudan and Uganda"), **Aru** (on the Uganda **and South Sudan** border, PoEs Ofoo/Odhumoni/Ombayi/Sans Plainte/Vis-a-vis/Kengezi-Base; reactivated 2026-07-17 after 6 event-free weeks), **Adja** (first cases 2026-07-19, 11 by 2026-07-25), **Tchomia**, **Boga**; **Haut-Uélé** province record (38 confirmed / 20 deaths by 2026-07-25 across Wamba, Pawa, Boma Mangbetu, Isiro, Rungu; **Aba and Doruma health zones "in alert mode" without confirmed cases**); **Goma** (ended, last case 2026-05-25); **South Kivu / Miti-Murhesa** (ended, last case 2026-05-29, 53 days by 2026-07-19); **France** and **Germany** country records = medevac exportations |
| `data/context-summaries/context_summary.json` | WHO **risk assessment**: DRC national "very high", **risk for countries sharing land borders with the affected countries "high"**, other African region and global "low"; **regional prioritisation framework**: Priority 1A = DRC, Uganda; **Priority 1B = South Sudan, Burundi, Rwanda**; **Priority 2 = Angola, CAR, Republic of the Congo, Ethiopia, Kenya, Tanzania, Zambia**; average readiness score **58%** among Priority 1–2 countries, 30/47 Member States updated assessments (2026-07-19), all ten Priority 1–2 countries have contingency plans (2026-06-28); **Angola, South Sudan and Tanzania completed repeat readiness assessments with significant improvement** (2026-07-19); regional deployments ongoing in **Burundi, CAR and DRC** (2026-07-19), previously South Sudan and Kenya; **South Sudan**-specific record (tabletop exercise 2026-06-13, two treatment units assessed, 80+ HCW training-of-trainers in Juba); **Kenya**-specific record (isolation units assessed, SOPs finalised, 2026-07-12); **population mobility** record (Ituri's long porous border with Uganda **and South Sudan**, Mongbwalu→Uganda movement, artisanal mining migrant labour, displacement with cross-border flows; DRC–Uganda cross-border meeting in Aru 2026-06-08→14; Kasenyi/Tchomia cross-border laboratory inaugurated 2026-07-24); WHO **log-linear daily growth rate 2.3% (95% CI 2.0–2.5%)** as of 2026-07-12 and "outbreak appears to be entering a new phase characterised by progressive geographic expansion … elevates the risk of further national and cross-border spread"; traveller volumes 155,936–180,494/day through monitored PoE/PoC 2026-07-20→25 |
| `data/npi-summaries/npi_summary.json` | **Uganda: temporary closure of official border crossings with DRC announced 2026-05-27, non-essential travel, initially four weeks; still in place as of 2026-07-19**, with WHO noting "possible informal cross-border movement linked to the border closures"; DRC PoE/PoC screening — 75 sites operational in Ituri/North Kivu (2026-07-19), extended to Haut-Uélé (9 of 33 points, 4,940 travellers on 2026-07-17) and Tshopo (4 of 19–20 points); **activation of Haut-Uélé's 23 priority points of entry remains an outstanding required action**; Uganda screening at 32 PoEs incl. Entebbe, mobile labs at **Bwera and Arua**; refusals of screening (5,855 travellers on 2026-07-17 in Ituri) and PoE staff intimidation/sequestration; WHO/Africa CDC advise **against** travel/trade restrictions while **18 countries maintained advisories, entry restrictions, screening or quarantine requirements** (2026-06-15→19) |
| `data/web_research/flexible_summary.json` | **WHO stochastic SEIRD model, Lancet Infect Dis, 2026-06-25 (Chamla et al.): 12-week cross-border importation probabilities — Uganda 94.2%, South Sudan 69.3%, Rwanda 8.6%, Burundi 2.0%**; **US CDC MMWR 2026-06-11: R0 median 2.51 (IQI 2.27–2.82)**; medRxiv 2026-06-09 airline-gateway analysis naming **Kenya** among the higher-probability international gateway countries; Int J Infect Dis 2026-06-08 (Bhadelia et al.): four unresolved VHF-compatible signals Mar–Apr 2026 in North Kivu, Kasai, **Burundi** and **South Sudan**; SSHAP: the **Goli–Mahagi–Bunia road links Ituri to Uganda and Kenya** with prevalent informal cross-border trade; FEWS NET (July 2026): "**Border closures by Rwanda and Uganda** disrupted cross-border traders' income"; Exiger 2026-06-09: expansion of informal 3TG smuggling routes **through Uganda, Rwanda and Burundi** |
| `data/web_research/effectiveness_summary.json` | Insecurity (M23, ISIS-affiliated forces) limiting surveillance and population-movement tracking; ~90% of cases in remote Ituri; rebel control of Goma |
| `data/web_research/other_findings_summary.json` | Uganda border closure detail: crossings named **Mpondwe, Bunagana, Goli, Arua**; 21-day self-isolation for returnees; cargo/fuel/food/humanitarian traffic permitted under screening; 2024/25 bilateral trade >US$1bn |
| `data/raw/bdbv2026_mobility_data/README_bdbv2026_mobility_data.md` + `data/cross-border-movements/README.md` + `processed/cross_border__poe_passengers__static.csv` | The **only quantitative cross-border layer in the mirror** — 7 Uganda-side PoEs, mean weekly passengers *entering Uganda*: Kamango/Busunga 9,158; Mutwanga/Mpondwe 7,326; Mahagi/Goli 4,150; Aru/Vurra 3,964; Ariwara/Odramacaku 3,137; Boga/Ntoroko 1,846; Binza/Busanza 919. Static, undocumented observation window (Imperial MRC GIDA, 2026-05-18) |
| Other mobility layers (`osrm`, `IDP`, `flowminder`, `flowminder_short_trips`) | **Explicitly checked and not usable for this task**: all are DRC-internal (519/467/44 DRC health zones); IDP coverage ends 2025-12-22; short-trip destination columns are DRC zones only. There is therefore **no in-repo quantitative mobility layer for any border other than DRC–Uganda** — a stated data gap, not an inference |

Reconciliation on matching dates: where Africa CDC and INSP/WHO differ, WHO/INSP were used (e.g. Uganda's cumulative confirmed count — Africa CDC 20 confirmed vs WHO's 21 cases including one probable; the confirmed-case series in `numerical_data_uganda_cases.csv` and WHO's "20 confirmed" are used). The 2026-07-22 jump in DRC cumulative cases (2,536 → 2,905) is documented by INSP as harmonisation of the Ituri/North Kivu provincial databases, not one day's notifications, and is treated as such.

---

## 2. Frame

**Affected (source) countries = DRC + Uganda.** Uganda is retained as a source, not a target: its record is `status: "silent"` (not "ended"), the last confirmed case is 2026-06-21, the 42-day countdown began only on 2026-07-16, and no end-of-outbreak declaration has been made.

**Neighbour set (union of DRC's and Uganda's land-border neighbours, minus the affected countries), 9 countries:**
Republic of the Congo, Central African Republic, South Sudan, Rwanda, Burundi, Tanzania, Zambia, Angola, Kenya.
(DRC neighbours: RoC, CAR, South Sudan, Uganda, Rwanda, Burundi, Tanzania, Zambia, Angola. Uganda neighbours: DRC, South Sudan, Kenya, Tanzania, Rwanda. Kenya enters only through the Uganda border; it has no land border with DRC.)

**Exclusions.** **France** and **Germany** have BDBV country records in `spread_summary.json` but are medical-evacuation exportations (a French imported case 2026-06-24; a US humanitarian worker evacuated from Bunia to Frankfurt University Hospital) with no border adjacency — excluded per the task definition. **Ethiopia** appears in WHO's Priority 2 list but shares no border with DRC or Uganda — excluded. Affected countries never appear as `neighbour_country`.

**Horizons.** Week-endings are Sundays: verified against the WHO AFRO situation-report dates in `data/context-summaries/screened_reports.json` — 2026-05-24, 05-31, 06-07, 06-14, 06-21, 06-28, 07-05, 07-12, 07-19, all Sundays. The next four week-endings on/after `forecast_date` 2026-07-28:

| horizon | horizon_date | days_from_anchor (from 2026-07-25) |
|---|---|---|
| +1 | 2026-08-02 | 8 |
| +2 | 2026-08-09 | 15 |
| +3 | 2026-08-16 | 22 |
| +4 | 2026-08-23 | 29 |

Probabilities are **cumulative** — the chance the event is observed at least once by the end of the week ending `horizon_date`. Because no neighbour has yet recorded a case, cumulative = probability of first occurrence. Exposure time is treated as **1, 2, 3, 4 weeks** from the forecast date: the +8/+15/+22/+29-day offsets from the anchor are slightly longer than whole weeks, but INSP/WHO reporting lags of a few days mean an event in the final days of a window would not be "observed by" that week-ending. The two effects roughly offset; this is stated as an approximation.

---

## 3. Arithmetic scheme (all by hand)

**Importation.** Per-neighbour constant weekly hazard `h_i` of a first laboratory-confirmed BDBV case being detected; cumulative
`P_imp,i(+k) = 1 − (1 − h_i)^k`.

**Anchoring `h_i` on the one published quantitative estimate in the repo.** The WHO stochastic SEIRD study (Lancet Infect Dis, 2026-06-25) gives 12-week importation probabilities. Converting to a weekly hazard, `h = 1 − (1 − P12)^(1/12)`:

* South Sudan: `P12 = 0.693` → `1 − 0.307^(1/12)`; `ln 0.307 = −1.1809`, `/12 = −0.09841`, `exp = 0.90628` → **h_raw = 0.0937**
* Rwanda: `P12 = 0.086` → `ln 0.914 = −0.08994`, `/12 = −0.007495`, `exp = 0.99253` → **h_raw = 0.00747**
* Burundi: `P12 = 0.020` → `ln 0.98 = −0.020203`, `/12 = −0.0016836`, `exp = 0.998318` → **h_raw = 0.00168**

**Two adjustments, applied asymmetrically and deliberately.**

1. *Upward — the epidemic is running ahead of the model.* The model was calibrated to 598 confirmed cases as of 2026-06-08 with a central 12-week median of 990; realised DRC counts are **3,200 on 2026-07-25** (`DRC_numerical_data_daily.csv`), i.e. ~5.4× the calibration level and well above the central path, with WHO's log-linear daily growth rate at **2.3%/day** on 2026-07-12. Importation hazard scales roughly with prevalence in border-adjacent areas, so the current hazard exceeds the model's window average. Multiplier **×1.3** applied to the two low-hazard countries.
2. *Downward — event-free elapsed time.* From the model's start (2026-06-25) to the anchor is **4.3 weeks with zero importations anywhere in the neighbour set**. This is informative only where the hazard is large: at `h = 0.0937`, `P(no event in 4.3 wk) = 0.90628^4.3 = exp(−0.4232) = 0.655` — real but modest evidence; at `h = 0.0075` it is 0.968, essentially uninformative. So a **×0.9 discount is applied to South Sudan only**, and the ×1.3 growth multiplier to Rwanda and Burundi only. Applying both multipliers everywhere would be double counting in opposite directions on the same evidence.

Countries with no modelled value get a hazard set by analogy, ordered by the drivers in §4 and disciplined by WHO's own tiering (Priority 1B > Priority 2) and by distance from active transmission.

**Final weekly hazards and unrounded cumulative importation probabilities**

| Neighbour | h_i | +1 | +2 | +3 | +4 | reported (2 dp) |
|---|---|---|---|---|---|---|
| South Sudan | 0.0937 × 0.9 = **0.085** | 0.0850 | 0.1628 | 0.2340 | 0.2991 | 0.09 / 0.16 / 0.23 / 0.30 |
| Rwanda | 0.00747 × 1.3 = **0.00975** | 0.0098 | 0.0194 | 0.0290 | 0.0384 | 0.01 / 0.02 / 0.03 / 0.04 |
| Kenya | **0.0080** | 0.0080 | 0.0159 | 0.0238 | 0.0316 | 0.01 / 0.02 / 0.02 / 0.03 |
| Tanzania | **0.0050** | 0.0050 | 0.0100 | 0.0149 | 0.0199 | 0.01 / 0.01 / 0.01 / 0.02 |
| Burundi | 0.00168 × 1.3 → raised to **0.0040** | 0.0040 | 0.0080 | 0.0120 | 0.0159 | 0.01 / 0.01 / 0.01 / 0.02 |
| Central African Republic | **0.0040** | 0.0040 | 0.0080 | 0.0120 | 0.0159 | 0.01 / 0.01 / 0.01 / 0.02 |
| Republic of the Congo | **0.0040** | 0.0040 | 0.0080 | 0.0120 | 0.0159 | 0.01 / 0.01 / 0.01 / 0.02 |
| Zambia | **0.0020** | 0.0020 | 0.0040 | 0.0060 | 0.0080 | 0.01 / 0.01 / 0.01 / 0.01 |
| Angola | **0.0018** | 0.0018 | 0.0036 | 0.0054 | 0.0072 | 0.01 / 0.01 / 0.01 / 0.01 |

*Burundi note:* the raw model value (×1.3 → 0.0022) was raised to 0.0040 because Burundi is WHO **Priority 1B** (above every Priority 2 country), has an active WHO regional preparedness deployment as of 2026-07-19, and was the site of one of the four unresolved Mar–Apr 2026 VHF-compatible signals (Bhadelia et al.) — a detection-gap signal, not evidence of current risk.

**Reporting floor.** Values below 0.005 are reported as **0.01**, not 0.00, to avoid asserting near-impossibility for rare events; the unrounded values above are the actual estimates. This affects the smallest cells only.

**Local transmission.** Requires an importation *plus* a detected onward generation. Two ingredients:

* `q_i` = P(≥1 onward generation | importation detected). Structural prior anchored on repo evidence: R0 = 2.51 (US CDC MMWR) implies a high unmitigated branching probability, but the realised record cuts both ways — Uganda's index case reached a private Kampala facility and produced **5 local cases including 4 health workers** from **15 importations**, whereas the last importation (a truck driver symptomatic 2026-06-15, entered 2026-06-19, isolated 2026-06-20) produced none, and all 831 Ugandan contacts completed follow-up with no further linked case. Against R0 = 2.51 I set `q = 0.40` for **South Sudan** (fragile, conflict-affected health system, though readiness measurably improved), `q = 0.30` for **Burundi** and **CAR** (fragile systems, WHO deployments in progress), and `q = 0.25` for **Rwanda, Kenya, Tanzania, Republic of the Congo, Zambia, Angola** (better baseline capacity / assessed isolation units). These are **labelled structural priors** — no in-repo source gives a conditional onward-transmission probability.
* A **~2-week lag** (BDBV incubation 2–21 days plus a serial interval) before an onward generation can be laboratory-confirmed. Formally:

`P_loc(+k) = q × [ P_imp(+k−2) + 0.5 × (P_imp(+k−1) − P_imp(+k−2)) + 0.15 × (P_imp(+k) − P_imp(+k−1)) ]`, with `P_imp(j) = 0` for `j ≤ 0`.

The 0.15 weight on the final week captures the *late-detection cluster* pathway — the case where an importation is only recognised together with its secondary cases. This is not hypothetical: DRC's own index cluster ran ~6 weeks (1 April → 14–15 May confirmation, health signal 5 May) before laboratory confirmation, and Uganda's index case was confirmed only after death.

Worked example, **South Sudan** (`q = 0.40`):
* +1: `0.40 × 0.15 × 0.0850 = 0.0051` → **0.01**
* +2: `0.40 × [0.5×0.0850 + 0.15×0.0778] = 0.40 × 0.05417 = 0.0217` → **0.02**
* +3: `0.40 × [0.0850 + 0.5×0.0778 + 0.15×0.0712] = 0.40 × 0.13458 = 0.0538` → **0.05**
* +4: `0.40 × [0.1628 + 0.5×0.0712 + 0.15×0.0651] = 0.40 × 0.20817 = 0.0833` → **0.08**

Every other neighbour's unrounded `P_loc(+4)` lies between 0.0012 (Angola) and 0.0064 (Rwanda) and is reported at the 0.01 floor. Sensitivity: raising `q` to 0.50 for South Sudan gives `P_loc(+4) = 0.10`.

---

## 4. Per-neighbour driver assessment

### South Sudan — highest risk (imported_case +4 = **0.30**)
* **Proximity of active transmission to the border, days since last case:** the outbreak front has physically arrived. **Aru** health zone sits on the Uganda *and* South Sudan border (six named PoEs) and returned to active status with a new case on 2026-07-17 after six event-free weeks; **Ariwara** first case 2026-07-11, 7 confirmed by 2026-07-20; **Adja** first cases 2026-07-19, 11 confirmed by 2026-07-25. WHO's 2026-07-12 assessment states in terms that Ariwara "represents a further northward expansion of the outbreak **towards the borders with South Sudan and Uganda**, increasing the potential for cross-border spread through frequent population movement and trade." Separately, **Haut-Uélé** grew from 1 to **38 confirmed cases and 20 deaths** between 2026-07-10 and 2026-07-25 with autochthonous clusters in **Isiro** (provincial capital) and Rungu, and INSP records **Aba and Doruma — the two South Sudan-border health zones — "in alert mode"**.
* **Corridors and porosity:** INSP repeats in every report 2026-07-13→26 that "population movements, insecurity, artisanal mining activities and **cross-border exchanges with Uganda and South Sudan**" continue to favour transmission, and describes Ituri's border with both countries as long and porous with heavy migrant mining labour and displacement.
* **Countervailing:** Priority 1B with the *most* WHO support of any neighbour — tabletop exercise 2026-06-13, two treatment units assessed, 80+ HCW training-of-trainers in Juba, and a **repeat readiness assessment showing significant improvement** (2026-07-19). But only **9 of 33** Haut-Uélé PoE/PoC were operational on 2026-07-17 and activating the 23 priority Haut-Uélé points remains an outstanding action, so the DRC side of this frontier is the least-covered part of the screening network.
* **Realized precedent:** none in South Sudan; one of the four unresolved Mar–Apr 2026 VHF signals was there.
* **Net:** WHO's own model says 69.3% over 12 weeks; the border zones have since ignited and the epidemic is 5.4× the calibration size, while 4.3 event-free weeks and improved readiness pull the other way. 0.30 over four weeks.

### Rwanda — second (imported_case +4 = **0.04**)
WHO **Priority 1B** and the WHO model's 8.6%/12 weeks are the two authoritative inputs, both placing Rwanda above every Priority 2 country. Against that, the transmission nearest Rwanda has stopped: **Goma** health zone is `ended` (last case 2026-05-25) and **South Kivu/Miti-Murhesa** is `ended` (last case 2026-05-29; 53 days by 2026-07-19, and INSP recorded South Kivu passing 42 days on 2026-07-07). The nearest active zones — Butembo, Katwa, Beni, Musienene, Kyondo (cases to 2026-07-24/25) — are several hundred kilometres north on the RN2. **Rwanda closed border crossings with DRC** (FEWS NET, July 2026). Aggravating: Goma is under M23 control with degraded surveillance (Euronews/AP 2026-07-24) and informal 3TG smuggling routes run through Rwanda (Exiger).

### Kenya — third (imported_case +4 = **0.03**)
No land border with DRC; enters the set only via Uganda, whose outbreak is `silent` with **0 active contacts and 0 admissions** — so the Uganda relay is currently quiescent. Kept above the remainder because (i) the **Goli–Mahagi–Bunia road links Ituri to Uganda and Kenya** with prevalent informal cross-border trade (SSHAP) and **Mahagi (Goli) is now an actively transmitting zone** (3 cases by 2026-07-25, 4,150 mean weekly passengers into Uganda), (ii) trucking was a realised importation route into Uganda (the 2026-06-21 case was a DRC–Uganda international-route truck driver), and that corridor continues to Mombasa, and (iii) an airline effective-distance analysis names Kenya among the higher-probability international gateways (medRxiv, low confidence). Held below Rwanda to respect WHO's tiering (Priority 2). Mitigating: designated isolation units assessed and SOPs finalised (2026-07-12), earlier WHO deployment.

### Tanzania (+4 = **0.02**)
Priority 2; borders DRC across Lake Tanganyika (Kalemie–Kigoma) and Uganda at Mutukula. No affected health zone has ever been reported in Tanganyika province, and the nearest ended focus (South Kivu) is 50+ days silent. Completed a repeat readiness assessment with significant improvement (2026-07-19). Non-trivial only through the Great Lakes trade/ferry and Northern Corridor networks.

### Burundi (+4 = **0.02**)
Priority 1B (above Tanzania in WHO's framework) with an active WHO deployment as of 2026-07-19, and one of the four unresolved Mar–Apr 2026 VHF-compatible signals. But its DRC frontage is Uvira/Ruzizi in South Kivu, which is `ended`; the Ruzizi I and II PoEs were partially re-opened on 2026-07-12. Smuggling routes through Burundi are documented (Exiger). Held at Tanzania's level: higher WHO tier, but weaker current epidemiological connection.

### Central African Republic (+4 = **0.02**)
Priority 2, with a WHO preparedness deployment ongoing as of 2026-07-19 — the only Priority 2 country other than Kenya to get a country-specific mention this month. The Haut-Uélé extension (Isiro, Rungu, Wamba, Pawa, Boma Mangbetu; Doruma in alert mode) moves the front north-westward, but no case has ever been confirmed in Bas-Uélé or Nord-Ubangi, the intervening distance is several hundred kilometres of very poor road, and DRC–CAR traffic is mainly riverine at Zongo/Bangui, far from the outbreak.

### Republic of the Congo (+4 = **0.02**)
Priority 2. Its DRC frontage is the far west (Brazzaville–Kinshasa), and Kinshasa has recorded no confirmed case (only preparedness at Hôpital du Cinquantenaire and 4/4 PoEs monitored). The one live pathway is riverine: **Tshopo/Kisangani is affected** (4 confirmed cases, last 2026-07-11, three Kisangani health zones), reached by a confirmed case's body being transported clandestinely by motorbike from Nia-Nia, and Kisangani is the head of Congo-River barge traffic down to Kinshasa/Brazzaville. Tshopo screening covers only 4 of 19–20 planned points (2026-07-25).

### Zambia (+4 = **0.01**) and Angola (+4 = **0.01**)
Both Priority 2 with frontage on Haut-Katanga/Lualaba/Kwango/Kongo-Central — >1,500 km from any confirmed case, no affected health zone anywhere in Katanga or the west, and no evidenced mobility link to Ituri/North Kivu/Haut-Uélé in this repository. Angola completed a repeat readiness assessment with significant improvement (2026-07-19); Zambia receives no country-specific mention. Both sit at the reporting floor; Angola's unrounded hazard is marginally the lowest in the set.

### Cross-cutting drivers applied to all neighbours
* **WHO overall regional risk level:** land-border neighbours of the affected countries are assessed **"high"**; the rest of the African region and the world **"low"**. Africa CDC (through 2026-07-21): "overall risk remains **very high** in the affected provinces and **high for cross-border spread**". This is why no neighbour is placed below ~1% over four weeks.
* **Source-side pressure is rising, not falling:** 47 of 48 affected health zones in active transmission; 2.3%/day growth (WHO 2026-07-12); CFR 43.9%; 12,010 cases under investigation; WHO judging transmission to be "increasingly occurring outside the reach of existing surveillance".
* **Detection capacity now reaches the borders,** which raises measured importation probability as well as reducing true risk: mobile labs at Mongbwalu and **Mahagi** (Ituri–Uganda border), a new Aru laboratory, and the **Kasenyi/Tchomia cross-border laboratory inaugurated 2026-07-24**; Uganda's mobile labs at **Bwera and Arua**; testing started in Haut-Uélé on 2026-07-21.
* **Countervailing PoE controls:** 75 PoE/PoC sites operational in Ituri/North Kivu with 94–96% of 155,936–180,494 daily travellers screened (2026-07-20→25); Uganda screening at 32 PoEs plus **official border crossings with DRC closed since 2026-05-27 and still closed on 2026-07-19**. Their efficacy is bounded — WHO itself notes "possible informal cross-border movement linked to the border closures", 5,855 travellers refused screening in Ituri on a single day (2026-07-17), motorcycle taxis route around control points, and PoE staff have been sequestered, with control posts burned (Miala, 2026-06-29) and vandalised (Avakubi, Irumu).
* **Uganda's quiescence is a genuine risk reducer for Kenya, Tanzania and Rwanda** (the Uganda-mediated relay): 0 active contacts, 0 admissions, last case 2026-06-21, 42-day countdown from 2026-07-16.

---

## 5. `ANY_NEIGHBOUR` aggregate

`P(≥1 neighbour observes the event) = 1 − ∏_i (1 − p_i)` under an **explicitly stated approximate-independence assumption**. This is a simplification and almost certainly a slight *under*statement of the upper tail: a regional surge (a large Ituri/Haut-Uélé wave pushing simultaneously across the Aru–Ariwara–Mahagi and Haut-Uélé frontiers) correlates the neighbours' hazards, and positive correlation raises `P(≥1)` toward `Σ p_i` only mildly while fattening the joint multi-country tail. It was computed from the **unrounded** `p_i` in §3 and then rounded, so it is not distorted by the 0.01 reporting floor.

**imported_case**

| horizon | ∏(1 − p_i) | ANY | max p_i (reported) | Σ p_i (reported) |
|---|---|---|---|---|
| +1 | 0.915 × 0.99025 × 0.9920 × 0.9960 × 0.9950 × 0.9960 × 0.9960 × 0.9980 × 0.99820 = 0.88029 | **0.12** | 0.09 | 0.17 |
| +2 | 0.8372 × 0.98059 × 0.98406 × 0.99202 × 0.99002 × 0.99202 × 0.99202 × 0.99600 × 0.99640 = 0.77508 | **0.22** | 0.16 | 0.26 |
| +3 | 0.7660 × 0.97103 × 0.97618 × 0.98805 × 0.98507 × 0.98805 × 0.98805 × 0.99401 × 0.99461 = 0.68208 | **0.32** | 0.23 | 0.34 |
| +4 | 0.7009 × 0.96156 × 0.96837 × 0.98410 × 0.98015 × 0.98410 × 0.98410 × 0.99202 × 0.99282 = 0.60045 | **0.40** | 0.30 | 0.47 |

**local_transmission** (unrounded `p_i` summed, second-order corrected: `−ln∏ ≈ Σp + Σp²/2`)

| horizon | Σ p_i (unrounded) | Σp²/2 | ∏(1 − p_i) | ANY | max p_i (reported) | Σ p_i (reported) |
|---|---|---|---|---|---|---|
| +1 | 0.00681 | ~0.00001 | 0.99321 | **0.01** | 0.01 | 0.09 |
| +2 | 0.02819 | 0.00024 | 0.97198 | **0.03** | 0.02 | 0.10 |
| +3 | 0.07035 | 0.00146 | 0.93071 | **0.07** | 0.05 | 0.13 |
| +4 | 0.10974 | 0.00349 | 0.89295 | **0.11** | 0.08 | 0.16 |

Every row satisfies `max_i p_i ≤ ANY ≤ Σ_i p_i`.

---

## 6. Leading indicators to watch (would trigger a revision before +2)

1. **A confirmed case in Aba or Doruma health zone (Haut-Uélé)** — both currently "in alert mode" and both on the South Sudan border. This would be the single strongest upgrade signal for South Sudan (h → ~0.15, +4 → ~0.45).
2. **Case counts in Aru / Ariwara / Adja / Mahagi.** Aru rose 3 → 4 (2026-07-17), Ariwara to 7, Adja to 11, Mahagi to 3 — sustained growth in this northern border block, rather than the current handful of cases, is the mechanism that turns border proximity into border crossing.
3. **Activation of Haut-Uélé's 23 priority PoE/PoC** (9 of 33 operational on 2026-07-17) and of Tshopo's remaining points (4 of 19). Faster activation raises measured detection while lowering true escape.
4. **Alerts or ring-fenced clusters reported by South Sudan (Yei/Kaya/Morobo, Central and Western Equatoria) or Uganda's West Nile** — the first laboratory-negative-but-investigated VHF cluster in South Sudan should move the probability materially even before confirmation.
5. **Uganda's 42-day clock (from 2026-07-16).** Reaching ~2026-08-27 with no case, or reopening the DRC border, changes the Kenya/Tanzania/Rwanda relay in opposite directions. A *new* Ugandan importation (most likely from Mahagi/Goli, Aru/Vurra or Ariwara/Odramacaku) would raise Kenya's hazard by roughly a factor of two.
6. **Direction of the DRC epidemic curve.** WHO's daily growth rate (2.3% on 2026-07-12) and the weekly Ituri hotspot concentration (~72.8% of national cases in five zones on 2026-07-19) are the scaling factor on every neighbour's hazard.
7. **Any Kisangani/Tshopo case without a Nia-Nia epidemiological link** (one such case was already reported on 2026-07-07) — evidence of an independent riverine chain, which is the pathway to the Republic of the Congo and, via barge, to Kinshasa.

---

## 7. Key uncertainties

* **The South Sudan number carries almost all the forecast's weight and the widest interval.** Reading the WHO model's 69.3%/12-week figure as a constant hazard gives 0.31 over four weeks; discounting the hazard by 50% for readiness gains and the 4.3 event-free weeks gives ~0.17; scaling up ×1.5 for the border-zone ignition and the 5.4× larger epidemic gives ~0.42. The reported 0.30 sits in the upper-middle of that range because the *mechanistic* pre-condition (confirmed transmission in the border health zones) was absent when the model was fitted and is present now.
* **The model's transferability.** Its 12-week window was 2026-06-25 → mid-September and its central case trajectory (990) has already been overtaken (3,200 on 2026-07-25). Whether the *importation* sub-model is equally biased low is unknown; treating the hazard as constant within four weeks when incidence is growing 2.3%/day is a deliberate simplification.
* **No in-repo mobility data for any border except DRC–Uganda.** All seven measured PoEs are Uganda-side; `osrm`, `IDP` and `flowminder` are DRC-internal and the IDP series ends 2025-12-22. Relative hazards for South Sudan, CAR, RoC, Rwanda, Burundi, Tanzania, Zambia and Angola therefore rest on WHO's tiering, qualitative INSP/WHO/Africa CDC statements, and geography — **flagged as structural priors**, not as measured connectivity.
* **`q` (onward transmission | importation) is a structural prior.** No repository source estimates it. R0 = 2.51 argues for a high value; Uganda's realised 15 importations → 5 local cases (all in one early nosocomial chain, none from later isolated importations) and 831 contacts completing follow-up without a further linked case argue for a much lower post-scale-up value. All `local_transmission` numbers move roughly linearly in `q`.
* **Ascertainment in the neighbours cuts both ways.** Average readiness among Priority 1–2 countries is only **58%**, and DRC's own index cluster went ~6 weeks before confirmation. A neighbour's first *detected* case may therefore be a cluster rather than a single traveller — the reason `local_transmission` is not driven to near-zero at the early horizons — while poor surveillance simultaneously depresses the probability of the event being *observed* within the window.
* **Reporting-window and lag artefacts.** The DRC anchor is 2026-07-25 and the Uganda anchor 2026-07-21; the +1 horizon is only 6 days after `forecast_date`, and an importation in the last days of any window would probably be published after that week-ending. The 1/2/3/4-week exposure approximation absorbs this rather than modelling it.
* **The 0.01 reporting floor** overstates the four smallest cells by up to ~5× in relative terms (e.g. Angola local transmission, true ~0.001). It was adopted to avoid asserting 0.00; the unrounded values in §3 are the actual estimates, and `ANY_NEIGHBOUR` was computed from them, not from the floored values.
* **Insecurity is a two-sided unknown.** M23 control of Goma, ISIS-affiliated activity in the Beni corridor, the burning of the Miala control post and the sequestration of PoE staff both suppress detection (lowering observed probabilities) and enable undetected movement (raising true risk).
* **Scope.** This file estimates spillover risk **to neighbours only**. It is not a forecast for DRC or Uganda, which appear only as `source_countries`.
