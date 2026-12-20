# Contributing

Thank you for your interest in contributing! Start by
reading the [development conventions]. Submissions that
do not follow the conventions will be rejected.

[development conventions]: docs/conventions.md

## Features and Experiments

For questions or early ideas, use [Praxis Discussions]. To request a feature,
open an issue in the [Praxis repository] where the feature belongs. Describe
what you need and why. Follow the [proposal process] if maintainers request
a written proposal.

As the [archive notice] explains, existing experiments will remain here.
To continue one, follow the destination project's [experimental PR process].
Preserve the original Git authorship when migrating the commits.

[Praxis Discussions]: https://github.com/orgs/praxis-proxy/discussions
[Praxis repository]: https://github.com/orgs/praxis-proxy/repositories
[proposal process]: https://github.com/praxis-proxy/enhancements/blob/main/docs/process.md
[archive notice]: https://github.com/praxis-proxy/experimental/issues/91
[experimental PR process]: https://github.com/praxis-proxy/enhancements/blob/main/docs/pr-review.md#experimental-prs

## Getting Started

1. Fork the repository and clone your fork
2. Install pre-commit hooks: `make setup-hooks`
3. Build and test: `make build && make test`
4. Run every gate locally before pushing: `make all`

Requirements are listed in [docs/development.md].

[docs/development.md]: docs/development.md

## Picking Up an Issue

Before starting work here, check the issue's milestone, project board and
priority. See [Picking Up Work] for when you can take an issue yourself.

[Picking Up Work]: docs/development.md#picking-up-work

## Pull Request Gates

CI checks these requirements when a PR is ready for review.

- A maximum added lines count of production code (tests, docs, examples excluded)
- A `Signed-off-by` trailer on every commit (`git commit -s`)
- Cryptographically signed commits (GPG or SSH)
- Human authorship: commits authored or signed-off by tools are rejected
- Conventional commit subjects (`type(scope): summary`, ≤72 chars)

See the [PR conventions] section for details and override labels.

[PR conventions]: docs/conventions.md#pull-request-conventions
