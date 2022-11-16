zAuction is a protocol for buying and selling zNS domains.

# How zAuction works

zAuction allows users to trade their zNS domains in two ways; by a potential buyer placing a bid for a domain (bidding), or a potential seller setting an asking price for a domain (buy now).
These two methods are called "bidding" or "buy now" respectively.

zAuction transfers payment tokens (ERC20) and the zNS Domain (NFT / ERC721) on behalf of the user and therefore requires that the user has approved zAuction to make the appropriate token transfers.

# Bidding

zAuction allows for "gas free bidding" by storing bids off-chain.
A buyer aka "a bidder" only needs to approve zAuction to transfer their ERC20 tokens once, then they may place as many bids as they wish for no additional gas cost.

## Placing a bid

Placing a bid involves the bidder signing a hash of a "bid message" which contains all the information about the bid they wish to make.

The bid message contains the following data:

|Name|Purpose|
|---|---|
|bidNonce|A unique identifier for a bid. The same bid nonce cannot be used more than once per user.|
|bid|The amount of tokens the bidder is bidding on this domain.|
|nftAddress|The address of the zNS Registrar which this domain exists inside of.|
|tokenId|The id of the domain, which is the same as the nft token id.|
|mindBid|This is a deprecated field, putting a `0` is acceptable.|
|startBlock|The first block which this bid is valid on.|
|expireBlock|The block which this bid is no longer valid on, ie. the block that this bid expires on|

