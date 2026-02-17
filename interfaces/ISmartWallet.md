# ISmartWallet

**Interface for SmartWallet - Gas-optimized ERC-4337 wallet**

## Overview

`ISmartWallet` defines the external API for the **SmartWallet** contract, the core ERC-4337 account implementation of the Owl Smart Wallet system. This interface provides:

- **Guardian-based social recovery** with configurable thresholds and time delays
- **Owner management** with secure ownership transfer mechanisms
- **ERC-4337 integration** for account abstraction and gasless transactions
- **Upgradeable architecture** enabling seamless wallet upgrades via the factory
- **EntryPoint deposit management** for bundler gas payment sponsorship

This interface is the primary integration point for:
- **AI agents** executing operations via MCP servers and session keys
- **Smart contract developers** building integrations or extensions
- **Security auditors** reviewing access control and recovery mechanisms
- **Frontend applications** managing wallet state and guardian coordination

All state-changing functions enforce strict access control via owner or guardian checks. View functions provide comprehensive read access for monitoring wallet state, guardian configuration, and pending recovery operations.

---

## Functions

### Core Wallet Operations

#### initialize

Initializes the wallet with an owner and optional guardian. Can only be called once during deployment.

```solidity
function initialize(address owner_, address guardian_) external;
```

**Parameters**

| Name | Type | Description |
|------|------|-------------|
| `owner_` | `address` | ECDSA owner address (cannot be zero address) |
| `guardian_` | `address` | Optional first guardian (can be zero address) |

**Access Control:** Can only be called once by the factory during deployment.

**Usage:** This function is automatically called by `SmartWalletFactory.createWallet()`. AI agents do not call this directly.

---

#### execute

Executes a single call from the wallet to an external contract or EOA.

```solidity
function execute(address target, uint256 value, bytes calldata data) external;
```

**Parameters**

| Name | Type | Description |
|------|------|-------------|
| `target` | `address` | Target contract or EOA address |
| `value` | `uint256` | ETH value to send (in wei) |
| `data` | `bytes` | Encoded calldata for the call |

**Access Control:** Only callable by the **owner** or the **ERC-4337 EntryPoint** (via UserOperation).

**Usage:** AI agents use this via MCP tools to execute DeFi operations, token transfers, or any on-chain action. The MCP server constructs the `data` payload and submits via bundler relay.

---

### Guardian Management

#### addGuardian

Adds a guardian to the wallet. Guardians can initiate and approve recovery operations.

```solidity
function addGuardian(address guardian) external;
```

**Parameters**

| Name | Type | Description |
|------|------|-------------|
| `guardian` | `address` | Guardian address to add (cannot be zero address or existing guardian) |

**Access Control:** Only callable by the **owner**.

**Reverts:**
- `ZeroAddress` if guardian is zero address
- `GuardianExists` if guardian is already registered
- `TooManyGuardians` if adding would exceed `MAX_GUARDIANS`

---

#### removeGuardian

Removes a guardian from the wallet.

```solidity
function removeGuardian(address guardian) external;
```

**Parameters**

| Name | Type | Description |
|------|------|-------------|
| `guardian` | `address` | Guardian address to remove |

**Access Control:** Only callable by the **owner**.

**Reverts:**
- `InvalidGuardian` if the address is not a registered guardian

---

#### setRecoveryThreshold

Sets the number of guardian approvals required to execute a recovery.

```solidity
function setRecoveryThreshold(uint256 threshold_) external;
```

**Parameters**

| Name | Type | Description |
|------|------|-------------|
| `threshold_` | `uint256` | Number of guardian approvals required (must be ≤ guardian count) |

**Access Control:** Only callable by the **owner**.

**Reverts:**
- `InvalidThreshold` if threshold is zero or exceeds the current guardian count

---

#### setRecoveryDelay

Sets the time delay (in seconds) before a recovery can be executed after reaching the approval threshold.

```solidity
function setRecoveryDelay(uint64 delay_) external;
```

**Parameters**

| Name | Type | Description |
|------|------|-------------|
| `delay_` | `uint64` | Delay in seconds (must be between `MIN_RECOVERY_DELAY` and `MAX_RECOVERY_DELAY`) |

