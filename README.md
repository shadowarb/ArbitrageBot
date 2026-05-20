# ShadowArb Solana Arbitrage Bot

Low-latency Solana trading infrastructure for monitoring on-chain activity and executing automated trades.

ShadowArb's product vision is to scan markets continuously, filter execution costs, submit transactions quickly, and keep every result auditable on-chain. This repository contains a real Rust execution engine for that vision. The current implementation listens to selected wallets through Yellowstone gRPC, parses Pump.fun and PumpSwap trades, follows detected buys, and manages exits automatically.

> [!CAUTION]
> This is live trading software, not a simulator. Starting the binary can sign and submit mainnet transactions, spend SOL, pay priority fees and tips, and trade volatile tokens. There is currently no dry-run mode. Read the source, use a new low-balance hot wallet, and verify every setting before running it.

## What is implemented

- Real-time Solana transaction streaming through Yellowstone gRPC.
- Wallet-based transaction filtering for one or more target addresses.
- Pump.fun and PumpSwap instruction parsing.
- Automatic buy execution after a supported target-wallet buy is detected.
- Fixed local order sizing through `TOKEN_AMOUNT`; the bot does not copy the target wallet's exact position size.
- Slippage protection, capped by the code at 300 basis points (3%).
- Low-latency submission through Nozomi, with standard Solana RPC fallback.
- On-chain signature verification after submission.
- Automatic exit logic with take profit, stop loss, retracement, liquidity, and maximum-hold checks.
- Optional progressive selling.
- Optional Telegram trade and error notifications.
- In-memory token-account and PumpSwap pool caches with periodic cleanup.

## Current scope

The repository name and ShadowArb website describe the wider decentralized arbitrage product. 

At this revision:

- Pump.fun and PumpSwap are the implemented trading venues.
- Jupiter and OKX program IDs are used as subscription exclusions; they are not execution routes.
- Orca, Meteora, cross-chain arbitrage, derivatives hedging, and net-spread comparison are not implemented here.
- The bot follows detected **buys**. Target-wallet sells are not copied; the local selling strategy manages the exit.
- Runtime strategy defaults are compiled into `src/engine/selling_strategy.rs`; there is no complete strategy CLI or configuration file yet.
- Solana mainnet is the practical target. A devnet-safe execution path and dry-run mode are not included.

## How it works

```mermaid
flowchart LR
    A[Yellowstone gRPC] --> B[Target wallet filter]
    B --> C[Pump.fun / PumpSwap parser]
    C -->|Supported buy| D[Build local swap]
    D --> E[Sign with bot wallet]
    E --> F[Nozomi submission]
    F -->|Fallback| G[Solana RPC]
    F --> H[Verify signature]
    G --> H
    H --> I[Monitor token]
    I --> J[Take profit / stop loss / risk exit]
```

The top-level runtime is in `src/main.rs`. It loads `.env`, creates RPC clients and the signing wallet, initializes optional Telegram notifications and caches, then starts the Yellowstone copy-trading stream.

## Prerequisites

Install the following before building:

- Git.
- Rust stable with Cargo. Install it from <https://rustup.rs/>.
- A C/C++ build toolchain and OpenSSL development libraries required by Rust native-TLS dependencies.
- A Solana mainnet HTTP RPC endpoint.
- A Yellowstone gRPC endpoint and access token.
- A Nozomi endpoint for the primary low-latency submission path.
- A dedicated Solana hot wallet exported as a base58 keypair string.

Typical Linux packages:

```bash
sudo apt update
sudo apt install -y build-essential pkg-config libssl-dev
```

On macOS, install the Xcode Command Line Tools if they are not already available:

```bash
xcode-select --install
```

## Quick start

### 1. Enter the project

```bash
cd Solana-Arbitrage-Bot
```

If you cloned this folder as a standalone repository, enter the directory created by `git clone` instead.

### 2. Check the Rust toolchain

```bash
rustc --version
cargo --version
```

The crate uses Rust 2021 and Solana `2.1.14` dependencies. A current stable Rust toolchain is recommended.

### 3. Create the local environment file

