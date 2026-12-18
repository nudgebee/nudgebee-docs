---
sidebar_position: 11
---
# Elasticsearch / Kibana Webhook

The Elasticsearch Webhook sends Kibana alerts to NudgeBee. When a Kibana rule fires or recovers, NudgeBee creates or closes the matching event, links it to the workload the alert names, and starts troubleshooting.

This page covers **alerts**. To let NudgeBee read your logs, metrics and traces from Elasticsearch, see [Elasticsearch](../Observability/elasticsearch.md). The two are independent.

The setup has three parts: create the webhook in NudgeBee, add a connector in Kibana, and add two actions to each Kibana rule.

The Kibana screenshots are from version 8.19. Other 8.x releases look much the same.

---

## Before you start

- **Kibana needs a Gold license or higher, or a trial.** Kibana's **Webhook** connector isn't included in the free Basic license, where it's grayed out. Check yours under **Stack Management** > **License Management**.
- You need the **Admin** role in NudgeBee.
- In Kibana, you need a role that can create connectors and edit rules.
- Kibana must be able to reach your NudgeBee address over HTTPS.

---

## Step 1: Create the webhook in NudgeBee

1. Go to **Admin** > **Integrations** > **Webhooks** and select **Elasticsearch Webhook**.

   ![The Elasticsearch Webhook tile in the Webhooks tab of the integrations catalog](../../../static/img/integrations/webhook-elasticsearch-card.png)

