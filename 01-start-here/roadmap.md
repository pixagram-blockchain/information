# Roadmap

> **Status:** Live items run on mainnet today. Hardfork 32 has been active since 2026-12-31. Last updated 2026-12-31.

This page lists what exists, what is committed with a date, and what is only proposed. It replaces the dates in earlier articles, such as a pre-alpha "by May 2025", which have passed. It makes no statement about prices, exchanges or listings.

## Live

| Area | Since | What runs |
|---|---|---|
| Chain | 2026-09-04 | Pixa mainnet: 3-second blocks, witnesses, Resource Credits, hived 1.32.1 since hardfork 32 (2026-12-31) |
| Publishing | 2026-09-04 | Artworks stored inside posts; comments |
| Rewards | 2026-09-18 | Proof-of-Brain payouts. Hardfork 29 fixed the inherited reward denominator, and the first post was paid about five minutes after it activated. Hardfork 30 (2026-10-07) let votes from small accounts count. |
| NFTs | 2026-12-21 | Hardfork 31. The author of a post can mint it in 1 to 10,000 copies for 1.000 PXS a copy, and copies are sold at a fixed price in PXS with a royalty of up to 25% ([NFTs and Marketplace](../17-marketplace/nfts-and-marketplace.md)). The app has screens for minting, selling and buying. |
| Voting | 2026-12-21 | Hardfork 31. A full vote costs 3% of the mana bar instead of 2%, and the bar refills 15% a day instead of 20% ([Voting and Curation](../02-social-layer/voting-and-curation.md#from-hardfork-31)) |
| Author rewards | 2026-12-21 | Hardfork 31. A vote is worth more the more votes its post has, up to a ceiling ([Proof-of-Brain](../02-social-layer/proof-of-brain.md#from-hardfork-31)) |
| Conversions | 2026-12-31 | Hardfork 32. What an account can convert between PIXA and PXS in 7 days follows its Pixa Power, and new PXS end at a debt ratio of 15% instead of 20% ([Hardfork 32](../07-governance/hardfork-32.md#at-a-glance)) |
| Witness lists | 2026-12-31 | Hardfork 32. An account that 17 of the 21 counting witnesses name can't move value out, or can't vote ([Hardfork 32](../07-governance/hardfork-32.md#the-two-witness-lists)) |
| Wallet | 2026-09-04 | Transfers, staking, delegation, PIXA ↔ PXS conversion, savings, tax reports |
| Governance | 2026-09-04 | Witness elections and the Decentralized Pixa Fund; the return proposal has been in place since 2026-09-24 |
| Communities | 2026-09-12 | 34 communities on 2026-12-30, including the official Proposals, Governance and Development portals; blog posts within them |
| Accounts | 2026-09 | Free sign-up after phone verification, funded by a DPF proposal through 2026-12-31 |
| Account recovery | 2026-10-07 | The chain records owner-key history since hardfork 30, so a stolen owner key can be reversed through a recovery partner; the app has no screen for it yet ([Keys and Recovery](../08-guides/keys-and-recovery.md#if-your-keys-are-stolen)) |

## Planned

| When | What |
|---|---|
| — | Nothing is planned with a date now. |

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
| Payout choices in the app | The chain lets authors decline rewards or take them all as Pixa Power; the app does not offer this yet |

## How this page changes

Items move from *Proposed* to *Planned* only with a date, and from *Planned* to *Live* only when they run on mainnet. A date that slips is changed here, never left to stand.

## Sources

- Hardfork 31: release [`v1.31.1`](https://github.com/pixagram-blockchain/pixacore/releases/tag/v1.31.1) of `pixagram-blockchain/pixacore`; its activation from the `hardfork` operation in block 3,107,583 (`condenser_api.get_ops_in_block`).
- Hardfork 32: release 1.32.1 of `pixagram-blockchain/pixacore`.
- Chain milestones: `condenser_api.get_ops_in_block` for blocks 1 and 402,205; [Chain Parameters](../21-reference/chain-parameters.md).
- First reward payout after hardfork 29: the `author_reward` operation at 2026-09-18 12:05:30 UTC (account history).
- Communities: `bridge.list_communities`, read on 2026-12-30.
- Account funding: DPF proposal 1 (`database_api.list_proposals`).
