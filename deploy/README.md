# git-deploy

Merging to `master` is the deploy. A systemd user timer on the server checks
each enabled repo every 2 minutes. When the branch has moved, it runs that
repo's own `.deploy/hook` to apply the change and sends a phone notification
through Home Assistant. The design is in
[docs/github-sync-plan.md](../docs/github-sync-plan.md).

The engine lives in this repo but works for any repo checked out on the server.

## What a run does

`git-deploy <name>`:

1. Takes a lock, so runs never overlap.
2. `git fetch`es the branch. If nothing moved, it stops quietly.
3. Refuses to deploy, and notifies once per commit, if the checkout isn't on
   the branch, has uncommitted changes to tracked files (for example a Home
   Assistant UI edit), or has local commits that aren't on GitHub.
4. Runs `.deploy/hook OLD NEW` **as it exists in the new commit**, so changes
   to the hook deploy themselves. A repo without a hook is just fast-forwarded.
5. Moves `HEAD` to the new commit with `git reset` (the hook has already
   written the files), checks the tree is clean, and notifies.

A failure is reported once per commit, not every 2 minutes. Every run is in
`journalctl --user -u git-deploy@<name>`.

## Hook contract

A repo opts in by committing an executable `.deploy/hook`. It is run from the
repo root as `.deploy/hook OLD NEW`, with `HEAD` still at `OLD`, and must:

- leave every tracked file matching `NEW` on success, or exactly as at `OLD`
  on failure (exit non-zero);
- print a short summary on stdout (it becomes the notification body) and
  details on stderr;
- do nothing but print its plan when `DRY_RUN=1`.

Everything set in the env files is exported to the hook.

The homelab hook (`.deploy/hook` at the repo root) writes Home Assistant's
root-owned config through a throwaway root container, asks HA to check the
config, then reloads automations, scripts or scenes (or restarts HA when other
config changes). It runs `docker compose up -d` only for stacks listed in
`.deploy/compose-allowlist`. If a step fails it restores the old files.

## Setup on the server

One time:

```bash
mkdir -p ~/.config/git-deploy ~/.local/bin
ln -sf ~/homelab/deploy/git-deploy ~/.local/bin/git-deploy
systemctl --user link ~/homelab/deploy/systemd/git-deploy@.service ~/homelab/deploy/systemd/git-deploy@.timer
install -m 600 ~/homelab/deploy/common.env.example ~/.config/git-deploy/common.env
```

Then create a Home Assistant long-lived access token (profile → Security) and
put it in `HA_TOKEN=` in `~/.config/git-deploy/common.env`.

Per repo (here, homelab):

```bash
cp ~/homelab/deploy/repo.env.example ~/.config/git-deploy/homelab.env   # edit REPO_DIR
systemctl --user enable --now git-deploy@homelab.timer
```

New repos start in dry-run mode. Watch the journal, then set `DRY_RUN=0`.
`git-deploy <name> --dry-run` runs one dry pass by hand.

## Adding another repo

1. Clone it on the server.
2. Optionally commit a `.deploy/hook` (see the contract above). Without one,
   the repo is only fast-forwarded.
3. Add `~/.config/git-deploy/<name>.env` and enable `git-deploy@<name>.timer`.

Whoever can merge to a repo's branch can run code on the server through its
hook, so protect the branch on GitHub before adding collaborators.
