# Agents Workspace

Agents Workspace coordinates the agent tools below and runs on
[Workspace Kit](https://github.com/andornaut/workspace-kit) and
[Coordination Kit](https://github.com/andornaut/coordination-kit).

| You want                                                         | Install                                |
| ---------------------------------------------------------------- | -------------------------------------- |
| One project whose agents track work, messages and decisions      | Coordination Kit                       |
| Several projects run together, with their agent sessions in tmux | **Coordination Kit and Workspace Kit** |
| Scheduled, checked delivery as well                              | add Delivery Kit to either             |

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
make check                                   # lint Markdown, formatting and shell scripts in containers
```

Workspace Kit's
[getting started](https://github.com/andornaut/workspace-kit/blob/main/docs/guides/getting-started.md)
and [operations](https://github.com/andornaut/workspace-kit/blob/main/docs/guides/operations.md)
cover sessions.
