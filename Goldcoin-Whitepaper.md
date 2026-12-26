# Goldcoin Whitepaper

## Abstract

Goldcoin launched in 2013 with the ambition of creating the perfect form of money, starting from the original Bitcoin whitepaper and building improvements. For more than 13 years it ran on its own proof-of-work Layer 1 chain.

Today Goldcoin lives on Solana and Robinhood Chain. Swarm, our AI parity engine, works to keep GLC at the same price on every chain it supports. Different chains. Same Goldcoin.

The native Layer 1 chain is being retired. Holders have until January 1, 2028 to swap their L1 GLC for GLC on Solana.

## History

Goldcoin was launched on May 14th, 2013 on the bitcointalk.org forum.

It was originally forked from Feathercoin and then underwent several transformations. The final version of the chain is SegWit free, RBF free, and uses its own proprietary difficulty adjustment algorithm called Golden River. The network is protected by dual 51% defense systems that work together protecting the network from attack and harsh mining environments.

In 2026 Goldcoin launched on Solana and Robinhood Chain. Those chains brought liquidity, wallets, and users that the Layer 1 never had on its own. Keeping a standalone chain alive means maintaining a core client, Electrum servers, and exchange support for a network that sees very little use.

That cost is no longer justified, so Goldcoin is moving to the chains where people actually hold and trade it.

## Multi-Chain

Goldcoin exists as a token on Solana and Robinhood Chain, two of the largest smart contract ecosystems in operation.

There are official Goldcoin contracts on each chain:

- Solana V2: GLC282XmyaChfhgiZdwzX5EJMovvUbejG4RkkzZuiZQ8
  Token name reads "Goldcoin V2." V1 to V2 swaps are open until December 31. See V1 to V2 Swap.
- Solana V1: GLCzUtuEUJJRBozMrwH3BN5TEy2T7XftGH8TR3yNX5HH
  Token name reads "Goldcoin." Wallets in the snapshot can swap one for one into V2. V1 bought after the snapshot can't be swapped.
- Robinhood Chain V2: 0x3Be5596288F797e5C7e7ED1CE625b0DEe3590cAf
  Token name reads "Goldcoin V2." Old Robinhood GLC holders from the snapshot can swap one for one until January 1. See V1 to V2 Swap.
- Robinhood Chain (old): 0xaf0172ddea4ce60db3ebab05748a00b14fc8e433
  Token name reads "GOLDCOIN." Coins bought after the snapshot can't be swapped.

Any other token using the Goldcoin name is not affiliated with this project. Always check the full address before you buy.

More chains may be added over time. Each new chain joins Swarm once it is live.

## Supply

Goldcoin's total supply today is 2,075,338,181 GLC: 1,075,338,181 on Solana V2 and 1,000,000,000 on Robinhood Chain V2. No new coins are being added.

Satoshi fixed Bitcoin's supply because he couldn't find a fair way to adjust it without trusting someone. We think that may be solvable. Until it is, Goldcoin's supply is fixed, and nothing changes without public notice well ahead of time.

- Solana V2: 1,075,338,181 GLC.
  - 925,338,181 matches V1's supply and is held in the swap vault for V1 holders to swap one for one. See V1 to V2 Swap.
  - 150,000,000 is held in a separate reserve for the L1 swap. Whatever is not claimed when the L1 retires is burned.
  - V2 has a mint function, because cross-chain mint and burn needs it. It is held by a 2 of 3 Squads multisig. All three keys belong to the founder. It is not being used.
  - Multisig: `D7WbrH4GuegejdsS4fv25hc6xDW9wF1svBWwdAEHbjLt`
  - Swap vault: `AijS8hFQ56LZTaCsXPocZw27gLpaNapFyH2UhhXHAJcS`
  - L1 reserve: `AF8hpZT46hffnZYoCnQWqmPSCQV8mqQcF9NbwSvanMa4`
- Robinhood Chain V2: 1,000,000,000 GLC, matching the old Robinhood supply, held for old Robinhood holders to swap one for one.
  - Like Solana V2, it has a mint function for cross-chain mint and burn, held by a 2 of 3 Safe multisig. All three keys belong to the founder. It is not being used.
  - Safe: `0x1960e37935c213dF95DEe484266b01042A1D0922`
- Solana V1: 925,338,181 GLC. Fixed supply. No new coins can be minted. Being replaced by V2 through the swap, so it isn't counted in the total.
- Robinhood Chain (old): 1,000,000,000 GLC. Fixed supply. Being replaced by V2 through the swap, so it isn't counted in the total.
- Layer 1: maximum of 1,172,245,700 GLC. Exactly 1,000,000,000 GLC of the mined supply is locked in the treasury. Live total mined since genesis: https://chainz.cryptoid.info/glc/api.dws?q=totalcoins

Price trackers often show outdated Goldcoin supply figures. The numbers here and on each chain's explorer are the ones to trust.

## Swarm Mint and Burn

Buyers have favored Solana GLC, so Swarm keeps selling on Solana and buying on Robinhood Chain to hold one price. That drains its Solana inventory, and trading alone can't refill it.

Mint and burn moves supply instead. Swarm burns its own GLC on Robinhood Chain. Once that burn is final, the same amount is minted to Swarm on Solana. The total across both chains never goes up.

Only Swarm uses it. Holders never send coins to it, connect a wallet to it, or approve anything for it. Anyone asking you to is a scammer.

