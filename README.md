# Perp Funding Screener

> Cross-venue perpetual funding rate screener. Auto-updated every 8 hours via GitHub Actions.

<!-- BEGIN:STAMP -->
_Last update: **2026-12-12 01:43 UTC**  ·  Venues: binance · bybit · okx · bitget  ·  Pairs scanned: **1475**_
<!-- END:STAMP -->

Funding rates reveal positioning skew long before price tells the story. When perps trade rich to spot, longs pay shorts — and that flow has a cost of carry that compounds. Cross-venue divergence tells you where positioning is most stretched and where the cheap-borrow / expensive-borrow opportunities live.

This screener pulls every USDT-margined linear perp from four major venues, annualizes the funding rate, and surfaces the extremes.

## Highest annualized funding

Longs are paying the most premium on these markets.

<!-- BEGIN:TOP_HIGH -->
| Rank | Symbol | Venue | Funding (annualized) |
|------|--------|-------|---------------------:|
| 1 | H100 | okx | +1095.00% |
| 2 | EVAA | bitget | +640.68% |
| 3 | BSP | okx | +316.00% |
| 4 | AGPU | okx | +249.42% |
| 5 | FWDI | bitget | +162.50% |
| 6 | CAT | bitget | +147.72% |
| 7 | BOT | okx | +124.22% |
| 8 | ZCSH | bitget | +114.10% |
| 9 | EWZS | okx | +112.84% |
| 10 | ETHW | bitget | +89.68% |
<!-- END:TOP_HIGH -->

## Lowest annualized funding

Shorts are paying the most premium on these markets — often a contrarian long-bias signal.

<!-- BEGIN:TOP_LOW -->
| Rank | Symbol | Venue | Funding (annualized) |
|------|--------|-------|---------------------:|
| 1 | BABY | bitget | -1065.33% |
| 2 | BABY | okx | -755.60% |
| 3 | NG | okx | -463.45% |
| 4 | STRN | okx | -437.56% |
| 5 | ANUU | bitget | -436.80% |
| 6 | IOTX | bitget | -405.48% |
| 7 | BARD | okx | -320.93% |
| 8 | CKB | bitget | -316.35% |
| 9 | ZKC | bitget | -312.51% |
| 10 | BARD | bitget | -284.48% |
<!-- END:TOP_LOW -->

## Biggest cross-venue spreads

Same symbol, different venue. Large spreads can indicate routing inefficiency, liquidity asymmetry, or a venue-specific position dislocation. Not a direct arbitrage signal — but the starting point for further analysis.

<!-- BEGIN:TOP_SPREADS -->
| Rank | Symbol | Spread | High venue | High rate | Low venue | Low rate |
|------|--------|-------:|------------|----------:|-----------|---------:|
| 1 | H100 | +1089.53% | okx | +1095.00% | bitget | +5.47% |
| 2 | BSP | +316.00% | okx | +316.00% | bitget | +0.00% |
| 3 | BABY | +309.73% | okx | -755.60% | bitget | -1065.33% |
| 4 | BWET | +251.65% | bitget | +0.00% | okx | -251.65% |
| 5 | AGPU | +249.42% | okx | +249.42% | bitget | +0.00% |
| 6 | BTW | +223.97% | bitget | +5.47% | okx | -218.49% |
| 7 | GTLB | +214.55% | bitget | +0.00% | okx | -214.55% |
| 8 | FWDI | +162.50% | bitget | +162.50% | okx | +0.00% |
| 9 | ZETA | +145.68% | bitget | -16.53% | okx | -162.21% |
| 10 | EWZS | +112.84% | okx | +112.84% | bitget | +0.00% |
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
