# Architecture

> Technical architecture for Just Nobody - Custody Multichain Wallet

## System Overview

Just Nobody is built on a layered architecture that leverages NEAR Intent for cross-chain operations while maintaining secure custody of user assets.

```
┌─────────────────────────────────────────────────────────────────────────┐
│                            Client Layer                                  │
│  ┌─────────────┐  ┌─────────────┐  ┌─────────────┐  ┌─────────────┐     │
│  │   Web App   │  │  Mobile App │  │     SDK     │  │     API     │     │
│  └─────────────┘  └─────────────┘  └─────────────┘  └─────────────┘     │
└─────────────────────────────────────────────────────────────────────────┘
                                    │
                                    ▼
┌─────────────────────────────────────────────────────────────────────────┐
│                          Intent Layer (NEAR)                             │
│  ┌─────────────────────────────────────────────────────────────────┐    │
│  │                      Intent Processor                            │    │
│  │  ┌───────────┐  ┌───────────┐  ┌───────────┐  ┌───────────┐    │    │
│  │  │  Parser   │─▶│ Validator │─▶│  Solver   │─▶│ Executor  │    │    │
│  │  └───────────┘  └───────────┘  └───────────┘  └───────────┘    │    │
│  └─────────────────────────────────────────────────────────────────┘    │
└─────────────────────────────────────────────────────────────────────────┘
                                    │
                                    ▼
┌─────────────────────────────────────────────────────────────────────────┐
│                          Custody Layer                                   │
│  ┌──────────────────┐  ┌──────────────────┐  ┌──────────────────┐       │
│  │   Key Manager    │  │  Account Manager │  │  Policy Engine   │       │
│  │  ┌────────────┐  │  │  ┌────────────┐  │  │  ┌────────────┐  │       │
│  │  │    HSM     │  │  │  │  Identity  │  │  │  │   Rules    │  │       │
│  │  │   Vault    │  │  │  │  Mapping   │  │  │  │   Engine   │  │       │
│  │  └────────────┘  │  │  └────────────┘  │  │  └────────────┘  │       │
│  └──────────────────┘  └──────────────────┘  └──────────────────┘       │
└─────────────────────────────────────────────────────────────────────────┘
                                    │
                                    ▼
┌─────────────────────────────────────────────────────────────────────────┐
│                        Chain Adapter Layer                               │
│  ┌─────────┐  ┌─────────┐  ┌─────────┐  ┌─────────┐  ┌─────────┐       │
│  │  NEAR   │  │   EVM   │  │ Solana  │  │  Base   │  │ Polygon │       │
│  │ Adapter │  │ Adapter │  │ Adapter │  │ Adapter │  │ Adapter │       │
│  └─────────┘  └─────────┘  └─────────┘  └─────────┘  └─────────┘       │
└─────────────────────────────────────────────────────────────────────────┘
                                    │
                                    ▼
┌─────────────────────────────────────────────────────────────────────────┐
│                        Blockchain Networks                               │
│          NEAR    Ethereum    Solana    Base    Polygon    ...           │
└─────────────────────────────────────────────────────────────────────────┘
```

---

## Core Components

### 1. Client Layer

The entry point for all user interactions.

| Component | Description |
|-----------|-------------|
| **Web App** | Browser-based wallet interface |
| **Mobile App** | Native iOS/Android applications |
| **SDK** | Developer toolkit for integrations |
| **API** | RESTful/GraphQL endpoints for programmatic access |

### 2. Intent Layer (NEAR)

The brain of the system - processes user intents and orchestrates cross-chain operations.

```
User Intent: "Transfer 100 USDC from Ethereum to Solana"
                              │
                              ▼
┌─────────────────────────────────────────────────────────┐
│                    Intent Processor                      │
├─────────────────────────────────────────────────────────┤
│                                                          │
│  1. PARSER                                               │
│     └─▶ Decode intent: {action: transfer,                │
│                         amount: 100,                     │
│                         token: USDC,                     │
│                         from: ethereum:alice,            │
│                         to: solana:alice}                │
│                                                          │
│  2. VALIDATOR                                            │
│     └─▶ Check: balance, permissions, limits              │
│                                                          │
│  3. SOLVER                                               │
│     └─▶ Find optimal route:                              │
│         ETH → Bridge → NEAR → Bridge → SOL               │
│                                                          │
│  4. EXECUTOR                                             │
│     └─▶ Execute atomic cross-chain transaction           │
│                                                          │
└─────────────────────────────────────────────────────────┘
```

