# Decentralization and Safeguards

> **Status: Live.** Figures were read at block 979,332 on 2026-10-08, five weeks after genesis, and the table's again at block 1,723,276 on 2026-11-03. Stake is highly concentrated today. The safeguards below limit what concentrated stake can do, but they do not spread it.

A chain is as decentralized as the stake that elects its witnesses and funds its proposals. This page gives those figures as they stand, explains where they come from, and lists the protocol rules that limit what any holder can do. It also shows how to recompute the figures yourself, and says what is expected to change them.

## The figures on 2026-10-08

| Measure | 2026-10-08 | 2026-11-03 |
|---|---|---|
| Accounts | 100 | 224 |
| Stake held by `pixa.rex` and `pixa.team`, which cannot vote | 72.29% | 72.01% |
| Stake that can vote: outside those two accounts, and matured for 30 days | 27.71% | 27.00% |
| Accounts voting for witnesses | 7, five of them with stake; none through a proxy | 23 |
| Their share of the stake that can vote | 49.55% ¹ | 48.11% |
| Share of the stake outside the allocation accounts held by its five largest holders | 93.00% | 89.06% |
| Accounts whose votes on posts move rewards, with more than 2.5 Pixa Power ² | 75 | 193 |
| Accounts voting for the one funded DPF proposal | 4 | 5 |
| Accounts voting for the DPF's funding threshold | 3, one of them with stake | 10 |
| Witnesses scheduled | 8 | 21 |

