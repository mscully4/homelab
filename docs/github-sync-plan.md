# Plan: sync the server from GitHub

Status: proposed, not built yet (2026-11-30).

## Goal

When a change lands on `master` in `mscully4/homelab`, the server picks it up
and applies it without anyone SSHing in. Changes go through PRs as they do
today; merging is the deploy.

## Non-goals

- Two-way sync. Edits made on the server (including Home Assistant UI edits)
  are not committed back to GitHub. See [Server-side edits](#server-side-edits).
- Deploying stacks whose compose file lives outside this repo.
- Image updates. Pulling new `:latest`/`:stable` images stays a manual step.

## Approach

A systemd **user** timer on the server runs a sync script every 5 minutes.
`mjscully` already has lingering enabled, is in the `docker` group, and has an
SSH key GitHub accepts, so no new system-level setup is needed.

Polling was picked over a GitHub webhook because the server isn't reachable
from the internet (Tailscale Funnel only exposes :9001), and a 5-minute delay
doesn't matter for this repo. A webhook can be added later to trigger the same
script sooner; nothing in the design depends on how it's triggered.

## What a sync run does

1. **Lock.** Take a `flock` so overlapping runs can't happen.
2. **Preconditions.** Skip the run (and notify once) if any of these hold:
   - the checkout isn't on `master`;
   - there are uncommitted changes to tracked files (untracked files such as
     the backup tarball are ignored);
   - `master` has local commits that aren't on `origin/master`.
3. **Fetch.** `git fetch origin master`. If `origin/master` equals `HEAD`,
   exit quietly. If it isn't a fast-forward of `HEAD`, notify and stop.
4. **Stage the change.** List changed paths with
   `git diff --name-status HEAD origin/master` and export the new file
   contents to a staging directory with `git archive`.
5. **Validate before touching anything live:**
   - each changed compose file passes `docker compose config -q`;
   - changed Home Assistant YAML passes a config check (see below).
6. **Write the files.** Copy staged files into the working tree and delete
   removed ones. Paths under `home-assistant/config/` are owned by root (Home
   Assistant writes them from inside its container), so those are written by
   a throwaway root container; everything else is written as `mjscully`.
7. **Move git forward.** `git reset -q origin/master` (mixed reset) updates
   `HEAD` and the index without rewriting the working tree, which by now
   already matches. Confirm `git status --porcelain` is clean.
8. **Apply.** Run the handlers for what changed (next section).
9. **Record.** Log the old and new commit and what was applied, and send a
   short success notification.

### Why not just `git pull`

`git pull` as `mjscully` fails on any file Home Assistant owns. That's what
happened when syncing after PR #1. Running all of git as root in a container
instead would leave root-owned files in `.git/` and break normal use of the
repo. Steps 4–7 keep `.git/` owned by `mjscully` and use root only to write
the few files that need it.

## Handlers

| What changed | Action |
|---|---|
| `home-assistant/config/automations.yaml` | `automation.reload` |
| `home-assistant/config/scripts.yaml` | `script.reload` |
| `home-assistant/config/scenes.yaml` | `scene.reload` |
| `home-assistant/config/configuration.yaml` or other HA YAML | Restart Home Assistant (`homeassistant.restart`) |
| `<stack>/docker-compose.yml` for an allowlisted stack | `docker compose up -d` in that stack's directory |
| `<stack>/docker-compose.yml` for any other stack | Files are updated, nothing restarted; notify that a manual `up -d` is needed |
| Docs, README, anything else | Nothing |

Home Assistant calls go through its REST API with a long-lived access token.

**Config check:** use Home Assistant's `POST /api/config/core/check_config`.
It checks the live config directory, so the order for HA changes is: write
files → check → reload or restart. If the check fails, restore the previous
versions of the changed files, leave git at the old commit, and notify. The
bad commit gets fixed with a follow-up PR.

**Compose allowlist (initial):** `home-assistant` only. Immich, torrents and
the rest can be added one at a time once the sync has a track record. A
surprise `up -d` on Immich during an upload isn't worth the convenience.

## Failure handling and notifications

- Notifications go to the phone through Home Assistant
  (`notify.mobile_app_pixel_8_pro`). If Home Assistant itself is down, the
  run logs to the journal only.
- A failure is reported **once per commit**, not every 5 minutes. The script
  keeps the last failed commit in a state file and stays quiet until
  `origin/master` moves or a run succeeds.
- Any failure before step 6 leaves the server untouched. A failure in steps
  6–8 restores the previous file contents and leaves git at the old commit.
- `journalctl --user -u homelab-sync` shows every run.

## Server-side edits

Home Assistant writes `automations.yaml`, `scripts.yaml` and `scenes.yaml`
when automations are created or edited in its UI. Those edits make the
checkout dirty, and the sync then refuses to run (step 2) and notifies, so
nothing is silently overwritten.

To resolve: commit the edit (branch → PR → merge, or copy it into a PR from
elsewhere), or discard it, then the next run proceeds. The practical rule is
that **automations are edited through PRs**, and the UI is for trying things
out.

## Files this adds to the repo

- `sync/homelab-sync.sh`: the script above.
- `sync/homelab-sync.service` and `sync/homelab-sync.timer`: systemd user
  units, symlinked into `~/.config/systemd/user/`.
- `sync/allowlist`: stacks that may be restarted automatically.
- `sync/.env.example`: expected settings (HA URL, token variable name,
  notify target).

Secrets stay out of the repo: the HA token lives in
`~/.config/homelab-sync/env` (mode 600) and is never committed. The state
file and lock live under `~/.local/state/homelab-sync/`.

## Rollout

1. **One-time setup (Mike):** create a Home Assistant long-lived access token
   for the sync and save it in `~/.config/homelab-sync/env`.
2. **Dry-run mode:** the script supports `--dry-run`, which does steps 1–5
   and logs what it would do. Run the timer in dry-run for a few days.
3. **Test with a harmless change:** merge a PR that only edits a doc, then one
   that changes an automation's description, and confirm the reload and the
   notification.
4. **Turn on writes:** switch the timer to normal mode.
5. **Later:** widen the compose allowlist stack by stack; optionally add a
   webhook trigger.

## Open questions

- **Poll interval:** 5 minutes is the default. Shorter is fine; GitHub's
  limits aren't a concern at this rate over SSH.
- **Success notifications:** notify on every applied change, or only on
  failures?
- **Restarts:** is an automatic Home Assistant restart acceptable when
  `configuration.yaml` changes, or should that wait for a manual go-ahead?
