# Outbox

A message commits to the COSL only when a majority of the Roster has it. When no majority is reachable (in a two-Node Group, whenever the other Node is down), this Node **queues** what it writes in its Outbox:

- the command prints `queued` with the msg id and exits with code `5`
- `serve` commits queued messages in the order they were written as soon as a majority is back, even across restarts
- while anything is queued, later writes queue behind it

Only talk and Sign Request messages (`sign propose`, `accept`, `refuse`, `broadcast` receipts) can queue. Session messages never queue.

## Commands

```bash
defios outbox list                  # msg id, time, type, Conversation, Sign Request deadline, summary
defios outbox drop <msg-id>         # withdraw one queued message (a unique prefix is enough)
```

`outbox list` reads the Outbox file directly, so it works whether `serve` is up or down.

`drop` erases only that message. Nothing else goes with it, not even a queued reply to it. You cannot drop a message that has already committed (`drop` prints its seq), or one that `serve` tried to commit without learning whether it did (the next attempt settles it).

## Where queued messages show up

| Command | Shows queued? |
|---|---|
| `conversation log` | Yes, last, marked `queued`, with no seq (`"queued": true` under `--json`) |
| `cosl log`, `sign list` | No, they are not on the log yet |
| `outbox list` | Yes |

## Sign Requests and deadlines

A queued Sign Request whose deadline passes is dropped unsent. A Solana transaction's default deadline is 60 seconds, about as long as its `recent_blockhash` lives, so the other Node must come back within that time. A longer `--deadline` does not help, because the cluster refuses a stale blockhash.
