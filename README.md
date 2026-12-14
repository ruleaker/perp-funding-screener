# Perp Funding Screener

> Cross-venue perpetual funding rate screener. Auto-updated every 8 hours via GitHub Actions.

<!-- BEGIN:STAMP -->
_Last update: **2026-12-14 06:36 UTC**  ·  Venues: binance · bybit · okx · bitget  ·  Pairs scanned: **1475**_
<!-- END:STAMP -->

Funding rates reveal positioning skew long before price tells the story. When perps trade rich to spot, longs pay shorts — and that flow has a cost of carry that compounds. Cross-venue divergence tells you where positioning is most stretched and where the cheap-borrow / expensive-borrow opportunities live.

This screener pulls every USDT-margined linear perp from four major venues, annualizes the funding rate, and surfaces the extremes.

## Highest annualized funding

Longs are paying the most premium on these markets.

<!-- BEGIN:TOP_HIGH -->
| Rank | Symbol | Venue | Funding (annualized) |
|------|--------|-------|---------------------:|
| 1 | H100 | okx | +814.94% |
| 2 | CGNX | okx | +649.91% |
| 3 | VICR | okx | +504.48% |
| 4 | HUT | okx | +272.19% |
| 5 | CYPH | bitget | +205.20% |
| 6 | SKDD | bitget | +192.94% |
| 7 | OFC | okx | +124.54% |
| 8 | ANDD | bitget | +114.10% |
| 9 | TSEM | okx | +100.61% |
| 10 | LRCX | bitget | +90.99% |
<!-- END:TOP_HIGH -->

## Lowest annualized funding

Shorts are paying the most premium on these markets — often a contrarian long-bias signal.

<!-- BEGIN:TOP_LOW -->
| Rank | Symbol | Venue | Funding (annualized) |
|------|--------|-------|---------------------:|
| 1 | CFX | bitget | -706.17% |
| 2 | CFX | okx | -540.67% |
| 3 | KAIA | bitget | -540.27% |
| 4 | FLY | okx | -496.22% |
| 5 | BTW | okx | -456.91% |
| 6 | EWT | okx | -413.07% |
| 7 | NAVER | bitget | -399.46% |
| 8 | TAIKO | bitget | -394.75% |
| 9 | NES | okx | -379.44% |
| 10 | LGELECTRONICS | bitget | -376.13% |
<!-- END:TOP_LOW -->

## Biggest cross-venue spreads

Same symbol, different venue. Large spreads can indicate routing inefficiency, liquidity asymmetry, or a venue-specific position dislocation. Not a direct arbitrage signal — but the starting point for further analysis.

<!-- BEGIN:TOP_SPREADS -->
| Rank | Symbol | Spread | High venue | High rate | Low venue | Low rate |
|------|--------|-------:|------------|----------:|-----------|---------:|
| 1 | H100 | +809.47% | okx | +814.94% | bitget | +5.47% |
| 2 | CGNX | +649.91% | okx | +649.91% | bitget | +0.00% |
| 3 | FLY | +496.22% | bitget | +0.00% | okx | -496.22% |
| 4 | BTW | +329.56% | bitget | -127.35% | okx | -456.91% |
| 5 | SKDD | +293.40% | bitget | +192.94% | okx | -100.46% |
| 6 | HUT | +272.19% | okx | +272.19% | bitget | +0.00% |
| 7 | BOT | +231.81% | bitget | +7.77% | okx | -224.03% |
| 8 | EIDO | +208.43% | bitget | +0.00% | okx | -208.43% |
| 9 | GTLB | +207.57% | bitget | +0.00% | okx | -207.57% |
| 10 | CYPH | +205.20% | bitget | +205.20% | okx | +0.00% |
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
