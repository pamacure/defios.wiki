# Backup and Passphrase

## `defios backup <path>`

Seals into one file, under the Vault passphrase, everything needed to bring this Node back: its identity, Vault (keys, Key shares, Secrets), each Group's Record, Workspaces, Agent Profiles and other local config. It leaves out what peers give back (the COSL replica) and what belongs to this machine alone (tailnet state, the Outbox, Recaps, Transcripts). It works while `serve` runs.

```bash
defios backup ~/defios-$(date +%F).backup
```

**A Backup holds only the Keys that existed when it was taken.** Take a fresh one after every new Key. Without a Backup, a lost machine's share is gone for good.

## Restore: `defios init --from-backup <file>`

Restore into an empty config and data directory instead of running `init`:

```bash
defios init --from-backup ~/defios-2026-11-04.backup
```

It asks for the passphrase the Backup was sealed under, and the restored Vault keeps it. The Node comes back with the same Node ID, keys, shares, Secrets, Records, Workspaces and Agent Profiles.

- Plugins installed from git are fetched again at the commit `plugins.lock` pins. A Plugin installed from a local path is listed as `missing` until `defios plugin update <plugin>` copies it again.
- Before `serve`, store a fresh preauth key (`defios secret set TS_AUTHKEY`) and remove the old machine's registration in headscale.
- **The old machine must never run this Node again.** Two copies of one Node break the Group's log.

## `defios passphrase change`

Re-seals the whole Vault under a new passphrase. Stop `serve` first, because it holds the old one.

```bash
defios passphrase change
```

It asks for the old passphrase (or reads `--passphrase-file` / `DEFIOS_PASSPHRASE`), then the new one twice (or reads `--new-passphrase-file`, never the environment). The Vault is sealed into `vault.new/` and checked before it replaces `vault/`. If the change is interrupted, other commands refuse the Vault until you rerun the command to finish.

Backups already taken are **not** re-sealed and still open with the old passphrase, so take a new Backup after changing it.

## Best practices

- Keep Backups off the machine, for example on a USB stick or in another location, and keep the passphrase separately.
- Back up after `session` mints a Key, after `passphrase change`, and after adding important Secrets or agents.
- Test a restore with `--dir` into a scratch directory, but never run `serve` on the restored copy while the original is live.