#### Intent Types

| Intent | Description | Example |
|--------|-------------|---------|
| `deposit` | Add funds to wallet | `deposit 1 ETH to ethereum:alice` |
| `withdraw` | Remove funds from wallet | `withdraw 0.5 SOL from solana:alice` |
| `transfer` | Move funds between networks | `transfer 100 USDC from ethereum:alice to polygon:alice` |
| `swap` | Exchange tokens | `swap 1 ETH for USDC on ethereum:alice` |
| `stake` | Stake assets | `stake 100 NEAR on near:alice` |

### 3. Custody Layer

Manages secure storage and access control for all assets.

#### Key Manager
- **HSM Integration** - Hardware Security Modules for key storage
- **Key Derivation** - Hierarchical deterministic key generation
- **Threshold Signatures** - Multi-party computation for signing

#### Account Manager
- **Identity Mapping** - Derives chain-specific addresses from NEAR address
- **Account Registry** - Maintains user account state across chains
- **Session Management** - Handles authentication and authorization

#### Policy Engine
- **Spending Limits** - Daily/transaction limits per user
- **Whitelist/Blacklist** - Approved addresses for withdrawals
- **Multi-sig Rules** - Configurable approval workflows

### 4. Chain Adapter Layer

Abstracts blockchain-specific logic for unified operations.

```typescript
interface ChainAdapter {
  // Network identification
  network: string;
  chainId: number;
  
  // Core operations
  getBalance(address: string, token?: string): Promise<BigNumber>;
  transfer(from: string, to: string, amount: BigNumber, token?: string): Promise<TxHash>;
  
  // Address handling
  deriveAddress(username: string): string;
  validateAddress(address: string): boolean;
  
  // Transaction management
  signTransaction(tx: Transaction): Promise<SignedTransaction>;
  broadcastTransaction(signedTx: SignedTransaction): Promise<TxReceipt>;
  getTransactionStatus(txHash: string): Promise<TxStatus>;
}
```

#### Supported Adapters

| Network | Type | Features |
|---------|------|----------|
| **NEAR** | Native | Full intent support, account abstraction |
| **Ethereum** | EVM | ERC-20, ERC-721, smart contracts |
| **Solana** | SPL | High throughput, low fees |
| **Base** | EVM L2 | Optimistic rollup, low costs |
| **Polygon** | EVM L2 | PoS sidechain, fast finality |

---



---

## Transaction Flow

### Deposit Flow

```
User                    System                     Blockchain
  │                        │                           │
  │  1. Request deposit    │                           │
  │  ───────────────────▶  │                           │
  │                        │                           │
  │  2. Return address     │                           │
  │  ◀───────────────────  │                           │
  │     ethereum:alice     │                           │
  │     (0x742d35...)      │                           │
  │                        │                           │
  │  3. Send funds ────────┼───────────────────────▶   │
  │                        │                           │
  │                        │  4. Monitor mempool       │
  │                        │  ◀────────────────────    │
  │                        │                           │
  │                        │  5. Confirm deposit       │
  │                        │  ◀────────────────────    │
  │                        │                           │
  │  6. Credit balance     │                           │
  │  ◀───────────────────  │                           │
  │                        │                           │
```

### Cross-Chain Transfer Flow

