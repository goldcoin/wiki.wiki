# Goldcoin Whitepaper

## Abstract

More than 10 years ago we founded Goldcoin with the ambition of creating the perfect form of money, based on the original Bitcoin whitepaper with added improvements.

Goldcoin has approximately 160X the network capacity of BTC with free and instant transactions. However, there was one fundamental flaw in the original whitepaper that we failed to recognize. It lacks a system for operational funding.

Goldcoin solves this with a treasury, and as of 2026 that treasury is no longer governed by policy. It is governed by consensus. One billion GLC is being locked directly in the chain, released on a fixed annual schedule that no person or team can accelerate.

Since its inception, Goldcoin has been dedicated to making the best overall currency. We feature 1,120 txs per second with free and instant transactions. This was accomplished by increasing the block interval and block size, and restoring 0-Conf with the removal of RBF.

The source code is 100% open-source and available on our GitHub repository.

---

## History

Goldcoin was launched on May 14th, 2013 on the bitcointalk.org forum. The creator is anonymous.

It was first forked from Feathercoin and then underwent several transformations. The current is SegWit free, RBF free, and uses its own proprietary difficulty adjustment algorithm called Golden River.

The network is protected by dual 51% defense systems that work together protecting the network from attack and harsh mining environments.

We are not bound by convention and believe that experimentation is the best path for finding the formula of perfect money.

---

## Network

The transaction capacity is 1,120 Tx/s with free and instant transactions. Confirmation target of each 32MB block is 160 seconds.

A small fee can be paid to gain miner priority in the event of heavy transaction traffic. 0-Conf is fully supported.

---

## Block Targets

- 2.5 minute block targets up till block 44,999
- 2 minute block targets thereafter
- 504 blocks per difficulty retarget up to block 44,999
- 60 blocks per difficulty retarget up to block 248,000
- Difficulty retargets each block thereafter

---

## Block Rewards

- Blocks 1 – 200 = 10,000 GLC
- Blocks 201 – 2,200 = 1,000 GLC
- Blocks 2,201 – 44,999 = 500 GLC
- Block 45,000 reward drops to 45 GLC
- Block 307,800 reward drops to 31 GLC
- Block 372,000 reward drops to 4 GLC
- Block 1,468,200 reward drops to 3 GLC

Reward is then reduced each year using the following formula: 50 divided by (1.1 + 0.49*every year thereafter)

- Total Blocks: 21,441,000
- Total Coins: 1,172,245,700

Block reward ends in year 2100. Transaction fees still apply.

---

## Treasury

The original Bitcoin protocol has no means by which to fund administration of the network. All proceeds are issued to miners who are focused on their own profitability. This causes the vast majority of pure PoW projects to ultimately fail.

In September of 2023, a superblock was created to fund the long-term operation of the network.

Beginning in 2026, one billion GLC from that superblock is being locked using OP_CHECKLOCKTIMEVERIFY, a consensus rule that makes an output unspendable until a specified block height is reached. The treasury is split into **200 tranches of 5,000,000 GLC**, each unlocking one year apart, spanning roughly two centuries.

This is not a budget policy. It is a protocol constraint. Every node on the network independently rejects any attempt to spend a tranche before its unlock height. No vote, no key, and no majority of the development team can release funds early. The schedule is published, the transaction is public, and anyone running a node can verify it.

Treasury funds are used to build reserves, secure talent, pay for exchange listings, fund research and development, and maintain the network of servers and websites that are vital to the currency's success.

---

## Multi-Chain

Goldcoin exists natively on its own Layer 1 proof-of-work chain. It also exists as a token on Solana, which extends Goldcoin's reach to the liquidity, tooling, and user base of one of the largest smart contract ecosystems in operation.

There is one canonical Solana mint. Any other token claiming to be Goldcoin on Solana is not affiliated with this project. The canonical contract address is published on the official website and pinned in the official Telegram group.

---

## The Bridge

The two chains are connected by a lock-and-mint bridge.

Sending native L1 GLC to the bridge locks those coins and releases an equal amount of the canonical Solana token. Sending Solana GLC back reverses the operation. Total supply across both chains never changes, and no new coins are ever created. The bridge moves supply between chains. It does not add to it.

Price parity between the two chains is a separate matter, and it is resolved by arbitrage rather than by decree. Any gap between the L1 and Solana price is an opportunity, and traders closing that gap is the mechanism by which the two markets converge.

To manage that convergence in an orderly way, the bridge launches with a transaction fee and a daily volume throttle. The throttle is a published floor that is raised, never lowered, as the price gap narrows. Each increase is announced. As the two markets approach parity, the constraint is relaxed and eventually removed.

The bridge is currently operating as a limited production pilot.

---

## Development Model

Goldcoin is developed by a small distributed team working alongside AI systems. This is not a marketing position. It is how the code in this repository is actually written, reviewed, and shipped, and we are transparent about the trajectory.

**Phase 1: AI-assisted development (2024 to 2025).** Human developers write the code. AI is used for research, review, and acceleration.

**Phase 2: AI-led development and release engineering (2026).** AI systems write and test the majority of new code. Humans set direction, approve designs, and hold the keys. Every change passes a human gate before it reaches production.

**Phase 3: AI-managed operations with minimal human oversight (2027 and beyond).** Routine operation of the network and its infrastructure is handled autonomously, with human involvement reserved for judgment and custody.

Humans remain accountable at every phase. The goal is not to remove people from Goldcoin. It is to let a small team operate at a scale that would otherwise require a large one.

---

## Conclusion

Goldcoin is a proof of work cryptocurrency with 160X the transaction capacity of Bitcoin. It features free and instant transactions. And, unlike other PoW currencies, Goldcoin has access to long-term funding through a treasury that is now enforced by the chain itself rather than by the promises of the people running it.

This creates a sustainable form of money in the form of digital cash that is free to use, mobile and NFC-payment ready, available on multiple chains, and with faster and greater network capacity than any leading competitor.
