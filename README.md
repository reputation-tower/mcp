# Reputation Tower for AI agents

Run Reputation Tower checks on people and companies from inside Claude and other AI
agents. You ask in plain words; the agent finds the right check, runs it on your
Reputation Tower account and returns the result with its sources and dates.

**Who writes the answer.** The result of a check is written by Reputation Tower's own AI
agents, not by the assistant you ask. Your assistant passes your request to Reputation
Tower and shows you what comes back. The agents run on Reputation Tower's
infrastructure, operated by Tuluko Group OÜ, and use large language models from
OpenAI, Google, Anthropic and xAI, chosen per check.

| Check | What you get |
|---|---|
| **Sanctions and PEP check** | One to five names against US, EU, UK, UN, Ukrainian and other sanctions lists and PEP data. One line per list: what was found, where nothing was found, what was not checked, with the date of the data. |
| **Reputation risk audit** | One pass over public registries, court records, sanctions and PEP data, news and search: twelve checks, each marked found, nothing found or not checked, with source and date. |
| **Mention review** | What was published about a person, brand or company in a period, with new items separated from reprints, each with a link and a date. |

## Connect

**Claude (web, desktop, mobile).** Settings → Connectors → Add custom connector, with
this address:

```
https://mission-control.reputationtower.ai/v1/mcp
```

**Claude Code.**

```bash
claude plugin marketplace add reputation-tower/mcp
```

```bash
claude plugin install reputation-tower@reputation-tower
```

Then run `/mcp`, select Reputation Tower and sign in.

**Other agents.** Any client that supports remote MCP servers with OAuth can use the
same address. Ready-made plugin folders are in [`plugins/`](plugins/).

Signing in with Google on the consent screen creates an account if you do not have
one. A new account starts with a welcome credit for your first checks.

## Try it

- "Check Rosneft against sanctions and PEP lists and tell me which lists it is on."
- "Run a reputation risk audit on Wirecard AG — what would a bank find?"
- "What was published about Revolut in the last 7 days? Separate new items from reprints."

## Documentation

- [Connector guide](docs/connector.md) — tools, accounts and billing, what is sent and
  stored, what the results are not, troubleshooting.
- [Terms of Service](https://reputationtower.ai/terms/) ·
  [Privacy Policy](https://reputationtower.ai/privacy-policy/) ·
  [Acceptable Use Policy](https://reputationtower.ai/acceptable-use-policy/)

## Support and operator

Questions and problems: hello@reputationtower.ai. Reputation Tower is operated by
Tuluko Group OÜ, registry code 14335661, Tuukri tn 19-315, 10120 Tallinn, Estonia.
