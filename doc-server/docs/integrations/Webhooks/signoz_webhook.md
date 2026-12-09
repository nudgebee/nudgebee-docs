---
sidebar_position: 15
---
# SigNoz Webhook

The SigNoz Webhook lets [SigNoz](https://signoz.io/) send its alert notifications into NudgeBee. Each firing alert becomes a NudgeBee event on the workload the alert names, ready to be triaged, investigated by nubi and used to trigger automations.

It is also how NudgeBee's own SigNoz alert rules report back. When NudgeBee creates an alert rule in SigNoz (see [SigNoz alert rules](../Observability/signoz.md#alert-rules)), the rule notifies the SigNoz channels that post to this webhook.

Setup takes three steps: create the webhook in NudgeBee, add its URL as a notification channel in SigNoz, and pick that channel on your alert rules.

---

## Before you start

- A NudgeBee user who can add integrations.
- A SigNoz user who can manage notification channels and edit alert rules. In SigNoz that means the **Admin** or **Editor** role.
- SigNoz must be able to reach your NudgeBee address over HTTPS. For a self-hosted SigNoz, check that its outbound traffic is allowed.

---

## Step 1: Create the webhook in NudgeBee

1. Go to **Admin** > **Integrations** > **Webhooks** and select **SigNoz Webhook**.

![The SigNoz Webhook tile in the Webhooks tab of the integrations catalog](../../../static/img/integrations/webhook-signoz-card.png)

2. Click **Add Signoz Webhook Account** and fill in the form:
    * **Integration Config Name** \*: a name you will recognize, for example `signoz-prod`.
    * **Accounts** \*: the NudgeBee account that should receive these events.
    * **Environments**: optional.
3. Click **Save**.

![The Add Signoz Webhook Account form](../../../static/img/integrations/webhook-signoz.png)

NudgeBee then shows the webhook URL:

```
https://<your-nudgebee-domain>/api/webhooks/signoz?token=<generated-token>
```

4. Copy the URL, token included. You will paste it into SigNoz in the next step. You can copy it again later from the integration's row on the **SigNoz Webhook** page.

:::caution Treat the URL as a secret
The `token` in the URL authenticates SigNoz and picks the NudgeBee account. Anyone who has the URL can create events in that account. If it leaks, delete the integration and create a new one to get a new token.
:::

:::info One SigNoz Webhook per account
Each NudgeBee account can have one SigNoz Webhook integration. If one SigNoz serves several NudgeBee accounts, create one integration per account and one SigNoz channel per integration.
:::

---

## Step 2: Add a notification channel in SigNoz

1. In SigNoz, open **Alerts** and select the **Notification Channels** tab. **Settings** > **Notification Channels** opens the same page.
2. Click **New Alert Channel**.

![The Notification Channels tab in SigNoz, with New Alert Channel at the top right](../../../static/img/integrations/signoz-notification-channels.png)

3. Fill in the form:

| Field | Value |
|---|---|
| **Name** | A name that says where it posts, for example `nudgebee` |
| **Send resolved alerts** | On, so NudgeBee closes the event when the alert clears |
| **Type** | **Webhook** |
| **Webhook URL** | The full NudgeBee URL from Step 1, **with** `?token=…` |
| **User Name (optional)** | Leave empty |
| **Password (optional)** | Leave empty |

![The SigNoz webhook channel form filled in for NudgeBee](../../../static/img/integrations/signoz-webhook-channel.png)

4. Click **Test**. SigNoz sends a test alert, which shows up in NudgeBee as an event titled *Test alert fired from SigNoz* (see [Step 4](#step-4-check-that-it-works)).
5. Click **Save**.

:::caution Keep the token in the URL
SigNoz can also send the token as a bearer token in the **Password** field, and NudgeBee accepts it. But NudgeBee finds the channels for the alert rules it creates by looking for the token **in the channel URL**. A channel with the token only in **Password** still delivers alerts, but rule creation from NudgeBee won't find it.

Your browser may autofill **User Name** and **Password** with your SigNoz login. Clear both fields before you click **Test** or **Save**.
:::

> **Reference:** [SigNoz webhook channel documentation](https://signoz.io/docs/alerts-management/notification-channel/webhook/)

---

## Step 3: Pick the channel on your alert rules

A channel only receives the alerts of rules that use it.

1. In SigNoz, open **Alerts** > **Alert Rules** and open a rule, or create one.
2. Under **Alert Configuration**, find **Notification Channels** and add the channel from Step 2. Alternatively, turn on **Alert all the configured channels** to send the rule's alerts to every channel.
3. Click **Save Rule**. **Test Notification** sends a test from this rule.

![The Alert Configuration section of a SigNoz alert rule, with a NudgeBee channel under Notification Channels](../../../static/img/integrations/signoz-rule-channels.png)

Rules that NudgeBee creates in SigNoz are given the right channel automatically.

:::tip Group rules by Kubernetes attributes
NudgeBee can only attach an event to a workload the notification names. Group the rule by `k8s.namespace.name` and `k8s.deployment.name` (or `k8s.pod.name`), for example `max by ("k8s.namespace.name", "k8s.deployment.name") (…)` in PromQL, so those labels are in every notification.
:::

---

## Step 4: Check that it works

1. Send a test from the channel (**Test** in Step 2) or from a rule (**Test Notification** in Step 3), or wait for a real alert.
2. In NudgeBee, open the **SigNoz Webhook** integration page, then choose **Activity Log** from the integration's row menu. The test appears within a few seconds, with status **FIRING**.
3. Open **Troubleshoot** > **All Events** and confirm the event shows the alert name, priority and workload.

---

## How NudgeBee reads an alert

SigNoz sends an Alertmanager-style body, with one entry per alert in `alerts`. Labels and annotations missing from an alert are taken from the shared `commonLabels` and `commonAnnotations`.

| From SigNoz | In NudgeBee |
|---|---|
| `status` | The event status. `firing` opens the event; `resolved` closes it. `closed` closes it too. Anything else counts as firing |
| `labels.alertname` | The event name. Falls back to `SigNoz Alert` |
| `annotations.summary` | The event title. Falls back to the alert name |
| `annotations.description` | The event description |
| `labels.severity` | The event priority, see the table below. Defaults to `warning` |
| `fingerprint` | Which event a notification belongs to. A resolved notification closes the event with the same fingerprint |
| `labels.ruleId`, `labels.ruleSource` | The SigNoz rule, linked from the event |
| `related_logs`, `related_traces` | Shown in the event's **SigNoz Alert** evidence |

**Priority:**

| SigNoz `severity` | NudgeBee priority |
|---|---|
| `critical`, `high` | High |
| `warning`, `warn`, `medium` | Medium |
| `low` | Low |
| `info`, `informational`, `none` | Info |
| `debug` | Debug |
| anything else, including `error` | Low |

SigNoz's own severity choices are **Critical**, **Error**, **Warning** and **Info**. Note that **Error** becomes **Low** in NudgeBee. Use **Critical** or **Warning** for alerts you want treated as urgent.

**Workload.** NudgeBee looks for these labels, in this order, and attaches the event to the first workload it finds:

1. `deployment`, `statefulset`, `daemonset`, `replicaset`, `cronjob`, `kube_job`, then `k8s.deployment.name`, `k8s.statefulset.name`, `k8s.daemonset.name`, `k8s.replicaset.name`, `k8s.cronjob.name`, `k8s.job.name`
2. `service` or `service.name`
3. `pod` or `k8s.pod.name`

A few other labels, such as `workload` and `job_name`, are checked in between. The namespace comes from `namespace` or `k8s.namespace.name`.

---

## Troubleshooting

| Symptom | Likely Cause | Fix |
|---------|-------------|-----|
| **Test** in SigNoz fails, or no event appears | SigNoz can't reach the NudgeBee address | Check SigNoz's outbound network access to your NudgeBee domain on port 443 |
| HTTP `401` with `webhook token missing or unknown` | The `token` is missing from the URL or wrong | Copy the full URL again from the integration. The token is easy to lose when pasting |
| HTTP `404` | The URL path is wrong, or something other than a POST was sent | Use the URL exactly as NudgeBee shows it. SigNoz sends POST by default |
| HTTP `413`, or `400` with `failed to read request body` | The notification body is over the size limit, 5 MiB by default | Group fewer alerts per notification |
| The delivery shows **failed** in the Activity Log with `payload has no 'alerts' array` | The channel type isn't **Webhook** | Set **Type** to **Webhook** in the SigNoz channel |
| Event appears with no workload linked | The rule doesn't group by Kubernetes attributes | Group the rule by `k8s.namespace.name` and `k8s.deployment.name` or `k8s.pod.name` |
| Alerts never resolve in NudgeBee | **Send resolved alerts** is off | Turn it on in the SigNoz channel |
| A SigNoz **Error** alert shows as Low priority | NudgeBee gives `error` the Low priority. Only `critical` and `high` become High | Use **Critical** or **Warning** in the rule |
| Creating an alert rule from NudgeBee fails with `no SigNoz notification channel posts to this account's Nudgebee SigNoz webhook …` | No SigNoz channel URL carries this integration's token | Add the URL, `?token=` included, as a Webhook channel (Step 2) |
| Saving fails with `only one 'signoz_webhook' integration per account is supported` | The account already has a SigNoz Webhook | Use the existing integration's URL, or remove it first |

---

## Helpful Links

- [SigNoz integration: logs, metrics and alert rules](../Observability/signoz.md)
- [SigNoz webhook channel documentation](https://signoz.io/docs/alerts-management/notification-channel/webhook/)
- [Webhook integrations overview](./index.md)
