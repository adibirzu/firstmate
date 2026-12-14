# HANDOFF: firstmate

Updated: 2026-12-14 from `main` at `a29bfe681c90e3b3f68c70a84ae5f90544aba126`. Facts below were read from the repo and GitHub on that date; anything not found is marked unknown.

## Purpose
- Talk to one agent. Ship with a crew.
- Repo: adibirzu/firstmate (public); default branch `main`.

## Done
- Latest commit on `main`: 2026-11-24 Merge pull request #164 from adibirzu/adibirzu/feat-fm-orca-worktree-setup-main
- Recent history:
  - a29bfe6 2026-11-24 Merge pull request #164 from adibirzu/adibirzu/feat-fm-orca-worktree-setup-main
  - 3df8a99 2026-11-24 fix(orca): eliminate stdin heredocs in worktree hooks and tests
  - e8faaf2 2026-11-23 docs(orca): index worktree setup and archive scripts in toolbelt
  - cec2a9c 2026-11-23 test(orca): verify orca.yaml hooks behaviorally without PyYAML or source greps
  - a6cf471 2026-11-23 fix(orca): follow symlinked .git gitfiles with FIFO-safe read, protect gitdir target and alternates in archive

## Next
1. Review and land or close the 6 open PR(s) listed below.

## Branch and PR
- Base: `main` at `a29bfe681c90e3b3f68c70a84ae5f90544aba126`.
- Open PRs:
  - #159 perf(herdr): discover projection journals once per cleanup (`fm/fm-herdr-discovery-20261114`) https://github.com/adibirzu/firstmate/pull/159
  - #146 feat(local-agents): dispatch GitHub issue jobs to local agents (`feat/138-local-agents-dispatch`) https://github.com/adibirzu/firstmate/pull/146
  - #120 feat: sync fork tree with upstream Firstmate (`fm/fm-upstream-plugin-bridge-r2`) https://github.com/adibirzu/firstmate/pull/120
  - #119 feat(bin): add capacity and duplicate-work spawn guards (`fm/fm-upstream-plugin-bridge-r1`) https://github.com/adibirzu/firstmate/pull/119
  - #113 feat(bin): worker handoff file and wip checkpoints for cross-host resume (`feat/worker-handoff-checkpoint`) https://github.com/adibirzu/firstmate/pull/113
  - #112 fix(herdr): send bare-shell reset keys as raw control bytes (`fm/fm-herdr-csiu-reset`) https://github.com/adibirzu/firstmate/pull/112
- Open issues (up to 10):
  - #163 test(herdr): enforce named lab helper isolation across real test family https://github.com/adibirzu/firstmate/issues/163
  - #162 fix(classifier): preserve bounded status events on macOS Bash https://github.com/adibirzu/firstmate/issues/162
  - #158 Keep process-event launch IPC off unsupported state filesystems https://github.com/adibirzu/firstmate/issues/158
  - #156 Bound repeated Herdr projection discovery before the startup wake queue https://github.com/adibirzu/firstmate/issues/156
  - #155 Managed Claude custom footer blocks safe composer detection and recovery https://github.com/adibirzu/firstmate/issues/155
  - #148 CI: tests/fm-pi-primary-types.test.sh fails on main (TS2339 'prompt' on BeforeAgentStartEvent) https://github.com/adibirzu/firstmate/issues/148
  - #147 SMOKE: agent:research end-to-end (local agents #138) https://github.com/adibirzu/firstmate/issues/147
  - #145 LOCAL-AGENTS: issue-mapper agent (local) https://github.com/adibirzu/firstmate/issues/145
  - #144 LOCAL-AGENTS: fleet-monitor agent (local) https://github.com/adibirzu/firstmate/issues/144
  - #143 LOCAL-AGENTS: ocr-runner agent (local) https://github.com/adibirzu/firstmate/issues/143

## Resume
- unknown: no package.json, Makefile, pyproject or check script found. Clone https://github.com/adibirzu/firstmate.git and read the README.
- CI workflows: ci.yml, no-mistakes-required.yml, windows-herdr-spike.yml.

## Do not repeat
- unknown: no record of failed attempts or already-green checks was found in the repo.

## Model or lane
- Follow fleet policy: the author and the reviewer come from different model families; Adi decides merges and deploys.
- Repo-specific model rules: see `AGENTS.md` and `CLAUDE.md`.

## Pointers
- Status owner: unknown.
- Other state files present: `AGENTS.md`, `CLAUDE.md`.
- Re-check with `python3 -I tools/hl-handoff-audit.py --check --repo .` from harness-library.
