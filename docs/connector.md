# Reputation Tower connector guide

The connector lets you run Reputation Tower checks from inside Claude and other clients
that support the Model Context Protocol (MCP).

Server address: `https://mission-control.reputationtower.ai/v1/mcp`

**Who writes the answer.** The result of a check is written by Reputation Tower's own AI
agents, not by the assistant you ask. Your assistant passes your request to Reputation
Tower and shows you what comes back. The agents run on Reputation Tower's
infrastructure, operated by Tuluko Group OÜ, and use large language models from
OpenAI, Google, Anthropic and xAI, chosen per check.

## 1. What the connector does

Three checks are available through the connector:

- **Sanctions and PEP check.** One to five named people or companies against US, EU,
  UK, UN, Ukrainian and other sanctions lists and PEP data. One line per list: what
  was found, where nothing was found and what was not checked, each with the date of
  the data, and why a match is or is not the same person or company.
  [About this check](https://reputationtower.ai/sanctions-pep-check/).
- **Reputation risk audit.** One pass over public registries, court records, sanctions
  and PEP data, news and search for a company or person: twelve checks, each marked
  found, nothing found or not checked, with source and date.
  [About this check](https://reputationtower.ai/look-yourself-up/).
- **Mention review.** What was published about a person, brand or company in a period,
  with new items separated from reprints and older finds, each with a link and a date.
  [About this check](https://reputationtower.ai/see-what-changed/).

Each result is also saved in your Reputation Tower history, where you can open it
again or share it.

## 2. How to connect

1. In Claude, open the connectors settings and add Reputation Tower from the
   directory, or add a custom connector with the server address above.
2. Claude opens the Reputation Tower sign-in page. Sign in with Google. If you do not
   have an account yet, one is created at this step.
3. Review the consent screen and allow access. Claude can then find and run the checks
   listed above on your behalf. It cannot see your balance history, change your
   account or reach anything else.

You can see every connected application and revoke its access at any time in your
Reputation Tower profile, under connected applications. Revoking takes effect
immediately.

## 3. How to use it

Ask in your own words. For example:

- "Check Rosneft against sanctions and PEP lists and tell me which lists it is on."
- "Run a reputation risk audit on Wirecard AG — what would a bank find?"
- "What was published about Revolut in the last 7 days? Separate new items from
  reprints."

The more precisely you name the subject, the better the match: for a company add the
country and, if you have it, the registration number or website; for a person add the
country and the company or role they are known for. Without an identifier the check
still runs and tells you where a namesake could not be told apart.

A check usually takes one to three minutes. The assistant waits for it and returns the
result.

## 4. Tools

The connector exposes three tools to the assistant:

- `list_solutions` — finds the checks available to your account, by name or by what
  you want to do. Read-only.
- `run_solution` — runs one check with your request. This is the only tool that uses
  your balance, and your assistant asks you before calling it unless you have allowed
  it to run without asking.
- `get_solution_run` — returns the status and the result of a check that is still
  running or has finished. Read-only.

The assistant sees only the name and the short description of each check. The
instructions a check runs on are never sent to it.

## 5. Accounts and billing

- You need a Reputation Tower account. Signing in on the consent screen is enough to
  create one. A new account starts with a welcome credit that you can spend on your
  first checks.
- Each check is paid from the prepaid balance of that account, on the same terms as in
  the Reputation Tower application. The result says how many credits the check used.
- When the balance is not enough, the check does not start and the assistant gets a
  message with a link to the top-up page.
- Nothing is charged through Claude or by Anthropic. Billing is between you and Tuluko
  Group OÜ under the [Terms of Service](https://reputationtower.ai/terms/).
- Up to three checks can run at the same time on one account; request rates are
  limited to protect the service.

## 6. What is sent and stored

- **What we receive.** Only what the assistant passes in a tool call: the check to run
  and your request to it — the name of the subject, the period, any identifier you
  gave. We do not receive the rest of your conversation, your files or the assistant's
  memory.
- **What we store.** The request and the result are saved as a chat in your Reputation
  Tower history, marked as started through the connector, together with the record of
  what ran and how many credits it used.
- **How to delete it.** Delete the chat in your Reputation Tower account. Retention of
  account and billing records is described in the
  [Privacy Policy](https://reputationtower.ai/privacy-policy/).
- **What the checks read.** Public sources only: official sanctions lists and
  watchlist data, public registries and court records, news and other openly published
  pages.

What you may and may not use the checks for is set out in the
[Acceptable Use Policy](https://reputationtower.ai/acceptable-use-policy/).

## 7. What the results are not

- Material for a person's decision — not a KYC/AML clearance, a legal opinion, a risk
  score or a certificate that someone is "clean".
- "Nothing found" covers only what was actually checked; each result names what was
  not checked.
- Commercial databases such as World-Check, Dow Jones or LexisNexis are not used and
  are never claimed.
- A check is a single run, not ongoing monitoring. Results are produced with AI models
  and can be wrong; verify what matters against the cited source.

## 8. Troubleshooting

- **The sign-in page does not open or the connection fails.** Remove the connector in
  Claude and add it again; make sure pop-ups are allowed for the sign-in page.
- **"Not enough balance".** Open the link in the message, top up, and ask the
  assistant to run the check again.
- **The assistant says no suitable check was found.** Ask it to list the available
  Reputation Tower checks, then name the one you need.
- **The result did not arrive.** Ask the assistant to get the result of the last run.
  It is also in your Reputation Tower history.
- **You want to stop access.** Revoke the application in your Reputation Tower
  profile, or remove the connector in Claude.

## 9. Support and operator

Questions and problems: hello@reputationtower.ai. Reputation Tower is operated by
Tuluko Group OÜ, registry code 14335661, Tuukri tn 19-315, 10120 Tallinn, Estonia.
