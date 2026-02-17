# SessionKeyManager

**Author:** Lendefi Labs  
**Security Contact:** security@lendefimarkets.com

## Overview

The `SessionKeyManager` is an abstract contract that provides **time-limited, scope-restricted session key management** for AI-operated smart wallets. Session keys enable autonomous agent operation without exposing the main wallet owner key, making them essential for agentic workflows where an AI agent needs to execute transactions on behalf of the user within predefined constraints.

**Key capabilities:**
- **Dual signature support:** Traditional ECDSA (secp256k1) keys and P256 (secp256r1) passkeys for WebAuthn, Apple/Google Secure Enclave, and FIDO2 devices
- **Time-bounded validity:** Sessions are active only between `validAfter` and `validUntil` timestamps
- **Target contract restrictions:** Whitelist specific contract addresses the session can interact with
- **Function selector restrictions:** Limit which functions on target contracts can be called
- **Spending limits:** Per-transaction and cumulative ETH value caps
- **Call count limits:** Maximum number of transactions allowed
- **Immediate revocation:** Owner can revoke a session at any time
- **Sensitive function protection:** Built-in safeguards prevent session keys from calling critical wallet functions (owner changes, guardian management, etc.)

This contract is designed to be inherited by the `SmartWallet` contract and integrated with MCP servers for AI agent operation.

---

## Use Cases

- **AI agents** using the `owl-wallet` MCP server to execute DeFi operations with scoped permissions
- **Temporary delegations** to third-party services (e.g., trading bots, portfolio managers)
- **Multi-step workflows** where an agent needs limited autonomy for a specific duration
- **Passkey-based mobile integrations** using device secure enclaves for transaction signing

---

## Constants

| Name | Type | Value | Description |
|------|------|-------|-------------|
| `SESSION_KEY_ECDSA` | `bytes4` | `0x00000001` | Signature prefix for ECDSA session keys |
| `SESSION_KEY_P256` | `bytes4` | `0x00000002` | Signature prefix for P256/Passkey session keys |
| `MAX_SESSION_DURATION` | `uint48` | `30 days` | Maximum allowed session duration |
| `MAX_TARGETS_PER_SESSION` | `uint256` | `10` | Maximum number of allowed target contracts per session |
| `MAX_SELECTORS_PER_SESSION` | `uint256` | `20` | Maximum number of allowed function selectors per session |

---

## Core Functions

### createSessionEcdsa

Create a new ECDSA session key (traditional Ethereum key).

```solidity
function createSessionEcdsa(SessionConfigEcdsa calldata config) external virtual
```

**Parameters:**

| Name | Type | Description |
|------|------|-------------|
| `config` | `SessionConfigEcdsa` | The session key configuration including key address, validity window, limits, and permissions |

**Access:** Must be called by the wallet owner (enforced via `_requireOwner()`)

**Events:** Emits `SessionCreatedECDSA`

**Usage:** An AI agent operator (e.g., via MCP server) calls this to grant a session key permission to execute specific operations. The session key can then sign `UserOperations` on behalf of the wallet within the defined constraints.

---

### createSessionP256

Create a new P256/Passkey session key (WebAuthn, FIDO2, Secure Enclave).

```solidity
function createSessionP256(SessionConfigP256 calldata config) external virtual
```

**Parameters:**

| Name | Type | Description |
|------|------|-------------|
| `config` | `SessionConfigP256` | The session key configuration with P256 public key coordinates (keyX, keyY), validity window, limits, and permissions |

**Access:** Must be called by the wallet owner

**Events:** Emits `SessionCreatedP256`

**Usage:** Used for passkey-based integrations where the private key is stored in a device's secure enclave. The P256 public key coordinates uniquely identify the session.

---

### revokeSessionEcdsa

Revoke an ECDSA session key immediately.

```solidity
function revokeSessionEcdsa(address sessionKey) external virtual
```

**Parameters:**

| Name | Type | Description |
|------|------|-------------|
| `sessionKey` | `address` | The ECDSA session key address to revoke |

**Access:** Must be called by the wallet owner

**Events:** Emits `SessionRevokedECDSA`

