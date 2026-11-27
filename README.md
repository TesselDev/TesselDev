<div align="center">

<img src="banner.svg" alt="Tessel" width="100%">

**Put liquidity exactly where you want it, or hold one simple share of a range.**

Two pool types and one router on Robinhood Chain.

<p>
  <a href="https://tessel.family"><img src="https://img.shields.io/badge/Site-tessel.family-f2c14e?style=flat-square&labelColor=120e0b" alt="Site"></a>
  <a href="https://x.com/tesselfamily"><img src="https://img.shields.io/badge/X-tesselfamily-f2c14e?style=flat-square&labelColor=120e0b" alt="X"></a>
  <img src="https://img.shields.io/badge/Chain-4663-f2c14e?style=flat-square&labelColor=120e0b" alt="Robinhood Chain 4663">
  <a href="https://github.com/TesselDev/api"><img src="https://img.shields.io/badge/API-public-f2c14e?style=flat-square&labelColor=120e0b" alt="Public API"></a>
</p>

</div>

---

## How a swap works

<div align="center"><img src="flow.svg" alt="Wallet, router, pools" width="100%"></div>

The route is found off chain, quoted across bin and range pools, and executed by the router, which reverts the swap if the
output ends below your minimum.

## Two ways to provide liquidity

| | Bin pools | Range pools |
| --- | --- | --- |
| Shape | You pick price bins: spot, curve or bid-ask | One fixed range shared by every LP |
| Position | Shares per bin | One ERC-20 token |
| Fee | Base plus a part that follows recent volatility | Launch fee falling to a base fee |
| Extra | A single bin works as a limit order | Collect fees without withdrawing |

## Repositories

| Repository | What it holds |
| --- | --- |
| [contracts](https://github.com/TesselDev/contracts) | Solidity source and tests, with the deployed addresses |
| [interfaces](https://github.com/TesselDev/interfaces) | ABIs and TypeScript exports |
| [api](https://github.com/TesselDev/api) | Public HTTP API and examples |
| [docs](https://github.com/TesselDev/docs) | How pools, fees and the router work |
| [verify](https://github.com/TesselDev/verify) | One command that checks the deployment against the source |

Your wallet signs every transaction; this site never holds your funds.
