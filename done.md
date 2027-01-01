# ketch-registry — completed tasks

### T1. swarfr installs the wrong command name

The v0.1.0 archives hold an executable named `dunnage`. The v0.1.1 release has the new name: its archives are `swarfr-<target>` and hold one executable, `swarfr`. `ketch install swarfr` takes the latest release and links `~/.ketch/bin/swarfr`, so the manifest needs no `bin` entry. A pinned `swarfr@0.1.0` still links `dunnage`, the only command that release has.

### T8. Add the required project files

The project was missing `AGENTS.md`, `done.md`, `roadmap.md`, `ideas.md`, and `toolchain.md`. Done means: all files exist, with the real toolchain (ketch itself, git) in `toolchain.md`.

Those files are in the repo root. `toolchain.md` lists git and ketch. The repo is `ketch.toml` manifests only, with no schema or checker, so no test was added.

### T3. Name the current path of the built-in manifest

`ketch/ketch.toml` named `src/builtin.toml`, which no longer exists. The built-in entry is now part of `BUILTIN_TOML` in ketch's `ketch-core/src/commonMain/kotlin/ketch/core/manifest/Registry.kt`, and the manifest says so.

### T4. Restore the `#:schema` directive on all manifests

All eight manifests start with the directive. The address is the raw file `ketch-core/fixtures/rust/manifest.schema.json` on ketch's `main`; the older `docs/manifest.schema.json` answers 404. If ketch publishes the schema at a fixed address later, the line changes in every manifest.

### T5. Fix wrong excludes and standardize the exclude block

Every `[asset]` table has the same list. It names both checksum files upstreams publish: `sha256.sum` (cargo-dist: swarfr) and `SHA256SUMS` (rtok, zbmk). runa and mailune put their own globs before it. The comments that claimed other excludes are gone.

### T6. Ship ripgrep completions and man page

The manifest links the bash, zsh, fish and PowerShell completions and `doc/rg.1`. The paths are the same in the 15.2.0 and 16.0.0 archives. The nushell completion that 16.0.0 added is left out, because ketch has no nushell completions.
