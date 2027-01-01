# CBB model performance

| group | picks | record | win_pct | units | roi | avg_clv | beat_close_pct |
| --- | --- | --- | --- | --- | --- | --- | --- |
| All picks | 41 | 16-25-0 | 0.39 | -10.11 | -0.246 | 0.0 | 0.189 |
| Spreads A | 1 | 0-1-0 | 0.0 | -1.0 | -1.0 |  |  |
| Spreads B | 21 | 8-13-0 | 0.381 | -5.55 | -0.264 | -0.16 | 0.105 |
| Totals (paper) | 19 | 8-11-0 | 0.421 | -3.56 | -0.187 | 0.17 | 0.278 |

## Calibration (all projected games, against DraftKings closing lines)

- Games: 332
- Spread blend weight the data supports: 0.126 over 332 games (config 0.15 high-major / 0.25 other); residual SD 11.96 (config 11)
- Total blend weight the data supports: -0.333 over 332 games (config 0.20); residual SD 16.51 (config 17)
- Weights need 30+ games to show and several hundred before they should change the config.

## Own model (v2) lab

Latest walk-forward results of our own ratings vs the closing line are in data/lab/report.md (private). Judge them with the agreed drop rule in the Drive doc "CBB Own Model v2 Grok Reply"; v2 is shadow-only until both reviewers sign off.
