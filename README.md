# GTNH agent skills

Shared skills for coding agents working on GTNH mods, packaged as a Claude Code plugin marketplace.

| Skill | Use it for | Tool |
| --- | --- | --- |
| `ingame-check` | Seeing a change work in a running client, screenshots | [MarionetteNH](https://github.com/GTNewHorizons/MarionetteNH) |
| `integration-test` | Recipes, multiblocks and regressions that CI should keep checking | [Horizon-QA](https://github.com/GTNewHorizons/Horizon-QA) |

Anything made with these still has to follow the [GTNH AI Policy](https://github.com/GTNewHorizons/GTNH-Dev-Doc/blob/master/AI_POLICY.md).

## Install

For yourself, in Claude Code:

```text
/plugin marketplace add GTNewHorizons/gtnh-agent-skills
/plugin install gtnh-testing@gtnh
```

For everyone working on a mod, commit this as `.claude/settings.json` in its repo:

```json
{
  "extraKnownMarketplaces": {
    "gtnh": {
      "source": { "source": "github", "repo": "GTNewHorizons/gtnh-agent-skills" }
    }
  },
  "enabledPlugins": { "gtnh-testing@gtnh": true }
}
```

Updates are not automatic by default. Run `/plugin marketplace update gtnh`, or turn on auto-update for `gtnh` under **Marketplaces** in `/plugin`.

Other agents can read the `SKILL.md` files under `plugins/gtnh-testing/skills/` directly.

## Changing a skill

- Keep skills short. Cover when to use a tool and what is specific to GTNH, and link to the tool's own docs for the rest.
- The `description` decides when a skill loads, so name the situations it is for and the ones it isn't.
- Try it from a local checkout with `claude --plugin-dir plugins/gtnh-testing`.
- Run `claude plugin validate .` and `claude plugin validate plugins/gtnh-testing`.
- Raise `version` in `plugin.json`, or people who have it installed won't get the change.
