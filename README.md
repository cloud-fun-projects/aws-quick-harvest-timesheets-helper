# AWS Quick × Harvest timesheets helper

Guides and ready-to-paste prompts for turning **Harvest** timesheets into automated reports with **AWS Quick**, delivered by email from **Gmail**.

## What you get

- **Ask Harvest questions in plain language** in AWS Quick chat: "How many billable hours did we log per client last month?"
- **A repeatable flow** that pulls time from Harvest for a date range, aggregates it, and produces a report (summary, per-project/client/person breakdown, uninvoiced hours, missing timesheets).
- **Email delivery from your Gmail account** to a dedicated address in your client's domain.
- **Optional schedule**, e.g. every Monday at 08:00, so the report arrives on its own.

## Guides

| # | Guide | What it covers |
|---|-------|----------------|
| 1 | [Connect Harvest to AWS Quick](docs/01-connect-harvest.md) | Installing and signing in to the Harvest connector, permissions, testing it |
| 2 | [Build a timesheet report flow](docs/02-timesheet-report-flow.md) | Flow inputs, steps, outputs, publishing, scheduling, troubleshooting |
| 3 | [Send the report from Gmail](docs/03-send-report-via-gmail.md) | Connecting Gmail, adding the email step to the existing flow, testing, scheduling |
| – | [Example prompts](examples/prompts.md) | Copy-paste prompts for building/editing the flow and ad-hoc questions |

## Prerequisites

- An AWS Quick account with access to **Connectors** and **Flows** (availability depends on your organization).
- A Harvest account. Your Harvest role decides what data you can report on:
  - **Member** – only your own time.
  - **Manager** – people/projects you manage.
  - **Administrator** – the whole account, including billable rates.
- A Gmail (Google) account to send the report from, and the client's dedicated recipient address.

## Quick start

1. Connect Harvest ([guide 1](docs/01-connect-harvest.md)).
2. Create the report flow ([guide 2](docs/02-timesheet-report-flow.md)) – skip if you already have it.
3. Connect Gmail and add the email step ([guide 3](docs/03-send-report-via-gmail.md)).
4. Test with your own address, then **Publish** and schedule.

## Contributing

Issues and PRs welcome – e.g. new report templates, screenshots, or fixes when the AWS Quick UI changes.
