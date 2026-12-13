# Perp Funding Screener

> Cross-venue perpetual funding rate screener. Auto-updated every 8 hours via GitHub Actions.

<!-- BEGIN:STAMP -->
_Last update: **2026-12-13 00:21 UTC**  ·  Venues: binance · bybit · okx · bitget  ·  Pairs scanned: **1475**_
<!-- END:STAMP -->

Funding rates reveal positioning skew long before price tells the story. When perps trade rich to spot, longs pay shorts — and that flow has a cost of carry that compounds. Cross-venue divergence tells you where positioning is most stretched and where the cheap-borrow / expensive-borrow opportunities live.

This screener pulls every USDT-margined linear perp from four major venues, annualizes the funding rate, and surfaces the extremes.

## Highest annualized funding

Longs are paying the most premium on these markets.

<!-- BEGIN:TOP_HIGH -->
| Rank | Symbol | Venue | Funding (annualized) |
|------|--------|-------|---------------------:|
| 1 | H100 | okx | +465.93% |
| 2 | EVAA | bitget | +126.58% |
| 3 | EWT | okx | +107.08% |
| 4 | EWY | okx | +101.17% |
| 5 | GRIFFAIN | bitget | +79.94% |
| 6 | TRUTH | okx | +54.85% |
| 7 | POWER | bitget | +47.63% |
| 8 | RIVER | okx | +43.49% |
| 9 | SOON | okx | +39.30% |
| 10 | SIREN | bitget | +39.09% |
<!-- END:TOP_HIGH -->

## Lowest annualized funding

Shorts are paying the most premium on these markets — often a contrarian long-bias signal.

<!-- BEGIN:TOP_LOW -->
| Rank | Symbol | Venue | Funding (annualized) |
|------|--------|-------|---------------------:|
| 1 | BABY | bitget | -379.86% |
| 2 | STRN | okx | -307.12% |
| 3 | NES | okx | -277.15% |
| 4 | BABY | okx | -262.56% |
| 5 | BARD | okx | -205.55% |
| 6 | BARD | bitget | -197.43% |
| 7 | JOE | bitget | -133.59% |
| 8 | ZKC | bitget | -131.40% |
| 9 | WALSIN | bitget | -118.26% |
| 10 | WLFI | okx | -107.08% |
<!-- END:TOP_LOW -->

## Biggest cross-venue spreads

Same symbol, different venue. Large spreads can indicate routing inefficiency, liquidity asymmetry, or a venue-specific position dislocation. Not a direct arbitrage signal — but the starting point for further analysis.

<!-- BEGIN:TOP_SPREADS -->
| Rank | Symbol | Spread | High venue | High rate | Low venue | Low rate |
|------|--------|-------:|------------|----------:|-----------|---------:|
| 1 | H100 | +460.45% | okx | +465.93% | bitget | +5.47% |
| 2 | BABY | +117.29% | okx | -262.56% | bitget | -379.86% |
| 3 | EWT | +107.08% | okx | +107.08% | bitget | +0.00% |
| 4 | EWY | +101.17% | okx | +101.17% | bitget | +0.00% |
| 5 | APE | +88.39% | bitget | -17.08% | okx | -105.47% |
| 6 | GRT | +69.39% | bitget | +8.21% | okx | -61.18% |
| 7 | BAT | +68.23% | bitget | +10.95% | okx | -57.28% |
| 8 | API3 | +64.32% | bitget | +5.47% | okx | -58.85% |
| 9 | KITE | +58.60% | bitget | +5.47% | okx | -53.12% |
| 10 | BAND | +56.17% | okx | +10.95% | bitget | -45.22% |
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
