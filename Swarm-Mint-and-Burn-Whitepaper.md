# Swarm Mint and Burn

**Draft proposal for public review. Nothing in this paper is live.**
Version 0.1, December 14, 2026

This paper describes a design we have not built yet. We are publishing it early because that is how open source works. Read it, break it, and tell us where it is wrong. Building starts on testnets only after the design holds up to review.

## Abstract

Goldcoin trades on Solana and Robinhood Chain. Swarm, our AI parity engine, keeps GLC at the same price on both by selling where it is high and buying where it is low.

That works, but it is not sustainable. Buyers favor one chain, so Swarm's inventory on that chain drains and has to be refilled by hand. Trading alone cannot move supply from one chain to the other.

We propose a new version of GLC (V2) where Swarm can move supply between chains itself. It burns GLC on the chain with too much and mints the same amount on the chain with too little. Total supply never changes. No outside bridge or third-party framework is involved.

## The problem

Today each chain has its own fixed supply. When buyers favor Solana GLC, the Solana price rises above Robinhood. Swarm closes the gap by selling Solana GLC and buying Robinhood GLC. Every time it does, its Solana inventory shrinks and its Robinhood inventory grows.

Over Swarm's life we have refilled its Solana wallet with about 100 million GLC from the founder's own holdings. Even with no other selling, the Solana side runs out in a matter of months. When it does, parity breaks.

Refilling by buying Solana GLC on the open market pushes the price gap the wrong way. The only real fix is to move supply itself.

## The idea

Burn on one chain, mint the same amount on the other.

Example: Swarm holds 70 million GLC on Robinhood Chain and 20 million on Solana. It burns 25 million on Robinhood Chain. Once that burn is final, it mints 25 million on Solana. Swarm now holds about 45 million on each side.

- Total supply across both chains is unchanged.
- No trade touches either pool, so the price does not move.
- Nobody has to refill anything by hand.

Swarm still trades to close price gaps, exactly as it does today. Mint and burn only refills its inventory.

Burn and mint across chains is not new. Large stablecoins and many tokens use it. What we believe is new is an AI parity engine that rebalances its own coin this way, with no outside bridge.

## The one rule

**Total supply never changes.**

At V2 launch, the total supply across both chains is fixed and published. At any moment:

> Solana supply + Robinhood Chain supply + GLC burned and not yet minted = starting total supply

Anyone can check this. If it ever fails, the system stops. Everything below exists to protect this one rule.

## How it works

Each chain gets a V2 token and a small contract we call the **gate**. The gate is the only thing allowed to mint or burn V2 GLC. No person and no server key can mint directly.

### Step 1. Burn

Swarm sends GLC to the gate on the source chain and asks to move it to the other chain. The gate burns it and records a burn receipt: a unique number, the amount, and the destination chain.

### Step 2. Wait for finality

Nothing happens until the burn is final and cannot be undone. On Robinhood Chain that takes roughly 15 to 20 minutes. Solana is faster.

### Step 3. Attest

Several independent checkers, called **attesters**, each watch the source chain on their own. Each runs on separate infrastructure with its own key. When an attester sees the finalized burn, it signs a statement: this burn happened, with this number, for this amount, to this chain.

### Step 4. Mint

Swarm takes the signed statements to the gate on the destination chain. The gate mints only if every check passes:

- Enough attesters signed (for example, 3 of 5).
- That burn number has never been used before.
- The amount is within the daily mint cap.
- The destination is an approved Swarm inventory wallet.
- The system is not paused.

If any check fails, nothing is minted.

## Safety

At our size the biggest danger is not an attacker. It is our own bug: a mint that happens without a matching burn. So the limits live in the contracts, not just in Swarm's code.

- **No single key can mint.** Minting needs signatures from several independent attesters. Swarm alone cannot do it. The founder alone cannot do it.
- **Each burn is used once.** Burn numbers are tracked on chain. A replayed or duplicated attestation is rejected.
- **Daily mint cap.** A hard limit on how much the gate can mint per day. Even a total failure can only do limited damage before someone notices.
- **Mint only to Swarm.** At first, minted GLC can only go to approved Swarm wallets, not to arbitrary addresses. Users never touch the gate.
- **Independent supply watcher.** A separate service checks the one rule continuously. If supply is off by any amount, it pauses both gates.
- **Easy to stop, hard to restart.** Any attester or the supply watcher can pause the system. Unpausing, or changing any setting, needs a multisig and a public time delay, so every change is visible on chain before it takes effect.
- **Outside review.** We will not call this secure until it has been reviewed by people outside the project.

## Why not use an existing bridge framework

Frameworks like Chainlink CCIP and LayerZero exist for exactly this, and they are mature. We considered them.

We chose to build it ourselves because:

- It keeps the system fully under Goldcoin's own design, with no third party in the loop.
- Users never use it. Only Swarm moves coins, to its own wallets, which keeps the attack surface small.
- The project is small and early, which gives us time to build carefully, test in the open, and get it right before it carries real weight.

We know custom bridges are the most attacked code in crypto. That is why this paper is public before any code exists. Reviewers who think we should use a framework instead are welcome to make that case.

## What happens to V1

V1 GLC on each chain keeps trading, and the current Swarm keeps running on it, untouched, while V2 is built and tested.

When V2 is ready:

1. A one-for-one swap opens on each chain: send in V1, get V2 back. No deadline. No holder is forced or rushed.
2. Swarm moves to the V2 pools the same day the swap opens. V1 parity ends only once every holder has a way out.
3. V2 pools start small at the V1 price and grow over time.

Swap addresses will be announced only through official Goldcoin channels. Anyone offering a swap before then, or by private message, is not us.

## Build plan

1. **Design review.** This paper. Human review and AI review, as many rounds as it takes.
2. **Testnets.** Build on Solana devnet and Robinhood Chain testnet, where mistakes cost nothing.
3. **Break it on purpose.** Duplicate mints, replayed burns, burns that never finalize, crashed attesters, supply mismatches. Everything should stop cleanly.
4. **Quiet mainnet test.** V2 deployed with small pools and small amounts.
5. **Outside review.** Fix what it finds.
6. **Migration.** Open the swap.

More chains, including BNB Chain, join after V2 is live.

## Questions for reviewers

We want your help most on these:

1. Are attesters on separate infrastructure enough, or does the attester set itself become the weak point? How many, and who should run them?
2. What daily mint cap makes sense for a project this size?
3. Is restricting mints to Swarm wallets the right starting point, or should holders eventually be able to move GLC across chains themselves?
4. How should the gates handle a burn that is final on the source chain but never minted on the destination?
5. What is the best way to publish the supply check so anyone can verify it without trusting us?
6. Should the L1 swap reserve be part of V2's starting supply?
7. What did we miss?

## Status

Draft proposal. Nothing described here exists yet. Current Goldcoin on Solana and Robinhood Chain is V1, and the current Swarm trades only. Feedback is open in the Goldcoin Telegram development topic.