---
description: Code organization, module boundaries, and file structure for bandcamp-dl
trigger: glob
globs: src/**, extension/**, extension-tests/**, *.sh
paths:
  - "src/**"
  - "extension/**"
  - "extension-tests/**"
  - "*.sh"
alwaysApply: false
---

# Code organization

These rules apply to first-party Rust and JavaScript sources and shell scripts in bandcamp-dl.

## Project and module boundaries

- `src/lib.rs` holds the concurrent download and zip extraction workflow shared by both binaries,
  `src/browser.rs` the temporary authenticated link import from the paired Firefox extension,
  and `src/utils.rs` the path, file name, and image cleanup helpers.
- `src/main.rs` is the `bcdl` binary and `src/bin/unzip.rs` is `bczip`.
  Keep them focused on arguments, output, and calling the library.
  Reusable helpers belong in the library, never inside a binary.
- `extension/` holds the Firefox extension (`manifest.json`, background, content, extraction, and options scripts),
  and `extension-tests/` its Bun tests and fixtures.

## Rust declaration order and modules

Keep `use` imports at the top of each file or module, never inside functions.
Place platform- or config-gated imports at file scope behind the same `#[cfg]` gate as the code that uses them.
Order items within a Rust file or module as follows:

1. Module-level constants and statics.
2. Structs (public before private).
3. Enums (public before private).
4. Trait implementations and inherent `impl` blocks, in the order their types are defined.
5. Public functions.
6. Private functions.
7. The `#[cfg(test)]` module.

Within an `impl` block, put constructors and factories first
(`new`, `default`, `from_*`, and builder-style `with_*` methods that return `Self`).
Order the remaining methods by visibility first, then by receiver:

1. Public instance methods.
2. Public associated functions (no `self` receiver).
3. Private instance methods.
4. Private associated functions.

Declaration sorting is subordinate to correctness and lifetime or initialization dependencies.

- Keep visibility as narrow as possible.
  A helper that only crosses into a sibling module of the same parent is `pub(super)`, not `pub`.
- Prefer small structs with descriptive named fields over tuples in struct fields, return types,
  parameters, and collections, unless the tuple is genuinely trivial or immediately obvious
  (such as a `(start, end)` range or a standard `(key, value)` pair).
- Use named constants instead of repeated or unexplained magic literals.
- Avoid shadowing variables in a way that hides meaning. Rename instead of suppressing the warning.

## Errors and lints

- Use `anyhow` with `Result<T>` and add context to errors.
- Do not use `unwrap` in non-test code. `unwrap_used` is denied, and `clippy.toml` allows it in tests.
- Keep the code clean under clippy `pedantic` and `nursery`. `unsafe_code` is forbidden.
- Give every `#[allow]` or `#[expect]` a `reason = "..."` and prefer `#[expect]` for intentional exceptions.
- Use `clap` derive macros, and give new CLI options both a short and a long form when a short letter is free.

## Firefox extension

- Plain JavaScript in strict mode, loaded directly by `extension/manifest.json` without a bundler.
- Tests are `bun test` suites in `extension-tests/*.test.cjs` with HTML fixtures in `extension-tests/fixtures/`.
- `web-ext lint` must pass with warnings as errors.
- Keep the extension version equal to the Cargo package version.

## Tests

- Keep unit tests next to the code they exercise.
- Never nest modules inside test modules.
  Every test module is a separate root-level `#[cfg(test)]` module, and none is wrapped in a parent `mod tests`.
- When several files share test helpers, put them in a `#[cfg(test)]` gated module such as `test_helpers.rs`
  declared from the parent module.

## File size and cohesion

- Keep substantial reusable types in cohesive files within their owning domain.
  Small related helper types and enums may remain together without mechanically demanding one type per file.
- Around 1000 lines of non-test code is a signal to inspect whether a file mixes separate concerns,
  not a hard limit or permission for arbitrary splits or tiny single-helper files.
  When splitting, split along the concerns the file has grown into, and give each new file its own module docs.
- Avoid very small files. Fold tiny helpers into the closest topic file in the same domain.

## Shell scripts

- Keep scripts in separate files rather than embedding them in configuration files,
  so they can be syntax-highlighted, formatted with `shfmt`, and linted with `shellcheck -x`.
- Source `common.sh` for shared platform detection, logging helpers, and repository paths.
  Use `BASH_PLATFORM` (`mac`, `windows`, or `linux`) from `common.sh` for platform checks
  unless there is a clear reason for something else.
- Never define a `main` function in a shell script.
  Handle command-line arguments only in a dedicated `parse_args` function called at the top level
  before running the script's work.
- Give every option defined by a shell script both a short and a long form, and list both in its help text.
  Use `-h` / `--help` for help and `-d` / `--dryrun` for dry runs.
- Always pass `--locked` to `cargo install`, including in setup instructions and error messages.
