# publisher-rubygems

[![Latest Release](https://img.shields.io/github/v/release/SemRels/publisher-rubygems?label=version&color=blue)](https://github.com/SemRels/publisher-rubygems/releases/latest)
[![CI](https://github.com/SemRels/publisher-rubygems/actions/workflows/ci.yml/badge.svg)](https://github.com/SemRels/publisher-rubygems/actions/workflows/ci.yml)
[![License](https://img.shields.io/github/license/SemRels/publisher-rubygems)](LICENSE)
[![OpenSSF Scorecard](https://api.scorecard.dev/projects/github.com/SemRels/publisher-rubygems/badge)](https://scorecard.dev/viewer/?uri=github.com/SemRels/publisher-rubygems)
[![REUSE status](https://api.reuse.software/badge/github.com/SemRels/publisher-rubygems)](https://api.reuse.software/info/github.com/SemRels/publisher-rubygems)

Publishes a prebuilt `.gem` using `gem push`. Authenticate RubyGems in advance
using its normal credentials or `GEM_HOST_API_KEY`; the plugin does not put
credentials in command-line arguments.

This plugin is distributed as the standalone Go binary
`semrel-plugin-publisher-rubygems`. Semrel starts the binary and talks to it
over the semrel gRPC plugin protocol: the plugin receives the release context
and its `args:` from `.semrel.yaml` and reports the result back to semrel.
Install the binary in `~/.semrel/plugins/` or anywhere on your `$PATH`.

## Protocol

The plugin speaks only the semrel gRPC plugin protocol
([ADR-001](https://github.com/SemRels/semrel/blob/main/docs/adr/ADR-001-grpc-plugin-transport.md),
hashicorp/go-plugin) and serves `PublisherPlugin.Publish`. It requires a semrel
core with gRPC plugin support
([SemRels/semrel#432](https://github.com/SemRels/semrel/pull/432)). The legacy
`SEMREL_*` environment/stdout/exit-code protocol is no longer supported:
running the binary directly prints a hint and exits with code 2. Use
`plugin --version` to print the plugin version.

## Installation

```sh
semrel plugin install @semrel/publisher-rubygems
```

This installs the binary from the registry and records its checksums in
`.semrel.lock`. See the [plugin documentation] for configuration, prerequisites,
and dry-run behavior.

### Binary

```bash
go install github.com/SemRels/publisher-rubygems/cmd/plugin@latest
```

### Docker

Pre-built, multi-platform images (linux/amd64, linux/arm64) are published to the
GitHub Container Registry on every release:

```bash
docker pull ghcr.io/semrels/publisher-rubygems:latest
```

Images are signed with [cosign](https://github.com/sigstore/cosign) and include
a full SBOM attestation. Verify the signature:

```bash
cosign verify ghcr.io/semrels/publisher-rubygems:latest \
  --certificate-identity-regexp 'https://github.com/SemRels/publisher-rubygems/.github/workflows/container.yml.*' \
  --certificate-oidc-issuer https://token.actions.githubusercontent.com
```

The image is distroless and contains only the plugin binary, so it does not
include RubyGems. Use the native binary with RubyGems installed on `PATH`.

## Configuration

```yaml
plugins:
  - uses: "@semrel/publisher-rubygems"
    phase: release
    args:
      file: pkg/example.gem
```

## Options

Every option can be set as an entry under `args` in `.semrel.yaml`. You can
also set the environment variable shown in the table in the environment semrel
runs in (for example in your CI environment). `args` take precedence over the
environment variable.

| Argument | Environment variable | Required | Description | Default |
| --- | --- | --- | --- | --- |
| `file` | `SEMREL_PLUGIN_FILE` | Required | Path to the prebuilt `.gem` file. | - |

## Release context used

| Field | Description |
| --- | --- |
| version | Release version; a leading `v` is removed. |
| dry-run | When true, the plugin validates its inputs and reports the command instead of running it. |

## Behavior

The embedded gemspec name must be present and its version must match the release
version. RubyGems converts hyphens to `.pre.` in gem versions, so `1.2.3-rc.1`
is expected as `1.2.3.pre.rc.1`. SemVer build metadata is rejected because
RubyGems does not support it.

In dry-run mode the plugin validates the gem metadata and reports the command
without running RubyGems or publishing. After a successful push the `Publish`
response lists the gem file name in `published`.

Try the plugin manually with `semrel plugin call`:

```bash
semrel plugin call publisher-rubygems --phase release --version 1.2.3 \
  --arg file=pkg/example-1.2.3.gem --dry-run
```

## License

Apache-2.0

[plugin documentation]: https://www.semrel.io/plugins/publishers/publisher-rubygems/
