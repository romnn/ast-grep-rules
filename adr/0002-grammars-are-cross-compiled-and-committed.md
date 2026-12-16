# 2. Grammars are cross-compiled with a pinned zig and committed, and CI proves they match

**Status:** superseded by [ADR 3](0003-grammars-are-built-from-pinned-crates.md) · **Date:** 2026-12-16

## Context

Rules for protobuf and Dockerfile need a tree-sitter grammar, which ast-grep loads as a native
library for the platform it runs on.
Each consuming repository used to vendor the grammar sources and compile them with the host's C
compiler before linting, so every repository carried the sources and a build step, and a machine
without a C compiler could not lint.

A grammar changes rarely, and the consumers run on Linux and macOS, on x64 and arm64, and in CI on
Linux.

## Decision

`grammars/<lang>/` holds the upstream tree-sitter sources at a recorded commit, with their license.
`task grammars` cross-compiles each one with zig into `packs/<lang>/grammar/`, one library per
target ast-grep runs on: Linux and macOS on x64 and arm64, and Windows on x64.
The libraries, and a copy of the grammar's license, are committed and ship in the pack like its rules.

zig is pinned to an exact version, Linux libraries link against glibc 2.17, macOS libraries target
the oldest release ast-grep runs on and get a fixed install name, and no build path ends up in a
library.
CI and every release rebuild the grammars on Linux and fail unless the result matches the committed
libraries byte for byte, so a published library cannot drift from the source it claims to come from.
CI also runs the tests on a runner of each target, so every library is loaded on its own platform,
and a release publishes only after all of CI passes.

## Consequences

- A consumer needs no C compiler, and its lint tasks need no build step.
- Each consumer registers the grammar in its `sgconfig.yaml` and passes `--custom-languages allow`
  in its tasks, because ast-grep skips native grammars unless told to load them.
  Plain scans and the editor fail until `--custom-languages trust` is run once per checkout, which
  ast-grep accepts only in an interactive terminal.
- Bumping zig changes the bytes, so it is a deliberate change with its own `task grammars`.
- A platform outside the target list, such as Linux on musl or Windows on arm64, cannot load the
  grammars.

## References

- [`taskfile.yaml`](../taskfile.yaml): `grammars`, `grammars:check`.
- [`sgconfig.yaml`](../sgconfig.yaml): how this repository registers the grammars for its tests.