```bash
cp .env.example .env
```

Replace all bundled example endpoints, tokens, and authorization values. Treat them as placeholders: they may be expired, rate-limited, revoked, or unsafe to share.

The following is a clean starting template for the variables used by the current runtime:

```dotenv
# Signing wallet. Base58 keypair string, not a mnemonic or JSON byte array.
PRIVATE_KEY=<BASE58_PRIVATE_KEY>

# Solana mainnet RPC.
RPC_HTTP=<HTTPS_SOLANA_RPC_URL>

# Yellowstone transaction stream.
YELLOWSTONE_GRPC_HTTP=<HTTPS_YELLOWSTONE_GRPC_URL>
YELLOWSTONE_GRPC_TOKEN=<YELLOWSTONE_ACCESS_TOKEN>

# Wallets to monitor.
COPY_TRADING_TARGET_ADDRESS=<SOLANA_WALLET_ADDRESS>
IS_MULTI_COPY_TRADING=false
PROTOCOL_PREFERENCE=auto

# Trade sizing and execution.
TOKEN_AMOUNT=0.001
SLIPPAGE=100
NOZOMI_URL=<HTTPS_NOZOMI_ENDPOINT>
NOZOMI_TIP_VALUE=0.001
UNIT_PRICE=20000
UNIT_LIMIT=200000

# Runtime compatibility settings currently required during startup.
TIME_EXCEED=1
COUNTER=1
MIN_DEV_BUY=0
MAX_DEV_BUY=1
IS_PROGRESSIVE_SELL=false

# Optional notifications. Leave both unset to disable Telegram.
# TELEGRAM_BOT_TOKEN=<TELEGRAM_BOT_TOKEN>
# TELEGRAM_CHAT_ID=<TELEGRAM_CHAT_ID>
```

For multiple target wallets:

```dotenv
COPY_TRADING_TARGET_ADDRESS=<WALLET_1>,<WALLET_2>,<WALLET_3>
IS_MULTI_COPY_TRADING=true
```

Do not leave `COPY_TRADING_TARGET_ADDRESS` empty. The current code does not reject an empty value before creating the Yellowstone subscription.

### 4. Review the safety-critical values

Before building or starting the bot, check at least these values:

| Variable | Meaning | Important behavior |
| --- | --- | --- |
| `PRIVATE_KEY` | Bot signing wallet | Must be a base58 keypair string. Never commit `.env`. |
| `RPC_HTTP` | Solana HTTP RPC | Used for account reads, blockhashes, fallback submission, and verification. |
| `YELLOWSTONE_GRPC_HTTP` | Yellowstone endpoint | Provides the processed transaction stream. |
| `YELLOWSTONE_GRPC_TOKEN` | Yellowstone access token | Sent as the gRPC `x-token`. |
| `COPY_TRADING_TARGET_ADDRESS` | Wallet filter | One address, or comma-separated addresses when multi-wallet mode is enabled. |
| `PROTOCOL_PREFERENCE` | Protocol fallback | `auto`, `pumpfun`, or `pumpswap`. Parsed transactions normally select their detected protocol. |
| `TOKEN_AMOUNT` | Local buy size in SOL | The local order size; it is not the copied wallet's order size. Start very small. |
| `SLIPPAGE` | Slippage in basis points | `100` means 1%. Values above `300` are capped at 3% by the runtime. |
| `NOZOMI_URL` | Submission endpoint | Primary send path used by current buy and sell execution. |
| `NOZOMI_TIP_VALUE` | Nozomi tip in SOL | Added to submitted transactions; default code fallback is `0.001`. |
| `UNIT_PRICE` | Compute unit price | Integer micro-lamports per compute unit; defaults to `20000`. |
| `UNIT_LIMIT` | Compute unit limit | Integer compute unit limit; defaults to `200000`. |
| `IS_PROGRESSIVE_SELL` | Exit mode | When `true`, sells can be split into multiple chunks. |

