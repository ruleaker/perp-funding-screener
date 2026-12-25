# Perp Funding Screener

> Cross-venue perpetual funding rate screener. Auto-updated every 8 hours via GitHub Actions.

<!-- BEGIN:STAMP -->
_Last update: **2026-12-25 06:39 UTC**  ·  Venues: binance · bybit · okx · bitget  ·  Pairs scanned: **1485**_
<!-- END:STAMP -->

Funding rates reveal positioning skew long before price tells the story. When perps trade rich to spot, longs pay shorts — and that flow has a cost of carry that compounds. Cross-venue divergence tells you where positioning is most stretched and where the cheap-borrow / expensive-borrow opportunities live.

This screener pulls every USDT-margined linear perp from four major venues, annualizes the funding rate, and surfaces the extremes.

## Highest annualized funding

Longs are paying the most premium on these markets.

<!-- BEGIN:TOP_HIGH -->
| Rank | Symbol | Venue | Funding (annualized) |
|------|--------|-------|---------------------:|
| 1 | CROSS | bitget | +207.28% |
| 2 | JP225 | okx | +148.97% |
| 3 | CLANKER | bitget | +136.22% |
| 4 | ALCH | bitget | +119.79% |
| 5 | XAN | bitget | +99.43% |
| 6 | SIREN | bitget | +99.10% |
| 7 | ARC | bitget | +98.11% |
| 8 | 龙虾 | bitget | +92.20% |
| 9 | GLM | okx | +90.25% |
| 10 | PONS | bitget | +81.47% |
<!-- END:TOP_HIGH -->

## Lowest annualized funding

Shorts are paying the most premium on these markets — often a contrarian long-bias signal.

<!-- BEGIN:TOP_LOW -->
| Rank | Symbol | Venue | Funding (annualized) |
|------|--------|-------|---------------------:|
| 1 | POWR | bitget | -1321.77% |
| 2 | INIT | okx | -700.34% |
| 3 | BTW | bitget | -508.30% |
| 4 | BTW | okx | -465.90% |
| 5 | DIA | bitget | -281.41% |
| 6 | SUPER | bitget | -243.20% |
| 7 | GALA | okx | -189.36% |
| 8 | RED | bitget | -164.03% |
| 9 | BABY | bitget | -163.26% |
| 10 | TOSHI | bitget | -113.99% |
<!-- END:TOP_LOW -->

## Biggest cross-venue spreads

Same symbol, different venue. Large spreads can indicate routing inefficiency, liquidity asymmetry, or a venue-specific position dislocation. Not a direct arbitrage signal — but the starting point for further analysis.

<!-- BEGIN:TOP_SPREADS -->
| Rank | Symbol | Spread | High venue | High rate | Low venue | Low rate |
|------|--------|-------:|------------|----------:|-----------|---------:|
| 1 | INIT | +767.90% | bitget | +67.56% | okx | -700.34% |
| 2 | JP225 | +148.97% | okx | +148.97% | bitget | +0.00% |
| 3 | GLM | +84.77% | okx | +90.25% | bitget | +5.47% |
| 4 | GALA | +83.58% | bitget | -105.78% | okx | -189.36% |
| 5 | BABY | +76.88% | okx | -86.38% | bitget | -163.26% |
| 6 | PONS | +73.59% | bitget | +81.47% | okx | +7.88% |
| 7 | SAMSUNG | +64.31% | bitget | +0.00% | okx | -64.31% |
| 8 | BARD | +62.88% | bitget | -19.38% | okx | -82.26% |
| 9 | APR | +62.80% | okx | +68.27% | bitget | +5.47% |
| 10 | IRYS | +61.56% | bitget | +72.82% | okx | +11.26% |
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
