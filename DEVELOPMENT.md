# Development

How this SDK is produced and released. All commands are run from the repository
root.

## The big picture

```
busybar-firmware (upstream)                 this repo
──────────────────────────                  ─────────────────────────────
release tag 1.6.2                           bin/sync-openapi
  └─ openapi/ spec segments  ──merge──▶      openapi.yaml  (info.version 29.1.0)
                                                   │
                                                   ▼
                                             bin/build ──▶ busybar_python_sdk/,
                                                           docs/, README.md
                                                           (docker, OpenAPI Generator)
                                                   │
                                                   ▼  commit + push to main
                                             .github/workflows/pypi-release.yml
                                             (build, tag vX.Y.Z, publish TestPyPI)
```

- The **firmware repo publishes no merged OpenAPI document**. Its spec lives as
  a template plus per-tag segment files under
  `applications/services/web_server/openapi/`, assembled by the firmware's own
  `scripts/openapi_merge.py`. `bin/sync-openapi` reproduces that merge.
- The SDK version tracks the **API version** (`info.version` in
  `openapi.yaml`), *not* the firmware release tag number. Release tag `1.6.2`
  carries API version `29.1.0`.
- `README.md`, `docs/`, and `busybar_python_sdk/` are **generated** — never
  hand-edit them; they are overwritten on every `bin/build`.

## `bin/build`

Regenerates the SDK from the local `openapi.yaml` using the OpenAPI Generator
docker image. Requires `docker`.

```bash
./bin/build                    # build from the local spec
PACKAGE_VERSION=1.2.3 ./bin/build   # explicit package version (overrides default)
```

The package version defaults to the spec's `info.version` (fallback `0.0.1`).

## `bin/build -u` — sync + build (local only)

Runs `bin/sync-openapi` first, then builds as usual. This is the standard
pre-release command:

```bash
./bin/build -u
# review the diff (openapi.yaml + regenerated SDK/docs)
git add -A && git commit -m "Update openapi spec file to <version>" && git push
```

The CI pipeline never uses `-u`; it builds from whatever `openapi.yaml` is
committed.

## `bin/sync-openapi`

Refreshes `openapi.yaml` from the newest **production** release of
[`busy-app/busybar-firmware`](https://github.com/busy-app/busybar-firmware)
(pre-releases such as `1.6.2-rc` are excluded).

What it does:

1. Resolves the newest production release tag via the GitHub Releases API
   (tag must match `X.Y.Z`; optional `GITHUB_TOKEN` raises the rate limit).
2. Shallow sparse-clones the firmware repo at that tag and reproduces the
   merged spec with the firmware's own `openapi_merge.py` (merge + validate)
   in a temporary workspace.
3. Compares `info.version` (never file bytes) and replaces `openapi.yaml`
   **only if the upstream version is strictly newer**.

Any failure (network, clone, merge, validation, malformed version) leaves the
repository byte-identical. Nothing is committed or pushed.

```bash
./bin/sync-openapi                 # update ./openapi.yaml if newer upstream
./bin/sync-openapi --dry-run       # resolve + merge + compare, write nothing
./bin/sync-openapi --dest /tmp/spec.yaml   # write elsewhere (testing)
```

Requires `git`, `curl`, `python3`; the merge dependencies (`pyyaml`,
`colorlog`) are provided ephemerally via `uv run --with ...` when `uv` is
available.

## Releasing

The release is driven entirely by a change to `openapi.yaml` on `main`:

1. `./bin/build -u` (or manually replace `openapi.yaml`), review, commit, push.
2. `.github/workflows/pypi-release.yml` extracts `info.version`, rebuilds,
   finalizes `pyproject.toml` metadata (`bin/release-metadata`), commits,
   tags `v<version>`, and publishes to TestPyPI (`TEST_PYPI_TOKEN` secret).
3. Re-running the workflow (`workflow_dispatch`) retries publishing without a
   new commit; an existing tag whose package files differ from the new build
   is rejected rather than reused.
