# Perp Funding Screener

> Cross-venue perpetual funding rate screener. Auto-updated every 8 hours via GitHub Actions.

<!-- BEGIN:STAMP -->
_Last update: **2026-12-25 15:53 UTC**  ·  Venues: binance · bybit · okx · bitget  ·  Pairs scanned: **1485**_
<!-- END:STAMP -->

Funding rates reveal positioning skew long before price tells the story. When perps trade rich to spot, longs pay shorts — and that flow has a cost of carry that compounds. Cross-venue divergence tells you where positioning is most stretched and where the cheap-borrow / expensive-borrow opportunities live.

This screener pulls every USDT-margined linear perp from four major venues, annualizes the funding rate, and surfaces the extremes.

## Highest annualized funding

Longs are paying the most premium on these markets.

<!-- BEGIN:TOP_HIGH -->
| Rank | Symbol | Venue | Funding (annualized) |
|------|--------|-------|---------------------:|
| 1 | ARC | bitget | +146.95% |
| 2 | CROSS | bitget | +114.43% |
| 3 | TRUTH | okx | +114.15% |
| 4 | ALCH | bitget | +108.84% |
| 5 | INIT | bitget | +94.06% |
| 6 | FOLKS | bitget | +82.23% |
| 7 | PONS | bitget | +66.36% |
| 8 | POWER | bitget | +63.51% |
| 9 | KGEN | okx | +57.75% |
| 10 | CT | okx | +54.86% |
<!-- END:TOP_HIGH -->

## Lowest annualized funding

Shorts are paying the most premium on these markets — often a contrarian long-bias signal.

<!-- BEGIN:TOP_LOW -->
| Rank | Symbol | Venue | Funding (annualized) |
|------|--------|-------|---------------------:|
| 1 | POWR | bitget | -675.83% |
| 2 | SUPER | bitget | -421.36% |
| 3 | O | okx | -352.89% |
| 4 | INIT | okx | -255.27% |
| 5 | CONL | bitget | -232.36% |
| 6 | MSTU | bitget | -230.39% |
| 7 | COIN | bitget | -201.59% |
| 8 | COIN | okx | -177.36% |
| 9 | GALA | okx | -150.02% |
| 10 | MSTU | okx | -145.09% |
<!-- END:TOP_LOW -->

## Biggest cross-venue spreads

Same symbol, different venue. Large spreads can indicate routing inefficiency, liquidity asymmetry, or a venue-specific position dislocation. Not a direct arbitrage signal — but the starting point for further analysis.

<!-- BEGIN:TOP_SPREADS -->
| Rank | Symbol | Spread | High venue | High rate | Low venue | Low rate |
|------|--------|-------:|------------|----------:|-----------|---------:|
| 1 | INIT | +349.33% | bitget | +94.06% | okx | -255.27% |
| 2 | O | +283.03% | bitget | -69.86% | okx | -352.89% |
| 3 | BARD | +107.99% | bitget | -24.42% | okx | -132.40% |
| 4 | MSTU | +85.30% | okx | -145.09% | bitget | -230.39% |
| 5 | NVD | +81.76% | bitget | +29.67% | okx | -52.09% |
| 6 | GALA | +80.27% | bitget | -69.75% | okx | -150.02% |
| 7 | BMNR | +70.52% | okx | +0.00% | bitget | -70.52% |
| 8 | SPCH | +61.42% | bitget | +0.00% | okx | -61.42% |
| 9 | CRML | +60.96% | bitget | +0.00% | okx | -60.96% |
| 10 | PONS | +60.88% | bitget | +66.36% | okx | +5.47% |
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
