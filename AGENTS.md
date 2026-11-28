# Agent instructions

## Project Overview

bandcamp-dl is a Rust CLI for downloading Bandcamp purchases, or any JSON array of URLs.
It downloads files concurrently, unzips zip files into the download directory, and removes cover images.
The `bcdl` binary downloads, and the `bczip` binary only extracts zip files.
A Firefox extension in `extension/` supplies download links from a logged-in Bandcamp download tab
to `bcdl --browser` through a temporary, token-authenticated listener on `127.0.0.1`.
See `README.md` for usage, extension setup, and pairing.

## Layout

- `src/lib.rs`: concurrent downloads with `.part` files and retries, and zip extraction.
- `src/browser.rs`: pairing setup and the temporary link import from the extension.
- `src/utils.rs`: path, file name, and image cleanup helpers.
- `src/main.rs`: the `bcdl` binary. `src/bin/unzip.rs`: the `bczip` binary.
- `extension/`: the Firefox extension (plain JavaScript, no bundler).
- `extension-tests/`: `bun test` suites and HTML fixtures for the extension.
- `build.sh`, `install.sh`, `git-tag-version.sh`, and the shared `common.sh` shell helpers.
- `.github/workflows/rust.yml`: Rust build, clippy, and tests on Linux, macOS, and Windows,
  `cargo fmt --check`, `shellcheck`, and the extension build.

## Planning

When Plan Mode is active or when creating or adjusting an implementation plan,
read and follow `.agents/skills/plan-workflow/SKILL.md`.

## Build and Test Commands

After making Rust changes, always run:

```shell
cargo clippy --fix --allow-dirty --all-targets
cargo fmt
cargo clippy --all-targets -- -Dwarnings
cargo test
```

After making extension changes, run:

```shell
bun install --frozen-lockfile
bun run test
bun run --bun lint
```

Use the Bun version pinned by `packageManager` in `package.json`.
Check shell script changes with `shellcheck -x *.sh`.

Run the pre-commit hooks with `prek` for changed files.
They run the generic file checks, shfmt and ShellCheck for the shell scripts,
`web-ext lint` for the extension, `cargo fmt`, and `cargo clippy`:

```shell
prek run --files <paths>
```

```shell
# Build the release CLI into the repository root and package the unsigned extension
./build.sh
./build.sh --cli-only
./build.sh --web-only

# Set the extension version to the Cargo package version
./build.sh --sync-version

# Install the CLI and the signed extension (needs Mozilla AMO credentials, or use --dev)
./install.sh
```

## Code Style

- Rust 2024 with the default rustfmt settings.
- Clippy `pedantic` and `nursery` warn, `unwrap_used` and `enum_glob_use` are denied,
  and `unsafe_code` is forbidden.
  `clippy.toml` allows `unwrap` in tests.
- Use `anyhow` for errors, `clap` derive macros for arguments, and `colored` for terminal output.
- Keep reusable logic in the library and the binaries focused on arguments and output.
- Keep the extension version in `extension/manifest.json` equal to the Cargo package version.
- Never log pairing tokens or signed download URLs.
- Update the usage output in `README.md` when CLI options change.
- Use semantic line breaks in Markdown, comments, and doc comments.

## Agent Commands and Rules

Reusable command prompts live in [`.agents/commands/`](.agents/commands/)
and scoped rules live in [`.agents/rules/`](.agents/rules/).
`.claude/commands`, `.cursor/commands`, and `.opencode/commands` link to `.agents/commands/`.
`.agents/skills/<name>/SKILL.md` links to `.agents/commands/<name>.md` for agents that discover slash commands as skills.
`.claude/rules` links to `.agents/rules/`,
the `.mdc` files in `.cursor/rules/` link to its files because Cursor reads only `.mdc` rules there,
and `opencode.json` loads them as opencode instructions.
`CLAUDE.md` is a symlink to `AGENTS.md`.
Edit only the canonical files in `.agents/` and `AGENTS.md`.

- `/all-checks [scope] [check-only]` runs the applicable verification suite
  and fixes found issues by default. Add `check-only` to report without applying fixes.
- `/code-review [scope] [changes|base=<ref>] [focus]` reviews current project code without editing.
- `/guidelines-review [scope] [changes|path] [check-only]` applies small,
  behavior-preserving organization and style fixes.
- `/plan-workflow [goal or plan to adjust]` creates or adjusts an implementation plan
  with commit, test, guideline, and verification steps.
- `/update-deps [dependency|all] [version] [check-only]` updates dependencies
  and adapts the code to their release notes.
- `/commit` splits completed work into logical commits using
  [`.agents/rules/commit-messages.md`](.agents/rules/commit-messages.md).

Scopes default to `all` and accept `rust` and `extension`.
