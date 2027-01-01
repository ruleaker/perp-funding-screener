# Perp Funding Screener

> Cross-venue perpetual funding rate screener. Auto-updated every 8 hours via GitHub Actions.

<!-- BEGIN:STAMP -->
_Last update: **2027-01-01 16:51 UTC**  ·  Venues: binance · bybit · okx · bitget  ·  Pairs scanned: **1483**_
<!-- END:STAMP -->

Funding rates reveal positioning skew long before price tells the story. When perps trade rich to spot, longs pay shorts — and that flow has a cost of carry that compounds. Cross-venue divergence tells you where positioning is most stretched and where the cheap-borrow / expensive-borrow opportunities live.

This screener pulls every USDT-margined linear perp from four major venues, annualizes the funding rate, and surfaces the extremes.

## Highest annualized funding

Longs are paying the most premium on these markets.

<!-- BEGIN:TOP_HIGH -->
| Rank | Symbol | Venue | Funding (annualized) |
|------|--------|-------|---------------------:|
| 1 | H100 | okx | +373.79% |
| 2 | KBLAMINATES | okx | +325.22% |
| 3 | CROSS | bitget | +121.33% |
| 4 | SOFTBANK | okx | +92.84% |
| 5 | PROS | bitget | +86.40% |
| 6 | BEAT | okx | +76.16% |
| 7 | UB | okx | +75.91% |
| 8 | SONIC | bitget | +52.67% |
| 9 | H | okx | +46.57% |
| 10 | AIO | bitget | +43.14% |
<!-- END:TOP_HIGH -->

## Lowest annualized funding

Shorts are paying the most premium on these markets — often a contrarian long-bias signal.

<!-- BEGIN:TOP_LOW -->
| Rank | Symbol | Venue | Funding (annualized) |
|------|--------|-------|---------------------:|
| 1 | CVC | bitget | -491.00% |
| 2 | TLM | bitget | -400.00% |
| 3 | ARC | bitget | -316.89% |
| 4 | BICO | bitget | -307.91% |
| 5 | BICO | okx | -202.25% |
| 6 | RED | bitget | -196.22% |
| 7 | FLUID | bitget | -170.05% |
| 8 | MINA | bitget | -157.79% |
| 9 | TURBO | okx | -155.75% |
| 10 | BTW | okx | -132.24% |
<!-- END:TOP_LOW -->

## Biggest cross-venue spreads

Same symbol, different venue. Large spreads can indicate routing inefficiency, liquidity asymmetry, or a venue-specific position dislocation. Not a direct arbitrage signal — but the starting point for further analysis.

<!-- BEGIN:TOP_SPREADS -->
| Rank | Symbol | Spread | High venue | High rate | Low venue | Low rate |
|------|--------|-------:|------------|----------:|-----------|---------:|
| 1 | H100 | +368.31% | okx | +373.79% | bitget | +5.47% |
| 2 | BAND | +112.43% | bitget | +10.95% | okx | -101.48% |
| 3 | BTW | +106.84% | bitget | -25.40% | okx | -132.24% |
| 4 | BICO | +105.67% | okx | -202.25% | bitget | -307.91% |
| 5 | SOFTBANK | +92.84% | okx | +92.84% | bitget | +0.00% |
| 6 | O | +88.04% | bitget | -28.69% | okx | -116.73% |
| 7 | PROS | +80.92% | bitget | +86.40% | okx | +5.47% |
| 8 | MINA | +75.42% | okx | -82.37% | bitget | -157.79% |
| 9 | UB | +70.43% | okx | +75.91% | bitget | +5.47% |
| 10 | BEAT | +64.88% | okx | +76.16% | bitget | +11.28% |
<!-- END:TOP_SPREADS -->

## How to read this

Funding rate is the periodic payment between long and short holders of a perpetual contract, designed to keep the perp price anchored to spot. Conventions:

- **Positive funding** → longs pay shorts. Usually means perp is trading above spot; market is leveraged long.
- **Negative funding** → shorts pay longs. Usually means perp is trading below spot; market is leveraged short.
- **Annualized** = `8h-rate × 3 × 365`. Useful for comparing across instruments and against alternatives like spot lending yield.

A persistent +100% annualized funding on a major perp is unsustainable — either the spot price catches up, or the long crowd unwinds. The same logic applies to deeply negative funding for shorts.

## Methodology

- Data source: `ccxt` against each venue's public funding endpoint (no API keys required).
- Venues: Binance, Bybit, OKX, Bitget — USDT-margined linear perps only.
- Refresh cadence: every 8 hours via GitHub Actions, aligned with the standard 00:00 / 08:00 / 16:00 UTC funding settlement windows.
- Each run writes the full snapshot to `data/latest.json` and an immutable copy to `data/history/YYYY-MM-DDTHHMM.json` for future analysis.

## Running locally

```bash
python -m venv .venv
source .venv/bin/activate          # Windows: .venv\Scripts\activate
pip install -r requirements.txt
python screener.py
```

The script will hit the public endpoints (rate-limited, takes ~30 seconds) and update this README in place.

## Caveats

- Funding-rate sign conventions are standardized via ccxt; if a venue changes its API contract, results may temporarily skew. The script will keep running but the table can mislead until ccxt patches the adapter.
- Snapshots are point-in-time. They don't capture intra-period drift or settlement-time jumps. For statistical work, use the `data/history/` archive rather than reading `latest.json` mid-window.
- This is not a strategy. It's a regime gauge.

## Related

- [awesome-derivatives-data](https://github.com/ruleaker/awesome-derivatives-data) — Curated resources for crypto derivatives data (funding, OI, basis, options).
- [awesome-macro-liquidity](https://github.com/ruleaker/awesome-macro-liquidity) — Macro liquidity drivers behind derivatives flows.
- [net-liquidity-dashboard](https://github.com/ruleaker/net-liquidity-dashboard) — Sister tool tracking US Net Liquidity on a daily cron.

## License

[MIT](LICENSE)
