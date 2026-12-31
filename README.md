# Perp Funding Screener

> Cross-venue perpetual funding rate screener. Auto-updated every 8 hours via GitHub Actions.

<!-- BEGIN:STAMP -->
_Last update: **2026-12-31 06:59 UTC**  ·  Venues: binance · bybit · okx · bitget  ·  Pairs scanned: **1483**_
<!-- END:STAMP -->

Funding rates reveal positioning skew long before price tells the story. When perps trade rich to spot, longs pay shorts — and that flow has a cost of carry that compounds. Cross-venue divergence tells you where positioning is most stretched and where the cheap-borrow / expensive-borrow opportunities live.

This screener pulls every USDT-margined linear perp from four major venues, annualizes the funding rate, and surfaces the extremes.

## Highest annualized funding

Longs are paying the most premium on these markets.

<!-- BEGIN:TOP_HIGH -->
| Rank | Symbol | Venue | Funding (annualized) |
|------|--------|-------|---------------------:|
| 1 | CGNX | okx | +260.08% |
| 2 | LYTE | okx | +225.66% |
| 3 | DNA | okx | +181.07% |
| 4 | EQT | okx | +176.84% |
| 5 | CROSS | bitget | +172.02% |
| 6 | MELANIA | bitget | +140.60% |
| 7 | SECZ | okx | +131.92% |
| 8 | BOT | okx | +119.64% |
| 9 | TRUTH | okx | +115.33% |
| 10 | ILMN | okx | +106.11% |
<!-- END:TOP_HIGH -->

## Lowest annualized funding

Shorts are paying the most premium on these markets — often a contrarian long-bias signal.

<!-- BEGIN:TOP_LOW -->
| Rank | Symbol | Venue | Funding (annualized) |
|------|--------|-------|---------------------:|
| 1 | CNPY | okx | -1095.00% |
| 2 | RED | bitget | -1039.70% |
| 3 | PROVE | okx | -983.97% |
| 4 | PROVE | bitget | -978.27% |
| 5 | BTW | okx | -796.40% |
| 6 | CYPH | okx | -489.48% |
| 7 | ENJ | okx | -426.29% |
| 8 | BTW | bitget | -396.17% |
| 9 | H100 | okx | -327.11% |
| 10 | ZKP | okx | -296.73% |
<!-- END:TOP_LOW -->

## Biggest cross-venue spreads

Same symbol, different venue. Large spreads can indicate routing inefficiency, liquidity asymmetry, or a venue-specific position dislocation. Not a direct arbitrage signal — but the starting point for further analysis.

<!-- BEGIN:TOP_SPREADS -->
| Rank | Symbol | Spread | High venue | High rate | Low venue | Low rate |
|------|--------|-------:|------------|----------:|-----------|---------:|
| 1 | CYPH | +489.48% | bitget | +0.00% | okx | -489.48% |
| 2 | BTW | +400.23% | bitget | -396.17% | okx | -796.40% |
| 3 | H100 | +332.58% | bitget | +5.47% | okx | -327.11% |
| 4 | CGNX | +260.08% | okx | +260.08% | bitget | +0.00% |
| 5 | GPRO | +258.17% | bitget | +0.00% | okx | -258.17% |
| 6 | LYTE | +225.66% | okx | +225.66% | bitget | +0.00% |
| 7 | EQT | +176.84% | okx | +176.84% | bitget | +0.00% |
| 8 | O | +145.66% | bitget | -67.67% | okx | -213.33% |
| 9 | ENJ | +138.74% | bitget | -287.55% | okx | -426.29% |
| 10 | SECZ | +131.92% | okx | +131.92% | bitget | +0.00% |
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
