# updater-composer

[![Latest Release](https://img.shields.io/github/v/release/SemRels/updater-composer?label=version&color=blue)](https://github.com/SemRels/updater-composer/releases/latest)
[![CI](https://github.com/SemRels/updater-composer/actions/workflows/ci.yml/badge.svg)](https://github.com/SemRels/updater-composer/actions/workflows/ci.yml)
[![License](https://img.shields.io/github/license/SemRels/updater-composer)](LICENSE)
[![OpenSSF Scorecard](https://api.scorecard.dev/projects/github.com/SemRels/updater-composer/badge)](https://scorecard.dev/viewer/?uri=github.com/SemRels/updater-composer)
[![REUSE status](https://api.reuse.software/badge/github.com/SemRels/updater-composer)](https://api.reuse.software/info/github.com/SemRels/updater-composer)

Updates the `version` field in `composer.json` when explicitly opted in.

Composer 2.x typically derives package versions from VCS tags, so hardcoding
`version` in `composer.json` is discouraged. This plugin therefore follows the
updater plugin subprocess contract used by `updater-npm`, but leaves the
manifest unchanged unless `SEMREL_PLUGIN_UPDATE_VERSION_FIELD=true` is set.

This plugin is distributed as the standalone Go binary
`semrel-plugin-updater-composer`. Semrel executes the binary as a subprocess,
provides plugin configuration through `SEMREL_PLUGIN_*` environment variables,
provides release context through `SEMREL_*` environment variables, reads
standard output, and treats exit code `0` as success and any non-zero exit code
as failure. Install the binary in `~/.semrel/plugins/` or anywhere on your
`$PATH`.

## Installation

```sh
semrel plugin install @semrel/updater-composer
```

This installs the binary from the registry and records its checksums in
`.semrel.lock`. See the [plugin documentation] for configuration, prerequisites,
and dry-run behavior.

### Binary

```bash
go install github.com/SemRels/updater-composer/cmd/plugin@latest
```

### Docker

Pre-built, multi-platform images (linux/amd64, linux/arm64) are published to the
GitHub Container Registry on every release:

```bash
docker pull ghcr.io/semrels/updater-composer:latest
```

Images are signed with [cosign](https://github.com/sigstore/cosign) and include
a full SBOM attestation. Verify the signature:

```bash
cosign verify ghcr.io/semrels/updater-composer:latest \
  --certificate-identity-regexp 'https://github.com/SemRels/updater-composer/.github/workflows/container.yml.*' \
  --certificate-oidc-issuer https://token.actions.githubusercontent.com
```

## Configuration

```yaml
plugins:
  - uses: "@semrel/updater-composer"
    phase: pre-tag
    args:
      file: "composer.json"
      update_version_field: "true"
```

## `.semrel.yaml` example

```yaml
tagPrefix: "v"
version_ceiling: "1.0.0"
ceiling_strategy: clamp
commit_changelog: false
tag_exists_strategy: update-changelog

branches:
  - name: main

plugins:
  - uses: "@semrel/condition-github-actions"
    phase: condition
  - uses: "@semrel/updater-composer"
    phase: pre-tag
    args:
      file: composer.json
      update_version_field: "true"
```

## Options

Every option can be set as an entry under `args` in `.semrel.yaml`. semrel
passes each entry to the plugin as the environment variable shown in the table,
so you can also set that variable directly (for example in your CI environment)
instead of using `args`.

| Argument | Environment variable | Required | Description | Default |
| --- | --- | --- | --- | --- |
| `file` | `SEMREL_PLUGIN_FILE` | Optional | Path to the Composer manifest to update. Mirrors `updater-npm`'s file-path contract. | composer.json |
| `composer_file` | `SEMREL_PLUGIN_COMPOSER_FILE` | Optional | Alias for `SEMREL_PLUGIN_FILE` when a Composer-specific override name is preferred. | unset |
| `update_version_field` | `SEMREL_PLUGIN_UPDATE_VERSION_FIELD` | Optional | When `true`, updates or adds the `version` field in `composer.json`. Disabled by default because Composer prefers deriving versions from VCS tags. | false |

## `SEMREL_*` release context used

| Variable | Description |
| --- | --- |
| `SEMREL_VERSION` | Resolved release version for the current run. |
| `SEMREL_NEXT_VERSION` | Next version computed by semrel for the release. |
| `SEMREL_DRY_RUN` | Whether semrel is running in dry-run mode. |

## Example behavior

By default the plugin is a successful no-op and logs why it did not touch
`composer.json`. When `SEMREL_PLUGIN_UPDATE_VERSION_FIELD=true`, it writes the
next release version to the manifest, strips any leading `v` from
`SEMREL_VERSION`, and preserves the existing key order and formatting as much as
possible.

## License

Apache-2.0

[plugin documentation]: https://www.semrel.io/plugins/updaters/updater-composer/
