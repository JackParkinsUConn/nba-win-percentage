# Predicting NBA Win Percentage

A 45 page regression paper by **Carter Morissette and Jack Parkins** (UConn, Fall 2025). We replicated a published win percentage model (Yao, Chen and Chen, 2018), then took it to the 2024-25 season.

**[Read the paper](nba-win-percentage-paper.pdf)** or **[play with the interactive model](https://parkinsjack.netlify.app)**

## Results

| Model | Season | R² | Adjusted R² |
|---|---|---|---|
| Full regression | 2015-16 | 96.76% | 95.05% |
| Trimmed | 2015-16 | | 95.33% |
| Salary cap interaction | 2024-25 | | 95.48% |

- Payroll barely matters once you know how a team shoots, scores and defends
- All 30 teams land inside the 95% prediction band for 2015-16

## Method

Team box score stats from 2003-04 through 2015-16, z scored, fit with multiple linear regression in R. We used ANOVA to trim predictors, then VIFs, residual plots and outlier checks. All the R code is in the paper.

## Caveats

Each season is only 30 teams, so overfitting is a real risk. These stats come from the same games as the win totals, so the model explains a season more than it forecasts one.

Data: Basketball Reference, Spotrac, RealGM.
