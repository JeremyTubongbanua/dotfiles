---
name: telemetry-demo
description: >-
  Run the Atsign Control Center telemetry demo on this Mac from an atsign_control_center worktree, the way the user wants it run: Docker on OrbStack, the demo in its own herdr workspace with one tab per process, and everything ephemeral except Loki's history. What the demo runs (components, ports, apps files, Atsign roles, sign-in, start and redeploy commands) comes from the worktree's own `.agents/skills/telemetry-demo/SKILL.md`; this skill covers how to run it here. Use when asked to run, rebuild, restart, update or tear down the local telemetry demo, to try instrumented atServer, collector, web service, sign-in, management or application code end to end, and after changing code that a running demo serves, so the user can see the change.
---

# Telemetry demo on this Mac

## Read the repo skill first

What the demo runs is defined in the Control Center repository, not here: `<worktree>/.agents/skills/telemetry-demo/SKILL.md` in the worktree the demo runs from. It lists the components, ports, apps files, Atsign roles, sign-in, the start command, what to redeploy after each kind of change, the checks and the troubleshooting. Read it from that worktree before anything else and follow it. When it and this skill disagree about what runs, the repo skill wins; this skill only says how it runs on this machine.

A worktree without that file or without `tools/deploy/local/demo_*.sh` predates the demo; use one that has them.

## Pick the worktrees and inputs

- Control Center worktrees are `~/GitHub/atsign/atsign_control_center/<branch>`, at_server worktrees `~/GitHub/atsign/at_server/<branch>`.
- Only one demo runs at a time. Before starting, check what runs now: `herdr workspace list` shows a `telemetry demo` workspace, and `docker inspect telemetry-demo-registrar --format '{{range .Mounts}}{{.Source}}{{"\n"}}{{end}}'` shows which worktree it runs from. Starting from another worktree replaces that demo, so say so and confirm first.
- Ask for the at_server worktree when you can't infer it. Before building, tell the user which commit (`git -C <dir> log -1 --oneline`) and uncommitted changes (`git -C <dir> status --short`) the EE will be built from.
- Ask which account the user signs in with when unsure; the git author email is often a different account.
- The user's own apps mixes are `tools/deploy/local/demo_apps.*.local.json` in the worktree under test. List them and use the one the user names, else the repo skill's default.

## Docker is OrbStack

- Docker on this Mac is OrbStack, and Docker Desktop isn't installed: `docker context show` prints `orbstack`. The scripts' hint `open -a Docker` doesn't apply here.
- When `docker info` fails, start it with `orbctl start` and wait until `orbctl status` prints `Running` and `docker info` answers.
- Volumes, `telemetry-demo-loki-data` among them, live in OrbStack's data and survive `orbctl stop`, `orbctl start` and Mac restarts. Never run `orbctl reset` and never use OrbStack's settings to reset or delete data: both delete every volume, and Loki's history with them.
- If the engine hangs (usually a full disk), ask the user to free space and restart OrbStack (`orbctl stop`, then `orbctl start`). Containers don't survive it; volumes do. Then run the demo's start command again.

## herdr

- The demo is the one task that gets its own herdr workspace, labelled `telemetry demo`, which `demo_start.sh` creates or reuses. Everything belonging to the demo runs in a tab there, including anything you add ad hoc (an extra device, a fake registrar, a log tail), so closing that workspace tears it all down. Never run demo processes in the harness's background shells or in the current workspace's tabs.
- `demo_start.sh` is a one-shot command; run it from the agent's shell. It hands `demo_up.sh` to the `setup` tab and prints the workspace and setup pane IDs.
- Wait on the setup pane instead of polling: `herdr pane wait-output <setup pane> --regex 'DEMO READY|Timed out|is in use|must |No |not running|error|missing|needs settings' --timeout 900000`, then `herdr pane read <setup pane> --source recent-unwrapped --lines 80`. `wait-output` also matches text already on screen, so after a rerun match the run's own timestamp, such as `--regex '\[HH:MM:[0-9]+\] Restarted:'` with the run's start time.
- When a step fails, find its tab with `herdr tab list --workspace <id>` and read its root pane with `herdr pane read` before changing anything.
- To add an ad hoc process, create a tab in the demo workspace (`herdr tab create --workspace <demo workspace> --label <label> --no-focus`) and start it there with `herdr pane run <pane> '<command>'`.

## Ephemeral

- Every demo container runs in the foreground of its tab with `--rm`, so Ctrl+C, closing the tab or closing the workspace removes it. Run any extra container the same way, never with `-d`: `docker run --rm -it --name telemetry-demo-<name> --label telemetry-demo ...` in a demo tab, so `demo_down.sh` catches it too.
- Ad hoc files (fake registrars, scratch apps files, logs) go under `/tmp/atsign_control_center/` or the worktree's git-ignored `tools/deploy/local/.work/`, never in tracked paths.
- Loki's volume is the only thing that outlives a run. Delete it only when the user asks for that in the current request; if wiping looks like the only fix, explain why and ask first.

## Secrets and system files

- Sign-in credentials are in `~/.config/atsign_control_center/` (`google.env`, `oauth2-proxy.env`). `demo_up.sh` reads them itself; never read, grep, print or name them in your own commands. A `redirect_uri_mismatch` or `AADSTS50011` means the user must add the redirect URI the repo skill names; remind them instead of asking for credentials.
- Never read, print, grep, copy or edit `.env` files, and never name their paths in your own commands. When a worktree lacks the web service's `.env` that Google sign-in needs, ask the user to copy it from a worktree that has one, as a `!` command they run themselves:

  ```bash
  ! cp <worktree that has it>/packages/monitoring/web_service/.env \
    <this worktree>/packages/monitoring/web_service/.env
  ```
- If `vip.ve.atsign.zone` doesn't resolve to 127.0.0.1, ask the user to add `127.0.0.1 vip.ve.atsign.zone` to `/etc/hosts`; never edit it yourself.

## After changing code

When a `telemetry demo` workspace is running and you change code it serves in the worktree it runs from, the user expects to see the change without asking. Once the change passes its tests, redeploy with the command from the repo skill's "After changing code" table, wait for that run's own `Restarted:` line, then check it: `/healthz` for `web`, the app's tab for an app, and for UI work a screenshot through Claude in Chrome, reusing a tab already on the dashboard (the address the setup printed after `DEMO READY`). End by telling the user what restarted and exactly where to look, such as `http://localhost:8080/#/connections`. A change in another worktree doesn't reach the running demo; say so instead of switching the demo's worktree.

## Tear down

Only when the user asks: close the workspace with `herdr workspace close <id>`. `docker ps --filter label=telemetry-demo` should then list nothing; if a container survived, run `tools/deploy/local/demo_down.sh`. Loki's volume stays.
