# NFTs and Marketplace

> **Status: Live.** Minting, offering, buying and giving artworks as NFTs is part of hardfork 31, active since block 3,107,583 (2026-12-21 12:00 UTC) ([Hardfork 31](../07-governance/hardfork-31.md)). The Pixagram app has screens to mint, sell, buy and give them. Last updated 2026-12-28.

Pixagram already records each artwork on chain, with its author and its licence. From hardfork 31 the chain can also record who owns numbered copies of an artwork, and move a copy from one account to another against payment. This page says what exists today, what the chain does from hardfork 31, and what it deliberately leaves out.

## What exists today

| Element | State |
|---|---|
| The artwork's bytes, author and time, recorded on chain | **Live** ([Permanence and Provenance](../03-art-on-chain/permanence-and-provenance.md)) |
| A licence record with rights and a royalty percentage, in the post's metadata | **Live** as metadata; not enforced, and not what an NFT's royalty is read from |
| Escrow transfers with a third-party agent, inherited from Steem | **Live** on chain; not offered in the app, and not used by NFT sales |
| Minting a post as an NFT, offers, purchases, gifts | **Live** since hardfork 31, in the node since release 1.31 |
| An index of NFTs for applications: market summary, history, lists | **Live**, in Pixamind, which API nodes run since release 1.31.1 |
| The app's screens to mint, offer, buy and give | **Live** |

Owning the account that posted an artwork is not the same as owning the artwork as an asset. Until hardfork 31 the post belonged to its author's account and nothing about it could be passed to anyone else.

## What a post is and is not

