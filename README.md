# Perp Funding Screener

> Cross-venue perpetual funding rate screener. Auto-updated every 8 hours via GitHub Actions.

<!-- BEGIN:STAMP -->
_Last update: **2026-12-30 16:20 UTC**  ·  Venues: binance · bybit · okx · bitget  ·  Pairs scanned: **1483**_
<!-- END:STAMP -->

Funding rates reveal positioning skew long before price tells the story. When perps trade rich to spot, longs pay shorts — and that flow has a cost of carry that compounds. Cross-venue divergence tells you where positioning is most stretched and where the cheap-borrow / expensive-borrow opportunities live.

This screener pulls every USDT-margined linear perp from four major venues, annualizes the funding rate, and surfaces the extremes.

## Highest annualized funding

Longs are paying the most premium on these markets.

<!-- BEGIN:TOP_HIGH -->
| Rank | Symbol | Venue | Funding (annualized) |
|------|--------|-------|---------------------:|
| 1 | USDESTOCK | bitget | +444.35% |
| 2 | ZCSH | bitget | +428.04% |
| 3 | CROSS | bitget | +247.80% |
| 4 | DNA | okx | +132.37% |
| 5 | THE | bitget | +107.53% |
| 6 | BNC | bitget | +105.67% |
| 7 | UAI | bitget | +99.64% |
| 8 | PIEVERSE | okx | +95.69% |
| 9 | TRUTH | okx | +83.90% |
| 10 | UVXY | okx | +74.69% |
<!-- END:TOP_HIGH -->

## Lowest annualized funding

Shorts are paying the most premium on these markets — often a contrarian long-bias signal.

<!-- BEGIN:TOP_LOW -->
| Rank | Symbol | Venue | Funding (annualized) |
|------|--------|-------|---------------------:|
| 1 | RED | bitget | -938.96% |
| 2 | BWET | okx | -630.88% |
| 3 | H100 | okx | -443.16% |
| 4 | ANDD | bitget | -432.96% |
| 5 | COW | bitget | -343.39% |
| 6 | CYPH | okx | -319.93% |
| 7 | CYPH | bitget | -234.33% |
| 8 | CETUS | bitget | -231.92% |
| 9 | TAO | okx | -198.53% |
| 10 | ARKM | okx | -177.59% |
<!-- END:TOP_LOW -->

## Biggest cross-venue spreads

Same symbol, different venue. Large spreads can indicate routing inefficiency, liquidity asymmetry, or a venue-specific position dislocation. Not a direct arbitrage signal — but the starting point for further analysis.

<!-- BEGIN:TOP_SPREADS -->
| Rank | Symbol | Spread | High venue | High rate | Low venue | Low rate |
|------|--------|-------:|------------|----------:|-----------|---------:|
| 1 | BWET | +692.97% | bitget | +62.09% | okx | -630.88% |
| 2 | H100 | +448.64% | bitget | +5.47% | okx | -443.16% |
| 3 | ANDD | +445.34% | okx | +12.38% | bitget | -432.96% |
| 4 | TAO | +192.73% | bitget | -5.80% | okx | -198.53% |
| 5 | JD | +119.84% | bitget | +0.00% | okx | -119.84% |
| 6 | OKTA | +118.17% | bitget | -5.47% | okx | -123.65% |
| 7 | SSPC | +117.32% | bitget | +0.00% | okx | -117.32% |
| 8 | BSP | +95.43% | bitget | +0.00% | okx | -95.43% |
| 9 | MANA | +93.66% | bitget | -3.29% | okx | -96.94% |
| 10 | CYPH | +85.60% | bitget | -234.33% | okx | -319.93% |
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
