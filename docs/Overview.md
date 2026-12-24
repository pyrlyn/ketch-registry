---
title: Overview
tags:
  - ketch-registry
  - overview
---

# Overview

`ketch-registry` is the default package registry for
[ketch](https://github.com/pyrlyn/ketch). It holds data only: one TOML manifest per package and
the project files at the root. There is no code, no build and no index file.

## Layout

Every top-level folder that contains a `ketch.toml` is one package. The folder name is the
package name, which is what `ketch install <name>` matches. A folder without a `ketch.toml` is not
a package, so the root can also carry the README, the plan files, `docs/` and `.obsidian/`.

```
ketch-registry/
├── README.md          not a package: no ketch.toml
├── docs/              not a package: no ketch.toml
└── ripgrep/
    └── ketch.toml     the package "ripgrep"
```

[[Packages]] lists the folders that exist today.

## How ketch uses it

- ketch uses `pyrlyn/ketch-registry` as its default registry repository. The environment variable
  `KETCH_REGISTRY` points it at another one; only the `owner/repo` form is accepted.
- `ketch update` fetches the registry.
- A manifest at `~/.ketch/manifests/<name>.toml` takes precedence over the registry entry of the
  same name. That is how an entry is tried before it is contributed; see [[Usage]].
- Most projects need no entry, because ketch infers what it needs from `owner/repo`. An entry is
  added when inference gets something wrong: an unusually named release asset, a binary to link
  under a different name, an `.app` bundle, or a short alias.

The manifest schema and the validation rules are not kept in this repository. They are in the
ketch repository:
[MANIFESTS.md](https://github.com/pyrlyn/ketch/blob/main/ketch-core/fixtures/rust/MANIFESTS.md)
and
[REGISTRY.md](https://github.com/pyrlyn/ketch/blob/main/ketch-core/fixtures/rust/REGISTRY.md).

## Current state

- Eight packages are registered: `cox`, `ketch`, `mailune`, `ripgrep`, `rtok`, `runa`, `swarfr`
  and `zbmk`.
- The repository has no CI workflow, no schema file and no checker script. Entries are validated
  with ketch itself, before a pull request is opened.
- Known problems with individual entries are tracked as tasks in [plan.md](../plan.md), for
  example the command name the `swarfr` entry installs and the `runa` entry whose asset globs
  have not run against a published release.

## Related projects

| Project | Relation |
| --- | --- |
| [ketch](https://github.com/pyrlyn/ketch) | The package manager that reads this registry; also registered here as the package `ketch`. |
| `cox`, `mailune`, `rtok`, `runa`, `zbmk` | pyrlyn projects whose releases the entries of the same name install. |
| `swarfr`, `ripgrep` | Projects outside the organization that have an entry. |
