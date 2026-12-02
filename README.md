# Perp Funding Screener

> Cross-venue perpetual funding rate screener. Auto-updated every 8 hours via GitHub Actions.

<!-- BEGIN:STAMP -->
_Last update: **2026-12-02 05:58 UTC**  ·  Venues: binance · bybit · okx · bitget  ·  Pairs scanned: **1445**_
<!-- END:STAMP -->

Funding rates reveal positioning skew long before price tells the story. When perps trade rich to spot, longs pay shorts — and that flow has a cost of carry that compounds. Cross-venue divergence tells you where positioning is most stretched and where the cheap-borrow / expensive-borrow opportunities live.

This screener pulls every USDT-margined linear perp from four major venues, annualizes the funding rate, and surfaces the extremes.

## Highest annualized funding

Longs are paying the most premium on these markets.

<!-- BEGIN:TOP_HIGH -->
| Rank | Symbol | Venue | Funding (annualized) |
|------|--------|-------|---------------------:|
| 1 | CGNX | okx | +243.61% |
| 2 | XIAOMI | okx | +205.09% |
| 3 | XIAOMI | bitget | +136.88% |
| 4 | BYD | bitget | +100.19% |
| 5 | SKDD | bitget | +96.91% |
| 6 | MEITUAN | bitget | +78.51% |
| 7 | KR200 | okx | +67.84% |
| 8 | TRIA | okx | +64.67% |
| 9 | INFY | bitget | +64.50% |
| 10 | AEHR | okx | +61.87% |
<!-- END:TOP_HIGH -->

## Lowest annualized funding

Shorts are paying the most premium on these markets — often a contrarian long-bias signal.

<!-- BEGIN:TOP_LOW -->
| Rank | Symbol | Venue | Funding (annualized) |
|------|--------|-------|---------------------:|
| 1 | EWZS | okx | -1095.00% |
| 2 | BARD | okx | -1016.94% |
| 3 | BARD | bitget | -886.29% |
| 4 | BERA | okx | -832.12% |
| 5 | BERA | bitget | -814.24% |
| 6 | UNITREE | okx | -712.54% |
| 7 | QTUM | bitget | -511.26% |
| 8 | WUXIBIO | okx | -446.65% |
| 9 | UNITREE | bitget | -387.74% |
| 10 | EUL | bitget | -368.80% |
<!-- END:TOP_LOW -->

## Biggest cross-venue spreads

Same symbol, different venue. Large spreads can indicate routing inefficiency, liquidity asymmetry, or a venue-specific position dislocation. Not a direct arbitrage signal — but the starting point for further analysis.

<!-- BEGIN:TOP_SPREADS -->
| Rank | Symbol | Spread | High venue | High rate | Low venue | Low rate |
|------|--------|-------:|------------|----------:|-----------|---------:|
| 1 | EWZS | +1095.00% | bitget | +0.00% | okx | -1095.00% |
| 2 | UNITREE | +324.80% | bitget | -387.74% | okx | -712.54% |
| 3 | QTUM | +260.80% | okx | -250.46% | bitget | -511.26% |
| 4 | CGNX | +243.61% | okx | +243.61% | bitget | +0.00% |
| 5 | BLUR | +191.87% | bitget | -57.82% | okx | -249.69% |
| 6 | NAVER | +156.01% | okx | -186.29% | bitget | -342.30% |
| 7 | BRKB | +153.67% | bitget | +0.00% | okx | -153.67% |
| 8 | BARD | +130.65% | bitget | -886.29% | okx | -1016.94% |
| 9 | BOT | +119.90% | bitget | -2.52% | okx | -122.42% |
| 10 | QNT | +107.81% | bitget | +10.95% | okx | -96.86% |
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
