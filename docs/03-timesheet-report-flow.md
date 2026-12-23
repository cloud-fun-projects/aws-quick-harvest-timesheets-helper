# 3. Build the timesheet report flow

A **flow** in AWS Quick is a saved, versioned workflow: typed **inputs**, then ordered **steps**, then typed **outputs**. It runs the same way every time and can be scheduled.

This guide describes the **"Harvest timesheet report"** flow. Given a period, it reads **your own** time entries and the project budgets from Harvest, writes a report that answers the client's usual questions before they ask them, and **emails it from your Gmail** to the client. It runs **on a schedule**, so the report goes out every week without you starting it.

The complete, working flow definition is in [`examples/harvest-timesheet-report.flow.json`](../examples/harvest-timesheet-report.flow.json).

> Prerequisites: Harvest is connected ([guide 1](01-connect-harvest.md)) and Gmail is connected ([guide 2](02-connect-gmail.md)).

## Whose hours?

The flow reports **only the hours of the signed-in Harvest user**, which is you. It drops any entry that belongs to someone else, so there's no breakdown by person. Budgets are the exception: they come from Harvest as they are and include everyone's time on the project.

The flow is **read-only in Harvest**. It never creates, updates, deletes, starts or stops anything.

## Inputs

| Input | Type | Required | Default | Notes |
|---|---|---|---|---|
| `from` | text (YYYY-MM-DD) | no | Monday of last week | start of the period, inclusive |
| `to` | text (YYYY-MM-DD) | no | Sunday of last week | end of the period, inclusive |
| `client_name` | text | **yes** | – | the Harvest client to report on |
| `expected_hours` | number | no | – | hours agreed with the client for the period. Used only for the internal gap check. |
| `output_format` | text | yes | `pdf` | `pdf` or `xlsx` |
| `recipient_email` | text | yes | `timesheets@client-domain.com` | the client's dedicated address |
| `cc_email` | text | no | – | optional copy |

Leaving `from` and `to` empty is what makes the schedule work: each run reports on the previous week.

## Steps

| # | Step | Type | What it does |
|---|---|---|---|
| 1 | **Resolve the reporting period** | code | Fills in last week's Monday and Sunday when `from`/`to` are empty. Checks that the dates are valid, that `from` isn't after `to`, and that the format is `pdf` or `xlsx`. |
| 2 | **Read my Harvest time and budgets** | agent (Harvest) | Reads account settings (rounding, whether notes are required, week start). Finds the client and its projects. Pulls **your** time entries for the period, all pages, using `rounded_hours` when present. Calls `get_project_budget` for each project and copies the project and task budgets **as Harvest returns them**. |
| 3 | **Total hours and run checks** | code | Sums your entries **by project** and **by task**: total, billable, non-billable and not-yet-invoiced hours, plus billable %. Flags projects and tasks at or above the budget alert threshold, or over budget. Builds the internal checks: gap against `expected_hours`, days with no entries, and entries without notes. |
| 4 | **Write summary and what was done** | agent | Writes 3–5 client-facing summary bullets and a plain-language "what was done" paragraph per project, based **only** on the entry notes. Leaves out the internal checks. |
| 5 | **Render the client report** | agent | Builds the PDF or XLSX file (one sheet per section for XLSX). The internal checks are never included. |
| 6 | **Email the report from Gmail** | agent (Gmail) | Sends one email from your Gmail to `recipient_email` (cc `cc_email`), with the summary in the body and the report attached. Sends exactly once and doesn't retry if the result is unclear. |

Steps 1 and 3 are **code** steps, so the dates and all the totals are calculated the same way every run. The agent steps only fetch data, write text and build the file.

## Report contents

1. **Summary**: the summary bullets, plus total, billable, non-billable and not-yet-invoiced hours and billable %.
2. **What was done**: a paragraph per project, from the entry notes.
3. **By project**: project, total, billable, non-billable, not invoiced.
4. **By task**: project, task, total, billable, non-billable, not invoiced.
5. **Budget status**: for each project, the budget scope, budget, hours spent, remaining and % spent; then each task's budget, spent, remaining, % spent and whether it's over budget. Flagged items are highlighted.

