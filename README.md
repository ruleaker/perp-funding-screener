# Perp Funding Screener

> Cross-venue perpetual funding rate screener. Auto-updated every 8 hours via GitHub Actions.

<!-- BEGIN:STAMP -->
_Last update: **2026-12-18 20:40 UTC**  ·  Venues: binance · bybit · okx · bitget  ·  Pairs scanned: **1478**_
<!-- END:STAMP -->

Funding rates reveal positioning skew long before price tells the story. When perps trade rich to spot, longs pay shorts — and that flow has a cost of carry that compounds. Cross-venue divergence tells you where positioning is most stretched and where the cheap-borrow / expensive-borrow opportunities live.

This screener pulls every USDT-margined linear perp from four major venues, annualizes the funding rate, and surfaces the extremes.

## Highest annualized funding

Longs are paying the most premium on these markets.

<!-- BEGIN:TOP_HIGH -->
| Rank | Symbol | Venue | Funding (annualized) |
|------|--------|-------|---------------------:|
| 1 | H100 | okx | +453.71% |
| 2 | GRIFFAIN | bitget | +237.62% |
| 3 | EVAA | bitget | +193.81% |
| 4 | SATS | okx | +173.46% |
| 5 | JELLYJELLY | okx | +154.59% |
| 6 | BNC | bitget | +114.54% |
| 7 | TRIA | okx | +100.26% |
| 8 | NKE | okx | +96.81% |
| 9 | XVG | bitget | +93.18% |
| 10 | PIEVERSE | bitget | +92.86% |
<!-- END:TOP_HIGH -->

## Lowest annualized funding

Shorts are paying the most premium on these markets — often a contrarian long-bias signal.

<!-- BEGIN:TOP_LOW -->
| Rank | Symbol | Venue | Funding (annualized) |
|------|--------|-------|---------------------:|
| 1 | O | bitget | -1404.56% |
| 2 | O | okx | -875.10% |
| 3 | STRN | okx | -546.54% |
| 4 | EGLD | bitget | -538.63% |
| 5 | BTW | okx | -388.38% |
| 6 | NOT | okx | -204.11% |
| 7 | ANUU | okx | -188.82% |
| 8 | EGLD | okx | -179.57% |
| 9 | NOT | bitget | -163.59% |
| 10 | BARD | okx | -148.49% |
<!-- END:TOP_LOW -->

## Biggest cross-venue spreads

Same symbol, different venue. Large spreads can indicate routing inefficiency, liquidity asymmetry, or a venue-specific position dislocation. Not a direct arbitrage signal — but the starting point for further analysis.

<!-- BEGIN:TOP_SPREADS -->
| Rank | Symbol | Spread | High venue | High rate | Low venue | Low rate |
|------|--------|-------:|------------|----------:|-----------|---------:|
| 1 | O | +529.45% | okx | -875.10% | bitget | -1404.56% |
| 2 | H100 | +448.24% | okx | +453.71% | bitget | +5.47% |
| 3 | EGLD | +359.06% | okx | -179.57% | bitget | -538.63% |
| 4 | BTW | +291.14% | bitget | -97.24% | okx | -388.38% |
| 5 | ANUU | +97.82% | bitget | -90.99% | okx | -188.82% |
| 6 | BARD | +97.02% | bitget | -51.46% | okx | -148.49% |
| 7 | NKE | +95.93% | okx | +96.81% | bitget | +0.88% |
| 8 | TRIA | +94.79% | okx | +100.26% | bitget | +5.47% |
| 9 | QNT | +90.72% | bitget | +10.95% | okx | -79.77% |
| 10 | FLOKI | +84.44% | bitget | -0.77% | okx | -85.20% |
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
