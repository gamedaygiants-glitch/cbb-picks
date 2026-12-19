# CBB Picks

Public pick log for a Division I men's college basketball model (spreads and totals).
Every pick is committed here before tipoff, so the commit time proves when it was made.

## Files

- `dry-run/today.csv`: today's picks
- `dry-run/YYYY-MM-DD.csv`: picks by day
- `dry-run/log.csv`: every pick so far

## Columns

| Column | Meaning |
| --- | --- |
| date | Game date (Eastern) |
| tip_utc | Scheduled tipoff (UTC) |
| matchup | Away at Home, or "vs" for a neutral site |
| market | spread or total |
| pick | Side and line, e.g. "Alabama A&M +13.5" |
| line, price | The DraftKings line and price when the pick was flagged |
| tier | A or B on spreads; "paper" for totals (tracked, not bet) |
| news_check | "required" when the pick is far from the market and needs an injury and lineup Clear before it counts |
| book | Where the line came from (DraftKings via ESPN) |
| flagged_at_utc | When the pick was flagged |
| model | Model version |

## Status

Dry run, starting December 19, 2026. The model has not been backtested yet, so these
picks are tracked for closing-line value, not recommended as bets. Results and
closing-line value will be added as games finish.
