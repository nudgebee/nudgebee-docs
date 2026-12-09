---
sidebar_position: 17
---
# Grafana Webhook

The Grafana Webhook sends Grafana Alerting notifications to NudgeBee. When a Grafana alert fires or resolves, NudgeBee creates or updates the matching event, attaches it to the workload the alert's labels name, and starts troubleshooting.

This page covers sending **alerts** from Grafana. To show Grafana dashboards inside NudgeBee, see [Grafana Integration](../../installation/agent/connect/grafana.md) instead. The two are independent.

The screenshots are from Grafana 9.4. Newer Grafana releases have the same steps, with some labels changed. Those are noted where they differ.

---

## Before you start

- You need the **Admin** role in NudgeBee.
- In Grafana, you need a role that can edit contact points and notification policies, usually **Admin** or **Editor**.
- Grafana must be able to reach your NudgeBee address over HTTPS.
- *(Optional, for Step 3)* To let NudgeBee chart each alert's rule query, you need an **Admin** in Grafana to create a service account, and NudgeBee must be able to reach Grafana.

---

## Step 1: Create the webhook in NudgeBee

1. Go to **Admin** > **Integrations** > **Webhooks** and select **Grafana Webhook**.

   ![The Grafana Webhook tile in the Webhooks tab of the integrations catalog](../../../static/img/integrations/webhook-grafana-card.png)

