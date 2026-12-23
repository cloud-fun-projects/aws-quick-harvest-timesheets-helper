# 1. Connect Harvest to AWS Quick

The Harvest connector lets AWS Quick read (and, if you allow it, write) your Harvest data: time entries, time reports, projects, clients, users, tasks, budgets, expenses and invoices. It only sees what **your Harvest role** can see.

## Steps

1. In AWS Quick, open **Customize → Connectors** (on web: your connector settings).
2. Choose **Browse all**, search for **Harvest**, and choose **Install**.
   - If you can't find it, your organization may not have enabled it – ask your AWS Quick admin.
3. On the Harvest connector row, choose **Sign in**.
4. Sign in to Harvest and **authorize** AWS Quick. If you belong to several Harvest accounts, pick the one you want to report on.
5. Return to AWS Quick and confirm the connector shows as connected.

## Review action permissions (recommended)

Open the connector row and review which actions need your approval. For reporting you only need **read** actions:

| Needed for reports (read) | Write actions – keep on "ask first" |
|---|---|
| `get_time_report` – hours grouped by project/client/user (total, billable, non-billable, invoiced, uninvoiced) | `log_time`, `update_time_entry`, `delete_time_entry` |
| `list_time_entries` – individual entries (paginated, max 500/page) | `start_timer`, `stop_timer` |
| `list_projects`, `list_clients`, `list_users`, `list_tasks` | `create_invoice`, `create_invoice_from_tracked_time` |
| `get_project_budget`, `list_project_assignments` | `create_project`, `update_project`, `update_task` (⚠️ rate changes re-price past entries) |
| `get_account_settings` – rounding, week start, approval | `create_expense`, `update_expense`, client/task create & update |

## Test the connection

In a new AWS Quick chat, try:

```
Using Harvest, show my hours for last week grouped by project.
```

```
Using Harvest, how many billable vs non-billable hours did the team log this month, per client?
```

If you get numbers back, you're ready for [guide 2](02-timesheet-report-flow.md).

## Good to know

- **Permissions are enforced by Harvest.** A Member sees only their own time; a Manager sees their managed scope. If results look partial, it's usually the role, not missing data.
- **Rounding.** If your account rounds hours, entries include `rounded_hours` – that's what matches Harvest reports and invoices.
- **Billable ≠ invoiced.** `billable` = can be billed; `is_invoiced` = already on an invoice. `is_closed` is approval status only.
- **Rates** are only visible if your role can see billable rates.

## Troubleshooting

| Symptom | Fix |
|---|---|
| "Needs sign-in" / token expired | Open the Harvest connector row and choose **Sign in** / **Reconnect**. |
| Tools missing or connector off | Turn the connector on (or off and on again) in connector settings. |
| `forbidden` for other users | Your Harvest role can't read other people's time. |
| Empty results for a teammate | Manager scope limits; the data may exist but isn't visible to you. |
| 5xx / timeout | Temporary – wait and retry. |
