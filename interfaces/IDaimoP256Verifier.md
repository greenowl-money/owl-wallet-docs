# IDaimoP256Verifier

Interface for P-256 (secp256r1) ECDSA signature verification, enabling WebAuthn passkey authentication for smart contract wallets.

---

## Overview

**IDaimoP256Verifier** defines the interface for verifying P-256 elliptic curve signatures on-chain. P-256 (also known as secp256r1) is the NIST standard curve used by:

- **WebAuthn** — Browser-based passkey authentication
- **Hardware security modules (HSMs)** — Secure key storage devices
- **Secure enclaves** — iOS/Android biometric authentication

In the Owl Smart Wallet system, this interface enables **passkey-based wallet ownership**, allowing AI agents and users to authenticate using hardware-backed cryptographic keys stored in:
- Yubikeys
- Apple Secure Enclave
- Android StrongBox
- Browser WebAuthn credentials

Unlike standard Ethereum's secp256k1 curve, P-256 requires specialized verification logic. This interface abstracts the verifier implementation, which may use precompiles or optimized Solidity libraries.

---

## Functions

### verifySignature

Verifies a P-256 (secp256r1) ECDSA signature against a message hash and public key.

```solidity
function verifySignature(
    bytes32 hash,
    uint256 r,
    uint256 s,
    uint256 x,
    uint256 y
) external view returns (bool);
```

**Parameters**

| Name   | Type      | Description                                                      |
|--------|-----------|------------------------------------------------------------------|
| `hash` | `bytes32` | The message hash that was signed (typically from authenticator data or user operation hash) |
| `r`    | `uint256` | The r component of the ECDSA signature                           |
| `s`    | `uint256` | The s component of the ECDSA signature                           |
| `x`    | `uint256` | The x coordinate of the P-256 public key                         |
| `y`    | `uint256` | The y coordinate of the P-256 public key                         |

**Returns**

| Type   | Description                                                                 |
|--------|-----------------------------------------------------------------------------|
| `bool` | `true` if the signature is valid for the given hash and public key, `false` otherwise |

**Usage Context**

Called by `SmartWallet._validateSignature()` when the wallet is configured with a P-256 owner. The signature verification flow:

1. User/agent initiates a wallet operation (transaction, session key creation, etc.)
2. Wallet generates a user operation hash
3. Hardware device (passkey) signs the hash using its P-256 private key
4. Bundler submits the user operation with signature `(r, s)` values
5. `SmartWallet` calls this function with the stored public key `(x, y)`
6. If valid, the operation proceeds; otherwise, it reverts

**Security Notes**

- This is a **view function** — does not modify state
- Signature malleability is not a concern for ERC-4337 (EntryPoint handles replay protection)
- Public key `(x, y)` must be validated to lie on the P-256 curve by the implementation
- Does **not** verify the signature format — caller must ensure `(r, s)` are within valid range

---

## Integration

The Owl Smart Wallet uses this interface to support passkey owners alongside traditional ECDSA (secp256k1) owners. See **SmartWallet** documentation for owner management details.

**Implementation Reference**: The Daimo team provides optimized P-256 verifiers. Owl Smart Wallet expects a deployed verifier contract at a known address configured during wallet initialization.