1. Down from 85% on 2026-10-05, because the operator's working account `pixa` matured on 2026-10-05 and did not vote; it held about 40% of the stake that could vote. It has voted since 2026-12-14 ([below](#where-the-concentration-comes-from)).
2. Hardfork 30 lowered the vote dust threshold from 2,500 to 2.5 Pixa Power on 2026-10-07; before it, 21 accounts cleared the line ([Voting and Curation](../02-social-layer/voting-and-curation.md#from-vote-to-rshares)).

## Where the concentration comes from

On 2026-10-08 the chain was five weeks old, and nearly all of its stake still came from the genesis allocations ([Genesis and Distribution](../04-tokens-and-economy/genesis-and-distribution.md#where-the-stake-is-now)). The points below are from that day, unless they give another date:

- **The largest holders received allocations.** All nine of the largest holders outside the allocation accounts received their stake from `pixa.rex` or `pixa.team`. Accounts that never received allocation stake hold 0.33% of all stake.
- **The voters came from the team allocation.** The three largest witness voters hold 99.5% of the stake that voted for witnesses. They received it from `pixa.team` on 2026-09-04. The two voters without stake, `tine` and `eddiespino`, hold only delegated stake, which carries no governance weight.
- **The operator's account did not vote until December.** On 2026-10-05 at 18:12 UTC, 10,884,615 VESTS finished their 30-day wait, 10,384,615 of them belonging to `pixa`, the operator's working account. On 2026-10-08 it held about 40% of the stake that could vote and cast no governance vote. It cancelled its power-down on 2026-10-09 and still held the 10,384,615 VESTS on 2026-12-30, about a quarter of the stake outside the two allocation accounts. On 2026-12-14 it voted for ten witnesses. On 2026-12-29 it began to power down 7,788,461 VESTS, in 13 weekly steps of 599,112 from 2027-01-05.

**Who runs the witnesses.** Witnesses do not have to say who operates them, and two may sign with the same key: on 2026-11-03 two witnesses that produce blocks, one elected and one taking the timeshare slot in turn, had registered the same block-signing key ([Consensus and Block Production](../11-protocol-reference/consensus-and-block-production.md#the-schedule-on-2026-11-03)). On 2026-10-08, three of the eight scheduled witnesses gave a pixagram.com address as their website, and five gave the address of the public API node each runs ([Architecture](../18-infrastructure/architecture.md#the-public-nodes)). One of them, `rex`, is the account the app uses to open new accounts.

**What this means.** The protocol keeps the powers apart. The allocations cannot vote, the fund has no keys, and the rules change only through the witnesses. On 2026-10-08, though, a small group of accounts that received the team allocation stood behind each of these powers. Those accounts elected every witness, set the DPF's funding threshold and cast most of the votes that move rewards. Since 2026-12-14 the operator's account `pixa` votes too: its ten witnesses were all among the eleven with the most votes on 2026-12-30. The separation exists in the code; it does not yet exist in practice.

## Safeguards in the protocol

| Safeguard | What it prevents | Details |
|---|---|---|
| The allocation accounts cannot vote | The genesis stake deciding elections or proposals | [System Accounts](../21-reference/system-accounts.md#restricted-accounts-pixarex-and-pixateam) |
| Stake that is powered up, or received from the allocation accounts, waits 30 days before it counts in governance | Buying or receiving stake and swinging a vote at once. Hive added this rule in answer to the 2020 takeover of Steem's witnesses. | [Pixa Power](../04-tokens-and-economy/pixa-power.md#power-up) |
| Stake leaves over 13 weeks | Voting with stake and leaving at once: a voter stays exposed to the result | [Pixa Power](../04-tokens-and-economy/pixa-power.md#power-down) |
| Votes expire after 365 days without a governance action | Abandoned votes keeping witnesses or proposals in place | [Witnesses and DPoS](witnesses-and-dpos.md#how-witnesses-are-elected) |
| Parameters and the feed are medians across witnesses | One witness setting the account fee, the block size or the conversion price | [Witnesses and DPoS](witnesses-and-dpos.md#what-witnesses-do) |
| Conversions use the median of 3.5 days of feeds | A short-lived false feed moving conversions | [Chain Parameters](../21-reference/chain-parameters.md#pixa-supra-pxs-and-the-price-feed) |
| Rule changes need a supermajority of the witnesses | A minority of witnesses changing the rules | [Protocol Upgrades](protocol-upgrades.md) |
| The fund has no keys and a daily limit of 1% | Anyone spending it without votes, or emptying it quickly | [Decentralized Pixa Fund](decentralized-pixa-fund.md) |
| From hardfork 32, conversions are limited to a weekly share of the account's Pixa Power | One holder turning a large amount of PXS into new PIXA at once | [Hardfork 32](hardfork-32.md#conversions-follow-pixa-power) |
| From hardfork 32, restricting an account takes 17 witnesses, and every list is public | A few witnesses stopping an account, or one being stopped without a public record | [Hardfork 32](hardfork-32.md#the-two-witness-lists) |
| An account can give up its voting rights for good | Doubt about custodians: an exchange can prove it will never vote with its customers' stake | [Pixa Power](../04-tokens-and-economy/pixa-power.md#giving-up-voting-rights) |

## What the safeguards do not do

- **They do not spread stake.** Only distribution, rewards and new participants do that.
- **They do not separate the people.** When the same accounts elect the witnesses and set the funding threshold, the separation of powers depends on those accounts' restraint.
- **They do not stop 17 witnesses from restricting an account,** which the protocol allows from hardfork 32. As long as the same few accounts elect the witnesses, those accounts stand behind this power too, and an account on the vote blacklist cannot vote against the witnesses who put it there ([Hardfork 32](hardfork-32.md#what-this-changes-about-the-chain)).
- **They do not cover the services most people use.** The app at pixagram.com and its account service are run by the operator, Pixa Rex S.A. The chain does not depend on them, and anyone can run a node or build another app ([Who Does What](../01-start-here/who-does-what.md)).

## What should change the figures

| Change | Effect | Enforced by the protocol? |
|---|---|---|
| `pixa` powers down 7,788,461 VESTS, from 2027-01-05 to about 2027-03-30 | That stake becomes liquid PIXA, to be distributed | The weekly steps, yes, unless `pixa` cancels them, as it did on 2026-10-09; the distribution, no |
| `pixa.rex` distributes its remaining 59,500,000 VESTS within 9 to 11 years of the TGE | Stake reaches more accounts | No |
| Issuance pays authors and curators about 30,700 PIXA a day (2026-12-30; about 18,900 in October) | Stake reaches people who publish. Curation follows stake, so it does not spread stake by itself. Since hardfork 31, accounts above about 1.67 Pixa Power take part (2.5 from hardfork 30 until then). | Yes |
| Witness pay, 15% of new PIXA since hardfork 30 | Adds to the stake of the witness accounts, 21 of them scheduled on 2026-12-30 | Yes |
| More witnesses join | Block production spreads; a new witness needs approval from 1% of all stake to be scheduled ([Witnesses and DPoS](witnesses-and-dpos.md#how-witnesses-are-elected)) | — |

This page is updated as the figures move.

## Check the figures yourself

This script needs only Python 3. It reads every account from a public node and prints the main figures:

```python
import json, urllib.request

NODE = "https://api.pixagram.com"
ALLOCATIONS = {"pixa.rex", "pixa.team"}

def rpc(method, params):
    body = json.dumps({"jsonrpc": "2.0", "method": method, "params": params, "id": 1}).encode()
    request = urllib.request.Request(NODE, body, {"Content-Type": "application/json", "User-Agent": "pixa-figures"})
    return json.load(urllib.request.urlopen(request))["result"]

def vests(text):
    return float(text.split()[0])

names, start = [], ""
while True:
    page = rpc("condenser_api.lookup_accounts", [start, 1000])
    names += [n for n in page if n != start]
    if len(page) < 1000:
        break
    start = page[-1]
accounts = [a for i in range(0, len(names), 100)
            for a in rpc("condenser_api.get_accounts", [names[i:i + 100]])]

total = vests(rpc("condenser_api.get_dynamic_global_properties", [])["total_vesting_shares"])
others = [a for a in accounts if a["name"] not in ALLOCATIONS]
own = sorted((vests(a["vesting_shares"]) for a in others), reverse=True)
matured = {a["name"]: vests(a["vesting_shares"]) - sum(int(d["val"]) for d in a["delayed_votes"]) / 1e6
           for a in others}
voters = [a["name"] for a in others if a["witnesses_voted_for"] > 0 or a["proxy"]]

print(f"accounts:                          {len(accounts)}")
print(f"stake in the allocations:          {100 * (total - sum(own)) / total:.2f}%")
print(f"stake that can vote (matured):     {100 * sum(matured.values()) / total:.2f}%")
print(f"witness voters:                    {len(voters)}")
print(f"  their share of the voting stake: {100 * sum(matured[n] for n in voters) / sum(matured.values()):.2f}%")
print(f"top 5 holders, outside allocations: {100 * sum(own[:5]) / sum(own):.2f}%")
```

Run on 2026-10-08 at block 979,332, it printed:

```
accounts:                          100
stake in the allocations:          72.29%
stake that can vote (matured):     27.71%
witness voters:                    7
  their share of the voting stake: 49.55%
top 5 holders, outside allocations: 93.00%
```

## Inherited → changed

| | Steem / Hive | Pixa |
|---|---|---|
| Founding stake | Steem: mined and earned from 2016. Hive: copied from Steem, minus 328 accounts. | Held in two allocation accounts that cannot vote |
| 30-day delay on new governance weight | Hive, since HF24 (2020) | from genesis |
| Votes expire after a year of silence | Hive, since HF25 (2021) | from genesis |
| Hardfork quorum | 17 of 21 | a supermajority of the scheduled witnesses |
| Witnesses | 21 | 8 on 2026-10-08 |

## Sources

- [Hive whitepaper](https://hive.io/whitepaper.pdf), §III.1.1, "Addressing 51% Attacks", on delayed voting as a response to the events of 2020.
- [From STEEM to HIVE to PIXA](../01-start-here/from-steem-to-hive-to-pixa.md#the-2020-split), with sources for the 2020 events.
- **Code**, at commit [`48f75a2`](https://github.com/pixagram-blockchain/pixacore/tree/48f75a28840c24e5a5b42ccb4f94dc8668ecb443):
  - delayed voting: [delayed_voting.cpp:7-122](https://github.com/pixagram-blockchain/pixacore/blob/48f75a28840c24e5a5b42ccb4f94dc8668ecb443/libraries/chain/util/delayed_voting.cpp#L7-L122)
  - vote expiry: [database.cpp:3580-3623](https://github.com/pixagram-blockchain/pixacore/blob/48f75a28840c24e5a5b42ccb4f94dc8668ecb443/libraries/chain/database.cpp#L3580-L3623)
  - the allocation accounts' restriction: [database.cpp:2762-2810](https://github.com/pixagram-blockchain/pixacore/blob/48f75a28840c24e5a5b42ccb4f94dc8668ecb443/libraries/chain/database.cpp#L2762-L2810)
- **Live chain**, read on 2026-10-08: `condenser_api.get_accounts` for all 100 accounts and `condenser_api.get_witnesses_by_vote` at block 979,332; `database_api.list_witness_votes` and `list_proposal_votes`; the account histories of `pixa.rex` and `pixa.team` (2026-10-05). On 2026-11-03, at block 1,723,276: the script above for all 224 accounts, `database_api.list_proposal_votes` and `condenser_api.get_witness_schedule`.