```
  Intent: Transfer 100 USDC from ethereum:alice to solana:alice
  
  ┌──────────────────────────────────────────────────────────────┐
  │                                                               │
  │  Step 1: Lock on Source Chain                                │
  │  ┌─────────────────────────────────────────────────────────┐ │
  │  │ Ethereum: Lock 100 USDC in custody contract             │ │
  │  └─────────────────────────────────────────────────────────┘ │
  │                           │                                   │
  │                           ▼                                   │
  │  Step 2: Verify on NEAR                                      │
  │  ┌─────────────────────────────────────────────────────────┐ │
  │  │ NEAR Intent: Verify lock proof, record intent           │ │
  │  └─────────────────────────────────────────────────────────┘ │
  │                           │                                   │
  │                           ▼                                   │
  │  Step 3: Release on Destination Chain                        │
  │  ┌─────────────────────────────────────────────────────────┐ │
  │  │ Solana: Mint/release 100 USDC to alice's address        │ │
  │  └─────────────────────────────────────────────────────────┘ │
  │                           │                                   │
  │                           ▼                                   │
  │  Step 4: Finalize                                            │
  │  ┌─────────────────────────────────────────────────────────┐ │
  │  │ Update balances, emit events, notify user               │ │
  │  └─────────────────────────────────────────────────────────┘ │
  │                                                               │
  └──────────────────────────────────────────────────────────────┘
```

---

## Security Model

### Defense in Depth

```
┌────────────────────────────────────────────────────────────────┐
│  Layer 1: Network Security                                      │
│  └─ DDoS protection, WAF, rate limiting                        │
├────────────────────────────────────────────────────────────────┤
│  Layer 2: Application Security                                  │
│  └─ Authentication, authorization, input validation            │
├────────────────────────────────────────────────────────────────┤
│  Layer 3: Custody Security                                      │
│  └─ HSM, threshold signatures, key rotation                    │
├────────────────────────────────────────────────────────────────┤
│  Layer 4: Policy Enforcement                                    │
│  └─ Spending limits, withdrawal delays, multi-sig              │
├────────────────────────────────────────────────────────────────┤
│  Layer 5: Monitoring & Response                                 │
│  └─ Real-time alerts, anomaly detection, incident response     │
└────────────────────────────────────────────────────────────────┘
```

### Key Security Features

| Feature | Description |
|---------|-------------|
| **HSM Storage** | Private keys never leave hardware security modules |
| **MPC Signing** | No single point of failure for transaction signing |
| **Cold Storage** | Majority of funds in air-gapped cold wallets |
| **Withdrawal Delays** | Time-locked withdrawals for large amounts |
| **Audit Logging** | Immutable logs of all operations |

---

## 1Click API Integration

Just Nobody uses **NEAR 1Click API** powered by **Chain Signatures** for multichain transaction signing. This eliminates the need for custom key management - NEAR's decentralized MPC network handles all signing.

### What is 1Click API?

| Feature | Description |
|---------|-------------|
| **Chain Signatures** | Decentralized MPC network for multichain signing |
| **Intent-Based** | Express what you want, not how to do it |
| **Gasless** | Multichain Gas Relayer handles fees across chains |
| **Account Aggregation** | One NEAR account controls addresses on all chains |

### Architecture with 1Click API

```
┌─────────────────────────────────────────────────────────────────────────┐
│                         Just Nobody + 1Click API                         │
├─────────────────────────────────────────────────────────────────────────┤
│                                                                          │
│  ┌──────────────┐         ┌──────────────┐         ┌──────────────┐     │
│  │   User       │         │  Just Nobody │         │  1Click API  │     │
│  │  (alice.near)│         │   Backend    │         │    (NEAR)    │     │
│  └──────┬───────┘         └──────┬───────┘         └──────┬───────┘     │
│         │                        │                        │              │
│         │  1. Sign intent        │                        │              │
│         │  with NEAR wallet      │                        │              │
│         │───────────────────────▶│                        │              │
│         │                        │                        │              │
│         │                        │  2. POST /quote        │              │
│         │                        │───────────────────────▶│              │
│         │                        │                        │              │
│         │                        │  3. Return quote +     │              │
│         │                        │     deposit address    │              │
│         │                        │◀───────────────────────│              │
│         │                        │                        │              │
│         │                        │  4. Execute intent     │              │
│         │                        │     via Chain Sigs     │              │
│         │                        │───────────────────────▶│              │
│         │                        │                        │              │
│         │                        │        ┌───────────────┴────────┐    │
│         │                        │        │    MPC Network         │    │
│         │                        │        │  (Chain Signatures)    │    │
│         │                        │        │                        │    │
│         │                        │        │  Sign for:             │    │
│         │                        │        │  • Ethereum            │    │
│         │                        │        │  • Solana              │    │
│         │                        │        │  • Bitcoin             │    │
│         │                        │        │  • Base, Polygon...    │    │
│         │                        │        └────────────────────────┘    │
│         │                        │                        │              │
│         │  5. Return tx_hash     │                        │              │
│         │◀───────────────────────│◀───────────────────────│              │
│         │                        │                        │              │
│  └──────┴───────┘         └──────┴───────┘         └──────┴───────┘     │
│                                                                          │
└─────────────────────────────────────────────────────────────────────────┘
```

