# The standard of capikit

What is the same in every tool of the family, so that who knows one already knows the others.

Each repository follows this page. Its own `AGENTS.md` says only what is particular to it, and when
the two do not agree, the difference has a reason written there.

## The tools

| Tool | Takes care of | Runs on | Port |
|---|---|---|---|
| **capiops** | many servers, over SSH | your own computer, or a server for a team | 7070 |
| **capibox** | the containers of one server, with domains and HTTPS | the server | 7171 |
| **capiflow** | workflows, tables, small apps and the assistant | the server, or a capibox | 7272 |
| **capiscreen** | the pages of a program, put together from blocks | your own computer | 7373 |

- Each one works alone, and completes the others.
- They talk only through their APIs, with a key that a person gives. None reads the files or the
  database of another, and the one inside does not know the one outside.
- Something new goes in the tool whose job it is. When two could have it, the one that needs it to
  work alone has it.
- What belongs to the business of one user is never in a tool. It is a workflow, a module, a template
  or a program of its own.

## The parts

| For | Use |
|---|---|
| The program | Go, one binary that needs nothing else (`CGO_ENABLED=0`) |
| Commands and settings | `cobra` and `viper` |
| API | `chi` |
| Database | `bun`, with SQLite inside the program |
| Log | `log/slog` |
| Terminal | the libraries of [Charm](https://charm.land): Bubble Tea, Lip Gloss and Huh |
| Panel | SvelteKit, Tailwind and shadcn-svelte, built with Bun and carried in the binary |
| Signatures | `minisign` |

Do not take another part for the same job, and do not leave one out because a tool is small. Node, npm
and npx are not used, not even in CI. A new library has a permissive licence (MIT, BSD, Apache-2.0,
ISC, MPL-2.0), is looked after and has a fixed version. Look for a proven one before writing your own.

### What the tools share

The code that is the same in all of them is in libraries, one repository for one subject. A tool imports
each in a fixed version, as any other library.

| Repository | Has |
|---|---|
| [release](https://github.com/capikit/release) | signed releases: find, check, install, undo, and a service that updates itself |
| [auth](https://github.com/capikit/auth) | passwords, and the tokens of sessions and API keys |
| [vault](https://github.com/capikit/vault) | secrets sealed in the database |
| [netguard](https://github.com/capikit/netguard) | the way out to addresses that people choose |
| [containers](https://github.com/capikit/containers) | a client for the engine that runs containers |
| [wallcron](https://github.com/capikit/wallcron) | schedules by the clock on the wall |
| [assistant](https://github.com/capikit/assistant) | the loop of an AI assistant, and the providers of its models |
| [checks](https://github.com/capikit/checks) | the commands that check a change: coverage, private data and licences |

- Look there before writing one of these. What it lacks is a pull request there, not a copy here.
- Code goes there when two tools have the same, it changes little, and a fault in it would have to be
  corrected in each of them. What still changes every week stays in its tool.
- A new subject is a new repository. One library imports another only when it needs it to do its job.
- It knows no tool: names, prefixes and settings are given to it. It imports nothing of a tool.
- A tool takes a new version when it suits it. A correction of security, at once.

## Commands

- The command can be shorter than the name of the tool: `cops` is the one of capiops. Folders, service
  and variables have the whole name.
- The form is **thing, then verb**: `capibox container list`, `cops host create`.
- The verbs are the same for everything: `list`, `show`, `create`, `edit`, `delete`. The only short
  forms are `ls` and `rm`.
- Changing a value is always `edit`. There is no command for one field.
- What is not a value has a verb that says what it does: `run`, `stop`, `restart`, `logs`.
- What is about everything stands alone, at the top. `status` says where the command acts and how
  things are. In capibox and capiflow, `apply`, `diff`, `export` and `explain` are about files; in
  capiops, `run` and `lint` are about tasks.
- `login`, `use` and `logout` are for the tool of another computer, and `--context` is for one command.
  `local` is this computer. In capiops it is where one starts, with no login.
- What installs and looks after the server of this machine is under `local`: `capibox local install`.
  In capiops it is under `server`, because there `local` already means working without one.
- `--project` says which project.
- A command that deletes asks first, and has `--yes` for scripts.
- Nobody waits in front of a still terminal: what takes a while has a spinner, a bar when the size is
  known, and a line of what ended. In a pipe or in a log there is only plain text.

## Settings

- The order is: option of the command, environment, file, default.
- Variables start with the name of the tool: `CAPIOPS_`, `CAPIBOX_`, `CAPIFLOW_`.
- Nothing private is written in the file of settings, in the log or in an answer.

## Files

YAML, short, with the same names as the API and the commands. A mistake is refused with the line, what
is wrong and what to write. A password never goes in a file: the file names a secret.

## API

- One way in: the commands, the panel, the files and the assistant all use it. A new feature is in
  every one of them in the same change.
- Everything is under `/api/v1`, with `Authorization: Bearer`. Keys start with `cops_`, `cbx_` or
  `cfl_`, are shown once and are kept only as a hash.
- `GET /api/v1/health` says that it is alive, and `GET /api/v1/reference` lists every route.
- A list is a plain array. An error is `{"error": {"code", "message"}}`, with `field` or `resource`
  when there is one.
- The roles go up in this order: viewer, operator, editor, admin, owner. A tool may leave out those
  that it does not need.
- An AI agent connects at `/api/v1/mcp`, a route of the API like the others, and signs in with OAuth in
  the browser. Only the addresses that OAuth itself fixes, `/.well-known/...`, are outside of it. In a
  tool that also works without a server, the `mcp` command does the same over stdin and stdout.

## Panel

- The one of capibox is the model. What is the same is copied from it, not made again.
- It works on a computer (1280 px) and on a phone (390 px), in the dark and in the light theme. A
  screen that cannot be used on a phone is a bug.
- What opens over a page is a centered dialog, which fills the screen on a phone. Nothing slides in
  from the right, except the assistant, which lies over the page.
- The colors are gray graphite with one caramel accent. Green only says that something worked.
- The controls are those of shadcn-svelte, never the plain ones of the browser. A target has 40 px.

## Mascot

Every tool uses the capybara that is in `brand/` of capibox. It is never drawn again, by hand or by
code: the icons and the poses are made from those files, and `brand/README.md` says how. A new picture
is compared with the one it replaces and is approved before it comes in.

## Languages

| What | Language |
|---|---|
| Code, comments, commits, pull requests, commands and logs | English |
| The panel | English, Portuguese and Spanish, chosen by the person |
| `README.md` | English, Portuguese and Spanish in one file, changed together, with the same examples |
| The other pages of `docs/` | English |

Write in short sentences with common words. No jargon, no selling, and no names of other products,
except where one is the subject.

## A repository

- Its name says what it does, and is never the name of a product of somebody else. The `README.md` may
  say which products it works with, and that it is not made by them.
- `README.md`: what it is, why it exists, how to install it and the first steps.
- `AGENTS.md`: what is particular to it, for people and AI agents. `CLAUDE.md` only points to it.
- `docs/`: one page for each subject, with `development.md` (how to change it) and `internals.md`
  (how the parts fit).
- `Makefile`: the same names everywhere: `build`, `test`, `cover`, `e2e`, `check`, `release`,
  `sign-release`. No target deletes files.
- `cmd/`: where each program starts. `internal/`: its code, that nobody outside can import.
- `pkg/`: only when there is something that other people can import, such as `pkg/sdk`, to write
  modules or plugins of that tool. It imports nothing of `internal/`, and a change there does not
  break who already uses it. Each tool has its own: none of them imports the one of another. What all of
  them need is in [the libraries](#what-the-tools-share).
- `deploy/install.sh`, `SECURITY.md`, `LICENSE` (Apache-2.0) and `VERSION`.

A change corrects the docs, the help of the commands and the pictures it touches, in the same pull
request.

### What is never in a public repository

- Keys, passwords, names, e-mails, home folders, and addresses of real servers. Examples use `Ana`,
  `ana@example.com`, `example.com` and `192.0.2.10`.
- Who asked for something, or what a person said or likes. A rule is written as a rule:

  | Instead of | Write |
  |---|---|
  | "The maintainer said to always use the mascot" | "Every tool uses the mascot in `brand/`" |
  | "He does not like panels on the right" | "What opens over a page is a centered dialog" |

- A weakness that is not corrected yet. See `SECURITY.md` of each repository.

## Tests

- A fix has a test that fails without it. A feature has tests of its rules, one through the API, and
  one in a browser when it has a screen.
- Tests run at least 85% of the Go statements that a change adds or edits, and the total does not go
  down.
- Who writes a change also reviews it for security, and the pull request says what was looked at.
- Nothing is delivered with "not checked" written in it: check it, or say why it cannot be done.

## Changes and releases

- `main` only takes pull requests that pass the checks. A branch is short, has one subject, and is
  deleted after the merge.
- Messages follow [Conventional Commits](https://www.conventionalcommits.org), and the body says why.
- A release is a pull request that only raises `VERSION`. GitHub builds it and publishes a pre-release.
  Who has the release key builds the same files, compares them and signs. Installers and servers take
  only what is signed.
- Before 1.0.0, versions are 0.1.x. What servers keep stays good from the first release on: a change
  in the database is a new migration that keeps the data.