**Access Control:** Only callable by the **owner**.

**Reverts:**
- `InvalidDelay` if delay is outside the allowed range

---

### Social Recovery Operations

#### initiateRecovery

Initiates a recovery process to change the wallet owner. Starts the guardian approval process.

```solidity
function initiateRecovery(address newOwner_) external;
```

**Parameters**

| Name | Type | Description |
|------|------|-------------|
| `newOwner_` | `address` | Proposed new owner address (cannot be zero address) |

**Access Control:** Only callable by a **guardian**.

**Reverts:**
- `NotGuardian` if caller is not a guardian
- `ZeroAddress` if new owner is zero address
- `RecoveryAlreadyActive` if a recovery is already pending

**Note:** Automatically counts the initiating guardian's approval.

---

#### approveRecovery

Approves the pending recovery as a guardian. Each guardian can approve once.

```solidity
function approveRecovery() external;
```

**Access Control:** Only callable by a **guardian**.

**Reverts:**
- `NotGuardian` if caller is not a guardian
- `NoPendingRecovery` if no recovery is active

**Note:** Uses a bitmap to track approvals efficiently. Duplicate approvals are ignored.

---

#### executeRecovery

Executes the recovery if the threshold is met and the delay period has passed.

```solidity
function executeRecovery() external;
```

**Access Control:** Only callable by a **guardian**.

**Reverts:**
- `NotGuardian` if caller is not a guardian
- `NoPendingRecovery` if no recovery is active
- `RecoveryThresholdNotMet` if approval threshold not reached
- `RecoveryNotReady` if delay period has not elapsed
- `RecoveryExpired` if recovery window has expired

**Effect:** Changes the wallet owner to the proposed `newOwner` and clears the recovery state.

---

#### cancelRecovery

Cancels the pending recovery operation.

```solidity
function cancelRecovery() external;
```

**Access Control:** Only callable by the **owner** or any **guardian**.

**Reverts:**
- `NoPendingRecovery` if no recovery is active

**Note:** Allows the owner to cancel a malicious recovery or guardians to cancel if circumstances change.

---

### Owner Management

#### setOwner

Changes the wallet owner directly (without guardian approval). Used for normal ownership transfer.

```solidity
function setOwner(address newOwner) external;
```

**Parameters**

| Name | Type | Description |
|------|------|-------------|
| `newOwner` | `address` | New owner address (cannot be zero address) |

**Access Control:** Only callable by the current **owner**.

**Reverts:**
- `ZeroAddress` if new owner is zero address

**Security Note:** This bypasses the guardian recovery mechanism. Use with caution. For compromised keys, guardians should use the recovery flow instead.

---

### Upgrade Management

#### upgradeToLatest

Upgrades the wallet implementation to the latest version registered in the factory.

```solidity
function upgradeToLatest(bytes calldata data) external;
```

**Parameters**

| Name | Type | Description |
|------|------|-------------|
| `data` | `bytes` | Optional calldata passed to the new implementation (can be empty) |

**Access Control:** Only callable by the **owner**.

**Reverts:**
- `VersionNotHigher` if the factory's latest version is not higher than the current version

**Note:** Uses UUPS (ERC-1822) upgrade pattern. The factory maintains the canonical latest implementation address.

---

### EntryPoint Deposit Management

#### addDeposit

Adds ETH deposit to the EntryPoint contract for gas payment sponsorship. Accepts ETH via `payable`.

```solidity
function addDeposit() external payable;
```

**Usage:** AI agents or wallet owners can pre-fund the wallet's EntryPoint deposit to cover UserOperation gas costs when not using a paymaster.

---

#### withdrawDepositTo

Withdraws ETH from the EntryPoint deposit to a specified address.

```solidity
function withdrawDepositTo(address payable withdrawAddress, uint256 amount) external;
```

**Parameters**

| Name | Type | Description |
|------|------|-------------|
| `withdrawAddress` | `address payable` | Recipient address for withdrawn ETH |
| `amount` | `uint256` | Amount to withdraw in wei |

**Access Control:** Only callable by the **owner**.

---

## View Functions

### Owner and Factory

#### owner

Returns the current owner address.