Corresponding code of creating a bid can be found [here](https://github.com/zer0-os/zAuction/blob/f1d080a385ed2f32e3a4d5e4ea36a6efe806c532/contracts/Zauction.sol#L544).

Once the bid message is constructed, it is hashed and then signed by the bidder.
Upon being hashed it is stored in the zAuction database for future retrieval.

## Finding Bids

Bids are stored in the off-chain zAuction database.
When a user wants to finds bids, either for a domain they own, or one they wish to bid on, they request a list of bids from the zAuction database.

## Accepting a bid

If a user owns a domain which has bids on it, they may accept a bid, thus selling the domain for the number of tokens the bid is for.

Before a seller may accept a bid, they must approve the zAuction smart contract to transfer their zNS domains.

To accept a bid the seller calls an `acceptBid` function on the zAuction smart contract with the bid.
The smart contract verifies the integrity of the bid and then performs the transfer of assets; ERC20 tokens from buyer to seller, and domain from seller to buyer.

Royalties are taken care of during this process as well.

### Notes on the acceptance of bids

Once a bid has been accepted once, it cannot be accepted again.
This is due to the "bid nonce" contained inside of the bid being used, a bid nonce can only be accepted once.
Bid nonces are unique per account, so a bid from user A with a nonce of 10 will not interfere with a bid from user B with a nonce of 10.

## Cancelling a bid

Users can call a method on the zAuction smart contract to cancel a bid nonce, thus preventing a bid with that nonce from being accepted.
Naturally, they can only cancel their own bid nonces.

Smart contract method calls cost gas though, so a cheaper way to cancel a bid is to call the zAuction API, which will remove the bid from the database, effectively cancelling it since it is no longer retrievable.

### Potential attack vector

There is a potential attack vector in a user only cancelling their bid via API and not through the smart contract.
If an attacker were to save the victims bid, they could manually call the zAuction smart contract with the victims bid even though the victim cancelled the bid on the API.
This is because the API only removes the bid from the database, it doesn't cancel the bid nonce on the smart contract.

## Considerations

Bids are not invalidating when a domain is transferred from one user to another, nor are they invalidated when a trade occurs.
This means that if a domain is purchased from one user, the new owner is able to accept bids that were made for the domain when the previous owner held the domain.

# Buy Now

The buy now mechanism of zAuction allows for a user to set a "buy now" price of a domain.
A buy now price is a price which a buyer must pay to immediately gain ownership of a domain.

## Setting a buy now price

The seller must approve zAuction to transfer zNS domains on their behalf, and then call a method on the zAuction smart contract to set a buy now price.

## Purchasing a domain via buy now

The buyer must approve zAuction to transfer their ERC20 tokens, and then call a method on the zAuction smart contract to purchase the domain.

The smart contract will perform the transfer of assets and the buy now price is reset for the domain.

## Cancelling the buy now price of a domain

The seller of a domain may disable buy now by setting the buy now price to zero.
A price of zero means the domain is not for sale.

## Considerations

The buy now price of a domain is stored in the zAuction smart contract as a pairing of the price and the seller.
When the buy now price is set, the seller and price is recorded.
If the domain is transferred to a different owner, the buy now price is no longer valid since the recorded seller is different than the current owner.

# Royalties

There are two sets of royalty payments that occur on any domain sale, Minter and Network royalties.

## Minter Royalty

The minter of a zNS domain gets a `10%` royalty of the original bid amount.
This should be based on the royalty amount encoded inside of the zNS domain but it currently is not.

Reference code can be found [here](https://github.com/zer0-os/zAuction/blob/f1d080a385ed2f32e3a4d5e4ea36a6efe806c532/contracts/Zauction.sol#L524)

## Network Royalty

Network royalty, which is also called "top level domain" royalty is a royalty amount given to the owner of the network domain that the zNS domain exists inside of.
For example, `wilder.cats.meow` exists in the `wilder` network, so during the sale of `wilder.cats.meow` the owner of `wilder` gets the network royalty.

The network royalty amount can be configured by the owner of network domain.
The royalty amount cannot be greater than `10%`.

During the sale of zNS domain, the network owners gets `X%` royalty of the original bid amount.

# zAuction versions and history

zAuction has gone through many iterations and upgrades while being in production.

## Original zAuction (legacy)

The first version of zAuction was deployed as a non-upgradeable smart contract.
The requirement of new features being added required that a new, upgradeable, version of zAuction to be deployed.
Additionally, all existing bids needed to be backward compatible.

You may see references to a "legacy zAuction address" in things such as the zAuction SDK.
This is a reference to the original, non upgradeable, zAuction smart contract.

## zAuction V2

zAuction v2 is considered the first version of the upgradeable zAuction deployed on mainnet.

## zAuction v2.1

zAuction v2.1 introduced the concept of different payment tokens (ERC20) for different domains, based on which network a domain belonged to.

For example, the sale of the `wilder.cats.meow` domain would be in `WILD` tokens since it is in the `wilder` network.
The sale of `sky.birds.caw` would be in `AIR` tokens since it is in the `sky` network.

The owner of a network domain (`wilder`, `sky`) can choose which payment token sales would be in.
If no token is set for a network, the sale would be in `ZERO` tokens.

### Change of bid structure

For security reasons the structure of a bid had to be changed to include the address of the ERC20 payment token a bid was for.
This was done to prevent attacks which involved the network domain owner changing the bid token maliciously.

You can see reference code of creating a bid in this structure [here](https://github.com/zer0-os/zAuction/blob/f1d080a385ed2f32e3a4d5e4ea36a6efe806c532/contracts/Zauction.sol#L570)

Note that while this is zAuction v2.1, this was the v2 of the bid structure, thus the function is called createBidV2, and not createBidV2_1

### Backwards Compatibility

Since all previous zAuction bids still needed to be valid, the smart contract was upgraded to have two different "accept bid" methods. One for zAuction v2 bids, and one for zAuction v2.1+ bids.

The zAuction SDK determines which method to call automatically.

# zAuction Architecture

zAuction consists of three major components; the zAuction Smart Contract(s), the zAuction API, and the zAuction SDK.

![image](https://user-images.githubusercontent.com/3459787/202009591-5a0ad252-dccc-44bf-8ae9-4dd86d2aa886.png)

This documentation will only cover the smart contracts, and briefly cover the API.

## zAuction Smart Contracts

There are two zAuction smart contracts, the legacy contract and the current contract, as mentioned above.

![image](https://user-images.githubusercontent.com/3459787/202010640-fedfc6e7-5fb9-4f18-8ab8-3b78d084bfe6.png)

The SDK and API will route to the proper contract depending on if an old or new bid is being acted upon.

# Pitfalls and other considerations

## Technical Debt - Backwards Compatibility

The zAuction code base (contracts, API, SDK, Database schema) has become increasingly complex and has a fair amount of tech debt due to the requirement of backwards compatibility of original zAuction bids.
It would be wise to fully deprecate all v1 and v2 bids at a certain point, and refactor the code to not support those bids.

## Validity of bids

There is no mechanism to remove invalid bids from the zAuction database.
Bids can become invalid for a variety of reasons; they are accepted, they are cancelled on chain, the bidder revokes approval to zAuction, the bidder doesn't have enough tokens in their wallet.
The database provides a list of bids, but not a list of valid bids.

## Technical Debt - Deprecated Fields

There are fields in the bid structure, such as "minBid" which serve no purpose in the current version of zAuction.
The code can be simplified by removing them entirely. 

