# Wallet Basics

> **Status: Live.** PXS promises no price. The amounts in your currency are estimates, made from PIXA's market price. Described from the app's code of 2026-10-04, and its prices and conversions from the code of 2026-12-28. Last checked 2026-11-03, the prices and conversions on 2026-12-28.

The wallet holds your three balances: PIXA, Pixa Power and PXS ([Tokens at a Glance](../04-tokens-and-economy/tokens-at-a-glance.md)). This guide covers sending tokens, staking, savings, conversions and rewards. Every action here except claiming rewards needs your active key ([Keys and Recovery](keys-and-recovery.md)). None can be undone once it is in a block, though you can stop a power-down, a savings withdrawal, a delegation, a recurring transfer or an offer that waits on the market.

## Open your wallet

On your profile, click the wallet icon: in the sidebar on a computer, or in the profile card on a phone, once you open it. You can also go straight to `https://pixagram.com/@yourname/wallet/overview`, replacing `yourname` with your account.

| Tab | Address ends in | What it shows |
|---|---|---|
| Overview | `/wallet/overview` | "Estimated Wealth", how it splits between the tokens, pending rewards, any power-down, and the **Quick Transfer**, **Keys** and **Taxes** buttons |
| Power | `/wallet/power` | Your Pixa Power, your delegations in and out, and your power-down |
| Pixa | `/wallet/pixa` | Your PIXA, pending conversions, market offers, savings and recurring transfers |
| Supra | `/wallet/supra` | Your PXS, with the same sections |
| History | `/wallet/history` | Your transactions, the last 1,000 first and older ones as you scroll, and **Claim Reward** |

The app writes PIXA as PXA and Pixa Power as PXP.

**About the amounts in your currency.** They are estimates, not offers. The wallet takes PIXA's price from [Pixa Markets](https://pixa.markets): the average price paid over the last day of trading, on every market it follows. It values Pixa Power at the same price, and one PXS at that price times the median feed at which the chain converts PXS ([Chain Parameters](../21-reference/chain-parameters.md#pixa-supra-pxs-and-the-price-feed)). "Priced at …", on the Pixa and Supra tabs, shows the price in use. On a day without a trade, it comes from Pixa Markets' own estimate. When Pixa Markets does not answer, the wallet keeps the last price it read. If it has read none yet, it shows a dash instead of an amount and says that there is no price right now, and it makes no tax report. The rate to your currency comes from Frankfurter, and you choose the currency in Settings.

## Send tokens

1. On the Pixa or Supra tab, click **Transfer**. On the overview, **Quick Transfer** sends PIXA.
2. Type the account under "Username". The app also lists "People you've sent to before".
3. Type the amount, with up to 3 decimals, and choose PXA or PXS.
4. Optionally, write a memo under "Memo (optional)", up to 140 characters. **Memos are public.** Never put a key, a password or private details in one.
5. Optionally, tick "Make this a recurring transfer" and set how often, at least every 24 hours, and how many payments, at least 2. The first payment leaves at once.
6. Click **Confirm** and check the summary.
7. Slide "Slide to Confirm" to the end.

**You cannot undo this.** Check the account name twice: a transfer to the wrong account cannot be recalled.

To stop a recurring transfer, open the Pixa or Supra tab and, under **Recurring Transfers**, click × on its row. No further payments are sent.

## Stake: power up and power down

