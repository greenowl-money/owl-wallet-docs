# Architecture

The Owl Smart Wallet is a modular ERC-4337 smart account system designed for autonomous operation by AI agents. It combines on-chain smart contracts, off-chain MCP server tooling, and bundler relay infrastructure to enable secure, gasless, and autonomous agent interactions with DeFi protocols.

---

## System Overview

The system consists of four architectural layers:

1. **Smart Contract Layer** — On-chain ERC-4337 accounts with session keys, guardian recovery, and gas sponsorship
2. **MCP Server Layer** — AI agent interface providing high-level wallet and DeFi operations
3. **Bundler Relay** — Secure API gateway protecting bundler credentials while enabling gasless transactions
4. **Agent Runtime** — Autonomous AI agents (OpenClaw) orchestrating complex DeFi strategies

```
┌─────────────────────────────────────────────────────────────────┐
│                        AI Agent Layer                            │
│  ┌──────────────────────────────────────────────────────────┐  │
│  │  OpenClaw Agent (23 DeFi tools)                          │  │
│  │  - Autonomous operation via MCP servers                  │  │
│  │  - Session key management                                │  │
│  │  - Multi-protocol DeFi strategies                        │  │
│  └──────────────────────────────────────────────────────────┘  │
└─────────────────────────────────────────────────────────────────┘
                              ↕ MCP Protocol
┌─────────────────────────────────────────────────────────────────┐
│                      MCP Server Layer                            │
│  ┌──────────────┐  ┌──────────────┐  ┌────────────────────┐   │
│  │ owl-wallet   │  │  lendefi     │  │  mcp-acp-agent     │   │
│  │              │  │              │  │                    │   │
│  │ • Wallet ops │  │ • Morpho     │  │ • Payment protocol │   │
│  │ • Session    │  │ • Lending    │  │ • x402 USDL       │   │
│  │   keys       │  │ • Rewards    │  │                    │   │
│  └──────────────┘  └──────────────┘  └────────────────────┘   │
└─────────────────────────────────────────────────────────────────┘
                              ↕ HTTP/RPC
┌─────────────────────────────────────────────────────────────────┐
│                    Bundler Relay Layer                           │
│  ┌──────────────────────────────────────────────────────────┐  │
│  │  • UserOperation submission                              │  │
│  │  • API key protection                                    │  │
│  │  • Rate limiting & validation                            │  │
│  └──────────────────────────────────────────────────────────┘  │
└─────────────────────────────────────────────────────────────────┘
                              ↕ ERC-4337
┌─────────────────────────────────────────────────────────────────┐
│                   Smart Contract Layer                           │
│  ┌──────────────┐  ┌──────────────┐  ┌──────────────────────┐ │
│  │ SmartWallet  │  │   Factory    │  │ WhitelistPaymaster   │ │
│  │              │  │              │  │                      │ │
│  │ • P256/ECDSA │  │ • CREATE2    │  │ • Gas sponsorship    │ │
│  │ • Session    │  │ • Registry   │  │ • Target whitelist   │ │
│  │   keys       │  │ • Upgrades   │  │                      │ │
│  │ • Guardians  │  │              │  │                      │ │
│  └──────────────┘  └──────────────┘  └──────────────────────┘ │
│                                                                  │
│  ┌──────────────────────────────────────────────────────────┐  │
│  │             DeFi Integration Layer                        │  │
│  │  ┌──────────────────────────────────────────────────┐    │  │
│  │  │  OwlLendingAdapter → Morpho Protocol             │    │  │
│  │  └──────────────────────────────────────────────────┘    │  │
│  └──────────────────────────────────────────────────────────┘  │
└─────────────────────────────────────────────────────────────────┘
                              ↕
                    Ethereum / Base Network
```

---

## Smart Contract Architecture

The on-chain system consists of four core contracts built on ERC-4337 Account Abstraction v0.9:

### Core Components

#### SmartWallet

**Purpose:** ERC-4337 account contract with dual owner support (P256 passkeys or ECDSA), session key delegation, and guardian-based social recovery.

**Key Features:**
- **Dual owner model:** Supports P256 (WebAuthn/passkey) or ECDSA (EOA) owners
- **Session key system:** Time/scope/value-limited delegated authorization for AI agents
- **Guardian recovery:** Social recovery with configurable threshold and time delay
- **ERC-1271 signatures:** Contract signature validation for both owner and session keys
- **UUPS upgradeable:** Owner-triggered upgrades executed by factory

