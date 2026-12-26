# Swarm Mint and Burn

**Deployed on the main networks and paused. Not live yet.**
Version 0.2, December 23, 2026

This paper describes how Swarm will move GLC between Robinhood Chain and Solana. It replaces version 0.1, which was a proposal written before any code existed. The design got smaller and simpler once we built it.

## Abstract

Goldcoin trades on Solana and Robinhood Chain. Swarm, our AI parity engine, works to keep GLC at the same price on both by selling where it is high and buying where it is low.

Buyers have favored Solana, so Swarm's Solana inventory drains while its Robinhood inventory grows. Trading alone can't move supply from one chain to the other.

Mint and burn fixes that. Swarm burns its own GLC on Robinhood Chain and the same amount is minted to Swarm on Solana. Moving coins this way never adds to the total supply.

## The problem

When buyers favor Solana GLC, its price rises above Robinhood Chain. Swarm closes the gap by selling GLC on Solana and buying it on Robinhood Chain. Every time it does, it holds less on Solana and more on Robinhood Chain.

Before V2, we refilled Swarm's Solana wallet with about 100 million GLC from the founder's own holdings. That isn't sustainable. Buying GLC on Solana to refill it pushes the price gap the wrong way.

The real fix is to move supply itself.

## The idea

Burn on one chain. Mint the same amount on the other.

Example: Swarm burns 1,000,000 GLC on Robinhood Chain. Once that burn is final, 1,000,000 GLC is minted to Swarm's wallet on Solana.

- The total across both chains is the same as before.
- No trade touches either pool, so the move itself doesn't change the price.
- Swarm still trades to close price gaps, exactly as it does today. Mint and burn only refills its inventory.

It runs in one direction for now: Robinhood Chain to Solana. That's the direction Swarm needs. The other direction would be built and tested separately, if demand turns.

Burn and mint across chains is not new. Large stablecoins and many tokens use it. We are using it to refill an AI parity engine.

## The one rule

**A move never adds coins.**

Every mint must match one finalized burn of the same amount, and each burn can be used only once.

The total supply of V2 today is 2,075,338,181 GLC across both chains. Once mint and burn is live, this should hold at any moment:

> Solana V2 supply + Robinhood Chain V2 supply + burns not yet minted + coins holders burned themselves = the total when mint and burn was switched on

Anyone can read both supplies on chain. Holders can burn their own coins on either chain, so the total can go down. A move can't make it go up.

## The pieces

**The burn contract, on Robinhood Chain.** It burns Swarm's own GLC and records a permanent receipt with a number and an amount. It has no owner, can't be changed, and can't mint. It allows only one move at a time.

**The gate, on Solana.** A program that will hold the V2 mint authority. It mints only when its rules are met, and only to one Swarm wallet that is fixed in the program.

**The checker.** A separate service on its own server, with a different hosting company, its own keys, and its own data providers. It doesn't take Swarm's word for anything. It confirms each burn for itself before it signs.

**The watcher.** It matches every mint to a burn, one by one, and checks the total supply. If something doesn't match, it pauses the gate.

## How a move works

1. **Burn.** Swarm burns GLC on Robinhood Chain and the contract records the receipt.
2. **Wait.** Nothing happens until the burn is final and can't be undone. That usually takes about 15 minutes, but the rule is finality, not a timer.
3. **Check.** The checker looks up the burn on its own, using two data providers that must agree.
4. **Mint.** Swarm and the checker both sign the same transaction. The gate mints only if all of this is true:
   - Both signatures are there.
   - That burn number has never been used.
   - The amount is within the limits.
   - The gate isn't paused.

If any check fails, nothing is minted.

If something crashes after the burn, the system finds the receipt and finishes that move. It doesn't burn again.

## Limits

- 1,000,000 GLC per move.
- 2,000,000 GLC in any 24 hours.
- One move at a time.
- The first live move will be 10,000 GLC.

At our size the biggest danger is our own bug, so these limits are enforced by the code on chain. They keep the damage small if something goes wrong.

## Pausing and changes

The gate can be paused right away by Swarm, the checker, the watcher, or the founder.

Unpausing it, replacing its keys, or upgrading its code takes a vote by our Solana multisig, which has a 48 hour time lock. Those changes are visible on chain for 48 hours before they can take effect.

The same multisig can take the mint authority back from the gate, but only while the gate is paused and only after the same 48 hours.

## What you are trusting

A few things to know. Who holds the multisig keys is covered in the Supply section of the [Goldcoin Whitepaper](https://github.com/goldcoin/wiki/wiki/Goldcoin-Whitepaper).

- **There is no outside audit.** The code was written by AI and reviewed by a second AI. No outside firm has audited it and none is scheduled.
- **The Solana gate can be upgraded.** An upgrade could change the limits or the rules. It takes the multisig and the 48 hour wait.
- **Robinhood Chain still has a mint function outside this system.** That token's minter is permanently set to our Safe multisig, and the Safe has no time lock. Mint and burn doesn't use it. If it were ever used, the supply on chain would show it.

What you don't have to trust is the count. Every burn, every mint, and both supplies are public.

## Why not use an existing bridge framework

Chainlink CCIP and LayerZero exist for this and they are mature. We considered them and chose to build our own because:

- Only Swarm uses it, and only to its own wallet. That needs far less code than a public bridge.
- It keeps the system under Goldcoin's own design, with no third party in the loop.
- The limits are small, so we can learn while the stakes are low.

Custom bridges are some of the most attacked code in crypto. That's why this one does so little.

## Holders don't need to do anything

This is not a public bridge. Swarm is the only user. You never send coins to it, connect a wallet to it, or approve anything for it.

If anyone asks you to use Swarm mint and burn, or sends you a link to it, it's a scam.

This is also separate from the V1 to V2 swap. That swap is at https://swap.goldcoinproject.org and it has a closing date: December 31, 2026 for Solana and January 1, 2027 for Robinhood Chain. See the [Goldcoin Whitepaper](https://github.com/goldcoin/wiki/wiki/Goldcoin-Whitepaper) for details.

## Testing so far

The full system has run on Robinhood Chain testnet and Solana devnet, using test coins.

- Six burns, six matching mints.
- On the sixth, one of Swarm's services stopped right after the burn. We restarted it and the move finished with no second burn.
- We tested reused burns, missing signatures, amounts over the limit, and minting while paused. The gate refused them.

## What happens next

1. Done: the burn contract and the gate are deployed on the main networks, with the gate paused.
2. Under way: our multisig has approved moving the Solana V2 mint authority to the gate. It takes effect after the 48 hour time lock.
3. Next: a second multisig vote to unpause the gate, with the same 48 hour wait, and a final review before it runs.
4. Then one live move of 10,000 GLC, checked from both sides. After that, Swarm uses it within the limits above, and we watch it closely.

We'll add the contract addresses to this page when they are live.

## Status

Deployed on the main networks and paused. Not live yet. Swarm still refills its inventory without it.

Found a problem? Tell us in the Goldcoin Telegram development topic.
