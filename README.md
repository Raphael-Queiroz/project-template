# Project Template

> Start a new project with structure, CI, secret scanning and container builds already in place.

> [!WARNING]
> **Work in progress.** The API and the database run locally. The web app, the CI workflow and the deployment arrive in the next pull requests (see [Roadmap](#roadmap)).

## The problem

Every new project needs the same groundwork before the first feature: a repository layout, protection against leaked secrets, CI, container images and a deployment path. Doing it by hand each time is slow, and each project ends up slightly different.

## What it does

This repository is a GitHub template. A project created from it starts with:

- A secret scanner (gitleaks) that runs before every commit
- A `.env.example` that lists the configuration keys, without values
- A pull request template: what, why, how to test
- Working rules for Claude Code in `CLAUDE.md`
- A FastAPI service with a `/health` route that queries Postgres, started with one command

Planned: a Next.js page that shows the API status, CI on every pull request, and container images published to ghcr.io.

## Architecture

```
apps/
  api/    FastAPI (Python 3.12), with a /health route that queries Postgres
  web/    Next.js (TypeScript), with a page that shows the API status (planned)
docs/     architecture diagram (planned)
docker-compose.yml    API and Postgres
```

`GET /health` runs `SELECT 1` on Postgres. It answers `200` when the database responds and `503` when it does not.

The diagram will be added to `docs/` once all services exist.

## Security

- Secrets live only in `.env` (ignored by Git) and in the server's environment variables.
- gitleaks runs as a pre-commit hook and blocks commits that contain secrets.
- GitHub secret scanning and push protection are enabled on the repository.

## Tech stack

- **Next.js (TypeScript):** web front end
- **FastAPI (Python 3.12):** API
- **Postgres (`pgvector/pgvector` image):** database, ready for vector search
- **uv:** Python dependencies, locked in `uv.lock`
- **Docker Compose:** runs the whole stack with one command
- **GitHub Actions and ghcr.io:** CI and container images

## Running locally

Requires [Docker](https://docs.docker.com/get-docker/) and [pre-commit](https://pre-commit.com/#install).

```bash
pre-commit install
cp .env.example .env
```

The first commit takes a few minutes, while pre-commit builds gitleaks.

Fill in the values in `.env`, then start the API and the database:

```bash
docker compose up --build
```

Check that the API reaches the database:

```bash
curl http://localhost:8000/health
```

The answer is `{"status":"ok","database":"ok"}`.

## Tests

The API tests need [uv](https://docs.astral.sh/uv/). They do not need a running database.

```bash
cd apps/api
uv run ruff check .
uv run ruff format --check .
uv run pytest
```

## Roadmap

- [x] Baseline files: README, `.gitignore`, `.env.example`, gitleaks pre-commit hook, pull request template, `CLAUDE.md`
- [x] API: FastAPI with `/health` querying Postgres, tests, Dockerfile, `docker-compose.yml`
- [ ] Web: Next.js page that shows the API status, lint, type check, Dockerfile
- [ ] CI: lint, type check and tests on every pull request; image build and publish to ghcr.io on merge to `main`
- [ ] Branch protection on `main`: pull request and green CI required
- [ ] Deployment from CI to the server

## License

[MIT](LICENSE)
