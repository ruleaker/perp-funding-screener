# Perp Funding Screener

> Cross-venue perpetual funding rate screener. Auto-updated every 8 hours via GitHub Actions.

<!-- BEGIN:STAMP -->
_Last update: **2026-12-27 06:13 UTC**  ·  Venues: binance · bybit · okx · bitget  ·  Pairs scanned: **1485**_
<!-- END:STAMP -->

Funding rates reveal positioning skew long before price tells the story. When perps trade rich to spot, longs pay shorts — and that flow has a cost of carry that compounds. Cross-venue divergence tells you where positioning is most stretched and where the cheap-borrow / expensive-borrow opportunities live.

This screener pulls every USDT-margined linear perp from four major venues, annualizes the funding rate, and surfaces the extremes.

## Highest annualized funding

Longs are paying the most premium on these markets.

<!-- BEGIN:TOP_HIGH -->
| Rank | Symbol | Venue | Funding (annualized) |
|------|--------|-------|---------------------:|
| 1 | H100 | okx | +378.29% |
| 2 | CROSS | bitget | +189.65% |
| 3 | APR | okx | +127.05% |
| 4 | ALCH | bitget | +124.83% |
| 5 | SOON | okx | +107.00% |
| 6 | FOLKS | bitget | +99.64% |
| 7 | ARIA | bitget | +80.26% |
| 8 | LUMIA | bitget | +78.84% |
| 9 | MELANIA | bitget | +77.96% |
| 10 | SIREN | bitget | +62.74% |
<!-- END:TOP_HIGH -->

## Lowest annualized funding

Shorts are paying the most premium on these markets — often a contrarian long-bias signal.

<!-- BEGIN:TOP_LOW -->
| Rank | Symbol | Venue | Funding (annualized) |
|------|--------|-------|---------------------:|
| 1 | ID | bitget | -1085.80% |
| 2 | NVD | okx | -706.86% |
| 3 | INIT | okx | -690.78% |
| 4 | SAHARA | bitget | -606.08% |
| 5 | BIGTIME | bitget | -551.22% |
| 6 | BIGTIME | okx | -523.39% |
| 7 | AI | okx | -328.20% |
| 8 | SAHARA | okx | -310.02% |
| 9 | ERA | bitget | -297.73% |
| 10 | BARD | okx | -272.18% |
<!-- END:TOP_LOW -->

## Biggest cross-venue spreads

Same symbol, different venue. Large spreads can indicate routing inefficiency, liquidity asymmetry, or a venue-specific position dislocation. Not a direct arbitrage signal — but the starting point for further analysis.

<!-- BEGIN:TOP_SPREADS -->
| Rank | Symbol | Spread | High venue | High rate | Low venue | Low rate |
|------|--------|-------:|------------|----------:|-----------|---------:|
| 1 | INIT | +734.47% | bitget | +43.69% | okx | -690.78% |
| 2 | NVD | +706.86% | bitget | +0.00% | okx | -706.86% |
| 3 | H100 | +372.82% | okx | +378.29% | bitget | +5.47% |
| 4 | SAHARA | +296.06% | okx | -310.02% | bitget | -606.08% |
| 5 | BARD | +195.96% | bitget | -76.21% | okx | -272.18% |
| 6 | BTW | +153.64% | bitget | -108.30% | okx | -261.93% |
| 7 | ME | +152.94% | okx | -10.54% | bitget | -163.48% |
| 8 | APR | +121.57% | okx | +127.05% | bitget | +5.47% |
| 9 | METIS | +116.79% | bitget | +5.47% | okx | -111.31% |
| 10 | ANIME | +113.98% | bitget | -118.92% | okx | -232.90% |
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
