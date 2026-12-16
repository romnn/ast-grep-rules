# 1. Consumers commit the packs they copy, so the rules always match `mise.lock`

**Status:** accepted · **Date:** 2026-12-16

## Context

Several repositories share these rules, and each must lint with the version its `mise.lock` pins.
ast-grep reads rules only from directories that `sgconfig.yaml` names relative to itself: it expands
neither environment variables nor `~`, and it has no way to include another configuration.
mise installs every tool into its own data directory.
`mise install-into` copies one version to a given path, but nothing keeps that copy in step with the lock.
So something has to bring the rules from mise's install directory into the repository.

The alternatives each fail on the same point, keeping the rules in step with `mise.lock`:

- **A git submodule** pins a commit, but every clone, worktree and CI checkout must initialize it.
- **An npm package in `node_modules`** puts a `package.json`, a lockfile and Node into Rust
  repositories only to ship YAML.
- **A gitignored symlink set by a `postinstall` hook** goes stale.
  mise fires the hook when it installs, and auto-install installs only a missing version.
  After a pull that moves `mise.lock` to a version already installed on the machine, for instance by
  another checkout, nothing runs and the link keeps the old rules, while CI lints with the new ones.
- **Relinking from `[env]`,** which mise evaluates on every shim call, follows the lock, but it
  needs a guard against `mise where` re-evaluating the same `[env]`, and it runs several times per
  command in every shell and shim.
- **Resolving the locked install when lint starts,** with a task that links the install directory
  or writes a temporary config before each scan, keeps the gate exact.
  But only that task sees the shared rules: a plain `ast-grep scan`, the editor's language server
  and an agent's ad-hoc scan read a stale link or none at all, and every lint task gains a step.

## Decision

A consuming repository declares `github:romnn/ast-grep-rules` in `mise.toml` with a `postinstall`
hook that runs on every install (`when = "always"`).
The hook runs the archive's `install` script, which replaces `.ast-grep/shared` with the named packs.
The repository commits `.ast-grep/shared`.

`mise upgrade` runs the hook with the new version, so `mise.lock` and the copy change in one diff.
A pull, a checkout or a rebase moves both together, so the rules ast-grep reads are the locked ones
without running anything.
CI installs the locked release by name, which rewrites the copy, and fails when the working tree
then differs from the commit, ignored and untracked files included.

A repository copies only the packs it names, not the whole archive.

## Consequences

- Each repository carries the YAML of its packs, and a rules release is a commit in each repository.
  The diff of that commit shows which rules changed.
- A hand edit to the copy is overwritten by the next install, and CI rejects it first.
- A repository switches a shared rule off with `ast-grep scan --off=<id>` in its lint task, which
  the editor's language server does not see.
- Changing the pack list in `mise.toml` takes effect at the next `mise install`; until then, CI
  rejects the stale copy.
- The check runs only where CI runs it; a repository without it can commit a stale copy.

## References

- [`install`](../install), the script the hook runs.
- [`taskfile.yaml`](../taskfile.yaml): `dist` builds the archive, `test:install` installs it.
