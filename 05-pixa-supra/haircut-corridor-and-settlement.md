# Haircut, Corridor and Settlement

> **Status: Live.** PXS promises no price. The haircut starts above a debt ratio of 30%, as on Hive. Since hardfork 32 (block 3,388,634, 2026-12-31 12:00 UTC) PXS printing shrinks from 10% and stops at 15%, and conversions have weekly limits ([below](#from-hardfork-32)); before it, printing stopped at 20%. The corridor of about 3× to 10× in the PXS design notes is not in the code. Neither limit was near on 2026-10-06, at block 917,250, when the collateral ratio was about 804×, nor on 2026-11-03, at block 1,723,044, when it was about 155×; both were measured at a median that rested on a placeholder price. On 2026-12-28, at block 3,319,774 and a median read from the markets, it was about 3×, a debt ratio of about 25%: printing was stopped, and the haircut did not apply. On 2026-12-30, at block 3,359,816, it was about 2.2×, a debt ratio of about 31%, and the haircut applied.

PXS promises no price. What the protocol has instead is a procedure: how a PXS converts into PIXA, and how much less it delivers when the PXS outside the treasury grows large against all PIXA. That reduction is the haircut. This page sets out the procedure in both directions, derives the haircut from the code, compares the design's corridor with the chain's thresholds, and shows how far the network stands from each.

## From hardfork 32

Hardfork 32 has been active since block 3,388,634 (2026-12-31 12:00 UTC) and changed four rules on this page ([Hardfork 32](../07-governance/hardfork-32.md)). The sections below also give the earlier rules.

- **PXS → PIXA has a weekly limit and a ceiling.** In any 7 days an account converts PXS worth at most 5% of its Pixa Power. The conversion still settles at the median 3.5 days later, but it never pays more PIXA than the PXS were worth when it was asked for. PXS that are not needed for that amount come back.
- **PIXA → PXS has a weekly limit and a cover.** In any 7 days an account creates PXS worth at most 10% of its Pixa Power, and its own Pixa Power has to stay worth more than the PXS it holds. The chain refuses the conversion at a debt ratio of 15%, or if it would reach 15%.
- **Printing shrinks instead of switching off.** Up to a debt ratio of 10% (*R* = 9) the print rate is 100%. From there it falls in a straight line, (15% − *d*) ÷ 5%, and is zero from 15% (*R* = 5.67).
- **Proposal pay follows the print rate.** It is cut by the same share, and what is not paid stays in the fund.

A PXS → PIXA conversion that was waiting at the hardfork pays no PIXA. Its PXS stay locked until its 3.5 days are over, and then come back whole, the last of them by 2027-01-04 00:00 UTC ([Hardfork 32](../07-governance/hardfork-32.md#conversions-that-wait-at-the-hardfork)).

The haircut and its threshold stay as they are.

| Debt ratio *d* | Collateral ratio *R* | Print rate, proposal pay | New PIXA → PXS conversions | Haircut factor |
|---|---|---|---|---|
| under 10% | above 9 | 100% | open | 1 |
| 12.5% | 7 | 50% | open below 15% | 1 |
| 15% to 30% | 5.67 to 2.33 | 0 | refused | 1 |
| above 30% | below 2.33 | 0 | refused | 3*R* ÷ 7 |

## Three numbers decide everything

| Symbol | What it is | On 2026-10-06 | On 2026-11-03 |
|---|---|---|---|
| *P* | All PIXA, liquid and staked, including the reward fund | 100,675,253.214 PIXA | 100,931,814.101 PIXA |
| *S* | PXS outside the treasury | 2,414.312 PXS | 12,771.174 PXS |
| *m* | The median feed, in PIXA per PXS | 51.833 | 51.000 |

*P* is `current_supply` in `condenser_api.get_dynamic_global_properties`. *S* is `current_pxs_supply` in the same call, less the `pxs_balance` of `pixa.omnibus` from `condenser_api.get_accounts`. *m* is `market_median_history` in `condenser_api.get_feed_history`, the median before any haircut.

Two ratios follow from them:

- **Collateral ratio** *R* = *P* ÷ (*S* × *m*): the value of all PIXA divided by the value of the PXS outside the treasury, both at the median feed. About **804** on 2026-10-06 and **155** on 2026-11-03.
- **Debt ratio** *d* = 1 ÷ (1 + *R*): the PXS outside the treasury as a share of the combined value. **0.124%** on 2026-10-06 and **0.641%** on 2026-11-03.

The treasury's PXS counts in neither ratio. The chain leaves it out of the debt ratio ([database.cpp:2918-2941][db-calc]) and out of the haircut ([2502-2505][db-2502]). The thresholds themselves are on [Chain Parameters](../21-reference/chain-parameters.md#pixa-supra-pxs-and-the-price-feed).

## Converting PXS into PIXA

`convert` takes the PXS from your balance at once. 3.5 days later, the chain burns it and pays you PIXA at the median feed in force at that moment, which already includes any haircut. There is no fee ([database_conversion.cpp:49-71][conv-49]).

- **The rate is fixed at the end, not at the start.** No one knows it when the request is made. From hardfork 32 the most it can pay is known, and only that. This is deliberate: a converter cannot use news that the median has not absorbed yet. Steem's 2016 whitepaper gave the same reason for its one-week delay ([From SBD to PXS](from-sbd-to-pxs.md#sbd-as-designed-in-2016)).
- **The ceiling and the weekly limit,** from hardfork 32. The conversion never pays more PIXA than the PXS were worth at the request, and PXS not needed for that amount come back. In any 7 days an account converts PXS worth at most 5% of its Pixa Power.
- **A real conversion,** under the rules from before hardfork 32. On 2026-09-30 at 15:53:03 UTC (block 752,436), an account asked to convert 31.334 PXS. The request settled on 2026-10-04 at 03:53:00 UTC (block 853,232) for 1,624.135 PIXA, which is 31.334 × 51.833.

## Converting PIXA into PXS

`collateralized_convert` works in two steps ([hive_evaluator_transfer.cpp:539-586][tr-539], [database_conversion.cpp:76-120][conv-76]):

1. **At once.** You lock an amount of PIXA as collateral. The chain converts half of it into PXS at whichever of the last 84 hourly samples gives the fewest PXS, less a 5% fee, and pays you the PXS immediately.
2. **3.5 days later.** The chain works out what your PXS cost at the market median then, plus the 5% fee. It burns that much PIXA and returns the rest of the collateral. The market median is the median without any haircut.

Until hardfork 32 the chain refused the conversion while printing was stopped, or if the new PXS would have taken the debt ratio past 20% ([hive_evaluator_transfer.cpp:551][tr-551], [579-580][tr-579]). Since hardfork 32 it refuses it from a debt ratio of 15%, or if the new PXS would take the ratio to 15%. It now also refuses what exceeds the account's weekly limit, 10% of its Pixa Power, or would leave the account with PXS worth as much as its own Pixa Power or more.

If the market median at settlement is more than twice the sample used at the start, meaning PIXA has lost more than half its value against a Big Mac, the collateral no longer covers the cost: the chain keeps all of it and records a warning ([database_conversion.cpp:95-102][conv-95]).

**A real conversion,** under the rules from before hardfork 32. On 2026-09-24 at 10:10:18 UTC (block 572,803), an account locked 230,769.130 PIXA and received 2,120.079 PXS at once: half the collateral, 115,384.565 PIXA, at 51.833 × 1.05 = 54.42465 PIXA per PXS. On 2026-09-27 at 22:10:15 UTC (block 673,588) the conversion settled. The chain burned 115,384.557 PIXA and returned 115,384.573.

## When printing stops

**Until hardfork 32 it was a step.** While the debt ratio was under 20%, the chain printed PXS: authors received the PXS half of their rewards in PXS ([Posting and Rewards](../02-social-layer/posting-and-rewards.md#who-receives-what)). At 20% or above, *R* = 4 or less, it stopped. That half was then paid in PIXA, and new PIXA → PXS conversions were refused ([database.cpp:2943-2964][db-2943], [965-1009][db-965]). Hive's hardfork 26 placed the start and the end of the reduction both at 20%, so the print rate was either 100% or 0.

**Since hardfork 32 it is a slope.** Up to a debt ratio of 10% the chain prints PXS in full. Between 10% and 15% it prints less, and the part of that half not paid in PXS is paid in PIXA. From 15% it prints none: the whole half is paid in PIXA, and new PIXA → PXS conversions are refused. The print rate between the two is (15% − *d*) ÷ 5%, so half at 12.5%. In collateral terms, printing shrinks when *R* falls below 9 and stops at 5.67.

Two rules concern the fund:

- **The fund's share keeps arriving.** Each block's share for the [Decentralized Pixa Fund](../07-governance/decentralized-pixa-fund.md) is converted into PXS whatever the print rate ([database.cpp:1783-1787][db-1783]). It lands in the treasury, outside both ratios.
- **The fund kept paying until hardfork 32.** Approved proposals were paid in PXS from the treasury whatever the print rate ([dhf_processor.cpp:161-212][dhf-161]). Once paid out, that PXS counts in both ratios, so the PXS outside the treasury could keep growing while printing was stopped. Since hardfork 32 their pay is cut by the print rate, so from a debt ratio of 15% no PXS leaves the treasury this way.

## The haircut

Every hour, after taking the new median, the chain asks whether the PXS outside the treasury would be worth more than 30% of the combined value at that median. If so, it replaces the median with the price at which that PXS is worth exactly 30% ([database.cpp:2480-2529][db-2480]):

```text
corrected price = 70 × S  PXS  per  30 × P  PIXA
```

One PXS then converts into 3*P* ÷ 7*S* PIXA, which is less than *m*. As a share of what the feed names:

```text
haircut factor = min( 1 , 3R ÷ 7 )
```

- **It is 1 while *R* is at least 7/3, about 2.33.** Below that it falls in a straight line toward zero: 0.86 at *R* = 2, 0.43 at *R* = 1.
- **It applies at settlement.** A `convert` requested before the haircut and settling while it is in force gets the corrected rate.
- **It applies wherever the chain uses the median:** `convert`, the fund's share of issuance, PIXA sent to the treasury, and the chain's own valuation of PXS. Only the second step of a PIXA → PXS conversion uses the market median without it.
- **It is not permanent.** The chain recomputes it every hour from the market median. When *R* rises above 7/3 again, the next sample removes it.

**What it limits.** At the corrected price, all PXS outside the treasury is worth exactly 3/7 of all PIXA, or 30% of the combined value. Conversions settling at that price can create at most 3*P* ÷ 7 PIXA. Each hour the chain recomputes the correction from the new *P* and *S*, and as conversions burn PXS and add PIXA it relaxes. The haircut therefore slows dilution and reduces its total, without ending it. The code states its purpose: to stop someone holding a large amount of the debt token from using "sharp decline in HIVE price" to convert into the liquid token "and take over the blockchain" ([database.cpp:2482-2486][db-2483]).

## Corridor and thresholds: design and chain

The PXS design notes describe three regimes of the collateral ratio, and a haircut that falls "linearly toward zero" below the lower edge. The chain enforces other numbers:

| Collateral ratio *R* | Design notes, June 2026 | Chain: PXS printing until hardfork 32 | Chain: PXS printing from hardfork 32 | Chain: haircut factor |
|---|---|---|---|---|
| 10 and above | "Deep capacity"; the corridor itself "becomes amendable by consensus" | on | in full | 1 |
| 5.67 to 10 | "Viable corridor", target 5 to 7 | on | in full down to 9, then less | 1 |
| 4 to 5.67 | "Viable corridor", target 5 to 7 | on above 4 | off | 1 |
| 3 to 4 | "Viable corridor" | off | off | 1 |
| 7/3 to 3 | "Stressed": the haircut is below 1 | off | off | 1 |
| below 7/3 | "Stressed" | off | off | 3*R* ÷ 7 |

Four differences matter:

- **The lower edge.** The design's haircut starts below 3. The chain's starts below 7/3, about 2.33.
- **The print stop.** Until hardfork 32 the chain stopped paying authors in PXS and refused new conversions into PXS at 4, inside what the design calls the viable corridor. Since hardfork 32 it pays authors less in PXS below 9, and at 5.67 it does both, inside the design's target of 5 to 7. The design notes do not mention it.
- **The upper edge.** The chain has none. Every threshold is a constant compiled into hived, which changes only by a hardfork, at any ratio ([Protocol Upgrades](../07-governance/protocol-upgrades.md)).
- **Thirty per cent of what.** The design says "the Supra's weight" must never exceed "~30% of the Atlas's strength", and calls this "exactly equivalent" to a ratio of 3. Thirty per cent of the Atlas is *R* = 3.33. The chain's 30% is a share of the combined value, *R* = 2.33.

The notes present the corridor as a change to Hive's machinery: "the fixed debt cap becoming a continuous haircut over a corridor". In the code, Hive's cap already is this haircut, continuous below its threshold. Pixa runs it unchanged, before and after hardfork 32 ([From SBD to PXS](from-sbd-to-pxs.md#what-pixa-kept-and-changed)).

## Where the network stands

On 2026-10-06, *R* was about 804 and the debt ratio 0.124%. On 2026-11-03, with five times as much PXS outside the treasury, *R* was about 155 and the debt ratio 0.641%. Both times printing was on and no haircut applied. On 2026-12-30 at 10:01 UTC, with 30,283.078 PXS outside the treasury and a median of 1,736.465 PIXA per PXS read from the markets, *R* was about 2.2 and the debt ratio about 31%: printing was off, and the haircut applied. Two facts qualify the two earlier distances.

**Both were measured at a placeholder.** *R* moves in proportion to PIXA's value counted in Big Macs. On 2026-10-06 that value came from an agreed placeholder, not a market. On 2026-11-03 most witnesses read PIXA's market, but the median still rested on the placeholder that seven of them then published ([Oracle and Price Feed](oracle-and-price-feed.md#what-it-reads-today)). With the supplies of 2026-11-03, printing would stop if PIXA were worth about 39 times less, in Big Macs, than that median assumed, or about 27 times less under the limits of hardfork 32. The haircut would start at about 66 times less.

**Most PXS sits in the treasury.** `pixa.omnibus` held 249,266.219 PXS on 2026-10-06, 99.04% of all PXS, and 248,363.319 PXS on 2026-11-03, 95.11%. None of it counts in the ratios. PXS paid to proposals does count while its recipients hold it. If all of the treasury's PXS were outside it, *R* would be about 7.6 at the median of 2026-11-03: printing would stop at about 1.9 times less value in Big Macs, and the haircut would start at about 3.2 times less. Under the limits of hardfork 32, printing would already be reduced at that ratio, and would stop at about 1.3 times less. The fund pays at most 1% of its balance a day, only to proposals that stakeholders approve, and from hardfork 32 nothing from a debt ratio of 15% ([Decentralized Pixa Fund](../07-governance/decentralized-pixa-fund.md#how-it-pays)).

## How to tell whether the haircut applies

```bash
curl -s -X POST https://api.pixagram.com -H 'Content-Type: application/json' \
  -d '{"jsonrpc":"2.0","method":"condenser_api.get_feed_history","params":[],"id":1}'
```

- **The two medians.** The haircut is in force when `current_median_history` differs from `market_median_history`. The second is never corrected. Both were 51.833 PIXA per PXS on 2026-10-06, and both 51.000 on 2026-11-03. On 2026-12-30 at 10:01 UTC they differed, 1,638.753 against 1,736.465, so the haircut applied. The corrected median comes as a fraction: divide its `quote` by its `base`.
- **The warning.** Each hour the correction applies, the chain records a `system_warning` virtual operation. Its text uses Hive's names: "HIVE price corrected upward due to 30% HBD cutoff rule, from … to …" ([database.cpp:2517-2524][db-2517]).
- **Printing.** `pxs_print_rate` in `condenser_api.get_dynamic_global_properties` is 10000 while the chain prints in full and 0 while printing is stopped. From hardfork 32 it can be any value between them.

## What the haircut does not do

- **It does not set a market price.** On the chain's own order book for PIXA against PXS, where trades began on 2026-11-19, the orders set it ([the internal market](../11-protocol-reference/operations-reference.md#pxs-and-the-internal-market)). On Steem in 2019, SBD traded below even its reduced conversion value ([From SBD to PXS](from-sbd-to-pxs.md#sbd-in-practice)).
- **It does not protect PXS holders.** It protects PIXA holders against dilution by lowering what each PXS delivers.
- **It does not act on transfers or trades.** It changes what conversions at the median deliver, the fund's included, and the chain's own valuation of PXS.
- **It is not a reserve.** No assets are set aside, and nothing is bought or sold.

## Inherited → changed

| | Steem / Hive | Pixa |
|---|---|---|
| Printing limits | Steem, hardfork 14 (2016): reduced between debt ratios of 2% and 5%; hardfork 20 (2018): between 9% and 10%; Hive, hardfork 26 (2022): a step at 20% | Hive's hardfork 26 values; from hardfork 32, reduced between 10% and 15% |
| Limit on conversions per account | none | none until hardfork 32; from then on, a weekly share of the account's Pixa Power |
| Haircut threshold | Steem, hardfork 14: 10%; Hive, hardfork 26: 30% | 30% |
| Treasury in the ratios | Hive: left out of printing since hardfork 24 and of the haircut since hardfork 25 | left out of both since genesis |
| Conversion from the liquid token | none on Steem; collateralized on Hive since hardfork 25 (2021) | collateralized, since genesis |
| What the feed refers to | one US dollar | one Big Mac |

## Sources

- **Code**, at commit [`48f75a2`][pixa-commit]:
  - the median and the haircut: [database.cpp:2418-2533][db-2418]
  - the debt ratio and the print rate: [database.cpp:2918-2964][db-2918]
  - printing in rewards: [database.cpp:965-1009][db-965]
  - conversions: [database_conversion.cpp:34-134][conv-34]; [hive_evaluator_transfer.cpp:523-586][tr-523]
  - the fee arithmetic: [asset.cpp:371-417][asset-371]
  - the constants: [config.hpp:199-202][cfg-199] and [365-372][cfg-365]
- **Code of hardfork 32,** at commit [`ac13deb`](https://github.com/pixagram-blockchain/pixacore/tree/ac13debb) of `pixacore`'s main branch: the limits, the slope and proposal pay ([Hardfork 32](../07-governance/hardfork-32.md#sources)).
- **Live values,** read in one batch request at block 917,250 on 2026-10-06 09:14 UTC, and in another at block 1,723,044 on 2026-11-03 08:59 UTC: `condenser_api.get_dynamic_global_properties`, `condenser_api.get_feed_history`, `condenser_api.get_accounts` for `pixa.omnibus`, `database_api.list_hbd_conversion_requests`. The first trade on the order book: `market_history_api.get_trade_history`, read on 2026-12-28.
- **Conversions:** `condenser_api.get_ops_in_block` for blocks 572,803, 673,588, 752,436 and 853,232.
- **Hardfork dates** for Steem and Hive: the `hardfork_operation` virtual operation in each activation block ([From SBD to PXS](from-sbd-to-pxs.md#sources)).
- **PXS design notes** (Pixagram, June 2026), §4.3, §4.4 and §4.6.

[pixa-commit]: https://github.com/pixagram-blockchain/pixacore/tree/48f75a28840c24e5a5b42ccb4f94dc8668ecb443
[db-2418]: https://github.com/pixagram-blockchain/pixacore/blob/48f75a28840c24e5a5b42ccb4f94dc8668ecb443/libraries/chain/database.cpp#L2418-L2533
[db-2480]: https://github.com/pixagram-blockchain/pixacore/blob/48f75a28840c24e5a5b42ccb4f94dc8668ecb443/libraries/chain/database.cpp#L2480-L2529
[db-2483]: https://github.com/pixagram-blockchain/pixacore/blob/48f75a28840c24e5a5b42ccb4f94dc8668ecb443/libraries/chain/database.cpp#L2482-L2486
[db-2502]: https://github.com/pixagram-blockchain/pixacore/blob/48f75a28840c24e5a5b42ccb4f94dc8668ecb443/libraries/chain/database.cpp#L2502-L2505
[db-2517]: https://github.com/pixagram-blockchain/pixacore/blob/48f75a28840c24e5a5b42ccb4f94dc8668ecb443/libraries/chain/database.cpp#L2517-L2524
[db-2918]: https://github.com/pixagram-blockchain/pixacore/blob/48f75a28840c24e5a5b42ccb4f94dc8668ecb443/libraries/chain/database.cpp#L2918-L2964
[db-calc]: https://github.com/pixagram-blockchain/pixacore/blob/48f75a28840c24e5a5b42ccb4f94dc8668ecb443/libraries/chain/database.cpp#L2918-L2941
[db-2943]: https://github.com/pixagram-blockchain/pixacore/blob/48f75a28840c24e5a5b42ccb4f94dc8668ecb443/libraries/chain/database.cpp#L2943-L2964
[db-965]: https://github.com/pixagram-blockchain/pixacore/blob/48f75a28840c24e5a5b42ccb4f94dc8668ecb443/libraries/chain/database.cpp#L965-L1009
[db-1783]: https://github.com/pixagram-blockchain/pixacore/blob/48f75a28840c24e5a5b42ccb4f94dc8668ecb443/libraries/chain/database.cpp#L1783-L1787
[conv-34]: https://github.com/pixagram-blockchain/pixacore/blob/48f75a28840c24e5a5b42ccb4f94dc8668ecb443/libraries/chain/database_conversion.cpp#L34-L134
[conv-49]: https://github.com/pixagram-blockchain/pixacore/blob/48f75a28840c24e5a5b42ccb4f94dc8668ecb443/libraries/chain/database_conversion.cpp#L49-L71
[conv-76]: https://github.com/pixagram-blockchain/pixacore/blob/48f75a28840c24e5a5b42ccb4f94dc8668ecb443/libraries/chain/database_conversion.cpp#L76-L120
[conv-95]: https://github.com/pixagram-blockchain/pixacore/blob/48f75a28840c24e5a5b42ccb4f94dc8668ecb443/libraries/chain/database_conversion.cpp#L95-L102
[tr-523]: https://github.com/pixagram-blockchain/pixacore/blob/48f75a28840c24e5a5b42ccb4f94dc8668ecb443/libraries/chain/hive_evaluator_transfer.cpp#L523-L586
[tr-539]: https://github.com/pixagram-blockchain/pixacore/blob/48f75a28840c24e5a5b42ccb4f94dc8668ecb443/libraries/chain/hive_evaluator_transfer.cpp#L539-L586
[tr-551]: https://github.com/pixagram-blockchain/pixacore/blob/48f75a28840c24e5a5b42ccb4f94dc8668ecb443/libraries/chain/hive_evaluator_transfer.cpp#L551
[tr-579]: https://github.com/pixagram-blockchain/pixacore/blob/48f75a28840c24e5a5b42ccb4f94dc8668ecb443/libraries/chain/hive_evaluator_transfer.cpp#L579-L580
[asset-371]: https://github.com/pixagram-blockchain/pixacore/blob/48f75a28840c24e5a5b42ccb4f94dc8668ecb443/libraries/protocol/asset.cpp#L371-L417
[dhf-161]: https://github.com/pixagram-blockchain/pixacore/blob/48f75a28840c24e5a5b42ccb4f94dc8668ecb443/libraries/chain/util/dhf_processor.cpp#L161-L212
[cfg-199]: https://github.com/pixagram-blockchain/pixacore/blob/48f75a28840c24e5a5b42ccb4f94dc8668ecb443/libraries/protocol/include/hive/protocol/config.hpp#L199-L202
[cfg-365]: https://github.com/pixagram-blockchain/pixacore/blob/48f75a28840c24e5a5b42ccb4f94dc8668ecb443/libraries/protocol/include/hive/protocol/config.hpp#L365-L372
