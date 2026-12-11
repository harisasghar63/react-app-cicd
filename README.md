# React App CI/CD

A React 19 application built with Vite and automated through GitHub Actions. The project demonstrates a complete delivery workflow: linting and testing pull requests, building and publishing a Docker image, deploying to a staging runner, and manually promoting a tested image to production.

![Application preview](docs/app.png)

## Tech Stack

- React 19 and React DOM
- Vite 8
- Vitest and Testing Library
- Oxlint
- Docker and nginx
- GitHub Actions
- GitHub Container Registry (GHCR)

## Features

- Interactive React starter interface
- Component testing with Vitest and jsdom
- Fast local development with Vite hot module replacement
- Multi-stage Docker build for a small production image
- Automated staging deployment on pushes to `main`
- Commit-SHA-based image tags for traceable releases
- Manual production promotion workflow

## CI/CD Pipeline

![CI/CD pipeline](docs/pipeline.png)

### Continuous integration

The `ci` workflow runs for pull requests and pushes to `main`:

1. Install dependencies with `npm ci`
2. Run Oxlint
3. Run the Vitest test suite
4. Build the Vite application

### Staging deployment

After the CI checks pass on `main`, GitHub Actions builds and pushes two GHCR images:

- `ghcr.io/<owner>/<repository>:latest`
- `ghcr.io/<owner>/<repository>:<commit-sha>`

The workflow then runs on a self-hosted runner labeled `web01`, pulls the commit-SHA image, replaces the `react-app` container, and exposes it on port `8080`. A health check verifies `http://localhost:8080/` before the job completes.

### Production promotion

The `promote-to-production` workflow is started manually. It requires the commit SHA of an image already built by a green `main` run.

The workflow:

1. Uses the image tag supplied in the workflow input
2. Runs from the `web01` staging runner
3. Copies the image over SSH to `192.168.1.50` if it is not already present
4. Replaces the `react-app` container on the production host
5. Smoke-tests `http://192.168.1.50:8080/`

## Local Development

### Prerequisites

- Node.js 20 or later
- npm
- Docker (optional)

### Start the development server

```bash
npm ci
npm run dev
```

Vite prints the local URL in the terminal, typically `http://localhost:5173`.

### Available commands

```bash
npm run dev      # Start the Vite development server
npm run lint     # Run Oxlint
npm test         # Run the Vitest suite once
npm run build    # Create a production build in dist/
npm run preview  # Preview the production build locally
```

## Run with Docker

Build the image:

```bash
docker build -t react-app-cicd .
```

Run it locally:

```bash
docker run --rm -p 8080:80 react-app-cicd
```

Open `http://localhost:8080`.

The Docker image uses a two-stage build:

1. Node builds the Vite application into `dist/`
2. nginx serves the static files on port 80

## Repository Structure

```text
.
├── .github/workflows/       # CI, staging deployment, and promotion workflows
├── docs/                    # README images and project documentation assets
├── public/                  # Static public assets
├── src/
│   ├── App.jsx              # Main React component
│   ├── App.test.jsx         # Vitest component test
│   ├── App.css              # Component styles
│   └── main.jsx             # React application entry point
├── Dockerfile               # Multi-stage build and nginx runtime
├── package.json             # Scripts and dependencies
└── vite.config.js           # Vite and Vitest configuration
```

## Infrastructure Requirements

The workflows require the following infrastructure and repository configuration:

- GitHub Actions enabled for the repository
- A self-hosted runner registered with the `web01` label for staging
- Docker available on `web01`
- SSH access from `web01` to the production host as `gh-runner@192.168.1.50`
- Docker available on the production host
- Package read/write access to GitHub Container Registry
- Ports `8080` exposed on staging and production hosts
- Production host address `192.168.1.50` reachable over the private network

The deployment workflows use `GITHUB_TOKEN`; no Docker registry credentials need to be stored separately.

## Promoting a Release

1. Open **Actions** in GitHub.
2. Select **promote-to-production**.
3. Choose **Run workflow**.
4. Enter the commit SHA from a successful build on `main`.
5. Confirm the workflow; it copies and deploys the existing immutable image.
