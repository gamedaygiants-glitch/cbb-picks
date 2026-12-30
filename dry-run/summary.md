# CBB model performance

| group | picks | record | win_pct | units | roi | avg_clv | beat_close_pct |
| --- | --- | --- | --- | --- | --- | --- | --- |
| All picks | 32 | 12-20-0 | 0.375 | -8.87 | -0.277 | 0.13 | 0.2 |
| Spreads A | 1 | 0-1-0 | 0.0 | -1.0 | -1.0 |  |  |
| Spreads B | 17 | 7-10-0 | 0.412 | -3.49 | -0.205 | -0.18 | 0.118 |
| Totals (paper) | 14 | 5-9-0 | 0.357 | -4.39 | -0.313 | 0.54 | 0.308 |

## Calibration (all projected games, against DraftKings closing lines)

- Games: 285
- Spread blend weight the data supports: 0.22 over 285 games (config 0.15 high-major / 0.25 other); residual SD 12.33 (config 11)
- Total blend weight the data supports: -0.517 over 285 games (config 0.20); residual SD 16.42 (config 17)
- Weights need 30+ games to show and several hundred before they should change the config.

## Own model (v2) lab

Latest walk-forward results of our own ratings vs the closing line are in data/lab/report.md (private). Judge them with the agreed drop rule in the Drive doc "CBB Own Model v2 Grok Reply"; v2 is shadow-only until both reviewers sign off.
