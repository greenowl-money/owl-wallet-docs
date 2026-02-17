# Lendefi Markets MCP Server

The **Lendefi Markets MCP server** provides AI agents with tools to interact with the Lendefi lending protocol. It exposes read-only queries for factory configuration, market discovery, and position tracking, as well as calldata encoding utilities for creating markets and executing lending operations.

This server enables agents to autonomously:
- Query factory state and allowlisted assets
- Discover and inspect existing lending markets
- Encode transactions for market creation and DeFi operations (deposit, borrow, liquidate)
- Monitor user positions and vault liquidity

## Overview

Lendefi is a lending protocol with a factory-based architecture. Each market is created for a specific base asset and owner, and consists of:
- **Market Core** — Position management, collateral, borrowing, liquidations
- **Market Vault** — Liquidity pool, interest accrual, ERC-4626 shares
- **Assets Module** — Collateral asset registration and pricing
- **PoR Feed** — Proof-of-reserves oracle integration

The MCP server wraps on-chain reads and provides deterministic calldata encoding for all market operations.

---

## Available Tools

### Factory Management

| Tool | Description |
|------|-------------|
| `get_factory_state` | Fetch factory configuration, implementation addresses, and operational parameters |
| `get_minimum_initial_liquidity` | Check minimum liquidity required to create a market for a given base asset |
| `is_base_asset_allowed` | Verify if a base asset is allowlisted for market creation |
| `get_allowed_base_assets` | List all allowlisted base assets |
| `compute_market_id` | Calculate deterministic market ID from owner address and base asset |
| `encode_create_market_call` | Generate calldata for `LendefiMarketFactory.createMarket()` |
| `explain_create_flow` | Get detailed explanation of market creation requirements and flow |

### Market Information

| Tool | Description |
|------|-------------|
| `get_market_info` | Fetch market details (core, vault, assets module, PoR feed addresses) |
| `get_owner_markets` | List all markets owned by a specific address |
| `get_owner_base_assets` | Get all base assets used in an owner's markets |
| `is_market_active` | Check if a market is currently active |
| `get_market_contracts` | Resolve all contract addresses for a given market ID |

### Position Management

| Tool | Description |
|------|-------------|
| `get_user_positions` | Retrieve all lending positions for a user across markets |
| `get_position_summary` | Get detailed position metrics (collateral value, debt, health factor) |

### Vault Operations

| Tool | Description |
|------|-------------|
| `get_vault_state` | Query vault metrics (total liquidity, borrows, interest rate, utilization) |
| `encode_vault_deposit` | Encode calldata for depositing assets into vault |
| `encode_vault_mint` | Encode calldata for minting vault shares |
| `encode_vault_withdraw` | Encode calldata for withdrawing assets from vault |
| `encode_vault_redeem` | Encode calldata for redeeming vault shares |
| `encode_vault_flash_loan` | Encode calldata for flash loan request |
| `encode_vault_claim_reward` | Encode calldata for claiming vault rewards |

### Core Operations

| Tool | Description |
|------|-------------|
| `encode_core_deposit_liquidity` | Encode liquidity deposit into market core |
| `encode_core_mint_shares` | Encode shares minting in market core |
| `encode_core_redeem_shares` | Encode shares redemption in market core |
| `encode_core_withdraw_liquidity` | Encode liquidity withdrawal from market core |
| `encode_core_create_position` | Encode new position creation |
| `encode_core_supply_collateral` | Encode collateral supply to position |
| `encode_core_withdraw_collateral` | Encode collateral withdrawal from position |
| `encode_core_borrow` | Encode borrow operation against collateral |
| `encode_core_borrow_express` | Encode express borrow (supply native collateral + borrow in one tx) |
| `encode_core_repay` | Encode debt repayment |
| `encode_core_exit_position` | Encode position exit (repay all debt, withdraw all collateral) |
| `encode_core_liquidate` | Encode liquidation of undercollateralized position |

---

## Setup and Configuration

### Requirements

- **Node.js 18+**
- **RPC URL** for target network
- **Deployed LendefiMarketFactory address**

### Installation

```bash
cd mcp/lendefi-markets
npm install
```

### Environment Variables

| Variable | Description | Example |
|----------|-------------|---------|
| `RPC_URL` | Ethereum JSON-RPC endpoint | `https://eth-mainnet.g.alchemy.com/v2/...` |
| `LENDEFI_MARKET_FACTORY_ADDRESS` | Factory contract address | `0x1234...` |
| `EXPECTED_CHAIN_ID` | Chain ID for validation | `1` (Mainnet) |
| `RATE_LIMIT_RPS` | Max RPC requests per second | `20` |
| `CACHE_TTL_MS` | Cache time-to-live in milliseconds | `5000` |
| `MAX_CACHE_ENTRIES` | Maximum cached entries | `200` |