2. Click **Add Elasticsearch Webhook Account** and fill in the form:
    * **Integration Config Name** \*: a name you will recognize, for example `kibana-prod`.
    * **Accounts** \*: pick **one** account, the one that should receive these events. If you pick several, every alert still goes to only one of them. To route alerts to several accounts, use [Account Mapping](#account-mapping-optional).
    * **Environments**: optional.

   ![The Elasticsearch Webhook form](../../../static/img/integrations/webhook-elasticsearch.png)

3. Click **Save**. NudgeBee opens **Set up Elasticsearch Webhook**, which shows two ways to authenticate:
    - the webhook URL with the token in it: `https://<your-nudgebee-domain>/api/webhooks/elasticsearch?token=<generated-token>`
    - the same URL without the token, plus `Bearer <generated-token>`, to send as an `Authorization` header.

   ![The Set up Elasticsearch Webhook dialog, with the URL, the URL without the token, and the Bearer header value; the token is hidden](../../../static/img/integrations/webhook-elasticsearch-setup.png)

4. Copy the **URL without the token** and the **`Bearer …` line** below it. Reopening the integration from its row later shows them again.

:::caution Treat the token as a secret
Anyone who has the token can create events in your account. If it leaks, delete the integration and create a new one to get a new token.
:::

Copy the URL exactly as NudgeBee shows it. The path is `/api/webhooks/elasticsearch`: lowercase, with no `_webhook` suffix and nothing after it. Any other path gets a 404.

:::info One Elasticsearch Webhook per account
Each NudgeBee account can have one enabled Elasticsearch Webhook.
:::

---

## Step 2: Create the connector in Kibana

A connector tells Kibana where to send alerts. You create it once and use it in every rule.

1. In Kibana, open **Stack Management** > **Connectors** and click **Create connector**.
2. Select **Webhook** (not *Webhook - Case Management*).

   ![The Select a connector panel in Kibana, with the Webhook connector](../../../static/img/integrations/kibana-connectors.png)

3. Fill in the form:

   | Field | Value |
   |---|---|
   | **Connector name** | `NudgeBee` |
   | **Method** | `POST` |
   | **URL** | The URL **without** the token: `https://<your-nudgebee-domain>/api/webhooks/elasticsearch` |
   | **Authentication** | **None** |
   | **Add HTTP header** | Turn it on and add the two headers below |

   | Header key | Header value |
   |---|---|
   | `Content-Type` | `application/json` |
   | `Authorization` | The `Bearer …` line from Step 1, pasted as it is |

   ![The Webhook connector form in Kibana, with the NudgeBee URL and the two headers; the token is hidden](../../../static/img/integrations/kibana-webhook-connector.png)

   If your Kibana offers a type for each header, make `Authorization` a **Secret** header, so the token is stored encrypted.

4. Click **Save**.

:::tip Why the header, rather than the URL with the token?
Kibana can write a webhook's URL into its own logs when a delivery fails, but not its headers. The URL with `?token=` also works, and setups that already use it keep working.
:::

---

## Step 3: Add two actions to each rule

Do this for every rule whose alerts you want in NudgeBee: one action for when the rule **fires**, and one for when it **recovers**. Without the second, events stay open in NudgeBee.

In Kibana, open **Stack Management** > **Rules**, edit a rule or create one, and go to its **Actions**.

### Action 1: the rule fires

1. Click **Add action** and select your **NudgeBee** connector.
2. On the **Settings** tab, keep the defaults: **For each alert**, **On status changes**, and **Run when** set to **Query matched**. Other rule types name this differently, such as *Threshold met*.

   ![The Settings tab of the action, set to For each alert, On status changes, Query matched](../../../static/img/integrations/kibana-rule-action-settings.png)

3. On the **Message** tab, paste this into **Body**. Set `severity` to suit the rule. If it isn't an **Elasticsearch query** rule, delete the `"type"` line:

   ```json
   {
     "rule": {
       "id": "{{rule.id}}",
       "name": "{{rule.name}}",
       "type": ".es-query",
       "url": "{{rule.url}}"
     },
     "alert": {
       "id": "{{alert.id}}",
       "uuid": "{{alert.uuid}}",
       "action_group": "{{alert.actionGroup}}"
     },
     "status": "firing",
     "severity": "high",
     "title": "{{rule.name}}",
     "message": "{{context.message}}",
     "value": "{{context.value}}",
     "conditions": "{{context.conditions}}",
     "link": "{{context.link}}",
     "timestamp": "{{date}}",
     "tags": "{{rule.tags}}"
   }
   ```

   ![The Message tab of the action, with the JSON body pasted in](../../../static/img/integrations/kibana-rule-action-message.png)

### Action 2: the rule recovers

1. Click **Add action** again and select the same connector.
2. On the **Settings** tab, set **Run when** to **Recovered**.
3. On the **Message** tab, paste the same body, with `"status": "firing"` changed to `"status": "resolved"`.
4. Save the rule.

### What each field does

| Field | Required | What NudgeBee does with it |
|-------|----------|----------------------------|
| `rule.name` | Yes | Shown as the alert's rule, and used to find the rule in NudgeBee. |
| `rule.id`, `alert.id` | Yes | Together they identify one alert. They must be identical in the firing and the recovered body, or the recovery closes nothing. |
| `alert.uuid` | No | Kibana's id for one firing of the alert: it changes each time the alert recovers and fires again. Include it so NudgeBee can tell a new firing from a repeat of the same one. Available from Kibana 8.8. |
| `status` | No, but keep it | `firing` or `resolved`. If left out, a `recovered` action group counts as resolved and anything else as firing. |
| `severity` | No | `critical` or `high`, `warning` or `medium`, `low`, `info`. Defaults to `low`. |
| `title`, `message`, `value`, `conditions` | No | Shown on the event. `conditions` becomes the rule's expression. |
| `link` | No | Link back to Kibana. Kept only when it is a full URL — see the note below. |
| `timestamp` | No | When the alert fired. Defaults to the time of arrival. |
| `tags` | No | The rule's tags. |
| `rule.type` | No | `.es-query` lists the rule as a log rule. Leave it out for other rule types. |
| `labels` | No | An object of extra labels, for example `{ "namespace": "prod" }`. |

:::note
Kibana only produces full URLs when `server.publicBaseUrl` is set in `kibana.yml`. Without it `{{rule.url}}` is empty and `{{context.link}}` is a path, so the event carries no link.
:::

### How the workload is found

`{{alert.id}}` holds the values the rule is grouped by, and NudgeBee looks each one up in the cluster inventory:

- **Grouped by pod name** — the alert is linked to the pod's workload and namespace.
- **Grouped by container or service name** — the alert is linked to the workload with that name.
- **Grouped by several fields** — every value is tried, so a rule grouped by container and pod is linked through the pod.
- **Not grouped** — there is nothing to look up. Name the workload with a label instead.

Two cases need a label:

- **The same name exists in more than one namespace.** Add `"labels": { "namespace": "<namespace>" }`, otherwise the alert is not tied to a namespace.
- **You want to name the workload yourself.** Add one of `pod`, `deployment`, `statefulset` or `daemonset` to `labels`. A label naming a workload wins over the group values.

:::note
On older server releases the rule is shown by its Kibana rule ID, and a rule grouped by several fields is not linked to a workload. Upgrade to get the behavior described here.
:::

---

## Step 4: Check that it works

1. Make a rule fire, for example by lowering its threshold for a moment.
2. In NudgeBee, open the **Elasticsearch Webhook** page and choose **Activity Log** from the integration's row menu. The alert appears within a few seconds with the status **FIRING**.
3. Open **Troubleshoot** > **All Events**, and confirm the event has the right name, priority and workload.
4. Set the threshold back. When the rule recovers, the Activity Log shows **RESOLVED** and the event closes.

A delivery that Kibana reports as successful only means NudgeBee accepted the request. NudgeBee reads the body afterwards, so check that it shows as processed in the Activity Log.

---

## How NudgeBee reads an alert

**Priority.** The `severity` in the body sets the event's priority:

| `severity` | NudgeBee Priority |
|---|---|
| `critical`, `high`, `error`, `p1`, `p2` | High |
| `warning`, `medium`, `p3` | Medium |
| `low`, `p4`, `p5`, or left out | Low |
| `info` | Info |
| `debug` | Debug |

**Repeats.** While an event is open, more deliveries for the same alert update it. With `alert.uuid` in the body, an alert that fires again after it recovered becomes a new event.

**Alert rules.** Each rule NudgeBee receives is registered as an alert rule on the account, with the source `elasticsearch_webhook`.

**Labels.** Text values under `labels` become labels on the event. Nested objects, numbers and booleans there are dropped. You can also add query parameters to the webhook URL, for example `?env=prod`: every event delivered through it gets them as labels.

---

## Account Mapping (optional)

To send one Kibana's alerts to different NudgeBee accounts, edit the saved integration and use **Account Mapping (Optional)**:

1. Fill in **Rule 1**. Click **+ Add rule** for more.
2. Under **WHEN**, enter a **Label name** and its **Label value(s)**. Use a key from `labels` in the body, a query parameter from the webhook URL, or one of the labels NudgeBee adds: `alertname`, `rule_id`, `alert_id`.
3. Under **THEN use account**, pick the **Account**.

Rules are checked top to bottom and the first match wins. Values must match exactly. A label from `labels` must be in **both** the firing and the recovered body, or the recovery goes to a different account and closes nothing. If no rule matches, the alert goes to the account selected on the form.

---

## Troubleshooting

| Symptom | Likely Cause | Fix |
|---------|-------------|-----|
| The **Webhook** connector is grayed out in Kibana | Your Elastic license is Basic | Move to Gold or higher, or start a trial |
| Nothing appears, and the Activity Log is empty | Kibana can't reach NudgeBee, **or the token is wrong**: a delivery with a bad token gets a `401` and is never logged | Check the error on the connector's **Test** tab, and Kibana's outbound access to your NudgeBee domain on port 443 |
| HTTP `401` with `webhook token missing or unknown` | The token is missing or wrong, or the integration is disabled | Copy the token again. The `Authorization` value must be `Bearer`, a space, then the token |
| HTTP `404` | The URL path is wrong, or the method isn't POST | Copy the URL from the integration, and set **Method** to `POST` |
| The Activity Log shows `payload carries no rule id or rule name` | The body isn't the one from Step 3 | Paste the body again |
| The rule shows as an ID instead of its name | The body carries no `rule.name` | Use the body from Step 3 |
| Alerts never resolve in NudgeBee | The rule has no **Recovered** action, or its body has a different `rule.id` or `alert.id` | Add Action 2 from Step 3 |
| Every event has **Low** priority | The body has no `severity`, or one NudgeBee doesn't know | Set `severity` to a value from the table above |
| Event appears with no workload linked | The rule isn't grouped by a pod, container or service name, or the name exists in more than one namespace | Group the rule by one of those fields, or add a label as described in [How the workload is found](#how-the-workload-is-found) |
| The event has no link back to Kibana | Kibana sent a path instead of a full URL | Set `server.publicBaseUrl` in `kibana.yml` |
| Saving fails with `… only one 'elasticsearch_webhook' integration per account is supported …` | The account already has an Elasticsearch Webhook | Use the existing integration, or remove it first |

---

## Helpful Links

- [Elasticsearch: read logs, metrics and traces](../Observability/elasticsearch.md)
- [Webhooks overview](./index.md)
- [Elastic: Webhook connector](https://www.elastic.co/guide/en/kibana/current/webhook-action-type.html)
- [Elastic: Rule action variables](https://www.elastic.co/guide/en/kibana/current/rule-action-variables.html)
- [Elastic: Subscriptions](https://www.elastic.co/subscriptions)
- [Workflow triggers](../../features/workflow-builder/triggers.md)
