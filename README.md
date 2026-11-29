# Perp Funding Screener

> Cross-venue perpetual funding rate screener. Auto-updated every 8 hours via GitHub Actions.

<!-- BEGIN:STAMP -->
_Last update: **2026-11-29 07:47 UTC**  ·  Venues: binance · bybit · okx · bitget  ·  Pairs scanned: **1441**_
<!-- END:STAMP -->

Funding rates reveal positioning skew long before price tells the story. When perps trade rich to spot, longs pay shorts — and that flow has a cost of carry that compounds. Cross-venue divergence tells you where positioning is most stretched and where the cheap-borrow / expensive-borrow opportunities live.

This screener pulls every USDT-margined linear perp from four major venues, annualizes the funding rate, and surfaces the extremes.

## Highest annualized funding

Longs are paying the most premium on these markets.

<!-- BEGIN:TOP_HIGH -->
| Rank | Symbol | Venue | Funding (annualized) |
|------|--------|-------|---------------------:|
| 1 | SHEIN | okx | +144.27% |
| 2 | BIDU | okx | +141.66% |
| 3 | ZHIPUHKD | bitget | +121.76% |
| 4 | ZHIPU | okx | +116.73% |
| 5 | ZHIPU | bitget | +110.59% |
| 6 | SNXX | bitget | +103.92% |
| 7 | SNXX | okx | +100.16% |
| 8 | KORU | okx | +91.64% |
| 9 | KORU | bitget | +86.72% |
| 10 | CSOPSK2LHKD | bitget | +84.64% |
<!-- END:TOP_HIGH -->

## Lowest annualized funding

Shorts are paying the most premium on these markets — often a contrarian long-bias signal.

<!-- BEGIN:TOP_LOW -->
| Rank | Symbol | Venue | Funding (annualized) |
|------|--------|-------|---------------------:|
| 1 | CFG | bitget | -592.61% |
| 2 | MMT | bitget | -575.97% |
| 3 | MMT | okx | -571.45% |
| 4 | ESP | okx | -409.25% |
| 5 | THE | bitget | -403.95% |
| 6 | ESP | bitget | -396.50% |
| 7 | BLUR | okx | -352.64% |
| 8 | BLUR | bitget | -331.46% |
| 9 | 哈基米 | bitget | -251.96% |
| 10 | ME | okx | -212.14% |
<!-- END:TOP_LOW -->

## Biggest cross-venue spreads

Same symbol, different venue. Large spreads can indicate routing inefficiency, liquidity asymmetry, or a venue-specific position dislocation. Not a direct arbitrage signal — but the starting point for further analysis.

<!-- BEGIN:TOP_SPREADS -->
| Rank | Symbol | Spread | High venue | High rate | Low venue | Low rate |
|------|--------|-------:|------------|----------:|-----------|---------:|
| 1 | SHEIN | +144.27% | okx | +144.27% | bitget | +0.00% |
| 2 | ME | +143.71% | bitget | -68.44% | okx | -212.14% |
| 3 | BIDU | +141.66% | okx | +141.66% | bitget | +0.00% |
| 4 | SKHY | +118.85% | bitget | +8.43% | okx | -110.42% |
| 5 | WCT | +81.97% | bitget | -87.49% | okx | -169.46% |
| 6 | MOVE | +75.98% | bitget | -6.35% | okx | -82.33% |
| 7 | NVDL | +66.14% | bitget | +73.91% | okx | +7.78% |
| 8 | SKDD | +57.93% | okx | +0.00% | bitget | -57.93% |
| 9 | RAM | +53.00% | bitget | +53.00% | okx | +0.00% |
| 10 | IOST | +52.86% | bitget | +5.47% | okx | -47.38% |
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
