# Perp Funding Screener

> Cross-venue perpetual funding rate screener. Auto-updated every 8 hours via GitHub Actions.

<!-- BEGIN:STAMP -->
_Last update: **2026-12-05 17:21 UTC**  ·  Venues: binance · bybit · okx · bitget  ·  Pairs scanned: **1458**_
<!-- END:STAMP -->

Funding rates reveal positioning skew long before price tells the story. When perps trade rich to spot, longs pay shorts — and that flow has a cost of carry that compounds. Cross-venue divergence tells you where positioning is most stretched and where the cheap-borrow / expensive-borrow opportunities live.

This screener pulls every USDT-margined linear perp from four major venues, annualizes the funding rate, and surfaces the extremes.

## Highest annualized funding

Longs are paying the most premium on these markets.

<!-- BEGIN:TOP_HIGH -->
| Rank | Symbol | Venue | Funding (annualized) |
|------|--------|-------|---------------------:|
| 1 | EVAA | bitget | +148.81% |
| 2 | SNXX | bitget | +106.11% |
| 3 | MINIMAX | bitget | +97.13% |
| 4 | MINIMAX | okx | +87.56% |
| 5 | MINIMAXHKD | bitget | +87.38% |
| 6 | SNXX | okx | +74.71% |
| 7 | EDGE | okx | +61.12% |
| 8 | XMR | bitget | +54.64% |
| 9 | INIT | okx | +47.82% |
| 10 | UVXY | bitget | +39.64% |
<!-- END:TOP_HIGH -->

## Lowest annualized funding

Shorts are paying the most premium on these markets — often a contrarian long-bias signal.

<!-- BEGIN:TOP_LOW -->
| Rank | Symbol | Venue | Funding (annualized) |
|------|--------|-------|---------------------:|
| 1 | CKB | bitget | -1236.04% |
| 2 | MSTU | okx | -874.67% |
| 3 | VANA | okx | -485.52% |
| 4 | MSTU | bitget | -481.36% |
| 5 | VANA | bitget | -414.90% |
| 6 | MSTR | bitget | -241.01% |
| 7 | EUL | bitget | -222.50% |
| 8 | BMNR | bitget | -197.76% |
| 9 | COIN | bitget | -166.99% |
| 10 | CRCL | bitget | -159.21% |
<!-- END:TOP_LOW -->

## Biggest cross-venue spreads

Same symbol, different venue. Large spreads can indicate routing inefficiency, liquidity asymmetry, or a venue-specific position dislocation. Not a direct arbitrage signal — but the starting point for further analysis.

<!-- BEGIN:TOP_SPREADS -->
| Rank | Symbol | Spread | High venue | High rate | Low venue | Low rate |
|------|--------|-------:|------------|----------:|-----------|---------:|
| 1 | MSTU | +393.31% | bitget | -481.36% | okx | -874.67% |
| 2 | BMNR | +197.76% | okx | +0.00% | bitget | -197.76% |
| 3 | H100 | +130.64% | bitget | +5.47% | okx | -125.17% |
| 4 | MASK | +93.01% | bitget | +5.47% | okx | -87.53% |
| 5 | MSTR | +92.47% | okx | -148.54% | bitget | -241.01% |
| 6 | ZK | +91.41% | bitget | -4.38% | okx | -95.79% |
| 7 | INTW | +84.31% | okx | +0.00% | bitget | -84.31% |
| 8 | CRCL | +76.26% | okx | -82.95% | bitget | -159.21% |
| 9 | ALGO | +74.49% | bitget | -6.13% | okx | -80.62% |
| 10 | FWDI | +73.15% | okx | +0.00% | bitget | -73.15% |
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
