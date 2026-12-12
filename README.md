# Warmkite skills

Pay per use LinkedIn outreach for your AI agents (Claude Code, Cursor, Codex and others): connect
your LinkedIn account, find people with a real reason to talk, invite them with a personal note,
follow up, and handle replies.

Two skills, pick one:

| Skill | Use it when | Install |
|---|---|---|
| `warmkite-api` | You use Warmkite on its own. No key yet? The skill signs you in with a short code | `npx skills add Velu-ai/warmkite-skill --skill warmkite-api` |
| `warmkite` | You use Warmkite through [Treg](https://treg.to) | `npx skills add Velu-ai/warmkite-skill --skill warmkite` |

For `warmkite-api`, just ask your agent to set up Warmkite. It shows you a link and a code, you
sign in with your email and approve, add at least $5 to your wallet, then connect LinkedIn.
If you already have a key from [app.warmkite.com](https://app.warmkite.com/app/), you can set it
instead: `export WARMKITE_API_KEY=...`

For `warmkite`, set up Treg in Claude Code first: `/plugin marketplace add superdesigndev/treg`,
`/plugin install treg@treg`, then `/mcp`, pick treg and sign in.

API docs: https://warmkite.com/docs/ (for agents: https://warmkite.com/llms.txt)
