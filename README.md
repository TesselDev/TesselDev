<div align="center">

<img src="banner.png" alt="Tessel. Liquidity, placed exactly. Tile by tile." width="100%">

**Put liquidity exactly where you want it, or hold one simple share of a range.**

Bin pools, range pools and one router on Robinhood Chain.

<p>
  <a href="https://tessel.family"><img src="https://img.shields.io/badge/Site-tessel.family-f2c14e?style=flat-square&labelColor=100d0b&cacheSeconds=86400" alt="Site"></a>
  <a href="https://x.com/tesselfamily"><img src="https://img.shields.io/badge/X-tesselfamily-f2c14e?style=flat-square&labelColor=100d0b&cacheSeconds=86400&logo=x&logoColor=white" alt="X"></a>
  <img src="https://img.shields.io/badge/Robinhood_Chain-4663-f2c14e?style=flat-square&labelColor=100d0b&cacheSeconds=86400" alt="Robinhood Chain 4663">
  <a href="https://github.com/TesselDev/verify"><img src="https://img.shields.io/badge/bytecode-reproducible-f2c14e?style=flat-square&labelColor=100d0b&cacheSeconds=86400&logo=ethereum&logoColor=white" alt="Reproducible bytecode"></a>
  <a href="https://github.com/TesselDev/api"><img src="https://img.shields.io/badge/API-public-f2c14e?style=flat-square&labelColor=100d0b&cacheSeconds=86400" alt="Public API"></a>
</p>

</div>

---

Liquidity on Tessel sits in one of two shapes. A bin pool splits prices into small steps, and you choose which steps to
fill. A range pool keeps one range for everyone and gives you a token for your share. One router quotes both and sends each
swap down the route with the best output.

## How it works

<div align="center"><img src="flow.png" alt="Add liquidity, one router, fees to LPs" width="100%"></div>

## Two ways to provide liquidity

| | Bin pool | Range pool |
| --- | --- | --- |
| Shape | Your own price bins: spot, curve or bid-ask | One fixed range shared by every LP |
| Position | Shares in each bin | One ERC-20 token |
| Price inside | No slippage until the active bin runs out | Concentrated-liquidity math |
| Extra | A single bin works as a limit order | Collect fees without withdrawing |

## Fees

| Fee | WETH/USDG today | Limit in the contracts |
| --- | --- | --- |
| Bin pool swap | 0.125% base, plus a part that rises with recent volatility | 10% per swap |
| Range pool swap | 0.3% base | |
| Range launch fee | Starts at 5% and falls to the base fee over 1 hour | 10% |
| Protocol share | 20% of each fee; the rest stays with LPs | 50% |

## Contracts on Robinhood Chain (4663)

| Contract | Address | Role |
| --- | --- | --- |
| **TesselHub** | [`0x75F5CcF1891167a96f338A850E3D92DeB766f38c`](https://robinhoodchain.blockscout.com/address/0x75F5CcF1891167a96f338A850E3D92DeB766f38c) | Creates and registers pools, holds the fee presets |
| **TesselRouter** | [`0x546848869D85b6da9F2a062303d98552cd41b58a`](https://robinhoodchain.blockscout.com/address/0x546848869D85b6da9F2a062303d98552cd41b58a) | Swaps across registered pools and checks your minimum |
| **Bin pool WETH/USDG** | [`0xAC3D55a56A9cE35CF245bdba05524e26A5330f43`](https://robinhoodchain.blockscout.com/address/0xAC3D55a56A9cE35CF245bdba05524e26A5330f43) | Liquidity in price bins, 25 bps apart |
| **Range pool WETH/USDG** | [`0x72e9086865Db9d6DE10b91BE466b05575D57FD82`](https://robinhoodchain.blockscout.com/address/0x72e9086865Db9d6DE10b91BE466b05575D57FD82) | One fixed range with ERC-20 shares |
| **TesselPositions** | [`0xde4C15E7513bb06e50c508e1DcFa111590893ECe`](https://robinhoodchain.blockscout.com/address/0xde4C15E7513bb06e50c508e1DcFa111590893ECe) | Locks and vesting (coming soon in the app) |
| **TesselCharters** | [`0x80b023da132cefB5C035674C6AF478F7c841200D`](https://robinhoodchain.blockscout.com/address/0x80b023da132cefB5C035674C6AF478F7c841200D) | Limits for LP agents (coming soon in the app) |
| **TesselCredit** | [`0x62Eb12a0cA2a8fdF9A4d07EEB292e591468df60e`](https://robinhoodchain.blockscout.com/address/0x62Eb12a0cA2a8fdF9A4d07EEB292e591468df60e) | Loans against positions (coming soon in the app) |

Build [contracts](https://github.com/TesselDev/contracts) with its pinned compiler and the seven contracts above match the chain, metadata hash
included. [verify](https://github.com/TesselDev/verify) runs that comparison and checks how they link to each other.

## In your hands

- Your wallet signs every transaction; this site never holds your funds.
- The router keeps no tokens between transactions and calls only pools registered in the hub.
- A swap that would end below your minimum reverts.

## Building on Tessel

| Repository | What it holds |
| --- | --- |
| [contracts](https://github.com/TesselDev/contracts) | Solidity sources and the Foundry test suite |
| [interfaces](https://github.com/TesselDev/interfaces) | ABIs, addresses and TypeScript exports |
| [api](https://github.com/TesselDev/api) | Reference and examples for the public HTTP API |
| [docs](https://github.com/TesselDev/docs) | How bins, ranges, fees and the router work |
| [verify](https://github.com/TesselDev/verify) | One command that checks the deployment against the source |

---

<div align="center">

[tessel.family](https://tessel.family) · [@tesselfamily](https://x.com/tesselfamily)

Built on Robinhood Chain.

</div>
