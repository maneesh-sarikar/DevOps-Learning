# Setting Up a CI/CD Pipeline

**Date:** 18 Dec 2026  
**Focus:** Repository configuration, GitHub Actions, build/test jobs, deployment stages and environment controls

## CI/CD Fundamentals
- **Continuous Integration (CI):** automatically build and test changes after commits or pull requests.
- **Continuous Delivery:** keep a validated release ready for deployment, usually with an approval step.
- **Continuous Deployment:** automatically release every change that passes the required checks.
- Pipeline flow: **commit → checkout → restore dependencies → build → test → publish artifact → deploy**.

## Repository Setup
- GitHub Actions workflow definitions live in `.github/workflows/`.
- A YAML workflow defines triggers (`on`), jobs, runners, steps and dependencies.
- Use pull requests for verification and a protected default branch for release changes.
- The course demonstration uses a C#/.NET API; the workflow below is a study example, not a claim of a completed deployment.

## Example: Build and Test a .NET Application

Save as `.github/workflows/ci-cd.yml` in a **.NET project repository** (not in a notes-only repository):

```yaml
name: .NET CI

on:
  push:
    branches: [main]
  pull_request:
    branches: [main]

permissions:
  contents: read

jobs:
  build-test:
    runs-on: ubuntu-latest
    steps:
      - name: Checkout source
        uses: actions/checkout@v4
      - name: Install .NET SDK
        uses: actions/setup-dotnet@v4
        with:
          dotnet-version: '8.0.x'
      - name: Restore dependencies
        run: dotnet restore
      - name: Build
        run: dotnet build --no-restore --configuration Release
      - name: Run tests
        run: dotnet test --no-build --configuration Release
      - name: Publish application
        run: dotnet publish --no-build --configuration Release --output ./publish
      - name: Upload build artifact
        uses: actions/upload-artifact@v4
        with:
          name: application
          path: ./publish/
```

**Adapt before running:** ensure the repository has a compatible .NET solution/project and tests; select the SDK version required by that project.

## Build, Test and Artifacts
- **Build stage:** restores dependencies, compiles code and catches compilation errors.
- **Test stage:** runs automated checks; a failing command stops the job by default.
- **Artifact:** packaged output shared between jobs. Upload in the build job and download in the deployment job.
- Check Actions logs step by step; a green workflow means configured checks passed, not necessarily that production is healthy.

## Deployment Jobs and Dependencies
- GitHub Actions jobs run independently by default. Set `needs: build-test` so deployment waits for a successful build/test job.
- For a separate deploy job, use `actions/download-artifact@v4` with `name: application` and the same workflow run.
- Add `environment: staging` or `environment: production` to use environment-scoped protections.
- A production deployment also needs a real target and a deployment command; artifact download alone is **not** deployment.

## Environments and Security
- Separate development, staging and production settings.
- Configure GitHub Environments for required reviewers, branch restrictions and environment-specific secrets where available.
- Do not hardcode credentials in YAML. Prefer short-lived cloud credentials via OIDC when supported.
- Limit workflow token permissions and avoid deploying untrusted pull-request code with privileged secrets.
- For rollback, retain a known-good release artifact and define a redeployment procedure.

## Other CI/CD Platforms
- **GitHub Actions:** YAML workflows under `.github/workflows/`, GitHub-hosted or self-hosted runners.
- **Azure DevOps Pipelines:** YAML pipelines, agents, stages and deployment environments.
- **GitLab CI/CD:** `.gitlab-ci.yml`, jobs, stages, runners and environment settings.
- **Jenkins:** customizable pipelines and plugins; requires more operational maintenance when self-hosted.

## Verification Checklist
- [ ] Workflow file is in the correct folder and YAML parses successfully.
- [ ] Push or pull request triggers a run in the repository's Actions tab.
- [ ] Restore, build and tests succeed; failed steps show useful logs.
- [ ] Artifact is uploaded and can be downloaded in a downstream job.
- [ ] Deployment job uses `needs` and targets the intended environment.
- [ ] Secrets, approvals and rollback steps are defined before production release.

**Key takeaway:** A reliable pipeline is assembled incrementally: first validate builds, then tests and artifacts, then add controlled deployment with explicit job dependencies.
