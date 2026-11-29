# database-chain-dbc                                                                                                                         # Database Chain ($DBC) — ZK Layer-2 Arbitrage & Real-Yield DeFi Protocol

**Database Chain ($DBC)** is an app-specific Layer-2 financial architecture engineered for high-frequency flash-loan arbitrage routing, zero-friction entry, and sustainable real-yield staking in USDC/ETH.

## Core Tokenomics & Fee Architecture
- **Fixed Supply Cap:** 500,000,000 $DBC (Zero inflation)
- **Founder Allocation:** 20% (100,000,000 $DBC) locked in an on-chain vesting contract (6-month cliff, 24-month linear release)
- **Flash Loan Fee:** **0.00%** via `FlashLoanRouter.sol` to maximize automated arbitrage routing
- **Buy-Leg Swap Fee:** **0.00%** on `SimpleDEX.sol` (USDC/ETH -> $DBC)
- **Sell-Leg Swap Fee:** **0.10%** deducted in USDC/ETH ($DBC -> USDC/ETH):
  - **90%** distributed automatically to `$DBC` stakers in `StakingVault.sol` (Real Yield)
  - **10%** routed to buyback-and-burn reserves

## Live Sepolia Testnet Deployments
- **DBC Genesis Token:** `0xaD71CcC7947c4Fc7d9CFB374905d23392e97c27B`
- **SimpleDEX (AMM):** `0x9522AC3162a6182CA679Cb96F8f7AE10026e75c8`
- **FlashLoanRouter (0% Fee):** `0xCAd6d3d7665c09f568878aB2f93D21Ca6E06Daa3`
- **StakingVault (USDC Yield):** `0xBE0C044298CD1a0AfF6Ebf6ff3E4CF53EbE1f981`
- **FounderVesting (20% Lock):** `0xb7FE37eB1CCC20a3EF10f16b427a9e5e41500800`
