# AGENTS.md

If an AGENTS.md or CLAUDE.md exists higher in the tree, follow it too; on conflict, ask the creator.

## What this repo is

The default package registry for the package manager. Every top-level folder that contains `the package manager.toml` is one package. The folder name is the package name. There is no index file. This checkout's `origin` is `git@github.com:pyrlyn/pkgmgr-registry.git`.

| Folder | `source` |
| --- | --- |
| the coding agent | `github:pyrlyn/cox` |
| the package manager | `github:pyrlyn/ketch` |
| `ripgrep` | `github:BurntSushi/ripgrep` |
| the token CLI | `github:pyrlyn/rtok` |
| `runa` | `github:pyrlyn/runa` |
| `swarfr` | `github:listepo/swarfr` |

`source` is the only required field. The schema and validation rules are not in this repo. The README points at `docs/MANIFESTS.md` and `docs/REGISTRY.md` in `https://github.com/pyrlyn

A local check before a pull request, from the README:

```bash
The package manager install <name> --verbose
```

with the same file at `~/.pkgmgr/manifests/<name>.toml`. Local manifests win over this registry.

## Tests

This repo is data. There is no checker script, schema file, or test runner here. Do not add a test framework for the TOML files. Validate with the package manager, which lives in its own repository.

## Documentation

Docs and specs are kept in Obsidian format. The repository root is the vault (`.obsidian/`);
notes live in `docs/` and start from `docs/Home.md`.

- Every note starts with YAML frontmatter: `title` and `tags` (the repository name plus the note
  type: `moc`, `overview`, `architecture`, `module`, `guide`, `reference`, `spec`, `research` or
  `adr`).
- Link notes with wiki-links (`[[Note]]`, `[[Note#Heading]]`, `[[Note|text]]`) and embed with
  `![[file]]`. Use Markdown links only for URLs and for source files and folders.
- Every new note is linked from `docs/Home.md` or from a note it links to. No orphan notes and no
  broken wiki-links.
- `README.md`, `AGENTS.md`, `CONTRIBUTING.md`, the changelog and the plan files stay plain GitHub
  Markdown.
- A change that alters behavior a note describes updates that note in the same pull request.
