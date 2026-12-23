# Example prompts

## Build the flow

The complete flow definition is in [`harvest-timesheet-report.flow.json`](harvest-timesheet-report.flow.json). To build it in your account, paste this into a new AWS Quick chat:

```text
Create a flow called "Harvest timesheet report". It must be read-only in Harvest.

Inputs:
- from (text YYYY-MM-DD, optional; empty = Monday of last week)
- to (text YYYY-MM-DD, optional; empty = Sunday of last week)
- client_name (text, required)
- expected_hours (number, optional: hours agreed with the client for the period)
- output_format (pdf | xlsx, default pdf)
- recipient_email (text, default timesheets@client-domain.com)
- cc_email (text, optional)

Only report the hours of the signed-in Harvest user (me). Drop any entry that
belongs to someone else.

Steps:
1. Code step "Resolve the reporting period": fill in last week's Monday and
   Sunday when from/to are empty, check the dates and that from <= to, and
   check that output_format is pdf or xlsx.
2. Agent step "Read my Harvest time and budgets" (Harvest):
   - get_account_settings (rounding, notes_required, week start);
   - list_clients to find client_name (fail and name the candidates if there
     is no match or several), then list_projects for that client;
   - list_time_entries for my entries only, those projects and the period,
     all pages; use rounded_hours when present; keep project, task, date,
     hours, billable, is_invoiced and notes;
   - get_project_budget for each project; copy budget, hours_spent, scope,
     budget_by, over_budget_notification_percentage and task_budgets exactly
     as returned, without recalculating anything.
3. Code step "Total hours and run checks": sum my entries by project and by
   task (total, billable, non-billable, not invoiced) and billable %; flag
   projects and tasks at or above the notification threshold or over budget;
   build issues_for_me: the gap against expected_hours (if set), days with no
   entries, and entries without notes.
4. Agent step "Write summary and what was done": 3-5 client-facing summary
   bullets and a plain-language paragraph per project based only on the
   entry notes. Never mention issues_for_me.
5. Agent step "Render the client report": a pdf or xlsx file with the
   sections Summary, What was done, By project, By task, Budget status (project
   and task budgets, flagged items highlighted). Never include issues_for_me.
6. Agent step "Email the report from Gmail": send once from my Gmail to
   recipient_email (cc cc_email), subject "Timesheet report {client_name}
   {from} – {to}", body = greeting, summary bullets and a closing line, with
   the report attached. Don't retry if the result is unclear.

Outputs: report, summary, total_hours, billable_hours, uninvoiced_hours,
issues_for_me, email_sent.
```

## Schedule it

```text
Run the Harvest timesheet report flow every Monday at 08:00 (Europe/Warsaw) for client <name>, sending to <client's dedicated address>. Leave from and to empty so it reports on the previous week.
```

For several clients, add one schedule per client:

```text
Add another schedule for the Harvest timesheet report flow: every Monday at 08:15 (Europe/Warsaw), client <other name>, recipient <other client's address>.
```

## Answering client questions in chat

```text
Using Harvest, explain the 14 hours on project <name> last week, day by day, with the entry notes.
Using Harvest, which of last month's hours for <client> are billable and which are not, and why?
Using Harvest, how much of the budget is used on project <name> and on each of its tasks?
Using Harvest, show uninvoiced billable hours for <client> for November 2026.
Using Harvest, list last week's time entries with no notes so I can fix them.
Using Gmail, did the timesheet report go out to timesheets@client-domain.com this Monday?
```
