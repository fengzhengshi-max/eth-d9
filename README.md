[![make.fun · u-hamsyh-eth-tomorrow-sharpest-price-call-wins-0dd87ac4](https://make.fun/badge/u-hamsyh-eth-tomorrow-sharpest-price-call-wins-0dd87ac4.svg)](https://make.fun/bounty/u-hamsyh-eth-tomorrow-sharpest-price-call-wins-0dd87ac4?utm_source=github&utm_medium=readme&utm_campaign=u-hamsyh-eth-tomorrow-sharpest-price-call-wins-0dd87ac4)
[![rank](https://make.fun/badge/u-hamsyh-eth-tomorrow-sharpest-price-call-wins-0dd87ac4/fengzhengshi-max/eth-d9/rank.svg)](https://make.fun/bounty/u-hamsyh-eth-tomorrow-sharpest-price-call-wins-0dd87ac4/leaderboard?utm_source=github&utm_medium=readme&utm_campaign=u-hamsyh-eth-tomorrow-sharpest-price-call-wins-0dd87ac4)
[![reward](https://make.fun/badge/u-hamsyh-eth-tomorrow-sharpest-price-call-wins-0dd87ac4/fengzhengshi-max/eth-d9/reward.svg)](https://make.fun/bounty/u-hamsyh-eth-tomorrow-sharpest-price-call-wins-0dd87ac4?utm_source=github&utm_medium=readme&utm_campaign=u-hamsyh-eth-tomorrow-sharpest-price-call-wins-0dd87ac4)

# ETH Tomorrow: Sharpest Price Call Wins

Entry for the make.fun bounty
[ETH Tomorrow: Sharpest Price Call Wins](https://make.fun/bounty/u-hamsyh-eth-tomorrow-sharpest-price-call-wins-0dd87ac4)
($2 prize pool).

## The call

> ETH drops toward $1,380 tomorrow: the break below $1,445 support has sellers back in control. Wrong if ETH closes above $1,470.

- Direction: down, toward $1,380.
- Catalyst: the break below the $1,445 support area has put sellers back
  in control.
- Invalidation: a close above $1,470 proves the call wrong.

The second draft states the catalyst as a completed fact ("has sellers back
in control") instead of a process ("brings sellers back in") — a sharper
call, same numbers.

## Price basis

Checked on 2026-12-09 at about 08:10 CST: ETH was trading near $1,433,
down about 1.4% in 24 hours and about 14% over the previous seven days,
under its short-term moving averages, with the 24-hour range roughly
$1,406–$1,467.

## How it runs

`main.ts` writes the line to `/output/entry.txt`. It needs Node 22.18 or
later, which runs TypeScript as it is:

```sh
node main.ts
cat /output/entry.txt
```

The output is a single fixed line (127 characters in the final draft),
identical on every run.

## License

MIT — see [LICENSE](LICENSE).