```solidity
function owner() external view returns (address);
```

**Returns**

| Name | Type | Description |
|------|------|-------------|
| `<none>` | `address` | The current owner address |

---

#### factory

Returns the factory contract address that deployed this wallet.

```solidity
function factory() external view returns (address);
```

**Returns**

| Name | Type | Description |
|------|------|-------------|
| `<none>` | `address` | The factory address |

---

### Recovery Configuration

#### recoveryDelay

Returns the current recovery delay in seconds.

```solidity
function recoveryDelay() external view returns (uint64);
```

**Returns**

| Name | Type | Description |
|------|------|-------------|
| `<none>` | `uint64` | Time delay in seconds before recovery can execute |

---

#### recoveryThreshold

Returns the number of guardian approvals required for recovery.

```solidity
function recoveryThreshold() external view returns (uint256);
```

**Returns**

| Name | Type | Description |
|------|------|-------------|
| `<none>` | `uint256` | Required approval count |

---

### ERC-4337 Integration

#### entryPoint

Returns the ERC-4337 EntryPoint contract used for UserOperation processing.

```solidity
function entryPoint() external view returns (IEntryPoint);
```

**Returns**

| Name | Type | Description |
|------|------|-------------|
| `<none>` | `IEntryPoint` | The EntryPoint contract interface |

---

#### getDeposit

Returns the current ETH balance deposited in the EntryPoint for this wallet.

```solidity
function getDeposit() external view returns (uint256);
```

**Returns**

| Name | Type | Description |
|------|------|-------------|
| `<none>` | `uint256` | Deposit amount in wei |

---

#### getNonce

Returns the current nonce for UserOperation replay protection.

```solidity
function getNonce() external view returns (uint256);
```

**Returns**

| Name | Type | Description |
|------|------|-------------|
| `<none>` | `uint256` | Current nonce value |

---

### Guardian Queries

#### isGuardian

Checks if an address is registered as a guardian.

```solidity
function isGuardian(address addr) external view returns (bool);
```

**Parameters**

| Name | Type | Description |
|------|------|-------------|
| `addr` | `address` | Address to check |

**Returns**

| Name | Type | Description |
|------|------|-------------|
| `<none>` | `bool` | `true` if the address is a guardian |

---

#### guardianCount

Returns the total number of registered guardians.

```solidity
function guardianCount() external view returns (uint256);
```

**Returns**

| Name | Type | Description |
|------|------|-------------|
| `<none>` | `uint256` | Guardian count |

---

#### getGuardians

Returns all guardian addresses as an array.

```solidity
function getGuardians() external view returns (address[] memory);
```

**Returns**

| Name | Type | Description |
|------|------|-------------|
| `<none>` | `address[]` | Array of all guardian addresses |

---

#### getGuardianAt

Returns the guardian address at a specific index.

```solidity
function getGuardianAt(uint256 index) external view returns (address);
```

**Parameters**

| Name | Type | Description |
|------|------|-------------|
| `index` | `uint256` | Index in the guardian list (0-based) |

**Returns**

| Name | Type | Description |
|------|------|-------------|
| `<none>` | `address` | Guardian address at the given index |

---

#### hasApprovedRecovery

Checks if a specific guardian has approved the current pending recovery.

```solidity
function hasApprovedRecovery(address guardian) external view returns (bool);
```

**Parameters**

| Name | Type | Description |
|------|------|-------------|
| `guardian` | `address` | Guardian address to check |

**Returns**

| Name | Type | Description |
|------|------|-------------|
| `<none>` | `bool` | `true` if the guardian has approved |

---

#### getPendingRecovery

Returns details of the pending recovery operation, if any.

```solidity
function getPendingRecovery()
    external
    view
    returns (
        address newOwner,
        uint64 executeAfter,
        uint64 expiresAt,
        uint8 approvalCount,
        bool active
    );
```

**Returns**

| Name | Type | Description |
|------|------|-------------|
| `newOwner` | `address` | Proposed new owner address |
| `executeAfter` | `uint64` | Timestamp when recovery can be executed |
| `expiresAt` | `uint64` | Timestamp when recovery expires |
| `approvalCount` | `uint8` | Current number of guardian approvals |
| `active` | `bool` | Whether a recovery is currently pending |

