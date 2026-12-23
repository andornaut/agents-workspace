# Agents Workspace

Agents Workspace coordinates the agent tools below. It runs on
[Workspace Kit](https://github.com/andornaut/workspace-kit),
[Delivery Kit](https://github.com/andornaut/delivery-kit) and
[Coordination Kit](https://github.com/andornaut/coordination-kit).

## Projects

| Project                                                           | Contents                                |
| ----------------------------------------------------------------- | --------------------------------------- |
| [Coordination Kit](https://github.com/andornaut/coordination-kit) | Crews, messages, wakes and work records |
| [Delivery Kit](https://github.com/andornaut/delivery-kit)         | Scheduled, gated delivery of each app   |
| [Faramir](https://github.com/andornaut/faramir)                   | A secrets broker for AI coding agents   |
| [Workspace Kit](https://github.com/andornaut/workspace-kit)       | Agent sessions in tmux                  |

## Get started

Clone the projects next to this checkout at the paths in
[`coordination-kit.json`](coordination-kit.json) and use the Node version in
`.nvmrc`.

```sh
npm ci --ignore-scripts && npm run prepare   # install, then set up the git hook
npm start -- --harness claude                # create each crew's session
npm start                                    # later: resume them
npm stop
npm run check                                # verify the configuration
```

Workspace Kit's
[getting started](https://github.com/andornaut/workspace-kit/blob/main/docs/guides/getting-started.md)
and [operations](https://github.com/andornaut/workspace-kit/blob/main/docs/guides/operations.md)
cover sessions.

## Delivery

No project here has a deployment route, so the workspace runs no Delivery Kit
runner; the package is installed because Workspace Kit requires it. Push to
`main` with Git, then
[close the work item](https://github.com/andornaut/coordination-kit/blob/main/docs/guides/standalone.md).
