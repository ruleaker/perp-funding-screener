# Perp Funding Screener

> Cross-venue perpetual funding rate screener. Auto-updated every 8 hours via GitHub Actions.

<!-- BEGIN:STAMP -->
_Last update: **2026-12-19 14:26 UTC**  ·  Venues: binance · bybit · okx · bitget  ·  Pairs scanned: **1478**_
<!-- END:STAMP -->

Funding rates reveal positioning skew long before price tells the story. When perps trade rich to spot, longs pay shorts — and that flow has a cost of carry that compounds. Cross-venue divergence tells you where positioning is most stretched and where the cheap-borrow / expensive-borrow opportunities live.

This screener pulls every USDT-margined linear perp from four major venues, annualizes the funding rate, and surfaces the extremes.

## Highest annualized funding

Longs are paying the most premium on these markets.

<!-- BEGIN:TOP_HIGH -->
| Rank | Symbol | Venue | Funding (annualized) |
|------|--------|-------|---------------------:|
| 1 | JELLYJELLY | okx | +171.11% |
| 2 | TRUTH | okx | +153.90% |
| 3 | SIREN | bitget | +128.01% |
| 4 | BEAT | okx | +95.65% |
| 5 | JCT | bitget | +81.03% |
| 6 | JCT | okx | +80.62% |
| 7 | SONIC | bitget | +75.23% |
| 8 | KGEN | okx | +72.93% |
| 9 | CT | bitget | +66.03% |
| 10 | 0G | okx | +65.75% |
<!-- END:TOP_HIGH -->

## Lowest annualized funding

Shorts are paying the most premium on these markets — often a contrarian long-bias signal.

<!-- BEGIN:TOP_LOW -->
| Rank | Symbol | Venue | Funding (annualized) |
|------|--------|-------|---------------------:|
| 1 | BTW | okx | -668.26% |
| 2 | BARD | okx | -478.68% |
| 3 | O | bitget | -415.11% |
| 4 | O | okx | -413.76% |
| 5 | AXIS | bitget | -408.33% |
| 6 | STRN | okx | -366.60% |
| 7 | INIT | okx | -309.06% |
| 8 | INIT | bitget | -288.86% |
| 9 | EGLD | bitget | -268.06% |
| 10 | CP | bitget | -213.42% |
<!-- END:TOP_LOW -->

## Biggest cross-venue spreads

Same symbol, different venue. Large spreads can indicate routing inefficiency, liquidity asymmetry, or a venue-specific position dislocation. Not a direct arbitrage signal — but the starting point for further analysis.

<!-- BEGIN:TOP_SPREADS -->
| Rank | Symbol | Spread | High venue | High rate | Low venue | Low rate |
|------|--------|-------:|------------|----------:|-----------|---------:|
| 1 | BTW | +508.94% | bitget | -159.32% | okx | -668.26% |
| 2 | BARD | +300.41% | bitget | -178.27% | okx | -478.68% |
| 3 | AXIS | +255.19% | okx | -153.13% | bitget | -408.33% |
| 4 | EGLD | +183.64% | okx | -84.41% | bitget | -268.06% |
| 5 | BAND | +165.93% | okx | -10.91% | bitget | -176.84% |
| 6 | GALA | +98.15% | bitget | -30.77% | okx | -128.92% |
| 7 | CP | +97.25% | okx | -116.17% | bitget | -213.42% |
| 8 | BEAT | +90.18% | okx | +95.65% | bitget | +5.47% |
| 9 | NOT | +89.85% | bitget | -105.67% | okx | -195.52% |
| 10 | H100 | +83.54% | bitget | +5.47% | okx | -78.07% |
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
