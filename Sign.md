# Sign

A **Sign Request** asks the Group to sign one or more transactions with one of its Keys, giving a reason. Each Node takes one **stance** on it, accept or refuse, and that stance is final. The first *t* Nodes to accept (the proposer counts first) are the **Signers**. One of them starts a signing Session, which completes as soon as a signature verifies.

All `sign` commands require serve.

## Lifecycle

```
propose → open → (t accepts) waiting → signing → signed → broadcast
                ↘ refused (more than n−t refusals) / expired / aborted
```

## 1. Write the transactions

`--transactions` is a JSON file (or `-` for stdin). It lists transactions, each naming one of this Node's [[Network]]s by alias and one intent in protobuf-JSON form. Byte fields are base64.

```json
[{"network": "mainnet",
  "ethereum": {"to": "<base64 20 bytes>", "value": "1000", "nonce": "0", "gasLimit": "21000",
               "maxFeePerGas": "30000000000", "maxPriorityFeePerGas": "1"}}]
```

Every chain in a request must match the Key's curve.

## 2. Or let `sign fill` complete them

Leave out what the chain knows, and `fill` completes it from the Network's endpoints. Only absent fields are filled, so `"nonce": "0"` stays 0. The completed transactions go to stdout and what was filled goes to stderr.

```bash
echo '[{"network": "mainnet", "ethereum": {"to": "<base64 20 bytes>", "value": "1000"}}]' \
  | defios sign fill --key ecdsa:<hex> --transactions - > tx.json
```

| Chain | Filled |
|---|---|
| Ethereum | `chainId`, `nonce` (rising in list order), fees (2× base fee + tip), `gasLimit` (estimated; a revert is an error) |
| Solana | `feePayer` (the Key's address), `recentBlockhash` (expires in about 60–90 s), cluster, genesis hash |
| Bitcoin | refused, because input and fee selection needs an indexer |

## 3. Propose

```bash
defios sign propose --key ecdsa:<hex> --reason "pay the invoice" --transactions tx.json
defios sign propose --key ecdsa:<hex> --reason "..." --transactions tx.json --deadline 600
```

Proposing also records your own acceptance. The request stays open for `--deadline` seconds (default 300).

## 4. Accept or refuse (other Nodes)

```bash
defios sign list                          # open and past requests
defios sign inspect <msg-id>              # each transaction's chain and Digest, stances, receipts
defios sign accept <msg-id>
defios sign refuse <msg-id> --reason "unknown payee"
```

- A Node with no Network for the request's chain refuses to accept.
- A Node that refused cannot accept, and a Node that accepted or proposed cannot refuse.
- An accept after the Signers are fixed fails with `signer-set-full`.
- A request is **refused** once more Nodes refuse it than the Key can spare (*n − t*). With two Nodes, one refusal is enough.

**`sign decline <msg-id>`** is different. It is an emergency stop that aborts a signing Session already running. Before a Session starts it does nothing, so use `refuse` instead.

## 5. Broadcast

```bash
defios sign broadcast <msg-id>
```

Assembles the signed transactions, submits each chain's through this Node's endpoints for it, and commits a `sign.broadcast` receipt per chain. Any Node may broadcast, and by convention the proposer goes first. Broadcasting again is harmless: a repeat adds another receipt, and a failed chain is retried. If one chain fails, the others still go out, and the command exits non-zero.

## Best practices

- Always check `sign fill`'s stderr and the resulting file before proposing.
- On Solana, propose right after filling, because the blockhash expires in about a minute. A longer `--deadline` does not help.
- Write a `--reason` the other parties can judge on its own. It is all they see besides the transactions.
- Check `sign inspect` before accepting. Every Node derives the Digests independently, so they must match what you expect.
- To accept or refuse automatically, use [[Triggers]] (the scaffolded `sign_accept` and `sign_refuse` Jobs) or an agent with sign Tools, and be aware of what that delegates.
