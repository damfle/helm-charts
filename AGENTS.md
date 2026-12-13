# AGENTS.md

Guidelines for the agent working in this repository. They apply to human and
agent contributors alike; `CONTRIBUTING.md` is the summary, this file is
authoritative.

## Repository layout

- Helm charts for the homelab k3s cluster: one directory per chart
  (`Chart.yaml`, `values.yaml`, `templates/`, optionally `Chart.lock`);
  `scripts/` holds repo tooling.
- One chart per application; a chart does one thing.

## Chart rules

- Template files stay under 300 lines each; split by resource type instead
  of compressing lines.
- Chart versioning follows SemVer: `version` bumps on chart changes
  (`PATCH` for values/labels fixes, `MINOR` for new templates or options,
  `MAJOR` for breaking values changes); `appVersion` tracks the upstream
  application version. Published versions are immutable.
- Every value in `values.yaml` is documented with a comment (purpose,
  default); no unused options, no speculative templates.
- Every workload chart sets resource requests/limits, probes, and a security
  context (non-root, `readOnlyRootFilesystem` where the workload allows it).
- Images are pinned by tag (never `latest`) in `values.yaml`; digest pinning
  for anything security-relevant.
- No `Dockerfile`, no docker-compose, no docker references in docs or
  scripts: this repo references existing images, it does not build them.
  Docker tooling is acceptable inside GitHub Actions CI; podman is the local
  tool where a build is needed.

## Gates

Zero warnings before any handover:

- `helm lint` passes on every chart.
- `helm template` renders every chart without errors.
- YAML is valid and consistent (uniform indentation, no trailing spaces).

## Working rules

- Small, isolated commits; one logical change per commit.
- Commit messages follow Conventional Commits v1.0.0: `feat:`, `fix:`,
  `docs:`, `chore:`, ... — imperative mood, short subject.
- Branching follows GitHub Flow: short-lived topic branches, every change
  lands on `main` through a pull request.
- No secrets in `values.yaml`: credentials come from sealed secrets or the
  cluster's secret store, never from this repository.

## Agent behavior notes

- Checkpoint git before any non-trivial change; a failing step is reverted
  and reported, never left half-done.
- Never push, never open PRs, never tag: anything involving a remote is the
  human's job.
- Never ship placeholders: no stubs, no TODOs, no commented-out logic.
