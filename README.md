# groundfog Scoop bucket

[![Tests](https://github.com/groundfog-dev/scoop-bucket/actions/workflows/ci.yml/badge.svg)](https://github.com/groundfog-dev/scoop-bucket/actions/workflows/ci.yml) [![Excavator](https://github.com/groundfog-dev/scoop-bucket/actions/workflows/excavator.yml/badge.svg)](https://github.com/groundfog-dev/scoop-bucket/actions/workflows/excavator.yml)

[Scoop](https://scoop.sh) manifest for [groundfog](https://groundfog.dev), which emulates Google Cloud locally and in CI.

```pwsh
scoop bucket add groundfog https://github.com/groundfog-dev/scoop-bucket
scoop install groundfog/groundfog
groundfog version
```

`scoop update groundfog` moves to the latest release. The manifest installs the signed release binaries from [groundfog-dev/groundfog](https://github.com/groundfog-dev/groundfog/releases) for x64 and arm64, checked against the release's `SHA256SUMS`. To verify a download's signature and provenance too, see [Verify a release](https://groundfog.dev/get-started/verify-a-release/).

## How it stays current

The [Excavator](.github/workflows/excavator.yml) workflow runs every four hours. When groundfog publishes a release, it updates `bucket/groundfog.json` to the new version and hashes and commits the change here. Nobody edits the version by hand.

## Problems

Report problems with groundfog itself on [groundfog-dev/groundfog](https://github.com/groundfog-dev/groundfog/issues). Open an issue here only for problems with the manifest.

## Licence

The manifest and scripts are under the [Unlicense](LICENSE), as in Scoop's bucket template. groundfog itself is under the Apache License 2.0.
