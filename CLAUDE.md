# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## Project Overview

RGB Lightning Node (RLN) is an RGB-enabled Lightning Network node daemon built on LDK (rust-lightning) and rgb-lib. It exposes a REST API (Axum) for managing Lightning channels that can carry RGB assets alongside Bitcoin payments.

## Build & Development Commands

```bash
# Build
cargo build
cargo build --profile reldebug    # optimized with debug symbols

# Install
cargo install --locked --path .

# Lint (CI runs this)
cargo clippy --all-targets -- -D warnings

# Format
cargo fmt
cargo fmt -- --check              # check only

# Tests (must be single-threaded due to shared regtest state)
cargo test -- --test-threads=1

# Run a single test
cargo test <test_name> -- --test-threads=1
```

Rust MSRV: **1.88.0**, edition 2021.

## Regtest Environment

Tests require Docker services running via `regtest.sh`:
```bash
./regtest.sh start                # start bitcoind, electrs, rgb-proxy-server
./regtest.sh mine <N>             # mine N blocks
./regtest.sh sendtoaddress <addr> <amt>
./regtest.sh stop                 # stop and clean up
```

Services (defined in `compose.yaml`): bitcoind (30.0), electrs (0.10.10), rgb-proxy-server (0.3.0).

## Architecture

### Module Dependency Graph

```
main.rs         Entry point, Axum router setup (69 REST endpoints), tracing init
├── args.rs     CLI argument parsing (clap)
├── auth.rs     Biscuit token authentication (admin/read-only/custom roles)
├── routes.rs   All REST endpoint handlers (~4300 lines, the bulk of business logic)
│   ├── ldk.rs      Core LDK integration: channel lifecycle, peer management, payments (~2500 lines)
│   ├── rgb.rs      RGB protocol wrapper: asset issuance, transfers, blind receive
│   ├── swap.rs     Atomic swap data structures
│   ├── backup.rs   Encrypted wallet backup/restore (ChaCha20Poly1305)
│   └── bitcoind.rs Bitcoin daemon RPC client
├── utils.rs    AppState (locked/unlocked model), shared helpers
├── disk.rs     Filesystem persistence, logging
└── error.rs    APIError enum (70+ variants) with HTTP status mapping
```

### Key Patterns

- **Locked/Unlocked state model**: `AppState` holds an `Option<Arc<UnlockedAppState>>`. Most endpoints require the wallet to be unlocked (init/unlock endpoints transition the state). A `changing_state` mutex guards state transitions.
- **rust-lightning as submodule**: The `rust-lightning/` directory is a git submodule with RGB-specific patches. Lightning crates use local path dependencies and `[patch.crates-io]` overrides in Cargo.toml.
- **Serial test execution**: Integration tests share a regtest environment and must run with `--test-threads=1`. Tests use `serial_test` crate annotations.
- **API structure**: All endpoints are in `routes.rs`, grouped by domain (node, bitcoin, assets, channels, payments, swaps, webhooks). Request/response types use serde for JSON serialization.

### Core State (`utils.rs`)

- `StaticState`: immutable config (network, ports, storage path, logger)
- `UnlockedAppState`: all LDK managers (ChannelManager, PeerManager, ChainMonitor, etc.), RGB wallet, payment storage, swap maps, webhook subscriptions

### Constants (`ldk.rs`)

- `FEE_RATE = 7` sat/vB
- `UTXO_SIZE_SAT = 32000`
- `MIN_CHANNEL_CONFIRMATIONS = 6`

## CI

GitHub Actions workflows in `.github/workflows/`:
- **test.yaml**: `cargo test -- --test-threads=1` (60min timeout)
- **build.yaml**: Matrix build across linux/windows/macos with nightly/stable/1.88.0
- **lint.yaml**: `cargo clippy --all-targets -- -D warnings`
- **format.yaml**: `cargo fmt -- --check`

## API Documentation

Full OpenAPI spec in `openapi.yaml` (~92KB). Swagger UI is built via `npm run build` (see `package.json`).
