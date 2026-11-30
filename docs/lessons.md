# Lessons from building this marketplace

Written for whoever builds the next one. Each lesson cost a failed attempt here.

## Layout

- A plugin in the same repo is a relative source: `"source": "./plugins/<name>"`. A plugin from another repo is pinned to a commit (see below).
- Leave `version` out of your own `plugin.json`. Then every commit is a new version, and updates arrive without bumping anything.
- Skills are called with the plugin's name in front: `/<plugin>:<skill>`.

## Skills that silently vanish

- A `description` that contains `": "` must be quoted in the YAML frontmatter. Unquoted, the frontmatter fails to parse and the skill is simply not loaded. `claude plugin validate` passes anyway.
- To see what a fresh session loads, run `claude -p "list your skills" --max-turns 1 --debug-file <path>`. The log names each plugin and skill and prints `Failed to parse YAML frontmatter` for a broken one.

## Third-party plugins

- Pin them to a reviewed commit: `{"source": "url", "url": "https://github.com/<owner>/<repo>.git", "sha": "<40 characters>"}`. Moving the pin is then a pull request someone reads.
- Use a `url` source with the https address, not `"source": "github"`. The `github` form clones over SSH on update, which fails on a machine without an SSH key for github.com ("Host key verification failed"). Only the first install falls back to https.
- Claude Code updates a plugin only when its version changes. If the third party's `plugin.json` carries a `version`, move the pin from release to release (`vX.Y.Z` tags). A pin moved to a later commit of the same version is ignored by `claude plugin update` and by auto-update; only uninstalling and installing again picks it up.

## Updates

- Auto-update is off by default for a third-party marketplace. Turn it on with `"autoUpdate": true` on the `extraKnownMarketplaces` entry.
- It runs only in an interactive session: after the first message, with a random delay of up to ten minutes. A `claude -p` run never triggers it. The session then says `Plugin updated … Run /reload-plugins to apply`.
- By hand: `claude plugin marketplace update <marketplace>`, then `claude plugin update <plugin>@<marketplace>`.

## Offering the plugins in a repo

- A repo's checked-in `.claude/settings.json` can name the marketplace and the plugins (`extraKnownMarketplaces`, `enabledPlugins`). Whoever opens a fresh checkout is asked once, after trusting the folder, to add and install them. Settings in the user's own file and the repo's file add up.

## Publishing

- Check the commit identity before the first push to a public repo. A work email in the history stays there; fixing it means rewriting history before anyone has cloned.
- Look through the history, not just the tree: a file copied in and generalized later is still in the first commit.
