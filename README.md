# Perp Funding Screener

> Cross-venue perpetual funding rate screener. Auto-updated every 8 hours via GitHub Actions.

<!-- BEGIN:STAMP -->
_Last update: **2026-12-27 15:30 UTC**  ·  Venues: binance · bybit · okx · bitget  ·  Pairs scanned: **1485**_
<!-- END:STAMP -->

Funding rates reveal positioning skew long before price tells the story. When perps trade rich to spot, longs pay shorts — and that flow has a cost of carry that compounds. Cross-venue divergence tells you where positioning is most stretched and where the cheap-borrow / expensive-borrow opportunities live.

This screener pulls every USDT-margined linear perp from four major venues, annualizes the funding rate, and surfaces the extremes.

## Highest annualized funding

Longs are paying the most premium on these markets.

<!-- BEGIN:TOP_HIGH -->
| Rank | Symbol | Venue | Funding (annualized) |
|------|--------|-------|---------------------:|
| 1 | KBLAMINATES | okx | +313.11% |
| 2 | ARC | bitget | +296.20% |
| 3 | CROSS | bitget | +154.39% |
| 4 | 哈基米 | bitget | +107.97% |
| 5 | ARIA | bitget | +93.95% |
| 6 | MELANIA | bitget | +85.41% |
| 7 | SAMSUNG | okx | +74.34% |
| 8 | INIT | bitget | +63.84% |
| 9 | CT | bitget | +58.69% |
| 10 | 牛来 | bitget | +54.97% |
<!-- END:TOP_HIGH -->

## Lowest annualized funding

Shorts are paying the most premium on these markets — often a contrarian long-bias signal.

<!-- BEGIN:TOP_LOW -->
| Rank | Symbol | Venue | Funding (annualized) |
|------|--------|-------|---------------------:|
| 1 | SAHARA | bitget | -1325.61% |
| 2 | ID | bitget | -941.04% |
| 3 | SAHARA | okx | -658.93% |
| 4 | DYM | bitget | -549.58% |
| 5 | HOLO | bitget | -472.05% |
| 6 | INIT | okx | -458.62% |
| 7 | MIRA | bitget | -355.77% |
| 8 | BIGTIME | bitget | -198.19% |
| 9 | BIGTIME | okx | -191.75% |
| 10 | BTW | okx | -145.45% |
<!-- END:TOP_LOW -->

## Biggest cross-venue spreads

Same symbol, different venue. Large spreads can indicate routing inefficiency, liquidity asymmetry, or a venue-specific position dislocation. Not a direct arbitrage signal — but the starting point for further analysis.

<!-- BEGIN:TOP_SPREADS -->
| Rank | Symbol | Spread | High venue | High rate | Low venue | Low rate |
|------|--------|-------:|------------|----------:|-----------|---------:|
| 1 | SAHARA | +666.68% | okx | -658.93% | bitget | -1325.61% |
| 2 | INIT | +522.46% | bitget | +63.84% | okx | -458.62% |
| 3 | O | +96.33% | bitget | -10.18% | okx | -106.52% |
| 4 | H100 | +95.28% | bitget | +5.47% | okx | -89.81% |
| 5 | CRO | +90.16% | bitget | +10.95% | okx | -79.21% |
| 6 | MANA | +79.30% | bitget | +7.45% | okx | -71.86% |
| 7 | BTW | +77.99% | bitget | -67.45% | okx | -145.45% |
| 8 | SAMSUNG | +74.34% | okx | +74.34% | bitget | +0.00% |
| 9 | ME | +73.03% | okx | -34.17% | bitget | -107.20% |
| 10 | GRT | +68.19% | bitget | +10.95% | okx | -57.24% |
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