---

### Version and Constants

#### implementationVersion

Returns the current implementation version number.

```solidity
function implementationVersion() external pure returns (uint256);
```

**Returns**

| Name | Type | Description |
|------|------|-------------|
| `<none>` | `uint256` | Implementation version |

**Note:** Used by the upgrade mechanism to ensure monotonically increasing versions.

---

#### MAX_GUARDIANS

Returns the maximum number of guardians allowed per wallet.

```solidity
function MAX_GUARDIANS() external pure returns (uint256);
```

**Returns**

| Name | Type | Description |
|------|------|-------------|
| `<none>` | `uint256` | Maximum guardian count |

---

#### MAX_RECOVERY_DELAY

Returns the maximum allowed recovery delay in seconds.

```solidity
function MAX_RECOVERY_DELAY() external pure returns (uint64);
```

**Returns**

| Name | Type | Description |
|------|------|-------------|
| `<none>` | `uint64` | Maximum recovery delay |

---

#### MIN_RECOVERY_DELAY

Returns the minimum allowed recovery delay in seconds.

```solidity
function MIN_RECOVERY_DELAY() external pure returns (uint64);
```

**Returns**

| Name | Type | Description |
|------|------|-------------|
| `<none>` | `uint64` | Minimum recovery delay |

---

## Events

### WalletInitialized

Emitted when the wallet is initialized during deployment.

```solidity
event WalletInitialized(address indexed owner);
```

**Parameters**

| Name | Type | Description |
|------|------|-------------|
| `owner` | `address` | The initial owner address |

---

### OwnerChanged

Emitted when the wallet owner is changed (via recovery or direct transfer).

```solidity
event OwnerChanged(address indexed previousOwner, address indexed newOwner);
```

**Parameters**

| Name | Type | Description |
|------|------|-------------|
| `previousOwner` | `address` | The previous owner address |
| `newOwner` | `address` | The new owner address |

---

### GuardianAdded

Emitted when a guardian is added to the wallet.

```solidity
event GuardianAdded(address indexed guardian);
```

**Parameters**

| Name | Type | Description |
|------|------|-------------|
| `guardian` | `address` | The added guardian address |

---

### GuardianRemoved

Emitted when a guardian is removed from the wallet.

```solidity
event GuardianRemoved(address indexed guardian);
```

**Parameters**

| Name | Type | Description |
|------|------|-------------|
| `guardian` | `address` | The removed guardian address |

---

### RecoveryThresholdChanged

Emitted when the recovery approval threshold is changed.

```solidity
event RecoveryThresholdChanged(uint256 oldThreshold, uint256 newThreshold);
```

**Parameters**

| Name | Type | Description |
|------|------|-------------|
| `oldThreshold` | `uint256` | Previous threshold value |
| `newThreshold` | `uint256` | New threshold value |

---

### RecoveryDelayChanged

Emitted when the recovery delay period is changed.

```solidity
event RecoveryDelayChanged(uint64 oldDelay, uint64 newDelay);
```

**Parameters**

| Name | Type | Description |
|------|------|-------------|
| `oldDelay` | `uint64` | Previous delay in seconds |
| `newDelay` | `uint64` | New delay in seconds |

---

### RecoveryInitiated

Emitted when a recovery process is initiated by a guardian.

```solidity
event RecoveryInitiated(address indexed newOwner, uint64 executeAfter);
```

**Parameters**

| Name | Type | Description |
|------|------|-------------|
| `newOwner` | `address` | Proposed new owner address |
| `executeAfter` | `uint64` | Timestamp when recovery can be executed |

---

### RecoveryApproved

Emitted when a guardian approves a pending recovery.

```solidity
event RecoveryApproved(address indexed guardian, uint8 approvalCount);
```

**Parameters**

| Name | Type | Description |
|------|------|-------------|
| `guardian` | `address` | Guardian who approved |
| `approvalCount` | `uint8` | Total approvals received so far |

---

### RecoveryExecuted

Emitted when a recovery is successfully executed and ownership is transferred.

```solidity
event RecoveryExecuted(address indexed previousOwner, address indexed newOwner);
```

