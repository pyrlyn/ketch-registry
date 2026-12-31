---
title: Remaining work
tags:
  - ketch-registry
  - reference
---

# Remaining work

As of 2026-12-31 the registry holds eight packages (see [[Packages]]) and has no checks of its own;
entries are validated with ketch. All seven tasks in [plan.md](../plan.md) are still open, and two
findings from reviews are not tasks yet.

## P1: blocks the next release or keeps main red

- [ ] **Install swarfr under its own name (T1).** The published v0.1.0 archive ships an executable
  named `dunnage`, and the manifest has no `bin` entry, so `swarfr` never reaches `PATH`. Done when
  the manifest maps the executable to `swarfr`, or a release with the new name exists; an install on
  a clean machine puts `swarfr` on `PATH`. Source: [plan.md, T1](../plan.md),
  [swarfr/ketch.toml](../swarfr/ketch.toml).

## P2: planned scope

- [ ] **Offer rtok on Windows.** rtok v0.21.0 publishes a Windows archive
  (`rtok-v0.21.0-mingwX64.tar.gz`), but the manifest includes only the macOS and Linux ones. Done
  when `*-mingwX64.tar.gz` is in the include list; the comment that no Windows asset exists is gone;
  `ketch info rtok --assets` picks the archive on Windows. Depends on: a ketch release that maps
  `mingwX64` to Windows. Source: [rtok/ketch.toml](../rtok/ketch.toml),
  [rtok v0.21.0](https://github.com/pyrlyn/rtok/releases/tag/v0.21.0).
- [ ] **Verify the runa entry (T2).** Its asset patterns have never met a real release. Done when
  `ketch info runa --assets` picks the right archive of the first runa release, or the entry is
  marked provisional. Depends on: the first runa release. Source: [plan.md, T2](../plan.md).
- [ ] **Decide on the mailune entry.** It cannot install for people without access to the source
  repository. Done when the release is readable for everyone, or the entry is removed or marked.
  Depends on: a decision of the maintainers. Source: [[2026-12-27-review-notes|review notes]].

## P3: polish

- [ ] **Clean up the manifests (T3, T4, T5, T6).** Small corrections that the open tasks list one by
  one. Done when `ketch/ketch.toml` names the current path of the built-in manifest; every manifest
  starts with a `#:schema` line that resolves; one exclude block is used everywhere, with checksum
  names that match what is published; ripgrep installs its completions and man page. Depends on: a
  published schema address in ketch for the `#:schema` line. Source:
  [plan.md, T3 to T6](../plan.md).
- [ ] **Restore the real names in the texts.** An earlier rename replaced tool names with
  descriptions ("the package manager", "the token CLI", `~/.pkgmgr`), so commands in comments and
  docs cannot be copied. Done when AGENTS.md, the task files, toolchain.md and the manifest comments
  name ketch, cox and rtok; the package table in AGENTS.md lists mailune and zbmk. Source:
  [[2026-12-27-review-notes|review notes]], [AGENTS.md](../AGENTS.md).
- [ ] **Pin a trust policy per package (T7).** Installs check checksums only, not who published the
  release. Done when the upstream release workflows publish attestations; each manifest pins its
  `[trust]` policy. Depends on: signature support in ketch (its task T14) and signed upstream
  releases. Source: [plan.md, T7](../plan.md).

## In progress

No open pull requests.
