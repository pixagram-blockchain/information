# Roadmap

> **Status:** Live items run on mainnet today. The one dated item is **Planned (2026-12-21)**: hardfork 31. Last updated 2026-12-12.

This page lists what exists, what is committed with a date, and what is only proposed. It replaces the dates in earlier articles, such as a pre-alpha "by May 2025", which have passed. It makes no statement about prices, exchanges or listings.

## Live

| Area | Since | What runs |
|---|---|---|
| Chain | 2026-09-04 | Pixa mainnet: 3-second blocks, witnesses, Resource Credits, hived 1.30.0 since hardfork 30 (2026-10-07) |
| Publishing | 2026-09-04 | Artworks stored inside posts; comments |
| Rewards | 2026-09-18 | Proof-of-Brain payouts. Hardfork 29 fixed the inherited reward denominator, and the first post was paid about five minutes after it activated. Hardfork 30 (2026-10-07) let votes from small accounts count. |
| Wallet | 2026-09-04 | Transfers, staking, delegation, PIXA ↔ PXS conversion, savings, tax reports |
| Governance | 2026-09-04 | Witness elections and the Decentralized Pixa Fund; the return proposal has been in place since 2026-09-24 |
| Communities | 2026-09-12 | 12 communities, including the official Proposals, Governance and Development portals; blog posts within them |
| Accounts | 2026-09 | Free sign-up after phone verification, funded by a DPF proposal through 2026-12-31 |
| Account recovery | 2026-10-07 | The chain records owner-key history since hardfork 30, so a stolen owner key can be reversed through a recovery partner; the app has no screen for it yet ([Keys and Recovery](../08-guides/keys-and-recovery.md#if-your-keys-are-stolen)) |

## Planned (2026-12-21)

**Hardfork 31.** Release 1.31.1 of the node carries it for 2026-12-21 12:00 UTC. It applies once 17 of the 21 scheduled witnesses run that release; with fewer, it waits for the seventeenth ([Hardfork 31](../07-governance/hardfork-31.md)).

| Area | What changes |
|---|---|
| NFTs | The author of a post can mint it in 1 to 10,000 copies for 1.000 PXS a copy, and copies are sold at a fixed price in PXS with a royalty of up to 25% ([NFTs and Marketplace](../17-marketplace/nfts-and-marketplace.md)) |
| Voting | A full vote costs 3% of the mana bar instead of 2%, and the bar refills 15% a day instead of 20% ([Voting and Curation](../02-social-layer/voting-and-curation.md#from-hardfork-31)) |
| Author rewards | A vote is worth more the more votes its post has, up to a ceiling: the most-voted posts are paid more and the others less ([Proof-of-Brain](../02-social-layer/proof-of-brain.md#from-hardfork-31)) |
| API nodes | Pixamind replaces Hivemind as the indexer and serves the NFTs ([Run an API Node](../10-node-operators/run-an-api-node.md)) |

This is the chain. The Pixagram app's screens for minting and buying are not dated here: on 2026-12-12 the app had none.

## Scheduled by the protocol

These are not product promises. They are dates already fixed by the chain's own rules.

| When | What |
|---|---|
| about 2047 (block 220,750,000) | The yearly issuance rate reaches its floor of 0.95% ([Issuance](../21-reference/chain-parameters.md#issuance)). |

## Proposed, not committed

| Item | State |
|---|---|
| Constitution | Five principles drafted in 2025; not adopted ([Constitution](../07-governance/constitution.md)) |
| Marketplace fees | 10% on first sales and 2.5% on resales, paid in PIXA and burned, proposed in 2025; not adopted by hardfork 31, which takes no fee on sales |
| Minting and buying in the app | The chain's rules come with hardfork 31; the app's screens have no date |
| Payout choices in the app | The chain lets authors decline rewards or take them all as Pixa Power; the app does not offer this yet |

## How this page changes

Items move from *Proposed* to *Planned* only with a date, and from *Planned* to *Live* only when they run on mainnet. A date that slips is changed here, never left to stand.

## Sources

- Hardfork 31: release [`v1.31.1`](https://github.com/pixagram-blockchain/pixacore/releases/tag/v1.31.1) of `pixagram-blockchain/pixacore`; the witnesses' versions from `condenser_api.get_witness_schedule`, read on 2026-12-12.
- Chain milestones: `condenser_api.get_ops_in_block` for blocks 1 and 402,205; [Chain Parameters](../21-reference/chain-parameters.md).
- First reward payout after hardfork 29: the `author_reward` operation at 2026-09-18 12:05:30 UTC (account history).
- Communities: `bridge.list_communities`, read on 2026-10-05.
- Account funding: DPF proposal 1 (`database_api.list_proposals`).
