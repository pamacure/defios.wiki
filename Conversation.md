# Conversation

Talk is carried on the COSL as `app.freeform` messages. **Group-level talk** belongs to no Key. Each Key also has its own **Conversation**. Every `conversation` command takes `--key <key>` to scope it to that Key's Conversation.

## Sending and reading

```bash
defios conversation send "hello group"
defios conversation send --key ecdsa:<hex> "about this key"

defios conversation log                       # seq, time, display name, text
defios conversation log --key ecdsa:<hex>
defios conversation log --limit 20
defios conversation log --chat                # "<name>: <text>", newlines kept
defios conversation log --chat --transcripts  # with this Node's agents' thinking and tool calls
defios conversation log --lean                # exactly what this Node's agents read
defios conversation log --full                # include pruned rows as metadata
```

`send` requires serve. It prints the message's **msg id**, then streams the replies of any agents it mentions. `--detach` returns as soon as the message commits.

A message commits once a majority of the Group has it. If no majority is reachable, `send` prints `queued` and exits with code `5`, and the message waits in the [[Outbox]]. `conversation log` shows queued messages last, marked `queued` with no seq.

## Mentioning agents

`@handle` summons an agent that is included here (see [[Agent]]):

```bash
defios conversation send "@auditor, is this payee known?"
```

- A mention is found in the text itself, case-insensitively and at a word boundary. Write `\@` for a literal `@`.
- If you mention a Handle that is not included here, the send is refused.
- One message can mention several agents. They run in order, as a **chain** named by your message's msg id, and a chain can go `[agent] max_depth` deep (default 1).
- This Node's agents answer this Node's messages, including queued ones.

### Following, cancelling, transcripts

```bash
defios conversation follow                 # stream agents' output and Trigger firings here (Ctrl-C detaches)
defios conversation cancel                 # stop the chain running here
defios conversation cancel <msg-id>        # stop that chain, running or queued
defios conversation transcript <msg-id>    # everything the chain generated, step by step
defios conversation transcript <msg-id> --json
```

Ctrl-C on an attached `send` cancels its chain. A unique prefix of a msg id is enough. Transcripts are stored in `transcripts/<msg-id>.jsonl` on this Node only, and `transcript` needs no serve. If an agent fails or is cancelled, the chain ends there. Mention the agent again to rerun it.

`send --handle @name` posts *as* an included agent, for an external runner. `--depth` sets its depth in the chain.

## Recaps

An agent reads all the talk this Node holds. To keep a long Conversation cheap, write a **Recap**: your own account of the talk up to a seq, which agents read in its place.

```bash
defios conversation recap --base-seq 120 --text "Agreed to pay invoices under 0.1 ETH without review."
defios conversation log --lean              # check what agents now see
```

The Recap is `RECAP.md` on this Node only, and a new one replaces the old one.

## Pruning

Pruning destroys the text of old talk **on this Node only**. The log still verifies, and other Nodes keep their copies.

```bash
defios conversation prune --before 500
defios conversation prune --older-than 30d
```

To prune automatically, set `prune = "90d"` (or a Go duration such as `"36h"`) at the top of the Group's `config.toml`. `serve` then prunes on start, after a snapshot restore, and daily. A Node with no `prune` setting keeps everything.

## Best practices

- Talk about a specific Key's funds in that Key's Conversation (`--key`). Agents there get the sign Tools, and Group-level talk never does.
- Write a Recap *before* pruning. Pruning warns when it destroys talk your Recap does not cover.
- Use `--json` (JSON Lines) for scripts and `--chat` for reading.
