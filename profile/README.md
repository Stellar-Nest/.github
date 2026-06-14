<p align="center">
  <img src="logo.svg" width="200" alt="Stellanest Logo" />
</p>

<h1 align="center">Stellanest</h1>

<p align="center">
  <img src="https://img.shields.io/badge/Stellar-Nest-blueviolet?style=for-the-badge&logo=stellar&logoColor=white" alt="Stellanest" />
</p>

<p align="center">
  <strong>Decentralized real estate index trading on Stellar</strong><br/>
  Trade city real estate markets like stocks — without owning property.
</p>

<p align="center">
  <a href="https://stellarnest.netlify.app/">🌐 Live App</a> ·
  <a href="#-repositories">📦 Repositories</a> ·
  <a href="#-architecture">🏗️ Architecture</a> ·
  <a href="#-getting-started">🚀 Get Started</a>
</p>

---

## What is Stellanest?

Stellanest lets users trade **synthetic real estate indices** for cities worldwide — think "buy the New York housing market" or "short Tokyo real estate" — all on **Stellar**, where transactions cost **$0.00001** and settle in **5 seconds**.

Real estate is the world's largest asset class at **$380 trillion**, yet 99% of people can only access it by buying physical property. Stellanest changes that by making city-level real estate markets tradable as on-chain index tokens.

| Action | Description |
|---|---|
| **Go Long** | Buy a city index token — profit when that city's real estate appreciates |
| **Go Short** | Short a city index — profit when prices decline |
| **Pair Trade** | Long one city, short another (e.g., long Lagos / short London) |
| **Hedge** | Property owners hedge their exposure by shorting their city's index |
| **Portfolio** | Build a diversified real estate portfolio across 20+ cities globally |
| **Trade 24/7** | No market hours. No geographic restrictions. 5-second settlement. |

---

## Why Stellar?

Stellar isn't just "another chain we're deploying on." It's the only chain that has all of these natively:

| Stellar Feature | Why It Matters for Real Estate |
|---|---|
| **Built-in DEX (SDEX)** | City index tokens trade natively on the chain — no custom marketplace, no smart contract risk |
| **Asset Authorization Flags** | Protocol-level `AUTH_REQUIRED`, `AUTH_REVOCABLE`, `AUTH_CLAWBACK` for regulatory compliance |
| **SEP-8 (Regulated Assets)** | Every trade passes compliance checks before execution — satisfies regulators on-chain |
| **Soroban Smart Contracts** | Rust-based contracts for index calculation, position management, and liquidation |
| **$1.8B RWA Value** | Franklin Templeton, Ondo, WisdomTree already on Stellar — real estate is the logical next asset class |
| **$0.00001 per tx** | 10,000 trades/day costs $0.10. Makes micro-transactions and frequent rebalancing viable |

---

## 📦 Repositories

