# Project Template

> Start a new project with structure, CI, secret scanning and container builds already in place.

> [!WARNING]
> **Work in progress.** Only the baseline files exist so far. The API, the web app, the CI workflow and the deployment arrive in the next pull requests (see [Roadmap](#roadmap)).

## The problem

Every new project needs the same groundwork before the first feature: a repository layout, protection against leaked secrets, CI, container images and a deployment path. Doing it by hand each time is slow, and each project ends up slightly different.

## What it does

This repository is a GitHub template. A project created from it starts with:

- A secret scanner (gitleaks) that runs before every commit
- A `.env.example` that lists the configuration keys, without values
- A pull request template: what, why, how to test
- Working rules for Claude Code in `CLAUDE.md`

Planned: a minimal app that works end to end (Next.js, FastAPI and Postgres), CI on every pull request, and container images published to ghcr.io.

## Architecture

Planned layout:

```
apps/
  api/    FastAPI (Python 3.12), with a /health route that queries Postgres
  web/    Next.js (TypeScript), with a page that shows the API status
docs/     architecture diagram
```

The diagram will be added to `docs/` once the services exist.

## Security

- Secrets live only in `.env` (ignored by Git) and in the server's environment variables.
- gitleaks runs as a pre-commit hook and blocks commits that contain secrets.
- GitHub secret scanning and push protection are enabled on the repository.

## Tech stack

- **Next.js (TypeScript):** web front end
- **FastAPI (Python 3.12):** API
- **Postgres (`pgvector/pgvector` image):** database, ready for vector search
- **Docker Compose:** runs the whole stack with one command
- **GitHub Actions and ghcr.io:** CI and container images

## Running locally

Requires [pre-commit](https://pre-commit.com/#install).

```bash
pre-commit install
cp .env.example .env
```

The first commit takes a few minutes, while pre-commit builds gitleaks.

There are no services to run yet. `docker compose up` will start the stack once the API lands.

## Tests

No tests yet. They arrive together with the API and the web app.

## Roadmap

- [x] Baseline files: README, `.gitignore`, `.env.example`, gitleaks pre-commit hook, pull request template, `CLAUDE.md`
- [ ] API: FastAPI with `/health` querying Postgres, tests, Dockerfile, `docker-compose.yml`
- [ ] Web: Next.js page that shows the API status, lint, type check, Dockerfile
- [ ] CI: lint, type check and tests on every pull request; image build and publish to ghcr.io on merge to `main`
- [ ] Branch protection on `main`: pull request and green CI required
- [ ] Deployment from CI to the server

## License

[MIT](LICENSE)
