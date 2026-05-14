# swift-custom-dump-artifacts

Build-and-release automation for `swift-custom-dump` XCFramework artifacts.

Upstream package:
`https://github.com/pointfreeco/swift-custom-dump`

Artifacts produced by this repository are consumed by:
`https://github.com/spm-binary/swift-custom-dump.git`

## Release Flow

Run the `Build release` workflow with:

- `upstream_ref`: upstream tag or branch to build, such as `1.5.0`
- `release_tag`: release tag to create in this repository, usually the same
  semantic version

The workflow builds `CustomDump` as an XCFramework zip asset and uploads a
`checksums.txt` file containing the SwiftPM checksum.