`TIME_EXCEED`, `COUNTER`, `MIN_DEV_BUY`, and `MAX_DEV_BUY` are loaded at startup and must be parseable even though their values are not currently enforced in the main transaction path. `MIN_DEV_BUY` and `MAX_DEV_BUY` are parsed as unsigned integers, so decimal values such as `0.1` become invalid and fall back to `0`.

Variables present in `.env.example` but not used by the current main path include `RPC_WSS`, `NETWORK`, `REGION`, `AUTH_HEADER`, and `BLOXROUTE_TIP_VALUE`. Jito and ZeroSlot helpers exist in the codebase, but the active buy and sell path calls Nozomi first.

### 5. Build without trading

These commands compile the project but do not start the bot or submit transactions:

```bash
cargo check
cargo build --release
```

The first build downloads Rust crates and a Git dependency, so it can take several minutes.

### 6. Fund only when ready

The signing wallet needs enough SOL for:

- The configured `TOKEN_AMOUNT` purchase.
- Solana network and priority fees.
- The configured Nozomi tip.
- Associated token-account rent when a new account is required.
- Exit transactions.

Use a newly created hot wallet with only the amount you are prepared to lose. Never use a treasury wallet, exchange deposit key, or wallet containing unrelated assets.

### 7. Start live trading

> [!WARNING]
> The next command is the live boundary. Once a supported target buy arrives, the bot may sign and broadcast a transaction immediately.

```bash
cargo run --release
```

Stop the foreground process with `Ctrl+C`.

For long-running deployments, build first and supervise the release binary with your own process manager:

```bash
./target/release/solana-vntr-sniper
```

The included `Makefile` has PM2 helpers, but they assume an existing PM2 process layout. For a first local run, use Cargo directly so logs and failures remain visible.

## Expected startup sequence

A healthy startup should show messages for these stages:

1. Environment and wallet initialization.
2. Optional Telegram initialization, or a message indicating notifications are unavailable.
3. Existing wallet token-account discovery.
4. Cache maintenance startup.
5. Yellowstone gRPC connection and subscription.
6. The main transaction-processing loop.

No trade is sent merely because the process starts. A transaction is built only after the stream delivers a supported buy involving a configured target address. However, this can happen immediately on an active wallet.

## Default exit behavior

The active strategy is defined in `SellingConfig::default()` and should be reviewed before funding a wallet. Important defaults currently include:

| Rule | Default |
| --- | ---: |
| Take profit | 2% |
| Stop loss | -5% |
| Maximum hold time | 1 hour |
| Retracement from highest price | 5% while still profitable |
| Minimum pool liquidity | 1 SOL |
| Progressive sell chunks | 3 |
| Delay between progressive chunks | 120 seconds |

These controls reduce some execution risk but do not guarantee that a sell will land or that a position can be exited. Congestion, stale blockhashes, missing liquidity, token restrictions, RPC failures, and adverse price movement can still cause losses.

## Project structure

