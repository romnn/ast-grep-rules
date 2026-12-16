# ast-grep-rules

Shared ast-grep rule packs. Repositories install a release with mise and commit the packs they
name. Read [`adr/`](adr) before changing how a release is built or installed, or how the grammars
are built, and write a superseding ADR when a change alters a recorded decision.

## Layout

- `packs/<pack>/<id>.yml`: one rule per file, named by its `id`. A pack is a top-level directory
  of `packs/`; the `install` script accepts any of them.
- `grammars/<lang>/`: vendored tree-sitter sources with their upstream license, and
  `packs/<lang>/grammar/` the libraries `task grammars` builds from them. Never edit either by
  hand: refresh a grammar's `src/` and `LICENSE` from its upstream commit, update that commit in
  the README, and run `task grammars`.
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
| `task grammars`       | cross-compile every grammar into its pack, for every target         |
| `task grammars:check` | rebuild the grammars and fail unless they match the committed bytes |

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
