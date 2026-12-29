# CBB model performance

| group | picks | record | win_pct | units | roi | avg_clv | beat_close_pct |
| --- | --- | --- | --- | --- | --- | --- | --- |
| All picks | 25 | 10-15-0 | 0.4 | -5.76 | -0.23 | 0.22 | 0.261 |
| Spreads A | 1 | 0-1-0 | 0.0 | -1.0 | -1.0 |  |  |
| Spreads B | 14 | 7-7-0 | 0.5 | -0.49 | -0.035 | -0.21 | 0.143 |
| Totals (paper) | 10 | 3-7-0 | 0.3 | -4.27 | -0.427 | 0.89 | 0.444 |

## Calibration (all projected games, against DraftKings closing lines)

- Games: 230
- Spread blend weight the data supports: 0.299 over 230 games (config 0.15 high-major / 0.25 other); residual SD 12.2 (config 11)
- Total blend weight the data supports: -0.268 over 230 games (config 0.20); residual SD 16.23 (config 17)
- Weights need 30+ games to show and several hundred before they should change the config.

## Own model (v2) lab

Latest walk-forward results of our own ratings vs the closing line are in data/lab/report.md (private). Judge them with the agreed drop rule in the Drive doc "CBB Own Model v2 Grok Reply"; v2 is shadow-only until both reviewers sign off.
