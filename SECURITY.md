# Security Policy

## Supported Versions

Security fixes are applied to the latest release.

| Version | Supported |
| ------- | --------- |
| 1.1.3 and later | Yes |
| 1.1.0, 1.1.1 | No (see the [changelog](CHANGELOG.md)) |

## Reporting a Vulnerability

Please report vulnerabilities privately using GitHub's private vulnerability reporting:

1. Open the **Security** tab of this repository.
2. Choose **Report a vulnerability**.
3. Describe the issue.

Please do **not** open a public issue for security problems.

### What to include

- A description of the vulnerability
- Steps to reproduce it
- The potential impact
- A suggested fix, if you have one

## Security practices in this action

- Third-party actions are pinned to full commit SHAs
- File paths are sanitised before use
- Workflow inputs are passed to scripts through environment variables rather than interpolated into shell code
- Changed files are found with plain `git diff`, with no third-party changed-files action
- Configurable timeouts on every check
- The workflow token is used only to comment on pull requests and apply labels

## Using the action safely

- Grant only the permissions the action needs: `contents: read`, `pull-requests: write`, `issues: write`
- Pin to an exact version tag, for example `@v1.1.3`
- Use the built-in `GITHUB_TOKEN`; do not pass personal access tokens
