First of all, see https://github.com/ivanov-gv/agents/tree/main/plugins/agents/docs/cicd

# CI vs CD

CI and CD are two different pipelines that never run together or trigger one another.

CI is for Devs - runs PR checks, builds, and preparations to create a deployable Artifact.
CD is for Ops - deploys an Artifact to an environment.

## CI

- Never runs on a push to a non-default branch.
- Never deploys anything anywhere. May only build and push an Artifact.
- In PRs, is diff-aware - runs only necessary checks.
- Each job has a test-only version for dry runs, which never pushes any Artifact to permanent storage. May use services
  like ttl.sh.
- May have an approval gate to avoid wasting compute time.

A nightly run checks everything on the default branch. It is paused for now and it runs only when dispatched by hand.

## CD

- Runs only on a default branch commit, tag, or release.
- Only deploys Artifacts to environments. An Artifact is assumed to be well-tested and prepared for deployment by CI.
- Every deployed Artifact must have a version that uniquely matches it to the source commit or release.
- A test run may take its Artifact through a moving tag (such as dev), because it deploys only to throwaway destinations
  like ttl.sh. It must log the commit it got. Real environments are deployed only by a version tied to one commit.

# Environments

Currently, we only have GitHub Pages as a Dev environment, with no staging, pre-prod, or prod environments.

Each real deployment leaves one deployment record. Test runs and helper jobs use their environment without recording a
deployment.

## Dev

- Is a GitHub Pages environment available at https://ivanov-gv.github.io/cg-map/
- CI workflow - runs on every commit to the default branch, builds the page with `actions/upload-pages-artifact`
- CD workflow - deploys the page with `actions/deploy-pages`

## Pull request

Every PR triggers a CI workflow for pull request checks. It:

- Should not take more than 5 minutes to run and must never take more than 7 minutes. The 5/7-minute budget runs from
  approval to the final check, including time spent waiting for runners. Nightly runs
  and PRs waiting for CD test runs are exempt. Keep selections narrow rather than raising the limit: a change to the
  root Makefile runs only the checks that use it.
- Must be diff-aware. There is no point in running full E2E tests if only docs were changed.
- A PR that changes CI/CD proves it in the same run. Each changed CI workflow runs once, in test-run mode, and changed
  CD workflows are dispatched as test runs against the newest dev Artifact.
- No CI/CD change reaches the default branch unproved. Every changed path must show in a branch run's logs; a green
  check that skipped it is not proof.

# Development

Separate workflows, one per concern (PR checks, Artifact build, etc.), one per project. Do not build one workflow for
the whole CI or CD.

All pipelines must be tested before their release. There are several tools for that:

- `rhysd/actionlint` linter - for checking the syntax of .yaml files
- Local test run with `nektos/act` - for logical checks in a local environment
- GitHub test run via `workflow_dispatch` - for checking GitHub environment settings, including vars and secrets