# kocsiscs/skills

A Claude Code plugin marketplace: the skills (and later other plugins) I use across my repos.

| Name | What it is |
|---|---|
| `kocsiscs` | The marketplace. Add it once: `claude plugin marketplace add kocsiscs/skills` |
| `kocsiscs-skills` | The plugin with my skills. Install: `claude plugin install kocsiscs-skills@kocsiscs` |

| `mattpocock-skills` | [Matt Pocock's skills](https://github.com/mattpocock/skills), pinned to one commit. Install: `claude plugin install mattpocock-skills@kocsiscs` |

Skills are called with the plugin's name in front: `/kocsiscs-skills:<skill>`, `/mattpocock-skills:<skill>`.

Matt's plugin does not follow his repo: it stays on the `sha` in `.claude-plugin/marketplace.json`. To take a newer version, read what changed (`https://github.com/mattpocock/skills/compare/<old>...<new>`), then move the `sha` in a pull request.
