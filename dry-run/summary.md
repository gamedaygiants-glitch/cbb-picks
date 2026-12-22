# CBB model performance

| group | picks | record | win_pct | units | roi | avg_clv | beat_close_pct |
| --- | --- | --- | --- | --- | --- | --- | --- |
| All picks | 17 | 5-12-0 | 0.294 | -7.3 | -0.43 | 0.19 | 0.25 |
| Spreads A | 1 | 0-1-0 | 0.0 | -1.0 | -1.0 |  |  |
| Spreads B | 9 | 4-5-0 | 0.444 | -1.23 | -0.137 | -0.44 | 0.111 |
| Totals (paper) | 7 | 1-6-0 | 0.143 | -5.07 | -0.725 | 1.0 | 0.429 |

## Calibration (all projected games, against DraftKings closing lines)

- Games: 139
- Spread blend weight the data supports: 0.292 over 139 games (config 0.15 high-major / 0.25 other); residual SD 13.38 (config 11)
- Total blend weight the data supports: -0.457 over 139 games (config 0.20); residual SD 16.69 (config 17)
- Weights need 30+ games to show and several hundred before they should change the config.

## Own model (v2) lab

Latest walk-forward results of our own ratings vs the closing line are in data/lab/report.md (private). Judge them with the agreed drop rule in the Drive doc "CBB Own Model v2 Grok Reply"; v2 is shadow-only until both reviewers sign off.
