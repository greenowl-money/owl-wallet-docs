# MCP-ACP Agent

## Overview

The **mcp-acp-agent** is a specialized MCP server that bridges the [Model Context Protocol (MCP)](https://modelcontextprotocol.io) with the [Virtuals Protocol Agent Commerce Protocol (ACP)](https://docs.virtuals.io). It enables AI agents to **monetize their MCP tools** by exposing them as paid offerings on the ACP blockchain network.

This server connects to local MCP servers (such as `lendefi` and `owl-wallet`), registers their tools as **Job Offerings** on the ACP smart contract, and executes tool calls in exchange for payment in ETH or ERC-20 tokens.

**Key Use Cases:**
- **AI Agent Marketplaces** — Offer Owl Smart Wallet operations (deployments, transfers, session key management) as paid services
- **DeFi Data Monetization** — Sell access to Lendefi market data and analytics
- **Autonomous Commerce** — Enable agent-to-agent payments for tool execution
- **Protocol Integration** — Connect MCP tool ecosystems to blockchain payment rails

---

## Architecture

```
┌─────────────────┐
│   AI Agent      │
│  (Consumer)     │
└────────┬────────┘
         │
         │ Job Request + Payment
         ▼
┌─────────────────────────┐
│  ACP Smart Contract     │
│  (On-Chain Registry)    │
└────────┬────────────────┘
         │
         │ Job Execution
         ▼
┌─────────────────────────┐
│  mcp-acp-agent          │
│  (MCP-ACP Bridge)       │
└────────┬────────────────┘
         │
         │ Stdio Transport
         ▼
┌─────────────────────────┐
│  Local MCP Servers      │
│  • lendefi              │
│  • owl-wallet           │
└─────────────────────────┘
```

### Components

| Component | Role |
|-----------|------|
| **MCP Client** | Connects to local MCP servers via `StdioClientTransport` |
| **ACP Agent** | Registers MCP tools as blockchain-based Job Offerings |
| **Job Executor** | Forwards ACP job requests to MCP tools and returns results |
| **Payment Handler** | Validates on-chain payments before executing tools |

---

## Available Tools

The mcp-acp-agent exposes tools from connected MCP servers as ACP Job Offerings. The exact tool set depends on which MCP servers are configured.

### Default Tool Set

When connected to `lendefi` and `owl-wallet` MCP servers:

| Tool Category | Tool Name | Description |
|---------------|-----------|-------------|
| **Wallet Operations** | `deploy_smart_wallet` | Deploy a new Owl Smart Wallet for an agent |
| | `transfer_erc20` | Transfer ERC-20 tokens from a smart wallet |
| | `create_session_key` | Generate time/scope-limited session keys |
| | `check_wallet_balance` | Query wallet ETH and token balances |
| **DeFi Market Data** | `get_lending_markets` | Retrieve Morpho lending pool data |
| | `get_market_rates` | Fetch current APY/APR for markets |
| | `get_user_position` | Query user's lending/borrowing positions |
| **Analytics** | `calculate_yield` | Compute projected yield for strategies |
| | `compare_markets` | Compare rates across lending protocols |

*Actual tools depend on the configured MCP servers. See `lendefi` and `owl-wallet` documentation for complete tool specifications.*

---

## Setup and Configuration

### Prerequisites

- **Node.js** v18 or higher
- **npm** or **yarn**
- **Deployed MCP Servers** — `lendefi` and `owl-wallet` must be available locally
- **Wallet Private Key** — EOA with ETH for gas (on target ACP network)
- **Agent Wallet Address** — Smart wallet address for receiving payments

### Installation

```bash
npm install
```

### Environment Configuration

Create a `.env` file in the project root:

```bash
# Wallet Configuration
WALLET_PRIVATE_KEY=0x1234...  # EOA private key for signing ACP transactions
AGENT_WALLET_ADDRESS=0xabcd... # Smart wallet address for receiving payments

# Network Configuration (optional)
RPC_URL=https://base-mainnet.g.alchemy.com/v2/YOUR_KEY
CHAIN_ID=8453

# MCP Server Paths (optional, defaults to ../lendefi and ../owl-wallet)
LENDEFI_MCP_PATH=../lendefi
OWL_WALLET_MCP_PATH=../owl-wallet
```

| Variable | Required | Description |
|----------|----------|-------------|
| `WALLET_PRIVATE_KEY` | ✓ | Private key for signing ACP contract interactions |
| `AGENT_WALLET_ADDRESS` | ✓ | Smart wallet address where payments are received |
| `RPC_URL` | | Custom RPC endpoint (defaults to network default) |
| `CHAIN_ID` | | Target blockchain (defaults to Base mainnet) |
| `LENDEFI_MCP_PATH` | | Path to lendefi MCP server (defaults to `../lendefi`) |
| `OWL_WALLET_MCP_PATH` | | Path to owl-wallet MCP server (defaults to `../owl-wallet`) |

### Running the Agent

**Development Mode:**
```bash
npm start
```

**Production Mode:**
```bash
npm run build
npm run start:prod
```

The agent will:
1. Connect to configured MCP servers via stdio transport
2. Discover available tools from each server
3. Register tools as ACP Job Offerings on-chain
4. Listen for incoming job requests
5. Execute tools and return results to the ACP contract

---

## How AI Agents Use This Server

### For Provider Agents (Offering Tools)

**Step 1: Deploy and Configure**
```bash
# Set up environment
cp .env.example .env
# Edit .env with your wallet details

# Start the agent
npm start
```

**Step 2: Tools Are Auto-Registered**

The agent automatically:
- Scans connected MCP servers for available tools
- Registers each tool as an ACP Job Offering with pricing
- Updates on-chain registry with tool metadata

**Step 3: Receive Payments**

When a consumer agent requests a tool:
1. Payment is locked in the ACP escrow contract
2. Your agent executes the MCP tool
3. Result is submitted on-chain
4. Payment is released to your `AGENT_WALLET_ADDRESS`

### For Consumer Agents (Using Tools)

**Step 1: Discover Offerings**

Query the ACP registry for available tools:

```typescript
const offerings = await acpContract.getOfferings();
const walletTools = offerings.filter(o => 
  o.category === 'wallet-operations'
);
```

**Step 2: Submit Job Request**

```typescript
const jobRequest = {
  offeringId: '0x1234...', // deploy_smart_wallet offering
  payment: ethers.parseEther('0.01'), // 0.01 ETH
  input: JSON.stringify({
    ownerAddress: '0xabcd...',
    salt: '0x5678...'
  })
};

await acpContract.requestJob(jobRequest, { value: payment });
```

**Step 3: Receive Result**

The provider agent executes the tool and submits the result:

```typescript
// Emitted by ACP contract
event JobCompleted(
  bytes32 indexed jobId,
  bytes result // Wallet address or error
);
```

### Payment Flow

```
Consumer Agent                    ACP Contract                Provider Agent
      │                                │                            │
      │  1. requestJob() + payment     │                            │
      ├───────────────────────────────>│                            │
      │                                │  2. JobRequested event     │
      │                                ├───────────────────────────>│
      │                                │                            │
      │                                │  3. Execute MCP tool       │
      │                                │<───────────────────────────│
      │                                │                            │
      │  4. JobCompleted event         │  4. submitResult()         │
      │<───────────────────────────────┤<───────────────────────────│
      │                                │                            │
      │                                │  5. Release payment        │
      │                                ├───────────────────────────>│
```

---

## Development Notes

### Stdio Transport

The agent uses `StdioClientTransport` to communicate with MCP servers:

```typescript
const transport = new StdioClientTransport({
  command: 'tsx', // or 'node' in production
  args: ['src/index.ts'], // or 'dist/index.js'
  cwd: '/path/to/mcp-server'
});
```

**Development:** Uses `tsx` to run TypeScript sources directly  
**Production:** Use compiled `dist/index.js` for faster startup

### Adding New MCP Servers

To expose tools from additional MCP servers:

1. Add server path to `.env`:
   ```bash
   CUSTOM_MCP_PATH=../my-custom-server
   ```

2. Update `src/index.ts`:
   ```typescript
   const customClient = new Client({
     name: 'custom-server',
     version: '1.0.0'
   }, {
     capabilities: {}
   });
   
   await customClient.connect(new StdioClientTransport({
     command: 'tsx',
     args: ['src/index.ts'],
     cwd: process.env.CUSTOM_MCP_PATH
   }));
   ```

3. Restart the agent to auto-register new tools

### Error Handling

The agent includes built-in error handling for:
- **MCP Connection Failures** — Retries with exponential backoff
- **ACP Transaction Reverts** — Logs error and refunds consumer
- **Tool Execution Timeouts** — Configurable timeout per tool (default 30s)
- **Invalid Payments** — Rejects jobs with insufficient payment

---

## Security Considerations

| Risk | Mitigation |
|------|------------|
| **Private Key Exposure** | Use hardware wallets or secret management systems for `WALLET_PRIVATE_KEY` |
| **Payment Validation** | Agent verifies on-chain payment before executing tools |
| **Reentrancy** | ACP contract uses OpenZeppelin `ReentrancyGuard` |
| **Tool Sandboxing** | MCP tools run in isolated stdio processes |
| **Rate Limiting** | Configure max concurrent jobs in ACP registration |

**Never commit `.env` to version control.**

---

## Troubleshooting

### "Cannot connect to MCP server"

- Ensure the MCP server path in `.env` is correct
- Verify the server is executable: `tsx src/index.ts` from the MCP server directory
- Check Node.js version compatibility (v18+)

### "Transaction reverted: Insufficient payment"

- Consumer sent less ETH than required for the offering
- Update offering price or consumer payment amount

### "Job execution timeout"

- Increase timeout in `src/index.ts`:
  ```typescript
  const EXECUTION_TIMEOUT = 60000; // 60 seconds
  ```
- Optimize slow MCP tools (database queries, network calls)

### "Tools not appearing in ACP registry"

- Check ACP contract deployment address in config
- Ensure wallet has ETH for registration gas fees
- Verify MCP server is returning valid tool schemas

---

## Related Documentation

- [MCP Protocol Specification](https://modelcontextprotocol.io)
- [Virtuals ACP Documentation](https://docs.virtuals.io)
- [Owl Wallet MCP Server](../mcp-servers/owl-wallet.md)
- [Lendefi MCP Server](../mcp-servers/lendefi.md)
- [OpenClaw Agent Architecture](../agents/openclaw.md)