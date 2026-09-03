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
7. Run `bin/macstate audit --tier packages` only when asked about disk use or
   unused software. It is not in the default audit because it shells out to
   Homebrew and costs seconds. It never removes anything; every row is a report.
   To turn a drifting count into names, run that row's `check` from
   `settings/commands.tsv` without its final `| wc -l`.

## Never

- Do not enable FileVault programmatically. Its recovery key is printed once.
- Do not change SIP or Gatekeeper. Report them and move on.
- Do not edit `settings/*.tsv` to make an audit pass. A failing row is either
  real drift or a manifest bug; determine which and say so.
- Do not add a row because it is a popular "macOS tweak". Every row needs a
  named reason in its `why` column.
- Do not uninstall a package because `brew-unused` counted it. Present the names
  and let the person choose. A count is evidence, not a verdict.
- Do not delete a removed tool's configuration directory without naming what is
  in it first. These hold live OAuth tokens and API keys; `~/.config` residue
  from an uninstalled CLI is the usual case. Deleting the local copy does not
  revoke the credential upstream, so say that rather than implying it does.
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

## Reading the `packages` tier

- Homebrew records no usage data. `brew-unused` infers it from access time on a
  keg's binaries versus its `INSTALL_RECEIPT.json`, which is why every row there
  is report-only.
- The inference is one-sided. Anything that reads a file bumps atime, so
  Spotlight, a backup, or a package manager walking its own tree can make an
  untouched package look used. Treat "unused" as reliable and "used" as weak.
- A same-date cluster across unrelated packages is that sweep, not use. Check
  how many files in the package share the date: execution touches an entry point
  and its imports, a sweep touches most of the tree.
- A package that is loaded rather than run reads as unused however long you
  wait. PAM modules, editor-invoked language servers, and libraries kept for one
  linked consumer are all this. `pam-reattach` is the example in this repo: the
  security tier depends on its `.so`, and its unrelated binary is never executed.
- The 90-day floor exists so a package installed last week is not called unused.
  Below it the signal says nothing.
- Reclaimable is not the same as unused. Caches and superseded kegs re-download;
  removing them frees bytes and loses nothing, which is why `brew-reclaimable`
  is separate from `brew-unused`.
