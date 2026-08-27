# macOS desired state

One manifest of macOS settings, and one script that either verifies a Mac
against it or converges one. Point an AI agent at this repository and it can
bring a Mac to a documented state without guessing at `defaults` keys.

## Why a manifest

Every setting is declared once, in `settings/`. `bin/macos-state` derives both
the check and the write from that single row, so a value cannot be right in the
documentation and wrong in the code. This file explains *why* the settings are
what they are and never restates a value. Read the manifest for values.

## Usage

    bin/macos-state audit                          # read-only, reports everything
    bin/macos-state audit --profile example-permissive
    bin/macos-state apply                          # converges the ergonomics tier
    bin/macos-state apply --tier security --dry-run

Exit codes: `0` conforms, `1` drift (audit) or work still pending (apply), `2` a
check could not run at all. `2` outranks `1`, because a check that cannot run is
indistinguishable from one that passed, and that is worse than known drift.

## Tiers

| Tier | Applied | What |
| --- | --- | --- |
| `ergonomics` | by default | Finder, keyboard, Dock, screenshots. No security effect, reversible, no password needed. |
| `security` | only when named | Firewall, automatic updates, Touch ID for `sudo`, disk encryption, screen lock. |
| `opinionated` | only when named | Real preferences that can break an environment: forced resolvers, Dock timing. |
| `verify` | never | Reported only. SIP and Gatekeeper cannot be set outside Recovery; Find My and sharing belong in System Settings. |

## This repository will not weaken your Mac

The baseline is the safe value everywhere: encryption on, screen lock on,
firewall on. The author's own Mac deviates on three points, and those deviations
live in `profiles/example-permissive.tsv`, where you have to ask for them by
name. Nothing on the default path turns a protection off.

Two settings are deliberately never automated. FileVault is one: `fdesetup
enable` prints a recovery key exactly once, and a script that captures that
output can lose it permanently, so the manifest reports FileVault and points you
at System Settings. SIP is the other, because it requires Recovery mode.

## Root-owned settings

`audit` never needs a password; the system preference files it reads are
world-readable. `apply` writes only what you already own. Anything requiring
root is written to `macos-admin-steps.sh` for you to read and run yourself. An
agent cannot authenticate `sudo`, and this repository does not pretend it can.

## Profiles

A profile overrides the desired value of any row, keyed by identity, with the
reason recorded alongside it. Same schema, applied last, last wins. That is the
whole mechanism.

## Packages

`packages/Brewfile.example` is a starting point, never applied automatically,
and not a copy of the author's machine. Check presence with `brew bundle check
--file=... --no-upgrade`. Without `--no-upgrade` it fails the moment any package
has an update pending, which makes it useless as a presence check.

## Scope

macOS system state only. Shell configuration, editors, and personal tooling
belong in a dotfiles repository. Time Machine destinations, MDM enrollment, and
anything requiring Recovery are out of scope.

Validated on macOS 26.6, Apple silicon. `audit` warns on other versions:
preference keys move between releases, and Intel Macs use a different Homebrew
prefix.
