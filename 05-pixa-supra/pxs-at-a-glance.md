# PXS at a Glance

> **Status: Live.** PXS promises no price. It runs on the rules Hive applies to HBD, with interest fixed at zero and a price feed that refers to one Big Mac. Since hardfork 32 (block 3,388,634, 2026-12-31 12:00 UTC) conversions have weekly limits, and new PXS from author rewards and conversions stop at a debt ratio of 15% instead of 20% ([below](#from-hardfork-32)). The witnesses' feeds can read PIXA's market since 2026-10-16, and by 2026-12-16 the median followed them. On 2026-12-30 PXS printing was off and the haircut was in force ([where PXS stands](#where-pxs-stands)). Figures read at block 917,250 on 2026-10-06 and at block 1,723,044 on 2026-11-03.

This page is the short version of the Pixa Supra pages: what PXS does not promise, what it is, what you can do with it, and where it stands today. The pages it links to go into each part.

## What PXS does not promise

- **No price.** Nothing defends a PXS price, and no one has to buy PXS back at any value.
- **No claim.** A PXS balance is not a claim on any person, company or fund, for any amount.
- **No reserve.** No managed pool of assets stands behind PXS. The fund that holds most PXS holds PXS itself, not assets behind it.
- **No interest.** The chain fixes the interest rate on PXS at zero, in savings too.

What a PXS can do is convert. The protocol turns it into PIXA after 3.5 days, at the median of the witnesses' price feeds, reduced by a haircut when the PXS outside the treasury grows large against all PIXA. The haircut can fall toward zero ([Haircut, Corridor and Settlement](haircut-corridor-and-settlement.md)).

## What PXS is

In one phrase, PXS is a *Big Mac referenced supracoin* ([Glossary](../21-reference/glossary.md#supracoin)):

- **Big Mac referenced.** Each witness publishes how many PIXA one Big Mac costs, and the chain takes the median. That figure is the reference: the direction PXS is oriented toward, not a value it promises ([Oracle and Price Feed](oracle-and-price-feed.md)).
- **Supracoin.** The PXS design notes' name for a unit that orients toward purchasing power without a peg, a claim at par or an issuer ([Supracoin vs Stablecoin](supracoin-vs-stablecoin.md)). <!-- retired-ok -->
- **Settled in PIXA.** Conversion is the only settlement the protocol offers. A converted PXS becomes newly created PIXA, so what it is worth rests on PIXA, the base the design calls the Atlas ([The Four Components](the-four-components.md)).

On chain, PXS runs on the rules Hive applies to HBD. Pixa changed some of them: interest is fixed at zero, a price sample needs fewer feeds while fewer witnesses run, and from hardfork 32 conversions have weekly limits and new PXS end at a lower debt ratio. It also seeded the treasury with PXS at genesis. The Big Mac reference lives in the witnesses' feed software, not in the chain's code ([From SBD to PXS](from-sbd-to-pxs.md#what-pixa-kept-and-changed)).

## How PXS enters and leaves

```mermaid
flowchart TB
    R["Author rewards:<br/>the PXS half, up to the print rate"] --> OUT
    PIXA["PIXA"] -->|"collateralized convert:<br/>at once, 5% fee"| OUT["PXS outside the treasury"]
    OUT -->|"convert: after 3.5 days,<br/>median feed, less any haircut"| PIXA
    T["Treasury, pixa.omnibus"] -->|"pay to approved proposals"| OUT
    OUT -->|"proposal fees"| T
    I["The fund's share of issuance"] --> T
    PIXA -->|"sent to the treasury"| T
```

| To | Operation | What happens |
|---|---|---|
| Turn PXS into PIXA | `convert` | 3.5 days later, the chain burns the PXS and pays PIXA at the median feed then in force, less any haircut. It never pays more PIXA than the PXS were worth at the request, and in any 7 days an account converts PXS worth at most 5% of its Pixa Power. No fee. |
| Turn PIXA into PXS | `collateralized_convert` | You lock twice the value in PIXA and receive the PXS at once, less a 5% fee. After 3.5 days the chain burns the PIXA the PXS cost and returns the rest. Refused from a debt ratio of 15%, above 10% of your Pixa Power in any 7 days, and if your own Pixa Power would no longer be worth more than the PXS you hold. |
| Send it | `transfer`, `recurrent_transfer` | As with PIXA. |
| Keep it in savings | `transfer_to_savings` | No interest. Withdrawals take 3 days. |
| Pay a proposal fee | `create_proposal` | 10 PXS, plus 1 PXS for each day beyond 60; paid into the fund ([Decentralized Pixa Fund](../07-governance/decentralized-pixa-fund.md#proposing)). |
| Trade it | `limit_order_create` | With another account, on the chain's own order book for PIXA against PXS, at the price of the orders and with no fee. The first trade was on 2026-11-19; the app's wallet has traded there since 2026-12-28 ([Wallet Basics](../08-guides/wallet-basics.md#market-conversion)). |

The values, with their sources in the code, are on [Chain Parameters](../21-reference/chain-parameters.md#pixa-supra-pxs-and-the-price-feed).

### From hardfork 32

Hardfork 32 has been active since block 3,388,634 (2026-12-31 12:00 UTC). Before it, conversions had no limit per account. Since then:

- **Converting needs Pixa Power.** In any 7 days an account can turn PXS worth 5% of its Pixa Power into PIXA, or create PXS worth 10% of it. Receiving, holding, sending and trading PXS need none.
- **`convert` never pays more PIXA than the PXS were worth when it was asked for.** PXS that are not needed for that amount come back.
- **`collateralized_convert`** also needs the account's own Pixa Power to stay worth more than the PXS it holds, and is refused at a debt ratio of 15%.
- **New PXS for authors, and proposal pay,** shrink from a debt ratio of 10% and end at 15%.
- **A `convert` that is still waiting at the hardfork pays no PIXA.** Its PXS stay locked until its 3.5 days are over, and then come back whole. If the hardfork starts on time, this concerns every `convert` asked for after 2026-12-28 00:00 UTC, so don't ask for one before the hardfork.

[Hardfork 32](../07-governance/hardfork-32.md) has the rules in full.

## Where PXS stands

On 2026-12-30 at 10:01 UTC (block 3,359,816) there were 270,461.987 PXS, 30,283.078 of them outside the treasury. The median feed was 1,736.465 PIXA per PXS, the collateral ratio about 2.2 and the debt ratio about 31%. PXS printing was off, so author rewards came without PXS and new PIXA → PXS conversions were refused. The haircut was in force: conversions used 1,638.753 PIXA per PXS. The two earlier readings:

| | 2026-10-06 | 2026-11-03 |
|---|---|---|
| PXS in existence | 251,680.531 PXS | 261,134.493 PXS |
| held by the treasury, `pixa.omnibus` | 249,266.219 PXS, 99.04% | 248,363.319 PXS, 95.11% |
| outside the treasury | 2,414.312 PXS: 1,367.458 in the balances of 23 accounts, and 1,046.854 in four conversions waiting to settle | 12,771.174 PXS, of which 24.143 in 11 conversions waiting to settle |
| Median feed | 51.833 PIXA per PXS, a placeholder | 51.000 PIXA per PXS, resting on placeholder values ([why](oracle-and-price-feed.md#what-it-reads-today)) |
| Collateral ratio | about 804 | about 155 ([how it is computed](haircut-corridor-and-settlement.md#three-numbers-decide-everything)) |
| Debt ratio | 0.124% | 0.641% |
| PXS printing | on: `pxs_print_rate` is 10000 | on |
| Haircut | not in force: the current and market medians are equal | not in force |
| Market on chain, PIXA against PXS | no orders and no trades | no orders and no trades |

Read with `condenser_api.get_dynamic_global_properties` (`current_pxs_supply`, `pxs_print_rate`), `condenser_api.get_accounts`, `database_api.list_accounts` (2026-10-06 only), `database_api.list_hbd_conversion_requests`, `condenser_api.get_feed_history`, `condenser_api.get_order_book` and `condenser_api.get_ticker`.

Two facts shape these numbers:

- **The median has left the placeholder.** On 2026-10-06 every witness divided the US price of a Big Mac, 6.22 USD, by 0.12 USD, an agreed placeholder for one PIXA. On 2026-11-03 seven of the 21 scheduled witnesses still published placeholder values, in the middle of the feeds. By 2026-12-16 the median rested on feeds that read a market. On 2026-12-30, at block 3,359,816, it was 1,736.465 PIXA per PXS, and the current feeds ran from 3,907.878 to 13,353.205 ([why](oracle-and-price-feed.md#what-it-reads-today)).
- **The treasury holds most PXS.** Its PXS counts in neither ratio. Paid out to proposals and held, it would: if all of it left the treasury, the collateral ratio would be about 7.6 at the median of 2026-11-03 ([where the network stands](haircut-corridor-and-settlement.md#where-the-network-stands)).

## Where the design and the chain differ

| | PXS design notes (June 2026) | The chain, 2026-11-03 |
|---|---|---|
| Witnesses | 21 elected | up to 21 elected, 1 required; 21 scheduled |
| Reference | a basket of goods, "a Big Mac, a coffee" | one Big Mac, defined in the feed software, not in consensus |
| Inputs | "no external or commercial feed enters the loop" | the feed software reads a file of Big Mac prices kept in its repository, an exchange's order book, a pool on Hive Engine and exchange-rate services |
| Market reading | witnesses report real prices | 14 of 21 witnesses read PIXA's market; the median still rested on the placeholder the other seven published, and left it by 2026-12-16 |
| Haircut starts | below a collateral ratio of 3 | below 7/3, about 2.33 |
| Printing stops | not described | at a collateral ratio of 4; from hardfork 32, reduced below 9 and stopped at 5.67 |
| Upper threshold | at 10, the corridor "becomes amendable by consensus" | none; every threshold changes only by hardfork |
| Origin of the thresholds | a "mutation" of Hive's debt cap | Hive's debt limits; hardfork 32 changes those of printing |

## Where to go next

- [Supracoin vs Stablecoin](supracoin-vs-stablecoin.md): what the category means, and what it does not. <!-- retired-ok -->
- [The Four Components](the-four-components.md): the Oracle, the Atlas, the Supra and the Macro, and where each sits on chain.
- [Oracle and Price Feed](oracle-and-price-feed.md): how the witnesses' feeds become the median.
- [Haircut, Corridor and Settlement](haircut-corridor-and-settlement.md): the conversion rules, the thresholds and their arithmetic.
- [From SBD to PXS](from-sbd-to-pxs.md): what ten years of SBD and HBD show.
- The design's vocabulary: [Viable System Model](../06-economic-cybernetics/viable-system-model.md), [Variety and Regulation](../06-economic-cybernetics/variety-and-regulation.md), [Resilience and Cascades](../06-economic-cybernetics/resilience-and-cascades.md).

## Inherited → changed

| | Steem / Hive | Pixa |
|---|---|---|
| Second unit | SBD / HBD | PXS |
| What its feed refers to | one US dollar | one Big Mac |
| Interest | set by witnesses; on Hive, savings only | none, fixed by consensus |
| Conversion into the liquid token | 3.5 days at the median, less the haircut | same; from hardfork 32 with a weekly limit and a ceiling |
| Conversion from the liquid token | Steem: none; Hive: collateralized, since hardfork 25 | collateralized, since genesis; from hardfork 32 with a weekly limit |
| Debt limits | Hive: printing stops at 20%, haircut above 30% | same; from hardfork 32 printing shrinks from 10% and stops at 15% |
| Feeds needed for a price sample | 7 | a quorum of the scheduled witnesses |
| Treasury at launch | Hive: Steem's treasury balance and 328 excluded accounts | 245,098.039 PXS, seeded at genesis |

## Sources

- **Rules and code references:** [Chain Parameters](../21-reference/chain-parameters.md#pixa-supra-pxs-and-the-price-feed) and [Haircut, Corridor and Settlement](haircut-corridor-and-settlement.md#sources).
- **Live values,** read in one batch request at block 917,250 on 2026-10-06 09:14 UTC, and in another at block 1,723,044 on 2026-11-03 08:59 UTC, with the calls named above. The feeds of 2026-11-03: [Oracle and Price Feed](oracle-and-price-feed.md#sources). The first trade: `market_history_api.get_trade_history`, read on 2026-12-28.
- **PXS design notes** (Pixagram, June 2026), Part IV and its table of technical parameters.
- [Hive whitepaper](https://hive.io/whitepaper.pdf), §II.1 "Assets" and §III.4 "Price Feed Consensus".
