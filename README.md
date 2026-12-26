# Perp Funding Screener

> Cross-venue perpetual funding rate screener. Auto-updated every 8 hours via GitHub Actions.

<!-- BEGIN:STAMP -->
_Last update: **2026-12-26 20:15 UTC**  ·  Venues: binance · bybit · okx · bitget  ·  Pairs scanned: **1485**_
<!-- END:STAMP -->

Funding rates reveal positioning skew long before price tells the story. When perps trade rich to spot, longs pay shorts — and that flow has a cost of carry that compounds. Cross-venue divergence tells you where positioning is most stretched and where the cheap-borrow / expensive-borrow opportunities live.

This screener pulls every USDT-margined linear perp from four major venues, annualizes the funding rate, and surfaces the extremes.

## Highest annualized funding

Longs are paying the most premium on these markets.

<!-- BEGIN:TOP_HIGH -->
| Rank | Symbol | Venue | Funding (annualized) |
|------|--------|-------|---------------------:|
| 1 | CROSS | bitget | +186.70% |
| 2 | MPWR | okx | +102.26% |
| 3 | ARC | bitget | +73.37% |
| 4 | IRYS | bitget | +61.43% |
| 5 | BILL | okx | +58.53% |
| 6 | GRIFFAIN | bitget | +57.05% |
| 7 | INX | bitget | +54.42% |
| 8 | KUAISHOU | okx | +54.07% |
| 9 | POWER | bitget | +48.95% |
| 10 | UAI | bitget | +45.88% |
<!-- END:TOP_HIGH -->

## Lowest annualized funding

Shorts are paying the most premium on these markets — often a contrarian long-bias signal.

<!-- BEGIN:TOP_LOW -->
| Rank | Symbol | Venue | Funding (annualized) |
|------|--------|-------|---------------------:|
| 1 | DYM | bitget | -1798.10% |
| 2 | NVD | okx | -610.60% |
| 3 | ME | bitget | -551.11% |
| 4 | INIT | okx | -378.33% |
| 5 | ME | okx | -360.03% |
| 6 | O | okx | -325.92% |
| 7 | SAHARA | bitget | -308.35% |
| 8 | MOVE | bitget | -297.29% |
| 9 | MOVE | okx | -263.22% |
| 10 | RUNE | bitget | -248.35% |
<!-- END:TOP_LOW -->

## Biggest cross-venue spreads

Same symbol, different venue. Large spreads can indicate routing inefficiency, liquidity asymmetry, or a venue-specific position dislocation. Not a direct arbitrage signal — but the starting point for further analysis.

<!-- BEGIN:TOP_SPREADS -->
| Rank | Symbol | Spread | High venue | High rate | Low venue | Low rate |
|------|--------|-------:|------------|----------:|-----------|---------:|
| 1 | NVD | +610.60% | bitget | +0.00% | okx | -610.60% |
| 2 | INIT | +386.44% | bitget | +8.10% | okx | -378.33% |
| 3 | O | +244.02% | bitget | -81.91% | okx | -325.92% |
| 4 | AXIS | +201.62% | bitget | -23.32% | okx | -224.94% |
| 5 | ME | +191.08% | okx | -360.03% | bitget | -551.11% |
| 6 | SAHARA | +188.63% | okx | -119.72% | bitget | -308.35% |
| 7 | GALA | +135.16% | okx | -1.06% | bitget | -136.22% |
| 8 | CRO | +87.35% | bitget | +10.95% | okx | -76.40% |
| 9 | GRT | +86.07% | bitget | +10.95% | okx | -75.12% |
| 10 | SPCH | +79.33% | bitget | +0.00% | okx | -79.33% |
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
