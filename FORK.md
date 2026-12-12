# About this fork

This is DaCull's fork of [Sohex/musefs](https://github.com/Sohex/musefs),
started in December 2026 while upstream has been inactive (no maintainer
activity since September 2026; the last upstream release is 1.3.0). It tracks
upstream `main` and stays MIT-licensed; changes are kept small and upstreamable.

## Versions and releases

- Fork versions are `<next upstream version>-dacull.<n>`, e.g. `1.3.1-dacull.1`,
  so `musefs --version` tells a fork build from an upstream one.
- Releases are cut by a tag `fork/v<version>` (pushed, or created by publishing
  a release with that new tag in the GitHub web UI), which runs
  `.github/workflows/fork-release.yml`: the workspace tests, then a static
  x86_64 musl binary attached to a GitHub release. Upstream's `release.yml`
  (tags `v*`, crates.io publishing) is not used here.

## Changes from upstream

| Fork version | Change |
| ------------ | ------ |
| 1.3.1-dacull.1 | Scan splits NUL bytes out of tag values at ingest, so iTunes-style terminators on `COMM`/`TXXX` text no longer leave tracks unservable (see CHANGELOG, Unreleased, Fixed). |
