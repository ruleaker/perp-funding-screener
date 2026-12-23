# Perp Funding Screener

> Cross-venue perpetual funding rate screener. Auto-updated every 8 hours via GitHub Actions.

<!-- BEGIN:STAMP -->
_Last update: **2026-12-23 06:21 UTC**  ·  Venues: binance · bybit · okx · bitget  ·  Pairs scanned: **1480**_
<!-- END:STAMP -->

Funding rates reveal positioning skew long before price tells the story. When perps trade rich to spot, longs pay shorts — and that flow has a cost of carry that compounds. Cross-venue divergence tells you where positioning is most stretched and where the cheap-borrow / expensive-borrow opportunities live.

This screener pulls every USDT-margined linear perp from four major venues, annualizes the funding rate, and surfaces the extremes.

## Highest annualized funding

Longs are paying the most premium on these markets.

<!-- BEGIN:TOP_HIGH -->
| Rank | Symbol | Venue | Funding (annualized) |
|------|--------|-------|---------------------:|
| 1 | H100 | okx | +912.14% |
| 2 | SHLD | okx | +231.11% |
| 3 | DKNG | okx | +228.95% |
| 4 | TWST | okx | +160.89% |
| 5 | TRIA | okx | +151.48% |
| 6 | ZHONGJI | bitget | +150.67% |
| 7 | ZHONGJI | okx | +145.54% |
| 8 | SKDD | bitget | +132.28% |
| 9 | PROM | bitget | +108.73% |
| 10 | NIO | okx | +104.07% |
<!-- END:TOP_HIGH -->

## Lowest annualized funding

Shorts are paying the most premium on these markets — often a contrarian long-bias signal.

<!-- BEGIN:TOP_LOW -->
| Rank | Symbol | Venue | Funding (annualized) |
|------|--------|-------|---------------------:|
| 1 | AGPU | okx | -1095.00% |
| 2 | BTW | okx | -616.23% |
| 3 | ARK | bitget | -419.49% |
| 4 | EGLD | bitget | -361.13% |
| 5 | BTW | bitget | -328.83% |
| 6 | DAMD | okx | -308.07% |
| 7 | ANUU | okx | -286.16% |
| 8 | LYTE | okx | -281.36% |
| 9 | CYPH | bitget | -269.92% |
| 10 | JP225 | bitget | -241.67% |
<!-- END:TOP_LOW -->

## Biggest cross-venue spreads

Same symbol, different venue. Large spreads can indicate routing inefficiency, liquidity asymmetry, or a venue-specific position dislocation. Not a direct arbitrage signal — but the starting point for further analysis.

<!-- BEGIN:TOP_SPREADS -->
| Rank | Symbol | Spread | High venue | High rate | Low venue | Low rate |
|------|--------|-------:|------------|----------:|-----------|---------:|
| 1 | AGPU | +1095.00% | bitget | +0.00% | okx | -1095.00% |
| 2 | H100 | +906.67% | okx | +912.14% | bitget | +5.47% |
| 3 | DAMD | +356.69% | bitget | +48.62% | okx | -308.07% |
| 4 | BTW | +287.41% | bitget | -328.83% | okx | -616.23% |
| 5 | LYTE | +281.36% | bitget | +0.00% | okx | -281.36% |
| 6 | JP225 | +241.67% | okx | +0.00% | bitget | -241.67% |
| 7 | ANUU | +233.49% | bitget | -52.67% | okx | -286.16% |
| 8 | DKNG | +228.95% | okx | +228.95% | bitget | +0.00% |
| 9 | URNM | +209.57% | bitget | +0.00% | okx | -209.57% |
| 10 | SKDD | +193.41% | bitget | +132.28% | okx | -61.14% |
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
