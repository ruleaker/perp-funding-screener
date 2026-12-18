# Perp Funding Screener

> Cross-venue perpetual funding rate screener. Auto-updated every 8 hours via GitHub Actions.

<!-- BEGIN:STAMP -->
_Last update: **2026-12-18 15:10 UTC**  ·  Venues: binance · bybit · okx · bitget  ·  Pairs scanned: **1478**_
<!-- END:STAMP -->

Funding rates reveal positioning skew long before price tells the story. When perps trade rich to spot, longs pay shorts — and that flow has a cost of carry that compounds. Cross-venue divergence tells you where positioning is most stretched and where the cheap-borrow / expensive-borrow opportunities live.

This screener pulls every USDT-margined linear perp from four major venues, annualizes the funding rate, and surfaces the extremes.

## Highest annualized funding

Longs are paying the most premium on these markets.

<!-- BEGIN:TOP_HIGH -->
| Rank | Symbol | Venue | Funding (annualized) |
|------|--------|-------|---------------------:|
| 1 | DISK | bitget | +802.96% |
| 2 | ROK | okx | +285.59% |
| 3 | EVAA | bitget | +240.46% |
| 4 | TRUTH | okx | +207.82% |
| 5 | JELLYJELLY | okx | +203.63% |
| 6 | KII | okx | +178.95% |
| 7 | H100 | okx | +157.33% |
| 8 | GRIFFAIN | bitget | +144.32% |
| 9 | FOLKS | bitget | +144.32% |
| 10 | ARQQ | bitget | +126.58% |
<!-- END:TOP_HIGH -->

## Lowest annualized funding

Shorts are paying the most premium on these markets — often a contrarian long-bias signal.

<!-- BEGIN:TOP_LOW -->
| Rank | Symbol | Venue | Funding (annualized) |
|------|--------|-------|---------------------:|
| 1 | EGLD | bitget | -1435.65% |
| 2 | O | bitget | -1194.75% |
| 3 | O | okx | -638.03% |
| 4 | EGLD | okx | -587.18% |
| 5 | BTW | okx | -518.66% |
| 6 | ZCSH | bitget | -498.99% |
| 7 | AXIS | bitget | -423.98% |
| 8 | ANDD | bitget | -403.84% |
| 9 | STRN | okx | -345.64% |
| 10 | CP | okx | -264.97% |
<!-- END:TOP_LOW -->

## Biggest cross-venue spreads

Same symbol, different venue. Large spreads can indicate routing inefficiency, liquidity asymmetry, or a venue-specific position dislocation. Not a direct arbitrage signal — but the starting point for further analysis.

<!-- BEGIN:TOP_SPREADS -->
| Rank | Symbol | Spread | High venue | High rate | Low venue | Low rate |
|------|--------|-------:|------------|----------:|-----------|---------:|
| 1 | EGLD | +848.47% | okx | -587.18% | bitget | -1435.65% |
| 2 | O | +556.72% | okx | -638.03% | bitget | -1194.75% |
| 3 | ANDD | +403.84% | okx | +0.00% | bitget | -403.84% |
| 4 | BTW | +377.52% | bitget | -141.15% | okx | -518.66% |
| 5 | BWET | +348.20% | bitget | +114.32% | okx | -233.88% |
| 6 | ROK | +285.59% | okx | +285.59% | bitget | +0.00% |
| 7 | CGNX | +244.52% | bitget | +0.00% | okx | -244.52% |
| 8 | ZM | +204.24% | bitget | +0.00% | okx | -204.24% |
| 9 | AXIS | +203.90% | okx | -220.08% | bitget | -423.98% |
| 10 | H100 | +151.86% | okx | +157.33% | bitget | +5.47% |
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