**Access Control:**
- `onlyOwnerOrEntryPoint`: Most admin functions (owner change, session management, guardian config)
- `_requireForExecute()`: Execution restricted to EntryPoint or ECDSA owner only
- P256 owners must route all actions through EntryPoint (cannot call directly)

**Execution Surface:**
- `execute(target, value, data)` — Single call execution
- `executeBatch(Call[])` — Batch call execution
- Both are the only functions session keys can authorize

#### SessionKeyManager

**Purpose:** Abstract subsystem for delegated authorization with fine-grained permission controls.

**Session Key Types:**
- **ECDSA session key:** Standard Ethereum address (secp256k1)
- **P256 session key:** WebAuthn/passkey compatible (secp256r1)

**Permission Model:**
- **Time bounds:** `validAfter` and `validUntil` (max 30 days duration)
- **Target allowlist:** Required list of allowed contract addresses (max 10)
- **Selector allowlist:** Optional list of allowed function selectors (max 20)
- **Value limits:** Per-transaction and cumulative ETH value caps
- **Call limit:** Maximum number of UserOperations allowed

**Signature Format:**
- ECDSA: `[0x00000001][20-byte address][65-byte signature]`
- P256: `[0x00000002][32-byte keyX][32-byte keyY][32-byte r][32-byte s]`

**Security Constraints:**
- Session keys can **only** authorize `execute` and `executeBatch` calls
- All sensitive wallet admin functions are blocked by `_checkSensitiveFunctions`
- Target allowlist is always enforced
- Empty selector allowlist permits any selector on allowed targets
- Calldata < 4 bytes treated as selector `0x00000000` (no selector enforcement)

#### SmartWalletFactory

**Purpose:** Deterministic CREATE2 deployment, wallet registry, and upgrade coordinator.

**Deployment Flow:**
1. Compute `ownerKeyHash = keccak256(ownerX, ownerY)`
2. Compute deterministic address via `getAddress(ownerX, ownerY, guardians, threshold, recoveryDelay, salt)`
3. Deploy ERC1967 proxy clone if not exists
4. Register in `ownerKeyToWallet` and `isValidWallet` mappings
5. Initialize wallet with owner and guardian configuration

**Registry Functions:**
- `isValidWallet(address)` — Used by paymaster to verify factory-deployed wallets
- `getWalletByOwnerKey(ownerX, ownerY)` — Lookup wallet by P256 public key

**Upgrade Pattern:**
1. Owner calls `SmartWallet.upgradeToLatest(newImplementation, data)`
2. Wallet delegates upgrade to factory (factory is UUPS upgrade admin)
3. Factory executes `UUPSUpgradeable.upgradeToAndCall`

#### WhitelistPaymaster

**Purpose:** Gas sponsorship with policy enforcement via target contract whitelisting.

**Policy Enforcement:**
- Only sponsors calls to `execute` and `executeBatch`
- For `execute`: Verifies target address is whitelisted
- For `executeBatch`: Verifies **all** call targets are whitelisted
- Optional factory registry check: Requires `isValidWallet(sender) == true`

**Configuration:**
- Owner-managed whitelist via `addWhitelistedContract` / `removeWhitelistedContract`
- Optional `walletRegistry` address (typically `SmartWalletFactory`)
- Toggle `enforceWalletRegistry` to require factory-deployed wallets

**Gas Tracking:**
- `totalSponsoredTransactions` counter
- `totalGasSponsored` cumulative gas tracker

---

## Contract Interaction Patterns

### 1. Owner-Initiated UserOperation

```
User/Agent → Bundler Relay → EntryPoint.handleOps()
                                    ↓
                            SmartWallet._validateSignature()
                                    ↓ (owner signature check)
                            SmartWallet.execute() or executeBatch()
                                    ↓
                              Target Contract
```

**Signature Validation:**
- P256 owner: Validates via `FCL_ecdsa.ecdsa_verify(userOpHash, r, s, ownerP256X, ownerP256Y)`
- ECDSA owner: Validates via `ECDSA.recover(userOpHash.toEthSignedMessageHash(), signature)`

### 2. Session Key UserOperation (Autonomous Agent)

```
AI Agent → MCP Server → Bundler Relay → EntryPoint.handleOps()
                                              ↓
                                  SmartWallet._validateSignature()
                                              ↓ (detects session prefix)
                                  SessionKeyManager.validateSession()
                                              ↓ (checks permissions + limits)
                                  SmartWallet.execute() or executeBatch()
                                              ↓
                                        Whitelisted Target
```

