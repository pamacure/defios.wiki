# Group

A **Group** is the set of Nodes that jointly hold Keys. Its Roster is fixed when it forms, and its Group ID is derived from the members' Node IDs. Each Group runs on its own headscale tailnet.

Locally, every Group has an **alias** (such as `personal`), which is this machine's name for it. The **Current Group** is the one `serve` serves and commands default to. Any command can take `--group <alias>` to act on another.

## Lifecycle

```
group new  →  serve  →  group create (one Node)  →  group accept (every other Node)  →  valid
```

### `defios group new <alias> --headscale <url>`

Scaffolds the Group Workspace (`group/<alias>/config.toml`) and makes it the Current Group. It needs no serve.

```bash
defios group new personal --headscale https://headscale.example
defios secret set TS_AUTHKEY      # this machine's headscale preauth key
```

| Flag | Meaning |
|---|---|
| `--headscale` | headscale control URL (required) |
| `--hostname` | tsnet hostname (default `defios-<first 8 hex of Node ID>-<alias>`) |
| `--name` | display name in this Group (default: `init --name`) |

The new `config.toml` refers to `tailnet_auth_key = "$TS_AUTHKEY"`. Store the key with `defios secret set TS_AUTHKEY` before running `serve`.

### `defios group create <node-id>...`

Proposes a Group of the listed Nodes. This Node is included automatically, and the command requires serve. Get the IDs from `defios node list`.

```bash
defios group create <A-node-id> <B-node-id>
```

### `defios group accept <group-id>` / `defios group decline <group-id>`

Every other Node accepts the proposal, or declines it:

```bash
defios group accept <group-id>
defios group decline <group-id> --reason "wrong roster"
```

### `defios group list` / `defios group inspect`

```bash
defios group list                  # alias, status, Group ID, which is current
defios group inspect               # status and Roster: reachable=yes joined=yes per Node
defios group inspect --group work
```

A formed Group shows `valid`, with every Node `reachable=yes` and `joined=yes`.

### `defios group use <alias>`

Switches the Current Group. Restart `serve` for it to serve the new one.

## Best practices

- Use one Group per set of co-custodians: your own devices in `personal`, and a separate Group with a partner.
- Commits need a majority of the Roster, so a two-Node Group needs both Nodes up. A three-Node Group tolerates one Node down.
- Aliases are local. Name Groups for what they mean to *you*, since peers never see the alias.
