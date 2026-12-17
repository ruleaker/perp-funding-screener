# Perp Funding Screener

> Cross-venue perpetual funding rate screener. Auto-updated every 8 hours via GitHub Actions.

<!-- BEGIN:STAMP -->
_Last update: **2026-12-17 20:40 UTC**  ·  Venues: binance · bybit · okx · bitget  ·  Pairs scanned: **1479**_
<!-- END:STAMP -->

Funding rates reveal positioning skew long before price tells the story. When perps trade rich to spot, longs pay shorts — and that flow has a cost of carry that compounds. Cross-venue divergence tells you where positioning is most stretched and where the cheap-borrow / expensive-borrow opportunities live.

This screener pulls every USDT-margined linear perp from four major venues, annualizes the funding rate, and surfaces the extremes.

## Highest annualized funding

Longs are paying the most premium on these markets.

<!-- BEGIN:TOP_HIGH -->
| Rank | Symbol | Venue | Funding (annualized) |
|------|--------|-------|---------------------:|
| 1 | BAND | okx | +1095.00% |
| 2 | KR200 | okx | +284.41% |
| 3 | CSOPSK2LHKD | bitget | +213.42% |
| 4 | CSOPSS2LHKD | bitget | +206.85% |
| 5 | ZHONGJI | bitget | +157.90% |
| 6 | JELLYJELLY | okx | +153.40% |
| 7 | ZHIPUHKD | bitget | +126.36% |
| 8 | ZHIPU | okx | +123.19% |
| 9 | ZHIPU | bitget | +115.85% |
| 10 | SIREN | bitget | +113.22% |
<!-- END:TOP_HIGH -->

## Lowest annualized funding

Shorts are paying the most premium on these markets — often a contrarian long-bias signal.

<!-- BEGIN:TOP_LOW -->
| Rank | Symbol | Venue | Funding (annualized) |
|------|--------|-------|---------------------:|
| 1 | EGLD | bitget | -1093.80% |
| 2 | BWET | bitget | -928.78% |
| 3 | BTW | okx | -716.00% |
| 4 | EGLD | okx | -484.96% |
| 5 | NOT | okx | -306.85% |
| 6 | NOT | bitget | -275.50% |
| 7 | AMDL | bitget | -230.61% |
| 8 | STRN | okx | -199.84% |
| 9 | BTW | bitget | -189.65% |
| 10 | AMDL | okx | -186.76% |
<!-- END:TOP_LOW -->

## Biggest cross-venue spreads

Same symbol, different venue. Large spreads can indicate routing inefficiency, liquidity asymmetry, or a venue-specific position dislocation. Not a direct arbitrage signal — but the starting point for further analysis.

<!-- BEGIN:TOP_SPREADS -->
| Rank | Symbol | Spread | High venue | High rate | Low venue | Low rate |
|------|--------|-------:|------------|----------:|-----------|---------:|
| 1 | BAND | +1084.05% | okx | +1095.00% | bitget | +10.95% |
| 2 | BWET | +920.85% | okx | -7.93% | bitget | -928.78% |
| 3 | EGLD | +608.83% | okx | -484.96% | bitget | -1093.80% |
| 4 | BTW | +526.34% | bitget | -189.65% | okx | -716.00% |
| 5 | KR200 | +284.41% | okx | +284.41% | bitget | +0.00% |
| 6 | AXIS | +120.01% | okx | +5.47% | bitget | -114.54% |
| 7 | ZHONGJI | +112.74% | bitget | +157.90% | okx | +45.15% |
| 8 | SAMSUNG | +109.73% | okx | +111.92% | bitget | +2.19% |
| 9 | NIO | +102.94% | okx | +102.94% | bitget | +0.00% |
| 10 | MEME | +93.53% | bitget | -20.80% | okx | -114.34% |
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
