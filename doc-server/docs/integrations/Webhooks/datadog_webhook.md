---
sidebar_position: 2
---

# Datadog Webhook

Send Datadog monitor alerts to NudgeBee. Each time a monitor notifies, NudgeBee creates or updates an **event** for it. When the monitor recovers, NudgeBee resolves the event.

Setup has three parts: create the webhook in NudgeBee to get a URL, add that URL to Datadog as a webhook, then mention the webhook in your monitors.

:::tip Connect the Datadog integration too
The webhook alone gives you the alert. To attach the full Datadog event, related traces and metrics, and the monitor's tags as labels, NudgeBee also needs the [Datadog integration](../Observability/datadog.md) linked to the **same NudgeBee account**.
:::

---

## Before you start

- A Datadog user who can manage integrations. By default that is the **Datadog Admin Role**.
- *(Recommended)* The [Datadog integration](../Observability/datadog.md) set up for the NudgeBee account that should receive the events.

---

## Step 1: Create the webhook in NudgeBee

1. Go to **Admin** > **Integrations** > **Webhooks** and select **Datadog Webhook**. Click **Add Datadog Webhook Account**.

![The Datadog Webhook tile in the Webhooks tab of the integrations catalog](../../../static/img/integrations/webhook-datadog-card.png)

2. Fill in the form:
    - **Integration Config Name \***: a name you will recognize later, for example `Datadog production alerts`.
    - **Accounts \***: the NudgeBee account that should receive the events.
    - **Environments**: optional. Groups this webhook with the accounts and tools of the same environment.

![The Add Datadog Webhook Account form](../../../static/img/integrations/webhook-datadog.png)

3. Click **Save**. NudgeBee shows the webhook URL:

![The Set up Datadog Webhook dialog showing the webhook URL](../../../static/img/datadog_webhook_url.png)

4. Copy the URL. It looks like this:

```
https://<your-nudgebee-domain>/api/webhooks/datadog?token=<generated-token>
```

:::caution Treat the URL as a secret
The `token` in the URL is what lets Datadog post events into your account. Share it only with Datadog.
:::

---

## Step 2: Add the webhook in Datadog {#step-2-configure-datadog-webhook-integration}

1. In Datadog, open **Integrations** and search for **Webhooks**. Open the **Webhooks** tile and go to its **Configure** tab.
2. Click **New**.

![The Datadog Webhooks integration with the New Webhook form](../../../static/img/integrations/datadog-webhook-new.png)

3. Fill in the form:
    - **Name**: for example `nudgebee`. You will mention it in monitors as `@webhook-nudgebee`, so keep it short and without spaces.
    - **URL**: the URL you copied in Step 1.
    - **Auth Method**: leave it empty. The `token` in the URL is the authentication.
    - **Payload**: replace the default template with the JSON below.

```json
{
    "id": "$ID",
    "last_updated": "$LAST_UPDATED",
    "event_type": "$EVENT_TYPE",
    "title": "$EVENT_TITLE",
    "date": "$DATE",
    "org": {
        "id": "$ORG_ID",
        "name": "$ORG_NAME"
    },
    "body": "$EVENT_MSG",
    "alert": {
        "alert_id": "$ALERT_ID",
        "alert_metric": "$ALERT_METRIC",
        "alert_query": "$ALERT_QUERY",
        "alert_status": "$ALERT_STATUS",
        "alert_scope": "$ALERT_SCOPE",
        "alert_transition": "$ALERT_TRANSITION",
        "alert_type": "$ALERT_TYPE",
        "alert_metric_namespace": "$METRIC_NAMESPACE"
    },
    "incident": {
        "incident_public_id": "$INCIDENT_PUBLIC_ID",
        "incident_severity": "$INCIDENT_SEVERITY",
        "incident_status": "$INCIDENT_STATUS",
        "incident_url": "$INCIDENT_URL",
        "incident_uuid": "$INCIDENT_UUID",
        "incident_message": "$INCIDENT_MSG",
        "incident_title": "$INCIDENT_TITLE",
        "incident_slack_channel_id": "#inc-$INCIDENT_PUBLIC_ID-$INCIDENT_TITLE",
        "incident_integrations": $INCIDENT_INTEGRATIONS,
        "incident_fields": $INCIDENT_FIELDS
    },
    "event": {
        "aggreg_key": "$AGGREG_KEY",
        "event_id": "$ID",
        "event_url": "$LINK"
    }
}
```

4. Leave **Custom Headers** unticked, and click **Save**.

Keep `"aggreg_key": "$AGGREG_KEY"` in the payload. NudgeBee uses it to tell the groups of a multi-alert monitor apart, so each host or service gets its own event, and one group's recovery closes only that group's event.

---

## Step 3: Mention the webhook in your monitors

1. In Datadog, open a monitor (**Monitors** > **Manage Monitors**) and click **Edit**, or create a new one.
2. In **Configure notifications & automations**, add `@webhook-nudgebee` to the message. Use the name you chose in Step 2.
3. The **Recipient summary** now shows **1 Webhook**. Save the monitor.