```text
Solana-Arbitrage-Bot/
|-- src/
|   |-- main.rs                    # Runtime bootstrap and environment wiring
|   |-- common/
|   |   |-- config.rs              # RPC, wallet, sizing, and shared app state
|   |   |-- cache.rs               # Token-account and pool caches
|   |   `-- logger.rs              # Console logging
|   |-- engine/
|   |   |-- copy_trading.rs        # Yellowstone subscription and trade lifecycle
|   |   |-- transaction_parser.rs  # Pump.fun / PumpSwap event decoding
|   |   |-- selling_strategy.rs    # Automated exit rules
|   |   `-- swap.rs                # Protocol and swap enums
|   |-- dex/
|   |   |-- pump_fun.rs            # Pump.fun instruction construction
|   |   `-- pump_swap.rs           # PumpSwap pools and instruction construction
|   |-- core/
|   |   |-- token.rs               # Token-account utilities
|   |   `-- tx.rs                  # Signing, tips, submission, and fallback logic
|   `-- services/
|       |-- jito.rs                # Jito helper client
|       |-- nozomi.rs              # Nozomi endpoint and tip configuration
|       |-- zeroslot.rs            # ZeroSlot helper client
|       |-- telegram.rs            # Optional notifications
|       `-- cache_maintenance.rs   # Periodic cache cleanup
|-- .env.example                   # Environment template; replace sample credentials
|-- Cargo.toml                     # Rust package manifest
`-- Makefile                       # Build and optional PM2 helpers
```

## Troubleshooting

### The process appears to hang during configuration

`import_env_var` logs a missing variable and then loops indefinitely. Check that every required startup variable exists and has a parseable value. Pay special attention to `PRIVATE_KEY`, `RPC_HTTP`, `YELLOWSTONE_GRPC_HTTP`, `YELLOWSTONE_GRPC_TOKEN`, `SLIPPAGE`, `TOKEN_AMOUNT`, `TIME_EXCEED`, `COUNTER`, `MIN_DEV_BUY`, `MAX_DEV_BUY`, and `IS_PROGRESSIVE_SELL`.

### The private key is rejected

The loader calls Solana's `Keypair::from_base58_string`. A seed phrase, public address, or JSON array from a Solana CLI keypair file is not accepted directly. Use the base58 private key exported for a dedicated wallet and make sure no quotes or spaces were added.

### Yellowstone connects but no trades appear

- Confirm that the target address is valid and active.
- Confirm that multi-wallet mode matches the address format.
- Confirm that the target is trading through Pump.fun or PumpSwap.
- The subscription excludes failed and vote transactions and uses `processed` commitment.
- Jupiter and OKX-routed transactions are explicitly excluded by program ID.

### A transaction is submitted but not confirmed

- Check the signature on a Solana explorer.
- Verify the wallet has enough SOL for the trade, priority fee, tip, and account creation.
- Check RPC and Nozomi logs for rate limits or endpoint errors.
- Reduce `TOKEN_AMOUNT` and review `SLIPPAGE`.
- Remember that the Nozomi fallback uses `skip_preflight: true`, so submission does not prove execution success.

### Telegram does not initialize

Telegram is optional. Set both `TELEGRAM_BOT_TOKEN` and `TELEGRAM_CHAT_ID`, or leave both unset. A Telegram failure does not stop the trading loop.

### The first build fails while fetching a Git dependency

The `jito-block-engine-json-rpc-client` dependency is loaded from the `v2.1.1` branch of a GitHub repository. At the time this README was written, an anonymous fetch of that repository requested GitHub authentication. You therefore need access to that repository, or you must replace the dependency with an accessible compatible fork before the project can compile.

If your normal Git CLI is already authenticated but Cargo is not using it, retry with:

```bash
CARGO_NET_GIT_FETCH_WITH_CLI=true cargo check
```

This setting does not grant repository access by itself. If `git ls-remote` also asks for credentials or returns "repository not found," obtain access from the dependency owner or update the Git URL and branch in `Cargo.toml`.

## Security checklist

- Keep `.env` out of version control; it is already ignored by `.gitignore`.
- Rotate any token or endpoint credential that has been shared publicly.
- Use a dedicated wallet with a deliberately small balance.
- Never paste the private key into logs, issues, screenshots, or chat messages.
- Review `TOKEN_AMOUNT`, `SLIPPAGE`, tips, and compute fees before each run.
- Monitor the process and the wallet during initial live tests.
- Verify every transaction signature independently on-chain.
- Stop the process before changing `.env`; configuration is loaded at startup.
- Treat all trading returns shown by the website as product messaging, not a guarantee from this software.

## Development commands

```bash
# Fast compile validation
cargo check

# Optimized build
cargo build --release

# Format the Rust source
cargo fmt

# Run available Rust tests
cargo test

# Remove build artifacts
cargo clean
```

`cargo check`, `cargo build`, and `cargo test` do not start `main`. Tests should still be reviewed before use because future tests may introduce network fixtures or integration behavior.

## Risk disclosure

This software is experimental and is provided for engineering and research use. Automated trading involves private-key exposure, smart-contract risk, price volatility, MEV, failed transactions, endpoint outages, liquidity loss, and total loss of funds. Nothing in this repository or the ShadowArb website is financial advice or a promise of profit. You are responsible for reviewing the code, securing credentials, complying with applicable laws, and deciding whether to run it.
