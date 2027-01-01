# Network Timeline

> **Status: Live.** Dated from the chain's blocks, the repositories' commits and the published documents. Last entry 2026-12-30.

Every dated fact about the Pixa network in one place: what happened, when, and where the date comes from. Each entry is a block timestamp, a commit, a release or a document, so it can be checked. Events that are only planned are on the [Roadmap](../01-start-here/roadmap.md); the Steem and Hive history that leads up to genesis is on [From STEEM to HIVE to PIXA](../01-start-here/from-steem-to-hive-to-pixa.md).

Times are UTC. Blocks come every 3 seconds, but a slot is missed now and then, so a block's time is read from `condenser_api.get_block_header`, not computed from its number: by 2026-10-08 the head block, 979,867, sat 1,075 slots, about 54 minutes, behind where an unbroken sequence would put it. Where PXS is mentioned, PXS promises no price; the feed figures are the witnesses' reference, not a market.

## Before genesis

| Date | Event | Source |
|---|---|---|
| 2016-07-06 | Daniel Larimer publishes the three-phase plan for Steem that Pixagram's design answers | [The Plan Revisited](the-plan-revisited.md) |
| 2020-03-20 | Hive forks from Steem; Pixa's code descends from Hive's | [From STEEM to HIVE to PIXA](../01-start-here/from-steem-to-hive-to-pixa.md#the-2020-split) |
| 2025-11-19 | Hive's hardfork 28, the last one Pixa inherits; hived 1.28.7 is the release Pixa forks | [From STEEM to HIVE to PIXA](../01-start-here/from-steem-to-hive-to-pixa.md) |
| 2025-12-20 | Pixagram's essay "How Pixagram Completes the Vision for Blockchain World Domination" | [Essays](essays.md) |
| 2026-05-01 | `@pixagram/dpixa` 1.5.4, the JavaScript library, at its last commit | [SDKs and Libraries](../09-developers/sdks-and-libraries.md) |
| August 2026 | Pixa Rex S.A. replaces Pixa Operations S.A. as the operator | [Who Does What](../01-start-here/who-does-what.md) <!-- retired-ok --> |
| 2026-08-18 to 08-28 | PAPH 3.0.0 to 5.3.0, the perceptual hash library | [PAPH](../15-search-and-indexing/paph.md) |

## 2026-09: genesis and hardfork 29

| Date and time | Block | Event | Source |
|---|---|---|---|
| 2026-09-04 12:00:00 | 0 | **Genesis.** Three balances written: 75,000,000 VESTS to `pixa.rex`, 25,000,000 VESTS to `pixa.team`, backed by 100,000,000 PIXA in the vesting fund, and the fund's seed, 245,098.039 PXS, to `pixa.omnibus`. Hive's hardforks 1 to 28 apply at block 1. The feed starts at 102.000 PIXA per PXS, set by the code. | [Genesis and Distribution](../04-tokens-and-economy/genesis-and-distribution.md); `get_block_header [1]` |
| 2026-09-04 12:00:03 | 1 | The first block, produced by `initminer` | `condenser_api.get_block_header` |
| 2026-09-04 17:39 | | The witnesses' first feed: 51.000 PIXA per PXS, from the January 2026 Big Mac index at a 0.12 USD placeholder for PIXA | [Oracle and Price Feed](../05-pixa-supra/oracle-and-price-feed.md#what-it-has-read-since-genesis) |
| 2026-09-04 18:32 to 18:40 | | `pixa.team` distributes 16,510,000 VESTS to six accounts | [Genesis and Distribution](../04-tokens-and-economy/genesis-and-distribution.md) |
| 2026-09-05 | | pixa.org publishes the node operator guide, version 1.0 | [Become a Witness](../10-node-operators/become-a-witness.md) |
| 2026-09-05 18:12 | | `pixa.rex` distributes 15,750,000 VESTS to the operator's working account `pixa` and two others | [Genesis and Distribution](../04-tokens-and-economy/genesis-and-distribution.md) |
| 2026-09-07 12:37 | | The feed moves to 51.833 PIXA per PXS: the July 2026 index edition, 6.22 USD | [Oracle and Price Feed](../05-pixa-supra/oracle-and-price-feed.md#what-it-has-read-since-genesis) |
| 2026-09-12 | | The first communities; 12 by 2026-10-04, including the Proposals, Governance and Development portals | [Roadmap](../01-start-here/roadmap.md) |
| 2026-09-13 11:18 | | Proposal 0, the first DPF proposal, by `matias`: a one-day test of the fund's threshold | `database_api.list_proposals` |
| 2026-09-16 | | The witnesses upgrade to 1.29.0 and signal hardfork 29 for 2026-09-18 12:00 | [Protocol Upgrades](../07-governance/protocol-upgrades.md#hardfork-29) |
| 2026-09-16 09:48 | 342,000 | Enough witnesses have signalled; hardfork 29 is scheduled | `get_block_header [342000]` |
| 2026-09-18 12:00:00 | 402,205 | **Hardfork 29.** The reward fund's denominator is reset, so payouts stop rounding to nothing; the hardfork quorum scales to the witnesses present. Block produced by `nodeprime`. | [Protocol Upgrades](../07-governance/protocol-upgrades.md#hardfork-29) |
| 2026-09-18 12:05:30 | 402,315 | The first author reward ever paid | [Roadmap](../01-start-here/roadmap.md#sources) |
| 2026-09-18 12:17 | | Commit `48f75a2` merges the hardfork-29 branch and records block 402,205 in the code | [`pixacore` repository](https://github.com/pixagram-blockchain/pixacore/commit/48f75a28840c24e5a5b42ccb4f94dc8668ecb443) |
| 2026-09-24 10:37 | | Proposal 2, the return proposal of `pixa.omnibus`: 1,000,000 PXS a day until 2036-09-24, the threshold below which no proposal is paid | [Decentralized Pixa Fund](../07-governance/decentralized-pixa-fund.md) |
| 2026-09-24 10:54 | | Proposal 1, by `rex`: 110.000 PXS a day until 2026-12-31 to cover account creation | [Decentralized Pixa Fund](../07-governance/decentralized-pixa-fund.md) |

## 2026-10: hardfork 30

| Date and time | Block | Event | Source |
|---|---|---|---|
| 2026-10-04 | | The app's code at commit `ca1d157`, version 2.0.0, from which the product pages are described | [`pixagram-ui-dev`](https://github.com/pixagram-blockchain/pixagram-ui-dev/commit/ca1d15762b52ec08f33c69ca9afa34bb78c0df52) |
| 2026-10-05 23:36:12 | 905,693 | Hivemind stops multiplying vote rshares by a million: votes before this block weigh a million times votes after it in Hot and Trending until the older posts pay out, around 2026-10-12. An inherited indexer rule, not a chain event. | [Feed and Discovery](../14-product/feed-and-discovery.md#how-hot-and-trending-are-ranked) |
| 2026-10-06 08:11 to 08:50 | | Commits `eb4574a` and `d986a23`: hardfork 30 written and reviewed | [`pixacore` repository](https://github.com/pixagram-blockchain/pixacore/commits/746118eb3b87dcca768b72fa262ad2aa63e1f177) |
| 2026-10-06 13:32 to 15:32 | 922,413 to 924,776 | The nine witnesses upgrade to 1.30.0 and signal hardfork 30 for 2026-10-07 12:00, `initminer` first and `nodeprime` last | Block headers' `hardfork_version_vote` extensions |
| 2026-10-07 12:00:00 | 949,330 | **Hardfork 30.** The vote dust threshold falls from 50,000,000 to 50,000 rshares; witness pay per block is the nominal share while fewer than 21 witnesses run; DPF funding and proposal pay stop truncating; custom operations are priced by size; a transaction may carry at most 1,000 signatures; owner-key history is recorded from here on. Block produced by `rex`. | [Protocol Upgrades](../07-governance/protocol-upgrades.md#hardfork-30) |
| 2026-10-07 12:42 | | Tag `v1.30.0`, commit `746118e`, merges the branch and records block 949,330 | [`pixacore` repository](https://github.com/pixagram-blockchain/pixacore/commit/746118eb3b87dcca768b72fa262ad2aa63e1f177) |
| 2026-10-08 | | 8 witnesses scheduled, all on 1.30.0; 6 public API nodes | `condenser_api.get_witness_schedule`, `get_witnesses_by_vote` |

## 2026-10 and 2026-11: a market for PIXA, and the feed reads it

| Date and time | Block | Event | Source |
|---|---|---|---|
| 2026-10-15 12:55 | | Tag `v1.30.1`, "Bastion Anchor", commit `7191f18`: a maintenance release that merges upstream Hive 1.28.8, with no hardfork | [`pixacore` repository](https://github.com/pixagram-blockchain/pixacore/commit/7191f1848957d2378691b2cff8a84a37e4c71ad9) |
| 2026-10-15 14:57 | | The `pixa-node-witness` repository moves to 1.30.1 | [`pixa-node-witness` commit `fd14ef4`](https://github.com/pixagram-blockchain/pixa-node-witness/commit/fd14ef42a27d793577f52b02e963b0e7182da19d) |
| 2026-10-15 | | The first trades in PIXA on a market: the PIXA/USDT pair on Coinstore, the market the price feed reads | Coinstore's daily candles, `/api/v1/market/kline/PIXAUSDT` |
| 2026-10-16 07:09 | | `bigmac-feed` v1.1.0 values PIXA at the pair's last trade, and uses the 0.12 USD placeholder only while the pair has not traded | [`bigmac-feed` commit `b39f3d7`](https://github.com/pixagram-blockchain/bigmac-feed/commit/b39f3d74a564c2a1aba9b776ce48d249b905c570) |
| 2026-10-21 19:04 | | `bigmac-feed` v1.2.0 prices the Big Mac of the country the server runs in, converted to dollars at the survey's rate | [`bigmac-feed` commit `7b03d87`](https://github.com/pixagram-blockchain/bigmac-feed/commit/7b03d87b3b0885d5d9482d8781e5cd7f688396d3) |
| 2026-10-27 21:21:21 | 1,536,297 | The schedule holds 21 witnesses for the first time: 20 elected and the timeshare slot. From this block an elected witness's block pays 21/25 of the nominal share, 0.118999 VESTS | [Consensus and Block Production](../11-protocol-reference/consensus-and-block-production.md#how-a-round-is-paid) |
| 2026-10-30 11:02 | | `bigmac-feed` v1.3.0: the order book's fair value instead of the last trade, and the Big Mac in its local currency, so no currency is privileged | [`bigmac-feed` commit `11f8ad1`](https://github.com/pixagram-blockchain/bigmac-feed/commit/11f8ad1a4546440416c405f5afcd23e51434ae7c) |
| 2026-10-30 11:55 | | The `pixa-node-witness` repository moves to `pixarex/bigmac-feed:v1.3.0` and drops the 0.12 USD placeholder | [`pixa-node-witness` commit `704a68f`](https://github.com/pixagram-blockchain/pixa-node-witness/commit/704a68f8225ba768226dea3495095e9b9cc0bd1c) |
| 2026-11-02 16:21 to 2026-11-03 08:27 | | Six witnesses move from the placeholder or the last trade to readings of the order book | `feed_publish` in `condenser_api.get_account_history` |
| 2026-11-03 08:52 | 1,722,911 | 21 witnesses scheduled, all on 1.30.1. Their feeds take ten values, from 31.731 to 70.792 PIXA per PXS; seven are still the placeholder, and the median, 51.000, rests on placeholder values | [Oracle and Price Feed](../05-pixa-supra/oracle-and-price-feed.md#on-2026-11-03) |
| 2026-11-20 00:41 | | `bigmac-feed` v1.4.0 reads the Big Mac's pick-up price from Pixa's own file, one row per country, instead of The Economist's index | [`bigmac-feed` commit `5a1b8c1`](https://github.com/pixagram-blockchain/bigmac-feed/commit/5a1b8c185a32b0b04233f299d25019d0346ddd0e) |

## 2026-12: hardfork 31

| Date (UTC) | Block | Event | Source |
|---|---|---|---|
| 2026-11-24 14:38 | | The node's code moves to a new repository, `pixagram-blockchain/pixacore`, which names the PIXA and PXS fields after Pixa. The indexer and the client move the same way, to `pixamind` (created 2026-11-20) and `pixaclient` (2026-11-24); each keeps the earlier history | [`pixacore` pull request 1](https://github.com/pixagram-blockchain/pixacore/pull/1) |
| 2026-12-10 08:40 | | NFTs, the voting bar and the author reward curve, until then written as hardfork 32, are folded into hardfork 31 and dated 2026-12-21 12:00 | [`pixacore` pull request 5](https://github.com/pixagram-blockchain/pixacore/pull/5) |
| 2026-12-10 09:47 | | Tag `v1.31.0`, commit `1d23b6e`, with binaries. Its full build, the one the Docker image makes, does not compile | [`pixacore` release](https://github.com/pixagram-blockchain/pixacore/releases/tag/v1.31.0) |
| 2026-12-12 00:23 | | Tag `v1.31.1`, commit `75e1cf0`: 1.31.0 with the build fixed. HAF `v1.31.1` and Pixamind `v1.0.0`, the indexer that replaces Hivemind, are tagged in the same minute. Pixagram's HAF has since been named PAF, and its repository `paf` | [`pixacore`](https://github.com/pixagram-blockchain/pixacore/releases/tag/v1.31.1), [`paf`](https://github.com/pixagram-blockchain/paf/releases/tag/v1.31.1) and [`pixamind`](https://github.com/pixagram-blockchain/pixamind/releases/tag/v1.0.0) releases |
| 2026-12-12 00:25 to 01:14 | | The images `pixarex/pixamind:1.0.0`, `pixarex/pixacore:1.31.1` and `pixarex/haf:1.31.1` are published. They are named after their repositories, under `pixarex` on Docker Hub; the images up to 1.30.1 were `pixadock/pixagram`, `pixadock/pixagram-haf` and `pixadock/hivemind` | Docker Hub, `hub.docker.com/v2/repositories/pixarex/…/tags` |
| 2026-12-12 09:11 | | The two node setups, since renamed `pixa-node-witness` and `pixa-node-api`, move to the 1.31.1 images, and their services take the names `pixacore`, `haf` and `pixamind` | [`pixa-node-witness` commit `c709729`](https://github.com/pixagram-blockchain/pixa-node-witness/commit/c709729), [`pixa-node-api` commit `669f60a`](https://github.com/pixagram-blockchain/pixa-node-api/commit/669f60a) |
| 2026-12-12 09:57 | 2,847,222 | 21 witnesses scheduled, all on 1.30.1; 17 have to run 1.31 for hardfork 31 to apply | `condenser_api.get_witness_schedule` |
| 2026-12-14 15:08 | | `bigmac-feed` v1.5.0 also values PIXA on the WPIXA / SWAP.HIVE pool on Hive Engine, as Pixa Markets reports it, and uses the median of its two markets | [`bigmac-feed` commit `1fc4b6b`](https://github.com/pixagram-blockchain/bigmac-feed/commit/1fc4b6b6983ad11475d9cd7bdc0c008a49b1ed17) |
| 2026-12-14 17:59 | | The `pixa-node-witness` repository moves from `pixarex/bigmac-feed:v1.3.0` to `v1.5.0` | [`pixa-node-witness` commit `1ef85bc`](https://github.com/pixagram-blockchain/pixa-node-witness/commit/1ef85bcc9f5fb4ac4d062362e57cb8036b718c54) |
| 2026-12-15 10:38 | | `bigmac-feed` v1.6.0 prices the Big Mac of a country or territory without a row in the price file at the median of its region | [`bigmac-feed` commit `474e3a0`](https://github.com/pixagram-blockchain/bigmac-feed/commit/474e3a0522e81c746acb892aaad0445eebdace53) |
| 2026-12-16 22:09 | 2,975,821 | 21 witnesses scheduled, 14 on 1.31.1 and 7 on 1.30.1. Their feeds take 14 values, from 51.000 to 2,221.474 PIXA per PXS, and three are still the placeholder. The median of the samples is 1,558.010; the debt limit is passed, so conversions use 1,121.857 and PXS printing is off | [Oracle and Price Feed](../05-pixa-supra/oracle-and-price-feed.md#what-it-reads-today) |
| 2026-12-21 12:00 | 3,107,583 | **Hardfork 31.** Artworks can be minted and traded as NFTs; a full vote costs 3% of the mana bar and the bar recharges 15% a day; the author reward curve pays the most-voted posts more | [Protocol Upgrades](../07-governance/protocol-upgrades.md#hardfork-31) |
| 2026-12-30 | | The images for hardfork 32 are public: `pixarex/pixacore:1.32.1`, `pixarex/paf:1.32.1` and `pixarex/pixamind:1.1.0`. `@pixagram/dpixa` 1.10.0 is on npm | Docker Hub; npm |
| 2026-12-30 09:56 | | pixagram.com is built with dpixa 1.10.0. The conversion limits in the wallet and the two lists on the witness page appear when hardfork 32 starts | pixagram.com, commit `8632d5d` |

What hardfork 31 changed is on [Hardfork 31](../07-governance/hardfork-31.md). What hardfork 32 changed, in force since 2026-12-31 12:00 UTC, is on [Hardfork 32](../07-governance/hardfork-32.md).

## Figures over time

Values a reader may want to compare with today's. Each is the value at the date given; the live value is one call away ([Chain Parameters](../21-reference/chain-parameters.md#reading-live-values)).

| Figure | 2026-09-04 | 2026-10-05 | 2026-10-08 | 2026-11-03 | Call |
|---|---|---|---|---|---|
| Median feed, PIXA per PXS | 102.000, then 51.000 | 51.833 | 51.833 | 51.000 | `get_current_median_history_price` |
| Scheduled witnesses | 1 (`initminer`) | 9 | 8 | 21 | `get_witness_schedule` |
| Witness pay per block | | 0.329 PIXA | 0.141 PIXA | 0.119 PIXA elected, 0.596 timeshare | `producer_reward` operations |
| Vote dust deduction | 50,000,000 rshares | 50,000,000 | 50,000 | 50,000 | code |
| Smallest full vote that counts | 2,500 Pixa Power | 2,500 | 2.5 | 2.5 | code |
| Reward fund balance | 0 | 481,746.405 PIXA | 517,193.258 PIXA | 506,129.928 PIXA | `get_reward_fund` |
| Accounts | 9, three of them with balances | 83 | 100 | 224 | `get_account_count` |
| PIXA supply | 100,000,000 | | 100,778,228.955 | 100,931,814.101 | `get_dynamic_global_properties` |
| PXS supply | 245,098.039 | | 250,870.204 | 261,134.493 | `get_dynamic_global_properties` |

## How to date something yourself

```bash
rpc() { curl -s -X POST https://api.pixagram.com -H 'Content-Type: application/json' \
  -d "{\"jsonrpc\":\"2.0\",\"method\":\"$1\",\"params\":$2,\"id\":1}"; }

rpc condenser_api.get_block_header '[949330]'            # the timestamp and producer of a block
rpc database_api.get_hardfork_properties '{}'            # last hardfork and its block
rpc account_history_api.get_ops_in_block '{"block_num":949330,"only_virtual":true}'   # the hardfork operation
```

A transaction's block is in its account history (`condenser_api.get_account_history`); a post's creation time is in `bridge.get_post`.

## Sources

- **Chain:** `condenser_api.get_block_header` for blocks 1, 342,000, 402,205, 864,000, 905,693 and 949,330; `block_api.get_block_range` over blocks 900,000 to 949,330 for the `hardfork_version_vote` extensions; `database_api.list_proposals`; `condenser_api.get_witness_schedule` and `get_witnesses_by_vote` on 2026-10-05, 2026-10-08 and 2026-11-03; `get_dynamic_global_properties` and `get_reward_fund` on 2026-10-08 and 2026-11-03; `feed_publish` operations from `condenser_api.get_account_history` for 2026-11-01 to 2026-11-03.
- **Repositories:** [`pixacore`](https://github.com/pixagram-blockchain/pixacore) commit dates for `48f75a2`, `eb4574a`, `d986a23`, `8e50002`, `746118e` and `7191f18`; [`bigmac-feed`](https://github.com/pixagram-blockchain/bigmac-feed) and [`pixa-node-witness`](https://github.com/pixagram-blockchain/pixa-node-witness) commit dates, in UTC; [`pixagram-ui-dev`](https://github.com/pixagram-blockchain/pixagram-ui-dev) commit `ca1d157`; [`pixaclient`](https://github.com/pixagram-blockchain/pixaclient) commit `fddb47d`; [`paph-js`](https://github.com/pixagram-blockchain/paph-js) CHANGELOG.
- **Market:** Coinstore's public daily candles for `PIXAUSDT`, read on 2026-11-03.
- **Documents:** pixa.org's node operator guide, version 1.0 of 2026-09-05; the essays listed on [Essays](essays.md).
- The other pages cited in each row hold the detail and their own sources.
