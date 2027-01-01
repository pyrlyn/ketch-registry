# pkgmgr-registry

<https://github.com/pyrlyn>

Default package registry for the package manager: every top-level folder is a package with one `the package manager.toml` manifest (the coding agent, the package manager, ripgrep, the token CLI, runa, swarfr).

| # | Status | Priority | Complexity | Readiness | Agent |
| --- | --- | --- | --- | --- | --- |
| T1 | todo | P1 | 1 | 0% | |
| T2 | todo | P2 | 2 | 0% | |
| T7 | todo | P3 | 3 | 0% | |

### T1. swarfr installs the wrong command name

`swarfr/ketch.toml` has no `bin` entry, but the v0.1.0 release ships a single executable named `dunnage` (crate was renamed to swarfr only after the tag). The package manager does not rename it (`dunnage` carries no build metadata), so `cargo install --git https://github.com/pyrlyn/swarfr` links `~/.pkgmgr/bin/dunnage` and `swarfr` never reaches PATH. Done means: either the manifest pins an explicit `bin` entry covering the rename transition, or the first `swarfr`-named release is cut and verified with `the package manager info swarfr`.

### T2. runa entry points at a repo with zero releases

`runa/ketch.toml` include/exclude globs (GPU variants, `*-installer.*`, `*.rb`) have never run against a real release — `pyrlyn/runa` has no published releases, only the v0.1.0 tag — and the CI that asserted them was removed in #8. Done means: runa's first release is published and the globs verified with `the package manager info runa --assets`, or the entry is marked provisional.

### T7. Sign releases and pin `[trust]` per manifest

No manifest pins a `[trust]` policy and no upstream release publishes signatures: an install verifies checksums only, not who published the release. The planned policy per package is in [docs/Packages.md](docs/Packages.md#trust-policies). In this order:

1. Each upstream release workflow signs its checksum list and attaches the signature to the release.
2. ketch verifies signatures (its task T14) and a release with that is out. Until then a pinned policy makes ketch refuse the install.
3. Each manifest gets its `[trust]` table, one package at a time, after an install of its newest release has verified.

Done means: step 3 is complete for every package whose upstream publishes signatures.
