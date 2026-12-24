# Contributing

[AGENTS.md](AGENTS.md) is the authoritative guide for this repository; this
file is a summary. It applies to human and agent contributors alike.

## Checks before opening a PR

```sh
helm lint charts/*/        # every chart lints clean
helm template charts/*/   # every chart renders without errors
```

- No plaintext secrets in the diff; no `latest` image tags.
- Every new value in `values.yaml` documented (purpose, default).

## Workflow

Branching follows [GitHub Flow](https://docs.github.com/en/get-started/using-github/github-flow):
short-lived topic branches, every change lands on `main` through a pull
request. Commit messages follow [Conventional Commits](https://www.conventionalcommits.org/en/v1.0.0/)
(`feat:`, `fix:`, `docs:`, `chore:`), one logical change per commit. Chart
versions follow SemVer; published versions are immutable.

## License

ISC — see [LICENSE](LICENSE).
