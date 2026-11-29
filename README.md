# Perp Funding Screener

> Cross-venue perpetual funding rate screener. Auto-updated every 8 hours via GitHub Actions.

<!-- BEGIN:STAMP -->
_Last update: **2026-11-29 17:02 UTC**  ·  Venues: binance · bybit · okx · bitget  ·  Pairs scanned: **1441**_
<!-- END:STAMP -->

Funding rates reveal positioning skew long before price tells the story. When perps trade rich to spot, longs pay shorts — and that flow has a cost of carry that compounds. Cross-venue divergence tells you where positioning is most stretched and where the cheap-borrow / expensive-borrow opportunities live.

This screener pulls every USDT-margined linear perp from four major venues, annualizes the funding rate, and surfaces the extremes.

## Highest annualized funding

Longs are paying the most premium on these markets.

<!-- BEGIN:TOP_HIGH -->
| Rank | Symbol | Venue | Funding (annualized) |
|------|--------|-------|---------------------:|
| 1 | 哈基米 | bitget | +444.90% |
| 2 | KORU | bitget | +379.97% |
| 3 | KORU | okx | +361.62% |
| 4 | SNXX | okx | +297.92% |
| 5 | CSOPSK2LHKD | bitget | +288.42% |
| 6 | SNXX | bitget | +288.09% |
| 7 | MSTU | bitget | +257.98% |
| 8 | SKUU | bitget | +245.94% |
| 9 | SOXL | bitget | +215.61% |
| 10 | CSOPSS2LHKD | bitget | +207.83% |
<!-- END:TOP_HIGH -->

## Lowest annualized funding

Shorts are paying the most premium on these markets — often a contrarian long-bias signal.

<!-- BEGIN:TOP_LOW -->
| Rank | Symbol | Venue | Funding (annualized) |
|------|--------|-------|---------------------:|
| 1 | THE | bitget | -391.02% |
| 2 | MMT | bitget | -352.70% |
| 3 | MMT | okx | -351.74% |
| 4 | BLUR | okx | -279.04% |
| 5 | SKDD | bitget | -270.14% |
| 6 | BLUR | bitget | -266.30% |
| 7 | ESP | bitget | -262.03% |
| 8 | ESP | okx | -237.08% |
| 9 | CFG | bitget | -227.65% |
| 10 | SOXS | bitget | -221.63% |
<!-- END:TOP_LOW -->

## Biggest cross-venue spreads

Same symbol, different venue. Large spreads can indicate routing inefficiency, liquidity asymmetry, or a venue-specific position dislocation. Not a direct arbitrage signal — but the starting point for further analysis.

<!-- BEGIN:TOP_SPREADS -->
| Rank | Symbol | Spread | High venue | High rate | Low venue | Low rate |
|------|--------|-------:|------------|----------:|-----------|---------:|
| 1 | RAM | +167.28% | bitget | +190.20% | okx | +22.92% |
| 2 | SKDD | +151.76% | okx | -118.38% | bitget | -270.14% |
| 3 | SKUU | +138.85% | bitget | +245.94% | okx | +107.08% |
| 4 | MSTU | +131.97% | bitget | +257.98% | okx | +126.01% |
| 5 | ME | +131.23% | bitget | -41.72% | okx | -172.95% |
| 6 | SKHY | +117.77% | bitget | +109.17% | okx | -8.60% |
| 7 | MUU | +111.40% | bitget | +204.66% | okx | +93.26% |
| 8 | SKHYNIX | +95.48% | okx | +125.27% | bitget | +29.78% |
| 9 | INTW | +91.25% | bitget | +127.46% | okx | +36.21% |
| 10 | KR200 | +81.96% | okx | +81.96% | bitget | +0.00% |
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