### 1Click API Endpoints

| Endpoint | Method | Description |
|----------|--------|-------------|
| `/v1/quote` | POST | Get quote for cross-chain swap/transfer |
| `/v1/intent` | POST | Submit intent for execution |
| `/v1/intent/:id` | GET | Get intent status |
| `/v1/supported-tokens` | GET | List supported tokens |

### Cross-Chain Swap Flow

```
┌─────────────────────────────────────────────────────────────────────────┐
│                    1Click API Swap Flow                                  │
├─────────────────────────────────────────────────────────────────────────┤
│                                                                          │
│  User Intent: "Swap 1 ETH on Ethereum for USDC on Solana"               │
│                                                                          │
│  Step 1: REQUEST QUOTE                                                   │
│  ┌────────────────────────────────────────────────────────────────┐     │
│  │  POST https://1click.chainabstraction.org/v1/quote             │     │
│  │  {                                                              │     │
│  │    "origin_token": "eth:0x...",                                 │     │
│  │    "destination_token": "sol:USDC",                             │     │
│  │    "amount": "1000000000000000000",                             │     │
│  │    "user_address": "alice.near"                                 │     │
│  │  }                                                              │     │
│  └────────────────────────────────────────────────────────────────┘     │
│                              │                                           │
│                              ▼                                           │
│  Step 2: RECEIVE QUOTE + DEPOSIT ADDRESS                                 │
│  ┌────────────────────────────────────────────────────────────────┐     │
│  │  Response:                                                      │     │
│  │  {                                                              │     │
│  │    "quote_id": "...",                                           │     │
│  │    "deposit_address": "0x...",  ← Unique per intent             │     │
│  │    "output_amount": "3500.00",                                  │     │
│  │    "expires_at": 1704067200                                     │     │
│  │  }                                                              │     │
│  └────────────────────────────────────────────────────────────────┘     │
│                              │                                           │
│                              ▼                                           │
│  Step 3: DEPOSIT TO ADDRESS (via Chain Signatures)                       │
│  ┌────────────────────────────────────────────────────────────────┐     │
│  │  1Click API uses MPC to sign deposit tx from alice.near's      │     │
│  │  derived Ethereum address to the deposit_address               │     │
│  └────────────────────────────────────────────────────────────────┘     │
│                              │                                           │
│                              ▼                                           │
│  Step 4: AUTO-EXECUTION                                                  │
│  ┌────────────────────────────────────────────────────────────────┐     │
│  │  Solver detects deposit → Releases USDC on Solana to           │     │
│  │  alice.near's derived Solana address                           │     │
│  └────────────────────────────────────────────────────────────────┘     │
│                                                                          │
└─────────────────────────────────────────────────────────────────────────┘
```

### Key Derivation via Chain Signatures

NEAR's MPC network derives addresses deterministically from NEAR accounts:

```
alice.near (NEAR Account)
        │
        │  Chain Signatures MPC Network
        ▼
        ├── ethereum  → 0x742d35Cc6634C0532925a3b844Bc454e4438f44e
        ├── solana    → 7EcDhSYGxXyscszYEp35KHN8vSXoQp6x3mNL7hHf2BxD
        ├── bitcoin   → bc1qxy2kgdygjrsqtzq2n0yrf2493p83kkfjhx0wlh
        ├── base      → 0x742d35Cc6634C0532925a3b844Bc454e4438f44e
        └── polygon   → 0x742d35Cc6634C0532925a3b844Bc454e4438f44e
```

### Multichain Gas Relayer

Users don't need native gas tokens on each chain:

| Feature | How It Works |
|---------|--------------|
| **Pay with NEAR** | Gas fees paid in NEAR, relayer converts |
| **Pay with NEP-141** | Use any NEAR token for gas |
| **Bundled Fees** | Gas included in swap quotes |

