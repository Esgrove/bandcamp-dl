---
name: code-review
description: Review bandcamp-dl correctness, safety, architecture, and tests, optionally limited to a subproject.
argument-hint: "[all|rust|extension] [changes|base=<ref>] [focus]"
---

# Review the project

Perform an evidence-based code review.
Do not modify code unless the user explicitly requests fixes.
Arguments: $ARGUMENTS
Treat arguments or instructions appended to this command as scope, review target, and focus.
If the arguments line still shows a literal `$ARGUMENTS` placeholder, use the text the user wrote after the command.

## Select scope and target

Default to reviewing the current first-party code across the whole repository, not just the latest diff.
Do not infer a narrower scope from an open file, current directory, or recent conversation about one area.
Accept these scope selectors, case-insensitively:

- `all`, or no selector: the entire repository.
- `rust`: the `bcdl` and `bczip` binaries and the library in `src/`, `Cargo.toml`, and `Cargo.lock`.
- `extension`: the Firefox extension in `extension/`, its Bun tests in `extension-tests/`,
  `package.json`, and `bun.lock`.
- The shell scripts (`build.sh`, `install.sh`, `git-tag-version.sh`, and `common.sh`) belong to both scopes.
- Changes to the browser bridge in `src/browser.rs` or `extension/background.js` check both scopes.

Shared support is in scope only where it affects the selected area.
Read callers, consumers, and counterpart implementations as needed to establish behavior,
but do not turn a limited review into an unrelated audit of the rest of the repository.
Exclude generated files, vendored code, and build outputs from routine review,
such as `target/`, `node_modules/`, and `web-ext-artifacts/`.
Review generator configuration and dependency manifests when relevant.

An explicit file or directory further narrows the selected scope.
`changes` selects staged, unstaged, and non-ignored untracked changes relative to `HEAD`.
`base=<ref>` selects branch changes from the merge base of that ref and `HEAD`, plus local changes.
Resolve the named ref without changing branches or fetching unless permitted.
If an explicitly requested ref is missing, ask rather than guessing a different comparison.
For either diff mode, read the full affected functions and callers and report issues introduced by the selected changes.
A clean diff is an empty change review, not permission to silently switch to a whole-project audit.
Do not interpolate arbitrary command arguments into shell commands.

## Load project guidance

1. Read root `AGENTS.md`, `README.md`, and record `git status --short`.
2. Read the READMEs, nested `AGENTS.md` files, and rules for the selected scopes:
   - The `README.md` sections for the selected scope,
     and `package.json` and `extension/manifest.json` for the extension.
   - Applicable `.agents/rules/` files (`code-organization.md`, `comments.md`).
3. When a skill exists for a framework or domain in the selected scope, load it before judging that code.

Use repository instructions as the authority, not personal style preferences.
A focused style-and-organization cleanup belongs in `.agents/commands/guidelines-review.md`.
Do not invoke specialized Bugbot or security-review agents unless the user explicitly requests that kind of review.

## Review workflow

1. State the interpreted scope, target, and any requested focus before investigating.
   Map the selected domains and their tests so a default whole-project review does not become a diff-only review.
2. Inspect implementation, call sites, ownership, invariants, error paths, and the tests that establish the contract.
   Prioritize risky boundaries over mechanically reading repetitive or generated code.
3. Where useful, split independent domains among read-only reviewers with explicit scope and shared contracts.
   Reconcile findings centrally.
   Do not duplicate reports or let reviewers edit the working tree.
4. Validate each candidate finding against the actual API, platform behavior, and existing tests.
   Look for a concrete triggering input or sequence, then trace it to an observable failure.
   Run a focused existing test or a safe scratch reproduction where practical.
   Distinguish confirmed defects from hypotheses.
   Drop speculative findings instead of padding the report.
5. Run only checks needed to substantiate findings, using non-autofixing modes and isolated test runners.
   Read `.agents/commands/all-checks.md` for verification commands, but do not run the complete suite by default.
   Missing tools or unavailable platform coverage must be reported as limits, not converted into code defects.

### Project-specific checklist

- **Downloads and file safety**: `.part` files renamed only on completion,
  overwrites only with `--force`, zip extraction paths, cover image removal, and no partial files left behind.
- **Retries and exit status**: retries for connection errors, stalled transfers, and HTTP 429 and 5xx responses,
  and a nonzero exit status when any download fails.
- **Browser bridge security**: the temporary listener binds only to `127.0.0.1`,
  checks the pairing token in constant time, enforces its size and count limits,
  accepts no commands or paths from pages, closes before downloads start,
  and never logs tokens or signed URLs.
- **Pairing file**: created with mode `0600` on Unix, and `--browser-config` honored by both setup and import.
- **Extension**: link extraction from Bandcamp download pages, deduplication that keeps signed query strings intact,
  manifest permissions, and the version matching `Cargo.toml`.
- **Concurrency and cancellation**: concurrent downloads and extraction, progress bars, and Ctrl+C handling.
- **CLI arguments**: clap option conflicts and defaults, and the README usage output kept in sync.
- **Architecture and guideline violations**:
  report violations when they create a concrete maintenance, safety, or dependency problem.
  Keep cosmetic preferences and broad speculative refactors out of the defect list.

## Report

Put actionable findings first, ordered by severity.
For each finding, give a concise title, repository-relative file and precise line range,
the triggering conditions, the observable consequence, and the evidence or reproduction.
Use priorities consistently: P0 for a release-blocking critical failure, P1 for a high-impact defect,
P2 for a normal defect, and P3 for a low-impact actionable issue.
Do not assign a high priority without explaining the impact and reach.

Then summarize the areas inspected, checks actually run, and remaining coverage gaps or open questions.
If there are no confirmed findings, say so explicitly and still state the review limits.
Do not imply the repository is bug-free, every platform was tested, or the whole scope was reviewed
when only a subset was inspected.
Verify that the review left existing work unchanged.
