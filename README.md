# Perp Funding Screener

> Cross-venue perpetual funding rate screener. Auto-updated every 8 hours via GitHub Actions.

<!-- BEGIN:STAMP -->
_Last update: **2026-12-30 22:16 UTC**  ·  Venues: binance · bybit · okx · bitget  ·  Pairs scanned: **1483**_
<!-- END:STAMP -->

Funding rates reveal positioning skew long before price tells the story. When perps trade rich to spot, longs pay shorts — and that flow has a cost of carry that compounds. Cross-venue divergence tells you where positioning is most stretched and where the cheap-borrow / expensive-borrow opportunities live.

This screener pulls every USDT-margined linear perp from four major venues, annualizes the funding rate, and surfaces the extremes.

## Highest annualized funding

Longs are paying the most premium on these markets.

<!-- BEGIN:TOP_HIGH -->
| Rank | Symbol | Venue | Funding (annualized) |
|------|--------|-------|---------------------:|
| 1 | ILMN | okx | +273.64% |
| 2 | TRUTH | okx | +229.65% |
| 3 | KBLAMINATES | okx | +224.59% |
| 4 | CROSS | bitget | +220.86% |
| 5 | BNC | bitget | +216.15% |
| 6 | CRML | bitget | +161.40% |
| 7 | DNA | okx | +152.58% |
| 8 | PIPPIN | okx | +144.45% |
| 9 | 哈基米 | bitget | +120.23% |
| 10 | SOXX | okx | +87.28% |
<!-- END:TOP_HIGH -->

## Lowest annualized funding

Shorts are paying the most premium on these markets — often a contrarian long-bias signal.

<!-- BEGIN:TOP_LOW -->
| Rank | Symbol | Venue | Funding (annualized) |
|------|--------|-------|---------------------:|
| 1 | RED | bitget | -1485.70% |
| 2 | SPIR | bitget | -1095.00% |
| 3 | AGPU | bitget | -993.82% |
| 4 | ENJ | okx | -937.58% |
| 5 | BTW | okx | -775.28% |
| 6 | ENJ | bitget | -719.20% |
| 7 | H100 | okx | -465.66% |
| 8 | CYPH | okx | -259.68% |
| 9 | BWET | okx | -229.14% |
| 10 | CYPH | bitget | -221.63% |
<!-- END:TOP_LOW -->

## Biggest cross-venue spreads

Same symbol, different venue. Large spreads can indicate routing inefficiency, liquidity asymmetry, or a venue-specific position dislocation. Not a direct arbitrage signal — but the starting point for further analysis.

<!-- BEGIN:TOP_SPREADS -->
| Rank | Symbol | Spread | High venue | High rate | Low venue | Low rate |
|------|--------|-------:|------------|----------:|-----------|---------:|
| 1 | AGPU | +993.82% | okx | +0.00% | bitget | -993.82% |
| 2 | BTW | +567.02% | bitget | -208.27% | okx | -775.28% |
| 3 | H100 | +471.14% | bitget | +5.47% | okx | -465.66% |
| 4 | BWET | +229.14% | bitget | +0.00% | okx | -229.14% |
| 5 | ENJ | +218.38% | bitget | -719.20% | okx | -937.58% |
| 6 | O | +146.00% | bitget | -53.87% | okx | -199.87% |
| 7 | PIPPIN | +137.23% | okx | +144.45% | bitget | +7.23% |
| 8 | CRO | +117.72% | bitget | +10.95% | okx | -106.77% |
| 9 | CRML | +104.07% | bitget | +161.40% | okx | +57.33% |
| 10 | OKTA | +94.82% | bitget | -27.48% | okx | -122.31% |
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
