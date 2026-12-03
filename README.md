# PostHog skills collection

PostHog's team skills, and a daily copy of PostHog's published agent skills.

## Use PostHog in your AI coding tool

Install the official PostHog plugin from [PostHog/ai-plugin](https://github.com/PostHog/ai-plugin). It works in Claude Code, Cursor, Codex, Gemini and other AI coding tools, and gives your agent PostHog's skills through the [PostHog MCP server](https://posthog.com/docs/model-context-protocol).

In Claude Code:

```
claude plugin install posthog
```

The [ai-plugin README](https://github.com/PostHog/ai-plugin#readme) covers the other tools.

## Install team skills as a marketplace

Add this repo as a Claude Code plugin marketplace:

```
/plugin marketplace add PostHog/skills
```

Then install a team skill by name:

```
/plugin install posthog-debugger@PostHog-skills
```

Or browse available plugins:

```
/plugin search posthog
```

## Install individual skills manually

Copy any skill directory to `.claude/skills/` in your project:

```bash
cp -r skills/team/customer-success/posthog-debugger .claude/skills/posthog-debugger
```

## Adding a skill to the marketplace

> **Not on the PostHog team?** Share your skill in [PostHog/community-skills](https://github.com/PostHog/community-skills) instead. This repo holds PostHog's official and team skills.

Any directory under `skills/` that contains a `.claude-plugin/plugin.json` is automatically discovered and added to the marketplace catalog. To make your skill installable:

1. Create your skill directory under the appropriate category in `skills/`
2. Add a `.claude-plugin/plugin.json`:

```json
{
  "name": "your-skill-name",
  "description": "What your skill does",
  "version": "1.0.0",
  "author": { "name": "Your Name" },
  "keywords": ["posthog", "your-topic"]
}
```

3. Add your skill files (e.g., `skills/your-skill/SKILL.md`)
4. Open a PR. Once it merges, the Generate Marketplace workflow opens a PR that adds your plugin to `.claude-plugin/marketplace.json`. The plugin is installable after that PR merges.

## Skills library

<!-- SKILLS_TABLE_START -->

### PostHog product skills

Skills for integrating and using PostHog ship with the [PostHog plugin](https://github.com/PostHog/ai-plugin) and the PostHog MCP server. `skills/omnibus/` holds a daily copy of them from [context-mill](https://github.com/PostHog/context-mill) and the PostHog [monorepo](https://github.com/PostHog/posthog).

### Team skills

Skills for small teams at PostHog.

### Community skills

Skills made by users live in [PostHog/community-skills](https://github.com/PostHog/community-skills). You can browse and install them from the community skills store in PostHog.

### .meta skills

Skills for creating and managing skills.

## License

MIT License — see [LICENSE](LICENSE) for details.
