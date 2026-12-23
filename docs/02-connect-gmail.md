# 2. Connect Gmail to AWS Quick

The report flow sends the report **from your own Gmail account** to a dedicated address in your client's domain (for example `timesheets@client-domain.com`). The client gets the report from a sender they already know and can filter or archive it on their side.

## Steps

1. Open **Customize → Connectors** (on web: your connector settings).
2. Find **Gmail**. If it isn't listed, choose **Browse all**, search for Gmail and choose **Install**.
3. Choose **Sign in** with the **Google account the report should be sent from**.
4. Grant the requested permissions. The flow needs permission to send email.
5. Confirm the connector shows as connected.

## Test delivery to the client

In a chat:

```
Using Gmail, send a test email to timesheets@client-domain.com with subject "AWS Quick test".
```

Ask the client to confirm it arrived. Before the first real report, ask them to:

- check spam or quarantine,
- add your address to their allow-list, especially if they use strict mail filtering,
- confirm the dedicated address is monitored, or forwards to the right people.

## Approvals for sending email

While you're testing, keep the Gmail send action on **ask first**, so a wrong report never reaches the client.

Scheduled runs don't wait for you in chat. If sending still needs approval, a scheduled run waits in **Mission control → Needs input** until you approve it. Once you trust the report, allow the send action for this flow.

## Troubleshooting

| Problem | Fix |
|---|---|
| "Needs sign-in" or token expired | Open the Gmail connector and choose **Sign in** or **Reconnect**. |
| Email sent from the wrong account | Reconnect Gmail with the correct Google account. |
| Client didn't receive it | Check your Gmail **Sent** folder. Ask the client to check spam or quarantine and to allow-list your address. |

Next: [build the flow](03-timesheet-report-flow.md).
