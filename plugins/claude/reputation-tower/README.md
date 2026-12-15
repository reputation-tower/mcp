# Reputation Tower plugin for Claude Code

Connects Claude Code to the Reputation Tower server and adds a skill that tells Claude
when to use the checks and how to show their results. Nothing runs on your computer.

**Who writes the answer.** The result of a check is written by Reputation Tower's own AI
agents, not by the assistant you ask. Your assistant passes your request to Reputation
Tower and shows you what comes back. The agents run on Reputation Tower's
infrastructure, operated by Tuluko Group OÜ, and use large language models from
OpenAI, Google, Anthropic and xAI, chosen per check.

## Sign in

After the plugin is added, open the list of connected servers in Claude Code, choose
Reputation Tower and sign in in the browser. A new account starts with a welcome credit.

## What is included

- Reputation Tower server with three tools: list the checks, run a check, get the
  result of a run.
- Skill that picks the right check and shows its result as a report page with every
  finding, status, source and date; where only text is shown, as the full table.

## Data and billing

The plugin sends only what Claude writes in a tool call: the check to run and the
request to it. Each run is paid from your prepaid Reputation Tower balance.