It is deployed on the main networks and paused. Not live yet. Full details: [Swarm Mint and Burn](https://github.com/goldcoin/wiki/wiki/Swarm-Mint-and-Burn-Whitepaper)

## V1 to V2 Swap

Holders on both chains can swap one for one into V2 at https://swap.goldcoinproject.org. That's the only official swap page. Pick Solana or Robinhood Chain there.

- Solana: only wallets in the V1 snapshot, taken December 17, can swap. Open until December 31.
- Robinhood Chain: only wallets in the snapshot taken at block 140,604,212 on December 17 can swap. Open until January 1.
- Don't move your old coins until you've swapped.
- After the swaps close, the old coins that were swapped in will be sold into the old pools. Part of what that brings in goes into the V2 pools, paired with unclaimed V2. The rest repays costs from the V2 launch. Any other unclaimed V2 stays where it is until we announce what happens to it.

## Layer 1 Retirement

Goldcoin will retire its native Layer 1 chain on January 1, 2028.

Before then, L1 holders can swap their coins for GLC on Solana through goldcoinproject.org. Swap details will be announced on the website and in the official Telegram group when swaps open.

Swaps are not open yet. Anyone offering you a swap before it is announced, or by private message, is not us.

After January 1, 2028, the project will no longer support the Layer 1 chain, its wallets, or its infrastructure.

## The Layer 1 Chain (2013 to 2027)

The specifications below describe the original Goldcoin chain.

### Network

The transaction capacity is 1,120 Tx/s with free and instant transactions. Confirmation target of each 32MB block is 160 seconds.

A small fee can be paid to gain miner priority in the event of heavy transaction traffic. 0-Conf is fully supported.

### Block Targets

- 2.5 minute block targets up till block 44,999
- 2 minute block targets thereafter
- 504 blocks per difficulty retarget up to block 44,999
- 60 blocks per difficulty retarget up to block 248,000
- Difficulty retargets each block thereafter

### Block Rewards

- Blocks 1 to 200 = 10,000 GLC
- Blocks 201 to 2,200 = 1,000 GLC
- Blocks 2,201 to 44,999 = 500 GLC
- Block 45,000 reward drops to 45 GLC
- Block 307,800 reward drops to 31 GLC
- Block 372,000 reward drops to 4 GLC
- Block 1,468,200 reward drops to 3 GLC

Reward is then reduced each year using the following formula: 50 divided by (1.1 + 0.49*every year thereafter)

- Total Blocks: 21,441,000
- Total Coins: 1,172,245,700

### Treasury

In September 2023, a superblock created a treasury on the Layer 1 chain. The treasury is part of the Total Coins figure above, not in addition to it.

In August 2026, one billion GLC from that treasury was locked using OP_CHECKLOCKTIMEVERIFY, a consensus rule that makes an output unspendable until a specified block height is reached. The treasury is split into 200 tranches of 5,000,000 GLC, each unlocking one year apart. Anyone running a node can verify the lock.

The treasury stays on the Layer 1. It will not be migrated, and those coins will never be spent. Before the first tranche unlocks, we will publish signed transactions that send every tranche to an unspendable output, so anyone can verify that commitment for themselves.

## Development Model

Goldcoin is developed by a small distributed team working alongside AI systems. This is not a marketing position. It is how Goldcoin's code is actually written, reviewed, and shipped, and we are transparent about the trajectory.

**Phase 1: AI-assisted development (2024 to 2025).** Human developers write the code. AI is used for research, review, and acceleration.

**Phase 2: AI-led development and release engineering (2026).** AI systems write and test the majority of new code. Humans set direction, approve designs, and hold the keys. Every change passes a human gate before it reaches production.

**Phase 3: AI-managed operations with minimal human oversight (2027).** Routine operations, including Swarm, are handled autonomously, with human involvement reserved for judgment and custody.

**Phase 4: Decentralized AI operations outside human control (Target 2028).** We are researching how Goldcoin's AI could run autonomously on an open network of independent nodes, so that no single person, company, or server controls it.

Goldcoin started from Satoshi's idea of taking the human thumb off the scale. This is that idea applied to AI. There is no node program, staking, or sign-up today. Anyone offering one is not us.

## How to Buy Goldcoin

Goldcoin lives on Solana and Robinhood Chain. The easiest way to buy and hold both is Phantom. One wallet, one account, both chains, with swapping built in.

1. Download [Phantom](https://phantom.com/).
2. Buy SOL in Phantom.
3. Open Swap. Under "You receive," pick the network you want, paste the Goldcoin contract address for that chain, and swap.

That's it. Phantom moves your funds between chains for you, so you don't need a bridge or a second app. You can swap GLC from one chain to the other the same way.

Robinhood Chain: 0x3Be5596288F797e5C7e7ED1CE625b0DEe3590cAf  
Solana: GLC282XmyaChfhgiZdwzX5EJMovvUbejG4RkkzZuiZQ8

Always paste the full address. Never search by name. Dozens of fake tokens use the Goldcoin name. Nobody from Goldcoin will message you privately to help you buy.

Liquidity is still small, so bigger trades move the price. Check the quote before you confirm.

## Conclusion

Goldcoin spent 13 years as a proof-of-work chain. Its next chapter is one currency across many chains, held together by an AI parity engine instead of a bridge.

Hold it on Solana or Robinhood Chain. It's the same Goldcoin.
