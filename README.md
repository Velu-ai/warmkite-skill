# Warmkite skills

Pay per use LinkedIn outreach for your AI agents (Claude Code, Cursor, Codex and others): connect
your LinkedIn account, find people with a real reason to talk, invite them with a personal note,
follow up, and handle replies.

Two skills, pick one:

| Skill | Use it when | Install |
|---|---|---|
| `warmkite-api` | You have a Warmkite API key from [app.warmkite.com](https://app.warmkite.com/app/) | `npx skills add Velu-ai/warmkite-skill --skill warmkite-api` |
| `warmkite` | You use Warmkite through [Treg](https://treg.to) | `npx skills add Velu-ai/warmkite-skill --skill warmkite` |

For `warmkite-api`, set your key: `export WARMKITE_API_KEY=...`

For `warmkite`, set up Treg in Claude Code first: `/plugin marketplace add superdesigndev/treg`,
`/plugin install treg@treg`, then `/mcp`, pick treg and sign in.

API docs: https://warmkite.com/docs/ (for agents: https://warmkite.com/llms.txt)
