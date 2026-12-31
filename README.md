# builds

One plugin for all .so apps, for Claude Code, Codex and Antigravity. It has a skill for each app, and each works through the `builds` command.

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

Antigravity:

```sh
agy plugin install https://github.com/builds-so/builds
```

Then start your agent and type the name, and what you want:

- Claude Code: `/builds`
- Codex, with the `builds` command: run `builds skill install --global` once, then `$builds`
- Codex, with the plugin alone: `$builds:builds`
- Antigravity: `/builds:builds`

Codex asks to allow the network at the first `builds` command. Say yes: it talks to builds.so and its apps.

### Updates

- Claude Code: `claude plugin marketplace update builds-so && claude plugin update builds@builds-so`, then start it again. Or switch on auto-update for builds-so under Marketplaces in `/plugin`.
- Codex brings a new version in when it starts.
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

In Codex they begin with a dollar sign, such as `$builds:uploads`. You can also just ask, such as "publish this folder".

The command comes from `curl -fsSL https://builds.so/install.sh | sh`, on macOS and Linux. `builds login` signs your machine in, and the skill does that with you the first time.

The plugin holds text alone: no server, no hook and no key. Questions go to hello@builds.so.
