# Example prompts

## Build the flow

Paste this into a new AWS Quick chat:

```text
Create a flow called "Harvest timesheet report".

Inputs:
- from (date, default: Monday of last week)
- to (date, default: Sunday of last week)
- group_by (project | client | user, default project)
- expected_hours_per_person (number, default 40)
- output_format (markdown | xlsx | pdf, default markdown)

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

Outputs: report, summary (3-5 bullets), total_hours, billable_hours, uninvoiced_hours.
Only use read-only Harvest actions.
```

## Schedule it

```text
Run the Harvest timesheet report flow every Monday at 08:00 (Europe/Warsaw) for the previous week and email me the report.
```

## Ad-hoc questions

```text
Using Harvest, who logged fewer than 35 hours last week?
Using Harvest, show uninvoiced billable hours per client for November 2026.
Using Harvest, how much of the budget is used on project <name>?
Using Harvest, list last week's time entries with no notes.
```