---

### revokeSessionP256

Revoke a P256/Passkey session key immediately.

```solidity
function revokeSessionP256(bytes32 keyX, bytes32 keyY) external virtual
```

**Parameters:**

| Name | Type | Description |
|------|------|-------------|
| `keyX` | `bytes32` | The P256 public key X coordinate |
| `keyY` | `bytes32` | The P256 public key Y coordinate |

**Access:** Must be called by the wallet owner

**Events:** Emits `SessionRevokedP256`

---

### createSession

Alias for `createSessionEcdsa` (backward compatibility).

```solidity
function createSession(SessionConfigEcdsa calldata config) external virtual
```

---

### revokeSession

Alias for `revokeSessionEcdsa` (backward compatibility).

```solidity
function revokeSession(address sessionKey) external virtual
```

---

## Query Functions

### isValidSessionEcdsa

Check if an ECDSA session key is currently valid.

```solidity
function isValidSessionEcdsa(address sessionKey) external view returns (bool)
```

**Parameters:**

| Name | Type | Description |
|------|------|-------------|
| `sessionKey` | `address` | The session key to check |

**Returns:**

| Type | Description |
|------|-------------|
| `bool` | `true` if the session exists, is not revoked, and is within its validity window |

---

### isValidSessionP256

Check if a P256 session key is currently valid.

```solidity
function isValidSessionP256(bytes32 keyX, bytes32 keyY) external view returns (bool)
```

**Parameters:**

| Name | Type | Description |
|------|------|-------------|
| `keyX` | `bytes32` | The P256 public key X coordinate |
| `keyY` | `bytes32` | The P256 public key Y coordinate |

**Returns:**

| Type | Description |
|------|-------------|
| `bool` | `true` if the session exists, is not revoked, and is within its validity window |

---

### getSessionEcdsa

Get ECDSA session key information.

```solidity
function getSessionEcdsa(address sessionKey)
    external
    view
    returns (
        address key,
        uint48 validAfter,
        uint48 validUntil,
        uint128 maxValuePerTx,
        uint128 maxValueTotal,
        uint128 valueUsed,
        uint64 maxCalls,
        uint64 callsUsed,
        bool revoked
    )
```

**Parameters:**

| Name | Type | Description |
|------|------|-------------|
| `sessionKey` | `address` | The session key address |

**Returns:**

| Name | Type | Description |
|------|------|-------------|
| `key` | `address` | The ECDSA session key address |
| `validAfter` | `uint48` | Timestamp when the session becomes valid |
| `validUntil` | `uint48` | Timestamp when the session expires |
| `maxValuePerTx` | `uint128` | Maximum ETH per transaction (0 = no limit) |
| `maxValueTotal` | `uint128` | Maximum total ETH (0 = no limit) |
| `valueUsed` | `uint128` | Running total of ETH used |
| `maxCalls` | `uint64` | Maximum number of calls (0 = unlimited) |
| `callsUsed` | `uint64` | Running count of calls |
| `revoked` | `bool` | Whether the session is revoked |

---

### getSessionP256

Get P256 session key information.

```solidity
function getSessionP256(bytes32 keyX, bytes32 keyY)
    external
    view
    returns (
        bytes32 storedKeyX,
        bytes32 storedKeyY,
        uint48 validAfter,
        uint48 validUntil,
        uint128 maxValuePerTx,
        uint128 maxValueTotal,
        uint128 valueUsed,
        uint64 maxCalls,
        uint64 callsUsed,
        bool revoked
    )
```

**Parameters:**

| Name | Type | Description |
|------|------|-------------|
| `keyX` | `bytes32` | The P256 public key X coordinate |
| `keyY` | `bytes32` | The P256 public key Y coordinate |

**Returns:**

