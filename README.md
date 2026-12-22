# Perp Funding Screener

> Cross-venue perpetual funding rate screener. Auto-updated every 8 hours via GitHub Actions.

<!-- BEGIN:STAMP -->
_Last update: **2026-12-22 06:54 UTC**  ·  Venues: binance · bybit · okx · bitget  ·  Pairs scanned: **1480**_
<!-- END:STAMP -->

Funding rates reveal positioning skew long before price tells the story. When perps trade rich to spot, longs pay shorts — and that flow has a cost of carry that compounds. Cross-venue divergence tells you where positioning is most stretched and where the cheap-borrow / expensive-borrow opportunities live.

This screener pulls every USDT-margined linear perp from four major venues, annualizes the funding rate, and surfaces the extremes.

## Highest annualized funding

Longs are paying the most premium on these markets.

<!-- BEGIN:TOP_HIGH -->
| Rank | Symbol | Venue | Funding (annualized) |
|------|--------|-------|---------------------:|
| 1 | H100 | okx | +764.28% |
| 2 | NVD | bitget | +264.99% |
| 3 | URNM | okx | +264.91% |
| 4 | FLY | okx | +258.93% |
| 5 | CROSS | bitget | +257.87% |
| 6 | ANDD | okx | +206.89% |
| 7 | SKDD | bitget | +193.92% |
| 8 | SHLD | okx | +145.40% |
| 9 | DAMD | bitget | +142.68% |
| 10 | ZHONGJI | okx | +139.86% |
<!-- END:TOP_HIGH -->

## Lowest annualized funding

Shorts are paying the most premium on these markets — often a contrarian long-bias signal.

<!-- BEGIN:TOP_LOW -->
| Rank | Symbol | Venue | Funding (annualized) |
|------|--------|-------|---------------------:|
| 1 | INIT | bitget | -1442.44% |
| 2 | INIT | okx | -1095.00% |
| 3 | O | okx | -838.70% |
| 4 | BTW | okx | -420.24% |
| 5 | BLEND | okx | -354.87% |
| 6 | STRN | okx | -347.83% |
| 7 | EDEN | okx | -334.15% |
| 8 | BOT | okx | -284.98% |
| 9 | ANUU | okx | -280.02% |
| 10 | EWZS | okx | -257.41% |
<!-- END:TOP_LOW -->

## Biggest cross-venue spreads

Same symbol, different venue. Large spreads can indicate routing inefficiency, liquidity asymmetry, or a venue-specific position dislocation. Not a direct arbitrage signal — but the starting point for further analysis.

<!-- BEGIN:TOP_SPREADS -->
| Rank | Symbol | Spread | High venue | High rate | Low venue | Low rate |
|------|--------|-------:|------------|----------:|-----------|---------:|
| 1 | H100 | +758.81% | okx | +764.28% | bitget | +5.47% |
| 2 | O | +649.37% | bitget | -189.33% | okx | -838.70% |
| 3 | NVD | +390.07% | bitget | +264.99% | okx | -125.08% |
| 4 | INIT | +347.44% | okx | -1095.00% | bitget | -1442.44% |
| 5 | BTW | +316.98% | bitget | -103.26% | okx | -420.24% |
| 6 | SKDD | +278.43% | bitget | +193.92% | okx | -84.51% |
| 7 | URNM | +264.91% | okx | +264.91% | bitget | +0.00% |
| 8 | FLY | +258.93% | okx | +258.93% | bitget | +0.00% |
| 9 | EWZS | +257.41% | bitget | +0.00% | okx | -257.41% |
| 10 | ANUU | +253.19% | bitget | -26.83% | okx | -280.02% |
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
