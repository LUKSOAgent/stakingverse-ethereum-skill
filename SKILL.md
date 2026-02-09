---
name: stakingverse-ethereum
description: Stake ETH on StakeWise (Ethereum liquid staking). Use when the user wants to stake ETH, unstake ETH, or check staked positions on StakeWise V3 vaults. Supports state updates via keeper and harvest proofs from subgraph.
---

# StakeWise Ethereum Staking

Stake ETH on StakeWise V3 and receive osETH (liquid staking token).

## What This Skill Does

- **Stake ETH** → Receive osETH tokens
- **Unstake ETH** → Burn osETH for ETH
- **Check staked position** → View vault share
- **Monitor vault state** → Check if state update required

## StakeWise Details

- **Vault:** `0x8A93A876912c9F03F88Bc9114847cf5b63c89f56` (StakeWise branded vault)
- **osETH Token:** Liquid staking token
- **Keeper:** `0x6B5815467da09DaA7DC83Db21c9239d98Bb487b5`
- **Network:** Ethereum Mainnet

## Quick Start

```bash
# Stake ETH (handles state updates automatically)
node scripts/stake.js 0.1

# Check staked position
node scripts/position.js

# Unstake ETH
node scripts/unstake.js 0.05
```

## Key Concepts

### Staking Flow
StakeWise V3 requires keeper state updates before deposits when `isStateUpdateRequired() = true`.

**Simple approach:**
1. Query subgraph for harvest params
2. Call `updateStateAndDeposit()` with harvest proof data
3. Receive osETH tokens

**Harvest params include:**
- `rewardsRoot` - Merkle root of rewards
- `reward` - Accumulated rewards
- `unlockedMevReward` - MEV rewards  
- `proof[]` - Merkle proof array

### Subgraph URL
```
https://graphs.stakewise.io/mainnet-a/subgraphs/name/stakewise/prod
```

## Required Credentials

- `STAKEWISE_VAULT` - Vault address
- `KEEPER` - Keeper address for state updates
- `PRIVATE_KEY` - Controller private key
- `MY_ADDRESS` - Your EOA/UP address

## Scripts

- `scripts/stake.js` - Stake ETH (with automatic state update)
- `scripts/unstake.js` - Unstake ETH
- `scripts/position.js` - Check staked position
- `scripts/check-state.js` - Check if state update required
