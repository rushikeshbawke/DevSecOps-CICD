# GitHub Actions workflow guide

This directory contains reusable GitHub Actions workflows plus the top-level `DevSecOps Pipeline`. The pipeline demonstrates a shift-left approach: source-quality and security checks run before container artifacts are built or delivered.

## Run the pipeline

Open **Actions → DevSecOps Pipeline → Run workflow** for a manual run, or push a commit/branch/tag that matches the configured triggers.

The pipeline starts automatically for:

- Pull requests
- Pushes to `main` or `master`
- Tags matching `v*`
- Manual `workflow_dispatch` runs

## Workflow responsibilities

| Workflow | Purpose | Tools/checks | Result |
| --- | --- | --- | --- |
| `devsecops.yml` | Orchestrates all jobs and delivery conditions | Reusable workflow calls | Controls ordering, publishing, and deployment |
| `code-quality.yml` | Validates source and repeatable tests | `gofmt`, `go vet`, Go tests, ESLint, Vitest, Vite build | Blocks image build on failure |
| `sast.yml` | Performs static application security testing | GitHub CodeQL for Go and JavaScript/TypeScript | Uploads code scanning findings |
| `dependency-scan.yml` | Performs software composition analysis | `govulncheck` and `npm audit --audit-level=high` | Reports vulnerable dependencies |
| `sonar-scan.yml` | Checks software quality and project policy | SonarQube scanner and quality gate | Skips when not configured; otherwise waits for gate |
| `dast.yml` | Performs dynamic application security testing | OWASP ZAP passive baseline | Skips pull requests and missing targets |
| `docker-build.yml` | Creates deployable application artifacts | Docker multi-stage builds and `docker save` | Produces one backend and one frontend image |
| `docker-scan.yml` | Scans the built runtime artifacts | Trivy | Blocks fixable high/critical findings |
| `docker-push.yml` | Publishes passing artifacts | Docker login and `docker push` | Publishes SHA-tagged images to Docker Hub |

## Job dependencies

The quality, SAST, dependency, SonarQube, and DAST workflows start independently. Backend and frontend work inside `code-quality.yml` also run as separate jobs.

```text
quality ─────┐
sast ────────┤
dependency ──┼─> docker-build -> docker-scan -> docker-push -> deploy
sonar ───────┤
dast ────────┘
```

Container build waits for all five security/quality inputs. This makes the Docker build a delivery gate rather than a best-effort check. Docker push waits for the image scan, and laptop deployment waits for the publish job.

## What each stage verifies

### Code quality and unit tests

`gofmt -l .` verifies that Go source follows standard formatting. `go vet ./...` identifies suspicious constructs that may indicate bugs. `go test ./...` executes Go tests. The frontend runs ESLint, Vitest, and a Vite production build.

These checks catch correctness and maintainability failures before security scanning or artifact publication.

### SAST

CodeQL scans source code for Go and JavaScript/TypeScript vulnerabilities. Go is built in manual mode so CodeQL can observe the build, while JavaScript/TypeScript uses build mode `none`.

SAST is useful for finding patterns that cannot be proven by unit tests, such as unsafe data flows and insecure API usage. It does not prove that all application behavior is secure.

### Dependency scanning

`govulncheck` consults the Go vulnerability database and analyzes the Go module graph and relevant code. `npm audit --audit-level=high` fails for npm findings at high or critical severity.

This is software composition analysis (SCA): it checks third-party code, which is part of the shipped application, rather than first-party source.

### Container image scanning

Trivy scans both image archives for operating-system and library vulnerabilities. The workflow reports `HIGH,CRITICAL` findings and ignores findings marked as unfixed. It fails with exit code `1` when a fixable high or critical finding remains.

Consequently, Trivy output is a policy gate, not merely an informational report:

- Fixable HIGH/CRITICAL finding: fail
- LOW/MEDIUM finding: report but do not fail
- HIGH/CRITICAL finding marked unfixed: ignored by this policy

Organizations with stronger risk requirements can remove `ignore-unfixed: true`, scan all severities, and add an exception policy.

### DAST

When `DAST_TARGET_URL` is configured, ZAP sends passive baseline requests to the running staging application. DAST finds risks visible over HTTP, such as missing or unsafe headers and exposed application behavior.

