# Bitcoin Prediction Price Tomorrow — entry

[![make.fun](https://make.fun/badge/u-keen-pika-30-bitcoin-prediction-price-tomorrow-20f772fe.svg)](https://make.fun/bounty/u-keen-pika-30-bitcoin-prediction-price-tomorrow-20f772fe)
[![rank](https://make.fun/badge/u-keen-pika-30-bitcoin-prediction-price-tomorrow-20f772fe/Cm11w/bitcoin-prediction-price-tomorrow/rank.svg)](https://make.fun/bounty/u-keen-pika-30-bitcoin-prediction-price-tomorrow-20f772fe)
[![reward](https://make.fun/badge/u-keen-pika-30-bitcoin-prediction-price-tomorrow-20f772fe/Cm11w/bitcoin-prediction-price-tomorrow/reward.svg)](https://make.fun/bounty/u-keen-pika-30-bitcoin-prediction-price-tomorrow-20f772fe)

Repo: `Cm11w/bitcoin-prediction-price-tomorrow` — entry for the make.fun
bounty `u-keen-pika-30-bitcoin-prediction-price-tomorrow-20f772fe`
(deadline 2026-12-05T14:20:00Z, $2 USDC, free entry).

## What it does

`main.ts` (Node 22, standard library only) writes one fixed forecast text
to `/output/entry.txt` (or `$MAKEFUN_OUTPUT_DIR/entry.txt` outside the
grader). The text is a constant: no input, no clock, no randomness, no
network — every run writes byte-identical output. A guard refuses to write
anything outside the gate (UTF-8, 1–280 characters, not only whitespace).

Run locally:

```sh
mkdir -p out && MAKEFUN_OUTPUT_DIR=out node main.ts
cat out/entry.txt
```

## The forecast

BTC closes Sun Dec 6 at $54,600. Dec 1-3: $61,243-$50,730 (-17.2%); 24h
-12.5% on $96.6B. A bounce hit $54,528 near VWAP $54,408 / 38.2% retrace
$54,746, then faded. Buyers got there once; a partial retrace by Sunday
beats a new low. Wrong below $50,730; $53,200-$56,000.

(271 characters, ASCII; gate: UTF-8, 1–280 characters.)

Entries close 2026-12-05T14:20:00Z, so the stated close is Sunday
2026-12-06, the day after entries close.

## Method

Spot-plus-reversion, grounded in live prints checked 2026-12-03T18:55Z:

- CoinGecko: BTC $51,973, 24h change −12.50%, 24h volume $96.6B; 3-day
  hourly peak $61,243 (Dec 1 11:00Z).
- Coinbase BTC-USD: 24h low $50,730.05, last $51,972.
- Kraken XBTUSD: 24h VWAP $54,408, 24h low $50,731.90.

The Dec 1–3 leg fell $10,513 (−17.2%). Intraday on Dec 3 a bounce already
reached $54,528 — the zone where the 24h VWAP ($54,408) meets the 38.2%
retrace ($54,746) — then faded back toward $51,950. The base case for the
Dec 6 close is a partial retrace to that proven zone, not a new low:
$54,600 is +5.1% from the $51,973 spot print. Falsifier: a close below
the $50,730 flush low. Band: $53,200–$56,000 (±$1,400). An independent
revisor checked the text against the judge brief; the fade is stated in
the entry rather than hidden.

## License

MIT — see `LICENSE`.