**Validation Steps:**
1. Detect 4-byte session key prefix (`0x00000001` or `0x00000002`)
2. Extract session key and verify signature over `userOpHash`
3. Verify session exists, not revoked, within validity window
4. Parse `userOp.callData` and extract inner target/selector/value
5. Enforce target allowlist, selector allowlist (if configured)
6. Enforce `maxValuePerTx` and `maxValueTotal` limits
7. Increment usage counters and enforce `maxCalls` limit

### 3. Paymaster-Sponsored UserOperation

```
UserOperation → Bundler → EntryPoint._validateAccountPrepayment()
                                ↓
                          WhitelistPaymaster.validatePaymasterUserOp()
                                ↓ (parse callData)
                          Check all targets in whitelistedContracts
                          Check walletRegistry.isValidWallet() if enforced
                                ↓ (return validationData + context)
                          EntryPoint.handleOps() → wallet execution
                                ↓
                          WhitelistPaymaster._postOp()
                                ↓ (increment gas counters)
```

### 4. Guardian Recovery Flow

```
Guardian → SmartWallet.initiateRecovery(newOwnerX, newOwnerY)
              ↓ (requires threshold guardians to propose same new owner)
              ↓ (recoveryDelay time passes)
Guardian → SmartWallet.executeRecovery()
              ↓ (verifies block.timestamp >= recoveryInitiated + recoveryDelay)
              ↓ (changes ownerType, ownerP256X/Y or ownerEcdsa)
              ↓ (revokes all session keys)
              ↓ (clears recovery state)
```

**Security Properties:**
- Threshold-based: Requires `threshold` guardians to propose identical new owner
- Time delay: `recoveryDelay` must elapse between initiation and execution
- All session keys revoked on owner change
- Recovery can be cancelled by current owner before execution

---

## MCP Server Layer

The MCP (Model Context Protocol) server layer provides AI agents with high-level, secure access to wallet and DeFi operations. Three core servers enable autonomous agent operation:

### owl-wallet

**Purpose:** Core wallet operations, session key management, and UserOperation construction.

**Key Tools:**
- Wallet creation and deployment
- Session key creation (ECDSA and P256)
- Session key revocation and querying
- Direct `execute` and `executeBatch` calls
- Guardian management and recovery initiation
- Owner key rotation

**Agent Usage Pattern:**
```typescript
// Agent creates a time-limited session key for DeFi operations
await mcpClient.callTool("owl-wallet", "createSessionECDSA", {
  sessionKey: "0x...",
  validAfter: Math.floor(Date.now() / 1000),
  validUntil: Math.floor(Date.now() / 1000) + 86400, // 24 hours
  allowedTargets: ["0xMorphoProtocol"],
  maxValuePerTx: "1000000000000000000", // 1 ETH
  maxCalls: 10
});
```

### lendefi

**Purpose:** DeFi protocol integration, starting with Morpho lending markets.

**Key Tools:**
- Supply/withdraw from Morpho markets
- Borrow/repay from Morpho markets
- Market position queries
- Rewards claiming
- Oracle price queries

**Agent Usage Pattern:**
```typescript
// Agent supplies collateral and borrows against it
await mcpClient.callTool("lendefi", "morpho_supply", {
  marketId: "0x...",
  amount: "5000000000000000000", // 5 ETH
  onBehalf: walletAddress
});

await mcpClient.callTool("lendefi", "morpho_borrow", {
  marketId: "0x...",
  amount: "2000000000", // 2000 USDC
  receiver: walletAddress
});
```

### mcp-acp-agent

**Purpose:** x402 HTTP payment protocol integration for agent-to-agent payments.

**Key Tools:**
- USDL token operations (approve, transfer, balance)
- Payment request creation and fulfillment
- Payment verification and settlement

**Agent Usage Pattern:**
```typescript
// Agent pays for an API call using x402 protocol
await mcpClient.callTool("mcp-acp-agent", "createPaymentRequest", {
  amount: "1000000", // 1 USDL
  description: "LLM API call payment"
});
```

---

## Bundler Relay Infrastructure

The bundler relay is a secure gateway that protects bundler API credentials while enabling gasless UserOperation submission.

### Architecture

```
MCP Server → Bundler Relay (Express.js) → Alchemy/Pimlico Bundler
                    ↓
          • API key injection
          • Rate limiting
          • UserOp validation
          • CORS handling
```

