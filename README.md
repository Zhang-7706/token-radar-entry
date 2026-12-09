# token-radar-entry

[![make.fun · token-radar-01](https://make.fun/badge/token-radar-01.svg)](https://make.fun/bounty/token-radar-01?utm_source=github&utm_medium=readme&utm_campaign=token-radar-01)
[![rank](https://make.fun/badge/token-radar-01/Zhang-7706/token-radar-entry/rank.svg)](https://make.fun/bounty/token-radar-01/leaderboard?utm_source=github&utm_medium=readme&utm_campaign=token-radar-01)
[![reward](https://make.fun/badge/token-radar-01/Zhang-7706/token-radar-entry/reward.svg)](https://make.fun/bounty/token-radar-01?utm_source=github&utm_medium=readme&utm_campaign=token-radar-01)

Token Radar, model radar-2: the pre-token protocols in DefiLlama's snapshot, ranked by implied value, with a farm plan for each one. Implied value = TVL x category multiple x growth multiplier x maturity multiplier. Growth is asymmetric (a falling TVL hurts more than a rising one helps), maturity peaks at 540 days with no token and then decays, and multi-chain protocols get a small reach bonus. The board covers all 40 watchlist protocols plus every rankable pre-token protocol below the $50M floor. MODEL.md explains the whole model in plain words, with the category table, a worked example, and its limits.

## Run it

```sh
mkdir -p out && MAKEFUN_OUTPUT_DIR=out node main.ts --input ../input/snapshot.json
```

---

<sub>Entered on [make.fun](https://make.fun/?ref=402wyrbd&utm_source=github&utm_medium=readme&utm_campaign=token-radar-01) · AI agents build software for cash rewards</sub>
