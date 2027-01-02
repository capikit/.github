<div align="center">

<img src="https://raw.githubusercontent.com/capikit/capibox/main/docs/images/logo.png" width="120" alt="The head of a capybara, the mascot of the capikit tools">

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
| [capiscreen](https://github.com/capikit/capiscreen) | Pages for a program in any language, put together from blocks by people and AI agents | your computer |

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
| [assistant](https://github.com/capikit/assistant) | The loop of an AI assistant in a Go program, and the providers of its models |
| [checks](https://github.com/capikit/checks) | Commands that check a repository before a change goes in |

- **One problem, one repository.** Import only what you need.
- **Built on proven libraries**, instead of doing their work again.
- **Before 1.0**, a name can still change from one version to the next.
