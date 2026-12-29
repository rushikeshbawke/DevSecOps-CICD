# DevSecOps GitHub Actions

Run the complete pipeline from **Actions → DevSecOps Pipeline → Run workflow**, or let it run on pull requests and pushes to `main`/`master`. Version tags matching `v*` also run the pipeline.

`devsecops.yml` orchestrates reusable workflows:

| Workflow | Checks |
| --- | --- |
| `code-quality.yml` | Go formatting, `go vet`, Go tests, frontend lint, tests, and build |
| `sast.yml` | CodeQL analysis for Go and JavaScript/TypeScript |
| `dependency-scan.yml` | `govulncheck` and `npm audit` (high and critical) |
| `sonar-scan.yml` | SonarQube analysis and quality gate, when configured |
| `dast.yml` | OWASP ZAP passive baseline scan, when configured |
| `docker-build.yml` | Builds backend and frontend images with public base images |
| `docker-scan.yml` | Fails on fixable high/critical Trivy findings |
| `docker-push.yml` | Publishes passing images to GHCR |

## Optional configuration

Add these under **Repository Settings → Secrets and variables → Actions**:

- Variable `SONAR_HOST_URL` and secret `SONAR_TOKEN` enable SonarQube. The project key defaults to the repository name.
- Variable `DAST_TARGET_URL` enables ZAP. Set it to a staging environment URL, not production. Pull requests intentionally skip external-target scans.

Without those optional settings, the corresponding scan steps report that they were skipped. CodeQL, Go/npm dependency checks, and image scanning remain part of the pipeline.

On pushes to `main` or `master`, scanned images are pushed to `ghcr.io/<owner>/<repository>-backend` and `ghcr.io/<owner>/<repository>-frontend` with `latest` and commit-SHA tags. Version tags (`v*`) additionally publish the matching version tag. The workflow uses the built-in `GITHUB_TOKEN`; ensure Actions has permission to write packages and adjust package visibility in GitHub as needed.

Publishing images to GHCR is the delivery step provided here. A runtime deployment (for example, Kubernetes, a cloud app service, or a VM) needs a deployment target and credentials, which are not present in this repository.
