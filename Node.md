# Node: `init`, `serve`, `node`

A **Node** is one device: an identity (Node ID, signing and encryption keypairs) plus a passphrase-protected **Vault**. A machine runs one Node, which can belong to several [[Group]]s.

## `defios init`

Creates the Node's identity and Vault. It asks for a new Vault passphrase. ECDSA pre-parameters are generated once, which takes a few minutes.

```bash
defios init --name laptop
```

| Flag | Meaning |
|---|---|
| `--name` | Default display name for Groups (default: the hostname) |
| `--passphrase-file` | Read the passphrase from a file instead of prompting |
| `--from-backup <file>` | Restore a Node from a Backup instead (see [[Backup and Passphrase]]) |

`init` creates no Group. Next, run `defios group new`.

## `defios serve`

Unlocks the Vault and runs the Current Group's Node on its tailnet. Most write commands (`group create`, `session`, `conversation send`, `sign`, ...) talk to the running `serve` over a local socket and fail with exit code `2` without it.

```bash
defios serve                                   # prompts for the passphrase
defios serve --passphrase-file ~/.defios-pass  # unattended
```

`serve` also:

- replicates the COSL and commits queued [[Outbox]] messages when a majority returns
- runs agents when they are mentioned (see [[Agent]])
- fires [[Triggers]] on live events and at scheduled times
- prunes old talk daily when `prune` is set (see [[Conversation]])

**Best practices**

- Run `serve` in its own terminal, or under a service manager, as the same user that runs the other commands.
- On an always-on Node, use `--passphrase-file` with a file only that user can read (`chmod 600`).
- `serve` serves one Group at a time, the Current Group. To switch, run `defios group use <alias>` and restart `serve`.

## `defios node`

```bash
defios node inspect      # this Node's ID, keys, display name, hostname, paths
defios node list         # discover other Nodes on the tailnet (requires serve)
defios node usage        # disk use per file, plus serve's memory and CPU when it runs
```

`node list` is how you get the other machines' Node IDs for `defios group create`.
