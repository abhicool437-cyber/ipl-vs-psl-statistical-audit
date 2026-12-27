\# IPL vs. PSL (2016–2026): An Unbiased 50-Test Statistical Audit



\[!\[Data Window](https://img.shields.io/badge/Window-2016--2026-1D4ED8)]()

\[!\[Core Tests](https://img.shields.io/badge/Core%20Tests-44%20Pre--Registered-059669)]()

\[!\[BH FDR Adjusted](https://img.shields.io/badge/FDR%20Check-Included-64748B)]()



An apples-to-apples statistical audit comparing the \*\*Indian Premier League (IPL)\*\* and \*\*Pakistan Super League (PSL)\*\* across \*\*698 IPL\*\* and \*\*346 PSL\*\* clean, non-DLS regulation matches (2016–2026) — designed to replace fan-war narratives with pre-registered hypothesis testing, era controls, pitch adjustments, and multiple-testing correction.



\---



\## Headline Verdict (Scorecard A — Pure On-Field Cricket)



| Lens | IPL Edges | PSL Edges | Statistical Ties | Equal-Weight Score (0–100) | Leader |

|---|---:|---:|---:|---:|---|

| \*\*Nominal (`p < 0.05`)\*\* | 12 | 8 | 24 | IPL \*\*49.65\*\* / PSL \*\*50.35\*\* | PSL \*(Weight-Sensitive)\* |

| \*\*Strict BH FDR (`q < 0.05`)\*\* | 9 | 5 | 30 | IPL \*\*50.67\*\* / PSL \*\*49.33\*\* | IPL \*(Weight-Sensitive)\* |



> \*\*Core Takeaway:\*\* Across 44 pre-registered pure-cricket tests, neither league sweeps the other. \*\*IPL holds a decisive batting, scoring-tempo, and franchise-parity advantage\*\*, while \*\*PSL sweeps core bowling-discipline and wicket-taking metrics\*\*. Under the \*\*4-Persona Weight Sensitivity Test (Test 50)\*\*, two analyst lenses pick IPL and two pick PSL — confirming that "which league plays better cricket" depends on what a viewer values.



\### Pillar-by-Pillar Breakdown (`50.0` = Dead Even)



| Pillar | Tests | IPL Edge | PSL Edge | Tie | Nominal Score (IPL / PSL) | FDR `q < 0.05` (IPL / PSL / Tie) |

|---|---:|---:|---:|---:|---:|---:|

| \*\*Batting\*\* | 17 | 9 | 2 | 6 | \*\*70.6\*\* / 29.4 | 7 / 1 / 9 |

| \*\*Bowling\*\* | 7 | 0 | 5 | 2 | 14.3 / \*\*85.7\*\* | 0 / 4 / 3 |

| \*\*Drama \& Parity\*\* | 7 | 2 | 1 | 4 | \*\*57.1\*\* / 42.9 | 2 / 0 / 5 |

| \*\*Tactical \& Knockout\*\* | 5 | 0 | 0 | 5 | 50.0 / 50.0 | 0 / 0 / 5 |

| \*\*Skill Translation\*\* \*(Same-Player + UAE)\* | 8 | 1 | 0 | 7 | \*\*56.2\*\* / 43.8 | 0 / 0 / 8 |



\### Test 50: 4-Persona Sensitivity Verdict



| Analyst Persona | IPL (0–100) | PSL (0–100) | Leader |

|---|---:|---:|---|

| Equal Weight (20% each pillar) | 49.65 | \*\*50.35\*\* | PSL |

| Bowling \& Balance Purist \*(35% Bowling, 20% Skill/Drama, 15% Tactical, 10% Batting)\* | 42.24 | \*\*57.76\*\* | PSL |

| Drama \& Entertainment Fan \*(35% Drama, 30% Batting, 15% Tactical, 10% Bowling/Skill)\* | \*\*55.73\*\* | 44.27 | IPL |

| Pure Skill-Translation Analyst \*(50% Skill, 15% Bowling/Tactical, 10% Batting/Drama)\* | \*\*50.54\*\* | 49.46 | IPL |



!\[Day 10 Pillar Radar and 4-Persona Sensitivity](images/day10\_final\_radar\_sensitivity.png)



\---



\## Key Anti-Bias Controls



1\. \*\*Pre-Registered Metrics \& 3-Way Verdicts:\*\* Every test ends in `IPL Edge`, `PSL Edge`, or `Statistical Tie` (`p >= 0.05`). No metric was dropped for favoring either league.

2\. \*\*Rule-Era Split:\*\* Pure 11v11 \*\*Era 1 (2016–2022: 416 IPL, 205 PSL clean 1st innings)\*\* is separated from \*\*Era 2 (2023–2026)\*\*, tracking IPL's Impact Player era via Difference-in-Differences (`T2`: `+1.153` vs. `+0.810` RPO, `p = 0.0527`, Tie).

3\. \*\*No Raw Totals:\*\* Comparisons use rate metrics, per-innings distributions, or matched within-player deltas (161,159 IPL vs. 78,835 PSL legal deliveries).

4\. \*\*Exact Cricket Denominators:\*\* Legal balls exclude wides and no-balls for bowling economy/strike rate; batter balls include no-balls; bowler wickets exclude run outs and retired hurt.

5\. \*\*Natural Experiments:\*\*

&#x20;  \* \*\*Paired Same-Player Test (`T16–T20`):\*\* Permanent Cricsheet IDs matched across \*\*26 crossover batters\*\* and \*\*30 crossover bowlers\*\* (min. 150 balls in each league) — all 5 paired tests returned statistical ties.

&#x20;  \* \*\*UAE Identical-Stadium Subset (`T36–T38`):\*\* Dubai, Sharjah, and Abu Dhabi only (87 IPL vs. 117 PSL clean 1st innings).

6\. \*\*Multiple-Testing Control:\*\* Benjamini-Hochberg False Discovery Rate (`fdr\_q < 0.05`) is reported alongside nominal `p`-values across all 44 core tests.

7\. \*\*On-Field vs. Commercial Separation:\*\* Pure cricket (`Scorecard A`) is isolated from economics (`Tests 46–49`, pending verified sourced inputs in `data/raw/league\_economics\_2026.csv`).



\---



\## Featured Visuals



| Scoring Evolution (2016–2026) | Same-Player Crossover Test |

| :---: | :---: |

| !\[Scoring Evolution](images/day01\_scoring\_evolution.png) | !\[Same Player Test](images/day04\_same\_player\_scatter.png) |



| Bowling Craft \& Discipline | UAE Neutral Venues \& Pitch Diversity |

| :---: | :---: |

| !\[Bowling Craft](images/day06\_bowling\_craft.png) | !\[UAE and Venues](images/day08\_uae\_and\_venues.png) |



\---



\## Complete 50-Test Scorecard



`\*` denotes tests surviving Benjamini-Hochberg FDR correction (`q < 0.05`).



| ID | Pillar | Metric | Era / Scope | Test | IPL | PSL | `p`-value | `q`-value | Verdict |

|---:|---|---|---|---|---:|---:|---:|---:|---|

| 1 | Batting | Pure 11v11 1st-Innings Score | 2016–2022 | Mann-Whitney U | 167.409 | 161.327 | 0.02290 | 0.06506 | IPL Edge |

| 2 | Context | Era 2 − Era 1 Run Rate Shock (DiD) | Era 1 vs 2 | Bootstrap 3000× | +1.153 | +0.810 | 0.05267 | — | Statistical Tie \*(Context)\* |

| 3 | Batting | 200+ 1st-Innings Total % | 2016–2026 | Chi-Square 2×2 | 25.215 | 17.630 | 0.00746 | 0.02984 | \*\*IPL Edge\*\*\* |

| 4 | Batting | 180+ Chase Win % | 2016–2026 | Chi-Square 2×2 | 34.426 | 32.394 | 0.75240 | 0.84886 | Statistical Tie |

| 5 | Batting | Ceiling Skew (P95 − Median Score) | 2016–2026 | Bootstrap 3000× | 56.000 | 54.750 | 0.79200 | 0.85360 | Statistical Tie |

| 6 | Batting | Legal Balls per Six \*(↓ better)\* | 2016–2026 | Chi-Square 2×2 | 15.695 | 17.796 | <0.0001 | <0.0001 | \*\*IPL Edge\*\*\* |

| 7 | Batting | Boundary Run Share % | 2016–2026 | Mann-Whitney U | 58.625 | 57.734 | 0.02937 | 0.07179 | IPL Edge |

| 8 | Bowling | Non-Wicket Dot-Ball Choke % | 2016–2026 | Chi-Square 2×2 | 29.298 | 29.747 | 0.02366 | 0.06506 | PSL Edge |

| 9 | Batting | Strike-Rotation IQ % (1s \& 2s) | 2016–2026 | Chi-Square 2×2 | 55.529 | 54.510 | 0.00002 | 0.00022 | \*\*IPL Edge\*\*\* |

| 10 | Batting | 20+ Run Overs per 100 Overs | 2016–2026 | Chi-Square 2×2 | 2.823 | 2.314 | 0.00343 | 0.01677 | \*\*IPL Edge\*\*\* |

| 11 | Batting | Powerplay Runs per Wicket | 2016–2026 | Bootstrap 3000× | 35.977 | 32.405 | 0.01133 | 0.03835 | \*\*IPL Edge\*\*\* |

| 12 | Batting | Middle-Overs Run Rate (Ov 7–15) | 2016–2026 | Mann-Whitney U | 8.302 | 8.043 | 0.00528 | 0.02323 | \*\*IPL Edge\*\*\* |

| 13 | Batting | Death-Overs Run Rate (Ov 16–20) | 2016–2026 | Mann-Whitney U | 10.417 | 9.995 | 0.08164 | 0.16328 | Statistical Tie |

| 14 | Bowling | Elite Death-Bowler Econ IQR \*(↓ better)\* | 2016–2026 | Levene's Test | 0.650 | 0.611 | 0.66419 | 0.80066 | Statistical Tie |

| 15 | Batting | Acceleration Ratio (Death/PP RR) | 2016–2026 | Mann-Whitney U | 1.299 | 1.307 | 0.25701 | 0.39281 | Statistical Tie |

| 16 | Skill Trans. | Crossover Batter SR (`n=26`) \*(↓ harder)\* | 2016–2026 | Wilcoxon | 140.814 | 139.890 | 0.94030 | 0.96217 | Statistical Tie |

| 17 | Skill Trans. | Crossover Batter Avg (`n=26`) \*(↓ harder)\* | 2016–2026 | Wilcoxon | 29.173 | 29.418 | 0.59955 | 0.77589 | Statistical Tie |

| 18 | Skill Trans. | Crossover Runs Above Par/100 \*(↓ harder)\* | 2016–2026 | Wilcoxon | -3.140 | +1.038 | 0.07957 | 0.16328 | Statistical Tie |

| 19 | Skill Trans. | Crossover Bowler Econ (`n=30`) \*(↑ harder)\* | 2016–2026 | Wilcoxon | 8.675 | 8.416 | 0.08794 | 0.16823 | Statistical Tie |

| 20 | Skill Trans. | Crossover Bowler SR (`n=30`) \*(↑ harder)\* | 2016–2026 | Wilcoxon | 21.862 | 21.901 | 0.67328 | 0.80066 | Statistical Tie |

| 21 | Batting | Lower-Order #6–#8 Strike Rate | 2016–2026 | Mann-Whitney U | 142.299 | 139.804 | 0.25890 | 0.39281 | Statistical Tie |

| 22 | Batting | Top-3 Run Dependency % \*(↓ deeper)\* | 2016–2026 | Mann-Whitney U | 54.056 | 51.851 | 0.03117 | 0.07218 | PSL Edge |

| 23 | Batting | Unique 50+ Scorers / Team-Match | 2016–2026 | Mann-Whitney U | 0.402 | 0.470 | 0.00132 | 0.00726 | \*\*PSL Edge\*\*\* |

| 24 | Batting | 30+@150+ SR Cameos per Innings | 2016–2026 | Mann-Whitney U | 1.234 | 1.064 | 0.00048 | 0.00352 | \*\*IPL Edge\*\*\* |

| 25 | Batting | Collapse Rate % (All Out < 120) \*(↓ better)\* | 2016–2026 | Chi-Square 2×2 | 3.582 | 4.624 | 0.30073 | 0.42684 | Statistical Tie |

| 26 | Bowling | Wides+No-Balls / 100 Balls \*(↓ better)\* | 2016–2026 | Chi-Square 2×2 | 3.965 | 3.565 | <0.0001 | <0.0001 | \*\*PSL Edge\*\*\* |

| 27 | Bowling | Balls per Bowler Wicket \*(↓ sharper)\* | 2016–2026 | Chi-Square 2×2 | 20.693 | 19.461 | 0.00119 | 0.00726 | \*\*PSL Edge\*\*\* |

| 28 | Bowling | Shutdown Overs (≤4 bowler runs) % | 2016–2026 | Chi-Square 2×2 | 20.697 | 22.352 | 0.00016 | 0.00141 | \*\*PSL Edge\*\*\* |

| 29 | Bowling | 4+ Wicket Hauls per 100 Matches | 2016–2026 | Mann-Whitney U | 22.779 | 26.301 | 0.22686 | 0.38350 | Statistical Tie |

| 30 | Bowling | Direct Dismissals (Bowled + LBW %) | 2016–2026 | Chi-Square 2×2 | 22.997 | 28.511 | <0.0001 | <0.0001 | \*\*PSL Edge\*\*\* |

| 31 | Drama \& Parity | Nail-Biter Match % (≤10r / ≤2w / tie) | 2016–2026 | Chi-Square 2×2 | 12.607 | 13.873 | 0.63542 | 0.79881 | Statistical Tie |

| 32 | Drama \& Parity | Last-Over Finish % (2nd Inn Ov 20) | 2016–2026 | Chi-Square 2×2 | 58.309 | 50.000 | 0.01324 | 0.04161 | \*\*IPL Edge\*\*\* |

| 33 | Drama \& Parity | Tied / Super Over Match % | 2016–2026 | Chi-Square 2×2 | 1.401 | 1.133 | 0.93998 | 0.96217 | Statistical Tie |

| 34 | Drama \& Parity | Toss Bias `|Win%−50%|` \*(↓ fairer)\* | 2016–2026 | Bootstrap 3000× | 2.722 | 8.092 | 0.09400 | 0.17233 | Statistical Tie |

| 35 | Drama \& Parity | Comeback Win % (3+ PP Wkts Lost) | 2016–2026 | Chi-Square 2×2 | 26.033 | 26.190 | 1.00000 | 1.00000 | Statistical Tie |

| 36 | Skill Trans. | UAE Same-Stadium 1st-Inn Score | UAE Only | Mann-Whitney U | 162.586 | 153.607 | 0.04382 | 0.09640 | IPL Edge |

| 37 | Skill Trans. | UAE Same-Stadium Balls/Six \*(↓ power)\* | UAE Only | Chi-Square 2×2 | 20.557 | 20.208 | 0.69274 | 0.80212 | Statistical Tie |

| 38 | Skill Trans. | UAE Chasing Skew `|Win%−50%|` \*(↓ balanced)\* | UAE Only | Bootstrap 3000× | 7.471 | 13.248 | 0.39267 | 0.53992 | Statistical Tie |

| 39 | Tactical/KO | Pitch Diversity Std Dev (Venues ≥10m) | 2016–2026 | Bootstrap 3000× | 9.201 | 14.433 | 0.21067 | 0.37078 | Statistical Tie |

| 40 | Tactical/KO | Venue Chasing-Bias IQR % \*(↓ uniform)\* | 2016–2026 | Bootstrap 3000× | 8.571 | 20.701 | 0.23533 | 0.38350 | Statistical Tie |

| 41 | Tactical/KO | Playoff Choke Delta (PO − LG RPO) | 2016–2026 | Bootstrap 3000× | -0.327 | -0.035 | 0.29267 | 0.42684 | Statistical Tie |

| 42 | Tactical/KO | Playoff Win Margin RPO \*(↓ tighter)\* | 2016–2026 | Mann-Whitney U | 1.206 | 1.201 | 0.79540 | 0.85360 | Statistical Tie |

| 43 | Tactical/KO | Playoff Chasing Win % | 2016–2026 | Chi-Square 2×2 | 54.762 | 44.186 | 0.44840 | 0.59787 | Statistical Tie |

| 44 | Drama \& Parity | PoTM Gini per Season \*(↓ deeper cast)\* | 2016–2026 | Mann-Whitney U | 0.208 | 0.161 | 0.02557 | 0.06618 | PSL Edge |

| 45 | Drama \& Parity | Season Win% Std Dev \*(↓ more parity)\* | 2016–2026 | Mann-Whitney U | 0.136 | 0.185 | 0.00862 | 0.03161 | \*\*IPL Edge\*\*\* |

| 46 | Macro Econ. | Per-Team Salary Cap (USD Millions) | 2026–2027 | Macro Ratio | — | — | — | — | Pending Verified Input |

| 47 | Macro Econ. | Annual Media Rights / Match (USD M) | 2026–2027 | Macro Ratio | — | — | — | — | Pending Verified Input |

| 48 | Macro Econ. | Audience Watch-Minutes / Match (M) | 2026–2027 | Macro Ratio | — | — | — | — | Pending Verified Input |

| 49 | Macro Econ. | League Window Duration (Days) | 2026–2027 | Macro Ratio | — | — | — | — | Pending Verified Input |

| 50 | Composite | 4-Persona Sensitivity Score (0–100) | 2016–2026 | Weighted Index | 49.65 | 50.35 | — | — | \*\*PSL (Weight-Sensitive)\*\* |



\---



\## Important Limitations \& Nuances



\* \*\*Sample-size \& schedule-length effect (`T23`, `T44`):\*\* PSL's shorter league stage per team inflates unique 50+ scorers per team-match (`0.470` vs. `0.402`) and compresses single-season PoTM Gini (`0.161` vs. `0.208`) compared to IPL's longer schedule.

\* \*\*Small-sample statistical power (`T14`, `T16–T20`, `T39–T40`):\*\* Only 26 crossover batters, 30 crossover bowlers, and 6 qualifying PSL death bowlers met minimum thresholds; moderate real differences (like `T18` `p = 0.080` and `T19` `p = 0.088`) remain inconclusive rather than proven identical.

\* \*\*No tracking/dimension data:\*\* Boundary lengths, pitch grass/dew readings, and ball-speed/spin-tracking metrics are absent from Cricsheet CSVs.

\* \*\*Commercial layer pending:\*\* Populate `data/raw/league\_economics\_2026.csv` with cited public sources before running the final Day 10 macro comparison.



\---



\## Repository Structure \& Reproduction



```text

ipl-vs-psl-statistical-audit/

├── data/

│   ├── raw/                  # IPL \& PSL Kaggle Cricsheet CSVs + league\_economics\_2026.csv

│   └── processed/            # Aligned 2016–2026 match file (deliveries auto-generated by NB1)

├── notebooks/

│   ├── 01\_setup\_and\_preprocess.ipynb

│   ├── 02\_50\_unbiased\_tests.ipynb

│   └── 03\_diagnostics\_and\_charts.ipynb

├── results/

│   ├── master\_50\_tests.csv

│   ├── master\_50\_tests\_with\_fdr.csv

│   ├── sensitivity\_scorecard.csv

│   ├── crossover\_batters.csv

│   └── crossover\_bowlers.csv

├── images/                   # 10 publication-ready 300-DPI charts (day01–day10)

└── report/

&#x20;   └── IPL\_vs\_PSL\_Statistical\_Audit\_Report.md

```



```bash

git clone \[https://github.com/abhicool437-cyber/ipl-vs-psl-statistical-audit.git](https://github.com/abhicool437-cyber/ipl-vs-psl-statistical-audit.git)

\# Run notebooks/01 -> 02 -> 03 sequentially in Jupyter (pandas, numpy, scipy, matplotlib)

```



\---



\## Data Attribution \& Author



\* \*\*Match \& ball-by-ball data:\*\* Cricsheet (ODC-By v1.0), accessed via companion IPL (2008–2026) and PSL (2016–2026) Kaggle datasets by Biswajit Brahmma.

\* \*\*Author:\*\* Abhishek Pandey — M.Sc. Data Science, Chandigarh University | \[GitHub](https://github.com/abhicool437-cyber) | \[LinkedIn](https://www.linkedin.com/in/abhishek-pandey-846907230/)

