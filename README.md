# SolMind

An autonomous Solana trading system built in Rust, combining LLM-powered decision-making (`rig-core`), MongoDB persistence (`rig-mongodb`), and Solana DEX execution (`rig-solana-trader`).

## Overview

**SolMind** integrates real-time market data feeds, AI agent reasoning, vector-store memory, and on-chain Solana execution into a modular Rust workspace.

### Workspace Structure

- `rig-solana-trader/` — Main trading application, autonomous agents, wallet management, Jupiter DEX execution, market data clients (Birdeye / Pump.fun), and Twitter/X integration.
- `rig-core/` — Core LLM framework providing abstractions over model providers (OpenAI, Anthropic, Cohere, Gemini, etc.) and vector stores.
- `rig-mongodb/` — MongoDB vector store and persistence layer.
- `src/` — Shared modules for `database` (`sync.rs`), `personality`, and `strategy` (`llm.rs`).

## Architecture & Modules (`rig-solana-trader/src/`)

- **`agents/`** — Autonomous trading agents powered by `rig-core` that coordinate analysis and execution.
- **`data_ingestion/` & `market_data/`** — Market data pipelines and clients for Birdeye and Pump.fun token/price feeds.
- **`analysis.rs` & `prediction/`** — Market analysis and price/trend prediction logic.
- **`decision/` & `strategy/`** — LLM-assisted decision-making and trading strategy evaluation.
- **`dex/` & `execution/`** — On-chain swap execution on Solana via the Jupiter HTTP API (`solana-sdk`, `solana-client`, `anchor-client`).
- **`wallet.rs` & `state.rs`** — Solana wallet keypair loading (`PRIVATE_KEY`) and runtime state management.
- **`database/` & `storage/`** — MongoDB persistence and vector storage integration via `rig-mongodb`.
- **`personality/` & `twitter/`** — Agent personality configuration and Twitter/X API v2 (`twitter-v2`) integration.
- **`bin/sync.rs`** — Standalone binary for syncing market data and database state.

## Features

- **Autonomous Solana Trading:** Executes swaps on Solana via the Jupiter HTTP API using `solana-sdk` and `anchor-client`.
- **LLM-Powered Strategy:** Uses `rig-core` and OpenAI models to evaluate market conditions and drive trading decisions.
- **Market Data:** Integrates with Birdeye and Pump.fun APIs for token and market data.
- **Persistence:** Stores state and vector data in MongoDB via `rig-mongodb`.
- **Social Integration:** Supports Twitter/X API v2 (`twitter-v2`) for sentiment or automated updates.

## Prerequisites

- [Rust](https://www.rust-lang.org/tools/install) (Edition 2021)
- [Docker & Docker Compose](https://docs.docker.com/get-docker/) (for running MongoDB or containerized services)
- A Solana RPC endpoint and wallet private key
- API keys for OpenAI, MongoDB, market data, and Twitter/X (as needed)

## Environment Variables

Create a `.env` file in `rig-solana-trader/` (or export these variables in your environment):

```env
# LLM
OPENAI_API_KEY=your_openai_api_key

# Solana
SOLANA_RPC_URL=https://api.mainnet-beta.solana.com
PRIVATE_KEY=your_solana_wallet_private_key

# Database
MONGODB_URI=mongodb://localhost:27017

# Market Data
BIRDEYE_API_KEY=your_birdeye_api_key
PUMPFUN_API_KEY=your_pumpfun_api_key

# Twitter / X
TWITTER_API_KEY=your_twitter_api_key
TWITTER_API_SECRET=your_twitter_api_secret
TWITTER_ACCESS_TOKEN=your_twitter_access_token
TWITTER_ACCESS_SECRET=your_twitter_access_secret
TWITTER_BEARER_TOKEN=your_twitter_bearer_token
```

## Getting Started

1. **Build the workspace:**
   ```bash
   cargo build
   ```

2. **Start supporting services (if using Docker):**
   ```bash
   cd rig-solana-trader
   docker-compose up -d
   ```

3. **Run the trader:**
   ```bash
   cd rig-solana-trader
   cargo run
   ```

4. **Run the sync binary:**
   ```bash
   cd rig-solana-trader
   cargo run --bin sync
   ```

## Examples & Testing

Several examples are available in `rig-solana-trader/examples/`:

```bash
cd rig-solana-trader

# Run the simple trader example
cargo run --example simple_trader

# Run the full system test example
cargo run --example test_full_system

# Run the vector store test example
cargo run --example test_vector_store
```

Run the test suite:

```bash
cargo test
```

## Contributing & License

- See [CONTRIBUTING.md](./CONTRIBUTING.md) for contribution guidelines.
- Licensed under the terms in [LICENSE](./LICENSE).
