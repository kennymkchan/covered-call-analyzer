# Covered Call Analyzer

A single-file local web app for decomposing covered-call positions into **intrinsic vs extrinsic value**
and answering the **buy-back · hold · roll** decision — built for harvesting time value on deep-ITM calls.

## Run
Just open the file. No server, no install.
```
open ~/covered-call/index.html
```

## What it does
- **Value decomposition** — intrinsic (S−K) vs extrinsic (time value) split, per-share and per-position
  (×100×contracts), with annualized return on the remaining extrinsic and a decay % vs when you wrote it.
- **Buy-back decision engine** — cost to close at the *ask*, realized option-leg P&L, share appreciation
  since you wrote the call, and net P&L for *close & keep shares* vs *hold & get assigned*. Surfaces the
  key insight: on a deep-ITM call the buy-back "loss" is the mirror of the share gain that pushed it ITM,
  so the real question is whether the remaining extrinsic is worth the locked capital + assignment risk.
- **Verdict** — BUY BACK / HOLD / ROLL, driven by the remaining extrinsic's annualized yield vs your hurdle.
- **Price what-if** — slider to see how buy-back economics move as the stock runs, plus a model-free
  **expiry P&L payoff chart** (strike, breakeven, current price marked).
- **Roll up/out** — enter a candidate strike/mark/DTE: net credit/debit, fresh extrinsic captured, and
  how much the called-away ceiling rises.

## Inputs
Underlying price, strike, contracts, option mark (+ optional ask for true buy-back cost), premium
originally collected, share cost basis, DTE, price-when-written (for accurate share-gain math), hurdle
rate, currency. Only S / K / mark / premium are required to get a verdict.

## Notes
- Buy-back cost uses the **ask** (what you actually pay), mark = (bid+ask)/2.
- The payoff chart is model-free (expiry has no time value). The slider's live readout holds today's
  extrinsic constant to estimate the *current* option price — an approximation, best for deep-ITM.
- v1 is decision-focused (pure arithmetic, no Black-Scholes). Greeks-lite (theta/delta) is the planned v2.
- Currency is labelled per position; USD and CAD are never blended.
