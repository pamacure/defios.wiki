# Secret

A **Secret** is a named value that `config.toml` refers to as `"$NAME"` but never contains: the tailnet auth key, credentialed RPC URLs, and Provider API keys. Secrets are sealed into this Node's Vault per Group and never replicate.

When a Secret is resolved, **an environment variable of the same name wins** over the Vault.

## Commands

```bash
defios secret set ANTHROPIC_API_KEY             # prompts on a terminal
echo -n "$KEY" | defios secret set ANTHROPIC_API_KEY   # or reads stdin
defios secret show ANTHROPIC_API_KEY            # where it comes from: env, vault or none
defios secret show ANTHROPIC_API_KEY --reveal   # also print the value
defios secret remove ANTHROPIC_API_KEY
```

All of them take `--group <alias>` and `--passphrase-file`.

## Where Secrets are referenced

| Config | Example |
|---|---|
| `tailnet_auth_key` | `"$TS_AUTHKEY"` (written by `group new`) |
| `[providers.<alias>] api_key` | `defios provider add anthropic --api-key '$ANTHROPIC_API_KEY'` |
| `[networks.<alias>] rpc_urls` | `defios network add mainnet --type ethereum --chain-id 1 --rpc-url '$ETH_RPC'` |
| Job `secrets`, webhook URLs and headers | `webhook = "$NTFY_URL"` (see [[Triggers]]) |
| MCP Server grants | `defios agent grant auditor audits/etherscan --secret ETHERSCAN_KEY` |

## Best practices

- Single-quote `'$NAME'` on the command line so your shell does not expand it.
- The CLI refuses a raw key where a reference belongs, so keys never land in `config.toml`.
- A Secret is per Group. Set it in each Group that needs it (`--group <alias>`).
- Use environment variables for short-lived overrides, and the Vault for anything `serve` needs across restarts.