![A monitor's notification message with @webhook-nudgebee, and 1 Webhook in the recipient summary](../../../static/img/integrations/datadog-monitor-webhook-mention.png)

Repeat this for every monitor whose alerts NudgeBee should receive. To cover many monitors at once, Datadog's **notification rules** can add the webhook as a recipient by monitor tag.

To route Datadog **incidents** as well, add the webhook as a notification for incidents in Datadog's Incident settings. NudgeBee reads the `incident` part of the payload.

---

## Step 4: Check that it works

1. In the monitor's editor, click **Test Notifications**, or wait for the monitor to trigger.
2. In NudgeBee, open **Events**. The alert appears with the monitor's title, without the `[Triggered]` or `[P2]` prefix.
3. If the Datadog integration is linked to the same account, the event also has the Datadog event's details and, where they apply, traces, metrics and logs.

---

## How NudgeBee reads an alert

### Status

NudgeBee reads the status from the bracket at the start of the notification title.

| Datadog title | NudgeBee status |
|---|---|
| `[Triggered]`, `[Re-Triggered]`, `[Alert]`, `[Warn]` | **Firing** |
| `[Recovered]`, `[No Data]` | **Resolved** |

For a Datadog **incident**, the incident status decides instead: `active` is **Firing**, and `resolved` or `stable` is **Resolved**.

### Priority

The priority comes from the monitor's priority, which Datadog puts at the start of the title, for example `[P2] [Triggered] …`.

| Datadog | NudgeBee priority |
|---|---|
| `P1`, `SEV-1`, `SEV-2` | **High** |
| `P2`, `SEV-3` | **Medium** |
| `P3`, `SEV-4` | **Low** |
| `P4`, `SEV-5` | **Info** |

`SEV-1` to `SEV-5` are Datadog incident severities. A monitor with no priority, or `P5`, gives **Low**. Set a priority on the monitor to control it.

### One event per alert

Each monitor group gets one event, keyed on the monitor ID and the group (`aggreg_key`). If the payload has no `aggreg_key`, NudgeBee takes the group from the monitor link in the message or from the alert scope. A re-notification for a group that is still firing, such as `[Re-Triggered]` or `[Warn]` escalating to `[Triggered]`, updates the open event instead of opening a new one. `[Recovered]` resolves it. A Datadog incident is keyed on its incident UUID.

### Evidence

With the Datadog integration linked to the same account, NudgeBee adds:

- **Datadog event** and **event details**: the full Datadog event behind the notification, from Datadog's Events API. It includes the monitor's name, query and message, and the links Datadog put in the notification.
- **Incident details**, for a Datadog incident, plus the **monitor details** when the incident links a monitor.
- **Error tracking issue**, for an Error Tracking monitor.
- **Traces**, when the notification links to a trace search. NudgeBee uses that search's query and time range, or 10 minutes either side of the alert when the link has none.
- **Metrics**, for a metric monitor (`query alert`): NudgeBee runs the monitor's own query for 10 minutes either side of the alert.
- **Logs**: NudgeBee works out a log query from a log monitor's query, the alert's log link, or the alert's Kubernetes, host and service tags. The event's log actions then run it.

### Labels

Monitor tags become event labels: a tag `team:payments` becomes the label `team` with the value `payments`. Tags without a colon are skipped. The monitor name becomes `alert_name`, and for a Datadog incident the incident title does.

NudgeBee reads the tags through Datadog's API, so it needs the Datadog integration on the same account. Without it, only tags in a `tags=` link inside the notification message become labels.

---

## Troubleshooting

| Symptom | What to check |
|---|---|
| Datadog shows the webhook failing with **401** | The `token` in the URL is wrong or the NudgeBee webhook was deleted. Copy the URL again from NudgeBee into the Datadog webhook. |
| No events in NudgeBee | The monitor message must contain `@webhook-<name>` with the exact name from Step 2. The monitor's **Recipient summary** should show **1 Webhook**. Use **Test Notifications** to send one now. |
| Events arrive, but have no event details, traces, metrics or labels | The [Datadog integration](../Observability/datadog.md) is missing, or it is linked to a different NudgeBee account from the webhook. |
| Every event is **Low** | The monitor has no priority set, or uses P5. Set P1 to P4 in the monitor's settings. |
| Each notification of a multi-alert monitor opens a new event | NudgeBee could not tell the monitor's groups apart. Make sure the payload has `"aggreg_key": "$AGGREG_KEY"` by copying it from Step 2 again. |

---

## Helpful links

- [Datadog integration in NudgeBee](../Observability/datadog.md)
- Datadog: [Webhooks integration](https://docs.datadoghq.com/integrations/webhooks/)
- Datadog: [Notification variables](https://docs.datadoghq.com/monitors/notify/variables/)
- Datadog: [Manage monitors](https://docs.datadoghq.com/monitors/manage/)
