---
title: Review notes (Dec 27)
tags:
  - ketch-registry
  - reference
---

# Review notes (Dec 27)

Third review pass over `main` at `df547a7`: every `*/ketch.toml`, `README.md`, `AGENTS.md` and the
plan files. All eight manifests parse as TOML. No bugs found in the manifests' fields. These notes are
not bugs.

## Names replaced by descriptions

Several files read as if a find-and-replace turned project names into descriptions: `ketch` became
"the package manager", `cox` "the coding agent", `rtok` "the token CLI", `~/.ketch` `~/.pkgmgr` and
`pyrlyn/ketch-registry` `pyrlyn/pkgmgr-registry`. The results are wrong instructions, not style:

- `AGENTS.md`: "Every top-level folder that contains `the package manager.toml`" (the file is
  `ketch.toml`); the origin is given as `pyrlyn/pkgmgr-registry`; the folder table lists folders
  "the coding agent", "the package manager" and "the token CLI" (they are `cox`, `ketch`, `rtok`) and
  misses `mailune` and `zbmk`; the local check is "The package manager install <name>" with
  `~/.pkgmgr/manifests/` (README: `ketch install <name>`, `~/.ketch/manifests/`).
- Comments in `cox/ketch.toml`, `ketch/ketch.toml`, `mailune/ketch.toml`, `rtok/ketch.toml`,
  `runa/ketch.toml` and `swarfr/ketch.toml`: commands such as `the package manager push` and
  `the package manager info`, the folder "`the coding agent/`", `~/.pkgmgr/bin`, `the token CLI.exe`.
- `plan.md` (title `# pkgmgr-registry`, task T3 "Re-push the stale the package manager manifest"),
  and the same wording in `todo.md`, `done.md`, `roadmap.md`, `toolchain.md`.

Suggest restoring the real names; the README and `zbmk/ketch.toml` still have them.

Fixed after the review (issue #37).

## Entries

- `mailune/ketch.toml`: `pyrlyn/mailune` is private (the Homebrew cask is disabled for that reason), so
  `ketch install mailune` cannot download a release for anyone without access. Either mark the entry
  as not yet installable, as the cask does, or hold it back until there is a public release.
