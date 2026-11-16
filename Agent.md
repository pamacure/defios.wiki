# Agent

An **Agent Profile** is one agent defined on this Node: a directory `agents/<handle>/` holding `BRIEF.md` (its **Agent Brief**: what the agent is for and how it works) and `config.toml` (its Provider alias, request body, `max_turns` and grants). It belongs to the whole Node, not to one Group, and is named by its **Handle** (`@auditor`). No `agent` command needs serve.

An agent answers only where it is **included**, and it runs on that Group's [[Provider]] of its alias.

## Create

```bash
defios agent add auditor --provider anthropic --model claude-opus-5-5 \
  --body '{"stream": true, "max_tokens": 8192}'

echo "You review proposed transactions and point out anything risky." \
  > ~/.config/defios/agents/auditor/BRIEF.md
```

`agent add` writes a placeholder `BRIEF.md` unless one is there. Each summon reads it afresh, so an edit applies to the next run. A profile without `BRIEF.md` fails when summoned, saying it has no Agent Brief. Upgrading a Node whose profiles still have `SYSTEM.md`? See [MIGRATION.md](https://github.com/pamacure/defios/blob/master/MIGRATION.md).

| Flag | Meaning |
|---|---|
| `--provider` | Provider alias. Every Group that includes the agent must define it. |
| `--model` | Sets `body.model` (over `--body`) |
| `--body` | The rest of the request as a JSON object: inline, `@file.json`, or `-` |
| `--max-turns` | Model calls per summon (default 8) |

The resulting `agents/auditor/config.toml`:

```toml
provider = "anthropic"

[body]
model = "claude-opus-5-5"
stream = true
max_tokens = 8192
```

The `body` uses the API's own field names, merged over the Provider's body. DeFiOS writes only the conversation and the Tools. Nested tables become nested JSON, so `[body.thinking] type = "adaptive"` sends `"thinking": {"type": "adaptive"}`.

## Include where it answers

```bash
defios agent include auditor                     # Group-level talk
defios agent include auditor --key ecdsa:<hex>   # that Key's Conversation only
defios agent exclude auditor
defios agent exclude auditor --key ecdsa:<hex>
```

Each prints the Handles that are now mentionable there. A Conversation with no `profiles` of its own follows the Group's list. Including an agent with `--key` gives that Conversation its own list, which stops following the Group's until you delete the `profiles` line. Excluding the last Handle leaves `profiles = []`, where no agent answers.

Then mention the agent:

```bash
defios conversation send "@auditor, introduce yourself"
```

## Inspect, edit, delete

```bash
defios agent list                     # Handle, Provider, model, included in the Current Group?
defios agent list --key ecdsa:<hex>   # ...in that Conversation
defios agent show auditor             # every field, its directory, where it is included
defios agent edit auditor --model claude-sonnet-5-5
defios agent edit auditor --max-turns 4
defios agent delete auditor           # refused while any Group or Conversation includes it
```

A Handle cannot be renamed. Add a new profile and delete the old one.

## Grants: Tools, Skills, MCP Servers

An agent can call only what its profile grants. `grant` and `revoke` take a Tool name, a `<plugin>/<skill>`, or a `<plugin>/<server>`:

```bash
defios agent grant auditor sign_list
defios agent grant auditor defios/review-sign-request          # a Skill
defios agent grant auditor audits/etherscan --secret ETHERSCAN_KEY   # an MCP Server
defios agent revoke auditor talk_write
```

### Built-in Tools

| Tool | Does | Where |
|---|---|---|
| `talk_write` | Post to the talk. Granted by default when `tools` is unset. | everywhere |
| `sign_list`, `sign_inspect` | Read this Key's Sign Requests (read-only) | Key Conversations |
| `chain_fill` | Complete transactions from this Node's Networks (read-only), like `sign fill` | Key Conversations |
| `sign_propose` | Propose a Sign Request for this Key (`reason`, `transactions`, `deadline_seconds`) | Key Conversations |
| `sign_accept`, `sign_refuse` | Accept or refuse as **this Node** | Key Conversations |

- An unset `tools` means `["talk_write"]`. The first `grant` writes `talk_write` plus the new Tool.
- An agent without `talk_write` never posts, and `tools = []` can only end its turn.
- The sign Tools are offered only in a Key's Conversation, and they refuse another Key's requests. A Tool failure, such as `already-refused`, comes back to the agent and it carries on.
- Every Tool call and its result is in the chain's Transcript. Each sign Tool that acted shows as an `acted` line.

### Skills and MCP Servers

These come from [[Plugin]]s. A granted Skill is listed to the agent by name and description, and the agent reads it with the `skill_load` Tool. A granted MCP Server is started by `serve` on first use, with only `PATH`, `HOME` and the `--secret`s you name. Its tools appear as `<plugin>__<server>__<tool>`, and each call is limited to one minute.

## Best practices

- **Treat `sign_accept` and `sign_propose` like handing over your signing device.** An agent's accept counts toward the threshold and is this Node's final stance. Grant it only to an agent you would let sign.
- Start agents with read-only Tools (`sign_list`, `sign_inspect`, `chain_fill`) and `talk_write`, and widen grants only after reviewing their Transcripts.
- Put shared settings (model, `stream`, `max_tokens`) in the Provider's body, and only differences in each profile.
- Keep `[agent] max_depth` at 1 unless you want agents mentioning agents.
- `stream = true` shows replies as they are written. The Transcript is the same either way.
