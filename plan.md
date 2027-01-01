# ketch-registry

<https://github.com/pyrlyn>

Default package registry for ketch: every top-level folder is a package with one `ketch.toml` manifest (cox, ketch, mailune, ripgrep, rtok, runa, swarfr, zbmk).

| # | Status | Priority | Complexity | Readiness | Agent |
| --- | --- | --- | --- | --- | --- |
| T2 | todo | P2 | 2 | 0% | |
| T7 | todo | P3 | 3 | 0% | |

### T2. runa entry points at a repo with zero releases

`runa/ketch.toml` include/exclude globs (GPU variants, `*-installer.*`, `*.rb`) have never run against a real release — `pyrlyn/runa` has no published releases, only the v0.1.0 tag — and the CI that asserted them was removed in #8. Done means: runa's first release is published and the globs verified with `ketch info runa --assets`, or the entry is marked provisional.

### T7. Sign releases and pin `[trust]` per manifest

<<<<<<< HEAD
No manifest pins a `[trust]` policy and no upstream release publishes signatures: an install verifies checksums only, not who published the release. The planned policy per package is in [docs/Packages.md](docs/Packages.md#trust-policies). In this order:

1. Each upstream release workflow signs its checksum list and attaches the signature to the release.
2. ketch verifies signatures (its task T14) and a release with that is out. Until then a pinned policy makes ketch refuse the install.
3. Each manifest gets its `[trust]` table, one package at a time, after an install of its newest release has verified.

Done means: step 3 is complete for every package whose upstream publishes signatures.
=======
No manifest pins a `[trust]` policy and no upstream release publishes signatures — installs verify checksums only, not publisher identity. Done means: upstream release workflows publish verifiable attestations (e.g. sigstore via GitHub Actions, which ketch verifies offline) and each registry manifest pins its `[trust]` policy.
>>>>>>> refs/mg/base