### Security Features

**API Key Protection:**
- Bundler API keys stored securely in relay environment
- Never exposed to client or agent
- Injected server-side before forwarding to bundler

**Request Validation:**
- UserOperation structure validation
- Signature format verification
- Gas limit sanity checks
- Nonce validation

**Rate Limiting:**
- Per-IP rate limiting (default: 100 req/15min)
- Per-wallet rate limiting (configurable)
- Configurable burst allowance

**Network Security:**
- CORS policies for browser clients
- HTTPS enforcement in production
- Request logging and monitoring

### Endpoints

**POST /rpc** — Forward ERC-4337 RPC calls to bundler
- `eth_sendUserOperation`
- `eth_estimateUserOperationGas`
- `eth_getUserOperationReceipt`
- `eth_getUserOperationByHash`

**GET /health** — Health check and relay status

---

## UserOperation Flow

The complete UserOperation lifecycle from agent action to on-chain execution:

### 1. Agent Decision

```
OpenClaw Agent analyzes portfolio
  ↓
Decides to supply ETH to Morpho
  ↓
Constructs strategy via lendefi MCP server
```

### 2. UserOperation Construction

```
lendefi MCP server:
  ↓ Build callData for OwlLendingAdapter.supply()
  ↓ Construct UserOperation with:
      • sender: SmartWallet address
      • nonce: from EntryPoint
      • callData: execute(adapter, 0, supply_calldata)
      • callGasLimit, verificationGasLimit (estimated)
      • paymasterAndData: WhitelistPaymaster address + policy
```

### 3. Session Key Signature

```
owl-wallet MCP server:
  ↓ Sign userOpHash with session key (ECDSA or P256)
  ↓ Prefix signature: 0x00000001 + sessionKey + signature
  ↓ Attach to UserOperation.signature
```

### 4. Bundler Submission

```
MCP server → POST /rpc to bundler-relay
  ↓
bundler-relay validates + injects API key
  ↓
Alchemy/Pimlico bundler:
  ↓ Validates UserOperation
  ↓ Simulates execution
  ↓ Returns userOpHash
```

### 5. On-Chain Execution

```
Bundler → EntryPoint.handleOps([userOp])
  ↓
EntryPoint._validatePrepayment():
  ↓ → WhitelistPaymaster.validatePaymasterUserOp()
       ↓ Check target in whitelist
       ↓ Check wallet in factory registry
       ↓ Return validationData
  ↓ → SmartWallet._validateSignature()
       ↓ Detect session key prefix
       ↓ SessionKeyManager.validateSession()
       ↓ Verify signature + permissions
       ↓ Return SIG_VALIDATION_SUCCESS
  ↓
EntryPoint._executeUserOp():
  ↓ → SmartWallet.execute(OwlLendingAdapter, 0, calldata)
       ↓ → OwlLendingAdapter.supply()
            ↓ → Morpho.supply(marketParams, assets, shares, onBehalf, data)
  ↓
EntryPoint._postExecution():
  ↓ → WhitelistPaymaster._postOp()
       ↓ Increment totalSponsoredTransactions
       ↓ Accumulate totalGasSponsored
```

### 6. Receipt Polling

```
bundler-relay → bundler: eth_getUserOperationReceipt(userOpHash)
  ↓
Return receipt with:
  • success: true/false
  • actualGasCost
  • logs (events from SmartWallet, Morpho, etc.)
```

---

## Security Model

The Owl Smart Wallet implements defense-in-depth across multiple layers:

### Owner Security

**P256 (Passkey) Owner:**
- Private key stored in secure hardware (Yubikey, TPM, Secure Enclave)
- FIDO2/WebAuthn authentication
- Cannot call wallet directly — must use EntryPoint for all actions
- Signature verified via `FCL_ecdsa` (secp256r1 curve)

**ECDSA Owner:**
- Standard Ethereum EOA
- Can call wallet directly or via EntryPoint
- Signature verified via `ECDSA.recover` (secp256k1 curve)

**Owner Rotation:**
- Owner can change from P256 ↔ ECDSA at any time
- Revokes all session keys on owner change
- Resets guardian configuration on owner change
- Blocks execution during active recovery period

### Session Key Security

**Time Limits:**
- Maximum duration: 30 days
- Agent best practice: Create daily or per-strategy keys
- Automatic expiry via `validUntil` enforcement