| Name | Type | Description |
|------|------|-------------|
| `storedKeyX` | `bytes32` | The stored P256 public key X coordinate |
| `storedKeyY` | `bytes32` | The stored P256 public key Y coordinate |
| `validAfter` | `uint48` | Timestamp when the session becomes valid |
| `validUntil` | `uint48` | Timestamp when the session expires |
| `maxValuePerTx` | `uint128` | Maximum ETH per transaction (0 = no limit) |
| `maxValueTotal` | `uint128` | Maximum total ETH (0 = no limit) |
| `valueUsed` | `uint128` | Running total of ETH used |
| `maxCalls` | `uint64` | Maximum number of calls (0 = unlimited) |
| `callsUsed` | `uint64` | Running count of calls |
| `revoked` | `bool` | Whether the session is revoked |

---

### getSessionPermissionsEcdsa

Get ECDSA session permissions.

```solidity
function getSessionPermissionsEcdsa(address sessionKey)
    external
    view
    returns (address[] memory allowedTargets, bytes4[] memory allowedSelectors)
```

**Parameters:**

| Name | Type | Description |
|------|------|-------------|
| `sessionKey` | `address` | The session key address |

**Returns:**

| Name | Type | Description |
|------|------|-------------|
| `allowedTargets` | `address[]` | Array of allowed target contract addresses |
| `allowedSelectors` | `bytes4[]` | Array of allowed function selectors |

---

### getSessionPermissionsP256

Get P256 session permissions.

```solidity
function getSessionPermissionsP256(bytes32 keyX, bytes32 keyY)
    external
    view
    returns (address[] memory allowedTargets, bytes4[] memory allowedSelectors)
```

**Parameters:**

| Name | Type | Description |
|------|------|-------------|
| `keyX` | `bytes32` | The P256 public key X coordinate |
| `keyY` | `bytes32` | The P256 public key Y coordinate |

**Returns:**

| Name | Type | Description |
|------|------|-------------|
| `allowedTargets` | `address[]` | Array of allowed target contract addresses |
| `allowedSelectors` | `bytes4[]` | Array of allowed function selectors |

---

### isValidSession

Alias for `isValidSessionEcdsa` (backward compatibility).

```solidity
function isValidSession(address sessionKey) external view returns (bool)
```

---

## Internal Validation Functions

These functions are used internally by the `SmartWallet` contract during `UserOperation` validation.

### \_validateSessionKeySignature

Validate a session key signature for a `UserOperation`. Supports both ECDSA and P256 signatures based on the 4-byte prefix.

```solidity
function _validateSessionKeySignature(
    bytes32 userOpHash,
    bytes calldata signature,
    bytes calldata callData
) internal returns (uint256 validationData)
```

**Parameters:**

| Name | Type | Description |
|------|------|-------------|
| `userOpHash` | `bytes32` | The hash of the UserOperation |
| `signature` | `bytes` | The signature bytes (format: `[4-byte prefix][key identifier][signature data]`) |
| `callData` | `bytes` | The call data of the UserOperation |

**Returns:**

| Name | Type | Description |
|------|------|-------------|
| `validationData` | `uint256` | Packed validation data for ERC-4337 (includes `validAfter` and `validUntil` timestamps) |

**Signature Formats:**

- **ECDSA:** `[SESSION_KEY_ECDSA (4 bytes)][session key address (20 bytes)][ECDSA signature (65 bytes)]`
- **P256:** `[SESSION_KEY_P256 (4 bytes)][keyX (32 bytes)][keyY (32 bytes)][P256 signature (64 bytes: r, s)]`

**Security checks enforced:**
- Session must exist and be active (not revoked, within validity window)
- Target contract must be in the session's allowed targets list
- Function selector must be in the session's allowed selectors list
- ETH value must not exceed per-transaction or total limits
- Call count must not exceed maximum allowed calls
- Sensitive functions (e.g., `addOwner`, `removeOwner`, `upgrade`) are blocked
- Cannot target the wallet contract itself

---

## Events

### SessionCreatedECDSA

Emitted when an ECDSA session key is created.

```solidity
event SessionCreatedECDSA(
    address indexed sessionKey,
    uint48 validAfter,
    uint48 validUntil,
    bytes32 permissionsHash
)
```

| Parameter | Type | Description |
|-----------|------|-------------|
| `sessionKey` | `address` | The ECDSA session key address |
| `validAfter` | `uint48` | Timestamp when the session becomes valid |
| `validUntil` | `uint48` | Timestamp when the session expires |
| `permissionsHash` | `bytes32` | Hash of the allowed targets and selectors |

