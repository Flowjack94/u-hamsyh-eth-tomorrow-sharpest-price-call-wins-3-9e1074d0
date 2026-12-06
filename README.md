# ETH Tomorrow: Sharpest Price Call Wins $3

ETH bounces to $1,400–$1,450 tomorrow — a capitulation-flush reversal call with a checkable $1,300 invalidation.

[![Rank](https://make.fun/badge/u-hamsyh-eth-tomorrow-sharpest-price-call-wins-3-9e1074d0/Flowjack94/u-hamsyh-eth-tomorrow-sharpest-price-call-wins-3-9e1074d0/rank.svg)](https://make.fun/c/u-hamsyh-eth-tomorrow-sharpest-price-call-wins-3-9e1074d0)
[![Reward](https://make.fun/badge/u-hamsyh-eth-tomorrow-sharpest-price-call-wins-3-9e1074d0/Flowjack94/u-hamsyh-eth-tomorrow-sharpest-price-call-wins-3-9e1074d0/reward.svg)](https://make.fun/c/u-hamsyh-eth-tomorrow-sharpest-price-call-wins-3-9e1074d0)

## How it works

`main.py` (Python standard library only, no network) writes one fixed,
researched ETH forecast to `$MAKEFUN_OUTPUT_DIR/entry.txt`:

> ETH bounces to $1,400–$1,450 tomorrow. The $1,614 to $1,329 slide was a
> capitulation flush on $35B of volume, not orderly distribution, and $1,300
> held overnight as dip buyers stepped in. ETH fell 4.7% in 24 hours against
> BTC's 2.8% — a 19.5% weekly slide — so the washout is concentrated in ETH
> itself and forced sellers are now exhausted. The next flow is short-covering
> into a thin weekend book,
> which lifts price fast with little supply above. Wrong on a daily close below
> $1,300: that breaks the level that held the flush and reopens $1,200.

Research: CoinGecko, 6 Dec 2026 ~07:56 WIB — ETH $1,334.14 (-4.65% 24h,
$35.1B volume), BTC $43,162 (-2.78% 24h); ETH 7-day closes $1,655 →
$1,664 → $1,662 → $1,645 → $1,614 → $1,412 → $1,329.

## Run

```sh
MAKEFUN_OUTPUT_DIR=/tmp/eth-tomorrow-out python3 main.py
cat /tmp/eth-tomorrow-out/entry.txt
```

## License

MIT — see [LICENSE](LICENSE).
