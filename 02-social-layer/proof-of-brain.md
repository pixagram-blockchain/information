# Proof-of-Brain

> **Status: Live.** Rewards have been paid since hardfork 29 (2026-09-18); hardfork 30 (2026-10-07) let votes from small accounts count. Figures from the live chain were read at block 895,415 on 2026-10-05 and block 977,074 on 2026-10-08. Hardfork 31, active since block 3,107,583 (2026-12-21 12:00 UTC), changed the cost of a vote and the curve authors are paid by ([from hardfork 31](#from-hardfork-31)).

A blockchain can check a signature or a hash, but it cannot judge a drawing. Proof-of-Brain solves this by handing the judgement to people. Each day a fixed amount of new PIXA is issued. Members holding stake vote on what they value, and the chain divides that amount in proportion to their votes. This page explains the idea, how the Pixa chain carries it out, and where it falls short today.

## The idea

The Steem whitepaper calls this *subjective proof of work*. Mining rewards whoever burns the most electricity, and that work has no use beyond securing the chain. Proof-of-Brain rewards work a community actually wants. It works in four steps:

1. **Fix the amount first.** The chain commits to distributing a set amount whatever happens. The question becomes "whom should we pay?", not "should we pay?".
2. **Let the people with the most to lose decide.** Votes are weighted by stake. Holders of stake gain most when the network attracts good work, and lose most when rewards are wasted.
3. **Limit how often anyone can vote.** Each vote spends voting mana, which recharges slowly. Splitting stake across many accounts does not create more influence, and automated mass voting gains nothing.
4. **Let the crowd check the few.** Downvotes let other holders cancel rewards they judge undeserved.

The 2017 Steem Bluepaper gave the combination of a reward pool and stake-weighted voting its name: Proof-of-Brain.

## How the Pixa chain does it

```mermaid
flowchart TD
    I["Every block: new PIXA"] -->|70%| F["Reward fund"]
    V["Votes: mana spent<br/>minus the dust deduction"] --> R["rshares on the post"]
    R -->|"after 7 days"| C["The post's claim"]
    C --> P["Payout = fund × claim ÷ recent claims"]
    F --> P
    P -->|60%| A["Author and beneficiaries<br/>half PXS, half Pixa Power"]
    P -->|40%| K["Curators<br/>Pixa Power, by curation weight"]
```

1. **Funding.** Each block adds 70% of new issuance to a single reward fund ([Issuance](../21-reference/chain-parameters.md#issuance)). On 2026-10-05 that came to about 18,800 PIXA a day (`condenser_api.get_dynamic_global_properties`).
2. **Voting.** A full-strength vote spends 3% of the voter's full mana bar; until hardfork 31 it was 2%. The mana spent, minus a fixed dust deduction, becomes the vote's *rshares*: its weight in the reward calculation ([Voting and Curation](voting-and-curation.md)).
3. **Cash-out.** Seven days after publication, the post's net rshares become its *claim*. The claim is added to a running total of recent claims, and the post receives that share of the fund:

   ```
   payout = reward fund balance × claim ÷ recent claims
   ```

   Recent claims decay over 15 days, so a post competes with everything paid out in about the previous two weeks.
4. **Division.** The author receives 60%, minus any beneficiaries named in the post. Curators share 40%, weighted toward those who voted early ([Posting and Rewards](posting-and-rewards.md)).

### The shape of the curves

The chain does not pay rshares directly. It first passes them through two curves:

- **Authors, until hardfork 31: `convergent_linear`.** With Pixa's content constant of 2,500, this was linear for any vote large enough to count: twice the votes meant twice the reward. Since 2026-12-21 another curve applies ([from hardfork 31](#from-hardfork-31)).
- **Curators: `convergent_square_root`.** A curator's weight is the growth in the square root of the post's total rshares that their vote caused. The first vote on a post therefore earns more than a later vote of the same size. On a post with two equal votes, the second earns between about a third and a half of what the first earns. The range comes from the chain's fast approximation of the square root. The intent is to reward discovery rather than piling on.

### From hardfork 31

Since hardfork 31 authors are paid by a different curve, `capped_quadratic`, and a post's claim is no longer its rshares ([Hardfork 31](../07-governance/hardfork-31.md#author-rewards)). With *r* the post's net rshares and *c* a ceiling:

```
claim = r × min(r + 3c ÷ 10, c) ÷ c          (claim = r while c is 0)
```

- **A vote is worth more the more votes its post has.** On the smallest post a vote counts for 30% of a full vote. The share grows in a straight line with the post's votes and reaches a full vote at 70% of the ceiling.
- **Above the ceiling a vote counts once.** This is the bound Steem's first curve lacked. In 2016 a claim was `r × (r + 2s)` with nothing above it, so the largest account took the fund by voting for itself, and Steem made rewards linear in 2017.
- **The ceiling follows the votes.** It is 290% of the post size above which half of the votes of the last 15 days sit, so it rises and falls with activity and is the same for every post paid in a block. A single post counts for at most four times that size, and posts with next to no votes do not move it.

The payout formula of step 3 is unchanged, and so is the curators' curve. What changes is the division between posts: on the posts paid in the 15 days to 2026-12-08, the top 3% would have received 34.2% of the fund instead of 23.2%, and the median post about half of what it was paid.

## What Pixa changed

- **Holding stake earns nothing.** Hive pays stakers 15% of issuance, and pays interest on HBD held in savings. Pixa pays neither ([Supply, Inflation and Yield](../04-tokens-and-economy/supply-inflation-and-yield.md)). Curation rewards pay for the work of voting.
- **Curators receive 40%** of a post's rewards, where Hive pays 50%. More of each reward goes to the person who made the work.
- **The 2019 curves are kept, until hardfork 31 for authors.** Hive switched both curves to linear in 2021. Pixa keeps the convergent curves Steem adopted in 2019, which favour early curation. Hardfork 31 replaced the authors' curve and kept the curators' ([from hardfork 31](#from-hardfork-31)).
- **The inherited denominator was reset.** At genesis, Pixa applied Hive's hardfork 21 value for the total of recent claims, a 2019 Steem figure about 18,000 times the scale that hardfork 29 later set. Every early payout fell below the 0.020 PXS minimum and was paid as nothing. Hardfork 29 lowered the total to this chain's scale ([Chain Parameters](../21-reference/chain-parameters.md#voting-and-curation)).

## Where it falls short today

- **Small votes counted for nothing until hardfork 30.** Every vote loses a fixed dust deduction inherited from Hive, and on Pixa one VESTS stands for about 1,600 times more stake than on Hive, so until 2026-10-07 a vote moved rewards only from 2,500 effective Pixa Power, and 21 of the chain's 83 accounts could take part. Hardfork 30 divided the deduction by 1,000: a full vote then counted from 2.5 Pixa Power, which 75 of 100 accounts cleared on 2026-10-08, and since hardfork 31 it counts from about 1.67 ([details](voting-and-curation.md#from-vote-to-rshares)). A post still pays nothing under 0.020 PXS, so the smallest accounts move rewards only together.
- **Few voters, so few judges.** Because most stake sits in a handful of accounts, rewards reflect the judgement of very few people ([Decentralization and Safeguards](../07-governance/decentralization-and-safeguards.md)).
- **Self-voting is allowed.** The chain does not stop anyone voting for their own posts. Downvotes and social pressure are the only checks. Since hardfork 31 a large holder who votes for its own post is paid about one and a half times its share of the votes, where it was paid once before; the ceiling is what keeps it there.
- **Since hardfork 31, most posts are paid less.** The curve moves reward toward the most-voted posts by design. A vote on a post near the ceiling moves up to 3.3 times the reward of a vote on a post nobody has seen yet.

None of this is hidden. Each limit follows from rules listed on [Chain Parameters](../21-reference/chain-parameters.md), and changing any of them takes a hardfork.

## Inherited → changed

| | Steem / Hive | Pixa |
|---|---|---|
| Share of issuance to the reward fund | 65% | 70% |
| Curation share of a post's rewards | 50% | 40% |
| Curves | linear since Hive's HF25 | convergent linear and convergent square root; from hardfork 31, capped quadratic for authors |
| Reward for holding stake | 15% of issuance | none |
| Recent-claims scale | sized for a busy chain | reset to this chain's scale by HF29 |
| Smallest full vote that counts | about 1.6 HP on Hive | more than about 1.67 Pixa Power since HF31; 2.5 from HF30, 2,500 before |

## Sources

- [Steem whitepaper](https://steem.com/steem-whitepaper.pdf): "Subjective Contributions", "Distributing Currency", "Voting on Distribution of Currency", "Rate Limited Voting".
- [Steem Bluepaper](https://steem.com/steem-bluepaper.pdf), for the term Proof-of-Brain.
- [Hive whitepaper](https://hive.io/whitepaper.pdf), §V.4–V.6.
- **Code**:
  - Hardfork 31: the curve, [reward.cpp:75](https://github.com/pixagram-blockchain/pixacore/blob/75e1cf0221289ecafad04ded7d7d94322ac9c780/libraries/chain/util/reward.cpp#L75), and the ceiling, [reward_ceiling.cpp](https://github.com/pixagram-blockchain/pixacore/blob/75e1cf0221289ecafad04ded7d7d94322ac9c780/libraries/chain/util/reward_ceiling.cpp), of `pixagram-blockchain/pixacore` at tag `v1.31.1`; the replay figures are from [`doc/hf31-reward-curve.md`](https://github.com/pixagram-blockchain/pixacore/blob/75e1cf0221289ecafad04ded7d7d94322ac9c780/doc/hf31-reward-curve.md).
  - The curves: [reward.cpp:60-71](https://github.com/pixagram-blockchain/pixacore/blob/48f75a28840c24e5a5b42ccb4f94dc8668ecb443/libraries/chain/util/reward.cpp#L60-L71).
  - The payout: [reward.cpp:17-29](https://github.com/pixagram-blockchain/pixacore/blob/48f75a28840c24e5a5b42ccb4f94dc8668ecb443/libraries/chain/util/reward.cpp#L17-L29).
  - The 60/40 split: [database_comment.cpp:222-236](https://github.com/pixagram-blockchain/pixacore/blob/48f75a28840c24e5a5b42ccb4f94dc8668ecb443/libraries/chain/database_comment.cpp#L222-L236); the claims decay: [database_comment.cpp:400-410](https://github.com/pixagram-blockchain/pixacore/blob/48f75a28840c24e5a5b42ccb4f94dc8668ecb443/libraries/chain/database_comment.cpp#L400-L410).
- **Live chain**: `condenser_api.get_reward_fund ["post"]`.
