<div align="center">

<img src="https://raw.githubusercontent.com/capikit/capivaraflow/main/docs/images/logo.png" width="120" alt="A capybara, the mascot of capivaraflow">

# capikit

### Serious infrastructure. Friendly capybaras.

**Ready-made kits for building Go apps.**

</div>

Every app needs some code that is hard to get right and is the same each time, like signing people in. Each kit here solves one of these problems, so you write only what makes your app yours.

- **One problem, one repository.** Import only the kits you need.
- **Independent.** A kit does not need the others.
- **Built on proven libraries**, instead of doing their work again.

## Kits

| Kit | What it does | Status |
|---|---|---|
| `auth` | Sign-in, sessions and permissions | planned, the first one |

## capivaraflow

The first app that lives here. Automations, small apps and infrastructure in one program you run on your own Linux server. An AI assistant builds with you on a visual canvas, from blocks that are already tested, and you can open any step and change it yourself.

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
