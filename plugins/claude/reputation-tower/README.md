# Reputation Tower plugin for Claude Code

Connects Claude Code to the Reputation Tower server
(`https://mission-control.reputationtower.ai/v1/mcp`) and adds a skill that tells
Claude when to use the checks and how to show their results. Nothing runs locally.

**Who writes the answer.** The result of a check is written by Reputation Tower's own AI
agents, not by the assistant you ask. Your assistant passes your request to Reputation
Tower and shows you what comes back. The agents run on Reputation Tower's
infrastructure, operated by Tuluko Group OÜ, and use large language models from
OpenAI, Google, Anthropic and xAI, chosen per check.

## Installation

```bash
claude plugin marketplace add reputation-tower/mcp
```

```bash
claude plugin install reputation-tower@reputation-tower
```

## Sign in

Restart Claude Code, run `/mcp`, select Reputation Tower and follow the browser
sign-in. No API key is needed. A new account starts with a welcome credit.

## What is included

- **MCP server** with three tools: `list_solutions`, `run_solution`,
  `get_solution_run`.
- **Skill** `reputation-tower-checks`.

## Data and billing

The plugin sends only what the model writes in a tool call — the check to run and the
request to it — together with your Reputation Tower sign-in token. Each run is paid
from your prepaid Reputation Tower balance. See the
[connector guide](../../../docs/connector.md).