### Integration Code Example

```typescript
import { OneClickClient } from '@near/1click-sdk';

const client = new OneClickClient({
  nearAccountId: 'alice.near',
  network: 'mainnet'
});

// Get quote for cross-chain swap
const quote = await client.getQuote({
  originToken: { chain: 'ethereum', address: '0x...' },
  destinationToken: { chain: 'solana', symbol: 'USDC' },
  amount: '1000000000000000000' // 1 ETH in wei
});

// Execute the swap (signs via Chain Signatures)
const result = await client.executeIntent(quote.quoteId);

console.log('Tx Hash:', result.txHash);
console.log('Output:', result.outputAmount); // USDC on Solana
```

---

## Show Balance

Query balances across all chains for a NEAR account.

### Balance API Flow

```
┌─────────────────────────────────────────────────────────────────────────┐
│                         Show Balance Flow                                │
├─────────────────────────────────────────────────────────────────────────┤
│                                                                          │
│  GET /api/v1/balance/alice.near                                         │
│                              │                                           │
│                              ▼                                           │
│  ┌────────────────────────────────────────────────────────────────┐     │
│  │                    Derive All Addresses                         │     │
│  │                                                                 │     │
│  │  alice.near → ethereum: 0x742d35Cc...                          │     │
│  │            → solana:   7EcDhSYGx...                             │     │
│  │            → bitcoin:  bc1qxy2kg...                             │     │
│  │            → base:     0x742d35Cc...                            │     │
│  │            → polygon:  0x742d35Cc...                            │     │
│  └────────────────────────────────────────────────────────────────┘     │
│                              │                                           │
│                              ▼                                           │
│  ┌────────────────────────────────────────────────────────────────┐     │
│  │                    Query Each Chain RPC                         │     │
│  │                                                                 │     │
│  │  Parallel queries to:                                          │     │
│  │  • Ethereum mainnet RPC                                        │     │
│  │  • Solana mainnet RPC                                          │     │
│  │  • Bitcoin Electrum                                            │     │
│  │  • Base RPC                                                    │     │
│  │  • Polygon RPC                                                 │     │
│  └────────────────────────────────────────────────────────────────┘     │
│                              │                                           │
│                              ▼                                           │
│  ┌────────────────────────────────────────────────────────────────┐     │
│  │                    Aggregate Response                           │     │
│  │                                                                 │     │
│  │  {                                                              │     │
│  │    "near_address": "alice.near",                                │     │
│  │    "total_usd": "12,450.00",                                    │     │
│  │    "balances": [                                                │     │
│  │      { "chain": "ethereum", "token": "ETH", "amount": "2.5" },  │     │
│  │      { "chain": "ethereum", "token": "USDC", "amount": "5000" },│     │
│  │      { "chain": "solana", "token": "SOL", "amount": "50" },     │     │
│  │      { "chain": "bitcoin", "token": "BTC", "amount": "0.1" }    │     │
│  │    ]                                                            │     │
│  │  }                                                              │     │
│  └────────────────────────────────────────────────────────────────┘     │
│                                                                          │
└─────────────────────────────────────────────────────────────────────────┘
```

### Balance API Endpoints

| Endpoint | Method | Description |
|----------|--------|-------------|
| `/api/v1/balance/:near_address` | GET | Get all balances for a NEAR account |
| `/api/v1/balance/:near_address/:chain` | GET | Get balance on specific chain |
| `/api/v1/balance/:near_address/:chain/:token` | GET | Get specific token balance |

### Balance Code Example

```typescript
// Get all balances for alice.near
const response = await fetch('/api/v1/balance/alice.near');
const balances = await response.json();

console.log('Total USD:', balances.total_usd);
balances.balances.forEach(b => {
  console.log(`${b.chain}: ${b.amount} ${b.token}`);
});

// Output:
// Total USD: $12,450.00
// ethereum: 2.5 ETH
// ethereum: 5000 USDC
// solana: 50 SOL
// bitcoin: 0.1 BTC
```

---

## Transfer

Transfer tokens within the same chain or across chains using 1Click API.

### Same-Chain Transfer Flow

