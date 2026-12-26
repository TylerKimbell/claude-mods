# claude-mods

A public marketplace of Claude Code mods: one folder per mod under `mods/`, listed in `.claude-plugin/marketplace.json`.

- **At the start of a session,** load the `unslop` skill before your first reply, where it is installed. Apply it to everything a person reads: replies, the text a mod shows, docs, PR text, and commit messages.
- **Setting up a machine** ("install the mods", "set this laptop up"): follow `SETUP.md`. Its step 2 says where the `claude` command is when it is not on PATH.
- **Adding a mod:** follow "Add a mod to the marketplace" in `README.md`.
- **Before a commit,** run `claude plugin validate mods/<name>` and `claude plugin test mods/<name>` on each mod you changed.
- **A mod that draws in the band above the prompt** passes the draw down (`await next(e)`, drawn with its own rows), or every mod beneath it disappears.

## Change together

| When this changes | Also update, in the same change |
|---|---|
| A mod's behavior | `version` in its `.claude-plugin/plugin.json`, and its README, `README.md` row, and `marketplace.json` description where they describe the behavior |
| A mod is added, renamed, or removed | Its `marketplace.json` entry, its `README.md` row, and its step in `SETUP.md` |
| A mod's status line entry or band row | The install order and final check in `SETUP.md` |
| A mod adapted from another author's code | The credit in `NOTICE` and the list of changes in the mod's README |
