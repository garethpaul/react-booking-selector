# Technical debt

## Pre-existing high and critical dependency audit findings

`package.json` and `yarn.lock` retain versions flagged by
`corepack yarn npm audit --all --recursive --severity high` on both the
unchanged default branch and the `tar` fix.

- `brace-expansion` 1.1.15, `browserslist` 4.28.2, `js-yaml` 4.2.0, and `ws` 8.21.0 have high-severity findings.
- `cross-spawn` 7.0.6 has high-severity findings and critical advisory GHSA-ghv9-86vm-4v8m.

The findings fail the dependency audit in `make check`. They predate the
`tar` update and require changes to other dependency paths and existing
resolution checks. Update the affected lockfile entries or their parent
dependencies, adjust the checked `js-yaml` resolution if needed, and verify
that `make check` passes on Node 20 and Node 24.
