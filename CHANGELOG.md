# Changelog

## 3.5.0 (2026-12-15)

### 🎯 Core

- ✨ The full `velox.toml` sample includes the **AMQP 1.0 Jobs driver**. Use [`amqp1`](https://github.com/roadrunner-server/amqp1) for AMQP 1.0. Keep `amqp` for AMQP 0.9.1. See [PR #390](https://github.com/roadrunner-server/velox/pull/390).
- ⚠️ For **HTTP compression**, replace `[plugins.gzip]` and `[plugins.zstd]` with [`[plugins.compression]`](https://github.com/roadrunner-server/velox/blob/ffecba98fe2ee8cf9fef866c2bcc79ec3c3eb5eb/velox.toml). Use one `compression` entry in `http.middleware` for Zstandard, Brotli and gzip. See the [configuration guide](https://github.com/roadrunner-server/compression#configuration).
- 📦 The **build examples** use the v3.5.0 archive, image and RoadRunner source tag. `Dockerfile_sample` uses the Velox v3.4.0 builder. See [PR #388](https://github.com/roadrunner-server/velox/pull/388) and [PR #390](https://github.com/roadrunner-server/velox/pull/390).
- 📦 The **Go dependencies** include `golang.org/x/mod` `v0.44.0` and `golang.org/x/text` `v0.45.0`. See [commit `8ba474b`](https://github.com/roadrunner-server/velox/commit/8ba474b8391d96747090b11bd2fdd97477fb47a8).

## 3.4.0 (2026-12-11)

### 🎯 Core

- ✨ **JWT middleware plugin**: Add `jwt/v6` (`github.com/roadrunner-server/jwt/v6`) to the sample `velox.toml`. See [PR #385](https://github.com/roadrunner-server/velox/pull/385).
- ✨ **Sample Velox image**: Update `Dockerfile_sample` from `velox:3.2.0` to `velox:3.3.0`. See [PR #384](https://github.com/roadrunner-server/velox/pull/384).
- ✨ **Documentation**: Update the release archive, Docker tag, minor tag (`3.4`), and RoadRunner `ref` examples in `README.md` for `v3.4.0`, and clarify the optional `tcp` listing in `velox.toml`. See [PR #387](https://github.com/roadrunner-server/velox/pull/387).
- 📦 **Dependencies**: Update the Go toolchain in `go.mod` to `go1.27.5`, `github.com/spf13/afero` to `v1.16.1`, and `golang.org/x/sys` to `v0.51.0`. See [commit `a584271`](https://github.com/roadrunner-server/velox/commit/a584271f7599e442cc1f24815fb8f6a34b2599e8).

## 3.3.0 (2026-12-01)

### 🎯 Core

- ✨ **Sample Velox image**: Update `Dockerfile_sample` from `velox:3.0.1` to `velox:3.2.0`. See [PR #382](https://github.com/roadrunner-server/velox/pull/382).
- ✨ **Documentation**: Update the release archive, Docker tag, minor tag (`3.3`), and RoadRunner `ref` examples in `README.md` for `v3.3.0`. See [commit `e1182ab`](https://github.com/roadrunner-server/velox/commit/e1182ab9146e504bcda72f9f9d451db9279b7683).

## 3.2.0 (2026-11-27)

### 🎯 Core

- ✨ **Sample plugin configuration**: Add `zstd/v6`, `rate-limiter/v6`, and `protoreg/v6` to `velox.toml` so the sample matches the plugins bundled in RoadRunner v3.2.0. See [PR #380](https://github.com/roadrunner-server/velox/pull/380).
- ✨ **Sample PHP image**: Update `Dockerfile_sample` from `php:8.5.12-cli` to `php:8.6.0-cli`. See [PR #381](https://github.com/roadrunner-server/velox/pull/381).
- ✨ **Documentation**: Update the release archive, Docker tag, minor tag (`3.2`), and RoadRunner `ref` examples in `README.md` for `v3.2.0`. See [PR #380](https://github.com/roadrunner-server/velox/pull/380).
- 🐛 **Dependencies**: Update the Go toolchain in `go.mod` to `1.27.4` and update Go module dependencies, including `golang.org/x/mod` `v0.43.0`. See [PR #374](https://github.com/roadrunner-server/velox/pull/374).

## [3.0.1](https://github.com/roadrunner-server/velox/compare/v3.0.0...v3.0.1) (2026-10-26)


### Bug Fixes

* **docker:** let the image download the Go version that RoadRunner requires ([2f5cec2](https://github.com/roadrunner-server/velox/commit/2f5cec246b2a5f418d41f20ad341084cb2433984))
* use the Go version that RoadRunner requires in CI and in the image ([fe03dc2](https://github.com/roadrunner-server/velox/commit/fe03dc2fe2c08b807a922d88f852a1884251ecb8))

## 3.0.0 (2026-10-09)

### Breaking

- Velox v3 builds RoadRunner v3 (the `/v3` module line) with the `/v6` plugins. Build RoadRunner `v2025.x` with velox `v2025`.
- Module path moved to `github.com/roadrunner-server/velox/v3`; the CLI installs from `github.com/roadrunner-server/velox/v3/cmd/vx`.
- The Connect/gRPC build server is removed. Velox is a CLI only (`vx build`), driven by `velox.toml`.
- Windows build targets are rejected: `target_platform.os = "windows"` fails configuration validation, and no Windows binary is released.

### Added

- `[[replaces]]` and `[[excludes]]` sections map to go.mod `replace` and `exclude` directives, applied before `go mod tidy`. A relative local path in `[[replaces]].new` resolves against the working directory.
- Deterministic 5-letter plugin import prefixes and module-path ordering, so the same plugin set renders a bit-identical `container/plugins.go`.
- `[debug] race = true` builds with `-race`.
- A stable release also pushes the major and minor image tags (`3`, `3.0`) next to the version tag and `latest`.

### Changed

- The go.mod of the downloaded RoadRunner source is kept as-is and edited through `go mod edit` plus `go mod tidy`, in place of a templated go.mod. All require, replace, and exclude directives go into one `go mod edit` call.
- The bundled informer and resetter module paths come from `go mod edit -json` on the upstream go.mod, in place of regexp scraping. A `velox.toml` entry for either of them is dropped before every pipeline step.
- Post-tidy version verification runs as a single batched `go list -m -e -json` over the plugins pinned to a semver tag, and understands `replace` directives. A tag that is not a semver version (`latest`, a branch, a commit) is not checked.
- Subprocess cancellation uses `cmd.Cancel` and `cmd.WaitDelay`: the go tool gets SIGINT and 15 seconds before SIGKILL.
- The binary is compiled in a temporary `.rr-build-*` directory inside the output directory and moved to `rr` after the smoke test, which now fails when `rr --version` does not print the requested ref.
- Every build reuses the caller `GOPATH`, `GOMODCACHE`, and `GOCACHE`; the per-target redirect to `~/go/<os>/<arch>` is gone.
- The in-process archive cache is removed; a `vx build` process downloads its ref once.
- The archive download lets net/http follow redirects and accepts a direct 200. The GitHub token is a bearer `Authorization` header on the request, dropped on a redirect to another host, so the `oauth2` dependency is gone.
- `builder.Build` takes only a context; the ref comes from `WithRRVersion`.
- `go build -v` is passed only for a debug build.
- The release workflow packs both darwin assets as `.tar.gz`.

### Fixed

- Version ldflags derive the meta package path from the module path in the downloaded RoadRunner go.mod. The hardcoded path matched no buildable ref, so version injection was inert and `rr --version` reported `local`.
- `[[replaces]]` or `[[excludes]]` together with a `latest` plugin tag aborted the build: `go mod edit` writes `latest` as given, and a second `go mod edit` call could not parse it.
- An output directory on a different filesystem than the temp download directory (for example a bind mount in Docker, or a tmpfs `/tmp`) failed at the final rename.
- A relative `-o` path such as `./` broke the smoke test.
- A plugin tag that is a branch or a commit always failed the version check against the resolved pseudo-version.
- `[target_platform]` with only `os` or only `arch` left the other key empty.
- Two `[plugins.*]` entries naming the same module were accepted; an `[[excludes]]` version is now validated as canonical semver at configuration time.
- A generated import prefix could be a Go keyword.
- A GitHub Enterprise host or proxy that served the archive with 200 instead of a redirect failed the download.
- The sample `velox.toml` lists `tcp/v6` again.
