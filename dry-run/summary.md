# CBB model performance

| group | picks | record | win_pct | units | roi | avg_clv | beat_close_pct |
| --- | --- | --- | --- | --- | --- | --- | --- |
| All picks | 38 | 16-22-0 | 0.421 | -7.11 | -0.187 | 0.03 | 0.2 |
| Spreads A | 1 | 0-1-0 | 0.0 | -1.0 | -1.0 |  |  |
| Spreads B | 20 | 8-12-0 | 0.4 | -4.55 | -0.228 | -0.16 | 0.105 |
| Totals (paper) | 17 | 8-9-0 | 0.471 | -1.56 | -0.091 | 0.25 | 0.312 |

## Calibration (all projected games, against DraftKings closing lines)

- Games: 316
- Spread blend weight the data supports: 0.176 over 316 games (config 0.15 high-major / 0.25 other); residual SD 12.15 (config 11)
- Total blend weight the data supports: -0.309 over 316 games (config 0.20); residual SD 16.34 (config 17)
- Weights need 30+ games to show and several hundred before they should change the config.

## Own model (v2) lab

Latest walk-forward results of our own ratings vs the closing line are in data/lab/report.md (private). Judge them with the agreed drop rule in the Drive doc "CBB Own Model v2 Grok Reply"; v2 is shadow-only until both reviewers sign off.
