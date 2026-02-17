# IRewardsAdapter

**Interface for reward distribution adapters**

The `IRewardsAdapter` interface defines the standard contract interface for distributing rewards within the Owl Smart Wallet ecosystem. Implementations of this interface enable custom reward distribution mechanisms—such as cashback programs, referral bonuses, or protocol incentives—to be integrated with the wallet system.

Reward adapters can be used to sponsor gas or distribute tokens to wallet users based on protocol-defined logic. The interface is intentionally minimal to allow flexibility in reward source, token type, and distribution rules.

---

## Functions

### distributeReward

Distributes rewards to a recipient address.

```solidity
function distributeReward(address recipient, uint256 amount) external;
```

**Parameters**

| Name        | Type      | Description                          |
|-------------|-----------|--------------------------------------|
| `recipient` | `address` | Address to receive the rewards       |
| `amount`    | `uint256` | Amount of rewards to distribute      |

**Usage Context**

- Called by authorized contracts (e.g., paymaster, factory, or protocol controller) to distribute rewards
- The implementation determines the token used (ETH, ERC-20, etc.) and the source of funds
- Typically invoked after certain user actions (wallet deployment, transactions, referrals)

**Access Control**

The implementing contract should enforce appropriate access control—only trusted addresses (e.g., the paymaster or factory) should be allowed to call this function.

---

### maxReward

Returns the maximum reward amount that can be distributed in a single call.

```solidity
function maxReward() external view returns (uint256);
```

**Returns**

| Name     | Type      | Description          |
|----------|-----------|----------------------|
| `<none>` | `uint256` | Maximum reward amount |

**Usage Context**

- Used by reward distributors to cap individual reward amounts
- Prevents excessive or malicious reward claims
- May vary based on available funds or protocol parameters

---

## Implementation Notes

- **Flexibility**: Implementations may distribute native ETH, ERC-20 tokens, or NFTs
- **Security**: Ensure proper access control and input validation in implementing contracts
- **Gas Efficiency**: Consider batching if distributing rewards to multiple recipients
- **Integration**: Commonly used with `WhitelistPaymaster` for gas sponsorship or post-transaction rewards