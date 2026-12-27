\# IPL vs. PSL (2016–2026): Pre-Registered Unbiased Statistical Audit



\*\*Author:\*\* Abhishek Pandey  

\*\*Repository:\*\* https://github.com/abhicool437-cyber/ipl-vs-psl-statistical-audit  

\*\*Data Window:\*\* 2016–2026 (Common Overlapping Era)  

\*\*Clean Sample:\*\* 698 IPL matches (1,396 innings; 161,159 legal balls) vs. 346 PSL matches (692 innings; 78,835 legal balls)



\---



\## 1. Executive Summary



Triggered by the late-2026 debate over overseas players signing direct PSL deals instead of entering IPL's auction cycle, this study audits pure on-field cricket quality between the IPL and PSL without confirmation bias. Instead of selecting metrics designed to favor either tournament, 44 pure-cricket hypotheses, 1 rule-era context test, 4 macro-economics placeholders, and 1 composite sensitivity index were pre-registered and evaluated using non-parametric inference (`Mann-Whitney U`, `Chi-Square 2×2`, `Wilcoxon Signed-Rank`, `Levene's Test`, and 3,000-iteration bootstrap tests).



\*\*Headline Results:\*\*

\- \*\*Nominal `p < 0.05` (44 core tests):\*\* \*\*12 IPL Edges | 8 PSL Edges | 24 Statistical Ties\*\* (equal-weight composite: \*\*PSL 50.35 vs. IPL 49.65\*\*).

\- \*\*Benjamini-Hochberg FDR `q < 0.05`:\*\* \*\*9 IPL Edges | 5 PSL Edges | 30 Statistical Ties\*\* (equal-weight composite flips to \*\*IPL 50.67 vs. PSL 49.33\*\*).

\- \*\*Strongest IPL Domain:\*\* Batting pillar (\*\*70.6\*\* vs. 29.4) — led by six-hitting density (`15.695` vs. `17.796` balls/six), 200+ 1st-innings totals (`25.215%` vs. `17.630%`), strike rotation (`55.529%` vs. `54.510%`), Powerplay preservation (`35.977` vs. `32.405` runs/wicket), middle-overs tempo (`8.302` vs. `8.043` RPO), 20+ run overs (`2.823` vs. `2.314` per 100), high-impact cameos (`1.234` vs. `1.064` per innings), last-over finishes (`58.309%` vs. `50.000%`), and tighter franchise parity (`0.136` vs. `0.185` season win% SD).

\- \*\*Strongest PSL Domain:\*\* Bowling pillar (\*\*85.7\*\* vs. 14.3) — led by direct dismissals (`28.511%` vs. `22.997%` bowled/LBW), extras discipline (`3.565` vs. `3.965` wides+no-balls per 100 balls), shutdown overs (`22.352%` vs. `20.697%` ≤4 bowler runs), and bowler strike rate (`19.461` vs. `20.693` legal balls/wicket), all four surviving FDR correction.



\---



\## 2. Data Provenance \& Preprocessing Controls



Raw Cricsheet-derived match and ball-by-ball CSVs for both leagues were aligned inside `notebooks/01\_setup\_and\_preprocess.ipynb`:



1\. \*\*Common Time Window:\*\* IPL matches prior to 2016 were excluded from head-to-head tests so both leagues span 11 overlapping seasons (2016–2026).

2\. \*\*Collision-Safe Identifiers \& Franchise Merging:\*\* All matches received league-prefixed UIDs (`IPL\_`, `PSL\_`). Rebranded franchises (`Delhi Daredevils`→`Delhi Capitals`, `Kings XI Punjab`→`Punjab Kings`, `Royal Challengers Bangalore`→`Royal Challengers Bengaluru`, `Rising Pune Supergiant`→`Rising Pune Supergiants`) were merged prior to parity tests.

3\. \*\*Rule-Era Stratification:\*\* Matches were partitioned into \*\*Era 1 (2016–2022: Pure 11v11; 416 IPL, 205 PSL 1st innings)\*\* and \*\*Era 2 (2023–2026: Rule Split including IPL Impact Player)\*\*.

4\. \*\*DLS, Super Overs \& Denominators:\*\* DLS-affected and no-result matches were excluded from scoring/win checks (retaining ties separately for `T33`: `714` IPL, `353` PSL non-DLS matches). Super Overs (`innings > 2`) were isolated from regulation play. Bowling metrics count only legal deliveries and exclude byes/leg-byes/penalties; batter balls include no-balls; bowler wickets exclude run outs and retired hurt.

5\. \*\*Context Adjustment \& Order Derivation:\*\* Each delivery received a `runs\_above\_par` residual relative to its match average run rate, and exact batting positions (`#1`–`#11`) were inferred by order of appearance per innings.



\---



