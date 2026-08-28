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
*and* the write from that one row, and the table above is generated from it, so a
value cannot be right in one place and wrong in another.

## What it changes

Everything it touches, and nothing else. Generated from `settings/` by
`bin/sync-readme` — do not edit by hand.

<!-- BEGIN SETTINGS -->

### `ergonomics` — applied by default

| Setting | Desired | Why |
| --- | --- | --- |
| `com.apple.finder ShowPathbar` | `true` | see the full path while navigating |
| `com.apple.finder ShowStatusBar` | `true` | item count and free space |
| `com.apple.finder FXDefaultSearchScope` | `SCcf` | search the current folder, not the whole Mac |
| `NSGlobalDomain AppleShowAllExtensions` | `true` | hidden extensions conceal file type |
| `NSGlobalDomain KeyRepeat` | `2` | fast repeat for modal editors |
| `NSGlobalDomain InitialKeyRepeat` | `15` | short delay before repeat begins |
| `NSGlobalDomain ApplePressAndHoldEnabled` | `false` | the accent menu blocks held-key repeat in Vim |
| `NSGlobalDomain NSAutomaticQuoteSubstitutionEnabled` | `false` | smart quotes corrupt code and shell strings |
| `NSGlobalDomain NSAutomaticDashSubstitutionEnabled` | `false` | em dashes corrupt CLI flags |
| `NSGlobalDomain NSAutomaticSpellingCorrectionEnabled` | `false` | autocorrect rewrites identifiers |
| `com.apple.dock autohide` | `true` | reclaim vertical space |
| `com.apple.screencapture location` | `~/Pictures/Screenshots` | keep the Desktop clean |

### `security` — applied only when you name the tier

| Setting | Desired | Why |
| --- | --- | --- |
| `com.apple.screensaver idleTime` (per-host) | `300` | lock the session after five idle minutes |
| `com.apple.SoftwareUpdate AutomaticDownload` (root) | `true` | download updates without waiting for a human |
| `com.apple.SoftwareUpdate AutomaticallyInstallMacOSUpdates` (root) | `true` | apply macOS updates automatically |
| `com.apple.SoftwareUpdate ConfigDataInstall` (root) | `true` | XProtect and malware definition updates |
| `com.apple.SoftwareUpdate CriticalUpdateInstall` (root) | `true` | security patches without prompting |
| `filevault` | `FileVault is On.` | full-disk encryption; enable in System Settings so the recovery key is shown once |
| `firewall` (root) | `State = 1` | inbound application firewall |
| `firewall-stealth` (root) | `stealth mode is on` | do not answer unsolicited network probes |
| `updates-schedule` (root) | `turned on` | automatic update checks |
| `touchid-sudo` (root) | `1` | Touch ID for sudo; rewrites sudo_local, which survives macOS updates |

### `opinionated` — applied only when you name the tier; can break an environment

| Setting | Desired | Why |
| --- | --- | --- |
| `com.apple.dock autohide-delay` | `0` | instant Dock reveal; some people want the delay |
| `com.apple.dock autohide-time-modifier` | `0.15` | faster reveal animation |
| `displaysleep` (root) | `10` | blank the display after ten idle minutes |
| `dns` (root) | `1.1.1.1` | Cloudflare resolvers; breaks corporate split-horizon DNS and VPN resolvers |

### `verify` — never changed, only reported

| Setting | Desired | Why |
| --- | --- | --- |
| `sip` | `enabled` | System Integrity Protection; changing it requires Recovery mode and is never scripted |
| `gatekeeper` | `assessments enabled` | Gatekeeper assessment of downloaded applications |
| `findmy` | `1` | Find My Mac; enable under your Apple Account in System Settings |
| `sharing` | `0` | file and screen sharing; disable individual services in System Settings |
| `spotlight` | `Indexing enabled` | Spotlight indexing |

<!-- END SETTINGS -->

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
