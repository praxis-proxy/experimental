# Praxis Experimental

[![FOSSA Status](https://app.fossa.com/api/projects/git%2Bgithub.com%2Fpraxis-proxy%2Fexperimental.svg?type=shield)](https://app.fossa.com/projects/git%2Bgithub.com%2Fpraxis-proxy%2Fexperimental?ref=badge_shield)

Experimental filters, features, and builds for Praxis.

The maintainers [plan to archive this repository] on January 4, 2027.
Existing experiments will remain available here. See [Contributing] to
request a feature or move an experiment to its destination project.

[plan to archive this repository]: https://github.com/praxis-proxy/experimental/issues/91
[Contributing]: CONTRIBUTING.md#features-and-experiments

## Development

Read [CONTRIBUTING.md](CONTRIBUTING.md) and [the development conventions](docs/conventions.md)
before making changes.

```console
make all
```

The repository enforces formatting, strict Rust and Clippy lints, tests,
documentation, dependency auditing, and supply-chain checks. See
[docs/development.md](docs/development.md) for prerequisites and individual
commands.

## Standalone authentication

[Manual JWT authentication](docs/manual-jwt.md) provides administrator-issued
credentials, per-user revocation and a private dashboard login callback.

## Demos

See [demos/README.md](demos/README.md) for the index of experimental demos.

## Media and Large Files

Do not commit videos or other large binary media to this repository. They bloat
the git history for everyone who clones or fetches, and git cannot compress
already-compressed formats like MP4.

Instead, upload media as GitHub artifacts (e.g. drag files into markdown editor
on the web, or use a release asset, or a workflow artifact) and link them from
the relevant documentation.

## License

[Apache-2.0](LICENSE)

[![FOSSA Status](https://app.fossa.com/api/projects/git%2Bgithub.com%2Fpraxis-proxy%2Fexperimental.svg?type=large)](https://app.fossa.com/projects/git%2Bgithub.com%2Fpraxis-proxy%2Fexperimental?ref=badge_large)
