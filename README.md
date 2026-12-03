# PostHog team skills

Agent skills that PostHog teams write for their own work, such as customer success, sales and onboarding. They are for PostHog employees. This repo doesn't take external contributions.

## Looking for PostHog skills for your AI tool?

- Install the [PostHog plugin](https://github.com/PostHog/ai-plugin). In Claude Code, run `claude plugin install posthog`. Its README covers Cursor, Codex, Gemini and other tools.
- Or connect the [PostHog MCP server](https://posthog.com/docs/model-context-protocol), which serves PostHog's public skills.
- To share a skill you wrote, open a PR in [PostHog/community-skills](https://github.com/PostHog/community-skills).

## Install a team skill

Add this repo as a Claude Code plugin marketplace, then install a skill by name:

```
/plugin marketplace add PostHog/skills
/plugin install posthog-debugger@PostHog-skills
```

`.claude-plugin/marketplace.json` lists the skills you can install this way.

To use a skill without the marketplace, copy its directory to `.claude/skills/` in your project:

```bash
cp -r skills/team/customer-success/posthog-debugger .claude/skills/posthog-debugger
```

## Add a team skill

1. Create the skill directory under your team in `skills/team/`. [spec/skill-format.md](spec/skill-format.md) describes the layout and the `SKILL.md` frontmatter.
2. To make it installable from the marketplace, add `.claude-plugin/plugin.json`:

   ```json
   {
     "name": "your-skill-name",
     "description": "What your skill does",
     "version": "1.0.0",
     "author": { "name": "Your team" },
     "keywords": ["posthog", "your-topic"]
   }
   ```

3. Open a PR. After it merges, the Generate Marketplace workflow opens a PR that adds the skill to `.claude-plugin/marketplace.json`. The skill is installable once that PR merges.

## skills/omnibus

`skills/omnibus/` is an internal mirror of PostHog's public skills, copied daily from [context-mill](https://github.com/PostHog/context-mill) and the PostHog [monorepo](https://github.com/PostHog/posthog) by `sync-omnibus.yml`. context-mill's install evals read it. Don't install skills from it or edit it by hand. The PostHog plugin and MCP server serve the current versions.

## License

MIT License. See [LICENSE](LICENSE).
