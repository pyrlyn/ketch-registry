# pkgmgr-registry

<https://github.com/pyrlyn>

Default package registry for the package manager: every top-level folder is a package with one `the package manager.toml` manifest (the coding agent, the package manager, ripgrep, the token CLI, runa, swarfr).

| # | Status | Priority | Complexity | Readiness | Agent |
| --- | --- | --- | --- | --- | --- |
| T2 | todo | P2 | 2 | 0% | |
| T7 | todo | P3 | 3 | 0% | |

### T2. runa entry points at a repo with zero releases

`runa/ketch.toml` include/exclude globs (GPU variants, `*-installer.*`, `*.rb`) have never run against a real release — `pyrlyn/runa` has no published releases, only the v0.1.0 tag — and the CI that asserted them was removed in #8. Done means: runa's first release is published and the globs verified with `the package manager info runa --assets`, or the entry is marked provisional.

### T7. Sign releases and pin `[trust]` per manifest

No manifest pins a `[trust]` policy and no upstream release publishes signatures — installs verify checksums only, not publisher identity. Done means: upstream release workflows publish verifiable attestations (e.g. sigstore via GitHub Actions, which the package manager verifies offline) and each registry manifest pins its `[trust]` policy.
