# Perp Funding Screener

> Cross-venue perpetual funding rate screener. Auto-updated every 8 hours via GitHub Actions.

<!-- BEGIN:STAMP -->
_Last update: **2026-12-01 07:08 UTC**  ·  Venues: binance · bybit · okx · bitget  ·  Pairs scanned: **1445**_
<!-- END:STAMP -->

Funding rates reveal positioning skew long before price tells the story. When perps trade rich to spot, longs pay shorts — and that flow has a cost of carry that compounds. Cross-venue divergence tells you where positioning is most stretched and where the cheap-borrow / expensive-borrow opportunities live.

This screener pulls every USDT-margined linear perp from four major venues, annualizes the funding rate, and surfaces the extremes.

## Highest annualized funding

Longs are paying the most premium on these markets.

<!-- BEGIN:TOP_HIGH -->
| Rank | Symbol | Venue | Funding (annualized) |
|------|--------|-------|---------------------:|
| 1 | H100 | okx | +845.88% |
| 2 | SKDD | bitget | +273.31% |
| 3 | XIAOMI | okx | +209.72% |
| 4 | WUXIBIO | okx | +196.33% |
| 5 | UP | okx | +171.08% |
| 6 | INFY | bitget | +157.24% |
| 7 | MEITUAN | bitget | +152.75% |
| 8 | MEITUAN | okx | +146.43% |
| 9 | AGPU | okx | +134.15% |
| 10 | XIAOMI | bitget | +98.77% |
<!-- END:TOP_HIGH -->

## Lowest annualized funding

Shorts are paying the most premium on these markets — often a contrarian long-bias signal.

<!-- BEGIN:TOP_LOW -->
| Rank | Symbol | Venue | Funding (annualized) |
|------|--------|-------|---------------------:|
| 1 | ACE | bitget | -1457.12% |
| 2 | EUL | bitget | -1390.10% |
| 3 | QTUM | bitget | -644.74% |
| 4 | VANA | okx | -561.50% |
| 5 | VANA | bitget | -537.54% |
| 6 | GAS | okx | -495.61% |
| 7 | GAS | bitget | -479.06% |
| 8 | BERA | okx | -429.48% |
| 9 | NAVER | bitget | -396.61% |
| 10 | BERA | bitget | -381.94% |
<!-- END:TOP_LOW -->

## Biggest cross-venue spreads

Same symbol, different venue. Large spreads can indicate routing inefficiency, liquidity asymmetry, or a venue-specific position dislocation. Not a direct arbitrage signal — but the starting point for further analysis.

<!-- BEGIN:TOP_SPREADS -->
| Rank | Symbol | Spread | High venue | High rate | Low venue | Low rate |
|------|--------|-------:|------------|----------:|-----------|---------:|
| 1 | H100 | +840.40% | okx | +845.88% | bitget | +5.47% |
| 2 | EWZS | +354.63% | bitget | +0.00% | okx | -354.63% |
| 3 | QTUM | +305.44% | okx | -339.29% | bitget | -644.74% |
| 4 | RIVER | +282.40% | bitget | -22.67% | okx | -305.06% |
| 5 | SKDD | +263.54% | bitget | +273.31% | okx | +9.77% |
| 6 | BOT | +225.61% | bitget | +0.00% | okx | -225.61% |
| 7 | BWET | +192.10% | bitget | +0.00% | okx | -192.10% |
| 8 | APLD | +166.93% | bitget | -74.46% | okx | -241.39% |
| 9 | HUT | +161.03% | bitget | +0.00% | okx | -161.03% |
| 10 | UNITREE | +152.37% | bitget | -149.80% | okx | -302.17% |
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
