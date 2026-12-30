# Hardfork 32

> **Status: Planned (2026-12-31).** Hardfork 32 is set for 2026-12-31 12:00 UTC. It starts then if at least 17 of the 21 scheduled witnesses run release 1.32.1, and otherwise as soon as the seventeenth does. Every node needs release 1.32.1 before it starts. Until it starts, nothing on this page is in force.

Hardfork 32 does two things in the same block. It ties conversions between PIXA and PXS to the Pixa Power an account holds, so that no one can turn a large amount into the other coin at once. And it gives the witnesses two lists: an account that 17 of them name can no longer move value out, or can no longer vote. This page says what changes, when, and [what each kind of reader has to do](#what-to-do). Keys, balances and Pixa Power are not touched.

**If you convert PXS into PIXA before the hardfork:** a conversion takes 3.5 days, and one that still waits when the hardfork starts pays no PIXA. If the hardfork starts on 2026-12-31 at 12:00 UTC, this concerns every one asked for after 2026-12-28 00:00 UTC and before that hour. Its PXS stay locked and come back when the 3.5 days are over ([below](#conversions-that-wait-at-the-hardfork)).

## At a glance

| | Until hardfork 32 | From hardfork 32 |
|---|---|---|
| PXS → PIXA | any amount | in any 7 days, at most 5% of the account's Pixa Power value |
| PIXA → PXS | any amount the debt ratio allows | in any 7 days, at most 10% of the account's Pixa Power value, and only while its own Pixa Power is worth more than the PXS it holds |
| What a PXS → PIXA conversion pays | PIXA at the median of the day it settles | the same, but never more PIXA than it was worth when requested; the PXS not needed come back |
| New PXS from author rewards and conversions stop at a debt ratio of | 20% | 15% |
| Author rewards in PXS | in full up to 20%, then none | in full up to 10%, then less in a straight line, none from 15% |
| Proposal payments of the fund | in full at any debt ratio | cut by the same share |
| Haircut | from 30% | same |
| Restricting an account | not possible | 17 witnesses can stop an account from moving value out, or from voting |
| Node release | 1.31.1 | 1.32.1 |

Every value, with its source in the code, is on [Chain Parameters](../21-reference/chain-parameters.md#from-hardfork-32).

## When it applies

1. **The time is compiled in.** Release 1.32.1 names hardfork 32 for 2026-12-31 12:00 UTC, and a witness that runs it votes for this time and for no other, so it does not start earlier ([Protocol Upgrades](protocol-upgrades.md#how-a-hardfork-activates)).
2. **The quorum is 17 of 21,** as for hardfork 31. With fewer, the hardfork waits and starts once the seventeenth witness has upgraded. Only witnesses that produced a block in the last 42 blocks are counted, and if fewer than 21 did, the quorum shrinks in proportion ([how](../11-protocol-reference/consensus-and-block-production.md#hardfork-activation)).
3. **A node left on 1.31.1 stops at the hardfork.** It does not know hardfork 32 and refuses the first block that carries it. Blocks signed by a witness on an older version are refused from then on.

Until the hardfork starts, a 1.32.1 node follows the old rules, so a node can move to it at any time before. It can also go back to 1.31.1 until then, and not after. A node that has stopped comes back with the same upgrade as any other: the new image and one replay ([Run a Node](../10-node-operators/run-a-node.md#upgrade-to-a-new-hived-version)).

Check the state yourself:

```bash
rpc() { curl -s -X POST https://api.pixagram.com -H 'Content-Type: application/json' \
  -d "{\"jsonrpc\":\"2.0\",\"method\":\"$1\",\"params\":$2,\"id\":1}"; }

rpc database_api.get_hardfork_properties '{}'   # last_hardfork: 31 before, 32 after
rpc condenser_api.get_witness_schedule '[]'     # majority_version, hardfork_required_witnesses
```

The first call also shows whether the date will be kept: `next_hardfork` is 1.32.0 while enough witnesses vote for it, and 1.31.0 as long as too few do. The hardfork itself has the version 1.32.0, the release that carries it 1.32.1.

## Conversions that wait at the hardfork

A PXS → PIXA conversion that still waits when hardfork 32 starts pays no PIXA. Its PXS do not come back at the hardfork. They stay locked until the normal date of the conversion, 3.5 days after it was asked for, and then come back whole, as PXS. The account can then ask again under the new rules.

- **Which conversions.** If the hardfork starts on 2026-12-31 at 12:00 UTC, every PXS → PIXA conversion asked for after 2026-12-28 00:00 UTC and before the hardfork. The last of these PXS come back by 2027-01-04 00:00 UTC. If the hardfork starts later, a conversion whose 3.5 days end before it is still paid in PIXA.
- **It cannot be cancelled.** Whoever needs PIXA sooner can sell PXS that are not locked on the internal market ([Wallet Basics](../08-guides/wallet-basics.md#market-conversion)).
- **If the account is on the transfer blacklist by then,** the PXS come back all the same, and are restricted like everything else it holds.
- **PIXA → PXS conversions** that wait finish as they began. Their PXS were paid at the start.

## Conversions follow Pixa Power

PXS promises no price, and converting it creates PIXA. Until hardfork 32 the chain sets no limit on how much one account converts. When holders sell, PIXA's price falls, each PXS then converts into more PIXA, and the new PIXA is sold in turn. The limits exist to slow that loop.

**The weekly power.** An account may convert, in any 7 days, PXS worth 5% of its Pixa Power, or create new PXS worth 10% of it, or a mix in which the way out of PXS counts double. An account with 10,000 Pixa Power can convert 500 PIXA worth of PXS in 7 days, or create 1,000 PIXA worth.

- **What counts as Pixa Power here** is the account's own, less what it lends out, plus what is lent to it, less the next weekly step of a power-down.
- **It comes back 7 to 8 days after it was used.** Unused power does not add up.
- **New Pixa Power counts at once.** An account that stakes the PIXA it received from PXS can convert more in the following days than one that does not.
- **Lent stake is not counted twice.** Power already used moves with the lent stake.

**The cap on new PXS.** After a PIXA → PXS conversion, the account's own Pixa Power still has to be worth more than the PXS it holds: liquid, in savings and unclaimed. Stake lent out counts as its own, stake borrowed does not.

**The ceiling on the way out.** A PXS → PIXA conversion still settles after 3.5 days at the median of that moment, but it never pays more PIXA than the same PXS were worth at the request. If PIXA fell in between, fewer PXS are needed for that amount, and the rest is returned.

**No limit on holding or receiving.** An account without Pixa Power can receive, hold and send PXS, and trade it on the [internal market](../11-protocol-reference/operations-reference.md#pxs-and-the-internal-market). It needs Pixa Power only to convert.

## New PXS end sooner

| Debt ratio | Author rewards in PXS, proposal payments | New PIXA → PXS conversions |
|---|---|---|
| under 10% | in full | open |
| 10% to 15% | reduced in a straight line: half at 12.5% | open, unless the conversion would reach 15% |
| 15% to 30% | none | refused |
| above 30% | none | refused; the [haircut](../05-pixa-supra/haircut-corridor-and-settlement.md#the-haircut) applies to conversions out of PXS |

The fund's share of issuance still arrives as PXS at any debt ratio. It lands in the treasury, which the debt ratio does not count.

On 2026-12-28 the debt ratio was about 25%. At that ratio authors are paid in PIXA and new PIXA → PXS conversions are refused before the hardfork already. From the hardfork on, proposals are not paid either while the ratio stays at 15% or more.

What authors do not receive in PXS they receive in PIXA, as before. What a proposal is not paid stays in the [Decentralized Pixa Fund](decentralized-pixa-fund.md) and is not paid later.

## The two witness lists

Each witness can publish two lists of accounts, signed with its block-signing key. The chain restricts an account while 17 of the 21 counting witnesses name it on the same list.

| | Transfer blacklist | Vote blacklist |
|---|---|---|
| **Stops** | transfers, conversions in both directions, orders on the internal market, minting, offering, buying and giving NFTs, savings deposits and withdrawals for another account, opening an escrow, staking or powering down for another account, new or larger leases of Pixa Power, creating accounts and proposals, setting beneficiaries | votes on posts, witnesses and proposals, naming a proxy, new or larger leases of Pixa Power |
| **Leaves possible** | receiving, claiming rewards, its own savings, staking and powering down for itself, cancelling its orders, offers and leases, posting, voting, changing keys, account recovery | everything else |
| **When it starts** | nothing moves at once. As long as it lasts, a PXS → PIXA conversion returns its PXS when its 3.5 days are over, instead of paying PIXA; open orders are cancelled when someone would fill them; NFT offers can't be bought; power-down routes are ignored; savings withdrawals to someone else come back; recurrent transfers fail, and end after ten failures in a row; escrows it opened can only come back to it | witness votes are removed, and the proxy is cleared; proposal votes stop counting |

**Who counts.** The 21 witnesses with the most votes that have an active signing key and votes of at least 1% of all Pixa Power, read once per round of 21 blocks. If fewer than 17 witnesses meet these conditions, no account can be restricted.

**How it ends.** At once, when a witness takes the name off its list and fewer than 17 are left. So while exactly 17 name an account, each of them alone can free it, even for the length of one transaction; with 18 it takes two. If the 21 changed instead, a witness that dropped out goes on counting for 7 days for the names it had listed, so that a listed holder cannot free itself by voting a witness out. A witness that joins the 21 during those days cannot shorten them by naming the account and taking the name off again. After the vote blacklist ends the account has to cast its witness votes again.

**Who cannot be listed:** `pixa.omnibus`, `steem.dao`, `null`, `temp` and `miners`. A witness can be listed like anyone else. It goes on producing blocks and publishing its price feed and its own lists.

**How a list is published.** On the witness's own page in the Pixagram app, which shows the two lists once the hardfork has started, with `@pixagram/dpixa` 1.10.0, or with `cli_wallet` of release 1.32.1. All of them write four new keys of `witness_set_properties` ([CLI Wallet](../10-node-operators/cli-wallet.md#the-witness-lists-from-release-1321), [Become a Witness](../10-node-operators/become-a-witness.md#your-two-lists-from-hardfork-32)). One operation changes at most 400 names on each list, and a list holds at most 5,000. Both lists start empty at the hardfork. The chain ignores a list that it gets before, without an error, and it has to be sent again.

**It can be checked by anyone.** The lists are operations on the chain. `database_api.find_account_restrictions` says whether an account is restricted and which counting witnesses name it, and `database_api.get_blacklist_witnesses` who counts now. Both need a node that runs release 1.32.1; `database_api.get_version` says which version a node runs.

### What this changes about the chain

Until hardfork 32 no rule of the chain lets anyone stop a single account. From hardfork 32, 17 witnesses together can. They can do it without a vote of the stakeholders, without giving a reason and without notice, and the restricted account has no appeal on the chain. The vote blacklist also takes away the account's vote on those same witnesses.

What limits it: 17 different witnesses have to sign, each name and each witness is public, no one can take or spend the account's funds, and the other stakeholders can vote the witnesses out ([Decentralization and Safeguards](decentralization-and-safeguards.md)).

## What to do

| You | Before 2026-12-31 12:00 UTC | From the hardfork on |
|---|---|---|
| Use Pixagram or hold PIXA and PXS | Nothing to do for your account, keys and balances. Don't ask for a PXS → PIXA conversion now: if the hardfork starts on time, it pays no PIXA. | If a conversion of yours waited, its PXS come back 3.5 days after you asked for it. You can then ask again, within the weekly limit. |
| Run a witness | Move to 1.32.1: a pull and one replay. Check that `running_version` shows 1.32.1. Keep the node running around 12:00 UTC, with the right time. Decide on your two lists ([Become a Witness](../10-node-operators/become-a-witness.md#upgrade-to-1321-for-hardfork-32)). | Publish your lists, if you name anyone. A list sent before the hardfork has no effect. If your node is still on 1.31.1, the same steps bring it back. |
| Run a consensus or seed node | Move to 1.32.1 the same way ([Run a Node](../10-node-operators/run-a-node.md#upgrade-to-a-new-hived-version)). | A node still on 1.31.1 has stopped. The same steps bring it back. |
| Run an exchange | Move your node to 1.32.1: the new image and one replay ([exchange guide](https://github.com/pixagram-blockchain/pixacore/blob/main/docker/exchange/README.md#upgrading)). Prepare your deposits: a withdrawal from savings can go back to its sender, so credit it from `fill_transfer_from_savings_operation`, and only if its `to` is your account. | If your node stopped, pause deposits and withdrawals until it follows the chain again. |
| Run an API node | Move the node, PAF and the indexer together. The social API is away for about a quarter of an hour ([Run an API Node](../10-node-operators/run-an-api-node.md#upgrade-to-1321-for-hardfork-32)). | A node still on 1.31.1 has stopped, and what it answers is old. The same steps bring it back. |
| Build an application | Read the points below and [what changes for libraries](../09-developers/sdks-and-libraries.md#for-hardfork-32), and be ready for the new virtual operations: they can appear right after the hardfork. | Show the weekly limit and the restrictions. |

**For applications**

1. **Read the free power before offering a conversion.** `database_api.find_accounts` returns `conversion_power_limit`, `conversion_power_used` and `conversion_power_returns`, all in PIXA. PXS → PIXA uses twice its value. Apply the limit only once `last_hardfork` in `database_api.get_hardfork_properties` is 32: a 1.32.1 node fills these fields before that, while the chain does not enforce them yet.
2. **Two new virtual operations.** `convert_request_returned_operation` credits PXS to an account; a ledger that ignores it ends up short. For a conversion that waited at the hardfork it comes alone, on the normal date, without `fill_convert_request_operation`. `account_restriction_changed_operation` says that a restriction started or ended.
3. **A settled conversion can use less than was asked.** In `fill_convert_request_operation`, `amount_in` is the PXS that were used, which can be less than the request.
4. **Don't hard-code 20%.** Read `pxs_start_percent`, `pxs_stop_percent` and `pxs_print_rate` from `get_dynamic_global_properties`.
5. **An operation of a restricted account can fail.** `transfer_restricted` and `vote_restricted` in `database_api.find_accounts` say so beforehand. If your app adds a beneficiary to every post, an account on the transfer blacklist cannot post with it: leave the beneficiary out for such an account.

## Known limits

- **The lists stop only the accounts they name.** Funds that left before the listing are elsewhere, and accounts that received them are not restricted by themselves.
- **The debt ratio reacts late.** It is measured at the median of 3.5 days, which follows a sudden fall after almost two days.
- **A fall of more than half within 3.5 days** exceeds the double collateral of a PIXA → PXS conversion, as before. From hardfork 32 the weekly power limits how many can be open.
- **The internal market has no weekly limit.** Whoever needs PIXA for a larger amount of PXS sells it there, at the price others offer.

## Inherited → changed

| | Steem / Hive | Pixa from hardfork 32 |
|---|---|---|
| Limit on conversions per account | none | a weekly share of the account's Pixa Power |
| Author rewards in the debt token | Hive, since hardfork 26: a step at 20% | in full up to 10%, then less, none from 15% |
| Proposal payments | paid in full at any debt ratio | cut with the debt ratio |
| Restricting an account | not in the protocol. In 2020 Steem's witnesses did it with changed node software ([the 2020 split](../01-start-here/from-steem-to-hive-to-pixa.md#the-2020-split)) | in the protocol, by 17 of 21 witnesses, visible on the chain |

## Sources

- **Code**, at commit [`ac13debb`](https://github.com/pixagram-blockchain/pixacore/tree/ac13debb) of `pixagram-blockchain/pixacore`: [`libraries/protocol/hardfork.d/1_32.hf`](https://github.com/pixagram-blockchain/pixacore/blob/ac13debb/libraries/protocol/hardfork.d/1_32.hf) for the hardfork and its time, [`config.hpp`](https://github.com/pixagram-blockchain/pixacore/blob/ac13debb/libraries/protocol/include/hive/protocol/config.hpp) for the constants (`PIXA_HF32_*`).
