# Chain Parameters

> **Status: Live.** This page describes hived 1.30.0 (hardfork 30, active since block 949,330 on 2026-10-07 12:00 UTC); 1.30.1 is a maintenance release with the same constants. Last checked against the code and the live chain on 2026-10-08, at block 977,074; the witness and price-feed rows on 2026-11-03, at block 1,722,911; the live median and the issuance rate on 2026-12-30, at block 3,359,842; note 1, on the feed software, on 2026-12-16. Hardfork 31, active since block 3,107,583 (2026-12-21 12:00 UTC), changed the voting bar and the author reward curve and added NFTs: its values are in [From hardfork 31](#from-hardfork-31) and replace those of the tables above it. It needs release 1.31.1 or later. Hardfork 32, set for 2026-12-31 12:00 UTC, changes the limits of conversions, PXS printing and proposal pay, and adds the witnesses' two lists: its values are in [From hardfork 32](#from-hardfork-32) and replace those of the tables above it once it has started. It needs release 1.32.1.

This page is the reference for every protocol number in these pages. Other pages may quote a number when it helps the reader, but they link here, and this page wins if the two disagree. When the chain changes, it is corrected here first.

Each row gives the value in upstream Hive, the value on the Pixa chain, the kind of number it is, and its source. **Bold** marks a Pixa value that differs from Hive. Numbered notes follow each table.

| Kind | Meaning | How it changes |
|---|---|---|
| Consensus | Compiled into `hived`; every node enforces it. | Only by a hardfork. |
| Witness median | Each witness publishes a value; the chain uses the median across the scheduled witnesses. | When witnesses publish new values. |
| Genesis | Set once, at block 0. | Never. |
| State | Computed by the chain as it runs. | Continuously. Read it live with the calls in [Reading live values](#reading-live-values). |
| Software | A setting of a node, a service or an app. Consensus does not enforce it. | When that software's operator changes it. |

The Pixa code is cited at commit [`48f75a2`][pixa-commit] of `pixagram-blockchain/pixacore`, the 1.29.0 release, for every rule hardfork 30 left unchanged, and at tag [`v1.30.0`][pixa-130] for the rules it changed. Paths are relative to `libraries/`, and `config.hpp` means `protocol/include/hive/protocol/config.hpp`. Hive values come from hived 1.28.7, the release Pixa is built on ([upstream `config.hpp`][hive-config]), or from the live Hive chain where marked. On 2026-10-08 the live Pixa nodes reported revision `d986a23`, the last commit of the hardfork-30 branch before the release was tagged; `database_api.get_version` says what a node runs now.

## Network identity

| Parameter | Hive 1.28.7 | Pixa 1.30.0 | Kind | Source |
|---|---|---|---|---|
| Chain ID | `beeab0de…` | **`70697861…`** ¹ | Consensus | [config.hpp:145][cfg-145] |
| Public-key prefix | `STM` | **`PIX`** | Consensus | [config.hpp:215][cfg-215] |
| Liquid token | HIVE | **PIXA** | Consensus | [asset_symbol.hpp:44-45][sym-44] |
| Second token | HBD | **PXS** ² | Consensus | [asset_symbol.hpp:44-45][sym-44] |
| Staked unit | VESTS | VESTS ³ | Consensus | [asset_symbol.hpp:20-28][sym-20] |
| Asset ids (NAI) and decimals | `@@000000021` (3) · `@@000000013` (3) · `@@000000037` (6) | same | Consensus | [asset_symbol.hpp:20-28][sym-20] |
| Legacy symbol bytes | `STEEM` · `SBD` | **`PIXA` · `PXS`** ⁴ | Consensus | [asset_symbol.hpp:41-56][sym-41] |
| Genesis | 2016-03-24 16:00 UTC | **2026-09-04 12:00 UTC** ⁵ | Genesis | [config.hpp:155][cfg-155] |
| Release | 1.28.7 | **1.31.1** ⁸; **1.32.1** for hardfork 32 ⁹; the tables describe 1.30.0 ⁷ | Software | [config.hpp:143][cfg-143] |
| Hardforks | 28 | **31** ⁶ ⁸ ⁹ | Consensus | `get_hardfork_properties` |

1. The ASCII bytes of `pixagram`, zero-padded to 32 bytes.
2. Pixa Supra. PXS promises no price; its rules are in [Pixa Supra (PXS) and the price feed](#pixa-supra-pxs-and-the-price-feed).
3. Called Pixa Power (PXP) in prose.
4. These are the symbol bytes in the legacy, pre-NAI wire format. Clients that hard-code Steem's bytes produce invalid signatures.
5. A new chain: no balances were carried over from Steem or Hive. What genesis created is in [Genesis](#genesis).
6. Hardforks 1–28 all applied at block 1; hardfork 29 at block 402,205 (2026-09-18 12:00 UTC); hardfork 30 at block 949,330 (2026-10-07 12:00 UTC). What each changed is on [Protocol Upgrades](../07-governance/protocol-upgrades.md).
7. 1.30.1, tagged on 2026-10-15, is a maintenance release without a hardfork: it merged upstream Hive 1.28.8, and every value in its `config.hpp` is that of 1.30.0 ([`v1.30.1`][pixa-1301]). On 2026-11-03 all 21 scheduled witnesses ran it (`get_witnesses_by_vote`).
8. 1.31.1, tagged on 2026-12-12 in the repository's new home, `pixagram-blockchain/pixacore`, carries hardfork 31, active since block 3,107,583 (2026-12-21 12:00 UTC) ([`v1.31.1`][pixa-1311]). A 1.30.1 node stopped there ([Hardfork 31](../07-governance/hardfork-31.md#when-it-applies)).
9. 1.32.1 carries hardfork 32, set for 2026-12-31 12:00 UTC. A 1.31.1 node stops at that hardfork ([Hardfork 32](../07-governance/hardfork-32.md#when-it-applies)).

## Genesis

| Parameter | Hive 1.28.7 | Pixa 1.30.0 | Kind | Source |
|---|---|---|---|---|
| Liquid tokens at genesis | — | **0 PIXA** | Genesis | [database_init.cpp:386-421][init-386] |
| Stake at genesis | — | **100,000,000 VESTS**, backed by 100,000,000 PIXA | Genesis | [database_init.cpp:386-421][init-386] |
| `pixa.rex` | — | **75,000,000 VESTS** | Genesis | [database_init.cpp:390-392][init-390] |
| `pixa.team` | — | **25,000,000 VESTS** | Genesis | [database_init.cpp:390-392][init-390] |
| `pixa.omnibus` (treasury) | — | **245,098.039 PXS** ¹ | Genesis | [database_init.cpp:390-392][init-390] |
| Airdrop or mining | — | none | Genesis | — |

1. 25,000,000 PIXA ÷ 102, the genesis feed of 102 PIXA per PXS. The accounts and their rules are on [System Accounts](system-accounts.md).

## Blocks and witnesses

| Parameter | Hive 1.28.7 | Pixa 1.30.0 | Kind | Source |
|---|---|---|---|---|
| Block interval | 3 s | 3 s | Consensus | [config.hpp:59][cfg-59] |
| Witness slots per round | 21 (20 elected + 1 timeshare) | same | Consensus | [config.hpp:65][cfg-65], [230-232][cfg-230] |
| Witnesses scheduled | 21 | 21 on 2026-11-03; 8 on 2026-10-08 | State | `get_witness_schedule` |
| Witnesses to run the chain | — | up to 21 elected, 1 required | Consensus | [config.hpp:65][cfg-65] |
| Approval a witness needs to be scheduled | none | **1% of all VESTS**, since HF30 ¹ | Consensus | [witness_schedule.cpp:155-159][ws130-155] |
| Irreversibility | a supermajority of scheduled witnesses | same | Consensus | [config.hpp:407][cfg-407] |
| Hardfork activation | a supermajority of scheduled witnesses | same | Consensus | `get_witness_schedule` |
| Witness votes per account | 30 | 30 | Consensus | [config.hpp:256][cfg-256] |
| Proxy chain depth | 4 | 4 | Consensus | [config.hpp:238][cfg-238] |

1. A witness enters the schedule once accounts holding at least 1% of all outstanding VESTS approve it ([Witnesses and DPoS](../07-governance/witnesses-and-dpos.md#how-witnesses-are-elected)).

## Transaction and block size

| Parameter | Hive 1.28.7 | Pixa 1.30.0 | Kind | Source |
|---|---|---|---|---|
| Maximum block size, allowed range | 64 KiB – 2 MiB | **128 KiB – 2 MiB** | Consensus | [config.hpp:391-392][cfg-391] |
| Maximum block size, live median | 65,536 bytes | **2,097,152 bytes** | Witness median | `get_chain_properties` |
| Largest transaction | 65,280 bytes ¹ | **2,096,896 bytes** ¹ | Witness median | [database.cpp:576-582][db-580] |
| `HIVE_MAX_TRANSACTION_SIZE` | 64 KiB | **128 KiB** ² | Consensus | [config.hpp:390][cfg-390] |
| `custom` / `custom_json` payload | 8 KiB | **64 KiB** | Consensus | [config.hpp:452][cfg-452] |
| Post body | no own limit ³ | no own limit ³ | Consensus | [hive_operations.cpp:123-138][ops-123] |
| Request size at `api.pixagram.com` | — | about 1 MiB ⁴ | Software | measured 2026-10-05 |
| Transaction expiry | up to 24 h ahead | up to 24 h ahead ⁵ | Consensus | [config.hpp:235-236][cfg-235], [database.cpp:2552-2557][db-2552] |
| Signatures per transaction | bounded by size only, about 1,000 | **1,000**, since 1.30.0 ⁶ | Software | [config.hpp:282][cfg130-282], [database.cpp:585-595][db130-585] |
| `custom` / `custom_json` cost | flat | **grows with the payload**, since HF30 ⁷ | Consensus | [config.hpp:269][cfg130-269], [resource_count.cpp:434-449][rc130-434] |

1. The live maximum block size minus 256 bytes, checked when a node accepts a transaction.
2. Despite its name, this constant only sets the smallest block size witnesses may vote for ([config.hpp:391][cfg-391], [hive_operations.cpp:312-325][ops-312]). It does not cap transactions.
3. The body must be non-empty UTF-8; otherwise only the transaction limit applies. Artwork posts published from 2026-09-04 to 2026-10-04 had a median body of about 26 kB, and the largest so far is 497,479 bytes (block 65,406).
4. Larger requests are refused with HTTP 413.
5. Since hardfork 28, a transaction may name an expiry up to 24 hours ahead. A node drops a transaction that is still unconfirmed 1 hour after it first saw it.
6. Checked when a node receives a transaction, before any signature is verified; not a block-validity rule ([Transaction Lifecycle](../11-protocol-reference/transaction-lifecycle.md#3-signing)).
7. The execution-time part of the Resource Credit cost is multiplied by 1 + payload bytes ÷ 8,192, so a 64 KiB payload costs nine times a small one in that part ([Resource Credits](../04-tokens-and-economy/resource-credits.md)).

## Accounts and keys

| Parameter | Hive 1.28.7 | Pixa 1.30.0 | Kind | Source |
|---|---|---|---|---|
| Account name length | 3–16 | 3–16 | Consensus | [config.hpp:374-375][cfg-374] |
| Account creation fee, floor | 0.001 HIVE | 0.001 PIXA | Consensus | [config.hpp:167][cfg-167] |
| Account creation fee, live median | 3.000 HIVE | **20.000 PIXA** ¹ | Witness median | `get_chain_properties` |
| Free account tickets | subsidy budget 797, decay 347,321 | same ² | Witness median | [config.hpp:443-445][cfg-443] |
| Owner-key recovery window | 30 days | 30 days | Consensus | [config.hpp:170][cfg-170] |
| Recovery request lifetime | 1 day | 1 day | Consensus | [config.hpp:171][cfg-171] |
| Owner-key changes | 2 per 60 min | 2 per 60 min | Consensus | [config.hpp:172][cfg-172], [owner_update_limit_mgr.cpp:15-25][own-15] |
| Owner-key history recorded from | block 3,186,477 | **block 949,330, hardfork 30** ³ | Consensus | [database.cpp:1733-1737][db130-1733], [config.hpp:173][cfg-173] |
| Keys and accounts per authority | 40 | 40 | Consensus | [config.hpp:401][cfg-401] |
| Memo size | under 2,048 bytes | under 2,048 bytes | Consensus | [config.hpp:237][cfg-237] |

1. The fee is burned: it is paid to `null` ([hive_evaluator_account.cpp:193][acc-193]).
2. Tickets are claimed with Resource Credits instead of a fee.
3. Account recovery needs this history ([hive_evaluator_account.cpp:578][acc-578]). Before hardfork 30 the chain recorded none, because the inherited start block, 3,186,477, lay in the future; since 2026-10-07 12:00 UTC every owner-key change is recorded, so a recovery can undo an owner change made after that moment, and none made before it ([Keys and Recovery](../08-guides/keys-and-recovery.md)).

## Posts and comments

| Parameter | Hive 1.28.7 | Pixa 1.30.0 | Kind | Source |
|---|---|---|---|---|
| Payout window | 7 days | 7 days | Consensus | [config.hpp:160][cfg-160] |
| Title | under 256 bytes | same | Consensus | [config.hpp:454][cfg-454] |
| Permlink | under 256 bytes | same | Consensus | [config.hpp:378][cfg-378] |
| Beneficiaries per post | 8 ¹ | 8 ¹ | Software | [config.hpp:302][cfg-302], [453][cfg-453] |
| Reply depth | 255 ¹ | 255 ¹ | Software | [config.hpp:300-301][cfg-300] |
| Interval between top-level posts | 5 min | 5 min | Consensus | [config.hpp:45][cfg-45] |
| Interval between replies, and between edits | 3 s | 3 s | Consensus | [config.hpp:46-47][cfg-45] |
| Minimum payout | 0.020 HBD | 0.020 PXS | Consensus | [config.hpp:363][cfg-363] |
| Late-vote damping | last 12 h | last 12 h ² | Consensus | [config.hpp:164][cfg-164], [hive_evaluator_social.cpp:713-718][soc-713] |

1. The limit that nodes apply when accepting transactions. Consensus allows up to 127 beneficiaries and a reply depth of 65,535.
2. Votes are accepted until payout, but in the last 12 hours each vote's rshares, up or down, are multiplied by the time left ÷ 12 hours.

## Voting and curation

| Parameter | Hive 1.28.7 | Pixa 1.30.0 | Kind | Source |
|---|---|---|---|---|
| Voting mana recharge | 5 days | 5 days ⁵ | Consensus | [config.hpp:246][cfg-246] |
| Cost of a full-strength vote | 2% of full mana | 2% of full mana ¹ ⁵ | Consensus | [database_hardfork.cpp:311][hf-311], [hive_evaluator_social.cpp:663-690][soc-663] |
| Downvote mana | 25% of voting mana | same | Consensus | [config.hpp:251][cfg-251] |
| Vote dust deduction | 50,000,000 rshares | **50,000 rshares**, since HF30 ² | Consensus | [config.hpp:260][cfg130-260], [hive_evaluator_social.cpp:710][soc130-710] |
| Curation share of post rewards | 50% | **40%** | Consensus | [database_hardfork.cpp:451][hf-451] |
| Author reward curve | linear | **convergent linear** ⁵ | Consensus | [database_hardfork.cpp:494-496][hf-494] |
| Curation reward curve | linear | **convergent square root** ³ | Consensus | [database_hardfork.cpp:494-496][hf-494] |
| Content constant *s* | 2,000,000,000,000 | **2,500** | Consensus | [config.hpp:271][cfg-271] |
| Curation weight by vote age | full · ½ after 24 h · ⅛ after 72 h | same | Consensus | [config.hpp:189-190][cfg-189] |
| Reverse auction | none | none | Consensus | [config.hpp:188][cfg-188] |
| Claims decay | 15 days | 15 days | Consensus | [config.hpp:324][cfg-324] |
| Reward-fund reset | — | **at most 2.75 × 10¹³** ⁴ | Consensus | [config.hpp:273-294][cfg-294] |

1. Since hardfork 28, the cost is a share of the full mana bar, whatever is left: 50 full-strength votes empty a full bar, and a vote's strength does not shrink as mana runs down.
2. Every vote loses this amount. On Pixa 1 VESTS ≈ 1 PIXA, against about 1,608 VESTS per HP on Hive, so Hive's 50,000,000 meant a full-strength vote needed more than 2,500 Pixa Power to count at all; hardfork 30 divided it by 1,000, and a full-strength vote counted from more than 2.5 Pixa Power. Since hardfork 31, where it spends 3% of the bar instead of 2%, it counts from **about 1.67 Pixa Power**. On Hive the threshold is about 1.6 HP. Before hardfork 30 the deduction was Hive's ([hive_evaluator_social.cpp:710-711][soc-710]).
3. Earlier votes earn more than later votes of equal weight.
4. Hardfork 29 lowered the reward fund's `recent_claims` to at most this value ([database_hardfork.cpp:525-561][hf-525]). The value inherited from Hive had made early payouts too small to pay.
5. Changes at hardfork 31 ([From hardfork 31](#from-hardfork-31)).

## Pixa Power (staking)

| Parameter | Hive 1.28.7 | Pixa 1.30.0 | Kind | Source |
|---|---|---|---|---|
| VESTS per liquid token | about 1,608, falling | **1, flat** ¹ | Genesis / State | [config.hpp:53][cfg-53] |
| Reward for holding stake | 15% of issuance | **0** | Consensus | [database_hardfork.cpp:430-432][hf-430] |
| Power-down | 13 weekly instalments | same | Consensus | [config.hpp:240-241][cfg-240] |
| Power-down routes | 10 | 10 | Consensus | [config.hpp:242][cfg-242] |
| Delegation return | 5 days | 5 days; **7 days** from hardfork 31 ([From hardfork 31](#from-hardfork-31)) | Consensus | [config.hpp:417][cfg-417] |
| Governance weight of new stake, rewards excepted | after 30 days | after 30 days | Consensus | [config.hpp:185][cfg-185] |

1. 1 VESTS was worth 1 PIXA at genesis, and the ratio stays flat because nothing is added to the vesting fund without issuing VESTS (live: 1 VESTS = 1.0000000072 PIXA). On Hive the vesting reward adds HIVE to the fund without new VESTS, so each VESTS is worth more over time. The Hive figure is from 2026-10-05.

## Issuance

New PIXA is created in every block. The yearly rate depends only on the block number *h*:

```
rate(h) = max( 9.78% − 0.01 percentage points × floor(h / 250,000) , 0.95% )
```

The constants are Hive's ([config.hpp:260-262][cfg-260], [database.cpp:1732-1737][db-1732]). Pixa counts *h* from its own genesis, so it restarted Hive's schedule at the top.

| Parameter | Hive 1.28.7 | Pixa 1.30.0 | Kind | Source |
|---|---|---|---|---|
| Rate at the live block | 5.36% in October 2026 | **9.65%** on 2026-12-30; 9.75% on 2026-10-08 | State | formula, at the live block |
| Floor of 0.95% reached | block 220,750,000 | same, **about 2047** | Consensus | formula |
| Base | supply + non-treasury debt token at the median ¹ | same | Consensus | [database.cpp:1740-1752][db-1740] |
| Split: content / stake / fund / witnesses | 65 / 15 / 10 / 10% | **70 / 0 / 15 / 15%** | Consensus | [config.hpp:267-268][cfg-267], [database_hardfork.cpp:430-432][hf-430] |
| Witness share per block | nominal ² | nominal, since HF30 ² | Consensus | [database.cpp:1803-1828][db130-1803] |
| Fund share per block | converted to HBD, rounded down ³ | **converted to PXS, exact over consecutive blocks**, since HF30 ³ | Consensus | [database.cpp:1832-1839][db130-1832], [dhf_funding.hpp][dhf130] |
| Author's PXS, rounding remainder | burned | **paid as PIXA**, since HF30 ⁴ | Consensus | [database.cpp:998-1019][db130-998] |

1. On Pixa: the PIXA supply plus the PXS outside the treasury, valued at the median feed.
2. Hive weights each block's witness pay so that 21 blocks' worth is spread over the scheduled witnesses; with fewer than 21, each block paid more, and on 2026-10-05 a block paid about 2.33 times the nominal share (0.329 PIXA). Since hardfork 30, while fewer than 21 witnesses are scheduled every block pays exactly the nominal share; a full schedule keeps Hive's weighting.
3. Hive converts each block's share to the debt token and rounds down to 0.001. At Pixa's scale one block's share is a few thousandths of a PXS, so the rounding cut the fund to about 74% of its share. Since hardfork 30 block *n* pays `floor((n+1)x) − floor(nx)` of the exact share *x*, which telescopes to the exact amount over consecutive blocks.
4. When an author's liquid half is converted to PXS, the PIXA that does not fit into a whole 0.001 PXS was burned; since hardfork 30 it is paid to the author as PIXA ([Reward Examples](../19-economics-lab/reward-examples.md)).

**What this means today.** On 2026-10-08 a block's nominal issuance was about 0.936 PIXA (block 979,298):

- **Content:** about 0.655 PIXA to the reward fund.
- **DPF:** about 0.140 PIXA, which is 0.0027 PXS at the median; paid as 0.002 or 0.003 PXS a block so that the blocks together receive the exact share.
- **Witnesses:** about 0.141 PIXA, paid as Pixa Power to the block's producer, who also takes the split's rounding remainder (`producer_reward` 0.140999 VESTS a block after hardfork 30, against 0.328999 before).

The chain issues the nominal amount, about **9.65% a year** at the block height of 2026-12-30. Before hardfork 30 it issued about 1.16 times that, about 11.3%, because of the witness weighting and despite the DPF's rounding loss ([Supply, Inflation and Yield](../04-tokens-and-economy/supply-inflation-and-yield.md)).

## Pixa Supra (PXS) and the price feed

PXS promises no price. It has no peg, cannot be redeemed for money and pays no interest, and no one stands behind its value. The rows below are the rules the chain applies to it.

| Parameter | Hive 1.28.7 | Pixa 1.30.0 | Kind | Source |
|---|---|---|---|---|
| What a feed states | HIVE per HBD (US dollar) | **PIXA per PXS (one Big Mac)** ¹ | Software | [bigmac-feed][feed] |
| Feed sample | hourly, middle feed | same | Consensus | [config.hpp:192][cfg-192] |
| Feeds needed for a sample | 7 | a quorum of the scheduled witnesses ² | Consensus | [database.cpp:2445-2447][db-2445] |
| Feed lifetime | 7 days | 7 days | Consensus | [config.hpp:195][cfg-195] |
| Median in force | last 84 samples (3.5 days) | same | Consensus | [config.hpp:194][cfg-194] |
| Genesis median | none | **102 PIXA per PXS** | Genesis | [database_init.cpp:433-441][init-433] |
| Live median | — | 1,638.753 PIXA per PXS on 2026-12-30; 51.000 on 2026-11-03 ³ | State | `get_current_median_history_price` |
| Interest | savings only; witness median, 10% live | **0, liquid or in savings, enforced** ⁴ | Consensus | [hive_operations.cpp:329-336][ops-329] |
| Printing stops at debt ratio | 20% | 20%; **15%, reduced from 10%,** from hardfork 32 ⁵ | Consensus | [config.hpp:369-370][cfg-369] |
| Haircut starts at debt ratio | 30% | 30% ⁶ | Consensus | [config.hpp:372][cfg-372] |
| Conversion PXS → PIXA | 3.5 days, at the median | same ⁶; **a weekly limit and a ceiling** from hardfork 32 ⁵ | Consensus | [config.hpp:199][cfg-199] |
| Conversion PIXA → PXS | 200% collateral, 5% fee, 3.5 days | same ⁷; **a weekly limit** from hardfork 32 ⁵ | Consensus | [config.hpp:201-202][cfg-201] |
| Savings withdrawal | 3 days | 3 days | Consensus | [config.hpp:204][cfg-204] |

1. The feed software sets what a feed means. `bigmac-feed` v1.6.0, which the `pixa-node-witness` repository ships, prices one Big Mac in the local currency of the witness's country, at the pick-up price in Pixa's own price file or at a price the witness declares, and divides it by PIXA's fair value on its markets converted into that currency, so no currency is privileged ([Oracle and Price Feed](../05-pixa-supra/oracle-and-price-feed.md#what-a-feed-states), [Become a Witness](../10-node-operators/become-a-witness.md#5-publish-the-price-feed)). The feed software is not part of consensus.
2. The chain takes no sample in an hour when too few witnesses have a current feed; the median in force then stays as it was. `get_config` still prints `HIVE_MIN_FEEDS: 7`; the runtime check differs.
3. On 2026-12-30, at block 3,359,842. This is the figure conversions use, already held down by the haircut (`current_median_history`); the median of the samples was 1,736.465 (`market_median_history`). It was 51.000 on 2026-11-03 and 51.833 on 2026-10-08. See the note below.
4. Witnesses cannot publish any other value ([hive_operations.hpp:432][opsh-432]).
5. The debt ratio is the value of the PXS outside the treasury as a share of that PXS plus all PIXA. Until hardfork 32 there is one step: under 20%, part of each author reward is paid in PXS, and from 20% that part is paid in PIXA ([database.cpp:2943-2964][db-2943]). From hardfork 32 the part is paid in PXS up to 10%, less of it between 10% and 15%, and none from 15% ([below](#from-hardfork-32)).
6. Above 30%, one PXS converts to at most **3P ÷ 7S PIXA**, where P is the PIXA supply and S the PXS outside the treasury ([database.cpp:2500-2528][db-2500]).
7. Refused at a debt ratio of 20%, or if it would pass 20% ([hive_evaluator_transfer.cpp:579-580][tr-579]). From hardfork 32: refused at 15%, or if it would reach 15%.

**The live median has left the placeholder.** On 2026-10-08 every witness published 6.22 USD (a US Big Mac) ÷ 0.12 USD, an agreed placeholder price for PIXA. On 2026-11-03 seven of the 21 scheduled witnesses still did, and the median was 51.000. Since then the feeds follow what the witnesses read on PIXA's markets. On 2026-12-30 the feeds in force ran from 3,907.878 to 13,353.205 PIXA per PXS, and the median of the 84 samples was 1,736.465 and rising. At that median the debt ratio is above 30%, so the chain uses the lower 1,638.753 for conversions ([what the feeds read](../05-pixa-supra/oracle-and-price-feed.md#what-it-reads-today)).

**The same thresholds as collateral ratios.** Let R be the value of all PIXA divided by the value of the PXS outside the treasury, both at the median feed. The debt ratio d and R are linked by R = 1/d − 1. This gives:

- PXS printing stops at R ≤ **4×**, in one step. From [hardfork 32](#from-hardfork-32) it is in full down to R = **9×** and stops at **5.67×**.
- The haircut starts at R < **2.33×**. Below that, a PXS settles for the factor **min(1, 3R ÷ 7)** of its feed value.
- On 2026-10-08, R was about 1,145×: 100,780,034 PIXA against 1,699 PXS outside the treasury, at 51.833. On 2026-11-03, about 155×: 100,931,814 PIXA against 12,771 PXS, at 51.000. On 2026-12-30, at block 3,359,842, about 2.2×: 115,761,340 PIXA against 30,283 PXS, at 1,736.465, so the haircut applied.
- The protocol has no upper threshold.

The PXS design notes describe a corridor of "roughly 3× to 10×"; the numbers on this page are the ones the chain enforces ([the two compared](../05-pixa-supra/haircut-corridor-and-settlement.md#corridor-and-thresholds-design-and-chain)).

## Decentralized Pixa Fund (DPF)

| Parameter | Hive 1.28.7 | Pixa 1.30.0 | Kind | Source |
|---|---|---|---|---|
| Treasury account | `hive.fund` | **`pixa.omnibus`** ¹ | Consensus | [config.hpp:482-483][cfg-482] |
| Daily budget | 1% of treasury, paid hourly | same | Consensus | [dhf_processor.cpp:153-158][dhf-153] |
| Hourly proposal pay | rounded down to 0.001 each hour | **exact over the proposal's life**, since HF30 ⁴; **times the print rate** from hardfork 32 ⁵ | Consensus | [dhf_processor.cpp:188-208][dhf130-188] |
| Liquid tokens in the treasury | converted to HBD | converted to PXS ² | Consensus | [hive_evaluator_transfer.cpp:266-285][tr-266] |
| Proposal fee | 10 HBD + 1 per day beyond 60 | 10 PXS + 1 per day beyond 60 | Consensus | [config.hpp:490-496][cfg-490] |
| Proposal subject | 80 bytes | 80 bytes | Consensus | [config.hpp:491][cfg-491] |
| Governance vote lifetime | 365 days | 365 days | Consensus | [config.hpp:178][cfg-178] |
| Return proposal | id 0 | **id 2** ³ | State | `list_proposals` |

1. On both chains `steem.dao` also counts as treasury. On Pixa, `pixa.omnibus` has no keys.
2. PIXA transferred to the treasury is converted at once, at the median. Any PIXA balance it holds converts at 0.05% per day ([config.hpp:497][cfg-497], [dhf_processor.cpp:342][dhf-342]).
3. A proposal id is chain data, not a constant.
4. Each hour pays the difference between two running totals measured from the proposal's start, so the part below 0.001 PXS carries over instead of being discarded; before hardfork 30 a proposal paying less than 0.024 PXS a day received nothing.
5. From hardfork 32: in full up to a debt ratio of 10%, nothing from 15%. What is not paid stays in the treasury ([From hardfork 32](#from-hardfork-32)).

## Resource Credits

| Parameter | Hive 1.28.7 | Pixa 1.30.0 | Kind | Source |
|---|---|---|---|---|
| Recharge | 5 days | 5 days | Consensus | [config.hpp:509][cfg-509] |
| Cost of an operation | set by network load | same | State | `rc_api.get_resource_pool`, `rc_api.get_rc_stats` |

## From hardfork 31

Hardfork 31 has been active since block 3,107,583 (2026-12-21 12:00 UTC) ([Hardfork 31](../07-governance/hardfork-31.md)). Where a value below differs from a table above, the one below is in force. The values below are cited at tag [`v1.31.1`][pixa-1311] of `pixagram-blockchain/pixacore`.

| Parameter | Until HF31 | From HF31 | Kind | Source |
|---|---|---|---|---|
| Cost of a full-strength vote | 2% of full mana (`vote_power_reserve_rate` 10) | **3%** (rate 5) ¹ | Consensus | [config.hpp:271][cfg131-270] |
| Voting and downvote mana recharge | 5 days (432,000 s) | **6 days 16 hours (576,000 s)**, 15% a day ² | Consensus | [config.hpp:270][cfg131-270] |
| Delegation return | 5 days | **7 days** (604,800 s) ³ | Consensus | [config.hpp:272][cfg131-270] |
| Resource Credits recharge | 5 days | 5 days | Consensus | [config.hpp:611][cfg131-611] |
| Author reward curve | convergent linear, with *s* = 2,500 | **capped quadratic**, with the ceiling *c* ⁴ | Consensus | [misc_utilities.hpp:21][misc131-21], [reward.cpp:75][rew131-75] |
| Reward floor | — | **30%**: what a vote on the smallest post is worth, of a vote at the ceiling | Consensus | [config.hpp:290][cfg131-290] |
| Reward ceiling *c* | — | **290% of the level** ⁵ | State | [config.hpp:291-293][cfg131-290], [reward_ceiling.cpp][ceil131] |
| Vote histogram | — | 256 buckets, four per doubling of rshares, fading over 15 days | Consensus | [config.hpp:294-296][cfg131-290] |
| Curation share · curation curve · content constant | 40% · convergent square root · 2,500 | same | Consensus | [`doc/hf31-reward-curve.md`][doc131-curve] |
| Vote dust deduction · downvote mana | 50,000 rshares · 25% of voting mana | same | Consensus | [`doc/hf31-nft-and-voting-bar.md`][doc131-bar] |
| Hardfork quorum | 17 of 21 scheduled witnesses | same | Consensus | [config.hpp:230][cfg131-230], `get_witness_schedule` |

1. Mana used = full mana × weight × 86,400 ÷ (rate × recharge time): 86,400 ÷ (10 × 432,000) = 2% before, 86,400 ÷ (5 × 576,000) = 3% after. A full-strength vote therefore carries 1.5 times the rshares.
2. The recharge time becomes the state value `voting_mana_regeneration_seconds`, returned by `get_dynamic_global_properties`. At the hardfork block every bar is first brought up to date at the old rate.
3. A delegation removed before the hardfork keeps its return date.
4. With *r* a post's net rshares: claim = *r* × min(*r* + 3*c* ÷ 10, *c*) ÷ *c*, in whole numbers, and *r* while *c* is 0. A post is still paid claim × reward balance ÷ recent claims ([Proof-of-Brain](../02-social-layer/proof-of-brain.md#from-hardfork-31)).
5. The level is the post size, in rshares, above which half of the votes of the last 15 days sit; one post counts for at most four levels. Read *c* live as `author_reward_ceiling` in `get_reward_fund`; it is `"0"` before the hardfork.

### NFTs

| Parameter | From HF31 | Kind | Source |
|---|---|---|---|
| Operation | `nft_operation` (37), active authority; five actions | Consensus | [operations.hpp:64][ops131-64], [nft_operations.hpp][nft131] |
| What can be minted | a root post, by its author, once | Consensus | [`37_nft.md`][doc131-nft] |
| Copies per NFT | 1 to 10,000 | Consensus | [config.hpp:341][cfg131-340] |
| Mint fee | 1.000 PXS per copy, burned | Consensus | [config.hpp:349][cfg131-340] |
| Royalty | 0 to 25% of each later sale, fixed at minting, rounded down to 0.001 PXS | Consensus | [config.hpp:342][cfg131-340] |
| Licence text | UTF-8, at most 73,728 bytes (72 KiB); the state keeps its SHA-256 and its length | Consensus | [config.hpp:343][cfg131-340] |
| Price of an offer | fixed, positive, in PXS | Consensus | [`37_nft.md`][doc131-nft] |
| End of an offer | a time in the future, or none ¹ | Consensus | [`37_nft.md`][doc131-nft] |
| Virtual operations | `nft_sold` (93) for every purchase; `nft_royalty` (94) when a royalty is paid | Consensus | [operations.hpp:125-126][ops131-125] |

1. An offer with no end date holds the latest time an operation can carry, 2106-02-07 06:28:15 UTC. The node's JSON writes every time after 2038-01-19 03:14:07 as the time 2³² seconds earlier, so this one reads `1969-12-31T23:59:59`.

`database_api.get_nft_params` returns the limits and the fee per copy in force at the head block. PXS promises no price; in these rows it is the unit that fees and prices are counted in.

## From hardfork 32

Hardfork 32 is set for 2026-12-31 12:00 UTC and needs release 1.32.1 ([Hardfork 32](../07-governance/hardfork-32.md#when-it-applies)). Nothing in this section is in force before it starts. From then on, where a value below differs from a table above, the one below holds. PXS promises no price; the values below limit how it is created and converted. The source of each value is [`config.hpp`](https://github.com/pixagram-blockchain/pixacore/blob/ac13debb/libraries/protocol/include/hive/protocol/config.hpp) of release 1.32.1 at commit `ac13deb`, where the names begin with `PIXA_HF32_` or `PIXA_PXS_`.

### Conversions, printing and the fund

| Parameter | Until HF32 | From HF32 | Kind |
|---|---|---|---|
| Conversion PXS → PIXA, per account | no limit | PXS worth **5%** of the account's Pixa Power in any 7 days ¹ | Consensus |
| Conversion PIXA → PXS, per account | no limit | PXS worth **10%** of the account's Pixa Power in any 7 days ¹ | Consensus |
| Return of used conversion power | — | 7 to 8 days after its use ² | Consensus |
| Cover for new PXS | — | the account's own Pixa Power is worth more than the PXS it holds afterwards ³ | Consensus |
| PIXA → PXS refused at debt ratio | 20% or more, or if it would pass 20% | **15%** or more, before or after the conversion | Consensus |
| What PXS → PIXA pays | the median 3.5 days later | the same, at most the PIXA the PXS were worth at the request; unused PXS return | Consensus |
| Printing in full up to debt ratio (`pxs_start_percent`) | 20% | **10%** ⁴ | Consensus |
| Printing stops at debt ratio (`pxs_stop_percent`) | 20% | **15%** ⁴ | Consensus |
| Proposal pay | in full | multiplied by the print rate; the rest stays in the treasury | Consensus |
| Haircut starts at debt ratio | 30% | 30% | Consensus |

1. One shared amount: a conversion out of PXS uses twice its value. The Pixa Power counted is the account's own, less what it lends out, plus what is lent to it, less the next weekly step of a power-down.
2. Use is recorded per day, and a day's use returns when the day is more than 7 days old.
3. Own Pixa Power includes what is lent out and excludes what is borrowed. The PXS counted are liquid, in savings and in unclaimed rewards.
4. Print rate = (15% − *d*) ÷ 5% between the two values of the debt ratio *d*. As collateral ratios: in full above *R* = **9**, zero from *R* = **5.67**.

### The two witness lists

| Parameter | Value | Kind |
|---|---|---|
| Counting witnesses | the 21 with the most votes among those with an active signing key and votes of at least 1% of all VESTS, read once per round | Consensus |
| Witnesses needed to restrict an account | **17**, a fixed number. The quorum of a hardfork scales with the number of scheduled witnesses; this one does not | Consensus |
| End after a witness removes the name | at once, below 17 | Consensus |
| How long a witness that no longer counts still holds a restriction | 7 days | Consensus |
| Names per operation | 400 on each list, added and removed together | Consensus |
| Names per witness | 5,000 on each list | Consensus |
| Accounts that cannot be named | `pixa.omnibus`, `steem.dao`, `null`, `temp`, `miners` | Consensus |

Read the state with `database_api.get_blacklist_witnesses`, `find_account_restrictions`, `list_account_restrictions` and `list_witness_blacklist`, and an account's free conversion power in `conversion_power_limit` and `conversion_power_used` of `database_api.find_accounts` ([Data Model](../11-protocol-reference/data-model.md#from-release-132)).

## Reading live values

Every call below works against any public node; `api.pixagram.com` is the default. That endpoint renames Hive's `hbd_*` fields to `pxs_*` (for example `pxs_balance` and `current_pxs_supply`). A 1.30.1 node itself keeps Hive's field names; from release 1.31 the node writes Pixa's names and still accepts Hive's ([Differences from Hive](../09-developers/differences-from-hive.md#from-release-131)).

```bash
rpc() { curl -s -X POST https://api.pixagram.com -H 'Content-Type: application/json' \
  -d "{\"jsonrpc\":\"2.0\",\"method\":\"$1\",\"params\":$2,\"id\":1}"; }

rpc condenser_api.get_dynamic_global_properties '[]'   # supply, issuance split, block size, fund ledger
rpc database_api.get_config '{}'                        # compiled constants
rpc condenser_api.get_chain_properties '[]'             # witness medians: account fee, block size
rpc condenser_api.get_witness_schedule '[]'             # scheduled witnesses, hardfork quorum
rpc condenser_api.get_feed_history '[]'                 # 84 hourly samples and the median in force
rpc condenser_api.get_reward_fund '["post"]'            # curation share, curves, recent_claims; author_reward_ceiling from 1.31
rpc database_api.get_nft_params '{}'                    # NFT limits and mint fee, on a 1.31 node
rpc database_api.get_hardfork_properties '{}'           # last and next hardfork
rpc database_api.list_proposals '{"start":[""],"limit":50,"order":"by_creator","order_direction":"ascending","status":"all"}'
```

## Figures you may meet elsewhere

| You may read | What the chain does |
|---|---|
| "72 kB posts" | No such limit exists. Posts are bounded by the transaction limit and, through the public endpoint, by its request size ([table](#transaction-and-block-size)). |
| "128 KiB transaction limit" | 128 KiB is only the smallest block size witnesses may vote for. |
| "1,000+ transactions per second" | That is capacity, not a measurement. A 2 MiB block every 3 seconds can carry far more small operations, and no load test of Pixa has been published. |
| "Hardfork 32", in a text from before 2026-12-10 | Hardfork 31. Until release 1.31.0 the NFTs, the voting bar and the reward curve were written as hardfork 32; they are part of [hardfork 31](../07-governance/hardfork-31.md#when-it-applies). Later texts mean [hardfork 32](../07-governance/hardfork-32.md) of release 1.32.1. |
| "Buying and selling artworks is planned for 2027" | It came with hardfork 31 on 2026-12-21 ([NFTs and Marketplace](../17-marketplace/nfts-and-marketplace.md)). |
| "21 witnesses" | Up to 21 are elected and 1 is required. Read the live count from `get_witness_schedule`. |
| "Deflationary" | PIXA is issued in every block ([Issuance](#issuance)). The burns today are the account creation fee, the PIXA used up by PIXA → PXS conversions (5% fee included), and anything sent to `null`. |
| "17.5% of inflation to the DPF" | 15% nominal; since hardfork 30 paid exactly, before it reduced by rounding ([Issuance](#issuance)). |
| "PXS is pegged" | Nothing defends a PXS price. Witnesses report a Big Mac reference, and conversions settle at the median within the [haircut](#pixa-supra-pxs-and-the-price-feed). |
| "Zero fees" | Most operations carry no fee and consume Resource Credits instead. Four cost a fee: opening an account (or a ticket claimed with Resource Credits), creating a DPF proposal, converting PIXA to PXS, and minting an NFT (1.000 PXS per copy, since hardfork 31). |

[pixa-commit]: https://github.com/pixagram-blockchain/pixacore/tree/48f75a28840c24e5a5b42ccb4f94dc8668ecb443
[hive-config]: https://github.com/openhive-network/hive/blob/1.28.7/libraries/protocol/include/hive/protocol/config.hpp
[feed]: https://github.com/pixagram-blockchain/bigmac-feed/tree/474e3a0522e81c746acb892aaad0445eebdace53
[pixa-1301]: https://github.com/pixagram-blockchain/pixacore/tree/7191f1848957d2378691b2cff8a84a37e4c71ad9
[pixa-1311]: https://github.com/pixagram-blockchain/pixacore/tree/75e1cf0221289ecafad04ded7d7d94322ac9c780
[cfg131-230]: https://github.com/pixagram-blockchain/pixacore/blob/75e1cf0221289ecafad04ded7d7d94322ac9c780/libraries/protocol/include/hive/protocol/config.hpp#L230
[cfg131-270]: https://github.com/pixagram-blockchain/pixacore/blob/75e1cf0221289ecafad04ded7d7d94322ac9c780/libraries/protocol/include/hive/protocol/config.hpp#L270-L272
[cfg131-290]: https://github.com/pixagram-blockchain/pixacore/blob/75e1cf0221289ecafad04ded7d7d94322ac9c780/libraries/protocol/include/hive/protocol/config.hpp#L290-L296
[cfg131-340]: https://github.com/pixagram-blockchain/pixacore/blob/75e1cf0221289ecafad04ded7d7d94322ac9c780/libraries/protocol/include/hive/protocol/config.hpp#L340-L349
[cfg131-611]: https://github.com/pixagram-blockchain/pixacore/blob/75e1cf0221289ecafad04ded7d7d94322ac9c780/libraries/protocol/include/hive/protocol/config.hpp#L611
[misc131-21]: https://github.com/pixagram-blockchain/pixacore/blob/75e1cf0221289ecafad04ded7d7d94322ac9c780/libraries/protocol/include/hive/protocol/misc_utilities.hpp#L21
[rew131-75]: https://github.com/pixagram-blockchain/pixacore/blob/75e1cf0221289ecafad04ded7d7d94322ac9c780/libraries/chain/util/reward.cpp#L75
[ceil131]: https://github.com/pixagram-blockchain/pixacore/blob/75e1cf0221289ecafad04ded7d7d94322ac9c780/libraries/chain/util/reward_ceiling.cpp
[ops131-64]: https://github.com/pixagram-blockchain/pixacore/blob/75e1cf0221289ecafad04ded7d7d94322ac9c780/libraries/protocol/include/hive/protocol/operations.hpp#L64
[ops131-125]: https://github.com/pixagram-blockchain/pixacore/blob/75e1cf0221289ecafad04ded7d7d94322ac9c780/libraries/protocol/include/hive/protocol/operations.hpp#L125-L126
[nft131]: https://github.com/pixagram-blockchain/pixacore/blob/75e1cf0221289ecafad04ded7d7d94322ac9c780/libraries/protocol/include/hive/protocol/nft_operations.hpp
[doc131-nft]: https://github.com/pixagram-blockchain/pixacore/blob/75e1cf0221289ecafad04ded7d7d94322ac9c780/doc/devs/operations/37_nft.md
[doc131-curve]: https://github.com/pixagram-blockchain/pixacore/blob/75e1cf0221289ecafad04ded7d7d94322ac9c780/doc/hf31-reward-curve.md
[doc131-bar]: https://github.com/pixagram-blockchain/pixacore/blob/75e1cf0221289ecafad04ded7d7d94322ac9c780/doc/hf31-nft-and-voting-bar.md
[cfg-45]: https://github.com/pixagram-blockchain/pixacore/blob/48f75a28840c24e5a5b42ccb4f94dc8668ecb443/libraries/protocol/include/hive/protocol/config.hpp#L45-L47
[cfg-53]: https://github.com/pixagram-blockchain/pixacore/blob/48f75a28840c24e5a5b42ccb4f94dc8668ecb443/libraries/protocol/include/hive/protocol/config.hpp#L53
[cfg-59]: https://github.com/pixagram-blockchain/pixacore/blob/48f75a28840c24e5a5b42ccb4f94dc8668ecb443/libraries/protocol/include/hive/protocol/config.hpp#L59
[cfg-65]: https://github.com/pixagram-blockchain/pixacore/blob/48f75a28840c24e5a5b42ccb4f94dc8668ecb443/libraries/protocol/include/hive/protocol/config.hpp#L65
[cfg-143]: https://github.com/pixagram-blockchain/pixacore/blob/48f75a28840c24e5a5b42ccb4f94dc8668ecb443/libraries/protocol/include/hive/protocol/config.hpp#L143
[cfg-145]: https://github.com/pixagram-blockchain/pixacore/blob/48f75a28840c24e5a5b42ccb4f94dc8668ecb443/libraries/protocol/include/hive/protocol/config.hpp#L145
[cfg-155]: https://github.com/pixagram-blockchain/pixacore/blob/48f75a28840c24e5a5b42ccb4f94dc8668ecb443/libraries/protocol/include/hive/protocol/config.hpp#L155
[cfg-160]: https://github.com/pixagram-blockchain/pixacore/blob/48f75a28840c24e5a5b42ccb4f94dc8668ecb443/libraries/protocol/include/hive/protocol/config.hpp#L160
[cfg-167]: https://github.com/pixagram-blockchain/pixacore/blob/48f75a28840c24e5a5b42ccb4f94dc8668ecb443/libraries/protocol/include/hive/protocol/config.hpp#L167
[cfg-170]: https://github.com/pixagram-blockchain/pixacore/blob/48f75a28840c24e5a5b42ccb4f94dc8668ecb443/libraries/protocol/include/hive/protocol/config.hpp#L170
[cfg-171]: https://github.com/pixagram-blockchain/pixacore/blob/48f75a28840c24e5a5b42ccb4f94dc8668ecb443/libraries/protocol/include/hive/protocol/config.hpp#L171
[cfg-172]: https://github.com/pixagram-blockchain/pixacore/blob/48f75a28840c24e5a5b42ccb4f94dc8668ecb443/libraries/protocol/include/hive/protocol/config.hpp#L172
[cfg-173]: https://github.com/pixagram-blockchain/pixacore/blob/48f75a28840c24e5a5b42ccb4f94dc8668ecb443/libraries/protocol/include/hive/protocol/config.hpp#L173
[cfg-178]: https://github.com/pixagram-blockchain/pixacore/blob/48f75a28840c24e5a5b42ccb4f94dc8668ecb443/libraries/protocol/include/hive/protocol/config.hpp#L178
[cfg-185]: https://github.com/pixagram-blockchain/pixacore/blob/48f75a28840c24e5a5b42ccb4f94dc8668ecb443/libraries/protocol/include/hive/protocol/config.hpp#L185
[cfg-188]: https://github.com/pixagram-blockchain/pixacore/blob/48f75a28840c24e5a5b42ccb4f94dc8668ecb443/libraries/protocol/include/hive/protocol/config.hpp#L188
[cfg-189]: https://github.com/pixagram-blockchain/pixacore/blob/48f75a28840c24e5a5b42ccb4f94dc8668ecb443/libraries/protocol/include/hive/protocol/config.hpp#L189-L190
[cfg-192]: https://github.com/pixagram-blockchain/pixacore/blob/48f75a28840c24e5a5b42ccb4f94dc8668ecb443/libraries/protocol/include/hive/protocol/config.hpp#L192
[cfg-194]: https://github.com/pixagram-blockchain/pixacore/blob/48f75a28840c24e5a5b42ccb4f94dc8668ecb443/libraries/protocol/include/hive/protocol/config.hpp#L194
[cfg-195]: https://github.com/pixagram-blockchain/pixacore/blob/48f75a28840c24e5a5b42ccb4f94dc8668ecb443/libraries/protocol/include/hive/protocol/config.hpp#L195
[cfg-199]: https://github.com/pixagram-blockchain/pixacore/blob/48f75a28840c24e5a5b42ccb4f94dc8668ecb443/libraries/protocol/include/hive/protocol/config.hpp#L199
[cfg-201]: https://github.com/pixagram-blockchain/pixacore/blob/48f75a28840c24e5a5b42ccb4f94dc8668ecb443/libraries/protocol/include/hive/protocol/config.hpp#L201-L202
[cfg-204]: https://github.com/pixagram-blockchain/pixacore/blob/48f75a28840c24e5a5b42ccb4f94dc8668ecb443/libraries/protocol/include/hive/protocol/config.hpp#L204
[cfg-215]: https://github.com/pixagram-blockchain/pixacore/blob/48f75a28840c24e5a5b42ccb4f94dc8668ecb443/libraries/protocol/include/hive/protocol/config.hpp#L215
[cfg-230]: https://github.com/pixagram-blockchain/pixacore/blob/48f75a28840c24e5a5b42ccb4f94dc8668ecb443/libraries/protocol/include/hive/protocol/config.hpp#L230-L232
[cfg-234]: https://github.com/pixagram-blockchain/pixacore/blob/48f75a28840c24e5a5b42ccb4f94dc8668ecb443/libraries/protocol/include/hive/protocol/config.hpp#L234
[cfg-235]: https://github.com/pixagram-blockchain/pixacore/blob/48f75a28840c24e5a5b42ccb4f94dc8668ecb443/libraries/protocol/include/hive/protocol/config.hpp#L235
[cfg-237]: https://github.com/pixagram-blockchain/pixacore/blob/48f75a28840c24e5a5b42ccb4f94dc8668ecb443/libraries/protocol/include/hive/protocol/config.hpp#L237
[cfg-238]: https://github.com/pixagram-blockchain/pixacore/blob/48f75a28840c24e5a5b42ccb4f94dc8668ecb443/libraries/protocol/include/hive/protocol/config.hpp#L238
[cfg-240]: https://github.com/pixagram-blockchain/pixacore/blob/48f75a28840c24e5a5b42ccb4f94dc8668ecb443/libraries/protocol/include/hive/protocol/config.hpp#L240-L241
[cfg-242]: https://github.com/pixagram-blockchain/pixacore/blob/48f75a28840c24e5a5b42ccb4f94dc8668ecb443/libraries/protocol/include/hive/protocol/config.hpp#L242
[cfg-246]: https://github.com/pixagram-blockchain/pixacore/blob/48f75a28840c24e5a5b42ccb4f94dc8668ecb443/libraries/protocol/include/hive/protocol/config.hpp#L246
[cfg-250]: https://github.com/pixagram-blockchain/pixacore/blob/48f75a28840c24e5a5b42ccb4f94dc8668ecb443/libraries/protocol/include/hive/protocol/config.hpp#L250
[cfg-251]: https://github.com/pixagram-blockchain/pixacore/blob/48f75a28840c24e5a5b42ccb4f94dc8668ecb443/libraries/protocol/include/hive/protocol/config.hpp#L251
[cfg-256]: https://github.com/pixagram-blockchain/pixacore/blob/48f75a28840c24e5a5b42ccb4f94dc8668ecb443/libraries/protocol/include/hive/protocol/config.hpp#L256
[cfg-260]: https://github.com/pixagram-blockchain/pixacore/blob/48f75a28840c24e5a5b42ccb4f94dc8668ecb443/libraries/protocol/include/hive/protocol/config.hpp#L260-L262
[cfg-267]: https://github.com/pixagram-blockchain/pixacore/blob/48f75a28840c24e5a5b42ccb4f94dc8668ecb443/libraries/protocol/include/hive/protocol/config.hpp#L267-L268
[cfg-271]: https://github.com/pixagram-blockchain/pixacore/blob/48f75a28840c24e5a5b42ccb4f94dc8668ecb443/libraries/protocol/include/hive/protocol/config.hpp#L271
[cfg-294]: https://github.com/pixagram-blockchain/pixacore/blob/48f75a28840c24e5a5b42ccb4f94dc8668ecb443/libraries/protocol/include/hive/protocol/config.hpp#L273-L294
[cfg-300]: https://github.com/pixagram-blockchain/pixacore/blob/48f75a28840c24e5a5b42ccb4f94dc8668ecb443/libraries/protocol/include/hive/protocol/config.hpp#L300-L301
[cfg-302]: https://github.com/pixagram-blockchain/pixacore/blob/48f75a28840c24e5a5b42ccb4f94dc8668ecb443/libraries/protocol/include/hive/protocol/config.hpp#L302
[cfg-363]: https://github.com/pixagram-blockchain/pixacore/blob/48f75a28840c24e5a5b42ccb4f94dc8668ecb443/libraries/protocol/include/hive/protocol/config.hpp#L363
[cfg-369]: https://github.com/pixagram-blockchain/pixacore/blob/48f75a28840c24e5a5b42ccb4f94dc8668ecb443/libraries/protocol/include/hive/protocol/config.hpp#L369-L370
[cfg-372]: https://github.com/pixagram-blockchain/pixacore/blob/48f75a28840c24e5a5b42ccb4f94dc8668ecb443/libraries/protocol/include/hive/protocol/config.hpp#L372
[cfg-374]: https://github.com/pixagram-blockchain/pixacore/blob/48f75a28840c24e5a5b42ccb4f94dc8668ecb443/libraries/protocol/include/hive/protocol/config.hpp#L374-L375
[cfg-378]: https://github.com/pixagram-blockchain/pixacore/blob/48f75a28840c24e5a5b42ccb4f94dc8668ecb443/libraries/protocol/include/hive/protocol/config.hpp#L378
[cfg-390]: https://github.com/pixagram-blockchain/pixacore/blob/48f75a28840c24e5a5b42ccb4f94dc8668ecb443/libraries/protocol/include/hive/protocol/config.hpp#L390-L391
[cfg-391]: https://github.com/pixagram-blockchain/pixacore/blob/48f75a28840c24e5a5b42ccb4f94dc8668ecb443/libraries/protocol/include/hive/protocol/config.hpp#L391-L392
[cfg-407]: https://github.com/pixagram-blockchain/pixacore/blob/48f75a28840c24e5a5b42ccb4f94dc8668ecb443/libraries/protocol/include/hive/protocol/config.hpp#L407
[cfg-417]: https://github.com/pixagram-blockchain/pixacore/blob/48f75a28840c24e5a5b42ccb4f94dc8668ecb443/libraries/protocol/include/hive/protocol/config.hpp#L417
[cfg-443]: https://github.com/pixagram-blockchain/pixacore/blob/48f75a28840c24e5a5b42ccb4f94dc8668ecb443/libraries/protocol/include/hive/protocol/config.hpp#L443-L445
[cfg-452]: https://github.com/pixagram-blockchain/pixacore/blob/48f75a28840c24e5a5b42ccb4f94dc8668ecb443/libraries/protocol/include/hive/protocol/config.hpp#L452
[cfg-453]: https://github.com/pixagram-blockchain/pixacore/blob/48f75a28840c24e5a5b42ccb4f94dc8668ecb443/libraries/protocol/include/hive/protocol/config.hpp#L453
[cfg-454]: https://github.com/pixagram-blockchain/pixacore/blob/48f75a28840c24e5a5b42ccb4f94dc8668ecb443/libraries/protocol/include/hive/protocol/config.hpp#L454
[cfg-482]: https://github.com/pixagram-blockchain/pixacore/blob/48f75a28840c24e5a5b42ccb4f94dc8668ecb443/libraries/protocol/include/hive/protocol/config.hpp#L482-L483
[cfg-490]: https://github.com/pixagram-blockchain/pixacore/blob/48f75a28840c24e5a5b42ccb4f94dc8668ecb443/libraries/protocol/include/hive/protocol/config.hpp#L490-L496
[cfg-491]: https://github.com/pixagram-blockchain/pixacore/blob/48f75a28840c24e5a5b42ccb4f94dc8668ecb443/libraries/protocol/include/hive/protocol/config.hpp#L491
[cfg-497]: https://github.com/pixagram-blockchain/pixacore/blob/48f75a28840c24e5a5b42ccb4f94dc8668ecb443/libraries/protocol/include/hive/protocol/config.hpp#L497
[cfg-509]: https://github.com/pixagram-blockchain/pixacore/blob/48f75a28840c24e5a5b42ccb4f94dc8668ecb443/libraries/protocol/include/hive/protocol/config.hpp#L509
[sym-20]: https://github.com/pixagram-blockchain/pixacore/blob/48f75a28840c24e5a5b42ccb4f94dc8668ecb443/libraries/protocol/include/hive/protocol/asset_symbol.hpp#L20-L28
[sym-41]: https://github.com/pixagram-blockchain/pixacore/blob/48f75a28840c24e5a5b42ccb4f94dc8668ecb443/libraries/protocol/include/hive/protocol/asset_symbol.hpp#L41-L56
[ops-123]: https://github.com/pixagram-blockchain/pixacore/blob/48f75a28840c24e5a5b42ccb4f94dc8668ecb443/libraries/protocol/hive_operations.cpp#L123-L138
[ops-312]: https://github.com/pixagram-blockchain/pixacore/blob/48f75a28840c24e5a5b42ccb4f94dc8668ecb443/libraries/protocol/hive_operations.cpp#L312-L325
[ops-329]: https://github.com/pixagram-blockchain/pixacore/blob/48f75a28840c24e5a5b42ccb4f94dc8668ecb443/libraries/protocol/hive_operations.cpp#L329-L336
[opsh-432]: https://github.com/pixagram-blockchain/pixacore/blob/48f75a28840c24e5a5b42ccb4f94dc8668ecb443/libraries/protocol/include/hive/protocol/hive_operations.hpp#L432
[db-580]: https://github.com/pixagram-blockchain/pixacore/blob/48f75a28840c24e5a5b42ccb4f94dc8668ecb443/libraries/chain/database.cpp#L576-L582
[db-1694]: https://github.com/pixagram-blockchain/pixacore/blob/48f75a28840c24e5a5b42ccb4f94dc8668ecb443/libraries/chain/database.cpp#L1694-L1699
[db-1740]: https://github.com/pixagram-blockchain/pixacore/blob/48f75a28840c24e5a5b42ccb4f94dc8668ecb443/libraries/chain/database.cpp#L1740-L1752
[db-1762]: https://github.com/pixagram-blockchain/pixacore/blob/48f75a28840c24e5a5b42ccb4f94dc8668ecb443/libraries/chain/database.cpp#L1762-L1779
[db-1783]: https://github.com/pixagram-blockchain/pixacore/blob/48f75a28840c24e5a5b42ccb4f94dc8668ecb443/libraries/chain/database.cpp#L1783-L1787
[db-2445]: https://github.com/pixagram-blockchain/pixacore/blob/48f75a28840c24e5a5b42ccb4f94dc8668ecb443/libraries/chain/database.cpp#L2445-L2447
[db-2500]: https://github.com/pixagram-blockchain/pixacore/blob/48f75a28840c24e5a5b42ccb4f94dc8668ecb443/libraries/chain/database.cpp#L2500-L2528
[db-2943]: https://github.com/pixagram-blockchain/pixacore/blob/48f75a28840c24e5a5b42ccb4f94dc8668ecb443/libraries/chain/database.cpp#L2943-L2964
[hf-430]: https://github.com/pixagram-blockchain/pixacore/blob/48f75a28840c24e5a5b42ccb4f94dc8668ecb443/libraries/chain/database_hardfork.cpp#L430-L432
[hf-451]: https://github.com/pixagram-blockchain/pixacore/blob/48f75a28840c24e5a5b42ccb4f94dc8668ecb443/libraries/chain/database_hardfork.cpp#L451
[hf-494]: https://github.com/pixagram-blockchain/pixacore/blob/48f75a28840c24e5a5b42ccb4f94dc8668ecb443/libraries/chain/database_hardfork.cpp#L494-L496
[hf-525]: https://github.com/pixagram-blockchain/pixacore/blob/48f75a28840c24e5a5b42ccb4f94dc8668ecb443/libraries/chain/database_hardfork.cpp#L525-L561
[wsh-30]: https://github.com/pixagram-blockchain/pixacore/blob/48f75a28840c24e5a5b42ccb4f94dc8668ecb443/libraries/chain/include/hive/chain/witness_schedule.hpp#L30-L39
[soc-710]: https://github.com/pixagram-blockchain/pixacore/blob/48f75a28840c24e5a5b42ccb4f94dc8668ecb443/libraries/chain/hive_evaluator_social.cpp#L710-L711
[acc-193]: https://github.com/pixagram-blockchain/pixacore/blob/48f75a28840c24e5a5b42ccb4f94dc8668ecb443/libraries/chain/hive_evaluator_account.cpp#L193
[acc-578]: https://github.com/pixagram-blockchain/pixacore/blob/48f75a28840c24e5a5b42ccb4f94dc8668ecb443/libraries/chain/hive_evaluator_account.cpp#L578
[tr-266]: https://github.com/pixagram-blockchain/pixacore/blob/48f75a28840c24e5a5b42ccb4f94dc8668ecb443/libraries/chain/hive_evaluator_transfer.cpp#L266-L285
[tr-579]: https://github.com/pixagram-blockchain/pixacore/blob/48f75a28840c24e5a5b42ccb4f94dc8668ecb443/libraries/chain/hive_evaluator_transfer.cpp#L579-L580
[dhf-153]: https://github.com/pixagram-blockchain/pixacore/blob/48f75a28840c24e5a5b42ccb4f94dc8668ecb443/libraries/chain/util/dhf_processor.cpp#L153-L158
[dhf-342]: https://github.com/pixagram-blockchain/pixacore/blob/48f75a28840c24e5a5b42ccb4f94dc8668ecb443/libraries/chain/util/dhf_processor.cpp#L342
[sym-44]: https://github.com/pixagram-blockchain/pixacore/blob/48f75a28840c24e5a5b42ccb4f94dc8668ecb443/libraries/protocol/include/hive/protocol/asset_symbol.hpp#L44-L45
[init-386]: https://github.com/pixagram-blockchain/pixacore/blob/48f75a28840c24e5a5b42ccb4f94dc8668ecb443/libraries/chain/database_init.cpp#L386-L421
[init-433]: https://github.com/pixagram-blockchain/pixacore/blob/48f75a28840c24e5a5b42ccb4f94dc8668ecb443/libraries/chain/database_init.cpp#L433-L441
[ws-207]: https://github.com/pixagram-blockchain/pixacore/blob/48f75a28840c24e5a5b42ccb4f94dc8668ecb443/libraries/chain/witness_schedule.cpp#L207-L226
[ws-383]: https://github.com/pixagram-blockchain/pixacore/blob/48f75a28840c24e5a5b42ccb4f94dc8668ecb443/libraries/chain/witness_schedule.cpp#L383-L387
[db-2552]: https://github.com/pixagram-blockchain/pixacore/blob/48f75a28840c24e5a5b42ccb4f94dc8668ecb443/libraries/chain/database.cpp#L2552-L2557
[db-1732]: https://github.com/pixagram-blockchain/pixacore/blob/48f75a28840c24e5a5b42ccb4f94dc8668ecb443/libraries/chain/database.cpp#L1732-L1737
[own-15]: https://github.com/pixagram-blockchain/pixacore/blob/48f75a28840c24e5a5b42ccb4f94dc8668ecb443/libraries/chain/util/owner_update_limit_mgr.cpp#L15-L25
[cfg-401]: https://github.com/pixagram-blockchain/pixacore/blob/48f75a28840c24e5a5b42ccb4f94dc8668ecb443/libraries/protocol/include/hive/protocol/config.hpp#L401
[cfg-164]: https://github.com/pixagram-blockchain/pixacore/blob/48f75a28840c24e5a5b42ccb4f94dc8668ecb443/libraries/protocol/include/hive/protocol/config.hpp#L164
[soc-713]: https://github.com/pixagram-blockchain/pixacore/blob/48f75a28840c24e5a5b42ccb4f94dc8668ecb443/libraries/chain/hive_evaluator_social.cpp#L713-L718
[soc-663]: https://github.com/pixagram-blockchain/pixacore/blob/48f75a28840c24e5a5b42ccb4f94dc8668ecb443/libraries/chain/hive_evaluator_social.cpp#L663-L690
[hf-311]: https://github.com/pixagram-blockchain/pixacore/blob/48f75a28840c24e5a5b42ccb4f94dc8668ecb443/libraries/chain/database_hardfork.cpp#L311
[cfg-324]: https://github.com/pixagram-blockchain/pixacore/blob/48f75a28840c24e5a5b42ccb4f94dc8668ecb443/libraries/protocol/include/hive/protocol/config.hpp#L324
[init-390]: https://github.com/pixagram-blockchain/pixacore/blob/48f75a28840c24e5a5b42ccb4f94dc8668ecb443/libraries/chain/database_init.cpp#L390-L392
[pixa-130]: https://github.com/pixagram-blockchain/pixacore/tree/746118eb3b87dcca768b72fa262ad2aa63e1f177
[cfg130-260]: https://github.com/pixagram-blockchain/pixacore/blob/746118eb3b87dcca768b72fa262ad2aa63e1f177/libraries/protocol/include/hive/protocol/config.hpp#L260
[cfg130-269]: https://github.com/pixagram-blockchain/pixacore/blob/746118eb3b87dcca768b72fa262ad2aa63e1f177/libraries/protocol/include/hive/protocol/config.hpp#L269
[cfg130-282]: https://github.com/pixagram-blockchain/pixacore/blob/746118eb3b87dcca768b72fa262ad2aa63e1f177/libraries/protocol/include/hive/protocol/config.hpp#L282
[soc130-710]: https://github.com/pixagram-blockchain/pixacore/blob/746118eb3b87dcca768b72fa262ad2aa63e1f177/libraries/chain/hive_evaluator_social.cpp#L710
[db130-585]: https://github.com/pixagram-blockchain/pixacore/blob/746118eb3b87dcca768b72fa262ad2aa63e1f177/libraries/chain/database.cpp#L585-L595
[db130-998]: https://github.com/pixagram-blockchain/pixacore/blob/746118eb3b87dcca768b72fa262ad2aa63e1f177/libraries/chain/database.cpp#L998-L1019
[db130-1733]: https://github.com/pixagram-blockchain/pixacore/blob/746118eb3b87dcca768b72fa262ad2aa63e1f177/libraries/chain/database.cpp#L1733-L1737
[db130-1803]: https://github.com/pixagram-blockchain/pixacore/blob/746118eb3b87dcca768b72fa262ad2aa63e1f177/libraries/chain/database.cpp#L1803-L1828
[db130-1832]: https://github.com/pixagram-blockchain/pixacore/blob/746118eb3b87dcca768b72fa262ad2aa63e1f177/libraries/chain/database.cpp#L1832-L1839
[dhf130]: https://github.com/pixagram-blockchain/pixacore/blob/746118eb3b87dcca768b72fa262ad2aa63e1f177/libraries/chain/include/hive/chain/util/dhf_funding.hpp
[dhf130-188]: https://github.com/pixagram-blockchain/pixacore/blob/746118eb3b87dcca768b72fa262ad2aa63e1f177/libraries/chain/util/dhf_processor.cpp#L188-L208
[rc130-434]: https://github.com/pixagram-blockchain/pixacore/blob/746118eb3b87dcca768b72fa262ad2aa63e1f177/libraries/chain/rc/resource_count.cpp#L434-L449
[ws130-155]: https://github.com/pixagram-blockchain/pixacore/blob/746118eb3b87dcca768b72fa262ad2aa63e1f177/libraries/chain/witness_schedule.cpp#L155-L159
