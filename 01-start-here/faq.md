# FAQ

> **Status: Live.** Short answers, each linking to the page that explains it. Last checked 2026-10-08; the answer on what PIXA is worth on 2026-12-28, and the answers on selling art and on hardfork 31 on 2026-12-28.

## Using Pixagram

**What is Pixagram?**
A social network for pixel art on its own blockchain, the Pixa chain. Artworks are stored inside posts, and members' votes decide who is rewarded. See [What Is Pixagram](what-is-pixagram.md).

**Does it cost anything to join?**
No. The app opens your account after you verify a phone number, and the operator pays the account fee. A community-funded proposal covers that fee until 2026-12-31 ([Who Does What](who-does-what.md#who-pays-for-what-today)).

**Do I need to buy tokens to post?**
No. Posting and voting spend [Resource Credits](../04-tokens-and-economy/resource-credits.md), not fees. New accounts receive enough to publish several artworks a day.

**Why does my vote show no value?**
Since hardfork 31 (2026-12-21) every full vote from more than about 1.7 Pixa Power adds to a post's rewards; until hardfork 30 (2026-10-07) the chain's dust deduction cancelled every vote below 2,500 Pixa Power. A small account's vote still shows no value on its own, because a post pays nothing under 0.020 PXS. On 2026-12-30 that was about 33 PIXA, and it took about 45,000 Pixa Power behind a post, in one vote or several, to reach it ([why](../02-social-layer/voting-and-curation.md#from-vote-to-rshares)).

**When are rewards paid?**
Seven days after a post is published. The rewards then wait in your wallet until you claim them ([Posting and Rewards](../02-social-layer/posting-and-rewards.md)).

**Can I decline rewards, or take them all as Pixa Power?**
The chain allows both, but the app does not offer either yet. Every post uses the default split, and the app gives 10% of the author's part to an account of the project ([Posting and Rewards](../02-social-layer/posting-and-rewards.md#options-the-chain-offers)).

## Art and data

**Where is my artwork stored?**
Inside your post, as a lossless WebP image in the block itself. It is not a link or a hash ([Pixel Art On Chain](../03-art-on-chain/pixel-art-on-chain.md)). Images inside blog posts are different: they are links to files stored on Arweave.

**Can I delete a post?**
The app can hide it and replace an artwork's body with the word `deleted`. The version first published stays in its block forever. Never post anything you may need to remove ([Permanence and Provenance](../03-art-on-chain/permanence-and-provenance.md)).

**Is anything private?**
No. Posts, votes, transfers and balances are public. Only memos encrypted with a memo key hide their content.

**Does the app use AI on my pictures?**
Only if you choose it. If you accept the AI conversion, your picture is sent to a Hugging Face Space run by the project. Otherwise conversion happens in your browser ([Pixel Art On Chain](../03-art-on-chain/pixel-art-on-chain.md)).

**Can I sell my art?**
Yes, since hardfork 31 (2026-12-21). The chain lets an author mint a post as an NFT in 1 to 10,000 copies and sell them at a fixed price in PXS, with a royalty of up to 25% on later sales ([NFTs and Marketplace](../17-marketplace/nfts-and-marketplace.md)). The app has screens for minting, selling and buying.

**What did hardfork 31 change for me?**
Your account, keys and balances were not touched. Since 2026-12-21 a full vote uses 3% of your voting mana instead of 2% and the bar refills more slowly, so you sustain 5 full votes a day where you sustained 10; the most-voted posts are paid more and the others less; and posts can be minted as NFTs ([Hardfork 31](../07-governance/hardfork-31.md)).

**What does hardfork 32 change for me?**
Only conversions between PIXA and PXS, for most people. The hardfork is set for 2026-12-31 12:00 UTC. Until then there is no limit for an account. From then on the amount you can convert in 7 days follows your Pixa Power: PXS worth 5% of it into PIXA, or 10% of it into PXS. A conversion of PXS into PIXA that is still waiting at the hardfork pays no PIXA. Its PXS stay locked until the 3.5 days of the request are over, and then come back whole. The hardfork does not touch your keys, balances and posts ([Hardfork 32](../07-governance/hardfork-32.md)).

## Tokens

**What are PIXA, Pixa Power and PXS?**
PIXA is the liquid token. Pixa Power is staked PIXA. PXS promises no price: it is a second unit that converts into PIXA ([Tokens at a Glance](../04-tokens-and-economy/tokens-at-a-glance.md)).

**Is PXS a stablecoin?** <!-- retired-ok -->
No. Nothing defends its price, no one redeems it for money, and it pays no interest. It is a Big Mac referenced supracoin: it converts into PIXA at the median of the witnesses' feeds, which reference one Big Mac, less a haircut if the network is stretched ([the difference](../05-pixa-supra/supracoin-vs-stablecoin.md)). <!-- retired-ok -->

**Does holding PIXA, Pixa Power or PXS earn anything?**
No. Holding earns nothing by itself. Rewards pay for publishing, curating and producing blocks ([Supply, Inflation and Yield](../04-tokens-and-economy/supply-inflation-and-yield.md)).

**Is PIXA deflationary?** <!-- retired-ok -->
No. New PIXA is issued every block, at a yearly rate that started at about 9.8% and falls to 0.95% by about 2047 ([Issuance](../21-reference/chain-parameters.md#issuance)).

**What is PIXA worth?**
These pages quote no price. PIXA has traded since 2026-10-15, and most witnesses' price feeds read its markets ([Oracle and Price Feed](../05-pixa-supra/oracle-and-price-feed.md#how-the-feed-values-pixa)). The app's wallet values your tokens at the market price it reads from Pixa Markets, and shows that price ([Wallet Basics](../08-guides/wallet-basics.md#open-your-wallet)).

## Safety and control

**What happens if I lose my keys?**
Your recovery phrase recreates them, together with the password you set with it, if any, so keep the PDF backup offline ([Keys and Recovery](../08-guides/keys-and-recovery.md)). Account recovery, which reverses a theft of your owner key, has been possible on the chain since hardfork 30 on 2026-10-07 for owner-key changes made after that moment; the app has no screen for it yet ([why](../21-reference/chain-parameters.md#accounts-and-keys)).

**Who controls the chain?**
The witnesses whom stakeholders elect. Rule changes take effect only when enough witnesses run them ([Witnesses and DPoS](../07-governance/witnesses-and-dpos.md)).

**Can my account be blocked?**
From hardfork 32 (2026-12-31) yes, in two ways. If 17 of the 21 witnesses name an account on the same public list, it can no longer move value out, or it can no longer vote. No one can take its funds, and it can still post and receive. Your posts cannot be removed from the chain by anyone ([the two lists](../07-governance/hardfork-32.md#the-two-witness-lists)).

**Who controls the community fund?**
Stakeholders, through proposal votes. The fund's account has no keys ([Decentralized Pixa Fund](../07-governance/decentralized-pixa-fund.md)).

**What if the company behind Pixagram disappeared?**
The chain would keep running as long as witnesses produce blocks and nodes serve its data, and your artworks would stay in the chain's history. The software is open source, so anyone can run a node or build another app.

**Is Pixagram on Ethereum or Solana?**
No. It runs on its own chain, built from Hive's code, and does not integrate with either.

**Where do I report a security problem?**
Privately, to the maintainers. Never in a public post or issue ([Style Guide](../22-about/style-guide.md#security-and-disclosure)).
