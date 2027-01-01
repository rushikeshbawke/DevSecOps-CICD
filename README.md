# DevSecOps CI/CD DevBoard

DevBoard is a full-stack task-management application used to demonstrate a practical DevSecOps delivery pipeline.

- **Frontend:** React 18, Vite, ESLint, and Vitest
- **Backend:** Go, Gin, and PostgreSQL
- **Observability:** OpenTelemetry tracing and OTLP export
- **Containers:** Docker multi-stage builds
- **Delivery:** GitHub Actions, Docker Hub, and a self-hosted laptop runner

The repository includes application tests and a GitHub Actions pipeline that checks code quality, analyzes source, audits dependencies, builds and scans container images, publishes verified images, and deploys the application to a laptop runner.

## Architecture

```text
Browser
  |
  v
React frontend (Nginx)
  |
  v
Go/Gin REST API
  |
  v
PostgreSQL
```

The frontend calls the backend through the Nginx/Vite configuration. The backend exposes project and task CRUD endpoints, connects to PostgreSQL with `POSTGRES_URL`, and creates OpenTelemetry spans for HTTP requests and database operations.

## Repository layout

| Path | Purpose |
| --- | --- |
| `frontend/` | React UI, components, Vitest tests, Vite configuration, and Nginx runtime configuration |
| `backend/` | Go API, PostgreSQL integration, OpenTelemetry setup, and Go tests |
| `init/postgres/` | PostgreSQL schema and seed data |
| `docker-compose.deploy.yml` | Backend, frontend, and PostgreSQL deployment on the target host |
| `docker-compose.runner.yml` | Ephemeral GitHub Actions self-hosted runner |
| `.github/workflows/` | Reusable CI jobs and the top-level pipeline |
| `.env.example` | Example values for local/container configuration |

## Run locally

### Backend and frontend

Requirements:

- Go 1.27 or newer
- Node.js 26 and npm
- A running PostgreSQL database

Initialize dependencies and run the tests:

```powershell
cd backend
go mod download
go test ./...
go vet ./...

cd ..\frontend
npm ci
npm run lint
npm test
npm run build
```

Start PostgreSQL with a local instance or container, create the schema from `init/postgres/01_schema.sql`, and optionally seed it with `02_seed.sql`. Then run:

```powershell
cd backend
$env:POSTGRES_URL = "postgres://devboard:devboard@localhost:5432/devboard?sslmode=disable"
$env:PORT = "8080"
go run .

cd ..\frontend
npm run dev
```

The frontend development server uses the Vite proxy configuration to reach the backend. The REST API is also available directly on port `8080` when started as configured.

## Container deployment

Copy and configure the deployment environment, then provide the image tag and credentials:

```powershell
$env:POSTGRES_PASSWORD = "<database-password>"
$env:DOCKERHUB_USERNAME = "<dockerhub-user>"
$env:IMAGE_TAG = "<image-tag>"
$env:FRONTEND_HOST_PORT = "3000"

docker compose -f docker-compose.deploy.yml pull backend frontend
docker compose -f docker-compose.deploy.yml up -d --no-build --remove-orphans
```

The deployment binds PostgreSQL only inside the Compose network. The backend is published on `127.0.0.1:8081` and the frontend on `127.0.0.1:3000` by default. Do not expose the stack publicly without a reverse proxy, TLS, authentication, and appropriate network controls.

## GitHub Actions pipeline

The main pipeline is [devsecops.yml](.github/workflows/devsecops.yml). It runs on pull requests, pushes to `main` or `master`, version tags matching `v*`, and manual `workflow_dispatch` runs.

### Prepare the self-hosted runner host

The laptop deployment job uses a Docker-based self-hosted runner. On its Ubuntu or Debian host, install Docker Engine and the Compose plugin before starting the runner:

```bash
sudo bash scripts/install-runner-dependencies.sh
docker compose -f docker-compose.runner.yml up -d
```

The script installs Docker Engine, Docker CLI, Buildx, and Docker Compose from Docker's official APT repository. It does not configure runner registration credentials; set `RUNNER_PAT` as described in `docker-compose.runner.yml` before starting the runner. GitHub-hosted CI jobs continue to install their Go and Node versions through their workflow setup actions.

```text
Code quality  ─┐
SAST          ─┼─> Docker build -> Docker image scan -> Docker Hub publish -> laptop deployment
Dependencies  ─┤
SonarQube     ─┤  (optional)
DAST          ─┘  (optional)
```

The quality, SAST, dependency, SonarQube, and DAST jobs begin independently. Container build and later delivery jobs start only after the required quality and security jobs complete successfully.

