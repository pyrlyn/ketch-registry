---
title: Usage
tags:
  - ketch-registry
  - guide
---

# Usage

How to use the registry and how to contribute an entry. The repository has nothing to build.

## Tools

From [toolchain.md](../toolchain.md):

| Program | Why |
| --- | --- |
| git | Version control. |
| [ketch](https://github.com/pyrlyn/ketch) | Installs and validates a manifest before it is contributed. |

## Using the registry

It is the default registry, so no configuration is needed. `ketch update` fetches it, and
`ketch install <name>` installs the package whose folder is `<name>`.

To use a different registry:

```bash
export KETCH_REGISTRY=someone/their-registry
```

Only `owner/repo` is accepted.

## Adding a package

Send a pull request that adds `<name>/ketch.toml`:

```toml
#:schema https://raw.githubusercontent.com/pyrlyn/ketch/main/ketch-core/fixtures/rust/manifest.schema.json
source      = "github:BurntSushi/ripgrep"
description = "Recursively search directories for a regex pattern"
homepage    = "https://github.com/BurntSushi/ripgrep"
bin         = [{ name = "rg" }]
provides    = ["rg"]
```

- `source` is the only required key.
- `name` may be given, but it must equal the folder name.
- The `#:schema` comment on the first line lets an editor complete and check the keys. It is on every
  entry.
- An entry with an `[asset]` table carries the common `exclude` list; see [[Packages#Common exclude list]].
- The folder must sit at the top level of the repository.

[[Packages]] shows what the existing entries set and why.

## Trying an entry

Put the same file at `~/.ketch/manifests/<name>.toml` and install it:

```bash
ketch install <name> --verbose
```

A local manifest takes precedence over the registry, so a file that works there can be
contributed unchanged.

## Validating the tree

The repository has no CI workflow and no checker of its own. ketch validates a registry tree
from its root:

```bash
ketch registry validate .
```

The command and the rules it applies are described in
[REGISTRY.md](https://github.com/pyrlyn/ketch/blob/main/ketch-core/fixtures/rust/REGISTRY.md)
in the ketch repository.

## Other files at the root

| File | Role |
| --- | --- |
| `.coderabbit.yaml` | The organization's CodeRabbit review configuration, synced into this repository. |
| `renovate.json` | Extends the organization's shared Renovate preset. |
| `.editorconfig` | Editor settings shared by pyrlyn repositories. |
| `.github/FUNDING.yml` | Funding links. |
