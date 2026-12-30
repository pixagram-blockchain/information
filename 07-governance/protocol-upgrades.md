# Protocol Upgrades

> **Status: Live.** Hardfork 31 has been active since block 3,107,583 (2026-12-21 12:00 UTC); hardfork 30 since block 949,330 (2026-10-07) and hardfork 29 since block 402,205 (2026-09-18). Nodes run 1.31.1, or 1.32.1 once upgraded; `database_api.get_version` says which version a node runs. Hardfork 32 is set for 2026-12-31 12:00 UTC and needs release 1.32.1 ([Hardfork 32](hardfork-32.md)). Last checked 2026-12-29.

Some of the Pixa chain's rules can change without new software, because witnesses set them by vote. Others are compiled into the node software and change only through a hardfork. This page explains the three kinds of change, how a hardfork activates, what hardforks 29 to 32 change, and who takes part.

## Three kinds of change

| Kind | Examples | Who decides | How |
|---|---|---|---|
| Witness parameters | Account creation fee, maximum block size, subsidy for account tickets | The scheduled witnesses | Each publishes values; the chain uses their median |
| Account lists, from hardfork 32 | Which accounts may not move value out, or may not vote | The 21 counting witnesses | Each publishes its own two lists; an account that 17 of them name is restricted ([Hardfork 32](hardfork-32.md#the-two-witness-lists)) |
| The price feed | PIXA per PXS | The scheduled witnesses | The chain takes the median feed once an hour, and conversions use the median of the last 84 hourly samples |
| Software outside consensus | API nodes, the indexer behind communities and feeds (Hivemind, and Pixamind from release 1.31.1), the app, the feed software | Whoever runs it | Each operator updates its own software; the chain is unaffected |
| Consensus rules | Issuance, rewards, limits, what each operation does | The witnesses, by running a new version | A hardfork |

## How a hardfork activates

1. **Release.** Developers publish a new version of `hived` that names the hardfork's number and its earliest time.
2. **Upgrade and signal.** Each witness that installs it reports in its blocks the version it runs and the hardfork it votes for, with that time.
3. **Quorum.** The chain counts the scheduled witnesses voting for the same hardfork and time. Once a supermajority agree, the hardfork is scheduled. If support falls below that before its time, it is unscheduled.
4. **Activation.** The hardfork applies in the first block whose timestamp is at or after its time.
5. **Nodes follow.** Every node running the new version applies the same change in the same block. A node left on the old version computes a different state from that block on and must upgrade to follow the chain.

The required share is read from the chain, not assumed: `get_witness_schedule` reports `hardfork_required_witnesses`.

## Hardfork 29

| Date (UTC) | Block | Event |
|---|---|---|
| 2026-09-16 | | The witnesses upgrade to 1.29.0 and signal HF29 for 2026-09-18 12:00. |
| 2026-09-16 09:48 | 342,000 | Enough witnesses have signalled to schedule it. |
| 2026-09-18 12:00 | 402,205 | HF29 applies, in a block produced by `nodeprime`. |

**What it changed**

- **The reward fund's denominator.** At genesis, Pixa applied Hive's hardfork 21 value for the total of recent claims: about 5.0 × 10¹⁷, a 2019 Steem figure. Every early payout fell below the 0.020 PXS minimum and was paid as nothing. Hardfork 29 lowered the total to at most 2.75 × 10¹³, about 18,000 times less. The first author reward was paid 110 blocks later ([Proof-of-Brain](../02-social-layer/proof-of-brain.md#what-pixa-changed)).
- **The hardfork quorum.** It records, where the API reports it, the number of witnesses a hardfork needs, so that a chain running fewer than a full set of witnesses can still upgrade.

## Hardfork 30

| Date (UTC) | Block | Event |
|---|---|---|
| 2026-10-06 08:11 to 08:50 | | The hardfork is written and reviewed (commits `eb4574a`, `d986a23`). |
| 2026-10-06 13:32 to 15:32 | 922,413 to 924,776 | The nine witnesses upgrade to 1.30.0 and signal HF30 for 2026-10-07 12:00, `initminer` first and `nodeprime` last. |
| 2026-10-07 12:00 | 949,330 | HF30 applies, in a block produced by `rex`. Every node applied it in the same second and stayed on one fork. |
| 2026-10-07 12:42 | | Release 1.30.0 is tagged (commit `746118e`), recording block 949,330. |

The release compiles in the activation time, and a node applies the hardfork only when the witnesses' vote names that same time, so a vote cannot move it earlier.

**What it changed**

- **Small votes count.** The dust deduction every vote pays fell from 50,000,000 to 50,000 rshares, so a full-strength vote counted from 2.5 Pixa Power instead of 2,500 (about 1.67 since hardfork 31). A 100-Pixa-Power account, which could not move a reward before, now can ([Voting and Curation](../02-social-layer/voting-and-curation.md#from-vote-to-rshares)).
- **Witness pay is the nominal share.** Hive weights each block's pay to spread 21 blocks' worth over the witnesses present, so with 9 witnesses each block paid 21/9 of the share and the chain issued about 11.3% a year in PIXA-equivalent terms instead of 9.75%. Since HF30 every block pays the nominal 15% share while fewer than 21 witnesses are scheduled: about 0.141 instead of 0.329 PIXA a block ([Witnesses and DPoS](witnesses-and-dpos.md#how-witnesses-are-paid)).
- **The DPF receives its exact share.** Each block's share was converted to PXS and rounded down to 0.001, which at 51.833 PIXA per PXS paid 0.002 of the 0.0027 PXS due, about 11% of issuance instead of 15%. Since HF30 consecutive blocks pay the exact amount between them; hourly proposal payments stopped losing their rounding the same way, and the PIXA that does not fit into a whole 0.001 PXS when an author's reward is converted is paid to the author instead of burned ([Chain Parameters](../21-reference/chain-parameters.md#issuance)).
- **Custom operations are priced by size.** A `custom_json` or `custom` payload costs Resource Credits in proportion to its length, where a 64 KiB payload cost the same as a tiny one ([Resource Credits](../04-tokens-and-economy/resource-credits.md)).
- **A transaction carries at most 1,000 signatures**, checked before any is verified ([Transaction Lifecycle](../11-protocol-reference/transaction-lifecycle.md#3-signing)).
- **Owner-key history is recorded**, so that account recovery can undo an owner-key change made after 2026-10-07 12:00 UTC ([Keys and Recovery](../08-guides/keys-and-recovery.md)).
- **A witness needs approval from 1% of all stake to be scheduled** ([Witnesses and DPoS](witnesses-and-dpos.md#how-witnesses-are-elected)).

The release notes, [`doc/hf30-security-upgrade.md`](https://github.com/pixagram-blockchain/pixacore/blob/746118eb3b87dcca768b72fa262ad2aa63e1f177/doc/hf30-security-upgrade.md), describe the changes and the review that preceded them; this page keeps to what a user of the chain sees.

## 1.30.1, a release without a hardfork

Tagged on 2026-10-15 as "Bastion Anchor" (commit `7191f18`), 1.30.1 merges upstream Hive 1.28.8. It carries no hardfork, so 1.30.0 and 1.30.1 nodes run side by side, and every value in its `config.hpp` is that of 1.30.0 ([Chain Parameters](../21-reference/chain-parameters.md#network-identity)). A node moves to it with a pull and a one-off replay ([Run a Node](../10-node-operators/run-a-node.md#upgrade-to-a-new-hived-version)). On 2026-11-03 all 21 scheduled witnesses and the six public API nodes ran it (`condenser_api.get_witnesses_by_vote`, `database_api.get_version`).

## Hardfork 31

| Date (UTC) | Event |
|---|---|
| 2026-12-10 | Release 1.31.0 names hardfork 31 for 2026-12-21 12:00. Its full build does not compile, so it has no Docker image. |
| 2026-12-12 | Release 1.31.1 fixes the build and changes nothing else. The images and the two setups follow the same day. |
| 2026-12-12 | All 21 scheduled witnesses still run 1.30.1; 17 have to run 1.31 (`condenser_api.get_witness_schedule`). |
| 2026-12-21 12:00 | Hardfork 31 applies at block 3,107,583, the first one at its time. |

**What it changed.** NFTs minted and traded by the chain; a full vote at 3% of the mana bar and a recharge of 15% a day; an author reward curve that pays the most-voted posts more; and the five consensus changes of upstream Hive's hardfork 29. [Hardfork 31](hardfork-31.md) has each of them, the activation rule and what witnesses, node operators and applications had to do.

**One number, not two.** Until release 1.31.0 Pixa's own changes were written as hardfork 32, next to a hardfork 31 that held only Hive's. They were folded into hardfork 31 before either was scheduled. The hardfork 32 below is a different one.

## Hardfork 32

Release 1.32.1 names hardfork 32 for 2026-12-31 12:00 UTC. It starts then if at least 17 of the 21 scheduled witnesses run that release, and otherwise as soon as the seventeenth does. It does not start earlier, because the release votes for no other time. Every node needs release 1.32.1 before it: a node on 1.31.1 stops at the hardfork.

**What it changes.** Conversions between PIXA and PXS are limited by the Pixa Power an account holds. The PXS part of author rewards, and the pay of proposals, shrink from a debt ratio of 10% and end at 15%, where new PIXA → PXS conversions are refused too. Witnesses get two lists, and an account that 17 of them name can no longer move value out, or no longer vote. [Hardfork 32](hardfork-32.md) has each of them, and what witnesses, node operators and applications have to do.

## Hardforks 1 to 28

Hardforks 1 to 28 are Hive's, with Pixa's own settings built in, such as its issuance split and reward curves, and all of them applied at block 1. [Chain Parameters](../21-reference/chain-parameters.md) lists every value that differs from Hive.

## Who takes part

| Who | Part |
|---|---|
| Pixagram SA | Develops the code and publishes releases at [github.com/pixagram-blockchain/pixacore](https://github.com/pixagram-blockchain/pixacore) |
| Anyone | Can read the code, report issues and propose changes there |
| Witnesses | Decide whether to run a release and vote for its hardfork |
| Stakeholders | Elect the witnesses, and can vote out a witness that runs a change they oppose |
| Node operators and apps | Decide whether to follow. A change nobody runs has no effect. |

**The last resort is a fork.** If part of the community rejects a change, it can keep running the old rules as a separate chain. Hive did this from Steem in 2020 ([From STEEM to HIVE to PIXA](../01-start-here/from-steem-to-hive-to-pixa.md#the-2020-split)).

**Few people take this decision.** On 2026-11-03, 23 accounts had cast every witness vote for the 21 scheduled witnesses; on 2026-10-08, seven accounts, five of them with stake, had elected the 8 then scheduled (`database_api.list_witness_votes`; [Decentralization and Safeguards](decentralization-and-safeguards.md)).

## Check the state yourself

```bash
rpc() { curl -s -X POST https://api.pixagram.com -H 'Content-Type: application/json' \
  -d "{\"jsonrpc\":\"2.0\",\"method\":\"$1\",\"params\":$2,\"id\":1}"; }

rpc database_api.get_hardfork_properties '{}'      # last hardfork, and the next one with its time
rpc condenser_api.get_witness_schedule '[]'        # hardfork_required_witnesses, majority_version
```

## Inherited → changed

| | Steem / Hive | Pixa |
|---|---|---|
| Hardfork quorum | a fixed supermajority of 21 witnesses | a supermajority of the scheduled witnesses |
| Hardforks applied | Hive: 28 by 2026 | 31: 1 to 28 at block 1, 29 at block 402,205, 30 at block 949,330, 31 at block 3,107,583; 32 is set for 2026-12-31 |
| Signalling and activation | Versions and votes in block headers; activation at a fixed time | same |

## Sources

- [Hive whitepaper](https://hive.io/whitepaper.pdf), §III.2.
- **Code**, at commit [`48f75a2`](https://github.com/pixagram-blockchain/pixacore/tree/48f75a28840c24e5a5b42ccb4f94dc8668ecb443):
  - activation: [database_hardfork.cpp:117-147](https://github.com/pixagram-blockchain/pixacore/blob/48f75a28840c24e5a5b42ccb4f94dc8668ecb443/libraries/chain/database_hardfork.cpp#L117-L147)
  - hardfork 29: [database_hardfork.cpp:525-561](https://github.com/pixagram-blockchain/pixacore/blob/48f75a28840c24e5a5b42ccb4f94dc8668ecb443/libraries/chain/database_hardfork.cpp#L525-L561) and [1_29.hf](https://github.com/pixagram-blockchain/pixacore/blob/48f75a28840c24e5a5b42ccb4f94dc8668ecb443/libraries/protocol/hardfork.d/1_29.hf)
- **Code**, at tag [`v1.30.0`](https://github.com/pixagram-blockchain/pixacore/tree/746118eb3b87dcca768b72fa262ad2aa63e1f177): [1_30.hf](https://github.com/pixagram-blockchain/pixacore/blob/746118eb3b87dcca768b72fa262ad2aa63e1f177/libraries/protocol/hardfork.d/1_30.hf), the constants in [config.hpp:255-282](https://github.com/pixagram-blockchain/pixacore/blob/746118eb3b87dcca768b72fa262ad2aa63e1f177/libraries/protocol/include/hive/protocol/config.hpp#L255-L282), and [`doc/hf30-security-upgrade.md`](https://github.com/pixagram-blockchain/pixacore/blob/746118eb3b87dcca768b72fa262ad2aa63e1f177/doc/hf30-security-upgrade.md).
- **Code**, at tag [`v1.30.1`](https://github.com/pixagram-blockchain/pixacore/tree/7191f1848957d2378691b2cff8a84a37e4c71ad9): [config.hpp](https://github.com/pixagram-blockchain/pixacore/blob/7191f1848957d2378691b2cff8a84a37e4c71ad9/libraries/protocol/include/hive/protocol/config.hpp), compared with `v1.30.0`; the upgrade notes in the `pixa-node-witness` repository's [README](https://github.com/pixagram-blockchain/pixa-node-witness/blob/fd14ef42a27d793577f52b02e963b0e7182da19d/README.md#upgrading-to-1301) at commit `fd14ef4`.
- **Code**, at tag [`v1.31.1`](https://github.com/pixagram-blockchain/pixacore/tree/75e1cf0221289ecafad04ded7d7d94322ac9c780) of `pixagram-blockchain/pixacore`: [1_31.hf](https://github.com/pixagram-blockchain/pixacore/blob/75e1cf0221289ecafad04ded7d7d94322ac9c780/libraries/protocol/hardfork.d/1_31.hf).
- **Live chain**: `condenser_api.get_block_header` for blocks 342,000, 402,205 and 949,330; `condenser_api.get_ops_in_block` for block 402,315, the first author reward; `block_api.get_block_range` over blocks 900,000 to 949,330 for the witnesses' `hardfork_version_vote` extensions.
