# Session and Key

A **Key** is one threshold public key held by a Group, with each Node holding a share of it. It is minted by a keygen **Session**. Keys are written `curve:hex` (for example `ecdsa:02ab...`). Anywhere a command takes a Key, give its full `curve:hex`, its Conversation ID, or its [Key alias](#naming-a-key). Public-key prefixes are not accepted.

| Curve | Signs for |
|---|---|
| `ecdsa` (secp256k1) | Ethereum, Bitcoin |
| `eddsa` (Ed25519) | Solana |

## Minting a Key

On one Node, start the Session. That Node accepts it automatically:

```bash
defios session start --curve ecdsa --t 2 --alias cold
```

`--t` is the threshold, the number of Nodes needed to sign. *n* is always the whole Roster. `--alias` is optional and proposes a [Key alias](#naming-a-key) for every Node.

On every other Node, accept it with the Session ID that was printed:

```bash
defios session accept <session-id>
defios session accept <session-id> --alias vault   # or use your own alias on this Node
```

Then check it:

```bash
defios session list                  # id, status (open / complete / aborted), curve, t, n, proposed alias
defios session inspect <session-id>  # participants, status, completes, proposed alias
defios key list                      # alias, curve:hex, t, n, share present?
defios key inspect cold              # alias, canonical hex, Conversation ID, minting Session, t, n, share
```

To abandon a Session:

```bash
defios session abort <session-id> --reason "wrong threshold"
```

`session start`, `accept` and `abort` require serve.

## Naming a Key

A **Key alias** is this Node's name for a Key. Use it with `key inspect` and any `--key` flag:

```bash
defios key alias ecdsa:<hex> cold      # set it, or rename if the Key has one
defios key alias --clear cold          # remove it
defios sign propose --key cold --reason "pay the invoice" --transactions tx.json
```

`key alias` does not need serve.

An alias is 1 to 63 characters of any Unicode, including spaces and emoji. It cannot contain control characters or start or end with whitespace. Matching ignores case, so `--key cold` finds `Cold`. Each alias must be unique within a Group on this Node, but two Groups can use the same one.

**Where it comes from.** When a Key is minted, each Node uses its own `session accept --alias` if it gave one, otherwise the alias proposed by `session start --alias`, otherwise none. If a proposed alias is invalid or already taken on a Node, the Key still mints, with no alias there and a warning in the log. The alias is applied only once, so `key alias` changes and `--clear` last. After that each Node's alias is its own, and two Nodes can name the same Key differently.

**How it shows.** Text output keeps the real Key next to the alias, and a Key with no alias prints as just `curve:hex`:

```
cold (ecdsa:02ab...)  t=2 n=3  share=yes
```

With `--json`, `key` is always `curve:hex`, and `alias` appears only when set.

**If a name is ambiguous.** A command refuses a string that could mean two Keys and names both. This can only happen when hand-editing gives two Keys the same alias. Similarly, if one Key's `config.toml` does not parse, alias lookups in that Group fail and name the file. `curve:hex` and the Conversation ID keep working.

Job and Hook definitions do not take an alias. See [[Triggers]].

## `share=yes`

`key list` and `key inspect` read share presence from a running `serve`, or by opening the Vault with `DEFIOS_PASSPHRASE` or `--passphrase-file`. They never prompt. Without any of these, `share` shows `no`, which does not mean the share is lost.

## Best practices

- **Take a [[Backup|Backup and Passphrase]] on every Node right after a Key is minted.** Older Backups do not contain it.
- Choose *t* below *n* if you want to tolerate a lost device: 2-of-3 survives losing one Node, while 2-of-2 does not without Backups.
- Every Key has its own [[Conversation]]. Use it for talk about that Key's funds.
