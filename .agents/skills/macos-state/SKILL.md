---
name: macos-state
description: Audit or converge a Mac against this repository's declared desired state. Use for macOS configuration, hardening, configuration-drift checks, or setting up a fresh install. Never apply the security or opinionated tiers without explicit consent.
---

# macOS state

Run `bin/macos-state audit` first.

Read `AGENTS.md` in the repository root before acting. It carries the required
sequence, the consent rules for each tier, the reporting taxonomy, and the
macOS interpretation facts that stop plausible-sounding bad advice.

`settings/` is the only source of setting values. Never edit it to make an audit
pass.