\## 3. Pillar-by-Pillar Statistical Analysis



\### 3.1 Batting \& Scoring Tempo (17 Tests — IPL 70.6 | PSL 29.4)

\- \*\*Scoring \& Power (FDR-significant):\*\* IPL posts a higher 200+ 1st-innings rate (`25.215%` vs. `17.630%`, `q = 0.02984`), denser six-hitting (`15.695` vs. `17.796` legal balls/six, `q < 0.0001`), more 20+ run overs (`2.823` vs. `2.314` per 100 completed overs, `q = 0.01677`), and better strike rotation on non-boundary legal balls (`55.529%` vs. `54.510%`, `q = 0.00022`).

\- \*\*Phase Control:\*\* IPL dominates Powerplay runs/wicket (`35.977` vs. `32.405`, `q = 0.03835`) and Middle-Overs run rate (`8.302` vs. `8.043`, `q = 0.02323`), while Death-Overs run rate (`10.417` vs. `9.995`, `p = 0.08164`) and Acceleration Ratio (`1.299` vs. `1.307`, `p = 0.25701`) are statistical ties.

\- \*\*Rule-Era Context (`T2`):\*\* Era 2 run rates jumped `+1.153` RPO in IPL vs. `+0.810` RPO in PSL (`diff = +0.342`, `p = 0.05267`). Notably, even inside pure 11v11 \*\*Era 1 (`T1`)\*\*, IPL averaged `167.409` vs. `161.327` (`+6.082` runs, `p = 0.0229`, though borderline under FDR at `q = 0.06506`).

\- \*\*Depth Counterpunch:\*\* IPL produced more 30+@150+ SR cameos per innings (`1.234` vs. `1.064`, `q = 0.00352`), yet PSL showed lower Top-3 run dependency (`51.851%` vs. `54.056%`, `p = 0.03117`, `q = 0.07218`) and higher unique 50+ scorers per team-match (`0.470` vs. `0.402`, `q = 0.00726`) — partly influenced by PSL's shorter season length (see Section 6).



\### 3.2 Bowling Craft \& Discipline (7 Tests — PSL 85.7 | IPL 14.3)

PSL achieved the strongest single-pillar sweep in the audit: \*\*5 PSL Edges, 0 IPL Edges, 2 Statistical Ties\*\*. Four of five survive strict FDR correction:

\- \*\*Direct Threat (`T30`):\*\* `28.511%` bowled/LBW in PSL vs. `22.997%` in IPL (`q < 0.0001`).

\- \*\*Discipline (`T26`):\*\* `3.565` wides+no-balls per 100 deliveries in PSL vs. `3.965` in IPL (`q < 0.0001`).

\- \*\*Containment (`T28`):\*\* `22.352%` shutdown overs (≤4 bowler runs) in PSL vs. `20.697%` in IPL (`q = 0.00141`).

\- \*\*Penetration (`T27`):\*\* `19.461` legal balls per bowler wicket in PSL vs. `20.693` in IPL (`q = 0.00726`).

\- \*\*Nominal Edge Only (`T8`):\*\* Non-wicket dot-ball choke was `29.747%` vs. `29.298%` (`p = 0.02366`, `q = 0.06506`).

\- \*\*Recommended Follow-Up:\*\* Because `T26–T30` span both eras combined, running the Era 1-only check in `03\_diagnostics\_and\_charts.ipynb` confirms how much of PSL's bowling gap predates IPL's Impact Player rule.



\### 3.3 Drama \& Franchise Parity (7 Tests — IPL 57.1 | PSL 42.9)

\- \*\*IPL Wins (both FDR-significant):\*\* Far more chases reach Over 20 (`58.309%` vs. `50.000%`, `q = 0.04161`), and \*\*season-to-season franchise parity is significantly tighter in IPL\*\* (`0.136` vs. `0.185` SD in team win%, `q = 0.03161`) — overturning the popular myth that IPL is less competitive league-wide than PSL.

\- \*\*Close Entertainment Ties:\*\* Nail-biters (`12.607%` vs. `13.873%`), Super Over ties (`1.401%` vs. `1.133%`), and comebacks after 3+ Powerplay wickets (`26.033%` vs. `26.190%`, `p = 1.0`) are virtually indistinguishable.

\- \*\*Toss Note (`T34`):\*\* IPL toss winners won `52.7%` (bias `2.722` pp) vs. PSL's `58.1%` (bias `8.092` pp), a gap just short of significance at `p = 0.094`.



\### 3.4 Tactical Diversity \& Knockout Pressure (5 Tests — Dead Even 50.0 / 50.0)

