# CBB model performance

| group | picks | record | win_pct | units | roi | avg_clv | beat_close_pct |
| --- | --- | --- | --- | --- | --- | --- | --- |
| All picks | 11 | 4-7-0 | 0.364 | -3.27 | -0.297 | 0.1 | 0.3 |
| Spreads A | 1 | 0-1-0 | 0.0 | -1.0 | -1.0 |  |  |
| Spreads B | 5 | 3-2-0 | 0.6 | 0.81 | 0.161 | -0.4 | 0.2 |
| Totals (paper) | 5 | 1-4-0 | 0.2 | -3.07 | -0.615 | 0.6 | 0.4 |

## Calibration (all projected games, against DraftKings closing lines)

- Games: 93
- Spread blend weight the data supports: 0.57 over 93 games (config 0.15 high-major / 0.25 other); residual SD 14.41 (config 11)
- Total blend weight the data supports: -0.653 over 93 games (config 0.20); residual SD 17.14 (config 17)
- Weights need 30+ games to show and several hundred before they should change the config.

## Own model (v2) lab

Latest walk-forward results of our own ratings vs the closing line are in data/lab/report.md (private). Judge them with the agreed drop rule in the Drive doc "CBB Own Model v2 Grok Reply"; v2 is shadow-only until both reviewers sign off.