**Target Whitelisting:**
- Required for all session keys (1–10 targets)
- Prevents unauthorized contract interactions
- Enforced on inner `execute` target, not wallet address

**Selector Whitelisting:**
- Optional (0–20 selectors)
- Empty list permits any selector on allowed targets
- Prevents unauthorized function calls on whitelisted targets

**Value Limits:**
- `maxValuePerTx`: Per-call ETH value cap
- `maxValueTotal`: Cumulative ETH spending cap
- `maxCalls`: Total UserOperation count limit

**Admin Function Protection:**
- `_checkSensitiveFunctions` blocks session keys from:
  - `setOwner`, `setGuardians`, `initiateRecovery`, `executeRecovery`
  - `createSessionECDSA`, `createSessionP256`, `revokeSession`
  - `withdrawDepositTo`, `upgradeToLatest`
  - Any non-`execute`/`executeBatch` function

**Revocation:**
- Owner can revoke session keys at any time
- All session keys revoked on owner change or recovery
- No grace period — immediate effect

### Guardian Recovery Security

**Threshold Model:**
- Requires `threshold` out of `N` guardians to agree
- All must propose identical new owner (keyX, keyY)
- Prevents single guardian compromise

**Time Delay:**
- Configurable `recoveryDelay` (e.g., 3 days)
- Gives owner time to cancel if guardians compromised
- Enforced via `block.timestamp >= recoveryInitiated + recoveryDelay`

**Cancellation:**
- Current owner can cancel recovery before execution
- Prevents malicious guardian takeover
- Requires owner access (direct call or EntryPoint)

**Key Hygiene:**
- All session keys revoked on recovery execution
- Recovery state cleared after execution
- Cannot initiate new recovery until previous cancelled/executed

### Paymaster Security

**Target Whitelisting:**
- Only sponsors calls to approved DeFi protocols
- Prevents wallet from calling arbitrary contracts with sponsored gas
- Owner-managed whitelist (add/remove)

**Factory Registry Enforcement:**
- Optional `enforceWalletRegistry` flag
- Requires `sender` in `SmartWalletFactory.isValidWallet`
- Prevents sponsoring non-factory wallets

**Batch Call Protection:**
- Checks **every** call target in `executeBatch`
- Single non-whitelisted target fails entire batch
- Prevents batching whitelisted + non-whitelisted calls

**Deposit Management:**
- Paymaster owner funds via `addDeposit()`
- Owner can withdraw via `withdrawTo()`
- EntryPoint tracks per-paymaster deposits

### EntryPoint Security

**Validation Phase:**
- Signature verification before execution
- Paymaster policy enforcement before execution
- Nonce validation prevents replay attacks
- Gas pre-charge prevents griefing

**Execution Isolation:**
- UserOps execute in isolated context
- Revert in one UserOp doesn't affect others
- Paymaster failures don't revert wallet state

**Access Control:**
- Only EntryPoint can call `IAccount.validateUserOp`
- `onlyEntryPoint` modifier on validation functions
- Prevents direct validation bypass

### Upgrade Security

**UUPS Pattern:**
- Implementation stored in ERC1967 proxy storage slot
- `_authorizeUpgrade` restricts who can upgrade
- Only factory (as upgrade admin) can execute upgrades

**Owner-Initiated:**
1. Owner calls `SmartWallet.upgradeToLatest(newImpl, data)`
2. Wallet verifies `msg.sender == owner` or `msg.sender == entryPoint`
3. Wallet calls factory: `factory.upgradeWallet(newImpl, data)`
4. Factory calls `UUPSUpgradeable.upgradeToAndCall(newImpl, data)`

**Initialization Protection:**
- `initializer` modifier prevents re-initialization
- Guards against implementation takeover attacks
- Factory initializes on deployment

---

## Upgrade Patterns

The system uses OpenZeppelin's UUPS (Universal Upgradeable Proxy Standard) pattern with a factory-coordinated upgrade flow.

### Proxy Architecture

```
SmartWallet (User's Wallet)
       ↓ (ERC1967 Proxy)
       ↓ delegates to
SmartWallet Implementation
       ↓ (immutable address stored in factory)
```

**Storage Layout:**
- Proxy stores implementation address in ERC1967 slot: `keccak256("eip1967.proxy.implementation") - 1`
- Wallet state (owner, sessions, guardians) stored in proxy storage
- Implementation is stateless logic contract

### Upgrade Flow

**1. Factory Deploys New Implementation**

