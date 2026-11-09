# Triggers: `hook`, `schedule`, `job`

A **Trigger** runs **Jobs** as this Node. A **Hook** fires on live events and a **Schedule** fires at set times. They are meant for an always-on Node. Triggers fire only on what happens while `serve` is serving the Group. They never fire on what `serve` catches up on at start or on a snapshot restore, and missed times are never made up.

Triggers and Jobs are defined in the Group's `config.toml` only, with no CLI to edit them. Edit the file and the next event uses the change. Job output goes to the `serve` log.

## Jobs

A Job is defined once under `[jobs.<name>]` and named by any number of Triggers. There are three kinds:

```toml
# exec: an argument list, run with no shell in the Group Workspace
[jobs.sign_accept]
exec = ["defios", "sign", "accept", "$DEFIOS_SIGN_REQUEST_ID"]
secrets = ["SOME_TOKEN"]               # optional: Secrets added to its environment
timeout = "2m"                         # optional (default 60s for exec, 10s per webhook attempt)

# webhook: POSTs the event JSON, retrying a 5xx up to 3 times
[jobs.notify]
webhook = "$NTFY_URL"                  # or an https URL
headers = { Authorization = "$NTFY_TOKEN" }

# agent: summons a Handle with a prompt, as if mentioned
[jobs.review]
agent = "auditor"
prompt = "Review this Sign Request. Call sign_accept, sign_refuse, or neither."
# target = "group"                     # or a Workspace name, never a Key alias; defaults to the event's Conversation
```

A new Group's `config.toml` comes with two Jobs, `sign_accept` and `sign_refuse`, and no Hooks.

**exec Jobs** get the event as JSON on stdin and an environment of `PATH`, their `secrets`, and:

| Variable | Value |
|---|---|
| `DEFIOS_GROUP` | the Group's alias |
| `DEFIOS_TRIGGER` | the Hook or Schedule that fired |
| `DEFIOS_EVENT` | the event type |
| `DEFIOS_MSG_ID` | the message's msg id |
| `DEFIOS_SIGN_REQUEST_ID` | the Sign Request it concerns |
| `DEFIOS_CONVERSATION` | Workspace name, or `group` |
| `DEFIOS_DEPTH` | one deeper than the event |
| `DEFIOS_SOCKET` | `serve`'s socket, so `defios` commands work |

`$DEFIOS_*` in an exec argument is expanded.

**agent Jobs** read the talk, then the prompt and the event, none of which are posted. They answer in the event's Conversation (a Sign Request's Key's) or in `target`. The Handle must be included in that place's `[agent] profiles`, or the Job fails. The run streams and has a Transcript like any other.

### The event JSON

```json
{"type": "sign.request", "trigger": "review_requests", "group": "personal",
 "seq": 42, "msg_id": "…", "from": "<node id>", "handle": "user",
 "conversation": "ecdsa-02ab12cd", "conversation_id": "…", "depth": 0,
 "sign_request_id": "…"}
```

It can also carry `text` (for talk), `status` (for `request.<status>`) and `time` (for a Schedule).

## Hooks

```toml
[hooks.review_requests]
events = ["sign.request"]              # app.freeform, sign.request, sign.accept, sign.refuse, sign.broadcast, request.<status>
from = "others"                        # "self", "others", or Node IDs (a string or a list)
handles = ["user"]                     # who wrote it: "user" for a person, or Handles
conversation = ["group"]               # Workspace names, or "group"
text = "(?i)urgent"                    # regexp over talk
jobs = ["notify", "review"]
```

Every filter is optional, and every one that is set must match. `request.<status>` fires when a Sign Request changes status (for example `request.signed` or `request.expired`). A Hook runs its Jobs in order, stops at the first one that fails, and handles one firing at a time.

## Schedules

```toml
[jobs.daily_summary]
agent = "auditor"
target = "group"                       # required: a Schedule has no event Conversation
prompt = "Summarise yesterday's talk and any open Sign Requests."

[schedules.morning]
cron = "0 9 * * 1-5"                   # minute hour day-of-month month day-of-week
tz = "Europe/Paris"                    # default: this machine's zone
jobs = ["daily_summary"]

[schedules.once]
at = "2026-12-01T09:00:00Z"
jobs = ["notify"]
```

A firing is skipped if `serve` is not running, the machine is asleep, or the previous firing is still running.

## Depth

Every message has a depth: 0 for a person, 1 for an agent answering them, and so on. A Hook fires only on events below `[agent] max_depth`. A Job writes one level deeper than its event: `conversation send` and `sign propose` read `DEFIOS_DEPTH`, and agent Jobs answer one deeper. A Schedule's event is depth 0. This keeps a Hook from answering its own output forever.

## Commands

```bash
defios hook list                   # each Hook's filters and Jobs
defios schedule list               # each Schedule's timing, next firing, and Jobs
defios job run notify              # run a Job now, with no event (requires serve)
defios job run review --event event.json   # ...on this event JSON
```

`job run` waits for the Job and exits as it ended. It writes one level deeper than the event, or at depth 1 with no event. `defios conversation follow` shows firings as `trigger.fire` and each Job's end as `job.end`.

## Best practices

- Test every Job with `job run --event` before wiring it to a Hook.
- Filter Hooks with `from = "others"` so a Node does not react to its own writes.
- An auto-accept Hook (`sign.request` → `sign_accept`) signs whatever is proposed. Pair it with tight filters, or use an agent Job that reviews first.
- Use webhooks for notifications, such as ntfy or a chat webhook, so you hear about requests while away.
