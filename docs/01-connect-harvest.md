# 1. Connect Harvest to AWS Quick (Harvest MCP server)

Harvest provides an official **MCP (Model Context Protocol) server**. AWS Quick connects to it as an **MCP connector** that signs in with an **OAuth2 application you create in Harvest**. Once connected, Quick can read your Harvest data, and write to it if you allow that. This covers time entries, time reports, projects, clients, users, tasks, budgets, expenses and invoices.

📖 Harvest's official instructions: **[Harvest MCP – Harvest Help Center](https://support.getharvest.com/hc/en-us/articles/46293697226381-Harvest-MCP)**

The connection acts as you. It only sees what **your Harvest role** can see and only does what your permissions allow.

## What you need

- An active Harvest account.
- Access to AWS Quick connector settings.
- The Harvest MCP server URL:

```
https://api.harvestapp.com/mcp
```

## Step 1: Create an OAuth2 application in Harvest

1. Sign in at [id.getharvest.com](https://id.getharvest.com) and open **Developers**.
2. Choose **Create new OAuth2 application**.
3. Fill in **Application settings**:

| Field | Value |
|---|---|
| **Name** | `Amazon Quick`, or any name you'll recognize |
| **Redirect URL** | `https://<your-region>.quicksight.aws.amazon.com/sn/oauthcallback`, for example `https://eu-west-1.quicksight.aws.amazon.com/sn/oauthcallback`. The Quick connector form shows the exact value (see step 2). Enter the **entire** URL. |
| **Access** | **I need access to one account** |
| **Products** | **Harvest MCP** |

4. Save the application.
5. Under **Parameters**, copy the **Client ID** and **Client secret**.

> 🔒 Treat the **Client secret** like a password. Don't commit it to a repo, paste it into chat or put it in screenshots. If it leaks, generate a new one in Harvest.

## Step 2: Create the MCP connector in AWS Quick

In AWS Quick, open your **connector settings** and create a new **MCP** connector. The setup has three steps: **Authenticate**, **Permissions** and **Share (optional)**.

### Authenticate

| Field | Value |
|---|---|
| **Name** | `Harvest MCP` |
| **Description** *(optional)* | `MCP server for Harvest` |
| **MCP server endpoint** | `https://api.harvestapp.com/mcp` |
| **Connection type** | **Public network** |
| **Auth connection type** | **Public network** |
| **Auth configuration** | **Custom OAuth app** |
| **Client ID** | the Client ID from the Harvest app (step 1) |
| **Public OAuth client** | leave **unchecked**, because the Harvest app has a client secret |
| **Client secret** | the Client secret from the Harvest app (step 1) |
| **Token URL** | `https://id.getharvest.com/api/v2/oauth2/token` |
| **Authorization URL** | `https://id.getharvest.com/oauth2/authorize?client_id=<YOUR_CLIENT_ID>&response_type=code` |
| **Redirect URL** | shown by Quick, for example `https://eu-west-1.quicksight.aws.amazon.com/sn/oauthcallback` |

> ⚠️ **Auth configuration can't be changed after the connector is set up.** To use a different sign-in later, you have to create a new connector.

Make sure the **Redirect URL** that Quick shows is exactly the same as the one in your Harvest app. If it isn't, update the Harvest app and choose **Update application**.

### Permissions

Choose which Harvest actions need your approval. See [Review action permissions](#review-action-permissions-recommended) below.

### Share (optional)

Share the connector with others if needed, then choose **Done**.

### Sign in

Sign in to Harvest from the connector and **authorize** the app. Then confirm the connector shows as connected and lists Harvest's tools.

> If you can't add MCP connectors, your organization may have turned it off. Ask your AWS Quick admin.

## Review action permissions (recommended)

In the connector's **Permissions** step, review which actions need your approval. The report only needs actions that **read** data:

| Needed for reports (read) | Changes data: keep on "ask first" |
|---|---|
| `list_time_entries`: individual entries with notes (paginated, up to 500 per page). This is the source for the report: the breakdowns by project, user and task are calculated from these entries. | `log_time`, `update_time_entry`, `delete_time_entry` |
| | `start_timer`, `stop_timer` |
| `list_projects`, `list_clients`, `list_users`, `list_tasks` | `create_invoice`, `create_invoice_from_tracked_time` (drafts only) |
| `get_project_budget`: project budget and, for task-budgeted projects, budget, spent and remaining for each task | `create_project`, `update_project`, `update_task` (⚠️ changing a task's rate re-prices past entries) |
| `get_account_settings`: rounding, week start, whether approval is required | `create_expense`, `update_expense`, creating and updating clients and tasks |

## Test the connection

In a new AWS Quick chat, try:

```
Using Harvest, show my hours for last week grouped by project.
```

```
Using Harvest, explain what I worked on for client <name> last week, with the notes from each entry.
```

If you get numbers back, continue with [guide 2](02-connect-gmail.md).

## Good to know

- **Harvest enforces permissions.** A Member sees only their own time, and a Manager sees only the people and projects they manage. If results look incomplete, the cause is usually the role, not missing data.
- **Money figures** such as rates, budget amounts and costs appear only if your role can see them.
- **Rounding.** If your account rounds hours, entries include `rounded_hours`. That's the figure that matches Harvest reports and invoices.
- **Billable and invoiced are different.** `billable` means an entry can be billed; `is_invoiced` means it's already on an invoice. `is_closed` only tells you whether the timesheet was approved.
- **Invoices** created through the MCP server are always drafts. Reviewing and sending them happens in Harvest.

## Troubleshooting

| Symptom | Fix |
|---|---|
| `redirect_uri` mismatch | The Harvest app's **Redirect URL** must match the URL Quick shows exactly, including the full path. |
| "Authorization failed" while connecting | Usually temporary. Try again; the second attempt normally works. Also check that **Products** includes **Harvest MCP**. See [Harvest's guide](https://support.getharvest.com/hc/en-us/articles/46293697226381-Harvest-MCP). |
| Invalid client | Re-copy the Client ID and Client secret from the Harvest app. |
| "Needs sign-in" or token expired | Open the Harvest connector and choose **Sign in** or **Reconnect**. |
| Tools missing | Check the server URL is `https://api.harvestapp.com/mcp`, then turn the connector off and on again. |
| `forbidden` when reading other users | Your Harvest role can't read other people's time. |
| Server error (5xx) or timeout | Temporary. Wait and try again. |
