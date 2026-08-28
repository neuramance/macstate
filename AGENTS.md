# AGENTS.md

You have been pointed at a repository that changes a person's Mac. Follow this
sequence; do not improvise a shorter one.

## Sequence

1. Run `bin/macstate audit` and read the whole output. Record
   `sw_vers -productVersion` and `uname -m`. If audit warned about the macOS
   version, say so before proposing anything.
2. Report drift grouped by tier. For each drifting row, name the tier, say
   whether it needs root, and explain what the change actually does using that
   row's `why` column.
3. Apply `ergonomics` only after the person has seen what will change. Show
   `--dry-run` output first if they have not seen it.
4. Never apply `security` or `opinionated` without explicit consent in the
   current conversation. Consent to one tier is not consent to another. Note
   that `opinionated` includes forcing DNS resolvers, which breaks corporate
   split-horizon DNS and VPN-managed resolvers — say that before proposing it.
5. Never run the emitted `macos-admin-steps.sh` yourself, and never attempt
   `sudo`. Give the person the path and let them read it before running it.
6. Re-run `bin/macstate audit` and report what did and did not converge.
   For `apply`, exit 0 means everything reachable converged, 1 means work
   remains, 2 means a check could not run.

## Never

- Do not enable FileVault programmatically. Its recovery key is printed once.
- Do not change SIP or Gatekeeper. Report them and move on.
- Do not edit `settings/*.tsv` to make an audit pass. A failing row is either
  real drift or a manifest bug; determine which and say so.
- Do not add a row because it is a popular "macOS tweak". Every row needs a
  named reason in its `why` column.
- Do not hand-edit the generated block in `README.md`. Change `settings/`, then
  run `bin/sync-readme`. Verify with `bin/sync-readme && git diff --exit-code
  README.md`.

## Reporting

Classify each conclusion as MATCHES DESIRED STATE, DRIFT, ACCEPTED RISK (a
profile deliberately overrides it), OBSERVED ANOMALY, or UNKNOWN / INACCESSIBLE.

Distinguish OBSERVED FACT (measured on this machine) from SUPPORTED INFERENCE
and HYPOTHESIS. Do not invent recovered bytes, boot durations, thermal state, or
battery figures.

Redact `$HOME`, hostnames, serial numbers, and private network names from
anything you quote back.

## macOS facts that prevent bad advice

- Low free RAM is not a problem when memory pressure is healthy.
- Compression and accumulated swap can reflect earlier workload, not a fault.
- Deleting caches sacrifices cached work; it is not a speedup by itself.
- Time Machine local snapshots are system-managed, not cleanup candidates.
- Electron apps, helper processes, Rosetta, and VMs need measured impact before
  criticism.
- Never recommend RAM cleaners or one-click optimizers, and never disable
  Spotlight, swap, SIP, or Gatekeeper for performance.
