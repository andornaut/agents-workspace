# Agents Workspace

Agents Workspace coordinates Coordination Kit, Delivery Kit, Faramir and Workspace
Kit from their sibling checkouts. Tmux session names use the `agents` suffix, for
example `codex-agents`.

Across harnesses, group single-crew projects under Agents Workspace and
multi-crew projects under their own checkout's project wherever the harness
supports assigning conversations to projects. Every current project has one crew,
so all of them appear together on mobile: Claude sessions launch in the Agents
Workspace directory and then move to their own checkouts, and Codex sessions
launch in their checkouts but save the Agents Workspace directory as their
working directory. Run repository commands in the crew's registered checkout.

From a shell in tmux, run `npm exec -- workspace-kit pick` at the workspace
root to switch to a verified live conversation in any harness.

## Getting started

Install the pinned Node version from `.nvmrc`, run `npm ci`, and use
`npm run check` to verify the workspace configuration. `npm start` resumes every
existing session in its own harness and creates none; `npm start -- --harness claude`
starts or resumes a Claude session in each crew. `npm stop` stops every session
and pauses workspace wakes. Claude sessions launch with Remote Control.

Follow [Workspace Kit getting started](https://github.com/andornaut/workspace-kit/blob/v7.0.0/docs/guides/getting-started.md)
for setup and [Coordination Kit getting started](https://github.com/andornaut/coordination-kit/blob/v28.0.1/docs/guides/getting-started.md)
for crew setup.

## Releases

Set the work file's status to `done`, commit, push to `main` with Git, then run
`npm exec -- coordination-kit work close ID`, which waits for CI and closes the
work item. No project here has a deployment route, so the workspace runs no
Delivery Kit runner. The Delivery Kit package stays installed because Workspace Kit
requires it.
