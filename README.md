# orinox-contracts

Soroban smart contracts for Orinox (optional — Stellar DEX is used for MVP swaps).

## Contracts

- `contracts/swap` — Custom AMM swap logic (future)
- `contracts/token` — Token registry / metadata (future)

## Setup

```bash
# Install Soroban CLI
cargo install --locked soroban-cli

# Build
soroban contract build

# Test
cargo test

# Deploy to testnet
soroban contract deploy \
  --wasm target/wasm32-unknown-unknown/release/swap.wasm \
  --network testnet \
  --source <YOUR_SECRET_KEY>
```
