# Agents Workspace

Agents Workspace coordinates Coordination Kit, Delivery Kit, Faramir and Workspace
Kit from their sibling checkouts. Session names use the `agents` suffix, for example
`codex-agents`.

Across harnesses, group single-role projects under Agents Workspace and
multi-role projects under their own checkout's project wherever the harness
supports assigning conversations to projects. Codex and Claude sessions start in
the Agents Workspace directory so that the coordinator and all current projects
appear together on mobile. Each Claude session then moves to its own checkout.
Run repository commands with the role's registered
checkout as the working directory.

From a shell in tmux, run `npm exec -- workspace-kit pick` at the workspace
root to switch to a verified live conversation in any harness.

## Getting started

Install the pinned Node version from `.nvmrc`, run `npm ci`, and use
`npm run check` to verify the workspace configuration. Register role bindings
before using `npm start` to start or resume the workspace's sessions.
Use `npm stop` to stop them. Claude sessions launch with Remote Control; a live
session gets it at its next restart.

Follow [Workspace Kit getting started](https://github.com/andornaut/workspace-kit/blob/v2.9.1/docs/guides/getting-started.md)
for setup and [Coordination Kit getting started](https://github.com/andornaut/coordination-kit/blob/v24.7.0/docs/guides/getting-started.md)
for role registration.

## Releases

Push with Git, then run `npm exec -- coordination-kit work verify ID`, which waits
for CI and closes the work item. No project here has a deployment route, so the
workspace runs no Delivery Kit runner. Workspace Kit requires the installed package.
