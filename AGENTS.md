# ast-grep-rules

Shared ast-grep rule packs. Repositories install a release with mise, which copies the packs they
name, or add this repository as a git submodule. Read [`adr/`](adr) before changing how a release is built or installed, or how the grammars
are built, and write a superseding ADR when a change alters a recorded decision.

## Layout

- `packs/<pack>/<id>.yml`: one rule per file, named by its `id`. A pack is a top-level directory
  of `packs/`; the `install` script accepts any of them.
- `grammars/Cargo.toml`: the tree-sitter grammar crates, pinned in `grammars/Cargo.lock`, and
  `grammars/<lang>/LICENSE` each grammar's license. `packs/<lang>/grammar/` holds the libraries
  `task grammars` builds from them; never edit those by hand. `task upgrade` moves the crates
  within the cooldown and rebuilds the libraries.
- `tests/<id>.yml`: the rule's `valid` and `invalid` cases, and `tests/__snapshots__/` their
  recorded findings.
- `install`: the script a consumer's mise `postinstall` hook runs from the release archive.

## Tasks

| Task                  | Purpose                                                             |
| --------------------- | ------------------------------------------------------------------- |
| `task test`           | run every rule's cases and snapshots                                |
| `task test:update`    | rewrite the snapshots after a deliberate change                     |
| `task test:install`   | build the archive and install every pack into a scratch project     |
| `task dist`           | build `dist/ast-grep-rules.tar.gz`, the release asset               |
| `task grammars`       | build every grammar crate into its pack, for every target           |
| `task grammars:check` | rebuild the grammars and fail unless they match the committed bytes |
| `task upgrade`        | upgrade the grammar crates within the cooldown and rebuild them     |
| `task cooldown:check` | fail if a locked crate is younger than the cooldown                 |

## Rules

- Every rule has a test file with at least one `valid` and one `invalid` case.
- A rule is generic: no paths, crates or types of one repository, in its `files`, `ignores`,
  `message` or `note`.
- The `note` says how to fix a finding, and how to suppress one where the rule allows it.

## Releases

Consumers lint with whatever a release contains, so the version follows what their CI sees:

- **Patch:** a rule reports less, its message or note changes, or a test changes.
- **Minor:** a new rule, a rule that reports more, a renamed `id` or pack, or a changed `install`
  argument. Any of these can fail a consumer's lint.

A pull request that changes what consumers see adds one bullet under `## Unreleased` in
`CHANGELOG.md`, leading with `**Breaking:**` for a minor change.
Pushing a `vX.Y.Z` tag runs the release workflow, which tests, builds and publishes the archive.