- **Power up.** On the Pixa tab, click **Power-Up**, type the amount and confirm. The PIXA becomes Pixa Power at once. It gives your votes their weight and your account its [Resource Credits](../04-tokens-and-economy/resource-credits.md); for votes on witnesses and proposals, it counts after 30 days ([Pixa Power](../04-tokens-and-economy/pixa-power.md#effective-pixa-power)).
- **Power down.** On the Power tab, click **Power-Down** and type the amount. It comes back as PIXA in 13 weekly instalments, the first one 7 days after you start. Only one power-down runs at a time. **Cancel**, on the same tab, stops the instalments not yet paid ([Power down](../04-tokens-and-economy/pixa-power.md#power-down)).

## Delegate Pixa Power

1. On the Power tab, under **Outgoing**, click **Delegate**.
2. Type the account under **Beneficiary**, and the amount: at least about 6.67 Pixa Power, and at most your own Pixa Power not already lent. The chain also leaves out stake you are powering down, and lets you lend no more than your voting power covers, so wait after heavy voting.
3. Confirm, and slide to the end.

The account gets the use of the stake, for voting and for Resource Credits. The stake stays yours. To take it back, click × on its row: the account loses it at once, and it returns to you after 7 days ([Delegation](../04-tokens-and-economy/pixa-power.md#delegation)).

## Savings

1. On the Pixa or Supra tab, under **Savings**, click **Deposit**, type the amount and confirm.
2. To take money out, click **Withdraw**. The funds arrive after **3 days**. Until then, you can cancel the withdrawal and the funds stay in savings.

Savings earn no interest on Pixa. They protect you instead: someone who steals your active key needs 3 days to take your savings out, which leaves you time to [change your keys](keys-and-recovery.md#change-your-keys) and cancel the withdrawal.

## Convert between PIXA and PXS

PXS promises no price. On the Pixa tab, click **Convert** to turn PIXA into PXS; on the Supra tab, to turn PXS into PIXA. Type the amount, choose a card under "Choose method", click **Confirm**, check the summary and slide to the end.

### Collateralized conversion

The chain converts, at the witnesses' median feed, reduced by a haircut when collateral is thin ([PXS at a Glance](../05-pixa-supra/pxs-at-a-glance.md)). **You cannot cancel this conversion** once it is sent.

- **PIXA to PXS.** The PIXA you convert is locked as collateral, and PXS arrives at once: half the collateral converted at the feed, less a 5% fee. 3.5 days later, the chain takes what the PXS cost at the market median then, plus the fee, and returns the rest of the collateral. If the median has more than doubled by then, meaning PIXA has lost more than half its value against a Big Mac, the chain keeps all the collateral. The chain refuses this conversion while PXS printing is stopped: at a debt ratio of 20% or more, and from hardfork 32 at 15% or more. On 2026-12-28 the ratio was about 25%. The card then says "Suspended", and the app takes the market instead ([details](../05-pixa-supra/haircut-corridor-and-settlement.md#converting-pixa-into-pxs)).
- **PXS to PIXA.** The PXS leaves your balance at once, and the PIXA arrives 3.5 days later, at the median feed of that moment. There is no fee ([details](../05-pixa-supra/haircut-corridor-and-settlement.md#converting-pxs-into-pixa)).

"Receive" shows an estimate. For PIXA to PXS, it is the PXS that arrives at once, without the collateral that comes back. For PXS to PIXA, it is what the median would pay now; the amount is fixed only when the conversion settles.

**A conversion of PXS into PIXA that is still waiting at hardfork 32 pays no PIXA.** The hardfork is set for 2026-12-31 12:00 UTC, and a conversion takes 3.5 days, so this concerns every one asked for after 2026-12-28 00:00 UTC and before the hardfork. Its PXS stay locked until its 3.5 days are over. Then they come back to your balance whole, and you can ask again ([details](../07-governance/hardfork-32.md#conversions-that-wait-at-the-hardfork)).

**From hardfork 32** both directions depend on your Pixa Power ([Hardfork 32](../07-governance/hardfork-32.md#conversions-follow-pixa-power)). Until then they do not:

- **A weekly limit.** In any 7 days you can convert PXS worth 5% of your Pixa Power into PIXA, or create PXS worth 10% of it. What you used comes back after 7 to 8 days. If you power up the PIXA you received, your limit grows at once. The convert dialog shows how much you can still convert and when the rest comes back.
- **PXS to PIXA has a ceiling.** You never receive more PIXA than your PXS were worth when you asked. If PIXA fell in the meantime, part of your PXS comes back instead.
- **PIXA to PXS needs cover.** Your own Pixa Power has to stay worth more than all the PXS you hold.

You need no Pixa Power to receive, hold or send PXS, or to trade it on the market below.

### Market conversion

You trade with other accounts, on the chain's own order book for PIXA and PXS, with no fee. The offers set the price, not the witnesses. The dialog shows the last price, the best bid and ask, the open orders and the latest trades. The book can be thin, so check the price: the app warns you when you would get at least 10% less than at the witnesses' median.

- **At the best offers.** Leave the price as it is. The whole amount trades at once, or nothing does. "Maximum" stops at what the offers can take.
- **At your own price.** Type it under "Price for 1 PXA", in PXS. What the market already pays at that price trades at once. The rest leaves your balance and waits for up to 27 days until another account takes it, which may never happen.

To take back an offer that waits, open the tab of the token it sells, Pixa or Supra, and, under **Market Offers**, click × on its row. What has not traded returns to your balance at once, as it does when the time is up ([details](../11-protocol-reference/operations-reference.md#pxs-and-the-internal-market)).

## Claim rewards

On the History tab, click **Claim Reward**. It moves your pending author and curation rewards into your balances, and uses your posting key. The overview shows what is waiting under "Rewards Pending".

## History and taxes

- **History** lists incoming and outgoing transfers, your own operations and rewards, with a filter for each. **Hide dust** hides rows under 1.
- **Taxes**, on the overview, exports your history as CSV, JSON or PDF for the dates and the country you choose. It values every transaction at the wallet's price when you export, whatever the transaction's date, so its amounts are not what the tokens were worth at the time.

## If something goes wrong

| The app says | What to do |
|---|---|
| "You already have an active power down" | Wait for it to finish, or cancel it first. |
| "ERROR: The amount is above your balance." | Lower the amount. |
| "The market has moved: nothing was converted. Please try again." | The offers were taken or withdrawn before your conversion reached the chain. Your balance has not changed: look at the price again. |
| "Not available on another user's wallet" | Open your own wallet. On someone else's, you can only send to them or delegate to them. |
| "Permission required for … action" | Your session does not hold the key this action needs. Give your active key, or your master key. |
| A conversion is refused, from hardfork 32 | The amount is above what your Pixa Power allows this week: convert less, or wait until used power returns. PIXA → PXS is also refused, at any amount, while the debt ratio is 15% or more, and when the conversion would bring it to 15% or leave you with PXS worth as much as your own Pixa Power or more. The market has none of these limits. |
| Every transfer, conversion and order is refused, from hardfork 32 | Your account may be on the witnesses' transfer blacklist. Which witnesses name it is public ([the two lists](../07-governance/hardfork-32.md#the-two-witness-lists)). |

## Sources

- **The wallet and its tabs:** [`PixaWalletDialog.js`][wallet]; the addresses, [`Profile.js:293-313`][profile] and [`constants.js:30`][const-30].
- **Actions:** sending, [`PixaWalletSendDialog.js`][send]; delegating, [`PixaWalletDelegateDialog.js`][delegate]; savings, [`PixaWalletSavingsDialog.js`][savings]; conversions, at commit `0744a75` (2026-12-28), [`PixaWalletSwapDialog.js`][swap], what they send, [`PixaWalletDialog.js:3041-3136`][convert-send], and taking an offer back, [`PixaWalletDialog.js:3534-3561`][offer-cancel]; the operations and their keys, [`pixaproxyapi.js:5842-6103`][api-5842] and [`pixaproxyapi.js:6651-6786`][api-6651].
- **Values in your currency,** at commit `0744a75` (2026-12-28): where PIXA's price is read and what each figure means, [`pixaproxyapi.js:4796-4831`][api-4796]; what replaces it, [`pixaproxyapi.js:4932-4982`][api-4932], and the fixed 0.025 USD the app used at that commit and has since dropped, [`pixaproxyapi.js:4744-4752`][api-4744]; the value of PXS from the median feed, [`pixaproxyapi.js:5047-5083`][api-5047]; the exchange rate, [`pixaproxyapi.js:5147-5177`][api-5147]; the one price of the tax export, [`PixaWalletTaxesDialog.js:238-274`][taxes-238].
- **Taxes:** [`PixaWalletTaxesDialog.js`][taxes].
- **English text:** [`en.js:1655-2045`][en-1655]; the convert dialog's, at `0744a75`, [`en.js:3404-3446`][en-3404].
- **Chain:** power-down, delegation return and the 30-day wait, [Chain Parameters](../21-reference/chain-parameters.md#pixa-power-staking); conversions, [Haircut, Corridor and Settlement](../05-pixa-supra/haircut-corridor-and-settlement.md#sources); PXS printing on 2026-12-28, `pxs_print_rate` in `condenser_api.get_dynamic_global_properties`.

[wallet]: https://github.com/pixagram-blockchain/pixagram-ui-dev/blob/ca1d15762b52ec08f33c69ca9afa34bb78c0df52/src/js/components/PixaWalletDialog.js
[profile]: https://github.com/pixagram-blockchain/pixagram-ui-dev/blob/ca1d15762b52ec08f33c69ca9afa34bb78c0df52/src/js/pages/Profile.js#L293-L313
[const-30]: https://github.com/pixagram-blockchain/pixagram-ui-dev/blob/ca1d15762b52ec08f33c69ca9afa34bb78c0df52/src/js/utils/constants.js#L30
[send]: https://github.com/pixagram-blockchain/pixagram-ui-dev/blob/ca1d15762b52ec08f33c69ca9afa34bb78c0df52/src/js/components/PixaWalletSendDialog.js
[delegate]: https://github.com/pixagram-blockchain/pixagram-ui-dev/blob/ca1d15762b52ec08f33c69ca9afa34bb78c0df52/src/js/components/PixaWalletDelegateDialog.js
[savings]: https://github.com/pixagram-blockchain/pixagram-ui-dev/blob/ca1d15762b52ec08f33c69ca9afa34bb78c0df52/src/js/components/PixaWalletSavingsDialog.js
[swap]: https://github.com/pixagram-blockchain/pixagram-blockchain.github.io/blob/0744a75a0c7b64c4838b49ae22079138fd08193a/src/js/components/PixaWalletSwapDialog.js
[convert-send]: https://github.com/pixagram-blockchain/pixagram-blockchain.github.io/blob/0744a75a0c7b64c4838b49ae22079138fd08193a/src/js/components/PixaWalletDialog.js#L3041-L3136
[offer-cancel]: https://github.com/pixagram-blockchain/pixagram-blockchain.github.io/blob/0744a75a0c7b64c4838b49ae22079138fd08193a/src/js/components/PixaWalletDialog.js#L3534-L3561
[api-5842]: https://github.com/pixagram-blockchain/pixagram-ui-dev/blob/ca1d15762b52ec08f33c69ca9afa34bb78c0df52/src/js/utils/api/pixaproxyapi.js#L5842-L6103
[api-6651]: https://github.com/pixagram-blockchain/pixagram-ui-dev/blob/ca1d15762b52ec08f33c69ca9afa34bb78c0df52/src/js/utils/api/pixaproxyapi.js#L6651-L6786
[api-4744]: https://github.com/pixagram-blockchain/pixagram-blockchain.github.io/blob/0744a75a0c7b64c4838b49ae22079138fd08193a/src/js/utils/api/pixaproxyapi.js#L4744-L4752
[api-4796]: https://github.com/pixagram-blockchain/pixagram-blockchain.github.io/blob/0744a75a0c7b64c4838b49ae22079138fd08193a/src/js/utils/api/pixaproxyapi.js#L4796-L4831
[api-4932]: https://github.com/pixagram-blockchain/pixagram-blockchain.github.io/blob/0744a75a0c7b64c4838b49ae22079138fd08193a/src/js/utils/api/pixaproxyapi.js#L4932-L4982
[api-5047]: https://github.com/pixagram-blockchain/pixagram-blockchain.github.io/blob/0744a75a0c7b64c4838b49ae22079138fd08193a/src/js/utils/api/pixaproxyapi.js#L5047-L5083
[api-5147]: https://github.com/pixagram-blockchain/pixagram-blockchain.github.io/blob/0744a75a0c7b64c4838b49ae22079138fd08193a/src/js/utils/api/pixaproxyapi.js#L5147-L5177
[taxes-238]: https://github.com/pixagram-blockchain/pixagram-blockchain.github.io/blob/0744a75a0c7b64c4838b49ae22079138fd08193a/src/js/components/PixaWalletTaxesDialog.js#L238-L274
[taxes]: https://github.com/pixagram-blockchain/pixagram-ui-dev/blob/ca1d15762b52ec08f33c69ca9afa34bb78c0df52/src/js/components/PixaWalletTaxesDialog.js
[en-1655]: https://github.com/pixagram-blockchain/pixagram-ui-dev/blob/ca1d15762b52ec08f33c69ca9afa34bb78c0df52/src/js/locales/en.js#L1655-L2045
[en-3404]: https://github.com/pixagram-blockchain/pixagram-blockchain.github.io/blob/0744a75a0c7b64c4838b49ae22079138fd08193a/src/js/locales/en.js#L3404-L3446
