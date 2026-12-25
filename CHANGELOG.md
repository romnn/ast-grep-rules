# Changelog

## Unreleased

- **Breaking: several `rust` rules report only what their advice fits.**
  `no-thread-sleep-in-async` now sees `pub async fn` and async closures, and leaves a sleep in a
  plain closure such as one for `spawn_blocking` alone.
  `prefer-cfg-select` reports only two gates on neighboring items, and none on fields, variants or
  parameters.
  The `indoc!` rules skip strings `indoc!` cannot write: `\r\n` line ends, indentation that all
  lines share, the literal of an attribute such as `#[error("..")]`, and `concat!` with `env!`.
  The `no-eyre-*` rules skip everything in a `loop` or `while`, where a `bail!` or `ensure!` is
  mostly the timeout of polling, and an `if let` with a further condition.

## v0.1.0

- **The `rust`, `typescript` and `solid` packs,** collected from the repositories that used to keep
  their own copies.
- **The `proto` and `dockerfile` packs,** with their tree-sitter grammars prebuilt for every
  platform ast-grep publishes a release build for.
