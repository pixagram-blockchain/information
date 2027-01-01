# Hardfork 31

> **Status: Live.** Hardfork 31 has been active since block 3,107,583 (2026-12-21 12:00 UTC). The page was written on 2026-12-12, before it applied; the figures of the replay are from then.

Hardfork 31 changes three things in the same block: artworks can be minted and traded as NFTs by the chain itself, a full-strength vote costs more voting mana and the bar refills more slowly, and the reward fund is divided between posts by a new curve. This page says what changed, when, and what each kind of reader had to do. Accounts, keys and balances were not touched.

## At a glance

| | Until hardfork 31 | From hardfork 31 |
|---|---|---|
| NFTs | none; a post is not an NFT | the author of a post can mint it in 1 to 10,000 copies, and copies are offered, bought and given with one operation |
| Cost of a full-strength vote | 2% of the full mana bar | 3% |
| Voting mana recharge | 20% a day, 5 days from empty | 15% a day, 6 days 16 hours from empty |
| Full-strength votes a day that keep the bar steady | about 10 | 5 |
| Delegation return | 5 days | 7 days |
| Author reward curve | convergent linear: every vote is worth about the same | capped quadratic: a vote is worth more the more votes its post has, from 30% of a full vote up to a full vote |
| Curation share and curve | 40%, convergent square root | same |
| Vote dust deduction, downvote mana, Resource Credits recharge | 50,000 rshares · 25% of voting mana · 5 days | same |
| Node release | 1.30.1 | 1.31.1 |

