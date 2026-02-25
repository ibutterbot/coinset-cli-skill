---
name: coinset-cli
description: Use the `coinset` CLI (coinset-org/cli) to query Chia full node RPCs (coinset.org-hosted or a user-specified node), compute addresses/coin IDs, stream websocket events, and filter JSON output with `-q` (jq). Use when the user mentions coinset, Chia, full node RPC, puzzle hash, coin records, mempool, blocks, websocket events, or wants blockchain data from the CLI or via direct HTTP.
homepage: https://github.com/coinset-org/cli
metadata: { "openclaw": { "emoji": "🌱", "os": ["linux", "darwin", "windows"] } }
---

# Coinset CLI (Chia Full Node RPC)

Use `coinset` to call Chia full node RPC methods with friendly defaults (pretty JSON output).

## Direct HTTP endpoints (curl)

If you need to call the RPC over HTTP directly (without the CLI), use:

- Mainnet base URL: `https://api.coinset.org`
- Testnet11 base URL: `https://testnet11.api.coinset.org`

Example:

```bash
curl https://api.coinset.org/get_blockchain_state -d '{}'
```

If you want to be explicit about JSON:

```bash
curl https://api.coinset.org/get_blockchain_state \
  -H 'content-type: application/json' \
  -d '{}'
```

## Install (if `coinset` is missing)

Preferred install method:

- Go install (recommended):

```bash
go install github.com/coinset-org/cli/cmd/coinset@latest
```

Alternative:

- Homebrew:

```bash
brew install coinset-org/cli/coinset
```

After install, verify:

```bash
coinset version
coinset --help
```

## Canonical invocation patterns

- Call an RPC by name:

```bash
coinset <rpc_name> [rpc_args...] [flags...]
```

- Filter output with jq (prints the jq result):

```bash
coinset <rpc_name> ... -q '<jq_filter>'
```

When unsure about parameters/flags, do not guess—run:

```bash
coinset <rpc_name> --help
```

## Quick start examples

- Network info:

```bash
coinset get_network_info
coinset get_network_info -q .network_name
```

- Peak height:

```bash
coinset get_blockchain_state -q .blockchain_state.peak.height
```

- Coin records by parent id (example requires a 0x… value):

```bash
coinset get_coin_records_by_parent_ids <0xPARENT_ID> --include-spent-coins
```

## Common workflows

### Addresses / puzzle hashes

- Encode puzzle hash → address:

```bash
coinset address encode <0xPUZZLE_HASH>
```

- Decode address → puzzle hash:

```bash
coinset address decode <xch_address>
```

### Coin queries

- By coin name:

```bash
coinset get_coin_record_by_name <0xCOIN_NAME>
```

- By puzzle hash OR address (the CLI supports either; prefer address if user provides one):

```bash
coinset get_coin_records_by_puzzle_hash <0xPUZZLE_HASH_OR_ADDRESS>
```

- Compute coin id from parent + puzzle hash + amount:

```bash
coinset coin_id <0xPARENT_COIN_ID> <0xPUZZLE_HASH> <amount>
```

### Blocks

- Block record by height:

```bash
coinset get_block_record_by_height <height>
```

- Block records by range:

```bash
coinset get_block_records <start_height> <end_height>
```

### Mempool

- List mempool transaction IDs:

```bash
coinset get_all_mempool_tx_ids
```

## Events (websocket)

Stream realtime events (types include `peak`, `transaction`, `offer` per README):

```bash
coinset events
coinset events peak
```

## Autocomplete

Generate shell completion scripts:

```bash
coinset completion <shell>
coinset completion zsh --help
```

## Notes on IDs and formats

- Many parameters are hex-encoded with a `0x` prefix (e.g., puzzle hashes, coin names, parent ids, header hashes).
- If a command fails due to formatting, re-check the command’s help text and the expected length/format.
