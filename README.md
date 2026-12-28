# Perp Funding Screener

> Cross-venue perpetual funding rate screener. Auto-updated every 8 hours via GitHub Actions.

<!-- BEGIN:STAMP -->
_Last update: **2026-12-28 07:08 UTC**  ·  Venues: binance · bybit · okx · bitget  ·  Pairs scanned: **1485**_
<!-- END:STAMP -->

Funding rates reveal positioning skew long before price tells the story. When perps trade rich to spot, longs pay shorts — and that flow has a cost of carry that compounds. Cross-venue divergence tells you where positioning is most stretched and where the cheap-borrow / expensive-borrow opportunities live.

This screener pulls every USDT-margined linear perp from four major venues, annualizes the funding rate, and surfaces the extremes.

## Highest annualized funding

Longs are paying the most premium on these markets.

<!-- BEGIN:TOP_HIGH -->
| Rank | Symbol | Venue | Funding (annualized) |
|------|--------|-------|---------------------:|
| 1 | EWZS | okx | +710.35% |
| 2 | GIGADEVICE | bitget | +431.87% |
| 3 | KBLAMINATES | okx | +255.59% |
| 4 | GIGADEV | okx | +250.27% |
| 5 | XIAOMI | okx | +196.23% |
| 6 | GPRO | bitget | +165.45% |
| 7 | CRML | bitget | +159.21% |
| 8 | HANMI | bitget | +157.35% |
| 9 | BX | okx | +156.83% |
| 10 | SKDD | bitget | +141.25% |
<!-- END:TOP_HIGH -->

## Lowest annualized funding

Shorts are paying the most premium on these markets — often a contrarian long-bias signal.

<!-- BEGIN:TOP_LOW -->
| Rank | Symbol | Venue | Funding (annualized) |
|------|--------|-------|---------------------:|
| 1 | SAHARA | bitget | -995.68% |
| 2 | THE | bitget | -856.62% |
| 3 | BWET | okx | -734.90% |
| 4 | SAHARA | okx | -597.06% |
| 5 | H100 | okx | -532.09% |
| 6 | HOLO | bitget | -509.72% |
| 7 | FLEX | okx | -484.05% |
| 8 | INIT | okx | -355.80% |
| 9 | BTW | okx | -328.45% |
| 10 | LGELECTRONICS | bitget | -321.60% |
<!-- END:TOP_LOW -->

## Biggest cross-venue spreads

Same symbol, different venue. Large spreads can indicate routing inefficiency, liquidity asymmetry, or a venue-specific position dislocation. Not a direct arbitrage signal — but the starting point for further analysis.

<!-- BEGIN:TOP_SPREADS -->
| Rank | Symbol | Spread | High venue | High rate | Low venue | Low rate |
|------|--------|-------:|------------|----------:|-----------|---------:|
| 1 | EWZS | +792.03% | okx | +710.35% | bitget | -81.69% |
| 2 | BWET | +734.90% | bitget | +0.00% | okx | -734.90% |
| 3 | H100 | +537.57% | bitget | +5.47% | okx | -532.09% |
| 4 | CRML | +450.76% | bitget | +159.21% | okx | -291.55% |
| 5 | INIT | +412.08% | bitget | +56.28% | okx | -355.80% |
| 6 | SAHARA | +398.62% | okx | -597.06% | bitget | -995.68% |
| 7 | JD | +300.14% | bitget | +0.00% | okx | -300.14% |
| 8 | BTW | +273.48% | bitget | -54.97% | okx | -328.45% |
| 9 | GPRO | +271.63% | bitget | +165.45% | okx | -106.18% |
| 10 | MSTU | +271.44% | okx | -12.71% | bitget | -284.15% |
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
