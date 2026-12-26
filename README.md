# Perp Funding Screener

> Cross-venue perpetual funding rate screener. Auto-updated every 8 hours via GitHub Actions.

<!-- BEGIN:STAMP -->
_Last update: **2026-12-26 06:22 UTC**  ·  Venues: binance · bybit · okx · bitget  ·  Pairs scanned: **1485**_
<!-- END:STAMP -->

Funding rates reveal positioning skew long before price tells the story. When perps trade rich to spot, longs pay shorts — and that flow has a cost of carry that compounds. Cross-venue divergence tells you where positioning is most stretched and where the cheap-borrow / expensive-borrow opportunities live.

This screener pulls every USDT-margined linear perp from four major venues, annualizes the funding rate, and surfaces the extremes.

## Highest annualized funding

Longs are paying the most premium on these markets.

<!-- BEGIN:TOP_HIGH -->
| Rank | Symbol | Venue | Funding (annualized) |
|------|--------|-------|---------------------:|
| 1 | ARC | bitget | +185.16% |
| 2 | FOLKS | bitget | +116.18% |
| 3 | KGEN | okx | +104.60% |
| 4 | ZEST | bitget | +103.26% |
| 5 | SIREN | bitget | +99.86% |
| 6 | MELANIA | bitget | +99.21% |
| 7 | BEAT | bitget | +95.37% |
| 8 | CLANKER | bitget | +89.02% |
| 9 | POWER | bitget | +82.78% |
| 10 | 牛来 | bitget | +82.34% |
<!-- END:TOP_HIGH -->

## Lowest annualized funding

Shorts are paying the most premium on these markets — often a contrarian long-bias signal.

<!-- BEGIN:TOP_LOW -->
| Rank | Symbol | Venue | Funding (annualized) |
|------|--------|-------|---------------------:|
| 1 | ME | bitget | -1476.39% |
| 2 | WET | bitget | -1461.28% |
| 3 | ME | okx | -1095.00% |
| 4 | WET | okx | -1095.00% |
| 5 | BTW | okx | -902.77% |
| 6 | MOVE | okx | -735.50% |
| 7 | MOVE | bitget | -696.53% |
| 8 | T | bitget | -688.54% |
| 9 | MOCA | bitget | -585.72% |
| 10 | H100 | okx | -414.89% |
<!-- END:TOP_LOW -->

## Biggest cross-venue spreads

Same symbol, different venue. Large spreads can indicate routing inefficiency, liquidity asymmetry, or a venue-specific position dislocation. Not a direct arbitrage signal — but the starting point for further analysis.

<!-- BEGIN:TOP_SPREADS -->
| Rank | Symbol | Spread | High venue | High rate | Low venue | Low rate |
|------|--------|-------:|------------|----------:|-----------|---------:|
| 1 | BTW | +690.34% | bitget | -212.43% | okx | -902.77% |
| 2 | INIT | +470.34% | bitget | +74.02% | okx | -396.31% |
| 3 | H100 | +420.37% | bitget | +5.47% | okx | -414.89% |
| 4 | ME | +381.39% | okx | -1095.00% | bitget | -1476.39% |
| 5 | WET | +366.28% | okx | -1095.00% | bitget | -1461.28% |
| 6 | O | +261.28% | bitget | -63.51% | okx | -324.79% |
| 7 | NVD | +123.76% | bitget | +0.00% | okx | -123.76% |
| 8 | KGEN | +99.12% | okx | +104.60% | bitget | +5.47% |
| 9 | MANA | +89.98% | bitget | +10.95% | okx | -79.03% |
| 10 | KORU | +81.35% | bitget | +0.00% | okx | -81.35% |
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
