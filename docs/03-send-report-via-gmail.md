# 3. Send the report from Gmail

This guide adds email delivery to the existing **Harvest timesheet report** flow. The report goes **from your Gmail account** to a dedicated address in your client's domain (for example `timesheets@client-domain.com`).

> Prerequisites: Harvest is connected ([guide 1](01-connect-harvest.md)) and the report flow exists ([guide 2](02-timesheet-report-flow.md)).

## 1. Connect Gmail to AWS Quick

1. Open **Customize → Connectors** (on web: your connector settings).
2. Find **Gmail**. If it isn't listed, choose **Browse all**, search for Gmail and choose **Install**.
3. Choose **Sign in** and sign in with the Google account the report should be sent **from**.
4. Grant the requested permissions (sending email is required).
5. Confirm the connector shows as connected.

Test it in chat:

```text
Using Gmail, send a test email to timesheets@client-domain.com with subject "AWS Quick test".
```

Ask the client to confirm it arrived (and check their spam/quarantine).

## 2. Add the email step to the existing flow

Open a chat and ask Quick to edit the flow (you don't need to rebuild it):

```text
Edit my "Harvest timesheet report" flow:
- Add an input recipient_email (text, default timesheets@client-domain.com).
- Add an input cc_email (text, optional).
- Add a final step that sends the report with Gmail from my account:
  to: recipient_email, cc: cc_email
  subject: "Timesheet report {from} – {to}"
  body: the summary output, followed by a short sign-off
  attachment: the report file (if output_format is xlsx or pdf);
  for markdown, put the full report in the body.
- Add an output email_sent (yes/no) with the message id.
```

Or in the Flows tab: open the flow → **Edit** → describe the same change.

### Recommended settings

| Setting | Recommendation | Why |
|---|---|---|
| Recipient | Flow input with a default | Easy to change without editing the flow |
| Format | `pdf` or `xlsx` attachment | Looks professional, client can archive it |
| Subject | Include the date range | Easy to find and filter on the client side |
| Approval | Keep "send email" on ask-first while testing | Avoids sending a wrong report to the client |

## 3. Test, then publish

1. Run the draft with `recipient_email` set to **your own address** first.
2. Check the subject, body, attachment and numbers.
3. Run once more to the client address (or ask the client to confirm a test).
4. **Publish** the flow. Schedules use the published copy – re-publish after every edit.

## 4. Schedule

```text
Run the Harvest timesheet report flow every Monday at 08:00 (Europe/Warsaw) for the previous week and send it to timesheets@client-domain.com.
```

If the flow already has a schedule, just re-publish – the schedule picks up the new email step automatically.

> Scheduled runs are non-interactive. If sending email is set to always require approval, the run will wait in **Mission control → Needs input**. Once you trust the report, allow the send action for this flow.

## Troubleshooting

| Problem | Fix |
|---|---|
| Gmail "needs sign-in" / token expired | Open the Gmail connector and choose **Sign in** / **Reconnect**. |
| Client didn't receive it | Check your Gmail **Sent** folder; ask the client to check spam/quarantine and allow-list your address. |
| Email sent from the wrong account | Reconnect Gmail with the correct Google account. |
| Attachment missing | Make sure `output_format` is `pdf`/`xlsx` and the email step uses the report file. |
| Run stuck | Approve the send in **Mission control → Needs input**. |
| Old behaviour on schedule | Re-publish the flow. |
