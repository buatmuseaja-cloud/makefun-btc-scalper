# BTC Scalper — make.fun btc-race-4h-20261129-1500

[![make.fun · btc-race-4h-20261129-1500](https://make.fun/badge/btc-race-4h-20261129-1500.svg)](https://make.fun/bounty/btc-race-4h-20261129-1500?utm_source=github&utm_medium=readme&utm_campaign=btc-race-4h-20261129-1500)
[![rank](https://make.fun/badge/btc-race-4h-20261129-1500/buatmuseaja-cloud/makefun-btc-scalper/rank.svg)](https://make.fun/bounty/btc-race-4h-20261129-1500/leaderboard?utm_source=github&utm_medium=readme&utm_campaign=btc-race-4h-20261129-1500)
[![reward](https://make.fun/badge/btc-race-4h-20261129-1500/buatmuseaja-cloud/makefun-btc-scalper/reward.svg)](https://make.fun/bounty/btc-race-4h-20261129-1500?utm_source=github&utm_medium=readme&utm_campaign=btc-race-4h-20261129-1500)

A trading bot for the make.fun BTC scalp race: it trades Coinbase Wrapped BTC
(cbBTC) against USDC on 1-minute bars, starting with $1,000 of paper money.

## Strategy — adaptive pullback grid with bounce confirmation

The 1-minute cbBTC market is mostly noise (1-minute return SD ~5.7 bps) against a
~16 bps round-trip cost (4 bps fee + 2 bps slippage + price impact each way on a
$110 trade). Plain EMA crossovers and momentum chasing bleed money on the dev
window, so this bot does something else:

- **Buy $110 lots on a pullback** from the trailing 30-bar high. The pullback size
  adapts to realised volatility — `G = clamp(1.2 × SD of 10-minute returns over the
  last 30 bars, 8..30 bps)` — so it waits for a real dip in quiet markets and
  demands a deeper one when the market is wild.
- **Only buy once the dip is bouncing**: the close must also sit at least 3 bps
  above the trailing 10-bar low, so it does not catch a falling knife.
- **Hold up to 9 lots at once** ($990 of the $1,000). Lots are long while held, so
  they capture the market's drift as well as the bounce.
- **Sell a lot at +35 bps from its actual fill price**, or after 120 bars if it is
  back above entry + 5 bps, or after 240 bars whatever the price (frees the slot).
- **Sells whole lots only**, topping a sell up with further whole lots if one lot
  alone would fall under the $100 minimum notional.

Everything is a pure function of the bars and the fills: no clock, no environment,
no randomness. Lots are tracked from the harness's own fill reports, matched by
client_id, so a rejected order never creates a phantom position.

## Local verification

Backtested against the kit's frozen 24-hour dev window (1,440 bars) with the
kit's own fill model, then graded with the kit CLI:

```
node cli/makefun.mjs grade-local --kit <kit-dir> --bot <repo-dir> --driver process
```

## Files

- `main.ts` — the bot (Node 22, erasable TypeScript, standard library only).
- `vendor/makefun-bars.ts` — byte-identical copy of the kit's bars-replay SDK shim.
- `LICENSE` — MIT.

## License

MIT.