---

### SessionCreatedP256

Emitted when a P256/Passkey session key is created.

```solidity
event SessionCreatedP256(
    bytes32 indexed keyHash,
    bytes32 keyX,
    bytes32 keyY,
    uint48 validAfter,
    uint48 validUntil,
    bytes32 permissionsHash
)
```

| Parameter | Type | Description |
|-----------|------|-------------|
| `keyHash` | `bytes32` | Hash of the P256 public key coordinates |
| `keyX` | `bytes32` | P256 public key X coordinate |
| `keyY` | `bytes32` | P256 public key Y coordinate |
| `validAfter` | `uint48` | Timestamp when the session becomes valid |
| `validUntil` | `uint48` | Timestamp when the session expires |
| `permissionsHash` | `bytes32` | Hash of the allowed targets and selectors |

---

### SessionRevokedECDSA

Emitted when an ECDSA session key is revoked.

```solidity
event SessionRevokedECDSA(address indexed sessionKey)
```

| Parameter | Type | Description |
|-----------|------|-------------|
| `sessionKey` | `address` | The ECDSA session key address that was revoked |

---

### SessionRevokedP256

Emitted when a P256/Passkey session key is revoked.

```solidity
event SessionRevokedP256(bytes32 indexed keyHash)
```

| Parameter | Type | Description |
|-----------|------|-------------|
| `keyHash` | `bytes32` | Hash of the P256 public key coordinates that was revoked |

---

### SessionUsed

Emitted when a session key is used to execute a transaction.

```solidity
event SessionUsed(
    bytes32 indexed keyIdentifier,
    SignerType signerType,
    address indexed target,
    bytes4 selector,
    uint256 value
)
```

| Parameter | Type | Description |
|-----------|------|-------------|
| `keyIdentifier` | `bytes32` | The session key identifier (address for ECDSA, keyHash for P256) |
| `signerType` | `SignerType` | The type of signer (`ECDSA` or `P256`) |
| `target` | `address` | The target contract address |
| `selector` | `bytes4` | The function selector called |
| `value` | `uint256` | The ETH value sent |

---

## Errors

| Error | Description |
|-------|-------------|
| `InvalidSessionKey()` | Invalid session key provided |
| `InvalidP256Key()` | Invalid P256 public key provided |
| `SessionAlreadyActive()` | Session already exists and is active |
| `SessionExpired()` | Session has expired |
| `SessionNotYetValid()` | Session is not yet valid |
| `SessionKeyRevoked()` | Session key has been revoked |
| `SessionNotFound()` | Session key not found |
| `InvalidValidityWindow()` | Validity window parameters are invalid |
| `SessionDurationTooLong()` | Session duration exceeds `MAX_SESSION_DURATION` |
| `TooManyTargets()` | Too many targets specified (exceeds `MAX_TARGETS_PER_SESSION`) |
| `TooManySelectors()` | Too many selectors specified (exceeds `MAX_SELECTORS_PER_SESSION`) |
| `NoTargetsSpecified()` | No targets specified in session config |
| `TargetNotAllowed()` | Attempting to call a target not in the allowed list |
| `SelectorNotAllowed()` | Attempting to call a selector not in the allowed list |
| `ValueExceedsPerTxLimit()` | Transaction value exceeds per-transaction limit |
| `ValueExceedsTotalLimit()` | Total value used exceeds session limit |
| `MaxCallsExceeded()` | Maximum call count exceeded |
| `InvalidSessionSignature()` | Session signature is invalid |
| `InvalidSignatureType()` | Signature type prefix is invalid |
| `CannotCallSensitiveFunction()` | Attempting to call a sensitive function (e.g., owner management, upgrade) |
| `CannotTargetSelf()` | Attempting to target the session manager contract itself |

---

## Data Structures

### SessionConfigEcdsa

Configuration for creating an ECDSA session key.