| Repository | Stack | Description |
|---|---|---|
| [**stellanest-contracts**](https://github.com/Stellar-Nest/stellanest-contracts) | Rust / Soroban | Smart contracts — index calculator, position manager, collateral vault, price oracle, token factory |
| [**stellanest-api**](https://github.com/Stellar-Nest/stellanest-api) | Rust / Axum | Backend API — indices, positions, orders, auth (SEP-10), compliance (SEP-8), webhooks |
| [**stellanest-web**](https://github.com/Stellar-Nest/stellanest-web) | Next.js / TypeScript | Trading dashboard — order book, charts (TradingView), portfolio manager, embeddable widget |
| [**stellanest-indexer**](https://github.com/Stellar-Nest/stellanest-indexer) | Rust | Stellar ledger watcher — indexes DEX trades, contract events, position health, oracle feeds |
| [**stellanest-oracle**](https://github.com/Stellar-Nest/stellanest-oracle) | Rust | Oracle aggregator — fetches real estate data from multiple sources, aggregates, submits on-chain |

---

## 🏗️ Architecture

Stellanest is a five-layer system:

```
┌─────────────────────────────────────────────────────────────┐
│  CLIENT LAYER                                                │
│  Trading Dashboard · Portfolio Manager · Charts · Widget     │
├─────────────────────────────────────────────────────────────┤
│  API LAYER                                                   │
│  Index Service · Position Service · Compliance · Auth        │
│  Oracle Aggregator · Analytics · WebSockets                  │
├─────────────────────────────────────────────────────────────┤
│  SMART CONTRACT LAYER (Soroban)                              │
│  Index Calculator · Position Manager · Collateral Vault      │
│  Price Oracle · Index Token Factory                          │
├─────────────────────────────────────────────────────────────┤
│  INDEXER LAYER                                               │
│  DEX Trade Tracker · Position Monitor · Oracle Feed Indexer  │
├─────────────────────────────────────────────────────────────┤
│  STELLAR NETWORK                                             │
│  Built-in DEX (SDEX) · Asset Auth Flags · SEP-8 Compliance  │
│  USDC · SEP-24 Fiat Ramps · Soroban Contracts               │
└─────────────────────────────────────────────────────────────┘
```

### Stack

| Layer | Technology | Rationale |
|---|---|---|
| **Frontend** | Next.js 14+, TypeScript, Tailwind CSS | SSR for SEO, React ecosystem, fast iteration |
| **Charts** | TradingView Lightweight Charts | Industry-standard financial charting |
| **Backend** | Rust (Axum) + Tokio | Memory-safe, high-performance async for real-time order books and WebSockets |
| **Database** | PostgreSQL + TimescaleDB | Relational data + time-series optimized for index history and trades |
| **Cache** | Redis | Session cache, rate limiting, real-time price cache |
| **Contracts** | Rust on Soroban | Stellar's native smart contract platform |
| **Auth** | SEP-10 challenge-response | Stellar-native wallet authentication |
| **Hosting** | Vercel (frontend) + Fly.io (backend) + Stellar mainnet (contracts) | Low-cost, auto-scaling |

### Smart Contracts

| Contract | Purpose |
|---|---|
| **Index Calculator** | Manages city indices — weighted average from multiple data sources, outlier detection, history |
| **Position Manager** | Opens/closes long/short positions, calculates P&L, triggers liquidation |
| **Collateral Vault** | Holds USDC collateral, isolated from position manager for security |
| **Price Oracle** | Aggregates price submissions from multiple oracles using weighted median |
| **Index Token Factory** | Creates Stellar assets for city indices and position NFTs (SEP-0048) |

### Data Sources per City

| City | Primary Source | Secondary Source |
|---|---|---|
| New York (NYC) | Zillow ZHVI | US Census HPI |
| London (LON) | UK Land Registry | ONS HPI |
| Lagos (LAG) | Numbeo Property Index | FBS Land Registry |
| Tokyo (TOK) | MLIT Land Price | Numbeo Property Index |
| Dubai (DUB) | DLD Transaction Data | Numbeo Property Index |
| Mumbai (MUM) | NHB RESIDEX | Numbeo Property Index |
| + more cities | Various local sources | Numbeo / government stats |

---

## 🚀 Getting Started

### Prerequisites

- [Rust](https://rustup.rs/) (latest stable)
- [Node.js](https://nodejs.org/) 18+
- [Soroban CLI](https://soroban.stellar.org/docs/getting-started/setup)
- [PostgreSQL](https://www.postgresql.org/) with [TimescaleDB](https://www.timescale.com/)
- [Redis](https://redis.io/)
- A Stellar wallet ([Freighter](https://www.freighter.app/) or [Albedo](https://albedo.link/))

### Quick Start

```bash
# Clone the repos
git clone https://github.com/Stellar-Nest/stellanest-contracts.git
git clone https://github.com/Stellar-Nail/stellanest-api.git
git clone https://github.com/Stellar-Nest/stellanest-web.git
git clone https://github.com/Stellar-Nest/stellanest-indexer.git
git clone https://github.com/Stellar-Nest/stellanest-oracle.git

# Build smart contracts
cd stellanest-contracts
cargo build --release

# Start the backend API
cd ../stellanest-api
cargo run

# Start the frontend
cd ../stellanest-web
npm install
npm run dev

# Start the indexer
cd ../stellanest-indexer
cargo run

# Start the oracle aggregator
cd ../stellanest-oracle
cargo run
```

---

## 💡 Use Cases

**Global Macro Trader**
> "I believe emerging market real estate will outperform developed markets."
> Long: Lagos, Nairobi, Mumbai. Short: London, Tokyo.

**San Francisco Renter (Hedge)**
> "I pay $3,500/month rent. I want to hedge my housing cost exposure."
> Short the SFO index. If SF real estate drops, position profits offset rent.

**Nigerian Investor (Global Access)**
> "I want exposure to NY, London, and Dubai real estate, but I can't buy property there."
> Buy NYC-RE, LON-RE, DUB-RE index tokens with USDC. No geographic restrictions.

**Institutional Portfolio Manager**
> "We need real estate allocation in our crypto portfolio."
> Allocate across 10 city indices via Stellar DEX with institutional-grade compliance.

---

## 🏆 Competitive Landscape

| Feature | Stellanest | Parcl (Solana) | Lofty.ai | RealT | REITs |
|---|---|---|---|---|---|
| Synthetic index trading | ✅ | Partial (pivoting) | ❌ | ❌ | ❌ |
| City-level granularity | 20+ cities | 70K+ markets | Per property | Per property | Baskets |
| Long/short with leverage | ✅ (1-10x) | ✅ | ❌ | ❌ | ❌ |
| Transaction cost | $0.00001 | $0.001 | $0.001 | $1-10 | N/A |
| Compliance layer | SEP-8 (native) | None | KYC | KYC | SEC |
| Built-in DEX | ✅ (protocol) | ❌ (Raydium) | ❌ | ❌ | ❌ |
| Settlement speed | 5 seconds | 0.4 seconds | Seconds | Minutes | T+2 days |

**Stellanest's moat:** Only synthetic real estate index platform on a chain with $1.8B existing RWA value, protocol-level compliance, and a built-in DEX.

---

## 📊 Success Metrics (6 months post-launch)

| Metric | Target |
|---|---|
| City indices live | 20+ |
| Trading volume | $5M+ cumulative |
| Positions opened | 5,000+ |
| Unique traders | 1,000+ |
| Total collateral locked | $500K+ |
| New Stellar wallets created | 2,000+ |

---

## 🤝 Contributing

We welcome contributions! Each repository has its own contribution guidelines. Check the individual repo READMEs for details.

1. Fork the repository
2. Create a feature branch (`git checkout -b feature/amazing-feature`)
3. Commit your changes (`git commit -m 'Add amazing feature'`)
4. Push to the branch (`git push origin feature/amazing-feature`)
5. Open a Pull Request

---

## 📄 License

See individual repositories for license details.

---

<p align="center">
  Built on <a href="https://stellar.org">Stellar</a> — the blockchain built for real-world assets.<br/>
  <a href="https://stellarnest.netlify.app/">stellarnest.netlify.app</a>
</p>
