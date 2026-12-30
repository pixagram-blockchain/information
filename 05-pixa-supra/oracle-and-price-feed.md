# Oracle and Price Feed

> **Status: Live.** PXS promises no price. 21 witnesses publish its feed, each with its own Big Mac and its own reading of the market: on 2026-12-16 their feeds ranged from 51.000 to 2,221.474 PIXA per PXS. The median of the hourly samples was 1,558.010, and because the debt limit was passed, conversions used a lower figure, 1,121.857. Three witnesses still published placeholder values. Read at block 2,975,821; the feed software is described as of `bigmac-feed` v1.6.0.

PXS promises no price. What the chain has instead is a reference: the witnesses' statement of how many PIXA one Big Mac costs. The PXS design notes call this sensing part the Oracle ([Glossary](../21-reference/glossary.md#oracle)). This page explains what a feed states, how the feed software arrives at it, how the chain reduces many feeds to one median, how fast that median can move, what it reads today, and what it cannot do.

## What a feed states

A feed is a price that a witness publishes, with the `feed_publish` operation or among its own settings with `witness_set_properties`: one PXS against a number of PIXA.

```text
PIXA per PXS = price of one Big Mac ÷ value of one PIXA, both in the Big Mac's currency
```

**No currency is privileged.** The feed software prices the Big Mac in the currency of the country where the witness runs, values PIXA on its markets in whatever currency each of them quotes, and converts the PIXA value into the Big Mac's currency at the day's rate. The currency then cancels out: what remains is a ratio of a Big Mac to PIXA, and routing it through the dollar, the franc or the euro gives the same number.

