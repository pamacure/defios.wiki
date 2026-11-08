# Provider

A **Provider** is an LLM API that this Node's agents call: a base URL plus an API path. It is a `[providers.<alias>]` table in the Group's `config.toml`, it is local to this Node, and it is never shared. Each machine adds its own, and its key is sent only to the base URL it names. No `provider` command needs serve.

The API path's suffix picks the **API Shape**:

| Suffix | Shape |
|---|---|
| `/messages` | Anthropic Messages |
| `/chat/completions` | OpenAI Chat Completions |
| `/responses` | OpenAI Responses |

## Adding

```bash
# Presets: the alias names the preset
defios provider add anthropic --api-key '$ANTHROPIC_API_KEY'
defios provider add openai --api-key '$OPENAI_API_KEY'

# Anything else: give both fields
defios provider add local --base-url http://127.0.0.1:8080 --api-path /v1/chat/completions

# Same endpoint, another shape: a second Provider from a preset
defios provider add openai-cc --preset openai --api-path /v1/chat/completions

defios secret set ANTHROPIC_API_KEY
```

`--api-key` takes a Secret reference (`'$NAME'`). A raw key is refused. A local server with no key needs no `--api-key`.

## Inspecting and changing

```bash
defios provider list                         # alias, URL, shape
defios provider show anthropic
defios provider edit anthropic --base-url https://proxy.example
defios provider edit anthropic --api-key ''  # remove the key reference
defios provider edit anthropic --body '{"stream": true, "max_tokens": 8192}'
defios provider edit anthropic --body '{}'   # clear the body
defios provider remove local
```

`edit` changes only the fields you give it. `--body` replaces the body whole, and it accepts inline JSON, `@file.json`, or `-` for stdin.

## Provider body

A Provider's `body` is the base request for every agent on it. Each agent's own body is merged over it, so you can set shared fields once:

```toml
[providers.anthropic]
base_url = "https://api.anthropic.com"
api_path = "/v1/messages"
api_key = "$ANTHROPIC_API_KEY"

[providers.anthropic.body]
model = "claude-sonnet-5-5"
stream = true
max_tokens = 8192
```

A Conversation's `config.toml` can override a Provider key by key (see [[Configuration]]).

## Best practices

- Add the Provider in **each Group** that includes an agent using it. The agent's `provider` names an alias, and a Group without that alias fails the agent when it is mentioned.
- For streamed Chat Completions, add `[body.stream_options] include_usage = true`, or Transcripts record no token usage.
- With OpenAI Responses and `store = false`, add `include = ["reasoning.encrypted_content"]` so reasoning carries across a turn's calls.
