# Perp Funding Screener

> Cross-venue perpetual funding rate screener. Auto-updated every 8 hours via GitHub Actions.

<!-- BEGIN:STAMP -->
_Last update: **2026-12-15 05:25 UTC**  ·  Venues: binance · bybit · okx · bitget  ·  Pairs scanned: **1477**_
<!-- END:STAMP -->

Funding rates reveal positioning skew long before price tells the story. When perps trade rich to spot, longs pay shorts — and that flow has a cost of carry that compounds. Cross-venue divergence tells you where positioning is most stretched and where the cheap-borrow / expensive-borrow opportunities live.

This screener pulls every USDT-margined linear perp from four major venues, annualizes the funding rate, and surfaces the extremes.

## Highest annualized funding

Longs are paying the most premium on these markets.

<!-- BEGIN:TOP_HIGH -->
| Rank | Symbol | Venue | Funding (annualized) |
|------|--------|-------|---------------------:|
| 1 | CYPH | okx | +319.68% |
| 2 | SKHYNIX | okx | +152.63% |
| 3 | UNITAS | bitget | +136.11% |
| 4 | EVAA | bitget | +124.17% |
| 5 | H100 | okx | +123.43% |
| 6 | SKDD | bitget | +122.42% |
| 7 | OFC | okx | +109.79% |
| 8 | MEITUAN | bitget | +96.58% |
| 9 | SKHYNIX | bitget | +95.92% |
| 10 | SAMSUNG | okx | +95.01% |
<!-- END:TOP_HIGH -->

## Lowest annualized funding

Shorts are paying the most premium on these markets — often a contrarian long-bias signal.

<!-- BEGIN:TOP_LOW -->
| Rank | Symbol | Venue | Funding (annualized) |
|------|--------|-------|---------------------:|
| 1 | MEME | okx | -1095.00% |
| 2 | CFG | bitget | -1057.33% |
| 3 | NES | okx | -649.69% |
| 4 | LA | okx | -607.92% |
| 5 | MIRA | bitget | -598.86% |
| 6 | LA | bitget | -551.99% |
| 7 | BANK | bitget | -514.65% |
| 8 | MEME | bitget | -509.83% |
| 9 | BTW | okx | -478.31% |
| 10 | EWZS | okx | -476.90% |
<!-- END:TOP_LOW -->

## Biggest cross-venue spreads

Same symbol, different venue. Large spreads can indicate routing inefficiency, liquidity asymmetry, or a venue-specific position dislocation. Not a direct arbitrage signal — but the starting point for further analysis.

<!-- BEGIN:TOP_SPREADS -->
| Rank | Symbol | Spread | High venue | High rate | Low venue | Low rate |
|------|--------|-------:|------------|----------:|-----------|---------:|
| 1 | MEME | +585.17% | bitget | -509.83% | okx | -1095.00% |
| 2 | EWZS | +476.90% | bitget | +0.00% | okx | -476.90% |
| 3 | EWT | +461.98% | okx | +0.00% | bitget | -461.98% |
| 4 | GE | +398.80% | bitget | +0.00% | okx | -398.80% |
| 5 | BTW | +357.53% | bitget | -120.78% | okx | -478.31% |
| 6 | AMC | +334.29% | bitget | +0.00% | okx | -334.29% |
| 7 | CYPH | +293.51% | okx | +319.68% | bitget | +26.17% |
| 8 | EWY | +273.20% | okx | +0.00% | bitget | -273.20% |
| 9 | MSTU | +254.25% | okx | +26.82% | bitget | -227.43% |
| 10 | JNJ | +204.06% | bitget | +0.00% | okx | -204.06% |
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
