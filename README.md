# ArkGuard

ArkGuard is an AI-assisted **BNB Smart Chain (BSC)** token risk scanner that helps users identify red flags before interacting with a contract.

ArkGuard combines **on-chain reads** (BSC RPC) with **market data sources** to generate a clear risk score, key checks, and an investor-friendly summary.  
Powered by **XRP1B**.

## Technology Stack

- **Blockchain**: BNB Smart Chain (BSC) + EVM-compatible networks (read-only support)
- **On-chain access**: BSC RPC (EVM JSON-RPC via Web3/Web3.py)
- **Backend**: Python (FastAPI) + Web3.py
- **Market data**: DexScreener API (optional: Moralis for holders)
- **AI**: OpenAI API (for structured JSON verdicts)
- **Database**: SQLAlchemy + Alembic

## Supported Networks

- **BNB Smart Chain Mainnet** (Chain ID: 56)

> Note: ArkGuard can be extended to other EVM networks, but **BSC is the primary supported network** for the public beta.

## Contract Addresses

ArkGuard does **not** require proprietary smart contracts to operate. It analyzes **third-party token contracts** deployed on BNB Chain.

If you want to verify the ecosystem powering ArkGuard:
- **XRP1B (BNB Chain)**: `0x5a0b00a7dd843b35cc57b6b93688003e9efd4444`

## Features

- **Token risk scoring** based on on-chain and market signals
- **Ownership/admin control signals** (when the contract exposes owner patterns)
- **Liquidity presence & pool context** (V2 pair detection + market liquidity snapshot)
- **Holder distribution insights** (with optional holders API integration)
- **Market behavior snapshot** (liquidity/volume/price activity via DexScreener)
- **Human-readable summary** for non-technical users (AI-generated)

## How ArkGuard Works (High Level)

1. **On-chain (BSC RPC)**  
   Reads contract code and basic ERC-20 data, checks common patterns, and attempts to detect liquidity pair context.

2. **Market intelligence**  
   Pulls market data (e.g., liquidity/volume) to avoid false conclusions caused by RPC limitations.

3. **AI verdict (structured JSON)**  
   Produces a final score, risk level, summary, and actionable tips.

## BNB Chain Deployment Intent

ArkGuard is built and optimized for **BNB Smart Chain**:
- Primary network: **BSC Mainnet (Chain ID 56)**
- Uses BSC RPC endpoints and BSC-specific market data routing (DexScreener BSC)

This repository exists to document ArkGuard for BNB Chain ecosystem indexing and tracking.

## Status

- **Public Beta**: In progress (preview)
- The output is **informational only** and **not financial advice**.

## Roadmap (Post-Beta)

- Honeypot simulation & **buy/sell tax** estimation
- Liquidity **lock/burn** status and **lock expiration** reporting (e.g., PinkSale and other lockers)
- Expanded bytecode heuristics (blacklist, mint, hidden transfer logic, proxy patterns)
- Improved holder analysis with **LP address exclusion** and entity labeling
- Continuous learning loop based on community-submitted scans (with privacy safeguards)

## Links

- Website: https://arkguard.xrp1b.com
- X (Twitter): https://x.com/XRP1B
- Demo (Youtube): https://www.youtube.com/watch?v=MXHcgcS1480
