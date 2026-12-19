# Perp Funding Screener

> Cross-venue perpetual funding rate screener. Auto-updated every 8 hours via GitHub Actions.

<!-- BEGIN:STAMP -->
_Last update: **2026-12-19 19:55 UTC**  ·  Venues: binance · bybit · okx · bitget  ·  Pairs scanned: **1478**_
<!-- END:STAMP -->

Funding rates reveal positioning skew long before price tells the story. When perps trade rich to spot, longs pay shorts — and that flow has a cost of carry that compounds. Cross-venue divergence tells you where positioning is most stretched and where the cheap-borrow / expensive-borrow opportunities live.

This screener pulls every USDT-margined linear perp from four major venues, annualizes the funding rate, and surfaces the extremes.

## Highest annualized funding

Longs are paying the most premium on these markets.

<!-- BEGIN:TOP_HIGH -->
| Rank | Symbol | Venue | Funding (annualized) |
|------|--------|-------|---------------------:|
| 1 | TRUTH | okx | +153.63% |
| 2 | JCT | bitget | +138.96% |
| 3 | H100 | okx | +137.07% |
| 4 | JCT | okx | +111.60% |
| 5 | SIREN | bitget | +84.64% |
| 6 | CELR | bitget | +79.28% |
| 7 | FOLKS | bitget | +65.48% |
| 8 | INIT | okx | +65.38% |
| 9 | LUNA | okx | +62.59% |
| 10 | CTR | bitget | +51.46% |
<!-- END:TOP_HIGH -->

## Lowest annualized funding

Shorts are paying the most premium on these markets — often a contrarian long-bias signal.

<!-- BEGIN:TOP_LOW -->
| Rank | Symbol | Venue | Funding (annualized) |
|------|--------|-------|---------------------:|
| 1 | BTW | okx | -1095.00% |
| 2 | AXIS | bitget | -453.11% |
| 3 | BTW | bitget | -432.85% |
| 4 | INIT | bitget | -346.24% |
| 5 | O | okx | -283.94% |
| 6 | NES | okx | -268.92% |
| 7 | O | bitget | -267.18% |
| 8 | BARD | okx | -233.73% |
| 9 | CP | bitget | -229.73% |
| 10 | STRN | okx | -223.69% |
<!-- END:TOP_LOW -->

## Biggest cross-venue spreads

Same symbol, different venue. Large spreads can indicate routing inefficiency, liquidity asymmetry, or a venue-specific position dislocation. Not a direct arbitrage signal — but the starting point for further analysis.

<!-- BEGIN:TOP_SPREADS -->
| Rank | Symbol | Spread | High venue | High rate | Low venue | Low rate |
|------|--------|-------:|------------|----------:|-----------|---------:|
| 1 | BTW | +662.15% | bitget | -432.85% | okx | -1095.00% |
| 2 | AXIS | +413.00% | okx | -40.12% | bitget | -453.11% |
| 3 | INIT | +411.62% | okx | +65.38% | bitget | -346.24% |
| 4 | BARD | +183.69% | bitget | -50.04% | okx | -233.73% |
| 5 | H100 | +131.60% | okx | +137.07% | bitget | +5.47% |
| 6 | PI | +113.05% | bitget | -39.75% | okx | -152.79% |
| 7 | EGLD | +110.05% | okx | -82.12% | bitget | -192.17% |
| 8 | ESP | +91.81% | bitget | +5.47% | okx | -86.34% |
| 9 | CP | +86.49% | okx | -143.24% | bitget | -229.73% |
| 10 | OP | +76.14% | bitget | +10.95% | okx | -65.19% |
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
