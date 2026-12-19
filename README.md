# Perp Funding Screener

> Cross-venue perpetual funding rate screener. Auto-updated every 8 hours via GitHub Actions.

<!-- BEGIN:STAMP -->
_Last update: **2026-12-19 05:31 UTC**  ·  Venues: binance · bybit · okx · bitget  ·  Pairs scanned: **1478**_
<!-- END:STAMP -->

Funding rates reveal positioning skew long before price tells the story. When perps trade rich to spot, longs pay shorts — and that flow has a cost of carry that compounds. Cross-venue divergence tells you where positioning is most stretched and where the cheap-borrow / expensive-borrow opportunities live.

This screener pulls every USDT-margined linear perp from four major venues, annualizes the funding rate, and surfaces the extremes.

## Highest annualized funding

Longs are paying the most premium on these markets.

<!-- BEGIN:TOP_HIGH -->
| Rank | Symbol | Venue | Funding (annualized) |
|------|--------|-------|---------------------:|
| 1 | GRIFFAIN | bitget | +238.05% |
| 2 | EVAA | bitget | +213.96% |
| 3 | JELLYJELLY | okx | +210.49% |
| 4 | ZHIPU | bitget | +169.40% |
| 5 | ZHIPU | okx | +149.03% |
| 6 | ZHIPUHKD | bitget | +146.40% |
| 7 | SOFTBANK | bitget | +140.16% |
| 8 | US | bitget | +139.17% |
| 9 | FOLKS | bitget | +129.10% |
| 10 | XDP | okx | +118.04% |
<!-- END:TOP_HIGH -->

## Lowest annualized funding

Shorts are paying the most premium on these markets — often a contrarian long-bias signal.

<!-- BEGIN:TOP_LOW -->
| Rank | Symbol | Venue | Funding (annualized) |
|------|--------|-------|---------------------:|
| 1 | CP | bitget | -1229.90% |
| 2 | O | bitget | -603.89% |
| 3 | BARD | okx | -599.87% |
| 4 | O | okx | -558.77% |
| 5 | CP | okx | -466.59% |
| 6 | EGLD | bitget | -460.12% |
| 7 | ANUU | bitget | -460.12% |
| 8 | UNITAS | bitget | -327.84% |
| 9 | BTW | okx | -318.61% |
| 10 | AXIS | bitget | -305.07% |
<!-- END:TOP_LOW -->

## Biggest cross-venue spreads

Same symbol, different venue. Large spreads can indicate routing inefficiency, liquidity asymmetry, or a venue-specific position dislocation. Not a direct arbitrage signal — but the starting point for further analysis.

<!-- BEGIN:TOP_SPREADS -->
| Rank | Symbol | Spread | High venue | High rate | Low venue | Low rate |
|------|--------|-------:|------------|----------:|-----------|---------:|
| 1 | CP | +763.31% | okx | -466.59% | bitget | -1229.90% |
| 2 | BARD | +445.26% | bitget | -154.61% | okx | -599.87% |
| 3 | ANUU | +396.28% | okx | -63.84% | bitget | -460.12% |
| 4 | EGLD | +247.29% | okx | -212.83% | bitget | -460.12% |
| 5 | BWET | +239.52% | bitget | +0.00% | okx | -239.52% |
| 6 | BTW | +230.24% | bitget | -88.37% | okx | -318.61% |
| 7 | AXIS | +212.48% | okx | -92.59% | bitget | -305.07% |
| 8 | SOFTBANK | +111.24% | bitget | +140.16% | okx | +28.92% |
| 9 | 0G | +109.71% | okx | +115.19% | bitget | +5.47% |
| 10 | PI | +98.16% | bitget | +3.18% | okx | -94.98% |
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