Every value, with its source in the code, is on [Chain Parameters](../21-reference/chain-parameters.md#from-hardfork-31).

## When it applies

1. **The time is compiled in.** Release 1.31 names hardfork 31 for 2026-12-21 12:00:00 UTC. A vote of the witnesses cannot move it earlier ([Protocol Upgrades](protocol-upgrades.md#how-a-hardfork-activates)).
2. **The quorum is 17 of 21.** The chain counts, among the scheduled witnesses that produced a block in the last 42 blocks, those that run 1.31 and vote for the hardfork. With 21 producing, 17 are required (`hardfork_required_witnesses`; [how the quorum scales](../11-protocol-reference/consensus-and-block-production.md)). A witness that produces no block is not counted.
3. **With fewer than 17, it waits.** The hardfork then applies in the first block for which the seventeenth witness has upgraded, however long after 12:00 UTC that is.
4. **A node left on 1.30.1 stopped at that block.** It does not know hardfork 31 and refuses the first block that carries it. Blocks signed by a witness still on an older version have been refused since then.

Until that block a 1.31 node followed the old rules, so a node could move to it at any time before.

**Two releases carry it.** 1.31.0 was tagged on 2026-12-10. Its full build, the one the Docker image makes, did not compile, so it has binaries and no image. 1.31.1, tagged on 2026-12-12, is 1.31.0 with that build fixed and nothing else changed; both vote for the same hardfork. 1.31.1 followed the chain until [hardfork 32](hardfork-32.md) (2026-12-31 12:00 UTC), which needs 1.32.1.

**The name.** Until release 1.31.0, the NFTs, the voting bar and the reward curve were written as a separate hardfork 32. They were folded into hardfork 31 before either was scheduled, so a text from before 2026-12-10 that names hardfork 32 means this one. The number now belongs to a different upgrade, [Hardfork 32](hardfork-32.md) of release 1.32.1.

Check the state yourself:

```bash
rpc() { curl -s -X POST https://api.pixagram.com -H 'Content-Type: application/json' \
  -d "{\"jsonrpc\":\"2.0\",\"method\":\"$1\",\"params\":$2,\"id\":1}"; }

rpc database_api.get_hardfork_properties '{}'   # last_hardfork: 31 or higher
rpc condenser_api.get_witness_schedule '[]'     # majority_version, hardfork_required_witnesses
rpc condenser_api.get_witness_by_account '["nodeprime"]'   # running_version, hardfork_version_vote, hardfork_time_vote
```

A witness on 1.31.1 reports `running_version` 1.31.1, `hardfork_version_vote` 1.31.0 and `hardfork_time_vote` 2026-12-21T12:00:00.

## Native NFTs

The chain itself mints and trades NFTs. No contract and no second chain are involved, and the chain never holds funds for a sale: a purchase moves the price from the buyer to the seller and the author in one operation.

- **Minting.** The author of a root post mints it as an NFT in 1 to 10,000 copies, called editions and numbered from 1. Minting costs 1.000 PXS per copy, and the fee is burned.
- **Terms fixed for good.** At minting the author sets a royalty of 0 to 25% and the full text of the licence, up to 72 KiB. Neither can change afterwards, and a minted post can no longer be edited or deleted.
- **Offers.** The owner of a copy offers it at a fixed price in PXS, with an end date or none, and can withdraw the offer. There are no auctions and no bids.
- **Purchases.** A buyer pays the asking price. The author receives the royalty, rounded down to 0.001 PXS, unless the author is the seller; the seller receives the rest.
- **The reserve.** The copies that never left the author and have no offer of their own form the reserve. The author can offer the whole reserve at one price, and each buyer receives its lowest-numbered copy. All of that price goes to the author.
- **Gifts and burning.** The owner can give a copy to another account, without payment and so without royalty. A copy given to `null` is burned: it keeps its number and nobody can sign for it.

PXS promises no price; here it is only the unit that prices and fees are counted in ([PXS at a Glance](../05-pixa-supra/pxs-at-a-glance.md)). The rules in full are on [NFTs and Marketplace](../17-marketplace/nfts-and-marketplace.md), and the operation's fields on the [Operations Reference](../11-protocol-reference/operations-reference.md#nfts).

## The voting bar

A full-strength vote spends 3% of the full mana bar instead of 2%, and the bar refills by 15% of its size a day instead of 20%. The same stake therefore sustains 5 full-strength votes a day, where it sustained about 10, and each of them carries 1.5 times the rshares. An account that votes at full strength all day, as automated voters do, has a quarter less to spend in a day; an account that casts a few votes carries half as much again with each. Weight moves from voting on everything toward choosing.

- **What a bar had refilled is kept.** At the hardfork block every account's bar is first brought up to date at the old rate, then the new values apply.
- **Delegations return after 7 days** instead of 5. A delegation removed before the hardfork keeps its return date.
- **Unchanged:** the dust deduction every vote pays, the separate downvote mana, and the recharge of Resource Credits, which stays at 5 days.

[Voting and Curation](../02-social-layer/voting-and-curation.md#from-hardfork-31) has the arithmetic.

## Author rewards

Until hardfork 31 a vote moved about the same reward whatever post it landed on. Since hardfork 31 a vote is worth more the more votes its post has, between two bounds:

- **A floor.** A vote on the smallest post is worth 30% of a vote on a post at the ceiling.
- **A ceiling.** Above it every vote counts in full, and no more than that. The ceiling is not a constant: it follows the votes of the last 15 days, and is 290% of the post size above which half of those votes sit.

The result is that the most-voted posts are paid more and the others less. Replaying the 7,003 posts that were paid in the 15 days before block 2,738,967 (2026-12-08) by the new rule gives:

| Posts, by rank | Share of the reward fund until hardfork 31 | From hardfork 31 |
|---|---|---|
| Top 3% | 23.2% | 34.2% |
| Next 17% | 49.0% | 49.7% |
| Other 80% | 27.8% | 16.1% |

On that data the post at the 1% rank is paid 1.5 times what it was paid, the post at the 10% rank the same, and the median post about half. These are yesterday's votes paid by tomorrow's rule: voters will not vote the same way under it, and the figures leave out downvotes and the 0.020 PXS minimum payout.

Curation is unchanged: 40% of a post's reward, by the same curve as today. [Proof-of-Brain](../02-social-layer/proof-of-brain.md#from-hardfork-31) has the formula.

## Changes carried over from Hive

Hardfork 31 also switches on the five consensus changes of upstream Hive's hardfork 29, which release 1.30.1 had merged without activating:

- a recurrent transfer with one execution left can be modified;
- the limit on the size of an authority can no longer be passed by way of account recovery;
- a limit order naming an asset that does not exist is refused;
- Resource Credits become part of consensus: a block holding a transaction its account cannot pay for is invalid, where before each node only declined to relay such a transaction;
- every proposal id is checked when proposals are removed.

Pixa's hardforks 29 and 30 are its own, which is why Hive's hardfork 29 carries the number 31 here ([From STEEM to HIVE to PIXA](../01-start-here/from-steem-to-hive-to-pixa.md)).

## What to do

| You | Had to do before 2026-12-21 12:00 UTC |
|---|---|
| Use Pixagram | Nothing. |
| Run a witness | Move to 1.31.1: a pull and one replay of about a minute ([Become a Witness](../10-node-operators/become-a-witness.md#upgrade-to-1311-for-hardfork-31)). |
| Run a consensus or seed node | Move to 1.31.1 the same way ([Run a Node](../10-node-operators/run-a-node.md#upgrade-to-a-new-hived-version)). |
| Run an API node | Move the node, PAF and the indexer together; PAF and the indexer sync again, in about a quarter of an hour ([Run an API Node](../10-node-operators/run-an-api-node.md#upgrade-to-1311-for-hardfork-31)). |
| Build an application | Read the four points below. |

**For applications**

1. **Do not hard-code 2% and 5 days.** Read `vote_power_reserve_rate` and `voting_mana_regeneration_seconds` from `get_dynamic_global_properties`.
2. **An estimate of a pending payout has to apply the curve.** `rshares × reward_balance ÷ recent_claims` is right only for a post at the ceiling, and up to 3.3 times too high for a small one. With *c* = `author_reward_ceiling` from `get_reward_fund`, the claim is `rshares × min(rshares + 3c ÷ 10, c) ÷ c`, in whole numbers, and `rshares` while *c* is 0. The `pending_payout_value` that the API returns for a post already applies it.
3. **Read both spellings of the PXS and PIXA fields.** From release 1.31 the node writes Pixa's names in operations (`pxs_payout`, `pixa_payout`, `reward_pixa`, `percent_pxs` and 12 more) and still accepts Hive's ([Differences from Hive](../09-developers/differences-from-hive.md#from-release-131)).
4. **An offer with no end date reads `1969-12-31T23:59:59`** in the node's JSON. Treat a time before 1970 as that time plus 4,294,967,296 seconds. The indexer's `pixamind_nft` methods return real dates and leave the field out.

## Known limits

- **It rewards piling on.** A vote on a post near the ceiling moves up to 3.3 times the reward of a vote on a post nobody has seen yet. That is the purpose of the curve, and it also pays a large holder who votes for its own post about one and a half times its share of the votes. Downvotes are the only counterweight.
- **Most posts are paid less.** On the replay above the median post is paid 0.49 times what it was, and 33% of the posts with votes reach the minimum payout, down from 40%.
- **Whoever holds about half of all votes moves the ceiling.** Below that, one post counts for at most four times the level the ceiling is read from.
- **The first two weeks differ.** The first ceiling is read from posts whose votes are not final, while every vote already carries 1.5 times the rshares. Until 15 days have passed, posts reach the ceiling more easily, so the curve is flatter than later.
- **An NFT is a record on this chain, not a legal title.** The chain stores who owns each copy and the SHA-256 of the licence text; what the licence grants is a matter between the parties ([Permanence and Provenance](../03-art-on-chain/permanence-and-provenance.md)).

## Inherited → changed

| | Steem / Hive | Pixa from hardfork 31 |
|---|---|---|
| NFTs | none in the protocol; built by second-layer applications | one operation of the chain, `nft_operation` |
| Vote cost and recharge | 2% of the full bar; 5 days | 3%; 6 days 16 hours |
| Delegation return | 5 days | 7 days |
| Author reward curve | Steem 2016: quadratic, without bounds; Steem HF19 (2017): linear; Hive: convergent linear | Steem's first curve between a floor of 30% and a ceiling that follows recent votes |
| Hive's hardfork 29 | hardfork 29 | part of hardfork 31 |

## Sources

- **Code**, at tag [`v1.31.1`](https://github.com/pixagram-blockchain/pixacore/tree/75e1cf0221289ecafad04ded7d7d94322ac9c780) of `pixagram-blockchain/pixacore`:
  - the hardfork, its time and what it gates: [1_31.hf](https://github.com/pixagram-blockchain/pixacore/blob/75e1cf0221289ecafad04ded7d7d94322ac9c780/libraries/protocol/hardfork.d/1_31.hf);
  - the voting bar, the reward curve and the NFT limits: [config.hpp:270-272](https://github.com/pixagram-blockchain/pixacore/blob/75e1cf0221289ecafad04ded7d7d94322ac9c780/libraries/protocol/include/hive/protocol/config.hpp#L270-L272), [290-296](https://github.com/pixagram-blockchain/pixacore/blob/75e1cf0221289ecafad04ded7d7d94322ac9c780/libraries/protocol/include/hive/protocol/config.hpp#L290-L296) and [340-349](https://github.com/pixagram-blockchain/pixacore/blob/75e1cf0221289ecafad04ded7d7d94322ac9c780/libraries/protocol/include/hive/protocol/config.hpp#L340-L349);
  - the quorum: [config.hpp:230](https://github.com/pixagram-blockchain/pixacore/blob/75e1cf0221289ecafad04ded7d7d94322ac9c780/libraries/protocol/include/hive/protocol/config.hpp#L230) and [witness_schedule.cpp:486](https://github.com/pixagram-blockchain/pixacore/blob/75e1cf0221289ecafad04ded7d7d94322ac9c780/libraries/chain/witness_schedule.cpp#L486);
  - the release notes: [`doc/hf31-nft-and-voting-bar.md`](https://github.com/pixagram-blockchain/pixacore/blob/75e1cf0221289ecafad04ded7d7d94322ac9c780/doc/hf31-nft-and-voting-bar.md), [`doc/hf31-reward-curve.md`](https://github.com/pixagram-blockchain/pixacore/blob/75e1cf0221289ecafad04ded7d7d94322ac9c780/doc/hf31-reward-curve.md), from which the replay figures are taken, and [`doc/devs/operations/37_nft.md`](https://github.com/pixagram-blockchain/pixacore/blob/75e1cf0221289ecafad04ded7d7d94322ac9c780/doc/devs/operations/37_nft.md).
- **Releases**: [pixacore v1.31.1](https://github.com/pixagram-blockchain/pixacore/releases/tag/v1.31.1), with `hived` and `cli_wallet` for Linux x86-64 and their checksums.
- **Live chain**, read on 2026-12-12 at block 2,847,222: `condenser_api.get_witness_schedule` (21 scheduled, 17 required, majority version 1.30.1), `database_api.get_hardfork_properties` (last hardfork 30), `condenser_api.get_dynamic_global_properties` (`vote_power_reserve_rate` 10, `delegation_return_period` 432,000) and `condenser_api.get_reward_fund ["post"]` (`convergent_linear`).
