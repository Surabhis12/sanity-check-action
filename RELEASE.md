# Release Guide

How to publish a new version of the Multi-Language Sanity Check Action.

## Versioning

[Semantic Versioning](https://semver.org/):

- **MAJOR** (x.0.0): breaking changes
- **MINOR** (0.x.0): new features, backwards compatible
- **PATCH** (0.0.x): bug fixes and documentation, backwards compatible

**Never move or reuse a published tag** (for example `v1.1.0`). Always publish a new version. The only tag that moves is the major tag (`v1`).

## Steps

### 1. Make and test the change

Commit to `main`, then test it from a pull request in the `sanity-check-test` repository, pointing its workflow at `Surabhis12/sanity-check-action@main`. Check that a bad-code PR fails and a clean-code PR passes.

### 2. Update the docs

- `CHANGELOG.md`: add a new section at the top
- `README.md`: update the version in the usage examples

### 3. Commit and push

```bash
git checkout main
git pull
git add .
git commit -m "Release vX.Y.Z"
git push origin main
```

### 4. Tag the release

```bash
git tag vX.Y.Z
git push origin vX.Y.Z

# optional: move the major tag so @v1 follows the latest 1.x release
git tag -f v1 vX.Y.Z
git push -f origin v1
```

### 5. Publish the GitHub Release

1. On GitHub open **Releases → Draft a new release**.
2. Choose the tag `vX.Y.Z`.
3. Title it `vX.Y.Z` and paste the matching section from `CHANGELOG.md` as the description.
4. Tick **Set as the latest release** and click **Publish release**.

The **Releases** box on the repository home page and the README badge update from this step. Pushing a tag alone does not create a release.

### 6. Verify

In a test repository, set the workflow to `@vX.Y.Z`, open a PR that changes a source file, and confirm the action loads and reports.
