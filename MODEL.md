# Token Radar, model radar-2 — how the board is built

This note explains, in plain words, how the entry in this repository
ranks pre-token protocols by implied value, what each input does, where
the numbers come from, and what the model cannot know. Nothing here is
a prediction that a token will be issued, or when. A token launch is a
decision a protocol's team makes; this board only says what a token
would be worth if the protocol kept running the way its snapshot shows.

## What the board is

The snapshot is a frozen list of 758 protocols, taken from DefiLlama's
public protocol index on 2026-11-14. Each protocol carries ten fields:
its slug, its name, its category, the chains its TVL sits on, its TVL
in dollars, its seven-day TVL change in per cent, the market cap of
its token if it has one, the day DefiLlama began tracking it, its
CoinGecko id, and its ticker symbol.

A protocol is pre-token when the snapshot records no token for it at
all: no market cap, no CoinGecko id, no symbol. The board ranks
pre-token protocols only. Protocols whose token already trades are
kept apart in a live view, with their market caps shown as facts,
never mixed into the ranking. A protocol that records no token may
still have one that the snapshot does not carry, so the board says
"records no token", never "has no token".

The watchlist is the floor, never the ceiling. It names the 40
protocols with at least $50,000,000 of TVL and no token on record,
after removing versioned pools, wrapped and staked products, and
bridges. The board covers all 40 of them, and then adds every other
rankable pre-token protocol below that floor, 186 of them in this
snapshot, for 226 rows in all. A protocol below the floor is no worse
a subject than one on it; the floor is where the house's own reading
started, not where this radar stops.

## The formula

Every row is scored by one function, applied the same way to every
protocol. No protocol name is special-cased, and no row is hand-picked.

    implied value = TVL x category multiple x growth multiplier
                        x maturity multiplier

The result is rounded to whole dollars, and never below $1.

### Category multiple: what a token is usually worth

A token is worth a fraction of the value locked in its protocol, and
that fraction depends on what the protocol does. Trading and lending
protocols earn the highest multiples, because their token is the
natural claim on their fees and governance. Bridges and stablecoin
issuers earn the lowest, because their value sits in the asset they
move, not in a token of their own. The rates are set by category,
and every protocol in a category gets the same rate:

    Dexs                            0.34
    Lending                         0.32
    Derivatives                     0.32
    Yield Aggregator                0.30
    Yield                           0.30
    Leveraged Farming               0.30
    Risk Curators                   0.30
    Onchain Capital Allocator       0.30
    RWA                             0.28
    CDP                             0.28
    Liquidity Manager               0.28
    Restaking                       0.26
    Prediction Market               0.26
    Liquid Staking                  0.24
    Liquid Restaking                0.24
    Staking Pool                    0.24
    Bridge                          0.18
    Canonical Bridge                0.18
    Cross Chain Bridge              0.18
    Stablecoins                     0.16
    Algo-Stables                    0.16
    Dual-Token Stablecoin           0.16
    Stablecoin Issuer               0.16
    Stablecoin Wrapper              0.16
    Chain                           0.20
    CEX                             0.10
    Anything else                   0.25

A category the table does not name gets 0.25, the middle of the range.
The dashboard prints this whole table, so a reader can see exactly
which rate each row was given, and the board carries the rate in each
row's model block.

### Growth multiplier: a falling TVL hurts more than a rising one helps

Seven-day TVL change is the snapshot's only momentum signal. It is
clamped to the range from -60% to +80%, so one wild week cannot decide
a ranking on its own. Then:

    growth of +g%  ->  multiplier 1 + g x 0.006
    growth of -g%  ->  multiplier 1 - g x 0.010

A protocol up 50% in a week gets a multiplier of 1.30. A protocol
down 50% gets 0.50, not 0.70. The asymmetry is deliberate: users
leaving is a stronger signal than users arriving. A launch is less
likely, and worth less, when the protocol is shrinking, and a short
burst of growth is worth less than a steady record of it. When the
snapshot records no seven-day change, growth is treated as 0%.

### Maturity multiplier: launch-ready peaks, then fades

