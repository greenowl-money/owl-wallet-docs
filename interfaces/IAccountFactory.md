# IAccountFactory

**Interface for ERC-4337 SmartWallet factory contract**

The `IAccountFactory` interface defines the standard API for deterministic smart wallet deployment in the Owl system. Factories implementing this interface enable:

- **Deterministic deployment** — wallets are deployed at predictable addresses using CREATE2
- **Factory-based tracking** — the factory maintains a registry of deployed wallets
- **ERC-4337 integration** — compatible with account abstraction bundlers and paymasters
- **AI agent onboarding** — agents can compute their wallet address before deployment

This interface is implemented by `SmartWalletFactory`, which deploys minimal proxies pointing to the canonical `SmartWallet` implementation.

---

## Functions

### createAccount

Creates a new smart wallet for a specified owner.

This function deploys a new wallet instance at a deterministic address. The wallet is immediately owned by the specified address and ready for use with ERC-4337 user operations.

**Usage by AI agents**: The MCP server calls this via bundler relay to deploy a wallet for a new agent. The agent can compute its address in advance using `getAddress()`.

```solidity
function createAccount(address owner, uint256 salt) external returns (address);
```

**Parameters**

| Name    | Type      | Description                                     |
|---------|-----------|------------------------------------------------|
| `owner` | `address` | The initial owner address of the smart wallet  |
| `salt`  | `uint256` | Additional entropy for deterministic addressing |

**Returns**

| Type      | Description                              |
|-----------|------------------------------------------|
| `address` | The address of the newly deployed wallet |

**Reverts**

- `WalletAlreadyExists` — if a wallet with this owner/salt combination already exists
- `InvalidUser` — if `owner` is the zero address
- `InvalidImplementation` — if the wallet implementation is not set

---

### getAddress

Computes the deterministic address where a wallet will be deployed.

Returns the CREATE2 address for a wallet with the given owner and salt. This address is guaranteed to match the actual deployment address if `createAccount()` is called with the same parameters.

**Usage by AI agents**: Agents compute their wallet address before deployment to receive initial funding or verify deployment status.

```solidity
function getAddress(address owner, uint256 salt) external view returns (address);
```

**Parameters**

| Name    | Type      | Description                                        |
|---------|-----------|---------------------------------------------------|
| `owner` | `address` | The owner address for the wallet                  |
| `salt`  | `uint256` | Additional entropy for deterministic addressing    |

**Returns**

| Type      | Description                                |
|-----------|--------------------------------------------|
| `address` | The computed address for the wallet        |

---

### isLendefiWallet

Checks whether a given address is a wallet deployed by this factory.

This is used for validation in paymasters, access control systems, and integrations that need to verify wallet authenticity.

**Usage by paymasters**: The `WhitelistPaymaster` calls this to verify a wallet is eligible for gas sponsorship.

```solidity
function isLendefiWallet(address wallet) external view returns (bool);
```

**Parameters**

| Name     | Type      | Description                      |
|----------|-----------|----------------------------------|
| `wallet` | `address` | The address to check             |

**Returns**

| Type   | Description                                                |
|--------|------------------------------------------------------------|
| `bool` | `true` if the wallet was deployed by this factory          |

---

### userToWallet

Retrieves the wallet address associated with a given user.

Maps a user address to their deployed wallet. Returns the zero address if no wallet has been deployed for this user.

```solidity
function userToWallet(address user) external view returns (address);
```

**Parameters**

| Name   | Type      | Description            |
|--------|-----------|------------------------|
| `user` | `address` | The user address       |

**Returns**

| Type      | Description                                              |
|-----------|----------------------------------------------------------|
| `address` | The wallet address, or zero address if none exists       |

---

## Errors

### InvalidUser

Thrown when an invalid user address is provided (e.g., zero address).

```solidity
error InvalidUser();
```

---

### WalletAlreadyExists

Thrown when attempting to create a wallet that has already been deployed.

```solidity
error WalletAlreadyExists();
```

---

### InvalidImplementation

Thrown when the wallet implementation address is invalid or not set.

```solidity
error InvalidImplementation();
```