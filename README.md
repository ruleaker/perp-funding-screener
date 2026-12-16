# Perp Funding Screener

> Cross-venue perpetual funding rate screener. Auto-updated every 8 hours via GitHub Actions.

<!-- BEGIN:STAMP -->
_Last update: **2026-12-16 03:50 UTC**  ·  Venues: binance · bybit · okx · bitget  ·  Pairs scanned: **1477**_
<!-- END:STAMP -->

Funding rates reveal positioning skew long before price tells the story. When perps trade rich to spot, longs pay shorts — and that flow has a cost of carry that compounds. Cross-venue divergence tells you where positioning is most stretched and where the cheap-borrow / expensive-borrow opportunities live.

This screener pulls every USDT-margined linear perp from four major venues, annualizes the funding rate, and surfaces the extremes.

## Highest annualized funding

Longs are paying the most premium on these markets.

<!-- BEGIN:TOP_HIGH -->
| Rank | Symbol | Venue | Funding (annualized) |
|------|--------|-------|---------------------:|
| 1 | H100 | okx | +606.54% |
| 2 | AMDL | bitget | +372.30% |
| 3 | KIA | bitget | +274.41% |
| 4 | MSTU | bitget | +213.74% |
| 5 | SSBIOLOGICS | bitget | +197.98% |
| 6 | KAKAO | bitget | +186.15% |
| 7 | DOOSBOT | bitget | +184.51% |
| 8 | WDC | bitget | +180.68% |
| 9 | ASX | bitget | +129.98% |
| 10 | LYTE | bitget | +128.33% |
<!-- END:TOP_HIGH -->

## Lowest annualized funding

Shorts are paying the most premium on these markets — often a contrarian long-bias signal.

<!-- BEGIN:TOP_LOW -->
| Rank | Symbol | Venue | Funding (annualized) |
|------|--------|-------|---------------------:|
| 1 | CFG | bitget | -854.32% |
| 2 | WUXIBIO | okx | -746.13% |
| 3 | SKDD | bitget | -600.50% |
| 4 | VTHO | bitget | -567.43% |
| 5 | VICR | okx | -506.20% |
| 6 | FLY | okx | -496.17% |
| 7 | ARK | bitget | -390.04% |
| 8 | BANK | bitget | -378.87% |
| 9 | BTW | okx | -352.52% |
| 10 | FRAX | bitget | -340.76% |
<!-- END:TOP_LOW -->

## Biggest cross-venue spreads

Same symbol, different venue. Large spreads can indicate routing inefficiency, liquidity asymmetry, or a venue-specific position dislocation. Not a direct arbitrage signal — but the starting point for further analysis.

<!-- BEGIN:TOP_SPREADS -->
| Rank | Symbol | Spread | High venue | High rate | Low venue | Low rate |
|------|--------|-------:|------------|----------:|-----------|---------:|
| 1 | H100 | +601.06% | okx | +606.54% | bitget | +5.47% |
| 2 | FLY | +496.17% | bitget | +0.00% | okx | -496.17% |
| 3 | AMDL | +372.30% | bitget | +372.30% | okx | +0.00% |
| 4 | SKDD | +364.73% | okx | -235.76% | bitget | -600.50% |
| 5 | BTW | +263.82% | bitget | -88.69% | okx | -352.52% |
| 6 | SPCH | +249.78% | bitget | +0.00% | okx | -249.78% |
| 7 | EWZS | +244.89% | bitget | +0.00% | okx | -244.89% |
| 8 | ISRG | +222.58% | bitget | +0.00% | okx | -222.58% |
| 9 | EIDO | +222.55% | bitget | +0.00% | okx | -222.55% |
| 10 | TSEM | +219.59% | bitget | -86.40% | okx | -305.98% |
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
