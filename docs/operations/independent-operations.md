# Independent Chatty operational duties

Current state: M4 transferred the operational duties
([issue 1556](https://github.com/openape-ai/openape-history/issues/2169)), M5 stopped
the five Coolify management containers and M6 gave every workload one
definition. Coolify was removed completely: its containers on 2026-11-24, its
images, volumes, final archive and `/data/coolify` on 2026-12-05. Start with [Operating Chatty without Coolify](#operating-chatty-without-coolify-m7);
the M4 wording below describes how the duties were transferred.

Before and after every infrastructure change, and at intermediate checkpoints,
verify the separate `docpit.crm.delta-mind.at` CRM using normal system/VPN DNS,
trusted TLS, existing login, state, deferred details and bounded searches. Stop
progression on a regression. Forced-IP probes cannot satisfy this gate.

## Ownership and installation

Reviewed source is in `scripts/operations/`. Install Python helpers root-owned,
0755 under `/usr/local/libexec/`; configuration is root-owned, 0600 under
`/etc/openape-operations/`. Never commit production configuration or credentials.
Preserve exact original files/settings in a private recovery directory before
installation. Keep the current proxy, firewall and per-namespace MPTCP settings.

| Duty | Single scheduler/owner | Contract |
| --- | --- | --- |
| Database/file recovery | Existing `openape-backup.timer` | Existing tar and encrypted Restic stages; no pruning |
| Image/build cache | `openape-cleanup.timer` | Daily, explicit IDs, seven-day age, ten objects/1 GiB maximum |
| Local workload health | `openape-health.timer` | Every minute; Docker/systemd, disk, backup age, MPTCP |
| External availability | Mac mini LaunchAgent `ai.openape.chatty-health` | Every five minutes; normal HTTPS and fresh host receipt |
| Reports checkpoint | Patrick/operator | Weekly review, before schema changes, measured replay/sequence triggers |
| Mail certificate renewal, runner cache, CI image warming | Existing specific timers | Preserve their independent scope and the CI pause |

The external checker is independent of Chatty. It stores private local state and
transition history, and invokes only local macOS notifications. It does not send
mail or third-party messages. Execution of `osascript` proves notification API
submission, not that a person read the notification. The Mac must remain awake,
online and logged in; no redundant off-Mac alert delivery is claimed.

The existing Monitor service runs on Chatty and sends mail on transitions. Do
not use it to simulate a host outage or silently change its recipients/settings.

## Backup lifecycle

Neither backup stage captures Coolify any more (removed 2026-12-05). Snapshots
taken until 2026-11-21 still contain the final Coolify SQL archive; nothing is
restored from them into production. Keep all valid archives/snapshots at least
30 days, with no automatic pruning. The encrypted supplement also exports
explicitly protected rollback image IDs from the cleanup policy, not only images
attached to current containers.

## Bounded cleanup

`cleanup.json` contains a nonempty `protectedImages` array of exact image IDs.
Seed it from the verified recovery inventory and current image inventory; add
new rollback IDs before any deployment retires their containers. All existing
container image IDs are additionally protected at each run. Missing protected
images fail closed. Tagged images and repository digests are never candidates.

Cache inventory comes from the local Docker Engine `/system/df` API, preserving exact byte sizes,
boolean usage flags and absolute timestamps. The helper requires the local `default` Docker context
and its single-node engine builder; it rejects remote or container-backed builders. Formatted
`buildx du` JSON is not an inventory contract. Cache pruning explicitly targets that same builder.

Run `/usr/bin/python3 /usr/local/libexec/bounded_cleanup.py` for a dry run;
`--apply` uses the same selection and rechecks before each deletion. The helper
uses one lock, no force image removal, and explicit cache-ID/age filters. It never
prunes containers, networks, volumes, registry blobs or backup objects. Receipts
name every selected ID and declared size. Layer sharing can reduce actual bytes
reclaimed. A zero-candidate normal run and repeat are valid no-op results.

## Reports checkpoint rotation

The ordinary nightly backup does not advance the external authority checkpoint.
Patrick/operator reviews the current `reports-recovery.mjs status` weekly and
before every schema change. Rotate when replay exceeds 15 measured minutes or
the chain exceeds 10,000 transactions; these conservative operating triggers
reserve time within the provisional four-hour core recovery objective.

1. Pass CRM and protected Reports read baselines. Preserve the exact running
   image, config and restart policy; acquire an exclusive maintenance lock and
   confirm no ordinary backup capture is active.
2. Disable the Reports restart path and stop its single writer, including the
   retention worker. Do not run another writer or disable authority enforcement.
3. Capture the frozen current database into the existing encrypted off-host
   Restic repository. Keep the full snapshot ID and absolute snapshot path.
4. Run the reviewed `checkpoint` command described in
   [independent Reports recovery](reports-independent-recovery.md), with
   `--writers-frozen`, the existing protected config and Restic wrapper. The CLI
   retrieves and fully compares the checkpoint before conditionally moving the
   head. Mount trusted CA roots; never bypass TLS verification.
5. Verify current head/local status, resume the **same** authority-aware image
   and restart policy, then verify normal private/refused reads and CRM.

Do not prune old checkpoints or transaction records. On an ambiguous failure,
keep Reports fenced and inspect the current authenticated head; reconcile or
recover to that authority before resuming. Never restore an older head/journal.
M4 assigns this procedure; it adds no automatic writer-stop timer. A future
schema migration needs its own compatible checkpoint and verification.

## Per-duty rollback

Pause the affected replacement timer or LaunchAgent and wait for its lock before
restoring its exact protected helper/config. For backup, restore only the prior
mandatory-active helpers while the DB remains running; no database restore.
For health, remove only the replacement checker and restore only that prior
monitoring duty. Cache deletion cannot be undone; retained image/data preservation
must already have passed before deletion.

## Container MPTCP mitigation

Container `net.mptcp.enabled` is per network namespace and resets to 1 when a
container is recreated unless its definition sets it. Every service in
`compose/chatty.yml` sets `sysctls: net.mptcp.enabled: "0"`
([issue 1558](https://github.com/openape-ai/openape-history/issues/2173)); it takes
effect at each service's next deploy. Containers started from other host
definitions (static sites and other host-defined apps) still need
`nsenter -t PID -n sysctl -w net.mptcp.enabled=0` after recreation until M6
gives them source-owned definitions. The IdP currently runs with the known
value 1 and `health.json` expects `"1"`; after its first deploy with this file,
health reports `mptcp:openape-prod-idp-1` and the expected value must be set to
`"0"`.

`compose/docs-site.yml` sets the same sysctl on every service; the existing
MPTCP test covers both files.

## Host-defined workloads (M6)

Containers that are not built from this repository get exactly one root-private
definition at `/srv/workloads/NAME/compose.yaml`. The directory is never a served
content root. Each definition keeps the container name, the network, mounts and
ports. It pins the image to its current ID or digest and sets
`net.mptcp.enabled: "0"`. Secrets live only in a root-owned `0600` env file next
to the definition. A repeated `docker compose up -d` must recreate nothing.

Cutover per container: record the served content hash and stop the old container
before the new one starts, so two writers never share a data directory. Set the
old container to `restart=no`, rename it `NAME-before-m6` and add that name to
`retired` in `/etc/openape-operations/health.json`. Then run `compose up -d`.
The `NAME-before-m6` copies were removed on 2026-11-24 (owner decision); the
cutover rollback to them no longer exists.

The recovery backup also captures every container's compose config files and
the `.env` in its compose working directory, so a definition outside the usual
roots is still restorable.

## Operating Chatty without Coolify (M7)

Coolify is removed
([issue 1560](https://github.com/openape-ai/openape-history/issues/2179) documented
the handover; removal 2026-11-24 and 2026-12-05). Each workload has exactly one definition:

| Kind | Definition | Deploy or change |
|---|---|---|
| OpenApe apps | `compose/chatty.yml`, installed as `/home/openape/prod/docker-compose.yml` | `pnpm run deploy:image <target>`; rollback through `<APP>_TAG_PREV` |
| Docs site | `compose/docs-site.yml` | `pnpm run deploy:docs-site` |
| Sites from other repositories | their `compose/chatty*.yml` | their `scripts/deploy-image.mjs` |
| Host-defined workloads | `/srv/workloads/NAME/compose.yaml` (root `0600`) | `docker compose -f … up -d`; see [Host-defined workloads (M6)](#host-defined-workloads-m6) |
| Edge | `/srv/openape-proxy/compose.yaml` and `dynamic/*.yml` | [Independent Traefik edge](independent-edge.md) |
| Host services | systemd units | `systemctl restart UNIT` |

The root-private catalog `/srv/openape-operations/catalog.md` lists every
workload with its definition, source, image, data, routes and start, restart
and rollback commands, plus an operator quick start. Health is configured in
`/etc/openape-operations/health.json` and checked every minute; the independent
Mac checker alarms on transitions. Backups, off-host restore and cleanup follow
the sections above.

The Docker network named `coolify` and its gateway `10.0.1.1` are load-bearing.
Traefik reaches containers by name on that network, and every host-port backend
is reached through `10.0.1.1`: route URLs, host port bindings and firewall rules
use `10.0.1.0/24`. The name is historical; the network does not depend on
Coolify and stayed when Coolify was removed.
Renaming it is a separate migration that recreates every attached container.

Rollback rules:

- Tag rollback: the `<APP>_TAG` variable names come from the compose file, and
  every `deploy:image` writes the previously live tag to `<APP>_TAG_PREV`. That
  is one level of history: after a retry or a repeated deploy it may not be the
  last good image. Tags are `prod-<commit>`, so a known-good earlier commit can
  be chosen instead. Only `<APP>_TAG` and `<APP>_TAG_PREV` stay on chatty, so
  upload an older image first from the Mac that built it
  (`docker pussh registry.openape.ai/<image>:prod-<commit> ubuntu@chatty.delta-mind.at`). Before
  rolling back, check the commit range for schema or data migrations. If the
  broken release migrated data, do not run the older image on it: fix forward,
  or restore data from the pre-deploy snapshot as a separate decision. Take an
  on-demand backup first. Keep a timestamped copy of `.env`
  (`.env.before-rollback-$(date +%FT%H%M%S)`), set `<APP>_TAG`, and run
  `docker compose --env-file .env -f docker-compose.yml up -d --no-deps SERVICE`
  in the host directory. `compose/chatty.yml` sets `name: openape-prod`, so this
  targets the existing project. A deploy also installs `compose/chatty.yml` of
  the deployed commit as `docker-compose.yml`. Compare it with
  `git diff <good-commit> <deployed-commit> -- compose/chatty.yml`. The file is
  shared by every OpenApe app: if the affected service's block changed, keep a
  dated copy of the installed file and revert only that block; never install a
  whole older file, because a later restart of another service would recreate it
  from the old definition. Always use `up -d --no-deps SERVICE`, so no other
  service is recreated.
- After every `docker start` or recreation, check MPTCP. A container without a
  persistent sysctl starts with 1: `nsenter -t PID -n sysctl -w net.mptcp.enabled=0`.
- Edit only the current config `/etc/openape-operations/health.json`
  (the receipt in `/var/lib/openape-operations/` is output): write a `.new` file with mode `0600`
  and rename it over the original. Move just the affected names; never restore
  an older full copy.
- Restore from backup: snapshots contain plain host paths (restored below
  `<target>/`), and an on-demand backup uploads immediately. Pick a snapshot
  taken after the file's last good change and compare the SHA256 before using
  it. A non-root restore cannot keep owners; set owner and mode on the host to
  those of the protected copy or the original before putting a file back.
- Retirement rollback: route files are shared by many hosts. Re-add only the
  removed router block from the protected copy; never copy a whole older route
  file back.
- If a rollback step fails, stop and keep every file, bring back the last
  working state, then decide separately.
- Run the CRM continuity gate before and after every infrastructure change,
  including a plain restart.

The M5 and M6 rollback artifacts were deleted by owner decision on 2026-11-24
and 2026-12-05.
