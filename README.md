# space-template

What the main's folder is given: the rules that tell the main how to behave,
the `new-space` and `new-viewer` skills, and the files a new space or a new
viewer starts from. Hrdle fetches
this repository's newest tag, so changing how the main behaves or how a space
is made is a tag here, not a Hrdle release.

## Layout

`template.json` is the manifest:

- `version` - this template's version. It must match the tag (`v0.1.0` is `0.1.0`)
- `runtime` - the contract between Hrdle and what this template relies on: how
  a space is started, what it is handed (`c.env.DB`, the environment), how it
  is served, and the terminal the rules tell the main to look through (runtime
  1 is herdr, 2 is Rex). Raise it only when that contract changes. A Hrdle that does not know a
  runtime skips the tag and keeps the newest one it does know. Viewers are not
  part of it: the `new-viewer` skill asks the server whether it opens them, so
  a Hrdle without them still gets the rest of a tag
- `managed` - files Hrdle keeps up to date in the main's folder, rewritten
  whenever they differ. `to` must stay under `.claude/`
- `initial` - files written once, when missing, and then left to the person
- `partials` - text shared by several files, inserted where `{{name}}` appears
- `samples` - sample spaces, written into `spaces/<name>/` once per space and
  never again: deleted, a sample stays deleted, and a newer version of it does
  not overwrite what the person made of it. A space of that name that is
  already there is left alone. Hrdle records what it placed in
  `.<binary>/samples.json`
- `greeting` - a file whose text is sent to the main when it starts in a
  folder with no conversation yet, so its first reply shows what it does. The
  chat leaves that prompt out and shows only the reply

The folders here are not named `.claude`: a checkout of this repository would
otherwise load them as its own rules and skills.

## Placeholders

Filled in by Hrdle when it writes a file:

| | |
|---|---|
| `{{product}}` | The product's name |
| `{{binary}}` | Its command name |
| `{{server}}` | Where this machine's server is reached |
| `{{version}}`, `{{runtime}}` | From `template.json` |
| `{{contract}}` | `partials/contract.md` |
| `{{viewer_contract}}` | `partials/viewer-contract.md` |

## Releasing

1. Change the files, and `version` in `template.json`
2. Tag it: `git tag v<version> && git push --tags`

Every Hrdle with the main switched on picks it up within a day, and rewrites
the managed files. Spaces already made are not changed; a space records the
`version` it started from in its `space.json`.
