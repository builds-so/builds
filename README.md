# builds

One plugin for all .so apps, for Claude Code, Codex and Antigravity. It has a skill for each app, and each works through the `builds` command.

| Skill | What it does |
| --- | --- |
| `/builds:uploads` | Publishes a page, a site, an image or a PDF, private until you share it |
| `/builds:issues` | Claims the next issue, works it and writes down what was done |
| `/builds:searches` | Finds what your company has written down |
| `/builds:shares` | Finds posts on X that are taking off, with a reply for you to post |
| `/builds:builds` | Says where you are signed in, and finds the right app |

In Codex they begin with a dollar sign, such as `$builds:uploads`. You can also just ask, such as "publish this folder".

The command comes from `curl -fsSL https://builds.so/install.sh | sh`, on macOS and Linux. `builds login` signs your machine in, and the skill does that with you the first time.

The plugin holds text alone: no server, no hook and no key. Questions go to hello@builds.so.
