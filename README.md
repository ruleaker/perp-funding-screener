# Perp Funding Screener

> Cross-venue perpetual funding rate screener. Auto-updated every 8 hours via GitHub Actions.

<!-- BEGIN:STAMP -->
_Last update: **2026-12-03 10:26 UTC**  ·  Venues: binance · bybit · okx · bitget  ·  Pairs scanned: **1457**_
<!-- END:STAMP -->

Funding rates reveal positioning skew long before price tells the story. When perps trade rich to spot, longs pay shorts — and that flow has a cost of carry that compounds. Cross-venue divergence tells you where positioning is most stretched and where the cheap-borrow / expensive-borrow opportunities live.

This screener pulls every USDT-margined linear perp from four major venues, annualizes the funding rate, and surfaces the extremes.

## Highest annualized funding

Longs are paying the most premium on these markets.

<!-- BEGIN:TOP_HIGH -->
| Rank | Symbol | Venue | Funding (annualized) |
|------|--------|-------|---------------------:|
| 1 | ILMN | okx | +700.30% |
| 2 | H100 | okx | +513.66% |
| 3 | SPIR | bitget | +410.95% |
| 4 | QNTSTOCK | bitget | +237.62% |
| 5 | NET | bitget | +210.46% |
| 6 | XNDU | bitget | +206.96% |
| 7 | SHLD | okx | +199.70% |
| 8 | PANW | bitget | +175.42% |
| 9 | URNM | okx | +157.15% |
| 10 | XMR | bitget | +142.79% |
<!-- END:TOP_HIGH -->

## Lowest annualized funding

Shorts are paying the most premium on these markets — often a contrarian long-bias signal.

<!-- BEGIN:TOP_LOW -->
| Rank | Symbol | Venue | Funding (annualized) |
|------|--------|-------|---------------------:|
| 1 | ARQQ | bitget | -1095.00% |
| 2 | BNC | bitget | -909.29% |
| 3 | MEME | okx | -760.78% |
| 4 | MEME | bitget | -748.98% |
| 5 | MSTU | bitget | -664.23% |
| 6 | FWDI | bitget | -570.60% |
| 7 | CYPH | bitget | -550.13% |
| 8 | MINIMAX | okx | -513.42% |
| 9 | MINIMAX | bitget | -450.81% |
| 10 | VANA | okx | -410.74% |
<!-- END:TOP_LOW -->

## Biggest cross-venue spreads

Same symbol, different venue. Large spreads can indicate routing inefficiency, liquidity asymmetry, or a venue-specific position dislocation. Not a direct arbitrage signal — but the starting point for further analysis.

<!-- BEGIN:TOP_SPREADS -->
| Rank | Symbol | Spread | High venue | High rate | Low venue | Low rate |
|------|--------|-------:|------------|----------:|-----------|---------:|
| 1 | MSTU | +697.87% | okx | +33.64% | bitget | -664.23% |
| 2 | FWDI | +567.59% | okx | -3.01% | bitget | -570.60% |
| 3 | CYPH | +550.13% | okx | +0.00% | bitget | -550.13% |
| 4 | H100 | +508.19% | okx | +513.66% | bitget | +5.47% |
| 5 | VANA | +318.54% | bitget | -92.20% | okx | -410.74% |
| 6 | NET | +210.46% | bitget | +210.46% | okx | +0.00% |
| 7 | PANW | +175.42% | bitget | +175.42% | okx | +0.00% |
| 8 | EWZS | +159.13% | bitget | +0.00% | okx | -159.13% |
| 9 | URNM | +157.15% | okx | +157.15% | bitget | +0.00% |
| 10 | SECZ | +130.09% | okx | +0.00% | bitget | -130.09% |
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
