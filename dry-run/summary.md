# CBB model performance

| group | picks | record | win_pct | units | roi | avg_clv | beat_close_pct |
| --- | --- | --- | --- | --- | --- | --- | --- |
| All picks | 6 | 1-5-0 | 0.167 | -4.07 | -0.679 | 0.6 | 0.4 |
| Spreads A | 1 | 0-1-0 | 0.0 | -1.0 | -1.0 |  |  |
| Spreads B | 1 | 0-1-0 | 0.0 | -1.0 | -1.0 | 0.0 | 0.0 |
| Totals (paper) | 4 | 1-3-0 | 0.25 | -2.07 | -0.518 | 0.75 | 0.5 |

## Calibration (all projected games, against DraftKings closing lines)

- Games: 58
- Spread blend weight the data supports: 0.956 over 58 games (config 0.15 high-major / 0.25 other); residual SD 14.74 (config 11)
- Total blend weight the data supports: -0.703 over 58 games (config 0.20); residual SD 16.14 (config 17)
- Weights need 30+ games to show and several hundred before they should change the config.

## Own model (v2) lab

Latest walk-forward results of our own ratings vs the closing line are in data/lab/report.md (private). Judge them with the agreed drop rule in the Drive doc "CBB Own Model v2 Grok Reply"; v2 is shadow-only until both reviewers sign off.
