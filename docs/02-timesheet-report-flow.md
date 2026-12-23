# 2. Build a timesheet report flow

A **flow** in AWS Quick is a saved, versioned workflow: typed **inputs** → ordered **steps** → typed **outputs**. It runs the same way every time and can be scheduled.

This guide builds **"Harvest timesheet report"**: given a date range, it pulls Harvest data and produces a report.

> Prerequisite: Harvest is connected ([guide 1](01-connect-harvest.md)).

## Design

### Inputs

| Input | Type | Default | Notes |
|---|---|---|---|
| `from` | date (YYYY-MM-DD) | Monday of last week | inclusive |
| `to` | date (YYYY-MM-DD) | Sunday of last week | inclusive |
| `group_by` | text: `project` \| `client` \| `user` | `project` | main breakdown |
| `expected_hours_per_person` | number | `40` | for the missing-timesheets check |
| `output_format` | text: `markdown` \| `xlsx` \| `pdf` | `markdown` | report format |

### Steps

1. **Account settings** – call Harvest `get_account_settings` (rounding, week start, approval required).
2. **Aggregates** – call `get_time_report` for `from`–`to` three times: `group_by=project`, `client`, and `user` with `include_zero_hour_users=true` (so idle people show up).
3. **Details (optional)** – call `list_time_entries` for the range, following `next_cursor` until `truncated` is false. Use `rounded_hours` when present.
4. **Budgets (optional)** – for the top projects, call `get_project_budget` to show budget used vs remaining.
5. **Analyse** (agent/code step):
   - totals: total, billable, non-billable, billable %;
   - uninvoiced billable hours per client;
   - people below `expected_hours_per_person` (missing/incomplete timesheets);
   - entries without notes, if the account requires notes;
   - top 5 projects by hours.
6. **Render** – build the report in `output_format`.

### Outputs

| Output | Description |
|---|---|
| `report` | the report file / markdown |
| `summary` | 3–5 bullet executive summary |
| `total_hours`, `billable_hours`, `uninvoiced_hours` | numbers for downstream steps |

### Report template

```markdown
# Harvest timesheet report – {from} → {to}

## Summary
- Total: X h (billable Y h, Z %)
- Uninvoiced billable: U h
- Missing timesheets: N people

## By project | By client | By person
| Name | Total h | Billable h | Non-billable h | Uninvoiced h |

## Missing / incomplete timesheets
| Person | Logged h | Expected h | Gap |

## Budget status (top projects)
| Project | Budget | Spent | Remaining | % used |
```

## Create the flow

**Option A – from chat (easiest).** Open a new AWS Quick chat and paste the prompt from [examples/prompts.md](../examples/prompts.md#build-the-flow). Quick builds a **draft** flow and shows it on the flow canvas. Ask for changes in chat until it looks right.

**Option B – from the Flows tab.** Open **Flows** → **Create**, describe the flow, then refine steps and inputs.

## Test, publish, schedule

1. **Test** – run the draft: *"Run the Harvest timesheet report flow for 2026-12-14 to 2026-12-20."* Fill in the input form and choose **Start**. Compare the totals with Harvest's **Reports → Time** for the same range.
2. **Publish** – on the flow's page choose **Publish**. Schedules always run the **published** copy, so re-publish after edits.
3. **Schedule** – in chat: *"Run the Harvest timesheet report flow every Monday at 08:00 Europe/Warsaw for last week."* The schedule appears on the flow's **Triggers** tab.
4. **Share (optional)** – **Share** with Viewer (run) or Owner (edit). Recipients install it via **Browse all → Install**. Note: each person's run uses *their own* Harvest permissions.

## Delivery ideas

Add a final step to send the report somewhere:

- email it (Outlook / Gmail connector),
- post the summary to a Slack or Teams channel,
- save the file to a Space or SharePoint/OneDrive.

## Monitoring and troubleshooting

- Runs appear on the flow's **Activity** tab and in **Mission control**.

| Problem | Fix |
|---|---|
| Scheduled run used old logic | Re-publish the flow. |
| Numbers lower than Harvest UI | Your role limits scope, or rounding – use `rounded_hours`. |
| Some entries missing | `list_time_entries` wasn't paginated – follow `next_cursor`. |
| Run failed on Harvest call | Check connector sign-in; 5xx errors are temporary. |
| Flow failing repeatedly | Ask Quick: *"Why is my Harvest timesheet report flow failing?"* |
