# Multi-Language Sanity Check Action

[![GitHub release](https://img.shields.io/github/v/release/Surabhis12/sanity-check-action)](https://github.com/Surabhis12/sanity-check-action/releases)
[![License](https://img.shields.io/github/license/Surabhis12/sanity-check-action)](LICENSE)

A reusable GitHub Action that checks the source files changed in a pull request for common code-quality problems and security mistakes, then reports the result as a PR comment, a label and a pass/fail check.

## Features

- **Multi-language:** C/C++, JavaScript/TypeScript, Rust, Kotlin, Swift, Java, Dart/Flutter
- **Security patterns:** hard-coded secrets, SQL injection, command injection, weak cryptography and more
- **Dependency scanning:** `npm audit` and `cargo audit`
- **Fast:** only changed files are analysed, and language checks run in parallel
- **Configurable:** turn individual languages on or off, ignore paths, set timeouts
- **PR feedback:** a comment with the issues found, plus a `sanity-check-passed` / `sanity-check-failed` label

## How it works

```mermaid
flowchart LR
    A[Pull request opened or updated] --> B[Find changed source files with git diff]
    B --> C{Supported files changed?}
    C -- No --> G[Report: nothing to check, pass]
    C -- Yes --> D[Run dependency scan and per-language checks]
    D --> E[Post results comment and apply label]
    E --> F{Issues found?}
    F -- Yes --> H[Fail the status check]
    F -- No --> I[Pass the status check]
```

A working example, with flawed and clean reference samples for every language, is in the [demo repository](https://github.com/Surabhis12/sanity-check-test).

## Quick start

Create `.github/workflows/sanity-check.yml` in the repository you want to check:

```yaml
name: Sanity Check

on:
  pull_request:
    types: [opened, synchronize, reopened]

permissions:
  contents: read
  pull-requests: write
  issues: write

jobs:
  sanity-check:
    runs-on: ubuntu-latest
    steps:
      - name: Checkout code
        uses: actions/checkout@v4
        with:
          fetch-depth: 0   # required so changed files can be detected

      - name: Run Sanity Check
        uses: Surabhis12/sanity-check-action@v1.1.3
        with:
          github-token: ${{ secrets.GITHUB_TOKEN }}
```

Open a pull request that changes a supported source file and the check runs automatically. A PR that changes no supported source files is reported as a pass with "no supported source files changed".

> **Version tip:** use an exact tag such as `@v1.1.3`. Tags `v1.1.0` and `v1.1.1` are outdated and should not be used (see the changelog).

## Advanced configuration

```yaml
      - name: Run Sanity Check
        uses: Surabhis12/sanity-check-action@v1.1.3
        with:
          github-token: ${{ secrets.GITHUB_TOKEN }}

          # Turn individual language checks on or off
          enable-cpp-check: true
          enable-js-check: true
          enable-rust-check: true
          enable-kotlin-check: true
          enable-swift-check: true
          enable-java-check: true
          enable-flutter-check: true
          enable-dependency-scan: true

          # Files to skip (comma-separated patterns)
          ignore-patterns: '*.test.js,*.spec.ts,vendor/**'

          # PR interaction
          post-pr-comments: true
          apply-labels: true
          fail-on-error: true

          # Tool versions
          node-version: '20'
          java-version: '17'
          java-distribution: 'temurin'
          ktlint-version: '1.0.1'
          rust-toolchain: 'stable'

          # Timeout per check, in minutes
          check-timeout-minutes: 10
```

## Inputs

| Input | Description | Required | Default |
|---|---|---|---|
| `github-token` | Token used to comment on PRs and add labels | Yes | - |
| `enable-cpp-check` | Enable C/C++ checks | No | `true` |
| `enable-js-check` | Enable JavaScript/TypeScript checks | No | `true` |
| `enable-rust-check` | Enable Rust checks | No | `true` |
| `enable-kotlin-check` | Enable Kotlin checks | No | `true` |
| `enable-swift-check` | Enable Swift checks | No | `true` |
| `enable-java-check` | Enable Java checks | No | `true` |
| `enable-flutter-check` | Enable Flutter/Dart checks | No | `true` |
| `enable-dependency-scan` | Enable `npm audit` / `cargo audit` | No | `true` |
| `post-pr-comments` | Post results as a PR comment | No | `true` |
| `apply-labels` | Add pass/fail labels to the PR | No | `true` |
| `fail-on-error` | Fail the workflow when a check fails | No | `true` |
| `ignore-patterns` | Comma-separated file patterns to skip | No | `''` |
| `node-version` | Node.js version | No | `20` |
| `java-version` | Java version | No | `17` |
| `java-distribution` | Java distribution | No | `temurin` |
| `ktlint-version` | ktlint version | No | `1.0.1` |
| `rust-toolchain` | Rust toolchain | No | `stable` |
| `check-timeout-minutes` | Timeout per check, in minutes | No | `10` |
| `severity-threshold` | Reserved for future use (currently accepted but not applied) | No | `error` |

## Outputs

| Output | Description |
|---|---|
| `status` | Overall result: `success` or `failure` |

## What is checked

**C/C++**: `cppcheck` plus pattern checks for `gets()`, `strcpy()` and `malloc` without `free`.

**JavaScript/TypeScript** (pattern matching): `console.log`, `var`, loose equality (`==`), `eval()`, hard-coded secrets, SQL injection, command injection, prototype pollution, weak randomness, XSS.

**Rust** (pattern matching): `unwrap()` and `println!` in library code, hard-coded secrets, excessive `unsafe`, `get_unchecked`, ignored results, weak cryptography.

**Kotlin** (`ktlint` + patterns): wildcard imports, force unwrap (`!!`), hard-coded secrets, SQL injection, weak randomness, insecure TLS, command injection.

**Swift** (pattern matching): force unwrap (`!`), force cast (`as!`), hard-coded secrets, weak randomness, insecure storage, retain cycles.

**Java** (pattern matching): wildcard imports, `System.out.println`, hard-coded credentials, SQL injection, command injection, insecure deserialization, resource leaks, weak cryptography.

**Flutter/Dart** (pattern matching): `print()`, hard-coded secrets, SQL injection, weak randomness, unsafe JSON casting, null assertion operator, blocking I/O.

**Dependencies:** `npm audit` (JavaScript/TypeScript) and `cargo audit` (Rust).

These are pattern-based checks, so occasional false positives and misses are expected. Use `ignore-patterns` or disable a language check if needed.

## Does a failed check block my code?

Not by default. A failed check marks the PR with a red ❌, adds the `sanity-check-failed` label and posts a comment, but the **Merge** button stays available and pushes are never blocked.

To make the check mandatory, add a branch protection rule (or ruleset) on your default branch:

1. Go to **Settings → Branches** (or **Rules → Rulesets**) and add a rule for `main`.
2. Enable **Require a pull request before merging** and **Require status checks to pass before merging**.
3. Select your workflow's job (for example `sanity-check`) as a required check. It appears in the list after it has run once.

Required checks on private repositories need a paid GitHub plan; public repositories have them for free.

## Required permissions

```yaml
permissions:
  contents: read         # read repository contents
  pull-requests: write   # comment on PRs
  issues: write          # add labels
```

## Troubleshooting

**"Unexpected value 'timeout-minutes'" or "Failed to load action.yml".** You are using an outdated tag (`v1.1.0` or `v1.1.1`). Switch to `@v1.1.3`.

**"Languages Checked: None".** The PR changed no supported source files (for example only a README or workflow). This is reported as a pass.

**Checks do not run.** Make sure the workflow file exists on the PR branch, the trigger is `pull_request`, and `actions/checkout` uses `fetch-depth: 0`.

**Comment or label is missing.** Check the `permissions` block above. PRs from forks receive a read-only token, so comments and labels cannot be written there.

**A check times out.** Raise `check-timeout-minutes`.

**False positives.** Disable that language with `enable-<language>-check: false`, or add the path to `ignore-patterns`.

## Security

- Third-party actions are pinned to commit SHAs
- File paths are sanitised before use
- Workflow inputs are passed to scripts through environment variables, not interpolated into shell code
- No dependence on third-party changed-files actions (changed files are found with plain `git diff`)
- Configurable timeouts
- Dependency vulnerability scanning

See [SECURITY.md](SECURITY.md) for the full security policy.

## Contributing

1. Fork the repository
2. Create a feature branch
3. Make your changes and test them on a pull request in a test repository
4. Submit a pull request

## Roadmap

- [ ] Optional JSON and SARIF output (GitHub Code Scanning)
- [ ] Apply `severity-threshold`
- [ ] AST-based analysis instead of pattern matching
- [ ] More languages (Python, Go, Ruby)
- [ ] Custom rule definitions
- [ ] Baseline support (ignore existing issues)

## License

MIT License. See [LICENSE](LICENSE).

## Acknowledgments

Built with [cppcheck](http://cppcheck.sourceforge.net/), [ktlint](https://ktlint.github.io/), [npm audit](https://docs.npmjs.com/cli/v8/commands/npm-audit) and [cargo-audit](https://github.com/RustSec/rustsec).

Made by [Surabhis12](https://github.com/Surabhis12).
