# Session and Key

A **Key** is one threshold public key held by a Group, with each Node holding a share of it. It is minted by a keygen **Session**. Keys are written `curve:hex` (for example `ecdsa:02ab...`), and anywhere a command takes `--key` you can also give a unique public-key prefix or the Conversation ID.

| Curve | Signs for |
|---|---|
| `ecdsa` (secp256k1) | Ethereum, Bitcoin |
| `eddsa` (Ed25519) | Solana |

## Minting a Key

On one Node, start the Session. That Node accepts it automatically:

```bash
defios session start --curve ecdsa --t 2
```

`--t` is the threshold, the number of Nodes needed to sign. *n* is always the whole Roster.

On every other Node, accept it with the Session ID that was printed:

```bash
defios session accept <session-id>
```

Then check it:

```bash
defios session list                  # id, status (open / complete / aborted), curve, t, n
defios session inspect <session-id>  # participants, status, completes
defios key list                      # curve:hex, t, n, share present?
defios key inspect ecdsa:<hex>       # canonical hex, Conversation ID, minting Session, t, n, share
```

To abandon a Session:

```bash
defios session abort <session-id> --reason "wrong threshold"
```

`session start`, `accept` and `abort` require serve.

## `share=yes`

`key list` and `key inspect` read share presence from a running `serve`, or by opening the Vault with `DEFIOS_PASSPHRASE` or `--passphrase-file`. They never prompt. Without any of these, `share` shows `no`, which does not mean the share is lost.

## Best practices

- **Take a [[Backup|Backup and Passphrase]] on every Node right after a Key is minted.** Older Backups do not contain it.
- Choose *t* below *n* if you want to tolerate a lost device: 2-of-3 survives losing one Node, while 2-of-2 does not without Backups.
- Every Key has its own [[Conversation]]. Use it for talk about that Key's funds.
