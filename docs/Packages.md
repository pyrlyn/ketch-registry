---
title: Packages
tags:
  - ketch-registry
  - reference
---

# Packages

One section per package folder. Each folder holds a single `ketch.toml`; the values below are
read from those files. `source` is the only required key. See [[Usage#Adding a package]] for how
an entry is written.

## Index

| Folder | `source` | Description |
| --- | --- | --- |
| [cox](../cox/ketch.toml) | `github:pyrlyn/cox` | Modular terminal coding agent |
| [ketch](../ketch/ketch.toml) | `github:pyrlyn/ketch` | Catch releases straight from GitHub |
| [mailune](../mailune/ketch.toml) | `github:pyrlyn/mailune` | Local-first mail client |
| [ripgrep](../ripgrep/ketch.toml) | `github:BurntSushi/ripgrep` | Recursively search directories for a regex pattern |
| [rtok](../rtok/ketch.toml) | `github:pyrlyn/rtok` | Reduce the context AI coding agents must carry |
| [runa](../runa/ketch.toml) | `github:pyrlyn/runa` | Run AI models locally (GGUF via llama.cpp) or through the OpenAI and Anthropic APIs |
| [swarfr](../swarfr/ketch.toml) | `github:listepo/swarfr` | Shrink Cargo target directories without slowing builds |
| [zbmk](../zbmk/ketch.toml) | `github:pyrlyn/zbmk` | Benchmark framework for any CLI |

## Keys the entries use

| Key | Used by | Meaning in these files |
| --- | --- | --- |
| `source` | all | Where the releases come from, as `github:owner/repo`. |
| `name` | all except `ripgrep` | The package name. It must equal the folder name. |
| `description`, `homepage` | all | Shown text and project URL. |
| `bin` | `ripgrep`, `rtok`, `runa`, `zbmk` | Which executable in the payload is linked, and under which name. |
| `provides` | `ripgrep`, `swarfr` | Extra names that resolve to the package. |
| `kind` | `mailune` | Set to `"app"` for an application bundle. |
| `extra_paths` | `ripgrep` | Completions and man pages to link beside the binary. |
| `[asset]` `include` / `exclude` | `cox`, `mailune`, `rtok`, `runa`, `swarfr`, `zbmk` | Globs that select or rule out release assets. |
| `[asset.target]` | `mailune` | An asset glob for one named target. |

The full schema is
[MANIFESTS.md](https://github.com/pyrlyn/ketch/blob/main/ketch-core/fixtures/rust/MANIFESTS.md)
in the ketch repository.

Every manifest starts with a `#:schema` comment that points an editor at ketch's JSON Schema.

## Common exclude list

Every entry with an `[asset]` table excludes the same files, so a file that is not an archive is never
picked as the payload:

| Glob | What it is |
| --- | --- |
| `*-installer.*` | Shell and PowerShell installers |
| `*-update*` | Self-updaters |
| `*.rb` | Homebrew formulas |
| `*.json` | Release metadata such as `dist-manifest.json` |
| `*.sha256` | The checksum of one asset |
| `SHA256SUMS`, `sha256.sum` | The checksums of all assets. cargo-dist writes `sha256.sum`; the other release workflows write `SHA256SUMS`. |
| `source.tar.gz` | The source archive |

`runa` and `mailune` put their own globs before the list.

## cox

- Selects the `*-apple-darwin.tar.xz` and `*-linux-gnu.tar.xz` archives.
- cox has no published release yet, so the globs have not been checked against one.

## ketch

- Sets only `name`, `source`, `description` and `homepage`; everything else is inferred.

## mailune

- `kind = "app"`. The payload is the `Mailune.app` bundle inside the DMG, which the release
  attaches as `Mailune-<version>.dmg` with no architecture in its name.
- macOS arm64 only: the include glob is `*.dmg`, `[asset.target]` maps `macos-aarch64` to the
  same glob, and `*x86_64*` and `*intel*` are excluded besides the common list.

## ripgrep

- Links the binary `rg` and provides the name `rg`.
- Links the bash, zsh, fish and PowerShell completions and the man page `rg.1`.
- The only entry without a `name` key and without asset globs. The
  README example is this entry without the completions.

## rtok

- `bin` uses the path glob `rtok*` and the name `rtok`, so only the CLI is linked. The manifest
  comment gives the reason: the release archive also ships a `plugins/` folder whose scripts would
  otherwise be discovered as binaries on Windows.
- Selects `*-macosArm64.tar.gz`, `*-linuxX64.tar.gz` and `*-mingwX64.tar.gz`, the Windows x64
  archive. Windows on arm64 finds no asset, because ketch does not use an x64 build there.

## runa

- `bin` uses the path glob `runa*` and the name `runa`, which matches `runa` and `runa.exe`.
- Selects the portable CPU archives: `*-apple-darwin.tar.xz`, `*-linux-gnu.tar.xz` and
  `*-pc-windows-msvc.zip`.
- Excludes the GPU variants (`*-metal.tar.xz`, `*-vulkan.tar.xz`, `*-cuda.tar.xz`) besides the
  common list.

> [!warning]
> [plan.md](../plan.md) task T2 records that these globs have not been checked against a published
> release.

## swarfr

- The source is `github:listepo/swarfr`, outside the pyrlyn organization.
- Provides the name `dunnage`, the project's name before v0.1.0.
- Selects `*-apple-darwin.tar.xz`, `*-linux-gnu.tar.xz` and `*-pc-windows-msvc.zip`.

> [!note]
> The entry has no `bin` key and needs none: from v0.1.1 on, the archives hold one executable, named
> `swarfr`. The v0.1.0 archives hold `dunnage`, so `ketch install swarfr@0.1.0` links that name.

## zbmk

- `bin` uses the path glob `zbmk*` and the name `zbmk`, which matches `zbmk` and `zbmk.exe`.
- Selects `*-macos-aarch64.tar.gz`, `*-linux-x86_64.tar.gz` and `*-windows-x86_64.zip`.
