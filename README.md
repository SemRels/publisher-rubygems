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
`semrel-plugin-publisher-rubygems`. Semrel executes the binary as a subprocess,
provides plugin configuration through `SEMREL_PLUGIN_*` environment variables,
provides release context through `SEMREL_*` environment variables, reads
standard output, and treats exit code `0` as success and any non-zero exit code
as failure. Install the binary in `~/.semrel/plugins/` or anywhere on your
`$PATH`.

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

Every option can be set as an entry under `args` in `.semrel.yaml`. semrel
passes each entry to the plugin as the environment variable shown in the table,
so you can also set that variable directly (for example in your CI environment)
instead of using `args`.

| Argument | Environment variable | Required | Description | Default |
| --- | --- | --- | --- | --- |
| `file` | `SEMREL_PLUGIN_FILE` | Required | Path to the prebuilt `.gem` file. | - |

## `SEMREL_*` release context used

| Variable | Description |
| --- | --- |
| `SEMREL_VERSION` | Release version; a leading `v` is removed. |
| `SEMREL_NEXT_VERSION` | Used when `SEMREL_VERSION` is empty; a leading `v` is removed. |
| `SEMREL_DRY_RUN` | Boolean. When true, the plugin validates its inputs and prints the command instead of running it. An unparsable value is an error. |

## Behavior

The embedded gemspec name must be present and its version must match the release
version. RubyGems converts hyphens to `.pre.` in gem versions, so `1.2.3-rc.1`
is expected as `1.2.3.pre.rc.1`. SemVer build metadata is rejected because
RubyGems does not support it.

With `SEMREL_DRY_RUN=true` the plugin validates the gem metadata and prints the
command without running RubyGems or publishing.

## License

Apache-2.0

[plugin documentation]: https://www.semrel.io/plugins/publishers/publisher-rubygems/
