# Perp Funding Screener

> Cross-venue perpetual funding rate screener. Auto-updated every 8 hours via GitHub Actions.

<!-- BEGIN:STAMP -->
_Last update: **2026-12-30 06:57 UTC**  ·  Venues: binance · bybit · okx · bitget  ·  Pairs scanned: **1484**_
<!-- END:STAMP -->

Funding rates reveal positioning skew long before price tells the story. When perps trade rich to spot, longs pay shorts — and that flow has a cost of carry that compounds. Cross-venue divergence tells you where positioning is most stretched and where the cheap-borrow / expensive-borrow opportunities live.

This screener pulls every USDT-margined linear perp from four major venues, annualizes the funding rate, and surfaces the extremes.

## Highest annualized funding

Longs are paying the most premium on these markets.

<!-- BEGIN:TOP_HIGH -->
| Rank | Symbol | Venue | Funding (annualized) |
|------|--------|-------|---------------------:|
| 1 | KBLAMINATES | okx | +211.74% |
| 2 | EQT | okx | +176.80% |
| 3 | SAMSUNGEM | bitget | +168.19% |
| 4 | ZHONGJI | bitget | +161.51% |
| 5 | ZHONGJI | okx | +159.41% |
| 6 | GIGADEVICE | bitget | +154.18% |
| 7 | ZCSH | bitget | +153.30% |
| 8 | GPRO | okx | +152.90% |
| 9 | ACU | okx | +137.22% |
| 10 | CELR | bitget | +128.77% |
<!-- END:TOP_HIGH -->

## Lowest annualized funding

Shorts are paying the most premium on these markets — often a contrarian long-bias signal.

<!-- BEGIN:TOP_LOW -->
| Rank | Symbol | Venue | Funding (annualized) |
|------|--------|-------|---------------------:|
| 1 | H100 | okx | -925.71% |
| 2 | FRAX | bitget | -562.28% |
| 3 | CYPH | okx | -440.08% |
| 4 | YB | okx | -419.80% |
| 5 | EWZS | okx | -372.45% |
| 6 | JD | okx | -323.37% |
| 7 | FLY | okx | -236.12% |
| 8 | YB | bitget | -225.24% |
| 9 | O | okx | -221.35% |
| 10 | BTW | okx | -189.48% |
<!-- END:TOP_LOW -->

## Biggest cross-venue spreads

Same symbol, different venue. Large spreads can indicate routing inefficiency, liquidity asymmetry, or a venue-specific position dislocation. Not a direct arbitrage signal — but the starting point for further analysis.

<!-- BEGIN:TOP_SPREADS -->
| Rank | Symbol | Spread | High venue | High rate | Low venue | Low rate |
|------|--------|-------:|------------|----------:|-----------|---------:|
| 1 | H100 | +931.18% | bitget | +5.47% | okx | -925.71% |
| 2 | CYPH | +536.99% | bitget | +96.91% | okx | -440.08% |
| 3 | EWZS | +372.45% | bitget | +0.00% | okx | -372.45% |
| 4 | JD | +323.37% | bitget | +0.00% | okx | -323.37% |
| 5 | CRML | +244.11% | bitget | +100.52% | okx | -143.59% |
| 6 | FLY | +236.12% | bitget | +0.00% | okx | -236.12% |
| 7 | YB | +194.56% | bitget | -225.24% | okx | -419.80% |
| 8 | BTW | +190.90% | bitget | +1.42% | okx | -189.48% |
| 9 | EQT | +176.80% | okx | +176.80% | bitget | +0.00% |
| 10 | JP225 | +174.69% | okx | +18.43% | bitget | -156.26% |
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
