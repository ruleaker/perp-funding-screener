# Perp Funding Screener

> Cross-venue perpetual funding rate screener. Auto-updated every 8 hours via GitHub Actions.

<!-- BEGIN:STAMP -->
_Last update: **2026-12-07 08:43 UTC**  ·  Venues: binance · bybit · okx · bitget  ·  Pairs scanned: **1458**_
<!-- END:STAMP -->

Funding rates reveal positioning skew long before price tells the story. When perps trade rich to spot, longs pay shorts — and that flow has a cost of carry that compounds. Cross-venue divergence tells you where positioning is most stretched and where the cheap-borrow / expensive-borrow opportunities live.

This screener pulls every USDT-margined linear perp from four major venues, annualizes the funding rate, and surfaces the extremes.

## Highest annualized funding

Longs are paying the most premium on these markets.

<!-- BEGIN:TOP_HIGH -->
| Rank | Symbol | Venue | Funding (annualized) |
|------|--------|-------|---------------------:|
| 1 | MSTU | bitget | +313.61% |
| 2 | GTLB | okx | +163.47% |
| 3 | SOXS | bitget | +153.19% |
| 4 | QNT | okx | +133.47% |
| 5 | STRC | okx | +127.59% |
| 6 | INFY | bitget | +106.54% |
| 7 | GIGADEVICE | bitget | +106.11% |
| 8 | STRC | bitget | +100.19% |
| 9 | INTW | bitget | +99.54% |
| 10 | URNM | okx | +96.44% |
<!-- END:TOP_HIGH -->

## Lowest annualized funding

Shorts are paying the most premium on these markets — often a contrarian long-bias signal.

<!-- BEGIN:TOP_LOW -->
| Rank | Symbol | Venue | Funding (annualized) |
|------|--------|-------|---------------------:|
| 1 | SAPIEN | bitget | -1258.37% |
| 2 | EWZS | okx | -1095.00% |
| 3 | SAPIEN | okx | -1095.00% |
| 4 | NG | okx | -661.03% |
| 5 | MSTU | okx | -649.61% |
| 6 | KORU | bitget | -549.03% |
| 7 | CYPH | okx | -538.11% |
| 8 | 1000XEC | bitget | -506.77% |
| 9 | SKUU | bitget | -504.47% |
| 10 | RAM | bitget | -418.95% |
<!-- END:TOP_LOW -->

## Biggest cross-venue spreads

Same symbol, different venue. Large spreads can indicate routing inefficiency, liquidity asymmetry, or a venue-specific position dislocation. Not a direct arbitrage signal — but the starting point for further analysis.

<!-- BEGIN:TOP_SPREADS -->
| Rank | Symbol | Spread | High venue | High rate | Low venue | Low rate |
|------|--------|-------:|------------|----------:|-----------|---------:|
| 1 | EWZS | +1095.00% | bitget | +0.00% | okx | -1095.00% |
| 2 | MSTU | +963.22% | bitget | +313.61% | okx | -649.61% |
| 3 | CYPH | +538.11% | bitget | +0.00% | okx | -538.11% |
| 4 | KORU | +536.43% | okx | -12.61% | bitget | -549.03% |
| 5 | RAM | +411.91% | okx | -7.03% | bitget | -418.95% |
| 6 | SKUU | +311.71% | okx | -192.76% | bitget | -504.47% |
| 7 | SPCH | +255.49% | bitget | +0.00% | okx | -255.49% |
| 8 | AMC | +251.94% | bitget | +21.46% | okx | -230.47% |
| 9 | H100 | +205.49% | bitget | +5.47% | okx | -200.02% |
| 10 | GTLB | +163.47% | okx | +163.47% | bitget | +0.00% |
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
