# AWS Quick × Harvest timesheets helper

Guides and ready-to-paste prompts for turning **Harvest** timesheets into client-ready reports with **AWS Quick**, sent automatically from your **Gmail** account.

## Why this exists

If you're a freelancer or a small consultancy, you probably know this routine:

- **You track your hours in one tool** (here we use [Harvest](https://www.getharvest.com/) as the example), but your client never logs into it. They only see an invoice or a monthly total.
- **Then the questions start:** *"Why are there 14 hours on project X this week?"*, *"What exactly was done on Tuesday?"*, *"Is this billable or part of the fixed scope?"*, *"How much budget is left?"*
- **Answering takes time you can't bill.** You export a CSV, filter it, copy notes from entries into an email, add totals by hand, check what was already invoiced, and do it again next week.
- **The answers vary from week to week.** Different formats and different levels of detail each time make the client trust the numbers less, not more.
- **Problems show up too late.** Missing timesheet days, entries without notes, or a project that has quietly gone over budget usually appear when you invoice, which is the worst moment to explain them.

The fix is boring but effective: **send the same clear report every time, automatically, before anyone asks.** The report should show:

- totals and the split between billable and non-billable hours,
- a breakdown by project and task,
- what was done (the notes from each time entry),
- what has already been invoiced and what hasn't,
- budget status,
- gaps (missing days, entries without notes) so you can fix them before the client sees them.

This repo shows how to build that with AWS Quick. Quick reads Harvest, writes the report and emails it from your Gmail to a dedicated address in your client's domain (for example `timesheets@client-domain.com`) on a schedule.

## What you get

- **Plain-language questions about Harvest** in AWS Quick chat, for example *"Explain the hours I logged on project X last week."*
- **A repeatable flow** that pulls a date range from Harvest, aggregates it, writes the report and **sends it from your Gmail**. All of this is one flow from the start.
- **A schedule**, for example every Monday at 08:00, so the report arrives before the client asks.

## Guides

| # | Guide | What it covers |
|---|-------|----------------|
| 1 | [Connect Harvest to AWS Quick](docs/01-connect-harvest.md) | Creating a Harvest OAuth2 app and adding Harvest's official [MCP server](https://support.getharvest.com/hc/en-us/articles/46293697226381-Harvest-MCP) as a connector, permissions, testing it |
| 2 | [Connect Gmail to AWS Quick](docs/02-connect-gmail.md) | Signing in with the account that sends the report, testing delivery to the client |
| 3 | [Build the timesheet report flow](docs/03-timesheet-report-flow.md) | Flow inputs, steps (including the Gmail send), outputs, testing, publishing, scheduling |
| – | [Example prompts](examples/prompts.md) and [flow definition](examples/harvest-timesheet-report.flow.json) | Prompts to copy and paste for building and scheduling the flow and answering client questions, plus the complete working flow |

## Prerequisites

- An AWS Quick account with access to **Connectors** and **Flows** (availability depends on your organization).
- A Harvest account. The flow reports only **your own** hours, so any Harvest role works. Money figures such as rates and budgets appear only if your role can see them.
- A Gmail (Google) account to send the report from.
- The client's dedicated recipient address.

## Quick start

1. Connect Harvest ([guide 1](docs/01-connect-harvest.md)).
2. Connect Gmail ([guide 2](docs/02-connect-gmail.md)).
3. Build the flow from the prompt in [examples/prompts.md](examples/prompts.md) ([guide 3](docs/03-timesheet-report-flow.md)).
4. Test it by sending to your own address, then **Publish** it and add a schedule.

## Contributing

Issues and PRs are welcome, for example new report templates, screenshots, or fixes when the AWS Quick UI changes.

## AI transparency note

Parts of this repository, including the guides, the example prompts and the flow definition, were created with the help of AI tools:

- **AWS Quick**, which drafted and edited the documentation and the example prompts, and pushed the changes to this repository through its GitHub connector.
- **AWS Quick Flows**, which generated the flow definition in [`examples/harvest-timesheet-report.flow.json`](examples/harvest-timesheet-report.flow.json).

The content is based on a **real-life case**: a working setup in which Harvest is connected to AWS Quick through the Harvest MCP server, and a scheduled flow emails weekly timesheet reports to a client. All content was **reviewed and corrected by an AWS architect** before publishing.

AWS Quick and Harvest change over time, so screens and field names may differ from what's described here. If you spot something out of date, please open an issue.

## License

This project is released under the [MIT License](LICENSE). You can use, copy, change and share it as you like, including for commercial work.

It comes **as is, without any warranty**. You use it at your own risk: check every step against your own AWS Quick and Harvest setup, especially anything that sends email to clients.
