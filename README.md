# Perp Funding Screener

> Cross-venue perpetual funding rate screener. Auto-updated every 8 hours via GitHub Actions.

<!-- BEGIN:STAMP -->
_Last update: **2026-12-23 21:25 UTC**  ·  Venues: binance · bybit · okx · bitget  ·  Pairs scanned: **1480**_
<!-- END:STAMP -->

Funding rates reveal positioning skew long before price tells the story. When perps trade rich to spot, longs pay shorts — and that flow has a cost of carry that compounds. Cross-venue divergence tells you where positioning is most stretched and where the cheap-borrow / expensive-borrow opportunities live.

This screener pulls every USDT-margined linear perp from four major venues, annualizes the funding rate, and surfaces the extremes.

## Highest annualized funding

Longs are paying the most premium on these markets.

<!-- BEGIN:TOP_HIGH -->
| Rank | Symbol | Venue | Funding (annualized) |
|------|--------|-------|---------------------:|
| 1 | CSOPSK2LHKD | bitget | +194.14% |
| 2 | INIT | bitget | +148.15% |
| 3 | ZHIPU | okx | +134.62% |
| 4 | CSOPSS2LHKD | bitget | +131.51% |
| 5 | CXMT | okx | +125.71% |
| 6 | ANDD | okx | +115.73% |
| 7 | USDBRL | bitget | +114.43% |
| 8 | TRIA | okx | +107.95% |
| 9 | NIO | okx | +106.44% |
| 10 | SKHYNIX | okx | +100.66% |
<!-- END:TOP_HIGH -->

## Lowest annualized funding

Shorts are paying the most premium on these markets — often a contrarian long-bias signal.

<!-- BEGIN:TOP_LOW -->
| Rank | Symbol | Venue | Funding (annualized) |
|------|--------|-------|---------------------:|
| 1 | INIT | okx | -1095.00% |
| 2 | DIA | bitget | -1056.13% |
| 3 | TLM | bitget | -503.70% |
| 4 | GPRO | okx | -474.02% |
| 5 | ANUU | okx | -424.62% |
| 6 | ANUU | bitget | -285.36% |
| 7 | GPRO | bitget | -250.86% |
| 8 | CRML | okx | -245.80% |
| 9 | SKDD | okx | -162.20% |
| 10 | NVD | okx | -152.60% |
<!-- END:TOP_LOW -->

## Biggest cross-venue spreads

Same symbol, different venue. Large spreads can indicate routing inefficiency, liquidity asymmetry, or a venue-specific position dislocation. Not a direct arbitrage signal — but the starting point for further analysis.

<!-- BEGIN:TOP_SPREADS -->
| Rank | Symbol | Spread | High venue | High rate | Low venue | Low rate |
|------|--------|-------:|------------|----------:|-----------|---------:|
| 1 | INIT | +1243.15% | bitget | +148.15% | okx | -1095.00% |
| 2 | GPRO | +223.16% | bitget | -250.86% | okx | -474.02% |
| 3 | NVD | +139.79% | bitget | -12.81% | okx | -152.60% |
| 4 | ANUU | +139.26% | bitget | -285.36% | okx | -424.62% |
| 5 | CRML | +122.18% | bitget | -123.63% | okx | -245.80% |
| 6 | ANDD | +115.73% | okx | +115.73% | bitget | +0.00% |
| 7 | SHEIN | +109.82% | bitget | +0.00% | okx | -109.82% |
| 8 | H100 | +108.55% | bitget | +5.47% | okx | -103.07% |
| 9 | NIO | +106.44% | okx | +106.44% | bitget | +0.00% |
| 10 | DAMD | +106.01% | bitget | -23.76% | okx | -129.77% |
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