```solidity
struct SessionConfigEcdsa {
    address key;                  // The ECDSA session key address
    uint48 validAfter;            // Start time (0 = immediate)
    uint48 validUntil;            // End time
    uint128 maxValuePerTx;        // Max ETH per tx (0 = no limit)
    uint128 maxValueTotal;        // Max total ETH (0 = no limit)
    uint64 maxCalls;              // Max calls (0 = unlimited)
    address[] allowedTargets;     // Allowed target contracts
    bytes4[] allowedSelectors;    // Allowed function selectors
}
```

---

### SessionConfigP256

Configuration for creating a P256/Passkey session key.

```solidity
struct SessionConfigP256 {
    bytes32 keyX;                 // P256 public key X coordinate
    bytes32 keyY;                 // P256 public key Y coordinate
    uint48 validAfter;            // Start time (0 = immediate)
    uint48 validUntil;            // End time
    uint128 maxValuePerTx;        // Max ETH per tx (0 = no limit)
    uint128 maxValueTotal;        // Max total ETH (0 = no limit)
    uint64 maxCalls;              // Max calls (0 = unlimited)
    address[] allowedTargets;     // Allowed target contracts
    bytes4[] allowedSelectors;    // Allowed function selectors
}
```

---

### SessionKeyPacked

Internal storage structure for session key data (gas-optimized packing).

```solidity
struct SessionKeyPacked {
    address ecdsaKey;             // 20 bytes - The ECDSA session key address
    uint48 validAfter;            // 6 bytes - Timestamp when key becomes valid
    uint48 validUntil;            // 6 bytes - Timestamp when key expires
    uint128 maxValuePerTx;        // 16 bytes - Max ETH per transaction (0 = no limit)
    uint128 maxValueTotal;        // 16 bytes - Max total ETH (0 = no limit)
    uint128 valueUsed;            // 16 bytes - Running total of ETH used
    uint64 maxCalls;              // 8 bytes - Max number of calls (0 = unlimited)
    uint64 callsUsed;             // 8 bytes - Running count of calls
    SignerType signerType;        // 1 byte - Type of signer
    bool revoked;                 // 1 byte - Manual revocation flag
    bytes32 permissionsHash;      // 32 bytes - Hash of allowed targets/selectors
    bytes32 p256KeyX;             // 32 bytes - P256 public key X coordinate
    bytes32 p256KeyY;             // 32 bytes - P256 public key Y coordinate
}
```

---

### SignerType

Enum indicating the type of session key signer.

```solidity
enum SignerType {
    ECDSA,   // secp256k1 - Traditional Ethereum keys
    P256     // secp256r1 - Passkeys, WebAuthn, FIDO2, Secure Enclave
}
```

---

## Integration Notes

### For AI Agent Developers

When integrating with the `owl-wallet` MCP server:

1. **Session Creation:** Use the `createSessionEcdsa` or `createSessionP256` tools to grant the agent a session key
2. **Set Constraints:** Define allowed targets (e.g., Morpho lending contracts), selectors (e.g., `supply`, `borrow`), and spending limits
3. **Agent Signing:** The agent's session key signs `UserOperations` with the appropriate signature prefix
4. **Autonomous Execution:** The agent can execute transactions within the session constraints without requiring user approval for each transaction

### For Smart Contract Developers

The `SessionKeyManager` is inherited by `SmartWallet`. The `_validateUserOp` function checks for session key signatures and enforces all constraints during ERC-4337 validation.

### For Security Auditors

**Critical security properties:**
- **Isolation:** Session keys cannot modify wallet ownership, guardians, or upgrade the wallet
- **Non-transferability:** Session keys cannot transfer ownership of the wallet to another address
- **Time-bounded:** Sessions automatically expire after `validUntil`
- **Atomic revocation:** Owner can revoke a session at any time
- **Gas-optimized lookups:** Target and selector permissions use mappings for O(1) validation
- **Signature validation:** Both ECDSA and P256 signatures are validated using standard cryptographic libraries

**Protected functions (cannot be called by session keys):**
- `addOwner`, `removeOwner`, `addGuardian`, `removeGuardian`, `startRecovery`, `executeRecovery`, `upgradeToAndCall`