The target must be a staging/test system. Pull requests intentionally skip external-target scans to reduce risk and avoid exposing test credentials or internal endpoints from untrusted branches.

### SonarQube

When `SONAR_HOST_URL` is configured, the Sonar scanner analyzes `backend` and `frontend/src`, excludes test files, and waits up to 300 seconds for the configured quality gate.

It evaluates project-level quality policy such as bugs, vulnerabilities, code smells, duplication, and coverage where coverage data is available. It does not upload test coverage unless coverage reporting is added to the pipeline.

## Optional configuration

Add repository variables/secrets under **Settings → Secrets and variables → Actions**:

| Name | Type | Required for |
| --- | --- | --- |
| `SONAR_HOST_URL` | Variable | SonarQube analysis |
| `SONAR_TOKEN` | Secret | SonarQube authentication |
| `DAST_TARGET_URL` | Variable | ZAP staging scan |
| `DOCKERHUB_USERNAME` | Secret | Docker Hub publish/deploy |
| `DOCKERHUB_TOKEN` | Secret | Docker Hub login/push |
| `POSTGRES_PASSWORD` | Secret | Laptop deployment database |

Both optional scan jobs report a skip when their configuration is absent:

- Sonar: skipped if `SONAR_HOST_URL` is empty
- ZAP: skipped if `DAST_TARGET_URL` is empty or the event is a pull request

GitHub Actions also has permissions for packages/security results:

- CodeQL uses `security-events: write`
- Reusable jobs generally use read-only repository access
- Docker publishing uses Docker Hub credentials; `GITHUB_TOKEN` is not used for Docker Hub

## Publishing and deployment conditions

Publishing is limited to non-pull-request events for `main`, `master`, or `v*` tags:

- Push to `main` or `master`: publish + laptop deployment
- Tag matching `v*`: publish only
- Pull request: build and scan, but do not publish or deploy
- Manual run: build and scan; publishing/deployment depend on the selected ref matching the publish conditions

Published names use the commit SHA:

```text
<DOCKERHUB_USERNAME>/devsecops-backend:<GITHUB_SHA>
<DOCKERHUB_USERNAME>/devsecops-frontend:<GITHUB_SHA>
```

The pipeline currently does not publish `latest` or semantic-version tags even for version tags. The deploy job pulls the exact SHA-tagged image from Docker Hub.

The laptop deployment job runs on a runner labeled `self-hosted, linux, x64`, after Docker Hub publishing succeeds. It uses `docker compose -f docker-compose.deploy.yml pull backend frontend` and recreates the services without rebuilding local images.

## Pipeline artifacts

The Docker build uploads an artifact containing:

- `backend.tar`
- `frontend.tar`

It is named `container-images-<run-id>-<run-attempt>`. The scan and publish jobs download the same artifact. Artifacts remain available for one day.

This handoff ensures that the exact images scanned are the images published, rather than rebuilding them independently between jobs.

## Failure and troubleshooting

Check the failed job and its first failing step:

- Formatting failure: run `gofmt -w .` in `backend/`
- Go test/vet failure: run `go vet ./...` and `go test ./...`
- Frontend lint/test/build failure: run the npm scripts in `frontend/`
- Dependency failure: review the advisory and upgrade or pin/replace the affected package
- CodeQL failure: open the Security → Code scanning results for the commit
- Trivy failure: inspect fix availability, upgrade the package/base image, or document a reviewed exception
- Sonar failure: inspect the quality gate status and configure coverage or rules deliberately
- ZAP failure: verify the staging URL is reachable and review the passive scan findings
- Docker publish failure: verify Docker Hub secrets and account permissions
- Deployment failure: verify runner labels, runner connectivity, Docker access, Compose environment variables, and PostgreSQL health

## Self-hosted runner

`docker-compose.runner.yml` defines an ephemeral repository runner. It mounts the Docker socket, which grants the runner container Docker daemon access. Use a dedicated runner for trusted workflows and restrict repository permissions.

Before starting the runner, set `RUNNER_PAT`:

```powershell
$env:RUNNER_PAT = "<GitHub runner registration token>"
docker compose -f docker-compose.runner.yml up -d
```

The compose file is configured for repository scope and the `devsecops-cicd-laptop` name. Store the PAT as a shell environment variable or secret manager value; never commit it.