**Parameters**

| Name | Type | Description |
|------|------|-------------|
| `previousOwner` | `address` | Previous owner address |
| `newOwner` | `address` | New owner address after recovery |

---

### RecoveryCancelled

Emitted when a pending recovery is cancelled.

```solidity
event RecoveryCancelled();
```

---

### Upgraded

Emitted when the wallet implementation is upgraded.

```solidity
event Upgraded(address indexed implementation);
```

**Parameters**

| Name | Type | Description |
|------|------|-------------|
| `implementation` | `address` | New implementation contract address |

---

## Errors

### Unauthorized

Thrown when the caller is not authorized to perform the action.

```solidity
error Unauthorized();
```

**Triggered by:** Owner-only or guardian-only functions when called by unauthorized addresses.

---

### ZeroAddress

Thrown when a zero address is provided where not allowed.

```solidity
error ZeroAddress();
```

**Triggered by:** Owner changes, guardian additions, or initialization with zero address.

---

### InvalidGuardian

Thrown when an invalid guardian address is provided (e.g., attempting to remove a non-existent guardian).

```solidity
error InvalidGuardian();
```

---

### NotGuardian

Thrown when the caller is expected to be a guardian but is not.

```solidity
error NotGuardian();
```

---

### GuardianExists

Thrown when attempting to add a guardian that is already registered.

```solidity
error GuardianExists();
```

---

### TooManyGuardians

Thrown when adding a guardian would exceed `MAX_GUARDIANS`.

```solidity
error TooManyGuardians();
```

---

### NoPendingRecovery

Thrown when attempting to interact with a recovery operation when none is active.

```solidity
error NoPendingRecovery();
```

---

### RecoveryNotReady

Thrown when attempting to execute a recovery before the delay period has elapsed.

```solidity
error RecoveryNotReady();
```

---

### RecoveryThresholdNotMet

Thrown when attempting to execute a recovery before the required number of guardian approvals is reached.

```solidity
error RecoveryThresholdNotMet();
```

---

### RecoveryExpired

Thrown when attempting to execute a recovery after its expiration timestamp.

```solidity
error RecoveryExpired();
```

---

### InvalidThreshold

Thrown when setting a recovery threshold that is zero or exceeds the guardian count.

```solidity
error InvalidThreshold();
```

---

### InvalidDelay

Thrown when setting a recovery delay outside the allowed range (`MIN_RECOVERY_DELAY` to `MAX_RECOVERY_DELAY`).

```solidity
error InvalidDelay();
```

---

### RecoveryAlreadyActive

Thrown when attempting to initiate a new recovery while one is already pending.

```solidity
error RecoveryAlreadyActive();
```

---

### VersionNotHigher

Thrown when attempting to upgrade to an implementation version that is not higher than the current version.

```solidity
error VersionNotHigher(uint256 currentVersion, uint256 newVersion);
```

**Parameters**

| Name | Type | Description |
|------|------|-------------|
| `currentVersion` | `uint256` | Current implementation version |
| `newVersion` | `uint256` | Attempted new version (must be > currentVersion) |

---

## Structs

### RecoveryRequest

Packed recovery request state tracking a pending recovery operation. Optimized for gas efficiency.

```solidity
struct RecoveryRequest {
    uint256 approvalBitmap;
    address newOwner;
    uint64 executeAfter;
    uint64 expiresAt;
    uint8 approvalCount;
    bool active;
}
```

**Properties**

| Name | Type | Description |
|------|------|-------------|
| `approvalBitmap` | `uint256` | Bitmap tracking which guardians have approved (supports up to 256 guardians) |
| `newOwner` | `address` | Proposed new owner address after recovery |
| `executeAfter` | `uint64` | Timestamp when recovery can be executed (after delay period) |
| `expiresAt` | `uint64` | Timestamp when recovery expires and can no longer be executed |
| `approvalCount` | `uint8` | Current number of guardian approvals received |
| `active` | `bool` | Whether a recovery is currently pending |

**Usage:** This struct is returned by `getPendingRecovery()` and used internally to track recovery state. The bitmap enables efficient approval tracking and duplicate prevention.