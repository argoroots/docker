# TODO

## Change

- [ ] **Migrate matter-server to the matter.js server.** python-matter-server was archived on 2026-06-23; 8.1.2 is its final release, so `:stable` gets no more fixes. The replacement is `ghcr.io/matter-js/matterjs-server:stable` ([repo](https://github.com/matter-js/matterjs-server), see `docs/docker.md` and `docs/migration.md`). It migrates the old data on first start, reportedly one-way, so take a backup first. If it keeps the Thread dataset across restarts, the `matter-thread-credentials` watcher can be removed too.

## Add

- [ ] **Failure alerts.** Notify through a Home Assistant webhook when the backup fails (`OnFailure=` on `docker-backup.service`) and when autoheal restarts a container (a line in `docker-autoheal.sh`). Today both are only visible in `journalctl`.
- [ ] **Off-site backup copy.** The restic repo is on ssd1 in the same Pi, so losing the Pi or the SSD, or deleting it from File Browser, takes the backups with it. Add a `restic copy` to a second repo after each run. Destination not decided yet: NAS, another machine or cloud storage.

## Check

- [ ] **Prusa Connect back on `:latest`.** `prusa-connect.yaml` is pinned to `0.1.0-beta.1` because no stable release, and so no `:latest` tag, exists yet. Once [a release](https://github.com/prusa3d/prusa-connect/releases) is out, switch the tag back.

- [ ] **Images actually update.** With `:latest` everywhere, images only update if Portainer re-pulls them. Check that "Re-pull image" is enabled in each stack's GitOps settings.
- [ ] **Host firewall rollout.** After a week in log-only mode with a quiet `journalctl -k -g host-firewall`, switch the final `accept` to `drop` (see README).
