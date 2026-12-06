# Reputation Tower plugin for Antigravity

- **MCP server** — connects Antigravity to Reputation Tower
  (`https://mission-control.reputationtower.ai/v1/mcp`).
- **Skill** `reputation-tower-checks` — when to use the checks and how to show their
  results.

**Who writes the answer.** The result of a check is written by Reputation Tower's own AI
agents, not by the assistant you ask. Your assistant passes your request to Reputation
Tower and shows you what comes back. The agents run on Reputation Tower's
infrastructure, operated by Tuluko Group OÜ, and use large language models from
OpenAI, Google, Anthropic and xAI, chosen per check.

After installing, open **Agent Settings → Customizations** and click **Authenticate**
next to the Reputation Tower server, then sign in in your browser.

Not yet tested in Antigravity: the files follow the published plugin layout, the
sign-in flow has been verified in Claude only.