```bash
export RPC_URL="https://..."
export LENDEFI_MARKET_FACTORY_ADDRESS="0x..."
export EXPECTED_CHAIN_ID="1"
export RATE_LIMIT_RPS="20"
export CACHE_TTL_MS="5000"
export MAX_CACHE_ENTRIES="200"
```

### Running the Server

**Standard mode (stdio):**
```bash
npm run dev
```

**SSE/HTTP mode (Express server):**
```bash
npm run start:sse
```

**Production build:**
```bash
npm run build
npm start
```

### Development

```bash
npm run lint       # Run ESLint
npm run typecheck  # Run TypeScript type checking
```

---

## How AI Agents Use This Server

AI agents interact with the Lendefi Markets MCP server to autonomously manage lending positions. A typical agent workflow:

### 1. Discover Available Markets

```typescript
// Query factory for allowlisted assets
const assets = await use_mcp_tool({
  server_name: "lendefi",
  tool_name: "get_allowed_base_assets",
  arguments: {}
});

// Check if USDC is allowed
const isAllowed = await use_mcp_tool({
  server_name: "lendefi",
  tool_name: "is_base_asset_allowed",
  arguments: { baseAsset: "0xA0b86991c6218b36c1d19D4a2e9Eb0cE3606eB48" }
});
```

### 2. Create a New Market

```typescript
// Check minimum liquidity required
const minLiquidity = await use_mcp_tool({
  server_name: "lendefi",
  tool_name: "get_minimum_initial_liquidity",
  arguments: { baseAsset: "0xA0b86991c6218b36c1d19D4a2e9Eb0cE3606eB48" }
});

// Encode createMarket calldata
const calldata = await use_mcp_tool({
  server_name: "lendefi",
  tool_name: "encode_create_market_call",
  arguments: {
    owner: "0xAgentWallet...",
    baseAsset: "0xA0b86991c6218b36c1d19D4a2e9Eb0cE3606eB48",
    initialLiquidity: "1000000000" // 1000 USDC (6 decimals)
  }
});

// Agent submits transaction via owl-wallet MCP server
```

### 3. Supply Liquidity and Borrow

```typescript
// Get market contracts
const market = await use_mcp_tool({
  server_name: "lendefi",
  tool_name: "get_market_contracts",
  arguments: { marketId: "0x..." }
});

// Deposit liquidity to vault
const depositCalldata = await use_mcp_tool({
  server_name: "lendefi",
  tool_name: "encode_vault_deposit",
  arguments: {
    vaultAddress: market.vault,
    assets: "5000000000", // 5000 USDC
    receiver: "0xAgentWallet..."
  }
});

// Create position and borrow in one step (express borrow)
const borrowCalldata = await use_mcp_tool({
  server_name: "lendefi",
  tool_name: "encode_core_borrow_express",
  arguments: {
    coreAddress: market.core,
    collateralAsset: "0xWETH...",
    collateralAmount: "1000000000000000000", // 1 ETH
    borrowAmount: "2000000000", // 2000 USDC
    receiver: "0xAgentWallet..."
  }
});
```

### 4. Monitor Positions

```typescript
// Get all positions
const positions = await use_mcp_tool({
  server_name: "lendefi",
  tool_name: "get_user_positions",
  arguments: { user: "0xAgentWallet..." }
});

// Check position health
const summary = await use_mcp_tool({
  server_name: "lendefi",
  tool_name: "get_position_summary",
  arguments: {
    marketId: "0x...",
    positionId: "1"
  }
});

// If health factor < 1.2, repay debt or supply collateral
```

### 5. Execute Liquidations

```typescript
// Encode liquidation for underwater position
const liquidateCalldata = await use_mcp_tool({
  server_name: "lendefi",
  tool_name: "encode_core_liquidate",
  arguments: {
    coreAddress: market.core,
    positionId: "42",
    debtToCover: "1000000000", // 1000 USDC
    collateralAsset: "0xWETH..."
  }
});

// Agent executes via bundler with session key
```

---

## Important Constraints

- **Factory must be unpaused** — Check `get_factory_state` before creating markets
- **Base asset must be allowlisted** — Verify with `is_base_asset_allowed`
- **Initial liquidity approval required** — Agent must approve `LendefiMarketFactory` to spend `initialLiquidity` before calling `createMarket`
- **Collateral approval required** — Agent must approve market core to spend collateral tokens before supplying
- **Health factor monitoring** — Positions with health factor < 1.0 can be liquidated

---

## Integration with Owl Smart Wallet

The Lendefi MCP server is designed to work with the **owl-wallet** MCP server and **OpenClaw Agent**. A typical integration:

1. **Agent queries** Lendefi markets via `lendefi` tools
2. **Agent encodes** transaction calldata via `encode_*` tools
3. **Agent submits** transaction via `owl-wallet`'s `send_user_operation` tool
4. **Bundler relay** forwards UserOp to ERC-4337 bundler
5. **SmartWallet** executes transaction with session key or owner signature

This flow enables autonomous DeFi operations without exposing private keys or requiring manual approval for each transaction.