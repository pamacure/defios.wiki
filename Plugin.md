# Plugin

A **Plugin** packages **Skills** (instructions an agent reads when a task calls for them) and **MCP Servers** (programs whose tools an agent can call). Plugins are installed for the whole Node, but nothing in one reaches an agent until its profile grants it (see [[Agent]]). A running `serve` picks up changes on the next summon.

## Commands

```bash
defios plugin install https://github.com/example/audits@v1.2.0   # git, at a branch, tag or commit
defios plugin install ./audits                                          # a local directory
defios plugin list                     # built-in and installed Plugins, Skills, MCP Servers
defios plugin update                   # every Plugin, from its source
defios plugin update audits
defios plugin remove audits      # refused while a profile grants any of its items
```

`install` and `update` show the Plugin's Skills and the command line of every MCP Server it would run, and they ask before going ahead (`--yes` skips the question). `update` also shows the diff of `plugin.toml` for git Plugins.

Installed Plugins live in `plugins/<plugin>/` in the data directory. They are pinned in `plugins.lock` in the config directory, by commit for git and by content hash for local paths. A Plugin in the lock file with nothing installed (for example after a restore) is listed as `missing`. Run `plugin update` to fetch it again.

**Built-in** Plugins ship with the binary. They need no install and cannot be updated or removed. `defios` provides the `defios/review-sign-request` Skill.

## Plugin layout

```
audits/
├── plugin.toml
└── skills/
    └── check-payee/
        ├── SKILL.md          # frontmatter: name, description
        └── payees.csv        # optional files the agent can also load
```

```toml
name = "audits"
version = "0.1.0"
description = "Chain lookups for reviewing Sign Requests."

[mcp.etherscan]
command = "node"
args = ["server.js"]
env = ["ETHERSCAN_KEY"]       # the variables it asks for
```

## Granting

```bash
defios agent grant auditor audits/check-payee
defios agent grant auditor audits/etherscan --secret ETHERSCAN_KEY
```

An MCP Server runs in its Plugin's directory with `PATH`, `HOME` and each `--secret` (found in serve's environment or the Vault) and nothing else from serve's environment. Agents that grant the same server different Secrets each get their own process. A server that crashes is restarted on next use. Its output goes to the chain's Transcript, never to the log.

## Best practices

- Read the MCP command lines `install` shows you. They run on your machine with the Secrets you grant.
- Pin git installs to a tag or commit (`@v1.2.0`), not a branch.
- Grant each server only the Secrets it needs, since it sees nothing else.
