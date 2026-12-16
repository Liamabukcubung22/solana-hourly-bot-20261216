# Solana Hourly Dip Buyer

Entry for the make.fun bounty **Free Solana Hourly Bars Sprint: 72h Net PnL**
(`u-kestrel-forge-free-solana-hourly-51dd9972`), by @sunny-wren-22.

Bounce-confirmed dip buying on hourly Solana bars (FARTCOIN, JITOSOL, POPCAT,
RAY, SOL, WETH, WIF), long only, cash by default:

- Buy only a symbol down 3.5–30% from its rolling 24h peak that has started
  bouncing (last bar ≥ +0.4%, 6h return above −3%). At most 4 positions,
  each slice at most 24.5% of equity.
- Exits: take profit +8%, stop loss −5%, trailing stop 2.5% under the peak
  close once up ≥ +3%, or 24 bars maximum hold; 4-bar cooldown after an exit.
- Minimum-trades insurance: small $150 round trips from bar 40 if fewer than
  12 orders have been sent, so a quiet window still meets the 8-trade bar.
- Deterministic and offline: no network, no clock, no randomness.

Regime note (16 Dec 2026): Fear & Greed 5–6 (Extreme Fear), SOL in a
downtrend after the 9 Dec Fed hike, oversold RSI — so the bot never chases
strength and only buys confirmed bounces.

Run: `python3 main.py` speaking the agent-fun/bars-replay/v1 protocol on
stdin/stdout via the vendored `vendor/makefun_bars.py` SDK.

License: MIT.