```solidity
// Factory owner deploys improved SmartWallet logic
SmartWallet newImplementation = new SmartWallet();
```

**2. Owner Initiates Upgrade**

```solidity
// Via EntryPoint UserOperation or direct call (ECDSA owner)
smartWallet.upgradeToLatest(
  address(newImplementation),
  abi.encodeCall(SmartWallet.someInitFunction, (params))
);
```

**3. Wallet Delegates to Factory**

```solidity
function upgradeToLatest(address newImplementation, bytes calldata data)
  external
  onlyOwnerOrEntryPoint
{
  // Wallet calls factory to execute upgrade
  ISmartWalletFactory(factory).upgradeWallet(newImplementation, data);
}
```

**4. Factory Executes UUPS Upgrade**

```solidity
function upgradeWallet(address newImplementation, bytes calldata data)
  external
{
  // Verify caller is a registered wallet
  require(isValidWallet[msg.sender], "Not a factory wallet");
  
  // Execute UUPS upgrade (factory is upgrade admin)
  UUPSUpgradeable(msg.sender).upgradeToAndCall(newImplementation, data);
}
```

**5. Proxy Updates Implementation Pointer**

```solidity
// Inside UUPSUpgradeable.upgradeToAndCall:
// 1. Store new implementation address in ERC1967 slot
// 2. Call newImplementation with data (if provided)
// 3. Emit Upgraded(newImplementation) event
```

### Security Properties

**Authorization:**
- Only wallet owner can initiate upgrade (via `onlyOwnerOrEntryPoint`)
- Only factory can execute upgrade (is UUPS upgrade admin)
- Factory only upgrades registered wallets (`isValidWallet[msg.sender]`)

**State Preservation:**
- All wallet state remains in proxy storage
- Owner, session keys, guardians preserved across upgrades
- Only logic changes, not state

**Upgrade Atomicity:**
- Upgrade + initialization in single transaction
- Revert if initialization fails
- No intermediate inconsistent state

**Upgrade Coordination:**
- Factory can batch-upgrade multiple wallets
- Users opt-in to upgrades (not forced)
- Wallets can remain on older implementations if desired

### Best Practices

**For Developers:**
- Test upgrade paths thoroughly on testnet
- Use storage gaps for future extension: `uint256[50] private __gap;`
- Never reorder or remove storage variables in upgrades
- Always append new storage to end of layout
- Use `reinitializer(version)` for post-upgrade initialization

**For Users:**
- Review upgrade proposal before executing
- Verify new implementation address on Etherscan
- Test with small amounts first
- Monitor wallet behavior post-upgrade

**For Auditors:**
- Verify storage layout compatibility between versions
- Check `_authorizeUpgrade` access control
- Validate initialization guards
- Review factory upgrade coordination logic
- Test for storage collision attacks

---

## Component Dependencies

```
SmartWallet
  ├─ Inherits: UUPSUpgradeable, SessionKeyManager
  ├─ Uses: IEntryPoint, IDaimoP256Verifier
  └─ Deployed by: SmartWalletFactory

SessionKeyManager
  ├─ Storage: EIP-7201 namespaced slot
  ├─ Uses: FCL_ecdsa (P256 verification)
  └─ Uses: ECDSA (secp256k1 verification)

SmartWalletFactory
  ├─ Implements: IWalletRegistry, IAccountFactory
  ├─ Deploys: SmartWallet (ERC1967 proxy)
  └─ Manages: Upgrade coordination

WhitelistPaymaster
  ├─ Inherits: BasePaymaster (EntryPoint v0.9)
  ├─ Uses: IWalletRegistry (optional)
  └─ Sponsors: execute() and executeBatch() to whitelisted targets

OwlLendingAdapter
  ├─ Uses: IMorpho, IMorphoBase
  ├─ Called by: SmartWallet.execute()
  └─ MCP Tool: lendefi.morpho_*

MCP Servers
  ├─ owl-wallet → SmartWallet + Factory
  ├─ lendefi → OwlLendingAdapter + Morpho
  └─ mcp-acp-agent → x402 protocol + USDL

Bundler Relay
  ├─ Accepts: UserOperations from MCP servers
  ├─ Forwards: To Alchemy/Pimlico bundler
  └─ Returns: userOpHash + receipts

OpenClaw Agent
  ├─ Uses: MCP clients (owl-wallet, lendefi, mcp-acp-agent)
  ├─ Tools: 23 curated DeFi operations
  └─ Execution: Autonomous strategy via session keys
```