# Perp Funding Screener

> Cross-venue perpetual funding rate screener. Auto-updated every 8 hours via GitHub Actions.

<!-- BEGIN:STAMP -->
_Last update: **2026-12-31 16:36 UTC**  ·  Venues: binance · bybit · okx · bitget  ·  Pairs scanned: **1483**_
<!-- END:STAMP -->

Funding rates reveal positioning skew long before price tells the story. When perps trade rich to spot, longs pay shorts — and that flow has a cost of carry that compounds. Cross-venue divergence tells you where positioning is most stretched and where the cheap-borrow / expensive-borrow opportunities live.

This screener pulls every USDT-margined linear perp from four major venues, annualizes the funding rate, and surfaces the extremes.

## Highest annualized funding

Longs are paying the most premium on these markets.

<!-- BEGIN:TOP_HIGH -->
| Rank | Symbol | Venue | Funding (annualized) |
|------|--------|-------|---------------------:|
| 1 | ZCSH | bitget | +437.01% |
| 2 | CROSS | bitget | +219.99% |
| 3 | BWET | bitget | +211.99% |
| 4 | H100 | okx | +169.09% |
| 5 | ANDD | bitget | +143.66% |
| 6 | BNC | bitget | +94.50% |
| 7 | DNA | okx | +85.07% |
| 8 | SIREN | bitget | +70.30% |
| 9 | DAMD | bitget | +67.12% |
| 10 | NVDL | okx | +63.04% |
<!-- END:TOP_HIGH -->

## Lowest annualized funding

Shorts are paying the most premium on these markets — often a contrarian long-bias signal.

<!-- BEGIN:TOP_LOW -->
| Rank | Symbol | Venue | Funding (annualized) |
|------|--------|-------|---------------------:|
| 1 | MINA | bitget | -1033.24% |
| 2 | SPIR | bitget | -841.07% |
| 3 | CYPH | bitget | -812.60% |
| 4 | CYPH | okx | -746.57% |
| 5 | AGPU | bitget | -660.50% |
| 6 | MINA | okx | -449.42% |
| 7 | ARC | bitget | -433.51% |
| 8 | RED | bitget | -399.24% |
| 9 | ENJ | okx | -392.70% |
| 10 | PROVE | bitget | -365.84% |
<!-- END:TOP_LOW -->

## Biggest cross-venue spreads

Same symbol, different venue. Large spreads can indicate routing inefficiency, liquidity asymmetry, or a venue-specific position dislocation. Not a direct arbitrage signal — but the starting point for further analysis.

<!-- BEGIN:TOP_SPREADS -->
| Rank | Symbol | Spread | High venue | High rate | Low venue | Low rate |
|------|--------|-------:|------------|----------:|-----------|---------:|
| 1 | AGPU | +594.65% | okx | -65.85% | bitget | -660.50% |
| 2 | MINA | +583.82% | okx | -449.42% | bitget | -1033.24% |
| 3 | ANUU | +262.69% | okx | +0.00% | bitget | -262.69% |
| 4 | BWET | +252.18% | bitget | +211.99% | okx | -40.19% |
| 5 | H100 | +163.61% | okx | +169.09% | bitget | +5.47% |
| 6 | PROVE | +157.51% | okx | -208.33% | bitget | -365.84% |
| 7 | ANDD | +143.66% | bitget | +143.66% | okx | +0.00% |
| 8 | O | +135.69% | bitget | -45.77% | okx | -181.46% |
| 9 | BSP | +122.54% | bitget | +0.00% | okx | -122.54% |
| 10 | SSPC | +95.86% | bitget | +0.00% | okx | -95.86% |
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