All five tests returned statistical ties across `19` IPL vs. `8` PSL qualifying venues (≥10 matches) and `42` IPL vs. `43` PSL playoff games: Pitch Diversity SD (`9.201` vs. `14.433`, `p = 0.211`), Venue Chasing-Bias IQR (`8.571%` vs. `20.701%`, `p = 0.235`), Playoff Choke Delta (`-0.327` vs. `-0.035` RPO, `p = 0.293`), Playoff Win Margin (`1.206` vs. `1.201` RPO, `p = 0.795`), and Playoff Chasing Win % (`54.762%` vs. `44.186%`, `p = 0.448`).



\### 3.5 Skill Translation: Same-Player \& UAE Natural Experiments (8 Tests — IPL 56.2 | PSL 43.8)

\- \*\*UAE Identical Stadiums (`T36–T38`):\*\* IPL scored `+8.979` runs higher in 1st innings (`162.586` vs. `153.607`, `p = 0.04382`, though `q = 0.09640`), while six-hitting density (`20.557` vs. `20.208` balls/six, `p = 0.693`) and chasing skew (`57.5%` vs. `63.2%`, `p = 0.393`) stayed tied.

\- \*\*Paired Same-Player Tests (`T16–T20`):\*\* Across \*\*26 batters\*\* and \*\*30 bowlers\*\* with 150+ balls in both leagues, \*\*0 of 5 paired tests reached `p < 0.05`\*\*. Still, two directional signals sit right near the threshold and merit tracking as more players cross over in 2027:

&#x20; - Crossover `Runs Above Par / 100 balls` (`T18`): `-3.140` in IPL vs. `+1.038` in PSL (`p = 0.07957`) — hinting overseas batters perform slightly \*below\* match par in IPL relative to local Indian peers.

&#x20; - Crossover Bowler Economy (`T19`): `8.675` in IPL vs. `8.416` in PSL (`p = 0.08794`).



\---



\## 4. The FDR Flip \& Weight-Sensitivity Analysis



Running 44 simultaneous hypotheses at `α = 0.05` inflates false-discovery risk. Applying Benjamini-Hochberg FDR trims \*\*6 borderline results\*\* (3 IPL, 3 PSL):

\- \*\*Dropped IPL Edges:\*\* `T1` (`q = 0.065`), `T7` (`q = 0.072`), `T36` (`q = 0.096`).

\- \*\*Dropped PSL Edges:\*\* `T8` (`q = 0.065`), `T22` (`q = 0.072`), `T44` (`q = 0.066`).



Remarkably, this symmetric trim shifts the equal-weight pure-cricket composite from \*\*PSL 50.35 / IPL 49.65\*\* (nominal) to \*\*IPL 50.67 / PSL 49.33\*\* (FDR-strict). Coupled with Test 50's 4-persona split (\*\*2 IPL, 2 PSL\*\*), the evidence supports a nuanced verdict: \*\*neither league dominates across all dimensions of T20 cricket\*\*.



\---



\## 5. Macro Commercial Layer (`Tests 46–49` — Pending Verified Input)



Commercial scale, broadcast revenue, audience watch time, and league window length are intentionally quarantined in `data/raw/league\_economics\_2026.csv` so financial firepower never distorts pure on-field scores. Populate those four rows with official, dated public sources and re-run `02\_50\_unbiased\_tests.ipynb` to complete the economic/direct-signing layer.



\---



\## 6. Key Limitations



1\. \*\*Schedule-Length Bias in `T23` \& `T44`:\*\* Unique 50+ scorers per team-match (`T23`) and seasonal PoTM Gini (`T44`) exhibit diminishing-return effects over longer IPL seasons compared to PSL's shorter league stage.

2\. \*\*Statistical Power:\*\* Paired crossover samples (`n = 26`, `n = 30`) and qualifying PSL death bowlers (`n = 6`) have limited power to detect small-to-medium effects.

3\. \*\*Unobserved Physical Factors:\*\* Boundary dimensions, pitch hardness, altitude, dew volume, and ball-tracking speed/swing data are unavailable in Cricsheet ball-by-ball CSVs.

4\. \*\*Rule-Era Pool in Combined Tests:\*\* `T26–T30` combine Era 1 and Era 2; interpret bowling gaps alongside the Era-split diagnostic in Notebook 3.

5\. \*\*Macro Inputs Pending:\*\* Tests 46–49 remain unpopulated until verified URLs are added.



\---



\## 7. Reproducibility



Clone `https://github.com/abhicool437-cyber/ipl-vs-psl-statistical-audit` and execute notebooks `01\_setup\_and\_preprocess.ipynb` → `02\_50\_unbiased\_tests.ipynb` → `03\_diagnostics\_and\_charts.ipynb` sequentially in Python (`pandas`, `numpy`, `scipy`, `matplotlib`). Data sourced from Cricsheet (ODC-By v1.0) via companion Kaggle datasets by Biswajit Brahmma.

