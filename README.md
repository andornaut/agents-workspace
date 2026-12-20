# Dev Workspace

Dev Workspace coordinates Ansible Control, Faramir, GitHub Config Drift, MRS,
and Wyoming STT Bridge from their sibling checkouts. Session names use the
`dev` suffix, for example `codex-dev`. Delivery is disabled. Delivery Kit is
installed as a Workspace Kit peer dependency.

Use the Dev Workspace project in the Codex client to group related
conversations. Each role keeps its registered checkout when it starts,
resumes, or hands off.

## Getting started

Install the pinned Node version from `.nvmrc`, run `npm ci`, and use
`npm run check` to verify the workspace configuration. Register role bindings
before using `npm start` to start or resume the workspace's sessions.
Use `npm stop` to stop them.

Follow [Workspace Kit getting started](https://github.com/andornaut/workspace-kit/blob/v2.3.0/docs/guides/getting-started.md)
for setup and [Coordination Kit getting started](https://github.com/andornaut/coordination-kit/blob/v24.2.1/docs/guides/getting-started.md)
for role registration.