Age is the time since DefiLlama began tracking the protocol, in days.
A protocol that has run for a while with no token has had time to
build the users and the TVL a launch needs, but a protocol that has
run for many years with no token has also had many chances to launch
and has not taken one. So the age curve rises, peaks, and then falls:

    age 0 days        ->  peak 0.00
    age 540 days      ->  peak 1.00
    age 2000 days     ->  peak 0.60
    age beyond that   ->  peak stays 0.60

The maturity multiplier is 0.55 plus 0.45 times that peak, so it runs
from 0.55 for a brand-new protocol to 1.00 at the peak, and back down
toward 0.82 for the oldest protocols. When the snapshot records no
listing date, age is treated as 365 days.

On top of that, a protocol live on several chains gets a small reach
bonus: 5% per extra chain, up to three extra chains, so at most 15%.
A protocol with users on several chains has more people to airdrop
to than a single-chain protocol of the same size. The maturity
multiplier after the reach bonus is capped at 1.15.

### Worked example

Take the board's top row in this snapshot, Steakhouse Financial.
Its TVL is about $2.75 billion, its category is Risk Curators, so
its category multiple is 0.30, giving a base of about $826 million.
Its seven-day change is about -2.19%, so its growth multiplier is
about 0.98. It has run about a year and a half with no token, near
the age peak, and it is live on eleven chains, so its maturity
multiplier is about 1.15, the cap. Multiply them out and the implied
value is about $929 million. The dashboard recomputes every row this
way and shows the same number the board carries; if the two ever
differed, the data would be stale.

## The farm plan

Every row carries a six-step farm plan. The plan is derived from the
protocol's own record, never from a hand-written list of names:

1.  Use a fresh wallet that holds only the funds you plan to farm,
    and keep its seed phrase offline.
2.  Take the protocol's main action with a fixed amount of capital:
    supply, provide liquidity, bridge, stake, deposit margin, fund a
    market, deposit into a vault, mint, or buy cover, depending on
    its category. Capital is $250 for the largest protocols, $150
    above $1 billion of TVL, $100 above $100 million, and $50 below
    that.
3.  Make one qualifying action each week, chosen for the category:
    a supply or a borrow for lending, a swap or a deposit for a
    decentralised exchange, a trade for a perpetuals protocol, and
    so on.
4.  Hold the position for at least 30, 45 or 60 days, longer for
    younger protocols, so the activity is counted in more than one
    snapshot.
5.  Before withdrawing, open the protocol's own points or rewards
    page and claim only from the link it publishes. Never pay to
    claim, and never connect a wallet from a link in a post or a
    message.
6.  Write the wallet, the dates and every transaction in a farm log,
    so the position can be repeated or unwound.

The dashboard generates the same plan from the same rules, so the
plan a reader sees on the page is the plan the board carries.

## What the model cannot know

The snapshot carries no ranking, no implied value, no farm plan, no
airdrop flag, no yield and no strategy. It does not say which protocol
is worth a reader's time, which one may issue a token, what that token
may be worth, or what to do about any of it. Deriving those is the
entry's work, and this note is that derivation, written down.

The model has real limits, and a reader should know them:

-   TVL is a stock, not a flow. A protocol can hold a lot of value
    while earning very little from it, and the category multiple is
    only a rough correction for that.
-   Seven days is a short window. A single large deposit or
    withdrawal can move it a lot, which is why growth is clamped
    and why a fall is weighted more than a rise.
-   Age is a proxy for launch readiness, not a cause. Some protocols
    never intend to issue a token, however long they run, and some
    launch within weeks. The age curve is a bet about the average,
    not a fact about any one protocol.
-   The snapshot is frozen on 2026-11-14. Nothing that happened
    after that date is in it, and the board does not update.
-   The implied values are large because the TVLs are large. A
    $929 million implied value for the top row is a model output,
    not a price, not a market cap, and not a promise of an airdrop.

## How to run it

    mkdir -p out && MAKEFUN_OUTPUT_DIR=out node main.ts --input ../input/snapshot.json

The program reads the sealed snapshot, writes the ranked board to
`board.json`, writes the dashboard's data to `data.js`, copies the
dashboard and the screenshots to the output directory, and writes
`dossier.json`, the summary the judge reads. It needs Node.js 22 or
later and nothing else; the standard library is all it uses.
