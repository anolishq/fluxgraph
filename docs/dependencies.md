# Dependency, Build, and CI Governance

This document defines FluxGraph policy for dependency management, preset usage, CI lanes, and versioning.

## vcpkg Policy

1. `vcpkg-configuration.json` is the canonical baseline source.
2. `builtin-baseline` is not used.
3. Lockfile pinning is not planned: the baseline SHA in `vcpkg-configuration.json` is the lock (org decision in anolishq/.github#93).

## Dependency Model Policy

- Governed dependencies are resolved via vcpkg + `find_package(...)`.
- Optional loader behavior is controlled by `FLUXGRAPH_JSON_ENABLED` and `FLUXGRAPH_YAML_ENABLED`.
- Dependency transport changes must not regress OFF/ON loader build combinations.

## Python Dependency Policy

1. CI installs Python integration dependencies with `uv sync --locked --extra dev` from `uv.lock`.
2. `pyproject.toml` (`[project.optional-dependencies]` `dev`) is the maintainer-facing range file; `uv.lock` is the execution source.
3. Lockfile and range updates must be reviewed together in the same PR.

## Versioning Policy

- FluxGraph follows independent SemVer (`MAJOR.MINOR.PATCH`).
- Public API, schema, or build-surface changes require version-bump decision and changelog note.

## CI Lane Tiers

- **Required**: Linux core build/test lane, Linux diagram-dot lane, Windows core build/test lane, Windows diagram-dot lane, and diagram render smoke lane.
- **Required (matrix)**: Linux JSON, YAML, and server-enabled lanes.
- **Optional heavy lanes**: extended sanitizer/stress/integration runs.

## Preset Baseline and Exception Policy

Baseline names:

- `dev-debug`, `dev-release`, `ci-linux-release`, `ci-windows-release`
- specialized as supported: `ci-tsan`, `ci-fuzz`, `ci-linux-tidy`

Rules:

1. CI should call presets directly.
2. CI-only deviations must be explicit and documented.
3. Repo-specific extension presets are allowed for feature matrices.
4. Every preset must have an active owner/use-case (CI lane, script default, or documented workflow); remove unreferenced presets.

## Replacing a Legacy Path

A legacy build, test or CI path is replaced in one change: the organization's
deprecation rule ("Deprecation and breaking changes" in `anolishq/.github`'s
`CONTRIBUTING.md`) applies, and an old path is kept only where it says.
