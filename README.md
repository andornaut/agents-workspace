# Agents Workspace

The Coordination Kit and Workspace Kit workspace of the agent tools.

## Projects

| Project                                                           | Contents                                |
| ----------------------------------------------------------------- | --------------------------------------- |
| [Coordination Kit](https://github.com/andornaut/coordination-kit) | Crews, messages, wakes and work records |
| [Delivery Kit](https://github.com/andornaut/delivery-kit)         | Scheduled, gated delivery of each app   |
| [Faramir](https://github.com/andornaut/faramir)                   | A secrets broker for AI coding agents   |
| [Workspace Kit](https://github.com/andornaut/workspace-kit)       | Agent sessions in tmux                  |

## Get started

Clone the projects beside this repository, install the Node version in `.nvmrc`,
then run `npm ci` and `npm start -- --harness claude`. Later,
`npm start` resumes the existing sessions, `npm stop` stops them and
`npm run check` verifies the configuration. Tmux session names end in `-agents`.

See Workspace Kit's
[getting started](https://github.com/andornaut/workspace-kit/blob/main/docs/guides/getting-started.md)
and [operations](https://github.com/andornaut/workspace-kit/blob/main/docs/guides/operations.md).

## Delivery

No project here has a deployment route, so the workspace runs no Delivery Kit
runner; the package is installed because Workspace Kit requires it. Push to
`main` with Git, then
[close the work item](https://github.com/andornaut/coordination-kit/blob/main/docs/guides/standalone.md).
