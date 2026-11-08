# Network

A **Network** is a chain this Node is willing to sign for, plus the RPC endpoints it uses to reach that chain. It is a `[networks.<alias>]` table in the Group's `config.toml`, local to this Node. A Sign Request names the *chain* (for example `ethereum chain 1`), never an alias, so two Nodes can use different aliases for the same chain. **A Node accepts only Sign Requests for chains it has a Network for.**

## Adding

```bash
# Ethereum: chain id, endpoint URL in a Secret
defios secret set ETH_RPC
defios network add mainnet --type ethereum --chain-id 1 --rpc-url '$ETH_RPC'

# Several endpoints, tried in failover order
defios network add base --type ethereum --chain-id 8453 \
  --rpc-url '$BASE_RPC' --rpc-url https://mainnet.base.org

# Solana: cluster, optional pinned genesis hash
defios network add sol --type solana --cluster mainnet-beta --rpc-url '$SOL_RPC'

# Bitcoin
defios network add btc --type bitcoin --bitcoin-network mainnet --rpc-url '$BTC_RPC'
```

| Type | Identity flag | Key curve |
|---|---|---|
| `ethereum` | `--chain-id` | `ecdsa` |
| `bitcoin` | `--bitcoin-network` (`mainnet`, `testnet`, `signet`, `regtest`) | `ecdsa` |
| `solana` | `--cluster` (`mainnet-beta`, `devnet`, `testnet`, `localnet`), `--genesis-hash` | `eddsa` |

An `--rpc-url` is either a plain `http(s)` URL with no credential, or `'$NAME'`, a [[Secret]] holding the full URL with its API key or `user:pass@`. A plain URL with userinfo or a query string is refused.

## Inspecting and changing

```bash
defios network list                 # alias, type, chain
defios network show mainnet         # with the endpoints this Node uses
defios network edit mainnet --rpc-url '$ETH_RPC' --rpc-url '$ETH_RPC_BACKUP'
defios network remove base
```

A Conversation's `config.toml` can override a Network table whole, for example to use a different endpoint for one Key. Use `network list --key <key>` to see the merged result.

## Best practices

- Keep credentialed URLs in Secrets, never inline.
- Give at least two endpoints for chains you depend on. `sign fill` and `sign broadcast` check each endpoint serves the right chain and skip any that do not.
- On Solana, pin `--genesis-hash` so an endpoint pointing at the wrong cluster is caught.
