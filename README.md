# builds

One plugin for all .so apps, for Claude Code, Codex, Grok Build and Antigravity. It has a skill for each app, and each works through the `builds` command.

## Install

Put the line for your agent into a terminal.

Claude Code (2.1.292 or later):

```sh
claude plugin install builds --marketplace builds-so/builds
```

Codex:

```sh
codex plugin marketplace add builds-so/builds && codex plugin add builds@builds-so
```

Grok Build:

```sh
grok plugin install builds-so/builds --trust
```

Antigravity:

```sh
agy plugin install https://github.com/builds-so/builds
```

Then start your agent and type the name, and what you want:

- Claude Code: `/builds`
- Codex: `$builds:builds`
- Grok Build and Antigravity: `/builds:builds`

Codex asks before a `builds` command may use the network. Say yes, best for all commands that begin with `builds`: they talk to builds.so and its apps. `codex exec` can't ask, so give it the network with `--sandbox workspace-write -c sandbox_workspace_write.network_access=true`. For shares, add `--add-dir ~/.config/shares`, where it keeps its sign-in.

### Updates

- Claude Code: `claude plugin marketplace update builds-so && claude plugin update builds@builds-so`, then start it again. Or switch on auto-update for builds-so under Marketplaces in `/plugin`.
- Codex brings a new version in when it starts.
- Grok Build: `grok plugin update builds`, then start it again.
- Antigravity: run the install line again.

## The skills

| Skill | What it does |
| --- | --- |
| `/builds:uploads` | Publishes a page, a site, an image or a PDF, private until you share it |
| `/builds:issues` | Claims the next issue, works it and writes down what was done |
| `/builds:searches` | Finds what your company has written down |
| `/builds:shares` | Finds posts on X that are taking off, with a reply for you to post |
| `/builds:answers` | Reads how your site does in search and AI answers, and what to do next |
| `/builds answers-5128c0a1` | Does the piece of work behind a code that an app gave you, up to a pull request or the new version of a page |
| `/builds:builds` | Says where you are signed in, and finds the right app |

In Codex they begin with a dollar sign, such as `$builds:uploads`. You can also just ask, such as "publish this folder". Codex goes by the names of the skills alone, so name the app there, such as "publish this folder on uploads". If Grok Build says that `/builds` names more than one skill, type `/builds:builds`.

The plugin works through the `builds` command. The first time, the skill asks you, installs it on macOS and Linux with `curl -fsSL https://builds.so/install.sh | sh -s -- --no-skills`, and signs your machine in with `builds login`. Without `--no-skills` that line also writes the same skills into your home, for agents that have no plugin.

## What it runs and sends

- The plugin is text and its picture: no server, no hook and no key. Your agent runs the `builds` command, and the installer above if the command is missing and you say yes.
- The command talks to builds.so and its apps, signed in as you. It sends what you ask for, such as the files of a page you publish or the words you search for.
- Most of the skills bring something back from your apps, such as an issue, a comment or a page. Your agent reads it, and so may whoever makes your agent.
- What we keep and for how long: https://builds.so/privacy

Questions go to hello@builds.so.
