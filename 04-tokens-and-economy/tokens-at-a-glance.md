# Tokens at a Glance

> **Status: Live.** Supply figures were read at block 893,370 on 2026-10-05; names and symbols checked on 2026-11-03.

The Pixa chain has one token, PIXA, in two forms, liquid and staked, and a second unit, PXS. This page says what each one is for, how you get it, and how it changes form.

## The three units

| Unit | What it is | What it is for | How you get it |
|---|---|---|---|
| **PIXA** | The liquid token, with 3 decimals | Transfers; staking; converting to PXS; paying the account creation fee | Rewards paid while PXS printing is reduced or off; powering down; converting PXS; transfers |
| **Pixa Power (PXP)** | PIXA staked, held on chain as VESTS | Voting weight; Resource Credits; governance votes after 30 days; curation rewards | Powering up PIXA; author and curation rewards; delegation (borrowed, not owned) |
| **PXS** (Pixa Supra) | A second unit that promises no price, with 3 decimals | Part of author rewards; the currency the DPF pays in; the proposal fee; transfers; converting to PIXA | Author rewards and converting PIXA, both only while the debt ratio is under its limit: 20%, and 15% from hardfork 32 (it was about 30% on 2026-12-30, so neither gave PXS); transfers |

**What PXS is not.** PXS promises no price. It has no peg, cannot be redeemed for money and pays no interest, and no one stands behind its value. In one phrase, it is a Big Mac referenced supracoin. It converts into PIXA at the median of the witnesses' feeds, which reference one Big Mac, less a haircut if the network is stretched ([rules](../21-reference/chain-parameters.md#pixa-supra-pxs-and-the-price-feed)). Its design, and how it runs today, start at [PXS at a Glance](../05-pixa-supra/pxs-at-a-glance.md).

**Nothing pays you for holding.** Holding PIXA, Pixa Power or PXS earns no interest and no share of issuance. Stake earns only by curating ([Supply, Inflation and Yield](supply-inflation-and-yield.md)).

## How they change form

```mermaid
flowchart LR
    PIXA["PIXA<br/>liquid"] -->|"power up: at once"| PXP["Pixa Power<br/>staked, VESTS"]
    PXP -->|"power down: 13 weekly instalments"| PIXA
    PIXA -->|"collateralized convert: PXS at once,<br/>5% fee, settles after 3.5 days"| PXS["PXS"]
    PXS -->|"convert: after 3.5 days,<br/>at the median feed, less any haircut"| PIXA
    R["Post rewards"] -->|"authors: half"| PXS
    R -->|"authors: half · curators: all"| PXP
```

| From → to | Operation | Time | Cost |
|---|---|---|---|
| PIXA → Pixa Power | power up (`transfer_to_vesting`) | Immediate; counts in governance after 30 days | none |
| Pixa Power → PIXA | power down (`withdraw_vesting`) | 13 weekly instalments, the first after 7 days | none |
| PXS → PIXA | `convert` | 3.5 days, at the median feed in force then | none; the haircut may reduce it |
| PIXA → PXS | `collateralized_convert` | PXS at once; settles after 3.5 days | 5% fee; twice the value locked as collateral; refused if PXS would grow past its limit |
| PIXA or PXS | savings | Withdrawals take 3 days | none; no interest |

**Since [hardfork 32](../07-governance/hardfork-32.md) (2026-12-31)** both conversions follow your Pixa Power: in any 7 days, PXS worth 5% of it into PIXA, or 10% of it into PXS. Before it there was no limit per account. A PXS → PIXA conversion that still waited at the hardfork pays no PIXA, and its PXS come back when its 3.5 days are over ([details](../07-governance/hardfork-32.md#conversions-that-wait-at-the-hardfork)). Since the hardfork PXS → PIXA never pays more PIXA than the PXS were worth when you asked. PIXA → PXS is refused from a debt ratio of 15%, and your own Pixa Power has to stay worth more than the PXS you hold.

All of these values, with their sources, are on [Chain Parameters](../21-reference/chain-parameters.md).

## Names and symbols

- **PIXA** is the symbol on chain, and on the exchange where it has traded since 2026-10-15 (`PIXAUSDT`). On Hive Engine it trades as WPIXA, wrapped through a bridge. The app writes it as PXA.
- **Pixa Power** appears on chain and in the API as **VESTS**, with 6 decimals. On Pixa, 1 VESTS has stayed worth about 1 PIXA since genesis.
- **PXS** is the counterpart of Hive's HBD and Steem's SBD; the [Glossary](../21-reference/glossary.md#other-names-you-may-meet) maps the older names.

## Supply on 2026-10-05

| | Amount | Note |
|---|---|---|
| PIXA, all forms | 100,653,153.940 | Includes the staked PIXA behind Pixa Power and the reward fund |
| of which staked as Pixa Power | 94,027,118.757 | 94,027,118.081697 VESTS |
| PXS | 251,607.867 | 249,310.119 of it held by the DPF treasury |

Read the current figures with `condenser_api.get_dynamic_global_properties` (fields `current_supply`, `total_vesting_fund_pixa` and `current_pxs_supply`).

## Inherited → changed

| | Steem / Hive | Pixa |
|---|---|---|
| Liquid token | STEEM / HIVE | PIXA |
| Staked form | Steem Power / Hive Power | Pixa Power |
| Second unit | SBD / HBD, aimed at US$1 | PXS: no peg; its feed references one Big Mac |
| Interest on the second unit | Yes (Hive: savings only) | None |
| Reward for holding stake | 15% of issuance | None |
| VESTS per liquid token | about 1,608 on Hive, falling | about 1, flat |

## Sources

- [Chain Parameters](../21-reference/chain-parameters.md), every value and its code reference.
- [Hive whitepaper](https://hive.io/whitepaper.pdf), §II.1–II.3.
- Live chain: `condenser_api.get_dynamic_global_properties` at block 893,370.
