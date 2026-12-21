# Perp Funding Screener

> Cross-venue perpetual funding rate screener. Auto-updated every 8 hours via GitHub Actions.

<!-- BEGIN:STAMP -->
_Last update: **2026-12-21 18:02 UTC**  ·  Venues: binance · bybit · okx · bitget  ·  Pairs scanned: **1480**_
<!-- END:STAMP -->

Funding rates reveal positioning skew long before price tells the story. When perps trade rich to spot, longs pay shorts — and that flow has a cost of carry that compounds. Cross-venue divergence tells you where positioning is most stretched and where the cheap-borrow / expensive-borrow opportunities live.

This screener pulls every USDT-margined linear perp from four major venues, annualizes the funding rate, and surfaces the extremes.

## Highest annualized funding

Longs are paying the most premium on these markets.

<!-- BEGIN:TOP_HIGH -->
| Rank | Symbol | Venue | Funding (annualized) |
|------|--------|-------|---------------------:|
| 1 | INIT | okx | +416.14% |
| 2 | ANDD | bitget | +254.48% |
| 3 | WUXIBIO | okx | +195.79% |
| 4 | CLANKER | bitget | +130.31% |
| 5 | SQQQ | bitget | +96.03% |
| 6 | EIDO | okx | +85.58% |
| 7 | ANDD | okx | +79.40% |
| 8 | 哈基米 | bitget | +72.93% |
| 9 | PONS | bitget | +67.67% |
| 10 | BILL | okx | +63.48% |
<!-- END:TOP_HIGH -->

## Lowest annualized funding

Shorts are paying the most premium on these markets — often a contrarian long-bias signal.

<!-- BEGIN:TOP_LOW -->
| Rank | Symbol | Venue | Funding (annualized) |
|------|--------|-------|---------------------:|
| 1 | MANTRA | bitget | -1038.28% |
| 2 | KAT | okx | -721.75% |
| 3 | STRN | okx | -532.29% |
| 4 | KAT | bitget | -375.58% |
| 5 | INIT | bitget | -370.00% |
| 6 | HUMA | okx | -253.42% |
| 7 | HUMA | bitget | -246.81% |
| 8 | CNPY | okx | -229.84% |
| 9 | EGLD | bitget | -228.64% |
| 10 | BARD | okx | -181.87% |
<!-- END:TOP_LOW -->

## Biggest cross-venue spreads

Same symbol, different venue. Large spreads can indicate routing inefficiency, liquidity asymmetry, or a venue-specific position dislocation. Not a direct arbitrage signal — but the starting point for further analysis.

<!-- BEGIN:TOP_SPREADS -->
| Rank | Symbol | Spread | High venue | High rate | Low venue | Low rate |
|------|--------|-------:|------------|----------:|-----------|---------:|
| 1 | INIT | +786.15% | okx | +416.14% | bitget | -370.00% |
| 2 | KAT | +346.17% | bitget | -375.58% | okx | -721.75% |
| 3 | SQQQ | +186.24% | bitget | +96.03% | okx | -90.21% |
| 4 | ANDD | +175.08% | bitget | +254.48% | okx | +79.40% |
| 5 | BARD | +134.56% | bitget | -47.30% | okx | -181.87% |
| 6 | ROBO | +132.96% | bitget | +5.47% | okx | -127.49% |
| 7 | EGLD | +119.03% | okx | -109.61% | bitget | -228.64% |
| 8 | BTW | +103.52% | bitget | -45.55% | okx | -149.08% |
| 9 | H100 | +93.86% | bitget | +5.47% | okx | -88.38% |
| 10 | EIDO | +85.58% | okx | +85.58% | bitget | +0.00% |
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
