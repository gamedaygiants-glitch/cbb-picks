# CBB model performance

| group | picks | record | win_pct | units | roi | avg_clv | beat_close_pct |
| --- | --- | --- | --- | --- | --- | --- | --- |
| All picks | 22 | 8-14-0 | 0.364 | -6.58 | -0.299 | 0.19 | 0.238 |
| Spreads A | 1 | 0-1-0 | 0.0 | -1.0 | -1.0 |  |  |
| Spreads B | 12 | 6-6-0 | 0.5 | -0.39 | -0.032 | -0.33 | 0.083 |
| Totals (paper) | 9 | 2-7-0 | 0.222 | -5.19 | -0.577 | 0.89 | 0.444 |

## Calibration (all projected games, against DraftKings closing lines)

- Games: 214
- Spread blend weight the data supports: 0.271 over 214 games (config 0.15 high-major / 0.25 other); residual SD 12.35 (config 11)
- Total blend weight the data supports: -0.303 over 214 games (config 0.20); residual SD 16.49 (config 17)
- Weights need 30+ games to show and several hundred before they should change the config.

## Own model (v2) lab

Latest walk-forward results of our own ratings vs the closing line are in data/lab/report.md (private). Judge them with the agreed drop rule in the Drive doc "CBB Own Model v2 Grok Reply"; v2 is shadow-only until both reviewers sign off.