```
┌─────────────────────────────────────────────────────────────────────────┐
│                      Same-Chain Transfer Flow                            │
├─────────────────────────────────────────────────────────────────────────┤
│                                                                          │
│  Intent: "Transfer 100 USDC on Ethereum from alice.near to bob.near"    │
│                                                                          │
│  Step 1: BUILD TRANSFER REQUEST                                          │
│  ┌────────────────────────────────────────────────────────────────┐     │
│  │  POST /api/v1/transfer                                          │     │
│  │  {                                                              │     │
│  │    "from": "alice.near",                                        │     │
│  │    "to": "bob.near",                                            │     │
│  │    "chain": "ethereum",                                         │     │
│  │    "token": "USDC",                                             │     │
│  │    "amount": "100"                                              │     │
│  │  }                                                              │     │
│  └────────────────────────────────────────────────────────────────┘     │
│                              │                                           │
│                              ▼                                           │
│  Step 2: DERIVE ADDRESSES                                                │
│  ┌────────────────────────────────────────────────────────────────┐     │
│  │  alice.near → 0x742d35Cc6634C0532925a3b844Bc454e4438f44e (from)│     │
│  │  bob.near   → 0x8a2d15Aa5523B0421825a4c744Dc353e3327e33d (to)  │     │
│  └────────────────────────────────────────────────────────────────┘     │
│                              │                                           │
│                              ▼                                           │
│  Step 3: SIGN VIA CHAIN SIGNATURES                                       │
│  ┌────────────────────────────────────────────────────────────────┐     │
│  │  1Click API signs ERC-20 transfer using MPC network            │     │
│  │  USDC.transfer(bob_eth_address, 100_000_000)                   │     │
│  └────────────────────────────────────────────────────────────────┘     │
│                              │                                           │
│                              ▼                                           │
│  Step 4: BROADCAST & CONFIRM                                             │
│  ┌────────────────────────────────────────────────────────────────┐     │
│  │  Submit to Ethereum → Wait for confirmation → Return tx_hash   │     │
│  └────────────────────────────────────────────────────────────────┘     │
│                                                                          │
└─────────────────────────────────────────────────────────────────────────┘
```

### Cross-Chain Transfer Flow

```
┌─────────────────────────────────────────────────────────────────────────┐
│                      Cross-Chain Transfer Flow                           │
├─────────────────────────────────────────────────────────────────────────┤
│                                                                          │
│  Intent: "Transfer 100 USDC from Ethereum to Solana for alice.near"     │
│                                                                          │
│  Step 1: REQUEST QUOTE FROM 1CLICK API                                   │
│  ┌────────────────────────────────────────────────────────────────┐     │
│  │  POST https://1click.chainabstraction.org/v1/quote             │     │
│  │  {                                                              │     │
│  │    "origin_token": "eth:USDC",                                  │     │
│  │    "destination_token": "sol:USDC",                             │     │
│  │    "amount": "100000000",   // 100 USDC                         │     │
│  │    "user_address": "alice.near"                                 │     │
│  │  }                                                              │     │
│  │                                                                 │     │
│  │  Response: { deposit_address: "0x...", output_amount: "99.50" } │     │
│  └────────────────────────────────────────────────────────────────┘     │
│                              │                                           │
│                              ▼                                           │
│  Step 2: DEPOSIT ON SOURCE CHAIN (via Chain Signatures)                  │
│  ┌────────────────────────────────────────────────────────────────┐     │
│  │  MPC signs USDC transfer from alice.near's ETH address         │     │
│  │  to the 1Click deposit_address                                 │     │
│  └────────────────────────────────────────────────────────────────┘     │
│                              │                                           │
│                              ▼                                           │
│  Step 3: SOLVER EXECUTES CROSS-CHAIN                                     │
│  ┌────────────────────────────────────────────────────────────────┐     │
│  │  Solver detects deposit → Finds liquidity → Executes on Solana │     │
│  └────────────────────────────────────────────────────────────────┘     │
│                              │                                           │
│                              ▼                                           │
│  Step 4: RECEIVE ON DESTINATION                                          │
│  ┌────────────────────────────────────────────────────────────────┐     │
│  │  99.50 USDC arrives at alice.near's Solana address             │     │
│  │  (7EcDhSYGxXyscszYEp35KHN8vSXoQp6x3mNL7hHf2BxD)                │     │
│  └────────────────────────────────────────────────────────────────┘     │
│                                                                          │
└─────────────────────────────────────────────────────────────────────────┘
```

