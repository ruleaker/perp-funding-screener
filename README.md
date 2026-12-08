# Perp Funding Screener

> Cross-venue perpetual funding rate screener. Auto-updated every 8 hours via GitHub Actions.

<!-- BEGIN:STAMP -->
_Last update: **2026-12-08 05:16 UTC**  ·  Venues: binance · bybit · okx · bitget  ·  Pairs scanned: **1458**_
<!-- END:STAMP -->

Funding rates reveal positioning skew long before price tells the story. When perps trade rich to spot, longs pay shorts — and that flow has a cost of carry that compounds. Cross-venue divergence tells you where positioning is most stretched and where the cheap-borrow / expensive-borrow opportunities live.

This screener pulls every USDT-margined linear perp from four major venues, annualizes the funding rate, and surfaces the extremes.

## Highest annualized funding

Longs are paying the most premium on these markets.

<!-- BEGIN:TOP_HIGH -->
| Rank | Symbol | Venue | Funding (annualized) |
|------|--------|-------|---------------------:|
| 1 | VICR | okx | +894.58% |
| 2 | H100 | okx | +683.74% |
| 3 | SNXX | bitget | +329.92% |
| 4 | LYTE | okx | +278.50% |
| 5 | SHAZ | okx | +265.28% |
| 6 | FLY | okx | +180.54% |
| 7 | AMDL | bitget | +146.51% |
| 8 | HUT | okx | +138.02% |
| 9 | KORU | bitget | +130.74% |
| 10 | EVAA | bitget | +123.95% |
<!-- END:TOP_HIGH -->

## Lowest annualized funding

Shorts are paying the most premium on these markets — often a contrarian long-bias signal.

<!-- BEGIN:TOP_LOW -->
| Rank | Symbol | Venue | Funding (annualized) |
|------|--------|-------|---------------------:|
| 1 | EIDO | okx | -1095.00% |
| 2 | AZTEC | bitget | -950.90% |
| 3 | AZTEC | okx | -943.57% |
| 4 | NES | okx | -605.80% |
| 5 | CP | bitget | -549.03% |
| 6 | NAVER | bitget | -512.24% |
| 7 | NG | okx | -501.81% |
| 8 | CP | okx | -496.48% |
| 9 | NAVER | okx | -424.92% |
| 10 | MPWR | okx | -348.58% |
<!-- END:TOP_LOW -->

## Biggest cross-venue spreads

Same symbol, different venue. Large spreads can indicate routing inefficiency, liquidity asymmetry, or a venue-specific position dislocation. Not a direct arbitrage signal — but the starting point for further analysis.

<!-- BEGIN:TOP_SPREADS -->
| Rank | Symbol | Spread | High venue | High rate | Low venue | Low rate |
|------|--------|-------:|------------|----------:|-----------|---------:|
| 1 | EIDO | +1095.00% | bitget | +0.00% | okx | -1095.00% |
| 2 | H100 | +678.27% | okx | +683.74% | bitget | +5.47% |
| 3 | SNXX | +329.92% | bitget | +329.92% | okx | +0.00% |
| 4 | SKDD | +291.27% | okx | +0.00% | bitget | -291.27% |
| 5 | LYTE | +267.77% | okx | +278.50% | bitget | +10.73% |
| 6 | SHAZ | +192.03% | okx | +265.28% | bitget | +73.26% |
| 7 | FLY | +180.54% | okx | +180.54% | bitget | +0.00% |
| 8 | AMDL | +146.51% | bitget | +146.51% | okx | +0.00% |
| 9 | GE | +144.75% | bitget | +0.00% | okx | -144.75% |
| 10 | HUT | +138.02% | okx | +138.02% | bitget | +0.00% |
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
