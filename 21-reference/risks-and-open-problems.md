# Risks and Open Problems

> **Status: Live.** A register of the known risks to the network and of the problems its design leaves open, with the state of each on 2026-10-08, and of the price feed, the treasury and the witnesses on 2026-11-03; the rows on hardfork 31 were written on 2026-12-12, and those on PIXA's markets and the Big Mac reference on 2026-12-16. It changes when a risk does.

This page lists what could go wrong, how far each risk has gone, and what limits it, with a link to the page that explains it. Security vulnerabilities are handled under the [Style Guide's disclosure rule](../22-about/style-guide.md#security-and-disclosure): reported privately, and documented once fixed.

## PXS and the economy

PXS promises no price: nothing defends it, and no one owes its holder anything. The rows below are risks in the mechanism that converts it into PIXA, and in the economy that mechanism rests on.

| Risk | What could happen | Where it stands | What limits it | Details |
|---|---|---|---|---|
| What a PXS delivers can fall | Conversions settle 3.5 days after the request, at the median less the haircut, which falls toward zero below a collateral ratio of 7/3. PXS has no market and PIXA one thin market, so a holder may find no buyer at the value the median names. | Printing on, no haircut; no orders on the chain's own PIXA/PXS order book (2026-11-03) | Nothing defends it | [Haircut, Corridor and Settlement](../05-pixa-supra/haircut-corridor-and-settlement.md#the-haircut) |
| The median still rests on the placeholder | Every collateral ratio and threshold distance is still computed mostly from an assumed PIXA price. The witnesses' market readings ranged from 31.731 to 70.792 PIXA per PXS; once most scheduled witnesses read the market, the median and every ratio move to their middle within about two days. | Median 51.000 PIXA per PXS; 76 of its 84 samples are placeholder values, and 7 of 21 witnesses still publish one (2026-11-03) | Nothing: the medians delay a switch by about two days but do not soften it | [Oracle and Price Feed](../05-pixa-supra/oracle-and-price-feed.md#what-it-reads-today) |
| Thin markets for PIXA | The feed software reads two markets, an order book and a pool, and both are thin. Real orders or swaps that move one of them move every feed that reads it at once: the median across witnesses does not filter them, and only the 84-hour median delays them. When one market cannot be read, the feed rests on the other alone. | Coinstore's PIXA/USDT book had a spread of 103.2% and gave no fair value; the pool on Hive Engine held 1,907.593 WPIXA against 612.232 SWAP.HIVE, and every reading made with `bigmac-feed` rested on it (2026-12-16) | An order book's fair value cannot leave the spread, and a book wider than 25% is left out; the pool counts only while its bridge is open and covered; with both markets, the feed takes their average | [Oracle and Price Feed](../05-pixa-supra/oracle-and-price-feed.md#how-the-feed-values-pixa) |
| The treasury holds most PXS | PXS paid out of the treasury enters the debt ratio. If all of it were outside, the collateral ratio would be about 7.6 instead of about 155. | 248,363.319 PXS, 95.11% of all PXS (2026-11-03) | At most 1% of the fund a day, and only to proposals that stakeholders approve | [Haircut, Corridor and Settlement](../05-pixa-supra/haircut-corridor-and-settlement.md#where-the-network-stands) |
| The Big Mac reference | One good stands for purchasing power. Its price differs by country and changes in steps. Since `bigmac-feed` v1.4.0 the prices are a file in the feed's repository: a row is as good as its source and its date, and someone has to keep the file up. Local prices that witnesses declare cannot be checked on chain. | 70 rows: 4 read in the McDonald's app, 66 taken from The Economist's index of July 2026. A country without a row is priced at the median of its region (2026-12-16) | The median across witnesses; each row names a source that can be checked; the reference can be changed in the feed software | [Oracle and Price Feed](../05-pixa-supra/oracle-and-price-feed.md#where-the-big-mac-comes-from) |
| The design and the chain disagree | Readers of the design notes expect a corridor of 3 to 10, 21 witnesses and a basket; the chain enforces other thresholds, elects up to 21 witnesses with 1 required, and reads one good | Thresholds unchanged since genesis; 21 witnesses scheduled on 2026-11-03 | Every PXS page states the chain's numbers | [PXS at a Glance](../05-pixa-supra/pxs-at-a-glance.md#where-the-design-and-the-chain-differ) |
| Words that promise | Words that imply a peg or a stable value would invite reliance on a promise that does not exist | — | The wording rules | [Style Guide](../22-about/style-guide.md#writing-about-pxs) <!-- retired-ok --> |
| Sustainability of rewards and the fund | Issuance funds rewards, witnesses and the fund. If the network does not grow, it dilutes holders without drawing new participants; the fund shrinks while it pays more than it receives. | Rate 9.75% a year, issued exactly since hardfork 30 (about 11.3% before it); the fund shrinks by about 32 PXS a day while proposal 1 runs (2026-10-08) | The rate falls by 0.01 percentage points every 250,000 blocks; proposals need votes | [Supply, Inflation and Yield](../04-tokens-and-economy/supply-inflation-and-yield.md), [Decentralized Pixa Fund](../07-governance/decentralized-pixa-fund.md#proposals-on-2026-10-05) |
| Distribution of the allocations | Most stake has yet to reach users. How it reaches the market shapes PIXA's market value, and with it every PXS ratio. | 72.29% of stake in `pixa.rex` and `pixa.team` (2026-10-08) | The allocation accounts cannot vote; `pixa.rex` is to be distributed within 9 to 11 years of the TGE, a commitment the protocol does not enforce | [Genesis and Distribution](../04-tokens-and-economy/genesis-and-distribution.md#what-the-operator-has-committed-to) |

## Governance

| Risk | What could happen | Where it stands | What limits it | Details |
|---|---|---|---|---|
| Few voters | A handful of accounts elects every witness and sets the fund's threshold | 7 accounts voted for witnesses, five of them with stake, and the five largest holders held 93.00% of the stake outside the allocations (2026-10-08) | The 30-day delay on new stake; votes expire after a year; the allocations cannot vote | [Decentralization and Safeguards](../07-governance/decentralization-and-safeguards.md#the-figures-on-2026-10-08) |

## Technology

| Risk | What could happen | Where it stands | What limits it | Details |
|---|---|---|---|---|
| Dependence on Hive's code | Pixa must carry its own changes forward onto each new Hive release, or fall behind its fixes | Built on hived 1.28.7, now 1.30.0 with hardforks 29 and 30 | A short, documented list of Pixa changes | [Differences from Hive](../09-developers/differences-from-hive.md), [Protocol Upgrades](../07-governance/protocol-upgrades.md) |
| Tools that age | Libraries and services lag behind the chain or carry quirks | `@pixagram/dpixa` 1.5.4 needs workarounds; the public gateway rewrites some field names inside post text | Documented workarounds | [SDKs and Libraries](../09-developers/sdks-and-libraries.md#quirks-in-154), [Differences from Hive](../09-developers/differences-from-hive.md#known-issue-renames-inside-text) |
| Storage that only grows | Every artwork stays in the block log for good, so a full node's disk keeps growing | Artwork posts had a median body of about 26 kB in the first month; the largest was 497,479 bytes | Resource Credits price every byte; the block size is a witness vote | [Pixel Art On Chain](../03-art-on-chain/pixel-art-on-chain.md#how-large-an-artwork-can-be), [Run a Node](../10-node-operators/run-a-node.md#what-the-node-keeps) |
| Content that cannot be removed | Data published by mistake, personal data, or content unlawful somewhere stays in the history every full node keeps | — | Apps and indexers can hide content; the record cannot change | [Censorship Resilience and Moderation](../02-social-layer/censorship-resilience-and-moderation.md#what-the-chain-does-not-do), [Permanence and Provenance](../03-art-on-chain/permanence-and-provenance.md#permanence) |
| Account recovery is new | A stolen owner key can be recovered only if it was changed after hardfork 30; an owner change made before 2026-10-07 12:00 UTC left no record to recover from | Owner history recorded since block 949,330 | Keep the owner key offline; name a recovery partner | [Keys and Recovery](../08-guides/keys-and-recovery.md), [Chain Parameters](chain-parameters.md#accounts-and-keys) |
| No testnet | Every test transaction is real and permanent | — | Test with a small account | [Developer Quickstart](../09-developers/developer-quickstart.md#before-you-start) |

## Product and growth

| Risk | What could happen | Where it stands | What limits it | Details |
|---|---|---|---|---|
| A narrow medium | Pixel art draws a smaller audience than photography or video | 141 artworks published in the first month (2026-09-04 to 2026-10-04) | Blog posts and communities widen what members can publish | [Pixel Art On Chain](../03-art-on-chain/pixel-art-on-chain.md#why-pixel-art) |
| The network effect | A young network has few readers, so few rewards, so few reasons to join | 100 accounts (`condenser_api.get_account_count`, 2026-10-08); since hardfork 30 any account above 2.5 Pixa Power moves rewards, where before only 21 could | Free sign-up; stake reaches authors through rewards | [Voting and Curation](../02-social-layer/voting-and-curation.md#from-vote-to-rshares), [Decentralization and Safeguards](../07-governance/decentralization-and-safeguards.md) |
| Selling artworks is new and untried | The chain's NFT rules come with hardfork 31; the app has no screen for them, and nothing checks that a minter made the work | Dated 2026-12-21; no NFT exists yet | A purchase is one operation with no funds held by the chain; a minted post cannot be edited | [NFTs and Marketplace](../17-marketplace/nfts-and-marketplace.md#what-the-chain-does-not-do) |
| The new reward curve concentrates rewards | From hardfork 31 the most-voted posts are paid more and most posts less; a large holder voting for its own post is paid about one and a half times its share of the votes | Dated 2026-12-21; on the posts paid in the 15 days to 2026-12-08 the median post would be paid about half | A ceiling above which a vote counts once; downvotes | [Hardfork 31](../07-governance/hardfork-31.md#known-limits) |
| The hardfork needs 17 witnesses | Hardfork 31 applies only once 17 of the 21 scheduled witnesses run release 1.31; nodes left on 1.30.1 stop at that block | On 2026-12-12 all 21 ran 1.30.1 | With fewer than 17 the hardfork waits, and the chain goes on under today's rules | [Hardfork 31](../07-governance/hardfork-31.md#when-it-applies) |
| Dependence on the operator | The app, the account service and free sign-up rest on one operator, Pixa Rex S.A. | Sign-up is funded by a fund proposal until 2026-12-31 | The chain does not depend on the app; anyone can run a node or another app | [Who Does What](../01-start-here/who-does-what.md), [Roadmap](../01-start-here/roadmap.md) |

## Legal and regulatory

| Risk | What could happen | Where it stands | What limits it | Details |
|---|---|---|---|---|
| Changing rules on crypto-assets | Regulators may classify PIXA, Pixa Power or PXS differently from one another, and differently by jurisdiction; rules such as the EU's MiCA regulation continue to develop | These pages state no legal classification | — | The Regulatory Status page (planned) will hold the approved text; [Style Guide](../22-about/style-guide.md#tokens-rewards-and-money) |

## Open problems

| Problem | Why it is open | Where it is discussed |
|---|---|---|
| Leaving the placeholder | The `pixa-node-witness` repository dropped the placeholder on 2026-10-30, but seven of the 21 scheduled witnesses still published it on 2026-11-03. When the rest switch, and how the network absorbs the jump in every ratio, is not decided | [Oracle and Price Feed](../05-pixa-supra/oracle-and-price-feed.md#what-it-reads-today) |
| Independent readings of PIXA | The witnesses' Big Macs are independent, but every reading made with `bigmac-feed` reads the same two markets and, since v1.4.0, the same price file. The software accepts several markets (`--pair`), on the two venues it knows | [Oracle and Price Feed](../05-pixa-supra/oracle-and-price-feed.md#how-the-feed-values-pixa) |
| A basket beyond the Big Mac | The design notes name a coffee as well; nothing reads it, and nothing says who would decide | [Oracle and Price Feed](../05-pixa-supra/oracle-and-price-feed.md#the-feed-software) |
| Design and chain thresholds | Either a hardfork brings the corridor into the code, or the design adopts the chain's thresholds | [Haircut, Corridor and Settlement](../05-pixa-supra/haircut-corridor-and-settlement.md#corridor-and-thresholds-design-and-chain) |
| The treasury and the debt ratio | How PXS paid out by the fund should be planned against the print stop and the haircut | [Haircut, Corridor and Settlement](../05-pixa-supra/haircut-corridor-and-settlement.md#where-the-network-stands) |
| Measuring the Atlas | The chain counts PIXA and values PXS against it at the median; it cannot see how much a market would absorb | [The Four Components](../05-pixa-supra/the-four-components.md#atlas-the-collateral-base) |
| Originality of minted works | Hardfork 31 settles sales in PXS and fixes royalties at minting; it has no check that a minter made the work, and none is specified | [NFTs and Marketplace](../17-marketplace/nfts-and-marketplace.md#what-the-chain-does-not-do) |
| Who pays for history | Full nodes keep every artwork forever; nothing pays them for it directly | [Run an API Node](../10-node-operators/run-an-api-node.md#size-the-server) |
| Spreading stake and witnesses | The protocol separates powers; distributing stake, adding witnesses and finding voters is work outside it | [Decentralization and Safeguards](../07-governance/decentralization-and-safeguards.md#what-should-change-the-figures) |

## Sources

Each row links to the page that sources its figures. Figures dated 2026-10-08 were read at blocks 979,298 to 979,332 with `condenser_api.get_dynamic_global_properties`, `condenser_api.get_feed_history`, `condenser_api.get_accounts`, `condenser_api.get_order_book` and `condenser_api.get_account_count`; those dated 2026-10-06 at block 917,250.
