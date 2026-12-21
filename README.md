# Perp Funding Screener

> Cross-venue perpetual funding rate screener. Auto-updated every 8 hours via GitHub Actions.

<!-- BEGIN:STAMP -->
_Last update: **2026-12-21 05:59 UTC**  ·  Venues: binance · bybit · okx · bitget  ·  Pairs scanned: **1478**_
<!-- END:STAMP -->

Funding rates reveal positioning skew long before price tells the story. When perps trade rich to spot, longs pay shorts — and that flow has a cost of carry that compounds. Cross-venue divergence tells you where positioning is most stretched and where the cheap-borrow / expensive-borrow opportunities live.

This screener pulls every USDT-margined linear perp from four major venues, annualizes the funding rate, and surfaces the extremes.

## Highest annualized funding

Longs are paying the most premium on these markets.

<!-- BEGIN:TOP_HIGH -->
| Rank | Symbol | Venue | Funding (annualized) |
|------|--------|-------|---------------------:|
| 1 | H100 | okx | +523.43% |
| 2 | SOXS | bitget | +243.20% |
| 3 | RTXSTOCK | bitget | +201.70% |
| 4 | KIOXIA | okx | +154.32% |
| 5 | TWST | bitget | +142.24% |
| 6 | AMDL | bitget | +132.28% |
| 7 | WUXIBIO | okx | +126.94% |
| 8 | XAN | bitget | +113.66% |
| 9 | TRUST | okx | +112.00% |
| 10 | CLANKER | bitget | +102.38% |
<!-- END:TOP_HIGH -->

## Lowest annualized funding

Shorts are paying the most premium on these markets — often a contrarian long-bias signal.

<!-- BEGIN:TOP_LOW -->
| Rank | Symbol | Venue | Funding (annualized) |
|------|--------|-------|---------------------:|
| 1 | BTW | okx | -658.20% |
| 2 | CYPH | okx | -405.29% |
| 3 | O | bitget | -336.27% |
| 4 | O | okx | -320.01% |
| 5 | INIT | bitget | -289.08% |
| 6 | BIGTIME | okx | -281.65% |
| 7 | BLUR | okx | -263.50% |
| 8 | CKB | bitget | -257.98% |
| 9 | EGLD | bitget | -257.11% |
| 10 | SKUU | bitget | -239.15% |
<!-- END:TOP_LOW -->

## Biggest cross-venue spreads

Same symbol, different venue. Large spreads can indicate routing inefficiency, liquidity asymmetry, or a venue-specific position dislocation. Not a direct arbitrage signal — but the starting point for further analysis.

<!-- BEGIN:TOP_SPREADS -->
| Rank | Symbol | Spread | High venue | High rate | Low venue | Low rate |
|------|--------|-------:|------------|----------:|-----------|---------:|
| 1 | H100 | +517.96% | okx | +523.43% | bitget | +5.47% |
| 2 | BTW | +493.41% | bitget | -164.80% | okx | -658.20% |
| 3 | CYPH | +405.29% | bitget | +0.00% | okx | -405.29% |
| 4 | SOXS | +243.20% | bitget | +243.20% | okx | +0.00% |
| 5 | SOXL | +207.28% | okx | +0.00% | bitget | -207.28% |
| 6 | JP225 | +190.86% | okx | +0.00% | bitget | -190.86% |
| 7 | SKUU | +190.69% | okx | -48.45% | bitget | -239.15% |
| 8 | KIOXIA | +154.32% | okx | +154.32% | bitget | +0.00% |
| 9 | BSP | +150.34% | bitget | +0.00% | okx | -150.34% |
| 10 | RAM | +144.81% | okx | -58.75% | bitget | -203.56% |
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
