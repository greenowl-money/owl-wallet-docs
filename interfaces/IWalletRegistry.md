# IWalletRegistry

**Interface for wallet validation in the Owl Smart Wallet system**

`IWalletRegistry` is a minimal validation interface used by paymasters and other protocol components to verify whether a given address is a legitimate Owl Smart Wallet. Typically implemented by the `SmartWalletFactory`, this interface enables trustless wallet identification across the system.

## Overview

In the Owl Smart Wallet architecture, paymasters and other gatekeeping contracts need to verify that an address is an authentic wallet deployed by the official factory — not a malicious contract attempting to drain sponsorship funds.

The `IWalletRegistry` interface provides a single validation method that returns `true` for wallets deployed through the factory's CREATE2 mechanism, and `false` otherwise.

**Key Use Cases:**
- **Paymaster validation** — `WhitelistPaymaster` checks registry before sponsoring gas
- **Protocol gating** — Limit protocol access to verified wallets only
- **Anti-sybil** — Prevent unauthorized contracts from claiming wallet privileges

**Typical Implementation:**
The `SmartWalletFactory` maintains an internal registry of deployed wallets and implements this interface.

---

## Functions

### isValidWallet

```solidity
function isValidWallet(address wallet) external view returns (bool);
```

Validates whether a given address is a legitimate Owl Smart Wallet deployed by the factory.

**Parameters**

| Name | Type | Description |
|------|------|-------------|
| `wallet` | `address` | The wallet address to validate |

**Returns**

| Type | Description |
|------|-------------|
| `bool` | `true` if the wallet was deployed by the factory, `false` otherwise |

**Access Control:** Public view function (read-only)

**Usage Context:**

Called by paymasters before sponsoring gas for a `UserOperation`:

```typescript
// MCP server checks wallet validity before gas sponsorship
const isValid = await walletRegistry.isValidWallet(walletAddress);
if (!isValid) {
  throw new Error("Wallet not registered with factory");
}
```

**Security Note:** This function must be resistant to spoofing. Implementations should use cryptographically verifiable methods (e.g., CREATE2 address derivation checks) rather than simple address lists that could be manipulated.

---

## Implementation Notes

**Standard Implementation Pattern:**

```solidity
contract SmartWalletFactory is IWalletRegistry {
    mapping(address => bool) private _deployedWallets;
    
    function isValidWallet(address wallet) external view returns (bool) {
        return _deployedWallets[wallet];
    }
    
    function deployWallet(...) external returns (address) {
        address wallet = /* CREATE2 deployment */;
        _deployedWallets[wallet] = true;
        return wallet;
    }
}
```

**Alternative Verification:**
Some implementations may use CREATE2 address prediction instead of storage:

```solidity
function isValidWallet(address wallet) external view returns (bool) {
    // Recompute expected CREATE2 address and compare
    return wallet == predictWalletAddress(/* owner data */);
}
```

---

## Integration Examples

### Paymaster Integration

```solidity
contract WhitelistPaymaster {
    IWalletRegistry public immutable registry;
    
    function _validatePaymasterUserOp(
        UserOperation calldata userOp,
        bytes32,
        uint256
    ) internal view override returns (bytes memory, uint256) {
        require(
            registry.isValidWallet(userOp.sender),
            "Wallet not registered"
        );
        // ... continue validation
    }
}
```

### MCP Server Validation

```typescript
// Before submitting UserOp, verify wallet is registered
async function validateWallet(walletAddress: string): Promise<boolean> {
  const registry = new ethers.Contract(
    REGISTRY_ADDRESS,
    ["function isValidWallet(address) view returns (bool)"],
    provider
  );
  return await registry.isValidWallet(walletAddress);
}
```

---

## Security Considerations

| Risk | Mitigation |
|------|------------|
| **Registry manipulation** | Use immutable factory reference; validate at deployment |
| **Counterfeit registries** | Hardcode trusted registry address in paymasters |
| **Front-running** | Registry checks are view-only; no state modification risk |
| **Denial of service** | Gas-efficient validation; avoid unbounded loops |

---

**Related Contracts:**
- `SmartWalletFactory` — Primary implementation of this interface
- `WhitelistPaymaster` — Consumes this interface for wallet validation