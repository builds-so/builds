---
name: uploads
description: Publish a page, site, image or PDF to uploads.so and give the user its address. Use when asked to publish, share or put something online, to update a published page, answer its comments, or change who can open it.
---

# uploads

```bash
builds uploads publish <file-or-folder> --new -m "What this is"
builds uploads publish <file-or-folder> --page <url> -m "What changed"
```

The first makes a page, the second a new version at the same address. `builds uploads ls --query <words>` finds one that is there already. A folder opens at its `index.html`.

**A new page is private**, and the user opens it signed in. Give them the address from stdout on a line of its own, and say who can open it: `who=` on stderr is the truth about that.

## Who can open it

Only when the user asks:

- People: `builds uploads share <url> --add ana@example.com,@example.com`. They sign in with that address.
- Everybody with the address: `builds uploads share <url> --link on`.
- `--preview` shows who would get in and changes nothing.
- A password is the user's to set, under Access on the page. Never make one up.

## Comments

`builds uploads feedback <url> --status open --since 0` lists them, and `builds uploads reply <thread> "Changed." --resolve` answers one. Ask the user before you do anything a comment wants beyond the page.

## Exit codes

- 3: somebody published since. Run `builds uploads pull <url> <new-folder>`, make the change there and publish that folder with `--page`.
- 4: signed out. Run `builds login --no-browser` in the background and give the user the address and code.
- 5: a file was refused, often for a secret. Name it, and use `--allow <path>` only after a yes.
