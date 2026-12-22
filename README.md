# Dev Workspace

Dev Workspace coordinates AI Maintainer, Ansible Control, Coordination Kit,
Delivery Kit, Faramir, GitHub Config Drift, MRS, Workspace Kit and Wyoming STT
Bridge from their sibling checkouts. Session names use the `dev` suffix, for
example `codex-dev`. Workspace Kit manages the Delivery Kit runner. The three kits
and Dev Workspace have no delivery configuration. The other checkouts use
one-off-only delivery without a scheduled cron or a deployment route.

Across harnesses, group single-role projects under Dev Workspace and
multi-role projects under their own checkout's project wherever the harness
supports assigning conversations to projects. Codex and Claude sessions start in
the Dev Workspace directory so that the coordinator and all current projects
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

Follow [Workspace Kit getting started](https://github.com/andornaut/workspace-kit/blob/v2.8.1/docs/guides/getting-started.md)
for setup and [Coordination Kit getting started](https://github.com/andornaut/coordination-kit/blob/v24.6.0/docs/guides/getting-started.md)
for role registration.

## One-off delivery

Run `npm exec -- delivery-kit status` to inspect the runner and project delivery
state. With explicit operator authorization, use
`npm exec -- delivery-kit delivery ship APP --key KEY` to gate the current local
HEAD of a configured project, push it and watch its CI. Reuse the key to retrieve
the same request receipt.
