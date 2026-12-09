---
sidebar_position: 12
---
# OpenObserve Webhook

The OpenObserve Webhook lets [OpenObserve](https://openobserve.ai/) send its alerts into NudgeBee. Each alert becomes a NudgeBee event that can be triaged, investigated by nubi and used to trigger automations.

OpenObserve has no fixed webhook format. The body it sends is whatever the alert's **template** produces. So setup has four steps: create the webhook in NudgeBee, add NudgeBee's template in OpenObserve, add a destination that uses it, and pick that destination on your alerts.

---

## Before you start

- A NudgeBee user who can add integrations.
- An OpenObserve user who can open **Settings** and edit alerts.
- OpenObserve must be able to reach your NudgeBee address over HTTPS. For a self-hosted OpenObserve, check that its outbound traffic is allowed.

---

## Step 1: Create the webhook in NudgeBee

1. Go to **Admin** > **Integrations** > **Webhooks** and select **OpenObserve Webhook**.

![The OpenObserve Webhook tile in the Webhooks tab of the integrations catalog](../../../static/img/integrations/webhook-openobserve-card.png)

2. Click **Add Openobserve Webhook Account** and fill in the form:
    * **Integration Config Name** \*: a name you will recognize, for example `openobserve-prod`.
    * **Accounts** \*: the NudgeBee account that should receive these events.
    * **Environments**: optional.
3. Click **Save**.

![The Add Openobserve Webhook Account form](../../../static/img/integrations/webhook-openobserve.png)

NudgeBee then opens **Set up Openobserve Webhook**, which shows three things you need in OpenObserve:

- the webhook URL, `https://<your-nudgebee-domain>/api/webhooks/openobserve?token=<generated-token>`
- the same URL without the token, and an `Authorization` header value, `Bearer <generated-token>`
- the **template** JSON

![The Set up Openobserve Webhook dialog, with the URL, the Authorization header value and the template; the token is hidden](../../../static/img/integrations/webhook-openobserve-setup.png)

4. Keep this dialog open, or copy all three now. Later you can copy the URL from the integration's row, but the template appears only in this dialog. It is also printed in [Step 2](#step-2-add-the-nudgebee-template-in-openobserve).

:::caution Treat the token as a secret
The token authenticates OpenObserve and picks the NudgeBee account. Anyone who has it can create events in that account. If it leaks, delete the integration and create a new one to get a new token.
:::

:::info One OpenObserve Webhook per account
Each NudgeBee account can have one enabled OpenObserve Webhook integration. If one OpenObserve serves several NudgeBee accounts, create one integration per account and one destination per integration.
:::

---

## Step 2: Add the NudgeBee template in OpenObserve

1. In OpenObserve, open **Settings** (the gear icon at the top right) and choose **Templates**.
2. Click **New template**.
3. Enter a **Name**, for example `nudgebee`, and leave the type on **Web Hook**.
4. Paste this JSON into **Body**:

```json
{
  "alert_name": "{alert_name}",
  "alert_type": "{alert_type}",
  "stream_name": "{stream_name}",
  "stream_type": "{stream_type}",
  "org_name": "{org_name}",
  "alert_period": "{alert_period}",
  "alert_operator": "{alert_operator}",
  "alert_threshold": "{alert_threshold}",
  "alert_count": "{alert_count}",
  "alert_agg_value": "{alert_agg_value}",
  "alert_start_time": "{alert_start_time}",
  "alert_end_time": "{alert_end_time}",
  "alert_url": "{alert_url}",
  "severity": "{severity}",
  "k8s_cluster_name": "{k8s_cluster_name}",
  "k8s_namespace_name": "{k8s_namespace_name}",
  "k8s_pod_name": "{k8s_pod_name}",
  "k8s_deployment_name": "{k8s_deployment_name}",
  "k8s_node_name": "{k8s_node_name}",
  "service_name": "{service_name}"
}
```

5. Click **Save**.

![The OpenObserve New template page with the NudgeBee template in Body](../../../static/img/integrations/openobserve-template.png)

OpenObserve fills in each `{variable}` when it sends an alert. The `k8s_*` and `service_name` values come from the alert's matching rows, and are dropped when the rows don't have them. So the same template works for log, metric and trace alerts.

:::tip Paste with care
OpenObserve's editor adds indentation and closing braces as you type. Paste the whole block in one go. If you type it instead, check that the body ends with a single `}`.
:::

---

## Step 3: Add a destination in OpenObserve

1. In **Settings**, choose **Notification Destinations** and click **New destination**.
2. Under **Destination Type**, choose **Custom Destination**, then **Web Hook**.

![The OpenObserve New Destination page, with Custom Destination among the destination types](../../../static/img/integrations/openobserve-destination-type.png)

3. Fill in the form:

| Field | Value |
|---|---|
| **Name** | A name that says where it posts, for example `nudgebee` |
| **Template** | The template from Step 2 |
| **URL** | The NudgeBee URL **without** the token: `https://<your-nudgebee-domain>/api/webhooks/openobserve` |
| **Method** | `POST` |
| **Headers** | Header `Authorization`, value `Bearer <generated-token>`, both as shown in the setup dialog |
| **Skip TLS Verify** | Off |

![The OpenObserve destination form filled in for NudgeBee, with an Authorization header](../../../static/img/integrations/openobserve-destination.png)

4. Click **Save**.

A token in a header stays out of OpenObserve's logs, which can record the URL of a failed delivery. Pasting the full URL with `?token=…` and leaving **Headers** empty works too.

---

## Step 4: Pick the destination on your alerts

1. In OpenObserve, open **Alerts**, then open an alert to edit it, or create one.
2. Under **Settings**, choose the destination from Step 3 in **Destination**.
3. Click **Save**.

![The Settings section of an OpenObserve alert, with the Destination picker](../../../static/img/integrations/openobserve-alert-destination.png)

:::tip Return the Kubernetes columns from the alert's query
NudgeBee can only attach an event to a workload the alert names. For a SQL alert, select or group by the workload columns so the template can fill them in, for example:

```sql
SELECT k8s_namespace_name, k8s_deployment_name, count(*) AS count
FROM "default"
WHERE severity_text = 'ERROR'
GROUP BY k8s_namespace_name, k8s_deployment_name
```
:::

---

## Step 5: Check that it works

1. Wait for the alert to fire. To test right away, temporarily lower its threshold or shorten **Check every**.
2. In NudgeBee, open the **OpenObserve Webhook** integration page and choose **Activity Log** from the integration's row menu. Each delivery appears within a few seconds, titled `<alert name> (stream: <stream>)` with status **FIRING**.
3. Open **Troubleshoot** > **All Events** and confirm the event shows the alert, priority and workload.
4. Put back any threshold you changed.

---

## How NudgeBee reads an alert

NudgeBee accepts any JSON object. It turns keys to lowercase, replaces `.`, `-`, `/` and spaces with `_`, and drops values OpenObserve left unfilled (such as `{k8s_pod_name}`) or empty.

| From the template | In NudgeBee |
|---|---|
| `alert_name` | The event name. The title is `<alert_name> (stream: <stream_name>)` |
| `severity` | The event priority, see the table below |
| `stream_name`, `stream_type`, `org_name` | Shown on the event, and used to build the link back to OpenObserve |
| `alert_url` | The link back to OpenObserve |
| `alert_start_time` | When the event started |
| `k8s_namespace_name` | The event's namespace |
| `k8s_pod_name`, `k8s_deployment_name` and other `k8s_*_name` fields, then `service_name` | The workload the event is attached to |

Repeat deliveries for the same alert, stream, namespace and workload belong to the same event.

**Priority:**

| `severity` value | NudgeBee priority |
|---|---|
| `critical`, `fatal`, `emergency`, `error`, `high`, `major`, `p1`, `p2` | High |
| `warning`, `warn`, `medium`, `moderate`, `p3` | Medium |
| `low`, `minor`, `p4`, `p5` | Low |
| `info`, `informational`, `notice` | Info |
| `debug`, `trace` | Debug |
| empty or anything else | Medium |

OpenObserve alerts have no severity of their own, so with the template above every event is **Medium**. To set a priority, make a copy of the template with a fixed value, for example `"severity": "critical"`, and use that template on a separate destination for your urgent alerts.

**Events don't close by themselves.** OpenObserve sends nothing when an alert stops matching, so NudgeBee never receives a "resolved" message. Close the event in NudgeBee when the issue is fixed.

---

## Troubleshooting

| Symptom | Likely Cause | Fix |
|---------|-------------|-----|
| Nothing appears in the Activity Log | OpenObserve can't reach the NudgeBee address, or the alert isn't firing | Check OpenObserve's outbound network access to your NudgeBee domain on port 443. In OpenObserve, check the alert's **Last Triggered At** |
| HTTP `401` with `webhook token missing or unknown` | The token is missing or wrong | Copy the `Authorization` value, or the full URL with `?token=`, again from the integration |
| HTTP `404` | The URL path is wrong, or the method isn't POST | Use the URL exactly as NudgeBee shows it, with **Method** `POST` |
| HTTP `413`, or `400` with `failed to read request body` | The body is over the size limit, 5 MiB by default | Use the NudgeBee template, which doesn't include all matching rows |
| The delivery shows **failed** with `missing alert name in payload` | The destination uses a different template | Set the destination's **Template** to the NudgeBee template |
| Every event is Medium priority | The template sends no severity | See **Priority** above |
| Event appears with no workload linked | The alert's query doesn't return Kubernetes columns | Select or group by `k8s_namespace_name` and `k8s_deployment_name` (see Step 4) |
| Events stay open after the problem is fixed | OpenObserve doesn't send a resolved notification | Close them in NudgeBee |
| Saving fails with `only one 'openobserve_webhook' integration per account is supported` | The account already has an OpenObserve Webhook | Use the existing integration, or remove it first |
| The template body shows errors in OpenObserve | The editor added extra braces while typing | Paste the whole template in one go, and check it ends with a single `}` |

---

## Helpful Links

- [OpenObserve integration (logs, metrics, traces)](../Observability/openobserve.md)
- [OpenObserve alert destinations documentation](https://openobserve.ai/docs/user-guide/alerts/alert-destinations/)
- [Webhook integrations overview](./index.md)
- [Workflow triggers](../../features/workflow-builder/triggers.md)
