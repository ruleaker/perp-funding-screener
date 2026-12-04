# Perp Funding Screener

> Cross-venue perpetual funding rate screener. Auto-updated every 8 hours via GitHub Actions.

<!-- BEGIN:STAMP -->
_Last update: **2026-12-04 08:58 UTC**  ·  Venues: binance · bybit · okx · bitget  ·  Pairs scanned: **1456**_
<!-- END:STAMP -->

Funding rates reveal positioning skew long before price tells the story. When perps trade rich to spot, longs pay shorts — and that flow has a cost of carry that compounds. Cross-venue divergence tells you where positioning is most stretched and where the cheap-borrow / expensive-borrow opportunities live.

This screener pulls every USDT-margined linear perp from four major venues, annualizes the funding rate, and surfaces the extremes.

## Highest annualized funding

Longs are paying the most premium on these markets.

<!-- BEGIN:TOP_HIGH -->
| Rank | Symbol | Venue | Funding (annualized) |
|------|--------|-------|---------------------:|
| 1 | SKDD | bitget | +484.10% |
| 2 | KIOXIA | bitget | +477.75% |
| 3 | INFY | bitget | +343.28% |
| 4 | VICR | okx | +187.75% |
| 5 | KR200 | okx | +181.12% |
| 6 | XIAOMI | okx | +126.55% |
| 7 | ANTD | bitget | +109.72% |
| 8 | CGNX | okx | +109.66% |
| 9 | XIAOMI | bitget | +105.78% |
| 10 | UVXY | okx | +105.49% |
<!-- END:TOP_HIGH -->

## Lowest annualized funding

Shorts are paying the most premium on these markets — often a contrarian long-bias signal.

<!-- BEGIN:TOP_LOW -->
| Rank | Symbol | Venue | Funding (annualized) |
|------|--------|-------|---------------------:|
| 1 | CKB | bitget | -1327.47% |
| 2 | EVAA | bitget | -1240.31% |
| 3 | BIGTIME | okx | -1095.00% |
| 4 | BIGTIME | bitget | -881.26% |
| 5 | STABLE | bitget | -744.60% |
| 6 | RARE | bitget | -716.35% |
| 7 | KORU | bitget | -625.35% |
| 8 | MOVE | okx | -562.29% |
| 9 | MOVE | bitget | -547.28% |
| 10 | KORU | okx | -412.13% |
<!-- END:TOP_LOW -->

## Biggest cross-venue spreads

Same symbol, different venue. Large spreads can indicate routing inefficiency, liquidity asymmetry, or a venue-specific position dislocation. Not a direct arbitrage signal — but the starting point for further analysis.

<!-- BEGIN:TOP_SPREADS -->
| Rank | Symbol | Spread | High venue | High rate | Low venue | Low rate |
|------|--------|-------:|------------|----------:|-----------|---------:|
| 1 | STABLE | +685.92% | okx | -58.68% | bitget | -744.60% |
| 2 | SKDD | +441.55% | bitget | +484.10% | okx | +42.55% |
| 3 | KIOXIA | +431.19% | bitget | +477.75% | okx | +46.56% |
| 4 | MSTU | +370.91% | okx | +13.50% | bitget | -357.41% |
| 5 | AMDL | +326.21% | okx | -20.46% | bitget | -346.68% |
| 6 | BOT | +324.29% | bitget | -66.58% | okx | -390.87% |
| 7 | BWET | +215.03% | bitget | +0.00% | okx | -215.03% |
| 8 | BIGTIME | +213.74% | bitget | -881.26% | okx | -1095.00% |
| 9 | KORU | +213.23% | okx | -412.13% | bitget | -625.35% |
| 10 | LYTE | +190.09% | okx | +0.00% | bitget | -190.09% |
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
