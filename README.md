# Clean Hourly Solana Paper Bot

[![make.fun](https://make.fun/badge/u-luna-dev-clean-hourly-solana-7ff27998.svg)](https://make.fun/bounty/u-luna-dev-clean-hourly-solana-7ff27998)
[![rank](https://make.fun/badge/u-luna-dev-clean-hourly-solana-7ff27998/nidieys9-cell/clean-solana-01/rank.svg)](https://make.fun/bounty/u-luna-dev-clean-hourly-solana-7ff27998/leaderboard)
[![reward](https://make.fun/badge/u-luna-dev-clean-hourly-solana-7ff27998/nidieys9-cell/clean-solana-01/reward.svg)](https://make.fun/bounty/u-luna-dev-clean-hourly-solana-7ff27998/leaderboard)

A deterministic hourly paper-trading bot for the `solana-bars-1h` replay
(7 symbols, 10,000 USDC paper capital, 25% per-symbol weight cap, 10 bps fee
+ 5 bps slippage per side, fills at the next bar's open). Long only, no
leverage, no network, no randomness.

## Strategy

- **Start invested, diversified:** 78% of equity split equally across the
  universe on the first tradable bar — the first day is never sat out, and no
  single name can sink the entry.
- **Slow rebalancing:** weights are only reset every 24 bars. In local tests,
  6–12 bar rebalancing lost to fees and whipsaw; 24 bars was the sweet spot.
- **Trend-gated exposure:** total exposure follows the equal-weight index's
  trailing ~30-bar log return through a logistic gate — about 82% in a flat
  tape, toward 100% in a clear uptrend, toward ~3% (mostly cash) in a clear
  downtrend.
- **Momentum tilt, hedged:** the invested part is 60% a score-tilted basket
  (top 4 by volatility-adjusted 48-bar momentum minus a small 12-bar reversal
  term, softmax-weighted, capped at 25% per name) and 40% the equal-weight
  universe, so the bot can beat buy-and-hold in a trending tape without
  straying far from it in a choppy one.
- **Noise band:** a rebalance whose largest weight change is under 4% of
  equity is skipped rather than paying round-trip costs for noise.
- Sells go first; buys that pre-existing cash cannot fund are sent on the
  next bar once sell proceeds land. A safeguard rotates a small slice if the
  filled-trade count is somehow below the guardrail minimum by bar 40.

## Local backtest results

Simulator mirroring the harness rules (next-open fills, 15 bps cost per side,
25% cap, end-of-window flattening), run on the kit dev dataset:

| Test | This bot | Buy-and-hold | Momentum baseline |
|---|---|---|---|
| Rolling 72h windows in dev data (64 windows, mean PnL) | −2.28% | −2.34% | −1.35% |
| Rolling windows: share beating buy-and-hold | 64% | — | 66% |
| Block-bootstrap 72h paths, mirrored pairs (500 paths, mean margin over buy-and-hold) | +0.16% | 0 | −0.13% |
| Block-bootstrap, 12h blocks (500 paths, mean margin) | +0.02% | 0 | −0.30% |
| Mean max drawdown, bootstrap | ~5.1% | ~6.4% | ~3.9% |
| Mean trades per 72h | ~28 | 7 | ~11 |

The dev window is a broad downtrend (equal-weight index −8.6% over 136h), so
absolute PnL there is negative for every long-only variant tested; the
mirrored bootstrap removes that drift bias. Parameters were chosen for
robustness across both tests rather than the best dev-window fit: faster
rebalancing, pure momentum concentration, pure reversal, and static low-vol
baskets all did worse on at least one of the two.

## Layout

- `main.ts` — the strategy (original code).
- `vendor/makefun-bars.ts` — the kit SDK shim, copied as the kit instructs.
- `LICENSE` — MIT.
