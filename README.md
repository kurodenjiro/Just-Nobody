# Just Nobody

> A custody multichain wallet powered by NEAR Intent

## Overview

**Just Nobody** is a cutting-edge custody multichain wallet that leverages NEAR Intent to provide seamless cross-chain asset management. The wallet enables users to deposit, manage, and transact assets across multiple blockchain networks through a unified interface.

## Key Features

- **Multichain Support** - Manage assets across multiple blockchain networks from a single wallet
- **NEAR Intent Integration** - Utilize NEAR's powerful intent architecture for secure and efficient cross-chain operations
- **NEAR-Based Identity** - Use your NEAR address to derive addresses across all chains
- **Custodial Security** - Enterprise-grade custody solution for digital asset management

## Wallet Address Format

Your **NEAR address** is the master key that derives addresses on all supported chains:

```
<network>:<near_address>
```

### Examples

| Network | NEAR Address | Deposit Address |
|---------|--------------|------------------|
| `near` | `alice.near` | `alice.near` |
| `ethereum` | `alice.near` | `0x742d35Cc6634C0532925a3b844Bc454e4438f44e` |
| `solana` | `alice.near` | `7EcDhSYGxXyscszYEp35KHN8vSXoQp6x3mNL7hHf2BxD` |
| `base` | `alice.near` | `0x742d35Cc6634C0532925a3b844Bc454e4438f44e` |
| `polygon` | `alice.near` | `0x742d35Cc6634C0532925a3b844Bc454e4438f44e` |

## Supported Networks

- **NEAR** - Native integration
- **Ethereum** - EVM compatible
- **Solana** - SPL tokens support
- **Base** - Layer 2 scaling
- **Polygon** - Low-cost transactions
- *More networks coming soon...*

## How It Works

### 1. Deposit Flow
Users deposit assets to chain-specific addresses derived from their NEAR address. The NEAR Intent system handles the cross-chain bridging and custody.

### 2. Intent-Based Architecture
The wallet uses NEAR Intent to:
- Process cross-chain transactions
- Manage asset custody securely
- Execute user-defined intents across multiple chains

### 3. Unified Balance
Despite assets being on different chains, users see a unified balance and can transact seamlessly between networks.

## Architecture

```
┌─────────────────────────────────────────────────────────────┐
│                      Just Nobody Wallet                      │
├─────────────────────────────────────────────────────────────┤
│                                                              │
│  ┌─────────────┐    ┌─────────────┐    ┌─────────────┐      │
│  │   NEAR      │    │   NEAR      │    │   Custody   │      │
│  │   Intent    │───▶│   Protocol  │───▶│   Layer     │      │
│  └─────────────┘    └─────────────┘    └─────────────┘      │
│          │                                     │             │
│          ▼                                     ▼             │
│  ┌───────────────────────────────────────────────────┐      │
│  │              Multichain Connectors                 │      │
│  ├─────────┬─────────┬─────────┬─────────┬──────────┤       │
│  │  NEAR   │   ETH   │   SOL   │  Base   │  Polygon │       │
│  └─────────┴─────────┴─────────┴─────────┴──────────┘       │
│                                                              │
└─────────────────────────────────────────────────────────────┘
```

## Getting Started

*Coming soon...*

## Development

*Coming soon...*

## License

MIT

---

Built with ❤️ using NEAR Intent
