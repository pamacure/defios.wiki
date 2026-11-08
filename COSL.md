# COSL

The **COSL** (canonically ordered signature log) is the Group's shared, append-only history. Every Node keeps a replica in `cosl.sqlite`, Raft keeps the replicas in the same order, and every row is signed by its sender's auth key. Group formation, Sessions, talk and Sign Requests all live on it.

## Commands

```bash
defios cosl log                       # seq, time, sender, type, payload summary
defios cosl log --limit 50
defios cosl log --type sign.request   # filter by registry type (name or id)
defios cosl decode <msg-id>           # one row's full envelope and decoded payload
defios cosl log --json                # JSON Lines, for scripts
```

Both commands take `--group <alias>` and need no serve, since they read the local replica.

## Message types

| Type | Written by |
|---|---|
| `membership.join` | [[Group]] formation |
| `session.start`, `session.complete`, `session.abort`, `tss.session` | [[Session and Key]], signing Sessions |
| `app.freeform` | `conversation send`, agents (see [[Conversation]]) |
| `sign.request`, `sign.accept`, `sign.refuse`, `sign.broadcast` | [[Sign]] |

## Notes

- Pruned rows keep their hash and place in the chain, but their payload is gone. `cosl log` still lists them.
- A Node that was offline catches up from the log when `serve` starts. There is no separate inbox.
- Queued [[Outbox]] messages are not on the COSL until they commit.