| Stage | Tool | Purpose | Failure behavior |
| --- | --- | --- | --- |
| Code quality | `gofmt`, `go vet`, Go test | Checks Go formatting and suspicious constructs, and runs backend tests | Fails on formatting, vet, or test errors |
| Frontend quality | ESLint, Vitest, Vite | Checks JavaScript/React quality, runs frontend tests, and verifies the production build | Fails on lint, test, or build errors |
| SAST | GitHub CodeQL | Finds source-code vulnerabilities and suspicious data flows in Go and JavaScript/TypeScript | Uploads findings and fails according to workflow/analyzer status |
| SCA/dependency scan | `govulncheck`, `npm audit` | Finds known vulnerabilities in Go modules and npm dependencies | Fails on the configured npm severity threshold; Go vulncheck reports findings |
| Software quality | SonarQube | Measures bugs, code smells, coverage, duplication, and quality gate status | Optional; waits for the quality gate and fails if it fails |
| DAST | OWASP ZAP baseline | Sends passive HTTP requests to a running application and identifies observable risks | Optional; fail action is enabled |
| Container build | Docker | Builds reproducible backend and frontend images and saves them as workflow artifacts | Fails if either image cannot be built |
| Container scan | Trivy | Finds OS/package vulnerabilities in both built images | Fails on fixable `HIGH` or `CRITICAL` findings |
| Publishing | Docker login and `docker push` | Publishes SHA-tagged backend and frontend images to Docker Hub | Runs only on qualifying branch/tag events |
| Deployment | Docker Compose on a self-hosted runner | Pulls and starts the SHA-tagged application on the laptop | Runs after publish on pushes to `main` or `master` |

### Test and scan types

- **Unit tests** verify individual Go and frontend functions/components.
- **Static analysis (SAST)** analyzes source code without executing the application.
- **Software composition analysis (SCA)** checks third-party source dependencies against vulnerability databases.
- **Container/image scanning** checks operating-system packages and libraries inside the built runtime artifacts.
- **Dynamic analysis (DAST)** tests an already-running HTTP application.
- **Quality gate** combines SonarQube rules and project thresholds instead of relying only on compilation.

Pull requests run quality, security analysis, scans, and image builds, but do not publish or deploy. External DAST is also skipped for pull requests, even if it is configured.

## Optional pipeline configuration

Configure repository variables and secrets under **Settings → Secrets and variables → Actions**.

| Name | Type | Purpose |
| --- | --- | --- |
| `SONAR_HOST_URL` | Variable | Enables SonarQube; example: `https://sonarqube.example.com` |
| `SONAR_TOKEN` | Secret | Authenticates the SonarQube analysis |
| `DAST_TARGET_URL` | Variable | Staging application URL for OWASP ZAP |
| `DOCKERHUB_USERNAME` | Secret | Docker Hub account/organization that receives images |
| `DOCKERHUB_TOKEN` | Secret | Docker Hub access token used for login and push |
| `POSTGRES_PASSWORD` | Secret | Database password used by the laptop deployment |

SonarQube is skipped when its configuration is absent. DAST runs after deployment on `main` or `master` only when `DAST_TARGET_URL` is set; otherwise the DAST job is skipped. Set it to an HTTP(S) URL reachable from the self-hosted runner and the ZAP action container. `localhost` inside a container refers to that container, and the deployment currently binds its frontend port to host loopback only.

Docker Hub publishing requires Actions permissions and a valid Docker Hub token. `GITHUB_TOKEN` is not used for Docker Hub.

## Deployment conditions

| Event | Quality/security/build/scan | Docker Hub publish | Laptop deploy |
| --- | --- | --- | --- |
| Pull request | Yes | No | No |
| Push to `main`/`master` | Yes | Yes | Yes |
| Tag `v*` | Yes | Yes | No |
| Manual workflow dispatch | Yes | No unless dispatch SHA matches a qualifying branch/tag | No |

On branch pushes, the pipeline publishes:

```text
<DOCKERHUB_USERNAME>/devsecops-backend:<git-sha>
<DOCKERHUB_USERNAME>/devsecops-frontend:<git-sha>
```

The deployment runner uses the same SHA tag. Add immutable tags or a release promotion policy if the organization requires separate build, staging, and production versions.

## Run a pipeline step locally

```powershell
cd backend
gofmt -l .
go vet ./...
go test ./...
go run golang.org/x/vuln/cmd/govulncheck@latest ./...

cd ..\frontend
npm ci
npm run lint
npm test
npm run build
npm audit --audit-level=high

docker build -t devsecops-backend:local backend
docker build -t devsecops-frontend:local frontend
```

For the container scan, install Trivy and run the equivalent threshold:

```powershell
trivy image --severity HIGH,CRITICAL --ignore-unfixed --exit-code 1 devsecops-backend:local
trivy image --severity HIGH,CRITICAL --ignore-unfixed --exit-code 1 devsecops-frontend:local
```

## Security and operations notes

- Trivy ignores unfixed vulnerabilities in the configured gate. Review the ignored findings before a release.
- Dependency scans should be paired with an update policy; a passing audit can still become stale as new advisories appear.
- Keep Docker Hub tokens, database passwords, SonarQube tokens, and self-hosted runner credentials outside source control.
- Use least-privilege runner permissions and restrict who can approve or modify workflows.
- The workflow does not currently add `latest` or semantic-version tags, despite tags and branch names; the deployment depends on the commit SHA.
- A public deployment needs TLS, an ingress/firewall policy, database backups, secret rotation, and monitoring/alerting.
- A production path should add signed/provenance-pinned artifacts, policy checks, release approvals, rollback procedures, and environment-specific configuration.
