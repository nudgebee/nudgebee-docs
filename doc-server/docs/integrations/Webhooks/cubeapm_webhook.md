---
sidebar_position: 14
---
# CubeAPM Webhook

The CubeAPM Webhook sends CubeAPM alerts to NudgeBee. Each alert becomes a NudgeBee event that you can triage, correlate with cluster telemetry, and use to trigger automations. When the alert resolves in CubeAPM, NudgeBee closes the event.

CubeAPM's default webhook body uses the Prometheus Alertmanager format, which NudgeBee reads directly. You don't need a payload template.

This page covers alerts. To read CubeAPM's logs, metrics and traces, set up the [CubeAPM integration](../Observability/cubeapm.md).

---

## Before you start

- You need the **Admin** role in NudgeBee.
- In CubeAPM, you need access to **Alerts** and permission to edit alert rules.
- CubeAPM must be able to reach your NudgeBee address over HTTPS.

---

## Step 1: Create the webhook in NudgeBee

1. Go to **Admin** > **Integrations** > **Webhooks** and select **CubeAPM Webhook**.

   ![The CubeAPM Webhook tile in the Webhooks tab of the integrations catalog](../../../static/img/integrations/webhook-cubeapm-card.png)

2. Click **Add Cubeapm Webhook Account** and fill in the form:
    * **Integration Config Name** \*: a name you will recognize, for example `cubeapm-prod`.
    * **Accounts** \*: pick **one** account, the one that should receive these events. If you pick several, every alert still goes to only one of them. To route alerts to several accounts, use [Account Mapping](#account-mapping-optional).
    * **Environments**: optional.

   ![The Add Cubeapm Webhook Account form](../../../static/img/integrations/webhook-cubeapm.png)

3. Click **Save**. NudgeBee opens **Set up Cubeapm Webhook**, which shows the webhook URL:

   ```
   https://<your-nudgebee-domain>/api/webhooks/cubeapm?token=<generated-token>
   ```

   ![The Set up Cubeapm Webhook dialog with the webhook URL; the token is hidden](../../../static/img/integrations/webhook-cubeapm-setup.png)

4. Copy the URL, token included. You can copy it again later from the **URL** column on the **CubeAPM Webhook** page.

:::caution Treat the token as a secret
The `token` authenticates CubeAPM and picks the NudgeBee account. Anyone who has the URL can create events in that account. If it leaks, delete the integration and create a new one to get a new token.
:::

:::tip Add context with query parameters
Any extra query parameter you add to the URL becomes a label on every event it delivers, for example `&env=production&cluster=eu-west-1`. Labels that CubeAPM sets take precedence. `token` and `authorization` are never copied into labels.
:::

:::info One CubeAPM Webhook per account
Each NudgeBee account can have one enabled CubeAPM Webhook. If one CubeAPM serves several NudgeBee accounts, either create one webhook per account and one receiver group per webhook, or keep one webhook and route alerts by label with [Account Mapping](#account-mapping-optional).
:::

---

## Step 2: Add a receiver group in CubeAPM

A **receiver group** is a named set of notification targets that alert rules can share.

1. In CubeAPM, open **Alerts** and select the **Receiver Groups** tab.
2. Click **New**.

   ![The Receiver Groups tab in CubeAPM's Alerts page](../../../static/img/integrations/cubeapm-receiver-groups.png)

3. Fill in the **Alert Receiver Groups** form:

   | Field | Value |
   |---|---|
   | **Name** | A name you will recognize, for example `NudgeBee` |
   | **Receiver Type** | **Webhook** |
   | **Webhook URL** | The URL from Step 1, `?token=` included |
   | **Headers** | Leave empty |
   | **Payload** | **Leave empty.** CubeAPM then sends its default Alertmanager-compatible body. A custom payload without an `alerts` array makes every delivery fail |
   | **Send notifications for resolved alerts** | Keep it ticked (the default), so NudgeBee closes events when alerts resolve |

   ![The Alert Receiver Groups form with a Webhook receiver pointing at the NudgeBee URL](../../../static/img/integrations/cubeapm-receiver-group.png)

4. Click **Test**. CubeAPM sends a test notification, which shows up in NudgeBee as an event titled *Test Notification* (see [Step 4](#step-4-check-that-it-works)).
5. Click **Done** to save the group.

---

## Step 3: Send alert rules to the receiver group

1. In **Alerts**, open a rule's edit page (the pencil icon), or click **New** to create one.
2. On the **Settings** step, check the rule's tags. CubeAPM alerts without a `severity` tag arrive in NudgeBee as **Medium**. To set the priority, add a `severity` tag under **Tags (optional)**, for example `severity` = `critical`. (CubeAPM's **Additional Condition**, on the **Query** step, adds `severity=critical` by itself.)

   ![The Settings step of a CubeAPM alert rule, with Tags (optional)](../../../static/img/integrations/cubeapm-rule-settings.png)

3. On the **Receivers** step, choose the receiver group from Step 2 in the list.

   ![The Receivers step of a CubeAPM alert rule with the NudgeBee receiver group selected](../../../static/img/integrations/cubeapm-rule-receivers.png)

4. Click **Done** to save the rule.

:::tip Put the workload in the alert
NudgeBee can only attach an event to a workload the alert names. Group the rule's query by Kubernetes labels such as `namespace` and `deployment` (or `service`), so that each alert carries them.
:::

---

## Step 4: Check that it works

1. Send a test from the receiver group (**Test** in Step 2), or wait for a real alert.
2. In NudgeBee, open the **CubeAPM Webhook** page and choose **Activity Log** from the integration's row menu. The test appears within a few seconds as *Test Notification*, with status **FIRING**. The Activity Log also lists deliveries that failed or were skipped.
3. Open **Troubleshoot** > **All Events** and confirm that the event shows the alert name, priority and workload.

A successful **Test** in CubeAPM only means NudgeBee accepted the request. NudgeBee reads the body afterwards, so check that the delivery shows as processed in the Activity Log, not failed.

---

## How NudgeBee reads an alert

Each entry in the payload's `alerts` array becomes one event. The payload's shared `commonLabels` and `commonAnnotations` are added to each alert, without overwriting the alert's own values.

| From CubeAPM | In NudgeBee |
|---|---|
| `status` | The event status. `firing` opens the event; `resolved` and `closed` close it. Anything else counts as firing |
| `labels.alertname` | The event name and alert rule. Falls back to the payload's `groupKeyHash`, then `CubeAPM Alert` |
| `annotations.summary` | The event title. Falls back to the alert name |
| `annotations.description` | The event description |
| `labels.severity` | The event priority, see below. Defaults to `warning` |
| `fingerprint` | Which event a notification belongs to |
| `generatorURL`, else `externalURL` | The event's link back to CubeAPM |
| `cluster`, `namespace`, `service`, `job`, `env` labels | Tags |

**Priority:**

| CubeAPM `severity` | NudgeBee priority |
|---|---|
| `critical`, `high` | High |
| `warning`, `warn`, `medium`, or no severity | Medium |
| `low` | Low |
| `info`, `informational`, `none` | Info |
| `debug` | Debug |
| anything else, including `error` | Low |

**Workload.** NudgeBee takes the workload from the first of these labels that is set: `deployment`, `statefulset`, `daemonset`, `replicaset`, `cronjob`, `kube_job`, then the OpenTelemetry names (`k8s.deployment.name` and so on), then `workload` (and the Istio workload labels), then `persistentvolumeclaim`, `hpa` or `job_name`, then `service`, then `pod`. When an alert names a pod and a `service`, the event is attached to the service. When it has no `service` label, NudgeBee sets one to the workload it found, so the `service` tag can show a deployment name. The namespace comes from `namespace`, `kubernetes_namespace` or `k8s.namespace.name`, among others.

**Evidence.** Each event carries a **CubeAPM alert** table of the alert's details. When CubeAPM includes them, the event also shows:

- **CubeAPM Sample Log**: the matching log line
- **CubeAPM Alert Chart**: the chart image

**Alert rules.** Each alert name NudgeBee receives is registered as an alert rule on the account, with the source `cubeapm_webhook`, so CubeAPM alerts appear in rule management next to your other alert sources.

**Repeats and resolution.** Notifications with the same `fingerprint` update the open event, even if the start time changed. A `resolved` notification closes it. After that, a new firing (with a new start time) opens a new event, and a late repeat of the closed one doesn't reopen it.

---

## Account Mapping (optional)

To send one CubeAPM's alerts to different NudgeBee accounts based on their labels, edit the saved integration and use **Account Mapping (Optional)**:

1. Click **+ Add rule**.
2. Under **WHEN**, enter a **Label name** (for example `env`) and its **Label value(s)** (for example `prod`). Separate several values with commas to match any of them. Click **+ Add condition** for more conditions: all of them must match.
3. Under **THEN use account**, pick the **Account**.

Rules are checked top to bottom and the first match wins. Values must match exactly, including case. Labels added as URL query parameters can be matched too. If no rule matches, the alert goes to the account selected on the form.

---

## Troubleshooting

| Symptom | Likely Cause | Fix |
|---------|-------------|-----|
| Nothing appears, and the Activity Log is empty | CubeAPM can't reach the NudgeBee address, **or the token is wrong**: a delivery with a bad token gets a `401` and is never logged | Check CubeAPM's outbound access to your NudgeBee domain on port 443, and the response code CubeAPM reports |
| HTTP `401` with `webhook token missing or unknown` | The `token` is missing or wrong, or the integration is disabled | Copy the full URL again from the **URL** column. The token is easy to lose when pasting |
| HTTP `404` | The URL path is wrong, or the request wasn't a POST | Use the URL exactly as NudgeBee shows it |
| HTTP `413`, or `400` with `failed to read request body` | The body is over the size limit, 5 MiB by default | Turn **Notification Grouping** off on the rule, so each alert is sent separately |
| The Activity Log shows `payload has no 'alerts' array` | The receiver has a custom **Payload** | Clear **Payload** so that CubeAPM sends its default body |
| Every event is Medium priority | The rules have no `severity` tag | Add a `severity` tag to the rule (Step 3) |
| Event appears, but no workload is linked | The alert carries no workload or namespace labels | Group the rule by `namespace` and `deployment` (or `service`) |
| Events never close | **Send notifications for resolved alerts** is off | Tick it on the receiver |
| Saving fails with `… only one 'cubeapm_webhook' integration per account is supported …` | The account already has a CubeAPM Webhook | Use the existing integration's URL, or remove it first |

---

## Helpful Links

- [CubeAPM: Webhook notifications](https://docs.cubeapm.com/configure/alerting/webhook)
- [CubeAPM integration (logs, metrics, traces)](../Observability/cubeapm.md)
- [Webhooks overview](./index.md)
- [Workflow triggers](../../features/workflow-builder/triggers.md)
