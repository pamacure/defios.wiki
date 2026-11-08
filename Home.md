# DeFiOS wiki

DeFiOS is a self-hosted multi-party wallet. Each machine runs one **Node**. Nodes form a **Group** on a headscale tailnet, mint threshold **Keys** together, and talk to each other and to agents over the **COSL**, a replicated log.

The [README](https://github.com/pamacure/defios#readme) covers installation and a quick start. This wiki is the reference: one page per command or concept, with CLI examples and best practices.

## Start here

- [[Concepts]]: the vocabulary (Node, Group, Key, COSL, Conversation, and the rest)
- [[Configuration]]: directories, `config.toml`, Workspaces, global flags, environment variables, exit codes

## Commands

| Command | Page | What it does |
|---|---|---|
| `defios init`, `serve`, `node` | [[Node]] | Create this device's identity and Vault, run it, inspect it |
| `defios group` | [[Group]] | Scaffold, form, select and inspect Groups |
| `defios secret` | [[Secret]] | Hold API keys and credentialed URLs in the Vault |
| `defios backup`, `passphrase` | [[Backup and Passphrase]] | Back up, restore, and re-seal the Vault |
| `defios session`, `key` | [[Session and Key]] | Mint threshold Keys and inspect them |
| `defios conversation` | [[Conversation]] | Talk, follow agents, Recaps, Transcripts, pruning |
| `defios outbox` | [[Outbox]] | What was written while the Group had no majority |
| `defios cosl` | [[COSL]] | Read the raw replicated log |
| `defios provider` | [[Provider]] | The LLM APIs agents call |
| `defios agent` | [[Agent]] | Agent Profiles, where they answer, and what they may do |
| `defios plugin` | [[Plugin]] | Skills and MCP Servers for agents |
| `defios network` | [[Network]] | The chains this Node signs for, and their RPC endpoints |
| `defios sign` | [[Sign]] | Propose, fill, accept, refuse and broadcast transactions |
| `defios hook`, `schedule`, `job` | [[Triggers]] | Run Jobs on live events or at set times |

Every command has `--help`, and every read verb takes `--json`.
