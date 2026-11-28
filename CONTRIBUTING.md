# Contributing to Docker Catalog

Docker Catalog is a set of self-contained Docker Compose stacks for local development: one directory per stack, each with a `compose.yaml` and a `.env.example`. The task runner is Make. This guide covers setup, branches, commits, pull requests and how to check your work.

## Prerequisites

- Docker Engine 24 or newer, with the Compose plugin (`docker compose version`)
- Node.js (for `npx prettier`)
- `lefthook` and `gitleaks` (`brew install lefthook gitleaks`)

## Setup

```bash
make install-hooks
make help
```

## Adding or changing a stack

- One directory per stack, named after the main service. A variant of a stack goes in a subdirectory (`postgresql/pgvector`).
- Every stack has a `compose.yaml` and a `.env.example`. Variable defaults live in the compose file, so `docker compose up` works without copying the example.
- Pin image tags unless the upstream project only publishes `latest`, and say so in the README when it does.
- Put optional UIs and extras behind a profile (`admin`, `cloki`, `mcp`) so the default command stays small.
- Use development credentials only. Never commit a real secret, and never commit a `.env` file.
- Add or update the stack's row in the README catalog in the same pull request.

The full list of conventions is in the [README](README.md#conventions).

## Branch naming

Branch from `main`. Never commit on `main`.

Branches are `<type>/<short-description>` in lowercase kebab-case, where `<type>` is a [Conventional Commits](https://www.conventionalcommits.org/) type: `feat/nats-cluster`, `fix/kafka-healthcheck`.

## Commits

Commit subjects are English and follow Conventional Commits. Lefthook rejects anything else:

```text
type(scope): subject
```

`type` is one of `feat`, `fix`, `chore`, `docs`, `refactor`, `test`, `build`, `ci`, `perf`, `style`, `revert`. `scope` is the stack directory when the change is about one stack (`postgresql`, `aws-emulator`). A breaking change, such as a major version bump that needs a fresh volume, uses `type(scope)!: subject`.

On every commit, Lefthook checks the commit author, runs Prettier on staged Markdown, YAML and JSON files, runs gitleaks (when installed) and checks the commit message. Do not skip hooks with `--no-verify`.

Check the commit author before the first commit: the address in `git config user.email` becomes public history. The pre-commit hook refuses a commit when no repository-local author is set, so a global address is never used by accident.

## Pull requests

Open the pull request against `main` with the template in [`.github/PULL_REQUEST_TEMPLATE.md`](.github/PULL_REQUEST_TEMPLATE.md), fill every section, and keep it English. CI must pass before merge. The owner reviews and merges.

## Verify before you finish

```bash
make validate       # every compose.yaml parses, as CI does
make docs-check     # Markdown, YAML and JSON formatting
make scan-secrets   # gitleaks over the tree and the history
```

For a stack you changed, also start it and check that its services become healthy:

```bash
cd <stack>
docker compose up -d --wait
docker compose ps
docker compose down -v
```

## Conduct and security

Everyone follows the [Code of Conduct](CODE_OF_CONDUCT.md). Report vulnerabilities privately, as [`SECURITY.md`](SECURITY.md) describes.