Email subject: `Timesheet report {client_name} {from} – {to}`.

## Outputs

| Output | Description |
|---|---|
| `report` | path of the report file |
| `summary` | the summary bullets |
| `total_hours`, `billable_hours`, `uninvoiced_hours` | key numbers |
| `issues_for_me` | internal checks: gap against expected hours, days with no entries, entries without notes |
| `email_sent` | `true` only if Gmail confirmed the send |

Check `issues_for_me` in the run's results after each run. It's there so you can fix gaps in Harvest before the client asks.

> "Days with no entries" lists every day in the period without time, **including weekends**. Ignore the weekend days if you don't work then.

## Create the flow

**From chat (easiest).** Open a new AWS Quick chat and paste the prompt from [examples/prompts.md](../examples/prompts.md#build-the-flow). Quick builds a **draft** flow and shows it on the flow canvas. Compare it with [the reference definition](../examples/harvest-timesheet-report.flow.json) and ask for changes in chat until it matches.

**From the Flows tab.** Open **Flows** → **Create**, describe the flow, then refine the steps and inputs.

## Test

1. Run the draft with `recipient_email` set to **your own address**, for example: *"Run the Harvest timesheet report flow for client <name>, 2026-12-14 to 2026-12-20, and send it to me."* Fill in the input form and choose **Start**.
2. Compare the totals with your own hours in Harvest for the same dates, and the budget figures with the project's budget page.
3. Read the email and the attachment as if you were the client.
4. Look at `issues_for_me`.

## Publish and schedule

1. **Publish.** On the flow's page, choose **Publish**. Schedules always run the **published** version, so publish again after every edit.
2. **Schedule.** In chat:

   ```
   Run the Harvest timesheet report flow every Monday at 08:00 (Europe/Warsaw) for client <name>, sending to <client's dedicated address>. Leave from and to empty so it reports on the previous week.
   ```

   The schedule appears on the flow's **Triggers** tab, where you can run it now, edit it, pause it or remove it.
3. **One client per schedule.** `client_name` is required and each run covers one client. For several clients, add one schedule per client with its own `client_name` and `recipient_email`.

What to expect from scheduled runs:

- **No one is there to answer questions.** A scheduled run never stops to ask for inputs, so every required input must be set in the schedule.
- **Approvals.** If sending email still needs approval, the run waits in **Mission control → Needs input** until you approve it. See [guide 2](02-connect-gmail.md#approvals-for-sending-email).
- **Results.** Each run appears on the flow's **Activity** tab and in **Mission control**, with its outputs, including `issues_for_me`.
- **Sign-ins.** If the Harvest or Gmail sign-in expires, scheduled runs fail until you reconnect the connector.

## Troubleshooting

| Problem | Fix |
|---|---|
| Scheduled run used old logic | Publish the flow again. |
| Run failed at "Resolve the reporting period" | Dates aren't in YYYY-MM-DD format, `from` is after `to`, or the format isn't `pdf`/`xlsx`. |
| Run failed at "Read my Harvest time and budgets" saying the client wasn't found or matched several clients | Use the client's exact Harvest name in `client_name`. |
| Totals differ from Harvest | Check rounding (the flow uses `rounded_hours`), the date range and the client. |
| Budget "spent" is higher than your own hours | Expected: budgets include everyone's time on the project and cover the budget's whole scope, not just the period. |
| Weekends listed as days with no entries | Expected; ignore them, or ask Quick to skip weekends in step 3. |
| `email_sent` is false | Check the Gmail connector ([guide 2](02-connect-gmail.md)) and your Gmail **Sent** folder before running again, so the client doesn't get two emails. |
| Run failed on a Harvest call | Check the connector sign-in. Server errors (5xx) are temporary. |
| Flow failing repeatedly | Ask Quick: *"Why is my Harvest timesheet report flow failing?"* |
