# Example prompts

## Build the flow

Paste this into a new AWS Quick chat (skip if the flow already exists):

```text
Create a flow called "Harvest timesheet report".

Inputs:
- from (date, default: Monday of last week)
- to (date, default: Sunday of last week)
- group_by (project | client | user, default project)
- expected_hours_per_person (number, default 40)
- output_format (markdown | xlsx | pdf, default pdf)
- recipient_email (text, default timesheets@client-domain.com)
- cc_email (text, optional)

Steps:
1. Harvest get_account_settings (note rounding, notes_required, week start).
2. Harvest get_time_report for from–to grouped by project, by client, and by user
   (include_zero_hour_users=true).
3. Harvest list_time_entries for from–to, paginating with next_cursor until done;
   prefer rounded_hours when present.
4. For the top 5 projects by hours, Harvest get_project_budget.
5. Analyse: totals, billable %, uninvoiced billable hours per client,
   people below expected_hours_per_person, entries missing notes, top 5 projects.
6. Render the report in output_format with sections: Summary, breakdown by
   group_by, Missing timesheets, Budget status.
7. Send it with Gmail from my account to recipient_email (cc cc_email),
   subject "Timesheet report {from} – {to}", body = summary, report attached.

Outputs: report, summary (3-5 bullets), total_hours, billable_hours, uninvoiced_hours, email_sent.
Only use read-only Harvest actions.
```

## Add Gmail delivery to an existing flow

```text
Edit my "Harvest timesheet report" flow: add inputs recipient_email
(default timesheets@client-domain.com) and cc_email (optional), and a final step
that sends the report with Gmail from my account – subject "Timesheet report
{from} – {to}", body = summary, report file attached. Add an email_sent output.
```

## Schedule it

```text
Run the Harvest timesheet report flow every Monday at 08:00 (Europe/Warsaw) for the previous week and send it to timesheets@client-domain.com.
```

## Ad-hoc questions

```text
Using Harvest, who logged fewer than 35 hours last week?
Using Harvest, show uninvoiced billable hours per client for November 2026.
Using Harvest, how much of the budget is used on project <name>?
Using Harvest, list last week's time entries with no notes.
Using Gmail, did the timesheet report go out to timesheets@client-domain.com this Monday?
```
