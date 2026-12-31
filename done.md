# pkgmgr-registry — completed tasks

### T1. swarfr installs the wrong command name

The v0.1.0 archives hold an executable named `dunnage`. The v0.1.1 release has the new name: its archives are `swarfr-<target>` and hold one executable, `swarfr`. `ketch install swarfr` takes the latest release and links `~/.ketch/bin/swarfr`, so the manifest needs no `bin` entry. A pinned `swarfr@0.1.0` still links `dunnage`, the only command that release has.

### T8. Add the required project files

The project was missing `AGENTS.md`, `done.md`, `roadmap.md`, `ideas.md`, and `toolchain.md`. Done means: all files exist, with the real toolchain (the package manager itself, git) in `toolchain.md`.

Those files are in the repo root. `toolchain.md` lists git and the package manager. The repo is `the package manager.toml` manifests only, with no schema or checker, so no test was added.
