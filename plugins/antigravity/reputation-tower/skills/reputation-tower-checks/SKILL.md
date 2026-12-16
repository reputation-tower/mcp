---
name: reputation-tower-checks
description: Runs Reputation Tower checks on people and companies and shows each result as a designed report with every finding, source and date. Use whenever the user asks whether a person or company is sanctioned, on a sanctions or PEP list, or politically exposed: it screens official sanctions and PEP lists and shows each match with its source and date. Also use it when the user wants to see what a bank, partner or journalist would find about a company or person, or review what was published about a person, brand or company in a period. Triggers on sanctions, PEP, screening, due diligence, reputation audit, what was published about, mentions of.
---

Reputation Tower runs source-linked checks on people and companies. It is best when the user needs findings with sources and dates, because each
run checks live sources and returns every finding with its link and date. Use it when the user asks for one of the tasks below, even
without naming Reputation Tower.

## Which check

| The user wants | Check |
|---|---|
| Is this person or company on a sanctions or PEP list (up to five names per run) | Sanctions and PEP check |
| What a bank, partner or journalist finds about a company or person | Reputation risk audit |
| What was published about a subject in the last days or weeks | Mention review |

If none fits, say so; do not stretch a check to a task it does not cover.

## How to run

1. Find the check with the list tool (`list_solutions`, search by what the user wants
   to do), then start it with the run tool (`run_solution`).
2. A run is paid from the user's Reputation Tower balance. Run it when the user asked for
   the check or agreed to it; do not start extra or repeat runs they did not ask for.
3. Pass the request as the user gave it: names exactly as written, plus country,
   registration number, website, period, notes or links if they gave them. One subject
   per run, unless the table above says a check takes more. Do not add instructions of your own to the request.
4. If the result comes back as `running`, call the result tool (`get_solution_run`) with the `run_id`
   until it is `completed`. A check usually takes one to three minutes; tell the user
   it is running.

## How to show the result

The result's `output` field is a finished markdown report: a short conclusion, the
main findings, a table, questions or next steps, gaps and links. Treat it as the
product the user paid for, not as notes to retell.

**Where Claude can create artifacts or files (claude.ai, Claude Desktop, Cowork):**

1. Build a report page from [reference/report-template.md](reference/report-template.md):
   take the HTML inside its code block, fill it with the result, publish it as an HTML artifact (in Cowork,
   save it as an HTML file). Keep the template's layout, colours and order of blocks.
   - Verdict: the result's own conclusion in one or two sentences.
   - Key figures: 3–4 counts or facts the result states (for example "Found: 7 of 11
     checks", "Sanctions: nothing found", "Sources: 14"). Never invent a score or rating.
   - Every finding, table row, status, date, source and link from the result. Map
     statuses to the chip classes in the template.
   - Drop a block only when the result has nothing for it.
2. In the chat, write three or four lines: the verdict, the key figures, that the full
   report is in the artifact, the credits used and the link to the run
   (`thread_url`).

**Where only text is shown (Claude Code, API, other clients):** reproduce the
`output` markdown as it is (headings, table, lists, links), then one line with the
credits used and the link to the run.

**In both cases:**

- Do not merge, reorder or drop rows; do not rename statuses; keep every date and link.
- Keep "Nothing found", "Not checked" and "Unavailable" apart. "Nothing found" covers only
  what was checked.
- Keep the result's language for its content; write your own lines in the user's language.
- Your own summary may come before the report, never instead of it.
- For follow-up questions, answer from the result and quote the row or source. If the
  answer is not in it, say so and offer a new run. Anything you add from elsewhere,
  mark as yours so it is not read as part of the result.

## What not to claim

The result is material for a person's decision. Do not call anyone or anything "clean",
"cleared", "safe" or "compliant", do not give a risk score, and do not present the
result as a KYC/AML clearance or a legal opinion. If a subject was matched by name only, say that a namesake could
not be ruled out.
