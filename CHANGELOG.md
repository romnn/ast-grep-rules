# Changelog

## Unreleased

- **`no-explicit-drop` is gone.**
  Whether a `drop` is an operation, such as closing a channel or releasing a lock, or a scope in
  disguise depends on the value, which syntax does not show.
  Delete its `ast-grep-ignore` comments, and others that this release makes unnecessary: `ast-grep scan`
  hints at unused ones and fails on them with `--error`.
- **Breaking: several `rust` rules report only what their advice fits.**
  `no-thread-sleep-in-async` now sees `pub async fn` and async closures, and leaves a sleep in a
  plain closure such as one for `spawn_blocking` alone.
  `prefer-cfg-select` reports only two gates on neighboring items, and none on fields, variants or
  parameters.
  The `indoc!` rules skip strings `indoc!` cannot write: `\r\n` line ends, indentation that all
  lines share, the literal of an attribute such as `#[error("..")]`, and `concat!` with `env!`.
  The `no-eyre-*` rules skip everything in a `loop` or `while`, where a `bail!` or `ensure!` is
  mostly the timeout of polling, and an `if let` with a further condition.
- **Breaking: all `rust` rules agree on what test code is.**
  `no-plain-credential-header` and `no-dbg-macro` exempt the paths and the `#[cfg(all(test, ..))]`
  modules that the `no-eyre-*` rules treat as tests, and no longer a function with a `test` anywhere
  in an attribute, such as `#[cfg(feature = "testnet")]` or `#[cfg(any(test, feature = "testing"))]`.
  All of them recognize `test` at any place in `#[cfg(all(..))]`.
  Each `no-eyre-*-in-test-modules` rule skips the files its `-test-files` half covers, so nothing is
  reported twice.
- **Breaking: more rules see the form that rustfmt or an import gives the code they describe.**
  `error-message-lowercase` reads the block of a `wrap_err_with(|| { .. })` closure,
  `prefer-structural-googletest-assertions` a chain broken over several lines,
  `no-diesel-sql-query` an imported `sql_query`, and `no-plain-credential-header` a borrowed string.
- **Breaking: the `solid` rules about `onSettled` cover custom primitives named `createX`,** like
  components and `useX` hooks.

## v0.1.0

- **The `rust`, `typescript` and `solid` packs,** collected from the repositories that used to keep
  their own copies.
- **The `proto` and `dockerfile` packs,** with their tree-sitter grammars prebuilt for every
  platform ast-grep publishes a release build for.