2. Click **Add Grafana Webhook Account** and fill in the form:
    * **Grafana URL** and **Grafana API Token**: optional. Leave them empty for now. [Step 3](#step-3-optional-let-nudgebee-chart-the-alert-query) explains what they add.
    * **Integration Config Name** \*: a name you will recognize, for example `grafana-prod`.
    * **Accounts** \*: pick **one** account, the one that should receive these events. If you pick several, every alert still goes to only one of them. To route alerts to several accounts, use [Account Mapping](#account-mapping-optional).
    * **Environments**: optional.

   ![The Add Grafana Webhook Account form](../../../static/img/integrations/webhook-grafana.png)

3. Click **Save**. NudgeBee opens **Set up Grafana Webhook**, which shows two ways to authenticate:
    - the webhook URL with the token in it: `https://<your-nudgebee-domain>/api/webhooks/grafana?token=<generated-token>`
    - the same URL without the token, plus the token on its own, to send as an `Authorization` header.

   ![The Set up Grafana Webhook dialog, with the URL, the URL without the token, and the token; the token is hidden](../../../static/img/integrations/webhook-grafana-setup.png)

4. Copy the URL without the token and the token (recommended, see Step 2), or the URL with the token. Reopening the integration from its row later shows them again.

:::caution Treat the token as a secret
The token authenticates Grafana and picks the NudgeBee account. Anyone who has it can create events in that account. If it leaks, delete the integration and create a new one to get a new token.
:::

Copy the URL exactly as NudgeBee shows it. The path is `/api/webhooks/grafana`: lowercase, with no `_webhook` suffix and nothing after it. Any other path gets a 404 and never reaches NudgeBee's alert pipeline.

You can add your own query parameters to the URL, for example `&env=prod` (or `?env=prod` on a URL without `?token=`). Every event delivered through it gets them as labels. `token` and `authorization` are reserved and never copied.

:::info One Grafana Webhook per account
Each NudgeBee account can have one enabled Grafana Webhook. To send one Grafana's alerts to several accounts, use [Account Mapping](#account-mapping-optional).
:::

---

## Step 2: Add a contact point in Grafana

1. In Grafana, open **Alerting** > **Contact points**.
2. Click **Add contact point** (**+ Create contact point** in newer releases).

   ![The Contact points page in Grafana Alerting](../../../static/img/integrations/grafana-contact-points.png)

3. Fill in the form:

   | Field | Value |
   |---|---|
   | **Name** | A name you will recognize, for example `NudgeBee` |
   | **Integration** | **Webhook** |
   | **URL** | The URL **without** the token: `https://<your-nudgebee-domain>/api/webhooks/grafana` |
   | **Optional Webhook settings** > **HTTP Method** | Leave it on the default, which is `POST` |
   | **Optional Webhook settings** > **Authorization Header - Scheme** | `Bearer`, exactly, with a capital B |
   | **Optional Webhook settings** > **Authorization Header - Credentials** | The token from Step 1 |
   | **Optional Webhook settings** > **Title**, **Message** | Leave empty |
   | **Notification settings** > **Disable resolved message** | Leave it **off**, so NudgeBee is told when an alert clears. Otherwise events stay open |

   ![The Create contact point form with the Webhook integration, the NudgeBee URL and a Bearer Authorization header](../../../static/img/integrations/grafana-contact-point.png)

   Newer Grafana releases also offer a **Custom Payload** option. Leave it unset: NudgeBee expects Grafana's default webhook body.

4. Click **Test**, then **Send test notification**. Grafana sends a test alert, which shows up in NudgeBee as an event titled *Notification test* (see [Step 4](#step-4-check-that-it-works)).
5. Click **Save contact point**.

:::tip Why the header, rather than the URL with the token?
Grafana can write a webhook's URL into its own logs when a delivery fails, but not its headers. A token in the header stays out of those logs. The URL with `?token=` also works, and setups that already use it keep working.
:::

### Route alerts to the contact point

A contact point receives nothing until a notification policy sends alerts to it.

1. Open **Alerting** > **Notification policies**.
2. Either:
    - Click **Edit** on the **Root policy** (the **Default policy** in newer releases) and set its **Contact point** to NudgeBee, to send every alert; or
    - Click **New specific policy** (**+ New child policy** in newer releases), add matchers for the alerts you want in NudgeBee, choose NudgeBee as the **Contact point**, and click **Save policy**.

   ![A new specific notification policy in Grafana, with Add matcher and the Contact point list](../../../static/img/integrations/grafana-notification-policy.png)

:::tip Put the severity and workload in the alert
- Grafana-managed rules have no `severity` label unless you add one under the rule's **Labels**. Without it, every event is **Low** priority.
- NudgeBee attaches an event to the workload the alert's labels name. Keep `namespace` and a workload label such as `pod` or `deployment` in the rule query's `by (...)` clause.
:::

---

## Step 3 (optional): Let NudgeBee chart the alert query

With a **Grafana URL** and a **Grafana API Token** on the integration, NudgeBee reads each alert's rule from Grafana, runs the rule's query through Grafana on the rule's own data source, and adds the chart to the event's evidence. This works for **Grafana-managed** alert rules whose first query uses a **Prometheus** (or VictoriaMetrics) data source. NudgeBee finds the rule from the alert's link (`/alerting/grafana/<uid>/view`). Without the two fields, those events have no query chart.

1. In Grafana, open **Configuration** > **Service accounts** (**Administration** > **Users and access** > **Service accounts** in newer releases) and click **Add service account**.
2. Enter a **Display name**, for example `nudgebee`, set **Role** to **Admin**, and click **Create**.

   ![Grafana's Create service account form](../../../static/img/integrations/grafana-service-account-new.png)

   :::note Why Admin
   NudgeBee reads the rule through Grafana's alert provisioning API, which needs the `alert.provisioning:read` permission. In Grafana's default roles only **Admin** has it: a **Viewer** or **Editor** token gets `403`. Grafana Enterprise and Grafana Cloud can instead grant `alert.provisioning:read` plus query access to the rules' data sources.
   :::

3. On the service account's page, click **Add service account token**, keep **No expiration** or set a date, and click **Generate token**.

   ![A Grafana service account with the Admin role and one token](../../../static/img/integrations/grafana-service-account.png)

4. Copy the token, which starts with `glsa_`. Grafana shows it only once.

   ![The Service account token created dialog; the token is hidden](../../../static/img/integrations/grafana-service-account-token.png)

5. In NudgeBee, edit the Grafana Webhook integration and fill in:
    * **Grafana URL**: Grafana's base address as NudgeBee can reach it, for example `https://grafana.example.com`. It must start with `http://` or `https://`.
    * **Grafana API Token**: the token from step 4. It is stored encrypted.
6. Click **Save**.

NudgeBee doesn't check the token when you save. A wrong token or address only means the next events have no query chart. Check it after the next Grafana-managed alert fires.

With [Account Mapping](#account-mapping-optional), an alert routed to another account gets a query chart only if that account is also linked to a Grafana Webhook with a **Grafana URL** and **Grafana API Token**.

---

## Step 4: Check that it works

1. In Grafana, send a test from the contact point (**Test** in Step 2).
2. In NudgeBee, open the **Grafana Webhook** page and choose **Activity Log** from the integration's row menu. The test appears within a few seconds as *Notification test*, type `TestAlert`, status **FIRING**, priority **LOW**.
3. For a real check, lower a rule's threshold so that it fires. Confirm that the event appears in **Troubleshoot** > **All Events** with the right title, priority and workload, and that it closes once the rule clears.

A successful **Test** in Grafana only means NudgeBee accepted the request. NudgeBee reads the body afterwards, so check that the delivery shows as processed in the Activity Log, not failed.

---

## How NudgeBee reads an alert

| From Grafana | In NudgeBee |
|---|---|
| `status` | The event status. `firing` opens the event; `resolved` and `closed` close it. Anything else counts as firing |
| `labels.alertname` | The event name and alert rule |
| `annotations.summary` | The event title. Falls back to the alert name |
| `annotations.description` | The event description |
| `labels.severity` | The event priority, see below |
| `fingerprint` and `startsAt` | Which event a notification belongs to. An alert **without** a `fingerprint` is skipped |
| `generatorURL`, else `dashboardURL`, else `panelURL` | The event's link back to Grafana |
| `startsAt` / `endsAt` | Start and end time |
| `grafana_folder`, `namespace`, `cluster` labels | Tags |

**Priority:**

| `severity` label | NudgeBee priority |
|---|---|
| `critical`, `high` | High |
| `warning`, `warn`, `medium` | Medium |
| `low`, no severity, or any other value | Low |
| `info`, `informational`, `none` | Info |
| `debug` | Debug |

**Labels.** Every label on the alert becomes a label on the event, under the same name, as do the URL's query parameters. `generatorURL`, `dashboardURL`, `panelURL` and `silenceURL` are added as labels when Grafana sends them. When the alert has no `service` label, NudgeBee sets one to the workload it found. Annotations are not turned into labels. `commonLabels` and `groupLabels` are **not** read: a label must be on the alert itself.

**Workload.** NudgeBee takes the workload from the first of these labels that is set: `pod`, `deployment`, `statefulset`, `daemonset`, `replicaset`, `job`, `cronjob`. The namespace comes from the `namespace` label.

`job` is read as a Kubernetes Job. A rule grouped only by Prometheus's scrape `job` label (for example `job="kubelet"`) attaches its events to a job of that name. Keep `pod` or `deployment` in the rule's result.

**Repeats.** Repeat notifications for the same firing update the existing event, and a resolved notification closes it. If the same alert fires again after it resolved, it has a new `startsAt` and becomes a new event. While an event is still open, every firing of that alert updates it.

**Alert rules.** Each alert name NudgeBee receives is registered as an alert rule on the account, with the source `grafana_webhook`, so you can tune it or attach actions to it from the alert rules screen.

---

## Account Mapping (optional)

To send one Grafana's alerts to different NudgeBee accounts based on their labels, edit the saved integration and use **Account Mapping (Optional)**:

1. Click **+ Add rule**.
2. Under **WHEN**, enter a **Label name** (for example `cluster`) and its **Label value(s)** (for example `prod-us-east-1`). Separate several values with commas to match any of them. Click **+ Add condition** for more conditions: all of them must match.
3. Under **THEN use account**, pick the **Account**.

Rules are checked top to bottom and the first match wins. Values must match exactly, including case. Labels added as URL query parameters can be matched too. If no rule matches, the alert goes to the account selected on the form. Alert rules are always registered on the account selected on the form.

---

## Troubleshooting

| Symptom | Likely Cause | Fix |
|---------|-------------|-----|
| Nothing appears, and the Activity Log is empty | Grafana can't reach the NudgeBee address, **or the token is wrong**: a delivery with a bad token gets a `401` and is never logged | Check Grafana's outbound access to your NudgeBee domain on port 443, and the contact point's error in Grafana |
| HTTP `401` with `webhook token missing or unknown` | The token is missing or wrong, in the URL or in the `Authorization` header, the scheme isn't exactly `Bearer`, or the integration is disabled | Copy the token again from the integration. In the header, set **Scheme** to `Bearer` and **Credentials** to the token alone |
| HTTP `404` | The URL path is wrong, or the request wasn't a POST | The path is `/api/webhooks/grafana`: lowercase, no `_webhook` suffix. Copy the URL from the integration |
| HTTP `413`, or `400` with `failed to read request body` | The notification is over the size limit, 5 MiB by default | Set **Max Alerts** on the contact point, or group alerts more finely in the notification policy |
| Test works, but real alerts never arrive | No notification policy routes them to the NudgeBee contact point | Set NudgeBee on the root policy, or add a policy that matches them (Step 2) |
| The Activity Log shows `no alerts found in payload` | A custom payload replaced Grafana's default body | Remove **Custom Payload** from the contact point |
| An alert never becomes an event | It has no `fingerprint` | Send it from Grafana Alerting, which always sets one |
| Events never close | **Disable resolved message** is on | Turn it off on the contact point |
| Every event has **Low** priority | The rules have no `severity` label | Add a `severity` label (`critical`, `warning`, `info`, …) to the rules |
| Event appears, but no workload is linked | The alert has none of the labels listed under **Workload** | Keep `namespace` and a workload label in the rule query's result |
| Events have no query chart | **Grafana URL** or **Grafana API Token** is empty or wrong, the token's role is below Admin, or the rule isn't Grafana-managed | See Step 3 |
| Saving fails with `… only one 'grafana_webhook' integration per account is supported …` | The account already has a Grafana Webhook | Use the existing integration, or remove it first |

---

## Helpful Links

- [Grafana: Configure contact points](https://grafana.com/docs/grafana/latest/alerting/configure-notifications/manage-contact-points/)
- [Grafana: Configure notification policies](https://grafana.com/docs/grafana/latest/alerting/configure-notifications/create-notification-policy/)
- [Grafana: Service accounts](https://grafana.com/docs/grafana/latest/administration/service-accounts/)
- [Webhooks overview](./index.md)