The word "NFT" appears in the app and in the project's writing, so it is worth stating what the chain holds. A published artwork is a **post**: a `comment` operation signed by its author, carrying the image in its body and the author's metadata, including a licence record if the author chose one ([Operations Reference](../11-protocol-reference/operations-reference.md#content-and-voting), [Artwork Encoding Spec](../09-developers/artwork-encoding-spec.md)).

| A post is | A post is not |
|---|---|
| A permanent, dated, signed record that this account published these bytes | A token: there is no ownership record, no owner field, nothing that can be transferred |
| Editable by its author, who can mark it deleted in the app; the first version stays in its block | Transferable: the account can change hands, the post cannot leave the account |
| The bearer of a licence record, which states the author's terms in public | A sale, a contract or an enforcement of those terms; the chain reads none of them |
| Rewardable for 7 days through votes | Unique by any rule: the same image can be posted again by anyone, and nothing marks the copy ([PAPH](../15-search-and-indexing/paph.md)) |
| Readable by every program from the blocks | An asset in the sense of Hive-Engine or Ethereum tokens; the chain has no token standard |

The data model says the same from the other side: the chain knows posts; "artwork", "NFT", "licence" and "deleted" are readings of the metadata that the app and this documentation define ([Data Model](../11-protocol-reference/data-model.md#application-only-what-the-pixagram-app-defines)). The table above describes a post that has not been minted, which was every post until hardfork 31. Minting adds the ownership record the right-hand column says is missing; it changes nothing else about the post, except that the post can no longer be edited or deleted.

## From hardfork 31

An NFT is a root post that its author has minted. It is named by the post, `@author/permlink`, and exists in 1 to 10,000 numbered copies, called editions. Each copy has exactly one owner. One operation, `nft_operation`, carries every action, signed with the active key ([Operations Reference](../11-protocol-reference/operations-reference.md#nfts)). Prices, royalties and the mint fee are counted in PXS. PXS promises no price: a price of 50 PXS is 50 units of PXS, whatever they convert to ([PXS at a Glance](../05-pixa-supra/pxs-at-a-glance.md)).

### Minting

Only the author can mint a post, only a root post, and only once.

- **Copies.** The author chooses 1 to 10,000 copies. All of them belong to the author at first.
- **Fee.** Minting costs 1.000 PXS per copy, paid from the author's liquid PXS and burned.
- **Royalty.** The author sets a share of 0 to 25% of every later sale price.
- **Licence.** The author supplies the full text of the licence terms, up to 72 KiB. The chain keeps the text in the block that holds the mint, and its SHA-256 in its state.
- **Final.** Royalty and licence cannot be changed afterwards, the number of copies cannot be raised or lowered, and the chain refuses every later edit or deletion of the post. An NFT cannot be un-minted. **You cannot undo this.**

### Offers and purchases

- **An offer** is a fixed price in PXS on one copy, made by its owner, with an end date or none. The owner can replace it or withdraw it.
- **A purchase** takes the offer as it stands: the buyer names the asking price and pays it from liquid PXS. The copy changes owner in the same operation.
- **What a sale pays.** The author receives price × royalty, rounded down to 0.001 PXS, unless the author is the seller. The seller receives the rest. On a copy offered at 50.000 PXS with a royalty of 10%, the author receives 5.000 PXS and the seller 45.000 PXS. The chain takes nothing.

The chain never holds the buyer's money or the seller's copy. There is no escrow step, and a sale cannot be reversed.

### The reserve

The copies that never left the author and have no offer of their own form the **reserve**. Copy number 0 stands for it:

- the author offers copy 0 to put the whole reserve on sale at one price;
- each buyer of copy 0 receives the lowest-numbered copy still in the reserve, and the whole price goes to the author;
- the offer ends by itself when the last copy of the reserve is sold.

A mint of 10,000 copies therefore needs one offer, not 10,000. A copy the author offers on its own leaves the reserve, and returns to it if that offer is withdrawn.

### Gifts and burning

The owner can give a copy to another account. Nothing is paid, so no royalty is due, and any offer on the copy ends. A copy given to `null` is burned: it keeps its number, still counts among the copies of its NFT, and nobody can sign for it again.

### Restricted accounts, from hardfork 32

Since [hardfork 32](../07-governance/hardfork-32.md#the-two-witness-lists) (2026-12-31) an account on the witnesses' transfer blacklist cannot mint, offer, buy or give a copy. Its open offers stay visible but cannot be bought until the restriction ends, and it can still withdraw them. Royalties are still paid to it.

## What the chain does not do

| Not in the protocol | What follows |
|---|---|
| Auctions, bids, offers from buyers | Every sale is at the owner's asking price. |
| Prices in PIXA | Offers are in PXS only. |
| A fee on sales | The buyer's payment goes to the seller and the author. Only minting costs a fee. |
| Escrow, disputes, reversals | A purchase is final in the block that holds it. |
| A check that the minter made the work | Anyone can mint their own post, including a post that copies someone else's image. Nothing in the chain marks a copy ([PAPH](../15-search-and-indexing/paph.md) is a tool of the app and the indexer). |
| Enforcement of the licence | The chain stores the licence text and proves it was not changed. What it grants, and whether it is honoured, is a matter between the parties and the law that applies to them. |
| A royalty on gifts | A copy that is given pays no royalty, so a sale settled outside the chain escapes it. |

## Reading NFTs

**From the node** (`database_api`, from release 1.31 on): `get_nft_params` returns the limits and the fee per copy; `find_nfts` looks up NFTs or copies by id; `list_nfts` lists what an account minted; `list_nft_editions` lists the copies of an NFT or the copies an account owns. An NFT is written `@author/permlink/0` and its copy *N* `@author/permlink/N`.

**From the indexer** (`pixamind_nft`, on an API node that runs Pixamind): what a marketplace page needs in one call.

| Method | Returns |
|---|---|
| `get_nfts` | an NFT with its terms and market summary (copies, copies on sale, lowest price, the reserve and its offer, sales and volume), or one copy |
| `list_editions` | the copies of one NFT, in number order or cheapest first |
| `list_created` · `list_owned` | what an account minted, and what it holds |
| `list_market` | what can be bought now, most recent or cheapest first |
| `get_history` | mint, offers, sales, gifts and burns of an NFT, a copy or an account |
| `get_license` | the full licence text with its size and SHA-256 |

Every post the social API returns also carries `nft_minted`, true or false. The [JSON-RPC Surface](../12-api-reference/json-rpc.md#nfts) page says which node answers what.

## The earlier proposals

A December 2025 article by the project proposed a fee of 10% on first sales and 2.5% on resales, paid in PIXA and burned. Hardfork 31 adopts none of it: sales are priced in PXS, carry no fee, and the only burn is the mint fee. The questions this page listed as open until 2026-12 are answered by the release:

| Question | Answer in hardfork 31 |
|---|---|
| What is owned? | A numbered copy of a minted post. A minted post can no longer be edited or deleted, so what was minted is what is owned. |
| How does a sale settle? | In PXS, in one operation, with no escrow. |
| How do royalties work? | The author fixes 0 to 25% at minting, and the chain pays it on every sale the author does not make. The royalty percentage in a post's metadata is not read. |
| What does an owner receive? | The copy, recorded on chain. The licence text minted with the NFT states the author's terms; the chain does not enforce them. |
| How are copies of someone else's work handled? | They are not: the chain has no originality check. |
| What does it cost to use? | 1.000 PXS per copy to mint, burned. Every action draws on Resource Credits, like any operation. |

## Where the idea comes from

The idea goes back to Steem's first year:

- **2016.** Steem's early plan, "Steemit's Evil Plan for Cryptocurrency World Domination", put a marketplace as its second phase, after a currency.
- **Escrow.** Steem built escrow payments into its protocol, letting a third party release or return a payment. Its 2017 Bluepaper describes them, and Pixa inherits them.
- **2025.** The July 2025 edition of the Steem whitepaper describes "social commerce with escrow payments".

Steem built escrow, but never a marketplace. Pixagram's aim is to build one for a kind of good it can store completely: the artwork itself.

## Inherited → changed

| | Steem / Hive | Pixa |
|---|---|---|
| Marketplace | Proposed in 2016; on Hive, built by second-layer apps | In the protocol from hardfork 31: one operation, fixed prices in PXS |
| What a sale transfers | A token that refers to off-chain data | A numbered copy of an artwork whose bytes are on chain |
| Royalties | Set and enforced, if at all, by each application | Fixed at minting, at most 25%, paid by the chain |
| Escrow operations | Available | Available; not used by NFT sales |

## Sources

- **Code**, at tag `v1.31.1` of `pixagram-blockchain/pixacore`: the operation, [nft_operations.hpp](https://github.com/pixagram-blockchain/pixacore/blob/75e1cf0221289ecafad04ded7d7d94322ac9c780/libraries/protocol/include/hive/protocol/nft_operations.hpp); the limits and the fee, [config.hpp:340-349](https://github.com/pixagram-blockchain/pixacore/blob/75e1cf0221289ecafad04ded7d7d94322ac9c780/libraries/protocol/include/hive/protocol/config.hpp#L340-L349); what the chain accepts, [database_nft.cpp](https://github.com/pixagram-blockchain/pixacore/blob/75e1cf0221289ecafad04ded7d7d94322ac9c780/libraries/chain/database_nft.cpp); the refusal to edit or delete a minted post, [hive_evaluator_social.cpp:61-64](https://github.com/pixagram-blockchain/pixacore/blob/75e1cf0221289ecafad04ded7d7d94322ac9c780/libraries/chain/hive_evaluator_social.cpp#L61-L64) and [291-294](https://github.com/pixagram-blockchain/pixacore/blob/75e1cf0221289ecafad04ded7d7d94322ac9c780/libraries/chain/hive_evaluator_social.cpp#L291-L294); the reference of the operation, [`doc/devs/operations/37_nft.md`](https://github.com/pixagram-blockchain/pixacore/blob/75e1cf0221289ecafad04ded7d7d94322ac9c780/doc/devs/operations/37_nft.md).
- **Indexer**: [`docs/pixamind/NFT.md`](https://github.com/pixagram-blockchain/pixamind/blob/42507df/docs/pixamind/NFT.md) of `pixagram-blockchain/pixamind` at release 1.0.0.
- Roadmap: [Roadmap](../01-start-here/roadmap.md).
- Proposed fees and design direction: "How Pixagram Completes the Vision for Blockchain World Domination", LinkedIn, 2025-12-20.
- [Steemit's Evil Plan for Cryptocurrency World Domination](https://steemit.com/steem/@dan/steemit-s-evil-plan-for-cryptocurrency-world-domination), 2016-07-06.
- [Steem whitepaper](https://steem.com/steem-whitepaper.pdf), July 2025 edition: "Social Commerce with Escrow Payments"; [Steem Bluepaper](https://steem.com/steem-bluepaper.pdf) (2017): "Payments Through Escrow".
- **App**, read on 2026-12-28 in `pixagram-blockchain/pixagram-blockchain.github.io` at commit `0744a75`: [`PostNft.js`](https://github.com/pixagram-blockchain/pixagram-blockchain.github.io/blob/0744a75/src/js/components/PostNft.js), `MintNftDialog.js` and `NftActionDialog.js` mint, offer, buy and give. On 2026-12-12, at commit `674991c`, the app sent no `nft_operation` yet.