Three readings made with `bigmac-feed` v1.6.0 on 2026-12-16 at 22:09 UTC, from the same reading of the market ([below](#how-the-feed-values-pixa)):

| Where the witness runs | Big Mac, pick-up price | One PIXA, in that currency | Feed |
|---|---|---|---|
| United States | 6.22 USD | 0.0103475 USD | 601.112 PIXA per PXS |
| Switzerland | 7.50 CHF | 0.0103475 USD × 0.87126 = 0.00901535 CHF | 831.914 PIXA per PXS |
| Japan | 500 JPY | 0.0103475 USD × 162.01 = 1.6764 JPY | 298.259 PIXA per PXS |

The three differ because a Big Mac does not cost the same everywhere once its local prices are compared at market exchange rates, which is what The Economist's index measures. The chain's median then orients PXS toward the middle of the Big Macs its witnesses report: a median across places as well as across reporters ([below](#from-the-witnesses-feeds-to-the-median)).

On 2026-11-03 the same three countries read 44.906, 64.301 and 22.861 PIXA per PXS with v1.3.0. Their Big Macs had hardly changed since; what changed is the value the feed read for one PIXA, which was 0.138513 USD that day.

In hived the field is Hive's `hbd_exchange_rate`. The public API shows it as `pxs_exchange_rate` ([field renames](../09-developers/differences-from-hive.md#field-renames)).

## How the feed values PIXA

The feed software reads two markets by default. PIXA has traded against USDT on Coinstore since 2026-10-15 (`PIXAUSDT`), on an order book. Since v1.5.0 the software also reads the WPIXA / SWAP.HIVE pool on Hive Engine, as [Pixa Markets](https://pixa.markets) reports it; WPIXA is PIXA wrapped on Hive Engine through a bridge. Both markets are thin. On Coinstore, 28.41 PIXA changed hands on 2026-11-01 and 2026-11-02 together. On 2026-12-16 the pool held 1,907.593 WPIXA against 612.232 SWAP.HIVE, and its last swap dated from 2026-12-12.

**The last trade is not a price.** On a thin book, one small order can print far from where buyers and sellers stand. On the morning of 2026-11-03 the last trade was still a sale of 1 PIXA at 0.100 USDT, made the evening before at 20:07 UTC, while the best bid was 0.1349 and the best ask 0.142. On 2026-10-30 a 1-PIXA sale printed at 0.0367 against a book at 0.1339 and 0.145 ([README][f-readme]). A feed that follows the last trade lets anyone move it for a few cents.

**An order book** is read at its fair value, since v1.3.0 ([market.go:20-36][f-fair-doc]):

1. **Impact prices.** The average price of selling 1,000 PIXA (`--impact-size`) into the bids, and of buying as many from the asks. If a side holds less, the feed uses what that side holds. A dust order at the top of the book barely counts ([market.go:105-116][f-sweep]).
2. **Impact mid.** The average of the two impact prices.
3. **Held within the spread.** The impact mid is held between the best bid and the best ask, since a fair price outside them could be traded against at once. This also keeps a thin side, such as a few asks far above the market, from dragging the value away ([market.go:79-101][f-fair]).

The book must hold orders on both sides and must not be crossed, and its spread must be at most 25% of the mid (`--max-spread`). Otherwise the market gives no fair value.

**A pool has no order book,** so its fair value is read from its trades and its reserves ([pixamarkets.go:12-30][f-pool-doc]):

1. **The day's average price.** The SWAP.HIVE paid divided by the WPIXA traded over the last 24 hours, when Pixa Markets reports that day as complete and at least 1,000 PIXA traded (`--impact-size`). A single small swap cannot set it.
2. **Otherwise the pool's own price.** Its SWAP.HIVE reserve divided by its WPIXA reserve. Moving it takes a swap that is large against the reserves.
3. **Valued through Hive.** SWAP.HIVE counts as HIVE, and HIVE is valued at the Hive chain's own median feed, with one HBD counted as one US dollar, as Hive counts it ([pixamarkets.go:175-211][f-hive]).

The pool counts only while the bridge reports that it is open and that its reserves cover every WPIXA, and while the readings of the pool and of the bridge are less than 15 minutes old. Otherwise this market gives no fair value ([pixamarkets.go:100-173][f-pool]).

**With several markets** (`--pair`, repeatable), each fair value is converted into the Big Mac's currency and the feed uses their median: with two markets, their average. A market that gives no fair value is left out of that round, and the feed publishes from the others ([market.go:284-296][f-quotes], [feed.go:9-60][f-feed]).

**A worked reading.** On 2026-12-16 at 22:09 UTC Coinstore's book stood at 0.0165 bid and 0.0517 ask. That spread is 103.2% of the mid, so the book gave no fair value. The pool had not traded in the last 24 hours, so the feed took its own price, 0.320945 SWAP.HIVE per WPIXA, and Hive's median of 0.0322407 USD per HIVE: 0.0103475 USD for one PIXA, from the pool alone.

**The same on an order book.** On 2026-11-03 between 08:49 and 08:58 UTC, when v1.3.0 read Coinstore's book alone, selling 1,000 PIXA into the bids averaged 0.13402 USDT and buying 1,000 from the asks averaged 0.143006. Their mean, 0.138513, lay between the best bid and the best ask, so it was the fair value. The spread was 5.1% of the mid.

**When no market gives a fair value,** the feed publishes nothing that round, and the chain keeps the witness's previous feed for up to 7 days. A witness may set `--token-price` as a placeholder for that case; it is off by default ([main.go:190-200][f-novalue]).

## Where the Big Mac comes from

| Input | Where it comes from | Default |
|---|---|---|
| Price of a Big Mac | In order of priority: a price the witness declares (`--bigmac-price="7.30 CHF"`); a country it names (`--country=CH`); the country of the server's public address. A country's price is the median pick-up price in its row of Pixa's own price file, in the country's currency. | The server's country |
| Value of PIXA | The fair value of each market; their median if several | `coinstore:PIXAUSDT` and `pixamarkets:WPIXA:SWAP.HIVE` |
| Currency conversion | Only when the two currencies differ: the European Central Bank's reference rates through Frankfurter, about 30 currencies, and ExchangeRate-API for the others, such as ARS, EGP or VND. A token that tracks a currency counts as that currency: USDT as USD, EURC as EUR, XCHF as CHF. If both sources are down, the last good rate is reused for up to 96 hours. | Both sources; neither needs a key |

- **The price file.** Since v1.4.0 the Big Mac prices are Pixa's own: [`latest.csv`][f-prices] in the feed's repository, which pixa.org shows on [Big Mac prices](https://pixa.org/bigmac.html). It holds one row per country: the lowest, the highest and the median price observed, the day, and where each price was read. The price is the pick-up price of the burger on its own, as the restaurant charges it at the counter, at the kiosk or in the McDonald's app. What delivery apps list is kept apart, in `delivery.csv`, which the feed does not read ([README][f-readme]).
- **Where its rows come from.** On 2026-12-16 the file had 70 rows. Four were readings of the McDonald's app, for Switzerland, Germany, Spain and France. The other 66 came from The Economist's index of July 2026: a country starts from that edition, sourced as such, until someone reads its price.
- **Read every hour.** The feed fetches the file from the repository's `main` branch at each round. If it cannot, it uses the last copy it fetched, and before any fetch has succeeded, the copy built into the program ([bigmac.go:22-37][f-bm-const], [230-258][f-source]). A new row therefore reaches every witness of that country within the hour, without a release.
- **The server's country** is looked up at ipinfo.io, then at ipwho.is and at country.is if the one before does not answer. If none tells it, the round fails and nothing is published: no country stands in for one that cannot be told ([bigmac.go:39-46][f-geo], [73-118][f-detect]).
- **The euro area.** Each member country has its own row. `--country=EUZ` asks for the euro area as a whole: the median of the member countries that have a row, 5.54 EUR across 18 countries on 2026-12-16 ([bigmac.go:273-303][f-euro]).
- **A country or territory without a row.** Since v1.6.0 it gets an estimate, in its own currency: the median of the rows of its United Nations M49 sub-region, each converted at the day's rate. With fewer than three rows there, the search widens to the intermediate region, the continent, then the world. The estimate is computed once a day, logged as an estimate and never written into the file; a reported price replaces it as soon as its row is published ([estimate.go:16-34][f-est-doc], [88-164][f-est]). On 2026-12-16 Montenegro, which has no row, was priced at 5.225 EUR: the median of Spain, Greece, Croatia, Italy, Portugal and Slovenia. In v1.4.0 and v1.5.0, and with `--estimate=false`, such a country makes the round fail ([bigmac.go:260-271][f-pick], [main.go:102-152][f-bm-choice]).
- **A declared price cannot be checked.** A witness that states the Big Mac it pays states something no one else can verify on chain. The median limits what one such statement can do. A row of the price file names its source, so anyone can check it.

## From the witnesses' feeds to the median

Once an hour, every 1,200 blocks, the chain does the following ([database.cpp:2418-2533][db-2418]). The numbers are on [Chain Parameters](../21-reference/chain-parameters.md#pixa-supra-pxs-and-the-price-feed).

1. **Collect.** It reads the feed of each scheduled witness and skips any feed older than 7 days ([2425-2443][db-2425]).
2. **Count.** It needs a quorum of the scheduled witnesses to have a current feed. With fewer, it takes no sample that hour, and the median in force stays as it was ([2445][db-2445]).
3. **Take the middle feed.** It sorts the feeds and keeps the middle one; with an even number, whichever of the two middle feeds names fewer PIXA per PXS. This is the hour's sample ([2447-2448][db-2447]).
4. **Keep 84 samples.** It adds the sample to the last 84, about 3.5 days, and drops the oldest ([2459-2465][db-2459]).
5. **Take the median of the samples.** The median of the 84 samples is the *median feed* that conversions use. The chain also records the lowest and the highest sample ([2469-2474][db-2469]).
6. **Check the debt limit.** If the PXS outside the treasury is too large against all PIXA, the chain corrects the median: the haircut ([Haircut, Corridor and Settlement](haircut-corridor-and-settlement.md#the-haircut)).

```mermaid
flowchart TB
    W["Up to 21 witness feeds, each under 7 days old"] -->|"middle feed, once an hour"| H["84 hourly samples"]
    H -->|"median"| M["Median feed"]
    M -->|"haircut, if the debt limit is passed"| C["Rate used by conversions"]
```

The design notes call the two medians *variety attenuators*: the first, across witnesses, rejects a wrong reporter; the second, across time, rejects a short spike ([Variety and Regulation](../06-economic-cybernetics/variety-and-regulation.md#attenuators)).

## How fast it can move

- **One witness can move it only a little.** With 21 fresh feeds, the hour's sample is the eleventh from either end. One witness can shift it at most to the next feed above or below. To move it further, at least 11 of the 21 must move.
- **Fewer fresh feeds, fewer deciders.** If only 3 witnesses have published in the last 7 days, the sample is the middle of those 3, and any 2 of them decide it.
- **About 42 hours of delay.** The median changes only once about half of its 84 samples have changed. A change that every witness makes at once reaches conversions after about 42 hours, and a change that lasts less than that never reaches them.
- **The software adds no brake of its own.** `bigmac-feed` publishes each hour what its markets and the price file give. Its protections act on what it reads: an order book's fair value cannot leave the spread, a spread wider than 25% gives no value, the pool counts only while its bridge is open and covered, and a round without any market publishes nothing. The superseded agnostic feed also limited each publish to ±50% of the witness's current feed; `bigmac-feed` has no such limit.

These delays protect conversions from a false or sudden reading. They also mean that a real fall in PIXA's value reaches the median late: for up to about two days after it, conversions still use the older value. From [hardfork 32](../07-governance/hardfork-32.md) (2026-12-31) a fall during the 3.5 days no longer raises what a conversion out of PXS pays: the PIXA it was worth at the request is the most it can deliver.

## What it reads today

On 2026-12-30 at 10:02 UTC, 19 of the 21 scheduled witnesses had a feed less than 7 days old, from 3,907.878 to 13,353.205 PIXA per PXS, none of them a placeholder. The median of the last 84 hourly samples was 1,736.465, and conversions used 1,638.753, because the debt limit was passed. The latest sample was 7,537.114: the median follows the feeds late ([how fast it can move](#how-fast-it-can-move)). The reading below, in detail, is from 2026-12-16.

On 2026-12-16 at block 2,975,821, the 21 scheduled witnesses published 14 different feeds, from 51.000 to 2,221.474 PIXA per PXS. The chain records each number, not how it was reached; the groups below follow from the arithmetic, from dry runs of v1.6.0 made in the same hour, and from how each feed moved over the day.

| What the numbers show | Witnesses | Feeds, PIXA per PXS |
|---|---|---|
| A fixed placeholder: a US Big Mac in dollars ÷ 0.12 USD | 3 | 51.000 (one), 51.833 (two) |
| A reading that was not renewed | 1 | 129.298, published on 2026-12-14 at 14:49 UTC |
| What v1.6.0 computed that hour | 6 | 401.449, 546.635, 573.085, 601.112 (three) |
| A value for one PIXA less than half of that | 11 | 1,705.244, 1,765.297, 1,845.747, 1,882.037, 1,882.199, 1,940.690, 2,221.474 (five) |

- **Six feeds are what the repository's software computes.** They equal, to within 0.003, what v1.6.0 gave at 22:09 UTC for a Big Mac in Brazil (23.90 BRL), in Canada (8.17 CAD), in the euro area as a whole (5.54 EUR) and in the United States (6.22 USD). Coinstore's book gave no fair value that hour, so all six rest on the pool alone ([a worked reading](#how-the-feed-values-pixa)). v1.5.0 values PIXA the same way.
- **Eleven feeds count one PIXA for less than half as much.** At the pool's value, the rows of the price file gave between 225.700 PIXA per PXS, for Indonesia, and 834.550, for Uruguay. A feed of 1,705.244 or more therefore values one PIXA at less than half of what the pool gave, whichever of those Big Macs it uses. Five of the eleven rose by the same 10.0% at their first publish after 20:16 UTC, four from 2,019.371 to 2,221.474 and one from 1,550.107 to 1,705.244, so they follow one reading of the market with different Big Macs. Neither of v1.6.0's two markets gave such a value that hour, and the chain does not record what these feeds read. Two of the eleven had last been published on 2026-12-14 and 2026-12-15.
- **Seven witnesses publish through another operation.** Four of the six and three of the eleven set their feed with `witness_set_properties`, which the block-signing key signs. `bigmac-feed` publishes with `feed_publish` and the account's active key, so these seven publish with other software, whatever computes their number.
- **The median rests on the eleven.** The hour's sample is the middle of the 21 feeds, the eleventh, and that was 1,705.244. The median of the last 84 samples was 1,558.010 PIXA per PXS (`market_median_history`), and the samples ranged from 668.106 to 2,060.971. The three placeholder feeds no longer decide it: they sit at the low end.
- **The haircut is in force.** At that median the PXS outside the treasury, 38,964.533 PXS, was worth 37.3% of the combined value of all PIXA and of that PXS, past the debt limit of 30%. The chain had therefore corrected the median that conversions use to 1,121.857 PIXA per PXS (`current_median_history`), and PXS printing was off (`pxs_print_rate` 0). How the correction works, and how to check it, is on [Haircut, Corridor and Settlement](haircut-corridor-and-settlement.md#how-to-tell-whether-the-haircut-applies), whose latest figures were read on 2026-12-30.
- **The readings disagree by a factor of five and more.** Leaving the placeholders aside, the highest of the feeds renewed that hour, 2,221.474, was 5.5 times the lowest, 401.449. The Big Macs explain part of it: at one value for PIXA, the dearest row of the price file gave 3.7 times the cheapest. The rest is method: which market a feed reads, and how.

### On 2026-11-03

At block 1,722,911, the 21 scheduled witnesses published ten different feeds. The groups below follow from the arithmetic and from how each feed moved over the previous two days.

| How the feed reads PIXA | Witnesses | Feeds, PIXA per PXS | What the numbers show |
|---|---|---|---|
| A fixed placeholder | 7 | 51.833 (six), 51.000 (one) | A US Big Mac in dollars ÷ 0.12 USD; 51.000 still uses the January 2026 survey's 6.12 USD |
| The last trade | 8 | 62.200 (five), 70.792 (two), 51.731 (one) | A Big Mac in dollars ÷ 0.100 USDT, the 1-PIXA sale of the evening before; 62.200 is the US Big Mac. All eight changed together, at each witness's next publish, whenever a new trade printed |
| The order book | 6 | 31.731, 50.123 (two), 42.056, 42.210, 43.082 | 31.731 and 50.123 equal what v1.3.0 computed that morning for a Big Mac in Brazil (23.90 BRL) and in the euro area (6.19 EUR). The other three were published between 08:23 and 08:27 UTC. Each of the six had stopped following the last trade or the placeholder between 2026-11-02 16:21 and 2026-11-03 08:27 UTC |

**The median rested on the placeholder.** The hour's sample, the eleventh of the 21 feeds, was 51.833: the seven identical placeholder feeds sat between the lower order-book readings and the higher last-trade readings. The median in force, 51.000 PIXA per PXS, was the median of the last 84 such samples, and 76 of them were placeholder values, 44 at 51.000 and 32 at 51.833. The lowest and highest samples were 50.136 and 72.057 (`condenser_api.get_feed_history`).

- **The collateral ratio, the print rate and the haircut** were therefore still computed mostly from the placeholder, not from what PIXA fetched on its market.
- **The readings disagreed by more than a factor of two,** from 31.731 to 70.792. Part of that was the design, which takes the median of different countries' Big Macs, and part was method: that morning the last trade stood 28% below the order book's fair value.
- **What followed.** By 2026-12-16 most scheduled witnesses read a market, the hour's sample was a market reading, and the median had left the placeholder ([above](#what-it-reads-today)).

## What it has read since genesis

Until mid-October every change in the feed came from software, not from a market:

| When (UTC) | Median feed | Where it came from |
|---|---|---|
| from 2026-09-04 12:00 | 102.000 | Set at genesis by the chain's code, so that PXS amounts had a PIXA value before any witness published ([database_init.cpp:433-441][init-433]). The first witnesses published the same value. |
| from 2026-09-04 17:39 | 51.000 | 6.12 USD ÷ 0.12 USD: the January 2026 edition of the index, through `bigmac-feed` v1.0.2 |
| from 2026-09-07 12:37 | 51.833 | 6.22 USD ÷ 0.12 USD: the July 2026 edition, through v1.0.3 |
| on 2026-11-03 | 51.000 | The median of 84 hourly samples, 76 of them placeholder values ([above](#on-2026-11-03)) |
| on 2026-12-16 | 1,558.010 | The median of 84 hourly samples, which ranged from 668.106 to 2,060.971. Conversions used 1,121.857, the figure the debt limit allows ([above](#what-it-reads-today)) |

The times in the first three rows are when witnesses began publishing each value. Each of those changes appeared at every witness then publishing within about a minute and a half. The median followed once about half of the samples in its window carried the new value. Since v1.1.0 of the software, released on 2026-10-16, witnesses' feeds can read a market, and they have diverged: the 21 scheduled witnesses published ten different numbers on 2026-11-03, and fourteen on 2026-12-16.

## The feed software

Witnesses choose their feed software: consensus accepts any price a witness publishes. The [`pixa-node-witness` repository](https://github.com/pixagram-blockchain/pixa-node-witness) ships [`bigmac-feed`](https://github.com/pixagram-blockchain/bigmac-feed):

| Version | Released | Big Mac | PIXA |
|---|---|---|---|
| v1.0.2 | 2026-09-04 | the US price in dollars, January 2026 survey | a fixed 0.12 USD |
| v1.0.3 | 2026-09-07 | the US price in dollars, July 2026 survey | a fixed 0.12 USD |
| v1.1.0 | 2026-10-16 | same | the last trade on Coinstore's `PIXAUSDT`; 0.12 USD only while the pair had not traded |
| v1.2.0 | 2026-10-21 | the price in the server's country, converted to dollars at the survey's exchange rate | the last trade |
| v1.3.0 | 2026-10-30 | the price in the server's country, or a declared price, in its local currency | the order book's fair value, converted at the day's rate; a placeholder only if one is set |
| v1.4.0 | 2026-11-20 | the pick-up price in Pixa's own price file; a country without a row, or a server whose country cannot be told, publishes nothing | same |
| v1.5.0 | 2026-12-14 | same | the median of two markets, Coinstore's order book and the pool that Pixa Markets reports; either alone when the other gives no fair value |
| **v1.6.0** | **2026-12-15** | **the price file; a country or territory without a row gets an estimate from its region** | **as in v1.5.0** |

The `pixa-node-witness` repository pinned v1.0.2 with the 0.12 USD placeholder until 2026-10-30, when it moved to the image `pixarex/bigmac-feed:v1.3.0` and dropped the placeholder ([commit `704a68f`][w-704]). It moved to v1.5.0 on 2026-12-14 ([commit `1ef85bc`][w-1ef]) and to v1.6.0 with [pull request 9][w-pr9]; it never pinned v1.4.0. [Become a Witness](../10-node-operators/become-a-witness.md#5-publish-the-price-feed) gives the steps.

**The agnostic feed is superseded.** The separate [`bigmac-feed-agnostic`][agn] program, last changed on 2026-09-07, first combined a local Big Mac, market pairings and currency conversion. v1.3.0 brings those into `bigmac-feed`, reads the order book instead of the last trade, and leaves out two of the agnostic feed's features: the `bigmac.json` file, replaced by `--bigmac-price`, and the ±50% limit per publish.

**What the design asks that the software does not do:**

- **A basket.** The notes name "a Big Mac, a coffee". The software reads one good, the Big Mac.
- **No outside feed.** The notes say "no external or commercial feed enters the loop". The software reads several outside sources: its price file on GitHub, whose rows cite McDonald's, the press and The Economist's index; an exchange's order book; a pool on Hive Engine, through Pixa Markets, with the Hive chain's median feed; two exchange-rate services; and up to three services that locate the server. What the design achieves is narrower: the chain accepts no price except the witnesses' own feeds.
- **A replaceable basket, by consensus.** The basket lives in each witness's software, not in the chain's rules. A witness can change what it reads without any vote; the median limits what one witness can do with that change. Since v1.4.0 the prices themselves live in a file of the feed's repository: a change to a row reaches every witness of that country within the hour, also without a vote. Each row has to name a source, and every change is in the repository's history.

## Who the Oracle answers to

The design calls the Oracle self-referential: stakeholders elect the witnesses, so the network's own stake decides who reports. On 2026-11-03, 21 witnesses were scheduled, and 23 accounts had cast 182 witness votes between them (`database_api.list_witness_votes`; [Decentralization and Safeguards](../07-governance/decentralization-and-safeguards.md)). The feed is as independent as the witnesses are from one another, and as their software is: every reading made with `bigmac-feed` reads the same two markets and, since v1.4.0, the same price file.

## What the feed cannot do

| If | Then |
|---|---|
| One witness publishes a wrong value | It moves the hour's sample at most to the neighbouring feed. |
| Most witnesses publish a wrong value | The median follows after about 42 hours. Stakeholders can vote the witnesses out before that. |
| Too few witnesses have fresh feeds | No new sample is taken; the median freezes at its last value. |
| A trade prints at an absurd price | A feed that reads the last trade follows it. `bigmac-feed` has not read one since v1.3.0: it reads an order book's fair value and, for the pool, a day's average or the reserves. |
| Someone places small orders far from the market | The 1,000-PIXA impact price barely counts them, and the fair value cannot leave the spread. |
| The order book is thin, one-sided or wider than 25% | It gives no fair value. Since v1.5.0 the feed then publishes from the pool alone, as on 2026-12-16; up to v1.4.0 it published nothing. |
| The pool is small | Its own price is the ratio of its reserves, so one swap that is large against them moves it. On 2026-12-12 a swap of 300 SWAP.HIVE took it from about 0.084 to 0.321 SWAP.HIVE per WPIXA. While the order book gives no fair value, every reading made with `bigmac-feed` follows the pool. |
| The bridge behind WPIXA closes, or its reserves do not cover it | The pool gives no fair value. The feed publishes from the order book alone, or nothing. |
| Someone moves a market itself with real orders or swaps | Every reading of that market moves with it, so the median across witnesses does not filter it. While both markets answer, the feed takes their average, which halves the move. Only the median over 84 hours delays it, by about 42 hours. |
| An outside source fails | The price file falls back on the last copy fetched, then on the one built into the program, and a cached exchange rate bridges up to 96 hours. If no market answers, or the server's country cannot be told, the feed publishes nothing that round, and the witness's last feed stays valid for 7 days. |
| A country has no price in the file | Since v1.6.0 its feed rests on an estimate, the median of its region's prices: other countries' Big Macs, logged as such until a price is reported. |
| A row of the price file is wrong | Every witness of that country that runs `bigmac-feed` without a declared price reads it within the hour. The row names its source, so it can be checked and corrected. |
| Placeholder feeds sit in the middle | The median stays on placeholder values, whatever the market reads, as it did on [2026-11-03](#on-2026-11-03). |
| Witnesses run different feed software | The median takes whichever feed is in the middle. On 2026-12-16 that feed valued PIXA unlike the repository's software did ([today](#what-it-reads-today)). |

## Read it yourself

```bash
rpc() { curl -s -X POST https://api.pixagram.com -H 'Content-Type: application/json' \
  -d "{\"jsonrpc\":\"2.0\",\"method\":\"$1\",\"params\":$2,\"id\":1}"; }

rpc condenser_api.get_feed_history '[]'          # the 84 samples, the median, the lowest and highest
rpc condenser_api.get_witness_schedule '[]'      # the scheduled witnesses
rpc condenser_api.get_witness_by_account '["rex"]'   # one witness's feed and when it last published
```

A witness's feed is the `pxs_exchange_rate` field, and `last_pxs_exchange_update` is the time it was published.

To see what `bigmac-feed` v1.6.0 would publish now for a given country, without a key and without broadcasting anything:

```bash
docker run --rm pixarex/bigmac-feed:v1.6.0 --dry-run --once --witness=anyone --country=CH
```

Its last two lines name the Big Mac, each market that answered and the feed. A market that gave no fair value is named in a `WARNING` line before them.

## Inherited → changed

| | Steem / Hive | Pixa |
|---|---|---|
| What a feed states | HIVE per HBD, one US dollar | PIXA per PXS, one Big Mac |
| Currency of the reference | the US dollar | none privileged: each witness prices the Big Mac in its own currency |
| Feeds needed for a sample | 7 | a quorum of the scheduled witnesses |
| Samples in the median | 84 hourly samples since Steem's hardfork 16 (2016); 168 before | 84 |
| Median at genesis | none | 102 PIXA per PXS, set by the chain's code |
| Feed software | Each witness's choice, reading exchange prices | Each witness's choice; the `pixa-node-witness` repository ships `bigmac-feed` v1.6.0, which reads a local Big Mac from Pixa's price file and PIXA's fair value on two markets |
| Where the reference is defined | in the witnesses' software | same |

## Sources

- **Code**, at commit [`48f75a2`][pixa-commit]: the median, [database.cpp:2418-2533][db-2418]; the genesis seed, [database_init.cpp:433-441][init-433]; the window and feed age, [config.hpp:192-195][cfg-192].
- **Feed software:** `bigmac-feed` v1.6.0 at commit [`474e3a0`][f-commit], 2026-12-15: [README][f-readme]; the order book's fair value, [market.go:20-36][f-fair-doc], [79-101][f-fair] and [105-116][f-sweep]; the pool, [pixamarkets.go:12-30][f-pool-doc], [100-173][f-pool] and [175-211][f-hive]; several markets, [market.go:284-296][f-quotes]; the Big Mac, [bigmac.go:22-37][f-bm-const], [39-46][f-geo], [73-118][f-detect], [230-258][f-source], [260-271][f-pick], [273-303][f-euro] and [main.go:102-152][f-bm-choice]; the estimate, [estimate.go:16-34][f-est-doc] and [88-164][f-est]; currency conversion, [fx.go:14-37][f-fx] and [141-177][f-fx-rate]; the ratio, [feed.go:9-60][f-feed]; a round with no fair value, [main.go:190-200][f-novalue]. The price file at that commit: [`latest.csv`][f-prices]. Earlier versions: v1.0.2 at `c2de164`, v1.0.3 at `c88c43c`, v1.1.0 at [`b39f3d7`][f-110], v1.2.0 at [`7b03d87`][f-120], v1.3.0 at [`11f8ad1`][f-130], v1.4.0 at [`5a1b8c1`][f-140], v1.5.0 at [`1fc4b6b`][f-150]; the release dates of v1.4.0 to v1.6.0 are those of their images on Docker Hub. The `pixa-node-witness` repository's switches: [`704a68f`][w-704], [`1ef85bc`][w-1ef] and [pull request 9][w-pr9].
- **Readings of 2026-12-16, 22:09 UTC:** the program built from `474e3a0`, run with `--dry-run --once` for the United States, Switzerland, Japan, Brazil, Canada, the euro area, Montenegro, Indonesia and Uruguay; Coinstore's public order book (`/api/v1/market/depth/PIXAUSDT`) and Pixa Markets' pool and bridge (`/api/pools`, `/api/bridge`), read in the same minutes; the pool's price before the swap of 2026-12-12, computed from that swap and the reserves after it; the ECB rates of 2026-12-16, through Frankfurter.
- **Readings of 2026-11-03, 08:49 to 08:58 UTC:** the program built from `11f8ad1`, run with `--dry-run --once` for the United States, Switzerland, Japan, Brazil and the euro area; Coinstore's public order book, trades and daily candles for `PIXAUSDT` (`/api/v1/market/depth/PIXAUSDT`, `/api/v1/market/trade/PIXAUSDT`, `/api/v1/market/kline/PIXAUSDT`), read in the same minutes; the ECB rates of 2026-11-02, through Frankfurter.
- **Live values,** read at block 2,975,821 on 2026-12-16: `condenser_api.get_feed_history`, `condenser_api.get_witness_schedule`, `condenser_api.get_witness_by_account` for each scheduled witness, `condenser_api.get_dynamic_global_properties` and the `pxs_balance` of `pixa.omnibus`. Read at block 1,722,911 on 2026-11-03: `condenser_api.get_feed_history`, `condenser_api.get_witness_schedule`, `condenser_api.get_witnesses_by_vote`; the votes, `database_api.list_witness_votes`.
- **Feed history:** `condenser_api.get_account_history` for each scheduled witness, filtered to `feed_publish`: on 2026-12-16, with `witness_set_properties` for the witnesses that had no `feed_publish`; from 2026-11-01 to 2026-11-03, read on 2026-11-03; before that, as read on 2026-10-06.
- **The index:** [The Economist's Big Mac index data](https://github.com/TheEconomist/big-mac-data), which the feed read up to v1.3.0 and which the price file cites for the countries nobody has read yet.
- **Superseded:** [`bigmac-feed-agnostic`][agn] at commit `96b9d4a`, 2026-09-07.
- [Hive whitepaper](https://hive.io/whitepaper.pdf), §III.4 "Price Feed Consensus"; [Steem whitepaper, March 2016 edition](https://web.archive.org/web/20160815131730/https://steem.io/SteemWhitePaper.pdf), "Minimizing Fraudulent Feeds".
- **PXS design notes** (Pixagram, June 2026), §4.2 and the table of technical parameters.

[pixa-commit]: https://github.com/pixagram-blockchain/pixacore/tree/48f75a28840c24e5a5b42ccb4f94dc8668ecb443
[db-2418]: https://github.com/pixagram-blockchain/pixacore/blob/48f75a28840c24e5a5b42ccb4f94dc8668ecb443/libraries/chain/database.cpp#L2418-L2533
[db-2425]: https://github.com/pixagram-blockchain/pixacore/blob/48f75a28840c24e5a5b42ccb4f94dc8668ecb443/libraries/chain/database.cpp#L2425-L2443
[db-2445]: https://github.com/pixagram-blockchain/pixacore/blob/48f75a28840c24e5a5b42ccb4f94dc8668ecb443/libraries/chain/database.cpp#L2445
[db-2447]: https://github.com/pixagram-blockchain/pixacore/blob/48f75a28840c24e5a5b42ccb4f94dc8668ecb443/libraries/chain/database.cpp#L2447-L2448
[db-2459]: https://github.com/pixagram-blockchain/pixacore/blob/48f75a28840c24e5a5b42ccb4f94dc8668ecb443/libraries/chain/database.cpp#L2459-L2465
[db-2469]: https://github.com/pixagram-blockchain/pixacore/blob/48f75a28840c24e5a5b42ccb4f94dc8668ecb443/libraries/chain/database.cpp#L2469-L2474
[init-433]: https://github.com/pixagram-blockchain/pixacore/blob/48f75a28840c24e5a5b42ccb4f94dc8668ecb443/libraries/chain/database_init.cpp#L433-L441
[cfg-192]: https://github.com/pixagram-blockchain/pixacore/blob/48f75a28840c24e5a5b42ccb4f94dc8668ecb443/libraries/protocol/include/hive/protocol/config.hpp#L192-L195
[f-commit]: https://github.com/pixagram-blockchain/bigmac-feed/tree/474e3a0522e81c746acb892aaad0445eebdace53
[f-readme]: https://github.com/pixagram-blockchain/bigmac-feed/blob/474e3a0522e81c746acb892aaad0445eebdace53/README.md
[f-prices]: https://github.com/pixagram-blockchain/bigmac-feed/blob/474e3a0522e81c746acb892aaad0445eebdace53/latest.csv
[f-fair-doc]: https://github.com/pixagram-blockchain/bigmac-feed/blob/474e3a0522e81c746acb892aaad0445eebdace53/market.go#L20-L36
[f-fair]: https://github.com/pixagram-blockchain/bigmac-feed/blob/474e3a0522e81c746acb892aaad0445eebdace53/market.go#L79-L101
[f-sweep]: https://github.com/pixagram-blockchain/bigmac-feed/blob/474e3a0522e81c746acb892aaad0445eebdace53/market.go#L105-L116
[f-quotes]: https://github.com/pixagram-blockchain/bigmac-feed/blob/474e3a0522e81c746acb892aaad0445eebdace53/market.go#L284-L296
[f-pool-doc]: https://github.com/pixagram-blockchain/bigmac-feed/blob/474e3a0522e81c746acb892aaad0445eebdace53/pixamarkets.go#L12-L30
[f-pool]: https://github.com/pixagram-blockchain/bigmac-feed/blob/474e3a0522e81c746acb892aaad0445eebdace53/pixamarkets.go#L100-L173
[f-hive]: https://github.com/pixagram-blockchain/bigmac-feed/blob/474e3a0522e81c746acb892aaad0445eebdace53/pixamarkets.go#L175-L211
[f-bm-const]: https://github.com/pixagram-blockchain/bigmac-feed/blob/474e3a0522e81c746acb892aaad0445eebdace53/bigmac.go#L22-L37
[f-geo]: https://github.com/pixagram-blockchain/bigmac-feed/blob/474e3a0522e81c746acb892aaad0445eebdace53/bigmac.go#L39-L46
[f-detect]: https://github.com/pixagram-blockchain/bigmac-feed/blob/474e3a0522e81c746acb892aaad0445eebdace53/bigmac.go#L73-L118
[f-source]: https://github.com/pixagram-blockchain/bigmac-feed/blob/474e3a0522e81c746acb892aaad0445eebdace53/bigmac.go#L230-L258
[f-pick]: https://github.com/pixagram-blockchain/bigmac-feed/blob/474e3a0522e81c746acb892aaad0445eebdace53/bigmac.go#L260-L271
[f-euro]: https://github.com/pixagram-blockchain/bigmac-feed/blob/474e3a0522e81c746acb892aaad0445eebdace53/bigmac.go#L273-L303
[f-bm-choice]: https://github.com/pixagram-blockchain/bigmac-feed/blob/474e3a0522e81c746acb892aaad0445eebdace53/main.go#L102-L152
[f-est-doc]: https://github.com/pixagram-blockchain/bigmac-feed/blob/474e3a0522e81c746acb892aaad0445eebdace53/estimate.go#L16-L34
[f-est]: https://github.com/pixagram-blockchain/bigmac-feed/blob/474e3a0522e81c746acb892aaad0445eebdace53/estimate.go#L88-L164
[f-fx]: https://github.com/pixagram-blockchain/bigmac-feed/blob/474e3a0522e81c746acb892aaad0445eebdace53/fx.go#L14-L37
[f-fx-rate]: https://github.com/pixagram-blockchain/bigmac-feed/blob/474e3a0522e81c746acb892aaad0445eebdace53/fx.go#L141-L177
[f-feed]: https://github.com/pixagram-blockchain/bigmac-feed/blob/474e3a0522e81c746acb892aaad0445eebdace53/feed.go#L9-L60
[f-novalue]: https://github.com/pixagram-blockchain/bigmac-feed/blob/474e3a0522e81c746acb892aaad0445eebdace53/main.go#L190-L200
[f-110]: https://github.com/pixagram-blockchain/bigmac-feed/commit/b39f3d74a564c2a1aba9b776ce48d249b905c570
[f-120]: https://github.com/pixagram-blockchain/bigmac-feed/commit/7b03d87b3b0885d5d9482d8781e5cd7f688396d3
[f-130]: https://github.com/pixagram-blockchain/bigmac-feed/commit/11f8ad1a4546440416c405f5afcd23e51434ae7c
[f-140]: https://github.com/pixagram-blockchain/bigmac-feed/commit/5a1b8c185a32b0b04233f299d25019d0346ddd0e
[f-150]: https://github.com/pixagram-blockchain/bigmac-feed/commit/1fc4b6b6983ad11475d9cd7bdc0c008a49b1ed17
[w-704]: https://github.com/pixagram-blockchain/pixa-node-witness/commit/704a68f8225ba768226dea3495095e9b9cc0bd1c
[w-1ef]: https://github.com/pixagram-blockchain/pixa-node-witness/commit/1ef85bcc9f5fb4ac4d062362e57cb8036b718c54
[w-pr9]: https://github.com/pixagram-blockchain/pixa-node-witness/pull/9
[agn]: https://github.com/pixagram-blockchain/bigmac-feed-agnostic/tree/96b9d4a1f1a203d1fedbf603e7769f005c77cfba
