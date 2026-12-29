# Perp Funding Screener

> Cross-venue perpetual funding rate screener. Auto-updated every 8 hours via GitHub Actions.

<!-- BEGIN:STAMP -->
_Last update: **2026-12-29 07:30 UTC**  ·  Venues: binance · bybit · okx · bitget  ·  Pairs scanned: **1485**_
<!-- END:STAMP -->

Funding rates reveal positioning skew long before price tells the story. When perps trade rich to spot, longs pay shorts — and that flow has a cost of carry that compounds. Cross-venue divergence tells you where positioning is most stretched and where the cheap-borrow / expensive-borrow opportunities live.

This screener pulls every USDT-margined linear perp from four major venues, annualizes the funding rate, and surfaces the extremes.

## Highest annualized funding

Longs are paying the most premium on these markets.

<!-- BEGIN:TOP_HIGH -->
| Rank | Symbol | Venue | Funding (annualized) |
|------|--------|-------|---------------------:|
| 1 | H100 | okx | +590.40% |
| 2 | KBLAMINATES | okx | +454.35% |
| 3 | VICR | okx | +294.57% |
| 4 | RUM | okx | +186.61% |
| 5 | SAMSUNGEM | bitget | +161.95% |
| 6 | GIGADEVICE | bitget | +145.74% |
| 7 | SHLD | okx | +144.64% |
| 8 | YFI | okx | +127.42% |
| 9 | UVXY | okx | +125.11% |
| 10 | XIAOMI | okx | +121.86% |
<!-- END:TOP_HIGH -->

## Lowest annualized funding

Shorts are paying the most premium on these markets — often a contrarian long-bias signal.

<!-- BEGIN:TOP_LOW -->
| Rank | Symbol | Venue | Funding (annualized) |
|------|--------|-------|---------------------:|
| 1 | ICNT | bitget | -2190.00% |
| 2 | EWZS | okx | -1095.00% |
| 3 | CYPH | okx | -1095.00% |
| 4 | BTW | okx | -1095.00% |
| 5 | INIT | okx | -591.28% |
| 6 | BTW | bitget | -535.24% |
| 7 | ZRX | okx | -529.50% |
| 8 | ZRX | bitget | -481.25% |
| 9 | KMNO | okx | -374.98% |
| 10 | GPRO | okx | -357.61% |
<!-- END:TOP_LOW -->

## Biggest cross-venue spreads

Same symbol, different venue. Large spreads can indicate routing inefficiency, liquidity asymmetry, or a venue-specific position dislocation. Not a direct arbitrage signal — but the starting point for further analysis.

<!-- BEGIN:TOP_SPREADS -->
| Rank | Symbol | Spread | High venue | High rate | Low venue | Low rate |
|------|--------|-------:|------------|----------:|-----------|---------:|
| 1 | EWZS | +1095.00% | bitget | +0.00% | okx | -1095.00% |
| 2 | CYPH | +1095.00% | bitget | +0.00% | okx | -1095.00% |
| 3 | INIT | +598.29% | bitget | +7.01% | okx | -591.28% |
| 4 | H100 | +584.92% | okx | +590.40% | bitget | +5.47% |
| 5 | BTW | +559.76% | bitget | -535.24% | okx | -1095.00% |
| 6 | GPRO | +357.61% | bitget | +0.00% | okx | -357.61% |
| 7 | AMDL | +262.06% | bitget | +0.00% | okx | -262.06% |
| 8 | SECZ | +234.98% | bitget | +0.00% | okx | -234.98% |
| 9 | JD | +226.91% | bitget | +0.00% | okx | -226.91% |
| 10 | AEHR | +194.17% | bitget | +0.00% | okx | -194.17% |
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
