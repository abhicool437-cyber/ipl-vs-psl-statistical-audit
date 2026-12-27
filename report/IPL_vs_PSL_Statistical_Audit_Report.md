# IPL vs. PSL (2016–2026): Complete 50-Test Unbiased Statistical Audit

![Window](https://img.shields.io/badge/Window-2016--2026-1D4ED8) ![Tests](https://img.shields.io/badge/Tests-50%2F50%20Complete-059669) ![FDR](https://img.shields.io/badge/BH%20FDR-Verified-64748B) ![Python](https://img.shields.io/badge/Stack-Python%20%7C%20SciPy%20%7C%20Pandas-0F172A)

A fully reproducible, apples-to-apples statistical audit comparing the **Indian Premier League (IPL)** and **Pakistan Super League (PSL)** across **698 IPL** and **346 PSL** clean, non-DLS regulation matches (**161,159** vs. **78,835** legal deliveries, 2016–2026) — replacing fan-war cherry-picking with pre-registered hypothesis testing, rule-era controls, natural experiments, and multiple-testing correction.

---

## Headline Verdict (Scorecard A — 44 Pure On-Field Cricket Tests)

| Lens | IPL Edges | PSL Edges | Statistical Ties | Equal-Weight Score (0–100) | Leader |
|---|---:|---:|---:|---:|---|
| **Nominal (`p < 0.05`)** | 12 | 8 | 24 | IPL 49.65 / PSL **50.35** | PSL *(Weight-Sensitive)* |
| **Strict BH FDR (`q < 0.05`)** | 9 | 5 | 30 | IPL **50.67** / PSL 49.33 | IPL *(Weight-Sensitive)* |

> **Core Finding:** Neither league sweeps pure T20 cricket. **IPL leads decisively on batting output, strike rotation, powerplay/middle tempo, and season-wide franchise parity**, while **PSL sweeps bowling discipline, wicket-taking strike rate, shutdown overs, and bowled/LBW dismissals**. Under the **4-Persona Sensitivity Verdict (Test 50)**, two analyst lenses pick IPL and two pick PSL — and **BH FDR correction flips the equal-weight leader from PSL to IPL**.

![Day 10 Final Pillar Radar and 4-Persona Sensitivity](../images/day10_final_radar_sensitivity.png)

### Pillar-by-Pillar Breakdown (`50.0` = Dead Even)

| Pillar | Tests | IPL Edge | PSL Edge | Tie | Nominal Score (IPL / PSL) | FDR `q < 0.05` (IPL / PSL / Tie) |
|---|---:|---:|---:|---:|---:|---:|
| **Batting** | 17 | 9 | 2 | 6 | **70.6** / 29.4 | 7 / 1 / 9 |
| **Bowling** | 7 | 0 | 5 | 2 | **14.3** / 85.7 | 0 / 4 / 3 |
| **Drama & Parity** | 7 | 2 | 1 | 4 | **57.1** / 42.9 | 2 / 0 / 5 |
| **Tactical & Knockout** | 5 | 0 | 0 | 5 | **50.0** / 50.0 | 0 / 0 / 5 |
| **Skill Translation** | 8 | 1 | 0 | 7 | **56.2** / 43.8 | 0 / 0 / 8 |

### Test 50: 4-Persona Weight Sensitivity + FDR Flip

| Analyst Persona | IPL (0–100) | PSL (0–100) | Leader |
|---|---:|---:|---|
| Equal Weight (20% each) | 49.65 | 50.35 | **PSL** |
| Bowling & Balance Purist | 42.24 | 57.76 | **PSL** |
| Drama & Entertainment Fan | 55.73 | 44.27 | **IPL** |
| Pure Skill-Translation Analyst | 50.54 | 49.46 | **IPL** |
| Equal Weight — Strict BH FDR (`q < 0.05`) | **50.67** | 49.33 | **IPL** |

---

## Complete Visual Analysis (All 11 Charts)

### 1. Scoring Evolution & Boundary/Phase Warfare (Tests 1–15)
| Scoring Trends & Era 2 Shift | Boundaries & Dot-Ball Choke |
| :---: | :---: |
| ![Day 1 Scoring Evolution](../images/day01_scoring_evolution.png) | ![Day 2 Boundaries and Dots](../images/day02_boundaries_dots.png) |

*Even inside pure 11v11 Era 1 (2016–2022), IPL scored higher (`167.41` vs. `161.33`, `p = 0.023`). Across 2016–2026, IPL leads six-hitting density (`15.70` vs. `17.80` balls/6), strike rotation (`55.53%` vs. `54.51%`), and 20+ run overs, while PSL squeezes out more non-wicket dots (`29.75%` vs. `29.30%`).*

| Phase Warfare (PP, Middle, Death) | Same-Player Crossover Test |
| :---: | :---: |
| ![Day 3 Phase Warfare](../images/day03_phase_warfare.png) | ![Day 4 Same Player Scatter](../images/day04_same_player_scatter.png) |

*IPL wins overs 1–15 decisively, while death overs (16–20) narrow into statistical ties. Across **26 crossover batters** and **30 crossover bowlers** (min. 150 balls in each league), all 5 paired Wilcoxon tests tie — with borderline hints on Runs Above Par/100 (`-3.14` vs. `+1.04`, `p = 0.080`) and bowler economy (`8.68` vs. `8.42`, `p = 0.088`).*

### 2. Squad Depth, Bowling Sweep & Match Drama (Tests 21–35)
| Squad Depth & Top-Order Reliance | Bowling Craft & Discipline (PSL Sweep) |
| :---: | :---: |
| ![Day 5 Squad Depth](../images/day05_squad_depth.png) | ![Day 6 Bowling Craft](../images/day06_bowling_craft.png) |

*PSL puts up a **4–0 (1 tie)** sweep on Day 6 bowling craft — and all four edges (`wides/NB`, `balls/wicket`, `shutdown overs`, `bowled+LBW`) survive strict BH FDR correction. Meanwhile IPL leads explosive 30+@150+ cameos (`1.234` vs. `1.064`).*

| Drama, Last-Over Theater & Toss Bias | UAE Neutral Venues & Pitch Diversity |
| :---: | :---: |
| ![Day 7 Drama and Parity](../images/day07_drama_parity.png) | ![Day 8 UAE and Venues](../images/day08_uae_and_venues.png) |

*IPL finishes more chases in the 20th over (`58.31%` vs. `50.00%`). On identical UAE stadiums (Dubai, Sharjah, Abu Dhabi), IPL scored `+8.98` runs higher in 1st innings (`p = 0.044`) while six-hitting density collapsed to a dead heat (`20.56` vs. `20.21`).*

### 3. Playoffs, Parity & League Calendar Scale (Tests 41–49)
| Knockouts & True Franchise Parity | League Scale, Workload & Calendar Footprint |
| :---: | :---: |
| ![Day 9 Playoffs and Parity](../images/day09_playoffs_parity.png) | ![Tests 46-49 Schedule and Scale](../images/day10b_schedule_and_scale.png) |

*All 3 playoff tests tie (`42` vs. `43` matches). Notably, **IPL displays tighter season win% parity** (`0.136` vs. `0.185` SD, `q = 0.032`). On verified Cricsheet calendar scale (`Tests 46–49`), IPL averages **53.5 active match days** (14.8 matches/team, 177.5 players, 9.7 venues) vs. PSL's **25.0 active match days** (10.8 matches/team, 116.3 players, 3.2 venues).*

---

## Robustness Check: Bowling Craft Split by Rule Era

Does PSL's bowling sweep simply reflect IPL's Impact Player rule (2023–2026)? Comparing both eras separately tests that directly:

| Era | Metric | IPL | PSL | `p`-value | Verdict |
|---|---|---:|---:|---:|---|
| Era 1: Pure 11v11 (2016–2022) | Wides+No-Balls / 100 Balls (↓ better) | 3.568 | 3.248 | 0.0016 | PSL Edge |
| Era 1: Pure 11v11 (2016–2022) | Balls per Bowler Wicket (↓ sharper) | 21.315 | 20.041 | 0.0137 | PSL Edge |
| Era 1: Pure 11v11 (2016–2022) | Shutdown Overs <=4 Runs % (↑ tighter) | 23.065 | 24.618 | 0.0088 | PSL Edge |
| Era 1: Pure 11v11 (2016–2022) | Direct Dismissals: Bowled+LBW % (↑) | 24.132 | 28.945 | <0.0001 | PSL Edge |
| Era 1: Pure 11v11 (2016–2022) | Non-Wicket Dot-Ball Choke % (↑) | 30.297 | 30.685 | 0.1364 | Statistical Tie |
| Era 2: Rule Split (2023–2026) | Wides+No-Balls / 100 Balls (↓ better) | 4.548 | 4.022 | 0.0001 | PSL Edge |
| Era 2: Rule Split (2023–2026) | Balls per Bowler Wicket (↓ sharper) | 19.833 | 18.673 | 0.0393 | PSL Edge |
| Era 2: Rule Split (2023–2026) | Shutdown Overs <=4 Runs % (↑ tighter) | 17.172 | 19.052 | 0.0037 | PSL Edge |
| Era 2: Rule Split (2023–2026) | Direct Dismissals: Bowled+LBW % (↑) | 21.426 | 27.923 | <0.0001 | PSL Edge |
| Era 2: Rule Split (2023–2026) | Non-Wicket Dot-Ball Choke % (↑) | 27.811 | 28.381 | 0.0641 | Statistical Tie |

---

## Day 4 Spotlight: Biggest Crossover Player Deltas (`n=26` Batters, `n=30` Bowlers)

**Batters — Largest IPL minus PSL Strike-Rate Gaps (min. 150 balls in each league):**

| Player | IPL SR | PSL SR | SR Diff | IPL RAP/100 | PSL RAP/100 |
|---|---:|---:|---:|---:|---:|
| PD Salt | 174.48 | 117.28 | +57.20 | +12.49 | -17.50 |
| DR Smith | 149.34 | 114.26 | +35.08 | +5.24 | -11.77 |
| AB de Villiers | 158.04 | 128.99 | +29.04 | +16.26 | +9.38 |
| LS Livingstone | 155.15 | 132.58 | +22.57 | +5.99 | -3.29 |
| RR Rossouw | 163.42 | 146.34 | +17.08 | +3.34 | +7.82 |
| SPD Smith | 125.67 | 161.70 | -36.03 | -13.20 | -1.60 |
| CA Lynn | 141.04 | 173.77 | -32.73 | -4.45 | +18.60 |
| Rahmanullah Gurbaz | 136.00 | 159.80 | -23.80 | -9.27 | +7.46 |
| KA Pollard | 142.65 | 162.29 | -19.64 | +5.11 | +26.51 |
| SW Billings | 129.64 | 144.36 | -14.72 | -9.14 | +2.80 |

**Bowlers — Largest IPL minus PSL Economy Gaps (min. 150 balls in each league):**

| Player | IPL Econ | PSL Econ | Econ Diff | IPL SR | PSL SR |
|---|---:|---:|---:|---:|---:|
| JP Faulkner | 9.94 | 8.00 | +1.94 | 39.33 | 13.89 |
| Mustafizur Rahman | 8.11 | 6.41 | +1.70 | 20.80 | 19.33 |
| TK Curran | 10.73 | 9.26 | +1.48 | 18.23 | 23.40 |
| TS Mills | 9.85 | 8.41 | +1.43 | 19.00 | 17.41 |
| Rashid Khan | 7.27 | 6.14 | +1.14 | 19.34 | 15.14 |
| MM Ali | 7.34 | 9.10 | -1.76 | 21.28 | 18.00 |
| BCJ Cutting | 9.29 | 10.90 | -1.61 | 28.56 | 15.08 |
| DR Sams | 8.72 | 10.00 | -1.28 | 25.71 | 25.50 |
| JO Holder | 8.54 | 9.37 | -0.82 | 16.22 | 12.00 |
| DJ Willey | 7.56 | 8.35 | -0.79 | 36.00 | 15.26 |

---

## Key Anti-Bias Controls

1. **Pre-Registered Metrics & 3-Way Verdicts:** Every test outputs `IPL Edge`, `PSL Edge`, or `Statistical Tie` (`p >= 0.05`) — zero dropped metrics.
2. **Rule-Era Split:** Pure 11v11 **Era 1 (2016–2022)** separated from **Era 2 (2023–2026)**, tracking Impact Player inflation via DiD (`T2`: `+1.153` vs. `+0.810` RPO, `p = 0.053`).
3. **No Raw Totals:** Rate metrics, per-innings distributions, and matched within-player deltas only.
4. **Exact Cricket Denominators:** Legal balls exclude wides/no-balls for bowling; batter balls include no-balls; bowler wickets exclude run outs and retired hurt.
5. **Natural Experiments:** Cricsheet-ID matched **Same-Player Test** (`T16–T20`) + **UAE Identical-Stadium Subset** (`T36–T38`).
6. **Multiple-Testing Control:** Benjamini-Hochberg FDR (`fdr_q < 0.05`) alongside nominal `p`-values.
7. **On-Field vs. Scale Separation:** `Scorecard A` (`T1–T45`, excl. `T2`) stays strictly isolated from `Schedule & Scale` (`T46–T49`).

---

## Complete 50/50 Test Scorecard

`*` denotes core tests surviving Benjamini-Hochberg FDR (`q < 0.05`).

| ID | Pillar | Metric | Scope | Test | IPL | PSL | `p` | `q` | Verdict |
|---:|---|---|---|---|---:|---:|---:|---:|---|
| 1 | Batting | Pure 11v11 1st-Innings Score | Era 1 (2016-2022) | Mann-Whitney U | 167.409 | 161.327 | 0.0229 | 0.0651 | IPL Edge |
| 2 | Context | Era2-Era1 Run Rate Shock (DiD) | Era 1 vs Era 2 | Bootstrap (3000x) | 1.153 | 0.810 | 0.0527 | — | Statistical Tie |
| 3 | Batting | 200+ 1st-Innings Total % | 2016-2026 | Chi-Square 2x2 | 25.215 | 17.630 | 0.0075 | 0.0298 | **IPL Edge*** |
| 4 | Batting | 180+ Chase Win % | 2016-2026 | Chi-Square 2x2 | 34.426 | 32.394 | 0.7524 | 0.8489 | Statistical Tie |
| 5 | Batting | Ceiling Skew (P95 - Median Score) | 2016-2026 | Bootstrap (3000x) | 56.000 | 54.750 | 0.7920 | 0.8536 | Statistical Tie |
| 6 | Batting | Legal Balls per Six (Lower=More Power) | 2016-2026 | Chi-Square 2x2 | 15.695 | 17.796 | <0.0001 | <0.0001 | **IPL Edge*** |
| 7 | Batting | Boundary Run Share % | 2016-2026 | Mann-Whitney U | 58.625 | 57.734 | 0.0294 | 0.0718 | IPL Edge |
| 8 | Bowling | Non-Wicket Dot-Ball Choke % | 2016-2026 | Chi-Square 2x2 | 29.298 | 29.747 | 0.0237 | 0.0651 | PSL Edge |
| 9 | Batting | Strike-Rotation IQ % (1s & 2s) | 2016-2026 | Chi-Square 2x2 | 55.529 | 54.510 | <0.0001 | 0.0002 | **IPL Edge*** |
| 10 | Batting | 20+ Run Overs per 100 Overs | 2016-2026 | Chi-Square 2x2 | 2.823 | 2.314 | 0.0034 | 0.0168 | **IPL Edge*** |
| 11 | Batting | Powerplay Runs per Wicket | 2016-2026 | Bootstrap (3000x) | 35.977 | 32.405 | 0.0113 | 0.0384 | **IPL Edge*** |
| 12 | Batting | Middle-Overs Run Rate (Ov 7-15) | 2016-2026 | Mann-Whitney U | 8.302 | 8.043 | 0.0053 | 0.0232 | **IPL Edge*** |
| 13 | Batting | Death-Overs Run Rate (Ov 16-20) | 2016-2026 | Mann-Whitney U | 10.417 | 9.995 | 0.0816 | 0.1633 | Statistical Tie |
| 14 | Bowling | Elite Death-Bowler Econ IQR (Lower=Tighter) | 2016-2026 | Levene's Test | 0.650 | 0.611 | 0.6642 | 0.8007 | Statistical Tie |
| 15 | Batting | Acceleration Ratio (Death/PP RR) | 2016-2026 | Mann-Whitney U | 1.299 | 1.307 | 0.2570 | 0.3928 | Statistical Tie |
| 16 | Skill Translation | Crossover Batter SR (Lower=Tougher Bowl) | 2016-2026 | Wilcoxon Signed-Rank | 140.814 | 139.890 | 0.9403 | 0.9622 | Statistical Tie |
| 17 | Skill Translation | Crossover Batter Avg (Lower=Tougher Bowl) | 2016-2026 | Wilcoxon Signed-Rank | 29.173 | 29.418 | 0.5996 | 0.7759 | Statistical Tie |
| 18 | Skill Translation | Crossover Runs Above Par/100 (Lower=Stronger Locals) | 2016-2026 | Wilcoxon Signed-Rank | -3.140 | 1.038 | 0.0796 | 0.1633 | Statistical Tie |
| 19 | Skill Translation | Crossover Bowler Econ (Higher=Tougher Bat) | 2016-2026 | Wilcoxon Signed-Rank | 8.675 | 8.416 | 0.0879 | 0.1682 | Statistical Tie |
| 20 | Skill Translation | Crossover Bowler SR (Higher=Tougher Bat) | 2016-2026 | Wilcoxon Signed-Rank | 21.862 | 21.901 | 0.6733 | 0.8007 | Statistical Tie |
| 21 | Batting | Lower-Order #6-#8 Strike Rate | 2016-2026 | Mann-Whitney U | 142.299 | 139.804 | 0.2589 | 0.3928 | Statistical Tie |
| 22 | Batting | Top-3 Run Dependency % (Lower=Deeper) | 2016-2026 | Mann-Whitney U | 54.056 | 51.851 | 0.0312 | 0.0722 | PSL Edge |
| 23 | Batting | Unique 50+ Scorers / Team-Match | 2016-2026 | Mann-Whitney U | 0.402 | 0.470 | 0.0013 | 0.0073 | **PSL Edge*** |
| 24 | Batting | 30+@150+ SR Cameos per Innings | 2016-2026 | Mann-Whitney U | 1.234 | 1.064 | 0.0005 | 0.0035 | **IPL Edge*** |
| 25 | Batting | Collapse Rate % (All Out < 120) | 2016-2026 | Chi-Square 2x2 | 3.582 | 4.624 | 0.3007 | 0.4268 | Statistical Tie |
| 26 | Bowling | Wides+No-Balls per 100 Balls (Lower=Better) | 2016-2026 | Chi-Square 2x2 | 3.965 | 3.565 | <0.0001 | <0.0001 | **PSL Edge*** |
| 27 | Bowling | Balls per Bowler Wicket (Lower=Sharper) | 2016-2026 | Chi-Square 2x2 | 20.693 | 19.461 | 0.0012 | 0.0073 | **PSL Edge*** |
| 28 | Bowling | Shutdown Overs <=4 Runs % | 2016-2026 | Chi-Square 2x2 | 20.697 | 22.352 | 0.0002 | 0.0014 | **PSL Edge*** |
| 29 | Bowling | 4+ Wicket Hauls per 100 Matches | 2016-2026 | Mann-Whitney U | 22.779 | 26.301 | 0.2269 | 0.3835 | Statistical Tie |
| 30 | Bowling | Direct Dismissals (Bowled+LBW %) | 2016-2026 | Chi-Square 2x2 | 22.997 | 28.511 | <0.0001 | <0.0001 | **PSL Edge*** |
| 31 | Drama & Parity | Nail-Biter Match % | 2016-2026 | Chi-Square 2x2 | 12.607 | 13.873 | 0.6354 | 0.7988 | Statistical Tie |
| 32 | Drama & Parity | Last-Over Finish % (2nd Inn Ov 20) | 2016-2026 | Chi-Square 2x2 | 58.309 | 50.000 | 0.0132 | 0.0416 | **IPL Edge*** |
| 33 | Drama & Parity | Tied / Super Over Match % | 2016-2026 | Chi-Square 2x2 | 1.401 | 1.133 | 0.9400 | 0.9622 | Statistical Tie |
| 34 | Drama & Parity | Toss Bias /Win%-50%/ (Lower=Fairer) | 2016-2026 | Bootstrap (3000x) | 2.722 | 8.092 | 0.0940 | 0.1723 | Statistical Tie |
| 35 | Drama & Parity | Comeback Win % (3+ PP Wkts Lost) | 2016-2026 | Chi-Square 2x2 | 26.033 | 26.190 | 1.0000 | 1.0000 | Statistical Tie |
| 36 | Skill Translation | UAE Same-Stadium 1st-Inn Score | UAE Neutral Venues | Mann-Whitney U | 162.586 | 153.607 | 0.0438 | 0.0964 | IPL Edge |
| 37 | Skill Translation | UAE Same-Stadium Balls/Six (Lower=Power) | UAE Neutral Venues | Chi-Square 2x2 | 20.557 | 20.208 | 0.6927 | 0.8021 | Statistical Tie |
| 38 | Skill Translation | UAE Chasing Skew /Win%-50%/ (Lower=Balanced) | UAE Neutral Venues | Bootstrap (3000x) | 7.471 | 13.248 | 0.3927 | 0.5399 | Statistical Tie |
| 39 | Tactical & Knockout | Pitch Diversity Std Dev (Venues>=10m) | 2016-2026 | Bootstrap (3000x) | 9.201 | 14.433 | 0.2107 | 0.3708 | Statistical Tie |
| 40 | Tactical & Knockout | Venue Chasing-Bias IQR % (Lower=Uniform) | 2016-2026 | Bootstrap (3000x) | 8.571 | 20.701 | 0.2353 | 0.3835 | Statistical Tie |
| 41 | Tactical & Knockout | Playoff Choke Delta (PO - LG RPO, Higher=Less Drop) | 2016-2026 | Bootstrap (3000x) | -0.327 | -0.035 | 0.2927 | 0.4268 | Statistical Tie |
| 42 | Tactical & Knockout | Playoff Win Margin RPO (Lower=Tighter) | 2016-2026 | Mann-Whitney U | 1.206 | 1.201 | 0.7954 | 0.8536 | Statistical Tie |
| 43 | Tactical & Knockout | Playoff Chasing Win % | 2016-2026 | Chi-Square 2x2 | 54.762 | 44.186 | 0.4484 | 0.5979 | Statistical Tie |
| 44 | Drama & Parity | PoTM Gini per Season (Lower=Deeper Cast) | 2016-2026 | Mann-Whitney U | 0.208 | 0.161 | 0.0256 | 0.0662 | PSL Edge |
| 45 | Drama & Parity | Season Win% Std Dev (Lower=More Parity) | 2016-2026 | Mann-Whitney U | 0.136 | 0.185 | 0.0086 | 0.0316 | **IPL Edge*** |
| 46 | Schedule & Scale | Active Match Days / Season | 2016-2026 | Mann-Whitney U | 53.455 | 25.000 | <0.0001 | — | IPL Longer |
| 47 | Schedule & Scale | Matches per Team / Season | 2016-2026 | Mann-Whitney U | 14.832 | 10.777 | <0.0001 | — | IPL Heavier |
| 48 | Schedule & Scale | Unique Players Used / Season | 2016-2026 | Mann-Whitney U | 177.545 | 116.273 | <0.0001 | — | IPL Larger |
| 49 | Schedule & Scale | Host Venues / Season | 2016-2026 | Mann-Whitney U | 9.727 | 3.182 | 0.0004 | — | IPL Wider |
| 50 | Composite Verdict | 4-Persona Sensitivity Score (0-100) | 2016-2026 | Weighted Pillar Index | 49.650 | 50.350 | — | — | **PSL (Weight-Sensitive)** |

---

## Limitations & Nuances

- **Schedule-length confounder (`T23`, `T44`):** PSL's shorter league stage inflates unique 50+ scorers per team-match (`0.470` vs. `0.402`) and compresses seasonal PoTM Gini (`0.161` vs. `0.208`).
- **Statistical power (`T14`, `T16–T20`, `T39–T40`):** Only 26 crossover batters, 30 crossover bowlers, and 6 qualifying PSL death bowlers met thresholds; borderline p-values (`0.080`, `0.088`) are inconclusive rather than proof of equality.
- **No ball-tracking/dimension data:** Boundary lengths, pitch grass, dew readings, and release speeds are absent from Cricsheet CSVs.
- **No unverified financial figures:** Commercial valuations and salary caps are intentionally excluded in favor of Cricsheet-verified schedule, workload, and talent-pool scale metrics (`T46–T49`).

---

## Repository Structure & Reproduction

```text
ipl-vs-psl-statistical-audit/
├── data/
│   ├── raw/                  # IPL & PSL Kaggle Cricsheet CSVs
│   └── processed/            # Aligned matches + schedule_scale_2016_2026.csv
├── notebooks/
│   ├── 01_setup_and_preprocess.ipynb
│   ├── 02_50_unbiased_tests.ipynb
│   ├── 03_diagnostics_and_charts.ipynb
│   └── 04_build_final_deliverable.ipynb
├── results/
│   ├── master_50_tests_final.csv
│   ├── master_50_tests_with_fdr.csv
│   ├── era_bowling_audit.csv
│   ├── sensitivity_scorecard.csv
│   ├── crossover_batters.csv
│   └── crossover_bowlers.csv
├── images/                   # 11 publication-ready 300-DPI charts
└── report/
    ├── IPL_vs_PSL_Statistical_Audit_Report.md
    └── IPL_vs_PSL_Statistical_Audit_Report.html   # Print-to-PDF ready
```

```bash
git clone https://github.com/abhicool437-cyber/ipl-vs-psl-statistical-audit.git
# Run notebooks 01 -> 02 -> 03 -> 04 in Jupyter (pandas, numpy, scipy, matplotlib)
```

---

## Attribution & Author

- **Data:** Cricsheet (ODC-By v1.0) via companion IPL (2008–2026) and PSL (2016–2026) Kaggle datasets by Biswajit Brahmma.
- **Author:** Abhishek Pandey — M.Sc. Data Science, Chandigarh University | [GitHub](https://github.com/abhicool437-cyber) | [LinkedIn](https://www.linkedin.com/in/abhishek-pandey-846907230/)
