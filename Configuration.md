# Configuration

## Directories

A Node keeps two trees: **config**, which you edit, and **data**, which DeFiOS manages. They are resolved in this order:

1. `--dir <path>`: one tree for both (handy for running two Nodes on one machine for testing)
2. `DEFIOS_CONFIG_DIR` and `DEFIOS_DATA_DIR`
3. XDG: `$XDG_CONFIG_HOME/defios` (default `~/.config/defios`) and `$XDG_DATA_HOME/defios` (default `~/.local/share/defios`)

`serve` listens on `$XDG_RUNTIME_DIR/defios/serve.sock`. Without `XDG_RUNTIME_DIR` it falls back to the data tree.

```
~/.config/defios/                     config root
├── current-group                     the Current Group's alias (group use)
├── display-name                      init --name
├── plugins.lock                      installed Plugins, pinned
├── agents/<handle>/                  one Agent Profile each
│   ├── config.toml
│   └── SYSTEM.md
└── group/<alias>/                    the Group Workspace
    ├── config.toml
    └── <curve>-<key prefix>/         a Conversation Workspace (one Key)
        └── config.toml

~/.local/share/defios/                data root
├── identity                          plaintext Identity
├── vault/                            encrypted: keys, shares, Secrets
├── plugins/<plugin>/
└── group/<alias>/
    ├── cosl.sqlite                   the COSL replica
    ├── outbox.json
    ├── tsnet/
    └── conversations/<id or "group">/
        ├── RECAP.md
        └── transcripts/<msg-id>.jsonl
```

## Workspaces and `config.toml`

The Group's `config.toml` is this Node's settings for that Group. It is never replicated. `defios group new` writes it, and `provider`, `network` and `agent include` edit it. You can also edit it by hand, and the next command or event picks the change up.

A Key's Conversation can have its own `config.toml` in a Conversation Workspace. It is merged over the Group's:

- `[providers.<alias>]` is merged key by key, and its `body` is merged over the Group's.
- `[networks.<alias>]` replaces the Group's table whole.
- `[agent] profiles`, if set (even to `[]`), replaces the Group's list.

A Conversation Workspace's `config.toml` can also hold a top-level `alias = "cold"`, the [Key alias](Session-and-Key#naming-a-key) this Node uses for that Key. Only that file can hold it: the Group's `config.toml` refuses it and nothing merges it. `defios key alias` writes it for you.

Commands that read config take `--key <key>` to see the merged result for that Conversation, for example `defios provider list --key cold`.

A typical Group `config.toml`:

```toml
headscale_url = "https://headscale.example"
display_name = "laptop"
hostname = "defios-1a2b3c4d-personal"
tailnet_auth_key = "$TS_AUTHKEY"
prune = "90d"                         # optional, see Conversation

[agent]
profiles = ["auditor"]
max_depth = 1                         # how deep a chain of agents may go (default 1)

[providers.anthropic]
base_url = "https://api.anthropic.com"
api_path = "/v1/messages"
api_key = "$ANTHROPIC_API_KEY"

[networks.mainnet]
type = "ethereum"
chain_id = 1
rpc_urls = ["$ETH_RPC"]

[jobs.sign_accept]
exec = ["defios", "sign", "accept", "$DEFIOS_SIGN_REQUEST_ID"]
```

A value written as `"$NAME"` is a [[Secret]] reference.

## Global flags

| Flag | Meaning |
|---|---|
| `--dir <path>` | Use one config and data tree. Overrides the environment and XDG. |
| `--json` | Machine-readable output. Log readers print JSON Lines. |

Most commands that read or write a Group's config also take `--group <alias>`, which acts on that Group instead of the Current Group. Commands that go through `serve` always act on the Group it serves.

## Environment variables

| Variable | Used by | Meaning |
|---|---|---|
| `DEFIOS_CONFIG_DIR`, `DEFIOS_DATA_DIR` | all | Override the config and data roots |
| `DEFIOS_PASSPHRASE` | `serve`, `key`, `secret`, `backup`, `passphrase change` (old passphrase only) | Vault passphrase, instead of a prompt. Prefer `--passphrase-file`. |
| `DEFIOS_SOCKET` | all | Path to `serve.sock`. `serve` sets it for its Jobs. |
| `DEFIOS_DEPTH` | `conversation send`, `sign propose` | The depth to write at. `serve` sets it for Jobs (see [[Triggers]]). |
| `<SECRET NAME>` | anything that resolves a Secret | Takes precedence over the Vault (see [[Secret]]) |

## Exit codes

| Code | Meaning |
|---|---|
| `0` | OK |
| `1` | Usage: bad flags or arguments, no passphrase source |
| `2` | Operational: `serve` not running, wrong directory, Node missing or already present |
| `3` | Protocol: the Group rejected the operation |
| `4` | Verification: wrong passphrase or bad signature |
| `5` | Queued: written to the [[Outbox]] but not yet committed |

Scripts should treat `5` as "accepted, pending", not as a failure.

## Output

Human output is colored only on a TTY, and only when `NO_COLOR` is unset and `TERM` is not `dumb`. Use `--json` in scripts.
