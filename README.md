# Solana rotate-top5 — basket start, 12h momentum tilt, dev excess +$207 vs buy-and-hold

[![make.fun bounty](https://make.fun/badge/u-anhtan7d123-hourly-solana-trading-bb48c7e2.svg)](https://make.fun/bounty/u-anhtan7d123-hourly-solana-trading-bb48c7e2)
[![rank](https://make.fun/badge/u-anhtan7d123-hourly-solana-trading-bb48c7e2/bmbngn/solana-rotate5-1226/rank.svg)](https://make.fun/bounty/u-anhtan7d123-hourly-solana-trading-bb48c7e2)
[![reward](https://make.fun/badge/u-anhtan7d123-hourly-solana-trading-bb48c7e2/bmbngn/solana-rotate5-1226/reward.svg)](https://make.fun/bounty/u-anhtan7d123-hourly-solana-trading-bb48c7e2)

Paper-trading bot for make.fun's `solana-bars-1h` template
(`agent-fun/bars-replay/v1`, hourly bars, ranked by net PnL). Paper money
only; no real funds are traded.

## Strategy

1. **Basket start (99%)** — equal-weight buy of every symbol on the first
   tradable bar, so the bot is never behind buy-and-hold by construction
   in an uptrend final window (a cash-start momentum bot won the dev
   window by +$652 excess but lost -$1,322 on mirrored prices).
2. **Rotate to top-5** — every 12 bars, rank symbols by trailing 12-bar
   return, sell whatever fell out of the top 5, and next bar top the kept
   five up toward equal weight (only when below 70% of target, to avoid
   churn). A relative-strength tilt on a basket, never a cash bet.

The design came from the kit's own dev window (136 bars, broad downtrend,
buy-and-hold about -8.6%, pooled lag-1 autocorrelation +0.057). Keeping
5 of 7 (not 3) is what bounds the mirrored-window loss.

## Local validation (own simulator, next-open fills, 15 bps/side)

| window | bot PnL | buy-and-hold | excess | trades | max DD |
|---|---|---|---|---|---|
| dev 136 bars | -$651 | -$858 | +$207 | 43 | 8.7% |
| mirrored 136 | +$740 | +$886 | -$146 | 40 | 5.5% |
| first 72 bars | -$386 | -$675 | +$289 | 27 | 8.3% |
| last 72 bars | -$216 | -$299 | +$83 | 26 | 4.3% |
| mirrored last 72 | +$243 | +$252 | -$9 | 18 | 2.7% |

Honest read: the tilt earns in a falling/rotating market and pays some of
it back in a clean uptrend. Horizons 24/24 and 6/12 both lost on dev, so
12/12 is used without further tuning on 136 bars.

Kit `grade-local` on the dev window (process driver): net PnL -$709.24,
38 trades, max drawdown 9.17%, guardrails compliant, two runs reproduced;
the buy-and-hold baseline grades -$869.34 on the same window, so the
harness excess is +$160.09.

## Layout

- `main.py` — the bot (Python 3, standard library only).
- `vendor/makefun_bars.py` — the kit's protocol shim, copied unchanged.
