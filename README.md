# Agents Workspace

Agents Workspace coordinates the agent tools below and runs on
[Coordination Kit](https://github.com/andornaut/coordination-kit).

| You want                                                    | Install          |
| ----------------------------------------------------------- | ---------------- |
| Agents that track work, messages and decisions, run in tmux | Coordination Kit |
| Scheduled, checked delivery as well                         | add Delivery Kit |

## Projects

| Project                                                           | Contents                                                      |
| ----------------------------------------------------------------- | ------------------------------------------------------------- |
| [Coordination Kit](https://github.com/andornaut/coordination-kit) | Agent sessions in tmux, roles, messages, wakes and work items |
| [Delivery Kit](https://github.com/andornaut/delivery-kit)         | Scheduled, gated delivery of each app                         |
| [Faramir](https://github.com/andornaut/faramir)                   | A secrets broker for AI coding agents                         |
| [Workspace Kit](https://github.com/andornaut/workspace-kit)       | Superseded by Coordination Kit 34.0.0                         |

## Get started

Clone the projects next to this checkout at the paths in
[`coordination-kit.json`](coordination-kit.json) and use the Node version in
`.nvmrc`.

```sh
npm ci --ignore-scripts && npm run prepare   # install, then set up the git hook
npm start -- --harness claude                # create a session for each role
npm start                                    # later: resume them
npm stop
npm run check                                # verify the configuration
make check                                   # lint Markdown, formatting and shell scripts in containers
```

Coordination Kit's
[getting started](https://github.com/andornaut/coordination-kit/blob/main/docs/guides/getting-started.md)
and [running sessions](https://github.com/andornaut/coordination-kit/blob/main/docs/guides/run-sessions.md)
cover sessions.
