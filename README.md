```
╭─────────────────────────────────╮
│ ● ● ●                           │
│  macstate                       │
│  31 ok · 0 drift · 0 unknown    │
╰─────────────────────────────────╯
```

**Declare your Mac's settings once. Audit any Mac against them, or converge one.**

`bash 3.2` · zero dependencies · validated on macOS 26.6, Apple silicon

## Quick start

```sh
git clone https://github.com/neuramance/macstate && cd macstate
bin/macstate audit     # read-only: what matches, what drifted
bin/macstate apply     # converge the safe tier, nothing else without asking
```

Exit codes: `0` conforms · `1` drift, or work still pending after `apply` · `2` a
check could not run. `2` outranks `1`, because a check that cannot run is
indistinguishable from one that passed.

## For AI agents

Read **[`AGENTS.md`](AGENTS.md)** first — the required sequence, the consent rule
per tier, and the reporting format. `CLAUDE.md` symlinks to it, and a skill is
registered for Claude Code and Codex under `.claude/` and `.agents/`.

## Why a manifest

Every setting is declared once in `settings/`. `bin/macstate` derives the check
*and* the write from that one row, so a value cannot be right in the docs and
wrong in the code. This file explains why; the manifest holds the values.

## Tiers

| Tier | Applied | What |
| --- | --- | --- |
| `ergonomics` | by default | Finder, keyboard, Dock, screenshots. No security effect, reversible, no password. |
| `security` | only when named | Firewall, automatic updates, Touch ID for `sudo`, encryption, screen lock. |
| `opinionated` | only when named | Preferences that can break an environment: forced resolvers, Dock timing. |
| `verify` | never | Reported only. SIP and Gatekeeper need Recovery; Find My and sharing live in System Settings. |

## It will not weaken your Mac

The baseline is the safe value everywhere — encryption on, screen lock on,
firewall on. This author's own Mac deviates on three points, and those live in
`profiles/example-permissive.tsv` where you ask for them by name. Nothing on the
default path turns a protection off.

Two settings are never automated. `fdesetup enable` prints a FileVault recovery
key exactly once, and a script that captures that output can lose it
permanently, so FileVault is reported rather than set. SIP is the other: it needs
Recovery mode.

## Root-owned settings

`audit` never needs a password; the system preference files it reads are
world-readable. `apply` writes only what you already own. Anything needing root
is written to `macos-admin-steps.sh` for you to read and run yourself. An agent
cannot authenticate `sudo`, and this repo does not pretend it can.

## Profiles and packages

A profile overrides any row's desired value, keyed by identity, with the reason
recorded beside it. Same schema, applied last, last wins. That is the whole
mechanism.

`packages/Brewfile.example` is a starting point, never applied automatically.
Check it with `brew bundle check --file=… --no-upgrade`; without `--no-upgrade`
it fails the moment anything has an update pending.

## Scope

macOS system state only. Shell config, editors, and personal tooling belong in a
dotfiles repo. Time Machine destinations, MDM, and anything needing Recovery are
out of scope. Preference keys move between releases and Intel Macs use a
different Homebrew prefix, so `audit` warns when the version differs.
