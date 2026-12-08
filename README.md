# react-app-cicd

![CI](https://github.com/harisasghar63/react-app-cicd/actions/workflows/ci.yml/badge.svg)

A React (Vite) app with a full CI/CD pipeline: every merge to `main` is
tested, built into a Docker image, published to GitHub Container Registry
and deployed to a Linux VM, with no manual steps.

## Pipeline

```mermaid
flowchart LR
  PR[Pull request] --> T[test: lint, unit tests, build]
  M[Merge to main] --> T2[test] --> D[docker: build + push to GHCR] --> DEP[deploy: self-hosted runner on web01] --> S[smoke test]
```

| Job | Runs on | What it does |
|---|---|---|
| `test` | GitHub-hosted | `npm ci`, lint, Vitest unit tests, production build |
| `docker` | GitHub-hosted, `main` only | Multi-stage build, push tagged `:latest` and `:<commit-sha>` |
| `deploy` | Self-hosted runner on VM (`web01`) | Pull image by SHA, replace container, smoke test with retries |

![Pipeline run](docs/pipeline.png)

## Design decisions
- **Multi-stage Dockerfile.** Node builds the site; the final image is
  `nginx:alpine` with only static files, so it's small and has no build tools.
- **Images tagged by commit SHA.** Every deploy is traceable to a commit,
  and rolling back means running an older tag.
- **Self-hosted runner.** The VM is on a private network, so GitHub can't SSH
  in. The runner connects outbound to GitHub, so no inbound ports are opened.
  It runs as a dedicated `gh-runner` user, not root.
- **No marketplace actions in the deploy job.** Plain `docker login` with
  `--password-stdin`, so nothing is downloaded on the VM and the token never
  appears in logs. `docker logout` always runs afterwards.
- **Smoke test.** The job fails (and shows container logs) if the site doesn't
  answer after deploy.
- **PRs only run tests.** Images are built and deployed only from `main`.

## Run locally
```bash
npm ci
npm run dev        # http://localhost:5173
npm test
docker build -t react-app . && docker run -p 8080:80 react-app
```

## Rollback
```bash
docker rm -f react-app
docker run -d --name react-app --restart unless-stopped -p 8080:80 ghcr.io/harisasghar63/react-app-cicd:<older-sha>
```

![App](docs/app.png)
