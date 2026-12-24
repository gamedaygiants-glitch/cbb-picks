# CBB model performance

| group | picks | record | win_pct | units | roi | avg_clv | beat_close_pct |
| --- | --- | --- | --- | --- | --- | --- | --- |
| All picks | 24 | 10-14-0 | 0.417 | -4.76 | -0.198 | 0.23 | 0.273 |
| Spreads A | 1 | 0-1-0 | 0.0 | -1.0 | -1.0 |  |  |
| Spreads B | 13 | 7-6-0 | 0.538 | 0.51 | 0.04 | -0.23 | 0.154 |
| Totals (paper) | 10 | 3-7-0 | 0.3 | -4.27 | -0.427 | 0.89 | 0.444 |

## Calibration (all projected games, against DraftKings closing lines)

- Games: 219
- Spread blend weight the data supports: 0.291 over 219 games (config 0.15 high-major / 0.25 other); residual SD 12.29 (config 11)
- Total blend weight the data supports: -0.297 over 219 games (config 0.20); residual SD 16.43 (config 17)
- Weights need 30+ games to show and several hundred before they should change the config.

## Own model (v2) lab

Latest walk-forward results of our own ratings vs the closing line are in data/lab/report.md (private). Judge them with the agreed drop rule in the Drive doc "CBB Own Model v2 Grok Reply"; v2 is shadow-only until both reviewers sign off.