### Transfer API Endpoints

| Endpoint | Method | Description |
|----------|--------|-------------|
| `/api/v1/transfer` | POST | Execute same-chain transfer |
| `/api/v1/transfer/cross-chain` | POST | Execute cross-chain transfer |
| `/api/v1/transfer/:id` | GET | Get transfer status |
| `/api/v1/transfer/history/:near_address` | GET | Get transfer history |

### Transfer Code Examples

```typescript
// Same-chain transfer
const sameChain = await fetch('/api/v1/transfer', {
  method: 'POST',
  body: JSON.stringify({
    from: 'alice.near',
    to: 'bob.near',
    chain: 'ethereum',
    token: 'USDC',
    amount: '100'
  })
});
const result = await sameChain.json();
console.log('Tx Hash:', result.tx_hash);

// Cross-chain transfer
const crossChain = await fetch('/api/v1/transfer/cross-chain', {
  method: 'POST',
  body: JSON.stringify({
    from: 'alice.near',
    from_chain: 'ethereum',
    to_chain: 'solana',
    token: 'USDC',
    amount: '100'
  })
});
const crossResult = await crossChain.json();
console.log('Intent ID:', crossResult.intent_id);
console.log('Expected Output:', crossResult.output_amount);
```

---

## Data Model

### Core Entities

```
┌──────────────┐       ┌──────────────┐       ┌──────────────┐
│    Wallet    │       │   Account    │       │   Balance    │
├──────────────┤       ├──────────────┤       ├──────────────┤
│ id           │───┐   │ id           │───┐   │ id           │
│ near_address │   │   │ wallet_id    │   │   │ account_id   │
│ created_at   │   └──▶│ network      │   └──▶│ token        │
│ status       │       │ address      │       │ amount       │
└──────────────┘       │ derived_path │       │ updated_at   │
                       │ created_at   │       └──────────────┘
                       └──────────────┘
                              │
                              ▼
                       ┌──────────────┐
                       │ Transaction  │
                       ├──────────────┤
                       │ id           │
                       │ from_account │
                       │ to_account   │
                       │ amount       │
                       │ token        │
                       │ status       │
                       │ tx_hash      │
                       │ created_at   │
                       └──────────────┘
```

---

## Technology Stack

| Layer | Technology |
|-------|------------|
| **Frontend** | React, TypeScript, TailwindCSS |
| **Backend** | Node.js, Rust |
| **Database** | PostgreSQL, Redis |
| **Message Queue** | RabbitMQ / Kafka |
| **Key Management** | AWS CloudHSM / Hashicorp Vault |
| **Blockchain** | NEAR SDK, ethers.js, @solana/web3.js |
| **Monitoring** | Prometheus, Grafana, PagerDuty |

---

## Scalability

### Horizontal Scaling

```
                    ┌─────────────────┐
                    │  Load Balancer  │
                    └────────┬────────┘
                             │
         ┌───────────────────┼───────────────────┐
         ▼                   ▼                   ▼
┌─────────────────┐ ┌─────────────────┐ ┌─────────────────┐
│   API Server 1  │ │   API Server 2  │ │   API Server N  │
└────────┬────────┘ └────────┬────────┘ └────────┬────────┘
         │                   │                   │
         └───────────────────┼───────────────────┘
                             ▼
                    ┌─────────────────┐
                    │  Intent Queue   │
                    └────────┬────────┘
                             │
         ┌───────────────────┼───────────────────┐
         ▼                   ▼                   ▼
┌─────────────────┐ ┌─────────────────┐ ┌─────────────────┐
│  Solver Node 1  │ │  Solver Node 2  │ │  Solver Node N  │
└─────────────────┘ └─────────────────┘ └─────────────────┘
```

---

## Future Considerations

- [ ] ZK-proof integration for privacy
- [ ] Account abstraction (ERC-4337)
- [ ] Social recovery mechanisms
- [ ] DAO governance integration
- [ ] Cross-chain NFT support

---

*Last updated: December 2024*
