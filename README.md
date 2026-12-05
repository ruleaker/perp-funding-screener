# Perp Funding Screener

> Cross-venue perpetual funding rate screener. Auto-updated every 8 hours via GitHub Actions.

<!-- BEGIN:STAMP -->
_Last update: **2026-12-05 08:11 UTC**  ·  Venues: binance · bybit · okx · bitget  ·  Pairs scanned: **1458**_
<!-- END:STAMP -->

Funding rates reveal positioning skew long before price tells the story. When perps trade rich to spot, longs pay shorts — and that flow has a cost of carry that compounds. Cross-venue divergence tells you where positioning is most stretched and where the cheap-borrow / expensive-borrow opportunities live.

This screener pulls every USDT-margined linear perp from four major venues, annualizes the funding rate, and surfaces the extremes.

## Highest annualized funding

Longs are paying the most premium on these markets.

<!-- BEGIN:TOP_HIGH -->
| Rank | Symbol | Venue | Funding (annualized) |
|------|--------|-------|---------------------:|
| 1 | H100 | okx | +1095.00% |
| 2 | SOFTBANK | bitget | +228.75% |
| 3 | SNXX | okx | +135.76% |
| 4 | SNXX | bitget | +125.71% |
| 5 | SOXL | bitget | +115.41% |
| 6 | KIOXIA | okx | +90.53% |
| 7 | CSOPSK2LHKD | bitget | +82.45% |
| 8 | SKUU | bitget | +82.23% |
| 9 | KORU | okx | +79.46% |
| 10 | AAOI | okx | +78.63% |
<!-- END:TOP_HIGH -->

## Lowest annualized funding

Shorts are paying the most premium on these markets — often a contrarian long-bias signal.

<!-- BEGIN:TOP_LOW -->
| Rank | Symbol | Venue | Funding (annualized) |
|------|--------|-------|---------------------:|
| 1 | MEME | okx | -932.26% |
| 2 | VANA | okx | -545.53% |
| 3 | MEME | bitget | -469.21% |
| 4 | VANA | bitget | -468.55% |
| 5 | EUL | bitget | -374.38% |
| 6 | BIGTIME | bitget | -197.87% |
| 7 | BIGTIME | okx | -193.31% |
| 8 | KII | okx | -167.63% |
| 9 | RUNE | bitget | -162.83% |
| 10 | CKB | bitget | -152.20% |
<!-- END:TOP_LOW -->

## Biggest cross-venue spreads

Same symbol, different venue. Large spreads can indicate routing inefficiency, liquidity asymmetry, or a venue-specific position dislocation. Not a direct arbitrage signal — but the starting point for further analysis.

<!-- BEGIN:TOP_SPREADS -->
| Rank | Symbol | Spread | High venue | High rate | Low venue | Low rate |
|------|--------|-------:|------------|----------:|-----------|---------:|
| 1 | H100 | +1089.53% | okx | +1095.00% | bitget | +5.47% |
| 2 | MEME | +463.05% | bitget | -469.21% | okx | -932.26% |
| 3 | SOFTBANK | +157.44% | bitget | +228.75% | okx | +71.31% |
| 4 | KIOXIA | +90.53% | okx | +90.53% | bitget | +0.00% |
| 5 | AAOI | +78.63% | okx | +78.63% | bitget | +0.00% |
| 6 | VANA | +76.98% | bitget | -468.55% | okx | -545.53% |
| 7 | RAY | +73.18% | bitget | -34.93% | okx | -108.11% |
| 8 | POPCAT | +71.41% | bitget | +5.47% | okx | -65.93% |
| 9 | SOXS | +61.73% | okx | -1.34% | bitget | -63.07% |
| 10 | SKDD | +60.94% | okx | -17.24% | bitget | -78.18% |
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
