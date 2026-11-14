First of all, see https://github.com/ivanov-gv/agents/tree/main/plugins/agents/docs/cicd

# CI vs CD

CI and CD are two different pipelines that never run together or trigger one another.

CI is for Devs - runs PR checks, builds, and preparations to create a deployable Artifact.
CD is for Ops - deploys an Artifact to an environment.

## CI

- Never runs on a push to a non-default branch.
- Never deploys anything anywhere. May only build and push an Artifact.
- In PRs, is diff-aware - runs only necessary checks.
- Each job has a test-only version for dry runs, which never pushes any Artifact to permanent storage. May use services like ttl.sh.
- May have an approval gate to avoid wasting compute time.

## CD

- Runs only on a default branch commit, tag, or release.
- Only deploys Artifacts to environments. An Artifact is assumed to be well-tested and prepared for deployment by CI.
- Every deployed Artifact must have a version that uniquely matches it to the source commit or release.

# Environments

Currently, we only have GitHub Pages as a Dev environment, with no staging, pre-prod, or prod environments.

## Dev

- Is a GitHub Pages environment available at https://ivanov-gv.github.io/cg-map/
- CI workflow - runs on every commit to the default branch, builds the page with `actions/upload-pages-artifact`
- CD workflow - runs on the `page_build` event, deploys the page with `actions/deploy-pages`

## Pull request

Every PR triggers a CI workflow for pull request checks. It:
- Should not take more than 5 minutes to run and must never take more than 7 minutes.
- Must be diff-aware. There is no point in running full E2E tests if only docs were changed.

# Development

Separate workflows, one per concern (PR checks, Artifact build, etc.), one per project. Do not build one workflow for the whole CI or CD.

All pipelines must be tested before their release. There are several tools for that:
- `rhysd/actionlint` linter - for checking the syntax of .yaml files
- Local test run with `nektos/act` - for logical checks in a local environment
- GitHub test run via `workflow_dispatch` - for checking GitHub environment settings, including vars and secrets