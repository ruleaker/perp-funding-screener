# Perp Funding Screener

> Cross-venue perpetual funding rate screener. Auto-updated every 8 hours via GitHub Actions.

<!-- BEGIN:STAMP -->
_Last update: **2026-12-24 15:48 UTC**  ·  Venues: binance · bybit · okx · bitget  ·  Pairs scanned: **1485**_
<!-- END:STAMP -->

Funding rates reveal positioning skew long before price tells the story. When perps trade rich to spot, longs pay shorts — and that flow has a cost of carry that compounds. Cross-venue divergence tells you where positioning is most stretched and where the cheap-borrow / expensive-borrow opportunities live.

This screener pulls every USDT-margined linear perp from four major venues, annualizes the funding rate, and surfaces the extremes.

## Highest annualized funding

Longs are paying the most premium on these markets.

<!-- BEGIN:TOP_HIGH -->
| Rank | Symbol | Venue | Funding (annualized) |
|------|--------|-------|---------------------:|
| 1 | ILMN | okx | +326.46% |
| 2 | TRUTH | okx | +250.93% |
| 3 | ANDD | okx | +243.89% |
| 4 | ZCSH | bitget | +243.53% |
| 5 | VICR | okx | +168.67% |
| 6 | SHLD | okx | +167.57% |
| 7 | ECHO | bitget | +118.04% |
| 8 | ARC | bitget | +107.31% |
| 9 | PROS | bitget | +106.65% |
| 10 | SAMSUNG | okx | +95.68% |
<!-- END:TOP_HIGH -->

## Lowest annualized funding

Shorts are paying the most premium on these markets — often a contrarian long-bias signal.

<!-- BEGIN:TOP_LOW -->
| Rank | Symbol | Venue | Funding (annualized) |
|------|--------|-------|---------------------:|
| 1 | BABY | okx | -1095.00% |
| 2 | INIT | okx | -1095.00% |
| 3 | NVD | okx | -1095.00% |
| 4 | BTW | okx | -1095.00% |
| 5 | BABY | bitget | -1060.07% |
| 6 | GPRO | okx | -789.04% |
| 7 | BTW | bitget | -786.87% |
| 8 | TOSHI | bitget | -613.20% |
| 9 | GPRO | bitget | -608.49% |
| 10 | ANDD | bitget | -425.19% |
<!-- END:TOP_LOW -->

## Biggest cross-venue spreads

Same symbol, different venue. Large spreads can indicate routing inefficiency, liquidity asymmetry, or a venue-specific position dislocation. Not a direct arbitrage signal — but the starting point for further analysis.

<!-- BEGIN:TOP_SPREADS -->
| Rank | Symbol | Spread | High venue | High rate | Low venue | Low rate |
|------|--------|-------:|------------|----------:|-----------|---------:|
| 1 | INIT | +1129.60% | bitget | +34.60% | okx | -1095.00% |
| 2 | NVD | +759.27% | bitget | -335.73% | okx | -1095.00% |
| 3 | ANDD | +669.08% | okx | +243.89% | bitget | -425.19% |
| 4 | GTLB | +391.14% | bitget | +0.00% | okx | -391.14% |
| 5 | KORU | +387.37% | bitget | +18.18% | okx | -369.19% |
| 6 | BTW | +308.13% | bitget | -786.87% | okx | -1095.00% |
| 7 | BWET | +223.05% | bitget | +0.00% | okx | -223.05% |
| 8 | GPRO | +180.55% | bitget | -608.49% | okx | -789.04% |
| 9 | EWZS | +157.24% | bitget | +0.00% | okx | -157.24% |
| 10 | ANUU | +135.06% | bitget | -236.30% | okx | -371.36% |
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
