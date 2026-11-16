# Concepts

The terms below are used everywhere in the CLI and this wiki. The canonical definitions are in [GLOSSARY.md](https://github.com/pamacure/defios/blob/master/GLOSSARY.md). Design decisions are recorded in [docs/adr](https://github.com/pamacure/defios/tree/master/docs/adr).

## Nodes and Groups

- **Node**: one device running DeFiOS, with its own identity (a **Node ID**) and a passphrase-protected **Vault**. See [[Node]].
- **Group**: the set of Nodes that jointly hold one or more Keys. Its **Roster** is fixed when it forms. A Node can belong to several Groups, each on its own tailnet. See [[Group]].
- **Group alias**: this machine's local name for a Group, such as `personal`. It never leaves the machine.
- **Current Group**: the Group `serve` serves and commands act on when no `--group` is given.
- **Vault**: this Node's encrypted store: private keys, Key shares and Secrets. Everything else on disk is plaintext. See [[Backup and Passphrase]].
- **Secret**: a named value that config refers to as `$NAME` but never contains. See [[Secret]].
- **Workspace**: a local settings directory for a Group, or for one Key's Conversation within it. See [[Configuration]].

## The log

- **COSL**: the canonically ordered signature log. It is the append-only, Raft-replicated history every Node keeps a copy of. Every row is signed by its sender. See [[COSL]].
- **Outbox**: this Node's messages that are waiting for a majority to commit them. See [[Outbox]].

## Keys and signing

- **Session**: one run of a threshold protocol. A keygen Session mints a Key, and a signing Session signs a Sign Request. See [[Session and Key]].
- **Key**: one threshold public key (ECDSA or Ed25519) plus each Node's share of it, written `curve:hex`.
- **Key alias**: this Node's name for a Key, such as `cold`. A keygen Session can propose one for every Node, and after that each Node's alias is its own. See [[Session and Key]].
- **Network**: a chain this Node is willing to sign for, with its RPC endpoints. It is local to the Node. See [[Network]].
- **Sign Request**: a proposal that a Key sign one or more transactions, with a reason. Nodes **accept** or **refuse** it. The first *t* to accept are the **Signers**. See [[Sign]].
- **Digest**: the exact bytes a Key signs for one transaction.
- **Broadcast Receipt**: the record on the log that a Node submitted the signed transactions to a chain.

## Talk and agents

- **Conversation**: the talk scoped to one Key. Every Key has exactly one. Talk with no Key is **Group-level talk**. See [[Conversation]].
- **Provider**: an LLM API (a base URL and an API path) that this Node's agents call. See [[Provider]].
- **Agent Profile**: one agent defined on this Node, consisting of its **Agent Brief** (`BRIEF.md`, what the agent is for), a Provider, a request body, and grants. It is named by its **Handle** (`@auditor`). See [[Agent]].
- **Mention**: `@handle` in talk, which summons that agent. `\@` writes a literal `@`.
- **Chain**: the agents that one message summons, in order and depth-first. It is named by that message's msg id.
- **Transcript**: everything a chain's agents generated (thinking, tool calls, results). It stays on this Node.
- **Recap**: this Node's own summary of a Conversation up to a seq, which its agents read in place of that talk.
- **Pruning**: deleting the text of old talk on this Node only.
- **Tool / Skill / MCP Server / Plugin**: what an agent may be granted. See [[Agent]] and [[Plugin]].
- **Trigger** (a **Hook** or a **Schedule**) runs **Jobs** on live events or at set times. See [[Triggers]].

## What is shared and what is local

| Shared with the Group (on the COSL) | This Node only |
|---|---|
| Group formation, Sessions (with any proposed Key alias), Keys (public part) | The Vault: private keys, Key shares, Secrets |
| Talk (`app.freeform`) | Providers, Agent Profiles, Plugins |
| Sign Requests, accepts, refusals, receipts | Networks and their RPC endpoints |
| | Key aliases, Recaps, Transcripts, the Outbox, pruning, Triggers |

Two Nodes may configure the same Group differently. For example, they can use different aliases, Networks and agents.
