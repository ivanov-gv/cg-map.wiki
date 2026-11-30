# Some rules to follow

Follow the docs and use the skills from https://github.com/ivanov-gv/agents.
See [plugins/agents](https://github.com/ivanov-gv/agents/tree/main/plugins/agents#readme).

Manual testing is a must:

- Run locally to test the changes on your current device.
- Run with HTTPS certificates on the LAN to test on other devices.
- Use `cloudflared` for previews available from the internet. See https://try.cloudflare.com/.

# Structure

This is a monorepo of loosely connected projects.

1. packages/contracts - defines published and versioned contracts for each project
2. /data - data sources for map
3. packages/map-core - map rendering
4. apps/core-demo - preview for map rendering
5. apps/web - the user-facing map app
6. apps/editor - for internal use
7. services/backend - the backend part
8. services/transit-relay - a real-time transport relay for direct use by the apps

Also:

- /docs
- /tests - for e2e tests across projects
- /platform - tools for powering the development process: linters, Git hooks, helpers for CI and CD, etc.

# Projects

## packages/contracts

Defines contracts for all projects' APIs and published entities.

## /data

Contains all objects and data to be rendered on the map, along with data sources and automated correctness checks.

## packages/map-core

The map renderer, which defines how the map looks in all other apps.

## apps/

All apps of the cg-map project.

### apps/core-demo

Preview of the map-core renderer.

### apps/web

The user-facing app. It uses map-core as its renderer without any changes. The map and its objects appear exactly as in
the core-demo preview.

It adds UI components on top of the map for additional functionality.

See pages with the `UI---3.Web*` prefix.

### apps/editor

An internal app for editing Data. It uses map-core as its renderer without any changes. The map and its objects appear
exactly as in the core-demo preview.

It adds UI components on top of the map for additional functionality.

Every edit to any layer becomes immediately visible in the preview and appears exactly as it would in apps/core-demo
and apps/web.

See pages with the `UI---4.Editor*` prefix.
