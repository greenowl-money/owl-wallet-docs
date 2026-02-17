# IMorpho Interface

## Overview

**IMorpho** is the primary interface for interacting with the Morpho lending protocol. This interface provides access to Morpho's core market state functions, enabling read-only queries for positions, market data, and market parameters. The Owl Smart Wallet uses this interface through the **OwlLendingAdapter** to enable AI agents to query lending positions and market conditions before executing supply, borrow, withdraw, or repay operations.

This interface extends `IMorphoBase` and is designed for integration with Morpho's blue market system, which uses market IDs (`Id`) to reference specific lending markets.

**Key Use Cases:**
- Query user positions (supply/borrow balances) on specific markets
- Retrieve market state (total supply, total borrow, interest rates)
- Resolve market IDs to their underlying parameters (loan token, collateral token, oracle, LLLR, IRM)

**Security Note:** Several view functions return state that does not include accrued interest since the last update. Always account for pending interest when calculating actual balances.

---

## Functions

### position

```solidity
function position(Id id, address user) external view returns (Position memory p);
```

Returns the position state of a specific user on a given market.

**Parameters:**

| Parameter | Type | Description |
|-----------|------|-------------|
| `id` | `Id` | The unique identifier of the Morpho market |
| `user` | `address` | The address of the user whose position to query |

**Returns:**

| Type | Description |
|------|-------------|
| `Position` | Struct containing the user's supply shares, borrow shares, and collateral balance |

**Usage Context:**

AI agents use this function to check their current lending position before executing operations. For example, before withdrawing, an agent must verify it has sufficient supply shares.

**Security Warning:**

For the `feeRecipient` address, `p.supplyShares` does not include shares accrued since the last interest update. Use caution when calculating actual withdrawable amounts.

---

### market

```solidity
function market(Id id) external view returns (Market memory m);
```

Returns the current state of a specific Morpho market.

**Parameters:**

| Parameter | Type | Description |
|-----------|------|-------------|
| `id` | `Id` | The unique identifier of the Morpho market |

**Returns:**

| Type | Description |
|------|-------------|
| `Market` | Struct containing total supply assets, total borrow assets, total supply shares, total borrow shares, last update timestamp, and fee accumulator |

**Usage Context:**

AI agents query market state to:
- Check market liquidity before supplying or borrowing
- Monitor utilization rates
- Verify market health before entering positions

**Security Warnings:**

- `m.totalSupplyAssets` does not include accrued interest since the last interest accrual
- `m.totalBorrowAssets` does not include accrued interest since the last interest accrual  
- `m.totalSupplyShares` does not include shares accrued by `feeRecipient` since the last interest accrual

Always account for pending interest when making decisions based on this data.

---

### idToMarketParams

```solidity
function idToMarketParams(Id id) external view returns (MarketParams memory);
```

Returns the market parameters associated with a given market ID.

**Parameters:**

| Parameter | Type | Description |
|-----------|------|-------------|
| `id` | `Id` | The unique identifier of the Morpho market |

**Returns:**

| Type | Description |
|------|-------------|
| `MarketParams` | Struct containing loan token, collateral token, oracle address, LLLR (liquidation loan-to-value ratio), and IRM (interest rate model) address |

**Usage Context:**

This mapping enables Layer 2 cost optimization by allowing wrapper contracts to accept market IDs instead of full `MarketParams` structs in calldata, reducing transaction costs.

AI agents use this function to:
- Verify which tokens are used in a market before interacting
- Check oracle and IRM addresses for risk assessment
- Resolve human-readable market identifiers to on-chain parameters

**Note:**

While this mapping exists on-chain, Morpho's core contract does not use it internally. It is provided as a convenience for integrators and to enable calldata optimization patterns.

---

## Integration Notes

### For AI Agent Developers

When building MCP tools that interact with Morpho via the OwlLendingAdapter:

1. **Always query position state** before executing withdrawals or borrows to ensure sufficient balance
2. **Account for accrued interest** — the view functions return cached state, not real-time balances
3. **Use `idToMarketParams`** to resolve market IDs when displaying human-readable market information to users

### For Security Auditors

Key considerations:
- **Stale data risk:** View functions return last-updated state, not current state with accrued interest
- **Fee recipient edge case:** Supply shares for the fee recipient address do not include pending accrued fees
- **No write functions:** This is a read-only interface; actual market interactions occur via `IMorphoBase`

---

## Related Interfaces

- **IMorphoBase** — Core protocol functions (supply, borrow, withdraw, repay, liquidate)
- **OwlLendingAdapter** — Owl wallet's integration layer for Morpho interactions

---

*Contact: security@morpho.org*  
*Author: Morpho Labs*