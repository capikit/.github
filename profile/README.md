<div align="center">

<img src="https://raw.githubusercontent.com/capikit/capivaraflow/main/docs/images/logo.png" width="120" alt="A capybara, the mascot of capivaraflow">

# capikit

### Serious infrastructure. Friendly capybaras.

**Tools for your own servers, and the Go libraries they are made of.**

</div>

## Tools

| Tool | What it does | Runs on |
|---|---|---|
| [capiops](https://github.com/capikit/capiops) | Looks after many Linux servers over SSH, with nothing installed on them | your own computer, or a server for a team |
| [capibox](https://github.com/capikit/capibox) | Runs the containers of a server, with domains and HTTPS | the server |
| [capiflow](https://github.com/capikit/capiflow) | Workflows, tables, small apps, and an assistant that builds them with you | the server, or a capibox |

- **Each one works alone**, and completes the others: capiops prepares the servers, capibox keeps the programs running on them, and capiflow does the work that repeats.
- **One program to install.** Each is a single binary, with commands, a panel in the browser and an API.
- **Learn one, know the others.** They follow [the same standard](https://github.com/capikit/.github/blob/main/STANDARD.md).

They are still before 1.0: they work and are tested, and things may still change. The README of each one says how to install it.

## Libraries

Some code is hard to get right and is the same in every program, like keeping a password. Each library here solves one of these problems for a Go program, and our own tools use them.

| Library | What it does |
|---|---|
| [release](https://github.com/capikit/release) | Signed releases on GitHub: find, check, install, undo and update by themselves |
| [auth](https://github.com/capikit/auth) | Passwords, and the tokens of sessions and API keys |
| [vault](https://github.com/capikit/vault) | Seals the secrets that a program keeps in its database |
| [netguard](https://github.com/capikit/netguard) | Keeps connections to addresses that people choose out of the server and its private network |
| [containers](https://github.com/capikit/containers) | A small client for the engine that runs containers on a machine |
| [wallcron](https://github.com/capikit/wallcron) | Cron schedules by the clock on the wall, also on a machine that goes to sleep |
| [checks](https://github.com/capikit/checks) | Commands that check a repository before a change goes in |

- **One problem, one repository.** Import only what you need.
- **Built on proven libraries**, instead of doing their work again.
- **Before 1.0**, a name can still change from one version to the next.

## capivaraflow

Automations, small apps and infrastructure in one program you run on your own Linux server. An AI assistant builds with you on a visual canvas, from blocks that are already tested, and you can open any step and change it yourself.

[![The capivaraflow editor, with a workflow on the canvas](https://raw.githubusercontent.com/capikit/capivaraflow/main/docs/images/editor.png)](https://github.com/capikit/capivaraflow)

- **Automations** that start on a schedule, a webhook, a form or a git push
- **Apps and data**: pages made of blocks, over tables of your own
- **Infrastructure**: containers and domains with automatic HTTPS, without installing Docker

Install it on a server with systemd (amd64 or arm64):

```bash
curl -fsSL https://raw.githubusercontent.com/capikit/capivaraflow/main/deploy/install.sh | sudo sh -s -- --server
```

It is in beta (v0.x): it works and it is tested, and things may still change before v1.

[Get started](https://github.com/capikit/capivaraflow#readme) · [Documentation](https://github.com/capikit/capivaraflow/tree/main/docs) · [Releases](https://github.com/capikit/capivaraflow/releases) · [Report a security problem](https://github.com/capikit/capivaraflow/security/policy)

The README is also in [Portuguese](https://github.com/capikit/capivaraflow#português) and [Spanish](https://github.com/capikit/capivaraflow#español). capivaraflow is under the Apache-2.0 license.
